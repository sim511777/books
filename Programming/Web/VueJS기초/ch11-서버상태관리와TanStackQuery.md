# 11장. 서버 상태 관리와 TanStack Query

[◀ 이전: 10장. Pinia 전역 상태 관리](ch10-Pinia전역상태관리.md) | [📖 목차](00-목차.md) | [다음: 12장. 폼 검증: VeeValidate와 Zod ▶](ch12-폼검증_VeeValidate와Zod.md)

---

8장에서 직접 만든 `useFetch`나 Pinia 스토어로 API를 호출하다 보면 곧 수많은 난제에 부딪힙니다. *“다른 탭에 다녀왔을 때 목록을 자동으로 최신화할까?”*, *“같은 요청을 두 컴포넌트가 동시에 보내면 중복 호출을 막을까?”*, *“수정 직후 목록 캐시를 어떻게 갱신할까?”* 이처럼 원격 서버가 원본 소유자(Source of Truth)인 비동기 데이터는 클라이언트 상태와 전혀 다른 방식으로 다루어야 합니다.

**TanStack Query(`@tanstack/vue-query` v5)**는 서버 상태의 캐싱, 백그라운드 재검증, 중복 요청 제거, 낙관적 업데이트, 무한 스크롤을 선언적으로 처리해 주는 사실상의 표준 라이브러리입니다.

---

## 11.1 클라이언트 상태 vs 서버 상태

| 특성 | 클라이언트 상태 (Pinia) | 서버 상태 (TanStack Query) |
| --- | --- | --- |
| 데이터 원본 위치 | 브라우저 메모리 | 원격 서버 / DB |
| 동기/비동기 | 동기적 읽기/쓰기 | 비동기 요청 필요 |
| 최신성 보장 | 항상 최신 | 시간이 지나면 오래됨(`stale`) |
| 다른 사용자에 의한 변경 | 없음 | 수시로 발생 가능 |
| 핵심 과제 | 컴포넌트 간 공유, 예측 가능한 갱신 | 캐싱, 중복 제거, 재시도, 무효화 |

---

## 11.2 설치와 전역 플러그인 설정

```bash
npm install @tanstack/vue-query
```

`src/main.ts`에서 `QueryClient`와 `VueQueryPlugin`을 등록합니다.

```ts
// src/main.ts
import { createApp } from 'vue'
import { QueryClient, VueQueryPlugin } from '@tanstack/vue-query'
import App from './App.vue'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60, // 1분 동안 데이터를 '신선(fresh)'한 상태로 유지
      gcTime: 1000 * 60 * 5, // 비활성 캐시를 5분 후 가비지 컬렉션 (v4의 cacheTime)
      retry: 1, // 실패 시 1회 자동 재시도
      refetchOnWindowFocus: true, // 브라우저 탭 복귀 시 stale 데이터 자동 갱신
    },
  },
})

const app = createApp(App)
app.use(VueQueryPlugin, { queryClient })
app.mount('#app')
```

> [!NOTE]
> **TanStack Query v5 주요 변경 사항**: v4의 `cacheTime`은 **`gcTime`**으로 이름이 바뀌었고, 초기 로딩을 의미하던 `isLoading`은 v5에서 **`isPending`**(아직 데이터가 없음)과 **`isFetching`**(백그라운드 요청 포함)으로 명확히 분리되었습니다. (`isLoading`은 이제 `isPending && isFetching`의 별칭입니다.)

---

## 11.3 Query Key 설계: 팩토리 패턴

TanStack Query는 **Query Key 배열**로 캐시를 식별하고 무효화합니다. 문자열을 곳곳에 하드코딩하는 대신, 키 팩토리 객체를 한곳에 모아 관리하면 오타와 캐시 불일치를 크게 줄일 수 있습니다.

```ts
// src/api/queryKeys.ts
export interface ProjectFilter {
  status?: 'active' | 'archived'
  search?: string
  page?: number
}

export const projectKeys = {
  all: ['projects'] as const,
  lists: () => [...projectKeys.all, 'list'] as const,
  list: (filter: ProjectFilter) => [...projectKeys.lists(), filter] as const,
  details: () => [...projectKeys.all, 'detail'] as const,
  detail: (id: number) => [...projectKeys.details(), id] as const,
}
```

이 계층 구조 덕분에 다음과 같이 정밀하게 캐시를 무효화할 수 있습니다.

- `projectKeys.all` 무효화 → 모든 프로젝트 목록 + 상세 캐시 갱신
- `projectKeys.lists()` 무효화 → 모든 필터 조합의 목록 캐시만 갱신
- `projectKeys.detail(42)` 무효화 → 42번 프로젝트 상세 캐시만 갱신

### 캐시 라이프사이클

```mermaid
flowchart LR
    A["요청 시작 (isPending)"] --> B["Fresh (staleTime 이내)"]
    B -->|"staleTime 경과"| C["Stale (재검증 대상)"]
    C -->|"탭 포커스 / 마운트 / invalidate"| D["Background Refetch (isFetching)"]
    D --> B
    C -->|"구독 컴포넌트 0개"| E["Inactive"]
    E -->|"gcTime 경과"| F["캐시 삭제 (GC)"]
```

---

## 11.4 `useQuery`로 반응형 목록 조회하기

Query Key 안에 `ref`나 `computed`를 그대로 넣으면, 필터나 페이지가 바뀔 때마다 TanStack Query가 자동으로 새 데이터를 가져옵니다.

```ts
// src/composables/queries/useProjectsQuery.ts
import { type MaybeRefOrGetter, computed, toValue } from 'vue'
import { keepPreviousData, useQuery } from '@tanstack/vue-query'
import { type ProjectFilter, projectKeys } from '@/api/queryKeys'

export interface Project {
  id: number
  title: string
  status: 'active' | 'archived'
  updatedAt: string
}

export interface ProjectListResponse {
  items: Project[]
  total: number
}

async function fetchProjects(filter: ProjectFilter, signal: AbortSignal) {
  const params = new URLSearchParams()
  if (filter.status) params.set('status', filter.status)
  if (filter.search) params.set('search', filter.search)
  if (filter.page) params.set('page', String(filter.page))

  const res = await fetch(`/api/projects?${params.toString()}`, { signal })
  if (!res.ok) throw new Error(`프로젝트 목록 조회 실패 (HTTP ${res.status})`)
  return (await res.json()) as ProjectListResponse
}

export function useProjectsQuery(filter: MaybeRefOrGetter<ProjectFilter>) {
  const resolvedFilter = computed(() => toValue(filter))

  return useQuery({
    queryKey: computed(() => projectKeys.list(resolvedFilter.value)),
    queryFn: ({ signal }) => fetchProjects(resolvedFilter.value, signal),
    placeholderData: keepPreviousData, // 페이지 전환 시 깜빡임 없이 이전 데이터 유지
  })
}
```

컴포넌트에서는 `isPending`, `isFetching`, `isError`, `data`만 선언적으로 렌더링합니다.

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { useProjectsQuery } from '@/composables/queries/useProjectsQuery'

const page = ref(1)
const status = ref<'active' | 'archived'>('active')

const { data, isPending, isFetching, isError, error } = useProjectsQuery(() => ({
  status: status.value,
  page: page.value,
}))
</script>

<template>
  <section>
    <p v-if="isPending">초기 데이터를 불러오는 중...</p>
    <p v-else-if="isError" role="alert">{{ error?.message }}</p>

    <div v-else>
      <small v-if="isFetching">최신 데이터 확인 중...</small>
      <ul>
        <li v-for="project in data?.items" :key="project.id">
          {{ project.title }} ({{ project.status }})
        </li>
      </ul>
      <button type="button" :disabled="page <= 1" @click="page--">이전</button>
      <span>{{ page }}페이지</span>
      <button type="button" @click="page++">다음</button>
    </div>
  </section>
</template>
```

> [!TIP]
> `queryFn: ({ signal }) => fetch(..., { signal })`처럼 TanStack Query가 넘겨주는 `signal`을 `fetch`에 전달하면, 필터가 빠르게 바뀔 때 이전 요청을 자동으로 취소해 줍니다.

---

## 11.5 `useMutation`과 캐시 무효화

데이터를 생성·수정·삭제할 때는 `useMutation`을 사용하고, 성공 시 `queryClient.invalidateQueries()`로 관련 캐시를 무효화해 화면을 최신 상태로 동기화합니다.

```ts
// src/composables/queries/useCreateProjectMutation.ts
import { useMutation, useQueryClient } from '@tanstack/vue-query'
import { projectKeys } from '@/api/queryKeys'
import type { Project } from './useProjectsQuery'

export interface CreateProjectPayload {
  title: string
  status?: 'active' | 'archived'
}

export function useCreateProjectMutation() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (payload: CreateProjectPayload) => {
      const res = await fetch('/api/projects', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      })
      if (!res.ok) throw new Error('프로젝트 생성에 실패했습니다.')
      return (await res.json()) as Project
    },
    onSuccess: () => {
      // 모든 프로젝트 목록 캐시를 무효화해 자동 재조회 유도
      return queryClient.invalidateQueries({ queryKey: projectKeys.lists() })
    },
  })
}
```

### 낙관적 업데이트(Optimistic Update)

좋아요 토글이나 할 일 완료 체크처럼 즉각적인 반응이 중요한 UI에서는 서버 응답을 기다리기 전에 캐시를 먼저 수정하고, 실패하면 이전 스냅샷으로 롤백합니다.

```ts
// src/composables/queries/useRenameProjectMutation.ts
import { useMutation, useQueryClient } from '@tanstack/vue-query'
import { projectKeys } from '@/api/queryKeys'
import type { Project } from './useProjectsQuery'

export function useRenameProjectMutation(projectId: number) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (newTitle: string) => {
      const res = await fetch(`/api/projects/${projectId}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ title: newTitle }),
      })
      if (!res.ok) throw new Error('이름 변경 실패')
      return (await res.json()) as Project
    },
    onMutate: async (newTitle) => {
      const detailKey = projectKeys.detail(projectId)
      await queryClient.cancelQueries({ queryKey: detailKey })

      const previous = queryClient.getQueryData<Project>(detailKey)
      if (previous) {
        queryClient.setQueryData<Project>(detailKey, {
          ...previous,
          title: newTitle,
        })
      }

      return { previous }
    },
    onError: (_err, _newTitle, context) => {
      if (context?.previous) {
        queryClient.setQueryData(projectKeys.detail(projectId), context.previous)
      }
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: projectKeys.detail(projectId) })
      queryClient.invalidateQueries({ queryKey: projectKeys.lists() })
    },
  })
}
```

---

## 11.6 `useInfiniteQuery`로 무한 스크롤 구현

커서 기반 페이지네이션 API는 `useInfiniteQuery`를 사용하면 간단하게 구현할 수 있습니다.

```ts
import { useInfiniteQuery } from '@tanstack/vue-query'

interface FeedPage {
  items: Array<{ id: number; message: string }>
  nextCursor: string | null
}

export function useActivityFeedQuery() {
  return useInfiniteQuery({
    queryKey: ['activities', 'infinite'],
    initialPageParam: null as string | null,
    queryFn: async ({ pageParam, signal }) => {
      const url = pageParam
        ? `/api/activities?cursor=${encodeURIComponent(pageParam)}`
        : '/api/activities'
      const res = await fetch(url, { signal })
      if (!res.ok) throw new Error('활동 로그 조회 실패')
      return (await res.json()) as FeedPage
    },
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
  })
}
```

`data.value?.pages.flatMap((page) => page.items)`로 모든 페이지를 평탄화해 렌더링하고, `hasNextPage`가 참일 때 `fetchNextPage()`를 호출합니다.

---

## 11.7 흔한 실수와 모범 사례

| 흔한 실수 | 원인 및 결과 | 해결 방법 |
| --- | --- | --- |
| `queryKey`에 `.value`를 미리 풀어 넣음 | 필터가 바뀌어도 키가 고정되어 재조회되지 않음 | `computed(() => [...])` 또는 `ref` 자체를 키에 포함 |
| `useQuery` 응답을 Pinia에 그대로 복사 | 두 곳에 캐시가 생겨 동기화 버그 발생 | 서버 데이터는 TanStack Query를 단일 출처로 유지 |
| 조건부 호출을 `if`문으로 감쌈 | Composable 규칙 위반 및 반응성 상실 | 항상 호출하되 `enabled: computed(() => Boolean(id.value))` 옵션 사용 |
| `staleTime`을 기본값 `0`으로 방치 | 컴포넌트 전환마다 불필요한 재요청 폭주 | 데이터 특성에 맞춰 30초~5분 등 합리적 `staleTime` 설정 |

---

## 11.8 요약

- **TanStack Query v5**는 서버 상태를 클라이언트 상태(Pinia)와 분리해 캐싱·재검증·중복 제거·오류 재시도를 자동화합니다.
- Query Key는 **팩토리 객체**(`projectKeys`)로 계층화해 정밀한 캐시 무효화를 구현합니다.
- 반응형 필터나 ID는 `queryKey`에 `computed`/`ref`로 전달하고, 조건부 실행은 `enabled` 옵션을 사용합니다.
- v5에서는 `cacheTime` 대신 `gcTime`, 페이지 전환 유지에는 `placeholderData: keepPreviousData`를 사용합니다.
- 변경 작업은 `useMutation` + `invalidateQueries`를 기본으로 하되, 빠른 UX가 필요한 곳에는 `onMutate`/`onError`/`onSettled` 낙관적 업데이트를 적용합니다.

---

## 연습문제

1. **기본**: 특정 프로젝트 상세 정보를 조회하는 `useProjectDetailQuery(projectId: MaybeRefOrGetter<number | null>)`를 작성하고, `projectId`가 `null`이거나 `0` 이하일 때는 요청을 보내지 않도록 `enabled` 옵션을 설정해 보세요.
2. **검색 연동**: 8장의 `useDebouncedRef`와 `useProjectsQuery`를 조합해, 검색어 입력이 멈춘 뒤 300ms 후에 목록을 조회하는 검색 UI를 구현해 보세요.
3. **낙관적 업데이트**: 할 일 완료 상태(`completed: boolean`)를 토글하는 `useToggleTodoMutation`에 낙관적 업데이트와 실패 시 롤백 로직을 추가해 보세요.
4. **무한 스크롤**: `IntersectionObserver`를 사용하는 `useIntersectionObserver` 또는 버튼 클릭을 `useActivityFeedQuery`의 `fetchNextPage`와 연결해 추가 페이지를 불러와 보세요.

---

[◀ 이전: 10장. Pinia 전역 상태 관리](ch10-Pinia전역상태관리.md) | [📖 목차](00-목차.md) | [다음: 12장. 폼 검증: VeeValidate와 Zod ▶](ch12-폼검증_VeeValidate와Zod.md)
