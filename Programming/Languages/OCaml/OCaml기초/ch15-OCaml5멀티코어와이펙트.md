# 15장. OCaml 5 멀티코어(Domain)와 이펙트 기초

📖 [◀ 이전: 14장. 문자열, 파일 입출력과 정규표현식](ch14-문자열파일입출력.md) | [목차](00-목차.md) | [다음: 16장. dune 프로젝트 구성과 테스트(Alcotest) ▶](ch16-dune과테스트.md)

---

2022년 말 출시된 **OCaml 5**는 언어 역사상 가장 큰 도약을 이루었습니다. 오랫동안 단일 코어 실행만 허용하던 전역 런타임 락(Global Runtime Lock)이 완전히 제거되었고, **진정한 공유 메모리 멀티코어 병렬성(`Domain`)**과 언어 차원의 **대수적 이펙트 핸들러(`Effect`)**가 표준으로 도입되었습니다.

이번 장에서는 병렬성과 동시성의 차이를 정리한 뒤, `Domain`과 `Atomic`/`Mutex`를 사용한 멀티코어 프로그래밍 기초, 그리고 `Effect.Deep`으로 재개 가능한 제어 흐름을 직접 구현하는 방법을 차근차근 알아봅니다.

## 15.1 동시성(Concurrency) vs 병렬성(Parallelism)

두 개념은 비슷해 보이지만 OCaml 5는 이를 매우 명확하게 구분해 설계했습니다.

| 구분 | 병렬성 (Parallelism) | 동시성 (Concurrency) |
| --- | --- | --- |
| 핵심 목적 | CPU 작업을 여러 코어에 나눠 **더 빨리** 계산 | 여러 I/O 작업·이벤트를 겹쳐 **구조적으로 관리** |
| 실행 방식 | 물리적 멀티코어에서 동시에 실행 | 단일/다중 코어에서 작업을 번갈아 진행(스케줄링) |
| OCaml 5의 핵심 도구 | `Domain`, `Atomic`, `Mutex` (`Domainslib`) | `Effect` 핸들러 (`Eio`, `Lwt`) |
| 대표 사례 | 수치 계산, 이미지 처리, 병렬 파싱 | 웹 서버, 네트워크 클라이언트, 비동기 I/O |

OCaml 5는 **병렬성을 위한 `Domain`**과 **동시성·제어 흐름 추상화를 위한 `Effect`**라는 직교적인 두 기본 요소를 제공합니다.

---

## 15.2 `Domain`: 멀티코어 병렬 실행의 기본 단위

`Domain.t`는 OCaml 프로그램 안에서 독립적인 실행 스레드이자 OS 스레드에 매핑되는 병렬 실행 단위입니다. 핵심 API는 매우 간결합니다.

| 함수 | 타입 | 설명 |
| --- | --- | --- |
| `Domain.spawn f` | `(unit -> 'a) -> 'a Domain.t` | 새 도메인에서 `f ()`를 병렬 실행 |
| `Domain.join d` | `'a Domain.t -> 'a` | 도메인 `d`가 끝날 때까지 대기하고 결과 반환 |
| `Domain.recommended_domain_count ()` | `int` | 권장 최대 도메인 수(보통 논리 코어 수) |
| `Domain.self ()` | `Domain.id` | 현재 도메인의 고유 ID |
| `Domain.cpu_relax ()` | `unit` | 스핀 대기 중 CPU 힌트 전달 |

가장 단순한 병렬 실행 예제입니다.

```ocaml
let sum_range lo hi =
  let acc = ref 0 in
  for i = lo to hi do
    acc := !acc + i
  done;
  !acc

let () =
  let n = 100_000_000 in
  let mid = n / 2 in
  (* 새 도메인에서 앞쪽 절반 계산 *)
  let d = Domain.spawn (fun () -> sum_range 1 mid) in
  (* 현재(메인) 도메인에서 뒤쪽 절반 계산 *)
  let right = sum_range (mid + 1) n in
  (* 결과 합치기 *)
  let left = Domain.join d in
  Printf.printf "합계: %d (권장 도메인 수: %d)\n"
    (left + right)
    (Domain.recommended_domain_count ())
```

실행 결과:

```text
합계: 5000000050000000 (권장 도메인 수: 8)
```

도메인 `d`가 `sum_range` 도중 예외를 발생시키면 `Domain.join d`를 호출하는 시점에 그 예외가 다시 던져집니다.

### 코어 수에 맞춘 작업 분할

도메인은 OS 스레드 기반이므로 수백, 수천 개를 무작정 생성하면 오버헤드가 큽니다. 실전에서는 **`Domain.recommended_domain_count ()`**를 기준으로 작업을 큰 덩어리(chunk)로 나누어 실행합니다.

```ocaml
let is_prime n =
  if n < 2 then false
  else
    let rec check d =
      if d * d > n then true
      else if n mod d = 0 then false
      else check (d + 1)
    in
    check 2

let count_primes_range lo hi =
  let count = ref 0 in
  for n = lo to hi do
    if is_prime n then incr count
  done;
  !count

let count_primes_parallel ~domains limit =
  let chunk = (limit + domains - 1) / domains in
  let spawn_worker i =
    let lo = (i * chunk) + 1 in
    let hi = min limit ((i + 1) * chunk) in
    if lo > hi then None
    else Some (Domain.spawn (fun () -> count_primes_range lo hi))
  in
  let workers =
    List.init (domains - 1) (fun i -> spawn_worker i)
    |> List.filter_map Fun.id
  in
  let last_lo = ((domains - 1) * chunk) + 1 in
  let last_count =
    if last_lo <= limit then count_primes_range last_lo limit else 0
  in
  List.fold_left (fun acc d -> acc + Domain.join d) last_count workers

let () =
  let num_domains = max 1 (min 4 (Domain.recommended_domain_count ())) in
  let limit = 500_000 in
  let total = count_primes_parallel ~domains:num_domains limit in
  Printf.printf "1..%d 소수 개수: %d (사용 도메인: %d)\n"
    limit total num_domains
```

위 코드는 메인 도메인도 마지막 청크를 직접 계산하므로 코어를 놀리지 않고 효율적으로 활용합니다.

---

## 15.3 공유 상태와 동기화: `Atomic`과 `Mutex`

여러 도메인이 동시에 같은 가변 메모리를 수정하면 **데이터 레이스(data race)**가 발생합니다. OCaml 5의 메모리 모델은 데이터 레이스가 있어도 메모리가 손상되거나 크래시되지 않도록 보장하지만, **논리적인 값 유실**은 얼마든지 발생합니다.

```ocaml
(* 주의: 데이터 레이스 예제! *)
let () =
  let counter = ref 0 in
  let work () =
    for _ = 1 to 1_000_000 do
      incr counter
    done
  in
  let d1 = Domain.spawn work in
  let d2 = Domain.spawn work in
  Domain.join d1;
  Domain.join d2;
  Printf.printf "ref 결과 (기대값 2000000): %d\n" !counter
```

실행할 때마다 결과가 달라집니다.

```text
ref 결과 (기대값 2000000): 1184932
```

### 해결책 1: `Atomic` (락-프리 원자적 연산)

단일 카운터나 플래그, 락-프리 자료구조를 다룰 때는 `Atomic` 모듈을 사용합니다.

```ocaml
let () =
  let counter = Atomic.make 0 in
  let work () =
    for _ = 1 to 1_000_000 do
      Atomic.incr counter
    done
  in
  let d1 = Domain.spawn work in
  let d2 = Domain.spawn work in
  Domain.join d1;
  Domain.join d2;
  Printf.printf "Atomic 결과 (기대값 2000000): %d\n" (Atomic.get counter)
```

실행 결과:

```text
Atomic 결과 (기대값 2000000): 2000000
```

주요 `Atomic` 함수는 다음과 같습니다.

| 함수 | 설명 |
| --- | --- |
| `Atomic.make v` | 초기값 `v`를 가진 원자적 셀 생성 |
| `Atomic.get a` / `Atomic.set a v` | 원자적 읽기 / 쓰기 |
| `Atomic.incr a` / `Atomic.decr a` | 원자적 1 증가 / 1 감소 |
| `Atomic.fetch_and_add a n` | `n`을 더하고 **더하기 전의 값** 반환 |
| `Atomic.compare_and_set a seen v` | 현재 값이 `seen`일 때만 `v`로 교체하고 성공 여부(`bool`) 반환 |

### 해결책 2: `Mutex.protect` (임계 구역 보호)

여러 필드를 한꺼번에 갱신하거나 `Hashtbl`, `Buffer` 같은 가변 자료구조를 여러 도메인에서 공유해야 할 때는 `Mutex`를 사용합니다. OCaml 5.1+의 `Mutex.protect`는 예외가 발생해도 자동으로 락을 해제해 줍니다.

```ocaml
let () =
  let m = Mutex.create () in
  let log = ref [] in
  let append msg =
    Mutex.protect m (fun () ->
      log := msg :: !log)
  in
  let d1 = Domain.spawn (fun () -> append "도메인 1 완료") in
  let d2 = Domain.spawn (fun () -> append "도메인 2 완료") in
  Domain.join d1;
  Domain.join d2;
  Mutex.protect m (fun () ->
    List.iter print_endline (List.rev !log))
```

> **참고**: 성능과 단순성을 모두 잡는 가장 좋은 방법은 **도메인 간 공유 상태를 아예 없애는 것**입니다. 각 도메인이 독립된 불변 데이터를 받아 지역적으로 계산하고, `Domain.join` 시점에만 결과를 합치세요. 도메인별 지역 상태가 꼭 필요하다면 `Domain.DLS`(Domain-Local Storage)를 활용할 수 있습니다.

---

## 15.4 대수적 이펙트(Effect Handlers) 기초

OCaml 5의 또 다른 핵심 혁신은 **대수적 이펙트 핸들러(Algebraic Effect Handlers)**입니다. 이펙트는 한 문장으로 **"재개 가능한 예외(resumable exception)"**라고 이해할 수 있습니다.

- **예외(`raise`)**: 현재 호출 스택을 버리고 상위 `try ... with` 핸들러로 점프합니다. 다시 돌아올 수 없습니다.
- **이펙트(`Effect.perform`)**: 현재 실행 상태(**컨티뉴에이션, continuation**)를 일시 정지해 상위 핸들러에 넘깁니다. 핸들러는 필요한 작업을 처리한 뒤 **`continue k v`**를 호출해 정확히 중단되었던 지점으로 값을 돌려주며 실행을 이어갈 수 있습니다.

### 첫 번째 이펙트: 로깅(Log) 이펙트

`Effect` 모듈은 확장 가능 GADT 타입 `'a Effect.t`를 제공합니다.

```ocaml
open Effect
open Effect.Deep

(* 1. 이펙트 선언: string을 전달하고 unit을 돌려받음 *)
type _ Effect.t += Log : string -> unit Effect.t

let log msg = perform (Log msg)

(* 2. 이펙트를 사용하는 비즈니스 로직 (로깅 방식을 모름!) *)
let compute x =
  log (Printf.sprintf "입력값: %d" x);
  let y = x * 2 in
  log (Printf.sprintf "중간 결과: %d" y);
  y + 1

(* 3. 핸들러 1: 콘솔에 즉시 출력 *)
let run_with_console f =
  try_with f ()
    { effc = fun (type a) (eff : a t) ->
        match eff with
        | Log msg ->
          Some (fun (k : (a, _) continuation) ->
            Printf.printf "[LOG] %s\n" msg;
            continue k ())
        | _ -> None }

(* 4. 핸들러 2: 로그를 리스트로 수집 *)
let run_collecting_logs f =
  let logs = ref [] in
  let result =
    try_with f ()
      { effc = fun (type a) (eff : a t) ->
          match eff with
          | Log msg ->
            Some (fun (k : (a, _) continuation) ->
              logs := msg :: !logs;
              continue k ())
          | _ -> None }
  in
  (result, List.rev !logs)

let () =
  let r1 = run_with_console (fun () -> compute 10) in
  Printf.printf "결과 1: %d\n\n" r1;
  let r2, captured = run_collecting_logs (fun () -> compute 20) in
  Printf.printf "결과 2: %d, 수집된 로그 수: %d\n" r2 (List.length captured)
```

실행 결과:

```text
[LOG] 입력값: 10
[LOG] 중간 결과: 20
결과 1: 21

결과 2: 41, 수집된 로그 수: 2
```

핵심은 `compute` 함수가 **어떻게 로깅할지 전혀 알지 못한다**는 점입니다. 같은 비즈니스 로직에 서로 다른 핸들러를 끼우는 것만으로 콘솔 출력, 파일 저장, 테스트용 로그 수집, 심지어 로그 무시를 자유롭게 바꿀 수 있습니다.

### `try_with` vs `match_with`

- `Effect.Deep.try_with f x { effc }`: 정상 반환값과 예외는 그대로 통과시키고 이펙트만 가로챕니다.
- `Effect.Deep.match_with f x { retc; exnc; effc }`: 정상 반환값(`retc`), 예외(`exnc`), 이펙트(`effc`)를 모두 명시적으로 제어합니다.
- `discontinue k exn`: 컨티뉴에이션을 정상 재개하는 대신 중단 지점에 예외를 주입합니다.

### 두 번째 이펙트: 초간단 협력적 스케줄러(`Yield` / `Fork`)

이펙트의 진가는 사용자 수준 **코루틴(coroutine)과 스케줄러**를 단 수십 줄의 순수 OCaml 코드로 구현할 수 있다는 데 있습니다.

```ocaml
open Effect
open Effect.Deep

type _ Effect.t +=
  | Yield : unit Effect.t
  | Fork : (unit -> unit) -> unit Effect.t

let yield () = perform Yield
let fork f = perform (Fork f)

let run main =
  let queue = Queue.create () in
  let enqueue k = Queue.push k queue in
  let dequeue () =
    if Queue.is_empty queue then ()
    else
      let task = Queue.pop queue in
      task ()
  in
  let rec spawn f =
    match_with f ()
      { retc = (fun () -> dequeue ());
        exnc = (fun exn -> raise exn);
        effc = fun (type a) (eff : a t) ->
          match eff with
          | Yield ->
            Some (fun (k : (a, _) continuation) ->
              enqueue (fun () -> continue k ());
              dequeue ())
          | Fork g ->
            Some (fun (k : (a, _) continuation) ->
              enqueue (fun () -> continue k ());
              spawn g)
          | _ -> None }
  in
  spawn main

let () =
  run (fun () ->
    fork (fun () ->
      for i = 1 to 3 do
        Printf.printf "작업 A - %d\n" i;
        yield ()
      done);
    fork (fun () ->
      for i = 1 to 3 do
        Printf.printf "작업 B - %d\n" i;
        yield ()
      done))
```

실행 결과:

```text
작업 B - 1
작업 A - 1
작업 B - 2
작업 A - 2
작업 B - 3
작업 A - 3
```

두 작업이 운영체제 스레드를 하나도 추가로 만들지 않고도 번갈아 가며 협력적으로 실행되었습니다! OCaml 5의 차세대 비동기 I/O 프레임워크인 **Eio**도 바로 이 원리 위에 구축되어 있습니다.

### 원샷 컨티뉴에이션(One-Shot Continuation) 제약

OCaml 5의 컨티뉴에이션 `k`는 **정확히 한 번만** 재개(`continue` 또는 `discontinue`)할 수 있습니다. 같은 `k`를 두 번 호출하면 런타임 예외 `Effect.Continuation_already_resumed`가 발생합니다. 이는 스택 복사 비용을 없애고 C/네이티브 수준의 높은 성능을 유지하기 위한 의도된 설계입니다.

---

## 15.5 OCaml 5 실전 생태계 라이브러리

저수준 `Domain`과 `Effect`를 직접 다루는 것은 원리를 이해하는 데 매우 유익하지만, 실제 애플리케이션에서는 검증된 상위 라이브러리를 사용하는 것이 훨씬 안전하고 생산적입니다.

| 라이브러리 | 목적 | 특징 |
| --- | --- | --- |
| **`Domainslib`** | 데이터 병렬성 | 작업 큐(Task pool), `parallel_for`, `parallel_scan` 등 제공 |
| **`Eio`** | 구조적 동시성 & I/O | 이펙트 기반 비동기 파일·네트워크 I/O, 취소·타임아웃 자동 관리 |
| **`Moonpool`** | 스레드/도메인 풀 | 다양한 작업 스케줄러와 `Fut`(Future) 추상화 제공 |

예를 들어 멀티코어 웹 서버나 CLI 도구를 만든다면 `Eio`로 동시 I/O를 다루고, CPU 집약적인 계산만 `Domainslib` 또는 `Domain`으로 위임하는 조합이 OCaml 5의 대표적인 아키텍처입니다.

---

## 요약

- OCaml 5는 전역 런타임 락을 제거하여 진정한 멀티코어 병렬성(`Domain`)과 대수적 이펙트 핸들러(`Effect`)를 표준으로 제공합니다.
- `Domain.spawn`과 `Domain.join`으로 CPU 바운드 작업을 여러 코어에 분할해 실행하며, 코어 수(`Domain.recommended_domain_count ()`)에 맞춰 청크를 나누는 것이 좋습니다.
- 여러 도메인이 공유하는 가변 상태는 일반 `ref` 대신 `Atomic` 또는 `Mutex.protect`로 보호해야 데이터 레이스를 막을 수 있습니다.
- `Effect.Deep`의 `try_with` / `match_with`와 `Effect.perform`을 사용하면 로깅, 상태 주입, 코루틴 스케줄러 같은 재개 가능한 제어 흐름을 간결하게 표현할 수 있습니다.
- 실무에서는 저수준 프리미티브 대신 `Domainslib`, `Eio` 같은 상위 라이브러리를 활용하는 것을 권장합니다.

---

## 연습문제

1. `Domain.spawn`과 `Domain.join`을 사용해 큰 `int array`의 최댓값을 2개 이상의 도메인으로 나누어 병렬 계산하는 `parallel_max : int array -> int` 함수를 작성해 보세요.
2. `Atomic.compare_and_set`을 사용해 현재 값보다 큰 새 값이 들어올 때만 최댓값을 갱신하는 원자적 함수 `atomic_max : int Atomic.t -> int -> unit`을 구현해 보세요.
3. `type _ Effect.t += Ask : int Effect.t` 이펙트를 선언하고, `Ask`를 호출하면 고정된 환경 값(예: 세율 또는 배수)을 돌려주는 핸들러 `run_reader : int -> (unit -> 'a) -> 'a`를 작성해 보세요.
4. `type _ Effect.t += Get : int Effect.t | Put : int -> unit Effect.t` 이펙트를 선언하고, 정수 상태를 읽고 쓸 수 있는 `run_state : init:int -> (unit -> 'a) -> 'a * int` 핸들러를 구현해 보세요.
5. 15.4절의 로그 이펙트 예제에서 `continue k ()`를 일부러 두 번 호출하면 어떤 예외가 발생하는지 확인하고, 왜 OCaml 5가 원샷 컨티뉴에이션을 채택했는지 설명해 보세요.

---

📖 [◀ 이전: 14장. 문자열, 파일 입출력과 정규표현식](ch14-문자열파일입출력.md) | [목차](00-목차.md) | [다음: 16장. dune 프로젝트 구성과 테스트(Alcotest) ▶](ch16-dune과테스트.md)
