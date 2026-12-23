# 1장. React 소개와 Vite 환경

[◀ 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. JSX와 컴포넌트 기초 ▶](ch02-JSX와컴포넌트기초.md)

---

이 장에서는 React 19의 핵심 특징과 Vite + TypeScript 5.x 기반의 모던 프론트엔드 개발 환경을 구축합니다. 또한 코드 품질과 일관성을 자동으로 유지해 주는 ESLint와 Prettier 설정, 그리고 개발 단계에서 잠재적 버그를 조기에 드러내는 `StrictMode`의 동작 원리를 살펴봅니다.

## 1.1 왜 React 19와 TypeScript인가?

React는 사용자 인터페이스를 **상태(State)의 함수**로 표현하는 라이브러리입니다. 화면을 직접 조작하는 대신 "현재 상태가 이러할 때 UI는 이렇게 보여야 한다"고 선언하면, React가 변경된 부분만 효율적으로 실제 DOM에 반영합니다.

**React 19**에서 특히 주목할 변화는 다음과 같습니다.

| 영역 | 주요 변화 | 실무에서의 의미 |
| --- | --- | --- |
| Actions & 폼 훅 | `useActionState`, `useFormStatus`, `useOptimistic` 안정화 | 비동기 제출, 로딩 상태, 낙관적 UI 업데이트의 보일러플레이트 감소 |
| `use` API | 렌더링 중 Promise·Context를 읽을 수 있는 API | Suspense와 결합한 선언적 데이터/리소스 소비 |
| `ref` prop 단순화 | 함수 컴포넌트에서 `forwardRef` 없이 일반 `ref` prop 수신 | 래퍼 컴포넌트 작성과 타입 정의가 간결해짐 |
| 문서 메타데이터 | 컴포넌트 내부에서 `<title>`, `<meta>`, `<link>` 직접 렌더링 | 별도 헬퍼 없이 문서 헤더 관리 가능 |
| TypeScript 5.x 궁합 | `@types/react` 19에서 `JSX` 네임스페이스·`ReactNode`·`RefObject` 타입 개선 | 더 엄격하고 예측 가능한 타입 검사 |

여기에 **TypeScript 5.x**를 결합하면 컴포넌트의 입력 계약(Props)과 상태 구조를 컴파일 시점에 검증할 수 있어, 리팩토링 안정성과 IDE 자동 완성 경험이 획기적으로 향상됩니다.

> [!NOTE]
> React 19부터 `forwardRef`가 없어도 함수 컴포넌트가 `ref`를 일반 prop으로 받을 수 있습니다. 기존 `forwardRef` 코드도 당장 동작하지만, 새 프로젝트에서는 단순한 prop 전달 방식을 권장합니다.

## 1.2 Vite로 React + TypeScript 프로젝트 생성하기

**Vite**는 개발 서버 실행 시 전체 번들을 미리 만들지 않고 브라우저의 네이티브 ES Modules(ESM)를 활용합니다. 의존성 사전 번들링에는 Go 기반의 `esbuild`를, 프로덕션 빌드에는 `Rollup`을 사용해 매우 빠른 HMR(Hot Module Replacement)과 최적화된 산출물을 제공합니다.

### 프로젝트 생성 및 실행

Node.js LTS(20.19+ 또는 22.12+ 권장)가 설치되어 있는지 먼저 확인한 뒤, Vite 템플릿으로 프로젝트를 생성합니다.

```bash
node -v
npm create vite@latest my-react-app -- --template react-ts
cd my-react-app
npm install
npm run dev
```

실행 결과 예시는 다음과 같습니다.

```text
v22.14.0

Scaffolding project in ./my-react-app...
Done. Now run:

  cd my-react-app
  npm install
  npm run dev

  VITE v6.2.0  ready in 248 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

### 생성된 프로젝트 구조 이해

```text
my-react-app/
├── index.html              # 앱의 유일한 HTML 진입점 (ESM 스크립트 로드)
├── package.json            # 의존성 및 npm 스크립트 정의
├── tsconfig.json           # TypeScript 프로젝트 참조 루트 설정
├── tsconfig.app.json       # src/ 브라우저 코드용 TS 설정
├── tsconfig.node.json      # vite.config.ts 등 Node 환경용 TS 설정
├── vite.config.ts          # Vite 플러그인 및 빌드 설정
├── eslint.config.js        # ESLint Flat Config
└── src/
    ├── main.tsx            # React 루트 마운트 진입점
    ├── App.tsx             # 최상위 컴포넌트
    ├── index.css           # 전역 스타일
    └── vite-env.d.ts       # Vite 클라이언트/정적 에셋 타입 선언
```

### `vite.config.ts`와 경로 별칭(`@/`) 설정

프로젝트가 커지면 `../../../components/Button` 같은 상대 경로가 읽기 어려워집니다. `src` 디렉터리를 `@` 별칭으로 등록해 두면 깔끔하게 임포트할 수 있습니다.

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'node:path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 5173,
    open: false,
  },
});
```

TypeScript 컴파일러도 같은 별칭을 이해하도록 `tsconfig.app.json`에 `paths`를 추가합니다.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"]
}
```

> [!TIP]
> `noUncheckedIndexedAccess: true` 옵션을 켜면 `items[0]`의 타입이 `T`가 아니라 `T | undefined`로 추론됩니다. 런타임에 자주 발생하는 `Cannot read properties of undefined` 오류를 컴파일 단계에서 미리 잡을 수 있습니다.

## 1.3 `main.tsx`와 `StrictMode` 이해하기

Vite 템플릿의 `index.html`에는 `<div id="root"></div>`가 있고, `src/main.tsx`에서 React 19의 `createRoot`로 앱을 마운트합니다.

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';
import './index.css';

const rootElement = document.getElementById('root');

if (!rootElement) {
  throw new Error('#root 요소를 찾을 수 없습니다. index.html을 확인하세요.');
}

createRoot(rootElement).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

비-null 단언(`document.getElementById('root')!`) 대신 명시적 가드를 작성하면 예상치 못한 DOM 누락 시 원인이 명확한 에러 메시지를 얻을 수 있습니다.

### `StrictMode`가 개발 환경에서만 하는 일

`<StrictMode>`는 실제 DOM에 아무 요소도 추가하지 않으며, **개발 모드(`vite dev`)에서만** 다음 검사를 수행합니다. 프로덕션 빌드(`vite build`)에서는 완전히 비활성화되어 성능에 영향을 주지 않습니다.

1. **컴포넌트 함수 이중 호출**: 렌더 단계가 순수한지 검증합니다. 렌더링 도중 외부 변수를 변경하는 버그가 있다면 두 번 실행되며 즉시 드러납니다.
2. **Effect 재실행 (Setup → Cleanup → Setup)**: `useEffect`의 클린업 함수가 제대로 작성되었는지 검사합니다. 이벤트 리스너나 타이머 해제를 빠뜨리면 메모리 누수나 중복 동작이 바로 보입니다.
3. **더 이상 사용되지 않는(Deprecated) API 경고**: 오래된 React 패턴 사용을 콘솔로 알려줍니다.

```tsx
// src/App.tsx
export function App() {
  console.log('App 렌더링됨'); // 개발 환경 StrictMode에서는 2회 출력
  return (
    <main>
      <h1>React 19 + Vite + TypeScript</h1>
      <p>개발 환경 준비가 완료되었습니다.</p>
    </main>
  );
}

export default App;
```

## 1.4 ESLint(Flat Config)와 Prettier 설정

ESLint는 **코드 품질과 잠재적 버그**(Hook 규칙 위반, 사용하지 않는 변수, 의존성 배열 누락 등)를 검사하고, Prettier는 **코드 포맷팅**(들여쓰기, 따옴표, 세미콜론, 줄 바꿈)을 담당합니다. 두 도구의 역할이 겹쳐 충돌하지 않도록 `eslint-config-prettier`를 함께 설치합니다.

```bash
npm install -D prettier eslint-config-prettier
```

### `.prettierrc` 예시

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2
}
```

### `eslint.config.js` 핵심 구성

Vite의 최신 템플릿은 ESLint 9의 Flat Config(`eslint.config.js`)를 사용합니다.

```javascript
// eslint.config.js
import js from '@eslint/js';
import globals from 'globals';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';
import tseslint from 'typescript-eslint';
import prettierConfig from 'eslint-config-prettier';

export default tseslint.config(
  { ignores: ['dist'] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended],
    files: ['**/*.{ts,tsx}'],
    languageOptions: {
      ecmaVersion: 2022,
      globals: globals.browser,
    },
    plugins: {
      'react-hooks': reactHooks,
      'react-refresh': reactRefresh,
    },
    rules: {
      ...reactHooks.configs.recommended.rules,
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],
    },
  },
  prettierConfig,
);
```

### `package.json` 검증 스크립트 추가

CI나 커밋 전에 타입 체크, 린트, 포맷, 빌드를 한 번에 점검할 수 있도록 스크립트를 정리합니다.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "lint": "eslint .",
    "format": "prettier --write \"src/**/*.{ts,tsx,css}\"",
    "format:check": "prettier --check \"src/**/*.{ts,tsx,css}\""
  }
}
```

```bash
npm run typecheck
npm run lint
npm run build
```

> [!NOTE]
> `vite dev`와 `vite build`는 속도 때문에 **esbuild로 타입을 제거(transpile)할 뿐 타입 체크를 수행하지 않습니다.** 따라서 `build` 스크립트 앞에 `tsc -b &&`를 두어 타입 오류가 있는 코드가 프로덕션 번들로 나가지 않도록 막는 것이 중요합니다.

## 1.5 모범 사례와 흔한 함정

### 모범 사례
- **타입 체크와 번들링 분리 인식**: IDE 경고에만 의존하지 말고 `npm run typecheck`를 CI 파이프라인에 포함하세요.
- **`StrictMode`를 끄지 말 것**: 이중 실행으로 인해 버그가 보이면 `StrictMode`를 제거할 것이 아니라 컴포넌트 순수성이나 Effect 클린업을 고쳐야 합니다.
- **절대 경로 별칭 일관성**: `vite.config.ts`와 `tsconfig.app.json` 양쪽 모두에 `@/*` 별칭을 동시에 선언하세요.

### 흔한 함정
1. **환경 변수 접두사 누락**: Vite에서는 보안상 `VITE_`로 시작하는 환경 변수만 클라이언트 코드(`import.meta.env.VITE_API_URL`)에 노출됩니다. `API_URL`처럼 접두사를 빼먹으면 런타임에 `undefined`가 됩니다.
2. **ESLint와 Prettier 규칙 충돌**: `eslint-config-prettier`를 `extends` 배열의 **마지막**에 배치하지 않으면 포맷팅 경고가 반복됩니다.
3. **한 파일에 컴포넌트와 임의의 헬퍼 함수 혼재**: Vite의 Fast Refresh가 정상 동작하려면 컴포넌트 파일에서는 가급적 컴포넌트(또는 상수)만 export하는 편이 좋습니다.

## 요약

- React 19는 Actions 훅, `use` API, `ref` prop 단순화, 개선된 TypeScript 타입을 제공합니다.
- Vite는 ESM 기반의 빠른 개발 서버와 Rollup 기반의 최적화된 프로덕션 빌드를 제공합니다.
- `vite` 자체는 타입 검사를 하지 않으므로 `tsc -b`로 별도 타입 체크를 수행해야 합니다.
- `StrictMode`는 개발 환경에서 이중 실행을 통해 비순수 렌더링과 누락된 Effect 클린업을 조기에 발견해 줍니다.
- ESLint(품질)와 Prettier(포맷)를 `eslint-config-prettier`로 조합해 일관된 코드베이스를 유지합니다.

## 연습문제

1. `npm create vite@latest`로 `react-ts` 템플릿 프로젝트를 생성하고, `vite.config.ts`와 `tsconfig.app.json`에 `@/` 경로 별칭을 설정한 뒤 `src/components/Welcome.tsx`를 `@/components/Welcome`으로 불러와 렌더링해 보세요.
2. `tsconfig.app.json`에 `noUncheckedIndexedAccess: true`를 활성화한 뒤, `const first = ['a', 'b'][0];`의 길이를 출력하는 코드를 작성해 어떤 타입 오류가 발생하는지 확인하고 안전하게 수정해 보세요.
3. `src/App.tsx`에 의도적으로 `console.log`를 넣고 개발 서버(`npm run dev`)와 프리뷰 서버(`npm run build && npm run preview`)에서 콘솔 출력 횟수가 어떻게 다른지 비교해 보세요.
4. `package.json`에 `check` 스크립트를 추가하여 `npm run typecheck && npm run lint && npm run format:check`가 한 번에 실행되도록 구성해 보세요.

---

[◀ 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. JSX와 컴포넌트 기초 ▶](ch02-JSX와컴포넌트기초.md)
