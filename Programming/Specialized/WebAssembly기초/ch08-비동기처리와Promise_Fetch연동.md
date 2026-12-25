# 8장. 비동기 처리와 Promise · Fetch 연동

[◀ 이전: 웹 API 제어 — DOM, Canvas와 web-sys](ch07-웹API제어_DOM_Canvas와web-sys.md) | [📖 목차](00-목차.md) | [다음: C++와 Emscripten 툴체인 ▶](ch09-Cpp와Emscripten툴체인.md)

---

브라우저 환경에서 실행되는 WebAssembly 모듈은 JavaScript와 동일한 **단일 메인 스레드와 이벤트 루프** 위에서 동작합니다. 따라서 네트워크 요청(`fetch`), 타이머, 파일 읽기처럼 완료까지 시간이 걸리는 작업을 동기적으로 기다릴 수 없으며, 기다리려 시도하면 브라우저 탭 전체가 멈춰 버립니다.

이 장에서는 Rust의 `async`/`await` 및 `Future` 생태계를 JavaScript의 `Promise`와 매끄럽게 연결하는 `wasm-bindgen-futures` 크레이트의 동작 원리를 살펴보고, `fetch` API를 활용한 REST/JSON 통신, 에러 처리, 타임아웃·취소(`AbortController`), 병렬 요청 패턴까지 실무 수준으로 익힙니다.

---

## 1. 브라우저 이벤트 루프와 Wasm 비동기 모델

WebAssembly 코어 스펙 자체에는 아직 네이티브 `async`/`await`나 코루틴이 내장되어 있지 않습니다(스택 스위칭 제안은 진행 중입니다). 대신 Rust 컴파일러는 `async fn`을 상태 머신(State Machine) 구조체로 변환하며, `wasm-bindgen-futures`가 이 상태 머신의 `poll` 호출을 브라우저의 **마이크로태스크 큐(Microtask Queue)** 에 예약합니다.

```mermaid
sequenceDiagram
    participant JS as JavaScript (호출자)
    participant W as Wasm (Rust Future)
    participant B as Browser Web API (fetch)
    participant MQ as Microtask Queue

    JS->>W: fetch_user_profile(id) 호출
    W->>W: future_to_promise()로 Promise 생성
    W->>B: window.fetch_with_request() 호출
    B-->>W: Pending Promise 반환
    W-->>JS: 래핑된 JS Promise 즉시 반환 (논블로킹)
    Note over JS,W: 메인 스레드는 다른 UI 작업 계속 처리
    B->>MQ: 네트워크 응답 도착 → .then() 콜백 예약
    MQ->>W: JsFuture가 깨어나 Rust Future::poll() 재개
    W->>W: response.json() 대기 및 serde 역직렬화
    W->>JS: 외부 JS Promise를 resolve(Ok) / reject(Err)
```

이 구조 덕분에 JavaScript 쪽에서는 Wasm의 비동기 함수를 일반 `async` 함수처럼 `await`할 수 있고, Rust 쪽에서는 익숙한 `async`/`await` 문법으로 코드를 작성할 수 있습니다.

> [!NOTE]
> 브라우저 메인 스레드에서 실행되는 `wasm32-unknown-unknown` 타깃은 단일 스레드이므로, Tokio의 멀티스레드 런타임(`tokio::main`, `rt-multi-thread`)이나 OS 소켓을 사용하는 `reqwest`의 블로킹 API는 그대로 동작하지 않습니다. 브라우저에서는 반드시 `wasm-bindgen-futures`와 `web-sys`(또는 이를 감싼 `gloo-net`, `reqwest`의 wasm 백엔드)를 사용해야 합니다.

---

## 2. `wasm-bindgen-futures`의 핵심 API

`wasm-bindgen-futures`는 세 가지 핵심 구성 요소를 제공합니다.

| API | 방향 / 역할 | 반환 타입 | 주요 사용 시점 |
| --- | --- | --- | --- |
| `JsFuture` | JS `Promise` → Rust `Future` | `impl Future<Output = Result<JsValue, JsValue>>` | Rust `async` 함수 안에서 `fetch()`, `Response.json()` 등을 `.await`할 때 |
| `future_to_promise` | Rust `Future` → JS `Promise` | `js_sys::Promise` | Rust 비동기 로직의 결과를 JS 호출자에게 `Promise`로 돌려줄 때 |
| `spawn_local` | Rust `Future` 즉시 실행 (fire-and-forget) | `()` | 반환값 없이 버튼 클릭 핸들러 내부 등에서 비동기 작업을 시작할 때 |

### `Cargo.toml` 의존성 설정

비동기 `fetch`와 JSON 역직렬화, 타임아웃 및 취소 기능을 모두 사용하기 위한 `Cargo.toml` 설정입니다.

```toml
[package]
name = "wasm-async-demo"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"
wasm-bindgen-futures = "0.4"
js-sys = "0.3"
serde = { version = "1.0", features = ["derive"] }
serde-wasm-bindgen = "0.6"
futures = "0.3"

[dependencies.web-sys]
version = "0.3"
features = [
  "AbortController",
  "AbortSignal",
  "console",
  "Headers",
  "Request",
  "RequestInit",
  "RequestMode",
  "Response",
  "Window",
]
```

> [!TIP]
> `web-sys`는 필요한 Web API의 feature만 명시적으로 활성화해야 컴파일 시간과 Wasm 바이너리 크기를 크게 줄일 수 있습니다.

---

## 3. `#[wasm_bindgen]`과 `async fn` 직접 노출

최신 `wasm-bindgen`에서는 `#[wasm_bindgen]`이 붙은 `pub async fn`을 직접 export할 수 있습니다. 내부적으로 컴파일러가 `future_to_promise`를 자동 생성하여 JavaScript에서는 `Promise`를 반환하는 함수로 보이게 됩니다.

```rust
use wasm_bindgen::prelude::*;
use wasm_bindgen_futures::JsFuture;
use web_sys::{Request, RequestInit, RequestMode, Response};

#[wasm_bindgen]
pub async fn fetch_text(url: String) -> Result<String, JsValue> {
    let opts = RequestInit::new();
    opts.set_method("GET");
    opts.set_mode(RequestMode::Cors);

    let request = Request::new_with_str_and_init(&url, &opts)?;

    let window = web_sys::window().ok_or_else(|| JsValue::from_str("window 객체를 찾을 수 없습니다"))?;
    let resp_value = JsFuture::from(window.fetch_with_request(&request)).await?;

    // JS Promise가 반환한 Response 객체를 Rust 타입으로 안전하게 캐스팅
    let resp: Response = resp_value.dyn_into()?;
    if !resp.ok() {
        return Err(JsValue::from_str(&format!(
            "HTTP 오류: {} {}",
            resp.status(),
            resp.status_text()
        )));
    }

    let text_value = JsFuture::from(resp.text()?).await?;
    text_value
        .as_string()
        .ok_or_else(|| JsValue::from_str("응답 본문을 문자열로 변환할 수 없습니다"))
}
```

> [!IMPORTANT]
> `fetch()`는 **HTTP 404나 500 응답을 받아도 Promise를 reject하지 않고 resolve**합니다. 따라서 반드시 `resp.ok()`(상태 코드 200~299 여부)를 확인하고 직접 `Err(...)`를 반환해야 합니다.

### `future_to_promise`를 명시적으로 사용하는 경우

리턴 타입을 직접 제어하거나 `Promise` 생성을 커스텀할 때는 `future_to_promise`를 명시적으로 사용합니다.

```rust
use js_sys::Promise;
use wasm_bindgen::prelude::*;
use wasm_bindgen_futures::future_to_promise;

#[wasm_bindgen]
pub fn fetch_text_promise(url: String) -> Promise {
    future_to_promise(async move {
        let body = fetch_text(url).await?;
        Ok(JsValue::from_str(&body))
    })
}
```

---

## 4. JSON 요청 · 응답 처리 (`POST`와 `serde`)

실무에서는 단순 문자열보다 JSON 페이로드를 주고받는 경우가 많습니다. `serde`로 Rust 구조체를 정의하고 `serde-wasm-bindgen`으로 JS 객체와 변환하면 빠르고 안전하게 데이터를 다룰 수 있습니다.

```rust
use serde::{Deserialize, Serialize};
use wasm_bindgen::prelude::*;
use wasm_bindgen_futures::JsFuture;
use web_sys::{Headers, Request, RequestInit, RequestMode, Response};

#[derive(Debug, Serialize, Deserialize)]
pub struct CreatePostRequest {
    pub title: String,
    pub body: String,
    #[serde(rename = "userId")]
    pub user_id: u32,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct PostResponse {
    pub id: u32,
    pub title: String,
    pub body: String,
    #[serde(rename = "userId")]
    pub user_id: u32,
}

#[wasm_bindgen]
pub async fn create_post(title: String, body: String, user_id: u32) -> Result<JsValue, JsValue> {
    let payload = CreatePostRequest {
        title,
        body,
        user_id,
    };

    // JSON 직렬화 (HTTP 바디로 전송할 문자열)
    let json_body = serde_json::to_string(&payload)
        .map_err(|e| JsValue::from_str(&format!("직렬화 실패: {e}")))?;

    let headers = Headers::new()?;
    headers.set("Content-Type", "application/json; charset=UTF-8")?;
    headers.set("Accept", "application/json")?;

    let opts = RequestInit::new();
    opts.set_method("POST");
    opts.set_mode(RequestMode::Cors);
    opts.set_headers(&headers);
    opts.set_body(&JsValue::from_str(&json_body));

    let request = Request::new_with_str_and_init("https://jsonplaceholder.typicode.com/posts", &opts)?;
    let window = web_sys::window().ok_or_else(|| JsValue::from_str("window 없음"))?;
    let resp_value = JsFuture::from(window.fetch_with_request(&request)).await?;
    let resp: Response = resp_value.dyn_into()?;

    if !resp.ok() {
        return Err(JsValue::from_str(&format!("요청 실패: HTTP {}", resp.status())));
    }

    // Response.json() 결과를 Rust 구조체로 검증한 뒤 JsValue로 반환
    let json_js = JsFuture::from(resp.json()?).await?;
    let created: PostResponse = serde_wasm_bindgen::from_value(json_js)
        .map_err(|e| JsValue::from_str(&format!("응답 스키마 오류: {e}")))?;

    // 비즈니스 로직 수행 후 JS 객체로 직렬화하여 반환
    serde_wasm_bindgen::to_value(&created)
        .map_err(|e| JsValue::from_str(&format!("JS 변환 실패: {e}")))
}
```

> [!NOTE]
> 위 예제에서 `serde_json`을 사용하려면 `Cargo.toml`의 `[dependencies]`에 `serde_json = "1.0"`을 추가해야 합니다.

### JavaScript에서의 호출과 예상 출력

```javascript
import init, { create_post } from "./pkg/wasm_async_demo.js";

async function main() {
  await init();

  try {
    const post = await create_post("Wasm 비동기", "Promise 연동 테스트", 7);
    console.log("생성된 게시글:", post);
  } catch (err) {
    console.error("Wasm fetch 에러:", err);
  }
}

main();
```

```text
생성된 게시글: { id: 101, title: "Wasm 비동기", body: "Promise 연동 테스트", userId: 7 }
```

---

## 5. `AbortController`를 활용한 타임아웃 처리

네트워크가 느리거나 서버가 응답하지 않을 때 `fetch`가 영원히 대기하지 않도록 `AbortController`와 브라우저 `setTimeout`을 조합할 수 있습니다.

```rust
use wasm_bindgen::closure::Closure;
use wasm_bindgen::prelude::*;
use wasm_bindgen_futures::JsFuture;
use web_sys::{AbortController, Request, RequestInit, Response};

#[wasm_bindgen]
pub async fn fetch_with_timeout(url: String, timeout_ms: i32) -> Result<String, JsValue> {
    let window = web_sys::window().ok_or_else(|| JsValue::from_str("window 없음"))?;
    let controller = AbortController::new()?;
    let signal = controller.signal();

    let opts = RequestInit::new();
    opts.set_method("GET");
    opts.set_signal(Some(&signal));

    let request = Request::new_with_str_and_init(&url, &opts)?;

    // 타임아웃 시 controller.abort()를 호출하는 클로저 생성
    let controller_for_timer = controller.clone();
    let abort_cb = Closure::once(move || {
        controller_for_timer.abort();
    });

    let timer_id = window.set_timeout_with_callback_and_timeout_and_arguments_0(
        abort_cb.as_ref().unchecked_ref(),
        timeout_ms,
    )?;

    let fetch_result = JsFuture::from(window.fetch_with_request(&request)).await;

    // 요청이 타임아웃 전에 완료되었으면 타이머 해제
    window.clear_timeout_with_handle(timer_id);
    drop(abort_cb);

    let resp_value = fetch_result.map_err(|err| {
        if signal.aborted() {
            JsValue::from_str(&format!("요청 시간 초과 ({timeout_ms}ms)"))
        } else {
            err
        }
    })?;

    let resp: Response = resp_value.dyn_into()?;
    if !resp.ok() {
        return Err(JsValue::from_str(&format!("HTTP {}", resp.status())));
    }

    let text = JsFuture::from(resp.text()?).await?;
    text.as_string()
        .ok_or_else(|| JsValue::from_str("텍스트 변환 실패"))
}
```

이 패턴에서 `drop(abort_cb)`를 `.await` 이후에 실행하는 것이 핵심입니다. `Closure::once`가 `.await` 도중에 해제되면 타임아웃 콜백이 실행될 때 이미 무효화된 함수 포인터를 참조하는 문제가 생깁니다.

---

## 6. 여러 비동기 요청의 병렬 실행

독립적인 API 요청 여러 개를 순차적으로 `.await`하면 전체 지연 시간이 각 요청의 합이 됩니다. `futures::try_join!`을 사용하면 모든 요청을 동시에 발행하여 가장 느린 요청 시간만큼만 대기합니다.

```rust
use futures::try_join;
use js_sys::Array;
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub async fn fetch_two_parallel(url_a: String, url_b: String) -> Result<Array, JsValue> {
    let (res_a, res_b) = try_join!(fetch_text(url_a), fetch_text(url_b))?;

    let results = Array::new();
    results.push(&JsValue::from_str(&res_a));
    results.push(&JsValue::from_str(&res_b));
    Ok(results)
}
```

JavaScript의 `Promise.all([fetchA(), fetchB()])`와 동일한 효과지만, Rust 타입 시스템으로 각 응답의 성공/실패를 함께 검증할 수 있습니다.

---

## 7. 베스트 프랙티스와 흔한 함정

| 함정 | 원인 | 해결 방법 |
| --- | --- | --- |
| `BorrowMutError` 런타임 패닉 | `Rc<RefCell<State>>`의 `borrow_mut()` 가드를 잡은 채 `.await` 경계를 넘음 | `.await` 이전에 짧은 블록 `{ ... }`으로 borrow 가드를 해제한 뒤 대기 |
| HTTP 404/500이 `Ok`로 통과 | 브라우저 `fetch` 스펙상 네트워크 오류만 reject됨 | 응답 수신 직후 반드시 `if !resp.ok()` 체크 |
| `spawn_local` 내부 오류 침묵 | 반환값이 없어 에러가 상위 호출자로 전파되지 않음 | 내부에서 `Result`를 처리하고 `web_sys::console::error_1` 또는 UI 상태 업데이트로 보고 |
| `'static` 생명주기 컴파일 오류 | `future_to_promise` / `spawn_local`은 현재 스택 프레임이 끝난 뒤에도 Future를 폴링함 | 참조(`&str`, `&T`) 대신 소유권(`String`, `Rc<T>`, `clone()`)을 `async move`로 이동 |
| CORS 차단 | 서버 응답 헤더에 `Access-Control-Allow-Origin` 누락 | `RequestMode::Cors`와 서버 CORS 정책을 함께 확인 |

### `RefCell` 가드와 `.await` 안전 패턴

```rust
use std::cell::RefCell;
use std::rc::Rc;

async fn update_safely(state: Rc<RefCell<Vec<String>>>, url: String) -> Result<(), JsValue> {
    // 1. await 전: 짧은 스코프에서 상태를 읽고 즉시 borrow 해제
    let previous_len = { state.borrow().len() };

    // 2. 어떤 borrow 가드도 보유하지 않은 상태에서 await
    let body = fetch_text(url).await?;

    // 3. await 후: 다시 짧게 가변 대여하여 갱신
    state.borrow_mut().push(format!("#{previous_len}: {} bytes", body.len()));
    Ok(())
}
```

> [!WARNING]
> `spawn_local` 내부에서 패닉이 발생하면 콘솔에 `RuntimeError: unreachable`가 출력되며 해당 태스크가 중단됩니다. 개발 환경에서는 `console_error_panic_hook`을 연동하여 정확한 Rust 스택 트레이스를 확인하세요.

---

## 요약

- 브라우저 Wasm은 단일 이벤트 루프 위에서 실행되므로, I/O 작업은 반드시 논블로킹 비동기 방식으로 처리해야 합니다.
- `wasm-bindgen-futures`는 `JsFuture`(JS→Rust), `future_to_promise`(Rust→JS), `spawn_local`(백그라운드 실행)을 통해 Rust `Future`와 JS `Promise`를 연결합니다.
- `fetch`는 HTTP 에러를 reject하지 않으므로 `resp.ok()` 확인이 필수입니다.
- `AbortController`와 `setTimeout`으로 타임아웃을 구현하고, `futures::try_join!`으로 독립 요청을 병렬화할 수 있습니다.
- `Rc<RefCell<T>>`를 사용할 때는 `.await` 경계를 넘어 borrow 가드를 유지하지 않도록 주의해야 합니다.

---

## 연습문제

1. `fetch_text` 함수를 수정하여 응답 헤더의 `Content-Type`과 본문 길이(`bytes`)를 담은 JSON 객체를 반환하는 `fetch_metadata(url: String)` 함수를 작성하세요.
2. `fetch_with_timeout`에 최대 `max_retries: u32` 재시도 로직을 추가하세요. 네트워크 오류나 5xx 응답일 때만 재시도하고, 4xx 응답은 즉시 실패로 반환하도록 구현하세요.
3. 버튼 클릭 시 `spawn_local`을 사용해 API 데이터를 가져오고 로딩 중 / 성공 / 실패 상태를 DOM 요소에 반영하는 간단한 예제를 작성하세요.
4. `fetch_two_parallel`을 일반화하여 `Vec<String>` URL 목록을 받아 `futures::future::join_all`로 병렬 요청하고, 각 요청의 성공·실패 결과를 모두 수집해 반환하는 함수를 설계하세요.

---

[◀ 이전: 웹 API 제어 — DOM, Canvas와 web-sys](ch07-웹API제어_DOM_Canvas와web-sys.md) | [📖 목차](00-목차.md) | [다음: C++와 Emscripten 툴체인 ▶](ch09-Cpp와Emscripten툴체인.md)
