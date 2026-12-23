# 8장. EF Core 쿼리 최적화와 마이그레이션

[◀ 이전: 7장. EF Core 기초와 DbContext](ch07-EFCore기초와DbContext.md) | [📖 목차](00-목차.md) | [다음: 9장. 인증과 JWT 보안 ▶](ch09-인증과JWT보안.md)

---

7장에서 `DbContext`와 엔티티 매핑, 기본 CRUD를 익혔다면 이제는 **운영 환경에서 느려지지 않는 쿼리**와 **팀 단위로 안전하게 관리하는 스키마 변경**을 다룰 차례입니다. EF Core는 생산성이 매우 높지만, 내부 동작(변경 추적, 카테시안 곱, N+1 문제)을 이해하지 못한 채 사용하면 SQL 한 줄로 끝날 작업이 수백 번의 왕복 쿼리와 대량의 메모리 할당으로 이어집니다.

이 장에서는 `AsNoTracking`, 프로젝션, 대량 갱신/삭제(`ExecuteUpdateAsync` / `ExecuteDeleteAsync`), 분할 쿼리, 컴파일된 쿼리, 그리고 실무 배포 파이프라인에서 사용하는 EF Core 마이그레이션과 Migration Bundle을 살펴봅니다.

---

## 8.1 변경 추적 비활성화: `AsNoTracking`과 `AsNoTrackingWithIdentityResolution`

EF Core는 기본적으로 조회한 모든 엔티티의 스냅샷을 `ChangeTracker`에 저장합니다. `SaveChangesAsync()`가 호출될 때 어떤 속성이 바뀌었는지 비교해 `UPDATE` 문을 만들기 위해서입니다. 하지만 **단순 조회 API(GET)**에서는 변경 추적이 전혀 필요 없으며, 스냅샷 생성 비용과 메모리 점유만 늘어납니다.

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class ProductQueryService(AppDbContext db)
{
    // ✅ 읽기 전용 목록 조회: 변경 추적 비활성화
    public async Task<List<Product>> GetActiveProductsAsync(CancellationToken ct)
    {
        return await db.Products
            .AsNoTracking()
            .Where(p => p.IsActive)
            .OrderByDescending(p => p.CreatedAt)
            .ToListAsync(ct);
    }

    // ✅ 중복 참조가 많은 그래프 조회: Identity Resolution 활성화
    public async Task<List<Order>> GetOrdersWithCategoryAsync(CancellationToken ct)
    {
        return await db.Orders
            .AsNoTrackingWithIdentityResolution()
            .Include(o => o.Items)
                .ThenInclude(i => i.Product)
                    .ThenInclude(p => p.Category)
            .Take(50)
            .ToListAsync(ct);
    }
}
```

### `AsNoTracking` vs `AsNoTrackingWithIdentityResolution`

- **`AsNoTracking()`**: 같은 `Category`(예: `Id = 3`)가 20개 상품에 연결되어 있어도 메모리상에 **20개의 서로 다른 인스턴스**를 생성합니다. 가장 빠르고 단순한 평면(Flat) 조회에 적합합니다.
- **`AsNoTrackingWithIdentityResolution()`**: `ChangeTracker`에 스냅샷을 남기지는 않지만, 쿼리 실행 중 임시 맵을 유지해 동일 기본 키(PK)를 가진 엔티티는 **단일 인스턴스를 공유**합니다. 참조 순환이 있거나 중복 네비게이션이 많은 엔티티 그래프를 읽을 때 메모리를 절약할 수 있습니다.

> [!TIP]
> 읽기 전용 요청이 대부분인 CQRS 스타일의 `ReadDbContext`를 따로 등록한다면 `options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)`을 전역 기본값으로 지정해 실수로 `AsNoTracking()`을 빠뜨리는 일을 방지할 수 있습니다.

---

## 8.2 프로젝션(Projection): 필요한 컬럼만 조회하기

`AsNoTracking()`을 붙여도 `SELECT p.*`처럼 모든 컬럼을 가져오면 네트워크 대역폭과 역직렬화 비용이 낭비됩니다. 특히 `Description`, `JsonPayload`, `byte[]` 같은 큰 컬럼이 포함된 테이블에서는 차이가 큽니다. **`Select()`로 DTO에 직접 투영(Projection)**하면 다음과 같은 이점이 생깁니다.

1. DB에서 필요한 컬럼만 읽어 전송량을 줄입니다.
2. DTO는 엔티티가 아니므로 EF Core가 **자동으로 변경 추적을 수행하지 않습니다**. (`AsNoTracking()`이 사실상 불필요)
3. 연관 테이블 데이터를 가져올 때 `Include()`를 따로 쓰지 않아도 필요한 필드만 `JOIN`으로 계산해 가져옵니다.

```csharp
public sealed record OrderSummaryDto(
    int OrderId,
    string CustomerName,
    int ItemCount,
    decimal TotalAmount,
    DateTimeOffset CreatedAt);

public sealed class OrderQueryService(AppDbContext db)
{
    public async Task<List<OrderSummaryDto>> GetRecentSummariesAsync(
        int take,
        CancellationToken ct)
    {
        return await db.Orders
            .Where(o => o.Status != OrderStatus.Cancelled)
            .OrderByDescending(o => o.CreatedAt)
            .Take(take)
            .Select(o => new OrderSummaryDto(
                o.Id,
                o.Customer.Name,
                o.Items.Count,
                o.Items.Sum(i => i.UnitPrice * i.Quantity),
                o.CreatedAt))
            .ToListAsync(ct);
    }
}
```

위 LINQ 쿼리가 SQL Server / PostgreSQL로 번역되면 대략 다음과 같은 단일 SQL이 생성됩니다.

```sql
SELECT TOP(@__p_0)
    [o].[Id] AS [OrderId],
    [c].[Name] AS [CustomerName],
    (SELECT COUNT(*) FROM [OrderItems] AS [i] WHERE [o].[Id] = [i].[OrderId]) AS [ItemCount],
    COALESCE((SELECT SUM([i0].[UnitPrice] * CAST([i0].[Quantity] AS decimal(18,2)))
              FROM [OrderItems] AS [i0]
              WHERE [o].[Id] = [i0].[OrderId]), 0.0) AS [TotalAmount],
    [o].[CreatedAt]
FROM [Orders] AS [o]
INNER JOIN [Customers] AS [c] ON [o].[CustomerId] = [c].[Id]
WHERE [o].[Status] <> 3
ORDER BY [o].[CreatedAt] DESC
```

> [!WARNING]
> `.Select()` 내부에서 C# 메서드를 호출하면 EF Core가 SQL로 번역하지 못해 런타임 예외(`InvalidOperationException`)가 발생하거나, 일부 패턴에서 클라이언트 평가로 밀려 성능이 급락합니다. 계산 로직은 SQL 표현식으로 작성하거나 `ToListAsync()` 이후 메모리에서 변환하세요.

---

## 8.3 N+1 문제와 분할 쿼리(`AsSplitQuery`)

### N+1 문제의 전형적인 모습

반복문 안에서 네비게이션 프로퍼티를 지연 로딩(Lazy Loading)하거나 개별 조회하면, 목록 1번 쿼리 후 각 항목마다 1번씩 추가 쿼리가 나가 총 `N + 1`번의 왕복이 발생합니다. 실무 API에서는 원칙적으로 **지연 로딩을 끄고** `Select()` 프로젝션이나 명시적 `Include()`를 사용합니다.

### 카테시안 곱(Cartesian Explosion)과 분할 쿼리

하나의 부모 엔티티에 여러 1:N 컬렉션을 동시에 `Include()`하면 단일 `LEFT JOIN` 쿼리가 만들어집니다. 예를 들어 주문 1건에 상품 10개와 결제 이력 5건이 있다면 조인 결과는 `10 × 5 = 50`행이 됩니다. 컬럼 수까지 많다면 중복 전송 데이터가 폭증합니다.

이럴 때 **`AsSplitQuery()`**를 사용하면 컬렉션마다 별도의 `SELECT` 쿼리로 나누어 실행합니다.

```csharp
var order = await db.Orders
    .AsNoTracking()
    .AsSplitQuery()
    .Include(o => o.Items)
    .Include(o => o.PaymentHistories)
    .Include(o => o.Shipments)
    .FirstOrDefaultAsync(o => o.Id == orderId, ct);
```

| 구분 | 단일 쿼리 (`AsSingleQuery`, 기본값) | 분할 쿼리 (`AsSplitQuery`) |
|------|------------------------------------|---------------------------|
| SQL 왕복 횟수 | 1회 | `1 + 컬렉션 수`회 |
| 데이터 중복 전송 | 컬렉션이 여러 개면 기하급수적 증가 | 없음 |
| 읽기 일관성 | 단일 쿼리 시점 보장 | 쿼리 사이 미세한 데이터 변경 가능(필요 시 트랜잭션 사용) |
| 적합한 상황 | 1:1 또는 단일 1:N `Include` | 2개 이상의 1:N 컬렉션 동시 `Include` |

> [!TIP]
> 분할 쿼리를 사용할 때 엄격한 읽기 일관성이 필요하다면 `await using var tx = await db.Database.BeginTransactionAsync(IsolationLevel.RepeatableRead, ct);` 또는 `Snapshot` 격리 수준 안에서 실행합니다.

---

## 8.4 대량 갱신과 삭제: `ExecuteUpdateAsync` / `ExecuteDeleteAsync`

전통적인 방식에서는 10,000건의 만료된 토큰을 삭제하려면 10,000건을 메모리로 `SELECT`한 뒤 `RemoveRange()`하고 `SaveChangesAsync()`를 호출해야 했습니다. .NET 7부터 도입되고 .NET 8/9에서 안정적으로 자리 잡은 `ExecuteUpdateAsync`와 `ExecuteDeleteAsync`는 **엔티티를 메모리에 올리지 않고 단일 SQL `UPDATE` / `DELETE` 문으로 즉시 실행**합니다.

```csharp
public sealed class MaintenanceService(AppDbContext db)
{
    // 1) 만료된 세션 일괄 삭제
    public async Task<int> PurgeExpiredSessionsAsync(DateTimeOffset now, CancellationToken ct)
    {
        return await db.UserSessions
            .Where(s => s.ExpiresAt < now)
            .ExecuteDeleteAsync(ct);
    }

    // 2) 특정 카테고리 상품 가격 10% 인상 + 수정 시각 갱신
    public async Task<int> IncreaseCategoryPriceAsync(
        int categoryId,
        decimal multiplier,
        CancellationToken ct)
    {
        return await db.Products
            .Where(p => p.CategoryId == categoryId && p.IsActive)
            .ExecuteUpdateAsync(setters => setters
                .SetProperty(p => p.Price, p => Math.Round(p.Price * multiplier, 0))
                .SetProperty(p => p.UpdatedAt, DateTimeOffset.UtcNow),
                ct);
    }
}
```

### 반드시 기억해야 할 주의사항

- `ExecuteUpdateAsync` / `ExecuteDeleteAsync`는 **`ChangeTracker`를 완전히 우회**합니다.
- 이미 메모리에 추적 중인 엔티티의 속성은 자동으로 갱신되지 않으므로, 같은 `DbContext` 인스턴스에서 이어서 해당 엔티티를 조회한다면 `ChangeTracker.Clear()`를 고려해야 합니다.
- `SaveChangesInterceptor`(예: 감사 로그, `UpdatedAt` 자동 채움)나 낙관적 동시성 토큰(`RowVersion`) 검사가 **자동으로 실행되지 않습니다**. 필요한 컬럼은 `SetProperty()`로 직접 지정하고, 동시성 검사가 필요하면 `Where()` 조건에 포함하세요.

---

## 8.5 컴파일된 쿼리(Compiled Query)

EF Core는 LINQ 식 트리를 SQL로 변환한 뒤 내부 캐시에 저장합니다. 그래도 매 호출마다 식 트리를 해싱하고 캐시 키를 계산하는 미세한 CPU 비용이 발생합니다. 초당 수천 건 이상 호출되는 초고빈도 핵심 조회 쿼리에는 **`EF.CompileAsyncQuery`**를 사용해 컴파일 비용을 완전히 제거할 수 있습니다.

```csharp
public static class ProductCompiledQueries
{
    public static readonly Func<AppDbContext, int, CancellationToken, Task<ProductDto?>> GetByIdAsync =
        EF.CompileAsyncQuery(
            (AppDbContext db, int id, CancellationToken ct) =>
                db.Products
                    .AsNoTracking()
                    .Where(p => p.Id == id)
                    .Select(p => new ProductDto(p.Id, p.Name, p.Price, p.StockQuantity))
                    .FirstOrDefault());
}

// 사용 예시 (Minimal API)
app.MapGet("/api/products/{id:int}", async (int id, AppDbContext db, CancellationToken ct) =>
{
    var dto = await ProductCompiledQueries.GetByIdAsync(db, id, ct);
    return dto is null ? Results.NotFound() : Results.Ok(dto);
});
```

> [!NOTE]
> `EF.CompileAsyncQuery`의 `CancellationToken` 인자는 델리게이트 마지막에 두면 EF Core가 자동으로 `FirstOrDefaultAsync` 등의 비동기 실행에 연결합니다. 단, 모든 쿼리를 컴파일할 필요는 없으며 프로파일링에서 병목이 확인된 핫패스(Hot Path) 쿼리에 선별적으로 적용하세요.

---

## 8.6 페이지네이션: 오프셋 vs 키셋(Cursor)

`Skip((page - 1) * pageSize).Take(pageSize)` 방식은 구현이 단순하지만 `page`가 뒤로 갈수록 DB가 앞쪽 행을 모두 읽고 버려야 하므로 느려집니다. 대용량 피드나 로그 조회에서는 마지막으로 본 `(CreatedAt, Id)`를 기준으로 조회하는 **키셋(Keyset) 페이지네이션**이 훨씬 유리합니다.

```csharp
public sealed record CursorPage<T>(IReadOnlyList<T> Items, string? NextCursor, bool HasNext);

public async Task<CursorPage<ProductDto>> GetProductsByCursorAsync(
    DateTimeOffset? lastCreatedAt,
    int? lastId,
    int pageSize,
    CancellationToken ct)
{
    var query = db.Products.AsNoTracking();

    if (lastCreatedAt is not null && lastId is not null)
    {
        query = query.Where(p =>
            p.CreatedAt < lastCreatedAt ||
            (p.CreatedAt == lastCreatedAt && p.Id < lastId));
    }

    var rows = await query
        .OrderByDescending(p => p.CreatedAt)
        .ThenByDescending(p => p.Id)
        .Take(pageSize + 1)
        .Select(p => new { p.Id, p.Name, p.Price, p.StockQuantity, p.CreatedAt })
        .ToListAsync(ct);

    var hasNext = rows.Count > pageSize;
    var items = rows.Take(pageSize)
        .Select(r => new ProductDto(r.Id, r.Name, r.Price, r.StockQuantity))
        .ToList();

    var nextCursor = hasNext
        ? $"{rows[pageSize - 1].CreatedAt:O}|{rows[pageSize - 1].Id}"
        : null;

    return new CursorPage<ProductDto>(items, nextCursor, hasNext);
}
```

이 쿼리를 빠르게 만들려면 `(CreatedAt DESC, Id DESC)` 복합 인덱스를 엔티티 구성(`OnModelCreating`)에 반드시 추가합니다.

```csharp
modelBuilder.Entity<Product>()
    .HasIndex(p => new { p.CreatedAt, p.Id })
    .IsDescending(true, true);
```

---

## 8.7 EF Core 마이그레이션과 Migration Bundle

개발 환경에서는 `dotnet ef database update`로 스키마를 맞추지만, 운영 환경에서는 애플리케이션 시작 시 `Database.MigrateAsync()`를 호출하는 방식이 **다중 인스턴스 동시 실행 경쟁(Race Condition)**과 **과도한 DB 권한 부여** 문제를 일으킬 수 있습니다.

### 1. 마이그레이션 생성 및 SQL 검토

```bash
# dotnet-ef 도구 설치 (최초 1회)
dotnet tool install --global dotnet-ef

# 마이그레이션 생성
dotnet ef migrations add AddProductCursorIndex \
  --project src/Shop.Infrastructure \
  --startup-project src/Shop.Api

# 멱등(Idempotent) SQL 스크립트 추출 및 DBA/코드 리뷰
dotnet ef migrations script --idempotent \
  --project src/Shop.Infrastructure \
  --startup-project src/Shop.Api \
  --output artifacts/migrate.sql
```

### 2. Migration Bundle로 CI/CD 배포 자동화

**Migration Bundle**은 모든 마이그레이션과 EF 런타임을 단일 실행 파일(`efbundle` / `efbundle.exe`)로 패키징합니다. CI/CD 서버나 운영 배포 컨테이너에는 .NET SDK가 없어도 되며, 소스 코드 없이 안전하게 DB 마이그레이션을 실행할 수 있습니다.

```bash
# 리눅스 컨테이너용 self-contained 번들 생성
dotnet ef migrations bundle \
  --project src/Shop.Infrastructure \
  --startup-project src/Shop.Api \
  --self-contained \
  --runtime linux-x64 \
  --output artifacts/efbundle

# 운영 배포 파이프라인에서 실행 (연결 문자열은 환경 변수/시크릿으로 주입)
./artifacts/efbundle --connection "$PROD_CONNECTION_STRING"
```

### 실행 결과 예시

```text
Building...
Build succeeded.
Done. To undo this action, use 'ef migrations remove'
Building bundle...
Done. Migrations Bundle: artifacts/efbundle

Applying migration '20260410083012_InitialCreate'.
Applying migration '20260415112045_AddProductCursorIndex'.
Done.
```

> [!IMPORTANT]
> **무중단 배포(Blue/Green, Rolling Update)** 시에는 **Expand and Contract 패턴**을 지키세요. 컬럼 이름을 바로 바꾸거나 삭제하지 말고, 1단계 배포에서 새 컬럼을 추가(Expand)해 애플리케이션이 두 컬럼을 모두 호환하도록 배포한 뒤, 다음 배포에서 기존 컬럼을 제거(Contract)합니다.

---

## 요약

- 읽기 전용 엔티티 조회에는 `AsNoTracking()`을 사용하고, 중복 네비게이션이 많은 그래프에는 `AsNoTrackingWithIdentityResolution()`을 사용합니다.
- API 응답에는 `Select()` 프로젝션을 사용해 필요한 컬럼만 가져오면 네트워크 전송량과 메모리 할당이 줄고 변경 추적도 자동으로 생략됩니다.
- 다중 컬렉션 `Include()`로 인한 카테시안 곱은 `AsSplitQuery()`로 완화합니다.
- 대량 수정/삭제는 `ExecuteUpdateAsync()` / `ExecuteDeleteAsync()`로 단일 SQL에 위임하되, `ChangeTracker`와 인터셉터가 우회됨을 유의합니다.
- 대용량 목록은 키셋 페이지네이션과 복합 인덱스를 결합하고, 운영 스키마 배포는 `--idempotent` SQL 스크립트 또는 `efbundle`로 자동화합니다.

---

## 연습문제

1. 주문 목록 API에서 `Include(o => o.Items).Include(o => o.Customer)`로 엔티티를 반환하고 있는 코드를 `OrderSummaryDto` 프로젝션으로 리팩터링하고, 생성되는 SQL이 어떻게 달라지는지 EF Core 로그(`LogTo(Console.WriteLine)`)로 비교해 보세요.
2. `Products` 테이블에서 `LastViewedAt`이 1년 이상 지난 비활성 상품을 한 번의 SQL `DELETE`로 제거하는 `ExecuteDeleteAsync` 메서드를 작성하고, 이 작업 후 동일 `DbContext`에서 주의해야 할 점을 설명하세요.
3. 주문 상세 조회 쿼리에 `Items`와 `PaymentHistories`를 동시에 로딩할 때 `AsSingleQuery()`와 `AsSplitQuery()`의 생성 SQL 및 반환 행 수를 비교해 보세요.
4. 현재 프로젝트에서 `dotnet ef migrations bundle`을 생성해 로컬 테스트 DB에 적용하는 PowerShell/Bash 스크립트를 작성하세요.

---

[◀ 이전: 7장. EF Core 기초와 DbContext](ch07-EFCore기초와DbContext.md) | [📖 목차](00-목차.md) | [다음: 9장. 인증과 JWT 보안 ▶](ch09-인증과JWT보안.md)
