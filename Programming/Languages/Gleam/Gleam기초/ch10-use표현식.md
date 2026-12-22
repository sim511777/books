# 10장. use 표현식으로 콜백 평탄화하기

📖 [◀ 이전: 9장. Result, Option과 에러 처리](ch09-ResultOption과에러처리.md) | [목차](00-목차.md) | [다음: 11장. 제네릭(Generics)과 타입 추론 ▶](ch11-제네릭과타입추론.md)

---

Gleam에는 조기 반환(`return`) 키워드도, `async`/`await` 같은 특수 문법도, 복잡한 모나드 `do` 표기법도 없습니다. 대신 이 모든 문제를 **단 하나의 간결한 문법 설탕(syntactic sugar)** 으로 해결합니다. 바로 **`use` 표현식**입니다.

9장에서 `result.try`가 여러 번 중첩되면서 코드가 오른쪽으로 계단처럼 밀려나는 모습을 보았습니다. 이번 장에서는 `use` 표현식이 어떻게 중첩 콜백을 위에서 아래로 흐르는 평탄한 코드로 변환하는지 그 정확한 원리를 이해하고, `result.try`, `bool.guard`, `option.then`, 그리고 직접 만든 고차 함수에 실전처럼 적용해 보겠습니다.

---

## 1. 중첩 콜백의 문제

먼저 `use` 없이 작성한 9장의 회원가입 검증 코드를 다시 떠올려 보겠습니다. 각 단계의 성공 값을 다음 단계에서 함께 써야 할 때 파이프 연산자(`|>`)만으로는 한계가 있습니다.

```gleam
import gleam/result
import gleam/string

pub type SignupError {
  EmptyName
  InvalidEmail(raw: String)
  PasswordTooShort(min_length: Int, actual: Int)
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

// 중첩된 result.try — 단계가 늘어날수록 오른쪽으로 계속 깊어집니다.
pub fn signup_nested(
  name: String,
  email: String,
  password: String,
) -> Result(User, SignupError) {
  result.try(validate_name(name), fn(valid_name) {
    result.try(validate_email(email), fn(valid_email) {
      result.map(validate_password(password), fn(_valid_password) {
        User(name: valid_name, email: valid_email)
      })
    })
  })
}
```

단계가 3개뿐인데도 괄호와 중괄호가 겹겹이 쌓여 있습니다. 실무에서 6~7단계를 거치는 로직을 이렇게 작성하면 읽기도, 수정하기도 매우 번거롭습니다.

이제 같은 함수를 `use` 표현식으로 바꿔 보겠습니다.

```gleam
pub fn signup(
  name: String,
  email: String,
  password: String,
) -> Result(User, SignupError) {
  use valid_name <- result.try(validate_name(name))
  use valid_email <- result.try(validate_email(email))
  use _valid_password <- result.try(validate_password(password))
  Ok(User(name: valid_name, email: valid_email))
}
```

놀랍게도 위 두 함수는 **컴파일된 결과가 사실상 완전히 동일**합니다. 들여쓰기 깊이가 1단계로 납작해졌고, 각 검증 단계가 위에서 아래로 자연스럽게 읽힙니다.

---

## 2. use 표현식의 정확한 변환 원리

`use`는 마법 같은 런타임 기능이 아닙니다. 컴파일러가 **이후에 오는 모든 구문을 직전 함수 호출의 마지막 인자(콜백 익명 함수)로 감싸 주는** 순수한 문법 변환(desugaring)입니다.

![Gleam use 표현식 변환](images/ch10-use-desugaring.svg)

일반적인 규칙은 다음과 같습니다.

```gleam
use pattern1, pattern2 <- some_function(arg1, arg2)
// 나머지 본문
statement_1
statement_2
```

위 코드는 컴파일러에 의해 아래 코드로 그대로 변환됩니다.

```gleam
some_function(arg1, arg2, fn(pattern1, pattern2) {
  statement_1
  statement_2
})
```

여기서 기억해야 할 핵심 규칙 세 가지가 있습니다.

1. `use` 뒤에 오는 함수(`some_function`)는 **마지막 매개변수로 익명 함수(콜백)를 받는 고차 함수**여야 합니다.
2. `use`와 `<-` 사이에 적은 패턴(`pattern1, pattern2`)은 그 콜백 함수의 매개변수가 됩니다.
3. **`use` 줄 아래에 있는 같은 블록의 모든 코드**가 콜백 함수의 본문으로 들어갑니다.

따라서 `use` 표현식을 사용하면 런타임 오버헤드가 전혀 없으며, `Result`뿐만 아니라 콜백을 마지막 인자로 받는 **그 어떤 함수와도** 함께 쓸 수 있습니다.

### 변환 과정을 손으로 따라가 보기

아래 코드가 어떻게 풀리는지 단계별로 확인해 봅시다.

```gleam
pub fn add_parsed(a: String, b: String) -> Result(Int, Nil) {
  use x <- result.try(int.parse(a))
  use y <- result.try(int.parse(b))
  Ok(x + y)
}
```

첫 번째 `use`가 풀리면 다음과 같습니다.

```gleam
pub fn add_parsed(a: String, b: String) -> Result(Int, Nil) {
  result.try(int.parse(a), fn(x) {
    use y <- result.try(int.parse(b))
    Ok(x + y)
  })
}
```

두 번째 `use`까지 풀리면 최종적으로 이 형태가 됩니다.

```gleam
pub fn add_parsed(a: String, b: String) -> Result(Int, Nil) {
  result.try(int.parse(a), fn(x) {
    result.try(int.parse(b), fn(y) {
      Ok(x + y)
    })
  })
}
```

> **참고**: `use` 블록 안에서 `result.try`를 연달아 쓸 때, 마지막 줄은 반드시 `Ok(...)`처럼 `Result`를 반환해야 합니다. 마지막 단계가 `result.try` 대신 `result.map`이었다면 `Ok(...)`로 감쌀 필요가 없습니다.

---

## 3. bool.guard로 조기 반환(Early Return) 구현하기

명령형 언어에 익숙한 개발자들이 Gleam에서 처음 아쉬워하는 것이 "조건이 맞지 않을 때 함수 초반에 `return`으로 빠져나가는 코드"입니다. Gleam에서는 표준 라이브러리 `gleam/bool`의 `bool.guard`와 `use`를 조합해 이 패턴을 아주 깔끔하게 표현합니다.

먼저 `bool.guard`의 정의를 살펴봅시다.

```gleam
// gleam/bool 모듈
pub fn guard(
  when requirement: Bool,
  return consequence: return,
  otherwise alternative: fn() -> return,
) -> return {
  case requirement {
    True -> consequence
    False -> alternative()
  }
}
```

마지막 인자 `alternative`가 인자 없는 익명 함수 `fn() -> return`입니다. 따라서 `use <-` 형태로 사용할 수 있습니다.

```gleam
import gleam/bool

pub fn classify_score(score: Int) -> String {
  use <- bool.guard(when: score < 0 || score > 100, return: "유효하지 않은 점수")
  use <- bool.guard(when: score >= 90, return: "A")
  use <- bool.guard(when: score >= 80, return: "B")
  use <- bool.guard(when: score >= 70, return: "C")
  "F"
}
```

`score`가 `85`일 때 실행 흐름을 따라가 보면 이렇습니다.

1. 첫 번째 `guard`: `when: False` → 아래 본문(두 번째 `guard`)을 실행합니다.
2. 두 번째 `guard`: `when: False` → 아래 본문(세 번째 `guard`)을 실행합니다.
3. 세 번째 `guard`: `when: True` → 즉시 `"B"`를 반환하고, 아래 코드는 **전혀 실행되지 않습니다.**

### lazy_guard: 반환값 계산 비용이 클 때

`bool.guard`의 `return:` 인자는 엄격하게 평가되므로 조건이 `False`여도 미리 계산됩니다. 만약 조기 반환 값을 만드는 비용이 크거나 부작용이 있다면 `bool.lazy_guard`를 사용하세요.

```gleam
import gleam/bool

pub fn get_cached_or_compute(
  has_cache: Bool,
  read_cache: fn() -> String,
  compute: fn() -> String,
) -> String {
  use <- bool.lazy_guard(when: has_cache, return: read_cache)
  compute()
}
```

`has_cache`가 `False`이면 `read_cache`는 호출되지 않고 `compute()`만 실행됩니다.

---

## 4. 다양한 use 패턴 익히기

`use`는 `result.try`와 `bool.guard` 외에도 다양한 형태로 쓰입니다.

### 인자가 없는 콜백: `use <-`

콜백 함수가 인자를 받지 않을 때는 `<-` 왼쪽을 비워 둡니다. `bool.guard`뿐만 아니라 **실행 시간 측정**, **리소스 정리**, **트랜잭션 래핑** 같은 패턴에 매우 유용합니다.

```gleam
import gleam/io

fn with_section(title: String, body: fn() -> a) -> a {
  io.println("=== " <> title <> " 시작 ===")
  let result = body()
  io.println("=== " <> title <> " 종료 ===")
  result
}

pub fn main() {
  use <- with_section("데이터 처리")
  io.println("1. 데이터를 불러옵니다.")
  io.println("2. 데이터를 변환합니다.")
}
```

실행 결과:

```text
=== 데이터 처리 시작 ===
1. 데이터를 불러옵니다.
2. 데이터를 변환합니다.
=== 데이터 처리 종료 ===
```

### 여러 인자를 받는 콜백: `use a, b <-`

콜백이 두 개 이상의 매개변수를 받는다면 쉼표로 나열합니다.

```gleam
import gleam/io

fn with_pair(callback: fn(String, Int) -> a) -> a {
  callback("Gleam", 1)
}

pub fn main() {
  use lang, major_version <- with_pair
  io.println(lang <> " v" <> "1" <> " (major: " <> case major_version {
    1 -> "1"
    _ -> "other"
  } <> ")")
}
```

참고로 `with_pair`처럼 콜백 외에 다른 인자가 아예 없는 함수는 괄호 `()`를 생략하고 `use lang, major_version <- with_pair`라고 씁니다.

### 패턴 매칭과 함께 쓰기

`<-` 왼쪽은 단순 변수명뿐만 아니라 일반 함수 매개변수처럼 **패턴 매칭**(디스트럭처링) 자리로 동작합니다.

```gleam
import gleam/io
import gleam/result

pub type Point {
  Point(x: Int, y: Int)
}

fn fetch_point() -> Result(Point, String) {
  Ok(Point(x: 10, y: 20))
}

pub fn main() -> Result(Nil, String) {
  use Point(x: x, y: y) <- result.try(fetch_point())
  io.println("좌표 합: " <> case x + y {
    30 -> "30"
    _ -> "other"
  })
  Ok(Nil)
}
```

레코드가 단일 생성자이므로 `Point(x: x, y: y)` 매칭은 항상 성공하며 안전합니다. 다만 `Ok(v)`처럼 여러 변형이 있는 타입을 직접 분해하면 실패 시 컴파일 오류가 나거나 완전성(exhaustiveness) 경고가 발생하므로, 단일 변형 레코드나 튜플을 분해할 때 사용하는 것이 안전합니다.

### Option과 함께 쓰기

`gleam/option` 모듈의 `option.then` 역시 `result.try`와 같은 구조이므로 `use`와 찰떡궁합입니다.

```gleam
import gleam/option.{type Option, None, Some}

pub type Address {
  Address(city: String, zip: Option(String))
}

pub type Customer {
  Customer(name: String, address: Option(Address))
}

pub fn find_zip(customer: Customer) -> Option(String) {
  use addr <- option.then(customer.address)
  use zip <- option.then(addr.zip)
  Some(zip)
}
```

`customer.address`가 `None`이거나 `addr.zip`이 `None`이면 즉시 `None`을 반환하고, 둘 다 `Some`일 때만 최종 `Some(zip)`을 돌려줍니다.

### list.flat_map과 조합하기

`gleam/list`의 `flat_map`도 콜백을 마지막 인자로 받기 때문에 `use`와 함께 쓸 수 있습니다.

```gleam
import gleam/list

pub fn cartesian_product(xs: List(Int), ys: List(Int)) -> List(#(Int, Int)) {
  use x <- list.flat_map(xs)
  use y <- list.map(ys)
  #(x, y)
}
```

`cartesian_product([1, 2], [10, 20])`은 `[#(1, 10), #(1, 20), #(2, 10), #(2, 20)]`을 반환합니다. 마치 리스트 컴프리헨션처럼 직관적으로 읽히지 않나요?

---

## 5. 커스텀 고차 함수와 use로 리소스 안전하게 다루기

직접 라이브러리나 애플리케이션 모듈을 설계할 때, `use`와 잘 어울리는 함수는 항상 **콜백을 마지막 인자**로 배치합니다. 예를 들어 데이터베이스 커넥션이나 임시 파일을 빌려주고 반드시 정리(cleanup)하는 함수를 만든다면 다음과 같이 설계합니다.

```gleam
import gleam/io

pub type Connection {
  Connection(id: String)
}

pub fn with_connection(
  db_url: String,
  action: fn(Connection) -> Result(a, String),
) -> Result(a, String) {
  io.println("연결 열기: " <> db_url)
  let conn = Connection(id: "conn-01")
  let outcome = action(conn)
  io.println("연결 닫기: " <> conn.id)
  outcome
}

pub fn run_query() -> Result(String, String) {
  use conn <- with_connection("postgres://localhost/app")
  io.println("쿼리 실행 중: " <> conn.id)
  Ok("users 테이블 조회 완료")
}
```

호출자는 연결을 열고 닫는 반복 코드를 전혀 신경 쓰지 않아도 됩니다. 비즈니스 로직만 깔끔하게 작성할 수 있으며, `action`이 `Ok`를 반환하든 `Error`를 반환하든 연결 닫기는 항상 실행됩니다.

---

## 6. use 사용 시 주의사항

`use`는 강력하지만, 모든 곳에 무작정 쓰면 오히려 코드가 읽기 어려워질 수 있습니다.

### 스코프는 항상 현재 블록의 끝까지

`use`는 **자신이 속한 중괄호 `{ ... }` 블록의 끝**까지를 콜백으로 삼습니다. 만약 함수의 일부분만 `use`의 영향을 받게 하고 싶다면, 해당 부분을 별도의 `{ ... }` 블록으로 감싸면 됩니다.

```gleam
import gleam/int
import gleam/io
import gleam/result

pub fn main() {
  let maybe_number = {
    use n <- result.try(int.parse("42"))
    Ok(n * 2)
  }

  // 여기부터는 바깥 블록이므로 use의 영향을 받지 않습니다.
  case maybe_number {
    Ok(v) -> io.println("성공: " <> int.to_string(v))
    Error(Nil) -> io.println("실패")
  }
}
```

### 과도한 사용 피하기

| 상황 | 권장 방식 |
| --- | --- |
| 단 한 단계의 간단한 `Result` 변환 | 파이프(`\|> result.map(...)`) 또는 `case` |
| 2단계 이상의 `result.try` / `option.then` 연쇄 | `use` 표현식 |
| 함수 초반의 여러 조건 검증 | `use <- bool.guard(...)` |
| 리소스 열기/닫기, 트랜잭션 래핑 | `use res <- with_resource(...)` |
| 단순 리스트 변환 1회 | `list.map(items, fn(x) { ... })` |

> **참고**: Gleam 공식 스타일 가이드에서도 단순한 한 번의 `list.map`이나 `case`로 충분히 명확한 곳에 `use`를 쓰면, 처음 읽는 사람이 "어디까지가 콜백이지?" 하고 한 번 더 생각해야 하므로 꼭 이득이 있을 때만 사용하는 것을 권장합니다.

---

## 요약

- `use` 표현식은 이후에 오는 같은 블록의 모든 구문을 직전 함수 호출의 **마지막 콜백 인자**로 변환하는 문법 설탕입니다.
- 런타임 오버헤드가 전혀 없으며, `result.try`, `option.then`, `bool.guard`, `list.flat_map` 등 콜백을 마지막 인자로 받는 모든 함수와 함께 쓸 수 있습니다.
- `use <- bool.guard(when:, return:)` 패턴으로 Gleam에서도 명령형 언어의 조기 반환(Early Return)처럼 깔끔한 검증 흐름을 작성할 수 있습니다.
- `use <-` 형태로 인자 없는 콜백을 받으면 섹션 로깅, 리소스 열고 닫기, 트랜잭션 관리 같은 래핑 로직을 우아하게 추상화할 수 있습니다.
- `use`의 범위는 현재 블록 `{ ... }`의 끝까지이며, 꼭 필요한 곳에 절제해서 사용할 때 가장 가독성이 높습니다.

---

## 연습문제

1. 다음 중첩된 코드를 `use` 표현식을 사용해 평탄하게 고쳐 써 보세요.
   ```gleam
   import gleam/int
   import gleam/result

   pub fn parse_and_divide(a: String, b: String) -> Result(Int, String) {
     result.try(result.replace_error(int.parse(a), "a 오류"), fn(x) {
       result.try(result.replace_error(int.parse(b), "b 오류"), fn(y) {
         case y == 0 {
           True -> Error("0으로 나눌 수 없음")
           False -> Ok(x / y)
         }
       })
     })
   }
   ```
2. `bool.guard`와 `use`를 사용해 나이를 입력받아 `"유효하지 않은 나이"`(0 미만 또는 150 초과), `"어린이"`(13 미만), `"청소년"`(19 미만), `"성인"`(그 외)을 반환하는 `age_group(age: Int) -> String` 함수를 작성해 보세요.
3. 아래 `use` 코드가 컴파일러에 의해 어떤 중첩 콜백 코드로 변환되는지 직접 풀어 써 보세요.
   ```gleam
   pub fn demo() {
     use a <- fn(f) { f(10) }
     use b <- fn(f) { f(a + 5) }
     a * b
   }
   ```
4. `gleam/option`의 `option.then`과 `use`를 사용해, 두 개의 `Option(Int)`를 받아 둘 다 `Some`일 때만 합을 `Some(a + b)`로 반환하고 하나라도 `None`이면 `None`을 반환하는 `add_options` 함수를 작성해 보세요.
5. `with_tag(tag: String, body: fn() -> String) -> String` 함수를 직접 정의해 본문을 `"<tag>본문</tag>"` 형태로 감싸게 만들고, `use <- with_tag("div")`와 `use <- with_tag("p")`를 중첩 없이 연달아 호출해 `"<div><p>안녕하세요</p></div>"`를 만들어 보세요.

---

📖 [◀ 이전: 9장. Result, Option과 에러 처리](ch09-ResultOption과에러처리.md) | [목차](00-목차.md) | [다음: 11장. 제네릭(Generics)과 타입 추론 ▶](ch11-제네릭과타입추론.md)
