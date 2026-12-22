# 18장. 실전 프로젝트: OTP 기반 작업 큐와 캐시 서버

📖 [◀ 이전: 17장. Mix 프로젝트, 의존성과 ExUnit 테스트](ch17-Mix와ExUnit테스트.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

이 장에서는 지금까지 배운 불변 데이터, 패턴 매칭, 파이프 연산자, `GenServer`, `Task.Supervisor`, `Supervisor`, `Application`, 그리고 `ExUnit`을 하나로 묶어 실전에 가까운 **OTP 기반 작업 큐와 TTL 캐시 서버(`JobQueue`)** 를 완성합니다.

설계 목표는 다음과 같습니다.

1. **TTL(Time-To-Live) 캐시 서버(`JobQueue.Cache`)**: 키-값 데이터를 메모리에 보관하고, 만료 시간이 지난 항목은 조회 시 즉시 제외하며 주기적으로 청소합니다.
2. **동시성 제한 작업 큐(`JobQueue.Queue`)**: Erlang의 `:queue` 모듈로 FIFO 작업 큐를 유지하고, 최대 동시 실행 수(`max_concurrency`)를 지키며 `Task.Supervisor.async_nolink/2`로 작업을 실행합니다.
3. **자동 재시도 및 내결함성**: 작업 함수가 예외를 일으키더라도 큐 서버와 캐시 서버는 절대 죽지 않으며, 지정한 횟수만큼 자동으로 재시도합니다.
4. **명확한 슈퍼비전 트리**: `Task.Supervisor` → `Cache` → `Queue` 순서로 배치하고 `:rest_for_one` 전략을 적용해 의존성 일관성을 유지합니다.

## 18.1 프로젝트 생성과 아키텍처

먼저 Mix 프로젝트를 생성합니다.

```bash
mix new job_queue --sup
cd job_queue
```

최종 디렉터리 구조는 다음과 같습니다.

```text
job_queue/
├── lib/
│   ├── job_queue.ex              # 외부에서 호출하는 공개 API 파사드
│   └── job_queue/
│       ├── application.ex        # 루트 슈퍼비전 트리
│       ├── cache.ex              # TTL 인메모리 캐시 (GenServer)
│       ├── job.ex                # 작업 구조체 (%JobQueue.Job{})
│       └── queue.ex              # 동시성 제한 FIFO 작업 큐 (GenServer)
├── test/
│   ├── job_queue/
│   │   ├── cache_test.exs
│   │   └── queue_test.exs
│   └── test_helper.exs
└── mix.exs
```

각 컴포넌트의 역할은 다음과 같습니다.

- **`JobQueue.Job`**: 작업의 ID, 실행 함수(`fun`), 현재 재시도 횟수(`attempts`), 최대 재시도 횟수(`max_retries`)를 담는 불변 구조체입니다.
- **`JobQueue.TaskSupervisor`**: 큐가 실행하는 모든 비동기 작업을 감독합니다.
- **`JobQueue.Cache`**: 만료 시각이 포함된 맵으로 상태를 관리하고, 주기적인 정리 메시지를 스스로에게 보냅니다.
- **`JobQueue.Queue`**: 대기 큐(`:queue`)와 현재 실행 중인 작업 맵(`running`, 키는 `monitor ref`)을 관리합니다.
- **`JobQueue`**: 호출자가 내부 프로세스 이름을 몰라도 편리하게 사용할 수 있는 공개 인터페이스입니다.

## 18.2 작업 구조체 (`JobQueue.Job`)

먼저 작업 하나의 상태를 표현하는 구조체를 정의합니다.

```elixir
# lib/job_queue/job.ex
defmodule JobQueue.Job do
  @moduledoc """
  작업 큐에 등록되는 단일 작업을 표현하는 구조체입니다.
  """

  @enforce_keys [:id, :fun]
  defstruct [:id, :fun, attempts: 0, max_retries: 2, result: nil]

  @type t :: %__MODULE__{
          id: term(),
          fun: (-> term()),
          attempts: non_neg_integer(),
          max_retries: non_neg_integer(),
          result: term()
        }

  @spec new(term(), (-> term()), keyword()) :: t()
  def new(id, fun, opts \\ []) when is_function(fun, 0) do
    max_retries = Keyword.get(opts, :max_retries, 2)
    %__MODULE__{id: id, fun: fun, max_retries: max_retries}
  end

  @spec retryable?(t()) :: boolean()
  def retryable?(%__MODULE__{attempts: attempts, max_retries: max_retries}) do
    attempts <= max_retries
  end
end
```

`attempts`는 실행을 시작할 때마다 1 증가합니다. 따라서 `max_retries: 2`이면 최초 1회 실행 후 실패 시 최대 2회 더 재시도하여 총 3회까지 시도할 수 있습니다.

## 18.3 TTL 캐시 서버 (`JobQueue.Cache`)

만료 시간을 정확하게 계산하기 위해 벽시계 시간(`System.system_time`) 대신 **단조 증가 시계(`System.monotonic_time(:millisecond)`)** 를 사용합니다. NTP 동기화로 시스템 시각이 되돌아가도 TTL 계산이 틀어지지 않기 때문입니다.

```elixir
# lib/job_queue/cache.ex
defmodule JobQueue.Cache do
  @moduledoc """
  단조 시계 기반의 TTL 인메모리 캐시 GenServer입니다.
  """
  use GenServer

  @default_cleanup_ms 10_000

  # --- 클라이언트 API ---

  def start_link(opts \\ []) do
    name = Keyword.get(opts, :name, __MODULE__)
    cleanup_ms = Keyword.get(opts, :cleanup_interval_ms, @default_cleanup_ms)
    GenServer.start_link(__MODULE__, %{cleanup_ms: cleanup_ms}, name: name)
  end

  def put(server \\ __MODULE__, key, value, ttl_ms)
      when is_integer(ttl_ms) and ttl_ms > 0 do
    GenServer.call(server, {:put, key, value, ttl_ms})
  end

  def get(server \\ __MODULE__, key) do
    GenServer.call(server, {:get, key})
  end

  def delete(server \\ __MODULE__, key) do
    GenServer.cast(server, {:delete, key})
  end

  def size(server \\ __MODULE__) do
    GenServer.call(server, :size)
  end

  # --- 서버 콜백 ---

  @impl true
  def init(%{cleanup_ms: cleanup_ms}) do
    schedule_cleanup(cleanup_ms)
    {:ok, %{entries: %{}, cleanup_ms: cleanup_ms}}
  end

  @impl true
  def handle_call({:put, key, value, ttl_ms}, _from, state) do
    expires_at = now_ms() + ttl_ms
    new_entries = Map.put(state.entries, key, {value, expires_at})
    {:reply, :ok, %{state | entries: new_entries}}
  end

  @impl true
  def handle_call({:get, key}, _from, state) do
    now = now_ms()

    case Map.get(state.entries, key) do
      {value, expires_at} when expires_at > now ->
        {:reply, {:ok, value}, state}

      {_value, _expired} ->
        # 만료된 항목은 조회 시점에 즉시 제거
        {:reply, :miss, %{state | entries: Map.delete(state.entries, key)}}

      nil ->
        {:reply, :miss, state}
    end
  end

  @impl true
  def handle_call(:size, _from, state) do
    {:reply, map_size(state.entries), state}
  end

  @impl true
  def handle_cast({:delete, key}, state) do
    {:noreply, %{state | entries: Map.delete(state.entries, key)}}
  end

  @impl true
  def handle_info(:cleanup, state) do
    now = now_ms()

    new_entries =
      state.entries
      |> Enum.reject(fn {_key, {_value, expires_at}} -> expires_at <= now end)
      |> Map.new()

    schedule_cleanup(state.cleanup_ms)
    {:noreply, %{state | entries: new_entries}}
  end

  defp schedule_cleanup(ms) do
    Process.send_after(self(), :cleanup, ms)
  end

  defp now_ms, do: System.monotonic_time(:millisecond)
end
```

`put/4`를 동기 `call`로 구현한 이유는, 작업이 완료된 직후 캐시에 결과를 쓰고 바로 클라이언트가 조회했을 때 경쟁 조건(race condition) 없이 최신 값을 보장하기 위해서입니다.

## 18.4 동시성 제한 작업 큐 (`JobQueue.Queue`)

이제 핵심인 작업 큐 서버를 구현합니다. Erlang 표준 라이브러리 `:queue`는 양쪽 끝 삽입·추출이 평균 O(1)이므로 대규모 FIFO 큐에 리스트보다 훨씬 적합합니다.

```elixir
# lib/job_queue/queue.ex
defmodule JobQueue.Queue do
  @moduledoc """
  최대 동시 실행 수와 자동 재시도를 지원하는 OTP 작업 큐 서버입니다.
  """
  use GenServer
  require Logger

  alias JobQueue.{Cache, Job}

  # --- 클라이언트 API ---

  def start_link(opts \\ []) do
    name = Keyword.get(opts, :name, __MODULE__)
    GenServer.start_link(__MODULE__, opts, name: name)
  end

  def enqueue(server \\ __MODULE__, id, fun, opts \\ []) when is_function(fun, 0) do
    job = Job.new(id, fun, opts)
    GenServer.call(server, {:enqueue, job})
  end

  def stats(server \\ __MODULE__) do
    GenServer.call(server, :stats)
  end

  # --- 서버 콜백 ---

  @impl true
  def init(opts) do
    state = %{
      pending: :queue.new(),
      running: %{},
      max_concurrency: Keyword.get(opts, :max_concurrency, 4),
      task_supervisor: Keyword.get(opts, :task_supervisor, JobQueue.TaskSupervisor),
      cache: Keyword.get(opts, :cache, Cache),
      result_ttl_ms: Keyword.get(opts, :result_ttl_ms, :timer.minutes(1)),
      completed: 0,
      failed: 0
    }

    {:ok, state}
  end

  @impl true
  def handle_call({:enqueue, job}, _from, state) do
    new_state =
      state
      |> put_in([:pending], :queue.in(job, state.pending))
      |> dispatch()

    {:reply, {:ok, job.id}, new_state}
  end

  @impl true
  def handle_call(:stats, _from, state) do
    info = %{
      pending: :queue.len(state.pending),
      running: map_size(state.running),
      completed: state.completed,
      failed: state.failed
    }

    {:reply, info, state}
  end

  # Task.Supervisor.async_nolink 작업이 정상 완료되었을 때
  @impl true
  def handle_info({ref, result}, state) when is_reference(ref) do
    Process.demonitor(ref, [:flush])

    case Map.pop(state.running, ref) do
      {nil, _} ->
        {:noreply, state}

      {job, rest_running} ->
        Cache.put(state.cache, {:job_result, job.id}, {:ok, result}, state.result_ttl_ms)

        new_state =
          %{state | running: rest_running, completed: state.completed + 1}
          |> dispatch()

        {:noreply, new_state}
    end
  end

  # 작업 프로세스가 예외 등으로 비정상 종료되었을 때
  @impl true
  def handle_info({:DOWN, ref, :process, _pid, reason}, state) do
    case Map.pop(state.running, ref) do
      {nil, _} ->
        {:noreply, state}

      {job, rest_running} ->
        base_state = %{state | running: rest_running}

        new_state =
          if Job.retryable?(job) do
            Logger.warning("작업 #{inspect(job.id)} 실패(시도 #{job.attempts}), 재시도합니다: #{inspect(reason)}")
            put_in(base_state, [:pending], :queue.in(job, base_state.pending))
          else
            Logger.error("작업 #{inspect(job.id)} 최종 실패: #{inspect(reason)}")
            Cache.put(state.cache, {:job_result, job.id}, {:error, reason}, state.result_ttl_ms)
            %{base_state | failed: base_state.failed + 1}
          end
          |> dispatch()

        {:noreply, new_state}
    end
  end

  # --- 내부 함수 ---

  defp dispatch(%{running: running, max_concurrency: max} = state)
       when map_size(running) >= max do
    state
  end

  defp dispatch(state) do
    case :queue.out(state.pending) do
      {:empty, _} ->
        state

      {{:value, job}, rest_pending} ->
        updated_job = %{job | attempts: job.attempts + 1}

        task =
          Task.Supervisor.async_nolink(state.task_supervisor, fn ->
            updated_job.fun.()
          end)

        %{
          state
          | pending: rest_pending,
            running: Map.put(state.running, task.ref, updated_job)
        }
        |> dispatch()
    end
  end
end
```

여기서 눈여겨볼 OTP 패턴이 세 가지 있습니다.

1. **`Task.Supervisor.async_nolink/2`와 모니터 참조(`task.ref`)**: 작업이 성공하면 `{ref, result}` 메시지가 도착하고, 실패하면 `{:DOWN, ref, :process, _pid, reason}` 메시지가 도착합니다. 성공 시에는 `Process.demonitor(ref, [:flush])`로 메일박스에 남을 수 있는 `:DOWN` 메시지를 즉시 비웁니다.
2. **가드 절을 활용한 `dispatch/1` 재귀**: 현재 실행 중인 개수가 `max_concurrency` 미만이고 대기 큐에 작업이 남아 있는 동안 꼬리 재귀로 작업을 채워 넣습니다.
3. **의존성 주입 가능한 옵션**: `task_supervisor`, `cache`, `name`을 옵션으로 받도록 설계했기 때문에, 단위 테스트에서 전역 이름 충돌 없이 `async: true`로 안전하게 테스트할 수 있습니다.

## 18.5 공개 API 파사드와 슈퍼비전 트리

사용자가 편리하게 호출할 수 있는 `JobQueue` 모듈을 작성합니다.

```elixir
# lib/job_queue.ex
defmodule JobQueue do
  @moduledoc """
  OTP 기반 작업 큐와 TTL 캐시 서버의 공개 API입니다.
  """

  alias JobQueue.{Cache, Queue}

  def enqueue(id, fun, opts \\ []) do
    Queue.enqueue(Queue, id, fun, opts)
  end

  def result(id) do
    Cache.get(Cache, {:job_result, id})
  end

  def stats do
    Queue.stats(Queue)
  end

  def cache_put(key, value, ttl_ms \\ :timer.minutes(1)) do
    Cache.put(Cache, key, value, ttl_ms)
  end

  def cache_get(key) do
    Cache.get(Cache, key)
  end
end
```

이제 `lib/job_queue/application.ex`에 슈퍼비전 트리를 구성합니다. `Queue`가 `TaskSupervisor`와 `Cache`에 의존하므로 **`:rest_for_one`** 전략을 사용합니다.

```elixir
# lib/job_queue/application.ex
defmodule JobQueue.Application do
  @moduledoc false

  use Application

  @impl true
  def start(_type, _args) do
    children = [
      {Task.Supervisor, name: JobQueue.TaskSupervisor},
      {JobQueue.Cache, name: JobQueue.Cache, cleanup_interval_ms: 10_000},
      {JobQueue.Queue,
       name: JobQueue.Queue,
       max_concurrency: 4,
       task_supervisor: JobQueue.TaskSupervisor,
       cache: JobQueue.Cache}
    ]

    opts = [strategy: :rest_for_one, name: JobQueue.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

## 18.6 IEx에서 직접 실행해 보기

터미널에서 `iex -S mix`로 애플리케이션을 띄우고 동작을 확인합니다.

```elixir
# 정상 작업 등록
JobQueue.enqueue("job-1", fn -> 10 * 20 end)
# {:ok, "job-1"}

JobQueue.result("job-1")
# {:ok, {:ok, 200}}

# 실패 후 재시도하는 작업 (두 번째 시도에서 성공)
{:ok, counter} = Agent.start_link(fn -> 0 end)

JobQueue.enqueue("flaky-job", fn ->
  attempt = Agent.get_and_update(counter, fn n -> {n + 1, n + 1} end)
  if attempt == 1, do: raise("일시적 네트워크 오류"), else: "성공!"
end, max_retries: 2)

Process.sleep(50)
JobQueue.result("flaky-job")
# {:ok, {:ok, "성공!"}}

JobQueue.stats()
# %{pending: 0, running: 0, completed: 2, failed: 0}
```

일시적인 오류로 첫 시도가 실패하더라도 큐 프로세스는 끄떡없이 살아 있으며, 자동으로 재시도해 결과를 캐시에 저장했습니다.

## 18.7 ExUnit 테스트 작성하기

마지막으로 캐시와 큐의 핵심 동작을 검증하는 격리된 테스트를 작성합니다.

```elixir
# test/job_queue/cache_test.exs
defmodule JobQueue.CacheTest do
  use ExUnit.Case, async: true

  alias JobQueue.Cache

  setup do
    cache = start_supervised!({Cache, name: nil, cleanup_interval_ms: 50})
    %{cache: cache}
  end

  test "저장한 값을 만료 전에는 조회할 수 있다", %{cache: cache} do
    assert :ok = Cache.put(cache, :k, "hello", 500)
    assert {:ok, "hello"} = Cache.get(cache, :k)
  end

  test "만료된 값은 조회 시 :miss를 반환한다", %{cache: cache} do
    assert :ok = Cache.put(cache, :short, 123, 20)
    Process.sleep(30)
    assert :miss = Cache.get(cache, :short)
  end

  test "주기적 정리 작업이 만료된 항목을 메모리에서 삭제한다", %{cache: cache} do
    Cache.put(cache, :expire_me, "val", 20)
    assert Cache.size(cache) == 1
    Process.sleep(90)
    assert Cache.size(cache) == 0
  end
end
```

```elixir
# test/job_queue/queue_test.exs
defmodule JobQueue.QueueTest do
  use ExUnit.Case, async: true

  alias JobQueue.{Cache, Queue}

  setup do
    task_sup = start_supervised!({Task.Supervisor, name: :"ts_#{System.unique_integer([:positive])}"})
    cache = start_supervised!({Cache, name: nil})

    queue =
      start_supervised!(
        {Queue,
         name: nil,
         max_concurrency: 2,
         task_supervisor: task_sup,
         cache: cache,
         result_ttl_ms: 5_000}
      )

    %{queue: queue, cache: cache}
  end

  test "작업을 실행하고 결과를 캐시에 저장한다", %{queue: queue, cache: cache} do
    {:ok, "sum"} = Queue.enqueue(queue, "sum", fn -> Enum.sum(1..100) end)
    Process.sleep(30)

    assert {:ok, {:ok, 5050}} = Cache.get(cache, {:job_result, "sum"})
    assert %{completed: 1, failed: 0} = Queue.stats(queue)
  end

  test "재시도 횟수를 모두 소진하면 실패로 기록한다", %{queue: queue, cache: cache} do
    {:ok, "bad"} =
      Queue.enqueue(queue, "bad", fn -> raise "영구 오류" end, max_retries: 1)

    Process.sleep(50)

    assert {:ok, {:error, _reason}} = Cache.get(cache, {:job_result, "bad"})
    assert %{completed: 0, failed: 1} = Queue.stats(queue)
  end
end
```

`mix test`를 실행하면 모든 테스트가 병렬(`async: true`)로 빠르게 통과하는 것을 확인할 수 있습니다.

## 18.8 다음 단계로 확장하기

이 기반 위에서 실무 수준의 시스템을 만들기 위해 다음과 같은 확장을 시도해 볼 수 있습니다.

- **지수 백오프(Exponential Backoff)**: 실패한 작업을 바로 큐에 넣는 대신 `Process.send_after/3`로 `200ms → 400ms → 800ms`처럼 지연 후 재삽입합니다.
- **영속성(Persistence)**: ETS나 `:dets`, 또는 PostgreSQL(Ecto)에 대기 큐 상태를 저장하여 앱이 재시작되어도 작업이 유실되지 않도록 합니다.
- **Telemetry 연동**: `:telemetry.execute/3`로 작업 시작·완료·실패 이벤트를 발행해 Prometheus/Grafana 대시보드로 관찰합니다.
- **프로덕션 릴리스**: `mix release`로 단일 배포 패키지를 만들어 Docker 컨테이너에서 실행합니다.

---

## 요약

- 실전 OTP 앱은 **작은 불변 데이터 구조(`Job`)**, **책임이 명확한 서버(`Cache`, `Queue`)**, **감독 트리(`Application`)**, **간결한 공개 API(`JobQueue`)** 로 계층화합니다.
- **`System.monotonic_time/1`** 은 시스템 시계 변경에 영향을 받지 않으므로 TTL과 타임아웃 계산에 가장 안전합니다.
- **`Task.Supervisor.async_nolink/2`** 와 **`Process.demonitor/2`** 를 조합하면 작업 실패가 큐 서버로 전파되지 않으며, 자동 재시도와 동시성 제한을 깔끔하게 구현할 수 있습니다.
- 서버의 의존성(`task_supervisor`, `cache`, `name`)을 `start_link/1` 옵션으로 주입하면 `async: true` 환경에서도 완전히 격리된 ExUnit 테스트를 작성할 수 있습니다.
- 기반 서비스(`TaskSupervisor`, `Cache`)가 뒤쪽 워커(`Queue`)보다 먼저 시작되도록 배치하고 **`:rest_for_one`** 전략을 사용하면 장애 시 일관성 있게 복구됩니다.

## 연습문제

1. `JobQueue.Queue`에서 실패한 작업을 즉시 재삽입하는 대신 `Process.send_after(self(), {:requeue, job}, delay_ms)`로 **50ms * 시도 횟수**만큼 대기한 뒤 재시도하도록 개선해 보세요.
2. `JobQueue.enqueue/3` 호출 시 이미 캐시에 같은 `job_id`의 결과가 존재하면 작업을 중복 실행하지 않고 `{:cached, result}`를 반환하는 중복 방지(idempotency) 기능을 추가해 보세요.
3. 동시에 5개의 느린 작업(각 `50ms` 대기)을 `max_concurrency: 2`로 등록하고, 실행 직후 `JobQueue.stats/0`의 `running`이 `2`, `pending`이 `3`인지 확인하는 ExUnit 테스트를 작성해 보세요.
4. `JobQueue.Cache`가 예외로 죽었을 때 `:rest_for_one` 전략에 의해 `JobQueue.Queue`도 함께 재시작되는 이유를 설명하고, 만약 `:one_for_one`을 썼다면 어떤 문제가 발생할지 생각해 보세요.
5. `JobQueue.Application`의 `children` 설정 중 `max_concurrency`를 `mix.exs` / `config/config.exs`에서 읽어 오도록 변경하고, 환경별로 다른 동시성 값을 적용해 보세요.

---

📖 [◀ 이전: 17장. Mix 프로젝트, 의존성과 ExUnit 테스트](ch17-Mix와ExUnit테스트.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
