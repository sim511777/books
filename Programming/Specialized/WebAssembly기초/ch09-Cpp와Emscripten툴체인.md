# 9장. C++와 Emscripten 툴체인

[◀ 이전: 비동기 처리와 Promise · Fetch 연동](ch08-비동기처리와Promise_Fetch연동.md) | [📖 목차](00-목차.md) | [다음: Embind와 C/C++ 메모리 관리 ▶](ch10-Embind와C_Cpp메모리관리.md)

---

Part 2에서는 Rust와 `wasm-pack`으로 처음부터 Wasm 모듈을 설계하고 브라우저 API와 연동하는 방법을 익혔습니다. 하지만 실무에서는 이미 C/C++로 작성된 방대한 라이브러리(이미지·영상 코덱, 물리 엔진, CAD 커널, 오디오 DSP, 암호화 모듈 등)를 웹으로 포팅해야 하는 경우가 매우 많습니다.

이 장에서는 C/C++을 WebAssembly로 컴파일하는 사실상의 표준 툴체인인 **Emscripten**의 아키텍처를 이해하고, `emsdk` 설치, `em++` 주요 옵션, CMake 통합, 그리고 JavaScript에서 C/C++ 함수를 호출하는 기초 패턴을 학습합니다.

---

## 1. Emscripten 아키텍처와 역할

Emscripten은 단순히 C++ 소스를 `.wasm`으로 번역하는 컴파일러가 아닙니다. **웹 브라우저에서 C/C++ 런타임 환경을 재현하는 종합 툴체인**입니다.

```mermaid
flowchart LR
    A["C / C++20 소스 코드"] --> B["Clang / LLVM<br/>(em++ / emcc)"]
    B --> C["LLVM Bitcode /<br/>wasm32 객체"]
    C --> D["wasm-ld +<br/>musl / libc++ / SDL2"]
    D --> E["Binaryen<br/>(wasm-opt 최적화)"]
    E --> F["app.wasm<br/>(실행 바이너리)"]
    E --> G["app.js<br/>(JS 글루 코드)"]
    E --> H["app.html<br/>(테스트 셸, 선택)"]
```

- **Clang / LLVM**: C/C++ 코드를 `wasm32-unknown-emscripten` 타깃의 WebAssembly 목적 파일로 컴파일합니다.
- **시스템 라이브러리**: `musl`(C 표준 라이브러리), `libc++`(C++20 STL), OpenGL ES → WebGL 변환 계층, SDL2/SDL3, FreeType, zlib 등의 포트를 제공합니다.
- **Binaryen (`wasm-opt`)**: 링크된 `.wasm` 바이너리의 크기와 실행 속도를 최적화하고, 필요 시 Asyncify 변환을 수행합니다.
- **JS 글루 코드 (`app.js`)**: 선형 메모리 초기화, `console` 출력(`std::cout` → `console.log`), 가상 파일 시스템(MEMFS), 브라우저 이벤트 연결을 담당합니다.

### Rust (`wasm-pack`)와 C++ (`Emscripten`) 비교

| 항목 | Rust + `wasm-pack` | C++ + Emscripten (`em++`) |
| --- | --- | --- |
| 주 용도 | 신규 고성능 웹 모듈 개발 | 기존 C/C++ 라이브러리 · 엔진 포팅 |
| 기본 바이너리 크기 | 매우 작음 (수 KB~수십 KB) | 상대적으로 큼 (런타임 · STL 포함 시 수십~수백 KB) |
| 메모리 안전성 | 컴파일 타임 보장 | 개발자 책임 (Sanitizer · 정적 분석 필수) |
| JS 바인딩 도구 | `wasm-bindgen`, `web-sys` | `ccall`/`cwrap`, Embind, WebIDL Binder |
| 멀티미디어/게임 포트 | `wgpu`, `winit`, `web-sys` | SDL2/3, OpenGL ES/WebGL, OpenAL, GLFW |
| 빌드 시스템 연동 | Cargo | CMake (`emcmake`), Make (`emmake`), Meson |

---

## 2. `emsdk` 설치 및 환경 구성

Emscripten은 공식 버전 관리자인 `emsdk`로 설치하는 것이 가장 안정적입니다.

### Linux / macOS

```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk

# 최신 버전(또는 팀에서 고정한 버전 예: 3.1.74) 설치 및 활성화
./emsdk install latest
./emsdk activate latest

# 현재 셸 세션에 PATH 및 환경 변수 로드
source ./emsdk_env.sh

# 설치 확인
em++ --version
```

### Windows (PowerShell)

```powershell
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk

.\emsdk.bat install latest
.\emsdk.bat activate latest
.\emsdk_env.ps1

em++ --version
```

예상 출력:

```text
emcc (Emscripten gcc/clang-like replacement + linker emulating GNU ld) 4.0.x (...)
clang version 20.x.x
Target: wasm32-unknown-emscripten
```

> [!TIP]
> CI/CD나 팀 협업 환경에서는 `latest` 대신 `./emsdk install 3.1.74`처럼 정확한 버전을 고정하세요. Emscripten 마이너 버전마다 JS 글루 코드나 기본 옵션 동작이 달라질 수 있습니다.

---

## 3. 첫 번째 C++20 프로그램 컴파일

간단한 C++20 파일 `math_ops.cpp`를 작성해 봅시다.

```cpp
#include <emscripten/emscripten.h>
#include <cmath>
#include <iostream>
#include <numeric>
#include <vector>

extern "C" {

// EMSCRIPTEN_KEEPALIVE는 데드 코드 제거(DCE)로부터 함수를 보호하고 외부에 export합니다.
EMSCRIPTEN_KEEPALIVE
int add_numbers(int a, int b) {
    return a + b;
}

EMSCRIPTEN_KEEPALIVE
double compute_rms(const double* data, int len) {
    if (data == nullptr || len <= 0) {
        return 0.0;
    }
    double sum_sq = 0.0;
    for (int i = 0; i < len; ++i) {
        sum_sq += data[i] * data[i];
    }
    return std::sqrt(sum_sq / static_cast<double>(len));
}

} // extern "C"

int main() {
    std::vector<int> values = {1, 2, 3, 4, 5};
    int total = std::accumulate(values.begin(), values.end(), 0);
    std::cout << "Wasm 모듈 초기화 완료. 합계 = " << total << std::endl;
    return 0;
}
```

### 컴파일 옵션 1: 빠른 테스트용 HTML 번들

```bash
em++ math_ops.cpp -std=c++20 -O2 -o index.html
emrun --no_browser --port 8080 index.html
```

브라우저에서 `http://localhost:8080`에 접속하면 내장 콘솔 영역에 `Wasm 모듈 초기화 완료. 합계 = 15`가 출력됩니다.

### 컴파일 옵션 2: 실무 웹 앱용 ES6 모듈 빌드

실무에서는 Emscripten이 생성한 `index.html`을 쓰지 않고, ES6 모듈 형태의 `.js` + `.wasm`을 생성해 Vite, Webpack, Next.js 등에서 import합니다.

```bash
em++ math_ops.cpp \
  -std=c++20 \
  -O3 \
  -sMODULARIZE=1 \
  -sEXPORT_ES6=1 \
  -sEXPORT_NAME=createMathModule \
  -sENVIRONMENT=web,worker \
  -sEXPORTED_FUNCTIONS='["_add_numbers","_compute_rms","_malloc","_free"]' \
  -sEXPORTED_RUNTIME_METHODS='["ccall","cwrap","HEAPF64"]' \
  -sALLOW_MEMORY_GROWTH=1 \
  -sNO_EXIT_RUNTIME=1 \
  -o dist/math_ops.js
```

> [!IMPORTANT]
> C 함수는 이름 앞에 **밑줄(`_`)** 을 붙여 `-sEXPORTED_FUNCTIONS`에 지정합니다. 또한 JS에서 직접 동적 버퍼를 할당·해제하려면 `_malloc`과 `_free`도 명시적으로 export 목록에 포함해야 합니다.

### JavaScript에서 `ccall` · `cwrap` · 직접 호출

```javascript
import createMathModule from "./dist/math_ops.js";

async function run() {
  const Module = await createMathModule();

  // 1) 가장 빠른 직접 호출 (오버헤드 최소)
  console.log("직접 호출:", Module._add_numbers(12, 30));

  // 2) ccall: 일회성 호출 (문자열 등 간단한 타입 마샬링 지원)
  const sum = Module.ccall("add_numbers", "number", ["number", "number"], [10, 25]);
  console.log("ccall 결과:", sum);

  // 3) cwrap: 반복 호출용 래퍼 함수 생성
  const add = Module.cwrap("add_numbers", "number", ["number", "number"]);
  console.log("cwrap 결과:", add(7, 8));

  // 4) 배열 전달: 선형 메모리 할당 후 Float64Array 뷰(HEAPF64)로 복사
  const input = new Float64Array([3.0, 4.0]);
  const ptr = Module._malloc(input.byteLength);
  try {
    Module.HEAPF64.set(input, ptr >> 3); // sizeof(double) == 8 → 3비트 우시프트
    const rms = Module._compute_rms(ptr, input.length);
    console.log("RMS:", rms.toFixed(4));
  } finally {
    Module._free(ptr);
  }
}

run();
```

예상 출력:

```text
Wasm 모듈 초기화 완료. 합계 = 15
직접 호출: 42
ccall 결과: 35
cwrap 결과: 15
RMS: 3.5355
```

> [!WARNING]
> C++ 코드에서 `extern "C"`를 빼먹으면 컴파일러의 **네임 맹글링(Name Mangling)** 때문에 `_add_numbers`라는 심볼이 사라져 링커 경고 또는 `TypeError: Module._add_numbers is not a function`이 발생합니다.

---

## 4. 핵심 컴파일러 · 링커 플래그 정리

| 플래그 | 설명 | 권장 사용 시점 |
| --- | --- | --- |
| `-O0` / `-g` | 최적화 없음, 디버그 정보 포함 | 로컬 디버깅 |
| `-O2` / `-O3` | 실행 속도 최적화 | 배포(연산 위주 모듈) |
| `-Os` / `-Oz` | 바이너리 크기 최소화 | 배포(초기 로딩이 중요한 웹 앱) |
| `-sMODULARIZE=1` | 전역 `Module` 오염 대신 팩토리 함수 반환 | 거의 모든 실무 프로젝트 |
| `-sEXPORT_ES6=1` | ES6 `import`/`export` 문법으로 JS 글루 생성 | Vite / Webpack / 모던 브라우저 |
| `-sALLOW_MEMORY_GROWTH=1` | 필요 시 선형 메모리를 동적으로 확장 | 입력 크기를 미리 알 수 없을 때 |
| `-sINITIAL_MEMORY=64MB` | 초기 힙 메모리 크기 지정 | 빈번한 `memory.grow()` 방지 |
| `-sNO_EXIT_RUNTIME=1` | `main()` 종료 후에도 런타임 유지 | 이후 JS에서 함수를 계속 호출할 때 |
| `-sFILESYSTEM=0` | 가상 파일 시스템 코드 제거 | 파일 I/O가 전혀 필요 없을 때(크기 절감) |
| `-sASSERTIONS=1` | 런타임 검사 활성화 | 개발·테스트 빌드 전용 |
| `-fno-exceptions` | C++ 예외 처리 비활성화 | 바이너리 크기 및 성능 최적화 |

---

## 5. CMake 프로젝트와 Emscripten 통합

규모가 큰 C++ 프로젝트는 `em++` 명령어를 직접 나열하기보다 **CMake**와 `emcmake` 래퍼를 사용하는 것이 표준입니다.

### `CMakeLists.txt` 예제

```cmake
cmake_minimum_required(VERSION 3.20)
project(signal_processor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(signal_processor src/math_ops.cpp)

if(EMSCRIPTEN)
    set_target_properties(signal_processor PROPERTIES SUFFIX ".js")
    target_link_options(signal_processor PRIVATE
        "-sMODULARIZE=1"
        "-sEXPORT_ES6=1"
        "-sEXPORT_NAME=createSignalModule"
        "-sENVIRONMENT=web,worker"
        "-sEXPORTED_FUNCTIONS=['_add_numbers','_compute_rms','_malloc','_free']"
        "-sEXPORTED_RUNTIME_METHODS=['ccall','cwrap','HEAPF64']"
        "-sALLOW_MEMORY_GROWTH=1"
        "-sNO_EXIT_RUNTIME=1"
        "-sFILESYSTEM=0"
    )
endif()
```

### 빌드 명령어

```bash
# 1. Emscripten 툴체인 파일을 자동 주입하여 CMake 구성
emcmake cmake -B build-wasm -S . -DCMAKE_BUILD_TYPE=Release

# 2. 빌드 실행
cmake --build build-wasm -j
```

`build-wasm/` 디렉터리에 `signal_processor.js`와 `signal_processor.wasm`이 생성됩니다. 동일한 `CMakeLists.txt`로 네이티브 빌드(`cmake -B build-native`)도 그대로 수행할 수 있어 테스트와 디버깅이 매우 편리해집니다.

---

## 6. 가상 파일 시스템(MEMFS) 기초

기존 C/C++ 코드가 `std::ifstream`이나 `fopen()`으로 설정 파일, 셰이더, 폰트, 모델 가중치를 읽는 경우 Emscripten은 메모리 기반 가상 파일 시스템(**MEMFS**)을 제공합니다.

```bash
# 빌드 시 assets 폴더의 파일을 .data 사이드카 파일로 패키징 (런타임 XHR로 로드)
em++ app.cpp --preload-file assets@/assets -o dist/app.js

# 또는 .js/.wasm 내부에 직접 포함 (작은 파일에만 권장)
em++ app.cpp --embed-file config.json@/config.json -o dist/app.js
```

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| `--preload-file` | `.wasm` 컴파일 속도에 영향 없음, 브라우저 캐시 효율 우수 | 별도의 `.data` 파일 배포 필요 |
| `--embed-file` | 배포 파일 수가 적음 | JS/Wasm 크기 증가 및 파싱 비용 상승 |

파일 I/O를 사용하지 않는 순수 계산 모듈이라면 반드시 `-sFILESYSTEM=0`을 추가해 가상 파일 시스템 런타임 오버헤드를 제거하세요.

---

## 7. 베스트 프랙티스와 흔한 함정

- **`main()`이 필요 없는 라이브러리 빌드**: `main()` 함수를 아예 작성하지 않고 `--no-entry` 옵션을 주면 불필요한 초기화 없이 라이브러리 형태로 깔끔하게 빌드할 수 있습니다.
- **Standalone Wasm 주의**: `-o out.wasm`으로 `.js` 없이 단독 출력하면 브라우저 기본 런타임에서는 `std::cout`, `libc++` 예외, 가상 파일 시스템 등을 사용할 수 없습니다. 브라우저 앱에서는 일반적으로 `.js` 글루 코드를 함께 생성합니다.
- **개발과 배포 옵션 분리**: 디버그 빌드에는 `-O0 -g -sASSERTIONS=1 -sSAFE_HEAP=1`을 사용하고, 배포 빌드에는 `-O3 -sASSERTIONS=0`을 사용해 성능과 크기를 확보합니다.
- **포인터 인덱스 시프트 실수**: `HEAPF64`에 쓸 때는 바이트 오프셋 `ptr`을 8(`ptr >> 3`), `HEAPF32`나 `HEAP32`는 4(`ptr >> 2`), `HEAP16`은 2(`ptr >> 1`)로 나누어야 합니다. `HEAPU8`만 바이트 오프셋 `ptr`을 그대로 사용합니다.

---

## 요약

- Emscripten은 LLVM/Clang, 시스템 라이브러리(`musl`, `libc++`, SDL2 등), Binaryen, JS 글루 코드 생성기를 통합한 C/C++ → Wasm 툴체인입니다.
- 실무 웹 앱에서는 `-sMODULARIZE=1 -sEXPORT_ES6=1` 옵션으로 ES6 모듈을 생성하고, `extern "C"`와 `EMSCRIPTEN_KEEPALIVE`로 함수를 export합니다.
- JavaScript에서는 `_func()` 직접 호출이 가장 빠르며, `ccall`/`cwrap`은 간단한 마샬링 편의성을 제공합니다.
- 대규모 프로젝트는 `emcmake cmake`와 `CMakeLists.txt`의 `if(EMSCRIPTEN)` 분기로 네이티브와 Wasm 빌드를 함께 관리하는 것이 좋습니다.

---

## 연습문제

1. C++20 `std::vector<float>` 정렬 및 중앙값 계산 함수를 `extern "C"`로 작성하고, JS에서 `Float32Array`를 `_malloc` / `HEAPF32`로 전달해 결과를 받아오는 예제를 완성하세요.
2. 위 빌드에서 `-sFILESYSTEM=0`을 켰을 때와 껐을 때 생성되는 `.js`와 `.wasm` 파일 크기를 비교해 보세요.
3. `CMakeLists.txt`에 `Debug` 빌드일 때만 `-sASSERTIONS=1`을 활성화하고 `Release` 빌드일 때 `-O3`를 적용하는 조건문을 추가하세요.
4. `--embed-file`로 간단한 JSON 설정 파일을 포함해 C++ `std::ifstream`으로 읽고 파싱 결과를 `std::cout`으로 출력해 보세요.

---

[◀ 이전: 비동기 처리와 Promise · Fetch 연동](ch08-비동기처리와Promise_Fetch연동.md) | [📖 목차](00-목차.md) | [다음: Embind와 C/C++ 메모리 관리 ▶](ch10-Embind와C_Cpp메모리관리.md)
