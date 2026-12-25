# 17장. JIT 컴파일과 LLVM 개요

[◀ 이전: 16장. 에러 보고와 복구, 디버깅 지원](ch16-에러보고와복구_디버깅지원.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 완성 언어와 벤치마크 프로젝트 ▶](ch18-실전완성언어와벤치마크프로젝트.md)

---

앞선 장에서 트리 워크 인터프리터를 **바이트코드 VM**으로 전환하면서 상당한 속도 향상을 얻었습니다. 하지만 루프가 수백만 번 도는 연산에서는 여전히 VM의 **디스패치 루프(fetch-decode-dispatch)**와 동적 타입 검사 오버헤드가 병목이 됩니다.

이번 장에서는 이 한계를 넘어서기 위한 두 가지 핵심 기술, **JIT(Just-In-Time) 컴파일**과 현대 컴파일러 인프라의 표준인 **LLVM**의 구조 및 동작 원리를 살펴보고, LoxMini 코드가 LLVM IR로 어떻게 변환되는지 직접 확인합니다.

---

## 17.1 실행 전략의 스펙트럼

프로그래밍 언어 구현체는 "얼마나 빨리 실행을 시작할 수 있는가"와 "피크 성능이 얼마나 높은가" 사이에서 균형을 잡습니다.

| 전략 | 대표 예시 | 시작 지연 | 피크 성능 | 구현 난이도 |
| :--- | :--- | :--- | :--- | :--- |
| 트리 워크 인터프리터 | 초기 Ruby, 교육용 Lox | 매우 낮음 | 낮음 | 낮음 |
| 바이트코드 VM | CPython, Lua 5.x, LoxMini VM | 낮음 | 중간 | 중간 |
| JIT 컴파일 | V8(JS), HotSpot(Java), LuaJIT | 중간(워밍업) | 매우 높음 | 매우 높음 |
| AOT 컴파일 | Rust, C/C++, Go (LLVM 등) | 낮음 | 최고 수준 | 높음 |

```mermaid
flowchart LR
    Src["소스 코드"] --> AST["AST"]
    AST --> TW["트리 워크 실행"]
    AST --> BC["바이트코드"]
    BC --> VM["스택/레지스터 VM"]
    VM -->|"핫스팟 탐지"| JIT["JIT 기계어 생성"]
    AST --> IR["LLVM IR (SSA)"]
    IR --> OPT["최적화 패스"]
    OPT --> AOT["네이티브 실행 파일"]
```

---

## 17.2 JIT 컴파일은 왜 빠른가?

JIT 컴파일러는 프로그램 **실행 도중(runtime)**에 자주 실행되는 코드(핫스팟, Hot Spot)를 골라 기계어로 컴파일합니다. 단순히 VM 루프를 없애는 것뿐 아니라, 정적 컴파일러(AOT)도 알 수 없는 **런타임 정보**를 활용합니다.

1. **계층적 컴파일(Tiered Compilation)**: 처음에는 바이트코드 인터프리터로 즉시 실행하고, 호출 횟수가 임계값(예: 1,000회)을 넘으면 빠른 베이스라인 JIT으로, 더 뜨거워지면(예: 10,000회) 공격적 최적화 JIT으로 승격합니다.
2. **인라인 캐싱(Inline Caching, IC)**: 동적 언어에서 `obj.x` 같은 프로퍼티 접근은 매번 해시 테이블을 뒤지면 느립니다. 직전 객체의 타입(Shape/Hidden Class)과 필드 오프셋을 기억해 두고, 같은 타입이 들어오면 단 몇 명령어로 값을 읽습니다.
3. **투기적 최적화와 탈최적화(Deoptimization)**: "지금까지 이 함수에는 항상 `int`만 들어왔다"고 가정해 정수 기계어로 컴파일합니다. 나중에 `float`나 문자열이 들어오면 **가드(Guard)**가 실패하고 안전하게 인터프리터 상태로 되돌아갑니다(bailout).

아래 Python 시뮬레이터는 계층적 JIT 컴파일러가 함수 호출 횟수를 추적해 실행 티어를 승격하는 흐름을 보여줍니다.

```python
# jit_tier_sim.py
from __future__ import annotations

from dataclasses import dataclass
from enum import IntEnum


class Tier(IntEnum):
    INTERPRETER = 0
    BASELINE_JIT = 1
    OPTIMIZING_JIT = 2


@dataclass
class FunctionProfile:
    name: str
    call_count: int = 0
    tier: Tier = Tier.INTERPRETER
    observed_types: set[str] | None = None

    def __post_init__(self) -> None:
        if self.observed_types is None:
            self.observed_types = set()

    def record_call(self, arg_type: str) -> str | None:
        self.call_count += 1
        assert self.observed_types is not None

        # 투기적 가정 깨짐 -> 탈최적화 시뮬레이션
        if self.tier is Tier.OPTIMIZING_JIT and arg_type not in self.observed_types:
            self.observed_types.add(arg_type)
            self.tier = Tier.BASELINE_JIT
            return (
                f"[DEOPT] {self.name}: 예상 외 타입 '{arg_type}' 유입 -> "
                f"{self.tier.name}으로 강등"
            )

        self.observed_types.add(arg_type)

        if self.tier is Tier.INTERPRETER and self.call_count >= 100:
            self.tier = Tier.BASELINE_JIT
            return f"[TIER-UP] {self.name} (calls={self.call_count}) -> BASELINE_JIT"

        if self.tier is Tier.BASELINE_JIT and self.call_count >= 1000:
            self.tier = Tier.OPTIMIZING_JIT
            return (
                f"[TIER-UP] {self.name} (calls={self.call_count}, "
                f"types={sorted(self.observed_types)}) -> OPTIMIZING_JIT"
            )
        return None


if __name__ == "__main__":
    prof = FunctionProfile("add")
    for i in range(1005):
        arg = "float" if i == 1003 else "int"
        if event := prof.record_call(arg):
            print(event)
```

실행 결과:

```text
[TIER-UP] add (calls=100) -> BASELINE_JIT
[TIER-UP] add (calls=1000, types=['int']) -> OPTIMIZING_JIT
[DEOPT] add: 예상 외 타입 'float' 유입 -> BASELINE_JIT으로 강등
```

---

## 17.3 메서드 JIT vs 트레이싱 JIT

JIT 컴파일러의 설계는 크게 두 갈래로 나뉩니다.

| 구분 | 메서드 JIT (Method JIT) | 트레이싱 JIT (Tracing JIT) |
| :--- | :--- | :--- |
| 컴파일 단위 | 함수/메서드 전체 | 핫 루프의 실제 실행 경로(Trace) |
| 대표 구현 | V8, HotSpot JVM, .NET RyuJIT | LuaJIT, PyPy |
| 장점 | 분기가 많은 일반 코드에 강함 | 함수 호출 경계를 자연스럽게 인라이닝 |
| 단점 | 큰 함수는 컴파일 비용 증가 | 분기가 자주 바뀌면 트레이스 폭증(side exit) |

> [!TIP]
> 동적 스크립트 언어에서 첫 프로토타입을 만든다면 전체 메서드를 다루는 **간단한 베이스라인 메서드 JIT**이나 기존 런타임(LLVM, Cranelift)을 붙이는 접근이 구현과 디버깅 면에서 훨씬 안정적입니다.

---

## 17.4 LLVM 아키텍처와 SSA 기반 LLVM IR

**LLVM**은 언어별 프론트엔드와 CPU별 백엔드를 **LLVM IR(Intermediate Representation)**이라는 공통 언어로 분리한 컴파일러 인프라입니다. 새로운 언어가 LLVM IR만 생성하면 x86-64, ARM64(Apple Silicon 등), RISC-V, WebAssembly로 네이티브 코드를 얻고 수십 개의 검증된 최적화 패스를 그대로 재사용할 수 있습니다.

LLVM IR의 핵심 특징은 **SSA(Static Single Assignment)** 형태입니다.

- 모든 가상 레지스터(`%sum`, `%i.next`)는 **정확히 한 번만** 대입됩니다.
- `if/else`나 루프처럼 서로 다른 경로에서 값이 합류하는 지점에는 **`phi` 노드**를 사용해 어느 기본 블록(basic block)에서 왔는지에 따라 값을 선택합니다.

예를 들어 다음 LoxMini 함수를 보겠습니다.

```text
fun sumTo(n) {
  var s = 0;
  var i = 0;
  while (i < n) {
    s = s + i;
    i = i + 1;
  }
  return s;
}
```

정수 타입(`i64`)으로 특화된 LLVM IR은 대략 다음과 같습니다.

```text
define i64 @sumTo(i64 %n) {
entry:
  br label %loop.cond

loop.cond:
  %s = phi i64 [ 0, %entry ], [ %s.next, %loop.body ]
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop.body ]
  %cmp = icmp slt i64 %i, %n
  br i1 %cmp, label %loop.body, label %exit

loop.body:
  %s.next = add i64 %s, %i
  %i.next = add i64 %i, 1
  br label %loop.cond

exit:
  ret i64 %s
}
```

LLVM의 `opt -passes=default<O2>` 최적화기는 위 코드를 분석해 루프를 아예 없애고 닫힌 공식 `n * (n - 1) / 2`에 해당하는 기계어로 축약할 수도 있습니다.

---

## 17.5 Python에서 LLVM IR 생성하기 (`llvmlite`)

Python 환경에서는 LLVM의 C API를 감싼 **`llvmlite`** 패키지로 IR 모듈을 만들고 JIT 엔진(MCJIT/ORC)으로 즉시 실행할 수 있습니다. 아래 코드는 위 `sumTo` 함수를 `llvmlite.ir`로 조립하는 구조입니다.

> [!NOTE]
> `llvmlite`는 선택적 외부 패키지(`pip install llvmlite`)입니다. 설치하지 않고도 개념을 이해할 수 있도록 IR 생성 로직 중심으로 살펴보세요.

```python
# llvm_codegen_demo.py
from __future__ import annotations

try:
    from llvmlite import ir
except ImportError:
    ir = None  # type: ignore[assignment]


def build_sum_to_ir() -> str:
    """sumTo(n) 함수를 LLVM IR 텍스트로 생성한다."""
    if ir is None:
        raise RuntimeError("이 예제를 실행하려면 'pip install llvmlite'가 필요합니다.")

    i64 = ir.IntType(64)
    fn_type = ir.FunctionType(i64, [i64])
    module = ir.Module(name="loxmini_module")
    fn = ir.Function(module, fn_type, name="sumTo")
    n_arg = fn.args[0]
    n_arg.name = "n"

    entry_bb = fn.append_basic_block("entry")
    cond_bb = fn.append_basic_block("loop.cond")
    body_bb = fn.append_basic_block("loop.body")
    exit_bb = fn.append_basic_block("exit")

    builder = ir.IRBuilder(entry_bb)
    builder.branch(cond_bb)

    builder.position_at_end(cond_bb)
    s_phi = builder.phi(i64, name="s")
    i_phi = builder.phi(i64, name="i")
    cmp = builder.icmp_signed("<", i_phi, n_arg, name="cmp")
    builder.cbranch(cmp, body_bb, exit_bb)

    builder.position_at_end(body_bb)
    s_next = builder.add(s_phi, i_phi, name="s.next")
    i_next = builder.add(i_phi, ir.Constant(i64, 1), name="i.next")
    builder.branch(cond_bb)

    # 루프 본문에서 계산된 값으로 phi 노드의 들어오는 간선을 연결
    s_phi.add_incoming(ir.Constant(i64, 0), entry_bb)
    s_phi.add_incoming(s_next, body_bb)
    i_phi.add_incoming(ir.Constant(i64, 0), entry_bb)
    i_phi.add_incoming(i_next, body_bb)

    builder.position_at_end(exit_bb)
    builder.ret(s_phi)

    return str(module)
```

이 패턴은 11장에서 만든 IR/AST 노드를 순회하는 Visitor나 `match` 문에 그대로 붙일 수 있습니다. 실제 JIT 실행 단계에서는 생성된 `module` 문자열을 `llvmlite.binding.parse_assembly()`로 파싱·검증(`mod.verify()`)한 뒤 실행 엔진에 넘겨 함수 포인터를 얻어 호출합니다.

---

## 17.6 JIT 도입 시 운영·보안 고려사항

1. **W^X (Write XOR Execute) 보안 정책**: 실행 중 기계어를 메모리에 쓴다는 것은 공격 표면이 넓어진다는 뜻입니다. 현대 OS(macOS ARM64, 강화된 Linux)는 메모리 페이지가 **쓰기 가능하면서 동시에 실행 가능(`RWX`)**한 상태를 금지하거나 제한합니다. 코드 생성 시에는 `RW`로 쓰고, 완료 후 `RX`로 권한을 전환해야 합니다.
2. **워밍업과 코드 캐시 제한**: 짧은 스크립트는 JIT 컴파일 시간 자체가 인터프리터 실행 시간보다 깁니다. 핫스팟 임계값과 최대 코드 캐시 크기를 제한하세요.
3. **디버깅 심볼과 스택 트레이스**: 기계어가 되어도 16장에서 설계한 스택 트레이스가 깨지지 않도록 기계어 오프셋 ↔ 바이트코드 오프셋 매핑 테이블(사이드 테이블)을 유지해야 합니다.

---

## 요약

1. JIT 컴파일은 실행 중 핫스팟을 기계어로 변환하고, **계층적 컴파일**, **인라인 캐싱**, **투기적 최적화 + 탈최적화**로 바이트코드 VM의 한계를 극복합니다.
2. **메서드 JIT**은 함수 단위로, **트레이싱 JIT**은 핫 루프의 실제 실행 경로 단위로 컴파일합니다.
3. **LLVM**은 프론트엔드와 백엔드를 **SSA 기반 LLVM IR**로 분리해 여러 CPU 아키텍처 지원과 고급 최적화를 재사용할 수 있게 합니다.
4. `phi` 노드는 제어 흐름이 합류하는 지점에서 이전 기본 블록에 따라 SSA 값을 선택하며, 실전 JIT은 `W^X` 보안 정책과 코드 캐시 한도를 반드시 지켜야 합니다.

---

## 연습문제

1. `jit_tier_sim.py`에 `warmup_cost` 개념을 추가해, 호출 횟수가 적은 짧은 프로그램에서는 인터프리터만 쓰는 쪽이 총 지연 시간이 짧다는 것을 수치로 비교해 보세요.
2. `max(a, b)` 함수를 LoxMini 코드로 작성한 뒤, `then`, `else`, `merge` 기본 블록과 `phi` 노드를 사용한 LLVM IR을 손으로 작성해 보세요.
3. `llvm_codegen_demo.py`를 확장해 `factorial(n)` 함수를 LLVM IR로 생성하고, `mod.verify()` 통과 여부를 확인해 보세요(선택: `llvmlite` 설치 환경).
4. 인라인 캐싱(IC)이 `obj.field` 조회를 어떻게 가속하는지 파이썬 `dict` 기반 클래스 인스턴스와 간단한 `(type_id, value_offset)` 캐시 딕셔너리로 프로토타이핑해 보세요.

---

[◀ 이전: 16장. 에러 보고와 복구, 디버깅 지원](ch16-에러보고와복구_디버깅지원.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 완성 언어와 벤치마크 프로젝트 ▶](ch18-실전완성언어와벤치마크프로젝트.md)
