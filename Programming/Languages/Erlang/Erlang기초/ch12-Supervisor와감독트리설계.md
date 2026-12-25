# 12장. Supervisor와 감독 트리 설계

[◀ 이전: 11장. gen_statem과 gen_event](ch11-gen_statem과gen_event.md) | [📖 목차](00-목차.md) | [다음: 13장. Application과 Release, rebar3 ▶](ch13-Application과Release_rebar3.md)

---

앞 장들에서 `gen_server`, `gen_statem`, `gen_event` 같은 작업자(worker) 프로세스를 만드는 방법을 익혔다. 하지만 실제 운영 환경에서는 어떤 프로세스든 예기치 않은 입력, 네트워크 단절, 외부 시스템 장애로 인해 종료될 수 있다. 9장에서 링크(`link`)와 트랩 엑싯(`trap_exit`)으로 장애를 감지하는 원리를 직접 다뤘다면, 이제는 OTP가 표준화한 **`supervisor` 비헤이비어**를 통해 프로세스의 시작·종료·재시작 정책을 선언적으로 설계할 차례다.

Erlang/OTP 시스템의 높은 가용성은 개별 프로세스가 절대 죽지 않기 때문이 아니라, **감독 트리(Supervision Tree)**가 장애의 파급 범위를 격리하고 예측 가능한 순서로 시스템을 복구하기 때문에 달성된다.

---

## 12.1 Supervisor의 역할과 핵심 구조

`supervisor`는 자식 프로세스(다른 `supervisor` 또는 `gen_server` 같은 worker)를 생성하고 감시하는 전용 OTP 비헤이비어다. 개발자는 감독 로직의 루프나 `receive` 문을 직접 작성하는 대신, **`init/1` 콜백에서 두 가지 데이터 구조**만 반환하면 된다.

1. **Supervisor Flags (`sup_flags()`)**: 재시작 전략과 재시작 허용 한도 등 감독자 자체의 정책
2. **Child Specs (`[child_spec()]`)**: 관리할 자식 프로세스의 식별자, 시작 함수, 재시작 조건, 종료 방식

```erlang
-module(my_app_sup).
-behaviour(supervisor).

-export([start_link/0]).
-export([init/1]).

-spec start_link() -> supervisor:startlink_ret().
start_link() ->
    supervisor:start_link({local, ?MODULE}, ?MODULE, []).

-spec init([]) -> {ok, {supervisor:sup_flags(), [supervisor:child_spec()]}}.
init([]) ->
    SupFlags = #{
        strategy => one_for_one,
        intensity => 5,
        period => 10,
        auto_shutdown => never
    },
    ChildSpecs = [
        #{
            id => cache_worker,
            start => {cache_server, start_link, []},
            restart => permanent,
            shutdown => 5000,
            type => worker,
            modules => [cache_server]
        }
    ],
    {ok, {SupFlags, ChildSpecs}}.
```

> [!IMPORTANT]
> `supervisor:init/1` 내부에서는 무거운 I/O나 오래 걸리는 초기화를 하지 않는 것이 원칙이다. 또한 자식은 `ChildSpecs` 리스트에 나열된 **순서대로 동기적으로 시작**되고, 감독자가 종료될 때는 **정확히 역순으로 종료**된다.

---

## 12.2 재시작 전략(Restart Strategy) 4가지

Supervisor Flags의 `strategy` 필드는 자식 중 하나가 종료되었을 때 형제 프로세스들을 어떻게 다룰지 결정한다.

| 전략 | 동작 방식 | 적합한 상황 |
| --- | --- | --- |
| `one_for_one` | 죽은 자식 **하나만** 재시작한다. | 서로 독립적인 워커 풀, 개별 세션 핸들러 |
| `one_for_all` | 자식 하나가 죽으면 **모든 자식을 종료**한 뒤 전체를 다시 시작한다. | 모든 자식이 서로 강하게 결합되어 상태가 함께 초기화되어야 할 때 |
| `rest_for_one` | 죽은 자식과 `ChildSpecs`에서 **그 뒤에 나열된 자식들만** 종료 후 재시작한다. | 단방향 의존성 체인(예: DB 풀 → 캐시 → API 워커) |
| `simple_one_for_one` | 단일 자식 템플릿으로 동적 자식을 대량 생성한다. 죽은 자식만 재시작한다. | 접속마다 생성되는 TCP/웹소켓 세션, 작업 큐별 실행기 |

```mermaid
flowchart TD
    subgraph OFO["one_for_one"]
        S1[Supervisor] --> A1[A]
        S1 --> B1["B (Crash -> Restart)"]
        S1 --> C1[C]
    end

    subgraph RFO["rest_for_one"]
        S2[Supervisor] --> A2[A]
        S2 --> B2["B (Crash -> Restart)"]
        S2 --> C2["C (Terminate -> Restart)"]
    end

    subgraph OFA["one_for_all"]
        S3[Supervisor] --> A3["A (Terminate -> Restart)"]
        S3 --> B3["B (Crash -> Restart)"]
        S3 --> C3["C (Terminate -> Restart)"]
    end
```

### 의존성 순서가 핵심인 `rest_for_one`

예를 들어 `config_store` → `db_pool` → `metrics_exporter` 순서로 의존하는 시스템에서 `db_pool`이 죽었다고 가정하자. `config_store`는 `db_pool`을 몰라도 되므로 살아 있어도 되지만, `metrics_exporter`는 `db_pool`의 PID나 ETS 테이블을 참조하고 있으므로 함께 재시작하는 것이 안전하다. 이때 `rest_for_one`을 선택하고 리스트 순서를 의존성 방향과 일치시킨다.

```erlang
init([]) ->
    SupFlags = #{
        strategy => rest_for_one,
        intensity => 3,
        period => 15
    },
    ChildSpecs = [
        child_spec(config_store, worker),
        child_spec(db_pool, worker),
        child_spec(metrics_exporter, worker)
    ],
    {ok, {SupFlags, ChildSpecs}}.

child_spec(Mod, Type) ->
    #{
        id => Mod,
        start => {Mod, start_link, []},
        restart => permanent,
        shutdown => 5000,
        type => Type,
        modules => [Mod]
    }.
```

---

## 12.3 재시작 강도(Intensity & Period)와 에스컬레이션

자식 프로세스가 계속 죽는 버그가 있을 때 무한히 재시작만 하면 CPU와 로그를 고갈시키며 장애를 숨기게 된다. Supervisor는 `period` 초 동안 `intensity` 번을 **초과**하여 재시작이 발생하면, 더 이상 감당할 수 없는 결함으로 판단하고 **자기 자신(Supervisor)과 모든 자식을 종료**한다.

- `intensity => 5, period => 10`: 10초 안에 5번 재시작까지는 허용하고, **6번째** 종료가 발생하면 Supervisor가 종료한다.
- 상위 Supervisor는 하위 Supervisor의 종료를 일반 자식의 장애처럼 감지하여 자신의 전략에 따라 복구한다. 이를 **장애 에스컬레이션(Escalation)**이라 한다.
- `intensity => 0`: 단 한 번의 재시작도 허용하지 않고 즉시 상위 Supervisor에 에스컬레이션한다.

```text
10초 창(period = 10), intensity = 3 인 경우:
- 1회차 crash -> 재시작 (누적 1)
- 2회차 crash -> 재시작 (누적 2)
- 3회차 crash -> 재시작 (누적 3)
- 4회차 crash -> 한도 초과! 모든 자식 종료 후 Supervisor 자체 종료 -> 상위 Supervisor로 전파
```

> [!TIP]
> 실무에서는 기본값(`intensity => 1, period => 5`)이 너무 민감해서 일시적인 네트워크 흔들림에도 상위 트리가 무너질 수 있다. 반면 `intensity => 1000, period => 1`처럼 지나치게 느슨하게 두면 무한 크래시 루프를 놓치게 된다. 보통 `intensity => 5, period => 10`이나 `intensity => 3, period => 5`에서 출발해 서비스 특성에 맞게 조정한다.

---

## 12.4 Child Specification 필드 완전 분석

OTP 18 이후로 튜플 형식 대신 **맵 형식의 `child_spec()`**이 표준이다. 각 필드의 의미를 정확히 이해해야 미묘한 종료 버그를 피할 수 있다.

| 필드 | 기본값 | 설명 |
| --- | --- | --- |
| `id` | (필수) | Supervisor 내부에서 자식을 식별하는 고유 값(보통 모듈명 아톰). `simple_one_for_one`에서는 템플릿 ID로 쓰인다. |
| `start` | (필수) | `{Module, Function, Args}` 튜플. 반드시 `{ok, Pid}`, `{ok, Pid, Info}`, `ignore` 중 하나를 반환해야 한다. |
| `restart` | `permanent` | `permanent`(항상 재시작), `transient`(비정상 종료 시에만 재시작), `temporary`(절대 재시작 안 함) |
| `significant` | `false` | OTP 24+ 기능. `auto_shutdown` 정책과 결합해 핵심 자식이 종료되면 Supervisor도 자동 종료한다. |
| `shutdown` | worker: `5000`<br>supervisor: `infinity` | `brutal_kill`(즉시 `kill`), 정수 ms(그 시간 동안 대기 후 `kill`), `infinity`(하위 감독자가 완전히 정리될 때까지 대기) |
| `type` | `worker` | `worker` 또는 `supervisor`. `modules` 및 종료 타임아웃 관례와 연결된다. |
| `modules` | `[M]` | 핫 코드 업그레이드 시 릴리즈 핸들러가 참조하는 콜백 모듈 리스트. `gen_event`는 `dynamic`. |

### `restart` 정책 비교

| 종료 사유 | `permanent` | `transient` | `temporary` |
| --- | :---: | :---: | :---: |
| `normal` | 재시작 O | 재시작 X | 재시작 X |
| `shutdown` / `{shutdown, Reason}` | 재시작 O | 재시작 X | 재시작 X |
| 비정상 종료(예: `badarith`, `killed`) | 재시작 O | 재시작 O | 재시작 X |

> [!WARNING]
> `type => supervisor` 인 자식에 `shutdown => 5000` 같은 짧은 숫자를 넣으면, 하위 트리의 워커들이 `terminate/2`를 마무리하기도 전에 `brutal_kill`을 당해 데이터 손실이나 불완전한 정리(파일/소켓 누수)가 발생할 수 있다. 하위 감독자는 항상 `shutdown => infinity`를 사용하자.

### `auto_shutdown`과 `significant` (OTP 24+)

일회성 연결이나 분산 작업 단위를 하위 감독 트리로 묶을 때, 그 안의 핵심 자식(예: TCP 소켓 리더)이 정상 종료되면 나머지 보조 워커(예: 인코더, 하트비트)와 하위 감독자도 깔끔하게 같이 내려가고 싶을 수 있다.

```erlang
init([]) ->
    SupFlags = #{
        strategy => one_for_all,
        auto_shutdown => any_significant,
        intensity => 0,
        period => 1
    },
    ChildSpecs = [
        #{
            id => conn_reader,
            start => {conn_reader, start_link, []},
            restart => temporary,
            significant => true
        },
        #{
            id => conn_heartbeat,
            start => {conn_heartbeat, start_link, []},
            restart => temporary
        }
    ],
    {ok, {SupFlags, ChildSpecs}}.
```

`auto_shutdown => any_significant`를 설정하면 `significant => true`인 `conn_reader`가 종료되는 즉시 Supervisor가 `conn_heartbeat`를 정리하고 스스로 종료한다. `all_significant`는 모든 `significant` 자식이 종료되었을 때 자동 종료한다.

---

## 12.5 동적 자식 관리와 `simple_one_for_one`

런타임에 워커가 수시로 생성되고 사라지는 경우에는 정적 `ChildSpecs` 대신 동적 API를 사용한다.

### 1) 일반 Supervisor의 동적 제어 API

- `supervisor:start_child(SupRef, ChildSpec)`: 새 자식을 동적으로 추가하고 시작
- `supervisor:terminate_child(SupRef, Id)`: 자식 프로세스를 종료(스펙은 메모리에 유지)
- `supervisor:restart_child(SupRef, Id)`: 종료된 스펙의 자식을 다시 시작
- `supervisor:delete_child(SupRef, Id)`: 종료된 자식의 스펙을 메모리에서 제거
- `supervisor:which_children(SupRef)`: 모든 자식 `{Id, Child, Type, Modules}` 목록 조회
- `supervisor:count_children(SupRef)`: `[{specs, N}, {active, M}, {supervisors, S}, {workers, W}]` 요약 조회

> [!CAUTION]
> 일반 Supervisor(`one_for_one`, `one_for_all`, `rest_for_one`)에서 `restart => temporary` 자식을 `start_child/2`로 계속 추가하고 종료시키면, 프로세스는 죽어도 **child_spec 항목은 여전히 Supervisor 내부 상태에 남을 수 있다**(단, `temporary` 자식이 스스로 종료하면 삭제되지만 `terminate_child` 후에는 스펙이 남는 등 주의가 필요하다). 대량의 동적 워커는 반드시 `simple_one_for_one`을 사용하자.

### 2) `simple_one_for_one` 예제: 작업 워커 감독자

```erlang
-module(job_worker_sup).
-behaviour(supervisor).

-export([start_link/0, start_job/2, stop_job/1]).
-export([init/1]).

-spec start_link() -> supervisor:startlink_ret().
start_link() ->
    supervisor:start_link({local, ?MODULE}, ?MODULE, []).

-spec start_job(binary(), map()) -> supervisor:startchild_ret().
start_job(JobId, Payload) ->
    %% 템플릿 start => {job_worker, start_link, []} 뒤에 [JobId, Payload]가 append 됨
    supervisor:start_child(?MODULE, [JobId, Payload]).

-spec stop_job(pid()) -> ok | {error, not_found}.
stop_job(Pid) ->
    supervisor:terminate_child(?MODULE, Pid).

-spec init([]) -> {ok, {supervisor:sup_flags(), [supervisor:child_spec()]}}.
init([]) ->
    SupFlags = #{
        strategy => simple_one_for_one,
        intensity => 10,
        period => 10
    },
    ChildSpecs = [
        #{
            id => job_worker,
            start => {job_worker, start_link, []},
            restart => temporary,
            shutdown => 5000,
            type => worker,
            modules => [job_worker]
        }
    ],
    {ok, {SupFlags, ChildSpecs}}.
```

간단한 `job_worker` 모듈과 함께 `erl` 셸에서 동작을 확인해 보자.

```erlang
-module(job_worker).
-behaviour(gen_server).

-export([start_link/2, crash/1]).
-export([init/1, handle_call/3, handle_cast/2, terminate/2]).

start_link(JobId, Payload) ->
    gen_server:start_link(?MODULE, {JobId, Payload}, []).

crash(Pid) ->
    gen_server:cast(Pid, boom).

init({JobId, Payload}) ->
    io:format("작업 시작: ~ts (~p)~n", [JobId, Payload]),
    {ok, #{job_id => JobId, payload => Payload}}.

handle_call(_Req, _From, State) ->
    {reply, ok, State}.

handle_cast(boom, State) ->
    {stop, {error, simulated_failure}, State};
handle_cast(_Msg, State) ->
    {noreply, State}.

terminate(Reason, #{job_id := JobId}) ->
    io:format("작업 종료: ~ts, 이유=~p~n", [JobId, Reason]),
    ok.
```

실행 예시:

```text
1> c(job_worker), c(job_worker_sup).
{ok,job_worker_sup}
2> {ok, _Sup} = job_worker_sup:start_link().
{ok,<0.92.0>}
3> {ok, P1} = job_worker_sup:start_job(<<"job-1">>, #{retry => 3}).
작업 시작: job-1 (#{retry => 3})
{ok,<0.94.0>}
4> {ok, P2} = job_worker_sup:start_job(<<"job-2">>, #{retry => 0}).
작업 시작: job-2 (#{retry => 0})
{ok,<0.96.0>}
5> supervisor:count_children(job_worker_sup).
[{specs,1},{active,2},{supervisors,0},{workers,2}]
6> job_worker:crash(P1).
작업 종료: job-1, 이유={error,simulated_failure}
ok
7> supervisor:count_children(job_worker_sup).
[{specs,1},{active,1},{supervisors,0},{workers,1}]
```

`P1`이 비정상 종료해도 `P2`는 아무런 영향을 받지 않았고, `restart => temporary`이므로 `P1`은 자동 재시작되지 않고 깔끔하게 제거되었다. 만약 `restart => transient`로 바꾼다면, 비정상 종료 시 `job_worker:start_link(<<"job-1">>, #{retry => 3})`가 자동으로 다시 호출된다.

---

## 12.6 실전 감독 트리 설계 패턴

좋은 감독 트리는 단순히 프로세스를 한 곳에 몰아넣은 목록이 아니라, **장애 격리 경계(Fault Isolation Boundary)**와 **생명주기 의존성**을 반영한 아키텍처다.

```mermaid
flowchart TD
    Root["order_app_sup (rest_for_one)"]
    Root --> Infra["infra_sup (one_for_one)"]
    Root --> Domain["domain_sup (one_for_one)"]
    Root --> Edge["edge_sup (one_for_one)"]

    Infra --> Cfg[config_cache]
    Infra --> Pool[db_pool_sup]

    Domain --> Reg[order_registry]
    Domain --> WorkerSup["order_worker_sup (simple_one_for_one)"]

    Edge --> Listener[tcp_listener]
    Edge --> Metrics[metrics_reporter]
```

이 설계에서 얻을 수 있는 핵심 이점은 다음과 같다.

1. **에러 커널(Error Kernel) 원칙**: 시스템이 살아 있으려면 절대 죽어서는 안 되는 최소한의 상태(`config_cache`, `order_registry`)는 얇고 단순한 코드로 분리해 상단에 둔다. 복잡하고 실패 가능성이 높은 비즈니스 로직은 하위 `order_worker_sup` 아래의 워커로 내려보낸다.
2. **장애 도메인 격리**: 개별 주문 처리 워커가 수십 번 크래시해도 `edge_sup`나 `infra_sup`로 장애가 번지지 않도록 중간 감독자(`order_worker_sup`)가 완충한다.
3. **종료 순서 보장**: 애플리케이션이 중지될 때 `edge_sup` → `domain_sup` → `infra_sup` 역순으로 내려가므로, 새 요청 수신을 먼저 중단한 뒤 처리 중인 주문 워커를 정리하고 마지막에 DB 풀을 닫는다.

---

## 12.7 자주 하는 실수와 모범 사례

1. **모든 자식을 루트 Supervisor 하나에 평평하게 넣기**: 어떤 자식이 중요하고 어떤 자식이 임시적인지 구분되지 않으며, 잦은 워커 장애가 전체 앱을 내리게 된다.
2. **자식의 `init/1` 안에서 다른 자식을 `gen_server:call`로 호출하기**: Supervisor는 자식을 순차적으로 시작하므로, 뒤에 있는 자식을 호출하면 교착(deadlock)이 발생한다. 다른 서비스 조회나 무거운 연결은 `handle_continue/2`나 비동기 재시도 타이머로 처리하자.
3. **`intensity`를 무조건 크게 잡기**: `intensity => 99999`는 감독 트리를 사실상 무력화한다. 진짜 버그를 빠르게 드러내고 상위 복구 전략이나 알림으로 이어지도록 합리적인 값을 설정한다.
4. **등록 이름 충돌**: `simple_one_for_one`의 자식 모듈에서 `gen_server:start_link({local, ?MODULE}, ...)`를 호출하면 두 번째 자식을 시작할 때 `{error, {already_started, Pid}}`가 반환된다. 동적 워커는 이름을 등록하지 않거나 레지스트리(또는 ETS)로 PID를 매핑하자.

---

## 요약

- `supervisor`는 `init/1`에서 `SupFlags`와 `ChildSpecs`를 반환하여 프로세스 감독을 선언적으로 구성한다.
- 재시작 전략은 독립 워커에 `one_for_one`, 강결합 집합에 `one_for_all`, 의존성 체인에 `rest_for_one`, 대량 동적 워커에 `simple_one_for_one`을 사용한다.
- `intensity`와 `period`는 무한 재시작 루프를 차단하고 장애를 상위 감독자로 에스컬레이션한다.
- `type => supervisor` 자식은 반드시 `shutdown => infinity`로 설정해 하위 트리의 안전한 정리를 보장한다.
- OTP 24+의 `auto_shutdown`과 `significant` 옵션을 사용하면 일회성 하위 감독 트리를 자동으로 정리할 수 있다.
- 에러 커널 원칙과 장애 격리 경계를 기준으로 계층적 감독 트리를 설계한다.

## 연습문제

1. `config_store`, `db_conn`, `api_worker` 세 개의 간단한 `gen_server`를 만들고 `rest_for_one` 전략의 감독자 아래에 배치하라. `db_conn`을 강제로 종료시켰을 때 세 프로세스의 PID가 어떻게 변하는지 확인하라.
2. 위 `job_worker_sup`을 `restart => transient`로 변경한 뒤, `normal` 종료와 비정상 종료(`boom`)의 차이를 `supervisor:which_children/1`로 관찰하라.
3. `intensity => 2, period => 5`인 하위 감독자(`child_sup`)를 상위 감독자(`root_sup`) 아래에 두고, 하위 워커를 5초 안에 3번 이상 크래시시켜 에스컬레이션이 일어나는 과정을 로그로 확인하라.
4. `auto_shutdown => any_significant`를 사용하는 세션 감독자를 작성하여, 리더 워커가 정상 종료되면 동반되는 보조 워커와 감독자 자체가 모두 종료되는 것을 검증하라.

---

[◀ 이전: 11장. gen_statem과 gen_event](ch11-gen_statem과gen_event.md) | [📖 목차](00-목차.md) | [다음: 13장. Application과 Release, rebar3 ▶](ch13-Application과Release_rebar3.md)
