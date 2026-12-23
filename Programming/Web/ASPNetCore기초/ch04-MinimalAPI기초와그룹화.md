# 4장. Minimal API 기초와 그룹화

[◀ 이전: 3장. 의존성 주입과 옵션 패턴](ch03-의존성주입과옵션패턴.md) | [📖 목차](00-목차.md) | [다음: 5장. 컨트롤러와 OpenAPI ▶](ch05-컨트롤러와OpenAPI.md)

---

## 4.1 Minimal API란 무엇이며 언제 사용하는가

ASP.NET Core 6에서 처음 도입되어 .NET 8과 .NET 9를 거치며 성숙해진 **Minimal API**는 컨트롤러(Controller) 클래스와 무거운 MVC 파이프라인 없이도 간결하게 HTTP API를 정의할 수 있는 프로그래밍 모델입니다. 불필요한 보일러플레이트를 줄이고, 엔드포인트 라우팅과 의존성 주입(DI)에 직접 연결되어 빠른 시작 시간과 낮은 메모리 사용량, 그리고 **Native AOT** 호환성을 제공합니다.

내부적으로 Minimal API는 `RequestDelegateFactory`를 사용해 개발자가 작성한 람다나 메서드 그룹의 매개변수와 반환 타입을 분석하고, 최적화된 `RequestDelegate`로 변환합니다. .NET 8+에서는 **Request Delegate Generator(RDG)** 소스 제너레이터를 통해 이 변환 작업을 런타임 리플렉션이 아닌 **컴파일 타임**에 수행할 수도 있습니다.

```mermaid
flowchart LR
    A["HTTP 요청"] --> B["Kestrel / 미들웨어 파이프라인"]
    B --> C["Endpoint Routing"]
    C --> D["IEndpointFilter 체인"]
    D --> E["RequestDelegate (생성된 핸들러)"]
    E --> F["매개변수 바인딩 & DI 주입"]
    F --> G["비즈니스 로직 실행"]
    G --> H["IResult / TypedResults 직렬화"]
```

Minimal API는 다음과 같은 상황에서 특히 빛을 발합니다.

- **마이크로서비스와 경량 API**: 소수의 엔드포인트로 구성되어 빠른 기동과 낮은 리소스 점유가 중요한 서비스
- **프록시/BFF(Backend for Frontend)**: 여러 백엔드 API를 조합해 클라이언트에 맞게 변환하는 계층
- **명확한 유스케이스 중심 구조(Vertical Slice Architecture)**: 컨트롤러 단위가 아닌 기능(Feature) 단위로 엔드포인트 파일을 응집도 있게 관리하고 싶은 경우

> [!TIP]
> Minimal API가 반드시 "모든 코드를 `Program.cs` 한 파일에 몰아넣는 방식"을 의미하지는 않습니다. 이 장 후반부에서 다룰 `MapGroup`과 확장 메서드를 활용하면 대규모 프로젝트에서도 깔끔한 모듈 구조를 유지할 수 있습니다.

---

## 4.2 HTTP 메서드 매핑과 매개변수 바인딩

Minimal API는 `WebApplication` 또는 `IEndpointRouteBuilder`가 제공하는 `MapGet`, `MapPost`, `MapPut`, `MapPatch`, `MapDelete` 메서드로 라우트를 정의합니다.

### 기본 CRUD 라우트 작성

이 책의 4~7장에서는 가상의 온라인 서점 백엔드(**BookStore API**)를 예제로 사용합니다. 먼저 간단한 메모리 저장소 기반의 도서 조회 및 생성 엔드포인트를 살펴봅시다.

```csharp
using System.Collections.Concurrent;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<BookStore>();

var app = builder.Build();

app.MapGet("/api/books", (BookStore store) =>
{
    return Results.Ok(store.GetAll());
});

app.MapGet("/api/books/{id:int}", (int id, BookStore store) =>
{
    var book = store.GetById(id);
    return book is not null ? Results.Ok(book) : Results.NotFound();
});

app.MapPost("/api/books", (CreateBookRequest request, BookStore store) =>
{
    var created = store.Add(request);
    return Results.Created($"/api/books/{created.Id}", created);
});

app.MapDelete("/api/books/{id:int}", (int id, BookStore store) =>
{
    return store.Delete(id) ? Results.NoContent() : Results.NotFound();
});

app.Run();

public record Book(int Id, string Title, string Author, decimal Price);
public record CreateBookRequest(string Title, string Author, decimal Price);

public sealed class BookStore
{
    private readonly ConcurrentDictionary<int, Book> _books = new();
    private int _nextId;

    public IReadOnlyList<Book> GetAll() => _books.Values.OrderBy(b => b.Id).ToList();
    public Book? GetById(int id) => _books.GetValueOrDefault(id);

    public Book Add(CreateBookRequest req)
    {
        var id = Interlocked.Increment(ref _nextId);
        var book = new Book(id, req.Title, req.Author, req.Price);
        _books[id] = book;
        return book;
    }

    public bool Delete(int id) => _books.TryRemove(id, out _);
}
```

라우트 패턴의 `{id:int}`처럼 콜론 뒤에 **라우트 제약 조건(Route Constraint)** 을 붙이면 정수가 아닌 경로(예: `/api/books/abc`)는 라우트 매칭 단계에서 제외되어 `404 Not Found`를 반환합니다.

### 매개변수 바인딩 규칙

Minimal API는 별도 특성을 붙이지 않아도 다음 우선순위에 따라 매개변수 바인딩 출처를 자동 추론합니다.

| 출처 | 추론 조건 | 명시적 특성 |
| :--- | :--- | :--- |
| **Route** | 라우트 템플릿에 이름이 일치하는 파라미터 존재 | `[FromRoute]` |
| **Query** | `string` 또는 `TryParse`를 구현한 단순 타입 | `[FromQuery]` |
| **Header** | 자동 추론되지 않음 | `[FromHeader]` |
| **Body** | 복합 타입(class, record 등, `POST`/`PUT`/`PATCH`) | `[FromBody]` |
| **DI 서비스** | DI 컨테이너에 등록된 타입 | `[FromServices]` |
| **특수 타입** | `HttpContext`, `HttpRequest`, `CancellationToken`, `ClaimsPrincipal` 등 | 필요 없음 |

매개변수가 많아지면 핸들러 시그니처가 길어집니다. 이때 **`[AsParameters]`** 특성을 사용하면 라우트·쿼리·헤더·DI 서비스를 하나의 구조체나 클래스(레코드)로 묶을 수 있습니다.

```csharp
using Microsoft.AspNetCore.Mvc;

app.MapGet("/api/books/search", ([AsParameters] BookSearchQuery query) =>
{
    var results = query.Store.GetAll()
        .Where(b => string.IsNullOrWhiteSpace(query.Keyword) ||
                    b.Title.Contains(query.Keyword, StringComparison.OrdinalIgnoreCase))
        .Skip((query.Page - 1) * query.PageSize)
        .Take(query.PageSize)
        .ToList();

    return Results.Ok(new
    {
        query.Page,
        query.PageSize,
        query.ClientId,
        Items = results
    });
});

public readonly record struct BookSearchQuery(
    [FromQuery] string? Keyword,
    [FromQuery] int Page = 1,
    [FromQuery] int PageSize = 20,
    [FromHeader(Name = "X-Client-Id")] string? ClientId = null,
    [FromServices] BookStore Store = default!);
```

> [!IMPORTANT]
> Minimal API의 `GET` 핸들러에 DI에 등록되지 않은 복합 타입을 매개변수로 넘기면, 프레임워크는 이를 요청 본문(Body)으로 간주하려다 런타임 예외를 발생시킵니다. 서비스 등록 여부를 항상 확인하거나 `[FromServices]`를 명시하세요.

---

## 4.3 `Results` vs `TypedResults`

Minimal API 핸들러는 `IResult`를 반환할 수 있습니다. 이를 생성하는 팩터리 클래스는 크게 **`Results`** 와 **`TypedResults`** 두 가지가 있습니다.

- **`Results`**: 반환 타입이 모두 `IResult` 인터페이스로 통일됩니다. 단순하지만 컴파일 타임에 어떤 상태 코드와 페이로드를 반환하는지 알기 어렵고, OpenAPI 문서 생성 시 `.Produces<T>()` 메타데이터를 수동으로 붙여야 합니다.
- **`TypedResults`**: `Ok<T>`, `Created<T>`, `NotFound`, `NoContent`, `BadRequest<T>` 같은 구체적인 타입을 반환합니다. `Microsoft.AspNetCore.Http.HttpResults`의 유니온 타입(`Results<TResult1, TResult2, ...>`)과 함께 쓰면 다음과 같은 강력한 이점을 얻습니다.
  1. **컴파일 타임 타입 안전성**: 지정한 응답 타입 외의 결과를 반환하면 컴파일 오류가 발생합니다.
  2. **자동 OpenAPI 메타데이터 추론**: `.Produces<T>()`를 중복 작성하지 않아도 응답 스키마와 상태 코드가 OpenAPI 문서에 반영됩니다.
  3. **단위 테스트 용이성**: `IResult`를 직접 실행(Mock `HttpContext`)하지 않고도 반환된 `Ok<Book>`, `NotFound` 인스턴스의 `Result` 속성을 즉시 검증할 수 있습니다.

```csharp
using Microsoft.AspNetCore.Http.HttpResults;

app.MapGet("/api/books/{id:int}", GetBookById)
    .WithName("GetBookById");

app.MapPost("/api/books", CreateBook);

static Results<Ok<Book>, NotFound> GetBookById(int id, BookStore store)
{
    var book = store.GetById(id);
    return book is not null
        ? TypedResults.Ok(book)
        : TypedResults.NotFound();
}

static Results<CreatedAtRoute<Book>, BadRequest<string>> CreateBook(
    CreateBookRequest request,
    BookStore store)
{
    if (string.IsNullOrWhiteSpace(request.Title))
    {
        return TypedResults.BadRequest("도서 제목은 필수입니다.");
    }

    var created = store.Add(request);
    return TypedResults.CreatedAtRoute(created, "GetBookById", new { id = created.Id });
}
```

### 메서드 그룹 분리로 테스트하기

핸들러를 `internal static` 또는 `public static` 메서드로 분리해 두면, 별도의 `WebApplicationFactory` 없이도 xUnit 등에서 즉시 단위 테스트할 수 있습니다.

```csharp
// xUnit 테스트 예시
[Fact]
public void GetBookById_WhenMissing_ReturnsNotFound()
{
    var store = new BookStore();

    var response = BookEndpoints.GetBookById(999, store);

    Assert.IsType<NotFound>(response.Result);
}
```

실행 결과, HTTP 파이프라인을 거치지 않고도 밀리초 단위로 응답 타입과 값을 검증할 수 있습니다.

> [!NOTE]
> `Results<T1, T2, ...>` 제네릭 유니온 타입은 최대 6개(`Results<T1, ..., T6>`)까지 조합할 수 있습니다. 실제 REST API 엔드포인트 하나가 6개 이상의 서로 다른 응답 타입을 반환한다면, 응답 모델 설계를 단순화하거나 공통 오류 처리를 전역 예외 핸들러로 옮길 신호로 보아야 합니다.

---

## 4.4 `MapGroup`으로 엔드포인트 그룹화 및 확장 메서드 분리

엔드포인트가 늘어나기 시작하면 접두사(`/api/v1/books`), OpenAPI 태그(`WithTags`), 인증 요구(`RequireAuthorization`), 필터(`AddEndpointFilter`) 등을 모든 라우트에 반복 작성하게 됩니다. **`MapGroup`** 은 공통 라우트 접두사와 메타데이터·필터를 공유하는 중첩 가능한 그룹을 만듭니다.

### 중첩 그룹과 확장 메서드 패턴

실무에서는 기능별로 `Endpoints/` 폴더를 만들고, `IEndpointRouteBuilder` 확장 메서드를 통해 `Program.cs`를 깔끔하게 유지합니다.

```csharp
// Endpoints/BookEndpoints.cs
using Microsoft.AspNetCore.Http.HttpResults;

namespace BookStoreApi.Endpoints;

public static class BookEndpoints
{
    public static RouteGroupBuilder MapBookEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/books")
            .WithTags("Books")
            .WithOpenApi(); // .NET 8 Swashbuckle 연계 시 유용, .NET 9 내장 OpenAPI는 5장 참조

        group.MapGet("/", GetAllBooks)
            .WithName("GetAllBooks")
            .WithSummary("전체 도서 목록 조회");

        group.MapGet("/{id:int}", GetBookById)
            .WithName("GetBookById")
            .WithSummary("ID로 도서 단건 조회");

        group.MapPost("/", CreateBook)
            .WithName("CreateBook")
            .WithSummary("신규 도서 등록")
            .RequireAuthorization("AdminOnly");

        group.MapDelete("/{id:int}", DeleteBook)
            .WithName("DeleteBook")
            .WithSummary("도서 삭제")
            .RequireAuthorization("AdminOnly");

        return group;
    }

    private static Ok<IReadOnlyList<Book>> GetAllBooks(BookStore store) =>
        TypedResults.Ok(store.GetAll());

    private static Results<Ok<Book>, NotFound> GetBookById(int id, BookStore store) =>
        store.GetById(id) is { } book ? TypedResults.Ok(book) : TypedResults.NotFound();

    private static CreatedAtRoute<Book> CreateBook(CreateBookRequest request, BookStore store)
    {
        var created = store.Add(request);
        return TypedResults.CreatedAtRoute(created, "GetBookById", new { id = created.Id });
    }

    private static Results<NoContent, NotFound> DeleteBook(int id, BookStore store) =>
        store.Delete(id) ? TypedResults.NoContent() : TypedResults.NotFound();
}
```

이제 `Program.cs`에서는 상위 버전 그룹을 만들고 그 아래에 기능별 그룹을 연결합니다.

```csharp
// Program.cs
using BookStoreApi.Endpoints;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<BookStore>();
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));

var app = builder.Build();

var apiV1 = app.MapGroup("/api/v1");
apiV1.MapBookEndpoints();

app.Run();
```

그룹에 적용한 `WithTags`, `RequireAuthorization`, `AddEndpointFilter`는 해당 그룹 내부의 모든 엔드포인트와 하위 그룹에 상속됩니다. 개별 엔드포인트에서 `.AllowAnonymous()`를 호출하면 상위 그룹의 인증 요구 사항을 재정의할 수 있습니다.

---

## 4.5 `IEndpointFilter`로 횡단 관심사 처리

미들웨어는 모든 HTTP 요청에 대해 실행되므로 특정 라우트의 바인딩된 매개변수(예: `CreateBookRequest` 인스턴스)에 접근하기 어렵습니다. 반면 **`IEndpointFilter`** 는 매개변수 바인딩이 끝난 **직후**, 엔드포인트 핸들러가 실행되기 **직전/직후**에 동작합니다. 따라서 로깅, 실행 시간 측정, 입력 검증, 응답 헤더 추가, 예외 변환 같은 엔드포인트 특화 횡단 관심사에 적합합니다.

```mermaid
flowchart LR
    Req["바인딩 완료"] --> F1["Filter 1 (전처리)"]
    F1 --> F2["Filter 2 (전처리)"]
    F2 --> H["Endpoint Handler"]
    H --> F2Post["Filter 2 (후처리)"]
    F2Post --> F1Post["Filter 1 (후처리)"]
    F1Post --> Res["HTTP 응답"]
```

### 클래스 기반 필터: 실행 시간 및 요청 로깅

DI 서비스를 주입받아야 하거나 여러 엔드포인트에서 재사용할 필터는 `IEndpointFilter` 인터페이스를 구현하는 클래스로 작성합니다.

```csharp
// Filters/EndpointLoggingFilter.cs
using System.Diagnostics;

namespace BookStoreApi.Filters;

public sealed class EndpointLoggingFilter(ILogger<EndpointLoggingFilter> logger)
    : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var path = context.HttpContext.Request.Path;
        var method = context.HttpContext.Request.Method;
        var sw = Stopwatch.StartNew();

        logger.LogInformation("요청 시작: {Method} {Path}", method, path);

        var result = await next(context);

        sw.Stop();
        logger.LogInformation(
            "요청 완료: {Method} {Path} ({ElapsedMs}ms)",
            method, path, sw.ElapsedMilliseconds);

        return result;
    }
}
```

### 람다 기반 필터: 간단한 가격 검증

간단한 로직은 `AddEndpointFilter`에 람다로 직접 등록할 수 있습니다.

```csharp
var group = app.MapGroup("/api/v1/books")
    .AddEndpointFilter<EndpointLoggingFilter>();

group.MapPost("/", (CreateBookRequest request, BookStore store) =>
{
    var created = store.Add(request);
    return TypedResults.CreatedAtRoute(created, "GetBookById", new { id = created.Id });
})
.AddEndpointFilter(async (context, next) =>
{
    var request = context.GetArgument<CreateBookRequest>(0);
    if (request.Price <= 0)
    {
        return TypedResults.ValidationProblem(new Dictionary<string, string[]>
        {
            [nameof(request.Price)] = ["도서 가격은 0원보다 커야 합니다."]
        });
    }

    return await next(context);
});
```

`curl`로 잘못된 요청을 보내면 다음과 같은 응답을 확인할 수 있습니다.

```bash
curl -i -X POST http://localhost:5000/api/v1/books \
  -H "Content-Type: application/json" \
  -d '{"title":"ASP.NET Core 실무","author":"김개발","price":-1000}'
```

```text
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Price": [
      "도서 가격은 0원보다 커야 합니다."
    ]
  }
}
```

> [!WARNING]
> `context.GetArgument<T>(index)`는 매개변수 위치에 강하게 결합됩니다. 핸들러의 매개변수 순서가 바뀌면 `InvalidCastException`이 발생할 수 있으므로, 범용 검증 필터를 만들 때는 `context.Arguments.OfType<T>().FirstOrDefault()` 패턴을 사용하거나 6장에서 다룰 **FluentValidation 연동 필터**를 적용하세요.

---

## 4.6 흔한 실수와 모범 사례

1. **`Results` 대신 `TypedResults` 우선 사용**: OpenAPI 스펙과 실제 반환 코드가 어긋나는 문제를 컴파일 타임에 예방합니다.
2. **핸들러를 `Program.cs`에 과도하게 작성하지 않기**: 기능별 `MapXxxEndpoints()` 확장 메서드와 `private static` 핸들러 메서드로 분리해 가독성과 테스트성을 확보하세요.
3. **비동기 I/O와 `CancellationToken` 전파**: DB나 외부 HTTP 호출을 수행할 때는 항상 핸들러 매개변수로 `CancellationToken ct`를 받아 하위 호출까지 전달해야 합니다.
4. **미들웨어와 `IEndpointFilter` 역할 구분**: CORS, 압축, 전역 예외 처리처럼 모든 요청에 공통으로 적용할 작업은 미들웨어로, 바인딩된 DTO 검증이나 특정 그룹의 감사 로깅은 `IEndpointFilter`로 배치합니다.

---

## 요약

- Minimal API는 `RequestDelegateFactory` 기반으로 낮은 오버헤드와 높은 성능, Native AOT 호환성을 제공합니다.
- `[AsParameters]`를 활용하면 여러 라우트·쿼리·헤더·DI 매개변수를 하나의 타입으로 깔끔하게 묶을 수 있습니다.
- `TypedResults`와 `Results<T1, T2, ...>` 유니온 타입을 사용하면 컴파일 타임 타입 안전성, OpenAPI 메타데이터 자동 추론, 쉬운 단위 테스트를 동시에 얻을 수 있습니다.
- `MapGroup`과 `IEndpointRouteBuilder` 확장 메서드로 엔드포인트를 버전·도메인 단위로 계층화할 수 있습니다.
- `IEndpointFilter`는 매개변수 바인딩 이후 핸들러 전후를 가로채어 로깅, 검증, 응답 가공을 구현할 수 있는 강력한 파이프라인 확장점입니다.

## 연습문제

1. `BookEndpoints`에 도서 정보 수정(`PUT /api/v1/books/{id:int}`) 엔드포인트를 추가하세요. 반환 타입은 `Results<Ok<Book>, NotFound, ValidationProblem>`을 사용하고, 가격이 0 이하이면 `ValidationProblem`을 반환하도록 구현해 보세요.
2. `MapGroup("/api/v1/admin")` 그룹을 만들고, 하위 모든 엔드포인트에 `X-Api-Version: 1.0` 응답 헤더를 추가하는 `IEndpointFilter`를 작성해 연결하세요.
3. 도서 검색 엔드포인트(`GET /api/v1/books/search`)를 `[AsParameters]` 구조체를 이용해 확장하여 `minPrice`, `maxPrice`, `sortBy`(`title` 또는 `price`) 쿼리 매개변수를 지원하도록 구현하세요.
4. `GetBookById`와 `DeleteBook` 메서드를 각각 xUnit 단위 테스트로 작성해 정상 케이스와 존재하지 않는 ID(`NotFound`) 케이스를 모두 검증하세요.

---

[◀ 이전: 3장. 의존성 주입과 옵션 패턴](ch03-의존성주입과옵션패턴.md) | [📖 목차](00-목차.md) | [다음: 5장. 컨트롤러와 OpenAPI ▶](ch05-컨트롤러와OpenAPI.md)
