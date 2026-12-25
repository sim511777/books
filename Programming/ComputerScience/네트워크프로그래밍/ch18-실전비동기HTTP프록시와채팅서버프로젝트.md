# 18장. 실전 비동기 HTTP 프록시와 채팅 서버 프로젝트

[◀ 이전: 17장. 패킷 분석: Wireshark, tcpdump와 트러블슈팅](ch17-패킷분석_Wireshark_tcpdump와트러블슈팅.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

이 장에서는 지금까지 배운 TCP 연결 관리, 소켓과 비동기 I/O 멀티플렉싱(`asyncio`), HTTP/1.1 헤더·바디 프레이밍, 바이너리 길이 프리픽스 프로토콜 설계, 리버스 프록시/로드밸런싱, Graceful Shutdown을 **두 개의 완성형 실전 프로젝트**로 통합합니다. 모든 코드는 Python 3.10+ 표준 라이브러리만 사용하여 즉시 실행하고 테스트할 수 있습니다.

---

## 18.1 프로젝트 1: 비동기 HTTP 리버스 프록시 & 로드밸런서

### 아키텍처와 설계 목표

```mermaid
flowchart LR
    C["클라이언트 (curl / 브라우저)"] --> P["Async Reverse Proxy (:8080)"]
    P -->|"Round Robin + Passive Health"| B1["백엔드 1 (:9001)"]
    P -->|"Round Robin + Passive Health"| B2["백엔드 2 (:9002)"]
```

구현할 핵심 기능:
1. **HTTP/1.1 요청 라인 및 헤더 파싱**: `Content-Length` 기반 요청 바디 전달 지원.
2. **Round-Robin 부하 분산 및 수동형 헬스 체크**: 연결 실패한 백엔드를 일정 시간(쿨다운) 동안 풀에서 제외.
3. **Hop-by-Hop 헤더 제거 및 `X-Forwarded-For` 주입**: RFC 9110에 따라 `Connection`, `Keep-Alive`, `Proxy-Authenticate` 등을 정리하고 실제 클라이언트 IP를 전달.
4. **타임아웃 및 오류 응답 변환**: 백엔드 장애 시 `502 Bad Gateway`, 응답 지연 시 `504 Gateway Timeout`, 가용 백엔드가 없을 때 `503 Service Unavailable`.
5. **Graceful Shutdown**: `SIGINT`/`SIGTERM` 수신 시 새 연결을 중단하고 정리 후 종료.

### 전체 소스 코드 (`async_http_proxy.py`)

```python
import asyncio
import logging
import signal
import time
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
logger = logging.getLogger("reverse_proxy")

# RFC 9110 Hop-by-Hop 헤더 (프록시 경계를 넘겨 전달하면 안 되는 헤더)
HOP_BY_HOP_HEADERS = {
    "connection",
    "keep-alive",
    "proxy-authenticate",
    "proxy-authorization",
    "te",
    "trailers",
    "transfer-encoding",
    "upgrade",
}

MAX_HEADER_BYTES = 64 * 1024  # 64KB
DEFAULT_CONNECT_TIMEOUT = 2.0
DEFAULT_READ_TIMEOUT = 10.0


@dataclass
class Upstream:
    host: str
    port: int
    unhealthy_until: float = 0.0
    fail_count: int = 0
    lock: asyncio.Lock = field(default_factory=asyncio.Lock, repr=False)

    @property
    def addr(self) -> str:
        return f"{self.host}:{self.port}"

    def is_healthy(self) -> bool:
        return time.monotonic() >= self.unhealthy_until

    def mark_failure(self, cooldown: float = 10.0) -> None:
        self.fail_count += 1
        self.unhealthy_until = time.monotonic() + cooldown
        logger.warning("백엔드 비정상 격리: %s (%.1fs 쿨다운)", self.addr, cooldown)

    def mark_success(self) -> None:
        if self.fail_count > 0:
            logger.info("백엔드 정상 복구: %s", self.addr)
        self.fail_count = 0
        self.unhealthy_until = 0.0


class LoadBalancer:
    def __init__(self, upstreams: List[Upstream]) -> None:
        self.upstreams = upstreams
        self._index = 0

    def next_upstream(self) -> Optional[Upstream]:
        n = len(self.upstreams)
        for _ in range(n):
            candidate = self.upstreams[self._index % n]
            self._index = (self._index + 1) % n
            if candidate.is_healthy():
                return candidate
        return None


async def read_http_head(
    reader: asyncio.StreamReader,
) -> Tuple[str, Dict[str, str], bytes]:
    """HTTP 시작 줄과 헤더를 읽고, 초과로 읽힌 바디 일부를 함께 반환한다."""
    buffer = bytearray()
    while b"\r\n\r\n" not in buffer:
        chunk = await reader.read(4096)
        if not chunk:
            if not buffer:
                raise EOFError("연결 종료")
            raise ValueError("불완전한 HTTP 헤더")
        buffer.extend(chunk)
        if len(buffer) > MAX_HEADER_BYTES:
            raise ValueError("헤더 크기 제한 초과")

    head_bytes, rest = bytes(buffer).split(b"\r\n\r\n", 1)
    lines = head_bytes.decode("iso-8859-1").split("\r\n")
    start_line = lines[0]
    headers: Dict[str, str] = {}
    for line in lines[1:]:
        if ":" not in line:
            continue
        k, v = line.split(":", 1)
        headers[k.strip().lower()] = v.strip()
    return start_line, headers, rest


async def read_body(
    reader: asyncio.StreamReader,
    headers: Dict[str, str],
    prefetched: bytes,
) -> bytes:
    """Content-Length가 있는 요청 바디를 읽는다."""
    content_length_str = headers.get("content-length")
    if not content_length_str:
        return b""
    content_length = int(content_length_str)
    if content_length <= len(prefetched):
        return prefetched[:content_length]
    remaining = content_length - len(prefetched)
    more = await reader.readexactly(remaining)
    return prefetched + more


def build_error_response(status: int, reason: str, detail: str) -> bytes:
    body = f"{status} {reason}: {detail}\n".encode("utf-8")
    headers = (
        f"HTTP/1.1 {status} {reason}\r\n"
        f"Content-Type: text/plain; charset=utf-8\r\n"
        f"Content-Length: {len(body)}\r\n"
        f"Connection: close\r\n"
        f"\r\n"
    ).encode("iso-8859-1")
    return headers + body


def build_forwarded_request(
    start_line: str,
    headers: Dict[str, str],
    body: bytes,
    client_ip: str,
) -> bytes:
    parts = start_line.split(" ")
    if len(parts) != 3:
        raise ValueError(f"잘못된 요청 라인: {start_line}")
    method, target, _ = parts

    # Connection 헤더에 나열된 커스텀 hop-by-hop 헤더도 함께 제거
    dynamic_hop = {
        h.strip().lower()
        for h in headers.get("connection", "").split(",")
        if h.strip()
    }
    excluded = HOP_BY_HOP_HEADERS | dynamic_hop

    out_headers: List[Tuple[str, str]] = []
    xff = headers.get("x-forwarded-for")
    new_xff = f"{xff}, {client_ip}" if xff else client_ip

    for k, v in headers.items():
        if k in excluded or k in ("x-forwarded-for", "x-real-ip", "connection"):
            continue
        out_headers.append((k, v))

    out_headers.append(("x-forwarded-for", new_xff))
    out_headers.append(("x-real-ip", client_ip))
    out_headers.append(("connection", "close"))

    head = f"{method} {target} HTTP/1.1\r\n"
    head += "".join(f"{k}: {v}\r\n" for k, v in out_headers)
    head += "\r\n"
    return head.encode("iso-8859-1") + body


class ReverseProxyServer:
    def __init__(self, host: str, port: int, upstreams: List[Upstream]) -> None:
        self.host = host
        self.port = port
        self.lb = LoadBalancer(upstreams)

    async def handle_client(
        self,
        client_reader: asyncio.StreamReader,
        client_writer: asyncio.StreamWriter,
    ) -> None:
        peer = client_writer.get_extra_info("peername")
        client_ip = peer[0] if peer else "unknown"
        start_time = time.monotonic()

        try:
            start_line, headers, prefetched = await asyncio.wait_for(
                read_http_head(client_reader), timeout=DEFAULT_READ_TIMEOUT
            )
            body = await asyncio.wait_for(
                read_body(client_reader, headers, prefetched),
                timeout=DEFAULT_READ_TIMEOUT,
            )
        except EOFError:
            client_writer.close()
            await client_writer.wait_closed()
            return
        except Exception as exc:
            logger.warning("클라이언트 요청 파싱 실패 (%s): %s", client_ip, exc)
            client_writer.write(build_error_response(400, "Bad Request", str(exc)))
            await client_writer.drain()
            client_writer.close()
            await client_writer.wait_closed()
            return

        upstream = self.lb.next_upstream()
        if upstream is None:
            client_writer.write(
                build_error_response(
                    503, "Service Unavailable", "가용 백엔드 서버가 없습니다."
                )
            )
            await client_writer.drain()
            client_writer.close()
            await client_writer.wait_closed()
            return

        try:
            up_reader, up_writer = await asyncio.wait_for(
                asyncio.open_connection(upstream.host, upstream.port),
                timeout=DEFAULT_CONNECT_TIMEOUT,
            )
        except (OSError, asyncio.TimeoutError) as exc:
            upstream.mark_failure()
            client_writer.write(
                build_error_response(502, "Bad Gateway", f"업스트림 연결 실패: {exc}")
            )
            await client_writer.drain()
            client_writer.close()
            await client_writer.wait_closed()
            return

        try:
            fwd_req = build_forwarded_request(start_line, headers, body, client_ip)
            up_writer.write(fwd_req)
            await up_writer.drain()

            # 백엔드 응답을 스트리밍으로 클라이언트에 그대로 전달
            total_bytes = 0
            while True:
                chunk = await asyncio.wait_for(
                    up_reader.read(8192), timeout=DEFAULT_READ_TIMEOUT
                )
                if not chunk:
                    break
                total_bytes += len(chunk)
                client_writer.write(chunk)
                await client_writer.drain()

            upstream.mark_success()
            elapsed_ms = (time.monotonic() - start_time) * 1000
            logger.info(
                "%s \"%s\" -> %s (%d bytes, %.1fms)",
                client_ip,
                start_line,
                upstream.addr,
                total_bytes,
                elapsed_ms,
            )
        except asyncio.TimeoutError:
            upstream.mark_failure()
            client_writer.write(
                build_error_response(504, "Gateway Timeout", "백엔드 응답 시간 초과")
            )
            await client_writer.drain()
        except Exception as exc:
            logger.error("프록시 전달 오류 (%s): %s", upstream.addr, exc)
        finally:
            up_writer.close()
            await up_writer.wait_closed()
            client_writer.close()
            await client_writer.wait_closed()

    async def run(self) -> None:
        server = await asyncio.start_server(self.handle_client, self.host, self.port)
        stop_event = asyncio.Event()
        loop = asyncio.get_running_loop()
        for sig in (signal.SIGINT, signal.SIGTERM):
            try:
                loop.add_signal_handler(sig, stop_event.set)
            except NotImplementedError:
                pass  # Windows 환경 호환

        logger.info("비동기 HTTP 리버스 프록시 시작: http://%s:%d", self.host, self.port)
        async with server:
            await stop_event.wait()
        logger.info("프록시 서버 정상 종료")


if __name__ == "__main__":
    proxy = ReverseProxyServer(
        host="127.0.0.1",
        port=8080,
        upstreams=[
            Upstream("127.0.0.1", 9001),
            Upstream("127.0.0.1", 9002),
        ],
    )
    asyncio.run(proxy.run())
```

### 로컬 테스트 실행

터미널 2개에 간단한 Python HTTP 백엔드를 띄운 뒤 프록시를 실행합니다.

```bash
# 터미널 1: 백엔드 1 (포트 9001)
python -m http.server 9001 --bind 127.0.0.1

# 터미널 2: 백엔드 2 (포트 9002)
python -m http.server 9002 --bind 127.0.0.1

# 터미널 3: 프록시 실행
python async_http_proxy.py

# 터미널 4: 연속 요청 확인
curl -i http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/
```

프록시 로그 예시:

```text
2026-12-25 15:10:02,112 [INFO] 비동기 HTTP 리버스 프록시 시작: http://127.0.0.1:8080
2026-12-25 15:10:05,401 [INFO] 127.0.0.1 "GET / HTTP/1.1" -> 127.0.0.1:9001 (614 bytes, 3.2ms)
2026-12-25 15:10:06,018 [INFO] 127.0.0.1 "GET / HTTP/1.1" -> 127.0.0.1:9002 (614 bytes, 2.8ms)
```

> [!TIP]
> 위 예제에 **HTTP/1.1 응답 `Connection: close` 대신 업스트림 Keep-Alive 연결 풀**, **Chunked 요청 바디 지원**, **자동 `5xx` 재시도**, **Prometheus `/metrics` 엔드포인트**를 추가하면 실무용 미니 게이트웨이의 기초 구조가 완성됩니다.

---

## 18.2 프로젝트 2: 길이 프리픽스 기반 비동기 채팅 서버

TCP는 바이트 스트림이므로 메시지 경계가 보존되지 않습니다. 하나의 `send()`가 두 번의 `recv()`로 쪼개지거나(Fragmentation), 두 개의 메시지가 한 번의 `recv()`로 합쳐질 수 있습니다(Coalescing). 이를 해결하기 위해 **4바이트 Big-Endian 길이 프리픽스 + JSON 페이로드** 프레이밍 프로토콜을 설계합니다.

### 프로토콜 프레임 구조

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Payload Length (uint32, BE)                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  UTF-8 JSON Payload (N bytes)                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

메시지 타입 예시:
- 입장: `{"type": "join", "nick": "alice", "room": "general"}`
- 채팅: `{"type": "chat", "room": "general", "text": "안녕하세요"}`
- 귓속말: `{"type": "dm", "to": "bob", "text": "비밀 메시지"}`
- 하트비트: `{"type": "ping"}` / `{"type": "pong"}`

### 채팅 서버 전체 코드 (`async_chat_server.py`)

```python
import asyncio
import json
import logging
import struct
from dataclasses import dataclass
from typing import Dict, Set

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger("chat_server")

HEADER_FMT = "!I"  # 네트워크 바이트 오더(Big-Endian) 4바이트 부호 없는 정수
HEADER_SIZE = struct.calcsize(HEADER_FMT)
MAX_FRAME_SIZE = 1024 * 1024  # 1MB 제한 (메모리 고갈 공격 방지)


async def send_frame(writer: asyncio.StreamWriter, payload: dict) -> None:
    raw = json.dumps(payload, ensure_ascii=False).encode("utf-8")
    if len(raw) > MAX_FRAME_SIZE:
        raise ValueError(f"프레임 크기 초과: {len(raw)}")
    frame = struct.pack(HEADER_FMT, len(raw)) + raw
    writer.write(frame)
    await writer.drain()


async def recv_frame(reader: asyncio.StreamReader) -> dict:
    length_bytes = await reader.readexactly(HEADER_SIZE)
    (length,) = struct.unpack(HEADER_FMT, length_bytes)
    if length == 0 or length > MAX_FRAME_SIZE:
        raise ValueError(f"비정상 프레임 길이: {length}")
    body = await reader.readexactly(length)
    return json.loads(body.decode("utf-8"))


@dataclass(eq=False)
class ClientSession:
    nick: str
    room: str
    writer: asyncio.StreamWriter


class ChatServer:
    def __init__(self, host: str = "127.0.0.1", port: int = 9999) -> None:
        self.host = host
        self.port = port
        self.rooms: Dict[str, Set[ClientSession]] = {}
        self.clients_by_nick: Dict[str, ClientSession] = {}

    async def broadcast(self, room: str, payload: dict) -> None:
        members = list(self.rooms.get(room, set()))
        if not members:
            return
        results = await asyncio.gather(
            *(send_frame(member.writer, payload) for member in members),
            return_exceptions=True,
        )
        for member, res in zip(members, results):
            if isinstance(res, Exception):
                logger.warning("전송 실패로 연결 정리 대상: %s (%s)", member.nick, res)

    async def register(self, session: ClientSession) -> None:
        if session.nick in self.clients_by_nick:
            raise ValueError(f"이미 사용 중인 닉네임입니다: {session.nick}")
        self.clients_by_nick[session.nick] = session
        self.rooms.setdefault(session.room, set()).add(session)
        await self.broadcast(
            session.room,
            {"type": "system", "text": f"{session.nick}님이 입장했습니다."},
        )

    async def unregister(self, session: ClientSession) -> None:
        self.clients_by_nick.pop(session.nick, None)
        room_set = self.rooms.get(session.room)
        if room_set and session in room_set:
            room_set.remove(session)
            if not room_set:
                self.rooms.pop(session.room, None)
            await self.broadcast(
                session.room,
                {"type": "system", "text": f"{session.nick}님이 퇴장했습니다."},
            )

    async def handle_client(
        self,
        reader: asyncio.StreamReader,
        writer: asyncio.StreamWriter,
    ) -> None:
        session: ClientSession | None = None
        peer = writer.get_extra_info("peername")
        logger.info("새 연결: %s", peer)

        try:
            # 첫 프레임은 반드시 join이어야 한다.
            first = await asyncio.wait_for(recv_frame(reader), timeout=15.0)
            if first.get("type") != "join":
                await send_frame(writer, {"type": "error", "text": "join 메시지가 필요합니다."})
                return

            nick = str(first.get("nick", "")).strip()
            room = str(first.get("room", "general")).strip() or "general"
            if not nick or len(nick) > 32:
                await send_frame(writer, {"type": "error", "text": "유효하지 않은 닉네임입니다."})
                return

            session = ClientSession(nick=nick, room=room, writer=writer)
            await self.register(session)
            await send_frame(writer, {"type": "joined", "nick": nick, "room": room})

            while True:
                msg = await asyncio.wait_for(recv_frame(reader), timeout=120.0)
                msg_type = msg.get("type")

                if msg_type == "ping":
                    await send_frame(writer, {"type": "pong"})
                elif msg_type == "chat":
                    text = str(msg.get("text", "")).strip()
                    if text:
                        await self.broadcast(
                            session.room,
                            {"type": "chat", "from": session.nick, "text": text},
                        )
                elif msg_type == "dm":
                    target_nick = str(msg.get("to", "")).strip()
                    text = str(msg.get("text", "")).strip()
                    target = self.clients_by_nick.get(target_nick)
                    if target and text:
                        await send_frame(
                            target.writer,
                            {"type": "dm", "from": session.nick, "text": text},
                        )
                    else:
                        await send_frame(
                            writer,
                            {"type": "error", "text": f"대상 사용자 없음: {target_nick}"},
                        )
                else:
                    await send_frame(
                        writer,
                        {"type": "error", "text": f"지원하지 않는 타입: {msg_type}"},
                    )

        except (asyncio.IncompleteReadError, ConnectionResetError):
            logger.info("클라이언트 정상/강제 종료: %s", peer)
        except asyncio.TimeoutError:
            logger.info("유휴 타임아웃으로 종료: %s", peer)
        except Exception as exc:
            logger.warning("오류 (%s): %s", peer, exc)
            try:
                await send_frame(writer, {"type": "error", "text": str(exc)})
            except Exception:
                pass
        finally:
            if session is not None:
                await self.unregister(session)
            writer.close()
            await writer.wait_closed()

    async def run(self) -> None:
        server = await asyncio.start_server(self.handle_client, self.host, self.port)
        logger.info("채팅 서버 대기 중: %s:%d", self.host, self.port)
        async with server:
            await server.serve_forever()


if __name__ == "__main__":
    asyncio.run(ChatServer().run())
```

### 간단한 비동기 채팅 클라이언트 (`async_chat_client.py`)

```python
import asyncio
import sys
from async_chat_server import recv_frame, send_frame


async def main(nick: str, room: str = "general") -> None:
    reader, writer = await asyncio.open_connection("127.0.0.1", 9999)
    await send_frame(writer, {"type": "join", "nick": nick, "room": room})

    async def receiver() -> None:
        try:
            while True:
                msg = await recv_frame(reader)
                print(f"\n[수신] {msg}")
        except asyncio.IncompleteReadError:
            print("\n서버와 연결이 끊어졌습니다.")

    async def sender() -> None:
        loop = asyncio.get_running_loop()
        while True:
            line = await loop.run_in_executor(None, sys.stdin.readline)
            if not line:
                break
            text = line.strip()
            if text == "/quit":
                break
            if text.startswith("/dm "):
                _, to_nick, *rest = text.split(" ")
                await send_frame(
                    writer, {"type": "dm", "to": to_nick, "text": " ".join(rest)}
                )
            elif text:
                await send_frame(writer, {"type": "chat", "text": text})

    recv_task = asyncio.create_task(receiver())
    try:
        await sender()
    finally:
        recv_task.cancel()
        writer.close()
        await writer.wait_closed()


if __name__ == "__main__":
    user_nick = sys.argv[1] if len(sys.argv) > 1 else "guest"
    asyncio.run(main(user_nick))
```

실행 예시:

```bash
python async_chat_server.py
# 새 터미널들에서:
python async_chat_client.py alice
python async_chat_client.py bob
```

---

## 18.3 프로덕션 확장 체크리스트

학습용 프로젝트를 실제 운영 수준으로 끌어올릴 때 반드시 추가해야 할 항목들입니다.

- **느린 소비자(Slow Client) 격리**: 한 클라이언트의 수신 버퍼가 가득 차서 `writer.drain()`이 오래 블로킹되면 `broadcast()`의 다른 사용자까지 지연됩니다. 각 클라이언트별 송신 큐(`asyncio.Queue(maxsize=N)`)와 전용 쓰기 태스크를 분리하고 큐 초과 시 연결을 끊는 백프레셔 정책을 적용하세요.
- **전송 구간 암호화(TLS)**: `asyncio.start_server(..., ssl=ssl_ctx)`로 TLS 1.2/1.3을 적용하세요.
- **수평 확장(Scale-out)**: 여러 채팅 서버 프로세스가 존재할 때 방(Room) 메시지를 공유하려면 Redis Pub/Sub, NATS, Kafka 같은 메시지 브로커를 연동합니다.
- **관측성(Observability)**: 활성 연결 수, 초당 메시지 수, 프레임 크기 분포, P95/P99 지연, 업스트림 실패율을 구조화 로그와 메트릭으로 수집하세요.

---

## 요약

1. 비동기 리버스 프록시는 HTTP/1.1 헤더 파싱, Hop-by-Hop 헤더 제거, `X-Forwarded-For` 주입, Round-Robin 분산, 수동형 헬스 체크, 타임아웃·오류 코드(`502`/`503`/`504`) 변환을 깔끔하게 조합해 구현할 수 있습니다.
2. TCP 위에서 메시지를 안전하게 주고받으려면 4바이트 Big-Endian 길이 프리픽스(`!I`)와 최대 프레임 크기 제한(`MAX_FRAME_SIZE`)을 적용해야 합니다.
3. 실전 운영에서는 느린 클라이언트에 의한 연쇄 지연을 막기 위해 연결별 송신 큐와 유휴 타임아웃, TLS, Graceful Shutdown을 반드시 설계해야 합니다.

---

## 연습문제

1. `async_http_proxy.py`에 주기적인 **능동형 헬스 체크 태스크**(`GET /healthz`, 5초 간격)를 추가하여 비정상 격리된 백엔드가 쿨다운 전에 복구되면 즉시 풀로 돌아오도록 확장해 보세요.
2. `async_http_proxy.py`에서 `Transfer-Encoding: chunked` 응답과 요청을 올바르게 처리하려면 어느 함수를 수정해야 하는지 설계하고 구현해 보세요.
3. `async_chat_server.py`에서 한 명의 느린 클라이언트가 `drain()`에서 멈추더라도 같은 방의 나머지 사용자에게는 즉시 메시지가 전달되도록 `asyncio.Queue` 기반의 클라이언트별 쓰기 워커(Sender Task)를 분리해 구현해 보세요.
4. 채팅 서버에서 `join` 이후 사용자가 방을 이동하는 `{"type": "switch", "room": "random"}` 명령을 지원하도록 수정하고, `asyncio` 테스트 코드로 동시 입장/이동/퇴장 경합을 검증해 보세요.

---

[◀ 이전: 17장. 패킷 분석: Wireshark, tcpdump와 트러블슈팅](ch17-패킷분석_Wireshark_tcpdump와트러블슈팅.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
