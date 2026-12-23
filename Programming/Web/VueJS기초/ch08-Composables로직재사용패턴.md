# 8장. Composables 로직 재사용 패턴

[◀ 이전: 7장. 라이프사이클 훅과 Watchers](ch07-라이프사이클훅과Watchers.md) | [📖 목차](00-목차.md) | [다음: 9장. Vue Router 4와 네비게이션 가드 ▶](ch09-VueRouter4와네비게이션가드.md)

---

애플리케이션 규모가 커지면 여러 컴포넌트에서 동일한 상태 관리 로직과 부수 효과(side effect)가 반복적으로 등장합니다. 예를 들어 마우스 좌표 추적, 디바운스 검색, API 데이터 패칭, `localStorage` 동기화, 윈도우 리사이즈 감지 같은 기능은 어떤 화면에서도 필요합니다. Vue 3에서는 이러한 **상태를 가진(stateful) 로직**을 **Composable(컴포저블)** 함수로 추상화하여 깔끔하게 재사용합니다.

이 장에서는 Mixin의 한계를 극복한 Composables의 설계 원칙, Vue 3.5+와 TypeScript 5.x에서 `MaybeRefOrGetter`와 `toValue()`를 활용한 유연한 API 설계, 그리고 실무에서 바로 쓸 수 있는 재사용 패턴을 단계별로 살펴봅니다.

---

## 8.1 Composable이란 무엇인가?

**Composable**은 Vue의 Composition API(`ref`, `computed`, `watch`, `onMounted` 등)를 내부에서 사용해 **상태와 로직을 캡슐화하고 재사용하는 함수**입니다. 관례적으로 함수 이름을 `use`로 시작합니다(`useCounter`, `useFetch`, `useLocalStorage` 등).

### 유틸리티 함수, Mixin, Composable 비교

| 구분 | 유틸리티 함수 (`utils/`) | Vue 2 Mixin | Composable (`composables/`) |
| --- | --- | --- | --- |
| 상태(반응성) 보유 | 없음(순수 함수) | 있음 | 있음 |
| 라이프사이클 훅 사용 | 불가 | 가능 | 가능 |
| 출처 명확성 | 명확(명시적 import) | 불명확(암묵적 병합) | 명확(명시적 import 및 반환값 구조분해) |
| 이름 충돌 위험 | 없음 | 높음 | 없음(구조분해 시 별칭 부여 가능) |
| TypeScript 추론 | 매우 우수 | 취약 | 매우 우수 |
| 권장 용도 | 날짜 포맷, 금액 계산 등 | 레거시 유지보수 | API 호출, 이벤트 구독, 폼/필터 상태 등 |

> [!TIP]
> 상태나 Vue 라이프사이클이 필요 없는 순수 계산 로직(예: `formatCurrency`, `parseQueryString`)은 Composable이 아닌 일반 유틸리티 함수로 작성하는 것이 더 단순하고 테스트하기도 쉽습니다.

---

## 8.2 Composable 설계의 핵심 원칙

잘 만든 Composable은 호출하는 쪽에서 내부 구현을 몰라도 안전하고 예측 가능하게 사용할 수 있어야 합니다.

### 1. 명명 규칙과 반환 형태

- 파일명과 함수명은 항상 `use` 접두사를 붙입니다(예: `src/composables/useCounter.ts` → `export function useCounter()`).
- 반환값이 여러 개라면 **배열이 아닌 일반 객체에 `ref`들을 담아 반환**합니다. 그래야 호출하는 쪽에서 구조분해 할당을 하더라도 반응성이 깨지지 않습니다.

```ts
// src/composables/useCounter.ts
import { computed, readonly, ref } from 'vue'

export interface UseCounterOptions {
  initial?: number
  min?: number
  max?: number
  step?: number
}

export function useCounter(options: UseCounterOptions = {}) {
  const {
    initial = 0,
    min = -Infinity,
    max = Infinity,
    step = 1,
  } = options

  const count = ref(Math.min(max, Math.max(min, initial)))
  const isMin = computed(() => count.value <= min)
  const isMax = computed(() => count.value >= max)

  function increment() {
    count.value = Math.min(max, count.value + step)
  }

  function decrement() {
    count.value = Math.max(min, count.value - step)
  }

  function reset() {
    count.value = Math.min(max, Math.max(min, initial))
  }

  return {
    count: readonly(count), // 외부에서 임의로 값을 덮어쓰지 못하도록 보호
    isMin,
    isMax,
    increment,
    decrement,
    reset,
  }
}
```

> [!NOTE]
> `readonly(count)`로 감싸서 반환하면 컴포넌트가 `count.value = 999`처럼 상태를 직접 변경하는 것을 방지하고, 반드시 `increment()`, `decrement()`, `reset()` 같은 의도된 액션을 통해서만 상태가 바뀌게 유도할 수 있습니다.

### 2. `MaybeRefOrGetter<T>`와 `toValue()`로 유연한 입력 받기

Vue 3.3+부터 표준으로 제공되는 `MaybeRefOrGetter<T>` 타입과 `toValue()` 유틸리티는 Composable 작성의 핵심 도구입니다. 이를 사용하면 호출자가 **일반 값**, **`ref`**, **getter 함수(`() => ...`)** 중 어떤 형태로 인자를 넘겨도 동일하게 처리할 수 있습니다.

```ts
import { type MaybeRefOrGetter, toValue } from 'vue'

// 아래 세 가지 호출을 모두 허용하는 타입
type Input = MaybeRefOrGetter<string>

// 'hello'           -> toValue(input) === 'hello'
// ref('hello')      -> toValue(input) === 'hello'
// () => props.query -> toValue(input) === props.query
```

`watch(() => toValue(source), ...)` 또는 `watchEffect(() => { const v = toValue(source) ... })`와 함께 사용하면 반응형 의존성을 자동으로 추적합니다.

### 3. 부수 효과는 반드시 정리(Cleanup)하기

`addEventListener`, `setInterval`, `setTimeout`, `ResizeObserver`, `AbortController` 등을 등록했다면 컴포넌트가 언마운트될 때 반드시 해제해야 합니다. `onUnmounted`를 쓰거나, Vue 3.5+에서 `watch`/`watchEffect`의 `onCleanup` 콜백을 활용합니다.

---

## 8.3 실전 Composable 예제

### 예제 1: `useEventListener`와 `useMouse`

낮은 수준의 범용 Composable(`useEventListener`)을 만든 뒤, 이를 조합해 도메인 특화 Composable(`useMouse`)을 만드는 것은 가장 이상적인 재사용 패턴입니다.

```ts
// src/composables/useEventListener.ts
import { type MaybeRefOrGetter, toValue, watchEffect } from 'vue'

type EventTargetLike = Window | Document | HTMLElement | null | undefined

export function useEventListener<K extends keyof WindowEventMap>(
  target: MaybeRefOrGetter<EventTargetLike>,
  event: K,
  handler: (e: WindowEventMap[K]) => void,
  options?: AddEventListenerOptions,
): void {
  watchEffect((onCleanup) => {
    const el = toValue(target)
    if (!el) return

    el.addEventListener(event, handler as EventListener, options)
    onCleanup(() => {
      el.removeEventListener(event, handler as EventListener, options)
    })
  })
}
```

이제 `useMouse`는 `useEventListener` 덕분에 15줄 내외로 간결해집니다.

```ts
// src/composables/useMouse.ts
import { ref } from 'vue'
import { useEventListener } from './useEventListener'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  useEventListener(
    () => (typeof window !== 'undefined' ? window : null),
    'pointermove',
    (event) => {
      x.value = event.clientX
      y.value = event.clientY
    },
    { passive: true },
  )

  return { x, y }
}
```

> [!IMPORTANT]
> `typeof window !== 'undefined'` 체크를 넣어 두면 Nuxt 3 같은 SSR(서버 사이드 렌더링) 환경에서도 `ReferenceError: window is not defined` 없이 안전하게 동작합니다.

### 예제 2: `useDebouncedRef`

검색 입력창처럼 사용자의 연속 입력마다 API를 호출하면 불필요한 트래픽이 발생합니다. 입력 `ref`나 getter를 받아 지정한 지연 시간 뒤에 반영되는 읽기 전용 `ref`를 반환하는 `useDebouncedRef`를 작성해 봅시다.

```ts
// src/composables/useDebouncedRef.ts
import { type MaybeRefOrGetter, type Ref, readonly, ref, toValue, watch } from 'vue'

export function useDebouncedRef<T>(
  source: MaybeRefOrGetter<T>,
  delayMs = 300,
): Readonly<Ref<T>> {
  const debounced = ref(toValue(source)) as Ref<T>

  watch(
    () => toValue(source),
    (newValue, _oldValue, onCleanup) => {
      const timer = setTimeout(() => {
        debounced.value = newValue
      }, delayMs)

      // 값이 다시 바뀌거나 컴포넌트가 언마운트되면 이전 타이머를 즉시 취소
      onCleanup(() => {
        clearTimeout(timer)
      })
    },
  )

  return readonly(debounced)
}
```

`onCleanup`을 사용하면 컴포넌트 언마운트 시점에 남아 있는 타이머도 함께 취소되므로 메모리 누수와 의도치 않은 상태 업데이트를 방지할 수 있습니다.

### 예제 3: 제네릭 `useFetch<T>` (AbortController 포함)

실무에서 가장 자주 작성하는 Composable 중 하나가 데이터 패칭 래퍼입니다. 아래 예제는 요청 URL이 변경될 때마다 이전 요청을 `AbortController`로 취소해 경쟁 상태(race condition)를 방지합니다.

```ts
// src/composables/useFetch.ts
import { type MaybeRefOrGetter, ref, shallowRef, toValue, watchEffect } from 'vue'

export interface UseFetchOptions extends RequestInit {
  immediate?: boolean
}

export function useFetch<T>(
  url: MaybeRefOrGetter<string | null>,
  options: UseFetchOptions = {},
) {
  const { immediate = true, ...fetchOptions } = options

  // 큰 배열/객체 응답의 불필요한 깊은 프록시 생성을 피하기 위해 shallowRef 사용
  const data = shallowRef<T | null>(null)
  const error = shallowRef<Error | null>(null)
  const isLoading = ref(false)
  const status = ref<number | null>(null)

  let activeController: AbortController | null = null

  async function execute() {
    const resolvedUrl = toValue(url)
    if (!resolvedUrl) {
      data.value = null
      status.value = null
      error.value = null
      return
    }

    activeController?.abort()
    const controller = new AbortController()
    activeController = controller

    isLoading.value = true
    error.value = null

    try {
      const response = await fetch(resolvedUrl, {
        ...fetchOptions,
        signal: controller.signal,
      })
      status.value = response.status

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`)
      }

      data.value = (await response.json()) as T
    } catch (err) {
      if (err instanceof DOMException && err.name === 'AbortError') {
        return
      }
      error.value = err instanceof Error ? err : new Error(String(err))
      data.value = null
    } finally {
      if (activeController === controller) {
        isLoading.value = false
      }
    }
  }

  if (immediate) {
    watchEffect((onCleanup) => {
      // 반응형 url 의존성을 동기적으로 먼저 수집
      void toValue(url)
      void execute()
      onCleanup(() => {
        activeController?.abort()
      })
    })
  }

  return {
    data,
    error,
    isLoading,
    status,
    execute,
  }
}
```

> [!TIP]
> API 응답 데이터처럼 통째로 교체되는 객체는 `ref()` 대신 `shallowRef()`를 사용하면 깊은 반응성 추적 비용을 아껴 성능을 크게 개선할 수 있습니다. (단, 캐싱·재검증·무한 스크롤 등 본격적인 서버 상태 관리가 필요하다면 11장의 TanStack Query를 사용하세요.)

### 예제 4: `useLocalStorage<T>`

브라우저 `localStorage`와 양방향으로 동기화되며, 다른 탭에서의 변경(`storage` 이벤트)까지 감지하는 Composable입니다.

```ts
// src/composables/useLocalStorage.ts
import { ref, watch, type Ref } from 'vue'
import { useEventListener } from './useEventListener'

export interface UseLocalStorageOptions<T> {
  serializer?: {
    read: (raw: string) => T
    write: (value: T) => string
  }
}

export function useLocalStorage<T>(
  key: string,
  defaultValue: T,
  options: UseLocalStorageOptions<T> = {},
): Ref<T> {
  const read = options.serializer?.read ?? ((raw: string) => JSON.parse(raw) as T)
  const write = options.serializer?.write ?? ((val: T) => JSON.stringify(val))

  function loadInitial(): T {
    if (typeof window === 'undefined') return defaultValue
    try {
      const raw = window.localStorage.getItem(key)
      return raw !== null ? read(raw) : defaultValue
    } catch {
      return defaultValue
    }
  }

  const state = ref(loadInitial()) as Ref<T>

  watch(
    state,
    (newValue) => {
      if (typeof window === 'undefined') return
      try {
        if (newValue === null || newValue === undefined) {
          window.localStorage.removeItem(key)
        } else {
          window.localStorage.setItem(key, write(newValue))
        }
      } catch (err) {
        console.warn(`[useLocalStorage] "${key}" 저장 실패:`, err)
      }
    },
    { deep: true },
  )

  useEventListener(
    () => (typeof window !== 'undefined' ? window : null),
    'storage',
    (event) => {
      if (event.key !== key) return
      try {
        state.value = event.newValue !== null ? read(event.newValue) : defaultValue
      } catch {
        state.value = defaultValue
      }
    },
  )

  return state
}
```

---

## 8.4 Composable 조합(Composition) 패턴

작고 단일 책임을 가진 Composable들은 마치 레고 블록처럼 조합해 더 풍부한 도메인 로직을 구성할 수 있습니다. 아래 예제는 `useDebouncedRef`와 `useFetch`를 조합해 사용자 검색 Composable을 만듭니다.

```ts
// src/composables/useUserSearch.ts
import { computed, ref } from 'vue'
import { useDebouncedRef } from './useDebouncedRef'
import { useFetch } from './useFetch'

export interface UserSummary {
  id: number
  name: string
  email: string
}

export function useUserSearch() {
  const query = ref('')
  const debouncedQuery = useDebouncedRef(query, 250)

  const searchUrl = computed(() => {
    const trimmed = debouncedQuery.value.trim()
    if (trimmed.length < 2) return null
    return `/api/users?q=${encodeURIComponent(trimmed)}`
  })

  const { data: users, isLoading, error } = useFetch<UserSummary[]>(searchUrl)

  return {
    query,
    users,
    isLoading,
    error,
  }
}
```

컴포넌트(`<script setup lang="ts">`)에서는 단 한 줄로 호출해 템플릿에 바인딩하기만 하면 됩니다.

```vue
<script setup lang="ts">
import { useUserSearch } from '@/composables/useUserSearch'

const { query, users, isLoading, error } = useUserSearch()
</script>

<template>
  <section class="search-panel">
    <input
      v-model="query"
      type="search"
      placeholder="이름 또는 이메일 검색 (2자 이상)"
    />

    <p v-if="isLoading">검색 중...</p>
    <p v-else-if="error" role="alert">오류 발생: {{ error.message }}</p>
    <ul v-else-if="users?.length">
      <li v-for="user in users" :key="user.id">
        <strong>{{ user.name }}</strong> ({{ user.email }})
      </li>
    </ul>
    <p v-else-if="query.trim().length >= 2">검색 결과가 없습니다.</p>
  </section>
</template>
```

---

## 8.5 자주 발생하는 실수와 안티패턴

| 실수 / 안티패턴 | 문제점 | 해결 방법 |
| --- | --- | --- |
| `reactive` 객체를 그대로 반환 | 호출자가 구조분해 할당(`const { x } = usePos()`) 시 반응성이 끊김 | 개별 `ref`를 담은 일반 객체로 반환하거나 `toRefs()` 적용 |
| `await` 이후에 라이프사이클 훅 호출 | `setup()` 컨텍스트를 잃어 `onMounted`/`onUnmounted`가 동작하지 않음 | 모든 훅·Composable 호출은 `setup()` 최상단 동기 구간에서 수행 |
| `ref` 값만 고정으로 받음 | `props.id` 같은 반응형 소스를 넘길 때 갱신되지 않음 | `MaybeRefOrGetter<T>` + `toValue()`로 입력을 정규화 |
| 이벤트/타이머 정리 누락 | 라우트 이동 반복 시 메모리 누수 및 중복 실행 발생 | `onUnmounted` 또는 `watchEffect`의 `onCleanup` 콜백으로 해제 |
| 무조건 Composable로 전역 상태 공유 | 모듈 스코프 `ref`는 SSR에서 요청 간 상태 오염 위험 | 전역 상태는 10장의 Pinia 스토어로 관리 |

> [!WARNING]
> **Composable과 비동기 `<script setup>`**: `await` 문 아래에서 `useEventListener`나 `onMounted`를 호출하면 Vue가 현재 활성 컴포넌트 인스턴스를 찾지 못해 경고와 함께 훅이 무시됩니다. 항상 모든 Composable 호출을 첫 번째 `await` 이전에 배치하세요.

---

## 8.6 요약

- **Composable**은 Composition API로 상태와 부수 효과를 캡슐화하는 `use*` 함수로, Mixin의 암묵적 병합과 이름 충돌 문제를 완전히 해결합니다.
- 반환값은 **`ref`들을 담은 일반 객체**로 구성하고, 외부 변경을 막아야 하는 상태는 `readonly()`로 보호합니다.
- 입력 인자는 **`MaybeRefOrGetter<T>`와 `toValue()`**를 조합하면 일반 값, `ref`, getter 함수 모두를 유연하게 지원할 수 있습니다.
- `onCleanup`과 `AbortController`를 활용해 타이머, 이벤트 리스너, 진행 중인 네트워크 요청을 깔끔하게 정리합니다.
- 작은 범용 Composable(`useEventListener`, `useDebouncedRef`, `useFetch`)을 조합해 읽기 쉬운 도메인 Composable(`useUserSearch`)을 구축합니다.

---

## 연습문제

1. **기본**: 현재 브라우저 창이 다크 모드(`prefers-color-scheme: dark`)인지 실시간으로 감지해 `isDark: Readonly<Ref<boolean>>`을 반환하는 `usePreferredDark()` Composable을 작성해 보세요. `matchMedia`의 `change` 이벤트 리스너를 반드시 정리해야 합니다.
2. **응용**: `useFetch`에 지정한 횟수(`retries`)만큼 지수 백오프(exponential backoff)로 재시도하는 옵션을 추가해 보세요. 단, `AbortError`로 취소된 요청은 재시도하지 않도록 처리하세요.
3. **조합**: `useLocalStorage`와 `useCounter`를 조합하거나 확장해, 새로고침 후에도 카운터 값이 유지되는 `usePersistedCounter(storageKey, options)`를 구현해 보세요.
4. **리팩터링**: 기존 프로젝트에서 `watch` + `setTimeout` + `removeEventListener`가 컴포넌트 안에 직접 작성되어 있는 코드를 찾아 `useDebouncedRef`와 `useEventListener`로 분리한 뒤, 컴포넌트 코드가 얼마나 단순해졌는지 비교해 보세요.

---

[◀ 이전: 7장. 라이프사이클 훅과 Watchers](ch07-라이프사이클훅과Watchers.md) | [📖 목차](00-목차.md) | [다음: 9장. Vue Router 4와 네비게이션 가드 ▶](ch09-VueRouter4와네비게이션가드.md)
