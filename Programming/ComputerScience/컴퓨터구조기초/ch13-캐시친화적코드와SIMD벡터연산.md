# 13장. 캐시 친화적 코드와 SIMD 벡터 연산

[◀ 이전: 12장. 메모리 계층과 캐시 원리](ch12-메모리계층과캐시원리.md) | [📖 목차](00-목차.md) | [다음: 14장. 가상 메모리 하드웨어와 MMU, TLB ▶](ch14-가상메모리하드웨어와MMU_TLB.md)

---

## 13.1 캐시 친화적(Cache-Friendly) 설계 원칙

알고리즘의 시간 복잡도($O(N \log N)$, $O(N)$)가 같더라도, 메모리 접근 패턴에 따라 실제 실행 속도는 **5배에서 30배 이상** 차이가 날 수 있습니다. 현대 CPU에서는 연산 횟수보다 **캐시 라인 효율**과 **하드웨어 프리페처(Prefetcher) 활용**이 성능을 좌우하는 경우가 훨씬 많습니다.

### 핵심 원칙 3가지

1. **연속 메모리와 순차 접근**: 포인터 체이싱(연결 리스트, 깊은 트리) 대신 연속 배열(`std::vector`, 평탄화된 배열)을 우선합니다.
2. **작업 데이터 밀도 높이기**: 현재 루프에서 실제로 쓰는 필드만 캐시 라인에 촘촘히 배치합니다.
3. **워킹 셋을 캐시 안에 유지**: 루프 타일링(Blocking) 기법으로 대용량 데이터를 L1/L2 캐시 크기의 블록으로 쪼개어 재사용합니다.

---

## 13.2 AoS(Array of Structures) vs SoA(Structure of Arrays)

게임 엔진, 물리 시뮬레이션, 데이터 분석 파이프라인에서 가장 대표적인 캐시 최적화 기법이 **AoS를 SoA로 전환**하는 것입니다.

### AoS: 객체 지향적으로 익숙하지만 캐시 비효율적

```c
// AoS (Array of Structures): 파티클 하나가 48바이트라고 가정
typedef struct {
    float x, y, z;       // 12B - 위치 업데이트에서 사용
    float vx, vy, vz;    // 12B - 위치 업데이트에서 사용
    float r, g, b, a;    // 16B - 렌더링에서만 사용
    int   id;            //  4B - 디버깅/식별용
    int   flags;         //  4B - 상태 플래그
} ParticleAoS;

void update_aos(ParticleAoS *p, size_t n, float dt) {
    for (size_t i = 0; i < n; i++) {
        p[i].x += p[i].vx * dt;
        p[i].y += p[i].vy * dt;
        p[i].z += p[i].vz * dt;
    }
}
```

`update_aos()`는 각 파티클의 48바이트 중 24바이트(`x, y, z, vx, vy, vz`)만 사용하지만, CPU는 64바이트 캐시 라인을 통째로 읽어 오므로 색상(`r, g, b, a`), `id`, `flags`가 대역폭의 절반을 낭비합니다. 게다가 SIMD 레지스터에 `x` 값 8개를 한 번에 올릴 수 없어 Gather/Shuffle 비용이 발생합니다.

### SoA: 필드별 연속 배치로 캐시·SIMD 극대화

```c
// SoA (Structure of Arrays)
typedef struct {
    float *x, *y, *z;
    float *vx, *vy, *vz;
    float *r, *g, *b, *a;
    int   *id, *flags;
} ParticlesSoA;

void update_soa(ParticlesSoA *p, size_t n, float dt) {
    for (size_t i = 0; i < n; i++) {
        p->x[i] += p->vx[i] * dt;
        p->y[i] += p->vy[i] * dt;
        p->z[i] += p->vz[i] * dt;
    }
}
```

```text
AoS 메모리 배치 (1 캐시 라인 = 64B):
[ x0 y0 z0 vx0 vy0 vz0 | r0 g0 b0 a0 id0 fl0 | x1 y1 z1 vx1 ... ]
  ~~~~~~~ 사용함 ~~~~~~~   ~~~~~ 낭비됨 ~~~~~~

SoA 메모리 배치 (각 배열이 100% 유효 데이터):
x[]:  [ x0  x1  x2  x3  x4  x5  x6  x7  ... x15 ]  (64B = float 16개!)
vx[]: [ vx0 vx1 vx2 vx3 vx4 vx5 vx6 vx7 ... vx15 ] (64B = float 16개!)
```

SoA 구조에서는 64바이트 캐시 라인을 가져오면 버려지는 바이트가 **0바이트**이며, 컴파일러가 별도의 셔플 명령어 없이 즉시 **AVX2(8개 float 동시 연산)** 또는 **ARM NEON(4개 float 동시 연산)**으로 자동 벡터화(Auto-Vectorization)할 수 있습니다.

> **실무 팁: AoSoA (Hybrid)**  
> 완전히 쪼개진 SoA가 캐시 스트림 수를 너무 늘리거나 객체 단위 랜덤 접근에 불리할 때는, 4개 또는 8개 단위로 묶은 `struct { float x[8], y[8], z[8]; }` 형태의 **AoSoA(Array of Structures of Arrays)**가 두 방식의 장점을 결합합니다.

---

## 13.3 루프 교환(Loop Interchange)과 타일링(Tiling)

행렬 연산 $C = A \times B$는 캐시 친화성의 교과서적인 예제입니다. C/C++은 2차원 배열을 **행 우선(Row-Major)**으로 저장합니다.

### 기본 `i-j-k` 순서의 문제점

```c
// 나쁜 예: B[k][j]가 열 우선으로 접근되어 매 스텝마다 N * 4바이트를 건너뜀
for (size_t i = 0; i < N; i++) {
    for (size_t j = 0; j < N; j++) {
        float sum = 0.0f;
        for (size_t k = 0; k < N; k++) {
            sum += A[i * N + k] * B[k * N + j]; // 캐시 미스 폭주!
        }
        C[i * N + j] = sum;
    }
}
```

### 개선 1: `i-k-j` 루프 교환

```c
// 좋은 예: 내부 루프에서 C[i][j]와 B[k][j] 모두 연속(stride=1) 접근
for (size_t i = 0; i < N; i++) {
    for (size_t k = 0; k < N; k++) {
        float a_ik = A[i * N + k]; // 루프 불변 값 레지스터 고정
        for (size_t j = 0; j < N; j++) {
            C[i * N + j] += a_ik * B[k * N + j];
        }
    }
}
```

### 개선 2: 캐시 블로킹 / 타일링(Tiling)

행렬 $N$이 수천 단위로 커지면 한 행($N \times 4\text{ B}$)조차 여러 개가 모여 L1/L2 캐시를 초과합니다. 이때 행렬을 `BS × BS` 크기의 작은 타일로 나누어 계산합니다. (예: `float` 기준 `BS = 32` 또는 `64`면 타일 하나가 `32 × 32 × 4B = 4KB`, 3개의 타일이 L1 32KB 안에 넉넉히 들어갑니다.)

```c
#define BS 64

void matmul_tiled(const float *A, const float *B, float *C, size_t N) {
    for (size_t ii = 0; ii < N; ii += BS) {
        for (size_t kk = 0; kk < N; kk += BS) {
            for (size_t jj = 0; jj < N; jj += BS) {
                for (size_t i = ii; i < ii + BS && i < N; i++) {
                    for (size_t k = kk; k < kk + BS && k < N; k++) {
                        float a_ik = A[i * N + k];
                        for (size_t j = jj; j < jj + BS && j < N; j++) {
                            C[i * N + j] += a_ik * B[k * N + j];
                        }
                    }
                }
            }
        }
    }
}
```

| 방식 (`N = 1024`, `float`) | 예상 실행 시간 | 핵심 원인 |
| --- | --- | --- |
| 기본 `i-j-k` | ~1,400 ms | `B[k][j]` 스트라이드 미스 + TLB 미스 |
| 루프 교환 `i-k-j` | ~180 ms | 내부 루프 공간 지역성 + 자동 벡터화 |
| 타일링 `i-k-j` (`BS=64`) | ~95 ms | L1/L2 캐시 재사용 극대화 |
| OpenBLAS / 수동 AVX2+언롤링 | ~15~25 ms | 레지스터 타일링 + FMA 파이프라인 포화 |

---

## 13.4 SIMD(Single Instruction, Multiple Data) 벡터 연산

캐시 친화적인 코드가 데이터를 CPU 코어까지 빠르게 공급해 준다면, **SIMD**는 하나의 명령어로 여러 개의 데이터를 동시에 연산하여 **처리량(Throughput)**을 극대화하는 기술입니다.

```mermaid
flowchart LR
    subgraph Scalar["스칼라 연산 (4회 명령)"]
        S1["a0 + b0 → c0"]
        S2["a1 + b1 → c1"]
        S3["a2 + b2 → c2"]
        S4["a3 + b3 → c3"]
    end
    subgraph Vector["SIMD 128-bit 연산 (1회 명령)"]
        V1["[a3 | a2 | a1 | a0] + [b3 | b2 | b1 | b0] → [c3 | c2 | c1 | c0]"]
    end
```

### x86-64와 ARM64의 주요 SIMD 확장 비교

| 아키텍처 | 확장 명령어 세트 | 벡터 레지스터 | 폭(bit) | `float`(32-bit) 개수 | `int32` 개수 |
| --- | --- | --- | --- | --- | --- |
| x86-64 | SSE / SSE2 | `xmm0`~`xmm15` | 128 | 4 | 4 |
| x86-64 | **AVX2** + FMA | `ymm0`~`ymm15` | 256 | 8 | 8 |
| x86-64 | AVX-512 | `zmm0`~`zmm31` | 512 | 16 | 16 |
| ARM64 | **NEON** (ASIMD) | `v0`~`v31` | 128 | 4 | 4 |
| ARM64 | SVE / SVE2 | `z0`~`z31` | 128~2048(가변) | 4~64 | 4~64 |

> **정렬(Alignment)과 꼬리 루프(Tail Loop)**  
> SIMD로 메모리 데이터를 읽고 쓸 때는 배열 주소가 벡터 폭(AVX2: 32바이트, NEON: 16바이트)에 정렬되어 있는 것이 유리하며, 배열 길이 `n`이 벡터 폭의 배수가 아닐 때 남은 원소(`n % 8` 또는 `n % 4`)를 처리하는 **스칼라 꼬리 루프**를 반드시 두어야 합니다.

---

## 13.5 x86-64 AVX2 인트린식 실습

아래 코드는 AVX2와 FMA(`_mm256_fmadd_ps`)를 사용해 벡터의 곱셈-누적($\mathbf{y} \mathrel{+}= a \cdot \mathbf{x}$, SAXPY) 연산을 수행합니다.

```c
// saxpy_avx2.c — 컴파일: gcc -O3 -mavx2 -mfma -o saxpy_avx2 saxpy_avx2.c
#include <immintrin.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

void saxpy_avx2(size_t n, float a, const float *x, float *y) {
    __m256 va = _mm256_set1_ps(a); // a를 8개 레인에 브로드캐스트
    size_t i = 0;

    // 8개 float(256-bit) 단위 벡터 루프
    for (; i + 8 <= n; i += 8) {
        __m256 vx = _mm256_loadu_ps(&x[i]);         // 정렬 불필요 로드
        __m256 vy = _mm256_loadu_ps(&y[i]);
        __m256 vr = _mm256_fmadd_ps(va, vx, vy);    // a * x + y (1 명령어!)
        _mm256_storeu_ps(&y[i], vr);
    }

    // 남은 원소를 위한 스칼라 꼬리 루프
    for (; i < n; i++) {
        y[i] += a * x[i];
    }
}

int main(void) {
    const size_t n = 1003; // 일부러 8의 배수가 아닌 크기 사용
    float *x = aligned_alloc(32, ((n * sizeof(float) + 31) / 32) * 32);
    float *y = aligned_alloc(32, ((n * sizeof(float) + 31) / 32) * 32);
    if (!x || !y) return 1;

    for (size_t i = 0; i < n; i++) {
        x[i] = (float)i;
        y[i] = 1.0f;
    }

    saxpy_avx2(n, 2.5f, x, y);
    printf("y[0]=%.1f, y[10]=%.1f, y[1002]=%.1f\n", y[0], y[10], y[1002]);

    free(x);
    free(y);
    return 0;
}
```

실행 결과:

```text
y[0]=1.0, y[10]=26.0, y[1002]=2506.0
```

이 코드가 x86-64 어셈블리로 변환되면 내부 루프의 핵심은 다음과 같이 극도로 간결해집니다.

```nasm
.loop:
    vmovups  ymm1, [rsi + rax*4]    ; x[i..i+7] 로드
    vmovups  ymm2, [rdx + rax*4]    ; y[i..i+7] 로드
    vfmadd231ps ymm2, ymm1, ymm0    ; y += a * x (8개 float 동시)
    vmovups  [rdx + rax*4], ymm2    ; 결과 저장
    add      rax, 8
    cmp      rax, rcx
    jb       .loop
```

---

## 13.6 ARM64 NEON 인트린식 실습

Apple Silicon(M1~M4)이나 AWS Graviton, 라즈베리 파이 4/5 같은 ARM64 환경에서는 `<arm_neon.h>`를 사용해 동일한 SAXPY 연산을 128비트(4개의 `float`) 단위로 작성합니다.

```c
// saxpy_neon.c — 컴파일(ARM64): gcc -O3 -o saxpy_neon saxpy_neon.c
#include <arm_neon.h>
#include <stddef.h>
#include <stdio.h>

void saxpy_neon(size_t n, float a, const float *x, float *y) {
    float32x4_t va = vdupq_n_f32(a); // a를 4개 레인에 복제
    size_t i = 0;

    for (; i + 4 <= n; i += 4) {
        float32x4_t vx = vld1q_f32(&x[i]);
        float32x4_t vy = vld1q_f32(&y[i]);
        float32x4_t vr = vfmaq_f32(vy, vx, va); // vy + vx * va (FMA)
        vst1q_f32(&y[i], vr);
    }

    for (; i < n; i++) {
        y[i] += a * x[i];
    }
}
```

### 소프트웨어 프리페치와 주의점

대부분의 순차 접근은 하드웨어 프리페처가 자동으로 감지해 미리 가져옵니다. 따라서 무분별한 `__builtin_prefetch()` 삽입은 오히려 명령어 수 증가와 캐시 오염을 일으킵니다. **불규칙하지만 다음 주소를 미리 알 수 있는 경우**(예: 해시 테이블 프로빙 체인, B-트리 노드 순회, 희소 행렬 연산)에만 선별적으로 적용하고 반드시 벤치마크로 검증해야 합니다.

### 컴파일러 자동 벡터화 확인

수동 인트린식을 작성하기 전에 컴파일러(`gcc`/`clang`)가 자동 벡터화에 성공했는지 먼저 확인하는 것이 현대적인 실무 순서입니다.

```bash
gcc -O3 -mavx2 -mfma -fopt-info-vec-optimized -fopt-info-vec-missed saxpy.c -o saxpy
```

포인터 별칭(Pointer Aliasing) 때문에 컴파일러가 벡터화를 포기할 때는 함수 매개변수에 **`restrict`** 키워드를 붙여 두 포인터가 겹치지 않음을 보장해 주면 즉시 벡터화되는 경우가 많습니다.

```c
void saxpy_auto(size_t n, float a, const float *restrict x, float *restrict y) {
    for (size_t i = 0; i < n; i++) {
        y[i] += a * x[i];
    }
}
```

---

## 요약

- 캐시 친화적 코드의 핵심은 **연속 메모리 배치**, **높은 데이터 밀도(SoA)**, **루프 교환·타일링을 통한 캐시 재사용**입니다.
- **AoS → SoA** 변환은 불필요한 필드로 인한 캐시 라인 낭비를 제거하고 SIMD 벡터 로드/스토어를 가능하게 합니다.
- **SIMD**는 x86-64의 AVX2(256-bit, `float` 8개)·AVX-512(512-bit, `float` 16개), ARM64의 NEON(128-bit, `float` 4개) 등을 활용해 단일 명령어로 병렬 연산을 수행합니다.
- 수동 인트린식 작성 전에 **`restrict`**와 `-fopt-info-vec` 등으로 컴파일러 자동 벡터화를 먼저 점검하고, 꼬리 루프(Tail Loop)와 정렬을 정확히 처리해야 합니다.

## 연습문제

1. 100만 개의 3차원 입자를 대상으로 `update_aos()`와 `update_soa()`를 구현하고 `-O3`로 컴파일하여 실행 시간을 비교해 보세요.
2. `N = 1024` 행렬 곱셈에서 `i-j-k`, `i-k-j`, 그리고 타일 크기 `BS = 16, 32, 64, 128`에 따른 실행 시간 변화를 측정하고 최적의 타일 크기를 L1/L2 캐시 용량과 연결 지어 설명하세요.
3. AVX2 인트린식(`_mm256_add_ps`, `_mm256_mul_ps`) 또는 ARM NEON 인트린식을 사용해 두 `float` 배열의 **내적(Dot Product)** 함수를 작성하고, 스칼라 버전과 결과 오차 및 속도를 비교하세요.
4. 컴파일러가 `restrict` 키워드 없이 `y[i] += a * x[i]` 루프를 벡터화할 때 런타임에 어떤 검사를 삽입하는지 어셈블리 출력(`-S`)이나 최적화 리포트로 확인해 보세요.

---

[◀ 이전: 12장. 메모리 계층과 캐시 원리](ch12-메모리계층과캐시원리.md) | [📖 목차](00-목차.md) | [다음: 14장. 가상 메모리 하드웨어와 MMU, TLB ▶](ch14-가상메모리하드웨어와MMU_TLB.md)
