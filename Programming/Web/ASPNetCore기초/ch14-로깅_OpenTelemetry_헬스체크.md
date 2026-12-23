# 14장. 로깅, OpenTelemetry, 헬스체크

[◀ 이전: 13장. SignalR과 백그라운드 서비스](ch13-SignalR과백그라운드서비스.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트 전략: xUnit과 Testcontainers ▶](ch15-테스트전략_xUnit과Testcontainers.md)

---

운영 환경에서 장애가 발생했을 때 "내 PC에서는 잘 되는데요"는 아무 도움이 되지 않습니다. 문제가 **어디서(Trace)**, **얼마나 자주(Metric)**, **왜(Log)** 발생했는지 빠르게 파악할 수 있어야 하며, 오케스트레이터(Kubernetes 등)가 **서비스 생존 여부와 트래픽 수신 가능 여부(Health Check)** 를 정확히 판단할 수 있어야 합니다.

이 장에서는 Serilog 기반 구조화된 로깅, `[LoggerMessage]` 소스 생성기를 통한 고성능 로깅, OpenTelemetry(.NET SDK) 분산 추적과 메트릭, 그리고 Liveness/Readiness를 분리한 헬스체크 구현을 다룹니다.

---

## 14.1 관찰 가능성(Observability)의 3대 축

```mermaid
flowchart TB
    App["ASP.NET Core API"]
    App --> L["Logs (구조화된 로그)<br/>Serilog + JSON + LoggerMessage"]
    App --> M["Metrics (수치 지표)<br/>OpenTelemetry Meter / Counter / Histogram"]
    App --> T["Traces (분산 추적)<br/>OpenTelemetry ActivitySource / W3C TraceContext"]
    App --> H["Health Checks<br/>/health/live & /health/ready"]

    L --> Obs["관찰 가능성 백엔드<br/>(Seq / Grafana Loki / Elastic)"]
    M --> Prom["Prometheus / Grafana / OTLP"]
    T --> Jaeger["Jaeger / Tempo / Zipkin / Aspire Dashboard"]
    H --> K8s["Kubernetes livenessProbe / readinessProbe"]
```

- **Logs**: 특정 시점에 발생한 개별 이벤트 기록 (예: "주문 `ord-101` 결제 승인 실패")
- **Metrics**: 시간에 따른 수치 집계 (예: "초당 요청 수", "주문 API P95 응답 지연 180ms")
- **Traces**: 여러 마이크로서비스와 DB/외부 HTTP 호출을 관통하는 단일 요청의 실행 경로

---

## 14.2 구조화된 로깅과 Serilog

문자열 보간(`$"주문 {orderId} 완료"`)으로 로그를 남기면 검색 도구에서 `OrderId` 필드로 필터링하기 어렵습니다. 대신 메시지 템플릿(`"주문 {OrderId} 완료"`)을 사용하는 **구조화된 로깅(Structured Logging)** 을 적용해야 합니다.

### 패키지 설치

```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Formatting.Compact
```

### `Program.cs` 구성

```csharp
using Serilog;
using Serilog.Events;

// 부트스트랩 로거: Host 빌드 이전의 시작 실패 예외도 기록
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Information)
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    builder.Host.UseSerilog((context, services, configuration) => configuration
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .Enrich.WithProperty("Application", "OrderApi")
        .WriteTo.Console(new Serilog.Formatting.Compact.RenderedCompactJsonFormatter()));

    var app = builder.Build();

    // HTTP 요청당 요약 로그 1줄만 깔끔하게 출력
    app.UseSerilogRequestLogging(options =>
    {
        options.MessageTemplate =
            "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";
        options.GetLevel = (httpContext, elapsed, ex) =>
            ex is not null || httpContext.Response.StatusCode >= 500
                ? LogEventLevel.Error
                : httpContext.Request.Path.StartsWithSegments("/health")
                    ? LogEventLevel.Verbose
                    : LogEventLevel.Information;
    });

    app.MapGet("/api/ping", () => Results.Ok(new { message = "pong" }));
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "애플리케이션이 예기치 않게 종료되었습니다.");
}
finally
{
    Log.CloseAndFlush();
}
```

### `appsettings.json` 로그 레벨 제어

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
      }
    }
  }
}
```

JSON 출력 예시는 다음과 같습니다. 로그 수집기(Loki, Elastic, Seq 등)가 `OrderId`, `StatusCode`, `Elapsed` 필드를 즉시 인덱싱할 수 있습니다.

```json
{"@t":"2026-12-23T19:30:12.418Z","@m":"HTTP GET /api/ping responded 200 in 1.2431 ms","RequestMethod":"GET","RequestPath":"/api/ping","StatusCode":200,"Elapsed":1.2431,"Application":"OrderApi"}
```

---

## 14.3 고성능 로깅: `[LoggerMessage]` 소스 생성기

일반 `logger.LogInformation("주문 {OrderId} 처리 ({Amount})", orderId, amount)` 호출은 해당 로그 레벨이 비활성화되어 있어도 `params object[]` 배열 할당과 값 타입 박싱(boxing)이 발생할 수 있습니다.

.NET 6+의 **`[LoggerMessage]` 소스 생성기**를 사용하면 컴파일 타임에 로그 레벨 검사와 무할당(zero-allocation) 델리게이트 코드를 자동 생성합니다.

```csharp
public static partial class OrderLogMessages
{
    [LoggerMessage(
        EventId = 1001,
        Level = LogLevel.Information,
        Message = "주문 생성 완료: OrderId={OrderId}, CustomerId={CustomerId}, Amount={Amount}")]
    public static partial void OrderCreated(
        this ILogger logger,
        Guid orderId,
        string customerId,
        decimal amount);

    [LoggerMessage(
        EventId = 1002,
        Level = LogLevel.Warning,
        Message = "결제 승인 지연 감지: OrderId={OrderId}, ElapsedMs={ElapsedMs}")]
    public static partial void PaymentSlow(
        this ILogger logger,
        Guid orderId,
        double elapsedMs);
}

// 사용 예시
logger.OrderCreated(order.Id, order.CustomerId, order.TotalAmount);
```

이 방식의 장점:
- 템플릿 자리 표시자와 매개변수 개수/이름 불일치를 **컴파일 타임에 검증**합니다.
- 비활성화된 로그 레벨에서는 매개변수 박싱과 문자열 포매팅 비용이 **0**입니다.
- `EventId`를 체계적으로 관리할 수 있습니다.

---

## 14.4 OpenTelemetry로 분산 추적과 메트릭 계측

OpenTelemetry(OTel)는 벤더 중립적인 관찰 가능성 표준입니다. .NET은 별도의 독자 API 대신 런타임 내장 클래스인 **`System.Diagnostics.ActivitySource`**(Tracing)와 **`System.Diagnostics.Metrics.Meter`**(Metrics)를 그대로 OpenTelemetry로 내보냅니다.

### 패키지 설치

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.Runtime
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

### 커스텀 계측 정의 (`Diagnostics`)

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

public sealed class OrderTelemetry : IDisposable
{
    public const string ServiceName = "OrderApi";

    public ActivitySource ActivitySource { get; } = new(ServiceName, "1.0.0");
    public Meter Meter { get; } = new(ServiceName, "1.0.0");

    public Counter<long> OrdersCreated { get; }
    public Histogram<double> OrderProcessingDurationMs { get; }

    public OrderTelemetry()
    {
        OrdersCreated = Meter.CreateCounter<long>(
            name: "orders.created.count",
            unit: "{order}",
            description: "생성된 총 주문 수");

        OrderProcessingDurationMs = Meter.CreateHistogram<double>(
            name: "orders.processing.duration",
            unit: "ms",
            description: "주문 처리 소요 시간");
    }

    public void Dispose()
    {
        ActivitySource.Dispose();
        Meter.Dispose();
    }
}
```

### `Program.cs`에 OpenTelemetry 등록

```csharp
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

builder.Services.AddSingleton<OrderTelemetry>();

builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource
        .AddService(
            serviceName: OrderTelemetry.ServiceName,
            serviceVersion: "1.0.0"))
    .WithTracing(tracing => tracing
        .AddSource(OrderTelemetry.ServiceName)
        .AddAspNetCoreInstrumentation(options =>
        {
            options.RecordException = true;
            options.Filter = ctx => !ctx.Request.Path.StartsWithSegments("/health");
        })
        .AddHttpClientInstrumentation()
        .AddOtlpExporter(otlp =>
        {
            otlp.Endpoint = new Uri(builder.Configuration["OpenTelemetry:OtlpEndpoint"]
                ?? "http://localhost:4317");
        }))
    .WithMetrics(metrics => metrics
        .AddMeter(OrderTelemetry.ServiceName)
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddOtlpExporter());
```

### 비즈니스 로직에서 Span과 Metric 기록

```csharp
app.MapPost("/api/orders", async (
    CreateOrderRequest request,
    OrderTelemetry telemetry,
    ILogger<Program> logger,
    CancellationToken ct) =>
{
    var sw = Stopwatch.StartNew();
    using var activity = telemetry.ActivitySource.StartActivity("CreateOrder");
    var orderId = Guid.NewGuid();

    activity?.SetTag("order.id", orderId.ToString());
    activity?.SetTag("order.currency", request.Currency);

    // 실제 주문 저장 로직...
    await Task.Delay(25, ct);

    sw.Stop();
    telemetry.OrdersCreated.Add(1, new KeyValuePair<string, object?>("currency", request.Currency));
    telemetry.OrderProcessingDurationMs.Record(sw.Elapsed.TotalMilliseconds);
    logger.OrderCreated(orderId, request.CustomerId, request.Amount);

    return Results.Created($"/api/orders/{orderId}", new { orderId });
});
```

> **주의 (고카디널리티 태그 금지)**: `Metric`의 태그(Label)에 `orderId`, `userId`, `email`처럼 값이 무한히 늘어나는 필드를 넣으면 시계열 DB(Prometheus 등)의 메모리가 폭발합니다. 고유 ID는 **Trace(`activity.SetTag`)** 나 **Log**에만 기록하고, **Metric**에는 `currency`, `status`, `region`처럼 값의 종류가 제한된 필드만 사용하세요.

---

## 14.5 헬스체크: `/health/live`와 `/health/ready` 분리

Kubernetes 같은 오케스트레이터는 두 가지 프로브를 구분합니다.

| 엔드포인트 | 태그 | 검사 대상 | 실패 시 동작 |
| :--- | :--- | :--- | :--- |
| `/health/live` (Liveness) | 없음 (Self) | 앱 프로세스 자체 응답 가능 여부 | **컨테이너 재시작** |
| `/health/ready` (Readiness) | `ready` | PostgreSQL, Redis 등 필수 외부 의존성 | **로드밸런서에서 일시 제외** |

> **흔한 치명적 실수**: `/health/live`에 DB 체크를 포함하면 DB가 잠깐 느려질 때 모든 API 컨테이너가 연쇄적으로 재시작(Crash Loop)되어 장애가 훨씬 커집니다. Liveness는 항상 가벼운 자기 점검만 수행하세요.

### 커스텀 `IHealthCheck` 구현

```csharp
using Microsoft.Extensions.Diagnostics.HealthChecks;

public sealed class DatabaseHealthCheck(AppDbContext dbContext) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var canConnect = await dbContext.Database.CanConnectAsync(cancellationToken);
            return canConnect
                ? HealthCheckResult.Healthy("PostgreSQL 연결 정상")
                : HealthCheckResult.Unhealthy("PostgreSQL 연결 실패");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("PostgreSQL 점검 중 예외 발생", ex);
        }
    }
}
```

### 등록 및 JSON 응답 라이터

```csharp
using System.Text.Json;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;

builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddCheck<DatabaseHealthCheck>("postgresql", tags: ["ready"]);

// 엔드포인트 매핑
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json; charset=utf-8";
        var payload = new
        {
            status = report.Status.ToString(),
            totalDurationMs = report.TotalDuration.TotalMilliseconds,
            checks = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                description = e.Value.Description,
                durationMs = e.Value.Duration.TotalMilliseconds
            })
        };
        await context.Response.WriteAsync(JsonSerializer.Serialize(payload));
    }
});
```

### `/health/ready` 응답 예시

```json
{
  "status": "Healthy",
  "totalDurationMs": 8.42,
  "checks": [
    {
      "name": "postgresql",
      "status": "Healthy",
      "description": "PostgreSQL 연결 정상",
      "durationMs": 8.15
    }
  ]
}
```

---

## 14.6 모범 사례와 흔한 실수

| 구분 | 권장 사항 | 피해야 할 실수 |
| :--- | :--- | :--- |
| 로그 형식 | 메시지 템플릿 기반 구조화 JSON 로그 | 문자열 보간 `$"..."` 사용 |
| 민감 정보 | 이메일/카드번호/토큰 마스킹 | 요청 바디나 `Authorization` 헤더 전체 로깅 |
| Metric 태그 | `currency`, `status` 등 저카디널리티 | `orderId`, `userId` 등 고카디널리티 태그 |
| 성능 | `[LoggerMessage]` 소스 생성기 활용 | 핫 패스에서 무거운 객체 직렬화 로깅 |
| 헬스체크 | `/health/live`(Self)와 `/health/ready`(의존성) 분리 | Liveness에 외부 DB/Redis 점검 포함 |
| 로그 노이즈 | `/health` 요청은 Trace/Info 로그에서 제외 | 수 초마다 찍히는 헬스체크 로그로 디스크 포화 |

---

## 요약

1. 관찰 가능성은 **Logs(Serilog JSON), Metrics(`Meter`), Traces(`ActivitySource`)** 세 축이 함께 동작할 때 가장 강력합니다.
2. 핫 패스 로깅에는 **`[LoggerMessage]` 소스 생성기**를 사용해 박싱과 불필요한 문자열 할당을 제거하고 컴파일 타임 검증을 확보하세요.
3. **OpenTelemetry .NET SDK**는 내장 `ActivitySource`와 `Meter`를 그대로 OTLP 프로토콜로 내보내므로 벤더 종속성을 줄일 수 있습니다.
4. 헬스체크는 반드시 **`/health/live`**(자기 점검)와 **`/health/ready`**(외부 의존성 점검)로 분리해야 연쇄 재시작을 막을 수 있습니다.

---

## 연습문제

1. Serilog 로그에 요청별 `X-Correlation-Id` 헤더를 `LogContext.PushProperty`로 추가해, 단일 요청에서 발생한 모든 로그가 같은 Correlation ID로 묶이도록 미들웨어를 작성해 보세요.
2. 주문 취소(`OrderCanceled`)와 결제 실패(`PaymentFailed`) 로그를 `[LoggerMessage]` 소스 생성기로 정의하고, `EventId` 대역을 도메인별로 분리해 보세요.
3. `OpenTelemetry`의 로컬 확인을 위해 Docker로 **.NET Aspire Dashboard**(`mcr.microsoft.com/dotnet/aspire-dashboard`)를 띄우고, `OTLP` 엔드포인트로 Trace와 Metric이 수집되는지 확인해 보세요.
4. `/health/ready`에 Redis 연결을 점검하는 커스텀 `RedisHealthCheck`를 추가하고, `Degraded` 상태일 때 HTTP `200`, `Unhealthy` 상태일 때 HTTP `503`이 반환되는지 확인해 보세요.

---

[◀ 이전: 13장. SignalR과 백그라운드 서비스](ch13-SignalR과백그라운드서비스.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트 전략: xUnit과 Testcontainers ▶](ch15-테스트전략_xUnit과Testcontainers.md)
