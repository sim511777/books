# 6장. wasm-bindgen과 타입 바인딩

[◀ 이전: 5장. Rust와 wasm-pack 환경 구축](ch05-Rust와wasm-pack환경구축.md) | [📖 목차](00-목차.md) | [다음: 7장. 웹 API 제어: DOM, Canvas와 web-sys ▶](ch07-웹API제어_DOM_Canvas와web-sys.md)

---

앞 장에서 `#[wasm_bindgen]` 매크로 한 줄만으로 Rust 함수를 JavaScript에서 호출할 수 있었습니다. 그런데 WebAssembly 자체는 숫자(`i32`, `i64`, `f32`, `f64`)만 직접 주고받을 수 있는데, 어떻게 `String`, 구조체(`struct`), `Result<T, E>`, 심지어 JavaScript 콜백 함수까지 자연스럽게 오고 갈 수 있을까요?

이번 장에서는 `wasm-bindgen`의 내부 동작 원리를 짚어보고, 실무에서 자주 사용하는 Rust ↔ JS/TS 타입 매핑, 구조체·열거형 노출, `js-sys` 활용, `serde-wasm-bindgen` 기반 직렬화, JS 함수 임포트와 콜백(`Closure`) 패턴까지 체계적으로 정리합니다.

## 1. `wasm-bindgen`은 어떻게 동작하는가?

`wasm-bindgen`은 컴파일 시점에 두 가지를 자동으로 생성합니다.

1. **WASM 측 어댑터(Shim)**: Rust 타입(`&str`, `String`, `Vec<u8>`, 구조체 등)을 선형 메모리의 `(ptr, len)` 쌍이나 정수 핸들로 변환합니다.
2. **JS 측 글루 코드(`.js`)**: 선형 메모리에서 UTF-8 문자열/배열을 읽고 쓰며, JS 객체(예: `Array`, `Error`, 콜백 함수)를 내부 힙 테이블(`heap` 배열)에 저장하고 정수 인덱스로 WASM에 전달합니다.

```mermaid
flowchart LR
    JS["JavaScript / TypeScript"] -->|"greet('철수')"| G["생성된 JS 글루<br/>(TextEncoder + malloc)"]
    G -->|"(ptr, len)"| WA["WASM 어댑터 함수"]
    WA -->|"Rust &str"| RF["실제 Rust 함수"]
    RF -->|"String 반환"| WA
    WA -->|"(out_ptr, out_len) 기록"| G
    G -->|"TextDecoder + free"| JS
```

이 구조 덕분에 개발자는 수동으로 `TextEncoder`, `malloc`, `free`를 작성하지 않고도 타입 안전한 인터페이스를 유지할 수 있습니다. 다만 경계를 넘을 때마다 문자열 복사나 직렬화 비용이 발생한다는 점은 항상 염두에 두어야 합니다.

## 2. 기본 타입 매핑과 `Option` / `Result`

| Rust 타입 | JS / TypeScript 타입 | 비고 |
| --- | --- | --- |
| `i8`..`i32`, `u8`..`u32`, `f32`, `f64` | `number` | 레지스터로 직접 전달 (비용 최소) |
| `i64`, `u64` | `bigint` | 정밀도 손실 없음 |
| `bool` | `boolean` | `0`/`1` 변환 |
| `char` | `string` | 단일 유니코드 스칼라 |
| `String`, `&str` | `string` | UTF-8 ↔ UTF-16 변환·복사 발생 |
| `Vec<u8>`, `&[u8]` | `Uint8Array` | `Box<[u8]>`도 동일 |
| `Vec<f32>`, `&[f32]` | `Float32Array` | 수치 배열 전달에 유리 |
| `Option<T>` | `T \| undefined` | `None` → `undefined` |
| `Result<T, E>` | `T` (실패 시 JS `throw`) | `E: Into<JsValue>` 구현 필요 |

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn safe_divide(a: f64, b: f64) -> Result<f64, JsError> {
    if b == 0.0 {
        return Err(JsError::new("0으로 나눌 수 없습니다."));
    }
    Ok(a / b)
}

#[wasm_bindgen]
pub fn find_even(values: &[i32]) -> Option<i32> {
    values.iter().copied().find(|v| v % 2 == 0)
}
```

JavaScript에서 호출:

```javascript
try {
  console.log(safe_divide(10, 2)); // 5
  console.log(safe_divide(10, 0)); // Error 발생
} catch (err) {
  console.error(err.message); // "0으로 나눌 수 없습니다."
}

console.log(find_even(new Int32Array([1, 3, 5, 8]))); // 8
console.log(find_even(new Int32Array([1, 3, 5])));    // undefined
```

> [!TIP]
> 에러를 던질 때 `Result<T, String>`보다 **`Result<T, JsError>`**를 사용하면 JS 측에서 `err instanceof Error`가 `true`인 표준 `Error` 객체를 받게 되어 디버깅과 에러 처리가 깔끔해집니다.

## 3. 구조체(`struct`)와 열거형(`enum`) 노출하기

### 3.1 `struct`와 `impl` 바인딩

`#[wasm_bindgen]`이 붙은 구조체는 JS 클래스로 노출됩니다. `String`처럼 `Copy`가 아닌 필드는 `pub`으로 직접 노출할 수 없으므로 `getter`/`setter` 메서드로 감싸야 합니다.

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub struct Counter {
    label: String,
    count: i32,
}

#[wasm_bindgen]
impl Counter {
    #[wasm_bindgen(constructor)]
    pub fn new(label: String, initial: i32) -> Counter {
        Counter {
            label,
            count: initial,
        }
    }

    #[wasm_bindgen(getter)]
    pub fn label(&self) -> String {
        self.label.clone()
    }

    #[wasm_bindgen(setter)]
    pub fn set_label(&mut self, label: String) {
        self.label = label;
    }

    #[wasm_bindgen(getter)]
    pub fn count(&self) -> i32 {
        self.count
    }

    pub fn increment(&mut self, delta: i32) -> i32 {
        self.count += delta;
        self.count
    }
}
```

JavaScript에서 사용 후에는 WASM 힙 메모리를 즉시 돌려주기 위해 **`free()`**를 호출하는 습관이 중요합니다(또는 최신 브라우저의 `FinalizationRegistry` 지원에 기대기보다 명시적으로 관리합니다).

```typescript
const counter = new Counter("클릭 수", 0);
console.log(counter.label);        // "클릭 수"
console.log(counter.increment(5)); // 5
counter.label = "총 클릭";
counter.free(); // WASM 메모리 명시적 해제
```

### 3.2 C-style `enum` 노출

단순 변형(variant)만 갖는 열거형은 바로 JS enum 객체로 노출할 수 있습니다.

```rust
#[wasm_bindgen]
#[derive(Copy, Clone, Debug, PartialEq)]
pub enum LogLevel {
    Debug = 0,
    Info = 1,
    Warn = 2,
    Error = 3,
}

#[wasm_bindgen]
pub fn format_log(level: LogLevel, msg: &str) -> String {
    format!("[{:?}] {}", level, msg)
}
```

## 4. `js-sys`와 `serde-wasm-bindgen`

### 4.1 `js-sys`로 JS 내장 타입 직접 제어하기

`js-sys` 크레이트는 `Object`, `Array`, `Map`, `Set`, `Date`, `Uint8Array`, `Promise`, `Function` 등 표준 ECMAScript 내장 객체에 대한 얇은 바인딩을 제공합니다.

```toml
[dependencies]
wasm-bindgen = "0.2"
js-sys = "0.3"
```

```rust
use js_sys::{Array, Date, Uint8Array};
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn current_timestamp_ms() -> f64 {
    Date::now()
}

#[wasm_bindgen]
pub fn double_array(input: &Uint8Array) -> Uint8Array {
    // JS TypedArray -> Rust Vec 복사 후 연산
    let mut data = input.to_vec();
    for b in &mut data {
        *b = b.saturating_mul(2);
    }
    // 다시 JS Uint8Array로 반환
    Uint8Array::from(data.as_slice())
}

#[wasm_bindgen]
pub fn make_tags() -> Array {
    let arr = Array::new();
    arr.push(&JsValue::from_str("rust"));
    arr.push(&JsValue::from_str("wasm"));
    arr.push(&JsValue::from_str("performance"));
    arr
}
```

### 4.2 복잡한 데이터 구조는 `serde-wasm-bindgen`으로

중첩된 구조체나 데이터 포함 `enum`(tagged union)은 `wasm-bindgen`이 직접 노출하지 못합니다. 이때 `serde`와 **`serde-wasm-bindgen`**을 사용하면 JSON 문자열을 거치지 않고 Rust 구조체를 JS 객체(`JsValue`)로 직접 직렬화/역직렬화할 수 있습니다.

```toml
[dependencies]
wasm-bindgen = "0.2"
serde = { version = "1.0", features = ["derive"] }
serde-wasm-bindgen = "0.6"
```

```rust
use serde::{Deserialize, Serialize};
use wasm_bindgen::prelude::*;

#[derive(Serialize, Deserialize)]
pub struct Point {
    pub x: f64,
    pub y: f64,
}

#[derive(Serialize, Deserialize)]
pub struct TransformResult {
    pub points: Vec<Point>,
    pub count: usize,
}

#[wasm_bindgen]
pub fn translate_points(js_points: JsValue, dx: f64, dy: f64) -> Result<JsValue, JsError> {
    let mut points: Vec<Point> = serde_wasm_bindgen::from_value(js_points)
        .map_err(|e| JsError::new(&e.to_string()))?;

    for p in &mut points {
        p.x += dx;
        p.y += dy;
    }

    let result = TransformResult {
        count: points.len(),
        points,
    };

    serde_wasm_bindgen::to_value(&result).map_err(|e| JsError::new(&e.to_string()))
}
```

> [!NOTE]
> 구버전 예제에 자주 보이는 `JsValue::from_serde` / `into_serde`는 JSON 문자열을 경유하는 방식으로 현재 deprecated 상태입니다. 신규 코드에서는 `serde_wasm_bindgen::to_value`와 `from_value`를 사용하세요.

## 5. JS 함수를 Rust로 가져오고 콜백 전달하기

### 5.1 `extern "C"` 블록으로 JS API 임포트

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
extern "C" {
    // console.log 바인딩
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);

    // 예외를 던질 수 있는 JS 함수에는 catch 속성 추가
    #[wasm_bindgen(catch, js_namespace = JSON)]
    fn parse(s: &str) -> Result<JsValue, JsValue>;
}

#[wasm_bindgen]
pub fn debug_log(msg: &str) {
    log(&format!("[Rust] {}", msg));
}
```

### 5.2 일회성 JS 콜백 호출하기 (`js_sys::Function`)

Rust 함수가 호출되는 동안에만 잠깐 JS 콜백을 실행하면 된다면 `js_sys::Function` 참조로 받는 것이 가장 간단하고 누수 위험이 없습니다.

```rust
use js_sys::Function;
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn run_with_progress(total: u32, on_progress: &Function) -> Result<(), JsValue> {
    let this = JsValue::null();
    for i in 1..=total {
        if i % 10 == 0 || i == total {
            on_progress.call1(&this, &JsValue::from(i))?;
        }
    }
    Ok(())
}
```

## 6. TypeScript 정의 커스터마이징

`serde-wasm-bindgen`을 사용하면 `.d.ts` 시그니처가 `any`로 생성됩니다. **`typescript_custom_section`**과 **`ts_type`**을 조합하면 JS/TS 호출 측에 정확한 타입을 제공할 수 있습니다.

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen(typescript_custom_section)]
const TS_TYPES: &'static str = r#"
export interface UserProfile {
  id: number;
  name: string;
  roles: string[];
}
"#;

#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(typescript_type = "UserProfile")]
    pub type UserProfileJs;
}

#[wasm_bindgen]
pub fn process_user(profile: UserProfileJs) -> Result<UserProfileJs, JsError> {
    // serde_wasm_bindgen으로 변환 후 반환
    let val: JsValue = profile.into();
    Ok(val.unchecked_into())
}
```

이렇게 하면 생성된 `.d.ts`에 `export interface UserProfile`과 `export function process_user(profile: UserProfile): UserProfile;`이 자동으로 포함됩니다.

## 요약

- `wasm-bindgen`은 선형 메모리 직렬화와 JS 힙 핸들 테이블을 이용해 Rust 타입과 JS 타입을 매끄럽게 연결합니다.
- 수치형은 레지스터로 직접 전달되지만, `String`, `Vec`, `serde` 객체는 경계 복사 비용이 있으므로 호출 빈도를 적절히 설계해야 합니다.
- `struct`와 `enum`은 `#[wasm_bindgen]`으로 JS 클래스/객체로 노출할 수 있으며, JS 측에서는 사용이 끝난 구조체에 `free()`를 호출해 메모리를 관리합니다.
- 복잡한 중첩 데이터는 `serde-wasm-bindgen`을 사용하고, `.d.ts` 타입 품질을 위해 `typescript_custom_section`을 활용합니다.

## 연습문제

1. `#[wasm_bindgen]`을 사용해 2D 벡터 구조체 `Vec2 { x: f64, y: f64 }`를 정의하고 `length()`, `normalize()`, `add(&self, other: &Vec2) -> Vec2` 메서드를 JS에서 호출해 보세요.
2. `serde-wasm-bindgen`을 이용해 `Vec<String>`에서 중복을 제거하고 정렬된 결과 객체 `{ items: string[], removedCount: number }`를 반환하는 함수를 작성하세요.
3. 위 2번 함수에 `typescript_custom_section`을 적용하여 생성된 `.d.ts` 파일에 인터페이스가 정확히 출력되는지 확인하세요.
4. `js_sys::Function` 콜백을 인자로 받아 1부터 `n`까지 연산 중 진행률(0~100%)을 JS로 보고하는 함수를 구현해 보세요.

---

[◀ 이전: 5장. Rust와 wasm-pack 환경 구축](ch05-Rust와wasm-pack환경구축.md) | [📖 목차](00-목차.md) | [다음: 7장. 웹 API 제어: DOM, Canvas와 web-sys ▶](ch07-웹API제어_DOM_Canvas와web-sys.md)
