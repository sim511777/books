# 8장. TypeScript 프론트엔드와 상태 관리

📖 [◀ 이전: 7장. Electron 보안 체크리스트](ch07-Electron보안체크리스트.md) | [목차](00-목차.md) | [다음: 9장. 대화상자(dialog)와 파일 시스템 ▶](ch09-대화상자와파일시스템.md)

---

2부 앞 장들에서 Preload 브리지, IPC 통신 패턴, 보안 체크리스트까지 탄탄하게 다졌습니다. 이제 Renderer 영역에서 **React + Vite + TypeScript**로 실제 사용자 인터페이스를 설계하고, IPC 비동기 상태를 깔끔하고 안전하게 관리하는 방법을 익힙니다.

Electron 앱의 프론트엔드는 일반 웹 앱과 90% 이상 비슷하지만, **HTTP API 대신 `window.api` IPC를 호출한다는 점**과 **Main 프로세스가 네이티브 이벤트(메뉴, 단축키, 파일 변경)를 푸시한다는 점**이 다릅니다. 이 장에서는 `electron-vite`의 다중 `tsconfig` 구성부터 공유 IPC 계약 타입, 커스텀 훅 기반 비동기 상태 처리, React Error Boundary까지 실무 구조를 정리합니다.

## 8.1 `electron-vite`와 TypeScript 프로젝트 구조

Electron 프로젝트는 실행 환경이 서로 다른 세 영역(Main, Preload, Renderer)을 한 저장소에서 함께 빌드합니다. 따라서 TypeScript 설정 파일도 실행 환경에 맞게 분리해야 합니다.

```
my-electron-app/
├── electron.vite.config.ts
├── tsconfig.json               # 프로젝트 참조(Project References) 루트
├── tsconfig.node.json          # Main, Preload, shared (Node/Electron 환경)
├── tsconfig.web.json           # Renderer, preload/*.d.ts, shared (브라우저 DOM 환경)
└── src/
    ├── shared/                 # 순수 TypeScript 타입·상수 (양쪽 공유)
    │   ├── ipc.ts
    │   └── result.ts
    ├── main/                   # Main 프로세스 (Node.js + Electron)
    │   └── index.ts
    ├── preload/                # Preload 스크립트 + 전역 타입 선언
    │   ├── index.ts
    │   └── index.d.ts
    └── renderer/               # React + Vite 프론트엔드
        ├── index.html
        └── src/
            ├── main.tsx
            ├── App.tsx
            ├── components/
            │   └── ErrorBoundary.tsx
            ├── hooks/
            │   └── useNoteWorkspace.ts
            └── utils/
                └── ipcClient.ts
```

### 환경별 `tsconfig` 분리 포인트

`tsconfig.node.json`과 `tsconfig.web.json`을 분리하면 Renderer 코드에서 실수로 `import fs from 'node:fs'`를 작성했을 때 즉시 컴파일 에러가 발생해 배포 사고를 막을 수 있습니다.

```json
// tsconfig.web.json (핵심 설정)
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noEmit": true,
    "paths": {
      "@renderer/*": ["./src/renderer/src/*"],
      "@shared/*": ["./src/shared/*"]
    }
  },
  "include": [
    "src/renderer/src/**/*",
    "src/preload/index.d.ts",
    "src/shared/**/*"
  ]
}
```

> **참고**: `src/shared/` 파일은 `tsconfig.node.json`과 `tsconfig.web.json` 양쪽 모두에 포함되므로, **`electron`이나 `node:*`, 브라우저 전용 DOM 타입(`HTMLElement` 등)을 절대 import하지 마세요.** 오직 순수 TypeScript 인터페이스, 타입 별칭, 문자열 상수만 두는 것이 원칙입니다.

### `electron.vite.config.ts`에서 경로 별칭 맞추기

TypeScript의 `paths`와 Vite 번들러의 `resolve.alias`는 따로 동작하므로 `electron.vite.config.ts`에도 동일하게 설정해야 합니다.

```ts
// electron.vite.config.ts
import { resolve } from 'node:path'
import { defineConfig, externalizeDepsPlugin } from 'electron-vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  main: {
    plugins: [externalizeDepsPlugin()],
    resolve: {
      alias: {
        '@shared': resolve('src/shared')
      }
    }
  },
  preload: {
    plugins: [externalizeDepsPlugin()],
    resolve: {
      alias: {
        '@shared': resolve('src/shared')
      }
    }
  },
  renderer: {
    resolve: {
      alias: {
        '@renderer': resolve('src/renderer/src'),
        '@shared': resolve('src/shared')
      }
    },
    plugins: [react()]
  }
})
```

## 8.2 공유 IPC 계약 타입과 안전한 클라이언트 래퍼

6장에서 소개한 `IpcResult<T>` 패턴과 공유 인터페이스를 활용하면 프론트엔드 코드가 매우 견고해집니다.

```ts
// src/shared/result.ts
export interface IpcErrorInfo {
  code: string
  message: string
}

export type IpcResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: IpcErrorInfo }
```

```ts
// src/shared/ipc.ts
import type { IpcResult } from './result'

export type ThemeMode = 'light' | 'dark' | 'system'

export interface NoteSummary {
  id: string
  title: string
  filePath: string
  updatedAt: number
}

export interface NoteDetail extends NoteSummary {
  content: string
}

export interface SaveNotePayload {
  filePath?: string
  content: string
}

export interface ElectronAPI {
  app: {
    getVersion: () => Promise<string>
    getTheme: () => Promise<ThemeMode>
    setTheme: (theme: ThemeMode) => Promise<IpcResult<ThemeMode>>
  }
  notes: {
    listRecent: () => Promise<IpcResult<NoteSummary[]>>
    openDialog: () => Promise<IpcResult<NoteDetail | null>>
    save: (payload: SaveNotePayload) => Promise<IpcResult<NoteSummary | null>>
  }
  events: {
    onThemeChanged: (callback: (theme: 'light' | 'dark') => void) => () => void
    onMenuSave: (callback: () => void) => () => void
  }
}
```

### 브라우저 단독 개발·테스트를 고려한 어댑터 팁

Renderer 컴포넌트 내부에서 `window.api.notes.listRecent()`를 직접 호출해도 좋지만, UI 컴포넌트를 Storybook이나 일반 브라우저 테스트에서 열어볼 계획이 있다면 얇은 어댑터 모듈을 한 겹 두는 것도 좋은 방법입니다.

```ts
// src/renderer/src/utils/ipcClient.ts
import type { ElectronAPI } from '@shared/ipc'

export function getElectronApi(): ElectronAPI {
  if (!window.api) {
    throw new Error(
      'window.api를 찾을 수 없습니다. Preload 스크립트 설정을 확인하세요.'
    )
  }
  return window.api
}
```

## 8.3 상태 소유권 원칙: Main vs Renderer

Electron 앱에서 상태 관리가 꼬이는 가장 큰 이유는 **같은 데이터를 Main 프로세스와 Renderer 양쪽에서 제각각 수정**하기 때문입니다. 상태의 성격에 따라 "진실의 원천(Source of Truth)"을 명확히 나누어야 합니다.

| 상태 종류 | 진실의 원천 | 예시 | 동기화 방식 |
| --- | --- | --- | --- |
| 앱/OS/영속 상태 | **Main 프로세스** | 저장된 설정, 최근 파일 목록, 테마, DB 데이터, 창 최대화 여부 | Renderer는 `invoke`로 요청하고, Main이 변경 후 푸시(`webContents.send`) |
| 편집 중인 임시 상태 | **Renderer** | 입력 중인 텍스트, 커서 위치, 드래프트, 모달 열림/닫힘, 검색어 | React `useState` / Zustand 등으로 즉시 반영하고 저장 시점에 IPC 전송 |
| 파생 상태 | 계산으로 도출 | 글자 수, 미저장 변경 여부(`content !== savedContent`) | 별도 상태로 중복 저장하지 않고 `useMemo` 또는 일반 변수로 계산 |

이 원칙을 지키면 다중 창이 열려 있는 앱에서도 테마 변경이나 최근 파일 목록이 모든 창에 일관되게 반영됩니다.

## 8.4 비동기 IPC 상태 처리와 커스텀 훅 패턴

IPC 호출은 비동기이므로 항상 **초기 로딩, 성공, 취소(null), 실패** 네 가지 상태를 고려해야 합니다. 특히 컴포넌트가 언마운트된 뒤에 늦게 도착한 응답으로 상태를 업데이트하지 않도록 취소 플래그(`active`)를 두는 것이 안전합니다.

```ts
// src/renderer/src/hooks/useNoteWorkspace.ts
import { useCallback, useEffect, useState } from 'react'
import type { NoteDetail, NoteSummary } from '@shared/ipc'
import { getElectronApi } from '@renderer/utils/ipcClient'

interface WorkspaceState {
  recentNotes: NoteSummary[]
  activeNote: NoteDetail | null
  draftContent: string
  isLoading: boolean
  isSaving: boolean
  errorMessage: string | null
}

export function useNoteWorkspace() {
  const [state, setState] = useState<WorkspaceState>({
    recentNotes: [],
    activeNote: null,
    draftContent: '',
    isLoading: true,
    isSaving: false,
    errorMessage: null
  })

  // 초기 최근 파일 목록 로드
  useEffect(() => {
    let active = true
    const api = getElectronApi()

    async function loadInitial(): Promise<void> {
      try {
        const result = await api.notes.listRecent()
        if (!active) return

        if (result.ok) {
          setState((prev) => ({
            ...prev,
            recentNotes: result.data,
            isLoading: false,
            errorMessage: null
          }))
        } else {
          setState((prev) => ({
            ...prev,
            isLoading: false,
            errorMessage: result.error.message
          }))
        }
      } catch (err) {
        if (!active) return
        setState((prev) => ({
          ...prev,
          isLoading: false,
          errorMessage: err instanceof Error ? err.message : '알 수 없는 오류가 발생했습니다.'
        }))
      }
    }

    void loadInitial()
    return () => {
      active = false
    }
  }, [])

  const openNote = useCallback(async (): Promise<void> => {
    const api = getElectronApi()
    setState((prev) => ({ ...prev, isLoading: true, errorMessage: null }))

    try {
      const result = await api.notes.openDialog()
      if (!result.ok) {
        setState((prev) => ({
          ...prev,
          isLoading: false,
          errorMessage: result.error.message
        }))
        return
      }

      // 사용자가 대화상자를 취소한 경우(null)는 정상 흐름
      if (result.data === null) {
        setState((prev) => ({ ...prev, isLoading: false }))
        return
      }

      const opened = result.data
      setState((prev) => ({
        ...prev,
        activeNote: opened,
        draftContent: opened.content,
        isLoading: false
      }))
    } catch (err) {
      setState((prev) => ({
        ...prev,
        isLoading: false,
        errorMessage: err instanceof Error ? err.message : '파일을 열지 못했습니다.'
      }))
    }
  }, [])

  const saveNote = useCallback(async (): Promise<void> => {
    const api = getElectronApi()
    setState((prev) => ({ ...prev, isSaving: true, errorMessage: null }))

    try {
      const result = await api.notes.save({
        filePath: state.activeNote?.filePath,
        content: state.draftContent
      })

      if (!result.ok) {
        setState((prev) => ({
          ...prev,
          isSaving: false,
          errorMessage: result.error.message
        }))
        return
      }

      if (result.data === null) {
        setState((prev) => ({ ...prev, isSaving: false }))
        return
      }

      const saved = result.data
      setState((prev) => ({
        ...prev,
        activeNote: {
          ...saved,
          content: prev.draftContent
        },
        isSaving: false
      }))
    } catch (err) {
      setState((prev) => ({
        ...prev,
        isSaving: false,
        errorMessage: err instanceof Error ? err.message : '파일을 저장하지 못했습니다.'
      }))
    }
  }, [state.activeNote?.filePath, state.draftContent])

  // Main 프로세스의 저장 메뉴 단축키(Ctrl/Cmd+S) 푸시 이벤트 구독
  useEffect(() => {
    const api = getElectronApi()
    const unsubscribe = api.events.onMenuSave(() => {
      void saveNote()
    })
    return unsubscribe
  }, [saveNote])

  const setDraftContent = useCallback((content: string): void => {
    setState((prev) => ({ ...prev, draftContent: content }))
  }, [])

  const isDirty = state.activeNote
    ? state.draftContent !== state.activeNote.content
    : state.draftContent.length > 0

  return {
    ...state,
    isDirty,
    openNote,
    saveNote,
    setDraftContent
  }
}
```

> **참고**: `useEffect` 내부에서 `onMenuSave`를 구독할 때 의존성 배열에 `saveNote`를 넣으면 최신 `draftContent` 클로저를 참조할 수 있고, `saveNote`가 바뀔 때마다 이전 리스너가 `unsubscribe`되어 중복 실행이 일어나지 않습니다.

## 8.5 Error Boundary와 전역 에러 처리

React 컴포넌트 렌더링 중 예외가 발생하면 기본 동작으로 **화면 전체가 흰 백지(White Screen of Death)**로 변합니다. 데스크톱 앱에서는 이런 현상이 매우 치명적으로 보이므로, 최상위에 **Error Boundary**를 배치해 복구 가능한 폴백 UI를 제공해야 합니다.

```tsx
// src/renderer/src/components/ErrorBoundary.tsx
import { Component, type ErrorInfo, type ReactNode } from 'react'

interface Props {
  children: ReactNode
}

interface State {
  hasError: boolean
  message: string
}

export class ErrorBoundary extends Component<Props, State> {
  public state: State = {
    hasError: false,
    message: ''
  }

  public static getDerivedStateFromError(error: Error): State {
    return {
      hasError: true,
      message: error.message || '화면을 표시하는 중 문제가 발생했습니다.'
    }
  }

  public componentDidCatch(error: Error, errorInfo: ErrorInfo): void {
    // 실제 앱에서는 IPC로 Main 로거(electron-log 등)에 전달합니다.
    console.error('[ErrorBoundary]', error, errorInfo.componentStack)
  }

  private handleReset = (): void => {
    this.setState({ hasError: false, message: '' })
  }

  public render(): ReactNode {
    if (this.state.hasError) {
      return (
        <main style={{ padding: '2rem', fontFamily: 'sans-serif' }}>
          <h1>앱 화면에 오류가 발생했습니다</h1>
          <p>{this.state.message}</p>
          <button type="button" onClick={this.handleReset}>
            다시 시도
          </button>
          <button
            type="button"
            onClick={() => window.location.reload()}
            style={{ marginLeft: '0.5rem' }}
          >
            화면 새로고침
          </button>
        </main>
      )
    }

    return this.props.children
  }
}
```

> **주의**: Error Boundary는 **렌더링, 생명주기 메서드, 생성자**에서 발생한 동기 에러만 잡아냅니다. `onClick` 핸들러나 `async`/`await` IPC 호출에서 발생한 예외는 잡지 못하므로, 비동기 작업은 8.4절의 커스텀 훅처럼 `try/catch`와 `errorMessage` 상태로 직접 처리해야 합니다.

### `main.tsx`에 Error Boundary 연결하기

```tsx
// src/renderer/src/main.tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import { ErrorBoundary } from './components/ErrorBoundary'

const rootElement = document.getElementById('root')
if (!rootElement) {
  throw new Error('#root 엘리먼트를 찾을 수 없습니다.')
}

createRoot(rootElement).render(
  <StrictMode>
    <ErrorBoundary>
      <App />
    </ErrorBoundary>
  </StrictMode>
)
```

### 앱 규모가 커질 때의 상태 관리 라이브러리 선택

| 앱 규모 / 특성 | 권장 도구 | 특징 |
| --- | --- | --- |
| 소규모 (창 1개, 화면 단순) | React `useState` / `useReducer` / Context | 별도 의존성 없이 충분 |
| 중규모 (패널·탭·설정 다수) | **Zustand** | 보일러플레이트가 적고, React 외부(IPC 이벤트 콜백)에서도 `store.getState()`로 간편하게 갱신 가능 |
| 대규모 비동기 캐시 중심 | TanStack Query | 캐싱·재시도·무효화 규칙이 복잡할 때 유리 |

특히 **Zustand**는 IPC 푸시 이벤트(`window.api.events.onThemeChanged`)를 구독한 뒤 컴포넌트 리렌더링 의존성 문제 없이 스토어 액션을 바로 호출할 수 있어 Electron 앱에서 매우 인기가 높습니다.

## 요약

- `electron-vite` 프로젝트는 `tsconfig.node.json`(Main/Preload)과 `tsconfig.web.json`(Renderer)을 분리해 실행 환경에 맞지 않는 모듈 import를 컴파일 타임에 차단합니다.
- `src/shared/` 디렉터리에는 Node.js/Electron/DOM에 의존하지 않는 순수 TypeScript 타입과 상수만 둡니다.
- 영속·OS 상태는 Main 프로세스가 진실의 원천으로 관리하고, 편집 중인 UI 임시 상태는 Renderer에서 관리하며, 계산 가능한 값은 파생 상태로 둡니다.
- 비동기 IPC 호출은 초기 로딩, 성공, 취소(`null`), 실패 상태를 명확히 구분하고, 언마운트 이후 상태 업데이트를 방지합니다.
- React `ErrorBoundary`로 렌더링 에러 시 백지 화면 대신 복구 UI를 표시하고, 비동기 IPC 에러는 `try/catch`와 `IpcResult<T>`로 분리해 처리합니다.

## 연습문제

1. `tsconfig.web.json`의 `include`에 `src/main/**/*`을 넣으면 어떤 문제가 발생하는지 설명해 보세요.
2. 사용자가 파일 열기 대화상자에서 "취소"를 눌렀을 때 에러(`ok: false`)가 아니라 `{ ok: true, data: null }`로 표현하는 것이 왜 UI 처리에 유리한지 설명해 보세요.
3. `useNoteWorkspace` 훅에서 `window.api.events.onThemeChanged` 이벤트를 구독해 현재 적용된 테마(`'light' | 'dark'`)를 상태로 관리하는 `useAppTheme` 커스텀 훅을 작성해 보세요.
4. `ErrorBoundary`가 `async` IPC 호출 내부에서 발생한 `throw new Error(...)`를 잡지 못하는 이유를 설명하고, 이를 사용자에게 안전하게 보여 주는 패턴을 제시해 보세요.
5. `useNoteWorkspace`에서 `isDirty`가 `true`인 상태로 `openNote()`를 호출할 때 사용자에게 확인을 받도록 개선하는 아이디어를 설계해 보세요.

---

📖 [◀ 이전: 7장. Electron 보안 체크리스트](ch07-Electron보안체크리스트.md) | [목차](00-목차.md) | [다음: 9장. 대화상자(dialog)와 파일 시스템 ▶](ch09-대화상자와파일시스템.md)
