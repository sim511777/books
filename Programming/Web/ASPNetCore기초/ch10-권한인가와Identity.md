# 10장. 권한 인가와 Identity

[◀ 이전: 9장. 인증과 JWT 보안](ch09-인증과JWT보안.md) | [📖 목차](00-목차.md) | [다음: 11장. 캐싱과 Redis 연동 ▶](ch11-캐싱과Redis연동.md)

---

인증(Authentication)이 "당신은 누구인가?"를 확인했다면, **인가(Authorization)**는 "이 작업을 수행할 자격이 있는가?"를 판단합니다. 단순한 `[Authorize(Roles = "Admin")]`만으로 시작할 수 있지만, 실무 규칙은 훨씬 복잡합니다. 예를 들어 *"작성자 본인이거나, 같은 부서의 매니저이면서, 문서 상태가 `Approved`가 아닐 때만 수정할 수 있다"* 같은 조건은 역할 문자열만으로 표현할 수 없습니다.

이 장에서는 ASP.NET Core의 **정책 기반 인가(Policy-based Authorization)**, **리소스 기반 인가(`IAuthorizationHandler`)**, 그리고 .NET 8/9에서 제공하는 **ASP.NET Core Identity API 엔드포인트(`MapIdentityApi`)**를 다룹니다.

---

## 10.1 역할(Role) 기반에서 정책(Policy) 기반 인가로

역할 기반 인가는 역할 이름이 컨트롤러나 엔드포인트 코드 곳곳에 흩어집니다. 정책 기반 인가는 **권한 규칙에 의미 있는 이름을 붙여 중앙에서 관리**하게 해줍니다.

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("RequireAdmin", policy =>
        policy.RequireRole("Admin"))
    .AddPolicy("RequireVerifiedEmail", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("email_verified", "true"))
    .AddPolicy("OrderManager", policy =>
        policy.RequireRole("Admin", "Operations")
              .RequireAssertion(ctx =>
                  ctx.User.HasClaim(c => c.Type == "department" && c.Value is "commerce" or "logistics")));
```

### 컨트롤러 및 Minimal API 적용

```csharp
// Minimal API
app.MapPost("/api/orders/{id:int}/refund", async (int id, OrderService service, CancellationToken ct) =>
{
    await service.RefundAsync(id, ct);
    return Results.NoContent();
})
.RequireAuthorization("OrderManager");

// Controller
[Authorize(Policy = "RequireVerifiedEmail")]
[HttpPost("api/orders")]
public async Task<IActionResult> CreateOrder(CreateOrderRequest request, CancellationToken ct)
{
    // ...
    return Ok();
}
```

> [!TIP]
> .NET 8부터는 `AddAuthorization()` 대신 **`AddAuthorizationBuilder()`** 플루언트 API를 사용하면 정책 정의와 기본 정책(`SetDefaultPolicy`), 폴백 정책(`SetFallbackPolicy`)을 훨씬 읽기 쉽게 작성할 수 있습니다.

### FallbackPolicy로 기본 거부(Deny by Default) 적용하기

새 엔드포인트를 추가하면서 실수로 `.RequireAuthorization()`을 빠뜨리는 사고를 막으려면 폴백 정책을 설정하고, 공개 엔드포인트에만 `.AllowAnonymous()`를 명시합니다.

```csharp
builder.Services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build());

app.MapGet("/health", () => Results.Ok("ok")).AllowAnonymous();
```

---

## 10.2 커스텀 요구사항과 `IAuthorizationHandler`

클레임 비교만으로 표현하기 어려운 동적 조건은 **`IAuthorizationRequirement`**와 **`AuthorizationHandler<TRequirement>`**로 분리합니다.

```csharp
using Microsoft.AspNetCore.Authorization;

public sealed record MinimumAgeRequirement(int MinimumAge) : IAuthorizationRequirement;

public sealed class MinimumAgeHandler(TimeProvider timeProvider)
    : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var birthClaim = context.User.FindFirst("birthdate")?.Value;
        if (!DateOnly.TryParse(birthClaim, out var birthDate))
        {
            return Task.CompletedTask;
        }

        var today = DateOnly.FromDateTime(timeProvider.GetUtcNow().UtcDateTime);
        var age = today.Year - birthDate.Year;
        if (birthDate > today.AddYears(-age))
        {
            age--;
        }

        if (age >= requirement.MinimumAge)
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}
```

등록 방법:

```csharp
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();

builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdultOnly", policy => policy.AddRequirements(new MinimumAgeRequirement(19)));
```

> [!NOTE]
> `HandleRequirementAsync`에서 조건을 만족하지 못해도 `context.Fail()`을 함부로 호출하지 마세요. 하나의 요구사항에 여러 핸들러가 등록되어 있을 때(예: "본인이거나 OR 관리자"), 한 핸들러가 `Fail()`을 호출하면 다른 핸들러가 `Succeed()`를 호출해도 최종 인가가 거부됩니다. 일반적으로는 아무것도 호출하지 않고 `Task.CompletedTask`를 반환하면 됩니다.

---

## 10.3 리소스 기반 인가(Resource-based Authorization)

**"이 문서를 수정할 수 있는가?"**는 요청 URL만 보고는 판단할 수 없습니다. DB에서 문서를 먼저 읽어와 `OwnerId`, `Department`, `Status` 같은 리소스 속성과 현재 사용자를 비교해야 합니다. 이때는 `IAuthorizationService.AuthorizeAsync(User, resource, requirements)`를 직접 호출합니다.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Authorization.Infrastructure;

public static class DocumentOperations
{
    public static readonly OperationAuthorizationRequirement Read = new() { Name = nameof(Read) };
    public static readonly OperationAuthorizationRequirement Update = new() { Name = nameof(Update) };
    public static readonly OperationAuthorizationRequirement Delete = new() { Name = nameof(Delete) };
}

public sealed class Document
{
    public Guid Id { get; init; }
    public required string Title { get; set; }
    public required string OwnerId { get; init; }
    public bool IsLocked { get; set; }
}

public sealed class DocumentAuthorizationHandler
    : AuthorizationHandler<OperationAuthorizationRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OperationAuthorizationRequirement requirement,
        Document resource)
    {
        var userId = context.User.FindFirst("sub")?.Value;
        var isAdmin = context.User.IsInRole("Admin");

        if (isAdmin)
        {
            context.Succeed(requirement);
            return Task.CompletedTask;
        }

        if (requirement.Name == DocumentOperations.Read.Name)
        {
            if (resource.OwnerId == userId)
                context.Succeed(requirement);
        }
        else if (requirement.Name == DocumentOperations.Update.Name)
        {
            if (resource.OwnerId == userId && !resource.IsLocked)
                context.Succeed(requirement);
        }
        else if (requirement.Name == DocumentOperations.Delete.Name)
        {
            if (resource.OwnerId == userId && !resource.IsLocked)
                context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}
```

### 엔드포인트에서 리소스 인가 호출하기

```csharp
builder.Services.AddSingleton<IAuthorizationHandler, DocumentAuthorizationHandler>();

app.MapPut("/api/documents/{id:guid}", async (
    Guid id,
    UpdateDocumentRequest request,
    AppDbContext db,
    IAuthorizationService authService,
    ClaimsPrincipal user,
    CancellationToken ct) =>
{
    var document = await db.Documents.FindAsync([id], ct);
    if (document is null)
        return Results.NotFound();

    var authResult = await authService.AuthorizeAsync(user, document, DocumentOperations.Update);
    if (!authResult.Succeeded)
        return user.Identity?.IsAuthenticated == true
            ? Results.Forbid()
            : Results.Challenge();

    document.Title = request.Title;
    await db.SaveChangesAsync(ct);

    return Results.Ok(document);
});
```

이 패턴을 쓰면 인가 로직이 컨트롤러와 서비스 곳곳에 `if (doc.OwnerId != currentUserId)`로 복제되지 않고, **단일 핸들러 클래스에서 단위 테스트와 유지보수가 가능**해집니다.

---

## 10.4 ASP.NET Core Identity API 엔드포인트

직접 회원가입, 로그인, 비밀번호 찾기, 이메일 확인, 2FA(이중 인증) API를 모두 구현하는 것은 많은 시간과 보안 검증을 요구합니다. .NET 8/9의 ASP.NET Core Identity는 **`AddIdentityApiEndpoints<TUser>()`**와 **`MapIdentityApi<TUser>()`**를 통해 완성도 높은 REST API 엔드포인트를 즉시 제공합니다.

### 필수 패키지

```bash
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
```

### `ApplicationUser`와 `DbContext` 구성

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

public sealed class ApplicationUser : IdentityUser
{
    public string? DisplayName { get; set; }
    public string TenantId { get; set; } = "default";
}

public sealed class IdentityAppDbContext(DbContextOptions<IdentityAppDbContext> options)
    : IdentityDbContext<ApplicationUser>(options)
{
}
```

### `Program.cs` 등록

```csharp
builder.Services.AddAuthentication()
    .AddBearerToken(IdentityConstants.BearerScheme); // 또는 Cookie 인증

builder.Services.AddAuthorizationBuilder();

builder.Services
    .AddIdentityCore<ApplicationUser>(options =>
    {
        options.Password.RequiredLength = 10;
        options.Password.RequireDigit = true;
        options.Password.RequireNonAlphanumeric = true;
        options.Lockout.MaxFailedAccessAttempts = 5;
        options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
        options.User.RequireUniqueEmail = true;
    })
    .AddRoles<IdentityRole>()
    .AddEntityFrameworkStores<IdentityAppDbContext>()
    .AddApiEndpoints();

var app = builder.Build();

app.MapGroup("/api/identity")
   .MapIdentityApi<ApplicationUser>();
```

`MapIdentityApi<ApplicationUser>()`를 호출하면 다음과 같은 엔드포인트가 자동으로 생성됩니다.

| 메서드 | 경로 | 역할 |
|--------|------|------|
| `POST` | `/api/identity/register` | 회원가입 |
| `POST` | `/api/identity/login` | 로그인 (Bearer 토큰 또는 쿠키 발급) |
| `POST` | `/api/identity/refresh` | 토큰 갱신 |
| `GET` | `/api/identity/confirmEmail` | 이메일 확인 |
| `POST` | `/api/identity/forgotPassword` | 비밀번호 재설정 코드 요청 |
| `POST` | `/api/identity/resetPassword` | 비밀번호 재설정 |
| `POST` | `/api/identity/manage/2fa` | 2FA 활성화/비활성화 |
| `GET` / `POST` | `/api/identity/manage/info` | 사용자 정보 조회/수정 |

> [!WARNING]
> `AddBearerToken(IdentityConstants.BearerScheme)`이 발급하는 기본 토큰은 **JWT가 아니라 ASP.NET Core Data Protection으로 암호화된 불투명(Opaque) 토큰**입니다. 따라서 외부 마이크로서비스가 JWKS로 검증하는 표준 JWT가 필요하다면 9장의 `AddJwtBearer` + 직접 작성한 Auth 엔드포인트를 사용하고, 단일 백엔드/빠른 MVP 구축이라면 `MapIdentityApi`를 선택하는 것이 합리적입니다.

---

## 10.5 실무 인가 설계 베스트 프랙티스

1. **인증 실패(401)와 인가 실패(403)를 명확히 구분**합니다. 로그인하지 않은 요청은 `401 Unauthorized`, 로그인했지만 권한이 없는 요청은 `403 Forbidden`입니다.
2. **프론트엔드 숨김 처리는 보안이 아닙니다.** UI에서 버튼을 숨겼더라도 백엔드 엔드포인트는 항상 정책 또는 리소스 핸들러로 재검증해야 합니다.
3. **권한 IDOR(Insecure Direct Object Reference) 방지**: `/api/orders/123`처럼 숫자/GUID ID를 받는 모든 엔드포인트에서 리소스 소유권 검사를 누락하지 마세요.
4. **이메일 발송 연동**: `MapIdentityApi`를 운영에 올릴 때는 `IEmailSender<ApplicationUser>` 구현체를 DI에 등록해 실제 이메일 확인 및 비밀번호 재설정 메일이 발송되도록 구성합니다.

---

## 요약

- `AddAuthorizationBuilder()`로 정책 기반 인가를 중앙 집중화하고, `SetFallbackPolicy`로 기본 거부(Deny by Default) 보안 모델을 적용합니다.
- 동적인 비즈니스 규칙은 `IAuthorizationRequirement`와 `AuthorizationHandler<T>`로 캡슐화합니다.
- 엔티티 소유권/상태에 따른 접근 제어는 `IAuthorizationService.AuthorizeAsync(user, resource, operation)` 기반의 리소스 인가로 구현합니다.
- ASP.NET Core Identity의 `MapIdentityApi<TUser>()`는 회원가입, 로그인, 2FA, 비밀번호 재설정 엔드포인트를 빠르게 제공하지만, 기본 토큰은 표준 JWT가 아닌 Data Protection 기반 불투명 토큰임을 유의합니다.

---

## 연습문제

1. `Order` 엔티티에 대해 *"주문자 본인이면서 주문 상태가 `Pending`일 때만 취소 가능하고, 관리자는 배송 전(`Shipped` 이전)이면 언제든 취소 가능"* 규칙을 구현하는 `OrderAuthorizationHandler`를 작성하세요.
2. `SetFallbackPolicy`를 적용해 모든 API가 기본적으로 인증을 요구하도록 만들고, `/health`와 `/api/public/products`만 익명 접근을 허용하세요.
3. `MapIdentityApi<ApplicationUser>()`를 등록한 테스트 프로젝트에서 `/api/identity/register`와 `/api/identity/login`을 호출해 발급된 Bearer 토큰으로 보호된 `/api/me` 엔드포인트에 접근해 보세요.
4. `DocumentAuthorizationHandler`에서 `context.Fail()`을 잘못 호출했을 때 두 개의 핸들러가 함께 등록된 환경에서 어떤 문제가 발생하는지 단위 테스트로 재현해 보세요.

---

[◀ 이전: 9장. 인증과 JWT 보안](ch09-인증과JWT보안.md) | [📖 목차](00-목차.md) | [다음: 11장. 캐싱과 Redis 연동 ▶](ch11-캐싱과Redis연동.md)
