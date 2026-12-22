# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 타입 안전한 할 일 관리 앱](ch18-실전프로젝트할일관리앱.md) | [목차](00-목차.md)

---

이 부록은 학습 중이거나 실무에서 코드를 작성할 때 빠르게 찾아볼 수 있도록 Gleam 1.x 핵심 문법 치트시트, 다른 주요 언어(Rust·Elixir·TypeScript)와의 비교표, 표준 라이브러리 및 주요 생태계 패키지 요약, 그리고 공식 참고 자료를 한곳에 모았습니다.

## A. Gleam 1.x 문법 치트시트

### 변수, 상수, 기본 타입

```gleam
// 불변 바인딩 (섀도잉 가능)
let name = "Gleam"
let age: Int = 5
let _unused = 123

// 모듈 수준 상수
pub const max_retries: Int = 3

// 기본 타입
let i: Int = 42          // 정수 (1_000_000 가능)
let f: Float = 3.14      // 부동소수점
let b: Bool = True       // True | False
let s: String = "안녕"   // UTF-8 문자열 (연결: <>)
let n: Nil = Nil         // 단위 값 (Unit)
```

### 연산자 주의사항

Gleam은 정적 타입의 명확성을 위해 `Int`와 `Float` 연산자를 구분합니다.

| 연산 | `Int` | `Float` | 비고 |
| --- | --- | --- | --- |
| 덧셈 | `+` | `+.` | 자동 형변환 없음 |
| 뺄셈 | `-` | `-.` | |
| 곱셈 | `*` | `*.` | |
| 나눗셈 | `/` | `/.` | 정수 나눗셈은 소수점 버림 |
| 나머지 | `%` | - | |
| 비교 | `<`, `<=`, `>`, `>=` | `<.`, `<=.`, `>.`, `>=.` | `==`, `!=`는 공용 |
| 문자열 연결 | `<>` | | `a <> b` |
| 논리 | `&&`, `||`, `!` | | 단락 평가 지원 |

### 컬렉션

```gleam
// 리스트 (불변 단일 연결 리스트, 같은 타입)
let nums = [1, 2, 3]
let more = [0, ..nums]           // 앞에 추가 O(1)

// 튜플 (고정 길이, 서로 다른 타입 가능)
let pair = #("Alice", 30)
let first = pair.0               // "Alice"
let #(user, score) = pair        // 구조 분해

// 비트 배열
let bytes = <<1, 2, 3>>
let utf8 = <<"hello":utf8>>
```

### 함수, 레이블 인수, 파이프, 캡처

```gleam
// 공개 함수 (마지막 표현식이 반환값)
pub fn greet(name name: String, greeting: String) -> String {
  greeting <> ", " <> name <> "!"
}

// 익명 함수
let double = fn(x) { x * 2 }

// 파이프 연산자 (첫 번째 인수로 전달)
let result =
  "  gleam  "
  |> string.trim
  |> string.uppercase

// 함수 캡처 (빈칸 `_`에 파이프 값 삽입)
let wrapped = "hi" |> string.replace(in: _, each: "h", with: "H")
```

### 커스텀 타입, 레코드, 불투명 타입

```gleam
// 합 타입 (Tagged Union)
pub type Shape {
  Circle(radius: Float)
  Rect(width: Float, height: Float)
}

// 레코드 업데이트 문법
pub type User {
  User(name: String, age: Int)
}
let older = User(..user, age: user.age + 1)

// 불투명 타입 (생성자와 필드는 모듈 외부에서 비공개)
pub opaque type Email {
  Email(String)
}

// 타입 별칭
pub type UserId = Int
```

### 패턴 매칭, `use`, 에러 처리

```gleam
// case 표현식 (모든 경우를 망라해야 함)
case value {
  Ok(x) if x > 0 -> "양수"
  Ok(_) -> "0 이하"
  Error(e) -> "에러: " <> e
}

// 리스트 패턴 매칭
case items {
  [] -> "비어 있음"
  [only] -> "하나: " <> only
  [first, ..rest] -> "첫 요소: " <> first
}

// use 표현식 (콜백 평탄화)
pub fn parse_and_double(raw: String) -> Result(Int, Nil) {
  use n <- result.try(int.parse(raw))
  Ok(n * 2)
}

// 아직 구현하지 않은 부분 / 불가능한 분기
todo as "나중에 구현"
panic as "절대 도달하면 안 됨"
```

### 모듈과 임포트

```gleam
import gleam/io                           // 모듈 전체 (io.println)
import gleam/list as l                    // 별칭
import gleam/option.{type Option, Some, None}  // 타입·생성자 직접 가져오기
```

### CLI 핵심 명령어

| 명령어 | 설명 |
| --- | --- |
| `gleam new <name>` | 새 프로젝트 생성 |
| `gleam add <pkg>` | 의존성 패키지 추가 (`--dev`로 개발 의존성) |
| `gleam run` | `main()` 함수 실행 |
| `gleam test` | `gleeunit` 테스트 실행 |
| `gleam check` | 빌드 산출물 없이 타입 검사만 수행 |
| `gleam format` / `--check` | 코드 자동 포맷 / CI 서식 검사 |
| `gleam docs build` | 로컬 HTML 문서 생성 |
| `gleam export erlang-shipment` | BEAM 배포용 번들 생성 |
| `gleam build --target javascript` | ES 모듈(`.mjs`)로 컴파일 |
| `gleam publish` | Hex 패키지 및 HexDocs 배포 |

## B. Rust / Elixir / TypeScript ↔ Gleam 비교

다른 언어에 익숙한 개발자를 위한 핵심 개념 대응표입니다.

| 개념 | Gleam | Rust | Elixir | TypeScript |
| --- | --- | --- | --- | --- |
| 실행 환경 | BEAM(Erlang VM) / JS | 네이티브 바이너리 | BEAM(Erlang VM) | JS 런타임(Node/Browser) |
| 타입 시스템 | 정적, 강한 추론, 명목적 | 정적, 소유권/라이프타임 | 동적 (`@spec` 선택) | 정적, 구조적(Structural) |
| 불변성 | 기본 불변(가변 없음) | 기본 불변(`mut` 가변) | 기본 불변(재바인딩) | `const`는 참조만 불변 |
| 에러 처리 | `Result(a, e)` + `use` | `Result<T, E>` + `?` | `{:ok, v}` / `{:error, e}` + `with` | `try/catch` 또는 Result 패턴 |
| 널(Null) 대안 | `Option(a)` (`Some`/`None`) | `Option<T>` | `nil` | `T \| null \| undefined` |
| 합 타입 / 패턴 매칭 | `type` + `case` (망라 검사) | `enum` + `match` (망라 검사) | `case` / 함수 헤드 매칭 | 판별 유니온 + `switch` |
| 인터페이스 / 다형성 | 없음 (함수·모듈 조합) | `trait` | `protocol` / `behaviour` | `interface` |
| 반복문 | 재귀 + `gleam/list` | `for` / `loop` / Iterator | 재귀 + `Enum` | `for` / `map`/`filter` |
| 동시성 | `gleam/otp` 액터 (BEAM) | `async/await`, 스레드 | OTP `GenServer`, `Task` | 이벤트 루프, `Promise` |
| 패키지 관리자 | Hex (`gleam.toml`) | Cargo (`Cargo.toml`) | Mix/Hex (`mix.exs`) | npm (`package.json`) |
| 공식 포맷터 | `gleam format` | `rustfmt` | `mix format` | Prettier(서드파티) |

### 전환 시 자주 느끼는 차이점

- **Rust에서 온 경우**: 소유권과 빌림 검사기가 없어 훨씬 가볍고 빠르게 코드를 작성할 수 있습니다. 대신 `trait`과 `?` 연산자가 없으므로, 공통 추상화는 고차 함수로, 에러 전파는 `use x <- result.try(...)`로 표현합니다.
- **Elixir에서 온 경우**: BEAM·OTP 생태계와 `|>` 파이프, 패턴 매칭 철학이 그대로 이어집니다. 다만 매크로가 없고, 맵 대신 레코드/커스텀 타입과 `Dict`를 명확히 구분하며, 런타임 전에 모든 타입 불일치를 잡아냅니다.
- **TypeScript에서 온 경우**: `null`/`undefined`와 `any`가 사라지고 예외(`throw`) 대신 `Result`로 실패 가능성을 타입에 드러냅니다. 객체 지향 클래스 대신 데이터 타입과 순수 함수를 분리해 작성합니다.

## C. 표준 라이브러리(`gleam_stdlib`) 및 주요 생태계 요약

### 핵심 표준 라이브러리 모듈

| 모듈 | 주요 역할 | 대표 함수 |
| --- | --- | --- |
| `gleam/int` | 정수 파싱·변환·연산 | `parse`, `to_string`, `max`, `min`, `sum`, `clamp` |
| `gleam/float` | 부동소수점 변환·반올림 | `parse`, `to_string`, `round`, `ceiling`, `floor` |
| `gleam/string` | UTF-8 문자열 처리 | `trim`, `split`, `join`, `replace`, `uppercase`, `length` |
| `gleam/bool` | 불리언 보조·가드 | `guard`, `lazy_guard`, `to_string`, `negate` |
| `gleam/list` | 리스트 변환·집계·정렬 | `map`, `filter`, `fold`, `find`, `sort`, `group`, `append` |
| `gleam/dict` | 불변 키-값 사전 | `new`, `insert`, `get`, `delete`, `merge`, `from_list` |
| `gleam/set` | 중복 없는 집합 | `new`, `insert`, `contains`, `union`, `intersection` |
| `gleam/option` | 값의 유무 표현 | `Some`, `None`, `map`, `unwrap`, `to_result` |
| `gleam/result` | 성공/실패 흐름 제어 | `map`, `try`, `map_error`, `replace_error`, `unwrap`, `all` |
| `gleam/pair` | 2-튜플 조작 | `first`, `second`, `map_first`, `map_second`, `swap` |
| `gleam/io` | 콘솔 입출력 | `println`, `print`, `print_error` |
| `gleam/dynamic/decode` | 외부 데이터 타입 검증 | `field`, `optional_field`, `string`, `int`, `list`, `one_of`, `then` |

### 실무에서 자주 쓰는 공식/커뮤니티 패키지

| 분야 | 패키지 | 설명 |
| --- | --- | --- |
| JSON | `gleam_json` | JSON 직렬화 및 `decode.Decoder` 기반 파싱 |
| HTTP 공통 | `gleam_http` | `Request` / `Response` 타입, 메서드, 헤더 |
| HTTP 클라이언트 | `gleam_httpc` (BEAM) / `gleam_fetch` (JS) | 타겟별 네트워크 요청 전송 |
| 웹 서버 / 프레임워크 | `mist`, `wisp` | BEAM 고성능 HTTP 서버와 라우팅·미들웨어 |
| 프론트엔드 | `lustre` | Elm 아키텍처 기반 Gleam 웹 UI 프레임워크 |
| OTP / 동시성 | `gleam_erlang`, `gleam_otp` | 프로세스, `Subject`, 액터, 슈퍼바이저 |
| 테스트 | `gleeunit` | BEAM/JS 공용 단위 테스트 러너 |
| 파일 시스템 | `simplifile` | 크로스 타겟 파일 읽기/쓰기 유틸리티 |
| 시간 | `gleam_time` | 날짜·시각 및 기간 타입 |
| SQLite / Postgres | `sqlight`, `pog` | 타입 안전한 데이터베이스 연동 |

## D. 참고 자료

### 공식 문서 및 학습 리소스

- **Gleam 공식 홈페이지**: <https://gleam.run>
- **Gleam 언어 투어 (Language Tour)**: <https://tour.gleam.run> — 브라우저에서 바로 코드를 실행하며 문법을 익힐 수 있는 공식 튜토리얼입니다.
- **Gleam 공식 문서 및 가이드**: <https://gleam.run/documentation/>
- **Gleam 패키지 검색**: <https://packages.gleam.run> — Hex에 등록된 Gleam 패키지를 분야별로 쉽게 찾을 수 있습니다.
- **HexDocs 표준 라이브러리 문서**: <https://hexdocs.pm/gleam_stdlib/>

### 실습 및 커뮤니티

- **Exercism Gleam 트랙**: <https://exercism.org/tracks/gleam> — 단계별 코딩 문제로 함수형 사고와 패턴 매칭을 연습하기 좋습니다.
- **Gleam GitHub 저장소**: <https://github.com/gleam-lang/gleam> — 릴리스 노트와 언어 변경 사항(Changelog)을 확인할 수 있습니다.
- **Gleam 공식 Discord / 뉴스**: 공식 홈페이지 하단 링크를 통해 전 세계 Gleam 개발자와 질문·토론을 나눌 수 있습니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 타입 안전한 할 일 관리 앱](ch18-실전프로젝트할일관리앱.md) | [목차](00-목차.md)
