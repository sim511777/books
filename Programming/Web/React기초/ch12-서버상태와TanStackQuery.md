# 12장. 서버 상태와 TanStack Query

[◀ 이전: 11장. 전역 상태 관리 - Zustand](ch11-전역상태관리_Zustand.md) | [📖 목차](00-목차.md) | [다음: 13장. 라우팅 - React Router ▶](ch13-라우팅_ReactRouter.md)

---

## 학습 목표

- 클라이언트 상태와 서버 상태의 본질적 차이를 이해하고, 상태 관리 도구를 역할에 맞게 분리할 수 있다.
- TanStack Query v5의 `QueryClient`, `useQuery`, `useMutation`의 동작 원리와 라이프사이클을 설명할 수 있다.
- `staleTime`과 `gcTime`의 차이를 정확히 구분하고, 서비스 특성에 맞는 캐시 전략을 설계할 수 있다.
- 쿼리 키 팩토리(Query Key Factory) 패턴과 쿼리 무효화(`invalidateQueries`)를 활용해 데이터 정합성을 유지할 수 있다.
- 낙관적 업데이트(Optimistic Updates)와 롤백 패턴으로 빠르고 신뢰성 있는 사용자 경험을 구현할 수 있다.

---

## 12.1 왜 서버 상태 관리가 별도로 필요한가?

11장에서는 Zustand를 이용해 테마, 모달 열림 여부, 사이드바 접힘 상태 같은 **클라이언트 상태(Client State)**를 다루었다. 그런데 실무 React 애플리케이션에서 다루는 데이터의 상당수는 브라우저 메모리가 아니라 원격 서버(REST API, GraphQL, BaaS 등)에 존재한다.

![클라이언트 상태와 서버 상태 비교](images/ch12-server-vs-client-state.svg)

서버에서 가져온 데이터는 클라이언트 상태와 전혀 다른 성질을 가진다.

| 구분 | 클라이언트 상태 (UI State) | 서버 상태 (Server State) |
| --- | --- | --- |
| 소유권 | 현재 브라우저(프론트엔드)가 단독 소유 | 원격 서버/DB가 진실의 원천(Source of Truth) |
| 동기성 | 동기적으로 즉시 읽고 쓸 수 있음 | 비동기 네트워크 I/O가 필수 |
| 최신성 | 앱이 변경하지 않는 한 항상 최신 | 다른 사용자·탭·배치 작업에 의해 언제든 오래될(stale) 수 있음 |
| 주요 과제 | 컴포넌트 간 공유, 예측 가능한 업데이트 | 캐싱, 중복 요청 제거, 백그라운드 재검증, 재시도, 페이지네이션 |

많은 개발자가 처음에는 `useEffect` + `useState` 조합으로 서버 데이터를 가져오거나, 모든 API 응답을 Zustand 스토어에 저장하려고 시도한다. 하지만 서비스가 커지면 곧 다음과 같은 문제에 직면한다.

- 동일한 API를 여러 컴포넌트가 동시에 호출해 중복 네트워크 요청이 발생한다.
- 로딩(`isLoading`), 에러(`error`), 재시도, 취소(`AbortSignal`) 보일러플레이트가 끝없이 늘어난다.
- 탭 전환 후 돌아왔을 때 오래된 데이터가 그대로 화면에 남아 있다.
- 데이터를 수정(POST/PATCH/DELETE)한 뒤 어떤 화면의 캐시를 다시 불러와야 하는지 추적이 어렵다.

**TanStack Query(구 React Query)**는 이러한 서버 상태의 수명 주기(fetching, caching, synchronizing, updating)를 선언적으로 관리하기 위한 표준 라이브러리다.

---

## 12.2 TanStack Query v5 설치와 기본 설정

React 19 + TypeScript 프로젝트에 TanStack Query v5와 개발자 도구를 설치한다.

```bash
npm install @tanstack/react-query
npm install -D @tanstack/react-query-devtools
```

애플리케이션 최상단에서 `QueryClient` 인스턴스를 생성하고 `QueryClientProvider`로 감싼다.

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { App } from './App';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60, // 1분간 fresh 상태 유지
      gcTime: 1000 * 60 * 5, // 비활성 캐시는 5분 후 가비지 컬렉션
      retry: 1, // 실패 시 1회 재시도
      refetchOnWindowFocus: true, // 창 포커스 복귀 시 stale 데이터 재검증
    },
    mutations: {
      retry: 0, // 변경 요청은 중복 부작용 방지를 위해 기본 재시도 안 함
    },
  },
});

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </StrictMode>
);
```

> **Tip**: `QueryClient`를 컴포넌트 내부에 생성해야 한다면(예: SSR 또는 테스트 환경) `useState(() => new QueryClient(...))`를 사용해 리렌더링마다 캐시가 초기화되는 것을 방지한다.

---

## 12.3 `useQuery`와 TypeScript 타입 설계

### API 함수와 도메인 타입 분리

`fetch` 래퍼는 HTTP 에러 상태(`4xx`, `5xx`)에서 자동으로 예외를 던지도록 작성해야 한다. `fetch`는 네트워크 단절이 아닌 이상 reject하지 않기 때문이다.

```ts
// src/api/todos.ts
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
  updatedAt: string;
}

export interface CreateTodoInput {
  title: string;
}

export interface UpdateTodoInput {
  id: number;
  title?: string;
  completed?: boolean;
}

const API_BASE = '/api';

async function request<T>(path: string, init?: RequestInit): Promise<T> {
  const response = await fetch(`${API_BASE}${path}`, {
    headers: {
      'Content-Type': 'application/json',
      ...init?.headers,
    },
    ...init,
  });

  if (!response.ok) {
    const message = await response.text();
    throw new Error(`HTTP ${response.status}: ${message || response.statusText}`);
  }

  return response.json() as Promise<T>;
}

export function fetchTodos(signal?: AbortSignal): Promise<Todo[]> {
  return request<Todo[]>('/todos', { signal });
}

export function fetchTodoById(id: number, signal?: AbortSignal): Promise<Todo> {
  return request<Todo>(`/todos/${id}`, { signal });
}

export function createTodo(input: CreateTodoInput): Promise<Todo> {
  return request<Todo>('/todos', {
    method: 'POST',
    body: JSON.stringify(input),
  });
}

export function updateTodo({ id, ...body }: UpdateTodoInput): Promise<Todo> {
  return request<Todo>(`/todos/${id}`, {
    method: 'PATCH',
    body: JSON.stringify(body),
  });
}

export function deleteTodo(id: number): Promise<void> {
  return request<void>(`/todos/${id}`, { method: 'DELETE' });
}
```

### 쿼리 키 팩토리(Query Key Factory) 패턴

쿼리 키를 문자열 배열로 여기저기 흩뿌리면 오타나 무효화 누락이 발생한다. 계층적 쿼리 키 팩토리를 한 파일에 정의하면 타입 안전성과 유지보수성이 크게 높아진다.

```ts
// src/queries/todoQueries.ts
import { queryOptions } from '@tanstack/react-query';
import { fetchTodoById, fetchTodos } from '../api/todos';

export const todoKeys = {
  all: ['todos'] as const,
  lists: () => [...todoKeys.all, 'list'] as const,
  list: (filter: 'all' | 'active' | 'done') =>
    [...todoKeys.lists(), { filter }] as const,
  details: () => [...todoKeys.all, 'detail'] as const,
  detail: (id: number) => [...todoKeys.details(), id] as const,
};

// TanStack Query v5의 queryOptions 헬퍼: queryKey와 queryFn의 타입을 묶어 재사용
export const todoListOptions = (filter: 'all' | 'active' | 'done' = 'all') =>
  queryOptions({
    queryKey: todoKeys.list(filter),
    queryFn: async ({ signal }) => {
      const todos = await fetchTodos(signal);
      if (filter === 'active') return todos.filter((t) => !t.completed);
      if (filter === 'done') return todos.filter((t) => t.completed);
      return todos;
    },
    staleTime: 1000 * 30,
  });

export const todoDetailOptions = (id: number) =>
  queryOptions({
    queryKey: todoKeys.detail(id),
    queryFn: ({ signal }) => fetchTodoById(id, signal),
    enabled: Number.isFinite(id) && id > 0,
  });
```

`queryOptions`는 TanStack Query v5에서 도입된 핵심 헬퍼로, `useQuery`, `useSuspenseQuery`, `queryClient.prefetchQuery`, `queryClient.ensureQueryData` 어디에 넘겨도 **반환 타입이 자동으로 추론**된다.

### 컴포넌트에서 `useQuery` 사용

```tsx
// src/components/TodoList.tsx
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { todoListOptions } from '../queries/todoQueries';

type Filter = 'all' | 'active' | 'done';

export function TodoList() {
  const [filter, setFilter] = useState<Filter>('all');
  const {
    data: todos,
    isPending,
    isError,
    error,
    isFetching,
  } = useQuery(todoListOptions(filter));

  if (isPending) {
    return <p aria-live="polite">할 일 목록을 불러오는 중...</p>;
  }

  if (isError) {
    return (
      <div role="alert">
        <p>목록을 불러오지 못했습니다: {error.message}</p>
      </div>
    );
  }

  return (
    <section>
      <header>
        <h2>할 일 ({todos.length})</h2>
        {isFetching && <span>동기화 중...</span>}
        <div>
          {(['all', 'active', 'done'] as const).map((item) => (
            <button
              key={item}
              type="button"
              onClick={() => setFilter(item)}
              aria-pressed={filter === item}
            >
              {item === 'all' ? '전체' : item === 'active' ? '진행 중' : '완료'}
            </button>
          ))}
        </div>
      </header>

      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
              {todo.title}
            </span>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### TanStack Query v5의 상태 플래그 이해하기

v5에서는 기존 v4의 `isLoading`이 의미상 더 명확하도록 정리되었다.

- `isPending`: 캐시에 아직 데이터가 없음 (`status === 'pending'`). 최초 로딩 화면을 보여줄 때 사용한다.
- `isFetching`: 백그라운드 재검증을 포함해 현재 네트워크 요청이 진행 중임. 상단의 작은 스피너 표시에 적합하다.
- `isLoading`: `isPending && isFetching`과 동일. 즉, **활성화된 쿼리가 최초 데이터를 가져오는 중**일 때 `true`다.

---

## 12.4 `staleTime` vs `gcTime` 내부 동작 원리

TanStack Query를 처음 쓰는 개발자가 가장 자주 혼동하는 두 옵션이다.

- **`staleTime` (신선도 유지 시간, 기본값 `0`)**
  - 데이터가 서버에서 도착한 뒤 **신선(fresh)**하다고 간주되는 시간이다.
  - `fresh` 상태인 동안에는 컴포넌트가 새로 마운트되거나 창이 포커스를 얻어도 **네트워크 요청을 보내지 않고** 캐시 값을 즉시 반환한다.
  - `staleTime`이 지나면 `stale` 상태로 전환된다. 단, 데이터가 **삭제되는 것은 아니다.** 다음 트리거(마운트, 포커스, 네트워크 재연결, 수동 refetch)가 발생할 때 캐시 데이터를 먼저 보여주면서 백그라운드에서 재검증(SWR: Stale-While-Revalidate)한다.
- **`gcTime` (가비지 컬렉션 시간, 구 `cacheTime`, 기본값 `5분`)**
  - 해당 쿼리를 구독(observe)하는 컴포넌트가 **0개가 된 시점(inactive)**부터 카운트가 시작된다.
  - `gcTime`이 지나기 전에 다시 구독되면 캐시에서 즉시 꺼내 보여준다(stale 상태라면 동시에 백그라운드 refetch).
  - `gcTime`이 만료되면 캐시 메모리에서 완전히 제거된다.

| 시나리오 | 권장 `staleTime` | 권장 `gcTime` |
| --- | --- | --- |
| 국가 코드·카테고리 같은 정적 마스터 데이터 | `Infinity` | `1000 * 60 * 30` |
| 일반 게시글·프로필 정보 | `1000 * 60` (1분) | `1000 * 60 * 5` (5분) |
| 실시간 알림·재고 수량 | `0` | `1000 * 60 * 2` (2분) |

> **주의**: `staleTime`을 `gcTime`보다 크게 설정하면 비활성 상태가 된 뒤 `gcTime`에 의해 먼저 캐시가 지워져 `staleTime`의 효과를 보지 못한다. 일반적으로 `staleTime <= gcTime`을 유지한다.

---

## 12.5 `useMutation`과 쿼리 무효화(Invalidation)

서버 데이터를 생성·수정·삭제할 때는 `useMutation`을 사용한다. 변경이 성공한 뒤 관련 쿼리를 무효화하면(`invalidateQueries`), 활성 상태인 쿼리가 자동으로 백그라운드 재검증된다.

```tsx
// src/hooks/useTodoMutations.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { createTodo, deleteTodo } from '../api/todos';
import { todoKeys } from '../queries/todoQueries';

export function useCreateTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createTodo,
    onSuccess: () => {
      // todoKeys.lists()로 시작하는 모든 필터 목록 쿼리를 무효화
      return queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}

export function useDeleteTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: deleteTodo,
    onSuccess: (_data, deletedId) => {
      queryClient.removeQueries({ queryKey: todoKeys.detail(deletedId) });
      return queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

### `invalidateQueries`의 `exact` 동작

`queryClient.invalidateQueries({ queryKey: todoKeys.lists() })`는 **접두사(prefix) 매칭**으로 동작한다.

- `['todos', 'list', { filter: 'all' }]` → 무효화됨
- `['todos', 'list', { filter: 'active' }]` → 무효화됨
- `['todos', 'detail', 42]` → 유지됨

특정 필터 하나만 정확히 무효화하고 싶다면 `exact: true`를 지정한다. 또한 `onSuccess`에서 Promise를 `return`하면 TanStack Query가 재검증이 끝날 때까지 `mutation.isPending` 상태를 유지해 이중 제출을 자연스럽게 막을 수 있다.

---

## 12.6 낙관적 업데이트(Optimistic Updates)

체크박스 토글이나 '좋아요' 버튼처럼 반응 속도가 중요한 인터랙션에서는 서버 응답을 기다리지 않고 **UI를 먼저 업데이트**한 뒤, 실패 시 이전 상태로 롤백하는 낙관적 업데이트 패턴을 사용한다.

```tsx
// src/hooks/useToggleTodo.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { type Todo, updateTodo } from '../api/todos';
import { todoKeys } from '../queries/todoQueries';

interface ToggleContext {
  previousLists: Array<[readonly unknown[], Todo[] | undefined]>;
}

export function useToggleTodo() {
  const queryClient = useQueryClient();

  return useMutation<Todo, Error, { id: number; completed: boolean }, ToggleContext>({
    mutationFn: ({ id, completed }) => updateTodo({ id, completed }),

    onMutate: async ({ id, completed }) => {
      // 1. 진행 중인 refetch가 낙관적 값을 덮어쓰지 않도록 취소
      await queryClient.cancelQueries({ queryKey: todoKeys.lists() });

      // 2. 롤백을 위해 모든 목록 캐시의 스냅샷 저장
      const previousLists = queryClient.getQueriesData<Todo[]>({
        queryKey: todoKeys.lists(),
      });

      // 3. 캐시를 낙관적으로 갱신
      queryClient.setQueriesData<Todo[]>(
        { queryKey: todoKeys.lists() },
        (old) =>
          old?.map((todo) =>
            todo.id === id ? { ...todo, completed } : todo
          )
      );

      // 4. onError에서 사용할 컨텍스트 반환
      return { previousLists };
    },

    onError: (_err, _variables, context) => {
      // 실패 시 스냅샷으로 롤백
      context?.previousLists.forEach(([queryKey, data]) => {
        queryClient.setQueryData(queryKey, data);
      });
    },

    onSettled: () => {
      // 성공/실패 여부와 무관하게 최종적으로 서버와 동기화
      queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

### TanStack Query v5의 간결한 UI 기반 낙관적 업데이트

캐시를 직접 건드리지 않고 `mutation.variables`와 `mutation.isPending`만으로 UI에 낙관적 값을 표시할 수도 있다. 캐시 롤백 코드가 필요 없고 단일 컴포넌트에서 단순하게 쓸 때 유용하다.

```tsx
const toggleTodo = useToggleTodo();
const optimisticCompleted = toggleTodo.isPending
  ? toggleTodo.variables.completed
  : todo.completed;
```

---

## 12.7 흔한 실수와 모범 사례

### 피해야 할 안티패턴

1. **`useQuery` 결과를 `useState`나 Zustand에 복사하기**
   - 단일 진실의 원천이 깨지고 백그라운드 재검증이 UI에 반영되지 않는다. 파생 값이 필요하다면 `select` 옵션을 사용한다.
2. **동적 변수를 `queryKey`에서 누락하기**
   - `queryKey: ['todos']`처럼 필터나 `page`를 빼면 서로 다른 요청이 같은 캐시 슬롯을 덮어쓴다.
3. **비활성 조건을 `if`문으로 분기해 훅 호출하기**
   - 훅 규칙 위반이다. 반드시 `enabled: Boolean(userId)` 옵션을 사용한다.
4. **에러를 삼키는 `queryFn` 작성**
   - `try/catch`로 에러를 잡고 `return []` 해버리면 TanStack Query는 성공으로 오인해 `retry`와 `isError`가 작동하지 않는다.

### 실무 모범 사례

- **도메인별 `queryOptions` 모듈화**: 키, fetcher, `staleTime`을 한곳에 모아 일관성을 확보한다.
- **`AbortSignal` 전달**: 쿼리 키가 빠르게 바뀔 때(검색창 등) 이전 요청을 취소해 레이스 컨디션을 방지한다.
- **UI 상태와 서버 상태의 경계 유지**: 필터·모달·정렬 UI 상태는 `useState` / URL Search Params / Zustand에 두고, 응답 데이터만 TanStack Query에 맡긴다.

---

## 요약

- 서버 상태는 비동기적이며 언제든 오래될 수 있으므로 클라이언트 상태와 분리해 관리한다.
- TanStack Query v5의 `queryOptions`는 `queryKey`와 `queryFn`의 타입을 안전하게 결합해 재사용성을 높인다.
- `staleTime`은 데이터가 신선한 시간(재검증 억제), `gcTime`은 비활성 캐시가 메모리에 남는 시간이다.
- 변경 작업(`useMutation`) 후에는 `invalidateQueries`로 접두사 매칭 무효화를 수행해 서버와 동기화한다.
- 낙관적 업데이트는 `cancelQueries` → 스냅샷 저장 → `setQueriesData` → 실패 시 `onError` 롤백 → `onSettled` 재검증 순서를 지킨다.

---

## 연습문제

1. **검색 쿼리와 `AbortSignal`**: 검색어(`keyword`)를 받아 300ms 디바운스 후 `GET /api/todos?q=...`를 호출하는 `todoSearchOptions(keyword)`를 작성하고, `keyword`가 빈 문자열일 때는 요청하지 않도록 `enabled`를 설정하라.
2. **상세 페이지 캐시 초기화(`initialData`)**: 목록 캐시(`todoKeys.lists()`)에 이미 존재하는 할 일 항목을 상세 페이지(`todoDetailOptions(id)`)의 `initialData`로 활용해 즉시 렌더링하고, 동시에 백그라운드에서 최신 데이터를 재검증하도록 구현하라.
3. **낙관적 업데이트 확장**: `useDeleteTodo`에 낙관적 업데이트를 적용해 삭제 버튼 클릭 즉시 목록에서 제거되고, 서버가 `500` 에러를 반환하면 원래 위치로 복구되면서 에러 토스트 메시지를 표시하도록 수정하라.
4. **캐시 전략 설계**: (a) 은행 계좌 잔액, (b) 블로그 게시물 본문, (c) 우편번호 행정구역 목록 각각에 적절한 `staleTime`, `gcTime`, `refetchOnWindowFocus` 값을 제안하고 그 이유를 정리하라.

---

[◀ 이전: 11장. 전역 상태 관리 - Zustand](ch11-전역상태관리_Zustand.md) | [📖 목차](00-목차.md) | [다음: 13장. 라우팅 - React Router ▶](ch13-라우팅_ReactRouter.md)
