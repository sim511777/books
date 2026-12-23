# 10장. 인증과 인가: JWT와 세션

[◀ 이전: 9장. 트랜잭션과 마이그레이션](ch09-트랜잭션과마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 11장. 보안 모범 사례와 CORS·Helmet ▶](ch11-보안모범사례와CORS_Helmet.md)

---

데이터베이스가 준비되었다면 이제 "이 요청을 보낸 사람이 누구인가?"(**인증, Authentication**)와 "이 사람이 해당 리소스에 접근할 권한이 있는가?"(**인가, Authorization**)를 다룰 차례입니다.

이 장에서는 안전한 비밀번호 해싱(`argon2id`), 세션 vs JWT의 트레이드오프, 실무 표준인 **짧은 수명의 Access Token + HttpOnly 쿠키 기반 Refresh Token Rotation(재사용 탐지 포함)**, 그리고 Express 5 타입 안전한 RBAC/소유권 인가 미들웨어를 구현합니다.

## 1. 인증과 인가의 구분

| 개념 | 질문 | 실패 시 HTTP 상태 | 예시 |
| --- | --- | --- | --- |
| 인증 (AuthN) | 당신은 누구입니까? | `401 Unauthorized` | 로그인 여부, 토큰 서명·만료 검증 |
| 인가 (AuthZ) | 이것을 할 권한이 있습니까? | `403 Forbidden` | `ADMIN` 역할 확인, 본인 주문만 조회 |

> [!NOTE]
> 보안상 민감한 리소스(예: 다른 사용자의 비공개 주문)는 존재 여부 자체를 감추기 위해 의도적으로 `403` 대신 `404`를 반환하기도 합니다.

---

## 2. 비밀번호 해싱: Argon2id vs bcrypt

비밀번호는 절대 평문이나 SHA-256 같은 빠른 해시로 저장하면 안 됩니다. GPU 기반 무차별 대입 공격을 방어하려면 메모리·시간 비용을 조절할 수 있는 **키 유도 함수(KDF)** 를 사용해야 합니다.

| 알고리즘 | 장점 | 주의점 |
| --- | --- | --- |
| **Argon2id** (권장) | OWASP 최우선 권장, GPU/ASIC 저항성 우수(메모리 하드) | 네이티브 모듈 빌드 또는 적절한 메모리 설정 필요 |
| bcrypt | 검증된 안정성, 생태계 호환성 높음 | 입력 72바이트 제한, 메모리 하드 아님 |

```bash
npm install argon2
```

```typescript
// src/modules/auth/password.ts
import argon2 from 'argon2';

const ARGON2_OPTIONS: argon2.Options = {
  type: argon2.argon2id,
  memoryCost: 65_536, // 64 MiB
  timeCost: 3,
  parallelism: 1,
};

export async function hashPassword(plain: string): Promise<string> {
  return argon2.hash(plain, ARGON2_OPTIONS);
}

export async function verifyPassword(hash: string, plain: string): Promise<boolean> {
  try {
    return await argon2.verify(hash, plain);
  } catch {
    return false;
  }
}
```

> [!TIP]
> 로그인 시 이메일이 존재하지 않아도 더미 해시와 `verifyPassword`를 한 번 수행하거나 일관된 에러 메시지(`"이메일 또는 비밀번호가 올바르지 않습니다."`)를 반환하면, 공격자가 어떤 이메일이 가입되어 있는지 추측하는 **사용자 열거(User Enumeration)** 공격을 막을 수 있습니다.

---

## 3. 세션 기반 vs JWT 기반 인증 비교

| 비교 항목 | 서버 세션 (Redis 등) | JWT (Access + Refresh) |
| --- | --- | --- |
| 상태 저장 | Stateful (중앙 저장소 필요) | Access 검증은 Stateless, Refresh는 DB/Redis 저장 |
| 즉시 로그아웃/강제 만료 | 세션 삭제만으로 즉시 반영 | Access는 만료 전까지 유효(짧은 수명으로 완화) |
| 멀티 클라이언트(모바일/SPA) | 쿠키 중심이라 모바일에서 추가 설정 필요 | `Authorization: Bearer` 표준 지원 |
| CSRF 노출 | 쿠키 자동 전송으로 CSRF 방어 필수 | Refresh 쿠키는 `SameSite`+CSRF 방어, Access 헤더는 안전 |

실무에서는 **단기 Access JWT(10~15분)** 와 **HttpOnly 쿠키 기반 Refresh Token(7~14일) + DB 회전(Rotation)** 을 결합해 두 방식의 장점을 모두 취하는 패턴을 많이 사용합니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as Express API
    participant DB as PostgreSQL
    C->>S: POST /auth/login (email, password)
    S->>DB: 사용자 조회 & Argon2id 검증
    S->>DB: RefreshToken(SHA-256 해시) 저장
    S-->>C: 200 OK (accessToken JSON + refreshToken HttpOnly 쿠키)
    C->>S: GET /orders (Authorization: Bearer <accessToken>)
    S-->>C: 200 OK (서명/만료만 메모리에서 검증)
    C->>S: POST /auth/refresh (Cookie: refreshToken)
    S->>DB: 기존 토큰 검증 → 폐기 후 새 토큰 쌍 발급(Rotation)
    S-->>C: 200 OK (새 accessToken + 새 refreshToken 쿠키)
```

---

## 4. Refresh Token 저장용 Prisma 모델

Refresh Token 원본을 DB에 그대로 저장하면 DB 유출 시 모든 사용자의 세션이 탈취됩니다. **암호학적 해시(SHA-256)** 로 변환해 저장하고, `familyId`로 회전 체인을 추적합니다.

```prisma
model RefreshToken {
  id        String    @id @default(cuid())
  tokenHash String    @unique @map("token_hash")
  familyId  String    @map("family_id")
  userId    String    @map("user_id")
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  expiresAt DateTime  @map("expires_at")
  revokedAt DateTime? @map("revoked_at")
  createdAt DateTime  @default(now()) @map("created_at")

  @@index([userId])
  @@index([familyId])
  @@map("refresh_tokens")
}
```

---

## 5. JWT 유틸리티 (`jose`) 구현

Node.js 22 환경에서는 Web Crypto 표준을 따르고 TypeScript 타입이 깔끔하며 알고리즘 혼동(Algorithm Confusion) 취약점을 원천 차단하는 `jose` 라이브러리를 권장합니다.

```bash
npm install jose cookie-parser
npm install -D @types/cookie-parser
```

```typescript
// src/modules/auth/token.ts
import { createHash, randomBytes } from 'node:crypto';
import { SignJWT, jwtVerify } from 'jose';
import { Role } from '@prisma/client';
import { env } from '../../config/env.js';

export interface AccessTokenPayload {
  sub: string;
  role: Role;
}

const accessSecret = new TextEncoder().encode(env.JWT_ACCESS_SECRET);
const ACCESS_TTL = '15m';
export const REFRESH_TTL_MS = 14 * 24 * 60 * 60 * 1000; // 14일

export async function signAccessToken(payload: AccessTokenPayload): Promise<string> {
  return new SignJWT({ role: payload.role })
    .setProtectedHeader({ alg: 'HS256', typ: 'JWT' })
    .setSubject(payload.sub)
    .setIssuer(env.JWT_ISSUER)
    .setAudience(env.JWT_AUDIENCE)
    .setIssuedAt()
    .setExpirationTime(ACCESS_TTL)
    .sign(accessSecret);
}

export async function verifyAccessToken(token: string): Promise<AccessTokenPayload> {
  const { payload } = await jwtVerify(token, accessSecret, {
    algorithms: ['HS256'], // 허용 알고리즘을 반드시 명시!
    issuer: env.JWT_ISSUER,
    audience: env.JWT_AUDIENCE,
  });

  if (typeof payload.sub !== 'string' || (payload.role !== 'USER' && payload.role !== 'ADMIN')) {
    throw new Error('Invalid token payload');
  }

  return { sub: payload.sub, role: payload.role };
}

export function generateRefreshToken(): string {
  return randomBytes(48).toString('base64url');
}

export function hashRefreshToken(rawToken: string): string {
  return createHash('sha256').update(rawToken).digest('hex');
}
```

> [!CAUTION]
> **JWT는 암호화가 아니라 서명(Encoding)입니다.** 페이로드는 누구나 Base64URL 디코딩으로 읽을 수 있으므로 비밀번호 해시, 주민등록번호, 결제 정보 같은 민감 데이터는 절대 담지 마십시오.

---

## 6. 회전(Rotation) 및 재사용 탐지 서비스

이미 폐기된(`revokedAt !== null`) Refresh Token이 다시 제출되었다면 **토큰 탈취(재사용 공격)** 로 간주하고, 같은 `familyId`에 속한 모든 토큰을 즉시 폐기하여 공격자와 피해자 모두를 재로그인시킵니다.

```typescript
// src/modules/auth/auth.service.ts
import { randomUUID } from 'node:crypto';
import { prisma } from '../../db/prisma.js';
import { AppError } from '../../errors/app-error.js';
import { verifyPassword, hashPassword } from './password.js';
import {
  generateRefreshToken,
  hashRefreshToken,
  REFRESH_TTL_MS,
  signAccessToken,
} from './token.js';

export async function registerUser(input: {
  email: string;
  name: string;
  password: string;
}) {
  const passwordHash = await hashPassword(input.password);
  const user = await prisma.user.create({
    data: {
      email: input.email.toLowerCase().trim(),
      name: input.name,
      passwordHash,
    },
    select: { id: true, email: true, name: true, role: true, createdAt: true },
  });
  return user;
}

export async function login(email: string, password: string) {
  const user = await prisma.user.findUnique({
    where: { email: email.toLowerCase().trim() },
  });

  if (!user || !user.isActive) {
    throw new AppError(401, '이메일 또는 비밀번호가 올바르지 않습니다.');
  }

  const valid = await verifyPassword(user.passwordHash, password);
  if (!valid) {
    throw new AppError(401, '이메일 또는 비밀번호가 올바르지 않습니다.');
  }

  const accessToken = await signAccessToken({ sub: user.id, role: user.role });
  const rawRefresh = generateRefreshToken();
  const familyId = randomUUID();

  await prisma.refreshToken.create({
    data: {
      tokenHash: hashRefreshToken(rawRefresh),
      familyId,
      userId: user.id,
      expiresAt: new Date(Date.now() + REFRESH_TTL_MS),
    },
  });

  return {
    accessToken,
    refreshToken: rawRefresh,
    user: { id: user.id, email: user.email, name: user.name, role: user.role },
  };
}

export async function rotateRefreshToken(rawRefresh: string) {
  const tokenHash = hashRefreshToken(rawRefresh);

  const existing = await prisma.refreshToken.findUnique({
    where: { tokenHash },
    include: { user: { select: { id: true, role: true, isActive: true } } },
  });

  if (!existing) {
    throw new AppError(401, '유효하지 않은 리프레시 토큰입니다.');
  }

  // 이미 폐기된 토큰 재사용 → 탈취 의심: 같은 패밀리 전체 폐기
  if (existing.revokedAt !== null) {
    await prisma.refreshToken.updateMany({
      where: { familyId: existing.familyId, revokedAt: null },
      data: { revokedAt: new Date() },
    });
    throw new AppError(401, '토큰 재사용이 감지되어 모든 세션이 만료되었습니다.');
  }

  if (existing.expiresAt <= new Date() || !existing.user.isActive) {
    throw new AppError(401, '리프레시 토큰이 만료되었거나 비활성 계정입니다.');
  }

  const newRawRefresh = generateRefreshToken();

  await prisma.$transaction([
    prisma.refreshToken.update({
      where: { id: existing.id },
      data: { revokedAt: new Date() },
    }),
    prisma.refreshToken.create({
      data: {
        tokenHash: hashRefreshToken(newRawRefresh),
        familyId: existing.familyId,
        userId: existing.userId,
        expiresAt: new Date(Date.now() + REFRESH_TTL_MS),
      },
    }),
  ]);

  const accessToken = await signAccessToken({
    sub: existing.user.id,
    role: existing.user.role,
  });

  return { accessToken, refreshToken: newRawRefresh };
}

export async function logout(rawRefresh: string | undefined): Promise<void> {
  if (!rawRefresh) return;
  await prisma.refreshToken.updateMany({
    where: { tokenHash: hashRefreshToken(rawRefresh), revokedAt: null },
    data: { revokedAt: new Date() },
  });
}
```

### 쿠키 설정 모범 사례

```typescript
// src/modules/auth/auth.cookie.ts
import type { CookieOptions } from 'express';
import { env } from '../../config/env.js';
import { REFRESH_TTL_MS } from './token.js';

export const REFRESH_COOKIE_NAME = 'refresh_token';

export const refreshCookieOptions: CookieOptions = {
  httpOnly: true, // JavaScript(document.cookie) 접근 차단 → XSS 완화
  secure: env.NODE_ENV === 'production', // HTTPS에서만 전송
  sameSite: 'lax', // 크로스 사이트 POST 자동 전송 차단 → CSRF 완화
  path: '/api/v1/auth', // 인증 엔드포인트로만 쿠키 전송 범위 최소화
  maxAge: REFRESH_TTL_MS,
};
```

---

## 7. Express 5 인증 및 RBAC 인가 미들웨어

먼저 `Express.Request` 타입을 확장하여 `req.auth`가 어디서나 자동 완성되도록 합니다.

```typescript
// src/types/express.d.ts
import type { Role } from '@prisma/client';

declare global {
  namespace Express {
    interface Request {
      auth?: {
        userId: string;
        role: Role;
      };
    }
  }
}
export {};
```

이제 `requireAuth`와 `requireRole` 미들웨어를 작성합니다.

```typescript
// src/middlewares/auth.middleware.ts
import type { RequestHandler } from 'express';
import type { Role } from '@prisma/client';
import { AppError } from '../errors/app-error.js';
import { verifyAccessToken } from '../modules/auth/token.js';

export const requireAuth: RequestHandler = async (req, _res, next) => {
  const header = req.headers.authorization;
  if (!header || !header.startsWith('Bearer ')) {
    throw new AppError(401, '인증 토큰이 필요합니다.');
  }

  const token = header.slice('Bearer '.length).trim();
  if (!token) {
    throw new AppError(401, '인증 토큰이 비어 있습니다.');
  }

  try {
    const payload = await verifyAccessToken(token);
    req.auth = { userId: payload.sub, role: payload.role };
    next();
  } catch {
    throw new AppError(401, '유효하지 않거나 만료된 토큰입니다.');
  }
};

export function requireRole(...allowedRoles: Role[]): RequestHandler {
  return (req, _res, next) => {
    if (!req.auth) {
      throw new AppError(401, '인증이 필요합니다.');
    }
    if (!allowedRoles.includes(req.auth.role)) {
      throw new AppError(403, '이 작업을 수행할 권한이 없습니다.');
    }
    next();
  };
}
```

### 라우트 적용 예시 (소유권 검사 포함)

```typescript
// 역할 기반 인가 (관리자 전용)
router.post('/products', requireAuth, requireRole('ADMIN'), createProductHandler);

// 소유권 기반 인가 (본인 주문 또는 관리자만 조회)
router.get('/orders/:id', requireAuth, async (req, res) => {
  const order = await orderService.findById(req.params.id);
  if (order.userId !== req.auth!.userId && req.auth!.role !== 'ADMIN') {
    throw new AppError(403, '본인의 주문만 조회할 수 있습니다.');
  }
  res.json(order);
});
```

> [!WARNING]
> URL 파라미터의 ID만 보고 소유자 확인을 빠뜨리는 취약점을 **BOLA(Broken Object Level Authorization, OWASP API Top 10 #1)** 라고 합니다. 모든 단건 조회/수정/삭제에서 `userId === req.auth.userId` 또는 관리자 여부를 반드시 검증하십시오.

---

## 요약

- 비밀번호는 `argon2id`로 해싱하고, 로그인 실패 메시지는 통일해 사용자 열거를 방지합니다.
- **단기 Access JWT(15분) + HttpOnly/Secure/SameSite 쿠키 기반 Refresh Token(14일)** 조합이 실무 균형이 뛰어납니다.
- Refresh Token은 SHA-256 해시로 DB에 저장하고, 회전(Rotation) 및 재사용 탐지로 탈취 피해를 최소화합니다.
- `jose`의 `jwtVerify`에는 `algorithms`, `issuer`, `audience`를 반드시 명시합니다.
- 인가는 역할(`requireRole`)뿐 아니라 **리소스 소유권(BOLA 방지)** 까지 검증해야 합니다.

## 연습문제

1. `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me` 5개 엔드포인트를 하나의 `auth.router.ts`로 연결해 보세요.
2. 이미 회전된 구버전 Refresh Token을 다시 `POST /api/v1/auth/refresh`에 보냈을 때, `401` 응답과 함께 같은 `familyId`의 최신 토큰까지 모두 폐기되는지 확인해 보세요.
3. 사용자가 비밀번호를 변경(`PATCH /api/v1/auth/password`)할 때, 기존 모든 기기의 Refresh Token이 일괄 폐기되도록 구현해 보세요.

---

[◀ 이전: 9장. 트랜잭션과 마이그레이션](ch09-트랜잭션과마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 11장. 보안 모범 사례와 CORS·Helmet ▶](ch11-보안모범사례와CORS_Helmet.md)
