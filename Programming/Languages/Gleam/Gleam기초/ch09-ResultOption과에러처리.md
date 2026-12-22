# 9장. Result, Option과 에러 처리

📖 [◀ 이전: 8장. 커스텀 타입과 레코드](ch08-커스텀타입과레코드.md) | [목차](00-목차.md) | [다음: 10장. use 표현식으로 콜백 평탄화하기 ▶](ch10-use표현식.md)

---

대부분의 명령형 언어는 실패 상황을 예외(`try`/`catch`/`throw`)나 `null` 값으로 표현합니다. 그러나 예외는 함수의 시그니처만 보아서는 어떤 오류가 발생할 수 있는지 알 수 없고, `null`은 깜빡하고 확인하지 않으면 런타임에 프로그램을 멈춰 세웁니다. **Gleam에는 예외도 없고 `null`도 없습니다.** 대신 실패 가능성과 값의 부재를 모두 **타입 시스템 안으로 끌어올린** `Result`와 `Option` 타입으로 표현합니다.

이번 장에서는 Gleam 에러 처리의 핵심인 `Result(value, error)`와 `Option(a)`의 구조, `gleam/result`와 `gleam/option` 모듈의 주요 조합 함수, 커스텀 에러 타입으로 여러 오류를 통합하는 실전 패턴, 그리고 `panic`/`todo`를 언제 쓰고 언제 피해야 하는지까지 차근차근 살펴봅니다.

---

## 1. 왜 예외와 null 대신 Result인가

예외 기반 언어에서는 파일을 열거나 문자열을 숫자로 바꾸는 함수를 호출할 때, 컴파일러가 실패 처리를 강제하지 않습니다. 반면 Gleam에서는 실패할 수 있는 모든 함수가 `Result(성공값타입, 에러타입)`을 반환합니다.

```gleam
// 표준 라이브러리 gleam/int의 parse 함수 시그니처
pub fn parse(string: String) -> Result(Int, Nil)
```

이 시그니처 하나만으로 다음 두 가지 사실을 컴파일 타임에 알 수 있습니다.

- 파싱에 성공하면 `Ok(Int)` 형태의 값이 반환됩니다.
- 파싱에 실패하면 `Error(Nil)` 형태의 값이 반환됩니다.

호출자는 `Int`를 꺼내 쓰기 전에 반드시 실패 경우(`Error`)를 어떻게 처리할지 코드에 적어야 합니다. 컴파일러가 모든 경우의 수를 검사(exhaustiveness check)해 주므로, 에러 처리를 실수로 빠뜨릴 수 없습니다.

### Result의 정의와 프렐류드

`Result`는 Gleam의 기본 내장 타입(prelude)이므로 별도의 `import` 없이 어디서나 바로 사용할 수 있습니다. 개념적으로는 8장에서 배운 커스텀 타입과 완전히 동일합니다.

```gleam
pub type Result(value, error) {
  Ok(value)
  Error(error)
}
```

성공 값은 `Ok(...)`로, 실패 값은 `Error(...)`로 감쌉니다. `value`와 `error`는 타입 변수(제네릭)로, 어떤 타입이든 자유롭게 들어갈 수 있습니다. 제네릭의 동작 원리는 11장에서 자세히 다루겠습니다.

### case로 Result 다루기

가장 기본적인 방법은 `case` 표현식으로 `Ok`와 `Error`를 패턴 매칭하는 것입니다.

```gleam
import gleam/int
import gleam/io

pub fn main() {
  print_doubled("21")
  print_doubled("hello")
}

fn print_doubled(input: String) -> Nil {
  case int.parse(input) {
    Ok(n) -> io.println("결과: " <> int.to_string(n * 2))
    Error(Nil) -> io.println("오류: '" <> input <> "'은(는) 정수가 아닙니다.")
  }
}
```

실행 결과는 다음과 같습니다.

```text
결과: 42
오류: 'hello'은(는) 정수가 아닙니다.
```

> **참고**: Gleam에서는 오류의 상세 정보가 필요 없을 때 `Nil`을 에러 타입으로 사용합니다. `Nil`은 "아무 정보도 없음"을 뜻하는 단 하나의 값이자 타입입니다. 성공할 때 돌려줄 값이 없는 함수(예: 파일 삭제, 검증 통과) 역시 `Result(Nil, String)`처럼 `Ok(Nil)`을 반환하는 것이 관례입니다.

---

## 2. gleam/result로 우아하게 조합하기

매번 `case`를 중첩해서 쓰면 코드가 오른쪽으로 깊어지고 읽기 어려워집니다. `gleam/result` 모듈은 `Result` 값을 변환하고, 이어 붙이고, 복구하는 풍부한 함수를 제공합니다.

### 주요 함수 한눈에 보기

| 함수 | 역할 | 시그니처 요약 |
| --- | --- | --- |
| `result.map` | `Ok` 내부의 값만 변환 (`Error`는 유지) | `Result(a, e), fn(a) -> b -> Result(b, e)` |
| `result.map_error` | `Error` 내부의 값만 변환 (`Ok`는 유지) | `Result(a, e), fn(e) -> f -> Result(a, f)` |
| `result.try` | 성공 시 `Result`를 반환하는 다음 단계 연결 | `Result(a, e), fn(a) -> Result(b, e) -> Result(b, e)` |
| `result.try_recover` | 실패 시 `Result`를 반환하는 복구 로직 실행 | `Result(a, e), fn(e) -> Result(a, f) -> Result(a, f)` |
| `result.unwrap` | `Ok` 값을 꺼내고, `Error`면 기본값 반환 | `Result(a, e), a -> a` |
| `result.lazy_unwrap` | `Error`일 때만 함수를 호출해 기본값 계산 | `Result(a, e), fn() -> a -> a` |
| `result.or` | 첫 번째가 `Error`면 두 번째 `Result` 사용 | `Result(a, e), Result(a, e) -> Result(a, e)` |
| `result.all` | `List(Result(a, e))`를 `Result(List(a), e)`로 합침 | `List(Result(a, e)) -> Result(List(a), e)` |
| `result.values` | 성공한 값(`Ok`)만 모아 리스트로 반환 | `List(Result(a, e)) -> List(a)` |
| `result.partition` | 성공과 실패를 `(List(a), List(e))` 튜플로 분리 | `List(Result(a, e)) -> #(List(a), List(e))` |
| `result.replace` | `Ok` 값을 고정된 새 값으로 교체 | `Result(a, e), b -> Result(b, e)` |
| `result.replace_error` | `Error` 값을 고정된 새 에러로 교체 | `Result(a, e), f -> Result(a, f)` |

### map과 try의 차이

초보자가 가장 자주 헷갈리는 두 함수는 `result.map`과 `result.try`입니다.

- `result.map`: 전달한 함수가 **일반 값(`b`)**을 반환할 때 사용합니다.
- `result.try`: 전달한 함수가 **또 다른 `Result(b, e)`**를 반환할 때 사용합니다.

만약 `Result`를 반환하는 함수에 `result.map`을 쓰면 `Result(Result(b, e), e)`처럼 이중으로 감싸집니다. 이때는 `result.try`를 사용해야 한 겹으로 평탄하게 이어집니다.

```gleam
import gleam/int
import gleam/result

fn parse_positive(input: String) -> Result(Int, String) {
  input
  |> int.parse
  |> result.replace_error("정수 형식이 아닙니다.")
  |> result.try(fn(n) {
    case n > 0 {
      True -> Ok(n)
      False -> Error("양수만 허용됩니다.")
    }
  })
  |> result.map(fn(n) { n * 100 })
}
```

이 함수의 흐름을 단계별로 따라가 보겠습니다.

1. `int.parse(input)`은 `Result(Int, Nil)`을 반환합니다.
2. `result.replace_error`가 `Error(Nil)`을 `Error("정수 형식이 아닙니다.")`로 바꿔 타입을 `Result(Int, String)`으로 맞춥니다.
3. `result.try`는 성공한 `n`을 받아 양수인지 검사하고, 다시 `Result(Int, String)`을 반환합니다. 실패했다면 익명 함수는 실행되지 않고 이전 에러가 그대로 통과합니다.
4. `result.map`은 양수 `n`에 `100`을 곱해 `Ok(n * 100)`을 만듭니다.

파이프와 조합하니 `case` 중첩 없이 위에서 아래로 자연스럽게 읽힙니다.

### unwrap과 lazy_unwrap

기본값을 제공할 때 `result.unwrap(res, default)`는 매우 편리합니다. 다만 기본값을 만드는 비용이 크거나 함수 호출에 부작용이 있다면 `result.lazy_unwrap`을 사용해야 합니다.

```gleam
import gleam/int
import gleam/result

pub fn port_from_string(raw: String) -> Int {
  int.parse(raw)
  |> result.unwrap(8080)
}

pub fn config_or_compute(raw: String) -> Int {
  int.parse(raw)
  |> result.lazy_unwrap(fn() {
    // Error일 때만 실행됩니다.
    compute_expensive_default()
  })
}

fn compute_expensive_default() -> Int {
  3000 + 80
}
```

Gleam은 엄격한(eager) 평가 언어이므로 `result.unwrap(res, compute_expensive_default())`처럼 호출하면 `res`가 `Ok`여도 `compute_expensive_default()`가 먼저 실행됩니다. 이를 피하려면 반드시 `lazy_unwrap`과 익명 함수를 사용하세요.

### try_recover와 or로 대체 경로 제공하기

실패했을 때 다른 방식으로 재시도하거나 대체 값을 얻고 싶을 때는 `result.or`와 `result.try_recover`를 씁니다.

```gleam
import gleam/int
import gleam/result

fn parse_with_fallback(primary: String, secondary: String) -> Result(Int, String) {
  int.parse(primary)
  |> result.or(int.parse(secondary))
  |> result.replace_error("두 값 모두 정수로 변환할 수 없습니다.")
}

fn parse_or_zero_if_empty(input: String) -> Result(Int, String) {
  case input {
    "" -> Error("EMPTY")
    _ ->
      int.parse(input)
      |> result.replace_error("INVALID")
  }
  |> result.try_recover(fn(err) {
    case err {
      "EMPTY" -> Ok(0)
      other -> Error("치명적 파싱 오류: " <> other)
    }
  })
}
```

### 리스트와 Result: all, values, partition

여러 작업을 리스트로 묶어 처리할 때는 다음 세 함수가 큰 힘을 발휘합니다.

```gleam
import gleam/int
import gleam/io
import gleam/list
import gleam/result
import gleam/string

pub fn main() {
  let raw_numbers = ["10", "abc", "30", "xyz"]
  let parsed = list.map(raw_numbers, int.parse)

  // 1. 하나라도 실패하면 첫 번째 Error 반환
  let strict = result.all(parsed)
  io.println("all: " <> string.inspect(strict))

  // 2. 성공한 값만 추출
  let ok_only = result.values(parsed)
  io.println("values: " <> string.inspect(ok_only))

  // 3. 성공과 실패를 동시에 분리
  let #(goods, bads) = result.partition(parsed)
  io.println("goods: " <> string.inspect(goods))
  io.println("bads: " <> string.inspect(bads))
}
```

실행 결과는 다음과 같습니다.

```text
all: Error(Nil)
values: [30, 10]
goods: [30, 10]
bads: [Nil, Nil]
```

> **주의**: `gleam/result`의 `values`와 `partition`은 내부적으로 리스트를 순회하며 앞쪽에 원소를 쌓기 때문에 결과 순서가 뒤집힐 수 있습니다. 순서가 중요하다면 `list.reverse`를 함께 확인하거나, 각 버전의 `gleam_stdlib` 문서에서 순서 보장 여부를 꼭 확인하세요. (`result.all`은 `Ok` 리스트의 원래 순서를 유지합니다.)

---

## 3. 커스텀 에러 타입으로 오류 통합하기

실제 애플리케이션에서는 한 파이프라인 안에서 여러 종류의 오류가 발생합니다. 예를 들어 회원가입 처리에서는 "이메일 형식 오류", "비밀번호 길이 부족", "이미 가입된 이메일" 등 다양한 원인이 생길 수 있습니다.

`result.try`로 여러 함수를 연결하려면 **모든 단계의 에러 타입이 동일해야 합니다.** 이때 문자열(`String`) 대신 커스텀 에러 타입을 정의하면 훨씬 안전하고 표현력 있는 코드가 됩니다.

```gleam
import gleam/result
import gleam/string

pub type SignupError {
  InvalidEmail(raw: String)
  PasswordTooShort(min_length: Int, actual: Int)
  EmptyName
}

pub type User {
  User(name: String, email: String)
}

fn validate_name(name: String) -> Result(String, SignupError) {
  let trimmed = string.trim(name)
  case trimmed == "" {
    True -> Error(EmptyName)
    False -> Ok(trimmed)
  }
}

fn validate_email(email: String) -> Result(String, SignupError) {
  case string.contains(email, "@") && string.contains(email, ".") {
    True -> Ok(email)
    False -> Error(InvalidEmail(raw: email))
  }
}

fn validate_password(password: String) -> Result(String, SignupError) {
  let len = string.length(password)
  case len >= 8 {
    True -> Ok(password)
    False -> Error(PasswordTooShort(min_length: 8, actual: len))
  }
}

pub fn format_error(err: SignupError) -> String {
  case err {
    EmptyName -> "이름을 입력해 주세요."
    InvalidEmail(raw) -> "올바르지 않은 이메일 형식입니다: " <> raw
    PasswordTooShort(min, actual) ->
      "비밀번호는 "
      <> string.inspect(min)
      <> "자 이상이어야 합니다. (현재 "
      <> string.inspect(actual)
      <> "자)"
  }
}

pub fn signup(name: String, email: String, password: String) -> Result(User, SignupError) {
  result.try(validate_name(name), fn(valid_name) {
    result.try(validate_email(email), fn(valid_email) {
      result.map(validate_password(password), fn(_valid_password) {
        User(name: valid_name, email: valid_email)
      })
    })
  })
}
```

커스텀 에러 타입을 쓰면 다음과 같은 장점이 생깁니다.

1. **누락 방지**: `format_error`에서 새 에러 변형(variant)을 처리하지 않으면 컴파일러가 즉시 알려줍니다.
2. **구조화된 정보 전달**: 문자열을 파싱하지 않고도 `min_length`, `actual`, `raw` 같은 정확한 데이터를 상위 계층(HTTP 응답 코드, 다국어 메시지, 로그)에 전달할 수 있습니다.
3. **모듈 경계 통합**: 하위 모듈의 에러 타입이 서로 다를 때는 `result.map_error`로 감싸서 상위 에러 타입으로 변환합니다.

```gleam
pub type AppError {
  ConfigParseError(String)
  Signup(SignupError)
}

fn register_from_config(
  raw_name: String,
  raw_email: String,
  raw_pw: String,
) -> Result(User, AppError) {
  signup(raw_name, raw_email, raw_pw)
  |> result.map_error(Signup)
}
```

`Signup` 생성자는 `fn(SignupError) -> AppError` 타입의 함수처럼 동작하므로 `result.map_error(Signup)`처럼 아주 간결하게 쓸 수 있습니다.

> **팁**: 바로 위 `signup` 함수에서 `result.try`가 세 번 중첩된 모습이 보이시나요? 다음 장(10장)에서 배울 `use` 표현식을 적용하면 이 중첩을 단 한 줄의 들여쓰기도 없이 평탄하게 펼칠 수 있습니다.

---

## 4. Option 타입: 값이 있거나 없거나

`Result(value, error)`가 "성공 또는 실패 이유"를 표현한다면, `gleam/option` 모듈의 `Option(a)`는 **"값이 있음(`Some`) 또는 없음(`None`)"**을 표현합니다. 에러의 이유가 중요하지 않고, 단순히 존재 여부만 나타내고 싶을 때 사용합니다.

```gleam
pub type Option(a) {
  Some(a)
  None
}
```

### Gleam 표준 라이브러리가 Result를 선호하는 이유

흥미로운 사실이 하나 있습니다. `gleam/list`의 `first`, `find`나 `gleam/dict`의 `get` 같은 함수는 `Option(a)`가 아니라 **`Result(a, Nil)`**을 반환합니다.

```gleam
import gleam/dict
import gleam/list

pub fn examples() {
  let first = list.first([1, 2, 3])        // Ok(1) : Result(Int, Nil)
  let empty = list.first([])               // Error(Nil) : Result(a, Nil)

  let scores = dict.from_list([#("Alice", 95)])
  let alice = dict.get(scores, "Alice")    // Ok(95) : Result(Int, Nil)
  let bob = dict.get(scores, "Bob")        // Error(Nil) : Result(Int, Nil)
}
```

이유는 실용적입니다. 대부분의 함수가 `Result`를 반환하도록 통일해 두면 `result.try` 파이프라인 안에서 `Option`과 `Result`를 매번 서로 변환하지 않고 바로 이어 붙일 수 있기 때문입니다.

그렇다면 `Option`은 언제 쓸까요? **도메인 데이터 모델링**에서 선택적 필드(optional field)를 명확하게 표현할 때 특히 빛을 발합니다.

```gleam
import gleam/option.{type Option, None, Some}

pub type Profile {
  Profile(
    username: String,
    nickname: Option(String),
    bio: Option(String),
  )
}

pub fn display_name(profile: Profile) -> String {
  option.unwrap(profile.nickname, profile.username)
}

pub fn format_bio(profile: Profile) -> String {
  profile.bio
  |> option.map(fn(text) { "소개: " <> text })
  |> option.unwrap("소개가 아직 없습니다.")
}
```

`nickname: Option(String)`이라고 적으면 "닉네임이 없을 수도 있다"는 의도가 타입에 정확히 드러납니다. `Result(String, Nil)`로 적으면 마치 닉네임 조회가 '실패'한 것처럼 오해될 수 있는 자리에서 `Option`이 훨씬 자연스럽습니다.

### Option과 Result 사이의 변환

`gleam/option` 모듈은 두 타입을 오가는 `from_result`와 `to_result`를 제공합니다.

```gleam
import gleam/dict
import gleam/option.{type Option, None, Some}

pub fn find_nickname(
  nicknames: dict.Dict(String, String),
  username: String,
) -> Option(String) {
  dict.get(nicknames, username)
  |> option.from_result
}

pub fn require_nickname(nickname: Option(String)) -> Result(String, String) {
  option.to_result(nickname, "닉네임이 설정되지 않았습니다.")
}
```

- `option.from_result`: `Ok(v)` → `Some(v)`, `Error(_)` → `None`
- `option.to_result`: `Some(v)` → `Ok(v)`, `None` → `Error(err)`

또한 `option.map`, `option.then`(=`Result`의 `try`에 해당), `option.or`, `option.values`, `option.all` 등 `gleam/result`와 대응되는 함수들을 모두 갖추고 있습니다.

---

## 5. 에러를 복구할 수 없을 때: panic과 todo

모든 상황을 `Result`로 표현해야 하지만, 개발 중이거나 프로그램이 논리적으로 계속 실행될 수 없는 극단적 상황이 있을 수 있습니다. Gleam은 이를 위해 `panic`과 `todo` 키워드를 제공합니다.

### todo: 아직 구현하지 않은 부분

```gleam
pub fn send_email(to: String, body: String) -> Result(Nil, String) {
  todo as "SMTP 클라이언트 연동 구현 예정"
}
```

`todo`가 있는 코드는 컴파일되지만(경고는 발생), 실행되어 그 지점에 도달하면 즉시 크래시합니다. 어떤 타입을 반환해야 하는 자리에도 자유롭게 놓을 수 있어 프로토타입이나 TDD의 초안 단계에서 유용합니다.

### panic: 절대로 일어나서는 안 되는 불변식 위반

```gleam
pub fn divide_checked(a: Int, b: Int) -> Int {
  case b {
    0 -> panic as "0으로 나눌 수 없습니다. 호출 전에 검증되어야 합니다."
    _ -> a / b
  }
}
```

`panic` 역시 프로그램을 즉시 종료시킵니다. 라이브러리 코드에서는 호출자가 복구할 기회를 빼앗지 않도록 가능한 한 `Result`를 반환하고, 정말로 논리적 버그 외에는 도달할 수 없는 불변식 위반이나 애플리케이션 진입점의 치명적 설정 오류에서만 신중하게 사용해야 합니다.

### let assert와의 관계

7장에서 배운 `let assert`도 실패 시 내부적으로 패닉을 일으킵니다. 따라서 실제 서비스 코드에서는 사용자 입력, 네트워크 응답, 파일 내용 등 외부 데이터에 `let assert`를 쓰지 말고 `case`나 `result.try`로 안전하게 처리하세요. 반면 **테스트 코드**나 컴파일 시점에 이미 확실히 참임을 아는 리터럴 값(예: 정적 정규식 컴파일 등)에서는 간결함을 위해 사용하기도 합니다.

---

## 6. 흔한 실수와 모범 사례

1. **`Result`의 에러를 무조건 무시하지 않기**: `result.unwrap(res, "")`를 습관처럼 쓰면 실제 장애가 발생했을 때 원인을 찾기 어렵습니다. 복구 전략이 명확할 때만 기본값을 사용하고, 그렇지 않다면 상위 호출자로 `Error`를 전파하세요.
2. **문자열 에러 대신 커스텀 타입 사용하기**: 작은 스크립트에서는 `Result(a, String)`도 충분하지만, 모듈이 커지면 `type MyError { ... }`로 에러를 모델링하세요. 호출자가 에러 종류별로 분기하기 훨씬 안전해집니다.
3. **에러를 버리고 재시도할 때 타입 변경 주의**: `result.replace_error`와 `result.map_error`를 적절히 사용해 파이프라인 전체의 에러 타입을 하나로 통일하면 코드가 간결해집니다.
4. **BEAM 생태계와의 조화**: BEAM(Erlang VM)에서는 "Let it crash" 철학을 강조하기도 하지만, Gleam에서는 **예상 가능한 모든 도메인 실패는 `Result`로 모델링**하고, 진짜 버그나 감독자(Supervisor)가 재시작해야 하는 복구 불가능한 상태에서만 크래시를 허용하는 균형 잡힌 방식을 취합니다. (OTP 액터와 감독자는 14장에서 다룹니다.)

---

## 요약

- Gleam에는 예외와 `null`이 없으며, 실패 가능성은 `Result(value, error)` 타입으로 명시적으로 표현합니다.
- `gleam/result`의 `map`, `map_error`, `try`, `try_recover`, `unwrap`, `lazy_unwrap`, `or`, `all`, `values`, `partition`을 활용하면 중첩된 `case` 없이 에러 처리 흐름을 조합할 수 있습니다.
- `result.map`은 일반 값을 반환하는 함수에, `result.try`는 `Result`를 반환하는 함수에 사용합니다.
- 여러 종류의 오류를 하나의 파이프라인에서 다룰 때는 커스텀 에러 타입을 정의하고 `result.map_error`로 변환하는 것이 관례입니다.
- `Option(a)`(`Some`/`None`)는 에러 이유 없이 값의 유무를 나타낼 때(특히 레코드의 선택적 필드) 유용하며, `option.from_result` / `option.to_result`로 `Result`와 자유롭게 변환할 수 있습니다.
- `panic`과 `todo`는 프로그램을 즉시 중단시키므로, 라이브러리 및 외부 입력 처리에는 `Result`를 우선 사용합니다.

---

## 연습문제

1. 문자열 `"a,b,c"` 형태의 쉼표로 구분된 숫자 목록을 받아 `List(Int)`를 반환하는 `parse_csv_ints(input: String) -> Result(List(Int), String)` 함수를 작성해 보세요. 하나라도 숫자가 아니면 `"잘못된 숫자 포함"` 에러를 반환해야 합니다. (`string.split`, `list.map`, `result.all` 활용)
2. 3절의 `signup` 예제에 `PasswordMissingDigit` 에러 변형을 추가하고, 비밀번호에 숫자가 최소 하나 이상 포함되었는지 검증하도록 확장해 보세요. `format_error`도 함께 수정하세요.
3. `gleam/option`을 사용해 `type Config { Config(host: String, port: Option(Int)) }`를 정의하고, `port`가 `None`이면 `8080`, `Some(p)`이면 `p`를 반환하는 `resolve_port(config: Config) -> Int` 함수를 작성해 보세요.
4. 다음 두 코드가 실행 시 어떻게 다르게 동작하는지 설명해 보세요.
   - `result.unwrap(Ok(42), expensive_fn())`
   - `result.lazy_unwrap(Ok(42), fn() { expensive_fn() })`
5. `List(Result(Int, String))` 목록을 입력받아 성공한 값들의 합계와 실패한 에러 메시지의 개수를 `#(Int, Int)` 튜플로 반환하는 `summarize_results` 함수를 `result.partition`을 활용해 구현해 보세요.

---

📖 [◀ 이전: 8장. 커스텀 타입과 레코드](ch08-커스텀타입과레코드.md) | [목차](00-목차.md) | [다음: 10장. use 표현식으로 콜백 평탄화하기 ▶](ch10-use표현식.md)
