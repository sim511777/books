# 16장. 성능 최적화와 React 19

[◀ 이전: 15장. 스타일링과 접근성](ch15-스타일링과접근성.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트 전략: Vitest와 RTL ▶](ch17-테스트전략_Vitest와RTL.md)

---

애플리케이션의 기능이 커지고 데이터 양이 늘어나면 초기 로딩이 느려지거나, 입력할 때 화면이 버벅거리는(jank) 성능 문제가 발생합니다. React의 성능 최적화는 **무작정 모든 곳에 메모이제이션을 적용하는 것**이 아니라, **측정(Profiling) → 병목 원인 파악 → 적절한 도구 적용 → 재측정**의 사이클을 따르는 것이 핵심입니다.

이 장에서는 `React.memo`와 코드 분할(`lazy`/`Suspense`), React 18/19의 동시성(Concurrent) API인 `useTransition`, `useDeferredValue`, `useOptimistic`, 대용량 리스트 가상화(Virtualization), **React Compiler**의 동작 원리, 그리고 **React DevTools Profiler**를 이용한 실전 분석 기법을 다룹니다.

---

## 16.1 리렌더링의 이해와 측정: React DevTools Profiler

React 컴포넌트는 보통 다음 세 가지 경우에 리렌더링됩니다.

1. 자신의 **state**가 변경되었을 때
2. 자신이 구독하는 **Context** 값이 변경되었을 때
3. **부모 컴포넌트**가 리렌더링되었을 때 (props가 바뀌지 않아도 기본적으로 함께 리렌더링됨)

성능 최적화의 첫 단계는 브라우저 확장 프로그램 **React DevTools**의 **Profiler** 탭으로 실제 느린 커밋(Commit)을 찾는 것입니다.

### Profiler 사용 절차

1. 개발 서버를 실행하고 DevTools → **Profiler** 탭을 엽니다.
2. 설정(톱니바퀴)에서 **"Record why each component rendered while profiling."** 옵션을 켭니다.
3. 녹화(Record) 버튼을 누르고, 버벅임이 느껴지는 사용자 동작(예: 검색어 입력, 탭 전환, 모달 열기)을 수행한 뒤 정지합니다.
4. **Flamegraph** 또는 **Ranked** 뷰에서 렌더링 시간이 긴 막대(노란색/주황색)를 클릭하고 `Why did this render?` 메시지를 확인합니다.

```text
예시 Flamegraph 분석 결과:
- App (1.2ms) - Hook 1 changed
  - SearchBar (0.4ms) - Parent component rendered
  - HeavyChart (42.8ms) - Parent component rendered  <-- 병목! props는 동일
  - ResultList (18.5ms) - Props changed (items)
```

> [!TIP]
> **Highlight updates when components render** 옵션을 켜면 화면에서 어떤 컴포넌트가 얼마나 자주 리렌더링되는지 시각적으로 바로 확인할 수 있습니다. 단, 프로파일링은 실제 성능 특성을 정확히 보려면 프로덕션 빌드에 가까운 환경(또는 React의 `Profiler` API + 프로덕션 프로파일링 빌드)에서 재검증하는 것이 좋습니다.

### 코드 기반 측정: `<Profiler>` 컴포넌트

특정 영역의 렌더링 시간을 프로그래밍 방식으로 로깅하고 싶을 때는 `<Profiler>`를 사용합니다.

```tsx
import { Profiler, type ProfilerOnRenderCallback } from 'react';

const onRender: ProfilerOnRenderCallback = (
  id,
  phase,
  actualDuration,
  baseDuration,
  startTime,
  commitTime
) => {
  if (actualDuration > 16) {
    // 60fps 기준 한 프레임(16.6ms)을 초과한 경우만 경고
    console.warn(`[Perf] ${id} (${phase}): ${actualDuration.toFixed(2)}ms`, {
      baseDuration: Number(baseDuration.toFixed(2)),
      startTime: Number(startTime.toFixed(2)),
      commitTime: Number(commitTime.toFixed(2)),
    });
  }
};

export function DashboardPage() {
  return (
    <Profiler id="DashboardAnalytics" onRender={onRender}>
      <AnalyticsWidgets />
    </Profiler>
  );
}
```

---

## 16.2 `React.memo`, `useMemo`, `useCallback`의 올바른 사용

`React.memo`는 컴포넌트의 **props를 얕은 비교(Shallow Comparison)**해 이전과 같으면 리렌더링을 건너뛰게 해주는 고차 컴포넌트(HOC)입니다.

```tsx
import { memo, useCallback, useMemo, useState } from 'react';

interface TagItem {
  id: string;
  label: string;
}

interface TagChipProps {
  tag: TagItem;
  onRemove: (id: string) => void;
}

// props가 이전과 같으면 부모가 리렌더링되어도 건너뛴다.
export const TagChip = memo(function TagChip({ tag, onRemove }: TagChipProps) {
  return (
    <span className="inline-flex items-center gap-1 rounded-full bg-slate-100 px-3 py-1 text-sm">
      {tag.label}
      <button
        type="button"
        onClick={() => onRemove(tag.id)}
        aria-label={`${tag.label} 태그 제거`}
      >
        ×
      </button>
    </span>
  );
});

export function TagEditor({ initialTags }: { initialTags: TagItem[] }) {
  const [tags, setTags] = useState(initialTags);
  const [draft, setDraft] = useState('');

  // useCallback으로 참조 안정성 유지 -> draft가 바뀔 때 TagChip 리렌더링 방지
  const handleRemove = useCallback((id: string) => {
    setTags((prev) => prev.filter((t) => t.id !== id));
  }, []);

  // 무거운 계산 결과를 캐싱
  const sortedTags = useMemo(() => {
    return [...tags].sort((a, b) => a.label.localeCompare(b.label, 'ko'));
  }, [tags]);

  return (
    <div>
      <input
        value={draft}
        onChange={(e) => setDraft(e.target.value)}
        placeholder="새 태그 입력..."
      />
      <div className="mt-2 flex flex-wrap gap-2">
        {sortedTags.map((tag) => (
          <TagChip key={tag.id} tag={tag} onRemove={handleRemove} />
        ))}
      </div>
    </div>
  );
}
```

### 메모이제이션이 오히려 손해인 경우

- props가 매 렌더링마다 항상 바뀌는 컴포넌트 (비교 비용만 추가됨)
- 렌더링 비용 자체가 매우 작은 단순한 텍스트/버튼 컴포넌트
- `memo`로 감쌌는데 부모가 인라인 객체 `style={{ color: 'red' }}`나 인라인 화살표 함수 `onClick={() => ...}`를 계속 넘기는 경우 (메모이제이션이 매번 깨짐)

> [!TIP]
> **구조적 최적화를 먼저 고려하세요.** 상태를 내려보내는(state push-down) 것만으로 `React.memo` 없이도 큰 효과를 볼 수 있습니다. 예를 들어 `draft` 입력 상태를 `<TagInput />` 컴포넌트로 분리하면, 입력할 때마다 부모와 `<TagChip />` 목록이 아예 리렌더링되지 않습니다.

---

## 16.3 코드 분할: `React.lazy`와 `Suspense`

초기 번들(bundle) 크기가 크면 사용자가 첫 화면(LCP/FCP)을 보기까지 오래 걸립니다. 당장 필요하지 않은 라우트, 무거운 차트 라이브러리, 관리자 모달 등은 **`React.lazy`**로 동적 import하여 별도의 청크(chunk)로 분리할 수 있습니다.

```tsx
import { lazy, Suspense, useState } from 'react';

// Named export가 아닌 default export 모듈을 동적 import
const HeavyMarkdownEditor = lazy(() => import('./HeavyMarkdownEditor'));

// Named export를 lazy로 불러올 때의 패턴
const AdminSettingsPanel = lazy(() =>
  import('./AdminSettingsPanel').then((mod) => ({
    default: mod.AdminSettingsPanel,
  }))
);

export function Workspace() {
  const [showEditor, setShowEditor] = useState(false);

  return (
    <section>
      <button type="button" onClick={() => setShowEditor(true)}>
        마크다운 에디터 열기
      </button>

      {showEditor && (
        <Suspense fallback={<div role="status">에디터를 불러오는 중...</div>}>
          <HeavyMarkdownEditor />
        </Suspense>
      )}
    </section>
  );
}
```

### 라우트 기반 코드 분할과 프리페칭

실무에서 가장 효과가 큰 코드 분할 단위는 **페이지(라우트)**입니다. 사용자가 링크에 마우스를 올렸을 때(`onMouseEnter`) 또는 포커스했을 때(`onFocus`) 미리 청크를 내려받으면 체감 지연이 크게 줄어듭니다.

```tsx
const loadAnalytics = () => import('./pages/AnalyticsPage');
const AnalyticsPage = lazy(loadAnalytics);

export function AnalyticsNavLink({ onNavigate }: { onNavigate: () => void }) {
  return (
    <button
      type="button"
      onMouseEnter={() => {
        void loadAnalytics();
      }}
      onFocus={() => {
        void loadAnalytics();
      }}
      onClick={onNavigate}
    >
      통계 대시보드
    </button>
  );
}
```

> [!WARNING]
> 배포 직후 사용자가 이전 HTML을 보고 있을 때 새 해시(hash)의 청크가 서버에서 사라지면 `ChunkLoadError`가 발생할 수 있습니다. `lazy`를 감싸는 **ErrorBoundary**를 함께 배치해 사용자에게 새로고침 버튼을 제공하세요.

---

## 16.4 동시성 렌더링: `useTransition`과 `useDeferredValue`

React의 모든 상태 업데이트는 기본적으로 **긴급(urgent)**합니다. 하지만 타이핑하는 즉시 반응해야 하는 `<input>` 값 업데이트와 달리, 수천 개 항목을 필터링하는 결과 목록 업데이트는 약간의 지연이 허용되는 **전환(transition)** 업데이트입니다.

```mermaid
flowchart LR
    A["사용자 입력 (타이핑)"] --> B["긴급 업데이트: query state"]
    A --> C["전환 업데이트: startTransition"]
    B --> D["즉시 커밋 (부드러운 입력)"]
    C --> E["백그라운드 렌더링 (중단 가능)"]
    E --> F["최신 결과만 화면 반영"]
```

### `useTransition`으로 비긴급 업데이트 분리

`useTransition`은 `[isPending, startTransition]`을 반환합니다. React 19에서는 `startTransition`에 **`async` 함수(Action)**도 직접 전달할 수 있어 비동기 요청 동안 `isPending` 상태를 자동으로 추적할 수 있습니다.

```tsx
import { useState, useTransition } from 'react';

interface Product {
  id: number;
  name: string;
  category: string;
}

export function ProductSearch({ products }: { products: Product[] }) {
  const [query, setQuery] = useState('');
  const [filtered, setFiltered] = useState<Product[]>(products);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const nextQuery = e.target.value;
    // 1. 긴급 업데이트: 입력창에 즉시 반영
    setQuery(nextQuery);

    // 2. 비긴급 업데이트: 필터링 결과가 많아도 타이핑이 막히지 않음
    startTransition(() => {
      const normalized = nextQuery.trim().toLowerCase();
      setFiltered(
        normalized
          ? products.filter((p) => p.name.toLowerCase().includes(normalized))
          : products
      );
    });
  };

  return (
    <div>
      <input
        type="search"
        value={query}
        onChange={handleChange}
        placeholder="상품명 검색..."
      />
      {isPending && <span aria-live="polite"> 필터링 중...</span>}
      <p>검색 결과: {filtered.length.toLocaleString()}건</p>
      <ul>
        {filtered.slice(0, 100).map((item) => (
          <li key={item.id}>
            {item.name} ({item.category})
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### `useDeferredValue`로 props 기반 지연 처리

상태 setter에 직접 접근할 수 없고 **이미 전달받은 prop이나 값**의 파생 렌더링을 지연시키고 싶을 때는 `useDeferredValue`를 사용합니다.

```tsx
import { memo, useDeferredValue, useMemo } from 'react';

const SlowChart = memo(function SlowChart({ query }: { query: string }) {
  const data = useMemo(() => {
    // 무거운 집계 연산 가정
    return Array.from({ length: 5000 }, (_, i) => `${query}-${i}`);
  }, [query]);

  return <div>계산된 포인트 수: {data.length}</div>;
});

export function SearchPreview({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div style={{ opacity: isStale ? 0.6 : 1, transition: 'opacity 150ms' }}>
      <SlowChart query={deferredQuery} />
    </div>
  );
}
```

| 구분 | `useTransition` | `useDeferredValue` |
| --- | --- | --- |
| 사용 대상 | 상태 업데이트(`setState`, async Action) | 이미 존재하는 값 / prop |
| 코드 수정 위치 | 이벤트를 발생시키는 쪽 | 무거운 값을 소비하는 쪽 |
| 로딩 표시 | `isPending` boolean 제공 | `value !== deferredValue`로 직접 계산 |
| React 19 특징 | async 함수 지원 | 두 번째 인자로 `initialValue` 지정 가능 |

---

## 16.5 React 19의 `useOptimistic`: 즉각적인 낙관적 업데이트

서버 응답을 기다린 뒤 화면을 갱신하면 사용자는 매 클릭마다 지연(latency)을 느낍니다. React 19의 **`useOptimistic`** 훅은 비동기 요청이 진행되는 동안 **예상되는 성공 상태를 먼저 보여주고**, 요청이 완료되거나 실패하면 자동으로 실제 상태로 동기화합니다.

```tsx
import { useOptimistic, useState, useTransition } from 'react';

interface TodoItem {
  id: string;
  title: string;
  completed: boolean;
}

async function toggleTodoApi(id: string, completed: boolean): Promise<TodoItem> {
  const res = await fetch(`/api/todos/${id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ completed }),
  });
  if (!res.ok) {
    throw new Error('상태 변경에 실패했습니다.');
  }
  return res.json() as Promise<TodoItem>;
}

export function OptimisticTodoList({ initialTodos }: { initialTodos: TodoItem[] }) {
  const [todos, setTodos] = useState<TodoItem[]>(initialTodos);
  const [error, setError] = useState<string | null>(null);
  const [, startTransition] = useTransition();

  const [optimisticTodos, applyOptimisticToggle] = useOptimistic(
    todos,
    (currentTodos, update: { id: string; completed: boolean }) =>
      currentTodos.map((todo) =>
        todo.id === update.id ? { ...todo, completed: update.completed } : todo
      )
  );

  const handleToggle = (todo: TodoItem) => {
    const nextCompleted = !todo.completed;
    setError(null);

    startTransition(async () => {
      // 즉시 UI에 반영 (낙관적 업데이트)
      applyOptimisticToggle({ id: todo.id, completed: nextCompleted });

      try {
        const updated = await toggleTodoApi(todo.id, nextCompleted);
        setTodos((prev) => prev.map((t) => (t.id === updated.id ? updated : t)));
      } catch (err) {
        // 실패 시 setTodos를 호출하지 않으므로 transition 종료와 함께 자동 롤백됨
        setError(err instanceof Error ? err.message : '알 수 없는 오류');
      }
    });
  };

  return (
    <div>
      {error && <p role="alert">{error}</p>}
      <ul>
        {optimisticTodos.map((todo) => (
          <li key={todo.id}>
            <label>
              <input
                type="checkbox"
                checked={todo.completed}
                onChange={() => handleToggle(todo)}
              />
              {todo.title}
            </label>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

> [!NOTE]
> `useOptimistic`의 업데이트 함수는 반드시 **`startTransition` 또는 `<form action={...}>` 같은 Transition 컨텍스트 내부**에서 호출해야 합니다. 그렇지 않으면 React 19에서 경고가 발생합니다.

---

## 16.6 대용량 리스트 가상화(Virtualization)

DOM 노드가 10,000개 이상 렌더링되면 React의 재조정(reconciliation) 비용뿐만 아니라 브라우저의 레이아웃·페인트 비용이 급증합니다. **가상화(Virtualization)**는 현재 스크롤 뷰포트 안에 보이는 일부 항목(예: 15~25개)만 실제 DOM에 렌더링하는 기법입니다.

대표 라이브러리인 **`@tanstack/react-virtual`**을 사용한 예제입니다.

```tsx
import { useRef } from 'react';
import { useVirtualizer } from '@tanstack/react-virtual';

interface LogEntry {
  id: number;
  timestamp: string;
  message: string;
}

export function VirtualLogViewer({ logs }: { logs: LogEntry[] }) {
  const scrollRef = useRef<HTMLDivElement | null>(null);

  const virtualizer = useVirtualizer({
    count: logs.length,
    getScrollElement: () => scrollRef.current,
    estimateSize: () => 40, // 예상 행 높이(px)
    overscan: 6, // 스크롤 시 깜빡임 방지용 여유 렌더링 행 수
  });

  return (
    <div
      ref={scrollRef}
      className="h-[480px] overflow-auto rounded border border-slate-200"
    >
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: '100%',
          position: 'relative',
        }}
      >
        {virtualizer.getVirtualItems().map((virtualRow) => {
          const log = logs[virtualRow.index];
          return (
            <div
              key={log.id}
              data-index={virtualRow.index}
              ref={virtualizer.measureElement}
              style={{
                position: 'absolute',
                top: 0,
                left: 0,
                width: '100%',
                transform: `translateY(${virtualRow.start}px)`,
              }}
              className="flex items-center gap-3 border-b border-slate-100 px-3 py-2 text-sm"
            >
              <time className="text-slate-500">{log.timestamp}</time>
              <span className="truncate">{log.message}</span>
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

- 수만 건의 데이터가 있어도 실제 DOM에는 약 20~25개의 `<div>`만 유지됩니다.
- 가변 높이 행이 필요하다면 위 예제처럼 `ref={virtualizer.measureElement}`와 `data-index`를 연결해 실제 렌더링 높이를 자동 측정합니다.

---

## 16.7 React Compiler 개요

**React Compiler**는 빌드 타임(Babel/SWC/Vite 플러그인)에 React 컴포넌트와 훅을 정적으로 분석해 **필요한 메모이제이션(`useMemo`, `useCallback`, `React.memo` 수준의 캐싱)을 자동으로 삽입**하는 컴파일러입니다.

### React Compiler가 해결하는 문제

기존에는 개발자가 직접 의존성 배열을 관리하며 `useMemo`/`useCallback`/`React.memo`를 수동으로 작성했습니다. 이로 인해 코드가 장황해지고, 의존성 배열 누락 버그가 발생하며, 한 곳만 빠뜨려도 전체 메모이제이션 체인이 깨지는 문제가 있었습니다.

React Compiler는 **"Rules of React"**(렌더링의 순수성, props/state 불변성, 훅 규칙)를 지키는 코드를 대상으로 컴파일 시점에 세밀한 값 단위 캐싱 코드를 생성합니다.

```tsx
// 개발자가 작성하는 코드 (수동 memo/useCallback 없음)
function OrderSummary({ items, discountRate }: { items: Item[]; discountRate: number }) {
  const total = items.reduce((sum, item) => sum + item.price * item.qty, 0);
  const finalPrice = total * (1 - discountRate);

  return <PriceBadge value={finalPrice} />;
}
```

### Vite 프로젝트 설정 예시

```bash
npm install -D babel-plugin-react-compiler
```

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [['babel-plugin-react-compiler', {}]],
      },
    }),
  ],
});
```

> [!IMPORTANT]
> React Compiler를 도입해도 `useMemo`/`useCallback`이 즉시 금지되는 것은 아닙니다. Effect 의존성 안정성 등 **명시적인 참조 제어가 꼭 필요한 경우**에는 여전히 사용할 수 있으며, 빌드 전에 `eslint-plugin-react-hooks`의 컴파일러 규칙을 켜서 불변성 위반 코드를 먼저 정리하는 것이 안전합니다.

---

## 16.8 흔한 성능 실수와 베스트 프랙티스

| 안티패턴 | 해결 방법 |
| --- | --- |
| 측정 없이 모든 컴포넌트를 `React.memo`로 감싸기 | Profiler로 실제 병목을 확인한 뒤 선택적으로 적용 |
| 거대한 단일 Context에 자주 바뀌는 값(마우스 좌표 등) 넣기 | 상태/디스패치 Context 분리 또는 Zustand 같은 selector 기반 스토어 사용 |
| 배열 인덱스를 `key`로 사용해 재정렬 시 불필요한 DOM 재생성 | 고유하고 안정적인 `id`를 `key`로 사용 |
| 초기 번들에 차트·에디터·PDF 라이브러리 모두 포함 | `React.lazy` + `Suspense`로 라우트/기능별 코드 분할 |
| 수천 건의 테이블/로그를 그대로 `.map()`으로 렌더링 | `@tanstack/react-virtual`로 가상 스크롤 적용 |

---

## 요약

- 성능 최적화는 **React DevTools Profiler**와 `<Profiler>`로 실제 느린 커밋을 측정하는 것에서 시작합니다.
- `React.memo`, `useMemo`, `useCallback`은 비용이 큰 컴포넌트나 참조 안정성이 중요한 경우에만 사용하고, 가능하면 상태 분리(state push-down)를 먼저 적용합니다.
- `React.lazy`와 `Suspense`로 초기 번들을 줄이고, ErrorBoundary와 프리페칭으로 사용자 경험을 보완합니다.
- `useTransition`과 `useDeferredValue`는 긴급 업데이트와 비긴급 업데이트를 분리해 입력 반응성을 지켜줍니다.
- React 19의 `useOptimistic`은 서버 응답 전에 UI를 즉시 갱신하고 실패 시 자동 롤백하는 깔끔한 패턴을 제공합니다.
- 수천 개 이상의 목록은 가상화(`@tanstack/react-virtual`)로 DOM 비용을 획기적으로 줄입니다.
- React Compiler는 Rules of React를 준수하는 코드에 자동 메모이제이션을 적용해 수동 최적화 부담을 크게 덜어줍니다.

---

## 연습문제

1. **Profiler 병목 진단**: 입력창(`query`)과 3,000개의 항목을 렌더링하는 리스트가 한 컴포넌트에 있을 때, React DevTools Profiler로 타이핑 시의 렌더링 시간을 측정하고 `state push-down` 또는 `React.memo` 적용 전후의 수치를 비교해 보세요.
2. **비동기 `useTransition` 구현**: React 19에서 `startTransition(async () => { ... })`를 이용해 탭 전환 시 가상의 500ms API 호출을 수행하고, 응답을 기다리는 동안 이전 탭을 유지하면서 로딩 인디케이터를 표시하는 컴포넌트를 작성하세요.
3. **`useOptimistic` 좋아요 버튼**: 좋아요 클릭 시 즉시 카운트와 활성 상태를 토글하고, 30% 확률로 에러를 던지는 mock API와 연결해 실패 시 자동으로 이전 상태로 롤백되며 에러 메시지를 띄우는 `LikeButton`을 구현하세요.
4. **가상 리스트 전환**: 10,000개의 알림 로그를 일반 `.map()`으로 렌더링한 페이지와 `@tanstack/react-virtual`로 렌더링한 페이지의 DOM 노드 수(`document.querySelectorAll('*').length`)와 스크롤 프레임 드랍을 비교해 보세요.

---

[◀ 이전: 15장. 스타일링과 접근성](ch15-스타일링과접근성.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트 전략: Vitest와 RTL ▶](ch17-테스트전략_Vitest와RTL.md)
