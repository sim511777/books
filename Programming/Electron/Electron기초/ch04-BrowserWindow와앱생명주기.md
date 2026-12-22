# 4장. BrowserWindow와 앱 생명주기

📖 [◀ 이전: 3장. 멀티 프로세스 아키텍처](ch03-멀티프로세스아키텍처.md) | [목차](00-목차.md) | [다음: 5장. Preload 스크립트와 contextBridge ▶](ch05-Preload스크립트와contextBridge.md)

---

데스크톱 앱은 웹 페이지와 달리 **OS가 관리하는 명확한 시작·실행·비활성·재활성·종료 생명주기**를 가집니다. 또한 "모든 창을 닫았을 때 앱을 종료할까?", "사용자가 앱을 두 번 더블클릭하면 창을 하나 더 띄울까, 기존 창을 앞으로 가져올까?", "창을 열 때 흰 화면이 번쩍이지 않게 하려면 어떻게 해야 할까?" 같은 데스크톱 고유의 UX 문제를 해결해야 합니다.

이 장에서는 Electron의 두 핵심 축인 **`app` 생명주기**와 **`BrowserWindow`**의 옵션·이벤트·제어 기법을 실전 TypeScript 코드로 정리합니다.

---

## 4.1 `app` 모듈과 전체 생명주기 흐름

`app` 모듈은 Electron 애플리케이션의 이벤트 생명주기를 제어합니다. 앱이 켜지고 꺼지기까지 주요 이벤트는 다음 순서로 발생합니다.

```text
앱 프로세스 시작
  │
  ├─► will-finish-launching (macOS에서 딥링크/파일 열기 이벤트 등록 시점)
  ├─► ready / app.whenReady() (Chromium 초기화 완료 → BrowserWindow 생성 가능)
  │
  │   ... 앱 실행 중 (창 생성, 활성화, 포커스, minimize/maximize 등) ...
  │   ├─► activate (macOS: 모든 창이 닫힌 상태에서 Dock 아이콘 클릭 시)
  │   └─► second-instance (단일 인스턴스 잠금 시 앱을 중복 실행했을 때)
  │
  ├─► window-all-closed (모든 BrowserWindow가 닫혔을 때)
  │     └─ Windows/Linux에서는 보통 여기서 app.quit() 호출
  │
  ├─► before-quit (종료 시작 — event.preventDefault()로 종료 취소 가능)
  ├─► will-quit (모든 창이 닫힌 직후, 최종 정리 작업 시점)
  └─► quit (앱 프로세스 완전 종료)
```

### `app.on('ready')`보다 `app.whenReady()`를 쓰는 이유

Electron에서는 `app.whenReady()`가 Promise를 반환하므로 `async/await`나 `.then()` 체이닝으로 초기화 순서를 깔끔하게 표현할 수 있습니다.

```typescript
import { app, BrowserWindow } from 'electron'

async function bootstrap(): Promise<void> {
  await app.whenReady()
  // 이 시점 이후부터만 BrowserWindow 생성, Menu/Tray 등록, dialog 표시가 안전합니다.
  createMainWindow()
}

bootstrap().catch((error) => {
  console.error('앱 초기화 중 오류 발생:', error)
  app.exit(1)
})
```

> **참고**: `app.whenReady()`가 해결되기 전에 `new BrowserWindow()`를 호출하면 예외가 발생합니다. 반면 `app.requestSingleInstanceLock()`이나 `protocol.registerSchemesAsPrivileged()`처럼 **반드시 `ready` 이전에 호출해야 하는 API**도 있습니다.

---

## 4.2 OS별 종료·재활성화 관례

데스크톱 앱은 OS 사용자 관례를 지켜야 자연스럽게 느껴집니다.

| 상황 | Windows / Linux | macOS (`process.platform === 'darwin'`) |
| --- | --- | --- |
| 마지막 창의 닫기(X) 버튼 클릭 | **앱을 완전히 종료** (`app.quit()`) | 창만 닫고 **앱은 메뉴바/Dock에 유지** |
| 앱을 완전히 종료 | X 버튼 또는 `Alt+F4` / `Ctrl+Q` | `Cmd+Q` 또는 메뉴의 **Quit** |
| 창이 없는 상태에서 Dock/아이콘 클릭 | (앱이 이미 종료되어 새로 실행됨) | **`activate` 이벤트 발생 → 새 창 생성** |

이를 코드로 옮기면 Electron 앱의 고전적인 기본 패턴이 완성됩니다.

```typescript
import { app, BrowserWindow } from 'electron'

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit()
  }
})

app.on('activate', () => {
  // macOS에서 Dock 아이콘을 눌렀을 때 열려 있는 창이 없으면 새로 생성합니다.
  if (BrowserWindow.getAllWindows().length === 0) {
    createMainWindow()
  }
})
```

> **참고**: 시스템 트레이에 상주하는 앱(10장)을 만들 때는 Windows/Linux에서도 `window-all-closed` 리스너를 등록해 두고 `app.quit()`을 부르지 않는 방식으로 백그라운드 실행을 유지할 수 있습니다.

---

## 4.3 단일 인스턴스 잠금(`requestSingleInstanceLock`)

사용자가 바탕화면 아이콘을 실수로 두 번 누르거나, 파일 연결/딥링크로 앱을 다시 열었을 때 똑같은 앱이 두 개 실행되면 데이터베이스 충돌이나 설정 파일 덮어쓰기가 생길 수 있습니다.

`app.requestSingleInstanceLock()`을 사용하면 **앱이 단 하나의 인스턴스로만 실행되도록 보장**할 수 있습니다.

```typescript
import { app, BrowserWindow } from 'electron'

let mainWindow: BrowserWindow | null = null

const gotTheLock = app.requestSingleInstanceLock()

if (!gotTheLock) {
  // 이미 다른 인스턴스가 실행 중이므로 현재 인스턴스는 즉시 종료합니다.
  app.quit()
} else {
  app.on('second-instance', (_event, _commandLine, _workingDirectory) => {
    // 두 번째 실행 시 기존 창을 복원하고 맨 앞으로 가져옵니다.
    if (mainWindow && !mainWindow.isDestroyed()) {
      if (mainWindow.isMinimized()) {
        mainWindow.restore()
      }
      mainWindow.show()
      mainWindow.focus()
    }
  })

  app.whenReady().then(() => {
    mainWindow = createMainWindow()
  })
}
```

두 번째 인스턴스를 실행하면 기존 인스턴스에서 `second-instance` 이벤트가 발생하고, 전달되는 `commandLine` 배열을 파싱하면 딥링크(`myapp://...`)나 더블클릭한 파일 경로도 기존 창으로 넘겨줄 수 있습니다(12장에서 상세히 다룹니다).

---

## 4.4 `BrowserWindow` 핵심 옵션과 `webPreferences`

`new BrowserWindow(options)`는 앱의 창을 만드는 생성자입니다. 옵션이 매우 많지만 실무에서 자주 쓰는 핵심 옵션은 다음과 같이 정리할 수 있습니다.

| 옵션 | 설명 | 권장/실무 팁 |
| --- | --- | --- |
| `width`, `height` | 초기 창 크기(px) | 노트북 화면(1280x720)에서도 잘리지 않게 적정 크기 지정 |
| `minWidth`, `minHeight` | 최소 창 크기 제한 | 레이아웃이 깨지지 않는 최소 폭/높이 설정 |
| `show` | 생성 직후 즉시 표시 여부 | **`false`로 두고 `ready-to-show`에서 표시** |
| `backgroundColor` | HTML 로딩 전 기본 배경색 | 다크 테마 앱이라면 `#0f172a` 등 앱 배경색과 일치시킴 |
| `title` | 초기 창 제목 | HTML `<title>`이 있으면 로드 후 덮어씀 |
| `autoHideMenuBar` | Windows/Linux 메뉴바 자동 숨김 | `true` 시 `Alt` 키를 눌렀을 때만 메뉴바 표시 |
| `icon` | 창 아이콘 경로 (주로 Win/Linux) | macOS는 패키징된 앱 번들 아이콘 사용 |
| `resizable`, `maximizable` | 크기 조절 / 최대화 허용 여부 | 설정 창이나 유틸리티 창에서 `false` 활용 |

### `webPreferences` 보안 필수 기본값

`webPreferences`는 해당 창의 Renderer 프로세스 동작과 보안 경계를 결정합니다.

```typescript
webPreferences: {
  preload: join(__dirname, '../preload/index.js'),
  contextIsolation: true, // 필수: Preload와 웹 페이지 JS 컨텍스트 격리
  nodeIntegration: false, // 필수: Renderer에서 Node.js API 차단
  sandbox: true,          // 권장: Chromium OS 수준 샌드박스 활성화
  webSecurity: true       // 필수: 동일 출처 정책(SOP) 유지
}
```

> **참고**: Electron v20+부터는 `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`가 기본값이지만, 팀원과 미래의 코드를 위해 **명시적으로 적어 두는 것**이 좋은 습관입니다.

---

## 4.5 깜빡임 없는 창 표시: `ready-to-show` 패턴

`show: true`(기본값)로 창을 생성하면 HTML/CSS와 폰트가 다 렌더링되기 전에 **하얀 빈 창이 잠깐 번쩍인 뒤** 실제 화면이 나타납니다. 특히 다크 테마 앱에서는 이 깜빡임(White Flash)이 매우 거슬립니다.

해결책은 `show: false` + `backgroundColor` + `ready-to-show` 이벤트의 조합입니다.

```typescript
const win = new BrowserWindow({
  width: 1100,
  height: 760,
  show: false,
  backgroundColor: '#0f172a',
  webPreferences: {
    preload: join(__dirname, '../preload/index.js'),
    contextIsolation: true,
    nodeIntegration: false,
    sandbox: true
  }
})

// 첫 프레임 렌더링이 완료되었을 때 한 번만 호출
win.once('ready-to-show', () => {
  win.show()
})
```

### 콘텐츠 로드하기: `loadURL` vs `loadFile`

- **`win.loadURL(url)`**: 개발 환경의 Vite HMR 서버(`http://localhost:5173`)나 신뢰된 원격 주소를 로드할 때 사용합니다.
- **`win.loadFile(path)`**: 빌드된 로컬 HTML 파일(`../renderer/index.html`)을 로드할 때 사용합니다.

`app.isPackaged`와 환경 변수를 조합하면 개발/프로덕션을 안전하게 분기할 수 있습니다.

```typescript
if (!app.isPackaged && process.env['ELECTRON_RENDERER_URL']) {
  win.loadURL(process.env['ELECTRON_RENDERER_URL'])
} else {
  win.loadFile(join(__dirname, '../renderer/index.html'))
}
```

---

## 4.6 창 제어 메서드와 생명주기 이벤트

`BrowserWindow` 인스턴스는 다양한 제어 메서드와 상태 이벤트를 제공합니다.

### 자주 쓰는 제어 메서드

- `win.show()` / `win.hide()`: 창 표시 / 숨기기 (숨겨도 프로세스는 유지)
- `win.minimize()` / `win.maximize()` / `win.unmaximize()` / `win.restore()`
- `win.isMaximized()`, `win.isMinimized()`, `win.isFullScreen()`, `win.isFocused()`
- `win.getBounds()` / `win.setBounds({ x, y, width, height })`
- `win.center()`: 현재 모니터 중앙으로 이동
- `win.close()`: 닫기 시도 (`close` 이벤트 발생, 취소 가능)
- `win.destroy()`: `close` 이벤트를 건너뛰고 즉시 강제 파괴 (특수 상황에서만 사용)

### 미저장 변경사항 확인 패턴 (`close` vs `closed`)

가장 자주 쓰이는 생명주기 이벤트 조합이 `close`와 `closed`입니다.

- **`close` (닫기 직전)**: `event.preventDefault()`로 창 닫기를 **취소**할 수 있습니다. 저장하지 않은 문서가 있을 때 확인 대화상자를 띄우기 좋습니다.
- **`closed` (닫힌 직후)**: 창이 이미 파괴된 상태입니다. **참조 변수를 `null`로 비워** 메모리 누수를 방지합니다.

```typescript
import { BrowserWindow, dialog } from 'electron'

let hasUnsavedChanges = true

win.on('close', (event) => {
  if (!hasUnsavedChanges) return

  const choice = dialog.showMessageBoxSync(win, {
    type: 'warning',
    buttons: ['저장하지 않고 닫기', '취소'],
    defaultId: 1,
    cancelId: 1,
    title: '닫기 확인',
    message: '저장하지 않은 변경사항이 있습니다.',
    detail: '창을 닫으면 최근 편집 내용을 잃을 수 있습니다.'
  })

  if (choice === 1) {
    event.preventDefault() // 닫기 취소
  }
})

win.on('closed', () => {
  mainWindow = null // 가비지 컬렉션 허용
})
```

---

## 4.7 창 상태(크기·위치) 기억하기

사용자가 창을 넓혀 두고 다른 모니터에 옮겨 두었는데, 앱을 껐다 켤 때마다 원래 작은 크기로 초기화된다면 아쉽습니다. 실무에서는 `resize`/`move` 이벤트를 **디바운스(debounce)**해 저장하고, 다음 실행 시 복원합니다. (영구 파일 저장은 13장에서 `userData` + JSON으로 확장합니다.)

아래는 `windowManager.ts`로 깔끔하게 모듈화한 실전 예제입니다.

```typescript
// src/main/windowManager.ts
import { app, BrowserWindow, screen, shell } from 'electron'
import { join } from 'node:path'

export interface WindowState {
  x?: number
  y?: number
  width: number
  height: number
  isMaximized: boolean
}

const DEFAULT_STATE: WindowState = {
  width: 1100,
  height: 760,
  isMaximized: false
}

/**
 * 저장된 좌표가 현재 연결된 모니터 영역 안에 있는지 확인합니다.
 * 외장 모니터를 분리했을 때 창이 화면 밖에 숨는 문제를 예방합니다.
 */
function ensureVisibleOnScreen(state: WindowState): WindowState {
  if (state.x === undefined || state.y === undefined) {
    return state
  }

  const isVisible = screen.getAllDisplays().some((display) => {
    const area = display.workArea
    return (
      state.x! >= area.x - state.width + 100 &&
      state.x! < area.x + area.width - 100 &&
      state.y! >= area.y &&
      state.y! < area.y + area.height - 60
    )
  })

  if (!isVisible) {
    return { ...state, x: undefined, y: undefined }
  }
  return state
}

export function createMainWindow(
  savedState: Partial<WindowState> = {},
  onStateChange?: (state: WindowState) => void
): BrowserWindow {
  const initial = ensureVisibleOnScreen({
    ...DEFAULT_STATE,
    ...savedState
  })

  const win = new BrowserWindow({
    x: initial.x,
    y: initial.y,
    width: initial.width,
    height: initial.height,
    minWidth: 640,
    minHeight: 480,
    show: false,
    backgroundColor: '#0f172a',
    autoHideMenuBar: true,
    webPreferences: {
      preload: join(__dirname, '../preload/index.js'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: true
    }
  })

  if (initial.isMaximized) {
    win.maximize()
  }

  win.once('ready-to-show', () => {
    win.show()
  })

  // 창 이동/크기 조절 이벤트를 디바운스하여 과도한 쓰기를 방지합니다.
  let saveTimer: NodeJS.Timeout | undefined
  const scheduleSave = (): void => {
    if (!onStateChange || win.isDestroyed()) return
    clearTimeout(saveTimer)
    saveTimer = setTimeout(() => {
      if (win.isDestroyed()) return
      const isMaximized = win.isMaximized()
      const bounds = isMaximized ? win.getNormalBounds() : win.getBounds()
      onStateChange({
        x: bounds.x,
        y: bounds.y,
        width: bounds.width,
        height: bounds.height,
        isMaximized
      })
    }, 300)
  }

  win.on('resize', scheduleSave)
  win.on('move', scheduleSave)
  win.on('close', () => clearTimeout(saveTimer))

  // 외부 링크는 기본 브라우저로만 안전하게 엽니다.
  win.webContents.setWindowOpenHandler(({ url }) => {
    if (url.startsWith('https://')) {
      shell.openExternal(url)
    }
    return { action: 'deny' }
  })

  if (!app.isPackaged && process.env['ELECTRON_RENDERER_URL']) {
    win.loadURL(process.env['ELECTRON_RENDERER_URL'])
  } else {
    win.loadFile(join(__dirname, '../renderer/index.html'))
  }

  return win
}
```

그리고 `src/main/index.ts`는 이제 생명주기 관리에만 집중하는 매우 읽기 좋은 코드가 됩니다.

```typescript
// src/main/index.ts
import { app, BrowserWindow } from 'electron'
import { createMainWindow } from './windowManager'

let mainWindow: BrowserWindow | null = null

const gotTheLock = app.requestSingleInstanceLock()

if (!gotTheLock) {
  app.quit()
} else {
  app.on('second-instance', () => {
    if (mainWindow && !mainWindow.isDestroyed()) {
      if (mainWindow.isMinimized()) mainWindow.restore()
      mainWindow.show()
      mainWindow.focus()
    }
  })

  app.whenReady().then(() => {
    mainWindow = createMainWindow({}, (state) => {
      // 13장에서 userData 경로의 JSON 파일에 저장하도록 확장합니다.
      console.log('창 상태 변경:', state)
    })

    mainWindow.on('closed', () => {
      mainWindow = null
    })

    app.on('activate', () => {
      if (BrowserWindow.getAllWindows().length === 0) {
        mainWindow = createMainWindow()
        mainWindow.on('closed', () => {
          mainWindow = null
        })
      }
    })
  })

  app.on('window-all-closed', () => {
    if (process.platform !== 'darwin') {
      app.quit()
    }
  })
}
```

---

## 4.8 자주 하는 실수와 체크리스트

1. **`mainWindow`를 지역 변수로만 두는 실수**
   함수 내부에서 `const win = new BrowserWindow(...)`로 생성한 뒤 모듈 상위 변수에 참조를 보관하지 않으면, JavaScript 가비지 컬렉터가 창 객체를 수거하면서 **열려 있던 창이 갑자기 사라질 수 있습니다.**
2. **`win.isDestroyed()` 검사 누락**
   비동기 작업(`setTimeout`, IPC 응답, 파일 읽기)이 끝난 뒤 `win.webContents.send(...)`나 `win.focus()`를 부를 때 사용자가 이미 창을 닫았다면 `Object has been destroyed` 예외가 발생합니다. 항상 `!win.isDestroyed()`를 먼저 확인하세요.
3. **`getBounds()` vs `getNormalBounds()` 혼동**
   창이 최대화(maximized)된 상태에서 `getBounds()`를 저장하면, 다음 실행 시 최대화를 해제해도 화면 가득 찬 크기로 고정됩니다. 최대화 상태에서는 `getNormalBounds()`로 **원래 크기**를 저장해야 합니다.
4. **외장 모니터 분리 고려 누락**
   보조 모니터의 좌표 `(x: 2200, y: 100)`를 저장해 두었다가 노트북만 들고 외출하면 창이 화면 밖에 떠서 보이지 않습니다. `screen.getAllDisplays()` 검증을 꼭 넣어 두세요.

---

## 요약

- Electron 앱의 핵심 생명주기는 `app.whenReady()` → 창 생성 → (`activate` / `second-instance`) → `window-all-closed` → `before-quit` → `will-quit` → `quit` 순서로 흐릅니다.
- **macOS**는 마지막 창을 닫아도 앱을 종료하지 않고 Dock 클릭(`activate`) 시 창을 다시 여는 관례를 따르며, **Windows/Linux**는 보통 `window-all-closed`에서 `app.quit()`을 호출합니다.
- **`app.requestSingleInstanceLock()`**과 `second-instance` 이벤트를 조합하면 앱 중복 실행을 막고 기존 창을 앞으로 가져올 수 있습니다.
- `BrowserWindow`는 `show: false`, `backgroundColor`, `ready-to-show` 조합으로 **흰 화면 깜빡임 없이** 띄우며, `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true` 보안 옵션을 명시합니다.
- 창 닫기 취소(`close` + `event.preventDefault()`)와 참조 정리(`closed` + `mainWindow = null`), 그리고 `!win.isDestroyed()` 검사는 안정적인 데스크톱 앱의 기본 습관입니다.

---

## 연습문제

1. `app.whenReady()` 이전과 이후에 호출해야 하는 API가 나뉘어 있는 이유를 설명하고, `window-all-closed` 핸들러에서 `process.platform !== 'darwin'` 조건을 넣는 이유를 정리해 보세요.
2. 본문의 `src/main/index.ts`를 실행한 상태에서 **앱을 중복 실행**했을 때 어떤 동작이 일어나는지 `second-instance` 이벤트와 함께 설명하세요.
3. 창 상태를 저장할 때 `win.isMaximized()`가 `true`이면 `win.getBounds()` 대신 `win.getNormalBounds()`를 사용해야 하는 이유를 설명하세요.
4. `src/main/windowManager.ts`에 `minWidth: 640`, `minHeight: 480`을 설정하고, `win.on('maximize')`와 `win.on('unmaximize')` 이벤트를 연결해 콘솔에 상태 변화를 로그로 남겨 보세요.
5. `close` 이벤트에서 `dialog.showMessageBoxSync` 대신 비동기 `dialog.showMessageBox`를 사용하려면 `event.preventDefault()`와 `win.destroy()`를 어떻게 조합해야 할지 의사코드 또는 TypeScript 코드로 작성해 보세요.

---

📖 [◀ 이전: 3장. 멀티 프로세스 아키텍처](ch03-멀티프로세스아키텍처.md) | [목차](00-목차.md) | [다음: 5장. Preload 스크립트와 contextBridge ▶](ch05-Preload스크립트와contextBridge.md)
