# 6장. IPC 통신 패턴 완벽 가이드

📖 [◀ 이전: 5장. Preload 스크립트와 contextBridge](ch05-Preload스크립트와contextBridge.md) | [목차](00-목차.md) | [다음: 7장. Electron 보안 체크리스트 ▶](ch07-Electron보안체크리스트.md)

---

5장에서 Preload 스크립트와 `contextBridge`로 안전한 경계를 세웠습니다. 이제 그 경계 너머로 실제 메시지를 주고받는 **IPC(Inter-Process Communication)** 패턴을 깊이 있게 다룰 차례입니다.

Electron 앱에서 Main 프로세스와 Renderer 프로세스는 서로 다른 메모리 공간에서 실행되므로, 변수나 객체를 직접 공유할 수 없습니다. 대신 **채널(channel)** 이름을 기준으로 직렬화된 메시지를 주고받습니다. 이 장에서는 실무에서 사용하는 세 가지 핵심 IPC 패턴(양방향 요청-응답, 단방향 전송, Main → Renderer 푸시)과 에러 처리, 구독 해제, 구조화된 핸들러 등록 방법까지 완벽하게 익힙니다.

## 6.1 Electron IPC 패턴 한눈에 비교하기

Electron은 여러 가지 IPC API를 제공하지만, 현대 Electron(v30+)에서는 상황에 맞게 세 가지 패턴을 주로 사용합니다.

| 패턴 | Renderer / Preload | Main | 방향 | 권장 용도 |
| --- | --- | --- | --- | --- |
| 요청-응답 (비동기) | `ipcRenderer.invoke` | `ipcMain.handle` | Renderer ↔ Main | 파일 열기·저장, 설정 조회, DB 쿼리 등 **결과나 에러가 필요한 작업** (기본 선택) |
| 단방향 전송 (Fire-and-forget) | `ipcRenderer.send` | `ipcMain.on` | Renderer → Main | 창 닫기/최소화 요청, 로그 기록 등 **응답을 기다리지 않는 알림** |
| 푸시 알림 | `ipcRenderer.on` | `win.webContents.send` | Main → Renderer | 메뉴 클릭, 테마 변경, 다운로드 진행률, 자동 업데이트 알림 |
| 동기 전송 (비권장) | `ipcRenderer.sendSync` | `ipcMain.on` (`event.returnValue`) | Renderer ↔ Main | **실무에서 사용 지양** — 응답 전까지 Renderer UI 전체가 멈춤 |

> **참고**: 예전 튜토리얼에서는 `ipcRenderer.send`로 요청을 보내고 `ipcMain.on`에서 `event.reply`로 응답하는 방식을 많이 썼습니다. Electron 7부터 `invoke`/`handle`이 도입된 이후에는 코드가 훨씬 간결하고 `Promise` 기반 에러 전파가 명확하므로, 요청-응답에는 항상 `invoke`/`handle`을 사용하세요.

## 6.2 패턴 1: 양방향 요청-응답 (`invoke` / `handle`)

가장 많이 쓰이는 패턴은 **양방향 비동기 요청-응답**입니다. HTTP API를 호출하듯 Renderer에서 `await`로 호출하면 Main 프로세스의 핸들러가 실행되어 결과(또는 에러)를 `Promise`로 돌려줍니다.

![Electron 안전한 IPC 요청-응답 흐름](images/ch06-ipc-flow.svg)

위 그림처럼 `window.api.openFile()`을 호출하면 메시지는 다음 단계를 거칩니다.

1. **Renderer (UI)**가 `await window.api.openFile()`을 호출합니다.
2. **Preload**가 `ipcRenderer.invoke('file:open')`으로 Main에 요청을 보냅니다.
3. **Main Process**의 `ipcMain.handle('file:open', ...)`가 발신자와 인자를 검증한 뒤 작업을 수행하고 값을 반환합니다.
4. 반환값(또는 거부된 `Error`)이 Preload를 거쳐 Renderer의 `Promise`로 전달됩니다.

### 실전 예제: 파일 열기 및 저장 핸들러

먼저 공유 채널과 타입을 `src/shared/ipc.ts`에 정의합니다.

```ts
// src/shared/ipc.ts
export interface OpenFileResult {
  filePath: string
  content: string
}

export interface SaveFileInput {
  filePath: string
  content: string
}

export interface SaveFileResult {
  bytesWritten: number
  savedAt: number
}

export const IPC_CHANNELS = {
  FILE_OPEN: 'file:open',
  FILE_SAVE: 'file:save',
  WINDOW_CONTROL: 'window:control',
  PROGRESS_UPDATE: 'task:progress'
} as const
```

Main 프로세스에서는 `ipcMain.handle()`로 핸들러를 등록합니다. 핸들러가 `async` 함수이면 반환값은 자동으로 `Promise`로 감싸집니다.

```ts
// src/main/ipc/fileHandlers.ts
import { BrowserWindow, dialog, ipcMain } from 'electron'
import { readFile, writeFile } from 'node:fs/promises'
import { IPC_CHANNELS, type OpenFileResult, type SaveFileInput, type SaveFileResult } from '../../shared/ipc'

export function registerFileHandlers(): void {
  ipcMain.handle(IPC_CHANNELS.FILE_OPEN, async (event): Promise<OpenFileResult | null> => {
    const win = BrowserWindow.fromWebContents(event.sender)
    if (!win) {
      throw new Error('유효하지 않은 창에서 요청이 들어왔습니다.')
    }

    const result = await dialog.showOpenDialog(win, {
      properties: ['openFile'],
      filters: [{ name: 'Markdown / Text', extensions: ['md', 'txt'] }]
    })

    if (result.canceled || result.filePaths.length === 0) {
      return null
    }

    const filePath = result.filePaths[0]
    const content = await readFile(filePath, 'utf-8')
    return { filePath, content }
  })

  ipcMain.handle(
    IPC_CHANNELS.FILE_SAVE,
    async (_event, payload: SaveFileInput): Promise<SaveFileResult> => {
      if (!payload || typeof payload.filePath !== 'string' || typeof payload.content !== 'string') {
        throw new Error('잘못된 저장 요청 형식입니다.')
      }

      await writeFile(payload.filePath, payload.content, 'utf-8')
      return {
        bytesWritten: Buffer.byteLength(payload.content, 'utf-8'),
        savedAt: Date.now()
      }
    }
  )
}
```

> **주의**: `ipcMain.handle(channel, listener)`는 **채널당 정확히 하나의 핸들러**만 등록할 수 있습니다. macOS에서 창을 닫았다가 다시 열 때 `createWindow()` 내부에 `ipcMain.handle()`을 두면 `"Attempted to register a second handler"` 에러가 발생합니다. 반드시 앱 시작 시점(`app.whenReady()` 직후)에 한 번만 등록하거나, 재등록이 필요할 때는 먼저 `ipcMain.removeHandler(channel)`을 호출하세요.

### 에러 직렬화와 안전한 반환 패턴

`ipcMain.handle` 내부에서 `throw new Error('...')`를 던지면 `ipcRenderer.invoke`의 `Promise`는 reject됩니다. 하지만 Chromium의 IPC 에러 직렬화 과정에서 커스텀 에러 클래스의 프로퍼티(`error.code`, `error.status` 등)는 유실되고 메시지만 남습니다. 또한 메시지 앞에 `Error invoking remote method 'file:open': Error: ...` 같은 접두어가 자동으로 붙습니다.

실무에서 사용자 친화적인 오류 코드와 메시지를 다루려면 다음처럼 **판별 유니온(Result 타입)**을 반환하는 패턴이 매우 깔끔합니다.

```ts
// src/shared/result.ts
export type IpcResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: { code: string; message: string } }

// Main 프로세스 사용 예
ipcMain.handle('user:get', async (_event, id: unknown): Promise<IpcResult<{ name: string }>> => {
  if (typeof id !== 'string' || id.trim() === '') {
    return {
      ok: false,
      error: { code: 'INVALID_ID', message: '사용자 ID가 올바르지 않습니다.' }
    }
  }
  return { ok: true, data: { name: '김철수' } }
})
```

Renderer에서는 `try/catch`를 남발하지 않고도 타입 안전하게 성공·실패를 분기할 수 있습니다.

```ts
const result = await window.api.getUser('user-01')
if (result.ok) {
  console.log('사용자 이름:', result.data.name)
} else {
  console.error(`[${result.error.code}] ${result.error.message}`)
}
```

물론 예기치 못한 시스템 예외(네트워크 단절, 내부 버그)는 여전히 `throw`로 던져 전역 에러 로깅으로 수집하고, 비즈니스·검증 오류는 `IpcResult<T>`로 반환하는 식으로 역할을 나누면 더욱 견고합니다.

## 6.3 패턴 2: 단방향 전송 (`send` / `on`)

응답을 받을 필요가 없는 명령은 `ipcRenderer.send`와 `ipcMain.on`으로 가볍게 전달합니다. 대표적으로 커스텀 타이틀바의 최소화·최대화·닫기 버튼이 있습니다.

```ts
// src/main/ipc/windowHandlers.ts
import { BrowserWindow, ipcMain } from 'electron'
import { IPC_CHANNELS } from '../../shared/ipc'

export type WindowAction = 'minimize' | 'maximize' | 'close'

export function registerWindowHandlers(): void {
  ipcMain.on(IPC_CHANNELS.WINDOW_CONTROL, (event, action: WindowAction) => {
    const win = BrowserWindow.fromWebContents(event.sender)
    if (!win || win.isDestroyed()) return

    switch (action) {
      case 'minimize':
        win.minimize()
        break
      case 'maximize':
        if (win.isMaximized()) {
          win.unmaximize()
        } else {
          win.maximize()
        }
        break
      case 'close':
        win.close()
        break
      default:
        // 예상치 못한 action 값은 무시
        break
    }
  })
}
```

Preload에서는 다음처럼 좁혀서 노출합니다.

```ts
// src/preload/index.ts (일부)
windowControl: (action: 'minimize' | 'maximize' | 'close'): void => {
  ipcRenderer.send(IPC_CHANNELS.WINDOW_CONTROL, action)
}
```

> **참고**: `event.sender`로부터 `BrowserWindow.fromWebContents(event.sender)`를 호출하면 다중 창 환경에서도 정확히 **요청을 보낸 그 창**만 제어할 수 있습니다. 전역 `mainWindow` 변수 하나에 의존하는 코드보다 훨씬 안전합니다.

## 6.4 패턴 3: Main → Renderer 푸시 (`webContents.send`)

Renderer가 먼저 묻지 않았더라도 Main 프로세스가 상태를 밀어 보내야 할 때가 있습니다. 예를 들어 네이티브 메뉴 클릭, 시스템 다크 모드 변경, 파일 감시(watcher) 알림, 긴 작업의 진행률 등이 있습니다.

### Main 프로세스에서 안전하게 전송하기

창이 닫혔거나 파괴된 상태에서 `win.webContents.send()`를 호출하면 예외가 발생할 수 있으므로 항상 `win.isDestroyed()`를 확인합니다.

```ts
// src/main/ipc/notifier.ts
import type { BrowserWindow } from 'electron'
import { IPC_CHANNELS } from '../../shared/ipc'

export interface ProgressPayload {
  taskId: string
  percent: number
  message: string
}

export function sendProgress(win: BrowserWindow | null, payload: ProgressPayload): void {
  if (!win || win.isDestroyed()) return
  if (win.webContents.isDestroyed()) return

  win.webContents.send(IPC_CHANNELS.PROGRESS_UPDATE, payload)
}
```

### Preload에서 구독 및 해제 함수 노출하기

Renderer에 `ipcRenderer`를 노출하지 않으면서 안전하게 이벤트를 구독하려면, Preload에서 리스너를 감싸고 **구독 해제 함수**를 돌려줍니다.

```ts
// src/preload/index.ts (일부)
import { contextBridge, ipcRenderer, type IpcRendererEvent } from 'electron'
import { IPC_CHANNELS } from '../shared/ipc'

export interface ProgressPayload {
  taskId: string
  percent: number
  message: string
}

const api = {
  onProgress: (callback: (payload: ProgressPayload) => void): (() => void) => {
    const listener = (_event: IpcRendererEvent, payload: ProgressPayload): void => {
      callback(payload)
    }
    ipcRenderer.on(IPC_CHANNELS.PROGRESS_UPDATE, listener)

    return () => {
      ipcRenderer.removeListener(IPC_CHANNELS.PROGRESS_UPDATE, listener)
    }
  }
}

contextBridge.exposeInMainWorld('api', api)
```

### Renderer에서 구독 해제 누락 방지하기

React의 Strict Mode에서는 개발 중 `useEffect`가 두 번 실행됩니다. 구독 해제 함수를 반환하지 않으면 같은 이벤트가 두 번씩 실행되고 메모리 누수가 발생합니다.

```ts
// Renderer 사용 예 (React useEffect)
useEffect(() => {
  const unsubscribe = window.api.onProgress((payload) => {
    setProgress(payload.percent)
    setStatusMessage(payload.message)
  })

  return () => {
    unsubscribe()
  }
}, [])
```

> **참고**: 한 번만 수신하면 되는 이벤트는 `ipcRenderer.once`를 쓸 수도 있습니다. 다만 중간에 컴포넌트가 언마운트될 가능성을 고려하면, `on` + cleanup 함수 조합을 일관되게 사용하는 것이 더 안전합니다.

## 6.5 IPC 통신의 구조적 직렬화(Structured Clone) 제약

Electron의 IPC 메시지는 Chromium의 **Structured Clone Algorithm**을 통해 직렬화됩니다. 따라서 다음 사항을 기억해야 합니다.

| 전송 가능 | 전송 불가 (또는 손실) |
| --- | --- |
| 원시 타입 (`string`, `number`, `boolean`, `null`, `undefined`, `bigint`) | 함수(Function), 심볼(Symbol) |
| 평면 객체, 배열, `Date`, `RegExp`, `Map`, `Set` | DOM 엘리먼트, `BrowserWindow` 인스턴스 |
| `ArrayBuffer`, `TypedArray` (`Uint8Array` 등) | 클래스 인스턴스의 프로토타입 메서드 |
| 일반 `Error` (메시지 중심) | 순환 참조가 있는 일부 특수 프록시 객체 |

대용량 바이너리 데이터를 주고받을 때는 JSON 문자열로 변환하거나 Base64 인코딩하지 말고, `Uint8Array` 같은 `TypedArray`를 그대로 전달하는 것이 메모리와 CPU 효율 면에서 훨씬 유리합니다.

또한 매우 빈번하게 발생하는 스트리밍 데이터(예: 초당 수백 번의 로그, 대용량 파일 전송, 두 Renderer 간의 직접 통신)에는 일반 IPC 대신 **`MessageChannelMain` / `MessagePort`**를 고려할 수 있습니다. 일반 앱에서는 `invoke`/`handle`과 `webContents.send`만으로 충분합니다.

## 6.6 IPC 핸들러를 깔끔하게 모듈화하기

앱이 커지면 `src/main/index.ts`에 모든 `ipcMain.handle()` 코드가 몰려 유지보수가 어려워집니다. 도메인별로 핸들러 파일을 분리하고, 단일 진입점에서 등록하는 구조를 추천합니다.

```
src/main/
  index.ts
  window.ts
  ipc/
    index.ts          # registerAllIpcHandlers()
    fileHandlers.ts   # file:*
    windowHandlers.ts # window:*
    appHandlers.ts    # app:*
```

```ts
// src/main/ipc/index.ts
import { registerAppHandlers } from './appHandlers'
import { registerFileHandlers } from './fileHandlers'
import { registerWindowHandlers } from './windowHandlers'

let registered = false

export function registerAllIpcHandlers(): void {
  if (registered) return
  registered = true

  registerAppHandlers()
  registerFileHandlers()
  registerWindowHandlers()
}
```

`registered` 플래그를 두면 실수로 `registerAllIpcHandlers()`가 두 번 호출되더라도 중복 등록 에러를 예방할 수 있습니다. `src/main/index.ts`에서는 `app.whenReady()` 내부에서 창을 만들기 전에 `registerAllIpcHandlers()`를 호출합니다.

```ts
// src/main/index.ts (일부)
import { app } from 'electron'
import { registerAllIpcHandlers } from './ipc'
import { createMainWindow } from './window'

app.whenReady().then(() => {
  registerAllIpcHandlers()
  createMainWindow()
})
```

> **참고**: 창을 만들기 **전에** IPC 핸들러를 등록해야, Renderer가 로드 직후 초기 데이터를 `window.api.*()`로 요청할 때 `"No handler registered"` 경쟁 조건(race condition)이 발생하지 않습니다.

## 요약

- 요청-응답 작업에는 `Promise` 기반의 `ipcRenderer.invoke` + `ipcMain.handle`을 기본으로 사용합니다.
- 응답이 필요 없는 알림에는 `ipcRenderer.send` + `ipcMain.on`을, Main → Renderer 푸시에는 `win.webContents.send` + `ipcRenderer.on`을 사용합니다.
- `sendSync`는 응답 전까지 UI 스레드 전체를 멈추므로 실무에서 사용하지 않습니다.
- `ipcMain.handle`은 채널당 하나만 등록 가능하므로 앱 시작 시점(`app.whenReady()`)에 창 생성보다 먼저 한 번만 등록합니다.
- 비즈니스/검증 오류는 `IpcResult<T>` 같은 판별 유니온 타입으로 반환하면 에러 코드와 메시지를 손실 없이 전달할 수 있습니다.
- Main → Renderer 이벤트는 `win.isDestroyed()`를 확인하고, Preload에서는 반드시 구독 해제 함수를 반환합니다.

## 연습문제

1. `invoke`/`handle`, `send`/`on`, `sendSync`의 차이를 응답 여부, 블로킹 여부, 에러 전파 방식의 관점에서 비교해 보세요.
2. `ipcMain.handle('settings:get', ...)`를 창 생성 이후에 등록하면 어떤 경쟁 조건이 발생할 수 있는지 설명하고, 올바른 초기화 순서를 코드로 나타내 보세요.
3. `IpcResult<T>` 타입을 이용해 `notes:delete(id: string)` 핸들러가 존재하지 않는 ID일 때 `{ ok: false, error: { code: 'NOT_FOUND', message: '...' } }`를 반환하도록 작성해 보세요.
4. `src/main/ipc/windowHandlers.ts`의 `WINDOW_CONTROL` 핸들러에 현재 창이 최대화 상태인지 반환하는 `window:is-maximized` `invoke`/`handle` 핸들러를 추가해 보세요.
5. 0%에서 100%까지 20% 간격으로 진행률을 Main에서 Renderer로 푸시하는 함수와, 이를 구독했다가 100%에 도달하거나 컴포넌트가 언마운트될 때 구독을 해제하는 코드를 작성해 보세요.

---

📖 [◀ 이전: 5장. Preload 스크립트와 contextBridge](ch05-Preload스크립트와contextBridge.md) | [목차](00-목차.md) | [다음: 7장. Electron 보안 체크리스트 ▶](ch07-Electron보안체크리스트.md)
