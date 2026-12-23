# 10장. Pinia 전역 상태 관리

[◀ 이전: 9장. Vue Router 4와 네비게이션 가드](ch09-VueRouter4와네비게이션가드.md) | [📖 목차](00-목차.md) | [다음: 11장. 서버 상태 관리와 TanStack Query ▶](ch11-서버상태관리와TanStackQuery.md)

---

컴포넌트 트리가 깊어지고 서로 멀리 떨어진 페이지들이 같은 데이터를 공유해야 할 때, Props drilling이나 `provide/inject`만으로는 상태의 흐름을 추적하고 디버깅하기 어려워집니다. **Pinia**는 Vue 3의 공식 전역 상태 관리 라이브러리로, 기존의 Vuex를 완전히 대체하며 간결한 API, 완벽한 TypeScript 타입 추론, 그리고 Vue DevTools 연동을 제공합니다.

이 장에서는 Pinia에서 어떤 상태를 관리해야 하는지 기준을 세우고, **Setup Store** 기반의 실무 스토어 설계(`useAuthStore`, `useUiStore`), `storeToRefs()` 활용법, 스토어 간 조합, 그리고 커스텀 플러그인 작성법까지 살펴봅니다.

---

## 10.1 어떤 상태를 Pinia에 넣어야 할까?

모든 상태를 전역 스토어에 넣으면 앱이 불필요하게 복잡해집니다. 상태의 성격에 따라 저장 위치를 명확히 나누는 것이 핵심입니다.

| 상태 종류 | 예시 | 권장 도구 |
| --- | --- | --- |
| 로컬 UI 상태 | 모달 열림 여부, 드롭다운 토글, 폼 임시 입력값 | 컴포넌트 `ref` / Composable |
| 전역 클라이언트 상태 | 로그인 사용자 정보, 테마, 사이드바 접힘, 토스트 큐, 장바구니 | **Pinia** |
| URL로 공유되어야 하는 상태 | 검색어, 페이지 번호, 정렬 기준, 활성 탭 | **Vue Router `query`/`params`** |
| 서버(비동기 캐시) 상태 | 게시글 목록, 프로젝트 상세, 알림 목록 | **TanStack Query (11장)** |

> [!TIP]
> Pinia는 **클라이언트 전역 상태**에 집중할 때 가장 깔끔합니다. API 응답의 캐싱·재검증·로딩/에러 관리까지 Pinia에 직접 구현하기 시작하면 보일러플레이트가 급격히 늘어나므로, 서버 데이터는 다음 장의 TanStack Query에 맡기는 것이 현대적인 아키텍처입니다.

---

## 10.2 설치와 초기화

```bash
npm install pinia
```

`src/main.ts`에서 `createPinia()`를 앱에 등록합니다.

```ts
// src/main.ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import { router } from './router'

const app = createApp(App)
const pinia = createPinia()

app.use(pinia)
app.use(router)
app.mount('#app')
```

---

## 10.3 Option Store vs Setup Store

Pinia는 스토어를 정의하는 두 가지 문법을 제공합니다.

| 비교 항목 | Option Store | Setup Store (권장) |
| --- | --- | --- |
| 문법 스타일 | Options API (`state`, `getters`, `actions`) | Composition API (`ref`, `computed`, `function`) |
| Composable 재사용 | 제한적 | `useLocalStorage`, `watch` 등 자유롭게 조합 가능 |
| TypeScript 타입 추론 | 우수 | **매우 우수**(복잡한 제네릭/비동기 흐름에 유리) |
| `$reset()` 기본 지원 | 기본 제공 | 직접 `function $reset()` 구현 필요 |
| `storeToRefs()` 호환 | 동일 | 동일 |

`<script setup>`과 TypeScript로 개발하는 현대 Vue 3 프로젝트에서는 **Setup Store**가 일관성 있고 확장하기 좋습니다.

---

## 10.4 실전 Setup Store 예제

### 예제 1: 인증 스토어 (`useAuthStore`)

9장의 네비게이션 가드와 연동되는 인증 스토어입니다.

```ts
// src/stores/auth.ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export interface UserProfile {
  id: number
  name: string
  email: string
  role: 'admin' | 'member' | 'viewer'
}

export const useAuthStore = defineStore('auth', () => {
  // state
  const user = ref<UserProfile | null>(null)
  const accessToken = ref<string | null>(null)
  const isInitialized = ref(false)

  // getters
  const isAuthenticated = computed(() => user.value !== null && Boolean(accessToken.value))
  const isAdmin = computed(() => user.value?.role === 'admin')

  // actions
  async function initialize() {
    if (isInitialized.value) return
    try {
      const savedToken = localStorage.getItem('access_token')
      if (!savedToken) return

      accessToken.value = savedToken
      const res = await fetch('/api/me', {
        headers: { Authorization: `Bearer ${savedToken}` },
      })
      if (!res.ok) throw new Error('세션이 만료되었습니다.')

      user.value = (await res.json()) as UserProfile
    } catch {
      logout()
    } finally {
      isInitialized.value = true
    }
  }

  async function login(email: string, password: string) {
    const res = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password }),
    })
    if (!res.ok) {
      throw new Error('이메일 또는 비밀번호가 올바르지 않습니다.')
    }

    const data = (await res.json()) as { token: string; user: UserProfile }
    accessToken.value = data.token
    user.value = data.user
    localStorage.setItem('access_token', data.token)
    isInitialized.value = true
  }

  function logout() {
    user.value = null
    accessToken.value = null
    localStorage.removeItem('access_token')
  }

  // Setup Store에서는 외부에 노출할 모든 state/getter/action을 반드시 반환
  return {
    user,
    accessToken,
    isInitialized,
    isAuthenticated,
    isAdmin,
    initialize,
    login,
    logout,
  }
})
```

### 예제 2: UI 알림/토스트 스토어 (`useUiStore`)

어느 페이지에서나 성공/오류 토스트 알림을 띄우고, 사이드바 상태를 공유하는 스토어입니다.

```ts
// src/stores/ui.ts
import { ref } from 'vue'
import { defineStore } from 'pinia'

export type ToastVariant = 'success' | 'info' | 'warning' | 'error'

export interface ToastItem {
  id: string
  message: string
  variant: ToastVariant
}

export const useUiStore = defineStore('ui', () => {
  const isSidebarOpen = ref(true)
  const toasts = ref<ToastItem[]>([])

  function toggleSidebar() {
    isSidebarOpen.value = !isSidebarOpen.value
  }

  function pushToast(message: string, variant: ToastVariant = 'info', durationMs = 3500) {
    const id = crypto.randomUUID()
    toasts.value.push({ id, message, variant })

    if (durationMs > 0) {
      setTimeout(() => removeToast(id), durationMs)
    }
    return id
  }

  function removeToast(id: string) {
    toasts.value = toasts.value.filter((t) => t.id !== id)
  }

  function $reset() {
    isSidebarOpen.value = true
    toasts.value = []
  }

  return {
    isSidebarOpen,
    toasts,
    toggleSidebar,
    pushToast,
    removeToast,
    $reset,
  }
})
```

---

## 10.5 `storeToRefs()`로 안전하게 구조분해 하기

Pinia 스토어는 `reactive()`로 감싸진 객체입니다. 따라서 일반 구조분해 할당으로 상태나 getter를 꺼내면 반응성이 완전히 끊어집니다.

```vue
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useAuthStore } from '@/stores/auth'
import { useUiStore } from '@/stores/ui'

const authStore = useAuthStore()
const uiStore = useUiStore()

// ❌ 잘못된 예: user와 isAuthenticated의 반응성이 끊어짐!
// const { user, isAuthenticated } = authStore

// ✅ 올바른 예: state/getter는 storeToRefs() 사용
const { user, isAuthenticated, isAdmin } = storeToRefs(authStore)

// ✅ action(함수)은 반응형 프록시가 아니므로 직접 구조분해 가능
const { logout } = authStore
const { pushToast } = uiStore

function handleLogout() {
  logout()
  pushToast('로그아웃되었습니다.', 'success')
}
</script>

<template>
  <header>
    <template v-if="isAuthenticated">
      <span>{{ user?.name }}님 <em v-if="isAdmin">(관리자)</em></span>
      <button type="button" @click="handleLogout">로그아웃</button>
    </template>
  </header>
</template>
```

---

## 10.6 스토어 간 상호작용과 플러그인

### 스토어 안에서 다른 스토어 호출

Pinia에서는 한 스토어의 action 안에서 다른 스토어를 직접 import해 호출할 수 있습니다.

```ts
// src/stores/cart.ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'
import { useAuthStore } from './auth'
import { useUiStore } from './ui'

export interface CartItem {
  productId: number
  title: string
  price: number
  quantity: number
}

export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])
  const totalPrice = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0),
  )

  async function checkout() {
    const authStore = useAuthStore()
    const uiStore = useUiStore()

    if (!authStore.isAuthenticated) {
      uiStore.pushToast('결제를 진행하려면 먼저 로그인하세요.', 'warning')
      return false
    }

    // 결제 API 호출...
    items.value = []
    uiStore.pushToast('주문이 완료되었습니다!', 'success')
    return true
  }

  return { items, totalPrice, checkout }
})
```

> [!WARNING]
> **순환 참조 주의**: 두 스토어가 서로의 최상단(setup 본문)에서 `useBStore()` ↔ `useAStore()`를 동시에 호출해 값을 읽으면 초기화 순서 문제가 발생할 수 있습니다. 다른 스토어는 가능한 한 **action 함수 내부**나 `computed` 내부에서 지연 호출하세요.

### Pinia 플러그인으로 상태 변경 로깅/영속화

Pinia 플러그인은 모든 스토어에 공통 기능을 주입할 때 유용합니다. 아래는 `meta.persist` 같은 관례 대신 간단한 키 목록 기반으로 `localStorage`에 자동 저장하는 미니 플러그인 예제입니다.

```ts
// src/stores/plugins/persistPlugin.ts
import type { PiniaPluginContext } from 'pinia'

const PERSIST_STORE_IDS = new Set(['ui'])

export function persistPlugin({ store }: PiniaPluginContext) {
  if (!PERSIST_STORE_IDS.has(store.$id)) return

  const storageKey = `pinia:${store.$id}`
  const saved = localStorage.getItem(storageKey)
  if (saved) {
    try {
      store.$patch(JSON.parse(saved))
    } catch {
      localStorage.removeItem(storageKey)
    }
  }

  store.$subscribe(
    (_mutation, state) => {
      localStorage.setItem(storageKey, JSON.stringify(state))
    },
    { detached: true },
  )
}
```

```ts
// src/main.ts
const pinia = createPinia()
pinia.use(persistPlugin)
```

---

## 10.7 요약

- Pinia는 **전역 클라이언트 상태**(인증 세션, UI 상태, 장바구니 등)를 관리하는 Vue 3 공식 스토어입니다.
- TypeScript와 Composition API 중심의 프로젝트에서는 Composable 조합이 자유로운 **Setup Store**를 권장합니다.
- 컴포넌트에서 state와 getter를 구조분해 할 때는 반드시 **`storeToRefs()`**를 사용하고, action 함수는 직접 구조분해 합니다.
- Setup Store에서 외부로 노출할 상태·getter·action은 반드시 `return { ... }`에 포함해야 합니다.
- 스토어 간 의존성은 최상단보다 **action 내부**에서 호출하면 순환 참조를 안전하게 피할 수 있습니다.

---

## 연습문제

1. **기본**: 다크/라이트/시스템(`'dark' | 'light' | 'system'`) 테마를 관리하고 `document.documentElement.classList.toggle('dark', ...)`를 자동으로 반영하는 `useThemeStore`를 Setup Store로 구현해 보세요.
2. **구조분해 연습**: `useUiStore`를 컴포넌트에서 사용할 때 `isSidebarOpen`과 `toasts`는 반응성을 유지하고, `toggleSidebar`는 직접 호출하도록 `storeToRefs()`를 적용해 보세요.
3. **상태 초기화**: 로그아웃 시 여러 스토어(`useCartStore`, `useUiStore`)의 상태를 한꺼번에 초기화하는 `$reset()` 패턴을 작성해 보세요.
4. **플러그인 확장**: 위의 `persistPlugin`을 수정해, `ui` 스토어에서 `toasts` 배열은 저장하지 않고 `isSidebarOpen`만 `localStorage`에 저장하도록 개선해 보세요.

---

[◀ 이전: 9장. Vue Router 4와 네비게이션 가드](ch09-VueRouter4와네비게이션가드.md) | [📖 목차](00-목차.md) | [다음: 11장. 서버 상태 관리와 TanStack Query ▶](ch11-서버상태관리와TanStackQuery.md)
