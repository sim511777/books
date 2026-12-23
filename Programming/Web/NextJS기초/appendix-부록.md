# 부록: 빠른 참조와 마이그레이션 가이드

[◀ 이전: 18장. 실전 프로젝트: 풀스택 블로그](ch18-실전프로젝트_풀스택블로그.md) | [📖 목차](00-목차.md)

---

실무에서 자주 확인해야 하는 App Router 파일 규약, Next.js 15 주요 변경 사항, CLI 명령어, 트러블슈팅 체크리스트, 공식 참고 자료를 한곳에 정리했습니다.

---

## A. App Router 파일 규약 치트시트

| 파일명 | 역할 | 비고 |
| :--- | :--- | :--- |
| `layout.tsx` | 하위 세그먼트가 공유하는 레이아웃 | 내비게이션 시 상태 유지, 리렌더링 안 됨 |
| `page.tsx` | 경로의 고유 UI, 공개 접근 가능 엔드포인트 | `params`, `searchParams`는 Promise (Next.js 15) |
| `loading.tsx` | `Suspense` 기반 스트리밍 로딩 폴백 | `page.tsx`와 형제 레이아웃을 감쌈 |
| `error.tsx` | 런타임 에러 바운더리 | 반드시 `'use client'` 필수 |
| `global-error.tsx` | 루트 레이아웃 에러 바운더리 | `<html>`, `<body>`를 직접 포함해야 함 |
| `not-found.tsx` | `notFound()` 호출 또는 미매칭 경로 UI | HTTP 404 상태 반환 |
| `template.tsx` | 내비게이션마다 새로 마운트되는 래퍼 | 애니메이션·페이지별 상태 초기화용 |
| `route.ts` | Web `Request`/`Response` 기반 API 핸들러 | 같은 폴더에 `page.tsx`와 공존 불가 |
| `default.tsx` | Parallel Routes(`@slot`)의 폴백 UI | 하드 내비게이션 시 404 방지 |
| `middleware.ts` | 프로젝트 루트(또는 `src/`)의 요청 인터셉터 | Node API 사용 제한 (Edge 호환) |

### 특수 메타데이터 파일

| 파일명 | 생성 결과 |
| :--- | :--- |
| `favicon.ico` / `icon.tsx` | 파비콘 및 앱 아이콘 |
| `opengraph-image.tsx` | 동적 Open Graph 이미지 (`ImageResponse`) |
| `robots.ts` | `/robots.txt` |
| `sitemap.ts` | `/sitemap.xml` |
| `manifest.ts` | `/manifest.webmanifest` |

### Route Segment Config 옵션

```typescript
export const dynamic = 'auto' | 'force-dynamic' | 'error' | 'force-static';
export const revalidate = false | 0 | 60; // 초 단위 ISR
export const fetchCache = 'auto' | 'default-cache' | 'force-no-store';
export const runtime = 'nodejs' | 'edge';
export const maxDuration = 30; // 서버리스 함수 최대 실행 시간(초)
```

---

## B. Next.js 14 → 15 주요 변경 사항 (마이그레이션 체크리스트)

1. **비동기 Request APIs (`Promise` 전환)**
   - `cookies()`, `headers()`, `draftMode()`가 비동기 함수가 되었습니다.
   - `page.tsx`, `layout.tsx`, `route.ts`, `generateMetadata`의 `params`와 `searchParams`도 `await`해야 합니다.
   ```tsx
   // Next.js 15
   export default async function Page({
     params,
     searchParams,
   }: {
     params: Promise<{ slug: string }>;
     searchParams: Promise<{ q?: string }>;
   }) {
     const { slug } = await params;
     const { q } = await searchParams;
     return <div>{slug} - {q}</div>;
   }
   ```

2. **기본 캐싱 시맨틱 변경 (Opt-in Caching)**
   - `fetch()` 요청이 기본적으로 캐시되지 않습니다(`cache: 'no-store'`와 동일). 캐싱이 필요하면 `{ cache: 'force-cache' }` 또는 `{ next: { revalidate: 60, tags: ['posts'] } }`를 명시하세요.
   - `GET` Route Handler도 기본적으로 동적 실행됩니다. 정적 캐싱이 필요하면 `export const dynamic = 'force-static'`을 지정하세요.
   - 클라이언트 라우터 캐시(`page` 세그먼트)의 기본 `staleTime`이 `0`으로 변경되었습니다.

3. **React 19 지원 및 `next/form` 추가**
   - `useActionState`가 `react`에서 제공됩니다(`react-dom`의 `useFormState` 대체).
   - `<Form>` 컴포넌트(`next/form`)로 검색 폼의 프리페칭·클라이언트 내비게이션을 간단히 처리할 수 있습니다.

4. **`next.config.ts` 네이티브 지원**
   - `next.config.mjs` 대신 TypeScript 기반 `next.config.ts`를 사용할 수 있습니다.

5. **자동 마이그레이션 Codemod**
   ```bash
   npx @next/codemod@canary upgrade latest
   ```

---

## C. Next.js CLI 빠른 참조

| 명령어 | 설명 |
| :--- | :--- |
| `npx next dev --turbopack` | Turbopack 기반 로컬 개발 서버 실행 (빠른 HMR) |
| `npx next build` | 프로덕션 최적화 빌드 (타입/린트 검사 포함) |
| `npx next start -p 3000 -H 0.0.0.0` | 프로덕션 서버 실행 |
| `npx next lint` | ESLint 검사 실행 |
| `npx next info` | Node/Next/React 버전 및 환경 정보 출력 (이슈 리포트용) |
| `npx next typegen` | typedRoutes용 타입 정의 생성 |

---

## D. 자주 겪는 트러블슈팅

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `useSearchParams() should be wrapped in a suspense boundary` | 정적 프리렌더링 중 `useSearchParams()`가 `<Suspense>` 밖에 위치 | 해당 클라이언트 컴포넌트를 `<Suspense fallback={...}>`로 감싸기 |
| `Hydration failed because the server rendered HTML didn't match the client` | `Date.now()`, `Math.random()`, `window` 분기, 잘못된 HTML 중첩(`p` 안의 `div`) | 클라이언트 전용 값은 `useEffect` 이후 렌더링, HTML 중첩 구조 수정 |
| `Only plain objects can be passed to Client Components from Server Components` | `Date`, `Map`, `Set`, 클래스 인스턴스를 props로 전달 | 문자열(ISO 날짜) 또는 일반 객체(DTO)로 직렬화하여 전달 |
| `Dynamic server usage: Route couldn't be rendered statically` | 정적 경로에서 `cookies()`/`headers()`/`no-store` 사용 | 의도된 동적 페이지라면 `export const dynamic = 'force-dynamic'` 선언 |
| Docker 빌드 후 CSS/이미지가 404 | `output: 'standalone'`에서 `public/`과 `.next/static/` 복사 누락 | Dockerfile runner 스테이지에서 두 폴더를 명시적으로 `COPY` |
| Server Action 호출 시 `Invalid Server Actions request` | 리버스 프록시에서 `Host`/`X-Forwarded-Host` 헤더 불일치 | 프록시 헤더 전달 확인 또는 `experimental.serverActions.allowedOrigins` 설정 |

---

## E. 추천 참고 자료

- **Next.js 공식 문서 (App Router)**: https://nextjs.org/docs/app
- **Next.js 15 업그레이드 가이드**: https://nextjs.org/docs/app/building-your-application/upgrading/version-15
- **React 19 공식 문서**: https://react.dev
- **Drizzle ORM 문서**: https://orm.drizzle.team/docs/overview
- **Vitest 공식 문서**: https://vitest.dev
- **Playwright 공식 문서**: https://playwright.dev/docs/intro
- **web.dev Core Web Vitals**: https://web.dev/explore/learn-core-web-vitals

---

[◀ 이전: 18장. 실전 프로젝트: 풀스택 블로그](ch18-실전프로젝트_풀스택블로그.md) | [📖 목차](00-목차.md)
