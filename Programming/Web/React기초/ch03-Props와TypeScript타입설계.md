# 3장. Props와 TypeScript 타입 설계

[◀ 이전: 2장. JSX와 컴포넌트 기초](ch02-JSX와컴포넌트기초.md) | [📖 목차](00-목차.md) | [다음: 4장. State와 이벤트 처리 ▶](ch04-State와이벤트처리.md)

---

컴포넌트의 재사용성과 안정성은 **Props 인터페이스를 얼마나 정확하게 설계하느냐**에 달려 있습니다. 이 장에서는 `children`과 기본 HTML 속성 확장, 잘못된 prop 조합을 컴파일 시점에 차단하는 **판별 유니온(Discriminated Unions)**, 다양한 데이터 타입을 안전하게 다루는 **제네릭 컴포넌트**, 그리고 React 19 환경에서의 **이벤트 핸들러 타입**을 체계적으로 배웁니다.

## 3.1 Props 타입 정의 기본: `type` vs `interface`

React Props를 정의할 때는 `type`과 `interface` 모두 사용할 수 있습니다. 일반적으로는 유니온(`|`), 교차(`&`), 유틸리티 타입 조합이 자연스러운 **`type`**을 일관되게 사용하는 팀이 많으며, 선언 병합이나 라이브러리 공개 API 확장이 필요하면 `interface`를 사용합니다.

```tsx
type BadgeProps = {
  label: string;
  variant?: 'info' | 'success' | 'warning' | 'danger';
  size?: 'sm' | 'md';
};

export function Badge({ label, variant = 'info', size = 'md' }: BadgeProps) {
  return <span className={`badge badge-${variant} badge-${size}`}>{label}</span>;
}
```

### `children` 타입: `ReactNode` vs `ReactElement`

`children`을 받을 때는 대부분의 경우 `ReactNode`를 사용합니다. `ReactNode`는 문자열, 숫자, JSX 요소, 배열, `null`, `undefined`, 불리언까지 React가 렌더링할 수 있는 모든 값을 포괄합니다.

| 타입 | 허용되는 값 | 주 사용처 |
| --- | --- | --- |
| `ReactNode` | 문자열, 숫자, JSX, 배열, `null`, `undefined`, `boolean` | 일반 레이아웃·컨테이너의 `children` (권장 기본값) |
| `ReactElement` | 단일 JSX 요소(`<div>...</div>`)만 허용 | 반드시 컴포넌트/엘리먼트가 필요할 때 (`cloneElement` 등) |
| `PropsWithChildren<P>` | `P & { children?: ReactNode }` | 기존 타입에 선택적 `children`을 덧붙일 때 |

### 기본 HTML 속성 확장 (`ComponentProps`)

커스텀 `Button`이나 `Input` 컴포넌트를 만들 때마다 `disabled`, `aria-label`, `onClick`, `placeholder` 같은 속성을 하나씩 다시 선언하는 것은 비효율적입니다. React가 제공하는 `ComponentProps<'button'>`을 활용하면 네이티브 속성과 타입을 그대로 상속받을 수 있습니다.

```tsx
import type { ComponentProps } from 'react';

type ButtonProps = ComponentProps<'button'> & {
  variant?: 'primary' | 'secondary' | 'ghost';
  isLoading?: boolean;
};

export function Button({
  variant = 'primary',
  isLoading = false,
  disabled,
  type = 'button',
  className = '',
  children,
  ...rest
}: ButtonProps) {
  return (
    <button
      type={type}
      disabled={disabled || isLoading}
      aria-busy={isLoading}
      className={`btn btn-${variant} ${className}`.trim()}
      {...rest}
    >
      {isLoading ? '처리 중...' : children}
    </button>
  );
}
```

> [!TIP]
> React 19에서는 `ComponentProps<'button'>` 안에 `ref` 타입도 자연스럽게 포함되어 있습니다. 별도로 `forwardRef`로 감싸지 않고도 `<Button ref={btnRef}>저장</Button>`처럼 사용할 수 있습니다.

## 3.2 판별 유니온(Discriminated Unions)으로 불가능한 상태 막기

실무에서 흔히 보는 안티패턴 중 하나는 서로 배타적인 prop을 모두 선택적(`?`)으로 열어 두는 것입니다.

```tsx
// ❌ 나쁜 설계: href와 onClick이 동시에 오거나 둘 다 없는 모호한 상태를 허용함
type BadActionProps = {
  label: string;
  href?: string;
  onClick?: () => void;
};
```

**판별 유니온**을 사용하면 공통 리터럴 속성(`kind`, `as`, `status` 등)으로 각 경우를 명확히 구분해, 유효하지 않은 prop 조합을 **컴파일 단계에서 차단**할 수 있습니다.

### 예제 1: 링크이거나 버튼인 `ActionControl`

```tsx
type LinkActionProps = {
  as: 'link';
  href: string;
  label: string;
};

type ButtonActionProps = {
  as: 'button';
  onClick: () => void;
  disabled?: boolean;
  label: string;
};

type ActionControlProps = LinkActionProps | ButtonActionProps;

export function ActionControl(props: ActionControlProps) {
  if (props.as === 'link') {
    // 이 블록 안에서 props는 LinkActionProps로 자동 좁혀집니다.
    return (
      <a href={props.href} className="action-link">
        {props.label}
      </a>
    );
  }

  return (
    <button
      type="button"
      onClick={props.onClick}
      disabled={props.disabled}
      className="action-btn"
    >
      {props.label}
    </button>
  );
}

// ✅ 정상
// <ActionControl as="link" href="/docs" label="문서 보기" />
// <ActionControl as="button" onClick={() => console.log('클릭')} label="저장" />

// ❌ 컴파일 에러: as="link"일 때 onClick은 허용되지 않으며 href가 필수임
// <ActionControl as="link" onClick={() => {}} label="오류" />
```

### 예제 2: 비동기 데이터 뷰 상태 모델링

```tsx
type AsyncState<T> =
  | { status: 'loading' }
  | { status: 'error'; message: string; onRetry?: () => void }
  | { status: 'success'; data: T };

type ProfileCardProps = {
  state: AsyncState<{ name: string; email: string }>;
};

export function ProfileCard({ state }: ProfileCardProps) {
  switch (state.status) {
    case 'loading':
      return <p aria-live="polite">프로필을 불러오는 중입니다...</p>;
    case 'error':
      return (
        <div role="alert">
          <p>오류: {state.message}</p>
          {state.onRetry && (
            <button type="button" onClick={state.onRetry}>
              다시 시도
            </button>
          )}
        </div>
      );
    case 'success':
      return (
        <article>
          <h2>{state.data.name}</h2>
          <p>{state.data.email}</p>
        </article>
      );
  }
}
```

`state.status === 'success'`일 때만 `state.data`에 접근할 수 있으므로, `data?.name` 같은 불필요한 옵셔널 체이닝과 방어 코드가 사라집니다.

## 3.3 제네릭 컴포넌트(Generic Components)

목록, 선택 드롭다운, 테이블처럼 **어떤 형태의 데이터든 동일한 UI 로직으로 다루고 싶을 때** 제네릭 컴포넌트를 사용합니다. 호출하는 쪽에서 데이터 타입이 자동으로 추론되어, 콜백 매개변수(`item`)에도 정확한 타입이 적용됩니다.

```tsx
import type { ReactNode } from 'react';

type SelectProps<T> = {
  items: readonly T[];
  value: T | null;
  getKey: (item: T) => string | number;
  getLabel: (item: T) => string;
  onChange: (item: T) => void;
  placeholder?: string;
  renderEmpty?: () => ReactNode;
};

export function Select<T>({
  items,
  value,
  getKey,
  getLabel,
  onChange,
  placeholder = '항목을 선택하세요',
  renderEmpty,
}: SelectProps<T>) {
  if (items.length === 0) {
    return <>{renderEmpty ? renderEmpty() : <p>표시할 항목이 없습니다.</p>}</>;
  }

  const selectedKey = value !== null ? String(getKey(value)) : '';

  const handleChange = (event: React.ChangeEvent<HTMLSelectElement>) => {
    const found = items.find((item) => String(getKey(item)) === event.target.value);
    if (found) {
      onChange(found);
    }
  };

  return (
    <select value={selectedKey} onChange={handleChange}>
      <option value="" disabled>
        {placeholder}
      </option>
      {items.map((item) => {
        const key = getKey(item);
        return (
          <option key={key} value={String(key)}>
            {getLabel(item)}
          </option>
        );
      })}
    </select>
  );
}
```

사용처에서는 타입 인자 `<User>`를 직접 적지 않아도 `items`로부터 자동 추론됩니다.

```tsx
type User = { id: number; name: string; team: string };

const users: User[] = [
  { id: 1, name: '김민수', team: '플랫폼' },
  { id: 2, name: '이서연', team: '디자인' },
];

export function UserPicker({ onPick }: { onPick: (user: User) => void }) {
  return (
    <Select
      items={users}
      value={null}
      getKey={(user) => user.id}      // user가 User로 자동 추론됨
      getLabel={(user) => `${user.name} (${user.team})`}
      onChange={onPick}               // 매개변수 타입 불일치 시 컴파일 에러
    />
  );
}
```

> [!NOTE]
> 화살표 함수 문법으로 제네릭 컴포넌트를 작성할 때 `.tsx` 파일에서는 `<T>`가 JSX 태그로 오인될 수 있습니다. `const Select = <T,>(props: SelectProps<T>) => ...`처럼 후행 쉼표를 붙이거나, 본문처럼 일반 `function Select<T>(...)` 선언을 사용하세요.

## 3.4 이벤트 핸들러 타입

인라인으로 이벤트 핸들러를 작성하면 TypeScript가 `event` 타입을 자동으로 추론해 줍니다. 하지만 핸들러를 별도 함수로 분리할 때는 정확한 React 이벤트 타입을 명시해야 합니다.

| 이벤트 | TypeScript 타입 | 자주 쓰는 속성 |
| --- | --- | --- |
| 입력 변경 (`onChange`) | `React.ChangeEvent<HTMLInputElement>` | `event.target.value`, `event.target.checked` |
| 셀렉트 변경 (`onChange`) | `React.ChangeEvent<HTMLSelectElement>` | `event.target.value` |
| 버튼 클릭 (`onClick`) | `React.MouseEvent<HTMLButtonElement>` | `event.currentTarget`, `event.shiftKey` |
| 폼 제출 (`onSubmit`) | `React.FormEvent<HTMLFormElement>` | `event.preventDefault()` |
| 키보드 입력 (`onKeyDown`) | `React.KeyboardEvent<HTMLInputElement>` | `event.key`, `event.nativeEvent.isComposing` |

```tsx
import { useState } from 'react';

type SearchFormProps = {
  onSearch: (keyword: string) => void;
};

export function SearchForm({ onSearch }: SearchFormProps) {
  const [keyword, setKeyword] = useState('');

  const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    setKeyword(event.target.value);
  };

  const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    onSearch(keyword.trim());
  };

  const handleKeyDown = (event: React.KeyboardEvent<HTMLInputElement>) => {
    // 한글 등 IME 조합 중 Enter 키가 중복 실행되는 현상 방지
    if (event.nativeEvent.isComposing) return;
    if (event.key === 'Escape') {
      setKeyword('');
    }
  };

  return (
    <form onSubmit={handleSubmit} role="search">
      <input
        type="search"
        value={keyword}
        onChange={handleChange}
        onKeyDown={handleKeyDown}
        placeholder="검색어 입력..."
      />
      <button type="submit">검색</button>
    </form>
  );
}
```

> [!TIP]
> 정확한 이벤트 타입 이름이 떠오르지 않을 때는 먼저 JSX 안에 `onChange={(e) => ...}`처럼 인라인으로 작성한 뒤 `e`에 마우스를 올려 IDE가 추론한 타입을 그대로 복사하면 실수가 없습니다.

## 3.5 모범 사례와 흔한 함정

### 모범 사례
- **타입-전용 임포트 사용**: `import type { ReactNode, ComponentProps } from 'react';`처럼 타입만 가져올 때 `import type`을 명시하면 번들러가 안전하게 제거합니다.
- **불리언 prop 이름**: `isLoading`, `isDisabled`, `hasError`처럼 의미가 명확한 접두사를 사용하고, 부정형(`notVisible`)은 피하세요.
- **구조 분해와 기본값**: 선택적 prop에 기본값을 지정할 때는 함수 매개변수 구조 분해에서 처리하면 코드가 간결해집니다.

### 흔한 함정
1. **Props에 `any` 사용**: `data: any`는 TypeScript를 쓰는 이유를 무력화합니다. 타입을 모를 때는 `unknown`이나 제네릭 `<T>`를 사용하세요.
2. **과도한 `Optional(?)` 남발**: 서로 의존하거나 배타적인 prop이 모두 선택적이면 런타임에 `if (a && !b)` 방어 코드가 폭증합니다. 판별 유니온으로 모델링하세요.
3. **HTML 속성 덮어쓰기 순서 실수**: `<button className="btn" {...rest} />`는 호출자가 넘긴 `className`으로 기본 스타일 `"btn"`이 통째로 덮어씌워집니다. `className`은 별도로 구조 분해해 병합하고 나머지 `...rest`를 스프레드하세요.

## 요약

- Props 확장에는 `ComponentProps<'태그'>`를 활용해 네이티브 HTML 속성과 타입을 중복 없이 재사용합니다.
- `children`의 기본 타입은 `ReactNode`를 사용합니다.
- **판별 유니온**은 유효하지 않은 prop 조합을 컴파일 시점에 원천 차단해 런타임 버그를 줄여 줍니다.
- **제네릭 컴포넌트**를 사용하면 다양한 도메인 데이터에 대해 타입 안전성과 자동 추론을 모두 얻을 수 있습니다.
- 분리된 이벤트 핸들러에는 `React.ChangeEvent<HTMLInputElement>`처럼 정확한 엘리먼트 제네릭과 함께 이벤트 타입을 지정합니다.

## 연습문제

1. `ComponentProps<'input'>`을 확장해 `label`, `errorMessage?: string`을 받는 `TextField` 컴포넌트를 작성하고, `errorMessage`가 있을 때 `aria-invalid="true"`와 에러 문구가 자동으로 연결되도록 만들어 보세요.
2. 판별 유니온을 사용해 `ModalProps`를 설계해 보세요: `variant: 'alert'`일 때는 `onClose`만 필수이고, `variant: 'confirm'`일 때는 `onConfirm`과 `onCancel`이 모두 필수여야 합니다.
3. 제네릭 컴포넌트 `DataTable<T>`를 작성해 `columns: { header: string; cell: (row: T) => ReactNode }[]`, `rows: readonly T[]`, `getRowKey: (row: T) => string | number`를 props로 받아 테이블을 렌더링해 보세요.
4. `SearchForm`에서 `onKeyDown` 대신 `onSubmit`을 사용했을 때의 접근성 장점(엔터 키 제출, 스크린 리더 탐색 등)을 정리하고, 한글 입력 중 Enter가 두 번 발생하는지 직접 확인해 `isComposing` 가드를 테스트해 보세요.

---

[◀ 이전: 2장. JSX와 컴포넌트 기초](ch02-JSX와컴포넌트기초.md) | [📖 목차](00-목차.md) | [다음: 4장. State와 이벤트 처리 ▶](ch04-State와이벤트처리.md)
