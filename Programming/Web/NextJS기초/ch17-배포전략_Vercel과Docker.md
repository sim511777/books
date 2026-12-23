# 17장. 배포 전략: Vercel과 Docker

[◀ 이전: 16장. 테스트 전략: Playwright와 Vitest](ch16-테스트전략_Playwright와Vitest.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 풀스택 블로그 ▶](ch18-실전프로젝트_풀스택블로그.md)

---

Next.js 15 애플리케이션은 **Vercel** 같은 서버리스/에지 매니지드 플랫폼에 배포할 수도 있고, **Docker** 컨테이너로 패키징해 AWS ECS, Google Cloud Run, Fly.io, Kubernetes, 사내 온프레미스 서버 등 원하는 인프라 어디에나 배포할 수 있습니다.

이 장에서는 두 배포 방식의 아키텍처 차이를 비교하고, 프로덕션 환경에서 반드시 챙겨야 할 `output: 'standalone'` 멀티 스테이지 Dockerfile, 다중 인스턴스 환경을 위한 커스텀 Cache Handler, 그리고 빌드 타임/런타임 환경 변수 관리 전략을 다룹니다.

---

## 17.1 Vercel vs 자체 호스팅(Docker) 비교

| 항목 | Vercel | Docker 자체 호스팅 |
| :--- | :--- | :--- |
| 인프라 설정 | 제로 컨피그(Git Push로 자동 배포) | Dockerfile, 리버스 프록시, TLS, 스케일링 직접 구성 |
| 프리뷰 환경 | PR별 고유 URL 자동 생성 | CI/CD에서 별도 구축 필요 |
| 캐시 공유 (ISR / Data Cache) | 분산 캐시·Tag 무효화 기본 내장 | 기본은 로컬 파일시스템 → 다중 파드 시 Redis 등 커스텀 Cache Handler 필요 |
| 이미지 최적화 | 자동 CDN 변환 | `sharp` 패키지 설치 + 컨테이너 리소스 고려 |
| 비용 예측성 / 규제 대응 | 트래픽 급증 시 종량제 과금 | 고정 인프라 비용, VPC/온프레미스 데이터 주권 보장 |

```mermaid
flowchart LR
    subgraph Vercel["Vercel 배포"]
        V1["Edge Network / CDN"] --> V2["Serverless / Edge Functions"]
        V2 --> V3["분산 Data Cache & ISR"]
    end

    subgraph SelfHosted["Docker 자체 호스팅"]
        D1["Nginx / Cloud LB (TLS)"] --> D2["Next.js Standalone Pod 1"]
        D1 --> D3["Next.js Standalone Pod 2"]
        D2 --> D4[("Redis (공유 Cache Handler)")]
        D3 --> D4
        D2 --> D5[("PostgreSQL")]
        D3 --> D5
    end
```

---

## 17.2 Vercel 배포 실전

Vercel은 Next.js를 만든 팀이 직접 운영하는 플랫폼으로, App Router의 스트리밍, PPR, Server Actions, Middleware, `next/image`, `revalidateTag`가 별도 어댑터 없이 동작합니다.

### CLI 기반 배포 및 환경 변수 관리

```bash
# Vercel CLI 설치 및 로그인
npm install -g vercel
vercel login

# 프로젝트 연결
vercel link

# 환경 변수 등록 (production / preview / development)
vercel env add DATABASE_URL production
vercel env add SESSION_SECRET production

# 로컬 환경으로 변수 내려받기 (.env.local)
vercel env pull .env.local

# 프리뷰 배포 / 프로덕션 배포
vercel
vercel --prod
```

### `vercel.json` 설정 예시

리전 고정(DB와 가장 가까운 서울 리전 `icn1` 권장)과 Cron Jobs, 보안 헤더를 선언적으로 관리할 수 있습니다.

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "regions": ["icn1"],
  "crons": [
    {
      "path": "/api/cron/cleanup-drafts",
      "schedule": "0 3 * * *"
    }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }
      ]
    }
  ]
}
```

> **Tip**: 데이터베이스가 AWS 서울(`ap-northeast-2`)에 있다면 Vercel 함수 리전도 `icn1`으로 맞추어야 SSR/Server Action의 왕복 지연(RTT)을 수십 ms 이상 줄일 수 있습니다.

---

## 17.3 `output: 'standalone'`과 멀티 스테이지 Dockerfile

일반적으로 `node_modules`를 통째로 컨테이너에 복사하면 이미지 크기가 1GB를 훌쩍 넘깁니다. Next.js의 `output: 'standalone'` 옵션을 활성화하면 빌드 시 `@vercel/nft`(Node File Trace)가 실행에 실제로 필요한 파일만 추적해 `.next/standalone/` 폴더에 최소화하여 모아줍니다.

### 1단계: `next.config.ts` 설정

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone',
  images: {
    unoptimized: false,
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.example.com',
      },
    ],
  },
};

export default nextConfig;
```

이미지 최적화를 자체 서버에서 수행하려면 `sharp`가 프로덕션 의존성에 포함되어 있어야 합니다.

```bash
npm install sharp
```

### 2단계: `.dockerignore` 작성

```text
node_modules
.next
.git
.env
.env.*
playwright-report
test-results
e2e
Dockerfile
docker-compose.yml
README.md
```

### 3단계: 멀티 스테이지 `Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

# 1. 베이스 이미지 (Alpine 기반 Node 22 LTS)
FROM node:22-alpine AS base
RUN apk add --no-cache libc6-compat
WORKDIR /app

# 2. 의존성 설치 단계
FROM base AS deps
COPY package.json package-lock.json ./
RUN npm ci

# 3. 빌드 단계
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# 빌드 타임에만 필요한 공개 환경 변수 (비밀값은 절대 ARG로 넣지 않음)
ARG NEXT_PUBLIC_SITE_URL
ENV NEXT_PUBLIC_SITE_URL=${NEXT_PUBLIC_SITE_URL}
ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# 4. 최종 런타임 이미지
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

# 비루트 사용자 생성 (보안 권장)
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# 정적 자산과 standalone 번들 복사
COPY --from=builder /app/public ./public
RUN mkdir .next && chown nextjs:nodejs .next

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/api/health || exit 1

CMD ["node", "server.js"]
```

### 헬스 체크 Route Handler

```typescript
// src/app/api/health/route.ts
import { NextResponse } from 'next/server';

export const dynamic = 'force-dynamic';

export async function GET() {
  return NextResponse.json(
    {
      status: 'ok',
      timestamp: new Date().toISOString(),
    },
    { status: 200 },
  );
}
```

### 빌드 및 실행 확인

```bash
docker build \
  --build-arg NEXT_PUBLIC_SITE_URL=https://blog.example.com \
  -t nextjs-blog:latest .

docker run --rm -p 3000:3000 \
  -e DATABASE_URL="postgresql://postgres:secret@host.docker.internal:5432/blog" \
  -e SESSION_SECRET="replace-with-32-byte-random-secret" \
  nextjs-blog:latest
```

```text
   ▲ Next.js 15.x.x
   - Local:        http://localhost:3000
   - Network:      http://0.0.0.0:3000

 ✓ Starting...
 ✓ Ready in 142ms
```

> **주의**: `standalone` 모드에서는 `public/`과 `.next/static/` 디렉터리가 자동으로 `.next/standalone/` 안에 복사되지 않습니다. Dockerfile의 `COPY` 지시어로 반드시 함께 복사해야 이미지, 파비콘, JS/CSS 청크가 404 없이 서빙됩니다.

---

## 17.4 다중 인스턴스를 위한 커스텀 Cache Handler

Docker 컨테이너를 2대 이상(수평 확장) 띄우면 각 컨테이너는 서로 다른 로컬 파일시스템(`.next/cache`)을 가집니다. 이 상태에서 한 인스턴스가 `revalidateTag('posts')`를 호출해도 다른 인스턴스의 캐시는 그대로 남아 데이터 불일치가 발생합니다.

이를 해결하려면 `next.config.ts`의 `cacheHandler` 옵션으로 **Redis 같은 외부 공유 저장소**를 연결합니다.

### `next.config.ts`에 Cache Handler 등록

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone',
  cacheHandler: process.env.REDIS_URL
    ? require.resolve('./cache-handler.mjs')
    : undefined,
  // 기본 메모리 캐시를 0으로 두어 모든 인스턴스가 외부 저장소를 단일 진실 공급원으로 사용
  cacheMaxMemorySize: process.env.REDIS_URL ? 0 : undefined,
};

export default nextConfig;
```

### `cache-handler.mjs` 구현 예시 (Redis 기반)

```javascript
// cache-handler.mjs
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL, {
  maxRetriesPerRequest: 2,
  enableReadyCheck: true,
});

const KEY_PREFIX = 'next:cache:';
const TAG_PREFIX = 'next:tag:';

export default class RedisCacheHandler {
  constructor(options) {
    this.options = options;
  }

  async get(key) {
    try {
      const raw = await redis.get(`${KEY_PREFIX}${key}`);
      if (!raw) return null;

      const parsed = JSON.parse(raw);
      return {
        value: parsed.value,
        lastModified: parsed.lastModified,
      };
    } catch (error) {
      console.error('[CacheHandler:get]', error);
      return null;
    }
  }

  async set(key, data, ctx) {
    try {
      const entry = JSON.stringify({
        value: data,
        lastModified: Date.now(),
      });

      const cacheKey = `${KEY_PREFIX}${key}`;
      const tags = ctx?.tags ?? [];

      const pipeline = redis.pipeline();
      // 기본 TTL 24시간 (필요 시 ctx에 따라 조정)
      pipeline.set(cacheKey, entry, 'EX', 60 * 60 * 24);

      for (const tag of tags) {
        pipeline.sadd(`${TAG_PREFIX}${tag}`, cacheKey);
        pipeline.expire(`${TAG_PREFIX}${tag}`, 60 * 60 * 24);
      }

      await pipeline.exec();
    } catch (error) {
      console.error('[CacheHandler:set]', error);
    }
  }

  async revalidateTag(tags) {
    const tagList = Array.isArray(tags) ? tags : [tags];
    try {
      for (const tag of tagList) {
        const tagKey = `${TAG_PREFIX}${tag}`;
        const keys = await redis.smembers(tagKey);
        if (keys.length > 0) {
          await redis.del(...keys);
        }
        await redis.del(tagKey);
      }
    } catch (error) {
      console.error('[CacheHandler:revalidateTag]', error);
    }
  }

  resetRequestCache() {}
}
```

> **프로덕션 팁**: 실제로는 Next.js 커뮤니티에서 널리 검증된 `@neshca/cache-handler` 같은 패키지를 사용하면 `Buffer`/스트림 직렬화, ISR fallback, L1 메모리 + L2 Redis 계층 캐싱까지 더 안전하게 처리할 수 있습니다.

---

## 17.5 환경 변수 관리 전략

Next.js에서 환경 변수를 다룰 때 가장 흔한 사고는 **빌드 타임과 런타임의 혼동**, 그리고 **서버 비밀값의 클라이언트 번들 노출**입니다.

| 구분 | 예시 | 시점 | 접근 범위 |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_*` | `NEXT_PUBLIC_SITE_URL` | **빌드 타임**에 JS 번들에 인라인 | 서버 + 브라우저 |
| 일반 환경 변수 | `DATABASE_URL`, `SESSION_SECRET` | **런타임**에 `process.env`로 읽힘 | 서버 전용 |

### Zod로 환경 변수 시작 시 검증

앱이 잘못된 환경 변수로 조용히 부팅되는 일을 막기 위해 `src/lib/env.ts`를 둡니다.

```typescript
// src/lib/env.ts
import { z } from 'zod';

const serverEnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  DATABASE_URL: z.string().url(),
  SESSION_SECRET: z.string().min(32, 'SESSION_SECRET은 최소 32자 이상이어야 합니다.'),
  REDIS_URL: z.string().url().optional(),
  NEXT_PUBLIC_SITE_URL: z.string().url(),
});

export function getServerEnv() {
  const parsed = serverEnvSchema.safeParse(process.env);
  if (!parsed.success) {
    console.error('❌ 환경 변수 검증 실패:', parsed.error.flatten().fieldErrors);
    throw new Error('유효하지 않은 서버 환경 변수 설정입니다.');
  }
  return parsed.data;
}
```

> **중요**: `docker build` 단계에서는 DB나 실제 시크릿이 없으므로 `src/lib/env.ts`를 모듈 최상단에서 즉시 실행하면 빌드가 실패할 수 있습니다. 함수(`getServerEnv()`)로 지연 평가하거나, `SKIP_ENV_VALIDATION=1` 같은 가드를 두고 런타임에 검증하세요.

---

## 17.6 Docker Compose로 로컬 프로덕션 스택 재현

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      args:
        NEXT_PUBLIC_SITE_URL: http://localhost:3000
    ports:
      - '3000:3000'
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/blog
      REDIS_URL: redis://redis:6379
      SESSION_SECRET: local-compose-session-secret-must-be-32bytes-long
      NEXT_PUBLIC_SITE_URL: http://localhost:3000
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: blog
    ports:
      - '5432:5432'
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U postgres']
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - '6379:6379'

volumes:
  pgdata:
```

---

## 17.7 모범 사례와 자주 겪는 함정

### 모범 사례
- **비루트 사용자(`nextjs`) 실행**: 컨테이너 침해 시 호스트 권한 상승 위험을 줄입니다.
- **헬스 체크 엔드포인트 분리**: `/api/health`는 `dynamic = 'force-dynamic'`으로 두고, 필요 시 DB `SELECT 1` 같은 readiness 체크를 분리하세요.
- **정적 자산 캐시 헤더**: Nginx/CDN 앞단에서 `/_next/static/*` 경로에 `Cache-Control: public, max-age=31536000, immutable`을 부여해 대역폭을 절약합니다.

### 자주 겪는 함정
1. **`DATABASE_URL`을 `Dockerfile`의 `ENV`나 `ARG`에 하드코딩**: 이미지 레이어에 영구적으로 남아 `docker history`로 누구나 볼 수 있습니다. 반드시 런타임 시크릿 주입(`-e`, Kubernetes Secret, AWS Secrets Manager)을 사용하세요.
2. **Alpine 이미지에서 `HOSTNAME` 미지정**: `HOSTNAME`이 컨테이너 ID로 설정되면 `server.js`가 `localhost` 바인딩에 실패하거나 외부 헬스 체크가 거부됩니다. `ENV HOSTNAME="0.0.0.0"`을 명시하세요.
3. **하나의 Docker 이미지를 스테이징/프로덕션에 재사용할 때 `NEXT_PUBLIC_*` 값 변경 시도**: `NEXT_PUBLIC_*`는 빌드 시점에 JS 파일 내부에 문자열로 박히므로 컨테이너 재시작 시 환경 변수를 바꿔도 브라우저에는 반영되지 않습니다.

---

## 요약

- **Vercel**은 빠른 배포·프리뷰·분산 캐시·이미지 최적화가 강점이며, DB 리전과 함수 리전(`icn1`)을 일치시키는 것이 중요합니다.
- **Docker 자체 호스팅**은 `output: 'standalone'`과 멀티 스테이지 빌드로 이미지 크기를 대폭 줄이고, `public/`과 `.next/static/`을 반드시 함께 복사해야 합니다.
- 수평 확장 환경에서는 로컬 `.next/cache` 대신 Redis 기반 커스텀 **`cacheHandler`**를 사용해 `revalidateTag`와 ISR 캐시를 모든 인스턴스 간에 공유합니다.
- 빌드 타임(`NEXT_PUBLIC_*`)과 런타임 비밀 환경 변수를 명확히 분리하고, Zod 검증으로 설정 누락을 조기에 차단합니다.

---

## 연습문제

1. 현재 프로젝트에 `output: 'standalone'`을 적용한 뒤 Docker 이미지를 빌드하고, 일반 빌드 이미지와 이미지 용량(`docker images`)을 비교해 보세요.
2. `/api/health` 외에 데이터베이스 연결 상태를 점검하는 `/api/ready` 엔드포인트를 구현하고, DB 컨테이너를 중지했을 때 HTTP 503이 반환되는지 확인하세요.
3. `docker-compose.yml`에 `app` 서비스의 `replicas: 2`와 Nginx 리버스 프록시를 추가한 뒤, 한쪽에서 글 수정(`revalidateTag`) 시 다른 인스턴스에서도 최신 데이터가 반환되는지 테스트하세요.
4. GitHub Actions에서 `main` 브랜치 푸시 시 Docker 이미지를 빌드해 GHCR(GitHub Container Registry)에 푸시하는 워크플로를 작성해 보세요.

---

[◀ 이전: 16장. 테스트 전략: Playwright와 Vitest](ch16-테스트전략_Playwright와Vitest.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 풀스택 블로그 ▶](ch18-실전프로젝트_풀스택블로그.md)
