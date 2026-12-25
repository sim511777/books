# 14장. ETS, DETS와 Mnesia 저장소

[◀ 이전: 13장. Application과 Release, rebar3](ch13-Application과Release_rebar3.md) | [📖 목차](00-목차.md) | [다음: 15장. 분산 Erlang과 클러스터 통신 ▶](ch15-분산Erlang과클러스터통신.md)

---

`gen_server`의 상태(map, record 등)만으로도 많은 데이터를 관리할 수 있지만, 단일 프로세스는 한 번에 하나의 메시지만 처리한다. 수만 명의 프로세스가 동시에 세션 캐시를 읽거나 조회 빈도가 높은 라우팅 테이블을 공유해야 한다면, 단일 `gen_server`는 곧 병목이 된다.

Erlang/OTP는 이 문제를 해결하기 위해 세 가지 내장 저장소를 제공한다.

1. **ETS (Erlang Term Storage)**: BEAM 프로세스 힙 바깥(off-heap)에 존재하는 초고속 인메모리 튜플 테이블
2. **DETS (Disk-based ETS)**: ETS와 유사한 API를 제공하며 단일 디스크 파일에 영속화하는 저장소
3. **Mnesia**: ETS와 DETS 위에 구축된 분산 실시간 DBMS(트랜잭션, 스키마, 복제 지원)

---

## 14.1 네 가지 상태 저장 방식 비교

| 특성 | 프로세스 상태 (`gen_server`) | ETS | DETS | Mnesia |
| --- | --- | --- | --- | --- |
| 저장 위치 | 프로세스 힙 (메모리) | off-heap 메모리 | 디스크 파일 | 메모리/디스크/혼합 |
| GC 영향 | 있음 (데이터가 클수록 부담) | 없음 (복사 비용만 발생) | 없음 | 없음 (`ram_copies` 포함) |
| 동시 읽기 성능 | 단일 프로세스 직렬 처리 | 매우 높음 (`read_concurrency`) | 낮음 | 높음 (dirty read 시 ETS급) |
| 영속성 | 없음 | 없음 | 있음 | 선택 가능 (`disc_copies`) |
| 분산 복제 | 직접 구현 필요 | 없음 (로컬 노드 전용) | 없음 (로컬 노드 전용) | 기본 지원 |
| 트랜잭션 | 메시지 단위 원자성 | 단일 키 연산만 원자적 | 단일 키 연산만 원자적 | 다중 테이블 ACID 트랜잭션 |
| 용량/제한 | 가용 RAM | 가용 RAM | 파일당 약 2GB | RAM 또는 파일 한도 |

---

## 14.2 ETS (Erlang Term Storage)

ETS 테이블은 **튜플**을 저장하며, 기본적으로 첫 번째 요소(인덱스 1)가 키(Key)가 된다(`{keypos, Pos}`로 변경 가능).

### 테이블 타입 4가지

- `set` (기본값): 키가 중복될 수 없다. 같은 키를 삽입하면 기존 튜플을 덮어쓴다.
- `ordered_set`: 키가 중복될 수 없으며, **Erlang term 순서로 정렬**된다. 키 비교 시 `1`과 `1.0`을 동일하게(`==`) 취급한다.
- `bag`: 같은 키에 여러 튜플을 저장할 수 있지만, **완전히 동일한 튜플**은 중복 저장되지 않는다.
- `duplicate_bag`: 완전히 동일한 튜플도 여러 번 저장할 수 있다.

### 접근 권한 3가지

- `protected` (기본값): 소유자(owner) 프로세스만 쓰기 가능하고, 모든 프로세스가 읽을 수 있다.
- `public`: 모든 프로세스가 읽고 쓸 수 있다.
- `private`: 소유자 프로세스만 읽고 쓸 수 있다.

### 실무 핵심 옵션

```erlang
ets:new(session_cache, [
    set,
    public,
    named_table,
    {read_concurrency, true},
    {write_concurrency, auto}
]).
```

- `named_table`: 테이블 참조(ref) 대신 아톰 이름(`session_cache`)으로 어디서든 접근할 수 있게 한다.
- `{read_concurrency, true}`: 읽기 위주 워크로드에서 내부 락 경합을 크게 줄여준다.
- `{write_concurrency, true | auto}`: 다수의 프로세스가 동시에 서로 다른 키에 쓸 때 성능을 높인다. OTP 22+에서는 `auto`가 쓰기 패턴에 따라 동적으로 파티셔닝한다.
- `{decentralized_counters, true}`: `update_counter`나 삽입/삭제 빈도가 극도로 높은 `ordered_set` 등에서 카운터 경합을 줄인다.

### 기본 CRUD와 원자적 카운터

`erl` 셸에서 바로 실행해 보자.

```erlang
1> T = ets:new(users, [set, public, named_table]).
users
2> ets:insert(users, {101, <<"kim">>, active}).
true
3> ets:insert_new(users, {101, <<"lee">>, inactive}).
false
4> ets:lookup(users, 101).
[{101,<<"kim">>,active}]
5> ets:insert(users, [{102, <<"park">>, active}, {103, <<"choi">>, pending}]).
true
6> ets:delete(users, 103).
true
7> ets:tab2list(users).
[{101,<<"kim">>,active},{102,<<"park">>,active}]
```

원자적 카운터(`update_counter/4`)는 레이트 리미터나 메트릭 집계에서 매우 유용하다.

```erlang
1> ets:new(hits, [set, public, named_table, {write_concurrency, auto}]).
hits
2> ets:update_counter(hits, <<"/api/orders">>, {2, 1}, {<<"/api/orders">>, 0}).
1
3> ets:update_counter(hits, <<"/api/orders">>, {2, 1}, {<<"/api/orders">>, 0}).
2
4> ets:lookup(hits, <<"/api/orders">>).
[{<<"/api/orders">>,2}]
```

### Match Specification과 `ets:select/2`

단순 패턴 매칭은 `ets:match_object/2`로 충분하지만, 가드 조건이나 반환 형태 변환까지 하려면 `ets:select/2`와 Match Specification을 사용한다. 직접 튜플을 손으로 쓰는 것보다 `ms_transform` 헤더의 `ets:fun2ms/1`을 쓰면 훨씬 안전하고 읽기 쉽다.

```erlang
-module(user_query).
-include_lib("stdlib/include/ms_transform.hrl").

-export([active_names/0]).

active_names() ->
    MS = ets:fun2ms(fun({Id, Name, Status}) when Status =:= active ->
        {Id, Name}
    end),
    ets:select(users, MS).
```

> [!TIP]
> `ets:tab2list/1`는 테이블 전체 데이터를 호출자 프로세스의 힙으로 **한꺼번에 복사**한다. 수백만 건의 테이블에 `tab2list/1`을 호출하면 메모리 급증으로 노드가 죽을 수 있다. 대용량 순회는 `ets:select/3`(continuation 기반 청크 조회)나 `ets:foldl/3`을 사용하자.

### 테이블 소유권과 `heir` 패턴 (데이터 보존)

ETS 테이블은 **생성한 프로세스가 종료되면 자동으로 삭제**된다. 만약 테이블에 접근하던 `gen_server`가 크래시하더라도 데이터를 살려두고 싶다면, 상위 감독자 아래의 가벼운 **Table Manager(heir) 프로세스**를 두고 `{heir, HeirPid, HeirData}` 옵션을 설정한다.

```erlang
-module(cache_heir).
-behaviour(gen_server).

-export([start_link/0, claim_table/2]).
-export([init/1, handle_call/3, handle_cast/2, handle_info/2]).

start_link() ->
    gen_server:start_link({local, ?MODULE}, ?MODULE, [], []).

claim_table(TableName, NewOwner) ->
    gen_server:call(?MODULE, {claim, TableName, NewOwner}).

init([]) ->
    {ok, #{tables => #{}}}.

handle_call({claim, TableName, NewOwner}, _From, #{tables := Tables} = State) ->
    case maps:take(TableName, Tables) of
        {Tid, Rest} ->
            ets:give_away(Tid, NewOwner, TableName),
            {reply, {ok, Tid}, State#{tables := Rest}};
        error ->
            Tid = ets:new(TableName, [
                set, public, named_table,
                {read_concurrency, true},
                {heir, self(), TableName}
            ]),
            ets:give_away(Tid, NewOwner, TableName),
            {reply, {ok, Tid}, State}
    end.

handle_cast(_Msg, State) ->
    {noreply, State}.

handle_info({'ETS-TRANSFER', Tid, _FromPid, TableName}, #{tables := Tables} = State) ->
    %% 소유자 워커가 죽어 테이블을 상속받음
    {noreply, State#{tables := Tables#{TableName => Tid}}};
handle_info(_Info, State) ->
    {noreply, State}.
```

이 패턴을 쓰면 워커가 크래시해 재시작하더라도 `cache_heir:claim_table/2`로 기존 ETS 테이블을 그대로 이어받으므로 **캐시 유실이 발생하지 않는다**.

---

## 14.3 DETS (Disk-based ETS)

DETS는 디스크 파일에 튜플을 저장하는 키-값 테이블로, `set`, `bag`, `duplicate_bag` 타입을 지원한다(`ordered_set` 미지원).

```erlang
{ok, Table} = dets:open_file(settings_db, [
    {type, set},
    {file, "data/settings.dets"},
    {auto_save, 60000} %% 60초마다 자동 디스크 동기화
]),
ok = dets:insert(Table, {theme, dark}),
[{theme, dark}] = dets:lookup(Table, theme),
ok = dets:sync(Table),
ok = dets:close(Table).
```

> [!WARNING]
> DETS의 한계를 알고 사용하자.
> 1. 단일 파일 최대 크기는 **2GB**다.
> 2. 정상적으로 `dets:close/1` 하지 않고 노드가 강제 종료되면 다음 오픈 시 복구(repair) 시간이 길어질 수 있다.
> 3. 대용량 영속 데이터베이스가 필요하다면 SQLite(NIF/포트), PostgreSQL, RocksDB 등 전문 DB를 사용하고, DETS는 소규모 설정·메타데이터 보관용으로 한정하는 것이 좋다.

---

## 14.4 Mnesia: 내장 분산 데이터베이스

Mnesia는 ETS의 속도와 DETS의 영속성, 그리고 Erlang의 분산 기능을 결합한 내장 DBMS다. 스키마와 테이블을 정의하고 트랜잭션으로 여러 테이블을 원자적으로 수정할 수 있다.

### 레코드와 스키마 초기화

Mnesia 테이블은 기본적으로 **레코드(Record)** 이름을 테이블 이름으로 사용한다.

```erlang
-record(order, {
    id :: binary(),
    user_id :: pos_integer(),
    amount :: non_neg_integer(),
    status :: pending | paid | cancelled
}).
```

`disc_copies`를 사용하려면 노드를 시작하기 전(또는 `mnesia:start()` 전)에 스키마를 먼저 디스크에 생성해야 한다.

```erlang
-module(order_db).
-export([setup/0, create_order/3, get_order/1, mark_paid/1]).

-record(order, {id, user_id, amount, status}).

setup() ->
    %% 단일 노드 기준 스키마 생성 (이미 존재하면 {error, {_, {already_exists, _}}})
    case mnesia:create_schema([node()]) of
        ok -> ok;
        {error, {_, {already_exists, _}}} -> ok
    end,
    ok = mnesia:start(),
    case mnesia:create_table(order, [
        {attributes, record_info(fields, order)},
        {type, set},
        {disc_copies, [node()]},
        {index, [user_id]}
    ]) of
        {atomic, ok} -> ok;
        {aborted, {already_exists, order}} -> ok
    end,
    ok = mnesia:wait_for_tables([order], 5000).
```

저장 타입 옵션 세 가지:

- `ram_copies`: 메모리(ETS)에만 저장. 가장 빠르지만 노드 재시작 시 데이터 유실.
- `disc_copies`: 메모리(ETS) + 디스크 로그. 읽기는 메모리 속도로 빠르고 쓰기는 영속화된다.
- `disc_only_copies`: 디스크(DETS)에만 저장. 메모리 절약 가능하지만 느리고 2GB 제한이 있다.

### 트랜잭션(ACID) 연산

```erlang
create_order(Id, UserId, Amount) ->
    F = fun() ->
        Record = #order{
            id = Id,
            user_id = UserId,
            amount = Amount,
            status = pending
        },
        mnesia:write(Record),
        Record
    end,
    mnesia:transaction(F).

mark_paid(Id) ->
    F = fun() ->
        case mnesia:read({order, Id}) of
            [Order = #order{status = pending}] ->
                Updated = Order#order{status = paid},
                mnesia:write(Updated),
                {ok, Updated};
            [#order{status = Other}] ->
                {error, {invalid_status, Other}};
            [] ->
                {error, not_found}
        end
    end,
    mnesia:transaction(F).
```

`mnesia:transaction(F)`는 성공 시 `{atomic, Result}`, 실패/중단(`mnesia:abort/1`) 시 `{aborted, Reason}`을 반환한다. 락 충돌로 데드락이 감지되면 Mnesia가 자동으로 함수 `F`를 **재시도**하므로, 트랜잭션 `F` 내부에서는 메시지 전송이나 파일 쓰기 같은 **부작용(side effect)을 절대 넣지 말아야 한다**.

### 빠른 비-트랜잭션 조회 (`dirty_*`)

일관성 보장이 엄격하지 않아도 되는 단순 조회는 트랜잭션 오버헤드를 피해 `dirty_read/1`을 사용할 수 있다.

```erlang
get_order(Id) ->
    case mnesia:dirty_read({order, Id}) of
        [Order] -> {ok, Order};
        [] -> {error, not_found}
    end.
```

> [!IMPORTANT]
> Mnesia는 **일관성 있는 소·중규모 클러스터 상태(라우팅, 세션, 설정, 노드 간 메타데이터)**에는 매우 강력하지만, **네트워크 분단(split-brain) 시 자동 병합을 지원하지 않는다**. 대규모 분산 OLTP나 수백 GB 이상의 데이터 저장이 필요하다면 PostgreSQL 같은 외부 DBMS를 함께 사용하자.

---

## 14.5 자주 하는 실수와 모범 사례

1. **ETS에 큰 바이너리가 아닌 거대 중첩 텀을 매번 복사**: ETS에서 데이터를 꺼낼 때마다 호출자 프로세스 힙으로 텀이 복사된다. 자주 바뀌지 않는 거대 설정은 `persistent_term` 모듈(OTP 21.2+)을 고려하고, 64바이트 초과의 바이너리는 refc binary로 공유되어 복사 비용이 거의 없다는 점을 활용하자.
2. **ETS 테이블을 익명 프로세스가 생성**: 소유자가 사라지는 순간 테이블이 증발한다. 오래 유지되어야 하는 테이블은 Supervisor가 관리하는 `cache_heir` 같은 안정적인 소유자 프로세스가 관리하게 하자.
3. **Mnesia 트랜잭션 안에서 외부 HTTP 호출이나 로깅**: 락 재시도 시 같은 부작용이 여러 번 실행되며, 락을 오래 잡아 전체 클러스터 쓰기가 멈출 수 있다.
4. **DETS/Mnesia 파일을 `rel` 디렉터리 안에 저장**: 새 릴리즈를 덮어쓸 때 데이터가 사라질 수 있으므로 데이터 디렉터리는 항상 릴리즈 외부 경로로 지정하자(`-mnesia dir '"/var/lib/my_app/mnesia"'`).

---

## 요약

- **ETS**는 off-heap 인메모리 튜플 테이블로, `set`/`ordered_set`/`bag`/`duplicate_bag` 타입과 `read_concurrency`/`write_concurrency` 옵션을 통해 높은 동시성 성능을 제공한다.
- `ets:update_counter/4`는 원자적 집계를, `ets:fun2ms/1`과 `ets:select/2`는 효율적인 조건부 필터링을 지원한다.
- `{heir, Pid, Data}`와 `'ETS-TRANSFER'` 메시지로 워커 장애 시에도 ETS 테이블을 안전하게 보존할 수 있다.
- **DETS**는 단순 파일 영속화(2GB 한도, `ordered_set` 미지원)에 적합하며, 종료 시 반드시 `sync/1` 및 `close/1`을 수행해야 한다.
- **Mnesia**는 `ram_copies`, `disc_copies`, `disc_only_copies` 저장 방식과 ACID 트랜잭션을 제공하는 내장 분산 DBMS다. 트랜잭션 함수는 부작용 없이 작성한다.

## 연습문제

1. ETS `set` 테이블과 `update_counter/4`를 이용해 간단한 **고정 윈도우(fixed-window) API 요청 카운터** 모듈 `rate_limiter`를 구현하라(키: `{ClientId, EpochSecond}`).
2. `cache_heir` 패턴을 이용해 워커 프로세스가 `exit(Pid, kill)`로 강제 종료된 뒤 재시작하더라도 이전에 저장해 둔 ETS 데이터가 그대로 유지되는지 테스트하라.
3. `ets:fun2ms/1`과 `ets:select/2`를 사용해 금액이 `10000` 이상인 `paid` 상태 주문의 `{Id, Amount}` 목록만 반환하는 함수를 작성하라.
4. `order_db` 모듈을 확장해 특정 `user_id`의 모든 주문을 조회하는 함수(`mnesia:index_read/3` 활용)와 주문을 `cancelled` 상태로 변경하는 트랜잭션 함수를 구현하라.

---

[◀ 이전: 13장. Application과 Release, rebar3](ch13-Application과Release_rebar3.md) | [📖 목차](00-목차.md) | [다음: 15장. 분산 Erlang과 클러스터 통신 ▶](ch15-분산Erlang과클러스터통신.md)
