# 7장. 양방향 이벤트(emit/listen)와 Channel 스트리밍

📖 [◀ 이전: 6장. 비동기 커맨드와 상태 관리(State)](ch06-비동기커맨드와State.md) | [목차](00-목차.md) | [다음: 8장. Tauri v2 보안 모델과 Capabilities 권한 ▶](ch08-보안모델과Capabilities.md)

---

`invoke`는 프론트엔드가 요청하고 Rust가 한 번 응답하는 **요청-응답(Request-Response)** 모델입니다. 하지만 실제 데스크톱 앱에서는 이것만으로 표현하기 어려운 통신 패턴이 많습니다.

- 백그라운드에서 진행 중인 파일 다운로드·인덱싱의 **진행률**을 UI에 실시간으로 표시하기
- 시스템 트레이 메뉴 클릭이나 파일 감시(file watcher) 결과를 **열려 있는 모든 창**에 알리기
- AI 모델의 토큰 스트리밍이나 대용량 로그 출력을 **순서 보장 + 저지연**으로 흘려보내기

Tauri v2는 이러한 상황을 위해 두 가지 강력한 IPC 메커니즘을 제공합니다.

1. **이벤트 시스템 (`emit` / `listen`)**: 여러 창과 백엔드가 느슨하게 연결되어 메시지를 주고받는 발행-구독(Pub/Sub) 방식입니다.
2. **Channel (`tauri::ipc::Channel`)**: 특정 커맨드 호출에 묶여 **순서가 보장되고 오버헤드가 낮은 단방향 스트리밍** 방식입니다.

이 장에서는 두 도구의 차이를 명확히 비교하고, Rust와 TypeScript 양쪽에서 메모리 누수 없이 안전하게 활용하는 패턴을 익힙니다.

---

## 1. `invoke` vs 이벤트(`emit`/`listen`) vs `Channel` 비교

| 항목 | `invoke` | 이벤트 (`emit`/`listen`) | `Channel` |
| --- | --- | --- | --- |
| 통신 방향 | 프론트엔드 → Rust → 프론트엔드 | 양방향 (전체 창 또는 특정 창) | Rust → 호출한 프론트엔드 |
| 응답 횟수 | 1회 | 여러 회 (구독 유지 중) | 여러 회 (커맨드 실행 중) |
| 순서 보장 | 해당 없음 (단일) | 느슨함 (JSON 직렬화 브로드캐스트) | **보장됨** (FIFO 스트림) |
| 성능/오버헤드 | 낮음 | 다수 리스너·빈번한 전송 시 상대적으로 높음 | **매우 낮음** (스트리밍 최적화) |
| 적합한 용도 | CRUD, 단발성 작업 | 앱 전역 알림, 창 간 동기화, 트레이/메뉴 이벤트 | 다운로드 진행률, 로그/토큰 스트리밍 |

핵심 원칙은 간단합니다. **"한 번 호출하고 한 번 받으면 `invoke`, 앱 전체나 여러 창에 알리면 이벤트, 특정 작업의 연속 데이터를 순서대로 받으면 `Channel`"**을 선택합니다.

---

## 2. 이벤트 시스템(`emit` / `listen`) 기본기

Tauri v2에서 Rust 측 이벤트 API는 `tauri::Emitter`와 `tauri::Listener` 트레이트로 제공됩니다. 프론트엔드는 `@tauri-apps/api/event` 모듈을 사용합니다.

### 2.1 전역 이벤트 vs 특정 창(타깃) 이벤트

- **전역 이벤트 (`emit`)**: 앱의 모든 웹뷰 창에 이벤트를 방송(broadcast)합니다.
- **특정 창 이벤트 (`emit_to` / `emitTo`)**: 지정한 창 라벨(예: `"main"`, `"settings"`)에만 보냅니다.

```rust
use serde::Serialize;
use tauri::{AppHandle, Emitter};

#[derive(Debug, Clone, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct NoteChangedPayload {
    pub id: String,
    pub action: String, // "created" | "updated" | "deleted"
}

#[tauri::command]
fn notify_note_changed(app: AppHandle, id: String, action: String) -> Result<(), String> {
    let payload = NoteChangedPayload { id, action };

    // 모든 창에 방송
    app.emit("note://changed", payload)
        .map_err(|e| e.to_string())?;
    Ok(())
}

#[tauri::command]
fn notify_settings_window(app: AppHandle, message: String) -> Result<(), String> {
    // 특정 창("settings")에만 전송
    app.emit_to("settings", "settings://toast", message)
        .map_err(|e| e.to_string())?;
    Ok(())
}
```

> **참고**: 이벤트 이름에는 알파벳, 숫자, `-`, `/`, `:`, `_`만 사용할 수 있습니다. 공백이나 한글은 허용되지 않으므로 `domain://action` 또는 `domain:action` 규칙으로 통일하는 것이 좋습니다.

### 2.2 TypeScript에서 `listen`과 `once`로 수신하고 해제하기

`listen`은 비동기로 **`UnlistenFn`** 함수를 반환합니다. 컴포넌트가 언마운트될 때 반드시 이 함수를 호출해 리스너를 정리해야 **중복 실행과 메모리 누수**를 막을 수 있습니다.

```ts
import { listen, once, type UnlistenFn } from "@tauri-apps/api/event";

export interface NoteChangedPayload {
  id: string;
  action: "created" | "updated" | "deleted";
}

// 1. 계속 수신하기
export async function subscribeNoteChanges(
  onChange: (payload: NoteChangedPayload) => void
): Promise<UnlistenFn> {
  return listen<NoteChangedPayload>("note://changed", (event) => {
    console.log("이벤트 이름:", event.event);
    onChange(event.payload);
  });
}

// 2. 딱 한 번만 수신하기
export async function waitFirstReady(): Promise<void> {
  await once("app://ready", () => {
    console.log("앱 초기화 완료 신호를 받았습니다.");
  });
}
```

React의 `useEffect`에서 사용할 때는 비동기 해제 경쟁 상태(race condition)에 주의해야 합니다.

```ts
import { useEffect } from "react";
import { listen } from "@tauri-apps/api/event";

export function useNoteChangedListener(onReload: () => void) {
  useEffect(() => {
    let active = true;
    let unlisten: (() => void) | undefined;

    listen("note://changed", () => {
      onReload();
    }).then((fn) => {
      if (!active) {
        // listen() Promise가 resolve되기 전에 컴포넌트가 언마운트된 경우 즉시 해제
        fn();
      } else {
        unlisten = fn;
      }
    });

    return () => {
      active = false;
      unlisten?.();
    };
  }, [onReload]);
}
```

이 패턴은 React StrictMode처럼 개발 환경에서 이펙트가 두 번 실행되는 상황에서도 리스너가 중복 등록되지 않게 지켜 줍니다.

### 2.3 Rust에서 프론트엔드 이벤트 수신하기 (`listen` / `once`)

반대로 프론트엔드가 `emit`한 이벤트를 Rust 백엔드가 받을 수도 있습니다.

```ts
import { emit, emitTo } from "@tauri-apps/api/event";

// 전역 발행
await emit("editor://saved", { noteId: "n1", chars: 420 });

// 특정 창에만 발행
await emitTo("preview", "preview://scroll", { ratio: 0.5 });
```

```rust
use serde::Deserialize;
use tauri::Listener;

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
struct EditorSavedPayload {
    note_id: String,
    chars: usize,
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            let id = app.listen("editor://saved", |event| {
                if let Ok(payload) =
                    serde_json::from_str::<EditorSavedPayload>(event.payload())
                {
                    println!("저장됨: {} ({}자)", payload.note_id, payload.chars);
                }
            });

            // 필요하다면 나중에 app.unlisten(id)로 해제할 수 있습니다.
            let _ = id;
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("Tauri 앱 실행에 실패했습니다.");
}
```

> **참고**: 이벤트 페이로드는 `event.payload()`로 JSON 문자열 형태로 전달되므로 `serde_json::from_str`로 직접 역직렬화합니다. 특정 창에서만 이벤트를 받고 싶다면 `webview_window.listen(...)`을 사용하세요.

---

## 3. `Channel`로 순서 보장 스트리밍 구현하기

Tauri v2의 핵심 신기능 중 하나인 **`tauri::ipc::Channel`**은 이벤트보다 빠르고, 순서가 보장되며, 특정 커맨드 호출에만 범위가 한정된 스트리밍 통로입니다.

### 3.1 Rust에서 진행률 이벤트 열거형 설계하기

스트림의 시작, 진행, 완료를 표현하는 태그된 열거형(`enum`)을 정의하면 프론트엔드에서 상태를 깔끔하게 다룰 수 있습니다.

```rust
use serde::Serialize;
use tauri::ipc::Channel;
use std::time::Duration;

#[derive(Debug, Clone, Serialize)]
#[serde(rename_all = "camelCase", tag = "event", content = "data")]
pub enum ExportEvent {
    Started {
        total_items: usize,
    },
    Progress {
        current: usize,
        item_name: String,
    },
    Finished {
        output_path: String,
    },
}

#[tauri::command]
async fn export_notes(
    destination: String,
    on_event: Channel<ExportEvent>,
) -> Result<(), String> {
    let items = vec!["inbox.md", "meeting.md", "roadmap.md", "ideas.md"];
    let total = items.len();

    on_event
        .send(ExportEvent::Started { total_items: total })
        .map_err(|e| e.to_string())?;

    for (index, name) in items.iter().enumerate() {
        tokio::time::sleep(Duration::from_millis(300)).await;
        on_event
            .send(ExportEvent::Progress {
                current: index + 1,
                item_name: (*name).to_string(),
            })
            .map_err(|e| e.to_string())?;
    }

    on_event
        .send(ExportEvent::Finished {
            output_path: destination,
        })
        .map_err(|e| e.to_string())?;

    Ok(())
}
```

`on_event.send(...)`는 내부적으로 프론트엔드의 콜백으로 순서대로 메시지를 전달합니다. Tauri v2의 `Channel`은 이벤트 브로드캐스트처럼 모든 창을 거치지 않으므로, 진행률이 1초에 수십~수백 번 발생해도 가볍습니다.

### 3.2 TypeScript에서 `Channel` 생성하고 연결하기

프론트엔드에서는 `@tauri-apps/api/core`에서 `Channel`을 가져와 `onmessage` 핸들러를 등록한 뒤 커맨드 인자로 넘깁니다.

```ts
import { invoke, Channel } from "@tauri-apps/api/core";

export type ExportEvent =
  | { event: "started"; data: { totalItems: number } }
  | { event: "progress"; data: { current: number; itemName: string } }
  | { event: "finished"; data: { outputPath: string } };

export async function runExport(
  destination: string,
  onUpdate: (msg: string, percent: number) => void
): Promise<void> {
  let total = 1;
  const onEvent = new Channel<ExportEvent>();

  onEvent.onmessage = (message) => {
    switch (message.event) {
      case "started":
        total = Math.max(message.data.totalItems, 1);
        onUpdate(`총 ${total}개 노트 내보내기 시작`, 0);
        break;
      case "progress": {
        const pct = Math.round((message.data.current / total) * 100);
        onUpdate(`처리 중: ${message.data.itemName}`, pct);
        break;
      }
      case "finished":
        onUpdate(`완료: ${message.data.outputPath}`, 100);
        break;
    }
  };

  await invoke("export_notes", { destination, onEvent });
}
```

> **주의**: `serde`의 `#[serde(rename_all = "camelCase")]`는 열거형 변형 이름(`Started`, `Progress`, `Finished`)도 소문자로 시작하는 `"started"`, `"progress"`, `"finished"`로 바꿉니다. TypeScript의 판별 유니온 문자열과 정확히 일치시켜야 합니다.

---

## 4. 백그라운드 스트리밍 + 취소 신호(Cancellation) 패턴

실무에서 긴 스트리밍 작업을 제공할 때는 사용자가 **"취소"** 버튼을 누를 수 있어야 합니다. 6장에서 배운 `State`와 `AtomicBool`을 `Channel`과 조합하면 깔끔한 취소 구조를 만들 수 있습니다.

```rust
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use tauri::ipc::Channel;
use tauri::State;

pub struct ExportCancelFlag(pub Arc<AtomicBool>);

#[tauri::command]
fn cancel_export(flag: State<'_, ExportCancelFlag>) {
    flag.0.store(true, Ordering::SeqCst);
}

#[tauri::command]
async fn export_with_cancel(
    flag: State<'_, ExportCancelFlag>,
    on_event: Channel<ExportEvent>,
) -> Result<bool, String> {
    flag.0.store(false, Ordering::SeqCst);
    let total = 10;

    on_event
        .send(ExportEvent::Started { total_items: total })
        .map_err(|e| e.to_string())?;

    for i in 1..=total {
        if flag.0.load(Ordering::SeqCst) {
            return Ok(false); // 취소됨
        }
        tokio::time::sleep(std::time::Duration::from_millis(250)).await;
        on_event
            .send(ExportEvent::Progress {
                current: i,
                item_name: format!("note-{i}.md"),
            })
            .map_err(|e| e.to_string())?;
    }

    on_event
        .send(ExportEvent::Finished {
            output_path: "backup.zip".into(),
        })
        .map_err(|e| e.to_string())?;
    Ok(true) // 정상 완료
}
```

이처럼 `Channel`은 데이터 흐름(진행률), `invoke`의 반환값은 최종 결과(완료/취소 여부), `State`의 `AtomicBool`은 제어 신호를 담당하게 하면 책임이 매우 명확해집니다.

---

## 5. 바이너리 데이터 전송과 쓰로틀링 팁

스트리밍을 다룰 때 흔히 놓치는 두 가지 성능 포인트입니다.

1. **초당 수천 번 이벤트 금지(Throttling)**: 파일 복사 바이트 수를 매 청크(예: 4KB)마다 보내면 웹뷰가 직렬화와 리렌더링에 파묻힙니다. 마지막 전송 후 최소 50~100ms가 지났거나 진행률이 1% 이상 바뀔 때만 `send()` 하세요.
2. **바이너리 응답은 `tauri::ipc::Response` 활용**: 이미지나 대용량 버퍼를 숫자 배열(`Vec<u8>` JSON)로 보내면 크기가 3~4배 커집니다. 단순 응답으로 바이트를 보낼 때는 `tauri::ipc::Response::new(bytes)`를 반환하면 프론트엔드에서 `ArrayBuffer`로 곧바로 받을 수 있습니다.

```rust
use tauri::ipc::Response;

#[tauri::command]
fn read_binary_preview(path: String) -> Result<Response, String> {
    let bytes = std::fs::read(path).map_err(|e| e.to_string())?;
    Ok(Response::new(bytes))
}
```

```ts
import { invoke } from "@tauri-apps/api/core";

const buffer = await invoke<ArrayBuffer>("read_binary_preview", {
  path: "/tmp/thumb.png",
});
const blob = new Blob([buffer], { type: "image/png" });
const url = URL.createObjectURL(blob);
```

---

## 6. 흔한 실수와 점검 체크리스트

1. **`listen` 해제 누락**: 페이지나 모달을 열고 닫을 때마다 이벤트 핸들러가 누적 실행됩니다. 항상 `unlisten()`을 정리 함수에서 호출하세요.
2. **이벤트 이름 오타**: `"note://changed"`와 `"note:changed"`처럼 한 글자만 달라도 아무 오류 없이 조용히 무시됩니다. 상수 파일(`src/constants/events.ts`)에 이벤트 이름을 모아 두세요.
3. **창 간 동기화에 이벤트가 막히는 경우**: Tauri v2에서는 이벤트 송수신 자체도 보안 권한(Capabilities)의 영향을 받습니다. `core:event:default` 권한이 빠져 있으면 `emit`/`listen`이 거부될 수 있습니다. 다음 장(8장)에서 자세히 다룹니다.
4. **Channel에 `send()` 실패 무시하지 않기**: 프론트엔드 창이 닫히거나 채널이 해제되면 `send()`가 에러를 반환합니다. 백그라운드 루프는 에러 시 즉시 종료하도록 처리하세요.

---

## 요약

- 단일 요청-응답은 `invoke`, 다중 창/전역 알림은 이벤트(`emit`/`listen`), 특정 커맨드의 연속·순서 보장 스트리밍은 `Channel`을 사용합니다.
- Rust는 `Emitter`/`Listener` 트레이트를, TypeScript는 `@tauri-apps/api/event`의 `emit`, `emitTo`, `listen`, `once`를 제공합니다.
- 프론트엔드 `listen()`은 반드시 `UnlistenFn`으로 해제해야 하며, React 같은 UI 프레임워크에서는 비동기 언마운트 경쟁 상태를 고려해야 합니다.
- `tauri::ipc::Channel<T>`와 태그된 `enum`을 조합하면 타입 안전하고 오버헤드가 낮은 진행률/로그/토큰 스트리밍을 구현할 수 있습니다.
- 고빈도 스트림은 50~100ms 간격으로 쓰로틀링하고, 바이너리 단발 응답에는 `tauri::ipc::Response`를 활용하세요.

---

## 연습문제

1. `timer://tick` 이벤트를 1초마다 전역으로 발행하는 백그라운드 태스크를 `setup` 훅에 작성하고, TypeScript에서 수신해 화면에 표시한 뒤 해제하는 코드를 작성하세요.
2. `Channel<LogLine>`을 사용해 가짜 빌드 로그 5줄(`info`, `warn`, `error` 레벨 포함)을 200ms 간격으로 스트리밍하는 `run_fake_build` 커맨드와 TypeScript 호출 코드를 작성하세요.
3. React `useEffect`에서 `listen()`을 호출할 때 `active` 플래그가 왜 필요한지 설명하세요.
4. `Vec<u8>`을 그대로 반환할 때와 `tauri::ipc::Response::new(bytes)`로 반환할 때의 직렬화/성능 차이를 설명하세요.
5. `emit` 대신 `Channel`을 쓰는 것이 더 적합한 실제 앱 기능 3가지를 떠올려 보고, 이유를 한 줄씩 적어 보세요.

---

📖 [◀ 이전: 6장. 비동기 커맨드와 상태 관리(State)](ch06-비동기커맨드와State.md) | [목차](00-목차.md) | [다음: 8장. Tauri v2 보안 모델과 Capabilities 권한 ▶](ch08-보안모델과Capabilities.md)
