# 7장. 라이프사이클 훅과 Watchers

[◀ 이전: 6장. 슬롯과 Provide/Inject](ch06-슬롯과Provide_Inject.md) | [📖 목차](00-목차.md) | [다음: 8장. Composables 로직 재사용 패턴 ▶](ch08-Composables로직재사용패턴.md)

컴포넌트는 생성되어 DOM에 마운트되고, 상태 변화에 따라 업데이트되며, 화면에서 사라질 때 언마운트됩니다. 이 과정에서 타이머를 등록하거나, DOM 요소에 포커스를 주거나, API 요청을 보내고, 이벤트 리스너를 정리하는 **부수 효과(Side Effects)**를 올바른 시점에 실행해야 합니다.

이번 장에서는 Composition API의 라이프사이클 훅과 `useTemplateRef`(Vue 3.5+), 그리고 반응형 상태 변화를 감지하는 `watch`, `watchEffect`, **`onWatcherCleanup`(Vue 3.5+)**을 실무 패턴 중심으로 살펴봅니다.

---

## 7.1 Vue 3 컴포넌트 라이프사이클

`<script setup>` 안에서 작성되는 코드는 Options API의 `beforeCreate`와 `created` 시점에 즉시 실행됩니다. 따라서 DOM 접근이나 외부 리소스 정리를 위해 다음과 같은 훅을 명시적으로 등록합니다.

```text
  <script setup> 실행 (상태 초기화)
          │
          ▼
   onBeforeMount ──▶ 초기 DOM 마운트 ──▶ onMounted (DOM 접근, 초기 fetch)
                                            │
                          ┌─────────────────┴─────────────────┐
                          ▼                                   ▼
                   onBeforeUpdate                      onBeforeUnmount
                          │                                   │
                     DOM 패치                          리소스 정리 시작
                          │                                   │
                          ▼                                   ▼
                      onUpdated                      onUnmounted (타이머/리스너 해제)
```

### 주요 라이프사이클 훅 정리

| 훅 | 호출 시점 | 주요 활용 사례 |
| --- | --- | --- |
| `onBeforeMount` | DOM이 마운트되기 직전 | 드물게 사용 (초기화 작업은 `<script setup>` 최상위에서 수행) |
| `onMounted` | 컴포넌트와 자식 DOM이 마운트된 직후 | DOM 측정, `<input>` 포커스, 차트 라이브러리 초기화, 이벤트 리스너 등록 |
| `onBeforeUpdate` | 반응형 데이터 변경으로 DOM이 갱신되기 직전 | 변경 전 스크롤 위치 등 기존 DOM 상태 저장 |
| `onUpdated` | DOM 패치가 끝난 직후 | 갱신된 DOM 높이 계산 (**내부에서 상태 변경 주의: 무한 루프 위험**) |
| `onBeforeUnmount` | 컴포넌트가 언마운트되기 직전 | 정리 직전 DOM/인스턴스 참조가 필요할 때 |
| `onUnmounted` | 컴포넌트가 DOM에서 제거된 직후 | `setInterval` 해제, `window.removeEventListener`, WebSocket 종료 |
| `onActivated` / `onDeactivated` | `<KeepAlive>`로 캐시된 컴포넌트가 활성/비활성될 때 | 캐시된 탭 재진입 시 데이터 새로고침 |

> **주의**: 라이프사이클 훅은 반드시 `<script setup>`의 **동기적 실행 컨텍스트** 안에서 등록해야 합니다. `setTimeout`이나 `await` 이후에 호출하면 Vue가 현재 컴포넌트 인스턴스를 찾지 못해 경고가 발생합니다.

---

## 7.2 실전 예제: `useTemplateRef`와 리소스 정리

Vue 3.5에서 새롭게 도입된 **`useTemplateRef<T>('refName')`**는 기존에 변수 이름과 템플릿 `ref` 속성 이름을 억지로 맞춰야 했던 불편함을 없애고, 훨씬 명확한 TypeScript 타입 추론을 제공합니다.

```vue
<!-- WindowSizeTracker.vue -->
<script setup lang="ts">
import { onMounted, onUnmounted, ref, useTemplateRef } from 'vue'

const inputEl = useTemplateRef<HTMLInputElement>('searchInput')
const viewportWidth = ref(window.innerWidth)

function handleResize() {
  viewportWidth.value = window.innerWidth
}

onMounted(() => {
  // DOM이 마운트된 이후에만 안전하게 접근 가능
  inputEl.value?.focus()
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  // 메모리 누수를 막기 위해 반드시 해제
  window.removeEventListener('resize', handleResize)
})
</script>

<template>
  <section class="tracker">
    <input ref="searchInput" type="search" placeholder="자동 포커스됩니다" />
    <p>현재 뷰포트 너비: {{ viewportWidth }}px</p>
  </section>
</template>
```

> **팁**: `onUnmounted`를 잊지 않도록, 이벤트 리스너나 타이머를 등록하는 코드 바로 아래에 해제 코드를 함께 작성하거나 8장에서 배울 컴포저블(`useEventListener`)로 추상화해 두는 것이 가장 안전합니다.

---

## 7.3 `watch`: 명시적 감시

`watch`는 지정한 반응형 소스(source)가 변경될 때만 콜백을 실행합니다. **이전 값(`oldValue`)과 새 값(`newValue`) 모두**에 접근할 수 있으며, 기본적으로 **게으르게(lazy)** 동작해 값이 처음 바뀔 때부터 실행됩니다.

### 다양한 감시 소스 패턴

```ts
import { reactive, ref, watch } from 'vue'

const keyword = ref('')
const user = reactive({
  name: '김민수',
  profile: { city: '서울' },
})

// 1. 단일 ref 감시
watch(keyword, (newVal, oldVal) => {
  console.log(`검색어 변경: ${oldVal} -> ${newVal}`)
})

// 2. reactive 객체의 특정 속성은 반드시 getter 함수로 감시
watch(
  () => user.name,
  (newName) => {
    console.log('이름 변경:', newName)
  },
)

// 3. 여러 소스를 동시에 감시
watch([keyword, () => user.name], ([nextKeyword, nextName]) => {
  console.log('복합 변경:', nextKeyword, nextName)
})
```

### 주요 옵션: `immediate`, `deep`, `once`, `flush`

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `immediate` | `false` | 감시자 등록 즉시 콜백을 한 번 실행 |
| `deep` | `false` | 중첩 객체/배열 내부 속성까지 감지 (Vue 3.5+는 숫자 깊이 지정 가능: `deep: 2`) |
| `once` | `false` | Vue 3.4+: 최초 1회 변경 시에만 콜백 실행 후 자동 중지 |
| `flush` | `'pre'` | 콜백 실행 시점 (`'pre'`: DOM 업데이트 전, `'post'`: DOM 업데이트 후, `'sync'`: 동기 실행) |

```ts
// Vue 3.5+: 중첩 깊이 1단계만 감시하여 성능 최적화
watch(
  () => user,
  (val) => {
    console.log('최상위 속성 변경:', val)
  },
  { deep: 1, immediate: true },
)
```

> **주의**: `deep: true`는 거대한 중첩 객체나 배열을 재귀적으로 순회하므로 성능 비용이 큽니다. 가능한 한 특정 속성을 getter(`() => state.filter.page`)로 좁혀서 감시하세요.

---

## 7.4 `watchEffect`: 자동 의존성 추적

`watchEffect`는 감시 대상을 명시적으로 나열하지 않고, **콜백 내부에서 동기적으로 읽힌 모든 반응형 상태를 자동으로 추적**합니다. 등록 즉시 한 번 실행된다는 점도 `watch`와 다릅니다.

```vue
<script setup lang="ts">
import { ref, watchEffect } from 'vue'

const userId = ref(1)
const userData = ref<{ name: string } | null>(null)
const loading = ref(false)

watchEffect(async () => {
  loading.value = true
  try {
    // userId.value가 await 이전에 동기적으로 읽혔으므로 자동 추적됨
    const res = await fetch(`https://jsonplaceholder.typicode.com/users/${userId.value}`)
    userData.value = await res.json()
  } finally {
    loading.value = false
  }
})
</script>
```

> **주의**: `watchEffect`는 첫 번째 `await` **이전**에 동기적으로 접근한 반응형 속성만 의존성으로 추적합니다. 비동기 작업 뒤에 읽은 `ref`는 추적되지 않으므로 주의하세요.

---

## 7.5 비동기 경쟁 상태(Race Condition)와 `onWatcherCleanup`

검색어를 빠르게 입력하면 이전 API 요청보다 나중에 보낸 요청의 응답이 먼저 도착할 수 있습니다. 이때 뒤늦게 도착한 이전 응답이 최신 검색 결과를 덮어쓰는 버그를 **경쟁 상태(Race Condition)**라고 합니다.

**Vue 3.5+에서 도입된 `onWatcherCleanup`**은 감시자가 다시 실행되거나 컴포넌트가 언마운트될 때 직전 요청을 취소(`AbortController.abort()`)하거나 타이머를 정리하는 가장 깔끔한 방법입니다.

```vue
<!-- UserSearch.vue -->
<script setup lang="ts">
import { onWatcherCleanup, ref, watch } from 'vue'

interface SearchResult {
  id: number
  title: string
}

const query = ref('')
const results = ref<SearchResult[]>([])
const error = ref<string | null>(null)

watch(query, async (nextQuery) => {
  if (!nextQuery.trim()) {
    results.value = []
    return
  }

  const controller = new AbortController()
  // 다음 query 변경 또는 컴포넌트 언마운트 시 직전 요청 즉시 취소
  onWatcherCleanup(() => {
    controller.abort()
  })

  try {
    error.value = null
    const res = await fetch(
      `/api/search?q=${encodeURIComponent(nextQuery)}`,
      { signal: controller.signal },
    )
    if (!res.ok) throw new Error('검색 요청에 실패했습니다.')
    results.value = await res.json()
  } catch (err) {
    if (err instanceof DOMException && err.name === 'AbortError') {
      // 정상적으로 취소된 요청은 에러로 표시하지 않음
      return
    }
    error.value = err instanceof Error ? err.message : '알 수 없는 오류'
  }
})
</script>

<template>
  <input v-model="query" type="search" placeholder="검색어 입력" />
  <p v-if="error" role="alert">{{ error }}</p>
  <ul>
    <li v-for="item in results" :key="item.id">{{ item.title }}</li>
  </ul>
</template>
```

> **팁**: `onWatcherCleanup`은 `await` 이전(동기 구간)에 호출해야 합니다. `watchEffect` 내부에서도 동일하게 사용할 수 있으며, Vue 3.5 미만 버전에서는 콜백의 인자로 전달되는 `onCleanup` 함수를 사용합니다.

---

## 7.6 `computed` vs `watch` vs `watchEffect` 선택 가이드

| 도구 | 사용 목적 | 특징 |
| --- | --- | --- |
| `computed` | 기존 상태에서 **새 값을 파생** | 캐싱됨, 순수 함수여야 함 (API 호출·DOM 수정 금지) |
| `watch` | 특정 값의 **변경 시점에 부수 효과 실행** | 이전/새 값 비교 가능, 기본 lazy, 명시적 소스 지정 |
| `watchEffect` | 여러 상태에 의존하는 **부수 효과를 즉시·자동 추적** | 등록 즉시 실행, 코드 간결, `await` 이전 접근만 추적 |

---

## 요약

- `<script setup>` 내부에서 등록하는 라이프사이클 훅은 반드시 동기적으로 호출해야 하며, `onMounted`에서 등록한 리소스(이벤트, 타이머, 소켓)는 `onUnmounted`에서 해제합니다.
- Vue 3.5의 `useTemplateRef<T>('refName')`으로 DOM 요소를 타입 안전하고 명확하게 참조합니다.
- `computed`는 파생 값 계산에, `watch`는 특정 소스 변화에 대한 부수 효과(이전/새 값 비교)에, `watchEffect`는 여러 의존성을 자동 추적하는 부수 효과에 사용합니다.
- 비동기 요청이 포함된 감시자는 `onWatcherCleanup`과 `AbortController`를 조합해 경쟁 상태(Race Condition)를 방지합니다.

---

## 연습문제

1. **자동 저장 편집기**: 사용자가 `<textarea>`에 내용을 입력한 뒤 800ms 동안 입력이 없으면 `localStorage`에 자동 저장하는 컴포넌트를 `watch` + `onWatcherCleanup`(`clearTimeout`)으로 구현하세요.
2. **키보드 단축키 감지**: `onMounted`와 `onUnmounted`를 사용해 `Escape` 키를 누르면 열려 있는 모달을 닫는 컴포넌트를 작성하세요.
3. **비동기 검색 취소 실습**: `watch`와 `AbortController`, `onWatcherCleanup`을 조합해 입력값이 바뀔 때마다 이전 `fetch` 요청이 중단되는지 브라우저 개발자 도구의 Network 탭에서 확인하세요.
4. **반응형 차트/스크롤 동기화**: `flush: 'post'` 옵션을 활용해 목록에 새 항목이 추가된 직후 스크롤이 컨테이너 맨 아래로 이동하도록 구현하세요.

[◀ 이전: 6장. 슬롯과 Provide/Inject](ch06-슬롯과Provide_Inject.md) | [📖 목차](00-목차.md) | [다음: 8장. Composables 로직 재사용 패턴 ▶](ch08-Composables로직재사용패턴.md)
