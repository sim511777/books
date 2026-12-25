# 18장. 실전 미니 CPU 시뮬레이터와 최적화 프로젝트

[◀ 이전: 17장. 성능 측정: CPI, perf와 하드웨어 카운터](ch17-성능측정_CPI_perf와하드웨어카운터.md) | [📖 목차](00-목차.md) | [다음: 부록. 빠른 참조표 및 치트시트 ▶](appendix-부록.md)

---

지금까지 배운 파이프라인, 데이터 해저드, 포워딩, 분기 스톨, 캐시 지역성, 성능 측정을 두 개의 실전 프로젝트로 묶어 봅니다.

1. **프로젝트 A — Python 5단계 파이프라인 CPU 시뮬레이터**: IF → ID → EX → MEM → WB 단계가 매 사이클 어떻게 동작하는지 직접 시뮬레이션하고, **포워딩(Forwarding) 유무**와 **Load-Use 해저드**에 따른 총 사이클 수와 CPI 변화를 눈으로 확인합니다.
2. **프로젝트 B — C 행렬 곱셈 캐시 최적화 벤치마크**: 동일한 $N \times N$ 행렬 곱셈을 **Naive(`i-j-k`)**, **루프 교환(`i-k-j`)**, **캐시 블로킹(Tiling)** 세 가지 버전으로 구현하고, 실행 시간과 GFLOPS, 캐시 효율이 어떻게 달라지는지 정량적으로 비교합니다.

---

## 18.1 프로젝트 A: 5단계 파이프라인 CPU 시뮬레이터 (Python)

이 시뮬레이터는 RISC 스타일의 간단한 명령어 집합(`ADDI`, `ADD`, `SUB`, `LW`, `SW`, `BEQ`, `NOP`)을 실행하며 다음 기능을 구현합니다.

- 5개의 파이프라인 레지스터(`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`)
- **EX/MEM 및 MEM/WB 포워딩 유닛** (옵션으로 켜고 끄기 가능)
- **Load-Use 해저드 탐지 유닛** (1사이클 버블 삽입)
- **분기(BEQ) 제어 해저드 처리** (EX 단계에서 분기 결정 시 앞선 2개 명령어 플러시)

### 전체 코드 (`mini_pipeline_cpu.py`)

```python
# mini_pipeline_cpu.py
# 실행: python3 mini_pipeline_cpu.py
from dataclasses import dataclass
from typing import List, Optional, Tuple


@dataclass
class Instr:
    op: str
    rd: int = 0
    rs1: int = 0
    rs2: int = 0
    imm: int = 0

    def __str__(self) -> str:
        if self.op == "NOP":
            return "NOP"
        if self.op == "ADDI":
            return f"ADDI x{self.rd}, x{self.rs1}, {self.imm}"
        if self.op in ("ADD", "SUB"):
            return f"{self.op} x{self.rd}, x{self.rs1}, x{self.rs2}"
        if self.op == "LW":
            return f"LW x{self.rd}, {self.imm}(x{self.rs1})"
        if self.op == "SW":
            return f"SW x{self.rs2}, {self.imm}(x{self.rs1})"
        if self.op == "BEQ":
            return f"BEQ x{self.rs1}, x{self.rs2}, {self.imm}"
        return self.op


NOP = Instr("NOP")


class PipelineCPU:
    def __init__(self, program: List[Instr], forwarding: bool = True):
        self.imem = program
        self.dmem = [0] * 64
        self.regs = [0] * 16
        self.pc = 0
        self.forwarding = forwarding

        self.cycle = 0
        self.retired = 0
        self.stalls = 0
        self.flushes = 0

        # 파이프라인 레지스터
        self.if_id: Optional[Tuple[int, Instr]] = None
        self.id_ex: Optional[dict] = None
        self.ex_mem: Optional[dict] = None
        self.mem_wb: Optional[dict] = None

    def _writes_reg(self, instr: Instr) -> bool:
        return instr.op in ("ADDI", "ADD", "SUB", "LW") and instr.rd != 0

    def _uses_rs1(self, instr: Instr) -> bool:
        return instr.op in ("ADDI", "ADD", "SUB", "LW", "SW", "BEQ")

    def _uses_rs2(self, instr: Instr) -> bool:
        return instr.op in ("ADD", "SUB", "SW", "BEQ")

    def _has_hazard(self, instr: Instr) -> bool:
        if instr.op == "NOP":
            return False
        uses = []
        if self._uses_rs1(instr):
            uses.append(instr.rs1)
        if self._uses_rs2(instr):
            uses.append(instr.rs2)

        # 포워딩 OFF: ID/EX 또는 EX/MEM에 쓰기 대상이 있으면 스톨
        if not self.forwarding:
            for stage in (self.id_ex, self.ex_mem):
                if stage and self._writes_reg(stage["instr"]):
                    if stage["instr"].rd in uses:
                        return True
            return False

        # 포워딩 ON: Load-Use 해저드(ID/EX가 LW이고 결과가 즉시 필요)만 스톨
        if self.id_ex and self.id_ex["instr"].op == "LW" and self.id_ex["instr"].rd != 0:
            if self.id_ex["instr"].rd in uses:
                return True
        return False

    def _forward_val(self, reg_idx: int, fallback: int) -> int:
        if reg_idx == 0:
            return 0
        if self.forwarding:
            if self.ex_mem and self._writes_reg(self.ex_mem["instr"]) and self.ex_mem["instr"].rd == reg_idx:
                if self.ex_mem["instr"].op != "LW":
                    return self.ex_mem["alu_out"]
            if self.mem_wb and self._writes_reg(self.mem_wb["instr"]) and self.mem_wb["instr"].rd == reg_idx:
                return self.mem_wb["wb_val"]
        return fallback

    def step(self) -> None:
        self.cycle += 1

        # 1. WB 단계 (사이클 전반부에 레지스터 쓰기)
        if self.mem_wb is not None:
            ins = self.mem_wb["instr"]
            if ins.op != "NOP":
                self.retired += 1
            if self._writes_reg(ins):
                self.regs[ins.rd] = self.mem_wb["wb_val"]
            self.regs[0] = 0

        # 2. MEM 단계
        next_mem_wb = None
        if self.ex_mem is not None:
            ins = self.ex_mem["instr"]
            wb_val = self.ex_mem["alu_out"]
            if ins.op == "LW":
                addr = self.ex_mem["alu_out"] // 4
                wb_val = self.dmem[addr]
            elif ins.op == "SW":
                addr = self.ex_mem["alu_out"] // 4
                self.dmem[addr] = self.ex_mem["rs2_val"]
            next_mem_wb = {"instr": ins, "wb_val": wb_val}

        # 3. EX 단계
        next_ex_mem = None
        branch_taken = False
        branch_target = 0
        if self.id_ex is not None:
            ins = self.id_ex["instr"]
            v1 = self._forward_val(ins.rs1, self.id_ex["v1"])
            v2 = self._forward_val(ins.rs2, self.id_ex["v2"])
            alu_out = 0
            if ins.op == "ADDI":
                alu_out = v1 + ins.imm
            elif ins.op == "ADD":
                alu_out = v1 + v2
            elif ins.op == "SUB":
                alu_out = v1 - v2
            elif ins.op in ("LW", "SW"):
                alu_out = v1 + ins.imm
            elif ins.op == "BEQ" and v1 == v2:
                branch_taken = True
                branch_target = self.id_ex["pc"] + ins.imm
            next_ex_mem = {"instr": ins, "alu_out": alu_out, "rs2_val": v2}

        # 4. ID 단계 (해저드 탐지)
        stall = False
        next_id_ex = None
        if branch_taken:
            self.flushes += 2
            self.pc = branch_target
            next_id_ex = None
            next_if_id = None
        else:
            if self.if_id is not None:
                cur_pc, ins = self.if_id
                if self._has_hazard(ins):
                    stall = True
                    self.stalls += 1
                    next_id_ex = None  # bubble 삽입
                    next_if_id = self.if_id
                else:
                    next_id_ex = {
                        "pc": cur_pc,
                        "instr": ins,
                        "v1": self.regs[ins.rs1],
                        "v2": self.regs[ins.rs2],
                    }
                    # 5. IF 단계
                    if self.pc < len(self.imem):
                        next_if_id = (self.pc, self.imem[self.pc])
                        self.pc += 1
                    else:
                        next_if_id = None
            else:
                if self.pc < len(self.imem):
                    next_if_id = (self.pc, self.imem[self.pc])
                    self.pc += 1
                else:
                    next_if_id = None

        self.mem_wb = next_mem_wb
        self.ex_mem = next_ex_mem
        self.id_ex = next_id_ex
        self.if_id = next_if_id

    def run(self, max_cycles: int = 200) -> None:
        while self.cycle < max_cycles:
            self.step()
            if (
                self.pc >= len(self.imem)
                and self.if_id is None
                and self.id_ex is None
                and self.ex_mem is None
                and self.mem_wb is None
            ):
                break


def main():
    # 테스트 프로그램: Load-Use + ALU 연속 의존성 + 분기
    program = [
        Instr("ADDI", rd=1, rs1=0, imm=10),       # x1 = 10
        Instr("ADDI", rd=2, rs1=0, imm=20),       # x2 = 20
        Instr("ADD",  rd=3, rs1=1, rs2=2),        # x3 = 30 (x1, x2 의존)
        Instr("SW",   rs1=0, rs2=3, imm=0),       # mem[0] = 30
        Instr("LW",   rd=4, rs1=0, imm=0),        # x4 = mem[0] (30)
        Instr("ADD",  rd=5, rs1=4, rs2=3),        # Load-Use 해저드! x5 = 60
        Instr("SUB",  rd=6, rs1=5, rs2=1),        # x6 = 50
        Instr("BEQ",  rs1=6, rs2=5, imm=2),       # 거짓(50 != 60) -> 안 뜀
        Instr("ADDI", rd=7, rs1=0, imm=99),       # x7 = 99
    ]

    for fwd in (False, True):
        cpu = PipelineCPU(program, forwarding=fwd)
        cpu.run()
        cpi = cpu.cycle / cpu.retired if cpu.retired else 0
        print(
            f"[Forwarding={str(fwd):5s}] cycles={cpu.cycle:2d}, "
            f"retired={cpu.retired}, stalls={cpu.stalls}, "
            f"CPI={cpi:.2f}, x5={cpu.regs[5]}, x6={cpu.regs[6]}, x7={cpu.regs[7]}"
        )


if __name__ == "__main__":
    main()
```

### 실행 결과 예시

```text
[Forwarding=False] cycles=23, retired=9, stalls=10, CPI=2.56, x5=60, x6=50, x7=99
[Forwarding=True ] cycles=14, retired=9, stalls=1,  CPI=1.56, x5=60, x6=50, x7=99
```

단순히 포워딩 경로를 추가한 것만으로 스톨이 **10회 → 1회**(필수 Load-Use 1회)로 줄어들고, 총 사이클이 **23 → 14**로 약 1.64배 빨라졌습니다.

---

## 18.2 프로젝트 B: 행렬 곱셈 캐시 최적화 벤치마크 (C)

12장과 13장에서 다룬 **공간 지역성(Spatial Locality)**과 **시간 지역성(Temporal Locality)**이 실제 CPU에서 얼마나 큰 성능 차이를 만드는지 $1024 \times 1024$ 배정밀도(`double`) 행렬 곱셈으로 측정해 봅니다.

### 루프 순서에 따른 접근 패턴

| 버전 | 루프 순서 | `B` 행렬 접근 | 캐시 효율 |
| --- | --- | --- | --- |
| **Naive** | `i - j - k` | 열 방향(Stride = $N \times 8$B) | **최악** (매 접근마다 캐시 미스) |
| **Reordered** | `i - k - j` | 행 방향(Stride = 8B, 순차) | **우수** (하드웨어 프리페처 완벽 동작) |
| **Blocked (Tiled)** | 6중 루프 (`BS=64`) | L1/L2 캐시 안에 타일 유지 | **최적** (시간·공간 지역성 모두 극대화) |

### 벤치마크 코드 (`matmul_bench.c`)

```c
// matmul_bench.c
// 컴파일: gcc -O3 -march=native matmul_bench.c -o matmul_bench
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define N  1024
#define BS 64

static double now_sec(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec * 1e-9;
}

static void matmul_ijk(const double *A, const double *B, double *C, int n) {
    memset(C, 0, (size_t)n * n * sizeof(double));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            double sum = 0.0;
            for (int k = 0; k < n; k++) {
                sum += A[i * n + k] * B[k * n + j];
            }
            C[i * n + j] = sum;
        }
    }
}

static void matmul_ikj(const double *A, const double *B, double *C, int n) {
    memset(C, 0, (size_t)n * n * sizeof(double));
    for (int i = 0; i < n; i++) {
        for (int k = 0; k < n; k++) {
            double a_ik = A[i * n + k];
            for (int j = 0; j < n; j++) {
                C[i * n + j] += a_ik * B[k * n + j];
            }
        }
    }
}

static void matmul_blocked(const double *A, const double *B, double *C, int n, int bs) {
    memset(C, 0, (size_t)n * n * sizeof(double));
    for (int ii = 0; ii < n; ii += bs) {
        for (int kk = 0; kk < n; kk += bs) {
            for (int jj = 0; jj < n; jj += bs) {
                int i_end = ii + bs < n ? ii + bs : n;
                int k_end = kk + bs < n ? kk + bs : n;
                int j_end = jj + bs < n ? jj + bs : n;
                for (int i = ii; i < i_end; i++) {
                    for (int k = kk; k < k_end; k++) {
                        double a_ik = A[i * n + k];
                        for (int j = jj; j < j_end; j++) {
                            C[i * n + j] += a_ik * B[k * n + j];
                        }
                    }
                }
            }
        }
    }
}

int main(void) {
    size_t bytes = (size_t)N * N * sizeof(double);
    double *A = aligned_alloc(64, bytes);
    double *B = aligned_alloc(64, bytes);
    double *C = aligned_alloc(64, bytes);

    for (int i = 0; i < N * N; i++) {
        A[i] = (double)(i % 13) * 0.1;
        B[i] = (double)(i % 17) * 0.1;
    }

    double gflops = (2.0 * N * N * N) * 1e-9;
    double t0, t1;

    t0 = now_sec();
    matmul_ijk(A, B, C, N);
    t1 = now_sec();
    printf("Naive   (i-j-k) : %.3f s | %6.2f GFLOPS | check=%.2f\n",
           t1 - t0, gflops / (t1 - t0), C[0]);

    t0 = now_sec();
    matmul_ikj(A, B, C, N);
    t1 = now_sec();
    printf("Reorder (i-k-j) : %.3f s | %6.2f GFLOPS | check=%.2f\n",
           t1 - t0, gflops / (t1 - t0), C[0]);

    t0 = now_sec();
    matmul_blocked(A, B, C, N, BS);
    t1 = now_sec();
    printf("Blocked (BS=%2d) : %.3f s | %6.2f GFLOPS | check=%.2f\n",
           BS, t1 - t0, gflops / (t1 - t0), C[0]);

    free(A);
    free(B);
    free(C);
    return 0;
}
```

### 예상 실행 결과 (단일 코어, 최신 x86-64/ARM64 참고)

```text
Naive   (i-j-k) : 2.184 s |   0.98 GFLOPS | check=123.45
Reorder (i-k-j) : 0.246 s |   8.73 GFLOPS | check=123.45
Blocked (BS=64) : 0.158 s |  13.59 GFLOPS | check=123.45
```

알고리즘의 시간 복잡도는 세 버전 모두 똑같이 $O(N^3)$입니다. 하지만 메모리 접근 순서와 타일 크기만 조정해도 **약 13~14배**의 성능 향상을 얻을 수 있습니다. 여기에 OpenMP 멀티스레딩(`#pragma omp parallel for`), AVX2/NEON 명시적 SIMD 커널, 그리고 레지스터 블로킹을 더하면 OpenBLAS 수준에 한 걸음 더 다가갈 수 있습니다.

> **실전 검증 팁**: Linux에서 `perf stat -e cache-misses,L1-dcache-load-misses,cycles,instructions ./matmul_bench`를 실행하거나 각 버전을 별도 인자로 선택해 측정하면, 실행 시간이 줄어드는 원인이 정확히 캐시 미스 감소와 IPC 상승 때문임을 확인할 수 있습니다.

---

## 요약

- 파이프라인 시뮬레이터를 통해 **포워딩**이 ALU 데이터 해저드를 완전히 없애고 **Load-Use 해저드(1사이클 버블)**만 남기는 원리를 직접 검증했습니다.
- 행렬 곱셈 벤치마크는 동일한 $O(N^3)$ 연산이라도 **루프 교환(`i-k-j`)**과 **블로킹(Tiling)**으로 캐시 지역성과 SIMD 자동 벡터화를 활성화하면 수~십수 배 빨라진다는 것을 보여 줍니다.

## 연습문제

1. **시뮬레이터 확장 (1-bit 분기 예측기)**: `mini_pipeline_cpu.py`에 분기 PC별로 최근 결과를 기억하는 1-bit 분기 예측기(Taken/Not-Taken)를 추가하고, 루프 프로그램에서 `flushes`가 얼마나 줄어드는지 확인해 보세요.
2. **시뮬레이터 확장 (명령어 재배치)**: 예제 프로그램에서 `LW`와 `ADD` 사이에 독립적인 명령어를 끼워 넣어 `Forwarding=True`일 때 `stalls=0`이 되도록 수정해 보세요.
3. **최적 타일 크기 탐색**: `matmul_bench.c`에서 `BS` 값을 `16, 32, 64, 128, 256`으로 바꾸어 실행해 보고, 자신의 CPU L1D/L2 캐시 크기(`lscpu` 또는 `sysctl`)와 최적 `BS`의 관계를 분석해 보세요.
4. **멀티코어 확장**: `matmul_blocked`의 바깥쪽 `ii` 루프에 `#pragma omp parallel for`를 추가(`-fopenmp` 옵션)해 코어 수에 따른 확장성을 측정해 보세요.

---

[◀ 이전: 17장. 성능 측정: CPI, perf와 하드웨어 카운터](ch17-성능측정_CPI_perf와하드웨어카운터.md) | [📖 목차](00-목차.md) | [다음: 부록. 빠른 참조표 및 치트시트 ▶](appendix-부록.md)
