# 10장. Flyway 마이그레이션

[◀ 이전: 9장. 트랜잭션과 동시성 제어](ch09-트랜잭션과동시성제어.md) | [📖 목차](00-목차.md) | [다음: 11장. Spring Security 기초 ▶](ch11-SpringSecurity기초.md)

---

로컬 개발에서는 `spring.jpa.hibernate.ddl-auto: update`가 편리하지만, 운영 환경에서 Hibernate가 테이블을 임의로 변경하도록 두는 것은 매우 위험하다. 컬럼 이름 변경을 "삭제 후 추가"로 처리해 데이터가 유실되거나, 어떤 시점에 어떤 스키마가 적용되었는지 이력을 추적할 수 없기 때문이다.

이 장에서는 **Flyway**로 데이터베이스 스키마를 코드처럼 버전 관리하는 방법, `ddl-auto: validate`와의 조합, 무중단 배포를 위한 **Expand-Contract** 전략, 그리고 **CI 단계에서의 마이그레이션 검증**까지 실무 워크플로우를 다룬다.

---

## 10.1 Flyway 동작 원리와 Spring Boot 설정

Flyway는 애플리케이션이 기동될 때 `src/main/resources/db/migration` 경로의 SQL 스크립트를 순서대로 실행하고, 적용 내역을 **`flyway_schema_history`** 테이블에 기록한다.

각 파일에는 **체크섬(checksum)** 이 함께 저장된다. 이미 적용된 마이그레이션 파일을 누군가 뒤늦게 수정하면 다음 기동 시 체크섬 불일치 오류가 발생하여 스키마 드리프트를 즉시 감지한다.

### 의존성 추가 (`build.gradle`)

Spring Boot 3.3+ 환경에서 MySQL 또는 PostgreSQL을 사용할 때는 DB별 모듈을 함께 추가해야 한다.

```groovy
dependencies {
    implementation 'org.flywaydb:flyway-core'
    // 사용하는 DB에 맞춰 하나 선택
    implementation 'org.flywaydb:flyway-mysql'
    // implementation 'org.flywaydb:flyway-database-postgresql'
}
```

### `application.yml` 설정 (`ddl-auto: validate`)

핵심 원칙은 **"스키마 변경은 Flyway만 수행하고, Hibernate는 엔티티와 스키마의 일치 여부만 검증(`validate`)한다"** 는 것이다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false

  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    baseline-version: 0
    validate-on-migrate: true
    out-of-order: false
```

| 설정 | 설명 |
| --- | --- |
| `ddl-auto: validate` | Flyway 적용 후 JPA 엔티티와 실제 DB 테이블·컬럼·타입이 다르면 기동을 즉시 중단 |
| `baseline-on-migrate: true` | 이미 운영 중인 기존 DB에 Flyway를 처음 도입할 때 `baseline-version` 기준으로 이력 테이블 생성 |
| `validate-on-migrate: true` | 기동 시 적용 완료된 스크립트의 체크섬·이름·누락 여부 검증 |
| `out-of-order: false` | 과거 버전 스크립트가 뒤늦게 끼어드는 것을 차단(기본값 권장) |

---

## 10.2 버전 마이그레이션 SQL 작성 규칙

Flyway의 기본 파일명 규칙은 다음과 같다.

```text
V<버전>__<설명>.sql   (언더스코어 2개 __ 필수!)
```

- **Versioned (`V`)**: 딱 한 번만 순서대로 실행된다. (`V1__init.sql`, `V2__add_product_version.sql`)
- **Repeatable (`R`)**: 체크섬이 바뀔 때마다 다시 실행된다. 뷰(View), 함수, 시드 데이터 등 멱등한 객체에 사용한다. (`R__refresh_stats_view.sql`)

### 디렉터리 구조 예시

```text
src/main/resources/db/migration/
├── V1__init_schema.sql
├── V2__add_product_version_column.sql
└── V3__create_orders_index.sql
```

### `V1__init_schema.sql`

```sql
CREATE TABLE members (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    email      VARCHAR(150) NOT NULL,
    password   VARCHAR(255) NOT NULL,
    name       VARCHAR(80)  NOT NULL,
    role       VARCHAR(30)  NOT NULL DEFAULT 'ROLE_USER',
    created_at DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    CONSTRAINT uk_members_email UNIQUE (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE products (
    id             BIGINT       NOT NULL AUTO_INCREMENT,
    seller_id      BIGINT       NOT NULL,
    name           VARCHAR(200) NOT NULL,
    category       VARCHAR(60)  NOT NULL,
    price          INT          NOT NULL,
    stock_quantity INT          NOT NULL DEFAULT 0,
    status         VARCHAR(30)  NOT NULL DEFAULT 'ON_SALE',
    created_at     DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    CONSTRAINT fk_products_seller FOREIGN KEY (seller_id) REFERENCES members (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE orders (
    id           BIGINT      NOT NULL AUTO_INCREMENT,
    order_number VARCHAR(40) NOT NULL,
    member_id    BIGINT      NOT NULL,
    total_amount INT         NOT NULL,
    status       VARCHAR(30) NOT NULL,
    created_at   DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    CONSTRAINT uk_orders_number UNIQUE (order_number),
    CONSTRAINT fk_orders_member FOREIGN KEY (member_id) REFERENCES members (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### `V2__add_product_version_column.sql`

9장에서 추가한 낙관적 락(`@Version`) 컬럼을 새 마이그레이션으로 반영한다.

```sql
ALTER TABLE products
    ADD COLUMN version BIGINT NOT NULL DEFAULT 0;
```

### `V3__create_orders_index.sql`

```sql
CREATE INDEX idx_orders_member_created_at
    ON orders (member_id, created_at DESC);
```

### `flyway_schema_history` 실행 결과 예시

```text
+----------------+---------+----------------------------+--------+---------------------+---------+
| installed_rank | version | description                | type   | script              | success |
+----------------+---------+----------------------------+--------+---------------------+---------+
|              1 | 1       | init schema                | SQL    | V1__init_schema.sql |       1 |
|              2 | 2       | add product version column | SQL    | V2__add_product...  |       1 |
|              3 | 3       | create orders index        | SQL    | V3__create_order... |       1 |
+----------------+---------+----------------------------+--------+---------------------+---------+
```

> **절대 규칙**: 이미 팀 공용 환경(dev/staging/prod)에 적용된 `V1__...sql` 파일은 **절대로 수정하지 않는다.** 실수가 있었다면 새 버전(`V4__fix_...sql`)을 추가해 앞으로만 나아간다(Roll-forward).

---

## 10.3 롤백 전략과 Expand-Contract 패턴

Flyway Community 에디션은 자동 `undo`(`U__`) 스크립트를 지원하지 않는다. 더 중요한 점은, **무중단 배포(Rolling Update) 중에는 구버전 앱과 신버전 앱이 동시에 같은 DB를 바라본다**는 사실이다. 컬럼 이름을 한 번에 `RENAME`하거나 `DROP`하면 구버전 앱이 즉시 SQL 오류를 뿜는다.

이때 사용하는 표준 기법이 **Expand-Contract(확장-수축)** 패턴이다. 예를 들어 `members.name` 컬럼을 `members.full_name`으로 변경한다면 3단계 배포로 나눈다.

### 1단계: Expand (확장)

새 컬럼을 **nullable(또는 기본값 있음)** 로 추가하고, 기존 컬럼은 그대로 둔다.

```sql
-- V4__expand_members_full_name.sql
ALTER TABLE members
    ADD COLUMN full_name VARCHAR(80) NULL;
```

- 애플리케이션 배포 v1: `name`과 `full_name` **양쪽에 모두 쓰기(Dual Write)** 하고, 읽기는 `COALESCE(full_name, name)`을 사용한다.
- 기존 데이터 백필(Backfill) SQL을 배치로 안전하게 실행해 `full_name`을 채운다.

```sql
UPDATE members
SET full_name = name
WHERE full_name IS NULL;
```

### 2단계: Migrate & Switch (전환)

모든 행에 `full_name`이 채워지면 `NOT NULL` 제약을 건다.

```sql
-- V5__enforce_members_full_name_not_null.sql
ALTER TABLE members
    MODIFY COLUMN full_name VARCHAR(80) NOT NULL;
```

- 애플리케이션 배포 v2: 읽기와 쓰기를 모두 `full_name`으로 전환한다. 구버전 `name` 참조를 코드에서 제거한다.

### 3단계: Contract (수축)

구버전 앱이 완전히 내려가고 롤백 가능성이 사라진 뒤, 기존 컬럼을 삭제한다.

```sql
-- V6__contract_drop_members_name.sql
ALTER TABLE members
    DROP COLUMN name;
```

> **장점**: 각 단계가 이전 버전 앱과 **하위 호환**되므로, 배포 도중 문제가 생겨도 DB를 되돌리지 않고 애플리케이션만 이전 버전으로 롤백할 수 있다.

---

## 10.4 CI 단계에서 마이그레이션 검증하기

마이그레이션 SQL의 문법 오류나 엔티티-스키마 불일치는 **PR(Pull Request) 단계에서** 잡아야 한다. Testcontainers로 실제 DB 컨테이너를 띄우고 Flyway 적용 + JPA `validate`를 실행하는 통합 테스트를 CI에 포함시키면 가장 확실하다.

### 검증용 `application-test.yml`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    locations: classpath:db/migration
```

### Testcontainers 기반 검증 테스트

```java
@SpringBootTest
@ActiveProfiles("test")
@Testcontainers
class FlywayMigrationVerificationTest {

    @Container
    static final MySQLContainer<?> MYSQL = new MySQLContainer<>("mysql:8.4")
        .withDatabaseName("shop_test")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", MYSQL::getJdbcUrl);
        registry.add("spring.datasource.username", MYSQL::getUsername);
        registry.add("spring.datasource.password", MYSQL::getPassword);
    }

    @Test
    @DisplayName("Flyway 마이그레이션과 JPA 엔티티 validate가 모두 통과한다")
    void migrationAndValidateSucceed() {
        // 컨텍스트가 정상 기동되면 Flyway 적용 및 Hibernate ddl-auto: validate 통과 완료
    }
}
```

### GitHub Actions CI 워크플로우 예시 (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  pull_request:
    branches: [ main ]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Gradle Test (Flyway + JPA validate 포함)
        run: ./gradlew test --no-daemon
```

> **주의**: H2 인메모리 DB는 MySQL의 `ENGINE=InnoDB`, `DATETIME(6)`, `MODIFY COLUMN` 같은 벤더 고유 DDL 문법을 완벽히 에뮬레이션하지 못한다. Flyway 검증만큼은 운영 DB와 동일한 엔진(Testcontainers MySQL/PostgreSQL)을 사용하는 것이 원칙이다.

---

## 10.5 실무 흔한 함정과 대응법

| 상황 / 오류 | 원인 | 해결 방법 |
| --- | --- | --- |
| `Validate failed: checksum mismatch` | 이미 적용된 `V__` 파일을 수정함 | 파일 내용을 원래대로 되돌리고, 변경 사항은 새 버전 `V(N+1)__`로 작성 |
| `Found non-empty schema(s) without schema history table` | 기존 테이블이 있는 DB에 Flyway 최초 적용 | `baseline-on-migrate: true`와 `baseline-version` 설정 |
| MySQL에서 중간에 SQL 실패 시 `success = 0` 잔류 | MySQL DDL은 암묵적 커밋으로 트랜잭션 롤백 불가 | 수동으로 실패 원인 조치 후 `flyway repair` 또는 이력 정리 후 재시도 |
| 팀원 간 버전 번호 충돌 (`V4__a.sql`, `V4__b.sql`) | 병렬 브랜치에서 같은 번호 생성 | 타임스탬프 버전(`V202604101530__...sql`) 규칙 도입 |

---

## 요약

- 운영 환경에서는 `ddl-auto: validate`를 사용하고, 모든 스키마 변경은 Flyway의 버전 SQL 스크립트(`V<버전>__<설명>.sql`)로 관리한다.
- 이미 적용된 마이그레이션 파일은 절대 수정하지 않고, 새 버전 스크립트를 추가하는 Roll-forward 원칙을 지킨다.
- 컬럼 변경·삭제 같은 파괴적 변경은 **Expand-Contract** 3단계 패턴으로 나눠 무중단 배포와 하위 호환성을 유지한다.
- PR CI에서 Testcontainers(운영과 동일한 DB 엔진)로 Flyway 적용과 `ddl-auto: validate`를 자동 검증한다.

---

## 연습문제

1. `products` 테이블에 `discount_rate DECIMAL(5,2) NOT NULL DEFAULT 0.00` 컬럼을 추가하는 `V4__add_product_discount_rate.sql`을 작성하고, `Product` 엔티티에 필드를 추가한 뒤 `ddl-auto: validate`가 통과하는지 확인하라.
2. `orders.status` 컬럼의 크기를 `VARCHAR(30)`에서 `VARCHAR(50)`으로 늘리고 `idx_orders_status` 인덱스를 추가하는 마이그레이션을 작성하라.
3. `products.price`를 정수(`INT`)에서 소수점 지원(`DECIMAL(12,2)`)으로 변경해야 할 때, 무중단 배포를 위한 Expand-Contract 3단계 마이그레이션 SQL과 애플리케이션 변경 순서를 설계하라.
4. `flyway_schema_history`에 실패 이력(`success = 0`)이 남았을 때, MySQL과 PostgreSQL에서 각각 복구 절차가 어떻게 다른지 정리하라.

---

[◀ 이전: 9장. 트랜잭션과 동시성 제어](ch09-트랜잭션과동시성제어.md) | [📖 목차](00-목차.md) | [다음: 11장. Spring Security 기초 ▶](ch11-SpringSecurity기초.md)
