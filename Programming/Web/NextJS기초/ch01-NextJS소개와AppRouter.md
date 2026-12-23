# 1장. Next.js 소개와 App Router

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 파일 기반 라우팅과 레이아웃 ▶](ch02-파일기반라우팅과레이아웃.md)

---

React는 사용자 인터페이스를 선언적으로 구성하는 데 탁월한 라이브러리지만, 실제 웹 서비스를 구축하려면 라우팅, 코드 스플리팅, 서버 렌더링, 데이터 페칭, 이미지·폰트 최적화, API 엔드포인트, 보안 헤더, 빌드·배포 전략까지 직접 조합해야 합니다. **Next.js**는 React 위에 이러한 풀스택 아키텍처를 일관된 규칙으로 제공하는 대표적인 메타 프레임워크입니다.

이 장에서는 **Next.js 15**와 **React 19**의 핵심 변화를 살펴보고, **Turbopack**, **SSR/SSG/ISR/RSC** 렌더링 모델의 차이, 그리고 **App Router** 프로젝트를 생성하고 실행하는 전체 과정을 익힙니다.

---

## 1.1 Next.js 15와 App Router가 바꾼 웹 개발 패러다임

과거 Pages Router 시절에는 페이지 단위로 `getServerSideProps`, `getStaticProps` 같은 특수 함수를 내보내 데이터를 불러오고, 나머지 UI는 대부분 브라우저에서 JavaScript로 실행되는 구조였습니다. 반면 **App Router**는 **React Server Components(RSC)**를 기본값으로 채택해 **컴포넌트 단위**로 서버와 클라이언트의 역할을 분리합니다.

Next.js 15의 대표적인 변화는 다음과 같습니다.

1. **React 19 공식 지원**: `useActionState`, `useOptimistic`, `use()`, `ref` prop 단순화 등 React 19 기능을 기본으로 활용할 수 있습니다.
2. **예측 가능한 기본 캐싱 정책**: Next.js 14까지 혼란을 유발했던 `fetch`, `GET` Route Handler, Client Router Cache의 기본 캐싱이 **명시적 Opt-in(`force-cache` 등)**으로 변경되었습니다.
3. **비동기 요청 API**: `params`, `searchParams`, `cookies()`, `headers()`, `draftMode()`가 비동기(`Promise`) 기반으로 전환되어 스트리밍과 동적 렌더링 추적이 명확해졌습니다.
4. **Turbopack 개발 서버 안정화**: `next dev --turbopack` 명령을 통해 Rust 기반 초고속 번들러를 개발 환경에서 바로 사용할 수 있습니다.
5. **향상된 폼과 에러 경험**: `<Form>` 컴포넌트(`next/form`), 개발 중 더 명확한 Hydration 불일치 오류 안내, `next.config.ts` 네이티브 TypeScript 설정 지원이 추가되었습니다.

> [!NOTE]
> Next.js 15에서도 Pages Router는 계속 지원되지만, 신규 프로젝트와 장기 유지보수를 고려한다면 **App Router**를 기본 아키텍처로 선택하는 것이 표준입니다.

---

## 1.2 Turbopack: 왜 개발 속도가 크게 빨라지는가

Webpack은 오랫동안 JavaScript 생태계의 표준 번들러였지만, 프로젝트 규모가 커질수록 초기 컴파일과 HMR(Hot Module Replacement) 시간이 선형 이상으로 늘어나는 한계가 있었습니다. **Turbopack**은 Rust로 작성된 증분(Incremental) 번들러로, 변경된 모듈과 그에 직접 영향을 받는 의존성만 다시 계산합니다.

개발 서버에서 Turbopack을 활성화하면 대규모 App Router 프로젝트에서도 초기 서버 기동과 파일 저장 후 반영 속도가 눈에 띄게 단축됩니다.

```bash
# package.json의 dev 스크립트 예시
pnpm dev --turbopack
```

```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

> [!TIP]
> Turbopack은 개발 모드(`next dev --turbopack`)에 최적화되어 있습니다. 커스텀 Webpack 플러그인이 필수인 프로젝트가 아니라면 기본 개발 명령으로 활성화해 빠른 피드백 루프를 유지하세요.

---

## 1.3 렌더링 전략 비교: CSR, SSR, SSG, ISR, RSC

App Router를 이해하려면 기존 렌더링 방식과 React Server Components(RSC)의 차이를 한눈에 정리해 두어야 합니다.

| 전략 | 렌더링 시점 | HTML 생성 위치 | 클라이언트 JS 부담 | 적합한 화면 예시 |
| --- | --- | --- | --- | --- |
| **CSR** | 브라우저에서 실행 후 | 브라우저 | 큼 | 실시간 대시보드, 캔버스 편집기 |
| **SSR** | 매 요청마다 | 서버 | 중간 | 로그인 사용자별 페이지, 실시간 검색 결과 |
| **SSG** | 빌드 시점 | 서버(빌드) | 작음 | 마케팅 랜딩 페이지, 문서, 소개 페이지 |
| **ISR** | 빌드 시점 + 주기적/수동 재검증 | 서버 | 작음 | 뉴스 기사, 상품 상세, 블로그 글 |
| **RSC + Streaming** | 서버에서 점진적 스트리밍 | 서버(컴포넌트 단위) | **매우 작음** | 대부분의 현대 풀스택 웹 페이지 |

### 핵심 차이점: SSR vs RSC

많은 개발자가 SSR과 RSC를 혼동합니다.

- **SSR(Server-Side Rendering)**은 React 트리를 서버에서 HTML 문자열로 바꿔 초기 화면을 빨리 보여 줄 뿐, 브라우저에서 다시 전체 컴포넌트의 JavaScript를 내려받아 **하이드레이션(Hydration)**해야 합니다.
- **RSC(React Server Components)**는 서버에서만 실행되고 **자신의 JavaScript 코드를 브라우저 번들로 보내지 않습니다**. 대신 렌더링 결과를 **RSC Payload**라는 경량 직렬화 포맷으로 전송합니다.

결과적으로 **RSC + SSR**을 함께 사용하면 초기 HTML도 빠르고, 브라우저가 다운로드·파싱해야 할 JavaScript 양도 획기적으로 줄어듭니다.

---

## 1.4 Next.js 15 프로젝트 생성과 폴더 구조

Node.js LTS(18.18 이상, 권장 20/22 LTS)가 설치된 환경에서 `create-next-app`으로 TypeScript 기반 프로젝트를 생성합니다.

```bash
pnpm create next-app@latest nextjs-fullstack-demo
```

대화형 프롬프트에서는 다음과 같이 선택합니다.

```text
What is your project named? nextjs-fullstack-demo
Would you like to use TypeScript? Yes
Would you like to use ESLint? Yes
Would you like to use Tailwind CSS? Yes
Would you like your code inside a `src/` directory? Yes
Would you like to use App Router? (recommended) Yes
Would you like to use Turbopack for `next dev`? Yes
Would you like to customize the import alias (`@/*` by default)? No
```

생성된 디렉터리로 이동해 개발 서버를 실행합니다.

```bash
cd nextjs-fullstack-demo
pnpm dev
```

터미널에는 다음과 유사한 출력이 나타납니다.

```text
   ▲ Next.js 15.x.x (Turbopack)
   - Local:        http://localhost:3000
   - Network:      http://192.168.0.10:3000

 ✓ Starting...
 ✓ Ready in 850ms
```

### 주요 폴더와 파일 역할

```text
nextjs-fullstack-demo/
├── next.config.ts        # Next.js TypeScript 설정 파일
├── tsconfig.json         # TypeScript 컴파일러 옵션 (@/* 경로 별칭)
├── package.json
├── public/               # 정적 자산 (이미지, 파비콘, robots 정적 파일 등)
└── src/
    └── app/              # App Router 루트
        ├── globals.css   # 전역 스타일 (Tailwind CSS)
        ├── layout.tsx    # 최상위 루트 레이아웃 (필수)
        └── page.tsx      # "/" 경로에 대응하는 홈 페이지
```

Next.js 15에서 지원하는 `next.config.ts` 예시입니다.

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  reactStrictMode: true,
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.unsplash.com',
      },
    ],
  },
};

export default nextConfig;
```

---

## 1.5 첫 번째 App Router 페이지 작성하기

`src/app/layout.tsx`는 모든 페이지가 공유하는 HTML 문서 껍데기(`<html>`, `<body>`)를 정의합니다.

```tsx
// src/app/layout.tsx
import type { Metadata } from 'next';
import './globals.css';

export const metadata: Metadata = {
  title: 'Next.js 15 풀스택 입문',
  description: 'App Router와 React 19로 만드는 현대 웹 애플리케이션',
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="ko">
      <body className="min-h-screen bg-slate-50 text-slate-900 antialiased">
        <header className="border-b border-slate-200 bg-white">
          <div className="mx-auto flex max-w-4xl items-center justify-between px-6 py-4">
            <span className="text-lg font-bold">NextLab</span>
            <nav className="text-sm text-slate-600">App Router 데모</nav>
          </div>
        </header>
        <main className="mx-auto max-w-4xl px-6 py-10">{children}</main>
      </body>
    </html>
  );
}
```

`src/app/page.tsx`는 별도의 `'use client'` 지시어가 없으므로 **기본적으로 서버 컴포넌트**입니다. 따라서 컴포넌트 자체를 `async` 함수로 선언해 서버에서 직접 시간을 계산하거나 데이터를 읽을 수 있습니다.

```tsx
// src/app/page.tsx
interface FeatureItem {
  title: string;
  description: string;
}

const FEATURES: FeatureItem[] = [
  {
    title: 'React Server Components',
    description: '서버에서 UI를 렌더링해 브라우저 JS 번들을 줄입니다.',
  },
  {
    title: 'Streaming & Suspense',
    description: '준비된 영역부터 먼저 전송해 체감 속도를 높입니다.',
  },
  {
    title: 'Turbopack',
    description: 'Rust 기반 증분 번들링으로 개발 서버 피드백이 빨라집니다.',
  },
];

export default async function HomePage() {
  const renderedAt = new Intl.DateTimeFormat('ko-KR', {
    dateStyle: 'medium',
    timeStyle: 'medium',
  }).format(new Date());

  return (
    <section className="space-y-8">
      <div className="space-y-3">
        <h1 className="text-3xl font-bold tracking-tight">
          Next.js 15 App Router 시작하기
        </h1>
        <p className="text-slate-600">
          이 문장은 서버 컴포넌트에서 렌더링되었습니다. (생성 시각: {renderedAt})
        </p>
      </div>

      <ul className="grid gap-4 md:grid-cols-3">
        {FEATURES.map((item) => (
          <li
            key={item.title}
            className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm"
          >
            <h2 className="font-semibold text-slate-900">{item.title}</h2>
            <p className="mt-2 text-sm text-slate-600">{item.description}</p>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

프로덕션 빌드(`pnpm build`)를 실행하면 Next.js가 각 라우트가 정적인지(`○`) 동적인지(`ƒ`) 자동으로 판별해 출력합니다.

```text
Route (app)                              Size     First Load JS
┌ ○ /                                    142 B           101 kB
└ ○ /_not-found                          975 B           102 kB
+ First Load JS shared by all            101 kB

○  (Static)   prerendered as static content
```

위 출력에서 `○`는 빌드 시점에 미리 HTML을 생성한 정적 라우트를 의미합니다. 이후 4장과 8장에서 동적 함수(`cookies`, `headers`)나 `searchParams`를 사용하면 자동으로 동적 라우트(`ƒ`)로 전환되는 원리를 자세히 다룹니다.

---

## 1.6 베스트 프랙티스와 흔한 실수

### 베스트 프랙티스
- **App Router 폴더 구조 일관성 유지**: `src/app` 안에는 라우팅과 직접 연결된 파일(`page.tsx`, `layout.tsx`, `route.ts` 등)을 두고, 재사용 UI는 `src/components`, 유틸리티·DB 코드는 `src/lib`로 분리합니다.
- **서버 컴포넌트 기본 사고방식**: 처음부터 `'use client'`를 붙이지 말고, 이벤트 핸들러·상태·브라우저 API가 필요한 말단(leaf) 컴포넌트만 클라이언트로 내립니다.
- **TypeScript 엄격 모드 활용**: `tsconfig.json`의 `strict: true`를 유지하고 `next.config.ts`로 설정 타입 오류를 사전에 차단합니다.

### 흔한 실수
1. **모든 페이지에 `'use client'` 선언**: App Router의 장점(번들 절감, 서버 직접 데이터 접근)이 사라집니다.
2. **Pages Router 습관으로 데이터 조회**: `app/` 디렉터리에서는 `getServerSideProps`나 `getStaticProps`가 동작하지 않습니다. 서버 컴포넌트 내부에서 직접 `async`/`await`로 데이터를 조회해야 합니다.
3. **`next build` 결과 확인 생략**: 개발 모드(`next dev`)에서는 모든 요청이 매번 실행되므로 정적/동적 캐싱 차이를 놓치기 쉽습니다. 배포 전 반드시 `pnpm build && pnpm start`로 검증하세요.

---

## 요약

- Next.js 15는 **React 19**, **예측 가능한 Opt-in 캐싱**, **비동기 요청 API**, **Turbopack**, **`next.config.ts`**를 제공합니다.
- **App Router**는 **React Server Components(RSC)**를 기본값으로 채택해 서버와 클라이언트의 경계를 컴포넌트 단위로 다룹니다.
- **SSR**은 초기 HTML을 생성하는 기법이며, **RSC**는 서버 컴포넌트의 JS 코드를 브라우저 번들에서 제거하는 아키텍처입니다. 두 기술은 상호 보완적입니다.
- `pnpm build` 출력의 기호(`○ Static`, `ƒ Dynamic`)를 통해 각 라우트의 렌더링 전략을 즉시 확인할 수 있습니다.

## 연습문제

1. `pnpm create next-app@latest`로 TypeScript + Tailwind CSS + App Router + Turbopack 기반 프로젝트를 생성하고, 개발 서버의 초기 기동 시간을 기록해 보세요.
2. `src/app/about/page.tsx` 파일을 추가하고 `RootLayout` 상단 내비게이션에 `next/link`로 `/`와 `/about`을 오가는 링크를 연결해 보세요.
3. `src/app/page.tsx`에 현재 Node.js 버전(`process.version`)을 출력해 보세요. 브라우저 개발자 도구의 Network 탭에서 JS 번들에 Node.js 전용 코드가 포함되지 않는지 확인하세요.
4. `pnpm build`를 실행해 `/`와 `/about` 라우트가 어떤 기호(`○` 또는 `ƒ`)로 표시되는지 확인하고, `pnpm start`로 프로덕션 서버를 띄워 새로고침할 때 `renderedAt` 시각이 바뀌는지 관찰하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 파일 기반 라우팅과 레이아웃 ▶](ch02-파일기반라우팅과레이아웃.md)
