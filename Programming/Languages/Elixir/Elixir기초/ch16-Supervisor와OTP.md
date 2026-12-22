# 16장. Supervisor와 내결함성 OTP 앱

📖 [◀ 이전: 15장. GenServer 상태 서버 구현](ch15-GenServer.md) | [목차](00-목차.md) | [다음: 17장. Mix 프로젝트, 의존성과 ExUnit 테스트 ▶](ch17-Mix와ExUnit테스트.md)

---

앞선 장에서 `GenServer`로 상태를 관리하는 견고한 서버 프로세스를 구현해 보았습니다. 하지만 실제 운영 환경에서는 예상치 못한 네트워크 단절, 잘못된 외부 데이터, 메모리 부족 등으로 인해 프로세스가 비정상 종료될 수 있습니다. 12장에서 살펴본 **Let It Crash(그냥 죽게 두라)** 철학은 방어적인 `try/rescue`로 모든 예외를 삼키는 대신, 문제가 생긴 프로세스를 깔끔하게 종료하고 깨끗한 초기 상태로 다시 시작하는 전략입니다.

이 전략을 실제로 구현하는 핵심 OTP 구성 요소가 바로 **Supervisor(슈퍼바이저)** 입니다. 이 장에서는 슈퍼바이저의 동작 원리, 재시작 전략(`:one_for_one`, `:one_for_all`, `:rest_for_one`), 자식 스펙(`child_spec`), 동적 슈퍼바이저(`DynamicSupervisor`), `Task.Supervisor`, `Registry`를 활용한 이름 등록, 그리고 OTP `Application`의 부팅 및 종료 흐름까지 깊이 있게 다룹니다.

## 16.1 Supervisor와 슈퍼비전 트리란?

**Supervisor**는 다른 프로세스(자식 프로세스)를 시작하고 감시하며, 자식이 비정상 종료되었을 때 정해진 정책에 따라 자동으로 재시작하는 특수한 프로세스입니다. 슈퍼바이저는 또 다른 슈퍼바이저를 자식으로 둘 수 있으므로, 시스템 전체는 계층적인 **슈퍼비전 트리(Supervision Tree)** 구조를 이룹니다.

![OTP 슈퍼비전 트리](images/ch16-supervision-tree.svg)

위 다이어그램처럼 루트 슈퍼바이저(`Root Supervisor`)가 캐시(`Worker A`), 작업 큐(`Worker B`), 작업 실행기(`Worker C`)를 감시하고 있습니다. 만약 `Worker B`가 예외로 인해 죽더라도, `:one_for_one` 전략 아래에서는 `Worker A`와 `Worker C`가 전혀 영향을 받지 않고 계속 정상 동작하며 `Worker B`만 깨끗한 상태로 재시작됩니다.

슈퍼바이저를 직접 만들지 않고 OTP가 제공하는 `Supervisor` 모듈을 사용하는 이유는 다음과 같습니다.

- 프로세스 링크(`link`)와 종료 신호 트랩(`Process.flag(:trap_exit, true)`) 처리를 검증된 방식으로 자동화합니다.
- 무한 재시작 루프를 방지하는 재시작 빈도 제한(`max_restarts`, `max_seconds`)을 내장합니다.
- 애플리케이션을 종료할 때 자식 프로세스를 시작 역순으로 안전하게 정리(Graceful Shutdown)합니다.

## 16.2 기본 Supervisor 작성하기

먼저 간단한 `GenServer` 워커를 정의한 뒤, 이를 감시하는 `Supervisor` 모듈을 만들어 보겠습니다.

```elixir
defmodule MyApp.Counter do
  use GenServer

  def start_link(initial \\ 0) do
    GenServer.start_link(__MODULE__, initial, name: __MODULE__)
  end

  def inc, do: GenServer.cast(__MODULE__, :inc)
  def get, do: GenServer.call(__MODULE__, :get)
  def crash, do: GenServer.cast(__MODULE__, :crash)

  @impl true
  def init(initial) do
    IO.puts("Counter 시작됨 (초기값: #{initial})")
    {:ok, initial}
  end

  @impl true
  def handle_cast(:inc, count), do: {:noreply, count + 1}

  @impl true
  def handle_cast(:crash, _count) do
    raise "의도적인 오류 발생!"
  end

  @impl true
  def handle_call(:get, _from, count), do: {:reply, count, count}
end
```

이제 `use Supervisor`를 사용해 슈퍼바이저 모듈을 작성합니다.

```elixir
defmodule MyApp.Supervisor do
  use Supervisor

  def start_link(init_arg) do
    Supervisor.start_link(__MODULE__, init_arg, name: __MODULE__)
  end

  @impl true
  def init(_init_arg) do
    children = [
      {MyApp.Counter, 10}
    ]

    Supervisor.init(children, strategy: :one_for_one)
  end
end
```

`iex`에서 실행해 보겠습니다.

```elixir
{:ok, sup_pid} = MyApp.Supervisor.start_link([])
# Counter 시작됨 (초기값: 10)

MyApp.Counter.get()
# 10

MyApp.Counter.inc()
MyApp.Counter.get()
# 11

MyApp.Counter.crash()
# [error] GenServer MyApp.Counter terminating ...
# Counter 시작됨 (초기값: 10)

MyApp.Counter.get()
# 10
```

`MyApp.Counter`가 예외로 종료되자마자 슈퍼바이저가 이를 감지하고 초기값 `10`으로 즉시 재시작했습니다. 호출자는 여전히 이름(`MyApp.Counter`)으로 프로세스를 호출할 수 있습니다.

> **참고**: 단순한 슈퍼바이저는 별도 모듈을 정의하지 않고도 `Supervisor.start_link(children, strategy: :one_for_one, name: MyApp.Supervisor)` 형태로 바로 시작할 수 있습니다.

## 16.3 자식 스펙(Child Spec) 이해하기

슈퍼바이저의 `children` 리스트에 넣는 각 항목은 내부적으로 **자식 스펙(child specification)** 맵으로 변환됩니다. `use GenServer`, `use Agent`, `use Task`, `use Supervisor`를 선언하면 컴파일러가 `child_spec/1` 함수를 자동으로 생성해 줍니다.

자식 스펙 맵의 주요 필드는 다음과 같습니다.

| 필드 | 기본값 | 설명 |
| --- | --- | --- |
| `:id` | 모듈 이름 | 슈퍼바이저 내부에서 자식을 식별하는 고유 키(반드시 유일해야 함) |
| `:start` | `{Module, :start_link, [arg]}` | 프로세스를 시작할 MFA(Module, Function, Args) 튜플 |
| `:restart` | `:permanent` | 재시작 정책 (`:permanent`, `:temporary`, `:transient`) |
| `:shutdown` | `5000` (워커) / `:infinity` (슈퍼바이저) | 종료 시 대기 시간(밀리초), `:brutal_kill`도 가능 |
| `:type` | `:worker` | `:worker` 또는 `:supervisor` |

### 재시작 정책(`:restart`) 비교

- **`:permanent`** (기본값): 정상 종료든 비정상 종료든 항상 재시작합니다. 핵심 상태 서버에 적합합니다.
- **`:transient`**: 비정상 종료(`:normal`, `:shutdown`, `{:shutdown, _}` 이외의 이유)일 때만 재시작합니다. 일회성 배치 작업 중 오류 시에만 재시도할 때 유용합니다.
- **`:temporary`**: 어떤 이유로 종료되더라도 절대 재시작하지 않습니다. 단발성 요청 처리 프로세스에 사용합니다.

### 자식 스펙 커스터마이징

같은 모듈을 여러 개 띄워야 하거나 재시작 정책을 바꾸고 싶을 때는 `Supervisor.child_spec/2`를 사용하거나 모듈에서 `child_spec/1`을 직접 재정의합니다.

```elixir
children = [
  Supervisor.child_spec({MyApp.Counter, 0}, id: :counter_a),
  Supervisor.child_spec({MyApp.Counter, 100}, id: :counter_b, restart: :transient)
]
```

> **주의**: 같은 모듈을 `children`에 두 번 넣을 때 `:id`를 다르게 지정하지 않으면 `{:error, {:already_started, ...}}` 또는 `:duplicate_child_name` 오류로 슈퍼바이저 시작에 실패합니다. 또한 `name: __MODULE__`로 고정 등록된 `GenServer`는 여러 개 동시에 실행할 수 없으므로 `name` 옵션을 인자로 받도록 설계해야 합니다.

모듈 수준에서 기본 정책을 바꾸고 싶다면 `use GenServer`에 옵션을 전달할 수 있습니다.

```elixir
defmodule MyApp.ShortLivedWorker do
  use GenServer, restart: :transient, shutdown: 10_000

  def start_link(arg), do: GenServer.start_link(__MODULE__, arg)

  @impl true
  def init(arg), do: {:ok, arg}
end
```

## 16.4 재시작 전략과 내결함성 설계

슈퍼바이저의 재시작 전략은 자식 프로세스 간의 **의존 관계**에 따라 선택합니다.

| 전략 | 동작 방식 | 적합한 상황 |
| --- | --- | --- |
| `:one_for_one` | 종료된 자식 **하나만** 재시작합니다. | 자식들이 서로 독립적인 경우 (가장 흔함) |
| `:one_for_all` | 자식 하나가 종료되면 **모든 자식을 종료 후 재시작**합니다. | 모든 자식이 서로 강하게 결합되어 함께 초기화되어야 하는 경우 |
| `:rest_for_one` | 종료된 자식과, `children` 리스트에서 **그 뒤에 정의된 자식들**을 종료 후 재시작합니다. | 앞쪽 자식이 뒤쪽 자식의 의존성인 경우 (예: DB 연결 풀 → 캐시 → 워커) |

예를 들어, `children`이 `[Repo, Cache, Worker]` 순서일 때 `:rest_for_one`을 적용하면:

- `Worker`가 죽으면 `Worker`만 재시작됩니다.
- `Cache`가 죽으면 `Cache`와 `Worker`가 역순(`Worker` → `Cache`)으로 종료된 뒤 정순(`Cache` → `Worker`)으로 다시 시작됩니다.
- `Repo`가 죽으면 셋 모두 재시작됩니다.

### 재시작 빈도 제한(`max_restarts`, `max_seconds`)

자식 프로세스가 초기화 단계에서 버그로 인해 계속 죽는다면 무한 재시작 루프에 빠져 CPU를 모두 소모할 수 있습니다. 이를 막기 위해 슈퍼바이저는 일정 시간(`max_seconds`, 기본 5초) 동안 허용되는 최대 재시작 횟수(`max_restarts`, 기본 3회)를 관리합니다.

```elixir
Supervisor.init(children,
  strategy: :one_for_one,
  max_restarts: 5,
  max_seconds: 10
)
```

10초 내에 5회를 초과하여 자식이 죽으면, 슈퍼바이저는 복구 불가능한 문제로 판단하고 **자신도 함께 종료**하여 상위 슈퍼바이저에게 복구 책임을 전파(에스컬레이션)합니다.

## 16.5 동적 프로세스 관리: DynamicSupervisor와 Registry

일반 `Supervisor`는 시작 시점에 정해진 고정 자식 목록을 관리합니다. 하지만 사용자 세션, 채팅방, 동적 작업 큐 워커처럼 런타임에 개수가 늘고 줄어드는 프로세스는 **`DynamicSupervisor`**로 관리해야 합니다.

### DynamicSupervisor 사용 예제

```elixir
defmodule MyApp.SessionWorker do
  use GenServer, restart: :transient

  def start_link({user_id, name}) do
    GenServer.start_link(__MODULE__, %{user_id: user_id, data: %{}}, name: name)
  end

  def put(server, key, value), do: GenServer.cast(server, {:put, key, value})
  def get(server, key), do: GenServer.call(server, {:get, key})

  @impl true
  def init(state), do: {:ok, state}

  @impl true
  def handle_cast({:put, key, value}, state) do
    {:noreply, put_in(state, [:data, key], value)}
  end

  @impl true
  def handle_call({:get, key}, _from, state) do
    {:reply, Map.get(state.data, key), state}
  end
end
```

동적 프로세스는 개수가 무제한일 수 있으므로 **아톰(Atom) 이름을 동적으로 생성하면 안 됩니다.** 아톰 테이블은 가비지 컬렉션(GC)이 되지 않아 메모리 누수로 VM 전체가 죽을 수 있기 때문입니다. 대신 **`Registry`** 모듈과 `:via` 튜플을 사용합니다.

```elixir
defmodule MyApp.SessionManager do
  @registry MyApp.SessionRegistry
  @sup MyApp.SessionSupervisor

  def start_session(user_id) do
    name = via_tuple(user_id)
    spec = {MyApp.SessionWorker, {user_id, name}}
    DynamicSupervisor.start_child(@sup, spec)
  end

  def stop_session(user_id) do
    case Registry.lookup(@registry, user_id) do
      [{pid, _}] -> DynamicSupervisor.terminate_child(@sup, pid)
      [] -> {:error, :not_found}
    end
  end

  def via_tuple(user_id) do
    {:via, Registry, {@registry, user_id}}
  end
end
```

이제 루트 슈퍼바이저에서 `Registry`와 `DynamicSupervisor`를 함께 띄웁니다. `Registry`가 먼저 시작되어야 하므로 `children` 앞쪽에 배치합니다.

```elixir
children = [
  {Registry, keys: :unique, name: MyApp.SessionRegistry},
  {DynamicSupervisor, strategy: :one_for_one, name: MyApp.SessionSupervisor}
]

{:ok, _} = Supervisor.start_link(children, strategy: :one_for_one)

{:ok, _pid} = MyApp.SessionManager.start_session("user-101")
server = MyApp.SessionManager.via_tuple("user-101")

MyApp.SessionWorker.put(server, :theme, "dark")
MyApp.SessionWorker.get(server, :theme)
# "dark"
```

`Registry`는 등록된 프로세스가 종료되면 자동으로 항목을 정리하므로, 동적 프로세스가 수만 개 생성되었다가 사라져도 안전합니다.

## 16.6 Task.Supervisor로 안전한 비동기 작업 실행

외부 API 호출이나 이메일 발송처럼 단발성 비동기 작업을 실행할 때 `Task.start/1`만 사용하면 감독되지 않는 고아 프로세스가 됩니다. **`Task.Supervisor`**를 슈퍼비전 트리에 포함하면 모든 비동기 작업을 트리 안에서 안전하게 관리하고 종료할 수 있습니다.

```elixir
# 슈퍼바이저 children에 추가
children = [
  {Task.Supervisor, name: MyApp.TaskSupervisor}
]

# 비동기 작업 실행 (Fire-and-forget)
Task.Supervisor.start_child(MyApp.TaskSupervisor, fn ->
  IO.puts("백그라운드 이메일 발송 완료")
end)

# 결과를 기다리지 않고 실패해도 호출자가 죽지 않는 async_nolink
task =
  Task.Supervisor.async_nolink(MyApp.TaskSupervisor, fn ->
    Process.sleep(50)
    {:ok, 42}
  end)

Task.yield(task, 500) || Task.shutdown(task)
# {:ok, {:ok, 42}}
```

`Task.Supervisor.async_nolink/2`는 특히 유용합니다. 작업 내부에서 예외가 발생해도 호출자 프로세스(예: 웹 요청 핸들러)가 함께 종료되지 않으며, `Task.yield/2`로 `{:exit, reason}` 결과를 안전하게 받아 처리할 수 있습니다.

## 16.7 OTP Application 구조

Elixir에서 Mix로 만든 프로젝트는 하나의 **OTP Application**으로 패키징되고 실행됩니다. `mix new my_app --sup` 명령으로 프로젝트를 생성하면 `lib/my_app/application.ex` 파일이 자동으로 만들어집니다.

```elixir
defmodule MyApp.Application do
  @moduledoc false

  use Application

  @impl true
  def start(_type, _args) do
    children = [
      {Registry, keys: :unique, name: MyApp.SessionRegistry},
      {Task.Supervisor, name: MyApp.TaskSupervisor},
      {DynamicSupervisor, strategy: :one_for_one, name: MyApp.SessionSupervisor},
      {MyApp.Counter, 0}
    ]

    opts = [strategy: :one_for_one, name: MyApp.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

`mix.exs`의 `application/0` 함수는 이 콜백 모듈을 BEAM 런타임에 알려줍니다.

```elixir
def application do
  [
    extra_applications: [:logger],
    mod: {MyApp.Application, []}
  ]
end
```

애플리케이션이 시작될 때 `MyApp.Application.start/2`가 호출되어 `{:ok, sup_pid}`를 반환하며, 애플리케이션이 정상 종료될 때는 루트 슈퍼바이저가 `children`의 **역순**(`Counter` → `SessionSupervisor` → `TaskSupervisor` → `SessionRegistry`)으로 각 자식에 종료 신호를 보내고 `:shutdown` 대기 시간 동안 안전하게 정리하도록 기다립니다.

### 슈퍼비전 트리 점검하기

`Supervisor.which_children/1`과 `Supervisor.count_children/1`을 사용하면 실행 중인 트리의 상태를 즉시 점검할 수 있습니다.

```elixir
Supervisor.count_children(MyApp.Supervisor)
# %{active: 4, specs: 4, supervisors: 2, workers: 2}

Supervisor.which_children(MyApp.Supervisor)
# [
#   {MyApp.Counter, #PID<0.185.0>, :worker, [MyApp.Counter]},
#   {MyApp.SessionSupervisor, #PID<0.184.0>, :supervisor, [DynamicSupervisor]},
#   ...
# ]
```

Erlang이 제공하는 GUI 도구인 `:observer.start()`를 `iex`에서 실행하면 슈퍼비전 트리와 각 프로세스의 메모리·메일박스 크기를 시각적으로 확인할 수 있습니다.

## 16.8 자주 하는 실수와 모범 사례

1. **초기화(`init/1`)에서 무거운 작업 수행하기**: `init/1`은 슈퍼바이저가 동기적으로 기다리는 콜백입니다. DB 초기 로딩이나 외부 API 호출 같은 느린 작업은 `handle_continue/2`로 미루어 애플리케이션 부팅이 막히지 않게 하세요.
2. **동적 이름에 `String.to_atom/1` 사용하기**: 외부 입력이나 사용자 ID를 아톰으로 바꾸어 등록하지 마세요. 반드시 `Registry`의 `:via` 튜플을 사용하세요.
3. **종료 순서를 고려하지 않은 자식 배치**: 자식은 리스트 순서대로 시작되고 역순으로 종료됩니다. `Registry`나 `Repo` 같은 기반 서비스는 항상 앞쪽에 배치하세요.
4. **모든 에러를 `try/rescue`로 감싸기**: 예상 가능한 비즈니스 오류(예: 잘못된 입력, 찾을 수 없는 레코드)만 `{:ok, _}` / `{:error, _}`로 반환하고, 버그나 비정상 상태는 그냥 종료되게 두어 슈퍼바이저가 복구하도록 설계하세요.

---

## 요약

- **Supervisor**는 자식 프로세스를 감시하고 오류 시 정책에 따라 자동으로 재시작하여 OTP의 **Let It Crash** 철학을 실현합니다.
- **자식 스펙(child spec)** 은 `:id`, `:start`, `:restart`(`:permanent`, `:transient`, `:temporary`), `:shutdown`, `:type`으로 구성됩니다.
- 재시작 전략은 자식 간 의존성에 따라 **`:one_for_one`**, **`:one_for_all`**, **`:rest_for_one`** 중에서 선택합니다.
- 런타임에 개수가 변하는 프로세스는 **`DynamicSupervisor`**와 **`Registry`**(`:via` 튜플)의 조합으로 안전하게 관리합니다.
- 단발성 비동기 작업은 **`Task.Supervisor`** 아래에서 실행하여 감독되지 않는 프로세스 누수를 막습니다.
- **`Application`** 콜백(`start/2`)이 루트 슈퍼바이저를 시작하며, 종료 시 자식 프로세스를 시작 역순으로 안전하게 정리합니다.

## 연습문제

1. `MyApp.Counter`에 `reset/0` 기능을 추가하고, 슈퍼바이저의 `max_restarts: 2, max_seconds: 5` 설정에서 3번 연속 `crash/0`를 호출했을 때 어떤 일이 일어나는지 `iex`에서 관찰해 보세요.
2. 세 개의 워커 `[DBPool, Cache, Broadcaster]`를 가진 슈퍼바이저에서 각 전략(`:one_for_one`, `:one_for_all`, `:rest_for_one`)별로 `Cache`가 종료되었을 때 재시작되는 프로세스 목록을 정리해 보세요.
3. `DynamicSupervisor`와 `Registry`를 사용해 방 ID별로 메시지를 저장하는 간단한 채팅방 서버(`ChatRoom`)를 구현하고, 방이 3초 동안 비활성 상태이면 정상 종료(`:normal`)되도록 `:transient` 정책과 함께 구성해 보세요.
4. `Task.Supervisor.async_nolink/2`를 활용해 5개의 URL(또는 가상 작업)을 병렬로 처리하되, 그중 하나가 예외를 발생시켜도 나머지 4개의 결과를 정상적으로 수집하는 함수를 작성해 보세요.
5. `MyApp.Application`의 `children` 배치에서 `MyApp.SessionRegistry`를 맨 뒤로 옮기면 종료 시 어떤 문제가 생길 수 있는지 설명해 보세요.

---

📖 [◀ 이전: 15장. GenServer 상태 서버 구현](ch15-GenServer.md) | [목차](00-목차.md) | [다음: 17장. Mix 프로젝트, 의존성과 ExUnit 테스트 ▶](ch17-Mix와ExUnit테스트.md)
