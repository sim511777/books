# 2장. 개발 환경 설정과 IEx 첫걸음

📖 [◀ 이전: 1장. Elixir란 무엇인가](ch01-Elixir란무엇인가.md) | [목차](00-목차.md) | [다음: 3장. 기본 자료형과 불변성 ▶](ch03-기본자료형과불변성.md)

---

새로운 프로그래밍 언어를 배우는 가장 빠른 방법은 직접 코드를 입력하고 결과를 눈으로 확인하는 것입니다. Elixir는 설치가 비교적 간편하며, 별도의 IDE 없이도 강력한 대화형 셸 **IEx(Interactive Elixir)**와 빌드 도구 **Mix**를 기본으로 제공합니다.

이 장에서는 운영체제별 Elixir 1.17+ 및 Erlang/OTP 27+ 설치 방법, 버전 관리 도구(`mise`/`asdf`) 활용법, 에디터 설정, 그리고 Elixir 학습의 든든한 동반자인 IEx 사용법을 차근차근 익혀 보겠습니다. 마지막에는 첫 번째 스크립트(`.exs`)와 컴파일 파일(`.ex`)을 작성하고 실행해 보며 두 파일 형식의 차이까지 확실히 짚고 넘어가겠습니다.

---

## 2.1 Elixir와 Erlang/OTP 설치하기

Elixir는 Erlang VM(BEAM) 위에서 동작하므로 **Erlang/OTP**가 함께 설치되어야 합니다. 대부분의 공식 설치 방법은 호환되는 Erlang/OTP 버전을 자동으로 설치해 줍니다.

이 책의 예제는 **Elixir 1.17 이상(권장: Erlang/OTP 27 이상)**을 기준으로 작성되었습니다.

### macOS에서 설치 (Homebrew)

Homebrew를 사용한다면 터미널에서 한 줄로 설치할 수 있습니다.

```bash
brew update
brew install elixir
```

### Windows에서 설치 (winget / Chocolatey / Scoop)

Windows에서는 공식 인스톨러를 다운로드하거나 패키지 관리자를 사용할 수 있습니다. PowerShell에서 `winget`으로 설치하는 방법은 다음과 같습니다.

```powershell
winget install Elixir.Elixir
```

또는 Chocolatey나 Scoop을 사용할 수도 있습니다.

```powershell
# Chocolatey
choco install elixir

# Scoop
scoop install erlang elixir
```

> **참고**: Windows에서 `winget`이나 인스톨러로 설치한 뒤에는 새 터미널 창을 열어야 `PATH` 환경 변수가 반영됩니다.

### Linux(Ubuntu/Debian)에서 설치

배포판 기본 저장소의 Elixir 버전은 오래된 경우가 많으므로, 최신 버전을 쓰려면 아래 버전 관리 도구나 Erlang Solutions 저장소(또는 공식 사전 빌드 바이너리)를 권장합니다.

### 실무 권장: `mise` 또는 `asdf`로 버전 관리하기

실무에서는 프로젝트마다 서로 다른 Elixir와 Erlang/OTP 버전을 요구하는 일이 흔합니다. 이때 **mise**(Rust로 작성된 빠른 통합 버전 관리자)나 **asdf**를 사용하면 프로젝트별로 버전을 손쉽게 전환할 수 있습니다.

```bash
# mise 사용 예시 (macOS / Linux)
mise use --global erlang@27.1
mise use --global elixir@1.17.3-otp-27
```

버전 이름에 `-otp-27`이 붙어 있는 점에 주목하세요. Elixir는 컴파일된 Erlang/OTP 메이저 버전에 맞춰 빌드된 아카이브를 사용해야 최적의 호환성을 보장합니다.

### 설치 확인하기

설치가 끝났다면 터미널에서 다음 명령을 실행해 버전을 확인하세요.

```bash
elixir --version
```

다음과 비슷한 출력이 나타나면 성공입니다.

```text
Erlang/OTP 27 [erts-15.1.2] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Elixir 1.17.3 (compiled with Erlang/OTP 27)
```

여기서 함께 설치되는 핵심 실행 파일은 세 가지입니다.

| 명령어 | 역할 |
| --- | --- |
| `elixir` | Elixir 스크립트(`.exs`) 실행 및 런타임 호출 |
| `elixirc` | Elixir 소스 파일(`.ex`)을 `.beam` 바이트코드로 컴파일 |
| `iex` | 대화형 Elixir 셸(REPL) 실행 |
| `mix` | 프로젝트 생성, 의존성 관리, 컴파일, 테스트, 포맷팅 등 통합 빌드 도구 |

---

## 2.2 에디터와 개발 환경 설정

메모장으로도 Elixir 코드를 작성할 수 있지만, 구문 강조·자동 완성·타입 힌트·저장 시 자동 포맷팅을 지원하면 학습 효율이 크게 높아집니다.

### VS Code 설정 (가장 추천)

1. Visual Studio Code를 엽니다.
2. 확장 마켓플레이스에서 **ElixirLS: Elixir support and debugger** 확장을 설치합니다.
3. 설정(`settings.json`)에 저장 시 자동 포맷 옵션을 추가하면 Elixir 커뮤니티 표준 스타일을 자연스럽게 익힐 수 있습니다.

```json
{
  "editor.formatOnSave": true,
  "[elixir]": {
    "editor.defaultFormatter": "JakeBecker.elixir-ls"
  }
}
```

Elixir에는 공식 코드 포맷터(`mix format`)가 기본 내장되어 있습니다. 다른 언어처럼 팀마다 들여쓰기나 괄호 스타일로 논쟁할 필요가 거의 없습니다.

> **참고**: Elixir 커뮤니티에서는 코드 스타일을 일관되게 유지하기 위해 **들여쓰기 2칸(스페이스)**을 표준으로 사용합니다.

---

## 2.3 IEx(Interactive Elixir) 첫걸음

터미널에 `iex`를 입력하면 Elixir의 대화형 셸이 열립니다.

```text
Erlang/OTP 27 [erts-15.1.2] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Interactive Elixir (1.17.3) - press Ctrl+C to exit (type h() for help)
iex(1)>
```

프롬프트의 `iex(1)>`에서 숫자 `1`은 현재 입력 순서를 뜻합니다. 간단한 수식과 출력을 실행해 보겠습니다.

```elixir
iex(1)> 1 + 2 * 3
7
iex(2)> IO.puts("안녕하세요, Elixir!")
안녕하세요, Elixir!
:ok
iex(3)> "Elixir" <> " " <> "1.17+"
"Elixir 1.17+"
```

`IO.puts/1`을 실행하면 화면에 문자열이 출력된 다음 마지막 줄에 `:ok`가 나타납니다. IEx는 모든 표현식의 **반환값**을 항상 출력하기 때문입니다. `IO.puts/1`은 화면에 출력하는 부수 효과를 수행한 뒤 성공을 뜻하는 아톰 `:ok`를 반환합니다.

### IEx에서 빠져나오는 방법

IEx를 종료하는 가장 일반적인 방법은 `Ctrl + C`를 두 번 누르는 것입니다. macOS나 Linux에서는 `Ctrl + \`도 사용할 수 있습니다. 한 번만 누르면 BREAK 메뉴가 나타나는데, 여기서 `a`를 입력하고 Enter를 누르면 즉시 종료됩니다.

---

## 2.4 IEx를 200% 활용하는 필수 헬퍼 함수

IEx는 단순한 계산기가 아닙니다. 문서 검색, 타입 확인, 모듈 재컴파일, 이전 값 재사용 등 강력한 헬퍼 기능을 기본으로 제공합니다. 이 헬퍼들은 앞으로 모든 장을 학습할 때 계속 유용하게 쓰입니다.

### 1) `h/1` — 공식 문서 즉시 조회

Elixir는 문서화 문화가 매우 잘 되어 있습니다. 궁금한 모듈이나 함수가 있으면 브라우저를 열 필요 없이 `h` 헬퍼로 바로 확인하세요.

```elixir
iex(1)> h Enum.map
# Enum.map/2의 상세 설명, 시그니처, 예제 코드가 컬러로 출력됩니다.

iex(2)> h String.trim/1
# 특정 함수 인자 수(arity)를 지정해 조회할 수도 있습니다.
```

여기서 `Enum.map/2`처럼 함수 이름 뒤에 붙는 `/2`는 **애리티(arity)**라고 하며, 그 함수가 받는 **인자의 개수**를 뜻합니다. Elixir에서는 이름이 같아도 인자 개수가 다르면 완전히 다른 함수로 취급합니다.

### 2) `i/1` — 값의 내부 정보와 타입 검사

변수가 어떤 자료형인지, 내부 표현이 어떻게 생겼는지 궁금할 때는 `i` 헬퍼를 사용합니다.

```elixir
iex(1)> i "hello"
Term
  "hello"
Data type
  BitString
Byte size
  5
Description
  This is a string: a UTF-8 encoded binary. It's printed surrounded by
  "double quotes" because all UTF-8 encoded code points in it are printable.
Raw representation
  <<104, 101, 108, 108, 111>>
Reference modules
  String, :binary
Implemented protocols
  Collectable, Enumerable, IEx.Info, Inspect, List.Chars, String.Chars
```

`Data type`, `Byte size`, 구현된 프로토콜, 참고해야 할 모듈(`String`, `:binary`)까지 한눈에 볼 수 있어 디버깅과 학습에 매우 유용합니다.

### 3) `v/0`과 `v/1` — 이전 결과 재사용

방금 계산한 결과를 변수에 담아 두지 않았더라도 `v()`로 바로 꺼내 쓸 수 있습니다.

```elixir
iex(1)> 10 * 25
250
iex(2)> v() + 50
300
iex(3)> v(1) * 2
500
```

`v()`는 바로 직전 결과를, `v(1)`은 1번 프롬프트의 결과를 반환합니다.

### 4) `t/1`, `b/1`, `exports/1` — 타입과 모듈 탐색

```elixir
iex(1)> exports(Map)
# Map 모듈이 외부에 공개한 모든 함수와 애리티 목록을 출력합니다.

iex(2)> t Enum
# Enum 모듈에 정의된 타입 스펙을 확인합니다.

iex(3)> b GenServer
# GenServer 비헤이비어의 콜백 목록을 확인합니다.
```

### 5) `c/1`, `r/1`, `clear/0` — 컴파일, 리로드, 화면 정리

- `c("hello.exs")` 또는 `c("math.ex")`: 파일을 IEx 안에서 바로 컴파일하고 메모리에 불러옵니다.
- `r(MyModule)`: 수정한 모듈을 IEx를 끄지 않고 다시 컴파일해 반영합니다.
- `clear()`: 터미널 화면을 깨끗이 지웁니다.

### 6) 자동 완성과 `#iex:break`

- 입력 도중 `Tab` 키를 누르면 모듈명과 함수명을 자동 완성해 줍니다.
- 따옴표를 닫지 않거나 `do`를 쓰고 `end`를 빼먹어 `...(1)>` 상태로 갇혔다면 `#iex:break`를 입력하고 Enter를 누르면 현재 입력을 깔끔하게 취소하고 `iex(1)>`로 돌아옵니다.

```elixir
iex(1)> "닫히지 않은 문자열
...(1)> #iex:break
** (TokenMissingError) iex:1: incomplete expression
iex(1)>
```

| IEx 헬퍼 | 설명 | 사용 예 |
| --- | --- | --- |
| `h` | 모듈/함수의 문서 조회 | `h String.split/2` |
| `i` | 값의 자료형 및 내부 정보 출력 | `i [1, 2, 3]` |
| `v` | 이전 프롬프트의 평가 결과 참조 | `v()`, `v(3)` |
| `exports` | 모듈의 공개 함수 목록 확인 | `exports(Enum)` |
| `c` / `r` | 파일 컴파일 / 모듈 재로드 | `c("app.ex")`, `r(App)` |
| `clear` | 콘솔 화면 지우기 | `clear()` |
| `#iex:break` | 미완성 여러 줄 입력 취소 | `#iex:break` |

### `.iex.exs`로 나만의 IEx 환경 꾸미기

홈 디렉터리(`~/.iex.exs`)나 프로젝트 루트에 `.iex.exs` 파일을 만들어 두면 IEx가 시작될 때마다 자동으로 실행됩니다. 자주 쓰는 별칭(`alias`)이나 헬퍼 설정을 넣어 두면 편리합니다.

```elixir
# ~/.iex.exs 예시
IEx.configure(
  colors: [enabled: true],
  inspect: [pretty: true, limit: 50]
)
```

---

## 2.5 첫 번째 Elixir 프로그램: `.exs` vs `.ex`

Elixir 소스 파일에는 두 가지 확장자가 있습니다.

- **`.exs` (Elixir Script)**: 메모리에서 즉시 해석·컴파일되어 실행되며 디스크에 `.beam` 파일을 남기지 않습니다. 간단한 스크립트, 테스트 파일(`*_test.exs`), 설정 파일(`config.exs`), 일회성 연습 코드에 사용합니다.
- **`.ex` (Elixir Source)**: `elixirc`나 `mix compile`을 통해 `.beam` 바이트코드 파일로 컴파일됩니다. 실제 애플리케이션의 모듈과 라이브러리 코드에 사용합니다.

### 스크립트 파일(`.exs`) 작성하고 실행하기

작업 폴더를 하나 만들고 `hello.exs` 파일을 작성해 보겠습니다.

```elixir
# hello.exs
IO.puts("안녕하세요! Elixir의 세계에 오신 것을 환영합니다.")

name = IO.gets("이름을 입력하세요: ") |> String.trim()
IO.puts("반갑습니다, #{name}님! 현재 시각(UTC)은 #{DateTime.utc_now()} 입니다.")
```

터미널에서 `elixir` 명령으로 실행합니다.

```bash
elixir hello.exs
```

실행 결과 예시는 다음과 같습니다.

```text
안녕하세요! Elixir의 세계에 오신 것을 환영합니다.
이름을 입력하세요: 민수
반갑습니다, 민수님! 현재 시각(UTC)은 2026-01-15 09:30:12.345678Z 입니다.
```

`IO.gets/1`은 사용자의 입력을 줄바꿈 문자(`\n`)까지 포함해 읽어오므로, `String.trim/1`을 연결해 앞뒤 공백과 줄바꿈을 깔끔하게 제거했습니다.

### 컴파일 파일(`.ex`) 작성하고 컴파일하기

이번에는 모듈을 정의한 `calculator.ex` 파일을 만들어 보겠습니다.

```elixir
# calculator.ex
defmodule Calculator do
  @moduledoc """
  기본 산술 연산을 제공하는 예제 모듈입니다.
  """

  def add(a, b), do: a + b
  def multiply(a, b), do: a * b
end
```

터미널에서 `elixirc`로 컴파일합니다.

```bash
elixirc calculator.ex
```

명령이 끝나면 현재 디렉터리에 `Elixir.Calculator.beam`이라는 파일이 생성됩니다. Elixir가 모든 모듈 이름 앞에 내부적으로 `Elixir.` 접두어를 붙여 Erlang 모듈 이름과 충돌하지 않도록 관리하기 때문입니다.

이제 같은 디렉터리에서 `iex`를 실행하면 컴파일된 `Calculator` 모듈을 곧바로 호출할 수 있습니다.

```elixir
iex(1)> Calculator.add(10, 25)
35
iex(2)> Calculator.multiply(6, 7)
42
```

> **참고**: 실제 프로젝트에서는 매번 `elixirc`를 직접 실행하지 않고 `mix` 빌드 도구를 사용합니다. `mix`는 의존성 관리, 컴파일, 테스트, 릴리스까지 한 번에 처리해 주며 17장에서 자세히 다룹니다.

---

## 2.6 주석, 명명 규칙, 기본 출력

본격적으로 문법을 배우기 전에 Elixir의 기본 표기 규칙 몇 가지를 미리 익혀 두면 코드가 훨씬 잘 읽힙니다.

### 주석(Comments)

Elixir는 `#`으로 시작하는 한 줄 주석만 지원합니다. 여러 줄을 주석 처리할 때는 각 줄 앞에 `#`을 붙이거나, 문서 목적이라면 `@moduledoc` / `@doc` 속성을 사용합니다.

```elixir
# 한 줄 주석입니다.
x = 42 # 코드 오른쪽에도 작성할 수 있습니다.
```

### 명명 규칙(Naming Conventions)

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 모듈 이름 | `PascalCase` (대문자 시작) | `UserService`, `OrderItem` |
| 함수 / 변수 이름 | `snake_case` (소문자 시작) | `calculate_total`, `user_name` |
| 불리언 반환 함수 | 끝에 `?` 붙이기 (관례) | `valid?`, `empty?`, `admin?` |
| 예외 발생 가능 함수 | 끝에 `!` 붙이기 (관례) | `File.read!`, `Map.fetch!` |
| 미사용 변수 | 앞에 `_` 붙이기 | `_unused`, `_reason` |

특히 `?`와 `!`로 끝나는 함수 이름은 Elixir를 포함한 함수형 커뮤니티의 아주 좋은 관례입니다.

- `File.read("data.txt")`: 성공 시 `{:ok, content}`, 실패 시 `{:error, reason}` 튜플을 반환합니다.
- `File.read!("data.txt")`: 성공 시 `content` 문자열을 그대로 반환하고, 실패 시 예외(`File.Error`)를 발생시킵니다.

이처럼 함수 이름만 보아도 반환 형태와 실패 처리 방식을 예측할 수 있습니다.

### 값을 출력하는 두 가지 도구: `IO.puts/1` vs `IO.inspect/2`

- `IO.puts/1`: **문자열**(또는 `String.Chars` 프로토콜을 구현한 값)을 사람이 읽기 좋게 출력하고 `:ok`를 반환합니다. 리스트나 맵을 그대로 넣으면 에러가 나거나 의도치 않은 출력이 나올 수 있습니다.
- `IO.inspect/2`: **모든 자료형**을 디버깅용 표현으로 출력하고 **원본 값을 그대로 반환**합니다.

`IO.inspect/2`가 원본 값을 반환한다는 성질 덕분에 파이프 중간에 끼워 넣어 값을 엿보기에도 매우 좋습니다.

```elixir
# 파이프 중간 상태를 디버깅할 때 IO.inspect 활용
[1, 2, 3, 4]
|> Enum.map(fn x -> x * 2 end)
|> IO.inspect(label: "2배 변환 후")
|> Enum.sum()
```

출력 결과는 다음과 같습니다.

```text
2배 변환 후: [2, 4, 6, 8]
20
```

`label:` 옵션을 붙이면 여러 군데에 디버깅 출력을 넣어도 어느 단계의 값인지 한눈에 구분할 수 있습니다.

---

## 요약

- Elixir 1.17+는 Erlang/OTP 27+ 위에서 동작하며, 실무에서는 `mise`나 `asdf`로 두 버전을 함께 관리하는 것이 안전합니다.
- VS Code에 **ElixirLS** 확장과 저장 시 자동 포맷팅을 설정하면 커뮤니티 표준 스타일(2칸 들여쓰기 등)을 손쉽게 지킬 수 있습니다.
- **IEx**는 학습과 디버깅의 핵심 도구이며, `h`(문서), `i`(타입 정보), `v`(이전 결과), `c`/`r`(컴파일/리로드), `#iex:break`(입력 취소)를 익혀 두면 매우 편리합니다.
- `.exs`는 실행용 스크립트(바이트코드 미생성), `.ex`는 컴파일용 소스(`.beam` 파일 생성)입니다.
- Elixir에서는 모듈은 `PascalCase`, 함수·변수는 `snake_case`, 불리언 함수는 `?`, 예외 발생 함수는 `!`로 끝내는 관례를 따릅니다.

---

## 연습문제

1. **환경 확인**: 터미널에서 `elixir --version`을 실행해 본인의 Elixir 버전과 Erlang/OTP 버전을 확인하고, `iex`를 실행해 `10 + 20 * 3`을 계산해 보세요.
2. **IEx 헬퍼 연습**: `iex`에서 다음 명령을 차례로 실행해 보고 각각의 출력을 확인해 보세요.
   - `h String.upcase/1`
   - `i "Elixir"`
   - `exports(List)`
3. **스크립트 작성**: `profile.exs` 파일을 만들어 사용자의 이름과 좋아하는 언어를 입력받은 뒤, 한 줄의 소개 문장으로 출력하는 스크립트를 작성하고 `elixir profile.exs`로 실행해 보세요.
4. **컴파일과 재사용**: `greeter.ex` 파일에 `Greeter.morning(name)` 함수를 정의하고 `elixirc greeter.ex`로 컴파일하세요. 생성된 `.beam` 파일 이름을 확인한 뒤 `iex`에서 `Greeter.morning("지민")`을 호출해 보세요.
5. **디버깅 연습**: `iex`에서 `1..5 |> Enum.map(&(&1 * &1)) |> IO.inspect(label: "제곱") |> Enum.sum()`을 실행해 보고, 왜 `IO.puts` 대신 `IO.inspect`를 파이프 중간에 써야 하는지 설명해 보세요.

---

📖 [◀ 이전: 1장. Elixir란 무엇인가](ch01-Elixir란무엇인가.md) | [목차](00-목차.md) | [다음: 3장. 기본 자료형과 불변성 ▶](ch03-기본자료형과불변성.md)
