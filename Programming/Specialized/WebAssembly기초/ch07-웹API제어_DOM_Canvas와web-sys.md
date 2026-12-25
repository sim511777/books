# 7장. 웹 API 제어: DOM, Canvas와 web-sys

[◀ 이전: 6장. wasm-bindgen과 타입 바인딩](ch06-wasm-bindgen과타입바인딩.md) | [📖 목차](00-목차.md) | [다음: 8장. 비동기 처리와 Promise, Fetch 연동 ▶](ch08-비동기처리와Promise_Fetch연동.md)

---

`js-sys`가 ECMAScript 표준 내장 객체를 다룬다면, **`web-sys`**는 브라우저가 제공하는 Web API(DOM, Events, Canvas 2D, WebGL, Fetch, Storage, Web Workers 등)에 대한 Rust 바인딩을 제공합니다.

이번 장에서는 `web-sys`의 Feature Flag 설계 원리를 이해하고, Rust에서 DOM 요소를 생성·조작하며 이벤트 리스너(`Closure`)를 안전하게 등록하는 방법, 그리고 `Canvas 2D`와 `ImageData` 버퍼 및 `requestAnimationFrame` 루프를 활용한 고성능 렌더링 패턴을 실습합니다.

## 1. `web-sys`와 Feature Flag 설정

Web API는 수백 개의 인터페이스와 수천 개의 메서드로 이루어져 있습니다. 모든 API를 기본으로 포함하면 컴파일 시간과 메타데이터가 지나치게 커지므로, `web-sys`는 **필요한 인터페이스 이름만 `Cargo.toml`의 `features`에 명시적으로 활성화**하도록 설계되어 있습니다.

```toml
[dependencies]
wasm-bindgen = "0.2"
js-sys = "0.3"
web-sys = { version = "0.3", features = [
  "Window",
  "Document",
  "Element",
  "HtmlElement",
  "HtmlButtonElement",
  "HtmlCanvasElement",
  "CanvasRenderingContext2d",
  "ImageData",
  "Event",
  "MouseEvent",
  "console",
] }
```

> [!TIP]
> 컴파일 에러가 "method `get_element_by_id` not found" 또는 "cannot find type `HtmlCanvasElement`"처럼 나면 대부분 해당 타입에 필요한 feature가 `Cargo.toml`에 빠졌기 때문입니다. `web-sys` 공식 문서(docs.rs)에서 각 타입의 필수 `cfg(feature = "...")` 목록을 바로 확인할 수 있습니다.

## 2. DOM 조회, 생성, 스타일 조작

브라우저 전역 객체에 접근하는 출발점은 `web_sys::window()` → `document()`입니다. Rust에서 `Element`를 `HtmlElement`이나 `HtmlCanvasElement` 같은 하위 타입으로 변환할 때는 `wasm_bindgen::JsCast` 트레이트의 `dyn_into()`(소유권 이동) 또는 `dyn_ref()`(참조 변환)를 사용합니다.

```rust
use wasm_bindgen::prelude::*;
use web_sys::{Document, HtmlElement, Window};

fn get_document() -> Result<(Window, Document), JsValue> {
    let window = web_sys::window().ok_or_else(|| JsValue::from_str("window 없음"))?;
    let document = window.document().ok_or_else(|| JsValue::from_str("document 없음"))?;
    Ok((window, document))
}

#[wasm_bindgen]
pub fn mount_greeting_card(target_id: &str, title: &str) -> Result<(), JsValue> {
    let (_window, document) = get_document()?;
    let container = document
        .get_element_by_id(target_id)
        .ok_or_else(|| JsValue::from_str("대상 요소를 찾을 수 없습니다."))?;

    let card: HtmlElement = document.create_element("div")?.dyn_into()?;
    card.set_class_name("wasm-card");
    card.style().set_property("padding", "16px")?;
    card.style().set_property("border", "1px solid #3b82f6")?;
    card.style().set_property("border-radius", "8px")?;

    let heading = document.create_element("h3")?;
    heading.set_text_content(Some(title));

    let desc = document.create_element("p")?;
    desc.set_text_content(Some("이 요소는 Rust(web-sys)에서 직접 생성되었습니다."));

    card.append_child(&heading)?;
    card.append_child(&desc)?;
    container.append_child(&card)?;

    Ok(())
}
```

> [!IMPORTANT]
> `inner_html()` 대신 `set_text_content()`를 사용하면 사용자 입력 문자열에 대한 XSS(Cross-Site Scripting) 취약점을 원천 차단할 수 있습니다.

## 3. 이벤트 리스너와 `Closure` 생명주기

Rust 클로저를 브라우저 이벤트 콜백(`addEventListener`)처럼 장기 유지되는 JS 함수로 넘기려면 **`wasm_bindgen::closure::Closure`**로 감싸야 합니다.

```rust
use std::cell::Cell;
use std::rc::Rc;
use wasm_bindgen::prelude::*;
use wasm_bindgen::JsCast;
use web_sys::{HtmlButtonElement, HtmlElement};

#[wasm_bindgen]
pub fn attach_counter_button(button_id: &str, output_id: &str) -> Result<(), JsValue> {
    let document = web_sys::window()
        .and_then(|w| w.document())
        .ok_or_else(|| JsValue::from_str("DOM 접근 실패"))?;

    let button: HtmlButtonElement = document
        .get_element_by_id(button_id)
        .ok_or_else(|| JsValue::from_str("버튼 없음"))?
        .dyn_into()?;

    let output: HtmlElement = document
        .get_element_by_id(output_id)
        .ok_or_else(|| JsValue::from_str("출력 요소 없음"))?
        .dyn_into()?;

    let count = Rc::new(Cell::new(0u32));
    let count_clone = Rc::clone(&count);

    let on_click = Closure::<dyn FnMut()>::new(move || {
        let next = count_clone.get() + 1;
        count_clone.set(next);
        output.set_text_content(Some(&format!("클릭 횟수: {}", next)));
    });

    button.add_event_listener_with_callback("click", on_click.as_ref().unchecked_ref())?;

    // 주의: 함수 종료 시 Closure가 drop되지 않도록 유지
    // 페이지 전체 생명주기 동안 유지되는 버튼이라면 forget() 사용 가능
    on_click.forget();

    Ok(())
}
```

### 3.1 `forget()`의 함정과 해제 전략

`on_click.forget()`은 Rust가 `Closure` 메모리를 해제하지 않도록 의도적으로 누수(leak)시킵니다. SPA처럼 컴포넌트가 수시로 생성·제거되는 화면에서 `forget()`을 남발하면 메모리 누수가 누적됩니다.

| 상황 | 권장 방식 |
| --- | --- |
| 단 한 번만 실행되는 이벤트 | `Closure::once` / `Closure::once_into_js` |
| 앱 전체 생명주기 동안 고정된 요소 | `closure.forget()` (개수 제한 명확히) |
| 동적으로 마운트/언마운트되는 컴포넌트 | `struct` 필드에 `Closure`를 보관하고 `Drop`에서 `remove_event_listener_with_callback` 호출 |

## 4. `Canvas 2D` 제어와 픽셀 버퍼 조작

WebAssembly가 DOM보다 훨씬 빛나는 영역이 **픽셀 단위 그래픽 처리**입니다. `ImageData`와 `wasm_bindgen::Clamped`를 사용하면 Rust에서 계산한 RGBA 픽셀 버퍼를 한 번에 캔버스에 그릴 수 있습니다.

### 4.1 그라디언트 플라즈마 렌더링 예제

```rust
use wasm_bindgen::prelude::*;
use wasm_bindgen::Clamped;
use web_sys::{CanvasRenderingContext2d, HtmlCanvasElement, ImageData};

#[wasm_bindgen]
pub fn render_pattern(canvas_id: &str, time: f64) -> Result<(), JsValue> {
    let document = web_sys::window()
        .and_then(|w| w.document())
        .ok_or_else(|| JsValue::from_str("document 없음"))?;

    let canvas: HtmlCanvasElement = document
        .get_element_by_id(canvas_id)
        .ok_or_else(|| JsValue::from_str("canvas 없음"))?
        .dyn_into()?;

    let width = canvas.width();
    let height = canvas.height();
    let ctx: CanvasRenderingContext2d = canvas
        .get_context("2d")?
        .ok_or_else(|| JsValue::from_str("2d 컨텍스트 없음"))?
        .dyn_into()?;

    // RGBA 4바이트 * width * height 버퍼 할당
    let mut pixels = vec![0u8; (width * height * 4) as usize];

    for y in 0..height {
        for x in 0..width {
            let idx = ((y * width + x) * 4) as usize;
            let fx = x as f64 / width as f64;
            let fy = y as f64 / height as f64;

            let wave = ((fx * 10.0 + time).sin() + (fy * 10.0 - time).cos()) * 0.5;
            let r = ((wave * 0.5 + 0.5) * 255.0) as u8;
            let g = ((fx * 255.0) as u8).wrapping_add((time * 40.0) as u8);
            let b = (fy * 255.0) as u8;

            pixels[idx] = r;
            pixels[idx + 1] = g;
            pixels[idx + 2] = b;
            pixels[idx + 3] = 255; // Alpha
        }
    }

    let image_data = ImageData::new_with_u8_clamped_array_and_sh(
        Clamped(&pixels),
        width,
        height,
    )?;

    ctx.put_image_data(&image_data, 0.0, 0.0)?;
    Ok(())
}
```

이 패턴은 픽셀 하나마다 `fill_rect()`로 JS 경계를 넘는 대신, **모든 픽셀 연산을 Rust 메모리 내부에서 끝내고 `put_image_data()` 단 한 번으로 전송**합니다. 512×512 해상도 기준으로 호출 횟수가 262,144회에서 1회로 줄어듭니다.

## 5. `requestAnimationFrame` 애니메이션 루프

브라우저의 60fps 주기에 맞춘 애니메이션을 Rust에서 구동하려면 자기 자신을 다시 스케줄링하는 `Rc<RefCell<Option<Closure<dyn FnMut(f64)>>>>` 패턴을 사용합니다.

```rust
use std::cell::RefCell;
use std::rc::Rc;
use wasm_bindgen::prelude::*;
use wasm_bindgen::JsCast;

fn request_animation_frame(f: &Closure<dyn FnMut(f64)>) {
    web_sys::window()
        .expect("window 없음")
        .request_animation_frame(f.as_ref().unchecked_ref())
        .expect("requestAnimationFrame 실패");
}

#[wasm_bindgen]
pub fn start_animation(canvas_id: String) -> Result<(), JsValue> {
    let f = Rc::new(RefCell::new(None::<Closure<dyn FnMut(f64)>>));
    let g = Rc::clone(&f);

    *g.borrow_mut() = Some(Closure::new(move |timestamp_ms: f64| {
        let time_sec = timestamp_ms * 0.001;
        let _ = crate::render_pattern(&canvas_id, time_sec);

        // 다음 프레임 등록
        request_animation_frame(f.borrow().as_ref().unwrap());
    }));

    request_animation_frame(g.borrow().as_ref().unwrap());
    Ok(())
}
```

HTML/JS 측에서는 `<canvas id="screen" width="400" height="300"></canvas>`를 배치하고 초기화 후 `start_animation("screen")`을 한 번만 호출하면 됩니다.

## 6. 실무 아키텍처 모범 사례: WASM과 JS의 역할 분리

`web-sys`가 강력하다고 해서 모든 DOM 조작을 Rust로 옮길 필요는 없습니다.

- **JS / 프런트엔드 프레임워크(React, Vue, Svelte 등)에 맡길 일**: 선언적 UI 레이아웃, 폼 상태, 라우팅, CSS 트랜지션
- **Rust / WASM에 맡길 일**: 대량 데이터 필터링, 이미지/오디오/비디오 픽셀 처리, 물리 시뮬레이션, 암호화/압축, 파싱, 지오메트리 연산

즉, **연산과 버퍼 관리는 WASM에서 수행하고 결과만 배치(batch) 단위로 JS/Canvas에 전달**하는 구조가 성능과 유지보수성 모두에서 최적입니다.

## 요약

- `web-sys`는 컴파일 속도와 바이너리 크기를 위해 필요한 Web API만 `Cargo.toml`의 `features`에 선언해 사용합니다.
- `window()`, `document()`와 `JsCast::dyn_into()`를 통해 타입 안전하게 DOM을 조회·생성·조작할 수 있습니다.
- 장기 이벤트 콜백은 `Closure`로 감싸며, 동적 컴포넌트에서는 `forget()` 남발 대신 `Drop`에서 리스너를 해제하는 구조를 권장합니다.
- `Canvas 2D`에서는 `fill_rect` 반복 호출 대신 `ImageData` + `Clamped<&[u8]>` + `put_image_data()`로 프레임당 경계 호출을 1회로 줄입니다.
- `requestAnimationFrame` 루프는 `Rc<RefCell<Option<Closure<...>>>>` 패턴으로 구현합니다.

## 연습문제

1. `web-sys`로 입력창(`<input>`), 버튼, 결과 `<ul>` 목록을 생성하고, 버튼을 누를 때마다 입력 텍스트를 안전하게(`set_text_content`) 리스트 아이템으로 추가하는 모듈을 작성하세요.
2. 본문의 `render_pattern` 함수를 수정하여, 픽셀 버퍼를 매 프레임 새로 `vec![]` 할당하지 않고 구조체 필드로 재사용하도록 최적화해 보세요.
3. `start_animation`에 일시정지/재개(`toggle_pause`) 기능을 추가하고 `Rc<Cell<bool>>` 플래그로 렌더링 루프를 제어하세요.
4. `Canvas` 위에서 마우스 커서 위치(`MouseEvent::offset_x()`, `offset_y()`)에 따라 패턴의 중심점이 이동하도록 이벤트 리스너를 연결해 보세요.

---

[◀ 이전: 6장. wasm-bindgen과 타입 바인딩](ch06-wasm-bindgen과타입바인딩.md) | [📖 목차](00-목차.md) | [다음: 8장. 비동기 처리와 Promise, Fetch 연동 ▶](ch08-비동기처리와Promise_Fetch연동.md)
