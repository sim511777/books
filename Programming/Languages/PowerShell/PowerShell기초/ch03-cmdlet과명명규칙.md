# 3장. cmdlet과 Verb-Noun 명명 규칙

📖 [◀ 이전: 2장. 개발 환경 설정(pwsh)과 도움말 시스템](ch02-개발환경설정과도움말시스템.md) | [목차](00-목차.md) | [다음: 4장. 객체 파이프라인 완전 정복 ▶](ch04-객체파이프라인완전정복.md)

---

Linux나 Windows 명령 프롬프트(`cmd.exe`)를 오래 다룬 분들은 `ls`, `dir`, `grep`, `awk`, `ps`, `ipconfig`, `rm`처럼 짧고 제각각인 명령어 이름에 익숙합니다. 반면 PowerShell 명령어는 `Get-ChildItem`, `Get-Process`, `Remove-Item`처럼 다소 길고 규칙적인 형태를 띱니다. 처음에는 타자 치기 번거로워 보일 수 있지만, 바로 이 **`Verb-Noun`(동사-명사)** 규칙 덕분에 PowerShell은 **학습 곡선을 극적으로 낮추고, 외우지 않아도 추측할 수 있는 언어**가 됩니다.

이 장에서는 PowerShell의 핵심 실행 단위인 **cmdlet**의 개념과 `Verb-Noun` 명명 규칙을 익히고, `Get-Command`로 필요한 명령어를 스스로 찾는 법, 파라미터 전달 방식, 파괴적인 작업을 안전하게 시뮬레이션하는 `-WhatIf`·`-Confirm`, 그리고 파일 시스템 외의 리소스까지 동일한 명령어로 다루는 **PSDrive** 개념을 살펴봅니다.

## 3.1 cmdlet이란 무엇인가

**cmdlet**(커맨드릿, command-let)은 PowerShell 환경에서 특정 작업을 수행하는 가장 작고 기본적인 내장 명령어입니다. 일반적으로 C#과 같은 .NET 언어로 컴파일된 클래스로 구현되어 있으며, 실행 결과로 평문 텍스트가 아니라 **.NET 객체**를 반환합니다.

PowerShell에서 실행할 수 있는 명령어는 사실 cmdlet 외에도 몇 가지 종류가 더 있습니다. `Get-Command`의 `CommandType` 속성으로 이를 구분할 수 있습니다.

| CommandType | 설명 | 예시 |
| --- | --- | --- |
| `Cmdlet` | .NET 클래스로 컴파일된 PowerShell 네이티브 명령어 | `Get-Process`, `Select-Object` |
| `Function` | PowerShell 스크립트 언어로 작성된 함수 | `Get-Verb`, `mkdir`, `help` |
| `Alias` | 다른 cmdlet이나 함수를 짧게 부르기 위한 별칭 | `ls`, `cd`, `gci`, `?`, `%` |
| `Application` | OS에 설치된 외부 실행 파일(`.exe`, 바이너리) | `git`, `docker`, `ping`, `python` |
| `Filter` | 파이프라인 입력을 단순하게 필터링하는 특수 함수 | (사용자 정의) |

예를 들어 아래 명령어로 각각의 타입을 직접 확인해 볼 수 있습니다.

```powershell
Get-Command Get-Process, Get-Verb, git |
    Select-Object -Property Name, CommandType, Source
```

실행 결과(예시):

```text
Name        CommandType Source
----        ----------- ------
Get-Process      Cmdlet Microsoft.PowerShell.Management
Get-Verb       Function
git         Application C:\Program Files\Git\cmd\git.exe
```

## 3.2 Verb-Noun 명명 규칙의 위력

모든 cmdlet과 잘 작성된 PowerShell 함수는 **`동사-명사(Verb-Noun)`** 형식을 따릅니다. 여기서 지켜지는 두 가지 중요한 규칙이 있습니다.

1. **동사는 승인된 표준 동사(Approved Verb)를 사용합니다.** 예를 들어 "조회"를 뜻할 때는 `List-`, `Show-`, `Fetch-`, `Read-` 등을 제멋대로 섞어 쓰지 않고 항상 `Get-`을 사용합니다.
2. **명사는 단수형(Singular)을 사용합니다.** 여러 프로세스나 여러 파일을 반환하더라도 `Get-Processes`가 아니라 **`Get-Process`**, `Get-ChildItems`가 아니라 **`Get-ChildItem`**입니다.

이 규칙이 강력한 이유는 **추론이 가능하기 때문**입니다. 프로세스를 가져오는 명령어가 `Get-Process`라는 것을 안다면, 프로세스를 중지하는 명령어가 `Stop-Process`일 것이고, 프로세스를 시작하는 명령어가 `Start-Process`일 것임을 쉽게 예측할 수 있습니다.

### 승인된 동사 목록 확인하기 (`Get-Verb`)

PowerShell에는 어떤 동사가 공식적으로 승인되어 있을까요? `Get-Verb` 명령어로 직접 확인할 수 있습니다.

```powershell
# 승인된 동사의 총 개수와 그룹별 분포 확인
Get-Verb | Group-Object -Property Group | Select-Object -Property Name, Count
```

실행 결과(예시):

```text
Name           Count
----           -----
Common            35
Data              22
Lifecycle         16
Diagnostic         7
Communications     6
Security           6
Other              8
```

### 실무에서 가장 자주 쓰는 표준 동사

| 그룹 | 동사 | 의미 및 대표 cmdlet 예시 |
| --- | --- | --- |
| **Common** | `Get` | 리소스 조회 (`Get-Process`, `Get-Content`, `Get-Date`) |
| **Common** | `Set` | 기존 리소스 속성 변경 (`Set-Location`, `Set-Content`) |
| **Common** | `New` | 새 리소스 생성 (`New-Item`, `New-Object`) |
| **Common** | `Remove` | 리소스 삭제 (`Remove-Item`, `Remove-Variable`) |
| **Common** | `Copy` / `Move` / `Rename` | 복사/이동/이름 변경 (`Copy-Item`, `Move-Item`, `Rename-Item`) |
| **Common** | `Add` / `Clear` | 추가/비우기 (`Add-Content`, `Clear-Host`, `Clear-Content`) |
| **Data** | `ConvertTo` / `ConvertFrom` | 형식 변환 (`ConvertTo-Json`, `ConvertFrom-Csv`) |
| **Data** | `Export` / `Import` | 파일 내보내기/가져오기 (`Export-Csv`, `Import-Clixml`) |
| **Data** | `Select` / `Where` / `Sort` | 필터·선택·정렬 (`Select-Object`, `Where-Object`, `Sort-Object`) |
| **Lifecycle** | `Start` / `Stop` / `Restart` | 실행 제어 (`Start-Process`, `Stop-Service`, `Restart-Service`) |
| **Diagnostic** | `Test` | 조건·연결·경로 검증 (`Test-Path`, `Test-Connection`) |
| **Diagnostic** | `Measure` | 개수·합계·실행 시간 측정 (`Measure-Object`, `Measure-Command`) |
| **Communications** | `Invoke` | 명령·API·웹 요청 호출 (`Invoke-RestMethod`, `Invoke-Command`) |

표에서 볼 수 있듯 `Get-Content`, `Set-Content`, `Add-Content`, `Clear-Content`처럼 **동사만 바꾸면 같은 대상(`Content`)에 대해 일관된 작업**을 수행할 수 있습니다.

## 3.3 Get-Command로 원하는 명령어 탐색하기

2장에서 `Get-Help`가 "알고 있는 명령어의 사용법을 찾는 도구"였다면, **`Get-Command`**는 **"원하는 일을 해 줄 명령어의 이름을 찾는 도구"**입니다.

```powershell
# 1. 특정 동사(Verb)를 사용하는 모든 명령어
Get-Command -Verb Test

# 2. 특정 명사(Noun)와 관련된 모든 명령어 (와일드카드 * 지원)
Get-Command -Noun *Process*

# 3. 동사와 명사 조건 조합: JSON 변환 관련 명령어 찾기
Get-Command -Name *Json*

# 4. 특정 모듈에 포함된 명령어 목록 보기
Get-Command -Module Microsoft.PowerShell.Utility | Select-Object -First 10

# 5. 특정 명령어의 파라미터 목록만 빠르게 보기
(Get-Command -Name Get-ChildItem).Parameters.Keys
```

실행 결과(`Get-Command -Name *Json*` 예시):

```text
CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Cmdlet          ConvertFrom-Json                                   7.4.0.0    Microsoft.PowerShell.Utility
Cmdlet          ConvertTo-Json                                     7.4.0.0    Microsoft.PowerShell.Utility
Cmdlet          Test-Json                                          7.4.0.0    Microsoft.PowerShell.Utility
```

이렇게 몇 글자만 검색하면 "JSON 문자열이 올바른지 검증하는 `Test-Json`이라는 cmdlet도 있구나" 하고 즉시 발견할 수 있습니다.

## 3.4 파라미터의 종류와 전달 방법

PowerShell의 파라미터는 대시(`-`)로 시작하며, 값을 넘기는 방식에 따라 크게 세 가지로 나뉩니다.

### 1. 명명된(Named) 파라미터

파라미터 이름과 값을 짝지어 전달하는 가장 명확한 방식입니다.

```powershell
Get-ChildItem -Path . -Filter "*.md"
```

### 2. 위치(Positional) 파라미터

자주 쓰는 첫 번째나 두 번째 파라미터는 이름을 생략하고 순서대로 값만 넘길 수 있습니다.

```powershell
# -Path와 -Filter는 위치 파라미터이므로 생략 가능
Get-ChildItem . "*.md"
```

> **참고**: 대화형 터미널에서 빠르게 타이핑할 때는 위치 파라미터가 편리하지만, **파일로 저장하는 스크립트에서는 항상 `-Path`, `-Filter`처럼 파라미터 이름을 명시**하세요. 코드를 읽는 사람이 각 인자의 의미를 추측할 필요가 없어집니다.

### 3. 스위치(Switch) 파라미터

값을 받지 않고 존재 여부만으로 `true`/`false`를 켜고 끄는 옵션입니다.

```powershell
# 하위 폴더까지 재귀 탐색(-Recurse), 파일만 출력(-File)
Get-ChildItem -Path . -Recurse -File
```

스위치 파라미터에 명시적으로 `$true`나 `$false`를 전달하고 싶을 때는 공백 대신 **콜론(`:`)**을 사용합니다.

```powershell
Get-ChildItem -Path . -Recurse:$false
```

### 4. 파라미터 이름 축약 주의

PowerShell은 다른 파라미터와 구분할 수 있는 최소 글자만 입력해도 파라미터 이름을 자동으로 인식합니다(예: `-Path` → `-Pa`). 하지만 나중에 PowerShell 새 버전에서 비슷한 이름의 파라미터가 추가되면 스크립트가 깨질 수 있으므로, 스크립트에서는 **절대 파라미터 이름을 줄여 쓰지 않는 것**이 원칙입니다.

## 3.5 안전하게 실행하는 공통 파라미터: -WhatIf와 -Confirm

시스템의 상태를 변경하거나 데이터를 삭제하는 cmdlet(예: `Remove-Item`, `Stop-Process`, `Set-Content`, `Move-Item`)에는 거의 항상 **`-WhatIf`**와 **`-Confirm`** 공통 파라미터가 달려 있습니다. 이 두 옵션은 실수로 중요한 파일을 날리거나 장애를 일으키는 사고를 막아 주는 최고의 안전장치입니다.

### `-WhatIf`: 실제로 실행하지 않고 결과 미리 보기

```powershell
# 현재 폴더의 모든 .tmp 파일을 삭제한다고 가정하고 시뮬레이션
Get-ChildItem -Path . -Filter "*.tmp" | Remove-Item -WhatIf
```

실행 결과(예시):

```text
What if: 대상 "C:\work\cache.tmp"에서 "파일 제거" 작업을 수행하고 있습니다.
What if: 대상 "C:\work\session.tmp"에서 "파일 제거" 작업을 수행하고 있습니다.
```

파일은 하나도 지워지지 않고, 실제로 명령을 실행하면 어떤 대상에 어떤 작업이 수행될지 그대로 보여줍니다. 대량 삭제나 변경 작업을 할 때는 먼저 `-WhatIf`를 붙여 결과를 눈으로 확인한 뒤, 이상이 없을 때만 `-WhatIf`를 제거하고 다시 실행하는 습관을 들이세요.

### `-Confirm`: 매 작업마다 사용자 확인 요청

```powershell
# 삭제 전 파일마다 예/아니요 확인 받기
Get-ChildItem -Path . -Filter "*.log" | Remove-Item -Confirm
```

실행하면 각 파일마다 `[Y] 예(Y) [A] 모두 예(A) [N] 아니요(N) [L] 모두 아니요(L)` 프롬프트가 표시되어 원하는 항목만 선택적으로 처리할 수 있습니다.

### 그 외 자주 쓰는 공통 파라미터

| 공통 파라미터 | 역할 |
| --- | --- |
| `-Verbose` | cmdlet 내부의 상세 진행 상황 출력 |
| `-Debug` | 디버깅용 세부 메시지 출력 |
| `-ErrorAction` | 에러 발생 시 동작 제어 (`Continue`, `Stop`, `SilentlyContinue`, `Ignore`) |
| `-ErrorVariable` | 발생한 에러 객체를 지정한 변수에 저장 |
| `-OutVariable` | 파이프라인 출력 결과를 지정한 변수에도 동시에 저장 |

`-ErrorAction`을 활용한 본격적인 에러 처리는 12장에서 깊이 있게 다룹니다.

## 3.6 별칭(Alias)과 정식 cmdlet 이름

PowerShell은 대화형 작업 속도를 높이기 위해 많은 기본 별칭(Alias)을 제공합니다.

```powershell
# 특정 별칭이 어떤 cmdlet을 가리키는지 확인
Get-Alias -Name gci, gps, gm, "?"

# 특정 cmdlet에 연결된 모든 별칭 찾기
Get-Alias -Definition Where-Object, ForEach-Object, Select-Object
```

실행 결과(예시):

```text
CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Alias           ? -> Where-Object
Alias           foreach -> ForEach-Object
Alias           % -> ForEach-Object
Alias           select -> Select-Object
Alias           where -> Where-Object
```

### 실무에서 자주 보이는 대표 별칭

| 별칭 | 정식 cmdlet 이름 | 참고 |
| --- | --- | --- |
| `gci`, `dir`, `ls` | `Get-ChildItem` | `ls`는 Linux/macOS에서 기본 제거됨 |
| `gc`, `cat`, `type` | `Get-Content` | `cat`은 Linux/macOS에서 기본 제거됨 |
| `cd`, `sl` | `Set-Location` | 디렉터리 이동 |
| `gps`, `ps` | `Get-Process` | `ps`는 Linux/macOS에서 기본 제거됨 |
| `gm` | `Get-Member` | 객체 구조 탐색 (4장 핵심 도구!) |
| `where`, `?` | `Where-Object` | 조건 필터링 |
| `foreach`, `%` | `ForEach-Object` | 각 항목 반복 처리 |
| `select` | `Select-Object` | 속성 선택·제한 |
| `sort` | `Sort-Object` | 정렬 |
| `ft` / `fl` | `Format-Table` / `Format-List` | 화면 출력 형식 지정 |

> **중요한 규칙**: 터미널에서 일회성 명령어를 빠르게 칠 때는 별칭(`gci`, `gm`, `?`, `%` 등)을 마음껏 쓰셔도 좋습니다. 하지만 **팀원들과 공유하거나 저장소에 커밋하는 `.ps1` 스크립트에는 반드시 정식 cmdlet 이름(`Get-ChildItem`, `Where-Object` 등)을 작성**하세요. VS Code의 PSScriptAnalyzer도 스크립트 안의 별칭 사용에 경고 밑줄을 그어 알려줍니다.

## 3.7 PowerShell의 프로바이더(PSProvider)와 PSDrive

PowerShell에서 파일 목록을 볼 때 쓰는 `Get-ChildItem`이 사실은 파일 시스템 전용 명령어가 아니라는 점을 알고 계셨나요? PowerShell은 계층적인 데이터 저장소를 **PSProvider**라는 추상화 계층으로 감싸 **PSDrive**처럼 노출합니다.

```powershell
Get-PSDrive
```

실행 결과(예시):

```text
Name           Used (GB)     Free (GB) Provider      Root
----           ---------     --------- --------      ----
Alias                                  Alias
C                 182.40        293.12 FileSystem    C:\
Env                                    Environment
Function                               Function
HKCU                                   Registry      HKEY_CURRENT_USER
HKLM                                   Registry      HKEY_LOCAL_MACHINE
Temp              182.40        293.12 FileSystem    C:\Users\dev\AppData\Local\Temp\
Variable                               Variable
```

이 덕분에 **환경 변수, 함수 목록, 변수 목록, Windows 레지스트리**까지 모두 파일 폴더를 다루는 것과 똑같은 `Get-ChildItem`, `Get-Item`, `Set-Location`, `Remove-Item` 명령어로 다룰 수 있습니다.

```powershell
# 환경 변수 목록 조회
Get-ChildItem -Path Env: | Select-Object -First 5

# 특정 환경 변수 값 읽기 (크로스플랫폼)
(Get-Item -Path Env:PATH).Value

# 현재 세션에 정의된 변수 목록 중 'PS'로 시작하는 항목 찾기
Get-ChildItem -Path Variable:PS*
```

이처럼 하나의 일관된 명령어 세트로 다양한 저장소를 넘나들 수 있다는 점이 PowerShell의 또 다른 매력입니다.

---

## 요약

- **cmdlet**은 PowerShell의 기본 실행 단위이며, .NET 객체를 반환합니다.
- 모든 cmdlet은 승인된 표준 동사와 단수형 명사로 구성된 **`Verb-Noun`** 명명 규칙을 따라 이름을 추측하기 쉽습니다.
- **`Get-Command`**(`-Verb`, `-Noun`, `-Name`, `-Module`)로 원하는 기능의 명령어를 손쉽게 찾을 수 있습니다.
- 스크립트에서는 가독성과 미래 호환성을 위해 **파라미터 이름을 생략하거나 축약하지 말고**, **별칭 대신 정식 cmdlet 이름**을 사용합니다.
- 상태를 변경·삭제하는 명령어를 실행할 때는 먼저 **`-WhatIf`**로 시뮬레이션하거나 **`-Confirm`**으로 안전하게 확인하세요.
- **PSProvider/PSDrive** 덕분에 파일 시스템뿐 아니라 `Env:`, `Variable:`, `Function:`, Windows 레지스트리(`HKLM:`)까지 동일한 `*-Item` cmdlet으로 다룰 수 있습니다.

## 연습문제

1. `Get-Command -Verb New`와 `Get-Command -Noun *Item*`을 실행해 각각 어떤 명령어들이 있는지 살펴보세요.
2. `Get-Verb`를 사용하여 `Diagnostic` 그룹에 속한 모든 승인된 동사를 출력하는 명령어를 작성하세요.
3. 현재 폴더에 테스트용 빈 파일 `test-1.tmp`, `test-2.tmp`를 `New-Item`으로 만든 뒤, `Remove-Item -WhatIf`로 먼저 시뮬레이션해 보고 실제로 삭제하세요.
4. `Get-Alias`를 사용하여 `cls`, `cp`, `mv`, `rm`, `echo`가 각각 어떤 정식 cmdlet을 가리키는지 확인하세요.
5. `Get-ChildItem -Path Env:`를 사용하여 현재 환경 변수 목록을 조회하고, `Name` 속성에 `PATH` 또는 `USER`가 포함된 항목만 확인해 보세요. (힌트: `Get-ChildItem -Path Env:*USER*`)

---

📖 [◀ 이전: 2장. 개발 환경 설정(pwsh)과 도움말 시스템](ch02-개발환경설정과도움말시스템.md) | [목차](00-목차.md) | [다음: 4장. 객체 파이프라인 완전 정복 ▶](ch04-객체파이프라인완전정복.md)
