# 11장. 보안 모범 사례와 CORS·Helmet

[◀ 이전: 10장. 인증과 인가: JWT와 세션](ch10-인증과인가_JWT와세션.md) | [📖 목차](00-목차.md) | [다음: 12장. 파일 업로드와 스트림 ▶](ch12-파일업로드와스트림.md)

---

기능이 완벽하게 동작하더라도 기본 보안 설정이 허술하면 단 한 번의 공격으로 사용자 데이터와 서비스 신뢰를 잃습니다. 웹 백엔드 보안은 한 가지 마법의 미들웨어가 아니라 **심층 방어(Defense in Depth)** — 여러 겹의 안전장치를 겹쳐 두는 설계입니다.

이 장에서는 Helmet 8 보안 헤더, CORS 화이트리스트, CSRF·XSS·SQL 인젝션·프로토타입 오염·SSRF 방어, 요청 크기 제한, 시크릿 관리, 그리고 배포 전 점검할 OWASP 체크리스트를 실무 코드와 함께 정리합니다.

## 1. Express 기본 정보 숨기기와 Helmet 8

Express는 기본적으로 모든 응답에 `X-Powered-By: Express` 헤더를 붙여 공격자에게 프레임워크 정보를 알려줍니다. **Helmet**은 이를 제거하고 브라우저가 보안 정책을 강제하도록 돕는 표준 HTTP 헤더를 한 번에 설정합니다.

```bash
npm install helmet cors
npm install -D @types/cors
```

```typescript
// src/middlewares/security.ts
import helmet from 'helmet';
import cors, { type CorsOptions } from 'cors';
import type { Express } from 'express';
import { env } from '../config/env.js';

export function applySecurityMiddlewares(app: Express): void {
  // 리버스 프록시(Nginx, ALB, Cloudflare) 뒤에서 실제 클라이언트 IP/HTTPS 인식
  if (env.NODE_ENV === 'production') {
    app.set('trust proxy', 1);
  }

  // Express 기본 시그니처 제거
  app.disable('x-powered-by');

  // Helmet 8 보안 헤더
  app.use(
    helmet({
      // 순수 REST API 서버는 HTML을 렌더링하지 않으므로 엄격한 CSP 적용
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'none'"],
          frameAncestors: ["'none'"],
        },
      },
      hsts:
        env.NODE_ENV === 'production'
          ? { maxAge: 31_536_000, includeSubDomains: true, preload: true }
          : false,
      referrerPolicy: { policy: 'no-referrer' },
      crossOriginResourcePolicy: { policy: 'same-site' },
    }),
  );

  // CORS 화이트리스트 설정
  const allowedOrigins = new Set(
    env.CORS_ORIGINS.split(',')
      .map((origin) => origin.trim())
      .filter(Boolean),
  );

  const corsOptions: CorsOptions = {
    origin(origin, callback) {
      // 서버-투-서버 호출(curl, Postman 등)은 Origin 헤더가 없음
      if (!origin) {
        return callback(null, true);
      }
      if (allowedOrigins.has(origin)) {
        return callback(null, true);
      }
      // 에러를 던지지 않고 CORS 헤더만 생략해 브라우저가 차단하도록 처리
      return callback(null, false);
    },
    credentials: true, // HttpOnly 쿠키 전송 허용
    methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Authorization', 'X-Request-Id'],
    exposedHeaders: ['X-Request-Id'],
    maxAge: 600, // Preflight(OPTIONS) 캐시 10분
  };

  app.use(cors(corsOptions));
}
```

### Helmet이 설정하는 핵심 헤더

| 헤더 | 역할 |
| --- | --- |
| `Strict-Transport-Security` | HTTPS 접속 강제(SSL Stripping 방지) |
| `X-Content-Type-Options: nosniff` | 브라우저의 MIME 타입 추측 차단 |
| `Content-Security-Policy` | 스크립트/프레임 로딩 출처 제한(XSS·Clickjacking 완화) |
| `Referrer-Policy: no-referrer` | 외부 이동 시 URL 경로/쿼리 유출 방지 |
| `X-Frame-Options: DENY` | `<iframe>` 삽입 차단(클릭재킹 방지) |

---

## 2. CORS 동작 원리와 흔한 오해

CORS(Cross-Origin Resource Sharing)는 **서버가 아니라 브라우저가 강제하는 보안 정책**입니다.

```mermaid
sequenceDiagram
    participant B as 브라우저 (app.example.com)
    participant A as API (api.example.com)
    B->>A: OPTIONS /api/v1/orders (Preflight)
    Note right of B: Origin: https://app.example.com<br/>Access-Control-Request-Method: POST
    A-->>B: 204 No Content
    Note left of A: Access-Control-Allow-Origin: https://app.example.com<br/>Access-Control-Allow-Credentials: true
    B->>A: POST /api/v1/orders (실제 요청)
    A-->>B: 201 Created
```

자주 발생하는 오해와 실수:

1. **`origin: '*'`와 `credentials: true` 조합**: 브라우저 스펙상 금지되어 요청이 실패합니다. 반드시 명시적 화이트리스트를 사용하십시오.
2. **CORS는 인증 수단이 아님**: `curl`이나 악성 서버는 `Origin` 헤더를 마음대로 위조할 수 있습니다. CORS는 브라우저의 교차 출처 읽기만 제어합니다.
3. **Regex 오타**: `/example\.com$/`처럼 앞을 고정하지 않으면 `https://evil-example.com`까지 허용됩니다. 정확한 문자열 `Set` 비교가 가장 안전합니다.

---

## 3. 주요 웹 취약점과 Express 방어 전략

### 3.1 CSRF (Cross-Site Request Forgery)

`HttpOnly` 쿠키를 사용할 때 공격자 사이트가 피해자 브라우저로 우리 API에 요청을 보내면 쿠키가 자동으로 실려 갈 수 있습니다.

- **1차 방어**: `SameSite: 'lax'` 또는 `'strict'` 쿠키 속성 설정(10장 참고).
- **2차 방어**: 상태 변경 요청(`POST`/`PUT`/`PATCH`/`DELETE`)에서 `Origin`/`Referer` 헤더가 허용된 도메인과 일치하는지 검사.
- **3차 방어**: Access Token은 `Authorization: Bearer` 헤더로 전송해 쿠키 자동 전송 대상에서 제외.

```typescript
// src/middlewares/csrf-origin.ts
import type { RequestHandler } from 'express';
import { AppError } from '../errors/app-error.js';

const SAFE_METHODS = new Set(['GET', 'HEAD', 'OPTIONS']);

export function verifyOriginForCookies(allowedOrigins: Set<string>): RequestHandler {
  return (req, _res, next) => {
    if (SAFE_METHODS.has(req.method)) {
      return next();
    }
    const origin = req.headers.origin;
    if (origin && !allowedOrigins.has(origin)) {
      throw new AppError(403, '허용되지 않은 출처(Origin)의 요청입니다.');
    }
    next();
  };
}
```

### 3.2 XSS (Cross-Site Scripting)

REST API는 HTML을 직접 그리지 않더라도, 저장된 악성 스크립트가 웹 프론트엔드나 관리자 화면에서 실행될 수 있습니다.

- **올바른 응답 `Content-Type`**: JSON 응답은 항상 `res.json()`으로 반환해 `application/json`과 `X-Content-Type-Options: nosniff`를 유지합니다.
- **출력 이스케이프는 렌더러의 책임**: DB에 저장할 때 HTML 엔티티로 훼손하기보다, Zod로 허용 길이/형식을 검증하고 프론트엔드(React 등)가 출력 시 이스케이프하도록 둡니다. 리치 텍스트(HTML)를 허용해야 한다면 `DOMPurify` + `sanitize-html`로 서버 측에서도 화이트리스트 정제를 수행합니다.

### 3.3 SQL 인젝션

- Prisma의 일반 쿼리 API(`findMany`, `create`, `update`)는 기본적으로 **Prepared Statement**를 사용합니다.
- Raw SQL이 필요할 때는 반드시 `prisma.$queryRaw` 태그드 템플릿만 사용하고, 문자열 결합 기반의 `$queryRawUnsafe`는 코드 리뷰 및 ESLint 규칙으로 금지합니다.

### 3.4 요청 본문 크기 제한과 JSON 파싱 DoS

악의적으로 수십 MB짜리 JSON을 보내 메모리와 이벤트 루프를 고갈시키는 공격을 막기 위해 파서 `limit`을 명시적으로 낮게 설정합니다.

```typescript
import express from 'express';

app.use(express.json({ limit: '100kb' }));
app.use(express.urlencoded({ extended: false, limit: '100kb' }));
```

### 3.5 Mass Assignment 및 프로토타입 오염 방지

`req.body`를 그대로 Prisma의 `data: req.body`에 넘기면 공격자가 `{ "role": "ADMIN", "isActive": true }` 같은 필드를 끼워 넣어 권한을 상승시킬 수 있습니다.

- **해결**: Zod 스키마로 허용 필드만 파싱하고, 서비스 계층에 명시적 DTO 객체로 전달합니다.
- `Object.assign`이나 깊은 병합(`merge`) 유틸리티 사용 시 `__proto__`, `constructor`, `prototype` 키를 차단합니다.

### 3.6 SSRF (Server-Side Request Forgery)

사용자가 입력한 URL로 서버가 직접 `fetch()`를 호출해야 한다면(예: 웹훅, 이미지 프록시), 내부 메타데이터 IP(`169.254.169.254`), `localhost`, 사설망(`10.0.0.0/8`, `192.168.0.0/16`) 접근을 차단하고 `http:`/`https:` 스킴만 허용해야 합니다.

---

## 4. 시크릿 관리와 환경변수 검증

하드코딩된 JWT 시크릿이나 DB 비밀번호는 Git 히스토리에 영구히 남습니다. 서버 시작 시점에 Zod로 필수 환경변수의 존재와 최소 길이를 검증해 **잘못된 설정으로는 아예 부팅되지 않게(Fail-Fast)** 만듭니다.

```typescript
// src/config/env.ts
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().url(),
  JWT_ACCESS_SECRET: z.string().min(32, '최소 32자 이상의 무작위 시크릿을 사용하세요.'),
  JWT_ISSUER: z.string().min(1).default('node-express-api'),
  JWT_AUDIENCE: z.string().min(1).default('node-express-client'),
  CORS_ORIGINS: z.string().default('http://localhost:5173'),
});

export const env = envSchema.parse(process.env);
```

시크릿 생성은 Node.js 내장 `crypto`로 수행합니다.

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

---

## 5. 의존성 보안 점검과 운영 체크리스트

### 5.1 의존성 취약점 점검

```bash
npm audit --omit=dev
```

CI 파이프라인에 `npm audit`이나 Dependabot/Renovate를 연결해 알려진 CVE가 발견되면 자동으로 PR을 받도록 구성합니다.

### 5.2 프로덕션 배포 전 보안 체크리스트

| 영역 | 점검 항목 |
| --- | --- |
| 헤더/TLS | HTTPS 강제, Helmet 적용, `x-powered-by` 비활성화, `trust proxy` 확인 |
| CORS | `origin: '*'` + `credentials: true` 미사용, 명시적 화이트리스트 |
| 인증/인가 | Argon2id, 짧은 Access JWT, Refresh Rotation, 모든 단건 API 소유권(BOLA) 검사 |
| 입력/출력 | Zod 스키마로 Mass Assignment 차단, `express.json({ limit: '100kb' })` |
| 에러 처리 | 운영 환경 응답에 스택 트레이스·내부 SQL·파일 경로 미노출 |
| 시크릿/로깅 | `.env` 미커밋, 로그에서 `Authorization`/`Cookie`/`password` 마스킹 |
| 의존성 | `npm audit --omit=dev` 통과, lockfile 커밋 |

> [!TIP]
> 다음 장(12장)에서는 파일 업로드 시 발생하는 확장자 위장·경로 탐색(Path Traversal)·디스크 고갈 공격 방어를, 13장에서는 무차별 대입 공격과 DDoS를 완화하는 Redis 기반 레이트 리미팅을 다룹니다.

---

## 요약

- `helmet`으로 보안 HTTP 헤더를 설정하고 `app.disable('x-powered-by')`로 프레임워크 노출을 줄입니다.
- CORS는 `credentials: true`와 함께 반드시 명시적 `Origin` 화이트리스트를 사용합니다.
- `SameSite` 쿠키와 `Origin` 검증으로 CSRF를, Zod DTO 매핑으로 Mass Assignment를, 태그드 템플릿으로 SQL 인젝션을 차단합니다.
- `express.json({ limit })`으로 대용량 페이로드 DoS를 방지하고, 시크릿은 부팅 시 Zod로 Fail-Fast 검증합니다.

## 연습문제

1. `curl -i http://localhost:3000/api/v1/health` 응답 헤더를 확인하여 `X-Powered-By`가 사라지고 Helmet 헤더들이 정상 출력되는지 검증해 보세요.
2. 허용되지 않은 `Origin: https://evil.example` 헤더를 붙여 `OPTIONS` Preflight 요청을 보냈을 때 응답에 `Access-Control-Allow-Origin` 헤더가 포함되지 않는지 확인해 보세요.
3. `src/config/env.ts`에 `JWT_ACCESS_SECRET`을 10자로 설정하고 서버를 실행해 부팅 단계에서 명확한 검증 오류로 종료되는지 확인해 보세요.
4. `POST /api/v1/auth/register` 요청 본문에 `"role": "ADMIN"`을 끼워 넣었을 때 생성되는 사용자의 역할이 여전히 `"USER"`인지 확인하고, 그 이유를 설명해 보세요.

---

[◀ 이전: 10장. 인증과 인가: JWT와 세션](ch10-인증과인가_JWT와세션.md) | [📖 목차](00-목차.md) | [다음: 12장. 파일 업로드와 스트림 ▶](ch12-파일업로드와스트림.md)
