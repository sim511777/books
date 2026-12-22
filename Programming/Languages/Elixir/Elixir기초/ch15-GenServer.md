# 15장. GenServer 상태 서버 구현

📖 [◀ 이전: 14장. Task, Agent와 동시성 패턴](ch14-TaskAgent와동시성패턴.md) | [목차](00-목차.md) | [다음: 16장. Supervisor와 내결함성 OTP 앱 ▶](ch16-Supervisor와OTP.md)

---

13장에서는 `spawn`과 `receive` 루프로 상태 유지 서버를 직접 작성했고, 14장에서는 이를 간단히 감싼 `Agent`를 살펴보았습니다. 하지만 실제 서비스에서 캐시 서버, 작업 큐, 속도 제한기(rate limiter), 외부 소켓 연결 관리자를 만들다 보면 단순한 `get`/`update`만으로는 부족합니다.

- 동기 요청·응답뿐 아니라 비동기 알림, 타이머 메시지, 다른 프로세스의 `{:DOWN, ...}` 알림까지 모두 처리해야 합니다.
- 프로세스 시작 시 초기화 실패를 깔끔하게 전파하고, 종료 시 리소스를 정리해야 합니다.
- OTP의 `Supervisor` 아래에 안정적으로 붙여 장애 시 자동 재시작되게 해야 합니다.

이 모든 요구를 표준화된 계약(behaviour)으로 해결하는 것이 바로 OTP의 핵심 구성 요소인 **`GenServer` (Generic Server)**입니다. 이 장에서는 `GenServer`의 클라이언트·서버 분리 구조부터 `call`/`cast`/`info`/`continue` 콜백, 그리고 TTL 만료 기능을 갖춘 실전 캐시 서버 구현까지 단계별로 익힙니다.

## 15.1 `GenServer`의 구조: 클라이언트 API와 서버 콜백

`GenServer`는 하나의 모듈 안에 **두 개의 논리적 영역**을 담고 있습니다.

- **클라이언트 API**: 호출하는 쪽(클라이언트 프로세스)에서 실행되는 일반 공개 함수들입니다. 내부적으로 `GenServer.call/3` 또는 `GenServer.cast/2`를 호출해 서버 프로세스에 메시지를 보냅니다.
- **서버 콜백**: `GenServer`가 띄운 **별도의 서버 프로세스** 안에서 실행되는 콜백 함수들(`init/1`, `handle_call/3`, `handle_cast/2`, `handle_info/2` 등)입니다.

아래 다이어그램은 클라이언트 프로세스와 `GenServer` 프로세스 사이에서 동기 요청(`call`)과 비동기 알림(`cast`)이 어떻게 오가는지 한눈에 보여 줍니다.

![GenServer call과 cast 흐름](images/ch15-genserver-flow.svg)

`call`과 `cast`의 핵심 차이는 명확합니다.

- **`GenServer.call(pid, req, timeout \\ 5_000)`**: 클라이언트가 서버에 요청을 보내고 **응답이 돌아올 때까지 대기(동기)**합니다. 서버의 `handle_call/3`이 `{:reply, value, new_state}`를 반환하면 `value`가 클라이언트에 전달됩니다.
- **`GenServer.cast(pid, msg)`**: 클라이언트가 메시지를 보내고 **기다리지 않고 즉시 `:ok`를 반환(비동기, fire-and-forget)**합니다. 서버의 `handle_cast/2`는 `{:noreply, new_state}`를 반환합니다.

### 주요 `GenServer` 콜백 한눈에 보기

| 콜백 | 호출 계기 | 대표 반환값 |
| :--- | :--- | :--- |
| `init(init_arg)` | 서버 시작 시 1회 실행 | `{:ok, state}` / `{:ok, state, {:continue, term}}` / `{:stop, reason}` |
| `handle_call(req, from, state)` | `GenServer.call/3` 수신 시 | `{:reply, reply, new_state}` / `{:noreply, new_state}` / `{:stop, reason, reply, state}` |
| `handle_cast(msg, state)` | `GenServer.cast/2` 수신 시 | `{:noreply, new_state}` / `{:stop, reason, state}` |
| `handle_info(msg, state)` | 일반 `send/2`, 타이머, `:DOWN` 등 수신 시 | `{:noreply, new_state}` / `{:stop, reason, state}` |
| `handle_continue(term, state)` | `init`이나 다른 콜백 직후 즉시 실행 | `{:noreply, new_state}` / `{:stop, reason, state}` |
| `terminate(reason, state)` | 정상 종료 또는 `:trap_exit` 상태 종료 시 | 반환값 무시(정리 작업용) |

> **참고**: 모듈 상단에 `use GenServer`를 선언하면 `@behaviour GenServer`가 적용되고, 모든 콜백의 기본 구현과 16장의 `Supervisor`가 필요로 하는 `child_spec/1` 함수가 자동으로 주입됩니다.

## 15.2 첫 번째 `GenServer`: Stack 서버 구현

가장 직관적인 예제로 후입선출(LIFO) 스택을 관리하는 `StackServer`를 만들어 봅시다.

```elixir
defmodule StackServer do
  use GenServer

  # === 클라이언트 API ===

  def start_link(initial_stack \\ []) when is_list(initial_stack) do
    GenServer.start_link(__MODULE__, initial_stack)
  end

  def push(pid, item) do
    GenServer.cast(pid, {:push, item})
  end

  def pop(pid) do
    GenServer.call(pid, :pop)
  end

  def peek(pid) do
    GenServer.call(pid, :peek)
  end

  def size(pid) do
    GenServer.call(pid, :size)
  end

  # === 서버 콜백 ===

  @impl true
  def init(initial_stack) do
    {:ok, initial_stack}
  end

  @impl true
  def handle_cast({:push, item}, stack) do
    {:noreply, [item | stack]}
  end

  @impl true
  def handle_call(:pop, _from, []) do
    {:reply, {:error, :empty}, []}
  end

  def handle_call(:pop, _from, [head | tail]) do
    {:reply, {:ok, head}, tail}
  end

  @impl true
  def handle_call(:peek, _from, []) do
    {:reply, {:error, :empty}, []}
  end

  def handle_call(:peek, _from, [head | _tail] = stack) do
    {:reply, {:ok, head}, stack}
  end

  @impl true
  def handle_call(:size, _from, stack) do
    {:reply, length(stack), stack}
  end
end
```

`iex`에서 실행해 봅시다.

```elixir
{:ok, stack} = StackServer.start_link([:a, :b])
StackServer.push(stack, :c)

IO.inspect(StackServer.size(stack), label: "크기")
IO.inspect(StackServer.peek(stack), label: "맨 위")
IO.inspect(StackServer.pop(stack), label: "꺼낸 값 1")
IO.inspect(StackServer.pop(stack), label: "꺼낸 값 2")
IO.inspect(StackServer.pop(stack), label: "꺼낸 값 3")
IO.inspect(StackServer.pop(stack), label: "빈 스택")
```

```text
크기: 3
맨 위: {:ok, :c}
꺼낸 값 1: {:ok, :c}
꺼낸 값 2: {:ok, :a}
꺼낸 값 3: {:ok, :b}
빈 스택: {:error, :empty}
```

`@impl true` 애노테이션을 콜백 함수 위에 붙여 두면, 함수 이름이나 인자 수(arity)에 오타가 났을 때 컴파일러가 즉시 경고를 띄워 줍니다. 다중 절 함수(`handle_call(:pop, ...)`)에서는 첫 번째 절 위에만 `@impl true`를 적으면 됩니다.

또한 `pop`을 빈 스택에 호출했을 때 예외로 죽이는 대신 `{:error, :empty}`를 반환해 정상적인 비즈니스 경우로 처리했습니다. 반면 전혀 예상할 수 없는 잘못된 메시지나 버그가 들어오면 패턴 매칭 실패로 서버가 크래시하고, 16장의 `Supervisor`가 깨끗한 상태로 재시작해 줍니다.

## 15.3 이름 등록(`name`)과 동적 프로세스 관리

실제 애플리케이션에서는 `GenServer`의 PID를 모든 함수 인자로 넘겨 다니기 번거로울 때가 많습니다. `GenServer.start_link/3`의 세 번째 인자로 `name:` 옵션을 주면 프로세스 등록을 손쉽게 처리할 수 있습니다.

```elixir
defmodule AppConfig do
  use GenServer

  def start_link(opts \\ []) do
    initial = Keyword.get(opts, :initial, %{})
    name = Keyword.get(opts, :name, __MODULE__)
    GenServer.start_link(__MODULE__, initial, name: name)
  end

  def get(key, server \\ __MODULE__) do
    GenServer.call(server, {:get, key})
  end

  def put(key, value, server \\ __MODULE__) do
    GenServer.cast(server, {:put, key, value})
  end

  @impl true
  def init(state), do: {:ok, state}

  @impl true
  def handle_call({:get, key}, _from, state) do
    {:reply, Map.get(state, key), state}
  end

  @impl true
  def handle_cast({:put, key, value}, state) do
    {:noreply, Map.put(state, key, value)}
  end
end
```

```elixir
{:ok, _pid} = AppConfig.start_link(initial: %{env: :dev})
AppConfig.put(:max_retries, 3)
IO.inspect(AppConfig.get(:env), label: "환경")
IO.inspect(AppConfig.get(:max_retries), label: "최대 재시도")
```

```text
환경: :dev
최대 재시도: 3
```

위 코드처럼 `server \\ __MODULE__`을 기본 인자로 두면, 운영 환경에서는 `AppConfig.get(:env)`처럼 간결하게 쓰고, 테스트에서는 서로 격리된 여러 인스턴스를 띄워 `AppConfig.get(:env, test_pid)`로 병렬 테스트할 수 있습니다.

> **참고**: 사용자별 세션이나 채팅방처럼 동적으로 수천~수만 개를 띄우는 `GenServer`에는 애텀(`__MODULE__`) 대신 **`{:via, Registry, {MyApp.Registry, room_id}}`** 형태의 `:via` 튜플을 사용하세요. `Registry`는 애텀 테이블을 오염시키지 않고도 빠른 프로세스 이름 조회를 지원합니다.

## 15.4 `handle_info/2`, 타이머, 그리고 `handle_continue/2`

`GenServer.call`이나 `cast`를 통하지 않고 **일반 메시지**(`send/2`, `Process.send_after/3`, 링크/모니터 종료 알림 `{:DOWN, ...}`, `{:EXIT, ...}` 등)가 서버 프로세스에 도착하면 `handle_info/2` 콜백이 호출됩니다.

### `Process.send_after/3`로 주기적 작업 만들기

`GenServer` 안에서 주기적으로 상태를 점검하거나 통계를 출력하고 싶다면 `Process.send_after(self(), :tick, interval_ms)`를 사용합니다.

```elixir
defmodule Heartbeat do
  use GenServer

  def start_link(interval_ms \\ 1_000) do
    GenServer.start_link(__MODULE__, interval_ms)
  end

  @impl true
  def init(interval_ms) do
    schedule_tick(interval_ms)
    {:ok, %{interval_ms: interval_ms, count: 0}}
  end

  @impl true
  def handle_info(:tick, %{interval_ms: interval_ms, count: count} = state) do
    next_count = count + 1
    IO.puts("Heartbeat ##{next_count}")
    schedule_tick(interval_ms)
    {:noreply, %{state | count: next_count}}
  end

  @impl true
  def handle_info(unexpected, state) do
    IO.puts("무시된 메시지: #{inspect(unexpected)}")
    {:noreply, state}
  end

  defp schedule_tick(interval_ms) do
    Process.send_after(self(), :tick, interval_ms)
  end
end
```

`init/1`에서 첫 타이머를 예약하고, `:tick`을 처리할 때마다 다음 타이머를 예약합니다. `Process.send_after/3`는 기존 타이머가 밀리더라도 메시지가 무한히 쌓이지 않으므로, `:timer.send_interval/2`보다 안전하고 실무에서 훨씬 선호됩니다.

### `handle_continue/2`로 빠른 시작 보장하기

`GenServer.start_link/3`는 **서버의 `init/1` 콜백이 끝날 때까지 호출자(예: `Supervisor`)를 블로킹**합니다. 따라서 `init/1` 안에서 데이터베이스 조회, 외부 HTTP 호출, 큰 파일 로딩 같은 느린 작업을 하면 애플리케이션 전체 부팅이 지연됩니다.

이 문제를 해결하는 최신 OTP 관용구가 **`{:ok, state, {:continue, arg}}`**와 **`handle_continue/2`**입니다.

```elixir
@impl true
def init(opts) do
  # init은 최대한 빨리 끝냄
  {:ok, %{data: nil, opts: opts}, {:continue, :load_initial_data}}
end

@impl true
def handle_continue(:load_initial_data, state) do
  # 호출자가 더 이상 블로킹되지 않은 상태에서,
  # 다른 외부 call/cast 메시지가 처리되기 전에 가장 먼저 실행됨
  data = load_from_disk(state.opts[:path])
  {:noreply, %{state | data: data}}
end
```

`handle_continue/2`의 멋진 점은, `init/1` 직후 **메일박스에 들어온 어떤 외부 요청보다도 먼저** 실행된다는 보장이 있다는 것입니다. 덕분에 "아직 데이터가 로딩 안 된 상태에서 첫 번째 `call`이 들어오는" 경쟁 상태를 완벽히 피하면서도 `Supervisor` 부팅을 빠르게 유지할 수 있습니다.

## 15.5 실전 예제: TTL을 지원하는 인메모리 캐시 서버

지금까지 배운 `use GenServer`, `handle_call/3`, `handle_cast/2`, `handle_info/2`, `Process.send_after/3`, `handle_continue/2`를 모두 결합해 실전 수준의 **TTL(Time-To-Live) 만료 지원 캐시 서버**를 만들어 봅시다.

```elixir
defmodule TTLCache do
  use GenServer

  @default_sweep_interval 1_000

  # === 클라이언트 API ===

  def start_link(opts \\ []) do
    name = Keyword.get(opts, :name)
    sweep_interval = Keyword.get(opts, :sweep_interval, @default_sweep_interval)
    gen_opts = if name, do: [name: name], else: []
    GenServer.start_link(__MODULE__, %{sweep_interval: sweep_interval}, gen_opts)
  end

  def put(server, key, value, ttl_ms) when is_integer(ttl_ms) and ttl_ms > 0 do
    expires_at = System.monotonic_time(:millisecond) + ttl_ms
    GenServer.cast(server, {:put, key, value, expires_at})
  end

  def get(server, key) do
    GenServer.call(server, {:get, key})
  end

  def delete(server, key) do
    GenServer.cast(server, {:delete, key})
  end

  def stats(server) do
    GenServer.call(server, :stats)
  end

  # === 서버 콜백 ===

  @impl true
  def init(%{sweep_interval: sweep_interval}) do
    state = %{
      entries: %{},
      hits: 0,
      misses: 0,
      sweep_interval: sweep_interval
    }

    {:ok, state, {:continue, :schedule_sweep}}
  end

  @impl true
  def handle_continue(:schedule_sweep, state) do
    schedule_sweep(state.sweep_interval)
    {:noreply, state}
  end

  @impl true
  def handle_cast({:put, key, value, expires_at}, state) do
    entries = Map.put(state.entries, key, {value, expires_at})
    {:noreply, %{state | entries: entries}}
  end

  @impl true
  def handle_cast({:delete, key}, state) do
    {:noreply, %{state | entries: Map.delete(state.entries, key)}}
  end

  @impl true
  def handle_call({:get, key}, _from, state) do
    now = System.monotonic_time(:millisecond)

    case Map.get(state.entries, key) do
      {value, expires_at} when expires_at > now ->
        {:reply, {:ok, value}, %{state | hits: state.hits + 1}}

      {_value, _expired_at} ->
        entries = Map.delete(state.entries, key)
        {:reply, :miss, %{state | entries: entries, misses: state.misses + 1}}

      nil ->
        {:reply, :miss, %{state | misses: state.misses + 1}}
    end
  end

  @impl true
  def handle_call(:stats, _from, state) do
    summary = %{
      size: map_size(state.entries),
      hits: state.hits,
      misses: state.misses
    }

    {:reply, summary, state}
  end

  @impl true
  def handle_info(:sweep, state) do
    now = System.monotonic_time(:millisecond)

    active_entries =
      Map.filter(state.entries, fn {_key, {_value, expires_at}} ->
        expires_at > now
      end)

    schedule_sweep(state.sweep_interval)
    {:noreply, %{state | entries: active_entries}}
  end

  @impl true
  def handle_info(_unexpected, state), do: {:noreply, state}

  defp schedule_sweep(interval_ms) do
    Process.send_after(self(), :sweep, interval_ms)
  end
end
```

실행해 봅시다.

```elixir
{:ok, cache} = TTLCache.start_link(sweep_interval: 200)

TTLCache.put(cache, "session:1", %{user: "지민"}, 150)
TTLCache.put(cache, "session:2", %{user: "민수"}, 5_000)

IO.inspect(TTLCache.get(cache, "session:1"), label: "즉시 조회")
Process.sleep(250)
IO.inspect(TTLCache.get(cache, "session:1"), label: "만료 후 조회")
IO.inspect(TTLCache.get(cache, "session:2"), label: "유효한 세션")
IO.inspect(TTLCache.stats(cache), label: "캐시 통계")
```

```text
즉시 조회: {:ok, %{user: "지민"}}
만료 후 조회: :miss
유효한 세션: {:ok, %{user: "민수"}}
캐시 통계: %{size: 1, hits: 2, misses: 1}
```

이 예제에서는 만료 시각을 계산할 때 벽시계(`DateTime.utc_now/0`) 대신 **`System.monotonic_time(:millisecond)`**를 사용했습니다. 시스템 시계가 NTP 동기화 등으로 뒤로 가더라도 TTL 계산이 틀어지지 않기 때문입니다.

## 15.6 `GenServer` 설계 시 주의할 함정들

`GenServer`는 강력하지만 잘못 쓰면 시스템 전체의 병목이나 버그의 원인이 됩니다. 실무에서 꼭 기억해야 할 네 가지 주의사항입니다.

1. **단일 프로세스 병목 피하기**: `GenServer`는 한 번에 하나의 메시지만 처리합니다. 모든 HTTP 요청이 하나의 `GenServer`를 거쳐 무거운 CPU 연산이나 외부 API 호출을 수행하도록 설계하지 마세요. 무거운 계산은 클라이언트 측에서 수행하고, `GenServer`에는 빠른 상태 갱신만 맡깁니다.
2. **자기 자신에게 `GenServer.call` 금지**: `handle_call/3` 안에서 `GenServer.call(self(), ...)`를 호출하면 서버가 자기 자신의 응답을 영원히 기다리는 **교착 상태(deadlock)**에 빠져 타임아웃으로 크래시합니다. 내부 로직은 일반 헬퍼 함수(`defp`)로 분리해 직접 호출하세요.
3. **`GenServer.cast` 남용 주의**: `cast`는 호출자가 서버의 처리 속도를 기다리지 않으므로, 생산자가 소비자보다 빠르면 메일박스가 끝없이 커져 메모리 부족(OOM)으로 노드가 죽을 수 있습니다. **배압(backpressure)**이 필요한 작업이라면 응답이 단순 `:ok`이더라도 `call`을 사용하는 것이 더 안전합니다.
4. **대규모 읽기 전용 캐시에는 ETS 고려**: 초당 수만 건 이상의 동시 읽기가 필요하다면 단일 `GenServer` 대신 Erlang의 인메모리 테이블인 `:ets`를 사용하는 것이 훨씬 빠릅니다.

## 요약

- **`GenServer`**는 OTP에서 상태 있는 장기 실행 서버를 구현하는 표준 추상화로, **클라이언트 API**(`call`, `cast`)와 **서버 콜백**(`init`, `handle_call`, `handle_cast`, `handle_info`, `handle_continue`, `terminate`)으로 깔끔하게 분리됩니다.
- **`GenServer.call/3`**는 동기 요청/응답(기본 타임아웃 5,000ms), **`GenServer.cast/2`**는 비동기 단방향 알림입니다.
- **`handle_info/2`**는 `Process.send_after/3` 타이머, `send/2` 메시지, 모니터/링크 종료 알림을 처리합니다.
- 무거운 초기화는 `init/1` 대신 `{:ok, state, {:continue, arg}}`와 **`handle_continue/2`**로 미루어 호출자 블로킹을 막습니다.
- **교착 상태**(자기 자신에 대한 `call`), **단일 프로세스 병목**, **`cast` 남용으로 인한 메일박스 폭증**을 주의해 설계하세요.

## 연습문제

1. `StackServer`에 스택의 모든 원소를 리스트로 반환하는 `to_list/1` 함수와, 스택을 비우고 비우기 전의 원소 개수를 돌려주는 `clear/1` 함수를 추가하세요.
2. `GenServer`로 **은행 계좌 서버(`BankAccount`)**를 구현하세요. 잔액 조회(`balance/1`), 입금(`deposit/2`), 출금(`withdraw/2`) 기능을 제공하며, 잔액이 부족할 때는 `{:error, :insufficient_funds}`를 반환해야 합니다.
3. `BankAccount`에 입출금 내역(예: `{:deposit, 1000}`, `{:withdraw, 500}`)을 최근 10건까지만 상태로 기록하고 조회하는 `history/1` 함수를 추가해 보세요.
4. `GenServer`의 `handle_call/3` 안에서 의도적으로 `GenServer.call(self(), :other)`를 호출했을 때 어떤 에러 메시지가 발생하며 몇 초 뒤에 타임아웃되는지 직접 확인해 보세요.
5. `TTLCache`에 "키가 존재하면 현재 값과 남은 만료 시간(ms)을 함께 돌려주는" `get_with_ttl/2` 함수를 추가하고, 이미 만료된 키가 삭제된 횟수를 `stats/1`의 `:evictions` 필드에 집계하도록 확장해 보세요.

---

📖 [◀ 이전: 14장. Task, Agent와 동시성 패턴](ch14-TaskAgent와동시성패턴.md) | [목차](00-목차.md) | [다음: 16장. Supervisor와 내결함성 OTP 앱 ▶](ch16-Supervisor와OTP.md)
