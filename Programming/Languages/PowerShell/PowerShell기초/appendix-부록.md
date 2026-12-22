# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 서버 상태 점검·리포트 자동화 도구](ch18-실전프로젝트상태점검도구.md) | [목차](00-목차.md)

---

이 부록은 실무에서 PowerShell 7을 사용할 때 빠르게 찾아볼 수 있도록 **핵심 치트시트**, **Bash ↔ PowerShell 대응표**, **자동 변수 요약**, **공식 참고 자료**를 한곳에 정리했습니다.

## A. PowerShell 7 치트시트

### A.1 도움말과 객체 탐색

```powershell
# 명령어 검색 및 도움말
Get-Command *Process*
Get-Help Get-ChildItem -Full
Get-Help Invoke-RestMethod -Examples
Update-Help

# 파이프라인으로 넘어오는 객체의 타입·속성·메서드 확인
Get-Process | Get-Member
Get-Date | Select-Object *
```

### A.2 핵심 파이프라인 cmdlet

```powershell
# 필터링 (Where-Object)
Get-ChildItem -File | Where-Object { $_.Length -gt 1MB }
Get-Process | Where-Object CPU -gt 10

# 속성 선택 및 계산된 속성 (Select-Object)
Get-Process | Select-Object -First 5 -Property Name, Id,
    @{ Name = 'MemoryMB'; Expression = { [math]::Round($_.WorkingSet64 / 1MB, 1) } }

# 정렬 / 그룹화 / 집계
Get-ChildItem -File | Sort-Object Length -Descending
Get-ChildItem -File | Group-Object Extension -NoElement
Get-ChildItem -File | Measure-Object -Property Length -Sum -Average -Maximum

# 반복 처리 (ForEach-Object) 및 병렬 처리
1..5 | ForEach-Object { $_ * 10 }
$urls | ForEach-Object -Parallel { Invoke-WebRequest $_ -Method Head } -ThrottleLimit 5
```

### A.3 자료형, 컬렉션과 객체 생성

```powershell
# 문자열 보간 및 Here-String
$name = 'PowerShell'
"Hello, $name! 1 + 2 = $(1 + 2)"
$text = @'
리터럴 Here-String ($name 이 치환되지 않음)
'@

# 배열 / 제네릭 리스트 / 해시테이블 / 정렬된 해시테이블
$arr  = @(1, 2, 3)
$list = [System.Collections.Generic.List[string]]::new()
$list.Add('alpha')
$hash = @{ Host = 'web-01'; Port = 443 }
$ord  = [ordered]@{ First = 1; Second = 2 }

# [PSCustomObject] 생성
$server = [PSCustomObject]@{
    Name   = 'web-01'
    Status = 'Healthy'
    CpuPct = 18.4
}
```

### A.4 연산자와 흐름 제어

```powershell
# 비교 연산자 (기본 대소문자 무시, 앞에 c를 붙이면 구분: -ceq, -clike, -cmatch)
$x -eq 10; $x -ne 10; $x -gt 5; $x -ge 5; $x -lt 20; $x -le 20
$str -like 'PS*'; $str -match '^v\d+\.\d+'
$arr -contains 'a'; 'a' -in $arr
$obj -is [string]; $null -eq $x   # $null은 항상 왼쪽에 배치

# 삼항 연산자 / Null 병합 / Null 조건부 (PowerShell 7+)
$label = ($score -ge 60) ? 'Pass' : 'Fail'
$hostName = $env:APP_HOST ?? 'localhost'
$env:APP_PORT ??= '8080'

# switch (배열·와일드카드·정규표현식 지원)
switch -Regex ($status) {
    '^2\d{2}$' { 'OK'; break }
    '^4\d{2}$' { 'ClientError'; break }
    default    { 'Other' }
}
```

### A.5 고급 함수와 에러 처리

```powershell
function Invoke-Example {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory, ValueFromPipeline, ValueFromPipelineByPropertyName)]
        [ValidateNotNullOrEmpty()]
        [string]$Name,

        [ValidateSet('Json', 'Csv')]
        [string]$Format = 'Json'
    )

    begin   { $items = [System.Collections.Generic.List[string]]::new() }
    process {
        if ($PSCmdlet.ShouldProcess($Name, '항목 추가')) {
            $items.Add($Name)
        }
    }
    end     { $items }
}

# 에러 처리
try {
    Get-Item -Path './missing.txt' -ErrorAction Stop
}
catch [System.Management.Automation.ItemNotFoundException] {
    Write-Warning "파일이 없습니다: $($_.Exception.Message)"
}
catch {
    Write-Error "예상치 못한 오류: $_"
}
finally {
    Write-Verbose '정리 작업 완료'
}
```

### A.6 파일, 데이터 포맷과 REST API

```powershell
# 파일 읽기/쓰기
Get-Content -Path ./app.log -Tail 20
Get-Content -Path ./config.json -Raw | ConvertFrom-Json
$data | ConvertTo-Json -Depth 5 | Set-Content -Path ./out.json -Encoding utf8
Import-Csv ./users.csv | Where-Object Active -eq 'True' | Export-Csv ./active.csv -NoTypeInformation

# REST API 호출
$headers = @{ Authorization = "Bearer $env:API_TOKEN" }
$resp = Invoke-RestMethod -Uri 'https://api.github.com/repos/PowerShell/PowerShell' -Headers $headers
```

### A.7 모듈, PSResourceGet과 Pester

```powershell
# 모듈
New-ModuleManifest -Path ./MyMod/MyMod.psd1 -RootModule 'MyMod.psm1' -ModuleVersion '1.0.0'
Test-ModuleManifest -Path ./MyMod/MyMod.psd1
Import-Module ./MyMod -Force

# PSGallery (PowerShell 7.4+ PSResourceGet)
Find-PSResource -Name Pester
Install-PSResource -Name Pester -Scope CurrentUser
Update-PSResource -Name Pester -Scope CurrentUser

# Pester 테스트 실행
Invoke-Pester -Path ./Tests -Output Detailed
```

## B. Bash ↔ PowerShell 대응표

PowerShell은 **텍스트 스트림** 대신 **.NET 객체**를 파이프라인으로 전달한다는 점을 기억하면 아래 대응표를 쉽게 이해할 수 있습니다.

### B.1 파일 및 디렉터리 작업

| 작업 | Bash | PowerShell 7 |
| :--- | :--- | :--- |
| 현재 경로 | `pwd` | `Get-Location` |
| 경로 이동 | `cd /tmp` | `Set-Location /tmp` |
| 목록 보기 | `ls -la` | `Get-ChildItem -Force` |
| 재귀 검색 | `find . -name "*.log"` | `Get-ChildItem -Recurse -Filter *.log` |
| 파일 생성 | `touch a.txt` | `New-Item -ItemType File a.txt` |
| 디렉터리 생성 | `mkdir -p a/b/c` | `New-Item -ItemType Directory -Path a/b/c -Force` |
| 복사 / 이동 / 삭제 | `cp -r`, `mv`, `rm -rf` | `Copy-Item -Recurse`, `Move-Item`, `Remove-Item -Recurse -Force` |
| 파일 전체 출력 | `cat file.txt` | `Get-Content -Raw file.txt` |
| 앞 / 뒤 N줄 | `head -n 10` / `tail -n 10` | `Get-Content -TotalCount 10` / `Get-Content -Tail 10` |
| 실시간 로그 추적 | `tail -f app.log` | `Get-Content app.log -Wait -Tail 20` |

### B.2 텍스트 검색, 필터링 및 파이프라인

| 작업 | Bash | PowerShell 7 |
| :--- | :--- | :--- |
| 문자열 검색 | `grep -rn "ERROR" .` | `Select-String -Path .\* -Pattern 'ERROR'` |
| 줄 / 단어 수 | `wc -l file.txt` | `(Get-Content file.txt).Count` / `Measure-Object -Line` |
| 정렬 / 중복 제거 | `sort \| uniq` | `Sort-Object -Unique` |
| 필드 추출 | `awk '{print $1}'` | `ForEach-Object { ($_ -split '\s+')[0] }` (또는 객체 속성 `Select-Object`) |
| 문자열 치환 | `sed 's/foo/bar/g'` | `-replace 'foo', 'bar'` |
| JSON 파싱 | `jq '.items[].name'` | `(Get-Content data.json -Raw \| ConvertFrom-Json).items.name` |
| 조건 필터 | `grep ...` | `Where-Object { ... }` |

### B.3 시스템, 프로세스 및 네트워크

| 작업 | Bash | PowerShell 7 |
| :--- | :--- | :--- |
| 프로세스 목록 | `ps aux` | `Get-Process` |
| 프로세스 종료 | `kill -9 PID` | `Stop-Process -Id PID -Force` |
| 환경 변수 조회 | `echo $PATH` / `env` | `$env:PATH` / `Get-ChildItem Env:` |
| 환경 변수 설정 | `export FOO=bar` | `$env:FOO = 'bar'` |
| 명령 위치 확인 | `which git` | `Get-Command git` |
| HTTP 요청 | `curl -s URL` | `Invoke-RestMethod URL` / `Invoke-WebRequest URL` |
| 핑 테스트 | `ping -c 4 host` | `Test-Connection -TargetName host -Count 4` |

### B.4 스크립팅 문법

| 항목 | Bash | PowerShell 7 |
| :--- | :--- | :--- |
| 주석 | `# comment` | `# comment` / `<# 블록 주석 #>` |
| 변수 대입 | `name="Alice"` (공백 금지) | `$name = 'Alice'` (공백 허용) |
| 명령 성공 여부 | `$?` (`0`이 성공) | `$?` (`$true`가 성공) |
| 외부 명령 종료 코드 | `$?` | `$LASTEXITCODE` |
| 조건문 | `if [ ... ]; then ... fi` | `if (...) { ... } elseif (...) { ... } else { ... }` |
| 반복문 | `for x in ...; do ... done` | `foreach ($x in ...) { ... }` |
| stderr 리다이렉션 | `cmd 2>&1` | `cmd 2>&1` |
| 출력 버리기 | `cmd > /dev/null` | `cmd \| Out-Null` 또는 `$null = cmd` |
| 명령 체이닝 | `cmd1 && cmd2 \|\| cmd3` | `cmd1 && cmd2 \|\| cmd3` (PowerShell 7+) |
| 문자열 이어붙이기 | `"$a$b"` | `"$a$b"` 또는 `$a + $b` |

## C. 자동 변수(Automatic Variables) 요약

PowerShell이 상태를 관리하기 위해 자동으로 생성·갱신하는 변수입니다. 대부분 읽기 전용이므로 직접 값을 덮어쓰지 않도록 주의하세요.

| 자동 변수 | 설명 |
| :--- | :--- |
| `$_` (별칭 `$PSItem`) | 파이프라인, `Where-Object`, `ForEach-Object`, `switch`의 현재 객체 |
| `$true`, `$false`, `$null` | 불리언 참·거짓, 빈(null) 값 상수 |
| `$?` | 직전 명령의 성공 여부(`$true` / `$false`) |
| `$LASTEXITCODE` | 직전 외부 네이티브 명령(`git`, `curl` 등)의 종료 코드 |
| `$Error` | 현재 세션에서 발생한 오류 객체 배열 (`$Error[0]`이 가장 최근 오류) |
| `$ErrorActionPreference` | 비종료 오류의 기본 처리 정책(`Continue`, `Stop`, `SilentlyContinue` 등) |
| `$PSVersionTable` | PowerShell 버전, 에디션(`Core`), 플랫폼 정보 해시테이블 |
| `$PSScriptRoot` | 현재 실행 중인 스크립트(`.ps1`) 또는 모듈(`.psm1`)이 위치한 디렉터리 경로 |
| `$PSCommandPath` | 현재 실행 중인 스크립트 파일의 전체 경로 |
| `$MyInvocation` | 현재 스크립트·함수의 호출 정보(이름, 경로, 인자 등) |
| `$PSBoundParameters` | 함수에 명시적으로 전달된 매개변수 이름·값의 딕셔너리 |
| `$args` | 명명된 매개변수에 바인딩되지 않은 추가 인자 배열 |
| `$Matches` | `-match` 연산자 성공 시 정규표현식 캡처 그룹이 저장되는 해시테이블 |
| `$IsWindows`, `$IsLinux`, `$IsMacOS` | 현재 실행 중인 운영체제를 판별하는 불리언 값(PowerShell 6+) |
| `$HOME`, `$PWD` | 현재 사용자의 홈 디렉터리, 현재 작업 디렉터리 |
| `$foreach`, `$switch` | 현재 반복문(`foreach`, `switch`)의 열거자(Enumerator) 객체 |
| `$env:<이름>` | 운영체제 환경 변수 (`$env:PATH`, `$env:PSModulePath` 등) |

## D. 참고 자료

### 공식 문서 및 프로젝트

- **Microsoft Learn — PowerShell 문서**: `https://learn.microsoft.com/ko-kr/powershell/`
- **PowerShell 공식 GitHub 저장소**: `https://github.com/PowerShell/PowerShell`
- **PowerShell Gallery (PSGallery)**: `https://www.powershellgallery.com/`
- **Microsoft.PowerShell.PSResourceGet 문서**: `https://learn.microsoft.com/ko-kr/powershell/module/microsoft.powershell.psresourceget/`

### 테스트·정적 분석·개발 도구

- **Pester 5 공식 문서**: `https://pester.dev/docs/quick-start`
- **PSScriptAnalyzer (코드 린터)**: `https://github.com/PowerShell/PSScriptAnalyzer`
- **Visual Studio Code PowerShell 확장**: VS Code 마켓플레이스에서 `ms-vscode.powershell` 검색
- **PowerShell Practice and Style Guide**: `https://poshcode.gitbook.io/powershell-practice-and-style/`

### 이 저장소의 연계 도서

- [Bash 기초부터 응용까지](../../Bash/Bash기초/00-목차.md) — 텍스트 파이프라인 기반 셸 스크립팅과 비교 학습
- [Python 기초부터 응용까지](../../Python/Python기초/00-목차.md) — 자동화 이후 데이터 분석·백엔드 확장

---

📖 [◀ 이전: 18장. 실전 프로젝트: 서버 상태 점검·리포트 자동화 도구](ch18-실전프로젝트상태점검도구.md) | [목차](00-목차.md)
