# 6장. Server Actions와 폼 처리

[◀ 이전: 5장. 스트리밍과 Suspense](ch05-스트리밍과Suspense.md) | [📖 목차](00-목차.md) | [다음: 7장. Route Handlers와 API ▶](ch07-RouteHandlers와API.md)

---

## 학습 목표

- `'use server'` 디렉티브로 Server Actions를 정의하고 호출하는 방식을 이해한다.
- **Zod**를 이용해 서버 측 입력값 검증과 타입 안전한 에러 메시지 반환을 구현한다.
- React 19의 `useActionState`, `useFormStatus` 훅으로 폼 상태와 제출 중 UI를 관리한다.
- `useOptimistic`으로 네트워크 응답 전에 즉각 반응하는 낙관적 UI(Optimistic UI)를 만든다.
- Server Action은 **공개 HTTP 엔드포인트**라는 점을 인지하고 인증·인가·검증 보안 체크를 적용한다.

---

## 6.1 Server Actions란?

**Server Actions**는 서버에서만 실행되는 비동기 함수를 클라이언트나 서버 컴포넌트에서 직접 호출할 수 있게 해주는 React 19 / Next.js 15의 핵심 기능입니다. 별도의 REST API Route를 만들고 클라이언트에서 `fetch('/api/...')`와 `JSON.stringify`를 반복 작성하지 않아도, 폼 제출과 데이터 변경(Mutation)을 간결하게 처리할 수 있습니다.

### 정의 방법 두 가지

#### 1) 전용 파일 최상단에 `'use server'` 선언 (권장)

```typescript
// app/actions/todo.ts
'use server';

import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';

export async function addTodo(formData: FormData) {
  const title = String(formData.get('title') ?? '').trim();
  if (!title) return;

  await db.todo.create({ data: { title, completed: false } });
  revalidatePath('/todos');
}
```

#### 2) 서버 컴포넌트 내부 함수에 `'use server'` 선언

```tsx
// app/todos/page.tsx
import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';

export default async function TodosPage() {
  const todos = await db.todo.findMany({ orderBy: { createdAt: 'desc' } });

  async function createQuickTodo(formData: FormData) {
    'use server';
    const title = String(formData.get('title') ?? '').trim();
    if (!title) return;

    await db.todo.create({ data: { title, completed: false } });
    revalidatePath('/todos');
  }

  return (
    <main className="mx-auto max-w-lg p-6 space-y-6">
      <form action={createQuickTodo} className="flex gap-2">
        <input
          name="title"
          required
          placeholder="할 일을 입력하세요"
          className="flex-1 rounded border px-3 py-2"
        />
        <button type="submit" className="rounded bg-blue-600 px-4 py-2 text-white">
          추가
        </button>
      </form>

      <ul className="divide-y">
        {todos.map((todo) => (
          <li key={todo.id} className="py-2">{todo.title}</li>
        ))}
      </ul>
    </main>
  );
}
```

> **참고**: 클라이언트 컴포넌트에서는 인라인 `'use server'` 함수를 정의할 수 없으며, 별도 파일(`app/actions/*.ts`)에 선언된 Server Action을 `import`해서 사용해야 합니다.

### 동작 원리 요약

Next.js는 빌드 시 각 Server Action에 고유한 액션 ID를 부여합니다. 브라우저가 폼을 제출하면 Next.js는 자동으로 **POST 요청**을 현재 URL로 보내며, 서버는 해당 액션 ID를 찾아 함수를 실행한 뒤 `revalidatePath` / `revalidateTag` 결과와 함께 갱신된 UI(RSC Payload)를 **단일 왕복(Round-trip)**으로 돌려줍니다.

---

## 6.2 Zod로 서버 측 입력값 검증하기

HTML의 `required`나 `minLength` 속성은 브라우저 개발자 도구로 쉽게 우회할 수 있습니다. **모든 입력값은 반드시 서버에서 Zod 같은 스키마 검증 라이브러리로 다시 검증**해야 합니다.

```bash
npm install zod
```

```typescript
// app/actions/post.ts
'use server';

import { revalidatePath } from 'next/cache';
import { z } from 'zod';
import { db } from '@/lib/db';

const CreatePostSchema = z.object({
  title: z
    .string()
    .trim()
    .min(2, '제목은 2자 이상 입력해야 합니다.')
    .max(100, '제목은 100자 이하로 입력해 주세요.'),
  content: z
    .string()
    .trim()
    .min(10, '본문은 최소 10자 이상 작성해 주세요.'),
});

export interface ActionState {
  status: 'idle' | 'success' | 'error';
  message: string;
  fieldErrors?: {
    title?: string[];
    content?: string[];
  };
}

export async function createPost(
  _prevState: ActionState,
  formData: FormData
): Promise<ActionState> {
  const parsed = CreatePostSchema.safeParse({
    title: formData.get('title'),
    content: formData.get('content'),
  });

  if (!parsed.success) {
    return {
      status: 'error',
      message: '입력값을 다시 확인해 주세요.',
      fieldErrors: parsed.error.flatten().fieldErrors,
    };
  }

  try {
    await db.post.create({
      data: {
        title: parsed.data.title,
        content: parsed.data.content,
      },
    });
  } catch (error) {
    console.error('createPost failed:', error);
    return {
      status: 'error',
      message: '서버 오류로 게시글을 저장하지 못했습니다.',
    };
  }

  revalidatePath('/posts');
  return {
    status: 'success',
    message: '게시글이 등록되었습니다.',
  };
}
```

> **팁**: 예상 가능한 검증 실패는 `throw` 대신 **구조화된 상태 객체(`ActionState`)로 반환**하세요. 그래야 전체 페이지가 `error.tsx`로 덮이지 않고, 해당 입력 필드 바로 아래에 친절한 안내 문구를 표시할 수 있습니다.

---

## 6.3 React 19 `useActionState`와 `useFormStatus`

React 19에서는 기존 `useFormState`가 **`useActionState`**로 정식 통합되었고, 반환값에 `isPending` 불리언 상태가 기본 포함되었습니다.

### `useActionState`로 폼 상태와 에러 표시

```tsx
// components/PostForm.tsx
'use client';

import { useActionState } from 'react';
import { createPost, type ActionState } from '@/app/actions/post';
import { SubmitButton } from '@/components/SubmitButton';

const initialState: ActionState = {
  status: 'idle',
  message: '',
};

export function PostForm() {
  const [state, formAction, isPending] = useActionState(createPost, initialState);

  return (
    <form action={formAction} className="space-y-4 max-w-xl" aria-busy={isPending}>
      <div>
        <label htmlFor="title" className="block text-sm font-medium mb-1">
          제목
        </label>
        <input
          id="title"
          name="title"
          type="text"
          className="w-full rounded border px-3 py-2"
          aria-invalid={Boolean(state.fieldErrors?.title)}
        />
        {state.fieldErrors?.title && (
          <p className="mt-1 text-sm text-red-600">{state.fieldErrors.title[0]}</p>
        )}
      </div>

      <div>
        <label htmlFor="content" className="block text-sm font-medium mb-1">
          본문
        </label>
        <textarea
          id="content"
          name="content"
          rows={5}
          className="w-full rounded border px-3 py-2"
          aria-invalid={Boolean(state.fieldErrors?.content)}
        />
        {state.fieldErrors?.content && (
          <p className="mt-1 text-sm text-red-600">{state.fieldErrors.content[0]}</p>
        )}
      </div>

      {state.message && (
        <p
          role="status"
          className={
            state.status === 'success' ? 'text-sm text-green-700' : 'text-sm text-red-600'
          }
        >
          {state.message}
        </p>
      )}

      <SubmitButton idleLabel="게시글 등록" pendingLabel="등록 중..." />
    </form>
  );
}
```

### `useFormStatus`로 재사용 가능한 제출 버튼 만들기

`useFormStatus`는 반드시 **`<form>`의 자식 컴포넌트 내부**에서 호출해야 합니다. 같은 컴포넌트 안에 `<form>`과 `useFormStatus()`를 함께 두면 `pending` 값이 항상 `false`로 나옵니다.

```tsx
// components/SubmitButton.tsx
'use client';

import { useFormStatus } from 'react-dom';

interface SubmitButtonProps {
  idleLabel: string;
  pendingLabel: string;
}

export function SubmitButton({ idleLabel, pendingLabel }: SubmitButtonProps) {
  const { pending } = useFormStatus();

  return (
    <button
      type="submit"
      disabled={pending}
      className="rounded bg-blue-600 px-4 py-2 text-white disabled:cursor-not-allowed disabled:opacity-60"
    >
      {pending ? pendingLabel : idleLabel}
    </button>
  );
}
```

---

## 6.4 `useOptimistic`으로 낙관적 UI 구현하기

좋아요 버튼이나 할 일 완료 토글처럼 성공 확률이 높은 작업은 서버 응답을 기다리지 않고 화면을 즉시 갱신하는 **낙관적 UI(Optimistic UI)**가 UX를 크게 향상시킵니다. 서버 요청이 실패하면 React가 자동으로 원래 상태로 되돌려 줍니다.

```tsx
// components/TodoListClient.tsx
'use client';

import { useOptimistic, useTransition } from 'react';
import { toggleTodo } from '@/app/actions/todo';

export interface TodoItem {
  id: string;
  title: string;
  completed: boolean;
}

export function TodoListClient({ initialTodos }: { initialTodos: TodoItem[] }) {
  const [isPending, startTransition] = useTransition();
  const [optimisticTodos, addOptimisticToggle] = useOptimistic(
    initialTodos,
    (currentTodos, targetId: string) =>
      currentTodos.map((todo) =>
        todo.id === targetId ? { ...todo, completed: !todo.completed } : todo
      )
  );

  function handleToggle(id: string) {
    startTransition(async () => {
      addOptimisticToggle(id);
      await toggleTodo(id);
    });
  }

  return (
    <ul className="divide-y" aria-busy={isPending}>
      {optimisticTodos.map((todo) => (
        <li key={todo.id} className="flex items-center gap-3 py-2">
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => handleToggle(todo.id)}
            className="h-4 w-4"
          />
          <span className={todo.completed ? 'line-through text-gray-400' : ''}>
            {todo.title}
          </span>
        </li>
      ))}
    </ul>
  );
}
```

```typescript
// app/actions/todo.ts (추가 함수)
'use server';

import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';

export async function toggleTodo(id: string) {
  const existing = await db.todo.findUnique({ where: { id } });
  if (!existing) {
    throw new Error('존재하지 않는 항목입니다.');
  }

  await db.todo.update({
    where: { id },
    data: { completed: !existing.completed },
  });

  revalidatePath('/todos');
}
```

---

## 6.5 Server Actions 보안 체크리스트

> **중요**: Server Action은 컴파일 시 **누구나 `POST` 요청을 보낼 수 있는 공개 HTTP 엔드포인트**로 노출됩니다. UI에서 버튼을 숨기거나 페이지를 보호했더라도, 액션 함수 자체에서 직접 검증하지 않으면 공격자가 직접 호출할 수 있습니다.

반드시 다음 4가지를 확인하세요.

1. **인증(Authentication) 검증**: 액션 첫 줄에서 현재 세션을 확인합니다.
2. **인가(Authorization) 검증**: 해당 사용자가 이 리소스를 수정/삭제할 권한(소유자 여부, 관리자 역할)이 있는지 DB 기준으로 확인합니다.
3. **입력 검증(Input Validation)**: `FormData`나 인자로 넘어온 모든 값은 Zod 등으로 화이트리스트 검증합니다.
4. **민감 데이터 노출 방지**: 클라이언트로 반환할 객체에 `passwordHash`, 내부 토큰 등이 포함되지 않게 필요한 필드만 반환합니다.

```typescript
// app/actions/delete-post.ts
'use server';

import { revalidatePath } from 'next/cache';
import { z } from 'zod';
import { auth } from '@/lib/auth';
import { db } from '@/lib/db';

const PostIdSchema = z.string().cuid();

export async function deletePost(rawPostId: string) {
  // 1. 인증 확인
  const session = await auth();
  if (!session?.user?.id) {
    return { ok: false, error: '로그인이 필요합니다.' };
  }

  // 2. 입력값 검증
  const parsedId = PostIdSchema.safeParse(rawPostId);
  if (!parsedId.success) {
    return { ok: false, error: '잘못된 게시글 ID입니다.' };
  }

  // 3. 인가(소유자 또는 관리자) 확인
  const post = await db.post.findUnique({
    where: { id: parsedId.data },
    select: { id: true, authorId: true },
  });

  if (!post) {
    return { ok: false, error: '게시글을 찾을 수 없습니다.' };
  }

  const isOwner = post.authorId === session.user.id;
  const isAdmin = session.user.role === 'ADMIN';
  if (!isOwner && !isAdmin) {
    return { ok: false, error: '삭제 권한이 없습니다.' };
  }

  await db.post.delete({ where: { id: post.id } });
  revalidatePath('/posts');

  return { ok: true };
}
```

> **주의**: `deletePost`의 두 번째 인자로 `userId`나 `role`을 클라이언트에서 받지 마세요. 항상 서버 세션(`auth()`)에서 직접 읽어와야 위변조를 막을 수 있습니다.

---

## 6.6 자주 하는 실수와 모범 사례

- **`useFormStatus` 위치 실수**: `<form>`을 렌더링하는 같은 컴포넌트에서 호출하지 말고, 버튼 같은 자식 컴포넌트로 분리하세요.
- **클로저 변수 직렬화 주의**: 인라인 Server Action이 주변의 큰 객체나 민감한 변수를 클로저로 캡처하면 암호화되어 클라이언트로 왕복할 수 있습니다. 가능한 한 필요한 ID만 명시적으로 인자로 넘기고 DB에서 다시 조회하세요.
- **GET 성격의 데이터 조회에 Server Action 남용 금지**: Server Action은 **변경(Mutation)** 용도입니다. 데이터 읽기는 서버 컴포넌트에서 직접 하거나 Route Handler(`GET`)를 사용하세요.

---

## 요약

- Server Actions(`'use server'`)는 별도의 API Route 없이도 폼 제출과 데이터 변경을 타입 안전하게 처리할 수 있게 해줍니다.
- **Zod**를 사용해 서버에서 모든 입력값을 검증하고, 예상 가능한 오류는 구조화된 상태 객체로 반환하세요.
- React 19의 **`useActionState`**로 폼 결과·필드 에러·제출 중 상태를 관리하고, **`useFormStatus`**로 재사용 가능한 제출 버튼을 만드세요.
- **`useOptimistic`** + `useTransition`을 조합하면 실패 시 자동 롤백되는 즉각적인 낙관적 UI를 구현할 수 있습니다.
- 모든 Server Action은 공개 엔드포인트이므로 **인증 → 입력 검증 → 인가** 순서를 습관화하세요.

---

## 연습문제

1. **회원가입 폼 제작**: 이메일, 비밀번호, 비밀번호 확인 필드를 갖는 회원가입 Server Action과 폼을 `useActionState` + Zod(`refine`으로 비밀번호 일치 검증)로 구현해 보세요.
2. **제출 중 중복 클릭 방지**: `SubmitButton`을 분리해 `useFormStatus`로 1.5초 지연되는 액션 실행 동안 버튼이 비활성화되고 `"저장 중..."` 문구로 바뀌는지 확인해 보세요.
3. **낙관적 좋아요 토글**: 게시글 카드에 좋아요 버튼을 만들고 `useOptimistic`으로 클릭 즉시 숫자가 올라가며, 서버 액션이 의도적으로 에러를 던졌을 때 숫자가 원래대로 복구되는지 테스트해 보세요.
4. **보안 점검**: 클라이언트에서 `authorId`를 숨겨진 `<input type="hidden">`으로 받아 게시글을 수정하는 코드가 왜 위험한지 설명하고, 서버 세션 기반으로 리팩터링해 보세요.

---

[◀ 이전: 5장. 스트리밍과 Suspense](ch05-스트리밍과Suspense.md) | [📖 목차](00-목차.md) | [다음: 7장. Route Handlers와 API ▶](ch07-RouteHandlers와API.md)
