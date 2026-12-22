# 15장. Erlang/Elixir와 JavaScript FFI 연동

📖 [◀ 이전: 14장. BEAM 동시성과 gleam/otp 액터 기초](ch14-BEAM동시성과OTP액터.md) | [목차](00-목차.md) | [다음: 16장. JSON 디코딩과 HTTP 기초 ▶](ch16-JSON디코딩과HTTP기초.md)

---

Gleam은 비교적 젊은 언어이지만, **BEAM(Erlang/Elixir)**과 **JavaScript(Node.js, Deno, Bun, 브라우저)**라는 두 거대한 생태계 위에서 실행됩니다. 수십 년간 검증된 Erlang 표준 라이브러리, Elixir 패키지, 그리고 방대한 npm 라이브러리를 그대로 가져다 쓸 수 있다는 점이 Gleam의 큰 강점입니다.

Gleam에서는 **`@external`** 어트리뷰트를 이용해 외부 언어의 함수를 호출합니다. 이를 **FFI(Foreign Function Interface)**라고 부릅니다. 이 장에서는 Erlang/Elixir와 JavaScript 각각에 대해 FFI 함수를 연결하는 방법, 두 타겟 모두를 지원하는 함수 작성법, 그리고 타입 안전성을 지키는 실무 원칙을 다룹니다.

---

## 15.1 `@external` 어트리뷰트의 기본 문법

Gleam 함수 선언 위에 `@external(타겟, "모듈", "함수명")`을 붙이면 컴파일러는 해당 타겟으로 빌드할 때 Gleam 본문 대신 지정한 외부 함수를 호출합니다.

```gleam
// Erlang 타겟에서 rand:uniform/1 호출
@external(erlang, "rand", "uniform")
pub fn random_int(max: Int) -> Int

// JavaScript 타겟에서 ./random_ffi.mjs의 randomInt 호출
@external(javascript, "./random_ffi.mjs", "randomInt")
pub fn random_int_js(max: Int) -> Int
```

하나의 Gleam 함수에 두 타겟의 `@external`을 **동시에** 붙일 수도 있습니다.

```gleam
@external(erlang, "my_app_ffi", "current_time_ms")
@external(javascript, "./my_app_ffi.mjs", "currentTimeMs")
pub fn current_time_ms() -> Int
```

호출하는 코드는 어떤 타겟에서 실행되는지 신경 쓰지 않고 `current_time_ms()`만 부르면 됩니다. 또한 `@external` 뒤에 Gleam 본문을 작성해 두면, `@external`이 지정되지 않은 다른 타겟을 위한 **기본 구현(fallback)**으로 동작합니다.

---

## 15.2 Erlang과 Elixir 함수 호출하기

### Erlang 표준 라이브러리 연동

BEAM은 `erlang`, `lists`, `maps`, `os`, `timer`, `rand`, `string` 등 수많은 내장 모듈을 제공합니다. 모듈 이름과 함수 이름을 문자열로 그대로 지정하면 됩니다.

```gleam
import gleam/int
import gleam/io

// Erlang의 erlang:phash2/1 호출 (해시값 계산)
@external(erlang, "erlang", "phash2")
pub fn hash(value: a) -> Int

// Erlang의 rand:uniform/1 호출 (1..n 사이 난수)
@external(erlang, "rand", "uniform")
pub fn random_up_to(n: Int) -> Int

// Erlang의 timer:sleep/1 호출
@external(erlang, "timer", "sleep")
pub fn sleep(milliseconds: Int) -> Nil

pub fn main() {
  let n = random_up_to(100)
  io.println("1~100 난수: " <> int.to_string(n))

  let h = hash("gleam")
  io.println("해시값: " <> int.to_string(h))
}
```

### 직접 작성한 Erlang 헬퍼 모듈(`src/*.erl`)

기존 Erlang/Elixir 함수의 반환 형태가 Gleam의 타입(`Result` 등)과 맞지 않을 때는 `src/` 디렉터리 안에 작은 Erlang 래퍼 파일(`.erl`)을 두는 것이 가장 깔끔합니다.

`src/env_ffi.erl`:

```erlang
-module(env_ffi).
-export([get_env/1]).

get_env(Name) ->
    case os:getenv(binary_to_list(Name)) of
        false -> {error, nil};
        Value -> {ok, list_to_binary(Value)}
    end.
```

`src/main.gleam`:

```gleam
import gleam/io

@external(erlang, "env_ffi", "get_env")
pub fn get_env(name: String) -> Result(String, Nil)

pub fn main() {
  case get_env("HOME") {
    Ok(path) -> io.println("HOME = " <> path)
    Error(Nil) -> io.println("HOME 환경 변수가 없습니다.")
  }
}
```

Gleam 빌드 도구는 `src/` 안에 있는 `.erl` 파일을 자동으로 함께 컴파일해 줍니다.

> **참고**: 실제 프로젝트에서 환경 변수를 읽을 때는 `envoy` 같은 검증된 Hex 패키지를 사용하는 것이 간편합니다. 위 예제는 Erlang의 `false` / 문자 리스트(`charlist`)를 Gleam의 `{error, nil}` / UTF-8 바이너리(`String`)로 안전하게 변환하는 방법을 보여 주기 위한 것입니다.

### Elixir 모듈 호출하기

Elixir 모듈은 BEAM 내부에서 `Elixir.` 접두사가 붙은 아톰(atom)으로 컴파일됩니다. 따라서 `@external`의 모듈 이름에 `"Elixir.모듈명"`을 적으면 바로 호출할 수 있습니다.

```gleam
@external(erlang, "Elixir.String", "reverse")
pub fn elixir_reverse(text: String) -> String
```

단, Elixir 패키지를 의존성으로 추가하려면 프로젝트에 Elixir가 설치되어 있어야 합니다.

### Gleam ↔ Erlang 데이터 타입 대응표

FFI 경계에서 값이 어떻게 표현되는지 정확히 알아 두어야 런타임 크래시를 피할 수 있습니다.

| Gleam 타입 | Erlang 표현 | 주의 사항 |
| --- | --- | --- |
| `Int` | 정수 (`42`) | 임의 정밀도 정수 |
| `Float` | 부동소수점 (`3.14`) | IEEE 754 배정밀도 |
| `String` | UTF-8 바이너리 (`<<"hello">>`) | Erlang 문자 리스트(`"hello"`)가 **아님** |
| `Bool` | 아톰 `true` / `false` | 그대로 호환 |
| `Nil` | 아톰 `nil` | Erlang의 `ok`나 `undefined`가 아님 |
| `List(a)` | 리스트 (`[1, 2, 3]`) | 동일 구조 |
| `#(a, b)` | 튜플 (`{A, B}`) | 동일 구조 |
| `Ok(v)` / `Error(e)` | `{ok, V}` / `{error, E}` | Erlang 관례와 완벽 호환 |
| 커스텀 타입 `Foo(a)` | `{foo, A}` (인수 없는 변형은 아톰 `bar`) | 스네이크 케이스 아톰 |
| `Dict(k, v)` | 맵 (`#{k => v}`) | OTP 맵 구조 |

---

## 15.3 JavaScript 함수 호출하기

JavaScript 타겟에서는 프로젝트의 `src/` 디렉터리 안에 ES 모듈(`.mjs`) 파일을 두고 상대 경로로 연결합니다.

`src/browser_ffi.mjs`:

```javascript
export function randomInt(max) {
  return Math.floor(Math.random() * max) + 1;
}

export function currentTimeMs() {
  return Date.now();
}

export function parseNumber(text) {
  const num = Number(text);
  if (Number.isNaN(num)) {
    return { type: "error" }; // 아래에서 Ok/Error 클래스 사용 권장!
  }
  return num;
}
```

잠깐! Gleam의 `Result`, `List`, 커스텀 타입을 JavaScript에서 반환할 때는 임의의 평범한 객체가 아니라 Gleam 컴파일러가 생성한 **`gleam.mjs`**의 클래스(`Ok`, `Error`, `toList` 등)를 사용해야 합니다.

`src/math_ffi.mjs`:

```javascript
import { Ok, Error } from "./gleam.mjs";

export function parsePositive(text) {
  const value = Number(text);
  if (!Number.isFinite(value) || value <= 0) {
    return new Error("양수가 아닙니다.");
  }
  return new Ok(Math.trunc(value));
}
```

`src/main.gleam`:

```gleam
import gleam/int
import gleam/io

@external(javascript, "./math_ffi.mjs", "parsePositive")
pub fn parse_positive(text: String) -> Result(Int, String)

pub fn main() {
  case parse_positive("42") {
    Ok(n) -> io.println("파싱 성공: " <> int.to_string(n))
    Error(msg) -> io.println("실패: " <> msg)
  }
}
```

> **참고**: 하위 디렉터리(예: `src/app/math_ffi.mjs`)에서 `gleam.mjs`를 import할 때는 상대 경로를 `"../gleam.mjs"`처럼 맞추어야 합니다.

### Gleam ↔ JavaScript 데이터 타입 대응표

| Gleam 타입 | JavaScript 표현 | 주의 사항 |
| --- | --- | --- |
| `Int` / `Float` | `number` | JS에서는 정수와 실수가 모두 `number` |
| `String` | `string` | 그대로 호환 |
| `Bool` | `boolean` | `true` / `false` |
| `Nil` | `undefined` | `null`이 아님 |
| `List(a)` | `List` 연결 리스트 클래스 | JS `Array`가 아님 (`toList(arr)`로 변환) |
| `#(a, b)` | `Array` (`[a, b]`) | 고정 길이 배열 |
| `Ok(v)` / `Error(e)` | `new Ok(v)` / `new Error(e)` | `gleam.mjs`에서 import |
| 커스텀 타입 | 생성된 클래스 인스턴스 | 필드 및 생성자 이름 유지 |

JavaScript 배열을 Gleam `List`로 변환할 때는 `gleam.mjs`의 `toList` 헬퍼를 사용하고, 반대로 `List`를 JS 배열로 바꿀 때는 `list.toArray()` 메서드를 호출하면 됩니다.

---

## 15.4 불투명한 외부 타입(External Type) 선언하기

외부 라이브러리가 반환하는 복잡한 객체(예: JavaScript의 `Date`, Erlang의 `reference`나 ETS 테이블 핸들)를 Gleam에서 내부 구조를 알 필요 없이 **안전한 핸들**로만 전달하고 싶다면, 생성자 없는 타입을 선언합니다.

```gleam
// 생성자가 없으므로 Gleam 코드에서는 직접 만들 수 없고
// 오직 FFI 함수를 통해서만 생성/조작 가능
pub type JsDate

@external(javascript, "./date_ffi.mjs", "now")
pub fn now() -> JsDate

@external(javascript, "./date_ffi.mjs", "toIsoString")
pub fn to_iso_string(date: JsDate) -> String
```

이렇게 하면 외부 런타임 객체를 잘못된 타입과 섞어 쓰는 실수를 컴파일 타임에 막을 수 있습니다.

---

## 15.5 이중 타겟 모듈 설계 예제

실무에서는 한 모듈 안에서 `@external(erlang, ...)`과 `@external(javascript, ...)`을 모두 붙여, 호출자가 타겟을 전혀 의식하지 않고 코드를 작성할 수 있게 만듭니다.

```gleam
import gleam/int
import gleam/io

@external(erlang, "clock_ffi", "now_ms")
@external(javascript, "./clock_ffi.mjs", "nowMs")
pub fn now_ms() -> Int

pub fn elapsed_ms(work: fn() -> a) -> #(a, Int) {
  let start = now_ms()
  let result = work()
  let end = now_ms()
  #(result, end - start)
}

pub fn main() {
  let #(sum, ms) =
    elapsed_ms(fn() {
      let mut_ignored = 1 + 2 + 3
      mut_ignored * 10
    })

  io.println("결과: " <> int.to_string(sum) <> ", 소요: " <> int.to_string(ms) <> "ms")
}
```

이 코드는 `gleam run --target erlang`과 `gleam run --target javascript` 양쪽에서 똑같이 동작합니다.

---

## 15.6 안전한 FFI를 위한 실무 원칙

Gleam 컴파일러는 `@external` 함수의 타입 시그니처를 **그대로 신뢰**합니다. 즉, 외부 함수가 실제로는 `null`이나 문자열을 반환하는데 시그니처를 `-> Int`라고 잘못 적으면 컴파일러가 이를 잡아 주지 못합니다. 따라서 다음 원칙을 꼭 지키세요.

1. **FFI 경계를 최대한 작게 유지하기**: 외부 코드를 감싸는 얇은 어댑터 모듈 하나에만 `@external`을 모으고, 나머지 비즈니스 로직은 순수 Gleam으로 작성하세요.
2. **데이터 형태를 경계에서 즉시 변환하기**: Erlang 문자 리스트, `false`/`undefined`, JS `null`/`Array` 같은 외부 관례를 FFI 래퍼 안에서 즉시 Gleam의 `String`, `Result`, `Option`, `List`로 바꾸세요.
3. **실패 가능한 호출은 `Result`로 반환하기**: 예외를 던지거나 `false`/`undefined`를 돌려줄 수 있는 외부 함수는 반드시 `try/catch` 또는 `case`로 감싸 `Result`를 반환하게 만드세요.
4. **알 수 없는 외부 데이터는 디코더로 검증하기**: JSON이나 신뢰할 수 없는 동적 데이터를 다룰 때는 `@external`로 거짓 타입을 붙이지 말고, 다음 장(16장)에서 배울 **`gleam/dynamic/decode`**를 사용해 안전하게 검증하세요.

---

## 요약

- **`@external(erlang, "mod", "fun")`**과 **`@external(javascript, "./mod.mjs", "fun")`**로 BEAM과 JS 생태계의 함수를 직접 호출할 수 있습니다.
- 하나의 함수에 두 타겟의 `@external`을 모두 선언하면 호출부는 타겟에 독립적인 코드를 유지할 수 있습니다.
- **Erlang**에서는 `String`이 UTF-8 바이너리, `Nil`이 `nil`, `Result`가 `{ok, V}`/`{error, E}`로 대응됩니다.
- **JavaScript**에서는 `Nil`이 `undefined`, `List`가 연결 리스트 클래스, `Tuple`이 JS 배열이며, `Result` 반환 시 `gleam.mjs`의 `Ok`/`Error`를 사용해야 합니다.
- 외부 객체는 생성자 없는 타입(`pub type JsDate`)으로 선언해 타입 안전한 핸들로 다룹니다.
- FFI 경계를 얇게 유지하고 실패 가능성을 `Result`로 변환해 Gleam의 타입 안전성을 지켜야 합니다.

---

## 연습문제

1. **환경 변수 래퍼**: 본문의 `env_ffi.erl`과 짝이 되는 JavaScript 버전 `env_ffi.mjs`(`process.env[name]` 사용)를 작성하고, 두 타겟 모두 지원하는 `get_env(name: String) -> Result(String, Nil)` 함수를 선언해 보세요.
2. **리스트와 JS 배열 변환**: JavaScript FFI에서 문자열 하나를 받아 `text.split(",")` 결과를 Gleam의 `List(String)`으로 반환하는 함수를 작성해 보세요. (`gleam.mjs`의 `toList`를 반드시 사용해 보세요.)
3. **Erlang 표준 함수 연결**: Erlang의 `lists:reverse/1` 또는 `string:uppercase/1`을 `@external`로 연결해 Gleam에서 호출해 보고, 일반 타입(`Int` 등)과 다른 타입을 넘겼을 때 컴파일러가 어떻게 검사하는지 확인해 보세요.
4. **Elixir 모듈 호출**: 로컬 환경에 Elixir가 설치되어 있다면 `"Elixir.String"`의 `upcase`나 `trim` 함수를 `@external`로 호출하는 예제를 작성해 보세요.
5. **타입 불일치 위험 분석**: JavaScript 함수가 `null`을 반환할 수 있는데 Gleam 시그니처를 `-> String`으로 선언하면 어떤 문제가 발생하는지 설명하고, 이를 안전하게 고치는 방법을 작성해 보세요.

---

📖 [◀ 이전: 14장. BEAM 동시성과 gleam/otp 액터 기초](ch14-BEAM동시성과OTP액터.md) | [목차](00-목차.md) | [다음: 16장. JSON 디코딩과 HTTP 기초 ▶](ch16-JSON디코딩과HTTP기초.md)
