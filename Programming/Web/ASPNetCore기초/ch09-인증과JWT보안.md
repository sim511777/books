# 9장. 인증과 JWT 보안

[◀ 이전: 8장. EF Core 쿼리 최적화와 마이그레이션](ch08-EFCore쿼리최적화와마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 10장. 권한 인가와 Identity ▶](ch10-권한인가와Identity.md)

---

웹 API를 외부에 공개하는 순간 가장 먼저 마주치는 질문은 **"이 요청을 보낸 사용자가 누구인가?"(인증, Authentication)**입니다. 현대 ASP.NET Core 백엔드는 브라우저 SPA, 모바일 앱, 타사 서버 간(M2M) 통신 등 다양한 클라이언트를 상대하기 때문에, 인증 방식의 장단점과 보안 함정을 정확히 이해해야 합니다.

이 장에서는 쿠키 인증과 JWT 인증의 차이를 비교하고, 안전한 비밀번호 해싱(`PasswordHasher<T>`), `AddJwtBearer` 구성, 클레임 설계, 그리고 실무에서 필수인 **Access Token + Refresh Token 회전(Rotation)** 구조를 구현합니다.

---

## 9.1 쿠키 인증 vs JWT 인증

| 항목 | 쿠키 인증 (Session / Cookie) | JWT Bearer 인증 (Stateless) |
|------|------------------------------|-----------------------------|
| 저장 위치 | 브라우저 `HttpOnly`, `Secure`, `SameSite` 쿠키 | 모바일 보안 저장소 또는 메모리 / `HttpOnly` 쿠키 |
| 서버 상태 | 세션 저장소(Redis 등) 또는 암호화 쿠키 | 자체 서명 검증(Stateless) — 단, Refresh Token은 저장소 필요 |
| 즉각적인 로그아웃/강제 만료 | 세션 삭제로 즉시 가능 | Access Token 만료 전까지 단독 폐기 어려움(짧은 만료 시간으로 보완) |
| CSRF 위험 | 있음 (`SameSite` + Antiforgery 토큰 필수) | `Authorization: Bearer` 헤더 사용 시 CSRF에 안전 |
| 적합한 클라이언트 | 동일 도메인 웹 앱, BFF(Backend for Frontend) | 모바일 앱, 외부 API, 마이크로서비스 |

> [!TIP]
> 브라우저 기반 SPA(React, Vue 등)에서 보안이 중요하다면 **JWT를 `localStorage`에 저장하지 마세요.** XSS 공격 한 번으로 토큰이 탈취됩니다. SPA 환경에서는 `HttpOnly; Secure; SameSite=Strict` 쿠키(또는 BFF 패턴)를 우선 검토하고, 모바일·외부 연동 API에는 짧은 만료 시간(5~15분)의 JWT Bearer + Refresh Token Rotation을 적용하는 것이 정석입니다.

---

## 9.2 `PasswordHasher<T>`로 안전한 비밀번호 저장

비밀번호를 `SHA256` 같은 고속 해시로 직접 저장하면 레인보우 테이블과 GPU 무차별 대입 공격에 무너집니다. ASP.NET Core는 별도 외부 패키지 없이도 PBKDF2(HMAC-SHA512, 랜덤 솔트, 반복 횟수 포함) 기반의 **`PasswordHasher<TUser>`**를 기본 제공합니다.

```csharp
using Microsoft.AspNetCore.Identity;

public sealed class AuthPasswordService
{
    private readonly PasswordHasher<UserAccount> _hasher = new();

    public string Hash(UserAccount user, string plainPassword)
        => _hasher.HashPassword(user, plainPassword);

    public (bool IsValid, bool NeedsRehash) Verify(UserAccount user, string hashedPassword, string inputPassword)
    {
        var result = _hasher.VerifyHashedPassword(user, hashedPassword, inputPassword);

        return result switch
        {
            PasswordVerificationResult.Success => (true, false),
            PasswordVerificationResult.SuccessRehashNeeded => (true, true),
            _ => (false, false)
        };
    }
}
```

`SuccessRehashNeeded`를 반환받은 경우에는 로그인 성공 직후 새 해시 알고리즘 설정으로 비밀번호를 다시 해싱해 DB에 업데이트하면, 사용자에게 비밀번호 변경을 요구하지 않고도 보안을 점진적으로 업그레이드할 수 있습니다.

---

## 9.3 JWT 구조와 클레임(Claims) 설계

JWT(JSON Web Token)는 `.`으로 구분된 세 부분(`Header.Payload.Signature`)으로 이루어져 있습니다. **Payload는 암호화가 아니라 Base64Url 인코딩일 뿐**이므로, 비밀번호·주민등록번호 같은 민감 정보는 절대로 넣어서는 안 됩니다.

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.Extensions.Options;
using Microsoft.IdentityModel.Tokens;

public sealed class JwtOptions
{
    public const string SectionName = "Jwt";
    public required string Issuer { get; init; }
    public required string Audience { get; init; }
    public required string SigningKey { get; init; } // 최소 32바이트(256비트) 이상
    public int AccessTokenMinutes { get; init; } = 15;
    public int RefreshTokenDays { get; init; } = 14;
}

public sealed class JwtTokenGenerator(IOptions<JwtOptions> options, TimeProvider timeProvider)
{
    private readonly JwtOptions _options = options.Value;

    public (string Token, DateTimeOffset ExpiresAt) GenerateAccessToken(UserAccount user, IEnumerable<string> roles)
    {
        var now = timeProvider.GetUtcNow();
        var expiresAt = now.AddMinutes(_options.AccessTokenMinutes);

        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new(JwtRegisteredClaimNames.Email, user.Email),
            new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
            new("tenant_id", user.TenantId)
        };

        foreach (var role in roles)
        {
            claims.Add(new Claim(ClaimTypes.Role, role));
        }

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_options.SigningKey));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _options.Issuer,
            audience: _options.Audience,
            claims: claims,
            notBefore: now.UtcDateTime,
            expires: expiresAt.UtcDateTime,
            signingCredentials: credentials);

        return (new JwtSecurityTokenHandler().WriteToken(token), expiresAt);
    }
}
```

> [!NOTE]
> `Microsoft.AspNetCore.Authentication.JwtBearer` 패키지를 설치한 뒤 `TimeProvider.System`을 DI에 등록해 두면 단위 테스트에서 `FakeTimeProvider`로 토큰 만료 시나리오를 손쉽게 검증할 수 있습니다.

---

## 9.4 `AddJwtBearer` 구성과 검증 파라미터

`Program.cs`에서 JWT 인증 미들웨어를 등록합니다. 운영 환경에서 `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, `ValidateIssuerSigningKey`는 모두 `true`로 두어야 합니다.

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

builder.Services
    .AddOptions<JwtOptions>()
    .BindConfiguration(JwtOptions.SectionName)
    .Validate(o => o.SigningKey.Length >= 32, "JWT SigningKey는 최소 32자 이상이어야 합니다.")
    .ValidateOnStart();

var jwtOptions = builder.Configuration.GetSection(JwtOptions.SectionName).Get<JwtOptions>()!;

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.MapInboundClaims = false; // sub, email 등 표준 클레임 이름 유지
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = jwtOptions.Issuer,
            ValidateAudience = true,
            ValidAudience = jwtOptions.Audience,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtOptions.SigningKey)),
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30), // 기본 5분은 너무 길어 30초로 축소
            NameClaimType = "sub",
            RoleClaimType = System.Security.Claims.ClaimTypes.Role
        };
    });

builder.Services.AddAuthorization();
```

미들웨어 파이프라인에서는 반드시 `UseAuthentication()`을 `UseAuthorization()`보다 **먼저** 호출해야 합니다.

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

`options.MapInboundClaims = false`를 설정하면 `sub` 클레임이 오래된 `http://schemas.xmlsoap.org/.../nameidentifier` URI로 자동 변환되지 않고 깔끔하게 `"sub"` 그대로 유지됩니다.

---

## 9.5 Access Token + Refresh Token 회전(Rotation)

Access Token의 유효 기간을 15분으로 짧게 가져가면 탈취 피해 범위를 줄일 수 있지만, 사용자가 15분마다 다시 로그인해야 하는 불편함이 생깁니다. 이를 해결하기 위해 **Refresh Token 회전(Rotation)** 전략을 사용합니다.

```text
1. 로그인 성공 -> Access Token(15분) + Refresh Token(14일, DB에는 해시만 저장) 발급
2. Access Token 만료 -> 클라이언트가 Refresh Token을 /api/auth/refresh로 전송
3. 서버 검증:
   - DB에서 해시로 토큰 조회
   - 이미 폐기(Revoked)된 토큰이 다시 들어오면 -> 토큰 탈취 의심! 해당 사용자 토큰 패밀리 전체 폐기
   - 유효하면 기존 Refresh Token을 Revoked 처리(ReplacedByHash 기록)하고 새 쌍(Access + Refresh) 발급
```

```csharp
using System.Security.Cryptography;
using System.Text;

public sealed class RefreshToken
{
    public Guid Id { get; init; } = Guid.NewGuid();
    public required Guid UserId { get; init; }
    public required string TokenHash { get; init; } // 원문이 아닌 SHA-256 해시 저장
    public required Guid FamilyId { get; init; }
    public required DateTimeOffset ExpiresAt { get; init; }
    public DateTimeOffset? RevokedAt { get; set; }
    public string? ReplacedByTokenHash { get; set; }

    public bool IsActive(DateTimeOffset now) => RevokedAt is null && ExpiresAt > now;
}

public static class TokenCrypto
{
    public static string GenerateOpaqueToken(int byteLength = 64)
        => Convert.ToBase64String(RandomNumberGenerator.GetBytes(byteLength));

    public static string ComputeSha256(string rawToken)
        => Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(rawToken)));
}
```

### 회전 엔드포인트 구현

```csharp
public sealed record RefreshRequest(string RefreshToken);
public sealed record TokenResponse(string AccessToken, DateTimeOffset ExpiresAt, string RefreshToken);

app.MapPost("/api/auth/refresh", async (
    RefreshRequest req,
    AppDbContext db,
    JwtTokenGenerator jwtGenerator,
    IOptions<JwtOptions> jwtOptions,
    TimeProvider timeProvider,
    CancellationToken ct) =>
{
    var now = timeProvider.GetUtcNow();
    var incomingHash = TokenCrypto.ComputeSha256(req.RefreshToken);

    var existing = await db.RefreshTokens
        .FirstOrDefaultAsync(t => t.TokenHash == incomingHash, ct);

    if (existing is null)
        return Results.Unauthorized();

    // 재사용 탐지(Reuse Detection): 이미 폐기된 토큰이 다시 제출된 경우 패밀리 전체 폐기
    if (existing.RevokedAt is not null)
    {
        await db.RefreshTokens
            .Where(t => t.FamilyId == existing.FamilyId && t.RevokedAt == null)
            .ExecuteUpdateAsync(s => s.SetProperty(t => t.RevokedAt, now), ct);

        return Results.Unauthorized();
    }

    if (existing.ExpiresAt <= now)
        return Results.Unauthorized();

    var user = await db.Users.FindAsync([existing.UserId], ct);
    if (user is null)
        return Results.Unauthorized();

    var newRawRefresh = TokenCrypto.GenerateOpaqueToken();
    var newRefreshHash = TokenCrypto.ComputeSha256(newRawRefresh);

    existing.RevokedAt = now;
    existing.ReplacedByTokenHash = newRefreshHash;

    db.RefreshTokens.Add(new RefreshToken
    {
        UserId = user.Id,
        FamilyId = existing.FamilyId,
        TokenHash = newRefreshHash,
        ExpiresAt = now.AddDays(jwtOptions.Value.RefreshTokenDays)
    });

    await db.SaveChangesAsync(ct);

    var (accessToken, expiresAt) = jwtGenerator.GenerateAccessToken(user, user.Roles);
    return Results.Ok(new TokenResponse(accessToken, expiresAt, newRawRefresh));
});
```

> [!CAUTION]
> **Refresh Token 원문을 DB에 평문으로 저장하지 마세요.** 고엔트로피 난수(64바이트)는 무차별 대입이 불가능하므로 SHA-256 해시만 저장해 두어도 DB가 유출되었을 때 즉시 악용되는 것을 막을 수 있습니다.

---

## 9.6 흔한 실수와 보안 체크리스트

1. **시크릿 키 하드코딩**: `appsettings.json`에 `SigningKey`를 커밋하지 마세요. 개발 환경은 `dotnet user-secrets`, 운영 환경은 Azure Key Vault / AWS Secrets Manager / Kubernetes Secret을 사용합니다.
2. **너무 긴 `ClockSkew`**: 기본값 5분을 그대로 두면 5분짜리 Access Token이 사실상 10분 동안 유효합니다. 30초 이하로 줄이세요.
3. **비대칭 키 미고려**: 여러 마이크로서비스가 토큰을 검증해야 한다면 대칭키(`HS256`) 대신 비대칭키(`RS256` 또는 `ES256`)를 사용해 인증 서버만 개인키로 서명하고 리소스 서버는 공개키(JWKS)로 검증하게 하세요.
4. **Refresh Token 동시 요청 경쟁**: 모바일 앱에서 여러 API가 동시에 401을 받아 동시에 `/refresh`를 호출하면 한 요청은 재사용 탐지에 걸릴 수 있습니다. 클라이언트 측에서 **단일 비행(Single-Flight) 리프레시 큐**를 두어 한 번만 갱신하도록 설계합니다.

---

## 요약

- 브라우저 동일 도메인 웹 앱은 `HttpOnly` 쿠키를 우선 검토하고, 모바일/외부 API는 짧은 만료 시간의 JWT Bearer를 사용합니다.
- 비밀번호는 직접 해싱하지 말고 `PasswordHasher<T>`를 사용하고, `SuccessRehashNeeded` 시 자동 재해싱합니다.
- `AddJwtBearer`에서는 발급자, 대상, 서명키, 만료 시간 검증을 모두 켜고 `ClockSkew`를 30초 내외로 축소합니다.
- Refresh Token은 해시만 저장하며 회전(Rotation)과 재사용 탐지(Reuse Detection)를 통해 탈취 위험을 줄입니다.

---

## 연습문제

1. `PasswordHasher<UserAccount>`를 사용해 회원가입 시 비밀번호를 저장하고, 로그인 시 `SuccessRehashNeeded`가 반환되면 DB를 자동 갱신하는 서비스를 작성하세요.
2. `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout` 엔드포인트를 구현하고, 만료된 Access Token이 401을 반환하는지 `curl`로 확인하세요.
3. 이미 사용되어 `RevokedAt`이 기록된 이전 Refresh Token을 다시 `/api/auth/refresh`에 보내 해당 `FamilyId`의 모든 토큰이 폐기되는지 통합 테스트로 검증하세요.
4. `dotnet user-secrets`를 이용해 `Jwt:SigningKey`를 프로젝트 외부에 저장하고 `appsettings.json`에서 제거하세요.

---

[◀ 이전: 8장. EF Core 쿼리 최적화와 마이그레이션](ch08-EFCore쿼리최적화와마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 10장. 권한 인가와 Identity ▶](ch10-권한인가와Identity.md)
