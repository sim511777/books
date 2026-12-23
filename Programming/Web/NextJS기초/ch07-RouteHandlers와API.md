# 7장. Route Handlers와 API

[◀ 이전: 6장. Server Actions와 폼 처리](ch06-ServerActions와폼처리.md) | [📖 목차](00-목차.md) | [다음: 8장. 동적 라우트와 정적 생성 ▶](ch08-동적라우트와정적생성.md)

---

## 학습 목표

- App Router의 `route.ts` 파일로 RESTful HTTP 엔드포인트(`GET`, `POST`, `PATCH`, `DELETE`)를 작성한다.
- Next.js 15에서 `GET` Route Handler의 기본 캐싱이 동적(uncached)으로 변경된 점을 이해한다.
- 외부 서비스(Stripe, GitHub 등)의 **웹훅(Webhook)** 서명 검증 엔드포인트를 안전하게 구현한다.
- **ReadableStream** 기반 스트리밍 응답(SSE/AI 텍스트 스트리밍 패턴)을 작성한다.
- **Route Handler vs Server Action**의 차이와 적절한 선택 기준을 명확히 구분한다.

---

## 7.1 `route.ts` 기본 구조와 라우팅 규칙

App Router에서는 폴더 안에 `route.ts`(또는 `route.js`) 파일을 생성해 웹 표준 `Request` / `Response` 기반의 HTTP API 엔드포인트를 정의합니다.

```text
app/
└── api/
    ├── health/
    │   └── route.ts          → GET /api/health
    └── posts/
        ├── route.ts          → GET, POST /api/posts
        └── [id]/
            └── route.ts      → GET, PATCH, DELETE /api/posts/:id
```

> **주의**: **같은 폴더에 `page.tsx`와 `route.ts`를 동시에 둘 수 없습니다.** 동일한 URL 경로에서 HTML 페이지와 API 응답이 충돌하기 때문입니다. API는 일반적으로 `app/api/` 아래에 모아 관리합니다.

### Next.js 15의 `GET` 캐싱 기본값

Next.js 15에서는 `fetch`와 마찬가지로 **`GET` Route Handler도 기본적으로 캐시되지 않고 매 요청마다 동적으로 실행**됩니다. 정적인 JSON 응답(예: 지역 코드 목록, 설정값)처럼 명시적으로 캐싱하고 싶다면 `export const dynamic = 'force-static';`을 선언합니다.

```typescript
// app/api/health/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
  });
}
```

---

## 7.2 CRUD 엔드포인트 작성: `GET`, `POST`, `PATCH`, `DELETE`

### 컬렉션 엔드포인트 (`/api/posts`)

```typescript
// app/api/posts/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { db } from '@/lib/db';

const CreatePostSchema = z.object({
  title: z.string().trim().min(2).max(100),
  content: z.string().trim().min(10),
});

export async function GET(request: NextRequest) {
  const { searchParams } = request.nextUrl;
  const limitParam = Number(searchParams.get('limit') ?? '20');
  const limit = Number.isFinite(limitParam) ? Math.min(Math.max(limitParam, 1), 100) : 20;

  const posts = await db.post.findMany({
    take: limit,
    orderBy: { createdAt: 'desc' },
    select: { id: true, title: true, createdAt: true },
  });

  return NextResponse.json({ data: posts });
}

export async function POST(request: NextRequest) {
  let body: unknown;
  try {
    body = await request.json();
  } catch {
    return NextResponse.json(
      { error: '유효한 JSON 본문이 아닙니다.' },
      { status: 400 }
    );
  }

  const parsed = CreatePostSchema.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json(
      { error: '입력값 검증 실패', details: parsed.error.flatten().fieldErrors },
      { status: 422 }
    );
  }

  const created = await db.post.create({
    data: parsed.data,
    select: { id: true, title: true, content: true, createdAt: true },
  });

  return NextResponse.json({ data: created }, { status: 201 });
}
```

### 단일 리소스 엔드포인트 (`/api/posts/[id]`)

Next.js 15에서는 Route Handler의 두 번째 인자 `context.params` 역시 **`Promise`**입니다. 반드시 `await`해서 사용하세요.

```typescript
// app/api/posts/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { db } from '@/lib/db';

const UpdatePostSchema = z.object({
  title: z.string().trim().min(2).max(100).optional(),
  content: z.string().trim().min(10).optional(),
});

type RouteContext = {
  params: Promise<{ id: string }>;
};

export async function GET(_request: NextRequest, context: RouteContext) {
  const { id } = await context.params;
  const post = await db.post.findUnique({ where: { id } });

  if (!post) {
    return NextResponse.json({ error: '게시글을 찾을 수 없습니다.' }, { status: 404 });
  }

  return NextResponse.json({ data: post });
}

export async function PATCH(request: NextRequest, context: RouteContext) {
  const { id } = await context.params;
  const body = await request.json().catch(() => null);
  const parsed = UpdatePostSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json(
      { error: '수정 데이터가 올바르지 않습니다.' },
      { status: 400 }
    );
  }

  const existing = await db.post.findUnique({ where: { id } });
  if (!existing) {
    return NextResponse.json({ error: '게시글을 찾을 수 없습니다.' }, { status: 404 });
  }

  const updated = await db.post.update({
    where: { id },
    data: parsed.data,
  });

  return NextResponse.json({ data: updated });
}

export async function DELETE(_request: NextRequest, context: RouteContext) {
  const { id } = await context.params;
  const existing = await db.post.findUnique({ where: { id } });

  if (!existing) {
    return NextResponse.json({ error: '게시글을 찾을 수 없습니다.' }, { status: 404 });
  }

  await db.post.delete({ where: { id } });
  return new NextResponse(null, { status: 204 });
}
```

### `curl`로 엔드포인트 검증하기

```bash
curl -s http://localhost:3000/api/posts?limit=5

curl -s -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Next.js 15 가이드","content":"Route Handler는 웹 표준 Request와 Response를 사용합니다."}'
```

---

## 7.3 웹훅(Webhook) 수신과 서명 검증

결제(Stripe, 토스페이먼츠)나 GitHub 같은 외부 서비스는 이벤트가 발생할 때마다 우리 서버의 HTTP 엔드포인트로 `POST` 요청을 보냅니다. 웹훅은 **반드시 원본 바디(`request.text()`)를 읽어 HMAC 서명을 검증**해야 하며, `request.json()`으로 먼저 파싱하면 공백·키 순서가 바뀌어 서명 검증에 실패합니다.

```typescript
// app/api/webhooks/github/route.ts
import crypto from 'node:crypto';
import { NextRequest, NextResponse } from 'next/server';
import { revalidateTag } from 'next/cache';

function verifySignature(rawBody: string, signatureHeader: string | null, secret: string) {
  if (!signatureHeader) return false;

  const expected =
    'sha256=' +
    crypto.createHmac('sha256', secret).update(rawBody, 'utf8').digest('hex');

  const expectedBuffer = Buffer.from(expected, 'utf8');
  const receivedBuffer = Buffer.from(signatureHeader, 'utf8');

  if (expectedBuffer.length !== receivedBuffer.length) {
    return false;
  }

  // 타이밍 공격(Timing Attack) 방지를 위해 timingSafeEqual 사용
  return crypto.timingSafeEqual(expectedBuffer, receivedBuffer);
}

export async function POST(request: NextRequest) {
  const secret = process.env.WEBHOOK_SECRET;
  if (!secret) {
    return NextResponse.json({ error: '서버 설정 오류' }, { status: 500 });
  }

  const rawBody = await request.text();
  const signature = request.headers.get('x-hub-signature-256');

  if (!verifySignature(rawBody, signature, secret)) {
    return NextResponse.json({ error: '유효하지 않은 서명입니다.' }, { status: 401 });
  }

  const payload = JSON.parse(rawBody) as { action?: string; resource?: string };

  if (payload.resource === 'docs') {
    revalidateTag('docs');
  }

  return NextResponse.json({ received: true });
}
```

### 웹훅 구현 시 주의할 점

- **빠른 200 응답**: 무거운 처리가 있다면 이벤트 ID만 큐에 넣고 빠르게 `200 OK`를 반환하세요. 타임아웃되면 외부 서비스가 같은 이벤트를 계속 재전송합니다.
- **멱등성(Idempotency)**: 네트워크 재시도로 동일 이벤트가 2번 도착할 수 있으므로 이벤트 ID를 DB에 기록해 중복 처리를 막으세요.

---

## 7.4 스트리밍 응답(Streaming Response)

AI 토큰 출력, 실시간 로그, 대용량 CSV 다운로드처럼 데이터를 한 번에 만들지 않고 준비되는 대로 흘려보내야 할 때는 웹 표준 `ReadableStream`을 `new Response()`에 담아 반환합니다.

```typescript
// app/api/stream/route.ts
export const runtime = 'nodejs';

export async function GET() {
  const encoder = new TextEncoder();
  const messages = [
    '1/4 데이터 수집 중...',
    '2/4 요약 생성 중...',
    '3/4 검증 수행 중...',
    '4/4 완료되었습니다.',
  ];

  const stream = new ReadableStream({
    async start(controller) {
      for (const message of messages) {
        const sseChunk = `data: ${JSON.stringify({ message })}\n\n`;
        controller.enqueue(encoder.encode(sseChunk));
        await new Promise((resolve) => setTimeout(resolve, 600));
      }
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream; charset=utf-8',
      'Cache-Control': 'no-cache, no-transform',
      Connection: 'keep-alive',
    },
  });
}
```

클라이언트에서는 `EventSource` 또는 `fetch().body.getReader()`로 청크를 실시간으로 받아 화면에 표시합니다.

```bash
curl -N http://localhost:3000/api/stream
```

출력 예시:

```text
data: {"message":"1/4 데이터 수집 중..."}

data: {"message":"2/4 요약 생성 중..."}

data: {"message":"3/4 검증 수행 중..."}

data: {"message":"4/4 완료되었습니다."}
```

---

## 7.5 Route Handler vs Server Action: 언제 무엇을 쓸까?

실무에서 가장 자주 묻는 질문 중 하나는 "데이터를 수정할 때 Route Handler를 써야 할까요, Server Action을 써야 할까요?"입니다.

| 비교 항목 | Server Action (`'use server'`) | Route Handler (`route.ts`) |
| --- | --- | --- |
| **주 용도** | Next.js 앱 내부 UI 폼 제출·데이터 변경 | 외부 클라이언트·웹훅·공개 REST API |
| **HTTP 메서드** | 항상 `POST` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` |
| **외부 호출(모바일 앱, 타 서버)** | 부적합 (내부 프로토콜) | **적합** (표준 HTTP/JSON) |
| **UI 및 캐시 연동** | `revalidatePath` + UI 갱신 단일 왕복 | 수동 `fetch` 및 상태 업데이트 필요 |
| **스트리밍/파일 다운로드** | 부적합 | **적합** (`ReadableStream`, binary headers) |
| **진보적 향상(JS 없이 폼 동작)** | 지원 (`<form action={fn}>`) | 미지원 (JS `fetch` 필요) |
| **CORS 설정** | 내부 전용 | `OPTIONS` 핸들러와 헤더로 직접 제어 |

### 실무 선택 가이드

- **우리 Next.js 웹 앱 안의 폼 제출, 좋아요, 삭제 버튼** → **Server Action**
- **결제/GitHub 웹훅, 모바일 앱용 API, 공개 API, 파일 다운로드, SSE 스트리밍** → **Route Handler**
- **서버 컴포넌트에서 초기 데이터 읽기** → **둘 다 쓰지 말고 서버 컴포넌트에서 DB/서비스 함수를 직접 호출** (불필요한 자기 자신 `fetch` 왕복 제거)

---

## 7.6 자주 하는 실수와 모범 사례

1. **서버 컴포넌트에서 자기 자신의 `/api/*`를 `fetch`하기**
   - 불필요한 HTTP 직렬화와 네트워크 오버헤드를 만듭니다. DB/비즈니스 로직을 `lib/` 함수로 추출하고, 서버 컴포넌트와 Route Handler가 **둘 다 그 함수를 호출**하도록 구성하세요.
2. **에러 스택 트레이스를 응답 JSON에 그대로 노출하기**
   - 프로덕션 응답에는 일반적인 메시지와 HTTP 상태 코드만 내려주고, 상세 오류는 서버 로그에만 남기세요.
3. **`request.json()` 예외 미처리**
   - 잘못된 JSON 본문을 보낸 클라이언트에 `500` 대신 `400 Bad Request`를 반환하도록 `try/catch`로 감싸세요.

---

## 요약

- `route.ts`는 웹 표준 `Request`/`Response`를 사용해 REST API 엔드포인트를 구현하며, 같은 폴더에 `page.tsx`와 공존할 수 없습니다.
- Next.js 15에서는 `GET` Route Handler가 기본적으로 동적 실행되며, `context.params`는 `Promise`이므로 반드시 `await`해야 합니다.
- 웹훅 엔드포인트는 `request.text()` 원본 바디와 `crypto.timingSafeEqual`로 HMAC 서명을 검증해야 안전합니다.
- `ReadableStream`과 `text/event-stream` 헤더를 조합하면 SSE 스트리밍 응답을 손쉽게 구현할 수 있습니다.
- 내부 UI 변경은 **Server Action**, 외부 연동·웹훅·스트리밍·표준 HTTP 메서드가 필요한 API는 **Route Handler**를 선택하세요.

---

## 연습문제

1. **메모 CRUD API 완성**: `app/api/notes/route.ts`와 `app/api/notes/[id]/route.ts`를 만들어 `GET`, `POST`, `PATCH`, `DELETE` 엔드포인트를 Zod 검증과 함께 구현하고 `curl`로 모든 상태 코드(`200`, `201`, `204`, `400`, `404`)를 확인해 보세요.
2. **웹훅 서명 검증 테스트**: 위 `github/route.ts` 예제에 잘못된 서명 헤더를 보냈을 때 `401`이 반환되고, `crypto`로 계산한 올바른 서명을 보냈을 때 `200`이 반환되는지 스크립트로 검증해 보세요.
3. **SSE 클라이언트 연결**: `/api/stream` 응답을 `EventSource`로 구독해 메시지가 도착할 때마다 목록에 추가되는 작은 클라이언트 컴포넌트를 작성해 보세요.
4. **아키텍처 리팩터링**: 서버 컴포넌트가 `fetch('http://localhost:3000/api/posts')`로 자기 API를 호출하는 코드를 `lib/posts.ts` 공용 함수 호출 구조로 리팩터링하고 장점을 정리해 보세요.

---

[◀ 이전: 6장. Server Actions와 폼 처리](ch06-ServerActions와폼처리.md) | [📖 목차](00-목차.md) | [다음: 8장. 동적 라우트와 정적 생성 ▶](ch08-동적라우트와정적생성.md)
