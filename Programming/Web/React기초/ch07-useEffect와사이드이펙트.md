# 7장. useEffect와 사이드 이펙트

[◀ 이전: 리스트, 조건부 렌더링, Key](ch06-리스트_조건부렌더링_Key.md) | [📖 목차](00-목차.md) | [다음: useRef, useMemo, useCallback ▶](ch08-useRef_useMemo_useCallback.md)

---

## 학습 목표

이 장을 마치면 다음 내용을 이해하고 안전하게 구현할 수 있습니다.

- `useEffect`의 본질이 “라이프사이클 메서드”가 아니라 **외부 시스템과의 동기화**임을 설명할 수 있다.
- **의존성 배열(Dependency Array)** 의 세 가지 형태(`생략`, `[]`, `[a, b]`)와 동작 차이를 구분한다.
- **클린업(Cleanup) 함수**가 실행되는 정확한 시점과 메모리 누수 방지 패턴을 익힌다.
- `AbortController`를 활용해 **경쟁 상태(Race Condition) 없는 안전한 데이터 fetch**를 구현한다.
- React 공식 문서의 핵심 가이드인 **“You Might Not Need an Effect”** 원칙에 따라 불필요한 `useEffect`를 제거할 수 있다.

---

## 7.1 `useEffect` 생명주기와 실행 시점

React 컴포넌트의 렌더 단계는 순수해야 합니다. 하지만 실제 애플리케이션에서는 브라우저 API(`document.title`, `localStorage`), 타이머(`setInterval`), WebSocket 구독, 외부 서버 HTTP 요청처럼 **React 바깥의 외부 시스템과 동기화**해야 하는 작업(Side Effect)이 반드시 필요합니다.

`useEffect`는 **커밋 단계가 끝나고 브라우저가 화면을 그린 뒤(Paint 이후)** 비동기로 실행됩니다.

```text
1. Render Phase      → 컴포넌트 함수 실행, JSX 계산
2. Commit Phase      → 변경사항을 실제 DOM에 반영
3. Browser Paint     → 사용자가 화면에서 새 UI를 확인
4. useEffect 실행    → 외부 시스템과 동기화 (비동기)
```

다음 렌더링에서 의존성 값이 바뀌어 이펙트가 다시 실행되어야 할 때는 다음 순서로 동작합니다.

```text
1. 이전 렌더링의 Cleanup 함수 실행 (이전 구독/타이머/요청 정리)
2. 새 렌더링의 Effect 본문 실행 (새 값으로 동기화)
```

그리고 컴포넌트가 화면에서 제거(Unmount)될 때 마지막으로 Cleanup 함수가 한 번 더 실행됩니다.

---

## 7.2 의존성 배열(Dependency Array)의 세 가지 형태

`useEffect(setup, dependencies?)`의 두 번째 인자는 React에게 **“이 값들 중 하나라도 이전 렌더링과 달라졌을 때만 Effect를 다시 실행해 달라”** 고 알려주는 목록입니다.

| 형태 | 실행 시점 | 주요 용도 |
| --- | --- | --- |
| 의존성 배열 생략 `useEffect(() => {})` | 마운트 + **모든 리렌더링** 이후 | 거의 사용하지 않음 (성능·무한루프 위험) |
| 빈 배열 `useEffect(() => {}, [])` | **마운트 시 1회**만 실행 | 컴포넌트 생애에 한 번만 필요한 외부 구독/초기화 |
| 값 지정 `useEffect(() => {}, [a, b])` | 마운트 + `a` 또는 `b`가 `Object.is`로 바뀔 때 | 특정 props/state와 외부 시스템을 동기화 |

### 흔한 실수: 의존성을 빼먹거나 무한 루프를 만드는 경우

```tsx
import { useEffect, useState } from 'react';

export function DocumentTitleSync({ count }: { count: number }) {
  // 올바른 예: effect 안에서 참조하는 반응형 값(count)을 의존성에 명시
  useEffect(() => {
    document.title = `알림 (${count})`;
  }, [count]);

  return <p>현재 알림 수: {count}</p>;
}

// 무한 루프 예시 — 절대 이렇게 작성하지 마세요!
function InfiniteLoopExample() {
  const [items, setItems] = useState<string[]>([]);

  useEffect(() => {
    // 새 배열 참조가 만들어질 때마다 items가 바뀐 것으로 판단 -> 다시 Effect 실행!
    setItems([...items, '새 항목']);
  }, [items]);

  return <div>{items.length}</div>;
}
```

ESLint의 `eslint-plugin-react-hooks`(`exhaustive-deps` 규칙) 경고를 억지로 무시하거나 끄면, 오래된 값을 참조하는 **Stale Closure 버그**가 생깁니다. 경고가 뜨면 의존성을 빼기보다 **왜 그 값이 계속 바뀌는지** 구조를 먼저 점검하세요.

---

## 7.3 클린업(Cleanup) 함수

타이머, 이벤트 리스너, WebSocket 연결 같은 작업은 컴포넌트가 사라지거나 의존성이 바뀔 때 반드시 정리해야 합니다. 그렇지 않으면 메모리 누수나 중복 실행 버그가 발생합니다.

```tsx
import { useEffect, useState } from 'react';

export function WindowWidthTracker() {
  const [width, setWidth] = useState(() => window.innerWidth);

  useEffect(() => {
    const handleResize = () => {
      setWidth(window.innerWidth);
    };

    window.addEventListener('resize', handleResize);

    // Cleanup: 언마운트 시 리스너 제거
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []);

  return <p>현재 창 너비: {width}px</p>;
}
```

### `<StrictMode>`에서 Effect가 두 번 실행되는 이유

React 19 개발 모드의 `<StrictMode>`는 마운트 시 **Setup → Cleanup → Setup** 순서로 Effect를 한 번 더 실행합니다. 이는 실제 버그가 아니라 **“Cleanup이 빠진 Effect가 없는지”** 개발 단계에서 미리 검증해 주는 안전장치입니다. 프로덕션 빌드에서는 한 번만 실행됩니다.

---

## 7.4 `AbortController`로 안전한 데이터 Fetch 구현하기

검색어(`userId`, `query`)가 빠르게 바뀔 때 `useEffect` 안에서 `fetch`를 호출하면 **경쟁 상태(Race Condition)** 가 발생할 수 있습니다. 예를 들어 1번 요청이 느리게 끝나고 2번 요청이 먼저 끝나면, 마지막에 1번 응답이 화면을 덮어써 버립니다.

이를 막으려면 `useEffect` 클린업에서 **`AbortController.abort()`** 로 이전 요청을 취소해야 합니다.

```tsx
import { useEffect, useState } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUser() {
      setIsLoading(true);
      setError(null);

      try {
        const res = await fetch(
          `https://jsonplaceholder.typicode.com/users/${userId}`,
          { signal: controller.signal }
        );

        if (!res.ok) {
          throw new Error(`HTTP 오류: ${res.status}`);
        }

        const data = (await res.json()) as User;
        setUser(data);
      } catch (err) {
        // 요청이 취소되어 발생한 AbortError는 실제 에러로 취급하지 않음
        if (err instanceof DOMException && err.name === 'AbortError') {
          return;
        }
        setError(
          err instanceof Error ? err.message : '알 수 없는 오류가 발생했습니다.'
        );
      } finally {
        // 취소된 요청이 새 요청의 로딩 상태를 끄지 않도록 확인
        if (!controller.signal.aborted) {
          setIsLoading(false);
        }
      }
    }

    void fetchUser();

    // userId가 바뀌거나 언마운트될 때 진행 중인 요청 취소
    return () => {
      controller.abort();
    };
  }, [userId]);

  if (isLoading) return <p>사용자 정보를 불러오는 중...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (!user) return <p>사용자 정보가 없습니다.</p>;

  return (
    <article>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </article>
  );
}
```

> **React 19 참고**: 실제 프로덕션 앱에서는 TanStack Query(React Query), SWR, 또는 Next.js/Router의 데이터 로더, React 19의 `use()` 훅과 Suspense를 활용해 캐싱·중복 요청 제거·재시도까지 체계적으로 관리하는 경우가 많습니다. 하지만 기본 `useEffect` + `AbortController` 패턴을 이해해 두면 어떤 라이브러리를 쓰든 원리를 명확히 파악할 수 있습니다.

---

## 7.5 “You Might Not Need an Effect”

React 공식 문서가 가장 강조하는 원칙 중 하나는 **불필요한 `useEffect`를 쓰지 않는 것**입니다. `useEffect`는 React 외부와 동기화할 때만 필요하며, 아래 상황에서는 Effect가 오히려 버그와 불필요한 리렌더링을 유발합니다.

### 사례 1: props/state에서 계산 가능한 파생 상태

```tsx
// 나쁜 예: fullName을 state + useEffect로 동기화 (불필요한 2회 렌더링)
function BadFullName({ firstName, lastName }: { firstName: string; lastName: string }) {
  const [fullName, setFullName] = useState('');

  useEffect(() => {
    setFullName(`${firstName} ${lastName}`);
  }, [firstName, lastName]);

  return <p>{fullName}</p>;
}

// 좋은 예: 렌더링 중에 바로 계산
function GoodFullName({ firstName, lastName }: { firstName: string; lastName: string }) {
  const fullName = `${firstName} ${lastName}`;
  return <p>{fullName}</p>;
}
```

### 사례 2: 사용자 이벤트에 반응해야 하는 로직

버튼 클릭으로 구매 요청을 보내거나 알림 토스트를 띄우는 일은 `useEffect`가 아니라 **이벤트 핸들러**에서 직접 수행해야 합니다.

```tsx
// 좋은 예: 버튼 클릭이라는 명확한 이벤트 안에서 처리
function BuyButton({ productId }: { productId: string }) {
  const handleBuy = async () => {
    await fetch(`/api/orders/${productId}`, { method: 'POST' });
    alert('주문이 완료되었습니다.');
  };

  return (
    <button type="button" onClick={() => void handleBuy()}>
      구매하기
    </button>
  );
}
```

### 사례 3: props 변경 시 모든 내부 상태 초기화

`useEffect` 안에서 `setComment('')`처럼 초기화하는 대신, 6장에서 배운 **`key` prop**을 사용하세요.

```tsx
// 좋은 예: userId가 바뀌면 React가 컴포넌트를 새로 마운트해 깔끔하게 초기화
<ProfileForm key={userId} userId={userId} />
```

---

## 요약

- `useEffect`는 브라우저 페인트 이후 비동기로 실행되며, React 컴포넌트를 **외부 시스템과 동기화**하기 위한 도구다.
- 의존성 배열은 Effect 내부에서 사용하는 모든 반응형 값을 포함해야 하며, `exhaustive-deps` 규칙을 지키는 것이 Stale Closure 버그를 막는 지름길이다.
- 이벤트 리스너, 타이머, 구독, HTTP 요청은 반드시 **Cleanup 함수**에서 정리한다.
- 데이터 fetch 시에는 `AbortController`를 사용해 경쟁 상태(Race Condition)와 언마운트 이후 상태 업데이트를 방지한다.
- 파생 데이터 계산, 이벤트 응답 처리, props 변경에 따른 상태 초기화에는 `useEffect`가 필요하지 않다.

---

## 연습문제

1. **스톱워치 구현**: `시작`, `일시정지`, `초기화` 버튼을 가진 스톱워치를 만드세요. `isRunning`이 `true`일 때만 `setInterval`이 동작하고, 일시정지나 언마운트 시 `clearInterval`로 반드시 정리하도록 구현하세요.
2. **디바운스 검색 요청**: 검색어 입력 후 300ms 동안 추가 입력이 없을 때만 API를 호출하고, 그 사이에 입력이 바뀌면 `clearTimeout`과 `controller.abort()`로 이전 타이머와 요청을 모두 취소하도록 작성하세요.
3. **불필요한 Effect 리팩터링**: `items` 배열과 `searchTerm` 문자열을 받아 `useEffect` 안에서 `setFilteredItems(...)`를 호출하는 코드를, `useEffect`와 `filteredItems` state 없이 순수 계산식으로 리팩터링해 보세요.

---

[◀ 이전: 리스트, 조건부 렌더링, Key](ch06-리스트_조건부렌더링_Key.md) | [📖 목차](00-목차.md) | [다음: useRef, useMemo, useCallback ▶](ch08-useRef_useMemo_useCallback.md)
