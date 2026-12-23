# 7장. EF Core 기초와 DbContext

[◀ 이전: 6장. 모델 바인딩, 검증, ProblemDetails](ch06-모델바인딩_검증_ProblemDetails.md) | [📖 목차](00-목차.md) | [다음: 8장. EF Core 쿼리 최적화와 마이그레이션 ▶](ch08-EFCore쿼리최적화와마이그레이션.md)

---

## 7.1 EF Core 8/9 아키텍처와 PostgreSQL(`Npgsql`) 환경 구성

**Entity Framework Core(EF Core)** 는 .NET 공식 객체-관계 매퍼(ORM)입니다. 개발자가 C# 도메인 객체와 LINQ 쿼리로 코드를 작성하면, DB 프로바이더가 이를 대상 데이터베이스(PostgreSQL, SQL Server, SQLite 등)에 맞는 SQL로 번역해 실행합니다.

이번 장에서는 실무 백엔드에서 가장 많이 선택되는 **PostgreSQL**과 **`Npgsql.EntityFrameworkCore.PostgreSQL`** 프로바이더를 사용해 BookStore API의 영속성 계층을 구축합니다.

### 1) Docker Compose로 로컬 PostgreSQL 실행

프로젝트 루트에 `compose.yaml` 파일을 작성합니다.

```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: bookstore-postgres
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: local_dev_password
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

터미널에서 컨테이너를 실행합니다.

```bash
docker compose up -d
```

### 2) NuGet 패키지 설치

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
```

- **`Npgsql.EntityFrameworkCore.PostgreSQL`**: PostgreSQL용 EF Core 프로바이더
- **`Microsoft.EntityFrameworkCore.Design`**: `dotnet ef` 마이그레이션 도구가 사용하는 디자인 타임 패키지

### 3) 연결 문자열 관리

개발 환경용 연결 문자열은 `appsettings.Development.json` 또는 `dotnet user-secrets`에 저장합니다. (운영 환경에서는 환경 변수나 Secret Manager로 주입합니다.)

```json
{
  "ConnectionStrings": {
    "BookStoreDb": "Host=localhost;Port=5432;Database=bookstore;Username=postgres;Password=local_dev_password"
  }
}
```

> [!WARNING]
> 운영 DB 비밀번호나 인증 토큰이 포함된 연결 문자열을 `appsettings.json`에 적어 Git 저장소에 커밋하면 절대 안 됩니다.

---

## 7.2 `DbContext` 수명 주기와 동작 원리

`DbContext`는 데이터베이스와의 **세션(Session)** 을 나타내며, 다음 두 가지 핵심 디자인 패턴을 동시에 구현합니다.

- **Unit of Work (작업 단위)**: 여러 엔티티 변경 사항(추가·수정·삭제)을 메모리에 모았다가 `SaveChangesAsync()` 호출 시 단일 트랜잭션으로 한꺼번에 DB에 반영합니다.
- **Change Tracker (변경 추적기)**: 조회한 엔티티의 초기 스냅샷을 메모리에 보관하고 있다가, 값이 바뀐 속성만 감지해 최소한의 `UPDATE` SQL을 생성합니다.

```mermaid
flowchart LR
    API["Endpoint / Service"] --> Ctx["BookStoreDbContext (Scoped)"]
    Ctx --> Set["DbSet&lt;Book&gt; / DbSet&lt;Author&gt;"]
    Ctx --> CT["Change Tracker"]
    Set --> Prov["Npgsql Provider"]
    CT --> Prov
    Prov --> PG[("PostgreSQL")]
```

### `BookStoreDbContext` 작성

```csharp
// Infrastructure/Persistence/BookStoreDbContext.cs
using BookStoreApi.Domain;
using Microsoft.EntityFrameworkCore;

namespace BookStoreApi.Infrastructure.Persistence;

public sealed class BookStoreDbContext(DbContextOptions<BookStoreDbContext> options)
    : DbContext(options)
{
    public DbSet<Book> Books => Set<Book>();
    public DbSet<Author> Authors => Set<Author>();
    public DbSet<Category> Categories => Set<Category>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // 같은 어셈블리에 있는 모든 IEntityTypeConfiguration<T> 자동 적용
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(BookStoreDbContext).Assembly);
    }
}
```

### 반드시 기억해야 할 스레드 안전성 규칙

`DbContext`는 **스레드 안전(Thread-safe)하지 않습니다.** 따라서 다음과 같은 코드는 런타임 예외(`A second operation was started on this context instance before a previous operation completed`)를 일으킵니다.

```csharp
// 잘못된 예: 같은 DbContext로 두 쿼리를 병렬 실행
var booksTask = db.Books.ToListAsync();
var authorsTask = db.Authors.ToListAsync();
await Task.WhenAll(booksTask, authorsTask); // 예외 발생!

// 올바른 예: 순차적으로 await
var books = await db.Books.ToListAsync(ct);
var authors = await db.Authors.ToListAsync(ct);
```

또한 `Singleton` 서비스에 `Scoped` 수명인 `DbContext`를 주입하려고 하면 ASP.NET Core의 DI 수명 검증기가 즉시 오류를 발생시킵니다.

---

## 7.3 `AddDbContext` vs `AddDbContextPool`

DI 컨테이너에 `DbContext`를 등록하는 방법은 대표적으로 `AddDbContext`와 `AddDbContextPool` 두 가지가 있습니다.

| 구분 | `AddDbContext<T>` | `AddDbContextPool<T>` |
| :--- | :--- | :--- |
| **인스턴스 생성** | HTTP 요청마다 새 `DbContext` 생성 | 풀(Pool)에서 기존 인스턴스를 재사용(리셋 후 반환) |
| **성능 특성** | 매 요청 메모리 할당 및 내부 서비스 초기화 | 고트래픽 환경에서 할당·초기화 오버헤드 대폭 감소 |
| **기본 수명** | `Scoped` | `Scoped` (풀 자체는 내부 Singleton) |
| **상태 저장 주의** | 생성자에서 사용자별 서비스 주입 가능 | **요청별 상태(예: `CurrentUserId`)나 Scoped 서비스 주입 불가** |

```csharp
// Program.cs: 고성능을 위한 AddDbContextPool 등록
var connectionString = builder.Configuration.GetConnectionString("BookStoreDb")
    ?? throw new InvalidOperationException("BookStoreDb 연결 문자열이 설정되지 않았습니다.");

builder.Services.AddDbContextPool<BookStoreDbContext>(options =>
{
    options.UseNpgsql(connectionString, npgsql =>
    {
        npgsql.EnableRetryOnFailure(
            maxRetryCount: 3,
            maxRetryDelay: TimeSpan.FromSeconds(5),
            errorCodesToAdd: null);
    });

    if (builder.Environment.IsDevelopment())
    {
        options.EnableDetailedErrors();
        options.EnableSensitiveDataLogging(); // SQL 파라미터 값 로깅 (운영 환경 절대 금지!)
    }
}, poolSize: 128);
```

> [!IMPORTANT]
> `AddDbContextPool`로 등록된 `DbContext`는 인스턴스가 여러 HTTP 요청 사이에서 재사용되므로, `OnConfiguring`에 동적 상태를 넣거나 생성자에 `Scoped` 서비스를 주입하면 안 됩니다. 멀티 테넌시(`TenantId`별 필터 등)처럼 요청마다 다른 상태를 `DbContext` 내부에 보관해야 한다면 `AddDbContext`를 사용하세요.

백그라운드 작업(`IHostedService`)이나 진정한 병렬 쿼리가 필요할 때는 **`IDbContextFactory<BookStoreDbContext>`** (`AddPooledDbContextFactory`)를 주입받아 작업 단위로 독립적인 `await using var db = await factory.CreateDbContextAsync(ct);`를 생성해 사용합니다.

---

## 7.4 도메인 엔티티 설계와 Fluent API (`IEntityTypeConfiguration<T>`)

도메인 엔티티에 `[Table]`, `[Column]`, `[MaxLength]` 같은 어트리뷰트를 잔뜩 붙이면 도메인 모델이 특정 DB 스키마에 오염됩니다. 실무에서는 **엔티티는 순수 C# 클래스(POCO)** 로 유지하고, DB 매핑 규칙은 **`IEntityTypeConfiguration<T>`** 를 구현한 별도 설정 클래스(Fluent API)로 분리하는 것이 정석입니다.

### 도메인 엔티티 정의

```csharp
// Domain/Entities.cs
namespace BookStoreApi.Domain;

public sealed class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Bio { get; set; }
    public ICollection<Book> Books { get; set; } = [];
}

public sealed class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public ICollection<Book> Books { get; set; } = [];
}

public sealed class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Isbn { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public DateOnly PublishedOn { get; set; }
    public DateTimeOffset CreatedAt { get; set; } = DateTimeOffset.UtcNow;

    // 1:N 관계 (Author -> Books)
    public int AuthorId { get; set; }
    public Author Author { get; set; } = null!;

    // N:M 관계 (Books <-> Categories)
    public ICollection<Category> Categories { get; set; } = [];

    // EF Core 8+ 복합 타입 (ComplexProperty)
    public BookMetadata Metadata { get; set; } = new();
}

public sealed class BookMetadata
{
    public string Publisher { get; set; } = string.Empty;
    public int PageCount { get; set; }
    public string Language { get; set; } = "ko";
}
```

### `IEntityTypeConfiguration<T>` 구현

```csharp
// Infrastructure/Persistence/Configurations/BookConfiguration.cs
using BookStoreApi.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace BookStoreApi.Infrastructure.Persistence.Configurations;

public sealed class BookConfiguration : IEntityTypeConfiguration<Book>
{
    public void Configure(EntityTypeBuilder<Book> builder)
    {
        builder.ToTable("books");

        builder.HasKey(b => b.Id);

        builder.Property(b => b.Title)
            .IsRequired()
            .HasMaxLength(200);

        builder.Property(b => b.Isbn)
            .IsRequired()
            .HasMaxLength(13);

        // PostgreSQL 고유 인덱스 및 체크 제약 조건
        builder.HasIndex(b => b.Isbn)
            .IsUnique();

        builder.ToTable(t =>
            t.HasCheckConstraint("CK_books_price_positive", "\"Price\" > 0"));

        builder.Property(b => b.Price)
            .HasPrecision(12, 2);

        builder.Property(b => b.CreatedAt)
            .HasDefaultValueSql("now()");

        // 1:N 관계 설정 (Author 삭제 시 도서가 있으면 삭제 방지)
        builder.HasOne(b => b.Author)
            .WithMany(a => a.Books)
            .HasForeignKey(b => b.AuthorId)
            .OnDelete(DeleteBehavior.Restrict);

        // N:M 조인 테이블 명시
        builder.HasMany(b => b.Categories)
            .WithMany(c => c.Books)
            .UsingEntity("book_categories");

        // EF Core 8+ 복합 타입 매핑 (별도 조인 없이 같은 books 테이블 컬럼으로 저장)
        builder.ComplexProperty(b => b.Metadata, meta =>
        {
            meta.Property(m => m.Publisher).HasMaxLength(150).HasColumnName("publisher");
            meta.Property(m => m.PageCount).HasColumnName("page_count");
            meta.Property(m => m.Language).HasMaxLength(10).HasColumnName("language");
        });
    }
}
```

> [!TIP]
> PostgreSQL에서는 일반적으로 스네이크 케이스(`snake_case`) 컬럼명을 선호합니다. `EFCore.NamingConventions` 패키지를 설치하고 `.UseSnakeCaseNamingConvention()`을 추가하면 모든 테이블·컬럼·인덱스 이름을 자동으로 `snake_case`로 변환할 수 있습니다.

---

## 7.5 EF Core 8/9 핵심 신기능 맛보기

EF Core 8과 9에서는 개발 생산성과 성능을 크게 끌어올리는 기능이 대거 추가되었습니다.

### 1) JSON 컬럼 매핑 (`ToJson()`)

반정형 데이터(예: 도서의 추가 속성 목록이나 리뷰 요약)를 PostgreSQL의 `jsonb` 컬럼으로 저장하고 LINQ로 내부 속성을 바로 질의할 수 있습니다.

```csharp
// 별도 설정 예시
builder.OwnsOne(b => b.ExtraInfo, owned =>
{
    owned.ToJson("extra_info");
});
```

### 2) 원시 컬렉션(Primitive Collections) 매핑

`List<string>` 같은 단순 타입 컬렉션을 별도 조인 테이블 없이 PostgreSQL 배열(`text[]`)이나 JSON 컬럼으로 매핑해 `tags.Contains("dotnet")` 같은 LINQ 쿼리를 실행할 수 있습니다.

### 3) 벌크 연산: `ExecuteUpdateAsync` / `ExecuteDeleteAsync`

엔티티를 메모리로 불러와 Change Tracker로 하나씩 수정할 필요 없이, 단일 SQL `UPDATE`/`DELETE` 문으로 대량 데이터를 처리합니다.

```csharp
// 특정 저자의 도서 가격을 한 번의 SQL로 10% 인상
var updatedRows = await db.Books
    .Where(b => b.AuthorId == authorId)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(b => b.Price, b => b.Price * 1.1m),
        cancellationToken);

// 오래된 초안 데이터 일괄 삭제
var deletedRows = await db.Books
    .Where(b => b.Price <= 0)
    .ExecuteDeleteAsync(cancellationToken);
```

실행되는 SQL은 다음과 같이 매우 간결합니다.

```sql
UPDATE books AS b
SET "Price" = b."Price" * 1.1
WHERE b."AuthorId" = @__authorId_0;
```

> [!WARNING]
> `ExecuteUpdateAsync`와 `ExecuteDeleteAsync`는 Change Tracker를 거치지 않고 DB에 **직접 SQL을 실행**합니다. 따라서 이미 같은 `DbContext` 메모리에 추적 중인 엔티티는 자동으로 갱신되지 않으므로, 이후 동일 엔티티를 읽어야 한다면 주의하세요.

---

## 7.6 흔한 실수와 모범 사례

1. **`EnableSensitiveDataLogging()`은 개발 환경 전용**: 운영 환경에 켜두면 개인정보나 비밀번호가 로그에 평문으로 기록됩니다.
2. **관계 삭제 동작(`DeleteBehavior`) 명시**: 기본값인 `Cascade`로 인해 저자 한 명을 지웠더니 관련 도서와 주문 기록까지 연쇄 삭제되는 사고를 막기 위해 `Restrict` 등을 명시적으로 지정합니다.
3. **고정밀 금액 타입 사용**: `Price` 같은 금액 필드에 `float`/`double`을 절대 쓰지 말고, `decimal` + `HasPrecision(12, 2)`를 사용하세요.
4. **마이그레이션은 다음 장에서 본격적으로**: `EnsureCreated()`는 개발 초기 프로토타입 외에는 사용하지 말고, 8장에서 다룰 **EF Core 마이그레이션(`dotnet ef migrations`)** 으로 스키마 버전을 관리합니다.

---

## 요약

- `Npgsql.EntityFrameworkCore.PostgreSQL`과 Docker Compose로 현대적인 PostgreSQL 기반 EF Core 8/9 환경을 손쉽게 구축할 수 있습니다.
- `DbContext`는 **Unit of Work**와 **Change Tracker**를 담당하며 스레드 안전하지 않으므로 병렬 쿼리 실행을 피해야 합니다.
- 고트래픽 API에서는 `AddDbContextPool`로 인스턴스 할당 오버헤드를 줄일 수 있으나, 요청별 상태를 `DbContext` 내부에 보관하지 않는다는 전제가 필요합니다.
- 도메인 엔티티는 순수 POCO로 두고, **`IEntityTypeConfiguration<T>`** + `ApplyConfigurationsFromAssembly`로 매핑 규칙을 깔끔하게 분리합니다.
- EF Core 8/9의 `ComplexProperty`, `ToJson()`, 원시 컬렉션, `ExecuteUpdateAsync`/`ExecuteDeleteAsync`를 적절히 활용하면 모델링 유연성과 DB 성능이 크게 향상됩니다.

## 연습문제

1. `Author`와 `Category` 엔티티에 대한 `AuthorConfiguration` 및 `CategoryConfiguration`을 각각 `IEntityTypeConfiguration<T>`로 작성하세요. (`Name` 필수 및 길이 제한, `Category.Name` 고유 인덱스 포함)
2. `Program.cs`에서 `AddDbContextPool<BookStoreDbContext>`와 `EnableRetryOnFailure`를 설정하고, 개발 환경에서만 SQL 파라미터 로깅이 활성화되도록 구성하세요.
3. `BookStoreDbContext`를 이용해 도서를 생성하고(`POST /api/v1/books`), 조회하는(`GET /api/v1/books/{id:int}`) Minimal API 엔드포인트를 작성하세요. 이때 `CancellationToken`을 EF Core 비동기 메서드에 모두 전달합니다.
4. 특정 출판사(`b.Metadata.Publisher`)의 도서 가격을 한 번의 SQL 쿼리로 5% 할인하는 `ExecuteUpdateAsync` 코드를 작성해 보세요.

---

[◀ 이전: 6장. 모델 바인딩, 검증, ProblemDetails](ch06-모델바인딩_검증_ProblemDetails.md) | [📖 목차](00-목차.md) | [다음: 8장. EF Core 쿼리 최적화와 마이그레이션 ▶](ch08-EFCore쿼리최적화와마이그레이션.md)
