# 6장. 추상 구문 트리(AST)와 Visitor 패턴

[◀ 이전: 5장. 재귀 하강 파서와 연산자 우선순위](ch05-재귀하강파서와연산자우선순위.md) | [📖 목차](00-목차.md) | [다음: 7장. 트리워크 인터프리터 구현 ▶](ch07-트리워크인터프리터구현.md)

---

5장의 파서 코드에서는 `Binary`, `Literal`, `If`, `While` 같은 노드 객체를 조립해 반환했습니다. 이 객체들이 서로 부모-자식으로 연결되어 이루는 자료구조가 바로 **추상 구문 트리(Abstract Syntax Tree, AST)**입니다.

AST는 컴파일러와 인터프리터의 프론트엔드(렉서·파서)와 백엔드(의미 분석기·최적화기·인터프리터·코드 생성기)를 잇는 **핵심 중간 데이터 계약**입니다. 이 장에서는 파스 트리(CST)와 AST의 차이를 분명히 하고, Python 3.12의 `dataclass(frozen=True, slots=True)`를 활용한 깔끔한 AST 설계, **Visitor 패턴**과 **구조적 패턴 매칭(`match`/`case`)**의 비교, 그리고 AST를 사람이 읽기 쉽게 출력하는 **AstPrinter**와 **코드 자동 생성기**까지 구현해 봅니다.

---

## 6.1 파스 트리(CST) vs 추상 구문 트리(AST)

수식 `(1 + 2) * 3`을 예로 두 트리를 비교해 봅시다.

```mermaid
flowchart TD
    subgraph CST["파스 트리 (CST) — 문법 규칙 흔적이 모두 남음"]
        cE["expr"] --> cT["term"]
        cT --> cF1["factor"]
        cF1 --> cLP["'('"]
        cF1 --> cE2["expr"]
        cF1 --> cRP["')'"]
        cE2 --> cN1["1"]
        cE2 --> cP["'+'"]
        cE2 --> cN2["2"]
        cT --> cM["'*'"]
        cT --> cF2["factor"]
        cF2 --> cN3["3"]
    end

    subgraph AST["추상 구문 트리 (AST) — 의미 구조만 남음"]
        aM["Binary('*')"] --> aP["Binary('+')"]
        aM --> aN3["Literal(3)"]
        aP --> aN1["Literal(1)"]
        aP --> aN2["Literal(2)"]
    end
```

| 비교 항목 | 파스 트리 (CST) | 추상 구문 트리 (AST) |
| :--- | :--- | :--- |
| 문법적 장식(괄호, `;`, `,`) | 모두 노드로 보존 | 구조로 흡수되어 제거됨 |
| 중간 비단말(`term`, `factor`) | 모두 존재 | 제거됨 |
| 노드 수 / 메모리 사용량 | 큼 | 작고 간결함 |
| 주 용도 | 코드 포매터, IDE 리팩터링 도구 | 타입 체커, 최적화, 인터프리터, 코드 생성 |

> [!NOTE]
> `Grouping` 노드를 AST에 남겨 두는 경우도 있습니다(예: 본서의 LoxMini). 실행 의미는 내부 `expression`과 동일하지만, AstPrinter로 괄호 구조를 디버깅하거나 10장의 정적 분석기에서 명시적 괄호 표현식을 구분할 때 유용합니다.

---

## 6.2 Python 3.12+로 LoxMini AST 노드 설계하기

현대 Python에서는 `dataclass(frozen=True, slots=True)`를 사용하면 AST 노드를 다음 장점으로 설계할 수 있습니다.

- **불변성(`frozen=True`)**: 평가기나 타입 체커가 순회 도중 실수로 AST를 변형하는 버그를 원천 차단합니다.
- **메모리 효율(`slots=True`)**: 수만 개의 노드가 생성될 때 인스턴스별 `__dict__`를 만들지 않아 메모리와 속성 접근 속도가 개선됩니다.
- **가독성 있는 `__repr__` & 값 동등성(`__eq__`)**: 단위 테스트에서 `assert parse("1 + 2") == Binary(...)`처럼 직관적으로 비교할 수 있습니다.

```python
# ast_nodes.py
from __future__ import annotations
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Any, Generic, TypeVar

from tokens import Token

R = TypeVar("R")


# ============================================================
# 표현식 (Expression) AST
# ============================================================

class Expr(ABC):
    """값을 평가하여 반환하는 모든 표현식 노드의 기반 클래스."""

    @abstractmethod
    def accept(self, visitor: ExprVisitor[R]) -> R:
        raise NotImplementedError


@dataclass(frozen=True, slots=True)
class Assign(Expr):
    name: Token
    value: Expr

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_assign_expr(self)


@dataclass(frozen=True, slots=True)
class Binary(Expr):
    left: Expr
    operator: Token
    right: Expr

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_binary_expr(self)


@dataclass(frozen=True, slots=True)
class Call(Expr):
    callee: Expr
    paren: Token  # 런타임 에러 위치 보고용 닫는 괄호 토큰
    arguments: list[Expr]

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_call_expr(self)


@dataclass(frozen=True, slots=True)
class Grouping(Expr):
    expression: Expr

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_grouping_expr(self)


@dataclass(frozen=True, slots=True)
class Literal(Expr):
    value: Any

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_literal_expr(self)


@dataclass(frozen=True, slots=True)
class Logical(Expr):
    left: Expr
    operator: Token
    right: Expr

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_logical_expr(self)


@dataclass(frozen=True, slots=True)
class Unary(Expr):
    operator: Token
    right: Expr

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_unary_expr(self)


@dataclass(frozen=True, slots=True)
class Variable(Expr):
    name: Token

    def accept(self, visitor: ExprVisitor[R]) -> R:
        return visitor.visit_variable_expr(self)


# ============================================================
# 문장 (Statement) AST
# ============================================================

class Stmt(ABC):
    """부수 효과나 제어 흐름을 수행하는 모든 문장 노드의 기반 클래스."""

    @abstractmethod
    def accept(self, visitor: StmtVisitor[R]) -> R:
        raise NotImplementedError


@dataclass(frozen=True, slots=True)
class Block(Stmt):
    statements: list[Stmt]

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_block_stmt(self)


@dataclass(frozen=True, slots=True)
class Expression(Stmt):
    expression: Expr

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_expression_stmt(self)


@dataclass(frozen=True, slots=True)
class Function(Stmt):
    name: Token
    params: list[Token]
    body: list[Stmt]

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_function_stmt(self)


@dataclass(frozen=True, slots=True)
class If(Stmt):
    condition: Expr
    then_branch: Stmt
    else_branch: Stmt | None

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_if_stmt(self)


@dataclass(frozen=True, slots=True)
class Print(Stmt):
    expression: Expr

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_print_stmt(self)


@dataclass(frozen=True, slots=True)
class Return(Stmt):
    keyword: Token
    value: Expr | None

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_return_stmt(self)


@dataclass(frozen=True, slots=True)
class Var(Stmt):
    name: Token
    initializer: Expr | None

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_var_stmt(self)


@dataclass(frozen=True, slots=True)
class While(Stmt):
    condition: Expr
    body: Stmt

    def accept(self, visitor: StmtVisitor[R]) -> R:
        return visitor.visit_while_stmt(self)
```

> [!WARNING]
> **frozen dataclass + 리스트 필드 주의**
> `Call.arguments`, `Block.statements`, `Function.params`, `Function.body`를 `list` 대신 `tuple`로 선언하면 해시 가능(hashable)해져 진정한 불변 AST가 됩니다. 이 책의 예제에서는 파서와의 호환성 및 가독성을 위해 `list`를 사용하되, 생성 이후 절대 `.append()` 등으로 수정하지 않는 규약을 지킵니다.

---

## 6.3 Visitor 패턴이 필요한 이유 (Expression Problem)

AST 노드 종류는 16개 남짓이지만, 이 AST 위에서 수행할 **연산(패스, Pass)**은 계속 늘어납니다.

- AST 출력기 (`AstPrinter`)
- 트리워크 인터프리터 (`Interpreter`, 7장)
- 스코프 해석기 (`Resolver`, 8장)
- 정적 타입 체커 (`TypeChecker`, 10장)
- 상수 폴딩 최적화기 (`ConstantFolder`, 11장)
- 바이트코드 컴파일러 (`Compiler`, 13장)

만약 `evaluate()`, `type_check()`, `print()`, `compile()` 메서드를 각 AST 클래스(`Binary`, `Unary`, ...) 안에 직접 넣는다면, 새 패스를 추가할 때마다 **모든 AST 파일과 클래스를 열어서 수정**해야 합니다.

### Visitor 패턴(이중 디스패치, Double Dispatch)

**Visitor 패턴**은 데이터 구조(AST 노드)와 그 위에서 수행되는 연산(Visitor 클래스)을 완전히 분리합니다.

```python
# ast_nodes.py (하단에 추가)
class ExprVisitor(ABC, Generic[R]):
    @abstractmethod
    def visit_assign_expr(self, expr: Assign) -> R: ...
    @abstractmethod
    def visit_binary_expr(self, expr: Binary) -> R: ...
    @abstractmethod
    def visit_call_expr(self, expr: Call) -> R: ...
    @abstractmethod
    def visit_grouping_expr(self, expr: Grouping) -> R: ...
    @abstractmethod
    def visit_literal_expr(self, expr: Literal) -> R: ...
    @abstractmethod
    def visit_logical_expr(self, expr: Logical) -> R: ...
    @abstractmethod
    def visit_unary_expr(self, expr: Unary) -> R: ...
    @abstractmethod
    def visit_variable_expr(self, expr: Variable) -> R: ...


class StmtVisitor(ABC, Generic[R]):
    @abstractmethod
    def visit_block_stmt(self, stmt: Block) -> R: ...
    @abstractmethod
    def visit_expression_stmt(self, stmt: Expression) -> R: ...
    @abstractmethod
    def visit_function_stmt(self, stmt: Function) -> R: ...
    @abstractmethod
    def visit_if_stmt(self, stmt: If) -> R: ...
    @abstractmethod
    def visit_print_stmt(self, stmt: Print) -> R: ...
    @abstractmethod
    def visit_return_stmt(self, stmt: Return) -> R: ...
    @abstractmethod
    def visit_var_stmt(self, stmt: Var) -> R: ...
    @abstractmethod
    def visit_while_stmt(self, stmt: While) -> R: ...
```

### 호출 흐름(Double Dispatch)

1. 클라이언트가 `expr.accept(interpreter)`를 호출합니다. (1차 디스패치: `expr`의 실제 런타임 타입 결정, 예: `Binary`)
2. `Binary.accept()`가 `visitor.visit_binary_expr(self)`를 호출합니다. (2차 디스패치: `visitor`의 실제 타입 결정, 예: `Interpreter`)

덕분에 `isinstance()` 분기문 없이도 **노드 타입 × 패스 종류** 조합에 정확히 맞는 메서드가 호출됩니다. 또한 `ABC`와 `@abstractmethod` 덕분에 새 AST 노드를 추가하고 어떤 패스에서 처리를 깜빡하면 객체 생성 시점에 즉시 `TypeError`로 알려 줍니다.

### 대안: Python 3.10+ 구조적 패턴 매칭 (`match`/`case`)

Python 3.10 이상에서는 함수형 언어(Rust의 `match`, Haskell)처럼 Visitor 보일러플레이트 없이도 AST를 우아하게 순회할 수 있습니다.

```python
def format_expr(expr: Expr) -> str:
    match expr:
        case Literal(value=None):
            return "nil"
        case Literal(value=v):
            return str(v).lower() if isinstance(v, bool) else str(v)
        case Grouping(expression=inner):
            return f"(group {format_expr(inner)})"
        case Unary(operator=op, right=right):
            return f"({op.lexeme} {format_expr(right)})"
        case Binary(left=left, operator=op, right=right):
            return f"({op.lexeme} {format_expr(left)} {format_expr(right)})"
        case _:
            raise TypeError(f"지원하지 않는 노드: {type(expr).__name__}")
```

| 방식 | 장점 | 단점 |
| :--- | :--- | :--- |
| **Visitor 패턴** | 언어 독립적(Java/C++/TS 동일), `@abstractmethod`로 누락 즉시 감지 | 보일러플레이트(`accept`, `visit_*`)가 다소 김 |
| **`match`/`case`** | 매우 간결하고 중첩 패턴 매칭 가능 | 런타임 누락 검사는 정적 체커(mypy/pyright)의 exhaustiveness 체크에 의존 |

> [!TIP]
> 이 책은 컴파일러 고전 패턴 학습을 위해 **Visitor 패턴**을 기본으로 구현합니다. 이후 11장의 최적화 패스나 본인만의 확장 기능에서는 `match`/`case`를 자유롭게 병행해 보세요.

---

## 6.4 실전: S-표현식 AstPrinter 구현하기

파서가 생성한 AST가 연산자 우선순위와 결합 법칙을 올바르게 반영했는지 눈으로 확인하는 가장 좋은 방법은 Lisp 스타일의 **S-표현식(괄호 전위 표기법)**으로 출력하는 `AstPrinter`를 만드는 것입니다.

```python
# ast_printer.py
from __future__ import annotations
from ast_nodes import (
    Assign, Binary, Call, Expr, ExprVisitor,
    Grouping, Literal, Logical, Unary, Variable,
)


class AstPrinter(ExprVisitor[str]):
    def format(self, expr: Expr) -> str:
        return expr.accept(self)

    def _parenthesize(self, name: str, *exprs: Expr) -> str:
        parts = " ".join(expr.accept(self) for expr in exprs)
        return f"({name} {parts})"

    def visit_assign_expr(self, expr: Assign) -> str:
        return self._parenthesize(f"= {expr.name.lexeme}", expr.value)

    def visit_binary_expr(self, expr: Binary) -> str:
        return self._parenthesize(expr.operator.lexeme, expr.left, expr.right)

    def visit_call_expr(self, expr: Call) -> str:
        return self._parenthesize("call", expr.callee, *expr.arguments)

    def visit_grouping_expr(self, expr: Grouping) -> str:
        return self._parenthesize("group", expr.expression)

    def visit_literal_expr(self, expr: Literal) -> str:
        if expr.value is None:
            return "nil"
        if isinstance(expr.value, bool):
            return "true" if expr.value else "false"
        if isinstance(expr.value, str):
            return f'"{expr.value}"'
        return str(expr.value)

    def visit_logical_expr(self, expr: Logical) -> str:
        return self._parenthesize(expr.operator.lexeme, expr.left, expr.right)

    def visit_unary_expr(self, expr: Unary) -> str:
        return self._parenthesize(expr.operator.lexeme, expr.right)

    def visit_variable_expr(self, expr: Variable) -> str:
        return expr.name.lexeme


if __name__ == "__main__":
    from tokens import Token, TokenType

    # 수식: -123 * (45.67)
    tree = Binary(
        left=Unary(Token(TokenType.MINUS, "-", None, 1), Literal(123)),
        operator=Token(TokenType.STAR, "*", None, 1),
        right=Grouping(Literal(45.67)),
    )
    print(AstPrinter().format(tree))
```

실행 결과:

```text
(* (- 123) (group 45.67))
```

`-123 * (45.67)`이 정확히 `(* (- 123) (group 45.67))`로 묶인 것을 한눈에 검증할 수 있습니다.

---

## 6.5 AST 정의 자동 생성 스크립트(메타프로그래밍)

실무 컴파일러(예: LLVM의 TableGen, Roslyn, Python의 ASDL)는 수십~수백 개의 AST 노드를 손으로 반복 작성하지 않고, **간단한 스키마 명세에서 AST 클래스를 자동 생성**합니다.

```python
# generate_ast.py
from __future__ import annotations
from pathlib import Path


EXPR_SPECS = [
    ("Assign",   "name: Token, value: Expr"),
    ("Binary",   "left: Expr, operator: Token, right: Expr"),
    ("Grouping", "expression: Expr"),
    ("Literal",  "value: Any"),
    ("Unary",    "operator: Token, right: Expr"),
    ("Variable", "name: Token"),
]


def render_expr_module(base: str, specs: list[tuple[str, str]]) -> str:
    lines = [
        "# 자동 생성된 AST 파일 — 직접 수정하지 마세요.",
        "from __future__ import annotations",
        "from abc import ABC, abstractmethod",
        "from dataclasses import dataclass",
        "from typing import Any, Generic, TypeVar",
        "from tokens import Token",
        "",
        'R = TypeVar("R")',
        "",
        f"class {base}(ABC):",
        "    @abstractmethod",
        f"    def accept(self, visitor: {base}Visitor[R]) -> R: ...",
        "",
        f"class {base}Visitor(ABC, Generic[R]):",
    ]
    for cls_name, _ in specs:
        lines.append("    @abstractmethod")
        lines.append(
            f"    def visit_{cls_name.lower()}_{base.lower()}"
            f"(self, node: {cls_name}) -> R: ..."
        )
    lines.append("")
    for cls_name, fields in specs:
        lines.append("@dataclass(frozen=True, slots=True)")
        lines.append(f"class {cls_name}({base}):")
        for field in fields.split(","):
            lines.append(f"    {field.strip()}")
        lines.append("")
        lines.append(f"    def accept(self, visitor: {base}Visitor[R]) -> R:")
        lines.append(
            f"        return visitor.visit_{cls_name.lower()}_{base.lower()}(self)"
        )
        lines.append("")
    return "\n".join(lines)


if __name__ == "__main__":
    out = render_expr_module("Expr", EXPR_SPECS)
    print(out[:450], "...")
    # 필요 시: Path("generated_expr.py").write_text(out, encoding="utf-8")
```

이처럼 작은 코드 생성기를 두면 노드에 새 필드를 추가하거나 `Stmt` 노드를 확장할 때 오타와 Visitor 인터페이스 불일치를 완벽히 방지할 수 있습니다.

---

## 요약

- **AST(추상 구문 트리)**는 괄호, 세미콜론 같은 문법적 장식을 제거하고 프로그램의 의미 구조만 남긴 트리 자료구조입니다.
- Python 3.12에서는 `@dataclass(frozen=True, slots=True)`를 사용해 불변이고 메모리 효율적인 AST 노드를 정의합니다.
- **Visitor 패턴**은 이중 디스패치를 통해 AST 데이터 구조와 연산 패스(출력, 평가, 타입 검사, 컴파일)를 분리합니다.
- Python 3.10+의 **`match`/`case`**는 Visitor의 보일러플레이트를 줄이는 현대적인 대안입니다.
- **AstPrinter**로 AST를 S-표현식으로 출력하면 파서의 우선순위·결합 법칙 버그를 빠르게 눈으로 검증할 수 있습니다.

---

## 연습문제

1. **역폴란드 표기법(RPN) 출력기**: `ExprVisitor[str]`를 구현하는 `RpnPrinter` 클래스를 작성하여, `(1 + 2) * (4 - 3)`이 `1 2 + 4 3 - *`로 출력되게 하세요.
2. **문장(Statement)까지 지원하는 Pretty Printer**: `AstPrinter`가 `StmtVisitor[str]`도 함께 구현하도록 확장하여 `if`, `while`, `var`, `print`, `block` 문장까지 들여쓰기된 트리 형태로 출력해 보세요.
3. **AST 깊이 계산기**: `match`/`case`를 사용하여 임의의 `Expr` AST의 최대 트리 깊이를 반환하는 함수 `expr_depth(expr: Expr) -> int`를 작성하세요.
4. **불변 튜플 리팩터링**: `ast_nodes.py`의 `Call.arguments`, `Block.statements`, `Function.params`, `Function.body` 타입을 `tuple`로 바꾸고, 파서가 해당 튜플을 넘기도록 수정한 뒤 `hash(tree)`가 정상 동작하는지 확인하세요.

---

[◀ 이전: 5장. 재귀 하강 파서와 연산자 우선순위](ch05-재귀하강파서와연산자우선순위.md) | [📖 목차](00-목차.md) | [다음: 7장. 트리워크 인터프리터 구현 ▶](ch07-트리워크인터프리터구현.md)
