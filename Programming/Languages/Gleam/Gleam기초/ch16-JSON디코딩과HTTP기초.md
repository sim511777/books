# 16장. JSON 디코딩과 HTTP 기초

📖 [◀ 이전: 15장. Erlang/Elixir와 JavaScript FFI 연동](ch15-Erlang과JS상호운용.md) | [목차](00-목차.md) | [다음: 17장. 문서화, 포맷터, gleeunit 테스트와 배포 ▶](ch17-테스트와배포.md)

---

실무에서 애플리케이션은 혼자 동작하지 않습니다. 외부 REST API에서 데이터를 받아오거나, 프론트엔드와 JSON 메시지를 주고받거나, 직접 HTTP 서버를 열어 요청을 처리합니다. JavaScript나 Python 같은 동적 언어에서는 `JSON.parse()`로 얻은 객체를 곧바로 점(`.`) 표기법으로 꺼내 쓸 수 있지만, 예상과 다른 필드가 오거나 타입이 바뀌면 런타임에 `undefined` 오류나 예외가 터집니다.

정적 타입 언어인 Gleam은 다른 철학을 택합니다. 외부에서 들어오는 데이터(JSON, HTTP 본문 등)는 언제나 **신뢰할 수 없는 `Dynamic` 값**으로 취급하며, **디코더(Decoder)**를 통과시켜 타입이 검증된 Gleam 레코드나 커스텀 타입으로 변환합니다. 이 장에서는 `gleam_json`과 최신 `gleam/dynamic/decode` 모듈을 활용한 JSON 인코딩·디코딩, 그리고 `gleam_http` 생태계를 이용한 HTTP 클라이언트와 서버 기초를 살펴봅니다.

## 16.1 필요한 패키지 설치

Gleam 프로젝트에서 JSON과 HTTP를 다루려면 표준 라이브러리 외에 공식 패키지를 `gleam.toml`에 추가해야 합니다.

```bash
gleam add gleam_json gleam_http gleam_httpc
```

각 패키지의 역할은 다음과 같습니다.

| 패키지 | 역할 | 비고 |
| --- | --- | --- |
| `gleam_stdlib` | `gleam/dynamic`, `gleam/dynamic/decode` 포함 | 기본 포함 |
| `gleam_json` | JSON 문자열 파싱 및 인코딩 | BEAM/JS 공용 |
| `gleam_http` | 요청(`Request`), 응답(`Response`), 메서드, 헤더 등 타입 정의 | BEAM/JS 공용 |
| `gleam_httpc` | Erlang `httpc` 기반 HTTP 클라이언트 | BEAM 타겟 |
| `gleam_fetch` | Web `fetch` API 기반 HTTP 클라이언트 | JS 타겟 |
| `mist` / `wisp` | BEAM 기반 HTTP 서버 및 웹 프레임워크 | 실전 웹 서버용 |

> **참고**: Gleam 생태계에서는 `gleam/http`가 공통 데이터 타입(`Request`, `Response`)만 정의하고, 실제 네트워크 송수신은 타겟에 맞는 패키지(`gleam_httpc`, `gleam_fetch`, `mist` 등)가 담당합니다. 덕분에 비즈니스 로직을 타겟과 독립적으로 유지할 수 있습니다.

## 16.2 JSON 인코딩 (`gleam/json`)

Gleam 값을 JSON 문자열로 바꾸는 작업은 매우 직관적입니다. `gleam/json` 모듈은 각 타입에 대응하는 빌더 함수를 제공하며, 마지막에 `json.to_string()`으로 직렬화합니다.

```gleam
import gleam/io
import gleam/json
import gleam/option.{type Option, None, Some}

pub type User {
  User(id: Int, name: String, active: Bool, nickname: Option(String), tags: List(String))
}

pub fn user_to_json(user: User) -> String {
  json.object([
    #("id", json.int(user.id)),
    #("name", json.string(user.name)),
    #("active", json.bool(user.active)),
    #("nickname", json.nullable(user.nickname, of: json.string)),
    #("tags", json.array(user.tags, of: json.string)),
  ])
  |> json.to_string
}

pub fn main() {
  let alice = User(
    id: 1,
    name: "Alice",
    active: True,
    nickname: Some("ali"),
    tags: ["gleam", "beam"],
  )

  let bob = User(
    id: 2,
    name: "Bob",
    active: False,
    nickname: None,
    tags: [],
  )

  io.println(user_to_json(alice))
  io.println(user_to_json(bob))
}
```

실행 결과는 다음과 같습니다.

```json
{"id":1,"name":"Alice","active":true,"nickname":"ali","tags":["gleam","beam"]}
{"id":2,"name":"Bob","active":false,"nickname":null,"tags":[]}
```

### 자주 쓰는 인코더 함수

| 함수 | 입력 타입 | 생성되는 JSON |
| --- | --- | --- |
| `json.string(s)` | `String` | `"hello"` |
| `json.int(n)` | `Int` | `42` |
| `json.float(f)` | `Float` | `3.14` |
| `json.bool(b)` | `Bool` | `true` / `false` |
| `json.null()` | 없음 | `null` |
| `json.nullable(opt, of: f)` | `Option(a)` | `Some(v)`면 `f(v)`, `None`이면 `null` |
| `json.array(list, of: f)` | `List(a)` | `[...]` |
| `json.object(pairs)` | `List(#(String, Json))` | `{...}` |

`json.object`는 `List(#(String, Json))`을 받으므로, 모든 값이 `json.Json` 타입으로 통일됩니다. 따라서 문자열, 정수, 배열이 섞여 있어도 정적 타입 검사를 완벽하게 통과합니다.

### 중첩 객체와 커스텀 타입 인코딩

커스텀 타입(합 타입)을 JSON으로 변환할 때는 `case` 패턴 매칭으로 각 변형을 명시적으로 매핑합니다.

```gleam
import gleam/json

pub type Role {
  Admin
  Member(team: String)
  Guest
}

pub fn role_to_json(role: Role) -> json.Json {
  case role {
    Admin -> json.object([#("kind", json.string("admin"))])
    Member(team) ->
      json.object([
        #("kind", json.string("member")),
        #("team", json.string(team)),
      ])
    Guest -> json.object([#("kind", json.string("guest"))])
  }
}
```

반환 타입을 `String`이 아니라 `json.Json`으로 두면 다른 `json.object` 내부에 손쉽게 중첩할 수 있고, 최상위 경계에서만 `json.to_string`을 호출하면 됩니다.

## 16.3 JSON 디코딩 (`gleam/dynamic/decode`)

인코딩과 달리 **디코딩(decoding)**은 실패할 수 있는 작업입니다. JSON 문법이 깨져 있을 수도 있고, 필수 필드가 빠져 있을 수도 있으며, 숫자여야 할 자리에 문자열이 들어올 수도 있습니다.

Gleam 1.x의 표준 디코딩 API는 `gleam/dynamic/decode` 모듈입니다. 10장에서 배운 `use` 표현식과 조합하면 선언적이고 읽기 쉬운 디코더를 작성할 수 있습니다.

> **참고**: 오래된 Gleam 블로그나 문서에서는 `gleam/dynamic.{field, string, decode2}` 같은 구형 API가 보일 수 있습니다. 최신 Gleam 1.x 코드에서는 조합하기 훨씬 유연한 `gleam/dynamic/decode`를 사용하는 것이 표준입니다.

### 기본 디코더와 `json.parse`

가장 먼저 `User` 레코드를 디코딩하는 예제를 살펴보겠습니다.

```gleam
import gleam/dynamic/decode
import gleam/io
import gleam/json
import gleam/option.{type Option}
import gleam/string

pub type User {
  User(
    id: Int,
    name: String,
    active: Bool,
    nickname: Option(String),
    tags: List(String),
  )
}

pub fn user_decoder() -> decode.Decoder(User) {
  use id <- decode.field("id", decode.int)
  use name <- decode.field("name", decode.string)
  use active <- decode.field("active", decode.bool)
  use nickname <- decode.field("nickname", decode.optional(decode.string))
  use tags <- decode.field("tags", decode.list(decode.string))
  decode.success(User(id:, name:, active:, nickname:, tags:))
}

pub fn main() {
  let raw =
    "{\"id\":1,\"name\":\"Alice\",\"active\":true,\"nickname\":null,\"tags\":[\"gleam\",\"beam\"]}"

  case json.parse(from: raw, using: user_decoder()) {
    Ok(user) -> io.println("환영합니다, " <> user.name)
    Error(err) -> io.println("디코딩 실패: " <> string.inspect(err))
  }
}
```

이 코드가 동작하는 원리를 단계별로 뜯어보겠습니다.

1. `decode.field("id", decode.int)`는 JSON 객체에서 `"id"` 키를 찾아 정수(`Int`)로 디코딩하는 단계를 정의합니다.
2. `use id <- ...`는 디코딩에 성공한 `Int` 값을 `id` 변수에 바인딩하고, 나머지 단계를 콜백으로 이어줍니다.
3. 모든 필드가 성공하면 `decode.success(User(...))`가 완성된 `User` 값을 반환합니다.
4. `json.parse(from: raw, using: user_decoder())`는 `Result(User, json.DecodeError)`를 반환합니다.

`raw` 문자열의 `"id"`가 `"abc"`처럼 잘못된 타입이면 런타임 예외가 아니라 `Error(UnableToDecode([DecodeError(expected: "Int", found: "String", path: ["id"])]))`처럼 **정확한 위치(`path`)와 원인**이 담긴 에러가 반환됩니다.

### `optional` vs `optional_field`

실무 JSON에서는 두 가지 "없음"이 자주 등장합니다.

- 필드는 **존재**하지만 값이 `null`인 경우: `{"nickname": null}` -> `decode.field("nickname", decode.optional(decode.string))`
- 필드 **자체가 생략**될 수 있는 경우: `{}` -> `decode.optional_field("nickname", None, decode.optional(decode.string))`

`decode.optional_field(key, default, decoder)`는 키가 없을 때 사용할 기본값을 두 번째 인수로 받습니다.

```gleam
import gleam/dynamic/decode
import gleam/option.{type Option, None}

pub type Profile {
  Profile(name: String, bio: Option(String), score: Int)
}

pub fn profile_decoder() -> decode.Decoder(Profile) {
  use name <- decode.field("name", decode.string)
  use bio <- decode.optional_field("bio", None, decode.optional(decode.string))
  use score <- decode.optional_field("score", 0, decode.int)
  decode.success(Profile(name:, bio:, score:))
}
```

이렇게 작성하면 `{"name": "Kim"}`처럼 `bio`와 `score`가 빠진 JSON도 `Profile("Kim", None, 0)`으로 안전하게 파싱됩니다.

### 커스텀 타입(합 타입) 디코딩

JSON 문자열 값에 따라 커스텀 타입으로 변환하려면 `decode.then`과 `decode.failure`를 함께 사용합니다.

```gleam
import gleam/dynamic/decode

pub type Role {
  Admin
  Member(team: String)
  Guest
}

pub fn role_decoder() -> decode.Decoder(Role) {
  use kind <- decode.field("kind", decode.string)
  case kind {
    "admin" -> decode.success(Admin)
    "guest" -> decode.success(Guest)
    "member" -> {
      use team <- decode.field("team", decode.string)
      decode.success(Member(team:))
    }
    _ -> decode.failure(Guest, expected: "Role")
  }
}
```

`decode.failure`의 첫 번째 인수는 타입 검사용 더미 값(실제로 반환되지는 않음)이고, 두 번째 인수는 에러 메시지에 표시될 기대 타입 이름입니다. 이처럼 디코더 자체가 일급 값이므로, 중첩된 객체나 리스트도 `decode.field("role", role_decoder())`, `decode.list(user_decoder())`처럼 자유롭게 합성할 수 있습니다.

### 여러 후보 형태 허용: `decode.one_of`

외부 API가 때로는 정수를, 때로는 숫자 문자열을 돌려줄 때는 `decode.one_of`를 쓸 수 있습니다.

```gleam
import gleam/dynamic/decode
import gleam/int

pub fn flexible_id_decoder() -> decode.Decoder(Int) {
  let string_as_int = {
    use text <- decode.then(decode.string)
    case int.parse(text) {
      Ok(n) -> decode.success(n)
      Error(_) -> decode.failure(0, expected: "numeric String")
    }
  }

  decode.one_of(decode.int, or: [string_as_int])
}
```

`decode.one_of`는 첫 번째 디코더를 먼저 시도하고, 실패하면 `or:` 목록의 디코더를 순서대로 시도합니다.

## 16.4 HTTP 요청과 응답 구조 (`gleam/http`)

이제 JSON을 네트워크 너머로 주고받아 봅시다. `gleam/http`, `gleam/http/request`, `gleam/http/response` 모듈은 불변 레코드로 HTTP 요청과 응답을 표현하며, 파이프 연산자(`|>`)와 함께 쓰기 좋게 설계되어 있습니다.

### 요청 만들기 (`gleam/http/request`)

```gleam
import gleam/http
import gleam/http/request

pub fn build_search_request(query: String, token: String) {
  request.new()
  |> request.set_scheme(http.Https)
  |> request.set_host("api.example.com")
  |> request.set_path("/v1/search")
  |> request.set_method(http.Get)
  |> request.set_query([#("q", query), #("limit", "10")])
  |> request.set_header("authorization", "Bearer " <> token)
  |> request.set_header("accept", "application/json")
}
```

이미 URL 문자열이 있다면 `request.to(url)`로 파싱하는 편이 간편합니다. 반환 타입은 `Result(Request(String), Nil)`입니다.

```gleam
import gleam/http
import gleam/http/request
import gleam/result

pub fn build_create_user_request(body: String) {
  use req <- result.try(request.to("https://api.example.com/v1/users"))

  req
  |> request.set_method(http.Post)
  |> request.set_header("content-type", "application/json")
  |> request.set_body(body)
  |> Ok
}
```

### 응답 다루기 (`gleam/http/response`)

`Response(body)` 역시 단순한 레코드입니다. 상태 코드(`resp.status`), 헤더(`resp.headers`), 본문(`resp.body`)을 읽거나, 서버를 작성할 때는 파이프 연산자로 응답을 조립합니다.

```gleam
import gleam/http/response

pub fn json_response(status: Int, body: String) -> response.Response(String) {
  response.new(status)
  |> response.set_header("content-type", "application/json; charset=utf-8")
  |> response.set_body(body)
}
```

## 16.5 HTTP 클라이언트 요청 보내기 (`gleam_httpc`)

Erlang(BEAM) 타겟에서는 `gleam_httpc` 패키지로 실제 HTTP 요청을 보낼 수 있습니다. `httpc.send(req)`는 `Result(Response(String), HttpError)`를 반환합니다.

다음은 JSON API를 호출해 응답 본문을 곧바로 `User` 리스트로 디코딩하는 전형적인 패턴입니다.

```gleam
import gleam/dynamic/decode
import gleam/http/request
import gleam/httpc
import gleam/io
import gleam/json
import gleam/list
import gleam/result
import gleam/string

pub type Post {
  Post(id: Int, title: String)
}

pub type ApiError {
  InvalidUrl
  NetworkError(httpc.HttpError)
  UnexpectedStatus(Int)
  DecodeError(json.DecodeError)
}

fn post_decoder() -> decode.Decoder(Post) {
  use id <- decode.field("id", decode.int)
  use title <- decode.field("title", decode.string)
  decode.success(Post(id:, title:))
}

pub fn fetch_posts(url: String) -> Result(List(Post), ApiError) {
  use req <- result.try(
    request.to(url)
    |> result.replace_error(InvalidUrl),
  )

  use resp <- result.try(
    httpc.send(req)
    |> result.map_error(NetworkError),
  )

  case resp.status {
    200 ->
      json.parse(from: resp.body, using: decode.list(post_decoder()))
      |> result.map_error(DecodeError)
    code -> Error(UnexpectedStatus(code))
  }
}

pub fn main() {
  case fetch_posts("https://jsonplaceholder.typicode.com/posts") {
    Ok(posts) -> {
      posts
      |> list.take(3)
      |> list.each(fn(post) {
        io.println("#" <> int_to_string(post.id) <> " " <> post.title)
      })
    }
    Error(err) -> io.println("요청 실패: " <> string.inspect(err))
  }
}

fn int_to_string(n: Int) -> String {
  string.inspect(n)
}
```

이 패턴에서 주목할 점이 세 가지 있습니다.

1. **커스텀 에러 타입(`ApiError`)으로 실패 원인 통합**: URL 오류, 네트워크 오류, HTTP 상태 코드 오류, JSON 디코딩 오류를 하나의 합 타입으로 모아 상위 호출부가 `case`로 깔끔하게 분기할 수 있습니다.
2. **`result.replace_error` / `result.map_error`와 `use`의 조화**: 각 단계의 서로 다른 에러 타입을 `ApiError`로 변환해 들여쓰기 없이 직선적인 파이프라인을 만듭니다.
3. **상태 코드의 명시적 검사**: `200`이 아닌 응답(`404`, `500` 등)은 JSON 파싱 전에 걸러내어 `UnexpectedStatus`로 처리합니다.

> **참고**: `gleam_httpc`로 HTTPS 요청을 보낼 때 일부 환경에서는 Erlang `ssl` / `inets` 애플리케이션과 CA 인증서 번들이 필요합니다. 기본 프로젝트 설정에서는 `gleam_httpc`가 의존성을 자동으로 끌어오지만, 최소 Docker 이미지(Alpine 등)에서는 OS에 `ca-certificates` 패키지를 설치해야 TLS 검증이 통과합니다.

## 16.6 HTTP 서버 기초 맛보기

클라이언트뿐 아니라 웹 서버를 작성할 때도 `gleam/http`와 동일한 추상화가 쓰입니다. BEAM 생태계에서는 고성능 HTTP 서버 `mist`와 그 위에 얹힌 경량 웹 프레임워크 `wisp` 조합이 가장 널리 쓰입니다.

`wisp`에서는 라우팅을 단순한 **리스트 패턴 매칭**으로 작성합니다.

```gleam
import gleam/http.{Get, Post}
import gleam/http/request
import gleam/json
import wisp.{type Request, type Response}

pub fn handle_request(req: Request) -> Response {
  case wisp.path_segments(req) {
    [] -> wisp.ok() |> wisp.string_body("Hello, Gleam!")
    ["api", "users"] -> handle_users(req)
    ["api", "users", id] -> handle_user_detail(req, id)
    _ -> wisp.not_found()
  }
}

fn handle_users(req: Request) -> Response {
  case req.method {
    Get -> {
      let body =
        json.object([#("users", json.array(["Alice", "Bob"], of: json.string))])
        |> json.to_string
      wisp.json_response(body, 200)
    }
    Post -> {
      use json_body <- wisp.require_json(req)
      // json_body를 decode.run(json_body, user_decoder())로 디코딩해 처리
      let _ = json_body
      wisp.created()
    }
    _ -> wisp.method_not_allowed([Get, Post])
  }
}

fn handle_user_detail(_req: Request, id: String) -> Response {
  let body = json.object([#("id", json.string(id))]) |> json.to_string
  wisp.json_response(body, 200)
}
```

복잡한 데코레이터나 정규식 라우터 없이도, `wisp.path_segments(req)`가 반환한 `List(String)`에 Gleam의 기본 `case` 패턴 매칭을 적용하는 것만으로 가독성 높고 안전한 라우팅이 완성됩니다. 또한 `wisp.require_json` 역시 10장에서 배운 `use` 표현식으로 동작하므로 잘못된 JSON이나 큰 요청 본문에 대한 에러 응답을 자동으로 처리합니다.

## 16.7 자주 겪는 실수와 팁

- **헤더 이름은 소문자**: `gleam/http`에서 모든 헤더 키는 소문자(`"content-type"`, `"authorization"`)로 정규화하는 것이 관례입니다. `request.set_header`와 `response.set_header`도 내부적으로 소문자로 변환합니다.
- **인코딩/디코딩 함수 이름 통일**: `user_to_json(user)`와 `user_decoder()`처럼 모듈마다 일관된 네이밍 규칙을 정해두면 팀 프로젝트에서 재사용하기 좋습니다.
- **에러 디버깅**: 디코더 실패 시 반환되는 `decode.DecodeError`의 `path` 필드를 출력하면 중첩 JSON의 어느 키에서 문제가 생겼는지 즉시 알 수 있습니다.

## 요약

- 외부 JSON은 `Dynamic` 값으로 취급하며, 반드시 디코더를 거쳐 Gleam 타입으로 변환합니다.
- `gleam/json`의 `json.object`, `json.string`, `json.int`, `json.array`, `json.nullable`과 `json.to_string`으로 타입 안전하게 JSON을 생성합니다.
- Gleam 1.x의 표준 디코딩은 `gleam/dynamic/decode`와 `use` 표현식을 조합하며, `decode.field`, `decode.optional`, `decode.optional_field`, `decode.one_of`, `decode.then`으로 복잡한 구조도 선언적으로 파싱합니다.
- `gleam/http`는 타겟 독립적인 `Request`·`Response` 타입을 제공하며, BEAM 클라이언트는 `gleam_httpc`, JS 클라이언트는 `gleam_fetch`, 서버는 `mist` + `wisp` 조합을 주로 사용합니다.
- URL 파싱, 네트워크 통신, HTTP 상태 코드, JSON 디코딩 실패를 하나의 커스텀 에러 타입으로 통합하면 `result.try`와 `use`로 깔끔한 에러 흐름을 만들 수 있습니다.

## 연습문제

1. `Book(title: String, author: String, year: Int, pages: Option(Int))` 타입을 정의하고, 이를 JSON 문자열로 변환하는 `book_to_json` 함수와 `decode.Decoder(Book)`을 반환하는 `book_decoder` 함수를 작성해 보세요.
2. 위 `book_decoder`에서 `pages` 필드가 JSON 객체에서 아예 생략되어도 `None`으로 디코딩되도록 수정해 보세요.
3. `"low"`, `"medium"`, `"high"` 문자열을 각각 `Priority` 커스텀 타입(`Low`, `Medium`, `High`)으로 디코딩하는 `priority_decoder`를 작성하고, 알 수 없는 문자열이 들어올 때 에러가 반환되는지 확인해 보세요.
4. `https://api.example.com/v1/items`에 쿼리 파라미터 `page=2`, `sort=desc`와 `x-api-key` 헤더를 포함해 `GET` 요청을 생성하는 `build_items_request` 함수를 작성해 보세요.
5. `fetch_posts` 예제에서 응답 JSON이 단일 객체(`{"data": [...]}`)로 감싸져 있다고 가정할 때, `decode.field("data", decode.list(post_decoder()))`를 활용해 이를 파싱하도록 수정해 보세요.

---

📖 [◀ 이전: 15장. Erlang/Elixir와 JavaScript FFI 연동](ch15-Erlang과JS상호운용.md) | [목차](00-목차.md) | [다음: 17장. 문서화, 포맷터, gleeunit 테스트와 배포 ▶](ch17-테스트와배포.md)
