# 15장. 테스트 전략: xUnit과 Testcontainers

[◀ 이전: 14장. 로깅, OpenTelemetry, 헬스체크](ch14-로깅_OpenTelemetry_헬스체크.md) | [📖 목차](00-목차.md) | [다음: 16장. 보안, CORS, Rate Limiting ▶](ch16-보안_CORS_RateLimiting.md)

---

단위 테스트만 통과했다고 해서 웹 API가 운영 환경에서 제대로 동작한다고 장담할 수 없습니다. 라우팅, 미들웨어 순서, 인증/인가, JSON 직렬화, EF Core 쿼리 번역, 데이터베이스 제약 조건(`UNIQUE`, `FOREIGN KEY`)은 실제 HTTP 파이프라인과 실제 DB 엔진 위에서만 온전히 검증됩니다.

이 장에서는 **xUnit**, **`WebApplicationFactory<Program>`**, 그리고 **Testcontainers for .NET**을 조합해 실제 PostgreSQL 컨테이너 기반의 신뢰할 수 있는 통합 테스트 환경을 구축합니다.

---

## 15.1 왜 InMemory DB 대신 Testcontainers인가?

EF Core의 `UseInMemoryDatabase`는 빠른 테스트에 유용해 보이지만, 운영 DB(PostgreSQL 등)와 결정적인 차이가 있습니다.

| 검증 항목 | EF Core InMemory | Testcontainers (실제 PostgreSQL) |
| :--- | :--- | :--- |
| `UNIQUE` / `FOREIGN KEY` 제약 조건 | 미지원 | 완벽 검증 |
| 트랜잭션 및 동시성 잠금 | 미지원 | 완벽 검증 |
| `Raw SQL`, JSONB, 인덱스 동작 | 미지원 / 불일치 | 완벽 검증 |
| 마이그레이션(`MigrateAsync`) 검증 | 미지원 | 완벽 검증 |
| 테스트 신뢰도 | 낮음 (거짓 양성 빈번) | **매우 높음 (운영과 동일 엔진)** |

Testcontainers는 Docker API를 통해 테스트 실행 시점에 일회용 PostgreSQL 컨테이너를 띄우고, 테스트가 끝나면 자동으로 정리해 줍니다.

---

## 15.2 테스트 프로젝트 준비

```bash
dotnet new xunit -n OrderApi.IntegrationTests
cd OrderApi.IntegrationTests

dotnet add reference ../OrderApi/OrderApi.csproj
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Testcontainers.PostgreSql
dotnet add package FluentAssertions
```

`WebApplicationFactory<Program>`이 Minimal API의 최상위 문(`Program.cs`)에 접근하려면 API 프로젝트 `Program.cs` 맨 아래에 한 줄을 추가해야 합니다.

```csharp
// OrderApi/Program.cs 맨 마지막 줄
public partial class Program;
```

---

## 15.3 `WebApplicationFactory<Program>`과 Testcontainers 결합

컨테이너를 테스트 메서드마다 새로 띄우면 너무 느립니다. xUnit의 **`IAsyncLifetime`** 과 **`ICollectionFixture<T>`** 를 사용해 테스트 클래스 전체(또는 컬렉션 전체)가 **하나의 PostgreSQL 컨테이너를 공유**하도록 구성합니다.

```mermaid
flowchart LR
    Col["xUnit Collection<br/>[Collection('ApiTests')]"] --> Fac["OrderApiFactory<br/>(IAsyncLifetime)"]
    Fac --> PG["Testcontainers<br/>PostgreSQL 16 컨테이너"]
    Fac --> Host["WebApplicationFactory&lt;Program&gt;<br/>(인프로세스 TestServer)"]
    T1["OrdersEndpointTests"] --> Fac
    T2["CustomersEndpointTests"] --> Fac
```

### 커스텀 `OrderApiFactory` 구현

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Testcontainers.PostgreSql;

namespace OrderApi.IntegrationTests;

public sealed class OrderApiFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .WithDatabase("orderdb_test")
        .WithUsername("postgres")
        .WithPassword("postgres")
        .Build();

    public string ConnectionString => _postgres.GetConnectionString();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");

        builder.ConfigureTestServices(services =>
        {
            // 기존 AppDbContext 등록 제거 후 Testcontainers 연결 문자열로 교체
            services.RemoveAll<DbContextOptions<AppDbContext>>();
            services.AddDbContext<AppDbContext>(options =>
                options.UseNpgsql(_postgres.GetConnectionString()));

            // 필요 시 테스트용 인증 핸들러 등록
            services.AddAuthentication(TestAuthHandler.SchemeName)
                .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>(
                    TestAuthHandler.SchemeName, _ => { });
        });
    }

    public async Task InitializeAsync()
    {
        await _postgres.StartAsync();

        // DB 마이그레이션 1회 적용
        using var scope = Services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await db.Database.MigrateAsync();
    }

    public new async Task DisposeAsync()
    {
        await _postgres.DisposeAsync();
    }
}

[CollectionDefinition(Name)]
public sealed class ApiTestCollection : ICollectionFixture<OrderApiFactory>
{
    public const string Name = "ApiTests";
}
```

### 인증 우회용 `TestAuthHandler`

`[Authorize]`가 붙은 엔드포인트를 테스트할 때 매번 실제 JWT 발급 서버를 거칠 필요는 없습니다. 테스트 호스트 전용 `AuthenticationHandler`를 등록하면 원하는 사용자 클레임으로 간편하게 호출할 수 있습니다.

```csharp
using System.Security.Claims;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

public sealed class TestAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    public const string SchemeName = "Test";

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        var userId = Request.Headers.TryGetValue("X-Test-UserId", out var val)
            ? val.ToString()
            : "test-user-1";

        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, userId),
            new Claim(ClaimTypes.Name, userId),
            new Claim(ClaimTypes.Role, "Customer")
        };

        var identity = new ClaimsIdentity(claims, SchemeName);
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, SchemeName);

        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}
```

---

## 15.4 테스트 간 데이터 격리 전략

컨테이너를 공유할 때는 이전 테스트가 넣은 데이터가 다음 테스트에 영향을 주지 않도록 격리해야 합니다. 대표적인 두 가지 전략은 다음과 같습니다.

1. **테이블 초기화 (`TRUNCATE ... CASCADE` 또는 `Respawn` 패키지)**: 테스트 시작 전(`InitializeAsync`)에 데이터만 비웁니다. HTTP 요청이 실제로 DB에 커밋되는 과정을 그대로 검증하므로 **통합 테스트에 가장 권장됩니다.**
2. **테스트별 고유 데이터 생성**: 각 테스트가 `Guid.NewGuid()` 기반의 고유 ID와 이메일을 생성해 충돌을 피합니다.

`AppDbContext`를 직접 `TRUNCATE`하는 간단한 헬퍼 메서드를 `OrderApiFactory`에 추가할 수 있습니다.

```csharp
public async Task ResetDatabaseAsync()
{
    using var scope = Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.ExecuteSqlRawAsync(
        """TRUNCATE TABLE "OrderItems", "Orders" RESTART IDENTITY CASCADE;""");
}
```

---

## 15.5 실제 통합 테스트 작성 예시

xUnit의 `[Fact]`(단일 케이스)와 `[Theory]` + `[InlineData]`(파라미터화 테스트)를 활용해 주문 생성, 조회, 유효성 검증 실패 케이스를 모두 검증합니다.

```csharp
using System.Net;
using System.Net.Http.Json;
using FluentAssertions;

namespace OrderApi.IntegrationTests;

[Collection(ApiTestCollection.Name)]
public sealed class OrdersEndpointTests(OrderApiFactory factory) : IAsyncLifetime
{
    private readonly HttpClient _client = factory.CreateClient();

    public Task InitializeAsync() => factory.ResetDatabaseAsync();
    public Task DisposeAsync() => Task.CompletedTask;

    [Fact]
    public async Task CreateOrder_ReturnsCreated_AndPersistsInPostgres()
    {
        // Arrange
        var request = new CreateOrderRequest(
            CustomerEmail: "kim@example.com",
            Amount: 45_000m,
            Currency: "KRW");

        // Act
        var postResponse = await _client.PostAsJsonAsync("/api/orders", request);

        // Assert: HTTP 응답 검증
        postResponse.StatusCode.Should().Be(HttpStatusCode.Created);
        var created = await postResponse.Content.ReadFromJsonAsync<OrderResponse>();
        created.Should().NotBeNull();
        created!.Amount.Should().Be(45_000m);

        // Assert: 실제 DB 영속성 및 GET 엔드포인트 검증
        var getResponse = await _client.GetAsync($"/api/orders/{created.Id}");
        getResponse.StatusCode.Should().Be(HttpStatusCode.OK);
        var fetched = await getResponse.Content.ReadFromJsonAsync<OrderResponse>();
        fetched!.CustomerEmail.Should().Be("kim@example.com");
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1000)]
    public async Task CreateOrder_WithInvalidAmount_ReturnsBadRequest(decimal invalidAmount)
    {
        // Arrange
        var request = new CreateOrderRequest("kim@example.com", invalidAmount, "KRW");

        // Act
        var response = await _client.PostAsJsonAsync("/api/orders", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task GetOrder_WhenNotFound_Returns404()
    {
        var response = await _client.GetAsync($"/api/orders/{Guid.NewGuid()}");
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);
    }
}
```

### 외부 HTTP 의존성 스텁 교체

외부 결제 API(`IPaymentClient`)처럼 테스트에서 실제 네트워크를 타면 안 되는 의존성은 `ConfigureTestServices`에서 테스트용 스텁이나 `WireMock.Net`으로 교체합니다.

```csharp
services.RemoveAll<IPaymentClient>();
services.AddScoped<IPaymentClient, FakePaymentClient>();
```

---

## 15.6 테스트 실행 및 CI 워크플로

### 로컬 실행

Docker Desktop(또는 Colima/Rancher Desktop)이 실행 중인 상태에서 `dotnet test`를 실행합니다.

```bash
dotnet test --logger "console;verbosity=normal"
```

```text
[xUnit.net 00:00:00.00] xUnit.net VSTest Adapter v2.8.2
[xUnit.net 00:00:03.41] Starting:    OrderApi.IntegrationTests
  통과 OrderApi.IntegrationTests.OrdersEndpointTests.CreateOrder_ReturnsCreated_AndPersistsInPostgres [412 ms]
  통과 OrderApi.IntegrationTests.OrdersEndpointTests.CreateOrder_WithInvalidAmount_ReturnsBadRequest(invalidAmount: 0) [38 ms]
  통과 OrderApi.IntegrationTests.OrdersEndpointTests.CreateOrder_WithInvalidAmount_ReturnsBadRequest(invalidAmount: -1000) [21 ms]
  통과 OrderApi.IntegrationTests.OrdersEndpointTests.GetOrder_WhenNotFound_Returns404 [19 ms]
테스트 실행 성공.
총 테스트 수: 4
     통과: 4
```

### GitHub Actions CI 예시

`ubuntu-latest` 러너에는 Docker가 기본 설치되어 있어 별도 설정 없이 Testcontainers가 그대로 동작합니다.

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'
      - name: Restore & Test
        run: dotnet test --configuration Release
```

---

## 15.7 모범 사례와 흔한 실수

| 구분 | 권장 사항 | 피해야 할 실수 |
| :--- | :--- | :--- |
| DB 테스트 환경 | Testcontainers PostgreSQL | EF Core InMemory DB만 믿고 배포 |
| 컨테이너 수명 | `ICollectionFixture<T>`로 컬렉션당 1개 공유 | 테스트 메서드마다 새 컨테이너 기동 |
| 데이터 격리 | 테스트 시작 전 `TRUNCATE` 또는 `Respawn` | 이전 테스트가 남긴 데이터에 의존하는 테스트 순서 |
| 외부 HTTP | `ConfigureTestServices`에서 스텁/WireMock 교체 | CI에서 실제 외부 결제/문자 API 호출 |
| 단언문 | 상태 코드 + 응답 본문 + DB 상태 함께 검증 | HTTP `200` 여부만 확인 |

---

## 요약

1. EF Core `InMemory`는 제약 조건과 SQL 동작을 재현하지 못하므로, 통합 테스트에서는 **Testcontainers for .NET**으로 실제 PostgreSQL 컨테이너를 사용하세요.
2. **`WebApplicationFactory<Program>`** 을 사용하면 별도 서버 배포 없이 인프로세스에서 미들웨어, 인증, 직렬화, DI 컨테이너 전체를 검증할 수 있습니다.
3. **`ICollectionFixture<OrderApiFactory>`** 로 컨테이너를 공유하고 `ResetDatabaseAsync()`로 테스트 간 상태를 초기화하면 **속도와 격리성**을 모두 확보할 수 있습니다.
4. GitHub Actions 같은 CI 러너는 Docker가 기본 제공되므로 로컬과 동일한 통합 테스트를 자동 실행할 수 있습니다.

---

## 연습문제

1. `OrderApiFactory`에 `Testcontainers.Redis` 컨테이너까지 추가해 캐싱 레이어(`IDistributedCache`)가 실제로 동작하는 통합 테스트를 작성해 보세요.
2. `ResetDatabaseAsync()`를 직접 작성한 SQL 대신 **`Respawn`** 패키지를 사용하도록 리팩터링해 보세요.
3. `TestAuthHandler`에 `X-Test-Role` 헤더를 지원하도록 확장하고, `Admin` 권한이 필요한 삭제 API에 일반 사용자가 접근할 때 `403 Forbidden`이 반환되는지 검증하는 테스트를 추가하세요.
4. `OrdersEndpointTests`에 동일한 `OrderNumber`로 두 번 주문을 생성할 때 PostgreSQL의 `UNIQUE` 제약 조건 위반이 올바르게 `409 Conflict`로 변환되는지 검증하는 테스트를 작성해 보세요.

---

[◀ 이전: 14장. 로깅, OpenTelemetry, 헬스체크](ch14-로깅_OpenTelemetry_헬스체크.md) | [📖 목차](00-목차.md) | [다음: 16장. 보안, CORS, Rate Limiting ▶](ch16-보안_CORS_RateLimiting.md)
