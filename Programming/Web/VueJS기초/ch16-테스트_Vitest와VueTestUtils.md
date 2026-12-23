# 16장. 테스트: Vitest와 Vue Test Utils

[◀ 이전: 15장. 성능 최적화와 가상 스크롤](ch15-성능최적화와가상스크롤.md) | [📖 목차](00-목차.md) | [다음: 17장. Nuxt 3 입문과 빌드/배포 ▶](ch17-Nuxt3입문과빌드_배포.md)

프론트엔드 애플리케이션이 커질수록 리팩토링이나 기능 추가 시 기존 기능이 깨지지 않는다는 확신을 주는 **자동화 테스트**의 중요성이 커집니다. Vue 3 + Vite 생태계에서는 **Vitest**가 사실상의 표준 테스트 러너로 자리 잡았으며, 컴포넌트 단위 테스트에는 **Vue Test Utils(VTU)**, 네트워크 요청 모킹에는 **MSW(Mock Service Worker)**를 조합하는 패턴이 널리 사용됩니다.

이 장에서는 테스트 피라미드 관점에서 Vue 3 애플리케이션의 테스트 전략을 설계하고, Vitest 환경 설정부터 Composable, 컴포넌트, Pinia 스토어, MSW 기반 비동기 API 연동 테스트까지 실전 수준으로 다룹니다.

---

## 16.1 Vue 테스트 전략과 테스트 피라미드

프론트엔드 테스트는 일반적으로 실행 속도와 검증 범위에 따라 세 계층으로 나눕니다.

```mermaid
flowchart TD
    E2E["E2E 테스트 (Playwright) - 느림, 실제 브라우저, 핵심 사용자 시나리오"]
    INT["통합/컴포넌트 테스트 (Vitest + VTU + MSW) - 보통, DOM·스토어·API 조합"]
    UNIT["단위 테스트 (Vitest) - 매우 빠름, 순수 함수·Composable·유틸리티"]
    E2E --> INT --> UNIT
```

| 테스트 계층 | 주요 도구 | 검증 대상 | 권장 비중 |
| :--- | :--- | :--- | :--- |
| 단위 테스트 | Vitest | 포맷터, 검증 로직, 순수 유틸리티, Composable | 50~60% |
| 컴포넌트/통합 테스트 | Vitest + Vue Test Utils + MSW | UI 렌더링, 사용자 이벤트, Props/Emits, Pinia, API 연동 | 30~40% |
| E2E 테스트 | Playwright / Cypress | 로그인, 결제, 핵심 업무 플로우 | 5~10% |

> [!TIP]
> **구현 세부사항이 아닌 사용자 관점으로 테스트하세요.** 내부 `ref` 변수명이나 private 함수를 직접 검사하기보다, "버튼을 클릭했을 때 화면에 에러 문구가 보이는가?", "특정 이벤트가 올바른 페이로드와 함께 emit 되는가?"를 검증하면 리팩토링에 강한 테스트가 됩니다.

---

## 16.2 Vitest와 Vue Test Utils 환경 구축

### 16.2.1 패키지 설치

Vue 3 + TypeScript 프로젝트에 테스트 관련 의존성을 설치합니다.

```bash
npm install -D vitest @vue/test-utils jsdom @testing-library/jest-dom msw
```

- `vitest`: Vite 네이티브 테스트 러너 (HMR 기반 watch 모드, TypeScript/ESM 기본 지원)
- `@vue/test-utils`: Vue 3 공식 컴포넌트 마운트 및 상호작용 유틸리티
- `jsdom`: Node.js 환경에서 브라우저 DOM API를 에뮬레이션 (더 빠른 대안으로 `happy-dom`도 많이 사용)
- `@testing-library/jest-dom`: `toBeVisible()`, `toBeDisabled()`, `toHaveTextContent()` 같은 가독성 좋은 DOM 매처 제공
- `msw`: 네트워크 계층에서 HTTP 요청을 가로채 모의 응답을 반환하는 라이브러리

### 16.2.2 `vitest.config.ts` 및 설정 파일

`vite.config.ts`와 병합하거나 별도의 `vitest.config.ts`를 생성할 수 있습니다.

```typescript
// vitest.config.ts
import { mergeConfig, defineConfig } from 'vitest/config'
import viteConfig from './vite.config'

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: {
      environment: 'jsdom',
      globals: true,
      setupFiles: ['./src/test/setup.ts'],
      include: ['src/**/*.{test,spec}.{ts,tsx}'],
      coverage: {
        provider: 'v8',
        reporter: ['text', 'html'],
        exclude: ['src/main.ts', 'src/test/**', '**/*.d.ts'],
      },
    },
  }),
)
```

`src/test/setup.ts`에서는 DOM 매처를 확장하고 MSW 서버 라이프사이클을 연결합니다.

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom/vitest'
import { afterAll, afterEach, beforeAll } from 'vitest'
import { server } from './msw/server'

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

> [!WARNING]
> `onUnhandledRequest: 'error'` 옵션을 켜두면 테스트 중 모킹되지 않은 실제 외부 API 호출이 발생했을 때 즉시 테스트가 실패합니다. 의도치 않은 네트워크 의존성을 조기에 차단하는 좋은 습관입니다.

`tsconfig.json`에도 Vitest 전역 타입을 추가합니다.

```json
{
  "compilerOptions": {
    "types": ["vitest/globals", "@testing-library/jest-dom"]
  }
}
```

`package.json` 스크립트는 다음과 같이 구성합니다.

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

---

## 16.3 단위 테스트와 Composable 테스트

순수 유틸리티 함수부터 반응형 상태를 다루는 Composable까지 Vitest로 간결하게 검증할 수 있습니다.

### 16.3.1 테스트 대상 Composable

```typescript
// src/composables/useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initial = 0, options?: { min?: number; max?: number }) {
  const count = ref(initial)
  const isAtMax = computed(() => options?.max !== undefined && count.value >= options.max)
  const isAtMin = computed(() => options?.min !== undefined && count.value <= options.min)

  function increment() {
    if (!isAtMax.value) count.value += 1
  }

  function decrement() {
    if (!isAtMin.value) count.value -= 1
  }

  function reset() {
    count.value = initial
  }

  return { count, isAtMax, isAtMin, increment, decrement, reset }
}
```

### 16.3.2 Composable 단위 테스트 작성

`ref`, `computed`, 일반 메서드로만 구성된 Composable은 컴포넌트 없이 직접 호출해 테스트할 수 있습니다.

```typescript
// src/composables/__tests__/useCounter.spec.ts
import { describe, it, expect } from 'vitest'
import { useCounter } from '../useCounter'

describe('useCounter', () => {
  it('초기값을 설정하고 증감·초기화가 동작한다', () => {
    const { count, increment, decrement, reset } = useCounter(5)

    expect(count.value).toBe(5)
    increment()
    expect(count.value).toBe(6)
    decrement()
    decrement()
    expect(count.value).toBe(4)
    reset()
    expect(count.value).toBe(5)
  })

  it('min/max 경계값을 넘지 않는다', () => {
    const { count, isAtMax, isAtMin, increment, decrement } = useCounter(1, {
      min: 0,
      max: 2,
    })

    increment()
    expect(count.value).toBe(2)
    expect(isAtMax.value).toBe(true)
    increment()
    expect(count.value).toBe(2)

    decrement()
    decrement()
    expect(count.value).toBe(0)
    expect(isAtMin.value).toBe(true)
    decrement()
    expect(count.value).toBe(0)
  })
})
```

> [!NOTE]
> 만약 Composable 내부에서 `onMounted`, `onUnmounted`, `inject` 등 **컴포넌트 라이프사이클이나 DI**를 사용한다면, `defineComponent`로 감싼 작은 래퍼 컴포넌트를 `mount()`하거나 테스트 헬퍼(`withSetup`)로 실행해야 경고가 발생하지 않습니다.

---

## 16.4 Vue Test Utils로 컴포넌트 테스트하기

Vue Test Utils는 `mount`와 `shallowMount` 두 가지 마운트 함수를 제공합니다.

| 구분 | `mount` | `shallowMount` |
| :--- | :--- | :--- |
| 자식 컴포넌트 렌더링 | 실제 자식 컴포넌트까지 렌더링 | 자식 컴포넌트를 stub으로 대체 |
| 장점 | 실제 사용자 경험과 가까운 통합 검증 | 테스트 격리가 쉬움 |
| 권장 용도 | 대부분의 실무 컴포넌트 테스트 (기본 권장) | 매우 무거운 트리나 특정 단위 격리 시 |

### 16.4.1 Props, Emits, 사용자 이벤트 테스트

다음 `TaskItem.vue` 컴포넌트를 테스트해 보겠습니다.

```vue
<!-- src/components/TaskItem.vue -->
<script setup lang="ts">
export interface Task {
  id: string
  title: string
  done: boolean
}

const props = defineProps<{
  task: Task
}>()

const emit = defineEmits<{
  toggle: [id: string]
  remove: [id: string]
}>()
</script>

<template>
  <li class="task-item" :class="{ 'is-done': props.task.done }">
    <label>
      <input
        type="checkbox"
        :checked="props.task.done"
        @change="emit('toggle', props.task.id)"
      />
      <span>{{ props.task.title }}</span>
    </label>
    <button type="button" aria-label="작업 삭제" @click="emit('remove', props.task.id)">
      삭제
    </button>
  </li>
</template>
```

테스트 코드에서는 `mount`, `find`, `trigger`, `emitted()`를 활용합니다.

```typescript
// src/components/__tests__/TaskItem.spec.ts
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import TaskItem from '../TaskItem.vue'

describe('TaskItem', () => {
  const sampleTask = { id: 't-1', title: '테스트 코드 작성', done: false }

  it('작업 제목과 체크 상태를 올바르게 렌더링한다', () => {
    const wrapper = mount(TaskItem, {
      props: { task: sampleTask },
    })

    expect(wrapper.text()).toContain('테스트 코드 작성')
    const checkbox = wrapper.get('input[type="checkbox"]')
    expect((checkbox.element as HTMLInputElement).checked).toBe(false)
    expect(wrapper.classes()).not.toContain('is-done')
  })

  it('체크박스를 변경하면 toggle 이벤트를 id와 함께 emit 한다', async () => {
    const wrapper = mount(TaskItem, {
      props: { task: sampleTask },
    })

    await wrapper.get('input[type="checkbox"]').setValue(true)

    expect(wrapper.emitted('toggle')).toHaveLength(1)
    expect(wrapper.emitted('toggle')?.[0]).toEqual(['t-1'])
  })

  it('삭제 버튼을 클릭하면 remove 이벤트를 id와 함께 emit 한다', async () => {
    const wrapper = mount(TaskItem, {
      props: { task: sampleTask },
    })

    await wrapper.get('button[aria-label="작업 삭제"]').trigger('click')

    expect(wrapper.emitted('remove')).toEqual([['t-1']])
  })

  it('완료 상태일 때 is-done 클래스를 적용한다', async () => {
    const wrapper = mount(TaskItem, {
      props: { task: sampleTask },
    })

    await wrapper.setProps({ task: { ...sampleTask, done: true } })
    expect(wrapper.classes()).toContain('is-done')
  })
})
```

### 16.4.2 실행 결과 예시

```bash
npm run test:run
```

```text
 RUN  v3.1.2 /workspace/vue-app

 ✓ src/composables/__tests__/useCounter.spec.ts (2 tests) 4ms
 ✓ src/components/__tests__/TaskItem.spec.ts (4 tests) 28ms

 Test Files  2 passed (2)
      Tests  6 passed (6)
   Start at  10:15:22
   Duration  1.18s
```

---

## 16.5 Pinia 스토어와 Vue Router 연동 테스트

실제 컴포넌트는 대부분 Pinia 스토어나 Vue Router에 의존합니다. `global.plugins` 옵션을 사용해 테스트마다 독립적인 인스턴스를 주입합니다.

```typescript
// src/stores/__tests__/taskStore.spec.ts
import { beforeEach, describe, expect, it } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useTaskStore } from '../taskStore'

describe('useTaskStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('작업을 추가하고 완료 상태를 토글한다', () => {
    const store = useTaskStore()
    store.addTask('문서 검토')

    expect(store.tasks).toHaveLength(1)
    expect(store.completedCount).toBe(0)

    store.toggleTask(store.tasks[0].id)
    expect(store.completedCount).toBe(1)
  })
})
```

컴포넌트에서 `@pinia/testing`의 `createTestingPinia()`를 사용하면 액션 스파이(spy)와 초기 상태 주입을 매우 쉽게 할 수 있습니다.

```typescript
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import { vi } from 'vitest'
import TaskSummary from '../TaskSummary.vue'
import { useTaskStore } from '@/stores/taskStore'

it('스토어의 작업 개수를 표시한다', () => {
  const wrapper = mount(TaskSummary, {
    global: {
      plugins: [
        createTestingPinia({
          createSpy: vi.fn,
          initialState: {
            task: {
              tasks: [
                { id: '1', title: 'A', done: true },
                { id: '2', title: 'B', done: false },
              ],
            },
          },
        }),
      ],
    },
  })

  const store = useTaskStore()
  expect(wrapper.text()).toContain('1 / 2 완료')
  expect(store.toggleTask).not.toHaveBeenCalled()
})
```

---

## 16.6 MSW(Mock Service Worker)로 비동기 API 테스트

`vi.mock('axios')`처럼 HTTP 클라이언트 자체를 모킹하면 요청 URL, 헤더, 직렬화 로직을 놓치기 쉽습니다. **MSW**는 실제 `fetch` 또는 `axios` 요청을 네트워크 계층에서 가로채기 때문에 프로덕션 코드 변경 없이 현실적인 테스트가 가능합니다.

### 16.6.1 핸들러와 서버 정의

```typescript
// src/test/msw/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  http.get('/api/tasks', () => {
    return HttpResponse.json([
      { id: '1', title: 'API 설계', done: true },
      { id: '2', title: 'MSW 테스트 작성', done: false },
    ])
  }),
]
```

```typescript
// src/test/msw/server.ts
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)
```

### 16.6.2 정상·에러 응답 시나리오 검증

`flushPromises()`를 사용하면 컴포넌트 내부의 비동기 `fetch` 요청과 DOM 업데이트가 모두 끝날 때까지 기다릴 수 있습니다.

```typescript
// src/components/__tests__/TaskBoard.spec.ts
import { describe, expect, it } from 'vitest'
import { flushPromises, mount } from '@vue/test-utils'
import { http, HttpResponse } from 'msw'
import { server } from '@/test/msw/server'
import TaskBoard from '../TaskBoard.vue'

describe('TaskBoard', () => {
  it('API에서 작업 목록을 불러와 렌더링한다', async () => {
    const wrapper = mount(TaskBoard)
    expect(wrapper.text()).toContain('불러오는 중')

    await flushPromises()

    expect(wrapper.text()).toContain('API 설계')
    expect(wrapper.text()).toContain('MSW 테스트 작성')
  })

  it('서버 오류(500) 시 에러 메시지를 표시한다', async () => {
    server.use(
      http.get('/api/tasks', () =>
        HttpResponse.json({ message: '서버 오류' }, { status: 500 }),
      ),
    )

    const wrapper = mount(TaskBoard)
    await flushPromises()

    expect(wrapper.get('[role="alert"]').text()).toContain('목록을 불러오지 못했습니다')
  })
})
```

---

## 16.7 자주 하는 실수와 모범 사례

| 자주 하는 실수 | 권장 해결책 |
| :--- | :--- |
| `trigger()`나 `setProps()` 앞에 `await`를 빠뜨림 | DOM 업데이트는 비동기이므로 항상 `await`로 대기 |
| 테스트 간 Pinia/MSW 상태가 오염됨 | `beforeEach`에서 `createPinia()` 재생성, `afterEach`에서 `server.resetHandlers()` 호출 |
| 내부 구현(`wrapper.vm.count`)에 강하게 결합 | 화면 텍스트, ARIA 역할, emit 이벤트 등 외부 동작 기준으로 단언 |
| 스냅샷 테스트 남발 | 작은 UI 변경에도 대량으로 깨지므로 핵심 마크업 구조나 에러 직렬화 등 제한적 사용 |

---

## 요약

- Vue 3 프로젝트의 표준 테스트 조합은 **Vitest + Vue Test Utils + MSW**입니다.
- 순수 로직과 Composable은 단위 테스트로 빠르게 검증하고, 컴포넌트는 `mount()`와 사용자 이벤트(`trigger`, `setValue`), `emitted()`로 외부 계약을 검증합니다.
- Pinia 컴포넌트 테스트에는 `createTestingPinia()`를 사용해 테스트 격리와 액션 스파잉을 간편하게 처리합니다.
- MSW는 실제 HTTP 호출을 가로채 정상·지연·오류 응답 시나리오를 현실적으로 테스트할 수 있게 해줍니다.

## 연습문제

1. `useDebounce(source: Ref<string>, delay: number)` Composable을 작성하고, Vitest의 `vi.useFakeTimers()`와 `vi.advanceTimersByTime()`을 사용해 디바운스 동작을 테스트하세요.
2. `SearchInput.vue` 컴포넌트(검색어 입력, Clear 버튼, Enter 시 `search` 이벤트 emit)를 구현하고, `TaskItem.spec.ts`와 유사하게 모든 사용자 상호작용을 검증하는 테스트를 작성하세요.
3. MSW 핸들러를 추가해 작업 생성(`POST /api/tasks`) 성공 시 목록이 갱신되고, `400 Bad Request` 응답 시 입력 검증 오류가 표시되는 통합 테스트를 작성하세요.
4. `vitest --coverage` 리포트를 실행하고, 분기 커버리지가 누락된 엣지 케이스를 최소 2개 이상 보완하세요.

---

[◀ 이전: 15장. 성능 최적화와 가상 스크롤](ch15-성능최적화와가상스크롤.md) | [📖 목차](00-목차.md) | [다음: 17장. Nuxt 3 입문과 빌드/배포 ▶](ch17-Nuxt3입문과빌드_배포.md)
