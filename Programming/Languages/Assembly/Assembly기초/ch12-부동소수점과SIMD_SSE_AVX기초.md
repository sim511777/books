# 12장. 부동소수점과 SIMD: SSE와 AVX 기초

[◀ 이전: 11장. C와 어셈블리 연동 및 인라인 어셈블리](ch11-C와어셈블리연동_인라인어셈블리.md) | [📖 목차](00-목차.md) | [다음: 13장. ARM64/AArch64 아키텍처와 레지스터](ch13-ARM64_AArch64아키텍처와레지스터.md)

---

현대의 x86-64 프로세서는 정수 연산뿐만 아니라 대량의 실수(부동소수점) 데이터와 병렬 벡터 연산을 빠르게 처리하기 위해 **SSE(Streaming SIMD Extensions)**와 **AVX(Advanced Vector Extensions)** 명령어 세트를 제공합니다. 과거의 x87 FPU 스택 기반 연산은 x86-64에서 사실상 레거시가 되었고, System V AMD64 ABI와 Windows x64 ABI 모두 `XMM` 레지스터를 기본 부동소수점 연산 및 인자 전달 창구로 사용합니다.

이 장에서는 IEEE-754 부동소수점 표현을 간략히 복습한 뒤, `XMM0–XMM15` 및 `YMM0–YMM15` 레지스터 구조, 스칼라 vs 패킹 명령어, AVX2와 FMA, 메모리 정렬 규칙(`movaps` vs `movups`), 그리고 벡터 덧셈·내적(dot product) 실전 예제를 GAS(`.intel_syntax noprefix`) 기준으로 살펴봅니다.

---

## 12.1 IEEE-754 부동소수점 복습

부동소수점(floating-point) 수는 `(-1)^sign × significand × 2^(exponent - bias)` 형태로 실수를 근사합니다. 어셈블리에서 가장 자주 다루는 두 가지 형식은 단정밀도(`float`, 32비트)와 배정밀도(`double`, 64비트)입니다.

| 형식 | 총 비트 | 부호(S) | 지수(E) | 가수(M) | 바이어스(Bias) | 유효 자릿수(10진) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Single (`float`) | 32 | 1 | 8 | 23 | 127 | 약 7자리 |
| Double (`double`) | 64 | 1 | 11 | 52 | 1023 | 약 15~17자리 |

정규화(normalized) 수에서는 가수부 맨 앞에 숨겨진 비트 `1.`이 있다고 가정합니다. 지수 비트의 조합에 따라 특수값이 표현됩니다.

- **`E == 0, M == 0`**: 양/음의 영(`+0.0`, `-0.0`).
- **`E == 0, M != 0`**: 비정규화 수(subnormal/denormal). 0 근처의 언더플로를 완만하게 처리하지만 하드웨어 성능 저하를 유발할 수 있습니다.
- **`E == all 1s, M == 0`**: 무한대(`+Inf`, `-Inf`).
- **`E == all 1s, M != 0`**: NaN(Not a Number). 어떤 값과 비교해도(심지어 자기 자신과도) 참이 되지 않습니다.

> [!NOTE]
> 어셈블리에서 부동소수점 상수는 바로 `addsd xmm0, 1.5`처럼 즉시값(immediate)으로 넣을 수 없습니다. 반드시 `.rodata` 섹션에 저장한 뒤 RIP 상대 주소로 로드(`movsd xmm0, [rip + const_val]`)해야 합니다.

---

## 12.2 SIMD 레지스터 구조: XMM과 YMM

SIMD(Single Instruction, Multiple Data)는 하나의 명령어로 여러 데이터 요소(레인, lane)를 동시에 계산하는 기법입니다.

```text
YMM0 (256비트, AVX/AVX2)
+-----------------------------------+-----------------------------------+
|        상위 128비트 (YMM0_H)       |        하위 128비트 = XMM0        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| float7 | float6 | float5 | float4 | float3 | float2 | float1 | float0 |  <- 8 x 32-bit (ps)
+--------+--------+--------+--------+--------+--------+--------+--------+
|     double3     |     double2     |     double1     |     double0     |  <- 4 x 64-bit (pd)
+-----------------+-----------------+-----------------+-----------------+
```

- **SSE~SSE4.2 (`XMM0–XMM15`)**: 128비트 레지스터 16개를 제공합니다. `float` 4개 또는 `double` 2개, 혹은 32비트 정수 4개를 한 번에 담을 수 있습니다.
- **AVX / AVX2 (`YMM0–YMM15`)**: `XMM`을 256비트로 확장한 레지스터입니다. `YMM`의 하위 128비트가 곧 같은 번호의 `XMM` 레지스터입니다. `float` 8개 또는 `double` 4개를 동시에 처리합니다.
- **AVX 명령어의 3-오퍼랜드 형식**: 레거시 SSE 명령어는 `addps xmm0, xmm1`처럼 목적지 레지스터를 덮어쓰는 2-오퍼랜드 형식이지만, AVX(VEX 인코딩) 명령어는 `vaddps ymm0, ymm1, ymm2`처럼 원본을 보존하는 3-오퍼랜드 비파괴(non-destructive) 형식을 지원합니다.

### `MXCSR` 제어 및 상태 레지스터

SSE/AVX 부동소수점 반올림 모드, 예외 마스크, 플러시-투-제로(FTZ/DAZ) 설정은 32비트 `MXCSR` 레지스터가 관리합니다. 기본값은 보통 `0x1F80`(최근접 짝수 반올림, 모든 예외 마스크)입니다.

> [!WARNING]
> AVX(`v*` 접두사) 명령어를 실행하면 대상 `YMM` 레지스터의 상위 128비트가 0으로 초기화되거나 활성 상태로 남습니다. AVX 코드에서 레거시 SSE(비-VEX) 함수를 호출하기 전에는 `vzeroupper` 명령어를 실행해야 Intel CPU에서 발생하는 상태 전환 패널티를 피할 수 있습니다. GCC/Clang은 `-mavx2` 옵션 사용 시 대부분 자동으로 삽입해 주지만, 직접 어셈블리를 작성할 때는 함수 반환 전 `vzeroupper`를 습관화하는 것이 좋습니다.

---

## 12.3 스칼라(Scalar) vs 패킹(Packed) 명령어와 메모리 정렬

SSE/AVX 부동소수점 명령어의 접미사는 **처리 단위(s/p)**와 **정밀도(s/d)**의 조합으로 외우면 쉽습니다.

| 접미사 | 의미 | 예시 명령어 | 동작 |
| :---: | :--- | :--- | :--- |
| `ss` | Scalar Single | `addss xmm0, xmm1` | 최하위 32비트 `float` 1개만 덧셈 (상위 96비트 보존) |
| `sd` | Scalar Double | `mulsd xmm0, xmm1` | 최하위 64비트 `double` 1개만 곱셈 (상위 64비트 보존) |
| `ps` | Packed Single | `addps xmm0, xmm1` | `XMM`의 `float` 4개(또는 `YMM` 8개) 동시 덧셈 |
| `pd` | Packed Double | `mulpd ymm0, ymm1` | `YMM`의 `double` 4개 동시 곱셈 |

### 부동소수점 비교: `comisd` / `ucomisd`

스칼라 배정밀도 값을 비교할 때는 `comisd` 또는 `ucomisd`(Quiet NaN에서 예외를 발생시키지 않음)를 사용합니다. 여기서 매우 중요한 점은 **부호 없는(unsigned) 정수 조건 분기 명령어(`ja`, `jae`, `jb`, `jbe`)**를 써야 한다는 것입니다.

`ucomisd xmm0, xmm1` 실행 후 `ZF`, `PF`, `CF` 플래그는 다음과 같이 설정됩니다.

| 관계 | `ZF` | `PF` | `CF` | 분기 확인 팁 |
| :--- | :---: | :---: | :---: | :--- |
| `xmm0 > xmm1` | 0 | 0 | 0 | `ja` |
| `xmm0 < xmm1` | 0 | 0 | 1 | `jb` |
| `xmm0 == xmm1` | 1 | 0 | 0 | `je` + `jp`(NaN) 주의 |
| Unordered (NaN) | 1 | 1 | 1 | `jp` (Parity = 1) |

`ucomisd` 후 `je`만 확인하면 NaN(`ZF=1, PF=1, CF=1`)일 때도 참으로 잘못 분기하므로, 엄격한 동등 비교에서는 `jp`로 NaN을 먼저 걸러내야 합니다.

### 정렬된 접근 vs 비정렬 접근: `movaps` vs `movups`

SSE/AVX에서 패킹 데이터를 메모리와 주고받을 때 주소 정렬(alignment)이 매우 중요합니다.

- **`movaps` / `movapd` (Aligned)**: `XMM`은 **16바이트**, AVX의 `vmovaps` on `YMM`은 **32바이트** 정렬을 요구합니다. 주소가 어긋나면 즉시 `#GP`(Linux에서는 `SIGSEGV`)가 발생합니다.
- **`movups` / `movupd` (Unaligned)**: 정렬되지 않은 주소에서도 안전하게 동작합니다. 최신 CPU(Intel Sandy Bridge 이후, AMD Zen 이후)에서는 실제 데이터가 캐시 라인 경계를 넘지 않는 한 `movaps`와 속도 차이가 거의 없습니다.

```asm
movaps xmm0, [rdi]    # rdi가 16바이트 배수가 아니면 SIGSEGV!
movups xmm1, [rsi]    # 임의 주소에서 안전하게 로드
```

따라서 외부(C 호출자 등)에서 넘어오는 포인터의 정렬을 보장할 수 없다면 `movups` / `vmovups`를 사용하는 것이 안전하며, 직접 스택에 지역 버퍼를 만들거나 `aligned_alloc(32, size)` / `alignas(32)`로 정렬을 보장할 때만 `vmovaps`를 사용합니다.

---

## 12.4 AVX2와 FMA(Fused Multiply-Add)

AVX2는 AVX의 256비트 연산을 정수 SIMD로까지 확장했고, 함께 널리 쓰이는 **FMA3** 확장은 곱셈과 덧셈(`a * b + c`)을 단일 명령어로 융합(fused)하여 처리합니다.

```asm
# dst = (src1 * src2) + dst
vfmadd231ps ymm0, ymm1, ymm2    # ymm0 = ymm1 * ymm2 + ymm0 (float 8개)
vfmadd231pd ymm0, ymm1, ymm2    # ymm0 = ymm1 * ymm2 + ymm0 (double 4개)
```

숫자 `231`은 연산 순서를 뜻합니다(`2 * 3 + 1`, 즉 2번·3번 오퍼랜드를 곱한 뒤 1번 오퍼랜드를 더해 1번에 저장). FMA는 두 가지 핵심 장점이 있습니다.

1. **높은 정밀도**: `a * b`의 중간 결과를 반올림하지 않고 한 번만 반올림하므로 수치 오차가 줄어듭니다.
2. **높은 처리량**: 곱셈 1회와 덧셈 1회를 합쳐 단일 명령어 레이턴시·스루풋으로 실행합니다.

---

## 12.5 실전 예제 1: SSE 벡터 덧셈

단정밀도 배열 `a`와 `b`의 원소 `n`개를 더해 `out`에 저장하는 함수를 SSE 어셈블리로 구현해 보겠습니다. 4개씩 패킹 처리한 뒤, `n % 4`의 나머지(tail)는 `addss`로 스칼라 처리합니다.

**`vec_add_sse.s`**

```asm
.intel_syntax noprefix
.text
.globl vec_add_sse
.type vec_add_sse, @function

# void vec_add_sse(const float *a, const float *b, float *out, size_t n)
# rdi = a, rsi = b, rdx = out, rcx = n
vec_add_sse:
    xor     rax, rax            # i = 0
    mov     r8, rcx
    and     r8, -4              # vec_end = n & ~3 (4의 배수 내림)
    jz      .Ltail              # n < 4 이면 바로 스칼라 루프로

.Lvec_loop:
    movups  xmm0, [rdi + rax*4] # a[i..i+3] 로드 (비정렬 안전)
    movups  xmm1, [rsi + rax*4] # b[i..i+3] 로드
    addps   xmm0, xmm1          # 4개 float 동시 덧셈
    movups  [rdx + rax*4], xmm0 # out[i..i+3] 저장
    add     rax, 4
    cmp     rax, r8
    jb      .Lvec_loop

.Ltail:
    cmp     rax, rcx
    jae     .Ldone

.Ltail_loop:
    movss   xmm0, [rdi + rax*4] # a[i] 1개 로드
    addss   xmm0, [rsi + rax*4] # b[i] 1개 더하기
    movss   [rdx + rax*4], xmm0 # out[i] 저장
    inc     rax
    cmp     rax, rcx
    jb      .Ltail_loop

.Ldone:
    ret
.size vec_add_sse, .-vec_add_sse
```

> [!TIP]
> 위 코드에서 `.Lvec_loop`는 `rdi`, `rsi`, `rdx`가 16바이트 정렬되지 않아도 안전하도록 `movups`를 사용했습니다. 리눅스 GNU 툴체인에서는 실행 가능한 스택을 막기 위해 파일 끝에 `.section .note.GNU-stack,"",@progbits`를 추가하면 링커 경고를 예방할 수 있습니다.

---

## 12.6 실전 예제 2: AVX2 + FMA 내적(Dot Product)

이번에는 8개 `float`를 한 번에 처리하는 `vfmadd231ps`를 이용해 두 벡터의 내적을 계산하고, 마지막에 `YMM0` 안의 8개 레인을 하나로 합산(Horizontal Reduction)하는 예제입니다.

**`dot_avx2.s`**

```asm
.intel_syntax noprefix
.text
.globl dot_product_avx2
.type dot_product_avx2, @function

# float dot_product_avx2(const float *a, const float *b, size_t n)
# rdi = a, rsi = b, rdx = n, 반환값: xmm0
dot_product_avx2:
    vxorps  ymm0, ymm0, ymm0    # 누적합 acc[0..7] = 0.0f
    xor     rax, rax            # i = 0
    mov     rcx, rdx
    and     rcx, -8             # vec_end = n & ~7
    jz      .Lreduce

.Lvec_loop:
    vmovups ymm1, [rdi + rax*4]
    vmovups ymm2, [rsi + rax*4]
    vfmadd231ps ymm0, ymm1, ymm2 # acc += a[i..i+7] * b[i..i+7]
    add     rax, 8
    cmp     rax, rcx
    jb      .Lvec_loop

.Lreduce:
    # 1) 256비트 YMM0의 상위 128비트와 하위 128비트를 합쳐 128비트 XMM0로 축소
    vextractf128 xmm1, ymm0, 1
    vaddps  xmm0, xmm0, xmm1    # xmm0 = [s3+s7, s2+s6, s1+s5, s0+s4]
    # 2) 4 -> 2 레인 축소
    vmovhlps xmm1, xmm0, xmm0   # xmm1의 하위 2개에 xmm0 상위 2개 복사
    vaddps  xmm0, xmm0, xmm1
    # 3) 2 -> 1 레인 축소
    vshufps xmm1, xmm0, xmm0, 1 # xmm1[0] = xmm0[1]
    vaddss  xmm0, xmm0, xmm1    # xmm0[0] = 전체 벡터 구간 합

.Ltail:
    cmp     rax, rdx
    jae     .Ldone

.Ltail_loop:
    vmovss  xmm1, [rdi + rax*4]
    vmovss  xmm2, [rsi + rax*4]
    vfmadd231ss xmm0, xmm1, xmm2 # xmm0[0] += a[i] * b[i]
    inc     rax
    cmp     rax, rdx
    jb      .Ltail_loop

.Ldone:
    vzeroupper                  # AVX -> SSE 전환 패널티 방지
    ret
.size dot_product_avx2, .-dot_product_avx2

.section .note.GNU-stack,"",@progbits
```

**`main.c`**

```c
#include <stdio.h>
#include <stddef.h>

extern void vec_add_sse(const float *a, const float *b, float *out, size_t n);
extern float dot_product_avx2(const float *a, const float *b, size_t n);

int main(void) {
    float a[10], b[10], out[10];
    for (int i = 0; i < 10; ++i) {
        a[i] = (float)(i + 1);
        b[i] = 2.0f;
    }

    vec_add_sse(a, b, out, 10);
    float dot = dot_product_avx2(a, b, 10);

    printf("out[0]=%.1f, out[9]=%.1f\n", out[0], out[9]);
    printf("dot=%.1f\n", dot);
    return 0;
}
```

빌드 및 실행 결과는 다음과 같습니다.

```bash
gcc -O2 -mavx2 -mfma main.c vec_add_sse.s dot_avx2.s -o simd_demo
./simd_demo
```

```text
out[0]=3.0, out[9]=12.0
dot=110.0
```

`1+2+...+10 = 55`이고 각 원소에 `2.0`을 곱해 더하므로 `110.0`이 정확히 계산됩니다. 또한 `n = 10`이므로 8개 벡터 루프 1회와 2개 스칼라 테일 루프가 모두 올바르게 검증되었습니다.

---

## 12.7 자주 하는 실수와 모범 사례

1. **`movaps` 정렬 오류로 인한 `SIGSEGV`**: 스택 변수나 `malloc` 포인터는 32바이트 정렬이 보장되지 않습니다. `movups`/`vmovups`를 기본으로 사용하거나, `aligned_alloc(32, ...)`을 명시적으로 써야 합니다.
2. **`ucomisd` 후 부호 있는 점프(`jg`/`jl`) 사용**: `ucomisd`는 `SF`/`OF`가 아니라 `CF`/`ZF`/`PF`를 설정합니다. 반드시 `ja`/`jae`/`jb`/`jbe`와 NaN 체크(`jp`)를 사용하세요.
3. **수평 덧셈(`haddps`)의 남용**: `vhaddps`는 편해 보이지만 루프 안에서 매번 사용하면 레이턴시가 큽니다. 예제처럼 루프 내부에서는 수직(vertical) FMA 누적을 유지하고, 루프가 끝난 뒤 딱 한 번만 수평 축소(reduction)를 수행하세요.
4. **`vzeroupper` 누락**: 직접 작성한 AVX2/FMA 함수는 반환하기 전에 `vzeroupper`를 호출하여 호출자의 레거시 SSE 코드 성능 저하를 막으세요.
5. **CPU 지원 여부 미확인**: AVX2/FMA가 없는 구형 환경에서 실행하면 `SIGILL`(Illegal instruction)이 발생합니다. 배포 바이너리는 `cpuid` 또는 `__builtin_cpu_supports("avx2")`로 런타임 분기를 두는 것이 안전합니다.

---

## 요약

- IEEE-754 `float`(32비트)와 `double`(64비트)은 x86-64에서 `XMM0–XMM15`(128비트) 및 `YMM0–YMM15`(256비트) 레지스터로 처리합니다.
- 명령어 접미사 `ss`/`sd`는 스칼라 1개 원소, `ps`/`pd`는 패킹된 전체 레인 동시 연산을 의미합니다.
- 부동소수점 비교(`comisd`/`ucomisd`)는 `CF`/`ZF`/`PF`를 갱신하므로 unsigned 분기(`ja`/`jb`)와 NaN 처리(`jp`)가 필요합니다.
- 정렬된 로드/스토어(`movaps`/`vmovaps`)는 정렬 위반 시 즉시 크래시를 일으키므로, 정렬이 불확실할 때는 `movups`/`vmovups`를 사용합니다.
- AVX2와 FMA(`vfmadd231ps`)는 3-오퍼랜드 비파괴 형식과 단일 반올림으로 높은 성능과 정밀도를 제공하며, 함수 끝의 `vzeroupper`와 루프 외부 수평 축소가 핵심 모범 사례입니다.

---

## 연습문제

1. `vec_add_sse`를 AVX2의 `YMM` 레지스터(8개 `float` 단위)로 수정한 `vec_add_avx2` 함수를 작성하고, `n = 19`일 때 결과가 맞는지 확인하세요.
2. 두 `double` 배열의 차이를 구해 제곱합을 반환하는 `double sum_sq_diff_avx2(const double *a, const double *b, size_t n)` 함수를 `vsubpd`와 `vfmadd231pd`를 사용해 구현하세요.
3. `ucomisd xmm0, xmm1`로 두 `double`을 비교해 `xmm0`가 NaN이거나 `xmm1`보다 작거나 같으면 `0`, 엄격히 크면 `1`을 `eax`에 반환하는 함수를 작성하세요.
4. `aligned_alloc(32, ...)`로 할당한 버퍼와 1바이트 어긋난 포인터(`ptr + 1`)에 각각 `vmovaps`와 `vmovups`를 실행해 보고, 어떤 신호가 발생하는지 `gdb`로 확인해 보세요.

---

[◀ 이전: 11장. C와 어셈블리 연동 및 인라인 어셈블리](ch11-C와어셈블리연동_인라인어셈블리.md) | [📖 목차](00-목차.md) | [다음: 13장. ARM64/AArch64 아키텍처와 레지스터](ch13-ARM64_AArch64아키텍처와레지스터.md)
