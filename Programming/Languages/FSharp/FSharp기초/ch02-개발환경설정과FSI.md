# 2장. 개발 환경 설정과 F# Interactive(FSI)

📖 [◀ 이전: 1장. F#이란 무엇인가](ch01-FSharp란무엇인가.md) | [목차](00-목차.md) | [다음: 3장. 값, 자료형과 불변성 ▶](ch03-값자료형과불변성.md)

---

프로그래밍 언어를 가장 빨리 익히는 방법은 직접 코드를 작성하고 즉시 실행해 보며 피드백을 받는 것입니다. F#은 이 점에서 매우 쾌적한 환경을 제공합니다. 별도의 복잡한 빌드 도구 없이 **.NET SDK 하나만 설치하면** 컴파일러, 프로젝트 관리 도구(`dotnet`), 패키지 관리자(NuGet), 그리고 대화형 실행 환경인 **F# Interactive(FSI)**가 모두 함께 준비됩니다.

이 장에서는 운영체제별 .NET 8/9 SDK 설치와 에디터(VS Code + Ionide 등) 설정을 살펴보고, 첫 번째 F# 콘솔 프로젝트를 만들어 실행한 뒤, 학습 내내 가장 든든한 동반자가 될 **F# Interactive(FSI)**와 스크립트 파일(`.fsx`) 사용법을 익혀 보겠습니다.

---

## 2.1 .NET SDK 설치와 확인

F# 8은 **.NET 8 SDK(LTS)**, F# 9는 **.NET 9 SDK**에 기본 포함되어 있습니다. Windows, macOS, Linux 모두 [공식 .NET 다운로드 페이지](https://dotnet.microsoft.com/download) 또는 각 운영체제의 패키지 관리자를 통해 설치할 수 있습니다.

### 운영체제별 간편 설치

```bash
# Windows (winget)
winget install Microsoft.DotNet.SDK.8

# macOS (Homebrew)
brew install --cask dotnet-sdk

# Ubuntu / Debian Linux (예시: Ubuntu 24.04)
sudo apt-get update && sudo apt-get install -y dotnet-sdk-8.0
```

> **참고**: .NET 9와 F# 9의 최신 기능까지 실습하고 싶다면 `Microsoft.DotNet.SDK.9` 또는 `dotnet-sdk-9.0`을 설치하세요. 한 컴퓨터에 .NET 8과 .NET 9 SDK를 나란히 설치해 두고 프로젝트별로 선택할 수도 있습니다.

### 설치 확인

터미널(PowerShell, zsh, bash 등)을 새로 열고 다음 명령을 실행해 SDK 버전과 FSI가 정상 동작하는지 확인합니다.

```bash
dotnet --version
dotnet fsi --version
```

정상적으로 설치되었다면 다음과 비슷한 출력이 나타납니다.

```text
8.0.404
Microsoft (R) F# Interactive version 12.8.400.0 for F# 8.0
```

(.NET 9 환경이라면 `9.0.xxx`와 `F# 9.0`이 출력됩니다.)

---

## 2.2 에디터 및 IDE 선택

F#은 정적 타입 추론 덕분에 에디터가 마우스 커서 위에 실시간으로 추론된 타입을 보여 주는 경험이 매우 중요합니다. 대표적인 선택지는 다음 세 가지입니다.

| 에디터 / IDE | 플랫폼 | 특징 및 추천 대상 |
| :--- | :--- | :--- |
| **VS Code + Ionide** | Windows / macOS / Linux | 가볍고 무료이며 F# 커뮤니티의 표준 조합. 타입 힌트(Inlay Hints)와 FSI 연동이 뛰어남 |
| **JetBrains Rider** | Windows / macOS / Linux | 강력한 리팩터링, 디버거, NuGet UI를 갖춘 통합 IDE. 비상업용 무료 라이선스 제공 |
| **Visual Studio 2022** | Windows | .NET 생태계의 전통적 IDE. WPF/WinForms와 함께 C#/F# 솔루션을 다룰 때 유리 |

### VS Code + Ionide 설정하기

이 책에서는 크로스 플랫폼 표준인 **VS Code + Ionide** 구성을 기준으로 설명합니다.

1. VS Code를 설치한 뒤, 확장(Extensions) 탭(`Ctrl+Shift+X` / `Cmd+Shift+X`)에서 **`Ionide for F#`**를 검색해 설치합니다.
2. Ionide는 **FsAutoComplete** 언어 서버를 자동으로 구동하여 코드 자동 완성, 오류 표시, 정의로 이동, 실시간 타입 시그니처 표시(CodeLens)를 제공합니다.
3. `.fsx` 또는 `.fs` 파일에서 코드를 드래그한 뒤 **`Alt+Enter`**(macOS는 `Option+Enter`)를 누르면 선택한 코드가 VS Code 내부 **F# Interactive 터미널**로 즉시 전송되어 실행됩니다.

> **참고**: VS Code의 CodeLens나 인레이 힌트(매개변수 이름, 추론된 반환 타입 표시)를 켜 두면, 이 책의 예제를 따라 치면서 "아, 컴파일러가 이 표현식을 이런 타입으로 추론했구나"를 실시간으로 확인할 수 있어 학습 효과가 두 배 이상 높아집니다.

---

## 2.3 첫 번째 F# 콘솔 프로젝트 만들기

이제 `dotnet new` 명령으로 실제 실행 가능한 F# 콘솔 애플리케이션을 만들어 보겠습니다.

```bash
dotnet new console -lang F# -o HelloFSharp
cd HelloFSharp
dotnet run
```

명령이 끝나면 터미널에 다음이 출력됩니다.

```text
Hello from F#
```

### 프로젝트 폴더 구조 살펴보기

`HelloFSharp` 디렉터리 안에는 두 개의 핵심 파일이 생성됩니다.

- **`HelloFSharp.fsproj`**: 프로젝트 설정 파일 (대상 프레임워크, 패키지 참조, **소스 파일 컴파일 순서**)
- **`Program.fs`**: 실제 F# 소스 코드 파일

먼저 `HelloFSharp.fsproj`를 열어 봅시다.

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <Compile Include="Program.fs" />
  </ItemGroup>

</Project>
```

> **주의**: C# 프로젝트(`.csproj`)는 폴더 안의 `.cs` 파일을 자동으로 포함하고 순서를 신경 쓰지 않습니다. 반면 **F# 프로젝트(`.fsproj`)는 `<Compile Include="..." />`에 파일이 적힌 순서대로 위에서 아래로 컴파일합니다.** 새 파일 `Domain.fs`를 추가해서 `Program.fs`에서 쓰고 싶다면 반드시 `Program.fs` **위쪽**에 `Domain.fs`를 적어야 합니다.

```xml
<ItemGroup>
  <Compile Include="Domain.fs" />
  <Compile Include="Program.fs" />
</ItemGroup>
```

### `Program.fs` 수정해 보기

생성된 `Program.fs`를 열어 간단한 인사 프로그램으로 바꿔 보겠습니다.

```fsharp
// Program.fs
let greet name =
    $"안녕하세요, {name}님! F#의 세계에 오신 것을 환영합니다."

let names = [ "지민"; "현우"; "서연" ]

for name in names do
    printfn "%s" (greet name)
```

다시 `dotnet run`을 실행하면 다음과 같이 출력됩니다.

```text
안녕하세요, 지민님! F#의 세계에 오신 것을 환영합니다.
안녕하세요, 현우님! F#의 세계에 오신 것을 환영합니다.
안녕하세요, 서연님! F#의 세계에 오신 것을 환영합니다.
```

명시적인 `Main` 함수나 `class Program` 없이 파일 최상위 코드부터 바로 실행된다는 점이 매우 깔끔합니다. (물론 명령줄 인수를 받아야 할 때는 `[<EntryPoint>] let main argv = ...` 형태로 진입점을 직접 정의할 수도 있습니다. 이 부분은 18장 실전 프로젝트에서 자세히 다룹니다.)

### 자주 쓰는 `dotnet` CLI 명령어

| 명령어 | 설명 |
| :--- | :--- |
| `dotnet new console -lang F# -o MyApp` | 새 F# 콘솔 프로젝트 생성 |
| `dotnet new classlib -lang F# -o MyLib` | 새 F# 클래스 라이브러리 프로젝트 생성 |
| `dotnet build` | 프로젝트 빌드 (컴파일 오류·경고 확인) |
| `dotnet run` | 프로젝트 빌드 후 즉시 실행 |
| `dotnet add package Newtonsoft.Json` | NuGet 패키지 추가 |
| `dotnet watch run` | 파일 저장 시 자동 재빌드 및 실행 |
| `dotnet fsi` | F# Interactive 대화형 세션 시작 |
| `dotnet fsi script.fsx` | F# 스크립트 파일 실행 |

---

## 2.4 F# Interactive(FSI) 마스터하기

**F# Interactive(FSI)**는 F# 코드를 한 줄씩 또는 블록 단위로 즉시 컴파일하고 실행해 결과를 보여 주는 REPL(Read-Eval-Print Loop) 도구입니다. Python이나 Node.js의 REPL과 비슷하지만, **정적 타입 검사까지 똑같이 수행**한다는 점이 결정적 차이입니다.

### 터미널에서 FSI 실행하기

터미널에 `dotnet fsi`를 입력하면 프롬프트(`>`)가 나타납니다.

```text
$ dotnet fsi

Microsoft (R) F# Interactive version 12.8.400.0 for F# 8.0
Copyright (c) Microsoft Corporation. All Rights Reserved.

For help type #help;;

>
```

FSI에서는 입력을 마치고 실행하라는 뜻으로 **세미콜론 두 개(`;;`)**를 끝에 붙입니다.

```text
> let x = 10 + 20;;
val x: int = 30

> let square n = n * n;;
val square: n: int -> int

> square x;;
val it: int = 900

> printfn "결과는 %d입니다." it;;
결과는 900입니다.
val it: unit = ()
```

출력 결과를 자세히 읽어 보면 유용한 정보가 가득합니다.

- `val x: int = 30`: `x`라는 값이 `int` 타입으로 추론되었고 값은 `30`입니다.
- `val square: n: int -> int`: `square`는 `int` 매개변수 `n`을 받아 `int`를 반환하는 함수입니다.
- `val it: int = 900`: 이름에 묶지 않은 표현식의 결과는 자동으로 **`it`**이라는 임시 이름에 저장됩니다.
- `val it: unit = ()`: `printfn`은 화면 출력이라는 부수 효과만 수행하고 의미 있는 값을 반환하지 않으므로 `unit` 타입(`()`)을 돌려줍니다.

### 핵심 FSI 지시어(Directives)

FSI에서는 `#`으로 시작하는 특수 지시어로 세션과 외부 자원을 제어합니다.

| 지시어 | 설명 |
| :--- | :--- |
| `#help;;` | FSI 도움말 출력 |
| `#quit;;` | FSI 세션 종료 |
| `#time;;` | 이후 실행되는 모든 코드의 실행 시간(Real/CPU)과 GC 횟수 측정 토글 |
| `#load "file.fs";;` | 다른 `.fs` 또는 `.fsx` 파일을 현재 세션에 불러와 평가 |
| `#r "nuget: 패키지명";;` | NuGet 패키지를 즉시 내려받아 참조 |
| `#r "nuget: 패키지명, 버전";;` | 특정 버전의 NuGet 패키지 참조 |
| `#r "path/to/lib.dll";;` | 로컬 .NET 어셈블리(`.dll`) 직접 참조 |
| `#I "path/to/dir";;` | `#load`나 `#r`이 파일을 찾을 검색 디렉터리 추가 |

성능을 간단히 재고 싶을 때 `#time;;`은 정말 편리합니다.

```text
> #time;;
--> Timing now on

> [ 1L .. 10_000_000L ] |> List.sum;;
Real: 00:00:00.412, CPU: 00:00:00.421, GC gen0: 65, gen1: 23, gen2: 1
val it: int64 = 50000005000000L

> #time;;
--> Timing now off
```

> **참고**: `#time`을 켠 상태에서는 `Real`(실제 경과 시간)과 `CPU`(CPU 사용 시간)뿐 아니라 가비지 컬렉션(`GC gen0/1/2`) 발생 횟수까지 바로 볼 수 있습니다. 7장에서 컬렉션(`List`, `Array`, `Seq`)의 성능 차이를 직접 비교해 볼 때 아주 유용합니다.

---

## 2.5 F# 스크립트 파일(`.fsx`) 활용하기

실제 프로젝트를 매번 만들지 않고도 **`.fsx` 스크립트 파일** 하나만 작성하면 `dotnet fsi`로 곧바로 실행할 수 있습니다. 파일 안에서는 코드를 모두 파일 단위로 실행할 때 `;;`를 붙이지 않아도 되지만, VS Code에서 부분 선택 후 `Alt+Enter`로 보낼 때는 선택 영역 끝에서 자동으로 처리되므로 역시 편합니다.

### 실전 예제: `wordcount.fsx`

간단한 문장 분석 스크립트를 작성해 보겠습니다.

```fsharp
// wordcount.fsx
let sampleText =
    "F# is concise. F# is functional. F# runs on .NET!"

let words =
    sampleText.Split([| ' '; '.'; '!' |], System.StringSplitOptions.RemoveEmptyEntries)

printfn "전체 단어 수: %d" words.Length

words
|> Array.countBy (fun w -> w.ToLowerInvariant())
|> Array.sortByDescending snd
|> Array.iter (fun (word, count) -> printfn "  %-12s : %d회" word count)
```

터미널에서 다음과 같이 실행합니다.

```bash
dotnet fsi wordcount.fsx
```

실행 결과는 다음과 같습니다.

```text
전체 단어 수: 9
  f#           : 3회
  is           : 2회
  concise      : 1회
  functional   : 1회
  runs         : 1회
  on           : 1회
  net          : 1회
```

(위에서 `.`이 분리 문자로 쓰여 `.NET`의 앞쪽 점이 제거되고 `net`이 되었습니다.)

### 스크립트에서 NuGet 패키지 바로 쓰기

F# 5부터 도입된 `#r "nuget: ..."` 지시어 덕분에 `.fsproj` 없이도 외부 라이브러리를 즉시 실험할 수 있습니다. 예를 들어 F# 생태계에서 유명한 JSON 라이브러리나 `System.Text.Json`(내장) 또는 `FSharp.Data`를 아래처럼 한 줄로 불러올 수 있습니다.

```fsharp
// json_demo.fsx
#r "nuget: Newtonsoft.Json, 13.0.3"

open Newtonsoft.Json

type Book = { Title: string; Year: int }

let book = { Title = "F# 기초부터 응용까지"; Year = 2026 }
let json = JsonConvert.SerializeObject(book, Formatting.Indented)
printfn "%s" json
```

처음 실행할 때만 NuGet에서 패키지를 캐시에 내려받고, 다음부터는 즉시 실행됩니다.

---

## 2.6 `.fs` 파일과 `.fsx` 파일의 차이

개발할 때 어떤 파일 확장자를 써야 할지 헷갈리지 않도록 두 형식을 정리해 두겠습니다.

| 구분 | `.fs` (소스 파일) | `.fsx` (스크립트 파일) |
| :--- | :--- | :--- |
| **용도** | 컴파일되는 정식 애플리케이션/라이브러리 코드 | 프로토타이핑, 데이터 분석, 자동화, 학습 실험 |
| **프로젝트 파일 필요 여부** | `.fsproj` 필요 (`<Compile Include="..." />`) | 불필요 (단독 실행 가능) |
| **패키지 참조 방식** | `.fsproj`의 `<PackageReference>` | 파일 상단 `#r "nuget: ..."` |
| **다른 파일 불러오기** | `.fsproj` 컴파일 순서로 자동 연결 | `#load "other.fs"` |
| **실행 명령** | `dotnet run` | `dotnet fsi script.fsx` |

> **팁**: 3장부터 12장까지의 짧은 예제는 **`study.fsx`** 같은 스크립트 파일 하나를 열어 두고 VS Code에서 블록별로 `Alt+Enter`로 FSI에 보내며 실습하면 가장 빠릅니다. 반대로 13장 이후 모듈 구조화와 18장 실전 프로젝트에서는 `.fsproj` 기반의 정식 프로젝트를 사용합니다.

---

## 2.7 자주 겪는 초기 오류와 해결법

처음 환경을 잡을 때 흔히 마주치는 세 가지 상황을 미리 알아 두면 당황하지 않습니다.

1. **FSI에서 `;;`를 깜빡한 경우**
   - 터미널 FSI에서 `let x = 1`만 치고 Enter를 누르면 다음 줄에 `-` 프롬프트가 나타나며 추가 입력을 기다립니다. 이때 `;;`를 입력하고 Enter를 누르면 실행됩니다.
2. **`.fsproj`에 새 파일 순서를 잘못 적은 경우**
   - `error FS0039: The namespace or module '...' is not defined.` 오류가 발생한다면, 참조되는 파일이 참조하는 파일보다 `<Compile Include="..." />` 목록의 **위쪽**에 있는지 확인하세요.
3. **들여쓰기(탭 문자) 오류**
   - F#은 **스페이스(보통 4칸)** 들여쓰기를 기본으로 하며, **탭(`\t`) 문자를 허용하지 않습니다**(`error FS0058` 등). VS Code는 기본으로 탭 키를 스페이스 4칸으로 변환해 주므로 안심하셔도 됩니다.

---

## 요약

- **.NET 8/9 SDK**를 설치하면 F# 8/9 컴파일러, `dotnet` CLI, NuGet, **F# Interactive(FSI)**가 한꺼번에 설치됩니다.
- 에디터는 크로스 플랫폼 표준인 **VS Code + Ionide** 조합(또는 Rider/Visual Studio)을 권장하며, `Alt+Enter`로 코드를 즉시 FSI에 보내 실행할 수 있습니다.
- F# 프로젝트(`.fsproj`)는 `<Compile Include="..." />`에 나열된 **파일 순서대로** 위에서 아래로 컴파일합니다.
- **FSI(`dotnet fsi`)**는 정적 타입 검사를 유지하면서 대화형으로 결과를 확인하는 REPL이며, `;;`로 실행하고 `#time;;`, `#load`, `#r "nuget: ..."` 같은 지시어를 지원합니다.
- 빠른 실험과 학습에는 **`.fsx` 스크립트 파일**, 정식 빌드·배포에는 **`.fs` + `.fsproj` 프로젝트**를 사용합니다.

---

## 연습문제

1. 터미널에서 `dotnet --version`과 `dotnet fsi --version`을 실행해 현재 환경의 .NET 및 F# 버전을 확인해 보세요.
2. `dotnet new console -lang F# -o MyFirstFSharp` 명령으로 프로젝트를 만들고, 이름과 나이를 출력하는 문장으로 수정한 뒤 `dotnet run`으로 실행해 보세요.
3. `dotnet fsi`를 직접 열고 다음 표현식을 차례로 실행하며 출력되는 **이름, 타입, 값**을 기록해 보세요.
   - `let greeting = "Hello F#";;`
   - `let double x = x * 2;;`
   - `double 21;;`
   - `printfn "Done";;`
4. `hello.fsx` 파일을 만들어 `#time;;`을 켠 뒤 `[ 1 .. 100000 ] |> List.sum`을 계산하고, 실제 경과 시간(`Real`)과 GC 횟수를 확인해 보세요.
5. `.fs` 파일과 `.fsx` 파일의 차이점을 세 가지 이상 정리하고, 어떤 상황에서 각각을 선택할지 설명해 보세요.

---

📖 [◀ 이전: 1장. F#이란 무엇인가](ch01-FSharp란무엇인가.md) | [목차](00-목차.md) | [다음: 3장. 값, 자료형과 불변성 ▶](ch03-값자료형과불변성.md)
