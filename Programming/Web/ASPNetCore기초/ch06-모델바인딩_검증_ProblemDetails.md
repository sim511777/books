# 6장. 모델 바인딩, 검증, ProblemDetails

[◀ 이전: 5장. 컨트롤러와 OpenAPI](ch05-컨트롤러와OpenAPI.md) | [📖 목차](00-목차.md) | [다음: 7장. EF Core 기초와 DbContext ▶](ch07-EFCore기초와DbContext.md)

---

## 6.1 C# `record` 기반 DTO 설계

웹 API에서 데이터베이스 엔티티(Entity)를 요청 본문이나 응답 JSON으로 직접 노출하면 심각한 문제가 발생합니다.

1. **과잉 할당(Over-posting / Mass Assignment)**: 공격자가 JSON에 `"isAdmin": true`나 `"price": 0` 같은 내부 필드를 넣어 보내면 모델 바인더가 엔티티 속성을 그대로 덮어씁니다.
2. **내부 스키마 결합**: DB 컬럼명이나 관계 구조가 바뀔 때마다 외부 API 계약이 깨집니다.
3. **순환 참조 및 민감 정보 유출**: 비밀번호 해시, 감사 로그, 양방향 탐색 프로퍼티가 의도치 않게 직렬화됩니다.

따라서 요청과 응답의 경계에는 반드시 **DTO(Data Transfer Object)** 를 두어야 하며, 현대 C#에서는 불변성과 값 동등성을 기본 제공하는 **`record`** 타입이 최적입니다.

### 요청/응답 DTO 분리와 위치 레코드

```csharp
// Contracts/BookContracts.cs
namespace BookStoreApi.Contracts;

// 생성 요청 DTO (클라이언트가 보낼 수 있는 필드만 허용)
public sealed record CreateBookRequest(
    string Title,
    string Author,
    string Isbn,
    decimal Price,
    DateOnly PublishedOn);

// 수정 요청 DTO
public sealed record UpdateBookRequest(
    string Title,
    string Author,
    decimal Price);

// 응답 DTO (내부 엔티티의 필요한 필드만 투영)
public sealed record BookResponse(
    int Id,
    string Title,
    string Author,
    string Isbn,
    decimal Price,
    DateOnly PublishedOn,
    DateTimeOffset CreatedAt);
```

### `System.Text.Json` 전역 직렬화 옵션

ASP.NET Core는 기본적으로 `System.Text.Json`을 사용하며 카멜 케이스(`camelCase`) 정책을 적용합니다. 열거형(enum)을 숫자 대신 문자열로 주고받거나 `null` 필드를 응답에서 생략하려면 `Program.cs`에서 전역 JSON 옵션을 설정합니다.

```csharp
using System.Text.Json.Serialization;

builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
    options.SerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
});

// Controller를 함께 사용하는 경우 MVC JSON 옵션도 별도 지정
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
        options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
    });
```

> [!TIP]
> Minimal API는 `ConfigureHttpJsonOptions`, Controller는 `AddControllers().AddJsonOptions`를 참조합니다. 두 방식을 혼합해서 쓸 때는 양쪽 모두 동일한 직렬화 옵션을 적용해야 응답 형식이 어긋나지 않습니다.

---

## 6.2 DataAnnotations 검증

가장 간단한 입력 검증 방법은 `System.ComponentModel.DataAnnotations` 네임스페이스의 어트리뷰트를 DTO 속성에 붙이는 것입니다.

```csharp
using System.ComponentModel.DataAnnotations;

public sealed record CreateBookRequest(
    [property: Required(ErrorMessage = "제목은 필수입니다.")]
    [property: StringLength(200, MinimumLength = 1, ErrorMessage = "제목은 1~200자여야 합니다.")]
    string Title,

    [property: Required(ErrorMessage = "저자명은 필수입니다.")]
    [property: StringLength(100)]
    string Author,

    [property: Required]
    [property: RegularExpression(@"^\d{13}$", ErrorMessage = "ISBN은 13자리 숫자여야 합니다.")]
    string Isbn,

    [property: Range(typeof(decimal), "100", "1000000", ErrorMessage = "가격은 100원~1,000,000원 사이여야 합니다.")]
    decimal Price,

    DateOnly PublishedOn
) : IValidatableObject
{
    // 여러 필드를 교차 검증할 때는 IValidatableObject 구현
    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
    {
        var today = DateOnly.FromDateTime(DateTime.UtcNow);
        if (PublishedOn > today.AddYears(1))
        {
            yield return new ValidationResult(
                "출간일은 현재 시점으로부터 1년 이내만 등록할 수 있습니다.",
                [nameof(PublishedOn)]);
        }
    }
}
```

위치 레코드(positional record)에서는 어트리뷰트가 생성자 매개변수에 붙으므로, 모델 바인딩과 검증기가 인식할 수 있도록 반드시 **`[property: ...]`** 대상을 명시해야 합니다.

### Controller vs Minimal API에서의 동작 차이

- **Controller (`[ApiController]`)**: 요청 바인딩 직후 `DataAnnotations`와 `IValidatableObject`를 자동 검증하고, 실패 시 `400 Bad Request` (`ValidationProblemDetails`)를 반환합니다.
- **Minimal API**: .NET 8/9의 Minimal API는 기본적으로 DataAnnotations를 자동 검증하지 않습니다. 따라서 `MiniValidation` 같은 라이브러리를 쓰거나, 아래에서 살펴볼 **FluentValidation + `IEndpointFilter`** 조합을 직접 연결하는 것이 실무 표준입니다.

---

## 6.3 FluentValidation 실전 통합

비즈니스 검증 규칙이 복잡해지거나(조건부 검증, 중첩 컬렉션, DB 중복 체크 등) DTO 클래스가 어트리뷰트로 지저분해지는 것을 피하고 싶다면 **FluentValidation**이 훨씬 깔끔합니다. DTO와 검증 로직을 분리하므로 단일 책임 원칙(SRP)도 잘 지켜집니다.

```bash
dotnet add package FluentValidation.DependencyInjectionExtensions
```

### Validator 클래스 작성

```csharp
// Validators/CreateBookRequestValidator.cs
using BookStoreApi.Contracts;
using FluentValidation;

namespace BookStoreApi.Validators;

public sealed class CreateBookRequestValidator : AbstractValidator<CreateBookRequest>
{
    public CreateBookRequestValidator()
    {
        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("도서 제목은 필수입니다.")
            .MaximumLength(200).WithMessage("도서 제목은 200자를 넘길 수 없습니다.");

        RuleFor(x => x.Author)
            .NotEmpty().WithMessage("저자명은 필수입니다.")
            .MaximumLength(100);

        RuleFor(x => x.Isbn)
            .NotEmpty()
            .Matches(@"^\d{13}$").WithMessage("ISBN은 하이픈 없는 13자리 숫자여야 합니다.");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("가격은 0원보다 커야 합니다.")
            .LessThanOrEqualTo(1_000_000).WithMessage("가격은 1,000,000원 이하여야 합니다.");

        RuleFor(x => x.PublishedOn)
            .LessThanOrEqualTo(DateOnly.FromDateTime(DateTime.UtcNow).AddYears(1))
            .WithMessage("출간일은 1년 이내여야 합니다.");
    }
}
```

### DI 등록 및 Minimal API 범용 검증 필터

`Program.cs`에서 어셈블리 내 모든 Validator를 한 번에 등록합니다.

```csharp
using FluentValidation;

builder.Services.AddValidatorsFromAssemblyContaining<CreateBookRequestValidator>();
```

이제 제네릭 `IEndpointFilter`를 만들어 Minimal API 엔드포인트에 재사용 가능하게 연결해 봅시다.

```csharp
// Filters/ValidationFilter.cs
using FluentValidation;

namespace BookStoreApi.Filters;

public sealed class ValidationFilter<TRequest> : IEndpointFilter
    where TRequest : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var validator = context.HttpContext.RequestServices
            .GetService<IValidator<TRequest>>();

        if (validator is null)
        {
            return await next(context);
        }

        var request = context.Arguments.OfType<TRequest>().FirstOrDefault();
        if (request is null)
        {
            return TypedResults.BadRequest("요청 본문이 비어 있습니다.");
        }

        var validationResult = await validator.ValidateAsync(
            request, context.HttpContext.RequestAborted);

        if (!validationResult.IsValid)
        {
            return TypedResults.ValidationProblem(validationResult.ToDictionary());
        }

        return await next(context);
    }
}
```

엔드포인트 등록 시 체이닝 한 줄로 깔끔하게 검증이 적용됩니다.

```csharp
group.MapPost("/", CreateBook)
    .AddEndpointFilter<ValidationFilter<CreateBookRequest>>();
```

> [!WARNING]
> DbContext를 주입받아 ISBN 중복 여부 같은 **비동기 DB 검증**을 `MustAsync`로 작성할 때는 `IValidator<T>`가 기본적으로 `Scoped` 수명으로 등록되는지 확인하세요. 또한 동시 요청 환경에서의 최종 무결성은 항상 데이터베이스 `UNIQUE` 인덱스로 보장해야 합니다.

---

## 6.4 RFC 9457 `ProblemDetails` 표준 오류 응답

API마다 에러 응답 JSON 모양이 제각각(`{ "msg": "..." }`, `{ "errorCode": 100, "err": "..." }`)이면 클라이언트 개발이 크게 어려워집니다. **RFC 9457**(기존 RFC 7807을 대체)의 **`ProblemDetails`** 는 HTTP API 오류 응답의 국제 표준 포맷입니다.

| 필드 | 설명 | 예시 |
| :--- | :--- | :--- |
| `type` | 오류 유형을 식별하는 URI | `"https://bookstore.example.com/errors/not-found"` |
| `title` | 사람이 읽을 수 있는 짧은 요약 | `"리소스를 찾을 수 없습니다."` |
| `status` | HTTP 상태 코드 | `404` |
| `detail` | 현재 요청 발생 건에 대한 구체 설명 | `"ID 999인 도서가 존재하지 않습니다."` |
| `instance` | 오류가 발생한 요청 URI | `"/api/v1/books/999"` |
| `extensions` | 확장 필드(`traceId`, `errors` 등) | `"traceId": "00-..."` |

### `AddProblemDetails()` 설정

.NET 8/9에서는 다음 설정만으로 애플리케이션 전역에 RFC 9457 `ProblemDetails` 응답과 추적 ID(`traceId`)를 일괄 적용할 수 있습니다.

```csharp
using System.Diagnostics;

builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = context =>
    {
        context.ProblemDetails.Instance =
            $"{context.HttpContext.Request.Method} {context.HttpContext.Request.Path}";

        var traceId = Activity.Current?.Id ?? context.HttpContext.TraceIdentifier;
        context.ProblemDetails.Extensions["traceId"] = traceId;
    };
});
```

미들웨어 파이프라인에는 `UseStatusCodePages()`를 추가해 본문이 비어 있는 404/401/403 응답까지 자동으로 `ProblemDetails` JSON으로 변환되도록 만듭니다.

```csharp
var app = builder.Build();

app.UseExceptionHandler(); // 아래 6.5절의 IExceptionHandler 실행
app.UseStatusCodePages();  // 본문 없는 4xx/5xx도 ProblemDetails로 변환
```

---

## 6.5 `IExceptionHandler` (.NET 8+)로 전역 예외 처리 파이프라인 구축

과거에는 전역 예외 처리를 위해 커스텀 미들웨어를 작성하고 `try-catch`로 `HttpContext.Response`를 직접 다뤄야 했습니다. .NET 8부터는 **`IExceptionHandler`** 인터페이스를 구현하고 DI에 등록하기만 하면, `UseExceptionHandler()` 미들웨어가 등록된 핸들러들을 **등록 순서대로 체이닝 실행**합니다.

```mermaid
flowchart TD
    Ex["핸들러에서 예외 발생"] --> M["UseExceptionHandler()"]
    M --> H1["DomainExceptionHandler.TryHandleAsync()"]
    H1 -->|"true (처리 완료)"| Done["ProblemDetails JSON 반환"]
    H1 -->|"false (다음 핸들러로 위임)"| H2["GlobalExceptionHandler.TryHandleAsync()"]
    H2 -->|"true"| Done
```

### 도메인 예외 정의

```csharp
// Exceptions/DomainExceptions.cs
namespace BookStoreApi.Exceptions;

public sealed class BookNotFoundException(int bookId)
    : Exception($"ID가 {bookId}인 도서를 찾을 수 없습니다.")
{
    public int BookId { get; } = bookId;
}

public sealed class DuplicateIsbnException(string isbn)
    : Exception($"이미 등록된 ISBN입니다: {isbn}")
{
    public string Isbn { get; } = isbn;
}
```

### 커스텀 `IExceptionHandler` 체인 구현

먼저 알려진 도메인 예외를 정확한 HTTP 상태 코드(`404`, `409`)로 변환하는 핸들러를 작성합니다.

```csharp
// Exceptions/DomainExceptionHandler.cs
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace BookStoreApi.Exceptions;

public sealed class DomainExceptionHandler(
    IProblemDetailsService problemDetailsService,
    ILogger<DomainExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        var (statusCode, title, errorType) = exception switch
        {
            BookNotFoundException => (
                StatusCodes.Status404NotFound,
                "도서를 찾을 수 없습니다.",
                "https://bookstore.example.com/errors/book-not-found"),

            DuplicateIsbnException => (
                StatusCodes.Status409Conflict,
                "중복된 리소스입니다.",
                "https://bookstore.example.com/errors/duplicate-isbn"),

            _ => (0, string.Empty, string.Empty)
        };

        if (statusCode == 0)
        {
            return false; // 다음 IExceptionHandler로 위임
        }

        logger.LogWarning(exception, "도메인 예외 처리: {StatusCode} {Message}", statusCode, exception.Message);
        httpContext.Response.StatusCode = statusCode;

        return await problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Type = errorType,
                Title = title,
                Status = statusCode,
                Detail = exception.Message
            }
        });
    }
}
```

그다음, 처리되지 않은 모든 예기치 않은 예외를 잡아 `500 Internal Server Error`로 응답하는 최후의 안전망 핸들러를 작성합니다.

```csharp
// Exceptions/GlobalExceptionHandler.cs
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace BookStoreApi.Exceptions;

public sealed class GlobalExceptionHandler(
    IProblemDetailsService problemDetailsService,
    IHostEnvironment environment,
    ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        logger.LogError(exception, "처리되지 않은 예외 발생: {Path}", httpContext.Request.Path);

        httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;

        var detail = environment.IsDevelopment()
            ? exception.Message
            : "일시적인 서버 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.";

        return await problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Type = "https://tools.ietf.org/html/rfc9110#section-15.6.1",
                Title = "서버 내부 오류",
                Status = StatusCodes.Status500InternalServerError,
                Detail = detail
            }
        });
    }
}
```

### `Program.cs` 등록 순서

**등록 순서가 곧 실행 순서**이므로, 구체적인 예외 핸들러를 먼저 등록하고 전역 핸들러를 마지막에 등록합니다.

```csharp
builder.Services.AddExceptionHandler<DomainExceptionHandler>();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
```

`DuplicateIsbnException`이 발생했을 때 클라이언트는 다음과 같은 표준 `application/problem+json` 응답을 받습니다.

```text
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://bookstore.example.com/errors/duplicate-isbn",
  "title": "중복된 리소스입니다.",
  "status": 409,
  "detail": "이미 등록된 ISBN입니다: 9788966260959",
  "instance": "POST /api/v1/books",
  "traceId": "00-7d98e4c1b8a2f3e190c4e8a5c3b1d2f4-1a2b3c4d5e6f7a8b-00"
}
```

> [!CAUTION]
> 운영 환경(`Production`)에서는 절대 예외의 `StackTrace`, SQL 문, 연결 문자열 같은 내부 정보를 `detail` 필드에 담아 클라이언트로 반환하지 마세요. 모든 상세 오류는 서버 로그(예: Serilog/OpenTelemetry)에 `traceId`와 함께 기록하고, 클라이언트에는 안전한 일반 메시지와 `traceId`만 전달해야 합니다.

---

## 6.6 흔한 실수와 모범 사례

1. **엔티티와 DTO의 철저한 분리**: `record` 기반 요청/응답 DTO를 분리하면 과잉 할당 취약점과 API 스키마 결합을 동시에 막을 수 있습니다.
2. **예외로 정상 제어 흐름 대신하지 않기**: 검증 실패나 단순 존재 여부 확인은 가능하면 `TypedResults.NotFound()`/`ValidationProblem()`으로 반환하고, 도메인 계층 깊은 곳에서 발생한 예외만 `IExceptionHandler`가 받아 처리합니다.
3. **항상 `traceId` 포함**: 고객 문의나 장애 분석 시 클라이언트가 받은 `traceId` 하나로 서버 로그 전체를 즉시 조회할 수 있습니다.
4. **FluentValidation 필터 재사용**: Minimal API에서는 `ValidationFilter<TRequest>` 제네릭 필터로 검증 코드를 한 곳에 모아 중복을 제거하세요.

---

## 요약

- API 경계에서는 DB 엔티티 대신 C# `record` 기반의 요청/응답 DTO를 분리해 보안성과 유지보수성을 높입니다.
- 위치 레코드에 DataAnnotations를 쓸 때는 `[property: ...]` 대상을 명시해야 합니다.
- 복잡한 검증 규칙과 깔끔한 관심사 분리를 위해서는 **FluentValidation**을 사용하고, Minimal API에는 `IEndpointFilter` 제네릭 검증 필터로 통합합니다.
- **RFC 9457 `ProblemDetails`**(`AddProblemDetails`, `UseStatusCodePages`)는 일관된 표준 오류 JSON 포맷을 제공합니다.
- **.NET 8+ `IExceptionHandler`** 체인을 이용하면 도메인 예외와 예기치 않은 500 오류를 깔끔하고 안전하게 처리할 수 있습니다.

## 연습문제

1. `UpdateBookRequest` 레코드에 대한 `UpdateBookRequestValidator`를 FluentValidation으로 작성하고, `PUT /api/v1/books/{id:int}` 엔드포인트에 `ValidationFilter<UpdateBookRequest>`를 연결하세요.
2. `InvalidPriceException` 같은 도메인 예외를 추가하고 `DomainExceptionHandler`가 이를 `422 Unprocessable Entity` `ProblemDetails` 응답으로 변환하도록 확장하세요.
3. `AddProblemDetails`의 `CustomizeProblemDetails`에 현재 환경 이름이나 서비스 이름(`"service": "bookstore-api"`)을 확장 필드로 추가한 뒤, 오류 응답 JSON에 포함되는지 확인하세요.
4. 운영 환경(`ASPNETCORE_ENVIRONMENT=Production`)으로 앱을 실행한 상태에서 의도적으로 `InvalidOperationException("secret db password")`을 발생시켜, 응답 본문에 민감한 예외 메시지가 노출되지 않는지 검증하세요.

---

[◀ 이전: 5장. 컨트롤러와 OpenAPI](ch05-컨트롤러와OpenAPI.md) | [📖 목차](00-목차.md) | [다음: 7장. EF Core 기초와 DbContext ▶](ch07-EFCore기초와DbContext.md)
