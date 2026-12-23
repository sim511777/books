# 18장. 실전 프로젝트: 산업 장비 모니터링 API

[◀ 이전: 17장. Docker 배포와 AOT 최적화](ch17-Docker배포와AOT최적화.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

이 장에서는 지금까지 배운 ASP.NET Core 핵심 기술을 하나로 묶어 **산업 장비 텔레메트리 수집 및 실시간 알림 백엔드 API**를 구축합니다. 반도체·디스플레이·자동화 설비 제어(C# 장비 제어) 시스템에서 올라오는 온도·압력·전류 등의 계측 데이터를 고속으로 수집하고, 이상 임계치 초과 시 알람을 생성하며, 운영자 대시보드에 실시간으로 스트리밍하는 실전 아키텍처입니다.

---

## 1. 시스템 아키텍처

```mermaid
flowchart LR
    PLC["장비 제어기 / PLC<br/>(HTTP Telemetry POST)"] --> API["ASP.NET Core<br/>Minimal API"]
    API -->|즉시 적재 202 Accepted| CH["Bounded Channel&lt;T&gt;<br/>(In-Memory Queue)"]
    CH --> BG["TelemetryIngestionWorker<br/>(BackgroundService)"]
    BG -->|배치 INSERT| PG[(PostgreSQL<br/>EF Core)]
    BG -->|최신 상태 캐시| REDIS[(Redis<br/>IDistributedCache)]
    BG -->|임계치 초과 알람 브로드캐스트| HUB["SignalR Hub<br/>/hubs/telemetry"]
    DASH["실시간 웹 대시보드"] <-->|WebSocket| HUB
    DASH -->|조회 REST API| API
    API -->|캐시 우선 조회| REDIS
    API -->|이력 조회| PG
```

**핵심 설계 포인트**
- **수집 API와 DB 저장의 분리**: 장비가 10~100ms 주기로 데이터를 보내도 `Channel<T>`에 즉시 적재하고 `202 Accepted`를 반환해 API 지연 시간을 최소화합니다.
- **배치 저장**: `BackgroundService`가 채널에서 여러 건을 모아 EF Core로 PostgreSQL에 배치 저장합니다.
- **핫 데이터 캐싱**: 장비별 최신 상태는 Redis에 저장하여 대시보드 폴링/초기 진입 시 DB 부하를 줄입니다.
- **실시간 알림**: 임계치 초과 알람과 최신 측정값을 SignalR 그룹(`equipment:{id}`)으로 실시간 푸시합니다.

---

## 2. 도메인 모델과 DB 컨텍스트 (EF Core + PostgreSQL)

```csharp
// Domain/EquipmentModels.cs
namespace EquipmentMonitor.Api.Domain;

public enum AlertSeverity
{
    Info = 0,
    Warning = 1,
    Critical = 2
}

public sealed class Equipment
{
    public string Id { get; set; } = default!; // 예: "EQP-ETCH-01"
    public string Name { get; set; } = default!;
    public string LineCode { get; set; } = default!;
    public double MaxTemperature { get; set; } = 85.0;
    public double MaxPressure { get; set; } = 120.0;
    public bool IsActive { get; set; } = true;
}

public sealed class TelemetryRecord
{
    public long Id { get; set; }
    public string EquipmentId { get; set; } = default!;
    public double Temperature { get; set; }
    public double Pressure { get; set; }
    public double CurrentAmp { get; set; }
    public DateTimeOffset MeasuredAt { get; set; }
}

public sealed class AlertEvent
{
    public long Id { get; set; }
    public string EquipmentId { get; set; } = default!;
    public AlertSeverity Severity { get; set; }
    public string Message { get; set; } = default!;
    public double ObservedValue { get; set; }
    public double ThresholdValue { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
}

// API DTOs
public sealed record IngestTelemetryRequest(
    string EquipmentId,
    double Temperature,
    double Pressure,
    double CurrentAmp,
    DateTimeOffset? MeasuredAt);

public sealed record EquipmentStatusSnapshot(
    string EquipmentId,
    double Temperature,
    double Pressure,
    double CurrentAmp,
    DateTimeOffset MeasuredAt,
    bool IsOverLimit);
```

```csharp
// Infrastructure/MonitorDbContext.cs
using EquipmentMonitor.Api.Domain;
using Microsoft.EntityFrameworkCore;

namespace EquipmentMonitor.Api.Infrastructure;

public sealed class MonitorDbContext(DbContextOptions<MonitorDbContext> options) : DbContext(options)
{
    public DbSet<Equipment> Equipments => Set<Equipment>();
    public DbSet<TelemetryRecord> TelemetryRecords => Set<TelemetryRecord>();
    public DbSet<AlertEvent> AlertEvents => Set<AlertEvent>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Equipment>(e =>
        {
            e.HasKey(x => x.Id);
            e.Property(x => x.Id).HasMaxLength(64);
            e.Property(x => x.Name).HasMaxLength(128).IsRequired();
            e.Property(x => x.LineCode).HasMaxLength(32).IsRequired();
        });

        modelBuilder.Entity<TelemetryRecord>(e =>
        {
            e.HasKey(x => x.Id);
            e.Property(x => x.EquipmentId).HasMaxLength(64).IsRequired();
            e.HasIndex(x => new { x.EquipmentId, x.MeasuredAt }).IsDescending(false, true);
        });

        modelBuilder.Entity<AlertEvent>(e =>
        {
            e.HasKey(x => x.Id);
            e.Property(x => x.EquipmentId).HasMaxLength(64).IsRequired();
            e.Property(x => x.Message).HasMaxLength(512).IsRequired();
            e.HasIndex(x => new { x.EquipmentId, x.CreatedAt }).IsDescending(false, true);
        });
    }
}
```

---

## 3. SignalR 실시간 대시보드 허브

```csharp
// Hubs/TelemetryHub.cs
using Microsoft.AspNetCore.SignalR;

namespace EquipmentMonitor.Api.Hubs;

public sealed class TelemetryHub : Hub
{
    public Task JoinEquipmentGroup(string equipmentId)
        => Groups.AddToGroupAsync(Context.ConnectionId, $"equipment:{equipmentId}");

    public Task LeaveEquipmentGroup(string equipmentId)
        => Groups.RemoveFromGroupAsync(Context.ConnectionId, $"equipment:{equipmentId}");
}
```

---

## 4. `Channel<T>` 기반 비동기 수집 큐와 `BackgroundService`

### 4.1 Bounded Channel 래퍼

```csharp
// Services/TelemetryChannel.cs
using System.Threading.Channels;
using EquipmentMonitor.Api.Domain;

namespace EquipmentMonitor.Api.Services;

public sealed class TelemetryChannel
{
    private readonly Channel<TelemetryRecord> _channel = Channel.CreateBounded<TelemetryRecord>(
        new BoundedChannelOptions(10_000)
        {
            FullMode = BoundedChannelFullMode.Wait,
            SingleReader = true,
            SingleWriter = false
        });

    public ChannelWriter<TelemetryRecord> Writer => _channel.Writer;
    public ChannelReader<TelemetryRecord> Reader => _channel.Reader;
}
```

### 4.2 배치 저장 + Redis 캐시 갱신 + SignalR 알림 워커

```csharp
// Services/TelemetryIngestionWorker.cs
using System.Text.Json;
using EquipmentMonitor.Api.Domain;
using EquipmentMonitor.Api.Hubs;
using EquipmentMonitor.Api.Infrastructure;
using Microsoft.AspNetCore.SignalR;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Caching.Distributed;

namespace EquipmentMonitor.Api.Services;

public sealed class TelemetryIngestionWorker(
    TelemetryChannel channel,
    IServiceScopeFactory scopeFactory,
    IDistributedCache cache,
    IHubContext<TelemetryHub> hubContext,
    ILogger<TelemetryIngestionWorker> logger) : BackgroundService
{
    private const int BatchSize = 50;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var batch = new List<TelemetryRecord>(BatchSize);

        try
        {
            while (await channel.Reader.WaitToReadAsync(stoppingToken))
            {
                batch.Clear();
                while (batch.Count < BatchSize && channel.Reader.TryRead(out var item))
                {
                    batch.Add(item);
                }

                if (batch.Count == 0) continue;

                await ProcessBatchAsync(batch, stoppingToken);
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("TelemetryIngestionWorker 정상 종료");
        }
    }

    private async Task ProcessBatchAsync(List<TelemetryRecord> batch, CancellationToken ct)
    {
        using var scope = scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<MonitorDbContext>();

        var equipmentIds = batch.Select(x => x.EquipmentId).Distinct().ToList();
        var equipments = await db.Equipments
            .AsNoTracking()
            .Where(x => equipmentIds.Contains(x.Id))
            .ToDictionaryAsync(x => x.Id, ct);

        var alerts = new List<AlertEvent>();

        foreach (var record in batch)
        {
            var isOverLimit = false;

            if (equipments.TryGetValue(record.EquipmentId, out var eqp))
            {
                if (record.Temperature > eqp.MaxTemperature)
                {
                    isOverLimit = true;
                    alerts.Add(new AlertEvent
                    {
                        EquipmentId = record.EquipmentId,
                        Severity = AlertSeverity.Critical,
                        Message = $"온도 임계치 초과: {record.Temperature:F1}°C (기준 {eqp.MaxTemperature:F1}°C)",
                        ObservedValue = record.Temperature,
                        ThresholdValue = eqp.MaxTemperature,
                        CreatedAt = record.MeasuredAt
                    });
                }

                if (record.Pressure > eqp.MaxPressure)
                {
                    isOverLimit = true;
                    alerts.Add(new AlertEvent
                    {
                        EquipmentId = record.EquipmentId,
                        Severity = AlertSeverity.Warning,
                        Message = $"압력 임계치 초과: {record.Pressure:F1} kPa (기준 {eqp.MaxPressure:F1} kPa)",
                        ObservedValue = record.Pressure,
                        ThresholdValue = eqp.MaxPressure,
                        CreatedAt = record.MeasuredAt
                    });
                }
            }

            var snapshot = new EquipmentStatusSnapshot(
                record.EquipmentId,
                record.Temperature,
                record.Pressure,
                record.CurrentAmp,
                record.MeasuredAt,
                isOverLimit);

            // Redis에 장비 최신 상태 캐싱 (TTL 5분)
            await cache.SetStringAsync(
                $"eqp:latest:{record.EquipmentId}",
                JsonSerializer.Serialize(snapshot),
                new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) },
                ct);

            // SignalR 실시간 스트리밍
            await hubContext.Clients
                .Group($"equipment:{record.EquipmentId}")
                .SendAsync("TelemetryUpdated", snapshot, ct);
        }

        db.TelemetryRecords.AddRange(batch);
        if (alerts.Count > 0)
        {
            db.AlertEvents.AddRange(alerts);
        }

        await db.SaveChangesAsync(ct);

        foreach (var alert in alerts)
        {
            await hubContext.Clients
                .Group($"equipment:{alert.EquipmentId}")
                .SendAsync("AlertRaised", alert, ct);
        }
    }
}
```

---

## 5. Minimal API 엔드포인트 구성 (`Program.cs`)

```csharp
// Program.cs
using System.Text.Json;
using System.Threading.RateLimiting;
using EquipmentMonitor.Api.Domain;
using EquipmentMonitor.Api.Hubs;
using EquipmentMonitor.Api.Infrastructure;
using EquipmentMonitor.Api.Services;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Caching.Distributed;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<MonitorDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("Postgres")));

builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "eqpmon:";
});

builder.Services.AddSignalR();
builder.Services.AddSingleton<TelemetryChannel>();
builder.Services.AddHostedService<TelemetryIngestionWorker>();
builder.Services.AddHealthChecks();

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddFixedWindowLimiter("ingest", limiter =>
    {
        limiter.PermitLimit = 500;
        limiter.Window = TimeSpan.FromSeconds(10);
        limiter.QueueLimit = 50;
    });
});

var app = builder.Build();

app.UseRateLimiter();
app.MapHealthChecks("/health/live");
app.MapHub<TelemetryHub>("/hubs/telemetry");

var api = app.MapGroup("/api/v1");

// 장비 등록
api.MapPost("/equipments", async (Equipment equipment, MonitorDbContext db, CancellationToken ct) =>
{
    if (await db.Equipments.AnyAsync(x => x.Id == equipment.Id, ct))
    {
        return Results.Conflict(new { message = $"이미 존재하는 장비 ID입니다: {equipment.Id}" });
    }

    db.Equipments.Add(equipment);
    await db.SaveChangesAsync(ct);
    return Results.Created($"/api/v1/equipments/{equipment.Id}", equipment);
});

// 텔레메트리 고속 수집 (202 Accepted)
api.MapPost("/telemetry", async (
    IngestTelemetryRequest req,
    TelemetryChannel channel,
    CancellationToken ct) =>
{
    var record = new TelemetryRecord
    {
        EquipmentId = req.EquipmentId,
        Temperature = req.Temperature,
        Pressure = req.Pressure,
        CurrentAmp = req.CurrentAmp,
        MeasuredAt = req.MeasuredAt ?? DateTimeOffset.UtcNow
    };

    await channel.Writer.WriteAsync(record, ct);
    return Results.Accepted($"/api/v1/equipments/{req.EquipmentId}/latest");
}).RequireRateLimiting("ingest");

// 장비 최신 상태 조회 (Redis 캐시 우선 -> PostgreSQL 폴백)
api.MapGet("/equipments/{id}/latest", async (
    string id,
    IDistributedCache cache,
    MonitorDbContext db,
    CancellationToken ct) =>
{
    var cacheKey = $"eqp:latest:{id}";
    var cached = await cache.GetStringAsync(cacheKey, ct);
    if (cached is not null)
    {
        var dto = JsonSerializer.Deserialize<EquipmentStatusSnapshot>(cached);
        return Results.Ok(dto);
    }

    var latest = await db.TelemetryRecords
        .AsNoTracking()
        .Where(x => x.EquipmentId == id)
        .OrderByDescending(x => x.MeasuredAt)
        .FirstOrDefaultAsync(ct);

    if (latest is null) return Results.NotFound();

    return Results.Ok(new EquipmentStatusSnapshot(
        latest.EquipmentId,
        latest.Temperature,
        latest.Pressure,
        latest.CurrentAmp,
        latest.MeasuredAt,
        false));
});

// 최근 알람 이력 조회
api.MapGet("/equipments/{id}/alerts", async (
    string id,
    int take,
    MonitorDbContext db,
    CancellationToken ct) =>
{
    var limit = Math.Clamp(take == 0 ? 50 : take, 1, 200);
    var alerts = await db.AlertEvents
        .AsNoTracking()
        .Where(x => x.EquipmentId == id)
        .OrderByDescending(x => x.CreatedAt)
        .Take(limit)
        .ToListAsync(ct);

    return Results.Ok(alerts);
});

app.Run();

public partial class Program;
```

---

## 6. xUnit 통합 테스트

`WebApplicationFactory<Program>`으로 텔레메트리 수집 파이프라인(`POST /api/v1/telemetry` → `202 Accepted` → `Channel<T>` → DB/알람 저장)을 검증합니다.

```csharp
// Tests/TelemetryEndpointTests.cs
using System.Net;
using System.Net.Http.Json;
using EquipmentMonitor.Api.Domain;
using EquipmentMonitor.Api.Infrastructure;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace EquipmentMonitor.Tests;

public sealed class TelemetryEndpointTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task PostTelemetry_WhenTemperatureExceedsThreshold_ReturnsAcceptedAndRaisesAlert()
    {
        var client = factory.CreateClient();
        var equipmentId = $"EQP-TEST-{Guid.NewGuid():N}"[..16];

        // 1. 장비 등록 (최대 온도 80°C)
        var createRes = await client.PostAsJsonAsync("/api/v1/equipments", new Equipment
        {
            Id = equipmentId,
            Name = "Test Chamber",
            LineCode = "L1",
            MaxTemperature = 80.0,
            MaxPressure = 120.0
        });
        Assert.Equal(HttpStatusCode.Created, createRes.StatusCode);

        // 2. 임계치 초과 데이터 전송 (95.5°C)
        var ingestRes = await client.PostAsJsonAsync("/api/v1/telemetry", new IngestTelemetryRequest(
            EquipmentId: equipmentId,
            Temperature: 95.5,
            Pressure: 100.0,
            CurrentAmp: 12.3,
            MeasuredAt: DateTimeOffset.UtcNow));
        Assert.Equal(HttpStatusCode.Accepted, ingestRes.StatusCode);

        // 3. 백그라운드 워커 처리 대기 후 알람 검증
        await Task.Delay(500);

        var alerts = await client.GetFromJsonAsync<List<AlertEvent>>(
            $"/api/v1/equipments/{equipmentId}/alerts?take=10");

        Assert.NotNull(alerts);
        Assert.Single(alerts);
        Assert.Equal(AlertSeverity.Critical, alerts[0].Severity);
    }
}
```

> [!TIP]
> 실제 CI 환경에서는 15장에서 배운 **Testcontainers**로 임시 PostgreSQL과 Redis 컨테이너를 띄우고 `WebApplicationFactory.ConfigureWebHost`에서 연결 문자열을 덮어써 테스트 격리를 보장하세요.

---

## 7. Docker Compose로 전체 스택 실행

```yaml
# docker-compose.yml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ConnectionStrings__Postgres: "Host=postgres;Port=5432;Database=eqpmon;Username=postgres;Password=postgres"
      ConnectionStrings__Redis: "redis:6379"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: eqpmon
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d eqpmon"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

실행 및 테스트 요청:

```bash
docker compose up --build -d

curl -X POST http://localhost:8080/api/v1/equipments \
  -H "Content-Type: application/json" \
  -d '{"id":"EQP-ETCH-01","name":"식각 챔버 #1","lineCode":"FAB1-A","maxTemperature":85,"maxPressure":120}'

curl -X POST http://localhost:8080/api/v1/telemetry \
  -H "Content-Type: application/json" \
  -d '{"equipmentId":"EQP-ETCH-01","temperature":91.2,"pressure":108.4,"currentAmp":14.7}'
```

```text
HTTP/1.1 202 Accepted
Location: /api/v1/equipments/EQP-ETCH-01/latest
```

---

## 요약

1. 고속 장비 데이터 수집에서는 `Bounded Channel<T>`과 `BackgroundService`를 결합해 HTTP 요청과 DB 배치 쓰기를 분리합니다.
2. **PostgreSQL(EF Core)** 은 영구 이력·알람 저장소로, **Redis(`IDistributedCache`)** 는 최신 상태 캐시로 역할을 나눕니다.
3. **SignalR 그룹(`equipment:{id}`)** 을 사용해 대시보드 클라이언트가 구독 중인 장비의 측정값과 알람만 효율적으로 수신합니다.
4. `docker-compose.yml`에서 `service_healthy` 조건을 걸어 API가 DB/Redis 준비 완료 후 기동하도록 구성합니다.

---

## 연습문제

1. `POST /api/v1/telemetry`에서 `EquipmentId`가 비어 있거나 온도/압력이 물리적 범위(예: -50~500°C)를 벗어나면 `400 Bad Request`(`ValidationProblem`)를 반환하도록 검증 필터(`IEndpointFilter`)를 추가하세요.
2. `TelemetryIngestionWorker`가 종료될 때(`stoppingToken` 취소 시) 채널에 남아 있는 마지막 배치를 모두 DB에 플러시(Flush)하고 종료하도록 개선하세요.
3. `Alerts` 테이블의 알람에 `IsAcknowledged`, `AcknowledgedBy`, `AcknowledgedAt` 필드를 추가하고 `PATCH /api/v1/alerts/{id}/ack` 엔드포인트를 구현한 뒤 SignalR로 `AlertAcknowledged` 이벤트를 브로드캐스트해 보세요.

---

[◀ 이전: 17장. Docker 배포와 AOT 최적화](ch17-Docker배포와AOT최적화.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
