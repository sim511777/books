# 8장. option과 result로 안전한 에러 처리

📖 [◀ 이전: 7장. 배리언트(Variant)와 패턴 매칭](ch07-배리언트와패턴매칭.md) | [목차](00-목차.md) | [다음: 9장. 모듈(module)과 시그니처(sig) ▶](ch09-모듈과시그니처.md)

---

Java, C, JavaScript 같은 언어에서는 "값이 없음"을 `null`이나 `undefined`로 표현하다가 런타임에 `NullPointerException`이나 `TypeError`를 맞닥뜨리곤 합니다. C.A.R. Hoare가 `null`을 가리켜 "10억 달러짜리 실수(billion-dollar mistake)"라고 부른 이유도 바로 타입 시스템이 값의 부재를 강제하지 못하기 때문입니다.

OCaml에는 `null`이 없습니다. 대신 7장에서 배운 **배리언트**를 활용해 값이 없을 수 있음을 타입 자체에 명시하는 **`option`**, 그리고 실패의 이유(에러 값)까지 함께 담아 돌려주는 **`result`** 를 표준 라이브러리에서 제공합니다. 덕분에 컴파일러가 모든 호출부에서 실패 케이스 처리를 잊지 않도록 지켜 줍니다.

## 1. `'a option`: 값이 있거나, 없거나

표준 라이브러리에 정의된 `option` 타입은 놀라울 정도로 단순한 두 가지 생성자를 가진 배리언트입니다.

```ocaml
type 'a option =
  | None
  | Some of 'a
```

`int option`은 "정수가 하나 있거나(`Some n`), 없다(`None`)"는 뜻입니다. 중요한 점은 `int`와 `int option`이 **전혀 다른 타입**이라는 것입니다. 따라서 `option` 값을 꺼내 쓰기 전에는 반드시 `None`인 경우를 먼저 처리해야 합니다.

```ocaml
let safe_div a b =
  if b = 0 then None
  else Some (a / b)
;;
(* val safe_div : int -> int -> int option = <fun> *)

safe_div 10 2;;
(* - : int option = Some 5 *)

safe_div 10 0;;
(* - : int option = None *)
```

`safe_div`의 반환값에 바로 `1`을 더하려고 하면 컴파일 오류가 발생합니다.

```ocaml
safe_div 10 2 + 1;;
(* Error: This expression has type int option
   but an expression was expected of type int *)
```

### 표준 라이브러리의 `_opt` 함수들

과거 OCaml 함수 중에는 실패 시 예외(`Not_found`, `Failure`)를 던지는 함수가 많았지만, 최신 OCaml 표준 라이브러리는 예외 대신 `option`을 반환하는 `_opt` 계열 함수를 함께 제공합니다.

| 예외를 던지는 함수 | 안전한 `_opt` 대안 | 반환 타입 |
| --- | --- | --- |
| `int_of_string` | `int_of_string_opt` | `int option` |
| `float_of_string` | `float_of_string_opt` | `float option` |
| `List.find` | `List.find_opt` | `'a option` |
| `List.assoc` | `List.assoc_opt` | `'b option` |
| `List.nth` | `List.nth_opt` | `'a option` |
| `Hashtbl.find` | `Hashtbl.find_opt` | `'b option` |
| `Sys.getenv` | `Sys.getenv_opt` | `string option` |

일상적인 입력 검증이나 탐색에서는 예외 대신 `_opt` 함수를 사용하는 것이 훨씬 안전합니다.

## 2. `Option` 모듈로 깔끔하게 조합하기

매번 `match ... with | None -> None | Some x -> ...`를 반복해서 쓰면 코드가 쉽게 깊어지고 지저분해집니다. OCaml 표준 라이브러리의 `Option` 모듈은 이런 보일러플레이트를 없애는 고차 함수들을 제공합니다.

### Option.map: 값이 있을 때만 변환

`Option.map : ('a -> 'b) -> 'a option -> 'b option`은 `Some x`면 `Some (f x)`로, `None`이면 그대로 `None`을 유지합니다.

```ocaml
let doubled =
  int_of_string_opt "21"
  |> Option.map (fun n -> n * 2)
;;
(* val doubled : int option = Some 42 *)

let invalid =
  int_of_string_opt "oops"
  |> Option.map (fun n -> n * 2)
;;
(* val invalid : int option = None *)
```

### Option.bind: `option`을 반환하는 함수 연쇄

변환 함수 자체가 `option`을 반환할 때는 `Option.map`을 쓰면 `int option option`처럼 중첩됩니다. 이때는 `Option.bind : 'a option -> ('a -> 'b option) -> 'b option`을 사용해 평탄하게 연결합니다.

```ocaml
let parse_and_recip s =
  match int_of_string_opt s with
  | None -> None
  | Some n -> safe_div 100 n
;;

(* Option.bind 사용 *)
let parse_and_recip' s =
  Option.bind (int_of_string_opt s) (fun n -> safe_div 100 n)
;;
```

### Option.value와 Option.fold

최종적으로 `option`을 일반 값으로 풀 때는 기본값을 지정하는 `Option.value`를 자주 씁니다.

```ocaml
let port =
  Sys.getenv_opt "PORT"
  |> fun s -> Option.bind s int_of_string_opt
  |> Option.value ~default:8080
;;
(* val port : int = 8080  (환경 변수 PORT가 없거나 숫자가 아닐 때) *)
```

그 외 유용한 `Option` 함수들은 다음과 같습니다.

- `Option.is_some : 'a option -> bool` / `Option.is_none : 'a option -> bool`
- `Option.to_list : 'a option -> 'a list` (`Some x -> [x]`, `None -> []`)
- `Option.iter : ('a -> unit) -> 'a option -> unit`
- `Option.get : 'a option -> 'a` (`None`일 때 `Invalid_argument` 예외를 던지므로 **반드시 피하거나 안전이 보장될 때만 사용**하세요)

## 3. `('a, 'e) result`: 실패의 이유까지 담기

`option`은 "실패했다(`None`)"는 사실은 알려 주지만, **"왜 실패했는지"** 는 표현하지 못합니다. 예를 들어 문자열을 파싱해 나이를 검증하는 함수는 다음 두 가지 실패를 구분하고 싶을 수 있습니다.

- 숫자 형식이 아님
- 음수이거나 허용 범위를 벗어남

이럴 때 표준 라이브러리의 `result` 타입을 사용합니다.

```ocaml
type ('a, 'e) result =
  | Ok of 'a
  | Error of 'e
```

`'a`는 성공 시 담기는 값의 타입이고, `'e`는 실패 시 담기는 에러 값의 타입입니다. `'e`에는 단순한 `string`을 넣을 수도 있지만, 7장에서 배운 **커스텀 배리언트**를 넣으면 호출자가 에러 종류별로 안전하게 패턴 매칭할 수 있습니다.

```ocaml
type age_error =
  | Not_a_number of string
  | Out_of_range of int
;;

let parse_age s =
  match int_of_string_opt s with
  | None -> Error (Not_a_number s)
  | Some n when n < 0 || n > 150 -> Error (Out_of_range n)
  | Some n -> Ok n
;;
(* val parse_age : string -> (int, age_error) result = <fun> *)

parse_age "25";;
(* - : (int, age_error) result = Ok 25 *)

parse_age "abc";;
(* - : (int, age_error) result = Error (Not_a_number "abc") *)

parse_age "200";;
(* - : (int, age_error) result = Error (Out_of_range 200) *)
```

에러를 문자열이 아닌 `age_error` 배리언트로 정의한 덕분에, UI 계층에서 에러 메시지를 다국어로 번역하거나 로그 레벨을 나누어 처리할 때도 컴파일러의 완전성 검사를 그대로 받을 수 있습니다.

## 4. `Result` 모듈과 바인딩 연산자(`let*`)

`Result` 모듈은 `Option`과 거의 대칭되는 함수들을 제공합니다.

- `Result.map : ('a -> 'b) -> ('a, 'e) result -> ('b, 'e) result`
- `Result.map_error : ('e -> 'f) -> ('a, 'e) result -> ('a, 'f) result`
- `Result.bind : ('a, 'e) result -> ('a -> ('b, 'e) result) -> ('b, 'e) result`
- `Result.value : ('a, 'e) result -> default:'a -> 'a`
- `Result.to_option : ('a, 'e) result -> 'a option`
- `Option.to_result : none:'e -> 'a option -> ('a, 'e) result`

여러 단계의 검증을 연속으로 연결할 때, 중첩된 `match` 문은 금세 깊은 들여쓰기 피라미드를 만듭니다. OCaml 4.08부터 도입된 **바인딩 연산자(binding operator) `let*`** 를 사용하면 Rust의 `?` 연산자나 Haskell의 `do`-notation처럼 실패 가능한 코드를 위에서 아래로 평평하게 작성할 수 있습니다.

```ocaml
let ( let* ) = Result.bind

type signup_error =
  | Empty_name
  | Invalid_email of string
  | Bad_age of age_error
;;

type member = {
  name : string;
  email : string;
  age : int;
};;

let validate_name name =
  let trimmed = String.trim name in
  if trimmed = "" then Error Empty_name else Ok trimmed
;;

let validate_email email =
  if String.contains email '@' then Ok email
  else Error (Invalid_email email)
;;

let signup ~name ~email ~age_str =
  let* name = validate_name name in
  let* email = validate_email email in
  let* age = parse_age age_str |> Result.map_error (fun e -> Bad_age e) in
  Ok { name; email; age }
;;
```

`let*`의 동작 원리는 아주 단순합니다.

- 오른쪽 식이 `Ok v`면 `v`를 꺼내 왼쪽 변수에 바인딩하고 다음 줄을 계속 실행합니다.
- 오른쪽 식이 `Error e`면 나머지 줄을 모두 건너뛰고 **즉시 `Error e`를 반환(단락 평가, short-circuit)** 합니다.

```ocaml
signup ~name:"  지민 " ~email:"jimin@example.com" ~age_str:"29";;
(* - : (member, signup_error) result =
   Ok {name = "지민"; email = "jimin@example.com"; age = 29} *)

signup ~name:"지민" ~email:"invalid-email" ~age_str:"29";;
(* - : (member, signup_error) result = Error (Invalid_email "invalid-email") *)

signup ~name:"지민" ~email:"jimin@example.com" ~age_str:"999";;
(* - : (member, signup_error) result = Error (Bad_age (Out_of_range 999)) *)
```

`let*`는 `Option.bind`와도 똑같이 정의해 쓸 수 있습니다. 단, 같은 스코프에서는 하나의 `let*`만 활성화되므로 실무에서는 보통 모듈 안(`let open Result.Syntax in` 등)에서 국소적으로 열어 사용합니다.

## 5. 실무 패턴: 리스트와 `result` 결합하기

파일의 여러 줄을 파싱하는 등 리스트의 모든 원소에 실패 가능한 함수를 적용해 **"하나라도 실패하면 첫 에러를 반환하고, 모두 성공하면 결과 리스트를 반환"** 해야 하는 경우가 자주 있습니다.

```ocaml
let ( let* ) = Result.bind

let traverse_result f lst =
  let rec aux acc = function
    | [] -> Ok (List.rev acc)
    | h :: t ->
        let* v = f h in
        aux (v :: acc) t
  in
  aux [] lst
;;

traverse_result parse_age ["12"; "34"; "56"];;
(* - : (int list, age_error) result = Ok [12; 34; 56] *)

traverse_result parse_age ["12"; "oops"; "56"];;
(* - : (int list, age_error) result = Error (Not_a_number "oops") *)
```

꼬리 재귀로 작성했기 때문에 수만 줄짜리 입력도 스택 안전하게 처리하며, 첫 에러를 만나는 즉시 순회를 멈춥니다.

## 6. `option` vs `result` vs 예외(Exception) 선택 기준

OCaml은 예외(`raise`, `try ... with`)도 지원하지만(13장에서 자세히 다룹니다), 모든 상황에 예외를 쓰면 어떤 함수가 실패할 수 있는지 타입 시그니처만 봐서는 알 수 없게 됩니다. 아래 기준을 기억하면 선택이 명확해집니다.

| 도구 | 언제 사용하는가? | 대표 예시 |
| --- | --- | --- |
| `'a option` | 실패 원인이 자명하고 "있음/없음"만 중요할 때 | 리스트 탐색, 맵 키 조회, 선택적 설정값 |
| `('a, 'e) result` | 실패 원인을 호출자가 구분하거나 보고해야 할 때 | 파싱, 입력 검증, 파일/네트워크 요청 실패 |
| 예외(`exception`) | 복구 불가능한 버그나 내부 제어 흐름 탈출 | 배열 범위 초과, 불변식 위반(`assert`) |

> **참고**: 다른 모듈에 공개하는 함수의 시그니처에 `option`이나 `result`를 노출하면, 그 함수를 쓰는 모든 동료 개발자와 미래의 내가 실패 케이스를 컴파일 시점에 처리하도록 강제할 수 있습니다. 예외는 정말 예외적인 상황에만 아껴 두세요.

## 7. 2부를 마치며

여기까지 3장부터 8장까지의 여정으로 OCaml 핵심 타입 시스템의 기반을 모두 다졌습니다.

- 불변 값과 타입 추론(3장)
- 함수, 커링과 재귀(4장)
- 리스트, 튜플과 고차 함수(5장)
- 이름 기반 곱 타입인 레코드(6장)
- 합 타입 배리언트와 패턴 매칭(7장)
- `null` 없는 안전한 에러 처리 `option` / `result`(8장)

이제 3부(9~12장)에서는 이 기반 위에 대규모 프로그램을 깔끔하게 구조화하고 추상화하는 OCaml만의 강력한 무기인 **모듈(module), 시그니처(sig), 추상 타입, 펑터(Functor)** 를 본격적으로 탐구합니다.

---

## 요약

- OCaml에는 `null`이 없으며, 값의 부재는 **`'a option` (`Some of 'a | None`)** 으로 명시합니다.
- 표준 라이브러리의 `_opt` 계열 함수(`int_of_string_opt`, `List.find_opt`, `Sys.getenv_opt` 등)를 사용하면 예외 없이 안전하게 결과를 다룰 수 있습니다.
- 실패 원인까지 전달해야 할 때는 **`('a, 'e) result` (`Ok of 'a | Error of 'e`)** 를 사용하세요. `'e`에 커스텀 배리언트를 쓰면 에러 처리도 완전성 검사를 받습니다.
- `Option.map`, `Option.bind`, `Result.map`, `Result.map_error`, `Result.bind`와 **바인딩 연산자 `let*`** 를 사용하면 중첩된 `match` 문 없이 실패 가능한 계산을 간결하게 이어 붙일 수 있습니다.
- `Option.get`처럼 내부에서 예외를 던지는 함수는 가급적 피하고 `match` 또는 `Option.value ~default:...`를 사용하세요.
- 실패 원인이 자명하면 `option`, 원인을 보고해야 하면 `result`, 복구 불가능한 프로그래밍 버그에만 예외를 쓰는 것이 좋은 OCaml 설계입니다.

## 연습문제

1. **안전한 리스트 연산**: 빈 리스트일 때 `None`을 반환하는 `safe_head : 'a list -> 'a option`과 마지막 원소를 반환하는 `safe_last : 'a list -> 'a option`을 작성하세요.
2. **Option 체이닝**: `(string * string) list` 형태의 환경 설정 목록에서 `"PORT"` 키를 찾아 정수로 파싱한 뒤 `1024..65535` 범위인지 확인하고, 실패 시 `8080`을 기본값으로 돌려주는 함수 `get_port`를 `List.assoc_opt`, `Option.bind`, `Option.value`로 작성하세요.
3. **Result와 커스텀 에러**: 비밀번호를 검증하는 `validate_password : string -> (string, pw_error) result`를 작성하세요. `pw_error` 배리언트는 `Too_short of int`, `Missing_digit`, `Has_whitespace` 세 가지 생성자를 가져야 합니다.
4. **바인딩 연산자**: `let ( let* ) = Result.bind`를 사용해 `"12,34"` 형태의 문자열을 쉼표로 분리하고 두 정수로 파싱한 뒤, 첫 번째 수를 두 번째 수로 나눈 몫을 `result`로 반환하는 `parse_and_div : string -> (int, string) result`를 작성하세요.
5. **일괄 검증**: 본문의 `traverse_result`와 비슷한 아이디어로, **첫 에러에서 멈추지 않고 모든 에러를 리스트로 모아서 반환**하는 `partition_results : ('a, 'e) result list -> 'a list * 'e list` 함수를 꼬리 재귀로 작성하세요.

---

📖 [◀ 이전: 7장. 배리언트(Variant)와 패턴 매칭](ch07-배리언트와패턴매칭.md) | [목차](00-목차.md) | [다음: 9장. 모듈(module)과 시그니처(sig) ▶](ch09-모듈과시그니처.md)
