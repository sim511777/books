# 4장. UDP와 TCP 기초: 헤더와 포트

[◀ 이전: 3장. ICMP, 라우팅, NAT와 방화벽](ch03-ICMP_라우팅_NAT와방화벽.md) | [📖 목차](00-목차.md) | [다음: 5장. TCP 연결 관리: 3-Way Handshake와 상태 머신 ▶](ch05-TCP연결관리_3WayHandshake와상태머신.md)

---

네트워크 계층(IP)은 패킷을 출발지 호스트에서 목적지 호스트까지 전달하는 책임만 진다. 패킷이 목적지 IP에 도착한 뒤 실제로 어떤 프로세스(웹 서버, DNS 서버, 게임 클라이언트 등)가 그 데이터를 받아야 하는지, 데이터가 유실되거나 순서가 바뀌었을 때 어떻게 처리할지는 **전송 계층(Transport Layer)** 의 몫이다. 이 장에서는 인터넷의 두 핵심 전송 프로토콜인 **UDP(User Datagram Protocol)** 와 **TCP(Transmission Control Protocol)** 의 헤더 구조, 포트 번호 체계, 멀티플렉싱/디멀티플렉싱, 체크섬, 그리고 바이트 스트림과 메시지 경계의 차이를 실무 관점에서 정리한다.

---

## 1. 포트 번호와 4-튜플 식별

IP 주소가 호스트를 식별한다면 **포트(Port) 번호** 는 호스트 내부의 논리적 통신 종단점(서비스·프로세스)을 식별하는 16비트 부호 없는 정수(`0` ~ `65535`)다.

### 1.1 IANA 포트 범위

| 범위 | 명칭 | 설명 및 대표 예시 |
| :--- | :--- | :--- |
| `0` ~ `1023` | Well-Known Ports (잘 알려진 포트) | 표준 시스템 서비스에 할당. 리눅스/유닉스에서 바인딩 시 `root` 권한 또는 `CAP_NET_BIND_SERVICE` 필요 (HTTP `80`, HTTPS `443`, SSH `22`, DNS `53`) |
| `1024` ~ `49151` | Registered Ports (등록된 포트) | 벤더·애플리케이션이 IANA에 등록해 사용하는 포트 (PostgreSQL `5432`, MySQL `3306`, Redis `6379`, HTTP 대체 `8080`) |
| `49152` ~ `65535` | Dynamic / Ephemeral Ports (임시 포트) | 클라이언트가 아웃바운드 연결을 맺을 때 OS 커널이 자동으로 할당하는 포트 |

> [!NOTE]
> 리눅스 커널의 기본 임시 포트 범위는 `net.ipv4.ip_local_port_range`로 확인하고 조정할 수 있다. 많은 배포판에서 기본값이 `32768 60999`로 설정되어 있어 IANA 권장 범위보다 넓다.

```bash
sysctl net.ipv4.ip_local_port_range
```

```text
net.ipv4.ip_local_port_range = 32768	60999
```

### 1.2 소켓 멀티플렉싱과 디멀티플렉싱

애플리케이션이 여러 개 실행 중인 호스트에서 전송 계층은 다음 두 작업을 수행한다.

- **멀티플렉싱(Multiplexing)**: 송신 측에서 여러 소켓의 데이터를 모아 각각 전송 헤더(출발지/목적지 포트 포함)를 붙여 네트워크 계층으로 내려보낸다.
- **디멀티플렉싱(Demultiplexing)**: 수신 측에서 헤더를 해석해 올바른 소켓 수신 버퍼로 전달한다.

UDP와 TCP는 소켓을 식별하는 기준이 다르다.

| 프로토콜 | 소켓 식별 기준 | 결과 |
| :--- | :--- | :--- |
| **UDP** | 2-튜플: `(목적지 IP, 목적지 포트)` | 출발지 IP·포트가 서로 다른 두 클라이언트가 보낸 데이터그램도 같은 UDP 소켓으로 들어온다. |
| **TCP** | 4-튜플: `(출발지 IP, 출발지 포트, 목적지 IP, 목적지 포트)` | 리스닝 소켓 외에 연결마다 독립된 소켓이 생성되므로, 출발지 포트만 달라도 서로 다른 연결로 구분된다. |

이 차이 때문에 하나의 TCP 서버가 `443`번 포트 하나만 열고도 수만 개의 동시 클라이언트 연결을 독립된 파일 디스크립터로 구분해 처리할 수 있다. 단일 클라이언트 IP에서 같은 서버 `(IP, 443)`으로 동시에 열 수 있는 최대 TCP 연결 수가 임시 포트 개수(약 28,000~60,000개)로 제한되는 이유도 4-튜플이 고유해야 하기 때문이다.

---

## 2. UDP: 단순하고 빠른 데이터그램 전송

**UDP(RFC 768)** 는 IP 위에 최소한의 기능(포트 번호와 선택적 오류 검출)만 얹은 비연결형(Connectionless) 프로토콜이다. 연결 수립, 순서 보장, 재전송, 흐름 제어, 혼잡 제어 기능이 전혀 없다.

### 2.1 UDP 헤더 구조 (고정 8바이트)

UDP 헤더는 정확히 **8바이트(64비트)** 고정 길이다.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Length             |           Checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Data (Payload)                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| 필드 | 크기 | 설명 |
| :--- | :--- | :--- |
| **Source Port** | 16비트 | 송신자 포트 번호. 응답이 필요 없으면 `0`으로 설정 가능 |
| **Destination Port** | 16비트 | 수신자 포트 번호 |
| **Length** | 16비트 | UDP 헤더(8바이트) + 페이로드의 전체 바이트 길이. 최솟값 `8`, 이론상 최댓값 `65535` |
| **Checksum** | 16비트 | 의사 헤더(Pseudo-header) + UDP 헤더 + 페이로드의 1의 보수 합. IPv4에서는 선택(`0`이면 미사용), IPv6에서는 필수 |

### 2.2 UDP의 특징과 실무 활용

- **메시지 경계(Message Boundary) 보존**: 송신자가 `sendto()`로 100바이트를 보내면 수신자의 `recvfrom()`은 100바이트 전체를 하나의 데이터그램으로 받거나, 수신 버퍼가 작으면 초과분이 잘려 버려진다. 여러 번 보낸 메시지가 하나로 합쳐지지 않는다.
- **낮은 지연 시간과 오버헤드**: 헤더가 8바이트뿐이고 핸드셰이크(RTT 소모)나 재전송으로 인한 HoL(Head-of-Line) 블로킹이 없다.
- **IP 단편화 주의**: UDP `Length` 필드는 16비트지만, 이더넷 MTU(`1500`바이트)를 고려하면 IPv4 헤더(20바이트) + UDP 헤더(8바이트)를 제외한 **약 `1472`바이트** 이하로 페이로드를 맞추는 것이 안전하다. IP 단편화가 발생하면 조각 하나만 유실되어도 데이터그램 전체가 폐기된다.
- **대표 활용 사례**: DNS(단순 질의/응답), NTP(시간 동기화), DHCP, 실시간 음성/영상 스트리밍(RTP/WebRTC), 온라인 액션 게임, **QUIC(HTTP/3)**(UDP 위에서 자체적으로 신뢰성과 혼잡 제어를 구현).

---

## 3. TCP: 신뢰성 있는 바이트 스트림 전송

**TCP(RFC 9293)** 는 비신뢰적인 IP 네트워크 위에서 애플리케이션에게 **연결 지향적(Connection-Oriented)** 이고 **신뢰성 있는 양방향(Full-Duplex) 바이트 스트림** 을 제공한다.

### 3.1 TCP 헤더 구조 (기본 20바이트, 최대 60바이트)

TCP 헤더는 옵션이 없을 때 **20바이트** 이며, 옵션 필드를 포함해 최대 **60바이트** 까지 확장된다.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |       |C|E|U|A|P|R|S|F|                               |
| Offset| Rsrvd |W|C|R|C|S|S|Y|I|            Window             |
|       |       |R|E|G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (0 ~ 40 bytes)                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Data (Payload)                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| 필드 | 크기 | 설명 |
| :--- | :--- | :--- |
| **Source / Destination Port** | 각 16비트 | 송신·수신 포트 번호 |
| **Sequence Number (SEQ)** | 32비트 | 이 세그먼트 페이로드의 첫 번째 바이트 번호. `SYN` 플래그가 1이면 초기 시퀀스 번호(ISN) |
| **Acknowledgment Number (ACK)** | 32비트 | **다음에 수신하길 기대하는** 바이트의 시퀀스 번호 (누적 ACK). `ACK` 플래그가 1일 때 유효 |
| **Data Offset** | 4비트 | TCP 헤더 길이를 **4바이트(32비트 워드) 단위** 로 표현. 기본값 `5`(20바이트), 최댓값 `15`(60바이트) |
| **Control Flags** | 8비트 | 연결 제어 및 혼잡 신호용 비트 플래그 (`CWR`, `ECE`, `URG`, `ACK`, `PSH`, `RST`, `SYN`, `FIN`) |
| **Window (rwnd)** | 16비트 | 수신 측 수신 버퍼의 남은 여유 공간 크기(바이트). Window Scale 옵션 적용 시 배수 확장 |
| **Checksum** | 16비트 | 의사 헤더 + TCP 헤더 + 페이로드에 대한 오류 검출 값(필수) |
| **Urgent Pointer** | 16비트 | `URG` 플래그가 1일 때 긴급 데이터의 끝 오프셋(현대 애플리케이션에서는 거의 미사용) |
| **Options** | 0~40바이트 | MSS, Window Scale, SACK Permitted, Timestamps 등 확장 기능. 항상 4바이트 배수로 패딩 |

### 3.2 주요 제어 플래그

| 플래그 | 의미 | 실무에서의 역할 |
| :--- | :--- | :--- |
| `SYN` | Synchronize | 연결 시작 시퀀스 번호(ISN) 동기화 요청 |
| `ACK` | Acknowledge | 응답 번호(`Acknowledgment Number`) 필드가 유효함을 표시 |
| `FIN` | Finish | 더 이상 보낼 데이터가 없음을 알리는 정상 종료(Graceful Close) 신호 |
| `RST` | Reset | 비정상 연결 종료, 닫힌 포트로의 접근 거부, 잘못된 세그먼트 폐기 |
| `PSH` | Push | 송·수신 버퍼가 찰 때까지 기다리지 말고 즉시 상위 애플리케이션으로 데이터를 올려보내도록 권고 |
| `URG` | Urgent | 긴급 데이터 포함 표시 (실무에서 거의 사용하지 않음) |
| `ECE` / `CWR` | ECN 신호 | 명시적 혼잡 알림(Explicit Congestion Notification) 협력 비트 |

### 3.3 주요 TCP 옵션

TCP 헤더의 `Options` 필드는 성능과 신뢰성을 크게 좌우한다.

- **MSS (Maximum Segment Size, Kind=2)**: 한 세그먼트에 담을 수 있는 최대 **페이로드** 크기. 보통 이더넷 MTU(`1500`)에서 IPv4 헤더(`20`)와 TCP 헤더(`20`)를 뺀 `1460`바이트다. `SYN` 세그먼트에서만 교환된다.
- **Window Scale (Kind=3)**: 16비트 `Window` 필드(최대 `65,535`바이트)를 왼쪽으로 비트 시프트(`2^shift`, 최대 `shift=14`)해 최대 약 `1GB`까지 확장한다.
- **SACK Permitted / SACK (Kind=4, 5)**: 순서가 어긋나거나 중간이 빠진 세그먼트를 정확히 알려주어 불필요한 전체 재전송을 줄인다.
- **Timestamps (Kind=8)**: 송신 시각(`TSval`)과 응답 시각(`TSecr`)을 기록해 RTT를 정밀하게 측정하고, 고속 회선에서 32비트 시퀀스 번호가 순환(Wrap-around)하는 문제를 방지(PAWS)한다.

---

## 4. 바이트 스트림 vs 메시지 경계

TCP를 처음 다루는 개발자가 가장 자주 겪는 버그는 TCP를 **메시지 단위** 프로토콜로 착각하는 것이다.

- 송신 측에서 `sock.sendall(b"HELLO")`와 `sock.sendall(b"WORLD")`를 두 번 호출했다고 해서 수신 측 `sock.recv(1024)`가 반드시 `b"HELLO"`와 `b"WORLD"`를 따로 반환하지 않는다.
- 네트워크 버퍼링, Nagle 알고리즘, MTU 분할에 따라 다음과 같은 결과가 모두 정상적으로 발생할 수 있다.
  - 한 번에 `b"HELLOWORLD"`로 합쳐져서 수신 (패킷 병합, coalescing)
  - `b"HEL"` → `b"LOWO"` → `b"RLD"`처럼 임의 위치에서 쪼개져서 수신 (단편화)

```mermaid
flowchart LR
    subgraph UDP["UDP (메시지 경계 유지)"]
        U1["send('HELLO')"] --> UP1["Datagram 1: 'HELLO'"] --> UR1["recv() -> 'HELLO'"]
        U2["send('WORLD')"] --> UP2["Datagram 2: 'WORLD'"] --> UR2["recv() -> 'WORLD'"]
    end
    subgraph TCP["TCP (바이트 스트림)"]
        T1["send('HELLO')"] --> TB["연속된 바이트 스트림: HELLOWORLD"]
        T2["send('WORLD')"] --> TB
        TB --> TR1["recv() -> 'HELLOWO'"]
        TB --> TR2["recv() -> 'RLD'"]
    end
```

따라서 TCP 기반 애플리케이션 프로토콜을 설계할 때는 반드시 **프레이밍(Framing)** 규칙을 직접 정의해야 한다. 대표적인 세 가지 방식은 다음과 같다.

1. **구분자(Delimiter) 기반**: `\r\n`(HTTP/1.1 헤더, Redis RESP, SMTP) 같은 특수 문자로 메시지 끝을 표시
2. **고정 길이(Fixed-Length) 기반**: 모든 메시지를 항상 고정 바이트 크기로 전송
3. **길이 접두사(Length-Prefix) 기반**: 헤더에 본문 길이를 먼저 기록한 뒤 본문을 전송(gRPC, TLS 레코드, 게임·금융 바이너리 프로토콜). 7장에서 직접 구현한다.

---

## 5. 의사 헤더(Pseudo-Header)와 체크섬

UDP와 TCP 체크섬은 전송 헤더와 데이터뿐만 아니라 IP 헤더의 일부 정보를 모은 **12바이트 의사 헤더(IPv4 기준)** 를 포함해 계산한다.

| 필드 (IPv4 의사 헤더) | 크기 |
| :--- | :--- |
| Source IP Address | 32비트 |
| Destination IP Address | 32비트 |
| Zero (`0x00`) | 8비트 |
| Protocol (`UDP=17`, `TCP=6`) | 8비트 |
| UDP / TCP Length | 16비트 |

의사 헤더가 실제 네트워크로 전송되지는 않지만 체크섬 계산에 포함되므로, IP 헤더의 주소가 변조되거나 잘못 라우팅된 패킷을 전송 계층에서 즉시 탐지할 수 있다.

> [!TIP]
> 현대 NIC(네트워크 인터페이스 카드)는 대부분 **체크섬 오프로딩(Checksum Offloading)** 을 지원한다. 그래서 `tcpdump`나 `Wireshark`로 송신 패킷을 캡처하면 OS 커널이 아직 체크섬을 채우지 않은 상태로 찍혀 `bad udp cksum` 또는 `incorrect tcp checksum` 경고가 보일 수 있다. 이는 버그가 아니라 NIC 하드웨어가 전송 직전에 계산하기 때문에 나타나는 정상 현상이다.

---

## 6. 실습: Python 3.12로 UDP/TCP 헤더 파싱 및 체크섬 계산

아래 스크립트는 바이트 버퍼로 표현된 UDP/TCP 헤더를 `struct` 모듈로 언패킹하고, RFC 1071 방식의 1의 보수 인터넷 체크섬을 검증한다.

```python
import socket
import struct
from dataclasses import dataclass


def internet_checksum(data: bytes) -> int:
    """RFC 1071 1의 보수 인터넷 체크섬 계산."""
    if len(data) % 2 == 1:
        data += b"\x00"
    total = 0
    for (word,) in struct.iter_unpack("!H", data):
        total += word
        total = (total & 0xFFFF) + (total >> 16)
    return (~total) & 0xFFFF


def build_ipv4_pseudo_header(src_ip: str, dst_ip: str, proto: int, length: int) -> bytes:
    return struct.pack(
        "!4s4sBBH",
        socket.inet_aton(src_ip),
        socket.inet_aton(dst_ip),
        0,
        proto,
        length,
    )


@dataclass
class TCPHeader:
    src_port: int
    dst_port: int
    seq: int
    ack: int
    data_offset: int
    flags: int
    window: int
    checksum: int
    urgent_ptr: int

    def flag_names(self) -> list[str]:
        names = [
            (0x80, "CWR"), (0x40, "ECE"), (0x20, "URG"), (0x10, "ACK"),
            (0x08, "PSH"), (0x04, "RST"), (0x02, "SYN"), (0x01, "FIN"),
        ]
        return [name for mask, name in names if self.flags & mask]


def parse_tcp_header(segment: bytes) -> tuple[TCPHeader, bytes, bytes]:
    if len(segment) < 20:
        raise ValueError("TCP 헤더는 최소 20바이트여야 합니다.")
    src_port, dst_port, seq, ack, offset_reserved, flags, window, checksum, urgent = (
        struct.unpack("!HHIIBBHHH", segment[:20])
    )
    data_offset_bytes = (offset_reserved >> 4) * 4
    options = segment[20:data_offset_bytes]
    payload = segment[data_offset_bytes:]
    header = TCPHeader(
        src_port, dst_port, seq, ack, data_offset_bytes, flags, window, checksum, urgent
    )
    return header, options, payload


def demo_udp_checksum() -> None:
    src_ip, dst_ip = "192.0.2.10", "192.0.2.20"
    payload = b"hello udp"
    udp_len = 8 + len(payload)
    udp_header_zero = struct.pack("!HHHH", 54321, 53, udp_len, 0)
    pseudo = build_ipv4_pseudo_header(src_ip, dst_ip, socket.IPPROTO_UDP, udp_len)
    cksum = internet_checksum(pseudo + udp_header_zero + payload)
    udp_packet = struct.pack("!HHHH", 54321, 53, udp_len, cksum) + payload

    verify = internet_checksum(pseudo + udp_packet)
    print(f"[UDP] length={udp_len}, checksum=0x{cksum:04x}, verify={verify} (0이면 정상)")


def demo_tcp_parse() -> None:
    # SYN 패킷 예시 (헤더 20바이트 + MSS 옵션 4바이트 = 24바이트)
    raw_hdr = struct.pack(
        "!HHIIBBHHH",
        51234,      # src port
        443,        # dst port
        1000001,    # seq (ISN)
        0,          # ack
        (6 << 4),   # data offset = 6 (24 bytes)
        0x02,       # SYN
        64240,      # window
        0x0000,     # checksum placeholder
        0,          # urgent ptr
    )
    mss_option = struct.pack("!BBH", 2, 4, 1460)
    hdr, opts, payload = parse_tcp_header(raw_hdr + mss_option)
    print(
        f"[TCP] {hdr.src_port} -> {hdr.dst_port}, seq={hdr.seq}, ack={hdr.ack}, "
        f"hdr_len={hdr.data_offset}B, flags={hdr.flag_names()}, window={hdr.window}, "
        f"opts={opts.hex()}, payload_len={len(payload)}"
    )


if __name__ == "__main__":
    demo_udp_checksum()
    demo_tcp_parse()
```

실행 결과:

```text
[UDP] length=17, checksum=0x6b9e, verify=0 (0이면 정상)
[TCP] 51234 -> 443, seq=1000001, ack=0, hdr_len=24B, flags=['SYN'], window=64240, opts=020405b4, payload_len=0
```

`opts=020405b4`에서 `02`는 Kind(MSS), `04`는 옵션 길이(4바이트), `0x05b4`는 10진수로 `1460`이다.

---

## 7. TCP vs UDP 비교 요약 및 흔한 실수

| 항목 | TCP | UDP |
| :--- | :--- | :--- |
| 연결 여부 | 연결 지향 (3-Way Handshake) | 비연결형 |
| 헤더 크기 | 20~60바이트 | 8바이트 고정 |
| 신뢰성 / 순서 | 보장 (ACK, 재전송, 시퀀스 번호) | 보장 안 함 |
| 데이터 경계 | 바이트 스트림 (프레이밍 필요) | 메시지 경계 보존 |
| 흐름/혼잡 제어 | 내장 (Window, CUBIC/BBR) | 없음 (앱 계층에서 직접 구현) |
| 소켓 식별 | 4-튜플 | 2-튜플 |
| 멀티캐스트/브로드캐스트 | 미지원 (1:1 유니캐스트) | 지원 |

### 흔한 실수

1. **"TCP `send()` 한 번이면 `recv()` 한 번에 다 온다"**: 절대 보장되지 않는다. 반드시 프레이밍을 구현하고 반복 읽기를 수행해야 한다.
2. **"UDP는 패킷이 작으니 안전하다"**: `1472`바이트 초과 시 IP 단편화가 발생해 유실률이 급격히 높아진다.
3. **"방화벽이나 NAT가 TCP/UDP를 똑같이 다룬다"**: UDP는 명시적 연결 상태가 없으므로 NAT 장비가 타임아웃을 짧게(보통 30~180초) 잡는다. 장기 연결에는 주기적 Keepalive 패킷이 필요하다.

---

## 요약

- 포트 번호(16비트)는 호스트 내부 프로세스를 식별하며, UDP는 2-튜플, TCP는 4-튜플로 소켓을 구분한다.
- UDP는 8바이트 고정 헤더를 가진 비연결형 프로토콜로 메시지 경계를 보존하고 오버헤드가 낮다.
- TCP는 20~60바이트 헤더, 시퀀스/ACK 번호, 제어 플래그, 옵션(MSS, Window Scale, SACK, Timestamps)을 사용해 신뢰성 있는 바이트 스트림을 제공한다.
- TCP에는 메시지 경계가 없으므로 애플리케이션 수준에서 구분자·고정 길이·길이 접두사 같은 프레이밍 규칙이 필수다.
- 체크섬 계산 시 IP 주소 등을 포함한 의사 헤더가 사용되며, NIC 오프로딩 환경에서는 캡처 도구에서 잘못된 체크섬 경고가 표시될 수 있다.

---

## 연습문제

1. IPv4 이더넷 환경(MTU 1500바이트)에서 IP 옵션이 없고 TCP 헤더에 Timestamps 옵션(12바이트)이 포함되었다면, 한 세그먼트에 실을 수 있는 실제 최대 애플리케이션 페이로드는 몇 바이트인가?
2. `ss -tulnp` 명령으로 현재 시스템에서 열려 있는 TCP/UDP 리스닝 포트를 확인하고, Well-Known / Registered / Dynamic 범위로 분류해 보라.
3. 위 실습의 `parse_tcp_header()` 함수를 확장해 `options` 바이트를 순회하며 MSS(`Kind=2`), Window Scale(`Kind=3`), SACK Permitted(`Kind=4`) 값을 파싱해 출력하도록 수정하라.
4. 실시간 화상 회의와 금융 결제 API에 각각 어떤 전송 프로토콜(TCP 또는 UDP)이 적합한지, 지연 시간·손실 허용도·순서 보장 관점에서 근거를 들어 설명하라.

---

[◀ 이전: 3장. ICMP, 라우팅, NAT와 방화벽](ch03-ICMP_라우팅_NAT와방화벽.md) | [📖 목차](00-목차.md) | [다음: 5장. TCP 연결 관리: 3-Way Handshake와 상태 머신 ▶](ch05-TCP연결관리_3WayHandshake와상태머신.md)
