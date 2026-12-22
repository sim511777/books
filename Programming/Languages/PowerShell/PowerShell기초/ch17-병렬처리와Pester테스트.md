# 17장. 병렬 처리(ForEach-Object -Parallel)와 Pester 테스트

📖 [◀ 이전: 16장. 모듈(.psm1), 매니페스트와 PSGallery](ch16-모듈과PSGallery.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 서버 상태 점검·리포트 자동화 도구 ▶](ch18-실전프로젝트상태점검도구.md)

---

수십 대의 서버에 HTTP 상태 점검을 보내거나 수백 개의 파일을 분석할 때, 한 번에 하나씩 순차 처리하면 대부분의 시간을 네트워크·디스크 응답 대기로 허비하게 됩니다. PowerShell 7은 별도의 복잡한 스레드 코드 없이 파이프라인 문법 그대로 병렬 실행할 수 있는 `ForEach-Object -Parallel`을 기본 제공합니다.

한편, 작성한 자동화 모듈이 실제 운영 서버를 건드리기 전에 의도한 대로 동작하는지 자동으로 검증하는 체계도 필수적입니다. 이번 장에서는 PowerShell의 병렬 처리 메커니즘과 주의할 스코프 규칙을 익히고, 표준 테스트 프레임워크인 **Pester 5**로 외부 의존성을 격리한 단위 테스트를 작성하는 방법을 배웁니다.

## 17.1 순차 실행의 한계와 `ForEach-Object -Parallel`

PowerShell 7부터 `ForEach-Object` cmdlet에 `-Parallel` 매개변수가 추가되었습니다. 내부적으로 각 입력 항목을 별도의 **PowerShell Runspace(경량 스레드 실행 환경)**에 할당해 동시에 실행합니다.

### 기본 문법과 `-ThrottleLimit`

```powershell
# 10개 작업을 순차 실행하면 약 10초 소요
$sequentialTime = Measure-Command {
    1..10 | ForEach-Object {
        Start-Sleep -Seconds 1
        "작업 $_ 완료"
    }
}

# -Parallel (ThrottleLimit 5)로 실행하면 약 2초 소요
$parallelTime = Measure-Command {
    1..10 | ForEach-Object -Parallel {
        Start-Sleep -Seconds 1
        "작업 $_ 완료 (Runspace $([System.Management.Automation.Runspaces.Runspace]::DefaultRunspace.Id))"
    } -ThrottleLimit 5
}

[PSCustomObject]@{
    SequentialSec = [math]::Round($sequentialTime.TotalSeconds, 2)
    ParallelSec   = [math]::Round($parallelTime.TotalSeconds, 2)
}
```

실행 결과 예시입니다.

```text
SequentialSec ParallelSec
------------- -----------
        10.12        2.15
```

- **`-ThrottleLimit`**: 동시에 실행할 최대 Runspace 개수입니다. 기본값은 `5`입니다. 무조건 크게 잡으면 메모리와 스레드 전환 오버헤드가 늘어나 오히려 느려지거나 대상 서버에 과부하를 줄 수 있으므로, I/O 대기 작업 기준으로 `5`~`20` 사이에서 조정하는 것이 일반적입니다.
- **`-TimeoutSeconds`**: 지정한 초가 지나도록 작업이 끝나지 않으면 해당 작업을 강제 중단하고 오류를 발생시킵니다.
- **출력 순서**: 병렬 작업은 먼저 끝나는 항목부터 파이프라인으로 결과를 내보내므로, 입력 순서가 보장되지 않습니다. 순서가 중요하면 결과 객체에 `Index`나 `Name`을 포함시킨 뒤 파이프라인 끝에서 `Sort-Object`로 정렬하세요.

## 17.2 병렬 블록의 스코프 격리와 `$using:`

`ForEach-Object -Parallel`을 처음 쓸 때 가장 많이 겪는 버그는 외부 변수가 `null`로 보이거나 외부 함수가 인식되지 않는 현상입니다. 병렬 블록은 호출한 메인 세션이 아니라 **독립된 Runspace**에서 실행되기 때문입니다.

### `$using:`으로 외부 변수 전달하기

부모 스코프의 읽기 전용 값을 병렬 블록 안으로 가져올 때는 변수 이름 앞에 `$using:` 수식어를 붙입니다.

```powershell
$timeoutSec = 5
$userAgent  = 'ServerMonitor/1.0'
$targets    = @(
    'https://www.microsoft.com'
    'https://github.com'
    'https://learn.microsoft.com'
)

$results = $targets | ForEach-Object -Parallel {
    $uri = $_
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    try {
        $res = Invoke-WebRequest -Uri $uri -Method Head `
            -TimeoutSec $using:timeoutSec `
            -UserAgent $using:userAgent `
            -ErrorAction Stop
        $code = [int]$res.StatusCode
        $ok = $true
    }
    catch {
        $code = 0
        $ok = $false
    }
    finally {
        $sw.Stop()
    }

    [PSCustomObject]@{
        Uri        = $uri
        IsHealthy  = $ok
        StatusCode = $code
        ElapsedMs  = $sw.ElapsedMilliseconds
    }
} -ThrottleLimit 5

$results | Format-Table -AutoSize
```

> **주의**: `$using:` 변수는 **값 전달(복사) 개념**이며, 병렬 블록 안에서 `$using:count++`처럼 직접 수정할 수 없습니다. 결과를 모을 때는 위 예제처럼 병렬 블록 내부에서 객체를 출력(반환)하여 `$results = ...`로 파이프라인에서 수집하는 것이 가장 안전하고 PowerShell다운 방법입니다.

### 스레드 안전 컬렉션이 필요한 경우

파이프라인 출력 대신 여러 Runspace가 공유 컬렉션에 직접 추가해야 할 때는 일반 배열(`@()`)이나 `ArrayList`가 아니라 `System.Collections.Concurrent` 네임스페이스의 스레드 안전 컬렉션을 사용해야 합니다.

```powershell
$errors = [System.Collections.Concurrent.ConcurrentBag[string]]::new()

1..10 | ForEach-Object -Parallel {
    $bag = $using:errors
    if ($_ % 3 -eq 0) {
        $bag.Add("항목 $_ 처리 중 경고 발생")
    }
} -ThrottleLimit 4

$errors
```

### 병렬 블록에서 사용자 정의 함수·모듈 사용하기

부모 스코프에 정의한 일반 `function`은 병렬 Runspace로 자동 복사되지 않습니다. 두 가지 방법으로 해결할 수 있습니다.

1. **모듈로 만들어 내부에서 `Import-Module` 호출하기 (권장)**: 16장에서 만든 것처럼 함수를 `.psm1`/`.psd1` 모듈에 담아 두고 병렬 블록 안에서 가져옵니다.
2. **함수 정의를 문자열로 넘겨 정의하기**: 아주 작은 스크립트에서만 제한적으로 사용합니다.

```powershell
$funcDef = ${function:ConvertTo-StatusLabel}.ToString()

@(200, 301, 404, 503) | ForEach-Object -Parallel {
    ${function:ConvertTo-StatusLabel} = $using:funcDef
    [PSCustomObject]@{
        Code  = $_
        Label = ConvertTo-StatusLabel -StatusCode $_
    }
}
```

### `-AsJob`으로 백그라운드 실행하기

`-AsJob`을 붙이면 병렬 처리 자체가 백그라운드 Job 객체로 반환되어, 메인 셸을 차단하지 않고 다른 작업을 이어 갈 수 있습니다.

```powershell
$job = 1..6 | ForEach-Object -Parallel {
    Start-Sleep -Seconds 2
    "결과 $_"
} -ThrottleLimit 3 -AsJob

$job | Receive-Job -Wait -AutoRemoveJob
```

## 17.3 병렬 처리를 써야 할 때와 피해야 할 때

Runspace를 생성하고 직렬화하는 데도 비용이 듭니다. 모든 반복문을 무조건 `-Parallel`로 바꾸면 오히려 느려질 수 있습니다.

| 작업 유형 | `-Parallel` 적합 여부 | 이유 |
| :--- | :--- | :--- |
| 여러 서버에 HTTP/TCP/Ping 상태 점검 | **매우 적합** | 네트워크 대기 시간이 길어 병렬화 효과가 큼 |
| 대량 로그 파일 압축·해시 계산·외부 CLI 호출 | **적합** | 파일 I/O 또는 별도 프로세스 대기 비중이 큼 |
| 수만 개의 작은 문자열 변환·단순 사칙연산 | **부적합** | Runspace 생성 오버헤드가 계산 시간보다 훨씬 큼 |
| 동일 파일에 여러 작업이 동시에 덮어쓰기 | **부적합** | 경쟁 상태(Race Condition)와 파일 잠금 충돌 발생 |

> **팁**: 1만 개 숫자의 제곱을 구하는 같은 가벼운 작업은 일반 `foreach ($x in $list)` 루프가 `ForEach-Object -Parallel`보다 수십 배 빠릅니다. 병렬 처리는 **작업 하나의 실행 시간이 수십 밀리초 이상**인 I/O 바운드 작업에 집중해서 적용하세요.

## 17.4 Pester 5로 시작하는 PowerShell 단위 테스트

**Pester**는 PowerShell 생태계의 사실상 표준 테스트 프레임워크입니다. Windows에는 오래된 Pester 3.4가 기본 설치되어 있는 경우가 많으므로, PowerShell 7에서는 반드시 **Pester 5**를 설치해 사용해야 합니다.

```powershell
Install-PSResource -Name Pester -Scope CurrentUser -Force
Get-Module -ListAvailable Pester | Select-Object Name, Version
```

### 테스트 파일 규칙과 기본 구조

Pester 테스트 파일은 테스트 대상 파일 이름 뒤에 `.Tests.ps1`을 붙이는 것이 관례입니다.

```text
ServerTools/
├── Public/
│   └── Test-EndpointHealth.ps1
├── Private/
│   └── ConvertTo-StatusLabel.ps1
└── Tests/
    ├── ConvertTo-StatusLabel.Tests.ps1
    └── Test-EndpointHealth.Tests.ps1
```

Pester 5의 계층 구조는 `Describe`(테스트 그룹) → `Context`(상황·조건) → `It`(개별 테스트 케이스)입니다.

```powershell
# Tests/ConvertTo-StatusLabel.Tests.ps1
BeforeAll {
    # 테스트 대상 파일 도트 소싱 (Discovery가 아닌 Run 단계에서 실행)
    $privatePath = Join-Path $PSScriptRoot '../Private/ConvertTo-StatusLabel.ps1'
    . $privatePath
}

Describe 'ConvertTo-StatusLabel' {
    Context '정상 및 리다이렉션 상태 코드' {
        It '200번대 상태 코드(<Code>)는 <Expected>를 반환한다' -TestCases @(
            @{ Code = 200; Expected = 'Healthy' }
            @{ Code = 201; Expected = 'Healthy' }
            @{ Code = 204; Expected = 'Healthy' }
            @{ Code = 301; Expected = 'Redirect' }
            @{ Code = 302; Expected = 'Redirect' }
        ) {
            param($Code, $Expected)
            ConvertTo-StatusLabel -StatusCode $Code | Should -Be $Expected
        }
    }

    Context '오류 상태 코드' {
        It '404는 ClientError를 반환한다' {
            ConvertTo-StatusLabel -StatusCode 404 | Should -Be 'ClientError'
        }

        It '500과 503은 ServerError를 반환한다' {
            ConvertTo-StatusLabel -StatusCode 500 | Should -Be 'ServerError'
            ConvertTo-StatusLabel -StatusCode 503 | Should -Be 'ServerError'
        }
    }
}
```

> **중요 (Pester 5 실행 2단계)**: Pester 5는 테스트 파일을 **Discovery(탐색)** 단계와 **Run(실행)** 단계로 나누어 처리합니다. 따라서 변수 초기화나 `. ./file.ps1` 도트 소싱 같은 실행 코드는 반드시 **`BeforeAll` 또는 `BeforeEach` 블록 안**에 넣어야 합니다. `Describe` 밖에 그냥 두면 Discovery 단계에서 실행되어 예상과 다르게 동작하거나 오류를 일으킵니다.

### 라이프사이클 블록 실행 순서

| 블록 | 실행 시점 | 주요 용도 |
| :--- | :--- | :--- |
| `BeforeAll` | `Describe`/`Context` 시작 시 **1회** | 모듈·스크립트 로드, 공통 테스트 픽스처 생성 |
| `BeforeEach` | 각 `It` 실행 **직전마다** | 테스트별 깨끗한 상태·Mock 초기화 |
| `AfterEach` | 각 `It` 실행 **직후마다** | 테스트별 임시 리소스 정리 |
| `AfterAll` | `Describe`/`Context` 종료 시 **1회** | 모듈 제거, 전체 테스트 환경 정리 |

## 17.5 `Should` 단언문과 `Mock`으로 외부 의존성 격리하기

### 주요 `Should` 연산자

| 연산자 | 설명 | 예시 |
| :--- | :--- | :--- |
| `-Be` | 대소문자 무시 동등 비교 | `$res.Status \| Should -Be 'Healthy'` |
| `-BeExactly` | 대소문자 구분 동등 비교 | `'PowerShell' \| Should -BeExactly 'PowerShell'` |
| `-BeNullOrEmpty` | `$null` 또는 빈 문자열·배열 | `$err \| Should -BeNullOrEmpty` |
| `-BeGreaterThan` | 초과 비교 | `$res.ElapsedMs \| Should -BeGreaterThan -1` |
| `-Match` | 정규표현식 일치 | `$msg \| Should -Match '^OK:'` |
| `-HaveCount` | 컬렉션 원소 개수 확인 | `$items \| Should -HaveCount 3` |
| `-Contain` | 배열에 특정 값 포함 여부 | `$names \| Should -Contain 'api'` |
| `-Throw` | 예외 발생 확인 | `{ Get-Item 'Z:\nope' -ErrorAction Stop } \| Should -Throw` |
| `-Not` | 조건 부정 | `$res.Status \| Should -Not -Be 'Unreachable'` |

### `Mock`으로 네트워크 호출 격리하기

단위 테스트는 **실제 인터넷이 끊긴 환경에서도 빠르고 결정론적으로** 통과해야 합니다. `Mock`을 사용하면 `Invoke-WebRequest` 같은 외부 cmdlet을 가짜 응답으로 교체할 수 있습니다.

```powershell
# Tests/Test-EndpointHealth.Tests.ps1
BeforeAll {
    . (Join-Path $PSScriptRoot '../Private/ConvertTo-StatusLabel.ps1')
    . (Join-Path $PSScriptRoot '../Public/Test-EndpointHealth.ps1')
}

Describe 'Test-EndpointHealth' {
    It '200 OK 응답을 받으면 Healthy 객체를 반환한다' {
        Mock Invoke-WebRequest {
            [PSCustomObject]@{ StatusCode = 200 }
        } -ParameterFilter { $Uri -eq 'https://healthy.example.com' }

        $result = Test-EndpointHealth -Uri 'https://healthy.example.com'

        $result.Uri | Should -Be 'https://healthy.example.com'
        $result.StatusCode | Should -Be 200
        $result.Status | Should -Be 'Healthy'
        $result.ElapsedMs | Should -BeGreaterOrEqual 0
        Should -Invoke Invoke-WebRequest -Times 1 -Exactly
    }

    It '요청 중 예외가 발생하면 Unreachable을 반환한다' {
        Mock Invoke-WebRequest {
            throw [System.Net.Http.HttpRequestException]::new('Connection refused')
        }

        $result = Test-EndpointHealth -Uri 'https://down.example.com'

        $result.StatusCode | Should -Be 0
        $result.Status | Should -Be 'Unreachable'
    }

    It '파이프라인으로 여러 URI를 전달해 처리한다' {
        Mock Invoke-WebRequest {
            [PSCustomObject]@{ StatusCode = 200 }
        }

        $results = @('https://a.example.com', 'https://b.example.com') | Test-EndpointHealth

        $results | Should -HaveCount 2
        Should -Invoke Invoke-WebRequest -Times 2 -Exactly
    }
}
```

### `TestDrive:`로 파일 시스템 테스트 격리하기

파일을 읽고 쓰는 함수를 테스트할 때는 실제 폴더 대신 Pester가 자동으로 만들고 지워 주는 가상 임시 드라이브 `TestDrive:`를 사용하세요.

```powershell
Describe '파일 저장 테스트' {
    It 'JSON 리포트 파일을 정상적으로 기록한다' {
        $path = Join-Path $TestDrive 'report.json'
        @{ Host = 'web-01'; Status = 'Healthy' } | ConvertTo-Json | Set-Content -Path $path

        $path | Should -Exist
        $loaded = Get-Content -Path $path -Raw | ConvertFrom-Json
        $loaded.Host | Should -Be 'web-01'
    }
}
```

### 테스트 실행 및 CI/CD 연동

```powershell
# 상세 결과 출력
Invoke-Pester -Path ./ServerTools/Tests -Output Detailed

# CI/CD 파이프라인용 (실패 시 종료 코드 1 반환, XML 리포트 생성)
$config = New-PesterConfiguration
$config.Run.Path = './ServerTools/Tests'
$config.Run.Exit = $true
$config.Output.Verbosity = 'Detailed'
$config.TestResult.Enabled = $true
$config.TestResult.OutputFormat = 'JUnitXml'
$config.TestResult.OutputPath = './test-results.xml'

Invoke-Pester -Configuration $config
```

```text
Starting discovery in 2 files.
Discovery found 10 tests in 42ms.
Running tests.
[+] ConvertTo-StatusLabel.Tests.ps1 120ms (7 passed, 0 failed)
[+] Test-EndpointHealth.Tests.ps1 95ms (3 passed, 0 failed)
Tests completed in 215ms
Tests Passed: 10, Failed: 0, Skipped: 0, NotRun: 0
```

## 요약

- `ForEach-Object -Parallel`은 PowerShell 7에서 Runspace 기반으로 작업을 병렬 실행하며, I/O 대기 시간이 긴 작업에서 큰 성능 향상을 제공합니다.
- 병렬 블록은 스코프가 격리되어 있으므로 외부 변수는 `$using:`으로 참조하고, 사용자 함수는 모듈로 가져오며, 공유 컬렉션은 `ConcurrentBag<T>` 같은 스레드 안전 타입을 사용합니다.
- `-ThrottleLimit`과 `-TimeoutSeconds`로 동시성과 지연 시간을 적절히 제어하고, 가벼운 연산에는 일반 `foreach` 루프를 유지합니다.
- **Pester 5**에서는 `Describe`/`Context`/`It` 구조와 함께 실행 코드를 반드시 `BeforeAll`/`BeforeEach` 안에 배치합니다.
- `Should` 단언문, `Mock`/`Should -Invoke`, `TestDrive:`를 활용하면 네트워크나 실제 파일 시스템을 건드리지 않는 빠르고 안정적인 단위 테스트를 작성할 수 있습니다.

## 연습문제

1. 5개의 공개 웹사이트 URL 목록을 순차 `ForEach-Object`와 `ForEach-Object -Parallel -ThrottleLimit 5`로 각각 `Invoke-WebRequest -Method Head` 요청하고, `Measure-Command`로 소요 시간을 비교해 보세요.
2. 병렬 블록 내부에서 `$using:` 변수를 수정하려고 시도했을 때 어떤 오류가 발생하는지 확인하고, 결과를 파이프라인 출력으로 수집하는 방식으로 수정하세요.
3. 10개의 항목 중 짝수만 별도의 `ConcurrentBag[int]`에 담는 `ForEach-Object -Parallel` 코드를 작성하고, 최종적으로 `Sort-Object`로 정렬해 출력하세요.
4. Pester 5로 `ConvertTo-StatusLabel`의 경계값(199, 200, 299, 300, 399, 400, 499, 500)을 `-TestCases`를 활용해 한 번에 검증하는 테스트를 작성하세요.
5. `TestDrive:`를 사용하여 CSV 파일에 서버 목록을 생성하고, 이를 읽어 `[PSCustomObject]` 배열로 반환하는 함수를 테스트하는 Pester 테스트 파일을 작성하세요.

---

📖 [◀ 이전: 16장. 모듈(.psm1), 매니페스트와 PSGallery](ch16-모듈과PSGallery.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 서버 상태 점검·리포트 자동화 도구 ▶](ch18-실전프로젝트상태점검도구.md)
