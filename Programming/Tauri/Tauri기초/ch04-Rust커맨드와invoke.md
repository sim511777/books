# 4장. Rust 커맨드(#[tauri::command])와 invoke

📖 [◀ 이전: 3장. 프로젝트 구조와 tauri.conf.json](ch03-프로젝트구조와설정.md) | [목차](00-목차.md) | [다음: 5장. 에러 처리와 TypeScript 타입 동기화 ▶](ch05-에러처리와타입동기화.md)

---

Tauri 앱에서 화면을 그리는 **웹 프론트엔드(TypeScript)**와 OS 자원을 다루는 **네이티브 백엔드(Rust)**는 서로 다른 실행 환경에 놓여 있습니다. 프론트엔드가 직접 로컬 파일을 읽거나, 시스템 정보를 조회하거나, 무거운 CPU 연산을 Rust에 맡기려면 두 세계를 안전하게 연결하는 통로가 필요합니다.

Tauri에서는 이 통신 방식을 **IPC(Inter-Process Communication)**라고 부르며, 그중 가장 핵심적인 패턴이 바로 프론트엔드에서 `invoke()`로 Rust의 **`#[tauri::command]`** 함수를 호출하는 요청–응답(Request–Response) 모델입니다.

이 장에서는 IPC 브리지의 동작 원리를 이해하고, 커맨드 등록·모듈 분리·인자 이름 규칙·구조체 직렬화(`serde`)·컨텍스트 객체 주입·바이너리 응답까지 실무에 꼭 필요한 모든 내용을 다룹니다.

---

## 4.1 Tauri IPC 브리지의 동작 원리

프론트엔드(WebView)의 JavaScript 코드는 보안상 OS의 파일 시스템이나 네이티브 메모리에 직접 접근할 수 없습니다. 대신 Tauri가 제공하는 IPC 브리지를 통해 Rust 코어에 "이 함수를 이 인자로 실행해 달라"고 요청합니다.

![Tauri IPC 브리지 흐름](images/ch04-tauri-ipc.svg)

한 번의 `invoke()` 호출은 내부적으로 다음 단계를 거칩니다.

1. **요청 생성(TypeScript)**: `@tauri-apps/api/core`의 `invoke("커맨드명", { 인자 })`를 호출하고 `Promise`를 반환받습니다.
2. **직렬화 및 전송**: 인자 객체가 JSON(또는 원시 바이너리)으로 직렬화되어 WRY가 연결한 IPC 브리지를 통해 Rust 코어로 전달됩니다.
3. **라우팅 및 역직렬화**: Rust 코어의 커맨드 디스패처가 `generate_handler![]`에 등록된 함수를 찾아, 전달된 JSON 값을 Rust 매개변수 타입으로 역직렬화합니다(`serde`).
4. **커맨드 실행(Rust)**: 해당 `#[tauri::command]` 함수가 실행됩니다. 동기 함수일 수도 있고 `async` 비동기 함수일 수도 있습니다(6장 참고).
5. **결과 반환 및 `Promise` 완료**:
   - 반환값이 `T` 또는 `Ok(T)`이면 JSON으로 직렬화되어 프론트엔드의 `Promise`가 **resolve**됩니다.
   - 반환값이 `Err(E)`이면 에러 값이 직렬화되어 프론트엔드의 `Promise`가 **reject**됩니다.

> **참고**: 모든 IPC 호출은 네트워크 HTTP 서버를 따로 띄우지 않고 OS WebView가 제공하는 네이티브 메시지 채널과 커스텀 프로토콜을 통해 이루어지므로 지연 시간이 매우 짧습니다.

---

## 4.2 커맨드 정의와 등록의 기본

Rust 함수를 프론트엔드에서 호출할 수 있게 만들려면 두 가지 작업이 필요합니다.

1. 함수 위에 **`#[tauri::command]`** 매크로를 붙입니다.
2. `tauri::Builder`의 **`.invoke_handler(tauri::generate_handler![...])`**에 함수 이름을 등록합니다.

```rust
// src-tauri/src/lib.rs
#[tauri::command]
fn greet(name: &str) -> String {
    format!("안녕하세요, {name}님!")
}

#[tauri::command]
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![greet, add])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

프론트엔드(TypeScript)에서는 제네릭으로 반환 타입을 명시해 호출합니다.

```ts
// src/main.ts
import { invoke } from "@tauri-apps/api/core";

async function runExamples() {
  const message = await invoke<string>("greet", { name: "지민" });
  console.log(message); // "안녕하세요, 지민님!"

  const sum = await invoke<number>("add", { a: 12, b: 30 });
  console.log(sum); // 42
}
```

> **주의 — `invoke_handler`는 한 번만 호출해야 합니다!**
>
> 다음과 같이 `.invoke_handler(...)`를 두 번 체이닝하면, 두 번째 호출이 첫 번째 핸들러를 **덮어써 버립니다**.
>
> ```rust
> // 잘못된 예: greet 커맨드가 사라집니다!
> tauri::Builder::default()
>     .invoke_handler(tauri::generate_handler![greet])
>     .invoke_handler(tauri::generate_handler![add])
> ```
>
> 반드시 하나의 `tauri::generate_handler![greet, add]` 안에 모든 커맨드를 쉼표로 나열하세요.

---

## 4.3 커맨드를 모듈로 깔끔하게 분리하기

앱이 커지면 모든 커맨드를 `src-tauri/src/lib.rs` 한 파일에 몰아넣기 어렵습니다. 기능별 모듈(예: `commands/math.rs`, `commands/notes.rs`)로 분리해 두면 유지보수가 훨씬 편해집니다.

```text
src-tauri/src/
├── main.rs
├── lib.rs
└── commands/
    ├── mod.rs
    └── text.rs
```

```rust
// src-tauri/src/commands/text.rs
#[tauri::command]
pub fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

#[tauri::command]
pub fn to_slug(title: &str) -> String {
    title
        .trim()
        .to_lowercase()
        .split_whitespace()
        .collect::<Vec<_>>()
        .join("-")
}
```

```rust
// src-tauri/src/commands/mod.rs
pub mod text;
```

```rust
// src-tauri/src/lib.rs
mod commands;

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![
            commands::text::word_count,
            commands::text::to_slug,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

모듈로 분리할 때 주의할 점은 함수 앞에 **`pub`**를 붙여야 하고, `generate_handler![]` 안에도 전체 경로(`commands::text::word_count`)를 적어야 한다는 것입니다. 프론트엔드에서 호출할 때는 모듈 경로가 아닌 **함수 이름만** 사용합니다.

```ts
const count = await invoke<number>("word_count", { text: "Hello Tauri v2" });
// 3
```

> **팁**: 서로 다른 모듈에 같은 이름의 커맨드(예: `notes::save`와 `settings::save`)를 두면 이름이 충돌합니다. 동사+명사 조합(`save_note`, `save_settings`)으로 고유한 이름을 짓는 것이 관례입니다.

---

## 4.4 인자 이름 규칙: `camelCase` vs `snake_case`

JavaScript/TypeScript에서는 `camelCase`를, Rust에서는 `snake_case`를 표준 명명 규칙으로 사용합니다. Tauri v2는 이 차이를 자연스럽게 흡수하기 위해 **기본적으로 프론트엔드의 `camelCase` 키를 Rust의 `snake_case` 매개변수로 자동 변환**합니다.

```rust
#[tauri::command]
fn create_greeting(first_name: &str, include_time: bool) -> String {
    if include_time {
        format!("안녕하세요, {first_name}님! 좋은 하루입니다.")
    } else {
        format!("안녕하세요, {first_name}님!")
    }
}
```

```ts
// TypeScript에서는 자연스럽게 camelCase로 전달합니다.
const res = await invoke<string>("create_greeting", {
  firstName: "민수",
  includeTime: true,
});
```

만약 어떤 이유로 프론트엔드에서도 `snake_case`를 그대로 써야 한다면(예: 기존 외부 API 규격과 맞출 때), 커맨드 속성에 `rename_all = "snake_case"`를 지정할 수 있습니다.

```rust
#[tauri::command(rename_all = "snake_case")]
fn fetch_user(user_id: u64) -> String {
    format!("user-{user_id}")
}
```

```ts
// 이제 snake_case로 보내야 합니다.
await invoke<string>("fetch_user", { user_id: 7 });
```

### 선택적(Optional) 인자 다루기

Rust 매개변수를 `Option<T>`로 선언하면 프론트엔드에서 해당 키를 생략하거나 `undefined`/`null`로 보낼 수 있습니다.

```rust
#[tauri::command]
fn format_price(amount: u64, currency: Option<String>) -> String {
    let unit = currency.unwrap_or_else(|| "KRW".to_string());
    format!("{amount} {unit}")
}
```

```ts
await invoke<string>("format_price", { amount: 15000 });
// "15000 KRW"

await invoke<string>("format_price", { amount: 12, currency: "USD" });
// "12 USD"
```

---

## 4.5 구조체·열거형 주고받기 (`serde`)

실무에서는 문자열이나 숫자 하나만 주고받는 일보다, 여러 필드를 담은 객체(구조체)와 상태(열거형)를 주고받는 일이 훨씬 많습니다. `serde`의 `Serialize`, `Deserialize` 매크로를 붙이면 복잡한 타입도 그대로 IPC를 통과할 수 있습니다.

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct NewTaskInput {
    pub title: String,
    pub priority: Priority,
    pub tags: Vec<String>,
}

#[derive(Debug, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Priority {
    Low,
    Medium,
    High,
}

#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct TaskSummary {
    pub id: String,
    pub display_title: String,
    pub is_urgent: bool,
    pub tag_count: usize,
}

#[tauri::command]
pub fn preview_task(input: NewTaskInput) -> TaskSummary {
    let is_urgent = matches!(input.priority, Priority::High);
    TaskSummary {
        id: "task-001".to_string(),
        display_title: format!("[{}]", input.title.trim()),
        is_urgent,
        tag_count: input.tags.len(),
    }
}
```

> **주의**: `#[tauri::command]`는 **함수 매개변수 이름**은 자동으로 `camelCase` ↔ `snake_case` 변환하지만, **구조체 내부 필드 이름**은 자동으로 변환하지 않습니다. 구조체에도 `#[serde(rename_all = "camelCase")]`를 반드시 붙여야 TypeScript 객체와 필드명이 일관되게 맞습니다.

이제 TypeScript에서 대응되는 인터페이스를 정의하고 호출해 봅시다.

```ts
import { invoke } from "@tauri-apps/api/core";

type Priority = "low" | "medium" | "high";

interface NewTaskInput {
  title: string;
  priority: Priority;
  tags: string[];
}

interface TaskSummary {
  id: string;
  displayTitle: string;
  isUrgent: boolean;
  tagCount: number;
}

const summary = await invoke<TaskSummary>("preview_task", {
  input: {
    title: "  Tauri IPC 정리  ",
    priority: "high",
    tags: ["tauri", "rust", "docs"],
  } satisfies NewTaskInput,
});

console.log(summary);
// { id: "task-001", displayTitle: "[Tauri IPC 정리]", isUrgent: true, tagCount: 3 }
```

주의해서 볼 부분은 `invoke`의 두 번째 인자입니다. Rust 함수 시그니처가 `fn preview_task(input: NewTaskInput)`이므로, TypeScript에서는 `{ input: { ... } }`처럼 매개변수 이름(`input`)으로 한 번 감싸서 전달해야 합니다.

---

## 4.6 실패 가능한 커맨드: `Result<T, E>` 미리 보기

입력값이 잘못되거나 파일이 없을 때는 커맨드가 실패를 표현해야 합니다. Rust 커맨드가 `Result<T, E>`를 반환하면, `E`가 `serde::Serialize`를 구현하는 한 Tauri가 이를 자동으로 TypeScript `Promise`의 **resolve / reject**로 변환합니다.

```rust
#[tauri::command]
pub fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        return Err("0으로 나눌 수 없습니다.".to_string());
    }
    Ok(a / b)
}
```

```ts
try {
  const result = await invoke<number>("divide", { a: 10, b: 0 });
  console.log("결과:", result);
} catch (err) {
  console.error("커맨드 실패:", err); // "0으로 나눌 수 없습니다."
}
```

실무에서 `String` 대신 구조화된 에러 열거형(`thiserror` 활용)과 TypeScript 타입 자동 동기화(`specta`/`ts-rs`)를 적용하는 방법은 **5장. 에러 처리와 TypeScript 타입 동기화**에서 본격적으로 다룹니다.

---

## 4.7 Tauri가 자동 주입하는 특수 매개변수

`#[tauri::command]` 함수에는 프론트엔드에서 넘기지 않아도 **Tauri 런타임이 자동으로 채워 주는 특수 매개변수**들이 있습니다.

| 매개변수 타입 | 역할 |
| --- | --- |
| `tauri::AppHandle` | 앱 전체 핸들(창 조회, 이벤트 발송, 앱 종료, 경로 조회 등) |
| `tauri::WebviewWindow` | 이 커맨드를 호출한 창(웹뷰) 인스턴스(제목 변경, 크기 제어 등) |
| `tauri::State<'_, T>` | `.manage()`로 등록한 전역 공유 상태(6장 상세) |
| `tauri::ipc::Channel<T>` | 스트리밍 전송 채널(7장 상세) |

아래 예제는 프론트엔드에서 인자를 하나도 넘기지 않아도, 호출한 창의 제목을 Rust에서 읽고 변경합니다.

```rust
use tauri::{AppHandle, WebviewWindow};

#[tauri::command]
fn get_app_metadata(app: AppHandle, window: WebviewWindow) -> String {
    let name = app.package_info().name.clone();
    let version = app.package_info().version.to_string();
    let label = window.label();
    format!("{name} v{version} (window: {label})")
}
```

```ts
// app, window는 TypeScript에서 전달하지 않습니다!
const meta = await invoke<string>("get_app_metadata");
console.log(meta); // "my-tauri-app v0.1.0 (window: main)"
```

> **참고**: 특수 매개변수는 보통 커맨드 함수의 앞쪽이나 뒤쪽에 자유롭게 배치할 수 있지만, 코드 가독성을 위해 **`State` → `AppHandle`/`WebviewWindow` → 일반 프론트엔드 인자** 순서로 통일하면 팀 전체가 읽기 쉬워집니다.

---

## 4.8 대용량 데이터와 바이너리 응답 (`tauri::ipc::Response`)

이미지 썸네일, PDF 바이트, 압축 파일처럼 큰 바이너리 데이터를 JSON 숫자 배열(`Vec<u8>`)로 직렬화하면 크기가 3~4배로 부풀고 직렬화 비용도 커집니다. 이런 경우 Rust에서 **`tauri::ipc::Response`**를 반환하면 JSON 변환 없이 **원시 바이트(`ArrayBuffer`)**를 훨씬 빠르게 보낼 수 있습니다.

```rust
use tauri::ipc::Response;

#[tauri::command]
fn generate_sample_bytes() -> Response {
    let data: Vec<u8> = vec![0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A];
    Response::new(data)
}
```

```ts
const buffer = await invoke<ArrayBuffer>("generate_sample_bytes");
const bytes = new Uint8Array(buffer);
console.log(bytes.length, bytes[0].toString(16)); // 8 "89"
```

---

## 4.9 자주 만나는 IPC 오류와 체크리스트

| 증상 / 오류 | 가장 흔한 원인 | 해결 방법 |
| --- | --- | --- |
| `Command xxx not found` | `generate_handler![]` 등록 누락 또는 `invoke_handler` 중복 호출 | 단일 `generate_handler![]` 목록에 모든 커맨드 포함 |
| `invalid args 'first_name' for command ...` | TS에서 `snake_case`로 보냄(또는 `rename_all` 설정 불일치) | TS는 기본 `camelCase` 사용, 필요 시 `rename_all` 명시 |
| `the trait Serialize is not implemented for ...` | 반환 타입 또는 `Result`의 에러 타입에 `Serialize` 누락 | 구조체·열거형에 `#[derive(Serialize)]` 추가 |
| `missing field 'title'` | Rust에서 `input: NewTaskInput`을 받는데 TS에서 평탄화해 보냄 | `{ input: { title: ... } }`처럼 매개변수 이름으로 감싸기 |
| 반환값이 `undefined`로 보임 | Rust 반환 타입이 `()`인데 TS에서 값을 기대함 | Rust에서 값을 반환하거나 TS 반환 타입을 `void`로 지정 |

---

## 요약

- Tauri의 IPC는 **TypeScript `invoke()` → 직렬화 → IPC 브리지 → Rust `#[tauri::command]` → 역직렬화/실행 → `Promise` resolve/reject** 흐름으로 동작합니다.
- 커맨드는 `#[tauri::command]`로 선언하고 단일 `tauri::generate_handler![...]` 호출에 모두 등록해야 합니다(`.invoke_handler()`를 여러 번 부르면 덮어씌워집니다).
- 커맨드가 늘어나면 `src-tauri/src/commands/`처럼 모듈로 분리하고 `pub fn`으로 공개해 등록합니다.
- 함수 매개변수 이름은 **TS `camelCase` ↔ Rust `snake_case`**로 자동 변환되며, 구조체 필드는 `#[serde(rename_all = "camelCase")]`로 맞춰 줍니다.
- `AppHandle`, `WebviewWindow`, `State`, `Channel` 같은 특수 매개변수는 프론트엔드에서 넘기지 않아도 Tauri가 자동으로 주입합니다.
- 대용량 바이너리는 JSON 대신 `tauri::ipc::Response`를 사용하면 `ArrayBuffer`로 효율적으로 전송할 수 있습니다.

---

## 연습문제

1. `#[tauri::command]`에서 `tauri::Builder::default().invoke_handler(...)`를 두 번 호출하면 어떤 문제가 발생하는지 설명해 보세요.
2. `src-tauri/src/commands/convert.rs` 모듈을 만들고, 섭씨 온도를 받아 화씨로 변환하는 `celsius_to_fahrenheit(celsius: f64) -> f64` 커맨드를 구현해 TypeScript에서 호출해 보세요.
3. `BookInfo` 구조체(`title: String`, `page_count: u32`, `is_read: bool`)를 입력받아 독서 예상 시간을 계산하는 `estimate_reading_minutes` 커맨드를 작성하고, `#[serde(rename_all = "camelCase")]`를 적용해 보세요.
4. `Option<String>` 인자를 하나 받는 커맨드를 만들어, TypeScript에서 해당 인자를 **생략했을 때**와 **값을 전달했을 때**의 결과를 비교해 보세요.
5. `generate_sample_bytes` 예제처럼 `tauri::ipc::Response`를 사용해 임의의 바이트 배열을 반환하고, TypeScript에서 `Uint8Array`로 읽어 모든 바이트 값을 콘솔에 출력해 보세요.

---

📖 [◀ 이전: 3장. 프로젝트 구조와 tauri.conf.json](ch03-프로젝트구조와설정.md) | [목차](00-목차.md) | [다음: 5장. 에러 처리와 TypeScript 타입 동기화 ▶](ch05-에러처리와타입동기화.md)
