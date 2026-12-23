# 8장. 데이터베이스 연동과 Prisma

[◀ 이전: 7장. 비동기 처리와 이벤트 루프](ch07-비동기처리와이벤트루프.md) | [📖 목차](00-목차.md) | [다음: 9장. 트랜잭션과 마이그레이션 ▶](ch09-트랜잭션과마이그레이션.md)

---

웹 백엔드 API의 진짜 가치는 데이터를 안전하고 일관되게 저장하고 조회하는 데 있습니다. 앞선 장에서 Express 5 라우팅, 미들웨어, Zod 검증, RFC 9457 에러 처리를 갖추었다면, 이제 인메모리 배열을 벗어나 **PostgreSQL**과 타입 안전한 ORM인 **Prisma**를 연동할 차례입니다.

이 장에서는 Node.js 22 LTS + TypeScript 5.x 환경에서 Prisma를 설계하고, 커넥션 풀을 관리하며, CRUD·관계 조회·페이지네이션·성능 최적화(N+1 방지)까지 실무에서 바로 쓰는 패턴을 다룹니다.

## 1. ORM 선택 기준과 Prisma 아키텍처

Node.js 생태계에서 PostgreSQL을 다룰 때는 크게 세 가지 접근 방식을 사용합니다.

| 접근 방식 | 대표 도구 | 장점 | 단점 |
| --- | --- | --- | --- |
| 순수 SQL 드라이버 | `pg` | SQL 완전 제어, 오버헤드 최소 | 타입 안전성 직접 관리, 보일러플레이트 증가 |
| 쿼리 빌더 | Kysely, Knex | SQL에 가까운 직관성과 타입 추론 | 관계(Relation) 로딩을 수동으로 구성해야 함 |
| 차세대 ORM | **Prisma**, Drizzle | 스키마 기반 타입 자동 생성, 마이그레이션·시딩 내장 | 복잡한 집계/윈도우 함수는 Raw SQL 병행 필요 |

Prisma는 선언적 스키마 파일(`prisma/schema.prisma`)을 단일 진실 공급원(Single Source of Truth)으로 삼아 TypeScript 타입이 완벽하게 반영된 클라이언트를 생성합니다.

```mermaid
flowchart LR
    App["Express 5 + TypeScript"] --> Client["PrismaClient (생성된 타입 API)"]
    Client --> Engine["Query Engine / Driver Adapter"]
    Engine --> Pool["PostgreSQL Connection Pool"]
    Pool --> DB["PostgreSQL 16/17"]
    Schema["prisma/schema.prisma"] -.->|prisma generate| Client
    Schema -.->|prisma migrate| DB
```

> [!TIP]
> Express 5에서는 라우트 핸들러에서 발생한 비동기 예외가 자동으로 에러 처리 미들웨어로 전달되므로, Prisma가 던지는 `PrismaClientKnownRequestError`도 별도 `try/catch` 없이 중앙 에러 핸들러에서 RFC 9457 Problem Details로 변환할 수 있습니다.

---

## 2. 로컬 PostgreSQL 환경과 Prisma 초기화

실무와 동일한 환경을 로컬에서 재현하기 위해 Docker Compose로 PostgreSQL을 띄우고, Prisma 6.x를 설치합니다.

### 2.1 `compose.yaml` 작성

```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: node-express-pg
    restart: unless-stopped
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: apppassword
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  pgdata:
```

컨테이너를 실행하고 상태를 확인합니다.

```bash
docker compose up -d postgres
docker compose ps
```

```text
NAME              IMAGE                STATUS
node-express-pg   postgres:17-alpine   Up 6 seconds (healthy)
```

### 2.2 패키지 설치 및 초기화

```bash
npm install @prisma/client
npm install -D prisma tsx
npx prisma init --datasource-provider postgresql
```

생성된 `.env` 파일에 데이터베이스 접속 URL을 설정합니다.

```text
DATABASE_URL="postgresql://appuser:apppassword@localhost:5432/appdb?schema=public"
```

> [!WARNING]
> `.env` 파일은 반드시 `.gitignore`에 포함하고, 저장소에는 민감 값을 비워 둔 `.env.example`만 커밋하십시오.

---

## 3. 스키마 모델링 (`schema.prisma`)

전자상거래 백엔드 도메인(사용자, 카테고리, 상품, 주문)을 예로 들어 실무에서 자주 쓰는 필드 규칙과 인덱스를 적용해 봅시다.

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum Role {
  USER
  ADMIN
}

enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  CANCELLED
}

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  name         String
  passwordHash String   @map("password_hash")
  role         Role     @default(USER)
  isActive     Boolean  @default(true) @map("is_active")
  orders       Order[]
  createdAt    DateTime @default(now()) @map("created_at")
  updatedAt    DateTime @updatedAt @map("updated_at")

  @@map("users")
}

model Category {
  id        String    @id @default(cuid())
  name      String    @unique
  slug      String    @unique
  products  Product[]
  createdAt DateTime  @default(now()) @map("created_at")

  @@map("categories")
}

model Product {
  id          String      @id @default(cuid())
  name        String
  slug        String      @unique
  description String?
  priceCents  Int         @map("price_cents")
  stock       Int         @default(0)
  isPublished Boolean     @default(false) @map("is_published")
  categoryId  String      @map("category_id")
  category    Category    @relation(fields: [categoryId], references: [id], onDelete: Restrict)
  orderItems  OrderItem[]
  createdAt   DateTime    @default(now()) @map("created_at")
  updatedAt   DateTime    @updatedAt @map("updated_at")

  @@index([categoryId, isPublished])
  @@index([createdAt(sort: Desc)])
  @@map("products")
}

model Order {
  id          String      @id @default(cuid())
  userId      String      @map("user_id")
  user        User        @relation(fields: [userId], references: [id], onDelete: Restrict)
  status      OrderStatus @default(PENDING)
  totalCents  Int         @map("total_cents")
  items       OrderItem[]
  createdAt   DateTime    @default(now()) @map("created_at")
  updatedAt   DateTime    @updatedAt @map("updated_at")

  @@index([userId, createdAt(sort: Desc)])
  @@map("orders")
}

model OrderItem {
  id             String  @id @default(cuid())
  orderId        String  @map("order_id")
  order          Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId      String  @map("product_id")
  product        Product @relation(fields: [productId], references: [id], onDelete: Restrict)
  quantity       Int
  unitPriceCents Int     @map("unit_price_cents")

  @@unique([orderId, productId])
  @@map("order_items")
}
```

설계 포인트는 다음과 같습니다.

1. **네이밍 컨벤션 분리**: TypeScript 코드는 `camelCase`, PostgreSQL 테이블/컬럼명은 `@@map`, `@map`으로 `snake_case`를 사용합니다.
2. **금액은 정수 단위(`priceCents`) 또는 `Decimal`**: 부동소수점(`Float`) 오차를 피하기 위해 정수(원화/센트)나 `Decimal` 타입을 씁니다.
3. **주문 시점 가격 스냅샷(`unitPriceCents`)**: 상품 가격이 나중에 바뀌어도 과거 주문 금액은 변하지 않아야 합니다.
4. **삭제 제약(`onDelete`)**: 주문 이력이 있는 사용자나 상품은 `Restrict`로 실수 삭제를 막고, 주문 삭제 시 하위 항목(`OrderItem`)만 `Cascade`로 정리합니다.
5. **복합 인덱스**: 자주 조합되는 필터(`categoryId`, `isPublished`)와 정렬(`createdAt Desc`)에 인덱스를 배치합니다.

스키마를 DB에 반영하고 클라이언트를 생성합니다.

```bash
npx prisma migrate dev --name init
npx prisma generate
```

---

## 4. PrismaClient 싱글턴과 커넥션 풀 관리

Express 앱에서 요청마다 `new PrismaClient()`를 생성하면 커넥션 풀이 고갈됩니다. 반드시 애플리케이션 전체에서 단일 인스턴스를 공유하고, 개발 환경의 핫 리로드(예: `tsx watch`)에서도 인스턴스가 중복 생성되지 않도록 전역 객체에 캐시합니다.

```typescript
// src/db/prisma.ts
import { PrismaClient } from '@prisma/client';
import { env } from '../config/env.js';

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log:
      env.NODE_ENV === 'development'
        ? [
            { emit: 'event', level: 'query' },
            { emit: 'stdout', level: 'warn' },
            { emit: 'stdout', level: 'error' },
          ]
        : [{ emit: 'stdout', level: 'error' }],
  });

if (env.NODE_ENV === 'development') {
  globalForPrisma.prisma = prisma;
}

export async function disconnectPrisma(): Promise<void> {
  await prisma.$disconnect();
}
```

### Graceful Shutdown 연동

서버가 `SIGTERM`/`SIGINT` 신호를 받으면 새 요청을 중단하고, 진행 중인 쿼리가 끝난 뒤 커넥션 풀을 안전하게 닫습니다.

```typescript
// src/server.ts (일부)
import { app } from './app.js';
import { env } from './config/env.js';
import { disconnectPrisma } from './db/prisma.js';

const server = app.listen(env.PORT, () => {
  console.log(`Server listening on http://localhost:${env.PORT}`);
});

async function shutdown(signal: string): Promise<void> {
  console.log(`Received ${signal}. Closing server...`);
  server.close(async () => {
    await disconnectPrisma();
    console.log('Database connection closed. Exiting.');
    process.exit(0);
  });
}

process.on('SIGTERM', () => void shutdown('SIGTERM'));
process.on('SIGINT', () => void shutdown('SIGINT'));
```

> [!NOTE]
> `DATABASE_URL`에 `?connection_limit=10&pool_timeout=20` 파라미터를 추가하면 커넥션 풀 크기와 대기 타임아웃을 명시적으로 제어할 수 있습니다. 컨테이너를 여러 대 띄우는 환경에서는 `인스턴스 수 × connection_limit < PostgreSQL max_connections`를 반드시 확인하십시오.

---

## 5. Repository / Service 계층 분리와 CRUD 구현

라우터에 Prisma 호출을 직접 작성하면 테스트와 재사용이 어려워집니다. 실무에서는 **Router → Controller → Service → Prisma** 계층을 두어 HTTP 관심사와 데이터 접근 로직을 분리합니다.

### 5.1 상품 조회/생성/수정/삭제 서비스

```typescript
// src/modules/products/product.service.ts
import { Prisma } from '@prisma/client';
import { prisma } from '../../db/prisma.js';
import { AppError } from '../../errors/app-error.js';

export interface ListProductsQuery {
  categorySlug?: string;
  search?: string;
  minPrice?: number;
  maxPrice?: number;
  cursor?: string;
  limit: number;
}

const productSelect = {
  id: true,
  name: true,
  slug: true,
  description: true,
  priceCents: true,
  stock: true,
  isPublished: true,
  createdAt: true,
  category: {
    select: {
      id: true,
      name: true,
      slug: true,
    },
  },
} satisfies Prisma.ProductSelect;

export const productService = {
  async list(query: ListProductsQuery) {
    const where: Prisma.ProductWhereInput = {
      isPublished: true,
      ...(query.categorySlug && { category: { slug: query.categorySlug } }),
      ...(query.search && {
        OR: [
          { name: { contains: query.search, mode: 'insensitive' } },
          { description: { contains: query.search, mode: 'insensitive' } },
        ],
      }),
      ...((query.minPrice !== undefined || query.maxPrice !== undefined) && {
        priceCents: {
          ...(query.minPrice !== undefined && { gte: query.minPrice }),
          ...(query.maxPrice !== undefined && { lte: query.maxPrice }),
        },
      }),
    };

    // limit + 1개를 조회해 다음 페이지 존재 여부를 추가 COUNT 쿼리 없이 판별
    const rows = await prisma.product.findMany({
      where,
      select: productSelect,
      orderBy: [{ createdAt: 'desc' }, { id: 'desc' }],
      take: query.limit + 1,
      ...(query.cursor && {
        cursor: { id: query.cursor },
        skip: 1,
      }),
    });

    const hasMore = rows.length > query.limit;
    const items = hasMore ? rows.slice(0, query.limit) : rows;
    const nextCursor = hasMore ? items[items.length - 1]?.id ?? null : null;

    return { items, nextCursor, hasMore };
  },

  async findById(id: string) {
    const product = await prisma.product.findUnique({
      where: { id },
      select: productSelect,
    });
    if (!product) {
      throw new AppError(404, '상품을 찾을 수 없습니다.', { productId: id });
    }
    return product;
  },

  async create(input: {
    name: string;
    slug: string;
    description?: string;
    priceCents: number;
    stock: number;
    categoryId: string;
    isPublished?: boolean;
  }) {
    return prisma.product.create({
      data: input,
      select: productSelect,
    });
  },

  async update(
    id: string,
    input: Prisma.ProductUpdateInput,
  ) {
    return prisma.product.update({
      where: { id },
      data: input,
      select: productSelect,
    });
  },

  async remove(id: string) {
    await prisma.product.delete({ where: { id } });
  },
};
```

### 5.2 Prisma 에러 코드 매핑 (RFC 9457 연동)

PostgreSQL의 제약 조건 위반은 Prisma에서 `PrismaClientKnownRequestError`로 감싸집니다. 중앙 에러 미들웨어에서 이를 명확한 HTTP 상태 코드로 매핑하면 중복 에러 처리가 사라집니다.

| Prisma 에러 코드 | 의미 | 권장 HTTP 상태 |
| --- | --- | --- |
| `P2002` | Unique 제약 조건 위반 | `409 Conflict` |
| `P2003` | 외래 키(Foreign Key) 제약 위반 | `400 Bad Request` 또는 `409 Conflict` |
| `P2025` | 수정/삭제할 레코드를 찾지 못함 | `404 Not Found` |
| `P2034` | 트랜잭션 직렬화 충돌/데드락 | `409 Conflict` (재시도 가능) |

```typescript
// src/errors/prisma-error.mapper.ts
import { Prisma } from '@prisma/client';

export interface MappedProblem {
  status: number;
  title: string;
  detail: string;
  type: string;
}

export function mapPrismaError(err: unknown): MappedProblem | null {
  if (!(err instanceof Prisma.PrismaClientKnownRequestError)) {
    return null;
  }

  switch (err.code) {
    case 'P2002': {
      const target = Array.isArray(err.meta?.target)
        ? err.meta.target.join(', ')
        : String(err.meta?.target ?? 'field');
      return {
        status: 409,
        type: 'https://api.example.com/errors/unique-constraint',
        title: 'Conflict',
        detail: `이미 사용 중인 값입니다: ${target}`,
      };
    }
    case 'P2025':
      return {
        status: 404,
        type: 'https://api.example.com/errors/not-found',
        title: 'Not Found',
        detail: '요청한 리소스를 찾을 수 없습니다.',
      };
    case 'P2003':
      return {
        status: 409,
        type: 'https://api.example.com/errors/foreign-key-constraint',
        title: 'Conflict',
        detail: '연관된 데이터가 존재하거나 참조 대상이 유효하지 않습니다.',
      };
    default:
      return {
        status: 500,
        type: 'https://api.example.com/errors/database-error',
        title: 'Database Error',
        detail: '데이터베이스 요청을 처리하지 못했습니다.',
      };
  }
}
```

---

## 6. 오프셋 vs 커서 페이지네이션과 N+1 방지

### 6.1 페이지네이션 전략 비교

- **오프셋(`skip` / `take`)**: 페이지 번호 UI(1, 2, 3...)에 적합하지만, `OFFSET 100000`처럼 뒤쪽으로 갈수록 앞선 행을 모두 스캔해 느려집니다.
- **커서(`cursor` / `take`)**: 무한 스크롤과 대용량 API에 적합합니다. 인덱스를 타므로 항상 일정한 속도를 유지합니다. 단, 정렬 키에 고유한 컬럼(`id`)을 마지막 보조 키로 반드시 포함해야 누락이나 중복이 발생하지 않습니다.

### 6.2 `select` vs `include`, 그리고 민감 필드 노출 방지

`User` 모델을 조회할 때 `include`만 무분별하게 사용하면 `passwordHash` 같은 민감한 컬럼이 응답 객체에 섞여 나갈 수 있습니다.

```typescript
// 나쁜 예: passwordHash가 메모리/응답으로 그대로 유출될 위험
const user = await prisma.user.findUnique({ where: { id } });

// 좋은 예: 필요한 컬럼만 명시적으로 select
const safeUser = await prisma.user.findUnique({
  where: { id },
  select: {
    id: true,
    email: true,
    name: true,
    role: true,
    createdAt: true,
  },
});
```

또한 루프 안에서 관계 데이터를 개별 조회하면 전형적인 **N+1 쿼리 문제**가 발생합니다. `select`/`include`로 한 번에 로딩하거나 `in` 조건으로 배치 조회하십시오.

---

## 7. 복잡한 집계와 안전한 Raw SQL

Prisma의 `groupBy`, `aggregate`로 대부분의 통계를 처리할 수 있습니다.

```typescript
const stats = await prisma.order.groupBy({
  by: ['status'],
  _count: { id: true },
  _sum: { totalCents: true },
});
```

윈도우 함수나 CTE처럼 SQL 표현력이 꼭 필요한 경우에는 `prisma.$queryRaw` 태그드 템플릿을 사용합니다. 태그드 템플릿에 보간된 변수는 자동으로 **파라미터 바인딩**되어 SQL 인젝션을 방지합니다.

```typescript
interface DailySalesRow {
  day: Date;
  order_count: bigint;
  revenue_cents: bigint;
}

export async function getDailySales(days: number): Promise<DailySalesRow[]> {
  return prisma.$queryRaw<DailySalesRow[]>`
    SELECT
      date_trunc('day', created_at) AS day,
      COUNT(*)::bigint AS order_count,
      COALESCE(SUM(total_cents), 0)::bigint AS revenue_cents
    FROM orders
    WHERE status IN ('PAID', 'SHIPPED')
      AND created_at >= NOW() - (${days} || ' days')::interval
    GROUP BY 1
    ORDER BY 1 DESC
  `;
}
```

> [!CAUTION]
> 사용자 입력을 문자열 결합으로 넣는 `prisma.$queryRawUnsafe`는 절대 사용하지 마십시오. JSON 응답으로 `bigint`를 직렬화할 때는 `Number()` 또는 `.toString()`으로 명시적 변환해야 `TypeError: Do not know how to serialize a BigInt`를 피할 수 있습니다.

---

## 8. 자주 하는 실수 체크리스트

- **개발 중 `prisma generate` 누락**: 스키마를 바꾼 뒤 타입이 맞지 않으면 `npx prisma generate` 실행 여부를 먼저 확인합니다.
- **요청마다 `new PrismaClient()` 생성**: 반드시 싱글턴 모듈로 export해서 재사용합니다.
- **민감 컬럼 미필터링**: `passwordHash` 같은 필드는 항상 `select`에서 제외합니다.
- **PostgreSQL `bigint` JSON 직렬화 실패**: `COUNT(*)` 등 집계 결과는 문자열이나 안전한 숫자로 변환합니다.

## 요약

- Prisma는 `schema.prisma`를 기반으로 타입 안전한 쿼리 클라이언트와 마이그레이션을 제공합니다.
- 실무 스키마는 `snake_case` DB 매핑(`@map`, `@@map`), 정수/Decimal 금액 필드, 복합 인덱스, 적절한 `onDelete` 제약을 갖춰야 합니다.
- `PrismaClient`는 싱글턴으로 관리하고 `SIGTERM`/`SIGINT`에서 `$disconnect()`를 호출합니다.
- `PrismaClientKnownRequestError`(`P2002`, `P2025`, `P2003`)를 중앙 에러 핸들러에서 RFC 9457 응답으로 변환하면 서비스 코드가 간결해집니다.
- 대용량 목록은 커서 페이지네이션을, 복잡한 집계는 파라미터 바인딩이 보장되는 `$queryRaw`를 사용합니다.

## 연습문제

1. `Product` 모델에 `Review` 모델(작성자 `User`, 상품 `Product`, 평점 `1~5`, 본문, 생성일)을 1:N 관계로 추가하고, 한 사용자가 같은 상품에 리뷰를 한 번만 남기도록 복합 `@@unique` 제약을 설계해 보세요.
2. `productService.list()`에 정렬 옵션(`newest`, `price_asc`, `price_desc`)을 추가하고, 각 정렬 모드에 맞는 커서 페이지네이션이 중복·누락 없이 동작하도록 수정해 보세요.
3. `prisma.category.findMany()`로 각 카테고리의 공개 상품 개수(`_count`)를 포함해 반환하는 `GET /api/v1/categories` 엔드포인트를 작성해 보세요.
4. `P2002` 에러가 발생했을 때 중복된 필드 이름을 포함한 RFC 9457 `409 Conflict` JSON 응답이 반환되는지 확인하는 테스트를 작성해 보세요.

---

[◀ 이전: 7장. 비동기 처리와 이벤트 루프](ch07-비동기처리와이벤트루프.md) | [📖 목차](00-목차.md) | [다음: 9장. 트랜잭션과 마이그레이션 ▶](ch09-트랜잭션과마이그레이션.md)
