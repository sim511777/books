# 12장. 데이터베이스와 ORM: PostgreSQL과 Drizzle

[◀ 이전: 11장. 인증과 세션 (Auth.js)](ch11-인증과세션_AuthJS.md) | [📖 목차](00-목차.md) | [다음: 13장. 에러 처리와 404 페이지 ▶](ch13-에러처리와404페이지.md)

---

실제 프로덕션 웹 애플리케이션은 사용자 정보, 게시글, 댓글, 결제 내역 등 영속적인 데이터를 다루는 순간부터 데이터베이스와 긴밀하게 맞물립니다. Next.js 15 App Router는 서버 컴포넌트(Server Component)와 서버 액션(Server Action)을 통해 컴포넌트와 API 경계를 넘나들며 데이터베이스에 직접 접근할 수 있는 환경을 제공합니다.

이 장에서는 **PostgreSQL**과 현대적인 TypeScript ORM인 **Drizzle ORM**을 조합해 타입 안전한 스키마를 설계하고, 쿼리를 작성하며, 마이그레이션을 관리하고, 서버리스(Serverless) 환경에서 커넥션 풀(Connection Pool)을 안전하게 운영하는 방법을 다룹니다.

## 1. 왜 Next.js App Router에서 Drizzle ORM인가?

Node.js/TypeScript 생태계에는 Prisma, TypeORM, Kysely 등 훌륭한 도구가 많습니다. 그중에서도 Drizzle ORM이 Next.js 15 풀스택 개발에서 특히 주목받는 이유는 **SQL에 가까운 직관성**, **가벼운 런타임 오버헤드**, 그리고 **서버리스/엣지(Edge) 친화성** 때문입니다.

| 비교 항목 | Drizzle ORM | Prisma |
| :--- | :--- | :--- |
| **쿼리 스타일** | SQL과 거의 1:1로 대응하는 TypeScript 빌더 | 추상화된 객체 기반 Client API |
| **스키마 정의** | 순수 TypeScript (`pgTable`) | 전용 DSL (`schema.prisma`) |
| **런타임 오버헤드** | 매우 작음 (별도 쿼리 엔진 바이너리 없음) | 상대적으로 큼 (Rust/WASM 엔진, 최근 경량화 진행 중) |
| **번들 크기 및 콜드 스타트** | 서버리스/Edge 환경에 유리 | 최적화 설정 필요 |
| **코드 생성(Codegen)** | 불필요 (즉시 타입 추론) | `prisma generate` 단계 필요 |
| **조인(Join) 제어** | SQL JOIN 직접 작성 및 Relational API 병행 | 주로 관계 포함(`include`) 중심 |

> [!TIP]
> SQL 문법과 인덱스, 조인 동작 방식을 이해하고 있다면 Drizzle은 "SQL을 알고 있을 때 가장 빠른 TypeScript ORM"이 됩니다. 반면 팀이 SQL을 추상화한 선언적 데이터 모델을 선호한다면 Prisma도 좋은 선택입니다.

## 2. 패키지 설치 및 환경 설정

PostgreSQL 드라이버로는 순수 JavaScript로 작성되어 성능과 타입 안정성이 뛰어난 `postgres`(Postgres.js)를 사용합니다. 마이그레이션과 스튜디오 도구는 `drizzle-kit`으로 관리합니다.

```bash
npm install drizzle-orm postgres dotenv
npm install -D drizzle-kit tsx @types/node
```

`.env.local` 파일에 PostgreSQL 연결 문자열을 추가합니다. 로컬 개발에서는 Docker 컨테이너나 로컬 PostgreSQL을, 클라우드에서는 Neon·Supabase·RDS 등을 사용할 수 있습니다.

```bash
# .env.local
DATABASE_URL="postgresql://postgres:password@localhost:5432/nextjs_blog"
```

프로젝트 루트에 `drizzle.config.ts`를 생성합니다. `drizzle-kit` CLI가 스키마 위치를 찾고 마이그레이션 SQL을 어디에 생성할지 결정하는 설정 파일입니다.

```typescript
// drizzle.config.ts
import { config } from 'dotenv';
import { defineConfig } from 'drizzle-kit';

config({ path: '.env.local' });

export default defineConfig({
  schema: './src/db/schema.ts',
  out: './drizzle',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
  verbose: true,
  strict: true,
});
```

## 3. PostgreSQL 스키마 설계와 타입 추론

실전 블로그/콘텐츠 플랫폼을 예로 들어 `users`, `posts`, `comments`, `tags`, `postTags`(다대다 조인 테이블)를 설계해 보겠습니다. `pgTable`, `pgEnum`, 외래 키(`references`), 인덱스(`index`, `uniqueIndex`), 그리고 Drizzle Relational Queries API를 위한 `relations()`를 한 파일에 정의합니다.

```typescript
// src/db/schema.ts
import {
  pgTable,
  pgEnum,
  uuid,
  varchar,
  text,
  boolean,
  timestamp,
  primaryKey,
  index,
  uniqueIndex,
} from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';

export const userRoleEnum = pgEnum('user_role', ['user', 'admin']);
export const postStatusEnum = pgEnum('post_status', ['draft', 'published', 'archived']);

export const users = pgTable(
  'users',
  {
    id: uuid('id').defaultRandom().primaryKey(),
    email: varchar('email', { length: 255 }).notNull(),
    name: varchar('name', { length: 100 }).notNull(),
    role: userRoleEnum('role').default('user').notNull(),
    createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [uniqueIndex('users_email_idx').on(table.email)],
);

export const posts = pgTable(
  'posts',
  {
    id: uuid('id').defaultRandom().primaryKey(),
    authorId: uuid('author_id')
      .notNull()
      .references(() => users.id, { onDelete: 'cascade' }),
    slug: varchar('slug', { length: 200 }).notNull(),
    title: varchar('title', { length: 200 }).notNull(),
    content: text('content').notNull(),
    status: postStatusEnum('status').default('draft').notNull(),
    published: boolean('published').default(false).notNull(),
    createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
    updatedAt: timestamp('updated_at', { withTimezone: true })
      .defaultNow()
      .notNull()
      .$onUpdate(() => new Date()),
  },
  (table) => [
    uniqueIndex('posts_slug_idx').on(table.slug),
    index('posts_author_status_idx').on(table.authorId, table.status),
  ],
);

export const comments = pgTable(
  'comments',
  {
    id: uuid('id').defaultRandom().primaryKey(),
    postId: uuid('post_id')
      .notNull()
      .references(() => posts.id, { onDelete: 'cascade' }),
    authorId: uuid('author_id')
      .notNull()
      .references(() => users.id, { onDelete: 'cascade' }),
    body: text('body').notNull(),
    createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [index('comments_post_id_idx').on(table.postId)],
);

export const tags = pgTable(
  'tags',
  {
    id: uuid('id').defaultRandom().primaryKey(),
    name: varchar('name', { length: 50 }).notNull(),
  },
  (table) => [uniqueIndex('tags_name_idx').on(table.name)],
);

export const postTags = pgTable(
  'post_tags',
  {
    postId: uuid('post_id')
      .notNull()
      .references(() => posts.id, { onDelete: 'cascade' }),
    tagId: uuid('tag_id')
      .notNull()
      .references(() => tags.id, { onDelete: 'cascade' }),
  },
  (table) => [primaryKey({ columns: [table.postId, table.tagId] })],
);

// Relational Queries API용 관계 정의 (DB 제약 조건이 아니라 ORM 쿼리 메타데이터)
export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
  comments: many(comments),
}));

export const postsRelations = relations(posts, ({ one, many }) => ({
  author: one(users, {
    fields: [posts.authorId],
    references: [users.id],
  }),
  comments: many(comments),
  postTags: many(postTags),
}));

export const commentsRelations = relations(comments, ({ one }) => ({
  post: one(posts, {
    fields: [comments.postId],
    references: [posts.id],
  }),
  author: one(users, {
    fields: [comments.authorId],
    references: [users.id],
  }),
}));

export const tagsRelations = relations(tags, ({ many }) => ({
  postTags: many(postTags),
}));

export const postTagsRelations = relations(postTags, ({ one }) => ({
  post: one(posts, {
    fields: [postTags.postId],
    references: [posts.id],
  }),
  tag: one(tags, {
    fields: [postTags.tagId],
    references: [tags.id],
  }),
}));

// 자동 추론 타입 내보내기
export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
export type Post = typeof posts.$inferSelect;
export type NewPost = typeof posts.$inferInsert;
```

> [!NOTE]
> `relations()`는 실제 데이터베이스에 외래 키 제약 조건을 생성하지 않습니다. 실제 참조 무결성은 컬럼 정의의 `.references(() => users.id, { onDelete: 'cascade' })`가 보장하며, `relations()`는 `db.query.*` Relational API에서 중첩 조회를 수행할 때만 사용됩니다.

## 4. 서버리스 환경과 커넥션 풀링(Connection Pooling)

Next.js 개발 서버(`next dev`)는 핫 리로드(HMR) 때마다 모듈을 다시 평가합니다. 이때 매번 새로운 DB 클라이언트를 생성하면 PostgreSQL의 `max_connections` 한도가 빠르게 고갈되어 `too many clients already` 오류가 발생합니다.

또한 Vercel 같은 서버리스 환경이나 Supabase/Neon의 Transaction Pooler(PgBouncer)를 사용할 때는 **Prepared Statement 비활성화**(`prepare: false`)와 **작은 풀 크기** 설정이 필수적입니다.

```mermaid
flowchart LR
  subgraph Serverless["Next.js 서버리스 인스턴스들"]
    I1["인스턴스 A (max: 5)"]
    I2["인스턴스 B (max: 5)"]
    I3["인스턴스 C (max: 5)"]
  end
  I1 --> P["PgBouncer / Transaction Pooler"]
  I2 --> P
  I3 --> P
  P --> DB[("PostgreSQL")]
```

`globalThis` 싱글턴 패턴을 적용한 `src/db/index.ts`를 작성합니다.

```typescript
// src/db/index.ts
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';
import * as schema from './schema';

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error('DATABASE_URL 환경 변수가 설정되지 않았습니다.');
}

const globalForDb = globalThis as unknown as {
  postgresClient: postgres.Sql | undefined;
};

const client =
  globalForDb.postgresClient ??
  postgres(connectionString, {
    // Transaction pooler(PgBouncer, Supabase Pooler 등) 사용 시 false 권장
    prepare: false,
    // 서버리스 환경에서는 인스턴스당 커넥션 수를 작게 유지
    max: process.env.NODE_ENV === 'production' ? 10 : 5,
    idle_timeout: 20,
    connect_timeout: 10,
  });

if (process.env.NODE_ENV !== 'production') {
  globalForDb.postgresClient = client;
}

export const db = drizzle(client, { schema });
```

> [!TIP]
> Neon Serverless PostgreSQL을 HTTP 기반으로 연결할 때는 TCP 커넥션 자체가 필요 없는 `drizzle-orm/neon-http` 드라이버를 사용할 수도 있습니다. 단, 멀티 쿼리 트랜잭션이 필요하다면 WebSocket 드라이버(`neon-serverless`) 또는 일반 `postgres` 드라이버를 선택해야 합니다.

## 5. 스키마 마이그레이션 워크플로우 (Drizzle Kit)

스키마를 변경한 뒤에는 `drizzle-kit`을 통해 SQL 마이그레이션 파일을 생성하고 데이터베이스에 적용합니다. `package.json`에 스크립트를 추가해 두면 팀원 간 일관되게 실행할 수 있습니다.

```json
{
  "scripts": {
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:push": "drizzle-kit push",
    "db:studio": "drizzle-kit studio"
  }
}
```

| 명령어 | 용도 | 권장 환경 |
| :--- | :--- | :--- |
| `npm run db:generate` | 스키마 변경 사항을 SQL 마이그레이션 파일로 생성 | 개발 (버전 관리 커밋) |
| `npm run db:migrate` | 생성된 SQL 마이그레이션을 DB에 순차 적용 | 스테이징 / 프로덕션 CI·CD |
| `npm run db:push` | 마이그레이션 파일 없이 스키마를 DB에 즉시 반영 | 로컬 프로토타이핑 |
| `npm run db:studio` | 브라우저 기반 GUI로 테이블/데이터 확인 | 로컬 개발 |

마이그레이션 파일을 생성하고 적용해 봅시다.

```bash
npm run db:generate
```

```text
Reading config file 'drizzle.config.ts'
5 tables
users 5 columns 1 indexes 0 fks
posts 9 columns 2 indexes 1 fks
comments 5 columns 1 indexes 2 fks
tags 2 columns 1 indexes 0 fks
post_tags 2 columns 0 indexes 2 fks

[✓] Your SQL migration file ➜ drizzle/0000_init_blog_schema.sql
```

생성된 SQL을 눈으로 검토한 뒤(컬럼 삭제나 잠금(Lock) 유발 변경이 없는지 확인) 적용합니다.

```bash
npm run db:migrate
```

```text
[✓] migrations applied successfully!
```

## 6. 타입 안전한 CRUD, 조인, 페이지네이션, 트랜잭션

데이터 접근 로직은 컴포넌트에 흩어두지 않고 `src/lib/queries/posts.ts` 같은 데이터 접근 계층(DAL, Data Access Layer)으로 모으는 것이 좋습니다.

```typescript
// src/lib/queries/posts.ts
import { and, desc, eq, ilike, or, sql } from 'drizzle-orm';
import { db } from '@/db';
import { comments, posts, postTags, tags, users, type NewPost } from '@/db/schema';

// 1. 기본 조회 + 필터 + 오프셋 페이지네이션
export async function listPublishedPosts(options: {
  search?: string;
  page?: number;
  pageSize?: number;
}) {
  const page = Math.max(1, options.page ?? 1);
  const pageSize = Math.min(50, Math.max(1, options.pageSize ?? 10));
  const offset = (page - 1) * pageSize;

  const conditions = [eq(posts.status, 'published')];

  if (options.search?.trim()) {
    const keyword = `%${options.search.trim()}%`;
    conditions.push(or(ilike(posts.title, keyword), ilike(posts.content, keyword))!);
  }

  const whereClause = and(...conditions);

  const [items, totalResult] = await Promise.all([
    db
      .select({
        id: posts.id,
        slug: posts.slug,
        title: posts.title,
        createdAt: posts.createdAt,
        authorName: users.name,
      })
      .from(posts)
      .innerJoin(users, eq(posts.authorId, users.id))
      .where(whereClause)
      .orderBy(desc(posts.createdAt))
      .limit(pageSize)
      .offset(offset),
    db
      .select({ count: sql<number>`count(*)::int` })
      .from(posts)
      .where(whereClause),
  ]);

  const total = totalResult[0]?.count ?? 0;

  return {
    items,
    page,
    pageSize,
    total,
    totalPages: Math.ceil(total / pageSize),
  };
}

// 2. Relational Queries API로 중첩 관계 한 번에 조회
export async function getPostBySlug(slug: string) {
  return db.query.posts.findFirst({
    where: eq(posts.slug, slug),
    with: {
      author: {
        columns: {
          id: true,
          name: true,
          role: true,
        },
      },
      comments: {
        orderBy: [desc(comments.createdAt)],
        with: {
          author: {
            columns: { id: true, name: true },
          },
        },
      },
      postTags: {
        with: {
          tag: true,
        },
      },
    },
  });
}

// 3. 트랜잭션: 게시글 생성과 태그 연결을 원자적으로 처리
export async function createPostWithTags(
  input: Omit<NewPost, 'id' | 'createdAt' | 'updatedAt'>,
  tagNames: string[],
) {
  return db.transaction(async (tx) => {
    const [createdPost] = await tx.insert(posts).values(input).returning();

    const uniqueNames = [...new Set(tagNames.map((t) => t.trim().toLowerCase()).filter(Boolean))];

    for (const name of uniqueNames) {
      await tx.insert(tags).values({ name }).onConflictDoNothing({ target: tags.name });

      const [tag] = await tx.select({ id: tags.id }).from(tags).where(eq(tags.name, name));

      if (tag) {
        await tx
          .insert(postTags)
          .values({ postId: createdPost.id, tagId: tag.id })
          .onConflictDoNothing();
      }
    }

    return createdPost;
  });
}

// 4. 수정 (returning으로 갱신된 행 반환)
export async function publishPost(postId: string, authorId: string) {
  const [updated] = await db
    .update(posts)
    .set({ status: 'published', published: true })
    .where(and(eq(posts.id, postId), eq(posts.authorId, authorId)))
    .returning();

  return updated ?? null;
}

// 5. 삭제
export async function deletePost(postId: string, authorId: string) {
  const [deleted] = await db
    .delete(posts)
    .where(and(eq(posts.id, postId), eq(posts.authorId, authorId)))
    .returning({ id: posts.id });

  return deleted ?? null;
}
```

> [!NOTE]
> `sql<number>`count(*)::int``에서 `::int` 캐스팅을 명시하면 PostgreSQL의 `bigint` 문자열(`"42"`)이 아니라 JavaScript 숫자(`42`)로 안전하게 반환됩니다.

## 7. Server Component와 Server Action에서 사용하기

App Router에서는 서버 컴포넌트에서 직접 쿼리 함수를 호출해 초기 데이터를 렌더링하고, 쓰기 작업은 Server Action에서 수행한 뒤 `revalidatePath`로 캐시를 무효화합니다.

```tsx
// src/app/posts/page.tsx
import Link from 'next/link';
import { listPublishedPosts } from '@/lib/queries/posts';

type PostsPageProps = {
  searchParams: Promise<{ q?: string; page?: string }>;
};

export default async function PostsPage({ searchParams }: PostsPageProps) {
  const params = await searchParams;
  const currentPage = Number(params.page) || 1;
  const { items, totalPages } = await listPublishedPosts({
    search: params.q,
    page: currentPage,
    pageSize: 10,
  });

  return (
    <main className="mx-auto max-w-3xl px-4 py-10">
      <h1 className="text-2xl font-bold">게시글 목록</h1>

      <ul className="mt-6 space-y-4">
        {items.map((post) => (
          <li key={post.id} className="rounded border p-4">
            <Link href={`/posts/${post.slug}`} className="text-lg font-semibold hover:underline">
              {post.title}
            </Link>
            <p className="mt-1 text-sm text-gray-500">
              작성자: {post.authorName} · {post.createdAt.toLocaleDateString('ko-KR')}
            </p>
          </li>
        ))}
      </ul>

      <p className="mt-6 text-sm text-gray-600">
        페이지 {currentPage} / {Math.max(1, totalPages)}
      </p>
    </main>
  );
}
```

```typescript
// src/app/posts/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { auth } from '@/auth';
import { createPostWithTags } from '@/lib/queries/posts';

export async function createPostAction(formData: FormData) {
  const session = await auth();
  if (!session?.user?.id) {
    throw new Error('로그인이 필요합니다.');
  }

  const title = String(formData.get('title') ?? '').trim();
  const slug = String(formData.get('slug') ?? '').trim();
  const content = String(formData.get('content') ?? '').trim();
  const rawTags = String(formData.get('tags') ?? '');

  if (!title || !slug || !content) {
    return { error: '제목, 슬러그, 본문을 모두 입력해 주세요.' };
  }

  const created = await createPostWithTags(
    {
      authorId: session.user.id,
      title,
      slug,
      content,
      status: 'published',
      published: true,
    },
    rawTags.split(','),
  );

  revalidatePath('/posts');
  redirect(`/posts/${created.slug}`);
}
```

## 8. 모범 사례와 흔한 실수

### 모범 사례

1. **필요한 컬럼만 명시적으로 선택하기**: `db.select()`로 전체 컬럼을 가져오는 대신 `author: { columns: { id: true, name: true } }`처럼 필요한 필드만 지정합니다. 민감한 정보(이메일, 해시된 비밀번호 등)가 서버 컴포넌트 직렬화 페이로드에 섞여 클라이언트로 노출되는 것을 막아줍니다.
2. **Data Access Layer(DAL) 분리**: DB 쿼리는 `src/lib/queries/`에 모으고 파일 최상단에 `import 'server-only';`를 선언해 클라이언트 번들 유입을 빌드 타임에 차단합니다(15장에서 자세히 다룹니다).
3. **항상 파라미터화 쿼리 사용**: Drizzle의 `eq`, `ilike`, `sql` 태그드 템플릿은 내부적으로 바인딩 파라미터(`$1`, `$2`)를 사용합니다. `sql.raw()`에 사용자 입력을 직접 연결하면 SQL 인젝션 취약점이 생깁니다.
4. **대용량 목록은 커서(Cursor) 기반 페이지네이션 고려**: 수만 건 이상의 테이블에서 `OFFSET`이 커지면 성능이 저하됩니다. `where(lt(posts.createdAt, cursor))` 패턴이 훨씬 안정적입니다.

### 흔한 실수

| 증상 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `too many clients already` | `next dev` HMR마다 새 `postgres()` 인스턴스 생성 | `globalThis` 싱글턴 패턴 적용 |
| `prepared statement "s0" already exists` | PgBouncer/Transaction Pooler 환경에서 prepared statement 활성화 | `postgres(url, { prepare: false })` 설정 |
| `relation "posts" does not exist` | 스키마 수정 후 마이그레이션 미적용 | `npm run db:generate && npm run db:migrate` 실행 |
| 외래 키 제약 조건이 DB에 없음 | `relations()`만 선언하고 `.references()` 누락 | 컬럼에 `.references(() => table.id)` 명시 |

## 요약

- **Drizzle ORM**은 SQL에 가까운 API, 별도 코드 생성 없는 타입 추론, 가벼운 런타임 덕분에 Next.js 15 App Router와 서버리스 환경에 매우 적합합니다.
- 스키마(`src/db/schema.ts`)에서 `pgTable`, `pgEnum`, `.references()`, `index()`, `relations()`를 정의하고 `$inferSelect`/`$inferInsert`로 타입을 자동 추론합니다.
- `drizzle-kit generate`로 SQL 마이그레이션 파일을 생성해 버전 관리하고, 프로덕션에서는 `drizzle-kit migrate`로 안전하게 반영합니다.
- 개발 HMR과 서버리스 환경에서는 `globalThis` 싱글턴 패턴, 적절한 `max` 풀 크기, `prepare: false` 설정으로 커넥션 풀을 보호합니다.
- 복잡한 쓰기 작업은 `db.transaction()`으로 원자성을 보장하고, 데이터 조회는 DAL 계층으로 분리합니다.

## 연습문제

1. **스키마 확장**: `src/db/schema.ts`에 `likes` 테이블(`userId`, `postId` 복합 기본 키)을 추가하고, `drizzle-kit generate`와 `drizzle-kit migrate`로 실제 DB에 반영해 보세요.
2. **커서 기반 페이지네이션**: `listPublishedPosts` 함수를 `createdAt` 기반 커서 페이지네이션(`cursor?: Date`, `nextCursor: Date | null`) 버전으로 리팩터링해 보세요.
3. **안전한 upsert**: 사용자가 게시글에 좋아요를 누르거나 취소할 수 있는 `togglePostLike(postId, userId)` 함수를 `db.transaction()`으로 구현하고, Server Action에서 호출한 뒤 `revalidatePath`로 화면을 갱신해 보세요.
4. **에러 코드 처리**: 중복된 `slug`로 게시글을 생성할 때 PostgreSQL의 고유 제약 위반 코드(`23505`)를 감지해 사용자 친화적인 한글 에러 메시지를 반환하는 로직을 `createPostAction`에 추가해 보세요.

---

[◀ 이전: 11장. 인증과 세션 (Auth.js)](ch11-인증과세션_AuthJS.md) | [📖 목차](00-목차.md) | [다음: 13장. 에러 처리와 404 페이지 ▶](ch13-에러처리와404페이지.md)
