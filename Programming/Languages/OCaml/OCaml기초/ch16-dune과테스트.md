# 16장. dune 프로젝트 구성과 테스트(Alcotest)

📖 [◀ 이전: 15장. OCaml 5 멀티코어(Domain)와 이펙트 기초](ch15-OCaml5멀티코어와이펙트.md) | [목차](00-목차.md) | [다음: 17장. 컴파일러/파서 입문: 수식 AST 평가기 ▶](ch17-수식AST평가기.md)

---

지금까지는 주로 `utop`이나 단일 `.ml` 파일 위주로 OCaml 5의 핵심 개념을 익혔습니다. 하지만 실제 애플리케이션이나 라이브러리를 만들 때는 여러 모듈을 체계적으로 분리하고, 외부 패키지를 의존성으로 연결하며, 자동화된 테스트와 코드 포맷팅을 한 번에 실행할 수 있는 빌드 시스템이 필수입니다.

OCaml 생태계에서 사실상의 표준 빌드 시스템은 **dune**입니다. `dune`은 증분 빌드와 병렬 빌드를 매우 빠르게 처리하며, 선언적인 S-표현식(S-expression) 설정 파일만으로 라이브러리·실행 파일·테스트·`.opam` 패키지 메타데이터까지 일관되게 관리합니다. 이 장에서는 `dune` 프로젝트의 표준 디렉터리 구조와 핵심 설정 파일을 이해하고, 대표적인 단위 테스트 프레임워크인 **Alcotest**로 신뢰성 있는 테스트 스위트를 작성하는 방법을 배웁니다.

## 16.1 dune 프로젝트 생성과 디렉터리 구조

새 OCaml 프로젝트는 `dune init proj` 명령으로 손쉽게 생성할 수 있습니다. 예를 들어 `calc_app`이라는 프로젝트를 만들어 보겠습니다.

```bash
dune init proj calc_app
cd calc_app
```

생성된 디렉터리 구조는 다음과 같습니다.

```text
calc_app/
├── dune-project
├── calc_app.opam        # opam 패키지 파일 (dune이 자동 생성 가능)
├── bin/
│   ├── dune
│   └── main.ml
├── lib/
│   └── dune
└── test/
    ├── dune
    └── test_calc_app.ml
```

각 폴더의 역할은 명확하게 분리되어 있습니다.

| 경로 | 역할 |
| :--- | :--- |
| `dune-project` | 프로젝트 이름, `dune` 버전, 패키지 메타데이터, 의존성 목록의 단일 진실 공급원(Single Source of Truth)입니다. |
| `lib/` | 핵심 비즈니스 로직과 재사용 가능한 라이브러리 코드를 둡니다. |
| `bin/` | 명령줄 진입점(`main.ml`)처럼 `lib/`을 호출하는 얇은 실행 파일 코드를 둡니다. |
| `test/` | `lib/`의 동작을 검증하는 단위 테스트·통합 테스트 코드를 둡니다. |

핵심 로직을 `lib/`에 두고 `bin/`은 입출력 연결만 담당하도록 나누면, `test/`에서 라이브러리를 직접 불러와 빠르게 검증할 수 있습니다.

## 16.2 dune-project 파일 작성하기

`dune-project` 파일은 프로젝트 전체 설정을 담습니다. OCaml 5 환경에서는 보통 `lang dune 3.x` 버전을 사용합니다.

```lisp
(lang dune 3.16)

(name calc_app)

(generate_opam_files true)

(source
 (github username/calc_app))

(license MIT)

(authors "Author Name")

(maintainers "Author Name")

(package
 (name calc_app)
 (synopsis "간단한 계산기 라이브러리와 CLI")
 (description "OCaml 5와 dune, Alcotest 학습용 예제 프로젝트")
 (depends
  (ocaml (>= 5.1))
  (dune (>= 3.16))
  (alcotest :with-test))
 (tags
  (ocaml calculator learning)))
```

여기서 눈여겨볼 항목은 다음과 같습니다.

- **`(generate_opam_files true)`**: `dune build`를 실행할 때 `dune-project`의 `(package ...)` 정보를 바탕으로 `calc_app.opam` 파일을 자동으로 생성·갱신합니다. `.opam` 파일을 손으로 이중 관리할 필요가 없어 매우 편리합니다.
- **`(alcotest :with-test)`**: `alcotest`를 런타임 의존성이 아니라 테스트 전용 의존성으로 표시합니다.

> **참고**: `dune-project`를 수정한 뒤 `dune build`를 실행하면 `.opam` 파일이 갱신됩니다. 필요한 패키지를 설치할 때는 `opam install . --deps-only --with-test` 명령을 사용하면 개발 및 테스트 의존성을 한 번에 설치할 수 있습니다.

## 16.3 lib, bin, test의 dune 파일 설정

이제 `lib/`, `bin/`, `test/` 각각의 `dune` 파일과 소스 코드를 작성해 보겠습니다.

### 16.3.1 라이브러리(`lib/`)

`lib/dune` 파일은 다음과 같이 작성합니다.

```lisp
(library
 (name calc_app)
 (public_name calc_app))
```

- `name`: 프로젝트 내부 코드(`bin/`, `test/`)에서 참조할 라이브러리 모듈 이름입니다.
- `public_name`: opam 패키지로 배포하거나 외부 프로젝트에서 의존성으로 참조할 때 사용하는 이름입니다.

이제 `lib/math_ops.ml`과 인터페이스 파일 `lib/math_ops.mli`를 작성합니다.

```ocaml
(* lib/math_ops.mli *)

val add : int -> int -> int
val sub : int -> int -> int
val mul : int -> int -> int
val div : int -> int -> (int, string) result
val clamp : min_val:int -> max_val:int -> int -> int
```

```ocaml
(* lib/math_ops.ml *)

let add a b = a + b
let sub a b = a - b
let mul a b = a * b

let div a b =
  if b = 0 then Error "0으로 나눌 수 없습니다"
  else Ok (a / b)

let clamp ~min_val ~max_val x =
  if x < min_val then min_val
  else if x > max_val then max_val
  else x
```

기본적으로 `dune`은 라이브러리의 모든 `.ml` 파일을 **래핑(wrapped)** 합니다. 즉, 라이브러리 이름이 `calc_app`이고 파일 이름이 `math_ops.ml`이면, 외부(`bin/`, `test/`)에서는 `Calc_app.Math_ops`라는 이름으로 접근합니다. 이 덕분에 서로 다른 라이브러리에 같은 이름의 파일(`Util.ml` 등)이 있어도 이름 충돌이 발생하지 않습니다.

> **팁**: `lib/` 안에 `calc_app.ml`을 별도로 두면 그 파일이 라이브러리의 최상위 진입 모듈(`Calc_app`)이 됩니다. 이 경우 외부에 공개할 하위 모듈이나 함수를 `calc_app.ml`에서 재노출(re-export)해 깔끔한 공개 API를 설계할 수 있습니다.

### 16.3.2 실행 파일(`bin/`)

`bin/dune` 파일은 `lib/`에서 정의한 `calc_app` 라이브러리를 `libraries`에 명시합니다.

```lisp
(executable
 (public_name calc_app)
 (name main)
 (libraries calc_app))
```

`bin/main.ml`에서 `Calc_app.Math_ops`를 호출합니다.

```ocaml
(* bin/main.ml *)

open Calc_app

let () =
  let sum = Math_ops.add 10 25 in
  Printf.printf "10 + 25 = %d\n" sum;
  match Math_ops.div sum 0 with
  | Ok q -> Printf.printf "몫: %d\n" q
  | Error msg -> Printf.eprintf "오류: %s\n" msg
```

### 16.3.3 테스트(`test/`)

`test/dune` 파일은 `(test ...)` 스탠자를 사용합니다.

```lisp
(test
 (name test_calc_app)
 (libraries calc_app alcotest))
```

`(test ...)`는 실행 파일과 비슷하지만, `dune runtest` 명령으로 자동 실행되는 테스트 타깃으로 등록됩니다.

## 16.4 자주 쓰는 dune 명령어

일상적인 개발 과정에서 자주 사용하는 `dune` 명령어를 표로 정리했습니다.

| 명령어 | 설명 |
| :--- | :--- |
| `dune build` | 프로젝트 전체를 증분 빌드합니다. (`.opam` 파일도 갱신) |
| `dune exec calc_app` | `bin/`에 정의한 `calc_app` 실행 파일을 빌드 후 실행합니다. 인자가 있으면 `--` 뒤에 전달합니다 (`dune exec calc_app -- --help`). |
| `dune runtest` | `test/`의 모든 테스트를 빌드하고 실행합니다. |
| `dune utop lib` | `lib/` 라이브러리가 컴파일되어 로드된 상태의 `utop` REPL을 엽니다. |
| `dune fmt` | `ocamlformat`이 설치되어 있으면 프로젝트 코드를 일괄 포맷팅합니다. |
| `dune build --watch` | 파일 변경을 감지해 자동으로 재빌드합니다. (`dune runtest --watch`도 가능합니다.) |
| `dune clean` | `_build/` 디렉터리를 지워 처음부터 다시 빌드할 수 있게 합니다. |

특히 `dune utop lib`는 라이브러리 함수를 작성하고 즉시 REPL에서 실험해 볼 때 매우 유용합니다. `utop` 안에서 곧바로 `Calc_app.Math_ops.add 3 4;;`를 실행할 수 있습니다.

## 16.5 Alcotest로 단위 테스트 작성하기

**Alcotest**는 OCaml에서 가장 널리 쓰이는 가벼운 단위 테스트 프레임워크입니다. 컬러 출력, 테스트 그룹(suite) 분류, 실패 시 깔끔한 diff 출력, 커스텀 타입 검증(`testable`)을 기본 제공합니다.

### 16.5.1 설치 확인

프로젝트 루트에서 다음 명령으로 `alcotest`를 설치합니다(이미 `opam`에 있다면 건너뛰어도 됩니다).

```bash
opam install alcotest
```

### 16.5.2 기본 테스트 작성

`test/test_calc_app.ml`에 `Math_ops`를 검증하는 테스트를 작성해 보겠습니다.

```ocaml
(* test/test_calc_app.ml *)

open Calc_app

let test_add () =
  Alcotest.(check int) "양수 덧셈" 7 (Math_ops.add 3 4);
  Alcotest.(check int) "음수 덧셈" (-1) (Math_ops.add 2 (-3));
  Alcotest.(check int) "0 덧셈" 42 (Math_ops.add 42 0)

let test_mul () =
  Alcotest.(check int) "기본 곱셈" 24 (Math_ops.mul 6 4);
  Alcotest.(check int) "0 곱셈" 0 (Math_ops.mul 99 0)

let test_div () =
  Alcotest.(check (result int string))
    "정상 나눗셈"
    (Ok 5)
    (Math_ops.div 20 4);
  Alcotest.(check (result int string))
    "0으로 나누기"
    (Error "0으로 나눌 수 없습니다")
    (Math_ops.div 10 0)

let test_clamp () =
  Alcotest.(check int) "범위 내부" 5 (Math_ops.clamp ~min_val:0 ~max_val:10 5);
  Alcotest.(check int) "하한 미만" 0 (Math_ops.clamp ~min_val:0 ~max_val:10 (-3));
  Alcotest.(check int) "상한 초과" 10 (Math_ops.clamp ~min_val:0 ~max_val:10 25)

let () =
  let open Alcotest in
  run "Calc_app"
    [
      ( "산술 연산",
        [
          test_case "덧셈" `Quick test_add;
          test_case "곱셈" `Quick test_mul;
          test_case "나눗셈" `Quick test_div;
        ] );
      ( "유틸리티",
        [
          test_case "clamp 경계값" `Quick test_clamp;
        ] );
    ]
```

`dune runtest`를 실행하면 다음과 비슷한 출력이 표시됩니다.

```text
Testing `Calc_app'.
This run has ID `...'.

  [OK]          산술 연산          0   덧셈.
  [OK]          산술 연산          1   곱셈.
  [OK]          산술 연산          2   나눗셈.
  [OK]          유틸리티           0   clamp 경계값.

Full test results in `_build/default/test/_build/_tests/Calc_app'.
Test Successful in 0.001s. 4 tests run.
```

Alcotest의 주요 구성 요소는 다음과 같습니다.

- **`Alcotest.(check <testable>) "메시지" 예상값 실제값`**: 예상값과 실제값을 비교합니다. 기본 제공 `testable`로 `int`, `float`, `string`, `bool`, `char`, `unit`, `list`, `array`, `option`, `result`, `pair`, `triple` 등이 있습니다.
- **조합 가능한 `testable`**: `(result int string)`이나 `(list (pair string int))`처럼 함수 호출 형태로 중첩 타입을 바로 조합해 검증할 수 있습니다.
- **`` `Quick `` vs `` `Slow ``**: 테스트의 실행 속도 분류입니다. 평소에는 `dune runtest`로 빠르게 돌리고, 명령행 옵션으로 `` `Quick `` 테스트만 골라 실행할 수도 있습니다.

특정 테스트만 실행하고 싶을 때는 `--` 뒤에 Alcotest 필터 옵션을 전달합니다.

```bash
dune exec test/test_calc_app.exe -- test "산술 연산"
```

### 16.5.3 예외 검증: `check_raises`

OCaml 함수 중에는 예외를 던지는 함수도 있습니다. Alcotest의 `check_raises`를 사용하면 특정 예외가 정확히 발생하는지 검사할 수 있습니다.

```ocaml
let test_invalid_arg () =
  Alcotest.check_raises "음수 팩토리얼 예외"
    (Invalid_argument "음수는 허용하지 않습니다")
    (fun () ->
      let f n =
        if n < 0 then invalid_arg "음수는 허용하지 않습니다"
        else n
      in
      ignore (f (-1)))
```

`check_raises`의 세 번째 인자는 즉시 평가되지 않도록 `fun () -> ...` thunk 함수로 감싸서 전달해야 합니다.

### 16.5.4 커스텀 타입용 `Alcotest.testable` 만들기

실전 프로젝트에서는 직접 정의한 레코드나 배리언트(예: AST 노드, 파싱 결과)를 비교하는 경우가 많습니다. 이때 `Alcotest.testable` 함수로 출력 함수(`pp`)와 동등 비교 함수(`equal`)를 묶어 주면, 테스트가 실패할 때 사람이 읽기 쉬운 형태로 기대값과 실제값을 출력해 줍니다.

```ocaml
type token =
  | Int of int
  | Plus
  | Minus

let pp_token fmt = function
  | Int n -> Format.fprintf fmt "Int(%d)" n
  | Plus -> Format.fprintf fmt "Plus"
  | Minus -> Format.fprintf fmt "Minus"

let equal_token a b = (a = b)

let token_testable : token Alcotest.testable =
  Alcotest.testable pp_token equal_token

let test_tokens () =
  Alcotest.(check (list token_testable))
    "토큰 리스트 비교"
    [ Int 1; Plus; Int 2 ]
    [ Int 1; Plus; Int 2 ]
```

> **참고**: 실무에서는 `ppx_deriving`의 `[@@deriving show, eq]`를 붙이면 `pp_token`과 `equal_token`을 자동 생성할 수 있습니다. 17장과 18장처럼 의존성을 최소화하는 예제에서는 위처럼 직접 작성해도 코드가 짧고 명확합니다.

### 16.5.5 환경별 빌드 프로필과 경고 설정

`dune`은 기본적으로 개발용(`dev`) 프로필과 배포용(`release`) 프로필을 구분합니다. 개발 중에는 일부 경고(예: 아직 사용하지 않는 변수)가 빌드를 막지 않지만, `release` 프로필에서는 최적화가 켜지고 경고가 더 엄격하게 처리됩니다.

```bash
dune build --profile release
```

특정 디렉터리의 컴파일 경고 옵션을 조정하고 싶다면 `dune` 파일에 `env` 또는 `flags`를 지정합니다.

```lisp
(library
 (name calc_app)
 (public_name calc_app)
 (flags (:standard -w +a-4-42-44-48-70)))
```

경고를 꾸준히 확인하는 습관을 들이면 패턴 매칭 누락이나 의도치 않은 타입 섀도잉을 런타임 이전에 대부분 잡아낼 수 있습니다.

## 16.6 코드 포맷팅: ocamlformat

팀이나 개인 프로젝트에서 코드 스타일 논쟁을 없애려면 `ocamlformat`을 프로젝트 루트의 `.ocamlformat` 파일과 함께 설정합니다.

```ini
version = 0.26.2
profile = default
margin = 88
```

설치되어 있다면 `dune fmt` 한 번으로 `lib/`, `bin/`, `test/`의 모든 `.ml`, `.mli` 파일이 일관된 규칙으로 정렬됩니다. CI(지속적 통합)에서는 `dune build @fmt` 명령을 실행해 포맷이 어긋난 코드가 병합되지 않도록 검사할 수 있습니다.

## 16.7 자주 마주치는 dune 오류와 해결법

| 오류 메시지 / 증상 | 흔한 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Error: Unbound module Foo` | `dune` 파일의 `(libraries ...)`에 필요한 패키지를 빠뜨렸거나, 래핑된 라이브러리 접두사를 빼먹었습니다. | `libraries`에 라이브러리를 추가하고, 내부 모듈은 `Lib_name.Foo` 또는 `open Lib_name`으로 접근합니다. |
| `Error: Library "alcotest" not found` | 현재 opam switch에 패키지가 설치되어 있지 않습니다. | `opam install alcotest` 또는 `opam install . --deps-only --with-test`를 실행합니다. |
| `Warning 32: unused value` | `.mli`에 노출되지 않았고 모듈 내부에서도 호출되지 않는 함수가 있습니다. | 불필요한 코드를 삭제하거나 `.mli`에 공개합니다. |
| `dune runtest`가 새 테스트 파일을 실행하지 않음 | `test/dune`에 `(test ...)` 스탠자를 등록하지 않았습니다. | `test/dune`에 `(test (name ...))` 또는 `(tests (names ...))`를 추가합니다. |

---

## 요약

- **`dune`**은 선언적 S-표현식 설정 파일(`dune-project`, `dune`)로 OCaml 프로젝트의 빌드, 실행, 테스트, REPL, 포맷팅을 통합 관리합니다.
- 표준 프로젝트 구조는 `lib/`(핵심 라이브러리), `bin/`(실행 파일 진입점), `test/`(테스트)로 역할을 분리합니다.
- `(generate_opam_files true)`를 켜면 `dune-project`를 단일 진실 공급원으로 삼아 `.opam` 파일을 자동 생성할 수 있습니다.
- **`Alcotest`**는 조합 가능한 `testable`(`int`, `result`, `list` 등)과 `check`, `check_raises`, 커스텀 `Alcotest.testable`을 통해 깔끔하고 읽기 쉬운 단위 테스트를 작성하게 해 줍니다.
- `dune utop lib`, `dune runtest --watch`, `dune fmt`를 활용하면 개발 피드백 루프를 크게 단축할 수 있습니다.

## 연습문제

1. `dune init proj greeter` 명령으로 새 프로젝트를 만들고, `lib/greeting.ml`과 `lib/greeting.mli`에 이름을 받아 `"안녕하세요, <이름>님!"`을 반환하는 함수를 작성한 뒤 `bin/main.ml`에서 호출해 보세요.
2. `Greeting.format_greeting`에 빈 문자열이나 공백만 있는 문자열이 들어오면 `Error "이름이 비어 있습니다"`를 반환하도록 수정하고, `Alcotest.(check (result string string))`로 정상 케이스와 오류 케이스를 모두 테스트해 보세요.
3. 16.3.1의 `Math_ops`에 리스트의 평균을 구하는 `mean : float list -> (float, string) result` 함수를 추가하세요. 빈 리스트일 때 `Error`를 반환하는지 검증하는 Alcotest 케이스를 작성해 보세요.
4. `type shape = Circle of float | Rect of float * float` 타입을 정의하고, 이를 위한 커스텀 `shape Alcotest.testable`을 작성해 두 도형이 같은지 비교하는 테스트를 만들어 보세요.
5. `dune-project`에 `(generate_opam_files true)`가 설정된 상태에서 `synopsis`와 `description`을 수정한 뒤 `dune build`를 실행해 생성된 `.opam` 파일의 어떤 부분이 자동으로 바뀌는지 확인해 보세요.

---

📖 [◀ 이전: 15장. OCaml 5 멀티코어(Domain)와 이펙트 기초](ch15-OCaml5멀티코어와이펙트.md) | [목차](00-목차.md) | [다음: 17장. 컴파일러/파서 입문: 수식 AST 평가기 ▶](ch17-수식AST평가기.md)
