# 17장. Docker 배포와 프로덕션 운영

[◀ 이전: 16장. 로깅과 관측 가능성](ch16-로깅과관측가능성.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 커머스 REST API 프로젝트 ▶](ch18-실전커머스REST_API프로젝트.md)

로컬에서 `npm run dev`로 잘 동작하는 코드와 프로덕션에서 24시간 365일 안정적으로 운영되는 서비스는 전혀 다른 영역입니다. 이 장에서는 Node.js 22 LTS + Express 5 + TypeScript 5.x 애플리케이션을 경량 보안 **멀티스테이지 Docker 이미지**로 패키징하고, **환경 변수 Fail-fast 검증**, **헬스 체크(Liveness/Readiness)**, **우아한 종료(Graceful Shutdown)** 까지 프로덕션 운영의 핵심 패턴을 구현합니다.

---

## 17.1 프로덕션 Docker 이미지 설계 원칙

잘못 작성된 `Dockerfile`은 이미지 크기가 1GB를 넘고, `root` 권한으로 실행되며, 배포할 때마다 소스 코드 변경 한 줄로 `npm ci`를 다시 수행합니다. 프로덕션 이미지를 만들 때는 다음 네 가지 원칙을 지킵니다.

1. **멀티스테이지 빌드**: TypeScript 컴파일러와 개발 의존성(`devDependencies`)은 최종 런타임 이미지에서 완전히 제외합니다.
2. **레이어 캐시 최적화**: 소스 코드보다 변경 빈도가 낮은 `package.json`과 `package-lock.json`을 먼저 복사하여 의존성 설치 레이어를 캐시합니다.
3. **최소 권한(Non-root)**: 컨테이너 탈출 공격의 피해를 최소화하기 위해 전용 일반 사용자(`node`)로 프로세스를 실행합니다.
4. **시그널 전달(PID 1 문제 해결)**: `npm start` 대신 `node`를 직접 실행하거나 `tini`를 사용하여 쿠버네티스/Docker가 보내는 `SIGTERM` 시그널이 Node.js 프로세스에 정확히 전달되도록 합니다.

```mermaid
flowchart LR
    S1["1. builder 단계\n(node:22-alpine)\n전체 의존성 + Prisma + tsc 빌드"] -->|"dist/ + prisma/"| S3["3. runner 단계\n(node:22-alpine, non-root)"]
    S2["2. prod-deps 단계\n(node:22-alpine)\nnpm ci --omit=dev"] -->|"node_modules/"| S3
    S3 --> Img["최종 런타임 이미지 (~180MB)"]
```

---

## 17.2 멀티스테이지 `Dockerfile`과 `.dockerignore`

### `.dockerignore`

빌드 컨텍스트에 불필요하거나 민감한 파일이 들어가지 않도록 차단합니다.

```text
node_modules
dist
coverage
.git
.env
.env.*
!.env.example
*.log
Dockerfile
docker-compose*.yml
README.md
```

### `Dockerfile` (Node.js 22 LTS + Prisma + Express 5)

```dockerfile
# syntax=docker/dockerfile:1

# 1단계: TypeScript 빌드
FROM node:22-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY tsconfig.json ./
COPY prisma ./prisma
COPY src ./src

# Prisma Client 생성 및 TypeScript 컴파일
RUN npx prisma generate
RUN npm run build

# 2단계: 프로덕션 전용 의존성 설치
FROM node:22-alpine AS prod-deps
WORKDIR /app

ENV NODE_ENV=production
COPY package.json package-lock.json ./
COPY prisma ./prisma
RUN npm ci --omit=dev && npx prisma generate && npm cache clean --force

# 3단계: 최소 런타임 이미지
FROM node:22-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000

# 시그널 전달 및 좀비 프로세스 정리를 위한 tini 설치
RUN apk add --no-cache tini

# 보안: node 기본 비특권 사용자(UID 1000)로 소유권 설정
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/dist ./dist
COPY --from=builder --chown=node:node /app/prisma ./prisma
COPY --chown=node:node package.json ./

USER node
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=15s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/health/live || exit 1

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "--import", "./dist/telemetry.js", "./dist/server.js"]
```

> [!WARNING]
> **컨테이너 내부에서 `CMD ["npm", "start"]`를 사용하지 마세요.**
> `npm`은 `SIGTERM`을 자식 `node` 프로세스에 정상적으로 전달하지 못하는 경우가 많아, 배포 시 우아한 종료가 동작하지 않고 `SIGKILL`로 강제 종료되며 진행 중인 요청이 끊깁니다.

이미지 빌드 및 크기 확인 예시입니다.

```bash
docker build -t commerce-api:1.0.0 .
docker images commerce-api:1.0.0
```

```text
REPOSITORY      TAG     IMAGE ID       CREATED          SIZE
commerce-api    1.0.0   a1b2c3d4e5f6   10 seconds ago   184MB
```

---

## 17.3 `docker-compose.yml`로 로컬 프로덕션 스택 재현하기

배포 전 API 서버, PostgreSQL 16, Redis 7을 함께 띄워 실제와 유사한 네트워크 환경에서 검증합니다.

```yaml
# docker-compose.yml
services:
  api:
    build:
      context: .
      target: runner
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      PORT: "3000"
      DATABASE_URL: postgresql://app:secret@postgres:5432/commerce?schema=public
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET:?JWT_SECRET must be set}
      CORS_ORIGIN: http://localhost:5173
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: commerce
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d commerce"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
  redisdata:
```

> [!TIP]
> `read_only: true`로 컨테이너 루트 파일시스템을 읽기 전용으로 설정하고 `/tmp`만 `tmpfs`로 열어두면, 공격자가 침투하더라도 악성 스크립트를 디스크에 영구 저장하기 어려워집니다.

---

## 17.4 환경 변수 검증 (Fail-fast 패턴)

필수 환경 변수가 빠진 채로 서버가 기동되었다가 실제 결제 요청이 들어온 뒤에야 `undefined` 에러로 터지는 것은 최악의 장애 시나리오입니다. **Zod**를 이용해 앱 부팅 시점에 모든 환경 변수를 검증하고, 잘못된 값이 있으면 즉시 종료(`process.exit(1)`)합니다.

```typescript
// src/config/env.ts
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  LOG_LEVEL: z.enum(['trace', 'debug', 'info', 'warn', 'error', 'fatal']).default('info'),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET은 최소 32자 이상이어야 합니다.'),
  JWT_EXPIRES_IN: z.string().default('15m'),
  CORS_ORIGIN: z.string().default('http://localhost:5173'),
  SHUTDOWN_TIMEOUT_MS: z.coerce.number().int().positive().default(15000),
});

const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error('❌ 환경 변수 검증 실패:');
  console.error(parsed.error.flatten().fieldErrors);
  process.exit(1);
}

export const env = parsed.data;
```

---

## 17.5 헬스 체크: Liveness와 Readiness 분리

오케스트레이터(Kubernetes, ECS 등)는 두 종류의 프로브를 서로 다른 목적으로 사용합니다.

| 엔드포인트 | 질문 | 실패 시 동작 | 검사 대상 |
| --- | --- | --- | --- |
| `GET /health/live` | "프로세스가 살아있는가?" | 컨테이너 재시작 | 이벤트 루프 응답 가능 여부만 (외부 의존성 검사 금지!) |
| `GET /health/ready` | "트래픽을 받을 준비가 됐는가?" | 로드밸런서에서 제외 | PostgreSQL(`SELECT 1`), Redis(`PING`), 종료 진행 중 여부 |

```typescript
// src/routes/health.ts
import { Router } from 'express';
import { prisma } from '../shared/prisma.js';
import { redis } from '../shared/redis.js';

export const healthRouter = Router();

let isShuttingDown = false;

export function markShuttingDown() {
  isShuttingDown = true;
}

// Liveness: 외부 장애 때문에 멀쩡한 API 컨테이너가 연쇄 재시작되지 않도록 단순 응답
healthRouter.get('/live', (_req, res) => {
  res.status(200).json({ status: 'ok' });
});

// Readiness: DB·Redis 연결 및 종료 중 여부 확인
healthRouter.get('/ready', async (_req, res) => {
  if (isShuttingDown) {
    res.status(503).json({ status: 'shutting_down' });
    return;
  }

  try {
    await Promise.all([
      prisma.$queryRaw`SELECT 1`,
      redis.ping(),
    ]);
    res.status(200).json({ status: 'ready' });
  } catch {
    res.status(503).json({ status: 'not_ready' });
  }
});
```

---

## 17.6 우아한 종료(Graceful Shutdown) 구현

배포나 오토스케일링으로 컨테이너가 내려갈 때 처리 중이던 주문·결제 요청이 중간에 끊기면 데이터 불일치가 발생합니다. `server.ts`에서 종료 시그널을 가로채 순서대로 리소스를 정리합니다.

```typescript
// src/server.ts
import { createApp } from './app.js';
import { env } from './config/env.js';
import { markShuttingDown } from './routes/health.js';
import { logger } from './shared/logger.js';
import { prisma } from './shared/prisma.js';
import { redis } from './shared/redis.js';

const app = createApp();
const server = app.listen(env.PORT, () => {
  logger.info({ port: env.PORT, env: env.NODE_ENV }, 'API 서버가 시작되었습니다.');
});

// 로드밸런서(ALB, Nginx 등)의 keep-alive 타임아웃보다 길게 설정해 502 에러 방지
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;

let shuttingDown = false;

async function shutdown(signal: string, exitCode = 0) {
  if (shuttingDown) return;
  shuttingDown = true;

  logger.info({ signal }, '우아한 종료를 시작합니다.');
  markShuttingDown(); // Readiness를 503으로 전환해 신규 트래픽 차단

  const forceTimer = setTimeout(() => {
    logger.fatal('종료 제한 시간을 초과하여 강제 종료합니다.');
    process.exit(1);
  }, env.SHUTDOWN_TIMEOUT_MS);
  forceTimer.unref();

  try {
    // 1. 새 HTTP 연결 수락 중단 및 기존 요청 완료 대기
    await new Promise<void>((resolve, reject) => {
      server.close((err) => (err ? reject(err) : resolve()));
    });

    // 2. DB 및 Redis 연결 안전 해제
    await Promise.allSettled([prisma.$disconnect(), redis.quit()]);
    logger.info('모든 리소스를 정상 해제하고 종료합니다.');
    process.exit(exitCode);
  } catch (err) {
    logger.error({ err }, '종료 중 오류가 발생했습니다.');
    process.exit(1);
  }
}

process.on('SIGTERM', () => void shutdown('SIGTERM', 0));
process.on('SIGINT', () => void shutdown('SIGINT', 0));

process.on('unhandledRejection', (reason) => {
  logger.fatal({ err: reason }, '처리되지 않은 Promise 거부(unhandledRejection)');
  void shutdown('unhandledRejection', 1);
});

process.on('uncaughtException', (err) => {
  logger.fatal({ err }, '처리되지 않은 예외(uncaughtException)');
  void shutdown('uncaughtException', 1);
});
```

> [!NOTE]
> **`server.keepAliveTimeout`을 왜 65초로 늘리나요?**
> Node.js의 기본 `keepAliveTimeout`은 5초인데, AWS ALB 등의 기본 유휴 타임아웃은 60초입니다. 로드밸런서가 기존 커넥션을 재사용하려는 순간 Node.js가 소켓을 먼저 닫아버리면 간헐적 `502 Bad Gateway`가 발생합니다. `keepAliveTimeout`을 로드밸런서보다 길게(예: 65초), `headersTimeout`은 그보다 1초 더 길게 설정하세요.

---

## 17.7 프로덕션 운영 체크리스트

배포 전 마지막으로 점검할 항목입니다.

- [ ] **리버스 프록시 신뢰 설정**: Nginx/ALB 뒤에 있다면 `app.set('trust proxy', 1)`을 설정하여 실제 클라이언트 IP와 `req.secure`가 올바르게 인식되게 합니다.
- [ ] **보안 헤더 및 CORS**: `helmet()` 활성화, 허용 Origin 화이트리스트 적용.
- [ ] **DB 마이그레이션 분리**: 컨테이너 시작 스크립트에서 여러 파드가 동시에 `prisma migrate deploy`를 실행하지 않도록, 배포 파이프라인의 별도 잡(Init Container / CI Step)으로 1회 실행합니다.
- [ ] **메모리 한도 인지**: 컨테이너 메모리 제한의 약 70~75%를 `NODE_OPTIONS="--max-old-space-size=..."`로 설정해 OOMKilled 전에 V8 GC가 동작하도록 합니다.
- [ ] **시크릿 관리**: 이미지나 Git 저장소에 `.env`를 포함하지 않고 AWS Secrets Manager, Vault, Kubernetes Secret 등을 통해 주입합니다.

---

## 요약

- 멀티스테이지 `Dockerfile`로 **빌드 단계와 런타임 단계를 분리**하고, `node` 비특권 사용자와 `tini`를 적용해 경량 보안 이미지를 만듭니다.
- **Zod 기반 환경 변수 검증**으로 설정 누락을 서버 부팅 시점에 즉시 차단합니다.
- **Liveness(`/health/live`)** 는 프로세스 생존만, **Readiness(`/health/ready`)** 는 DB/Redis 연결과 종료 상태를 검사해 연쇄 장애를 방지합니다.
- **`SIGTERM`/`SIGINT` 핸들러**에서 신규 요청 차단 -> 진행 중 요청 완료 대기 -> DB/Redis 종료 -> 타임아웃 강제 종료 순으로 우아한 종료를 구현합니다.

---

## 연습문제

1. 위 멀티스테이지 `Dockerfile`을 직접 빌드한 뒤 `docker inspect` 또는 `docker exec <id> id` 명령으로 컨테이너가 `root`가 아닌 `node(uid=1000)` 사용자로 실행되고 있는지 확인하세요.
2. `src/config/env.ts`에서 `JWT_SECRET`을 10자로 설정하고 서버를 실행했을 때, 어떤 에러 메시지와 함께 종료 코드 `1`로 종료되는지 확인하세요.
3. 5초가 걸리는 테스트 엔드포인트(`/slow`)를 호출한 상태에서 프로세스에 `SIGTERM`을 보냈을 때, 요청이 정상적으로 `200 OK`로 완료된 뒤 서버가 종료되는지 검증하세요.
4. `docker-compose.yml`에서 PostgreSQL 컨테이너를 중지(`docker compose stop postgres`)한 뒤 `/health/live`와 `/health/ready`의 HTTP 상태 코드가 각각 어떻게 달라지는지 비교하세요.

[◀ 이전: 16장. 로깅과 관측 가능성](ch16-로깅과관측가능성.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 커머스 REST API 프로젝트 ▶](ch18-실전커머스REST_API프로젝트.md)
