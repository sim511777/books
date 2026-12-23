# 16장. 보안: CORS, Rate Limiting, 보안 헤더, HTTPS/HSTS

[◀ 이전: 15장. 테스트 전략: xUnit과 Testcontainers](ch15-테스트전략_xUnit과Testcontainers.md) | [📖 목차](00-목차.md) | [다음: 17장. Docker 배포와 AOT 최적화 ▶](ch17-Docker배포와AOT최적화.md)

---

인증(Authentication)과 인가(Authorization)를 완벽히 구현하더라도 웹 애플리케이션은 여전히 다양한 공격 표면에 노출됩니다. 악성 사이트의 교차 출처 요청, 무차별 대입(Brute-force) 및 DoS 공격, CSRF(Cross-Site Request Forgery), 클릭재킹(Clickjacking), SSL 스트리핑 등이 대표적입니다.

이 장에서는 .NET 8/9의 ASP.NET Core에 기본 내장된 보안 기능을 중심으로 **CORS**, **Rate Limiting**, **Antiforgery(CSRF 방어)**, **보안 응답 헤더**, **HTTPS/HSTS**를 실무 수준으로 설정하는 방법을 다룹니다.

---

## 1. CORS (Cross-Origin Resource Sharing)

브라우저는 보안상의 이유로 **동일 출처 정책(Same-Origin Policy, SOP)** 을 적용합니다. 프로토콜(`https`), 호스트(`api.example.com`), 포트(`443`) 중 하나라도 다르면 교차 출처(Cross-Origin) 요청으로 간주합니다.

```mermaid
sequenceDiagram
    participant Browser as 브라우저 (https://app.example.com)
    participant API as ASP.NET Core API (https://api.example.com)

    Browser->>API: OPTIONS /api/devices (Preflight)<br/>Origin: https://app.example.com<br/>Access-Control-Request-Method: POST
    API-->>Browser: 204 No Content<br/>Access-Control-Allow-Origin: https://app.example.com<br/>Access-Control-Allow-Methods: GET, POST, PUT, DELETE
    Browser->>API: POST /api/devices (실제 요청)
    API-->>Browser: 201 Created<br/>Access-Control-Allow-Origin: https://app.example.com
```

### 1.1 Named Policy 등록 및 환경별 분리

운영 환경에서는 `AllowAnyOrigin()`을 피하고, `appsettings.json`을 통해 허용 출처를 명시적으로 주입합니다.

```json
{
  "Cors": {
    "AllowedOrigins": [
      "https://dashboard.example.com",
      "https://admin.example.com"
    ]
  }
}
```

```csharp
// Program.cs
const string FrontendCorsPolicy = "FrontendCors";

var allowedOrigins = builder.Configuration
    .GetSection("Cors:AllowedOrigins")
    .Get<string[]>() ?? [];

builder.Services.AddCors(options =>
{
    options.AddPolicy(FrontendCorsPolicy, policy =>
    {
        policy
            .WithOrigins(allowedOrigins)
            .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE")
            .WithHeaders("Content-Type", "Authorization", "X-Correlation-Id")
            .WithExposedHeaders("X-Pagination", "Retry-After")
            .AllowCredentials()
            .SetPreflightMaxAge(TimeSpan.FromMinutes(10));
    });

    // 공개 읽기 전용 API처럼 인증 정보가 없는 엔드포인트용 정책
    options.AddPolicy("PublicReadOnly", policy =>
    {
        policy
            .AllowAnyOrigin()
            .WithMethods("GET")
            .WithHeaders("Accept");
    });
});
```

> [!WARNING]
> `AllowAnyOrigin()`과 `AllowCredentials()`는 동시에 사용할 수 없습니다. ASP.NET Core는 런타임에 `InvalidOperationException`을 발생시킵니다. 쿠키나 `Authorization` 헤더를 동반하는 크로스 오리진 요청은 반드시 `WithOrigins(...)`로 출처를 명시해야 합니다.

### 1.2 미들웨어 순서와 엔드포인트별 적용

`UseCors()`는 반드시 `UseRouting()`(Minimal API에서는 암시적) 이후, `UseAuthentication()` / `UseAuthorization()` 및 엔드포인트 매핑 이전에 위치해야 합니다.

```csharp
var app = builder.Build();

app.UseHttpsRedirection();
app.UseCors(FrontendCorsPolicy);
app.UseAuthentication();
app.UseAuthorization();

// 특정 엔드포인트에만 다른 정책 적용
app.MapGet("/api/public/status", () => Results.Ok(new { status = "healthy" }))
   .RequireCors("PublicReadOnly");

// 특정 엔드포인트에서 CORS 비활성화
app.MapGet("/internal/metrics", () => Results.Text("ok"))
   .DisableCors();
```

### 1.3 개발 환경 서브도메인 와일드카드

멀티 테넌트 SaaS처럼 서브도메인이 동적으로 바뀌는 경우 `SetIsOriginAllowedToAllowWildcardSubdomains()`를 활용할 수 있습니다.

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("MultiTenant", policy =>
    {
        policy.WithOrigins("https://*.example.com")
              .SetIsOriginAllowedToAllowWildcardSubdomains()
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials();
    });
});
```

---

## 2. 내장 Rate Limiting (`AddRateLimiter`)

.NET 7부터 도입되고 .NET 8/9에서 안정화된 `Microsoft.AspNetCore.RateLimiting` 미들웨어는 별도의 외부 패키지 없이 4가지 핵심 알고리즘을 제공합니다.

| 알고리즘 | 특징 | 적합한 시나리오 |
| --- | --- | --- |
| **Fixed Window** | 고정된 시간 창 내 최대 요청 수 제한 | 단순 API 할당량 제한 |
| **Sliding Window** | 시간 창을 세그먼트로 분할해 경계 스파이크 완화 | 일반 웹 API 및 로그인 엔드포인트 |
| **Token Bucket** | 일정 속도로 토큰 보충, 순간 버스트(Burst) 허용 | 대시보드 조회, 모바일 앱 동기화 |
| **Concurrency** | 동시 처리 중인 요청 수 자체를 제한 | 리소스 집약적 리포트 생성, AI/변환 작업 |

### 2.1 네 가지 알고리즘과 GlobalLimiter 구성

```csharp
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    // 기본 거부 상태 코드는 503이므로 429 Too Many Requests로 명시
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    // 거부 시 표준 ProblemDetails 및 Retry-After 헤더 반환
    options.OnRejected = async (context, cancellationToken) =>
    {
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        {
            context.HttpContext.Response.Headers.RetryAfter =
                ((int)retryAfter.TotalSeconds).ToString();
        }

        context.HttpContext.Response.ContentType = "application/problem+json";
        await context.HttpContext.Response.WriteAsJsonAsync(new
        {
            type = "https://tools.ietf.org/html/rfc6585#section-4",
            title = "Too Many Requests",
            status = StatusCodes.Status429TooManyRequests,
            detail = "요청 한도를 초과했습니다. 잠시 후 다시 시도해 주세요."
        }, cancellationToken);
    };

    // 1) Fixed Window: 1분당 60건
    options.AddFixedWindowLimiter("fixed", limiter =>
    {
        limiter.PermitLimit = 60;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        limiter.QueueLimit = 5;
    });

    // 2) Sliding Window: 1분 창을 6개 세그먼트(10초 단위)로 분할
    options.AddSlidingWindowLimiter("sliding", limiter =>
    {
        limiter.PermitLimit = 30;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.SegmentsPerWindow = 6;
        limiter.QueueLimit = 0;
    });

    // 3) Token Bucket: 최대 20토큰, 10초마다 5토큰 보충
    options.AddTokenBucketLimiter("token", limiter =>
    {
        limiter.TokenLimit = 20;
        limiter.ReplenishmentPeriod = TimeSpan.FromSeconds(10);
        limiter.TokensPerPeriod = 5;
        limiter.AutoReplenishment = true;
        limiter.QueueLimit = 2;
    });

    // 4) Concurrency: 동시 실행 최대 5건
    options.AddConcurrencyLimiter("heavy", limiter =>
    {
        limiter.PermitLimit = 5;
        limiter.QueueLimit = 10;
        limiter.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
    });

    // 사용자(JWT sub) 또는 IP 기준 파티션 전역 제한
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
    {
        var partitionKey = httpContext.User.FindFirst("sub")?.Value
            ?? httpContext.Connection.RemoteIpAddress?.ToString()
            ?? "anonymous";

        return RateLimitPartition.GetFixedWindowLimiter(
            partitionKey,
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 120,
                Window = TimeSpan.FromMinutes(1),
                QueueLimit = 0
            });
    });
});
```

### 2.2 엔드포인트 적용 및 동작 확인

```csharp
app.UseRateLimiter();

app.MapPost("/api/auth/login", () => Results.Ok(new { message = "ok" }))
   .RequireRateLimiting("sliding");

app.MapGet("/api/reports/export", async (CancellationToken ct) =>
{
    await Task.Delay(500, ct);
    return Results.Ok(new { exported = true });
}).RequireRateLimiting("heavy");

app.MapGet("/health/live", () => Results.Ok("live"))
   .DisableRateLimiting();
```

한도를 초과했을 때의 응답 예시는 다음과 같습니다.

```text
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json; charset=utf-8
Retry-After: 42

{
  "type": "https://tools.ietf.org/html/rfc6585#section-4",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "요청 한도를 초과했습니다. 잠시 후 다시 시도해 주세요."
}
```

> [!TIP]
> 리버스 프록시(Nginx, Cloudflare, Kubernetes Ingress) 뒤에서 운영한다면 `RemoteIpAddress`가 프록시 IP로 찍히지 않도록 `UseForwardedHeaders()`를 `UseRateLimiter()`보다 먼저 호출하세요. 또한 다중 인스턴스 환경에서 전역 한도를 정확히 공유해야 한다면 Redis 기반 분산 Rate Limiter(또는 API Gateway 레벨 제한)를 병행합니다.

---

## 3. Antiforgery (CSRF 방어)

JWT를 `Authorization: Bearer` 헤더로 전달하는 순수 API는 브라우저가 토큰을 자동 첨부하지 않으므로 CSRF 위험이 낮습니다. 하지만 **인증 쿠키**를 사용하거나 **Minimal API에서 폼 데이터(`IFormFile`, `[FromForm]`)** 를 처리하는 경우 반드시 Antiforgery 토큰을 검증해야 합니다.

.NET 8부터는 Minimal API에 `UseAntiforgery()`가 기본 통합되어 폼 바인딩 엔드포인트에서 Antiforgery 검증을 자동으로 수행합니다.

```csharp
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-XSRF-TOKEN";
    options.Cookie.Name = "__Host-Antiforgery";
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.Strict;
});

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.UseAntiforgery();

// SPA 클라이언트가 초기 로드 시 CSRF 토큰을 발급받는 엔드포인트
app.MapGet("/api/antiforgery/token", (IAntiforgery antiforgery, HttpContext context) =>
{
    var tokens = antiforgery.GetAndStoreTokens(context);
    return Results.Ok(new { requestToken = tokens.RequestToken });
}).AllowAnonymous();

// 폼 업로드 엔드포인트 (자동으로 Antiforgery 검증 수행)
app.MapPost("/api/files/upload", async (IFormFile file) =>
{
    return Results.Ok(new { file.FileName, file.Length });
});

// 순수 JSON API 등 검증이 불필요한 폼 엔드포인트만 예외 처리
app.MapPost("/api/webhooks/partner", () => Results.Ok())
   .DisableAntiforgery();
```

> [!NOTE]
> 쿠키 이름에 `__Host-` 접두사를 붙이면 브라우저는 `Secure`, `Path=/`, `Domain` 미지정 조건을 강제하여 서브도메인에서의 쿠키 주입 공격을 차단합니다.

---

## 4. 보안 응답 헤더(Security Headers)

브라우저가 응답을 해석할 때의 보안 동작을 제어하는 응답 헤더는 커스텀 미들웨어로 간단히 일괄 주입할 수 있습니다.

```csharp
// Middleware/SecurityHeadersMiddleware.cs
namespace MyApi.Middleware;

public sealed class SecurityHeadersMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var headers = context.Response.Headers;

        // MIME 스니핑 방지
        headers["X-Content-Type-Options"] = "nosniff";
        // 클릭재킹 방지 (iframe 삽입 차단)
        headers["X-Frame-Options"] = "DENY";
        // 외부 이동 시 Referer 경로 노출 최소화
        headers["Referrer-Policy"] = "strict-origin-when-cross-origin";
        // 불필요한 브라우저 권한 차단
        headers["Permissions-Policy"] = "camera=(), microphone=(), geolocation=()";
        // 순수 API 응답용 엄격한 CSP
        headers["Content-Security-Policy"] = "default-src 'none'; frame-ancestors 'none'";
        // Kestrel Server 헤더 제거
        headers.Remove("Server");

        await next(context);
    }
}
```

Kestrel 수준에서 `Server` 헤더를 아예 내려보내지 않도록 설정할 수도 있습니다.

```csharp
builder.WebHost.ConfigureKestrel(kestrel =>
{
    kestrel.AddServerHeader = false;
});
```

미들웨어 등록:

```csharp
app.UseMiddleware<SecurityHeadersMiddleware>();
```

---

## 5. HTTPS 강제와 HSTS

### 5.1 개발·운영 환경별 HTTPS/HSTS 설정

**HSTS(HTTP Strict Transport Security)** 는 브라우저에게 지정된 기간 동안 해당 도메인에 무조건 HTTPS로만 접속하도록 지시합니다.

```csharp
builder.Services.AddHsts(options =>
{
    options.Preload = true;
    options.IncludeSubDomains = true;
    options.MaxAge = TimeSpan.FromDays(365);
    // 로컬 루프백 호스트는 제외
    options.ExcludedHosts.Add("localhost");
    options.ExcludedHosts.Add("127.0.0.1");
});

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    // 운영 환경에서만 HSTS 헤더 전송
    app.UseHsts();
}

app.UseHttpsRedirection();
```

### 5.2 리버스 프록시 환경에서의 `ForwardedHeaders`

컨테이너 환경에서는 TLS 종료(TLS Termination)를 Nginx, AWS ALB, Envoy 등의 리버스 프록시가 담당하고 내부 트래픽은 HTTP로 전달되는 경우가 많습니다. 이때 `ForwardedHeadersMiddleware`를 설정하지 않으면 `UseHttpsRedirection()`이 무한 리다이렉트를 일으키거나 `Request.IsHttps`가 항상 `false`가 됩니다.

```csharp
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders =
        ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;

    // Kubernetes 등 내부 프록시 IP가 동적인 경우 신뢰 네트워크를 명시적으로 지정
    options.KnownNetworks.Clear();
    options.KnownProxies.Clear();
    // 운영 환경에서는 실제 VPC/Pod CIDR만 추가하는 것이 안전합니다.
});

var app = builder.Build();

app.UseForwardedHeaders();
```

---

## 6. 흔한 보안 실수와 점검 체크리스트

| 실수 | 위험 | 해결책 |
| --- | --- | --- |
| 운영에서 `AllowAnyOrigin()` + 인증 토큰 사용 | 악성 사이트에서 사용자 권한 API 호출 가능 | `WithOrigins(...)`로 출처 명시 |
| `RejectionStatusCode` 기본값(503) 방치 | 클라이언트/모니터링이 서버 장애로 오인 | `Status429TooManyRequests` + `Retry-After` 지정 |
| `UseCors()`를 `UseAuthorization()` 뒤에 배치 | Preflight(`OPTIONS`) 요청이 401/403으로 실패 | `UseCors()` → `UseAuthentication()` → `UseAuthorization()` 순서 유지 |
| 개발 환경에서 `UseHsts()` 활성화 | `localhost`가 HTTPS로 고정되어 테스트 불편 | `!app.Environment.IsDevelopment()` 조건 적용 |
| `ForwardedHeaders` 미설정 | Rate Limit 키가 모두 프록시 IP로 집중 | `UseForwardedHeaders()`를 파이프라인 최상단에 배치 |

---

## 요약

1. **CORS**는 `WithOrigins(...)`로 허용 출처를 제한하고, `UseAuthentication()` 이전에 배치해 Preflight 요청이 통과되도록 합니다.
2. **Rate Limiting**은 내장 `AddRateLimiter`의 Fixed/Sliding Window, Token Bucket, Concurrency 알고리즘과 `PartitionedRateLimiter`로 계층화하며, 거부 시 `429`와 `Retry-After`를 반환합니다.
3. **Antiforgery**는 쿠키 인증 및 폼 업로드 시 CSRF를 차단하며, .NET 8/9 Minimal API에서는 `UseAntiforgery()`로 자동 검증됩니다.
4. **보안 헤더**(`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `CSP`)와 **Kestrel `AddServerHeader = false`** 로 불필요한 정보 노출을 줄입니다.
5. **HTTPS/HSTS**는 운영 환경에서만 활성화하고, 리버스 프록시 뒤에서는 `UseForwardedHeaders()`를 최우선으로 적용합니다.

---

## 연습문제

1. `appsettings.Development.json`에서는 `http://localhost:5173`을, `appsettings.Production.json`에서는 `https://app.example.com`만 허용하도록 Named CORS 정책을 구성하고, `curl -X OPTIONS`로 Preflight 응답 헤더를 확인해 보세요.
2. 로그인 엔드포인트(`POST /api/auth/login`)에는 IP 기준 **Sliding Window(1분 5회)**, 일반 조회 API에는 사용자 ID 기준 **Token Bucket(최대 30, 10초당 10 보충)** 을 적용한 뒤 연속 요청으로 `429` 응답과 `Retry-After` 헤더를 검증하세요.
3. `SecurityHeadersMiddleware`에 `WebApplicationFactory` 통합 테스트를 작성하여 응답 헤더에 `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`가 포함되고 `Server` 헤더가 제거되었는지 검증하세요.

---

[◀ 이전: 15장. 테스트 전략: xUnit과 Testcontainers](ch15-테스트전략_xUnit과Testcontainers.md) | [📖 목차](00-목차.md) | [다음: 17장. Docker 배포와 AOT 최적화 ▶](ch17-Docker배포와AOT최적화.md)
