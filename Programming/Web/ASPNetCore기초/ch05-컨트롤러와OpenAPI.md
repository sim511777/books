# 5장. 컨트롤러와 OpenAPI

[◀ 이전: 4장. Minimal API 기초와 그룹화](ch04-MinimalAPI기초와그룹화.md) | [📖 목차](00-목차.md) | [다음: 6장. 모델 바인딩, 검증, ProblemDetails ▶](ch06-모델바인딩_검증_ProblemDetails.md)

---

## 5.1 `ControllerBase`와 `[ApiController]` 특성

4장에서 Minimal API를 살펴봤다면, 이번 장에서는 전통적이면서도 여전히 대규모 엔터프라이즈 백엔드에서 널리 쓰이는 **컨트롤러(Controller) 기반 Web API**와 API 문서화 표준인 **OpenAPI**를 다룹니다.

Web API를 작성할 때는 뷰(View) 렌더링 기능이 없는 **`ControllerBase`** 클래스를 상속합니다. (`Controller` 클래스는 `ControllerBase`를 상속하고 Razor View 지원 메서드를 추가한 것이므로 순수 REST API에서는 `ControllerBase`를 쓰는 것이 올바릅니다.)

### `[ApiController]`가 자동으로 제공하는 5가지 동작

컨트롤러 클래스에 `[ApiController]` 특성을 붙이면 API 개발 시 반복되는 작업을 프레임워크가 자동으로 처리해 줍니다.

1. **특성 라우팅(Attribute Routing) 필수화**: `[Route(...)]` 없이는 액션이 매칭되지 않도록 강제합니다.
2. **자동 HTTP 400 응답**: 모델 검증(`ModelState`)에 실패하면 개발자가 `if (!ModelState.IsValid)`를 쓰지 않아도 `ValidationProblemDetails`(400 Bad Request)를 즉시 반환합니다.
3. **바인딩 출처 자동 추론**: 복합 타입은 `[FromBody]`, 단순 타입은 라우트/쿼리, `IFormFile`은 `[FromForm]`으로 자동 지정합니다.
4. **멀티파트/폼 데이터 추론**: `IFormFile` 매개변수가 있으면 요청 콘텐츠 타입을 `multipart/form-data`로 추론합니다.
5. **ProblemDetails 오류 응답**: 400·404 등 클라이언트 오류 상태 코드 결과를 RFC 표준 `ProblemDetails` 포맷으로 감쌉니다.

```csharp
// Program.cs (컨트롤러 등록)
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<BookStore>();

var app = builder.Build();

app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## 5.2 RESTful 라우팅과 `ActionResult<T>`

컨트롤러의 액션 메서드는 반환 타입으로 `IActionResult` 대신 **`ActionResult<T>`** 를 사용하는 것이 권장됩니다. `ActionResult<T>`는 `Book` 같은 실제 도메인/DTO 객체와 `NotFound()`, `BadRequest()` 같은 상태 코드 결과를 모두 반환할 수 있으며, OpenAPI 생성기가 성공 응답의 JSON 스키마를 자동으로 인식하게 해 줍니다.

```csharp
// Controllers/BooksController.cs
using Microsoft.AspNetCore.Mvc;

namespace BookStoreApi.Controllers;

[ApiController]
[Route("api/v1/[controller]")]
[Produces("application/json")]
public sealed class BooksController(
    BookStore store,
    ILogger<BooksController> logger) : ControllerBase
{
    /// <summary>전체 도서 목록을 조회합니다.</summary>
    [HttpGet]
    [ProducesResponseType<IReadOnlyList<Book>>(StatusCodes.Status200OK)]
    public ActionResult<IReadOnlyList<Book>> GetAll()
    {
        return Ok(store.GetAll());
    }

    /// <summary>ID로 단일 도서를 조회합니다.</summary>
    [HttpGet("{id:int}", Name = nameof(GetById))]
    [ProducesResponseType<Book>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public ActionResult<Book> GetById(int id)
    {
        var book = store.GetById(id);
        if (book is null)
        {
            logger.LogWarning("존재하지 않는 도서 조회 시도: BookId={BookId}", id);
            return NotFound();
        }

        return book; // ActionResult<Book>로 암시적 변환
    }

    /// <summary>신규 도서를 등록합니다.</summary>
    [HttpPost]
    [ProducesResponseType<Book>(StatusCodes.Status201Created)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    public ActionResult<Book> Create(
        [FromBody] CreateBookRequest request,
        CancellationToken cancellationToken)
    {
        // 비동기 DB 작업 시 cancellationToken을 하위 계층으로 전달
        cancellationToken.ThrowIfCancellationRequested();

        var created = store.Add(request);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    /// <summary>도서를 삭제합니다.</summary>
    [HttpDelete("{id:int}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public IActionResult Delete(int id)
    {
        return store.Delete(id) ? NoContent() : NotFound();
    }
}
```

위 코드에서 주목할 포인트는 다음과 같습니다.

- **`[Route("api/v1/[controller]")]`**: `[controller]` 토큰은 클래스 이름에서 `Controller` 접미사를 뺀 값(`books`)으로 치환됩니다.
- **생성자 주입(Primary Constructor)**: C# 12+의 기본 생성자를 활용해 DI 필드 선언 보일러플레이트를 줄였습니다.
- **`[ProducesResponseType<T>]`**: .NET 8에서 추가된 제네릭 오버로드를 사용하면 `typeof(...)`를 반복하지 않고도 깔끔하게 응답 스키마를 OpenAPI에 기록할 수 있습니다.
- **`CreatedAtAction`**: HTTP `201 Created`와 함께 새로 생성된 리소스 URL이 담긴 `Location` 헤더를 자동 생성합니다.

> [!NOTE]
> `dotnet run` 후 `GET /api/v1/books/999`를 호출하면 `[ApiController]` 덕분에 다음과 같은 `ProblemDetails` JSON이 반환됩니다.
> ```json
> {
>   "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
>   "title": "Not Found",
>   "status": 404,
>   "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00"
> }
> ```

---

## 5.3 Minimal API vs Controller 비교 및 선택 기준

두 모델은 상호 배타적이지 않으며, 같은 ASP.NET Core 애플리케이션 안에 `app.MapControllers()`와 `app.MapGroup(...)`을 함께 등록해 공존시킬 수도 있습니다. 다만 팀 내 일관성을 위해 프로젝트 단위로 주력 모델을 정하는 것이 좋습니다.

| 비교 항목 | Minimal API | Controller (`ControllerBase`) |
| :--- | :--- | :--- |
| **보일러플레이트** | 매우 적음 | 중간 (클래스/특성 기반) |
| **라우팅 정의** | `MapGet`/`MapPost` + `MapGroup` | `[Route]`, `[HttpGet]` 등 특성 |
| **성능 / 시작 시간** | 더 빠름 (RDG로 AOT 지원) | 약간 무거움 (MVC 필터·모델 바인딩 파이프라인) |
| **Native AOT** | 공식 지원 | 제한적 / 미지원 |
| **횡단 관심사** | `IEndpointFilter` | Action/Authorization/Exception/Result Filter |
| **자동 모델 검증** | 기본 미제공 (필터로 직접 연동) | `[ApiController]`가 DataAnnotations 자동 검증 |
| **응답 타입 안전성** | `TypedResults` + `Results<T1, T2>` 우수 | `ActionResult<T>` + `[ProducesResponseType]` |
| **적합한 프로젝트** | 마이크로서비스, Vertical Slice, 신규 클라우드 네이티브 API | 대규모 엔터프라이즈, 기존 MVC 팀, 복잡한 필터/컨벤션 필요 시 |

> [!TIP]
> 신규 .NET 8/9 프로젝트라면 **Minimal API + `TypedResults` + `MapGroup`** 으로 시작하는 팀이 점점 늘고 있습니다. 반면 기존 .NET Framework/.NET 6 컨트롤러 코드베이스를 유지하거나 엄격한 MVC 필터·모델 바인딩 파이프라인을 이미 갖추고 있다면 컨트롤러를 유지하는 편이 생산성이 높습니다.

---

## 5.4 .NET 9 내장 OpenAPI (`Microsoft.AspNetCore.OpenApi`)

.NET 8까지는 새 Web API 템플릿에 서드파티 패키지인 **`Swashbuckle.AspNetCore`** 가 기본 포함되어 있었습니다. 하지만 .NET 9부터는 Microsoft가 Swashbuckle의 유지보수 이슈와 Native AOT 호환성 문제를 해결하기 위해 **`Microsoft.AspNetCore.OpenApi`** 를 공식 기본 OpenAPI 생성기로 채택했습니다.

따라서 .NET 9의 `dotnet new webapi` 템플릿에는 더 이상 Swashbuckle과 Swagger UI가 기본으로 들어 있지 않습니다. 대신 다음 두 줄만으로 OpenAPI 3.0 JSON 문서를 생성할 수 있습니다.

```bash
# .NET 9 프로젝트에 패키지 설치 (새 템플릿에는 이미 포함됨)
dotnet add package Microsoft.AspNetCore.OpenApi
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi(); // 기본 문서 이름: "v1"

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi(); // 기본 경로: /openapi/v1.json
}

app.MapControllers();
app.Run();
```

애플리케이션을 실행한 뒤 `GET /openapi/v1.json`에 접속하면 컨트롤러와 Minimal API의 메타데이터가 모두 반영된 OpenAPI JSON 문서를 확인할 수 있습니다.

### Document Transformer로 문서 커스터마이징

인증 스키마(Bearer JWT), API 설명, 연락처 정보 등을 OpenAPI 문서에 추가하고 싶다면 `AddDocumentTransformer`를 사용합니다.

```csharp
using Microsoft.OpenApi.Models;

builder.Services.AddOpenApi("v1", options =>
{
    options.AddDocumentTransformer((document, context, cancellationToken) =>
    {
        document.Info.Title = "BookStore API";
        document.Info.Version = "v1";
        document.Info.Description = "온라인 서점 백엔드 REST API 문서";

        document.Components ??= new OpenApiComponents();
        document.Components.SecuritySchemes.Add("Bearer", new OpenApiSecurityScheme
        {
            Type = SecuritySchemeType.Http,
            Scheme = "bearer",
            BearerFormat = "JWT",
            Description = "JWT 액세스 토큰을 입력하세요."
        });

        return Task.CompletedTask;
    });
});
```

마찬가지로 `AddOperationTransformer`와 `AddSchemaTransformer`를 이용하면 특정 엔드포인트 헤더나 JSON 스키마 예시 값을 세밀하게 조작할 수 있습니다.

---

## 5.5 Scalar와 Swagger UI 연동

.NET 9의 `MapOpenApi()`는 **순수 JSON 문서(`/openapi/v1.json`)만 제공**하고 웹 UI는 포함하지 않습니다. 개발자가 브라우저에서 API를 탐색하고 직접 호출해 보려면 경량 모던 UI인 **Scalar** 또는 익숙한 **Swagger UI**를 함께 붙이면 됩니다.

### Scalar 연동 (권장)

```bash
dotnet add package Scalar.AspNetCore
```

```csharp
using Scalar.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();
builder.Services.AddControllers();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference(options =>
    {
        options.WithTitle("BookStore API Reference")
               .WithTheme(ScalarTheme.Moon);
    });
}

app.MapControllers();
app.Run();
```

개발 서버 실행 후 `/scalar/v1` 경로로 이동하면 다크 테마, 코드 스니펫(cURL, C#, fetch 등) 자동 생성, 테스트 콘솔을 갖춘 인터랙티브 API 문서 화면이 열립니다.

### Swagger UI만 OpenAPI JSON에 연결하기

팀이 기존 Swagger UI 화면에 익숙하다면 `Swashbuckle.AspNetCore.SwaggerUI` 패키지만 설치해 .NET 9 내장 `/openapi/v1.json`을 가리키도록 구성할 수도 있습니다.

```bash
dotnet add package Swashbuckle.AspNetCore.SwaggerUI
```

```csharp
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/openapi/v1.json", "BookStore API v1");
    });
}
```

> [!WARNING]
> **운영(Production) 환경 노출 주의**: `/openapi/v1.json`, Scalar, Swagger UI는 내부 API 구조와 필드명을 외부에 그대로 드러냅니다. 반드시 `app.Environment.IsDevelopment()` 조건으로 감싸거나 별도 관리자 인증 뒤에 배치해야 합니다.

---

## 5.6 흔한 실수와 모범 사례

1. **`Controller` 대신 `ControllerBase` 상속**: Web API 프로젝트에서 뷰 기능을 상속하면 불필요한 메서드와 의존성이 노출됩니다.
2. **`[ProducesResponseType<T>]`와 실제 반환값 일치**: `ActionResult<Book>`을 선언하고도 에러 응답이나 201 응답을 빠뜨리면 프런트엔드 코드 생성기(NSwag, Orval 등)가 부정확한 타입을 만듭니다.
3. **OpenAPI 문서 이름과 경로 통일**: `AddOpenApi("v1")`로 문서를 등록했다면 `/openapi/v1.json` 경로가 일치하는지 확인하고, 다중 버전 API라면 버전별로 문서를 분리 등록하세요.
4. **XML 문서 주석 활용**: `.csproj`에 `<GenerateDocumentationFile>true</GenerateDocumentationFile>`를 설정하면 C# `/// <summary>` 주석이 API 문서 설명에 자동으로 반영됩니다.

---

## 요약

- `[ApiController]`가 적용된 `ControllerBase`는 특성 라우팅 강제, 자동 400 검증 응답, 바인딩 출처 추론, `ProblemDetails` 응답을 기본 제공합니다.
- `ActionResult<T>`와 `[ProducesResponseType<T>]` 조합은 런타임 유연성과 정확한 OpenAPI 스키마 생성을 보장합니다.
- Minimal API는 경량성·성능·Native AOT에 유리하고, Controller는 기존 MVC 컨벤션·풍부한 필터·자동 모델 검증에 유리합니다. 두 모델은 한 프로젝트에서 공존할 수도 있습니다.
- .NET 9부터는 `Microsoft.AspNetCore.OpenApi`(`AddOpenApi`, `MapOpenApi`)가 기본 OpenAPI 생성기이며, `DocumentTransformer`로 보안 스키마와 메타데이터를 확장할 수 있습니다.
- 웹 UI가 필요할 때는 `Scalar.AspNetCore`(`/scalar/v1`) 또는 `SwaggerUI`를 내장 OpenAPI JSON에 연결하되, 운영 환경 노출을 차단해야 합니다.

## 연습문제

1. 4장의 `BookEndpoints`와 동일한 기능을 제공하는 `AuthorsController`를 `ControllerBase`와 `[ApiController]`로 구현하세요. `GET`, `GET {id}`, `POST`, `DELETE` 액션에 모두 `[ProducesResponseType<T>]`를 명시합니다.
2. 현재 팀이 신규 주문 마이크로서비스(엔드포인트 8개, 컨테이너 경량화 및 빠른 콜드 스타트 중요)를 개발한다면 Minimal API와 Controller 중 무엇을 선택할지, 3가지 근거를 들어 정리해 보세요.
3. .NET 9 프로젝트에서 `AddOpenApi`의 `AddDocumentTransformer`를 사용해 API 제목, 버전, 그리고 `X-Api-Key` 헤더 보안 스키마를 문서에 추가하세요.
4. `app.MapOpenApi()`와 `app.MapScalarApiReference()`를 구성한 뒤, `/openapi/v1.json` 응답에서 `BooksController`의 `Create` 액션 응답 코드(`201`, `400`)가 올바르게 생성되었는지 확인해 보세요.

---

[◀ 이전: 4장. Minimal API 기초와 그룹화](ch04-MinimalAPI기초와그룹화.md) | [📖 목차](00-목차.md) | [다음: 6장. 모델 바인딩, 검증, ProblemDetails ▶](ch06-모델바인딩_검증_ProblemDetails.md)
