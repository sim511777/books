# 15장. ARM64 시스템콜, C 연동과 NEON 기초

[◀ 이전: 14장. ARM64 명령어, 분기, 함수 호출과 AAPCS64](ch14-ARM64명령어_분기_함수호출과AAPCS64.md) | [📖 목차](00-목차.md) | [다음: 16장. ELF 바이너리 구조, 링커와 재배치](ch16-ELF바이너리구조_링커와재배치.md)

---

Part 4의 마지막 장에서는 ARM64(AArch64) 프로그램을 실제 운영체제 위에서 실행하고 최적화하는 핵심 기술을 다룹니다. 먼저 Linux AArch64의 `svc #0` 시스템콜과 macOS ARM64 ABI의 주요 차이점을 정리하고, C와 어셈블리 `.s` 파일을 링크해 QEMU로 크로스 테스트하는 워크플로를 익힙니다. 이어서 ARM64의 강력한 SIMD 엔진인 **NEON(Advanced SIMD)**을 이용해 벡터 덧셈과 내적 함수를 구현해 봅니다.

---

## 15.1 Linux AArch64 시스템콜 (`svc #0`)

Linux AArch64에서는 `syscall` 대신 **`svc #0`**(Supervisor Call) 명령어로 커널을 호출합니다.

| 항목 | Linux x86-64 | Linux AArch64 |
| :--- | :--- | :--- |
| 호출 명령어 | `syscall` | `svc #0` |
| 시스템콜 번호 레지스터 | `RAX` | **`X8`** |
| 인자 레지스터 (1~6번) | `RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9` | **`X0`, `X1`, `X2`, `X3`, `X4`, `X5`** |
| 반환값 (음수는 `-errno`) | `RAX` | **`X0`** |
| `read` 번호 | `0` | **`63`** |
| `write` 번호 | `1` | **`64`** |
| `openat` 번호 | `257` | **`56`** (`open`은 없음!) |
| `exit` 번호 | `60` | **`93`** |

> [!NOTE]
> Linux AArch64는 레거시 `open`, `unlink`, `stat` 같은 오래된 시스템콜 번호를 아예 제거했습니다. 파일을 열 때는 반드시 `openat(AT_FDCWD=-100, path, flags, mode)`(번호 `56`)를 사용해야 합니다.

### 실전 예제 1: libc 없는 순수 AArch64 "Hello, ARM64!"

**`hello_arm64.s`**

```asm
.section .rodata
msg:
    .ascii "Hello, ARM64!\n"
.equ msg_len, . - msg

.text
.globl _start
_start:
    // write(fd=1, buf=msg, count=msg_len)
    mov  x8, #64            // SYS_write
    mov  x0, #1             // stdout
    adrp x1, msg
    add  x1, x1, :lo12:msg
    mov  x2, #msg_len
    svc  #0

    // exit(status=0)
    mov  x8, #93            // SYS_exit
    mov  x0, #0
    svc  #0
```

정적 바이너리로 어셈블·링크한 뒤 QEMU로 실행합니다.

```bash
aarch64-linux-gnu-as hello_arm64.s -o hello_arm64.o
aarch64-linux-gnu-ld hello_arm64.o -o hello_arm64
qemu-aarch64 ./hello_arm64
```

```text
Hello, ARM64!
```

libc를 링크하지 않으므로 `qemu-aarch64`에 `-L` sysroot 옵션조차 필요 없습니다.

---

## 15.2 macOS ARM64(Apple Silicon) ABI 간략 비교

Apple Silicon Mac에서 ARM64 어셈블리를 작성할 때는 Linux와 몇 가지 중요한 차이가 있습니다.

| 항목 | Linux AArch64 | macOS ARM64 (Darwin) |
| :--- | :--- | :--- |
| C 심볼 이름 | `main`, `my_func` | 앞에 밑줄 추가: **`_main`**, **`_my_func`** |
| 시스템콜 번호 레지스터 | `X8` | **`X16`** (`write`=4, `exit`=1) |
| 시스템콜 명령어 | `svc #0` | **`svc #0x80`** (에러 시 `C` 플래그 세팅) |
| `X18` 레지스터 | 일반적 사용 지양 | **OS 예약 (절대 사용 금지)** |
| 페이지/재배치 문법 | `adrp x0, sym` + `:lo12:sym` | `adrp x0, _sym@PAGE` + `_sym@PAGEOFF` |
| 가변 인자(`printf` 등) | 인자 레지스터(`X0–X7`) 사용 | **모든 가변 인자를 스택으로 전달** |

또한 Apple은 직접 `svc #0x80` 시스템콜 번호에 의존하는 것을 공식적으로 권장하지 않으며, 안정성을 위해 항상 `libSystem`(C 표준 라이브러리) 함수를 호출하는 방식을 권장합니다.

---

## 15.3 C와 AArch64 어셈블리 연동 및 QEMU 크로스 테스트

x86-64 PC(Linux 또는 WSL2)에서 AArch64 어셈블리를 개발·디버깅할 때는 `aarch64-linux-gnu-gcc`와 `qemu-aarch64`, `gdb-multiarch` 조합이 편리합니다.

```bash
# 1) 우분투/데비안 기준 크로스 툴체인 설치
sudo apt install gcc-aarch64-linux-gnu qemu-user gdb-multiarch

# 2) C + AArch64 어셈블리 컴파일 (디버그 심볼 포함)
aarch64-linux-gnu-gcc -g -O2 main.c my_asm.s -o app

# 3) 일반 실행
qemu-aarch64 -L /usr/aarch64-linux-gnu ./app

# 4) GDB 원격 디버깅 (터미널 1: QEMU GDB 서버 대기)
qemu-aarch64 -g 1234 -L /usr/aarch64-linux-gnu ./app

# (터미널 2: gdb-multiarch로 접속)
gdb-multiarch -ex "target remote :1234" ./app
```

---

## 15.4 NEON(Advanced SIMD) 기초

**NEON**은 AArch64에 기본 내장된(선택 확장이 아닌 필수!) 128비트 SIMD 엔진입니다. x86-64의 SSE와 달리 **32개의 128비트 레지스터(`V0–V31`)**를 제공합니다.

```text
V0 (128비트 NEON 레지스터)
+---------+---------+---------+---------+
|  s[3]   |  s[2]   |  s[1]   |  s[0]   |   v0.4s  (4 x 32-bit float/int)
+---------+---------+---------+---------+
|       d[1]        |       d[0]        |   v0.2d  (2 x 64-bit double/int)
+-------------------+-------------------+
| b15 ...                              b0 | v0.16b (16 x 8-bit byte)
+---------------------------------------+
```

NEON 명령어는 레지스터 뒤에 **레인 구성(arrangement)**을 붙이는 직관적인 문법을 사용합니다.

| 명령어 예시 | 동작 |
| :--- | :--- |
| `ld1 {v0.4s}, [x0], #16` | `[x0]`에서 `float` 4개 로드 후 `x0 += 16` (포스트인덱스) |
| `st1 {v0.4s}, [x2], #16` | `v0`의 `float` 4개를 `[x2]`에 저장 후 `x2 += 16` |
| `fadd v0.4s, v1.4s, v2.4s` | `float` 4개 동시 덧셈 |
| `fmla v0.4s, v1.4s, v2.4s` | `v0 += v1 * v2` (`float` 4개 동시 FMA!) |
| `movi v0.4s, #0` | `v0`의 모든 비트를 0으로 초기화 |
| `faddp v0.4s, v0.4s, v0.4s` | 인접한 쌍끼리 수평 덧셈(pairwise add) |

> [!TIP]
> x86-64에서는 SSE/AVX/FMA 지원 여부를 걱정해야 했지만, ARMv8-A AArch64 환경에서는 NEON(과 `fmla`)을 **별도 CPU 플래그 없이 언제나 사용 가능**합니다. 또한 `v8–v15`의 하위 64비트는 AAPCS64에서 피호출자 보존 영역이므로, 임시 벡터 레지스터는 `v0–v7`과 `v16–v31`을 먼저 쓰면 스택 저장이 필요 없습니다.

---

## 15.5 실전 예제 2: NEON 벡터 덧셈과 내적

12장의 x86-64 SSE/AVX2 예제를 그대로 AArch64 NEON으로 옮겨 보겠습니다. `ld1`/`st1`의 포스트인덱스 기능 덕분에 루프가 놀랍도록 간결합니다.

**`neon_ops.s`**

```asm
.text
.globl vec_add_neon
.type vec_add_neon, %function

// void vec_add_neon(const float *a, const float *b, float *out, size_t n)
// x0 = a, x1 = b, x2 = out, x3 = n
vec_add_neon:
    lsr  x4, x3, #2         // vec_iters = n / 4
    and  x3, x3, #3         // tail = n % 4
    cbz  x4, .Ladd_tail

.Ladd_vec:
    ld1  {v0.4s}, [x0], #16 // a[i..i+3] 로드 및 x0 += 16
    ld1  {v1.4s}, [x1], #16 // b[i..i+3] 로드 및 x1 += 16
    fadd v2.4s, v0.4s, v1.4s
    st1  {v2.4s}, [x2], #16 // out[i..i+3] 저장 및 x2 += 16
    subs x4, x4, #1
    b.ne .Ladd_vec

.Ladd_tail:
    cbz  x3, .Ladd_done

.Ladd_scalar:
    ldr  s0, [x0], #4
    ldr  s1, [x1], #4
    fadd s2, s0, s1
    str  s2, [x2], #4
    subs x3, x3, #1
    b.ne .Ladd_scalar

.Ladd_done:
    ret
.size vec_add_neon, .-vec_add_neon


.globl dot_product_neon
.type dot_product_neon, %function

// float dot_product_neon(const float *a, const float *b, size_t n)
// x0 = a, x1 = b, x2 = n, 반환값: s0 (v0의 최하위 float)
dot_product_neon:
    movi v0.4s, #0          // 누적 벡터 acc = {0, 0, 0, 0}
    lsr  x3, x2, #2         // vec_iters = n / 4
    and  x2, x2, #3         // tail = n % 4
    cbz  x3, .Ldot_reduce

.Ldot_vec:
    ld1  {v1.4s}, [x0], #16
    ld1  {v2.4s}, [x1], #16
    fmla v0.4s, v1.4s, v2.4s // acc += a[i..i+3] * b[i..i+3]
    subs x3, x3, #1
    b.ne .Ldot_vec

.Ldot_reduce:
    // 4개 레인 -> 2개 -> 1개 수평 합산
    faddp v0.4s, v0.4s, v0.4s
    faddp s0, v0.2s         // s0 = v0.s[0] + v0.s[1]

    cbz  x2, .Ldot_done

.Ldot_scalar:
    ldr  s1, [x0], #4
    ldr  s2, [x1], #4
    fmadd s0, s1, s2, s0    // s0 += a[i] * b[i] (스칼라 FMA)
    subs x2, x2, #1
    b.ne .Ldot_scalar

.Ldot_done:
    ret
.size dot_product_neon, .-dot_product_neon
```

**`main_neon.c`**

```c
#include <stdio.h>
#include <stddef.h>

extern void vec_add_neon(const float *a, const float *b, float *out, size_t n);
extern float dot_product_neon(const float *a, const float *b, size_t n);

int main(void) {
    float a[10], b[10], out[10];
    for (int i = 0; i < 10; ++i) {
        a[i] = (float)(i + 1);
        b[i] = 2.0f;
    }

    vec_add_neon(a, b, out, 10);
    float dot = dot_product_neon(a, b, 10);

    printf("out[0]=%.1f, out[9]=%.1f\n", out[0], out[9]);
    printf("dot=%.1f\n", dot);
    return 0;
}
```

크로스 빌드 및 QEMU 실행 결과:

```bash
aarch64-linux-gnu-gcc -O2 main_neon.c neon_ops.s -o neon_demo
qemu-aarch64 -L /usr/aarch64-linux-gnu ./neon_demo
```

```text
out[0]=3.0, out[9]=12.0
dot=110.0
```

---

## 15.6 자주 하는 실수와 모범 사례

1. **Linux AArch64에서 x86-64 syscall 번호 재사용**: `write`는 `1`이 아니라 `64`, `exit`는 `60`이 아니라 `93`입니다. 항상 `<asm-generic/unistd.h>`의 번호를 확인하세요.
2. **macOS에서 `svc #0` 또는 `X8` 사용**: Apple Silicon에서는 `X16`과 `svc #0x80`, 그리고 심볼 앞 밑줄(`_`)을 잊지 마세요.
3. **`fmla`의 레인 문법 오타**: `ld1 {v1.4s}`처럼 중괄호 `{}`를 빠뜨리거나 `faddp s0, v0.2s`와 `faddp v0.4s, v0.4s, v0.4s`의 인자 개수를 혼동하면 어셈블 에러가 발생합니다.
4. **불필요한 `v8–v15` 사용**: 임시 벡터 연산에 `v0–v7`, `v16–v31`을 사용하면 스택 백업 없이 깔끔하게 리프 함수를 유지할 수 있습니다.

---

## 요약

- Linux AArch64 시스템콜은 **`X8`**에 번호, **`X0–X5`**에 인자를 담고 **`svc #0`**으로 호출합니다(`write=64`, `exit=93`, `openat=56`).
- macOS ARM64는 심볼 밑줄(`_`), `X16` + `svc #0x80`, `X18` 예약, `@PAGE`/`@PAGEOFF` 문법 등의 차이를 가집니다.
- `aarch64-linux-gnu-gcc` + `qemu-aarch64` + `gdb-multiarch` 조합으로 x86-64 머신에서도 ARM64 어셈블리를 손쉽게 테스트하고 디버깅할 수 있습니다.
- NEON은 AArch64에 기본 포함된 128비트 SIMD 엔진으로, 32개의 `V0–V31` 레지스터, `ld1`/`st1` 포스트인덱스, `fmla`, `faddp`를 통해 간결하고 빠른 벡터 연산을 제공합니다.

---

## 연습문제

1. `hello_arm64.s`를 확장해 `read(0, buf, 64)`(번호 `63`)로 표준 입력에서 한 줄을 읽은 뒤 그대로 표준 출력에 에코하는 순수 AArch64 프로그램을 작성하세요.
2. `vec_add_neon`을 배정밀도(`double`, `.2d` 레인) 버전으로 수정한 `vec_add_neon_f64` 함수를 작성하세요.
3. `dot_product_neon`에서 `fmla` 대신 `fmul` + `fadd`를 쓸 때 명령어 수와 데이터 의존성이 어떻게 달라지는지 비교해 보세요.
4. `qemu-aarch64 -g 1234`와 `gdb-multiarch`를 사용해 `dot_product_neon`의 `.Ldot_reduce` 라벨에 중단점을 걸고, `info registers v0` 명령으로 4개 레인의 누적값을 직접 확인해 보세요.

---

[◀ 이전: 14장. ARM64 명령어, 분기, 함수 호출과 AAPCS64](ch14-ARM64명령어_분기_함수호출과AAPCS64.md) | [📖 목차](00-목차.md) | [다음: 16장. ELF 바이너리 구조, 링커와 재배치](ch16-ELF바이너리구조_링커와재배치.md)
