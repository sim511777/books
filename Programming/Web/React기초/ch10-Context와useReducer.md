# 10장. Context와 useReducer

[◀ 이전: 9장. 커스텀 훅 설계](ch09-커스텀훅설계.md) | [📖 목차](00-목차.md) | [다음: 11장. 전역 상태 관리: Zustand](ch11-전역상태관리_Zustand.md)

---

컴포넌트 트리가 깊어지면 중간 컴포넌트들이 자신은 쓰지도 않는 props를 단순히 아래로 넘겨주는 **prop drilling**이 발생합니다. React는 이를 해결하기 위해 트리 전체에 데이터를 공유하는 **Context API**를 제공하며, 복잡한 상태 전이를 예측 가능하게 관리하는 **`useReducer`**와 함께 쓰면 외부 라이브러리 없이도 탄탄한 상태 관리 아키텍처를 만들 수 있습니다. 또한 React 19에서 새롭게 도입된 **`<Context>` 직접 렌더링 문법**과 **`use()` API**까지 살펴봅니다.

## 학습 목표

- `createContext`와 React 19의 `<Context value={...}>` 문법으로 안전한 전역/서브트리 공유 상태를 구성할 수 있다.
- TypeScript 판별 유니온(Discriminated Union) 액션으로 `useReducer`를 타입 안전하게 작성할 수 있다.
- State Context와 Dispatch Context를 분리해 불필요한 리렌더링을 줄일 수 있다.
- React 19의 `use()` API로 조건부 Context 읽기와 Promise 해제를 수행할 수 있다.

---

## 1. Context 기본과 React 19의 변화

React 19부터는 `<ThemeContext.Provider value={...}>` 대신 **`<ThemeContext value={...}>`**를 직접 렌더링할 수 있습니다. (기존 `.Provider`도 당분간 호환되지만, 신규 코드에서는 간결한 `<Context>` 문법을 권장합니다.)

```tsx
// src/context/ThemeContext.tsx
import { createContext, useCallback, useMemo, useState, type ReactNode } from 'react';

type Theme = 'light' | 'dark';

interface ThemeContextValue {
  theme: Theme;
  toggleTheme: () => void;
}

// 기본값을 null로 두고 커스텀 훅에서 Provider 누락을 명확히 감지
export const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');

  const toggleTheme = useCallback(() => {
    setTheme((prev) => (prev === 'light' ? 'dark' : 'light'));
  }, []);

  // value 객체가 매 렌더 새로 생성되지 않도록 메모이제이션
  const value = useMemo(() => ({ theme, toggleTheme }), [theme, toggleTheme]);

  // React 19: .Provider 없이 직접 렌더링
  return <ThemeContext value={value}>{children}</ThemeContext>;
}
```

### Provider 누락을 즉시 잡아내는 커스텀 훅

```tsx
// src/context/useTheme.ts
import { use } from 'react';
import { ThemeContext } from './ThemeContext';

export function useTheme() {
  const context = use(ThemeContext);
  if (context === null) {
    throw new Error('useTheme은 반드시 ThemeProvider 내부에서 사용해야 합니다.');
  }
  return context;
}
```

`null` 체크를 커스텀 훅에 집중시켜 두면, 소비자 컴포넌트에서는 매번 옵셔널 체이닝(`theme?.toggleTheme`)을 쓰지 않고도 **non-null 타입**으로 안전하게 사용할 수 있습니다.

---

## 2. `useReducer`와 타입 안전한 판별 유니온 액션

상태가 여러 필드로 얽혀 있고 "추가", "수량 변경", "삭제", "전체 비우기"처럼 **상태 전이 규칙**이 명확할 때는 `useState` 여러 개보다 `useReducer`가 훨씬 읽기 쉽고 버그가 적습니다.

TypeScript의 **판별 유니온(Discriminated Union)**을 `action` 타입에 적용하면, `switch (action.type)` 블록 안에서 각 액션의 `payload` 타입이 자동으로 좁혀집니다.

```tsx
// src/context/cartReducer.ts
export interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
}

export interface CartState {
  items: CartItem[];
}

export type CartAction =
  | { type: 'ADD_ITEM'; payload: Omit<CartItem, 'quantity'> }
  | { type: 'UPDATE_QUANTITY'; payload: { id: string; quantity: number } }
  | { type: 'REMOVE_ITEM'; payload: { id: string } }
  | { type: 'CLEAR' };

export const initialCartState: CartState = {
  items: [],
};

export function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case 'ADD_ITEM': {
      const existing = state.items.find((item) => item.id === action.payload.id);
      if (existing) {
        return {
          items: state.items.map((item) =>
            item.id === action.payload.id
              ? { ...item, quantity: item.quantity + 1 }
              : item
          ),
        };
      }
      return {
        items: [...state.items, { ...action.payload, quantity: 1 }],
      };
    }

    case 'UPDATE_QUANTITY': {
      if (action.payload.quantity <= 0) {
        return {
          items: state.items.filter((item) => item.id !== action.payload.id),
        };
      }
      return {
        items: state.items.map((item) =>
          item.id === action.payload.id
            ? { ...item, quantity: action.payload.quantity }
            : item
        ),
      };
    }

    case 'REMOVE_ITEM':
      return {
        items: state.items.filter((item) => item.id !== action.payload.id),
      };

    case 'CLEAR':
      return initialCartState;

    default: {
      // 모든 액션 케이스를 빠짐없이 처리했는지 컴파일 타임에 검증
      const exhaustiveCheck: never = action;
      return exhaustiveCheck;
    }
  }
}
```

> [!TIP]
> `default` 분기의 `const exhaustiveCheck: never = action;` 패턴을 넣어두면, 나중에 `CartAction`에 새 액션을 추가하고 `switch`에 `case`를 깜빡했을 때 TypeScript 컴파일러가 즉시 에러를 알려줍니다.

---

## 3. State Context와 Dispatch Context 분리하기

하나의 Context에 `{ state, dispatch }`를 같이 넣으면, `dispatch`만 필요한 컴포넌트(예: 상품 카드의 "담기" 버튼)도 **장바구니 상태가 바뀔 때마다 전부 리렌더링**됩니다.

`useReducer`가 반환하는 **`dispatch` 함수는 React가 영구적인 참조 동일성을 보장**합니다. 따라서 State와 Dispatch를 별도 Context로 분리하면, `dispatch`만 구독하는 컴포넌트는 리렌더링되지 않습니다.

```mermaid
flowchart TD
    P["CartProvider (useReducer)"] --> SC["CartStateContext (value=state)"]
    P --> DC["CartDispatchContext (value=dispatch, 참조 고정)"]
    SC --> B["CartBadge (items 바뀔 때만 리렌더)"]
    SC --> L["CartSummary (items 바뀔 때만 리렌더)"]
    DC --> A["AddToCartButton (리렌더 안 됨)"]
```

```tsx
// src/context/CartContext.tsx
import {
  createContext,
  use,
  useReducer,
  type Dispatch,
  type ReactNode,
} from 'react';
import {
  cartReducer,
  initialCartState,
  type CartAction,
  type CartState,
} from './cartReducer';

const CartStateContext = createContext<CartState | null>(null);
const CartDispatchContext = createContext<Dispatch<CartAction> | null>(null);

export function CartProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(cartReducer, initialCartState);

  return (
    <CartStateContext value={state}>
      <CartDispatchContext value={dispatch}>{children}</CartDispatchContext>
    </CartStateContext>
  );
}

export function useCartState(): CartState {
  const state = use(CartStateContext);
  if (state === null) {
    throw new Error('useCartState는 CartProvider 내부에서 사용해야 합니다.');
  }
  return state;
}

export function useCartDispatch(): Dispatch<CartAction> {
  const dispatch = use(CartDispatchContext);
  if (dispatch === null) {
    throw new Error('useCartDispatch는 CartProvider 내부에서 사용해야 합니다.');
  }
  return dispatch;
}
```

### 소비자 컴포넌트 예시

```tsx
import { useCartDispatch, useCartState } from '../context/CartContext';

export function AddToCartButton({
  id,
  name,
  price,
}: {
  id: string;
  name: string;
  price: number;
}) {
  // state를 구독하지 않으므로 장바구니가 변경되어도 리렌더링되지 않음
  const dispatch = useCartDispatch();

  return (
    <button
      type="button"
      onClick={() => dispatch({ type: 'ADD_ITEM', payload: { id, name, price } })}
    >
      담기
    </button>
  );
}

export function CartSummary() {
  const { items } = useCartState();
  const dispatch = useCartDispatch();
  const totalPrice = items.reduce((sum, item) => sum + item.price * item.quantity, 0);

  return (
    <aside>
      <h3>장바구니 ({items.reduce((sum, i) => sum + i.quantity, 0)}개)</h3>
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            {item.name} × {item.quantity} ({(item.price * item.quantity).toLocaleString()}원)
            <button
              type="button"
              onClick={() => dispatch({ type: 'REMOVE_ITEM', payload: { id: item.id } })}
            >
              삭제
            </button>
          </li>
        ))}
      </ul>
      <p>합계: {totalPrice.toLocaleString()}원</p>
      {items.length > 0 && (
        <button type="button" onClick={() => dispatch({ type: 'CLEAR' })}>
          전체 비우기
        </button>
      )}
    </aside>
  );
}
```

---

## 4. React 19의 `use()` API 심화

React 19에서 새로 추가된 `use(resource)`는 일반 훅과 달리 **조건문(`if`)과 반복문(`for`) 안에서도 호출할 수 있는** 특별한 API입니다. `use`는 크게 두 가지 리소스를 읽습니다.

### ① 조건부 Context 읽기

`useContext`는 조기 반환(`return`) 뒤에 호출할 수 없지만, `use(Context)`는 조건 분기 뒤에서 필요한 경우에만 읽을 수 있습니다.

```tsx
import { use } from 'react';
import { ThemeContext } from '../context/ThemeContext';

interface BannerProps {
  visible: boolean;
  message: string;
}

export function Banner({ visible, message }: BannerProps) {
  if (!visible) {
    return null;
  }

  // 조기 반환 이후에도 호출 가능!
  const themeContext = use(ThemeContext);
  const isDark = themeContext?.theme === 'dark';

  return (
    <div
      style={{
        padding: '12px 16px',
        background: isDark ? '#0f172a' : '#f1f5f9',
        color: isDark ? '#f8fafc' : '#0f172a',
      }}
    >
      {message}
    </div>
  );
}
```

### ② Promise 해제와 Suspense 연동

`use(promise)`를 사용하면 `<Suspense>` 경계와 함께 비동기 데이터의 결과를 동기 코드처럼 읽을 수 있습니다. **단, Promise를 렌더링 본문에서 새로 생성하면 무한 요청이 발생하므로**, 컴포넌트 바깥이나 서버 컴포넌트·상위 모듈에서 생성해 prop으로 전달해야 합니다.

```tsx
import { Suspense, use } from 'react';

interface UserProfile {
  id: number;
  name: string;
  role: string;
}

function ProfileCard({ userPromise }: { userPromise: Promise<UserProfile> }) {
  // Promise가 pending이면 가장 가까운 Suspense fallback을 표시
  const user = use(userPromise);

  return (
    <div>
      <h4>{user.name}</h4>
      <p>역할: {user.role}</p>
    </div>
  );
}

// 컴포넌트 외부 또는 상위 로더에서 생성된 Promise를 전달
export function ProfileSection({ userPromise }: { userPromise: Promise<UserProfile> }) {
  return (
    <Suspense fallback={<p>프로필 불러오는 중...</p>}>
      <ProfileCard userPromise={userPromise} />
    </Suspense>
  );
}
```

> [!IMPORTANT]
> `use()`를 사용할 때 발생하는 에러(rejected Promise)는 가장 가까운 **Error Boundary**로 전파됩니다. `use()`로 Promise를 소비하는 영역은 `<Suspense>`와 Error Boundary로 함께 감싸는 것이 안전합니다.

---

## 5. Context의 한계: 언제 외부 상태 관리로 넘어갈까?

Context는 **DI(의존성 주입) 도구**로 설계되었기 때문에, 구독자의 **일부 속성(slice)만 선택해서 리렌더링을 건너뛰는 기능(selector)**이 기본적으로 없습니다.

- **Context + `useReducer`가 적합한 경우**: 테마, 현재 로그인 사용자 정보, 다국어(i18n), 모달/토스트 트리, 특정 페이지 내부의 복합 폼·위저드처럼 변경 빈도가 낮거나 범위가 좁은 상태.
- **Zustand 등 외부 스토어를 고려해야 하는 경우**: 빈번하게 갱신되는 전역 클라이언트 상태, 컴포넌트별로 특정 필드만 구독해야 하는 성능 민감 UI, Provider 중첩이 깊어지는 앱.

바로 다음 11장에서 Zustand v5를 통해 이 문제를 어떻게 우아하게 해결하는지 다룹니다.

---

## 요약

- React 19에서는 `.Provider` 없이 **`<Context value={...}>`**를 직접 렌더링할 수 있다.
- Context 기본값은 `null`로 두고 커스텀 훅(`useTheme`, `useCartState`)에서 null 검사를 수행해 타입 안전성과 디버깅 편의성을 높인다.
- `useReducer`의 `action`은 **판별 유니온**과 `never` 소진 검사로 작성해 누락된 케이스를 컴파일 타임에 잡는다.
- **State Context와 Dispatch Context를 분리**하면 액션만 호출하는 컴포넌트의 불필요한 리렌더링을 제거할 수 있다.
- React 19의 **`use()` API**는 조건문·조기 반환 이후에도 Context를 읽을 수 있으며, `<Suspense>`와 함께 Promise 결과를 해제한다.

---

## 연습문제

1. **소진 검사 실습**: `cartReducer`에 `{ type: 'APPLY_DISCOUNT'; payload: { percent: number } }` 액션을 추가하고, `switch` 문을 수정하기 전에 어떤 TypeScript 에러가 발생하는지 확인한 뒤 올바르게 구현해 보세요.
2. **State/Dispatch 분리 효과 측정**: `CartProvider`를 단일 Context로 작성했을 때와 State/Dispatch로 분리했을 때, `AddToCartButton`에 `console.log`를 넣어 리렌더링 횟수 차이를 비교해 보세요.
3. **알림(Toast) Context 만들기**: `PUSH_TOAST`, `DISMISS_TOAST`, `CLEAR_TOASTS` 액션을 가진 `ToastProvider`와 `useToastDispatch` 훅을 작성해 보세요.
4. **조건부 `use()` 적용**: `useContext`를 쓰면 규칙 위반이 되는 조기 반환 이후의 컴포넌트 로직을 React 19의 `use(ThemeContext)`로 안전하게 작성해 보세요.

---

[◀ 이전: 9장. 커스텀 훅 설계](ch09-커스텀훅설계.md) | [📖 목차](00-목차.md) | [다음: 11장. 전역 상태 관리: Zustand](ch11-전역상태관리_Zustand.md)
