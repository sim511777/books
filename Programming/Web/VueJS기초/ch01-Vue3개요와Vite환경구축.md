# 1장. Vue 3 개요와 Vite 환경 구축

[◀ 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 템플릿 문법과 반응성 시스템 ▶](ch02-템플릿문법과반응성시스템.md)

---

## 1.1 왜 Vue 3인가? — 프로그레시브 프레임워크의 철학

Vue.js는 에반 유(Evan You)가 만든 **프로그레시브(Progressive) 자바스크립트 프레임워크**입니다. 여기서 *프로그레시브*란 "작게 시작해서 필요에 따라 점진적으로 확장할 수 있다"는 뜻을 담고 있습니다. 기존 정적 HTML 페이지의 위젯 하나에만 가볍게 붙일 수도 있고, Vue Router·Pinia·TanStack Query·Vitest를 조합해 대규모 단일 페이지 애플리케이션(SPA)을 구축할 수도 있으며, Nuxt 3로 서버 사이드 렌더링(SSR)까지 자연스럽게 확장할 수 있습니다.

Vue 3(현재 3.5+ 라인)는 Vue 2의 장점은 유지하면서 아키텍처를 전면 재설계해 다음과 같은 핵심 강점을 제공합니다.

- **Proxy 기반 반응성 엔진**: Vue 2의 `Object.defineProperty` 한계를 넘어 객체 속성 추가/삭제, 배열 인덱스 변경, `Map`/`Set`까지 완벽하게 추적합니다.
- **Composition API와 `<script setup>`**: 관련 로직을 기능 단위로 모아 재사용하고 TypeScript 타입 추론을 극대화합니다.
- **컴파일러 최적화**: 템플릿 컴파일 시점에 정적 노드와 동적 노드(`PatchFlag`)를 구분해 가상 DOM 비교(Diff) 비용을 크게 줄입니다.
- **트리 쉐이킹(Tree-shaking) 친화적 구조**: 사용하지 않는 기능(`Transition`, `KeepAlive` 등)은 최종 프로덕션 번들에서 자동으로 제외됩니다.
- **일관된 공식 생태계**: 빌드 도구(Vite), 라우터(Vue Router 4), 상태 관리(Pinia), 테스트(Vitest)가 모두 같은 철학으로 설계되어 설정 피로도가 낮습니다.

> **참고**: Vue 3.5("Tengen Toppa Gurren Lagann")에서는 반응성 시스템 메모리 사용량 약 56% 절감, 반응형 Props 구조 분해 안정화, `useTemplateRef()`, `useId()` 등이 정식 도입되어 개발 경험과 성능이 한층 향상되었습니다.

### 주요 프론트엔드 프레임워크 비교

| 비교 항목 | Vue 3 (3.5+) | React (19) | Angular (19) |
|---|---|---|---|
| 핵심 패러다임 | 반응형 템플릿 + Composition API | JSX + 함수형 컴포넌트 + Hooks | TypeScript 클래스 + Signals/RxJS |
| 학습 곡선 | 낮음 (HTML/CSS/JS 친화적) | 중간 (상태 불변성·렌더링 모델 이해 필요) | 높음 (DI·모듈·RxJS 등 개념 다수) |
| 기본 상태 갱신 | Proxy 자동 의존성 추적 | `setState` 호출로 명시적 리렌더 | Change Detection / Signals |
| 공식 라우터·상태관리 | Vue Router 4, Pinia (공식) | 서드파티 선택 (React Router, Zustand 등) | Router, RxJS/Signals (내장) |
| 기본 빌드 도구 | Vite | Vite / Next.js 등 선택 | Angular CLI (esbuild/Vite) |
| TypeScript 지원 | `<script setup lang="ts">` 완벽 지원 | 우수 (JSX/TSX 통합) | 기본 언어(강제) |

---

## 1.2 모던 Vue 애플리케이션 아키텍처 미리보기

실무에서 Vue 3 앱은 보통 단일 파일 컴포넌트(`.vue`, SFC)를 계층적으로 조합하고, 전역 상태·재사용 로직·API 통신을 UI 계층과 분리해 설계합니다.

![Vue 3 모던 애플리케이션 컴포넌트 아키텍처](images/vue-component-architecture.svg)

위 그림처럼 데이터는 상위에서 하위로 **Props**를 통해 내려가고, 사용자 액션이나 변경 요청은 하위에서 상위로 **Emits**를 통해 올라갑니다. 여러 화면이 공유하는 상태는 **Pinia 스토어**에, 반복되는 비동기·브라우저 로직은 **Composables**에, 백엔드 통신과 캐싱은 **API 계층**에 두면 코드가 커져도 유지보수가 쉬워집니다.

---

## 1.3 개발 환경 준비 (Node.js · pnpm · VS Code)

### 1) Node.js LTS 설치 확인

Vite 6과 최신 Vue 3 생태계는 **Node.js 20.19+ 또는 22.12+ LTS** 버전을 권장합니다. 터미널에서 버전을 확인하세요.

```bash
node -v
npm -v
```

예상 출력:

```text
v22.14.0
10.9.2
```

패키지 매니저는 `npm`을 그대로 써도 되지만, 디스크 용량을 아끼고 설치 속도가 빠른 `pnpm`을 함께 설치해 두면 실무 프로젝트에서 매우 편리합니다.

```bash
npm install -g pnpm
pnpm -v
```

### 2) VS Code 확장 프로그램

Vue 3 + TypeScript 개발을 위한 필수 VS Code 확장은 다음과 같습니다.

| 확장 이름 | ID | 역할 |
|---|---|---|
| **Vue - Official** | `Vue.volar` | `.vue` SFC 구문 강조, `<script setup lang="ts">` 타입 검사, 자동 완성 |
| **ESLint** | `dbaeumer.vscode-eslint` | 코드 품질 규칙 실시간 검사 |
| **Prettier - Code formatter** | `esbenp.prettier-vscode` | 팀 단위 코드 포맷 자동 정리 |
| **Tailwind CSS IntelliSense** | `bradlc.vscode-tailwindcss` | Tailwind 클래스 자동 완성 (13장 이후 활용) |

> **주의**: 과거에 설치했던 `Vetur` 확장이 남아 있다면 반드시 비활성화하거나 삭제하세요. `Vue - Official`(구 Volar)과 충돌해 템플릿 타입 오류와 중복 자동 완성을 일으킵니다.

---

## 1.4 Vite + Vue 3 + TypeScript 프로젝트 생성

공식 스캐폴딩 도구 `create-vue`를 사용하면 Vue 3, Vite, TypeScript, Vue Router, Pinia, Vitest, ESLint가 깔끔하게 설정된 프로젝트를 몇 초 만에 생성할 수 있습니다.

```bash
pnpm create vue@latest vue3-ts-starter
```

대화형 프롬프트가 나타나면 이 책의 기초 단계에 맞게 아래와 같이 선택합니다.

```text
Vue.js - The Progressive JavaScript Framework

✔ Project name: … vue3-ts-starter
✔ Add TypeScript? … Yes
✔ Add JSX Support? … No
✔ Add Vue Router for Single Page Application development? … Yes
✔ Add Pinia for state management? … Yes
✔ Add Vitest for Unit Testing? … Yes
✔ Add an End-to-End Testing Solution? › No
✔ Add ESLint for code quality? … Yes
✔ Add Prettier for code formatting? … Yes
```

프로젝트 디렉터리로 이동해 의존성을 설치하고 개발 서버를 실행합니다.

```bash
cd vue3-ts-starter
pnpm install
pnpm dev
```

예상 출력:

```text
  VITE v6.2.0  ready in 284 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

브라우저에서 `http://localhost:5173/`을 열면 Vue 3 시작 화면이 나타납니다.

### 왜 Vite가 빠른가?

기존 번들러(Webpack 등)는 개발 서버를 띄울 때 애플리케이션 전체를 먼저 번들링했습니다. 반면 **Vite**는 브라우저의 네이티브 ES Modules(ESM) 기능을 활용해 **현재 화면이 요청한 파일만 즉시 변환**해 제공하고, 변경된 파일만 교체하는 초고속 **HMR(Hot Module Replacement)**을 지원합니다. 프로덕션 빌드(`pnpm build`)에서는 Rollup을 사용해 트리 쉐이킹과 코드 스플리팅을 수행합니다.

---

## 1.5 프로젝트 폴더 구조와 핵심 설정 파일

생성된 프로젝트의 기본 구조는 다음과 같습니다.

```text
vue3-ts-starter/
├── index.html              # SPA 진입 HTML (<div id="app"> + main.ts 모듈 로드)
├── package.json            # 스크립트 및 의존성 목록
├── tsconfig.json           # TypeScript 프로젝트 참조 루트 설정
├── tsconfig.app.json       # src/ 브라우저 코드용 TypeScript 설정
├── tsconfig.node.json      # vite.config.ts 등 Node 환경용 설정
├── vite.config.ts          # Vite 플러그인, 경로 별칭(@), 빌드 설정
└── src/
    ├── main.ts             # createApp() 실행 및 플러그인 등록 진입점
    ├── App.vue             # 루트 컴포넌트
    ├── assets/             # CSS, 이미지 등 정적 리소스
    ├── components/         # 재사용 UI 컴포넌트
    ├── router/             # Vue Router 설정 (index.ts)
    ├── stores/             # Pinia 스토어 (counter.ts 등)
    └── views/              # 라우트 페이지 컴포넌트
```

### `index.html`과 `src/main.ts`

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vue 3 + TypeScript 학습 앱</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

```ts
// src/main.ts
import './assets/main.css'

import { createApp } from 'vue'
import { createPinia } from 'pinia'

import App from './App.vue'
import router from './router'

const app = createApp(App)

app.use(createPinia())
app.use(router)

app.mount('#app')
```

`createApp(App)`으로 애플리케이션 인스턴스를 생성하고, `.use()`로 Pinia와 Router 같은 플러그인을 등록한 뒤 `.mount('#app')`으로 실제 DOM에 연결합니다. Vue 3에서는 전역 `Vue` 객체를 오염시키지 않고 인스턴스 단위로 플러그인을 등록하므로, 같은 페이지에 독립적인 Vue 앱 여러 개를 띄울 수도 있습니다.

### `vite.config.ts` 핵심 살펴보기

```ts
// vite.config.ts
import { fileURLToPath, URL } from 'node:url'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueDevTools from 'vite-plugin-vue-devtools'

export default defineConfig({
  plugins: [vue(), vueDevTools()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
  server: {
    port: 5173,
    open: false,
  },
})
```

- `vue()`: `.vue` 단일 파일 컴포넌트를 컴파일합니다.
- `resolve.alias`: `@/`를 `src/`로 매핑해 `../../../components/Button.vue` 대신 `@/components/Button.vue`처럼 깔끔하게 import할 수 있습니다.
- `vite-plugin-vue-devtools`: 개발 중 브라우저 안에서 바로 컴포넌트 트리·Pinia·라우터를 점검할 수 있는 DevTools 오버레이를 제공합니다.

> **팁**: `package.json`의 타입 검사는 `tsc`가 아닌 **`vue-tsc`**로 실행됩니다. 일반 `tsc`는 `.vue` 파일을 이해하지 못하므로 빌드 전에 반드시 `pnpm type-check`(= `vue-tsc --build`)를 함께 돌리는 습관을 들이세요.

---

## 1.6 첫 번째 단일 파일 컴포넌트(SFC) 작성하기

Vue의 핵심은 HTML·JavaScript/TypeScript·CSS를 하나의 `.vue` 파일에 응집력 있게 담는 **단일 파일 컴포넌트(Single-File Component)**입니다. `src/components/WelcomeCounter.vue`를 만들어 봅시다.

```vue
<!-- src/components/WelcomeCounter.vue -->
<script setup lang="ts">
import { ref, computed } from 'vue'

const title = ref<string>('Vue 3 + TypeScript 첫 컴포넌트')
const count = ref<number>(0)

const doubleCount = computed(() => count.value * 2)

function increment() {
  count.value += 1
}

function reset() {
  count.value = 0
}
</script>

<template>
  <section class="counter-card">
    <h2>{{ title }}</h2>
    <p class="count-text">
      현재 값: <strong>{{ count }}</strong> (2배: {{ doubleCount }})
    </p>
    <div class="actions">
      <button type="button" class="btn-primary" @click="increment">+1 증가</button>
      <button type="button" class="btn-secondary" @click="reset">초기화</button>
    </div>
  </section>
</template>

<style scoped>
.counter-card {
  max-width: 420px;
  padding: 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  background-color: #ffffff;
}

.count-text {
  margin: 0.75rem 0 1.25rem;
  font-size: 1.05rem;
  color: #334155;
}

.actions {
  display: flex;
  gap: 0.5rem;
}

button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary {
  background-color: #42b883;
  color: #ffffff;
}

.btn-secondary {
  background-color: #e2e8f0;
  color: #1e293b;
}
</style>
```

코드의 세 블록이 각각 어떤 역할을 하는지 확인해 보세요.

1. **`<script setup lang="ts">`**: 컴포넌트의 반응형 상태(`ref`), 파생 값(`computed`), 이벤트 핸들러 함수를 작성합니다. 최상위 변수와 함수는 별도의 `return` 없이 템플릿에서 바로 사용할 수 있습니다.
2. **`<template>`**: 선언적 UI 구조를 작성합니다. `{{ count }}`로 상태를 출력하고 `@click="increment"`로 이벤트를 연결합니다.
3. **`<style scoped>`**: `scoped` 속성이 붙은 스타일은 컴파일 시 고유한 `data-v-xxxxxx` 속성이 부여되어 현재 컴포넌트 내부에만 적용되므로 다른 컴포넌트와 클래스명이 충돌하지 않습니다.

### `package.json` 주요 스크립트 확인

```bash
pnpm dev         # Vite 개발 서버 실행 (HMR 활성화)
pnpm type-check  # vue-tsc로 .vue 및 .ts 전체 타입 검사
pnpm build       # 타입 검사 + 프로덕션 번들 빌드 (dist/)
pnpm preview     # 빌드된 dist/ 결과를 로컬 서버로 미리 확인
pnpm lint        # ESLint 검사 및 자동 수정
```

---

## 요약

- Vue 3는 작은 위젯부터 대규모 SPA/SSR까지 점진적으로 확장할 수 있는 **프로그레시브 프레임워크**입니다.
- **Vite**는 개발 시 네이티브 ESM 기반의 초고속 HMR을 제공하고, 프로덕션에서는 Rollup으로 최적화 빌드를 수행합니다.
- **`.vue` SFC**는 `<script setup lang="ts">`, `<template>`, `<style scoped>` 세 블록으로 로직·뷰·스타일을 응집력 있게 구성합니다.
- TypeScript 타입 검증은 반드시 **`vue-tsc`**를 통해 `.vue` 파일까지 포함해 수행하며, VS Code에는 `Vue - Official` 확장만 활성화합니다.

---

## 연습문제

1. `pnpm create vue@latest`로 새 프로젝트를 생성하고, `index.html`의 `<title>`을 원하는 이름으로 바꾼 뒤 브라우저 탭에 반영되는지 확인하세요.
2. `WelcomeCounter.vue`에 `-1 감소` 버튼을 추가하고, `count`가 `0` 미만으로 내려가지 않도록 방어 로직과 `disabled` 처리를 구현해 보세요.
3. `src/components/GreetingCard.vue`를 새로 만들어 현재 시각에 따라 "좋은 아침입니다 / 좋은 오후입니다 / 좋은 저녁입니다"를 표시하는 컴포넌트를 작성하고 `App.vue`에 렌더링해 보세요.
4. 터미널에서 `pnpm build`와 `pnpm preview`를 차례로 실행해 `dist/` 폴더의 번들 파일 구조를 확인하고, `pnpm dev`와의 차이점을 정리해 보세요.

---

[◀ 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 템플릿 문법과 반응성 시스템 ▶](ch02-템플릿문법과반응성시스템.md)
