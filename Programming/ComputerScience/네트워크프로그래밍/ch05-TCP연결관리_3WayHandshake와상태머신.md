# 5장. TCP 연결 관리: 3-Way Handshake와 상태 머신

[◀ 이전: 4장. UDP와 TCP 기초: 헤더와 포트](ch04-UDP와TCP기초_헤더와포트.md) | [📖 목차](00-목차.md) | [다음: 6장. TCP 흐름 제어, 혼잡 제어, 재전송 ▶](ch06-TCP흐름제어_혼잡제어_재전송.md)

---

TCP는 연결 지향 프로토콜이다. 데이터를 주고받기 전에 양쪽 종단점은 초기 시퀀스 번호(ISN)와 통신 옵션(MSS, Window Scale, SACK 등)을 합의해 **연결(Connection)** 을 수립하고, 통신이 끝나면 자원을 안전하게 회수하며 연결을 종료한다. 실무에서 자주 마주치는 `TIME_WAIT` 폭증, `Address already in use`, `SYN flood`, `CLOSE_WAIT` 누수 같은 장애는 모두 **TCP 상태 머신(State Machine)** 을 이해해야 원인을 정확히 진단할 수 있다.

---

## 1. 3-Way Handshake: 연결 수립

TCP는 **3-Way Handshake** 로 양방향 통신 준비 상태를 확인한다.

```mermaid
sequenceDiagram
    participant C as Client (Active Open)
    participant S as Server (Passive Open)
    Note over S: socket() -> bind() -> listen() [LISTEN]
    Note over C: connect() 호출 [SYN_SENT]
    C->>S: SYN (seq = x, MSS=1460, WS=7, SACK)
    Note over S: SYN Queue 적재 [SYN_RCVD]
    S->>C: SYN + ACK (seq = y, ack = x + 1, MSS=1460, WS=7, SACK)
    Note over C: 연결 수립 [ESTABLISHED]
    C->>S: ACK (seq = x + 1, ack = y + 1)
    Note over S: Accept Queue 이동 [ESTABLISHED]
    Note over S: accept() 반환
```

### 1.1 왜 2-Way가 아니라 3-Way인가?

2-Way(클라이언트가 `SYN` → 서버가 `SYN+ACK` 후 즉시 `ESTABLISHED`)로는 다음 두 가지 문제를 해결할 수 없다.

1. **양방향 확인 불가**: 서버는 클라이언트가 자신의 `SYN(seq=y)`과 `ACK(ack=x+1)`을 실제로 받았는지 확인할 수 없다.
2. **지연된 중복 SYN(Delayed Duplicate SYN) 오인**: 네트워크에서 오래 떠돌던 이전 연결의 `SYN`이 뒤늦게 서버에 도착하면, 서버가 혼자 연결을 열고 자원을 낭비하는 유령 연결이 생긴다. 3-Way에서는 마지막 `ACK` 단계에서 클라이언트가 자신이 요청하지 않은 연결임을 감지하고 `RST`를 보낸다.

### 1.2 ISN(Initial Sequence Number)을 0이 아니라 난수로 시작하는 이유

- 이전 연결의 지연된 세그먼트가 새 연결의 시퀀스 번호 범위와 우연히 겹치는 것을 방지한다.
- 공격자가 시퀀스 번호를 예측해 위조 패킷(TCP Session Hijacking, RST Injection)을 주입하는 것을 어렵게 만든다. 현대 OS는 암호학적 해시(예: SipHash)와 단조 증가 타이머를 조합해 4-튜플별로 고유한 ISN을 생성한다.

### 1.3 SYN Queue와 Accept Queue (backlog)

리눅스 커널은 `listen(backlog)` 시 두 개의 큐를 유지한다.

- **SYN Queue (미완료 연결 큐)**: 클라이언트의 `SYN`을 받고 `SYN+ACK`를 보낸 `SYN_RCVD` 상태의 연결을 보관한다. 크기는 `net.ipv4.tcp_max_syn_backlog` 등의 영향을 받는다.
- **Accept Queue (완료 연결 큐)**: 마지막 `ACK`까지 받아 `ESTABLISHED`가 되었지만, 아직 애플리케이션이 `accept()`로 꺼내가지 않은 연결을 보관한다. 크기는 `min(backlog, net.core.somaxconn)`이다.

> [!WARNING]
> **SYN Flood 공격과 Accept Queue 오버플로**
> - 공격자가 출발지 IP를 위조해 대량의 `SYN`을 보내면 SYN Queue가 가득 차 정상 사용자의 연결이 거부된다. 리눅스는 이를 완화하기 위해 **SYN Cookies**(`net.ipv4.tcp_syncookies = 1`)를 지원해 큐가 찼을 때 상태를 메모리에 저장하지 않고 시퀀스 번호에 암호화된 정보를 실어 검증한다.
> - 애플리케이션이 `accept()`를 느리게 호출해 Accept Queue가 가득 차면 클라이언트의 마지막 `ACK`가 무시되거나 `RST`가 반환된다(`ss -lnt`의 `Recv-Q`가 `Send-Q`와 같아진 상태로 확인).

---

## 2. 4-Way Handshake: 연결 종료

TCP는 양방향(Full-Duplex)이므로 각 방향을 독립적으로 닫아야 한다. 한쪽이 `FIN`을 보내면 **"나는 더 이상 보낼 데이터가 없다"** 는 뜻일 뿐, 반대쪽에서 오는 데이터는 계속 받을 수 있다(Half-Close 상태).

```mermaid
sequenceDiagram
    participant A as Active Closer (Client)
    participant P as Passive Closer (Server)
    Note over A,P: 양측 모두 ESTABLISHED
    A->>P: FIN (seq = u)
    Note over A: FIN_WAIT_1
    P->>A: ACK (ack = u + 1)
    Note over P: CLOSE_WAIT (남은 데이터 전송 가능)
    Note over A: FIN_WAIT_2
    Note over P: 애플리케이션이 close() 호출
    P->>A: FIN (seq = w, ack = u + 1)
    Note over P: LAST_ACK
    A->>P: ACK (ack = w + 1)
    Note over A: TIME_WAIT (2 * MSL 대기)
    Note over P: CLOSED
    Note over A: 2 * MSL 경과 후 CLOSED
```

### 2.1 Half-Close와 `shutdown()`

소켓의 `close()`는 송수신 방향을 모두 닫고 파일 디스크립터 참조 카운트를 줄인다. 반면 `shutdown(fd, SHUT_WR)`를 호출하면 수신 채널은 열어둔 채 송신 채널만 닫는 `FIN`을 보낼 수 있다. 클라이언트가 요청 본문을 다 보낸 뒤 `FIN`으로 EOF를 알리고, 서버가 응답을 끝까지 보내도록 하는 패턴에 유용하다.

---

## 3. TCP 상태 머신 전체 구조

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: passive open (listen)
    CLOSED --> SYN_SENT: active open (connect) / SYN
    LISTEN --> SYN_RCVD: rcv SYN / snd SYN+ACK
    SYN_SENT --> SYN_RCVD: rcv SYN / snd SYN+ACK
    SYN_SENT --> ESTABLISHED: rcv SYN+ACK / snd ACK
    SYN_RCVD --> ESTABLISHED: rcv ACK
    ESTABLISHED --> FIN_WAIT_1: close / snd FIN
    ESTABLISHED --> CLOSE_WAIT: rcv FIN / snd ACK
    FIN_WAIT_1 --> FIN_WAIT_2: rcv ACK
    FIN_WAIT_1 --> CLOSING: rcv FIN / snd ACK
    FIN_WAIT_2 --> TIME_WAIT: rcv FIN / snd ACK
    CLOSING --> TIME_WAIT: rcv ACK
    CLOSE_WAIT --> LAST_ACK: close / snd FIN
    LAST_ACK --> CLOSED: rcv ACK
    TIME_WAIT --> CLOSED: 2*MSL timeout
```

### 실무에서 반드시 확인해야 할 상태 진단

| 상태 | 정상 여부 및 원인 | 실무 대응 |
| :--- | :--- | :--- |
| **`SYN_RECV`** | 많으면 SYN Flood 또는 응답 패킷 유실 | 방화벽·레이트 리밋·`tcp_syncookies` 점검 |
| **`CLOSE_WAIT`** | 상대가 `FIN`을 보냈으나 **내 애플리케이션이 `close()`를 안 함** | 코드의 소켓/커넥션 누수(예외 처리, `with`문 누락) 수정 |
| **`TIME_WAIT`** | Active Closer가 정상 종료 후 `2*MSL` 대기 중 | 정상 동작. 과도하면 커넥션 풀·Keep-Alive 도입 검토 |
| **`FIN_WAIT_2`** | 상대가 `FIN`을 보내지 않고 멈춰 있음 | 상대 프로세스 행(hang) 점검, `tcp_fin_timeout` 확인 |

---

## 4. `TIME_WAIT`와 `2*MSL`의 진짜 이유

먼저 `FIN`을 보낸 쪽(Active Closer)은 마지막 `ACK`를 전송한 뒤 즉시 `CLOSED`로 가지 않고 **`2 * MSL`(Maximum Segment Lifetime)** 동안 `TIME_WAIT` 상태에 머문다. RFC 9293에서는 MSL을 2분으로 권고하지만, 리눅스 커널은 실용적으로 `TIME_WAIT` 기간을 **`60초`** 고정값으로 둔다.

### `TIME_WAIT`가 존재하는 두 가지 이유

1. **마지막 `ACK` 유실 대비**: Active Closer가 보낸 마지막 `ACK`가 유실되면 Passive Closer(`LAST_ACK` 상태)는 `FIN`을 재전송한다. Active Closer가 이미 `CLOSED`라면 `RST`를 보내 버려 정상 종료가 깨진다. `TIME_WAIT`에서 대기하면 재전송된 `FIN`을 받아 `ACK`를 다시 보낼 수 있다.
2. **이전 연결의 지연 패킷 혼입 방지**: 같은 4-튜플로 곧바로 새 연결이 열렸을 때, 네트워크에 떠돌던 이전 연결의 패킷이 새 연결에 섞이는 것을 막기 위해 패킷 최대 수명의 두 배(`2*MSL`) 동안 4-튜플 재사용을 억제한다.

### 서버에서 `TIME_WAIT`가 쌓일 때의 올바른 대처

- **잘못된 대처**: `net.ipv4.tcp_tw_recycle`을 켠다(NAT 환경에서 정상 패킷을 대량 드롭시켜 **리눅스 4.12에서 제거됨**).
- **권장 대처**:
  1. HTTP/1.1 Keep-Alive, DB·Redis 커넥션 풀을 사용해 매 요청마다 TCP 연결을 열고 닫지 않는다.
  2. 아웃바운드 연결이 많은 프록시/API 서버는 필요 시 `net.ipv4.tcp_tw_reuse = 1`(클라이언트 측 아웃바운드 연결에서 Timestamp가 있을 때만 안전하게 재사용)과 임시 포트 범위 확장을 검토한다.
  3. 리버스 프록시/서버가 먼저 연결을 닫는 설계인지(Active Closer가 서버가 되어 `TIME_WAIT`가 서버에 쌓이는지) 점검한다.

---

## 5. `SO_REUSEADDR` vs `SO_REUSEPORT`

서버를 재시작할 때 이전 프로세스가 맺었던 연결이 `TIME_WAIT`에 남아 있으면 `bind()`가 `OSError: [Errno 98] Address already in use`로 실패한다.

- **`SO_REUSEADDR`**: `TIME_WAIT` 상태에 있는 동일한 로컬 `(IP, 포트)`에 새 리스닝 소켓을 즉시 바인딩할 수 있도록 허용한다. **거의 모든 TCP 서버에서 `bind()` 전에 반드시 설정해야 한다.**
- **`SO_REUSEPORT`**(Linux 3.9+): 여러 프로세스/스레드가 동일한 `(IP, 포트)`에 동시에 `bind()`하고 `listen()`할 수 있게 해, 커널이 수신 연결을 해시 기반으로 부하 분산해 준다. 단일 `accept()` 루프의 병목을 피하는 멀티프로세스 서버 아키텍처에 쓰인다.

```python
import socket

def create_listening_socket(host: str, port: int, backlog: int = 128) -> socket.socket:
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # TIME_WAIT 상태의 포트를 즉시 재바인딩
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind((host, port))
    srv.listen(backlog)
    return srv
```

---

## 6. TCP Keepalive와 `RST` 패킷

TCP는 데이터가 오가지 않는 유휴(Idle) 상태에서는 아무 패킷도 보내지 않는다. 상대방 전원이 갑자기 나가거나 중간 NAT 세션이 조용히 만료되면 애플리케이션은 연결이 끊어진 줄 모르고 계속 대기할 수 있다.

- **TCP Keepalive**: 일정 유휴 시간(`TCP_KEEPIDLE`)이 지나면 빈 프로브 패킷을 보내 상대 생존 여부를 확인한다. 응답이 없으면 `TCP_KEEPINTVL` 간격으로 `TCP_KEEPCNT`번 재시도한 뒤 연결을 끊는다. 리눅스 기본값은 `tcp_keepalive_time = 7200`(2시간)으로 매우 길어, 실무에서는 애플리케이션에서 직접 짧게 설정하거나 프로토콜 레벨 Ping/Pong을 둔다.
- **`RST` 패킷이 발생하는 대표 상황**:
  - 닫혀 있는 포트로 `SYN`이 도착했을 때
  - 이미 소켓을 닫은 상태에서(또는 수신 버퍼에 읽지 않은 데이터가 남은 채 `close()` 했을 때) 데이터가 도착했을 때
  - 방화벽이나 로드밸런서가 강제로 세션을 끊을 때

---

## 7. 실습: `TIME_WAIT`와 `CLOSE_WAIT` 관찰하기

### 7.1 `ss` 명령으로 TCP 상태 집계

```bash
ss -tan | awk 'NR>1 {count[$1]++} END {for (s in count) print s, count[s]}' | sort -k2 -nr
```

실행 결과 예시:

```text
ESTAB 42
TIME-WAIT 18
LISTEN 9
CLOSE-WAIT 1
```

특정 포트의 Accept Queue 상태 확인:

```bash
ss -lnt '( sport = :8080 )'
```

```text
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
LISTEN  0       128     0.0.0.0:8080        0.0.0.0:*
```

여기서 `Recv-Q`는 현재 Accept Queue에 대기 중인 완료 연결 수, `Send-Q`는 적용된 `backlog` 최대치다.

### 7.2 Python 3.12로 `SO_REUSEADDR` 및 Half-Close 동작 확인

```python
import socket
import threading
import time


def server_worker(ready: threading.Event, port_holder: list[int]) -> None:
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind(("127.0.0.1", 0))
    srv.listen(16)
    port_holder.append(srv.getsockname()[1])
    ready.set()

    conn, addr = srv.accept()
    chunks = []
    while data := conn.recv(1024):
        chunks.append(data)
    # 클라이언트로부터 FIN(EOF)을 수신한 뒤에도 서버는 응답을 보낼 수 있음 (Half-Close)
    received = b"".join(chunks)
    print(f"[Server] {addr} 로부터 수신 완료: {received!r}")
    conn.sendall(f"ACK:{received.decode()}".encode())
    conn.close()
    srv.close()


def main() -> None:
    ready = threading.Event()
    port_holder: list[int] = []
    t = threading.Thread(target=server_worker, args=(ready, port_holder), daemon=True)
    t.start()
    ready.wait()

    port = port_holder[0]
    with socket.create_connection(("127.0.0.1", port)) as cli:
        cli.sendall(b"part1-")
        cli.sendall(b"part2")
        # 송신 방향만 닫아 FIN 전송 (수신은 계속 가능)
        cli.shutdown(socket.SHUT_WR)
        reply = cli.recv(1024)
        print(f"[Client] 서버 응답: {reply!r}")
    t.join(timeout=2)


if __name__ == "__main__":
    main()
```

실행 결과:

```text
[Server] ('127.0.0.1', 49812) 로부터 수신 완료: b'part1-part2'
[Client] 서버 응답: b'ACK:part1-part2'
```

클라이언트가 `shutdown(SHUT_WR)`으로 `FIN`을 보냈기 때문에 서버의 `while data := conn.recv(1024)` 루프가 정상적으로 EOF를 만나 종료되었고, 그 이후에도 서버는 절반이 열려 있는 채널로 `ACK:part1-part2`를 보낼 수 있었다.

---

## 요약

- TCP는 3-Way Handshake(`SYN` → `SYN+ACK` → `ACK`)로 양방향 통신과 ISN·옵션을 합의하고, 커널은 SYN Queue와 Accept Queue를 사용해 연결을 관리한다.
- 4-Way Handshake는 각 방향을 독립적으로 닫아 Half-Close를 지원한다.
- Active Closer는 마지막 `ACK` 유실 대비와 지연 패킷 혼입 방지를 위해 `2*MSL`(리눅스 60초) 동안 `TIME_WAIT`에 머문다.
- `CLOSE_WAIT` 누수는 내 애플리케이션이 소켓을 닫지 않았다는 신호이며, `TIME_WAIT` 과다는 연결 재사용 부족의 신호다.
- TCP 서버는 `TIME_WAIT` 상태에서도 즉시 재시작할 수 있도록 `bind()` 전에 `SO_REUSEADDR`을 설정해야 한다.

---

## 연습문제

1. `ss -tan` 출력에서 `CLOSE-WAIT`가 수천 개 쌓여 있다면 가장 먼저 확인해야 할 곳은 커널 파라미터인가, 애플리케이션 코드인가? 그 이유를 TCP 상태 머신과 함께 설명하라.
2. 클라이언트가 서버에 `connect()`를 시도했을 때, 서버 포트가 닫혀 있는 경우와 서버 앞단 방화벽이 패킷을 드롭(`DROP`)하는 경우 클라이언트가 겪는 오류와 대기 시간은 어떻게 다른가?
3. 7.2절의 코드를 수정해 클라이언트가 `close()` 대신 `SO_LINGER(onoff=1, linger=0)`를 설정했을 때 서버 측에서 어떤 예외(`ConnectionResetError` 등)가 발생하는지 확인하고, 왜 `RST`가 전송되는지 설명하라.
4. `listen(backlog)`에 `1024`를 넘겼는데도 `ss -lnt`에서 `Send-Q`가 `128`로 제한되는 상황을 가정하고, 어떤 커널 파라미터를 확인해야 하는지 조사해 보라.

---

[◀ 이전: 4장. UDP와 TCP 기초: 헤더와 포트](ch04-UDP와TCP기초_헤더와포트.md) | [📖 목차](00-목차.md) | [다음: 6장. TCP 흐름 제어, 혼잡 제어, 재전송 ▶](ch06-TCP흐름제어_혼잡제어_재전송.md)
