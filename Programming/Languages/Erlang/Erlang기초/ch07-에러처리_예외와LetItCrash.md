# 7장. 에러 처리, 예외와 Let It Crash

[◀ 이전: 6장. 고차 함수와 리스트 컴프리헨션](ch06-고차함수와리스트컴프리헨션.md) | [📖 목차](00-목차.md) | [다음: 8장. 경량 프로세스와 메시지 패싱 ▶](ch08-경량프로세스와메시지패싱.md)

---

## 학습 목표

- Erlang의 세 가지 예외 클래스(`throw`, `error`, `exit`)의 용도와 차이를 구분한다.
- `try ... of ... catch ... after ... end`와 스택 트레이스 캡처 문법을 정확히 작성한다.
- 태그드 튜플(`{ok, Value} | {error, Reason}`)을 반환해야 할 상황과 예외를 발생시켜야 할 상황을 구분한다.
- Erlang의 핵심 철학인 **"Let It Crash"**가 무책임한 무시와 어떻게 다른지 이해한다.

---

## 1. Erlang의 세 가지 예외 클래스

Erlang에서 모든 예외는 **(Class, Reason)** 쌍을 가지며, `Class`는 다음 세 가지 중 하나입니다.

| 클래스 | 발생 함수 | 의도 및 사용 시점 |
| --- | --- | --- |
| `throw` | `erlang:throw(Term)` | **비지역 반환(non-local return)**. 깊은 재귀 탐색에서 값을 즉시 빠져나올 때 사용. 호출자와 같은 모듈 안에서 반드시 잡는 것이 원칙. |
| `error` | `erlang:error(Reason)` | **프로그래밍 오류 / 런타임 에러**. `badarg`, `badmatch`, `function_clause` 등. BEAM이 자동으로 스택 트레이스를 포함해 발생시킴. |
| `exit` | `erlang:exit(Reason)` | **프로세스 종료 신호**. 현재 프로세스를 종료시키거나 다른 프로세스의 종료 이유를 알릴 때 사용. |

### 자주 만나는 런타임 `error` 이유

| 이유(`Reason`) | 의미 | 예시 |
| --- | --- | --- |
| `badmatch` | `=` 패턴 매칭 실패 | `ok = {error, enoent}` |
| `function_clause` | 어떤 함수 절의 패턴/가드에도 맞지 않음 | `factorial(-1)` |
| `case_clause` | `case`의 어떤 절에도 맞지 않음 | 미처리 분기 |
| `if_clause` | `if`의 모든 가드가 거짓 | `true ->` 누락 |
| `badarg` | BIF 인자 타입/값 부적절 | `binary_to_integer(<<"abc">>)` |
| `badarith` | 잘못된 산술 연산 | `10 / 0` |
| `undef` | 존재하지 않거나 export되지 않은 함수 호출 | `foo:bar()` |
| `badkey` | 맵에 없는 키를 `maps:get/2`로 조회 | `maps:get(x, #{})` |

---

## 2. `try ... of ... catch ... after ... end`

Erlang의 표준 예외 처리 구문은 `try` 표현식입니다.

```erlang
try Expr of
    SuccessPattern ->
        %% Expr이 예외 없이 성공했을 때만 실행 (여기에서 난 예외는 아래 catch가 잡지 않음!)
        handle_success(SuccessPattern)
catch
    Class:Reason:Stacktrace ->
        %% Expr 실행 중 발생한 예외만 잡음
        handle_error(Class, Reason, Stacktrace)
after
    %% 성공/예외 여부와 관계없이 항상 실행 (반환값은 버려짐)
    cleanup()
end
```

### 실전 예제: 안전한 정수 파싱

```erlang
-module(safe_parse).
-export([to_int/1]).

to_int(Bin) when is_binary(Bin) ->
    try binary_to_integer(Bin) of
        N -> {ok, N}
    catch
        error:badarg -> {error, not_an_integer}
    end;
to_int(_) ->
    {error, expected_binary}.
```

> **팁**: `of` 절 안에서 발생한 예외는 `catch` 블록에 잡히지 않습니다. 덕분에 "파싱 실패만 잡고, 이후 비즈니스 로직의 버그는 그대로 크래시시키는" 깔끔한 경계를 만들 수 있습니다.

### 스택 트레이스 캡처 (OTP 21+)

예전 코드의 `erlang:get_stacktrace()`는 제거되었습니다. 반드시 패턴의 세 번째 자리인 `Class:Reason:Stacktrace` 문법으로 캡처하세요.

```erlang
safe_call(Fun) ->
    try
        {ok, Fun()}
    catch
        Class:Reason:Stack ->
            {error, #{class => Class, reason => Reason, stack => Stack}}
    end.
```

> **레거시 `catch Expr` 주의**: Erlang에는 오래된 접두사 `catch Expr` 문법도 남아 있지만, `throw`와 정상 반환값을 구분할 수 없고 `error`가 `{'EXIT', {Reason, Stack}}` 튜플로 섞여 나옵니다. **새 코드에서는 항상 `try ... catch`를 사용하세요.**

---

## 3. 태그드 튜플 vs 예외: 무엇을 반환할까?

좋은 Erlang API를 설계할 때는 **"예상 가능한 실패"**와 **"예상할 수 없는 버그"**를 명확히 구분합니다.

| 상황 | 권장 방식 | 예시 |
| --- | --- | --- |
| 정상적으로 자주 일어날 수 있는 실패 | `{ok, Value} \| {error, Reason}` | 파일 없음(`enoent`), 네트워크 타임아웃, 잘못된 사용자 입력 |
| 호출자가 계약을 어겼거나 내부 불변식이 깨짐 | 크래시 (`error` / 매칭 실패) | `badarg`, `function_clause`, 필수 설정 누락 |
| "반드시 성공해야 하는" 편의 호출 | `ok = ...` 또는 `Value = unwrap(...)` | 테스트 코드, 초기화 단계 |

```erlang
%% 예상 가능한 I/O 실패는 태그드 튜플을 반환하는 표준 라이브러리
1> file:read_file("missing.txt").
{error,enoent}
```

### OTP 27 `maybe`와 태그드 튜플의 조합

여러 단계의 `{ok, V} | {error, R}` 함수를 연결할 때 OTP 27의 `maybe ... else ... end`를 쓰면 예외를 남용하지 않고도 간결하게 실패를 전파할 수 있습니다.

```erlang
-module(config_loader).
-export([load_port/1]).

load_port(Path) ->
    maybe
        {ok, Bin}  ?= file:read_file(Path),
        Trimmed     = string:trim(Bin),
        {ok, Port} ?= safe_to_port(Trimmed),
        {ok, Port}
    else
        {error, enoent} -> {error, config_not_found};
        {error, Reason} -> {error, Reason}
    end.

safe_to_port(Bin) ->
    try binary_to_integer(Bin) of
        Port when Port >= 1, Port =< 65535 -> {ok, Port};
        _ -> {error, port_out_of_range}
    catch
        error:badarg -> {error, invalid_port_format}
    end.
```

---

## 4. "Let It Crash" 철학의 진짜 의미

Erlang을 소개할 때 가장 자주 인용되는 말이 **"Let It Crash(죽게 내버려 두어라)"**입니다. 하지만 이 말은 "예외 처리를 전혀 하지 마라"는 뜻이 **아닙니다**.

핵심은 다음 세 가지입니다.

1. **방어적 `try...catch`로 손상된 상태를 숨기지 마라**: 원인 모를 에러를 잡아 `ok`로 덮고 계속 실행하면, 데이터 오염이 시스템 전체로 퍼져 디버깅이 불가능해집니다.
2. **오류 처리 코드와 정상 비즈니스 로직을 분리하라**: 비즈니스 코드를 수행하는 워커 프로세스는 **"성공하는 경로(Happy Path)"**에 집중하고, 감당할 수 없는 비정상 상태를 만나면 깨끗하게 종료(crash)합니다.
3. **복구는 슈퍼바이저(Supervisor)에게 맡겨라**: 다음 장들(8~12장)에서 배울 경량 프로세스와 감독 트리(Supervision Tree)가 죽은 프로세스를 감지하고 알려진 깨끗한 초기 상태로 즉시 재시작합니다.

> **핵심 요약**: "Let It Crash"는 **"실패를 무시하라"**가 아니라 **"프로세스 단위로 실패를 격리하고, 깨끗한 상태에서 빠르게 복구하라"**입니다.

```mermaid
flowchart TD
    A["오류/실패 상황 발생"] --> B{"예상 가능한 정상 실패인가?"}
    B -- "예 (입력 오류, 파일 없음, 타임아웃)" --> C["{ok, Value} | {error, Reason} 반환"]
    C --> D["호출자가 case 또는 OTP 27 maybe로 처리"]
    B -- "아니오 (불변식 위반, 내부 버그)" --> E["방어적 catch 없이 즉시 크래시"]
    E --> F["Supervisor가 감지 및 깨끗한 상태로 재시작"]
```

---

## 5. `after` 블록과 자원 정리

파일 디스크립터나 소켓처럼 프로세스가 살아 있는 동안 명시적으로 닫아야 하는 자원은 `after` 블록에서 정리합니다.

```erlang
with_file(Path, Modes, Fun) ->
    case file:open(Path, Modes) of
        {ok, Fd} ->
            try
                Fun(Fd)
            after
                file:close(Fd)
            end;
        {error, Reason} ->
            {error, Reason}
    end.
```

참고로 Erlang/OTP의 많은 자원(예: 파일 `Fd`, 소켓, ETS 테이블)은 **소유한 프로세스가 죽으면 VM이 자동으로 정리**해 주도록 설계되어 있습니다. 따라서 프로세스 자체가 짧은 작업 단위라면 크래시 시 자원 누수 걱정도 크게 줄어듭니다.

---

## 6. 실전 패턴: 경계에서의 예외 변환과 `throw` 비지역 반환

### 6.1 외부 라이브러리 경계에서 예외를 태그드 튜플로 변환

외부 API나 사용자 입력 파싱처럼 **시스템 경계(boundary)**에서는 `try...catch`로 특정 예외만 잡아 `{error, Reason}`으로 변환하는 것이 바람직합니다. 반면 내부 도메인 함수끼리는 불필요한 `try`를 씌우지 않습니다.

```erlang
-module(retry_helper).
-export([with_retry/3]).

%% 일시적인 {error, timeout} 등에 대해 지정된 횟수만큼 재시도한다.
with_retry(Fun, MaxAttempts, DelayMs) when MaxAttempts >= 1 ->
    attempt(Fun, MaxAttempts, DelayMs).

attempt(Fun, 1, _DelayMs) ->
    Fun();
attempt(Fun, Remaining, DelayMs) ->
    case Fun() of
        {ok, _} = Ok ->
            Ok;
        {error, timeout} ->
            timer:sleep(DelayMs),
            attempt(Fun, Remaining - 1, DelayMs);
        {error, _} = FatalError ->
            FatalError
    end.
```

### 6.2 `throw`를 이용한 깊은 재귀 탈출

중첩된 트리나 리스트를 탐색하다가 원하는 조건을 만족한 순간 즉시 빠져나오고 싶을 때 `throw`를 제한적으로 사용할 수 있습니다. 반드시 **같은 모듈 내부**에서 잡아 외부로 새지 않게 해야 합니다.

```erlang
-module(tree_search).
-export([find_first/2]).

find_first(Pred, List) ->
    try
        search(Pred, List),
        not_found
    catch
        throw:{found, Item} ->
            {ok, Item}
    end.

search(_Pred, []) ->
    ok;
search(Pred, [H | T]) ->
    case Pred(H) of
        true  -> throw({found, H});
        false -> search(Pred, T)
    end.
```

### 6.3 예외 처리 도구 비교

| 도구 | 추천 용도 | 장점 | 주의점 |
| --- | --- | --- | --- |
| `try ... of ... catch ... after` | 시스템 경계 예외 처리, 자원 정리 | 클래스/스택 트레이스 정확 구분 | `try` 범위를 최소화할 것 |
| `maybe ... ?= ... else ... end` (OTP 27+) | 다단계 `{ok, V} \| {error, R}` 파이프라인 | 중첩 `case` 제거, 가독성 우수 | `else` 미매칭 시 `else_clause` 에러 |
| 레거시 `catch Expr` | 신규 코드에서 **사용 지양** | 짧은 1줄 실험 | `throw`와 정상값 혼동 위험 |

---

## 7. 자주 하는 실수와 모범 사례

1. **에러 삼키기 안티패턴**: `catch _:_ -> ok end`는 버그의 원인과 스택 트레이스를 영원히 지워 버립니다. 최소한 로깅하거나 구체적인 `Class:Reason`만 잡으세요.
2. **`throw` 남용**: 일반 오류 보고에 `throw`를 쓰지 마세요. 예상 가능한 오류는 `{error, Reason}`, 비정상 오류는 `error(Reason)`을 씁니다.
3. **`after` 안에서 새 예외 발생**: `after` 절에서 예외가 발생하면 원래 진행 중이던 예외나 반환값을 덮어씁니다. `after`에는 안전한 정리 코드만 넣으세요.
4. **불필요한 `try` 범위 확대**: 수십 줄 전체를 `try`로 감싸기보다, 실패할 수 있는 정확한 호출 한 줄만 감싸세요.

---

## 요약

- Erlang 예외는 `throw`(비지역 반환), `error`(런타임/프로그래밍 에러), `exit`(프로세스 종료 신호) 세 클래스로 나뉩니다.
- `try Expr of ... catch Class:Reason:Stacktrace -> ... after ... end`를 사용해 예외 범위를 정밀하게 통제하고 스택 트레이스를 보존하세요.
- 예상 가능한 실패는 `{ok, Value} | {error, Reason}`과 OTP 27 `maybe`로 처리하고, 내부 불변식이 깨진 오류는 크래시시킵니다.
- **"Let It Crash"**는 방어적 코드로 버그를 숨기는 대신, 감독 트리로 실패를 격리하고 깨끗하게 복구하는 아키텍처 원칙입니다.

---

## 연습문제

1. **안전한 나눗셈**: `safe_div(A, B)`가 정상일 때 `{ok, Result}`, `B`가 `0`이면 `{error, division_by_zero}`, 숫자가 아니면 `{error, bad_operand}`를 반환하도록 작성하세요.
2. **예외 클래스 실험**: `erl` 셸에서 `throw(oops)`, `error(boom)`, `exit(bye)`를 각각 `try ... catch Class:Reason:Stack -> {Class, Reason, length(Stack)} end`로 잡아 세 클래스의 차이를 확인하세요.
3. **설정 파일 검증기**: `config_loader:load_port/1`을 확장해 `host`와 `port` 두 줄을 파싱하고, `maybe ... else ... end`로 `{ok, #{host := Host, port := Port}}`를 반환하게 만드세요.
4. **안티패턴 개선**: 아래 코드를 "예상 가능한 실패는 `{error, ...}`, 버그는 크래시" 원칙에 맞게 리팩터링해 보세요.
   ```erlang
   bad_read_user(Map) ->
       try maps:get(name, Map)
       catch _:_ -> <<"unknown">>
       end.
   ```

---

[◀ 이전: 6장. 고차 함수와 리스트 컴프리헨션](ch06-고차함수와리스트컴프리헨션.md) | [📖 목차](00-목차.md) | [다음: 8장. 경량 프로세스와 메시지 패싱 ▶](ch08-경량프로세스와메시지패싱.md)
