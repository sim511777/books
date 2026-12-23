# 5장. 컴포넌트 설계와 Props/Emits

[◀ 이전: 4장. 조건부 렌더링, 리스트 렌더링과 폼 바인딩](ch04-조건부_리스트렌더링과폼바인딩.md) | [📖 목차](00-목차.md) | [다음: 6장. 슬롯과 Provide/Inject ▶](ch06-슬롯과Provide_Inject.md)

규모가 있는 프론트엔드 애플리케이션은 거대한 단일 파일이 아니라, 명확한 책임을 가진 작은 컴포넌트들의 조합으로 구성됩니다. Vue 컴포넌트 간의 기본 통신 원칙은 **Props Down, Events Up(단방향 데이터 흐름)**입니다. 부모는 `props`로 데이터를 아래로 전달하고, 자식은 `emits`로 발생한 사건을 위로 알립니다.

이번 장에서는 Vue 3.5+와 TypeScript 5.x 기준으로 타입 안전한 `defineProps`, **반응형 Props 구조 분해(Reactive Props Destructure)**, `defineEmits`, **`defineModel`**, 그리고 컴포넌트 속성 상속(`$attrs`)과 설계 원칙을 실전 예제와 함께 살펴봅니다.

---

## 5.1 컴포넌트 분리 원칙과 단방향 데이터 흐름

컴포넌트를 잘 설계하려면 "언제 나누고, 어디에 상태를 둘 것인가"에 대한 기준이 필요합니다.

- **단일 책임 원칙(SRP)**: 한 컴포넌트가 데이터 조회, 필터링 UI, 카드 레이아웃, 삭제 모달까지 모두 맡고 있다면 분리할 시점입니다.
- **프레젠테이셔널(UI) vs 컨테이너(비즈니스)**: 재사용성이 높은 버튼·카드·입력 필드는 `props`와 `emits`에만 의존하는 순수 UI 컴포넌트로 만들고, API 호출이나 상태 조합은 페이지/컨테이너 컴포넌트에 둡니다.
- **단방향 데이터 흐름 준수**: 자식은 전달받은 `props`를 **직접 변경(mutate)해서는 안 됩니다.** 값을 변경해야 한다면 `emit`으로 부모에게 변경을 요청하거나, `v-model`(`defineModel`) 계약을 통해 명시적으로 동기화합니다.

```text
  [부모 컴포넌트: ProjectList.vue]
        │                  ▲
        │ :task="item"     │ @toggle="handleToggle"
        │ (Props Down)     │ @remove="handleRemove"
        ▼                  │ (Events Up)
  [자식 컴포넌트: TaskItem.vue]
```

> **주의**: `props`로 전달된 객체나 배열의 내부 속성을 자식에서 직접 수정하면 JavaScript 참조 특성상 오류 없이 동작해 버릴 수 있습니다. 하지만 이렇게 하면 상태가 어디서 바뀌었는지 추적하기 극도로 어려워지므로 반드시 금지하세요.

---

## 5.2 타입 기반 `defineProps`와 반응형 Props 구조 분해

`<script setup lang="ts">`에서는 TypeScript 타입 파라미터만으로 `defineProps`를 선언할 수 있습니다. 별도의 런타임 옵션 객체 없이도 컴파일러가 정확한 타입 추론과 런타임 검증 코드를 생성합니다.

### 기본 선언과 외부 인터페이스 재사용

```vue
<!-- TaskCard.vue -->
<script setup lang="ts">
export interface TaskCardProps {
  id: string
  title: string
  priority?: 'low' | 'medium' | 'high'
  completed?: boolean
  tags?: string[]
}

const props = defineProps<TaskCardProps>()
</script>

<template>
  <article class="task-card" :data-priority="props.priority ?? 'medium'">
    <h3>{{ props.title }}</h3>
    <span v-if="props.completed">완료됨</span>
  </article>
</template>
```

### Vue 3.5+ 반응형 Props 구조 분해 (Reactive Props Destructure)

이전 버전의 Vue에서는 `defineProps`의 반환값을 직접 구조 분해하면 반응성이 깨졌기 때문에 `withDefaults`와 `toRefs`를 함께 써야 했습니다. **Vue 3.5부터는 반응형 Props 구조 분해가 정식 안정 기능**으로 포함되었습니다. 기본값을 일반 JavaScript 문법으로 직관적으로 지정할 수 있고, 컴파일러가 자동으로 `props.xxx` 접근으로 변환해 반응성을 유지합니다.

```vue
<!-- TaskCard.vue -->
<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  id: string
  title: string
  priority?: 'low' | 'medium' | 'high'
  completed?: boolean
  tags?: string[]
}

const {
  id,
  title,
  priority = 'medium',
  completed = false,
  tags = [],
} = defineProps<Props>()

const priorityLabel = computed(() => {
  const map = { low: '낮음', medium: '보통', high: '높음' }
  return map[priority] // 반응성이 자동으로 유지됨!
})
</script>

<template>
  <article :id="id" class="task-card" :class="{ 'is-done': completed }">
    <header>
      <h3>{{ title }}</h3>
      <span class="badge">{{ priorityLabel }}</span>
    </header>
    <ul v-if="tags.length > 0" class="tags">
      <li v-for="tag in tags" :key="tag">#{{ tag }}</li>
    </ul>
  </article>
</template>
```

> **팁**: 구조 분해된 prop을 `watch`의 첫 번째 인자나 컴포저블 함수에 반응형 소스로 넘길 때는 반드시 **getter 함수** `() => priority` 형태로 감싸야 합니다. `watch(priority, ...)`처럼 값 자체를 넘기면 TypeScript 오류가 발생합니다.

```ts
import { watch } from 'vue'

// 올바른 방법: getter로 감싸기
watch(
  () => priority,
  (nextPriority) => {
    console.log('우선순위 변경:', nextPriority)
  },
)
```

---

## 5.3 타입 기반 `defineEmits`

자식 컴포넌트가 부모에게 이벤트를 전달할 때는 `defineEmits`를 사용합니다. Vue 3.3+에서 도입된 **짧은 튜플 문법**이 가장 간결하고 가독성이 좋습니다.

```vue
<!-- TaskItem.vue -->
<script setup lang="ts">
interface Task {
  id: string
  title: string
  done: boolean
}

const { task } = defineProps<{
  task: Task
}>()

// 이벤트 이름과 페이로드 튜플 타입 정의
const emit = defineEmits<{
  toggle: [id: string]
  rename: [id: string, title: string]
  remove: [id: string]
}>()

function onToggle() {
  emit('toggle', task.id)
}

function onRemove() {
  emit('remove', task.id)
}
</script>

<template>
  <li class="task-item">
    <label>
      <input type="checkbox" :checked="task.done" @change="onToggle" />
      <span :class="{ done: task.done }">{{ task.title }}</span>
    </label>
    <button type="button" @click="onRemove">삭제</button>
  </li>
</template>
```

부모 컴포넌트는 타입이 추론된 이벤트 핸들러를 안전하게 연결할 수 있습니다.

```vue
<!-- TaskListPage.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import TaskItem from './TaskItem.vue'

const tasks = ref([
  { id: '1', title: 'Props 타입 정의하기', done: false },
  { id: '2', title: 'Emits 튜플 문법 적용하기', done: true },
])

function handleToggle(id: string) {
  const target = tasks.value.find((t) => t.id === id)
  if (target) target.done = !target.done
}

function handleRemove(id: string) {
  tasks.value = tasks.value.filter((t) => t.id !== id)
}
</script>

<template>
  <ul>
    <TaskItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle="handleToggle"
      @remove="handleRemove"
    />
  </ul>
</template>
```

> **팁**: `emit('update:title', ...)`처럼 콜론이 들어간 이벤트 이름은 템플릿에서 `@update:title`로 수신합니다. 일반적인 커스텀 이벤트는 `kebab-case` 또는 `camelCase`로 일관되게 작성하되, HTML 템플릿 관례상 리스너는 `@item-selected`처럼 `kebab-case`로 적는 경우가 많습니다.

---

## 5.4 `defineModel`로 간결한 컴포넌트 `v-model` 구현하기

커스텀 입력 컴포넌트에서 `v-model`을 지원하려면 예전에는 `modelValue` prop과 `update:modelValue` emit을 일일이 선언해야 했습니다. Vue 3.4부터 정식화된 **`defineModel`** 매크로는 이 보일러플레이트를 단 한 줄로 줄여줍니다.

### 기본 사용법

```vue
<!-- BaseInput.vue -->
<script setup lang="ts">
const model = defineModel<string>({ default: '' })

defineProps<{
  label: string
  placeholder?: string
  type?: 'text' | 'email' | 'password'
}>()
</script>

<template>
  <label class="base-input">
    <span class="base-input__label">{{ label }}</span>
    <input
      v-model="model"
      :type="type ?? 'text'"
      :placeholder="placeholder"
    />
  </label>
</template>
```

부모 컴포넌트에서는 일반 `<input>`과 완전히 동일하게 `v-model`을 붙일 수 있습니다.

```vue
<script setup lang="ts">
import { ref } from 'vue'
import BaseInput from './BaseInput.vue'

const userEmail = ref('')
</script>

<template>
  <BaseInput v-model="userEmail" label="이메일" type="email" />
</template>
```

### 다중 `v-model`과 수식어 처리

이름이 있는 `defineModel('name')`을 여러 개 선언해 한 컴포넌트에서 여러 양방향 바인딩을 지원할 수도 있고, 반환 배열의 두 번째 원소로 전달된 수식어(`modifiers`)를 읽어 가공할 수도 있습니다.

```vue
<!-- DateRangeInput.vue -->
<script setup lang="ts">
const startDate = defineModel<string>('start', { required: true })
const endDate = defineModel<string>('end', { required: true })
</script>

<template>
  <div class="date-range">
    <input v-model="startDate" type="date" aria-label="시작일" />
    <span>~</span>
    <input v-model="endDate" type="date" aria-label="종료일" />
  </div>
</template>
```

```vue
<!-- CapitalizedInput.vue -->
<script setup lang="ts">
const [model, modifiers] = defineModel<string>({
  set(value) {
    if (modifiers.uppercase) {
      return value.toUpperCase()
    }
    return value
  },
})
</script>

<template>
  <input v-model="model" type="text" />
</template>
```

사용 측:

```vue
<DateRangeInput v-model:start="filter.start" v-model:end="filter.end" />
<CapitalizedInput v-model.uppercase="couponCode" />
```

---

## 5.5 폴스루 속성(Fallthrough Attributes)과 `inheritAttrs`

자식 컴포넌트에 선언된 `props`나 `emits`에 포함되지 않은 속성(`class`, `style`, `id`, `aria-*`, `data-*`, `@click` 등)은 기본적으로 자식 컴포넌트의 **단일 루트 요소**에 자동 상속됩니다.

하지만 컴포넌트를 `<div class="field-wrapper"><input /></div>`처럼 감싼 경우, 부모가 넘긴 `placeholder`나 `disabled`, `aria-describedby`가 `<div>`가 아니라 안쪽 `<input>`에 붙어야 할 때가 많습니다. 이때는 `defineOptions({ inheritAttrs: false })`와 `v-bind="$attrs"`를 함께 사용합니다.

```vue
<!-- FieldInput.vue -->
<script setup lang="ts">
defineOptions({
  inheritAttrs: false,
})

const model = defineModel<string>({ default: '' })

defineProps<{
  label: string
  error?: string
}>()
</script>

<template>
  <div class="field-wrapper">
    <label class="field-label">{{ label }}</label>
    <input v-bind="$attrs" v-model="model" class="field-control" />
    <p v-if="error" class="field-error" role="alert">{{ error }}</p>
  </div>
</template>
```

> **팁**: Vue 3.5+의 `useAttrs()`는 TypeScript에서 `Record<string, unknown>`을 반환하며, 템플릿에서 `v-bind="$attrs"`로 전달하면 부모가 넘긴 `aria-label`, `maxlength`, `autocomplete`, `@blur` 등이 모두 `<input>`으로 깔끔하게 전달됩니다.

---

## 5.6 컴포넌트 설계 체크리스트

| 점검 항목 | 권장 방향 |
| --- | --- |
| Prop 개수 | 7~8개를 넘어가면 객체로 묶거나 슬롯(`slot`)을 통한 합성으로 전환 검토 |
| boolean prop 남발 | `isPrimary`, `isDanger`, `isOutline` 대신 `variant: 'primary' \| 'danger' \| 'outline'` 유니온 타입 사용 |
| 이벤트 네이밍 | "무엇을 하라"(`setLoading`)보다 "무엇이 일어났다"(`submit`, `close`, `change`) 관점의 이름 사용 |
| 상태 소유권 | 여러 형제 컴포넌트가 공유해야 하는 상태는 가장 가까운 공통 부모로 끌어올리기(Lift State Up) |

---

## 요약

- Vue 컴포넌트 통신의 기본 원칙은 **Props Down, Events Up**이며, 자식은 전달받은 `props`를 직접 변경하지 않습니다.
- Vue 3.5+에서는 `defineProps<Props>()`의 **반응형 Props 구조 분해**로 기본값을 깔끔하게 지정할 수 있으며, `watch`나 컴포저블에 넘길 때는 `() => prop` getter를 사용합니다.
- `defineEmits<{ event: [payload] }>()` 튜플 문법으로 이벤트 이름과 인자 타입을 엄격하게 검증합니다.
- `defineModel<T>()`는 단일·다중 `v-model`과 수식어(`set`/`get` 변환) 처리를 획기적으로 단순화합니다.
- 래퍼 요소가 있는 폼 컴포넌트는 `inheritAttrs: false`와 `v-bind="$attrs"`로 속성을 실제 컨트롤에 위임하세요.

---

## 연습문제

1. **BaseButton 컴포넌트 설계**: `variant`('primary' | 'secondary' | 'danger'), `size`('sm' | 'md' | 'lg'), `loading`(boolean)을 반응형 Props 구조 분해로 받고, 클릭 시 `click` 이벤트를 emit하는 재사용 가능한 `BaseButton.vue`를 작성하세요.
2. **SearchInput 컴포넌트 작성**: `defineModel<string>()`과 `inheritAttrs: false`, `v-bind="$attrs"`를 활용해 지우기(×) 버튼과 엔터 검색(`search` emit)을 지원하는 검색 입력 컴포넌트를 구현하세요.
3. **상품 카드 리스트 리팩토링**: 하나의 거대 컴포넌트에 담긴 상품 목록 화면을 `ProductList.vue`와 `ProductCard.vue`로 분리하고, 장바구니 담기(`add-to-cart`)와 찜 토글(`toggle-wish`)을 타입 안전한 `defineEmits`로 연결하세요.

[◀ 이전: 4장. 조건부 렌더링, 리스트 렌더링과 폼 바인딩](ch04-조건부_리스트렌더링과폼바인딩.md) | [📖 목차](00-목차.md) | [다음: 6장. 슬롯과 Provide/Inject ▶](ch06-슬롯과Provide_Inject.md)
