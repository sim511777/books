# 4장. State와 이벤트 처리

[◀ 이전: Props와 TypeScript 타입 설계](ch03-Props와TypeScript타입설계.md) | [📖 목차](00-목차.md) | [다음: 렌더링 원리와 리렌더링 ▶](ch05-렌더링원리와리렌더링.md)

---

## 학습 목표

이 장을 마치면 다음 내용을 이해하고 구현할 수 있습니다.

- `useState` 훅의 동작 원리와 TypeScript 타입 추론/명시 방법을 설명할 수 있다.
- 객체·배열 상태를 **불변(immutable)** 하게 업데이트해야 하는 이유와 실전 패턴을 익힌다.
- React의 **상태 배칭(batching)** 과 함수형 업데이터(`prev => ...`)의 차이를 구분해 버그를 예방한다.
- **상태 끌어올리기(Lifting State Up)** 로 형제 컴포넌트 간 데이터를 동기화할 수 있다.
- TypeScript 이벤트 타입을 정확히 사용해 **제어 컴포넌트(Controlled Input)** 와 폼 유효성 검사를 구현할 수 있다.

---

## 4.1 왜 일반 변수가 아니라 State가 필요한가?

컴포넌트 함수 안에서 선언한 일반 지역 변수는 렌더링할 때마다 초기화되며, 값이 바뀌어도 React가 화면을 다시 그려야 한다는 사실을 알지 못합니다.

```tsx
// 잘못된 예시: 클릭해도 화면이 바뀌지 않음
function BrokenCounter() {
  let count = 0;

  const handleClick = () => {
    count += 1;
    console.log('현재 count:', count); // 콘솔에는 1, 2, 3 출력
  };

  return <button onClick={handleClick}>클릭 수: {count}</button>; // 화면은 계속 0
}
```

이 문제를 해결하려면 React에게 **“이 값이 바뀌면 컴포넌트를 다시 렌더링해 달라”** 고 알려줄 수 있는 저장소가 필요합니다. 그것이 바로 **State**이며, 함수형 컴포넌트에서는 `useState` 훅으로 선언합니다.

### `useState` 기본 문법과 TypeScript 타입

```tsx
import { useState } from 'react';

export function Counter() {
  // 초기값이 number이므로 타입을 생략해도 number로 추론됨
  const [count, setCount] = useState(0);

  return (
    <div className="counter">
      <p>현재 카운트: {count}</p>
      <button type="button" onClick={() => setCount(count + 1)}>
        +1 증가
      </button>
      <button type="button" onClick={() => setCount(0)}>
        초기화
      </button>
    </div>
  );
}
```

초기값만으로 타입이 명확하지 않은 경우(예: `null`이 될 수 있는 상태, 빈 배열, 유니온 타입)에는 제네릭으로 타입을 명시합니다.

```tsx
import { useState } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

type Status = 'idle' | 'loading' | 'success' | 'error';

export function UserStateExample() {
  const [count, setCount] = useState(0); // number (추론)
  const [name, setName] = useState(''); // string (추론)
  const [user, setUser] = useState<User | null>(null); // User | null (명시 필수)
  const [tags, setTags] = useState<string[]>([]); // string[] (명시 필수, 안 하면 never[])
  const [status, setStatus] = useState<Status>('idle'); // Status (명시 필수)

  return (
    <div>
      <p>상태: {status}, 카운트: {count}, 이름: {name}</p>
      <p>사용자: {user ? user.name : '로그인 필요'}</p>
      <p>태그 수: {tags.length}</p>
      <button
        type="button"
        onClick={() => {
          setUser({ id: 1, name: '김지민', email: 'jimin@example.com' });
          setTags(['React', 'TypeScript']);
          setStatus('success');
        }}
      >
        샘플 데이터 채우기
      </button>
    </div>
  );
}
```

### 지연 초기화(Lazy Initialization)

초기값을 계산하는 비용이 크다면(예: `localStorage` 읽기, 큰 배열 정렬), 값 대신 **초기화 함수**를 넘깁니다. React는 첫 렌더링 때만 이 함수를 호출하고 이후 리렌더링에서는 무시합니다.

```tsx
import { useState } from 'react';

interface Todo {
  id: string;
  title: string;
  done: boolean;
}

function loadInitialTodos(): Todo[] {
  const raw = localStorage.getItem('todos');
  if (!raw) return [];
  try {
    return JSON.parse(raw) as Todo[];
  } catch {
    return [];
  }
}

export function TodoInitializer() {
  // O: 함수 참조 전달 → 마운트 시 딱 1번 실행
  const [todos, setTodos] = useState<Todo[]>(loadInitialTodos);

  // X: loadInitialTodos()처럼 호출하면 매 렌더링마다 localStorage를 읽고 결과를 버림
  // const [todos, setTodos] = useState<Todo[]>(loadInitialTodos());

  return (
    <button
      type="button"
      onClick={() =>
        setTodos((prev) => [
          ...prev,
          { id: crypto.randomUUID(), title: '새 할 일', done: false },
        ])
      }
    >
      할 일 추가 (현재 {todos.length}개)
    </button>
  );
}
```

> **주의**: `useState`의 초기값 인자는 **첫 마운트 때만** 반영됩니다. 이후 props가 바뀌어도 `useState(props.initialValue)`는 자동으로 새 값으로 갱신되지 않습니다. 이 특성은 나중에 6장의 `key` 패턴과 7장의 파생 상태 개념에서 다시 다룹니다.

---

## 4.2 불변 업데이트(Immutable Updates)

React는 상태가 바뀌었는지 판단할 때 깊은 비교(deep comparison)를 하지 않고 `Object.is(prevState, nextState)`로 **참조(reference) 동일성**을 확인합니다.

객체나 배열의 내부 속성을 직접 수정(mutation)하면 참조 주소가 그대로이므로 React는 변경을 감지하지 못해 리렌더링을 건너뜁니다.

### 객체 상태 업데이트

```tsx
import { useState } from 'react';

interface Profile {
  name: string;
  role: string;
  address: {
    city: string;
    zip: string;
  };
}

export function ProfileEditor() {
  const [profile, setProfile] = useState<Profile>({
    name: '박서준',
    role: 'Frontend Engineer',
    address: { city: '서울', zip: '06236' },
  });

  // 잘못된 방식: 원본 객체 직접 수정
  const brokenUpdate = () => {
    profile.name = '이서연'; // 참조가 같아 화면이 갱신되지 않음
    setProfile(profile);
  };

  // 올바른 방식: 얕은 복사(spread)로 새 객체 생성
  const updateName = (newName: string) => {
    setProfile((prev) => ({
      ...prev,
      name: newName,
    }));
  };

  // 중첩 객체도 변경 경로의 모든 계층을 새로 만들어야 함
  const updateCity = (newCity: string) => {
    setProfile((prev) => ({
      ...prev,
      address: {
        ...prev.address,
        city: newCity,
      },
    }));
  };

  return (
    <div>
      <p>
        {profile.name} ({profile.role}) — {profile.address.city}
      </p>
      <button type="button" onClick={() => updateName('이서연')}>
        이름 변경
      </button>
      <button type="button" onClick={() => updateCity('부산')}>
        도시 변경
      </button>
      <button type="button" onClick={brokenUpdate}>
        잘못된 변경(동작 안 함)
      </button>
    </div>
  );
}
```

### 배열 상태 업데이트

배열에서도 `push`, `pop`, `splice`, `sort`, `reverse` 같은 원본 변경 메서드를 쓰면 안 됩니다. 항상 새 배열을 반환하는 연산을 사용하세요.

| 작업 | 피해야 할 메서드 (원본 변경) | 권장 패턴 (새 배열 반환) |
| --- | --- | --- |
| 추가 | `arr.push(x)`, `arr.unshift(x)` | `[...arr, x]`, `[x, ...arr]` |
| 삭제 | `arr.splice(i, 1)`, `arr.pop()` | `arr.filter((item) => item.id !== id)` |
| 수정 | `arr[i] = newItem` | `arr.map((item) => (item.id === id ? newItem : item))` |
| 정렬 | `arr.sort(cmp)` | `[...arr].sort(cmp)` 또는 `arr.toSorted(cmp)` |
| 뒤집기 | `arr.reverse()` | `[...arr].reverse()` 또는 `arr.toReversed()` |

```tsx
import { useState } from 'react';

interface Task {
  id: number;
  title: string;
  completed: boolean;
}

export function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([
    { id: 1, title: 'TypeScript 제네릭 복습', completed: true },
    { id: 2, title: 'useState 배칭 테스트', completed: false },
  ]);

  const addTask = (title: string) => {
    const nextId = tasks.length > 0 ? Math.max(...tasks.map((t) => t.id)) + 1 : 1;
    setTasks((prev) => [...prev, { id: nextId, title, completed: false }]);
  };

  const toggleTask = (id: number) => {
    setTasks((prev) =>
      prev.map((task) =>
        task.id === id ? { ...task, completed: !task.completed } : task
      )
    );
  };

  const removeTask = (id: number) => {
    setTasks((prev) => prev.filter((task) => task.id !== id));
  };

  return (
    <div>
      <button type="button" onClick={() => addTask('새 학습 항목')}>
        추가
      </button>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            <label>
              <input
                type="checkbox"
                checked={task.completed}
                onChange={() => toggleTask(task.id)}
              />
              {task.title}
            </label>
            <button type="button" onClick={() => removeTask(task.id)}>
              삭제
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 4.3 상태 배칭(Batching)과 함수형 업데이터

React는 성능을 위해 여러 번의 `setState` 호출을 하나로 묶어(batching) **단 한 번만 리렌더링**합니다. React 18부터 도입된 **자동 배칭(Automatic Batching)** 은 React 19에서도 동일하게 유지되며, 이벤트 핸들러뿐 아니라 `Promise`, `setTimeout`, 네이티브 이벤트 핸들러 안에서도 자동으로 동작합니다.

### 흔한 함정: 같은 렌더에서 `count + 1`을 세 번 호출하기

```tsx
import { useState } from 'react';

export function BatchingDemo() {
  const [count, setCount] = useState(0);

  // 버튼 클릭 시 count는 3이 아니라 1만 증가!
  const handleWrongTripleIncrement = () => {
    setCount(count + 1); // 0 + 1 = 1 예약
    setCount(count + 1); // 0 + 1 = 1 예약
    setCount(count + 1); // 0 + 1 = 1 예약
  };

  // 올바른 방식: 함수형 업데이터 사용 -> 3 증가!
  const handleCorrectTripleIncrement = () => {
    setCount((prev) => prev + 1); // 0 -> 1
    setCount((prev) => prev + 1); // 1 -> 2
    setCount((prev) => prev + 1); // 2 -> 3
  };

  return (
    <div>
      <p>count: {count}</p>
      <button type="button" onClick={handleWrongTripleIncrement}>
        잘못된 +3
      </button>
      <button type="button" onClick={handleCorrectTripleIncrement}>
        올바른 +3
      </button>
    </div>
  );
}
```

함수형 업데이터 `(prev) => prev + 1`을 전달하면 React는 이전 큐에 쌓인 업데이터의 반환값을 다음 업데이터의 `prev` 인자로 넘겨 순서대로 실행합니다. **직전 상태를 바탕으로 다음 상태를 계산할 때는 항상 함수형 업데이터를 사용하는 습관**을 들이세요.

> **참고**: `prev => ...` 업데이터 함수는 순수(pure)해야 합니다. 개발 모드 `<StrictMode>`에서는 React가 실수를 찾기 위해 업데이터 함수를 두 번 호출할 수 있으므로, 업데이터 내부에서 외부 변수를 수정하거나 API 요청을 보내면 안 됩니다.

---

## 4.4 상태 끌어올리기(Lifting State Up)

서로 다른 두 컴포넌트가 항상 같은 데이터를 공유하고 함께 바뀌어야 할 때가 있습니다. 예를 들어 **섭씨 입력란**과 **화씨 입력란**이 서로 동기화되어야 한다면, 상태를 각 입력란에 따로 두지 않고 **가장 가까운 공통 부모 컴포넌트**로 끌어올립니다.

```tsx
import { useState } from 'react';

interface TemperatureInputProps {
  label: string;
  value: string;
  onChange: (nextValue: string) => void;
}

function TemperatureInput({ label, value, onChange }: TemperatureInputProps) {
  return (
    <label style={{ display: 'block', marginBottom: 8 }}>
      {label}:{' '}
      <input
        type="number"
        value={value}
        onChange={(e) => onChange(e.target.value)}
      />
    </label>
  );
}

export function TemperatureConverter() {
  // 단일 진실 공급원(Single Source of Truth): 섭씨 값만 상태로 보관
  const [celsius, setCelsius] = useState<string>('25');

  const parsedC = parseFloat(celsius);
  const fahrenheit = Number.isNaN(parsedC)
    ? ''
    : ((parsedC * 9) / 5 + 32).toFixed(1);

  const handleFahrenheitChange = (nextF: string) => {
    const parsedF = parseFloat(nextF);
    if (Number.isNaN(parsedF)) {
      setCelsius('');
      return;
    }
    setCelsius((((parsedF - 32) * 5) / 9).toFixed(1));
  };

  return (
    <section>
      <h2>온도 변환기</h2>
      <TemperatureInput
        label="섭씨 (°C)"
        value={celsius}
        onChange={setCelsius}
      />
      <TemperatureInput
        label="화씨 (°F)"
        value={fahrenheit}
        onChange={handleFahrenheitChange}
      />
      {!Number.isNaN(parsedC) && (
        <p>{parsedC >= 100 ? '물이 끓습니다.' : '물은 액체 또는 고체 상태입니다.'}</p>
      )}
    </section>
  );
}
```

여기서 핵심 원칙은 **단일 진실 공급원(Single Source of Truth)** 입니다. `fahrenheit`까지 별도의 `useState`로 저장하면 두 상태가 어긋날 위험이 생깁니다. 기존 상태에서 계산 가능한 값은 상태로 중복 저장하지 말고 렌더링 중에 파생(derive)하세요.

---

## 4.5 TypeScript 이벤트 처리와 제어 컴포넌트(Controlled Input)

React는 브라우저 네이티브 이벤트를 감싼 `SyntheticEvent`를 전달합니다. TypeScript에서 자주 쓰는 이벤트 타입은 다음과 같습니다.

| 이벤트 | TypeScript 타입 |
| --- | --- |
| `<input>`, `<textarea>`, `<select>` 변경 | `React.ChangeEvent<HTMLInputElement>` 등 |
| `<form>` 제출 | `React.FormEvent<HTMLFormElement>` |
| `<button>` 클릭 | `React.MouseEvent<HTMLButtonElement>` |
| 키보드 입력 | `React.KeyboardEvent<HTMLInputElement>` |
| 포커스 이동 | `React.FocusEvent<HTMLInputElement>` |

인라인 화살표 함수(`onChange={(e) => ...}`)를 쓰면 TypeScript가 이벤트 타입을 자동 추론합니다. 핸들러를 별도 함수로 분리할 때는 위 타입을 명시합니다.

### 제어 컴포넌트(Controlled Input) 실전 회원가입 폼

제어 컴포넌트는 입력 요소의 `value`(또는 `checked`)를 React state가 직접 소유하고, `onChange`를 통해 상태를 갱신하는 패턴입니다. 실시간 검증, 포맷팅, 버튼 활성화 제어에 매우 유리합니다.

```tsx
import { useState, type ChangeEvent, type FormEvent } from 'react';

interface SignUpForm {
  email: string;
  password: string;
  agreeTerms: boolean;
}

export function SignUpFormComponent() {
  const [form, setForm] = useState<SignUpForm>({
    email: '',
    password: '',
    agreeTerms: false,
  });
  const [submittedMessage, setSubmittedMessage] = useState<string | null>(null);

  const emailError =
    form.email.length > 0 && !form.email.includes('@')
      ? '올바른 이메일 형식을 입력해 주세요.'
      : null;

  const passwordError =
    form.password.length > 0 && form.password.length < 8
      ? '비밀번호는 8자 이상이어야 합니다.'
      : null;

  const canSubmit =
    form.email.length > 0 &&
    form.password.length >= 8 &&
    !emailError &&
    form.agreeTerms;

  const handleTextChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target;
    setForm((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleCheckboxChange = (e: ChangeEvent<HTMLInputElement>) => {
    setForm((prev) => ({
      ...prev,
      agreeTerms: e.target.checked,
    }));
  };

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    if (!canSubmit) return;

    setSubmittedMessage(`${form.email} 계정으로 가입 요청이 전송되었습니다.`);
    setForm({ email: '', password: '', agreeTerms: false });
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="email">이메일</label>
        <input
          id="email"
          name="email"
          type="email"
          value={form.email}
          onChange={handleTextChange}
          placeholder="dev@example.com"
        />
        {emailError && <p role="alert">{emailError}</p>}
      </div>

      <div>
        <label htmlFor="password">비밀번호</label>
        <input
          id="password"
          name="password"
          type="password"
          value={form.password}
          onChange={handleTextChange}
          placeholder="8자 이상 입력"
        />
        {passwordError && <p role="alert">{passwordError}</p>}
      </div>

      <div>
        <label>
          <input
            type="checkbox"
            checked={form.agreeTerms}
            onChange={handleCheckboxChange}
          />
          이용약관에 동의합니다.
        </label>
      </div>

      <button type="submit" disabled={!canSubmit}>
        회원가입
      </button>

      {submittedMessage && <p>{submittedMessage}</p>}
    </form>
  );
}
```

### 실무에서 자주 겪는 함정

1. **초기값이 `undefined`인 제어 입력**: `useState<string>()`처럼 초기화하면 처음에는 비제어 컴포넌트였다가 값이 들어오는 순간 제어 컴포넌트로 바뀌며 경고가 발생합니다. 문자열 입력은 항상 `useState('')`로 시작하세요.
2. **핸들러를 즉시 실행해 버리는 실수**: `<button onClick={handleClick()}>`처럼 괄호를 붙이면 렌더링 도중에 함수가 실행됩니다. `<button onClick={handleClick}>` 또는 `<button onClick={() => handleClick(id)}>`처럼 함수 참조를 전달하세요.
3. **계산 가능한 값을 상태로 중복 저장**: `emailError`, `canSubmit` 같은 값은 `form`에서 바로 계산할 수 있으므로 `useState`로 따로 두지 않는 것이 버그를 줄이는 가장 좋은 방법입니다.

---

## 요약

- React에서 UI 갱신을 유발하는 반응형 데이터는 `useState`로 선언하며, 초기값만으로 추론되지 않는 타입은 제네릭으로 명시한다.
- React는 `Object.is`로 상태 변경을 감지하므로 객체와 배열은 항상 스프레드 연산자, `map`, `filter` 등으로 **새 참조를 생성해 불변 업데이트**한다.
- 여러 상태 업데이트는 자동으로 **배칭(batching)** 되며, 이전 상태를 기반으로 갱신할 때는 반드시 **함수형 업데이터(`prev => ...`)** 를 사용한다.
- 여러 컴포넌트가 공유해야 하는 상태는 공통 부모로 **끌어올리고(Lifting State Up)**, 중복 상태 대신 단일 진실 공급원에서 파생 값을 계산한다.
- **제어 컴포넌트(Controlled Input)** 와 TypeScript 이벤트 타입(`ChangeEvent`, `FormEvent` 등)을 조합하면 타입 안전하고 예측 가능한 폼을 만들 수 있다.

---

## 연습문제

1. **스텝 카운터 구현**: `+1`, `-1`, `+5`, `초기화` 버튼을 가진 카운터를 만들고, `count`가 0 미만으로 내려가지 않도록 제한하세요. `+5` 버튼은 내부적으로 `+1` 함수형 업데이터를 5번 호출해 동작하도록 구현해 보세요.
2. **장바구니 수량 조절**: `{ id, name, price, quantity }[]` 상태를 관리하며, 각 상품의 수량 증가/감소, 삭제, 그리고 **총 결제 금액(파생 값)** 을 표시하는 컴포넌트를 불변 업데이트 방식으로 작성하세요.
3. **상태 끌어올리기**: 검색어 입력 컴포넌트(`SearchInput`)와 목록 필터링 컴포넌트(`ProductList`)를 분리하고, 부모 컴포넌트가 `query` 상태를 소유하도록 구성하세요.
4. **이메일 인증 폼 확장**: 4.5절의 `SignUpFormComponent`에 `passwordConfirm` 필드를 추가하고, 두 비밀번호가 다를 때 오류 메시지를 표시하며 일치할 때만 제출 버튼이 활성화되도록 수정하세요.

---

[◀ 이전: Props와 TypeScript 타입 설계](ch03-Props와TypeScript타입설계.md) | [📖 목차](00-목차.md) | [다음: 렌더링 원리와 리렌더링 ▶](ch05-렌더링원리와리렌더링.md)
