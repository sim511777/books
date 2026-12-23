# 부록. ASP.NET Core 빠른 참조 가이드

[◀ 이전: 18장. 실전 프로젝트: 장비 모니터링 API](ch18-실전프로젝트_장비모니터링API.md) | [📖 목차](00-목차.md)

---

실무 개발 중 자주 찾는 `dotnet` CLI 명령어, DI 수명 주기 및 미들웨어 파이프라인 순서, EF Core 명령어, 대표 오류 해결법, 공식 참고 자료를 한눈에 정리했습니다.

---

## 1. `dotnet` CLI 치트 시트

| 작업 | 명령어 |
| --- | --- |
| SDK 버전 확인 | `dotnet --info` |
| 솔루션 생성 | `dotnet new sln -n MyApp` |
| Minimal API 프로젝트 생성 | `dotnet new webapi -n MyApp.Api` (컨트롤러는 `--use-controllers`) |
| 솔루션에 프로젝트 추가 | `dotnet sln add src/MyApp.Api/MyApp.Api.csproj` |
| NuGet 패키지 추가 | `dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL` |
| 복원 / 빌드 / 실행 | `dotnet restore` / `dotnet build` / `dotnet run --project src/MyApp.Api` |
| 핫 리로드 개발 실행 | `dotnet watch --project src/MyApp.Api` |
| 테스트 실행 (필터) | `dotnet test --filter "FullyQualifiedName~Telemetry"` |
| User Secrets 설정 | `dotnet user-secrets set "ConnectionStrings:Postgres" "..."` |
| 개발 HTTPS 인증서 신뢰 | `dotnet dev-certs https --trust` |
| 릴리스 퍼블리시 | `dotnet publish -c Release -o ./publish /p:UseAppHost=false` |
| Native AOT 퍼블리시 | `dotnet publish -c Release -r linux-x64 -p:PublishAot=true` |
| 오래된 패키지 확인 | `dotnet list package --outdated` |

---

## 2. DI 수명 주기 & 미들웨어 파이프라인 빠른 참조

### 2.1 DI 서비스 수명 비교

| 등록 메서드 | 인스턴스 생성 주기 | 대표적인 사용처 |
| --- | --- | --- |
| `AddSingleton<T>()` | 앱 수명 동안 1개 | `Channel<T>`, 설정/캐시 래퍼, `HttpClient` 팩토리 |
| `AddScoped<T>()` | HTTP 요청당 1개 | `DbContext`, 리포지토리, 유스케이스 서비스 |
| `AddTransient<T>()` | 주입 요청마다 새로 생성 | 가볍고 상태 없는 헬퍼/밸리데이터 |

> [!WARNING]
> **Captive Dependency 주의**: `Singleton` 서비스나 `BackgroundService` 생성자에 `Scoped` 서비스(`DbContext` 등)를 직접 주입하면 예외가 발생하거나 동시성 버그가 생깁니다. 반드시 `IServiceScopeFactory`로 스코프를 생성해 사용하세요.

### 2.2 권장 미들웨어 등록 순서

```csharp
var app = builder.Build();

app.UseForwardedHeaders();      // 1. 프록시 뒤 실제 IP/Scheme 복원
app.UseExceptionHandler();      // 2. 전역 예외 처리 (ProblemDetails)
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();              // 3. 운영 환경 HSTS
}
app.UseHttpsRedirection();      // 4. HTTPS 리다이렉션
app.UseStaticFiles();           // 5. 정적 파일 (필요 시)
app.UseRouting();               // 6. 라우팅
app.UseCors("FrontendCors");    // 7. CORS (Auth보다 반드시 앞!)
app.UseRateLimiter();           // 8. Rate Limiting
app.UseAuthentication();        // 9. 인증
app.UseAuthorization();         // 10. 인가
app.UseAntiforgery();           // 11. CSRF 방어 (폼/쿠키 사용 시)
app.UseOutputCache();           // 12. 응답/출력 캐싱 (필요 시)

app.MapHealthChecks("/health/live");
app.MapControllers();
app.MapHub<TelemetryHub>("/hubs/telemetry");
app.Run();
```

---

## 3. EF Core CLI 명령어 모음

먼저 도구가 설치되어 있어야 합니다.

```bash
dotnet tool install --global dotnet-ef
```

| 작업 | 명령어 |
| --- | --- |
| 마이그레이션 생성 | `dotnet ef migrations add InitialCreate -p src/Infra -s src/Api` |
| 마지막 마이그레이션 취소 | `dotnet ef migrations remove -p src/Infra -s src/Api` |
| DB에 마이그레이션 적용 | `dotnet ef database update -p src/Infra -s src/Api` |
| 특정 마이그레이션으로 롤백 | `dotnet ef database update PreviousMigration -p src/Infra -s src/Api` |
| 멱등 SQL 스크립트 생성 (운영 권장) | `dotnet ef migrations script --idempotent -o migrate.sql -p src/Infra -s src/Api` |
| DbContext 모델 스캐폴딩 (DB First) | `dotnet ef dbcontext scaffold "Host=..." Npgsql.EntityFrameworkCore.PostgreSQL -o Models` |
| 대기 중인 마이그레이션 확인 | `dotnet ef migrations list -p src/Infra -s src/Api` |

---

## 4. 자주 만나는 오류 트러블슈팅

| 증상 / 예외 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `Cannot consume scoped service from singleton` | `Singleton`/`BackgroundService`에서 `DbContext` 직접 주입 | `IServiceScopeFactory.CreateScope()` 사용 |
| `The CORS protocol does not allow specifying a wildcard origin with credentials` | `AllowAnyOrigin()`과 `AllowCredentials()` 동시 사용 | `WithOrigins("https://...")`로 출처 명시 |
| `OPTIONS` Preflight가 `401`/`403` 반환 | `UseCors()`가 `UseAuthorization()` 뒤에 위치 | `UseCors()`를 `UseAuthentication()` 앞으로 이동 |
| `A second operation was started on this context instance` | 하나의 `DbContext`로 `Task.WhenAll` 병렬 쿼리 실행 | 순차 `await` 실행 또는 `IDbContextFactory<T>` 사용 |
| `429` 대신 `503` 반환 | `AddRateLimiter` 기본 거부 상태 코드 | `options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;` |
| Docker 컨테이너 접속 불가 | .NET 8 기본 포트가 `8080`인데 `80`으로 포트 포워딩 | `-p 8080:8080` 매핑 또는 `ASPNETCORE_URLS` 확인 |
| `docker stop` 시 10초 대기 후 강제 종료 | Dockerfile `ENTRYPOINT`를 셸 형식으로 작성 | `ENTRYPOINT ["dotnet", "MyApi.dll"]` exec 형식 사용 |
| 프록시 뒤에서 HTTPS 무한 리다이렉트 | `X-Forwarded-Proto` 헤더 미신뢰 | `UseForwardedHeaders()`를 파이프라인 최상단에 배치 |

---

## 5. 추천 참고 자료

- **Microsoft 공식 문서**
  - [ASP.NET Core 문서](https://learn.microsoft.com/aspnet/core/)
  - [Entity Framework Core 문서](https://learn.microsoft.com/ef/core/)
  - [.NET Native AOT 배포 가이드](https://learn.microsoft.com/dotnet/core/deploying/native-aot/)
  - [Microsoft .NET 컨테이너 이미지(Chiseled) 가이드](https://learn.microsoft.com/dotnet/core/docker/introduction)
- **오픈소스 & 생태계**
  - [Npgsql (PostgreSQL EF Core Provider)](https://www.npgsql.org/efcore/)
  - [Testcontainers for .NET](https://dotnet.testcontainers.org/)
  - [xUnit.net](https://xunit.net/)
  - [Serilog](https://serilog.net/)

---

[◀ 이전: 18장. 실전 프로젝트: 장비 모니터링 API](ch18-실전프로젝트_장비모니터링API.md) | [📖 목차](00-목차.md)
