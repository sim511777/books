# 11장. 인증과 세션 (Auth.js)

[◀ 이전: 10장. 미들웨어와 리다이렉트](ch10-미들웨어와리다이렉트.md) | [📖 목차](00-목차.md) | [다음: 12장. 데이터베이스와 ORM (Drizzle) ▶](ch12-데이터베이스와ORM_Drizzle.md)

---

인증(Authentication)과 인가(Authorization)는 풀스택 애플리케이션에서 가장 실수하기 쉽고, 한 번의 실수가 치명적인 보안 사고로 이어지는 영역입니다. 10장에서 확인했듯이 **미들웨어만으로는 안전한 인증 구조를 완성할 수 없습니다.**

이 장에서는 Next.js 15 App Router 환경에서 **Auth.js v5(`next-auth@beta`)**를 설정하고, 세션 쿠키 보안 옵션, **Data Access Layer(DAL)** 패턴, **역할 기반 접근 제어(RBAC)**, 그리고 **CSRF 방어**를 실전 코드로 구현합니다.

---

## 11.1 Auth.js v5 설치와 기본 설정

Next.js 15와 React 19를 지원하는 Auth.js v5를 설치합니다.

```bash
npm install next-auth@beta server-only
npx auth secret
```

`npx auth secret` 명령은 `.env.local`에 암호학적으로 안전한 `AUTH_SECRET` 값을 자동 생성합니다. OAuth 프로바이더(예: GitHub)를 연동할 경우 `.env.local`에 다음 환경 변수를 추가합니다.

```bash
AUTH_SECRET="생성된_랜덤_시크릿"
AUTH_GITHUB_ID="github_oauth_client_id"
AUTH_GITHUB_SECRET="github_oauth_client_secret"
```

### Edge 호환 설정 분리 (`auth.config.ts` vs `auth.ts`)

미들웨어(Edge Runtime)에서도 Auth.js를 활용하려면 DB 어댑터나 Node.js 모듈을 제외한 가벼운 설정을 `auth.config.ts`로 분리하고, 전체 설정은 `auth.ts`에서 확장합니다.

```typescript
// auth.config.ts
import type { NextAuthConfig } from 'next-auth';
import GitHub from 'next-auth/providers/github';

export const authConfig: NextAuthConfig = {
  providers: [GitHub],
  pages: {
    signIn: '/login',
  },
  session: {
    strategy: 'jwt',
    maxAge: 60 * 60 * 24 * 7, // 7일
  },
  callbacks: {
    jwt({ token, user }) {
      if (user) {
        token.id = user.id;
        token.role = user.role ?? 'USER';
      }
      return token;
    },
    session({ session, token }) {
      if (session.user) {
        session.user.id = token.id as string;
        session.user.role = (token.role as 'USER' | 'ADMIN') ?? 'USER';
      }
      return session;
    },
  },
};
```

```typescript
// auth.ts
import NextAuth from 'next-auth';
import { authConfig } from './auth.config';

export const { handlers, auth, signIn, signOut } = NextAuth({
  ...authConfig,
});
```

TypeScript에서 `session.user.id`와 `session.user.role`을 타입 안전하게 사용하려면 모듈 타입을 확장합니다.

```typescript
// types/next-auth.d.ts
import type { DefaultSession } from 'next-auth';

declare module 'next-auth' {
  interface Session {
    user: {
      id: string;
      role: 'USER' | 'ADMIN';
    } & DefaultSession['user'];
  }

  interface User {
    role?: 'USER' | 'ADMIN';
  }
}
```

### Auth.js Route Handler 연결

```typescript
// app/api/auth/[...nextauth]/route.ts
import { handlers } from '@/auth';

export const { GET, POST } = handlers;
```

---

## 11.2 세션 쿠키와 보안 속성

Auth.js v5는 기본적으로 프로덕션 환경(HTTPS)에서 세션 쿠키에 다음 보안 속성을 자동 적용합니다.

| 쿠키 속성 | 역할 | 기본값 (Auth.js) |
|---|---|---|
| `HttpOnly` | 자바스크립트(`document.cookie`) 접근 차단 (XSS 방어) | `true` |
| `Secure` | HTTPS 연결에서만 쿠키 전송 | 프로덕션 `true` |
| `SameSite` | 교차 출처 요청 시 쿠키 전송 제한 (CSRF 방어) | `'lax'` |
| `__Secure-` / `__Host-` 접두어 | 도메인·경로 위변조 방지 | 프로덕션 자동 적용 |

> **주의**: 세션 토큰이나 JWT를 `localStorage`나 일반 클라이언트 상태에 저장하지 마세요. XSS 공격 한 번으로 토큰이 탈취됩니다.

---

## 11.3 Data Access Layer(DAL) 패턴

Next.js 공식 문서가 강력히 권장하는 보안 아키텍처는 **Data Access Layer(DAL)**입니다. 데이터베이스나 민감한 비즈니스 로직에 접근하는 모든 함수를 `lib/dal.ts`에 모으고, 파일 최상단에 `import 'server-only'`를 선언해 클라이언트 번들로 유입되는 것을 빌드 시점에 차단합니다.

```typescript
// lib/dal.ts
import 'server-only';
import { cache } from 'react';
import { redirect } from 'next/navigation';
import { auth } from '@/auth';

export type UserRole = 'USER' | 'ADMIN';

export type CurrentUser = {
  id: string;
  name: string | null;
  email: string | null;
  role: UserRole;
};

/**
 * 현재 요청의 세션을 검증하고 사용자 정보를 반환합니다.
 * React cache()로 감싸 동일 렌더링 트리 내 중복 검증을 방지합니다.
 */
export const verifySession = cache(async (): Promise<CurrentUser> => {
  const session = await auth();

  if (!session?.user?.id) {
    redirect('/login');
  }

  return {
    id: session.user.id,
    name: session.user.name ?? null,
    email: session.user.email ?? null,
    role: session.user.role,
  };
});

/**
 * 특정 역할(RBAC)을 요구하는 보호된 작업에서 호출합니다.
 */
export async function requireRole(allowedRoles: UserRole[]): Promise<CurrentUser> {
  const user = await verifySession();

  if (!allowedRoles.includes(user.role)) {
    throw new Error('FORBIDDEN: 접근 권한이 없습니다.');
  }

  return user;
}
```

### Server Component와 Server Action에서 DAL 사용

```tsx
// app/admin/page.tsx
import { requireRole } from '@/lib/dal';

export default async function AdminPage() {
  const user = await requireRole(['ADMIN']);

  return (
    <main className="mx-auto max-w-4xl p-8">
      <h1 className="text-2xl font-bold">관리자 대시보드</h1>
      <p className="mt-2 text-zinc-600">
        {user.name ?? user.email}님 ({user.role})으로 로그인되었습니다.
      </p>
    </main>
  );
}
```

```typescript
// app/actions/post-actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { verifySession } from '@/lib/dal';

export async function deletePostAction(postId: string, authorId: string) {
  const user = await verifySession();

  // RBAC + 리소스 소유권(Ownership) 동시 검증
  const isOwner = user.id === authorId;
  const isAdmin = user.role === 'ADMIN';

  if (!isOwner && !isAdmin) {
    return { ok: false as const, error: '이 글을 삭제할 권한이 없습니다.' };
  }

  // 실제 DB 삭제 로직 (12장 Drizzle ORM에서 연결)
  console.log(`Deleting post ${postId} by user ${user.id}`);

  revalidatePath('/posts');
  return { ok: true as const };
}
```

로그인/로그아웃 UI는 Server Action으로 깔끔하게 연결할 수 있습니다.

```tsx
// app/login/page.tsx
import { signIn } from '@/auth';

export default function LoginPage() {
  return (
    <main className="flex min-h-[60vh] items-center justify-center p-6">
      <form
        action={async () => {
          'use server';
          await signIn('github', { redirectTo: '/dashboard' });
        }}
        className="w-full max-w-sm rounded-xl border p-8 text-center shadow-sm"
      >
        <h1 className="text-xl font-bold">로그인</h1>
        <p className="mt-2 text-sm text-zinc-500">
          GitHub 계정으로 간편하게 시작하세요.
        </p>
        <button
          type="submit"
          className="mt-6 w-full rounded-lg bg-zinc-900 px-4 py-2.5 text-sm font-medium text-white hover:bg-zinc-800"
        >
          GitHub로 계속하기
        </button>
      </form>
    </main>
  );
}
```

---

## 11.4 CSRF(교차 사이트 요청 위조) 방어 전략

Next.js App Router는 기본적으로 **Server Action**에 강력한 CSRF 방어를 내장하고 있습니다.

1. **`Origin` vs `Host` 헤더 자동 비교**: Server Action 호출 시 요청의 `Origin` 헤더와 서버의 `Host` 헤더가 일치하지 않으면 요청을 거부합니다.
2. **POST 전용 메서드**: 상태 변경이 일어나는 Server Action은 `POST`로만 호출됩니다.
3. **`SameSite=Lax` 쿠키**: 외부 사이트의 폼 제출이나 `fetch`에서 세션 쿠키가 자동 첨부되지 않습니다.

반면, 직접 작성한 **Route Handler(`POST /api/...`)**에는 Server Action의 자동 Origin 검증이 적용되지 않습니다. 민감한 상태 변경 API에는 Origin 검증 유틸리티를 직접 추가하는 것이 안전합니다.

```typescript
// lib/csrf.ts
import { NextRequest } from 'next/server';

export function isSameOriginRequest(request: NextRequest): boolean {
  const origin = request.headers.get('origin');
  const host = request.headers.get('x-forwarded-host') ?? request.headers.get('host');

  if (!origin || !host) return false;

  try {
    return new URL(origin).host === host;
  } catch {
    return false;
  }
}
```

---

## 11.5 모범 사례와 흔한 실수

### 모범 사례
1. **데이터 반환 시 DTO 최소화**: DB에서 조회한 사용자 객체 전체를 클라이언트로 넘기지 말고, `id`, `name`, `role`처럼 화면에 필요한 필드만 추려 반환하세요.
2. **다층 방어(Defense in Depth)**: 미들웨어(빠른 UX 리다이렉트) + DAL(`verifySession`/`requireRole`) + 리소스 소유권 검증을 함께 적용하세요.
3. **로그아웃/권한 변경 즉시 반영이 필요하면 DB 세션 전략 고려**: JWT는 만료 전까지 역할 변경이 즉시 반영되지 않을 수 있습니다.

### 흔한 실수
1. **`layout.tsx`에서만 인증 체크**: Next.js의 Partial Rendering 특성상 레이아웃은 하위 페이지 이동 시 재실행되지 않을 수 있습니다. 데이터에 접근하는 **각 `page.tsx`와 Server Action 내부 DAL**에서 검증해야 합니다.
2. **Client Component에 `isAdmin` 불리언을 믿고 API를 개방**: UI 버튼 숨김은 보안이 아닙니다. 항상 서버에서 권한을 다시 검증하세요.
3. **비밀번호/토큰을 Server Action 응답이나 Props로 직렬화**: 민감 필드는 `select` 단계에서 아예 제외하세요.

---

## 요약

- Auth.js v5(`next-auth@beta`)는 Edge 호환 설정(`auth.config.ts`)과 전체 설정(`auth.ts`)을 분리해 Next.js 15 App Router와 매끄럽게 통합됩니다.
- 세션 쿠키는 `HttpOnly`, `Secure`, `SameSite=Lax` 속성으로 보호하며, 절대 `localStorage`에 저장하지 않습니다.
- `server-only`와 React `cache()`를 활용한 **DAL(Data Access Layer)** 패턴으로 모든 데이터 접근 지점에서 인증과 RBAC/소유권을 검증합니다.
- Server Action은 자동 `Origin`/`Host` 검증으로 CSRF를 방어하지만, 일반 Route Handler는 별도의 출처 검증이 필요합니다.

## 연습문제

1. Auth.js v5를 프로젝트에 설치하고 `auth.config.ts`, `auth.ts`, `app/api/auth/[...nextauth]/route.ts`를 구성해 GitHub OAuth 로그인/로그아웃 흐름을 완성하세요.
2. `lib/dal.ts`에 `verifySession()`과 `requireRole(['ADMIN'])` 함수를 작성하고, 일반 사용자(`USER`)가 `/admin`에 접근할 때 접근이 차단되는지 확인하세요.
3. `deletePostAction`처럼 작성자 본인 또는 `ADMIN`만 실행할 수 있는 Server Action을 작성하고, 다른 사용자의 `authorId`를 넘겼을 때 오류 응답이 반환되는지 테스트하세요.
4. `isSameOriginRequest` 헬퍼를 Route Handler에 적용해, 다른 `Origin` 헤더를 실어 보낸 `curl` 요청이 `403 Forbidden`으로 거부되는지 확인하세요.

---

[◀ 이전: 10장. 미들웨어와 리다이렉트](ch10-미들웨어와리다이렉트.md) | [📖 목차](00-목차.md) | [다음: 12장. 데이터베이스와 ORM (Drizzle) ▶](ch12-데이터베이스와ORM_Drizzle.md)
