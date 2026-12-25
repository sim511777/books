# 6장. TCP 흐름 제어, 혼잡 제어, 재전송

[◀ 이전: 5장. TCP 연결 관리: 3-Way Handshake와 상태 머신](ch05-TCP연결관리_3WayHandshake와상태머신.md) | [📖 목차](00-목차.md) | [다음: 7장. 소켓 프로그래밍 기초: TCP 에코 서버 ▶](ch07-소켓프로그래밍기초_TCP에코서버.md)

---

TCP가 신뢰성과 높은 처리량을 동시에 달성하려면 두 가지 서로 다른 문제를 풀어야 한다. 하나는 **"수신자가 소화할 수 있는 속도보다 빠르게 보내지 않기(흐름 제어, Flow Control)"** 이고, 다른 하나는 **"중간 네트워크가 감당할 수 있는 용량보다 빠르게 보내지 않기(혼잡 제어, Congestion Control)"** 다. 여기에 패킷 유실을 감지해 복구하는 **재전송(Retransmission)** 메커니즘까지 합쳐져야 현대 인터넷의 TCP 성능이 완성된다.

---

## 1. 슬라이딩 윈도우와 흐름 제어 (Flow Control)

매 세그먼트를 보내고 `ACK`를 기다리는 Stop-and-Wait 방식은 RTT가 큰 회선에서 대역폭을 거의 쓰지 못한다. TCP는 `ACK`를 기다리지 않고 여러 바이트를 연속으로 보낼 수 있도록 **슬라이딩 윈도우(Sliding Window)** 를 사용한다.

### 1.1 송신자 관점의 윈도우

송신자는 TCP 헤더의 수신 윈도우(`rwnd`)와 자신의 혼잡 윈도우(`cwnd`) 중 작은 값을 실제 전송 가능 한도로 삼는다.

```text
유효 전송 윈도우(Effective Window) = min(rwnd, cwnd)
비행 중 데이터(Bytes In Flight) = LastByteSent - LastByteAcked <= min(rwnd, cwnd)
```

```text
  [이미 ACK 받음] | [전송됨·ACK 대기(In Flight)] [전송 가능] | [전송 불가]
  ---------------+-------------------------------------------+--------------
                 ^                                           ^
           LastByteAcked                               LastByteAcked + min(rwnd, cwnd)
```

### 1.2 제로 윈도우(Zero Window)와 Persist Timer

수신 애플리케이션이 `recv()`를 느리게 호출해 수신 버퍼가 가득 차면, 수신 측은 `Window = 0`을 알려 송신을 멈추게 한다. 문제는 이후 수신 버퍼가 다시 비었을 때 보낸 Window Update `ACK`가 유실되면 양측이 영원히 기다리는 **교착 상태(Deadlock)** 에 빠진다는 점이다.

이를 막기 위해 송신 측은 `rwnd = 0`을 받으면 **Persist Timer** 를 가동해 주기적으로 1바이트짜리 **Zero Window Probe** 패킷을 보내 현재 수신 윈도우 크기를 다시 확인한다.

### 1.3 Window Scale과 BDP(Bandwidth-Delay Product)

대역폭이 넓은 장거리 회선(LFN, Long Fat Network)에서는 네트워크 파이프라인을 가득 채우는 데 필요한 데이터 양인 **BDP** 가 매우 크다.

$$\text{BDP} = \text{대역폭 (bytes/s)} \times \text{RTT (s)}$$

예를 들어 대역폭 `1 Gbps`(`125 MB/s`), `RTT = 40 ms`(`0.04 s`)라면 `BDP = 5 MB`다. TCP 기본 16비트 `Window` 최댓값(`65,535`바이트)만으로는 파이프라인의 **약 1.3%** 밖에 채우지 못한다. 따라서 3-Way Handshake에서 **Window Scale 옵션** 을 협상해 윈도우 크기를 수 MB 이상으로 확장하고, OS의 송수신 버퍼(`net.core.rmem_max`, `net.core.wmem_max`, `net.ipv4.tcp_rmem`, `net.ipv4.tcp_wmem`)도 BDP 이상으로 튜닝해야 한다.

---

## 2. 재전송 메커니즘: RTO, Fast Retransmit, SACK

### 2.1 RTO(Retransmission Timeout) 계산 (RFC 6298)

TCP는 RTT 샘플을 측정해 평활화된 RTT(`SRTT`)와 변동 폭(`RTTVAR`)을 지수 가중 이동 평균(EWMA)으로 추적하고 재전송 타임아웃(`RTO`)을 계산한다.

- `SRTT = (1 - α) * SRTT + α * R` (보통 `α = 1/8`)
- `RTTVAR = (1 - β) * RTTVAR + β * |SRTT - R|` (보통 `β = 1/4`)
- `RTO = SRTT + max(G, 4 * RTTVAR)`

타임아웃이 연속으로 발생하면 네트워크 혼잡이 심각한 것으로 간주하고 **지수 백오프(Exponential Backoff)** 를 적용해 `RTO`를 2배씩 늘린다.

### 2.2 빠른 재전송 (Fast Retransmit)

타임아웃까지 기다리면(최소 수백 ms 이상) 처리량이 크게 떨어진다. 중간 세그먼트 하나가 유실되고 뒤따른 세그먼트들이 수신 측에 도착하면, 수신 측은 이미 받은 마지막 연속 바이트의 **중복 ACK(Duplicate ACK)** 를 보낸다.

- 송신 측이 **3개의 중복 ACK**(총 4번의 동일 ACK)를 받으면 타임아웃을 기다리지 않고 유실된 것으로 추정되는 세그먼트를 즉시 재전송한다.

### 2.3 SACK (Selective Acknowledgment)

누적 ACK만 사용하면 패킷이 여러 개 연속 유실되었을 때 이미 도착한 패킷까지 불필요하게 재전송해야 한다. **SACK 옵션** 을 켜면 수신 측이 실제로 받은 비연속 블록의 `[Left Edge, Right Edge]` 범위를 헤더에 실어 보내므로, 송신 측은 **정말 빠진 구간만** 정확히 재전송할 수 있다.

---

## 3. 혼잡 제어(Congestion Control)의 원리

수신 버퍼가 넉넉하더라도 중간 라우터의 큐가 넘치면 패킷 유실과 지연 급증이 발생한다. TCP 송신 측은 **혼잡 윈도우(`cwnd`)** 를 스스로 조절해 네트워크의 가용 대역폭을 탐색한다.

```mermaid
flowchart LR
    SS["Slow Start (지수 증가: RTT마다 cwnd 2배)"] -->|"cwnd >= ssthresh"| CA["Congestion Avoidance (선형/함수 증가)"]
    CA -->|"3 Dup ACK (경미한 손실)"| FR["Fast Recovery (ssthresh=cwnd/2, 감소 후 복귀)"]
    FR --> CA
    CA -->|"RTO Timeout (심각한 손실)"| TO["ssthresh=cwnd/2, cwnd=1 MSS"]
    TO --> SS
```

### 3.1 4단계 핵심 알고리즘 (전통적 Reno 기준)

1. **Slow Start (느린 시작)**: 초기 `cwnd`(현대 리눅스 기본 `10 MSS`, RFC 6928)에서 시작해, `ACK`를 받을 때마다 `cwnd`를 늘린다(결과적으로 **매 RTT마다 2배** 증가). `ssthresh`(Slow Start Threshold)에 도달하면 다음 단계로 넘어간다.
2. **Congestion Avoidance (혼잡 회피)**: `cwnd`를 매 RTT마다 완만하게(Reno는 `1 MSS`씩 선형으로) 늘리며 포화 지점을 탐색한다.
3. **Fast Recovery (빠른 회복)**: 3개의 중복 ACK로 유실을 감지하면 `ssthresh = cwnd / 2`로 줄이고 `cwnd`를 `1 MSS`로 떨어뜨리는 대신 절반 수준에서 바로 회복을 시작한다.
4. **Timeout 대응**: `RTO` 만료는 심각한 혼잡 신호이므로 `ssthresh = max(cwnd / 2, 2 MSS)`로 낮추고 `cwnd`를 다시 초기값(`1 MSS`)으로 줄여 Slow Start부터 재시작한다.

---

## 4. 현대 혼잡 제어 알고리즘: CUBIC vs BBR

오늘날 리눅스 서버 환경에서는 Reno 대신 **CUBIC** 과 **BBR** 이 사실상 표준이다.

| 비교 항목 | CUBIC (리눅스 기본) | BBR (Bottleneck Bandwidth and RTT) |
| :--- | :--- | :--- |
| 혼잡 신호 | **패킷 손실(Loss-based)** | **대역폭 추정치 + 최소 RTT(Model-based)** |
| 윈도우 증가 함수 | 마지막 손실 이후 경과 시간의 **3차 함수(Cubic)** | 상태 머신(Startup → Drain → ProbeBW → ProbeRTT) |
| 고속·장거리 회선 | RTT가 크거나 패킷 손실률이 0.1~1%만 되어도 처리량 급락 | 손실에 덜 민감해 고대역폭·고지연 환경에서 유리 |
| 버퍼블로트(Bufferbloat) | 라우터 큐를 가득 채운 뒤 손실이 나야 감속하므로 지연 증가 | 라우터 큐를 얕게 유지해 지연(Tail Latency) 개선 |
| 공정성(Fairness) | 동일 RTT의 CUBIC 흐름끼리 안정적 | 구버전 BBRv1은 손실 기반 흐름을 과도하게 밀어낼 수 있음(v2/v3에서 개선) |

### 4.1 리눅스에서 현재 혼잡 제어 알고리즘 확인 및 확인 명령

```bash
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
```

```text
net.ipv4.tcp_available_congestion_control = reno cubic bbr
net.ipv4.tcp_congestion_control = cubic
```

연결별 실시간 `cwnd`, `ssthresh`, `rtt`, `retrans` 정보는 `ss -ti`로 확인할 수 있다.

```bash
ss -ti dst 127.0.0.1
```

```text
ESTAB  0  0  127.0.0.1:443  127.0.0.1:53214
    cubic wscale:7,7 rto:201 rtt:0.045/0.022 mss:1448 pmtu:1500
    cwnd:10 bytes_sent:524288 bytes_acked:524289 segs_out:365 segs_in:182
    send 2.57Gbps pacing_rate 5.14Gbps
```

---

## 5. 지연과 처리량에 영향을 주는 핵심 설정

### 5.1 Nagle 알고리즘과 Delayed ACK의 충돌

- **Nagle 알고리즘**: 작은 패킷이 네트워크를 넘치게 하는 것을 막기 위해, 아직 `ACK`되지 않은 데이터가 있으면 작은 쓰기 데이터를 모아 `MSS`가 찰 때까지 기다렸다가 보낸다.
- **Delayed ACK**: 수신 측은 모든 데이터 패킷마다 즉시 `ACK`를 보내지 않고 약 `40 ms`~`200 ms` 정도 기다렸다가 다음 데이터나 후속 패킷의 `ACK`에 편승(Piggybacking)시킨다.
- **충돌 결과**: 송신 측이 작은 데이터를 두 번 나눠 쓰고(`write` → `write`) Nagle이 켜져 있고 수신 측이 Delayed ACK를 쓰면, 두 번째 데이터가 **40ms씩 멈추는 치명적인 지연** 이 발생한다.

따라서 API 서버, 게임 서버, RPC 프레임워크처럼 **저지연 요청-응답** 이 중요한 소켓에는 보통 `TCP_NODELAY`를 켜서 Nagle 알고리즘을 비활성화한다.

```python
import socket

sock = socket.create_connection(("127.0.0.1", 8080))
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
```

> [!TIP]
> `TCP_NODELAY`를 켰다고 해서 매 바이트마다 `send()`를 호출하면 시스템 콜과 헤더 오버헤드가 커진다. 애플리케이션 레벨에서 응답 헤더와 본문을 하나의 버퍼(또는 `writev`)로 모아 한 번에 보내고 `TCP_NODELAY`를 켜는 것이 가장 이상적이다.

---

## 6. 실습: BDP 계산기 및 혼잡 제어 시뮬레이션 (Python 3.12)

아래 스크립트는 회선 스펙에 따른 BDP와 필요한 Window Scale 값을 계산하고, 간단한 Reno 스타일 `cwnd` 변화를 시뮬레이션한다.

```python
import math


def calculate_bdp(bandwidth_mbps: float, rtt_ms: float) -> None:
    bytes_per_sec = (bandwidth_mbps * 1_000_000) / 8
    rtt_sec = rtt_ms / 1000.0
    bdp_bytes = int(bytes_per_sec * rtt_sec)
    shift = 0
    while (65535 << shift) < bdp_bytes and shift < 14:
        shift += 1
    max_window = 65535 << shift
    print(
        f"BW={bandwidth_mbps:.0f} Mbps, RTT={rtt_ms:.0f} ms -> "
        f"BDP={bdp_bytes / 1024:,.1f} KiB ({bdp_bytes:,} B), "
        f"권장 Window Scale={shift} (최대 {max_window / (1024*1024):.1f} MiB)"
    )


def simulate_reno(rounds: int = 20, loss_round: int = 10, timeout_round: int = 16) -> None:
    cwnd = 10.0  # 현대 리눅스 initcwnd = 10 MSS
    ssthresh = 64.0
    print("\nRound |  cwnd | ssthresh | Event")
    print("-" * 46)
    for r in range(1, rounds + 1):
        event = "Slow Start" if cwnd < ssthresh else "Congestion Avoidance"
        if r == loss_round:
            event = "3 Dup ACK (Fast Recovery)"
            ssthresh = max(cwnd / 2.0, 2.0)
            cwnd = ssthresh
        elif r == timeout_round:
            event = "RTO Timeout"
            ssthresh = max(cwnd / 2.0, 2.0)
            cwnd = 1.0
        else:
            if cwnd < ssthresh:
                cwnd = min(cwnd * 2.0, ssthresh) if cwnd * 2 > ssthresh else cwnd * 2.0
            else:
                cwnd += 1.0
        print(f"{r:5d} | {cwnd:5.1f} | {ssthresh:8.1f} | {event}")


if __name__ == "__main__":
    calculate_bdp(100, 10)
    calculate_bdp(1000, 40)
    calculate_bdp(10000, 80)
    simulate_reno()
```

실행 결과:

```text
BW=100 Mbps, RTT=10 ms -> BDP=122.1 KiB (125,000 B), 권장 Window Scale=1 (최대 0.1 MiB)
BW=1000 Mbps, RTT=40 ms -> BDP=4,882.8 KiB (5,000,000 B), 권장 Window Scale=7 (최대 8.0 MiB)
BW=10000 Mbps, RTT=80 ms -> BDP=97,656.2 KiB (100,000,000 B), 권장 Window Scale=11 (최대 128.0 MiB)

Round |  cwnd | ssthresh | Event
----------------------------------------------
    1 |  20.0 |     64.0 | Slow Start
    2 |  40.0 |     64.0 | Slow Start
    3 |  64.0 |     64.0 | Slow Start
    4 |  65.0 |     64.0 | Congestion Avoidance
    5 |  66.0 |     64.0 | Congestion Avoidance
    6 |  67.0 |     64.0 | Congestion Avoidance
    7 |  68.0 |     64.0 | Congestion Avoidance
    8 |  69.0 |     64.0 | Congestion Avoidance
    9 |  70.0 |     64.0 | Congestion Avoidance
   10 |  35.0 |     35.0 | 3 Dup ACK (Fast Recovery)
   11 |  36.0 |     35.0 | Congestion Avoidance
   12 |  37.0 |     35.0 | Congestion Avoidance
   13 |  38.0 |     35.0 | Congestion Avoidance
   14 |  39.0 |     35.0 | Congestion Avoidance
   15 |  40.0 |     35.0 | Congestion Avoidance
   16 |   1.0 |     20.0 | RTO Timeout
   17 |   2.0 |     20.0 | Slow Start
   18 |   4.0 |     20.0 | Slow Start
   19 |   8.0 |     20.0 | Slow Start
   20 |  16.0 |     20.0 | Slow Start
```

---

## 요약

- 흐름 제어는 수신 버퍼(`rwnd`)를 보호하고, 혼잡 제어는 중간 네트워크(`cwnd`)를 보호한다. 실제 비행 중 데이터는 `min(rwnd, cwnd)`로 제한된다.
- 고속·장거리 회선에서는 `BDP = Bandwidth × RTT`만큼 윈도우가 필요하므로 Window Scale과 커널 버퍼 튜닝이 필수다.
- TCP는 `RTO` 타임아웃 외에 **3 중복 ACK 기반 Fast Retransmit** 과 **SACK** 으로 손실을 빠르게 복구한다.
- 현대 리눅스는 패킷 손실 기반 **CUBIC** 을 기본으로 사용하며, 대역폭과 최소 RTT를 모델링하는 **BBR** 은 고지연·저손실 요구 환경에서 강점을 보인다.
- 저지연 요청-응답 서비스에서는 Nagle 알고리즘과 Delayed ACK의 충돌(40ms 스파이크)을 피하기 위해 `TCP_NODELAY`를 활성화한다.

---

## 연습문제

1. 서울-미국 서부 간 RTT가 `130 ms`이고 대역폭이 `500 Mbps`일 때 BDP는 약 몇 MB인가? Window Scale이 꺼져 있다면(`rwnd` 최대 64KB) 이론상 최대 처리량은 대략 몇 Mbps로 제한되는가?
2. `ss -ti` 출력에서 `cwnd:10`인데 `bytes_sent`가 수십 MB이고 `retrans`가 계속 증가하고 있다면 어떤 상황을 의심해야 하는가?
3. Fast Retransmit이 발생했을 때와 RTO Timeout이 발생했을 때 `cwnd`의 변화가 다른 이유를 네트워크 혼잡 심각도 관점에서 설명하라.
4. `TCP_NODELAY`를 활성화하면 안 될 수 있는 대량 스트리밍/터미널 환경의 사례를 들고, 애플리케이션 버퍼링과 함께 사용할 때의 장점을 정리하라.

---

[◀ 이전: 5장. TCP 연결 관리: 3-Way Handshake와 상태 머신](ch05-TCP연결관리_3WayHandshake와상태머신.md) | [📖 목차](00-목차.md) | [다음: 7장. 소켓 프로그래밍 기초: TCP 에코 서버 ▶](ch07-소켓프로그래밍기초_TCP에코서버.md)
