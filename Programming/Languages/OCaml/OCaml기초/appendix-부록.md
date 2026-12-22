# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 미니 마크다운/설정 파서 CLI](ch18-실전프로젝트파서CLI.md) | [목차](00-목차.md)

---

이 부록은 OCaml 5 코드를 작성하거나 읽을 때 옆에 두고 바로 찾아볼 수 있는 빠른 참고 자료입니다. 핵심 문법 치트시트, 표준 라이브러리 `List` · `Option` · `Result` 주요 함수 표, Haskell과 OCaml의 비교, 그리고 다음 단계 학습을 위한 참고 자료를 정리했습니다.

## A. OCaml 문법 치트시트

### A.1 바인딩, 함수, 연산자

```ocaml
(* 값 바인딩 (불변) *)
let x = 42
let y = x + 1 in y * 2

(* 기본 연산자 주의: 정수와 실수 연산자가 분리되어 있습니다 *)
let i = 1 + 2 * 3 - 4 / 2       (* int *)
let f = 1.0 +. 2.0 *. 3.0       (* float *)
let s = "Hello, " ^ "OCaml!"    (* 문자열 결합 *)
let eq_val = (1 = 1)            (* 구조적 동등 비교 *)
let eq_phy = (x == x)           (* 물리적(참조) 동일 비교 *)

(* 함수 정의 (자동 커링) *)
let add a b = a + b
let inc = add 1                 (* 부분 적용 *)
let dbl = fun n -> n * 2        (* 익명 함수 *)

(* 재귀 함수와 상호 재귀 *)
let rec fact n = if n <= 1 then 1 else n * fact (n - 1)
let rec is_even n = if n = 0 then true else is_odd (n - 1)
and is_odd n = if n = 0 then false else is_even (n - 1)

(* 레이블 인자와 선택적 인자 *)
let greet ~name ?(punctuation = "!") () =
  "안녕, " ^ name ^ punctuation

(* 파이프라인 연산자 *)
let total =
  [ 1; 2; 3; 4 ]
  |> List.filter (fun n -> n mod 2 = 0)
  |> List.map (fun n -> n * n)
  |> List.fold_left ( + ) 0
```

### A.2 타입 정의와 패턴 매칭

```ocaml
(* 타입 별칭 *)
type user_id = int

(* 레코드 *)
type user = {
  id : user_id;
  name : string;
  mutable score : int;
}
let u = { id = 1; name = "Min"; score = 10 }
let u2 = { u with name = "Ji" }   (* 함수형 갱신 *)

(* 배리언트(대수적 데이터 타입) *)
type shape =
  | Circle of float
  | Rect of float * float

(* 패턴 매칭 + 가드 *)
let area = function
  | Circle r when r >= 0.0 -> Float.pi *. r *. r
  | Rect (w, h) -> w *. h
  | _ -> 0.0

(* 다형성 배리언트 *)
let status_code = function
  | `Ok -> 200
  | `Not_found -> 404
```

### A.3 가변 상태, 예외, 바인딩 연산자

```ocaml
(* 참조(ref) *)
let counter = ref 0
let () = counter := !counter + 1

(* 배열(array) *)
let arr = [| 10; 20; 30 |]
let () = arr.(0) <- 99

(* 예외 *)
exception Empty_input
let head_exn = function
  | x :: _ -> x
  | [] -> raise Empty_input

(* result 바인딩 연산자 *)
let ( let* ) = Result.bind
let safe_div a b = if b = 0 then Error "0 나눗셈" else Ok (a / b)
let calc a b c =
  let* x = safe_div a b in
  safe_div x c
```

### A.4 모듈, 시그니처, 펑터, OCaml 5 멀티코어

```ocaml
module type SHOW = sig
  type t
  val show : t -> string
end

module MakePair (A : SHOW) (B : SHOW) = struct
  type t = A.t * B.t
  let show (a, b) = "(" ^ A.show a ^ ", " ^ B.show b ^ ")"
end

(* OCaml 5 Domain 병렬 실행 *)
let parallel_sum () =
  let d = Domain.spawn (fun () -> 1 + 2 + 3) in
  Domain.join d
```

---

## B. List · Option · Result 주요 함수

### B.1 `List` 모듈

| 함수 | 시그니처 | 설명 |
| :--- | :--- | :--- |
| `List.length` | `'a list -> int` | 리스트 원소 개수를 반환합니다. |
| `List.hd` / `List.tl` | `'a list -> 'a` / `'a list` | 첫 원소/나머지 리스트 (빈 리스트에서 예외 발생). |
| `List.rev` | `'a list -> 'a list` | 리스트를 역순으로 뒤집습니다. (꼬리 재귀) |
| `List.map` | `('a -> 'b) -> 'a list -> 'b list` | 각 원소에 함수를 적용해 새 리스트를 만듭니다. |
| `List.filter` | `('a -> bool) -> 'a list -> 'a list` | 조건을 만족하는 원소만 남깁니다. |
| `List.filter_map` | `('a -> 'b option) -> 'a list -> 'b list` | `Some v`만 꺼내 변환과 필터링을 한 번에 수행합니다. |
| `List.fold_left` | `('acc -> 'a -> 'acc) -> 'acc -> 'a list -> 'acc` | 왼쪽부터 누적 계산합니다. (꼬리 재귀, 권장) |
| `List.fold_right` | `('a -> 'acc -> 'acc) -> 'a list -> 'acc -> 'acc` | 오른쪽부터 누적 계산합니다. (큰 리스트에서 스택 주의) |
| `List.find_opt` | `('a -> bool) -> 'a list -> 'a option` | 조건에 맞는 첫 원소를 `option`으로 반환합니다. |
| `List.assoc_opt` | `'a -> ('a * 'b) list -> 'b option` | 연관 리스트에서 키를 찾아 `option`으로 반환합니다. |
| `List.concat` | `'a list list -> 'a list` | 중첩 리스트를 한 단계 평탄화합니다. |
| `List.sort` | `('a -> 'a -> int) -> 'a list -> 'a list` | 비교 함수로 정렬한 새 리스트를 반환합니다. |
| `List.exists` / `List.for_all` | `('a -> bool) -> 'a list -> bool` | 하나라도/모두 조건을 만족하는지 확인합니다. |
| `List.iter` | `('a -> unit) -> 'a list -> unit` | 부수 효과를 위해 각 원소를 순회합니다. |

### B.2 `Option` 모듈

| 함수 | 시그니처 | 설명 |
| :--- | :--- | :--- |
| `Option.some` | `'a -> 'a option` | 값을 `Some`으로 감쌉니다. |
| `Option.none` | `'a option` | `None` 값입니다. |
| `Option.value` | `'a option -> default:'a -> 'a` | `Some x`면 `x`, `None`이면 `default`를 반환합니다. |
| `Option.get` | `'a option -> 'a` | 값을 꺼내며 `None`이면 예외를 던집니다. (가급적 매칭 권장) |
| `Option.map` | `('a -> 'b) -> 'a option -> 'b option` | `Some x`일 때만 함수를 적용합니다. |
| `Option.bind` | `'a option -> ('a -> 'b option) -> 'b option` | `option`을 반환하는 함수를 체이닝합니다. |
| `Option.join` | `'a option option -> 'a option` | 중첩된 `option`을 한 단계 벗깁니다. |
| `Option.fold` | `none:'a -> some:('b -> 'a) -> 'b option -> 'a` | `None`/`Some`을 하나의 결과 타입으로 접습니다. |
| `Option.to_result` | `none:'e -> 'a option -> ('a, 'e) result` | `option`을 `result`로 변환합니다. |
| `Option.is_some` / `is_none` | `'a option -> bool` | 값의 존재 여부를 판별합니다. |

### B.3 `Result` 모듈

| 함수 | 시그니처 | 설명 |
| :--- | :--- | :--- |
| `Result.ok` / `Result.error` | `'a -> ('a, 'e) result` / `'e -> ('a, 'e) result` | `Ok` 또는 `Error` 값을 생성합니다. |
| `Result.map` | `('a -> 'b) -> ('a, 'e) result -> ('b, 'e) result` | `Ok v`일 때만 값을 변환합니다. |
| `Result.map_error` | `('e -> 'f) -> ('a, 'e) result -> ('a, 'f) result` | `Error e`일 때만 오류 타입을 변환합니다. |
| `Result.bind` | `('a, 'e) result -> ('a -> ('b, 'e) result) -> ('b, 'e) result` | 성공 시 다음 `result` 계산으로 연결합니다 (`let*`). |
| `Result.join` | `(('a, 'e) result, 'e) result -> ('a, 'e) result` | 중첩된 `result`를 한 단계 평탄화합니다. |
| `Result.value` | `('a, 'e) result -> default:'a -> 'a` | `Ok v`면 `v`, `Error _`면 `default`를 반환합니다. |
| `Result.get_ok` | `('a, 'e) result -> 'a` | `Ok` 값을 꺼내며 `Error`면 예외를 던집니다. |
| `Result.fold` | `ok:('a -> 'c) -> error:('e -> 'c) -> ('a, 'e) result -> 'c` | 성공/실패를 단일 값으로 합칩니다. |
| `Result.to_option` | `('a, 'e) result -> 'a option` | `Ok v`는 `Some v`, `Error _`는 `None`으로 변환합니다. |
| `Result.is_ok` / `is_error` | `('a, 'e) result -> bool` | 성공/실패 여부를 판별합니다. |

---

## C. Haskell ↔ OCaml 비교

두 언어는 모두 Hindley-Milner 기반 정적 타입 추론과 대수적 데이터 타입을 갖춘 함수형 언어이지만, **평가 전략**, **부수 효과 철학**, **추상화 메커니즘**에서 뚜렷한 차이를 보입니다.

| 항목 | Haskell | OCaml 5 |
| :--- | :--- | :--- |
| **평가 전략** | 지연 평가(Lazy) 기본 | 즉시 평가(Strict / Call-by-value) 기본 |
| **순수성 / 부수 효과** | 순수 함수형 (`IO`, 모나드로 효과 격리) | 실용적 다중 패러다임 (`ref`, 배열, 예외, 이펙트 핸들러 직접 허용) |
| **추상화 핵심** | 타입 클래스(Typeclass) | 모듈, 시그니처, 펑터(Functor) (1급 모듈 포함) |
| **타입 시그니처 구문** | `add :: Int -> Int -> Int` | `val add : int -> int -> int` (`.mli` 또는 추론) |
| **타입 매개변수 위치** | 접두/후위 (`Maybe a`, `[a]`) | 후위 (`'a option`, `'a list`) |
| **리스트 구분자** | `[1, 2, 3]` / `1 : [2, 3]` | `[1; 2; 3]` / `1 :: [2; 3]` (쉼표는 튜플!) |
| **패턴 매칭 구문** | `case x of ...` | `match x with ...` 또는 `function ...` |
| **모나드 / 체이닝** | `do` 표기법 (`<-`) | 바인딩 연산자 (`let*`) |
| **파일 확장자** | `.hs` | `.ml` (구현), `.mli` (인터페이스) |
| **빌드 / 패키지 도구** | GHC, Cabal, Stack | `dune`, `opam` |
| **멀티코어 / 동시성** | 경량 그린 스레드 + STM | `Domain` 병렬 실행 + 대수적 이펙트(`Eio` 등) |

같은 로직을 두 언어로 나란히 작성해 보면 문법 감각을 빠르게 잡을 수 있습니다.

```haskell
-- Haskell
safeDiv :: Int -> Int -> Either String Int
safeDiv _ 0 = Left "division by zero"
safeDiv a b = Right (a `div` b)

compute :: Int -> Int -> Int -> Either String Int
compute a b c = do
  x <- safeDiv a b
  safeDiv x c
```

```ocaml
(* OCaml 5 *)
let safe_div a b =
  if b = 0 then Error "division by zero"
  else Ok (a / b)

let ( let* ) = Result.bind

let compute a b c =
  let* x = safe_div a b in
  safe_div x c
```

> **참고**: Haskell에 익숙한 개발자가 OCaml로 넘어올 때 가장 자주 하는 실수는 리스트 원소 구분자로 쉼표 `,`를 쓰는 것입니다. OCaml에서 `[1, 2, 3]`은 원소가 1개인 `(int * int * int) list`로 해석됩니다. 리스트에는 항상 세미콜론 `;`을 사용하세요.

---

## D. 참고 자료

### 공식 문서 및 표준 학습서

- **OCaml 공식 웹사이트 & 매뉴얼**: [https://ocaml.org](https://ocaml.org) — 튜토리얼, 표준 라이브러리 API 문서, OCaml 5 멀티코어 및 이펙트 가이드가 최신 상태로 제공됩니다.
- **Real World OCaml (2nd Edition)**: [https://dev.realworldocaml.org](https://dev.realworldocaml.org) — 실무 프로젝트 관점에서 OCaml을 깊게 다루는 대표적인 무료 온라인 서적입니다.
- **OCaml Programming: Correct + Efficient + Beautiful (Cornell CS 3110)**: [https://cs3110.github.io/textbook](https://cs3110.github.io/textbook) — 자료구조, 모듈, 테스트, 증명까지 체계적으로 다루는 명강의 교재입니다.

### 빌드, 테스트, 핵심 생태계 패키지

- **dune 문서**: [https://dune.readthedocs.io](https://dune.readthedocs.io) — 빌드 설정, `.opam` 자동 생성, 워크스페이스, 포맷팅 레퍼런스입니다.
- **opam 패키지 저장소**: [https://opam.ocaml.org](https://opam.ocaml.org) — 커뮤니티 패키지 검색과 버전 정보를 확인할 수 있습니다.
- **Alcotest**: [https://github.com/mirage/alcotest](https://github.com/mirage/alcotest) — 이 책의 16~18장에서 사용한 단위 테스트 프레임워크입니다.
- **Menhir**: [https://gallium.inria.fr/~fpottier/menhir](https://gallium.inria.fr/~fpottier/menhir) — OCaml용 LR(1) 파서 생성기입니다.
- **Cmdliner**: [https://erratique.ch/software/cmdliner](https://erratique.ch/software/cmdliner) — 매뉴얼 페이지를 자동 생성해 주는 선언적 CLI 파서 라이브러리입니다.
- **Eio**: [https://github.com/ocaml-multicore/eio](https://github.com/ocaml-multicore/eio) — OCaml 5 대수적 이펙트 기반의 구조화된 동시성 I/O 라이브러리입니다.

### 다음 단계 학습 로드맵

1. 18장의 `cfgtool`을 `Cmdliner` + `Alcotest` + `ocamlformat` 조합으로 고도화해 opam 로컬 패키지로 설치해 보세요.
2. 17장의 수식 평가기를 `ocamllex`와 `Menhir`로 다시 구현해 수작업 파서와 파서 생성기의 장단점을 직접 비교해 보세요.
3. OCaml 5의 `Domain`과 `Eio`를 활용해 병렬 파일 처리기나 간단한 비동기 HTTP 클라이언트를 작성해 보세요.

---

## 요약

- 부록 A의 치트시트는 바인딩, 함수, 타입, 패턴 매칭, 가변 상태, 예외, 모듈·펑터, OCaml 5 `Domain`의 핵심 구문을 한곳에 모았습니다.
- 부록 B의 `List` · `Option` · `Result` 표를 활용하면 표준 라이브러리만으로 안전하고 선언적인 데이터 파이프라인을 빠르게 조립할 수 있습니다.
- OCaml은 Haskell과 마찬가지로 강력한 정적 타입 추론을 제공하지만, 즉시 평가·실용적 다중 패러다임·모듈/펑터 중심 추상화라는 뚜렷한 개성을 지닙니다.

## 연습문제

1. 부록 B의 `List.filter_map`을 사용해 `string list`에서 정수로 변환 가능한 항목만 골라 `int list`로 반환하는 함수 `parse_ints : string list -> int list`를 한 줄로 작성해 보세요.
2. `Option.to_result`와 `Result.bind`를 조합해, 연관 리스트 조회(`List.assoc_opt`) 두 번의 결과를 곱하는 함수 `mul_keys`를 작성해 보세요.
3. Haskell의 `maybe 0 (* 2) mx`와 동일한 동작을 OCaml의 `Option.fold`로 작성해 보세요.
4. OCaml에서 `[1, 2, 3]`과 `[1; 2; 3]`의 타입이 `utop`에서 각각 어떻게 추론되는지 직접 확인해 보세요.
5. `dune` + `opam`을 사용해 이 책에서 만든 프로젝트 중 하나를 `release` 프로필로 빌드하고, `ocaml.org`의 `Stdlib` 문서에서 아직 사용해 보지 않은 모듈(`Seq`, `Map.Make`, `Set.Make`)을 하나 골라 5줄짜리 예제를 작성해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 미니 마크다운/설정 파서 CLI](ch18-실전프로젝트파서CLI.md) | [목차](00-목차.md)
