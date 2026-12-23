# 13장. 라우팅 - React Router

[◀ 이전: 12장. 서버 상태와 TanStack Query](ch12-서버상태와TanStackQuery.md) | [📖 목차](00-목차.md) | [다음: 14장. 폼과 검증 - RHF와 Zod ▶](ch14-폼과검증_RHF와Zod.md)

---

## 학습 목표

- React Router v7의 라이브러리 모드(Library Mode)와 `createBrowserRouter` 설정 방식을 이해한다.
- 중첩 라우트(Nested Routes)와 `Outlet`으로 공통 레이아웃 구조를 설계할 수 있다.
- 동적 파라미터(`useParams`)와 쿼리 스트링(`useSearchParams`)을 타입 안전하게 다룰 수 있다.
- 인증 상태에 따라 접근을 제어하는 보호 라우트(Protected Routes)를 구현할 수 있다.
- `lazy` 라우트 코드 스플리팅과 `ErrorBoundary`로 초기 번들 크기와 오류 복구 경험을 개선할 수 있다.

---

## 13.1 React Router v7과 라이브러리 모드

React Router v7은 기존 React Router v6와 Remix의 기능이 통합된 버전으로, 크게 **프레임워크 모드(Framework Mode)**와 **라이브러리 모드(Library Mode)**를 제공한다. Vite 기반의 순수 SPA에 라우팅만 도입하거나 TanStack Query와 함께 클라이언트 중심 아키텍처를 구성할 때는 **라이브러리 모드**가 가장 깔끔하고 유연하다.

```bash
npm install react-router
```

> **참고**: React Router v7부터는 브라우저 환경에서도 `react-router-dom` 대신 통합 패키지인 `react-router`에서 `createBrowserRouter`, `RouterProvider`, `Link`, `Outlet`, `useParams`, `useSearchParams` 등을 직접 import한다.

### 기본 라우터 구성

```tsx
// src/router.tsx
import { createBrowserRouter } from 'react-router';
import { RootLayout } from './layouts/RootLayout';
import { HomePage } from './pages/HomePage';
import { NotFoundPage } from './pages/NotFoundPage';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      { index: true, element: <HomePage /> },
      { path: '*', element: <NotFoundPage /> },
    ],
  },
]);
```

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { RouterProvider } from 'react-router';
import { router } from './router';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>
);
```

---

## 13.2 중첩 라우트(Nested Routes)와 `Outlet`

대부분의 웹 애플리케이션은 헤더, 내비게이션, 사이드바 같은 공통 레이아웃을 유지한 채 본문 영역만 교체한다. React Router의 중첩 라우트는 URL 계층 구조와 컴포넌트 트리를 1:1로 매핑한다.

```tsx
// src/layouts/RootLayout.tsx
import { NavLink, Outlet } from 'react-router';

export function RootLayout() {
  return (
    <div className="app-shell">
      <header>
        <nav aria-label="주요 메뉴">
          <NavLink
            to="/"
            end
            className={({ isActive }) => (isActive ? 'active' : undefined)}
          >
            홈
          </NavLink>
          <NavLink
            to="/projects"
            className={({ isActive }) => (isActive ? 'active' : undefined)}
          >
            프로젝트
          </NavLink>
          <NavLink
            to="/settings"
            className={({ isActive }) => (isActive ? 'active' : undefined)}
          >
            설정
          </NavLink>
        </nav>
      </header>

      <main>
        {/* 일치하는 자식 라우트 컴포넌트가 이 위치에 렌더링됨 */}
        <Outlet />
      </main>
    </div>
  );
}
```

- `NavLink`는 현재 경로와 일치하면 `aria-current="page"` 속성을 자동으로 부여해 접근성에도 유리하다.
- 루트 경로(`/`)의 `NavLink`에는 `end` prop을 붙여 하위 경로(`/projects`)에서도 활성화되는 것을 막는다.
- 자식 라우트 중 `index: true`인 항목은 부모 경로(`/projects`)에 정확히 일치할 때 기본 본문으로 렌더링된다.

### 레이아웃 간 컨텍스트 공유 (`useOutletContext`)

부모 레이아웃이 자식 라우트에게 소량의 데이터를 전달할 때는 `Outlet`의 `context` prop을 활용할 수 있다.

```tsx
// src/layouts/ProjectLayout.tsx
import { Outlet, useOutletContext } from 'react-router';

export interface ProjectLayoutContext {
  workspaceName: string;
}

export function ProjectLayout() {
  const context: ProjectLayoutContext = { workspaceName: '모던 웹 팀' };
  return (
    <div>
      <aside>워크스페이스: {context.workspaceName}</aside>
      <Outlet context={context} />
    </div>
  );
}

export function useProjectLayoutContext() {
  return useOutletContext<ProjectLayoutContext>();
}
```

---

## 13.3 동적 파라미터(`useParams`)와 쿼리 스트링(`useSearchParams`)

### 동적 라우트 파라미터

`/projects/:projectId`처럼 가변 세그먼트를 정의하고 `useParams`로 값을 읽는다. TypeScript에서 파라미터 값은 항상 `string | undefined`로 취급해 런타임에 방어적으로 검증하는 것이 안전하다.

```tsx
// src/pages/ProjectDetailPage.tsx
import { Link, useParams } from 'react-router';

export function ProjectDetailPage() {
  const { projectId } = useParams<{ projectId: string }>();
  const numericId = Number(projectId);

  if (!projectId || !Number.isInteger(numericId) || numericId <= 0) {
    return (
      <section role="alert">
        <h1>유효하지 않은 프로젝트 ID입니다.</h1>
        <Link to="/projects">프로젝트 목록으로 돌아가기</Link>
      </section>
    );
  }

  return (
    <article>
      <h1>프로젝트 #{numericId}</h1>
      <p>이곳에 TanStack Query로 조회한 프로젝트 상세 정보를 표시합니다.</p>
    </article>
  );
}
```

### 쿼리 스트링(`useSearchParams`)으로 상태 동기화하기

검색어, 정렬 기준, 페이지 번호처럼 **새로고침하거나 링크를 공유했을 때 그대로 복원되어야 하는 UI 상태**는 `useState`가 아니라 URL Search Params에 저장한다.

```tsx
// src/pages/ProjectListPage.tsx
import { Link, useSearchParams } from 'react-router';

type SortKey = 'latest' | 'name';

function parseSort(value: string | null): SortKey {
  return value === 'name' ? 'name' : 'latest';
}

export function ProjectListPage() {
  const [searchParams, setSearchParams] = useSearchParams();

  const query = searchParams.get('q') ?? '';
  const sort = parseSort(searchParams.get('sort'));
  const page = Math.max(1, Number(searchParams.get('page') ?? '1') || 1);

  const updateParams = (patch: Record<string, string | null>) => {
    setSearchParams(
      (prev) => {
        const next = new URLSearchParams(prev);
        for (const [key, value] of Object.entries(patch)) {
          if (value === null || value === '') {
            next.delete(key);
          } else {
            next.set(key, value);
          }
        }
        return next;
      },
      { replace: true } // 타이핑/필터 변경 시 브라우저 히스토리 오염 방지
    );
  };

  return (
    <section>
      <h1>프로젝트 목록</h1>

      <div>
        <label htmlFor="project-search">검색</label>
        <input
          id="project-search"
          type="search"
          value={query}
          placeholder="프로젝트 이름..."
          onChange={(e) => updateParams({ q: e.target.value, page: '1' })}
        />

        <label htmlFor="project-sort">정렬</label>
        <select
          id="project-sort"
          value={sort}
          onChange={(e) => updateParams({ sort: e.target.value, page: '1' })}
        >
          <option value="latest">최신순</option>
          <option value="name">이름순</option>
        </select>
      </div>

      <p>
        현재 조건: 검색어="{query || '없음'}", 정렬={sort}, 페이지={page}
      </p>

      <ul>
        <li>
          <Link to="/projects/101">디자인 시스템 구축</Link>
        </li>
      </ul>
    </section>
  );
}
```

> **Tip**: `setSearchParams`에 함수를 전달할 때는 반드시 `new URLSearchParams(prev)`로 복사본을 만들어 수정하고 반환해야 React가 변경을 감지한다.

---

## 13.4 보호 라우트(Protected Routes)

인증된 사용자만 접근할 수 있는 페이지(`/settings`, `/admin` 등)는 경로가 없는 레이아웃 라우트(Pathless Layout Route)로 감싸면 선언적으로 관리할 수 있다.

```tsx
// src/components/ProtectedRoute.tsx
import { Navigate, Outlet, useLocation } from 'react-router';
import { useAuthStore } from '../stores/authStore';

export function ProtectedRoute() {
  const isAuthenticated = useAuthStore((s) => s.isAuthenticated);
  const location = useLocation();

  if (!isAuthenticated) {
    // 로그인 후 원래 가려던 페이지로 복귀할 수 있도록 state에 현재 location 저장
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <Outlet />;
}
```

로그인 페이지에서는 `location.state?.from`을 읽어 안전하게 리다이렉트한다.

```tsx
// src/pages/LoginPage.tsx
import { type Location, useLocation, useNavigate } from 'react-router';
import { useAuthStore } from '../stores/authStore';

interface LocationState {
  from?: Location;
}

export function LoginPage() {
  const login = useAuthStore((s) => s.login);
  const navigate = useNavigate();
  const location = useLocation();
  const state = location.state as LocationState | null;

  const handleLogin = () => {
    login({ id: 'u1', name: '김지민' });
    const destination = state?.from?.pathname ?? '/';
    navigate(destination, { replace: true });
  };

  return (
    <section>
      <h1>로그인</h1>
      <button type="button" onClick={handleLogin}>
        로그인하기
      </button>
    </section>
  );
}
```

---

## 13.5 Lazy 라우트 코드 스플리팅과 에러 경계

모든 페이지 컴포넌트를 정적으로 `import`하면 초기 JavaScript 번들이 커져 첫 화면 로딩이 느려진다. React Router v7의 `lazy` 속성을 사용하면 해당 라우트에 진입할 때만 청크(chunk)를 내려받는다.

```tsx
// src/router.tsx
import { createBrowserRouter } from 'react-router';
import { RootLayout } from './layouts/RootLayout';
import { ProjectLayout } from './layouts/ProjectLayout';
import { ProtectedRoute } from './components/ProtectedRoute';
import { RouteErrorFallback } from './components/RouteErrorFallback';
import { HomePage } from './pages/HomePage';
import { LoginPage } from './pages/LoginPage';
import { NotFoundPage } from './pages/NotFoundPage';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    errorElement: <RouteErrorFallback />,
    children: [
      { index: true, element: <HomePage /> },
      { path: 'login', element: <LoginPage /> },
      {
        path: 'projects',
        element: <ProjectLayout />,
        children: [
          {
            index: true,
            lazy: async () => {
              const { ProjectListPage } = await import('./pages/ProjectListPage');
              return { Component: ProjectListPage };
            },
          },
          {
            path: ':projectId',
            lazy: async () => {
              const { ProjectDetailPage } = await import('./pages/ProjectDetailPage');
              return { Component: ProjectDetailPage };
            },
          },
        ],
      },
      {
        // 경로 없는 보호 레이아웃 라우트
        element: <ProtectedRoute />,
        children: [
          {
            path: 'settings',
            lazy: async () => {
              const { SettingsPage } = await import('./pages/SettingsPage');
              return { Component: SettingsPage };
            },
          },
        ],
      },
      { path: '*', element: <NotFoundPage /> },
    ],
  },
]);
```

```tsx
// src/components/RouteErrorFallback.tsx
import { isRouteErrorResponse, Link, useRouteError } from 'react-router';

export function RouteErrorFallback() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <section role="alert">
        <h1>
          {error.status} {error.statusText}
        </h1>
        <p>{typeof error.data === 'string' ? error.data : '요청을 처리할 수 없습니다.'}</p>
        <Link to="/">홈으로 이동</Link>
      </section>
    );
  }

  const message = error instanceof Error ? error.message : '알 수 없는 오류가 발생했습니다.';

  return (
    <section role="alert">
      <h1>문제가 발생했습니다</h1>
      <p>{message}</p>
      <Link to="/">홈으로 이동</Link>
    </section>
  );
}
```

### 라우트별 `hydrateFallbackElement`

데이터 라우터에서 `lazy` 청크를 처음 받아오는 동안 보여줄 스켈레톤 UI는 루트 또는 각 라우트의 `HydrateFallback`으로 지정할 수 있다. 또한 Vite로 빌드하면 다음과 같이 라우트별 청크가 자동 분리된다.

```text
dist/assets/index-B9x2kL.js              142.30 kB │ gzip: 46.12 kB
dist/assets/ProjectListPage-D4f8mP.js      6.42 kB │ gzip:  2.71 kB
dist/assets/ProjectDetailPage-C1n7qR.js    4.18 kB │ gzip:  1.89 kB
dist/assets/SettingsPage-A8z3vT.js         9.54 kB │ gzip:  3.65 kB
```

---

## 13.6 흔한 실수와 모범 사례

### 피해야 할 안티패턴

1. **내부 페이지 이동에 `<a href="...">` 사용**: 전체 브라우저 리로드가 발생해 Zustand/TanStack Query 캐시가 모두 초기화된다. 반드시 `<Link>` 또는 `<NavLink>`를 사용한다.
2. **보호 라우트만으로 보안이 끝난다고 생각하기**: 클라이언트 라우팅 가드는 UX 최적화일 뿐이다. 실제 API 권한 검증은 반드시 서버에서 수행해야 한다.
3. **절대 경로와 상대 경로 혼용**: 중첩 라우트 내부에서 `to="edit"`(상대)와 `to="/edit"`(절대)는 완전히 다른 경로를 가리킨다.
4. **리다이렉트 시 `replace` 누락**: 로그인 페이지로 리다이렉트할 때 `replace`를 생략하면 뒤로가기 버튼을 눌렀을 때 다시 리다이렉트되는 무한 루프에 빠진다.

### 실무 모범 사례

- URL은 **상태의 저장소**로 적극 활용한다(필터, 탭, 페이지, 정렬).
- 라우트 정의 파일(`router.tsx`)에서 인증 경계(`ProtectedRoute`), 에러 경계(`errorElement`), 코드 스플리팅(`lazy`)이 한눈에 보이도록 구조화한다.
- 외부 리다이렉트 파라미터를 쓸 때는 오픈 리다이렉트 취약점을 막기 위해 `pathname.startsWith('/') && !pathname.startsWith('//')` 검증을 거친다.

---

## 요약

- React Router v7 라이브러리 모드는 `react-router` 단일 패키지와 `createBrowserRouter`로 구성한다.
- 중첩 라우트와 `Outlet`으로 공통 레이아웃과 URL 계층을 깔끔하게 일치시킨다.
- 동적 파라미터(`useParams`)는 런타임에 검증하고, 공유 가능한 필터/페이지 상태는 `useSearchParams`에 저장한다.
- Pathless 레이아웃 라우트(`ProtectedRoute`)와 `Navigate`의 `state` 옵션으로 로그인 후 복귀 흐름을 구현한다.
- `lazy` 라우트 스플리팅과 `errorElement`로 초기 로딩 성능과 장애 복구성을 동시에 확보한다.

---

## 연습문제

1. **권한 기반 보호 라우트**: `ProtectedRoute`를 확장해 `allowedRoles: ('USER' | 'ADMIN')[]` prop을 받고, 로그인은 했으나 권한이 부족하면 `403 접근 거부` 페이지(`/forbidden`)로 리다이렉트하도록 수정하라.
2. **탭 상태의 URL 동기화**: `ProjectDetailPage` 아래에 `overview`, `tasks`, `members` 3개의 중첩 탭 라우트를 만들고, `NavLink`와 `Outlet`으로 탭 전환을 구현하라.
3. **검색 파라미터 훅 작성**: `useSearchParams`를 감싼 재사용 커스텀 훅 `useQueryParams()`를 만들어 숫자·문자열·불리언 값을 안전하게 읽고, 빈 값일 때는 URL에서 자동 삭제하도록 구현하라.
4. **빌드 청크 확인**: `SettingsPage`를 정적 import했을 때와 `lazy`로 분리했을 때 `npm run build` 결과의 메인 번들 크기를 비교하고, 어떤 페이지부터 분리하는 것이 효과적인지 정리하라.

---

[◀ 이전: 12장. 서버 상태와 TanStack Query](ch12-서버상태와TanStackQuery.md) | [📖 목차](00-목차.md) | [다음: 14장. 폼과 검증 - RHF와 Zod ▶](ch14-폼과검증_RHF와Zod.md)
