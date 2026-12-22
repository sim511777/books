# 14장. Task, Agent와 동시성 패턴

📖 [◀ 이전: 13장. BEAM 경량 프로세스와 메시지 전달](ch13-경량프로세스와메시지전달.md) | [목차](00-목차.md) | [다음: 15장. GenServer 상태 서버 구현 ▶](ch15-GenServer.md)

---

13장에서 우리는 `spawn`, `send`, `receive`, `make_ref`, `monitor`를 직접 조합해 비동기 작업과 상태 유지 서버를 구현해 보았습니다. 원리를 이해하는 데는 최고의 경험이지만, 실제 프로젝트에서 매번 메일박스와 타임아웃, 종료 시그널을 직접 관리하면 코드가 길어지고 실수하기 쉽습니다.

Elixir 표준 라이브러리는 이러한 반복 패턴을 깔끔하게 감싼 두 가지 핵심 추상화를 제공합니다.

- **`Task`**: 한 번 실행하고 끝나는 **비동기·병렬 연산**을 쉽게 다루기 위한 모듈
- **`Agent`**: 간단한 **상태(state)를 감싸고 읽고 수정**하기 위한 경량 래퍼

이 장에서는 `Task`와 `Agent`의 주요 API와 내부 동작을 익히고, 실무에서 자주 쓰이는 동시성 패턴과 **동시성 제한(backpressure)** 기법까지 함께 다룹니다.

## 14.1 `Task`: 비동기 작업 실행과 결과 수집

`Task`는 별도의 경량 프로세스에서 함수를 실행하고, 필요하면 그 결과를 받아 오는 가장 관용적인 도구입니다.

### `Task.async/1`과 `Task.await/2`

`Task.async/1`은 새 프로세스에서 함수를 실행하고 `%Task{}` 구조체를 반환합니다. 나중에 `Task.await/2`를 호출하면 작업이 끝날 때까지 기다렸다가 반환값을 돌려줍니다.

```elixir
defmodule SlowWork do
  def fetch_user(id) do
    Process.sleep(300)
    %{id: id, name: "사용자-#{id}"}
  end

  def fetch_orders(user_id) do
    Process.sleep(400)
    [%{id: 101, user_id: user_id, total: 25_000}]
  end
end

{time_us, {user, orders}} =
  :timer.tc(fn ->
    user_task = Task.async(fn -> SlowWork.fetch_user(1) end)
    orders_task = Task.async(fn -> SlowWork.fetch_orders(1) end)

    user = Task.await(user_task)
    orders = Task.await(orders_task)
    {user, orders}
  end)

IO.inspect(user, label: "사용자")
IO.inspect(orders, label: "주문 목록")
IO.puts("총 소요 시간: #{round(time_us / 1_000)} ms")
```

```text
사용자: %{id: 1, name: "사용자-1"}
주문 목록: [%{id: 101, total: 25000, user_id: 1}]
총 소요 시간: 402 ms
```

순차 실행했다면 `300 + 400 = 700ms`가 걸렸겠지만, 두 작업을 `Task.async/1`로 동시에 띄운 덕분에 가장 오래 걸린 작업 시간(`~400ms`)만에 둘 다 끝났습니다.

> **참고**: `Task.await/2`의 기본 타임아웃은 **5,000ms(5초)**입니다. 그보다 오래 걸리는 작업이라면 `Task.await(task, 15_000)`처럼 명시적으로 타임아웃을 늘리거나 `:infinity`를 전달해야 합니다. 또한 **하나의 `Task`는 `async`를 호출한 프로세스에서만, 단 한 번만 `await`해야 합니다.**

### `Task.await_many/2`로 여러 작업 한 번에 기다리기

여러 개의 태스크를 리스트로 만들어 실행한 뒤 결과를 모두 모을 때는 `Task.await_many/2`가 간결합니다.

```elixir
tasks =
  for n <- 1..5 do
    Task.async(fn ->
      Process.sleep(100)
      n * n
    end)
  end

results = Task.await_many(tasks, 2_000)
IO.inspect(results, label: "제곱 결과")
```

```text
제곱 결과: [1, 4, 9, 16, 25]
```

`Task.await_many/2`는 단순히 `Enum.map(tasks, &Task.await(&1, timeout))`과 달리 **전체 대기 시간에 대해 단일 타임아웃**을 적용하므로, 태스크 개수가 많아도 예상치 못하게 총 대기 시간이 N배로 늘어나는 문제를 막아 줍니다.

### `Task.yield/2`와 `Task.shutdown/2`

`Task.await/2`는 타임아웃이 발생하면 **호출자 프로세스를 즉시 종료(exit)**시킵니다. 타임아웃을 정상적인 흐름으로 다루고 싶다면 `Task.yield/2`와 `Task.shutdown/2` 조합을 사용합니다.

```elixir
task =
  Task.async(fn ->
    Process.sleep(2_000)
    :done
  end)

result =
  case Task.yield(task, 300) || Task.shutdown(task, :brutal_kill) do
    {:ok, value} -> {:ok, value}
    {:exit, reason} -> {:error, {:crashed, reason}}
    nil -> {:error, :timeout}
  end

IO.inspect(result, label: "실행 결과")
```

```text
실행 결과: {:error, :timeout}
```

`Task.yield(task, 300)`은 300ms 안에 결과가 오면 `{:ok, value}`를, 아직 실행 중이면 `nil`을 반환합니다. `|| Task.shutdown(task, :brutal_kill)`로 넘어간 경우, 마지막 순간에 끝났다면 `{:ok, value}`를, 강제 종료했다면 `nil`을 돌려주므로 좀비 프로세스를 남기지 않고 깔끔하게 정리됩니다.

### 반환값이 필요 없는 작업: `Task.start/1`, `Task.start_link/1`

이메일 발송 로그 기록처럼 결과를 기다릴 필요가 없는 **fire-and-forget** 작업에는 `Task.start/1` 또는 `Task.start_link/1`을 사용합니다.

```elixir
{:ok, pid} =
  Task.start(fn ->
    Process.sleep(100)
    IO.puts("백그라운드 감사 로그 기록 완료")
  end)

IO.inspect(pid, label: "시작된 태스크 PID")
```

`Task.start/1`은 호출자 프로세스와 링크되지 않지만, 실무에서는 예외 추적과 안전한 종료(graceful shutdown)를 위해 뒤에서 배울 `Task.Supervisor.start_child/2`를 더 권장합니다.

## 14.2 `Task.async_stream/3`로 대량 작업 병렬 처리하기

수천 개의 URL을 검사하거나 대량의 파일을 변환할 때 무작정 `Enum.map(items, &Task.async(...))`를 호출하면 어떻게 될까요? 항목이 10,000개라면 동시에 10,000개의 외부 HTTP 연결이 열려 상대 서버가 차단하거나 내 시스템의 파일 디스크립터가 고갈됩니다.

이럴 때 사용하는 표준 해법이 **`Task.async_stream/3`**입니다. 동시에 실행할 프로세스 개수를 `max_concurrency`로 제한하면서 스트림으로 결과를 흘려보냅니다.

```elixir
defmodule HealthChecker do
  def check(url) do
    delay = :rand.uniform(150) + 50
    Process.sleep(delay)

    if String.contains?(url, "down") do
      %{url: url, status: :error, latency_ms: delay}
    else
      %{url: url, status: :ok, latency_ms: delay}
    end
  end
end

urls = [
  "https://api.example.com",
  "https://auth.example.com",
  "https://down.example.com",
  "https://cdn.example.com",
  "https://search.example.com",
  "https://billing.example.com"
]

results =
  urls
  |> Task.async_stream(&HealthChecker.check/1,
    max_concurrency: 3,
    timeout: 1_000,
    on_timeout: :kill_task,
    ordered: false
  )
  |> Enum.map(fn
    {:ok, report} -> report
    {:exit, reason} -> %{url: :unknown, status: {:exit, reason}, latency_ms: nil}
  end)

IO.inspect(results, label: "헬스 체크 결과")
```

`Task.async_stream/3`의 주요 옵션을 정리하면 다음과 같습니다.

| 옵션 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `max_concurrency` | `System.schedulers_online()` | 동시에 실행할 최대 태스크 수 (보통 CPU 코어 수) |
| `timeout` | `5_000` | 개별 태스크당 최대 허용 시간(ms) |
| `on_timeout` | `:exit` | 타임아웃 시 `:exit`(호출자 종료) 또는 `:kill_task`(해당 태스크만 `{:exit, :timeout}` 반환) |
| `ordered` | `true` | 입력 순서를 유지할지 여부 (`false`면 먼저 끝난 결과부터 즉시 방출) |
| `zip_input_on_exit` | `false` | `true`면 실패 시 `{:exit, {input, reason}}`으로 어떤 입력이 실패했는지 포함 |

> **참고**: `Task.async_stream/3`은 **지연(lazy) 스트림**을 반환합니다. 따라서 뒤에 `Enum.to_list/1`, `Enum.map/2`, `Enum.each/2` 같은 열거 함수를 붙여 소비해야 실제로 작업이 실행됩니다. 또한 반환 원소는 항상 `{:ok, value}` 또는 `{:exit, reason}` 튜플입니다.

## 14.3 `Task.Supervisor`로 안전한 비동기 작업 관리하기

`Task.async/1`은 내부적으로 호출자 프로세스와 **링크(link)**됩니다. 따라서 백그라운드 태스크 중 하나가 예외를 일으키면, 그 태스크를 실행한 호출자 프로세스도 함께 죽습니다. 웹 요청 핸들러나 장기 실행 서버가 보조 작업의 실패 때문에 같이 죽어 버리면 곤란할 때가 많습니다.

이때는 `Task.Supervisor`를 띄우고 **`async_nolink/2`**를 사용합니다.

```elixir
{:ok, sup} = Task.Supervisor.start_link()

tasks =
  for input <- [10, 0, 5] do
    Task.Supervisor.async_nolink(sup, fn ->
      # 0으로 나누기 예외 발생 가능
      100 / input
    end)
  end

outcomes =
  Enum.map(tasks, fn task ->
    case Task.yield(task, 1_000) || Task.shutdown(task) do
      {:ok, value} -> {:ok, value}
      {:exit, reason} -> {:error, reason}
      nil -> {:error, :timeout}
    end
  end)

IO.inspect(outcomes, label: "안전한 결과 목록")
```

```text
안전한 결과 목록: [
  ok: 10.0,
  error: {:badarith, ...},
  ok: 20.0
]
```

두 번째 태스크에서 `0`으로 나누는 `ArithmeticError`(`:badarith`)가 발생했지만, 호출자 프로세스는 죽지 않고 나머지 정상 결과를 모두 수집했습니다.

16장에서 슈퍼비전 트리를 배울 때, 애플리케이션의 `children` 목록에 `{Task.Supervisor, name: MyApp.TaskSupervisor}`를 등록하고 어디서든 이름으로 호출하는 패턴을 자세히 살펴볼 것입니다.

## 14.4 `Agent`: 간단한 상태 공유 추상화

13장에서 `SimpleCounter`를 만들며 작성했던 50줄 남짓한 `spawn` + `receive` 보일러플레이트를 기억하시나요? 단순히 값 하나(맵, 리스트, 숫자 등)를 안전하게 보관하고 읽고 수정하는 것이 목적이라면 **`Agent`**를 써서 단 15줄로 줄일 수 있습니다.

```elixir
defmodule CounterAgent do
  use Agent

  def start_link(initial_value \\ 0) do
    Agent.start_link(fn -> initial_value end)
  end

  def value(agent) do
    Agent.get(agent, fn count -> count end)
  end

  def increment(agent, amount \\ 1) do
    Agent.update(agent, fn count -> count + amount end)
  end

  def get_and_increment(agent, amount \\ 1) do
    Agent.get_and_update(agent, fn count ->
      {count, count + amount}
    end)
  end

  def reset(agent) do
    Agent.cast(agent, fn _count -> 0 end)
  end

  def stop(agent) do
    Agent.stop(agent)
  end
end
```

실행해 봅시다.

```elixir
{:ok, counter} = CounterAgent.start_link(10)
CounterAgent.increment(counter, 5)
old = CounterAgent.get_and_increment(counter, 3)

IO.inspect(old, label: "증가 전 값")
IO.inspect(CounterAgent.value(counter), label: "현재 값")

CounterAgent.reset(counter)
IO.inspect(CounterAgent.value(counter), label: "리셋 후")
CounterAgent.stop(counter)
```

```text
증가 전 값: 15
현재 값: 18
리셋 후: 0
```

`Agent`의 핵심 함수는 다음과 같습니다.

- **`Agent.get(agent, fun)`**: 상태를 읽어 `fun.(state)`의 결과를 동기적으로 반환합니다.
- **`Agent.update(agent, fun)`**: 상태를 `fun.(state)`의 결과로 갱신하고 `:ok`를 동기적으로 반환합니다.
- **`Agent.get_and_update(agent, fun)`**: `{return_value, new_state}` 튜플을 돌려주는 함수로 읽기와 갱신을 **원자적(atomic)**으로 한 번에 수행합니다.
- **`Agent.cast(agent, fun)`**: 비동기적으로 상태를 갱신하고 응답을 기다리지 않고 즉시 `:ok`를 반환합니다.

### 중요: 클라이언트 측 실행 vs 서버 측 실행

`Agent`를 쓸 때 가장 흔히 저지르는 실수는 **무거운 연산을 `Agent` 콜백 함수 안에 넣는 것**입니다. `Agent.get/2`나 `Agent.update/2`에 전달한 익명 함수는 호출자 프로세스가 아니라 **`Agent` 프로세스 내부에서 실행**됩니다.

```elixir
# 나쁜 예: 무거운 변환이 Agent 프로세스를 블로킹함
Agent.update(cache, fn state ->
  heavy_result = expensive_transform(raw_data)
  Map.put(state, key, heavy_result)
end)

# 좋은 예: 계산은 클라이언트(호출자)에서, 상태 저장만 Agent에서 수행
heavy_result = expensive_transform(raw_data)
Agent.update(cache, fn state -> Map.put(state, key, heavy_result) end)
```

`Agent`는 하나의 프로세스이므로 메시지를 **한 번에 하나씩 순차적으로** 처리합니다. 콜백 안에서 외부 API를 호출하거나 오래 걸리는 계산을 하면, 그 동안 다른 모든 클라이언트의 `get`/`update` 요청이 대기하며 심각한 병목이 발생합니다.

> **주의**: 또한 상태가 아주 큰 맵이나 리스트라면 `Agent.get(agent, & &1)`로 상태 전체를 복사해 꺼내는 대신 `Agent.get(agent, &Map.get(&1, key))`처럼 필요한 값만 추출해 반환하세요. BEAM에서는 프로세스 간 메시지가 복사되므로 불필요한 대용량 복사를 줄일 수 있습니다.

## 14.5 `Task`, `Agent`, `GenServer` 선택 가이드

이제 곧 15장에서 배울 `GenServer`까지 포함해 세 도구의 역할을 명확히 구분해 둡시다.

| 기준 | `Task` | `Agent` | `GenServer` |
| :--- | :--- | :--- | :--- |
| 핵심 목적 | 일회성·병렬 비동기 연산 | 단순 상태 보관 및 갱신 | 복잡한 상태·프로토콜·타이머·외부 이벤트 |
| 생명주기 | 작업 끝나면 자동 종료 | 명시적 종료 또는 감독 시까지 유지 | 장기 실행 서버 프로세스 |
| 메시지 처리 | 내부 추상화(결과 반환) | `get`/`update`/`cast`만 지원 | `call`/`cast`/`info` 자유롭게 정의 |
| 주기적 작업 | 부적합 | 부적합 | `Process.send_after/3` + `handle_info/2`로 완벽 지원 |
| 적합한 사례 | 병렬 API 호출, 배치 변환 | 테스트용 카운터, 단순 설정 저장소 | 캐시(TTL 만료), 작업 큐, 연결 풀, 게임 룸 |

경험 법칙은 간단합니다.

1. 결과를 한 번 계산하고 끝나는 병렬 작업이라면 **`Task`**.
2. 아주 단순한 상태 하나를 감싸는 정도라면 **`Agent`**.
3. 상태 갱신 규칙이 복잡해지거나, 비동기 이벤트(`handle_info`)·주기적 정리·정교한 종료 처리가 필요해지면 지체 없이 **`GenServer`**로 전환하세요.

## 14.6 실전 패턴: Fan-out / Fan-in과 타임아웃 가드

실무에서 여러 외부 공급자의 가격을 동시에 조회한 뒤, 느리거나 실패한 응답은 무시하고 **정상 응답 중 최저가**를 빠르게 반환하는 **Fan-out / Fan-in** 패턴을 구현해 봅시다.

```elixir
defmodule PriceAggregator do
  @providers [
    {:alpha, 80, {:ok, 14_500}},
    {:beta, 120, {:ok, 13_200}},
    {:gamma, 900, {:ok, 11_000}},   # 너무 느림 -> 타임아웃으로 제외
    {:delta, 60, :crash}            # 장애 발생 -> 실패로 제외
  ]

  def best_price(timeout_ms \\ 300) do
    {:ok, sup} = Task.Supervisor.start_link()

    tasks =
      Enum.map(@providers, fn {name, delay, outcome} ->
        Task.Supervisor.async_nolink(sup, fn ->
          Process.sleep(delay)

          case outcome do
            {:ok, price} -> {name, price}
            :crash -> raise "#{name} 서버 오류"
          end
        end)
      end)

    valid_quotes =
      tasks
      |> Task.yield_many(timeout_ms)
      |> Enum.flat_map(fn {task, res} ->
        # 아직 안 끝난 태스크는 즉시 종료해 리소스 누수 방지
        case res || Task.shutdown(task, :brutal_kill) do
          {:ok, quote} -> [quote]
          _ -> []
        end
      end)

    Supervisor.stop(sup)

    case valid_quotes do
      [] -> {:error, :no_quotes_available}
      quotes -> {:ok, Enum.min_by(quotes, fn {_name, price} -> price end)}
    end
  end
end

IO.inspect(PriceAggregator.best_price(300), label: "최저가 견적")
```

```text
최저가 견적: {:ok, {:beta, 13200}}
```

이 패턴은 `Task.Supervisor.async_nolink/2`와 `Task.yield_many/2`, `Task.shutdown/2`의 조합을 깔끔하게 보여 줍니다. `:gamma`는 타임아웃(300ms)으로 잘렸고 `:delta`는 크래시했지만, 시스템은 전혀 흔들리지 않고 정상 응답 중 최저가(`{:beta, 13200}`)를 정확히 돌려줍니다.

## 요약

- **`Task`**는 일회성 비동기·병렬 연산을 위한 추상화입니다. `Task.async/1` + `Task.await/2` 또는 `Task.await_many/2`로 결과를 모으고, 타임아웃을 예외 없이 다루려면 `Task.yield/2`와 `Task.shutdown/2`를 함께 씁니다.
- 대량의 입력을 병렬 처리할 때는 **`Task.async_stream/3`**의 `max_concurrency`, `timeout`, `on_timeout: :kill_task`, `ordered: false` 옵션으로 동시성과 리소스 사용량을 제어합니다.
- 호출자와 분리된 안전한 비동기 작업에는 **`Task.Supervisor.async_nolink/2`**를 사용합니다.
- **`Agent`**는 간단한 상태를 안전하게 공유하는 래퍼로, `get`, `update`, `get_and_update`, `cast`를 제공합니다. 무거운 계산은 반드시 **클라이언트 측**에서 수행해 병목을 피하세요.
- 상태 로직이 복잡해지거나 임의의 메시지·타이머를 다뤄야 하면 `GenServer`(15장)로 넘어가는 것이 바람직합니다.

## 연습문제

1. 숫자 리스트 `1..20`의 각 원소에 대해 100ms 대기 후 세제곱을 반환하는 작업을 (a) 순차 `Enum.map`, (b) `Task.async` + `Task.await_many`, (c) `Task.async_stream(..., max_concurrency: 4)` 세 가지 방식으로 실행하고 소요 시간을 비교해 보세요.
2. `Task.async_stream/3`에서 `on_timeout: :kill_task`와 `zip_input_on_exit: true` 옵션을 사용해, 타임아웃이 발생한 입력 값이 무엇인지 로그로 출력하는 코드를 작성하세요.
3. `Agent`를 사용해 간단한 키-값 캐시 모듈(`SimpleCache`)을 구현하세요. `start_link/0`, `put/3`, `get/2`, `delete/2`, `all_keys/1` 함수를 제공해야 합니다.
4. `SimpleCache`에 "키가 없으면 기본 계산 함수를 실행해 저장하고 반환하는" `fetch_or_compute(cache, key, fun)` 함수를 추가하세요. 이때 무거운 계산(`fun.()`)이 `Agent` 프로세스를 블로킹하지 않도록 하려면 어떤 장단점이 있는지 생각해 보세요.
5. `PriceAggregator` 예제에서 `best_price/1`이 최저가뿐 아니라 응답에 성공한 공급자 목록과 실패·타임아웃된 공급자 수까지 함께 담은 맵(`%{best: ..., ok_count: ..., failed_count: ...}`)을 반환하도록 수정하세요.

---

📖 [◀ 이전: 13장. BEAM 경량 프로세스와 메시지 전달](ch13-경량프로세스와메시지전달.md) | [목차](00-목차.md) | [다음: 15장. GenServer 상태 서버 구현 ▶](ch15-GenServer.md)
