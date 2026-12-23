# 부록: 빠른 참조 및 트러블슈팅 가이드

[◀ 이전: 18장. 실전 프로젝트: 칸반 보드](ch18-실전프로젝트_칸반보드.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 자주 찾아보는 React 19 훅 치트시트, React용 TypeScript 유틸리티 타입 정리, 흔한 에러 메시지와 해결 방법, 그리고 공식 참고 자료를 한눈에 볼 수 있도록 정리했습니다.

---

## A. React 19 훅 치트시트

| 훅 | 시그니처 / 반환값 | 주요 용도 |
| --- | --- | --- |
| `useState` | `[state, setState] = useState(init)` | 컴포넌트 로컬 상태 관리 |
| `useReducer` | `[state, dispatch] = useReducer(reducer, init)` | 복잡한 상태 전이 로직 분리 |
| `useEffect` | `useEffect(() => { return cleanup }, deps)` | 외부 시스템(구독, 타이머, DOM) 동기화 |
| `useLayoutEffect` | `useLayoutEffect(setup, deps)` | 페인트 직전 DOM 레이아웃 측정/보정 |
| `useRef` | `const ref = useRef<T>(init)` | DOM 참조 또는 리렌더링 없는 가변 값 보관 |
| `useContext` / `use` | `const value = use(MyContext)` | Context 구독 (`use`는 조건문 내부 및 Promise에서도 사용 가능) |
| `useMemo` | `const val = useMemo(() => compute(), deps)` | 비용 큰 파생 값 메모이제이션 |
| `useCallback` | `const fn = useCallback((...) => ..., deps)` | 함수 참조 안정성 유지 |
| `useId` | `const id = useId()` | SSR 안전한 접근성용 고유 ID 생성 |
| `useTransition` | `[isPending, startTransition] = useTransition()` | 비긴급 상태 업데이트 및 React 19 async Action |
| `useDeferredValue` | `const deferred = useDeferredValue(val, init?)` | 전달받은 값의 파생 렌더링 지연 |
| `useOptimistic` | `[optState, addOpt] = useOptimistic(state, updater)` | 비동기 작업 중 낙관적 UI 표시 및 자동 롤백 |
| `useActionState` | `[state, formAction, isPending] = useActionState(fn, init)` | Form Action의 반환 상태와 pending 관리 |
| `useFormStatus` | `{ pending, data, method, action } = useFormStatus()` | 상위 `<form>`의 제출 상태 조회 (`react-dom`) |

> [!TIP]
> React 19부터는 함수 컴포넌트가 `ref`를 일반 prop으로 직접 받을 수 있어 대부분의 경우 `forwardRef`가 필요 없습니다.

---

## B. React용 TypeScript 유틸리티 타입

| 타입 | 설명 | 예시 |
| --- | --- | --- |
| `ReactNode` | 렌더링 가능한 모든 값(문자열, 숫자, 요소, 배열, `null`) | `children: ReactNode` |
| `ReactElement` | JSX 요소 객체만 허용 | `icon: ReactElement` |
| `ComponentProps<'button'>` | 네이티브 HTML 요소의 모든 props 상속 | `type BtnProps = ComponentProps<'button'>` |
| `ComponentProps<typeof Card>` | 커스텀 컴포넌트의 props 타입 추출 | `type CardProps = ComponentProps<typeof Card>` |
| `ChangeEvent<HTMLInputElement>` | 입력 변경 이벤트 타입 | `onChange: (e: ChangeEvent<HTMLInputElement>) => void` |
| `FormEvent<HTMLFormElement>` | 폼 제출 이벤트 타입 | `onSubmit: (e: FormEvent<HTMLFormElement>) => void` |
| `KeyboardEvent<HTMLElement>` | 키보드 이벤트 타입 | `onKeyDown: (e: KeyboardEvent<HTMLElement>) => void` |
| `MouseEvent<HTMLButtonElement>` | 클릭 이벤트 타입 | `onClick: (e: MouseEvent<HTMLButtonElement>) => void` |
| `CSSProperties` | 인라인 style 객체 타입 | `style?: CSSProperties` |
| `Dispatch<SetStateAction<T>>` | `useState` setter 함수 타입 | `setOpen: Dispatch<SetStateAction<boolean>>` |
| `RefObject<HTMLDivElement \| null>` | DOM ref 객체 타입 (React 19) | `containerRef: RefObject<HTMLDivElement \| null>` |

### 자주 쓰는 범용 Props 패턴

```tsx
import type { ComponentProps, ReactNode } from 'react';

// 네이티브 버튼 속성을 모두 상속하면서 커스텀 prop만 추가
interface ActionButtonProps extends ComponentProps<'button'> {
  variant?: 'primary' | 'secondary' | 'danger';
  loading?: boolean;
  children: ReactNode;
}

export function ActionButton({
  variant = 'primary',
  loading = false,
  disabled,
  children,
  ...rest
}: ActionButtonProps) {
  return (
    <button
      type="button"
      disabled={disabled || loading}
      data-variant={variant}
      {...rest}
    >
      {loading ? '처리 중...' : children}
    </button>
  );
}
```

---

## C. 자주 만나는 에러 트러블슈팅

### 1. `Too many re-renders. React limits the number of renders to prevent an infinite loop.`
- **원인**: JSX 안에서 이벤트 핸들러를 호출해 버렸거나(`onClick={setCount(count + 1)}`), 렌더 본문에서 무조건 `setState`를 실행함.
- **해결**: `onClick={() => setCount(count + 1)}`처럼 함수 참조를 전달하고, 조건 없는 `setState`를 제거하세요.

### 2. `Cannot update a component while rendering a different component`
- **원인**: 자식 컴포넌트의 렌더 본문에서 부모의 `setState`를 직접 호출함.
- **해결**: 상태 업데이트를 이벤트 핸들러 또는 `useEffect` 안으로 옮기세요.

### 3. `Each child in a list should have a unique "key" prop.`
- **원인**: `.map()`으로 렌더링한 요소에 `key`가 없거나 중복됨.
- **해결**: 데이터의 안정적인 고유 `id`를 `key`로 지정하세요. 재정렬·삭제가 있는 목록에서는 배열 인덱스를 피하세요.

### 4. `An optimistic state update occurred outside a transition or action.`
- **원인**: React 19에서 `useOptimistic`의 setter를 일반 이벤트 핸들러에서 직접 호출함.
- **해결**: `startTransition(async () => { ... })` 내부나 `<form action={...}>` 안에서 호출하세요.

### 5. `Rendered more hooks than during the previous render.`
- **원인**: 조건문(`if`), 반복문, 조기 `return` 뒤에 훅을 호출함.
- **해결**: 모든 훅은 항상 컴포넌트 최상위에서 동일한 순서로 호출하세요.

### 6. Hydration Mismatch (`Hydration failed because the server rendered HTML didn't match the client.`)
- **원인**: `Date.now()`, `Math.random()`, `typeof window !== 'undefined'` 분기 결과 등이 서버와 클라이언트 첫 렌더에서 서로 다름.
- **해결**: 브라우저 전용 값은 `useEffect`에서 설정하거나, 고유 ID는 `useId()`를 사용하세요.

### 7. Vitest에서 `Invalid Chai property: toBeInTheDocument`
- **원인**: `setupFiles`에 `@testing-library/jest-dom/vitest` import가 누락됨.
- **해결**: `src/test/setup.ts` 상단에 `import '@testing-library/jest-dom/vitest';`를 추가하고 `vite.config.ts`의 `test.setupFiles`에 등록하세요.

### 8. Vitest/MSW에서 `Cannot find module` 또는 처리되지 않은 요청 에러
- **원인**: MSW 서버가 `onUnhandledRequest: 'error'`일 때 테스트용 핸들러가 정의되지 않음.
- **해결**: `src/test/handlers.ts`에 기본 핸들러를 추가하거나 해당 테스트에서 `server.use(...)`로 모킹하세요.

---

## D. 추천 참고 자료

### 공식 문서
- [React 공식 문서 (react.dev)](https://react.dev/) — React 19 훅, 동시성, 컴파일러 가이드
- [TypeScript 핸드북](https://www.typescriptlang.org/docs/) — 제네릭, 타입 좁히기, 유틸리티 타입
- [Vite 공식 문서](https://vite.dev/) — 빌드, 코드 분할, 환경 변수 설정

### 핵심 생태계 라이브러리
- [TanStack Query](https://tanstack.com/query/latest) — 서버 상태 캐싱, 낙관적 업데이트, 동기화
- [TanStack Virtual](https://tanstack.com/virtual/latest) — 대용량 리스트 가상화
- [Zustand](https://zustand.docs.pmnd.rs/) — 경량 클라이언트 상태 관리
- [React Hook Form](https://react-hook-form.com/) & [Zod](https://zod.dev/) — 타입 안전한 폼 검증
- [Vitest](https://vitest.dev/) & [Testing Library](https://testing-library.com/docs/react-testing-library/intro/) — 컴포넌트·훅 테스트
- [MSW (Mock Service Worker)](https://mswjs.io/) — 네트워크 계층 API 모킹

### 웹 접근성 & 성능
- [WAI-ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/) — 모달, 탭, 키보드 내비게이션 표준 패턴
- [web.dev Performance](https://web.dev/learn/performance) — Core Web Vitals(LCP, INP, CLS) 최적화 가이드

---

[◀ 이전: 18장. 실전 프로젝트: 칸반 보드](ch18-실전프로젝트_칸반보드.md) | [📖 목차](00-목차.md)
