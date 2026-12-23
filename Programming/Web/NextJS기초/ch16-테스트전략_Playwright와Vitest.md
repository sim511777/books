# 16장. 테스트 전략: Playwright와 Vitest

[◀ 이전: 15장. 성능 최적화와 Core Web Vitals](ch15-성능최적화와CoreWebVitals.md) | [📖 목차](00-목차.md) | [다음: 17장. 배포 전략: Vercel과 Docker ▶](ch17-배포전략_Vercel과Docker.md)

---

Next.js App Router는 서버 컴포넌트(RSC), 클라이언트 컴포넌트, Server Actions, Route Handlers, Middleware가 하나의 프로젝트에 공존하는 하이브리드 아키텍처입니다. 따라서 기존의 단일 계층 SPA 테스트 전략만으로는 서버와 클라이언트 경계에서 발생하는 버그(직렬화 오류, 권한 누락, 캐시 무효화 누락 등)를 충분히 잡아낼 수 없습니다.

이 장에서는 **Vitest**로 비즈니스 로직·유틸리티·Server Actions·클라이언트 컴포넌트를 빠르게 단위/통합 테스트하고, **Playwright**로 실제 브라우저와 프로덕션 빌드 서버를 대상으로 E2E(End-to-End) 테스트를 구성하여 GitHub Actions CI에 통합하는 실전 전략을 다룹니다.

---

## 16.1 App Router 시대의 테스트 피라미드

Next.js 공식 문서에서도 명시하듯, **비동기 서버 컴포넌트(async Server Components)**는 현재 Vitest/Jest 같은 단위 테스트 러너의 생태계에서 직접 렌더링·단언하기 어렵습니다. 대신 테스트의 책임을 명확히 나누어 비용 대비 신뢰도를 극대화해야 합니다.

```mermaid
flowchart TB
    E2E["E2E 테스트 (Playwright)<br/>async RSC, Streaming, Middleware, 인증 흐름, DB 연동"]
    INT["통합 테스트 (Vitest + MSW / Test DB)<br/>Server Actions, Route Handlers, DAL, 폼 검증"]
    UNIT["단위 테스트 (Vitest + Testing Library)<br/>순수 유틸리티, Zod 스키마, 동기 클라이언트 컴포넌트"]
    E2E --- INT --- UNIT
```

| 테스트 계층 | 도구 | 대상 | 실행 속도 |
| :--- | :--- | :--- | :--- |
| 단위 테스트 | Vitest | 순수 함수, 날짜/통화 포맷터, Zod 스키마, 슬러그 생성기 | 수 ms ~ 수백 ms |
| 컴포넌트 테스트 | Vitest + React Testing Library | 동기 클라이언트 컴포넌트(`'use client'`), 인터랙션, 낙관적 UI | 수백 ms |
| 통합 테스트 | Vitest (+ Mock 또는 테스트 DB) | Server Actions, Route Handlers(`GET`/`POST`), Data Access Layer | 수백 ms ~ 수 초 |
| E2E 테스트 | Playwright | async Server Components, `loading.tsx`/`error.tsx`, 인증/리다이렉트, 핵심 사용자 여정 | 수 초 ~ 수 분 |

> **핵심 원칙**: `async function Page()`처럼 데이터베이스를 직접 조회하는 서버 컴포넌트는 억지로 모킹해 단위 테스트하기보다, **데이터 조회/변이 함수(DAL, Server Actions)를 Vitest로 검증**하고 **전체 페이지 렌더링과 사용자 흐름을 Playwright로 검증**하는 것이 유지보수성이 훨씬 높습니다.

---

## 16.2 Vitest 환경 구축

Next.js 15 프로젝트에 Vitest와 React Testing Library를 설치합니다. Next.js 15는 React 19를 사용하므로 `@testing-library/react` 최신 버전(v16 이상)을 함께 설치합니다.

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event vite-tsconfig-paths
```

### `vitest.config.ts` 설정

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [tsconfigPaths(), react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./vitest.setup.ts'],
    include: ['**/*.test.{ts,tsx}'],
    exclude: ['node_modules', '.next', 'e2e/**'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      include: ['src/lib/**', 'src/actions/**', 'src/components/**'],
      exclude: ['**/*.d.ts', '**/*.test.{ts,tsx}'],
    },
  },
});
```

### `vitest.setup.ts` 설정

```typescript
// vitest.setup.ts
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach, vi } from 'vitest';

// 각 테스트 후 DOM 정리
afterEach(() => {
  cleanup();
  vi.clearAllMocks();
});
```

### `package.json` 스크립트 추가

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui"
  }
}
```

> **Tip**: 서버 전용 로직(Server Actions, Route Handlers, DAL) 테스트 파일 상단에 `// @vitest-environment node` 디렉티브를 추가하면 `jsdom` 오버헤드 없이 Node.js 환경에서 더 빠르게 실행되며 `Request`/`Response`/`Buffer` 등의 서버 API가 자연스럽게 동작합니다.

---

## 16.3 순수 헬퍼와 Zod 스키마 단위 테스트

가장 먼저 테스트해야 할 대상은 부수 효과가 없는 순수 함수와 입력 검증 스키마입니다.

### 대상 코드: `src/lib/post-utils.ts`

```typescript
// src/lib/post-utils.ts
import { z } from 'zod';

export function createSlug(title: string): string {
  return title
    .trim()
    .toLowerCase()
    .replace(/[^\p{L}\p{N}\s-]/gu, '')
    .replace(/\s+/g, '-')
    .replace(/-+/g, '-')
    .replace(/^-|-$/g, '');
}

export function estimateReadingTime(markdown: string): number {
  const plainText = markdown
    .replace(/```[\s\S]*?```/g, ' ')
    .replace(/[#*_`>~\[\]()!-]/g, ' ')
    .trim();

  if (!plainText) return 1;
  const wordCount = plainText.split(/\s+/).length;
  return Math.max(1, Math.ceil(wordCount / 200));
}

export const postInputSchema = z.object({
  title: z
    .string()
    .trim()
    .min(2, '제목은 2자 이상이어야 합니다.')
    .max(120, '제목은 120자 이하이어야 합니다.'),
  slug: z
    .string()
    .trim()
    .min(2, '슬러그는 2자 이상이어야 합니다.')
    .regex(/^[a-z0-9가-힣-]+$/, '슬러그는 영문 소문자, 숫자, 한글, 하이픈만 사용할 수 있습니다.'),
  content: z
    .string()
    .trim()
    .min(10, '본문은 10자 이상 작성해야 합니다.'),
  published: z.boolean().default(false),
});

export type PostInput = z.infer<typeof postInputSchema>;
```

### 단위 테스트: `src/lib/post-utils.test.ts`

```typescript
// @vitest-environment node
import { describe, expect, it } from 'vitest';
import { createSlug, estimateReadingTime, postInputSchema } from './post-utils';

describe('createSlug', () => {
  it('영문과 공백, 특수문자를 하이픈 슬러그로 변환한다', () => {
    expect(createSlug('Next.js 15: App Router Guide!')).toBe('nextjs-15-app-router-guide');
  });

  it('한글 제목과 연속 공백/하이픈을 정리한다', () => {
    expect(createSlug('  풀스택   블로그 -- 만들기  ')).toBe('풀스택-블로그-만들기');
  });
});

describe('estimateReadingTime', () => {
  it('빈 문자열은 최소 1분을 반환한다', () => {
    expect(estimateReadingTime('')).toBe(1);
  });

  it('코드 블록을 제외한 단어 수를 기준으로 읽기 시간을 계산한다', () => {
    const words = Array.from({ length: 420 }, () => '단어').join(' ');
    const markdown = `# 제목\n\n${words}\n\n\`\`\`ts\nconst x = 1;\n\`\`\``;
    expect(estimateReadingTime(markdown)).toBe(3);
  });
});

describe('postInputSchema', () => {
  it('유효한 입력값을 통과시킨다', () => {
    const result = postInputSchema.safeParse({
      title: 'Next.js 테스트 전략',
      slug: 'nextjs-testing',
      content: 'Vitest와 Playwright로 안정적인 웹 앱을 만듭니다.',
      published: true,
    });
    expect(result.success).toBe(true);
  });

  it('짧은 제목과 잘못된 슬러그에 대해 에러 메시지를 반환한다', () => {
    const result = postInputSchema.safeParse({
      title: 'A',
      slug: 'Invalid Slug!',
      content: '짧음',
    });

    expect(result.success).toBe(false);
    if (!result.success) {
      const errors = result.error.flatten().fieldErrors;
      expect(errors.title?.[0]).toContain('2자 이상');
      expect(errors.slug?.[0]).toContain('하이픈만');
      expect(errors.content?.[0]).toContain('10자 이상');
    }
  });
});
```

---

## 16.4 Server Actions 테스트

Server Actions는 일반 비동기 함수와 비슷하지만, 내부에서 `next/cache`(`revalidatePath`, `revalidateTag`), `next/navigation`(`redirect`), 인증 세션 헬퍼, 데이터베이스 모듈을 호출합니다. `vi.mock()`으로 프레임워크 경계와 DB를 분리하면 모든 분기(비인증, 검증 실패, 중복 슬러그, 정상 저장 후 리다이렉트)를 빠르고 결정론적으로 검증할 수 있습니다.

### 대상 코드: `src/actions/posts.ts`

```typescript
// src/actions/posts.ts
'use server';

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { getSession } from '@/lib/auth';
import { db } from '@/lib/db';
import { postInputSchema } from '@/lib/post-utils';

export type ActionState = {
  error?: string;
  fieldErrors?: Record<string, string[]>;
};

export async function createPostAction(
  _prevState: ActionState,
  formData: FormData,
): Promise<ActionState> {
  const session = await getSession();
  if (!session) {
    return { error: '로그인이 필요합니다.' };
  }

  const parsed = postInputSchema.safeParse({
    title: formData.get('title'),
    slug: formData.get('slug'),
    content: formData.get('content'),
    published: formData.get('published') === 'on',
  });

  if (!parsed.success) {
    return {
      error: '입력값을 확인해 주세요.',
      fieldErrors: parsed.error.flatten().fieldErrors,
    };
  }

  const existing = await db.findPostBySlug(parsed.data.slug);
  if (existing) {
    return {
      error: '이미 사용 중인 슬러그입니다.',
      fieldErrors: { slug: ['다른 슬러그를 입력해 주세요.'] },
    };
  }

  await db.createPost({
    ...parsed.data,
    authorId: session.userId,
  });

  revalidatePath('/');
  revalidatePath('/blog');
  redirect(`/blog/${parsed.data.slug}`);
}
```

### Server Action 테스트: `src/actions/posts.test.ts`

`next/navigation`의 `redirect()`는 실제 Next.js 런타임에서 특수한 예외(`NEXT_REDIRECT`)를 throw하여 흐름을 중단합니다. 테스트에서도 동일하게 예외를 던지도록 모킹해야 `redirect()` 이후 코드가 실행되지 않는지 정확히 검증할 수 있습니다.

```typescript
// @vitest-environment node
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { createPostAction } from './posts';

const mockRevalidatePath = vi.fn();
const mockRedirect = vi.fn((url: string): never => {
  throw new Error(`NEXT_REDIRECT:${url}`);
});

vi.mock('next/cache', () => ({
  revalidatePath: (path: string) => mockRevalidatePath(path),
}));

vi.mock('next/navigation', () => ({
  redirect: (url: string) => mockRedirect(url),
}));

const mockGetSession = vi.fn();
vi.mock('@/lib/auth', () => ({
  getSession: () => mockGetSession(),
}));

const mockFindPostBySlug = vi.fn();
const mockCreatePost = vi.fn();
vi.mock('@/lib/db', () => ({
  db: {
    findPostBySlug: (slug: string) => mockFindPostBySlug(slug),
    createPost: (data: unknown) => mockCreatePost(data),
  },
}));

function buildFormData(overrides: Record<string, string> = {}) {
  const fd = new FormData();
  const data: Record<string, string> = {
    title: '테스트 포스트',
    slug: 'test-post',
    content: '이것은 테스트 본문 내용입니다. 최소 10자 이상입니다.',
    published: 'on',
    ...overrides,
  };
  for (const [key, value] of Object.entries(data)) {
    fd.set(key, value);
  }
  return fd;
}

describe('createPostAction', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('인증되지 않은 요청을 거부한다', async () => {
    mockGetSession.mockResolvedValueOnce(null);

    const result = await createPostAction({}, buildFormData());

    expect(result).toEqual({ error: '로그인이 필요합니다.' });
    expect(mockCreatePost).not.toHaveBeenCalled();
  });

  it('유효성 검증 실패 시 필드 에러를 반환한다', async () => {
    mockGetSession.mockResolvedValueOnce({ userId: 'user-1', role: 'author' });

    const result = await createPostAction({}, buildFormData({ title: 'A' }));

    expect(result.error).toBe('입력값을 확인해 주세요.');
    expect(result.fieldErrors?.title).toBeDefined();
    expect(mockCreatePost).not.toHaveBeenCalled();
  });

  it('중복 슬러그가 있으면 저장하지 않고 에러를 반환한다', async () => {
    mockGetSession.mockResolvedValueOnce({ userId: 'user-1', role: 'author' });
    mockFindPostBySlug.mockResolvedValueOnce({ id: 'post-existing' });

    const result = await createPostAction({}, buildFormData());

    expect(result.error).toBe('이미 사용 중인 슬러그입니다.');
    expect(mockCreatePost).not.toHaveBeenCalled();
  });

  it('유효한 글을 저장한 뒤 캐시를 무효화하고 상세 페이지로 리다이렉트한다', async () => {
    mockGetSession.mockResolvedValueOnce({ userId: 'user-1', role: 'author' });
    mockFindPostBySlug.mockResolvedValueOnce(null);
    mockCreatePost.mockResolvedValueOnce({ id: 'post-1' });

    await expect(createPostAction({}, buildFormData())).rejects.toThrow(
      'NEXT_REDIRECT:/blog/test-post',
    );

    expect(mockCreatePost).toHaveBeenCalledWith({
      title: '테스트 포스트',
      slug: 'test-post',
      content: '이것은 테스트 본문 내용입니다. 최소 10자 이상입니다.',
      published: true,
      authorId: 'user-1',
    });
    expect(mockRevalidatePath).toHaveBeenCalledWith('/');
    expect(mockRevalidatePath).toHaveBeenCalledWith('/blog');
    expect(mockRedirect).toHaveBeenCalledWith('/blog/test-post');
  });
});
```

---

## 16.5 클라이언트 컴포넌트 테스트

`'use client'` 컴포넌트는 `@testing-library/react`와 `@testing-library/user-event`를 사용해 실제 사용자 관점(레이블, 역할, 텍스트)으로 테스트합니다.

```tsx
// src/components/PublishToggle.tsx
'use client';

import { useState } from 'react';

type PublishToggleProps = {
  initialPublished: boolean;
  onChange: (next: boolean) => void;
};

export function PublishToggle({ initialPublished, onChange }: PublishToggleProps) {
  const [published, setPublished] = useState(initialPublished);

  function handleClick() {
    const next = !published;
    setPublished(next);
    onChange(next);
  }

  return (
    <button
      type="button"
      role="switch"
      aria-checked={published}
      onClick={handleClick}
    >
      {published ? '공개됨' : '임시저장'}
    </button>
  );
}
```

```tsx
// src/components/PublishToggle.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { PublishToggle } from './PublishToggle';

describe('PublishToggle', () => {
  it('클릭할 때마다 상태와 콜백 인자를 토글한다', async () => {
    const user = userEvent.setup();
    const handleChange = vi.fn();

    render(<PublishToggle initialPublished={false} onChange={handleChange} />);

    const toggle = screen.getByRole('switch');
    expect(toggle).toHaveAttribute('aria-checked', 'false');
    expect(toggle).toHaveTextContent('임시저장');

    await user.click(toggle);

    expect(toggle).toHaveAttribute('aria-checked', 'true');
    expect(toggle).toHaveTextContent('공개됨');
    expect(handleChange).toHaveBeenCalledWith(true);
  });
});
```

Vitest 실행 결과 예시:

```bash
npm run test:run
```

```text
 ✓ src/lib/post-utils.test.ts (6 tests) 8ms
 ✓ src/actions/posts.test.ts (4 tests) 14ms
 ✓ src/components/PublishToggle.test.tsx (1 test) 42ms

 Test Files  3 passed (3)
      Tests  11 passed (11)
   Start at  10:15:22
   Duration  812ms
```

---

## 16.6 Playwright E2E 테스트 구축

Playwright는 Chromium, Firefox, WebKit을 실제 헤드리스 브라우저로 제어하여 Next.js의 서버 렌더링, 스트리밍(`Suspense`), 클라이언트 라우팅, 쿠키 기반 인증, 에러 바운더리를 실제 사용자와 똑같이 검증합니다.

### 설치 및 초기화

```bash
npm init playwright@latest
```

설치 과정에서 TypeScript 선택, 테스트 디렉터리 `e2e`, GitHub Actions 워크플로 생성 여부를 지정할 수 있습니다.

### `playwright.config.ts` 구성

로컬 개발 시에는 `npm run dev`를, CI 환경에서는 실제 배포와 동일한 `npm run start`(사전 `npm run build` 필요)를 자동으로 띄우도록 `webServer`를 설정합니다.

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

const isCI = Boolean(process.env.CI);
const baseURL = process.env.PLAYWRIGHT_BASE_URL || 'http://127.0.0.1:3000';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: isCI,
  retries: isCI ? 2 : 0,
  workers: isCI ? 1 : undefined,
  reporter: isCI
    ? [['github'], ['html', { open: 'never' }]]
    : [['list'], ['html', { open: 'on-failure' }]],
  use: {
    baseURL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    {
      name: 'setup',
      testMatch: /.*\.setup\.ts/,
    },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
      dependencies: ['setup'],
    },
    {
      name: 'mobile-chrome',
      use: { ...devices['Pixel 7'] },
      dependencies: ['setup'],
    },
  ],
  webServer: {
    command: isCI ? 'npm run start' : 'npm run dev',
    url: baseURL,
    reuseExistingServer: !isCI,
    timeout: 120 * 1000,
    env: {
      NEXT_PUBLIC_SITE_URL: baseURL,
    },
  },
});
```

### 인증 상태 재사용 (`storageState`)

매 테스트마다 로그인 폼을 반복 제출하면 테스트가 느려집니다. `setup` 프로젝트에서 한 번 로그인한 뒤 쿠키를 `playwright/.auth/user.json`에 저장하고, 인증이 필요한 테스트 파일에서만 `test.use({ storageState })`로 재사용합니다.

```typescript
// e2e/auth.setup.ts
import { expect, test as setup } from '@playwright/test';
import path from 'node:path';

const authFile = path.join(__dirname, '../playwright/.auth/user.json');

setup('관리자 세션 저장', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('이메일').fill(process.env.TEST_USER_EMAIL ?? 'admin@example.com');
  await page.getByLabel('비밀번호').fill(process.env.TEST_USER_PASSWORD ?? 'password1234!');
  await page.getByRole('button', { name: '로그인' }).click();

  await expect(page).toHaveURL(/\/admin/);
  await page.context().storageState({ path: authFile });
});
```

> **주의**: `playwright/.auth/` 디렉터리에는 세션 쿠키가 저장되므로 반드시 `.gitignore`에 추가하세요.

### 핵심 사용자 여정 테스트: `e2e/blog-flow.spec.ts`

```typescript
// e2e/blog-flow.spec.ts
import { expect, test } from '@playwright/test';

test.describe('공개 블로그 탐색', () => {
  test('목록에서 상세 페이지로 이동하고 메타데이터가 올바르게 렌더링된다', async ({ page }) => {
    await page.goto('/blog');

    await expect(page.getByRole('heading', { level: 1 })).toBeVisible();

    const firstPostLink = page.locator('article a').first();
    const postTitle = await firstPostLink.textContent();
    await firstPostLink.click();

    await expect(page).toHaveURL(/\/blog\/.+/);
    if (postTitle) {
      await expect(page.getByRole('heading', { level: 1 })).toContainText(postTitle.trim());
    }
    await expect(page.locator('meta[property="og:title"]')).toHaveAttribute('content', /.+/);
  });

  test('비인증 사용자가 /admin에 접근하면 /login으로 리다이렉트된다', async ({ page }) => {
    await page.goto('/admin');
    await expect(page).toHaveURL(/\/login/);
  });
});

test.describe('관리자 글 작성 흐름', () => {
  test.use({ storageState: 'playwright/.auth/user.json' });

  test('새 마크다운 글을 작성하고 발행 후 상세 페이지에서 확인한다', async ({ page }) => {
    const slug = `e2e-post-${Date.now()}`;

    await page.goto('/admin/posts/new');
    await page.getByLabel('제목').fill('Playwright E2E 검증 글');
    await page.getByLabel('슬러그').fill(slug);
    await page.getByLabel('본문').fill('## E2E 테스트\n\nApp Router Server Action으로 저장되었습니다.');
    await page.getByLabel('즉시 공개').check();
    await page.getByRole('button', { name: '발행하기' }).click();

    await expect(page).toHaveURL(new RegExp(`/blog/${slug}$`));
    await expect(page.getByRole('heading', { name: 'Playwright E2E 검증 글' })).toBeVisible();
    await expect(page.getByRole('heading', { name: 'E2E 테스트' })).toBeVisible();
  });
});
```

---

## 16.7 GitHub Actions CI 통합

CI에서는 ① 린트·타입 체크·Vitest 단위/통합 테스트, ② 프로덕션 빌드 + PostgreSQL 서비스 컨테이너 + Playwright E2E 테스트를 병렬 잡(job)으로 분리하면 피드백 속도가 빠릅니다.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  unit-and-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm run test:run

  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres_password
          POSTGRES_DB: nextjs_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd="pg_isready -U postgres"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=5

    env:
      DATABASE_URL: postgresql://postgres:postgres_password@localhost:5432/nextjs_test
      SESSION_SECRET: ci-only-session-secret-change-in-production-32bytes
      NEXT_PUBLIC_SITE_URL: http://127.0.0.1:3000

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npx playwright install --with-deps chromium

      - name: DB 스키마 적용 및 시드
        run: |
          npx drizzle-kit push --force
          npm run db:seed

      - name: 프로덕션 빌드
        run: npm run build

      - name: Playwright E2E 실행
        run: npx playwright test --project=setup --project=chromium

      - name: 실패 리포트 업로드
        uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: |
            playwright-report/
            test-results/
          retention-days: 7
```

---

## 16.8 모범 사례와 자주 겪는 함정

### 모범 사례
- **접근성 기반 로케이터 우선**: CSS 클래스(`.btn-primary`) 대신 `getByRole`, `getByLabel`, `getByText`를 사용하면 UI 리팩터링에 강하고 접근성도 동시에 검증됩니다.
- **테스트 데이터 격리**: E2E 테스트가 생성하는 리소스에는 `Date.now()`나 `crypto.randomUUID()` 접미사를 붙이거나, 테스트 후 정리 API/DB 롤백을 수행하세요.
- **실패 시 Trace 활용**: `trace: 'on-first-retry'`를 켜두면 CI에서만 간헐적으로 깨지는 플레이키(flaky) 테스트의 DOM 스냅샷, 네트워크 요청, 콘솔 로그를 시간순으로 재생할 수 있습니다.

### 자주 겪는 함정
1. **Vitest에서 `next/navigation` `redirect()` 미모킹**: 실제 함수가 실행되면 예상치 못한 에러(`Invariant: Method expects to have requestAsyncStorage`)가 발생합니다. 반드시 모킹하고 `NEXT_REDIRECT:<url>`을 던지도록 구성하세요.
2. **Playwright에서 `npm run dev`로 CI 실행**: 개발 서버는 온디맨드 컴파일 때문에 첫 요청이 느려 타임아웃이 잦고, 프로덕션 전용 에러(예: `useSearchParams`의 `Suspense` 누락)를 놓칩니다. CI에서는 항상 `next build` 후 `next start`로 실행하세요.
3. **고정 대기(`page.waitForTimeout(2000)`) 사용**: 불필요하게 테스트가 느려지고 환경에 따라 깨집니다. 대신 `await expect(locator).toBeVisible()` 같은 웹 우선 단언(Web-First Assertion)을 사용하세요.

---

## 요약

- Next.js App Router에서는 **단위/통합 테스트(Vitest)**와 **E2E 테스트(Playwright)**의 역할을 명확히 분리하는 것이 핵심입니다.
- **비동기 서버 컴포넌트**는 Vitest에서 직접 모킹하지 않고, 내부의 순수 함수·Zod 스키마·Server Actions·DAL을 Vitest로 검증합니다.
- **Playwright**의 `storageState`로 로그인 세션을 재사용하고, CI에서는 `next build` + `next start`와 PostgreSQL 서비스 컨테이너로 프로덕션에 가까운 환경을 검증합니다.
- 실패 시 `playwright-report`와 `trace` 아티팩트를 업로드하면 원격 CI 디버깅 시간이 크게 줄어듭니다.

---

## 연습문제

1. `src/actions/posts.ts`에 `deletePostAction(id: string)`을 추가하고, ① 비인증 요청, ② 다른 작성자의 글 삭제 시도(403), ③ 정상 삭제 후 `revalidatePath('/blog')` 호출 여부를 검증하는 Vitest 테스트를 작성하세요.
2. `src/lib/post-utils.ts`의 `createSlug` 함수가 이모지, 마침표, 연속 하이픈(`---`)만 포함된 입력에 대해 빈 문자열 대신 안전한 기본값이나 검증 오류를 반환하도록 개선하고 테스트를 추가하세요.
3. Playwright에서 `/blog/non-existent-slug`로 접속했을 때 `not-found.tsx`가 404 상태 코드와 함께 렌더링되는지 검증하는 E2E 테스트를 작성하세요.
4. GitHub Actions 워크플로에 Vitest 커버리지 리포트를 PR 요약(`$GITHUB_STEP_SUMMARY`)으로 출력하는 단계를 추가해 보세요.

---

[◀ 이전: 15장. 성능 최적화와 Core Web Vitals](ch15-성능최적화와CoreWebVitals.md) | [📖 목차](00-목차.md) | [다음: 17장. 배포 전략: Vercel과 Docker ▶](ch17-배포전략_Vercel과Docker.md)
