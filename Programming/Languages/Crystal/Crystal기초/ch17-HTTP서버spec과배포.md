# 17장. HTTP 서버, spec 테스트와 shards 배포

📖 [◀ 이전: 16장. C 라이브러리 바인딩(lib)](ch16-C라이브러리바인딩.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 고속 JSON API 서버 구축 ▶](ch18-실전프로젝트JSONAPI서버.md)

---

언어를 실제 서비스에 투입하려면 핵심 문법만으로는 부족합니다. 요청을 받아 응답하는 웹 서버를 띄울 수 있어야 하고, 변경 사항이 기존 기능을 망가뜨리지 않도록 자동화된 테스트를 작성해야 하며, 외부 라이브러리를 관리하고 최적화된 단일 바이너리로 배포할 수 있어야 합니다.

Crystal은 이 모든 과정을 **표준 라이브러리와 기본 도구**만으로 해결할 수 있도록 설계되어 있습니다. 이 장에서는 `HTTP::Server`와 미들웨어(`HTTP::Handler`), 내장 테스트 프레임워크 `spec`, 그리고 `shards`를 활용한 패키지 관리와 릴리스 배포 전략을 다룹니다.

---

## 17.1 `HTTP::Server` 기본 구조와 동작 원리

Crystal의 `HTTP::Server`는 외부 의존성 없이 표준 라이브러리(`require "http/server"`)에 포함되어 있습니다. 내부적으로 각 클라이언트 연결마다 경량 `Fiber`를 생성하므로, 수천 개의 동시 연결도 적은 메모리로 처리할 수 있습니다.

```crystal
require "http/server"

server = HTTP::Server.new do |context|
  context.response.content_type = "text/plain; charset=utf-8"
  context.response.print "안녕하세요, Crystal HTTP 서버입니다! 요청 경로: #{context.request.path}"
end

address = server.bind_tcp "127.0.0.1", 8080
puts "서버가 http://#{address} 에서 실행 중입니다."
server.listen
```

위 코드를 `server.cr`로 저장하고 `crystal run server.cr`로 실행한 뒤 브라우저나 `curl http://127.0.0.1:8080/hello`로 접속하면 다음 응답을 확인할 수 있습니다.

```text
안녕하세요, Crystal HTTP 서버입니다! 요청 경로: /hello
```

`HTTP::Server` 블록에 전달되는 `context`는 `HTTP::Server::Context` 객체이며, 두 가지 핵심 속성을 가집니다.

- `context.request`: 클라이언트 요청 정보(`method`, `path`, `resource`, `headers`, `query_params`, `body`, `cookies` 등)
- `context.response`: 서버 응답 제어(`status`, `status_code`, `content_type`, `headers`, `cookies`, `print`, `puts` 등)

---

## 17.2 핸들러 체인(`HTTP::Handler`)과 미들웨어

실제 웹 서버에서는 로깅, 에러 처리, 압축, 인증 같은 공통 로직을 요청 처리 로직과 분리합니다. Crystal에서는 `HTTP::Handler` 모듈을 `include`한 클래스가 미들웨어 역할을 수행합니다.

```crystal
require "http/server"

class TimingHandler
  include HTTP::Handler

  def call(context : HTTP::Server::Context)
    start = Time.monotonic
    call_next(context)
    elapsed = Time.monotonic - start
    context.response.headers["X-Response-Time-Ms"] = elapsed.total_milliseconds.round(2).to_s
    puts "[#{context.request.method}] #{context.request.path} -> #{context.response.status_code} (#{elapsed.total_milliseconds.round(2)}ms)"
  end
end

server = HTTP::Server.new([
  HTTP::ErrorHandler.new,
  HTTP::LogHandler.new,
  TimingHandler.new,
]) do |context|
  context.response.content_type = "text/plain; charset=utf-8"
  context.response.print "미들웨어 체인을 통과한 응답입니다."
end

address = server.bind_tcp "127.0.0.1", 8080
puts "http://#{address} 에서 실행 중..."
server.listen
```

`HTTP::Server.new([핸들러1, 핸들러2, ...])`에 배열로 넘긴 핸들러들은 순서대로 연결 리스트처럼 체인을 형성합니다. 각 핸들러 안에서 `call_next(context)`를 호출하면 다음 핸들러(마지막에는 기본 블록)로 제어가 넘어갑니다. 반대로 인증 실패처럼 요청을 조기 종료하고 싶다면 `call_next`를 호출하지 않고 곧바로 `context.response`에 응답을 작성한 뒤 `return`하면 됩니다.

> **참고**: 표준 라이브러리에는 다음과 같은 유용한 기본 핸들러가 포함되어 있습니다.
> - `HTTP::ErrorHandler`: 처리되지 않은 예외를 잡아 500 응답으로 변환
> - `HTTP::LogHandler`: 요청·응답 정보를 표준 `Log`로 출력
> - `HTTP::CompressHandler`: `Accept-Encoding`에 따라 gzip/deflate 압축 적용
> - `HTTP::StaticFileHandler`: 지정된 디렉터리의 정적 파일 서빙

---

## 17.3 라우팅, 쿼리 파라미터, JSON 응답

표준 라이브러리만으로도 간단한 메서드·경로 기반 라우팅과 JSON 응답을 깔끔하게 구현할 수 있습니다.

```crystal
require "http/server"
require "json"

server = HTTP::Server.new do |context|
  request = context.request
  response = context.response
  response.content_type = "application/json; charset=utf-8"

  case {request.method, request.path}
  when {"GET", "/health"}
    {status: "ok", timestamp: Time.utc.to_unix}.to_json(response)
  when {"GET", "/greet"}
    name = request.query_params["name"]? || "손님"
    {message: "안녕하세요, #{name}님!"}.to_json(response)
  when {"POST", "/echo"}
    body_text = request.body.try(&.gets_to_end) || ""
    response.status = :created
    {received: body_text, bytes: body_text.bytesize}.to_json(response)
  else
    response.status = :not_found
    {error: "요청한 경로를 찾을 수 없습니다.", path: request.path}.to_json(response)
  end
end

address = server.bind_tcp "127.0.0.1", 8080
puts "http://#{address} 실행 중"
server.listen
```

여기서 주목할 관용구는 `obj.to_json(response)`입니다. 문자열을 메모리에 통째로 만들었다가 쓰는 대신, `HTTP::Server::Response` 스트림(`IO`)에 곧바로 JSON을 직렬화해 쓰므로 메모리 할당과 복사 비용을 크게 줄일 수 있습니다.

또한 `request.query_params["name"]?`처럼 `?`를 붙이면 키가 없을 때 예외 대신 `nil`을 반환하므로, `|| "손님"`으로 안전하게 기본값을 지정할 수 있습니다.

---

## 17.4 `spec` 표준 프레임워크로 테스트 작성하기

Crystal은 별도의 서드파티 패키지 없이 `require "spec"`만으로 BDD 스타일의 테스트를 작성하고 실행할 수 있습니다.

일반적인 프로젝트에서는 `src/` 아래에 구현 코드를 두고, `spec/` 아래에 `*_spec.cr` 파일을 작성합니다.

```crystal
# src/calculator.cr
module Calculator
  def self.add(a : Int32, b : Int32) : Int32
    a + b
  end

  def self.divide(a : Float64, b : Float64) : Float64
    raise DivisionByZeroError.new("0으로 나눌 수 없습니다.") if b == 0.0
    a / b
  end
end
```

```crystal
# spec/calculator_spec.cr
require "spec"
require "../src/calculator"

describe Calculator do
  describe ".add" do
    it "두 정수의 합을 반환한다" do
      Calculator.add(2, 3).should eq(5)
      Calculator.add(-1, 1).should eq(0)
    end
  end

  describe ".divide" do
    it "실수 나눗셈 결과를 반환한다" do
      Calculator.divide(10.0, 4.0).should eq(2.5)
    end

    it "0으로 나누면 DivisionByZeroError를 발생시킨다" do
      expect_raises(DivisionByZeroError) do
        Calculator.divide(5.0, 0.0)
      end
    end
  end
end
```

프로젝트 루트에서 다음 명령으로 전체 테스트를 실행합니다.

```bash
crystal spec
```

특정 파일이나 줄 번호만 골라 실행할 수도 있습니다.

```bash
crystal spec spec/calculator_spec.cr
crystal spec spec/calculator_spec.cr:14
```

### 자주 쓰는 `spec` 기대치(expectation)와 훅

| 표현식 | 의미 |
| --- | --- |
| `actual.should eq(expected)` | 값이 같은지 검증 (`==`) |
| `actual.should_not eq(expected)` | 값이 다른지 검증 |
| `actual.should be_true` / `be_false` | 불리언 값 검증 |
| `actual.should be_nil` / `be_truthy` | `nil` 또는 참 평가 여부 검증 |
| `arr.should contain(item)` | 컬렉션 포함 여부 검증 |
| `expect_raises(ErrorClass) { ... }` | 특정 예외 발생 검증 |
| `before_each { ... }` / `after_each { ... }` | 각 `it` 블록 전후 실행 |
| `pending "설명" { ... }` | 아직 구현하지 않은 테스트 표시 |

### HTTP 핸들러 단위 테스트

실제 TCP 포트를 열지 않고도 `IO::Memory`와 `HTTP::Server::Context`를 조합해 핸들러를 빠르게 단위 테스트할 수 있습니다.

```crystal
require "spec"
require "http/server"

def run_request(method : String, path : String, handler : HTTP::Handler)
  io = IO::Memory.new
  request = HTTP::Request.new(method, path)
  response = HTTP::Server::Response.new(io)
  context = HTTP::Server::Context.new(request, response)

  handler.call(context)
  response.close

  io.rewind
  raw = io.gets_to_end
  {status: response.status_code, raw: raw}
end

class HealthHandler
  include HTTP::Handler

  def call(context)
    if context.request.path == "/health"
      context.response.status = :ok
      context.response.print "OK"
    else
      context.response.status = :not_found
      context.response.print "Not Found"
    end
  end
end

describe HealthHandler do
  it "/health 요청에 200 OK를 반환한다" do
    res = run_request("GET", "/health", HealthHandler.new)
    res[:status].should eq(200)
    res[:raw].should contain("OK")
  end
end
```

---

## 17.5 `shards` 패키지 관리와 `shard.yml` 심화

`shards`는 Crystal의 공식 의존성 관리 도구입니다. `crystal init app my_app`으로 프로젝트를 생성하면 루트에 `shard.yml` 파일이 만들어집니다.

```yaml
name: my_app
version: 0.1.0

authors:
  - 홍길동 <hong@example.com>

crystal: ">= 1.10.0, < 2.0.0"
license: MIT

targets:
  my_app:
    main: src/my_app.cr

dependencies:
  kemal:
    github: kemalcr/kemal
    version: ~> 1.5.0

development_dependencies:
  ameba:
    github: crystal-ameba/ameba
    version: ~> 1.6.0

scripts:
  postinstall: echo "의존성 설치가 완료되었습니다."
```

주요 섹션의 역할은 다음과 같습니다.

- `targets`: `shards build` 실행 시 컴파일할 실행 파일 이름과 진입점 파일을 지정합니다.
- `dependencies`: 실행 시점에 필요한 외부 라이브러리(shard)를 선언합니다.
- `development_dependencies`: 테스트·린트 등 개발 시에만 필요한 도구를 선언합니다.
- `version: ~> 1.5.0`: 시맨틱 버저닝 범위(1.5.0 이상 1.6.0 미만)를 의미합니다.

| 명령어 | 설명 |
| --- | --- |
| `shards install` | `shard.yml`과 `shard.lock`을 기준으로 의존성 설치 |
| `shards update` | 허용 버전 범위 내에서 의존성을 최신으로 갱신하고 `shard.lock` 갱신 |
| `shards check` | 설치된 의존성이 `shard.lock`과 일치하는지 확인 |
| `shards build` | `targets`에 정의된 실행 파일 빌드 |
| `shards build --production --release` | 개발 의존성 없이 릴리스 최적화 빌드 |

> **참고**: 애플리케이션 프로젝트에서는 `shard.lock`을 Git 저장소에 반드시 커밋해 모든 개발자와 CI 서버가 동일한 버전으로 빌드되도록 유지하세요. 반대로 다른 사람이 가져다 쓸 **라이브러리** 프로젝트에서는 일반적으로 `shard.lock`을 커밋하지 않습니다.

---

## 17.6 릴리스 빌드와 배포 전략

개발 중에는 빠른 컴파일을 위해 최적화 없이 `crystal run`을 사용하지만, 운영 환경에 배포할 때는 반드시 릴리스 옵션을 켜서 컴파일해야 합니다.

```bash
# 최적화 + 디버그 심볼 제거
crystal build --release --no-debug src/my_app.cr -o bin/my_app

# shards를 통한 릴리스 빌드
shards build --production --release --no-debug
```

`--release` 플래그는 LLVM 최적화 패스를 활성화해 실행 속도를 수 배 이상 끌어올립니다. 대신 컴파일 시간이 길어지므로 개발·테스트 중에는 생략하고 CI/CD 배포 단계에서만 사용합니다.

### 코드 품질 도구와 문서화

Crystal 기본 CLI에는 유용한 보조 도구가 내장되어 있습니다.

```bash
crystal tool format           # 프로젝트 전체 코드 자동 포매팅
crystal tool format --check   # CI에서 포매팅 규칙 준수 여부만 검사
crystal docs                  # 문서 주석(#)을 기반으로 HTML API 문서 생성
```

### 정적 링크와 Docker 배포

Linux 컨테이너 환경에 배포할 때는 Alpine Linux 기반 이미지에서 `--static` 옵션을 사용하면 런타임 의존성이 거의 없는 가벼운 단일 바이너리를 만들 수 있습니다.

```dockerfile
# 1단계: 빌드 스테이지
FROM crystallang/crystal:1.14-alpine AS builder
WORKDIR /app

COPY shard.yml shard.lock ./
RUN shards install --production

COPY src ./src
RUN shards build --production --release --no-debug --static

# 2단계: 최소 실행 스테이지
FROM scratch
COPY --from=builder /app/bin/my_app /my_app
EXPOSE 8080
ENTRYPOINT ["/my_app"]
```

이 멀티 스테이지 빌드를 사용하면 최종 컨테이너 이미지 크기가 수 MB 수준으로 작아지며, 공격 표면도 최소화됩니다.

---

## 요약

- `HTTP::Server`는 각 연결마다 경량 `Fiber`를 할당하며, 별도 프레임워크 없이도 높은 동시성을 제공합니다.
- `HTTP::Handler`를 `include`해 미들웨어를 작성하고, `call_next(context)`로 요청·응답 흐름을 체인처럼 연결할 수 있습니다.
- `obj.to_json(context.response)`처럼 `IO`에 직접 직렬화하면 불필요한 문자열 메모리 할당을 줄일 수 있습니다.
- 표준 `spec` 프레임워크(`describe`, `it`, `should`, `expect_raises`)로 단위 테스트와 `IO::Memory` 기반 핸들러 테스트를 손쉽게 작성할 수 있습니다.
- `shards`와 `shard.yml`로 의존성과 빌드 타깃을 관리하고, `shards build --production --release --no-debug`로 운영용 최적화 바이너리를 생성합니다.

## 연습문제

1. `HTTP::Server`를 이용해 `GET /time` 요청에는 현재 UTC 시각을 JSON으로, `GET /add?a=3&b=5` 요청에는 두 정수의 합을 JSON으로 반환하는 서버를 작성해 보세요. (인자가 숫자가 아니면 `400 Bad Request`를 반환하세요.)
2. 모든 응답에 `X-Powered-By: Crystal` 헤더를 추가하는 `CustomHeaderHandler` 미들웨어를 구현하고 `HTTP::Server`에 연결해 보세요.
3. 특정 경로(`/secret`)에 대해 `Authorization` 헤더가 `"Bearer my-token"`이 아니면 `401 Unauthorized`를 반환하고 다음 핸들러를 호출하지 않는 `AuthHandler`를 작성해 보세요.
4. `IO::Memory`와 `HTTP::Server::Context`를 사용해 연습문제 3의 `AuthHandler`가 토큰이 없을 때 `401`, 올바른 토큰일 때 `200`을 반환하는지 검증하는 `spec` 테스트를 작성해 보세요.
5. `crystal init app hello_web`으로 새 프로젝트를 생성한 뒤, `shard.yml`의 `targets`와 `crystal` 버전 범위를 확인하고 `shards build --release`로 실행 파일을 빌드해 실행해 보세요.

---

📖 [◀ 이전: 16장. C 라이브러리 바인딩(lib)](ch16-C라이브러리바인딩.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 고속 JSON API 서버 구축 ▶](ch18-실전프로젝트JSONAPI서버.md)
