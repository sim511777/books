# 11장. 캐싱과 Redis 연동

[◀ 이전: 10장. 권한 인가와 Identity](ch10-권한인가와Identity.md) | [📖 목차](00-목차.md) | [다음: 12장. HttpClientFactory와 Resilience ▶](ch12-HttpClientFactory와Resilience.md)

---

DB 쿼리를 아무리 최적화해도 매 요청마다 같은 카테고리 목록, 설정 값, 인기 상품 10개를 데이터베이스까지 왕복해 조회한다면 트래픽이 몰리는 순간 DB가 가장 먼저 병목이 됩니다. **캐싱(Caching)**은 백엔드 응답 속도를 밀리초 단위로 낮추고 데이터베이스 부하를 극적으로 줄이는 핵심 무기입니다.

이 장에서는 단일 서버용 **`IMemoryCache`**, 다중 서버 환경을 위한 **`IDistributedCache` + Redis**, HTTP 응답 자체를 캐싱하는 **`OutputCache`**, 그리고 .NET 9에서 도입된 **`HybridCache`**까지 계층별로 정리합니다.

---

## 11.1 캐싱 계층 한눈에 보기

| 기술 | 저장 위치 | 다중 인스턴스 공유 | 캐시 스탬피드 방지 | 적합한 용도 |
|------|-----------|-------------------|-------------------|-------------|
| `IMemoryCache` | 프로세스 RAM | 불가 | 직접 구현 필요 | 국가 코드, 거의 안 바뀌는 기준 정보 |
| `IDistributedCache` + Redis | 외부 Redis 클러스터 | 가능 | 직접 구현 필요 | 세션, 다중 서버 공유 데이터, 토큰 상태 |
| `OutputCache` | 메모리 또는 Redis | Redis 백킹 시 가능 | 기본 제공(요청 병합) | GET HTTP 응답 전체(목록, 공개 카탈로그) |
| `HybridCache` (.NET 9) | L1(메모리) + L2(Redis) | L2로 공유 | 기본 제공(Stampede Protection) | 대부분의 현대 .NET 9 애플리케이션 데이터 캐시 |

---

## 11.2 인메모리 캐시: `IMemoryCache`

`IMemoryCache`는 직렬화 비용이 없어 가장 빠르지만, **각 서버 인스턴스마다 따로 메모리를 가진다**는 점과 무제한 증가 시 **OOM(Out of Memory)**을 일으킬 수 있다는 점을 반드시 기억해야 합니다.

```csharp
using Microsoft.Extensions.Caching.Memory;

builder.Services.AddMemoryCache(options =>
{
    options.SizeLimit = 10_000; // 전체 캐시 크기 상한(엔트리별 Size 지정 필수)
});

public sealed class CategoryCacheService(IMemoryCache cache, AppDbContext db)
{
    private const string CacheKey = "categories:active:v1";

    public async Task<IReadOnlyList<CategoryDto>> GetActiveCategoriesAsync(CancellationToken ct)
    {
        if (cache.TryGetValue(CacheKey, out IReadOnlyList<CategoryDto>? cached) && cached is not null)
        {
            return cached;
        }

        var items = await db.Categories
            .AsNoTracking()
            .Where(c => c.IsActive)
            .OrderBy(c => c.DisplayOrder)
            .Select(c => new CategoryDto(c.Id, c.Name, c.Slug))
            .ToListAsync(ct);

        cache.Set(CacheKey, items, new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30),
            SlidingExpiration = TimeSpan.FromMinutes(5),
            Size = 1,
            Priority = CacheItemPriority.High
        });

        return items;
    }

    public void Invalidate() => cache.Remove(CacheKey);
}
```

> [!WARNING]
> `SizeLimit`을 설정한 상태에서는 캐시 엔트리를 저장할 때 반드시 `Size` 값을 지정해야 합니다. 빠뜨리면 런타임에 `InvalidOperationException`이 발생합니다.

---

## 11.3 분산 캐시: `IDistributedCache` + Redis 연동

스케일 아웃된 컨테이너 환경(예: Kubernetes Pod 5대)에서는 모든 서버가 동일한 캐시 상태를 바라봐야 합니다. 이때 Redis를 분산 캐시로 연결합니다.

### 패키지 설치 및 등록

```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "ShopApi:"; // 키 충돌 방지 접두사
});
```

### JSON 직렬화 헬퍼와 Cache-Aside 패턴

`IDistributedCache`는 `byte[]` 또는 `string`만 다루기 때문에, 타입 안전한 확장 메서드를 만들어 두면 코드가 깔끔해집니다.

```csharp
using System.Text.Json;
using Microsoft.Extensions.Caching.Distributed;

public static class DistributedCacheExtensions
{
    public static async Task<T?> GetJsonAsync<T>(
        this IDistributedCache cache,
        string key,
        CancellationToken ct = default)
    {
        var json = await cache.GetStringAsync(key, ct);
        return json is null ? default : JsonSerializer.Deserialize<T>(json);
    }

    public static Task SetJsonAsync<T>(
        this IDistributedCache cache,
        string key,
        T value,
        TimeSpan absoluteExpiration,
        CancellationToken ct = default)
    {
        var json = JsonSerializer.Serialize(value);
        return cache.SetStringAsync(
            key,
            json,
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = absoluteExpiration
            },
            ct);
    }
}
```

사용 예시:

```csharp
public async Task<ProductDto?> GetProductAsync(int id, CancellationToken ct)
{
    var key = $"product:{id}";
    var cached = await cache.GetJsonAsync<ProductDto>(key, ct);
    if (cached is not null)
        return cached;

    var product = await db.Products
        .AsNoTracking()
        .Where(p => p.Id == id)
        .Select(p => new ProductDto(p.Id, p.Name, p.Price, p.StockQuantity))
        .FirstOrDefaultAsync(ct);

    if (product is not null)
    {
        await cache.SetJsonAsync(key, product, TimeSpan.FromMinutes(10), ct);
    }

    return product;
}
```

### 캐시 무효화 시 주의점

데이터를 수정/삭제할 때 `await cache.RemoveAsync($"product:{id}", ct);`로 즉시 무효화하세요. 만약 Redis가 일시적으로 장애가 나면 API 전체가 죽지 않도록 예외를 잡아 로깅하고 DB 폴백을 태우는 방어 코드를 고려해야 합니다.

---

## 11.4 HTTP 응답 캐싱: `OutputCache`

`OutputCache`는 컨트롤러나 서비스 코드 안으로 들어가지 않고도 **HTTP GET 응답 전체를 서버 측(메모리 또는 Redis)에 캐싱**합니다. 태그 기반 일괄 무효화(`EvictByTagAsync`)와 동시 요청 병합(Request Coalescing)을 기본 제공합니다.

```bash
# Redis를 OutputCache 저장소로 쓸 경우
dotnet add package Microsoft.AspNetCore.OutputCaching.StackExchangeRedis
```

```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(b => b.Expire(TimeSpan.FromSeconds(30)));

    options.AddPolicy("ProductCatalog", b => b
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "pageSize", "category")
        .Tag("products"));
});

// Redis 백킹이 필요한 경우
builder.Services.AddStackExchangeRedisOutputCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "ShopOutput:";
});

var app = builder.Build();
app.UseOutputCache();

app.MapGet("/api/products", async (
    int page,
    int pageSize,
    string? category,
    ProductQueryService service,
    CancellationToken ct) =>
{
    var result = await service.SearchAsync(page, pageSize, category, ct);
    return Results.Ok(result);
})
.CacheOutput("ProductCatalog");

app.MapPost("/api/products", async (
    CreateProductRequest request,
    ProductCommandService service,
    IOutputCacheStore cacheStore,
    CancellationToken ct) =>
{
    var created = await service.CreateAsync(request, ct);
    await cacheStore.EvictByTagAsync("products", ct); // 관련 목록 캐시 한 번에 무효화
    return Results.Created($"/api/products/{created.Id}", created);
});
```

> [!IMPORTANT]
> `OutputCache`는 기본적으로 **인증 헤더(`Authorization`)가 있는 요청이나 쿠키를 설정하는 응답은 캐싱하지 않습니다.** 사용자별 개인화 데이터를 실수로 모든 사용자에게 캐싱해 노출하는 사고를 막기 위한 안전장치입니다.

---

## 11.5 .NET 9 `HybridCache`: L1 + L2 통합과 스탬피드 방지

기존 `IDistributedCache`를 쓰면 다음 세 가지 문제가 반복되었습니다.

1. 매 요청마다 Redis 네트워크 왕복 + JSON 직렬화 비용이 듭니다.
2. 인기 키가 만료되는 순간 동시 요청 1,000개가 모두 DB로 쏟아지는 **캐시 스탬피드(Cache Stampede)**가 발생합니다.
3. L1(메모리)과 L2(Redis)를 직접 조합하면 코드가 복잡해집니다.

.NET 9에서 등장한 **`HybridCache`**(`Microsoft.Extensions.Caching.Hybrid`)는 이를 단일 API로 해결합니다.

```bash
dotnet add package Microsoft.Extensions.Caching.Hybrid
```

```csharp
using Microsoft.Extensions.Caching.Hybrid;

builder.Services.AddHybridCache(options =>
{
    options.MaximumPayloadBytes = 1024 * 1024; // 1MB 제한
    options.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        LocalCacheExpiration = TimeSpan.FromMinutes(1), // L1 (메모리)
        Expiration = TimeSpan.FromMinutes(10)           // L2 (Redis)
    };
});

// IDistributedCache(Redis)가 등록되어 있으면 자동으로 L2 백엔드로 사용합니다.
public sealed class HybridProductService(HybridCache cache, AppDbContext db)
{
    public async ValueTask<ProductDto?> GetByIdAsync(int id, CancellationToken ct)
    {
        return await cache.GetOrCreateAsync(
            key: $"products:{id}",
            state: (db, id),
            factory: static async (state, token) =>
            {
                return await state.db.Products
                    .AsNoTracking()
                    .Where(p => p.Id == state.id)
                    .Select(p => new ProductDto(p.Id, p.Name, p.Price, p.StockQuantity))
                    .FirstOrDefaultAsync(token);
            },
            tags: ["products", $"product:{id}"],
            cancellationToken: ct);
    }

    public ValueTask InvalidateProductAsync(int id, CancellationToken ct)
        => cache.RemoveByTagAsync($"product:{id}", ct);
}
```

### `HybridCache`가 뛰어난 이유

- **L1/L2 자동 계층화**: 같은 서버 안에서 반복 호출되면 L1 메모리에서 즉시 반환하고, L1에 없으면 L2 Redis에서 가져와 L1을 채웁니다.
- **내장 스탬피드 방지**: 동일 키에 대해 1,000개의 동시 미스(Miss)가 발생해도 `factory` 람다는 **단 한 번만** 실행되고 나머지 999개 요청은 그 결과를 공유합니다.
- **정적 람다(`static`) 지원**: `state` 파라미터를 통해 클로저 메모리 할당을 피할 수 있습니다.
- **태그 무효화(`RemoveByTagAsync`)**: 관련 그룹 캐시를 손쉽게 비울 수 있습니다.

---

## 11.6 실무 캐싱 패턴과 함정

1. **캐시 눈사태(Cache Avalanche) 방지**: 수많은 키에 똑같은 만료 시간(예: `10분`)을 주면 10분마다 동시에 만료되어 DB 부하가 튑니다. `TimeSpan.FromMinutes(10) + TimeSpan.FromSeconds(Random.Shared.Next(0, 60))`처럼 **지터(Jitter)**를 섞어주세요.
2. **Negative Caching(빈 결과 캐싱)**: 존재하지 않는 ID(`GET /api/products/9999999`)를 악의적으로 계속 호출하면 매번 캐시 미스가 발생해 DB로 직행합니다. `null` 결과도 짧은 TTL(예: 30초)로 캐싱해 DB를 보호할 수 있습니다.
3. **큰 객체 캐싱 금지**: 수 MB짜리 목록 전체를 단일 Redis 키에 넣으면 네트워크 지연과 Redis 단일 스레드 블로킹을 유발합니다. 키를 잘게 쪼개고 페이징 단위로 캐싱하세요.

---

## 요약

- 단일 서버의 정적 기준 정보는 `SizeLimit`을 지정한 `IMemoryCache`로 빠르게 처리합니다.
- 다중 인스턴스 환경에서는 `IDistributedCache` + Redis로 상태를 공유합니다.
- 공개 GET API 응답 전체는 `OutputCache`와 `Tag` 무효화로 손쉽게 가속할 수 있습니다.
- .NET 9의 `HybridCache`는 L1+L2 캐시 계층, 스탬피드 방지, 태그 무효화를 하나의 깔끔한 API로 통합합니다.

---

## 연습문제

1. `docker run -d --name redis-dev -p 6379:6379 redis:7-alpine`으로 로컬 Redis를 띄운 뒤, `GET /api/products/{id}`에 `IDistributedCache`를 적용해 두 번째 호출부터 SQL 로그가 찍히지 않는지 확인하세요.
2. `OutputCache`의 `"ProductCatalog"` 정책을 적용하고 `POST /api/products` 호출 시 `EvictByTagAsync("products")`로 캐시가 즉시 갱신되는지 테스트하세요.
3. `HybridCache`로 `GetOrCreateAsync`를 구현하고, `Task.WhenAll`로 동일 키를 동시에 50번 호출했을 때 `factory` 내부 카운터가 **1**만 증가하는지 확인하세요.
4. 만료 시간에 0~30초의 랜덤 지터(Jitter)를 추가하는 헬퍼 함수를 작성해 보세요.

---

[◀ 이전: 10장. 권한 인가와 Identity](ch10-권한인가와Identity.md) | [📖 목차](00-목차.md) | [다음: 12장. HttpClientFactory와 Resilience ▶](ch12-HttpClientFactory와Resilience.md)
