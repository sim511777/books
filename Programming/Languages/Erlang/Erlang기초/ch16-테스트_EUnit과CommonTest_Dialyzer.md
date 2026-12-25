# 16장. 테스트: EUnit과 Common Test, Dialyzer

[◀ 이전: 15장. 분산 Erlang과 클러스터 통신](ch15-분산Erlang과클러스터통신.md) | [📖 목차](00-목차.md) | [다음: 17장. 관측 가능성과 핫 코드 리로드, 운영 ▶](ch17-관측가능성과핫코드리로드_운영.md)

동적 타입 언어인 Erlang은 패턴 매칭과 "Let It Crash" 철학 덕분에 런타임 복원력이 뛰어나지만, 배포 전 버그를 조기에 발견하는 일은 여전히 중요합니다. Erlang/OTP 27은 표준 배포판 안에 **EUnit**(단위 테스트), **Common Test**(통합·시스템 테스트), **Dialyzer**(정적 타입 분석)를 모두 기본으로 제공합니다. 이 장에서는 세 도구를 `rebar3` 프로젝트에 통합해 견고한 검증 파이프라인을 구축하는 방법을 다룹니다.

## 16.1 Erlang 테스트 생태계 개요

세 도구는 검증 범위와 실행 시점이 서로 다릅니다. 작은 함수부터 분산 클러스터까지 각 단계에 맞는 도구를 선택하면 테스트 유지보수 비용을 크게 줄일 수 있습니다.

| 도구 | 검증 범위 | 주요 대상 | 실행 명령 | 특징 |
| :--- | :--- | :--- | :--- | :--- |
| **EUnit** | 단위 테스트 | 순수 함수, 모듈 내부 로직, 단일 `gen_server` | `rebar3 eunit` | 설정이 거의 없고 실행 속도가 매우 빠름 |
| **Common Test (CT)** | 통합·시스템 테스트 | 애플리케이션 기동, 다중 노드 분산 통신, 시나리오 | `rebar3 ct` | `init_per_suite`/`end_per_suite` 훅과 HTML 리포트 제공 |
| **Dialyzer** | 정적 타입·계약 분석 | `-spec`, `-type`, 도달 불가능 코드, 잘못된 패턴 매칭 | `rebar3 dialyzer` | 성공 타이핑(Success Typing) 기반으로 거짓 양성이 적음 |

> [!TIP]
> 일상적인 개발 중에는 `rebar3 eunit`으로 빠른 피드백을 받고, CI(지속적 통합) 파이프라인에서는 `rebar3 eunit`, `rebar3 ct`, `rebar3 dialyzer`를 모두 실행하는 구성을 권장합니다.

## 16.2 EUnit으로 단위 테스트 작성하기

EUnit은 Erlang 표준 라이브러리에 포함된 xUnit 계열 프레임워크입니다. `-include_lib("eunit/include/eunit.hrl").` 헤더를 포함하면 이름이 `_test()`로 끝나는 함수는 테스트 함수로, `_test_()`로 끝나는 함수는 **테스트 생성기(Test Generator)**로 자동 인식됩니다.

### 별도 `test/` 디렉터리 구성

실무에서는 프로덕션 코드와 테스트 코드를 분리하기 위해 `test/<모듈>_tests.erl` 명명 규칙을 사용합니다. 다음은 간단한 할인 계산 모듈(`src/price_calc.erl`)과 이에 대한 EUnit 테스트(`test/price_calc_tests.erl`)입니다.

```erlang
%% src/price_calc.erl
-module(price_calc).
-export([apply_discount/2, total/1]).

-type item() :: #{price := non_neg_integer(), qty := pos_integer()}.
-export_type([item/0]).

-spec apply_discount(non_neg_integer(), number()) -> non_neg_integer().
apply_discount(Price, Rate) when Price >= 0, Rate >= 0, Rate =< 100 ->
    round(Price * (100 - Rate) / 100).

-spec total([item()]) -> non_neg_integer().
total(Items) ->
    lists:foldl(fun(#{price := P, qty := Q}, Acc) -> Acc + P * Q end, 0, Items).
```

```erlang
%% test/price_calc_tests.erl
-module(price_calc_tests).
-include_lib("eunit/include/eunit.hrl").

%% 1) 기본 테스트 함수 (_test)
zero_discount_test() ->
    ?assertEqual(10000, price_calc:apply_discount(10000, 0)),
    ?assertEqual(8500, price_calc:apply_discount(10000, 15)).

invalid_rate_test() ->
    ?assertError(function_clause, price_calc:apply_discount(10000, 120)),
    ?assertError(function_clause, price_calc:apply_discount(-500, 10)).

%% 2) 테스트 생성기 (_test_) - 여러 어설션을 리스트로 반환
total_calc_test_() ->
    [
        ?_assertEqual(0, price_calc:total([])),
        ?_assertEqual(25000, price_calc:total([
            #{price => 10000, qty => 2},
            #{price => 5000, qty => 1}
        ])),
        ?_assertException(error, function_clause, price_calc:total([#{price => 100}]))
    ].
```

EUnit 매크로는 `?assertEqual(Expected, Expr)`처럼 즉시 실행되는 형태와, 앞에 밑줄이 붙은 `?_assertEqual(Expected, Expr)`처럼 테스트 생성기 안에서 지연 평가되는 형태가 쌍으로 존재합니다.

| 즉시 실행 매크로 | 지연 평가 매크로 | 용도 |
| :--- | :--- | :--- |
| `?assert(Expr)` | `?_assert(Expr)` | 결과가 `true`인지 검증 |
| `?assertEqual(Expect, Expr)` | `?_assertEqual(Expect, Expr)` | 정확한 값 일치(`=:=`) 검증 |
| `?assertMatch(Pattern, Expr)` | `?_assertMatch(Pattern, Expr)` | 패턴 매칭 성공 여부 검증 |
| `?assertError(Reason, Expr)` | `?_assertError(Reason, Expr)` | `erlang:error/1` 발생 검증 |
| `?assertException(Class, Term, Expr)` | `?_assertException(Class, Term, Expr)` | `error`/`exit`/`throw` 예외 검증 |

### 픽스처(Fixture)로 `gen_server` 테스트하기

상태를 가진 `gen_server`를 테스트할 때는 `setup`과 `cleanup`을 정의하는 픽스처를 사용해야 테스트 간 상태 오염을 막을 수 있습니다.

```erlang
%% test/counter_srv_tests.erl
-module(counter_srv_tests).
-include_lib("eunit/include/eunit.hrl").

counter_fixture_test_() ->
    {foreach,
        fun() ->
            {ok, Pid} = counter_srv:start_link(0),
            Pid
        end,
        fun(Pid) ->
            gen_server:stop(Pid)
        end,
        [
            fun(Pid) ->
                {"초기값은 0이어야 한다",
                 ?_assertEqual(0, counter_srv:value(Pid))}
            end,
            fun(Pid) ->
                {"증가와 감소가 정확히 반영된다", fun() ->
                    ok = counter_srv:inc(Pid),
                    ok = counter_srv:inc(Pid),
                    ok = counter_srv:dec(Pid),
                    ?assertEqual(1, counter_srv:value(Pid))
                end}
            end
        ]
    }.
```

`{foreach, Setup, Cleanup, Instantiators}` 구조는 리스트에 들어 있는 각 테스트 실행 전마다 `Setup/0`을 호출하고, 테스트가 성공하든 실패하든 `Cleanup/1`을 반드시 실행합니다.

### 실행 및 출력 확인

```bash
rebar3 eunit
```

```text
===> Verifying dependencies...
===> Analyzing applications...
===> Compiling my_app
===> Performing EUnit tests...
.......
Finished in 0.042 seconds
7 tests, 0 failures
```

특정 모듈만 실행하거나 상세 출력을 보고 싶다면 옵션을 지정합니다.

```bash
rebar3 eunit --module=price_calc_tests --verbose
```

## 16.3 Common Test(CT)로 통합 테스트 작성하기

Common Test는 OTP 애플리케이션 전체를 기동하거나, ETS·Mnesia·분산 노드 간 상호작용을 검증할 때 진가를 발휘합니다. 스위트 파일은 `test/<이름>_SUITE.erl` 형식으로 작성하며 `all/0` 콜백이 필수입니다.

### 스위트 라이프사이클

```mermaid
flowchart LR
    A["init_per_suite/1"] --> B["init_per_group/2"]
    B --> C["init_per_testcase/2"]
    C --> D["TestCase/1"]
    D --> E["end_per_testcase/2"]
    E --> F["end_per_group/2"]
    F --> G["end_per_suite/1"]
```

각 훅 함수는 `Config` 프로퍼티 리스트(키-값 튜플 리스트)를 받아 다음 단계로 넘깁니다. 테스트 중 생성한 임시 포트 번호, 노드 이름, 토큰 등을 `Config`에 추가해 공유할 수 있습니다.

### OTP 애플리케이션 통합 테스트 스위트 예제

```erlang
%% test/kv_app_SUITE.erl
-module(kv_app_SUITE).
-include_lib("common_test/include/ct.hrl").
-include_lib("stdlib/include/assert.hrl").

-export([all/0, groups/0,
         init_per_suite/1, end_per_suite/1,
         init_per_testcase/2, end_per_testcase/2]).
-export([put_and_get/1, overwrite_value/1, delete_missing_key/1]).

all() ->
    [{group, crud_ops}].

groups() ->
    [{crud_ops, [sequence], [put_and_get, overwrite_value, delete_missing_key]}].

init_per_suite(Config) ->
    {ok, Started} = application:ensure_all_started(my_kv),
    [{started_apps, Started} | Config].

end_per_suite(Config) ->
    Started = ?config(started_apps, Config),
    lists:foreach(fun(App) -> ok = application:stop(App) end, lists:reverse(Started)),
    ok.

init_per_testcase(_TestCase, Config) ->
    ok = kv_store:clear(),
    Config.

end_per_testcase(_TestCase, _Config) ->
    ok.

put_and_get(_Config) ->
    ok = kv_store:put(<<"lang">>, <<"erlang">>),
    ?assertEqual({ok, <<"erlang">>}, kv_store:get(<<"lang">>)).

overwrite_value(_Config) ->
    ok = kv_store:put(<<"ver">>, 26),
    ok = kv_store:put(<<"ver">>, 27),
    ?assertEqual({ok, 27}, kv_store:get(<<"ver">>)).

delete_missing_key(_Config) ->
    ?assertEqual({error, not_found}, kv_store:delete(<<"no_such_key">>)).
```

> [!NOTE]
> Common Test에서는 EUnit의 `eunit.hrl` 대신 OTP 표준의 `stdlib/include/assert.hrl`을 포함하는 것이 일반적입니다. `assertEqual/2`, `assertMatch/2` 등 동일한 인터페이스를 제공하며 EUnit과의 충돌이 없습니다.

### `peer` 모듈을 이용한 다중 노드 테스트 (OTP 25+)

OTP 25부터 구식 `slave` 모듈을 대체하는 `peer` 모듈이 도입되었습니다. OTP 27 환경의 Common Test에서 격리된 원격 노드를 띄워 분산 RPC나 클러스터 통신을 손쉽게 검증할 수 있습니다.

```erlang
start_peer_node_test(_Config) ->
    {ok, Peer, Node} = peer:start_link(#{name => worker1, host => "127.0.0.1"}),
    try
        Result = rpc:call(Node, erlang, node, []),
        ?assertEqual(Node, Result)
    after
        peer:stop(Peer)
    end.
```

`rebar3 ct`를 실행하면 콘솔 요약과 함께 `_build/test/logs/index.html`에 단계별 로그와 실행 시간이 정리된 HTML 리포트가 자동 생성됩니다.

```bash
rebar3 ct --suite=test/kv_app_SUITE
```

```text
===> Verifying dependencies...
===> Running Common Test suites...
%%% kv_app_SUITE: ...
All 3 tests passed.
```

### 커버리지 측정

`rebar3`는 BEAM의 `cover` 도구를 내장 지원합니다.

```bash
rebar3 eunit --cover
rebar3 ct --cover
rebar3 cover --verbose
```

```text
===> Performing cover analysis...
  |-------------------------|------------|
  | module                  | coverage % |
  |-------------------------|------------|
  | price_calc              |       100% |
  | kv_store                |        92% |
  |-------------------------|------------|
  | total                   |        95% |
  |-------------------------|------------|
```

## 16.4 Dialyzer와 성공 타이핑(Success Typing)

Dialyzer(Discrepancy Analyzer for ERlang programs)는 BEAM 바이트코드와 `-type`, `-spec` 어노테이션을 정적으로 분석해 **확실히 실패할 수밖에 없는 코드**를 찾아냅니다.

### 성공 타이핑의 핵심 원리

TypeScript나 Rust 같은 정적 타입 언어는 "타입 안전성이 증명되지 않으면 거부"하는 반면, Dialyzer는 **성공 타이핑** 원칙을 따릅니다. 즉, *단 하나의 입력 경로라도 성공할 가능성이 있다면 경고하지 않고, 어떤 입력을 넣어도 반드시 크래시하거나 모순이 생기는 경우에만 경고*합니다. 덕분에 거짓 양성(False Positive)이 극히 적어 기존 코드베이스에 점진적으로 도입하기 좋습니다.

### `-type`, `-opaque`, `-spec` 작성 모범 사례

```erlang
%% src/user_repo.erl
-module(user_repo).
-export([new/2, id/1, format_label/1]).

-type user_id() :: pos_integer().
-opaque user() :: #{id := user_id(), name := binary()}.
-export_type([user_id/0, user/0]).

-spec new(user_id(), binary()) -> {ok, user()} | {error, empty_name}.
new(_Id, <<>>) ->
    {error, empty_name};
new(Id, Name) when is_integer(Id), Id > 0, is_binary(Name) ->
    {ok, #{id => Id, name => Name}}.

-spec id(user()) -> user_id().
id(#{id := Id}) ->
    Id.

-spec format_label(user()) -> binary().
format_label(#{id := Id, name := Name}) ->
    IdBin = integer_to_binary(Id),
    <<"#", IdBin/binary, " ", Name/binary>>.
```

`-opaque` 타입은 내부 구조(여기서는 맵)를 외부 모듈에 숨기려는 의도를 Dialyzer에 알립니다. 다른 모듈이 `user()`의 키를 직접 패턴 매칭하면 Dialyzer가 오파큐(opaque) 위반 경고를 발생시킵니다.

### `rebar.config`에 Dialyzer 옵션 설정하기

```erlang
%% rebar.config
{dialyzer, [
    {warnings, [
        error_handling,
        underspecs,
        unmatched_returns,
        unknown
    ]},
    {plt_extra_apps, [crypto, public_key]}
]}.
```

| 경고 옵션 | 탐지 내용 |
| :--- | :--- |
| `error_handling` | 정상 반환 없이 항상 예외를 발생시키는 함수 |
| `unmatched_returns` | 반환값을 무시하면 위험한 함수 호출(예: `{error, Reason}`을 버림) |
| `underspecs` | 실제 구현이 반환/수용하는 타입보다 `-spec`이 지나치게 넓은 경우 |
| `unknown` | PLT에 존재하지 않는 모듈이나 함수 호출 |

첫 실행 시에는 OTP 표준 라이브러리와 의존성을 분석한 PLT(Persistent Lookup Table)를 캐시하므로 시간이 다소 걸리지만, 이후에는 변경된 모듈만 증분 검사합니다.

```bash
rebar3 dialyzer
```

```text
===> Verifying dependencies...
===> Analyzing applications...
===> Compiling my_app
===> Dialyzer starting, this may take a while...
===> Checking 12 files in _build/default/rebar3_27.0_plt...
===> Doing success typing analysis...
===> Analyzing 4 files with _build/default/rebar3_27.0_plt...
src/user_repo.erl
Line 18: The pattern {'error', 'invalid_id'} can never match the type
         {'ok', #{'id':=pos_integer(), 'name':=binary()}} | {'error', 'empty_name'}
```

## 16.5 흔한 실수와 주의사항

> [!WARNING]
> **EUnit에서 프로세스 이름을 전역 등록(`register`)해 테스트할 때**: 병렬 실행 또는 이전 테스트의 비정상 종료로 이름이 이미 등록되어 `badarg` 에러가 발생할 수 있습니다. 가능하면 테스트에서는 이름 없이 `Pid` 기반으로 `gen_server:start_link/3`을 호출하거나, `foreach` 픽스처의 `Cleanup`에서 `exit(Pid, shutdown)` 대신 동기적인 `gen_server:stop(Pid)`를 사용하세요.

> [!NOTE]
> **Dialyzer가 `-spec` 오류를 잡지 못하는 경우**: `-spec`은 성공 타이핑과 교집합이 비어 있지 않으면 통과합니다. 예를 들어 실제 반환 타입이 `ok`인데 `-spec`을 `ok | error`로 적으면 기본 옵션에서는 경고하지 않습니다. 엄격한 계약 검사가 필요하면 `underspecs` 옵션을 활성화하세요.

## 요약

- **EUnit**은 `_test()` 함수와 `_test_()` 생성기, `{foreach, Setup, Cleanup, Tests}` 픽스처를 이용해 빠른 단위 테스트를 수행합니다.
- **Common Test**는 `init_per_suite/1`~`end_per_suite/1` 라이프사이클과 `peer` 모듈을 활용해 OTP 애플리케이션 전체와 다중 노드 분산 시나리오를 검증합니다.
- **Dialyzer**는 성공 타이핑을 기반으로 거짓 양성이 적은 정적 분석을 제공하며, `-spec`, `-type`, `-opaque`와 함께 사용하면 런타임 에러를 배포 전에 효과적으로 차단합니다.
- `rebar3` 하나로 `eunit`, `ct`, `cover`, `dialyzer`를 모두 통합 실행할 수 있습니다.

## 연습문제

1. **EUnit 픽스처 작성**: 키-값 인메모리 저장소 `gen_server` 모듈에 대해 `{foreach, ...}` 픽스처를 사용하는 `test/kv_store_tests.erl`을 작성하고, 삽입·조회·덮어쓰기·삭제·존재하지 않는 키 조회 케이스를 검증하세요.
2. **Common Test 그룹과 `Config` 활용**: `init_per_suite/1`에서 임시 ETS 테이블을 생성해 `Config`에 저장하고, `groups/0`의 `[sequence]` 그룹 안에서 쓰기 → 수정 → 읽기 → 삭제 순서로 테스트하는 스위트를 작성하세요.
3. **Dialyzer 오류 수정**: 다음 함수에 `-spec`을 추가하고 `rebar3 dialyzer`로 어떤 경고가 나오는지 확인한 뒤 올바르게 수정하세요.
   ```erlang
   parse_port(Bin) when is_binary(Bin) ->
       case catch binary_to_integer(Bin) of
           N when is_integer(N), N > 0, N =< 65535 -> {ok, N};
           _ -> {error, invalid_port}
       end.
   ```
4. **CI 스크립트 구성**: `rebar3 eunit --cover`, `rebar3 ct --cover`, `rebar3 cover`, `rebar3 dialyzer`를 순서대로 실행하고 실패 시 즉시 중단하는 간단한 셸 스크립트 또는 GitHub Actions 워크플로 YAML을 작성하세요.

[◀ 이전: 15장. 분산 Erlang과 클러스터 통신](ch15-분산Erlang과클러스터통신.md) | [📖 목차](00-목차.md) | [다음: 17장. 관측 가능성과 핫 코드 리로드, 운영 ▶](ch17-관측가능성과핫코드리로드_운영.md)
