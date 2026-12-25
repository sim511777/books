# 12장. 바이트코드 설계와 스택 기반 VM

[◀ 이전: 11장. 중간 표현(IR)과 상수 폴딩 최적화](ch11-중간표현_IR과상수폴딩최적화.md) | [📖 목차](00-목차.md) | [다음: 13장. 바이트코드 컴파일러 구현 ▶](ch13-바이트코드컴파일러구현.md)

---

## 들어가며

7장에서 구현한 트리워크(Tree-Walk) 인터프리터는 AST 노드를 재귀적으로 순회하면서 식을 평가하고 문장을 실행했습니다. 구조가 단순하고 이해하기 쉬우며 언어 설계 초기 단계에서 빠르게 동작을 검증하기에 훌륭하지만, 실행 성능과 메모리 효율 면에서는 분명한 한계를 갖습니다.

1. **포인터 추적(Pointer Chasing)과 캐시 미스**: AST 노드는 힙(Heap) 메모리에 흩어져 할당됩니다. 트리를 순회할 때마다 서로 다른 메모리 주소를 참조하므로 CPU 캐시 적중률이 크게 떨어집니다.
2. **가상 디스패치 및 Python 호출 스택 오버헤드**: 매 식을 평가할 때마다 `visit_*` 메서드를 호출하고 파이썬 스택 프레임을 쌓습니다. 깊은 중첩 식이나 반복문에서는 실제 연산보다 디스패치 비용이 훨씬 커집니다.
3. **높은 메모리 점유**: 단순한 정수 리터럴 하나를 표현하기 위해서도 `LiteralExpr` 객체, 토큰 정보, 줄 번호, 부모/자식 참조 포인터 등 수십 바이트 이상이 소비됩니다.

이 장에서는 이러한 한계를 극복하기 위해 현대 동적 언어(CPython, JVM, Lua, Ruby YARV 등)가 널리 채택하는 **바이트코드(Bytecode)**와 **스택 기반 가상 머신(Stack-Based Virtual Machine)**을 설계하고 Python 3.12+로 직접 구현해 봅니다.

---

## 1. 스택 기반 VM vs 레지스터 기반 VM

가상 머신은 피연산자(Operand)를 어디에 보관하고 연산 결과를 어디에 기록하느냐에 따라 크게 두 가지 아키텍처로 나뉩니다.

```mermaid
flowchart LR
    subgraph StackVM["스택 기반 VM"]
        direction TB
        S1["PUSH 10"] --> S2["PUSH 20"] --> S3["ADD (pop 2, push 30)"]
    end

    subgraph RegVM["레지스터 기반 VM"]
        direction TB
        R1["LOAD r0, 10"] --> R2["LOAD r1, 20"] --> R3["ADD r2, r0, r1"]
    end
```

| 비교 항목 | 스택 기반 VM (JVM, CPython, LoxMini) | 레지스터 기반 VM (Lua 5.x, Dalvik/ART) |
| :--- | :--- | :--- |
| **명령어 길이** | 짧음 (대부분 1바이트 오프코드, 피연산자 주소 불필요) | 김 (대상/원본 레지스터 번호를 함께 인코딩) |
| **명령어 개수** | 많음 (`PUSH`, `POP`, `ADD` 등 별도 명령어) | 적음 (연산과 피연산자 지정이 한 명령어에 결합) |
| **컴파일러 구현 난이도** | 낮음 (후위 표기법 변환만으로 쉽게 생성) | 높음 (레지스터 할당 알고리즘 필요) |
| **디스패치 오버헤드** | 상대적으로 높음 (루프 반복 횟수가 많음) | 상대적으로 낮음 |
| **예시 코드 (`a + b * c`)** | `LOAD a`, `LOAD b`, `LOAD c`, `MUL`, `ADD` | `MUL r0, b, c`, `ADD r1, a, r0` |

LoxMini는 교육적 명확성과 컴파일러 구현의 단순함, 그리고 바이트코드의 간결함을 최우선으로 하므로 **스택 기반 VM**을 채택합니다. 스택 기반 VM은 13장에서 만들 바이트코드 컴파일러가 AST를 순회하며 곧바로 바이트코드를 방출(Emit)할 수 있게 해줍니다.

> [!NOTE]
> CPython(3.11+)은 여전히 스택 기반 VM 아키텍처를 유지하면서도 인라인 캐싱(Inline Caching)과 특수화(Specializing Adaptive Interpreter)를 통해 성능을 크게 끌어올렸습니다. 즉, 스택 기반 VM이라도 설계만 깔끔하면 충분히 실용적인 성능을 낼 수 있습니다.

---

## 2. 바이트코드(Bytecode)와 청크(Chunk) 설계

### 2.1 명령어(Opcode) 집합 정의

LoxMini 바이트코드 VM이 지원할 핵심 명령어를 `enum.IntEnum`으로 정의합니다. `IntEnum`을 사용하면 사람이 읽기 쉬운 이름을 쓰면서도 실제로는 정수(0~255, 1바이트)로 `bytearray`에 직접 저장할 수 있습니다.

| 오프코드 | 값 | 피연산자(인자) | 스택 변화 (`[이전] -> [이후]`) | 설명 |
| :--- | :---: | :--- | :--- | :--- |
| `OP_CONSTANT` | 0 | 1바이트 인덱스 | `[] -> [const]` | 상수 풀에서 값을 읽어 스택에 푸시 |
| `OP_NIL` | 1 | 없음 | `[] -> [nil]` | `None` (`nil`) 푸시 |
| `OP_TRUE` | 2 | 없음 | `[] -> [True]` | 불리언 `True` 푸시 |
| `OP_FALSE` | 3 | 없음 | `[] -> [False]` | 불리언 `False` 푸시 |
| `OP_POP` | 4 | 없음 | `[a] -> []` | 스택 최상단 값 제거 |
| `OP_ADD` | 5 | 없음 | `[a, b] -> [a + b]` | 덧셈 또는 문자열 연결 |
| `OP_SUBTRACT` | 6 | 없음 | `[a, b] -> [a - b]` | 뺄셈 |
| `OP_MULTIPLY` | 7 | 없음 | `[a, b] -> [a * b]` | 곱셈 |
| `OP_DIVIDE` | 8 | 없음 | `[a, b] -> [a / b]` | 나눗셈 |
| `OP_NEGATE` | 9 | 없음 | `[a] -> [-a]` | 단항 부호 반전 |
| `OP_NOT` | 10 | 없음 | `[a] -> [!a]` | 논리 부정 |
| `OP_EQUAL` | 11 | 없음 | `[a, b] -> [a == b]` | 동등 비교 |
| `OP_GREATER` | 12 | 없음 | `[a, b] -> [a > b]` | 초과 비교 |
| `OP_LESS` | 13 | 없음 | `[a, b] -> [a < b]` | 미만 비교 |
| `OP_PRINT` | 14 | 없음 | `[a] -> []` | 스택 최상단 값을 꺼내 출력 |
| `OP_RETURN` | 15 | 없음 | `[] -> []` (또는 반환값) | 실행 종료 또는 함수 반환 |

> [!TIP]
> `a <= b`는 `!(a > b)`로, `a >= b`는 `!(a < b)`로, `a != b`는 `!(a == b)`로 컴파일하면 오프코드 수를 줄일 수 있습니다. 단, 부동소수점 `NaN` 처리가 엄격해야 하는 언어라면 별도 명령어를 두는 것이 안전합니다.

### 2.2 상수 풀(Constant Pool)과 줄 번호 정보

1바이트 오프코드 바로 뒤에 64비트 부동소수점 숫자나 긴 문자열을 직접 집어넣으면 명령어 길이가 들쭉날쭉해지고 메모리 정렬이 깨집니다. 따라서 리터럴 값은 **상수 풀(`constants: list[Any]`)**에 저장하고, 바이트코드에는 상수 풀의 인덱스만 기록합니다.

또한 런타임 에러 발생 시 정확한 소스 위치를 보고하려면 각 바이트코드 바이트가 소스 코드의 몇 번째 줄에서 생성되었는지 기록하는 `lines: list[int]` 배열을 함께 보관합니다.

```python
# bytecode.py
from __future__ import annotations

from dataclasses import dataclass, field
from enum import IntEnum
from typing import Any


class OpCode(IntEnum):
    OP_CONSTANT = 0
    OP_NIL = 1
    OP_TRUE = 2
    OP_FALSE = 3
    OP_POP = 4
    OP_ADD = 5
    OP_SUBTRACT = 6
    OP_MULTIPLY = 7
    OP_DIVIDE = 8
    OP_NEGATE = 9
    OP_NOT = 10
    OP_EQUAL = 11
    OP_GREATER = 12
    OP_LESS = 13
    OP_PRINT = 14
    OP_RETURN = 15


@dataclass
class Chunk:
    """바이트코드 명령어, 상수 풀, 소스 줄 번호를 묶어 관리하는 컨테이너."""

    code: bytearray = field(default_factory=bytearray)
    constants: list[Any] = field(default_factory=list)
    lines: list[int] = field(default_factory=list)

    def write(self, byte: int, line: int) -> int:
        """바이트 1개를 추가하고 기록된 오프셋을 반환한다."""
        offset = len(self.code)
        self.code.append(byte & 0xFF)
        self.lines.append(line)
        return offset

    def add_constant(self, value: Any) -> int:
        """상수 풀에 값을 추가하고 인덱스를 반환한다.
        동일한 상수가 이미 존재하면 재사용할 수도 있다."""
        if len(self.constants) >= 256:
            raise OverflowError("단일 청크의 상수 풀 한도(256)를 초과했습니다.")
        self.constants.append(value)
        return len(self.constants) - 1

    def write_constant(self, value: Any, line: int) -> int:
        """OP_CONSTANT와 상수 인덱스를 연속으로 기록한다."""
        const_idx = self.add_constant(value)
        offset = self.write(OpCode.OP_CONSTANT, line)
        self.write(const_idx, line)
        return offset
```

---

## 3. 디스어셈블러(Disassembler) 구현

바이트코드는 사람이 바로 읽기 어려운 숫자 배열입니다. 컴파일러나 VM에 버그가 생겼을 때 가장 먼저 필요한 도구가 바이트코드를 읽기 좋은 텍스트로 풀어주는 **디스어셈블러**입니다.

```python
# disassembler.py
from __future__ import annotations

from bytecode import Chunk, OpCode


def disassemble_chunk(chunk: Chunk, name: str = "chunk") -> str:
    """청크 전체를 역어셈블하여 문자열로 반환한다."""
    lines: list[str] = [f"== {name} =="]
    offset = 0
    while offset < len(chunk.code):
        text, offset = disassemble_instruction(chunk, offset)
        lines.append(text)
    return "\n".join(lines)


def disassemble_instruction(chunk: Chunk, offset: int) -> tuple[str, int]:
    """offset 위치의 명령어 1개를 역어셈블하고 (출력 문자열, 다음 offset)을 반환한다."""
    line = chunk.lines[offset]
    if offset > 0 and line == chunk.lines[offset - 1]:
        line_str = "   |"
    else:
        line_str = f"{line:4d}"

    opcode_byte = chunk.code[offset]
    try:
        opcode = OpCode(opcode_byte)
    except ValueError:
        return f"{offset:04d} {line_str} UNKNOWN_OP ({opcode_byte})", offset + 1

    if opcode == OpCode.OP_CONSTANT:
        const_idx = chunk.code[offset + 1]
        value = chunk.constants[const_idx]
        return (
            f"{offset:04d} {line_str} {opcode.name:<16s} {const_idx:4d} '{value!r}'",
            offset + 2,
        )

    return f"{offset:04d} {line_str} {opcode.name}", offset + 1
```

디스어셈블러가 있으면 다음과 같은 출력을 즉시 확인할 수 있습니다.

```text
== demo_expr ==
0000    1 OP_CONSTANT         0 '10'
0002    | OP_CONSTANT         1 '20'
0004    | OP_ADD
0005    | OP_CONSTANT         2 '3'
0007    | OP_MULTIPLY
0008    | OP_PRINT
0009    | OP_RETURN
```

같은 소스 줄(`1`)에서 나온 명령어는 `|`로 표시되어 가독성이 좋습니다.

---

## 4. 스택 기반 VM 구현과 실행 추적

이제 `Chunk`를 입력받아 명령어를 순차적으로 실행하는 `VM` 클래스를 구현합니다. VM의 핵심 상태는 두 가지입니다.

- `ip` (Instruction Pointer): 다음에 실행할 바이트코드의 오프셋 인덱스
- `stack`: 평가 중인 중간 값을 저장하는 피연산자 스택

```python
# vm.py
from __future__ import annotations

from typing import Any

from bytecode import Chunk, OpCode
from disassembler import disassemble_instruction


class RuntimeVMError(Exception):
    """바이트코드 실행 중 발생하는 런타임 에러."""


def is_truthy(value: Any) -> bool:
    """LoxMini의 Truthiness 규칙: nil(None)과 False만 거짓."""
    if value is None:
        return False
    if isinstance(value, bool):
        return value
    return True


class StackVM:
    def __init__(self, trace: bool = False) -> None:
        self.stack: list[Any] = []
        self.trace = trace
        self.output: list[str] = []

    def push(self, value: Any) -> None:
        self.stack.append(value)

    def pop(self) -> Any:
        if not self.stack:
            raise RuntimeVMError("스택 언더플로(Stack Underflow)가 발생했습니다.")
        return self.stack.pop()

    def _check_numbers(self, a: Any, b: Any, op: str) -> None:
        if isinstance(a, bool) or isinstance(b, bool):
            raise RuntimeVMError(f"'{op}' 연산자의 피연산자는 숫자여야 합니다.")
        if not isinstance(a, (int, float)) or not isinstance(b, (int, float)):
            raise RuntimeVMError(f"'{op}' 연산자의 피연산자는 숫자여야 합니다.")

    def run(self, chunk: Chunk) -> Any:
        self.stack.clear()
        self.output.clear()
        ip = 0
        code = chunk.code
        constants = chunk.constants

        while ip < len(code):
            if self.trace:
                inst_text, _ = disassemble_instruction(chunk, ip)
                print(f"STACK: {self.stack!r:<24s} | {inst_text}")

            op = OpCode(code[ip])
            ip += 1

            match op:
                case OpCode.OP_CONSTANT:
                    idx = code[ip]
                    ip += 1
                    self.push(constants[idx])
                case OpCode.OP_NIL:
                    self.push(None)
                case OpCode.OP_TRUE:
                    self.push(True)
                case OpCode.OP_FALSE:
                    self.push(False)
                case OpCode.OP_POP:
                    self.pop()
                case OpCode.OP_ADD:
                    b = self.pop()
                    a = self.pop()
                    if isinstance(a, str) and isinstance(b, str):
                        self.push(a + b)
                    else:
                        self._check_numbers(a, b, "+")
                        self.push(a + b)
                case OpCode.OP_SUBTRACT:
                    b = self.pop()
                    a = self.pop()
                    self._check_numbers(a, b, "-")
                    self.push(a - b)
                case OpCode.OP_MULTIPLY:
                    b = self.pop()
                    a = self.pop()
                    self._check_numbers(a, b, "*")
                    self.push(a * b)
                case OpCode.OP_DIVIDE:
                    b = self.pop()
                    a = self.pop()
                    self._check_numbers(a, b, "/")
                    if b == 0:
                        raise RuntimeVMError("0으로 나눌 수 없습니다.")
                    self.push(a / b)
                case OpCode.OP_NEGATE:
                    val = self.pop()
                    if isinstance(val, bool) or not isinstance(val, (int, float)):
                        raise RuntimeVMError("단항 '-' 피연산자는 숫자여야 합니다.")
                    self.push(-val)
                case OpCode.OP_NOT:
                    self.push(not is_truthy(self.pop()))
                case OpCode.OP_EQUAL:
                    b = self.pop()
                    a = self.pop()
                    self.push(a == b)
                case OpCode.OP_GREATER:
                    b = self.pop()
                    a = self.pop()
                    self._check_numbers(a, b, ">")
                    self.push(a > b)
                case OpCode.OP_LESS:
                    b = self.pop()
                    a = self.pop()
                    self._check_numbers(a, b, "<")
                    self.push(a < b)
                case OpCode.OP_PRINT:
                    val = self.pop()
                    text = "nil" if val is None else str(val).lower() if isinstance(val, bool) else str(val)
                    self.output.append(text)
                    print(text)
                case OpCode.OP_RETURN:
                    return self.pop() if self.stack else None
                case _:
                    raise RuntimeVMError(f"알 수 없는 오프코드: {op}")

        return None
```

> [!WARNING]
> Python에서 `bool`은 `int`의 서브클래스입니다(`isinstance(True, int) == True`). 따라서 숫자 타입을 검사할 때 `isinstance(x, bool)`을 먼저 걸러내지 않으면 `True + 1 == 2` 같은 의도치 않은 동작이 발생합니다.

### 4.1 실행 예제와 트레이스 출력

직접 손으로 바이트코드를 작성해 `(10 + 20) * 3`을 실행해 봅시다.

```python
# demo_vm.py
from bytecode import Chunk, OpCode
from vm import StackVM

chunk = Chunk()
chunk.write_constant(10, line=1)
chunk.write_constant(20, line=1)
chunk.write(OpCode.OP_ADD, line=1)
chunk.write_constant(3, line=1)
chunk.write(OpCode.OP_MULTIPLY, line=1)
chunk.write(OpCode.OP_PRINT, line=1)
chunk.write(OpCode.OP_RETURN, line=1)

vm = StackVM(trace=True)
vm.run(chunk)
```

실행 결과는 다음과 같습니다.

```text
STACK: []                       | 0000    1 OP_CONSTANT         0 '10'
STACK: [10]                     | 0002    | OP_CONSTANT         1 '20'
STACK: [10, 20]                 | 0004    | OP_ADD
STACK: [30]                     | 0005    | OP_CONSTANT         2 '3'
STACK: [30, 3]                  | 0007    | OP_MULTIPLY
STACK: [90]                     | 0008    | OP_PRINT
90
STACK: []                       | 0009    | OP_RETURN
```

`OP_SUBTRACT`, `OP_DIVIDE`, `OP_LESS`처럼 **교환법칙이 성립하지 않는 이항 연산**에서는 반드시 `b = self.pop()`을 먼저 꺼내고 `a = self.pop()`을 나중에 꺼내야 합니다. 스택은 LIFO(후입선출) 구조이므로 왼쪽 피연산자가 아래, 오른쪽 피연산자가 위에 놓이기 때문입니다.

---

## 5. 성능과 실무 설계 팁

1. **런타임 에러 메시지에 줄 번호 포함**: `code[ip]`를 읽은 직후 `chunk.lines[ip - 1]`을 조회하면 에러가 발생한 정확한 소스 줄을 보고할 수 있습니다.
2. **줄 번호 압축(RLE)**: 실제 VM에서는 바이트마다 정수 1개씩 저장하지 않고, Run-Length Encoding(`(line, count)`)을 사용해 메모리 사용량을 크게 줄입니다.
3. **상수 풀 크기 확장**: `OP_CONSTANT`는 1바이트 인덱스(0~255)만 지원하므로, 큰 프로그램을 위해 2바이트/3바이트 인덱스를 받는 `OP_CONSTANT_LONG` 명령어를 추가하는 것이 일반적입니다.
4. **스택 최대 깊이 제한**: 비정상적인 바이트코드가 무한히 `push`하여 메모리를 고갈시키지 않도록 `MAX_STACK = 65536` 같은 상한을 두어 `StackOverflowError`로 안전하게 중단시킵니다.

---

## 요약

- AST를 직접 순회하는 트리워크 인터프리터는 캐시 미스와 디스패치 오버헤드 때문에 성능 한계가 있다.
- 스택 기반 VM은 명령어가 짧고 컴파일러 구현이 단순하며, 피연산자 스택과 `ip`만으로 깔끔한 실행 루프를 구성할 수 있다.
- `Chunk`는 바이트코드 배열(`code`), 리터럴을 보관하는 상수 풀(`constants`), 디버깅 및 에러 보고용 줄 번호 배열(`lines`)을 함께 관리한다.
- 디스어셈블러와 트레이스 모드는 바이트코드 컴파일러와 VM을 디버깅할 때 필수적인 도구다.

---

## 연습문제

1. **연산자 확장**: `OpCode`에 `OP_MODULO`(`%`)와 `OP_POWER`(`**`)를 추가하고, `StackVM`과 디스어셈블러가 이를 처리하도록 구현해 보세요. 0으로 나머지 연산을 할 때의 예외 처리도 포함하세요.
2. **상수 중복 제거(Constant Deduplication)**: `Chunk.add_constant()`가 동일한 값(주의: `1`과 `True`는 파이썬에서 `1 == True`이므로 타입까지 비교!)이 이미 상수 풀에 있으면 새 슬롯을 만들지 않고 기존 인덱스를 반환하도록 개선해 보세요.
3. **RLE 줄 번호 저장**: `Chunk.lines`를 `list[int]` 대신 `list[tuple[int, int]]`(줄 번호, 연속 바이트 수)로 변경하고, `get_line(offset: int) -> int` 메서드를 구현해 메모리 절약 효과를 확인해 보세요.
4. **긴 상수 풀 지원**: 상수가 256개를 초과할 때 2바이트(빅엔디언) 인덱스를 기록하는 `OP_CONSTANT_16` 명령어를 설계하고 디스어셈블러와 VM에 반영해 보세요.

---

[◀ 이전: 11장. 중간 표현(IR)과 상수 폴딩 최적화](ch11-중간표현_IR과상수폴딩최적화.md) | [📖 목차](00-목차.md) | [다음: 13장. 바이트코드 컴파일러 구현 ▶](ch13-바이트코드컴파일러구현.md)
