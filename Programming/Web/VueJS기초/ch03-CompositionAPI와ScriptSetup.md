# 3장. Composition API와 `<script setup>`

[◀ 이전: 2장. 템플릿 문법과 반응성 시스템](ch02-템플릿문법과반응성시스템.md) | [📖 목차](00-목차.md) | [다음: 4장. 조건부·리스트 렌더링과 폼 바인딩 ▶](ch04-조건부_리스트렌더링과폼바인딩.md)

---

## 3.1 Options API에서 Composition API로

Vue 2 시절의 기본 문법인 **Options API**는 `data`, `computed`, `methods`, `watch`, `mounted`처럼 **옵션(종류)**별로 코드를 나눕니다. 컴포넌트가 작을 때는 직관적이지만, 하나의 컴포넌트에 검색·정렬·페이지네이션·모달 로직이 함께 들어가면 관련 코드가 파일 위아래로 흩어져 읽기와 재사용이 어려워집니다.

**Composition API**는 `ref`, `computed`, `watch` 같은 함수를 직접 조합해 **기능(관심사)**별로 코드를 가까이 묶어 둘 수 있게 합니다.

| 비교 항목 | Options API | Composition API (`<script setup lang="ts">`) |
|---|---|---|
| 코드 구성 기준 | 옵션 종류별 (`data`, `methods` 등) | 기능·관심사별 묶음 |
| 로직 재사용 | Mixins (네임스페이스 충돌·출처 불명확) | Composables 함수 (`useXxx()`) |
| TypeScript 추론 | `this` 타입 추론이 복잡함 | 일반 변수/함수 그대로 완벽한 타입 추론 |
| 번들 크기·성능 | 런타임 옵션 병합 비용 존재 | 컴파일 시점 최적화·더 작은 번들 |
| Vue 3 권장 여부 | 유지보수/호환 목적 | **신규 프로젝트 표준 권장** |

아래는 같은 컴포넌트를 두 스타일로 작성한 비교 예시입니다.

```vue
<!-- Options API 방식 (참고용) -->
<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  data() {
    return { count: 0 }
  },
  computed: {
    doubled(): number {
      return this.count * 2
    },
  },
  methods: {
    increment() {
      this.count += 1
    },
  },
})
</script>
```

```vue
<!-- Composition API + <script setup lang="ts"> 방식 (권장) -->
<script setup lang="ts">
import { ref, computed } from 'vue'

const count = ref(0)
const doubled = computed(() => count.value * 2)

function increment() {
  count.value += 1
}
</script>
```

---

## 3.2 `<script setup>`의 컴파일 매크로

`<script setup>`은 일반 `setup()` 함수보다 보일러플레이트를 대폭 줄여 주는 **컴파일 타임 문법**입니다. 내부의 코드는 컴포넌트 인스턴스가 생성될 때마다 실행되며, 최상위 선언(변수, 함수, import한 컴포넌트)은 별도의 `return`이나 `components` 등록 없이 템플릿에서 바로 사용할 수 있습니다.

`<script setup>` 내부에서는 import 없이 바로 쓸 수 있는 **컴파일 매크로**가 제공됩니다.

| 매크로 | 용도 | 비고 |
|---|---|---|
| `defineProps<T>()` | 타입 안전한 Props 선언 | Vue 3.5+ 반응형 구조 분해 정식 지원 |
| `defineEmits<T>()` | 타입 안전한 Emits 이벤트 선언 | 튜플 문법으로 간결하게 작성 가능 |
| `defineModel<T>()` | 부모-자식 양방향 `v-model` 간편 바인딩 | Vue 3.4+ 정식 지원 |
| `defineExpose()` | 부모의 템플릿 ref에 노출할 메서드/속성 지정 | 기본값은 외부 비공개(Closed) |
| `defineOptions()` | 컴포넌트 `name`, `inheritAttrs` 등 옵션 지정 | `<script>` 블록 중복 없이 설정 |
| `defineSlots<T>()` | 슬롯 이름과 props 타입 지정 | 엄격한 슬롯 타입 검사 |

```vue
<!-- src/components/UserBadge.vue -->
<script setup lang="ts">
interface UserBadgeProps {
  name: string
  role?: 'admin' | 'member'
}

// Vue 3.5+ 반응형 구조 분해 (기본값 지정 가능)
const { name, role = 'member' } = defineProps<UserBadgeProps>()

const emit = defineEmits<{
  select: [name: string]
}>()

defineOptions({
  name: 'UserBadge',
})
</script>

<template>
  <button type="button" class="badge" @click="emit('select', name)">
    <span>{{ name }}</span>
    <small>({{ role }})</small>
  </button>
</template>
```

> **주의**: `defineProps`, `defineEmits` 같은 컴파일 매크로는 반드시 `<script setup>`의 **최상위 스코프**에서만 호출해야 합니다. `if`문이나 함수 내부에서 호출하면 컴파일 에러가 발생합니다. 또한 Vue 3.5 미만에서는 `defineProps` 구조 분해 시 반응성이 사라지므로, 프로젝트 버전을 먼저 확인하세요.

---

## 3.3 반응성 유틸리티: `toRefs`, `toRef`, `toValue`, `unref`, `isRef`

Composition API로 로직을 함수로 분리하다 보면 **"이 값이 `ref`인지 일반 값인지"**, **"구조 분해해도 반응성이 유지되는지"**가 중요해집니다. 이때 유용한 유틸리티들이 있습니다.

### 1) `toRefs()` — `reactive` 객체를 반응형 `ref` 묶음으로 변환

```ts
import { reactive, toRefs } from 'vue'

const state = reactive({
  query: '',
  page: 1,
  pageSize: 20,
})

// 구조 분해해도 query, page, pageSize는 모두 원본 state와 연결된 Ref로 유지됨
const { query, page, pageSize } = toRefs(state)

page.value = 2
console.log(state.page) // 2
```

### 2) `toRef()` — 단일 속성 또는 Getter를 `Ref`로 변환

```ts
import { reactive, toRef } from 'vue'

const props = reactive({ userId: 42 })

// 특정 속성 하나만 Ref로 연결
const userIdRef = toRef(props, 'userId')

// Getter 함수를 읽기 전용 Ref로 변환 (Vue 3.3+)
const doubledRef = toRef(() => props.userId * 2)
```

### 3) `toValue()` — `MaybeRefOrGetter<T>`에서 실제 값 꺼내기

재사용 함수(Composable)를 만들 때는 호출하는 쪽이 일반 값(`'vue'`), `ref('vue')`, getter(`() => props.query`) 중 무엇을 넘길지 모릅니다. 이때 **`toValue()`**를 쓰면 세 가지 모두 깔끔하게 처리됩니다.

```ts
import { ref, toValue, type MaybeRefOrGetter } from 'vue'

function formatGreeting(nameSource: MaybeRefOrGetter<string>): string {
  const name = toValue(nameSource)
  return `안녕하세요, ${name}님!`
}

formatGreeting('민수')             // 일반 값
formatGreeting(ref('서연'))        // Ref
formatGreeting(() => '지훈')       // Getter 함수
```

### 4) `unref()`와 `isRef()`

- `unref(val)`: `isRef(val) ? val.value : val`의 축약형입니다.
- `isRef(val)`: 타입 가드로도 동작해 TypeScript에서 안전하게 분기할 수 있습니다.

---

## 3.4 템플릿 Ref와 `useTemplateRef()` (Vue 3.5+)

가끔은 입력창에 자동 포커스(`focus()`)를 주거나 스크롤 위치를 읽는 등 실제 DOM 요소에 직접 접근해야 합니다. Vue 3.5부터는 **`useTemplateRef()`**를 사용해 변수 이름 충돌 없이 타입 안전하게 DOM/자식 컴포넌트 참조를 얻을 수 있습니다.

```vue
<!-- src/components/AutoFocusInput.vue -->
<script setup lang="ts">
import { useTemplateRef, onMounted } from 'vue'

// <input ref="search-input">와 1:1 매칭
const inputEl = useTemplateRef<HTMLInputElement>('search-input')

onMounted(() => {
  inputEl.value?.focus()
})

function clearAndFocus() {
  if (!inputEl.value) return
  inputEl.value.value = ''
  inputEl.value.focus()
}

// 부모 컴포넌트가 호출할 수 있도록 명시적으로 공개
defineExpose({
  clearAndFocus,
})
</script>

<template>
  <input
    ref="search-input"
    type="text"
    placeholder="페이지 진입 시 자동 포커스"
  />
</template>
```

> **팁**: `ref` 요소는 컴포넌트가 **마운트된 이후(`onMounted`)**에만 값이 채워집니다. `<script setup>` 최상위나 `onBeforeMount`에서는 `null`이므로 항상 옵셔널 체이닝(`?.`)이나 null 가드를 함께 사용하세요.

---

## 3.5 관심사 기반 코드 구성과 아키텍처

아래 아키텍처에서 보듯 `<script setup lang="ts">` 컴포넌트는 UI와 상태/로직 계층을 자연스럽게 연결하는 접점 역할을 합니다.

![Vue 3 모던 애플리케이션 컴포넌트 아키텍처](images/vue-component-architecture.svg)

하나의 큰 `<script setup>` 안에 모든 코드가 섞이지 않도록 다음 순서로 섹션을 정리하면 팀원 누구나 빠르게 구조를 파악할 수 있습니다.

```vue
<script setup lang="ts">
// 1. 외부 모듈 및 타입 import
import { ref, computed } from 'vue'

// 2. Props / Emits / Model 매크로 선언
interface Todo {
  id: number
  title: string
  done: boolean
}

// 3. 기능 단위 A: 할 일 목록 상태 & 추가
const newTitle = ref('')
const todos = ref<Todo[]>([
  { id: 1, title: 'Vue 3 공식 문서 읽기', done: true },
  { id: 2, title: 'Composition API 실습하기', done: false },
])

function addTodo() {
  const title = newTitle.value.trim()
  if (!title) return
  todos.value.push({ id: Date.now(), title, done: false })
  newTitle.value = ''
}

function toggleTodo(id: number) {
  const target = todos.value.find((todo) => todo.id === id)
  if (target) target.done = !target.done
}

function removeTodo(id: number) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

// 4. 기능 단위 B: 필터 & 통계 (파생 상태)
type FilterMode = 'all' | 'active' | 'done'
const filter = ref<FilterMode>('all')

const filteredTodos = computed(() => {
  if (filter.value === 'active') return todos.value.filter((t) => !t.done)
  if (filter.value === 'done') return todos.value.filter((t) => t.done)
  return todos.value
})

const remainingCount = computed(
  () => todos.value.filter((t) => !t.done).length,
)
</script>

<template>
  <section class="todo-app">
    <h2>할 일 관리 ({{ remainingCount }}건 남음)</h2>

    <form class="todo-form" @submit.prevent="addTodo">
      <input v-model="newTitle" type="text" placeholder="할 일을 입력하세요" />
      <button type="submit">추가</button>
    </form>

    <div class="filters">
      <button
        v-for="mode in (['all', 'active', 'done'] as const)"
        :key="mode"
        type="button"
        :class="{ active: filter === mode }"
        @click="filter = mode"
      >
        {{ mode === 'all' ? '전체' : mode === 'active' ? '진행 중' : '완료' }}
      </button>
    </div>

    <ul class="todo-list">
      <li v-for="todo in filteredTodos" :key="todo.id">
        <label :class="{ done: todo.done }">
          <input
            type="checkbox"
            :checked="todo.done"
            @change="toggleTodo(todo.id)"
          />
          {{ todo.title }}
        </label>
        <button type="button" @click="removeTodo(todo.id)">삭제</button>
      </li>
    </ul>
  </section>
</template>
```

위 코드에서 **할 일 추가 로직**과 **필터/통계 로직**이 각각 한눈에 보이도록 모여 있습니다. 컴포넌트가 더 커지면 이 각 묶음을 그대로 `useTodos()`, `useTodoFilter()` 같은 Composable 함수로 떼어낼 수 있습니다(8장에서 자세히 다룹니다).

---

## 요약

- **Composition API**는 옵션 종류가 아닌 **기능(관심사)** 단위로 코드를 묶어 가독성, 재사용성, TypeScript 타입 추론을 크게 높여 줍니다.
- **`<script setup lang="ts">`**는 최상위 선언을 템플릿에 자동 노출하며 `defineProps`, `defineEmits`, `defineModel`, `defineExpose`, `defineOptions`, `defineSlots` 매크로를 제공합니다.
- 반응성 유지를 위해 `toRefs()`/`toRef()`를 사용하고, 재사용 함수 입력값 정규화에는 **`toValue()`**를 활용합니다.
- DOM 요소나 자식 컴포넌트 참조가 필요할 때는 Vue 3.5+의 **`useTemplateRef()`**를 사용하고 `onMounted` 이후에 접근합니다.

---

## 연습문제

1. 위 할 일 관리 예제에 **"완료된 항목 일괄 삭제"** 버튼과 해당 핸들러 함수를 추가해 보세요.
2. `reactive`로 사용자 프로필 객체(`name`, `email`, `bio`)를 만들고, `toRefs()`로 구조 분해한 뒤 `name`을 수정했을 때 원본 객체에도 반영되는지 확인하세요.
3. `MaybeRefOrGetter<number>`를 인자로 받아 `toValue()`로 값을 꺼낸 뒤 한국 원화 문자열(`"12,500원"`)을 반환하는 `formatKRW` 유틸리티 함수를 TypeScript로 작성해 보세요.
4. `AutoFocusInput.vue`를 부모 컴포넌트에서 import하고 `useTemplateRef`로 자식 인스턴스를 참조해, 부모의 버튼 클릭 시 `clearAndFocus()`가 호출되도록 연결해 보세요.

---

[◀ 이전: 2장. 템플릿 문법과 반응성 시스템](ch02-템플릿문법과반응성시스템.md) | [📖 목차](00-목차.md) | [다음: 4장. 조건부·리스트 렌더링과 폼 바인딩 ▶](ch04-조건부_리스트렌더링과폼바인딩.md)
