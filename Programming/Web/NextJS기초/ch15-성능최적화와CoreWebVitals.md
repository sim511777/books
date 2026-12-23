# 15장. 성능 최적화와 Core Web Vitals

[◀ 이전: 14장. SEO와 국제화](ch14-SEO와국제화.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트 전략: Playwright와 Vitest ▶](ch16-테스트전략_Playwright와Vitest.md)

---

빠른 웹 애플리케이션은 사용자 이탈률을 낮추고 검색 순위를 높입니다. Next.js 15 App Router는 서버 컴포넌트, 스트리밍, 이미지/폰트 최적화를 기본으로 제공하지만, 클라이언트 번들이 비대해지거나 서드파티 스크립트가 메인 스레드를 점유하면 체감 속도는 순식간에 무너집니다.

이 장에서는 Google의 **Core Web Vitals(LCP, INP, CLS)** 지표를 Next.js에서 측정하고 개선하는 방법, **`@next/bundle-analyzer`**로 번들 병목을 찾는 과정, **`next/dynamic`** 코드 스플리팅, 서드파티 스크립트 최적화, 그리고 **`server-only`** 패키지로 서버 전용 코드의 클라이언트 유출을 차단하는 전략까지 실무 중심으로 다룹니다.

## 1. Core Web Vitals 핵심 지표 이해

| 지표 | 전체 이름 | 좋은 기준 | Next.js에서 흔한 원인 | 핵심 해결책 |
| :--- | :--- | :--- | :--- | :--- |
| **LCP** | Largest Contentful Paint | **≤ 2.5초** | 지연 로딩된 히어로 이미지, 느린 서버 응답(TTFB) | `next/image`에 `priority`, 스트리밍 `<Suspense>`, DB 쿼리 병렬화 |
| **INP** | Interaction to Next Paint | **≤ 200ms** | 무거운 클라이언트 JS 번들, 긴 동기 연산, 과도한 하이드레이션 | `'use client'` 범위 축소, `next/dynamic`, `useTransition` |
| **CLS** | Cumulative Layout Shift | **≤ 0.1** | 크기 미지정 이미지, 웹 폰트 깜빡임, 동적 배너 삽입 | `width`/`height` 또는 `aspect-ratio` 고정, `next/font`, 스켈레톤 크기 일치 |

### `useReportWebVitals`로 실제 사용자 지표(RUM) 수집

Next.js가 내장한 `useReportWebVitals` 훅을 클라이언트 컴포넌트에 연결하면 LCP, INP, CLS, TTFB, FCP 수치를 분석 도구나 자체 API 엔드포인트로 전송할 수 있습니다.

```tsx
// src/components/web-vitals.tsx
'use client';

import { useReportWebVitals } from 'next/web-vitals';

export function WebVitals() {
  useReportWebVitals((metric) => {
    if (process.env.NODE_ENV === 'development') {
      console.log(`[WebVital] ${metric.name}:`, Math.round(metric.value), metric.rating);
      return;
    }

    const body = JSON.stringify({
      id: metric.id,
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      path: window.location.pathname,
    });

    if (navigator.sendBeacon) {
      navigator.sendBeacon('/api/vitals', body);
    }
  });

  return null;
}
```

이 컴포넌트를 루트 `layout.tsx`에 배치하면 모든 페이지의 실제 사용자 성능 지표를 수집할 수 있습니다.

## 2. LCP와 CLS를 위한 이미지·폰트 체크리스트

```tsx
// src/components/hero-banner.tsx
import Image from 'next/image';

export function HeroBanner() {
  return (
    <section className="relative aspect-[16/9] w-full overflow-hidden rounded-xl">
      <Image
        src="/images/hero-banner.jpg"
        alt="Next.js 풀스택 강의 대표 이미지"
        fill
        priority // LCP 후보 이미지에 필수 (preload + eager loading)
        sizes="(max-width: 768px) 100vw, 1200px"
        className="object-cover"
      />
    </section>
  );
}
```

- **LCP 후보 이미지는 `priority` 필수**: 뷰포트 상단에 바로 보이는 대표 이미지에는 절대 `loading="lazy"`를 적용하지 않습니다.
- **`fill` 사용 시 `sizes`와 부모 비율 고정**: `sizes`가 없으면 브라우저가 화면 크기를 무시하고 원본 크기의 이미지를 내려받습니다. 부모 컨테이너에 `aspect-[16/9]` 등을 주면 CLS도 0에 가깝게 유지됩니다.
- **`next/font` 사용**: Google Fonts나 로컬 폰트를 `next/font`로 로드하면 빌드 시점에 셀프 호스팅 및 CSS `size-adjust`가 자동 적용되어 폰트 교체 시 레이아웃 이동(CLS)이 발생하지 않습니다.

## 3. `@next/bundle-analyzer`로 번들 크기 분석하기

INP와 초기 로딩 속도를 개선하는 첫걸음은 **어떤 패키지가 클라이언트 번들을 크게 만들고 있는지 눈으로 확인하는 것**입니다.

```bash
npm install -D @next/bundle-analyzer cross-env
```

`next.config.ts`에 번들 분석기 래퍼와 자주 쓰는 대용량 아이콘/유틸 패키지의 트리 셰이킹 최적화(`optimizePackageImports`)를 함께 설정합니다.

```typescript
// next.config.ts
import type { NextConfig } from 'next';
import createBundleAnalyzer from '@next/bundle-analyzer';

const withBundleAnalyzer = createBundleAnalyzer({
  enabled: process.env.ANALYZE === 'true',
});

const nextConfig: NextConfig = {
  experimental: {
    optimizePackageImports: ['lucide-react', 'date-fns', 'recharts'],
  },
};

export default withBundleAnalyzer(nextConfig);
```

`package.json`에 스크립트를 추가하고 실행하면(`cross-env` 덕분에 macOS/Linux/Windows PowerShell 모두 동일하게 동작) 브라우저에 서버/클라이언트 번들 트리맵(Treemap)이 열립니다.

```json
{
  "scripts": {
    "analyze": "cross-env ANALYZE=true next build"
  }
}
```

```bash
npm run analyze
```

트리맵을 볼 때 우선 점검할 대상은 다음과 같습니다.

1. **`moment.js`**, 전체 **`lodash`**(`import _ from 'lodash'`): 각각 `date-fns`/`dayjs`, 개별 import(`lodash-es`)로 교체합니다.
2. **차트/에디터/지도 라이브러리**: 초기 화면에 보이지 않거나 특정 탭·모달에만 필요하다면 `next/dynamic`으로 분리합니다.
3. **서버 전용 라이브러리의 클라이언트 유입**: `postgres`, `drizzle-orm`, `bcrypt` 같은 패키지가 클라이언트 트리맵에 보인다면 즉시 `server-only` 경계를 점검해야 합니다.

## 4. `next/dynamic`으로 코드 스플리팅과 지연 로딩

무거운 클라이언트 컴포넌트(차트, 마크다운 에디터, 지도 등)는 `next/dynamic`을 사용해 별도 청크(chunk)로 분리하고 필요할 때만 내려받게 만듭니다.

```tsx
// src/app/dashboard/analytics-panel.tsx
'use client';

import dynamic from 'next/dynamic';
import { useState } from 'react';

const RevenueChart = dynamic(() => import('@/components/revenue-chart'), {
  // 브라우저 전용 API(window, canvas 등)에 의존하는 라이브러리라면 SSR 비활성화
  ssr: false,
  loading: () => (
    <div className="h-[320px] w-full animate-pulse rounded-lg bg-gray-100" />
  ),
});

export function AnalyticsPanel() {
  const [showChart, setShowChart] = useState(false);

  return (
    <section className="rounded-xl border p-6">
      <div className="flex items-center justify-between">
        <h2 className="text-lg font-semibold">월별 매출 추이</h2>
        <button
          type="button"
          onClick={() => setShowChart((prev) => !prev)}
          className="rounded bg-black px-4 py-2 text-sm text-white"
        >
          {showChart ? '차트 숨기기' : '차트 불러오기'}
        </button>
      </div>

      {showChart && <div className="mt-4"><RevenueChart /></div>}
    </section>
  );
}
```

> [!IMPORTANT]
> **Next.js 15 주의 사항**: Server Component 안에서 `dynamic(..., { ssr: false })`를 직접 호출하면 빌드 에러가 발생합니다. `ssr: false` 옵션은 반드시 위 예제처럼 `'use client'`가 선언된 클라이언트 컴포넌트 내부에서 사용해야 합니다.

Named Export로 내보낸 컴포넌트를 동적 import할 때는 `.then()`으로 매핑합니다.

```typescript
const HeavyModal = dynamic(
  () => import('@/components/heavy-modal').then((mod) => mod.HeavyModal),
  { ssr: false },
);
```

## 5. 서드파티 스크립트 최적화

분석 스크립트, 채팅 위젯, 유튜브 임베드 등 외부 스크립트는 메인 스레드를 막아 LCP와 INP를 크게 악화시킬 수 있습니다. Next.js는 `next/script`와 공식 `@next/third-parties` 패키지를 제공합니다.

### `next/script` 로딩 전략

| `strategy` 값 | 실행 시점 | 적합한 용도 |
| :--- | :--- | :--- |
| `beforeInteractive` | 하이드레이션 이전 (루트 `layout.tsx` 전용) | 봇 탐지, 치명적 폴리필 |
| `afterInteractive` (기본값) | 페이지가 상호작용 가능해진 직후 | 태그 매니저, 일반 애널리틱스 |
| `lazyOnload` | 브라우저가 유휴 상태(idle)일 때 | 고객 상담 채팅 위젯, SNS 공유 버튼 |

```tsx
// src/app/layout.tsx (일부 발췌)
import Script from 'next/script';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body>
        {children}
        <Script
          src="https://example.com/chat-widget.js"
          strategy="lazyOnload"
        />
      </body>
    </html>
  );
}
```

### `@next/third-parties` 활용 (Google Analytics / YouTube 등)

```bash
npm install @next/third-parties
```

```tsx
// src/app/layout.tsx
import { GoogleAnalytics } from '@next/third-parties/google';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body>
        {children}
        {process.env.NEXT_PUBLIC_GA_ID && (
          <GoogleAnalytics gaId={process.env.NEXT_PUBLIC_GA_ID} />
        )}
      </body>
    </html>
  );
}
```

## 6. `server-only` 패키지로 서버/클라이언트 경계 보호하기

App Router에서 가장 위험한 실수 중 하나는 DB 쿼리 함수나 비밀 API 키를 읽는 유틸리티 모듈을 클라이언트 컴포넌트에서 실수로 `import`하는 것입니다. 이 경우 보안 사고가 발생하거나 번들 크기가 폭증합니다.

`server-only` 패키지를 설치하고 서버 전용 파일 최상단에 import하면, 클라이언트 컴포넌트 그래프에서 해당 파일을 참조하는 순간 **빌드 타임에 즉시 에러**를 발생시켜 사고를 원천 차단합니다.

```bash
npm install server-only client-only
```

```typescript
// src/lib/queries/secrets.ts
import 'server-only';
import { db } from '@/db';
import { users } from '@/db/schema';
import { eq } from 'drizzle-orm';

export async function getPrivateUserProfile(userId: string) {
  const [user] = await db
    .select({
      id: users.id,
      email: users.email,
      name: users.name,
      role: users.role,
    })
    .from(users)
    .where(eq(users.id, userId));

  return user ?? null;
}
```

반대로 `window`, `localStorage`, `document` 같은 브라우저 API를 직접 사용하는 헬퍼 모듈 최상단에는 `import 'client-only';`를 선언해 서버 컴포넌트에서 실수로 import되는 것을 방지할 수 있습니다.

```mermaid
flowchart LR
  SC["Server Component"] -->|"허용"| SO["server-only 모듈 (DB / Secret)"]
  CC["Client Component"] -.->|"빌드 에러로 차단"| SO
  CC -->|"허용"| CO["client-only 모듈 (DOM / Storage)"]
```

## 7. 데이터 워터폴(Waterfall) 제거와 스트리밍

LCP와 TTFB를 줄이기 위해 서로 의존성이 없는 비동기 요청은 순차 `await` 대신 `Promise.all`로 병렬 실행합니다.

```tsx
// 나쁜 예: 순차 실행 (워터폴 발생)
// const post = await getPostBySlug(slug);
// const related = await getRelatedPosts(slug);

// 좋은 예: 병렬 실행
const [post, related] = await Promise.all([
  getPostBySlug(slug),
  getRelatedPosts(slug),
]);
```

느린 보조 데이터(예: 댓글, 추천 위젯)는 별도 서버 컴포넌트로 분리해 `<Suspense fallback={<CommentsSkeleton />}>`로 감싸면 메인 본문이 먼저 스트리밍되어 LCP가 크게 단축됩니다.

## 8. 모범 사례와 흔한 실수

- **`'use client'`를 가능한 한 리프(leaf) 노드로 내리기**: 레이아웃이나 페이지 전체를 `'use client'`로 만들면 하위 트리의 모든 정적 마크업까지 클라이언트 JS 번들에 포함됩니다.
- **스켈레톤 높이를 실제 UI와 일치시키기**: `loading.tsx`나 `next/dynamic`의 `loading` 컴포넌트 높이가 실제 콘텐츠와 다르면 로딩 완료 시 큰 CLS가 발생합니다.
- **서드파티 분석 스크립트를 `<head>`에 블로킹으로 넣지 않기**: 항상 `next/script` 또는 `@next/third-parties`를 사용합니다.
- **프로덕션 빌드 기준으로 측정하기**: `next dev`는 최적화되지 않은 개발 번들을 제공하므로 성능 측정과 Lighthouse 검사는 반드시 `npm run build && npm run start` 이후에 수행합니다.

## 요약

- **Core Web Vitals**의 핵심 목표는 **LCP ≤ 2.5초**, **INP ≤ 200ms**, **CLS ≤ 0.1**이며, `useReportWebVitals`로 실제 사용자 지표를 수집할 수 있습니다.
- **`@next/bundle-analyzer`**로 클라이언트·서버 번들 트리맵을 점검하고, `optimizePackageImports`로 대용량 패키지 트리 셰이킹을 최적화합니다.
- **`next/dynamic`**으로 차트·에디터·모달 등 무거운 클라이언트 컴포넌트를 지연 로딩합니다. Next.js 15에서는 `ssr: false` 옵션을 반드시 클라이언트 컴포넌트 내부에서 사용해야 합니다.
- **`next/script`**(`afterInteractive`, `lazyOnload`)와 **`@next/third-parties`**로 외부 스크립트의 메인 스레드 점유를 줄입니다.
- **`server-only`** 패키지를 DAL과 비밀 설정 모듈 최상단에 import해 서버 전용 코드의 클라이언트 번들 유입을 빌드 타임에 차단합니다.

## 연습문제

1. **번들 분석 실행**: 프로젝트에 `@next/bundle-analyzer`를 설치하고 `npm run analyze`를 실행해 클라이언트 번들에서 가장 큰 패키지 상위 3개를 찾아 기록해 보세요.
2. **동적 로딩 최적화**: 마크다운 미리보기 컴포넌트나 차트 컴포넌트를 `next/dynamic`으로 분리하고, 로딩 중 스켈레톤 높이를 실제 컴포넌트와 동일하게 맞춰 CLS를 방지해 보세요.
3. **`server-only` 테스트**: `src/lib/queries/posts.ts` 최상단에 `import 'server-only';`를 추가한 뒤, 의도적으로 클라이언트 컴포넌트에서 import해 빌드 에러 메시지를 직접 확인하고 복구해 보세요.
4. **워터폴 개선**: 여러 독립 DB 조회가 순차적으로 `await`되고 있는 서버 컴포넌트를 찾아 `Promise.all` 또는 `<Suspense>` 스트리밍 구조로 개선해 보세요.

---

[◀ 이전: 14장. SEO와 국제화](ch14-SEO와국제화.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트 전략: Playwright와 Vitest ▶](ch16-테스트전략_Playwright와Vitest.md)
