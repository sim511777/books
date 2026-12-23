# 11장. 전역 상태 관리: Zustand

[◀ 이전: 10장. Context와 useReducer](ch10-Context와useReducer.md) | [📖 목차](00-목차.md) | [다음: 12장. 서버 상태와 TanStack Query](ch12-서버상태와TanStackQuery.md)

---

10장에서 확인했듯이 Context API는 특정 필드만 선택해 구독하는 **셀렉터(selector)**가 없어, 큰 상태를 공유할 때 불필요한 리렌더링을 막기 까다롭습니다. **Zustand(v5)**는 매우 가벼운 번들 크기, Provider 불필요, 깔끔한 TypeScript 추론, 그리고 셀렉터 기반의 정밀한 리렌더링 제어로 현대 React 생태계에서 가장 사랑받는 클라이언트 전역 상태 관리 라이브러리입니다.

## 학습 목표

- Zustand v5를 설치하고 TypeScript로 타입 안전한 스토어(`create<State>()(...)`)를 생성할 수 있다.
- 셀렉터와 `useShallow`를 사용해 필요한 상태가 바뀔 때만 리렌더링되도록 최적화할 수 있다.
- 슬라이스(Slice) 패턴으로 규모가 큰 스토어를 도메인별로 모듈화할 수 있다.
- `devtools` 및 `persist` 미들웨어를 TypeScript에서 올바른 순서로 조합할 수 있다.

---

## 1. 설치와 Zustand v5의 특징

```bash
npm install zustand
```

Zustand v5는 React 18 이상(`useSyncExternalStore` 내장)을 전제로 동작하며, v4에서 deprecated 되었던 일부 API가 정리되었습니다. 가장 중요한 변화는 **여러 값을 객체/배열로 반환하는 셀렉터에서 참조 비교가 엄격해졌다는 점**입니다. 따라서 여러 필드를 묶어 선택할 때는 `zustand/react/shallow`의 `useShallow`를 반드시 사용해야 합니다.

### Context vs Zustand 비교

| 항목 | Context + `useReducer` | Zustand v5 |
| :--- | :--- | :--- |
| Provider 래핑 | 필요 | 불필요 |
| 부분 구독(Selector) | 미지원 (Context 분리 필요) | 기본 지원 |
| 보일러플레이트 | 중간~높음 | 매우 낮음 |
| React 외부 접근 | 불가 | `store.getState()` / `setState()` 가능 |
| 적합한 상태 | 저빈도 DI(테마, 인증, i18n) | 고빈도 클라이언트 UI/앱 전역 상태 |

---

## 2. 첫 번째 Zustand 스토어 (TypeScript 커링 패턴)

TypeScript에서 `create`를 쓸 때는 미들웨어와의 완벽한 타입 추론을 위해 **`create<CounterState>()((set) => ...)`처럼 괄호를 한 번 더 붙이는 커링(currying) 문법**을 사용합니다.

```tsx
// src/stores/useCounterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  step: number;
  increment: () => void;
  decrement: () => void;
  setStep: (step: number) => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>()((set) => ({
  count: 0,
  step: 1,
  increment: () => set((state) => ({ count: state.count + state.step })),
  decrement: () => set((state) => ({ count: state.count - state.step })),
  setStep: (step) => set({ step }),
  reset: () => set({ count: 0, step: 1 }),
}));
```

### Provider 없이 바로 사용하기

```tsx
// src/components/Counter.tsx
import { useCounterStore } from '../stores/useCounterStore';

export function Counter() {
  // 각 원시값/함수를 개별 셀렉터로 구독
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);
  const decrement = useCounterStore((state) => state.decrement);
  const reset = useCounterStore((state) => state.reset);

  return (
    <div>
      <h2>카운트: {count}</h2>
      <div style={{ display: 'flex', gap: '8px' }}>
        <button type="button" onClick={decrement}>
          -
        </button>
        <button type="button" onClick={increment}>
          +
        </button>
        <button type="button" onClick={reset}>
          초기화
        </button>
      </div>
    </div>
  );
}
```

---

## 3. 셀렉터로 리렌더링 완벽 제어하기

Zustand의 성능 핵심은 **셀렉터(selector)**입니다. 셀렉터 없이 `const store = useCounterStore()`처럼 전체를 구독하면, `step`만 바뀌어도 `count`만 쓰는 컴포넌트까지 리렌더링됩니다.

```mermaid
flowchart LR
    S["Zustand Store { count, step, theme }"]
    S -- "state => state.count" --> C1["CountDisplay (count 변경 시만 리렌더)"]
    S -- "useShallow(s => ({ step, setStep }))" --> C2["StepControl (step 변경 시만 리렌더)"]
    S -- "state => state.increment" --> C3["IncrementButton (리렌더 안 됨)"]
```

### ❌ v5에서 주의해야 할 안티패턴

```tsx
// ❌ 매 렌더 새 객체를 반환 -> 무한 루프 경고 또는 불필요한 리렌더링 발생
const { count, step } = useCounterStore((state) => ({
  count: state.count,
  step: state.step,
}));
```

### ✅ 올바른 패턴 ①: 개별 원자(atomic) 셀렉터

```tsx
const count = useCounterStore((state) => state.count);
const step = useCounterStore((state) => state.step);
```

### ✅ 올바른 패턴 ②: `useShallow`로 여러 값 한 번에 선택

```tsx
import { useShallow } from 'zustand/react/shallow';
import { useCounterStore } from '../stores/useCounterStore';

export function StepControl() {
  const { step, setStep } = useCounterStore(
    useShallow((state) => ({
      step: state.step,
      setStep: state.setStep,
    }))
  );

  return (
    <label>
      증가 단위:
      <input
        type="number"
        min={1}
        value={step}
        onChange={(e) => setStep(Math.max(1, Number(e.target.value)))}
      />
    </label>
  );
}
```

### 실무 팁: 자주 쓰는 셀렉터 훅을 스토어 옆에 내보내기

```tsx
// src/stores/useCounterStore.ts 하단
export const useCount = () => useCounterStore((state) => state.count);
export const useStep = () => useCounterStore((state) => state.step);
export const useCounterActions = () =>
  useCounterStore(
    useShallow((state) => ({
      increment: state.increment,
      decrement: state.decrement,
      setStep: state.setStep,
      reset: state.reset,
    }))
  );
```

이렇게 추상화하면 컴포넌트는 스토어 내부 구조에 직접 결합되지 않고, 리렌더링 최적화도 팀 전체에서 자연스럽게 지켜집니다.

---

## 4. 슬라이스(Slice) 패턴으로 스토어 모듈화하기

앱이 커지면 하나의 거대한 스토어에 모든 상태와 액션을 몰아넣기 어려워집니다. **슬라이스 패턴**은 인증(`auth`), UI(`ui`) 등 도메인별 상태와 액션을 별도 파일로 작성한 뒤, 하나의 스토어로 합치는 기법입니다.

```tsx
// src/stores/slices/authSlice.ts
import type { StateCreator } from 'zustand';
import type { UiSlice } from './uiSlice';

export interface User {
  id: string;
  name: string;
  email: string;
}

export interface AuthSlice {
  user: User | null;
  login: (user: User) => void;
  logout: () => void;
}

export const createAuthSlice: StateCreator<
  AuthSlice & UiSlice,
  [],
  [],
  AuthSlice
> = (set) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null, sidebarOpen: false }),
});
```

```tsx
// src/stores/slices/uiSlice.ts
import type { StateCreator } from 'zustand';
import type { AuthSlice } from './authSlice';

export interface UiSlice {
  sidebarOpen: boolean;
  toggleSidebar: () => void;
  closeSidebar: () => void;
}

export const createUiSlice: StateCreator<
  AuthSlice & UiSlice,
  [],
  [],
  UiSlice
> = (set) => ({
  sidebarOpen: false,
  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
  closeSidebar: () => set({ sidebarOpen: false }),
});
```

```tsx
// src/stores/useAppStore.ts
import { create } from 'zustand';
import { createAuthSlice, type AuthSlice } from './slices/authSlice';
import { createUiSlice, type UiSlice } from './slices/uiSlice';

export type AppStore = AuthSlice & UiSlice;

export const useAppStore = create<AppStore>()((...args) => ({
  ...createAuthSlice(...args),
  ...createUiSlice(...args),
}));
```

`authSlice.ts`의 `logout` 액션처럼 다른 슬라이스(`sidebarOpen`)의 상태도 타입 안전하게 함께 변경할 수 있습니다.

---

## 5. `devtools`와 `persist` 미들웨어 조합하기

실무에서는 상태 변화를 Redux DevTools로 추적하는 `devtools`와, 새로고침 뒤에도 상태를 유지하는 `persist`를 함께 자주 사용합니다.

```tsx
// src/stores/usePreferencesStore.ts
import { create } from 'zustand';
import { createJSONStorage, devtools, persist } from 'zustand/middleware';

type Theme = 'light' | 'dark' | 'system';

interface PreferencesState {
  theme: Theme;
  compactMode: boolean;
  temporaryNotice: string | null;
  setTheme: (theme: Theme) => void;
  toggleCompactMode: () => void;
  setTemporaryNotice: (message: string | null) => void;
}

export const usePreferencesStore = create<PreferencesState>()(
  devtools(
    persist(
      (set) => ({
        theme: 'system',
        compactMode: false,
        temporaryNotice: null,
        // devtools 3번째 인자로 액션 이름 지정
        setTheme: (theme) => set({ theme }, false, 'preferences/setTheme'),
        toggleCompactMode: () =>
          set(
            (state) => ({ compactMode: !state.compactMode }),
            false,
            'preferences/toggleCompactMode'
          ),
        setTemporaryNotice: (message) =>
          set({ temporaryNotice: message }, false, 'preferences/setTemporaryNotice'),
      }),
      {
        name: 'app-preferences-v1',
        storage: createJSONStorage(() => localStorage),
        // 영속화할 필드만 선별 (임시 알림 문구는 제외)
        partialize: (state) => ({
          theme: state.theme,
          compactMode: state.compactMode,
        }),
        version: 1,
      }
    ),
    { name: 'PreferencesStore', enabled: import.meta.env.DEV }
  )
);
```

### 미들웨어 적용 시 주의할 점

1. **래핑 순서**: `devtools(persist(...))` 순서로 감싸야 `devtools`가 `persist` 내부의 상태 변경까지 모두 추적합니다.
2. **`partialize`로 민감/임시 데이터 제외**: 액세스 토큰이나 일시적 UI 모달 상태가 `localStorage`에 저장되지 않도록 반드시 필터링합니다.
3. **스키마 변경 시 `version` + `migrate`**: 저장된 구조가 바뀌었을 때 기존 사용자가 깨지지 않도록 마이그레이션 함수를 제공합니다.
4. **React 외부에서 접근하기**: API 인터셉터나 유틸리티 함수에서는 `usePreferencesStore.getState().theme`처럼 훅이 아닌 메서드로 값을 읽거나 쓸 수 있습니다.

> [!CAUTION]
> **서버 데이터는 Zustand에 넣지 마세요!** API 응답 캐싱, 로딩/에러 상태, 재요청, 페이지네이션 같은 **서버 상태(Server State)**를 Zustand에 수동으로 관리하면 코드가 금세 복잡해집니다. 클라이언트 UI 상태는 Zustand로, 서버 상태는 12장의 **TanStack Query**로 역할을 명확히 분리하는 것이 모던 React 아키텍처의 표준입니다.

---

## 요약

- **Zustand v5**는 Provider 없이 동작하는 가벼운 전역 상태 관리 라이브러리로, `create<T>()(...)` 커링 문법으로 TypeScript 타입을 완벽하게 추론한다.
- 불필요한 리렌더링을 막기 위해 **원자 셀렉터**를 기본으로 사용하고, 여러 값을 객체로 묶어 반환할 때는 **`useShallow`**를 반드시 사용한다.
- **슬라이스 패턴**으로 도메인별 상태와 액션을 파일 단위로 분리해 확장성 있게 관리한다.
- **`devtools` + `persist`** 미들웨어를 조합할 때는 `devtools(persist(...))` 순서와 `partialize` 옵션을 챙긴다.
- 클라이언트 UI 상태는 Zustand에, API 캐시 등 서버 상태는 다음 장의 TanStack Query에 맡기는 역할 분리가 핵심이다.

---

## 연습문제

1. **원자 셀렉터 최적화**: `usePreferencesStore`에서 `theme`만 표시하는 `<ThemeBadge />`와 `compactMode` 토글 버튼 `<CompactToggle />`을 만들고, `compactMode`를 변경할 때 `<ThemeBadge />`가 리렌더링되지 않음을 확인해 보세요.
2. **슬라이스 확장**: 본문의 `useAppStore`에 최근 방문 페이지 목록(`recentPaths: string[]`, 최대 5개 유지)을 관리하는 `historySlice`를 추가하고, `logout` 시 `recentPaths`도 함께 비워지도록 연결해 보세요.
3. **`persist` 마이그레이션 실습**: `PreferencesState`의 `version`을 `2`로 올리고, 기존 v1 데이터의 `compactMode: boolean`을 `density: 'compact' | 'comfortable'`로 변환하는 `migrate` 함수를 작성해 보세요.
4. **React 외부에서 스토어 읽기**: `fetch` 래퍼 유틸리티 함수 안에서 `useAppStore.getState().user`를 읽어 헤더에 사용자 ID를 추가하는 코드를 작성해 보세요.

---

[◀ 이전: 10장. Context와 useReducer](ch10-Context와useReducer.md) | [📖 목차](00-목차.md) | [다음: 12장. 서버 상태와 TanStack Query](ch12-서버상태와TanStackQuery.md)
