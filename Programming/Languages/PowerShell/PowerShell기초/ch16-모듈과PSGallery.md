# 16장. 모듈(.psm1), 매니페스트와 PSGallery

📖 [◀ 이전: 15장. 정규표현식, 문자열 파싱과 날짜/시간](ch15-정규표현식과날짜.md) | [목차](00-목차.md) | [다음: 17장. 병렬 처리(ForEach-Object -Parallel)와 Pester 테스트 ▶](ch17-병렬처리와Pester테스트.md)

---

지금까지는 하나의 `.ps1` 스크립트 파일 안에 함수와 실행 로직을 함께 작성했습니다. 하지만 자동화 도구가 커지고 팀원들과 함수를 공유하기 시작하면, 단일 스크립트 파일만으로는 유지보수와 배포가 빠르게 어려워집니다. PowerShell은 관련 함수, 변수, 별칭, 클래스를 하나의 패키지로 묶어 재사용하고 배포할 수 있는 **모듈(Module)** 체계를 제공합니다.

이번 장에서는 스크립트 모듈(`.psm1`)을 구조화하고, 매니페스트(`.psd1`)로 메타데이터와 공개 API를 선언하며, `$env:PSModulePath`와 자동 로드 원리를 이해합니다. 마지막으로 PowerShell의 공식 패키지 저장소인 **PSGallery**에서 모듈을 검색·설치·배포하는 방법을 PowerShell 7.4+ 기준의 `Microsoft.PowerShell.PSResourceGet`과 함께 살펴봅니다.

## 16.1 모듈이란 무엇인가?

PowerShell 모듈은 관련된 기능(함수, cmdlet, 변수, 별칭, 워크플로우, 클래스 등)을 논리적으로 묶은 독립적인 단위입니다. 일반 스크립트(`.ps1`)는 실행할 때마다 현재 스코프에 영향을 주거나 도트 소싱(`. .\script.ps1`)으로 수동 관리해야 하지만, 모듈은 전용 스코프와 명확한 공개 인터페이스(`Export-ModuleMember`, `FunctionsToExport`)를 가집니다.

PowerShell은 네 가지 모듈 유형을 지원합니다.

| 모듈 유형 | 확장자 | 특징 | 대표 사례 |
| :--- | :--- | :--- | :--- |
| **스크립트 모듈** | `.psm1` | PowerShell 코드로 작성된 가장 일반적인 모듈 | 사내 자동화 유틸리티, 배포 도구 |
| **바이너리 모듈** | `.dll` | C# 등 .NET 언어로 컴파일된 cmdlet 모듈 | `Microsoft.PowerShell.Management` |
| **매니페스트 모듈** | `.psd1` | 메타데이터, 버전, 의존성, 내보내기 목록을 정의하는 해시테이블 파일 | 대부분의 PSGallery 배포 모듈 |
| **동적 모듈** | (메모리) | `New-Module`로 런타임에 메모리상에서만 생성 | 테스트용 임시 모듈, 동적 DSL |

> **참고**: 실무에서는 스크립트 모듈(`.psm1`)과 매니페스트(`.psd1`)를 **함께** 구성하는 것이 표준입니다. `.psm1`은 구현을 담고, `.psd1`은 버전·호환성·의존성·공개 함수 목록을 선언합니다.

## 16.2 첫 번째 스크립트 모듈(.psm1) 만들기

단일 `.psm1` 파일에 모든 함수를 넣어도 동작하지만, 함수가 5개만 넘어가도 **공개(Public) 함수**와 **비공개(Private) 함수**를 폴더로 분리하는 구조가 훨씬 읽기 쉽습니다.

### 권장 디렉터리 구조

`ServerTools`라는 이름의 모듈을 만든다고 가정해 보겠습니다. 모듈 폴더 이름과 `.psm1`, `.psd1`의 기본 이름을 **동일하게** 맞추는 것이 핵심 규칙입니다.

```text
ServerTools/
├── ServerTools.psd1        # 모듈 매니페스트
├── ServerTools.psm1        # 모듈 진입점(로더)
├── Public/                 # 외부에 공개할 함수
│   ├── Get-ServiceSummary.ps1
│   └── Test-EndpointHealth.ps1
└── Private/                # 모듈 내부에서만 쓸 도우미 함수
    └── ConvertTo-StatusLabel.ps1
```

### Private 및 Public 함수 작성

먼저 내부에서만 사용할 도우미 함수를 `Private/ConvertTo-StatusLabel.ps1`에 작성합니다.

```powershell
# ServerTools/Private/ConvertTo-StatusLabel.ps1
function ConvertTo-StatusLabel {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [int]$StatusCode
    )

    switch ($StatusCode) {
        { $_ -ge 200 -and $_ -lt 300 } { 'Healthy'; break }
        { $_ -ge 300 -and $_ -lt 400 } { 'Redirect'; break }
        { $_ -ge 400 -and $_ -lt 500 } { 'ClientError'; break }
        default                        { 'ServerError' }
    }
}
```

다음으로 외부 사용자에게 공개할 함수 `Public/Test-EndpointHealth.ps1`을 작성합니다.

```powershell
# ServerTools/Public/Test-EndpointHealth.ps1
function Test-EndpointHealth {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [string]$Uri,

        [int]$TimeoutSec = 5
    )

    process {
        $stopwatch = [System.Diagnostics.Stopwatch]::StartNew()
        try {
            $response = Invoke-WebRequest -Uri $Uri -Method Head -TimeoutSec $TimeoutSec -ErrorAction Stop
            $code = [int]$response.StatusCode
            $status = ConvertTo-StatusLabel -StatusCode $code
        }
        catch {
            $code = if ($_.Exception.Response) { [int]$_.Exception.Response.StatusCode } else { 0 }
            $status = 'Unreachable'
        }
        finally {
            $stopwatch.Stop()
        }

        [PSCustomObject]@{
            Uri        = $Uri
            StatusCode = $code
            Status     = $status
            ElapsedMs  = $stopwatch.ElapsedMilliseconds
            CheckedAt  = Get-Date
        }
    }
}
```

`Public/Get-ServiceSummary.ps1`도 간단히 추가합니다.

```powershell
# ServerTools/Public/Get-ServiceSummary.ps1
function Get-ServiceSummary {
    [CmdletBinding()]
    param(
        [string]$Name = '*'
    )

    Get-Process -Name $Name -ErrorAction SilentlyContinue |
        Sort-Object -Property WorkingSet64 -Descending |
        Select-Object -First 5 -Property Name, Id,
            @{ Name = 'MemoryMB'; Expression = { [math]::Round($_.WorkingSet64 / 1MB, 1) } }
}
```

> **참고**: `Get-Service`는 Windows 전용이지만, `Get-Process`는 Windows·Linux·macOS 모두에서 동일하게 동작합니다. 크로스플랫폼 모듈을 설계할 때는 플랫폼 종속 cmdlet 사용 여부를 반드시 확인하세요.

### 진입점 `.psm1` 작성과 `Export-ModuleMember`

`ServerTools.psm1`에서는 `Private`와 `Public` 폴더의 `.ps1` 파일을 모두 도트 소싱으로 불러온 뒤, `Public` 폴더에 있던 함수 이름만 `Export-ModuleMember`로 외부에 공개합니다.

```powershell
# ServerTools/ServerTools.psm1
$privateFiles = @(Get-ChildItem -Path (Join-Path $PSScriptRoot 'Private/*.ps1') -ErrorAction SilentlyContinue)
$publicFiles  = @(Get-ChildItem -Path (Join-Path $PSScriptRoot 'Public/*.ps1')  -ErrorAction SilentlyContinue)

foreach ($file in ($privateFiles + $publicFiles)) {
    try {
        . $file.FullName
    }
    catch {
        Write-Error "함수 파일 로드 실패: $($file.FullName) — $($_.Exception.Message)"
        throw
    }
}

Export-ModuleMember -Function $publicFiles.BaseName
```

`Export-ModuleMember`를 명시적으로 호출하면 `ConvertTo-StatusLabel`은 모듈 내부의 `Test-EndpointHealth`에서는 자유롭게 호출할 수 있지만, 모듈 외부 사용자에게는 노출되지 않습니다. 덕분에 내부 구현을 자유롭게 리팩터링해도 외부 호출 코드가 깨지지 않습니다.

### 모듈 가져오기, 확인, 제거

```powershell
# 모듈 불러오기 (경로 지정)
Import-Module ./ServerTools/ServerTools.psm1 -Force

# 공개된 명령 목록 확인
Get-Command -Module ServerTools

# 출력 예시:
# CommandType     Name                               Version    Source
# -----------     ----                               -------    ------
# Function        Get-ServiceSummary                 0.0        ServerTools
# Function        Test-EndpointHealth                0.0        ServerTools

# 비공개 함수는 외부에서 호출할 수 없음
ConvertTo-StatusLabel -StatusCode 200
# Error: The term 'ConvertTo-StatusLabel' is not recognized...

# 현재 세션에 로드된 모듈 확인
Get-Module -Name ServerTools

# 모듈 제거
Remove-Module -Name ServerTools
```

> **팁**: 모듈 코드를 수정한 뒤에는 이미 세션에 캐시된 구버전을 덮어쓰기 위해 반드시 `Import-Module ... -Force` 옵션을 사용하세요.

## 16.3 모듈 매니페스트(.psd1) 작성과 관리

위 출력에서 `Version`이 `0.0`으로 표시된 이유는 아직 매니페스트(`.psd1`)가 없기 때문입니다. 매니페스트는 PowerShell 데이터 파일(실행 가능한 임의 코드가 아닌 해시테이블 리터럴)로, 모듈의 신분증 역할을 합니다.

### `New-ModuleManifest`로 생성하기

`New-ModuleManifest` cmdlet을 사용하면 올바른 형식과 고유 GUID가 포함된 `.psd1` 파일을 손쉽게 만들 수 있습니다.

```powershell
$manifestParams = @{
    Path              = './ServerTools/ServerTools.psd1'
    RootModule        = 'ServerTools.psm1'
    ModuleVersion     = '1.0.0'
    Author            = 'DevOps Team'
    CompanyName       = 'Example Corp'
    Description       = '서버 프로세스 요약 및 HTTP 엔드포인트 상태 점검 도구 모듈'
    PowerShellVersion = '7.0'
    FunctionsToExport = @('Get-ServiceSummary', 'Test-EndpointHealth')
    CmdletsToExport   = @()
    VariablesToExport = @()
    AliasesToExport   = @()
    Tags              = @('Monitoring', 'HealthCheck', 'Automation', 'CrossPlatform')
    ProjectUri        = 'https://github.com/example/ServerTools'
    LicenseUri        = 'https://github.com/example/ServerTools/blob/main/LICENSE'
}

New-ModuleManifest @manifestParams
```

### 주요 매니페스트 키 정리

| 키 | 설명 | 권장 사항 |
| :--- | :--- | :--- |
| `RootModule` | 모듈의 진입 파일(`.psm1` 또는 `.dll`) | 상대 경로로 지정 |
| `ModuleVersion` | 모듈 버전 (`Major.Minor.Build`) | 시맨틱 버저닝(SemVer) 준수 |
| `GUID` | 모듈 고유 식별자 | `New-ModuleManifest`로 자동 생성 후 유지 |
| `PowerShellVersion` | 최소 요구 PowerShell 버전 | `'7.0'` 또는 `'7.2'` 등 명시 |
| `RequiredModules` | 선행 로드할 의존 모듈 목록 | 필요한 모듈과 최소 버전 지정 |
| `FunctionsToExport` | 외부에 공개할 함수 이름 배열 | 와일드카드(`'*'`) 대신 **명시적 배열** 사용 |
| `CmdletsToExport` | 바이너리 cmdlet 공개 목록 | 스크립트 모듈은 `@()`로 비움 |
| `VariablesToExport` | 공개할 변수 목록 | 특별한 이유가 없으면 `@()`로 비움 |
| `AliasesToExport` | 공개할 별칭 목록 | 충돌 방지를 위해 최소화(`@()`) |
| `PrivateData.PSData` | PSGallery 메타데이터(Tags, LicenseUri 등) | 배포 시 필수 항목 점검 |

> **중요**: `FunctionsToExport = '*'`를 사용하면 PowerShell의 **모듈 자동 로드(Auto-Loading)** 성능이 떨어지고, 명령어 캐싱이 제대로 동작하지 않을 수 있습니다. 또한 PSGallery 게시 시에도 명시적인 함수 목록을 권장합니다.

### `Test-ModuleManifest`로 검증하기

작성한 매니페스트에 구문 오류나 누락된 필수 파일이 없는지 항상 검증합니다.

```powershell
Test-ModuleManifest -Path ./ServerTools/ServerTools.psd1
```

검증에 통과하면 모듈의 `ModuleType`, `Version`, `Name`, `ExportedFunctions` 정보가 담긴 `PSModuleInfo` 객체가 반환됩니다. 이제 `.psm1` 대신 폴더 경로(`./ServerTools`) 또는 `.psd1` 경로를 지정해 모듈을 가져옵니다.

```powershell
Import-Module ./ServerTools -Force
Get-Module ServerTools | Select-Object Name, Version, ModuleType, ExportedFunctions
```

```text
Name        Version ModuleType ExportedFunctions
----        ------- ---------- -----------------
ServerTools 1.0.0       Script {[Get-ServiceSummary, ...], [Test-EndpointHealth, ...]}
```

## 16.4 `$env:PSModulePath`와 자동 모듈 로드

매번 `./ServerTools`처럼 전체 경로를 입력하는 대신 `Import-Module ServerTools`라고만 입력하거나, 심지어 `Import-Module` 없이 바로 `Test-EndpointHealth`를 호출할 수 있습니다. 이를 가능하게 하는 것이 환경 변수 `$env:PSModulePath`와 **모듈 자동 로드**입니다.

### 운영체제별 기본 모듈 경로

`$env:PSModulePath`에 어떤 경로들이 등록되어 있는지 확인하려면 경로 구분자(`[System.IO.Path]::PathSeparator`)로 분리합니다.

```powershell
$env:PSModulePath -split [System.IO.Path]::PathSeparator
```

| 범위 | Windows (PowerShell 7) | Linux / macOS |
| :--- | :--- | :--- |
| **현재 사용자(CurrentUser)** | `$HOME\Documents\PowerShell\Modules` | `~/.local/share/powershell/Modules` |
| **모든 사용자(AllUsers)** | `C:\Program Files\PowerShell\Modules` | `/usr/local/share/powershell/Modules` |
| **내장 시스템 모듈** | `$PSHOME\Modules` | `$PSHOME/Modules` |

`ServerTools` 폴더 전체를 현재 사용자 모듈 경로에 복사하면, 새 PowerShell 세션을 열었을 때 별도의 `Import-Module` 없이도 `Test-EndpointHealth`를 입력하는 즉시 PowerShell이 해당 모듈을 자동으로 불러옵니다.

```powershell
# 현재 사용자 모듈 디렉터리 확인 및 배포
$userModuleRoot = ($env:PSModulePath -split [System.IO.Path]::PathSeparator)[0]
$destination = Join-Path $userModuleRoot 'ServerTools'

if (-not (Test-Path $userModuleRoot)) {
    New-Item -ItemType Directory -Path $userModuleRoot -Force | Out-Null
}

Copy-Item -Path ./ServerTools -Destination $destination -Recurse -Force

# 경로 없이 인식되는지 확인
Get-Module -ListAvailable -Name ServerTools
```

> **참고**: 자동 모듈 로드는 매니페스트(`.psd1`)의 `FunctionsToExport`에 함수 이름이 명시되어 있을 때 가장 정확하게 동작합니다.

## 16.5 PSGallery와 모듈 관리 (PSResourceGet vs PowerShellGet)

**PowerShell Gallery(PSGallery)**는 PowerShell 모듈과 스크립트가 모여 있는 공식 중앙 저장소입니다. Python의 PyPI, Node.js의 npm에 해당합니다.

PowerShell 7.4부터는 기존의 `PowerShellGet`(v2)보다 훨씬 빠르고 안정적인 **`Microsoft.PowerShell.PSResourceGet`**이 기본 탑재되었습니다. 신규 환경과 스크립트에서는 `PSResourceGet` 명령을 우선 사용하는 것이 좋습니다.

### 주요 명령 대응 표

| 작업 | PSResourceGet (PowerShell 7.4+ 권장) | PowerShellGet v2 (기존) |
| :--- | :--- | :--- |
| 모듈 검색 | `Find-PSResource` | `Find-Module` |
| 모듈 설치 | `Install-PSResource` | `Install-Module` |
| 설치된 모듈 목록 | `Get-InstalledPSResource` | `Get-InstalledModule` |
| 모듈 업데이트 | `Update-PSResource` | `Update-Module` |
| 모듈 제거 | `Uninstall-PSResource` | `Uninstall-Module` |
| 오프라인 저장 | `Save-PSResource` | `Save-Module` |
| 모듈 배포 | `Publish-PSResource` | `Publish-Module` |
| 저장소 관리 | `Get-PSResourceRepository` | `Get-PSRepository` |

### 검색, 설치, 업데이트, 제거

```powershell
# 1. 등록된 저장소 확인 및 PSGallery 신뢰 설정
Get-PSResourceRepository
Set-PSResourceRepository -Name PSGallery -Trusted

# 2. Pester 테스트 모듈 검색
Find-PSResource -Name Pester | Select-Object Name, Version, Description

# 3. 현재 사용자 범위로 설치 (관리자 권한 불필요)
Install-PSResource -Name Pester -Scope CurrentUser

# 4. 특정 버전 범위 지정 설치
Install-PSResource -Name PSScriptAnalyzer -Version '[1.21.0, 2.0.0)' -Scope CurrentUser

# 5. 설치된 모듈 확인 및 업데이트
Get-InstalledPSResource
Update-PSResource -Name Pester -Scope CurrentUser

# 6. 제거
Uninstall-PSResource -Name PSScriptAnalyzer -Version '1.22.0'
```

> **팁**: 폐쇄망(인터넷이 차단된 서버)에 모듈을 반입해야 할 때는 인터넷이 되는 PC에서 `Save-PSResource -Name Pester -Path ./offline-modules`로 내려받은 뒤, 대상 서버의 `$env:PSModulePath` 경로로 복사하면 됩니다.

### 모듈 게시(Publish)와 사내 저장소

직접 만든 모듈을 PSGallery에 공개하려면 PSGallery 계정에서 발급받은 API 키가 필요합니다.

```powershell
# 게시 전 매니페스트 최종 점검
Test-ModuleManifest -Path ./ServerTools/ServerTools.psd1

# PSGallery에 게시 (시뮬레이션은 -WhatIf 활용)
Publish-PSResource -Path ./ServerTools -Repository PSGallery -ApiKey $env:PSGALLERY_API_KEY -WhatIf
```

보안이 중요한 사내 모듈이라면 공개 PSGallery 대신 내부 NuGet 피드(Azure Artifacts, GitLab Package Registry, ProGet, 로컬 공유 폴더 등)를 저장소로 등록해 사용할 수 있습니다.

```powershell
# 로컬 디렉터리를 테스트용 비공개 저장소로 등록하는 예시
Register-PSResourceRepository -Name InternalFeed -Uri 'C:\InternalPSRepo' -Trusted
Publish-PSResource -Path ./ServerTools -Repository InternalFeed
Find-PSResource -Repository InternalFeed
```

## 16.6 모듈 작성 시 자주 하는 실수와 모범 사례

모듈을 장기간 안정적으로 운영하려면 다음 네 가지 원칙을 지켜야 합니다.

1. **모듈 내부 상태는 `$script:` 스코프로 관리합니다**: 모듈 안에서 `$global:` 변수를 쓰면 사용자의 전역 세션을 오염시킵니다. 캐시나 설정값은 `$script:Config = @{}`처럼 모듈 내부 스코프에 보관하고, 필요한 경우 별도의 `Set-*Config` / `Get-*Config` 함수로 제어하세요.
2. **PowerShell `class`를 내보낼 때는 `using module`을 기억합니다**: 일반 `Import-Module`은 함수·변수·별칭은 내보내지만, PowerShell `class` 정의는 현재 세션의 타입 시스템으로 가져오지 않습니다. 클래스가 포함된 모듈을 호출할 때는 스크립트 최상단에 `using module ./MyModule/MyModule.psd1`을 사용합니다.
3. **`#Requires` 지시문으로 실행 전제를 명시합니다**: 스크립트나 `.psm1` 상단에 `#Requires -Version 7.0`이나 `#Requires -Modules @{ ModuleName = 'Pester'; ModuleVersion = '5.0.0' }`을 적어 두면 환경이 맞지 않을 때 모호한 오류 대신 명확한 안내와 함께 즉시 중단됩니다.
4. **불필요한 콘솔 출력을 피하고 객체를 반환합니다**: 모듈 함수 안에서 `Write-Host`로 예쁜 텍스트를 찍으면 파이프라인 재사용이 불가능해집니다. 결과는 항상 `[PSCustomObject]`로 반환하고, 진행 메시지는 `Write-Verbose`로 남기세요.

```powershell
# 모범 사례 예시: 모듈 내부 상태 캡슐화
$script:DefaultTimeoutSec = 5

function Set-ServerToolsConfig {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateRange(1, 300)]
        [int]$DefaultTimeoutSec
    )

    $script:DefaultTimeoutSec = $DefaultTimeoutSec
    Write-Verbose "기본 타임아웃이 ${DefaultTimeoutSec}초로 변경되었습니다."
}
```

## 요약

- 모듈은 관련 함수와 리소스를 재사용·배포 가능한 단위로 묶는 PowerShell의 핵심 구조이며, 실무에서는 **`.psm1` + `.psd1` + `Public/` + `Private/`** 구조를 권장합니다.
- `Export-ModuleMember`와 매니페스트의 `FunctionsToExport`를 명시적으로 지정하면 내부 함수를 은닉하고 자동 모듈 로드 성능을 높일 수 있습니다.
- `New-ModuleManifest`로 매니페스트를 만들고 `Test-ModuleManifest`로 항상 유효성을 검증합니다.
- `$env:PSModulePath` 아래에 모듈 폴더를 배치하면 별도의 `Import-Module` 없이도 자동 로드됩니다.
- PowerShell 7.4+ 환경에서는 `Microsoft.PowerShell.PSResourceGet`(`Find-PSResource`, `Install-PSResource`, `Update-PSResource`, `Publish-PSResource`)을 사용해 PSGallery 및 사내 저장소를 관리합니다.

## 연습문제

1. `TextUtils`라는 이름의 모듈 폴더를 만들고, `Public/`에 `ConvertTo-TitleCase.ps1`을, `Private/`에 `Assert-NotBlank.ps1`을 작성해 `.psm1`에서 `Export-ModuleMember`로 공개 함수만 노출되도록 구성하세요.
2. `New-ModuleManifest`를 사용해 `TextUtils.psd1`을 생성하되, `ModuleVersion = '0.1.0'`, `PowerShellVersion = '7.0'`, 명시적 `FunctionsToExport`를 설정하고 `Test-ModuleManifest`로 검증하세요.
3. `$env:PSModulePath`의 현재 사용자 경로를 조회하고, `TextUtils` 모듈을 해당 경로에 복사한 뒤 새 `pwsh` 세션에서 `Import-Module` 없이 `ConvertTo-TitleCase`가 자동 로드되는지 확인하세요.
4. `Find-PSResource`로 PSGallery에서 `PSScriptAnalyzer` 모듈의 최신 버전을 조회하고, `-Scope CurrentUser` 옵션으로 설치한 뒤 `Get-InstalledPSResource`로 설치 정보를 확인해 보세요.
5. `ServerTools` 모듈에 `$script:` 변수를 이용한 기본 설정(`DefaultTimeoutSec`)과 이를 조회·변경하는 `Get-ServerToolsConfig` / `Set-ServerToolsConfig` 함수를 추가하고, `Test-EndpointHealth`가 해당 기본값을 사용하도록 수정해 보세요.

---

📖 [◀ 이전: 15장. 정규표현식, 문자열 파싱과 날짜/시간](ch15-정규표현식과날짜.md) | [목차](00-목차.md) | [다음: 17장. 병렬 처리(ForEach-Object -Parallel)와 Pester 테스트 ▶](ch17-병렬처리와Pester테스트.md)
