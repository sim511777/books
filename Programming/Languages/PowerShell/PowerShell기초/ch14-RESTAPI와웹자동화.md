# 14장. REST API 호출(Invoke-RestMethod)과 웹 자동화

📖 [◀ 이전: 13장. 파일 시스템, CSV와 JSON 데이터 다루기](ch13-파일시스템CSVJSON.md) | [목차](00-목차.md) | [다음: 15장. 정규표현식, 문자열 파싱과 날짜/시간 ▶](ch15-정규표현식과날짜.md)

---

현대 인프라와 DevOps 환경에서 거의 모든 서비스는 **REST API**를 제공합니다. GitHub 저장소 관리, Slack 알림 전송, 클라우드 리소스 조회, 모니터링 지표 수집까지 PowerShell 7만 있으면 별도의 `curl` + `jq` 조합 없이도 깔끔하게 자동화할 수 있습니다.

특히 `Invoke-RestMethod`는 HTTP 요청을 보내고 JSON이나 XML 응답 본문을 **PowerShell 객체로 자동 파싱**해 파이프라인에 곧바로 흘려보냅니다. 이 장에서는 `Invoke-RestMethod`와 `Invoke-WebRequest`의 차이, CRUD 요청(GET/POST/PUT/PATCH/DELETE), 인증 헤더 처리, HTTP 상태 코드 기반 에러 처리, 페이지네이션과 파일 다운로드 패턴을 살펴봅니다.

---

## 14.1 `Invoke-RestMethod` vs `Invoke-WebRequest`

PowerShell에서 HTTP 요청을 보낼 때 주로 두 가지 cmdlet을 사용합니다. 목적에 따라 적절히 선택해야 합니다.

| 구분 | `Invoke-RestMethod` | `Invoke-WebRequest` |
| --- | --- | --- |
| 주 용도 | REST API (JSON, XML, 텍스트) | HTML 페이지, 파일 다운로드, 응답 헤더/상태 코드 검사 |
| 반환값 | 자동 역직렬화된 PowerShell 객체 | `HttpResponseMessage` 기반 `BasicHtmlWebResponseObject` |
| 응답 헤더 접근 | `-ResponseHeadersVariable` 필요 | `$res.Headers`로 즉시 접근 |
| 상태 코드 접근 | `-StatusCodeVariable` 필요 (PS 7+) | `$res.StatusCode`로 즉시 접근 |
| 파일 저장 | `-OutFile` 지원 | `-OutFile` 지원 (다운로드 시 일반적) |

간단한 비교 예제입니다.

```powershell
# Invoke-RestMethod: JSON 응답이 곧바로 객체로 변환됨
$user = Invoke-RestMethod -Uri 'https://api.github.com/users/PowerShell'
$user.login
$user.public_repos

# Invoke-WebRequest: 상태 코드와 헤더를 포함한 전체 HTTP 응답 객체 반환
$response = Invoke-WebRequest -Uri 'https://api.github.com/users/PowerShell'
$response.StatusCode               # 200
$response.Headers['Content-Type']  # application/json; charset=utf-8
```

실행 결과 예시:

```text
PowerShell
142
200
application/json; charset=utf-8
```

> **참고**: PowerShell 7의 `Invoke-RestMethod`는 `-ResponseHeadersVariable`과 `-StatusCodeVariable` 매개변수를 지원하므로, 자동 JSON 파싱의 편리함을 유지하면서도 상태 코드와 응답 헤더를 함께 확인할 수 있습니다.
>
> ```powershell
> $data = Invoke-RestMethod -Uri 'https://api.github.com/users/PowerShell' `
>     -StatusCodeVariable statusCode `
>     -ResponseHeadersVariable headers
>
> Write-Host "상태 코드: $statusCode"
> Write-Host "남은 API 호출 횟수: $($headers['X-RateLimit-Remaining'])"
> ```

---

## 14.2 GET 요청과 쿼리 파라미터, 스플래팅

API 요청을 보낼 때는 URL, 메서드, 헤더, 타임아웃 등 매개변수가 많아지기 쉽습니다. 10장에서 배운 **스플래팅(`@params`)**을 사용하면 요청 정의가 훨씬 읽기 쉬워집니다.

```powershell
$params = @{
    Uri        = 'https://api.github.com/repos/PowerShell/PowerShell/issues'
    Method     = 'Get'
    Headers    = @{
        Accept       = 'application/vnd.github+json'
        'User-Agent' = 'PowerShell-Automation-Book/1.0'
    }
    TimeoutSec = 15
    Body       = @{
        state    = 'open'
        per_page = 5
    }
}

$issues = Invoke-RestMethod @params

$issues | Select-Object -Property number, title, @{
    Name       = 'Author'
    Expression = { $_.user.login }
} | Format-Table -AutoSize
```

`Method`가 `Get`일 때 `-Body`에 해시테이블을 전달하면 PowerShell이 자동으로 URL 쿼리 스트링(`?state=open&per_page=5`)으로 변환해 요청 URL 뒤에 붙여 줍니다.

### 리디렉션 제어와 타임아웃

네트워크가 불안정한 환경에서 기본 타임아웃에 의존하면 스크립트가 오래 멈출 수 있습니다. 자동화 스크립트에는 항상 `-TimeoutSec`를 명시하는 것이 좋습니다.

```powershell
$res = Invoke-RestMethod -Uri 'https://httpbin.org/get' `
    -TimeoutSec 10 `
    -MaximumRedirection 3
```

---

## 14.3 POST, PUT, PATCH, DELETE 요청과 JSON 본문

서버에 데이터를 생성하거나 수정할 때는 해시테이블이나 `[PSCustomObject]`를 `ConvertTo-Json`으로 직렬화해 `-Body`에 전달하고, `-ContentType 'application/json; charset=utf-8'`을 지정합니다.

### 데이터 생성 (POST)

```powershell
$newPost = @{
    title  = 'PowerShell 7 자동화 테스트'
    body   = 'Invoke-RestMethod로 생성한 게시물입니다.'
    userId = 1
} | ConvertTo-Json -Depth 5

$params = @{
    Uri         = 'https://jsonplaceholder.typicode.com/posts'
    Method      = 'Post'
    ContentType = 'application/json; charset=utf-8'
    Body        = $newPost
}

$created = Invoke-RestMethod @params
$created
```

실행 결과:

```text
title                       body                                       userId id
-----                       ----                                       ------ --
PowerShell 7 자동화 테스트 Invoke-RestMethod로 생성한 게시물입니다.      1 101
```

> **참고**: 한글이 포함된 JSON 본문을 보낼 때 `-ContentType 'application/json; charset=utf-8'`을 명시하면 서버가 UTF-8 인코딩을 정확히 해석합니다. 구형 서버에서 한글이 깨진다면 `[System.Text.Encoding]::UTF8.GetBytes($newPost)`로 바이트 배열을 만들어 `-Body`에 전달하세요.

### 데이터 수정(PUT / PATCH)과 삭제(DELETE)

```powershell
# PATCH: 일부 필드만 수정
$patchBody = @{ title = '수정된 제목' } | ConvertTo-Json
Invoke-RestMethod -Uri 'https://jsonplaceholder.typicode.com/posts/1' `
    -Method Patch `
    -ContentType 'application/json; charset=utf-8' `
    -Body $patchBody

# DELETE: 리소스 삭제
Invoke-RestMethod -Uri 'https://jsonplaceholder.typicode.com/posts/1' `
    -Method Delete `
    -StatusCodeVariable deleteStatus

Write-Host "삭제 응답 상태 코드: $deleteStatus"
```

---

## 14.4 인증(Authentication) 처리 패턴

실무 API는 대부분 인증을 요구합니다. PowerShell 7은 토큰과 자격 증명을 안전하게 다룰 수 있는 표준 매개변수를 제공합니다.

### Bearer 토큰 인증 (권장)

```powershell
# 환경 변수에서 토큰 로드 (스크립트에 토큰을 절대 하드코딩하지 않음)
$rawToken = $env:API_TOKEN
if ([string]::IsNullOrWhiteSpace($rawToken)) {
    throw 'API_TOKEN 환경 변수가 설정되지 않았습니다.'
}

$secureToken = ConvertTo-SecureString -String $rawToken -AsPlainText -Force

# PowerShell 7의 내장 Bearer 인증 사용
$me = Invoke-RestMethod -Uri 'https://api.example.com/v1/me' `
    -Authentication Bearer `
    -Token $secureToken
```

직접 헤더로 전달하는 방식도 널리 쓰입니다.

```powershell
$headers = @{
    Authorization = "Bearer $($env:API_TOKEN)"
    Accept        = 'application/json'
}

Invoke-RestMethod -Uri 'https://api.example.com/v1/projects' -Headers $headers
```

### API 키와 Basic 인증

```powershell
# 커스텀 API 키 헤더
$apiKeyHeaders = @{ 'X-API-Key' = $env:SERVICE_API_KEY }
Invoke-RestMethod -Uri 'https://api.example.com/data' -Headers $apiKeyHeaders

# Basic 인증 (PSCredential 사용)
$cred = Get-Credential
Invoke-RestMethod -Uri 'https://api.example.com/secure' `
    -Authentication Basic `
    -Credential $cred
```

> **주의**: API 토큰이나 비밀번호를 소스 코드에 직접 적어 Git에 커밋하지 마세요. 항상 환경 변수, 시크릿 매니저, 또는 PowerShell의 `Microsoft.PowerShell.SecretManagement` 모듈을 통해 실행 시점에 주입하세요.

---

## 14.5 HTTP 에러 처리와 재시도 전략

PowerShell 7에서 HTTP 4xx/5xx 응답은 종료/비종료 에러로 처리됩니다. 12장에서 배운 `try/catch`와 `-ErrorAction Stop`을 결합하면 상태 코드별로 세밀하게 대응할 수 있습니다.

### 상태 코드와 응답 본문 읽기

PowerShell 7에서는 `$_.Exception.Response.StatusCode`로 HTTP 상태 코드를, `$_.ErrorDetails.Message`로 서버가 반환한 JSON 에러 본문을 손쉽게 읽을 수 있습니다.

```powershell
function Invoke-SafeRestCall {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$Uri,

        [Parameter()]
        [ValidateSet('Get', 'Post', 'Put', 'Patch', 'Delete')]
        [string]$Method = 'Get',

        [Parameter()]
        [hashtable]$Headers = @{},

        [Parameter()]
        [int]$MaxRetries = 3
    )

    for ($attempt = 1; $attempt -le $MaxRetries; $attempt++) {
        try {
            return Invoke-RestMethod -Uri $Uri -Method $Method -Headers $Headers `
                -TimeoutSec 15 -ErrorAction Stop
        }
        catch {
            $statusCode = $null
            if ($_.Exception.Response) {
                $statusCode = [int]$_.Exception.Response.StatusCode
            }

            # 429(요청 과다) 또는 5xx(서버 일시 오류)는 지수 백오프로 재시도
            $isRetryable = ($statusCode -eq 429) -or ($statusCode -ge 500 -and $statusCode -lt 600) -or (-not $statusCode)

            if ($isRetryable -and $attempt -lt $MaxRetries) {
                $delaySec = [math]::Pow(2, $attempt)
                Write-Warning "요청 실패(상태: $statusCode, 시도 $attempt/$MaxRetries). ${delaySec}초 후 재시도합니다."
                Start-Sleep -Seconds $delaySec
                continue
            }

            $detail = if ($_.ErrorDetails.Message) { $_.ErrorDetails.Message } else { $_.Exception.Message }
            throw "API 호출 최종 실패 (상태 코드: $statusCode): $detail"
        }
    }
}
```

PowerShell 7.4+ 환경에서는 `Invoke-RestMethod`가 `-RetryIntervalSec`와 `-MaximumRetryCount`를 자체적으로 지원하므로, 단순한 재시도만 필요하다면 내장 옵션을 써도 좋습니다.

---

## 14.6 페이지네이션 처리와 파일 다운로드

실무 API는 한 번에 모든 데이터를 주지 않고 페이지 단위로 끊어서 반환합니다.

### 페이지 번호 기반 페이지네이션

```powershell
$allItems = [System.Collections.Generic.List[object]]::new()
$page = 1
$perPage = 50

do {
    $uri = "https://api.github.com/orgs/PowerShell/repos?per_page=$perPage&page=$page"
    $batch = Invoke-RestMethod -Uri $uri -Headers @{
        'User-Agent' = 'PowerShell-Automation-Book/1.0'
    }

    if ($batch.Count -gt 0) {
        $allItems.AddRange($batch)
    }

    Write-Verbose "페이지 $page 수집 완료: $($batch.Count)건"
    $page++
} while ($batch.Count -eq $perPage)

Write-Host "총 수집된 저장소 수: $($allItems.Count)"
```

반복해서 배열에 `+=` 연산을 수행하면 매번 전체 배열이 복사되어 느려집니다. 위 예제처럼 `[System.Collections.Generic.List[object]]::new()`를 사용하면 대량 데이터 수집 시에도 성능이 뛰어납니다.

### 파일 다운로드 (`Invoke-WebRequest -OutFile`)

```powershell
$downloadUrl = 'https://example.com/releases/app-latest.zip'
$destination = Join-Path -Path $PWD -ChildPath 'app-latest.zip'

Invoke-WebRequest -Uri $downloadUrl -OutFile $destination -TimeoutSec 60

# 파일 해시 검증 (무결성 확인)
$hash = Get-FileHash -Path $destination -Algorithm SHA256
Write-Host "다운로드 완료: $destination"
Write-Host "SHA256: $($hash.Hash)"
```

### 실전 예제: Webhook으로 알림 전송하기

장애 감지나 배치 작업 완료 알림을 Slack이나 Teams 같은 Webhook URL로 보내는 패턴입니다.

```powershell
function Send-WebhookNotification {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$WebhookUrl,

        [Parameter(Mandatory)]
        [string]$Message,

        [Parameter()]
        [ValidateSet('INFO', 'WARN', 'ERROR')]
        [string]$Level = 'INFO'
    )

    $prefix = switch ($Level) {
        'INFO'  { '[정상]' }
        'WARN'  { '[주의]' }
        'ERROR' { '[장애]' }
    }

    $payload = @{
        text = "$prefix $Message ($(Get-Date -Format 'yyyy-MM-dd HH:mm:ss'))"
    } | ConvertTo-Json

    Invoke-RestMethod -Uri $WebhookUrl `
        -Method Post `
        -ContentType 'application/json; charset=utf-8' `
        -Body $payload `
        -TimeoutSec 10 | Out-Null
}
```

---

## 요약

- `Invoke-RestMethod`는 REST API 응답(JSON/XML)을 PowerShell 객체로 자동 변환해 주며, `Invoke-WebRequest`는 상태 코드·헤더·파일 다운로드 등 전체 HTTP 응답을 다룰 때 적합합니다.
- 스플래팅(`@params`)으로 요청 매개변수를 정리하면 코드 가독성이 높아지고 유지보수가 쉬워집니다.
- POST/PUT/PATCH 요청 시에는 `ConvertTo-Json`으로 본문을 직렬화하고 `-ContentType 'application/json; charset=utf-8'`을 명시합니다.
- 인증 토큰은 코드에 하드코딩하지 않고 환경 변수나 시크릿 매니저에서 읽어 `-Authentication Bearer -Token` 또는 `Authorization` 헤더로 전달합니다.
- 429·5xx 같은 일시적 오류에 대비해 `try/catch`와 지수 백오프 재시도를 구현하고, 페이지네이션 누적에는 `[System.Collections.Generic.List[object]]`를 사용합니다.

---

## 연습문제

1. **공개 API 조회 및 요약**: `https://jsonplaceholder.typicode.com/users`를 `Invoke-RestMethod`로 호출해 사용자 이름(`name`), 이메일(`email`), 도시(`address.city`)만 표 형태로 출력해 보세요.
2. **상태 코드와 헤더 검사**: `Invoke-RestMethod`에 `-StatusCodeVariable`과 `-ResponseHeadersVariable`을 지정해 응답 상태 코드와 `Content-Type` 헤더를 함께 출력하는 코드를 작성해 보세요.
3. **POST 요청과 검증**: `https://jsonplaceholder.typicode.com/todos`에 새 할 일 항목(`title`, `completed`, `userId`)을 POST로 전송하고 반환된 `id`를 출력해 보세요.
4. **에러 처리 함수 작성**: 존재하지 않는 URL(404)을 호출했을 때 `try/catch`로 예외를 잡아 HTTP 상태 코드와 친절한 안내 메시지를 출력하는 함수를 만들어 보세요.
5. **CSV 내보내기 연동**: 1번 문제에서 조회한 사용자 목록을 `[PSCustomObject]` 배열로 가공한 뒤 13장에서 배운 `Export-Csv`로 `api-users.csv` 파일에 저장하는 파이프라인을 완성해 보세요.

---

📖 [◀ 이전: 13장. 파일 시스템, CSV와 JSON 데이터 다루기](ch13-파일시스템CSVJSON.md) | [목차](00-목차.md) | [다음: 15장. 정규표현식, 문자열 파싱과 날짜/시간 ▶](ch15-정규표현식과날짜.md)
