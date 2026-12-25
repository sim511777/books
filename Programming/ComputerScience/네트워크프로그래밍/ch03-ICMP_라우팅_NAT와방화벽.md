# 3장. ICMP, 라우팅, NAT와 방화벽

[◀ 이전: 2장. 이더넷, ARP, IP와 서브네팅](ch02-이더넷_ARP_IP와서브네팅.md) | [📖 목차](00-목차.md) | [다음: 4장. UDP와 TCP 기초: 헤더와 포트 ▶](ch04-UDP와TCP기초_헤더와포트.md)

---

## 들어가며

IP는 목적지까지 패킷을 **최선형(Best-Effort)** 으로 전달할 뿐, 중간에 패킷이 왜 버려졌는지 알려주지 않습니다. 그 빈자리를 채워 주는 진단·제어 프로토콜이 **ICMP**입니다. 또한 패킷이 수만 개의 네트워크 중 어느 길로 가야 하는지 결정하는 것이 **라우팅(Routing)**, 부족한 IPv4 공인 주소를 수십억 대의 기기가 나눠 쓰게 해 준 기술이 **NAT**, 그리고 원치 않는 패킷을 걸러 내는 문지기가 **방화벽(Firewall)** 입니다.

이 장에서는 L3 계층의 실무 핵심 요소들을 연결해 이해하고, `ping`, `traceroute`, `ip route`, `nftables`/`iptables`를 직접 다뤄 보겠습니다.

---

## 3.1 ICMP: 네트워크의 신경계

**ICMP(Internet Control Message Protocol)** 는 IP 패킷 내부(Protocol 번호 `1`, IPv6는 `58`)에 실려 전송되는 제어·오류 보고 프로토콜입니다. 포트 번호가 없다는 점이 TCP/UDP와 다릅니다.

### 실무에서 자주 만나는 ICMP Type / Code

| Type | Code | 이름 | 의미와 실무 상황 |
| :--- | :--- | :--- | :--- |
| `8` | `0` | Echo Request | `ping` 요청 |
| `0` | `0` | Echo Reply | `ping` 응답 |
| `3` | `0` | Destination Network Unreachable | 목적지 네트워크로의 라우팅 경로 없음 |
| `3` | `1` | Destination Host Unreachable | 같은 LAN에서 ARP 응답 실패 등 호스트 도달 불가 |
| `3` | `3` | Destination Port Unreachable | UDP 포트에 LISTEN 중인 프로세스가 없음 |
| `3` | `4` | Fragmentation Needed (DF set) | **PMTUD 핵심** — 다음 홉 MTU가 더 작음 |
| `3` | `13` | Communication Administratively Prohibited | 방화벽/ACL에 의해 명시적 거부됨 |
| `11` | `0` | Time Exceeded (TTL=0) | **`traceroute`의 원리** — 라우팅 루프 또는 홉 도달 |

### `ping`과 `traceroute`의 동작 원리

```bash
# 4번만 핑 전송
ping -c 4 8.8.8.8
```

예시 출력:

```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=28.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=27.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=117 time=28.1 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=117 time=28.6 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 27.912/28.250/28.610/0.268 ms
```

- `56(84) bytes`: ICMP 페이로드 56B + ICMP 헤더 8B + IPv4 헤더 20B = 84B.
- `ttl=117`: 응답자의 초기 TTL이 보통 128이므로 약 11개의 라우터를 거쳤음을 추정할 수 있습니다.

**`traceroute`는 어떻게 경로를 알아낼까요?**
아주 기발한 아이디어입니다. **TTL을 1, 2, 3, ...으로 1씩 늘려 가며** 패킷(리눅스 기본은 UDP 높은 포트, `-I`는 ICMP, `-T`는 TCP)을 보냅니다.
- TTL=1 패킷은 첫 번째 라우터에서 TTL이 0이 되어 폐기되고, 그 라우터가 **ICMP Time Exceeded**를 보내 줍니다 → 1번 홉 IP 확인!
- TTL=2 패킷은 두 번째 라우터에서 폐기되고 응답 → 2번 홉 IP 확인!
- 최종 목적지에 도착하면 포트 도달 불가(UDP)나 Echo Reply(ICMP)가 돌아와 종료됩니다.

```bash
# -n: 역방향 DNS 조회 생략(빠름), -I: ICMP 모드
traceroute -n -I 8.8.8.8
```

예시 출력:

```text
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.0.1    1.214 ms  1.102 ms  1.051 ms
 2  10.120.0.1     6.421 ms  6.310 ms  6.288 ms
 3  * * *
 4  72.14.215.85   27.910 ms 28.012 ms 27.845 ms
 5  8.8.8.8        28.211 ms 28.104 ms 28.199 ms
```

> [!NOTE]
> **`* * *`가 중간에 보여도 장애가 아닐 수 있습니다.**
> 많은 통신사 라우터는 보안과 CPU 보호를 위해 ICMP Time Exceeded 응답을 제한(rate-limit)하거나 차단합니다. **중간에 `* * *`가 있어도 최종 목적지까지 정상적으로 도달하고 RTT가 안정적이라면 정상**입니다.

---

## 3.2 라우팅(Routing)과 최장 프리픽스 매칭(LPM)

라우터(그리고 모든 리눅스 호스트)는 **라우팅 테이블**을 보고 다음 홉(Next Hop)과 출력 인터페이스를 결정합니다.

### 리눅스 라우팅 테이블 확인

```bash
ip route show
```

예시 출력:

```text
default via 192.168.0.1 dev eth0 proto dhcp metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1
192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.42 metric 100
```

### 최장 프리픽스 매칭(LPM, Longest Prefix Match)

라우팅 테이블에 목적지 IP와 일치하는 경로가 **여러 개** 있을 때는, **프리픽스 길이(`/N`)가 가장 긴(가장 구체적인) 경로**를 선택합니다.

예를 들어 테이블에 아래 세 규칙이 있다면:
1. `0.0.0.0/0` (기본 경로, `default`) → 게이트웨이 A
2. `10.0.0.0/8` → 게이트웨이 B
3. `10.20.30.0/24` → 게이트웨이 C

목적지 `10.20.30.5`는 셋 다 일치하지만, `/24`가 가장 길기 때문에 **게이트웨이 C**로 보냅니다.

특정 IP가 실제로 어느 경로와 인터페이스를 타는지 즉시 확인하려면 `ip route get`이 최고입니다.

```bash
ip route get 8.8.8.8
# 출력 예: 8.8.8.8 via 192.168.0.1 dev eth0 src 192.168.0.42 uid 1000
```

### 정적 라우팅 vs 동적 라우팅 (OSPF, BGP)

- **정적 라우팅(Static)**: 관리자가 `ip route add`로 직접 경로를 입력합니다. 단순하고 예측 가능하지만 장애 시 자동 우회가 어렵습니다.
- **IGP(Interior Gateway Protocol)**: **하나의 조직(AS, Autonomous System) 내부** 라우터끼리 경로를 주고받습니다. 대표적인 프로토콜이 **OSPF**(링크 상태 기반, 최단 경로 Dijkstra 알고리즘)입니다.
- **EGP(Exterior Gateway Protocol)**: **인터넷 전체의 AS 간** 라우팅을 담당합니다. 사실상 **BGP(Border Gateway Protocol)** 하나가 전 세계 인터넷을 묶고 있습니다. 클라우드 VPC Direct Connect나 Anycast CDN도 BGP로 동작합니다.

---

## 3.3 NAT와 NAPT: IPv4 주소 고갈을 버틴 일등 공신

가정용 공유기 뒤에 노트북, 스마트폰, 태블릿이 모두 사설 IP(`192.168.0.x`)를 쓰면서도 동시에 같은 웹 서버에 접속할 수 있는 이유는 **NAPT(Network Address Port Translation, 흔히 PAT 또는 그냥 NAT)** 덕분입니다.

### 동작 예시 (SNAT / Masquerade)

```text
[내부 호스트 -> 외부 서버 요청]
  원본 패킷:  192.168.0.10:54321  --->  93.184.216.34:443
       │ (공유기 NAT 테이블 기록: 192.168.0.10:54321 <-> 203.0.113.5:40001)
       ▼
  변환 패킷:  203.0.113.5:40001   --->  93.184.216.34:443

[외부 서버 -> 내부 호스트 응답]
  응답 패킷:  93.184.216.34:443   --->  203.0.113.5:40001
       │ (공유기 NAT 테이블 역조회: 40001 -> 192.168.0.10:54321)
       ▼
  변환 패킷:  93.184.216.34:443   --->  192.168.0.10:54321
```

- **SNAT(Source NAT)**: 출발지 IP/포트를 바꿉니다. 사설망의 클라이언트가 외부 인터넷으로 나갈 때(공유기, 클라우드 NAT Gateway) 사용합니다.
- **DNAT(Destination NAT)**: 목적지 IP/포트를 바꿉니다. 포트 포워딩이나 쿠버네티스 `Service`(ClusterIP → Pod IP)가 대표적입니다.
- **CGNAT(Carrier-Grade NAT)**: 통신사도 공인 IPv4가 부족해 가입자 여러 명을 또 한 번 NAT 뒤에 묶습니다(`100.64.0.0/10`). 이 경우 집 공유기에서 포트 포워딩을 설정해도 외부에서 직접 접속할 수 없습니다.

> [!TIP]
> **NAT의 부작용과 실무 대처**
> - **유휴 연결 끊김**: NAT 테이블은 메모리 한계 때문에 일정 시간(보통 30초~수 분) 트래픽이 없는 매핑을 삭제합니다. 장기 연결(WebSocket, DB 커넥션 풀, gRPC)에서는 **TCP Keepalive나 애플리케이션 레벨 Ping/Pong**이 필수입니다.
> - **클라이언트 원본 IP 손실**: DNAT나 리버스 프록시를 거치면 서버는 프록시 IP만 보게 됩니다. HTTP에서는 `X-Forwarded-For` / `Forwarded` 헤더, TCP 레벨에서는 **PROXY Protocol**을 사용합니다.

---

## 3.4 방화벽(Firewall): 패킷 필터링과 `nftables` / `iptables`

리눅스 커널에는 **Netfilter**라는 강력한 패킷 처리 프레임워크가 내장되어 있으며, 사용자 공간에서 이를 제어하는 도구가 과거의 `iptables`와 현대의 **`nftables`** 입니다.

### 스테이트리스(Stateless) vs 스테이트풀(Stateful)

- **스테이트리스**: 패킷 하나하나를 독립적으로 검사합니다. AWS **NACL**이 대표적입니다. 인바운드(80/443)뿐 아니라 **응답이 나가는 아웃바운드 임시 포트(1024~65535)** 까지 양방향 규칙을 모두 열어 주어야 합니다.
- **스테이트풀**: `conntrack` 모듈로 **연결 상태**(`NEW`, `ESTABLISHED`, `RELATED`, `INVALID`)를 추적합니다. AWS **Security Group**, `ufw`, 일반적인 `nftables`/`iptables` 규칙이 이에 해당하며, 들어오는 요청만 허용하면 그에 대한 응답 패킷은 자동으로 통과합니다.

### 실전 방화벽 규칙 예시 (`nftables`)

최신 리눅스(Debian 10+, Ubuntu 20.04+, RHEL 8+)의 표준인 `nftables`로 "기존 연결, 루프백, SSH(22), HTTP(80), HTTPS(443)만 허용하고 나머지는 기본 차단(drop)"하는 최소 규칙셋입니다.

```text
table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;

        # 1. 루프백 허용
        iifname "lo" accept

        # 2. 이미 수립되었거나 연관된 연결의 응답 허용 (스테이트풀)
        ct state established,related accept

        # 3. 비정상 상태 패킷 차단
        ct state invalid drop

        # 4. ICMP/ICMPv6 (ping, PMTUD 필수!)
        ip protocol icmp accept
        ip6 nexthdr icmpv6 accept

        # 5. 서비스 포트 허용
        tcp dport { 22, 80, 443 } accept
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

> [!CAUTION]
> **원격 서버에서 방화벽을 켤 때는 반드시 `tcp dport 22`와 `ct state established,related`를 먼저 허용하세요.**
> `policy drop` 상태에서 SSH 허용 규칙을 빼먹으면 그 즉시 터미널 접속이 끊깁니다.

### 연결 추적 테이블(`conntrack`) 확인

대규모 트래픽 서버에서 갑자기 패킷이 드롭된다면 `conntrack` 테이블이 가득 찼을 가능성이 있습니다.

```bash
# 현재 추적 중인 연결 수 / 최대치 확인
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
```

---

## 3.5 실습: Python으로 LPM(최장 프리픽스 매칭) 라우터 시뮬레이션하기

```python
import ipaddress

routing_table = [
    ("0.0.0.0/0", "203.0.113.1", "wan0"),
    ("10.0.0.0/8", "10.0.0.1", "corp0"),
    ("10.20.0.0/16", "10.20.0.1", "vpc0"),
    ("10.20.30.0/24", "10.20.30.1", "db0"),
]

parsed = [
    (ipaddress.ip_network(cidr), gw, iface)
    for cidr, gw, iface in routing_table
]

def lookup(dst_ip: str):
    ip = ipaddress.ip_address(dst_ip)
    matches = [entry for entry in parsed if ip in entry[0]]
    if not matches:
        return None
    # 프리픽스 길이(prefixlen)가 가장 긴 경로 선택
    return max(matches, key=lambda entry: entry[0].prefixlen)

for target in ["8.8.8.8", "10.99.1.5", "10.20.5.10", "10.20.30.42"]:
    net, gw, iface = lookup(target)
    print(f"{target:14s} -> match {str(net):15s} via {gw:12s} dev {iface}")
```

실행 결과:

```text
8.8.8.8        -> match 0.0.0.0/0       via 203.0.113.1  dev wan0
10.99.1.5      -> match 10.0.0.0/8      via 10.0.0.1     dev corp0
10.20.5.10     -> match 10.20.0.0/16    via 10.20.0.1    dev vpc0
10.20.30.42    -> match 10.20.30.0/24   via 10.20.30.1   dev db0
```

---

## 요약

- **ICMP**는 IP의 오류 보고와 진단을 담당하며, `ping`(Echo)과 `traceroute`(TTL 1씩 증가 + Time Exceeded)의 기반입니다.
- 라우팅은 **최장 프리픽스 매칭(LPM)** 으로 가장 구체적인 경로를 선택하며, 조직 내부는 **OSPF**, 인터넷 AS 간은 **BGP**가 담당합니다.
- **NAT/NAPT**는 IP/포트 변환으로 사설 IP 기기들이 공인 IP를 공유하게 해 주며, 유휴 타임아웃과 원본 IP 손실을 주의해야 합니다.
- **방화벽**은 스테이트풀(`conntrack`) 필터링을 통해 허용된 서비스와 기존 연결 응답만 통과시키는 것이 기본 원칙입니다.

---

## 연습문제

1. **진단 해석**: `traceroute -n` 결과 3번째 홉이 `* * *`로 표시되지만 6번째 홉인 최종 목적지는 정상적으로 응답합니다. 이 현상의 원인은 무엇입니까?
2. **ICMP와 PMTUD**: 방화벽에서 모든 ICMP를 무조건 `drop`하면 발생할 수 있는 대표적인 네트워크 장애 두 가지를 설명하세요.
3. **실습**: `ip route get 1.1.1.1`과 `ping -c 3 -M do -s 1472 1.1.1.1`을 실행해 보세요. 왜 `-s` 값을 `1472`로 주었는지(1,500B MTU와의 관계) 계산해 보세요.
4. **코드 확장**: 본문의 LPM 시뮬레이션 코드에 `metric`(비용) 필드를 추가하여, 동일한 프리픽스 길이의 경로가 둘 이상 있을 때 `metric`이 작은 경로를 선택하도록 수정해 보세요.

---

[◀ 이전: 2장. 이더넷, ARP, IP와 서브네팅](ch02-이더넷_ARP_IP와서브네팅.md) | [📖 목차](00-목차.md) | [다음: 4장. UDP와 TCP 기초: 헤더와 포트 ▶](ch04-UDP와TCP기초_헤더와포트.md)
