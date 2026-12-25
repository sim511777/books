# 9장. I/O 멀티플렉싱: select, poll, epoll, kqueue

[◀ 이전: 8장. UDP 소켓과 멀티캐스트, 프로토콜 설계](ch08-UDP소켓과멀티캐스트_프로토콜설계.md) | [📖 목차](00-목차.md) | [다음: 10장. DNS 원리와 이름 해석 ▶](ch10-DNS원리와이름해석.md)

---

7장에서 만든 기본 TCP 서버는 한 번에 하나의 클라이언트와 통신하거나, 연결마다 스레드(또는 프로세스)를 새로 생성해야 했습니다. 동시 접속자가 100명 수준일 때는 큰 문제가 없지만, **1만 명(C10K 문제)**, 나아가 **10만~100만 명(C100K/C10M)**으로 늘어나면 스레드 스택 메모리와 컨텍스트 스위칭 비용만으로 서버가 멈춰 버립니다.

이 장에서는 적은 수의 스레드로 수만 개의 소켓을 효율적으로 감시하는 **I/O 멀티플렉싱(I/O Multiplexing)**의 진화 과정(`select` → `poll` → `epoll`/`kqueue`)을 내부 자료구조와 함께 살펴보고, Linux `epoll`의 **레벨 트리거(LT)**와 **엣지 트리거(ET)** 모드를 Python 코드로 직접 구현해 봅니다.

---

## 9.1 왜 I/O 멀티플렉싱이 필요한가?

스레드-퍼-커넥션(Thread-per-Connection) 모델의 비용을 단순 계산해 봅시다.

- Linux 기본 스레드 스택 크기: 보통 8MB (가상 메모리, 실제 사용 페이지에 따라 RSS 증가)
- 동시 접속 10,000개 = 스레드 10,000개
  - 커널 스케줄러의 런큐 탐색 및 컨텍스트 스위칭(레지스터 저장/복원, CPU 캐시·TLB 무효화) 비용이 급증
  - 대부분 연결은 데이터를 기다리며 **유휴 상태(Idle)**인데도 스레드 자원을 계속 점유

### 주요 I/O 모델 비교

```mermaid
flowchart LR
    subgraph BIO["Blocking I/O"]
        B1["recv() 호출"] --> B2["데이터 대기 (스레드 정지)"] --> B3["커널→유저 복사 후 반환"]
    end
    subgraph MUX["I/O Multiplexing"]
        M1["epoll_wait()로 다수 FD 감시"] --> M2["준비된 FD만 반환"] --> M3["해당 FD에 recv()/send()"]
    end
```

1. **Blocking I/O**: 데이터가 도착할 때까지 스레드가 슬립 상태에 빠집니다.
2. **Non-blocking I/O**: 데이터가 없으면 즉시 `EAGAIN`/`EWOULDBLOCK` 에러를 반환합니다. 단순히 `while` 루프로 반복 호출하면(Busy Polling) CPU 사용률이 100%가 됩니다.
3. **I/O Multiplexing (`select`, `poll`, `epoll`, `kqueue`)**: 단일 시스템 콜로 수천 개의 파일 디스크립터(FD)를 커널에 맡겨 감시하고, **실제로 읽기/쓰기가 준비된 FD 목록만** 돌려받습니다.
4. **Asynchronous I/O (`IOCP`, `io_uring`)**: I/O 요청 자체를 큐에 제출하고, **커널이 데이터 복사까지 완료했을 때** 통지(Completion)를 받습니다.

---

## 9.2 `select`와 `poll`: 고전적 멀티플렉싱의 원리와 한계

### `select()`의 동작과 구조적 한계

`select()`는 POSIX 표준으로 거의 모든 OS에서 동작하지만, 현대 고성능 서버에는 치명적인 한계가 있습니다.

```c
int select(int nfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```

- **FD 개수 제한**: `fd_set`은 고정 크기 비트맵이며 Linux에서 기본 `FD_SETSIZE`는 **1,024**입니다. FD 번호가 1,024 이상이면 `FD_SET`이 메모리 침범(Buffer Overflow)을 일으킬 수 있습니다.
- **매 호출마다 복사 및 재설정**: 커널이 `readfds` 비트맵을 직접 덮어써서 반환하므로, 애플리케이션은 매 루프마다 감시할 FD 집합을 다시 복사해 넘겨야 합니다.
- **$O(N)$ 스캔 비용**: 커널은 `0`부터 `nfds - 1`까지 모든 비트를 선형 탐색해야 하며, 유저 공간도 반환 후 어느 FD가 켜졌는지 처음부터 다시 훑어야 합니다.

### `poll()`의 개선점과 남은 한계

`poll()`은 비트맵 대신 `struct pollfd` 배열을 사용합니다.

```c
struct pollfd {
    int   fd;       // 감시할 파일 디스크립터
    short events;   // 관심 이벤트 (POLLIN, POLLOUT 등)
    short revents;  // 커널이 채워 주는 발생 이벤트
};
```

- `FD_SETSIZE(1024)` 제한이 사라졌고, 입력(`events`)과 출력(`revents`)이 분리되어 매 루프마다 재설정할 필요가 없어졌습니다.
- 그러나 **여전히 매 호출마다 전체 배열을 유저→커널로 복사**하고, 커널이 배열 전체를 $O(N)$으로 순회해야 한다는 근본적 한계는 그대로입니다.

---

## 9.3 Linux `epoll` 내부 구조와 동작 원리

Linux 2.6에서 도입된 `epoll`은 감시 대상 등록과 이벤트 대기를 **완전히 분리**해 $O(N)$ 문제를 해결했습니다.

| 시스템 콜 | 역할 | 시간 복잡도 |
| --- | --- | --- |
| `epoll_create1(flags)` | 커널 내부에 epoll 인스턴스 생성 (FD 반환) | $O(1)$ |
| `epoll_ctl(epfd, op, fd, event)` | 감시할 FD 추가(`ADD`), 수정(`MOD`), 삭제(`DEL`) | $O(\log N)$ |
| `epoll_wait(epfd, events, maxevents, timeout)` | 준비된 이벤트 목록 반환 | $O(\text{준비된 FD 수})$ |

### 커널 내부 자료구조: Red-Black Tree + Ready List

```mermaid
flowchart TB
    APP["유저 공간 프로세스"] -->|"epoll_ctl(ADD/MOD/DEL)"| RBT["커널: Red-Black Tree\n(전체 감시 대상 FD 저장)"]
    NIC["NIC 인터럽트 / 소켓 버퍼"] -->|"콜백 함수 (ep_poll_callback)"| RL["커널: Ready List (연결 리스트)\n(이벤트가 발생한 FD만 적재)"]
    RL -->|"epoll_wait()"| APP
```

1. 애플리케이션이 `epoll_ctl(EPOLL_CTL_ADD)`로 FD를 등록하면 커널은 이를 **레드-블랙 트리(RB-Tree)**에 저장하고, 해당 소켓의 대기 큐에 콜백 함수를 연결합니다.
2. 네트워크 패킷이 도착해 소켓 수신 버퍼가 채워지면, 커널의 콜백이 실행되어 해당 FD를 **Ready List(이중 연결 리스트)**에 넣습니다.
3. `epoll_wait()`는 전체 FD를 스캔할 필요 없이 **Ready List가 비어 있지 않은지만 확인**하고, 준비된 이벤트만 유저 공간 배열로 복사해 반환합니다.

연결이 10만 개라도 그 순간 실제로 데이터가 온 연결이 50개뿐이라면, `epoll_wait()`는 50개만 처리하면 됩니다.

---

## 9.4 레벨 트리거(LT) vs 엣지 트리거(ET)

`epoll`이 이벤트를 통지하는 방식에는 두 가지가 있습니다. 이 차이를 정확히 이해하는 것이 `epoll` 프로그래밍의 핵심입니다.

| 특성 | 레벨 트리거 (Level-Triggered, 기본값) | 엣지 트리거 (Edge-Triggered, `EPOLLET`) |
| --- | --- | --- |
| 통지 조건 | 수신 버퍼에 데이터가 **남아 있는 동안** 계속 통지 | 상태가 **없음→있음(변화 시점)**일 때 **딱 한 번** 통지 |
| 버퍼 일부만 읽었을 때 | 다음 `epoll_wait()`에서 남은 데이터에 대해 다시 통지 | 다시 통지하지 않음 (**유실/행 현상 주의!**) |
| 논블로킹 소켓 필요성 | 권장 | **필수** (`EAGAIN`까지 반복 읽기/쓰기) |
| 구현 난이도 | 낮고 안전함 | 높음 (상태 관리 주의) |
| 시스템 콜 효율 | 보통 (불필요한 재통지 가능) | 매우 높음 (이벤트 중복 최소화) |

### 상황 예시: 수신 버퍼에 100바이트가 도착했는데 앱이 40바이트만 읽은 경우

```mermaid
sequenceDiagram
    participant K as 커널 수신 버퍼 (100B 도착)
    participant LT as LT 모드 앱
    participant ET as ET 모드 앱

    K->>LT: EPOLLIN 발생 (100B)
    LT->>K: recv(40B) → 남은 데이터 60B
    K->>LT: 다음 epoll_wait()에서도 EPOLLIN 재발생 (60B)

    K->>ET: EPOLLIN 발생 (100B)
    ET->>K: recv(40B) 후 루프 종료 → 남은 60B
    Note over K,ET: 새 패킷이 오지 않으면<br/>epoll_wait()가 영원히 깨어나지 않음!
```

> [!IMPORTANT]
> **엣지 트리거(ET) 사용 시 철칙**
> 1. 반드시 `sock.setblocking(False)`(C에서는 `O_NONBLOCK`)로 논블로킹 모드를 설정하세요.
> 2. `EPOLLIN` 이벤트를 받으면 `BlockingIOError`(`EAGAIN`/`EWOULDBLOCK`)가 발생할 때까지 `while` 루프로 끝까지 `recv()` 하세요.
> 3. `accept()`도 동일하게 `EAGAIN`이 나올 때까지 반복 호출해야 동시 SYN 폭주 시 대기 큐의 연결을 놓치지 않습니다.

### Python `select.epoll()` 실전 코드 (ET 모드 에코 서버)

Linux 환경에서 실행할 수 있는 엣지 트리거(ET) 기반 비동기 에코 서버입니다. 부분 쓰기(Partial Write)까지 처리하기 위해 연결별 송신 버퍼를 유지합니다.

```python
# epoll_et_echo_server.py (Linux 전용)
import errno
import select
import socket

HOST = "0.0.0.0"
PORT = 9090

def set_nonblocking(sock: socket.socket) -> None:
    sock.setblocking(False)

def main() -> None:
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind((HOST, PORT))
    server.listen(128)
    set_nonblocking(server)

    epoll = select.epoll()
    # 리슨 소켓도 ET 모드로 등록
    epoll.register(server.fileno(), select.EPOLLIN | select.EPOLLET)

    conns: dict[int, socket.socket] = {}
    send_bufs: dict[int, bytearray] = {}

    def close_conn(fd: int) -> None:
        epoll.unregister(fd)
        conn = conns.pop(fd, None)
        send_bufs.pop(fd, None)
        if conn:
            conn.close()

    print(f"epoll (ET) echo server listening on {HOST}:{PORT}")

    try:
        while True:
            events = epoll.poll(timeout=1.0)
            for fd, event in events:
                if fd == server.fileno():
                    # ET 모드이므로 EAGAIN이 나올 때까지 모든 신규 연결을 accept
                    while True:
                        try:
                            client, addr = server.accept()
                        except BlockingIOError:
                            break
                        set_nonblocking(client)
                        cfd = client.fileno()
                        conns[cfd] = client
                        send_bufs[cfd] = bytearray()
                        epoll.register(cfd, select.EPOLLIN | select.EPOLLET)
                        print(f"[CONNECT] {addr[0]}:{addr[1]} (fd={cfd})")

                elif event & (select.EPOLLERR | select.EPOLLHUP):
                    print(f"[CLOSE] fd={fd} (HUP/ERR)")
                    close_conn(fd)

                else:
                    if event & select.EPOLLIN:
                        conn = conns[fd]
                        closed = False
                        # ET 모드: 수신 버퍼가 빌 때까지 반복 읽기
                        while True:
                            try:
                                chunk = conn.recv(4096)
                                if not chunk:
                                    closed = True
                                    break
                                send_bufs[fd].extend(chunk)
                            except BlockingIOError:
                                break
                            except OSError as e:
                                if e.errno not in (errno.EAGAIN, errno.EWOULDBLOCK):
                                    closed = True
                                break
                        if closed:
                            close_conn(fd)
                            continue
                        if send_bufs[fd]:
                            epoll.modify(fd, select.EPOLLIN | select.EPOLLOUT | select.EPOLLET)

                    if (event & select.EPOLLOUT or send_bufs.get(fd)) and fd in conns:
                        conn = conns[fd]
                        buf = send_bufs[fd]
                        while buf:
                            try:
                                sent = conn.send(buf)
                                del buf[:sent]
                            except BlockingIOError:
                                break
                            except OSError:
                                close_conn(fd)
                                break
                        # 보낼 데이터가 모두 소진되면 EPOLLOUT 감시 해제 (CPU 낭비 방지)
                        if fd in conns and not send_bufs[fd]:
                            epoll.modify(fd, select.EPOLLIN | select.EPOLLET)
    finally:
        epoll.unregister(server.fileno())
        epoll.close()
        server.close()

if __name__ == "__main__":
    main()
```

> [!WARNING]
> **항상 `EPOLLOUT`을 켜 두면 생기는 일**
> 소켓 송신 버퍼는 평소 대부분 비어 있습니다. 보낼 데이터가 없는데도 `EPOLLOUT`을 계속 감시하면(특히 LT 모드에서) `epoll_wait()`가 대기하지 않고 즉시 반환되어 **CPU가 100%로 치솟는 바쁜 대기(Busy Loop)**에 빠집니다. `EPOLLOUT`은 `send()`가 `EAGAIN`을 반환했거나 송신 버퍼에 남은 데이터가 있을 때만 켜고, 다 보냈으면 즉시 해제하세요.

---

## 9.5 OS별 비교: `epoll` vs `kqueue` vs `IOCP` vs `io_uring`

| 운영체제 | 기술 | 방식 | 특징 |
| --- | --- | --- | --- |
| Linux | `epoll` | Readiness (준비 통지) | RB-Tree + Ready List, LT/ET 지원 |
| macOS / BSD | `kqueue` | Readiness (준비 통지) | 소켓뿐 아니라 파일 변경, 시그널, 타이머, 프로세스 종료까지 단일 `kevent()`로 통합 |
| Windows | `IOCP` | Completion (완료 통지) | 진정한 비동기 I/O. 커널이 읽기/쓰기 버퍼 복사까지 끝낸 뒤 통지 |
| Linux 5.1+ | `io_uring` | Completion (완료 통지) | Submission Queue(SQ)와 Completion Queue(CQ)를 유저/커널이 공유해 시스템 콜 오버헤드 극소화 |

실무에서는 OS별 차이를 직접 분기하기보다 추상화 계층을 사용합니다.

- **Python**: 표준 라이브러리 `selectors.DefaultSelector` (Linux에서는 `EpollSelector`, macOS에서는 `KqueueSelector`, Windows에서는 `SelectSelector` 자동 선택) 및 `asyncio`
- **C / Node.js**: `libuv`
- **Rust**: `mio` / `tokio`
- **Go**: 런타임 내장 netpoller (`epoll`/`kqueue`/`IOCP` 자동 활용)
- **Java**: `Netty` (Linux에서는 JNI 기반 네이티브 `epoll` 및 `io_uring` 전송 지원)

### 크로스 플랫폼 Python `selectors` 예시

```python
# selector_echo.py (Linux / macOS / Windows 공통 실행)
import selectors
import socket

sel = selectors.DefaultSelector()

def accept_cb(server: socket.socket) -> None:
    conn, addr = server.accept()
    conn.setblocking(False)
    sel.register(conn, selectors.EVENT_READ, read_cb)
    print(f"[ACCEPT] {addr}")

def read_cb(conn: socket.socket) -> None:
    data = conn.recv(4096)
    if data:
        conn.sendall(data)  # 예제 단순화; 실무에서는 send 버퍼 + EVENT_WRITE 사용
    else:
        sel.unregister(conn)
        conn.close()

def main() -> None:
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(("127.0.0.1", 9091))
    server.listen(128)
    server.setblocking(False)
    sel.register(server, selectors.EVENT_READ, accept_cb)
    print(f"Using selector: {type(sel).__name__}")

    while True:
        for key, _ in sel.select():
            callback = key.data
            callback(key.fileobj)

if __name__ == "__main__":
    main()
```

---

## 9.6 멀티스레드 `epoll`에서의 고급 이슈

단일 이벤트 루프로 CPU 코어 하나를 꽉 채우면 여러 코어를 활용해야 합니다. 이때 흔히 두 가지 아키텍처를 씁니다.

1. **Multi-Reactor (`SO_REUSEPORT`)**: Nginx처럼 워커 프로세스/스레드마다 독립적인 `epoll` 인스턴스와 리스닝 소켓(`SO_REUSEPORT`)을 둡니다. 공유 상태가 없어 락 경합이 거의 없습니다.
2. **Main/Sub Reactor**: 1개 스레드가 `accept()`만 전담하고, 생성된 클라이언트 FD를 여러 워커 스레드의 `epoll`에 라운드로빈으로 분배합니다.
3. **Thundering Herd(천둥 떼) 문제와 `EPOLLEXCLUSIVE`**: 하나의 리스닝 FD를 여러 스레드가 각자의 `epoll`에 등록하면, 새 연결 1개가 올 때 모든 스레드가 동시에 깨어나는 낭비가 발생합니다. Linux 4.5+의 `EPOLLEXCLUSIVE` 플래그는 대기 중인 스레드 중 **하나만 깨우도록** 완화해 줍니다.
4. **`EPOLLONESHOT`**: 여러 워커 스레드가 하나의 `epoll`에서 이벤트를 꺼내 처리할 때, 같은 소켓에 대해 두 스레드가 동시에 `recv()`하지 않도록 한 번 이벤트가 전달되면 자동으로 감시를 비활성화합니다. 작업이 끝난 스레드가 `EPOLL_CTL_MOD`로 다시 활성화합니다.

---

## 요약

- 스레드-퍼-커넥션 모델은 동시 접속이 만 단위를 넘어가면 메모리 및 컨텍스트 스위칭 병목을 일으킵니다.
- `select`는 `FD_SETSIZE(1024)` 제한과 $O(N)$ 스캔, 매 호출 비트맵 복사 문제가 있으며, `poll`은 개수 제한을 없앴지만 여전히 $O(N)$입니다.
- `epoll`은 RB-Tree와 Ready List를 활용해 이벤트가 발생한 FD만 $O(1)$(실제 준비된 수 비례)로 반환합니다.
- **ET(Edge-Triggered)** 모드는 상태 변화 시 한 번만 통지하므로 반드시 논블로킹 소켓과 `EAGAIN`까지 반복 처리하는 루프를 사용해야 합니다.
- `EPOLLOUT`은 보낼 데이터가 남아 있을 때만 등록하고, 전송 완료 즉시 해제해야 CPU 100% 루프를 방지할 수 있습니다.

---

## 연습문제

1. `selector_echo.py`를 Linux, macOS, Windows 중 자신의 환경에서 실행하고 `Using selector: ...` 출력으로 어떤 백엔드가 선택되는지 확인하세요.
2. `epoll_et_echo_server.py`에서 `recv(4096)`을 `recv(4)`로 바꾸고, `while True` 루프 없이 한 번만 호출하도록 수정한 뒤 클라이언트가 20바이트를 보냈을 때 어떤 일이 벌어지는지(LT vs ET 비교) 실험해 보세요.
3. `epoll`에서 느린 클라이언트가 10MB 데이터를 수신할 때 `send()`가 중간에 `BlockingIOError`를 반환하는 상황을 가정하고, `send_bufs`의 메모리 무한 증가를 막기 위한 **백프레셔(Backpressure)** 전략(예: 임계치 초과 시 `EPOLLIN` 일시 중지 또는 연결 종료)을 설계해 보세요.
4. Nginx와 Redis가 각각 왜 `epoll`/`kqueue` 기반 이벤트 루프 구조를 채택했는지, 멀티코어 확장 방식(`SO_REUSEPORT` 멀티 프로세스 vs I/O 스레드)과 함께 정리해 보세요.

---

[◀ 이전: 8장. UDP 소켓과 멀티캐스트, 프로토콜 설계](ch08-UDP소켓과멀티캐스트_프로토콜설계.md) | [📖 목차](00-목차.md) | [다음: 10장. DNS 원리와 이름 해석 ▶](ch10-DNS원리와이름해석.md)
