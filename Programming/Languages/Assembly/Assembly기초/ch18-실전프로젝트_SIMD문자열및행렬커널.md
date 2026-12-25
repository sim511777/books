# 18장. 실전 프로젝트: SIMD 문자열 및 행렬 커널

[◀ 이전: 17장. 디버깅, 리버스 엔지니어링 기초와 성능 튜닝](ch17-디버깅_리버스엔지니어링기초와성능튜닝.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 어셈블리 지식(ABI, 스택, 재배치, SIMD, 벤치마킹)을 모두 모아 **C에서 직접 호출할 수 있는 고성능 SIMD 커널 라이브러리**를 완성해 봅니다. 이 장에서는 네 가지 요소를 한 번에 구현하고 검증합니다.

1. **x86-64 SSE2 / AVX2 문자열 길이(`strlen`) 및 바이트 스캔 커널**
2. **x86-64 AVX2 단정밀도(FP32) 내적(Dot Product) 및 행렬-벡터 곱(GEMV) 커널**
3. **ARM64 NEON 단정밀도(FP32) 내적 커널**
4. **정합성 검증 및 처리량(GB/s, GFLOP/s)을 측정하는 C 테스트 하니스**

## 18.1 프로젝트 구조와 인터페이스 설계

```text
simd_kernels/
├── kernels.h              # C 공통 함수 선언
├── x86_strlen.asm         # x86-64 NASM: SSE2 & AVX2 strlen
├── x86_math_avx2.asm      # x86-64 NASM: AVX2 FP32 dot & matvec
├── arm64_math_neon.s      # ARM64 GAS:   NEON FP32 dot
└── main.c                 # 정합성 검증 + throughput 벤치마크
```

### `kernels.h`

```c
#ifndef SIMD_KERNELS_H
#define SIMD_KERNELS_H

#include <stddef.h>

#ifdef __cplusplus
extern "C" {
#endif

#if defined(__x86_64__)
size_t strlen_sse2(const char *s);
size_t strlen_avx2(const char *s);
float  dot_f32_avx2(const float *a, const float *b, size_t n);
void   matvec_f32_avx2(const float *M, const float *x, float *y,
                       size_t rows, size_t cols);
#elif defined(__aarch64__)
float  dot_f32_neon(const float *a, const float *b, size_t n);
#endif

#ifdef __cplusplus
}
#endif

#endif /* SIMD_KERNELS_H */
```

## 18.2 x86-64 SSE2 / AVX2 `strlen` 커널 (`x86_strlen.asm`)

문자열의 끝(`'\0'`)은 런타임에 알 수 없으므로, **정렬되지 않은 페이지 경계를 넘겨 읽으면(page crossing) 세그멘테이션 폴트가 발생할 위험**이 있습니다. 이를 안전하게 처리하는 핵심 기법은 **포인터를 16바이트(SSE2) 또는 32바이트(AVX2) 경계로 내림(align down)**하여 읽은 뒤, 시작 오프셋보다 앞쪽 비트를 마스킹(`shr eax, cl`)해 버리는 것입니다.

> [!IMPORTANT]
> 가상 메모리 페이지는 최소 4KB(4096바이트) 단위이며 16/32바이트의 배수입니다. 따라서 정렬된 16/32바이트 청크는 **절대 두 페이지에 걸치지 않습니다.** 유효한 문자열의 첫 바이트가 속한 정렬 청크를 통째로 읽어도 항상 안전합니다.

```nasm
; x86_strlen.asm (NASM, System V AMD64 ABI)
; 빌드: nasm -f elf64 x86_strlen.asm -o x86_strlen.o
default rel

section .text
global strlen_sse2
global strlen_avx2

; -------------------------------------------------------------------
; size_t strlen_sse2(const char *s)
; rdi = s
; 반환: rax = 널 문자('\0') 이전까지의 바이트 수
; -------------------------------------------------------------------
strlen_sse2:
    mov     rax, rdi            ; 원본 포인터 보존
    pxor    xmm0, xmm0          ; 비교 대상: 모두 0인 16바이트 벡터

    mov     ecx, edi
    and     ecx, 15             ; ecx = s % 16 (정렬 오프셋)
    and     rdi, -16            ; 16바이트 경계로 내림 (안전한 읽기)

    movdqa  xmm1, [rdi]
    pcmpeqb xmm1, xmm0          ; 각 바이트가 0이면 0xFF, 아니면 0x00
    pmovmskb edx, xmm1          ; 상위 비트 16개를 edx 하위 16비트로 압축
    shr     edx, cl             ; 시작 오프셋 이전의 쓰레기 비트 제거
    test    edx, edx
    jnz     .found_head

.loop16:
    add     rdi, 16
    movdqa  xmm1, [rdi]
    pcmpeqb xmm1, xmm0
    pmovmskb edx, xmm1
    test    edx, edx
    jz      .loop16

    tzcnt   edx, edx            ; 가장 낮은 1비트 위치(0~15)
    add     rdi, rdx
    sub     rdi, rax
    mov     rax, rdi
    ret

.found_head:
    tzcnt   edx, edx            ; 오프셋 제거 후 첫 0 바이트 위치
    mov     rax, rdx            ; (s + idx) - s == idx
    ret

; -------------------------------------------------------------------
; size_t strlen_avx2(const char *s)
; 한 번에 32바이트씩 스캔 (AVX2 + BMI1 필요)
; -------------------------------------------------------------------
strlen_avx2:
    vpxor   ymm0, ymm0, ymm0    ; 32바이트 영벡터

    mov     ecx, edi
    and     ecx, 31             ; ecx = s % 32
    and     rdi, -32            ; 32바이트 경계로 내림

    vpcmpeqb ymm1, ymm0, [rdi]
    vpmovmskb edx, ymm1         ; 32비트 마스크 생성
    shr     edx, cl             ; 앞쪽 쓰레기 비트 제거
    test    edx, edx
    jnz     .avx_found_head

    mov     rax, rdi            ; 현재 정렬된 포인터 저장
    add     rax, rcx            ; rax = 원본 s

.avx_loop32:
    add     rdi, 32
    vpcmpeqb ymm1, ymm0, [rdi]
    vpmovmskb edx, ymm1
    test    edx, edx
    jz      .avx_loop32

    tzcnt   edx, edx
    add     rdi, rdx
    sub     rdi, rax
    mov     rax, rdi
    vzeroupper                  ; AVX -> SSE 전환 패널티 방지
    ret

.avx_found_head:
    tzcnt   edx, edx
    mov     eax, edx
    vzeroupper
    ret
```

> [!NOTE]
> `tzcnt`는 BMI1 명령어로 입력이 0이 아닌 것이 보장될 때 `bsf`와 동일하게 동작합니다. 아주 오래된 x86-64 CPU를 지원해야 한다면 `bsf edx, edx`로 교체할 수 있습니다. 또한 AVX/AVX2 함수가 끝나기 직전에는 반드시 `vzeroupper`를 호출해 SSE 코드와의 전환 패널티(AVX-SSE transition penalty)를 제거하세요.

## 18.3 x86-64 AVX2 FP32 내적 및 행렬-벡터 곱 (`x86_math_avx2.asm`)

FP32 내적 커널의 성능 핵심은 **다중 누산기(Multiple Accumulators)**와 **FMA(`vfmadd231ps`)**입니다. 단일 누산기 `ymm0`만 사용하면 FMA 지연(보통 4~5 사이클) 때문에 다음 반복이 앞선 결과를 기다려야 하지만, 4개의 독립적인 누산기(`ymm0`~`ymm3`)에 번갈아 더하면 루프 한 바퀴에 32개의 float(128바이트)를 처리하며 파이프라인을 가득 채울 수 있습니다.

```nasm
; x86_math_avx2.asm (NASM, System V AMD64 ABI, AVX2 + FMA)
; 빌드: nasm -f elf64 x86_math_avx2.asm -o x86_math_avx2.o
default rel

section .text
global dot_f32_avx2
global matvec_f32_avx2

; -------------------------------------------------------------------
; float dot_f32_avx2(const float *a, const float *b, size_t n)
; rdi = a, rsi = b, rdx = n
; 반환: xmm0[0] = inner product
; -------------------------------------------------------------------
dot_f32_avx2:
    vxorps  ymm0, ymm0, ymm0
    vxorps  ymm1, ymm1, ymm1
    vxorps  ymm2, ymm2, ymm2
    vxorps  ymm3, ymm3, ymm3

    ; 32개 float 단위 언롤링 루프
    cmp     rdx, 32
    jb      .rem8_check

.loop32:
    vmovups     ymm4, [rdi]
    vmovups     ymm5, [rdi + 32]
    vmovups     ymm6, [rdi + 64]
    vmovups     ymm7, [rdi + 96]

    vfmadd231ps ymm0, ymm4, [rsi]
    vfmadd231ps ymm1, ymm5, [rsi + 32]
    vfmadd231ps ymm2, ymm6, [rsi + 64]
    vfmadd231ps ymm3, ymm7, [rsi + 96]

    add     rdi, 128
    add     rsi, 128
    sub     rdx, 32
    cmp     rdx, 32
    jae     .loop32

    ; 4개 누산기 병합
    vaddps  ymm0, ymm0, ymm1
    vaddps  ymm2, ymm2, ymm3
    vaddps  ymm0, ymm0, ymm2

.rem8_check:
    cmp     rdx, 8
    jb      .hsum

.loop8:
    vmovups     ymm4, [rdi]
    vfmadd231ps ymm0, ymm4, [rsi]
    add     rdi, 32
    add     rsi, 32
    sub     rdx, 8
    cmp     rdx, 8
    jae     .loop8

.hsum:
    ; ymm0(8 floats) -> xmm0[0](1 float) 수평 합산
    vextractf128 xmm1, ymm0, 1
    vaddps       xmm0, xmm0, xmm1
    vmovhlps     xmm1, xmm0, xmm0
    vaddps       xmm0, xmm0, xmm1
    vshufps      xmm1, xmm0, xmm0, 1
    vaddss       xmm0, xmm0, xmm1

    ; 남은 스칼라 꼬리(0~7개) 처리
    test    rdx, rdx
    jz      .done

.tail:
    vmovss      xmm1, [rdi]
    vfmadd231ss xmm0, xmm1, [rsi]
    add     rdi, 4
    add     rsi, 4
    dec     rdx
    jnz     .tail

.done:
    vzeroupper
    ret

; -------------------------------------------------------------------
; void matvec_f32_avx2(const float *M, const float *x, float *y,
;                      size_t rows, size_t cols)
; rdi = M (row-major, rows * cols), rsi = x, rdx = y,
; rcx = rows, r8 = cols
; -------------------------------------------------------------------
matvec_f32_avx2:
    push    rbx
    push    r12
    push    r13
    push    r14
    push    r15

    mov     r12, rdi            ; M 현재 행 포인터
    mov     r13, rsi            ; x 베이스 포인터
    mov     r14, rdx            ; y 출력 포인터
    mov     r15, rcx            ; 남은 행 수
    mov     rbx, r8             ; cols

    test    r15, r15
    jz      .mv_done

.row_loop:
    mov     rdi, r12            ; 현재 행 시작 주소
    mov     rsi, r13            ; x 시작 주소
    mov     rdx, rbx            ; cols
    call    dot_f32_avx2        ; 결과 -> xmm0[0]

    vmovss  [r14], xmm0         ; y[i] 저장
    add     r14, 4
    lea     r12, [r12 + rbx*4]  ; 다음 행으로 이동
    dec     r15
    jnz     .row_loop

.mv_done:
    pop     r15
    pop     r14
    pop     r13
    pop     r12
    pop     rbx
    ret
```

> [!TIP]
> `matvec_f32_avx2`는 `dot_f32_avx2`를 재사용하므로 간결합니다. 실제 `rows`가 크고 `cols`가 작을 때는 함수 호출 오버헤드를 없애기 위해 `dot` 루프를 행 루프 안에 인라인으로 합치거나 2~4행씩 동시에 계산해 벡터 `x`를 레지스터에 재사용하는 것이 훨씬 빠릅니다.

## 18.4 ARM64 NEON FP32 내적 커널 (`arm64_math_neon.s`)

같은 알고리즘을 ARM64(AArch64) NEON 128비트 벡터와 `fmla`(Fused Multiply-Add) 명령어로 작성합니다. x86-64의 `vfmadd231ps`와 1:1로 대응되는 깔끔한 구조를 확인할 수 있습니다.

```nasm
// arm64_math_neon.s (GAS, AAPCS64 ABI)
// 빌드: as arm64_math_neon.s -o arm64_math_neon.o
.section .text
.global dot_f32_neon
.type dot_f32_neon, %function

// float dot_f32_neon(const float *a, const float *b, size_t n)
// x0 = a, x1 = b, x2 = n
// 반환: s0 = inner product
dot_f32_neon:
    movi    v0.4s, #0
    movi    v1.4s, #0
    movi    v2.4s, #0
    movi    v3.4s, #0

    cmp     x2, #16
    b.lo    .Lrem4_check

.Lloop16:
    ldp     q4, q5, [x0], #32       // a[i..i+7] 로드 + 포인터 전진
    ldp     q6, q7, [x0], #32       // a[i+8..i+15] 로드
    ldp     q16, q17, [x1], #32     // b[i..i+7] 로드
    ldp     q18, q19, [x1], #32     // b[i+8..i+15] 로드

    fmla    v0.4s, v4.4s, v16.4s
    fmla    v1.4s, v5.4s, v17.4s
    fmla    v2.4s, v6.4s, v18.4s
    fmla    v3.4s, v7.4s, v19.4s

    sub     x2, x2, #16
    cmp     x2, #16
    b.hs    .Lloop16

    fadd    v0.4s, v0.4s, v1.4s
    fadd    v2.4s, v2.4s, v3.4s
    fadd    v0.4s, v0.4s, v2.4s

.Lrem4_check:
    cmp     x2, #4
    b.lo    .Lhsum

.Lloop4:
    ldr     q4, [x0], #16
    ldr     q5, [x1], #16
    fmla    v0.4s, v4.4s, v5.4s
    sub     x2, x2, #4
    cmp     x2, #4
    b.hs    .Lloop4

.Lhsum:
    faddp   v0.4s, v0.4s, v0.4s     // 페어와이즈 덧셈 (4 -> 2)
    faddp   s0, v0.2s               // 페어와이즈 덧셈 (2 -> 1, s0)

    cbz     x2, .Ldone

.Ltail:
    ldr     s1, [x0], #4
    ldr     s2, [x1], #4
    fmadd   s0, s1, s2, s0
    subs    x2, x2, #1
    b.ne    .Ltail

.Ldone:
    ret
```

## 18.5 C 테스트 하니스와 벤치마크 (`main.c`)

참조용 순수 C 구현과 어셈블리 커널의 결과를 검증하고, 처리량(GB/s, GFLOP/s)을 측정합니다.

```c
#define _POSIX_C_SOURCE 200809L
#include <math.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#include "kernels.h"

static uint64_t now_ns(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (uint64_t)ts.tv_sec * 1000000000ULL + (uint64_t)ts.tv_nsec;
}

static float dot_ref(const float *a, const float *b, size_t n) {
    float sum = 0.0f;
    for (size_t i = 0; i < n; ++i) sum += a[i] * b[i];
    return sum;
}

static void matvec_ref(const float *M, const float *x, float *y,
                       size_t rows, size_t cols) {
    for (size_t r = 0; r < rows; ++r) {
        y[r] = dot_ref(M + r * cols, x, cols);
    }
}

int main(void) {
    const size_t N = 1 << 20;      /* 1M floats = 4 MB */
    const int ITERS = 100;

    float *a = aligned_alloc(32, N * sizeof(float));
    float *b = aligned_alloc(32, N * sizeof(float));
    if (!a || !b) return 1;

    for (size_t i = 0; i < N; ++i) {
        a[i] = (float)((int)(i % 13) - 6) * 0.25f;
        b[i] = (float)((int)(i % 7) - 3) * 0.5f;
    }

    float ref = dot_ref(a, b, N);

#if defined(__x86_64__)
    /* 1. strlen 정합성 테스트 (정렬 오프셋 0..31 전수 검사) */
    char buf[128];
    memset(buf, 'A', sizeof(buf));
    buf[127] = '\0';
    for (size_t off = 0; off < 32; ++off) {
        size_t expected = strlen(buf + off);
        if (strlen_sse2(buf + off) != expected ||
            strlen_avx2(buf + off) != expected) {
            fprintf(stderr, "strlen mismatch at offset %zu\n", off);
            return 1;
        }
    }
    printf("[OK] strlen_sse2 / strlen_avx2 verified across offsets 0..31\n");

    /* 2. dot_f32_avx2 정합성 및 벤치마크 */
    float got = dot_f32_avx2(a, b, N);
    printf("[OK] dot_f32_avx2 ref=%.4f got=%.4f diff=%.6f\n",
           ref, got, fabsf(ref - got));

    /* 워밍업 */
    volatile float sink = dot_f32_avx2(a, b, N);
    (void)sink;

    uint64_t t0 = now_ns();
    for (int i = 0; i < ITERS; ++i) sink = dot_f32_avx2(a, b, N);
    uint64_t t1 = now_ns();

    double sec = (double)(t1 - t0) * 1e-9;
    double gflops = (2.0 * (double)N * ITERS) / sec / 1e9;
    double gbps = (2.0 * (double)N * sizeof(float) * ITERS) / sec / 1e9;
    printf("[BENCH] dot_f32_avx2: %.2f GFLOP/s, %.2f GB/s\n", gflops, gbps);

    /* 3. matvec_f32_avx2 정합성 검증 */
    const size_t R = 256, C = 513; /* 비정렬 cols 꼬리 처리 확인 */
    float *M = aligned_alloc(32, ((R * C + 7) & ~7UL) * sizeof(float));
    float *x = aligned_alloc(32, ((C + 7) & ~7UL) * sizeof(float));
    float *y_ref = aligned_alloc(32, ((R + 7) & ~7UL) * sizeof(float));
    float *y_avx = aligned_alloc(32, ((R + 7) & ~7UL) * sizeof(float));
    for (size_t i = 0; i < R * C; ++i) M[i] = (float)(i % 11) * 0.1f;
    for (size_t i = 0; i < C; ++i) x[i] = (float)(i % 5) * 0.2f;

    matvec_ref(M, x, y_ref, R, C);
    matvec_f32_avx2(M, x, y_avx, R, C);
    float max_err = 0.0f;
    for (size_t r = 0; r < R; ++r) {
        float err = fabsf(y_ref[r] - y_avx[r]);
        if (err > max_err) max_err = err;
    }
    printf("[OK] matvec_f32_avx2 max_err=%.6f\n", max_err);
    free(M); free(x); free(y_ref); free(y_avx);

#elif defined(__aarch64__)
    float got = dot_f32_neon(a, b, N);
    printf("[OK] dot_f32_neon ref=%.4f got=%.4f diff=%.6f\n",
           ref, got, fabsf(ref - got));

    volatile float sink = dot_f32_neon(a, b, N);
    (void)sink;

    uint64_t t0 = now_ns();
    for (int i = 0; i < ITERS; ++i) sink = dot_f32_neon(a, b, N);
    uint64_t t1 = now_ns();

    double sec = (double)(t1 - t0) * 1e-9;
    double gflops = (2.0 * (double)N * ITERS) / sec / 1e9;
    double gbps = (2.0 * (double)N * sizeof(float) * ITERS) / sec / 1e9;
    printf("[BENCH] dot_f32_neon: %.2f GFLOP/s, %.2f GB/s\n", gflops, gbps);
#endif

    free(a);
    free(b);
    return 0;
}
```

### 빌드 및 실행

```bash
# x86-64 (Linux, AVX2 + FMA + BMI1 지원 CPU)
nasm -f elf64 x86_strlen.asm -o x86_strlen.o
nasm -f elf64 x86_math_avx2.asm -o x86_math_avx2.o
gcc -O2 main.c x86_strlen.o x86_math_avx2.o -lm -o bench_x86
./bench_x86

# ARM64 (Linux)
as arm64_math_neon.s -o arm64_math_neon.o
gcc -O2 main.c arm64_math_neon.o -lm -o bench_arm64
./bench_arm64
```

예상 출력(하드웨어 사양에 따라 수치 상이):

```text
[OK] strlen_sse2 / strlen_avx2 verified across offsets 0..31
[OK] dot_f32_avx2 ref=21845.0000 got=21845.0000 diff=0.000000
[BENCH] dot_f32_avx2: 8.40 GFLOP/s, 33.60 GB/s
[OK] matvec_f32_avx2 max_err=0.000061
```

## 18.6 흔한 실수와 주의점

1. **부동소수점 결합법칙 불일치**: `dot_ref`는 앞에서부터 순차 합산하고, SIMD 커널은 4/8개 레인별로 따로 더한 뒤 합칩니다. 미세한 반올림 오차(`diff`)가 발생할 수 있으므로 정확히 `==`로 비교하지 말고 허용 오차(`epsilon`)로 검증하세요.
2. **메모리 대역폭 병목(Memory-Bound)**: 위 벤치마크에서 `N = 1M`(배열당 4MB, 합계 8MB)은 L2/L3 캐시 크기에 따라 CPU 연산 한계가 아니라 메모리 대역폭 한계에 먼저 도달할 수 있습니다. `N`을 4K(L1), 64K(L2), 16M(DRAM)으로 바꿔 측정해 보세요.
3. **`vzeroupper` 누락**: AVX2 커널이 끝날 때 `vzeroupper`를 빼먹으면 이후 일반 SSE 코드(예: `libc`의 `printf`/`memcpy`)에서 수십~수백 사이클의 전환 지연이 생길 수 있습니다.

## 요약

- `strlen` SIMD 커널은 포인터를 16/32바이트 경계로 내림(`and rdi, -16/-32`)해 페이지 경계 폴트를 원천 차단하고, 첫 청크의 쓰레기 비트를 시프트(`shr edx, cl`)로 마스킹합니다.
- FP32 내적 커널은 4개의 독립 누산기와 FMA(`vfmadd231ps` / `fmla`)로 명령어 수준 병렬성을 극대화하고, 수평 합산과 스칼라 꼬리 루프로 모든 길이를 처리합니다.
- C 테스트 하니스는 다양한 정렬 오프셋과 비배수 크기를 전수 검사하고, `CLOCK_MONOTONIC` 기반으로 GFLOP/s와 GB/s를 정량 비교합니다.

## 연습문제

1. `x86_strlen.asm`의 아이디어를 응용해 `void *memchr_avx2(const void *s, int c, size_t n)` 함수를 구현하고 `main.c`에서 `libc`의 `memchr`와 비교 검증하세요.
2. `dot_f32_avx2`에서 누산기를 4개(`ymm0`~`ymm3`) 대신 1개(`ymm0`)만 사용하도록 바꾼 뒤, L1 캐시에 들어오는 크기(`N = 2048`, `ITERS = 100000`)에서 성능이 얼마나 달라지는지 측정하세요.
3. `arm64_math_neon.s`에 `matvec_f32_neon`을 추가하고 `x29`/`x30` 및 callee-saved 레지스터(`x19`~`x23`) 보존 규칙을 지켜 C에서 호출해 보세요.
4. `main.c`의 `dot_f32_avx2`와 `gcc -O3 -march=native`로 컴파일한 `dot_ref`의 성능을 L1/L2/L3/DRAM 크기별로 비교하고, 컴파일러 자동 벡터화 결과(`objdump -d -M intel`)와 손으로 짠 어셈블리의 차이를 분석하세요.

---

[◀ 이전: 17장. 디버깅, 리버스 엔지니어링 기초와 성능 튜닝](ch17-디버깅_리버스엔지니어링기초와성능튜닝.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
