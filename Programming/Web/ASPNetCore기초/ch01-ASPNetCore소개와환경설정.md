# 1장. ASP.NET Core 소개와 환경 설정

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 미들웨어 파이프라인과 요청 처리 ▶](ch02-미들웨어파이프라인과요청처리.md)

---

ASP.NET Core는 Microsoft가 개발·유지하는 크로스 플랫폼, 고성능 웹 프레임워크입니다. .NET 8(LTS)과 .NET 9(STS)을 거치면서 C# 12/13의 최신 언어 기능과 결합되어, 적은 코드로도 높은 처리량과 낮은 메모리 사용량을 달성할 수 있게 되었습니다. 이 장에서는 ASP.NET Core의 전체 구조와 Kestrel 웹 서버의 역할, 개발 환경 구성, `WebApplication.CreateBuilder`의 동작 원리, 그리고 실무 프로젝트의 기본 구조를 살펴봅니다.

## 1.1 .NET 8 / .NET 9과 ASP.NET Core의 특징

.NET은 **LTS(Long-Term Support, 장기 지원)** 버전과 **STS(Standard-Term Support, 표준 지원)** 버전이 번갈아 릴리스됩니다.

| 구분 | .NET 8 | .NET 9 |
| --- | --- | --- |
| 지원 정책 | LTS (3년 지원) | STS (18개월 지원) |
| 동반 C# 버전 | C# 12 | C# 13 |
| 주요 강점 | 안정적인 프로덕션 기준선, Native AOT 개선, Keyed Services, IExceptionHandler | 내장 `Microsoft.AspNetCore.OpenApi`, `HybridCache` 프리뷰/확장, 성능·메모리 추가 최적화 |
| 권장 선택 | 보수적인 엔터프라이즈 장기 운영 서비스 | 최신 기능과 개선 사항을 적극 반영하는 신규 서비스 |

ASP.NET Core의 핵심 특징은 다음과 같습니다.

1. **크로스 플랫폼**: Windows, Linux, macOS에서 동일하게 빌드하고 실행할 수 있어 Docker 컨테이너 기반 Linux 배포가 표준이 되었습니다.
2. **통합 프로그래밍 모델**: Minimal API, MVC 컨트롤러, Razor Pages, Blazor, SignalR, gRPC가 모두 하나의 호스팅·DI·미들웨어 인프라 위에서 동작합니다.
3. **내장 고성능 서버 Kestrel**: 별도의 IIS나 Apache 없이도 단독 실행 가능한 비동기 이벤트 기반 HTTP 서버를 제공합니다.
4. **클라우드 네이티브 친화적**: 환경 변수 기반 설정, 구조화된 로깅, OpenTelemetry 연동, 헬스 체크, 컨테이너 빌드(`dotnet publish /t:PublishContainer`)가 기본 생태계에 포함되어 있습니다.

## 1.2 Kestrel 웹 서버 아키텍처

**Kestrel**은 ASP.NET Core에 기본 내장된 크로스 플랫폼 HTTP 서버입니다. 내부적으로 `System.IO.Pipelines`를 활용한 비동기 논블로킹 I/O를 수행하므로, 적은 스레드와 메모리로 수많은 동시 연결을 처리합니다.

실무 배포 환경에서는 보통 두 가지 방식으로 Kestrel을 배치합니다.

- **리버스 프록시 뒤 배치(권장)**: Nginx, Envoy, Caddy, Azure Application Gateway, AWS ALB 등이 외부 HTTPS/TLS 종료, 정적 파일 캐싱, DDoS 방어, 로드 밸런싱을 담당하고, 내부 네트워크에서 Kestrel로 HTTP 요청을 전달합니다.
- **직접 노출(Edge 서버)**: HTTP/2·HTTP/3, TLS 종료, 연결 제한까지 Kestrel에서 직접 처리합니다. 간단한 내부 API나 컨테이너 환경에서 유용합니다.

> **주의**: Kestrel을 리버스 프록시 뒤에 둘 때는 클라이언트의 실제 IP와 원래 프로토콜(`https`)을 올바르게 인식하기 위해 `ForwardedHeaders` 미들웨어 설정이 필요합니다. (보안 설정은 16장에서 자세히 다룹니다.)

## 1.3 개발 환경 설치 및 확인

터미널에서 .NET SDK가 설치되어 있는지 확인합니다.

```bash
dotnet --info
```

정상적으로 설치되어 있다면 다음과 유사한 출력이 나타납니다.

```text
.NET SDK:
 Version:           9.0.100
 Commit:            ...

Host:
  Version:      9.0.0
  Architecture: x64

.NET SDKs installed:
  8.0.404 [C:\Program Files\dotnet\sdk]
  9.0.100 [C:\Program Files\dotnet\sdk]
```

개발 도구는 다음 중 편한 것을 선택하면 됩니다.

- **Visual Studio Code** + **C# Dev Kit** 확장 (가볍고 크로스 플랫폼)
- **Visual Studio 2022** (Windows, ASP.NET 및 웹 개발 워크로드 포함)
- **JetBrains Rider** (크로스 플랫폼, 강력한 리팩터링 및 디버깅)

로컬 HTTPS 개발 인증서를 신뢰하도록 한 번 설정해 둡니다.

```bash
dotnet dev-certs https --trust
```

## 1.4 첫 번째 ASP.NET Core 프로젝트 생성

CLI로 웹 API 프로젝트를 생성합니다. `-n` 옵션으로 프로젝트 이름을 지정하고, `--use-minimal-apis`(기본값)를 사용합니다.

```bash
dotnet new webapi -n HelloApi
cd HelloApi
dotnet run
```

실행하면 다음과 같은 콘솔 로그가 출력됩니다.

```text
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5214
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: /path/to/HelloApi
```

> **팁**: 개발 중 코드를 수정할 때마다 자동으로 재시작하려면 `dotnet watch`를 사용하세요. 핫 리로드(Hot Reload)가 지원되어 빠른 피드백 루프를 유지할 수 있습니다.

## 1.5 프로젝트 구조와 핵심 파일

생성된 프로젝트의 디렉터리 구조는 다음과 같습니다.

```text
HelloApi/
├── Properties/
│   └── launchSettings.json      # 로컬 실행 프로파일(포트, 환경 변수)
├── appsettings.json             # 공통 기본 설정
├── appsettings.Development.json # Development 환경 전용 오버라이드 설정
├── HelloApi.csproj              # 프로젝트 파일(TFM, NuGet 패키지)
├── HelloApi.http                # VS/VS Code에서 API를 바로 호출하는 테스트 파일
└── Program.cs                   # 진입점, DI 등록, 미들웨어·엔드포인트 구성
```

### `.csproj` 파일 살펴보기

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="9.0.0" />
  </ItemGroup>

</Project>
```

- `Sdk="Microsoft.NET.Sdk.Web"`: Kestrel, DI, 로깅, 라우팅 등 ASP.NET Core 프레임워크 라이브러리를 암묵적으로 참조합니다.
- `<TargetFramework>`: `net8.0` 또는 `net9.0`으로 대상 런타임을 지정합니다.
- `<Nullable>enable</Nullable>`: C# Null 참조 형식 분석을 활성화하여 `NullReferenceException`을 컴파일 타임에 예방합니다.
- `<ImplicitUsings>enable</ImplicitUsings>`: 자주 쓰는 네임스페이스(`System`, `Microsoft.AspNetCore.Builder` 등)를 자동으로 가져옵니다.

### `launchSettings.json`과 실행 환경

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5214",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

`ASPNETCORE_ENVIRONMENT` 값은 보통 `Development`, `Staging`, `Production`을 사용합니다. 이 값에 따라 어떤 `appsettings.{Environment}.json` 파일이 로드되는지, 개발자 예외 페이지나 OpenAPI 문서를 노출할지가 결정됩니다.

> **주의**: `launchSettings.json`은 **로컬 개발 전용** 파일입니다. `dotnet publish`로 배포한 프로덕션 환경에서는 사용되지 않으므로, 운영 환경 설정은 반드시 환경 변수나 컨테이너 오케스트레이션(Docker, Kubernetes) 설정으로 주입해야 합니다.

## 1.6 `WebApplication.CreateBuilder`의 동작 원리

최신 ASP.NET Core의 `Program.cs`는 최소 호스팅 모델(Minimal Hosting Model)을 사용합니다. 크게 **서비스 등록 단계(`builder`)**와 **요청 파이프라인 구성 단계(`app`)** 두 부분으로 나뉩니다.

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. 서비스 등록 단계 (DI 컨테이너 구성)
builder.Services.AddProblemDetails();

var app = builder.Build();

// 2. HTTP 요청 파이프라인(미들웨어) 구성 단계
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}

app.MapGet("/ping", () => Results.Ok(new
{
    Message = "pong",
    Environment = app.Environment.EnvironmentName,
    Timestamp = DateTimeOffset.UtcNow
}));

app.Run();
```

`WebApplication.CreateBuilder(args)` 한 줄을 호출하면 내부적으로 다음 작업이 자동으로 수행됩니다.

1. **콘텐츠 루트 및 환경 감지**: 현재 디렉터리와 `ASPNETCORE_ENVIRONMENT`를 확인합니다.
2. **설정 소스(Configuration) 구성**: 다음 우선순위(아래로 갈수록 높은 우선순위)로 설정을 병합합니다.
   - `appsettings.json`
   - `appsettings.{Environment}.json`
   - User Secrets (`Development` 환경일 때만)
   - 환경 변수 (`ASPNETCORE_` 접두사 포함)
   - 명령줄 인수 (`args`)
3. **로깅 프로바이더 등록**: Console, Debug, EventSource 등의 기본 로깅을 구성합니다.
4. **Kestrel 및 호스팅 기본값 설정**: Kestrel 서버, 라우팅, 기본 DI 컨테이너(`IServiceCollection`)를 준비합니다.

`app = builder.Build()`를 호출하는 순간 DI 컨테이너가 확정되며, 이후에는 더 이상 `builder.Services`에 서비스를 추가할 수 없습니다.

### 실무에서 자주 확인하는 CLI 명령어

```bash
# NuGet 패키지 추가
dotnet add package Serilog.AspNetCore

# 빌드
dotnet build

# 특정 환경으로 실행
ASPNETCORE_ENVIRONMENT=Production dotnet run --no-launch-profile

# Release 모드로 게시
dotnet publish -c Release -o ./publish
```

PowerShell에서는 환경 변수를 다음과 같이 지정합니다.

```powershell
$env:ASPNETCORE_ENVIRONMENT="Production"
dotnet run --no-launch-profile
```

## 1.7 실무 모범 사례와 흔한 실수

- **설정 우선순위 이해**: `appsettings.json`에 비밀키나 DB 비밀번호를 커밋하지 마세요. 로컬에서는 `dotnet user-secrets`를 사용하고, 운영에서는 환경 변수나 Secret Manager(Azure Key Vault, AWS Secrets Manager)를 사용합니다.
- **Null 안정성 유지**: 새로 만드는 모든 프로젝트에서 `<Nullable>enable</Nullable>`을 켜 두고, 컴파일러 경고(CS86xx)를 무시하지 마세요.
- **흔한 실수**: `builder.Build()` 이후에 서비스를 등록하려고 시도하는 경우, 또는 `launchSettings.json`의 환경 변수가 운영 서버에도 적용될 것이라고 가정하는 경우입니다.
- **흔한 실수**: `dotnet run`이 이전 포트를 여전히 점유하고 있다는 오류(`Failed to bind to address`)가 발생하면, 실행 중인 이전 프로세스를 종료하거나 `--urls "http://localhost:5300"`으로 다른 포트를 지정하세요.

---

## 요약

- ASP.NET Core는 .NET 8(LTS)/9(STS) 기반의 크로스 플랫폼·고성능 통합 웹 프레임워크입니다.
- Kestrel은 비동기 논블로킹 I/O 기반의 내장 HTTP 서버이며, 프로덕션에서는 주로 리버스 프록시 뒤에 배치합니다.
- `WebApplication.CreateBuilder(args)`는 설정, 로깅, Kestrel, DI 컨테이너를 기본 구성합니다.
- `Program.cs`는 `builder.Build()` 이전의 **서비스 등록 단계**와 이후의 **미들웨어·엔드포인트 구성 단계**로 명확히 구분됩니다.

## 연습문제

1. `dotnet new webapi -n PracticeApi`로 새 프로젝트를 만들고, `GET /api/info` 엔드포인트를 추가하여 애플리케이션 이름(`app.Environment.ApplicationName`), 환경 이름(`app.Environment.EnvironmentName`), 현재 UTC 시각을 JSON으로 반환하세요.
2. `appsettings.json`과 `appsettings.Development.json`에 각각 `"AppSettings": { "Greeting": "..." }` 값을 다르게 넣고, `app.Configuration["AppSettings:Greeting"]`을 반환하는 엔드포인트를 작성한 뒤 `Development`와 `Production` 환경에서 응답이 어떻게 달라지는지 확인하세요.
3. 환경 변수 `AppSettings__Greeting="Hello from Env"`(더블 언더스코어 `__` 사용)를 설정하고 실행하여 환경 변수가 `appsettings.{Environment}.json`보다 우선 적용되는지 검증하세요.
4. `launchSettings.json`의 포트를 변경하지 않고 명령줄 옵션 `--urls "http://localhost:5500"`으로 서버를 실행해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 미들웨어 파이프라인과 요청 처리 ▶](ch02-미들웨어파이프라인과요청처리.md)
