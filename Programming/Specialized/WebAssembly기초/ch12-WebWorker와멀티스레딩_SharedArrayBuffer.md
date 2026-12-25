# 12장. Web Worker와 멀티스레딩 (SharedArrayBuffer)

[◀ 이전: 11장. Canvas·WebGL·SDL 포팅 기초](ch11-Canvas_WebGL_SDL포팅기초.md) | [📖 목차](00-목차.md) | [다음: 13장. SIMD 벡터 연산과 성능 최적화 ▶](ch13-SIMD벡터연산과성능최적화.md)

---

WebAssembly는 단일 스레드에서도 JavaScript보다 예측 가능하고 빠른 성능을 제공하지만, 이미지·영상 처리, 물리 시뮬레이션, 대규모 수치 계산처럼 CPU를 집약적으로 사용하는 작업을 브라우저 메인 스레드에서 실행하면 UI가 멈추고 프레임 드랍이 발생합니다. 브라우저에서 진정한 병렬 연산을 구현하려면 **Web Worker**로 연산을 오프로드하고, **SharedArrayBuffer**와 **Atomics** 기반의 공유 선형 메모리를 통해 여러 스레드가 복사 비용 없이 데이터를 주고받아야 합니다.

이 장에서는 WebAssembly 스레드 모델의 내부 구조, 보안 격리 정책(COOP/COEP), `SharedArrayBuffer`와 `atomics` 제안, Rust의 `wasm-bindgen-rayon` 실전 구성, 그리고 C++ Emscripten의 Pthreads 포팅 방법까지 실무 관점에서 정리합니다.

---

## 12.1 브라우저 메인 스레드 블로킹과 Web Worker 구조

브라우저의 메인 스레드는 JavaScript 실행, DOM 업데이트, 레이아웃 계산, 페인트, 사용자 입력 이벤트를 하나의 이벤트 루프에서 처리합니다. 예를 들어 4K 이미지(3840×2160)의 픽셀 약 830만 개에 블러 필터를 적용하는 WASM 함수를 메인 스레드에서 호출하면, 연산이 끝날 때까지 클릭 이벤트와 스크롤이 반응하지 않습니다.

### 단일 Worker 오프로드 vs 공유 메모리 멀티스레딩

Web Worker와 WebAssembly를 결합하는 방식은 크게 두 가지로 나뉩니다.

```mermaid
flowchart LR
    subgraph Single["방식 1: 메시지 패싱 (단일/다중 Worker)"]
        M1["Main Thread"] -->|"postMessage (복사/Transfer)"| W1["Worker A (독립 Linear Memory)"]
        W1 -->|"postMessage (결과 반환)"| M1
    end

    subgraph Shared["방식 2: 공유 메모리 멀티스레딩"]
        M2["Main Thread"] --- SAB["SharedArrayBuffer (공유 Linear Memory)"]
        W2["Worker 1"] --- SAB
        W3["Worker 2"] --- SAB
        W4["Worker N"] --- SAB
    end
```

| 비교 항목 | `postMessage` + Transferable | `SharedArrayBuffer` + Atomics |
|---|---|---|
| 메모리 모델 | Worker마다 독립된 선형 메모리 | 모든 Worker가 하나의 선형 메모리 공유 |
| 데이터 전달 비용 | 복사 또는 소유권 이전(O(1)이나 버퍼 재사용 번거로움) | 포인터(오프셋) 전달만으로 제로 카피 공유 |
| 동기화 도구 | 이벤트 메시지(`onmessage`) | `Atomics.wait`/`notify`, Mutex, Condvar |
| 보안 헤더 요구 | 불필요 | **COOP + COEP 필수** (`crossOriginIsolated`) |
| 적합한 작업 | 비교적 독립적인 단발성 연산 | 세밀한 작업 분할(Rayon, OpenMP, Pthreads) |

> [!TIP]
> 작업 단위가 크고 스레드 간 상태 공유가 거의 없다면 `SharedArrayBuffer` 없이도 **Worker 풀 + Transferable `ArrayBuffer`** 패턴만으로 충분한 성능을 얻을 수 있습니다. 공유 메모리는 여러 스레드가 같은 배열·그리드·프레임 버퍼를 동시에 읽고 써야 할 때 진가를 발휘합니다.

---

## 12.2 Cross-Origin Isolation: COOP와 COEP 설정

Spectre 같은 사이드 채널 공격으로 고정밀 타이머와 `SharedArrayBuffer`를 악용할 수 있다는 사실이 알려진 이후, 주요 브라우저는 **교차 출처 격리(Cross-Origin Isolation)** 환경에서만 `SharedArrayBuffer`를 활성화합니다.

브라우저의 개발자 도구 콘솔에서 `self.crossOriginIsolated` 값이 `true`여야 합니다. 이를 위해서는 HTML 문서를 서빙할 때 아래 두 HTTP 응답 헤더가 반드시 포함되어야 합니다.

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

### 각 헤더의 역할

- **`Cross-Origin-Opener-Policy: same-origin` (COOP)**: 현재 문서를 다른 출처의 팝업·탭과 동일한 브라우징 컨텍스트 그룹에서 분리합니다. `window.opener` 등을 통한 교차 출처 접근을 차단합니다.
- **`Cross-Origin-Embedder-Policy: require-corp` (COEP)**: 페이지가 로드하는 모든 하위 리소스(이미지, 스크립트, 폰트, WASM 파일 등)가 명시적으로 CORS 또는 CORP(`Cross-Origin-Resource-Policy: cross-origin`)를 허용하도록 강제합니다.

> [!WARNING]
> COEP `require-corp`를 켜면 외부 CDN에서 불러오는 폰트나 분석 스크립트, 이미지가 `CORP` 또는 `CORS` 헤더를 내려주지 않을 때 브라우저가 로드를 차단합니다. 외부 리소스를 직접 호스팅하거나 `<img crossorigin="anonymous">` 속성과 서버 측 CORS 헤더를 함께 점검해야 합니다.

### 주요 개발·운영 서버 설정 예시

**Vite (`vite.config.ts`)**:

```typescript
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
  preview: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
});
```

**Nginx**:

```nginx
server {
    listen 443 ssl http2;
    server_name app.example.com;

    add_header Cross-Origin-Opener-Policy "same-origin" always;
    add_header Cross-Origin-Embedder-Policy "require-corp" always;

    location ~ \.wasm$ {
        types { application/wasm wasm; }
        add_header Cross-Origin-Opener-Policy "same-origin" always;
        add_header Cross-Origin-Embedder-Policy "require-corp" always;
        add_header Cross-Origin-Resource-Policy "same-origin" always;
    }
}
```

**Python 로컬 테스트 서버 (`coi_server.py`)**:

```python
from http.server import HTTPServer, SimpleHTTPRequestHandler

class COIRequestHandler(SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header("Cross-Origin-Opener-Policy", "same-origin")
        self.send_header("Cross-Origin-Embedder-Policy", "require-corp")
        super().end_headers()

if __name__ == "__main__":
    HTTPServer(("127.0.0.1", 8080), COIRequestHandler).serve_forever()
```

Nginx에서 하위 `location` 블록 안에 `add_header`를 하나라도 선언하면 상위 `server` 블록의 `add_header` 상속이 무시되므로, `.wasm` location 블록에도 COOP/COEP 헤더를 반드시 다시 명시해야 합니다.

---

## 12.3 WASM Threads와 공유 선형 메모리

WebAssembly Threads 제안은 세 가지 핵심 요소로 구성됩니다.

1. **Shared Linear Memory**: `WebAssembly.Memory` 생성 시 `shared: true` 옵션을 지정하면 내부 버퍼가 일반 `ArrayBuffer` 대신 `SharedArrayBuffer`로 할당됩니다. 공유 메모리는 반드시 `maximum` 값을 명시해야 합니다.
2. **Atomic 명령어**: `i32.atomic.load`, `i32.atomic.store`, `i32.atomic.rmw.add`, `i32.atomic.rmw.cmpxchg` 등 경쟁 상태(data race) 없이 공유 메모리를 읽고 쓸 수 있는 명령어 집합입니다.
3. **Wait / Notify 동기화**: `memory.atomic.wait32`와 `memory.atomic.notify`는 OS의 futex와 유사하게 동작하여 스레드를 대기시키고 깨웁니다.

JavaScript에서 공유 메모리를 직접 생성해 보는 코드는 다음과 같습니다.

```javascript
if (!self.crossOriginIsolated) {
  throw new Error('COOP/COEP 헤더가 설정되어 있지 않습니다.');
}

// 1페이지 = 64 KiB
const memory = new WebAssembly.Memory({
  initial: 16,     // 1 MiB
  maximum: 1024,   // 64 MiB (shared: true일 때 필수)
  shared: true,
});

console.log(memory.buffer instanceof SharedArrayBuffer); // true
console.log(memory.buffer.byteLength); // 1048576
```

### 메인 스레드에서의 `Atomics.wait` 금지

브라우저의 **메인 스레드에서는 `memory.atomic.wait` / `Atomics.wait`를 호출할 수 없습니다.** 호출 즉시 `TypeError: Atomics.wait cannot be called in this context` 예외가 발생합니다. UI 스레드가 락(lock)을 기다리며 멈추는 것을 막기 위한 명세상 제약입니다.

따라서 실무에서는 다음 아키텍처를 사용합니다.

```mermaid
flowchart TB
    UI["Main Thread (UI 렌더링 전용)"]
    COORD["Coordinator Worker (WASM 진입점 실행, Wait 허용)"]
    POOL["Rayon / Pthread Worker Pool"]
    MEM[("SharedArrayBuffer (WASM Linear Memory)")]

    UI -->|"작업 요청 (postMessage)"| COORD
    COORD <-->|"작업 분배 & join/wait"| POOL
    COORD --- MEM
    POOL --- MEM
    COORD -->|"완료 결과/진행률"| UI
```

---

## 12.4 Rust에서 `wasm-bindgen-rayon`으로 병렬 처리하기

Rust 생태계에서는 **Rayon**의 `par_iter()` / `par_chunks_mut()` 문법을 거의 그대로 브라우저 멀티스레드로 가져올 수 있는 `wasm-bindgen-rayon` 크레이트를 가장 많이 사용합니다.

### 1) `Cargo.toml` 설정

```toml
[package]
name = "wasm-parallel-blur"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"
rayon = "1.10"
wasm-bindgen-rayon = "1.2"
```

### 2) `.cargo/config.toml` 설정

`wasm32-unknown-unknown` 타깃에서 멀티스레드를 활성화하려면 `atomics`, `bulk-memory`, `mutable-globals` 타깃 기능과 표준 라이브러리 재빌드(`build-std`)가 필요합니다. **현재 이 구성은 Rust `nightly` 툴체인을 요구합니다.**

```toml
[target.wasm32-unknown-unknown]
rustflags = [
    "-C", "target-feature=+atomics,+bulk-memory,+mutable-globals",
    "-C", "link-arg=--max-memory=4294967296",
]

[unstable]
build-std = ["panic_abort", "std"]
```

### 3) `src/lib.rs`: 병렬 이미지 밝기·그레이스케일 처리

`wasm_bindgen_rayon::init_thread_pool`을 그대로 re-export하면 JavaScript에서 Worker 풀을 초기화할 수 있습니다.

```rust
use rayon::prelude::*;
use wasm_bindgen::prelude::*;

// JavaScript에서 호출할 initThreadPool(numThreads) 함수 내보내기
pub use wasm_bindgen_rayon::init_thread_pool;

/// RGBA 픽셀 슬라이스를 병렬로 그레이스케일 변환합니다.
#[wasm_bindgen]
pub fn grayscale_parallel(rgba: &mut [u8]) {
    rgba.par_chunks_exact_mut(4).for_each(|px| {
        // ITU-R BT.709 휘도 가중치
        let y = (0.2126 * px[0] as f32
            + 0.7152 * px[1] as f32
            + 0.0722 * px[2] as f32) as u8;
        px[0] = y;
        px[1] = y;
        px[2] = y;
        // px[3] (Alpha)는 유지
    });
}
```

### 4) 빌드 명령어

```bash
rustup toolchain install nightly
rustup component add rust-src --toolchain nightly
rustup target add wasm32-unknown-unknown --toolchain nightly

rustup run nightly wasm-pack build --target web --release
```

### 5) JavaScript/TypeScript 연동 (Worker 내부 초기화)

`wasm-bindgen-rayon`을 사용할 때는 `init()` 이후 `initThreadPool(navigator.hardwareConcurrency)`를 호출해 Worker 풀을 띄운 뒤 병렬 함수를 호출합니다.

```javascript
// worker.js
import init, { initThreadPool, grayscale_parallel } from './pkg/wasm_parallel_blur.js';

let readyPromise = null;

async function ensureReady() {
  if (!readyPromise) {
    readyPromise = (async () => {
      await init();
      const threads = Math.min(navigator.hardwareConcurrency || 4, 8);
      await initThreadPool(threads);
      return threads;
    })();
  }
  return readyPromise;
}

self.onmessage = async ({ data }) => {
  if (data.type === 'init') {
    const threads = await ensureReady();
    self.postMessage({ type: 'ready', threads });
    return;
  }

  if (data.type === 'grayscale') {
    await ensureReady();
    const pixels = new Uint8ClampedArray(data.buffer);
    const t0 = performance.now();
    grayscale_parallel(pixels);
    const elapsedMs = performance.now() - t0;

    self.postMessage(
      { type: 'done', buffer: pixels.buffer, elapsedMs },
      [pixels.buffer]
    );
  }
};
```

> [!IMPORTANT]
> `wasm-bindgen-rayon`은 내부적으로 번들러가 Worker 스크립트를 해석할 수 있도록 `new Worker(new URL('./workerHelpers.js', import.meta.url), { type: 'module' })` 형태를 생성합니다. Vite에서는 `--target web`으로 빌드한 `pkg` 폴더를 그대로 임포트하면 잘 동작하지만, 구형 Webpack 설정에서는 `experiments.asyncWebAssembly` 또는 Worker 로더 충돌이 생길 수 있으므로 번들러별 가이드를 확인해야 합니다.

### 현실적인 실행 시간 비교 예시

4K(3840×2160) RGBA 이미지에 대해 연산이 무거운 다중 패스 필터(예: 반경 8 가우시안 블러 + 색공간 변환)를 실행했을 때의 전형적인 측정 양상입니다.

```text
Environment: Chrome, 8 logical cores, 4K RGBA (33.18 MB)
Single thread (JS):            412.5 ms
Single thread (WASM):          118.4 ms
WASM + Rayon (4 threads):       39.2 ms  (3.0x faster than 1T WASM)
WASM + Rayon (8 threads):       28.7 ms  (4.1x faster than 1T WASM)
```

스레드 수를 8개로 늘려도 정확히 8배 빨라지지 않는 이유는 Worker 깨우기(dispatch) 오버헤드, 메모리 대역폭 포화, 그리고 JS↔WASM 경계의 버퍼 복사 비용 때문입니다.

---

## 12.5 C++ Emscripten에서 Pthreads 사용하기

C++ 코드베이스에 이미 `std::thread`, `pthread_create`, 또는 OpenMP가 있다면 Emscripten의 `-pthread` 옵션으로 Web Worker 기반 Pthreads로 컴파일할 수 있습니다.

### 컴파일 예시

```cpp
// parallel_sum.cpp
#include <numeric>
#include <thread>
#include <vector>
#include <emscripten/bind.h>

double parallel_dot_product(const std::vector<double>& a,
                            const std::vector<double>& b,
                            int num_threads) {
    const size_t n = a.size();
    std::vector<double> partials(num_threads, 0.0);
    std::vector<std::thread> workers;
    workers.reserve(num_threads);

    const size_t chunk = (n + num_threads - 1) / num_threads;

    for (int t = 0; t < num_threads; ++t) {
        size_t begin = t * chunk;
        size_t end = std::min(begin + chunk, n);
        if (begin >= end) break;

        workers.emplace_back([&, t, begin, end]() {
            double local = 0.0;
            for (size_t i = begin; i < end; ++i) {
                local += a[i] * b[i];
            }
            partials[t] = local;
        });
    }

    for (auto& w : workers) {
        w.join();
    }
    return std::accumulate(partials.begin(), partials.end(), 0.0);
}

EMSCRIPTEN_BINDINGS(parallel_mod) {
    emscripten::register_vector<double>("VectorDouble");
    emscripten::function("parallelDotProduct", &parallel_dot_product);
}
```

```bash
em++ parallel_sum.cpp -O3 \
  -pthread \
  -sPTHREAD_POOL_SIZE=navigator.hardwareConcurrency \
  -sALLOW_MEMORY_GROWTH=1 \
  -sMAXIMUM_MEMORY=1GB \
  -sENVIRONMENT=web,worker \
  -lembind \
  -o parallel_sum.js
```

### 주요 Emscripten 스레드 옵션

| 옵션 | 설명 |
|---|---|
| `-pthread` | WASM Threads(`atomics`)와 Pthreads 런타임 활성화 |
| `-sPTHREAD_POOL_SIZE=N` | 모듈 로드 시 Worker N개를 미리 생성(데드락 방지) |
| `-sPROXY_TO_PTHREAD` | `main()` 자체를 별도 Worker로 프록시해 메인 스레드 `wait` 에러 회피 |
| `-sALLOW_MEMORY_GROWTH=1` | 공유 메모리 동적 확장 허용(`-sMAXIMUM_MEMORY` 함께 지정 권장) |

---

## 12.6 멀티스레딩 실무 모범 사례와 흔한 함정

1. **초기화 데드락 주의**: Emscripten에서 `-sPTHREAD_POOL_SIZE`가 필요한 스레드 수보다 작으면, 새 Worker가 이벤트 루프를 타기 전에 메인 스레드가 `join()`을 기다려 영원히 멈추는 데드락이 발생합니다.
2. **가짜 공유(False Sharing) 회피**: 여러 스레드가 인접한 4바이트/8바이트 원소를 반복적으로 쓰면 같은 64바이트 캐시 라인을 두고 무효화가 반복됩니다. 스레드별 로컬 누적 변수에 계산한 뒤 마지막에 한 번만 합산하거나 `#[repr(align(64))]`로 패딩하십시오.
3. **작업 청크 크기 튜닝**: `par_iter()`로 너무 작은 작업(수십 나노초)을 수만 개 쪼개면 스케줄링 비용이 계산 비용을 초과합니다. `par_chunks_mut(4096)`처럼 굵직한 단위로 나누는 것이 유리합니다.
4. **기능 탐지 및 폴백(Fallback) 제공**: 일부 인앱 브라우저나 COOP/COEP를 적용할 수 없는 임베드 환경에서는 `self.crossOriginIsolated`가 `false`입니다. 빌드 시 단일 스레드 WASM과 멀티스레드 WASM을 모두 준비해 런타임에 분기하는 패턴(`wasm-feature-detect` 활용)이 안전합니다.

```javascript
import { threads } from 'wasm-feature-detect';

async function loadEngine() {
  const canUseThreads = self.crossOriginIsolated && (await threads());
  if (canUseThreads) {
    return import('./pkg-threads/engine.js');
  }
  return import('./pkg-single/engine.js');
}
```

---

## 요약

- 브라우저 UI 응답성을 유지하면서 고부하 연산을 수행하려면 Web Worker 오프로드가 필수이며, 공유 상태 병렬 연산에는 `SharedArrayBuffer`와 WASM Threads(`atomics`)를 사용합니다.
- `SharedArrayBuffer`는 보안상 COOP(`same-origin`)와 COEP(`require-corp`) 헤더로 `self.crossOriginIsolated === true`인 환경에서만 동작합니다.
- 메인 스레드에서는 `Atomics.wait`가 금지되므로 병렬 진입점을 Coordinator Worker 내부에서 실행하는 구조가 가장 안전합니다.
- Rust는 `wasm-bindgen-rayon`으로 `par_chunks_exact_mut` 같은 고수준 데이터 병렬 코드를, C++는 Emscripten `-pthread`로 기존 `std::thread`/Pthreads 코드를 브라우저 멀티스레드로 전환할 수 있습니다.
- 교차 출처 격리를 사용할 수 없는 환경을 위해 단일 스레드 폴백을 항상 고려해야 합니다.

## 연습문제

1. Vite 또는 Python 로컬 서버에 COOP/COEP 헤더를 추가한 뒤, 브라우저 콘솔에서 `self.crossOriginIsolated`가 `true`인지 확인하고 `new WebAssembly.Memory({ initial: 4, maximum: 64, shared: true })`가 성공하는지 검증해 보세요.
2. `grayscale_parallel` 함수를 수정하여 3×3 박스 블러(Box Blur) 필터를 `par_chunks_exact_mut`로 구현하고, 단일 스레드 대비 4K 이미지 처리 시간을 측정해 보세요.
3. `wasm-feature-detect`의 `threads()`와 `self.crossOriginIsolated`를 조합하여, 스레드 지원 여부에 따라 멀티스레드 Worker 경로와 단일 스레드 경로를 자동으로 전환하는 로더 함수를 작성해 보세요.
4. `parallel_sum.cpp`에서 `num_threads`를 1, 2, 4, 8로 바꾸어 가며 실행 시간을 기록하고, 벡터 크기가 작을 때(예: 10,000개)와 클 때(예: 10,000,000개)의 병렬화 효율 차이를 분석해 보세요.

---

[◀ 이전: 11장. Canvas·WebGL·SDL 포팅 기초](ch11-Canvas_WebGL_SDL포팅기초.md) | [📖 목차](00-목차.md) | [다음: 13장. SIMD 벡터 연산과 성능 최적화 ▶](ch13-SIMD벡터연산과성능최적화.md)
