# 13장. 파일 시스템, CSV와 JSON 데이터 다루기

📖 [◀ 이전: 12장. 에러 처리(try/catch와 ErrorAction)](ch12-에러처리.md) | [목차](00-목차.md) | [다음: 14장. REST API 호출(Invoke-RestMethod)과 웹 자동화 ▶](ch14-RESTAPI와웹자동화.md)

---

시스템 관리와 데이터 자동화 업무의 출발점은 언제나 **파일과 구조화된 데이터**입니다. PowerShell 7은 파일과 디렉터리를 단순히 문자열 경로가 아니라 `[System.IO.FileInfo]` 및 `[System.IO.DirectoryInfo]` 같은 .NET 객체로 다룹니다. 덕분에 파일 크기, 수정 일시, 확장자, 속성 등을 별도의 텍스트 파싱 없이 즉시 필터링하고 정렬할 수 있습니다.

또한 CSV와 JSON 같은 대표적인 데이터 포맷을 네이티브 cmdlet(`Import-Csv`, `Export-Csv`, `ConvertFrom-Json`, `ConvertTo-Json`)으로 변환하므로, 외부 도구 없이도 로그 분석, 리포트 생성, 설정 파일 관리 파이프라인을 간결하게 구축할 수 있습니다. 이 장에서는 PowerShell 7의 파일 시스템 탐색과 입출력, 경로 처리, 그리고 CSV·JSON 데이터 처리 실무 패턴을 단계별로 살펴봅니다.

---

## 13.1 파일 시스템 탐색과 기본 조작

PowerShell에서 파일 시스템을 다룰 때는 `Get-ChildItem`, `New-Item`, `Copy-Item`, `Move-Item`, `Remove-Item` 같은 표준 cmdlet을 사용합니다. `ls`, `dir`, `cp`, `mv`, `rm` 등은 이들의 별칭(alias)이지만, 스크립트에서는 가독성과 크로스플랫폼 일관성을 위해 **전체 cmdlet 이름**을 사용하는 것이 좋습니다.

### 디렉터리와 파일 목록 조회 (`Get-ChildItem`)

`Get-ChildItem`은 지정한 경로의 하위 항목을 객체 스트림으로 반환합니다.

```powershell
# 현재 디렉터리의 모든 항목 조회
Get-ChildItem

# 하위 디렉터리까지 재귀적으로 탐색하며 확장자가 .log인 파일만 필터링
Get-ChildItem -Path './logs' -Recurse -File -Filter '*.log'

# 디렉터리만 조회
Get-ChildItem -Path './projects' -Directory

# 숨김 파일과 시스템 파일까지 포함해 조회
Get-ChildItem -Path './' -Force
```

> **참고**: `-Filter`와 `-Include`의 차이를 알아 두면 성능에 도움이 됩니다. `-Filter`는 파일 시스템 공급자 수준에서 필터링하므로 빠르지만 와일드카드 지원이 단순합니다. 반면 `-Include`는 PowerShell이 결과를 가져온 뒤 필터링하므로 여러 패턴(`'*.json','*.yaml'`)을 지정할 수 있습니다. 단, `-Include`를 사용할 때는 `-Recurse`를 함께 쓰거나 경로 끝에 `\*`를 붙여야 예상대로 동작합니다.

객체 파이프라인을 결합하면 복잡한 파일 검색도 한 줄로 표현할 수 있습니다.

```powershell
# 최근 7일 이내에 수정된 1MB 이상의 로그 파일 찾기
$cutoff = (Get-Date).AddDays(-7)

Get-ChildItem -Path './logs' -Recurse -File -Filter '*.log' |
    Where-Object { $_.LastWriteTime -ge $cutoff -and $_.Length -ge 1MB } |
    Sort-Object -Property Length -Descending |
    Select-Object -Property Name,
        @{ Name = 'SizeMB'; Expression = { [math]::Round($_.Length / 1MB, 2) } },
        LastWriteTime
```

PowerShell은 `1KB`, `1MB`, `1GB`, `1TB` 같은 이진 단위 리터럴을 기본 지원하므로 바이트 계산이 매우 직관적입니다.

실행 결과 예시:

```text
Name              SizeMB LastWriteTime
----              ------ -------------
api-server.log     14.82 2026-12-22 오후 3:10:41
worker-batch.log    3.45 2026-12-21 오전 9:42:15
auth-gateway.log    1.28 2026-12-20 오후 11:05:03
```

### 파일과 디렉터리 생성, 복사, 이동, 삭제

| 작업 | cmdlet | 주요 매개변수 | 비고 |
| --- | --- | --- | --- |
| 생성 | `New-Item` | `-ItemType File` / `Directory`, `-Force` | `-Force` 사용 시 중간 디렉터리도 자동 생성 |
| 복사 | `Copy-Item` | `-Destination`, `-Recurse`, `-Force` | 디렉터리 전체 복사 시 `-Recurse` 필수 |
| 이동/이름 변경 | `Move-Item` | `-Destination`, `-Force` | 같은 볼륨에서는 메타데이터만 이동 |
| 이름만 변경 | `Rename-Item` | `-NewName` | 경로 없이 새 이름만 전달 |
| 삭제 | `Remove-Item` | `-Recurse`, `-Force`, `-WhatIf` | 휴지통으로 보내지 않고 즉시 삭제 |

```powershell
# 출력 디렉터리가 없으면 상위 경로까지 한 번에 생성
$reportDir = Join-Path -Path $PWD -ChildPath 'output/2026/reports'
New-Item -Path $reportDir -ItemType Directory -Force | Out-Null

# 설정 파일 백업 복사
Copy-Item -Path './config/app.json' -Destination "$reportDir/app.json.bak" -Force

# 삭제 전 영향 범위 미리 확인 (-WhatIf)
Get-ChildItem -Path './temp' -Filter '*.tmp' -File |
    Remove-Item -WhatIf
```

> **주의**: `Remove-Item`은 Windows의 휴지통이나 macOS의 Trash를 거치지 않고 파일을 영구 삭제합니다. 대량 삭제 스크립트를 작성할 때는 항상 `-WhatIf`로 먼저 시뮬레이션하거나, `-Confirm`으로 사용자 확인을 받도록 설계하세요.

---

## 13.2 크로스플랫폼 경로 처리 (`Join-Path`, `Split-Path`, `Test-Path`)

Windows는 경로 구분자로 백슬래시(`\`)를, Linux와 macOS는 슬래시(`/`)를 사용합니다. 문자열 연결(`$dir + '\' + $file`)로 경로를 조합하면 다른 운영체제에서 스크립트가 실패할 수 있습니다. 이를 방지하려면 항상 경로 전용 cmdlet을 사용하세요.

### 안전한 경로 조합과 분해

```powershell
# 운영체제에 맞는 구분자로 경로 결합
$logPath = Join-Path -Path '/var' -ChildPath 'log' 'myapp' 'server.log'

# Windows 예시: \var\log\myapp\server.log (또는 드라이브 기준)
# Linux/macOS 예시: /var/log/myapp/server.log

# 경로에서 부모 디렉터리, 파일 이름, 확장자 추출
Split-Path -Path $logPath -Parent     # 상위 디렉터리 경로
Split-Path -Path $logPath -Leaf       # server.log
Split-Path -Path $logPath -LeafBase   # server (PowerShell 6+)
Split-Path -Path $logPath -Extension  # .log (PowerShell 6+)
```

PowerShell 7의 `Join-Path`는 `-AdditionalChildPath` 위치 매개변수를 지원하므로 여러 단계의 경로를 한 번에 이어 붙일 수 있습니다.

### 경로 존재 여부 확인과 정규화

```powershell
$configPath = './config/settings.json'

# 파일 또는 디렉터리 존재 확인
if (Test-Path -Path $configPath -PathType Leaf) {
    $resolved = Resolve-Path -Path $configPath
    Write-Host "설정 파일 확인됨: $($resolved.Path)"
}
elseif (Test-Path -Path $configPath -PathType Container) {
    Write-Warning '파일 경로가 아니라 디렉터리입니다.'
}
else {
    Write-Warning '설정 파일이 존재하지 않습니다.'
}
```

`-LiteralPath` 매개변수는 경로 이름에 대괄호(`[`, `]`)나 별표(`*`) 같은 와일드카드 문자가 포함되었을 때 매우 중요합니다.

```powershell
# 파일 이름에 대괄호가 포함된 경우: report[2026].txt
# -Path는 [2026]을 문자 클래스 와일드카드로 해석해 찾지 못할 수 있음
Test-Path -LiteralPath './report[2026].txt'
Get-Content -LiteralPath './report[2026].txt'
```

> **팁**: 파이프라인에서 `Get-ChildItem`의 결과를 받아 `Get-Content`나 `Remove-Item`으로 넘길 때 PowerShell은 기본적으로 `LiteralPath`로 바인딩합니다. 하지만 직접 문자열 변수를 경로로 전달할 때는 대괄호가 포함될 가능성이 있다면 `-LiteralPath`를 명시하세요.

---

## 13.3 텍스트 파일 읽기와 쓰기

텍스트 파일을 다루는 핵심 cmdlet은 `Get-Content`, `Set-Content`, `Add-Content`, `Out-File`입니다.

### 인코딩 기본값의 변화 (PowerShell 7)

Windows PowerShell 5.1과 PowerShell 7의 가장 큰 차이 중 하나가 **기본 문자 인코딩**입니다. PowerShell 7은 모든 텍스트 입출력 cmdlet에서 기본적으로 **BOM 없는 UTF-8(`utf8NoBOM`)**을 사용합니다. 덕분에 Linux/macOS 도구나 Git 저장소와 호환성이 훨씬 좋아졌습니다.

| 인코딩 옵션 | 설명 | 주 사용처 |
| --- | --- | --- |
| `utf8NoBOM` | BOM 없는 UTF-8 (PowerShell 7 기본값) | 크로스플랫폼 스크립트, JSON, 웹 |
| `utf8BOM` | BOM 포함 UTF-8 | 구형 Excel에서 한글 CSV를 바로 열 때 |
| `unicode` | UTF-16 LE | 일부 레거시 Windows 도구 |
| `ascii` | 7비트 ASCII | 영문 전용 프로토콜/장비 설정 |

### 대용량 파일 읽기와 `-Raw`

```powershell
# 줄 단위 배열([string[]])로 읽기
$lines = Get-Content -Path './server.log'
Write-Host "총 줄 수: $($lines.Count)"

# 파일 전체를 단일 문자열로 읽기 (JSON, 정규표현식 전체 매칭 시 필수)
$fullText = Get-Content -Path './template.txt' -Raw

# 앞부분 5줄만 빠르게 읽기
Get-Content -Path './server.log' -TotalCount 5

# 뒷부분 10줄 읽기
Get-Content -Path './server.log' -Tail 10

# 실시간 로그 감시 (tail -f와 동일)
Get-Content -Path './server.log' -Tail 5 -Wait
```

### 파일 쓰기와 추가

```powershell
$outputFile = './summary.txt'

# 새 파일 작성(기존 내용 덮어쓰기)
@(
    '=== 일일 점검 리포트 ==='
    "생성 시각: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')"
) | Set-Content -Path $outputFile -Encoding utf8NoBOM

# 기존 파일 끝에 내용 추가
'상태: 정상' | Add-Content -Path $outputFile -Encoding utf8NoBOM
```

> **참고**: 수백 MB 이상의 매우 큰 텍스트 파일을 한 줄씩 처리해야 할 때는 `Get-Content` 대신 .NET의 `[System.IO.File]::ReadLines()`를 사용하는 것이 메모리 효율과 속도 면에서 훨씬 유리합니다.
>
> ```powershell
> foreach ($line in [System.IO.File]::ReadLines($largeLogPath)) {
>     if ($line -match 'ERROR') {
>         $errorCount++
>     }
> }
> ```

---

## 13.4 CSV 데이터 다루기 (`Import-Csv`, `Export-Csv`)

CSV(Comma-Separated Values)는 표 형태의 데이터를 저장할 때 가장 널리 쓰이는 포맷입니다. PowerShell은 CSV의 각 행을 **열 이름을 속성으로 갖는 `PSCustomObject`**로 자동 변환합니다.

### CSV 파일 읽기 (`Import-Csv`)

다음과 같은 `users.csv` 파일이 있다고 가정해 봅시다.

```csv
Name,Department,Role,Active,LoginCount
김민수,인프라팀,엔지니어,true,42
이지은,플랫폼팀,리드,true,87
박준호,인프라팀,인턴,false,5
최서연,보안팀,분석가,true,63
```

`Import-Csv`로 읽으면 곧바로 객체 파이프라인으로 필터링, 그룹화, 정렬할 수 있습니다.

```powershell
$users = Import-Csv -Path './users.csv'

# 첫 번째 객체의 타입과 속성 확인
$users[0].GetType().FullName   # System.Management.Automation.PSCustomObject

# 활성 사용자 중 로그인 횟수가 50 이상인 사람 조회
$users |
    Where-Object { $_.Active -eq 'true' -and [int]$_.LoginCount -ge 50 } |
    Sort-Object -Property { [int]$_.LoginCount } -Descending |
    Format-Table -AutoSize
```

실행 결과:

```text
Name   Department Role   Active LoginCount
----   ---------- ----   ------ ----------
이지은 플랫폼팀   리드   true   87
최서연 보안팀     분석가 true   63
```

> **주의**: CSV 파일에는 자료형 정보가 없으므로 `Import-Csv`는 **모든 속성 값을 문자열(`string`)로 읽습니다**. 숫자 비교나 날짜 비교를 할 때 `[int]$_.LoginCount`처럼 명시적으로 형 변환하지 않으면 `'9' -gt '10'`이 참이 되는 사전순 비교 버그가 발생합니다.

### 헤더가 없거나 구분자가 다른 CSV 처리

```powershell
# 탭으로 구분된 TSV 파일 읽기
$tsvData = Import-Csv -Path './metrics.tsv' -Delimiter "`t"

# 헤더가 없는 CSV 파일에 직접 열 이름 지정
$noHeader = Import-Csv -Path './raw.csv' -Header 'Timestamp', 'Host', 'CpuPercent'
```

### 객체를 CSV로 저장 (`Export-Csv`)

```powershell
$report = Get-Process |
    Sort-Object -Property WorkingSet64 -Descending |
    Select-Object -First 10 -Property ProcessName, Id,
        @{ Name = 'MemoryMB'; Expression = { [math]::Round($_.WorkingSet64 / 1MB, 1) } }

# UTF-8로 CSV 저장 (Excel 한글 호환이 필요하면 -Encoding utf8BOM 사용)
$report | Export-Csv -Path './top-processes.csv' -Encoding utf8NoBOM

# 기존 CSV 파일에 새 행 추가
$extra = [PSCustomObject]@{
    ProcessName = 'custom-agent'
    Id          = 9999
    MemoryMB    = 12.5
}
$extra | Export-Csv -Path './top-processes.csv' -Append -Encoding utf8NoBOM
```

PowerShell 7의 `Export-Csv`는 기본적으로 `#TYPE` 메타데이터 줄을 넣지 않습니다(Windows PowerShell 5.1에서는 `-NoTypeInformation`을 매번 붙여야 했습니다).

### 메모리 내 CSV 변환 (`ConvertFrom-Csv` / `ConvertTo-Csv`)

파일을 거치지 않고 문자열과 객체 사이를 변환할 때는 `ConvertFrom-Csv`와 `ConvertTo-Csv`를 사용합니다. API 응답 본문이나 클립보드 데이터를 즉시 파싱할 때 유용합니다.

```powershell
$rawCsv = @"
Service,Status
nginx,running
postgresql,stopped
"@

$services = $rawCsv | ConvertFrom-Csv
$services | Where-Object Status -eq 'stopped'
```

---

## 13.5 JSON 데이터 다루기 (`ConvertFrom-Json`, `ConvertTo-Json`)

중첩된 구조나 배열, 다양한 자료형(숫자, 불리언, `null`)을 표현해야 할 때는 JSON이 표준입니다. PowerShell 7의 JSON cmdlet은 .NET의 고성능 JSON 파서를 기반으로 하며, CSV와 달리 **자료형을 온전히 보존**합니다.

### JSON 문자열을 객체로 변환 (`ConvertFrom-Json`)

다음 `config.json` 파일을 읽어 봅시다.

```json
{
  "appName": "OrderService",
  "port": 8080,
  "debug": false,
  "database": {
    "host": "db.internal",
    "maxConnections": 25
  },
  "allowedOrigins": [
    "https://app.example.com",
    "https://admin.example.com"
  ]
}
```

```powershell
# 파일 전체를 단일 문자열(-Raw)로 읽어 JSON 객체로 변환
$config = Get-Content -Path './config.json' -Raw | ConvertFrom-Json

# 점 표기법으로 중첩 속성에 접근
$config.appName                 # OrderService
$config.port.GetType().Name     # Int64 (숫자형 유지)
$config.debug.GetType().Name    # Boolean (불리언 유지)
$config.database.host           # db.internal
$config.allowedOrigins[0]       # https://app.example.com
```

JSON 키 이름이 대소문자만 다르거나 PowerShell 속성 이름과 충돌할 때, 혹은 동적 키를 순회해야 할 때는 `-AsHashtable` 매개변수가 매우 편리합니다(PowerShell 6+).

```powershell
$configHash = Get-Content -Path './config.json' -Raw | ConvertFrom-Json -AsHashtable
$configHash['database']['maxConnections']   # 25
```

### 객체를 JSON으로 변환 (`ConvertTo-Json`)

```powershell
$payload = [PSCustomObject]@{
    service   = 'billing-api'
    healthy   = $true
    timestamp = (Get-Date).ToUniversalTime().ToString('o')
    nodes     = @(
        [PSCustomObject]@{
            name   = 'node-1'
            region = 'ap-northeast-2'
            tags   = @{ env = 'prod'; tier = 'web' }
        }
    )
}

# 들여쓰기된 읽기 좋은 JSON 생성
$json = $payload | ConvertTo-Json -Depth 5
$json | Set-Content -Path './status.json' -Encoding utf8NoBOM
```

> **주의**: `ConvertTo-Json`의 **`-Depth` 기본값은 `2`**입니다! 중첩 깊이가 3 이상인 객체를 `-Depth` 없이 변환하면 하위 객체가 실제 JSON 구조 대신 `"System.Collections.Hashtable"` 같은 문자열로 잘려 버립니다. 중첩 객체를 직렬화할 때는 항상 충분한 `-Depth`(예: `-Depth 10`)를 지정하세요.

### `-Compress`와 `-AsArray` 옵션

네트워크 전송이나 로그 한 줄 저장(JSON Lines)에는 `-Compress`로 공백을 제거합니다.

```powershell
# 한 줄로 압축된 JSON 출력
$payload | ConvertTo-Json -Depth 5 -Compress

# 단일 항목이라도 항상 JSON 배열([ ... ])로 직렬화
$single = [PSCustomObject]@{ id = 1; name = 'alpha' }
$single | ConvertTo-Json -AsArray
```

---

## 13.6 실전 예제: 로그 디렉터리 집계 및 CSV/JSON 리포트 생성

지금까지 배운 내용을 결합해 특정 폴더의 로그 파일을 스캔하고, 확장자 및 크기 통계를 CSV와 JSON 리포트로 동시에 저장하는 스크립트를 작성해 보겠습니다.

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)]
    [string]$LogDirectory,

    [Parameter()]
    [string]$OutputDirectory = './reports'
)

if (-not (Test-Path -LiteralPath $LogDirectory -PathType Container)) {
    throw "로그 디렉터리를 찾을 수 없습니다: $LogDirectory"
}

New-Item -Path $OutputDirectory -ItemType Directory -Force | Out-Null

$files = Get-ChildItem -LiteralPath $LogDirectory -Recurse -File

# 파일별 상세 정보 객체 생성
$fileRecords = foreach ($file in $files) {
    [PSCustomObject]@{
        FileName      = $file.Name
        Extension     = if ($file.Extension) { $file.Extension.ToLower() } else { '(none)' }
        SizeKB        = [math]::Round($file.Length / 1KB, 2)
        LastWriteTime = $file.LastWriteTime.ToString('yyyy-MM-dd HH:mm:ss')
        RelativePath  = [System.IO.Path]::GetRelativePath(
            (Resolve-Path -LiteralPath $LogDirectory).Path,
            $file.FullName
        )
    }
}

# CSV 상세 리포트 저장
$csvPath = Join-Path -Path $OutputDirectory -ChildPath 'file-inventory.csv'
$fileRecords | Export-Csv -LiteralPath $csvPath -Encoding utf8NoBOM

# 확장자별 요약 통계를 JSON으로 저장
$summary = $fileRecords |
    Group-Object -Property Extension |
    ForEach-Object {
        $totalSizeKB = ($_.Group | Measure-Object -Property SizeKB -Sum).Sum
        [PSCustomObject]@{
            Extension   = $_.Name
            FileCount   = $_.Count
            TotalSizeKB = [math]::Round($totalSizeKB, 2)
        }
    } |
    Sort-Object -Property TotalSizeKB -Descending

$jsonPath = Join-Path -Path $OutputDirectory -ChildPath 'file-summary.json'
@{
    generatedAt = (Get-Date).ToUniversalTime().ToString('o')
    sourceDir   = $LogDirectory
    totalFiles  = @($fileRecords).Count
    byExtension = @($summary)
} | ConvertTo-Json -Depth 5 | Set-Content -LiteralPath $jsonPath -Encoding utf8NoBOM

Write-Host "리포트 생성 완료: $csvPath, $jsonPath" -ForegroundColor Green
```

이 패턴은 실무에서 서버 파일 감사, 백업 대상 목록 생성, CI/CD 아티팩트 통계 집계 등 다양한 작업에 그대로 응용할 수 있습니다.

---

## 요약

- `Get-ChildItem`, `New-Item`, `Copy-Item`, `Move-Item`, `Remove-Item`은 파일과 디렉터리를 `[FileInfo]`/`[DirectoryInfo]` 객체로 다루며, 삭제 작업 전에는 `-WhatIf`로 영향 범위를 먼저 확인합니다.
- 크로스플랫폼 스크립트에서는 문자열 결합 대신 `Join-Path`, `Split-Path`, `Test-Path`, `Resolve-Path`를 사용하고, 와일드카드 문자(`[`, `]`)가 섞일 수 있는 경로에는 `-LiteralPath`를 지정합니다.
- PowerShell 7의 기본 텍스트 인코딩은 `utf8NoBOM`입니다. 전체 파일 내용을 단일 문자열로 읽을 때는 `Get-Content -Raw`, 대용량 파일은 `[System.IO.File]::ReadLines()`를 활용합니다.
- `Import-Csv`는 모든 열을 문자열로 읽어 오므로 숫자·날짜 비교 전에 명시적으로 형 변환해야 합니다.
- `ConvertFrom-Json`은 자료형을 유지하며, `ConvertTo-Json`은 기본 `-Depth`가 `2`이므로 중첩 객체 변환 시 반드시 충분한 `-Depth`를 지정해야 합니다.

---

## 연습문제

1. **오래된 임시 파일 정리 스크립트**: 지정한 디렉터리에서 확장자가 `.tmp` 또는 `.bak`이고 마지막 수정일이 30일 이전인 파일을 찾아 총 용량(MB)을 출력하고, `-WhatIf`로 삭제 시뮬레이션을 수행하는 명령을 작성해 보세요.
2. **안전한 경로 처리 함수**: 디렉터리 경로와 파일 이름을 받아 크로스플랫폼 안전한 전체 경로를 만들고, 파일이 존재하면 확장자를 제외한 파일 이름(`LeafBase`)과 파일 크기를 반환하는 함수를 작성해 보세요.
3. **CSV 데이터 집계**: `Name,Department,Salary` 열을 가진 CSV 파일을 `Import-Csv`로 읽어 부서별 인원수와 평균 급여를 계산해 `department-summary.csv`로 저장하는 파이프라인을 작성해 보세요. (급여 비교·합산 시 형 변환에 주의하세요.)
4. **JSON 설정 업데이트**: `config.json`을 읽어 `debug` 값을 `false`로, `port` 값을 `9090`으로 수정한 뒤, 중첩 구조가 손실되지 않도록 적절한 `-Depth`를 주어 다시 저장하는 스크립트를 작성해 보세요.
5. **CSV → JSON 변환기**: CSV 파일 경로를 입력받아 행 배열을 JSON 배열(`-AsArray`)로 변환하고, 공백 없는 압축 형식(`-Compress`)으로 `.json` 파일에 저장하는 함수를 만들어 보세요.

---

📖 [◀ 이전: 12장. 에러 처리(try/catch와 ErrorAction)](ch12-에러처리.md) | [목차](00-목차.md) | [다음: 14장. REST API 호출(Invoke-RestMethod)과 웹 자동화 ▶](ch14-RESTAPI와웹자동화.md)
