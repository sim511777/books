# 부록. 레퍼런스 치트시트 및 용어 사전

[◀ 이전: 18장. 실전 프로젝트: SIMD 문자열 및 행렬 커널](ch18-실전프로젝트_SIMD문자열및행렬커널.md) | [📖 목차](00-목차.md)

---

이 부록은 실무와 학습 중 빠르게 찾아볼 수 있도록 **x86-64 vs ARM64 핵심 명령어 대조표**, **Intel vs AT&T 문법 비교**, **3대 ABI 요약표**, **리눅스 시스템 콜 번호**, **핵심 용어 사전**을 한곳에 모았습니다.

## A. x86-64 vs ARM64 핵심 명령어 치트시트

| 분류 | x86-64 (Intel / NASM) | ARM64 (AArch64 / GAS) | 설명 |
| --- | --- | --- | --- |
| 데이터 이동 | `mov dst, src` | `mov dst, src` | 레지스터/즉시값 복사 |
| 메모리 로드 | `mov rax, [rbx + 8]` | `ldr x0, [x1, #8]` | 메모리 → 레지스터 (64비트) |
| 메모리 스토어 | `mov [rbx + 8], rax` | `str x0, [x1, #8]` | 레지스터 → 메모리 (64비트) |
| 쌍 로드/스토어 | (해당 없음) | `ldp x29, x30, [sp], #16` / `stp x29, x30, [sp, #-16]!` | 2개 레지스터 동시 적재/저장 |
| 유효 주소 계산 | `lea rax, [rel sym]` | `adrp x0, sym` + `add x0, x0, :lo12:sym` | PC 상대 주소 로드 |
| 정수 연산 | `add`/`sub`/`imul` | `add`/`sub`/`mul` | 덧셈, 뺄셈, 곱셈 |
| 비트 연산 | `and`/`or`/`xor`/`not` | `and`/`orr`/`eor`/`mvn` | 논리 비트 연산 |
| 시프트 | `shl`/`shr`/`sar` | `lsl`/`lsr`/`asr` | 논리 좌/우, 산술 우 시프트 |
| 비교 | `cmp a, b` / `test a, b` | `cmp a, b` / `tst a, b` | 플래그 갱신 (결과 미저장) |
| 조건 이동 | `cmovg dst, src` | `csel dst, a, b, gt` | 분기 없는 조건 선택 |
| 무조건 분기 | `jmp label` | `b label` | 점프 |
| 조건 분기 | `je`/`jne`/`jg`/`jl` | `b.eq`/`b.ne`/`b.gt`/`b.lt` | 플래그 기반 분기 |
| 함수 호출/복귀 | `call fn` / `ret` | `bl fn` / `ret` | 링크 레지스터(`x30`)/스택 복귀 |
| 시스템 콜 | `syscall` | `svc #0` | 커널 진입 |
| zero 레지스터 | `xor eax, eax` (관용구) | `xzr` / `wzr` | 항상 0을 읽는 전용 레지스터 |

## B. Intel vs AT&T 문법 비교 (x86-64)

| 항목 | Intel 문법 (NASM, objdump `-M intel`) | AT&T 문법 (GNU `as`, GDB 기본) |
| --- | --- | --- |
| 피연산자 순서 | `목적지, 원본` (`mov eax, ebx`) | `원본, 목적지` (`movl %ebx, %eax`) |
| 레지스터 표기 | 접두사 없음 (`rax`, `eax`) | `%` 접두사 (`%rax`, `%eax`) |
| 즉시값 표기 | 접두사 없음 (`42`, `0x10`) | `$` 접두사 (`$42`, `$0x10`) |
| 크기 접미사 | 메모리 참조 시 명시 (`dword ptr [...]`) | 명령어 접미사 (`b`/`w`/`l`/`q`) |
| 메모리 주소 지정 | `[base + index*scale + disp]` | `disp(base, index, scale)` |
| 간접 점프/호출 | `call [rax]` | `call *(%rax)` |

## C. 주요 64비트 ABI 요약표

| 항목 | System V AMD64 (Linux/macOS x86-64) | Windows x64 (Win64) | AAPCS64 (Linux/macOS ARM64) |
| --- | --- | --- | --- |
| 정수 인자 레지스터 | `rdi, rsi, rdx, rcx, r8, r9` | `rcx, rdx, r8, r9` | `x0` ~ `x7` |
| 부동소수점 인자 | `xmm0` ~ `xmm7` | `xmm0` ~ `xmm3` | `v0` ~ `v7` |
| 반환값 (정수/FP) | `rax` (`rdx`) / `xmm0` (`xmm1`) | `rax` / `xmm0` | `x0` (`x1`) / `v0` (`v1`) |
| Callee-saved (보존) | `rbx, rbp, r12`–`r15` | `rbx, rbp, rdi, rsi, r12`–`r15`, `xmm6`–`xmm15` | `x19`–`x29`, `v8`–`v15`(하위 64비트) |
| 스택 정렬 (호출 시) | 16바이트 (`call` 직전 `rsp%16==0`) | 16바이트 | 16바이트 (항상 유지) |
| 특수 영역 | **Red Zone** (`rsp-128`, 리프 함수 전용) | **Shadow Space** (호출자 32바이트 확보) | 없음 (단, `x29`=FP, `x30`=LR) |
| 시스템 콜 번호 | `rax` | (Win32 API 사용) | `x8` |

## D. 자주 쓰는 리눅스 시스템 콜 번호 (x86-64 / AArch64)

| 시스템 콜 | x86-64 (`rax`) | AArch64 (`x8`) | 주요 인자 |
| --- | :---: | :---: | --- |
| `read` | `0` | `63` | `(fd, buf, count)` |
| `write` | `1` | `64` | `(fd, buf, count)` |
| `openat` | `257` | `56` | `(dirfd, pathname, flags, mode)` |
| `close` | `3` | `57` | `(fd)` |
| `mmap` | `9` | `222` | `(addr, len, prot, flags, fd, off)` |
| `munmap` | `11` | `215` | `(addr, len)` |
| `exit` | `60` | `93` | `(status)` |
| `exit_group` | `231` | `94` | `(status)` |

> [!TIP]
> ARM64 리눅스는 구형 `open`, `unlink`, `stat` 같은 레거시 시스템 콜 번호가 없으며 `openat`, `unlinkat`, `newfstatat`을 사용합니다. 시스템 헤더(`/usr/include/asm-generic/unistd.h`, `/usr/include/asm/unistd_64.h`)에서 언제든 정확한 번호를 확인할 수 있습니다.

## E. 핵심 용어 사전

- **ABI (Application Binary Interface)**: 컴파일러와 어셈블러가 만든 기계어 코드끼리 안전하게 함수를 호출하고 반환하기 위한 저수준 규약(레지스터 역할, 스택 정렬, 이름 맹글링 등).
- **ASLR (Address Space Layout Randomization)**: 실행 시마다 스택·힙·라이브러리·PIE 바이너리의 메모리 주소를 무작위로 배치하는 OS 보안 기법.
- **ELF (Executable and Linkable Format)**: 리눅스 및 유닉스 계열 OS의 표준 오브젝트/실행/공유 라이브러리 파일 포맷.
- **FMA (Fused Multiply-Add)**: `a * b + c` 연산을 중간 반올림 없이 한 명령어로 수행해 정밀도와 처리량을 모두 높이는 SIMD 명령어(x86-64 `vfmadd*`, ARM64 `fmla`/`fmadd`).
- **GOT / PLT (Global Offset Table / Procedure Linkage Table)**: 동적 링킹 환경에서 외부 라이브러리 함수의 주소를 지연 바인딩(Lazy Binding)으로 해석하고 호출하기 위한 테이블 쌍.
- **ILP (Instruction-Level Parallelism)**: CPU 파이프라인에서 서로 의존성이 없는 여러 명령어를 동시에 병렬 실행하는 능력.
- **PIE (Position-Independent Executable)**: 절대 주소 대신 상대 주소(RIP/PC 상대)를 사용해 어느 메모리 주소에 적재되어도 실행 가능한 바이너리.
- **RELRO (Relocation Read-Only)**: 동적 링커가 주소를 채운 뒤 GOT 영역을 읽기 전용으로 전환해 GOT Overwrite 공격을 방어하는 기법.
- **Relocation (재배치)**: 링커가 여러 `.o` 파일을 합치며 최종 주소가 확정된 뒤, 임시로 비워 둔 주소 필드를 실제 오프셋으로 패치하는 과정.
- **SIMD (Single Instruction, Multiple Data)**: 하나의 명령어로 여러 개의 데이터(예: 8개의 FP32, 32개의 바이트)를 동시에 처리하는 벡터 연산 방식(SSE2, AVX2, NEON).
- **TCO (Tail Call Optimization)**: 함수의 마지막 호출이 반환값 그대로 전달될 때 `call` + `ret` 대신 `jmp`/`b`로 대체해 스택 프레임을 재사용하는 최적화.

## F. 추천 학습 자료

- **Intel® 64 and IA-32 Architectures Software Developer’s Manual (SDM)**: x86-64 명령어 및 아키텍처의 공식 1차 문서.
- **Arm® Architecture Reference Manual for A-profile Architecture**: ARM64(AArch64) 공식 아키텍처 레퍼런스.
- **System V ABI AMD64 Supplement & AAPCS64 Specification**: 함수 호출 규약의 정확한 공식 명세.
- **Compiler Explorer (godbolt.org)**: C/C++/Rust 코드가 GCC/Clang 최적화 옵션에 따라 어떤 어셈블리로 변환되는지 실시간으로 비교할 수 있는 필수 웹 도구.
- **uops.info / Agner Fog’s Optimization Manuals**: x86-64 명령어별 지연(latency), 처리량(throughput), 마이크로아키텍처 최적화 실무 가이드.

---

[◀ 이전: 18장. 실전 프로젝트: SIMD 문자열 및 행렬 커널](ch18-실전프로젝트_SIMD문자열및행렬커널.md) | [📖 목차](00-목차.md)
