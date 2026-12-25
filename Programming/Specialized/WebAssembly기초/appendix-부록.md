# 부록. 실무 치트시트와 트러블슈팅 가이드

[◀ 이전: 18장. 실전 브라우저 이미지 필터 처리 프로젝트](ch18-실전브라우저이미지필터처리프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 WebAssembly 개발 중 자주 찾아보게 되는 **CLI 툴체인 명령어**, **값 타입 및 JavaScript 매핑 표**, **COOP/COEP 및 `SharedArrayBuffer` 트러블슈팅**, **자주 만나는 오류 해결책**, 그리고 **추천 학습 자료**를 한곳에 정리한 빠른 참고서입니다.

---

## A.1 CLI 툴체인 치트시트

### Rust / `wasm-pack` / 컴포넌트 모델

| 작업 | 명령어 |
| :--- | :--- |
| 브라우저 타깃 설치 | `rustup target add wasm32-unknown-unknown` |
| WASI Preview 2 타깃 설치 | `rustup target add wasm32-wasip2` |
| ES 모듈용 빌드 (Vite/브라우저 직접 로드) | `wasm-pack build --target web --release` |
| 번들러용 빌드 | `wasm-pack build --target bundler --release` |
| Node.js용 빌드 | `wasm-pack build --target nodejs --release` |
| 디버그 빌드 (소스맵·DWARF 유지) | `wasm-pack build --target web --dev` |
| 컴포넌트 프로젝트 생성 | `cargo component new --lib my-comp` |
| 컴포넌트 빌드 | `cargo component build --release` |

### C/C++ / Emscripten

| 작업 | 명령어 |
| :--- | :--- |
| 기본 컴파일 (JS 글루 + WASM) | `emcc -O3 main.cpp -o main.js` |
| Embind 활성화 | `emcc -O3 -lembind bind.cpp -o bind.js` |
| ES6 모듈 출력 | `emcc -O3 -s MODULARIZE=1 -s EXPORT_ES6=1 main.cpp -o main.mjs` |
| 멀티스레드(pthreads) 활성화 | `emcc -O3 -pthread -s PTHREAD_POOL_SIZE=4 main.cpp -o main.js` |
| SIMD128 활성화 | `emcc -O3 -msimd128 main.cpp -o main.js` |
| DWARF 디버그 정보 포함 | `emcc -O0 -g3 main.cpp -o main.js` |
| 메모리 동적 확장 허용 | `emcc -O3 -s ALLOW_MEMORY_GROWTH=1 main.cpp -o main.js` |

### 바이너리 검사·최적화 (`wabt` / `binaryen` / `wasm-tools`)

| 작업 | 명령어 |
| :--- | :--- |
| WAT → WASM 변환 | `wat2wasm module.wat -o module.wasm` |
| WASM → WAT 역어셈블 | `wasm2wat module.wasm -o module.wat` |
| 섹션 헤더·크기 확인 | `wasm-objdump -h module.wasm` |
| import/export 상세 확인 | `wasm-objdump -x module.wasm` |
| 크기 최우선 최적화 | `wasm-opt -Oz --strip-debug module.wasm -o out.wasm` |
| 속도 최우선 최적화 | `wasm-opt -O3 module.wasm -o out.wasm` |
| SIMD 포함 최적화 | `wasm-opt -O3 --enable-simd module.wasm -o out.wasm` |
| 디버그/커스텀 섹션 제거 | `wasm-tools strip module.wasm -o out.wasm` |
| 바이너리 유효성 검사 | `wasm-tools validate --features all module.wasm` |
| 컴포넌트 WIT 계약 출력 | `wasm-tools component wit component.wasm` |
| 컴포넌트 합성 | `wasm-tools compose app.wasm -d dep.wasm -o merged.wasm` |

### 서버사이드 / 엣지 런타임 (`wasmtime`)

| 작업 | 명령어 |
| :--- | :--- |
| WASI 모듈 실행 | `wasmtime run app.wasm` |
| 디렉터리 읽기/쓰기 권한 부여 (Capability) | `wasmtime run --dir ./data::/data app.wasm` |
| 환경 변수 전달 | `wasmtime run --env KEY=VALUE app.wasm` |
| 특정 export 함수 직접 호출 | `wasmtime run --invoke add math.wasm 3 4` |
| 게스트 프로파일 수집 | `wasmtime run --profile=guest app.wasm` |

---

## A.2 WebAssembly 값 타입과 JavaScript / 언어 매핑

### 코어 WebAssembly ↔ JavaScript 기본 매핑

| WASM 타입 | 비트 크기 | JavaScript 타입 | 비고 |
| :--- | :--- | :--- | :--- |
| `i32` | 32비트 정수 | `number` | 부호 없는/있는 해석은 명령어가 결정 (`i32.div_s` vs `i32.div_u`) |
| `i64` | 64비트 정수 | `bigint` | JS `BigInt` 리터럴(`42n`) 필수; 미일치 시 `TypeError` |
| `f32` | 32비트 부동소수 | `number` | JS로 전달 시 64비트 `number`로 확장 |
| `f64` | 64비트 부동소수 | `number` | JS `number`와 1:1 매핑 |
| `v128` | 128비트 벡터 | 직접 전달 불가 | 선형 메모리 버퍼를 통해 주고받음 |
| `funcref` | 함수 참조 | JS 함수 또는 `null` | `WebAssembly.Table` 저장 가능 |
| `externref` | 불투명 호스트 객체 | 모든 JS 값 | WASM 내부에서 직접 검사 불가 |

### 선형 메모리 뷰(`TypedArray`) 매핑

| C / Rust 타입 | JavaScript `TypedArray` | 바이트 크기 |
| :--- | :--- | :--- |
| `int8_t` / `i8` | `Int8Array` | 1 |
| `uint8_t` / `u8` | `Uint8Array` / `Uint8ClampedArray` | 1 |
| `int16_t` / `i16` | `Int16Array` | 2 |
| `uint16_t` / `u16` | `Uint16Array` | 2 |
| `int32_t` / `i32` | `Int32Array` | 4 |
| `uint32_t` / `u32` | `Uint32Array` | 4 |
| `float` / `f32` | `Float32Array` | 4 |
| `double` / `f64` | `Float64Array` | 8 |
| `int64_t` / `i64` | `BigInt64Array` | 8 |
| `uint64_t` / `u64` | `BigUint64Array` | 8 |

> [!TIP]
> **1페이지(Page)의 크기**: WebAssembly 선형 메모리 1페이지는 항상 **65,536바이트(64 KiB)**입니다.

---

## A.3 COOP / COEP 및 `SharedArrayBuffer` 트러블슈팅

WebAssembly 멀티스레딩(`threads`, `pthreads`, `wasm-bindgen-rayon`)은 `SharedArrayBuffer`를 필요로 합니다. 브라우저는 Spectre 완화 정책에 따라 **Cross-Origin Isolated** 상태에서만 `SharedArrayBuffer`를 허용합니다.

### 필수 HTTP 응답 헤더

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

### 환경별 설정 예시

**1. Vite (`vite.config.ts`)**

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

**2. Nginx**

```nginx
location / {
    add_header Cross-Origin-Opener-Policy "same-origin" always;
    add_header Cross-Origin-Embedder-Policy "require-corp" always;
    types {
        application/wasm wasm;
    }
}
```

**3. Express (Node.js)**

```javascript
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

### 증상별 빠른 해결 표

| 증상 / 콘솔 오류 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `SharedArrayBuffer is not defined` | `window.crossOriginIsolated === false` | 응답 헤더에 COOP/COEP 두 가지를 모두 추가하고 **HTTPS** 또는 `localhost`에서 접속 |
| `ERR_BLOCKED_BY_RESPONSE.NotSameOriginAfterDefaultedToSameOriginByCoep` | 외부 CDN 이미지·폰트·스크립트가 `CORP` 헤더 없이 로드됨 | 외부 리소스 서버에 `Cross-Origin-Resource-Policy: cross-origin` 헤더 설정, 또는 태그에 `crossorigin="anonymous"` 추가, 또는 COEP를 `credentialless`로 완화 검토 |
| `WebAssembly.instantiateStreaming failed: Incorrect response MIME type` | `.wasm` 파일이 `application/octet-stream` 등으로 서빙됨 | 서버 MIME 타입에 `.wasm -> application/wasm` 등록 |
| Worker 생성 후 `memory is detached` 오류 | `memory.grow` 발생 후 기존 `TypedArray` 뷰를 재사용 | 뷰를 전역 변수에 캐시하지 말고 매번 `new Uint8Array(wasm.memory.buffer, ptr, len)` 생성 |

### 브라우저에서 격리 상태 즉시 확인

```javascript
console.log({
  secureContext: window.isSecureContext,
  crossOriginIsolated: window.crossOriginIsolated,
  hasSAB: typeof SharedArrayBuffer !== 'undefined',
});
```

세 항목이 모두 `true`여야 WASM 멀티스레딩이 정상 동작합니다.

---

## A.4 자주 만나는 런타임 오류 체크리스트

- **`RuntimeError: memory access out of bounds`**: 선형 메모리 크기를 넘는 오프셋을 읽거나 썼습니다. 포인터(`ptr`)와 길이(`len`), 그리고 정렬(Alignment) 계산을 점검하세요.
- **`RuntimeError: unreachable`**: Rust의 `panic!`, C++의 `abort()`, 또는 명시적 `unreachable` 명령어가 실행되었습니다. `console_error_panic_hook` 또는 `-g2`/`-g3` 빌드로 정확한 위치부터 확인하세요.
- **`TypeError: Cannot convert X to a BigInt`**: `i64` 매개변수에 일반 JS `number`를 넘겼습니다. `BigInt(value)`로 감싸서 호출하세요.
- **`LinkError: Import #0 module="env" ...`**: WASM이 요구하는 import 함수/메모리가 호스트의 `importObject`에 빠졌거나 시그니처가 다릅니다. `wasm-objdump -x module.wasm`으로 정확한 import 목록을 확인하세요.

---

## A.5 추천 학습 자료

- **공식 스펙 및 표준 문서**
  - WebAssembly Core Specification: <https://webassembly.github.io/spec/core/>
  - WebAssembly Component Model & WIT: <https://component-model.bytecodealliance.org/>
  - WASI 공식 문서: <https://wasi.dev/>
- **Rust & WebAssembly**
  - `wasm-bindgen` 가이드: <https://rustwasm.github.io/wasm-bindgen/>
  - Rust and WebAssembly Book: <https://rustwasm.github.io/docs/book/>
- **C/C++ & Emscripten**
  - Emscripten 공식 문서: <https://emscripten.org/docs/>
- **도구 및 런타임**
  - Bytecode Alliance (`wasmtime`, `wasm-tools`): <https://github.com/bytecodealliance>
  - Binaryen (`wasm-opt`): <https://github.com/WebAssembly/binaryen>
  - WABT (`wat2wasm`, `wasm2wat`, `wasm-objdump`): <https://github.com/WebAssembly/wabt>

---

[◀ 이전: 18장. 실전 브라우저 이미지 필터 처리 프로젝트](ch18-실전브라우저이미지필터처리프로젝트.md) | [📖 목차](00-목차.md)
