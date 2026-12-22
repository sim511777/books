# 6장. 비동기 커맨드와 상태 관리(State)

📖 [◀ 이전: 5장. 에러 처리와 TypeScript 타입 동기화](ch05-에러처리와타입동기화.md) | [목차](00-목차.md) | [다음: 7장. 양방향 이벤트(emit/listen)와 Channel 스트리밍 ▶](ch07-이벤트와Channel.md)

---

지금까지 작성한 커맨드는 대부분 **동기 함수**였습니다. 하지만 동기 커맨드는 Tauri의 **메인 스레드(UI 스레드)**에서 실행됩니다. 만약 동기 커맨드 안에서 대용량 파일을 읽거나, 네트워크 요청을 보내거나, `std::thread::sleep`을 호출하면 그동안 창 이동·클릭·렌더링이 모두 멈춰 버립니다.

또한 데스크톱 앱은 여러 커맨드 호출 사이에서 공유해야 할 상태가 많습니다. 열린 노트 목록, 데이터베이스 연결 풀, HTTP 클라이언트, 사용자 설정 캐시, 백그라운드 작업 핸들 등이 대표적입니다.

이 장에서는 Tauri v2의 `async` 커맨드가 Tokio 기반 비동기 런타임에서 어떻게 동작하는지 알아보고, `tauri::State<'_, T>`와 동기화 프리미티브(`std::sync::Mutex`, `tokio::sync::Mutex`, `RwLock`)를 조합해 스레드 안전한 앱 상태를 설계하는 방법을 다룹니다.

---

## 1. 동기 커맨드 vs 비동기 커맨드

Tauri v2의 `#[tauri::command]`는 동기 함수와 `async fn`을 모두 지원합니다.

| 구분 | 동기 커맨드 (`fn`) | 비동기 커맨드 (`async fn`) |
| --- | --- | --- |
| 실행 스레드 | 메인 스레드(OS UI 스레드) | 비동기 런타임 스레드 풀(Tokio) |
| 긴 작업 시 UI 반응 | UI가 멈춤(프리즈) | UI가 부드럽게 유지됨 |
| 적합한 작업 | 빠른 메모리 조회, 단순 계산 | 파일 I/O, HTTP 요청, DB 쿼리, 타이머 |
| 반환 타입 | `T` 또는 `Result<T, E>` | `async` 블록이 감싼 `T` 또는 `Result<T, E>` |
| TypeScript 호출 | `await invoke(...)` (동일) | `await invoke(...)` (동일) |

프론트엔드에서 보면 `invoke`는 항상 `Promise`를 반환하므로 호출 코드는 바뀌지 않습니다. 하지만 백엔드에서의 실행 특성은 완전히 다릅니다.

### 1.1 `async` 커맨드 작성과 라이프타임 규칙

`async` 커맨드를 작성할 때 가장 먼저 만나는 컴파일 에러가 **빌린 인자(`&str`)의 라이프타임**입니다.

```rust
// ❌ 컴파일 에러: async 커맨드는 기본적으로 소유권 타입(String 등)을 요구합니다.
#[tauri::command]
async fn greet(name: &str) -> String {
    format!("안녕하세요, {name}님!")
}
```

비동기 함수는 반환하는 `Future`가 호출 스코프보다 오래 살아남을 수 있으므로, 인자는 `String`, `Vec<u8>`, `PathBuf` 같은 **소유 타입**을 써야 합니다.

```rust
use std::time::Duration;

#[tauri::command]
async fn fetch_greeting(name: String) -> Result<String, String> {
    // Tauri v2의 async_runtime은 Tokio 기반입니다.
    tauri::async_runtime::spawn_blocking(|| {
        std::thread::sleep(Duration::from_millis(500));
    })
    .await
    .map_err(|e| e.to_string())?;

    Ok(format!("안녕하세요, {name}님!"))
}
```

### 1.2 CPU 집약 작업과 블로킹 I/O는 `spawn_blocking`으로 분리하기

`async fn` 안에서 `std::thread::sleep`이나 무거운 압축/암호화 연산, 동기식 파일 I/O를 **직접** 호출하면 Tokio의 워커 스레드를 점유해 다른 비동기 작업까지 느려집니다.

- **네트워크 요청 / `tokio::fs` / 비동기 DB**: `async fn` 안에서 바로 `.await` 합니다.
- **CPU 집약 작업 / 동기식 라이브러리(예: `rusqlite`, `std::fs` 대용량 처리)**: `tauri::async_runtime::spawn_blocking`으로 별도 블로킹 스레드 풀에 넘깁니다.

```rust
#[tauri::command]
async fn hash_file(path: String) -> Result<String, String> {
    let result = tauri::async_runtime::spawn_blocking(move || -> Result<String, String> {
        let bytes = std::fs::read(&path).map_err(|e| e.to_string())?;
        // 실제 앱에서는 sha2 같은 크레이트로 해시 계산
        Ok(format!("{} bytes", bytes.len()))
    })
    .await
    .map_err(|e| format!("백그라운드 작업 실패: {e}"))??;

    Ok(result)
}
```

`spawn_blocking`의 반환 타입은 `Result<Result<String, String>, JoinError>`이므로 바깥쪽은 스레드 패닉/취소를, 안쪽은 실제 파일 읽기 오류를 처리합니다.

---

## 2. `tauri::State`로 전역 앱 상태 관리하기

여러 커맨드와 이벤트 핸들러가 공유해야 하는 데이터는 `tauri::Builder::manage(...)`로 등록하고, 커맨드 인자로 `tauri::State<'_, T>`를 주입받습니다.

### 2.1 상태 등록과 주입 기본 예제

`State<'_, T>`는 내부적으로 `Arc`로 관리되므로 여러 스레드에서 동시에 접근됩니다. 따라서 변경 가능한 상태는 반드시 `Mutex`, `RwLock`, 또는 원자적 타입(`AtomicU64`, `AtomicBool`)으로 감싸야 합니다.

```rust
use std::sync::Mutex;
use serde::{Deserialize, Serialize};
use tauri::State;

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct Note {
    pub id: u64,
    pub title: String,
    pub content: String,
}

#[derive(Default)]
pub struct AppState {
    pub notes: Mutex<Vec<Note>>,
    pub next_id: Mutex<u64>,
}

#[tauri::command]
fn add_note(title: String, content: String, state: State<'_, AppState>) -> Result<Note, String> {
    let mut id_guard = state.next_id.lock().map_err(|e| e.to_string())?;
    *id_guard += 1;
    let id = *id_guard;
    drop(id_guard); // 락은 가능한 한 빨리 해제합니다.

    let note = Note { id, title, content };
    let mut notes = state.notes.lock().map_err(|e| e.to_string())?;
    notes.push(note.clone());

    Ok(note)
}

#[tauri::command]
fn list_notes(state: State<'_, AppState>) -> Result<Vec<Note>, String> {
    let notes = state.notes.lock().map_err(|e| e.to_string())?;
    Ok(notes.clone())
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .manage(AppState::default())
        .invoke_handler(tauri::generate_handler![add_note, list_notes])
        .run(tauri::generate_context!())
        .expect("Tauri 앱 실행에 실패했습니다.");
}
```

프론트엔드에서는 `state` 인자를 **전달하지 않습니다.** Tauri가 자동으로 주입하기 때문입니다.

```ts
import { invoke } from "@tauri-apps/api/core";

export interface Note {
  id: number;
  title: string;
  content: string;
}

const created = await invoke<Note>("add_note", {
  title: "Tauri 상태 관리",
  content: "Mutex로 안전하게 공유합니다.",
});
const notes = await invoke<Note[]>("list_notes");
console.log(created.id, notes.length);
```

### 2.2 `setup` 훅에서 동적으로 상태 등록하기

데이터베이스 연결 풀이나 앱 데이터 디렉터리 경로처럼 **`AppHandle`이 있어야 초기화할 수 있는 상태**는 `.manage(...)` 체이닝 대신 `.setup(|app| { ... })` 안에서 `app.manage(...)`를 호출합니다.

```rust
use tauri::Manager;

pub struct AppPaths {
    pub data_dir: std::path::PathBuf,
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            let data_dir = app.path().app_data_dir()?;
            std::fs::create_dir_all(&data_dir)?;
            app.manage(AppPaths { data_dir });
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("Tauri 앱 실행에 실패했습니다.");
}
```

> **참고**: 같은 타입 `T`를 두 번 `manage`하면 두 번째 호출은 무시됩니다. 서로 다른 의미의 상태를 여러 개 관리할 때는 `struct DbPool(...)`, `struct Cache(...)`처럼 **뉴타입(newtype)**이나 의미 있는 구조체로 감싸서 타입이 겹치지 않게 하세요.

---

## 3. `std::sync::Mutex` vs `tokio::sync::Mutex` vs `RwLock`

비동기 커맨드와 `State`를 함께 사용할 때 가장 중요한 설계 결정은 **어떤 락(lock)을 쓸지**입니다.

| 프리미티브 | `.await` 너머 유지 가능 | 읽기 동시성 | 선택 기준 |
| --- | --- | --- | --- |
| `std::sync::Mutex<T>` | 불가 (에러 또는 데드락) | 단일 | 락을 잡은 채 I/O·`.await` 없이 즉시 끝나는 메모리 작업 (가장 빠름) |
| `tokio::sync::Mutex<T>` | 가능 | 단일 | 락을 잡은 상태에서 `.await`(비동기 DB/HTTP 등)를 수행해야 할 때 |
| `std::sync::RwLock<T>` / `tokio::sync::RwLock<T>` | `tokio` 버전만 가능 | 다중 읽기 허용 | 읽기가 매우 빈번하고 쓰기가 드문 설정/캐시 데이터 |
| `AtomicBool` / `AtomicU64` | 해당 없음 | 락 없음 | 카운터, 실행 중 플래그, 취소 신호 |

### 3.1 `std::sync::Mutex`를 `.await` 너머로 들고 있으면 안 되는 이유

```rust
// ❌ 컴파일 에러 (또는 위험한 블로킹): MutexGuard는 Send가 아닙니다.
#[tauri::command]
async fn bad_example(state: State<'_, AppState>) -> Result<(), String> {
    let mut notes = state.notes.lock().map_err(|e| e.to_string())?;
    // 여기서 .await 하면 다른 태스크가 같은 스레드를 사용할 때 데드락 위험!
    // tokio::time::sleep(std::time::Duration::from_secs(1)).await;
    notes.clear();
    Ok(())
}
```

올바른 방법은 **중괄호 스코프 `{ ... }`로 락을 즉시 해제한 뒤 `.await`하는 것**입니다.

```rust
#[tauri::command]
async fn save_notes_to_disk(state: State<'_, AppState>) -> Result<usize, String> {
    // 1. 짧은 시간 동안만 락을 잡고 데이터를 복제합니다.
    let snapshot = {
        let notes = state.notes.lock().map_err(|e| e.to_string())?;
        notes.clone()
    }; // 여기서 std::sync::MutexGuard가 drop됩니다.

    let count = snapshot.len();
    let json = serde_json::to_string_pretty(&snapshot).map_err(|e| e.to_string())?;

    // 2. 락을 놓은 상태에서 비동기 디스크 쓰기를 수행합니다.
    tauri::async_runtime::spawn_blocking(move || {
        std::fs::write("notes-backup.json", json)
    })
    .await
    .map_err(|e| e.to_string())?
    .map_err(|e| e.to_string())?;

    Ok(count)
}
```

### 3.2 `tokio::sync::Mutex`가 필요한 경우

외부 API 토큰 갱신처럼 **"동시에 두 번 실행되면 안 되는 비동기 작업"**은 `tokio::sync::Mutex`로 감쌉니다.

```rust
use tauri::async_runtime::Mutex as AsyncMutex;
use tauri::State;

pub struct SyncState {
    pub last_synced_at: AsyncMutex<Option<i64>>,
}

#[tauri::command]
async fn sync_now(state: State<'_, SyncState>) -> Result<i64, String> {
    let mut last = state.last_synced_at.lock().await;
    // 비동기 네트워크 호출이 직렬화되어 중복 동기화를 막습니다.
    tokio::time::sleep(std::time::Duration::from_millis(200)).await;
    let now = 1_760_000_000;
    *last = Some(now);
    Ok(now)
}
```

> **참고**: `tauri::async_runtime::Mutex`는 Tokio의 `Mutex`를 재내보내기(re-export)한 것이므로, `Cargo.toml`에 `tokio`를 별도로 추가하지 않아도 사용할 수 있습니다.

---

## 4. `AppHandle`과 함께 상태 접근하기

커맨드 외부(예: 시스템 트레이 클릭 핸들러, 메뉴 이벤트, 백그라운드 태스크)에서는 `State<'_, T>`를 인자로 받을 수 없습니다. 이때는 `AppHandle`의 `state::<T>()` 메서드를 사용합니다.

```rust
use tauri::{AppHandle, Manager};

pub fn log_note_count(app: &AppHandle) {
    let state = app.state::<AppState>();
    if let Ok(notes) = state.notes.lock() {
        println!("현재 노트 개수: {}", notes.len());
    }
}
```

`app.state::<T>()`는 해당 타입 `T`가 등록되어 있지 않으면 패닉이 발생합니다. 등록 여부가 확실하지 않다면 `app.try_state::<T>()`로 `Option<State<'_, T>>`를 받아 안전하게 처리하세요.

### 백그라운드 태스크로 상태 넘기기

`tauri::async_runtime::spawn` 블록은 `'static` 라이프타임을 요구하므로 `State<'_, AppState>`를 직접 move할 수 없습니다. 대신 `app.clone()`(`AppHandle`은 저렴하게 복제 가능)을 넘긴 뒤 태스크 내부에서 `handle.state::<AppState>()`로 꺼내 씁니다.

```rust
use tauri::{AppHandle, Manager};

#[tauri::command]
async fn start_background_check(app: AppHandle) -> Result<(), String> {
    tauri::async_runtime::spawn(async move {
        let state = app.state::<AppState>();
        let count = state.notes.lock().map(|g| g.len()).unwrap_or(0);
        println!("백그라운드 점검 완료: 노트 {count}개");
    });
    Ok(())
}
```

---

## 5. `State` + `serde` + 실전 패턴: 설정 저장소

실무에서 자주 쓰는 패턴인 **읽기 위주 설정 캐시(`RwLock`)**를 간략히 구현해 보겠습니다.

```rust
use std::sync::RwLock;
use serde::{Deserialize, Serialize};
use tauri::State;

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct UserSettings {
    pub theme: String,
    pub font_size: u16,
    pub auto_save: bool,
}

impl Default for UserSettings {
    fn default() -> Self {
        Self {
            theme: "system".into(),
            font_size: 14,
            auto_save: true,
        }
    }
}

pub struct SettingsState(pub RwLock<UserSettings>);

#[tauri::command]
fn get_settings(state: State<'_, SettingsState>) -> Result<UserSettings, String> {
    let settings = state.0.read().map_err(|e| e.to_string())?;
    Ok(settings.clone())
}

#[tauri::command]
fn update_settings(
    patch: UserSettings,
    state: State<'_, SettingsState>,
) -> Result<UserSettings, String> {
    if !(10..=32).contains(&patch.font_size) {
        return Err("글꼴 크기는 10~32 사이여야 합니다.".into());
    }
    let mut settings = state.0.write().map_err(|e| e.to_string())?;
    *settings = patch.clone();
    Ok(patch)
}
```

이처럼 상태를 `struct SettingsState(pub RwLock<UserSettings>)`로 분리하면 `AppState` 하나에 모든 필드를 몰아넣는 거대한 God Struct를 피하고, 락 경합(contention)도 줄일 수 있습니다.

---

## 6. 흔한 실수와 데드락 예방법

1. **같은 락을 한 스레드에서 두 번 잡기**: `get_count()` 헬퍼가 `state.notes.lock()`을 잡는 상태에서 이미 락을 잡은 함수가 `get_count()`를 호출하면 즉시 데드락이 발생합니다.
2. **락 두 개를 서로 다른 순서로 잡기**: 커맨드 A는 `next_id -> notes` 순서로, 커맨드 B는 `notes -> next_id` 순서로 잠그면 교착 상태가 됩니다. 가능하면 하나의 구조체로 합치거나 항상 동일한 순서로 잠그세요.
3. **긴 계산 중 락 유지**: 파일 직렬화·압축·네트워크 호출은 반드시 스냅샷을 복제한 뒤 락을 풀고 수행하세요.
4. **포이즈닝(poisoned lock) 무시**: `Mutex::lock()`은 다른 스레드가 락을 잡은 채 패닉하면 `Err`를 반환합니다. `.unwrap()` 대신 `.map_err(|e| e.to_string())?`로 안전하게 에러를 전파하세요.

---

## 요약

- 동기 커맨드는 메인 스레드에서, `async` 커맨드는 Tokio 기반 비동기 런타임에서 실행됩니다.
- `async` 커맨드의 인자는 소유 타입(`String`, `Vec<u8>` 등)을 사용해야 하며, 블로킹 I/O나 무거운 CPU 연산은 `tauri::async_runtime::spawn_blocking`으로 분리합니다.
- 공유 상태는 `Builder::manage` 또는 `setup` 안의 `app.manage`로 등록하고, 커맨드에서는 `State<'_, T>`, 외부에서는 `app.state::<T>()`로 접근합니다.
- 락을 `.await` 너머로 유지하지 않을 때는 `std::sync::Mutex`를 스코프 안에서 짧게 쓰고, `.await` 동안 유지해야 할 때만 `tokio::sync::Mutex`(`tauri::async_runtime::Mutex`)를 사용합니다.
- 읽기 빈도가 높은 데이터는 `RwLock`, 단순 플래그·카운터는 원자적 타입(`Atomic*`)을 선택하고, 락 순서를 일관되게 지켜 데드락을 예방하세요.

---

## 연습문제

1. `std::sync::Mutex<u64>` 대신 `std::sync::atomic::AtomicU64`를 사용해 `increment_counter`와 `get_counter` 커맨드를 구현해 보세요.
2. 동기 커맨드에서 2초짜리 `std::thread::sleep`을 실행했을 때와, `async` 커맨드 + `spawn_blocking`으로 실행했을 때 UI 버튼 클릭 반응이 어떻게 다른지 직접 비교해 보세요.
3. `AppState`의 `notes` 락을 잡은 상태에서 파일을 쓰는 잘못된 코드를, 스냅샷 복제 후 락을 해제하는 안전한 코드로 리팩터링하세요.
4. `setup` 훅에서 `app.path().app_data_dir()`을 읽어 `AppConfig` 상태로 등록하고, 커맨드에서 이를 읽어 `config.json` 경로를 반환하는 코드를 작성하세요.
5. `add_note` 커맨드와 `delete_note` 커맨드가 두 개의 `Mutex`(`notes`, `history`)를 모두 잠글 때 데드락을 방지하기 위한 설계 원칙을 적어 보세요.

---

📖 [◀ 이전: 5장. 에러 처리와 TypeScript 타입 동기화](ch05-에러처리와타입동기화.md) | [목차](00-목차.md) | [다음: 7장. 양방향 이벤트(emit/listen)와 Channel 스트리밍 ▶](ch07-이벤트와Channel.md)
