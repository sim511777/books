# 6장. 리스트, 조건부 렌더링, Key

[◀ 이전: 렌더링 원리와 리렌더링](ch05-렌더링원리와리렌더링.md) | [📖 목차](00-목차.md) | [다음: useEffect와 사이드 이펙트 ▶](ch07-useEffect와사이드이펙트.md)

---

## 학습 목표

이 장을 마치면 다음 내용을 이해하고 안전하게 구현할 수 있습니다.

- `Array.prototype.map()`과 `filter()`를 활용해 동적 리스트를 렌더링할 수 있다.
- 조건부 렌더링에서 삼항 연산자, `&&`, 조기 반환(Early Return)을 상황에 맞게 선택한다.
- **`{count && <Component />}`처럼 `&&` 왼쪽에 숫자가 올 때 화면에 `0`이 렌더링되는 함정**을 이해하고 피한다.
- **`key` prop의 역할**과 배열 인덱스(`index`)를 key로 썼을 때 상태가 망가지는 이유를 설명할 수 있다.
- `Fragment`(`<>...</>`, `<Fragment key={...}>`)로 불필요한 DOM 래퍼를 제거한다.

---

## 6.1 `map()`과 `filter()`로 리스트 렌더링하기

React는 배열로 반환된 JSX 요소들을 순서대로 화면에 그립니다. 실무에서는 `filter()`로 조건에 맞는 데이터만 추린 뒤 `map()`으로 JSX로 변환하는 패턴을 가장 많이 사용합니다.

```tsx
interface Product {
  id: string;
  name: string;
  price: number;
  inStock: boolean;
}

const PRODUCTS: Product[] = [
  { id: 'p-101', name: '기계식 키보드', price: 129000, inStock: true },
  { id: 'p-102', name: '버티컬 마우스', price: 65000, inStock: false },
  { id: 'p-103', name: 'USB-C 허브', price: 48000, inStock: true },
];

export function ProductList() {
  const availableProducts = PRODUCTS.filter((product) => product.inStock);

  return (
    <section>
      <h2>재고 있는 상품 ({availableProducts.length}개)</h2>
      <ul>
        {availableProducts.map((product) => (
          <li key={product.id}>
            <strong>{product.name}</strong> — {product.price.toLocaleString('ko-KR')}원
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### TypeScript 타입 체크 팁

`map()` 콜백의 매개변수 타입은 원본 배열(`Product[]`)에서 자동 추론됩니다. 단, `key`로 사용할 식별자는 고유하고 변하지 않는 문자열이나 숫자(`product.id`)여야 합니다.

---

## 6.2 조건부 렌더링 패턴과 `&&`의 `0` 함정

React에서 조건에 따라 다른 UI를 보여주는 대표적인 방법은 세 가지입니다.

### 1) 조기 반환 (Early Return)

로딩 중, 에러, 빈 상태처럼 전체 뷰가 달라질 때는 컴포넌트 상단에서 먼저 반환하면 코드가 깔끔해집니다.

```tsx
interface UserBadgeProps {
  isLoading: boolean;
  error: string | null;
  username: string | null;
}

export function UserBadge({ isLoading, error, username }: UserBadgeProps) {
  if (isLoading) return <p>불러오는 중...</p>;
  if (error) return <p role="alert">오류: {error}</p>;
  if (!username) return <p>게스트</p>;

  return <span>안녕하세요, {username}님</span>;
}
```

### 2) 삼항 연산자 (`condition ? A : B`)

두 UI 중 하나를 반드시 선택해야 할 때 가장 명확합니다.

```tsx
function LoginButton({ isLoggedIn }: { isLoggedIn: boolean }) {
  return isLoggedIn ? (
    <button type="button">로그아웃</button>
  ) : (
    <button type="button">로그인</button>
  );
}
```

### 3) 논리 AND 연산자 (`&&`)와 **`0` 함정**

특정 조건이 참일 때만 요소를 보여 주고 싶을 때 `&&`를 자주 씁니다. 그런데 **왼쪽 피연산자가 숫자 `0`이면 React는 `0`을 그대로 화면에 그려 버립니다!**

```tsx
interface NotificationListProps {
  items: string[];
}

export function NotificationList({ items }: NotificationListProps) {
  return (
    <div>
      {/* 위험: items가 빈 배열 []이면 items.length는 0이고, 화면에 숫자 "0"이 출력됨! */}
      {items.length && <ul>{items.map((item) => <li key={item}>{item}</li>)}</ul>}

      {/* 안전 1: 명시적 비교로 boolean 만들기 (권장) */}
      {items.length > 0 && (
        <ul>
          {items.map((item) => (
            <li key={item}>{item}</li>
          ))}
        </ul>
      )}

      {/* 안전 2: Boolean()으로 변환 */}
      {Boolean(items.length) && <p>새 알림이 있습니다.</p>}

      {/* 안전 3: 빈 상태도 함께 표현할 때는 삼항 연산자 사용 */}
      {items.length > 0 ? (
        <p>읽지 않은 알림 {items.length}개</p>
      ) : (
        <p>새 알림이 없습니다.</p>
      )}
    </div>
  );
}
```

JavaScript에서 `0 && <ul />`의 평가 결과는 `false`가 아니라 `0`입니다. React는 `false`, `null`, `undefined`, `''`는 화면에 그리지 않지만 **숫자 `0`과 `NaN`은 렌더링**합니다.

> **규칙**: `&&` 연산자 왼쪽에는 항상 **명확한 boolean 표현식**(`items.length > 0`, `user !== null` 등)만 두세요.

---

## 6.3 `key`의 역할과 `index`를 key로 쓰면 안 되는 이유

`key`는 React의 재조정(Reconciliation) 과정에서 **리스트의 각 항목이 이전 렌더링의 어떤 항목과 같은지 식별하는 이름표**입니다.

### 왜 `index`를 key로 쓰면 상태가 깨질까?

배열의 **맨 앞에 새 항목을 추가하거나, 중간 항목을 삭제하거나, 정렬을 바꿀 때** `index`를 key로 쓰면 인덱스가 밀리면서 React가 서로 다른 항목을 같은 컴포넌트로 오인합니다. 그 결과, 입력창의 텍스트나 체크박스 상태 같은 **내부 state(또는 비제어 DOM 상태)가 엉뚱한 항목에 달라붙습니다.**

```tsx
import { useState } from 'react';

interface TodoItem {
  id: string;
  label: string;
}

function TodoRow({ label }: { label: string }) {
  // 각 행이 자체 입력 상태(메모)를 가진다고 가정
  const [note, setNote] = useState('');

  return (
    <li>
      <span>{label}: </span>
      <input
        type="text"
        value={note}
        onChange={(e) => setNote(e.target.value)}
        placeholder="메모 입력"
      />
    </li>
  );
}

export function IndexKeyBugDemo() {
  const [todos, setTodos] = useState<TodoItem[]>([
    { id: 'a', label: '첫 번째 할 일' },
    { id: 'b', label: '두 번째 할 일' },
  ]);

  const prependTodo = () => {
    setTodos((prev) => [
      { id: crypto.randomUUID(), label: `새 할 일 (${prev.length + 1})` },
      ...prev,
    ]);
  };

  return (
    <div>
      <button type="button" onClick={prependTodo}>
        맨 앞에 추가
      </button>

      <h3>나쁜 예: key=&#123;index&#125;</h3>
      <ul>
        {todos.map((todo, index) => (
          <TodoRow key={index} label={todo.label} />
        ))}
      </ul>

      <h3>좋은 예: key=&#123;todo.id&#125;</h3>
      <ul>
        {todos.map((todo) => (
          <TodoRow key={todo.id} label={todo.label} />
        ))}
      </ul>
    </div>
  );
}
```

위 코드에서 `첫 번째 할 일`의 메모 입력란에 `"중요!"`라고 적은 뒤 **맨 앞에 추가**를 눌러 보세요.

- `key={index}` 리스트: React가 `key=0`을 같은 `TodoRow` 인스턴스로 유지하기 때문에 **`"중요!"` 메모가 새로 추가된 항목에 붙어 버립니다.**
- `key={todo.id}` 리스트: `"중요!"` 메모가 원래 항목인 `첫 번째 할 일`과 함께 아래로 정확히 이동합니다.

### `key` 작성 3원칙

1. **형제 요소 사이에서만 고유**하면 됩니다(전역으로 고유할 필요는 없음).
2. **렌더링 사이에 변하지 않아야 합니다**. `key={Math.random()}`이나 `key={crypto.randomUUID()}`를 렌더링 중에 직접 호출하면 매 렌더링마다 DOM과 state가 파괴되고 새로 생성됩니다.
3. **고유 ID가 있는 데이터에서 가져오세요**. DB ID, 슬러그, 생성 시점에 한 번 부여한 UUID 등을 사용합니다. (단, 정적이어서 절대 순서 변경/추가/삭제가 없는 리스트에서만 예외적으로 `index`를 허용합니다.)

> **보너스 팁 — `key`로 컴포넌트 상태 초기화하기**: `key`가 바뀌면 React가 컴포넌트를 완전히 언마운트하고 새로 마운트한다는 특성을 의도적으로 활용할 수 있습니다. 예를 들어 `<UserProfileEditor key={selectedUserId} userId={selectedUserId} />`처럼 작성하면 사용자가 바뀔 때마다 편집 폼의 모든 내부 state가 깔끔하게 초기화됩니다.

---

## 6.4 Fragment: 불필요한 DOM 래퍼 없애기

JSX는 하나의 루트 요소를 반환해야 합니다. 하지만 단순히 요소를 묶기 위해 `<div>`를 계속 추가하면 HTML 구조가 지저분해지고, CSS Flexbox/Grid나 `<table>` 레이아웃이 깨질 수 있습니다. 이때 `Fragment`를 사용하면 실제 DOM에 아무 노드를 추가하지 않고 여러 요소를 그룹화할 수 있습니다.

### 단축 문법 (`<>...</>`) vs 명시적 `<Fragment>`

```tsx
import { Fragment } from 'react';

interface GlossaryTerm {
  id: string;
  term: string;
  description: string;
}

const TERMS: GlossaryTerm[] = [
  { id: 't1', term: 'JSX', description: 'JavaScript 안에서 UI 구조를 선언하는 문법 확장' },
  { id: 't2', term: 'Reconciliation', description: '이전 트리와 새 트리를 비교해 변경점만 반영하는 과정' },
];

export function Glossary() {
  return (
    <>
      <h2>용어 사전</h2>
      <dl>
        {TERMS.map((item) => (
          // 리스트 안에서 key가 필요하면 반드시 <Fragment key={...}> 문법 사용!
          <Fragment key={item.id}>
            <dt>{item.term}</dt>
            <dd>{item.description}</dd>
          </Fragment>
        ))}
      </dl>
    </>
  );
}
```

단축 문법 `<>...</>`에는 `key`를 비롯한 어떠한 prop도 전달할 수 없습니다. **리스트 내부에서 여러 형제 요소를 묶어야 할 때는 반드시 `Fragment`를 import해서 `<Fragment key={item.id}>`로 작성하세요.**

---

## 요약

- 리스트 렌더링은 `filter()`와 `map()`을 조합해 수행하며, 각 항목에는 고유하고 안정적인 `key`를 부여한다.
- 조건부 렌더링에서 `&&` 왼쪽에 `items.length` 같은 숫자가 오면 `0`이 화면에 출력되므로 항상 boolean 표현식(`items.length > 0`)을 사용한다.
- `index`를 key로 쓰면 항목 추가·삭제·정렬 시 React가 다른 항목을 같은 것으로 오인해 state가 꼬인다. 또한 렌더링 중 `Math.random()`을 key로 쓰면 매번 리마운트된다.
- `<Fragment key={...}>` 또는 `<>...</>`를 사용하면 불필요한 `<div>` 없이 여러 요소를 그룹화할 수 있다.

---

## 연습문제

1. **카테고리 필터링 리스트**: 상품 목록에 `'전체' | '전자기기' | '도서'` 필터 버튼을 추가하고, 선택된 카테고리에 맞는 상품만 `filter` + `map`으로 렌더링하세요. 결과가 0건일 때 숫자 `0`이 아니라 `"해당 카테고리의 상품이 없습니다."`가 보이게 처리하세요.
2. **정렬 시 `key` 버그 재현 및 수정**: 6.3절의 예제를 확장해 `이름순 정렬` 버튼을 만들고, `key={index}`일 때와 `key={todo.id}`일 때 메모 입력란 상태가 어떻게 달라지는지 직접 비교해 보세요.
3. **`<Fragment>` 테이블/정의 목록 만들기**: `{ id, question, answer }[]` FAQ 데이터를 `<dl>` 안에 `<Fragment key={faq.id}>`를 사용해 `<dt>`와 `<dd>` 쌍으로 렌더링하는 컴포넌트를 작성하세요.

---

[◀ 이전: 렌더링 원리와 리렌더링](ch05-렌더링원리와리렌더링.md) | [📖 목차](00-목차.md) | [다음: useEffect와 사이드 이펙트 ▶](ch07-useEffect와사이드이펙트.md)
