# 부록. 빠른 참조 및 Elixir-Erlang 매핑

[◀ 이전: 18장. 실전 분산 채팅 및 작업 감독 프로젝트](ch18-실전분산채팅및작업감독프로젝트.md) | [📖 목차](00-목차.md)

이 부록은 Erlang/OTP 27 개발 중 자주 찾는 문법, OTP 비헤이비어 비교, `rebar3`·셸 명령어, 그리고 Elixir 경험자를 위한 문법/개념 매핑 표를 한눈에 볼 수 있게 정리한 치트시트입니다.

## A. Erlang 핵심 문법 치트시트

### 기본 데이터 타입과 리터럴

| 타입 | 리터럴 예시 | 비고 |
| :--- | :--- | :--- |
| 정수 | `42`, `-7`, `16#FF`, `2#1010`, `1_000_000` | 임의 정밀도(BigInt 자동 지원) |
| 부동소수점 | `3.14`, `1.0e-5` | IEEE 754 64비트 |
| 원자(Atom) | `ok`, `error`, `'quoted atom'`, `true`, `false`, `undefined` | 가비지 컬렉션되지 않음 (동적 생성 주의) |
| 튜플(Tuple) | `{ok, 42}`, `{error, not_found}` | 고정 크기, 연속 메모리, $O(1)$ 접근 |
| 리스트(List) | `[1, 2, 3]`, `[H \| T]` | 연결 리스트, 문자열은 정수 리스트 `"abc"` |
| 바이너리(Binary) | `<<"hello">>`, `<<1:4, 2:4>>` | UTF-8 문자열은 `<<"한글"/utf8>>` |
| 맵(Map) | `#{a => 1, b := 2}` | `=>` 삽입/갱신, `:=` 기존 키 매칭/갱신 |
| Fun(익명 함수) | `fun(X) -> X * 2 end`, `fun lists:map/2` | 클로저 및 모듈 함수 참조 |
| PID / Ref | `<0.123.0>`, `make_ref()` | 프로세스 식별자 / 전역 고유 참조 |

### 제어 흐름 및 표현식

```erlang
%% case 표현식
case Value of
    {ok, Result} when is_integer(Result) -> Result;
    {ok, _} -> 0;
    {error, Reason} -> {failed, Reason}
end.

%% if 표현식 (가드만 허용, 마지막은 보통 true)
if
    X > 0  -> positive;
    X < 0  -> negative;
    true   -> zero
end.

%% receive 표현식 (타임아웃 포함)
receive
    {msg, Body} -> handle(Body)
after 5000 ->
    timeout
end.

%% maybe 표현식 (OTP 27 기본 활성화)
maybe
    {ok, A} ?= step1(),
    {ok, B} ?= step2(A),
    {ok, A + B}
else
    {error, Reason} -> {error, Reason}
end.

%% 리스트 컴프리헨션
[X * 2 || X <- [1, 2, 3, 4], X rem 2 =:= 0].  %% => [4, 8]

%% 맵 컴프리헨션 (OTP 26+)
#{K => V * 2 || K := V <- #{a => 1, b => 2}}.  %% => #{a => 2, b => 4}
```

### 연산자 주의사항

| 연산자 | 의미 | 주의점 |
| :--- | :--- | :--- |
| `==` / `/=` | 값 동등성 비교 (정수·실수 형변환 허용) | `1 == 1.0`은 `true` |
| `=:=` / `=/=` | 정확한 동등성 비교 (타입까지 일치) | `1 =:= 1.0`은 `false` (권장) |
| `andalso` / `orelse` | 단락 평가(Short-circuit) 불리언 연산 | `and`/`or`는 양변 모두 평가 |
| `++` / `--` | 리스트 연결 / 차집합 | 왼쪽 리스트 길이에 비례($O(n)$) |
| `div` / `rem` | 정수 몫 / 나머지 | `/`는 항상 부동소수점 반환 |

### 자주 쓰는 표준 모듈

| 모듈 | 주요 함수 | 용도 |
| :--- | :--- | :--- |
| `lists` | `map/2`, `filter/2`, `foldl/3`, `reverse/1`, `keyfind/3` | 리스트 조작 |
| `maps` | `get/3`, `put/3`, `update/3`, `merge/2`, `take/2`, `from_list/1` | 맵 조작 |
| `binary` | `split/2`, `replace/3`, `match/2` | 바이너리 파싱 |
| `string` | `trim/1`, `split/2`, `lowercase/1`, `uppercase/1` | 유니코드 문자열 처리 |
| `erlang` | `spawn/1`, `monitor/2`, `link/1`, `memory/0`, `process_info/2` | VM 코어 BIF |
| `ets` | `new/2`, `insert/2`, `lookup/2`, `update_counter/4`, `delete/2` | 인메모리 고속 테이블 |
| `pg` | `start_link/1`, `join/3`, `leave/3`, `get_members/2` | 분산 프로세스 그룹 |

## B. OTP 비헤이비어 비교

| 비헤이비어 | 목적 | 핵심 콜백 | 적합한 사용 사례 |
| :--- | :--- | :--- | :--- |
| `gen_server` | 동기/비동기 상태 서버 | `init/1`, `handle_call/3`, `handle_cast/2`, `handle_info/2`, `terminate/2`, `code_change/3` | 캐시, 연결 풀, 채팅방, 카운터, API 래퍼 |
| `gen_statem` | 유한 상태 머신(FSM) | `init/1`, `callback_mode/0`, `StateName/3` 또는 `handle_event/4` | 주문 상태, 결제 플로우, 네트워크 프로토콜 핸드셰이크 |
| `gen_event` | 이벤트 관리자/핸들러 | `init/1`, `handle_event/2`, `handle_call/2` | 플러그인형 알림, 다중 로그/감사 파이프라인 |
| `supervisor` | 자식 프로세스 감독 및 복구 | `init/1` | 장애 격리, 자동 재시작 트리 구성 |
| `application` | OTP 애플리케이션 라이프사이클 | `start/2`, `stop/1` | 최상위 감독자 기동, 설정 및 의존성 관리 |

> [!TIP]
> 상태에 따라 허용되는 메시지/전이 규칙이 뚜렷하게 달라진다면 `gen_server`에 `status` 필드를 두고 조건문을 늘리는 대신 **`gen_statem`**을 선택하는 것이 훨씬 안전하고 읽기 쉽습니다.

## C. Elixir ↔ Erlang 빠른 매핑 표

Elixir 코드를 읽거나 Erlang과 상호 운용할 때 헷갈리기 쉬운 문법과 개념 대응표입니다.

| 개념 | Elixir | Erlang |
| :--- | :--- | :--- |
| 변수 대입 / 바인딩 | `x = 1` (재바인딩 가능) | `X = 1` (단일 할당, 대문자 시작) |
| 고정 매칭(Pin) | `^x = 1` | `X = 1` (이미 바인딩된 변수 자체가 핀 역할) |
| 원자 | `:ok`, `true`, `nil` | `ok`, `true`, `undefined` |
| 문자열 (UTF-8) | `"hello"` (바이너리) | `<<"hello">>` (바이너리) |
| Charlist | `'hello'` | `"hello"` |
| 맵 생성/접근 | `%{a: 1}`, `map.a` | `#{a => 1}`, `maps:get(a, Map)` |
| 구조체(Struct) | `%User{name: "Kim"}` | `#user{name = <<"Kim">>}` (레코드) 또는 맵 |
| 함수 정의 | `def add(a, b), do: a + b` | `add(A, B) -> A + B.` |
| 익명 함수 | `fn x -> x * 2 end` | `fun(X) -> X * 2 end` |
| 함수 호출 (익명) | `f.(2)` | `F(2)` |
| 모듈 함수 참조 | `&Enum.map/2` | `fun lists:map/2` |
| 파이프 연산자 | `x \|> f() \|> g()` | 없음 (변수 단계별 바인딩 또는 중첩 호출) |
| `with` 블록 | `with {:ok, a} <- f(), do: a` | `maybe {ok, A} ?= f(), A end` (OTP 27) |
| Erlang 모듈 호출 | `:lists.reverse([1, 2])` | `lists:reverse([1, 2])` |
| Elixir 모듈 호출 | `String.trim(" hi ")` | `'Elixir.String':trim(<<" hi ">>)` |
| `GenServer` | `use GenServer` | `-behaviour(gen_server).` |
| `Supervisor` | `use Supervisor` | `-behaviour(supervisor).` |
| 프로세스 그룹 | `Registry` / `:pg` | `pg` |
| 빌드 도구 | `mix` | `rebar3` |

## D. `rebar3` 및 운영 셸 빠른 명령어

| 작업 | 명령어 |
| :--- | :--- |
| 새 애플리케이션 생성 | `rebar3 new app my_app` |
| 새 릴리스 프로젝트 생성 | `rebar3 new release my_rel` |
| 컴파일 | `rebar3 compile` |
| 의존성 내려받기/업데이트 | `rebar3 get-deps` / `rebar3 upgrade` |
| 대화형 셸 실행 | `rebar3 shell` |
| 단위 테스트 (EUnit) | `rebar3 eunit` / `rebar3 eunit --cover` |
| 통합 테스트 (Common Test) | `rebar3 ct` / `rebar3 ct --cover` |
| 커버리지 리포트 | `rebar3 cover --verbose` |
| 정적 타입 분석 | `rebar3 dialyzer` |
| 운영 릴리스 빌드 | `rebar3 as prod release` |
| 운영 릴리스 백그라운드 시작 | `_build/prod/rel/my_rel/bin/my_rel daemon` |
| 운영 노드 원격 셸 접속 | `_build/prod/rel/my_rel/bin/my_rel remote_console` |
| 셸에서 실행 중 코드 리로드 | `c(my_module).` 또는 `l(my_module).` |

## E. 자주 겪는 에러와 트러블슈팅

| 에러 메시지 | 대표 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `function_clause` | 인자 패턴이나 가드에 일치하는 절이 없음 | 호출 인자 타입/값과 함수 절 순서, 가드 조건 확인 |
| `badmatch` | `=` 매칭 실패 (주로 `{ok, _}` 대신 `{error, _}` 수신) | `case`로 에러 분기를 처리하거나 예상 패턴 수정 |
| `badarg` | BIF/표준 함수에 잘못된 타입이나 없는 ETS/등록 이름 전달 | 인자 타입 검증 및 `whereis/1`, `ets:whereis/1` 확인 |
| `noproc` | 호출 대상 `gen_server`가 없거나 이미 종료됨 | 감독 트리 기동 상태와 등록 이름(로컬/글로벌) 확인 |
| `timeout` (`gen_server:call`) | 기본 5초 안에 서버가 응답하지 못함 | 콜백 안의 블로킹 I/O 제거, 데드락(자기 자신 `call`) 확인 |
| `undefined function` | 모듈이 컴파일되지 않았거나 `-export` 누락 | `rebar3 compile` 실행 및 `-export([...]).` 목록 확인 |
| `system_limit` | 프로세스·포트·원자 한도 초과 | `erlang:system_info/1` 점검, 동적 원자 생성 제거 |

## F. 추천 학습 자료

- **공식 문서**: [Erlang/OTP 27 Documentation](https://www.erlang.org/doc/) — 표준 라이브러리, `gen_server`, `gen_statem`, `pg`, `logger`, `Dialyzer` 레퍼런스
- **리바3 공식 가이드**: [rebar3.org](https://rebar3.org/docs/) — 릴리스 빌드, 프로파일, 플러그인 설정
- **고전 입문서**: Joe Armstrong, *Programming Erlang* / Fred Hébert, *Learn You Some Erlang for Great Good!*
- **운영 심화**: Fred Hébert, *Erlang in Anger* — 실제 운영 장애 진단과 `recon` 활용 가이드
- **BEAM 내부 구조**: *The BEAM Book* — 스케줄러, 힙/스택, 바이너리 레퍼런스 카운팅, 핫 코드 리로드 상세

[◀ 이전: 18장. 실전 분산 채팅 및 작업 감독 프로젝트](ch18-실전분산채팅및작업감독프로젝트.md) | [📖 목차](00-목차.md)
