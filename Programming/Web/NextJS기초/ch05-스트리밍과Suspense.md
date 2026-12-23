# 5장. 스트리밍과 Suspense

[◀ 이전: 4장. 데이터 페칭과 캐싱](ch04-데이터페칭과캐싱.md) | [📖 목차](00-목차.md) | [다음: 6장. Server Actions와 폼 처리 ▶](ch06-ServerActions와폼처리.md)

---

## 학습 목표

- 기존 SSR의 블로킹 문제와 App Router 스트리밍 SSR의 동작 원리를 이해한다.
- `loading.tsx` 특수 파일로 라우트 세그먼트 단위 로딩 UI를 손쉽게 구성한다.
- `<Suspense>` 경계를 세밀하게 배치해 느린 데이터만 독립적으로 스트리밍한다.
- 직렬 요청(Waterfall)을 병렬 페칭(`Promise.all`, 컴포넌트 분리)으로 전환해 응답 속도를 개선한다.
- Next.js 15의 **부분 사전 렌더링(PPR, Partial Prerendering)** 개념과 활성화 방법을 파악한다.

---

## 5.1 왜 스트리밍이 필요한가?

전통적인 서버 사이드 렌더링(SSR)은 페이지에 필요한 **모든 데이터 조회가 끝날 때까지** 브라우저에 HTML을 한 줄도 보내지 못합니다. 예를 들어 대시보드 페이지가 다음 세 가지 데이터를 불러온다고 가정해 봅시다.

- 사용자 프로필: 50ms
- 최근 주문 5건: 200ms
- 월간 매출 통계(무거운 집계 쿼리): 2,500ms

블로킹 SSR에서는 사용자 프로필과 주문 목록이 200ms 만에 준비되어도, 2.5초짜리 매출 통계 때문에 사용자는 **2.5초 동안 빈 화면**을 바라보게 됩니다.

**스트리밍(Streaming)**은 이 문제를 해결합니다. 서버가 완성된 UI 조각(HTML 청크)을 준비되는 순서대로 브라우저에 흘려보내고, 아직 준비되지 않은 영역에는 스켈레톤(fallback)을 먼저 보여준 뒤 데이터가 도착하는 즉시 교체합니다.

```text
[블로킹 SSR]
|-- 프로필(50ms) + 주문(200ms) + 매출(2500ms) 대기 --| -> 2500ms에 첫 화면 표시

[스트리밍 SSR]
|-- 50ms: 헤더/레이아웃 + 스켈레톤 표시 (TTFB 단축)
|-- 200ms: 주문 목록 청크 도착 및 즉시 교체
|-- 2500ms: 매출 통계 청크 도착 및 즉시 교체
```

---

## 5.2 `loading.tsx`로 라우트 단위 로딩 UI 만들기

App Router에서 특정 폴더에 `loading.tsx` 파일을 두면, Next.js가 해당 라우트의 `page.tsx`를 자동으로 React `<Suspense>` 경계로 감쌉니다.

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── loading.tsx   ← 자동 <Suspense fallback={<Loading />}> 생성
    └── page.tsx
```

```tsx
// app/dashboard/loading.tsx
export default function DashboardLoading() {
  return (
    <div className="space-y-6 p-6 animate-pulse" aria-busy="true" aria-label="대시보드 불러오는 중">
      <div className="h-8 w-48 rounded bg-gray-200" />
      <div className="grid gap-4 md:grid-cols-3">
        <div className="h-28 rounded-lg bg-gray-200" />
        <div className="h-28 rounded-lg bg-gray-200" />
        <div className="h-28 rounded-lg bg-gray-200" />
      </div>
      <div className="h-64 rounded-lg bg-gray-200" />
    </div>
  );
}
```

### `loading.tsx`의 핵심 특징

1. **즉각적인 라우트 전환**: `<Link href="/dashboard">`를 클릭하면 `page.tsx`의 비동기 작업이 끝나기 전이라도 `layout.tsx`와 `loading.tsx`가 즉시 화면에 표시됩니다.
2. **인터럽트 가능**: 로딩 중에 사용자가 다른 메뉴 링크를 클릭하면 이전 내비게이션 완료를 기다리지 않고 곧바로 새 라우트로 이동합니다.
3. **공유 레이아웃 유지**: `dashboard/layout.tsx`에 있는 사이드바와 헤더는 로딩 중에도 사라지지 않고 그대로 인터랙티브한 상태를 유지합니다.

---

## 5.3 `<Suspense>` 경계로 세밀한 스트리밍 설계하기

`loading.tsx`는 페이지 **전체**를 하나의 스켈레톤으로 가립니다. 빠른 컴포넌트와 느린 컴포넌트가 한 페이지에 섞여 있다면, **`page.tsx`를 가볍게 유지하고 느린 비동기 컴포넌트마다 `<Suspense>`로 감싸는 것**이 훨씬 좋은 사용자 경험을 제공합니다.

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { RevenueChart } from '@/components/dashboard/RevenueChart';
import { RecentOrders } from '@/components/dashboard/RecentOrders';
import { SummaryCards } from '@/components/dashboard/SummaryCards';

function CardsSkeleton() {
  return (
    <div className="grid gap-4 md:grid-cols-3 animate-pulse">
      {[1, 2, 3].map((i) => (
        <div key={i} className="h-24 rounded-lg bg-gray-200" />
      ))}
    </div>
  );
}

function PanelSkeleton({ height = 'h-64' }: { height?: string }) {
  return <div className={`${height} rounded-lg bg-gray-200 animate-pulse`} />;
}

export default function DashboardPage() {
  return (
    <main className="space-y-6 p-6">
      <header>
        <h1 className="text-2xl font-bold">운영 대시보드</h1>
        <p className="text-sm text-gray-500">실시간 주요 지표를 확인하세요.</p>
      </header>

      <Suspense fallback={<CardsSkeleton />}>
        <SummaryCards />
      </Suspense>

      <div className="grid gap-6 lg:grid-cols-2">
        <Suspense fallback={<PanelSkeleton height="h-72" />}>
          <RecentOrders />
        </Suspense>

        <Suspense fallback={<PanelSkeleton height="h-72" />}>
          <RevenueChart />
        </Suspense>
      </div>
    </main>
  );
}
```

각 비동기 컴포넌트는 자기 자신이 필요한 데이터만 직접 `await`합니다.

```tsx
// components/dashboard/RevenueChart.tsx
async function fetchMonthlyRevenue() {
  // 느린 집계 쿼리 시뮬레이션
  await new Promise((resolve) => setTimeout(resolve, 2500));
  return [
    { month: '1월', total: 4200000 },
    { month: '2월', total: 5100000 },
    { month: '3월', total: 6350000 },
  ];
}

export async function RevenueChart() {
  const data = await fetchMonthlyRevenue();

  return (
    <section className="rounded-lg border p-4">
      <h2 className="font-semibold mb-4">월간 매출 추이</h2>
      <ul className="space-y-2">
        {data.map((row) => (
          <li key={row.month} className="flex justify-between text-sm">
            <span>{row.month}</span>
            <span className="font-medium">{row.total.toLocaleString()}원</span>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

이제 페이지 제목과 레이아웃은 즉시 뜨고, `SummaryCards`와 `RecentOrders`가 먼저 채워지며, 2.5초 뒤 `RevenueChart`만 자연스럽게 교체됩니다.

### 동적 쿼리(`searchParams`)에 따른 `<Suspense key>` 리셋

필터나 검색어가 바뀔 때 이전 결과를 잠시 유지하지 않고 스켈레톤을 다시 보여주고 싶다면 `<Suspense>`에 `key`를 부여합니다.

```tsx
// app/search/page.tsx
import { Suspense } from 'react';
import { SearchResults } from '@/components/SearchResults';

interface SearchPageProps {
  searchParams: Promise<{ q?: string; page?: string }>;
}

export default async function SearchPage({ searchParams }: SearchPageProps) {
  const { q = '', page = '1' } = await searchParams;
  const suspenseKey = `${q}-${page}`;

  return (
    <section className="p-6">
      <h1 className="text-xl font-bold mb-4">검색 결과: {q || '전체'}</h1>
      <Suspense key={suspenseKey} fallback={<p className="text-gray-500">검색 중...</p>}>
        <SearchResults query={q} page={Number(page)} />
      </Suspense>
    </section>
  );
}
```

> **참고**: Next.js 15에서는 `searchParams`와 `params`가 **Promise**로 전달되므로 반드시 `await`해서 꺼내야 합니다.

---

## 5.4 병렬 데이터 페칭 vs 직렬 워터폴(Waterfall)

`Suspense`를 쓰지 않고 한 컴포넌트 안에서 `await`을 연속으로 작성하면 **요청 워터폴**이 생깁니다.

### 나쁜 예: 불필요한 직렬 호출 (Waterfall)

```tsx
// 총 소요 시간 = user(300ms) + orders(400ms) + coupons(300ms) = 1,000ms
export default async function MyPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  const user = await getUser(id);
  const orders = await getOrders(id);     // user와 무관한데 기다림
  const coupons = await getCoupons(id);   // user, orders와 무관한데 기다림

  return <div>{/* ... */}</div>;
}
```

### 좋은 예 1: `Promise.all`로 병렬 실행

서로 의존성이 없는 데이터는 동시에 요청을 시작합니다.

```tsx
// 총 소요 시간 = max(300ms, 400ms, 300ms) = 400ms
export default async function MyPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  const [user, orders, coupons] = await Promise.all([
    getUser(id),
    getOrders(id),
    getCoupons(id),
  ]);

  return (
    <div className="space-y-4 p-6">
      <h1 className="text-xl font-bold">{user.name}님</h1>
      <p>최근 주문: {orders.length}건</p>
      <p>보유 쿠폰: {coupons.length}장</p>
    </div>
  );
}
```

### 좋은 예 2: `Promise.allSettled`로 부분 실패 허용

외부 추천 API 하나가 실패해도 페이지 전체가 `error.tsx`로 무너지지 않게 하려면 `Promise.allSettled`를 사용합니다.

```tsx
export async function loadHomeWidgets(userId: string) {
  const [profileResult, recommendationResult] = await Promise.allSettled([
    getUser(userId),
    getRecommendations(userId),
  ]);

  return {
    profile: profileResult.status === 'fulfilled' ? profileResult.value : null,
    recommendations:
      recommendationResult.status === 'fulfilled' ? recommendationResult.value : [],
  };
}
```

### 좋은 예 3: React 19 `use()` 훅과 Promise 전달

서버 컴포넌트에서 Promise를 `await`하지 않고 시작만 해 둔 뒤, 클라이언트 컴포넌트에 Promise를 prop으로 내려 `<Suspense>` 안에서 `use()`로 읽을 수도 있습니다.

```tsx
// app/posts/[id]/page.tsx (Server Component)
import { Suspense } from 'react';
import { CommentsClient } from '@/components/CommentsClient';
import { getComments, getPost } from '@/lib/queries';

export default async function PostDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const post = await getPost(id);
  const commentsPromise = getComments(id); // await 하지 않고 즉시 시작

  return (
    <article className="mx-auto max-w-2xl p-6 space-y-6">
      <h1 className="text-2xl font-bold">{post.title}</h1>
      <p>{post.body}</p>

      <Suspense fallback={<p className="text-sm text-gray-500">댓글 불러오는 중...</p>}>
        <CommentsClient commentsPromise={commentsPromise} />
      </Suspense>
    </article>
  );
}
```

```tsx
// components/CommentsClient.tsx
'use client';

import { use } from 'react';

interface Comment {
  id: string;
  author: string;
  content: string;
}

export function CommentsClient({
  commentsPromise,
}: {
  commentsPromise: Promise<Comment[]>;
}) {
  const comments = use(commentsPromise);

  return (
    <ul className="space-y-3 border-t pt-4">
      {comments.map((comment) => (
        <li key={comment.id} className="rounded bg-gray-50 p-3">
          <p className="text-sm font-semibold">{comment.author}</p>
          <p className="text-sm text-gray-700">{comment.content}</p>
        </li>
      ))}
    </ul>
  );
}
```

---

## 5.5 부분 사전 렌더링(PPR, Partial Prerendering) 개요

지금까지 Next.js는 한 라우트를 **전체 정적(Static)** 또는 **전체 동적(Dynamic)** 중 하나로 결정했습니다. 하지만 현실의 대부분 페이지는 정적인 껍데기(헤더, 내비게이션, 상품 설명)와 동적인 영역(장바구니 수량, 개인화 추천, 실시간 재고)이 한 화면에 공존합니다.

**부분 사전 렌더링(PPR)**은 하나의 라우트 안에서:

1. **정적인 셸(Static Shell)**은 빌드 시점에 미리 생성해 CDN에서 즉시 내려주고,
2. `<Suspense>`로 감싼 **동적 구멍(Dynamic Hole)**만 요청 시점에 서버에서 렌더링해 같은 HTTP 응답으로 스트리밍하는 렌더링 모델입니다.

```tsx
// next.config.ts (Next.js 15 실험적 기능)
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  experimental: {
    ppr: 'incremental',
  },
};

export default nextConfig;
```

`incremental` 모드를 켜면 필요한 라우트에만 선택적으로 PPR을 적용할 수 있습니다.

```tsx
// app/shop/[slug]/page.tsx
import { Suspense } from 'react';
import { StaticProductInfo } from '@/components/shop/StaticProductInfo';
import { LiveStockBadge } from '@/components/shop/LiveStockBadge';

export const experimental_ppr = true;

export default async function ProductPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  return (
    <main className="mx-auto max-w-4xl p-6 space-y-6">
      {/* 빌드 타임 정적 셸에 포함 */}
      <StaticProductInfo slug={slug} />

      {/* 요청 시점에 스트리밍되는 동적 영역 */}
      <Suspense fallback={<span className="text-sm text-gray-400">재고 확인 중...</span>}>
        <LiveStockBadge slug={slug} />
      </Suspense>
    </main>
  );
}
```

> **참고**: PPR 역시 Next.js 15 기준 **실험적(Experimental) 기능**입니다. 하지만 `<Suspense>` 경계를 정적 영역과 동적 영역 사이에 잘 설계해 두면, PPR이 정식 기본값이 될 때 별도의 대규모 리팩터링 없이 곧바로 이점을 누릴 수 있습니다.

---

## 5.6 자주 하는 실수와 모범 사례

### 흔한 실수

1. **스켈레톤 높이가 실제 콘텐츠와 크게 다름**
   - 콘텐츠가 도착하는 순간 화면이 크게 출렁이는 레이아웃 시프트(CLS)가 발생합니다. 스켈레톤은 실제 컴포넌트와 유사한 높이·레이아웃으로 맞추세요.
2. **너무 잘게 쪼갠 `<Suspense>` 경계**
   - 카드 10개를 각각 다른 스켈레톤으로 깜빡이게 하면 오히려 산만합니다. 시각적 구획(예: KPI 요약 줄, 주문 표, 매출 차트) 단위로 묶는 것이 이상적입니다.
3. **`page.tsx` 상단에서 모든 데이터를 `await`해 버리기**
   - `<Suspense>` 바깥의 `page.tsx` 본문에서 느린 `await`을 실행하면 안쪽의 `<Suspense>` fallback이 아예 뜨지 않고 전체가 블로킹됩니다.

### 모범 사례

- 느린 위젯은 별도의 `async` 서버 컴포넌트로 분리하고, 해당 위젯을 `<Suspense>`로 감싸세요.
- 서로 독립된 비동기 요청은 반드시 `Promise.all` 또는 병렬 `<Suspense>` 경계로 동시에 시작하세요.
- `loading.tsx`와 `error.tsx`를 함께 두어, 지연 상태와 실패 상태 모두 사용자가 명확히 인지할 수 있게 하세요.

---

## 요약

- 스트리밍 SSR은 준비된 UI 조각을 먼저 전송하고, 느린 영역은 스켈레톤에서 실제 데이터로 순차 교체해 체감 성능을 크게 높입니다.
- `loading.tsx`는 라우트 세그먼트 전체를 자동으로 `<Suspense>`로 감싸며, 공유 `layout.tsx`를 유지한 채 즉각적인 내비게이션을 제공합니다.
- 세밀한 로딩 제어가 필요하면 `page.tsx`를 가볍게 유지하고 느린 비동기 컴포넌트를 `<Suspense>`로 각각 감싸세요.
- 직렬 `await` 워터폴을 피하고 `Promise.all`, `Promise.allSettled`, React 19의 `use()`를 적절히 활용하세요.
- PPR(부분 사전 렌더링)은 정적 셸과 동적 스트리밍을 단일 요청으로 결합하는 Next.js 15의 실험적 아키텍처입니다.

---

## 연습문제

1. **스트리밍 대시보드 구현**: 각각 300ms, 1000ms, 2200ms 지연되는 세 개의 비동기 서버 컴포넌트를 만들고, `app/metrics/page.tsx`에서 개별 `<Suspense>`와 실제 크기에 맞는 스켈레톤으로 감싸 순차적으로 렌더링되는지 확인해 보세요.
2. **워터폴 제거 리팩터링**: 직렬 `await`으로 작성된 프로필·주문·알림 조회 함수를 `Promise.all`로 바꾸고 `console.time` / `console.timeEnd`로 총 소요 시간을 비교해 보세요.
3. **부분 실패 복원력 추가**: 세 번째 API 호출이 50% 확률로 에러를 던지도록 수정한 뒤, `Promise.allSettled`를 사용해 나머지 두 영역은 정상 렌더링되고 실패한 영역에만 안내 문구가 나오도록 처리해 보세요.
4. **쿼리 변경 시 스켈레톤 표시**: `searchParams`를 사용하는 검색 페이지에 `<Suspense key={...}>`를 적용해 검색어가 바뀔 때마다 fallback이 다시 표시되는지 검증해 보세요.

---

[◀ 이전: 4장. 데이터 페칭과 캐싱](ch04-데이터페칭과캐싱.md) | [📖 목차](00-목차.md) | [다음: 6장. Server Actions와 폼 처리 ▶](ch06-ServerActions와폼처리.md)
