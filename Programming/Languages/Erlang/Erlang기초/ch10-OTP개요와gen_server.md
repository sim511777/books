# 10장. OTP 개요와 gen_server

[◀ 이전: 9장. 링크와 모니터: 프로세스 감독 기초](ch09-링크와모니터_프로세스감독기초.md) | [📖 목차](00-목차.md) | [다음: 11장. gen_statem과 gen_event ▶](ch11-gen_statem과gen_event.md)

---

## 이 장에서 배우는 것

- OTP(Open Telecom Platform)가 무엇이며 왜 모든 실무 Erlang 프로젝트의 표준인지 이해
- **Behaviour(행동)** 패턴의 원리: 일반화된 동시성 엔진 + 사용자 콜백 모듈
- `gen_server`의 전체 수명주기와 6가지 핵심 콜백(`init`, `handle_call`, `handle_cast`, `handle_info`, `handle_continue`, `terminate`, `code_change`)
- 동기(`call`), 비동기(`cast`), 비표준 메시지(`handle_info`), 지연 초기화(`handle_continue`)의 올바른 사용법
- 실전 **속도 제한기(Rate Limiter)** 또는 **캐시 서버**를 `gen_server`로 구현하기

---

## 10.1 OTP란 무엇인가

**OTP(Open Telecom Platform)**는 원래 Ericsson에서 통신 장비를 만들기 위해 개발한 **미들웨어, 라이브러리, 설계 패턴의 집합**이다. 이름이 통신 플랫폼이라고 해서 통신에만 쓰이는 것은 아니다. 오늘날에는 웹 서버, 메시징 브로커(RabbitMQ), 데이터베이스(CouchDB, Riak), 게임 서버 등 거의 모든 Erlang/Elixir 시스템의 기반 프레임워크다.

8~9장에서 우리는 `spawn_link`, `receive`, `make_ref`, `monitor`, `demonitor`를 직접 조합해 서버 프로세스를 만들었다. 하지만 매번 그렇게 짜다 보면 다음과 같은 실수가 반복된다.
- 타임아웃과 늦은 응답 처리 누락
- 서버 종료 시 `DOWN` 메시지 감시 누락
- 핫 코드 리로드, 디버깅(`sys:get_state/1`), 감독 트리(Supervisor) 연동 불가
- 프로세스 시작 완료 전 호출이 들어오는 경쟁 상태(Race Condition)

OTP는 이 **반복되는 동시성 배관(Boilerplate)**을 검증된 **Behaviour(행동)** 모듈로 추상화해 두고, 개발자는 오직 **비즈니스 로직(Callback)**만 작성하게 해 준다.

### 핵심 OTP Behaviour 한눈에 보기

| Behaviour | 역할 | 다루는 장 |
| :--- | :--- | :--- |
| **`gen_server`** | 상태 유지, 요청-응답 처리하는 일반 클라이언트-서버 프로세스 | 10장 (이번 장) |
| **`gen_statem`** | 명확한 상태 전이를 갖는 유한 상태 머신(FSM) | 11장 |
| **`gen_event`** | 이벤트 관리자 및 다중 핸들러 플러그인 구조 | 11장 |
| **`supervisor`** | 자식 프로세스의 생명주기와 장애 복구를 관리하는 감독자 | 12장 |
| **`application`** | 여러 감독자/프로세스를 묶어 배포·시작·중지하는 단위 | 13장 |

---

## 10.2 `gen_server`의 아키텍처와 흐름

`gen_server`는 **제네릭 루프(OTP 내부)**와 **콜백 모듈(개발자 작성)** 두 부분으로 나뉜다.

```mermaid
sequenceDiagram
    participant C as Client Process
    participant G as gen_server Loop (OTP)
    participant M as Callback Module (개발자)

    C->>G: start_link(Args)
    G->>M: init(Args)
    M-->>G: {ok, State}
    G-->>C: {ok, Pid}

    C->>G: call(Pid, Req) [동기]
    G->>M: handle_call(Req, From, State)
    M-->>G: {reply, Reply, NewState}
    G-->>C: Reply

    C->>G: cast(Pid, Msg) [비동기]
    G->>M: handle_cast(Msg, State)
    M-->>G: {noreply, NewState}

    Note over G: 타이머/외부 메시지 도착
    G->>M: handle_info(Info, State)
    M-->>G: {noreply, NewState}
```

### `gen_server` 콜백 함수 요약

| 콜백 함수 | 호출 시점 | 대표적인 반환값 |
| :--- | :--- | :--- |
| `init(Args)` | 서버 시작 시 1회 (부모 프로세스를 블로킹함) | `{ok, State}`, `{ok, State, {continue, Term}}`, `{stop, Reason}`, `ignore` |
| `handle_continue(Cont, State)` | `init`이나 다른 콜백 직후, 외부 메시지 처리 전 | `{noreply, NewState}`, `{stop, Reason, NewState}` |
| `handle_call(Req, From, State)` | `gen_server:call/2,3` 수신 시 (동기) | `{reply, Reply, NewState}`, `{noreply, NewState}`, `{stop, Reason, Reply, NewState}` |
| `handle_cast(Msg, State)` | `gen_server:cast/2` 수신 시 (비동기) | `{noreply, NewState}`, `{stop, Reason, NewState}` |
| `handle_info(Info, State)` | `!`로 보낸 일반 메시지, 타이머, `EXIT`/`DOWN` 수신 시 | `{noreply, NewState}`, `{stop, Reason, NewState}` |
| `terminate(Reason, State)` | 서버가 종료되기 직전 정리(Cleanup) 시 | 무시됨 (`ok`) |
| `code_change(OldVsn, State, Extra)` | 핫 코드 리로드 시 상태 마이그레이션 | `{ok, NewState}` |

> [!NOTE]
> Erlang/OTP 21+부터 `terminate/2`와 `code_change/3`는 선택적(Optional) 콜백이지만, 정리 로직이나 리로드 대비가 필요할 때 구현해 두는 습관이 좋다. 또한 `init/1`에서 `process_flag(trap_exit, true)`를 설정하지 않으면 **감독자가 `shutdown`할 때도 `terminate/2`가 호출되지 않을 수 있음**에 유의하자.

---

## 10.3 실전 예제: TTL 캐시 서버 (`ttl_cache.erl`)

8장에서 직접 구현했던 키-값 저장소를 현대적인 **OTP 27 `gen_server`**로 다시 작성해 보자. 만료 시간(TTL)과 주기적 청소 타이머까지 포함한다.

```erlang
%%% file: ttl_cache.erl
-module(ttl_cache).
-behaviour(gen_server).

%% 공개 API
-export([start_link/0, start_link/1, put/3, put/4, get/2, delete/2, stats/1, stop/1]).

%% gen_server 콜백
-export([init/1, handle_continue/2, handle_call/3, handle_cast/2,
         handle_info/2, terminate/2]).

-define(DEFAULT_CLEANUP_MS, 5000).

-record(state, {
    entries = #{} :: #{term() => {term(), integer() | infinity}},
    hits    = 0   :: non_neg_integer(),
    misses  = 0   :: non_neg_integer(),
    cleanup_ms    :: pos_integer()
}).

%% ===================================================================
%% 공개 API (클라이언트 프로세스에서 실행)
%% ===================================================================

start_link() ->
    start_link(#{}).

start_link(Opts) when is_map(Opts) ->
    gen_server:start_link(?MODULE, Opts, []).

put(Pid, Key, Value) ->
    put(Pid, Key, Value, infinity).

put(Pid, Key, Value, TtlMs) ->
    gen_server:call(Pid, {put, Key, Value, TtlMs}).

get(Pid, Key) ->
    gen_server:call(Pid, {get, Key}).

%% 삭제는 응답을 기다릴 필요가 없을 때 cast로 보낼 수도 있다(예시)
delete(Pid, Key) ->
    gen_server:cast(Pid, {delete, Key}).

stats(Pid) ->
    gen_server:call(Pid, stats).

stop(Pid) ->
    gen_server:stop(Pid).

%% ===================================================================
%% gen_server 콜백 (서버 프로세스에서 실행)
%% ===================================================================

init(Opts) ->
    CleanupMs = maps:get(cleanup_ms, Opts, ?DEFAULT_CLEANUP_MS),
    State = #state{cleanup_ms = CleanupMs},
    %% 무거운 초기화나 첫 타이머 예약은 handle_continue로 넘겨
    %% start_link/1의 블로킹 시간을 최소화한다.
    {ok, State, {continue, schedule_cleanup}}.

handle_continue(schedule_cleanup, #state{cleanup_ms = Ms} = State) ->
    erlang:send_after(Ms, self(), cleanup_expired),
    {noreply, State}.

handle_call({put, Key, Value, TtlMs}, _From, #state{entries = Entries} = State) ->
    ExpireAt = case TtlMs of
        infinity -> infinity;
        Ms when is_integer(Ms), Ms > 0 ->
            erlang:monotonic_time(millisecond) + Ms
    end,
    {reply, ok, State#state{entries = Entries#{Key => {Value, ExpireAt}}}};

handle_call({get, Key}, _From, #state{entries = Entries, hits = H, misses = M} = State) ->
    Now = erlang:monotonic_time(millisecond),
    case maps:find(Key, Entries) of
        {ok, {Value, ExpireAt}} when ExpireAt =:= infinity; ExpireAt > Now ->
            {reply, {ok, Value}, State#state{hits = H + 1}};
        {ok, _Expired} ->
            NewEntries = maps:remove(Key, Entries),
            {reply, {error, not_found},
             State#state{entries = NewEntries, misses = M + 1}};
        error ->
            {reply, {error, not_found}, State#state{misses = M + 1}}
    end;

handle_call(stats, _From, #state{entries = Entries, hits = H, misses = M} = State) ->
    Reply = #{size => maps:size(Entries), hits => H, misses => M},
    {reply, Reply, State};

handle_call(_Unknown, _From, State) ->
    {reply, {error, unknown_request}, State}.

handle_cast({delete, Key}, #state{entries = Entries} = State) ->
    {noreply, State#state{entries = maps:remove(Key, Entries)}};

handle_cast(_Unknown, State) ->
    {noreply, State}.

handle_info(cleanup_expired, #state{entries = Entries, cleanup_ms = Ms} = State) ->
    Now = erlang:monotonic_time(millisecond),
    Active = maps:filter(
        fun(_K, {_V, ExpireAt}) ->
            ExpireAt =:= infinity orelse ExpireAt > Now
        end,
        Entries
    ),
    erlang:send_after(Ms, self(), cleanup_expired),
    {noreply, State#state{entries = Active}};

handle_info(_Unknown, State) ->
    {noreply, State}.

terminate(Reason, #state{entries = Entries}) ->
    io:format("[ttl_cache] 종료됨 (reason=~p, 남은 키=~p)~n",
              [Reason, maps:size(Entries)]),
    ok.
```

컴파일 후 실행해 보자.

```erlang
1> c(ttl_cache).
{ok,ttl_cache}
2> {ok, Cache} = ttl_cache:start_link(#{cleanup_ms => 1000}).
{ok,<0.92.0>}
3> ttl_cache:put(Cache, session_1, <<"tok_abc">>, 500).
ok
4> ttl_cache:get(Cache, session_1).
{ok,<<"tok_abc">>}
5> timer:sleep(600).
ok
6> ttl_cache:get(Cache, session_1).
{error,not_found}
7> ttl_cache:stats(Cache).
#{hits => 1,misses => 1,size => 0}
8> ttl_cache:stop(Cache).
[ttl_cache] 종료됨 (reason=normal, 남은 키=0)
ok
```

---

## 10.4 `call` vs `cast`: 언제 무엇을 써야 하는가

초보자가 흔히 저지르는 실수는 "성능을 위해 일단 `cast`를 쓰자"고 결정하는 것이다. 하지만 무분별한 `cast`는 심각한 장애로 이어진다.

| 기준 | `gen_server:call` (동기) | `gen_server:cast` (비동기) |
| :--- | :--- | :--- |
| **백프레셔(Backpressure)** | 있음 (서버가 바쁘면 클라이언트도 자연스레 속도 조절) | **없음** (서버 메일박스가 무한히 쌓여 OOM 유발) |
| **에러 인지** | 타임아웃 또는 서버 크래시 즉시 감지 | 상대가 받았는지조차 알 수 없음 |
| **적합한 상황** | 대부분의 상태 변경 및 조회 | 정말로 유실되어도 괜찮고, 클라이언트를 절대 막으면 안 되는 알림/로그 |

> [!TIP]
> **기본 원칙은 `call`이다.** `gen_server:call/3`의 기본 타임아웃은 **5,000ms(5초)**다. 지연이 발생할 수 있는 외부 호출이 있다면 `handle_call` 안에서 오래 블로킹하지 말고, 별도 워커 프로세스에게 위임한 뒤 `{noreply, State}`를 반환하고 작업 완료 시 **`gen_server:reply(From, Result)`**로 나중에 응답하는 패턴을 사용하자.

### 비동기 호출을 위한 `gen_server:send_request/2` (OTP 23+)

클라이언트가 여러 `gen_server`에 동시에 요청을 보내고 응답을 모으고 싶을 때는 `send_request/2`와 `wait_response/2`를 사용할 수 있다.

```erlang
ReqId1 = gen_server:send_request(Cache1, {get, Key}),
ReqId2 = gen_server:send_request(Cache2, {get, Key}),
Resp1 = gen_server:wait_response(ReqId1, 1000),
Resp2 = gen_server:wait_response(ReqId2, 1000).
```

---

## 10.5 `gen_server` 디버깅과 `sys` 모듈

OTP `gen_server`를 사용하면 공짜로 얻는 가장 큰 혜택 중 하나가 **`sys` 모듈** 연동이다. 실행 중인 운영 서버를 멈추지 않고도 상태를 확인하거나 메시지 추적(Trace)을 켤 수 있다.

```erlang
%% 현재 서버의 State 레코드 들여다보기
sys:get_state(Cache).

%% 들어오고 나가는 모든 메시지 실시간 로그 출력
sys:trace(Cache, true).

%% 추적 끄기
sys:trace(Cache, false).
```

> [!WARNING]
> **트래픽이 높은 운영 환경에서 `sys:trace(Pid, true)`를 켜면** 모든 이벤트가 표준 출력으로 쏟아져 성능 저하를 일으킬 수 있다. 디버깅이 끝나면 반드시 `sys:trace(Pid, false)`로 꺼야 한다.

---

## 10.6 병목과 안티 패턴 피하기

1. **단일 `gen_server`를 모든 요청의 통로로 쓰지 않기**: `gen_server`는 단일 프로세스이므로 한 번에 하나의 메시지만 처리한다. 단순 읽기/쓰기 고성능 캐시라면 14장에서 배울 **ETS 테이블**을 결합해 읽기는 클라이언트가 직접 수행하도록 설계한다.
2. **`init/1` 안에서 무거운 I/O 하지 않기**: 감독자는 자식의 `init/1`이 끝날 때까지 다음 자식을 시작하지 않는다. DB 연결, 파일 로드, 원격 RPC는 `{ok, State, {continue, load_data}}`를 통해 **`handle_continue/2`**에서 수행하라.
3. **콜백 모듈과 클라이언트 API의 경계 유지**: 다른 모듈이 절대 `gen_server:call(Pid, {get, K})`처럼 내부 메시지 포맷을 직접 호출하게 두지 말고, 반드시 `ttl_cache:get(Pid, K)` 같은 **공개 API 함수**를 거치게 하자.

---

## 요약

- OTP `gen_server`는 프로세스 루프, 타임아웃, 모니터, `sys` 디버깅, 감독 트리 연동을 추상화한 표준 Behaviour다.
- 동기 요청은 `handle_call/3`, 비동기 요청은 `handle_cast/2`, 그 외 모든 메시지는 `handle_info/2`에서 처리한다.
- **`handle_continue/2`**를 사용하면 `init/1`을 빠르게 끝내고 외부 메시지보다 먼저 후속 초기화를 안전하게 수행할 수 있다.
- 백프레셔와 장애 감지를 위해 **기본은 `call`**, 꼭 필요할 때만 `cast`를 사용한다.
- `gen_server:reply/2`와 `send_request/2`를 활용하면 서버와 클라이언트를 블로킹하지 않으면서 유연한 비동기 패턴을 구현할 수 있다.

---

## 연습문제

1. **토큰 버킷 속도 제한기(`rate_limiter`)**: 초당 최대 `N`개의 요청만 허용하는 `gen_server`를 작성하라. API는 `start_link(MaxPerSec)`, `allow(Pid, ClientId) -> ok | {error, rate_limited}`로 구성한다.
2. **지연 응답 패턴**: `handle_call/3`에서 별도 프로세스를 `spawn`해 1초 후 결과를 계산하고, 그 프로세스가 `gen_server:reply(From, Result)`로 클라이언트에 직접 응답하도록 구현해 보자. (그 1초 동안 다른 `call` 요청이 막히지 않고 즉시 처리됨을 확인하라.)
3. **최대 크기 제한(LRU 또는 FIFO)**: 본문의 `ttl_cache.erl`에 `max_size` 옵션을 추가해 캐시 크기가 가득 차면 새 키를 넣을 때 가장 오래된 키를 제거하도록 확장하라.
4. **`sys:get_state/1` 실습**: 실행 중인 `ttl_cache` 프로세스에 데이터를 몇 개 넣고 `sys:get_state(Pid)`와 `sys:get_status(Pid)`의 출력을 비교해 보자.

---

[◀ 이전: 9장. 링크와 모니터: 프로세스 감독 기초](ch09-링크와모니터_프로세스감독기초.md) | [📖 목차](00-목차.md) | [다음: 11장. gen_statem과 gen_event ▶](ch11-gen_statem과gen_event.md)
