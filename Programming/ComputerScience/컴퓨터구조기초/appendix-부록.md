# 부록. 빠른 참조표 및 치트시트

[◀ 이전: 18장. 실전 미니 CPU 시뮬레이터와 최적화 프로젝트](ch18-실전미니CPU시뮬레이터와최적화프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실전에서 어셈블리 코드를 읽거나 성능을 분석할 때 빠르게 찾아볼 수 있도록 **x86-64 / ARM64 레지스터 규약**, **핵심 명령어 치트시트**, **하드웨어 지연 시간(Latency) 표**, 그리고 **자주 묻는 문제 해결 가이드**를 정리한 빠른 참조 문서입니다.

---

## A.1 x86-64 레지스터 표 (System V AMD64 ABI)

| 64비트 | 하위 32비트 | 하위 16비트 | 하위 8비트 | 주요 용도 | 보존 규칙 |
| --- | --- | --- | --- | --- | --- |
| `rax` | `eax` | `ax` | `al` | **반환값**, 시스템 콜 번호 | Caller-saved |
| `rbx` | `ebx` | `bx` | `bl` | 범용 레지스터 | **Callee-saved** |
| `rcx` | `ecx` | `cx` | `cl` | 4번째 인자, 시프트 카운트 | Caller-saved |
| `rdx` | `edx` | `dx` | `dl` | 3번째 인자, 상위 반환값/곱셈·나눗셈 | Caller-saved |
| `rsi` | `esi` | `si` | `sil` | 2번째 인자, 문자열 소스 인덱스 | Caller-saved |
| `rdi` | `edi` | `di` | `dil` | 1번째 인자, 문자열 목적지 인덱스 | Caller-saved |
| `rbp` | `ebp` | `bp` | `bpl` | 프레임 포인터(선택) | **Callee-saved** |
| `rsp` | `esp` | `sp` | `spl` | **스택 포인터** (호출 시 16B 정렬) | **Callee-saved** |
| `r8`~`r9` | `r8d`~`r9d` | `r8w`~`r9w` | `r8b`~`r9b` | 5번째·6번째 정수 인자 | Caller-saved |
| `r10`~`r11` | `r10d`~`r11d` | `r10w`~`r11w` | `r10b`~`r11b` | 임시 레지스터 (`syscall`에서 `r11` 사용) | Caller-saved |
| `r12`~`r15` | `r12d`~`r15d` | `r12w`~`r15w` | `r12b`~`r15b` | 범용 레지스터 | **Callee-saved** |
| `xmm0`~`xmm7` | - | - | - | 부동소수점/SIMD 1~8번째 인자, 반환(`xmm0`) | Caller-saved |
| `rip` | `eip` | - | - | 명령어 포인터 (직접 수정 불가) | - |

> **참고**: Windows x64 ABI에서는 정수 인자가 `rcx, rdx, r8, r9` 순서로 전달되며 32바이트 섀도우 스페이스(Shadow Space)가 필요합니다.

---

## A.2 ARM64 (AArch64) 레지스터 표 (AAPCS64)

| 64비트 | 하위 32비트 | 주요 용도 | 보존 규칙 |
| --- | --- | --- | --- |
| `x0` | `w0` | 1번째 인자, **반환값** | Caller-saved |
| `x1`~`x7` | `w1`~`w7` | 2번째~8번째 정수 인자 | Caller-saved |
| `x8` | `w8` | 간접 결과 위치, Linux 시스템 콜 번호 | Caller-saved |
| `x9`~`x15` | `w9`~`w15` | 임시(Scratch) 레지스터 | Caller-saved |
| `x16`~`x17` | `w16`~`w17` | 프로시저 내 호출 스크래치 (`ip0`, `ip1`) | Caller-saved |
| `x18` | `w18` | 플랫폼 레지스터 (OS 예약 가능, 사용 주의) | 플랫폼 의존 |
| `x19`~`x28` | `w19`~`w28` | 범용 레지스터 | **Callee-saved** |
| `x29` (`fp`) | `w29` | 프레임 포인터 | **Callee-saved** |
| `x30` (`lr`) | `w30` | **링크 레지스터** (복귀 주소 저장) | **Callee-saved** |
| `sp` | `wsp` | **스택 포인터** (항상 16B 정렬 필수) | **Callee-saved** |
| `xzr` | `wzr` | 영(Zero) 레지스터 (항상 0, 쓰기 무시) | - |
| `v0`~`v7` | `s0`~`s7` / `d0`~`d7` | 부동소수점/NEON 인자 및 반환값(`v0`) | Caller-saved |
| `v8`~`v15` | `d8`~`d15` | 하위 64비트만 보존 | **하위 64비트 Callee-saved** |

---

## A.3 핵심 명령어 치트시트 (x86-64 Intel 문법 vs ARM64)

| 분류 | 기능 | x86-64 (Intel) | ARM64 (AArch64) |
| --- | --- | --- | --- |
| **데이터 이동** | 레지스터 복사 | `mov rax, rbx` | `mov x0, x1` |
| | 메모리 읽기 | `mov rax, [rdi + 8]` | `ldr x0, [x1, #8]` |
| | 메모리 쓰기 | `mov [rdi + 8], rax` | `str x0, [x1, #8]` |
| | 주소 계산 | `lea rax, [rdi + rsi*4]` | `add x0, x1, x2, lsl #2` |
| **산술·논리** | 덧셈 | `add rax, rbx` | `add x0, x1, x2` |
| | 뺄셈 | `sub rax, rbx` | `sub x0, x1, x2` |
| | 곱셈 | `imul rax, rbx` | `mul x0, x1, x2` |
| | 비트 AND/OR/XOR | `and` / `or` / `xor` | `and` / `orr` / `eor` |
| | 시프트 | `shl rax, 3` / `shr rax, 3` | `lsl x0, x1, #3` / `lsr` |
| **비교·분기** | 비교 | `cmp rax, rbx` | `cmp x0, x1` |
| | 무조건 점프 | `jmp label` | `b label` |
| | 조건 분기 | `je`, `jne`, `jg`, `jl` | `b.eq`, `b.ne`, `b.gt`, `b.lt` |
| | 조건부 선택 | `cmove rax, rbx` | `csel x0, x1, x2, eq` |
| **함수 호출** | 호출 / 복귀 | `call fn` / `ret` | `bl fn` / `ret` |
| | 스택 푸시 / 팝 | `push rbp` / `pop rbp` | `stp x29, x30, [sp, #-16]!` / `ldp` |
| **동기화** | 전체 배리어 | `mfence` | `dmb ish` |
| | 원자적 교환·비교 | `lock cmpxchg [rdi], rsi` | `casal x0, x1, [x2]` (LSE) |

---

## A.4 사람이 알아야 할 지연 시간(Latency) 근사치

현대 데스크톱/서버 CPU(3~4 GHz, DDR4/DDR5, NVMe SSD 기준)에서의 대략적인 규모입니다.

| 연산 / 계층 | 지연 시간 | 비고 (상대 비교) |
| --- | ---: | --- |
| 레지스터 / ALU 단순 연산 | ~0.3 ns (1 cycle) | 기준점 |
| L1 캐시 참조 | ~1 ns (3~5 cycles) | 매우 빠름 |
| 분기 예측 실패 페널티 | ~5 ns (15~20 cycles) | 파이프라인 플러시 |
| L2 캐시 참조 | ~3~5 ns (12~16 cycles) | 코어 전용 캐시 |
| L3 (LLC) 캐시 참조 | ~12~20 ns (40~60 cycles) | 코어 간 공유 캐시 |
| 뮤텍스 락/언락 (비경합) | ~15~25 ns | 원자적 연산 포함 |
| 메인 메모리 (DRAM) 참조 | ~60~100 ns (200+ cycles) | L1의 약 60~100배 |
| 다른 NUMA 노드 DRAM 참조 | ~120~200 ns | 인터커넥트 경유 |
| NVMe SSD 4KB 랜덤 읽기 | ~50~150 µs | DRAM의 약 1,000배 |
| 동일 데이터센터 네트워크 RTT | ~0.2~0.5 ms | - |
| HDD 4KB 랜덤 탐색 | ~5~10 ms | DRAM의 약 100,000배 |

---

## A.5 자주 겪는 문제 해결(Troubleshooting) 가이드

| 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `perf stat`에서 `Access to performance monitoring and observability operations is limited` | 커널 `perf_event_paranoid` 제한 | 개발 환경에서 `sudo sysctl -w kernel.perf_event_paranoid=1` 실행 |
| 어셈블리 `call` 직후 세그멘테이션 폴트(SIGSEGV) | `rsp`/`sp` 16바이트 정렬 위반 | 함수 진입 시 `rsp`가 `16n + 8`(x86-64)인지 확인하고 `sub rsp, 8` 등으로 정렬 맞춤 |
| 멀티스레드 코드가 x86-64에선 정상, ARM64에선 간헐적 오류 | 메모리 모델 차이(TSO vs Weak) | 일반 변수 플래그 대신 C11/C++11 `atomic`과 `acquire`/`release` 사용 |
| `gcc -O2` 벤치마크가 `0.000 s`로 출력됨 | 죽은 코드 제거(DCE) | 최종 결과를 `printf`로 출력하거나 `volatile` 변수에 저장 |
| `objdump` 결과가 AT&T 문법으로 나옴 | 기본 문법 설정 | `objdump -d -M intel ./bin` 옵션 추가 |

---

## A.6 추천 학습 자료

- **공식 매뉴얼**
  - *Intel 64 and IA-32 Architectures Software Developer's Manual* (Vol. 1~3)
  - *Arm Architecture Reference Manual for A-profile architecture* (ARMv8/v9)
- **고전 및 입문서**
  - Randal E. Bryant & David R. O'Hallaron, *Computer Systems: A Programmer's Perspective (CS:APP)*
  - David A. Patterson & John L. Hennessy, *Computer Organization and Design* (RISC-V / ARM Edition)
- **성능 분석 및 실전 도구**
  - Brendan Gregg, *Systems Performance* (Linux `perf`, Flame Graph)
  - **Compiler Explorer (godbolt.org)**: C/C++/Rust 코드가 x86-64 및 ARM64 어셈블리로 어떻게 번역되는지 실시간 비교

---

[◀ 이전: 18장. 실전 미니 CPU 시뮬레이터와 최적화 프로젝트](ch18-실전미니CPU시뮬레이터와최적화프로젝트.md) | [📖 목차](00-목차.md)
