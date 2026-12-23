# 9장. Vue Router 4와 네비게이션 가드

[◀ 이전: 8장. Composables 로직 재사용 패턴](ch08-Composables로직재사용패턴.md) | [📖 목차](00-목차.md) | [다음: 10장. Pinia 전역 상태 관리 ▶](ch10-Pinia전역상태관리.md)

---

싱글 페이지 애플리케이션(SPA)에서는 서버에서 매번 새 HTML 문서를 받아오는 대신, 브라우저의 주소(URL) 변경에 따라 화면에 렌더링할 컴포넌트만 교체합니다. **Vue Router 4**는 Vue 3의 공식 라우터로, Composition API 지원, 엄격한 TypeScript 타입 추론, 중첩 라우트, 코드 스플리팅, 그리고 강력한 네비게이션 가드 시스템을 제공합니다.

이 장에서는 Vue Router 4의 설치와 기본 설정부터 동적/중첩 라우트, TypeScript `RouteMeta` 확장, 지연 로딩, 그리고 실무 인증/권한 제어(RBAC)를 위한 네비게이션 가드 설계까지 차근차근 다룹니다.

---

## 9.1 설치와 히스토리 모드

```bash
npm install vue-router@4
```

라우터를 생성할 때는 먼저 URL 관리 방식(히스토리 모드)을 선택해야 합니다.

| 함수 | URL 예시 | 특징 및 사용 환경 |
| --- | --- | --- |
| `createWebHistory()` | `/projects/42/tasks` | HTML5 History API 사용. 가장 깔끔한 URL. **운영 서버에 SPA 폴백 설정 필요** |
| `createWebHashHistory()` | `/#/projects/42/tasks` | URL 해시(`#`) 사용. 정적 파일 호스팅만으로 동작하지만 SEO에 불리 |
| `createMemoryHistory()` | (브라우저 URL 미변경) | 메모리에 기록 유지. SSR 및 Vitest 단위 테스트 환경에 적합 |

> [!WARNING]
> `createWebHistory()`로 배포한 SPA에서 사용자가 `/projects/42`를 직접 새로고침하면 서버는 해당 경로의 정적 파일을 찾다가 404를 반환합니다. Nginx(`try_files $uri $uri/ /index.html;`)나 Netlify/Vercel 리라이트 규칙으로 모든 미일치 경로를 `index.html`로 포워딩해야 합니다.

---

## 9.2 TypeScript 타입 확장과 라우터 기본 설정

실무에서는 각 라우트에 `title`, `requiresAuth`, `roles`, `layout` 같은 메타 정보를 붙입니다. `vue-router` 모듈의 `RouteMeta` 인터페이스를 확장(module augmentation)하면 라우트 정의와 가드 양쪽에서 자동 완성과 타입 검사를 받을 수 있습니다.

```ts
// src/router/index.ts
import { createRouter, createWebHistory, type RouteRecordRaw } from 'vue-router'

declare module 'vue-router' {
  interface RouteMeta {
    title?: string
    requiresAuth?: boolean
    roles?: Array<'admin' | 'member' | 'viewer'>
    layout?: 'default' | 'auth'
  }
}

const routes: RouteRecordRaw[] = [
  {
    path: '/',
    name: 'home',
    component: () => import('@/views/HomeView.vue'),
    meta: { title: '대시보드', requiresAuth: true },
  },
  {
    path: '/login',
    name: 'login',
    component: () => import('@/views/LoginView.vue'),
    meta: { title: '로그인', layout: 'auth' },
  },
  {
    path: '/projects',
    name: 'projects',
    component: () => import('@/views/ProjectsLayout.vue'),
    meta: { requiresAuth: true },
    children: [
      {
        path: '',
        name: 'project-list',
        component: () => import('@/views/ProjectListView.vue'),
        meta: { title: '프로젝트 목록' },
      },
      {
        path: ':projectId(\\d+)', // 숫자만 매칭하는 정규식 제약
        name: 'project-detail',
        component: () => import('@/views/ProjectDetailView.vue'),
        props: true, // route.params.projectId를 컴포넌트 prop으로 자동 전달
        meta: { title: '프로젝트 상세' },
      },
    ],
  },
  {
    path: '/admin',
    name: 'admin',
    component: () => import('@/views/AdminView.vue'),
    meta: {
      title: '관리자 설정',
      requiresAuth: true,
      roles: ['admin'],
    },
  },
  {
    path: '/dashboard',
    redirect: { name: 'home' },
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('@/views/NotFoundView.vue'),
    meta: { title: '페이지를 찾을 수 없습니다' },
  },
]

export const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  scrollBehavior(to, _from, savedPosition) {
    if (savedPosition) return savedPosition
    if (to.hash) return { el: to.hash, behavior: 'smooth' }
    return { top: 0 }
  },
})
```

`src/main.ts`에서 앱에 라우터를 등록합니다.

```ts
// src/main.ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import { router } from './router'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.mount('#app')
```

> [!TIP]
> `component: () => import('@/views/AdminView.vue')` 형태의 **동적 import(지연 로딩)**를 사용하면 초기 번들 크기를 크게 줄일 수 있습니다. Vite가 각 라우트를 별도의 청크 파일로 자동 분할(Code Splitting)합니다.

---

## 9.3 동적 라우트와 컴포넌트 재사용 주의점

`/projects/1`에서 `/projects/2`로 이동할 때 두 경로는 모두 `ProjectDetailView.vue`를 렌더링합니다. Vue Router는 성능을 위해 **동일한 컴포넌트 인스턴스를 재사용**하므로 `onMounted`가 다시 실행되지 않습니다.

### `props: true`와 `watch` 조합

```vue
<!-- src/views/ProjectDetailView.vue -->
<script setup lang="ts">
import { computed, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const props = defineProps<{
  projectId: string
}>()

const route = useRoute()
const router = useRouter()

const numericId = computed(() => Number(props.projectId))
const activeTab = computed(() => (route.query.tab as string) ?? 'overview')

watch(
  numericId,
  (id) => {
    console.log(`프로젝트 #${id} 데이터 새로 불러오기`)
  },
  { immediate: true },
)

function changeTab(tab: string) {
  router.replace({
    query: { ...route.query, tab },
  })
}
</script>

<template>
  <article>
    <h1>프로젝트 #{{ numericId }}</h1>
    <nav>
      <button type="button" @click="changeTab('overview')">개요</button>
      <button type="button" @click="changeTab('tasks')">작업</button>
    </nav>
    <p>현재 탭: {{ activeTab }}</p>
  </article>
</template>
```

> [!NOTE]
> `router.push()`는 히스토리 스택에 새 항목을 추가해 '뒤로 가기'가 이전 탭으로 돌아갑니다. 필터/탭 전환처럼 뒤로 가기 이력을 지저분하게 만들고 싶지 않을 때는 `router.replace()`가 더 자연스럽습니다.

---

## 9.4 네비게이션 가드 실행 흐름

Vue Router 4의 가드는 라우트 전환 시 정해진 순서대로 실행됩니다.

```mermaid
flowchart TD
    A["네비게이션 트리거 (push / 링크 클릭)"] --> B["비활성화 컴포넌트: onBeforeRouteLeave"]
    B --> C["전역 가드: router.beforeEach"]
    C --> D["재사용 컴포넌트: onBeforeRouteUpdate"]
    D --> E["라우트 설정 가드: beforeEnter"]
    E --> F["비동기 라우트 컴포넌트 로드"]
    F --> G["전역 확인 가드: router.beforeResolve"]
    G --> H["네비게이션 확정"]
    H --> I["전역 후처리 훅: router.afterEach"]
```

### Vue Router 4의 권장 반환 방식

Vue Router 3(및 초기 4.x)에서 쓰던 세 번째 인자 `next()` 콜백은 실수로 두 번 호출하거나 호출을 빠뜨리는 버그가 잦아 **반환값 기반(return value) 방식**이 권장됩니다.

| 반환값 | 의미 |
| --- | --- |
| `undefined` 또는 `true` | 네비게이션 허용 (계속 진행) |
| `false` | 네비게이션 취소 (이전 URL 유지) |
| `'/login'` 또는 `{ name: 'login', query: { redirect: to.fullPath } }` | 지정한 위치로 리다이렉트 |

---

## 9.5 실전 인증·권한(RBAC) 가드 설계

`beforeEach`에서 로그인 여부와 역할(role)을 검사하고, `afterEach`에서 문서 제목(`document.title`)을 갱신하는 전형적인 실무 패턴입니다.

```ts
// src/router/guards.ts
import type { Router } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

export function setupRouterGuards(router: Router) {
  router.beforeEach(async (to) => {
    const authStore = useAuthStore()

    // 앱 최초 진입 시 세션 복구(예: /api/me 호출)가 완료될 때까지 대기
    if (!authStore.isInitialized) {
      await authStore.initialize()
    }

    // 1. 인증이 필요한 페이지에 비로그인으로 접근한 경우
    if (to.meta.requiresAuth && !authStore.isAuthenticated) {
      return {
        name: 'login',
        query: { redirect: to.fullPath },
      }
    }

    // 2. 이미 로그인한 사용자가 로그인 페이지로 진입한 경우
    if (to.name === 'login' && authStore.isAuthenticated) {
      return { name: 'home' }
    }

    // 3. 역할(RBAC) 권한 검사
    const allowedRoles = to.meta.roles
    if (allowedRoles?.length) {
      const userRole = authStore.user?.role
      if (!userRole || !allowedRoles.includes(userRole)) {
        return { name: 'home' }
      }
    }

    return true
  })

  router.afterEach((to) => {
    const appTitle = 'TeamFlow'
    document.title = to.meta.title ? `${to.meta.title} | ${appTitle}` : appTitle
  })

  router.onError((error, to) => {
    // 배포 직후 구버전 청크 해시가 사라져 동적 import가 실패한 경우 복구
    if (
      error.message.includes('Failed to fetch dynamically imported module') ||
      error.message.includes('Importing a module script failed')
    ) {
      window.location.assign(to.fullPath)
    }
  })
}
```

> [!TIP]
> **Store는 반드시 가드 함수 내부에서 호출하세요**: 파일 최상단에서 `const authStore = useAuthStore()`를 호출하면 `app.use(pinia)`가 실행되기 전이라 오류가 발생합니다. `router.beforeEach(() => { const authStore = useAuthStore() ... })`처럼 가드 내부에서 호출하면 안전합니다.

### 저장되지 않은 변경 사항 보호: `onBeforeRouteLeave`

폼을 수정하다가 실수로 다른 메뉴를 클릭했을 때 이탈 확인을 띄우는 예제입니다.

```ts
import { ref } from 'vue'
import { onBeforeRouteLeave } from 'vue-router'

const hasUnsavedChanges = ref(false)

onBeforeRouteLeave(() => {
  if (!hasUnsavedChanges.value) return true
  return window.confirm('저장되지 않은 변경 사항이 있습니다. 페이지를 나가시겠습니까?')
})
```

---

## 9.6 흔한 실수와 체크리스트

1. **무한 리다이렉트 루프**: `beforeEach`에서 `to.name === 'login'` 예외 처리를 누락하면 비로그인 사용자가 `/login` → `/login`으로 무한 리다이렉트됩니다.
2. **이름 없는 라우트로 리다이렉트 오타**: 문자열 경로(`'/projets'`) 대신 `name: 'project-list'` 같은 Named Route를 사용하면 경로 변경에도 강하고 오타를 줄일 수 있습니다.
3. **중첩 라우트에서 `<RouterView />` 누락**: `children`을 정의한 부모 컴포넌트(`ProjectsLayout.vue`) 내부에 `<RouterView />`가 없으면 자식 페이지가 화면에 나타나지 않습니다.
4. **지연 로딩 청크 404**: SPA 재배포 직후 열려 있던 탭에서 메뉴 이동 시 동적 import 실패가 발생할 수 있으므로 `router.onError`로 안전하게 새로고침 복구 전략을 두는 것이 좋습니다.

---

## 9.7 요약

- Vue Router 4는 SPA에서 URL과 컴포넌트를 매핑하며, 운영 환경에서는 대부분 `createWebHistory()`와 서버 폴백 설정을 조합합니다.
- `declare module 'vue-router'`로 `RouteMeta`를 확장하면 인증·권한·타이틀 메타데이터를 타입 안전하게 관리할 수 있습니다.
- `() => import(...)` 지연 로딩과 `scrollBehavior`는 실무 프로젝트의 기본 설정입니다.
- 네비게이션 가드는 **`next()` 콜백 대신 반환값(`true`, `false`, 위치 객체)**을 사용하며, Pinia 스토어는 반드시 가드 내부에서 호출합니다.
- 동적 라우트 파라미터가 바뀔 때 컴포넌트가 재사용되므로 `props: true`와 `watch` 또는 `onBeforeRouteUpdate`로 데이터를 다시 불러와야 합니다.

---

## 연습문제

1. **기본**: `/settings` 아래에 `profile`, `security`, `notifications` 3개의 중첩 라우트를 추가하고, `SettingsLayout.vue`에 `<RouterLink>` 탭 내비게이션과 활성 탭 스타일(`router-link-active`)을 적용해 보세요.
2. **인증 흐름**: 로그인 성공 후 `route.query.redirect`가 존재하면 해당 경로로 이동하되, 외부 URL(`https://evil.com`)로의 오픈 리다이렉트 취약점을 막기 위해 `'/'`로 시작하는 내부 경로만 허용하도록 검증 로직을 작성해 보세요.
3. **이탈 방지**: 폼 입력 값이 초기값과 달라졌을 때만 `onBeforeRouteLeave` 확인창이 뜨고, 동시에 브라우저 탭 닫기(`beforeunload`) 이벤트도 함께 감지하는 `useUnsavedGuard(isDirty)` Composable을 설계해 보세요.
4. **오류 처리**: 존재하지 않는 프로젝트 ID로 접근했을 때 `NotFoundView`로 이동시키는 `beforeEnter` 가드 또는 API 404 처리 흐름을 구현해 보세요.

---

[◀ 이전: 8장. Composables 로직 재사용 패턴](ch08-Composables로직재사용패턴.md) | [📖 목차](00-목차.md) | [다음: 10장. Pinia 전역 상태 관리 ▶](ch10-Pinia전역상태관리.md)
