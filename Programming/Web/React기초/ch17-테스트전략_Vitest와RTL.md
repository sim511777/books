# 17장. 테스트 전략: Vitest와 RTL

[◀ 이전: 16장. 성능 최적화와 React 19](ch16-성능최적화와React19.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 칸반 보드 ▶](ch18-실전프로젝트_칸반보드.md)

---

리팩터링이나 라이브러리 업그레이드를 안심하고 진행하려면 자동화된 테스트가 필수입니다. 모던 React 생태계에서는 Vite와 완벽하게 통합되는 **Vitest**를 테스트 러너로 사용하고, 실제 사용자 관점에서 DOM을 검증하는 **React Testing Library(RTL)**, 실제 브라우저 이벤트를 시뮬레이션하는 **`@testing-library/user-event`**, 그리고 네트워크 계층에서 API를 가로채는 **MSW(Mock Service Worker)** 조합을 표준처럼 사용합니다.

이 장에서는 테스트 환경 구축부터 쿼리 우선순위, 사용자 상호작용, 비동기 흐름, MSW API 모킹, 커스텀 훅 테스트까지 실무에 바로 쓸 수 있는 패턴을 다룹니다.

---

## 17.1 프론트엔드 테스트 피라미드와 핵심 원칙

```mermaid
flowchart TB
    E2E["E2E 테스트 (Playwright) - 소수의 핵심 여정"]
    INT["통합/컴포넌트 테스트 (Vitest + RTL + MSW) - 가장 높은 비중"]
    UNIT["단위 테스트 (Vitest) - 순수 함수·유틸·복잡한 로직"]
    E2E --> INT --> UNIT
```

RTL의 철학은 단순하고 명확합니다.

> **"테스트가 소프트웨어가 사용되는 방식과 닮을수록, 더 큰 신뢰를 줄 수 있다."**

따라서 내부 `useState` 변수명이나 private 메서드를 검사하지 말고, **사용자가 화면에서 보고(텍스트, 역할, 레이블) 조작하는(클릭, 타이핑, Enter) 결과**를 검증해야 합니다.

---

## 17.2 Vitest + RTL + MSW 환경 설정

### 패키지 설치

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event msw
```

### `vite.config.ts` 설정

```ts
/// <reference types="vitest/config" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
    css: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      exclude: ['src/test/**', '**/*.d.ts'],
    },
  },
});
```

### `src/test/setup.ts`

```ts
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server } from './server';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => {
  cleanup();
  server.resetHandlers();
});
afterAll(() => server.close());
```

`onUnhandledRequest: 'error'` 옵션을 켜 두면 테스트 중 모킹되지 않은 실제 외부 요청이 발생했을 때 즉시 실패시켜 테스트의 결정성(determinism)을 보장합니다.

### `package.json` 스크립트

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

---

## 17.3 쿼리 우선순위와 `user-event`

RTL은 접근성을 자연스럽게 장려하는 쿼리 우선순위를 권장합니다.

| 우선순위 | 쿼리 | 사용 시점 |
| --- | --- | --- |
| 1순위 | `getByRole` | 버튼, 입력창, 제목, 링크, 체크박스 등 거의 모든 대화형 요소 |
| 2순위 | `getByLabelText` | `<label>`과 연결된 폼 컨트롤 |
| 3순위 | `getByPlaceholderText` | label이 없는 보조 입력창 (가능하면 label 추가 권장) |
| 4순위 | `getByText` | 본문 텍스트, 상태 메시지, 목록 항목 |
| 최후 수단 | `getByTestId` | 시맨틱 역할이나 텍스트로 식별이 불가능할 때 |

### `getBy` vs `queryBy` vs `findBy`

- **`getBy*`**: 요소가 **지금 즉시 존재해야 함** (없으면 에러 throw)
- **`queryBy*`**: 요소가 **없음을 검증**할 때 (`expect(screen.queryByRole('dialog')).not.toBeInTheDocument()`)
- **`findBy*`**: 비동기 렌더링 후 요소가 **나타날 때까지 대기** (내부적으로 `waitFor` 사용)

### 기본 컴포넌트 테스트 예제

```tsx
// CounterButton.tsx
import { useState } from 'react';

export function CounterButton({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial);

  return (
    <div>
      <p>현재 카운트: {count}</p>
      <button type="button" onClick={() => setCount((c) => c + 1)}>
        증가
      </button>
      <button type="button" onClick={() => setCount(initial)}>
        초기화
      </button>
    </div>
  );
}
```

```tsx
// CounterButton.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { CounterButton } from './CounterButton';

describe('CounterButton', () => {
  it('버튼을 클릭하면 카운트가 증가하고 초기화할 수 있다', async () => {
    const user = userEvent.setup();
    render(<CounterButton initial={5} />);

    expect(screen.getByText('현재 카운트: 5')).toBeInTheDocument();

    await user.click(screen.getByRole('button', { name: '증가' }));
    await user.click(screen.getByRole('button', { name: '증가' }));
    expect(screen.getByText('현재 카운트: 7')).toBeInTheDocument();

    await user.click(screen.getByRole('button', { name: '초기화' }));
    expect(screen.getByText('현재 카운트: 5')).toBeInTheDocument();
  });
});
```

> [!TIP]
> `fireEvent.click` 대신 항상 **`userEvent.setup()`**을 사용하세요. `userEvent`는 포커스 이동, 키보드 입력, 마우스 다운/업 등 실제 브라우저의 이벤트 시퀀스를 그대로 재현합니다.

---

## 17.4 MSW로 API 모킹하고 비동기 흐름 테스트하기

`fetch`나 `axios` 자체를 `vi.fn()`으로 모킹하면 구현 세부 사항에 결합됩니다. **MSW(Mock Service Worker)**는 네트워크 요청 수준에서 응답을 가로채므로, 컴포넌트 코드를 전혀 수정하지 않고도 성공·에러·지연 상태를 현실감 있게 테스트할 수 있습니다.

### MSW 핸들러와 서버 정의

```ts
// src/test/handlers.ts
import { http, HttpResponse } from 'msw';

export interface User {
  id: number;
  name: string;
  role: string;
}

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json<User[]>([
      { id: 1, name: '김지민', role: 'Frontend' },
      { id: 2, name: '박서준', role: 'Backend' },
    ]);
  }),
];
```

```ts
// src/test/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

### 비동기 컴포넌트 테스트 (성공 / 빈 목록 / 500 에러)

```tsx
// UserDirectory.tsx
import { useEffect, useState } from 'react';

interface User {
  id: number;
  name: string;
  role: string;
}

export function UserDirectory() {
  const [users, setUsers] = useState<User[]>([]);
  const [status, setStatus] = useState<'loading' | 'success' | 'error'>('loading');

  useEffect(() => {
    const controller = new AbortController();

    fetch('/api/users', { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error('서버 오류');
        return res.json() as Promise<User[]>;
      })
      .then((data) => {
        setUsers(data);
        setStatus('success');
      })
      .catch((err) => {
        if (err.name !== 'AbortError') {
          setStatus('error');
        }
      });

    return () => controller.abort();
  }, []);

  if (status === 'loading') {
    return <p role="status">불러오는 중...</p>;
  }
  if (status === 'error') {
    return <p role="alert">사용자 목록을 불러오지 못했습니다.</p>;
  }
  if (users.length === 0) {
    return <p>등록된 사용자가 없습니다.</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} — {user.role}
        </li>
      ))}
    </ul>
  );
}
```

```tsx
// UserDirectory.test.tsx
import { render, screen } from '@testing-library/react';
import { http, HttpResponse } from 'msw';
import { describe, expect, it } from 'vitest';
import { server } from '../test/server';
import { UserDirectory } from './UserDirectory';

describe('UserDirectory', () => {
  it('로딩 상태를 거쳐 사용자 목록을 렌더링한다', async () => {
    render(<UserDirectory />);

    expect(screen.getByRole('status')).toHaveTextContent('불러오는 중...');
    expect(await screen.findByText('김지민 — Frontend')).toBeInTheDocument();
    expect(screen.getByText('박서준 — Backend')).toBeInTheDocument();
  });

  it('빈 배열을 반환하면 빈 상태 안내를 표시한다', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json([]);
      })
    );

    render(<UserDirectory />);
    expect(await screen.findByText('등록된 사용자가 없습니다.')).toBeInTheDocument();
  });

  it('서버 에러(500)가 발생하면 오류 알림을 표시한다', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json({ message: 'Internal Error' }, { status: 500 });
      })
    );

    render(<UserDirectory />);
    expect(await screen.findByRole('alert')).toHaveTextContent(
      '사용자 목록을 불러오지 못했습니다.'
    );
  });
});
```

`server.use(...)`로 특정 테스트에서만 핸들러를 덮어써도 `setup.ts`의 `afterEach(() => server.resetHandlers())` 덕분에 다음 테스트에는 전혀 영향을 주지 않습니다.

---

## 17.5 Provider가 필요한 컴포넌트용 커스텀 `render`

실제 앱에서는 TanStack Query, React Router, ThemeProvider 등이 감싸져 있는 경우가 많습니다. 테스트마다 매번 래퍼를 반복하지 않도록 `src/test/test-utils.tsx`를 만들어 두면 매우 깔끔합니다.

```tsx
// src/test/test-utils.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render, type RenderOptions } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import type { ReactElement, ReactNode } from 'react';

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: false, // 테스트에서 실패 시 불필요한 재시도 대기 방지
        gcTime: 0,
      },
      mutations: {
        retry: false,
      },
    },
  });
}

export function renderWithProviders(
  ui: ReactElement,
  options?: Omit<RenderOptions, 'wrapper'>
) {
  const queryClient = createTestQueryClient();

  function Wrapper({ children }: { children: ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );
  }

  return {
    user: userEvent.setup(),
    queryClient,
    ...render(ui, { wrapper: Wrapper, ...options }),
  };
}
```

---

## 17.6 커스텀 훅 테스트: `renderHook`과 `act`

재사용되는 복잡한 커스텀 훅(`useDebounce`, `usePagination` 등)은 `renderHook`으로 직접 검증할 수 있습니다. 타이머를 사용하는 훅은 `vi.useFakeTimers()`와 조합하면 테스트 실행 시간이 즉시 끝납니다.

```ts
// useDebounce.ts
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delayMs: number): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = window.setTimeout(() => {
      setDebounced(value);
    }, delayMs);

    return () => window.clearTimeout(timer);
  }, [value, delayMs]);

  return debounced;
}
```

```ts
// useDebounce.test.ts
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { useDebounce } from './useDebounce';

describe('useDebounce', () => {
  beforeEach(() => {
    vi.useFakeTimers();
  });

  afterEach(() => {
    vi.useRealTimers();
  });

  it('지연 시간 이후에만 최신 값을 반환한다', () => {
    const { result, rerender } = renderHook(
      ({ value, delay }) => useDebounce(value, delay),
      { initialProps: { value: 'a', delay: 300 } }
    );

    expect(result.current).toBe('a');

    rerender({ value: 'abc', delay: 300 });
    expect(result.current).toBe('a');

    act(() => {
      vi.advanceTimersByTime(299);
    });
    expect(result.current).toBe('a');

    act(() => {
      vi.advanceTimersByTime(1);
    });
    expect(result.current).toBe('abc');
  });
});
```

---

## 17.7 테스트 작성 시 흔한 실수

1. **구현 세부 사항 검증**: `expect(component.state.isOpen).toBe(true)` 대신 `expect(screen.getByRole('dialog')).toBeVisible()`로 검증하세요.
2. **`waitFor` 안에 여러 부작용 넣기**: `waitFor` 콜백은 여러 번 재실행될 수 있으므로, 클릭이나 타이핑은 `waitFor` 바깥에서 수행하고 안에는 순수한 assertion만 두세요.
3. **비동기 단언에 `await` 누락**: `expect(screen.findByText(...))`에서 `await`를 빠뜨리면 테스트가 끝나기 전에 통과하는 거짓 양성(false positive)이 생깁니다.
4. **스냅샷 테스트 남용**: 거대한 HTML 스냅샷은 사소한 CSS 변경에도 깨져서 개발자가 습관적으로 `-u`로 갱신하게 만듭니다. 꼭 필요한 작은 직렬화 데이터에만 제한적으로 사용하세요.

---

## 요약

- Vitest + React Testing Library + `user-event` + MSW는 모던 React + TypeScript 프로젝트의 표준 테스트 스택입니다.
- `getByRole` → `getByLabelText` → `getByText` 순으로 쿼리를 선택하면 접근성과 테스트 안정성을 동시에 높일 수 있습니다.
- MSW는 네트워크 수준에서 응답을 가로채므로 로딩·빈 상태·에러 복구 시나리오를 코드 변경 없이 테스트할 수 있습니다.
- Provider가 많은 앱에서는 `renderWithProviders` 헬퍼를 만들어 `QueryClient`와 `userEvent`를 매 테스트마다 깨끗하게 초기화합니다.
- 타이머가 있는 커스텀 훅은 `renderHook` + `vi.useFakeTimers()` + `act()` 조합으로 빠르고 결정적으로 검증합니다.

---

## 연습문제

1. **폼 유효성 검증 테스트**: 이메일과 비밀번호를 입력받는 로그인 폼 컴포넌트에 대해 빈 값 제출, 잘못된 이메일 형식, 정상 제출 시 API 성공/실패(401) 메시지를 검증하는 테스트 스위트를 작성하세요.
2. **MSW POST 요청 검증**: 댓글 등록 컴포넌트에서 사용자가 댓글을 입력하고 등록하면 MSW가 `POST /api/comments` 요청 본문을 확인하고 새 댓글을 응답하며, 화면에 즉시 추가되는지 테스트하세요.
3. **커스텀 훅 테스트**: `useLocalStorage<T>(key, initialValue)` 훅을 작성하고, 초기값 로드·값 업데이트·새로고침 시 복원·손상된 JSON 예외 처리를 `renderHook`으로 테스트하세요.
4. **커버리지 분석**: `npm run test:coverage`를 실행해 브랜치 커버리지(branch coverage)가 낮은 에러 분기를 찾아 테스트를 보강해 보세요.

---

[◀ 이전: 16장. 성능 최적화와 React 19](ch16-성능최적화와React19.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 칸반 보드 ▶](ch18-실전프로젝트_칸반보드.md)
