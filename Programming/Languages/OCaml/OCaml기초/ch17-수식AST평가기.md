# 17장. 컴파일러/파서 입문: 수식 AST 평가기

📖 [◀ 이전: 16장. dune 프로젝트 구성과 테스트(Alcotest)](ch16-dune과테스트.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 미니 마크다운/설정 파서 CLI ▶](ch18-실전프로젝트파서CLI.md)

---

OCaml이 컴파일러, 정적 분석기, 인터프리터 개발에 유독 사랑받는 이유는 분명합니다. **배리언트(대수적 데이터 타입)** 로 추상 구문 트리(AST)를 있는 그대로 모델링할 수 있고, **패턴 매칭과 완전성 검사** 덕분에 누락된 구문 경우의 수를 컴파일 시점에 잡아낼 수 있기 때문입니다.

이 장에서는 외부 파서 생성기 없이 순수 OCaml 코드만으로 **미니 수식 언어**의 전체 파이프라인을 직접 만들어 봅니다. 지원하는 기능은 다음과 같습니다.

- 정수 리터럴과 사칙연산(`+`, `-`, `*`, `/`)
- 단항 마이너스(`-x`, `-(1 + 2)`)와 괄호 우선순위
- 연산자 우선순위(`*`, `/`가 `+`, `-`보다 높음)와 좌결합성(`10 - 3 - 2 = (10 - 3) - 2`)
- `let x = 2 + 3 in x * 4` 형태의 지역 변수 바인딩과 정적(어휘적) 스코핑

전체 처리는 컴파일러의 고전적인 3단계 구조를 따릅니다.

```text
입력 문자열 ──► [렉서(Lexer)] ──► 토큰 리스트 ──► [파서(Parser)] ──► AST ──► [평가기(Evaluator)] ──► (int, string) result
```

## 17.1 AST와 토큰 타입 설계하기

먼저 각 단계가 주고받을 데이터 구조를 `lib/ast.ml`과 `lib/token.ml`에 정의한다고 생각해 보겠습니다(이 장의 모든 코드는 하나의 `expr_eval.ml`로 합쳐도 그대로 동작합니다).

```ocaml
(* 토큰: 렉서가 문자열을 쪼갠 최소 의미 단위 *)
type token =
  | Int of int
  | Ident of string
  | Let
  | In
  | Equal
  | Plus
  | Minus
  | Star
  | Slash
  | LParen
  | RParen
  | Eof

(* 이항 연산자 *)
type binop =
  | Add
  | Sub
  | Mul
  | Div

(* 추상 구문 트리(AST) *)
type expr =
  | EInt of int
  | EVar of string
  | ENeg of expr
  | EBinOp of binop * expr * expr
  | ELet of string * expr * expr
```

`expr` 타입만 봐도 이 언어가 어떤 문법 구조를 가지는지 한눈에 읽힙니다. `ELet ("x", EInt 10, EBinOp (Add, EVar "x", EInt 5))`는 `let x = 10 in x + 5`라는 문장을 괄호나 공백 같은 표면 정보 없이 순수한 트리 구조로 표현합니다.

## 17.2 1단계: 렉서(Lexer) 구현하기

렉서의 역할은 입력 문자열을 앞에서부터 훑으며 공백을 건너뛰고, 의미 있는 **토큰 리스트**로 변환하는 것입니다. 에러가 발생할 수 있으므로 반환 타입은 `(token list, string) result`로 설계합니다.

```ocaml
let is_digit c = c >= '0' && c <= '9'

let is_alpha c =
  (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || c = '_'

let is_ident_char c = is_alpha c || is_digit c

let read_while pred s start =
  let len = String.length s in
  let rec loop i =
    if i < len && pred s.[i] then loop (i + 1) else i
  in
  let stop = loop start in
  (String.sub s start (stop - start), stop)

let tokenize input =
  let len = String.length input in
  let rec loop i acc =
    if i >= len then
      Ok (List.rev (Eof :: acc))
    else
      match input.[i] with
      | ' ' | '\t' | '\n' | '\r' -> loop (i + 1) acc
      | '+' -> loop (i + 1) (Plus :: acc)
      | '-' -> loop (i + 1) (Minus :: acc)
      | '*' -> loop (i + 1) (Star :: acc)
      | '/' -> loop (i + 1) (Slash :: acc)
      | '=' -> loop (i + 1) (Equal :: acc)
      | '(' -> loop (i + 1) (LParen :: acc)
      | ')' -> loop (i + 1) (RParen :: acc)
      | c when is_digit c ->
          let num_str, next_i = read_while is_digit input i in
          loop next_i (Int (int_of_string num_str) :: acc)
      | c when is_alpha c ->
          let ident, next_i = read_while is_ident_char input i in
          let tok =
            match ident with
            | "let" -> Let
            | "in" -> In
            | _ -> Ident ident
          in
          loop next_i (tok :: acc)
      | c ->
          Error (Printf.sprintf "위치 %d에서 알 수 없는 문자 '%c'" i c)
  in
  loop 0 []
```

구현 포인트는 두 가지입니다.

1. **꼬리 재귀와 누적기(`acc`)**: 토큰을 `::`로 앞에 쌓아 O(1)에 추가하고, 끝에 `Eof`를 붙인 뒤 `List.rev`로 한 번만 뒤집습니다.
2. **예약어 판별**: `ident`를 먼저 끝까지 읽은 다음 `"let"`, `"in"`과 일치하면 키워드 토큰으로 바꾸고, 그 외에는 일반 식별자 `Ident`로 처리합니다. 덕분에 `letter` 같은 변수명이 `let`과 `ter`로 잘못 쪼개지지 않습니다.

예를 들어 `tokenize "let x = 2 + 3 * (4 - 1) in x"`는 다음과 같은 결과를 반환합니다.

```ocaml
Ok [ Let; Ident "x"; Equal; Int 2; Plus; Int 3; Star; LParen; Int 4; Minus; Int 1; RParen; In; Ident "x"; Eof ]
```

## 17.3 2단계: 재귀 하향 파서(Recursive Descent Parser) 구현하기

이제 토큰 리스트를 받아 연산자 우선순위가 올바르게 반영된 `expr` 트리를 만들어 봅시다. 문법(BNF)을 먼저 정리하면 코드 구조가 자연스럽게 따라옵니다.

```text
expr    ::= "let" IDENT "=" expr "in" expr
          | add

add     ::= mul ( ("+" | "-") mul )*
mul     ::= unary ( ("*" | "/") unary )*
unary   ::= "-" unary
          | primary
primary ::= INT
          | IDENT
          | "(" expr ")"
```

우선순위가 **낮은** 규칙(`add`)이 우선순위가 **높은** 규칙(`mul`)을 호출하도록 배치하면, 곱셈과 나눗셈이 자동으로 트리의 아래쪽(먼저 계산되는 위치)에 놓입니다. 또한 `while`처럼 반복하는 `loop`로 좌측에 트리를 계속 감싸 주면 `10 - 3 - 2`가 `((10 - 3) - 2)`로 좌결합됩니다.

```ocaml
let ( let* ) = Result.bind

(* 파싱 함수의 공통 시그니처:
   token list -> (expr * token list, string) result *)

let rec parse_expr tokens =
  match tokens with
  | Let :: Ident name :: Equal :: rest ->
      let* value_expr, rest1 = parse_expr rest in
      (match rest1 with
       | In :: rest2 ->
           let* body_expr, rest3 = parse_expr rest2 in
           Ok (ELet (name, value_expr, body_expr), rest3)
       | _ ->
           Error "'let' 바인딩 뒤에 'in' 키워드가 필요합니다")
  | Let :: _ ->
      Error "'let' 뒤에는 변수 이름과 '='가 와야 합니다"
  | _ ->
      parse_add tokens

and parse_add tokens =
  let* left, rest = parse_mul tokens in
  let rec loop acc toks =
    match toks with
    | Plus :: r ->
        let* right, r' = parse_mul r in
        loop (EBinOp (Add, acc, right)) r'
    | Minus :: r ->
        let* right, r' = parse_mul r in
        loop (EBinOp (Sub, acc, right)) r'
    | _ -> Ok (acc, toks)
  in
  loop left rest

and parse_mul tokens =
  let* left, rest = parse_unary tokens in
  let rec loop acc toks =
    match toks with
    | Star :: r ->
        let* right, r' = parse_unary r in
        loop (EBinOp (Mul, acc, right)) r'
    | Slash :: r ->
        let* right, r' = parse_unary r in
        loop (EBinOp (Div, acc, right)) r'
    | _ -> Ok (acc, toks)
  in
  loop left rest

and parse_unary tokens =
  match tokens with
  | Minus :: rest ->
      let* operand, rest' = parse_unary rest in
      Ok (ENeg operand, rest')
  | _ ->
      parse_primary tokens

and parse_primary tokens =
  match tokens with
  | Int n :: rest -> Ok (EInt n, rest)
  | Ident name :: rest -> Ok (EVar name, rest)
  | LParen :: rest ->
      let* inner, rest1 = parse_expr rest in
      (match rest1 with
       | RParen :: rest2 -> Ok (inner, rest2)
       | _ -> Error "닫는 괄호 ')'가 누락되었습니다")
  | Eof :: _ ->
      Error "예상치 못한 입력 종료입니다"
  | _ ->
      Error "유효한 수식(정수, 변수, 괄호)이 필요합니다"

let parse tokens =
  let* expr, rest = parse_expr tokens in
  match rest with
  | [ Eof ] -> Ok expr
  | _ -> Error "수식 뒤에 예상치 못한 토큰이 남아 있습니다"
```

여기서 사용한 기법을 짚고 넘어가 보겠습니다.

- **바인딩 연산자 `let*`**: 8장에서 배운 `let ( let* ) = Result.bind` 덕분에 파싱 도중 어느 단계에서든 `Error`가 발생하면 즉시 상위로 전파됩니다. 예외나 가변 상태 없이도 코드가 직선적으로 읽힙니다.
- **불변 토큰 리스트 전달**: 각 파싱 함수는 소비하고 남은 토큰 리스트(`rest`)를 함께 반환합니다. 가변 커서를 쓰지 않아 되돌아보기(lookahead)나 단위 테스트가 매우 단순합니다.
- **잔여 토큰 검사**: `parse` 함수의 마지막에 `rest`가 `[ Eof ]`인지 확인해야 `"1 + 2 3"`이나 `"1 + 2 )"` 같은 잘못된 입력을 확실히 거부할 수 있습니다.

## 17.4 3단계: AST 평가기(Evaluator) 구현하기

이제 AST를 순회하며 실제 정수 값을 계산하는 평가기를 작성합니다. 변수 바인딩을 저장하기 위해 **환경(environment)** 으로 `(string * int) list` 연관 리스트를 사용합니다.

```ocaml
type env = (string * int) list

let rec eval env expr =
  match expr with
  | EInt n -> Ok n
  | EVar name -> (
      match List.assoc_opt name env with
      | Some v -> Ok v
      | None -> Error (Printf.sprintf "정의되지 않은 변수: %s" name))
  | ENeg e ->
      let* v = eval env e in
      Ok (-v)
  | EBinOp (op, lhs, rhs) ->
      let* lv = eval env lhs in
      let* rv = eval env rhs in
      (match op with
       | Add -> Ok (lv + rv)
       | Sub -> Ok (lv - rv)
       | Mul -> Ok (lv * rv)
       | Div ->
           if rv = 0 then Error "0으로 나눌 수 없습니다"
           else Ok (lv / rv))
  | ELet (name, value_expr, body_expr) ->
      let* value = eval env value_expr in
      let new_env = (name, value) :: env in
      eval new_env body_expr
```

`ELet` 분기를 자세히 보세요. `value_expr`을 현재 `env`로 평가한 뒤, `(name, value) :: env`로 **새 리스트**를 만들어 `body_expr`에만 넘깁니다.

- 원래 `env`는 불변이므로 `body_expr` 평가가 끝나면 바인딩이 자동으로 원래 스코프로 돌아갑니다.
- 같은 이름의 변수가 안쪽 `let`에서 다시 바인딩되면 `List.assoc_opt`가 리스트 앞쪽의 새 값을 먼저 찾으므로 **변수 섀도잉(shadowing)** 이 자연스럽게 구현됩니다.

이제 세 단계를 하나의 함수로 묶습니다.

```ocaml
let run input =
  let* tokens = tokenize input in
  let* ast = parse tokens in
  eval [] ast
```

## 17.5 실행 예제와 AST 변환(최적화) 맛보기

작성한 `run` 함수를 여러 수식으로 테스트해 보겠습니다.

```ocaml
let () =
  let cases =
    [
      "1 + 2 * 3";
      "(1 + 2) * 3";
      "10 - 3 - 2";
      "-5 + 12 / 4";
      "let x = 2 + 3 in x * x";
      "let x = 10 in (let x = 3 in x + 1) + x";
      "10 / (2 - 2)";
      "x + 1";
      "let a = 5 a + 1";
    ]
  in
  List.iter
    (fun s ->
      match run s with
      | Ok v -> Printf.printf "%-40s => %d\n" s v
      | Error msg -> Printf.printf "%-40s => ERROR: %s\n" s msg)
    cases
```

실행 결과는 다음과 같습니다.

```text
1 + 2 * 3                                => 7
(1 + 2) * 3                              => 9
10 - 3 - 2                               => 5
-5 + 12 / 4                              => -2
let x = 2 + 3 in x * x                   => 25
let x = 10 in (let x = 3 in x + 1) + x   => 14
10 / (2 - 2)                             => ERROR: 0으로 나눌 수 없습니다
x + 1                                    => ERROR: 정의되지 않은 변수: x
let a = 5 a + 1                          => ERROR: 'let' 바인딩 뒤에 'in' 키워드가 필요합니다
```

AST가 있으면 평가 말고도 다양한 변환 함수를 손쉽게 추가할 수 있습니다. 대표적으로 **상수 폴딩(constant folding)** 최적화 패스와 **AST 문자열 출력기(pretty-printer)** 를 만들어 보겠습니다.

```ocaml
(* 상수 폴딩: 컴파일 시점에 계산 가능한 상수 식을 미리 줄입니다 *)
let rec optimize expr =
  match expr with
  | EInt _ | EVar _ -> expr
  | ENeg e -> (
      match optimize e with
      | EInt n -> EInt (-n)
      | e' -> ENeg e')
  | EBinOp (op, l, r) -> (
      let l' = optimize l in
      let r' = optimize r in
      match (op, l', r') with
      | Add, EInt a, EInt b -> EInt (a + b)
      | Sub, EInt a, EInt b -> EInt (a - b)
      | Mul, EInt a, EInt b -> EInt (a * b)
      | Div, EInt a, EInt b when b <> 0 -> EInt (a / b)
      (* 항등원 단순화 *)
      | Add, EInt 0, x | Add, x, EInt 0 -> x
      | Sub, x, EInt 0 -> x
      | Mul, EInt 1, x | Mul, x, EInt 1 -> x
      | Mul, EInt 0, _ | Mul, _, EInt 0 -> EInt 0
      | _ -> EBinOp (op, l', r'))
  | ELet (name, v, body) ->
      ELet (name, optimize v, optimize body)

let string_of_binop = function
  | Add -> "+"
  | Sub -> "-"
  | Mul -> "*"
  | Div -> "/"

let rec string_of_expr = function
  | EInt n -> string_of_int n
  | EVar s -> s
  | ENeg e -> Printf.sprintf "(-%s)" (string_of_expr e)
  | EBinOp (op, l, r) ->
      Printf.sprintf "(%s %s %s)"
        (string_of_expr l)
        (string_of_binop op)
        (string_of_expr r)
  | ELet (name, v, body) ->
      Printf.sprintf "(let %s = %s in %s)"
        name
        (string_of_expr v)
        (string_of_expr body)
```

예를 들어 `let x = 2 + 3 * 4 in x + 0`을 파싱해 `optimize`에 통과시키면 `ELet ("x", EInt 14, EVar "x")` 즉 `(let x = 14 in x)`로 깔끔하게 축약됩니다. 단, `Div` 최적화 시에는 반드시 `when b <> 0` 가드를 두어 0으로 나누는 오류를 최적화 단계에서 숨기지 않도록 주의합니다.

## 17.6 실무 도구와의 연결: ocamllex, Menhir, Angstrom

직접 작성한 렉서와 재귀 하향 파서는 원리를 이해하고 작은 DSL을 만들 때 최고입니다. 문법이 커지고 성능이나 에러 위치(행/열 번호) 보고가 중요해지면 OCaml 생태계의 표준 파서 도구를 고려해 보세요.

| 도구 | 방식 | 적합한 용도 |
| :--- | :--- | :--- |
| **`ocamllex` + `Menhir`** | 전통적인 렉서 생성기 + LR(1) 파서 생성기 | 프로그래밍 언어, 컴파일러, 복잡한 문법과 충돌 검사가 필요할 때 |
| **`Angstrom`** | 파서 콤비네이터 라이브러리 | JSON/HTTP/프로토콜 등 조합하기 쉬운 바이너리·텍스트 파서 |
| **수작업 재귀 하향 파서** | 이 장에서 구현한 방식 | 의존성 없는 소규모 수식·설정 파일·학습용 인터프리터 |

> **참고**: `Menhir` 역시 결국 이 장과 똑같이 OCaml 배리언트(`expr`) 타입의 AST를 생성하도록 `.mly` 액션을 작성합니다. 따라서 이 장에서 익힌 AST 설계와 평가기 패턴은 그대로 실무 컴파일러 코드로 이어집니다.

---

## 요약

- 수식 인터프리터는 **렉서(문자열 → 토큰)**, **파서(토큰 → AST)**, **평가기(AST → 값)** 의 3단계 파이프라인으로 명확하게 분리됩니다.
- 배리언트 타입으로 AST를 정의하면 패턴 매칭의 완전성 검사 덕분에 누락된 연산이나 구문을 컴파일 타임에 방지할 수 있습니다.
- 재귀 하향 파서에서는 낮은 우선순위 규칙이 높은 우선순위 규칙을 호출하게 하고, `loop` 누적기로 좌결합성을 보장합니다.
- `let ( let* ) = Result.bind`를 사용하면 토큰화·파싱·평가 전 단계의 오류를 예외 없이 깔끔하게 전파할 수 있습니다.
- 불변 환경 리스트 `(string * int) list`로 `let` 바인딩을 구현하면 정적 스코핑과 변수 섀도잉이 자연스럽게 동작합니다.

## 연습문제

1. `binop`에 나머지 연산(`Mod`, `%`)을 추가해 렉서·파서·평가기·`string_of_expr`까지 모두 확장해 보세요. 우선순위는 `*`, `/`와 같게 설정합니다.
2. `let` 대신 `if <조건> then <참> else <거짓>` 식을 추가해 보세요. (예: 0을 거짓, 0이 아닌 정수를 참으로 취급할 수 있습니다.)
3. `optimize` 함수에서 `EBinOp (Sub, EVar a, EVar b)`일 때 `a = b`이면 `EInt 0`으로 줄이는 규칙을 추가해 보고, 어떤 장단점이 있는지 생각해 보세요.
4. 렉서가 각 토큰의 위치(줄 번호 또는 문자 인덱스)를 함께 기록하도록 `type located_token = { tok : token; pos : int }` 형태로 개선해, 파싱 에러 메시지에 오류 위치를 표시해 보세요.
5. 16장의 `Alcotest`를 사용해 연산자 우선순위, 좌결합성, `let` 섀도잉, 0으로 나누기, 괄호 누락을 검증하는 최소 8개의 테스트 케이스를 작성해 보세요.

---

📖 [◀ 이전: 16장. dune 프로젝트 구성과 테스트(Alcotest)](ch16-dune과테스트.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 미니 마크다운/설정 파서 CLI ▶](ch18-실전프로젝트파서CLI.md)
