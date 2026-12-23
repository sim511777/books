# 3장. Express 앱 구조와 라우팅

[◀ 이전: 2장. TypeScript 프로젝트 셋업](ch02-TypeScript프로젝트셋업.md) | [📖 목차](00-목차.md) | [다음: 4장. 미들웨어 아키텍처 ▶](ch04-미들웨어아키텍처.md)

---

## 이 장에서 배우는 것

- 유지보수성과 테스트 용이성을 높이는 **`app.ts` / `server.ts` 분리**와 Graceful Shutdown 기본 구조
- Express 5 미들웨어 파이프라인의 전체 요청 처리 흐름
- 기능(도메인) 기반 디렉터리 구조와 **Router → Controller → Service** 계층 분리 원칙
- Express 5(`path-to-regexp` v8)의 새로운 라우팅 문법과 안전한 `req.params`/`req.query` 다루기
- 실전 상품(Products) 리소스를 대상으로 한 모듈형 CRUD API 구현

---

## 3.1 요청 처리 흐름 한눈에 보기

본격적으로 폴더와 라우터를 나누기 전에, HTTP 요청 하나가 Express 5 애플리케이션을 통과하는 전체 흐름을 먼저 머릿속에 그려 두어야 합니다.

![Express 5 미들웨어 파이프라인](images/express-middleware-pipeline.svg)

핵심 원칙은 명확합니다.

1. **등록 순서가 곧 실행 순서**입니다. 보안·로거·파서 같은 전역 미들웨어는 라우터보다 먼저 등록합니다.
2. **비즈니스 로직은 Express 객체(`req`, `res`)를 알지 못해야** 합니다. 서비스 계층은 순수한 입력값과 도메인 모델만 다루므로 단위 테스트와 재사용이 쉬워집니다.
3. **에러 처리는 한곳으로 모읍니다.** Express 5에서는 `async` 컨트롤러에서 예외를 던지면 자동으로 가장 마지막의 4인자 에러 미들웨어로 전달됩니다.

---

## 3.2 `app.ts`와 `server.ts` 분리

실무 Express 프로젝트에서는 앱 조립 로직(`app.ts`)과 네트워크 포트 바인딩/프로세스 생명주기 관리(`server.ts`)를 반드시 분리합니다.

| 파일 | 책임 | 테스트 시 사용 여부 |
|------|------|---------------------|
| `src/app.ts` | `express()` 생성, 전역 미들웨어, API 라우터, 404, 에러 핸들러 연결 | **예** (`createApp()`을 Supertest에 전달) |
| `src/server.ts` | `app.listen(port)`, `SIGINT`/`SIGTERM` 신호 처리, Graceful Shutdown | 아니오 (실제 실행 진입점) |

### `src/server.ts` (Graceful Shutdown 포함)

운영 환경에서 배포나 재시작으로 `SIGTERM` 신호가 들어올 때, 처리 중인 HTTP 요청을 강제로 끊지 않고 완료시킨 뒤 서버를 내려야 데이터 손실이나 502 오류를 예방할 수 있습니다.

```typescript
// src/server.ts
import { createApp } from './app.js';
import { env } from './config/env.js';

const app = createApp();

const server = app.listen(env.PORT, () => {
  console.info(`[${env.APP_NAME}] listening on http://localhost:${env.PORT} (${env.NODE_ENV})`);
});

// 비정상 종료 방지 및 우아한 종료(Graceful Shutdown)
let isShuttingDown = false;

function shutdown(signal: string): void {
  if (isShuttingDown) return;
  isShuttingDown = true;

  console.info(`[${env.APP_NAME}] ${signal} 수신: 진행 중인 요청을 마무리하고 종료합니다.`);

  // 강제 종료 타임아웃 (10초)
  const forceExitTimer = setTimeout(() => {
    console.error('종료 시간 초과로 프로세스를 강제 종료합니다.');
    process.exit(1);
  }, 10_000);
  forceExitTimer.unref();

  server.close((err) => {
    if (err) {
      console.error('서버 종료 중 오류:', err);
      process.exit(1);
    }
    console.info(`[${env.APP_NAME}] HTTP 서버가 정상 종료되었습니다.`);
    process.exit(0);
  });
}

process.on('SIGINT', () => shutdown('SIGINT'));
process.on('SIGTERM', () => shutdown('SIGTERM'));
```

`forceExitTimer.unref()`를 호출하면 HTTP 연결이 정상적으로 먼저 닫혔을 때 타이머 때문에 프로세스가 10초 동안 불필요하게 살아 있는 문제를 막을 수 있습니다.

---

## 3.3 실무 디렉터리 구조: 계층형 vs 도메인(기능)형

프로젝트가 커지면 단일 `app.ts`에 모든 라우트를 넣는 방식은 곧 한계에 부딪힙니다. 크게 두 가지 구조가 널리 쓰입니다.

| 구조 | 예시 | 장점 | 단점 |
|------|------|------|------|
| **계층형 (Layer-based)** | `routes/`, `controllers/`, `services/` | 소규모 프로젝트에서 직관적 | 기능이 늘면 하나의 도메인을 수정할 때 여러 폴더를 오가야 함 |
| **기능형 (Feature-based)** | `modules/products/`, `modules/orders/` | 도메인 응집도가 높고 확장·분리(마이크로서비스화)에 유리 | 초기 파일 수가 다소 많아 보일 수 있음 |

이 책에서는 중대형 실무 서비스에 잘 맞는 **기능(도메인) 기반 모듈 구조**를 채택합니다.

```text
src/
├── config/
│   └── env.ts
├── middlewares/
│   ├── not-found.ts
│   └── error-handler.ts
├── modules/
│   └── products/
│       ├── product.types.ts       # 도메인 타입 & DTO
│       ├── product.service.ts     # 비즈니스 로직 (Express 비의존)
│       ├── product.controller.ts  # HTTP 요청/응답 변환
│       └── product.routes.ts      # Express Router 정의
├── routes/
│   └── index.ts                   # /api/v1 통합 라우터
├── app.ts
└── server.ts
```

---

## 3.4 Express 5 라우팅 문법과 주요 변경점

Express 5는 내부 경로 매칭 엔진을 **`path-to-regexp` v8**로 업그레이드하면서 모호한 정규식과 특수 문자 규칙을 크게 정리했습니다.

| 패턴 목적 | Express 4 | Express 5 | 비고 |
|-----------|-----------|-----------|------|
| 기본 경로 매개변수 | `/products/:id` | `/products/:id` | 동일 |
| 여러 매개변수 | `/orders/:orderId/items/:itemId` | `/orders/:orderId/items/:itemId` | 동일 |
| 선택적 매개변수 | `/products/:id?` | **`/products/{:id}`** | 중괄호 `{...}`로 감싸야 함 |
| 와일드카드 경로 | `/files/*` | **`/files/*splat`** | 와일드카드에 이름 부여 필수 |
| 루트 포함 전체 캐치올 | `app.get('*', ...)` | **`app.get('/{*splat}', ...)`** 또는 **`app.use(...)`** | 404 처리는 `app.use()` 권장 |

> [!WARNING]
> Express 5에서 `req.params.splat`은 배열(`string[]`) 형태로 반환될 수 있으며, **경로 내 특수 정규식(`/:id(\\d+)`) 문법은 더 이상 지원되지 않습니다.** 숫자 ID 검증 등은 라우트 패턴이 아니라 Zod 스키마([5장](ch05-요청검증과Zod.md))나 컨트롤러에서 명시적으로 수행하는 것이 훨씬 안전하고 가독성도 좋습니다.

### `mergeParams: true`로 중첩 라우터 만들기

리소스 계층 관계(예: `/api/v1/products/:productId/reviews`)를 별도 라우터 파일로 분리할 때는 하위 라우터에 반드시 `{ mergeParams: true }` 옵션을 넘겨야 상위 라우터의 `:productId`를 읽을 수 있습니다.

```typescript
import { Router } from 'express';

// 하위 라우터: 부모의 :productId 접근 가능
export const reviewRouter = Router({ mergeParams: true });

reviewRouter.get('/', (req, res) => {
  const { productId } = req.params as { productId: string };
  res.json({ productId, reviews: [] });
});
```

---

## 3.5 실전 예제: `products` 모듈형 CRUD API

지금까지 설계한 구조대로 `/api/v1/products` 리소스를 완성해 봅시다. (DB 연동 전까지는 메모리 `Map`을 사용하며, 8장에서 Prisma로 교체합니다.)

### 1) 도메인 타입 (`src/modules/products/product.types.ts`)

```typescript
export interface Product {
  id: string;
  name: string;
  price: number;
  stock: number;
  createdAt: string;
  updatedAt: string;
}

export interface CreateProductInput {
  name: string;
  price: number;
  stock: number;
}

export type UpdateProductInput = Partial<CreateProductInput>;

export interface ListProductsQuery {
  page: number;
  limit: number;
  q?: string | undefined;
}
```

### 2) 서비스 계층 (`src/modules/products/product.service.ts`)

`req`와 `res`를 전혀 import하지 않는 순수 TypeScript 클래스/모듈입니다.

```typescript
import { randomUUID } from 'node:crypto';
import type {
  CreateProductInput,
  ListProductsQuery,
  Product,
  UpdateProductInput,
} from './product.types.js';

const store = new Map<string, Product>();

// 초기 샘플 데이터
const seedId = 'prod-001';
const now = new Date().toISOString();
store.set(seedId, {
  id: seedId,
  name: 'Node.js 실무 백엔드 입문서',
  price: 32000,
  stock: 50,
  createdAt: now,
  updatedAt: now,
});

export const productService = {
  list(query: ListProductsQuery) {
    const all = Array.from(store.values());
    const keyword = query.q?.trim().toLowerCase();

    const filtered = keyword
      ? all.filter((item) => item.name.toLowerCase().includes(keyword))
      : all;

    const start = (query.page - 1) * query.limit;
    const items = filtered.slice(start, start + query.limit);

    return {
      items,
      meta: {
        total: filtered.length,
        page: query.page,
        limit: query.limit,
      },
    };
  },

  findById(id: string): Product | undefined {
    return store.get(id);
  },

  create(input: CreateProductInput): Product {
    const timestamp = new Date().toISOString();
    const product: Product = {
      id: randomUUID(),
      ...input,
      createdAt: timestamp,
      updatedAt: timestamp,
    };
    store.set(product.id, product);
    return product;
  },

  update(id: string, input: UpdateProductInput): Product | undefined {
    const existing = store.get(id);
    if (!existing) return undefined;

    const updated: Product = {
      ...existing,
      ...input,
      updatedAt: new Date().toISOString(),
    };
    store.set(id, updated);
    return updated;
  },

  remove(id: string): boolean {
    return store.delete(id);
  },
};
```

### 3) 컨트롤러 계층 (`src/modules/products/product.controller.ts`)

Express 5에서는 `req.query`가 getter이므로, 직접 재할당하지 않고 파싱된 값을 지역 변수로 만들어 서비스에 넘깁니다.

```typescript
import type { Request, Response } from 'express';
import { productService } from './product.service.js';
import type { CreateProductInput, UpdateProductInput } from './product.types.js';

export const productController = {
  list(req: Request, res: Response) {
    const rawPage = Number(req.query.page ?? 1);
    const rawLimit = Number(req.query.limit ?? 10);
    const q = typeof req.query.q === 'string' ? req.query.q : undefined;

    const page = Number.isInteger(rawPage) && rawPage > 0 ? rawPage : 1;
    const limit =
      Number.isInteger(rawLimit) && rawLimit > 0 && rawLimit <= 100 ? rawLimit : 10;

    const result = productService.list({ page, limit, q });
    res.json(result);
  },

  getById(req: Request<{ id: string }>, res: Response) {
    const product = productService.findById(req.params.id);
    if (!product) {
      res.status(404).json({ message: '상품을 찾을 수 없습니다.' });
      return;
    }
    res.json(product);
  },

  create(req: Request<unknown, unknown, CreateProductInput>, res: Response) {
    const created = productService.create(req.body);
    res.status(201).location(`/api/v1/products/${created.id}`).json(created);
  },

  update(req: Request<{ id: string }, unknown, UpdateProductInput>, res: Response) {
    const updated = productService.update(req.params.id, req.body);
    if (!updated) {
      res.status(404).json({ message: '수정할 상품을 찾을 수 없습니다.' });
      return;
    }
    res.json(updated);
  },

  remove(req: Request<{ id: string }>, res: Response) {
    const deleted = productService.remove(req.params.id);
    if (!deleted) {
      res.status(404).json({ message: '삭제할 상품을 찾을 수 없습니다.' });
      return;
    }
    res.status(204).send();
  },
};
```

> [!NOTE]
> 위 컨트롤러의 `req.body` 타입 단언(`CreateProductInput`)은 **아직 런타임 검증을 거치지 않은 상태**입니다. 클라이언트가 `price: "공짜"` 같은 잘못된 값을 보내면 그대로 저장됩니다. 다음 장들에서 검증 미들웨어와 **Zod**([5장](ch05-요청검증과Zod.md))를 붙여 컴파일 타임과 런타임 타입을 완벽히 일치시킬 것입니다.

### 4) 라우터 (`src/modules/products/product.routes.ts`)

```typescript
import { Router } from 'express';
import { productController } from './product.controller.js';

export const productRouter = Router();

productRouter.get('/', productController.list);
productRouter.post('/', productController.create);
productRouter.get('/:id', productController.getById);
productRouter.patch('/:id', productController.update);
productRouter.delete('/:id', productController.remove);
```

### 5) 통합 API 라우터 및 `app.ts` 조립

```typescript
// src/routes/index.ts
import { Router } from 'express';
import { productRouter } from '../modules/products/product.routes.js';

export const apiRouter = Router();

apiRouter.use('/products', productRouter);
```

```typescript
// src/app.ts
import express, { type Express, type NextFunction, type Request, type Response } from 'express';
import { env } from './config/env.js';
import { apiRouter } from './routes/index.js';

export function createApp(): Express {
  const app = express();

  app.disable('x-powered-by');
  app.use(express.json({ limit: '1mb' }));

  app.get('/health', (_req: Request, res: Response) => {
    res.json({ status: 'ok', service: env.APP_NAME });
  });

  // API 버전 프리픽스
  app.use('/api/v1', apiRouter);

  // 404 Not Found 핸들러
  app.use((req: Request, res: Response) => {
    res.status(404).json({
      error: 'Not Found',
      path: req.originalUrl,
    });
  });

  // 전역 에러 핸들러 (4개 인자 필수)
  app.use((err: Error, _req: Request, res: Response, _next: NextFunction) => {
    console.error('[Unhandled Error]', err);
    res.status(500).json({
      error: 'Internal Server Error',
      message: env.NODE_ENV === 'production' ? '서버 내부 오류가 발생했습니다.' : err.message,
    });
  });

  return app;
}
```

---

## 3.6 API 호출 테스트

서버를 실행(`npm run dev`)한 뒤 `curl`로 CRUD 전체 흐름을 확인합니다.

```bash
# 목록 조회
curl -s "http://localhost:3000/api/v1/products?page=1&limit=10"

# 생성
curl -i -s -X POST http://localhost:3000/api/v1/products \
  -H "Content-Type: application/json" \
  -d '{"name":"TypeScript 5 완벽 가이드","price":28000,"stock":30}'

# 단건 조회
curl -s http://localhost:3000/api/v1/products/prod-001

# 부분 수정
curl -s -X PATCH http://localhost:3000/api/v1/products/prod-001 \
  -H "Content-Type: application/json" \
  -d '{"price":29500}'

# 삭제
curl -i -s -X DELETE http://localhost:3000/api/v1/products/prod-001
```

생성 응답 예시:

```text
HTTP/1.1 201 Created
Location: /api/v1/products/8a3c6b2e-...
Content-Type: application/json; charset=utf-8

{"id":"8a3c6b2e-...","name":"TypeScript 5 완벽 가이드","price":28000,"stock":30,"createdAt":"2026-12-23T21:30:00.000Z","updatedAt":"2026-12-23T21:30:00.000Z"}
```

---

## 라우트 설계 모범 사례와 흔한 실수

| 항목 | 권장 방식 | 피해야 할 방식 |
|------|-----------|---------------|
| **정적 경로 vs 동적 경로 순서** | `/products/search`를 `/products/:id` **보다 먼저** 등록 | `/:id`를 먼저 두어 `search`가 ID로 매칭됨 |
| **HTTP 메서드 의미** | 생성 `201 Created` + `Location` 헤더, 삭제 `204 No Content` | 모든 응답을 무조건 `200 OK`로 반환 |
| **URL 명명 규칙** | 복수 명사, 소문자 kebab-case (`/api/v1/order-items`) | 동사 포함 (`/api/getProducts`, `/deleteUser`) |
| **버전 관리** | `/api/v1` 프리픽스로 하위 호환성 확보 | 버전 없는 루트 경로에 API 직접 노출 |
| **에러 핸들러 위치** | 모든 라우터·404 미들웨어 **뒤**에 마지막으로 등록 | 라우터보다 먼저 등록해 에러가 전달되지 않음 |

---

## 요약

- **`app.ts`와 `server.ts`를 분리**하면 통합 테스트에서 포트를 열지 않고도 앱을 직접 검증할 수 있으며, `server.ts`에서 Graceful Shutdown을 깔끔하게 관리할 수 있습니다.
- **Router → Controller → Service** 계층 분리와 기능 기반(`src/modules/<feature>/`) 구조를 사용하면 도메인이 커져도 코드 응집도와 테스트 가능성이 유지됩니다.
- Express 5의 `path-to-regexp` v8은 와일드카드(`/*splat`), 선택적 파라미터(`/{:id}`) 문법을 엄격하게 요구합니다.
- REST 응답은 적절한 상태 코드(`200`, `201`, `204`, `404`)와 `Location` 헤더로 의미를 명확히 전달해야 합니다.

## 연습문제

1. **정적 라우트 추가**: `productRouter`에 `GET /api/v1/products/stats` 엔드포인트를 추가해 전체 상품 수, 총 재고 수량, 평균 가격을 반환하도록 구현해 보세요. (라우트 등록 순서에 주의하세요!)
2. **중첩 라우터 실습**: `src/modules/products/review.routes.ts`를 만들고 `mergeParams: true`를 사용해 `GET /api/v1/products/:productId/reviews`와 `POST /api/v1/products/:productId/reviews`를 연결해 보세요.
3. **Graceful Shutdown 테스트**: 요청 처리에 3초가 걸리는 `GET /slow` 라우트를 임시로 추가한 뒤, `curl http://localhost:3000/slow`를 호출하고 즉시 서버 터미널에서 `Ctrl+C`(`SIGINT`)를 눌러 진행 중인 응답이 끝난 뒤 종료되는지 확인해 보세요.
4. **응답 헤더 표준화**: `res.status(201).location(...)` 응답을 브라우저 프런트엔드가 다른 오리진(CORS)에서 읽을 수 있으려면 어떤 헤더(`Access-Control-Expose-Headers`)가 필요한지 조사해 정리해 보세요.

---

[◀ 이전: 2장. TypeScript 프로젝트 셋업](ch02-TypeScript프로젝트셋업.md) | [📖 목차](00-목차.md) | [다음: 4장. 미들웨어 아키텍처 ▶](ch04-미들웨어아키텍처.md)
