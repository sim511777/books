# 18장. 실전 커머스 REST API 프로젝트

[◀ 이전: 17장. Docker 배포와 프로덕션 운영](ch17-Docker배포와프로덕션운영.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

지금까지 배운 모든 기술을 하나의 완성도 높은 **실전 커머스 REST API**로 통합합니다. Express 5 + TypeScript 5.x + Prisma + Zod + JWT 인증 + Redis + `pino` 구조화 로깅 + RFC 9457 에러 처리를 결합하여, **동시성 재고 차감(오버셀링 방지)** 과 **멱등성 키(`Idempotency-Key`)** 까지 고려한 실무 수준의 주문 서비스를 설계하고 구현합니다.

---

## 18.1 아키텍처 및 디렉터리 구조

단일 책임 원칙에 따라 기능(도메인)별 모듈로 구성하고, 각 모듈 내부를 **Router(HTTP) -> Service(비즈니스 로직) -> Prisma(데이터 접근)** 계층으로 나눕니다.

```mermaid
flowchart TD
    Client["클라이언트 (Web / Mobile)"] --> Express["Express 5 앱\nHelmet · CORS · pino-http · Metrics"]
    Express --> Auth["JWT 인증 / RBAC 미들웨어"]
    Auth --> Orders["orders 모듈\n(Router -> Schema -> Service)"]
    Auth --> Products["products 모듈"]
    Orders --> PG[("PostgreSQL\n(Prisma 트랜잭션)")]
    Orders --> Redis[("Redis\n(레이트 리밋 · 캐시)")]
    Express --> Err["전역 에러 핸들러\n(RFC 9457 Problem Details)"]
```

### 권장 디렉터리 구조

```text
commerce-api/
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── config/
│   │   └── env.ts               # Zod 환경 변수 검증
│   ├── middleware/
│   │   ├── auth.ts              # JWT 검증 및 requireRole()
│   │   ├── errorHandler.ts      # RFC 9457 전역 에러 처리
│   │   ├── httpLogger.ts        # pino-http
│   │   ├── metrics.ts           # Prometheus RED 메트릭
│   │   └── validate.ts          # Zod 요청 검증 미들웨어
│   ├── modules/
│   │   ├── auth/                # 회원가입, 로그인, 토큰 재발급
│   │   ├── products/            # 상품 목록/상세 조회, 관리자 등록
│   │   └── orders/
│   │       ├── order.router.ts
│   │       ├── order.schema.ts
│   │       └── order.service.ts
│   ├── routes/
│   │   └── health.ts            # /health/live, /health/ready
│   ├── shared/
│   │   ├── errors.ts            # AppError 계층
│   │   ├── logger.ts            # pino 인스턴스
│   │   ├── prisma.ts            # PrismaClient 싱글턴
│   │   ├── redis.ts             # Redis 클라이언트
│   │   └── requestContext.ts    # AsyncLocalStorage 컨텍스트
│   ├── app.ts                   # Express 앱 조립 (테스트에서 재사용)
│   ├── server.ts                # HTTP 리스닝 및 우아한 종료
│   └── telemetry.ts             # OpenTelemetry 자동 계측
├── tests/
│   └── orders.test.ts           # Vitest + Supertest 통합 테스트
├── Dockerfile
├── docker-compose.yml
├── package.json
└── tsconfig.json
```

---

## 18.2 Prisma 데이터 모델 설계

커머스 주문에서 가장 중요한 두 가지는 **주문 시점의 단가 스냅샷 보존(`unitPrice`)** 과 **중복 주문 방지를 위한 `idempotencyKey` 유니크 제약**입니다.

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
  CANCELLED
}

model User {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String
  name         String
  role         Role     @default(USER)
  orders       Order[]
  createdAt    DateTime @default(now())
}

model Product {
  id          String      @id @default(uuid())
  name        String
  description String      @default("")
  price       Int         // 원 단위 정수 (부동소수점 오차 방지)
  stock       Int
  isActive    Boolean     @default(true)
  orderItems  OrderItem[]
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt

  @@index([isActive, createdAt])
}

model Order {
  id             String      @id @default(uuid())
  userId         String
  user           User        @relation(fields: [userId], references: [id])
  status         OrderStatus @default(PENDING)
  totalAmount    Int
  idempotencyKey String      @unique
  items          OrderItem[]
  createdAt      DateTime    @default(now())
  updatedAt      DateTime    @updatedAt

  @@index([userId, createdAt])
}

model OrderItem {
  id        String  @id @default(uuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id])
  quantity  Int
  unitPrice Int     // 주문 시점 가격 스냅샷
}
```

> [!TIP]
> 금액 계산에는 절대 JavaScript의 부동소수점(`Float`)을 사용하지 마세요. 원화(KRW)는 정수(`Int`), 달러 등 소수 통화는 최소 화폐 단위(센트)의 정수 또는 `Decimal` 타입을 사용해야 `0.1 + 0.2 !== 0.3` 버그를 예방할 수 있습니다.

---

## 18.3 API 엔드포인트 명세

| 메서드 | 경로 | 인증/권한 | 설명 | 주요 상태 코드 |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | 공개 | 회원가입 | `201`, `400`, `409` |
| `POST` | `/api/v1/auth/login` | 공개 | 로그인 (JWT 발급) | `200`, `401` |
| `GET` | `/api/v1/products` | 공개 | 상품 목록 (커서/페이지네이션) | `200` |
| `GET` | `/api/v1/products/:id` | 공개 | 상품 단건 조회 | `200`, `404` |
| `POST` | `/api/v1/products` | `ADMIN` | 상품 등록 | `201`, `403` |
| `POST` | `/api/v1/orders` | `USER` | 주문 생성 (`Idempotency-Key` 필수) | `201`, `200`(중복), `409`(재고 부족) |
| `GET` | `/api/v1/orders` | `USER` | 내 주문 목록 조회 | `200` |
| `GET` | `/api/v1/orders/:id` | `USER` | 주문 상세 조회 (본인/관리자) | `200`, `403`, `404` |
| `POST` | `/api/v1/orders/:id/cancel` | `USER` | 주문 취소 및 재고 복구 | `200`, `409` |
| `GET` | `/health/live`, `/health/ready` | 공개 | Liveness / Readiness 프로브 | `200`, `503` |

---

## 18.4 핵심 구현

### 1. Express 5 앱 조립 (`src/app.ts`)

테스트에서 HTTP 포트 바인딩 없이 `supertest(createApp())`으로 검증할 수 있도록 앱 생성과 서버 시작(`server.ts`)을 분리합니다.

```typescript
// src/app.ts
import cors from 'cors';
import express from 'express';
import helmet from 'helmet';
import { env } from './config/env.js';
import { errorHandler, notFoundHandler } from './middleware/errorHandler.js';
import { httpLogger } from './middleware/httpLogger.js';
import { metricsHandler, metricsMiddleware } from './middleware/metrics.js';
import { authRouter } from './modules/auth/auth.router.js';
import { orderRouter } from './modules/orders/order.router.js';
import { productRouter } from './modules/products/product.router.js';
import { healthRouter } from './routes/health.js';
import { requestContextMiddleware } from './shared/requestContext.js';

export function createApp() {
  const app = express();

  app.set('trust proxy', 1);
  app.use(helmet());
  app.use(
    cors({
      origin: env.CORS_ORIGIN.split(',').map((o) => o.trim()),
      credentials: true,
    }),
  );

  app.use(httpLogger);
  app.use(requestContextMiddleware);
  app.use(metricsMiddleware);
  app.use(express.json({ limit: '100kb' }));

  app.use('/health', healthRouter);
  app.get('/metrics', metricsHandler);

  app.use('/api/v1/auth', authRouter);
  app.use('/api/v1/products', productRouter);
  app.use('/api/v1/orders', orderRouter);

  app.use(notFoundHandler);
  app.use(errorHandler);

  return app;
}
```

### 2. 주문 요청 Zod 스키마 (`src/modules/orders/order.schema.ts`)

동일 `productId`가 배열에 중복되어 들어오면 재고 차감이 두 번 일어날 수 있으므로 `.refine()`으로 검증합니다.

```typescript
// src/modules/orders/order.schema.ts
import { z } from 'zod';

export const createOrderSchema = z.object({
  body: z.object({
    items: z
      .array(
        z.object({
          productId: z.string().uuid(),
          quantity: z.number().int().min(1).max(99),
        }),
      )
      .min(1, '최소 1개 이상의 상품을 주문해야 합니다.')
      .max(20, '한 번에 최대 20종류의 상품만 주문할 수 있습니다.')
      .refine(
        (items) => new Set(items.map((i) => i.productId)).size === items.length,
        '동일한 상품이 중복되었습니다. 수량을 합산해 요청하세요.',
      ),
  }),
  headers: z.object({
    'idempotency-key': z.string().min(8).max(128),
  }),
});

export type CreateOrderInput = z.infer<typeof createOrderSchema>['body'];
```

### 3. 동시성 안전 주문 서비스 (`src/modules/orders/order.service.ts`)

동시에 10명의 사용자가 재고가 3개인 상품을 주문하면, 일반적인 `findUnique` -> `if (stock >= qty)` -> `update` 코드는 경쟁 상태(Race Condition)로 인해 **오버셀링(음수 재고)** 이 발생합니다. 대신 `updateMany`의 `where` 조건에 `stock: { gte: item.quantity }`를 포함시켜 DB 수준에서 원자적으로 차감합니다.

```typescript
// src/modules/orders/order.service.ts
import { AppError } from '../../shared/errors.js';
import { prisma } from '../../shared/prisma.js';
import { getLogger } from '../../shared/requestContext.js';
import type { CreateOrderInput } from './order.schema.js';

export async function createOrder(
  userId: string,
  idempotencyKey: string,
  input: CreateOrderInput,
) {
  const log = getLogger();

  // 1. 멱등성 체크: 이미 처리된 요청이면 기존 주문 반환
  const existing = await prisma.order.findUnique({
    where: { idempotencyKey },
    include: { items: true },
  });
  if (existing) {
    if (existing.userId !== userId) {
      throw new AppError(409, 'IDEMPOTENCY_KEY_CONFLICT', '이미 사용 중인 멱등성 키입니다.');
    }
    log.info({ orderId: existing.id }, '멱등성 키 재사용: 기존 주문을 반환합니다.');
    return { order: existing, deduplicated: true };
  }

  // 2. 데드락 방지를 위해 productId 오름차순 정렬
  const sortedItems = [...input.items].sort((a, b) =>
    a.productId.localeCompare(b.productId),
  );

  // 3. 트랜잭션 내 원자적 재고 차감 및 주문 생성
  const order = await prisma.$transaction(async (tx) => {
    let totalAmount = 0;
    const orderItemsData: Array<{
      productId: string;
      quantity: number;
      unitPrice: number;
    }> = [];

    for (const item of sortedItems) {
      const product = await tx.product.findUnique({
        where: { id: item.productId, isActive: true },
        select: { id: true, name: true, price: true },
      });

      if (!product) {
        throw new AppError(404, 'PRODUCT_NOT_FOUND', `상품을 찾을 수 없습니다: ${item.productId}`);
      }

      // 원자적 조건부 재고 차감 (오버셀링 방지)
      const updated = await tx.product.updateMany({
        where: {
          id: item.productId,
          stock: { gte: item.quantity },
        },
        data: {
          stock: { decrement: item.quantity },
        },
      });

      if (updated.count === 0) {
        throw new AppError(
          409,
          'INSUFFICIENT_STOCK',
          `'${product.name}' 상품의 재고가 부족합니다.`,
        );
      }

      totalAmount += product.price * item.quantity;
      orderItemsData.push({
        productId: product.id,
        quantity: item.quantity,
        unitPrice: product.price,
      });
    }

    return tx.order.create({
      data: {
        userId,
        idempotencyKey,
        totalAmount,
        items: { create: orderItemsData },
      },
      include: { items: true },
    });
  });

  log.info({ orderId: order.id, totalAmount: order.totalAmount }, '주문이 생성되었습니다.');
  return { order, deduplicated: false };
}
```

> [!IMPORTANT]
> **왜 `productId`를 오름차순으로 정렬하나요?**
> 주문 A가 `(상품1 -> 상품2)` 순서로, 주문 B가 `(상품2 -> 상품1)` 순서로 동시에 행 잠금(Row Lock)을 잡으면 **교착 상태(Deadlock)** 가 발생합니다. 모든 트랜잭션이 동일한 정렬 순서로 잠금을 획득하도록 하면 데드락을 근본적으로 예방할 수 있습니다.

### 4. 주문 라우터 (`src/modules/orders/order.router.ts`)

Express 5는 `async` 라우트 핸들러에서 발생한 rejected Promise를 자동으로 전역 에러 미들웨어로 전달하므로, 별도의 `asyncHandler` 래퍼가 필요 없습니다.

```typescript
// src/modules/orders/order.router.ts
import { Router } from 'express';
import { requireAuth } from '../../middleware/auth.js';
import { validate } from '../../middleware/validate.js';
import { createOrderSchema } from './order.schema.js';
import { createOrder } from './order.service.js';

export const orderRouter = Router();

orderRouter.use(requireAuth);

orderRouter.post('/', validate(createOrderSchema), async (req, res) => {
  const idempotencyKey = req.header('idempotency-key')!;
  const { order, deduplicated } = await createOrder(
    req.user!.id,
    idempotencyKey,
    req.body,
  );

  res.status(deduplicated ? 200 : 201).json(order);
});
```

---

## 18.5 동시성 통합 테스트 (Vitest + Supertest)

재고가 1개인 상품에 두 개의 주문을 동시에(`Promise.all`) 보냈을 때, 정확히 하나만 `201 Created`로 성공하고 다른 하나는 `409 Conflict`로 실패하며 재고가 `0`으로 유지되는지 검증합니다.

```typescript
// tests/orders.test.ts
import request from 'supertest';
import { describe, expect, it } from 'vitest';
import { createApp } from '../src/app.js';

const app = createApp();

describe('POST /api/v1/orders 동시성 검증', () => {
  it('재고 1개 상품에 동시 주문 시 1건만 성공하고 1건은 409를 반환한다', async () => {
    const token = process.env.TEST_USER_TOKEN!;
    const lastStockProductId = process.env.TEST_LAST_STOCK_PRODUCT_ID!;

    const [res1, res2] = await Promise.all([
      request(app)
        .post('/api/v1/orders')
        .set('Authorization', `Bearer ${token}`)
        .set('Idempotency-Key', 'order-race-key-0001')
        .send({ items: [{ productId: lastStockProductId, quantity: 1 }] }),
      request(app)
        .post('/api/v1/orders')
        .set('Authorization', `Bearer ${token}`)
        .set('Idempotency-Key', 'order-race-key-0002')
        .send({ items: [{ productId: lastStockProductId, quantity: 1 }] }),
    ]);

    const statuses = [res1.status, res2.status].sort();
    expect(statuses).toEqual([201, 409]);
  });
});
```

---

## 18.6 실행 및 API 호출 예시

```bash
# 스택 실행 및 마이그레이션
docker compose up -d postgres redis
npx prisma migrate deploy
npx prisma db seed
npm run dev
```

```bash
curl -X POST http://localhost:3000/api/v1/orders \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Idempotency-Key: 550e8400-e29b-41d4-a716-446655440001" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d","quantity":2}]}'
```

응답 (`201 Created`):

```json
{
  "id": "c4f1d2a0-7e83-4d2c-9c5f-1a2b3c4d5e6f",
  "userId": "2d3e4f5a-6b7c-8d9e-0f1a-2b3c4d5e6f7a",
  "status": "PENDING",
  "totalAmount": 58000,
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440001",
  "items": [
    {
      "id": "11111111-2222-3333-4444-555555555555",
      "productId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "quantity": 2,
      "unitPrice": 29000
    }
  ],
  "createdAt": "2026-12-23T21:30:00.000Z"
}
```

---

## 18.7 실무 확장 과제

이 프로젝트를 포트폴리오나 사내 템플릿으로 발전시키려면 다음 기능을 단계적으로 추가해 보세요.

1. **결제 웹훅(Webhook) 검증**: 외부 PG사의 HMAC 서명을 검증하여 주문 상태를 `PENDING` -> `PAID`로 안전하게 전이합니다.
2. **실시간 주문 알림 (SSE)**: 14장에서 배운 Server-Sent Events로 관리자와 구매자에게 실시간 상태 변경을 푸시합니다.
3. **비동기 이벤트 처리**: 주문 완료 후 이메일 발송이나 적립금 지급은 BullMQ + Redis 큐로 분리하여 API 응답 지연 시간을 줄입니다.

---

## 요약

- 도메인 모듈 구조(`Router -> Schema -> Service -> Prisma`)와 `app.ts`/`server.ts` 분리는 유지보수성과 테스트 가능성을 크게 높입니다.
- 금액은 **정수 단위**, 주문 시점 단가는 **`OrderItem.unitPrice` 스냅샷**으로 저장합니다.
- **원자적 조건부 업데이트(`updateMany` + `stock: { gte }`)** 와 **상품 ID 정렬**으로 오버셀링과 데드락을 동시에 예방합니다.
- **`Idempotency-Key` 유니크 제약**으로 네트워크 재시도로 인한 중복 결제를 안전하게 차단합니다.

---

## 연습문제

1. `POST /api/v1/orders/:id/cancel` 엔드포인트를 구현하여, `PENDING` 상태인 주문만 취소하고 트랜잭션 안에서 차감됐던 상품 재고를 원자적으로 복구(`increment`)하세요.
2. 동일한 `Idempotency-Key`로 주문을 두 번 요청했을 때 두 번째 응답이 `200 OK`와 동일한 주문 ID를 반환하고, 재고는 한 번만 차감되는 통합 테스트를 작성하세요.
3. `GET /api/v1/products` 목록 조회에 Redis 캐시(TTL 60초)를 적용하고, 관리자가 상품 가격을 수정할 때 해당 캐시 키를 무효화하세요.
4. `prisma.$transaction` 내부에서 `order.create` 시점에 동일한 `idempotencyKey`가 동시에 들어와 `P2002`(Unique Constraint Violation) 에러가 발생할 경우, 이를 잡아 기존 주문을 조회해 반환하도록 동시성 방어를 완성하세요.

[◀ 이전: 17장. Docker 배포와 프로덕션 운영](ch17-Docker배포와프로덕션운영.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
