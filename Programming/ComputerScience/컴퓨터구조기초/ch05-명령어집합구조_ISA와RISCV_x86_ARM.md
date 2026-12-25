# 5장. 명령어 집합 구조(ISA)와 RISC-V / x86-64 / ARM64

[◀ 이전: 4장. 순차 회로, 플립플롭과 ALU 설계](ch04-순차회로_플립플롭과ALU설계.md) | [📖 목차](00-목차.md) | [다음: 6장. x86-64 레지스터와 어셈블리 기초 ▶](ch06-x86_64레지스터와어셈블리기초.md)

---

4장까지 우리는 논리 게이트, 플립플롭, 레지스터 파일, ALU라는 하드웨어 부품을 모두 갖췄습니다. 이제 이 하드웨어에 "무엇을 하라"고 명령하는 약속, 즉 **명령어 집합 구조(ISA, Instruction Set Architecture)**를 설계할 차례입니다.

이 장에서는 ISA와 마이크로아키텍처의 경계, CISC와 RISC 철학의 진화, 그리고 현대를 대표하는 3대 ISA인 **x86-64**, **ARM64(AArch64)**, **RISC-V**의 핵심 구조와 명령어 인코딩 방식을 비교합니다.

---

## 1. ISA란 무엇인가: 하드웨어와 소프트웨어의 계약

**ISA**는 하드웨어(CPU)와 소프트웨어(컴파일러, 운영체제, 어셈블리 프로그래머) 사이에 맺는 **공식적인 인터페이스 계약**입니다.

ISA가 정의하는 대표 요소는 다음과 같습니다.
- 프로그래머가 볼 수 있는 레지스터의 개수, 크기, 역할
- 지원하는 데이터 타입과 엔디안(Endianness)
- 명령어 목록, 오퍼랜드 형식, 이진 인코딩 규칙
- 메모리 주소 지정 방식과 메모리 일관성 모델(Memory Ordering)
- 예외(Exception), 인터럽트, 특권 모드(User/Kernel) 규칙

반면 **마이크로아키텍처(Microarchitecture)**는 이 ISA 계약을 실제로 구현한 내부 하드웨어 설계입니다.

```mermaid
flowchart TB
    SW["소프트웨어 / 컴파일러 (C, Rust, Go)"] --> ISA["ISA 계약\n(x86-64 / ARM64 / RISC-V)"]
    ISA --> U1["구현 1: 저전력 인오더 코어\n(예: Cortex-A55, Atom)"]
    ISA --> U2["구현 2: 고성능 비순차 코어\n(예: Apple M시리즈, Zen 5, Core Ultra)"]
```

같은 x86-64 바이너리가 2012년 Intel Core 프로세서에서도, 2025년 AMD Zen 5 프로세서에서도 그대로 실행되는 이유가 바로 **ISA는 같고 마이크로아키텍처만 다르기 때문**입니다.

---

## 2. CISC와 RISC, 그리고 현대적 융합

1980년대 컴퓨터 구조 논쟁의 중심에는 **CISC(Complex Instruction Set Computer)**와 **RISC(Reduced Instruction Set Computer)**가 있었습니다.

| 특성 | 전통적 CISC (예: x86) | 전통적 RISC (예: MIPS, ARM, RISC-V) |
| --- | --- | --- |
| **명령어 길이** | 가변 길이 (x86-64: 1~15바이트) | 고정 길이 (보통 4바이트 = 32비트) |
| **메모리 접근** | ALU 명령어가 메모리를 직접 연산 가능 | **로드-스토어(Load-Store)** 구조만 허용 |
| **레지스터 수** | 적음 (x86 32비트: 8개, x86-64: 16개) | 많음 (ARM64/RISC-V: 32개) |
| **명령어 복잡도** | 단일 명령어가 여러 동작 수행 | 단순하고 정규적인 명령어 위주 |
| **코드 밀도** | 높음 (짧은 명령어 많이 사용) | 상대적으로 낮음 (압축 확장으로 보완) |

하지만 현대 CPU는 이 경계가 크게 허물어졌습니다.
- **x86-64(Intel/AMD)**: 외부적으로는 CISC 명령어를 받지만, 내부 디코더가 이를 RISC 스타일의 고정 길이 내부 연산인 **마이크로오퍼레이션(µop)**으로 쪼개서 비순차 실행 엔진에 넘깁니다.
- **ARM64 / RISC-V**: 고정 길이 32비트 명령어라는 단순한 디코딩 장점을 유지하면서도, `LDP`/`STP`(두 레지스터 동시 로드/스토어), SIMD/벡터 확장, 암호화 가속 명령 등 고성능 복합 명령을 꾸준히 추가하고 있습니다.

---

## 3. 현대 3대 ISA 비교: x86-64 vs ARM64 vs RISC-V

실무에서 가장 많이 접하게 되는 세 가지 64비트 ISA를 한눈에 비교해 봅시다.

| 항목 | x86-64 (AMD64) | ARM64 (AArch64) | RISC-V (RV64GC) |
| --- | --- | --- | --- |
| **설계 철학** | CISC (내부는 µop 기반) | RISC | 오픈소스 모듈형 RISC |
| **라이선스** | 독점 (Intel/AMD 크로스라이선스) | 아키텍처/코어 라이선스 | 오픈 표준 (BSD 계열, 로열티 무료) |
| **범용 레지스터** | 16개 (64비트) + `RIP`, `RFLAGS` | 31개 (`X0–X30`) + `XZR`/`SP` | 32개 (`x0–x31`, `x0=0` 고정) |
| **명령어 길이** | 1 ~ 15 바이트 (가변) | 4 바이트 (고정) | 4 바이트 (C 확장 시 2 바이트 혼합) |
| **메모리 접근** | 레지스터-메모리 연산 가능 | 로드-스토어 전용 | 로드-스토어 전용 |
| **조건 플래그** | `RFLAGS` (암묵적 갱신 많음) | `NZCV` (`S` 접미사로 명시적 갱신) | **플래그 없음** (`BEQ`, `BLT`에서 직접 비교) |
| **메모리 모델** | 강한 모델(TSO) | 약한 모델(Weakly Ordered) | 약한 모델(RVWMO) |
| **엔디안** | 리틀 엔디안 | 기본 리틀 엔디안 (설정 가능) | 기본 리틀 엔디안 |
| **주요 생태계** | 서버, 데스크톱, 워크스테이션 | 모바일, Apple Silicon, 클라우드(Graviton) | 임베디드, AI 가속기, 학계/교육 |

> [!TIP]
> **왜 RISC-V에는 상태 플래그(`ZF`, `CF`)가 없을까요?**
> 상태 플래그는 여러 명령어 사이에 숨은 데이터 의존성을 만들어 컴파일러 최적화와 슈퍼스칼라 비순차 실행을 까다롭게 만듭니다. RISC-V는 `beq x1, x2, label`처럼 비교와 분기를 한 명령어로 합쳐 이 의존성을 아예 제거했습니다.

---

## 4. 명령어 인코딩 원리

CPU는 어셈블리 텍스트가 아니라 **0과 1의 비트열**을 읽습니다. 두 가지 대표 인코딩 방식을 직접 해부해 보겠습니다.

### 4.1 RISC-V 32비트 고정 길이 포맷 (RV64I)

RISC-V의 가장 아름다운 설계 원칙은 **"자주 쓰는 필드(`opcode`, `rd`, `rs1`, `rs2`)의 비트 위치를 모든 포맷에서 고정한다"**는 것입니다. 덕분에 디코더가 명령어 종류를 파악하기 **전에** 레지스터 파일에서 `rs1`, `rs2`를 미리 읽기 시작할 수 있습니다.

| 포맷 | `31..25` | `24..20` | `19..15` | `14..12` | `11..7` | `6..0` | 용도 예시 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **R-type** | `funct7` | `rs2` | `rs1` | `funct3` | `rd` | `opcode` | `add`, `sub`, `and` |
| **I-type** | `imm[11:0]` (`31..20`) | ← | `rs1` | `funct3` | `rd` | `opcode` | `addi`, `ld`, `jalr` |
| **S-type** | `imm[11:5]` | `rs2` | `rs1` | `funct3` | `imm[4:0]` | `opcode` | `sd`, `sw` |
| **B-type** | `imm[12|10:5]` | `rs2` | `rs1` | `funct3` | `imm[4:1|11]` | `opcode` | `beq`, `bne`, `blt` |
| **U-type** | `imm[31:12]` (`31..12`) | ← | ← | ← | `rd` | `opcode` | `lui`, `auipc` |
| **J-type** | `imm[20|10:1|11|19:12]` (`31..12`) | ← | ← | ← | `rd` | `opcode` | `jal` |

예를 들어 `add x3, x1, x2` (R-type: `opcode=0110011`, `funct3=000`, `funct7=0000000`, `rd=3`, `rs1=1`, `rs2=2`)의 기계어 인코딩은 다음과 같습니다.

```text
0000000 | 00010 | 00001 | 000 | 00011 | 0110011
 funct7    rs2     rs1   fn3     rd     opcode
= 0x002081B3
```

### 4.2 x86-64 가변 길이 인코딩 구조

x86-64 명령어는 1978년 8086 시절부터 하위 호환성을 지키며 확장되어 왔기 때문에 최대 **15바이트**에 달하는 복잡한 가변 길이 포맷을 가집니다.

```mermaid
flowchart LR
    P["Legacy Prefixes\n(0~4B)"] --> REX["REX Prefix\n(0~1B, 64-bit 확장)"]
    REX --> OP["Opcode\n(1~3B)"]
    OP --> MOD["ModR/M\n(0~1B)"]
    MOD --> SIB["SIB\n(0~1B, 배열 인덱싱)"]
    SIB --> DISP["Displacement\n(0/1/4B)"]
    DISP --> IMM["Immediate\n(0/1/2/4/8B)"]
```

- **REX Prefix (`0x40–0x4F`)**: 64비트 모드에서 오퍼랜드 크기를 64비트로 지정(`REX.W`)하거나, `R8–R15` 확장 레지스터를 선택하는 1비트들을 공급합니다.
- **ModR/M**: `[mod:2 | reg:3 | r/m:3]` 구조로 피연산자가 레지스터인지 메모리인지 지정합니다.
- **SIB(Scale-Index-Base)**: `[scale:2 | index:3 | base:3]` 구조로 `[rbx + rcx*8 + 16]` 같은 복잡한 주소 계산을 한 바이트에 표현합니다.

실제 x86-64 기계어 예시를 비교해 보세요.

```text
nop                        -> 90                 (1 byte)
add eax, ebx               -> 01 d8              (2 bytes)
add rax, rbx               -> 48 01 d8           (3 bytes: 48=REX.W)
mov rax, [rbx + rcx*8 + 16]-> 48 8b 44 cb 10     (5 bytes: REX.W + OP + ModR/M + SIB + disp8)
```

---

## 5. 주소 지정 방식(Addressing Modes)

명령어가 오퍼랜드(데이터)의 위치를 표현하는 규칙을 **주소 지정 방식**이라고 합니다.

| 방식 | 의미 | x86-64 (Intel) 예시 | ARM64 예시 |
| --- | --- | --- | --- |
| **즉시(Immediate)** | 명령어 내부에 상수 포함 | `mov rax, 42` | `mov x0, #42` |
| **레지스터(Register)** | 레지스터에 값 존재 | `add rax, rbx` | `add x0, x0, x1` |
| **베이스+오프셋** | `base + disp` 주소의 메모리 | `mov rax, [rbp - 8]` | `ldr x0, [x29, #-8]` |
| **스케일드 인덱스** | `base + index * scale + disp` | `mov rax, [rdi + rcx*8 + 4]` | `ldr x0, [x0, x1, lsl #3]` |
| **PC/RIP 상대** | 현재 명령어 주소 기준 오프셋 | `lea rax, [rip + msg]` | `adrp x0, msg` |

> [!NOTE]
> 현대 운영체제는 보안을 위해 **ASLR**(Address Space Layout Randomization)과 **PIE**(Position Independent Executable)를 기본으로 사용합니다. 따라서 절대 주소 대신 `RIP`/`PC` 상대 주소 지정이 매우 중요합니다.

---

## 6. 실습: Python으로 RISC-V R/I-type 명령어 디코더 만들기

RISC-V의 고정 비트 필드 구조를 체감할 수 있도록 32비트 기계어를 어셈블리 문자열로 역변환하는 미니 디코더를 작성해 보겠습니다.

```python
def sign_extend(value: int, bits: int) -> int:
    sign_bit = 1 << (bits - 1)
    return (value & (sign_bit - 1)) - (value & sign_bit)


def decode_rv32(word: int) -> str:
    opcode = word & 0x7F
    rd = (word >> 7) & 0x1F
    funct3 = (word >> 12) & 0x7
    rs1 = (word >> 15) & 0x1F
    rs2 = (word >> 20) & 0x1F
    funct7 = (word >> 25) & 0x7F

    if opcode == 0b0110011:  # R-type ALU
        table = {
            (0b000, 0b0000000): "add",
            (0b000, 0b0100000): "sub",
            (0b111, 0b0000000): "and",
            (0b110, 0b0000000): "or",
            (0b100, 0b0000000): "xor",
        }
        mnemonic = table.get((funct3, funct7), "unknown_r")
        return f"{mnemonic} x{rd}, x{rs1}, x{rs2}"

    if opcode == 0b0010011:  # I-type ALU
        imm = sign_extend((word >> 20) & 0xFFF, 12)
        if funct3 == 0b000:
            return f"addi x{rd}, x{rs1}, {imm}"
        if funct3 == 0b111:
            return f"andi x{rd}, x{rs1}, {imm}"

    if opcode == 0b0000011:  # Load
        imm = sign_extend((word >> 20) & 0xFFF, 12)
        if funct3 == 0b011:
            return f"ld x{rd}, {imm}(x{rs1})"
        if funct3 == 0b010:
            return f"lw x{rd}, {imm}(x{rs1})"

    return f"unsupported (opcode=0b{opcode:07b})"


if __name__ == "__main__":
    samples = [
        0x002081B3,  # add x3, x1, x2
        0x402081B3,  # sub x3, x1, x2
        0xFF810113,  # addi x2, x2, -8
        0x01013083,  # ld x1, 16(x2)
    ]
    for insn in samples:
        print(f"0x{insn:08X} -> {decode_rv32(insn)}")
```

실행 결과:

```text
0x002081B3 -> add x3, x1, x2
0x402081B3 -> sub x3, x1, x2
0xFF810113 -> addi x2, x2, -8
0x01013083 -> ld x1, 16(x2)
```

단 몇 줄의 비트 마스킹만으로 32비트 기계어가 깔끔하게 해석됩니다. x86-64 디코더는 프리픽스 파싱과 가변 길이 계산 때문에 훨씬 많은 하드웨어 면적과 전력을 필요로 합니다.

---

## 요약

- **ISA**는 하드웨어와 소프트웨어의 계약이며, **마이크로아키텍처**는 그 계약을 구현하는 내부 하드웨어 설계입니다.
- 현대 CPU는 CISC와 RISC의 장점을 결합해 x86-64 내부에서도 µop 디코딩으로 고성능을 달성합니다.
- x86-64는 가변 길이·메모리-레지스터·TSO 모델, ARM64와 RISC-V는 고정 길이·로드-스토어·약한 메모리 모델이 특징입니다.
- RISC-V는 `rs1`, `rs2`, `rd` 위치를 모든 포맷에 고정해 디코더를 단순화하고, 조건 플래그를 없애 명령어 간 숨은 의존성을 줄였습니다.

---

## 연습문제

1. 같은 C 프로그램을 컴파일했을 때, 일반적으로 x86-64와 ARM64 중 어느 쪽의 실행 파일(`.text` 섹션) 크기가 더 작을 가능성이 높은지, 그 이유를 명령어 인코딩 관점에서 설명하세요.
2. 위 Python 디코더에 S-type 저장 명령어 `sd rs2, imm(rs1)`(`opcode=0b0100011`, `funct3=0b011`)을 지원하도록 코드를 확장하세요. (힌트: `imm = ((word >> 25) << 5) | ((word >> 7) & 0x1F)`)
3. RISC-V 명령어 `add x5, x6, x7`의 `funct7`, `rs2`, `rs1`, `funct3`, `rd`, `opcode` 필드를 2진수와 16진수로 직접 인코딩해 보세요.
4. 왜 ARM64와 RISC-V는 "약한 메모리 모델(Weakly Ordered)"을 채택하는 반면 x86-64는 상대적으로 강한 TSO 모델을 유지하는지, 멀티코어 성능과 하위 호환성 관점에서 비교해 보세요.

---

[◀ 이전: 4장. 순차 회로, 플립플롭과 ALU 설계](ch04-순차회로_플립플롭과ALU설계.md) | [📖 목차](00-목차.md) | [다음: 6장. x86-64 레지스터와 어셈블리 기초 ▶](ch06-x86_64레지스터와어셈블리기초.md)
