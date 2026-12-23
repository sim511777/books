# 15장. 테스트: Vitest와 Supertest

[◀ 이전: 14장. 실시간 통신: WebSocket과 SSE](ch14-실시간통신_WebSocket과SSE.md) | [📖 목차](00-목차.md) | [다음: 16장. 로깅과 관측 가능성 ▶](ch16-로깅과관측가능성.md)

---

기능이 늘어날수록 "수동으로 Postman을 눌러서 확인하는 방식"은 급격히 한계에 부딪힙니다. 리팩터링할 때마다 기존 로그인·결제·권한 체크가 깨졌을까 두려워진다면, 자동화된 테스트가 필요한 시점입니다.

이 장에서는 ESM과 TypeScript를 별도 빌드 설정 없이 빠르게 실행하는 **Vitest**, Express 앱에 HTTP 요청을 보내는 **Supertest**, 그리고 실제 PostgreSQL 컨테이너로 DB 연동까지 검증하는 **Testcontainers** 기반의 실무 테스트 전략을 다룹니다.

---

## 15.1 백엔드 테스트 피라미드

모든 것을 E2E 테스트로만 작성하면 실행 시간이 느리고 플레이키(Flaky, 간헐적 실패)해집니다. 반대로 단위 테스트만 가득하면 실제 라우터·미들웨어·SQL 쿼리 오류를 놓칩니다.

```mermaid
flowchart TB
    E2E["E2E / 통합 테스트 (Testcontainers + 실제 DB)"]
    API["API 테스트 (Supertest + Express app)"]
    Unit["단위 테스트 (Vitest: 서비스 로직, 유틸, 검증 스키마)"]
    E2E --- API --- Unit
```

| 계층 | 검증 대상 | 실행 속도 | 권장 비중 |
| --- | --- | --- | --- |
| **단위 테스트** | 가격 계산, 할인 규칙, Zod 스키마, 토큰 유틸 | 매우 빠름 (ms) | 60~70% |
| **API 통합 테스트** | 라우팅, 미들웨어, 상태 코드, 에러 응답 포맷 | 빠름 (수백 ms) | 20~30% |
| **DB 통합 테스트** | Prisma 쿼리, 트랜잭션, 제약조건, 마이그레이션 | 보통 (초 단위) | 10~15% |

> **핵심 설계 원칙**: 테스트하기 쉬운 Express 앱을 만들려면 **`app.ts` (Express 인스턴스 생성 및 반환)와 `server.ts` (`app.listen()` 실행)를 반드시 분리**해야 합니다. Supertest는 포트 충돌 없이 `createApp()` 결과물을 직접 받아 테스트할 수 있습니다.

---

## 15.2 Vitest + Supertest 환경 구성

### 설치

```bash
npm install -D vitest supertest @types/supertest @vitest/coverage-v8
```

### `vitest.config.ts`

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    globals: false,
    environment: "node",
    include: ["src/**/*.test.ts", "tests/**/*.test.ts"],
    clearMocks: true,
    restoreMocks: true,
    coverage: {
      provider: "v8",
      reporter: ["text", "html"],
      exclude: ["dist/**", "src/server.ts", "**/*.d.ts"],
    },
  },
});
```

### `package.json` 스크립트

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage"
  }
}
```

---

## 15.3 단위 테스트 작성하기

외부 I/O(DB, 네트워크, 현재 시각)가 없는 순수 비즈니스 로직은 가장 작성하기 쉽고 가치가 높습니다.

```typescript
// src/services/pricing.ts
export interface OrderLine {
  unitPrice: number;
  quantity: number;
}

export function calculateOrderTotal(lines: OrderLine[], discountRate = 0): number {
  if (discountRate < 0 || discountRate > 0.5) {
    throw new RangeError("할인율은 0 이상 0.5 이하여야 합니다.");
  }
  const subtotal = lines.reduce((sum, item) => sum + item.unitPrice * item.quantity, 0);
  const discounted = Math.round(subtotal * (1 - discountRate));
  const shippingFee = discounted >= 50_000 || discounted === 0 ? 0 : 3_000;
  return discounted + shippingFee;
}
```

```typescript
// src/services/pricing.test.ts
import { describe, it, expect } from "vitest";
import { calculateOrderTotal } from "./pricing.js";

describe("calculateOrderTotal", () => {
  it("5만원 미만 주문에는 배송비 3,000원을 더한다", () => {
    const total = calculateOrderTotal([{ unitPrice: 12_000, quantity: 2 }]);
    expect(total).toBe(27_000);
  });

  it("할인 적용 후 5만원 이상이면 무료 배송이다", () => {
    const total = calculateOrderTotal([{ unitPrice: 30_000, quantity: 2 }], 0.1);
    expect(total).toBe(54_000);
  });

  it("빈 장바구니는 0원을 반환한다", () => {
    expect(calculateOrderTotal([])).toBe(0);
  });

  it("할인율이 범위를 벗어나면 RangeError를 던진다", () => {
    expect(() => calculateOrderTotal([{ unitPrice: 10_000, quantity: 1 }], 0.8)).toThrow(
      RangeError,
    );
  });
});
```

---

## 15.4 Supertest로 Express API 테스트하기

`createApp()`으로 만든 Express 인스턴스를 Supertest에 넘겨 HTTP 메서드, 헤더, JSON 바디, 상태 코드, 에러 포맷을 검증합니다.

```typescript
// tests/api/products.test.ts
import request from "supertest";
import { describe, it, expect, vi, beforeEach } from "vitest";
import { createApp } from "../../src/app.js";

// Prisma 클라이언트를 모킹해 DB 없이 라우터/검증/에러 처리 검증
vi.mock("../../src/lib/prisma.js", () => ({
  prisma: {
    product: {
      findUnique: vi.fn(),
      create: vi.fn(),
    },
  },
}));

import { prisma } from "../../src/lib/prisma.js";

describe("Products API", () => {
  const app = createApp();

  beforeEach(() => {
    vi.mocked(prisma.product.findUnique).mockReset();
    vi.mocked(prisma.product.create).mockReset();
  });

  it("GET /api/products/:id - 존재하는 상품이면 200과 JSON을 반환한다", async () => {
    vi.mocked(prisma.product.findUnique).mockResolvedValue({
      id: "prod_01",
      name: "기계식 키보드",
      price: 129_000,
    } as never);

    const res = await request(app).get("/api/products/prod_01");

    expect(res.status).toBe(200);
    expect(res.headers["content-type"]).toMatch(/application\/json/);
    expect(res.body).toEqual({
      id: "prod_01",
      name: "기계식 키보드",
      price: 129_000,
    });
  });

  it("GET /api/products/:id - 없는 상품이면 404를 반환한다", async () => {
    vi.mocked(prisma.product.findUnique).mockResolvedValue(null);

    const res = await request(app).get("/api/products/unknown");

    expect(res.status).toBe(404);
    expect(res.body.message).toContain("찾을 수 없습니다");
  });

  it("POST /api/products - 가격이 음수면 400 검증 에러를 반환한다", async () => {
    const res = await request(app)
      .post("/api/products")
      .send({ name: "테스트 상품", price: -1000 });

    expect(res.status).toBe(400);
    expect(prisma.product.create).not.toHaveBeenCalled();
  });
});
```

### 실행 결과

```bash
npm test
```

```text
 RUN  v3.1.2  c:/app/node-express-api

 ✓ src/services/pricing.test.ts (4 tests) 6ms
 ✓ tests/api/products.test.ts (3 tests) 38ms

 Test Files  2 passed (2)
      Tests  7 passed (7)
   Start at  21:30:11
   Duration  412ms
```

---

## 15.5 Testcontainers로 실제 PostgreSQL 통합 테스트하기

모킹은 빠르지만 SQL 제약 조건(`UNIQUE`, `FOREIGN KEY`), 트랜잭션 롤백, Prisma 쿼리 오타는 잡아내지 못합니다. **Testcontainers**를 사용하면 테스트 실행 중에 일회용 PostgreSQL 17 컨테이너를 띄워 실제 운영과 동일한 환경에서 검증할 수 있습니다.

### 설치

```bash
npm install -D testcontainers @testcontainers/postgresql
```

### DB 통합 테스트 작성

```typescript
// tests/integration/orders.db.test.ts
import { execSync } from "node:child_process";
import { PostgreSqlContainer, type StartedPostgreSqlContainer } from "@testcontainers/postgresql";
import { PrismaClient } from "@prisma/client";
import { describe, it, expect, beforeAll, afterAll, beforeEach } from "vitest";

describe("Orders Repository (PostgreSQL)", () => {
  let container: StartedPostgreSqlContainer;
  let prisma: PrismaClient;

  beforeAll(async () => {
    container = await new PostgreSqlContainer("postgres:17-alpine").start();
    const databaseUrl = container.getConnectionUri();

    // 일회용 DB에 Prisma 마이그레이션 적용
    execSync("npx prisma migrate deploy", {
      env: { ...process.env, DATABASE_URL: databaseUrl },
      stdio: "pipe",
    });

    prisma = new PrismaClient({ datasources: { db: { url: databaseUrl } } });
    await prisma.$connect();
  }, 60_000);

  afterAll(async () => {
    await prisma?.$disconnect();
    await container?.stop();
  });

  beforeEach(async () => {
    // 각 테스트 간 데이터 격리
    await prisma.$executeRawUnsafe('TRUNCATE TABLE "Order", "Product" RESTART IDENTITY CASCADE;');
  });

  it("동일한 SKU 상품은 중복 생성할 수 없다 (UNIQUE 제약)", async () => {
    await prisma.product.create({
      data: { sku: "KB-001", name: "키보드", price: 99_000, stock: 10 },
    });

    await expect(
      prisma.product.create({
        data: { sku: "KB-001", name: "중복 키보드", price: 89_000, stock: 5 },
      }),
    ).rejects.toThrow();
  });
});
```

> **팁**: Testcontainers는 Docker 데몬이 필요합니다. CI(GitHub Actions Ubuntu 러너)에서는 Docker가 기본 제공되므로 단위 테스트와 통합 테스트를 분리(`test:unit`, `test:integration`)해 운영하면 개발 속도와 신뢰도를 모두 챙길 수 있습니다.

---

## 15.6 자주 하는 실수와 모범 사례

| 실수 | 문제점 | 해결책 |
| --- | --- | --- |
| 테스트 간 공유 DB 데이터 미정리 | 테스트 실행 순서에 따라 통과/실패가 바뀜 | `beforeEach`에서 `TRUNCATE` 또는 트랜잭션 롤백으로 격리 |
| `vi.useFakeTimers()` 후 복구 누락 | 이후 테스트의 타임아웃이 멈춤 | `afterEach`에 `vi.useRealTimers()` 호출 |
| 내부 구현(프라이빗 함수 호출 횟수)에 과도하게 의존 | 리팩터링만 해도 테스트가 전부 깨짐 | 입력 → 출력 / HTTP 상태와 응답 본문 등 **동작(Behavior)** 중심 검증 |
| `server.ts`를 import해서 `app.listen()` 실행 | 병렬 테스트 시 `EADDRINUSE` 포트 충돌 | `createApp()`을 분리해 Supertest에 직접 전달 |

---

## 요약

- 테스트하기 좋은 Express 구조의 출발점은 **`createApp()`(`app.ts`)과 `listen()`(`server.ts`)의 분리**입니다.
- **Vitest**는 ESM/TypeScript를 네이티브 수준으로 빠르게 실행하며, `clearMocks`/`restoreMocks` 옵션으로 테스트 간 간섭을 줄입니다.
- **Supertest**는 실제 포트 바인딩 없이 라우터·미들웨어·Zod 검증·상태 코드를 안정적으로 검증합니다.
- **Testcontainers**로 일회용 PostgreSQL 컨테이너를 띄우면 모킹이 놓치는 SQL 제약 조건과 트랜잭션 버그까지 CI에서 확실히 잡아낼 수 있습니다.

## 연습문제

1. **인증 미들웨어 API 테스트**: 유효한 JWT가 없을 때 `401`, 일반 사용자 토큰으로 관리자 전용 엔드포인트 호출 시 `403`, 관리자 토큰이면 `200`을 반환하는 Supertest 테스트 스위트를 작성하세요.
2. **시간 의존 로직 테스트**: `vi.useFakeTimers()`와 `vi.setSystemTime()`을 사용해 "만료 1분 전 쿠폰은 사용 가능, 만료 직후 쿠폰은 거절"하는 단위 테스트를 작성하세요.
3. **트랜잭션 롤백 통합 테스트**: Testcontainers 기반 PostgreSQL에서 재고가 부족한 주문 요청이 발생했을 때, 주문 레코드가 남지 않고 상품 재고도 차감되지 않음을 검증하는 통합 테스트를 작성하세요.

---

[◀ 이전: 14장. 실시간 통신: WebSocket과 SSE](ch14-실시간통신_WebSocket과SSE.md) | [📖 목차](00-목차.md) | [다음: 16장. 로깅과 관측 가능성 ▶](ch16-로깅과관측가능성.md)
