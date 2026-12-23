# 부록. 실무 치트시트 및 트러블슈팅 가이드

[◀ 이전: 18장. 실전 커머스 REST API 프로젝트](ch18-실전커머스REST_API프로젝트.md) | [📖 목차](00-목차.md)

이 부록은 Node.js 22 LTS + Express 5 + TypeScript 5.x 백엔드를 개발·운영할 때 빠르게 찾아볼 수 있는 **Express 5 마이그레이션 치트시트**, **HTTP 상태 코드 레퍼런스**, **자주 겪는 트러블슈팅 가이드**, **추천 학습 자료**를 제공합니다.

---

## 부록 A. Express 4 → Express 5 마이그레이션 치트시트

Express 5는 Node.js 18 이상을 요구하며(권장: Node.js 22 LTS), 오래된 비표준 API가 제거되고 `async` 에러 처리가 기본 내장되었습니다.

| 항목 | Express 4 | Express 5 | 마이그레이션 조치 |
| --- | --- | --- | --- |
| **`async` 에러 처리** | rejected Promise를 직접 `next(err)`로 전달 | 자동 포착되어 에러 미들웨어로 전달 | `express-async-handler` 등 래퍼 제거 가능 |
| **와일드카드 라우트** | `app.get('*', ...)` | `app.get('/{*splat}', ...)` | `path-to-regexp` v8 규칙에 맞게 명명된 파라미터 사용 |
| **선택적 파라미터** | `/users/:id?` | `/users{/:id}` | 중괄호 `{}` 문법으로 변경 |
| **쿼리 파서 기본값** | `extended` (`qs`) | `simple` (`URLSearchParams`) | 중첩 객체 쿼리가 필요하면 `app.set('query parser', 'extended')` 명시 |
| **`res.send(status, body)`** | deprecated(경고 후 동작) | 제거됨 | `res.status(status).send(body)` 사용 |
| **`res.redirect('back')`** | 지원 | 제거됨 | `res.redirect(req.get('Referrer') \|\| '/')` 사용 |
| **`req.host`** | 포트 번호 제외 | 포트 번호 포함 | 호스트명만 필요하면 `req.hostname` 사용 |
| **`req.param(name)`** | 지원 | 제거됨 | `req.params`, `req.query`, `req.body` 명시적 접근 |
| **`app.del()`** | deprecated | 제거됨 | `app.delete()` 사용 |

> [!TIP]
> Express 5에서 `app.get('*', ...)` 같은 기존 404/SPA 폴백 라우트를 그대로 두면 기동 시 `TypeError: Missing parameter name at 1: *` 에러가 발생합니다. `app.use(notFoundHandler)`처럼 경로 생략 미들웨어를 사용하거나 `/{*splat}` 문법으로 교체하세요.

---

## 부록 B. HTTP 상태 코드 레퍼런스

REST API에서 일관된 상태 코드를 사용하면 클라이언트 에러 처리와 관측 가능성(메트릭/로그) 품질이 크게 높아집니다.

### 2xx (성공)

| 코드 | 이름 | 실무 사용 시점 |
| --- | --- | --- |
| `200` | OK | 조회(`GET`), 수정(`PATCH`/`PUT`), 멱등성 키 재요청, 즉시 완료된 작업 |
| `201` | Created | 리소스 생성 성공(`POST`). 가능하면 `Location` 헤더 포함 |
| `202` | Accepted | 비동기 작업 접수(이메일 발송, 대용량 내보내기 큐 등록) |
| `204` | No Content | 삭제 성공(`DELETE`) 등 응답 본문이 없는 경우 |

### 4xx (클라이언트 오류)

| 코드 | 이름 | 실무 사용 시점 |
| --- | --- | --- |
| `400` | Bad Request | JSON 문법 오류, Zod 검증 실패 |
| `401` | Unauthorized | 인증 토큰 누락·만료·위조 (**인증 실패**) |
| `403` | Forbidden | 인증은 되었으나 권한 부족 (**인가 실패**, 예: 일반 사용자의 관리자 API 접근) |
| `404` | Not Found | 존재하지 않는 라우트 또는 리소스 |
| `409` | Conflict | 이메일 중복, 재고 부족, 상태 전이 충돌, 멱등성 키 충돌 |
| `413` | Content Too Large | 요청 본문(`express.json({ limit })`) 또는 업로드 파일 크기 초과 |
| `422` | Unprocessable Content | 문법은 맞으나 도메인 의미상 처리 불가(선택적으로 `400`과 구분 사용) |
| `429` | Too Many Requests | 레이트 리밋 초과 (`Retry-After` 헤더 권장) |

### 5xx (서버 오류)

| 코드 | 이름 | 실무 사용 시점 |
| --- | --- | --- |
| `500` | Internal Server Error | 예상치 못한 예외. 내부 스택 트레이스·SQL은 절대 클라이언트에 노출 금지 |
| `502` | Bad Gateway | 리버스 프록시/업스트림(Node.js `keepAliveTimeout` 불일치 등) 오류 |
| `503` | Service Unavailable | 종료 진행 중(`shutting_down`), DB/Redis 장애로 Readiness 실패 |
| `504` | Gateway Timeout | 외부 PG사·마이크로서비스 응답 지연 타임아웃 |

### RFC 9457 Problem Details 응답 템플릿

```json
{
  "type": "https://api.example.com/problems/insufficient-stock",
  "title": "재고 부족",
  "status": 409,
  "detail": "'무선 기계식 키보드' 상품의 재고가 부족합니다.",
  "instance": "/api/v1/orders",
  "code": "INSUFFICIENT_STOCK",
  "requestId": "8f3c1e2b-9a4d-4c11-b09e-2d1b6f0c9a01"
}
```

---

## 부록 C. 자주 겪는 트러블슈팅 가이드

### 1. Express 5 기동 시 `Missing parameter name at index 1: *`

- **원인**: `app.get('*', ...)` 또는 `router.all('*', ...)` 사용.
- **해결**: 404 핸들러는 경로 없는 `app.use(notFoundHandler)`로 변경하고, SPA 폴백 등은 `app.get('/{*splat}', ...)`로 수정합니다.

### 2. Docker 컨테이너에서 `SIGTERM` 시 우아한 종료가 안 되고 10초 뒤 강제 종료됨

- **원인**: `CMD ["npm", "start"]`를 사용하여 `npm`이 PID 1이 되면서 시그널이 `node`에 전달되지 않음.
- **해결**: `ENTRYPOINT ["/sbin/tini", "--"]`와 `CMD ["node", "./dist/server.js"]`를 직접 실행합니다.

### 3. 배포 직후 간헐적 `502 Bad Gateway` 발생

- **원인**: Node.js 기본 `keepAliveTimeout`(5초)이 로드밸런서(AWS ALB 등 60초)보다 짧아, 재사용하려는 커넥션을 Node.js가 먼저 닫음.
- **해결**: `server.keepAliveTimeout = 65_000; server.headersTimeout = 66_000;`으로 설정합니다.

### 4. Prisma `P2024: Timed out fetching a new connection from the connection pool`

- **원인**: 동시 요청 대비 DB 커넥션 풀 부족, 또는 트랜잭션 내부에서 느린 외부 HTTP 호출 수행.
- **해결**: `prisma.$transaction` 안에서는 DB 작업만 수행하고 외부 API 호출은 트랜잭션 밖으로 분리합니다. 필요 시 `DATABASE_URL`의 `connection_limit`을 조정하거나 PgBouncer를 도입합니다.

### 5. `TypeError: Cannot set properties of undefined` (CORS / `req.body`)

- **원인**: `express.json()` 미들웨어가 라우터보다 뒤에 등록되었거나, 클라이언트가 `Content-Type: application/json` 헤더를 누락함.
- **해결**: `app.use(express.json())`을 모든 API 라우터 앞에 등록하고, 프론트엔드 요청 헤더를 확인합니다.

### 6. Alpine 컨테이너에서 Prisma OpenSSL 오류

- **원인**: `node:22-alpine` 이미지에 OpenSSL 호환 라이브러리가 없거나 `binaryTargets`가 불일치.
- **해결**: `schema.prisma`의 `generator client`에 `binaryTargets = ["native", "linux-musl-openssl-3.0.x"]`를 추가하거나 Debian slim(`node:22-slim`) 이미지를 사용합니다.

---

## 부록 D. 추천 공식 문서 및 학습 자료

- **Node.js 22 LTS 공식 문서**: <https://nodejs.org/docs/latest-v22.x/api/>
- **Express 5 공식 마이그레이션 가이드**: <https://expressjs.com/en/guide/migrating-5.html>
- **TypeScript Handbook**: <https://www.typescriptlang.org/docs/handbook/intro.html>
- **Prisma ORM 공식 문서**: <https://www.prisma.io/docs>
- **Zod 공식 문서**: <https://zod.dev/>
- **Pino 구조화 로깅**: <https://getpino.io/>
- **OpenTelemetry JS 문서**: <https://opentelemetry.io/docs/languages/js/>
- **RFC 9457 (Problem Details for HTTP APIs)**: <https://datatracker.ietf.org/doc/html/rfc9457>
- **OWASP Cheat Sheet Series (Node.js Security)**: <https://cheatsheetseries.owasp.org/>

[◀ 이전: 18장. 실전 커머스 REST API 프로젝트](ch18-실전커머스REST_API프로젝트.md) | [📖 목차](00-목차.md)
