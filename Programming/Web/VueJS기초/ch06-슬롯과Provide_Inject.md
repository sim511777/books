# 6장. 슬롯과 Provide/Inject

[◀ 이전: 5장. 컴포넌트 설계와 Props/Emits](ch05-컴포넌트설계와Props_Emits.md) | [📖 목차](00-목차.md) | [다음: 7장. 라이프사이클 훅과 Watchers ▶](ch07-라이프사이클훅과Watchers.md)

`props`와 `emits`만으로는 표현하기 까다로운 상황이 있습니다. 예를 들어 모달 카드의 본문에 버튼, 폼, 이미지 중 어떤 UI든 자유롭게 꽂아 넣고 싶을 때, 또는 5단계 아래에 있는 깊은 자식 컴포넌트에 현재 테마나 인증 정보를 Props Drilling 없이 전달하고 싶을 때입니다.

Vue는 이 두 가지 문제를 해결하기 위해 **슬롯(Slots)**과 **Provide/Inject(의존성 주입)**를 제공합니다. 이번 장에서는 TypeScript 환경에서 `defineSlots`, `useSlots`, `InjectionKey`를 활용해 유연하고 타입 안전한 컴포넌트를 합성하는 방법을 배웁니다.

---

## 6.1 슬롯의 기본: 콘텐츠 배포(Content Distribution)

슬롯은 부모 컴포넌트가 자식 컴포넌트 내부의 지정된 위치에 템플릿 조각(HTML, 컴포넌트, 텍스트)을 주입할 수 있게 해주는 자리표시자입니다.

### 기본 슬롯과 대체 콘텐츠(Fallback Content)

```vue
<!-- BaseCard.vue -->
<template>
  <section class="base-card">
    <slot>
      <!-- 부모가 내용을 넘기지 않았을 때 표시되는 기본 내용 -->
      <p class="empty-text">표시할 내용이 없습니다.</p>
    </slot>
  </section>
</template>
```

부모는 컴포넌트 태그 사이에 원하는 마크업을 넣기만 하면 됩니다.

```vue
<BaseCard>
  <h2>이번 주 스프린트 목표</h2>
  <p>결제 모듈 리팩토링 및 E2E 테스트 통과</p>
</BaseCard>
```

### 명명된 슬롯(Named Slots)

카드, 레이아웃, 모달처럼 여러 구역(헤더, 본문, 푸터)에 서로 다른 콘텐츠를 넣고 싶을 때는 `name` 속성을 부여한 명명된 슬롯을 사용합니다.

```vue
<!-- BaseModal.vue -->
<script setup lang="ts">
const { open } = defineProps<{
  open: boolean
}>()

const emit = defineEmits<{
  close: []
}>()
</script>

<template>
  <div v-if="open" class="modal-backdrop" @click.self="emit('close')">
    <div class="modal-panel" role="dialog" aria-modal="true">
      <header v-if="$slots.header" class="modal-header">
        <slot name="header" />
      </header>

      <main class="modal-body">
        <slot />
      </main>

      <footer v-if="$slots.footer" class="modal-footer">
        <slot name="footer" />
      </footer>
    </div>
  </div>
</template>
```

부모 컴포넌트에서는 `<template #슬롯이름>`(단축 문법, `v-slot:슬롯이름`과 동일)으로 각 구역에 내용을 채웁니다.

```vue
<BaseModal :open="isModalOpen" @close="isModalOpen = false">
  <template #header>
    <h3>프로젝트 삭제 확인</h3>
  </template>

  <p>이 작업은 되돌릴 수 없습니다. 정말 삭제하시겠습니까?</p>

  <template #footer>
    <button type="button" @click="isModalOpen = false">취소</button>
    <button type="button" class="danger" @click="confirmDelete">삭제</button>
  </template>
</BaseModal>
```

> **팁**: `v-if="$slots.footer"`처럼 슬롯 존재 여부를 확인하면, 부모가 해당 슬롯을 전달하지 않았을 때 불필요한 빈 `<footer>` 패딩이나 테두리가 렌더링되는 것을 막을 수 있습니다. 스크립트 영역에서 슬롯을 확인해야 할 때는 `useSlots()`를 사용하세요.

---

## 6.2 범위가 지정된 슬롯(Scoped Slots)과 `defineSlots`

일반 슬롯은 부모의 스코프에만 접근할 수 있습니다. 하지만 데이터 테이블, 가상 리스트, 드롭다운처럼 **자식이 데이터를 소유하고 렌더링 방식은 부모가 결정**해야 하는 경우가 많습니다. 이때는 자식이 `<slot>`에 props를 바인딩해 부모로 올려보내는 **Scoped Slots**를 사용합니다.

Vue 3.3+에서 도입된 **`defineSlots`** 매크로는 슬롯 이름과 전달되는 스코프드 props의 TypeScript 타입을 선언하여 부모 템플릿에서 완벽한 자동 완성과 타입 체크를 제공합니다.

```vue
<!-- DataTable.vue -->
<script setup lang="ts" generic="T extends { id: string | number }">
export interface Column<TItem> {
  key: keyof TItem & string
  label: string
}

const { rows, columns } = defineProps<{
  rows: T[]
  columns: Column<T>[]
}>()

defineSlots<{
  cell?: (props: { row: T; column: Column<T>; value: T[keyof T & string] }) => unknown
  empty?: () => unknown
}>()
</script>

<template>
  <table class="data-table">
    <thead>
      <tr>
        <th v-for="col in columns" :key="col.key">{{ col.label }}</th>
      </tr>
    </thead>
    <tbody v-if="rows.length > 0">
      <tr v-for="row in rows" :key="row.id">
        <td v-for="col in columns" :key="col.key">
          <slot
            name="cell"
            :row="row"
            :column="col"
            :value="row[col.key]"
          >
            {{ row[col.key] }}
          </slot>
        </td>
      </tr>
    </tbody>
    <tbody v-else>
      <tr>
        <td :colspan="columns.length">
          <slot name="empty">등록된 데이터가 없습니다.</slot>
        </td>
      </tr>
    </tbody>
  </table>
</template>
```

부모 컴포넌트에서는 제네릭 `T`가 자동으로 추론되어 `row`, `column`, `value`를 타입 안전하게 사용할 수 있습니다.

```vue
<script setup lang="ts">
import { ref } from 'vue'
import DataTable, { type Column } from './DataTable.vue'

interface User {
  id: number
  name: string
  role: 'admin' | 'member'
}

const columns: Column<User>[] = [
  { key: 'name', label: '이름' },
  { key: 'role', label: '권한' },
]

const users = ref<User[]>([
  { id: 1, name: '박서연', role: 'admin' },
  { id: 2, name: '이도현', role: 'member' },
])
</script>

<template>
  <DataTable :rows="users" :columns="columns">
    <template #cell="{ column, value }">
      <span v-if="column.key === 'role'" class="role-badge">
        {{ value === 'admin' ? '관리자' : '멤버' }}
      </span>
      <template v-else>{{ value }}</template>
    </template>
  </DataTable>
</template>
```

---

## 6.3 동적 슬롯 이름과 렌더링리스 컴포넌트

슬롯 이름 자체를 변수로 바인딩할 수도 있습니다(`#[slotName]`). 또한 템플릿 마크업을 전혀 가지지 않고 오직 상태와 로직만 Scoped Slot으로 노출하는 패턴을 **렌더링리스(Renderless) 컴포넌트**라고 합니다.

```vue
<!-- DisclosureProvider.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const isOpen = ref(false)
const toggle = () => {
  isOpen.value = !isOpen.value
}
const close = () => {
  isOpen.value = false
}
</script>

<template>
  <slot :is-open="isOpen" :toggle="toggle" :close="close" />
</template>
```

실무에서는 이 패턴이 Vue 3에서 대부분 **Composables(`useDisclosure`)**로 대체되었지만, 템플릿만으로 UI 라이브러리를 조합하는 아코디언·탭·드롭다운 컴포넌트에서는 여전히 유용하게 쓰입니다.

---

## 6.4 Provide / Inject: Props Drilling 해결하기

컴포넌트 계층이 깊어질 때, 중간 컴포넌트들은 전혀 사용하지 않는 데이터를 단순히 아래로 전달하기 위해 `props`로 계속 받아 넘기는 현상을 **Props Drilling**이라고 합니다.

```text
  [App.vue]  ──── provide(ThemeKey, themeContext) ────┐
      │                                               │
  [DashboardLayout.vue] (props 전달 불필요)           │
      │                                               │
  [SettingsPanel.vue]   (props 전달 불필요)           │
      │                                               │
  [ThemeToggle.vue]  ◀──── inject(ThemeKey) ──────────┘
```

### `InjectionKey`로 타입 안전한 컨텍스트 만들기

문자열 키(`'theme'`)를 그대로 사용하면 오타가 나도 컴파일 타임에 잡히지 않고, 주입받는 값의 타입도 `unknown`으로 추론됩니다. TypeScript 프로젝트에서는 반드시 Vue가 제공하는 **`InjectionKey<T>`** 심볼을 별도 파일에 정의해 공유하세요.

```ts
// src/context/theme.ts
import type { InjectionKey, Ref } from 'vue'

export type ThemeMode = 'light' | 'dark'

export interface ThemeContext {
  mode: Readonly<Ref<ThemeMode>>
  toggleTheme: () => void
}

export const ThemeKey: InjectionKey<ThemeContext> = Symbol('ThemeContext')
```

> **팁**: `provide`로 반응형 상태를 넘길 때는 `readonly(mode)`로 읽기 전용 참조를 노출하고, 상태를 변경하는 책임은 함께 제공하는 `toggleTheme()` 함수로 캡슐화하세요. 이렇게 하면 하위 컴포넌트가 임의로 전역 상태를 변형하는 사고를 막을 수 있습니다.

### 상위 컴포넌트에서 `provide`하기

```vue
<!-- App.vue -->
<script setup lang="ts">
import { provide, readonly, ref } from 'vue'
import { ThemeKey, type ThemeMode } from './context/theme'

const mode = ref<ThemeMode>('light')

function toggleTheme() {
  mode.value = mode.value === 'light' ? 'dark' : 'light'
}

provide(ThemeKey, {
  mode: readonly(mode),
  toggleTheme,
})
</script>

<template>
  <div :class="`theme-${mode}`">
    <slot />
  </div>
</template>
```

### 하위 컴포넌트에서 `inject`하기

`inject`를 컴포넌트마다 직접 호출하면서 `undefined` 체크를 반복하기보다는, 전용 컴포저블 래퍼(`useTheme`)를 만들어 두면 타입 내로잉과 에러 메시지가 훨씬 깔끔해집니다.

```ts
// src/context/theme.ts (하단에 추가)
import { inject } from 'vue'

export function useTheme(): ThemeContext {
  const context = inject(ThemeKey)
  if (!context) {
    throw new Error('useTheme()은 ThemeProvider 하위 컴포넌트에서만 사용할 수 있습니다.')
  }
  return context
}
```

```vue
<!-- ThemeToggle.vue -->
<script setup lang="ts">
import { useTheme } from '../context/theme'

const { mode, toggleTheme } = useTheme()
</script>

<template>
  <button type="button" @click="toggleTheme">
    현재 테마: {{ mode === 'light' ? '라이트' : '다크' }}
  </button>
</template>
```

---

## 6.5 복합 컴포넌트(Compound Component) 패턴

**슬롯 + Provide/Inject**를 결합하면 `<Tabs>` / `<TabList>` / `<TabPanel>`처럼 선언적이고 직관적인 복합 컴포넌트를 만들 수 있습니다.

```ts
// src/components/tabs/tabsContext.ts
import type { InjectionKey, Ref } from 'vue'

export interface TabsContext {
  activeId: Ref<string>
  selectTab: (id: string) => void
}

export const TabsKey: InjectionKey<TabsContext> = Symbol('TabsContext')
```

```vue
<!-- Tabs.vue -->
<script setup lang="ts">
import { provide } from 'vue'
import { TabsKey } from './tabsContext'

const activeId = defineModel<string>({ required: true })

provide(TabsKey, {
  activeId,
  selectTab: (id: string) => {
    activeId.value = id
  },
})
</script>

<template>
  <div class="tabs">
    <slot />
  </div>
</template>
```

```vue
<!-- TabPanel.vue -->
<script setup lang="ts">
import { inject } from 'vue'
import { TabsKey } from './tabsContext'

const { id } = defineProps<{ id: string }>()
const tabs = inject(TabsKey)
if (!tabs) throw new Error('TabPanel은 Tabs 내부에 있어야 합니다.')
</script>

<template>
  <section v-show="tabs.activeId.value === id" role="tabpanel">
    <slot />
  </section>
</template>
```

### Provide/Inject vs Pinia: 언제 무엇을 쓸까?

| 기준 | Provide / Inject | Pinia (전역 상태 관리) |
| --- | --- | --- |
| 공유 범위 | 특정 컴포넌트 **서브트리** 내부 | 애플리케이션 **전체** |
| 적합한 사례 | Tabs, Form, Table 같은 복합 UI, 테마/언어 | 인증 세션, 장바구니, 알림 목록, 캐시된 도메인 상태 |
| DevTools 지원 | 제한적 | 타임라인, 상태 스냅샷, 플러그인 완벽 지원 |
| 서버 상태/비동기 | 직접 구현 필요 | 스토어 액션 및 TanStack Query와 자연스러운 연계 |

---

## 요약

- 슬롯(`<slot>`)은 부모가 자식 내부의 UI 구역을 채울 수 있게 하며, 명명된 슬롯(`#header`, `#footer`)과 대체 콘텐츠로 유연한 레이아웃 컴포넌트를 만듭니다.
- Scoped Slots와 `defineSlots`를 결합하면 자식이 가진 데이터를 부모의 커스텀 렌더링 템플릿에 타입 안전하게 노출할 수 있습니다.
- `provide` / `inject`는 Props Drilling을 제거하며, `InjectionKey<T>` 심볼과 `readonly()` + 변경 함수 캡슐화 패턴으로 안전하게 설계합니다.
- 슬롯과 `provide`/`inject`를 함께 사용하면 Tabs, Accordion 같은 복합 컴포넌트를 우아하게 구현할 수 있습니다.

---

## 연습문제

1. **AlertBanner 컴포넌트**: `header`, 기본 슬롯, `actions` 명명된 슬롯을 제공하고, `$slots.actions`가 있을 때만 액션 영역을 렌더링하는 `AlertBanner.vue`를 작성하세요.
2. **제네릭 `DataList` 컴포넌트**: `<script setup lang="ts" generic="T extends { id: string }">`와 `defineSlots`를 사용해 각 항목을 커스터마이징할 수 있는 `#item="{ item, index }"` 스코프드 슬롯 리스트 컴포넌트를 구현하세요.
3. **Toast/알림 Provider 구현**: `InjectionKey`를 사용해 하위 어느 컴포넌트에서든 `notify(message)`를 호출할 수 있는 간단한 알림 컨텍스트와 `useNotification()` 컴포저블을 작성하세요.

[◀ 이전: 5장. 컴포넌트 설계와 Props/Emits](ch05-컴포넌트설계와Props_Emits.md) | [📖 목차](00-목차.md) | [다음: 7장. 라이프사이클 훅과 Watchers ▶](ch07-라이프사이클훅과Watchers.md)
