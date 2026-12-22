# 1장. PowerShell이란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정(pwsh)과 도움말 시스템 ▶](ch02-개발환경설정과도움말시스템.md)

---

시스템 관리와 DevOps, 클라우드 자동화 현장에서 터미널과 스크립팅 능력은 이제 선택이 아닌 필수입니다. 전통적으로 Linux와 macOS에서는 Bash가, Windows에서는 명령 프롬프트(`cmd.exe`)가 이 역할을 맡아 왔습니다. 하지만 오늘날의 인프라는 Windows, Linux, macOS, 컨테이너, 클라우드가 뒤섞인 하이브리드 환경입니다. **PowerShell 7**은 이러한 현대적 환경에서 일관된 방식으로 작업을 자동화할 수 있도록 설계된 **크로스플랫폼 명령줄 셸이자 스크립팅 언어**입니다.

이 장에서는 PowerShell이 탄생한 배경과 핵심 철학을 살펴보고, 기존의 Windows PowerShell 5.1과 최신 PowerShell 7의 차이, 그리고 Bash와 같은 텍스트 기반 셸과 PowerShell의 객체 기반 셸이 근본적으로 어떻게 다른지 이해합니다.

## 1.1 PowerShell의 탄생과 철학

PowerShell의 이야기는 2002년 마이크로소프트의 아키텍트였던 제프리 스노버(Jeffrey Snover)가 발표한 **Monad Manifesto(모나드 선언문)**에서 시작됩니다. 당시 Windows 서버 관리자들은 대부분 GUI(그래픽 사용자 인터페이스) 도구에 의존해 작업했습니다. GUI는 직관적이고 배우기 쉽지만, 서버가 수십 대, 수백 대로 늘어나면 똑같은 클릭을 반복하는 것은 불가능에 가까웠습니다.

반면 Unix/Linux 진영은 오랫동안 텍스트 파이프라인(`|`)을 통해 작은 명령어들을 조합하며 강력한 자동화를 실현해 왔습니다. 제프리 스노버는 Unix의 조합성(composability) 철학에 깊이 공감했지만, 텍스트 스트림을 주고받는 방식의 한계도 정확히 짚어냈습니다. 명령어마다 출력 형식이 제각각이어서, 데이터를 다음 명령어로 넘길 때마다 `grep`, `awk`, `sed`, `cut` 같은 도구로 문자열을 쪼개고 정규표현식으로 다시 파싱해야 했기 때문입니다.

PowerShell은 이 문제를 해결하기 위해 한 가지 대담한 결정을 내립니다.

> **"명령어 사이를 흐르는 데이터를 평문 텍스트가 아니라, 구조화된 .NET 객체로 만들자."**

이 설계 덕분에 PowerShell 사용자는 화면에 출력된 글자에서 공백의 개수를 세거나 특정 열의 위치를 계산할 필요가 없습니다. 프로세스 객체는 `CPU`, `WorkingSet64`, `ProcessName` 같은 속성을 그대로 품고 있고, 파일 객체는 `Length`, `LastWriteTime`, `Extension` 같은 속성을 타입이 지정된 상태로 제공합니다.

또한 PowerShell은 **구성 관리와 자동화**를 위해 다음 세 가지 핵심 원칙을 지킵니다.

1. **일관성(Consistency)**: 모든 내장 명령어(cmdlet)는 `Verb-Noun` 명명 규칙을 따르며, 공통 파라미터(`-WhatIf`, `-Confirm`, `-ErrorAction` 등)를 동일한 방식으로 제공합니다.
2. **발견 가능성(Discoverability)**: 외우지 않아도 `Get-Command`, `Get-Help`, `Get-Member` 세 가지 명령어만 알면 어떤 기능이 있는지, 어떻게 사용하는지, 어떤 속성을 가지는지 스스로 탐색할 수 있습니다.
3. **점진적 확장성(Scalability)**: 한 줄짜리 즉석 명령어(one-liner)로 시작한 작업을 그대로 함수로 감싸고, 모듈(`.psm1`)로 묶고, 최종적으로는 Pester 테스트가 포함된 프로덕션 도구로 발전시킬 수 있습니다.

## 1.2 Windows PowerShell 5.1 vs PowerShell 7

현업에서 가장 흔히 마주치는 혼란 중 하나는 "Windows에 기본으로 설치된 파란색 창(PowerShell)"과 "직접 설치하는 검은색 창(PowerShell 7)"의 차이입니다. 이 둘은 이름은 비슷하지만 기반 런타임과 지원 범위가 완전히 다릅니다.

| 구분 | Windows PowerShell 5.1 | PowerShell 7 (7.x LTS / 최신) |
| --- | --- | --- |
| **기반 런타임** | .NET Framework 4.x | .NET 8 / .NET 9 등 최신 .NET |
| **실행 파일 이름** | `powershell.exe` | `pwsh.exe` (Windows) / `pwsh` (Linux·macOS) |
| **지원 운영체제** | Windows 전용 | Windows, Linux, macOS (크로스플랫폼) |
| **오픈소스 여부** | 비공개 (Windows 내장) | 오픈소스 (MIT 라이선스, GitHub 공개) |
| **기본 텍스트 인코딩** | ANSI / UTF-16 LE 등 혼재 | **UTF-8 (BOM 없음)** |
| **주요 현대 문법** | 기본 PowerShell 문법 | 삼항 연산자(`?:`), `??`, `??=`, `&&`, `||`, `ForEach-Object -Parallel` |
| **향후 업데이트** | 보안 패치만 유지 (기능 추가 중단) | 지속적인 기능 추가 및 성능 개선 |

Windows PowerShell 5.1은 레거시 Windows 관리 모듈과의 호환성 때문에 당분간 OS에 계속 남아 있겠지만, **새로운 스크립트와 자동화 프로젝트는 반드시 PowerShell 7을 기준으로 작성**하는 것이 표준입니다. 이 책의 모든 예제 역시 **PowerShell 7**을 기준으로 합니다.

### PowerShell 7의 발전 타임라인과 LTS 전략

PowerShell이 오늘날의 크로스플랫폼 자동화 플랫폼으로 자리 잡기까지의 주요 이정표를 정리하면 다음과 같습니다.

| 연도 | 버전 | 주요 변화 |
| --- | --- | --- |
| 2006 | PowerShell 1.0 | Windows용 객체 기반 셸 최초 출시 |
| 2016 | PowerShell 5.1 | Windows 10/Server 2016에 내장된 마지막 .NET Framework 버전 |
| 2018 | PowerShell Core 6.0 | .NET Core 기반 오픈소스·크로스플랫폼 전환 |
| 2020 | PowerShell 7.0 (LTS) | Windows 모듈 호환성 강화, `?:`, `??`, `&&`/`||`, `-Parallel` 도입 |
| 2022 | PowerShell 7.2 (LTS) | .NET 6 기반 장기 지원 릴리스 |
| 2023 | PowerShell 7.4 (LTS) | .NET 8 기반 장기 지원 릴리스 |

PowerShell 7은 **짝수 마이너 버전(7.2, 7.4 등)을 LTS(Long-Term Support)**로 지정해 장기간 안정적으로 지원합니다. 기업 서버나 CI/CD 빌드 에이전트에서는 LTS 버전을 사용하는 것이 안전하며, 개인 학습 환경에서는 최신 LTS 또는 안정 릴리스를 설치하면 이 책의 모든 예제를 그대로 실행할 수 있습니다.

> **참고**: PowerShell 7은 Windows PowerShell 5.1을 덮어쓰지 않고 **나란히(side-by-side)** 설치됩니다. 따라서 기존 5.1 스크립트가 필요한 경우에도 `powershell.exe`와 `pwsh.exe`를 자유롭게 병행할 수 있습니다.

### PowerShell 7에서 특히 유용해진 기능들

PowerShell 7로 넘어오면서 기존 5.1 사용자와 Linux 사용자 모두 반길 만한 문법과 기능이 대거 추가되었습니다.

- **파이프라인 병렬 처리(`ForEach-Object -Parallel`)**: 여러 서버에 동시에 상태를 점검하거나 대량의 REST API를 호출할 때 손쉽게 병렬 실행할 수 있습니다. (17장에서 자세히 다룹니다.)
- **파이프라인 체인 연산자(`&&`, `||`)**: Bash처럼 앞 명령의 성공·실패 여부에 따라 다음 명령을 실행할 수 있습니다.
- **삼항 연산자(`? :`)와 Null 병합 연산자(`??`, `??=`)**: 조건 분기와 기본값 처리를 훨씬 간결하게 표현할 수 있습니다.
- **일관된 UTF-8 기본 인코딩**: Windows, Linux, macOS 어디서 파일을 읽고 써도 한글이 깨지는 문제가 크게 줄어듭니다.
- **향상된 에러 뷰(`$ErrorView = 'ConciseView'`)**: 화면을 가득 채우던 빨간색 에러 메시지 대신 핵심 원인을 한두 줄로 깔끔하게 보여줍니다.

```powershell
# 현재 실행 중인 PowerShell 버전과 OS 정보 확인
$PSVersionTable
```

실행 결과(예시):

```text
Name                           Value
----                           -----
PSVersion                      7.4.6
PSEdition                      Core
GitCommitId                    7.4.6
OS                             Microsoft Windows 10.0.22631
Platform                       Win32NT
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0…}
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1
WSManStackVersion              3.0
```

위 출력에서 `PSEdition`이 `Core`로 표시되고 `PSVersion`이 `7.x` 이상이라면 PowerShell 7 환경에서 정상적으로 실행되고 있는 것입니다. 만약 `PSEdition`이 `Desktop`이고 `PSVersion`이 `5.1`로 보인다면 `powershell.exe`가 열린 것이므로, 2장에서 설치할 `pwsh`를 실행해야 합니다.

## 1.3 텍스트 기반 셸과 객체 기반 셸의 차이

PowerShell이 왜 "다른 셸"이라고 불리는지 가장 직관적으로 이해하려면, 같은 작업을 Bash와 PowerShell로 비교해 보는 것이 좋습니다.

예를 들어 **"현재 실행 중인 프로세스 중 메모리 사용량이 큰 상위 5개를 골라 이름과 메모리 사용량만 보기"**라는 작업을 생각해 보겠습니다.

### 텍스트 기반 접근 (Bash)

Linux의 Bash 환경에서는 보통 다음과 비슷한 명령어를 작성합니다.

```bash
ps aux --sort=-%mem | head -n 6 | awk '{print $11, $6}'
```

이 명령어는 아주 빠르고 강력하지만, 다음과 같은 숨은 가정에 의존합니다.

- `ps aux`의 출력에서 11번째 공백 구분 필드가 명령어 이름이어야 합니다.
- 6번째 공백 구분 필드가 RSS(메모리 사용량)여야 합니다.
- 프로세스 경로나 인자에 예상치 못한 공백이 들어가면 열 번호가 밀릴 수 있습니다.
- 운영체제(Linux vs macOS BSD)가 달라지면 `ps` 옵션과 출력 컬럼 위치가 달라집니다.

### 객체 기반 접근 (PowerShell)

이제 같은 작업을 PowerShell 7로 작성해 보겠습니다.

```powershell
Get-Process |
    Sort-Object -Property WorkingSet64 -Descending |
    Select-Object -First 5 -Property Name, WorkingSet64
```

실행 결과(예시):

```text
Name       WorkingSet64
----       ------------
pwsh          124854272
Code          498216960
chrome        382193664
explorer      245108736
SearchHost    162938880
```

> **참고**: 실제 상위 5개 프로세스 이름과 메모리 수치는 실행 환경에 따라 달라집니다.

이 코드의 핵심 장점은 다음과 같습니다.

1. **문자열 파싱이 전혀 없습니다**: `WorkingSet64`는 문자열이 아니라 실제 바이트 단위의 64비트 정수(`Int64`)입니다. 따라서 사전순(`"9" > "100"`) 정렬 오류가 발생하지 않고 정확한 숫자 내림차순 정렬이 이루어집니다.
2. **가독성이 뛰어납니다**: 명령어 이름만 읽어도 "프로세스를 가져와서 → `WorkingSet64` 기준 내림차순으로 정렬하고 → 앞의 5개에서 `Name`과 `WorkingSet64` 속성만 선택한다"는 의도가 자연어처럼 읽힙니다.
3. **추가 변환이 쉽습니다**: 여기서 끝내지 않고 뒤에 `| ConvertTo-Json`이나 `| Export-Csv -Path report.csv`만 붙이면 즉시 JSON API 응답이나 엑셀용 CSV 파일로 바꿀 수 있습니다.

물론 PowerShell에서 텍스트 기반 외부 도구(`git`, `docker`, `kubectl`, `curl` 등)도 그대로 실행할 수 있습니다. 즉, 객체의 장점을 취하면서도 기존 CLI 생태계를 버리지 않고 함께 활용할 수 있다는 점이 큰 강점입니다.

### 한눈에 보는 Bash · PowerShell · Python 비교

실무에서 자주 함께 언급되는 세 도구의 강점을 비교해 보면 PowerShell을 언제 선택하면 좋은지 명확해집니다.

| 기준 | Bash | PowerShell 7 | Python |
| --- | --- | --- | --- |
| **주 용도** | Linux/Unix 셸 조작, 간단한 파이프라인 | 크로스플랫폼 인프라·클라우드·데이터 자동화 | 범용 프로그래밍, 웹/데이터/AI |
| **파이프라인 데이터** | 평문 텍스트 스트림 | **.NET 객체 스트림** | (셸 파이프라인 아님) |
| **구조화 데이터 처리** | `jq`, `awk` 등 외부 도구 조합 | `ConvertFrom-Json`, `Import-Csv` 기본 내장 | `json`, `csv` 표준 라이브러리 |
| **대화형 셸 사용성** | 매우 뛰어남 | 매우 뛰어남 (`Tab`, 예측 자동 완성) | 제한적(REPL 용도) |

정리하면 **대화형 명령 실행과 자동화 스크립트를 하나의 일관된 문법으로 다루고 싶을 때**, 그리고 JSON·CSV·REST API·시스템 객체를 깔끔하게 연결해야 할 때 PowerShell 7이 특히 빛을 발합니다.

## 1.4 PowerShell이 활약하는 영역

PowerShell은 과거처럼 "Windows Active Directory 관리용 도구"에 머물지 않습니다. 오늘날 PowerShell 7은 다양한 분야에서 실무 표준 도구로 쓰이고 있습니다.

### 1. 크로스플랫폼 시스템 자동화

Windows 서버의 이벤트 로그·서비스·레지스트리 관리는 물론, Linux와 macOS 서버의 파일 정리, 프로세스 모니터링, 로그 분석, 스케줄링 작업을 **하나의 언어**로 통합할 수 있습니다.

### 2. 클라우드와 DevOps

Microsoft Azure의 공식 관리 모듈(`Az`)과 Microsoft 365 관리 도구는 PowerShell을 일급 시민으로 지원합니다. AWS(`AWS.Tools`), VMware(`PowerCLI`), Kubernetes 생태계와도 폭넓게 연동됩니다. 또한 GitHub Actions와 Azure DevOps 파이프라인에서 `pwsh` 스텝을 사용하면 Windows·Linux·macOS 러너 어디서나 동일한 빌드·배포 스크립트를 재사용할 수 있습니다.

### 3. 데이터 처리와 REST API 통합

PowerShell은 CSV, JSON, XML 데이터를 내장 cmdlet만으로 손쉽게 객체로 변환하거나 역직렬화할 수 있습니다. `Invoke-RestMethod` cmdlet은 HTTP 요청을 보내고 응답 JSON을 즉시 PowerShell 객체로 돌려주므로, 별도의 서드파티 라이브러리 설치 없이도 Slack 웹훅 알림, GitHub API 조회, 사내 모니터링 API 연동 스크립트를 빠르게 작성할 수 있습니다.

### 4. 테스트 가능한 인프라 도구 개발

간단한 일회성 스크립트와 달리, 팀이 오래 유지보수하는 자동화 도구는 안정성이 중요합니다. PowerShell은 파라미터 검증, 상세한 도움말 주석, 모듈 패키징, 그리고 **Pester**라는 성숙한 테스트 프레임워크를 기본 생태계로 갖추고 있습니다.

## 1.5 첫 PowerShell 명령어 맛보기

2장에서 환경을 본격적으로 설정하기 전에, PowerShell 7이 어떤 느낌으로 동작하는지 몇 가지 짧은 예제로 맛보겠습니다.

### 현재 날짜와 시간 다루기

```powershell
# 현재 날짜/시간 객체 가져오기
$now = Get-Date
$now

# 객체의 속성 접근 (연도, 요일)
$now.Year
$now.DayOfWeek

# 메서드 호출 (7일 뒤 날짜 계산)
$now.AddDays(7)
```

실행 결과(예시):

```text
2026년 12월 22일 화요일 오후 8:30:15
2026
Tuesday
2026년 12월 29일 화요일 오후 8:30:15
```

단순히 날짜를 "글자"로 출력하는 것이 아니라 `System.DateTime` 객체로 다루기 때문에, `.Year`, `.DayOfWeek` 같은 속성에 바로 접근하고 `.AddDays(7)` 같은 메서드로 날짜 계산을 안전하게 수행할 수 있습니다.

### 현재 디렉터리에서 큰 파일 찾아 JSON으로 변환하기

```powershell
Get-ChildItem -File |
    Where-Object { $_.Length -gt 1KB } |
    Sort-Object -Property Length -Descending |
    Select-Object -First 3 -Property Name, Length, LastWriteTime |
    ConvertTo-Json
```

실행 결과(예시):

```json
[
  {
    "Name": "access.log",
    "Length": 482910,
    "LastWriteTime": "2026-12-22T18:10:04.1234567+09:00"
  },
  {
    "Name": "report.csv",
    "Length": 15240,
    "LastWriteTime": "2026-12-21T09:42:11.9876543+09:00"
  },
  {
    "Name": "config.json",
    "Length": 2048,
    "LastWriteTime": "2026-12-20T14:05:33.5551234+09:00"
  }
]
```

> **참고**: 파이프라인의 각 명령어에 쓰인 `$_`는 현재 파이프라인을 통과 중인 객체 하나를 가리킵니다. 4장에서 객체 파이프라인과 함께 자세히 살펴봅니다.

### 별도 파서 없이 간단한 계산과 문자열 보간

```powershell
# 크기 계산과 단위 리터럴(KB, MB, GB) 지원
$bytes = 256MB
"256MB는 {0:N0} 바이트입니다." -f $bytes

# 표현식 기반 문자열 보간
$files = Get-ChildItem -File
"현재 폴더의 파일 개수는 $($files.Count)개입니다."
```

실행 결과(예시):

```text
256MB는 268,435,456 바이트입니다.
현재 폴더의 파일 개수는 12개입니다.
```

`256MB`처럼 단위를 바로 숫자로 인식하는 리터럴은 용량 계산이 잦은 시스템 관리 업무에서 매우 편리합니다.

## 1.6 자주 겪는 오해와 주의할 점

PowerShell을 처음 접하는 개발자들이 자주 품는 오해를 미리 짚어 두면 학습 속도가 훨씬 빨라집니다.

### 오해 1: "PowerShell은 Windows에서만 쓸 수 있다."

아닙니다. 2016년 오픈소스화 이후 PowerShell은 Linux(Ubuntu, Debian, RHEL, Alpine 등)와 macOS(Intel·Apple Silicon)를 공식 지원합니다. `pwsh`를 설치하면 동일한 스크립트를 세 운영체제에서 실행할 수 있습니다. 물론 Windows 전용 기술(예: 레지스트리, Windows 서비스, WMI/CIM)은 Windows에서만 동작하지만, 파일 처리·텍스트/데이터 처리·REST API·클라우드 관리 등 대부분의 작업은 크로스플랫폼으로 동작합니다.

### 오해 2: "`ls`, `cat`, `cd`, `curl`을 치면 Linux 명령어가 실행된다."

**Windows 환경에서는 주의해야 합니다!** PowerShell에는 기존 CLI 사용자의 적응을 돕기 위해 `ls` → `Get-ChildItem`, `cat` → `Get-Content`, `cd` → `Set-Location` 같은 **별칭(Alias)**이 기본 정의되어 있습니다. 하지만 별칭은 이름만 같을 뿐 실제 동작과 옵션은 PowerShell cmdlet을 따릅니다. 따라서 Windows에서 `ls -la`를 입력하면 오류가 발생합니다.

> **참고**: Linux와 macOS의 PowerShell 7에서는 `ls`, `cat` 같은 기본 별칭이 OS의 네이티브 명령어와 충돌하지 않도록 일부 제거되어 있습니다. 따라서 스크립트 파일을 작성할 때는 운영체제에 따라 결과가 달라지지 않도록 항상 `Get-ChildItem`, `Get-Content` 같은 **정식 cmdlet 이름**을 사용하세요.

### 오해 3: "PowerShell은 파이프라인이 복잡하고 외울 게 너무 많다."

처음에는 `Get-ChildItem` 같은 긴 이름이 낯설고 번거롭게 느껴질 수 있습니다. 하지만 몇 분만 써 보면 규칙이 워낙 일관적이어서 오히려 외울 것이 줄어든다는 사실을 깨닫게 됩니다. 게다가 터미널에서 `Tab` 자동 완성과 예측 IntelliSense를 켜면 긴 명령어를 끝까지 직접 입력하는 일은 거의 없습니다.

### 오해 4: "PowerShell은 대소문자를 구분한다."

PowerShell은 기본적으로 **대소문자를 구분하지 않습니다(case-insensitive)**. 명령어 이름(`get-process` vs `Get-Process`), 변수 이름(`$Name` vs `$name`), 문자열 비교 연산자(`-eq`) 모두 기본적으로 대소문자를 가리지 않습니다. 다만 Linux/macOS의 파일 시스템 경로는 OS 특성상 대소문자를 구분하므로 주의해야 합니다. 또한 가독성을 위해 코드에서는 `Get-Process`처럼 **PascalCase**를 유지하는 것이 표준 관례입니다.

---

## 요약

- PowerShell은 제프리 스노버의 Monad Manifesto에서 출발한 **.NET 객체 기반** 크로스플랫폼 셸이자 자동화 언어입니다.
- **Windows PowerShell 5.1**(`powershell.exe`)은 Windows 전용 레거시이며, 신규 개발과 크로스플랫폼 자동화는 **PowerShell 7**(`pwsh`)을 기준으로 합니다.
- 텍스트 스트림을 파싱해야 하는 전통적인 셸과 달리, PowerShell 파이프라인은 타입이 보존된 **.NET 객체**를 주고받아 안정적이고 가독성 높은 자동화 코드를 작성할 수 있습니다.
- PowerShell은 **일관성(`Verb-Noun`)**, **발견 가능성(도움말과 객체 탐색)**, **점진적 확장성(한 줄 명령 → 함수 → 모듈)**을 핵심 설계 원칙으로 삼습니다.
- 스크립트에서는 OS 간 호환성과 가독성을 위해 `ls`, `cat` 같은 별칭 대신 정식 cmdlet 이름을 사용하는 것이 좋습니다.

## 연습문제

1. 자신의 컴퓨터에서 실행 중인 PowerShell 창을 열고 `$PSVersionTable`을 입력해 보세요. `PSVersion`과 `PSEdition` 값을 확인하여 Windows PowerShell 5.1인지 PowerShell 7인지 판별해 보세요.
2. 텍스트 기반 파이프라인(Bash의 `ps aux | awk ...`)과 객체 기반 파이프라인(PowerShell의 `Get-Process | Sort-Object WorkingSet64`)의 장단점을 각각 두 가지씩 정리해 보세요.
3. PowerShell 7에서 `Get-Alias ls`, `Get-Alias cd`, `Get-Alias cat`을 실행해 보세요(Linux/macOS에서는 결과가 없을 수 있습니다). Windows에서 `ls -la`가 실패하는 이유를 별칭과 연결 지어 설명해 보세요.
4. `Get-Date`의 반환 객체에서 오늘 날짜로부터 **100일 뒤의 요일**을 출력하는 한 줄 명령어를 작성해 보세요. (힌트: `(Get-Date).AddDays(100).DayOfWeek`)
5. 다음 명령어가 어떤 결과를 만드는지 실행하기 전에 먼저 예측해 보고, 직접 실행해 결과를 확인해 보세요.
   ```powershell
   Get-ChildItem -File | Select-Object -First 5 -Property Name, Length | ConvertTo-Json
   ```

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정(pwsh)과 도움말 시스템 ▶](ch02-개발환경설정과도움말시스템.md)
