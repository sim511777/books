# 13장. SignalR과 백그라운드 서비스

[◀ 이전: 12장. HttpClientFactory와 Resilience](ch12-HttpClientFactory와Resilience.md) | [📖 목차](00-목차.md) | [다음: 14장. 로깅, OpenTelemetry, 헬스체크 ▶](ch14-로깅_OpenTelemetry_헬스체크.md)

---

모든 작업을 HTTP 요청-응답 주기 안에서 끝낼 필요는 없습니다. 결제 영수증 이메일 발송, 주문 후처리, 대시보드 집계처럼 오래 걸리는 작업은 **백그라운드 서비스**로 넘기고, 처리 결과는 **SignalR**을 통해 클라이언트에 실시간으로 푸시하면 응답 속도와 사용자 경험을 동시에 끌어올릴 수 있습니다.

이 장에서는 SignalR의 `Hub`와 Strongly-Typed Hub, `BackgroundService`, 그리고 `System.Threading.Channels`를 결합한 비동기 생산자-소비자(Producer/Consumer) 아키텍처를 구현해 봅니다.

---

## 13.1 SignalR의 동작 원리와 전송 방식

ASP.NET Core SignalR은 서버에서 연결된 클라이언트로 양방향 실시간 메시지를 전송할 수 있게 해 주는 라이브러리입니다. 클라이언트와 서버의 네트워크 환경에 따라 최적의 전송 방식을 자동으로 선택(협상, Negotiate)합니다.

1. **WebSockets** (최우선, 양방향 저지연)
2. **Server-Sent Events (SSE)** (단방향 서버 푸시)
3. **Long Polling** (레거시 프록시/방화벽 환경 폴백)

### Strongly-Typed Hub 구현

문자열 기반 `Clients.All.SendAsync("OrderUpdated", ...)`는 메서드 이름 오타를 컴파일 타임에 잡을 수 없습니다. 실무에서는 클라이언트 콜백 인터페이스를 정의한 **`Hub<TClient>`** 를 권장합니다.

```csharp
public sealed record OrderStatusNotification(
    Guid OrderId,
    string Status,
    string Message,
    DateTimeOffset UpdatedAt);

// 서버 -> 클라이언트로 호출할 메서드 계약
public interface IOrderClient
{
    Task OrderStatusChanged(OrderStatusNotification notification);
}

[Authorize]
public sealed class OrderHub(ILogger<OrderHub> logger) : Hub<IOrderClient>
{
    public async Task JoinOrderGroup(string orderId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, GroupName(orderId));
        logger.LogInformation("연결 {ConnectionId}가 주문 그룹 {OrderId}에 참여했습니다.",
            Context.ConnectionId, orderId);
    }

    public Task LeaveOrderGroup(string orderId)
        => Groups.RemoveFromGroupAsync(Context.ConnectionId, GroupName(orderId));

    public override Task OnConnectedAsync()
    {
        logger.LogInformation("SignalR 연결됨: ConnectionId={ConnectionId}, User={User}",
            Context.ConnectionId, Context.UserIdentifier ?? "anonymous");
        return base.OnConnectedAsync();
    }

    public override Task OnDisconnectedAsync(Exception? exception)
    {
        logger.LogInformation(exception, "SignalR 연결 해제: ConnectionId={ConnectionId}",
            Context.ConnectionId);
        return base.OnDisconnectedAsync(exception);
    }

    public static string GroupName(string orderId) => $"order:{orderId}";
}
```

### `Program.cs` 등록 및 매핑

```csharp
builder.Services.AddSignalR(options =>
{
    options.KeepAliveInterval = TimeSpan.FromSeconds(15);
    options.ClientTimeoutInterval = TimeSpan.FromSeconds(30);
    options.MaximumReceiveMessageSize = 64 * 1024; // 64KB
});

var app = builder.Build();
app.MapHub<OrderHub>("/hubs/orders");
```

### `Hub` 외부에서 푸시하기: `IHubContext<THub, TClient>`

컨트롤러나 백그라운드 서비스에서는 `Hub` 인스턴스를 직접 생성하거나 주입받을 수 없습니다. 대신 **`IHubContext<OrderHub, IOrderClient>`** 를 주입받아 특정 그룹(`Clients.Group`), 특정 사용자(`Clients.User`), 또는 전체(`Clients.All`)에 메시지를 보냅니다.

```csharp
await hubContext.Clients
    .Group(OrderHub.GroupName(orderId.ToString()))
    .OrderStatusChanged(notification);
```

> **다중 인스턴스 확장 (Scale-out)**: 서버를 2대 이상으로 늘리면 서버 A에 연결된 클라이언트에게 서버 B가 직접 메시지를 보낼 수 없습니다. 이때는 Redis Backplane(`Microsoft.AspNetCore.SignalR.StackExchangeRedis`)을 추가하거나 Azure SignalR Service를 사용해 서버 간 메시지를 중계합니다.

```csharp
// 다중 서버 환경 예시
builder.Services.AddSignalR()
    .AddStackExchangeRedis(builder.Configuration.GetConnectionString("Redis")!, options =>
    {
        options.Configuration.ChannelPrefix = RedisChannel.Literal("OrderApi");
    });
```

---

## 13.2 `BackgroundService`와 `PeriodicTimer`

ASP.NET Core에서 장기 실행 백그라운드 작업을 만들 때는 `IHostedService`를 직접 구현하기보다 추상 클래스인 **`BackgroundService`** 를 상속합니다. `ExecuteAsync(CancellationToken stoppingToken)` 메서드만 오버라이드하면 호스트 시작 시 실행되고, 종료 시그널(`SIGTERM` / `Ctrl+C`)이 들어오면 `stoppingToken`이 취소되어 안전하게 종료(Graceful Shutdown)됩니다.

### 주기적 작업에는 `PeriodicTimer` 사용

`while (!ct.IsCancellationRequested)` 안에서 `Task.Delay`를 호출하면 작업 실행 시간만큼 주기가 밀리거나 취소를 깔끔하게 처리하기 어렵습니다. .NET 6+의 **`PeriodicTimer`** 는 비동기적으로 틱(tick)을 기다리며, 중첩 실행을 방지하고 `CancellationToken`에 즉시 반응합니다.

```csharp
public sealed class ExpiredOrderCleanupService(
    IServiceScopeFactory scopeFactory,
    ILogger<ExpiredOrderCleanupService> logger) : BackgroundService
{
    private readonly TimeSpan _interval = TimeSpan.FromMinutes(1);

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(_interval);
        logger.LogInformation("만료 주문 정리 워커가 시작되었습니다. (주기: {Interval})", _interval);

        try
        {
            while (await timer.WaitForNextTickAsync(stoppingToken))
            {
                await CleanupOnceAsync(stoppingToken);
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("만료 주문 정리 워커가 정상 종료되었습니다.");
        }
    }

    private async Task CleanupOnceAsync(CancellationToken ct)
    {
        // BackgroundService는 Singleton이므로 Scoped 서비스(DbContext 등)는 매번 새 스코프에서 생성
        await using var scope = scopeFactory.CreateAsyncScope();
        var orderRepository = scope.ServiceProvider.GetRequiredService<IOrderRepository>();

        var removed = await orderRepository.ExpireUnpaidOrdersAsync(ct);
        if (removed > 0)
        {
            logger.LogInformation("미결제 만료 주문 {Count}건을 정리했습니다.", removed);
        }
    }
}
```

> **중요**: `BackgroundService`는 **Singleton**으로 등록됩니다. 따라서 `DbContext` 같은 `Scoped` 서비스를 생성자에 직접 주입하면 시작 시점에 예외가 발생합니다. 반드시 **`IServiceScopeFactory`** 를 주입받아 작업 단위마다 `CreateAsyncScope()`로 스코프를 생성하세요.

---

## 13.3 `System.Threading.Channels` 생산자-소비자 패턴

API 요청 핸들러가 주문 이벤트를 메모리 큐에 빠르게 넣고 즉시 `202 Accepted`를 반환하면, 백그라운드 워커가 큐에서 꺼내 순차적으로 처리합니다. 이때 오래된 `BlockingCollection`이나 직접 짠 `ConcurrentQueue` + `SemaphoreSlim` 대신, 비동기 네이티브 자료구조인 **`System.Threading.Channels`** 를 사용하는 것이 표준입니다.

```mermaid
flowchart LR
    API["POST /api/orders<br/>(Producer)"] -- "WriteAsync" --> CH["Bounded Channel&lt;OrderEvent&gt;<br/>(용량 1,000, Wait 모드)"]
    CH -- "ReadAllAsync" --> BG["OrderProcessingWorker<br/>(BackgroundService, Consumer)"]
    BG --> DB["DB 상태 업데이트<br/>(Scoped DbContext)"]
    BG --> SR["IHubContext&lt;OrderHub&gt;<br/>실시간 푸시"]
    SR --> Client["웹/모바일 클라이언트"]
```

### Bounded Channel 설계

용량 제한이 없는 `Unbounded` 채널은 소비자보다 생산자가 빠를 때 **메모리 폭발(OOM)** 을 일으킬 수 있습니다. 운영 환경에서는 **`BoundedChannelOptions`** 로 상한선을 두고 백프레셔(Backpressure) 정책(`FullMode`)을 명시하세요.

```csharp
public sealed record OrderCreatedEvent(Guid OrderId, string CustomerEmail, decimal TotalAmount);

public interface IOrderEventQueue
{
    ValueTask EnqueueAsync(OrderCreatedEvent item, CancellationToken ct = default);
    IAsyncEnumerable<OrderCreatedEvent> DequeueAllAsync(CancellationToken ct = default);
}

public sealed class OrderEventQueue : IOrderEventQueue
{
    private readonly Channel<OrderCreatedEvent> _channel;

    public OrderEventQueue(int capacity = 1_000)
    {
        var options = new BoundedChannelOptions(capacity)
        {
            FullMode = BoundedChannelFullMode.Wait, // 큐가 가득 차면 생산자가 대기
            SingleReader = true,                    // 단일 BackgroundService가 소비하여 최적화
            SingleWriter = false                    // 여러 HTTP 요청 스레드가 동시에 적재
        };
        _channel = Channel.CreateBounded<OrderCreatedEvent>(options);
    }

    public ValueTask EnqueueAsync(OrderCreatedEvent item, CancellationToken ct = default)
        => _channel.Writer.WriteAsync(item, ct);

    public IAsyncEnumerable<OrderCreatedEvent> DequeueAllAsync(CancellationToken ct = default)
        => _channel.Reader.ReadAllAsync(ct);
}
```

### 백그라운드 소비자 워커

```csharp
public sealed class OrderProcessingWorker(
    IOrderEventQueue queue,
    IServiceScopeFactory scopeFactory,
    IHubContext<OrderHub, IOrderClient> hubContext,
    ILogger<OrderProcessingWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        logger.LogInformation("주문 후처리 워커 시작");

        try
        {
            await foreach (var evt in queue.DequeueAllAsync(stoppingToken))
            {
                await ProcessOrderSafelyAsync(evt, stoppingToken);
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("주문 후처리 워커 종료");
        }
    }

    private async Task ProcessOrderSafelyAsync(OrderCreatedEvent evt, CancellationToken ct)
    {
        try
        {
            await using var scope = scopeFactory.CreateAsyncScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            // 예시: 처리 시뮬레이션 (실제로는 외부 알림/송장 생성/상태 변경)
            await Task.Delay(300, ct);

            var notification = new OrderStatusNotification(
                evt.OrderId,
                "Confirmed",
                "주문 확인 및 후처리가 완료되었습니다.",
                DateTimeOffset.UtcNow);

            await hubContext.Clients
                .Group(OrderHub.GroupName(evt.OrderId.ToString()))
                .OrderStatusChanged(notification);

            logger.LogInformation("주문 후처리 및 실시간 알림 완료: OrderId={OrderId}", evt.OrderId);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            // 한 건의 실패가 전체 워커 루프를 중단시키지 않도록 개별 격리
            logger.LogError(ex, "주문 후처리 실패: OrderId={OrderId}", evt.OrderId);
        }
    }
}
```

### DI 등록 및 Minimal API 엔드포인트

```csharp
// Program.cs
builder.Services.AddSingleton<IOrderEventQueue, OrderEventQueue>();
builder.Services.AddHostedService<OrderProcessingWorker>();
builder.Services.AddHostedService<ExpiredOrderCleanupService>();

// Minimal API: 즉시 큐에 적재하고 202 Accepted 반환
app.MapPost("/api/orders", async (
    CreateOrderRequest request,
    IOrderEventQueue queue,
    CancellationToken ct) =>
{
    var orderId = Guid.NewGuid();
    await queue.EnqueueAsync(new OrderCreatedEvent(orderId, request.Email, request.Amount), ct);

    return Results.Accepted($"/api/orders/{orderId}", new
    {
        OrderId = orderId,
        Status = "Queued"
    });
});
```

### 실행 결과 예시

```text
info: OrderApi.Workers.OrderProcessingWorker[0]
      주문 후처리 워커 시작
info: OrderApi.Hubs.OrderHub[0]
      SignalR 연결됨: ConnectionId=k9X2pQ..., User=user-42
info: OrderApi.Hubs.OrderHub[0]
      연결 k9X2pQ...가 주문 그룹 a1b2c3d4-...에 참여했습니다.
info: OrderApi.Workers.OrderProcessingWorker[0]
      주문 후처리 및 실시간 알림 완료: OrderId=a1b2c3d4-...
```

> **참고**: `Channel<T>`는 인메모리 큐이므로 서버가 재시작되면 아직 처리되지 않은 항목은 유실됩니다. 유실이 절대 허용되지 않는 작업이라면 DB Outbox 테이블, RabbitMQ, Azure Service Bus, Kafka 같은 영속적 메시지 브로커를 함께 사용하세요.

---

## 13.4 모범 사례와 흔한 실수

| 구분 | 권장 사항 | 피해야 할 실수 |
| :--- | :--- | :--- |
| Hub 메서드 | `Hub<TClient>` 강타입 인터페이스 사용 | 문자열 메서드명 남발 |
| DbContext 사용 | `IServiceScopeFactory.CreateAsyncScope()` | `BackgroundService` 생성자에 `DbContext` 주입 |
| 큐 크기 | `Channel.CreateBounded`로 백프레셔 설정 | `Unbounded` 채널로 메모리 누수 위험 방치 |
| 예외 처리 | 개별 항목 단위로 `try/catch` 격리 | 처리되지 않은 예외로 워커 전체 정지(또는 호스트 종료) |
| 다중 서버 | SignalR Redis Backplane 적용 | 단일 서버 인메모리 허브만 믿고 수평 확장 |
| 영속성 | 중요 작업은 Outbox 패턴 / 외부 브로커 | 재시작 시 유실되는 인메모리 채널에 결제 원장 의존 |

---

## 요약

1. **SignalR `Hub<TClient>`** 를 사용하면 컴파일 타임에 안전한 실시간 푸시 서버를 구현할 수 있으며, `Hub` 외부에서는 **`IHubContext<THub, TClient>`** 로 메시지를 발송합니다.
2. **`BackgroundService`** 는 `Singleton` 수명이므로, 내부에서 `Scoped` 서비스(`DbContext` 등)를 쓸 때는 반드시 **`IServiceScopeFactory`** 로 스코프를 생성해야 합니다.
3. 주기적 작업은 **`PeriodicTimer`** 로 구현하고, 생산자-소비자 비동기 큐는 **`Channel.CreateBounded<T>`** 로 백프레셔를 제어합니다.
4. 서버 재시작 시 유실되면 안 되는 핵심 도메인 작업은 인메모리 `Channel` 대신 영속적 메시지 브로커나 Outbox 패턴을 사용해야 합니다.

---

## 연습문제

1. `OrderHub`에서 사용자가 자신이 소유한 주문 그룹에만 참여할 수 있도록 `JoinOrderGroup` 메서드에 권한 검증 로직을 추가해 보세요.
2. `OrderProcessingWorker`가 종료 시그널을 받았을 때 큐에 이미 들어 있던 잔여 이벤트를 마저 처리(drain)한 뒤 종료되도록 `_channel.Writer.TryComplete()`와 함께 개선해 보세요.
3. `PeriodicTimer` 기반 워커에서 일시적 오류 발생 시 다음 틱까지 기다리지 않고 최대 3회 지수 백오프로 재시도하는 로직을 구현해 보세요.
4. `Channel`의 현재 적재량(`_channel.Reader.Count`)을 모니터링하고, 임계치(예: 800건)를 넘으면 경고 로그를 남기는 방어 코드를 작성해 보세요.

---

[◀ 이전: 12장. HttpClientFactory와 Resilience](ch12-HttpClientFactory와Resilience.md) | [📖 목차](00-목차.md) | [다음: 14장. 로깅, OpenTelemetry, 헬스체크 ▶](ch14-로깅_OpenTelemetry_헬스체크.md)
