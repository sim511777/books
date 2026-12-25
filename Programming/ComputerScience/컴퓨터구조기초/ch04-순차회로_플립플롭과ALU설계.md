# 4장. 순차 회로, 플립플롭과 ALU 설계

[◀ 이전: 3장. 불 대수와 논리 게이트, 조합 회로](ch03-불대수와논리게이트_조합회로.md) | [📖 목차](00-목차.md) | [다음: 5장. 명령어 집합 구조(ISA)와 RISC-V / x86-64 / ARM64 ▶](ch05-명령어집합구조_ISA와RISCV_x86_ARM.md)

---

3장에서 다룬 조합 회로(Combinational Circuit)는 현재 입력만으로 출력이 결정됩니다. 덕분에 덧셈기나 멀티플렉서 같은 연산 블록을 만들 수 있지만, 한 가지 결정적인 한계가 있습니다. **기억할 수 없다**는 점입니다. 프로그램 카운터(PC)가 다음 명령어 주소를 유지하거나, 레지스터가 이전 연산 결과를 보관하려면 과거의 상태를 저장하는 회로가 필요합니다.

이 장에서는 상태를 저장하는 **순차 회로(Sequential Circuit)**의 핵심 요소인 래치와 플립플롭을 시작으로, 클록 타이밍 제약, 레지스터 파일, 유한 상태 기계(FSM), 그리고 CPU 연산의 심장인 **ALU(Arithmetic Logic Unit)**를 직접 설계해 봅니다.

---

## 1. 조합 회로와 순차 회로

조합 회로와 순차 회로의 가장 큰 차이는 **피드백(Feedback)** 경로와 **상태(State)**의 존재 여부입니다.

```mermaid
flowchart LR
    IN["외부 입력 (X)"] --> COMB["조합 논리 회로"]
    STATE["상태 저장소 (플립플롭)"] -->|"현재 상태 (Q)"| COMB
    COMB -->|"다음 상태 (D)"| STATE
    COMB --> OUT["출력 (Y)"]
    CLK["클록 (CLK)"] --> STATE
```

| 구분 | 조합 회로 | 순차 회로 |
| --- | --- | --- |
| **출력 결정 요소** | 현재 입력 $X$ | 현재 입력 $X$ + 현재 상태 $Q$ |
| **메모리 기능** | 없음 | 있음 (피드백 루프 또는 저장 소자) |
| **클록 사용 여부** | 사용하지 않음 | 동기식 순차 회로는 클록으로 상태 갱신 시점 통제 |
| **대표 부품** | 가산기, 디코더, MUX | 래치, 플립플롭, 레지스터, 카운터, FSM |

---

## 2. 래치(Latch)와 플립플롭(Flip-Flop)

### 2.1 SR 래치와 투명성의 문제

가장 단순한 1비트 기억 소자는 두 개의 NOR 게이트를 교차 결합한 **SR 래치(Set-Reset Latch)**입니다.

| S | R | 다음 상태 $Q_{next}$ | 동작 |
| :-: | :-: | :-: | --- |
| 0 | 0 | $Q$ (유지) | 이전 값 기억 |
| 1 | 0 | 1 | 세트(Set) |
| 0 | 1 | 0 | 리셋(Reset) |
| 1 | 1 | 금지(불안정) | $Q$와 $\bar{Q}$가 모두 0이 되어 모순 |

SR 래치의 금지 상태(S=1, R=1)를 없애고 제어 신호 `EN`(Enable)을 추가한 것이 **D 래치(D Latch)**입니다. `EN=1`일 때 입력 `D`가 출력 `Q`로 그대로 통과하고, `EN=0`일 때 마지막 값을 유지합니다.

D 래치는 클록이 HIGH인 동안 입력 변화가 출력에 계속 전달되는데, 이를 **투명성(Transparency)**이라고 합니다. 여러 단계의 조합 회로가 한 클록 주기 안에 연결되어 있을 때 D 래치를 쓰면, 신호가 원치 않게 다음 단까지 뚫고 지나가는 **레이스 컨디션(Race Condition)**이 발생할 수 있습니다.

### 2.2 엣지 트리거 D 플립플롭

현대 동기식 디지털 회로에서는 레벨(HIGH/LOW)이 아니라 클록의 **상승 엣지(Rising Edge, $0 \to 1$)** 또는 **하강 엣지(Falling Edge, $1 \to 0$)** 순간에만 상태를 캡처하는 **D 플립플롭(D Flip-Flop)**을 사용합니다.

일반적인 D 플립플롭은 두 개의 D 래치를 직렬로 연결한 **마스터-슬레이브(Master-Slave)** 구조입니다.

```mermaid
flowchart LR
    D["입력 D"] --> M["마스터 D 래치\n(CLK=0일 때 투명)"]
    M -->|"Qm"| S["슬레이브 D 래치\n(CLK=1일 때 투명)"]
    S --> Q["출력 Q"]
    CLK["클록 CLK"] -->|"반전 CLK"| M
    CLK -->|"CLK"| S
```

- `CLK = 0`: 마스터가 입력 `D`를 받아들이고, 슬레이브는 닫혀 있어 출력 `Q`를 유지합니다.
- `CLK` 상승 엣지($0 \to 1$): 마스터가 닫히면서 직전 `D` 값을 잠그고, 슬레이브가 열리면서 마스터가 잠근 값을 `Q`로 내보냅니다.
- `CLK = 1`: 마스터가 계속 닫혀 있으므로 `D`가 아무리 변해도 출력 `Q`는 변하지 않습니다.

> [!IMPORTANT]
> 플립플롭 덕분에 설계자는 "모든 레지스터가 정확히 클록 상승 엣지에만 동시에 새 값을 저장한다"고 추상화할 수 있습니다. 복잡한 CPU 타이밍을 단계별로 나눠 검증할 수 있는 이유가 바로 여기에 있습니다.

---

## 3. 클록 타이밍 제약과 최대 동작 주파수

플립플롭은 이상적인 스위치가 아닙니다. 트랜지스터의 물리적 충전·방전 시간 때문에 반드시 지켜야 하는 세 가지 타이밍 파라미터가 있습니다.

1. **셋업 타임($t_{su}$, Setup Time)**: 클록 상승 엣지가 오기 **전**에 입력 `D`가 안정적으로 유지되어야 하는 최소 시간
2. **홀드 타임($t_h$, Hold Time)**: 클록 상승 엣지가 지난 **후**에 입력 `D`가 변하지 않고 유지되어야 하는 최소 시간
3. **클록-투-Q 지연($t_{cq}$, Clock-to-Q Delay)**: 클록 상승 엣지 이후 출력 `Q`가 새 값으로 안정될 때까지 걸리는 시간

플립플롭 FF1의 출력이 조합 회로를 거쳐 플립플롭 FF2의 입력으로 들어갈 때, 한 클록 주기 $T_{clk}$는 다음 부등식을 만족해야 합니다.

$$T_{clk} \ge t_{cq} + t_{comb,max} + t_{su}$$

여기에 클록 스큐(서로 다른 플립플롭에 클록이 도달하는 시간차 $t_{skew}$)까지 고려하면:

$$T_{clk} \ge t_{cq} + t_{comb,max} + t_{su} + t_{skew}$$

예를 들어 $t_{cq} = 50\text{ ps}$, $t_{comb,max} = 300\text{ ps}$, $t_{su} = 40\text{ ps}$, $t_{skew} = 10\text{ ps}$라면 최소 클록 주기는 $400\text{ ps}$이며, 최대 클록 주파수는 다음과 같습니다.

$$f_{max} = \frac{1}{T_{clk}} = \frac{1}{400 \times 10^{-12}\text{ s}} = 2.5\text{ GHz}$$

반면 홀드 타임 위반을 막기 위해서는 가장 빠른 경로(Short Path)가 너무 빨리 다음 플립플롭에 도착하지 않도록 다음 조건을 만족해야 합니다.

$$t_{cq,min} + t_{comb,min} \ge t_h + t_{skew}$$

> [!TIP]
> CPU 클록 주파수를 올리려면 $t_{comb,max}$(임계 경로, Critical Path)를 줄여야 합니다. 10장에서 배울 **파이프라인(Pipeline)**은 긴 조합 회로를 여러 개의 짧은 단계로 잘라 사이에 플립플롭을 끼워 넣음으로써 $t_{comb,max}$를 낮추는 기법입니다.

---

## 4. 레지스터, 카운터, 그리고 레지스터 파일

### 4.1 N비트 레지스터와 쓰기 활성화(Write Enable)

D 플립플롭 $N$개를 병렬로 묶고 같은 클록을 공급하면 **$N$비트 레지스터**가 됩니다. 실제로는 매 클록마다 값을 덮어쓰는 것이 아니라, `WE`(Write Enable) 신호가 1일 때만 새 값을 저장해야 하므로 입력 앞에 2:1 멀티플렉서를 둡니다.

- `WE = 1`: 새 입력 `D_in`을 플립플롭으로 전달
- `WE = 0`: 현재 출력 `Q`를 다시 입력으로 되먹임(유지)

### 4.2 프로그램 카운터(PC)와 동기식 카운터

CPU의 **프로그램 카운터(PC, Program Counter)**는 레지스터 출력에 `+4`(RISC-V/ARM64 기준) 또는 다음 분기 주소를 더하는 가산기와 MUX를 결합한 특수 레지스터입니다.

### 4.3 레지스터 파일(Register File)

RISC 계열 CPU는 한 명령어에서 **두 개의 소스 레지스터를 동시에 읽고, 하나의 목적지 레지스터에 결과를 쓰는** 작업(예: `ADD x3, x1, x2`)을 한 사이클에 수행합니다. 이를 위해 레지스터 파일은 **2 Read Port / 1 Write Port** 구조로 설계됩니다.

```mermaid
flowchart LR
    subgraph RF["레지스터 파일 (32 x 64-bit)"]
        R0["x0 (항상 0)"]
        R1["x1"]
        R2["x2 ... x31"]
    end
    RS1["RS1 (5-bit)"] --> MUX1["32:1 MUX"]
    RS2["RS2 (5-bit)"] --> MUX2["32:1 MUX"]
    R0 --> MUX1
    R1 --> MUX1
    R2 --> MUX1
    R0 --> MUX2
    R1 --> MUX2
    R2 --> MUX2
    MUX1 --> RD1["Read Data 1 (64-bit)"]
    MUX2 --> RD2["Read Data 2 (64-bit)"]
    WD["Write Data (64-bit)"] --> RF
    RD["RD (5-bit)"] --> DEC["5:32 디코더"]
    WE["RegWrite"] --> DEC
    DEC -->|"개별 WE"| R1
    DEC -->|"개별 WE"| R2
```

- **읽기(Read)**: 조합 회로(MUX)로 동작하므로 주소(`RS1`, `RS2`)만 주어지면 클록 엣지를 기다리지 않고 즉시 값이 나옵니다.
- **쓰기(Write)**: `WE`와 `RD` 디코더로 선택된 하나의 레지스터에만 **클록 상승 엣지**에서 `Write Data`가 저장됩니다.
- **0번 레지스터 하드와이어링**: RISC-V의 `x0`나 ARM64의 `XZR`은 실제로 플립플롭을 두지 않고 0V(GND)에 직접 연결합니다. 쓰기는 무시되고 읽으면 항상 0이 나옵니다.

---

## 5. 유한 상태 기계(FSM)

순차 회로의 동작을 수학적으로 추상화한 모델이 **유한 상태 기계(FSM, Finite State Machine)**입니다. CPU의 제어 유닛(Control Unit), 버스 프로토콜 컨트롤러, 캐시 일관성 상태 머신 등이 모두 FSM으로 설계됩니다.

| 구분 | 무어(Moore) 머신 | 밀리(Mealy) 머신 |
| --- | --- | --- |
| **출력 의존성** | **현재 상태**에만 의존 | **현재 상태 + 현재 입력**에 의존 |
| **출력 안정성** | 클록 엣지 직후 안정(글리치 적음) | 입력 변화에 즉시 반응(빠르지만 글리치 가능) |
| **상태 수** | 상대적으로 많을 수 있음 | 상대적으로 적게 설계 가능 |

멀티사이클 CPU 제어 유닛의 간단한 상태를 `stateDiagram-v2`로 표현해 보겠습니다.

```mermaid
stateDiagram-v2
    [*] --> FETCH
    FETCH --> DECODE : "명령어 읽기 완료"
    DECODE --> EXECUTE : "R-type / ALU"
    DECODE --> MEM_ADDR : "Load / Store"
    DECODE --> BRANCH : "BEQ"
    EXECUTE --> WRITEBACK : "연산 완료"
    MEM_ADDR --> MEM_READ : "Load"
    MEM_ADDR --> MEM_WRITE : "Store"
    MEM_READ --> WRITEBACK
    MEM_WRITE --> FETCH
    WRITEBACK --> FETCH
    BRANCH --> FETCH
```

---

## 6. ALU(Arithmetic Logic Unit) 설계

**ALU**는 CPU의 산술(`ADD`, `SUB`), 논리(`AND`, `OR`, `XOR`), 비교(`SLT`) 연산을 모두 수행하는 조합 회로 블록입니다.

### 6.1 1비트 슬라이스 ALU

$N$비트 ALU는 **1비트 슬라이스 ALU**를 $N$개 직렬(또는 고속 캐리 연결)로 이어 붙여 만듭니다. 하나의 1비트 ALU는 보통 다음 연산을 지원합니다.

| `ALUControl` (3-bit) | 수행 연산 | 비고 |
| :---: | --- | --- |
| `000` | `A AND B` | 비트 논리곱 |
| `001` | `A OR B` | 비트 논리합 |
| `010` | `A + B` | 전가산기(Full Adder) |
| `110` | `A - B` | `B`를 반전(`~B`)하고 `Cin=1` 공급(2의 보수) |
| `111` | `SLT` (Set Less Than) | `A - B`의 부호 비트를 최하위 비트로 피드백 |

핵심 아이디어는 **덧셈과 뺄셈이 같은 전가산기를 공유한다**는 점입니다. `B` 입력 앞에 XOR 게이트(또는 2:1 MUX)를 두고 `Binvert = 1`, `Cin = 1`로 설정하면 `A + (~B) + 1 = A - B`가 계산됩니다.

### 6.2 상태 플래그(Status Flags) 생성 논리

연산 결과 자체만큼 중요한 것이 조건 분기의 근거가 되는 **4가지 상태 플래그**입니다. (x86-64에서는 `RFLAGS`, ARM64에서는 `NZCV`로 부릅니다.)

| 플래그 | x86-64 / ARM64 이름 | 의미 | 하드웨어 생성 식 ($N$비트 결과 $R$) |
| --- | --- | --- | --- |
| **Negative / Sign** | `SF` / `N` | 결과가 음수인가? | $R_{N-1}$ (최상위 비트) |
| **Zero** | `ZF` / `Z` | 결과가 0인가? | $\overline{R_{N-1} \lor R_{N-2} \lor \dots \lor R_0}$ (거대 NOR) |
| **Carry** | `CF` / `C` | 부호 없는 연산에서 자리올림/빌림 발생 | 최상위 전가산기의 `Cout` |
| **Overflow** | `OF` / `V` | 부호 있는(2의 보수) 연산에서 범위 초과 | $C_{in,N-1} \oplus C_{out,N-1}$ |

> [!WARNING]
> **Carry(`CF`/`C`)와 Overflow(`OF`/`V`)는 다릅니다.**
> 8비트에서 `0xFF + 0x01 = 0x00`을 계산하면 부호 없는 해석(`255 + 1 = 256`)에서는 범위 초과이므로 `CF=1`이지만, 부호 있는 해석(`-1 + 1 = 0`)에서는 정상 결과이므로 `OF=0`입니다. 반면 `0x7F + 0x01 = 0x80`은 부호 없는 해석(`127 + 1 = 128`)에서는 정상이므로 `CF=0`이지만, 부호 있는 해석(`127 + 1 = -128`)에서는 오버플로우이므로 `OF=1`입니다.

---

## 7. 실습: Python으로 D 플립플롭과 8비트 ALU 시뮬레이션

하드웨어 기술 언어(Verilog/SystemVerilog)를 쓰기 전에, 클록 엣지 동작과 8비트 ALU의 플래그 계산 논리를 Python으로 직접 검증해 봅시다.

```python
from dataclasses import dataclass


class DFlipFlop:
    """상승 엣지 트리거 D 플립플롭 모델"""

    def __init__(self, initial: int = 0) -> None:
        self.q = initial & 1

    def tick(self, d: int, we: int = 1) -> int:
        if we & 1:
            self.q = d & 1
        return self.q


@dataclass
class ALUResult:
    result: int
    n_flag: int  # Negative / Sign (SF/N)
    z_flag: int  # Zero (ZF/Z)
    c_flag: int  # Carry (CF/C)
    v_flag: int  # Overflow (OF/V)


def alu_8bit(a: int, b: int, ctrl: int) -> ALUResult:
    """
    ctrl:
      0b000: AND
      0b001: OR
      0b010: ADD
      0b110: SUB (A + ~B + 1)
      0b111: SLT (signed A < B)
    """
    a &= 0xFF
    b &= 0xFF
    c_flag = 0
    v_flag = 0

    if ctrl == 0b000:
        res = a & b
    elif ctrl == 0b001:
        res = a | b
    elif ctrl in (0b010, 0b110, 0b111):
        is_sub = 1 if ctrl in (0b110, 0b111) else 0
        b_eff = (~b & 0xFF) if is_sub else b
        cin = is_sub

        # 8개의 1비트 전가산기(Ripple Carry) 시뮬레이션
        res = 0
        carry = cin
        carry_into_msb = 0
        for bit in range(8):
            if bit == 7:
                carry_into_msb = carry
            ai = (a >> bit) & 1
            bi = (b_eff >> bit) & 1
            s = ai ^ bi ^ carry
            carry = (ai & bi) | (ai & carry) | (bi & carry)
            res |= s << bit

        c_flag = carry
        v_flag = carry_into_msb ^ carry

        if ctrl == 0b111:
            # 부호 있는 비교: N xor V (오버플로우를 보정한 부호)
            less_than = ((res >> 7) & 1) ^ v_flag
            res = 1 if less_than else 0
    else:
        raise ValueError(f"Unsupported ALUControl: {bin(ctrl)}")

    n_flag = (res >> 7) & 1
    z_flag = 1 if res == 0 else 0
    return ALUResult(res, n_flag, z_flag, c_flag, v_flag)


if __name__ == "__main__":
    cases = [
        ("ADD 127 + 1 (signed overflow)", 0x7F, 0x01, 0b010),
        ("ADD 255 + 1 (unsigned carry)", 0xFF, 0x01, 0b010),
        ("SUB 5 - 5 (zero)", 5, 5, 0b110),
        ("SLT -5 < 3 (signed)", (-5) & 0xFF, 3, 0b111),
    ]
    for label, a, b, ctrl in cases:
        out = alu_8bit(a, b, ctrl)
        print(
            f"{label:32s} -> res=0x{out.result:02X} "
            f"[N={out.n_flag} Z={out.z_flag} C={out.c_flag} V={out.v_flag}]"
        )
```

실행 결과:

```text
ADD 127 + 1 (signed overflow)    -> res=0x80 [N=1 Z=0 C=0 V=1]
ADD 255 + 1 (unsigned carry)     -> res=0x00 [N=0 Z=1 C=1 V=0]
SUB 5 - 5 (zero)                 -> res=0x00 [N=0 Z=1 C=1 V=0]
SLT -5 < 3 (signed)              -> res=0x01 [N=0 Z=0 C=0 V=0]
```

> [!NOTE]
> `SUB 5 - 5`의 결과에서 `C=1`인 점에 주목하세요. 2의 보수 가산기 방식(`5 + ~5 + 1 = 5 + 250 + 1 = 256`)을 사용하므로 **빌림(Borrow)이 없을 때 `C=1`**이 됩니다. ARM64는 이 하드웨어 결과를 그대로 `C` 플래그로 노출하고, x86-64는 이를 반전하여 **빌림이 없을 때 `CF=0`, 빌림이 있을 때 `CF=1`**로 노출합니다.

---

## 8. 실무에서 자주 하는 실수

- **조합 루프(Combinational Loop) 생성**: 상태 저장소 없이 출력이 다시 입력으로 돌아가면 발진하거나 예측 불가능한 값이 나옵니다.
- **오버플로우 검사를 `N` 비트로만 수행**: 뺄셈 후 `A < B`를 판별할 때 `N=1`만 확인하면 오버플로우 상황에서 틀립니다. 반드시 `N ^ V`로 판별해야 합니다.
- **셋업 타임만 챙기고 홀드 타임을 무시**: 클록 주파수를 낮추면 셋업 타임 위반은 사라지지만, 홀드 타임 위반은 **클록 주기와 무관**하므로 클록을 느리게 해도 절대 해결되지 않습니다.

---

## 요약

- 순차 회로는 피드백과 상태 저장소를 가져 과거 상태를 기억하며, 현대 CPU는 투명성 문제를 피하기 위해 **엣지 트리거 D 플립플롭**을 사용합니다.
- 클록 주파수의 상한은 $T_{clk} \ge t_{cq} + t_{comb,max} + t_{su} + t_{skew}$로 결정됩니다.
- 레지스터 파일은 2개의 읽기 포트와 1개의 쓰기 포트를 갖추며, `0`번 레지스터는 하드와이어로 0에 고정됩니다.
- ALU는 `B` 반전과 `Cin=1`로 덧셈기와 뺄셈기를 공유하고, 연산 결과와 함께 4대 상태 플래그(`N/S`, `Z`, `C`, `V/O`)를 생성합니다.

---

## 연습문제

1. 어떤 순차 회로에서 $t_{cq} = 80\text{ ps}$, $t_{comb,max} = 420\text{ ps}$, $t_{su} = 60\text{ ps}$, $t_{skew} = 40\text{ ps}$입니다. 이 회로의 최소 클록 주기와 최대 동작 주파수($\text{GHz}$)를 계산하세요.
2. 8비트 2의 보수 연산 `0x80 - 0x01`의 결과(16진수)와 4개 플래그(`N`, `Z`, `C`, `V`) 값을 가산기 방식(`A + ~B + 1`)으로 손 계산한 뒤, 위 Python 시뮬레이터로 검증하세요.
3. 위 `alu_8bit` 함수에 `XOR`(`ctrl=0b011`)과 논리 오른쪽 시프트 `SRL`(`ctrl=0b100`, `A >> 1`) 연산을 추가해 보세요.
4. 무어(Moore) 머신과 밀리(Mealy) 머신의 차이를 설명하고, CPU의 명령어 제어 신호 중 클록 글리치에 민감한 신호(`MemWrite`, `RegWrite`)에는 어떤 방식이 더 안전한지 서술하세요.

---

[◀ 이전: 3장. 불 대수와 논리 게이트, 조합 회로](ch03-불대수와논리게이트_조합회로.md) | [📖 목차](00-목차.md) | [다음: 5장. 명령어 집합 구조(ISA)와 RISC-V / x86-64 / ARM64 ▶](ch05-명령어집합구조_ISA와RISCV_x86_ARM.md)
