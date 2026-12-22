# 18장. 실전 프로젝트: 고속 JSON API 서버 구축

📖 [◀ 이전: 17장. HTTP 서버, spec 테스트와 shards 배포](ch17-HTTP서버spec과배포.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 Crystal의 핵심 개념—정적 타입 추론과 `nil` 안전성, `struct`와 `enum`, `JSON::Serializable`, `Mutex` 기반 동시성 안전성, `HTTP::Server`와 `HTTP::Handler`, 그리고 `spec` 테스트—을 모두 모아 하나의 완성된 백엔드 서비스를 만들어 보겠습니다.

이 장에서는 외부 프레임워크 의존성 없이 순수 표준 라이브러리만으로 동작하는 **할 일(Task) 관리 REST JSON API 서버**(`task_api`)를 처음부터 끝까지 구축합니다. 컴파일 타임에 타입 오류를 잡아내고, 응답 시 `IO` 스트림에 JSON을 직접 직렬화해 고속으로 동작하며, `spec` 테스트로 모든 엔드포인트를 검증할 수 있는 실무형 구조로 설계합니다.

---

## 18.1 프로젝트 설계와 API 명세

먼저 프로젝트의 디렉터리 구조와 API 엔드포인트를 명확하게 정의합니다.

### 디렉터리 구조

```text
task_api/
├── shard.yml
├── src/
│   ├── models.cr       # 도메인 모델과 JSON 요청/응답 구조체
│   ├── store.cr        # 동시성 안전한 인메모리 저장소
│   ├── handlers.cr     # 미들웨어와 라우터/CRUD 핸들러
│   └── task_api.cr     # 서버 진입점 및 시그널 처리
└── spec/
    └── api_spec.cr     # CRUD 전체 흐름 단위/통합 테스트
```

### API 엔드포인트 명세

| 메서드 | 경로 | 설명 | 성공 상태 |
| --- | --- | --- | --- |
| `GET` | `/health` | 서버 상태 확인 | `200 OK` |
| `GET` | `/api/tasks` | 할 일 목록 조회 (`?status=todo|done` 필터 지원) | `200 OK` |
| `POST` | `/api/tasks` | 새 할 일 생성 | `201 Created` |
| `GET` | `/api/tasks/:id` | 단일 할 일 조회 | `200 OK` |
| `PATCH` | `/api/tasks/:id` | 할 일 제목/상태 부분 수정 | `200 OK` |
| `DELETE` | `/api/tasks/:id` | 할 일 삭제 | `204 No Content` |

### `shard.yml`

```yaml
name: task_api
version: 0.1.0

crystal: ">= 1.10.0, < 2.0.0"

targets:
  task_api:
    main: src/task_api.cr
```

---

## 18.2 도메인 모델과 JSON 직렬화 (`src/models.cr`)

Crystal의 `JSON::Serializable` 모듈을 `include`하면 컴파일 타임 매크로가 자동으로 `from_json`과 `to_json` 메서드를 생성해 줍니다. 런타임 리플렉션이 없으므로 매우 빠르며, 필드 타입이 맞지 않는 JSON 요청은 파싱 단계에서 즉시 `JSON::SerializableError`로 거부됩니다.

```crystal
# src/models.cr
require "json"

enum TaskStatus
  Todo
  InProgress
  Done

  def self.parse_param(raw : String) : TaskStatus?
    case raw.downcase
    when "todo"        then Todo
    when "in_progress" then InProgress
    when "done"        then Done
    else                    nil
    end
  end
end

struct Task
  include JSON::Serializable

  getter id : Int64
  getter title : String
  getter status : TaskStatus
  getter created_at : Time
  getter updated_at : Time

  def initialize(
    @id : Int64,
    @title : String,
    @status : TaskStatus = TaskStatus::Todo,
    @created_at : Time = Time.utc,
    @updated_at : Time = Time.utc
  )
  end

  def with_update(title : String? = nil, status : TaskStatus? = nil) : Task
    Task.new(
      id: @id,
      title: title || @title,
      status: status || @status,
      created_at: @created_at,
      updated_at: Time.utc
    )
  end
end

struct CreateTaskRequest
  include JSON::Serializable

  getter title : String
end

struct UpdateTaskRequest
  include JSON::Serializable

  getter title : String?
  getter status : TaskStatus?
end

struct ErrorResponse
  include JSON::Serializable

  getter error : String

  def initialize(@error : String)
  end
end
```

`Task`를 불변(immutable)에 가까운 `struct`로 설계한 점에 주목해 보세요. 수정 시에는 기존 필드를 직접 변경하는 대신 `with_update`로 새 `Task` 값을 만들어 저장소에 교체하므로, 다른 Fiber가 직렬화 중인 데이터를 실수로 덮어쓰는 경쟁 조건을 원천적으로 줄일 수 있습니다.

---

## 18.3 동시성 안전한 저장소 (`src/store.cr`)

`HTTP::Server`는 여러 요청을 동시에 여러 `Fiber`(그리고 멀티스레드 프리뷰 모드에서는 여러 OS 스레드)에서 처리합니다. 따라서 공유 `Hash`와 ID 시퀀스를 다룰 때는 `Mutex`로 임계 영역을 보호해야 합니다.

```crystal
# src/store.cr
require "sync/mutex"
require "./models"

class TaskStore
  @mutex = Mutex.new
  @next_id = 1_i64
  @items = Hash(Int64, Task).new

  def list(status : TaskStatus? = nil) : Array(Task)
    @mutex.synchronize do
      if filter = status
        @items.values.select { |task| task.status == filter }.sort_by(&.id)
      else
        @items.values.sort_by(&.id)
      end
    end
  end

  def find(id : Int64) : Task?
    @mutex.synchronize do
      @items[id]?
    end
  end

  def create(title : String) : Task
    trimmed = title.strip
    raise ArgumentError.new("title은 비어 있을 수 없습니다.") if trimmed.empty?

    @mutex.synchronize do
      id = @next_id
      @next_id += 1
      task = Task.new(id: id, title: trimmed)
      @items[id] = task
      task
    end
  end

  def update(id : Int64, title : String? = nil, status : TaskStatus? = nil) : Task?
    cleaned_title = if t = title
                      trimmed = t.strip
                      raise ArgumentError.new("title은 비어 있을 수 없습니다.") if trimmed.empty?
                      trimmed
                    end

    @mutex.synchronize do
      existing = @items[id]?
      return nil unless existing

      updated = existing.with_update(title: cleaned_title, status: status)
      @items[id] = updated
      updated
    end
  end

  def delete(id : Int64) : Bool
    @mutex.synchronize do
      !@items.delete(id).nil?
    end
  end
end
```

> **참고**: Crystal 1.x 구버전 환경에서 `require "sync/mutex"` 대신 `require "mutex"`를 사용하는 경우도 있습니다. `TaskStore`의 공개 인터페이스(`list`, `find`, `create`, `update`, `delete`)가 깔끔하게 분리되어 있으므로, 나중에 이 계층을 PostgreSQL이나 SQLite3 어댑터로 교체해도 핸들러 코드는 거의 수정할 필요가 없습니다.

---

## 18.4 미들웨어와 라우터 구현 (`src/handlers.cr`)

이제 공통 미들웨어(예외 처리, 응답 시간 기록)와 JSON 응답 헬퍼, 그리고 REST 라우터를 작성합니다.

```crystal
# src/handlers.cr
require "http/server"
require "json"
require "./models"
require "./store"

module JsonResponder
  def self.write(context : HTTP::Server::Context, status : HTTP::Status, payload) : Nil
    response = context.response
    response.status = status
    response.content_type = "application/json; charset=utf-8"
    payload.to_json(response)
  end

  def self.error(context : HTTP::Server::Context, status : HTTP::Status, message : String) : Nil
    write(context, status, ErrorResponse.new(message))
  end
end

class ApiErrorHandler
  include HTTP::Handler

  def call(context : HTTP::Server::Context)
    call_next(context)
  rescue ex : JSON::SerializableError | JSON::ParseException
    JsonResponder.error(context, :bad_request, "잘못된 JSON 요청입니다: #{ex.message}")
  rescue ex : ArgumentError
    JsonResponder.error(context, :unprocessable_entity, ex.message || "유효하지 않은 입력입니다.")
  rescue ex : Exception
    STDERR.puts "[ERROR] #{ex.class}: #{ex.message}"
    JsonResponder.error(context, :internal_server_error, "서버 내부 오류가 발생했습니다.")
  end
end

class RequestTimingHandler
  include HTTP::Handler

  def call(context : HTTP::Server::Context)
    start = Time.monotonic
    call_next(context)
    elapsed_ms = (Time.monotonic - start).total_milliseconds.round(2)
    context.response.headers["X-Response-Time-Ms"] = elapsed_ms.to_s
  end
end

class TaskRouter
  include HTTP::Handler

  TASK_ID_PATTERN = %r{\A/api/tasks/(\d+)\z}

  def initialize(@store : TaskStore)
  end

  def call(context : HTTP::Server::Context)
    request = context.request
    method = request.method
    path = request.path

    if method == "GET" && path == "/health"
      JsonResponder.write(context, :ok, {status: "ok"})
      return
    end

    if path == "/api/tasks"
      case method
      when "GET"  then handle_list(context)
      when "POST" then handle_create(context)
      else             JsonResponder.error(context, :method_not_allowed, "허용되지 않은 HTTP 메서드입니다.")
      end
      return
    end

    if match = TASK_ID_PATTERN.match(path)
      id = match[1].to_i64
      case method
      when "GET"    then handle_show(context, id)
      when "PATCH"  then handle_update(context, id)
      when "DELETE" then handle_delete(context, id)
      else               JsonResponder.error(context, :method_not_allowed, "허용되지 않은 HTTP 메서드입니다.")
      end
      return
    end

    JsonResponder.error(context, :not_found, "요청한 경로를 찾을 수 없습니다.")
  end

  private def handle_list(context : HTTP::Server::Context)
    raw_status = context.request.query_params["status"]?
    status_filter = if raw_status
                      parsed = TaskStatus.parse_param(raw_status)
                      raise ArgumentError.new("지원하지 않는 status 값입니다: #{raw_status}") unless parsed
                      parsed
                    end

    tasks = @store.list(status_filter)
    JsonResponder.write(context, :ok, tasks)
  end

  private def handle_create(context : HTTP::Server::Context)
    body = read_body(context)
    payload = CreateTaskRequest.from_json(body)
    task = @store.create(payload.title)
    JsonResponder.write(context, :created, task)
  end

  private def handle_show(context : HTTP::Server::Context, id : Int64)
    task = @store.find(id)
    unless task
      JsonResponder.error(context, :not_found, "할 일(id=#{id})을 찾을 수 없습니다.")
      return
    end

    JsonResponder.write(context, :ok, task)
  end

  private def handle_update(context : HTTP::Server::Context, id : Int64)
    body = read_body(context)
    payload = UpdateTaskRequest.from_json(body)
    task = @store.update(id, title: payload.title, status: payload.status)
    unless task
      JsonResponder.error(context, :not_found, "할 일(id=#{id})을 찾을 수 없습니다.")
      return
    end

    JsonResponder.write(context, :ok, task)
  end

  private def handle_delete(context : HTTP::Server::Context, id : Int64)
    deleted = @store.delete(id)
    unless deleted
      JsonResponder.error(context, :not_found, "할 일(id=#{id})을 찾을 수 없습니다.")
      return
    end

    context.response.status = :no_content
  end

  private def read_body(context : HTTP::Server::Context) : String
    body = context.request.body.try(&.gets_to_end) || ""
    raise ArgumentError.new("요청 본문이 비어 있습니다.") if body.blank?
    body
  end
end

def build_server(store : TaskStore) : HTTP::Server
  HTTP::Server.new([
    RequestTimingHandler.new,
    ApiErrorHandler.new,
    TaskRouter.new(store),
  ])
end
```

핸들러 체인의 순서가 중요합니다. `RequestTimingHandler`가 가장 바깥에 있으므로, `ApiErrorHandler`가 예외를 잡아 JSON 에러 응답을 내려줄 때조차 `X-Response-Time-Ms` 헤더가 일관되게 기록됩니다.

---

## 18.5 서버 진입점과 우아한 종료 (`src/task_api.cr`)

실제 서비스에서는 `SIGINT`(`Ctrl+C`)나 `SIGTERM`(Docker/Kubernetes 종료 신호)을 받았을 때 진행 중인 요청을 마치고 깔끔하게 서버를 닫는 **우아한 종료(Graceful Shutdown)** 처리가 필수입니다.

```crystal
# src/task_api.cr
require "./handlers"

host = ENV.fetch("HOST", "0.0.0.0")
port = ENV.fetch("PORT", "8080").to_i

store = TaskStore.new
server = build_server(store)

# 종료 시그널 수신 시 안전하게 서버 닫기
Signal::INT.trap do
  puts "\nSIGINT 수신: 서버를 종료합니다..."
  server.close
end

Signal::TERM.trap do
  puts "\nSIGTERM 수신: 서버를 종료합니다..."
  server.close
end

address = server.bind_tcp(host, port)
puts "task_api 서버 실행 중: http://#{address}"
server.listen
puts "서버가 정상적으로 종료되었습니다."
```

---

## 18.6 `spec` 통합 테스트 작성 (`spec/api_spec.cr`)

실제 TCP 포트를 열지 않고도 `ApiErrorHandler` → `TaskRouter` 체인 전체에 가짜 HTTP 요청을 통과시켜 생성·조회·수정·삭제와 오류 응답을 모두 검증할 수 있습니다.

```crystal
# spec/api_spec.cr
require "spec"
require "http/server"
require "json"
require "../src/handlers"

private def dispatch(
  store : TaskStore,
  method : String,
  path : String,
  body : String? = nil
)
  io = IO::Memory.new
  body_io = body ? IO::Memory.new(body) : nil
  request = HTTP::Request.new(method, path, body: body_io)
  response = HTTP::Server::Response.new(io)
  context = HTTP::Server::Context.new(request, response)

  error_handler = ApiErrorHandler.new
  router = TaskRouter.new(store)
  error_handler.next = router

  error_handler.call(context)
  response.close

  io.rewind
  raw = io.gets_to_end
  # 헤더와 본문을 \r\n\r\n 기준으로 분리
  parts = raw.split("\r\n\r\n", 2)
  response_body = parts.size == 2 ? parts[1] : ""

  {status: response.status_code, body: response_body}
end

describe "Task JSON API" do
  it "GET /health 요청에 200 ok를 반환한다" do
    store = TaskStore.new
    res = dispatch(store, "GET", "/health")

    res[:status].should eq(200)
    JSON.parse(res[:body])["status"].as_s.should eq("ok")
  end

  it "CRUD 전체 흐름을 정상 처리한다" do
    store = TaskStore.new

    # 1. 생성 (POST)
    created = dispatch(store, "POST", "/api/tasks", %({"title":"Crystal 책 완독하기"}))
    created[:status].should eq(201)
    created_json = JSON.parse(created[:body])
    task_id = created_json["id"].as_i64
    created_json["title"].as_s.should eq("Crystal 책 완독하기")
    created_json["status"].as_s.should eq("todo")

    # 2. 목록 조회 (GET)
    listed = dispatch(store, "GET", "/api/tasks")
    listed[:status].should eq(200)
    JSON.parse(listed[:body]).as_a.size.should eq(1)

    # 3. 부분 수정 (PATCH)
    updated = dispatch(store, "PATCH", "/api/tasks/#{task_id}", %({"status":"done"}))
    updated[:status].should eq(200)
    JSON.parse(updated[:body])["status"].as_s.should eq("done")

    # 4. 상태 필터 조회 (GET ?status=done)
    filtered = dispatch(store, "GET", "/api/tasks?status=done")
    filtered[:status].should eq(200)
    JSON.parse(filtered[:body]).as_a.size.should eq(1)

    # 5. 삭제 (DELETE)
    deleted = dispatch(store, "DELETE", "/api/tasks/#{task_id}")
    deleted[:status].should eq(204)

    # 6. 삭제 후 재조회 -> 404
    missing = dispatch(store, "GET", "/api/tasks/#{task_id}")
    missing[:status].should eq(404)
  end

  it "잘못된 JSON이나 빈 제목에는 4xx 에러를 반환한다" do
    store = TaskStore.new

    bad_json = dispatch(store, "POST", "/api/tasks", %({not json}))
    bad_json[:status].should eq(400)

    empty_title = dispatch(store, "POST", "/api/tasks", %({"title":"   "}))
    empty_title[:status].should eq(422)
  end
end
```

테스트를 실행해 모든 케이스가 통과하는지 확인합니다.

```bash
crystal spec
```

---

## 18.7 릴리스 빌드와 `curl` 검증

릴리스 빌드를 생성해 실행합니다.

```bash
shards build --production --release --no-debug
PORT=8080 ./bin/task_api
```

다른 터미널에서 `curl`로 실제 요청을 보내 응답을 확인해 보세요.

```bash
# 할 일 생성
curl -s -X POST http://127.0.0.1:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"벤치마크 측정하기"}'

# 목록 조회
curl -s http://127.0.0.1:8080/api/tasks

# 상태 완료로 변경
curl -s -X PATCH http://127.0.0.1:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"done"}'

# 삭제
curl -i -X DELETE http://127.0.0.1:8080/api/tasks/1
```

---

## 요약

- `JSON::Serializable`을 `struct`와 `enum`에 적용하면 런타임 리플렉션 없이 빠르고 타입 안전한 JSON 파싱·직렬화를 얻을 수 있습니다.
- 공유 인메모리 저장소는 `Mutex#synchronize`로 보호하고, 불변에 가까운 `struct`를 반환해 동시성 버그를 줄입니다.
- `RequestTimingHandler` → `ApiErrorHandler` → `TaskRouter` 순서로 `HTTP::Handler` 체인을 구성하면 예외 처리와 응답 시간 측정이 깔끔하게 분리됩니다.
- `Signal::INT.trap`과 `Signal::TERM.trap`으로 우아한 종료를 구현하면 컨테이너 환경에서도 안전하게 재시작할 수 있습니다.
- `IO::Memory`와 `HTTP::Server::Context`를 이용한 `spec` 테스트로 네트워크 포트 없이도 API의 CRUD 및 에러 흐름 전체를 빠르게 검증할 수 있습니다.

## 연습문제

1. `Task` 모델에 선택적 문자열 필드 `description : String?`을 추가하고, `POST /api/tasks` 및 `PATCH /api/tasks/:id`에서 함께 생성·수정할 수 있도록 확장해 보세요.
2. `GET /api/tasks`에 `q` 쿼리 파라미터를 추가해 제목(`title`)에 해당 검색어가 포함된 할 일만 대소문자 구분 없이 필터링하도록 구현해 보세요.
3. `TaskStore`의 데이터를 서버 종료 시 JSON 파일(`tasks.json`)로 저장하고, 시작 시 파일이 있으면 읽어 들이는 간단한 영속성 기능을 추가해 보세요.
4. `RequestTimingHandler`에서 `Log` 모듈(`require "log"`)을 사용해 메서드, 경로, 상태 코드, 응답 시간을 구조화된 형식으로 출력하도록 개선해 보세요.
5. `POST /api/tasks`에 1MB를 초과하는 요청 본문이 들어오면 `413 Payload Too Large`를 반환하는 방어 코드를 `read_body` 메서드에 추가하고, 이를 검증하는 `spec` 테스트를 작성해 보세요.

---

📖 [◀ 이전: 17장. HTTP 서버, spec 테스트와 shards 배포](ch17-HTTP서버spec과배포.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
