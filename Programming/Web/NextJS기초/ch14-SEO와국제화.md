# 14장. SEO와 국제화 (i18n)

[◀ 이전: 13장. 에러 처리와 404 페이지](ch13-에러처리와404페이지.md) | [📖 목차](00-목차.md) | [다음: 15장. 성능 최적화와 Core Web Vitals ▶](ch15-성능최적화와CoreWebVitals.md)

---

아무리 잘 만든 풀스택 웹 서비스라도 검색 엔진에 제대로 노출되지 않거나 글로벌 사용자가 자신의 언어로 이용할 수 없다면 성장에 한계가 있습니다. Next.js 15 App Router는 파일 기반 `sitemap.ts`와 `robots.ts`로 테크니컬 SEO를 자동화할 수 있고, 서버 컴포넌트와 자연스럽게 통합되는 **`next-intl`**을 통해 고성능 다국어(i18n) 라우팅을 구현할 수 있습니다.

이 장에서는 `sitemap.ts`, `robots.ts`, JSON-LD 구조화 데이터로 검색 엔진 최적화를 완성하고, `next-intl` 기반의 App Router 국제화 아키텍처와 `hreflang` 연동 전략까지 단계별로 다룹니다.

## 1. 동적 사이트맵 생성: `app/sitemap.ts`

사이트맵(`sitemap.xml`)은 검색 엔진 크롤러에게 사이트의 모든 공개 URL, 최종 수정일, 언어별 대체 주소를 알려주는 파일입니다. Next.js 15에서는 `src/app/sitemap.ts`를 export하면 빌드 시점 또는 요청 시점에 XML을 자동 생성합니다.

```typescript
// src/app/sitemap.ts
import type { MetadataRoute } from 'next';
import { listAllPublishedSlugs } from '@/lib/queries/posts';

const BASE_URL = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://example.com';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await listAllPublishedSlugs();

  const staticRoutes: MetadataRoute.Sitemap = [
    {
      url: `${BASE_URL}/ko`,
      lastModified: new Date(),
      changeFrequency: 'daily',
      priority: 1,
      alternates: {
        languages: {
          ko: `${BASE_URL}/ko`,
          en: `${BASE_URL}/en`,
        },
      },
    },
    {
      url: `${BASE_URL}/ko/posts`,
      lastModified: new Date(),
      changeFrequency: 'daily',
      priority: 0.9,
      alternates: {
        languages: {
          ko: `${BASE_URL}/ko/posts`,
          en: `${BASE_URL}/en/posts`,
        },
      },
    },
  ];

  const postRoutes: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `${BASE_URL}/ko/posts/${post.slug}`,
    lastModified: post.updatedAt,
    changeFrequency: 'weekly',
    priority: 0.8,
    alternates: {
      languages: {
        ko: `${BASE_URL}/ko/posts/${post.slug}`,
        en: `${BASE_URL}/en/posts/${post.slug}`,
      },
    },
  }));

  return [...staticRoutes, ...postRoutes];
}
```

`/sitemap.xml`로 접속하면 아래와 같은 표준 XML이 응답됩니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://example.com/ko</loc>
    <xhtml:link rel="alternate" hreflang="ko" href="https://example.com/ko" />
    <xhtml:link rel="alternate" hreflang="en" href="https://example.com/en" />
    <changefreq>daily</changefreq>
    <priority>1</priority>
  </url>
</urlset>
```

> [!TIP]
> URL이 50,000개를 넘는 대규모 서비스라면 Next.js가 제공하는 `generateSitemaps()` 함수를 사용해 사이트맵을 여러 파일(`/sitemap/0.xml`, `/sitemap/1.xml`, …)로 분할할 수 있습니다.

## 2. 크롤러 제어: `app/robots.ts`

`src/app/robots.ts`는 검색 엔진 봇의 접근 허용/차단 규칙과 사이트맵 위치를 선언합니다. 스테이징/개발 환경이 검색 결과에 잘못 노출되지 않도록 환경 변수로 분기해 두는 것이 실무에서 매우 중요합니다.

```typescript
// src/app/robots.ts
import type { MetadataRoute } from 'next';

const BASE_URL = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://example.com';
const IS_PRODUCTION = process.env.VERCEL_ENV === 'production' || process.env.NODE_ENV === 'production';

export default function robots(): MetadataRoute.Robots {
  if (!IS_PRODUCTION) {
    return {
      rules: {
        userAgent: '*',
        disallow: '/',
      },
    };
  }

  return {
    rules: [
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/api/', '/admin/', '/private/'],
      },
    ],
    sitemap: `${BASE_URL}/sitemap.xml`,
    host: BASE_URL,
  };
}
```

## 3. JSON-LD 구조화 데이터 (Structured Data)

검색 결과에 작성자, 발행일, 썸네일, 빵부스러기(Breadcrumb) 같은 **리치 결과(Rich Results)**를 노출하려면 Schema.org 규격의 JSON-LD 스크립트를 페이지에 삽입합니다.

```tsx
// src/components/seo/article-json-ld.tsx
type ArticleJsonLdProps = {
  title: string;
  description: string;
  url: string;
  imageUrl: string;
  datePublished: string;
  dateModified: string;
  authorName: string;
};

export function ArticleJsonLd(props: ArticleJsonLdProps) {
  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'Article',
    headline: props.title,
    description: props.description,
    image: props.imageUrl,
    datePublished: props.datePublished,
    dateModified: props.dateModified,
    mainEntityOfPage: {
      '@type': 'WebPage',
      '@id': props.url,
    },
    author: {
      '@type': 'Person',
      name: props.authorName,
    },
  };

  return (
    <script
      type="application/ld+json"
      // XSS 방지를 위해 '<' 문자를 유니코드 이스케이프(\u003c)로 치환
      dangerouslySetInnerHTML={{
        __html: JSON.stringify(jsonLd).replace(/</g, '\\u003c'),
      }}
    />
  );
}
```

> [!CAUTION]
> 사용자 입력이나 DB에서 불러온 문자열이 포함된 JSON-LD를 `dangerouslySetInnerHTML`에 그대로 넣으면 `</script>` 문자열을 통한 XSS 공격에 노출될 수 있습니다. 반드시 `.replace(/</g, '\\u003c')` 처리를 적용하세요.

## 4. `next-intl`로 App Router 국제화(i18n) 구축하기

`next-intl`은 App Router의 서버 컴포넌트, 정적 렌더링(SSG), 동적 `generateMetadata`, 타입 안전한 번역 키를 모두 깔끔하게 지원하는 대표적인 Next.js 국제화 라이브러리입니다.

### 4-1. 설치 및 프로젝트 구조

```bash
npm install next-intl
```

권장 디렉터리 구조는 다음과 같습니다.

```text
├── messages/
│   ├── ko.json
│   └── en.json
└── src/
    ├── i18n/
    │   ├── routing.ts
    │   ├── request.ts
    │   └── navigation.ts
    ├── middleware.ts
    └── app/
        └── [locale]/
            ├── layout.tsx
            └── page.tsx
```

### 4-2. `next.config.ts` 플러그인 연결

```typescript
// next.config.ts
import type { NextConfig } from 'next';
import createNextIntlPlugin from 'next-intl/plugin';

const withNextIntl = createNextIntlPlugin();

const nextConfig: NextConfig = {
  // 기존 Next.js 설정
};

export default withNextIntl(nextConfig);
```

### 4-3. 메시지 파일 작성 (`messages/ko.json`, `messages/en.json`)

```json
{
  "HomePage": {
    "title": "Next.js 15 풀스택 가이드",
    "description": "App Router, Drizzle ORM, 국제화까지 한 번에 배우는 실전 웹 개발.",
    "cta": "글 보러 가기"
  },
  "Post": {
    "commentCount": "{count, plural, =0 {아직 댓글이 없습니다} other {댓글 #개}}"
  }
}
```

```json
{
  "HomePage": {
    "title": "Next.js 15 Full-Stack Guide",
    "description": "Learn App Router, Drizzle ORM, and internationalization in practice.",
    "cta": "Read Articles"
  },
  "Post": {
    "commentCount": "{count, plural, =0 {No comments yet} =1 {1 comment} other {# comments}}"
  }
}
```

### 4-4. 라우팅, 요청 설정, 내비게이션 헬퍼

```typescript
// src/i18n/routing.ts
import { defineRouting } from 'next-intl/routing';

export const routing = defineRouting({
  locales: ['ko', 'en'],
  defaultLocale: 'ko',
  localePrefix: 'always', // /ko/..., /en/...
});
```

```typescript
// src/i18n/request.ts
import { getRequestConfig } from 'next-intl/server';
import { hasLocale } from 'next-intl';
import { routing } from './routing';

export default getRequestConfig(async ({ requestLocale }) => {
  const requested = await requestLocale;
  const locale = hasLocale(routing.locales, requested) ? requested : routing.defaultLocale;

  return {
    locale,
    messages: (await import(`../../messages/${locale}.json`)).default,
  };
});
```

```typescript
// src/i18n/navigation.ts
import { createNavigation } from 'next-intl/navigation';
import { routing } from './routing';

// 현재 locale을 자동으로 유지하는 Link, useRouter, usePathname 내보내기
export const { Link, redirect, usePathname, useRouter, getPathname } = createNavigation(routing);
```

### 4-5. `src/middleware.ts` 설정

```typescript
// src/middleware.ts
import createMiddleware from 'next-intl/middleware';
import { routing } from './i18n/routing';

export default createMiddleware(routing);

export const config = {
  // /api, /_next, 정적 파일(확장자가 있는 경로), sitemap.xml, robots.txt 제외
  matcher: '/((?!api|trpc|_next|_vercel|.*\\..*).*)',
};
```

```mermaid
flowchart LR
  Req["GET /posts"] --> MW["middleware.ts (next-intl)"]
  MW -->|"Accept-Language / 쿠키 감지"| Redir["307 Redirect -> /ko/posts"]
  Redir --> Layout["app/[locale]/layout.tsx"]
  Layout --> Page["app/[locale]/posts/page.tsx"]
```

## 5. 레이아웃, 서버 컴포넌트, 클라이언트 컴포넌트에서 번역 사용

`src/app/[locale]/layout.tsx`에서는 전달받은 `locale`을 검증하고 `setRequestLocale(locale)`을 호출해 정적 렌더링(Static Rendering)이 깨지지 않도록 합니다.

```tsx
// src/app/[locale]/layout.tsx
import { notFound } from 'next/navigation';
import { hasLocale, NextIntlClientProvider } from 'next-intl';
import { setRequestLocale } from 'next-intl/server';
import { routing } from '@/i18n/routing';

type LocaleLayoutProps = {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
};

export function generateStaticParams() {
  return routing.locales.map((locale) => ({ locale }));
}

export default async function LocaleLayout({ children, params }: LocaleLayoutProps) {
  const { locale } = await params;

  if (!hasLocale(routing.locales, locale)) {
    notFound();
  }

  // 정적 렌더링(SSG) 활성화를 위해 필수 호출
  setRequestLocale(locale);

  return (
    <html lang={locale}>
      <body>
        <NextIntlClientProvider>{children}</NextIntlClientProvider>
      </body>
    </html>
  );
}
```

서버 컴포넌트 페이지에서 `generateMetadata`와 `getTranslations`를 함께 활용하는 예제입니다.

```tsx
// src/app/[locale]/page.tsx
import type { Metadata } from 'next';
import { getTranslations, setRequestLocale } from 'next-intl/server';
import { Link } from '@/i18n/navigation';

type HomePageProps = {
  params: Promise<{ locale: string }>;
};

export async function generateMetadata({ params }: HomePageProps): Promise<Metadata> {
  const { locale } = await params;
  const t = await getTranslations({ locale, namespace: 'HomePage' });

  return {
    title: t('title'),
    description: t('description'),
    alternates: {
      canonical: `/${locale}`,
      languages: {
        ko: '/ko',
        en: '/en',
      },
    },
  };
}

export default async function HomePage({ params }: HomePageProps) {
  const { locale } = await params;
  setRequestLocale(locale);

  const t = await getTranslations('HomePage');

  return (
    <main className="mx-auto max-w-3xl px-4 py-16">
      <h1 className="text-4xl font-bold">{t('title')}</h1>
      <p className="mt-4 text-lg text-gray-600">{t('description')}</p>
      <Link
        href="/posts"
        className="mt-8 inline-block rounded bg-black px-6 py-3 text-sm font-medium text-white"
      >
        {t('cta')}
      </Link>
    </main>
  );
}
```

### 언어 전환(Locale Switcher) 클라이언트 컴포넌트

```tsx
// src/components/locale-switcher.tsx
'use client';

import { useLocale } from 'next-intl';
import { usePathname, useRouter } from '@/i18n/navigation';

export function LocaleSwitcher() {
  const locale = useLocale();
  const router = useRouter();
  const pathname = usePathname();

  const handleChange = (nextLocale: 'ko' | 'en') => {
    router.replace(pathname, { locale: nextLocale });
  };

  return (
    <div className="flex items-center gap-2 text-sm">
      <button
        type="button"
        onClick={() => handleChange('ko')}
        className={locale === 'ko' ? 'font-bold underline' : 'text-gray-500'}
      >
        KO
      </button>
      <span className="text-gray-300">|</span>
      <button
        type="button"
        onClick={() => handleChange('en')}
        className={locale === 'en' ? 'font-bold underline' : 'text-gray-500'}
      >
        EN
      </button>
    </div>
  );
}
```

## 6. 모범 사례와 흔한 실수

| 항목 | 흔한 실수 | 해결 방법 |
| :--- | :--- | :--- |
| **정적 렌더링 실패** | `setRequestLocale(locale)` 호출 누락 | `layout.tsx`와 모든 정적 `page.tsx` 상단에서 호출 |
| **정적 자산 차단** | `middleware.ts` matcher가 `sitemap.xml`이나 이미지까지 가로챔 | `/((?!api|trpc|_next|_vercel|.*\\..*).*)` 정규식 사용 |
| **중복 콘텐츠 SEO 패널티** | 다국어 페이지에 `canonical`·`alternates.languages` 누락 | `generateMetadata`와 `sitemap.ts` 양쪽에 `hreflang` 명시 |
| **XSS 취약점** | JSON-LD를 `dangerouslySetInnerHTML`에 무방비로 삽입 | `.replace(/</g, '\\u003c')`로 이스케이프 |
| **링크 유실** | `next/link`를 직접 사용해 `/en` 접두사가 사라짐 | `@/i18n/navigation`에서 export한 `Link` 사용 |

## 요약

- `src/app/sitemap.ts`와 `src/app/robots.ts`로 DB 기반 동적 사이트맵과 환경별 크롤러 정책을 코드로 관리할 수 있습니다.
- JSON-LD 구조화 데이터는 검색 엔진 리치 결과를 활성화하며, `dangerouslySetInnerHTML` 사용 시 `<` 문자를 `\u003c`로 이스케이프해 XSS를 예방해야 합니다.
- `next-intl`은 `routing.ts`, `request.ts`, `navigation.ts`, `middleware.ts` 네 개의 파일로 App Router의 서버/클라이언트 컴포넌트 및 메타데이터를 일관되게 국제화합니다.
- 다국어 SEO 완성도를 높이려면 `generateMetadata`의 `alternates.languages`와 `sitemap.ts`의 `alternates`로 `hreflang` 관계를 선언해야 합니다.

## 연습문제

1. **JSON-LD 확장**: 게시글 상세 페이지에 `BreadcrumbList` 스키마를 반환하는 `BreadcrumbJsonLd` 컴포넌트를 작성하고 Google 리치 결과 테스트(Rich Results Test) 형식으로 JSON을 검증해 보세요.
2. **복수형 번역 적용**: 게시글 상세 페이지에 `useTranslations('Post')` 또는 `getTranslations('Post')`를 사용해 댓글 수(`commentCount`)가 0개/1개/N개일 때 한국어·영어로 자연스럽게 렌더링되도록 구현해 보세요.
3. **일본어(`ja`) 추가**: `routing.ts`의 `locales`에 `'ja'`를 추가하고 `messages/ja.json`, `sitemap.ts`의 `alternates.languages`, `LocaleSwitcher` 버튼을 확장해 보세요.
4. **환경별 robots 테스트**: `VERCEL_ENV=preview` 환경 변수를 주어 `/robots.txt`에 접속했을 때 `Disallow: /`가 반환되는지 확인해 보세요.

---

[◀ 이전: 13장. 에러 처리와 404 페이지](ch13-에러처리와404페이지.md) | [📖 목차](00-목차.md) | [다음: 15장. 성능 최적화와 Core Web Vitals ▶](ch15-성능최적화와CoreWebVitals.md)
