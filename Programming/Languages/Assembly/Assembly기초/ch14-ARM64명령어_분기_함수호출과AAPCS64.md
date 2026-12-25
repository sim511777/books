# 14장. ARM64 명령어, 분기, 함수 호출과 AAPCS64

[◀ 이전: 13장. ARM64/AArch64 아키텍처와 레지스터](ch13-ARM64_AArch64아키텍처와레지스터.md) | [📖 목차](00-목차.md) | [다음: 15장. ARM64 시스템콜, C 연동과 NEON 기초](ch15-ARM64시스템콜_C연동과NEON기초.md)

---

13장에서 AArch64의 레지스터와 메모리 접근 모델을 익혔으니, 이제 실제 알고리즘과 함수를 작성할 차례입니다. 이 장에서는 산술·논리 명령어, 조건 분기와 분기 없는 조건 선택(`csel`), 그리고 ARM64 표준 호출 규약인 **AAPCS64(Procedure Call Standard for the ARM 64-bit Architecture)**를 배웁니다. 마지막으로 루프 예제와 재귀 팩토리얼 함수를 통해 스택 프레임이 어떻게 관리되는지 직접 추적해 봅니다.

---

## 14.1 산술·논리·시프트 명령어

AArch64 연산 명령어는 대부분 **3-오퍼랜드(`dst, src1, src2`)** 형식을 따르므로 원본 레지스터를 보존하기 쉽습니다.

| 범주 | 명령어 예시 | 동작 | 비고 |
| :--- | :--- | :--- | :--- |
| 덧셈/뺄셈 | `add x0, x1, x2` | `x0 = x1 + x2` | `adds`/`subs`는 `NZCV` 갱신 |
| 곱셈 | `mul x0, x1, x2` | `x0 = x1 * x2` (하위 64비트) | `madd`, `msub`로 곱셈-누적 가능 |
| 나눗셈 | `sdiv x0, x1, x2` / `udiv` | 부호 있는 / 없는 몫 | 나머지 명령어 없음(`msub`로 계산) |
| 논리 | `and`, `orr`, `eor`, `bic` | AND, OR, XOR, AND NOT | `ands`/`bics`는 `NZCV` 갱신 |
| 시프트 | `lsl`, `lsr`, `asr` | 논리 좌/우, 산술 우 시프트 | 별도 명령어 및 오퍼랜드 시프트 |

> [!NOTE]
> AArch64의 `sdiv`/`udiv`에는 나머지(`%`)를 한 번에 구하는 명령어가 없습니다. 또한 **0으로 나누어도 하드웨어 예외가 발생하지 않고 결과 `0`을 반환**합니다! 나머지가 필요하면 몫을 구한 뒤 `msub`(multiply-subtract)를 조합합니다.
> ```asm
> udiv x3, x1, x2         // q = x1 / x2
> msub x4, x3, x2, x1     // r = x1 - (q * x2)
> ```

### 배럴 시프터(Barrel Shifter) 결합

AArch64는 두 번째 소스 오퍼랜드에 시프트를 공짜로 결합할 수 있습니다.

```asm
add x0, x1, x2, lsl #3  // x0 = x1 + (x2 << 3), 즉 x1 + x2 * 8
```

배열 오프셋 계산이나 정수 상수 곱셈(`x * 9 = x + (x << 3)`)을 단일 명령어로 처리할 수 있어 코드 밀도와 성능 모두에 유리합니다.

---

## 14.2 비교와 조건 분기

조건 분기 전에 주로 `cmp`(내부적으로 `subs xzr, ...`), `cmn`(덧셈 비교), `tst`(내부적으로 `ands xzr, ...`)로 `NZCV` 플래그를 설정합니다.

| 분기 명령어 | 의미 | 대상 |
| :--- | :--- | :--- |
| `b.eq` / `b.ne` | 같음 / 다름 | 공통 |
| `b.lt` / `b.le` / `b.gt` / `b.ge` | `<`, `<=`, `>`, `>=` | **부호 있는(signed)** 비교 |
| `b.lo` / `b.ls` / `b.hi` / `b.hs` | `<`, `<=`, `>`, `>=` | **부호 없는(unsigned)** 비교 |

### 플래그를 건드리지 않는 빠른 분기: `cbz`, `cbnz`, `tbz`, `tbnz`

단순히 0인지 확인하거나 특정 비트 하나만 검사할 때는 `cmp` 없이 바로 분기할 수 있습니다.

```asm
cbz  x0, .Lnull         // x0 == 0 이면 점프 (Compare and Branch on Zero)
cbnz w1, .Lactive       // w1 != 0 이면 점프
tbz  w2, #0, .Leven     // w2의 0번 비트가 0이면 점프 (짝수 검사)
tbnz w2, #31, .Lneg     // w2의 31번 비트가 1이면 점프 (음수 검사)
```

---

## 14.3 분기 없는 조건 선택: `csel`

짧은 `if/else`를 분기(`b.xx`)로 구현하면 CPU 분기 예측 실패(branch misprediction) 비용이 발생합니다. AArch64는 조건에 따라 두 레지스터 중 하나를 고르는 **`csel`(Conditional Select)** 계열 명령어를 제공합니다.

```asm
// C 코드: max_val = (a > b) ? a : b;
cmp  x0, x1
csel x2, x0, x1, gt     // 조건 gt가 참이면 x2 = x0, 거짓이면 x2 = x1

// 자주 쓰이는 파생 명령어
cset  w3, eq            // 조건 eq가 참이면 w3 = 1, 거짓이면 0
csinc x0, x0, x0, ge    // ge면 x0, 아니면 x0 + 1
csneg x0, x0, x0, ge    // ge면 x0, 아니면 -x0 (절댓값 계산에 유용!)
```

예를 들어 `int64_t abs64(int64_t x)`는 단 3줄로 완성됩니다.

```asm
abs64:
    cmp   x0, #0
    csneg x0, x0, x0, ge
    ret
```

---

## 14.4 AAPCS64 함수 호출 규약

Linux와 macOS(일부 변형 제외) ARM64 환경은 **AAPCS64** 표준 호출 규약을 따릅니다.

| 항목 | 규약 내용 |
| :--- | :--- |
| 정수/포인터 인자 | `X0–X7` (최대 8개), 9번째부터 스택으로 전달 |
| 부동소수점/벡터 인자 | `V0–V7` (또는 `S0–S7`, `D0–D7`) |
| 반환값 | `X0` (128비트 시 `X0:X1`), 부동소수점은 `V0` |
| 호출자 보존 (Caller-saved) | `X0–X18` (함수 호출 시 값이 바뀔 수 있음) |
| 피호출자 보존 (Callee-saved) | `X19–X28`, `X29(FP)`, `X30(LR)` (사용 시 복원 필수) |
| 스택 정렬 | **`SP`는 모든 공개 인터페이스 및 메모리 접근 시 항상 16바이트 배수** |

### `bl` / `blr` / `ret`과 스택 프레임 구조

- `bl target`: 다음 명령어 주소(`PC + 4`)를 **`X30(LR)`에 저장**한 뒤 `target`으로 점프합니다.
- `blr xN`: 레지스터 `xN`에 담긴 주소로 간접 호출하고 반환 주소를 `X30`에 저장합니다.
- `ret`: 기본적으로 `X30(LR)`에 담긴 주소로 복귀합니다(`ret xN` 형태도 가능).

x86-64의 `call`은 반환 주소를 스택에 자동 푸시하지만, AArch64의 `bl`은 **`X30(LR)` 레지스터를 덮어쓸 뿐**입니다. 따라서:

- **리프(Leaf) 함수**(다른 함수를 호출하지 않음): `X30`이 덮어씌워지지 않으므로 프롤로그에서 스택을 아예 쓰지 않고 바로 `ret`할 수 있습니다.
- **논리프(Non-leaf) 함수**(다른 함수를 호출함): 내부에서 `bl`을 실행하기 전에 반드시 `stp x29, x30, [sp, #-16]!`로 기존 `FP`와 `LR`을 스택에 보존해야 합니다.

```text
높은 주소 (호출 시점 SP)
+-------------------------+
|  저장된 이전 LR (X30)   |  [fp + 8]
+-------------------------+
|  저장된 이전 FP (X29)   |  [fp + 0]  <- x29 (FP)
+-------------------------+
|  지역 변수 / 저장된     |  [sp + ...]
|  X19~X28 (16바이트 정렬)|
+-------------------------+  <- sp (항상 16바이트 배수)
낮은 주소
```

---

## 14.5 실전 예제 1: 루프와 조건 선택 (`sum_positive`)

배열에서 양수만 골라 합산하는 리프 함수입니다. `cmp` + `csel`로 분기 없는 누산을 구현했습니다.

**`sum_pos.s`**

```asm
.text
.globl sum_positive
.type sum_positive, %function

// int64_t sum_positive(const int64_t *arr, size_t n)
// x0 = arr, x1 = n, 반환값: x0
sum_positive:
    mov  x2, #0             // sum = 0
    cbz  x1, .Ldone         // n == 0 이면 즉시 반환

.Lloop:
    ldr  x3, [x0], #8       // val = *arr; arr++
    cmp  x3, #0
    csel x3, x3, xzr, gt    // val > 0 이면 val, 아니면 0
    add  x2, x2, x3         // sum += val_or_zero
    subs x1, x1, #1
    b.ne .Lloop

.Ldone:
    mov  x0, x2
    ret
.size sum_positive, .-sum_positive
```

리프 함수이며 호출자 보존 레지스터(`x0`~`x3`)만 사용했기 때문에 프롤로그/에필로그가 전혀 필요 없습니다.

---

## 14.6 실전 예제 2: 재귀 팩토리얼 (`fact_u64`)

논리프 함수의 대표적인 예로 재귀 팩토리얼을 작성해 봅시다. 재귀 호출(`bl fact_u64`) 전후로 `n` 값을 유지해야 하므로 피호출자 보존 레지스터 `x19`를 함께 스택에 저장·복원합니다.

**`fact.s`**

```asm
.text
.globl fact_u64
.type fact_u64, %function

// uint64_t fact_u64(uint64_t n)
// x0 = n, 반환값: x0
fact_u64:
    // 베이스 케이스: n <= 1 이면 1 반환 (스택 프레임 생성 전 빠른 종료)
    cmp  x0, #1
    b.hi .Lrecurse
    mov  x0, #1
    ret

.Lrecurse:
    // 16바이트 정렬 유지를 위해 32바이트 할당 (x29, x30, x19 저장)
    stp  x29, x30, [sp, #-32]!
    mov  x29, sp
    str  x19, [sp, #16]

    mov  x19, x0            // x19 = n (호출 후에도 보존됨)
    sub  x0, x0, #1         // 인자 = n - 1
    bl   fact_u64           // x0 = fact(n - 1)
    mul  x0, x19, x0        // x0 = n * fact(n - 1)

    ldr  x19, [sp, #16]
    ldp  x29, x30, [sp], #32
    ret
.size fact_u64, .-fact_u64
```

**`main.c`**

```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

extern int64_t sum_positive(const int64_t *arr, size_t n);
extern uint64_t fact_u64(uint64_t n);

int main(void) {
    int64_t data[] = {-5, 10, 0, -2, 25, 7};
    printf("sum_positive = %ld\n", sum_positive(data, 6));
    printf("fact_u64(10) = %lu\n", fact_u64(10));
    return 0;
}
```

빌드 및 실행:

```bash
aarch64-linux-gnu-gcc -O2 main.c sum_pos.s fact.s -o ch14_demo
qemu-aarch64 -L /usr/aarch64-linux-gnu ./ch14_demo
```

```text
sum_positive = 42
fact_u64(10) = 3628800
```

> [!TIP]
> 위 `fact_u64`는 베이스 케이스를 `stp` 앞에 배치하여 `n <= 1`일 때 스택 프레임 할당 비용을 아꼈습니다. 또한 `x19` 하나만 추가로 저장하더라도 `SP`의 16바이트 정렬을 지키기 위해 `24`가 아니라 **`32`바이트**를 할당했습니다.

---

## 14.7 자주 하는 실수와 모범 사례

1. **`bl` 전에 `x30(lr)`을 저장하지 않음**: 논리프 함수에서 `stp x29, x30, [sp, #-16]!`를 빼먹으면 `bl`이 `x30`을 덮어써서 함수가 자기 자신으로 무한 루프에 빠집니다.
2. **스택 16바이트 정렬 미준수**: `sub sp, sp, #8`처럼 8바이트 단위로 `sp`를 이동한 뒤 `str`로 접근하면 즉시 `SIGBUS`가 발생합니다.
3. **`b.lt`와 `b.lo` 혼동**: `size_t`나 `uint64_t` 같은 부호 없는 변수를 비교할 때는 반드시 `b.lo`/`b.hi`/`b.hs`/`b.ls`를 쓰세요. `b.lt`를 쓰면 큰 양수를 음수로 오판합니다.
4. **`sdiv`/`udiv`의 0 나눗셈 가정**: x86-64의 `idiv`와 달리 AArch64 나눗셈은 0으로 나누어도 크래시하지 않고 조용히 `0`을 반환합니다. 에러 처리가 필요하면 사전에 `cbz`로 검사해야 합니다.

---

## 요약

- AArch64의 산술·논리 명령어는 3-오퍼랜드 형식이며 배럴 시프터(`lsl #3`)를 결합해 연산을 압축할 수 있습니다.
- `cbz`/`cbnz`/`tbz`/`tbnz`는 플래그 없이 빠르게 분기하고, `csel`/`csneg`/`cset`은 분기 없는 조건 선택을 제공합니다.
- AAPCS64는 인자 `X0–X7`, 반환 `X0`, 피호출자 보존 `X19–X28`/`FP`/`LR`, 그리고 **16바이트 `SP` 정렬**을 규정합니다.
- `bl`은 반환 주소를 `X30(LR)`에 덮어쓰므로, 다른 함수를 호출하는 모든 논리프 함수는 프롤로그에서 `FP`와 `LR`을 스택에 저장하고 에필로그에서 복원해야 합니다.

---

## 연습문제

1. `int64_t clamp(int64_t x, int64_t lo, int64_t hi)` 함수를 분기 명령어(`b.*`) 없이 `cmp`와 `csel`만 사용해 구현해 보세요.
2. `uint64_t mod_u64(uint64_t a, uint64_t b)` 함수를 `udiv`와 `msub`로 구현하되, `b == 0`일 때는 `0`을 반환하도록 작성하세요.
3. `fact_u64`를 재귀가 아닌 반복문(리프 함수) 버전으로 다시 작성하고, 스택 사용량과 실행 명령어 수 차이를 비교해 보세요.
4. 피보나치 수 `uint64_t fib(uint64_t n)`을 재귀로 구현할 때 왜 피호출자 보존 레지스터가 최소 2개(`x19`, `x20`) 필요한지 설명하고 직접 작성해 보세요.

---

[◀ 이전: 13장. ARM64/AArch64 아키텍처와 레지스터](ch13-ARM64_AArch64아키텍처와레지스터.md) | [📖 목차](00-목차.md) | [다음: 15장. ARM64 시스템콜, C 연동과 NEON 기초](ch15-ARM64시스템콜_C연동과NEON기초.md)
