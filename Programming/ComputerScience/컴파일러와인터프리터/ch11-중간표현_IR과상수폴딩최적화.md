# 11장. 중간 표현(IR)과 상수 폴딩 최적화

[◀ 이전: 10장. 의미 분석과 정적 타입 체커](ch10-의미분석과정적타입체커.md) | [📖 목차](00-목차.md) | [다음: 12장. 바이트코드 설계와 스택 기반 VM ▶](ch12-바이트코드설계와스택기반VM.md)

---

지금까지 만든 언어 프론트엔드는 소스 코드를 읽어 AST로 만들고, 스코프와 타입까지 검증했습니다. 이제 이 AST를 곧바로 바이트코드 VM(12장)이나 네이티브 코드로 변환할 수도 있지만, 현대 컴파일러들은 그 사이에 **중간 표현(IR, Intermediate Representation)** 계층을 둡니다.

이 장에서는 가장 직관적이고 실용적인 중간 표현인 **3-주소 코드(TAC, Three-Address Code)** 를 설계하고, AST를 TAC로 낮추는(lowering) 생성기를 구현합니다. 이어서 **상수 폴딩(constant folding)**, **상수 전파(constant propagation)**, **대수적 단순화(algebraic simplification)**, 그리고 **죽은 코드 제거(dead code elimination)** 최적화 패스를 Python 3.12+로 직접 작성해 최적화 전후의 IR 변화를 확인해 봅시다.

---

## 11.1 왜 중간 표현(IR)이 필요한가?

만약 `M`개의 프로그래밍 언어를 `N`개의 CPU 아키텍처(x86-64, ARM64, WASM 등)로 컴파일해야 한다고 가정해 봅시다. IR이 없으면 `M × N`개의 번역기와 최적화기를 만들어야 합니다. 하지만 공통 IR을 가운데 두면 **`M`개의 프론트엔드 + `N`개의 백엔드 = `M + N`** 으로 복잡도가 줄어들고, 모든 언어와 타깃이 같은 최적화 패스를 공유할 수 있습니다.

```mermaid
flowchart LR
    subgraph Front["프론트엔드 (M개)"]
        L1["LoxMini"]
        L2["Rust / C"]
        L3["Swift"]
    end
    subgraph Mid["공통 미들엔드"]
        IR["IR (TAC / SSA)"]
        OPT["최적화 패스<br/>폴딩 · 전파 · DCE"]
        IR --> OPT
    end
    subgraph Back["백엔드 (N개)"]
        B1["스택 VM 바이트코드"]
        B2["x86-64"]
        B3["ARM64 / WASM"]
    end
    L1 --> IR
    L2 --> IR
    L3 --> IR
    OPT --> B1
    OPT --> B2
    OPT --> B3
```

### IR의 계층과 3-주소 코드(TAC)

| IR 형태 | 특징 | 대표 사례 |
| --- | --- | --- |
| **HIR (고수준 IR)** | AST와 비슷하며 루프/구조체 등 언어 의미를 유지 | Rust HIR, Python AST |
| **MIR (중간 IR)** | 제어 흐름이 `Label`/`Jump`로 평탄화된 명령어 시퀀스 | **3-주소 코드(TAC)**, LLVM IR(SSA) |
| **LIR (저수준 IR)** | 실제 레지스터·스택·타깃 명령어에 매우 가까움 | Cranelift VCode, GCC RTL |

**3-주소 코드(TAC, Three-Address Code)** 는 각 명령어가 **최대 3개의 피연산자(결과 1개 + 입력 2개)** 만 갖는 단순한 선형 명령어 형태입니다. 중첩된 식 `a + b * c`는 임시 변수(`t0`, `t1`, ...)를 사용해 다음과 같이 평탄화됩니다.

```text
t0 = b * c
t1 = a + t0
```

이처럼 모든 중간 계산이 명시적 이름을 갖게 되면, **복잡한 트리 순회 없이 단순한 리스트 순회만으로 최적화를 작성**할 수 있습니다.

---

## 11.2 TAC 명령어 설계와 AST 로어링(Lowering)

TAC 명령어 집합은 작고 직관적으로 유지합니다.

- `Copy(dst, src)`: `dst = src`
- `BinOp(dst, left, op, right)`: `dst = left op right`
- `UnOp(dst, op, operand)`: `dst = op operand`
- `Label(name)`: `L0:`
- `Jump(target)`: `goto L0`
- `CondJump(cond, target)`: `if_false cond goto L0`
- `Print(value)`: `print value`
- `Return(value)`: `return value`

```python
# tac.py
from __future__ import annotations

from dataclasses import dataclass
from typing import Any

# 피연산자 타입: 변수명(str) 또는 상수 리터럴(int | float | bool | str | None)
Operand = int | float | bool | str | None


@dataclass(frozen=True)
class Var:
    """변수 또는 임시 레지스터(t0, t1, ...)를 상수 문자열과 구분하기 위한 래퍼."""
    name: str

    def __str__(self) -> str:
        return self.name


def fmt_op(op: Operand | Var) -> str:
    if isinstance(op, Var):
        return op.name
    if isinstance(op, str):
        return f'"{op}"'
    if isinstance(op, bool):
        return "true" if op else "false"
    if op is None:
        return "nil"
    return str(op)


@dataclass(frozen=True)
class Copy:
    dst: Var
    src: Operand | Var
    def __str__(self) -> str: return f"    {self.dst} = {fmt_op(self.src)}"

@dataclass(frozen=True)
class BinOp:
    dst: Var
    left: Operand | Var
    op: str
    right: Operand | Var
    def __str__(self) -> str: return f"    {self.dst} = {fmt_op(self.left)} {self.op} {fmt_op(self.right)}"

@dataclass(frozen=True)
class UnOp:
    dst: Var
    op: str
    operand: Operand | Var
    def __str__(self) -> str: return f"    {self.dst} = {self.op}{fmt_op(self.operand)}"

@dataclass(frozen=True)
class Label:
    name: str
    def __str__(self) -> str: return f"{self.name}:"

@dataclass(frozen=True)
class Jump:
    target: str
    def __str__(self) -> str: return f"    goto {self.target}"

@dataclass(frozen=True)
class CondJump:
    cond: Operand | Var
    target: str
    def __str__(self) -> str: return f"    if_false {fmt_op(self.cond)} goto {self.target}"

@dataclass(frozen=True)
class Print:
    value: Operand | Var
    def __str__(self) -> str: return f"    print {fmt_op(self.value)}"

@dataclass(frozen=True)
class Return:
    value: Operand | Var | None
    def __str__(self) -> str: return f"    return {fmt_op(self.value)}" if self.value is not None else "    return"

Instr = Copy | BinOp | UnOp | Label | Jump | CondJump | Print | Return
```

> [!NOTE]
> `Var("hello")`와 문자열 상수 `"hello"`를 타입 수준에서 분리해 두면, 최적화 패스가 변수 이름과 문자열 리터럴을 혼동해 잘못 폴딩하는 버그를 원천적으로 방지할 수 있습니다.

### AST → TAC 변환기 (`TACGenerator`)

```python
# --- 입력용 간결한 AST 노드 ---
@dataclass
class Literal:
    value: Any

@dataclass
class Variable:
    name: str

@dataclass
class Binary:
    left: Any
    op: str
    right: Any

@dataclass
class Unary:
    op: str
    operand: Any

@dataclass
class VarStmt:
    name: str
    init: Any

@dataclass
class PrintStmt:
    expr: Any

@dataclass
class IfStmt:
    cond: Any
    then_branch: list[Any]
    else_branch: list[Any] | None = None

@dataclass
class ReturnStmt:
    value: Any | None


class TACGenerator:
    """AST를 3-주소 코드(TAC) 명령어 리스트로 낮춥니다."""

    def __init__(self) -> None:
        self.code: list[Instr] = []
        self._temp_id = 0
        self._label_id = 0

    def new_temp(self) -> Var:
        name = f"t{self._temp_id}"
        self._temp_id += 1
        return Var(name)

    def new_label(self) -> str:
        name = f"L{self._label_id}"
        self._label_id += 1
        return name

    def generate(self, stmts: list[Any]) -> list[Instr]:
        for s in stmts:
            self.gen_stmt(s)
        return self.code

    def gen_stmt(self, stmt: Any) -> None:
        match stmt:
            case VarStmt(name, init):
                val = self.gen_expr(init)
                self.code.append(Copy(Var(name), val))
            case PrintStmt(expr):
                val = self.gen_expr(expr)
                self.code.append(Print(val))
            case IfStmt(cond, then_b, else_b):
                cval = self.gen_expr(cond)
                else_lbl = self.new_label()
                end_lbl = self.new_label()
                self.code.append(CondJump(cval, else_lbl))
                for s in then_b:
                    self.gen_stmt(s)
                if else_b is not None:
                    self.code.append(Jump(end_lbl))
                self.code.append(Label(else_lbl))
                if else_b is not None:
                    for s in else_b:
                        self.gen_stmt(s)
                    self.code.append(Label(end_lbl))
            case ReturnStmt(value):
                val = self.gen_expr(value) if value is not None else None
                self.code.append(Return(val))
            case _:
                raise TypeError(f"지원하지 않는 문장 노드: {type(stmt).__name__}")

    def gen_expr(self, expr: Any) -> Operand | Var:
        match expr:
            case Literal(value):
                return value
            case Variable(name):
                return Var(name)
            case Unary(op, operand):
                val = self.gen_expr(operand)
                dst = self.new_temp()
                self.code.append(UnOp(dst, op, val))
                return dst
            case Binary(left, op, right):
                lv = self.gen_expr(left)
                rv = self.gen_expr(right)
                dst = self.new_temp()
                self.code.append(BinOp(dst, lv, op, rv))
                return dst
            case _:
                raise TypeError(f"지원하지 않는 식 노드: {type(expr).__name__}")
```

---

## 11.3 4가지 핵심 최적화 패스

단순한 최적화 패스 몇 개를 **변화가 없을 때까지 반복(fixed-point iteration)** 실행하면, 서로 시너지를 내며 놀랄 만큼 깔끔한 코드가 만들어집니다.

1. **상수 폴딩 (Constant Folding)**
   - 양쪽 피연산자가 모두 상수인 `BinOp`/`UnOp`를 컴파일 타임에 직접 계산해 `Copy`로 바꿉니다.
   - 예: `t0 = 2 + 3` → `t0 = 5`
   - 주의: **0으로 나누기(`x / 0`)** 같은 런타임 오류가 발생할 연산은 폴딩하지 않고 남겨 두어야 합니다.

2. **상수 전파 (Constant Propagation)**
   - `t0 = 5`처럼 변수에 상수가 대입된 것을 기록해 두었다가, 이후 참조를 상수 `5`로 치환합니다.
   - 주의: **`Label:`을 만나면** 다른 분기에서 값이 바뀌어 올 수 있으므로, 기본 블록(basic block) 단위로 상수 환경(`consts.clear()`)을 초기화해야 안전합니다.

3. **대수적 단순화 (Algebraic Simplification)**
   - `x + 0` → `x`, `x - 0` → `x`, `x * 1` → `x`, `x * 0` → `0`처럼 항등원/영원을 단순화합니다.
   - `if_false true goto L0`처럼 조건이 항상 참인 분기는 아예 제거하고, `if_false false goto L0`는 무조건 점프 `goto L0`로 바꿉니다.

4. **죽은 코드 제거 (Dead Code Elimination, DCE)**
   - **도달 불가능 코드 제거**: `goto`나 `return` 직후부터 다음 `Label:`이 나오기 전까지의 명령어는 절대 실행되지 않으므로 삭제합니다.
   - **미사용 대입 제거**: `Print`, `Return`, `CondJump` 등에서 한 번도 읽히지 않는 임시 변수/변수에 대한 대입(`Copy`, `BinOp`, `UnOp`)을 삭제합니다.

```python
# optimizer.py
from __future__ import annotations

from tac import BinOp, CondJump, Copy, Instr, Jump, Label, Operand, Print, Return, UnOp, Var


def is_const(x: Operand | Var) -> bool:
    return not isinstance(x, Var)


def eval_binop(left: Operand, op: str, right: Operand) -> tuple[bool, Operand]:
    """안전하게 컴파일 타임 계산이 가능하면 (True, 결과)를 반환."""
    try:
        if isinstance(left, (int, float)) and not isinstance(left, bool) and \
           isinstance(right, (int, float)) and not isinstance(right, bool):
            match op:
                case "+": return True, left + right
                case "-": return True, left - right
                case "*": return True, left * right
                case "/":
                    if right == 0:
                        return False, None  # 0 나눗셈은 런타임에 맡김
                    return True, left / right
                case "<": return True, left < right
                case "<=": return True, left <= right
                case ">": return True, left > right
                case ">=": return True, left >= right
                case "==": return True, left == right
                case "!=": return True, left != right
        if op == "+" and isinstance(left, str) and isinstance(right, str):
            return True, left + right
        if op == "==" and type(left) is type(right):
            return True, left == right
        if op == "!=" and type(left) is type(right):
            return True, left != right
    except Exception:
        return False, None
    return False, None


def fold_and_propagate(code: list[Instr]) -> tuple[list[Instr], bool]:
    """상수 폴딩 + 기본 블록 단위 상수 전파 + 대수적 단순화."""
    out: list[Instr] = []
    consts: dict[str, Operand] = {}
    changed = False

    def subst(x: Operand | Var) -> Operand | Var:
        if isinstance(x, Var) and x.name in consts:
            return consts[x.name]
        return x

    for instr in code:
        match instr:
            case Label():
                # 다른 경로에서 합류할 수 있으므로 알려진 상수 정보를 초기화
                consts.clear()
                out.append(instr)

            case Copy(dst, src):
                new_src = subst(src)
                if new_src != src:
                    changed = True
                if is_const(new_src):
                    consts[dst.name] = new_src  # type: ignore[assignment]
                else:
                    consts.pop(dst.name, None)
                out.append(Copy(dst, new_src))

            case UnOp(dst, op, operand):
                new_op = subst(operand)
                if new_op != operand:
                    changed = True
                if is_const(new_op):
                    if op == "-" and isinstance(new_op, (int, float)) and not isinstance(new_op, bool):
                        consts[dst.name] = -new_op
                        out.append(Copy(dst, -new_op))
                        changed = True
                        continue
                    if op == "!" and isinstance(new_op, bool):
                        consts[dst.name] = not new_op
                        out.append(Copy(dst, not new_op))
                        changed = True
                        continue
                consts.pop(dst.name, None)
                out.append(UnOp(dst, op, new_op))

            case BinOp(dst, left, op, right):
                nl = subst(left)
                nr = subst(right)
                if nl != left or nr != right:
                    changed = True
                # 1) 상수 폴딩
                if is_const(nl) and is_const(nr):
                    ok, val = eval_binop(nl, op, nr)  # type: ignore[arg-type]
                    if ok:
                        consts[dst.name] = val
                        out.append(Copy(dst, val))
                        changed = True
                        continue
                # 2) 대수적 단순화
                if op == "+" and nr == 0:
                    out.append(Copy(dst, nl)); consts.pop(dst.name, None); changed = True; continue
                if op == "+" and nl == 0:
                    out.append(Copy(dst, nr)); consts.pop(dst.name, None); changed = True; continue
                if op == "*" and nr == 1:
                    out.append(Copy(dst, nl)); consts.pop(dst.name, None); changed = True; continue
                if op == "*" and nl == 1:
                    out.append(Copy(dst, nr)); consts.pop(dst.name, None); changed = True; continue
                if op == "*" and (nr == 0 or nl == 0):
                    consts[dst.name] = 0
                    out.append(Copy(dst, 0)); changed = True; continue
                consts.pop(dst.name, None)
                out.append(BinOp(dst, nl, op, nr))

            case CondJump(cond, target):
                nc = subst(cond)
                if nc != cond:
                    changed = True
                if nc is True:
                    # 항상 참 -> 점프 불필요
                    changed = True
                    continue
                if nc is False:
                    # 항상 거짓 -> 무조건 점프
                    out.append(Jump(target))
                    changed = True
                    continue
                out.append(CondJump(nc, target))

            case Print(value):
                nv = subst(value)
                if nv != value:
                    changed = True
                out.append(Print(nv))

            case Return(value):
                nv = subst(value) if value is not None else None
                if nv != value:
                    changed = True
                out.append(Return(nv))

            case _:
                out.append(instr)

    return out, changed


def dead_code_elimination(code: list[Instr]) -> tuple[list[Instr], bool]:
    """도달 불가능 코드 제거 + 미사용 대입 제거."""
    changed = False

    # 1) 도달 불가능 코드 제거 (goto/return 직후 ~ 다음 Label 전)
    reachable: list[Instr] = []
    dead = False
    for instr in code:
        if isinstance(instr, Label):
            dead = False
            reachable.append(instr)
            continue
        if dead:
            changed = True
            continue
        reachable.append(instr)
        if isinstance(instr, (Jump, Return)):
            dead = True

    # 2) 실제로 사용되는 변수 이름 수집
    used: set[str] = set()
    def mark(op: Operand | Var | None) -> None:
        if isinstance(op, Var):
            used.add(op.name)

    for instr in reachable:
        match instr:
            case Copy(_, src): mark(src)
            case BinOp(_, l, _, r): mark(l); mark(r)
            case UnOp(_, _, o): mark(o)
            case CondJump(cond, _): mark(cond)
            case Print(v): mark(v)
            case Return(v): mark(v)
            case _: pass

    # 3) 한 번도 읽히지 않는 대입 제거 (순수 연산 가정)
    out: list[Instr] = []
    for instr in reachable:
        if isinstance(instr, (Copy, BinOp, UnOp)) and instr.dst.name not in used:
            changed = True
            continue
        out.append(instr)

    return out, changed


def optimize(code: list[Instr], max_rounds: int = 10) -> list[Instr]:
    """변화가 없을 때까지(고정점) 최적화 패스를 반복 실행."""
    current = code
    for _ in range(max_rounds):
        current, c1 = fold_and_propagate(current)
        current, c2 = dead_code_elimination(current)
        if not (c1 or c2):
            break
    return current


if __name__ == "__main__":
    from tac import Binary, IfStmt, Literal, PrintStmt, TACGenerator, Variable, VarStmt

    # var a = (2 + 3) * 4;
    # var b = a + 10;
    # var unused = 999;
    # if (1 < 2) { print b; } else { print 0; }
    ast = [
        VarStmt("a", Binary(Binary(Literal(2), "+", Literal(3)), "*", Literal(4))),
        VarStmt("b", Binary(Variable("a"), "+", Literal(10))),
        VarStmt("unused", Literal(999)),
        IfStmt(
            Binary(Literal(1), "<", Literal(2)),
            [PrintStmt(Variable("b"))],
            [PrintStmt(Literal(0))],
        ),
    ]

    raw_ir = TACGenerator().generate(ast)
    print("=== 최적화 전 TAC ===")
    for ins in raw_ir:
        print(ins)

    opt_ir = optimize(raw_ir)
    print("\n=== 최적화 후 TAC ===")
    for ins in opt_ir:
        print(ins)
```

실행 결과:

```text
=== 최적화 전 TAC ===
    t0 = 2 + 3
    t1 = t0 * 4
    a = t1
    t2 = a + 10
    b = t2
    unused = 999
    t3 = 1 < 2
    if_false t3 goto L0
    print b
    goto L1
L0:
    print 0
L1:

=== 최적화 후 TAC ===
    print 30
    goto L1
L0:
    print 0
L1:
```

> [!TIP]
> 위 최적화 결과에서 `L0:`과 `goto L1`까지 완전히 없애고 싶다면, **참조되지 않는 레이블(unreferenced label) 제거 패스**를 추가하면 됩니다! `L0`로 점프하는 명령어가 하나도 없으므로 `L0:`과 그 뒤의 `print 0`도 죽은 코드가 되어 최종적으로 단 한 줄 **`print 30`** 만 남게 됩니다.

---

## 11.4 최적화 작성 시 주의할 점

| 함정 | 위험성 | 올바른 원칙 |
| --- | --- | --- |
| 부작용이 있는 식 제거 | `Call` 결과나 `Print`가 삭제되어 프로그램 동작 변경 | 부작용이 없는 순수 명령어(`Copy`, `BinOp`, `UnOp`)만 DCE 대상으로 삼음 |
| `Label`을 넘어 상수 전파 | 루프 안에서 값이 변하는데 초기 상수로 고정해 버림 | `Label`이나 함수 호출 경계에서 `consts.clear()` 수행 |
| 고정점 반복에 상한 없음 | 잘못된 역변환 규칙이 서로 되돌리며 무한 루프 발생 | `max_rounds` 상한을 두어 컴파일러 멈춤 방지 |
| `bool`을 `int`로 폴딩 | Python에서 `isinstance(True, int)`는 `True`! | `not isinstance(x, bool)` 조건으로 반드시 분리 |

---

## 요약

- **중간 표현(IR)** 은 프론트엔드와 백엔드를 분리(`M + N`)하고 최적화를 단순화합니다.
- **3-주소 코드(TAC)** 는 중첩된 AST 식을 임시 변수(`t0`, `t1`, ...)와 평탄한 제어 흐름(`Label`, `Jump`, `CondJump`)으로 낮춘 선형 명령어입니다.
- **상수 폴딩, 상수 전파, 대수적 단순화, 죽은 코드 제거**를 고정점까지 반복하면 서로 연쇄 작용을 일으켜 불필요한 계산과 분기가 극적으로 줄어듭니다.
- 최적화는 반드시 **프로그램의 관찰 가능한 동작(의미)** 을 보존해야 합니다.

## 연습문제

1. `dead_code_elimination()`에 **참조되지 않는 레이블 제거 패스**를 추가해, 위 예제 출력이 최종적으로 `print 30` 한 줄로 줄어드는지 확인하세요.
2. `eval_binop()`에 `%`와 문자열 곱셈(`"ab" * 3`) 상수 폴딩을 추가할 때 주의해야 할 엣지 케이스(음수, 0 나눗셈, 과도하게 큰 문자열 생성)를 정리하고 방어 로직을 구현해 보세요.
3. `TACGenerator`에 `WhileStmt` 로어링(시작 `Label` → 조건 `CondJump` → 본문 → `Jump` 시작 → 종료 `Label`)을 구현하고, 생성된 TAC를 출력해 보세요.
4. `x - x` → `0` 같은 대수적 단순화 규칙은 정수에서는 안전하지만 **부동소수점 `NaN`이나 `Infinity`** 에서는 위험할 수 있는 이유를 설명해 보세요.

---

[◀ 이전: 10장. 의미 분석과 정적 타입 체커](ch10-의미분석과정적타입체커.md) | [📖 목차](00-목차.md) | [다음: 12장. 바이트코드 설계와 스택 기반 VM ▶](ch12-바이트코드설계와스택기반VM.md)
