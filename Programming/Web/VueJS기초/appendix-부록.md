# 부록. Vue.js 3 실전 치트 시트 & 트러블슈팅

[◀ 이전: 18장. 실전 프로젝트 관리 대시보드](ch18-실전프로젝트관리대시보드.md) | [📖 목차](00-목차.md)

이 부록은 실무에서 Vue 3 + TypeScript 프로젝트를 개발할 때 빠르게 찾아볼 수 있는 **Composition API 치트 시트**, **React vs Vue 개념 비교표**, **자주 만나는 트러블슈팅 가이드**, 그리고 **추천 학습 리소스**를 정리한 레퍼런스입니다.

---

## A.1 Composition API & `<script setup>` 치트 시트

### 반응성 핵심 API

| API | 역할 | 주의사항 |
| :--- | :--- | :--- |
| `ref(initial)` | 원시값/객체 반응형 래퍼 생성 | JS 코드에서는 `.value`, 템플릿에서는 자동 언래핑 |
| `reactive(obj)` | 객체·배열 깊은 반응형 프록시 생성 | 구조 분해 시 반응성 상실 (`toRefs` 사용) |
| `computed(() => ...)` | 캐싱되는 파생 상태 | 부수 효과(API 호출 등) 금지 |
| `readonly(source)` | 읽기 전용 프록시 반환 | 외부로 내부 상태 노출 시 보호용 |
| `shallowRef(initial)` | 최상위 `.value` 교체만 추적 | 대용량 리스트·차트 인스턴스 최적화 |
| `toRef` / `toRefs` | 반응형 객체 프로퍼티를 `ref`로 변환 | `storeToRefs(store)`와 함께 자주 사용 |

### 감시자와 라이프사이클 훅

| API | 실행 시점 및 용도 |
| :--- | :--- |
| `watch(src, cb, opts)` | 특정 반응형 소스 변경 시 이전/새 값(`newVal, oldVal`)과 함께 실행 |
| `watchEffect(cb)` | 내부에서 읽은 반응형 의존성을 자동 추적해 즉시 실행 |
| `onMounted(cb)` | DOM 마운트 완료 후 (외부 라이브러리, 포커스, 측정) |
| `onUpdated(cb)` | 반응형 상태 변경으로 DOM이 다시 그려진 후 |
| `onBeforeUnmount(cb)` | 컴포넌트 언마운트 직전 (타이머·이벤트 리스너 정리) |
| `nextTick()` | 다음 DOM 업데이트 사이클이 끝날 때까지 대기 (`await nextTick()`) |

### `<script setup lang="ts">` 매크로 패턴

```vue
<script setup lang="ts">
// 1. Props (Vue 3.5+ 반응형 구조 분해 지원)
const { title, count = 0 } = defineProps<{
  title: string
  count?: number
}>()

// 2. Emits
const emit = defineEmits<{
  save: [id: string, value: string]
  cancel: []
}>()

// 3. 양방향 v-model (Vue 3.4+ 권장)
const modelValue = defineModel<string>({ default: '' })

// 4. 템플릿 참조 (Vue 3.5+ 권장)
const inputEl = useTemplateRef<HTMLInputElement>('searchInput')

// 5. 부모 컴포넌트에 공개할 메서드/상태
defineExpose({
  focus: () => inputEl.value?.focus(),
})
</script>

<template>
  <input ref="searchInput" v-model="modelValue" :placeholder="title" />
  <button type="button" @click="emit('save', '1', modelValue)">저장 ({{ count }})</button>
</template>
```

---

## A.2 React vs Vue 3 핵심 개념 비교표

React 경험자가 Vue 3를 배우거나 두 기술 스택을 비교 검토할 때 유용한 대응표입니다.

| 개념 | React 19 | Vue 3.5 (`<script setup>`) |
| :--- | :--- | :--- |
| 컴포넌트 선언 | 함수형 컴포넌트 + JSX | Single File Component (`.vue`) |
| 로컬 상태 | `useState` | `ref`, `reactive` |
| 파생 값 메모이제이션 | `useMemo` | `computed` (의존성 자동 추적) |
| 사이드 이펙트 | `useEffect(fn, deps)` | `watch`, `watchEffect` |
| 마운트 / 언마운트 | `useEffect(() => ..., [])` | `onMounted` / `onBeforeUnmount` |
| 양방향 폼 바인딩 | `value` + `onChange` 수동 연결 | `v-model` / `defineModel` |
| 조건부 렌더링 | `{cond && <Comp />}` | `v-if` / `v-else` / `v-show` |
| 리스트 렌더링 | `items.map(i => <li key={i.id}>)` | `v-for="i in items" :key="i.id"` |
| 자식 콘텐츠 전달 | `children` / render props | `<slot>` / Scoped Slots |
| 전역 DI | `createContext` + `useContext` | `provide` / `inject` |
| 로직 재사용 | Custom Hook (`use*`) | Composable (`use*`) |
| DOM 참조 | `useRef` | `useTemplateRef` |
| 상태 관리 표준 | Zustand / Redux Toolkit | Pinia |
| 풀스택 메타 프레임워크 | Next.js | Nuxt 3 |

---

## A.3 자주 만나는 트러블슈팅 가이드

| 증상 / 오류 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| 값이 바뀌는데 화면이 갱신되지 않음 | `reactive` 객체나 Pinia 스토어를 일반 구조 분해함 | `toRefs()` 또는 `storeToRefs()` 사용 |
| `TypeError: Cannot read properties of undefined` (템플릿) | 비동기 데이터가 로드되기 전 중첩 프로퍼티 접근 | `v-if="data"` 가드 또는 옵셔널 체이닝(`data?.user?.name`) |
| 배포 후 새로고침 시 `404 Not Found` | History 모드 SPA에서 Nginx/호스팅 서버 리다이렉트 누락 | Nginx에 `try_files $uri $uri/ /index.html;` 추가 |
| Nuxt `Hydration completed but contains mismatches` | 서버·클라이언트 초기 렌더링 값 불일치 (`Date`, `window`, `Math.random`) | `<ClientOnly>` 사용 또는 `onMounted` 내부로 이동 |
| `watch`가 객체 내부 속성 변경을 감지하지 못함 | 기본값은 얕은(shallow) 감시 | `{ deep: true }` 지정 또는 특정 getter(`() => obj.name`) 감시 |
| Vitest에서 `trigger()` 후 단언 실패 | DOM 업데이트 전에 `expect()` 실행 | `await wrapper.get(...).trigger('click')`처럼 항상 `await` |
| 빌드 시 TypeScript 타입 오류는 안 잡힘 | `vite build`는 트랜스파일만 수행 | `package.json`에 `vue-tsc --noEmit` 스크립트 별도 실행 |

> [!TIP]
> CI 파이프라인에서는 `npm run type-check && npm run test:run && npm run build` 순서로 검증하면 타입 오류, 테스트 실패, 번들 오류를 모두 배포 전에 차단할 수 있습니다.

---

## A.4 추천 공식 문서 및 학습 리소스

- **Vue.js 공식 문서**: [https://vuejs.org](https://vuejs.org) (한국어: [https://ko.vuejs.org](https://ko.vuejs.org))
- **Vite 공식 문서**: [https://vite.dev](https://vite.dev)
- **Pinia 공식 문서**: [https://pinia.vuejs.org](https://pinia.vuejs.org)
- **Vue Router 4 공식 문서**: [https://router.vuejs.org](https://router.vuejs.org)
- **Nuxt 3 공식 문서**: [https://nuxt.com](https://nuxt.com)
- **Vitest / Vue Test Utils**: [https://vitest.dev](https://vitest.dev) · [https://test-utils.vuejs.org](https://test-utils.vuejs.org)
- **VueUse (검증된 Composable 모음)**: [https://vueuse.org](https://vueuse.org)

---

[◀ 이전: 18장. 실전 프로젝트 관리 대시보드](ch18-실전프로젝트관리대시보드.md) | [📖 목차](00-목차.md)
