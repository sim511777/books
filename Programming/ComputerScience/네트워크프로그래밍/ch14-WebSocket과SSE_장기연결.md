# 14장. WebSocket과 SSE 장기 연결

[◀ 이전: 13장. HTTP/2와 HTTP/3(QUIC)](ch13-HTTP2와HTTP3_QUIC.md) | [📖 목차](00-목차.md) | [다음: 15장. gRPC와 Protobuf RPC 설계 ▶](ch15-gRPC와Protobuf_RPC설계.md)

전통적인 HTTP는 **클라이언트가 요청해야만 서버가 응답**할 수 있는 요청-응답 모델이다. 채팅, 실시간 주식 호가, 협업 문서 편집, 알림 피드, LLM 토큰 스트리밍처럼 서버가 먼저 데이터를 밀어 주어야 하는 서비스에서는 **장기 연결(Long-lived Connection)**이 필요하다. 이 장에서는 폴링에서 **SSE(Server-Sent Events)**와 **WebSocket**으로 이어지는 실시간 통신 기술의 선택 기준, 내부 프레임 구조, Python 실습, 그리고 운영 환경에서의 하트비트·재연결·수평 확장 전략을 다룬다.

---

## 14.1 실시간 웹 통신 방식 비교

| 방식 | 방향성 | 프로토콜 | 재연결/복구 | 방화벽·프록시 친화도 | 대표 사용 사례 |
|---|---|---|---|---|---|
| **Short Polling** | 단방향(반복 요청) | HTTP | 매번 새 요청 | 매우 높음 | 아주 단순한 상태 확인 |
| **Long Polling** | 유사 푸시(요청 대기) | HTTP | 응답 후 즉시 재요청 | 높음 | 레거시 브라우저 호환 |
| **SSE (`text/event-stream`)** | **서버 → 클라이언트 (단방향)** | **HTTP/1.1, HTTP/2** | **브라우저 자동 재연결 + `Last-Event-ID`** | **매우 높음** | 알림, 실시간 대시보드, LLM 토큰 스트리밍 |
| **WebSocket (`ws://`, `wss://`)** | **양방향 풀 듀플렉스** | HTTP Upgrade → **독자 바이너리 프레임** | 직접 구현 필요 | 보통(Upgrade 설정 필요) | 채팅, 멀티플레이어 게임, 협업 툴 |

> [!TIP]
> **선택 기준**: 서버에서 클라이언트로 데이터만 흘려보내고(LLM 스트리밍, 알림, 로그 스트림, 시세 중계), 클라이언트의 입력은 일반 HTTP `POST` 요청으로 충분하다면 **SSE가 훨씬 단순하고 운영하기 쉽다.** 클라이언트와 서버가 저지연으로 양방향 바이너리/텍스트 메시지를 주고받아야 한다면 **WebSocket**을 선택한다.

---

## 14.2 WebSocket 프로토콜 내부 구조 (RFC 6455)

WebSocket은 일반 HTTP(포트 80) 또는 HTTPS(포트 443) 연결로 시작해 **`Upgrade` 핸드셰이크**를 거쳐 동일한 TCP 연결을 양방향 프레임 프로토콜로 전환한다.

### 오프닝 핸드셰이크

클라이언트 요청:

```http
GET /chat HTTP/1.1
Host: chat.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com
```

서버는 `Sec-WebSocket-Key` 뒤에 고정 GUID(`258EAFA5-E914-47DA-95CA-C5AB0DC85B11`)를 붙여 SHA-1 해시한 뒤 Base64 인코딩해 `Sec-WebSocket-Accept` 헤더로 돌려보낸다.

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

이 `101` 응답 직후부터 같은 TCP 소켓 위에는 HTTP가 아닌 **WebSocket 프레임**이 오간다.

> [!NOTE]
> `Sec-WebSocket-Key`와 `Sec-WebSocket-Accept`는 보안 인증이 아니라, 일반 HTTP 캐시·프록시가 WebSocket 핸드셰이크 응답을 일반 웹 페이지 응답으로 오인하지 않도록 방지하는 장치다. 실제 인증은 핸드셰이크 시 쿠키/Authorization 헤더/Origin 검사, 그리고 **반드시 `wss://`(TLS)** 사용으로 처리한다.

### WebSocket 프레임 포맷

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|   Extended payload length continued, if payload len == 127    |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               |Masking-key, if MASK set to 1  |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
```

핵심 필드:

- **FIN (1비트)**: 현재 프레임이 메시지의 마지막 조각인지 여부(1이면 완료, 0이면 분할 전송 계속).
- **opcode (4비트)**: `0x1` 텍스트(UTF-8), `0x2` 바이너리, `0x8` 종료(Close), `0x9` Ping, `0xA` Pong.
- **MASK (1비트)**: **클라이언트 → 서버 프레임은 반드시 1(마스킹 필수)**이고, 서버 → 클라이언트 프레임은 0이다. 구형 중간 프록시의 캐시 오염 공격(Cache Poisoning)을 막기 위한 규칙이다.
- **Payload len (7비트 + 확장)**: `0~125`면 그대로 길이, `126`이면 뒤의 2바이트(16비트), `127`이면 뒤의 8바이트(64비트)가 실제 길이다.

### Python `asyncio`로 핸드셰이크·Ping/Pong·브로드캐스트 서버 구현

`websockets` 라이브러리(`pip install websockets`)로 실전 형태의 채팅 브로드캐스트 서버를 작성해 보자.

```python
import asyncio
import json
import websockets
from websockets.asyncio.server import ServerConnection

CLIENTS: set[ServerConnection] = set()


async def broadcast(message: dict) -> None:
    if not CLIENTS:
        return
    payload = json.dumps(message, ensure_ascii=False)
    await asyncio.gather(
        *(ws.send(payload) for ws in list(CLIENTS)),
        return_exceptions=True,
    )


async def handle_client(ws: ServerConnection) -> None:
    CLIENTS.add(ws)
    client_addr = ws.remote_address
    print(f"[연결] {client_addr} (현재 {len(CLIENTS)}명)")
    try:
        await broadcast({"type": "system", "text": f"{client_addr} 입장"})
        async for raw in ws:
            await broadcast({"type": "chat", "from": str(client_addr), "text": raw})
    except websockets.ConnectionClosed as exc:
        print(f"[종료] {client_addr} code={exc.code} reason={exc.reason}")
    finally:
        CLIENTS.discard(ws)
        await broadcast({"type": "system", "text": f"{client_addr} 퇴장"})


async def main() -> None:
    # ping_interval/ping_timeout으로 반개방(half-open) 좀비 연결 감지
    async with websockets.serve(
        handle_client,
        "127.0.0.1",
        8765,
        ping_interval=20,
        ping_timeout=10,
        max_size=1024 * 1024,  # 프레임 최대 1MB 제한으로 메모리 고갈 방지
    ):
        print("WebSocket 서버 실행 중: ws://127.0.0.1:8765")
        await asyncio.Future()


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 14.3 SSE(Server-Sent Events) 프로토콜과 구현

**SSE**는 별도의 프로토콜 전환 없이 **일반 HTTP 응답의 `Content-Type: text/event-stream`**을 열어 두고, 서버가 줄바꿈(`\n\n`)으로 구분된 UTF-8 텍스트 이벤트를 계속 흘려보내는 표준(HTML Living Standard)이다.

### SSE 메시지 형식

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no

id: 101
event: token
retry: 3000
data: {"delta": "안녕"}

id: 102
event: token
data: {"delta": "하세요"}

: heartbeat keep-alive
```

필드 의미:

- `id`: 이벤트 식별자. 연결이 끊겼다가 브라우저 `EventSource`가 자동 재연결할 때 **`Last-Event-ID: 102`** 요청 헤더로 전송해 놓친 이벤트부터 이어받을 수 있다.
- `event`: 이벤트 이름(생략 시 기본 `message`).
- `data`: 실제 데이터(여러 줄이면 `data:`를 여러 번 쓰고 수신 측에서 `\n`으로 결합).
- `retry`: 연결 끊김 시 재연결 대기 시간(밀리초).
- `: ...`: 콜론(`:`)으로 시작하는 줄은 **주석**이다. 프록시 유휴 타임아웃을 피하기 위한 하트비트(Keep-Alive)로 매우 자주 쓰인다.

### Python `aiohttp` 기반 SSE 스트리밍 서버 (`sse_server.py`)

표준 라이브러리 `http.server`로도 가능하지만, 동시 수천 개의 장기 연결을 가볍게 유지하려면 `asyncio` 기반(`aiohttp`, `FastAPI` 등)을 써야 한다. 아래는 `Last-Event-ID` 기반 재전송을 지원하는 예제다(`pip install aiohttp`).

```python
import asyncio
import json
from aiohttp import web

EVENTS = [
    {"id": 1, "event": "token", "data": {"text": "네트워크 "}},
    {"id": 2, "event": "token", "data": {"text": "장기 연결은 "}},
    {"id": 3, "event": "token", "data": {"text": "SSE와 WebSocket이 "}},
    {"id": 4, "event": "token", "data": {"text": "핵심입니다."}},
]


async def stream_events(request: web.Request) -> web.StreamResponse:
    last_id_raw = request.headers.get("Last-Event-ID", "0")
    try:
        last_id = int(last_id_raw)
    except ValueError:
        last_id = 0

    resp = web.StreamResponse(
        status=200,
        headers={
            "Content-Type": "text/event-stream; charset=utf-8",
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            # Nginx 리버스 프록시가 버퍼에 모았다가 한 번에 내보내는 현상 방지
            "X-Accel-Buffering": "no",
        },
    )
    await resp.prepare(request)

    try:
        await resp.write(b"retry: 3000\n\n")
        for ev in EVENTS:
            if ev["id"] <= last_id:
                continue
            chunk = (
                f"id: {ev['id']}\n"
                f"event: {ev['event']}\n"
                f"data: {json.dumps(ev['data'], ensure_ascii=False)}\n\n"
            )
            await resp.write(chunk.encode("utf-8"))
            await asyncio.sleep(0.5)

        # 연결 유지 중 주기적 주석 하트비트
        while True:
            await resp.write(b": keep-alive\n\n")
            await asyncio.sleep(15)
    except (asyncio.CancelledError, ConnectionResetError):
        pass
    return resp


app = web.Application()
app.router.add_get("/events", stream_events)

if __name__ == "__main__":
    web.run_app(app, host="127.0.0.1", port=8080)
```

브라우저 클라이언트 코드:

```javascript
const es = new EventSource("/events");
es.addEventListener("token", (e) => {
  const payload = JSON.parse(e.data);
  console.log("수신:", e.lastEventId, payload.text);
});
es.onerror = () => {
  console.warn("연결 끊김 — 브라우저가 Last-Event-ID와 함께 자동 재연결합니다.");
};
```

> [!WARNING]
> **HTTP/1.1 브라우저 연결 제한 주의**: HTTP/1.1에서 브라우저는 동일 오리진당 최대 6개의 TCP 연결만 연다. 여러 탭에 SSE 연결을 6개 이상 열어 두면 일반 API 요청까지 대기하게 된다. **HTTP/2 이상을 활성화**하면 수백 개의 SSE 스트림이 단일 TCP 연결을 멀티플렉싱으로 공유하므로 이 문제가 완전히 사라진다.

---

## 14.4 장기 연결 운영과 수평 확장 아키텍처

장기 연결 서버는 일반 REST API 서버와 운영 관점이 크게 다르다.

```text
                       [ 로드밸런서 / 리버스 프록시 ]
                         /          |           \
                        ▼           ▼            ▼
                 [WS/SSE 서버1] [WS/SSE 서버2] [WS/SSE 서버3]
                        \           |           /
                         ▼          ▼          ▼
                 [ Redis Pub/Sub / Kafka / NATS 브로커 ]
```

핵심 운영 체크리스트:

1. **프록시 버퍼링 및 타임아웃 조정**:
   - Nginx에서 WebSocket은 `proxy_http_version 1.1;`, `proxy_set_header Upgrade $http_upgrade;`, `proxy_set_header Connection "upgrade";`가 필요하다.
   - SSE는 `proxy_buffering off;` 또는 응답 헤더 `X-Accel-Buffering: no`를 설정하지 않으면 이벤트가 실시간으로 내려가지 않는다.
   - `proxy_read_timeout`을 하트비트 주기보다 넉넉하게 설정한다.
2. **하트비트와 재연결 지터(Jitter)**: 네트워크 장비가 무응답 유휴 TCP 세션을 끊지 않도록 15~30초마다 Ping/Pong 또는 `: keep-alive` 주석을 보낸다. 서버 재배포로 수만 명의 클라이언트가 동시에 끊기면 **지터가 포함된 지수 백오프(Exponential Backoff + Jitter)**가 없으면 재연결 폭풍(Thundering Herd)이 발생한다.
3. **수평 확장(Fan-out)**: A 서버에 연결된 사용자와 B 서버에 연결된 사용자가 대화하려면, 서버 메모리에만 연결 목록을 두어서는 안 된다. **Redis Pub/Sub**, NATS, Kafka 같은 메시지 브로커를 중간에 두어 이벤트를 모든 서버 인스턴스에 브로드캐스트한다.
4. **백프레셔(Backpressure)와 메모리 제한**: 느린 클라이언트가 데이터를 소비하지 못하면 서버 송신 버퍼가 끝없이 커져 OOM으로 이어진다. 클라이언트별 대기 큐 크기에 상한을 두고 초과 시 연결을 종료하거나 오래된 비핵심 데이터를 드롭한다.
5. **파일 디스크립터(`ulimit -n`) 상향**: 동시 장기 연결 10만 개는 최소 10만 개 이상의 소켓 FD를 의미하므로 OS와 프로세스의 `nofile` 한도를 미리 높여 둔다.

---

## 요약

- 서버 → 클라이언트 단방향 푸시에는 **HTTP 기반 SSE(`text/event-stream`)**가 자동 재연결, `Last-Event-ID`, 프록시 호환성 면에서 유리하고, 양방향 저지연 통신에는 **WebSocket**이 적합하다.
- **WebSocket**은 HTTP `101 Switching Protocols` 업그레이드 후 바이너리 프레임을 교환하며, 클라이언트→서버 프레임은 반드시 마스킹(`MASK=1`)되어야 한다.
- **SSE**는 `\n\n`으로 구분된 텍스트 스트림이며, HTTP/2 위에서 멀티플렉싱할 때 브라우저의 도메인당 연결 제한을 피할 수 있다.
- 실무 장기 연결 서버는 **하트비트, 프록시 버퍼링 해제, 지수 백오프+지터 재연결, 브로커 기반 수평 확장, 백프레셔**를 반드시 함께 설계해야 한다.

## 연습문제

1. LLM 답변을 한 글자씩 브라우저에 스트리밍하는 기능을 구현하려 할 때 WebSocket 대신 SSE를 선택하는 것이 유리한 이유 3가지를 들고, 반대로 WebSocket이 더 적합한 사례 2가지를 제시하라.
2. `sse_server.py`를 실행하고 `curl -N -H "Last-Event-ID: 2" http://127.0.0.1:8080/events` 명령을 실행해 `id: 3`부터 이벤트가 이어서 내려오는지 확인해 보자.
3. 위 WebSocket 채팅 서버에 **최대 메시지 길이**와 **서버 재시작 시 클라이언트 재연결 지수 백오프(Jitter 포함)** 코드를 직접 추가해 보자.
4. Nginx 뒤에 SSE 서버를 두었는데 이벤트가 실시간으로 도착하지 않고 60초 뒤에 한꺼번에 쏟아지는 현상이 발생했다. 원인과 해결 설정 두 가지를 제시하라.

[◀ 이전: 13장. HTTP/2와 HTTP/3(QUIC)](ch13-HTTP2와HTTP3_QUIC.md) | [📖 목차](00-목차.md) | [다음: 15장. gRPC와 Protobuf RPC 설계 ▶](ch15-gRPC와Protobuf_RPC설계.md)
