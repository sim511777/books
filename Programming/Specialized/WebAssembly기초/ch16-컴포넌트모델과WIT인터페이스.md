# 16장. 컴포넌트 모델과 WIT 인터페이스

[◀ 이전: 15장. WASI와 서버사이드 엣지 런타임](ch15-WASI와서버사이드_엣지런타임.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, 프로파일링과 보안 샌드박스 ▶](ch17-디버깅_프로파일링과보안샌드박스.md)

---

기존 코어 WebAssembly(Core WASM) 모듈은 놀라운 이식성과 실행 성능을 제공하지만, 경계를 넘나드는 데이터 표현이 `i32`, `i64`, `f32`, `f64` 같은 원시 숫자 타입으로 제한되어 있습니다. 문자열 하나를 주고받으려 해도 호출자와 피호출자가 선형 메모리(Linear Memory)의 오프셋·길이·인코딩 규칙·메모리 해제 주체를 일일이 합의해야 합니다. 이 문제를 해결하기 위해 등장한 표준이 **WebAssembly 컴포넌트 모델(Component Model)**과 인터페이스 정의 언어인 **WIT(WebAssembly Interface Types)**입니다.

이 장에서는 컴포넌트 모델이 왜 필요한지, WIT 문법으로 월드(World)와 인터페이스를 설계하는 방법, 그리고 Rust로 만든 컴포넌트를 `wasm-tools`와 `wasmtime`으로 조합·실행하는 실전 워크플로를 살펴봅니다.

---

## 16.1 코어 모듈의 한계와 컴포넌트 모델의 등장

코어 WebAssembly 모듈 두 개를 직접 연결해 본 개발자라면 곧장 다음과 같은 벽에 부딪힙니다.

- **문자열·리스트·레코드의 부재**: 모든 복합 타입을 포인터와 길이의 쌍으로 평탄화(flatten)해야 합니다.
- **메모리 소유권의 모호함**: 호스트나 다른 모듈이 선형 메모리에 버퍼를 쓸 때 `malloc`/`realloc`/`free` 심볼을 어떤 규약으로 노출할지 표준이 없습니다.
- **언어별 바인딩 파편화**: JavaScript에서는 `wasm-bindgen`, C++에서는 `Embind`, Go나 Python에서는 각기 다른 글루 코드가 필요합니다.
- **보안 경계 취약성**: 두 모듈이 같은 선형 메모리를 공유하면 한 모듈의 버그가 다른 모듈의 데이터를 손상시킬 수 있습니다.

**컴포넌트 모델**은 코어 모듈을 감싸는 고수준 패키징·조합 규격입니다. 컴포넌트는 코어 모듈과 달리 자신의 선형 메모리를 외부에 직접 노출하지 않으며, **Canonical ABI**라는 표준 변환 계층을 통해 고수준 타입(문자열, 레코드, 변이형, 리소스)을 안전하게 주고받습니다.

```mermaid
flowchart LR
    subgraph CompA["컴포넌트 A (Rust)"]
        CoreA["Core WASM Module"]
        MemA["독립 선형 메모리 A"]
        CoreA --- MemA
    end

    subgraph ABI["Canonical ABI"]
        LiftLower["Lift / Lower 변환<br/>(cabi_realloc 기반 복사)"]
    end

    subgraph CompB["컴포넌트 B (Python / C++)"]
        CoreB["Core WASM Module"]
        MemB["독립 선형 메모리 B"]
        CoreB --- MemB
    end

    CompA -- "export: filter-image" --> LiftLower
    LiftLower -- "import: filter-image" --> CompB
```

| 구분 | 코어 WebAssembly 모듈 | WebAssembly 컴포넌트 |
| :--- | :--- | :--- |
| **타입 시스템** | `i32`, `i64`, `f32`, `f64`, `v128`, ref | `bool`, `string`, `list<T>`, `record`, `variant`, `result`, `option`, `resource` |
| **메모리 모델** | 선형 메모리를 import/export로 공유 가능 | **Shared-nothing** — 컴포넌트별 선형 메모리 격리 |
| **언어 간 조합** | 수동 FFI 글루 코드 필요 | WIT 계약을 통해 언어 무관 합성(Composition) |
| **ABI 규약** | 각 언어·도구별 비표준 규약 | **Canonical ABI** 표준 규약 |
| **WASI 버전** | WASI Preview 1 (`wasi_snapshot_preview1`) | WASI Preview 2 (`wasi:io`, `wasi:http`, `wasi:filesystem` 등) |

> [!NOTE]
> 컴포넌트 모델은 코어 WebAssembly를 대체하지 않습니다. 컴포넌트 내부의 실제 연산은 여전히 코어 WASM 모듈이 수행하며, 컴포넌트 계층은 그 위에 **타입 안전한 경계와 표준 합성 규칙**을 덧붙이는 역할을 합니다.

---

## 16.2 Canonical ABI의 동작 원리

Canonical ABI는 WIT의 고수준 타입을 코어 WASM 함수 시그니처로 변환(**flatten**)하고, 컴포넌트 경계를 넘을 때 데이터를 직렬화(**lower**)·역직렬화(**lift**)하는 규칙을 정의합니다.

- **Lowering**: 컴포넌트 내부의 고수준 값을 코어 WASM 표현(숫자 레지스터 또는 선형 메모리 바이트열)으로 내리는 과정입니다.
- **Lifting**: 코어 WASM 표현에서 고수준 값으로 끌어올리는 과정입니다.
- **`cabi_realloc`**: 피호출 컴포넌트가 문자열이나 리스트를 수신할 때 메모리를 할당하기 위해 반드시 노출하는 표준 할당자 함수입니다.

예를 들어 Rust 컴포넌트가 `string`을 반환하면 실제로는 다음과 같은 흐름이 일어납니다.

1. Rust 컴포넌트가 자신의 선형 메모리 안에 UTF-8 바이트열을 할당합니다.
2. 호스트(또는 호출자 컴포넌트)는 `(ptr, len)` 반환값을 받아 해당 영역을 읽습니다.
3. 필요한 경우 호출자의 `cabi_realloc`을 호출해 호출자 메모리로 데이터를 복사합니다.
4. Rust 컴포넌트가 노출한 `cabi_post_<func>` 함수가 호출되어 임시 반환 버퍼를 해제합니다.

이처럼 컴포넌트 간 메모리를 절대 공유하지 않고 **소유권이 명확한 복사**를 수행하므로, 메모리 손상(Memory Corruption)과 댕글링 포인터 문제가 구조적으로 차단됩니다.

---

## 16.3 WIT 문법 핵심 정리

WIT(`.wit`)는 컴포넌트가 무엇을 **내보내고(export)** 무엇을 **가져오는지(import)** 선언하는 인터페이스 정의 언어입니다.

### 패키지, 인터페이스, 월드

- **package**: 네임스페이스와 버전을 가집니다. (예: `package acme:image-ops@1.0.0;`)
- **interface**: 타입과 함수의 논리적 묶음입니다.
- **world**: 하나의 컴포넌트가 실제로 구현하는 전체 계약(`import`/`export` 집합)입니다.

```wit
// wit/world.wit
package acme:image-ops@1.0.0;

/// 이미지 필터 처리에 필요한 공통 타입 정의
interface types {
    /// 픽셀 포맷
    enum pixel-format {
        rgba8,
        rgb8,
        grayscale8,
    }

    /// 이미지 메타데이터와 원시 바이트 버퍼
    record image-buffer {
        width: u32,
        height: u32,
        format: pixel-format,
        pixels: list<u8>,
    }

    /// 필터 옵션 (태그가 붙은 합 타입)
    variant filter-kind {
        grayscale,
        invert,
        brightness(s32),
        gaussian-blur(f32),
    }

    /// 처리 실패 시 반환할 오류
    record filter-error {
        code: u32,
        message: string,
    }
}

/// 로깅을 위한 호스트 import 인터페이스
interface logger {
    log: func(level: string, message: string);
}

/// 외부에 제공할 필터 처리 인터페이스
interface processor {
    use types.{image-buffer, filter-kind, filter-error};

    apply-filter: func(
        input: image-buffer,
        kind: filter-kind,
    ) -> result<image-buffer, filter-error>;
}

/// 실제 컴포넌트가 만족해야 하는 월드
world image-filter-plugin {
    import logger;
    export processor;
}
```

### WIT의 주요 타입

| WIT 타입 | 설명 | Rust 매핑 예시 (`wit-bindgen`) |
| :--- | :--- | :--- |
| `bool`, `u8`..`u64`, `s8`..`s64`, `f32`, `f64` | 기본 스칼라 타입 | `bool`, `u8`..`u64`, `i8`..`i64`, `f32`, `f64` |
| `char`, `string` | 유니코드 스칼라, UTF-8 문자열 | `char`, `String` |
| `list<T>` | 가변 길이 배열 | `Vec<T>` |
| `tuple<A, B>` | 고정 길이 튜플 | `(A, B)` |
| `record` | 명명된 필드 구조체 | `struct` |
| `enum` | 데이터 없는 열거형 | `enum` |
| `variant` | 데이터를 담는 태그드 유니온 | `enum` (payload 포함) |
| `flags` | 비트마스크 플래그 | `bitflags` 기반 구조체 |
| `option<T>` | 값의 존재/부재 | `Option<T>` |
| `result<T, E>` | 성공 또는 오류 반환 | `Result<T, E>` |
| `resource` | 핸들 기반 캡슐화 객체(메서드 보유) | `Guest` 트레이트 + 핸들 래퍼 |

> [!TIP]
> WIT 식별자는 반드시 **kebab-case**(`apply-filter`, `image-buffer`)를 사용합니다. `wit-bindgen`이 Rust에서는 `snake_case`/`PascalCase`로, TypeScript에서는 `camelCase`/`PascalCase`로, Python에서는 `snake_case`로 자동 변환해 줍니다.

### Resource 타입으로 상태 캡슐화하기

파일 핸들, HTTP 요청, DB 커넥션처럼 수명 주기를 관리해야 하는 객체는 `resource`로 정의합니다.

```wit
interface session {
    resource image-session {
        constructor(width: u32, height: u32);
        width: func() -> u32;
        height: func() -> u32;
        apply-brightness: func(delta: s32);
        export-png: func() -> result<list<u8>, string>;
    }
}
```

호출자는 `image-session`의 내부 메모리 레이아웃에 접근할 수 없으며, 오직 정의된 메서드와 정수 핸들을 통해서만 상호작용합니다.

---

## 16.4 Rust로 WebAssembly 컴포넌트 빌드하기

최신 Rust 환경에서는 `wasm32-wasip2` 타깃(또는 `cargo-component`)을 사용해 컴포넌트를 직접 생성할 수 있습니다.

### 1) 타깃 및 도구 설치

```bash
rustup target add wasm32-wasip2
cargo install cargo-component wasm-tools
```

### 2) 라이브러리 프로젝트 생성

```bash
cargo component new --lib image-filter-plugin
cd image-filter-plugin
```

생성된 `Cargo.toml`의 핵심 설정은 다음과 같습니다.

```toml
[package]
name = "image-filter-plugin"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wit-bindgen-rt = { version = "0.36", features = ["bitflags"] }

[package.metadata.component]
package = "acme:image-ops"
```

### 3) WIT 계약 구현 (`src/lib.rs`)

앞서 작성한 `wit/world.wit`를 프로젝트에 저장한 뒤 `cargo component build --release`를 실행하면 `src/bindings.rs`가 자동 생성됩니다. 이제 트레이트를 구현합니다.

```rust
#[allow(warnings)]
mod bindings;

use bindings::acme::image_ops::logger;
use bindings::exports::acme::image_ops::processor::{
    FilterError, FilterKind, Guest, ImageBuffer, PixelFormat,
};

struct Component;

impl Guest for Component {
    fn apply_filter(input: ImageBuffer, kind: FilterKind) -> Result<ImageBuffer, FilterError> {
        let expected_len = match input.format {
            PixelFormat::Rgba8 => (input.width * input.height * 4) as usize,
            PixelFormat::Rgb8 => (input.width * input.height * 3) as usize,
            PixelFormat::Grayscale8 => (input.width * input.height) as usize,
        };

        if input.pixels.len() != expected_len {
            return Err(FilterError {
                code: 400,
                message: format!(
                    "픽셀 버퍼 길이 불일치: expected={expected_len}, actual={}",
                    input.pixels.len()
                ),
            });
        }

        logger::log("info", "이미지 필터 처리를 시작합니다.");

        let mut out = input.pixels;
        match kind {
            FilterKind::Invert => {
                let step = match input.format {
                    PixelFormat::Rgba8 => 4,
                    PixelFormat::Rgb8 => 3,
                    PixelFormat::Grayscale8 => 1,
                };
                for chunk in out.chunks_exact_mut(step) {
                    chunk[0] = 255 - chunk[0];
                    if step >= 3 {
                        chunk[1] = 255 - chunk[1];
                        chunk[2] = 255 - chunk[2];
                    }
                }
            }
            FilterKind::Brightness(delta) => {
                for px in &mut out {
                    let v = (*px as i32 + delta).clamp(0, 255);
                    *px = v as u8;
                }
            }
            FilterKind::Grayscale => {
                if matches!(input.format, PixelFormat::Rgba8 | PixelFormat::Rgb8) {
                    let step = if input.format == PixelFormat::Rgba8 { 4 } else { 3 };
                    for chunk in out.chunks_exact_mut(step) {
                        let lum = (0.299 * chunk[0] as f32
                            + 0.587 * chunk[1] as f32
                            + 0.114 * chunk[2] as f32) as u8;
                        chunk[0] = lum;
                        chunk[1] = lum;
                        chunk[2] = lum;
                    }
                }
            }
            FilterKind::GaussianBlur(_radius) => {
                return Err(FilterError {
                    code: 501,
                    message: "가우시안 블러는 별도 최적화 컴포넌트에서 처리하세요.".into(),
                });
            }
        }

        Ok(ImageBuffer {
            width: input.width,
            height: input.height,
            format: input.format,
            pixels: out,
        })
    }
}

bindings::export!(Component with_types_in bindings);
```

### 4) 컴포넌트 검증 및 WIT 추출

```bash
cargo component build --release
wasm-tools component wit target/wasm32-wasip1/release/image_filter_plugin.wasm
```

출력 예시:

```text
package root:component;

world root {
  import acme:image-ops/logger@1.0.0;
  export acme:image-ops/processor@1.0.0;
}
```

이 명령으로 바이너리가 실제 컴포넌트 규격을 만족하는지, 의도한 `import`/`export` 계약을 정확히 노출하는지 즉시 확인할 수 있습니다.

---

## 16.5 컴포넌트 합성(Composition)과 호스트 실행

컴포넌트 모델의 진가는 서로 다른 언어로 만든 컴포넌트를 하나의 파이프라인으로 **정적 합성**할 수 있다는 점입니다. 예를 들어 `image-filter-plugin`이 필요로 하는 `logger` 인터페이스를 다른 컴포넌트(`console-logger.wasm`)가 `export`한다면 `wasm-tools compose`로 두 컴포넌트를 묶을 수 있습니다.

```bash
# 1) 두 컴포넌트의 인터페이스를 연결해 단일 컴포넌트로 합성
wasm-tools compose image_filter_plugin.wasm \
  -d console_logger.wasm \
  -o composed_app.wasm

# 2) 합성된 결과물의 외부 계약 확인
wasm-tools component wit composed_app.wasm
```

이제 `composed_app.wasm`은 내부적으로 `logger` 의존성이 충족되었으므로 외부에서는 `processor`만 요구합니다.

### Wasmtime에서 컴포넌트 호출하기 (Rust 호스트 예시)

호스트 애플리케이션에서는 `wasmtime::component::bindgen!` 매크로로 WIT 계약을 그대로 불러와 강타입으로 호출할 수 있습니다.

```rust
use wasmtime::component::{Component, Linker};
use wasmtime::{Config, Engine, Store};

wasmtime::component::bindgen!({
    path: "wit",
    world: "image-filter-plugin",
});

struct HostState;

impl acme::image_ops::logger::Host for HostState {
    fn log(&mut self, level: String, message: String) {
        println!("[WASM {level}] {message}");
    }
}

fn main() -> wasmtime::Result<()> {
    let mut config = Config::new();
    config.wasm_component_model(true);

    let engine = Engine::new(&config)?;
    let component = Component::from_file(&engine, "image_filter_plugin.wasm")?;

    let mut linker = Linker::new(&engine);
    acme::image_ops::logger::add_to_linker(&mut linker, |state: &mut HostState| state)?;

    let mut store = Store::new(&engine, HostState);
    let bindings = ImageFilterPlugin::instantiate(&mut store, &component, &linker)?;

    let input = acme::image_ops::types::ImageBuffer {
        width: 2,
        height: 1,
        format: acme::image_ops::types::PixelFormat::Rgb8,
        pixels: vec![10, 20, 30, 200, 150, 100],
    };

    let result = bindings.acme_image_ops_processor().call_apply_filter(
        &mut store,
        &input,
        acme::image_ops::types::FilterKind::Invert,
    )??;

    println!("결과 픽셀: {:?}", result.pixels);
    Ok(())
}
```

### 실무에서 자주 겪는 함정

> [!WARNING]
> **대용량 바이너리 복사 비용**: 컴포넌트 모델은 `shared-nothing` 원칙 때문에 경계를 넘을 때마다 `list<u8>` 데이터를 복사할 수 있습니다. 4K 이미지 필터를 프레임당 60번 호출하는 초고빈도 루프라면, 모든 픽셀을 매번 컴포넌트 경계로 넘기기보다 **컴포넌트 내부에서 여러 필터를 파이프라인으로 묶어 한 번만 호출**하는 설계가 훨씬 빠릅니다.

- **WIT 버전 불일치**: `acme:image-ops@1.0.0`과 `acme:image-ops@1.1.0`은 다른 인터페이스로 취급됩니다. 합성 시 `wasm-tools compose`가 타입 불일치 오류를 내면 `package` 버전을 먼저 확인하세요.
- **코어 모듈과의 혼동**: 일반 `wasm32-unknown-unknown` 빌드 산출물은 코어 모듈이지 컴포넌트가 아닙니다. WASI Preview 1 코어 모듈을 컴포넌트로 감싸려면 `wasm-tools component new module.wasm --adapt wasi_snapshot_preview1.reactor.wasm -o component.wasm` 어댑터 단계가 필요합니다.

---

## 요약

- 코어 WASM 모듈은 원시 숫자 타입만 지원하며 선형 메모리를 공유해야 하지만, **컴포넌트 모델**은 Canonical ABI를 통해 고수준 타입과 메모리 격리(`shared-nothing`)를 표준화합니다.
- **WIT**는 `package`, `interface`, `world` 단위로 컴포넌트의 입출력 계약을 선언하며, `record`, `variant`, `result`, `resource` 같은 풍부한 타입을 제공합니다.
- `cargo-component`, `wasm-tools`, `wasmtime`을 조합하면 서로 다른 언어로 구현된 컴포넌트를 타입 안전하게 합성하고 호스트에서 강타입으로 실행할 수 있습니다.
- 경계 간 데이터 복사 비용을 고려해, 대용량 데이터는 **굵은 입도(coarse-grained)**의 인터페이스로 설계하는 것이 실무 성능에 유리합니다.

---

## 연습문제

1. **WIT 인터페이스 확장**: 16.3절의 `filter-kind`에 `crop(record { x: u32, y: u32, width: u32, height: u32 })`와 `threshold(u8)` 변이형을 추가하고, `wasm-tools component wit` 명령으로 문법 오류 없이 파싱되는지 확인하세요.
2. **Resource 기반 상태 설계**: 매번 전체 `image-buffer`를 경계로 넘기지 않고, `resource image-canvas`를 생성해 여러 필터(`apply-invert`, `apply-brightness`)를 연속으로 적용한 뒤 최종 `pixels()`만 한 번 꺼내오는 WIT 월드를 설계해 보세요.
3. **컴포넌트 검사**: 기존에 작성한 `image-filter-plugin`을 빌드한 뒤 `wasm-tools validate --features all` 및 `wasm-tools component wit` 명령으로 유효성과 외부 계약을 검증하세요.
4. **아키텍처 비교**: 실시간 브라우저 화상회의 배경 블러 처리 모듈을 설계할 때 코어 WASM(공유 선형 메모리)과 컴포넌트 모델 중 어떤 방식이 더 적합한지 데이터 복사 비용과 확장성 측면에서 정리해 보세요.

---

[◀ 이전: 15장. WASI와 서버사이드 엣지 런타임](ch15-WASI와서버사이드_엣지런타임.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, 프로파일링과 보안 샌드박스 ▶](ch17-디버깅_프로파일링과보안샌드박스.md)
