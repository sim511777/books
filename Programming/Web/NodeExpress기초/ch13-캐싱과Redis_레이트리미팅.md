# 13장. 캐싱과 Redis, 레이트 리미팅

[◀ 이전: 12장. 파일 업로드와 스트림](ch12-파일업로드와스트림.md) | [📖 목차](00-목차.md) | [다음: 14장. 실시간 통신: WebSocket과 SSE ▶](ch14-실시간통신_WebSocket과SSE.md)

---

데이터베이스 인덱스와 쿼리 튜닝을 마쳐도, 동일한 인기 상품 상세 페이지나 설정 데이터가 초당 수천 번 조회되면 결국 DB가 병목이 됩니다. 또한 악의적인 봇이나 실수로 작성된 무한 루프 클라이언트가 API를 폭격하면 정상 사용자까지 장애를 겪게 됩니다.

이 장에서는 `ioredis`로 Redis에 연결하는 실무 패턴, **Cache-Aside** 전략과 캐시 무효화, 그리고 캐시 스탬피드(Cache Stampede)를 완화하는 기법을 다룹니다. 이어서 `express-rate-limit`과 `rate-limit-redis`를 결합해 다중 인스턴스 환경에서도 정확하게 동작하는 분산 레이트 리미팅을 구현합니다.

---

## 13.1 Redis 연결 설정 (ioredis)

Node.js에서 가장 널리 쓰이고 TypeScript 지원이 뛰어난 Redis 클라이언트는 `ioredis`입니다.

### 설치

```bash
npm install ioredis express-rate-limit rate-limit-redis
```

로컬에서 Redis 7을 간단히 실행하려면 Docker를 사용합니다.

```bash
docker run -d --name local-redis -p 6379:6379 redis:7-alpine
```

### 재사용 가능한 Redis 싱글턴 클라이언트

연결이 끊겼을 때 무한 대기로 요청이 쌓이지 않도록 `maxRetriesPerRequest`와 `retryStrategy`를 명확하게 설정합니다.

```typescript
// src/lib/redis.ts
import { Redis } from "ioredis";

export const redis = new Redis(process.env.REDIS_URL ?? "redis://127.0.0.1:6379", {
  maxRetriesPerRequest: 3,
  enableReadyCheck: true,
  lazyConnect: true,
  retryStrategy(times) {
    if (times > 10) {
      // 더 이상 자동 재연결하지 않고 에러를 발생시킴
      return null;
    }
    // 지수 백오프 (최대 2초)
    return Math.min(times * 100, 2000);
  },
});

redis.on("connect", () => {
  console.info("[redis] connected");
});

redis.on("error", (err) => {
  console.error("[redis] error:", err.message);
});

export async function connectRedis(): Promise<void> {
  if (redis.status === "wait") {
    await redis.connect();
  }
}

export async function disconnectRedis(): Promise<void> {
  await redis.quit();
}
```

> **주의**: Redis 명령을 호출하기 전에 서버 종료(Graceful Shutdown) 시 `redis.quit()`을 호출해 진행 중인 명령을 안전하게 마무리하세요.

---

## 13.2 Cache-Aside 패턴 구현

가장 보편적인 애플리케이션 캐싱 전략은 **Cache-Aside (Lazy Loading)** 입니다.

```mermaid
flowchart TD
    Req["클라이언트 요청"] --> Check{"Redis 캐시 조회"}
    Check -- "HIT" --> Return["캐시 데이터 즉시 반환"]
    Check -- "MISS" --> DB["PostgreSQL 조회"]
    DB --> Set["Redis에 TTL과 함께 저장"]
    Set --> Return2["DB 데이터 반환"]
```

### 제네릭 캐시 헬퍼 작성

캐시 장애가 전체 API 장애로 번지지 않도록(Fail-Open), Redis 읽기/쓰기 실패는 경고 로그만 남기고 DB 조회로 폴백하는 것이 실무에서 안전한 선택인 경우가 많습니다. 또한 **TTL 지터(Jitter)** 를 추가하면 여러 키가 동시에 만료되어 DB에 몰리는 현상(Thundering Herd)을 줄일 수 있습니다.

```typescript
// src/services/cache.service.ts
import { redis } from "../lib/redis.js";

function withJitter(baseTtlSeconds: number, jitterRatio = 0.1): number {
  const delta = Math.floor(baseTtlSeconds * jitterRatio);
  const randomOffset = Math.floor(Math.random() * (delta * 2 + 1)) - delta;
  return Math.max(1, baseTtlSeconds + randomOffset);
}

export async function getOrSetCache<T>(
  key: string,
  ttlSeconds: number,
  fetcher: () => Promise<T>,
): Promise<{ data: T; cache: "HIT" | "MISS" | "BYPASS" }> {
  try {
    const cached = await redis.get(key);
    if (cached !== null) {
      return { data: JSON.parse(cached) as T, cache: "HIT" };
    }
  } catch (err) {
    console.warn(`[cache] read failed for key=${key}:`, (err as Error).message);
    const data = await fetcher();
    return { data, cache: "BYPASS" };
  }

  const freshData = await fetcher();

  try {
    await redis.set(key, JSON.stringify(freshData), "EX", withJitter(ttlSeconds));
  } catch (err) {
    console.warn(`[cache] write failed for key=${key}:`, (err as Error).message);
  }

  return { data: freshData, cache: "MISS" };
}

export async function invalidateCache(key: string): Promise<void> {
  try {
    await redis.del(key);
  } catch (err) {
    console.warn(`[cache] delete failed for key=${key}:`, (err as Error).message);
  }
}
```

### 라우터에서 활용하기

```typescript
// src/routes/products.routes.ts
import { Router } from "express";
import { getOrSetCache, invalidateCache } from "../services/cache.service.js";
import { prisma } from "../lib/prisma.js";

const router = Router();

const productCacheKey = (id: string) => `products:detail:${id}`;

router.get("/products/:id", async (req, res) => {
  const id = String(req.params.id);

  const { data: product, cache } = await getOrSetCache(
    productCacheKey(id),
    300, // 기본 5분 (+-10% 지터)
    () => prisma.product.findUnique({ where: { id } }),
  );

  res.setHeader("X-Cache", cache);

  if (!product) {
    res.status(404).json({ message: "상품을 찾을 수 없습니다." });
    return;
  }

  res.json(product);
});

router.patch("/products/:id", async (req, res) => {
  const id = String(req.params.id);
  const updated = await prisma.product.update({
    where: { id },
    data: { price: req.body.price, name: req.body.name },
  });

  // 데이터 변경 직후 관련 캐시 무효화
  await invalidateCache(productCacheKey(id));
  res.json(updated);
});

export default router;
```

응답 헤더 `X-Cache`로 적중 여부를 손쉽게 확인할 수 있습니다.

```bash
curl -i http://localhost:3000/api/products/prod_01
# 첫 번째 요청: X-Cache: MISS
# 두 번째 요청: X-Cache: HIT
```

---

## 13.3 자주 마주치는 캐시 함정과 대응 전략

캐싱은 도입보다 **무효화와 장애 대응**이 훨씬 어렵습니다.

| 문제 | 설명 | 실무 해결책 |
| --- | --- | --- |
| **캐시 스탬피드 (Stampede)** | 인기 키가 만료된 순간 수백 요청이 동시에 DB를 조회 | Redis `SET key 1 NX PX 3000` 기반 짧은 뮤텍스 락 또는 Probabilistic Early Expiration |
| **캐시 관통 (Penetration)** | 존재하지 않는 ID를 반복 요청해 항상 캐시 MISS 발생 | `null` 결과도 짧은 TTL(예: 30~60초)로 캐싱하거나 Bloom Filter 활용 |
| **캐시 눈사태 (Avalanche)** | 대량의 키가 같은 시각에 만료되어 DB 부하 급증 | TTL에 랜덤 지터(`±10~20%`) 추가 |
| **Stale Data (오래된 데이터)** | DB 수정 후 캐시를 지우지 않아 구버전 응답 | 쓰기(UPDATE/DELETE) 시 `del` 호출 + 안전한 최대 TTL 병행 |
| **`KEYS *` 명령 사용** | 싱글 스레드 Redis를 블로킹해 전체 서비스 정지 | 운영에서는 절대 `KEYS` 금지, `SCAN` 또는 태그/버전 접두사 사용 |

### 네이밍 컨벤션과 버전 접두사

캐시 키는 `도메인:리소스:식별자:버전` 규칙으로 일관되게 관리하세요. 스키마가 바뀔 때 `v1`을 `v2`로 올리기만 하면 전체 캐시를 안전하게 교체할 수 있습니다.

```text
product:detail:prod_01:v1
user:profile:usr_92:v2
search:products:q=keyboard&page=1:v1
```

---

## 13.4 분산 레이트 리미팅 (Rate Limiting)

Express 메모리에만 카운터를 저장하는 기본 `express-rate-limit`은 서버가 3대로 늘어나면 제한이 3배로 느슨해지고, 컨테이너가 재시작될 때마다 카운터가 초기화됩니다. 프로덕션에서는 반드시 **Redis Store**를 연결해야 합니다.

### 전역 / 엔드포인트별 레이트 리미터 구성

```typescript
// src/middlewares/rate-limit.ts
import rateLimit, { ipKeyGenerator } from "express-rate-limit";
import { RedisStore, type RedisReply } from "rate-limit-redis";
import { redis } from "../lib/redis.js";

function createRedisStore(prefix: string) {
  return new RedisStore({
    prefix: `rl:${prefix}:`,
    sendCommand: (...args: string[]) =>
      redis.call(...(args as [string, ...string[]])) as Promise<RedisReply>,
  });
}

// 일반 API: IP당 1분에 100회
export const apiRateLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8", // RateLimit, RateLimit-Policy 표준 헤더
  legacyHeaders: false,
  store: createRedisStore("api"),
  keyGenerator: (req) => ipKeyGenerator(req.ip ?? "127.0.0.1"),
  message: {
    status: 429,
    code: "TOO_MANY_REQUESTS",
    message: "요청이 너무 많습니다. 잠시 후 다시 시도하세요.",
  },
});

// 로그인/비밀번호 재설정 등 민감 엔드포인트: IP당 15분에 10회
export const authRateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  store: createRedisStore("auth"),
  keyGenerator: (req) => {
    const ip = ipKeyGenerator(req.ip ?? "127.0.0.1");
    const email = typeof req.body?.email === "string" ? req.body.email.toLowerCase() : "unknown";
    return `${ip}:${email}`;
  },
  message: {
    status: 429,
    code: "AUTH_RATE_LIMITED",
    message: "로그인 시도가 너무 많습니다. 15분 후 다시 시도하세요.",
  },
});
```

> **중요**: Nginx, Cloudflare, AWS ALB 같은 리버스 프록시 뒤에서 Express를 실행한다면 반드시 `app.set("trust proxy", 1)`을 설정하세요. 그렇지 않으면 모든 사용자의 `req.ip`가 프록시 IP 하나로 인식되어, 한 사용자가 제한에 걸릴 때 **전체 사용자가 차단**됩니다.

### 앱에 적용하기

```typescript
// src/app.ts (일부)
import express from "express";
import { apiRateLimiter, authRateLimiter } from "./middlewares/rate-limit.js";

const app = express();
app.set("trust proxy", 1);
app.use(express.json());

// 헬스체크는 레이트 리미팅 제외
app.get("/health", (_req, res) => {
  res.json({ status: "ok" });
});

app.use("/api", apiRateLimiter);
app.use("/api/auth/login", authRateLimiter);
```

### 초과 시 응답 예시

```text
HTTP/1.1 429 Too Many Requests
RateLimit-Policy: 10;w=900
RateLimit: limit=10, remaining=0, reset=842
Content-Type: application/json; charset=utf-8

{
  "status": 429,
  "code": "AUTH_RATE_LIMITED",
  "message": "로그인 시도가 너무 많습니다. 15분 후 다시 시도하세요."
}
```

### Redis 장애 시 주의사항

`rate-limit-redis`는 기본적으로 Redis 연결이 실패하면 에러를 던집니다. 로그인 같은 보안 엔드포인트는 보수적으로 Fail-Closed(차단 또는 제한)를 고려하되, 일반 조회 API는 `passOnStoreError: true` 옵션을 통해 Redis 일시 장애 시에도 서비스가 멈추지 않도록 조정할 수 있습니다.

---

## 13.5 자주 하는 실수와 모범 사례

- **캐시 직렬화 주의**: `JSON.stringify`는 `Date`를 문자열로, `BigInt`는 에러로, `Map`/`Set`은 `{}`로 변환합니다. 캐싱할 DTO는 항상 순수 JSON 호환 객체로 변환하세요.
- **메모리 상한 설정**: Redis 설정에 `maxmemory`와 `maxmemory-policy allkeys-lru`를 지정해 캐시 때문에 OOM이 발생하지 않게 합니다.
- **세션/락과 캐시 분리**: 캐시와 레이트 리미팅·세션을 같은 Redis 인스턴스에 두면 LRU 정책이 세션 키를 삭제할 수 있습니다. 규모가 커지면 논리 DB나 별도 인스턴스로 분리하세요.
- **응답 헤더 표준화**: `draft-8` 표준 `RateLimit` 헤더를 노출하면 프런트엔드나 파트너 클라이언트가 재시도 시점을 스스로 계산할 수 있습니다.

---

## 요약

- `ioredis`는 싱글턴 클라이언트로 구성하고 `maxRetriesPerRequest`, 지수 백오프, Graceful Shutdown(`quit()`)을 설정합니다.
- Cache-Aside 패턴은 TTL 지터, 키 버전 접두사, 쓰기 직후 무효화, 그리고 Redis 장애 시 DB 폴백을 함께 고려해 구현합니다.
- `KEYS *`는 운영 환경에서 절대 사용하지 않으며, 캐시 스탬피드·관통·눈사태에 대한 방어 전략을 숙지합니다.
- 다중 인스턴스 환경의 레이트 리미팅은 `express-rate-limit` + `rate-limit-redis` 조합과 정확한 `trust proxy` 설정으로 구현합니다.

## 연습문제

1. **캐시 무효화 확장**: `GET /api/products?page=1&category=book` 목록 API를 캐싱할 때, 상품 1개가 수정되면 관련된 모든 목록 캐시를 `KEYS` 없이 무효화할 수 있는 버전 번호(`products:list:version`) 패턴을 구현해 보세요.
2. **캐시 스탬피드 방지**: `redis.set(lockKey, "1", "NX", "PX", 3000)`을 이용해 만료 시 단 하나의 요청만 DB를 조회하고 나머지 요청은 잠시 대기 후 캐시를 읽는 `getOrSetWithLock` 함수를 작성하세요.
3. **사용자 ID 기반 레이트 리미팅**: 인증된 요청은 `req.user.id`를 키로 분당 300회, 비인증 요청은 IP를 키로 분당 60회를 허용하는 커스텀 `keyGenerator`와 `limit` 함수를 작성하세요.

---

[◀ 이전: 12장. 파일 업로드와 스트림](ch12-파일업로드와스트림.md) | [📖 목차](00-목차.md) | [다음: 14장. 실시간 통신: WebSocket과 SSE ▶](ch14-실시간통신_WebSocket과SSE.md)
