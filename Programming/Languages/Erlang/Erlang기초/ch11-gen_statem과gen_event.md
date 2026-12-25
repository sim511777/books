# 11장. gen_statem과 gen_event

[◀ 이전: 10장. OTP 개요와 gen_server](ch10-OTP개요와gen_server.md) | [📖 목차](00-목차.md) | [다음: 12장. Supervisor와 감독 트리 설계 ▶](ch12-Supervisor와감독트리설계.md)

---

## 이 장에서 배우는 것

- `gen_server` 대신 **`gen_statem`**을 선택해야 하는 상황과 장점
- `gen_statem`의 두 가지 콜백 모드(`state_functions` vs `handle_event_function`)와 `state_enter`
- 전환 액션(`reply`, `state_timeout`, `event_timeout`, `postpone`, `next_event`) 활용법
- **`gen_event`**의 이벤트 관리자-핸들러 구조와 주요 API(`notify`, `sync_notify`, `add_sup_handler`)
- 현대 Erlang에서 `gen_event`와 `pg`(OTP 23+) 중 무엇을 선택할지에 대한 실무 기준

---

## 11.1 왜 `gen_server`만으로는 부족한가

`gen_server`로 주문 시스템, 네트워크 프로토콜, 인증 흐름을 만들다 보면 `State` 레코드 안에 `status = pending | paid | shipped | cancelled` 같은 필드가 생기고, `handle_call`과 `handle_cast`마다 거대한 중첩 `case`문이 늘어난다.

- 특정 상태에서 오면 안 되는 이벤트가 실수로 처리된다.
- 상태가 바뀔 때마다 타이머를 취소하고 새로 거는 코드가 흩어진다.
- 상태 전이 규칙을 코드만 보고 한눈에 파악하기 어렵다.

**`gen_statem`**(구 `gen_fsm`의 현대적 대체재, OTP 19+)은 이런 문제를 정면으로 해결한다. **상태(State)**와 **데이터(Data)**를 명시적으로 분리하고, 타이머·연기(Postpone)·내부 이벤트 발생까지 선언적인 **액션(Action)**으로 제공한다.

---

## 11.2 `gen_statem` 핵심 개념

### 콜백 모드 (`callback_mode/0`)

`gen_statem`은 반드시 `callback_mode/0`을 구현해 두 가지 스타일 중 하나를 선택한다.

| 콜백 모드 | 특징 | 적합한 경우 |
| :--- | :--- | :--- |
| **`state_functions`** | 상태 이름이 곧 함수 이름 (`idle/3`, `open/3`, ...) | 상태가 아톰(atom)이고 개수가 명확한 표준 FSM |
| **`handle_event_function`** | 모든 이벤트를 `handle_event(EventType, EventContent, State, Data)` 하나로 처리 | 복합 상태(예: `{connected, AuthLevel}`)나 상태 공통 로직이 많을 때 |

추가로 **`state_enter`**를 리스트에 포함하면(예: `[state_functions, state_enter]`), 새로운 상태에 **진입하는 순간** `enter` 이벤트가 자동으로 호출된다. 상태 진입 시 타이머를 걸거나 로그를 남기기에 매우 깔끔하다.

### 이벤트 타입 (`EventType`)

각 상태 함수는 `(EventType, EventContent, Data)` 세 개의 인자를 받는다.

- `{call, From}`: `gen_statem:call/2,3` 동기 호출
- `cast`: `gen_statem:cast/2` 비동기 호출
- `info`: `!`로 들어온 일반 메시지
- `state_timeout`: 현재 상태 전용 타이머 만료 (다른 상태로 전이되면 **자동 취소!**)
- `event_timeout`: 아무 이벤트도 오지 않았을 때 만료
- `{timeout, Name}`: 이름을 지정한 범용 타이머 만료
- `internal`: `{next_event, internal, Msg}`로 스스로 발생시킨 내부 이벤트

### 주요 반환값과 액션(Action)

```erlang
{next_state, NewState, NewData}
{next_state, NewState, NewData, Actions}
{keep_state, NewData, Actions}
keep_state_and_data
{keep_state_and_data, Actions}
{stop, Reason, Data}
```

자주 쓰이는 액션:
- `{reply, From, Reply}`: 동기 호출(`{call, From}`)에 응답
- `{state_timeout, TimeMs, EventContent}`: 현재 상태가 유지되는 동안만 유효한 타이머 설정
- `postpone`: 지금 처리할 수 없는 이벤트를 **보관했다가 다음 상태로 전이할 때 자동 재전달**
- `{next_event, internal, EventContent}`: 외부 메시지보다 먼저 처리할 내부 이벤트 삽입

---

## 11.3 실전 예제: 스마트 도어락 (`door_lock.erl`)

비밀번호를 입력하면 문이 열리고, 3초간 아무 입력이 없으면 자동으로 잠기며, 3회 연속 틀리면 5초간 잠금(lockout) 상태로 들어가는 도어락 상태 머신을 구현해 보자.

```mermaid
stateDiagram-v2
    [*] --> locked
    locked --> open : 올바른 비밀번호
    locked --> locked : 오답 (실패 < 3)
    locked --> lockout : 오답 (실패 >= 3)
    open --> locked : lock 요청 / state_timeout (3초)
    lockout --> locked : state_timeout (5초)
```

```erlang
%%% file: door_lock.erl
-module(door_lock).
-behaviour(gen_statem).

%% 공개 API
-export([start_link/1, enter/2, lock/1, status/1, stop/1]).

%% gen_statem 콜백
-export([callback_mode/0, init/1, locked/3, open/3, lockout/3]).

-define(OPEN_TIMEOUT_MS, 3000).
-define(LOCKOUT_TIMEOUT_MS, 5000).
-define(MAX_ATTEMPTS, 3).

-record(data, {
    code     :: binary(),
    attempts = 0 :: non_neg_integer()
}).

%% ===== 공개 API =====

start_link(Code) when is_binary(Code) ->
    gen_statem:start_link(?MODULE, Code, []).

enter(Pid, Code) when is_binary(Code) ->
    gen_statem:call(Pid, {enter, Code}).

lock(Pid) ->
    gen_statem:call(Pid, lock).

status(Pid) ->
    gen_statem:call(Pid, status).

stop(Pid) ->
    gen_statem:stop(Pid).

%% ===== gen_statem 콜백 =====

callback_mode() ->
    [state_functions, state_enter].

init(Code) ->
    {ok, locked, #data{code = Code}}.

%% --- 상태: locked ---
locked(enter, _OldState, _Data) ->
    io:format("[door_lock] 상태 -> locked~n"),
    keep_state_and_data;

locked({call, From}, {enter, Code}, #data{code = Code} = Data) ->
    {next_state, open, Data#data{attempts = 0},
     [{reply, From, {ok, unlocked}}]};

locked({call, From}, {enter, _Wrong}, #data{attempts = N} = Data) ->
    NewN = N + 1,
    if
        NewN >= ?MAX_ATTEMPTS ->
            {next_state, lockout, Data#data{attempts = 0},
             [{reply, From, {error, locked_out}}]};
        true ->
            {keep_state, Data#data{attempts = NewN},
             [{reply, From, {error, {wrong_code, ?MAX_ATTEMPTS - NewN}}}]}
    end;

locked({call, From}, lock, _Data) ->
    {keep_state_and_data, [{reply, From, {ok, already_locked}}]};

locked({call, From}, status, _Data) ->
    {keep_state_and_data, [{reply, From, locked}]}.

%% --- 상태: open ---
open(enter, _OldState, _Data) ->
    io:format("[door_lock] 상태 -> open (~pms 후 자동 잠금)~n", [?OPEN_TIMEOUT_MS]),
    {keep_state_and_data, [{state_timeout, ?OPEN_TIMEOUT_MS, auto_lock}]};

open(state_timeout, auto_lock, Data) ->
    io:format("[door_lock] 자동 잠금 시간 초과~n"),
    {next_state, locked, Data};

open({call, From}, lock, Data) ->
    {next_state, locked, Data, [{reply, From, {ok, locked}}]};

open({call, From}, {enter, _}, _Data) ->
    {keep_state_and_data, [{reply, From, {ok, already_open}}]};

open({call, From}, status, _Data) ->
    {keep_state_and_data, [{reply, From, open}]}.

%% --- 상태: lockout ---
lockout(enter, _OldState, _Data) ->
    io:format("[door_lock] 상태 -> lockout (~pms 대기)~n", [?LOCKOUT_TIMEOUT_MS]),
    {keep_state_and_data, [{state_timeout, ?LOCKOUT_TIMEOUT_MS, release}]};

lockout(state_timeout, release, Data) ->
    {next_state, locked, Data};

lockout({call, From}, {enter, _}, _Data) ->
    {keep_state_and_data, [{reply, From, {error, locked_out}}]};

lockout({call, From}, lock, _Data) ->
    {keep_state_and_data, [{reply, From, {error, locked_out}}]};

lockout({call, From}, status, _Data) ->
    {keep_state_and_data, [{reply, From, lockout}]}.
```

실행 결과:

```erlang
1> c(door_lock).
{ok,door_lock}
2> {ok, Lock} = door_lock:start_link(<<"1234">>).
[door_lock] 상태 -> locked
{ok,<0.92.0>}
3> door_lock:enter(Lock, <<"0000">>).
{error,{wrong_code,2}}
4> door_lock:enter(Lock, <<"1234">>).
[door_lock] 상태 -> open (3000ms 후 자동 잠금)
{ok,unlocked}
5> door_lock:lock(Lock).
[door_lock] 상태 -> locked
{ok,locked}
```

수동으로 `door_lock:lock(Lock)`을 호출해 `locked`로 전이되면, `open` 상태에서 걸어 두었던 `state_timeout` 타이머를 **개발자가 직접 취소할 필요가 없다.** `gen_statem`이 자동으로 취소해 준다.

> [!TIP]
> **`postpone`의 위력**: 예를 들어 TCP 소켓이 `connecting` 상태일 때 들어온 `{send, Data}` 요청을 거절하는 대신 `{keep_state_and_data, [postpone]}`을 반환하면, 연결이 완료되어 `connected` 상태로 전이되는 즉시 그 `{send, Data}`가 자동으로 다시 배달되어 처리된다.

---

## 11.4 `gen_event`: 이벤트 관리자와 핸들러

**`gen_event`**는 하나의 이벤트 관리자(Event Manager) 프로세스에 **여러 개의 핸들러(Handler)**를 동적으로 붙이고 뗄 수 있는 발행-구독(Pub/Sub) 패턴 Behaviour다. OTP의 구 로거(`error_logger`)나 알림 파이프라인에서 오랫동안 사용되어 왔다.

```mermaid
flowchart LR
    P["Producer"] -->|"notify(Event)"| EM["gen_event Manager"]
    EM --> H1["Handler 1 (Console)"]
    EM --> H2["Handler 2 (File)"]
    EM --> H3["Handler 3 (Metrics)"]
```

중요한 특징은 **모든 핸들러가 이벤트 관리자 프로세스 하나 안에서 순차 실행된다**는 점이다. 별도 프로세스가 여러 개 뜨는 것이 아니다!

### 간단한 감사 로그 핸들러 (`audit_handler.erl`)

```erlang
%%% file: audit_handler.erl
-module(audit_handler).
-behaviour(gen_event).

-export([init/1, handle_event/2, handle_call/2, handle_info/2, terminate/2]).

init(Prefix) ->
    {ok, #{prefix => Prefix, count => 0}}.

handle_event({audit, User, Action}, #{prefix := Prefix, count := C} = State) ->
    io:format("[~s] #~p user=~p action=~p~n", [Prefix, C + 1, User, Action]),
    {ok, State#{count => C + 1}};

handle_event(_Other, State) ->
    {ok, State}.

handle_call(get_count, #{count := C} = State) ->
    {ok, C, State}.

handle_info(_Info, State) ->
    {ok, State}.

terminate(_Reason, _State) ->
    ok.
```

`erl` 셸에서 실행해 보자.

```erlang
1> c(audit_handler).
{ok,audit_handler}
2> {ok, Mgr} = gen_event:start_link().
{ok,<0.95.0>}
3> gen_event:add_handler(Mgr, audit_handler, "AUTH").
ok
4> gen_event:notify(Mgr, {audit, alice, login}).
[AUTH] #1 user=alice action=login
ok
5> gen_event:sync_notify(Mgr, {audit, bob, logout}).
[AUTH] #2 user=bob action=logout
ok
6> gen_event:call(Mgr, audit_handler, get_count).
2
7> gen_event:which_handlers(Mgr).
[audit_handler]
```

> [!WARNING]
> **핸들러 하나가 예외를 일으키면** 그 핸들러는 조용히 제거(remove)되고 나머지 핸들러는 계속 실행된다. 핸들러가 제거되었을 때 감시하는 프로세스가 알림을 받고 싶다면 `add_handler/3` 대신 **`gen_event:add_sup_handler/3`**를 사용하라. (감시 프로세스가 `{'gen_event_EXIT', Handler, Reason}` 메시지를 받는다.)

---

## 11.5 `gen_event` vs `pg` (현대 Erlang의 선택)

실무에서 `gen_event`는 다음과 같은 한계가 있다.
- 모든 핸들러가 **단일 프로세스**에서 실행되므로, 한 핸들러가 느려지면 전체 이벤트 처리가 막힌다.
- 한 핸들러의 크래시가 다른 핸들러의 상태와는 격리되지만, 감독 트리(Supervisor)에 개별 핸들러를 편입시키기 까다롭다.

그래서 현대 Erlang/OTP 23+에서는 목적에 따라 도구를 구분해 쓴다.

| 상황 | 권장 도구 |
| :--- | :--- |
| 여러 독립 프로세스(워커, WebSocket 세션 등)에 이벤트 브로드캐스트 | **`pg`** (Process Groups, 분산 클러스터 기본 지원) |
| 단일 프로세스 안에서 동기/저비용으로 플러그인 핸들러 교체(`swap_handler`) | **`gen_event`** |
| 복잡한 비동기 상태 머신 / 프로토콜 구현 | **`gen_statem`** |
| 일반적인 상태 기반 서버 | **`gen_server`** |

---

## 요약

- **`gen_statem`**은 **상태(State)**와 **데이터(Data)**를 분리해 복잡한 상태 전이, 프로토콜, 타임아웃 로직을 깔끔하게 모델링한다.
- `callback_mode()`로 `state_functions` 또는 `handle_event_function`을 선택하며, `state_enter`를 결합하면 상태 진입 훅을 선언적으로 작성할 수 있다.
- `state_timeout`은 다른 상태로 전이하면 자동 취소되며, `postpone`은 현재 상태에서 처리할 수 없는 이벤트를 다음 상태로 자동 이월한다.
- **`gen_event`**는 단일 관리자 프로세스 내에서 동적으로 핸들러를 추가/제거/교체할 때 유용하지만, 분산 환경이나 병렬 브로드캐스트가 필요하다면 OTP 표준 **`pg`** 모듈을 우선 고려한다.

---

## 연습문제

1. **신호등 상태 머신**: `green` → `yellow` → `red` → `green`으로 순환하는 `traffic_light.erl`을 `gen_statem`과 `state_timeout`으로 구현하라. `emergency` 이벤트가 들어오면 즉시 `red`로 전이하고 `resume` 시 다시 순환해야 한다.
2. **`postpone` 실험**: `door_lock.erl`을 수정해 `lockout` 상태에서 `status` 외의 `{enter, Code}` 요청이 들어오면 거절하지 말고 `postpone`으로 보류했다가 `locked` 상태로 돌아오는 순간 자동으로 재검사되도록 만들어 보자.
3. **`handle_event_function` 변환**: 본문의 `door_lock.erl`을 `callback_mode() -> handle_event_function` 스타일로 다시 작성해 `state_functions`와 가독성을 비교해 보자.
4. **다중 `gen_event` 핸들러**: 같은 이벤트 관리자 `Mgr`에 `audit_handler`를 서로 다른 ID(`{audit_handler, auth}`, `{audit_handler, billing}`)로 두 개 등록하고 이벤트를 전송해 독립적으로 동작하는지 확인하라.

---

[◀ 이전: 10장. OTP 개요와 gen_server](ch10-OTP개요와gen_server.md) | [📖 목차](00-목차.md) | [다음: 12장. Supervisor와 감독 트리 설계 ▶](ch12-Supervisor와감독트리설계.md)
