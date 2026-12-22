# 15장. 매크로(macro)와 AST 변환 기초

📖 [◀ 이전: 14장. 템플릿(template)과 컴파일 타임 실행](ch14-템플릿과컴파일타임.md) | [목차](00-목차.md) | [다음: 16장. C/C++ 상호운용(importc)과 표준 라이브러리 ▶](ch16-C상호운용과표준라이브러리.md)

---

14장에서 배운 `template`은 코드 조각을 그대로 끼워 넣는 데 탁월합니다. 하지만 다음과 같은 일은 `template`만으로 할 수 없습니다.

- 인자 개수가 가변적인 표현식 목록을 순회하며 각각의 이름과 값을 함께 출력하는 코드 생성
- 전달받은 코드 블록의 문법 구조를 검사하고, 잘못된 패턴이면 친절한 컴파일 에러 출력
- HTML/SQL/설정 파일처럼 자연스러운 전용 문법(DSL)을 제로 오버헤드 Nim 코드로 변환

이처럼 **컴파일 타임에 AST(추상 구문 트리)를 직접 읽고, 검사하고, 새로 조립하는 프로그램**이 바로 Nim의 **`macro`**입니다. 매크로를 다룰 수 있게 되면 Nim 표준 라이브러리와 인기 생태계 라이브러리(예: `jester`, `karax`, `unittest`, `jsony`)의 내부 동작이 한눈에 보이기 시작합니다.

---

## 15.1 AST(추상 구문 트리) 이해하기

Nim 코드를 컴파일할 때 파서는 소스 텍스트를 먼저 **AST(Abstract Syntax Tree)**라는 트리 자료구조로 바꿉니다. 매크로를 작성하려면 먼저 `std/macros` 모듈이 제공하는 **`NimNode`** 타입과 AST 구조를 눈으로 확인하는 습관을 들여야 합니다.

### `dumpTree`와 `dumpAstGen`으로 AST 들여다보기

직접 AST 구조를 외울 필요는 없습니다. `std/macros`의 `dumpTree`를 쓰면 어떤 Nim 코드가 어떤 트리로 파싱되는지 컴파일 시점에 바로 보여 줍니다.

```nim
import std/macros

dumpTree:
  let greeting = "Hello"
  echo greeting & "!"
```

컴파일할 때 출력되는 AST 구조:

```text
StmtList
  LetSection
    IdentDefs
      Ident "greeting"
      Empty
      StrLit "Hello"
  Command
    Ident "echo"
    Infix
      Ident "&"
      Ident "greeting"
      StrLit "!"
```

`dumpAstGen`을 쓰면 한 걸음 더 나아가, 그 AST를 **코드로 직접 생성하는 `nnk...` 호출 코드**까지 자동으로 출력해 줍니다.

```nim
import std/macros

dumpAstGen:
  echo "hello", 42
```

출력 결과:

```text
nnkStmtList.newTree(
  nnkCommand.newTree(
    newIdentNode("echo"),
    newLit("hello"),
    newLit(42)
  )
)
```

매크로를 처음 쓸 때 "이 문법이 어떤 `NimNode` 구조지?"라고 고민된다면 무조건 `dumpTree`와 `dumpAstGen`부터 실행해 보세요.

### 자주 만나는 `NimNodeKind`

| 노드 종류 (`NimNodeKind`) | 의미 | 예시 코드 |
| :--- | :--- | :--- |
| `nnkStmtList` | 여러 문장을 묶은 블록 | 들여쓰기된 본문 전체 |
| `nnkCall` / `nnkCommand` | 함수 호출 (`f(a)` / `f a`) | `echo("hi")` / `echo "hi"` |
| `nnkIdent` | 식별자 이름 | `x`, `count`, `echo` |
| `nnkIntLit`, `nnkFloatLit` | 정수·실수 리터럴 | `42`, `3.14` |
| `nnkStrLit` | 문자열 리터럴 | `"Nim"` |
| `nnkInfix` | 중위 연산자 표현식 | `a + b`, `x & "!"` |
| `nnkAsgn` | 대입문 | `x = 10` |
| `nnkLetSection`, `nnkVarSection` | `let` / `var` 선언부 | `let a = 1` |
| `nnkIfStmt` | `if` 조건문 | `if cond: ...` |
| `nnkProcDef` | 프로시저 정의 | `proc foo() = ...` |
| `nnkEmpty` | 비어 있는 자리(예: 생략된 타입) | `let x = 1`의 타입 자리 |

### 문자열로 확인하기: `treeRepr`, `lispRepr`, `repr`

매크로 내부에서는 `node.treeRepr`(들여쓰기 트리), `node.lispRepr`(S-표현식 형태), `node.repr`(다시 Nim 소스 코드처럼 변환한 문자열)를 자주 씁니다.

```nim
import std/macros

macro inspect(x: untyped): untyped =
  echo "--- repr ---"
  echo x.repr
  echo "--- lispRepr ---"
  echo x.lispRepr
  echo "--- treeRepr ---"
  echo x.treeRepr
  result = x

let val = inspect(1 + 2 * 3)
echo "결과: ", val
```

컴파일 시 출력(요약):

```text
--- repr ---
1 + 2 * 3
--- lispRepr ---
(Infix (Ident "+") (IntLit 1) (Infix (Ident "*") (IntLit 2) (IntLit 3)))
--- treeRepr ---
Infix
  Ident "+"
  IntLit 1
  Infix
    Ident "*"
    IntLit 2
    IntLit 3
```

---

## 15.2 첫 번째 매크로 작성하기

`macro`의 문법은 `proc`과 거의 같지만, **인자가 `NimNode`로 전달**되고 **반환값 역시 컴파일러가 대신 끼워 넣을 `NimNode`**입니다.

### 수동 노드 조립: `newCall`, `newLit`, `newStmtList`

```nim
import std/macros

macro sayTwice(msg: untyped): untyped =
  result = newStmtList(
    newCall(ident"echo", msg),
    newCall(ident"echo", msg)
  )

sayTwice("안녕, 매크로!")
```

실행 결과:

```text
안녕, 매크로!
안녕, 매크로!
```

`sayTwice("안녕, 매크로!")`는 컴파일 타임에 다음 코드로 변환되어 컴파일됩니다.

```nim
echo "안녕, 매크로!"
echo "안녕, 매크로!"
```

### `quote do:`로 훨씬 읽기 쉽게 작성하기

복잡한 코드를 `newCall`과 `newTree`로만 조립하면 금방 읽기 어려워집니다. **`quote do:`** 블록을 쓰면 일반 Nim 문법처럼 생긴 코드를 그대로 AST로 만들어 줍니다. 외부에서 만든 `NimNode` 변수를 안에 끼워 넣을 때는 백틱(`` `변수` ``)을 사용합니다.

```nim
import std/macros

macro logAndReturn(expr: untyped): untyped =
  let exprText = newLit(expr.repr)
  result = quote do:
    let tmpVal = `expr`
    echo `exprText`, " = ", tmpVal
    tmpVal

let ans = logAndReturn(6 * 7)
echo "반환값: ", ans
```

실행 결과:

```text
6 * 7 = 42
반환값: 42
```

> **참고**: `quote do:`는 내부적으로 위생적(hygienic)으로 동작해 `tmpVal`이 호출 측 변수와 충돌하지 않습니다. 복잡한 매크로일수록 `newTree`를 직접 쌓기보다 `quote do:`를 먼저 고려하면 가독성과 유지보수성이 크게 좋아집니다.

### 컴파일 타임 에러 메시지 내기: `error`

매크로 입력이 예상한 구조가 아닐 때 `error("설명", 문제노드)`를 호출하면, 컴파일러가 **해당 소스 코드 위치**에 정확한 에러 메시지를 표시하며 빌드를 중단합니다.

```nim
import std/macros

macro requirePositiveInt(n: untyped): untyped =
  if n.kind != nnkIntLit:
    error("정수 리터럴만 전달할 수 있습니다.", n)
  if n.intVal <= 0:
    error("양의 정수만 허용됩니다.", n)
  result = n

let ok = requirePositiveInt(10)
# let bad = requirePositiveInt(-3)  # 컴파일 에러: 양의 정수만 허용됩니다.
echo ok
```

---

## 15.3 AST 순회와 변환

`NimNode`는 일반 시퀀스처럼 `len`, `[]`, `for child in node:`로 자식 노드를 순회할 수 있습니다. 또한 `expectKind`와 `expectLen`으로 노드 구조를 간결하게 검증할 수 있습니다.

### 실전 예제: 가변 인자 `debugVars` 매크로

개발 중 자주 쓰는 디버깅 패턴인 `echo "a = ", a, ", b = ", b`를 자동으로 생성하는 `debugVars` 매크로를 만들어 봅시다. `varargs[untyped]`를 받으면 인자 개수에 상관없이 동작합니다.

```nim
import std/macros

macro debugVars(args: varargs[untyped]): untyped =
  result = newStmtList()
  for i, arg in args:
    let label = newLit(arg.repr & " = ")
    let call = newCall(ident"echo", label, arg)
    result.add(call)

let user = "민수"
let age = 28
let scores = @[90, 85, 100]

debugVars(user, age, age + 2, scores)
```

실행 결과:

```text
user = 민수
age = 28
age + 2 = 30
scores = @[90, 85, 100]
```

만약 `debugVars`에 넘긴 인자가 4개라면 컴파일 타임에 정확히 4줄의 `echo` 문이 생성됩니다. 런타임에 루프를 돌거나 리플렉션(reflection) 비용을 치르지 않습니다.

### `expandMacros`로 생성된 코드 검증하기

매크로가 실제로 어떤 Nim 코드를 만들어 냈는지 확인하고 싶을 때는 `std/macros`의 **`expandMacros`** 블록으로 감싸면 컴파일 시점에 생성 결과를 출력해 줍니다.

```nim
import std/macros

expandMacros:
  debugVars(user, age)
```

컴파일 시 출력:

```text
echo "user = ", user
echo "age = ", age
```

매크로 디버깅할 때 가장 믿음직한 친구가 바로 `expandMacros`입니다.

---

## 15.4 미니 DSL 만들기: HTML 태그 빌더 예제

Nim 매크로의 진가는 **도메인 특화 언어(DSL)**를 만들 때 드러납니다. 여기서는 중첩된 Nim 블록을 컴파일 타임에 HTML 문자열 조립 코드로 바꿔 주는 간결한 `html:` 매크로를 작성해 봅시다.

원하는 사용 형태는 다음과 같습니다.

```nim
let page = html:
  div:
    h1("Nim 매크로")
    p("컴파일 타임에 생성됩니다.")
```

이제 AST를 재귀적으로 순회하면서 `String` 누적 코드(`buf.add(...)`)를 생성하는 매크로를 구현해 봅시다.

```nim
import std/macros

proc compileHtmlNode(node, buf: NimNode): NimNode =
  result = newStmtList()
  case node.kind
  of nnkStmtList:
    for child in node:
      result.add(compileHtmlNode(child, buf))
  of nnkCall:
    # 예: div: ... 또는 h1("제목")
    let tag = node[0].repr
    result.add(newCall(ident"add", buf, newLit("<" & tag & ">")))
    for i in 1 ..< node.len:
      result.add(compileHtmlNode(node[i], buf))
    result.add(newCall(ident"add", buf, newLit("</" & tag & ">")))
  of nnkStrLit:
    result.add(newCall(ident"add", buf, node))
  else:
    # 일반 표현식(변수, 함수 호출 등)은 $로 문자열화해 추가
    let asStr = newCall(ident"$", node)
    result.add(newCall(ident"add", buf, asStr))

macro html(body: untyped): string =
  let buf = genSym(nskVar, "buf")
  let genCode = compileHtmlNode(body, buf)
  result = quote do:
    var `buf` = ""
    `genCode`
    `buf`

let title = "Nim 2.x 안내"
let page = html:
  section:
    h1(title)
    p("DSL도 제로 오버헤드로 동작합니다.")

echo page
```

실행 결과:

```text
<section><h1>Nim 2.x 안내</h1><p>DSL도 제로 오버헤드로 동작합니다.</p></section>
```

이 예제의 핵심을 눈여겨보세요.

1. `genSym(nskVar, "buf")`로 고유한 임시 변수 심볼을 만들어, 호출 측에 `buf`라는 변수가 있어도 절대 충돌하지 않습니다.
2. `section:`, `h1(title)`, `p(...)` 같은 태그 해석이 **전부 컴파일 타임**에 끝납니다.
3. 실제 실행되는 코드는 단순히 문자열 버퍼에 `add`를 몇 번 호출하는 것이 전부이므로 런타임 파싱 오버헤드가 **0**입니다.

실제 프로덕션에서는 XSS 방지를 위한 HTML 이스케이프와 속성(`class="card"` 등) 처리를 추가하면 `std/xmltree`나 `karax` 같은 본격적인 DSL 빌더가 됩니다.

---

## 15.5 매크로 작성 시 주의사항과 모범 사례

매크로는 강력하지만, 잘못 사용하면 코드가 읽기 어려워지고 컴파일 에러 메시지가 불친절해질 수 있습니다. 다음 원칙을 지켜 주세요.

### 1. 항상 가장 단순한 도구부터 선택하기

```
proc  →  generic  →  template  →  macro
(가장 단순)                      (가장 강력)
```

일반 `proc`이나 `template`으로 충분히 표현되는 기능을 굳이 `macro`로 작성하지 마세요. 매크로는 **AST 구조 자체를 분석·변환해야 할 때**만 꺼내는 비장의 카드입니다.

### 2. `std/macros` 자주 쓰는 헬퍼 요약

| 함수 / 프로시저 | 역할 |
| :--- | :--- |
| `ident("name")` | 새 `nnkIdent` 노드 생성 |
| `genSym(nskVar, "tmp")` | 호출 측과 충돌하지 않는 고유 심볼 생성 |
| `newLit(val)` | 리터럴 노드 생성 (`int`, `string`, `bool` 등) |
| `newCall(fn, args...)` | 함수 호출(`nnkCall`) 노드 생성 |
| `newStmtList(stmts...)` | 문장 목록(`nnkStmtList`) 노드 생성 |
| `infix(lhs, "+", rhs)` | 중위 연산자(`nnkInfix`) 노드 생성 |
| `expectKind(node, kind)` | 노드 종류 검증 (불일치 시 컴파일 에러) |
| `error(msg, node)` | 특정 노드 위치에 컴파일 에러 출력 |
| `quote do: ...` | 일반 Nim 문법으로 AST 조각 생성 |
| `dumpTree` / `expandMacros` | 입력 AST 확인 / 매크로 확장 결과 확인 |

### 3. `untyped` vs `typed` 매크로 조합

`untyped` 매크로는 어떤 문법이든 받을 수 있는 대신, 아직 변수의 타입(`getType`)을 알 수 없습니다. 반면 `typed` 매크로는 타입 정보를 조회할 수 있지만, 유효하지 않은 문법이나 선언되지 않은 식별자는 인자로 넘길 수 없습니다. 실무에서는 `untyped` 매크로로 구조를 검증·변환한 뒤, 필요할 때 내부에서 `typed` 헬퍼를 호출하는 식으로 역할을 나누면 깔끔합니다.

---

## 요약

- **`macro`**는 컴파일 타임 VM에서 **`NimNode`** AST를 받아 분석·검증·생성·변환하는 프로그램입니다.
- AST 구조를 파악할 때는 **`dumpTree`**, **`dumpAstGen`**, **`treeRepr`**, **`lispRepr`**를 활용하고, 생성된 결과 코드는 **`expandMacros`**로 검증합니다.
- 노드를 조립할 때는 `newStmtList`, `newCall`, `newLit`, `ident`를 쓰거나, 가독성이 뛰어난 **`quote do:`** 블록과 백틱(`` `var` ``) 삽입을 활용합니다.
- 임시 변수는 **`genSym`**으로 만들어 이름 충돌을 방지하고, 잘못된 입력은 `expectKind`와 **`error(msg, node)`**로 친절한 컴파일 에러를 제공하세요.
- 매크로를 쓰면 HTML 빌더 같은 직관적인 **DSL**을 **제로 런타임 오버헤드**로 구현할 수 있지만, 항상 `proc` → `generic` → `template` → `macro` 순서로 필요성을 검토하세요.

---

## 연습문제

1. **AST 관찰**: `dumpTree`와 `dumpAstGen`을 사용해 `if x > 0: echo "양수" else: echo "음수 이하"`의 AST 구조를 확인하고, 최상위 노드부터 리프 노드까지 어떤 `NimNodeKind`가 나타나는지 정리해 보세요.
2. **`quote do:` 실습**: 표현식 `expr`을 인자로 받아 실행한 뒤, `expr`의 원본 코드(`repr`)와 결과값을 함께 `"표현식 => 값"` 형태로 출력하는 `macro showExpr(expr: untyped): untyped`를 작성하세요.
3. **가변 인자 변환**: 정수 또는 문자열 리터럴 여러 개를 받아 컴파일 타임에 하나의 문자열로 이어 붙여 `const`처럼 반환하는 `macro joinLits(args: varargs[untyped]): string`을 작성하세요. 리터럴이 아닌 노드가 들어오면 `error`로 빌드를 중단시키세요.
4. **HTML DSL 확장**: 15.4절의 `html:` 매크로에 `expectKind` 검사를 보강하고, `ul` / `li` 중첩 목록과 `a` 태그를 포함한 간단한 내비게이션 HTML을 생성해 보세요.
5. **설계 판단**: 다음 요구사항을 각각 `proc`, `generic`, `template`, `macro` 중 무엇으로 구현하는 것이 가장 적절한지 고르고 이유를 적어 보세요.
   - (a) 두 정수의 최대공약수 계산
   - (b) 디버그 모드에서만 인자를 평가해 로그 출력
   - (c) 임의의 `object` 타입의 모든 필드 이름과 값을 JSON 문자열로 직렬화하는 코드 자동 생성
   - (d) 임의의 타입 `T` 시퀀스에서 중복 제거

---

📖 [◀ 이전: 14장. 템플릿(template)과 컴파일 타임 실행](ch14-템플릿과컴파일타임.md) | [목차](00-목차.md) | [다음: 16장. C/C++ 상호운용(importc)과 표준 라이브러리 ▶](ch16-C상호운용과표준라이브러리.md)
