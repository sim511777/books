# 16장. TCP와 WebSocket 비동기 서버 실전

[◀ 이전: 15장. Python 3.13 자유 스레드와 서브 인터프리터](ch15-Python313자유스레드와서브인터프리터.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트, 디버깅과 성능 프로파일링 ▶](ch17-테스트_디버깅과성능프로파일링.md)

---

지금까지 클라이언트 관점에서 외부 API와 데이터베이스를 비동기로 호출하고, CPU 바운드 작업을 스레드·프로세스·자유 스레드로 분산하는 방법을 살펴보았습니다. 이번 장에서는 반대로 **수천 개의 동시 연결을 처리하는 비동기 네트워크 서버**를 직접 설계하고 구현해 봅니다. Python 표준 라이브러리의 `asyncio` Streams API로 TCP 서버를 구축하고, 메시지 프레이밍과 백프레셔(Backpressure)를 다룬 뒤, 실무에서 널리 쓰이는 `websockets` 라이브러리로 실시간 WebSocket 서버까지 확장합니다.

---

## 16.1 asyncio Streams API 아키텍처와 백프레셔

`asyncio`는 저수준 콜백 기반의 `Protocol` / `Transport` 추상화 위에, 코루틴으로 편하게 읽고 쓸 수 있는 고수준 **Streams API**(`StreamReader`, `StreamWriter`)를 제공합니다. 내부적으로는 운영체제의 비동기 I/O 멀티플렉서(`epoll`, `kqueue`, `IOCP`)가 수천 개의 소켓 디스크립터를 감시하고, 데이터가 도착하거나 송신 버퍼에 여유가 생길 때만 해당 태스크를 깨웁니다.

```mermaid
flowchart LR
    C1["클라이언트 1"] <-->|TCP 소켓| L["이벤트 루프 (epoll/kqueue/IOCP)"]
    C2["클라이언트 2"] <-->|TCP 소켓| L
    C3["클라이언트 N"] <-->|TCP 소켓| L
    L <--> H1["handle_client() Task 1\n(StreamReader / StreamWriter)"]
    L <--> H2["handle_client() Task 2\n(StreamReader / StreamWriter)"]
    L <--> H3["handle_client() Task N\n(StreamReader / StreamWriter)"]
```

### 핵심 함수와 메서드

| API | 역할 | 주의할 점 |
| :--- | :--- | :--- |
| `asyncio.start_server(cb, host, port)` | TCP 서버 소켓을 열고 연결마다 `cb(reader, writer)` 태스크 생성 | `async with server: await server.serve_forever()` 패턴 권장 |
| `asyncio.open_connection(host, port)` | TCP 클라이언트 연결 생성, `(reader, writer)` 반환 | 타임아웃과 함께 `asyncio.timeout()` 적용 |
| `await reader.readexactly(n)` | 정확히 `n`바이트를 읽을 때까지 대기 | EOF가 먼저 오면 `IncompleteReadError` 발생 |
| `await reader.readline()` | `\n`이 나올 때까지 읽기 | 악의적 클라이언트의 메모리 공격 방지를 위해 `limit` 설정 |
| `writer.write(data)` | **동기 메서드**. 내부 송신 버퍼에 데이터를 적재만 함 | 실제로 네트워크에 전송 완료될 때까지 기다리지 않음 |
| `await writer.drain()` | 버퍼가 임계치(high-water mark) 아래로 내려갈 때까지 일시 중단 | **백프레셔**를 위해 `write()` 직후 주기적으로 반드시 호출 |
| `writer.close()` / `await writer.wait_closed()` | 소켓 종료 시작 및 실제 리소스 정리 완료 대기 | `close()`만 호출하면 연결이 완전히 닫히기 전에 종료될 수 있음 |

> [!IMPORTANT]
> `writer.write(data)`만 반복 호출하고 `await writer.drain()`을 빼먹으면, 네트워크 속도가 느린 클라이언트가 연결되어 있을 때 서버 메모리의 송신 버퍼가 끝없이 커져 **OOM(Out Of Memory)** 장애로 이어집니다. `writer.transport.set_write_buffer_limits(high=65536, low=16384)`로 임계치를 명시적으로 조정하는 습관을 들이는 것이 좋습니다.

---

## 16.2 TCP 프레이밍 프로토콜과 우아한 종료

TCP는 메시지 경계가 없는 **바이트 스트림(Byte Stream)** 프로토콜입니다. 클라이언트가 `send(b'{"a":1}')`와 `send(b'{"b":2}')`를 두 번 호출해도, 서버는 한 번의 `read()`에서 두 메시지가 붙은 `b'{"a":1}{"b":2}'`를 받거나 절반만 잘린 `b'{"a":'`를 받을 수 있습니다.

따라서 실무 TCP 서버는 반드시 **메시지 프레이밍(Framing)** 규칙을 정의해야 합니다. 가장 단순하고 안정적인 방식은 **4바이트 빅엔디언 길이 접두사(Length-Prefixed) + UTF-8 JSON 페이로드**입니다.

```python
# protocol.py
import asyncio
import json
import struct
from typing import Any

HEADER_STRUCT = struct.Struct("!I")  # 4바이트 부호 없는 정수 (빅엔디언)
MAX_FRAME_SIZE = 1024 * 1024         # 1 MiB 상한 (악의적 대용량 프레임 방어)


class ProtocolError(Exception):
    """프레이밍 규칙 위반 예외."""


async def read_frame(reader: asyncio.StreamReader) -> dict[str, Any] | None:
    """길이 접두사가 붙은 JSON 프레임을 읽는다. 정상 EOF면 None 반환."""
    try:
        header = await reader.readexactly(HEADER_STRUCT.size)
    except asyncio.IncompleteReadError as exc:
        if exc.partial == b"":
            return None  # 클라이언트가 깨끗하게 연결을 닫음
        raise ProtocolError(f"불완전한 헤더 수신: {len(exc.partial)}바이트") from exc

    (length,) = HEADER_STRUCT.unpack(header)
    if length == 0 or length > MAX_FRAME_SIZE:
        raise ProtocolError(f"허용 범위를 벗어난 프레임 길이: {length}")

    try:
        payload = await reader.readexactly(length)
    except asyncio.IncompleteReadError as exc:
        raise ProtocolError("페이로드 수신 중 연결이 끊김") from exc

    try:
        data = json.loads(payload.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ProtocolError(f"잘못된 JSON 페이로드: {exc}") from exc

    if not isinstance(data, dict):
        raise ProtocolError("프레임 최상위 타입은 JSON 객체(dict)여야 합니다")
    return data


async def write_frame(writer: asyncio.StreamWriter, message: dict[str, Any]) -> None:
    """dict를 길이 접두사 JSON 프레임으로 직렬화해 전송하고 백프레셔를 적용한다."""
    payload = json.dumps(message, ensure_ascii=False, separators=(",", ":")).encode("utf-8")
    if len(payload) > MAX_FRAME_SIZE:
        raise ProtocolError(f"송신 프레임이 너무 큽니다: {len(payload)}바이트")
    writer.write(HEADER_STRUCT.pack(len(payload)) + payload)
    await writer.drain()
```

### 프레이밍 규칙 설계 시 핵심 포인트

1. **최대 프레임 크기 제한**: `length` 값을 신뢰하고 그대로 `readexactly(length)`를 호출하면, 공격자가 `0xFFFFFFFF`를 보냈을 때 서버가 4GB를 대기/할당하다가 다운됩니다.
2. **정상 EOF와 비정상 단절 구분**: `IncompleteReadError.partial == b""`인 경우만 정상 종료로 취급하고, 바이트가 일부 남아 있으면 프로토콜 오류 또는 네트워크 단절로 로깅합니다.
3. **고정 헤더와 `struct.Struct` 재사용**: 모듈 수준에서 `struct.Struct("!I")`를 컴파일해 두면 매 호출마다 포맷 문자열을 파싱하는 오버헤드를 줄일 수 있습니다.

---

## 16.3 실전 TCP 브로드캐스트 채팅 서버

프레이밍 모듈 위에 여러 클라이언트가 동시에 접속해 메시지를 주고받는 비동기 채팅 서버를 구현해 봅시다. 여기서는 **느린 클라이언트가 전체 브로드캐스트를 막지 않도록** 클라이언트별 유계 큐(`asyncio.Queue(maxsize=100)`)와 전용 송신 태스크를 분리합니다.

```python
# tcp_chat_server.py
import asyncio
import logging
import signal
from dataclasses import dataclass, field
from protocol import ProtocolError, read_frame, write_frame

logger = logging.getLogger("tcp_chat")


@dataclass(slots=True)
class ClientSession:
    client_id: str
    writer: asyncio.StreamWriter
    outbox: asyncio.Queue[dict[str, str]] = field(
        default_factory=lambda: asyncio.Queue(maxsize=100)
    )


class ChatServer:
    def __init__(self, host: str = "127.0.0.1", port: int = 8888) -> None:
        self.host = host
        self.port = port
        self._clients: dict[str, ClientSession] = {}
        self._seq = 0
        self._stop_event = asyncio.Event()

    def _next_id(self) -> str:
        self._seq += 1
        return f"user-{self._seq}"

    def broadcast(self, message: dict[str, str], *, exclude: str | None = None) -> None:
        """모든 접속 클라이언트의 outbox에 논블로킹으로 메시지를 넣는다."""
        for cid, session in list(self._clients.items()):
            if cid == exclude:
                continue
            try:
                session.outbox.put_nowait(message)
            except asyncio.QueueFull:
                logger.warning("느린 클라이언트(%s) 송신 큐 포화 -> 연결 강제 종료", cid)
                session.writer.close()

    async def _sender_loop(self, session: ClientSession) -> None:
        while True:
            msg = await session.outbox.get()
            try:
                async with asyncio.timeout(5.0):
                    await write_frame(session.writer, msg)
            finally:
                session.outbox.task_done()

    async def _reader_loop(self, session: ClientSession, reader: asyncio.StreamReader) -> None:
        while True:
            try:
                async with asyncio.timeout(60.0):
                    frame = await read_frame(reader)
            except TimeoutError:
                logger.info("유휴 타임아웃으로 연결 종료: %s", session.client_id)
                return

            if frame is None:
                return

            if frame.get("type") == "ping":
                session.outbox.put_nowait({"type": "pong"})
                continue

            text = str(frame.get("text", "")).strip()
            if text:
                self.broadcast(
                    {"type": "chat", "from": session.client_id, "text": text},
                    exclude=session.client_id,
                )

    async def handle_client(
        self, reader: asyncio.StreamReader, writer: asyncio.StreamWriter
    ) -> None:
        writer.transport.set_write_buffer_limits(high=65536, low=16384)
        client_id = self._next_id()
        session = ClientSession(client_id=client_id, writer=writer)
        self._clients[client_id] = session
        peer = writer.get_extra_info("peername")
        logger.info("클라이언트 접속: %s (%s)", client_id, peer)

        session.outbox.put_nowait({"type": "welcome", "client_id": client_id})
        self.broadcast({"type": "system", "text": f"{client_id}님이 입장했습니다."}, exclude=client_id)

        try:
            async with asyncio.TaskGroup() as tg:
                reader_task = tg.create_task(self._reader_loop(session, reader))
                sender_task = tg.create_task(self._sender_loop(session))
                # reader가 정상 종료되면 sender도 취소하여 세션 정리
                await reader_task
                sender_task.cancel()
        except* ProtocolError as eg:
            logger.warning("프로토콜 오류(%s): %s", client_id, eg.exceptions)
        except* (ConnectionResetError, BrokenPipeError, TimeoutError):
            logger.info("네트워크 단절: %s", client_id)
        finally:
            self._clients.pop(client_id, None)
            self.broadcast({"type": "system", "text": f"{client_id}님이 퇴장했습니다."})
            writer.close()
            await writer.wait_closed()
            logger.info("클라이언트 종료 완료: %s", client_id)

    async def serve(self) -> None:
        loop = asyncio.get_running_loop()
        for sig in (signal.SIGINT, signal.SIGTERM):
            try:
                loop.add_signal_handler(sig, self._stop_event.set)
            except NotImplementedError:
                pass  # Windows 환경 폴백

        server = await asyncio.start_server(
            self.handle_client,
            self.host,
            self.port,
            reuse_address=True,
            backlog=256,
        )
        addrs = ", ".join(str(sock.getsockname()) for sock in server.sockets)
        logger.info("TCP 채팅 서버 대기 중: %s", addrs)

        async with server:
            await self._stop_event.wait()
            logger.info("종료 신호 수신 -> 신규 연결 수락 중단")
            server.close()
            for session in list(self._clients.values()):
                session.writer.close()
            await server.wait_closed()


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
    asyncio.run(ChatServer().serve())
```

> [!TIP]
> 위 코드처럼 `read` 루프와 `write` 루프를 분리하고, `broadcast()`가 `await write_frame()`을 직접 호출하지 않고 `outbox.put_nowait()`만 수행하게 하면 한 명의 느린 클라이언트가 다른 수천 명의 채팅 지연을 유발하는 **Head-of-Line Blocking**을 완전히 차단할 수 있습니다.

### 클라이언트 동작 검증 예제

```python
# tcp_chat_client.py
import asyncio
from protocol import read_frame, write_frame


async def main() -> None:
    reader, writer = await asyncio.open_connection("127.0.0.1", 8888)
    try:
        welcome = await read_frame(reader)
        print("수신:", welcome)
        await write_frame(writer, {"type": "ping"})
        pong = await read_frame(reader)
        print("수신:", pong)
        await write_frame(writer, {"type": "chat", "text": "안녕하세요, asyncio!"})
        await asyncio.sleep(0.2)
    finally:
        writer.close()
        await writer.wait_closed()


if __name__ == "__main__":
    asyncio.run(main())
```

실행 결과 예시:

```text
수신: {'type': 'welcome', 'client_id': 'user-1'}
수신: {'type': 'pong'}
```

---

## 16.4 WebSocket 비동기 서버 실전

브라우저나 모바일 앱과 양방향 실시간 통신이 필요할 때는 TCP 위에 표준 핸드셰이크·프레이밍·하트비트(Ping/Pong)가 내장된 **WebSocket**을 사용합니다. Python에서는 `websockets` 라이브러리(14.x 이상 기준 `websockets.asyncio.server`)가 간결하고 빠릅니다.

```bash
pip install "websockets>=14.0"
```

### 룸(Room) 기반 실시간 알림/채팅 WebSocket 서버

```python
# ws_server.py
import asyncio
import json
import logging
import signal
from collections import defaultdict
from urllib.parse import parse_qs, urlparse

from websockets.asyncio.server import ServerConnection, serve
from websockets.exceptions import ConnectionClosed

logger = logging.getLogger("ws_server")


class RoomHub:
    """룸별 WebSocket 연결 관리 및 브로드캐스트 허브."""

    def __init__(self) -> None:
        self._rooms: dict[str, set[ServerConnection]] = defaultdict(set)

    def join(self, room: str, ws: ServerConnection) -> None:
        self._rooms[room].add(ws)

    def leave(self, room: str, ws: ServerConnection) -> None:
        conns = self._rooms.get(room)
        if not conns:
            return
        conns.discard(ws)
        if not conns:
            del self._rooms[room]

    async def broadcast(self, room: str, payload: dict[str, object]) -> None:
        conns = list(self._rooms.get(room, ()))
        if not conns:
            return
        raw = json.dumps(payload, ensure_ascii=False)
        results = await asyncio.gather(
            *(conn.send(raw) for conn in conns),
            return_exceptions=True,
        )
        for conn, result in zip(conns, results):
            if isinstance(result, Exception):
                logger.debug("브로드캐스트 실패로 연결 정리: %s (%r)", conn.remote_address, result)
                self.leave(room, conn)


hub = RoomHub()


async def ws_handler(ws: ServerConnection) -> None:
    parsed = urlparse(ws.request.path if ws.request else "/")
    params = parse_qs(parsed.query)
    room = params.get("room", ["general"])[0]
    user = params.get("user", ["anon"])[0]

    hub.join(room, ws)
    logger.info("입장: room=%s user=%s total=%d", room, user, len(hub._rooms[room]))
    await hub.broadcast(room, {"type": "join", "room": room, "user": user})

    try:
        async for raw_message in ws:
            try:
                data = json.loads(raw_message)
            except json.JSONDecodeError:
                await ws.send(json.dumps({"type": "error", "message": "유효한 JSON이 아닙니다"}))
                continue

            await hub.broadcast(
                room,
                {
                    "type": "message",
                    "room": room,
                    "user": user,
                    "text": str(data.get("text", "")),
                },
            )
    except ConnectionClosed as exc:
        logger.info("연결 종료: user=%s code=%s reason=%s", user, exc.code, exc.reason)
    finally:
        hub.leave(room, ws)
        await hub.broadcast(room, {"type": "leave", "room": room, "user": user})


async def main() -> None:
    stop = asyncio.Event()
    loop = asyncio.get_running_loop()
    for sig in (signal.SIGINT, signal.SIGTERM):
        try:
            loop.add_signal_handler(sig, stop.set)
        except NotImplementedError:
            pass

    async with serve(
        ws_handler,
        "0.0.0.0",
        8765,
        ping_interval=20,   # 20초마다 Ping 전송
        ping_timeout=20,    # 20초 내 Pong 미응답 시 연결 정리
        max_size=2**20,     # 최대 메시지 1 MiB
    ):
        logger.info("WebSocket 서버 실행 중: ws://0.0.0.0:8765")
        await stop.wait()


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
    asyncio.run(main())
```

### 자동 재연결 WebSocket 클라이언트

네트워크가 순간적으로 끊길 수 있는 환경에서는 `websockets.asyncio.client.connect()`를 `async for`로 감싸면 지수 백오프 재연결이 내장된 클라이언트를 매우 간결하게 작성할 수 있습니다.

```python
# ws_client.py
import asyncio
import json
from websockets.asyncio.client import connect
from websockets.exceptions import ConnectionClosed


async def listen_with_reconnect(uri: str) -> None:
    async for ws in connect(uri):
        try:
            await ws.send(json.dumps({"text": "재연결 클라이언트 인사"}))
            async for message in ws:
                print("수신:", message)
        except ConnectionClosed:
            print("연결 끊김 감지 -> 자동 재연결 시도...")
            continue


if __name__ == "__main__":
    asyncio.run(listen_with_reconnect("ws://127.0.0.1:8765/?room=dev&user=alice"))
```

---

## 16.5 프로덕션 서버 운영 체크리스트와 흔한 함정

1. **파일 디스크립터 상한(`ulimit -n`) 확인**: Linux 기본값(1024)에서는 동시 접속자 1,000명도 채 못 채우고 `OSError: [Errno 24] Too many open files`가 발생합니다. 운영 환경에서는 `ulimit -n 65536` 또는 systemd `LimitNOFILE=65536`을 반드시 설정합니다.
2. **하트비트(Ping/Pong)와 유휴 타임아웃**: 반쯤 열린 소켓(half-open TCP connection)은 OS가 수십 분 뒤에야 감지합니다. 서버 단에서 명시적으로 `ping_interval`/`ping_timeout` 또는 `asyncio.timeout()`을 걸어야 메모리 누수를 막을 수 있습니다.
3. **느린 소비자(Slow Consumer) 격리**: 브로드캐스트 시 `asyncio.gather()` 대신 클라이언트별 유계 큐와 송신 태스크를 두면, 한 클라이언트가 패킷을 안 받아도 전체 지연이 튀지 않습니다.
4. **종료 시 `server.close()`와 `wait_closed()`**: 배포 중 컨테이너가 `SIGTERM`을 받았을 때 신규 연결만 막고 기존 요청을 마무리한 뒤 빠져나가야 데이터 손실이 없습니다.
5. **TLS 종료(Termination) 위치**: 대용량 서비스에서는 Nginx, Envoy, AWS ALB에서 TLS(wss://)를 종료하고 내부망에서는 평문 또는 mTLS로 `asyncio` 서버에 프록시하는 구성이 CPU 효율과 인증서 관리 면에서 유리합니다.

> [!WARNING]
> `asyncio.create_task()`로 만든 백그라운드 태스크의 참조를 변수나 `set`에 보관하지 않으면, Python 가비지 컬렉터(GC)가 실행 중인 태스크를 중간에 수거해 버릴 수 있습니다. 가능한 한 `asyncio.TaskGroup`을 사용해 태스크 수명을 구조적으로 관리하세요.

---

## 요약

- `asyncio` Streams API(`StreamReader`/`StreamWriter`)는 콜백 없이 직관적으로 고성능 TCP 서버를 구현하게 해 주며, `writer.write()` 뒤에는 백프레셔를 위해 반드시 `await writer.drain()`을 호출해야 합니다.
- TCP는 메시지 경계가 없으므로 **길이 접두사 + 최대 프레임 크기 제한**으로 프레이밍하고, 정상 EOF와 비정상 단절을 명확히 구분해야 합니다.
- 브로드캐스트 서버는 클라이언트별 유계 `outbox` 큐와 전용 송신 태스크를 분리해야 느린 소비자로 인한 전체 지연을 막을 수 있습니다.
- `websockets` 라이브러리의 `serve()`와 `async for ws in connect()` 패턴으로 하트비트, 룸 관리, 자동 재연결이 포함된 실시간 서버·클라이언트를 손쉽게 구축할 수 있습니다.

---

## 연습문제

1. **프레이밍 확장**: `protocol.py`의 헤더를 4바이트 길이 접두사에서 `(1바이트 버전, 1바이트 메시지 타입, 4바이트 길이)` 구조(`!BBI`)로 확장하고, 버전이 맞지 않으면 `ProtocolError`를 발생시키세요.
2. **명령어 지원 TCP 서버**: 16.3절의 채팅 서버에 `/who`(현재 접속자 목록 반환)와 `/nick 새이름`(닉네임 변경) 명령을 추가하세요.
3. **WebSocket 히스토리 버퍼**: 16.4절의 `RoomHub`에 룸별 `collections.deque(maxlen=20)`을 추가해, 신규 입장자가 최근 20개의 메시지를 즉시 받을 수 있도록 개선하세요.
4. **백프레셔 부하 테스트**: 의도적으로 `read()`를 느리게 호출하는 TCP 클라이언트를 연결하고, 서버의 `outbox` 포화 시 해당 클라이언트만 정상적으로 퇴장하며 다른 클라이언트의 지연이 유지되는지 검증하세요.

---

[◀ 이전: 15장. Python 3.13 자유 스레드와 서브 인터프리터](ch15-Python313자유스레드와서브인터프리터.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트, 디버깅과 성능 프로파일링 ▶](ch17-테스트_디버깅과성능프로파일링.md)
