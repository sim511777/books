# 7장. 소켓 프로그래밍 기초: TCP 에코 서버

[◀ 이전: 6장. TCP 흐름 제어, 혼잡 제어, 재전송](ch06-TCP흐름제어_혼잡제어_재전송.md) | [📖 목차](00-목차.md) | [다음: 8장. UDP 소켓과 멀티캐스트: 프로토콜 설계 ▶](ch08-UDP소켓과멀티캐스트_프로토콜설계.md)

---

앞선 장에서 UDP/TCP 헤더, 3-Way Handshake, 상태 머신, 흐름·혼잡 제어를 살펴보았다. 이제 OS 커널의 네트워크 스택을 사용자 공간 프로그램과 연결하는 표준 인터페이스인 **소켓(Socket) API** 를 직접 다뤄본다. 이 장에서는 POSIX 소켓 호출의 전체 수명 주기를 정리하고, **C** 와 **Python 3.12** 로 실전 수준의 TCP 에코 서버와 클라이언트를 구현한 뒤, TCP 바이트 스트림을 안전하게 다루기 위한 **길이 접두사(Length-Prefix) 프레이밍** 과 **Graceful Shutdown** 패턴까지 완성한다.

---

## 1. TCP 소켓 API 수명 주기

TCP 소켓 프로그래밍은 서버와 클라이언트가 각각 정해진 시스템 콜 순서를 따른다.

```mermaid
flowchart TB
    subgraph Server["서버 (Passive Open)"]
        S1["socket()"] --> S2["setsockopt(SO_REUSEADDR)"]
        S2 --> S3["bind()"]
        S3 --> S4["listen(backlog)"]
        S4 --> S5["accept() - 연결 대기"]
        S5 --> S6["recv() / send() 반복"]
        S6 --> S7["close(conn_fd)"]
        S7 -.->|"다음 연결 수락"| S5
    end
    subgraph Client["클라이언트 (Active Open)"]
        C1["socket()"] --> C2["connect()"]
        C2 --> C3["send() / recv() 반복"]
        C3 --> C4["close(sock_fd)"]
    end
    C2 -.->|"3-Way Handshake"| S5
    C3 -.->|"바이트 스트림"| S6
```

### 주요 시스템 콜과 주의점

| 시스템 콜 | 역할 | 실무 주의점 |
| :--- | :--- | :--- |
| `socket(domain, type, proto)` | 소켓 파일 디스크립터 생성 | IPv4/IPv6 듀얼 스택 대응 시 `getaddrinfo()` 결과 사용 권장 |
| `setsockopt(...)` | 소켓 옵션 설정 | 서버는 반드시 `bind()` 전에 `SO_REUSEADDR = 1` 설정 |
| `bind(addr)` | 로컬 IP와 포트 할당 | `0.0.0.0`은 모든 인터페이스, `127.0.0.1`은 로컬 루프백 전용 |
| `listen(backlog)` | 리스닝 상태 전환 | `backlog`는 Accept Queue 최대 크기(`somaxconn` 상한 적용) |
| `accept()` | 완료된 연결을 꺼내 **새 소켓** 반환 | 리스닝 소켓과 클라이언트 통신 소켓은 서로 다른 파일 디스크립터 |
| `send()` / `recv()` | 데이터 송수신 | **부분 송수신(Short Write / Short Read)** 이 언제든 발생 가능 |
| `close()` | 파일 디스크립터 닫기 | `recv()`가 `0`바이트(`b""`)를 반환하면 상대가 정상 `FIN`(EOF)을 보낸 것 |

> [!IMPORTANT]
> **`send()`는 요청한 모든 바이트를 다 보내지 않을 수 있다.**
> 송신 버퍼 여유 공간이 부족하거나 시그널 인터럽트(`EINTR`)가 걸리면 `send()`는 일부 바이트만 전송하고 그 개수를 반환한다. 따라서 C에서는 반드시 루프로 남은 바이트를 끝까지 보내고, Python에서는 `sendall()`을 사용해야 한다.

---

## 2. 네트워크 바이트 오더 (Endianness)

CPU 아키텍처마다 멀티바이트 정수를 메모리에 배치하는 순서(리틀 엔디안 vs 빅 엔디안)가 다르다. 네트워크 프로토콜은 혼란을 막기 위해 항상 **빅 엔디안(Big-Endian, 네트워크 바이트 오더)** 을 표준으로 사용한다.

| C 함수 | Python `struct` 포맷 | 역할 |
| :--- | :--- | :--- |
| `htons()` / `ntohs()` | `!H` | 16비트 부호 없는 정수 변환 (포트 번호 등) |
| `htonl()` / `ntohl()` | `!I` | 32비트 부호 없는 정수 변환 (길이 접두사, IPv4 등) |

---

## 3. C(POSIX) 기반 TCP 에코 서버

운영 환경에서 가장 기본이 되는 C POSIX 소켓 에코 서버다. `SO_REUSEADDR`, `SIGPIPE` 방지(`MSG_NOSIGNAL`), 부분 쓰기 방지 `send_all()`을 포함한다.

```c
// echo_server.c
// 컴파일: gcc -O2 -Wall -Wextra -o echo_server echo_server.c
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/in.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

static ssize_t send_all(int fd, const char *buf, size_t len) {
    size_t sent = 0;
    while (sent < len) {
        ssize_t n = send(fd, buf + sent, len - sent, MSG_NOSIGNAL);
        if (n < 0) {
            if (errno == EINTR) continue;
            return -1;
        }
        sent += (size_t)n;
    }
    return (ssize_t)sent;
}

static void handle_client(int client_fd, const struct sockaddr_in *addr) {
    char ip[INET_ADDRSTRLEN];
    inet_ntop(AF_INET, &addr->sin_addr, ip, sizeof(ip));
    printf("[+] Connected: %s:%d\n", ip, ntohs(addr->sin_port));

    char buf[4096];
    for (;;) {
        ssize_t n = recv(client_fd, buf, sizeof(buf), 0);
        if (n > 0) {
            if (send_all(client_fd, buf, (size_t)n) < 0) {
                perror("send_all");
                break;
            }
        } else if (n == 0) {
            printf("[-] Disconnected (EOF): %s:%d\n", ip, ntohs(addr->sin_port));
            break;
        } else {
            if (errno == EINTR) continue;
            perror("recv");
            break;
        }
    }
    close(client_fd);
}

int main(int argc, char *argv[]) {
    int port = (argc > 1) ? atoi(argv[1]) : 9000;
    signal(SIGPIPE, SIG_IGN);

    int listen_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (listen_fd < 0) {
        perror("socket");
        return 1;
    }

    int opt = 1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    struct sockaddr_in srv = {0};
    srv.sin_family = AF_INET;
    srv.sin_addr.s_addr = htonl(INADDR_ANY);
    srv.sin_port = htons((uint16_t)port);

    if (bind(listen_fd, (struct sockaddr *)&srv, sizeof(srv)) < 0) {
        perror("bind");
        close(listen_fd);
        return 1;
    }
    if (listen(listen_fd, 128) < 0) {
        perror("listen");
        close(listen_fd);
        return 1;
    }

    printf("C TCP Echo Server listening on 0.0.0.0:%d\n", port);
    for (;;) {
        struct sockaddr_in cli;
        socklen_t cli_len = sizeof(cli);
        int client_fd = accept(listen_fd, (struct sockaddr *)&cli, &cli_len);
        if (client_fd < 0) {
            if (errno == EINTR) continue;
            perror("accept");
            continue;
        }
        handle_client(client_fd, &cli);
    }
    close(listen_fd);
    return 0;
}
```

> [!WARNING]
> **SIGPIPE를 무시하지 않으면 서버 프로세스가 즉시 종료된다.**
> 상대방이 연결을 닫아 `RST`를 보낸 소켓에 리눅스에서 `send()`/`write()`를 호출하면 커널이 `SIGPIPE` 시그널을 발생시킨다. 기본 동작은 **프로세스 강제 종료** 다. 반드시 `signal(SIGPIPE, SIG_IGN)` 또는 `MSG_NOSIGNAL` 플래그를 사용해야 한다.

---

## 4. Python 3.12: 길이 접두사(Length-Prefix) 프레이밍 에코 서버

4장에서 확인했듯 TCP는 바이트 스트림이므로, 메시지가 병합되거나 쪼개져 도착해도 정확히 복원하려면 프레이밍이 필수다. 가장 깔끔하고 바이너리 안전한 방식은 **4바이트 빅 엔디안 길이 접두사(`!I`) + 본문(payload)** 구조다.

```text
+-----------------------------------+-----------------------------------+
|  Length (4 bytes, Big-Endian !I)  |        Payload (Length bytes)     |
+-----------------------------------+-----------------------------------+
```

### 4.1 서버 코드 (`framed_echo_server.py`)

```python
import logging
import signal
import socket
import struct
import threading

HEADER_FMT = "!I"
HEADER_SIZE = struct.calcsize(HEADER_FMT)
MAX_FRAME_SIZE = 10 * 1024 * 1024  # 10 MiB (비정상 길이 DoS 방어)

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")


def recv_exact(conn: socket.socket, size: int) -> bytes | None:
    """정확히 size 바이트를 읽는다. 정상 EOF면 None, 불완전 종료면 ConnectionError."""
    buf = bytearray()
    while len(buf) < size:
        chunk = conn.recv(size - len(buf))
        if not chunk:
            if not buf:
                return None  # 메시지 경계에서 깔끔하게 종료
            raise ConnectionError(f"불완전한 프레임 수신 ({len(buf)}/{size} bytes)")
        buf.extend(chunk)
    return bytes(buf)


def recv_frame(conn: socket.socket) -> bytes | None:
    header = recv_exact(conn, HEADER_SIZE)
    if header is None:
        return None
    (length,) = struct.unpack(HEADER_FMT, header)
    if length > MAX_FRAME_SIZE:
        raise ValueError(f"허용 최대 프레임 크기 초과: {length} bytes")
    return recv_exact(conn, length)


def send_frame(conn: socket.socket, payload: bytes) -> None:
    header = struct.pack(HEADER_FMT, len(payload))
    conn.sendall(header + payload)


def handle_client(conn: socket.socket, addr: tuple[str, int]) -> None:
    logging.info("연결 수립: %s:%d", addr[0], addr[1])
    conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
    conn.settimeout(60.0)
    try:
        while (payload := recv_frame(conn)) is not None:
            logging.info("[%s:%d] 수신 %dB", addr[0], addr[1], len(payload))
            send_frame(conn, payload)
    except (ConnectionError, TimeoutError, ValueError, OSError) as exc:
        logging.warning("[%s:%d] 연결 오류: %s", addr[0], addr[1], exc)
    finally:
        conn.close()
        logging.info("연결 종료: %s:%d", addr[0], addr[1])


def serve(host: str = "127.0.0.1", port: int = 9001) -> None:
    stop_event = threading.Event()

    def _handle_sig(signum: int, _frame: object) -> None:
        logging.info("종료 시그널(%d) 수신, 서버를 중지합니다.", signum)
        stop_event.set()

    signal.signal(signal.SIGINT, _handle_sig)
    signal.signal(signal.SIGTERM, _handle_sig)

    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as srv:
        srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        srv.bind((host, port))
        srv.listen(128)
        srv.settimeout(0.5)  # stop_event를 주기적으로 확인하기 위한 짧은 타임아웃
        logging.info("Framed TCP Echo Server listening on %s:%d", host, port)

        while not stop_event.is_set():
            try:
                conn, addr = srv.accept()
            except TimeoutError:
                continue
            t = threading.Thread(target=handle_client, args=(conn, addr), daemon=True)
            t.start()


if __name__ == "__main__":
    serve()
```

### 4.2 클라이언트 코드 (`framed_echo_client.py`)

```python
import socket
from framed_echo_server import recv_frame, send_frame


def main() -> None:
    messages = [
        "안녕하세요, TCP 소켓!".encode("utf-8"),
        "A" * 10000,  # 단일 MSS(1460B)를 크게 넘는 대용량 메시지
    ]
    with socket.create_connection(("127.0.0.1", 9001), timeout=5.0) as cli:
        cli.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
        for raw in messages:
            data = raw if isinstance(raw, bytes) else raw.encode("utf-8")
            send_frame(cli, data)
            echoed = recv_frame(cli)
            assert echoed == data, "에코 불일치!"
            print(f"전송={len(data)}B, 수신={len(echoed)}B -> 일치")


if __name__ == "__main__":
    main()
```

서버와 클라이언트를 각각 실행한 결과:

```text
# 서버
2026-12-25 20:30:11 [INFO] Framed TCP Echo Server listening on 127.0.0.1:9001
2026-12-25 20:30:15 [INFO] 연결 수립: 127.0.0.1:54120
2026-12-25 20:30:15 [INFO] [127.0.0.1:54120] 수신 28B
2026-12-25 20:30:15 [INFO] [127.0.0.1:54120] 수신 10000B
2026-12-25 20:30:15 [INFO] 연결 종료: 127.0.0.1:54120

# 클라이언트
전송=28B, 수신=28B -> 일치
전송=10000B, 수신=10000B -> 일치
```

`10,000`바이트 메시지는 커널 내부에서 여러 세그먼트로 나뉘어 전송되지만, `recv_exact()`와 4바이트 길이 헤더 덕분에 항상 원래 메시지 단위로 정확히 복원된다.

---

## 5. 실무 체크리스트: 흔한 함정 피하기

1. **프레임 최대 크기 제한 누락**: `MAX_FRAME_SIZE`를 검사하지 않으면 악의적인 클라이언트가 길이를 `0xFFFFFFFF`(4GB)로 보내 서버 메모리를 고갈(OOM)시킬 수 있다.
2. **타임아웃 미설정**: `conn.settimeout()` 없이 `recv()`를 호출하면 반개방(Half-Open) 연결에서 스레드가 영원히 묶인다.
3. **클라이언트 연결마다 스레드 생성의 한계**: 스레드당 스택 메모리(리눅스 기본 8MB)와 컨텍스트 스위칭 비용 때문에 수만 개의 동시 연결에는 적합하지 않다. 이 한계를 해결하는 I/O 멀티플렉싱(`epoll`/`kqueue`)은 9장에서 다룬다.
4. **로컬 IP 하드코딩**: `127.0.0.1`로 바인딩하면 컨테이너 외부나 다른 호스트에서 접속할 수 없고, 반대로 내부 전용 서비스를 `0.0.0.0`으로 열면 의도치 않게 외부에 노출된다.

---

## 요약

- TCP 서버는 `socket()` → `setsockopt(SO_REUSEADDR)` → `bind()` → `listen()` → `accept()` → `recv()`/`send()` → `close()` 순서를 따른다.
- 멀티바이트 정수는 항상 네트워크 바이트 오더(빅 엔디안)로 변환하며, `send()`의 부분 전송과 C 환경의 `SIGPIPE`를 반드시 방어해야 한다.
- TCP 바이트 스트림의 메시지 경계를 보존하려면 **길이 접두사(Length-Prefix) 프레이밍** 과 `recv_exact()` 조합이 가장 안전하며, 반드시 최대 프레임 크기를 검증해야 한다.
- 블로킹 스레드-퍼-커넥션 모델은 단순하지만 동시 접속자 수가 늘어나면 메모리·스케줄링 한계에 부딪힌다.

---

## 연습문제

1. 위 `framed_echo_server.py`에서 `send_frame()`의 `header + payload` 대신 `header`를 1바이트씩 쪼개어 전송하도록 클라이언트를 수정해도 서버가 정상적으로 원본 메시지를 복원하는지 실험해 보라.
2. `echo_server.c`에 `fork()` 또는 `pthread`를 추가해 두 개 이상의 클라이언트가 동시에 접속해 에코를 주고받을 수 있도록 확장하라. (좀비 프로세스 방지용 `SIGCHLD` 처리 포함)
3. `framed_echo_server.py`의 길이 접두사를 4바이트 빅 엔디안(`!I`)에서 4바이트 리틀 엔디안(`<I`)으로 바꾼 뒤 기존 클라이언트로 접속했을 때 어떤 오류가 발생하는지 설명하고, 이를 막기 위한 프로토콜 버전/매직 바이트 설계 아이디어를 제안하라.
4. 클라이언트가 응답을 기다리지 않고 100개의 메시지를 연속으로 보낸(Pipelining) 뒤 100개의 응답을 한꺼번에 읽도록 수정해 보고, 프레이밍이 없다면 어떤 문제가 생기는지 확인하라.

---

[◀ 이전: 6장. TCP 흐름 제어, 혼잡 제어, 재전송](ch06-TCP흐름제어_혼잡제어_재전송.md) | [📖 목차](00-목차.md) | [다음: 8장. UDP 소켓과 멀티캐스트: 프로토콜 설계 ▶](ch08-UDP소켓과멀티캐스트_프로토콜설계.md)
