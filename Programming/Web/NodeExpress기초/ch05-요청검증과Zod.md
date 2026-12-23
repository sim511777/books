# 5장. 요청 검증과 Zod

[◀ 이전: 4장. 미들웨어 아키텍처](ch04-미들웨어아키텍처.md) | [📖 목차](00-목차.md) | [다음: 6장. 에러 처리와 RFC 9457 ▶](ch06-에러처리와RFC9457.md)

---

TypeScript의 타입 검사는 **컴파일 시점**에만 존재합니다. 빌드가 끝나고 Node.js 런타임이 실행되는 순간, 외부 클라이언트가 보내는 `req.body`, `req.query`, `req.params`, `req.headers`는 모두 신뢰할 수 없는 `unknown` 데이터입니다. 예를 들어 TypeScript로 `req.body as CreateUserDto`라고 단언(assertion)하더라도, 클라이언트가 `age`에 문자열 `"스물다섯"`을 보내면 코드는 그대로 통과해 런타임 버그나 DB 오류로 이어집니다.

이 장에서는 **Zod**를 활용해 런타임 검증과 TypeScript 정적 타입 추론을 단일 진실 공급원(Single Source of Truth)으로 통합하는 방법을 익히고, Express 5의 중요한 변경 사항(`req.query` 읽기 전용 속성)까지 안전하게 다루는 검증 미들웨어를 구축합니다.

---

## 5.1 왜 Zod인가

Node.js 생태계에는 Joi, Yup, class-validator, AJV, Zod 등 다양한 검증 라이브러리가 있습니다. 그중 TypeScript + Express 조합에서 Zod가 사실상 표준으로 자리 잡은 이유는 다음과 같습니다.

| 특징 | Zod | class-validator | Joi |
| --- | --- | --- | --- |
| **타입 추론** | `z.infer<typeof schema>`로 자동 추론 | 클래스·데코레이터 중복 작성 | 별도 TS 타입 필요 |
| **의존성** | 제로 디펜던시(Zero dependency) | `reflect-metadata` 필요 | 소수 의존성 |
| **데이터 변환(Coercion)** | `.coerce`, `.transform()` 내장 | `class-transformer` 추가 필요 | 기본 형변환 제공 |
| **번들/학습 비용** | 매우 낮음(함수형 체이닝) | 중간(OOP/데코레이터) | 낮음 |

### 설치

```bash
npm install zod
```

---

## 5.2 핵심 스키마 작성법

Zod의 핵심 원칙은 **"파싱은 곧 검증이며, 동시에 타입을 좁힌다(Parse, don't validate)"**입니다.

```ts
// src/schemas/user.schema.ts
import { z } from 'zod';

export const createUserSchema = z.object({
  email: z.string().trim().email('유효한 이메일 형식이 아닙니다.').max(254),
  password: z
    .string()
    .min(8, '비밀번호는 최소 8자 이상이어야 합니다.')
    .max(72, '비밀번호는 72자를 초과할 수 없습니다.')
    .regex(/[A-Z]/, '대문자를 1자 이상 포함해야 합니다.')
    .regex(/[0-9]/, '숫자를 1자 이상 포함해야 합니다.'),
  name: z.string().trim().min(1, '이름을 입력해 주세요.').max(50),
  role: z.enum(['user', 'seller']).default('user'),
  marketingAgreed: z.boolean().default(false),
});

// 스키마에서 정적 타입을 자동 추출 (중복 정의 금지)
export type CreateUserInput = z.infer<typeof createUserSchema>;
```

### 쿼리 파라미터와 `z.coerce`

URL 쿼리 스트링(`?page=2&limit=20&sort=createdAt`)과 경로 파라미터(`/orders/42`)는 HTTP 규격상 **항상 문자열**로 들어옵니다. 이때 `z.coerce`를 사용하면 문자열을 안전하게 숫자나 불리언으로 변환한 뒤 범위까지 검증할 수 있습니다.

```ts
// src/schemas/pagination.schema.ts
import { z } from 'zod';

export const listProductsQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  category: z.string().trim().min(1).optional(),
  sort: z.enum(['newest', 'price_asc', 'price_desc']).default('newest'),
  inStockOnly: z
    .enum(['true', 'false'])
    .transform((v) => v === 'true')
    .optional(),
});

export type ListProductsQuery = z.infer<typeof listProductsQuerySchema>;
```

> [!CAUTION]
> `z.coerce.boolean()`은 실무에서 조심해야 합니다. JavaScript의 `Boolean('false')`는 `true`를 반환하기 때문에 `?inStockOnly=false`가 `true`로 변환되는 버그가 생깁니다. 위 예제처럼 `z.enum(['true', 'false']).transform((v) => v === 'true')`로 명시적으로 파싱하는 것이 안전합니다.

### 교차 필드 검증 (`superRefine` / `refine`)

비밀번호 확인 일치, 시작일 ≤ 종료일처럼 여러 필드를 함께 비교해야 할 때는 `refine`이나 `superRefine`을 사용합니다.

```ts
export const dateRangeSchema = z
  .object({
    from: z.coerce.date(),
    to: z.coerce.date(),
  })
  .superRefine((data, ctx) => {
    if (data.from > data.to) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        path: ['to'],
        message: '종료일은 시작일보다 빠를 수 없습니다.',
      });
    }
  });
```

---

## 5.3 Express 5의 주의점: `req.query`는 읽기 전용(Getter)

Express 4에서는 검증 미들웨어에서 흔히 다음과 같이 파싱 결과를 덮어썼습니다.

```ts
// Express 4에서는 동작했지만, Express 5에서는 TypeError 발생!
req.query = parsed.data; // TypeError: Cannot set property query of #<IncomingMessage> which has only a getter
```

**Express 5**에서는 `req.query`가 프로토타입의 **getter**로 변경되어 직접 대입(`req.query = ...`)하면 런타임에 `TypeError`가 발생합니다. 이를 깔끔하게 해결하는 가장 권장되는 패턴은 **`res.locals.validated`** (또는 `req.validated`)에 검증 완료된 데이터를 저장하는 것입니다.

```ts
// src/middlewares/validate.ts
import type { RequestHandler } from 'express';
import { z, type ZodTypeAny } from 'zod';

export interface RequestSchemas {
  body?: ZodTypeAny;
  query?: ZodTypeAny;
  params?: ZodTypeAny;
}

export interface ValidatedData<
  TBody = unknown,
  TQuery = unknown,
  TParams = unknown,
> {
  body: TBody;
  query: TQuery;
  params: TParams;
}

export function validateRequest<T extends RequestSchemas>(
  schemas: T,
): RequestHandler {
  const combined = z.object({
    body: schemas.body ?? z.unknown(),
    query: schemas.query ?? z.unknown(),
    params: schemas.params ?? z.unknown(),
  });

  return (req, res, next) => {
    const result = combined.safeParse({
      body: req.body,
      query: req.query,
      params: req.params,
    });

    if (!result.success) {
      const fieldErrors = result.error.issues.map((issue) => ({
        field: issue.path.join('.'),
        code: issue.code,
        message: issue.message,
      }));

      res.status(400).json({
        type: 'https://api.example.com/problems/validation-error',
        title: '요청 값 검증에 실패했습니다.',
        status: 400,
        detail: '입력 필드 형식을 확인한 뒤 다시 시도해 주세요.',
        errors: fieldErrors,
      });
      return;
    }

    res.locals.validated = result.data;
    next();
  };
}
```

> [!TIP]
> 6장에서는 위처럼 미들웨어에서 직접 `res.status(400).json(...)`을 호출하는 대신, `ValidationError`를 던져 **RFC 9457 전역 에러 처리 미들웨어**에서 일관되게 응답하는 구조로 리팩터링합니다.

### 라우터에서 안전하게 사용하기

`express.d.ts`에 `res.locals` 타입을 가볍게 보강하거나, 헬퍼 함수로 타입을 좁혀 사용하면 핸들러 코드가 매우 깔끔해집니다.

```ts
// src/routes/products.ts
import { Router } from 'express';
import { z } from 'zod';
import { validateRequest } from '../middlewares/validate.js';
import {
  listProductsQuerySchema,
  type ListProductsQuery,
} from '../schemas/pagination.schema.js';

export const productsRouter = Router();

const productIdParamsSchema = z.object({
  id: z.string().uuid('올바른 상품 UUID 형식이 아닙니다.'),
});

productsRouter.get(
  '/',
  validateRequest({ query: listProductsQuerySchema }),
  (_req, res) => {
    const { query } = res.locals.validated as { query: ListProductsQuery };

    res.json({
      items: [],
      meta: {
        page: query.page,
        limit: query.limit,
        sort: query.sort,
        inStockOnly: query.inStockOnly ?? false,
      },
    });
  },
);

productsRouter.get(
  '/:id',
  validateRequest({ params: productIdParamsSchema }),
  (_req, res) => {
    const { params } = res.locals.validated as {
      params: z.infer<typeof productIdParamsSchema>;
    };

    res.json({ id: params.id, name: '샘플 상품' });
  },
);
```

### 실제 요청과 실패 응답 예시

잘못된 쿼리 파라미터로 요청해 봅니다.

```bash
curl "http://localhost:3000/api/v1/products?page=0&limit=500&inStockOnly=yes"
```

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "요청 값 검증에 실패했습니다.",
  "status": 400,
  "detail": "입력 필드 형식을 확인한 뒤 다시 시도해 주세요.",
  "errors": [
    {
      "field": "query.page",
      "code": "too_small",
      "message": "Number must be greater than or equal to 1"
    },
    {
      "field": "query.limit",
      "code": "too_big",
      "message": "Number must be less than or equal to 100"
    },
    {
      "field": "query.inStockOnly",
      "code": "invalid_enum_value",
      "message": "Invalid enum value. Expected 'true' | 'false', received 'yes'"
    }
  ]
}
```

---

## 5.4 알 수 없는 필드 처리(Mass Assignment 방지)

Zod의 `z.object()`는 기본적으로 **스키마에 정의되지 않은 초과 필드를 제거(strip)**합니다. 이는 사용자가 요청 본문에 `"role": "admin"`이나 `"isVerified": true`를 몰래 끼워 보내는 **Mass Assignment(대량 할당) 취약점**을 자동으로 방어하는 효과가 있습니다.

| 메서드 | 동작 | 권장 사용처 |
| --- | --- | --- |
| `z.object({...})` (기본, strip) | 정의되지 않은 필드를 조용히 제거 | 대부분의 `POST`/`PATCH` API |
| `.strict()` | 정의되지 않은 필드가 오면 즉시 400 에러 | 엄격한 내부/파트너 API |
| `.passthrough()` | 정의되지 않은 필드를 그대로 유지 | 웹훅 페이로드 등 확장 가능 포맷 |

---

## 5.5 스키마 재사용: `pick`, `omit`, `partial`, `extend`

CRUD API에서는 생성(Create), 수정(Update), 응답(Response) 스키마가 대부분 비슷한 필드를 공유합니다. 매번 복사·붙여넣기하지 말고 Zod의 조합 메서드를 활용하세요.

```ts
// src/schemas/product.schema.ts
import { z } from 'zod';

export const productSchema = z.object({
  id: z.string().uuid(),
  name: z.string().trim().min(1).max(120),
  price: z.number().int().nonnegative(),
  stock: z.number().int().nonnegative(),
  description: z.string().max(2000).optional(),
  createdAt: z.date(),
});

// 생성 시 id, createdAt 제외
export const createProductSchema = productSchema.omit({
  id: true,
  createdAt: true,
});

// 수정 시 모든 필드를 선택적으로 허용하되 최소 1개 이상 필수
export const updateProductSchema = createProductSchema
  .partial()
  .refine((data) => Object.keys(data).length > 0, {
    message: '수정할 필드를 최소 1개 이상 입력해 주세요.',
  });
```

---

## 5.6 환경 변수 검증에도 Zod 활용

요청 데이터뿐 아니라 `process.env` 역시 런타임에 들어오는 신뢰할 수 없는 문자열 집합입니다. 서버가 뜨는 시점(Fail-Fast)에 환경 변수를 검증하면, 운영 중 뒤늦게 `undefined`로 장애가 나는 사고를 막을 수 있습니다.

```ts
// src/config/env.ts
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET은 최소 32자 이상이어야 합니다.'),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});

const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error('❌ 환경 변수 설정이 올바르지 않습니다:', parsed.error.flatten().fieldErrors);
  process.exit(1);
}

export const env = parsed.data;
```

---

## 요약

- TypeScript 타입은 컴파일 시점에만 유효하므로, HTTP 입력(`body`, `query`, `params`)은 반드시 런타임에 검증해야 합니다.
- Zod 스키마 하나에서 런타임 검증과 `z.infer<typeof schema>` 정적 타입을 동시에 추출하세요.
- **Express 5**에서 `req.query`는 읽기 전용 getter이므로 직접 덮어쓰지 말고 `res.locals.validated`에 파싱 결과를 저장하세요.
- `z.coerce.boolean()` 대신 `z.enum(['true', 'false']).transform(...)`을 사용하고, `z.object()`의 기본 strip 동작으로 Mass Assignment 공격을 예방하세요.
- `src/config/env.ts`에서 서버 기동 시 환경 변수를 Zod로 검증해 설정 오류를 즉시 발견(Fail-Fast)하세요.

---

## 연습문제

1. **회원가입 스키마 작성**: `email`, `password`, `passwordConfirm`, `nickname`을 검증하고 `password === passwordConfirm`이 아니면 `passwordConfirm` 경로에 커스텀 에러를 추가하는 `signupSchema`를 작성하세요.
2. **PATCH 업데이트 검증**: `updateProductSchema`를 사용해 모든 필드가 비어 있는 `{}` 요청을 보냈을 때 `400` 응답이 반환되는지 확인하세요.
3. **판별 유니온(Discriminated Union)**: 결제 수단(`card`일 때는 `cardToken`, `bank_transfer`일 때는 `bankCode`와 `accountNumber`)을 `z.discriminatedUnion('method', [...])`으로 모델링해 보세요.
4. **환경 변수 검증 확장**: `CORS_ORIGINS`를 쉼표로 구분된 문자열(`"http://localhost:5173,https://app.example.com"`)로 받아 `.transform()`으로 `string[]` 배열로 파싱하는 스키마를 `env.ts`에 추가해 보세요.

---

[◀ 이전: 4장. 미들웨어 아키텍처](ch04-미들웨어아키텍처.md) | [📖 목차](00-목차.md) | [다음: 6장. 에러 처리와 RFC 9457 ▶](ch06-에러처리와RFC9457.md)
