# 8장. UDP 소켓과 멀티캐스트, 프로토콜 설계

[◀ 이전: 7장. 소켓 프로그래밍 기초와 TCP 에코 서버](ch07-소켓프로그래밍기초_TCP에코서버.md) | [📖 목차](00-목차.md) | [다음: 9장. I/O 멀티플렉싱: select, poll, epoll, kqueue ▶](ch09-IO멀티플렉싱_select_poll_epoll_kqueue.md)

---

TCP는 연결 수립, 순서 보장, 흐름 제어, 혼잡 제어, 재전송을 커널이 대신 처리해 주는 강력한 전송 계층 프로토콜입니다. 그러나 모든 네트워크 애플리케이션이 TCP의 "완벽한 신뢰성"을 필요로 하는 것은 아닙니다. 실시간 음성·영상 스트리밍, 온라인 게임의 위치 동기화, DNS 질의, 사내 서비스 디스커버리처럼 **낮은 지연 시간(Low Latency)**이나 **일대다(One-to-Many) 전송**이 핵심인 시스템에서는 UDP(User Datagram Protocol)가 훨씬 적합합니다.

이 장에서는 UDP 소켓의 내부 동작과 `connected UDP` 패턴을 익히고, 브로드캐스트와 멀티캐스트의 원리 및 실습 코드를 살펴본 뒤, UDP 위에 직접 신뢰성과 프레이밍을 얹어 애플리케이션 프로토콜을 설계하는 방법을 다룹니다.

---

## 8.1 UDP 소켓의 본질과 TCP와의 설계 차이

UDP 소켓(`SOCK_DGRAM`)은 **비연결형(Connectionless)** 이며 **메시지 경계(Message Boundary)를 보존**합니다. 송신 측이 `sendto()`로 100바이트를 두 번 보내면, 수신 측은 `recvfrom()`을 두 번 호출해 각각 100바이트의 데이터그램을 받습니다. TCP처럼 바이트 스트림이 합쳐지거나 쪼개지지 않습니다.

| 항목 | TCP (`SOCK_STREAM`) | UDP (`SOCK_DGRAM`) |
| --- | --- | --- |
| 연결 수립 | 3-Way Handshake 필요 (`connect`/`accept`) | 불필요 (즉시 송수신 가능) |
| 데이터 단위 | 바이트 스트림 (경계 없음) | 데이터그램 (메시지 경계 보존) |
| 순서/신뢰성 | 커널이 보장 (재전송, 정렬) | 미보장 (유실, 중복, 역순 가능) |
| 전송 방식 | 유니캐스트(1:1) 전용 | 유니캐스트, 브로드캐스트, 멀티캐스트 |
| 헤더 크기 | 기본 20바이트 (+ 옵션) | 고정 8바이트 |
| 지연 특성 | HOL(Head-of-Line) 블로킹 발생 가능 | 패킷 간 독립 처리로 지연 최소화 |

### `connect()`를 호출하는 UDP 소켓(Connected UDP)

UDP는 연결이 없는 프로토콜이지만, 소켓에 `connect()`를 호출할 수 있습니다. 이때 네트워크로 패킷(SYN 등)이 전송되지는 않습니다. 대신 **커널 내부의 소켓 구조체에 원격 IP와 포트를 고정**하는 로컬 작업이 수행됩니다.

Connected UDP를 사용하면 실무에서 다음과 같은 이점이 있습니다.

1. `sendto()`/`recvfrom()` 대신 `send()`/`recv()`를 사용할 수 있어 코드가 간결해지고 매 호출마다 주소 구조체를 커널로 복사하는 오버헤드가 사라집니다.
2. 다른 호스트에서 들어오는 원치 않는 데이터그램을 커널이 자동으로 필터링합니다.
3. **비동기 ICMP 에러를 수신할 수 있습니다.** 예를 들어 상대방 포트가 닫혀 있어 `ICMP Port Unreachable`이 돌아오면, Unconnected UDP는 이를 무시하지만 Connected UDP는 다음 `recv()` 호출 시 `ECONNREFUSED`(Python의 `ConnectionRefusedError`) 예외를 발생시킵니다.

> [!NOTE]
> 단일 서버(예: 특정 DNS 리졸버, Syslog 수집기, Metrics 에이전트)와 반복적으로 통신하는 클라이언트는 Connected UDP를 사용하는 것이 안전하고 빠릅니다.

---

## 8.2 UDP 에코 서버와 클라이언트 구현

### Python UDP 에코 서버

```python
# udp_echo_server.py
import socket

HOST = "0.0.0.0"
PORT = 9000
MAX_DATAGRAM = 1500  # 이더넷 MTU를 고려한 안전한 수신 버퍼 크기

def main() -> None:
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
        sock.bind((HOST, PORT))
        print(f"UDP echo server listening on {HOST}:{PORT}")

        while True:
            data, addr = sock.recvfrom(MAX_DATAGRAM)
            print(f"[RECV] {len(data)} bytes from {addr[0]}:{addr[1]}")
            sock.sendto(data, addr)

if __name__ == "__main__":
    main()
```

### Connected UDP와 타임아웃을 적용한 클라이언트

UDP는 패킷 유실이 언제든 발생할 수 있으므로, 수신 대기 시 **반드시 타임아웃을 설정**해야 합니다.

```python
# udp_echo_client.py
import socket

SERVER_ADDR = ("127.0.0.1", 9000)

def main() -> None:
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
        sock.settimeout(2.0)
        sock.connect(SERVER_ADDR)

        message = b"hello udp"
        try:
            sock.send(message)
            reply = sock.recv(1500)
            print(f"[REPLY] {reply.decode('utf-8')}")
        except socket.timeout:
            print("[ERROR] 응답 시간 초과 (패킷 유실 또는 서버 응답 없음)")
        except ConnectionRefusedError:
            print("[ERROR] 원격 포트가 닫혀 있습니다 (ICMP Port Unreachable)")

if __name__ == "__main__":
    main()
```

실행 결과 예시(서버 실행 중):

```text
# 서버 터미널
$ python3 udp_echo_server.py
UDP echo server listening on 0.0.0.0:9000
[RECV] 9 bytes from 127.0.0.1:54321

# 클라이언트 터미널
$ python3 udp_echo_client.py
[REPLY] hello udp
```

### 수신 버퍼 크기와 절단(Truncation) 주의

`recvfrom(bufsize)`의 `bufsize`보다 큰 데이터그램이 도착하면 어떻게 될까요? **TCP와 달리 남은 바이트를 다음 호출로 넘겨주지 않고, 초과된 데이터는 조용히 버려집니다(Truncated).** C 언어에서는 `recvmsg()`의 `MSG_TRUNC` 플래그를 확인해 절단 여부를 감지할 수 있지만, 일반적인 `recvfrom()`에서는 데이터 손실을 알아차리기 어렵습니다. 따라서 프로토콜에서 정의한 최대 페이로드 크기 이상의 버퍼를 할당해야 합니다.

### MTU와 IP 단편화(Fragmentation) 회피

UDP 헤더의 Length 필드는 16비트이므로 이론상 최대 크기는 65,535바이트(페이로드 최대 65,507바이트)입니다. 그러나 일반 이더넷 MTU는 **1,500바이트**입니다.

```text
이더넷 MTU (1500B)
├── IPv4 헤더 (20B)
├── UDP 헤더 (8B)
└── 안전한 UDP 페이로드 (최대 1472B)

인터넷 경로의 IPv6 최소 MTU (1280B)
├── IPv6 헤더 (40B)
├── UDP 헤더 (8B)
└── 보수적인 권장 페이로드 (최대 1200~1232B)
```

데이터그램이 MTU보다 크면 IP 계층에서 여러 조각(Fragment)으로 나뉘어 전송됩니다. **단 하나의 조각만 유실되어도 전체 데이터그램이 폐기**되며, 일부 방화벽이나 NAT 장비는 IP Fragment를 아예 차단합니다. QUIC, WireGuard, DNS(EDNS0) 등이 페이로드를 1,200~1,280바이트 이하로 제한하는 이유입니다.

---

## 8.3 브로드캐스트와 멀티캐스트

유니캐스트(1:1)는 수신자가 $N$명일 때 송신자가 같은 데이터를 $N$번 전송해야 합니다. 동일 서브넷이나 특정 그룹에 데이터를 효율적으로 전파할 때는 브로드캐스트와 멀티캐스트를 사용합니다.

| 구분 | 목적지 주소 | 도달 범위 | 네트워크 부하 |
| --- | --- | --- | --- |
| 유니캐스트 | 개별 IP | 라우팅 가능한 전체 | 수신자 수에 비례 |
| 브로드캐스트 | `255.255.255.255` 또는 서브넷 브로드캐스트 | 동일 L2 서브넷 | **모든 호스트**가 수신 후 처리 |
| 멀티캐스트 | IPv4 `224.0.0.0/4` (Class D) | 설정된 TTL 범위 / 멀티캐스트 라우터 | **그룹 가입 호스트**만 수신 |

### IPv4 멀티캐스트 주소 대역

- `224.0.0.0/24`: 링크 로컬 제어용 (라우터가 포워딩하지 않음, 예: `224.0.0.1` 전체 호스트, `224.0.0.251` mDNS)
- `239.0.0.0/8`: **Administratively Scoped (사설 멀티캐스트)** — 사내 네트워크, Kubernetes, 금융 시세 배포 등에서 내부용으로 자유롭게 사용 권장

### IGMP와 멀티캐스트 그룹 가입 흐름

```mermaid
flowchart LR
    S["송신자 (Sender)\n239.1.1.1:5000"] --> R["라우터 / 스위치\n(IGMP Snooping)"]
    R -->|"그룹 가입자만 전달"| H1["수신자 A\n(IP_ADD_MEMBERSHIP)"]
    R -->|"그룹 가입자만 전달"| H2["수신자 B\n(IP_ADD_MEMBERSHIP)"]
    H3["일반 호스트 C\n(미가입)"] -.->|"전달되지 않음"| R
```

호스트가 `IP_ADD_MEMBERSHIP` 소켓 옵션을 설정하면 커널은 **IGMP(Internet Group Management Protocol) Join** 메시지를 네트워크로 보냅니다. IGMP Snooping을 지원하는 스위치는 이 정보를 기억해 해당 포트로만 멀티캐스트 프레임을 전달합니다.

### Python 멀티캐스트 수신자(Receiver)

```python
# mcast_receiver.py
import socket
import struct

MCAST_GROUP = "239.1.1.1"
MCAST_PORT = 5007

def main() -> None:
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
    # 동일 호스트에서 여러 수신 프로세스가 같은 포트를 공유할 수 있도록 허용
    sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    # Windows 외 환경에서 멀티캐스트 수신 바인딩은 '' (INADDR_ANY) 또는 그룹 주소
    sock.bind(("", MCAST_PORT))

    # ip_mreq 구조체: (멀티캐스트 그룹 IP 4B, 로컬 인터페이스 IP 4B)
    mreq = struct.pack(
        "4s4s",
        socket.inet_aton(MCAST_GROUP),
        socket.inet_aton("0.0.0.0"),  # 기본 인터페이스 사용
    )
    sock.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, mreq)

    print(f"Joined multicast group {MCAST_GROUP}:{MCAST_PORT}")
    try:
        while True:
            data, addr = sock.recvfrom(1500)
            print(f"[MCAST from {addr[0]}:{addr[1]}] {data.decode('utf-8')}")
    except KeyboardInterrupt:
        sock.setsockopt(socket.IPPROTO_IP, socket.IP_DROP_MEMBERSHIP, mreq)
        sock.close()

if __name__ == "__main__":
    main()
```

### Python 멀티캐스트 송신자(Sender)

```python
# mcast_sender.py
import socket
import time

MCAST_GROUP = "239.1.1.1"
MCAST_PORT = 5007

def main() -> None:
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP) as sock:
        # TTL=1: 동일 서브넷 내에서만 전달 (라우터 통과 방지)
        sock.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 1)
        # 같은 머신의 수신자도 받도록 루프백 허용 (기본값 1)
        sock.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_LOOP, 1)

        for seq in range(1, 6):
            payload = f"tick seq={seq}".encode("utf-8")
            sock.sendto(payload, (MCAST_GROUP, MCAST_PORT))
            print(f"[SENT] {payload.decode('utf-8')}")
            time.sleep(1.0)

if __name__ == "__main__":
    main()
```

> [!WARNING]
> 퍼블릭 클라우드(AWS VPC, GCP 등)의 대부분은 L2/L3 멀티캐스트를 기본적으로 지원하지 않거나 제한합니다. 클라우드 환경에서 1:N 실시간 배포가 필요하다면 AWS Transit Gateway Multicast 같은 전용 기능을 쓰거나, 애플리케이션 레벨 팬아웃(Fan-out)/메시지 브로커를 검토해야 합니다.

### 멀티캐스트 C 소켓 옵션 참고

C 언어에서는 `<netinet/in.h>`의 `struct ip_mreq`를 사용해 그룹에 가입합니다.

```c
struct ip_mreq mreq;
mreq.imr_multiaddr.s_addr = inet_addr("239.1.1.1");
mreq.imr_interface.s_addr = htonl(INADDR_ANY); // 멀티홈 서버는 특정 NIC IP 지정 권장
if (setsockopt(fd, IPPROTO_IP, IP_ADD_MEMBERSHIP, &mreq, sizeof(mreq)) < 0) {
    perror("setsockopt IP_ADD_MEMBERSHIP");
    exit(1);
}
```

---

## 8.4 UDP 기반 애플리케이션 프로토콜 설계

UDP 위에 직접 프로토콜을 설계할 때는 TCP가 해 주던 일 중 **자신의 서비스에 꼭 필요한 기능만 선택적으로 구현**해야 합니다. 이것이 UDP 프로토콜 설계의 핵심입니다.

### 1. 바이너리 헤더 프레이밍(Framing)

텍스트(JSON) 대신 고정 길이 바이너리 헤더를 앞에 두면 파싱이 빠르고 오버헤드가 작습니다. 모든 멀티바이트 정수는 **네트워크 바이트 오더(Big-Endian)** 를 사용합니다.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Magic (0xCAFE)        |    Version    |     Type      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Sequence Number                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Payload Length             |       Flags           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      CRC32 Checksum (선택)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Payload (가변)                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- **Magic**: 잘못된 포트 스캔이나 깨진 패킷을 즉시 필터링
- **Version**: 하위 호환성 유지와 프로토콜 업그레이드 지원
- **Type**: `DATA(1)`, `ACK(2)`, `PING(3)`, `PONG(4)` 등 메시지 구분
- **Sequence Number**: 중복 제거, 순서 정렬, ACK 매칭
- **Payload Length**: 실제 데이터 길이 검증
- **Flags**: 재전송 여부, 압축 여부, 마지막 조각 여부 등 비트 플래그

### 2. 재전송(ARQ)과 지수 백오프(Exponential Backoff)

Stop-and-Wait 방식의 단순한 신뢰성 프로토콜을 Python으로 구현해 봅시다.

```python
# reliable_udp.py
import socket
import struct
import zlib

MAGIC = 0xCAFE
VERSION = 1
TYPE_DATA = 1
TYPE_ACK = 2

# > : Big-Endian, H: uint16, B: uint8, B: uint8, I: uint32, H: uint16, H: uint16, I: uint32
HEADER_FMT = ">HBBIHHI"
HEADER_SIZE = struct.calcsize(HEADER_FMT)  # 16 bytes

def pack_packet(msg_type: int, seq: int, flags: int, payload: bytes) -> bytes:
    crc = zlib.crc32(payload) & 0xFFFFFFFF
    header = struct.pack(
        HEADER_FMT, MAGIC, VERSION, msg_type, seq, len(payload), flags, crc
    )
    return header + payload

def unpack_packet(raw: bytes) -> tuple[int, int, int, bytes] | None:
    if len(raw) < HEADER_SIZE:
        return None
    magic, version, msg_type, seq, length, flags, crc = struct.unpack(
        HEADER_FMT, raw[:HEADER_SIZE]
    )
    if magic != MAGIC or version != VERSION:
        return None
    payload = raw[HEADER_SIZE:]
    if len(payload) != length:
        return None
    if (zlib.crc32(payload) & 0xFFFFFFFF) != crc:
        return None
    return msg_type, seq, flags, payload

def send_with_retry(
    sock: socket.socket,
    addr: tuple[str, int],
    seq: int,
    payload: bytes,
    max_retries: int = 5,
    base_timeout: float = 0.2,
) -> bool:
    packet = pack_packet(TYPE_DATA, seq, 0, payload)
    timeout = base_timeout

    for attempt in range(1, max_retries + 1):
        sock.sendto(packet, addr)
        sock.settimeout(timeout)
        try:
            resp, _ = sock.recvfrom(1500)
            parsed = unpack_packet(resp)
            if parsed and parsed[0] == TYPE_ACK and parsed[1] == seq:
                return True
        except socket.timeout:
            print(f"[RETRY {attempt}/{max_retries}] seq={seq}, next_timeout={timeout * 2:.2f}s")
            timeout = min(timeout * 2, 2.0)  # 지수 백오프 + 상한선

    return False
```

> [!TIP]
> 위 예제에서 `HEADER_FMT = ">HBBIHHI"`의 크기는 `2 + 1 + 1 + 4 + 2 + 2 + 4 = 16바이트`입니다. `struct`를 사용할 때는 항상 `struct.calcsize(HEADER_FMT)`로 크기를 검증해 오프셋 실수를 예방하세요.

### 3. 멱등성(Idempotency)과 중복 제거

재전송이 발생하면 수신 측은 같은 `seq`를 가진 패킷을 두 번 이상 받을 수 있습니다. 예를 들어 서버가 `DATA(seq=42)`를 정상 처리하고 `ACK(seq=42)`를 보냈는데 그 ACK가 유실되면, 클라이언트는 `DATA(seq=42)`를 다시 보냅니다.

따라서 수신 측은 반드시 **최근 처리한 `seq` 집합(Sliding Window 또는 캐시)을 유지**해 이미 처리한 요청이라면 비즈니스 로직을 중복 실행하지 않고 `ACK(seq=42)`만 재전송해야 합니다.

### 4. 애플리케이션별 설계 전략

모든 데이터를 똑같이 재전송할 필요는 없습니다.

- **온라인 게임 위치 동기화**: 오래된 좌표(`seq=10`)가 유실되었는데 `seq=11`이 이미 도착했다면 `seq=10`을 재전송하는 것은 낭비입니다. **최신 상태만 덮어쓰고(Unreliable Sequenced)**, 아이템 획득·채팅·매치 종료 같은 이벤트만 재전송(Reliable)합니다.
- **실시간 음성/영상**: 재전송을 기다리다 재생 시점을 놓치면 버퍼링이 생깁니다. 대신 **FEC(Forward Error Correction)** 로 여분의 패리티 패킷을 함께 보내거나, 약간의 손실을 감수하고 재생 품질을 유지합니다.
- **QUIC(HTTP/3)**: UDP 위에서 TLS 1.3 암호화, 스트림별 독립 흐름 제어, 연결 마이그레이션(Connection ID)을 구현해 TCP의 HOL 블로킹을 근본적으로 해결했습니다. (13장에서 자세히 다룹니다.)

---

## 8.5 실무의 흔한 함정과 보안 고려사항

1. **UDP 증폭 공격(Amplification Attack) 취약점**
   UDP는 출발지 IP를 위조(Spoofing)하기 쉽습니다. 클라이언트가 30바이트짜리 요청을 보냈는데 서버가 3,000바이트를 응답하면(증폭률 100배), 공격자가 피해자 IP로 출발지를 위조해 반사 공격을 일으킬 수 있습니다. DNS, NTP, Memcached가 악용된 대표 사례입니다.
   - **대응**: 응답 크기가 요청보다 크지 않도록 제한하거나, 큰 응답 전에 **주소 검증(Address Validation Token / Retry 패킷)** 절차를 둡니다. QUIC과 DTLS가 이 방식을 채택합니다.
2. **소켓 수신 버퍼 오버플로(`RcvbufErrors`)**
   초당 수만 건의 UDP 패킷을 받는 서버는 커널 기본 수신 버퍼(`rmem_default`)가 가득 차 패킷을 드롭할 수 있습니다. `netstat -su` 또는 `nstat -az UdpInErrors`로 드롭 여부를 확인하고, 필요하면 `SO_RCVBUF` 및 커널 파라미터(`net.core.rmem_max`)를 튜닝합니다.
3. **멀티홈 서버의 응답 IP 불일치**
   NIC가 두 개 이상인 서버에서 `0.0.0.0`에 바인딩하면, 특정 IP로 들어온 UDP 요청에 다른 NIC의 IP를 출발지로 응답할 수 있습니다. 클라이언트가 이를 거부할 수 있으므로 `IP_PKTINFO` 제어 메시지를 활용해 수신한 목적지 IP를 응답의 출발지 IP로 지정하거나, 특정 인터페이스 IP에 직접 바인딩합니다.
4. **방화벽 및 NAT 세션 타임아웃**
   TCP는 `FIN`/`RST`로 연결 종료 시점을 알 수 있지만, UDP는 상태 정보가 없어 NAT 장비가 보통 30~180초간 트래픽이 없으면 매핑을 삭제합니다. 장기 세션이 필요한 UDP 프로토콜(VPN, VoIP, 게임)은 주기적인 Keep-alive(`PING`/`PONG`)가 필수입니다.

---

## 요약

- UDP(`SOCK_DGRAM`)는 비연결형이며 메시지 경계를 보존하지만, 순서·신뢰성·흐름 제어를 보장하지 않습니다.
- 단일 서버와 통신할 때는 `connect()`를 호출한 **Connected UDP**를 사용하면 필터링과 ICMP 에러 수신(`ECONNREFUSED`)에 유리합니다.
- IP 단편화를 피하기 위해 UDP 페이로드는 이더넷 환경에서 1,472바이트 이하, 인터넷 환경에서는 **1,200~1,232바이트 이하**로 유지하는 것이 안전합니다.
- 멀티캐스트(`224.0.0.0/4`, 사내용 `239.0.0.0/8`)는 IGMP 기반 그룹 가입으로 1:N 전송 효율을 극대화하지만, 퍼블릭 클라우드 지원 여부를 반드시 확인해야 합니다.
- UDP 기반 프로토콜 설계 시 바이너리 헤더(Magic/Version/Type/Seq/CRC), 지수 백오프 재전송, 수신 측 중복 제거(멱등성), UDP 증폭 공격 방어를 함께 고려합니다.

---

## 연습문제

1. 본문의 `udp_echo_server.py`를 수정해, 30% 확률로 의도적으로 패킷을 버리는(드롭) 불완전한 서버를 만들고 `reliable_udp.py`의 `send_with_retry()` 함수가 재전송과 지수 백오프로 정상 전달을 보장하는지 테스트해 보세요.
2. `mcast_receiver.py`를 서로 다른 터미널 두 개에서 동시에 실행한 뒤 `mcast_sender.py`를 실행해 두 프로세스가 모두 동일한 데이터를 수신하는지 확인하세요. `SO_REUSEADDR` 옵션을 제거하면 어떤 에러가 발생하는지 기록해 보세요.
3. 서버가 응답하기 전에 클라이언트 IP로 500바이트의 데이터를 보내는 UDP 프로토콜이 있다고 가정할 때, 증폭 공격(Amplification Attack)을 막기 위한 토큰 검증 핸드셰이크를 3단계(요청 → Retry/Token → 검증된 응답)로 설계해 보세요.
4. `struct` 모듈을 이용해 **게임 캐릭터 위치 동기화 패킷**(Entity ID 4B, Timestamp 8B, X/Y/Z float 각 4B)을 직렬화/역직렬화하는 함수를 작성하고, 역순 패킷이 도착했을 때 Timestamp가 오래된 패킷을 무시하는 로직을 추가해 보세요.

---

[◀ 이전: 7장. 소켓 프로그래밍 기초와 TCP 에코 서버](ch07-소켓프로그래밍기초_TCP에코서버.md) | [📖 목차](00-목차.md) | [다음: 9장. I/O 멀티플렉싱: select, poll, epoll, kqueue ▶](ch09-IO멀티플렉싱_select_poll_epoll_kqueue.md)
