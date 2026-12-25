# 14장. 통합 테스트와 Testcontainers

[◀ 이전: 13장. C# xUnit과 NSubstitute 실전](ch13-CSharp_xUnit과NSubstitute실전.md) | [📖 목차](00-목차.md) | [다음: 15장. 레거시 코드 테스트와 Characterization Test ▶](ch15-레거시코드테스트와CharacterizationTest.md)

아무리 정교한 단위 테스트와 Mock을 100% 통과하더라도 프로덕션 장애는 여전히 발생합니다. PostgreSQL 전용 SQL 방언 오류, Redis 직렬화/TTL 버그, 트랜잭션 격리 수준 미스매치, 데이터베이스 마이그레이션 누락처럼 **실제 인프라와의 경계**에서 일어나는 문제는 Mock으로는 절대 잡히지 않습니다. 이 장에서는 Docker 기반으로 실제 의존성 컨테이너를 테스트 수명 주기에 맞춰 띄우고 내리는 **Testcontainers**를 활용해, 신뢰할 수 있고 재현 가능한 통합 테스트 전략을 설계합니다.

---

## 14.1 왜 인메모리 DB(H2/SQLite)만으로는 부족한가?

과거에는 빠른 통합 테스트를 위해 PostgreSQL 대신 H2나 SQLite를 쓰는 경우가 많았습니다. 하지만 "실제 운영 DB와 다른 엔진"을 쓰면 다음과 같은 **거짓 통과(False Positive)**와 **거짓 실패(False Negative)**가 반복됩니다.

| 항목 | 인메모리 대체재 (H2 / SQLite) | 실제 컨테이너 (PostgreSQL / Redis) |
|---|---|---|
| SQL 문법·함수 | `JSONB`, `ON CONFLICT`, 윈도우 함수 차이 발생 | 운영 환경과 동일한 파서·실행기 |
| 트랜잭션·락 | `SELECT ... FOR UPDATE`, 격리 수준 동작 상이 | 실제 동시성·데드락 재현 가능 |
| 스키마 마이그레이션 | Flyway/Liquibase 스크립트 호환성 깨짐 | 마이그레이션 자체를 테스트마다 검증 |
| 속도 | 매우 빠름 (수백 ms) | 컨테이너 기동 수 초 (재사용으로 완화) |
| 환경 격리 | 로컬 설치 불필요 | Docker만 있으면 어디서나 동일 실행 |

> **핵심 원칙**: 도메인 규칙은 빠른 단위 테스트로 검증하고, SQL 쿼리·리포지토리·캐시·메시지 브로커 연동 코드는 **운영과 동일한 엔진의 Testcontainers**로 검증합니다.

```mermaid
flowchart LR
    Test["통합 테스트 실행기<br/>(JUnit 5 / pytest / xUnit)"]
    TC["Testcontainers API"]
    Docker["Docker Engine"]
    PG["PostgreSQL 컨테이너<br/>(랜덤 호스트 포트)"]
    RD["Redis 컨테이너<br/>(랜덤 호스트 포트)"]

    Test --> TC
    TC --> Docker
    Docker --> PG
    Docker --> RD
    PG -. 동적 JDBC/연결 문자열 .-> Test
    RD -. 동적 호스트/포트 .-> Test
```

---

## 14.2 Testcontainers 동작 원리와 포트 격리

Testcontainers는 다음 문제를 자동으로 해결합니다.

1. **동적 포트 매핑**: 호스트의 임의 빈 포트에 컨테이너 포트를 바인딩하므로, 로컬에 PostgreSQL이 이미 실행 중이거나 CI에서 여러 빌드가 동시에 돌아도 포트 충돌이 나지 않습니다.
2. **헬스 체크(Wait Strategy)**: 단순히 컨테이너가 `Running` 상태가 되는 것이 아니라, DB가 실제 쿼리를 받을 준비가 될 때까지 대기합니다.
3. **Ryuk 자동 정리**: 테스트가 중간에 강제 종료되더라도 사이드카 컨테이너(Ryuk)가 고아 컨테이너와 네트워크를 깨끗이 삭제합니다.

---

## 14.3 Java (JUnit 5) 실전: PostgreSQL + Redis 통합 테스트

`build.gradle`에 의존성을 추가합니다.

```groovy
dependencies {
    testImplementation platform('org.testcontainers:testcontainers-bom:1.20.4')
    testImplementation 'org.testcontainers:junit-jupiter'
    testImplementation 'org.testcontainers:postgresql'
    testImplementation 'org.postgresql:postgresql:42.7.4'
    testImplementation 'redis.clients:jedis:5.2.0'
}
```

`@Testcontainers`와 `@Container`를 사용하면 클래스 수명 주기에 맞춰 컨테이너를 한 번만 띄워 속도와 격리의 균형을 잡을 수 있습니다.

```java
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.testcontainers.containers.GenericContainer;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.utility.DockerImageName;
import redis.clients.jedis.Jedis;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNull;

@Testcontainers
class OrderIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("orders")
            .withUsername("test")
            .withPassword("test");

    @Container
    static GenericContainer<?> redis = new GenericContainer<>(DockerImageName.parse("redis:7-alpine"))
            .withExposedPorts(6379);

    @BeforeAll
    static void initSchema() throws Exception {
        try (Connection conn = DriverManager.getConnection(
                postgres.getJdbcUrl(), postgres.getUsername(), postgres.getPassword());
             var stmt = conn.createStatement()) {
            stmt.execute("""
                CREATE TABLE IF NOT EXISTS orders (
                    id VARCHAR(64) PRIMARY KEY,
                    amount BIGINT NOT NULL,
                    status VARCHAR(20) NOT NULL
                )
                """);
        }
    }

    @BeforeEach
    void resetState() throws Exception {
        try (Connection conn = DriverManager.getConnection(
                postgres.getJdbcUrl(), postgres.getUsername(), postgres.getPassword());
             var stmt = conn.createStatement()) {
            stmt.execute("TRUNCATE TABLE orders");
        }
        try (Jedis jedis = new Jedis(redis.getHost(), redis.getMappedPort(6379))) {
            jedis.flushAll();
        }
    }

    @Test
    void persistsOrderAndCachesStatusWithTtl() throws Exception {
        try (Connection conn = DriverManager.getConnection(
                postgres.getJdbcUrl(), postgres.getUsername(), postgres.getPassword());
             PreparedStatement ps = conn.prepareStatement(
                 "INSERT INTO orders (id, amount, status) VALUES (?, ?, ?)")) {
            ps.setString(1, "ORD-1");
            ps.setLong(2, 27000L);
            ps.setString(3, "PAID");
            ps.executeUpdate();
        }

        try (Connection conn = DriverManager.getConnection(
                postgres.getJdbcUrl(), postgres.getUsername(), postgres.getPassword());
             PreparedStatement ps = conn.prepareStatement("SELECT status FROM orders WHERE id = ?")) {
            ps.setString(1, "ORD-1");
            try (ResultSet rs = ps.executeQuery()) {
                rs.next();
                assertEquals("PAID", rs.getString("status"));
            }
        }

        try (Jedis jedis = new Jedis(redis.getHost(), redis.getMappedPort(6379))) {
            jedis.setex("order:ORD-1:status", 60, "PAID");
            assertEquals("PAID", jedis.get("order:ORD-1:status"));
            assertNull(jedis.get("order:UNKNOWN:status"));
        }
    }
}
```

!!! tip "Spring Boot 3.1+의 `@ServiceConnection`"
    Spring Boot를 사용 중이라면 `@DynamicPropertySource`로 JDBC URL을 수동 주입할 필요 없이, `@Container @ServiceConnection` 애너테이션 하나만으로 DataSource/Redis 연결 정보를 자동 구성할 수 있습니다.

---

## 14.4 Python (`pytest`) 실전: `testcontainers-python`

```bash
pip install pytest "testcontainers[postgres,redis]" psycopg[binary] redis
```

`scope="module"` 픽스처로 컨테이너를 모듈당 한 번만 기동하고, 각 테스트는 함수 스코프 픽스처에서 데이터를 정리(Rollback 또는 `TRUNCATE`)해 빠른 속도와 완벽한 격리를 모두 챙깁니다.

```python
# tests/test_order_integration.py
import psycopg
import pytest
import redis
from testcontainers.postgres import PostgresContainer
from testcontainers.redis import RedisContainer


@pytest.fixture(scope="module")
def pg_url():
    with PostgresContainer("postgres:16-alpine") as postgres:
        url = postgres.get_connection_url().replace("+psycopg2", "")
        with psycopg.connect(url, autocommit=True) as conn:
            conn.execute(
                """
                CREATE TABLE orders (
                    id TEXT PRIMARY KEY,
                    amount INTEGER NOT NULL,
                    status TEXT NOT NULL
                )
                """
            )
        yield url


@pytest.fixture(scope="module")
def redis_client():
    with RedisContainer("redis:7-alpine") as container:
        client = container.get_client(decode_responses=True)
        yield client
        client.close()


@pytest.fixture(autouse=True)
def clean_state(pg_url, redis_client):
    with psycopg.connect(pg_url, autocommit=True) as conn:
        conn.execute("TRUNCATE TABLE orders")
    redis_client.flushall()


def test_order_upsert_and_cache(pg_url, redis_client: redis.Redis):
    with psycopg.connect(pg_url, autocommit=True) as conn:
        conn.execute(
            """
            INSERT INTO orders (id, amount, status)
            VALUES (%s, %s, %s)
            ON CONFLICT (id) DO UPDATE SET status = EXCLUDED.status
            """,
            ("ORD-42", 15000, "PAID"),
        )
        row = conn.execute(
            "SELECT amount, status FROM orders WHERE id = %s", ("ORD-42",)
        ).fetchone()

    assert row == (15000, "PAID")

    redis_client.setex("order:ORD-42", 30, "PAID")
    assert redis_client.get("order:ORD-42") == "PAID"
```

---

## 14.5 C# (`xUnit`) 실전: `Testcontainers.PostgreSql`

.NET 8에서도 `IAsyncLifetime`과 `ICollectionFixture`를 조합하면 여러 테스트 클래스가 하나의 컨테이너를 안전하게 공유합니다.

```csharp
using Npgsql;
using Testcontainers.PostgreSql;
using Xunit;

public sealed class PostgresFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .WithDatabase("orders")
        .WithUsername("test")
        .WithPassword("test")
        .Build();

    public string ConnectionString => _container.GetConnectionString();

    public async Task InitializeAsync()
    {
        await _container.StartAsync();

        await using var conn = new NpgsqlConnection(ConnectionString);
        await conn.OpenAsync();
        await using var cmd = new NpgsqlCommand("""
            CREATE TABLE IF NOT EXISTS orders (
                id TEXT PRIMARY KEY,
                amount BIGINT NOT NULL,
                status TEXT NOT NULL
            );
            """, conn);
        await cmd.ExecuteNonQueryAsync();
    }

    public Task DisposeAsync() => _container.DisposeAsync().AsTask();
}

[CollectionDefinition("Postgres")]
public sealed class PostgresCollection : ICollectionFixture<PostgresFixture> { }

[Collection("Postgres")]
public class OrderStoreIntegrationTests(PostgresFixture fixture)
{
    [Fact]
    public async Task InsertAndReadOrder_RoundTripsThroughPostgres()
    {
        await using var conn = new NpgsqlConnection(fixture.ConnectionString);
        await conn.OpenAsync();

        await using (var insert = new NpgsqlCommand(
            "INSERT INTO orders (id, amount, status) VALUES ('ORD-9', 9500, 'PAID') ON CONFLICT DO NOTHING;", conn))
        {
            await insert.ExecuteNonQueryAsync();
        }

        await using var select = new NpgsqlCommand(
            "SELECT status FROM orders WHERE id = 'ORD-9';", conn);
        var status = (string?)await select.ExecuteScalarAsync();

        Assert.Equal("PAID", status);
    }
}
```

---

## 14.6 통합 테스트 속도와 안정성을 지키는 실무 패턴

### 1. 테스트 데이터 격리 전략 비교

| 전략 | 장점 | 단점 | 권장 상황 |
|---|---|---|---|
| 테스트마다 새 컨테이너 | 완벽한 격리 | 매우 느림 | 특수 설정/초기화 검증 |
| 클래스/모듈 공유 + `TRUNCATE` | 빠르고 예측 가능 | 커밋된 데이터 명시적 정리 필요 | 일반적인 DB 통합 테스트 (권장) |
| 트랜잭션 롤백 | 가장 빠름 | `REQUIRES_NEW` / 비동기 스레드 검증 불가 | 단순 단건 CRUD 테스트 |
| Respawn(DB 클리너 도구) | 외래키 순서를 자동 계산해 삭제 | 별도 라이브러리 필요 | 테이블이 수십 개인 대규모 스키마 |

### 2. 단위 테스트와 통합 테스트 실행 분리

개발자가 매 저장마다 컨테이너가 뜨는 통합 테스트를 기다리면 피드백 루프가 무너집니다. 태그·마커·카테고리로 스위트를 분리하세요.

- **JUnit 5**: `@Tag("integration")` + Gradle `test` / `integrationTest` 태스크 분리
- **pytest**: `@pytest.mark.integration` + `pytest -m "not integration"`
- **xUnit**: `[Trait("Category", "Integration")]` + `dotnet test --filter "Category!=Integration"`

### 3. 컨테이너 이미지 태그 고정

`postgres:latest` 대신 `postgres:16-alpine`처럼 **운영 환경과 동일한 메이저/마이너 버전**을 고정하세요. 이미지가 예고 없이 바뀌어 CI가 깨지는 일을 방지할 수 있습니다.

---

## 14.7 자주 겪는 함정

1. **Docker 소켓/권한 누락(CI)**: GitLab CI, Jenkins, GitHub Actions self-hosted runner에서는 Docker-in-Docker(DinD) 또는 `/var/run/docker.sock` 마운트가 필요합니다.
2. **하드코딩된 포트**: `localhost:5432`를 코드에 고정하면 병렬 실행 시 즉시 충돌합니다. 항상 `getJdbcUrl()`, `getMappedPort()`, `GetConnectionString()` 같은 동적 접근자를 사용하세요.
3. **재시도 없는 초기 연결**: `GenericContainer`는 기본 대기 전략이 단순 TCP 포트 오픈입니다. DB나 메시지 브로커처럼 포트 오픈 이후 초기화가 이어지는 이미지는 전용 모듈이나 로그/헬스체크 대기 전략(`Wait.forLogMessage(...)`)을 지정하세요.
4. **과도한 End-to-End 데이터 시딩**: 한 통합 테스트가 수십 개의 도메인 테이블을 세팅하기 시작하면 유지보수 비용이 폭증합니다. 해당 리포지토리/어댑터 계약을 검증하는 데 필요한 최소한의 행(Row)만 삽입하세요.

---

## 요약

- 실제 DB/Redis의 SQL 방언, 트랜잭션, 직렬화, 마이그레이션 버그는 인메모리 대체재나 Mock이 아니라 **Testcontainers**로 잡아야 합니다.
- 컨테이너는 **동적 포트 매핑, 대기 전략, 자동 정리(Ryuk)**를 제공하므로 로컬과 CI 어디서나 충돌 없이 재현 가능합니다.
- 컨테이너는 클래스/모듈/컬렉션 단위로 공유하고, 각 테스트 전후에는 `TRUNCATE`나 `flushAll`로 상태를 초기화하세요.
- 태그/마커로 빠른 단위 테스트와 통합 테스트를 분리해 개발 피드백 루프를 짧게 유지하세요.

## 연습문제

1. **PostgreSQL 동시성 검증**: 재고 차감 쿼리(`UPDATE inventory SET stock = stock - 1 WHERE sku = ? AND stock > 0`)를 Testcontainers PostgreSQL에 10개 스레드로 동시에 실행해 음수 재고가 발생하지 않는지 검증하세요.
2. **Redis TTL 만료 테스트**: `SETEX`로 짧은 TTL(1초)을 지정한 캐시 키가 만료 후 `null`/`None`을 반환하는지 통합 테스트로 작성하세요.
3. **테스트 스위트 분리**: 작성한 통합 테스트에 `@Tag("integration")` / `@pytest.mark.integration` / `[Trait("Category", "Integration")]`를 부여하고, 단위 테스트만 실행되는 명령과 통합 테스트만 실행되는 명령을 모두 검증하세요.

[◀ 이전: 13장. C# xUnit과 NSubstitute 실전](ch13-CSharp_xUnit과NSubstitute실전.md) | [📖 목차](00-목차.md) | [다음: 15장. 레거시 코드 테스트와 Characterization Test ▶](ch15-레거시코드테스트와CharacterizationTest.md)
