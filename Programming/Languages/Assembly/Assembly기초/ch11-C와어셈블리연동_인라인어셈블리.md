# 11장. C와 어셈블리 연동 및 인라인 어셈블리

[◀ 이전: 10장. 리눅스 시스템 콜과 입출력](ch10-리눅스시스템콜과입출력.md) | [📖 목차](00-목차.md) | [다음: 12장. 부동소수점과 SIMD (SSE / AVX) 기초 ▶](ch12-부동소수점과SIMD_SSE_AVX기초.md)

---

실무에서 프로그램 전체를 어셈블리로 작성하는 경우는 드뭅니다. 대신 대부분은 C/C++/Rust로 전체 구조를 잡고, 성능이 극단적으로 중요하거나 특수 CPU 명령어(`rdtsc`, `cpuid`, 원자적 명령어)가 필요한 핵심 루프만 어셈블리로 작성해 연동합니다.

이 장에서는 NASM 목적 파일(`.o`)을 `gcc`/`clang`으로 링크하는 방법, 어셈블리에서 `printf`/`malloc` 같은 libc 함수를 안전하게 호출하는 규칙, 현대 리눅스 기본값인 PIE와 PLT/GOT(`wrt ..plt`), GCC/Clang 확장 인라인 어셈블리, 그리고 `-S -O2`로 컴파일러 출력을 읽고 분석하는 법을 정리합니다.

---

## 11.1 NASM 목적 파일(`.o`)과 C 코드 링크하기

기본 빌드 파이프라인은 매우 단순합니다.

```bash
nasm -f elf64 fast_ops.asm -o fast_ops.o
gcc -Wall -O2 main.c fast_ops.o -o app
# clang도 동일: clang -Wall -O2 main.c fast_ops.o -o app
```

현대 리눅스 링커(`ld` / `lld`)는 보안을 위해 **비실행 스택(Non-executable stack)** 을 기본으로 요구합니다. NASM 파일 하단에 다음 섹션 선언을 추가하지 않으면 `missing .note.GNU-stack section implies executable stack` 경고가 출력됩니다.

```nasm
section .note.GNU-stack noalloc noexec nowrite progbits
```

C에서 어셈블리 함수를 호출할 때는 `extern`으로 선언하고 System V AMD64 ABI를 따르면 됩니다. 반대로 C++에서 어셈블리 함수를 호출할 때는 네임 맹글링(Name Mangling)을 끄기 위해 `extern "C"`로 감싸야 합니다.

---

## 11.2 어셈블리에서 libc(`printf`, `malloc`) 호출하기

libc 함수를 쓰려면 `_start` 대신 **`main`** 을 전역 심볼로 정의해 C 런타임(CRT)이 먼저 초기화되도록 해야 합니다. 이때 반드시 지켜야 할 세 가지 규칙이 있습니다.

1. **16바이트 스택 정렬**: `main` 진입 직후에는 복귀 주소(8바이트)가 push되어 있으므로 `rsp % 16 == 8`입니다. `call printf` 전에는 반드시 `push rbp` 또는 `sub rsp, 8`로 **`rsp % 16 == 0`** 을 맞춰야 합니다. (어긋나면 glibc 내부의 `movaps`에서 즉시 `SIGSEGV`가 발생합니다.)
2. **가변 인자 함수의 `al` 설정**: `printf`처럼 가변 인자(`...`)를 받는 함수를 호출할 때는 **벡터/부동소수점 인자 레지스터(`xmm0`~`xmm7`) 사용 개수**를 `al`(`eax`)에 넣어야 합니다. 정수만 출력한다면 `xor eax, eax`입니다.
3. **PIE 호환 호출**: 외부 libc 함수는 `call printf wrt ..plt`로 호출합니다.

```nasm
; call_libc.asm - NASM에서 malloc, printf, free 호출하기
default rel

extern printf
extern malloc
extern free

section .rodata
    fmt db "Allocated array: [%lld, %lld, %lld]", 10, 0
    err_msg db "malloc failed", 10, 0

section .text
    global main

main:
    push rbp                    ; 16바이트 스택 정렬 (rsp % 16 == 0)
    mov rbp, rsp

    ; ptr = malloc(24)  (int64_t 3개)
    mov edi, 24
    call malloc wrt ..plt
    test rax, rax
    jz .alloc_fail

    mov rbx, rax                ; callee-saved rbx에 포인터 보존
    mov qword [rbx + 0], 100
    mov qword [rbx + 8], 200
    mov qword [rbx + 16], 300

    ; printf(fmt, ptr[0], ptr[1], ptr[2])
    lea rdi, [rel fmt]
    mov rsi, [rbx + 0]
    mov rdx, [rbx + 8]
    mov rcx, [rbx + 16]
    xor eax, eax                ; XMM 인자 0개 사용
    call printf wrt ..plt

    ; free(ptr)
    mov rdi, rbx
    call free wrt ..plt

    xor eax, eax                ; return 0
    pop rbp
    ret

.alloc_fail:
    lea rdi, [rel err_msg]
    xor eax, eax
    call printf wrt ..plt
    mov eax, 1
    pop rbp
    ret

section .note.GNU-stack noalloc noexec nowrite progbits
```

```bash
nasm -f elf64 call_libc.asm -o call_libc.o
gcc call_libc.o -o call_libc
./call_libc
```

```text
Allocated array: [100, 200, 300]
```

> [!TIP]
> 위 예제에서 `rbx`는 callee-saved 레지스터입니다. 만약 `call_libc.asm`이 C 함수에서 호출되는 라이브러리 함수라면 수정 전에 `push rbx`로 저장하고 반환 전에 `pop rbx`로 복구해야 합니다(물론 스택 정렬도 함께 맞춰야 합니다).

---

## 11.3 PIE와 PLT/GOT (`wrt ..plt`)

현대 리눅스 배포판의 `gcc`/`clang`은 기본적으로 `-pie -fPIE` 옵션으로 빌드합니다. 공유 라이브러리(`libc.so.6`)와 실행 파일의 로드 주소가 매번 바뀌므로, 어셈블리 코드도 위치 독립적으로 동작해야 합니다.

- **GOT (Global Offset Table)**: 외부 함수·전역 변수의 **실제 런타임 주소**가 채워지는 데이터 테이블입니다.
- **PLT (Procedure Linkage Table)**: 외부 함수로 점프하는 작은 스텁 코드입니다. 코드 영역에 `call printf wrt ..plt`를 쓰면 실행 시 PLT가 GOT에서 실제 `printf` 주소를 읽어 간접 점프합니다.

```mermaid
flowchart LR
    A["call printf wrt ..plt"] --> B["PLT 스텁<br/>jmp [rel printf@GOT]"]
    B --> C["GOT 슬롯<br/>런타임 실제 주소"]
    C --> D["libc.so.6 :: printf()"]
```

정리하면 NASM에서 PIE 안전한 코드를 작성하는 공식은 두 줄입니다.
1. 파일 최상단에 `default rel` 선언 (모든 메모리 심볼을 RIP 상대 주소로 변환)
2. 외부 함수 호출에 `wrt ..plt` 붙이기 (`call printf wrt ..plt`)

---

## 11.4 GCC / Clang 확장 인라인 어셈블리

별도 `.asm` 파일을 만들지 않고 C 함수 안에 짧은 어셈블리를 직접 넣을 때 **확장 인라인 어셈블리(Extended Inline Assembly)** 를 사용합니다.

```c
asm volatile (
    "어셈블리 템플릿"
    : 출력 피연산자 리스트      // "=r"(var), "+r"(var) ...
    : 입력 피연산자 리스트      // "r"(var), "m"(var), "i"(CONST) ...
    : 클로버(clobber) 리스트    // "cc", "memory", "rcx" ...
);
```

> [!NOTE]
> GCC/Clang의 인라인 어셈블리는 기본적으로 **AT&T 문법**(`%` 레지스터 접두어, `src, dst` 순서)을 사용합니다. 본 책의 다른 장은 NASM Intel 문법이지만, 컴파일러 플래그(`-masm=intel`) 없이도 어디서나 빌드되는 이식성을 위해 아래 예제에서는 표준 AT&T 문법으로 표기합니다.

### 주요 제약 조건(Constraints)

| 제약 조건 | 의미 |
| :--- | :--- |
| `"=r"` | 쓰기 전용 범용 레지스터 (출력) |
| `"+r"` | 읽기·쓰기 겸용 범용 레지스터 |
| `"=&r"` | **Earlyclobber**: 모든 입력을 읽기 전에 먼저 덮어쓰는 출력 레지스터 |
| `"r"` | 아무 범용 레지스터 (입력) |
| `"m"` | 메모리 피연산자 |
| `"i"` | 컴파일 타임 상수 정수 |
| `"=a"`, `"=d"` | `rax`/`eax`, `rdx`/`edx` 고정 출력 |
| `"cc"` | 클로버: 조건 플래그(`RFLAGS`) 변경 |
| `"memory"` | 클로버: 메모리 읽기/쓰기 부수효과 (컴파일러 재배치 방지 장벽) |

### 실전 예제 1: `rdtsc`로 CPU 타임스탬프 카운터 읽기

```c
#include <stdint.h>
#include <stdio.h>

static inline uint64_t read_tsc(void) {
    uint32_t lo, hi;
    asm volatile (
        "rdtsc"
        : "=a"(lo), "=d"(hi)   // eax -> lo, edx -> hi
    );
    return ((uint64_t)hi << 32) | lo;
}

int main(void) {
    uint64_t t0 = read_tsc();
    volatile uint64_t sum = 0;
    for (int i = 0; i < 100000; i++) sum += i;
    uint64_t t1 = read_tsc();
    printf("elapsed cycles = %llu\n", (unsigned long long)(t1 - t0));
    return 0;
}
```

`volatile`을 붙인 덕분에 컴파일러가 `read_tsc()` 호출을 삭제하거나 루프 밖으로 끌어올리지 않습니다.

### 실전 예제 2: 원자적 덧셈 (`lock xadd`)

```c
static inline int atomic_fetch_add(int *ptr, int val) {
    asm volatile (
        "lock xaddl %0, %1"
        : "+r"(val), "+m"(*ptr) // %0 = val(반환값으로 이전 값 수령), %1 = *ptr
        :
        : "cc", "memory"
    );
    return val;
}
```

실무에서는 이 패턴 대신 C11 `<stdatomic.h>`의 `atomic_fetch_add`를 쓰는 것이 이식성과 가독성 면에서 훨씬 낫지만, 내부에서 컴파일러가 생성하는 명령어가 바로 `lock xadd`입니다.

---

## 11.5 `-S -O2`로 컴파일러 출력 분석하기

손으로 어셈블리를 짜기 전에 먼저 컴파일러가 어떤 코드를 생성하는지 확인하는 습관은 실력을 가장 빠르게 키워 줍니다.

```bash
gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables -fno-ident example.c -o example.s
```

옵션 설명:
- `-O2`: 실제 배포 수준의 최적화 적용
- `-S`: 링크하지 않고 어셈블리 텍스트(`.s`) 출력
- `-masm=intel`: 익숙한 Intel 문법으로 보기
- `-fno-asynchronous-unwind-tables -fno-ident`: 디버그/메타데이터 잡음 제거

예를 들어 다음 C 함수를 컴파일해 보면:

```c
int scale10(int x) { return x * 10 + 7; }
```

`-O2` 출력은 `imul`을 전혀 쓰지 않고 8장에서 배운 `lea` 트릭으로 바꿉니다.

```nasm
scale10:
    lea eax, [rdi + rdi*4]      ; x * 5
    lea eax, [7 + rax*2]        ; x * 10 + 7
    ret
```

웹에서는 [Compiler Explorer (godbolt.org)](https://godbolt.org)를 사용하면 GCC/Clang 버전별 출력과 최적화 플래그 차이를 실시간으로 비교할 수 있습니다.

---

## 11.6 자주 하는 실수 (Pitfalls)

1. **`.note.GNU-stack` 섹션 누락**: 최신 링커에서 실행 가능 스택 경고가 뜨며 보안 정책에 어긋납니다.
2. **스택 16바이트 정렬 깨짐**: `call printf` 전 `rsp % 16 != 0`이면 glibc 내부 SSE 명령어에서 크래시합니다.
3. **`printf` 호출 전 `xor eax, eax` 누락**: 이전 `eax`에 9 이상 값이 남아 있으면 가변 인자 처리 루틴이 엉뚱한 동작을 합니다.
4. **PIE 빌드에서 `wrt ..plt` 또는 `default rel` 누락**: 재배치 오류(`R_X86_64_PC32`/`R_X86_64_32`)로 링크가 실패합니다.
5. **인라인 어셈블리 클로버 누락**: 플래그를 바꾸는데 `"cc"`를 빼거나, 메모리를 읽고 쓰는데 `"memory"`를 빼면 `-O2`/`-O3`에서 컴파일러가 명령어를 잘못 재배치해 버그가 발생합니다.

---

## 요약

- NASM은 `nasm -f elf64`로 목적 파일을 만들고 `gcc`/`clang`으로 C 코드와 링크하며, `section .note.GNU-stack noalloc noexec nowrite progbits`를 포함해야 합니다.
- libc 호출 시에는 16바이트 스택 정렬(`rsp % 16 == 0`), 가변 인자 `al` 설정, `default rel`, `wrt ..plt`가 필수입니다.
- GCC/Clang 확장 인라인 어셈블리는 `asm volatile (템플릿 : 출력 : 입력 : 클로버)` 형식으로 컴파일러에 레지스터·메모리 의존성을 정확히 알려 줘야 합니다.
- `gcc -O2 -S -masm=intel`은 컴파일러의 최적화 기법(강도 감소, 인라이닝, `lea` 활용)을 학습하는 가장 좋은 도구입니다.

## 연습문제

1. C에서 `extern uint64_t dot_u64(const uint64_t *a, const uint64_t *b, size_t n);`으로 선언하고 NASM으로 내적 함수를 구현해 링크·테스트하세요.
2. `call_libc.asm`을 수정해 `double` 값(`xmm0 = 3.14159`)과 정수를 함께 출력하는 `printf` 호출을 작성하세요. (`al = 1` 설정을 잊지 마세요!)
3. 확장 인라인 어셈블리로 `cpuid` 명령어를 호출해 CPU 벤더 문자열(예: `"GenuineIntel"` 또는 `"AuthenticAMD"`) 12바이트를 출력하는 C 프로그램을 작성하세요.
4. 간단한 루프 함수(`for (int i = 0; i < n; i++) sum += a[i];`)를 `-O0`와 `-O2`로 각각 `-S -masm=intel` 컴파일하여 명령어 수와 레지스터 사용 차이를 비교해 보세요.

---

[◀ 이전: 10장. 리눅스 시스템 콜과 입출력](ch10-리눅스시스템콜과입출력.md) | [📖 목차](00-목차.md) | [다음: 12장. 부동소수점과 SIMD (SSE / AVX) 기초 ▶](ch12-부동소수점과SIMD_SSE_AVX기초.md)
