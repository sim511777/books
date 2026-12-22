# 18장. 실전 프로젝트: 미니 마크다운/설정 파서 CLI

📖 [◀ 이전: 17장. 컴파일러/파서 입문: 수식 AST 평가기](ch17-수식AST평가기.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 OCaml 5의 핵심 기능—배리언트와 패턴 매칭, 레코드, `option`/`result`, 모듈과 시그니처, 파일 입출력, `dune`, `Alcotest`—을 하나로 묶어 실전 명령줄 도구 **`cfgtool`**을 완성해 보겠습니다.

`cfgtool`은 다음과 같은 INI 스타일 설정 파일을 파싱해 검증하고, 특정 키의 값을 조회하며, 설정 전체를 **마크다운(Markdown) 문서**로 내보내는 CLI 도구입니다.

```ini
# 애플리케이션 기본 설정
[server]
host = "127.0.0.1"
port = 8080
debug = true

[database]
name = app_prod
max_connections = 20
ssl = false
```

외부 파서 의존성 없이 순수 OCaml 5 표준 라이브러리와 `Alcotest`(테스트 전용)만으로 깔끔하게 동작하도록 설계합니다.

## 18.1 프로젝트 구조 설계

`dune init proj cfgtool`으로 프로젝트를 만든 뒤, 다음과 같이 모듈을 나눕니다.

```text
cfgtool/
├── dune-project
├── lib/
│   ├── dune
│   ├── config.mli       # 공개 타입과 API 시그니처
│   ├── config.ml        # 파서, 타입 조회, 마크다운 렌더러
├── bin/
│   ├── dune
│   └── main.ml          # CLI 인자 처리, 파일 입출력, 종료 코드
└── test/
    ├── dune
    └── test_cfgtool.ml  # Alcotest 단위 테스트
```

`dune-project`의 핵심 부분은 다음과 같습니다.

```lisp
(lang dune 3.16)
(name cfgtool)
(generate_opam_files true)

(package
 (name cfgtool)
 (synopsis "미니 설정 파일 파서 및 마크다운 보고서 CLI")
 (depends
  (ocaml (>= 5.1))
  (dune (>= 3.16))
  (alcotest :with-test)))
```

`lib/dune`, `bin/dune`, `test/dune`은 16장과 동일합니다.

```lisp
;; lib/dune
(library
 (name cfgtool)
 (public_name cfgtool))

;; bin/dune
(executable
 (public_name cfgtool)
 (name main)
 (libraries cfgtool))

;; test/dune
(test
 (name test_cfgtool)
 (libraries cfgtool alcotest))
```

## 18.2 데이터 모델과 공개 시그니처(`lib/config.mli`)

먼저 `lib/config.mli`에 공개 타입과 함수 계약을 명확하게 정의합니다. 내부 파싱 보조 함수는 시그니처에서 숨겨 깔끔한 API를 유지합니다.

```ocaml
(* lib/config.mli *)

(** 설정 값 타입 *)
type value =
  | VString of string
  | VInt of int
  | VBool of bool

(** 파싱 오류 정보 (1부터 시작하는 줄 번호 포함) *)
type parse_error = {
  line : int;
  message : string;
}

(** 섹션 이름 -> (키 -> 값) 목록 *)
type section = string * (string * value) list
type t = section list

val parse_string : string -> (t, parse_error) result
val format_error : parse_error -> string
val string_of_value : value -> string

(** 조회 API *)
val find : t -> section:string -> key:string -> value option
val get_string : t -> section:string -> key:string -> (string, string) result
val get_int : t -> section:string -> key:string -> (int, string) result
val get_bool : t -> section:string -> key:string -> (bool, string) result

(** 출력 포맷터 *)
val to_markdown : title:string -> t -> string
```

`t`를 파싱 결과 타입으로 두고, 모든 조회 함수가 실패 가능성을 타입(`option` 또는 `result`)으로 명시하도록 설계했습니다.

## 18.3 파서, 조회 API, 마크다운 변환기(`lib/config.ml`)

이제 `lib/config.ml`을 작성합니다. 핵심은 다음과 같습니다.

1. **줄 단위 순회**: `String.split_on_char '\n'`으로 줄을 나누고 1부터 시작하는 `line_no`를 유지합니다.
2. **타입 추론 파싱**: 큰따옴표로 감싼 값은 `VString`, `"true"`/`"false"`는 `VBool`, 정수로 변환되면 `VInt`, 나머지는 `VString`으로 처리합니다.
3. **섹션 누적 및 순서 보존**: 최종 결과의 섹션과 키가 파일에 적힌 순서를 그대로 유지하도록 `List.rev`로 정리합니다.
4. **마크다운 출력**: 파싱한 설정을 제목과 표(Table)로 구성된 깔끔한 마크다운 문서로 렌더링합니다.

```ocaml
(* lib/config.ml *)

type value =
  | VString of string
  | VInt of int
  | VBool of bool

type parse_error = {
  line : int;
  message : string;
}

type section = string * (string * value) list
type t = section list

let format_error err =
  Printf.sprintf "%d번째 줄 오류: %s" err.line err.message

let string_of_value = function
  | VString s -> s
  | VInt n -> string_of_int n
  | VBool b -> string_of_bool b

let is_comment_or_blank line =
  line = "" || line.[0] = '#' || line.[0] = ';'

let parse_value raw =
  let s = String.trim raw in
  let len = String.length s in
  if len >= 2 && s.[0] = '"' && s.[len - 1] = '"' then
    Ok (VString (String.sub s 1 (len - 2)))
  else if len >= 1 && s.[0] = '"' then
    Error "닫히지 않은 큰따옴표 문자열입니다"
  else if s = "true" then
    Ok (VBool true)
  else if s = "false" then
    Ok (VBool false)
  else
    match int_of_string_opt s with
    | Some n -> Ok (VInt n)
    | None ->
        if s = "" then Error "값이 비어 있습니다"
        else Ok (VString s)

let parse_section_header line =
  let len = String.length line in
  if len >= 2 && line.[0] = '[' && line.[len - 1] = ']' then
    let name = String.trim (String.sub line 1 (len - 2)) in
    if name = "" then Error "섹션 이름이 비어 있습니다"
    else Ok name
  else
    Error "잘못된 섹션 헤더 형식입니다 ([섹션명] 형태여야 합니다)"

let parse_entry line =
  match String.index_opt line '=' with
  | None ->
      Error "'key = value' 형식의 항목이 아닙니다"
  | Some idx ->
      let key = String.trim (String.sub line 0 idx) in
      let raw_val =
        String.sub line (idx + 1) (String.length line - idx - 1)
      in
      if key = "" then
        Error "키 이름이 비어 있습니다"
      else
        match parse_value raw_val with
        | Ok v -> Ok (key, v)
        | Error msg -> Error msg

(* 현재 작성 중인 섹션(역순 항목 리스트)을 전체 리스트에 확정해 넣습니다 *)
let flush_section current sections =
  match current with
  | None -> sections
  | Some (name, entries_rev) -> (name, List.rev entries_rev) :: sections

let parse_string input =
  let lines = String.split_on_char '\n' input in
  let rec loop line_no current sections remaining =
    match remaining with
    | [] ->
        Ok (List.rev (flush_section current sections))
    | raw_line :: rest ->
        let line = String.trim raw_line in
        if is_comment_or_blank line then
          loop (line_no + 1) current sections rest
        else if line.[0] = '[' then (
          match parse_section_header line with
          | Error message -> Error { line = line_no; message }
          | Ok name ->
              let updated = flush_section current sections in
              loop (line_no + 1) (Some (name, [])) updated rest)
        else (
          match current with
          | None ->
              Error
                {
                  line = line_no;
                  message = "키-값 항목 전에 [섹션]을 먼저 선언해야 합니다";
                }
          | Some (sec_name, entries_rev) -> (
              match parse_entry line with
              | Error message -> Error { line = line_no; message }
              | Ok entry ->
                  loop (line_no + 1)
                    (Some (sec_name, entry :: entries_rev))
                    sections rest))
  in
  loop 1 None [] lines

let find cfg ~section ~key =
  match List.assoc_opt section cfg with
  | None -> None
  | Some entries -> List.assoc_opt key entries

let get_string cfg ~section ~key =
  match find cfg ~section ~key with
  | Some (VString s) -> Ok s
  | Some other ->
      Error
        (Printf.sprintf "[%s].%s 값은 문자열이 아닙니다: %s"
           section key (string_of_value other))
  | None ->
      Error (Printf.sprintf "[%s].%s 항목을 찾을 수 없습니다" section key)

let get_int cfg ~section ~key =
  match find cfg ~section ~key with
  | Some (VInt n) -> Ok n
  | Some other ->
      Error
        (Printf.sprintf "[%s].%s 값은 정수가 아닙니다: %s"
           section key (string_of_value other))
  | None ->
      Error (Printf.sprintf "[%s].%s 항목을 찾을 수 없습니다" section key)

let get_bool cfg ~section ~key =
  match find cfg ~section ~key with
  | Some (VBool b) -> Ok b
  | Some other ->
      Error
        (Printf.sprintf "[%s].%s 값은 불리언이 아닙니다: %s"
           section key (string_of_value other))
  | None ->
      Error (Printf.sprintf "[%s].%s 항목을 찾을 수 없습니다" section key)

let type_label = function
  | VString _ -> "string"
  | VInt _ -> "int"
  | VBool _ -> "bool"

let escape_md_cell s =
  String.concat "\\|" (String.split_on_char '|' s)

let to_markdown ~title cfg =
  let buf = Buffer.create 256 in
  Buffer.add_string buf (Printf.sprintf "# %s\n\n" title);
  List.iter
    (fun (sec_name, entries) ->
      Buffer.add_string buf (Printf.sprintf "## [%s]\n\n" sec_name);
      Buffer.add_string buf "| 키 | 타입 | 값 |\n";
      Buffer.add_string buf "| :--- | :--- | :--- |\n";
      List.iter
        (fun (k, v) ->
          Buffer.add_string buf
            (Printf.sprintf "| `%s` | `%s` | %s |\n"
               (escape_md_cell k)
               (type_label v)
               (escape_md_cell (string_of_value v))))
        entries;
      Buffer.add_char buf '\n')
    cfg;
  Buffer.contents buf
```

> **참고**: `escape_md_cell`은 값 안에 파이프 문자(`|`)가 들어 있어도 마크다운 표 구조가 깨지지 않도록 `\|`로 이스케이프합니다. 문자열 누적에는 `Buffer`를 사용해 반복 결합으로 인한 불필요한 복사를 피합니다.

## 18.4 CLI 진입점 구현하기(`bin/main.ml`)

이제 OCaml 5 표준 라이브러리의 `In_channel.with_open_text`와 `Out_channel.with_open_text`를 사용해 파일을 안전하게 읽고 쓰는 CLI 진입점을 작성합니다.

지원하는 서브커맨드는 세 가지입니다.

- `cfgtool check <파일>`: 설정 파일 문법 검증 (오류 시 stderr에 줄 번호와 메시지 출력 후 종료 코드 1)
- `cfgtool get <파일> <섹션> <키>`: 지정한 섹션·키의 값 출력
- `cfgtool report <파일> [출력.md]`: 마크다운 표 보고서 생성 (출력 파일 생략 시 stdout)

```ocaml
(* bin/main.ml *)

open Cfgtool

let usage () =
  prerr_endline
    "사용법:\n\
    \  cfgtool check <파일>\n\
    \  cfgtool get <파일> <섹션> <키>\n\
    \  cfgtool report <파일> [출력.md]"

let read_file path =
  try Ok (In_channel.with_open_text path In_channel.input_all) with
  | Sys_error msg -> Error (Printf.sprintf "파일 읽기 실패: %s" msg)

let write_file path content =
  try
    Out_channel.with_open_text path (fun oc ->
        Out_channel.output_string oc content);
    Ok ()
  with
  | Sys_error msg -> Error (Printf.sprintf "파일 쓰기 실패: %s" msg)

let load_config path =
  match read_file path with
  | Error msg -> Error msg
  | Ok text -> (
      match Config.parse_string text with
      | Ok cfg -> Ok cfg
      | Error err -> Error (Config.format_error err))

let die msg =
  prerr_endline msg;
  exit 1

let () =
  match Array.to_list Sys.argv with
  | _ :: "check" :: [ path ] -> (
      match load_config path with
      | Ok cfg ->
          Printf.printf "OK: %d개 섹션이 유효합니다.\n" (List.length cfg)
      | Error msg -> die msg)
  | _ :: "get" :: [ path; section; key ] -> (
      match load_config path with
      | Error msg -> die msg
      | Ok cfg -> (
          match Config.find cfg ~section ~key with
          | Some v -> print_endline (Config.string_of_value v)
          | None ->
              die
                (Printf.sprintf "오류: [%s].%s 항목을 찾을 수 없습니다"
                   section key)))
  | _ :: "report" :: [ path ] -> (
      match load_config path with
      | Error msg -> die msg
      | Ok cfg ->
          let md = Config.to_markdown ~title:path cfg in
          print_string md)
  | _ :: "report" :: [ path; out_path ] -> (
      match load_config path with
      | Error msg -> die msg
      | Ok cfg -> (
          let md = Config.to_markdown ~title:path cfg in
          match write_file out_path md with
          | Ok () ->
              Printf.printf "보고서 생성 완료: %s\n" out_path
          | Error msg -> die msg))
  | _ ->
      usage ();
      exit 2
```

`Array.to_list Sys.argv`를 패턴 매칭하면 서브커맨드와 인자 개수가 한눈에 들어오며, 잘못된 인자를 넘겼을 때 사용법을 출력하고 종료 코드 `2`를 반환할 수 있습니다.

## 18.5 Alcotest 단위 테스트 작성하기(`test/test_cfgtool.ml`)

핵심 로직이 `lib/config.ml`에 분리되어 있으므로, 파일 없이 문자열만으로 빠르고 정확하게 테스트할 수 있습니다.

```ocaml
(* test/test_cfgtool.ml *)

open Cfgtool

let sample =
  {|
# 서버 설정
[server]
host = "127.0.0.1"
port = 8080
debug = true

; 데이터베이스
[database]
name = app_prod
max_connections = 20
ssl = false
|}

let test_parse_and_lookup () =
  match Config.parse_string sample with
  | Error err -> Alcotest.fail (Config.format_error err)
  | Ok cfg ->
      Alcotest.(check int) "섹션 수" 2 (List.length cfg);
      Alcotest.(check (result string string))
        "host 문자열 조회"
        (Ok "127.0.0.1")
        (Config.get_string cfg ~section:"server" ~key:"host");
      Alcotest.(check (result int string))
        "port 정수 조회"
        (Ok 8080)
        (Config.get_int cfg ~section:"server" ~key:"port");
      Alcotest.(check (result bool string))
        "ssl 불리언 조회"
        (Ok false)
        (Config.get_bool cfg ~section:"database" ~key:"ssl");
      Alcotest.(check bool)
        "타입 불일치 시 Error"
        true
        (Result.is_error (Config.get_int cfg ~section:"server" ~key:"host"))

let test_error_line_numbers () =
  match Config.parse_string "key = 1\n" with
  | Ok _ -> Alcotest.fail "섹션 없는 항목은 실패해야 합니다"
  | Error err ->
      Alcotest.(check int) "섹션 누락 줄 번호" 1 err.line;
      match Config.parse_string "[app]\nname = \"oops\n" with
      | Ok _ -> Alcotest.fail "닫히지 않은 따옴표는 실패해야 합니다"
      | Error err2 ->
          Alcotest.(check int) "따옴표 오류 줄 번호" 2 err2.line

let test_markdown_output () =
  match Config.parse_string "[app]\nport = 3000\n" with
  | Error err -> Alcotest.fail (Config.format_error err)
  | Ok cfg ->
      let md = Config.to_markdown ~title:"설정" cfg in
      let contains haystack needle =
        let hlen = String.length haystack and nlen = String.length needle in
        let rec scan i =
          if i + nlen > hlen then false
          else if String.sub haystack i nlen = needle then true
          else scan (i + 1)
        in
        scan 0
      in
      Alcotest.(check bool) "제목 포함" true (contains md "# 설정");
      Alcotest.(check bool) "섹션 헤더 포함" true (contains md "## [app]");
      Alcotest.(check bool) "값 행 포함" true (contains md "| `port` | `int` | 3000 |")

let () =
  let open Alcotest in
  run "cfgtool"
    [
      ( "파서 및 조회",
        [
          test_case "정상 파싱과 타입 조회" `Quick test_parse_and_lookup;
          test_case "오류 줄 번호 보고" `Quick test_error_line_numbers;
          test_case "마크다운 보고서 생성" `Quick test_markdown_output;
        ] );
    ]
```

## 18.6 빌드, 테스트, 실행해 보기

프로젝트 루트에서 다음 명령을 차례로 실행해 보세요.

```bash
dune build
dune runtest
```

샘플 파일 `app.cfg`를 만들어 CLI의 세 서브커맨드를 실행하면 다음과 같은 결과를 얻습니다.

```bash
dune exec cfgtool -- check app.cfg
# OK: 2개 섹션이 유효합니다.

dune exec cfgtool -- get app.cfg server port
# 8080

dune exec cfgtool -- report app.cfg
```

`report`의 출력 결과는 다음과 같습니다.

```markdown
# app.cfg

## [server]

| 키 | 타입 | 값 |
| :--- | :--- | :--- |
| `host` | `string` | 127.0.0.1 |
| `port` | `int` | 8080 |
| `debug` | `bool` | true |

## [database]

| 키 | 타입 | 값 |
| :--- | :--- | :--- |
| `name` | `string` | app_prod |
| `max_connections` | `int` | 20 |
| `ssl` | `bool` | false |
```

실제 바이너리로 배포하거나 설치하고 싶다면 `dune build --profile release` 후 `_build/default/bin/main.exe`를 사용하거나 `opam install .`로 시스템 경로에 설치할 수 있습니다.

## 18.7 실전 프로젝트로 확장하는 아이디어

지금 만든 `cfgtool`의 뼈대는 그대로 유지하면서 다음과 같은 기능을 점진적으로 추가해 볼 수 있습니다.

- **커맨드라인 파서 도입**: `Stdlib.Arg` 또는 opam 패키지 **`Cmdliner`**를 붙이면 `--help` 문서 자동 생성, 플래그 옵션, 자동 완성까지 지원할 수 있습니다.
- **실수(`VFloat`) 및 배열(`VList`) 지원**: `value` 배리언트에 생성자를 추가하면 OCaml 컴파일러가 수정해야 할 모든 패턴 매칭 위치(`string_of_value`, `type_label`, `to_markdown` 등)를 놓치지 않고 알려 줍니다.
- **JSON 출력 서브커맨드**: `to_markdown`과 나란히 `to_json` 함수를 추가해 `cfgtool report --format json` 형태로 확장할 수 있습니다.

---

## 요약

- 실전 OCaml CLI 프로젝트는 **`lib/`(순수 로직)**, **`bin/`(인자 파싱과 입출력)**, **`test/`(단위 테스트)** 로 분리할 때 가장 유지보수하기 좋습니다.
- `.mli` 인터페이스 파일로 공개 타입과 API 계약을 고정하면 내부 구현을 자유롭게 개선해도 호출 코드가 깨지지 않습니다.
- `In_channel.with_open_text`와 `Out_channel.with_open_text`로 파일 핸들을 안전하게 열고 닫을 수 있습니다.
- 구조화된 오류 레코드(`{ line; message }`)와 `result` 타입을 조합하면 사용자 친화적인 오류 메시지를 일관되게 제공할 수 있습니다.
- `Buffer`를 사용해 마크다운 표 같은 구조화된 텍스트 출력을 효율적으로 생성할 수 있습니다.

## 연습문제

1. `value` 타입에 `VFloat of float`를 추가하고, `parse_value`, `string_of_value`, `type_label`, `get_float`까지 확장한 뒤 Alcotest 케이스를 추가해 보세요.
2. 같은 섹션 안에서 동일한 키가 두 번 정의되면 `parse_error`를 반환하도록 중복 키 검사를 추가해 보세요.
3. `bin/main.ml`에 `cfgtool sections <파일>` 서브커맨드를 추가해 모든 섹션 이름을 한 줄에 하나씩 출력하도록 만들어 보세요.
4. `lib/config.ml`에 `to_json : t -> string` 함수를 추가해 설정 파일을 JSON 형식으로 변환해 보세요. (문자열 안의 큰따옴표 `"`와 역슬래시 `\` 이스케이프에 주의하세요.)
5. `report` 명령에서 출력할 때 특정 섹션만 필터링해 내보내는 `to_markdown_section` 기능을 구현해 보세요.

---

📖 [◀ 이전: 17장. 컴파일러/파서 입문: 수식 AST 평가기](ch17-수식AST평가기.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
