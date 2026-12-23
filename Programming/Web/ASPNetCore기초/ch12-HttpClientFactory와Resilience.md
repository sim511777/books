# 12장. HttpClientFactory와 Resilience

[◀ 이전: 11장. 캐싱과 Redis 연동](ch11-캐싱과Redis연동.md) | [📖 목차](00-목차.md) | [다음: 13장. SignalR과 백그라운드 서비스 ▶](ch13-SignalR과백그라운드서비스.md)

---

현대적인 웹 백엔드는 결제 게이트웨이, 배송 조회, 인증 서버, 다른 마이크로서비스 등 수많은 외부 HTTP API와 통신합니다. 네트워크는 언제나 지연되거나 일시적으로 실패할 수 있기 때문에, 외부 호출 코드는 단순히 `GetAsync`를 부르는 수준을 넘어 **커넥션 풀링**, **DNS 갱신**, **타임아웃**, **재시도**, **서킷 브레이커**까지 갖추어야 합니다.

이 장에서는 .NET 8/9 환경에서 `IHttpClientFactory`로 HTTP 클라이언트를 안전하게 관리하는 방법과, `Microsoft.Extensions.Http.Resilience`(Polly v8 기반)로 복원력 있는 외부 API 클라이언트를 구축하는 방법을 다룹니다.

---

## 12.1 `new HttpClient()`의 두 가지 함정

초보자가 가장 자주 저지르는 실수는 요청마다 `using var client = new HttpClient();`를 생성하는 것입니다. 반대로 정적 필드(`static readonly HttpClient`)에 영구적으로 보관해도 운영 환경에서는 문제가 발생합니다.

| 방식 | 발생하는 문제 | 원인 |
| :--- | :--- | :--- |
| 요청마다 `new HttpClient()` | **소켓 고갈 (`SocketException`)** | `Dispose()` 후에도 OS TCP 소켓이 `TIME_WAIT` 상태로 최대 240초간 남아 가용 포트를 소진함 |
| `static readonly HttpClient` | **DNS 변경 미반영** | `HttpClient` 내부의 커넥션이 영구적으로 유지되어, 대상 서버의 IP가 바뀌어도 기존 IP로 계속 요청함 |

```csharp
// 나쁜 예 1: 요청마다 생성하여 소켓 고갈 유발
public async Task<string> GetBadAsync(string url)
{
    using var client = new HttpClient();
    return await client.GetStringAsync(url);
}
```

.NET Core 2.1 이후 기본 핸들러인 `SocketsHttpHandler`의 `PooledConnectionLifetime`을 직접 설정하면 정적 `HttpClient`의 DNS 문제를 완화할 수 있지만, 실무에서는 DI 통합, 로깅, 핸들러 체이닝, Resilience 파이프라인 연동을 위해 **`IHttpClientFactory`** 를 사용하는 것이 표준입니다.

---

## 12.2 `IHttpClientFactory`의 동작 원리

`IHttpClientFactory`는 `HttpClient` 인스턴스 자체를 풀링하는 것이 아니라, 내부의 **`HttpMessageHandler`(`SocketsHttpHandler`) 체인을 풀링하고 주기적으로 교체(rotation)** 합니다.

```mermaid
flowchart LR
    A["OrderService"] --> B["HttpClient<br/>(가벼운 래퍼, 매번 생성 가능)"]
    B --> C["DelegatingHandler 체인<br/>(로깅 / 인증 / Resilience)"]
    C --> D["Active Handler Pool<br/>(SocketsHttpHandler, 기본 수명 2분)"]
    D -. "수명 만료 시 이동" .-> E["Expired Handler Queue<br/>(참조 해제 후 Dispose)"]
    D --> F["외부 API 서버"]
```

- **기본 핸들러 수명(`HandlerLifetime`)**: 2분입니다. 2분이 지나면 새 요청은 새로 생성된 핸들러(새 DNS 조회 결과 반영)를 사용하고, 기존 핸들러는 진행 중인 요청이 모두 끝난 뒤 정리됩니다.
- **`HttpClient`를 `Dispose()`해도 안전함**: `IHttpClientFactory`가 반환한 `HttpClient`는 내부 핸들러의 소유권을 갖지 않으므로, 폐기하더라도 실제 소켓 풀은 그대로 유지됩니다.
- **자동 로깅**: 기본 로깅 핸들러가 요청/응답 상태 코드와 소요 시간을 기록합니다.

---

## 12.3 `IHttpClientFactory` 등록 방식 3가지

ASP.NET Core에서는 목적에 따라 세 가지 방식으로 `HttpClient`를 등록할 수 있습니다.

### 1. Basic Client

가장 단순한 형태로, `IHttpClientFactory`를 직접 주입받아 `CreateClient()`를 호출합니다.

```csharp
// Program.cs
builder.Services.AddHttpClient();

// Service
public sealed class SimpleFetcher(IHttpClientFactory httpClientFactory)
{
    public async Task<string> FetchAsync(string url, CancellationToken ct)
    {
        var client = httpClientFactory.CreateClient();
        return await client.GetStringAsync(url, ct);
    }
}
```

### 2. Named Client

특정 이름별로 기본 주소(`BaseAddress`), 타임아웃, 기본 헤더를 미리 구성합니다. 문자열 키 오타가 발생하기 쉽다는 단점이 있습니다.

```csharp
// Program.cs
builder.Services.AddHttpClient("GitHub", client =>
{
    client.BaseAddress = new Uri("https://api.github.com/");
    client.DefaultRequestHeaders.Add("Accept", "application/vnd.github+json");
    client.DefaultRequestHeaders.Add("User-Agent", "OrderApi/1.0");
});

// 사용 시
var client = httpClientFactory.CreateClient("GitHub");
```

### 3. Typed Client (권장)

특정 서비스 클래스에 `HttpClient`를 강타입으로 주입하는 방식입니다. 문자열 키가 없고, 캡슐화와 단위 테스트가 깔끔해 **실무에서 가장 권장됩니다.**

```csharp
public sealed record PaymentRequest(Guid OrderId, decimal Amount, string Currency);
public sealed record PaymentResponse(string TransactionId, string Status);

public interface IPaymentClient
{
    Task<PaymentResponse?> ChargeAsync(PaymentRequest request, CancellationToken ct = default);
}

public sealed class PaymentClient(
    HttpClient httpClient,
    ILogger<PaymentClient> logger) : IPaymentClient
{
    public async Task<PaymentResponse?> ChargeAsync(
        PaymentRequest request,
        CancellationToken ct = default)
    {
        logger.LogInformation("결제 요청 시작: OrderId={OrderId}, Amount={Amount}",
            request.OrderId, request.Amount);

        using var response = await httpClient.PostAsJsonAsync("v1/payments", request, ct);
        response.EnsureSuccessStatusCode();

        return await response.Content.ReadFromJsonAsync<PaymentResponse>(ct);
    }
}
```

등록 코드는 다음과 같습니다. `AddHttpClient<IPaymentClient, PaymentClient>()`는 내부적으로 `PaymentClient`를 **Transient** 수명으로 등록합니다.

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>((sp, client) =>
{
    var options = sp.GetRequiredService<IOptions<PaymentOptions>>().Value;
    client.BaseAddress = new Uri(options.BaseUrl);
    client.DefaultRequestHeaders.Add("X-Api-Key", options.ApiKey);
});
```

> **주의**: `Typed Client`는 내부적으로 `Transient`로 등록됩니다. 이를 `Singleton` 서비스의 생성자에 직접 주입하면 핸들러가 영구히 붙잡혀 DNS 갱신이 동작하지 않는 **Captive Dependency** 버그가 발생합니다. `Singleton`에서 외부 호출이 필요하다면 `IHttpClientFactory`를 직접 주입받아 호출 시점에 `CreateClient()`를 사용하세요.

---

## 12.4 `DelegatingHandler`로 횡단 관심사 분리

인증 토큰 첨부, `X-Correlation-Id` 헤더 전파, 요청/응답 측정과 같은 공통 로직은 `DelegatingHandler`로 분리하면 각 Typed Client 코드가 깔끔해집니다.

```csharp
public sealed class CorrelationIdHandler(IHttpContextAccessor httpContextAccessor)
    : DelegatingHandler
{
    private const string HeaderName = "X-Correlation-Id";

    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var correlationId = httpContextAccessor.HttpContext?
            .Request.Headers[HeaderName].FirstOrDefault()
            ?? Guid.NewGuid().ToString("N");

        request.Headers.TryAddWithoutValidation(HeaderName, correlationId);
        return base.SendAsync(request, cancellationToken);
    }
}
```

DI 등록 시 `DelegatingHandler`는 반드시 **Transient**로 등록하고, `AddHttpMessageHandler<T>()`로 파이프라인에 연결합니다.

```csharp
builder.Services.AddHttpContextAccessor();
builder.Services.AddTransient<CorrelationIdHandler>();

builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.AddHttpMessageHandler<CorrelationIdHandler>();
```

---

## 12.5 `Microsoft.Extensions.Http.Resilience`와 Polly v8

.NET 8부터는 구형 `Microsoft.Extensions.Http.Polly` 대신, **Polly v8** 위에 구축된 공식 패키지 `Microsoft.Extensions.Http.Resilience` 사용이 권장됩니다.

```bash
dotnet add package Microsoft.Extensions.Http.Resilience
```

### 표준 파이프라인: `AddStandardResilienceHandler()`

가장 빠르게 복원력을 적용하는 방법은 `AddStandardResilienceHandler()`를 체이닝하는 것입니다. 이 메서드 하나가 프로덕션에서 검증된 5단계 전략을 올바른 순서로 구성합니다.

```mermaid
flowchart LR
    Req["HTTP 요청"] --> RL["1. Rate Limiter<br/>(동시 요청 수 제한)"]
    RL --> TT["2. Total Timeout<br/>(전체 시도 제한, 기본 30초)"]
    TT --> RT["3. Retry<br/>(지수 백오프 + 지터, 기본 3회)"]
    RT --> CB["4. Circuit Breaker<br/>(실패율 임계치 초과 시 차단)"]
    CB --> AT["5. Attempt Timeout<br/>(단일 시도 제한, 기본 10초)"]
    AT --> Net["외부 API"]
```

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.AddHttpMessageHandler<CorrelationIdHandler>()
.AddStandardResilienceHandler();
```

이 순서가 중요한 이유는 다음과 같습니다.

1. **Retry가 Circuit Breaker 바깥에 위치**: 서킷이 열려 있으면(`BrokenCircuitException`) 불필요하게 재시도하지 않고 즉시 실패합니다.
2. **Attempt Timeout이 가장 안쪽에 위치**: 재시도 1회마다 독립적인 타임아웃(기본 10초)을 적용해, 응답이 느린 요청 하나가 전체를 멈추지 않도록 합니다.
3. **Total Timeout이 Retry 바깥에 위치**: 재시도와 백오프 대기 시간을 모두 합친 총 시간이 기본 30초를 넘지 않도록 보장합니다.

### 기본값 커스터마이징과 `appsettings.json` 바인딩

외부 API의 특성에 따라 타임아웃이나 재시도 횟수를 조정해야 합니다. 코드에서 직접 설정하거나 설정 파일에 바인딩할 수 있습니다.

```json
{
  "PaymentResilience": {
    "TotalRequestTimeout": {
      "Timeout": "00:00:15"
    },
    "Retry": {
      "MaxRetryAttempts": 3,
      "Delay": "00:00:00.500",
      "BackoffType": "Exponential",
      "UseJitter": true
    },
    "CircuitBreaker": {
      "FailureRatio": 0.5,
      "MinimumThroughput": 10,
      "SamplingDuration": "00:00:30",
      "BreakDuration": "00:00:15"
    },
    "AttemptTimeout": {
      "Timeout": "00:00:04"
    }
  }
}
```

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.AddStandardResilienceHandler()
.Configure(options =>
{
    builder.Configuration.GetSection("PaymentResilience").Bind(options);
});
```

> **주의**: Polly의 `SamplingDuration`은 최소 **`AttemptTimeout`의 2배 이상**이어야 합니다. 위 예시에서 `AttemptTimeout`이 4초이고 `SamplingDuration`이 30초이므로 유효성 검사를 통과합니다.

---

## 12.6 커스텀 Resilience 파이프라인과 멱등성 주의

`AddStandardResilienceHandler()`는 기본적으로 `GET`, `HEAD`, `OPTIONS` 같은 **안전한 메서드뿐만 아니라 일시적 HTTP 상태 코드(408, 429, 5xx) 전반에 재시도를 수행**합니다. 만약 결제 승인(`POST /v1/payments`)처럼 중복 실행 시 큰 사고로 이어지는 요청이라면 **멱등성 키(Idempotency-Key)** 를 헤더에 포함하거나, 커스텀 파이프라인으로 재시도 대상을 명확히 제한해야 합니다.

```csharp
using System.Net;
using Microsoft.Extensions.Http.Resilience;
using Polly;
using Polly.CircuitBreaker;
using Polly.Retry;

builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.AddResilienceHandler("payment-pipeline", (pipelineBuilder, context) =>
{
    var logger = context.ServiceProvider
        .GetRequiredService<ILoggerFactory>()
        .CreateLogger("PaymentResilience");

    // 1. 전체 요청 타임아웃
    pipelineBuilder.AddTimeout(TimeSpan.FromSeconds(12));

    // 2. 재시도 (GET 또는 멱등성 키가 있는 요청에만 적용)
    pipelineBuilder.AddRetry(new HttpRetryStrategyOptions
    {
        MaxRetryAttempts = 3,
        BackoffType = DelayBackoffType.Exponential,
        Delay = TimeSpan.FromMilliseconds(300),
        UseJitter = true,
        ShouldHandle = args =>
        {
            var isTransient = args.Outcome.Result?.StatusCode is
                HttpStatusCode.RequestTimeout or
                HttpStatusCode.TooManyRequests or
                >= HttpStatusCode.InternalServerError
                || args.Outcome.Exception is HttpRequestException or TimeoutException;

            if (!isTransient)
                return ValueTask.FromResult(false);

            var request = args.Outcome.Result?.RequestMessage;
            var isIdempotent = request is null
                || request.Method == HttpMethod.Get
                || request.Headers.Contains("Idempotency-Key");

            return ValueTask.FromResult(isIdempotent);
        },
        OnRetry = args =>
        {
            logger.LogWarning(
                "결제 API 재시도 #{Attempt} (대기 {DelayMs}ms, 사유: {Reason})",
                args.AttemptNumber + 1,
                args.RetryDelay.TotalMilliseconds,
                args.Outcome.Result?.StatusCode.ToString() ?? args.Outcome.Exception?.Message);
            return ValueTask.CompletedTask;
        }
    });

    // 3. 서킷 브레이커
    pipelineBuilder.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
    {
        FailureRatio = 0.5,
        MinimumThroughput = 8,
        SamplingDuration = TimeSpan.FromSeconds(30),
        BreakDuration = TimeSpan.FromSeconds(20),
        OnOpened = args =>
        {
            logger.LogError("결제 API 서킷 오픈! {BreakSeconds}초간 차단",
                args.BreakDuration.TotalSeconds);
            return ValueTask.CompletedTask;
        },
        OnClosed = _ =>
        {
            logger.LogInformation("결제 API 서킷 복구(Closed)");
            return ValueTask.CompletedTask;
        }
    });

    // 4. 단일 시도 타임아웃
    pipelineBuilder.AddTimeout(TimeSpan.FromSeconds(3));
});
```

그리고 `PaymentClient.ChargeAsync`에서 요청마다 고유한 `Idempotency-Key` 헤더를 설정합니다.

```csharp
using var requestMessage = new HttpRequestMessage(HttpMethod.Post, "v1/payments")
{
    Content = JsonContent.Create(request)
};
requestMessage.Headers.Add("Idempotency-Key", request.OrderId.ToString("N"));

using var response = await httpClient.SendAsync(requestMessage, ct);
response.EnsureSuccessStatusCode();
```

### 예상 실행 로그

외부 결제 API가 일시적으로 `503 Service Unavailable`을 반환한 뒤 2회차에 복구되면 다음과 같은 로그가 출력됩니다.

```text
info: OrderApi.Clients.PaymentClient[0]
      결제 요청 시작: OrderId=8f1e2d3c-..., Amount=45000
warn: PaymentResilience[0]
      결제 API 재시도 #1 (대기 342.8ms, 사유: ServiceUnavailable)
warn: PaymentResilience[0]
      결제 API 재시도 #2 (대기 618.4ms, 사유: ServiceUnavailable)
info: System.Net.Http.HttpClient.IPaymentClient.LogicalHandler[101]
      End processing HTTP request after 1412.53ms - 200
```

---

## 12.7 `SocketsHttpHandler` 세부 튜닝과 스트리밍

고트래픽 환경에서는 `ConfigurePrimaryHttpMessageHandler`로 커넥션 풀 크기나 keep-alive를 함께 조정할 수 있습니다.

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
})
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
{
    PooledConnectionLifetime = TimeSpan.FromMinutes(5),
    PooledConnectionIdleTimeout = TimeSpan.FromMinutes(2),
    MaxConnectionsPerServer = 64,
    EnableMultipleHttp2Connections = true
});
```

대용량 JSON이나 파일을 읽을 때는 전체 본문을 메모리에 올리지 않도록 `HttpCompletionOption.ResponseHeadersRead`와 스트림 역직렬화를 사용합니다.

```csharp
using var response = await httpClient.GetAsync(
    "v1/orders/export",
    HttpCompletionOption.ResponseHeadersRead,
    ct);
response.EnsureSuccessStatusCode();

await using var stream = await response.Content.ReadAsStreamAsync(ct);
var items = await JsonSerializer.DeserializeAsync<List<PaymentResponse>>(stream, cancellationToken: ct);
```

---

## 12.8 모범 사례와 흔한 실수

| 구분 | 권장 사항 | 피해야 할 실수 |
| :--- | :--- | :--- |
| 클라이언트 생성 | `AddHttpClient<TInterface, TImpl>()` Typed Client | 요청마다 `new HttpClient()` |
| 수명 관리 | `Singleton`에서는 `IHttpClientFactory` 주입 | `Singleton`에 `Typed Client` 직접 주입 |
| 재시도 | 지수 백오프 + 지터(Jitter) 적용, 멱등성 확인 | 고정 간격 재시도로 서버에 트래픽 폭풍 유발 |
| 타임아웃 | Resilience의 `AttemptTimeout` / `TotalTimeout` 사용 | `HttpClient.Timeout`과 Resilience 타임아웃을 중복으로 짧게 설정 |
| 응답 처리 | `using var response = ...`로 반드시 해제 | `HttpResponseMessage`를 `Dispose`하지 않고 반환 |
| 서킷 브레이커 | `BrokenCircuitException`을 잡아 폴백 또는 `503` 반환 | 예외를 처리하지 않아 `500 Internal Server Error` 노출 |

---

## 요약

1. `new HttpClient()`는 소켓 고갈을, 정적 `HttpClient`는 DNS 미반영 문제를 유발하므로 **`IHttpClientFactory`** 로 핸들러 풀을 관리해야 합니다.
2. 실무에서는 **Typed Client**와 **`DelegatingHandler`** 를 조합해 인증/로깅/Correlation ID 같은 공통 관심사를 깔끔하게 분리합니다.
3. .NET 8/9의 표준 복원력 라이브러리는 Polly v8 기반 **`Microsoft.Extensions.Http.Resilience`** 이며, `AddStandardResilienceHandler()`로 Rate Limiter → Total Timeout → Retry → Circuit Breaker → Attempt Timeout 파이프라인을 즉시 적용할 수 있습니다.
4. `POST`와 같은 비멱등 요청을 재시도할 때는 반드시 **`Idempotency-Key`** 를 함께 전송하거나 재시도 조건을 제한해야 합니다.

---

## 연습문제

1. 외부 날씨 조회 API(`WeatherClient`)를 Typed Client로 구현하고, `DelegatingHandler`를 이용해 요청 소요 시간을 밀리초 단위로 로깅하는 핸들러를 추가해 보세요.
2. `AddStandardResilienceHandler()`의 `Retry` 전략에서 `MaxRetryAttempts = 2`, `BackoffType = DelayBackoffType.Exponential`, `UseJitter = true`로 설정하고, 항상 `503`을 반환하는 테스트 엔드포인트를 호출해 로그에서 재시도 간격이 실제로 달라지는지 확인해 보세요.
3. `POST` 요청에 `Idempotency-Key` 헤더가 없을 경우 재시도를 수행하지 않도록 커스텀 `ShouldHandle` 조건을 작성하고 단위 테스트로 검증하세요.
4. `BrokenCircuitException`이 발생했을 때 API 엔드포인트가 `503 Service Unavailable`과 `Retry-After` 헤더를 포함한 `ProblemDetails` 응답을 반환하도록 예외 처리를 추가해 보세요.

---

[◀ 이전: 11장. 캐싱과 Redis 연동](ch11-캐싱과Redis연동.md) | [📖 목차](00-목차.md) | [다음: 13장. SignalR과 백그라운드 서비스 ▶](ch13-SignalR과백그라운드서비스.md)
