# 1장. Node.js와 Express 개요

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. TypeScript 프로젝트 셋업 ▶](ch02-TypeScript프로젝트셋업.md)

---

## 이 장에서 배우는 것

- Node.js의 내부 구성(V8 엔진, libuv, 이벤트 루프)과 논블로킹 I/O 모델의 원리
- Node.js 22 LTS가 백엔드 서버 개발에 적합한 이유와 주요 기능
- Node.js 내장 `http` 모듈과 Express 5의 역할 차이
- Express 4에서 Express 5로 넘어오면서 달라진 핵심 변경 사항
- Express 5 + Node.js 22 환경에서 첫 HTTP API 서버를 작성하고 실행하는 방법

---

## 1.1 Node.js란 무엇인가?

**Node.js**는 Chrome의 **V8 JavaScript 엔진** 위에서 동작하는 크로스 플랫폼 JavaScript 런타임입니다. 브라우저 내부에만 머물던 JavaScript를 서버, CLI 도구, 빌드 시스템, 데스크톱 앱 영역으로 확장했으며, 특히 **높은 동시성의 I/O 중심 웹 서비스**에서 강점을 발휘합니다.

Node.js의 핵심 아키텍처는 크게 세 계층으로 나눌 수 있습니다.

| 계층 | 역할 | 특징 |
|------|------|------|
| **V8 엔진** | JavaScript 코드를 기계어로 컴파일하고 실행 | JIT 컴파일, 가비지 컬렉션, 최신 ECMAScript 지원 |
| **libuv** | 이벤트 루프, 비동기 I/O, 스레드 풀 제공 | Linux `epoll`, macOS `kqueue`, Windows `IOCP` 추상화 |
| **Node.js 바인딩 & 표준 API** | `node:http`, `node:fs`, `node:crypto`, `fetch` 등 제공 | C++ 네이티브 모듈과 JS 코드의 연결 계층 |

### 이벤트 루프와 논블로킹 I/O

전통적인 스레드 기반 웹 서버는 요청 하나당 스레드 하나를 할당해 DB 조회나 파일 읽기를 기다리는 동안 스레드가 유휴(idle) 상태로 메모리를 점유합니다. 반면 Node.js는 **단일 메인 스레드**에서 JavaScript 코드를 실행하되, 시간이 걸리는 I/O 작업은 OS 커널 또는 **libuv 스레드 풀(기본 4개)**에 위임합니다. 작업이 완료되면 콜백이 큐에 등록되고, 이벤트 루프가 콜 스택이 비었을 때 이를 꺼내 실행합니다.

![Node.js 이벤트 루프 아키텍처](images/nodejs-event-loop.svg)

그림에서 볼 수 있듯이 이벤트 루프는 한 바퀴(tick)를 돌며 다음 다섯 가지 주요 단계를 거칩니다.

1. **timers**: `setTimeout()`, `setInterval()`에 등록된 지연 시간이 만료된 콜백을 실행합니다.
2. **pending callbacks**: 이전 루프에서 지연된 시스템 수준 I/O 오류 콜백을 처리합니다.
3. **poll**: 새로운 I/O 이벤트를 대기하고, 완료된 I/O 콜백을 가져와 실행합니다.
4. **check**: `poll` 단계 직후 `setImmediate()` 콜백을 실행합니다.
5. **close callbacks**: `socket.on('close', ...)`처럼 리소스 종료 정리 콜백을 실행합니다.

그리고 **모든 단계가 다음 단계로 넘어가기 전에 마이크로태스크 큐(`process.nextTick` → `Promise`/`queueMicrotask`)를 완전히 비웁니다.** 이 실행 순서를 이해해야 비동기 API에서 발생하는 미묘한 타이밍 버그를 예방할 수 있습니다. (심화 내용은 [7장. 비동기 처리와 이벤트 루프](ch07-비동기처리와이벤트루프.md)에서 다룹니다.)

> [!WARNING]
> Node.js의 "싱글 스레드" 모델에서는 **CPU 집약적인 동기 작업**(대용량 JSON 파싱, 복잡한 이미지 변환, 비밀번호 해싱의 동기 버전 등)이 메인 스레드를 막으면 **모든 사용자의 HTTP 요청 응답이 지연**됩니다. 이런 작업은 비동기 API, libuv 스레드 풀, 또는 `worker_threads`로 분리해야 합니다.

### Node.js가 잘 맞는 워크로드 vs 주의할 워크로드

| 구분 | 적합한 워크로드 | 주의/분리가 필요한 워크로드 |
|------|-----------------|------------------------------|
| 예시 | REST/GraphQL API, BFF(Backend For Frontend), 실시간 채팅·알림(WebSocket/SSE), API 게이트웨이, 스트리밍 프록시 | 영상 인코딩, 대규모 수치 해석, 대용량 동기 압축/암호화, 머신러닝 추론 |
| 전략 | 단일 이벤트 루프와 비동기 I/O만으로 높은 처리량 달성 | 별도 워커 서비스, `worker_threads`, 메시지 큐(Worker)로 오프로드 |

---

## 1.2 Node.js 22 LTS 주요 특징

프로덕션 서버는 안정적인 장기 지원 버전인 **LTS(Long-Term Support)**를 사용하는 것이 원칙입니다. 이 책은 **Node.js 22 LTS**를 기준으로 작성합니다.

백엔드 실무에서 바로 체감되는 Node.js 22 LTS의 주요 기능은 다음과 같습니다.

1. **표준 `node:` 프리픽스 모듈**: `import http from 'node:http'`처럼 내장 모듈을 명확히 구분해 서드파티 패키지와의 이름 충돌을 방지합니다.
2. **내장 Web API**: 별도 라이브러리 없이 `fetch()`, `AbortController`, `WebSocket` 클라이언트, `crypto.randomUUID()`, `structuredClone()`을 사용할 수 있습니다.
3. **내장 테스트 러너(`node:test`)와 감시 모드(`node --watch`)**: 개발 시 `nodemon` 없이도 파일 변경 감지가 가능하며, 간단한 단위 테스트는 내장 러너로 즉시 실행할 수 있습니다.
4. **내장 환경 변수 파일 로딩(`--env-file`)**: `node --env-file=.env server.js`처럼 기본적인 `.env` 로딩을 런타임이 직접 지원합니다.
5. **향상된 ESM/CJS 호환성 및 V8 성능 개선**: 최신 JavaScript 문법과 더 빠른 실행 성능을 제공합니다.

터미널에서 현재 설치된 Node.js 버전을 확인해 봅시다.

```bash
node -v
npm -v
```

실행 예시:

```text
v22.14.0
10.9.2
```

---

## 1.3 내장 `node:http` 모듈과 Express의 역할 차이

Node.js의 내장 `node:http` 모듈만으로도 웹 서버를 띄울 수 있습니다. 직접 코드를 비교해 보면 왜 실무에서 Express를 쓰는지 한눈에 드러납니다.

```javascript
// raw-http-server.mjs (Node.js 내장 http 모듈만 사용)
import http from 'node:http';

const server = http.createServer((req, res) => {
  const url = new URL(req.url ?? '/', `http://${req.headers.host}`);

  if (req.method === 'GET' && url.pathname === '/health') {
    res.writeHead(200, { 'Content-Type': 'application/json; charset=utf-8' });
    res.end(JSON.stringify({ status: 'ok' }));
    return;
  }

  if (req.method === 'POST' && url.pathname === '/users') {
    let body = '';
    req.on('data', (chunk) => {
      body += chunk;
    });
    req.on('end', () => {
      try {
        const parsed = JSON.parse(body);
        res.writeHead(201, { 'Content-Type': 'application/json; charset=utf-8' });
        res.end(JSON.stringify({ created: true, user: parsed }));
      } catch {
        res.writeHead(400, { 'Content-Type': 'application/json; charset=utf-8' });
        res.end(JSON.stringify({ error: '잘못된 JSON 형식입니다.' }));
      }
    });
    return;
  }

  res.writeHead(404, { 'Content-Type': 'application/json; charset=utf-8' });
  res.end(JSON.stringify({ error: 'Not Found' }));
});

server.listen(3000, () => {
  console.log('Raw HTTP server listening on http://localhost:3000');
});
```

위 코드는 엔드포인트가 단 두 개인데도 URL 파싱, HTTP 메서드 분기, 스트림 청크 수집, JSON 파싱 예외 처리, 헤더 설정을 매번 손으로 작성해야 합니다. **Express**는 이 위에 다음과 같은 핵심 추상화를 얇고 유연하게 제공합니다.

- **라우팅**: HTTP 메서드와 경로 패턴(`/users/:id`)을 선언적으로 매핑
- **미들웨어 파이프라인**: 보안 헤더, CORS, 로깅, 인증, 요청 파싱을 조립식 함수로 분리
- **요청/응답 헬퍼**: `req.params`, `req.query`, `req.body`, `res.status()`, `res.json()` 제공
- **중앙 집중식 에러 처리**: 4인자 에러 미들웨어(`(err, req, res, next)`)로 일관된 에러 응답 반환

---

## 1.4 Express 5의 핵심 변경 사항

Express 5는 오랜 기간 베타를 거쳐 정식 릴리스되었으며, Express 4 시절의 고질적인 불편함과 잠재적 위험 요소를 정리했습니다. 새 프로젝트라면 **Express 5**를 기본 선택으로 삼는 것이 합리적입니다.

| 항목 | Express 4 | Express 5 | 실무 영향 |
|------|-----------|-----------|-----------|
| **비동기(`async`) 에러 처리** | `rejected Promise`가 잡히지 않아 프로세스 충돌 위험 (`try/catch` 또는 래퍼 필수) | **`rejected Promise`를 자동으로 `next(err)`로 전달** | `express-async-errors` 같은 보조 패키지 불필요 |
| **경로 매칭 (`path-to-regexp`)** | `*`, `/:id?`, 정규식 패턴 등 느슨한 문법 허용 | **v8 도입으로 문법 엄격화**: 와일드카드는 `/*splat`, 선택적 파라미터는 `/{:id}` 형태 사용 | 기존 `app.get('*', ...)` 코드 마이그레이션 필요 |
| **`req.query` 속성** | 요청 객체의 일반 프로퍼티 (재할당 가능) | **getter로 변경**되어 직접 덮어쓰기 불가 | 쿼리 변환 시 `res.locals` 등 별도 저장소 사용 |
| **지원 Node.js 버전** | 구형 Node 버전 광범위 지원 | **Node.js 18+** (권장: 22 LTS) | 최신 런타임 API 적극 활용 가능 |
| **상태 코드 검증** | 잘못된 상태 코드가 조용히 통과되기도 함 | 유효하지 않은 상태 코드에 대해 오류 발생 | 응답 버그를 초기에 발견 |
| **레거시 API 정리** | `res.sendfile`, `app.del`, `req.param()` 등 잔존 | 제거됨 (`res.sendFile`, `app.delete` 사용) | 코드 일관성과 예측 가능성 향상 |

> [!IMPORTANT]
> Express 5에서 가장 자주 마주치는 호환성 오류는 **404 캐치올(catch-all) 라우트**입니다.
> Express 4에서는 `app.get('*', handler)`를 썼지만, Express 5에서는 **이름 있는 와일드카드**인 `app.get('/{*splat}', handler)`를 사용하거나, 경로를 생략한 미들웨어 `app.use((req, res) => ...)`로 처리해야 합니다.

### Express vs 다른 Node.js 프레임워크

백엔드 프로젝트를 시작할 때 자주 비교되는 프레임워크들의 특징입니다.

| 프레임워크 | 철학 및 강점 | 적합한 상황 |
|------------|--------------|-------------|
| **Express 5** | 최소주의, 압도적인 생태계, 낮은 학습 곡선, 높은 자유도 | 팀 표준 아키텍처를 직접 설계하거나, 널리 검증된 미들웨어가 필요한 경우 |
| **Fastify** | 스키마 기반 고속 직렬화, 플러그인 캡슐화, 내장 로거(Pino) | 극한의 HTTP 처리량과 내장 검증/직렬화가 최우선인 서비스 |
| **NestJS** | Angular 스타일 DI·모듈 아키텍처 (내부에 Express/Fastify 선택 가능) | 대규모 조직에서 강한 구조적 규약과 데코레이터 기반 설계가 필요한 경우 |
| **Hono** | 웹 표준 API 기반, 초경량, 멀티 런타임(Node, Deno, Cloudflare Workers) | 엣지 런타임 배포 또는 초경량 API 서버 |

이 책에서 **Express 5**를 선택한 이유는, 추상화 뒤에 숨겨진 HTTP 요청 파이프라인·미들웨어·비동기 에러 처리·보안·테스트의 원리를 가장 투명하게 이해할 수 있기 때문입니다. 여기서 익힌 구조와 원칙은 Fastify나 NestJS를 사용할 때도 그대로 자산이 됩니다.

---

## 1.5 첫 Express 5 서버 작성 및 실행

본격적인 TypeScript 프로젝트 셋업([2장](ch02-TypeScript프로젝트셋업.md))에 앞서, 순수 Node.js 22 ESM 환경에서 Express 5가 어떻게 동작하는지 빠르게 확인해 봅시다.

### 1단계: 프로젝트 폴더 생성 및 패키지 설치

```bash
mkdir express5-quickstart
cd express5-quickstart
npm init -y
npm pkg set type="module"
npm install express@^5.1.0
```

`package.json`에 `"type": "module"`을 설정하면 `.js` 파일이 기본적으로 ES Modules(`import`/`export`)로 해석됩니다.

### 2단계: 서버 코드 작성 (`server.js`)

```javascript
// server.js
import express from 'express';

const app = express();
const PORT = Number(process.env.PORT ?? 3000);

// JSON 요청 본문 파싱 미들웨어
app.use(express.json());

// 기본 헬스체크 라우트
app.get('/health', (_req, res) => {
  res.json({
    status: 'ok',
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
  });
});

// Express 5의 자동 비동기 에러 전파 확인용 라우트
app.get('/async-error', async (_req, _res) => {
  await Promise.resolve();
  throw new Error('비동기 핸들러에서 발생한 테스트 오류');
});

// 404 처리 (경로 없는 미들웨어 사용)
app.use((req, res) => {
  res.status(404).json({
    error: 'Not Found',
    path: req.originalUrl,
  });
});

// 전역 에러 처리 미들웨어 (인자 4개 필수)
app.use((err, _req, res, _next) => {
  console.error('[ERROR]', err.message);
  res.status(500).json({
    error: 'Internal Server Error',
    message: err.message,
  });
});

app.listen(PORT, () => {
  console.log(`Express 5 server running at http://localhost:${PORT}`);
});
```

### 3단계: 실행 및 요청 테스트

Node.js 22의 내장 `--watch` 옵션으로 서버를 실행합니다.

```bash
node --watch server.js
```

실행 출력:

```text
Express 5 server running at http://localhost:3000
```

새 터미널에서 `curl`로 각 엔드포인트를 호출해 봅니다.

```bash
curl -s http://localhost:3000/health
curl -i -s http://localhost:3000/async-error
curl -i -s http://localhost:3000/does-not-exist
```

응답 예시:

```json
{"status":"ok","uptime":4.821,"timestamp":"2026-12-23T21:25:00.123Z"}
```

```text
HTTP/1.1 500 Internal Server Error
Content-Type: application/json; charset=utf-8

{"error":"Internal Server Error","message":"비동기 핸들러에서 발생한 테스트 오류"}
```

주목할 점은 `/async-error` 핸들러에 **`try/catch`가 전혀 없는데도** 서버가 죽지 않고 전역 에러 미들웨어로 제어권이 넘어왔다는 것입니다. 이것이 Express 5가 실무 백엔드 코드의 가독성과 안정성을 크게 높여 주는 이유입니다.

---

## 요약

- Node.js는 **V8 엔진**과 **libuv 이벤트 루프**를 결합해 단일 메인 스레드 위에서 높은 동시성의 논블로킹 I/O 서버를 구현합니다.
- 이벤트 루프는 `timers → pending callbacks → poll → check → close callbacks` 단계를 순회하며, 단계 전환마다 마이크로태스크 큐(`nextTick` → `Promise`)를 먼저 비웁니다.
- **CPU 집약적 동기 작업**은 이벤트 루프를 블로킹하므로 비동기 API나 워커로 분리해야 합니다.
- **Express 5**는 `async` 핸들러의 rejected Promise 자동 전파, 엄격한 `path-to-regexp` v8 라우팅, `req.query` getter화 등 현대적인 개선을 제공합니다.

## 연습문제

1. **이벤트 루프 예측**: 아래 코드의 `console.log` 출력 순서를 실행 전에 예측하고, 직접 Node.js로 실행해 이유를 설명해 보세요.
   ```javascript
   console.log('1: sync start');
   setTimeout(() => console.log('2: timeout'), 0);
   setImmediate(() => console.log('3: immediate'));
   Promise.resolve().then(() => console.log('4: promise'));
   process.nextTick(() => console.log('5: nextTick'));
   console.log('6: sync end');
   ```
2. **Express 5 라우팅 실험**: 위 `server.js`에 `GET /hello/:name` 라우트를 추가해 `{ message: "안녕하세요, <name>님!" }` JSON을 반환하도록 수정하고, `curl`로 한글 이름(`encodeURIComponent` 적용)을 테스트해 보세요.
3. **와일드카드 문법 확인**: Express 4 스타일의 `app.get('*', ...)`를 Express 5에서 실행했을 때 발생하는 오류 메시지를 직접 확인한 뒤, 올바른 404 처리 방식으로 수정해 보세요.
4. **응답 헤더 점검**: `curl -i http://localhost:3000/health` 출력에서 `X-Powered-By` 헤더가 포함되어 있는지 확인하고, 왜 프로덕션 환경에서 이를 비활성화(`app.disable('x-powered-by')`)하는 것이 좋은지 정리해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. TypeScript 프로젝트 셋업 ▶](ch02-TypeScript프로젝트셋업.md)
