# 13장. SIMD 벡터 연산과 성능 최적화

[◀ 이전: 12장. Web Worker와 멀티스레딩 (SharedArrayBuffer)](ch12-WebWorker와멀티스레딩_SharedArrayBuffer.md) | [📖 목차](00-목차.md) | [다음: 14장. WASM 바이너리 크기 최적화 ▶](ch14-WASM바이너리크기최적화.md)

---

멀티스레딩이 여러 CPU 코어로 작업을 나누는 **수평적 병렬화**라면, **SIMD(Single Instruction, Multiple Data)**는 단일 코어 안에서 하나의 명령어로 여러 데이터를 동시에 처리하는 **수직적 병렬화**입니다. WebAssembly 2.0 표준에 포함된 **128비트 고정 폭 SIMD(`v128`)**를 활용하면 이미지 필터, 오디오 DSP, 머신러닝 추론(양자화 행렬곱), 암호화·해싱 같은 계산 집약적 루프에서 추가 스레드 오버헤드 없이 2~6배 이상의 성능 향상을 얻을 수 있습니다.

이 장에서는 WASM `v128` 레지스터 모델과 레인(lane) 구조, Rust의 `core::arch::wasm32` 인트린식 및 LLVM 자동 벡터화, C++의 `wasm_simd128.h` 작성법, 그리고 런타임 기능 탐지와 최적화 검증 절차를 다룹니다.

---

## 13.1 WebAssembly SIMD(`v128`) 개요

WebAssembly 엔진(V8, SpiderMonkey, JavaScriptCore, Wasmtime 등)은 WASM의 `v128` 명령어를 실행 시점에 호스트 CPU의 네이티브 SIMD 명령어로 1:1에 가깝게 변환합니다.

- **x86-64**: SSE4.2 / AVX
- **ARM64 (Apple Silicon, 모바일)**: NEON

`v128`은 128비트(16바이트) 크기의 단일 벡터 타입이며, 실행하는 명령어에 따라 내부 비트들을 여러 개의 **레인(lane)**으로 해석합니다.

```mermaid
flowchart TB
    V["v128 (총 128비트 / 16바이트)"]
    V --- L16["i8x16: 8비트 정수 × 16레인"]
    V --- L8["i16x8: 16비트 정수 × 8레인"]
    V --- L4["i32x4 / f32x4: 32비트 × 4레인"]
    V --- L2["i64x2 / f64x2: 64비트 × 2레인"]
```

| 레인 해석 | 레인 수 | 비트 폭 | 대표 활용 분야 |
|---|---|---|---|
| `i8x16` / `u8x16` | 16 | 8-bit | RGBA 픽셀, 문자열 탐색, UTF-8 검증, 양자화 텐서 |
| `i16x8` / `u16x8` | 8 | 16-bit | PCM 오디오, HDR 이미지 중간 누적, 포화 연산 |
| `i32x4` / `f32x4` | 4 | 32-bit | 3D 벡터/행렬, DSP 필터, 신경망 추론, 물리 엔진 |
| `i64x2` / `f64x2` | 2 | 64-bit | 고정밀 수치 해석, 금융 계산, 비트 연산 |

### 주요 연산 카테고리

- **로드/스토어**: `v128.load`, `v128.store`, `v128.load8x8_u`(8비트 8개를 16비트로 확장하며 로드)
- **산술/포화 연산**: `f32x4.add`, `f32x4.mul`, `i8x16.add_sat_u`(0~255 범위 클램핑 자동 처리)
- **비교/마스크**: `f32x4.gt`, `i8x16.eq`, `v128.bitselect`(분기 없는 조건 선택)
- **셔플/스위즐**: `i8x16.shuffle`, `i8x16.swizzle`(RGBA↔BGRA 채널 재배열, 전치 행렬)

> [!NOTE]
> 최신 Chrome, Edge, Firefox, Safari, Node.js, Wasmtime은 모두 WASM 128-bit SIMD를 기본 지원합니다. 다만 구형 모바일 기기나 임베드 웹뷰 대응이 필요하다면 런타임 기능 탐지(`wasm-feature-detect`의 `simd()`)와 스칼라 폴백 빌드를 함께 제공하는 것이 안전합니다.

---

## 13.2 Rust에서 WASM SIMD 사용하기

Rust에서는 `wasm32` 타깃에 `simd128` 기능을 활성화하면 두 가지 방식으로 SIMD를 활용할 수 있습니다.

1. **자동 벡터화(Auto-Vectorization)**: 깔끔한 스칼라 루프를 작성하고 컴파일러(LLVM)가 자동으로 `v128` 명령어로 바꾸도록 유도합니다.
2. **명시적 인트린식(Explicit Intrinsics)**: `core::arch::wasm32::*` 함수로 개발자가 직접 레인 단위 연산을 작성해 예측 가능한 최대 성능을 확보합니다.

### 빌드 설정 (`.cargo/config.toml`)

```toml
[target.wasm32-unknown-unknown]
rustflags = ["-C", "target-feature=+simd128"]
```

또는 명령줄에서 일시적으로 활성화할 수 있습니다.

```bash
RUSTFLAGS="-C target-feature=+simd128" wasm-pack build --target web --release
```

### 예제 1: `f32` 배열 내적(Dot Product) — 명시적 `f32x4` SIMD

```rust
use wasm_bindgen::prelude::*;

#[cfg(target_arch = "wasm32")]
use core::arch::wasm32::*;

/// 스칼라 버전 (기준선 및 폴백용)
#[wasm_bindgen]
pub fn dot_product_scalar(a: &[f32], b: &[f32]) -> f32 {
    assert_eq!(a.len(), b.len());
    a.iter().zip(b.iter()).map(|(x, y)| x * y).sum()
}

/// 128비트 SIMD 버전 (한 번에 f32 4개씩 누적)
#[cfg(all(target_arch = "wasm32", target_feature = "simd128"))]
#[wasm_bindgen]
pub fn dot_product_simd(a: &[f32], b: &[f32]) -> f32 {
    assert_eq!(a.len(), b.len());
    let len = a.len();
    let chunks = len / 4;

    unsafe {
        let mut acc = f32x4_splat(0.0);
        let a_ptr = a.as_ptr();
        let b_ptr = b.as_ptr();

        for i in 0..chunks {
            let va = v128_load(a_ptr.add(i * 4) as *const v128);
            let vb = v128_load(b_ptr.add(i * 4) as *const v128);
            acc = f32x4_add(acc, f32x4_mul(va, vb));
        }

        // 수평 합산(Horizontal reduction): 4개 레인을 스칼라로 축약
        let mut sum = f32x4_extract_lane::<0>(acc)
            + f32x4_extract_lane::<1>(acc)
            + f32x4_extract_lane::<2>(acc)
            + f32x4_extract_lane::<3>(acc);

        // 4의 배수가 아닌 꼬리(tail) 원소 처리
        for i in (chunks * 4)..len {
            sum += a[i] * b[i];
        }
        sum
    }
}
```

### 예제 2: 이미지 밝기 조절 — 포화 덧셈(`u8x16_add_sat`)

일반 스칼라 코드는 픽셀마다 `min(255, max(0, px + delta))` 같은 분기 또는 클램핑이 필요하지만, SIMD 포화 덧셈 명령어(`u8x16_add_sat` / `u8x16_sub_sat`)는 한 명령어로 **16바이트(4픽셀 RGBA)**를 오버플로우 없이 즉시 처리합니다.

```rust
#[cfg(all(target_arch = "wasm32", target_feature = "simd128"))]
#[wasm_bindgen]
pub fn brighten_simd(rgba: &mut [u8], delta: u8) {
    let chunks = rgba.len() / 16;
    unsafe {
        // Alpha 채널은 건드리지 않도록 마스크 적용: R, G, B만 delta, A는 0
        let add_vec = u8x16(
            delta, delta, delta, 0,
            delta, delta, delta, 0,
            delta, delta, delta, 0,
            delta, delta, delta, 0,
        );
        let ptr = rgba.as_mut_ptr();

        for i in 0..chunks {
            let p = ptr.add(i * 16) as *mut v128;
            let px = v128_load(p);
            let brightened = u8x16_add_sat(px, add_vec);
            v128_store(p, brightened);
        }
    }

    // 남은 바이트 꼬리 처리
    for i in (chunks * 16)..rgba.len() {
        if i % 4 != 3 {
            rgba[i] = rgba[i].saturating_add(delta);
        }
    }
}
```

> [!TIP]
> WASM의 `v128.load`는 메모리 정렬(alignment)이 16바이트 배수가 아니어도 트랩을 일으키지 않고 정상 동작합니다. 다만 16바이트 정렬된 메모리에서 로드하면 실제 호스트 CPU(x86-64/ARM64)의 캐시 라인 경계 분할 패널티가 줄어 더 빠릅니다.

---

## 13.3 C++ / Emscripten에서 `wasm_simd128.h` 사용하기

C++에서는 `-msimd128` 플래그와 함께 `<wasm_simd128.h>` 헤더를 포함해 WASM 네이티브 SIMD 코드를 작성할 수 있습니다. 또한 기존 x86 SSE 코드베이스라면 `-msimd128 -msse4.2` 옵션으로 에뮬레이션 포팅도 가능합니다.

```cpp
// simd_scale.cpp
#include <wasm_simd128.h>
#include <cstddef>

extern "C" {

void scale_and_bias_simd(const float* in, float* out, size_t n,
                         float scale, float bias) {
    v128_t v_scale = wasm_f32x4_splat(scale);
    v128_t v_bias = wasm_f32x4_splat(bias);

    size_t i = 0;
    for (; i + 4 <= n; i += 4) {
        v128_t x = wasm_v128_load(in + i);
        v128_t y = wasm_f32x4_add(wasm_f32x4_mul(x, v_scale), v_bias);
        wasm_v128_store(out + i, y);
    }

    // 꼬리 원소 처리
    for (; i < n; ++i) {
        out[i] = in[i] * scale + bias;
    }
}

}
```

```bash
em++ simd_scale.cpp -O3 -msimd128 -sEXPORTED_FUNCTIONS=_scale_and_bias_simd -o simd_scale.js
```

### 컴파일된 WASM에 SIMD 명령어가 실제 들어갔는지 확인하기

`wasm2wat`(WABT)이나 `wasm-objdump`를 사용해 최적화 결과물을 직접 검사하는 습관이 중요합니다.

```bash
wasm-objdump -d pkg/my_module_bg.wasm | grep -E "v128\.load|f32x4\.mul|u8x16\.add_sat" | head -n 15
```

예상 출력:

```text
 0004a2: fd 00 02 00                | v128.load 2 0
 0004a6: fd 00 02 00                | v128.load 2 0
 0004aa: fd e6                      | f32x4.mul
 0004ac: fd e4                      | f32x4.add
 0004b4: fd 0b 02 00                | v128.store 2 0
```

`fd` 접두사(prefix)는 WASM SIMD 명령어 집합의 옵코드 접두사입니다. `wasm-objdump`에서 이러한 명령어가 보이지 않는다면 `target-feature=+simd128` 플래그가 누락되었거나, 루프 내 앨리어싱·패닉 분기 때문에 자동 벡터화가 실패한 것입니다.

---

## 13.4 성능을 끌어올리는 실무 최적화 체크리스트

SIMD 인트린식을 쓰는 것 외에도, 메모리 레이아웃과 루프 구조가 성능을 크게 좌우합니다.

### 1) AoS 대신 SoA 레이아웃 고려하기

파티클 시스템처럼 `(x, y, z, vx, vy, vz)`가 번갈아 놓인 **AoS(Array of Structures)** 구조는 한 번에 `x` 좌표 4개를 로드하기 어렵고 셔플 비용이 듭니다. `xs[]`, `ys[]`, `zs[]`처럼 같은 필드끼리 묶인 **SoA(Structure of Arrays)** 구조로 바꾸면 연속 `v128.load`가 가능해져 메모리 대역폭과 SIMD 효율이 극대화됩니다.

### 2) 루프 내부 경계 검사(Bounds Check)와 패닉 제거

Rust에서 `a[i]`로 인덱싱하면 컴파일러가 매 반복마다 범위 검사를 삽입해 자동 벡터화를 방해할 수 있습니다. `chunks_exact(4)` 이터레이터를 사용하면 범위 검사가 루프 바깥으로 빠져나와 LLVM이 안전하게 벡터화합니다.

### 3) 분기(Branch) 대신 `bitselect` 사용하기

```rust
// v128_bitselect(a, b, mask): mask의 각 비트가 1이면 a, 0이면 b 선택
let gt_zero = f32x4_gt(x, zero);
let relu = v128_bitselect(x, zero, gt_zero);
```

조건 분기가 사라지므로 파이프라인 스톨(pipeline stall)과 분기 예측 실패가 없습니다.

### 4) 성능 벤치마크 주의사항

```javascript
// JS → WASM 호출 경계 비용을 분리해 순수 연산 시간 측정
function benchmark(fn, iterations = 20) {
  // JIT 워밍업
  for (let i = 0; i < 3; i++) fn();

  const samples = [];
  for (let i = 0; i < iterations; i++) {
    const t0 = performance.now();
    fn();
    samples.push(performance.now() - t0);
  }
  samples.sort((a, b) => a - b);
  return samples[Math.floor(samples.length / 2)]; // 중앙값(median) 반환
}
```

> [!WARNING]
> **Relaxed SIMD**(`relaxed-simd`) 제안은 FMA(Fused Multiply-Add)나 플랫폼별 미세한 반올림 차이를 허용해 더 높은 성능을 제공하지만, 서로 다른 CPU 아키텍처 간에 **비트 단위로 동일한 결과(determinism)**가 보장되지 않습니다. 물리 시뮬레이션 리플레이나 암호화처럼 결정론이 중요한 모듈에는 표준 `simd128`만 사용하십시오.

---

## 13.5 런타임 기능 탐지와 자동 폴백

브라우저에서 SIMD 모듈을 안전하게 로드하려면 `wasm-feature-detect`를 사용합니다.

```javascript
import { simd } from 'wasm-feature-detect';

export async function initComputeModule() {
  const hasSimd = await simd();
  if (hasSimd) {
    const mod = await import('./pkg-simd/compute.js');
    await mod.default();
    return { mode: 'simd', mod };
  }
  const mod = await import('./pkg-scalar/compute.js');
  await mod.default();
  return { mode: 'scalar', mod };
}
```

### SIMD + 멀티스레딩 결합 효과

12장의 `SharedArrayBuffer` 멀티스레딩과 이 장의 `simd128`을 함께 적용하면 **코어 수 × 레인 폭**에 가까운 곱셈 효과를 기대할 수 있습니다. 예를 들어 4K RGBA 이미지 밝기/색조 보정에서 전형적인 속도 비교는 다음과 같습니다.

```text
4K RGBA (3840x2160, 33.18 MB), 100회 반복 중앙값
Scalar JS:               18.4 ms
Scalar WASM (1T):         6.2 ms
SIMD WASM (1T, u8x16):    1.5 ms  (4.1x faster than Scalar WASM)
SIMD + Rayon (4T):        0.6 ms  (메모리 대역폭 한계에 근접)
```

---

## 요약

- WASM `v128` SIMD는 128비트 레지스터를 `i8x16`, `i16x8`, `f32x4` 등으로 해석해 호스트 CPU의 SSE/AVX/NEON 명령어로 실행하는 표준 데이터 병렬 기능입니다.
- Rust는 `RUSTFLAGS="-C target-feature=+simd128"`과 `core::arch::wasm32` 인트린식을, C++ Emscripten은 `-msimd128`과 `<wasm_simd128.h>`를 사용합니다.
- `wasm-objdump -d`로 실제 `v128.load`, `f32x4.mul`, `u8x16.add_sat` 같은 `fd` 접두사 명령어가 생성되었는지 반드시 검증합니다.
- SoA 데이터 레이아웃, `chunks_exact`로 경계 검사 제거, `bitselect`를 이용한 분기 제거가 SIMD 효율을 극대화하는 핵심 기법입니다.
- 구형 환경 호환을 위해 `wasm-feature-detect`의 `simd()`로 스칼라 폴백 경로를 유지하고, 결정론이 중요한 곳에서는 Relaxed SIMD 사용에 주의합니다.

## 연습문제

1. `dot_product_simd` 함수를 수정하여, 하나의 `acc` 레지스터 대신 2개의 누적기(`acc0`, `acc1`)로 **루프 언롤링(loop unrolling)**을 적용해 보세요. 벡터 길이가 1,000,000일 때 단일 누적기 버전 대비 속도 차이를 측정해 보세요.
2. `RGBA` 이미지 버퍼의 R 채널과 B 채널을 맞바꾸는(RGBA ↔ BGRA) 함수를 `i8x16.swizzle` 또는 `i8x16.shuffle` 인트린식으로 구현하고, 스칼라 구현과 결과를 비교 검증해 보세요.
3. Rust로 작성한 스칼라 `f32` 합산 함수와 `chunks_exact(4)` 기반 함수에 `+simd128` 옵션을 준 뒤, `wasm-objdump -d` 출력으로 LLVM 자동 벡터화가 실제 적용되었는지 확인해 보세요.

---

[◀ 이전: 12장. Web Worker와 멀티스레딩 (SharedArrayBuffer)](ch12-WebWorker와멀티스레딩_SharedArrayBuffer.md) | [📖 목차](00-목차.md) | [다음: 14장. WASM 바이너리 크기 최적화 ▶](ch14-WASM바이너리크기최적화.md)
