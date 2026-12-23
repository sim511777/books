# 8장. useRef, useMemo, useCallback

[◀ 이전: 7장. useEffect와 사이드 이펙트](ch07-useEffect와사이드이펙트.md) | [📖 목차](00-목차.md) | [다음: 9장. 커스텀 훅 설계](ch09-커스텀훅설계.md)

---

7장에서는 외부 시스템과 컴포넌트를 동기화하는 `useEffect`를 살펴보았습니다. 이번 장에서는 **리렌더링을 유발하지 않는 참조 저장소 `useRef`**와, **불필요한 재연산 및 함수 재생성을 제어하는 `useMemo` / `useCallback`**을 다룹니다. 특히 React 19에서 `forwardRef` 없이 `ref`를 일반 prop으로 전달할 수 있게 된 변화와, 최신 React Compiler 시대에 메모이제이션을 언제 쓰고 언제 피해야 하는지까지 실무 관점에서 정리합니다.

## 학습 목표

- `useRef`로 DOM 요소에 안전하게 접근하고, TypeScript 타입을 정확히 지정할 수 있다.
- 리렌더링과 무관한 가변 값(타이머 ID, 이전 값, 클릭 횟수 등)을 `useRef`에 저장하고 `useState`와의 차이를 설명할 수 있다.
- React 19에서 `forwardRef` 없이 `ref`를 prop으로 받는 컴포넌트와 콜백 ref의 클린업 함수를 작성할 수 있다.
- `useMemo`와 `useCallback`의 동작 원리, 참조 동일성(referential equality)의 의미를 이해한다.
- 과도한 메모이제이션의 비용을 인지하고, 실제 성능 이득이 있는 상황에 한해 올바르게 적용할 수 있다.

---

## 1. `useRef`: 리렌더링 없이 값을 기억하는 상자

`useRef<T>(initialValue)`는 `{ current: T }` 형태의 평범한 JavaScript 객체를 반환합니다. 이 객체는 컴포넌트의 전체 생명주기 동안 **동일한 참조**를 유지하며, `ref.current`를 변경해도 **리렌더링이 발생하지 않습니다**.

```tsx
const myRef = useRef<number>(0);
// 반환값: { current: 0 }
```

### `useState` vs `useRef` vs 일반 변수

| 구분 | 리렌더링 시 값 유지 | 값 변경 시 리렌더링 유발 | 적합한 용도 |
| :--- | :---: | :---: | :--- |
| 일반 변수 (`let x = 0`) | 아니오 (매번 초기화) | 아니오 | 렌더 중 계산되는 임시 값 |
| `useState` | 예 | 예 | UI에 직접 반영되는 상태 |
| `useRef` | 예 | 아니오 | DOM 노드 참조, 타이머 ID, 외부 라이브러리 인스턴스, 직전 값 보관 |

> [!TIP]
> 렌더링 결과(JSX)에 표시되어야 하는 값은 반드시 `useState`로 관리하세요. `ref.current`를 JSX에서 직접 읽으면 값이 바뀌어도 화면이 갱신되지 않습니다.

---

## 2. DOM 요소 참조와 TypeScript 타입 지정

React는 선언적 UI 라이브러리이므로 대부분의 작업은 state와 props로 처리합니다. 하지만 다음과 같은 경우에는 실제 DOM 노드에 직접 명령형으로 접근해야 합니다.

- `<input>`에 포커스 이동(`focus()`) 또는 텍스트 선택(`select()`)
- 특정 섹션으로 스크롤(`scrollIntoView()`)
- 요소의 크기나 위치 측정(`getBoundingClientRect()`)
- `<video>`, `<audio>`, `<canvas>` API 제어
- 차트·에디터 같은 비-React 라이브러리 마운트

```tsx
import { useRef } from 'react';

export function SearchInput() {
  // 초기값은 반드시 null, 제네릭은 해당 DOM 요소 타입
  const inputRef = useRef<HTMLInputElement>(null);

  const handleFocus = () => {
    // optional chaining으로 null 가능성 안전하게 처리
    inputRef.current?.focus();
    inputRef.current?.select();
  };

  return (
    <div style={{ display: 'flex', gap: '8px' }}>
      <input
        ref={inputRef}
        type="search"
        placeholder="검색어를 입력하세요"
      />
      <button type="button" onClick={handleFocus}>
        검색창으로 이동
      </button>
    </div>
  );
}
```

### React 19의 `useRef` 타입 주의사항

React 19(`@types/react@19`)에서는 `useRef<T>()`처럼 인자를 생략하는 오버로드가 제거되고 초기값 전달이 필수가 되었습니다. 또한 `useRef<HTMLInputElement>(null)`은 `RefObject<HTMLInputElement | null>`을 반환하며, 과거 React 18의 `LegacyRef`/`MutableRefObject` 구분이 정리되었습니다.

```tsx
// React 19에서 권장하는 DOM ref 선언
const inputRef = useRef<HTMLInputElement>(null);
const sectionRef = useRef<HTMLElement>(null);
const canvasRef = useRef<HTMLCanvasElement>(null);

// React 19에서 타입 에러가 발생하는 패턴 (인자 누락)
// const badRef = useRef<number>(); // ❌ Expected 1 arguments, but got 0.
const timerRef = useRef<ReturnType<typeof setInterval> | null>(null); // ✅
```

### 동적 리스트의 DOM 참조: 콜백 Ref 활용

항목 개수가 가변적인 리스트에서는 훅을 반복문 안에서 호출할 수 없으므로, **하나의 `Map`을 ref에 저장하고 콜백 ref로 노드를 등록/해제**합니다. React 19부터는 콜백 ref에서 **클린업 함수를 반환**할 수 있어 해제 로직이 훨씬 깔끔해졌습니다.

```tsx
import { useRef } from 'react';

interface Section {
  id: string;
  title: string;
}

const SECTIONS: Section[] = [
  { id: 'intro', title: '소개' },
  { id: 'features', title: '주요 기능' },
  { id: 'pricing', title: '요금제' },
];

export function SectionNavigator() {
  const nodeMapRef = useRef<Map<string, HTMLElement>>(new Map());

  const scrollToSection = (id: string) => {
    const node = nodeMapRef.current.get(id);
    node?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  };

  return (
    <div>
      <nav style={{ display: 'flex', gap: '8px', marginBottom: '16px' }}>
        {SECTIONS.map((s) => (
          <button key={s.id} type="button" onClick={() => scrollToSection(s.id)}>
            {s.title}
          </button>
        ))}
      </nav>

      {SECTIONS.map((s) => (
        <section
          key={s.id}
          ref={(node) => {
            if (!node) return;
            const map = nodeMapRef.current;
            map.set(s.id, node);
            // React 19: 요소가 언마운트될 때 호출되는 콜백 ref 클린업
            return () => {
              map.delete(s.id);
            };
          }}
          style={{ height: '300px', border: '1px solid #ddd', padding: '16px' }}
        >
          <h2>{s.title}</h2>
        </section>
      ))}
    </div>
  );
}
```

> [!NOTE]
> 콜백 ref가 클린업 함수를 반환하면, React 19는 요소가 DOM에서 제거될 때 예전처럼 `ref(null)`을 호출하는 대신 반환된 클린업 함수를 호출합니다.

---

## 3. React 19: `forwardRef` 없는 `ref` prop 전달

React 18까지는 함수 컴포넌트에 `ref`를 전달하려면 반드시 `forwardRef`로 감싸야 했습니다. React 19부터는 **`ref`가 일반 prop처럼 전달**되므로 `forwardRef`가 사실상 불필요해졌습니다.

```tsx
// React 19 방식: forwardRef 없이 ref를 일반 prop으로 수신
import type { ComponentPropsWithRef } from 'react';

interface TextFieldProps extends ComponentPropsWithRef<'input'> {
  label: string;
  error?: string;
}

export function TextField({ label, error, id, ref, ...rest }: TextFieldProps) {
  const fieldId = id ?? label;

  return (
    <div style={{ display: 'flex', flexDirection: 'column', gap: '4px' }}>
      <label htmlFor={fieldId}>{label}</label>
      <input
        id={fieldId}
        ref={ref}
        aria-invalid={Boolean(error)}
        {...rest}
      />
      {error && (
        <span role="alert" style={{ color: '#dc2626', fontSize: '0.875rem' }}>
          {error}
        </span>
      )}
    </div>
  );
}
```

이제 부모 컴포넌트는 기본 HTML 태그와 동일한 방식으로 `ref`를 넘길 수 있습니다.

```tsx
import { useRef } from 'react';
import { TextField } from './TextField';

export function LoginForm() {
  const emailRef = useRef<HTMLInputElement>(null);

  const handleReset = () => {
    if (emailRef.current) {
      emailRef.current.value = '';
      emailRef.current.focus();
    }
  };

  return (
    <form>
      <TextField ref={emailRef} label="이메일" type="email" placeholder="user@example.com" />
      <button type="button" onClick={handleReset}>
        초기화 후 포커스
      </button>
    </form>
  );
}
```

### 꼭 필요한 메서드만 노출하기: `useImperativeHandle`

부모가 자식 DOM 노드 전체를 마음대로 조작하지 못하게 제한하고, `focus()`나 `clear()`처럼 정의된 인터페이스만 공개하고 싶다면 `useImperativeHandle`을 사용합니다.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface SearchBoxHandle {
  focus: () => void;
  clear: () => void;
}

interface SearchBoxProps {
  ref?: Ref<SearchBoxHandle>;
  onSearch: (query: string) => void;
}

export function SearchBox({ ref, onSearch }: SearchBoxProps) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current?.focus();
    },
    clear() {
      if (inputRef.current) {
        inputRef.current.value = '';
      }
    },
  }));

  return (
    <input
      ref={inputRef}
      type="search"
      onKeyDown={(e) => {
        if (e.key === 'Enter') {
          onSearch(e.currentTarget.value);
        }
      }}
    />
  );
}
```

---

## 4. 리렌더링과 무관한 가변 값 보관하기

`useRef`는 DOM 참조 외에도 "컴포넌트 인스턴스별 비공개 저장소"로 자주 쓰입니다. 대표적인 예시는 **스톱워치의 `intervalId` 보관**입니다.

```tsx
import { useEffect, useRef, useState } from 'react';

export function Stopwatch() {
  const [elapsedMs, setElapsedMs] = useState(0);
  const [isRunning, setIsRunning] = useState(false);

  // 타이머 ID는 화면에 표시되지 않으므로 ref에 저장
  const timerIdRef = useRef<ReturnType<typeof setInterval> | null>(null);
  const startTimeRef = useRef<number>(0);

  const handleStart = () => {
    if (isRunning) return;
    setIsRunning(true);
    startTimeRef.current = Date.now() - elapsedMs;

    timerIdRef.current = setInterval(() => {
      setElapsedMs(Date.now() - startTimeRef.current);
    }, 10);
  };

  const handleStop = () => {
    if (timerIdRef.current !== null) {
      clearInterval(timerIdRef.current);
      timerIdRef.current = null;
    }
    setIsRunning(false);
  };

  const handleReset = () => {
    handleStop();
    setElapsedMs(0);
  };

  // 언마운트 시 타이머 정리
  useEffect(() => {
    return () => {
      if (timerIdRef.current !== null) {
        clearInterval(timerIdRef.current);
      }
    };
  }, []);

  return (
    <div>
      <p style={{ fontVariantNumeric: 'tabular-nums', fontSize: '2rem' }}>
        {(elapsedMs / 1000).toFixed(2)}s
      </p>
      <div style={{ display: 'flex', gap: '8px' }}>
        <button type="button" onClick={handleStart} disabled={isRunning}>
          시작
        </button>
        <button type="button" onClick={handleStop} disabled={!isRunning}>
          정지
        </button>
        <button type="button" onClick={handleReset}>
          초기화
        </button>
      </div>
    </div>
  );
}
```

### 주의: 렌더링 중에 `ref.current`를 읽거나 쓰지 않기

React는 렌더링 함수가 순수(pure)하다고 가정합니다. 렌더링 본문에서 `ref.current`를 읽거나 수정하면 Concurrent 렌더링 및 Strict Mode에서 예측 불가능한 결과가 발생합니다.

```tsx
// ❌ 안티패턴: 렌더 중에 ref 변경
function BadCounter() {
  const renderCountRef = useRef(0);
  renderCountRef.current += 1; // Strict Mode에서 두 번 증가함
  return <p>렌더 횟수: {renderCountRef.current}</p>;
}

// ✅ 올바른 패턴: 이벤트 핸들러나 useEffect 안에서만 ref 변경
function GoodComponent({ value }: { value: string }) {
  const latestValueRef = useRef(value);
  useEffect(() => {
    latestValueRef.current = value;
  }, [value]);

  const handleClick = () => {
    console.log('클릭 시점 값:', latestValueRef.current);
  };

  return <button onClick={handleClick}>확인</button>;
}
```

---

## 5. `useMemo`와 `useCallback`: 메모이제이션의 본질

JavaScript에서 객체(`{}`), 배열(`[]`), 함수(`() => {}`)는 **렌더링마다 새로 생성**됩니다. 내용이 완전히 같아도 참조 주소가 달라 `Object.is(prev, next)`는 `false`가 됩니다.

```mermaid
flowchart TD
    A["부모 컴포넌트 리렌더링"] --> B{"메모이제이션 적용?"}
    B -- "아니오" --> C["배열/객체/함수 새로 생성 (새 참조)"]
    C --> D["자식 React.memo 비교 실패 / useEffect 재실행"]
    B -- "useMemo / useCallback" --> E{"의존성 배열 값 변경?"}
    E -- "아니오" --> F["이전 계산 결과/함수 참조 재사용"]
    E -- "예" --> C
```

### `useMemo`: 비용이 큰 계산 결과 또는 객체 참조 캐싱

```tsx
import { useMemo, useState } from 'react';

interface Product {
  id: number;
  name: string;
  category: string;
  price: number;
}

interface ProductListProps {
  products: Product[];
}

export function ProductList({ products }: ProductListProps) {
  const [query, setQuery] = useState('');
  const [sortBy, setSortBy] = useState<'name' | 'price'>('name');
  const [darkMode, setDarkMode] = useState(false);

  // darkMode가 바뀔 때는 필터링/정렬을 다시 수행하지 않음
  const visibleProducts = useMemo(() => {
    const normalized = query.trim().toLowerCase();
    return products
      .filter((p) => p.name.toLowerCase().includes(normalized))
      .toSorted((a, b) =>
        sortBy === 'price' ? a.price - b.price : a.name.localeCompare(b.name, 'ko')
      );
  }, [products, query, sortBy]);

  return (
    <div style={{ background: darkMode ? '#1e293b' : '#fff', color: darkMode ? '#fff' : '#000' }}>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="상품 검색"
      />
      <select value={sortBy} onChange={(e) => setSortBy(e.target.value as 'name' | 'price')}>
        <option value="name">이름순</option>
        <option value="price">가격순</option>
      </select>
      <button type="button" onClick={() => setDarkMode((prev) => !prev)}>
        테마 전환
      </button>
      <ul>
        {visibleProducts.map((p) => (
          <li key={p.id}>
            {p.name} — {p.price.toLocaleString()}원
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### `useCallback`: 함수 참조 고정

`useCallback(fn, deps)`는 사실상 `useMemo(() => fn, deps)`의 단축 문법입니다. 함수 자체의 생성 비용은 매우 작기 때문에, `useCallback`은 **함수의 참조 동일성이 실제로 중요할 때**만 의미가 있습니다.

```tsx
import { memo, useCallback, useState } from 'react';

interface TodoRowProps {
  id: number;
  title: string;
  done: boolean;
  onToggle: (id: number) => void;
}

// React.memo로 감싸야 onToggle의 참조 고정이 리렌더링 방지로 이어짐
const TodoRow = memo(function TodoRow({ id, title, done, onToggle }: TodoRowProps) {
  console.log(`TodoRow render: ${id}`);
  return (
    <li>
      <label>
        <input type="checkbox" checked={done} onChange={() => onToggle(id)} />
        <span style={{ textDecoration: done ? 'line-through' : 'none' }}>{title}</span>
      </label>
    </li>
  );
});

export function TodoBoard() {
  const [todos, setTodos] = useState([
    { id: 1, title: 'useRef 정리하기', done: false },
    { id: 2, title: 'useMemo 벤치마크', done: false },
  ]);
  const [note, setNote] = useState('');

  // 함수형 업데이트를 사용해 todos를 의존성 배열에서 제거
  const handleToggle = useCallback((id: number) => {
    setTodos((prev) =>
      prev.map((todo) => (todo.id === id ? { ...todo, done: !todo.done } : todo))
    );
  }, []);

  return (
    <div>
      <input
        value={note}
        onChange={(e) => setNote(e.target.value)}
        placeholder="메모 입력 (TodoRow는 리렌더되지 않음)"
      />
      <ul>
        {todos.map((todo) => (
          <TodoRow
            key={todo.id}
            id={todo.id}
            title={todo.title}
            done={todo.done}
            onToggle={handleToggle}
          />
        ))}
      </ul>
    </div>
  );
}
```

메모를 입력할 때 콘솔 출력은 다음과 같이 나타납니다.

```text
# note 입력 시 TodoRow는 props가 동일하므로 리렌더링되지 않음
(출력 없음)
# 1번 항목 체크 시 해당 항목만 리렌더링
TodoRow render: 1
```

---

## 6. 언제 쓰고, 언제 피해야 하는가?

메모이제이션은 공짜가 아닙니다. 의존성 배열 비교 비용과 이전 결과·클로저를 메모리에 유지하는 비용이 매 렌더링마다 발생합니다.

### ✅ 사용을 권장하는 경우

1. **측정 결과 계산이 실제로 느릴 때**: 수천 건 이상의 정렬·필터링·통계 집계 등 (Chrome DevTools Performance 또는 `console.time`으로 확인).
2. **`React.memo`로 감싼 자식 컴포넌트에 객체/배열/함수를 prop으로 넘길 때**: 자식 쪽에 `memo`가 없으면 부모 리렌더 시 어차피 함께 리렌더됩니다.
3. **다른 훅(`useEffect`, `useMemo`, `useCallback`)의 의존성으로 들어갈 때**: 매 렌더 새 참조가 생겨 이펙트가 무한 루프에 빠지거나 불필요하게 재실행되는 것을 방지합니다.
4. **Context Provider의 `value` 객체**: 10장에서 자세히 다루듯 `value` 객체 참조가 매번 바뀌면 모든 소비자가 리렌더링됩니다.

### ❌ 피해야 하는 경우 (불필요한 메모이제이션)

```tsx
// ❌ 단순 원시 연산에 useMemo는 오히려 오버헤드
const fullName = useMemo(() => `${firstName} ${lastName}`, [firstName, lastName]);
// ✅
const fullName = `${firstName} ${lastName}`;

// ❌ memo 없는 일반 button/자식에 useCallback은 효과가 없음
const handleClick = useCallback(() => setCount((c) => c + 1), []);
return <button onClick={handleClick}>+</button>;

// ❌ JSX children을 감싸는 것보다 컴포넌트 합성이 더 깔끔함
// 상태가 자주 바뀌는 영역을 별도 컴포넌트로 내려보내기(state colocation)
```

> [!IMPORTANT]
> **React Compiler 시대의 관점**: React Compiler를 프로젝트에 도입하면 컴파일러가 많은 메모이제이션을 자동으로 처리합니다. 수동 `useMemo`/`useCallback`은 **컴포넌트 구조 개선(상태 내리기, `children` 합성)** 이후에도 병목이 확인된 곳이나 **참조 동일성이 외부 계약(이펙트 의존성 등)인 곳**에만 집중하는 것이 가장 유지보수하기 좋은 전략입니다.

---

## 요약

- **`useRef`**는 `{ current }` 객체를 컴포넌트 생명주기 동안 유지하며, 변경 시 리렌더링을 유발하지 않는다.
- **DOM 참조**는 `useRef<HTMLInputElement>(null)`처럼 초기값 `null`을 명시하고, 동적 리스트에서는 콜백 ref와 **React 19의 클린업 반환 함수**를 활용한다.
- **React 19**에서는 `forwardRef` 없이 `ref`를 일반 prop으로 받아 하위 DOM에 연결할 수 있다. 공개 API를 제한할 때만 `useImperativeHandle`을 사용한다.
- **`useMemo`**는 비용이 큰 계산 결과나 객체 참조를, **`useCallback`**은 함수 참조를 캐싱한다.
- **메모이제이션을 적용하기 전에** 상태 배치 조정(colocation)과 컴포넌트 합성을 먼저 검토하고, `React.memo`·의존성 배열·실측 병목이 있는 곳에만 적용한다.

---

## 연습문제

1. **자동 포커스 인증코드 입력기 만들기**: 4자리의 `<input maxLength={1} />`을 구성하고, 한 글자를 입력하면 자동으로 다음 입력칸으로 포커스가 이동하며 Backspace로 빈 칸에서 이전 칸으로 이동하는 컴포넌트를 `useRef`와 콜백 ref로 구현해 보세요.
2. **React 19 커스텀 `Modal` ref 노출**: `forwardRef`를 사용하지 않고 `ref` prop과 `useImperativeHandle`을 이용해 부모가 `modalRef.current?.open()`과 `modalRef.current?.close()`만 호출할 수 있는 `Modal` 컴포넌트를 작성해 보세요.
3. **이전 값 추적 훅 준비하기**: `useState`의 현재 값과 직전 렌더의 값을 함께 보여주는 카운터 컴포넌트를 `useRef`와 `useEffect`를 활용해 구현해 보세요. (렌더 본문에서 `ref.current`를 쓰지 않도록 주의하세요.)
4. **불필요한 메모이제이션 리팩터링**: 다음 코드에서 효과가 없거나 오히려 해로운 `useMemo`/`useCallback`을 찾아 제거하고, 왜 그렇게 판단했는지 근거를 정리해 보세요.
   - `const isAdult = useMemo(() => age >= 19, [age]);`
   - `const onReset = useCallback(() => setKeyword(''), []);` (일반 `<button onClick={onReset}>`에 전달)
   - `const filtered = useMemo(() => items.filter(i => i.active), [items]);` (`items`가 1만 건이며 `React.memo` 자식 테이블에 전달됨)

---

[◀ 이전: 7장. useEffect와 사이드 이펙트](ch07-useEffect와사이드이펙트.md) | [📖 목차](00-목차.md) | [다음: 9장. 커스텀 훅 설계](ch09-커스텀훅설계.md)
