# 13장. WebSocket과 SSE

[◀ 이전: 12장. 파일 업로드와 백그라운드 작업](ch12-파일업로드와백그라운드작업.md) | [📖 목차](00-목차.md) | [다음: 14장. Redis 캐싱과 레이트 리미팅 ▶](ch14-Redis캐싱과레이트리미팅.md)

---

일반적인 HTTP 요청-응답 모델은 클라이언트가 먼저 요청해야만 서버가 데이터를 보낼 수 있습니다. 하지만 실시간 채팅, 대시보드 지표 갱신, 알림 피드, 그리고 LLM 토큰 스트리밍처럼 서버가 능동적으로 데이터를 밀어주어야(Push) 하는 서비스에서는 **WebSocket** 또는 **Server-Sent Events(SSE)**가 필요합니다.

이 장에서는 두 프로토콜의 차이와 선택 기준을 정리하고, FastAPI에서 룸 기반 WebSocket `ConnectionManager`, Redis Pub/Sub 스케일아웃 구조, 그리고 `StreamingResponse` 기반의 LLM 토큰 SSE 스트리밍을 직접 구현합니다.

---

## 13.1 실시간 통신 방식 비교

| 비교 항목 | Polling / Long Polling | **SSE (Server-Sent Events)** | **WebSocket** |
| --- | --- | --- | --- |
| 통신 방향 | 클라이언트 → 서버 요청 반복 | **단방향 (서버 → 클라이언트)** | **양방향 (Full-Duplex)** |
| 프로토콜 | HTTP/1.1, HTTP/2 | HTTP/1.1, HTTP/2 (`text/event-stream`) | WS / WSS (HTTP Upgrade 핸드셰이크) |
| 자동 재연결 | 직접 구현 | 브라우저 `EventSource` 기본 지원 | 직접 구현 (백오프 필요) |
| 데이터 형식 | 텍스트 / 바이너리 | UTF-8 텍스트 | 텍스트 / 바이너리 |
| 방화벽·프록시 호환 | 매우 좋음 | 좋음 (일반 HTTP) | 일부 프록시 설정 필요 |
| 대표 사용처 | 레거시 호환 | **LLM 스트리밍**, 알림, 로그 테일링 | 채팅, 협업 에디터, 실시간 게임 |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as FastAPI Server

    Note over C,S: SSE (단방향 스트림)
    C->>S: GET /chat/stream (Accept: text/event-stream)
    S-->>C: data: 안녕\n\n
    S-->>C: data: 하세요\n\n
    S-->>C: event: done\ndata: [DONE]\n\n

    Note over C,S: WebSocket (양방향)
    C->>S: HTTP Upgrade: websocket
    S-->>C: 101 Switching Protocols
    C->>S: {"type": "msg", "text": "Hi"}
    S-->>C: {"from": "alice", "text": "Hi"}
    S-->>C: {"from": "bob", "text": "Hello!"}
```

> [!TIP]
> 서버에서 클라이언트로 데이터를 밀어주기만 하면 된다면(예: AI 응답 스트리밍, 진행률 바, 알림) WebSocket보다 훨씬 단순하고 HTTP/2 멀티플렉싱 이점을 누릴 수 있는 **SSE**를 우선 검토하세요.

---

## 13.2 WebSocket 기초와 연결 인증

FastAPI는 Starlette의 WebSocket 구현을 그대로 노출하며, `Depends`, 경로 파라미터, 쿼리 파라미터, 쿠키 등 기존 의존성 시스템을 그대로 활용할 수 있습니다.

주의할 점은 브라우저의 표준 `WebSocket` API는 커스텀 `Authorization` 헤더를 직접 설정할 수 없다는 것입니다. 따라서 실무에서는 보통 다음 중 하나를 사용합니다.

1. `HttpOnly` 세션/JWT 쿠키 사용
2. 짧은 만료 시간을 가진 일회성 티켓(Query Parameter `?token=...`) 전달
3. `Sec-WebSocket-Protocol` 서브프로토콜 헤더 활용

```python
# app/routers/ws_basic.py
from fastapi import APIRouter, Query, WebSocket, WebSocketDisconnect, status

router = APIRouter(tags=["websocket"])


async def verify_ws_token(token: str) -> str | None:
    """실무에서는 JWT 검증 또는 Redis 일회성 티켓 조회로 대체합니다."""
    if token.startswith("valid-"):
        return token.removeprefix("valid-")
    return None


@router.websocket("/ws/echo")
async def websocket_echo(
    websocket: WebSocket,
    token: str = Query(...),
):
    username = await verify_ws_token(token)
    if username is None:
        # accept() 이전에 닫거나 커스텀 코드(4401)로 즉시 거부
        await websocket.close(code=status.WS_1008_POLICY_VIOLATION, reason="Unauthorized")
        return

    await websocket.accept()
    await websocket.send_json({"system": f"{username}님, 연결되었습니다."})

    try:
        while True:
            payload = await websocket.receive_json()
            await websocket.send_json({"sender": username, "echo": payload})
    except WebSocketDisconnect:
        # 클라이언트가 정상/비정상 종료하면 이 예외로 빠져나옴
        pass
```

---

## 13.3 룸 기반 `ConnectionManager` 구현

다중 사용자 채팅이나 실시간 대시보드는 연결을 안전하게 관리하고, 끊어진 소켓을 정리하며, 룸(채널) 단위로 메시지를 브로드캐스트하는 매니저 클래스가 필요합니다.

```python
# app/services/ws_manager.py
import asyncio
import logging
from collections import defaultdict
from fastapi import WebSocket

logger = logging.getLogger(__name__)


class ConnectionManager:
    """룸(room_id) 단위로 WebSocket 연결을 관리하는 인메모리 매니저."""

    def __init__(self) -> None:
        self._rooms: dict[str, set[WebSocket]] = defaultdict(set)
        self._lock = asyncio.Lock()

    async def connect(self, room_id: str, websocket: WebSocket) -> None:
        await websocket.accept()
        async with self._lock:
            self._rooms[room_id].add(websocket)
        logger.info("WS connected room=%s total=%d", room_id, len(self._rooms[room_id]))

    async def disconnect(self, room_id: str, websocket: WebSocket) -> None:
        async with self._lock:
            sockets = self._rooms.get(room_id)
            if not sockets:
                return
            sockets.discard(websocket)
            if not sockets:
                del self._rooms[room_id]
        logger.info("WS disconnected room=%s", room_id)

    async def send_personal_json(self, websocket: WebSocket, message: dict) -> None:
        await websocket.send_json(message)

    async def broadcast(self, room_id: str, message: dict) -> None:
        # 브로드캐스트 도중 딕셔너리가 변경되지 않도록 스냅샷 복사
        async with self._lock:
            targets = list(self._rooms.get(room_id, ()))

        dead_sockets: list[WebSocket] = []
        for ws in targets:
            try:
                await ws.send_json(message)
            except Exception:
                # 네트워크 단절 등으로 전송 실패한 소켓 수집
                dead_sockets.append(ws)

        for ws in dead_sockets:
            await self.disconnect(room_id, ws)
```

이제 라우터에서 `ConnectionManager`를 주입해 룸 채팅 엔드포인트를 구성합니다.

```python
# app/routers/ws_chat.py
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
from app.services.ws_manager import ConnectionManager

router = APIRouter(tags=["websocket-chat"])
manager = ConnectionManager()


@router.websocket("/ws/rooms/{room_id}")
async def room_chat_endpoint(
    websocket: WebSocket,
    room_id: str,
    user: str = "anonymous",
):
    await manager.connect(room_id, websocket)
    await manager.broadcast(
        room_id,
        {"type": "system", "message": f"{user}님이 입장했습니다."},
    )

    try:
        while True:
            data = await websocket.receive_json()
            text = str(data.get("text", "")).strip()
            if not text:
                continue
            await manager.broadcast(
                room_id,
                {"type": "chat", "user": user, "text": text},
            )
    except WebSocketDisconnect:
        await manager.disconnect(room_id, websocket)
        await manager.broadcast(
            room_id,
            {"type": "system", "message": f"{user}님이 퇴장했습니다."},
        )
```

### 멀티 워커 환경: Redis Pub/Sub 연동

위 `ConnectionManager`는 **단일 프로세스 메모리**에 연결을 저장합니다. Uvicorn 워커가 4개거나 Kubernetes Pod가 여러 대면, 워커 A에 붙은 사용자가 보낸 메시지를 워커 B에 붙은 사용자가 받지 못합니다.

스케일아웃 환경에서는 각 워커가 메시지를 **Redis Pub/Sub 채널**에 발행(Publish)하고, 모든 워커의 백그라운드 태스크가 해당 채널을 구독(Subscribe)해 자신의 로컬 `manager.broadcast(...)`를 호출하는 구조를 사용합니다.

```python
# app/services/ws_redis_bridge.py (핵심 패턴)
import asyncio
import json
from redis.asyncio import Redis
from app.services.ws_manager import ConnectionManager


async def publish_room_event(redis: Redis, room_id: str, payload: dict) -> None:
    await redis.publish(f"ws:room:{room_id}", json.dumps(payload, ensure_ascii=False))


async def listen_room_events(redis: Redis, manager: ConnectionManager, room_id: str) -> None:
    pubsub = redis.pubsub()
    await pubsub.subscribe(f"ws:room:{room_id}")
    try:
        async for message in pubsub.listen():
            if message["type"] != "message":
                continue
            payload = json.loads(message["data"])
            await manager.broadcast(room_id, payload)
    except asyncio.CancelledError:
        await pubsub.unsubscribe(f"ws:room:{room_id}")
        await pubsub.close()
        raise
```

---

## 13.4 Server-Sent Events(SSE)와 `StreamingResponse`

SSE는 단순한 UTF-8 텍스트 프로토콜입니다. 응답 헤더에 `Content-Type: text/event-stream`을 지정하고, 각 이벤트를 빈 줄(`\n\n`)로 구분해 전송합니다.

```text
event: token
id: 1
data: {"delta": "FastAPI는 "}

event: token
id: 2
data: {"delta": "빠릅니다."}

event: done
data: [DONE]

```

### 실전 예제: LLM 토큰 스트리밍 엔드포인트

실무에서 가장 흔한 SSE 패턴은 AI 모델의 응답을 토큰 단위로 실시간 스트리밍하면서, 사용자가 **중단(Stop) 버튼**을 눌러 연결을 끊었을 때 불필요한 추론 비용을 즉시 멈추는 것입니다.

```python
# app/routers/sse_stream.py
import asyncio
import json
from collections.abc import AsyncGenerator
from fastapi import APIRouter, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

router = APIRouter(prefix="/ai", tags=["sse"])


class ChatRequest(BaseModel):
    prompt: str


def format_sse(data: str, *, event: str | None = None, event_id: str | None = None) -> str:
    """SSE 표준 프레임 문자열을 생성합니다."""
    lines: list[str] = []
    if event_id is not None:
        lines.append(f"id: {event_id}")
    if event is not None:
        lines.append(f"event: {event}")
    for line in data.splitlines() or [""]:
        lines.append(f"data: {line}")
    return "\n".join(lines) + "\n\n"


async def fake_llm_tokens(prompt: str) -> AsyncGenerator[str, None]:
    """실제 OpenAI/Anthropic SDK 비동기 스트림을 대체하는 예시 제너레이터."""
    response = f"'{prompt}'에 대한 답변입니다. FastAPI와 SSE로 토큰을 실시간 스트리밍합니다."
    for word in response.split(" "):
        await asyncio.sleep(0.15)
        yield word + " "


@router.post("/stream")
async def stream_llm_response(request: Request, body: ChatRequest):
    async def event_generator() -> AsyncGenerator[str, None]:
        idx = 0
        try:
            async for token in fake_llm_tokens(body.prompt):
                # 클라이언트가 연결을 끊었는지 매 토큰마다 확인
                if await request.is_disconnected():
                    break

                idx += 1
                payload = json.dumps({"delta": token}, ensure_ascii=False)
                yield format_sse(payload, event="token", event_id=str(idx))
            else:
                yield format_sse("[DONE]", event="done")
        except asyncio.CancelledError:
            # 스트림 취소 시 리소스 정리 (예: HTTP 클라이언트 연결 종료)
            raise

    headers = {
        "Cache-Control": "no-cache",
        "Connection": "keep-alive",
        # Nginx 리버스 프록시가 SSE 청크를 버퍼링하지 않도록 비활성화
        "X-Accel-Buffering": "no",
    }
    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers=headers,
    )
```

`curl -N`(버퍼링 끄기) 옵션으로 스트리밍을 바로 확인할 수 있습니다.

```bash
curl -N -X POST "http://127.0.0.1:8000/ai/stream" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "SSE의 장점"}'
```

```text
id: 1
event: token
data: {"delta": "'SSE의 "}

id: 2
event: token
data: {"delta": "장점'에 "}
...
event: done
data: [DONE]
```

> [!NOTE]
> 브라우저 기본 `EventSource`는 `GET` 요청과 제한된 헤더만 지원합니다. `POST` 본문이나 `Authorization: Bearer ...` 헤더가 필요한 LLM 스트리밍 클라이언트에서는 `fetch()` + `ReadableStream` 또는 `@microsoft/fetch-event-source` 라이브러리를 사용합니다.

---

## 13.5 자주 겪는 함정과 모범 사례

- **Nginx 버퍼링으로 인한 지연**: SSE가 한꺼번에 도착한다면 Nginx의 `proxy_buffering` 때문입니다. 응답 헤더에 `"X-Accel-Buffering": "no"`를 포함하고 프록시 타임아웃(`proxy_read_timeout`)을 넉넉히 늘려 주세요.
- **유휴 연결 끊김 방지**: 클라우드 로드밸런서(AWS ALB, Cloudflare 등)는 일정 시간 데이터가 오가지 않는 연결을 종료합니다. SSE는 주기적으로 주석 라인(`: keep-alive\n\n`)을, WebSocket은 Ping/Pong 프레임을 보내 연결을 유지합니다.
- **느린 소비자(Slow Consumer)**: `broadcast()`에서 한 클라이언트의 TCP 버퍼가 꽉 차면 `await ws.send_json()`이 지연될 수 있습니다. 대규모 트래픽에서는 연결마다 `asyncio.Queue`와 전송 전용 태스크를 두거나 전송 타임아웃(`asyncio.wait_for`)을 적용하세요.

---

## 요약

- 양방향 실시간 통신이 필요하면 **WebSocket**, 서버에서 클라이언트로의 단방향 스트리밍(특히 LLM 응답)이면 **SSE**가 단순하고 안정적입니다.
- `ConnectionManager`는 `asyncio.Lock`과 스냅샷 복사로 동시성 오류를 피하고, 전송 실패 소켓을 즉시 정리해야 합니다. 멀티 워커 배포 시에는 Redis Pub/Sub을 브리지로 결합합니다.
- `StreamingResponse` 기반 SSE에서는 `X-Accel-Buffering: no`, `request.is_disconnected()` 감지, `asyncio.CancelledError` 정리를 빠뜨리지 않아야 합니다.

---

## 연습문제

1. `ConnectionManager`에 현재 특정 `room_id`에 접속한 사용자 수와 목록을 반환하는 메서드를 추가하고, REST 엔드포인트 `GET /ws/rooms/{room_id}/stats`에서 조회되도록 구현해 보세요.
2. `stream_llm_response`에 15초마다 `: keep-alive\n\n` 코멘트를 보내는 하트비트 로직을 추가해 보세요.
3. `websocket_echo`에서 `asyncio.wait_for(websocket.receive_json(), timeout=30)`을 적용해 30초간 메시지가 없으면 정상적으로 타임아웃 안내를 보내고 연결을 종료하도록 수정해 보세요.
4. Redis Pub/Sub 기반 `ws_redis_bridge.py`를 단일 FastAPI 앱의 `lifespan`에 연결해 Uvicorn `--workers 2` 환경에서도 서로 다른 워커에 붙은 클라이언트가 메시지를 주고받을 수 있도록 확장해 보세요.

---

[◀ 이전: 12장. 파일 업로드와 백그라운드 작업](ch12-파일업로드와백그라운드작업.md) | [📖 목차](00-목차.md) | [다음: 14장. Redis 캐싱과 레이트 리미팅 ▶](ch14-Redis캐싱과레이트리미팅.md)
