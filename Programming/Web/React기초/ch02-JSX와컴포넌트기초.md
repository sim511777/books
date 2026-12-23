# 2장. JSX와 컴포넌트 기초

[◀ 이전: 1장. React 소개와 Vite 환경](ch01-React소개와Vite환경.md) | [📖 목차](00-목차.md) | [다음: 3장. Props와 TypeScript 타입 설계 ▶](ch03-Props와TypeScript타입설계.md)

---

이 장에서는 React의 핵심 사고방식인 **선언형 UI**를 이해하고, 컴포넌트의 마크업을 작성하는 **JSX 규칙**, 예측 가능한 렌더링을 보장하는 **순수 컴포넌트 원칙**, 그리고 작은 UI 조각을 조합해 큰 화면을 만드는 **컴포넌트 합성(Composition)** 패턴을 익힙니다.

## 2.1 명령형 UI vs 선언형 UI

전통적인 DOM 조작 방식(명령형)에서는 개발자가 "어떤 요소를 찾고, 클래스를 추가하고, 텍스트를 교체하는 **절차**"를 직접 작성합니다. 반면 React(선언형)에서는 "현재 상태가 이러할 때 **최종 UI가 어떤 모습이어야 하는지**"만 기술합니다.

```tsx
// 선언형 UI: isOnline 값에 따라 결과 UI만 기술합니다.
type StatusBadgeProps = {
  isOnline: boolean;
};

export function StatusBadge({ isOnline }: StatusBadgeProps) {
  return (
    <span className={isOnline ? 'badge badge-green' : 'badge badge-gray'}>
      {isOnline ? '온라인' : '오프라인'}
    </span>
  );
}
```

상태(`isOnline`)가 `true`에서 `false`로 바뀔 때, 개발자는 `classList.remove`나 `textContent`를 호출하지 않습니다. React가 이전 결과와 새 결과를 비교해 필요한 DOM 변경만 수행합니다.

## 2.2 JSX의 동작 원리와 필수 규칙

**JSX(JavaScript XML)**는 JavaScript 코드 안에서 HTML과 유사한 문법으로 UI 트리를 표현할 수 있게 해주는 문법 확장입니다. 브라우저가 JSX를 직접 실행하는 것은 아니며, Vite/esbuild가 빌드 시점에 `react/jsx-runtime`의 `_jsx()` 함수 호출로 변환합니다.

```tsx
// 작성한 JSX
const element = <h1 className="title">안녕하세요</h1>;

// 변환된 JavaScript (automatic runtime 기준)
// import { jsx as _jsx } from 'react/jsx-runtime';
// const element = _jsx('h1', { className: 'title', children: '안녕하세요' });
```

`tsconfig.app.json`에 `"jsx": "react-jsx"`가 설정되어 있기 때문에, React 17 이상에서는 파일 상단에 `import React from 'react'`를 쓰지 않아도 됩니다.

### JSX 5가지 핵심 규칙

1. **단일 루트 요소 반환**: 컴포넌트는 하나의 최상위 요소만 반환해야 합니다. 불필요한 `<div>` 래퍼를 피하고 싶다면 Fragment(`<>...</>`)를 사용하세요.
2. **모든 태그 닫기**: `<img>`, `<br>`, `<input>`처럼 닫는 태그가 없는 HTML 요소도 JSX에서는 `<img />`, `<br />`, `<input />`처럼 반드시 닫아야 합니다.
3. **camelCase 속성명**: JavaScript 예약어 충돌을 피하고 DOM 프로퍼티 규칙에 맞추기 위해 `class` → `className`, `for` → `htmlFor`, `tabindex` → `tabIndex`, `onclick` → `onClick`으로 작성합니다. 단, `aria-*`와 `data-*` 속성은 케밥 케이스를 그대로 유지합니다.
4. **중괄호 `{}` 안에서 JavaScript 표현식(Expression) 사용**: `if` 문이나 `for` 문 같은 문(Statement)은 중괄호 안에 넣을 수 없으며, 값으로 평가되는 표현식(삼항 연산자, `&&`, `map`, 함수 호출 등)을 사용합니다.
5. **인라인 스타일은 객체로 전달**: 문자열이 아니라 camelCase 키를 가진 객체(`style={{ backgroundColor: '#eff6ff', padding: 12 }}`)를 넘깁니다.

```tsx
export function UserSummary() {
  const name = '김민수';
  const role = '프론트엔드 엔지니어';
  const isVerified = true;

  return (
    <>
      <header className="profile-header">
        <label htmlFor="nickname">닉네임</label>
        <input id="nickname" type="text" defaultValue={name} />
        {isVerified && <span aria-label="인증된 사용자">✓</span>}
      </header>
      <p style={{ color: '#475569', marginTop: 8 }}>{role}</p>
    </>
  );
}
```

### JSX에서 렌더링되는 값과 무시되는 값

| 값 | 화면에 렌더링되는 결과 | 주의 사항 |
| --- | --- | --- |
| 문자열, 숫자 (`'hi'`, `42`) | 그대로 텍스트로 출력 | 숫자 `0`도 화면에 그대로 출력됨 |
| `true`, `false`, `null`, `undefined` | 아무것도 출력되지 않음 | 조건부 렌더링 시 활용 |
| 객체 (`{ a: 1 }`) | 런타임 오류 발생 | React 자식으로 일반 객체를 직접 넣을 수 없음 |
| 배열 (`['a', 'b']`) | 각 요소가 순서대로 출력 | 컴포넌트 배열은 `key` prop 필요 (6장 참고) |

> [!WARNING]
> `{count && <span>{count}개</span>}`처럼 숫자를 `&&` 왼쪽에 두면 `count`가 `0`일 때 화면에 숫자 `0`이 그대로 찍힙니다. `{count > 0 && <span>{count}개</span>}`처럼 항상 **불리언 표현식**을 왼쪽에 두세요.

## 2.3 컴포넌트 정의와 명명 규칙

React 컴포넌트는 **대문자(PascalCase)로 시작하는 JavaScript 함수**로, UI를 나타내는 `ReactNode`를 반환합니다. 소문자로 시작하는 태그는 React가 내장 HTML 요소(`<div>`, `<span>`)로 해석하기 때문에, 사용자 정의 컴포넌트는 반드시 대문자로 시작해야 합니다.

```tsx
// 좋은 예: PascalCase 이름 + 명시적 props
export function PrimaryButton() {
  return (
    <button type="button" className="btn-primary">
      저장하기
    </button>
  );
}

// 나쁜 예: 컴포넌트 내부에 또 다른 컴포넌트를 정의하면 매 렌더링마다 재생성됨
export function BadParent() {
  function InnerCard() {
    return <div>카드</div>;
  }
  return <InnerCard />; // ❌ 절대 권장하지 않음
}
```

컴포넌트 함수는 항상 모듈의 최상위 레벨에서 정의하세요. 다른 컴포넌트 함수 내부에 컴포넌트를 선언하면 부모가 리렌더링될 때마다 새로운 함수 참조가 만들어져 React가 이전 DOM과 상태를 파괴하고 매번 새로 마운트합니다.

## 2.4 순수 컴포넌트(Pure Component)의 원칙

React는 **모든 컴포넌트가 순수 함수처럼 동작할 것**이라고 가정합니다. 순수 컴포넌트는 다음 두 가지 규칙을 지킵니다.

1. **자신의 일에만 집중합니다(No Side Effects during Render)**: 렌더링 이전에 이미 존재하던 외부 변수나 객체를 수정하지 않습니다.
2. **같은 입력(Props/State/Context), 같은 출력**: 동일한 입력이 주어지면 항상 동일한 JSX를 반환해야 합니다.

### 비순수 컴포넌트의 문제

```tsx
// ❌ 비순수 컴포넌트: 렌더링 중 모듈 변수를 직접 수정함
let renderCount = 0;

export function BrokenBanner() {
  renderCount += 1;
  return <p>배너 {renderCount}번째 호출</p>;
}
```

개발 환경의 `<StrictMode>`에서는 컴포넌트를 두 번 호출하므로 `renderCount`가 1이 아닌 2, 4, 6처럼 건너뛰어 출력됩니다.

### 순수 컴포넌트로 수정하기

```tsx
// ✅ 순수 컴포넌트: 외부 변수를 수정하지 않고 props로 값을 전달받음
type BannerProps = {
  count: number;
};

export function Banner({ count }: BannerProps) {
  return <p>배너 {count}번째 항목</p>;
}
```

렌더링 중 새로 만든 **지역 변수나 지역 배열**을 수정하는 것(로컬 뮤테이션)은 괜찮습니다. 아직 다른 코드가 참조하고 있지 않기 때문입니다.

```tsx
export function TagList({ tags }: { tags: string[] }) {
  // props.tags 원본 배열을 변경하지 않고 새 배열을 생성해 사용
  const normalizedTags = [...tags].map((tag) => tag.trim().toLowerCase());

  return (
    <ul className="tag-list">
      {normalizedTags.map((tag) => (
        <li key={tag}>#{tag}</li>
      ))}
    </ul>
  );
}
```

## 2.5 컴포넌트 합성(Composition)

큰 화면을 하나의 거대한 컴포넌트로 작성하면 읽기 어렵고 수정할 때 영향 범위가 넓어집니다. 대신 **단일 책임**을 가지는 작은 컴포넌트로 쪼개고, 이들을 조립(합성)해 페이지와 기능을 완성합니다.

```tsx
import type { ReactNode } from 'react';

type CardProps = {
  title: string;
  children: ReactNode;
  footer?: ReactNode;
};

export function Card({ title, children, footer }: CardProps) {
  return (
    <section className="card">
      <h2 className="card-title">{title}</h2>
      <div className="card-body">{children}</div>
      {footer && <footer className="card-footer">{footer}</footer>}
    </section>
  );
}

export function ProfilePage() {
  return (
    <main className="page">
      <Card
        title="계정 정보"
        footer={<button type="button">정보 수정</button>}
      >
        <p>이름: 이서연</p>
        <p>역할: 프로덕트 디자이너</p>
      </Card>

      <Card title="알림 설정">
        <p>이메일 및 슬랙 알림이 활성화되어 있습니다.</p>
      </Card>
    </main>
  );
}
```

상속(Inheritance) 계층을 만드는 대신 `children`이나 슬롯 props(`footer`, `header`, `icon`)를 활용하면, `Card`는 내부에 무엇이 들어올지 전혀 몰라도 일관된 레이아웃과 스타일을 재사용할 수 있습니다.

## 2.6 모범 사례와 흔한 함정

### 모범 사례
- **작고 명확한 책임**: 한 컴포넌트가 150~200줄을 넘거나 서로 다른 역할(데이터 가공 + 모달 + 테이블)을 동시에 수행하면 분리를 검토하세요.
- **시맨틱 HTML 유지**: 클릭 가능하다고 해서 `<div onClick={...}>`를 쓰지 말고 `<button type="button">`이나 `<a>`를 사용하세요.
- **명시적 `type="button"`**: `<form>` 내부에 있는 버튼은 기본값이 `submit`이므로, 제출 목적이 아닌 버튼에는 반드시 `type="button"`을 지정하세요.

### 흔한 함정
1. **컴포넌트 함수 소문자 작성**: `function card()`를 `<card />`로 렌더링하면 React가 알 수 없는 HTML 태그로 취급합니다.
2. **JSX에서 `return` 줄 바꿈 실수**: `return` 바로 뒤에 줄을 바꾸고 `<div>`를 쓰면 자동 세미콜론 삽입(ASI) 때문에 `return;`으로 해석되어 `undefined`를 반환합니다. 반드시 `return (`처럼 여는 괄호를 같은 줄에 두세요.
3. **Props 배열·객체 직접 변경**: `props.items.sort()`는 원본 배열을 변형합니다. 항상 `[...props.items].sort()`처럼 복사본을 만드세요.

## 요약

- React는 상태에 따라 결과 UI를 기술하는 **선언형 패러다임**을 따릅니다.
- JSX는 `react/jsx-runtime` 함수 호출로 변환되며, 단일 루트 반환, 태그 닫기, camelCase 속성, 표현식 사용 규칙을 지켜야 합니다.
- 컴포넌트는 최상위 레벨에서 PascalCase 함수로 선언하며, 렌더링 중 외부 상태를 변경하지 않는 **순수 함수**여야 합니다.
- 상속보다 `children`과 슬롯 props를 활용한 **합성(Composition)**이 유연하고 재사용성이 높습니다.

## 연습문제

1. `Header`, `MainContent`, `Footer` 컴포넌트를 각각 분리해 작성하고 `Layout` 컴포넌트 안에서 `children`으로 합성하는 페이지를 구현해 보세요.
2. 다음 코드에서 잘못된 JSX 규칙과 렌더링 버그 3가지를 모두 찾아 수정해 보세요.
   ```tsx
   function notificationList({ count, items }) {
     return
       <div class="box">
         <img src="/bell.png">
         {count && <span>{count}개의 새 알림</span>}
       </div>
   }
   ```
3. 숫자를 담고 있는 배열 `scores: number[]`를 props로 받아, 원본 배열을 변경하지 않고 내림차순으로 정렬한 상위 3개 점수를 보여주는 순수 컴포넌트 `TopScores`를 작성해 보세요.
4. `Alert` 컴포넌트를 만들어 `title`, `children`, 그리고 선택적 `action` 슬롯(ReactNode)을 받아 정보 배너를 유연하게 조립해 보세요.

---

[◀ 이전: 1장. React 소개와 Vite 환경](ch01-React소개와Vite환경.md) | [📖 목차](00-목차.md) | [다음: 3장. Props와 TypeScript 타입 설계 ▶](ch03-Props와TypeScript타입설계.md)
