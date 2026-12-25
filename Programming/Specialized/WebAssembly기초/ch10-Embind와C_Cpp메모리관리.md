# 10장. Embind와 C/C++ 메모리 관리

[◀ 이전: C++와 Emscripten 툴체인](ch09-Cpp와Emscripten툴체인.md) | [📖 목차](00-목차.md) | [다음: Canvas · WebGL · SDL 포팅 기초 ▶](ch11-Canvas_WebGL_SDL포팅기초.md)

---

9장에서 다룬 `extern "C"` + `ccall`/`cwrap` 방식은 단순한 숫자나 원시 포인터를 주고받는 데는 적합하지만, C++의 핵심 강점인 **클래스, `std::string`, `std::vector`, 구조체, 열거형, 스마트 포인터**를 직접 노출할 수 없습니다.

이 장에서는 Emscripten이 제공하는 고수준 바인딩 라이브러리인 **Embind**로 C++ API를 자연스럽게 JavaScript 객체로 노출하는 방법을 학습하고, 실무에서 가장 버그가 잦은 **C++ 힙 수명 관리(`.delete()`), Zero-Copy TypedArray 뷰, `ALLOW_MEMORY_GROWTH` 시 발생하는 Detached ArrayBuffer 함정**을 완벽히 정리합니다.

---

## 1. Embind 개요와 활성화

Embind는 C++ 템플릿 메타프로그래밍을 활용해 C++ 함수·클래스·구조체와 JavaScript 사이의 타입 변환 코드를 생성합니다. 별도 IDL 파일을 작성하지 않고 C++ 소스 안에 `EMSCRIPTEN_BINDINGS` 블록만 선언하면 됩니다.

빌드 시 링커 옵션에 `-lembind`(구버전의 `--bind`와 동일)를 추가합니다.

```bash
em++ image_filter.cpp -std=c++20 -O3 -lembind \
  -sMODULARIZE=1 -sEXPORT_ES6=1 \
  -sALLOW_MEMORY_GROWTH=1 \
  -o dist/image_filter.js
```

### 주요 타입 매핑

| C++ 타입 | JavaScript 타입 | 복사/비용 특성 |
| --- | --- | --- |
| `bool` | `boolean` | 값 복사 (즉시) |
| `int`, `float`, `double` | `number` | 값 복사 (즉시) |
| `std::string` | `string` (UTF-8) | UTF-8 ↔ UTF-16 변환 및 복사 |
| `std::vector<T>` (`register_vector`) | Vector 프록시 객체 | 명시적 `.delete()` 필요 |
| `struct` (`value_object`) | 일반 JS 객체 `{ ... }` | 필드 단위 복사 |
| `class` (`class_<T>`) | JS 클래스 인스턴스 | 힙 포인터 래핑, **`.delete()` 필수** |
| `emscripten::val` | 임의의 JS 값 | 핸들 테이블 참조 |
| `typed_memory_view(n, ptr)` | `Uint8Array`, `Float32Array` 등 | **Zero-Copy (선형 메모리 직접 뷰)** |

---

## 2. 함수 · 열거형 · 구조체 · 클래스 바인딩

아래 예제는 이미지 밝기/대비를 조정하는 C++20 클래스를 Embind로 노출하는 실전 코드입니다.

```cpp
#include <emscripten/bind.h>
#include <emscripten/val.h>
#include <algorithm>
#include <cstdint>
#include <string>
#include <vector>

using namespace emscripten;

enum class ColorChannel {
    Red = 0,
    Green = 1,
    Blue = 2,
    All = 3,
};

struct FilterConfig {
    float brightness; // -1.0 ~ 1.0
    float contrast;   // 0.0 ~ 3.0
    ColorChannel channel;
};

class ImageProcessor {
public:
    ImageProcessor(int width, int height)
        : width_(width), height_(height),
          pixels_(static_cast<size_t>(width) * height * 4, 255) {}

    int width() const { return width_; }
    int height() const { return height_; }
    void set_name(const std::string& name) { name_ = name; }
    std::string name() const { return name_; }

    // JS에서 복사 없이 읽고 쓸 수 있는 RGBA 버퍼 뷰 반환
    val pixel_view() {
        return val(typed_memory_view(pixels_.size(), pixels_.data()));
    }

    void apply_filter(const FilterConfig& cfg) {
        const size_t total = pixels_.size();
        for (size_t i = 0; i < total; i += 4) {
            for (int c = 0; c < 3; ++c) {
                if (cfg.channel != ColorChannel::All &&
                    static_cast<int>(cfg.channel) != c) {
                    continue;
                }
                float v = static_cast<float>(pixels_[i + c]) / 255.0f;
                v = (v - 0.5f) * cfg.contrast + 0.5f + cfg.brightness;
                v = std::clamp(v, 0.0f, 1.0f);
                pixels_[i + c] = static_cast<uint8_t>(v * 255.0f + 0.5f);
            }
        }
    }

private:
    int width_;
    int height_;
    std::string name_ = "default";
    std::vector<uint8_t> pixels_;
};

std::string library_version() {
    return "1.2.0";
}

EMSCRIPTEN_BINDINGS(image_module) {
    function("libraryVersion", &library_version);

    enum_<ColorChannel>("ColorChannel")
        .value("Red", ColorChannel::Red)
        .value("Green", ColorChannel::Green)
        .value("Blue", ColorChannel::Blue)
        .value("All", ColorChannel::All);

    value_object<FilterConfig>("FilterConfig")
        .field("brightness", &FilterConfig::brightness)
        .field("contrast", &FilterConfig::contrast)
        .field("channel", &FilterConfig::channel);

    class_<ImageProcessor>("ImageProcessor")
        .constructor<int, int>()
        .property("name", &ImageProcessor::name, &ImageProcessor::set_name)
        .function("width", &ImageProcessor::width)
        .function("height", &ImageProcessor::height)
        .function("pixelView", &ImageProcessor::pixel_view)
        .function("applyFilter", &ImageProcessor::apply_filter);
}
```

### JavaScript에서의 사용과 안전한 메모리 해제

```javascript
import createImageModule from "./dist/image_filter.js";

async function main() {
  const Module = await createImageModule();
  console.log("버전:", Module.libraryVersion());

  const proc = new Module.ImageProcessor(1920, 1080);
  try {
    proc.name = "hero-banner";

    // Zero-Copy로 선형 메모리 뷰 획득
    const view = proc.pixelView();
    view.fill(128); // 실제로는 Canvas ImageData.data 등을 set()

    proc.applyFilter({
      brightness: 0.1,
      contrast: 1.25,
      channel: Module.ColorChannel.All,
    });

    console.log("첫 픽셀 R:", proc.pixelView()[0]);
  } finally {
    // 매우 중요: JS GC는 C++ 힙 메모리를 해제하지 않으므로 반드시 delete() 호출!
    proc.delete();
  }
}

main();
```

---

## 3. C++ 객체 수명 관리: 왜 `.delete()`가 필수인가?

JavaScript의 가비지 컬렉터(GC)는 JS 힙에 있는 얇은 래퍼 객체만 추적합니다. 실제 `ImageProcessor` 인스턴스와 그 내부의 `std::vector<uint8_t>`(1920×1080×4 ≈ 8.3MB)는 **WebAssembly 선형 메모리(C++ 힙)** 에 놓여 있습니다.

`proc.delete()`를 호출하지 않으면, JS 변수가 스코프를 벗어나더라도 C++ 소멸자가 절대 호출되지 않아 수십 번의 프레임만으로 브라우저 메모리 한계에 도달합니다.

### 수명 관리 전략 비교

| 전략 | 특징 | 권장도 |
| --- | --- | --- |
| `try { ... } finally { obj.delete(); }` | 즉시·확정적 해제, 예외 발생 시에도 안전 | **최우선 권장** |
| `.deleteLater()` | 현재 이벤트 루프 턴 종료 시 일괄 해제 | 짧은 임시 객체에 보조적으로 사용 |
| `std::shared_ptr` 반환 (`.smart_ptr<>`) | C++과 JS가 소유권을 공유 (JS는 여전히 `.delete()`로 참조 카운트 감소 필요) | 공유 리소스 |
| `FinalizationRegistry` | GC 시점에 해제 예약 | **보조 수단으로만 사용** (실행 시점 비결정적) |

### 스마트 포인터와 원시 포인터 규칙

Embind는 안전을 위해 기본적으로 원시 포인터(`T*`) 반환이나 인자 전달을 차단합니다. 소유권 정책을 명시해야 합니다.

```cpp
// 권장: std::shared_ptr로 소유권 명시
std::shared_ptr<ImageProcessor> create_processor(int w, int h) {
    return std::make_shared<ImageProcessor>(w, h);
}

EMSCRIPTEN_BINDINGS(smart_ptr_demo) {
    class_<ImageProcessor>("ImageProcessor")
        .smart_ptr<std::shared_ptr<ImageProcessor>>("ImageProcessorPtr")
        .constructor<int, int>();

    function("createProcessor", &create_processor);
}
```

불가피하게 원시 포인터를 노출할 때는 함수 등록 시 `allow_raw_pointers()`를 추가해야 하지만, Dangling Pointer 위험을 개발자가 직접 책임져야 합니다.

---

## 4. Zero-Copy 메모리 뷰와 Detached ArrayBuffer 함정

수 MB짜리 이미지나 오디오 버퍼를 JS와 Wasm 사이에 복사(`std::vector` 변환)하면 성능이 크게 떨어집니다. `typed_memory_view`는 선형 메모리의 특정 구간을 가리키는 `TypedArray` 뷰를 생성하므로 **복사 비용이 0**입니다.

하지만 `-sALLOW_MEMORY_GROWTH=1`이 활성화된 환경에서는 치명적인 함정이 존재합니다.

```mermaid
flowchart TD
    A["1. const view = proc.pixelView()<br/>(기존 16MB ArrayBuffer 참조)"] --> B["2. C++ 내부에서 큰 할당 발생<br/>(vector resize / malloc)"]
    B --> C["3. memory.grow() 실행<br/>새 32MB ArrayBuffer 생성 및 데이터 복사"]
    C --> D["4. 기존 16MB ArrayBuffer는 Detached 상태!"]
    D --> E["5. 기존 view[0] 접근 시<br/>undefined 또는 byteLength === 0"]
    C --> F["해결: 매 접근 직전<br/>proc.pixelView() 또는 Module.HEAPU8 재획득"]
```

> [!CAUTION]
> `typed_memory_view`로 얻은 `Uint8Array`를 **오랫동안 변수에 캐싱해 두고 그 사이에 C++ 힙 할당 함수를 호출하지 마세요.** 또한 C++ 측에서 `std::vector`가 재할당(`push_back` 등)되어 `data()` 포인터가 바뀌면, 메모리가 성장하지 않았더라도 기존 뷰가 잘못된 주소를 가리키는 Use-After-Free 버그가 발생합니다.

안전한 사용 규칙은 다음과 같습니다.
1. `pixelView()` 반환 직후 다른 Wasm 함수를 호출하지 않고 즉시 읽거나 쓰기(예: `ctx.putImageData`).
2. `std::vector` 대신 크기가 고정된 버퍼를 유지하거나, 작업 후 반드시 새로 `pixelView()`를 호출.

---

## 5. `emscripten::val`로 동적 JS API 다루기

C++ 코드 내부에서 가끔 브라우저의 JS 객체나 콘솔, 콜백 함수를 직접 호출해야 할 때는 `emscripten::val`을 사용합니다.

```cpp
#include <emscripten/val.h>

void notify_js_progress(const emscripten::val& callback, int percent, const std::string& label) {
    emscripten::val info = emscripten::val::object();
    info.set("percent", percent);
    info.set("label", label);
    callback(info);
}
```

단, `val`의 속성 조회(`obj["prop"]`)는 내부적으로 문자열 기반 JS 핸들 테이블을 거치므로, **픽셀 단위·샘플 단위 핫 루프(Hot Loop) 안에서는 절대 사용하지 마세요.** 핫 루프는 순수 C++ 포인터/배열에서 돌리고, 완료 시점에만 `val`로 결과를 알리는 것이 핵심입니다.

---

## 6. 메모리 오류 탐지 및 디버깅 옵션

C/C++ Wasm 모듈을 개발할 때는 다음 런타임 검사 플래그를 Debug 빌드에 켜서 메모리 버그를 조기에 잡아야 합니다.

| 플래그 | 탐지하는 버그 | 성능 비용 |
| --- | --- | --- |
| `-sSAFE_HEAP=1` | 널 포인터 역참조, 정렬(alignment) 위반, 범위 초과 접근 | 높음 (개발 전용) |
| `-sSTACK_OVERFLOW_CHECK=2` | C/C++ 스택 오버플로우 및 스택 카나리 손상 | 중간 |
| `-fsanitize=address` | Use-After-Free, Buffer Overflow, 이중 해제(Double Free) | 매우 높음 (개발 전용) |
| `-fsanitize=undefined` | 정수 오버플로우, 시프트 범위 초과 등 UB | 높음 |

```bash
# AddressSanitizer(ASan) + 메모리 누수 감지(LSan) 활성화 개발 빌드
em++ image_filter.cpp -std=c++20 -O1 -g -lembind \
  -fsanitize=address \
  -sALLOW_MEMORY_GROWTH=1 \
  -o dist/image_filter_debug.js
```

> [!NOTE]
> ASan 빌드는 메모리 사용량이 늘어나므로 `-sINITIAL_MEMORY`를 충분히 크게 잡거나 `-sALLOW_MEMORY_GROWTH=1`과 함께 사용해야 합니다.

---

## 요약

- Embind(`-lembind`)는 `EMSCRIPTEN_BINDINGS` 블록으로 C++ 함수, `enum class`, `struct`(`value_object`), `class`를 JavaScript에 타입 안전하게 노출합니다.
- JS 가비지 컬렉터는 C++ 힙을 관리하지 않으므로, Embind 클래스 인스턴스는 반드시 `try ... finally { obj.delete(); }`로 명시적 해제해야 합니다.
- `typed_memory_view`는 Zero-Copy 성능을 제공하지만, `memory.grow()`나 벡터 재할당 이후에는 무효화되므로 오래 캐싱해서는 안 됩니다.
- 핫 루프에서는 `emscripten::val` 대신 순수 C++ 메모리에서 연산하고, Debug 빌드에는 `-sSAFE_HEAP=1`과 `-fsanitize=address`를 적극 활용합니다.

---

## 연습문제

1. `ImageProcessor` 클래스에 `invert()`와 `grayscale()` 메서드를 추가하고, `EMSCRIPTEN_BINDINGS`에 등록한 뒤 JS에서 호출해 보세요.
2. `proc.delete()`를 의도적으로 호출하지 않은 채 반복문으로 `ImageProcessor(1920, 1080)`를 200번 생성해 브라우저 메모리 증가를 관찰하고, `try ... finally`로 수정해 해결하세요.
3. `-sALLOW_MEMORY_GROWTH=1` 환경에서 `pixelView()`를 캐싱한 상태에서 대용량 벡터를 추가 할당했을 때 `view.byteLength`가 `0`으로 변하는 현상을 직접 재현해 보세요.
4. `emscripten::val` 콜백 인자를 받아 필터 처리가 25%, 50%, 75%, 100% 진행될 때마다 JS 측 진행률 UI(또는 콘솔)에 보고하는 메서드를 구현하세요.

---

[◀ 이전: C++와 Emscripten 툴체인](ch09-Cpp와Emscripten툴체인.md) | [📖 목차](00-목차.md) | [다음: Canvas · WebGL · SDL 포팅 기초 ▶](ch11-Canvas_WebGL_SDL포팅기초.md)
