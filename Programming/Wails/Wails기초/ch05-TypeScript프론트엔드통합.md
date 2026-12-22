# 5장. TypeScript 프론트엔드 통합

📖 [◀ 이전: 4장. Go–프론트엔드 바인딩 기초](ch04-Go프론트엔드바인딩기초.md) | [목차](00-목차.md) | [다음: 6장. Wails 런타임(Runtime) API ▶](ch06-Wails런타임API.md)

---

4장에서는 Go 구조체의 메서드를 프론트엔드에 노출하고, Wails가 `wailsjs/go` 아래에 자동 생성하는 TypeScript 타입과 호출 래퍼 함수를 살펴보았습니다. 이제 실제 데스크톱 앱다운 UI를 구성할 차례입니다. Wails v2의 큰 강점 중 하나는 특정 프론트엔드 프레임워크를 강제하지 않는다는 점입니다. 표준 웹 빌드 도구인 Vite를 기반으로 바닐라 TypeScript는 물론 React, Vue, Svelte 등 익숙한 스택을 그대로 연결할 수 있습니다.

이 장에서는 `wails.json`과 Vite 설정을 연결해 TypeScript 개발 환경을 깔끔하게 구성하는 방법부터, React·바닐라 TypeScript에서의 실전 바인딩 호출 패턴, 로딩·에러·중복 요청을 안전하게 다루는 상태 관리 기법, 그리고 실무에서 자주 부딪히는 타입 불일치와 핫 리로드 함정까지 단계별로 살펴봅니다.

---

## 5.1 Wails 프론트엔드 아키텍처와 Vite 통합

Wails는 프론트엔드를 단순한 정적 자산(HTML, CSS, JS) 묶음으로 취급합니다. 개발 모드(`wails dev`)에서는 프론트엔드 개발 서버(대부분 Vite)를 프록시로 연결해 빠른 HMR(Hot Module Replacement)을 제공하고, 프로덕션 빌드(`wails build`)에서는 `frontend/dist`에 생성된 결과물을 Go 바이너리의 `embed.FS`에 포함시킵니다.

### `wails.json`에서 프론트엔드 워크플로 연결하기

Wails가 프론트엔드 패키지를 설치하고, 빌드하고, 개발 서버를 띄우는 기준이 바로 프로젝트 루트의 `wails.json`입니다.

```json
{
  "$schema": "https://wails.io/schemas/config.v2.json",
  "name": "note-desktop",
  "outputfilename": "note-desktop",
  "frontend:install": "npm install",
  "frontend:build": "npm run build",
  "frontend:dev:watcher": "npm run dev",
  "frontend:dev:serverUrl": "auto",
  "author": {
    "name": "Wails Reader",
    "email": "reader@example.com"
  }
}
```

각 필드의 역할은 다음과 같습니다.

| 필드 | 역할 | 자주 쓰는 값 예시 |
| :--- | :--- | :--- |
| `frontend:install` | 최초 실행 또는 의존성 변경 시 패키지 설치 명령 | `npm install`, `pnpm install` |
| `frontend:build` | 프로덕션 번들 생성 명령(`frontend/dist` 출력) | `npm run build` |
| `frontend:dev:watcher` | `wails dev` 시 백그라운드로 실행할 개발 서버 명령 | `npm run dev` |
| `frontend:dev:serverUrl` | 개발 서버 주소(`auto`면 표준 출력에서 포트 자동 감지) | `auto`, `http://localhost:5173` |

> **참고**: `pnpm`이나 `bun`을 사용할 때도 동일한 방식으로 `frontend:install`, `frontend:build`, `frontend:dev:watcher`만 교체하면 됩니다. 다만 팀원과 환경을 맞출 때는 `package-lock.json` 또는 `pnpm-lock.yaml` 중 하나만 커밋하세요.

### Vite 설정과 TypeScript 경로 별칭(`tsconfig.json`)

Wails가 생성한 `wailsjs` 폴더는 기본적으로 `frontend/wailsjs` 위치에 놓입니다. 깊은 컴포넌트 폴더에서 `../../../wailsjs/go/main/App`처럼 상대 경로로 임포트하면 코드가 쉽게 지저분해집니다. `vite.config.ts`와 `tsconfig.json`에 경로 별칭(`@wails`)을 등록해 두면 훨씬 깔끔하게 관리할 수 있습니다.

먼저 `frontend/tsconfig.json`을 구성합니다.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@wails/*": ["wailsjs/*"]
    }
  },
  "include": ["src", "wailsjs"]
}
```

다음으로 `frontend/vite.config.ts`에도 동일한 별칭을 지정합니다.

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'node:path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
      '@wails': path.resolve(__dirname, 'wailsjs'),
    },
  },
  server: {
    port: 5173,
    strictPort: false,
  },
  build: {
    outDir: 'dist',
    emptyOutDir: true,
    target: 'es2022',
  },
});
```

`tsconfig.json`의 `include`에 `"wailsjs"`가 빠져 있으면 에디터는 경고를 내지 않아도 타입 검사(`tsc --noEmit`)에서 누락될 수 있습니다. 또한 `strict: true`를 켜 두면 Go 바인딩에서 넘어온 `null`이나 선택적 필드를 컴파일 단계에서 미리 걸러낼 수 있습니다.

> **참고**: `frontend/package.json`의 `build` 스크립트를 `"tsc --noEmit && vite build"`로 설정해 두면, `wails build` 시점에 TypeScript 타입 오류가 있는 채로 바이너리가 생성되는 일을 막을 수 있습니다.

---

## 5.2 프레임워크별 구성 비교와 선택 기준

Wails는 공식 템플릿으로 바닐라 TS, React, Vue, Svelte 등을 제공합니다. 어떤 선택이 적합한지 프로젝트 규모와 팀 경험에 따라 비교해 보겠습니다.

| 기준 | 바닐라 TS | React + TS | Vue 3 + TS | Svelte + TS |
| :--- | :--- | :--- | :--- | :--- |
| 번들 크기 | 매우 작음 | 중간 | 작음~중간 | 매우 작음 |
| 초기 학습 곡선 | 낮음 | 중간 | 낮음~중간 | 낮음 |
| 상태 관리 생태계 | 직접 설계 필요 | 매우 풍부(Zustand, Redux 등) | 공식 Pinia 제공 | 내장 스토어/룬 제공 |
| 추천 용도 | 간단한 유틸리티, 빠른 도구 | 복잡한 대시보드, 다화면 업무 앱 | 폼·목록 중심 사내 도구 | 가벼운 상주 앱, 개인 도구 |

### 권장 디렉터리 구조

프레임워크와 무관하게 Wails 호출 코드는 UI 컴포넌트 곳곳에 흩어 두지 않고 `src/services/` 또는 `src/api/` 계층에 모아 두는 것이 좋습니다.

```text
frontend/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── wailsjs/                 # Wails 자동 생성 (직접 수정 금지)
│   ├── go/
│   │   ├── main/
│   │   │   ├── App.d.ts
│   │   │   └── App.js
│   │   └── models.ts
│   └── runtime/
│       ├── runtime.d.ts
│       └── runtime.js
└── src/
    ├── main.tsx             # 앱 진입점
    ├── App.tsx
    ├── services/
    │   └── noteApi.ts       # Go 바인딩 래핑 및 에러 변환
    ├── hooks/
    │   └── useNotes.ts      # 상태 관리 및 비동기 호출 훅
    ├── components/
    │   ├── NoteList.tsx
    │   └── NoteEditor.tsx
    └── types/
        └── ui.ts            # 프론트엔드 전용 UI 상태 타입
```

이처럼 `wailsjs`를 직접 임포트하는 곳을 `services/`로 한정해 두면, 나중에 Go 메서드 시그니처가 바뀌거나 테스트용 목(Mock) 데이터를 주입해야 할 때 수정 범위가 한 파일로 줄어듭니다.

---

## 5.3 React + TypeScript 실전 통합 예제

이 절에서는 간단한 메모 앱을 예로 들어 Go 백엔드, 자동 생성된 TypeScript 모델, 서비스 래퍼, React 커스텀 훅이 어떻게 맞물려 돌아가는지 살펴봅니다.

### Go 백엔드 구조체와 바인딩 메서드

`app.go`에 메모 데이터 구조체와 CRUD 메서드를 정의합니다.

```go
package main

import (
	"context"
	"errors"
	"strings"
	"sync"
	"time"
)

type Note struct {
	ID        int       `json:"id"`
	Title     string    `json:"title"`
	Content   string    `json:"content"`
	UpdatedAt time.Time `json:"updatedAt"`
}

type NoteInput struct {
	Title   string `json:"title"`
	Content string `json:"content"`
}

type App struct {
	ctx    context.Context
	mu     sync.RWMutex
	nextID int
	notes  []Note
}

func NewApp() *App {
	return &App{
		nextID: 2,
		notes: []Note{
			{
				ID:        1,
				Title:     "Wails 학습 노트",
				Content:   "Go 백엔드와 TypeScript 프론트엔드를 연동합니다.",
				UpdatedAt: time.Now(),
			},
		},
	}
}

func (a *App) startup(ctx context.Context) {
	a.ctx = ctx
}

func (a *App) ListNotes() []Note {
	a.mu.RLock()
	defer a.mu.RUnlock()

	result := make([]Note, len(a.notes))
	copy(result, a.notes)
	return result
}

func (a *App) CreateNote(input NoteInput) (Note, error) {
	title := strings.TrimSpace(input.Title)
	if title == "" {
		return Note{}, errors.New("제목은 비워 둘 수 없습니다")
	}

	a.mu.Lock()
	defer a.mu.Unlock()

	note := Note{
		ID:        a.nextID,
		Title:     title,
		Content:   input.Content,
		UpdatedAt: time.Now(),
	}
	a.nextID++
	a.notes = append(a.notes, note)
	return note, nil
}
```

`wails dev` 또는 `wails generate module`을 실행하면 `frontend/wailsjs/go/models.ts`에 `main.Note`와 `main.NoteInput` 클래스가, `App.d.ts`에 `ListNotes(): Promise<Array<main.Note>>`와 `CreateNote(arg1: main.NoteInput): Promise<main.Note>` 시그니처가 자동으로 생성됩니다.

### 서비스 래퍼 계층 작성하기

`frontend/src/services/noteApi.ts`에서 자동 생성된 함수를 감싸고, Go에서 반환된 에러를 일관된 형태로 정규화합니다.

```ts
import { CreateNote, ListNotes } from '@wails/go/main/App';
import { main } from '@wails/go/models';

export type Note = main.Note;
export type NoteInput = Pick<main.NoteInput, 'title' | 'content'>;

function toErrorMessage(err: unknown): string {
  if (typeof err === 'string') return err;
  if (err instanceof Error) return err.message;
  return '알 수 없는 오류가 발생했습니다.';
}

export const noteApi = {
  async list(): Promise<Note[]> {
    try {
      return await ListNotes();
    } catch (err) {
      throw new Error(toErrorMessage(err));
    }
  },

  async create(input: NoteInput): Promise<Note> {
    try {
      const payload = main.NoteInput.createFrom(input);
      return await CreateNote(payload);
    } catch (err) {
      throw new Error(toErrorMessage(err));
    }
  },
};
```

여기서 핵심은 `main.NoteInput.createFrom(input)`입니다. Wails가 생성하는 모델은 일반 인터페이스가 아니라 `convertValues` 메서드를 가진 TypeScript **클래스**입니다. 중첩 구조체나 `time.Time` 같은 타입을 포함할 때는 `createFrom`을 호출해 인스턴스로 변환해야 직렬화 시점의 미묘한 문제를 피할 수 있습니다.

### React 커스텀 훅으로 비동기 상태 관리하기

이제 `frontend/src/hooks/useNotes.ts`에서 목록 조회, 생성, 로딩, 에러 상태를 캡슐화합니다.

```ts
import { useCallback, useEffect, useState } from 'react';
import { noteApi, type Note, type NoteInput } from '@/services/noteApi';

export function useNotes() {
  const [notes, setNotes] = useState<Note[]>([]);
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const reload = useCallback(async () => {
    setLoading(true);
    setError(null);
    try {
      const data = await noteApi.list();
      setNotes(data);
    } catch (err) {
      setError(err instanceof Error ? err.message : String(err));
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    void reload();
  }, [reload]);

  const addNote = useCallback(async (input: NoteInput) => {
    setSaving(true);
    setError(null);
    try {
      const created = await noteApi.create(input);
      setNotes((prev) => [...prev, created]);
      return created;
    } catch (err) {
      const message = err instanceof Error ? err.message : String(err);
      setError(message);
      throw new Error(message);
    } finally {
      setSaving(false);
    }
  }, []);

  return { notes, loading, saving, error, reload, addNote };
}
```

컴포넌트(`App.tsx`)는 이제 Go 바인딩의 세부 사항을 전혀 모른 채 `notes`, `loading`, `saving`, `error`, `addNote`만으로 깔끔한 UI를 그릴 수 있습니다.

---

## 5.4 바닐라 TypeScript와 DOM 상태 관리 패턴

가벼운 유틸리티 앱을 만든다면 React 없이 바닐라 TypeScript만으로도 충분히 유지보수 가능한 코드를 작성할 수 있습니다. 핵심은 **단방향 상태 갱신 함수**와 **명확한 DOM 참조 관리**, 그리고 **이벤트 위임**입니다.

```ts
// frontend/src/main.ts
import { noteApi, type Note } from './services/noteApi';

interface AppState {
  notes: Note[];
  loading: boolean;
  error: string | null;
}

const state: AppState = {
  notes: [],
  loading: false,
  error: null,
};

const appEl = document.querySelector<HTMLDivElement>('#app');
if (!appEl) {
  throw new Error('#app 루트 요소를 찾을 수 없습니다.');
}

function escapeHtml(text: string): string {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

function render(): void {
  const statusHtml = state.loading
    ? '<p class="status">불러오는 중...</p>'
    : state.error
      ? `<p class="error">${escapeHtml(state.error)}</p>`
      : '';

  const itemsHtml = state.notes
    .map(
      (n) => `
      <li class="note-item" data-id="${n.id}">
        <strong>${escapeHtml(n.title)}</strong>
        <p>${escapeHtml(n.content)}</p>
      </li>`
    )
    .join('');

  appEl.innerHTML = `
    <main class="container">
      <h1>메모 목록</h1>
      ${statusHtml}
      <form id="note-form">
        <input id="note-title" name="title" placeholder="제목을 입력하세요" required />
        <button type="submit">추가</button>
      </form>
      <ul id="note-list">${itemsHtml}</ul>
    </main>
  `;
}

appEl.addEventListener('submit', async (event) => {
  event.preventDefault();
  const form = event.target as HTMLFormElement;
  if (form.id !== 'note-form') return;

  const input = form.querySelector<HTMLInputElement>('#note-title');
  const title = input?.value.trim() ?? '';
  if (!title) return;

  state.error = null;
  try {
    const created = await noteApi.create({ title, content: '' });
    state.notes = [...state.notes, created];
    render();
  } catch (err) {
    state.error = err instanceof Error ? err.message : String(err);
    render();
  }
});

async function bootstrap(): Promise<void> {
  state.loading = true;
  render();
  try {
    state.notes = await noteApi.list();
  } catch (err) {
    state.error = err instanceof Error ? err.message : String(err);
  } finally {
    state.loading = false;
    render();
  }
}

void bootstrap();
```

바닐라 TS에서 `innerHTML`을 사용할 때는 Go에서 내려온 사용자 입력 문자열을 반드시 `escapeHtml`로 이스케이프해야 합니다. 데스크톱 웹뷰라도 XSS 취약점이 발생하면 Wails 런타임 API 전체가 노출될 수 있기 때문입니다. (보안 원칙은 15장에서 자세히 다룹니다.)

---

## 5.5 프론트엔드 상태 관리와 비동기 호출 패턴

Wails 바인딩 호출은 로컬 IPC를 거치므로 일반 HTTP API보다 훨씬 빠르지만, 여전히 **비동기 `Promise`**입니다. 디스크 I/O나 외부 네트워크 요청을 수행하는 Go 메서드를 호출할 때는 다음 패턴을 적용해야 UI가 매끄럽게 동작합니다.

### 중복 요청 방지와 요청 순서 역전(Race Condition) 해결

사용자가 검색어를 빠르게 입력하면 첫 번째 검색 응답이 두 번째 검색 응답보다 늦게 도착해 화면을 덮어쓸 수 있습니다. Go 바인딩 호출에는 `AbortController`를 직접 넘길 수 없으므로, **요청 ID(Sequence Counter)**와 **디바운싱(Debouncing)**을 함께 사용하는 것이 실용적입니다.

```ts
import { useEffect, useRef, useState } from 'react';

export function useDebouncedSearch<T>(
  query: string,
  fetcher: (q: string) => Promise<T[]>,
  delayMs = 200
) {
  const [results, setResults] = useState<T[]>([]);
  const [searching, setSearching] = useState(false);
  const requestIdRef = useRef(0);

  useEffect(() => {
    const timer = window.setTimeout(async () => {
      const currentId = ++requestIdRef.current;
      setSearching(true);
      try {
        const data = await fetcher(query);
        if (currentId === requestIdRef.current) {
          setResults(data);
        }
      } finally {
        if (currentId === requestIdRef.current) {
          setSearching(false);
        }
      }
    }, delayMs);

    return () => window.clearTimeout(timer);
  }, [query, fetcher, delayMs]);

  return { results, searching };
}
```

### 명시적 비동기 상태 유니온 타입

`loading`, `error`, `data`를 별도 boolean/nullable 상태로 두면 "로딩 중이면서 에러도 있는" 불가능한 상태가 생길 수 있습니다. 판별 유니온(Discriminated Union) 타입으로 상태 전이를 명확히 표현하세요.

```ts
export type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };
```

| 패턴 | 장점 | 주의할 점 |
| :--- | :--- | :--- |
| 판별 유니온(`AsyncState<T>`) | 불가능한 UI 상태를 타입 수준에서 차단 | 상태 전환 코드를 깔끔히 유지해야 함 |
| 요청 ID + 디바운스 | 빠른 입력 시 오래된 응답 무시 | Go 쪽 무거운 작업 취소는 7장 이벤트 시스템과 결합 |
| 낙관적 업데이트(Optimistic UI) | 체크박스·정렬 등에서 즉각 반응 | Go 호출 실패 시 반드시 이전 상태로 롤백 |

---

## 5.6 개발 환경에서의 흔한 함정과 해결책

실무에서 Wails + TypeScript 조합을 처음 구성할 때 가장 자주 겪는 문제를 정리했습니다.

1. **`Cannot find module '@wails/go/main/App'` 오류**
   - `wailsjs` 폴더는 `wails dev`, `wails build`, 또는 `wails generate module`을 실행해야 생성됩니다. 새 클론 직후에는 `wails generate module`을 먼저 한 번 실행하세요.
2. **Go 구조체 필드명과 TypeScript 프로퍼티명 불일치**
   - Wails는 Go 구조체의 `json` 태그를 기준으로 TypeScript 모델을 만듭니다. `json:"updated_at"`으로 바꿨다면 `wails generate module`로 모델을 재생성하고, `tsc --noEmit`으로 깨진 참조를 모두 잡으세요.
3. **Go 슬라이스 `nil`이 JavaScript에서 `null`로 넘어오는 문제**
   - Go에서 초기화하지 않은 `var items []Note`를 반환하면 JSON 직렬화 시 `null`이 됩니다. 프론트엔드에서 `.map()`을 호출하다 런타임 에러가 나지 않도록 Go 메서드에서 항상 빈 슬라이스(`make([]Note, 0)`)를 반환하세요.
4. **일반 브라우저에서 `localhost:5173` 직접 열기**
   - Vite 서버 주소만 브라우저로 열면 `window.go` 객체가 주입되지 않아 바인딩 호출이 실패합니다. 반드시 `wails dev`가 띄운 데스크톱 창이나, Wails가 프록시하는 URL(`http://localhost:34115` 등)을 사용해야 합니다.

> **참고**: `frontend/wailsjs`를 Git에 커밋할지 여부는 팀 정책에 따라 다릅니다. CI에서 Go와 Node를 모두 돌려 `wails build`를 수행한다면 `.gitignore`에 포함해도 되지만, 프론트엔드 개발자가 Go 없이도 타입 검사만 돌리고 싶다면 커밋해 두는 편이 편리합니다.

---

## 요약

- `wails.json`의 `frontend:install`, `frontend:build`, `frontend:dev:watcher`, `frontend:dev:serverUrl`로 Vite 기반 프론트엔드와 Wails CLI를 연결합니다.
- `tsconfig.json`과 `vite.config.ts`에 `@wails` 경로 별칭을 설정하고 `strict: true` 및 `tsc --noEmit` 검사를 빌드 파이프라인에 포함하세요.
- 자동 생성된 `wailsjs/go` 호출은 `src/services/` 계층에 모아 두고, 에러 메시지와 `createFrom` 변환을 한곳에서 처리합니다.
- React는 커스텀 훅으로, 바닐라 TS는 단방향 `render()`와 HTML 이스케이프·이벤트 위임으로 구조를 깔끔하게 유지합니다.
- 비동기 IPC 호출에는 판별 유니온(`AsyncState<T>`), 디바운싱, 요청 ID 패턴을 적용하고 Go에서 `nil` 슬라이스 대신 빈 슬라이스를 반환하세요.

---

## 연습문제

1. **경로 별칭 구성**: 기존 Wails 프로젝트의 `tsconfig.json`과 `vite.config.ts`에 `@wails/*` 별칭을 추가하고, `package.json`의 `build` 스크립트에 `tsc --noEmit`이 먼저 실행되도록 수정한 뒤 `wails build`를 검증해 보세요.
2. **서비스 계층 분리**: 5.3절의 `noteApi`에 `DeleteNote(id int) error`와 `UpdateNote(id int, input NoteInput) (Note, error)` Go 메서드를 추가하고, `noteApi.ts`와 `useNotes.ts`까지 연결해 보세요.
3. **바닐라 TS XSS 방어 실험**: 5.4절 코드에서 `<script>` 또는 `<img src=x onerror=alert(1)>` 문자열을 메모 제목으로 추가해 보고, `escapeHtml`이 있을 때와 없을 때의 차이를 확인하세요.
4. **Race Condition 재현 및 해결**: Go 백엔드에 검색어 길이에 반비례하는 `time.Sleep`을 넣어 지연된 검색 API를 만든 뒤, `useDebouncedSearch` 훅의 요청 ID 검사를 제거했을 때와 유지했을 때 결과가 어떻게 달라지는지 비교하세요.
5. **설계 문제**: 중규모 데스크톱 앱에서 React의 전역 상태가 필요할 때, 모든 Go 바인딩 데이터를 전역 스토어에 저장하는 방식과 필요한 화면에서만 커스텀 훅으로 조회하는 방식의 장단점을 정리해 보세요.

---

📖 [◀ 이전: 4장. Go–프론트엔드 바인딩 기초](ch04-Go프론트엔드바인딩기초.md) | [목차](00-목차.md) | [다음: 6장. Wails 런타임(Runtime) API ▶](ch06-Wails런타임API.md)
