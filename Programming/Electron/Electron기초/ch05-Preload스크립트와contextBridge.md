# 5장. Preload 스크립트와 contextBridge

📖 [◀ 이전: 4장. BrowserWindow와 앱 생명주기](ch04-BrowserWindow와앱생명주기.md) | [목차](00-목차.md) | [다음: 6장. IPC 통신 패턴 완벽 가이드 ▶](ch06-IPC통신패턴완벽가이드.md)

---

4장까지 `BrowserWindow`를 생성하고 앱의 생명주기를 제어하는 방법을 익혔습니다. 이제 본격적으로 UI를 담당하는 Renderer 프로세스와 OS 자원을 다루는 Main 프로세스를 연결해야 합니다. 이때 가장 먼저 마주치는 질문은 "웹 페이지 코드가 Node.js API나 Electron 모듈을 직접 호출해도 되는가?"입니다.

정답은 **절대 안 됩니다.** 현대 Electron(v30+)에서는 보안의 기본 원칙으로 **컨텍스트 격리(`contextIsolation`)**, **Node.js 통합 비활성화(`nodeIntegration: false`)**, **샌드박스(`sandbox: true`)**를 모두 켠 상태에서, **Preload 스크립트**와 **`contextBridge`**를 통해 최소한의 안전한 API만 Renderer에 노출합니다. 이 장에서는 왜 이런 격리 구조가 필요한지 이해하고, TypeScript로 타입 안전한 `window.api`를 설계하는 실전 패턴을 익힙니다.

## 5.1 Preload 스크립트의 역할과 실행 시점

Preload 스크립트는 **Renderer 프로세스가 웹 페이지(HTML/JS)를 실행하기 직전**에 실행되는 특수한 스크립트입니다. 일반 웹 스크립트와 달리 Electron의 일부 특권 API에 접근할 수 있으며, `contextBridge`를 이용해 Main 프로세스와의 안전한 통로를 만들어 줍니다.

### 실행 순서와 격리된 세계(Isolated World)

`BrowserWindow`가 페이지를 로드할 때 내부적으로 다음 순서로 실행됩니다.

1. Renderer 프로세스가 생성되고 Chromium의 실행 환경이 초기화됩니다.
2. `webPreferences.preload`에 지정된 스크립트가 웹 페이지의 스크립트보다 **먼저** 실행됩니다.
3. `contextIsolation: true`일 때 Preload 스크립트와 웹 페이지 스크립트는 서로 다른 JavaScript 컨텍스트(Isolated World)에서 실행됩니다.
4. Preload 스크립트가 `contextBridge.exposeInMainWorld()`로 명시적으로 공개한 값만 웹 페이지의 `window` 객체에 복제·프록시되어 노출됩니다.
5. 이후 HTML의 `<script>` 태그(React, Vue, 바닐라 TypeScript 등)가 실행됩니다.

두 컨텍스트가 분리되어 있으므로, 웹 페이지의 서드파티 라이브러리나 악성 스크립트가 `Array.prototype`이나 `Object.prototype`을 오염(Prototype Pollution)시키더라도 Preload 스크립트 내부의 동작에는 영향을 주지 못합니다. 반대로 Preload 스크립트가 선언한 전역 변수도 웹 페이지에서는 전혀 보이지 않습니다.

### 샌드박스 환경에서의 제약 사항

Electron 20부터 `sandbox` 옵션의 기본값이 `true`로 변경되었고, Electron v30+에서는 대부분의 앱에서 이를 유지하는 것이 표준입니다. `sandbox: true`가 켜진 Preload 스크립트에서는 일반 Node.js API를 무제한으로 사용할 수 없습니다.

| 사용 가능 여부 | 모듈 및 전역 객체 | 설명 |
| --- | --- | --- |
| 사용 가능 | `electron` (렌더러 전용 일부) | `contextBridge`, `ipcRenderer`, `webFrame`, `webUtils` 등 |
| 사용 가능 | 기본 Node.js 폴리필 일부 | `events`, `timers`, `url` 모듈 |
| 사용 가능 | `process` (제한된 속성) | `process.platform`, `process.versions`, `process.env` 등 읽기 전용 일부 |
| 사용 불가 | `fs`, `path`, `child_process`, `os` 등 | 파일 시스템·프로세스 실행 등 OS 접근은 반드시 Main으로 위임 |
| 사용 불가 | 일반 npm 패키지 중 Node 내장 모듈 의존 패키지 | 번들링 시 오류가 발생하므로 Main 프로세스에서 처리 |

> **참고**: `electron-vite`나 Vite 기반 프로젝트에서 Preload 스크립트는 기본적으로 샌드박스 제약에 맞춰 번들링됩니다. 다만 `fs`나 `crypto` 같은 Node.js 네이티브 모듈을 Preload에서 import하면 런타임에 `module not found` 오류가 발생하므로, 모든 OS/Node.js 작업은 IPC를 통해 Main 프로세스로 보내야 합니다.

## 5.2 필수 보안 옵션 조합: `webPreferences`

안전한 Preload 환경을 구성하려면 `BrowserWindow` 생성 시 `webPreferences`를 명확하게 설정해야 합니다. Electron v30+의 기본값이 이미 안전 쪽으로 기울어져 있지만, 코드에 명시해 두면 팀원이나 코드 리뷰어가 보안 의도를 즉시 확인할 수 있습니다.

```ts
// src/main/window.ts
import { BrowserWindow } from 'electron'
import { join } from 'node:path'

export function createMainWindow(): BrowserWindow {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    show: false,
    webPreferences: {
      preload: join(__dirname, '../preload/index.mjs'),
      contextIsolation: true,   // 기본값 true — Preload와 Renderer JS 컨텍스트 분리
      nodeIntegration: false,   // 기본값 false — Renderer에서 require/process 차단
      sandbox: true,            // 기본값 true — Chromium OS 수준 샌드박스 활성화
      webSecurity: true         // 기본값 true — 동일 출처 정책(SOP) 유지
    }
  })

  win.once('ready-to-show', () => {
    win.show()
  })

  return win
}
```

> **주의**: `electron-vite` 설정에 따라 Preload 빌드 결과물의 확장자가 `.mjs` 또는 `.cjs` 또는 `.js`일 수 있습니다. 특히 `sandbox: true`인 환경에서는 Electron이 ESM Preload(`.mjs`)를 제대로 지원하지 않는 버전 조합이나 번들러 설정이 있으므로, 실무에서는 Preload 출력을 CommonJS(`.js` 또는 `.cjs`)로 고정하는 경우가 많습니다. `electron.vite.config.ts`에서 빌드 포맷과 `preload` 경로가 정확히 일치하는지 반드시 확인하세요.

### 왜 `nodeIntegration: true`가 위험한가?

만약 `nodeIntegration: true`를 켜고 `contextIsolation: false`로 설정하면, Renderer에서 실행되는 모든 스크립트가 `require('node:child_process')`를 호출할 수 있습니다. 웹 페이지에 단 하나의 XSS(Cross-Site Scripting) 취약점이 있거나, 마크다운 미리보기·외부 링크에서 악성 스크립트가 실행되기만 해도 공격자는 사용자의 컴퓨터에서 임의의 셸 명령을 실행할 수 있습니다.

반면 세 가지 보안 옵션을 모두 켜면, XSS가 발생하더라도 공격자는 **Preload가 `contextBridge`로 허락한 좁은 함수 집합** 밖으로 나갈 수 없습니다. 7장에서 다룰 발신자 검증과 인자 검증까지 더하면 공격 표면을 극적으로 줄일 수 있습니다.

## 5.3 `contextBridge.exposeInMainWorld`의 동작 원리

`contextBridge.exposeInMainWorld(apiKey, api)`는 격리된 Preload 컨텍스트에서 만든 객체를 웹 페이지의 `window[apiKey]`에 안전하게 노출합니다.

```ts
// src/preload/index.ts
import { contextBridge, ipcRenderer } from 'electron'

const api = {
  getAppVersion: (): Promise<string> => ipcRenderer.invoke('app:get-version'),
  platform: process.platform
}

if (process.contextIsolated) {
  contextBridge.exposeInMainWorld('api', api)
} else {
  // 방어적 분기: 실제로는 항상 contextIsolation: true를 유지합니다.
  ;(window as unknown as { api: typeof api }).api = api
}
```

### 데이터가 경계를 건널 때 일어나는 일

`contextBridge`는 단순히 객체 참조를 그대로 넘겨주지 않습니다. 보안을 위해 다음 규칙을 강제합니다.

1. **객체는 깊은 동결(`Object.freeze`) 처리됩니다.** Renderer 쪽에서 `window.api.platform = 'fake'`처럼 값을 덮어쓰려 해도 수정할 수 없습니다(엄격 모드에서는 `TypeError`가 발생합니다).
2. **함수는 프록시로 감싸집니다.** Renderer에서 `window.api.getAppVersion()`을 호출하면 실제로는 Preload 컨텍스트 내부의 원본 함수가 실행되고, 반환값(또는 `Promise`)만 다시 복사되어 돌아옵니다.
3. **지원되는 데이터 타입만 통과합니다.** `boolean`, `number`, `string`, `null`, `undefined`, 일반 객체, 배열, `Promise`, `Error`, `Date`, `ArrayBuffer`, `TypedArray`, `Map`, `Set`, 그리고 직렬화 가능한 단순 함수만 안전하게 전달됩니다. 클래스 인스턴스의 프로토타입 메서드나 DOM 노드, Node.js `Buffer` 일부 특성은 기대대로 보존되지 않을 수 있습니다.

### 절대 노출해서는 안 되는 안티패턴

처음 Electron을 배울 때 가장 자주 저지르는 실수는 `ipcRenderer`를 통째로 노출하거나, 임의의 채널 이름을 받아 그대로 실행하는 범용 래퍼를 만드는 것입니다.

```ts
// ❌ 절대 금지: ipcRenderer 자체를 노출하는 코드
contextBridge.exposeInMainWorld('electron', {
  ipcRenderer
})

// ❌ 절대 금지: 임의의 채널을 그대로 호출할 수 있는 범용 브리지
contextBridge.exposeInMainWorld('api', {
  invoke: (channel: string, ...args: unknown[]) => ipcRenderer.invoke(channel, ...args),
  send: (channel: string, ...args: unknown[]) => ipcRenderer.send(channel, ...args),
  on: (channel: string, listener: (...args: unknown[]) => void) => {
    ipcRenderer.on(channel, (_event, ...args) => listener(...args))
  }
})
```

위 코드는 겉보기에 편리해 보이지만, **사실상 모든 IPC 채널에 대한 접근 권한을 Renderer에 열어 주는 것**과 같습니다. 공격자가 Renderer에서 `window.api.invoke('file:delete', 'C:\\Users\\...')`처럼 내부 전용 채널까지 자유롭게 호출할 수 있게 됩니다.

대신 **의도가 명확한 도메인별 메서드**만 하나씩 정의해서 노출해야 합니다.

```ts
// ✅ 권장: 허용된 기능만 명시적으로 노출
import { contextBridge, ipcRenderer } from 'electron'

const api = {
  app: {
    getVersion: (): Promise<string> => ipcRenderer.invoke('app:get-version'),
    getPlatform: (): NodeJS.Platform => process.platform
  },
  note: {
    open: (): Promise<{ path: string; content: string } | null> =>
      ipcRenderer.invoke('note:open'),
    save: (content: string, filePath?: string): Promise<string | null> =>
      ipcRenderer.invoke('note:save', { content, filePath })
  }
}

contextBridge.exposeInMainWorld('api', api)
```

또한 이벤트 리스너(`ipcRenderer.on`)를 노출할 때는 **`event` 객체를 Renderer에 넘기지 말고**, 반드시 **구독 해제(cleanup) 함수**를 반환하세요.

```ts
// ✅ 권장: event 객체 제거 + 구독 해제 함수 반환
onThemeChanged: (callback: (theme: 'light' | 'dark') => void): (() => void) => {
  const listener = (_event: Electron.IpcRendererEvent, theme: 'light' | 'dark'): void => {
    callback(theme)
  }
  ipcRenderer.on('theme:changed', listener)
  return () => {
    ipcRenderer.removeListener('theme:changed', listener)
  }
}
```

`event` 객체에는 `event.sender` 같은 내부 객체가 포함되어 있어 Renderer에 그대로 전달하면 불필요한 내부 정보가 노출됩니다. 위처럼 `_event`를 Preload 내부에서 소비하고 필요한 페이로드(`theme`)만 넘기는 것이 정석입니다.

## 5.4 TypeScript로 타입 안전한 `window.api` 설계하기

TypeScript를 사용하는 가장 큰 장점 중 하나는 Main, Preload, Renderer가 **같은 계약(Contract) 타입을 공유**해 채널 오타나 인자 불일치를 컴파일 타임에 잡아내는 것입니다.

### 공유 타입 정의 (`src/shared/ipc.ts`)

프로젝트의 `src/shared/` 디렉터리에 IPC 데이터 구조와 `ElectronAPI` 인터페이스를 정의합니다. 이 파일은 Electron이나 Node.js 모듈을 import하지 않는 순수 TypeScript 타입 파일이어야 Main·Preload·Renderer 어디서든 안전하게 참조할 수 있습니다.

```ts
// src/shared/ipc.ts
export type AppTheme = 'light' | 'dark' | 'system'

export interface NoteDocument {
  filePath: string
  fileName: string
  content: string
  updatedAt: number
}

export interface SaveNoteRequest {
  filePath?: string
  content: string
}

export interface SaveNoteResult {
  filePath: string
  fileName: string
  savedAt: number
}

export interface ElectronAPI {
  app: {
    getVersion: () => Promise<string>
    getPlatform: () => NodeJS.Platform
    setTheme: (theme: AppTheme) => Promise<void>
  }
  note: {
    open: () => Promise<NoteDocument | null>
    save: (payload: SaveNoteRequest) => Promise<SaveNoteResult | null>
  }
  events: {
    onThemeChanged: (callback: (theme: 'light' | 'dark') => void) => () => void
    onMenuNewNote: (callback: () => void) => () => void
  }
}

export const IPC_CHANNELS = {
  APP_GET_VERSION: 'app:get-version',
  APP_SET_THEME: 'app:set-theme',
  NOTE_OPEN: 'note:open',
  NOTE_SAVE: 'note:save',
  THEME_CHANGED: 'theme:changed',
  MENU_NEW_NOTE: 'menu:new-note'
} as const
```

`IPC_CHANNELS` 상수를 `as const`로 정의하면 문자열 리터럴 타입으로 추론되어 오타를 원천 차단할 수 있습니다.

### Preload 구현 (`src/preload/index.ts`)

Preload 스크립트에서 `ElectronAPI` 타입을 `satisfies` 또는 명시적 타입 어노테이션으로 검증합니다.

```ts
// src/preload/index.ts
import { contextBridge, ipcRenderer, type IpcRendererEvent } from 'electron'
import {
  IPC_CHANNELS,
  type AppTheme,
  type ElectronAPI,
  type NoteDocument,
  type SaveNoteRequest,
  type SaveNoteResult
} from '../shared/ipc'

const api: ElectronAPI = {
  app: {
    getVersion: (): Promise<string> => ipcRenderer.invoke(IPC_CHANNELS.APP_GET_VERSION),
    getPlatform: (): NodeJS.Platform => process.platform,
    setTheme: (theme: AppTheme): Promise<void> =>
      ipcRenderer.invoke(IPC_CHANNELS.APP_SET_THEME, theme)
  },
  note: {
    open: (): Promise<NoteDocument | null> => ipcRenderer.invoke(IPC_CHANNELS.NOTE_OPEN),
    save: (payload: SaveNoteRequest): Promise<SaveNoteResult | null> =>
      ipcRenderer.invoke(IPC_CHANNELS.NOTE_SAVE, payload)
  },
  events: {
    onThemeChanged: (callback: (theme: 'light' | 'dark') => void) => {
      const listener = (_event: IpcRendererEvent, theme: 'light' | 'dark'): void => {
        callback(theme)
      }
      ipcRenderer.on(IPC_CHANNELS.THEME_CHANGED, listener)
      return () => {
        ipcRenderer.removeListener(IPC_CHANNELS.THEME_CHANGED, listener)
      }
    },
    onMenuNewNote: (callback: () => void) => {
      const listener = (): void => {
        callback()
      }
      ipcRenderer.on(IPC_CHANNELS.MENU_NEW_NOTE, listener)
      return () => {
        ipcRenderer.removeListener(IPC_CHANNELS.MENU_NEW_NOTE, listener)
      }
    }
  }
}

contextBridge.exposeInMainWorld('api', api)
```

### 전역 `Window` 인터페이스 확장 (`src/preload/index.d.ts`)

Renderer 코드에서 `window.api`를 자동 완성하고 타입 검사를 받으려면 전역 선언 파일을 작성합니다.

```ts
// src/preload/index.d.ts
import type { ElectronAPI } from '../shared/ipc'

declare global {
  interface Window {
    api: ElectronAPI
  }
}

export {}
```

이제 `tsconfig.web.json`(Renderer용 TypeScript 설정)의 `include`에 `src/preload/index.d.ts`와 `src/shared/**/*`를 포함하면, Renderer 컴포넌트 어디서든 완벽한 자동 완성과 타입 검증을 누릴 수 있습니다.

```ts
// src/renderer/src/utils/appInfo.ts
export async function loadAppSummary(): Promise<string> {
  const version = await window.api.app.getVersion()
  const platform = window.api.app.getPlatform()
  return `v${version} (${platform})`
}
```

## 5.5 Electron v30+ `webUtils.getPathForFile()` 활용

과거 Electron 앱에서는 사용자가 드래그 앤 드롭하거나 `<input type="file">`로 선택한 파일의 절대 경로를 얻기 위해 `file.path` 속성을 흔히 사용했습니다. 하지만 보안을 강화하면서 Electron 32부터 **`File.path` 비표준 속성이 제거**되었습니다.

Electron v30+ 환경에서는 Preload 스크립트에서 `webUtils.getPathForFile(file)`을 통해 안전하게 경로를 추출해야 합니다.

```ts
// src/preload/index.ts (일부 추가)
import { contextBridge, webUtils } from 'electron'

// api 객체 내부에 추가
files: {
  getPathForFile: (file: File): string => webUtils.getPathForFile(file)
}
```

```ts
// src/renderer/src/components/DropZone.ts
export function handleDrop(event: DragEvent): void {
  event.preventDefault()
  const file = event.dataTransfer?.files[0]
  if (!file) return

  const absolutePath = window.api.files.getPathForFile(file)
  console.log('드롭된 파일 경로:', absolutePath)
}
```

> **참고**: `webUtils.getPathForFile()`은 실제로 사용자가 OS에서 드래그했거나 파일 입력 요소로 선택한 `File` 객체에 대해서만 경로를 반환합니다. 자바스크립트로 임의 생성한 `new File(['hello'], 'test.txt')`처럼 로컬 디스크와 연결되지 않은 파일에 호출하면 빈 문자열을 반환합니다.

## 5.6 자주 발생하는 실수와 디버깅 팁

Preload 스크립트를 처음 작성할 때 자주 마주치는 문제와 해결 방법을 정리합니다.

| 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `window.api`가 `undefined`임 | `webPreferences.preload` 경로 오류 또는 Preload 내부 런타임 에러 | DevTools Console에서 Preload 로드 오류를 확인하고, 빌드 출력 경로(`.js`/`.cjs`/`.mjs`)를 대조 |
| `Unable to load preload script` | `sandbox: true` 환경에서 허용되지 않은 Node.js 모듈(`fs`, `path` 등)을 import | Node.js 모듈 의존 코드를 Main 프로세스로 옮기고 IPC로 호출 |
| `An object could not be cloned` | `contextBridge`로 직렬화 불가능한 객체(DOM 노드, 클래스 메서드 포함 객체 등) 전달 | 순수 JSON 친화적 평면 객체(DTO)로 변환해서 반환 |
| `Cannot assign to read only property` | Renderer에서 `window.api`의 속성을 수정하려 시도 | `contextBridge`가 노출한 객체는 동결(frozen) 상태이므로 별도 로컬 상태로 관리 |
| 이벤트 콜백이 여러 번 호출됨 | React의 `useEffect` 재실행·언마운트 시 구독 해제를 누락 | Preload가 반환하는 cleanup 함수를 반드시 호출 |

## 요약

- Preload 스크립트는 Renderer가 웹 페이지를 실행하기 직전에 실행되며, `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`가 Electron v30+의 필수 보안 기본값입니다.
- `sandbox: true`인 Preload에서는 `fs`, `path` 같은 OS 모듈을 쓸 수 없으므로, 모든 네이티브 작업은 IPC로 Main 프로세스에 위임합니다.
- `contextBridge.exposeInMainWorld()`에는 `ipcRenderer` 자체나 범용 `invoke(channel, ...args)` 래퍼를 절대 노출하지 말고, 의도가 명확한 도메인별 메서드만 노출합니다.
- 이벤트 리스너는 `_event` 객체를 제거하고 반드시 구독 해제 함수를 반환하도록 설계합니다.
- `src/shared/ipc.ts`에 `ElectronAPI`와 `IPC_CHANNELS`를 공유하면 Main, Preload, Renderer 전체에서 컴파일 타임 타입 안전성을 확보할 수 있습니다.
- Electron 32에서 제거된 `File.path` 대신 Preload에서 `webUtils.getPathForFile(file)`을 사용합니다.

## 연습문제

1. `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`가 각각 어떤 위협을 방어하는지 자신의 말로 정리해 보세요.
2. `window.api.invoke(channel, ...args)`처럼 범용 래퍼를 노출하면 왜 위험한지, XSS 공격 시나리오를 들어 설명해 보세요.
3. `src/shared/ipc.ts`에 `clipboard.readText(): Promise<string>`와 `clipboard.writeText(text: string): Promise<void>` 메서드를 추가하고, 이를 Preload 스크립트와 `Window` 전역 타입 선언에 연결해 보세요.
4. `onUpdateAvailable(callback: (version: string) => void)` 이벤트를 설계할 때 `_event` 객체를 제거하고 구독 해제 함수를 반환하는 Preload 코드를 작성해 보세요.
5. 드래그 앤 드롭으로 `.md` 파일 하나를 받아 `webUtils.getPathForFile(file)`로 경로를 출력하는 간단한 Renderer 이벤트 핸들러를 작성해 보세요.

---

📖 [◀ 이전: 4장. BrowserWindow와 앱 생명주기](ch04-BrowserWindow와앱생명주기.md) | [목차](00-목차.md) | [다음: 6장. IPC 통신 패턴 완벽 가이드 ▶](ch06-IPC통신패턴완벽가이드.md)
