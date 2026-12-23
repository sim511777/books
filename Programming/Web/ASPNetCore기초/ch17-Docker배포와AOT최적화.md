# 17장. Docker 배포와 Native AOT 최적화

[◀ 이전: 16장. 보안: CORS, Rate Limiting, 보안 헤더, HTTPS/HSTS](ch16-보안_CORS_RateLimiting.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 장비 모니터링 API ▶](ch18-실전프로젝트_장비모니터링API.md)

---

ASP.NET Core 애플리케이션을 클라우드나 온프레미스 서버에 안정적으로 배포하려면 **작고 안전한 컨테이너 이미지**, **재현 가능한 빌드(`dotnet publish`)**, **우아한 종료(Graceful Shutdown)** 가 필수적입니다. 또한 .NET 8/9에서 성숙한 **Native AOT(Ahead-Of-Time) 컴파일**을 이해하면 콜드 스타트와 메모리 사용량을 극적으로 줄여야 하는 마이크로서비스·서버리스 환경에서 최적의 선택을 할 수 있습니다.

---

## 1. `dotnet publish` 핵심 옵션 이해

배포 산출물을 만들 때는 `dotnet build` 대신 `dotnet publish`를 사용합니다.

| 배포 방식 | 런타임 포함 | 플랫폼 종속 | 대표 명령어 |
| --- | --- | --- | --- |
| **Framework-Dependent** | 미포함 (이미지 내 런타임 사용) | 독립적 | `dotnet publish -c Release -o /app/publish` |
| **Self-Contained** | 포함 | 종속 (`-r`) | `dotnet publish -c Release -r linux-x64 --self-contained true` |
| **Trimmed + SingleFile** | 포함(트리밍) | 종속 | `dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=true` |
| **Native AOT** | 네이티브 바이너리 | 종속 | `dotnet publish -c Release -r linux-x64 -p:PublishAot=true` |

```bash
# Docker 내부에서 자주 사용하는 최적화 옵션
dotnet publish src/MyApi/MyApi.csproj \
  -c Release \
  -o /app/publish \
  --no-restore \
  /p:UseAppHost=false
```

> [!TIP]
> Linux 컨테이너에서 `Framework-Dependent`로 배포할 때는 `aspnet` 런타임 이미지에 이미 .NET 런타임이 들어 있으므로 `/p:UseAppHost=false`로 불필요한 네이티브 런처 바이너리 생성을 생략할 수 있습니다.

---

## 2. 멀티 스테이지 Dockerfile: Chiseled vs Alpine

.NET 8부터 컨테이너 기본 HTTP 포트는 `80`이 아닌 **`8080`**, 기본 실행 사용자는 **`app`(비루트 사용자)** 로 변경되었습니다. 또한 Ubuntu **Chiseled** 이미지는 셸(`/bin/sh`)과 패키지 매니저(`apt`)를 제거해 공격 표면을 최소화한 Microsoft 공식 프로덕션 이미지입니다.

| 베이스 이미지 | 대략적 크기 | 셸/패키지 매니저 | 특징 |
| --- | --- | --- | --- |
| `aspnet:8.0` (Debian) | ~220 MB | 있음 | 디버깅 편리, 호환성 최고 |
| `aspnet:8.0-alpine` | ~110 MB | 있음 (`ash`, `apk`) | musl libc 기반, 경량 |
| `aspnet:8.0-noble-chiseled` (또는 `jammy-chiseled`) | ~110 MB | **없음** | Ubuntu 기반(glibc), 비루트 기본, 보안 최강 |
| `runtime-deps:8.0-noble-chiseled-aot` | ~15–35 MB | **없음** | Native AOT 전용 초경량 |

### 2.1 권장: Ubuntu Chiseled 멀티 스테이지 Dockerfile

먼저 빌드 컨텍스트에서 불필요한 파일이 복사되지 않도록 `.dockerignore`를 작성합니다.

```dockerfile
# .dockerignore
**/.git
**/.vs
**/.vscode
**/bin
**/obj
**/TestResults
**/*.user
Dockerfile*
docker-compose*
README.md
```

```dockerfile
# Dockerfile
# 1단계: 복원 및 빌드 스테이지
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# 캐시 효율을 위해 csproj만 먼저 복사 후 restore
COPY ["src/MyApi/MyApi.csproj", "src/MyApi/"]
COPY ["Directory.Packages.props", "."]
RUN dotnet restore "src/MyApi/MyApi.csproj"

# 전체 소스 복사 후 publish
COPY . .
WORKDIR /src/src/MyApi
RUN dotnet publish "MyApi.csproj" \
    -c Release \
    -o /app/publish \
    --no-restore \
    /p:UseAppHost=false

# 2단계: 런타임 스테이지 (Ubuntu Chiseled, 비루트 기본)
FROM mcr.microsoft.com/dotnet/aspnet:8.0-jammy-chiseled AS final
WORKDIR /app

# 비루트 사용자(app, UID 1654)로 실행
USER $APP_UID
COPY --from=build --chown=$APP_UID:$APP_UID /app/publish .

ENV ASPNETCORE_URLS=http://+:8080 \
    DOTNET_EnableDiagnostics=0 \
    ASPNETCORE_ENVIRONMENT=Production

EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

> [!NOTE]
> `chiseled` 이미지에는 기본적으로 타임존 데이터와 ICU 글로벌라이제이션 패키지가 최소 포함되어 있습니다. 한국어 로케일이나 `TimeZoneInfo.FindSystemTimeZoneById("Asia/Seoul")`이 필요하다면 `aspnet:8.0-jammy-chiseled-extra` 태그를 사용하세요.

### 2.2 Alpine 멀티 스테이지 Dockerfile

사내 도구로 `apk add`가 필요하거나 셸 접속 디버깅을 남겨두어야 할 때는 Alpine 변형을 선택합니다.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
WORKDIR /src
COPY ["src/MyApi/MyApi.csproj", "src/MyApi/"]
RUN dotnet restore "src/MyApi/MyApi.csproj"
COPY . .
RUN dotnet publish "src/MyApi/MyApi.csproj" -c Release -o /app/publish --no-restore /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app
# 타임존 데이터 설치가 필요한 경우
RUN apk add --no-cache tzdata icu-libs
ENV TZ=Asia/Seoul \
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false \
    ASPNETCORE_URLS=http://+:8080

USER $APP_UID
COPY --from=build --chown=$APP_UID:$APP_UID /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

이미지 빌드 및 크기 확인 예시:

```bash
docker build -t myapi:1.0.0 -f Dockerfile .
docker images myapi:1.0.0
```

```text
REPOSITORY   TAG     IMAGE ID       CREATED          SIZE
myapi        1.0.0   4a9b2f1c8d3e   12 seconds ago   118MB
```

---

## 3. .NET Native AOT 개요와 트레이드오프

**Native AOT**는 IL(중간 언어)을 빌드 시점에 대상 플랫폼의 네이티브 기계어 바이너리로 직접 컴파일합니다. JIT 컴파일러와 리플렉션 기반 동적 코드 생성을 제거하는 대신 다음 이점을 얻습니다.

```mermaid
flowchart LR
    subgraph JIT["일반 .NET (JIT)"]
        A1[C# 코드] --> A2[IL DLL] --> A3[런타임 JIT 컴파일] --> A4[기계어 실행]
    end
    subgraph AOT["Native AOT"]
        B1[C# 코드] --> B2[IL + 트리밍 + AOT 컴파일] --> B3[단일 네이티브 바이너리]
    end
```

### 3.1 성능 특성 및 트레이드오프

| 항목 | 일반 JIT (Chiseled) | Native AOT (`runtime-deps`) |
| --- | --- | --- |
| 컨테이너 이미지 크기 | ~110–130 MB | **~15–40 MB** |
| 콜드 스타트 시간 | 300–800 ms | **20–80 ms** |
| 초기 메모리 사용량 | ~60–100 MB | **~15–30 MB** |
| 지속 처리량(Long-running) | PGO/Tiered JIT로 매우 우수 | 매우 우수 (일부 워크로드에서 동등 이상) |
| 빌드 시간 | 빠름 | 상대적으로 느림 |
| 리플렉션·동적 로딩 | 전면 지원 | **제한됨 (트리밍 경고 발생)** |

**Native AOT가 유리한 경우**
- 서버리스, Scale-to-Zero 컨테이너, CLI 도구, 고밀도 마이크로서비스

**Native AOT를 신중히 검토해야 하는 경우**
- EF Core 동적 쿼리/마이그레이션이 많은 엔터프라이즈 앱
- 리플렉션에 크게 의존하는 레거시 라이브러리(AutoMapper, 일부 직렬화기 등)
- MVC Controllers/Razor Views 중심 앱 (Minimal API가 AOT 친화적)

### 3.2 Native AOT Minimal API 구성 예제

```xml
<!-- MyAotApi.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PublishAot>true</PublishAot>
    <InvariantGlobalization>true</InvariantGlobalization>
  </PropertyGroup>
</Project>
```

AOT 환경에서는 리플렉션 기반 `System.Text.Json` 대신 **소스 제너레이터(`JsonSerializerContext`)** 와 `WebApplication.CreateSlimBuilder(args)`를 사용합니다.

```csharp
using System.Text.Json.Serialization;

var builder = WebApplication.CreateSlimBuilder(args);

builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonSerializerContext.Default);
});

var app = builder.Build();

app.MapGet("/api/ping", () => new PingResponse("ok", DateTimeOffset.UtcNow));

app.Run();

public sealed record PingResponse(string Status, DateTimeOffset Timestamp);

[JsonSerializable(typeof(PingResponse))]
internal sealed partial class AppJsonSerializerContext : JsonSerializerContext;
```

### 3.3 Native AOT 전용 Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
# Native AOT 네이티브 링킹에 clang과 zlib 필요
RUN apt-get update \
    && apt-get install -y --no-install-recommends clang zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
COPY . .
RUN dotnet publish "src/MyAotApi/MyAotApi.csproj" \
    -c Release \
    -r linux-x64 \
    -o /app/publish

FROM mcr.microsoft.com/dotnet/runtime-deps:8.0-jammy-chiseled-aot AS final
WORKDIR /app
USER $APP_UID
COPY --from=build --chown=$APP_UID:$APP_UID /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["./MyAotApi"]
```

---

## 4. 우아한 종료(Graceful Shutdown)와 헬스체크

Kubernetes나 Docker가 컨테이너를 교체할 때는 `SIGTERM` 신호를 보냅니다. ASP.NET Core는 기본적으로 이를 수신하면 새 요청 수락을 중단하고, 처리 중인 요청이 끝날 때까지 일정 시간(기본 30초) 대기한 뒤 종료합니다.

```csharp
// 종료 유예 시간 설정 (Kubernetes terminationGracePeriodSeconds보다 약간 짧게)
builder.Services.Configure<HostOptions>(options =>
{
    options.ShutdownTimeout = TimeSpan.FromSeconds(25);
});

var app = builder.Build();

// Kubernetes Liveness / Readiness 프로브용 엔드포인트
app.MapGet("/health/live", () => Results.Ok(new { status = "live" }));
app.MapGet("/health/ready", () => Results.Ok(new { status = "ready" }));

var lifetime = app.Services.GetRequiredService<IHostApplicationLifetime>();
lifetime.ApplicationStopping.Register(() =>
{
    app.Logger.LogInformation("SIGTERM 수신: 진행 중인 요청을 마무리하고 종료를 준비합니다.");
});
lifetime.ApplicationStopped.Register(() =>
{
    app.Logger.LogInformation("애플리케이션이 정상적으로 종료되었습니다.");
});

app.Run();
```

`BackgroundService`를 작성할 때도 반드시 `stoppingToken`을 하위 I/O 작업에 전달해 종료 시점까지 블로킹되지 않도록 설계합니다.

```csharp
public sealed class TelemetryWorker(ILogger<TelemetryWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        try
        {
            while (!stoppingToken.IsCancellationRequested)
            {
                await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("TelemetryWorker가 취소 신호에 따라 정상 종료되었습니다.");
        }
    }
}
```

> [!WARNING]
> Dockerfile의 `ENTRYPOINT`를 셸 형식(`ENTRYPOINT dotnet MyApi.dll`)으로 작성하면 PID 1이 `/bin/sh`가 되어 `SIGTERM`이 애플리케이션에 제대로 전달되지 않습니다. 반드시 **exec 형식(`ENTRYPOINT ["dotnet", "MyApi.dll"]`)** 을 사용하세요.

---

## 요약

1. 멀티 스테이지 Dockerfile에서 `csproj`를 먼저 복사해 `dotnet restore` 레이어 캐시를 활용하고, 최종 스테이지는 비루트 `chiseled` 또는 `alpine` 이미지를 사용합니다.
2. .NET 8/9 컨테이너의 기본 포트는 `8080`, 기본 사용자는 `$APP_UID`(`app`)입니다.
3. **Native AOT**는 이미지 크기와 콜드 스타트를 크게 줄여 주지만, 리플렉션·EF Core 제약과 빌드 시간 증가를 감안해 `CreateSlimBuilder` + `JsonSerializerContext` 기반으로 설계해야 합니다.
4. 우아한 종료를 위해 exec 형식 `ENTRYPOINT`, `HostOptions.ShutdownTimeout`, `stoppingToken` 전파를 반드시 지킵니다.

---

## 연습문제

1. 기존 ASP.NET Core Minimal API 프로젝트에 `.dockerignore`와 `jammy-chiseled` 멀티 스테이지 `Dockerfile`을 작성해 빌드한 뒤, 일반 Debian(`aspnet:8.0`) 이미지와 최종 크기를 비교해 보세요.
2. 간단한 Minimal API를 `CreateSlimBuilder`와 `JsonSerializerContext`를 사용해 Native AOT로 퍼블리시(`dotnet publish -c Release -r linux-x64`)하고, 일반 JIT 실행과 시작 시간을 비교해 보세요.
3. 3초간 대기하는 엔드포인트 실행 중에 `docker stop`을 호출했을 때, 요청이 `502`/`Connection reset` 없이 완료된 후 컨테이너가 종료되는지 `ApplicationStopping` 로그로 검증하세요.

---

[◀ 이전: 16장. 보안: CORS, Rate Limiting, 보안 헤더, HTTPS/HSTS](ch16-보안_CORS_RateLimiting.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 장비 모니터링 API ▶](ch18-실전프로젝트_장비모니터링API.md)
