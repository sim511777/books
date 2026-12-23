# 14장. 실시간 통신: WebSocket과 SSE

[◀ 이전: 13장. 캐싱과 Redis, 레이트 리미팅](ch13-캐싱과Redis_레이트리미팅.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트: Vitest와 Supertest ▶](ch15-테스트_Vitest와Supertest.md)

---

REST API는 클라이언트가 요청해야만 서버가 응답할 수 있습니다. 하지만 주문 상태 변경 알림, 실시간 대시보드 지표, 채팅 메시지, AI 응답 스트리밍처럼 **서버가 먼저 데이터를 밀어주어야(Push)** 하는 요구사항에서는 단발성 요청만으로는 한계가 있습니다.

이 장에서는 실시간 통신 기술인 **SSE(Server-Sent Events)** 와 **WebSocket(`ws` / Socket.IO)** 의 차이를 비교하고, 각각을 Express 5 + TypeScript 서버에 안정적으로 통합하는 방법, 그리고 다중 서버 확장 시 필요한 Redis Pub/Sub 아키텍처를 다룹니다.

---

## 14.1 SSE vs WebSocket 비교

실시간 요구사항이라고 해서 무조건 WebSocket을 선택할 필요는 없습니다. 대부분의 알림·피드·AI 토큰 스트리밍은 **SSE**가 훨씬 단순하고 운영 부담이 적습니다.

| 항목 | SSE (Server-Sent Events) | WebSocket (`ws` / Socket.IO) |
| --- | --- | --- |
| **통신 방향** | 단방향 (서버 → 클라이언트) | 양방향 (Full-Duplex) |
| **프로토콜** | 표준 HTTP/1.1, HTTP/2 | `ws://` / `wss://` (HTTP Upgrade) |
| **자동 재연결** | 브라우저 `EventSource` 기본 지원 | `ws`는 직접 구현, Socket.IO는 기본 지원 |
| **프록시/방화벽 친화성** | 매우 높음 (일반 HTTP 스트림) | Upgrade 헤더 허용 설정 필요 |
| **인증 전달** | 쿠키 기본 포함 (`fetch` 기반 SSE는 헤더 가능) | 핸드셰이크 시 쿠키/쿼리/첫 메시지 |
| **바이너리 전송** | 텍스트(UTF-8) 전용 | 텍스트 + 바이너리 지원 |
| **적합한 사례** | 주문 알림, 로그 스트림, AI 스트리밍 | 채팅, 협업 에디터, 멀티플레이어 게임 |

---

## 14.2 SSE(Server-Sent Events) 구현하기

SSE 응답은 `Content-Type: text/event-stream` 헤더를 내려주고, 각 이벤트를 `event:`, `id:`, `data:` 형식의 텍스트 라인과 빈 줄(`\n\n`)로 구분해 전송합니다.

### SSE 연결 관리 허브

클라이언트 연결을 `Map<userId, Set<Response>>` 형태로 관리하면 한 사용자가 여러 브라우저 탭을 열어도 모든 탭에 알림을 전달할 수 있습니다. 또한 Nginx나 클라우드 로드밸런서가 유휴 연결을 끊지 않도록 주기적인 **Heartbeat(주석 라인 `: ping\n\n`)** 를 보냅니다.

```typescript
// src/realtime/sse-hub.ts
import type { Response } from "express";

export interface SseEvent<T = unknown> {
  id?: string;
  event?: string;
  data: T;
}

class SseHub {
  private readonly clients = new Map<string, Set<Response>>();

  addClient(userId: string, res: Response): void {
    let userSet = this.clients.get(userId);
    if (!userSet) {
      userSet = new Set();
      this.clients.set(userId, userSet);
    }
    userSet.add(res);
  }

  removeClient(userId: string, res: Response): void {
    const userSet = this.clients.get(userId);
    if (!userSet) return;
    userSet.delete(res);
    if (userSet.size === 0) {
      this.clients.delete(userId);
    }
  }

  sendToUser<T>(userId: string, payload: SseEvent<T>): number {
    const userSet = this.clients.get(userId);
    if (!userSet) return 0;

    const frame = this.formatEvent(payload);
    for (const res of userSet) {
      res.write(frame);
    }
    return userSet.size;
  }

  broadcast<T>(payload: SseEvent<T>): void {
    const frame = this.formatEvent(payload);
    for (const userSet of this.clients.values()) {
      for (const res of userSet) {
        res.write(frame);
      }
    }
  }

  private formatEvent<T>(payload: SseEvent<T>): string {
    const lines: string[] = [];
    if (payload.id) lines.push(`id: ${payload.id}`);
    if (payload.event) lines.push(`event: ${payload.event}`);
    lines.push(`data: ${JSON.stringify(payload.data)}`);
    return `${lines.join("\n")}\n\n`;
  }
}

export const sseHub = new SseHub();
```

### Express 5 SSE 라우터

```typescript
// src/routes/events.routes.ts
import { Router, type Request, type Response } from "express";
import { sseHub } from "../realtime/sse-hub.js";

const router = Router();

router.get("/events/stream", (req: Request, res: Response) => {
  const userId = String(req.query.userId ?? "guest");

  // SSE 필수 헤더
  res.setHeader("Content-Type", "text/event-stream; charset=utf-8");
  res.setHeader("Cache-Control", "no-cache, no-transform");
  res.setHeader("Connection", "keep-alive");
  // Nginx 리버스 프록시 버퍼링 비활성화
  res.setHeader("X-Accel-Buffering", "no");
  res.flushHeaders();

  // 클라이언트 재연결 시 참고할 Last-Event-ID 확인 가능
  const lastEventId = req.headers["last-event-id"];
  if (lastEventId) {
    console.info(`[sse] reconnected user=${userId} lastEventId=${lastEventId}`);
  }

  sseHub.addClient(userId, res);
  sseHub.sendToUser(userId, {
    event: "connected",
    data: { message: "실시간 알림 채널에 연결되었습니다." },
  });

  // 25초마다 keep-alive 주석 전송
  const heartbeat = setInterval(() => {
    res.write(": ping\n\n");
  }, 25_000);

  req.on("close", () => {
    clearInterval(heartbeat);
    sseHub.removeClient(userId, res);
  });
});

// 테스트용 이벤트 발행 엔드포인트
router.post("/events/notify", (req: Request, res: Response) => {
  const { userId, title, body } = req.body as {
    userId: string;
    title: string;
    body: string;
  };

  const delivered = sseHub.sendToUser(userId, {
    id: `${Date.now()}`,
    event: "notification",
    data: { title, body, sentAt: new Date().toISOString() },
  });

  res.status(202).json({ delivered });
});

export default router;
```

### `curl`로 실시간 수신 확인

```bash
curl -N "http://localhost:3000/api/events/stream?userId=u1"
```

```text
event: connected
data: {"message":"실시간 알림 채널에 연결되었습니다."}

event: notification
id: 1735000123456
data: {"title":"주문 접수","body":"주문 #1024가 접수되었습니다.","sentAt":"2026-12-23T21:25:00.000Z"}

: ping
```

> **주의**: `compression` 미들웨어를 전역으로 사용하면 SSE 응답이 버퍼에 갇혀 실시간으로 내려오지 않을 수 있습니다. `Cache-Control: no-transform` 헤더를 붙이거나 `/events/stream` 경로를 압축 대상에서 제외하세요.

---

## 14.3 WebSocket 서버 구현하기 (Socket.IO)

양방향 채팅, 방(Room) 단위 브로드캐스팅, 자동 재연결, 그리고 ACK(수신 확인)가 필요하다면 `socket.io`가 강력한 선택지입니다. 가벼운 표준 프로토콜만 필요하다면 `ws` 패키지를 직접 붙여 사용할 수도 있습니다.

### 설치

```bash
npm install socket.io
```

### HTTP 서버에 Express 5와 Socket.IO 연결

Express의 `app.listen()`을 직접 호출하는 대신 Node.js `http.createServer(app)`을 명시적으로 생성해 Socket.IO에 넘깁니다.

```typescript
// src/realtime/socket.ts
import type { Server as HttpServer } from "node:http";
import { Server } from "socket.io";
import { z } from "zod";

const chatMessageSchema = z.object({
  roomId: z.string().min(1).max(64),
  text: z.string().trim().min(1).max(1000),
});

export function createSocketServer(httpServer: HttpServer): Server {
  const io = new Server(httpServer, {
    cors: {
      origin: process.env.ALLOWED_ORIGINS?.split(",") ?? ["http://localhost:5173"],
      credentials: true,
    },
    pingInterval: 25_000,
    pingTimeout: 20_000,
  });

  // 핸드셰이크 인증 미들웨어
  io.use((socket, next) => {
    const token = socket.handshake.auth?.token;
    if (typeof token !== "string" || !token.startsWith("demo-")) {
      next(new Error("UNAUTHORIZED"));
      return;
    }
    // 실제 서비스에서는 JWT verify 후 userId, role 주입
    socket.data.userId = token.replace("demo-", "");
    next();
  });

  io.on("connection", (socket) => {
    const userId = socket.data.userId as string;
    console.info(`[ws] connected socket=${socket.id} user=${userId}`);

    socket.on("room:join", (roomId: string) => {
      if (typeof roomId !== "string" || roomId.length > 64) return;
      socket.join(roomId);
      socket.to(roomId).emit("room:system", {
        message: `${userId}님이 입장했습니다.`,
      });
    });

    socket.on("chat:send", (rawPayload: unknown, ack?: (res: { ok: boolean }) => void) => {
      const parsed = chatMessageSchema.safeParse(rawPayload);
      if (!parsed.success) {
        ack?.({ ok: false });
        return;
      }

      const { roomId, text } = parsed.data;
      io.to(roomId).emit("chat:message", {
        senderId: userId,
        text,
        sentAt: new Date().toISOString(),
      });
      ack?.({ ok: true });
    });

    socket.on("disconnect", (reason) => {
      console.info(`[ws] disconnected socket=${socket.id} reason=${reason}`);
    });
  });

  return io;
}
```

### 서버 부트스트랩 (`src/server.ts`)

```typescript
// src/server.ts
import http from "node:http";
import { createApp } from "./app.js";
import { createSocketServer } from "./realtime/socket.js";

const PORT = Number(process.env.PORT ?? 3000);
const app = createApp();
const httpServer = http.createServer(app);
const io = createSocketServer(httpServer);

httpServer.listen(PORT, () => {
  console.info(`Server listening on http://localhost:${PORT}`);
});

function shutdown() {
  io.close(() => {
    httpServer.close(() => {
      process.exit(0);
    });
  });
}

process.on("SIGINT", shutdown);
process.on("SIGTERM", shutdown);
```

> **팁**: 소켓 이벤트 페이로드도 REST API와 마찬가지로 신뢰할 수 없는 외부 입력입니다. 모든 수신 이벤트에 `zod` 스키마 검증을 적용하세요.

---

## 14.4 다중 서버 확장: Redis Pub/Sub 아키텍처

서버 인스턴스가 2대 이상으로 늘어나면, 사용자 A는 서버 1에 연결되어 있고 사용자 B는 서버 2에 연결되는 상황이 생깁니다. 이때 서버 1이 메모리 내부의 `clients` Map만 조회하면 사용자 B에게 메시지를 보낼 수 없습니다.

```mermaid
flowchart LR
    U1["사용자 A"] <--> S1["Express + WS #1"]
    U2["사용자 B"] <--> S2["Express + WS #2"]
    S1 <--> R["Redis Pub/Sub"]
    S2 <--> R
```

- **Socket.IO 환경**: `@socket.io/redis-adapter`를 붙이면 `io.to(roomId).emit(...)` 호출만으로 모든 인스턴스의 연결된 클라이언트에게 자동 전파됩니다.
- **SSE 환경**: 별도의 `subscriber = redis.duplicate()` 연결로 채널을 구독하고, 메시지를 수신하면 로컬 `sseHub.sendToUser()`를 호출합니다.

> **주의**: Redis 클라이언트가 한 번 `SUBSCRIBE` 모드에 들어가면 일반 `GET`/`SET` 명령을 실행할 수 없습니다. 반드시 `redis.duplicate()`로 구독 전용 커넥션을 분리하세요.

---

## 14.5 자주 하는 실수와 모범 사례

| 실수 | 결과 | 해결책 |
| --- | --- | --- |
| `close` 이벤트에서 타이머/Map 미정리 | 메모리 누수와 `ERR_STREAM_WRITE_AFTER_END` | `req.on("close")`에서 `clearInterval` 및 `removeClient` 필수 |
| HTTP와 WS를 별도 CORS 정책으로 방치 | 운영 도메인에서 WS 핸드셰이크 실패 | `ALLOWED_ORIGINS` 환경 변수를 공통으로 참조 |
| 인증 없이 WS 연결 허용 | 타인의 방 구독 및 스푸핑 | `io.use()` 미들웨어에서 토큰 검증 + 방 입장 시 권한 검사 |
| 소켓 서버와 REST API를 단일 서버 메모리에만 의존 | 오토스케일링 시 메시지 유실 | Redis Adapter 또는 Redis Pub/Sub 연동 |

---

## 요약

- 서버 → 클라이언트 단방향 알림과 스트리밍에는 HTTP 표준 기반인 **SSE**가 가장 단순하고 안정적입니다.
- SSE 응답에는 `text/event-stream`, `no-cache, no-transform`, `X-Accel-Buffering: no`, 주기적 Heartbeat, 그리고 `close` 시 정리가 필수입니다.
- 양방향 실시간 통신에는 `http.createServer(app)`에 **Socket.IO**를 연결하고, 핸드셰이크 인증과 `zod` 기반 이벤트 페이로드 검증을 적용합니다.
- 수평 확장 환경에서는 Redis Pub/Sub(또는 `@socket.io/redis-adapter`)로 모든 인스턴스 간 메시지를 동기화합니다.

## 연습문제

1. **주문 상태 실시간 알림**: `PATCH /api/orders/:id/status`로 주문 상태가 바뀔 때, SSE를 통해 해당 주문을 생성한 사용자에게만 `order:status_changed` 이벤트를 발행하는 흐름을 구현하세요.
2. **Last-Event-ID 재전송**: 최근 100개의 이벤트를 메모리에 링 버퍼(Ring Buffer)로 보관하고, 클라이언트가 `Last-Event-ID` 헤더를 보내며 재연결하면 누락된 이벤트만 순서대로 다시 내려주는 로직을 SSE 라우터에 추가하세요.
3. **Socket.IO 방 권한 검사**: `room:join` 이벤트 시 사용자가 해당 채팅방의 멤버인지 DB에서 검증하고, 권한이 없으면 에러 ACK를 반환하도록 수정하세요.

---

[◀ 이전: 13장. 캐싱과 Redis, 레이트 리미팅](ch13-캐싱과Redis_레이트리미팅.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트: Vitest와 Supertest ▶](ch15-테스트_Vitest와Supertest.md)
