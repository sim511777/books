# 10장. DNS 원리와 이름 해석

[◀ 이전: 9장. I/O 멀티플렉싱: select, poll, epoll, kqueue](ch09-IO멀티플렉싱_select_poll_epoll_kqueue.md) | [📖 목차](00-목차.md) | [다음: 11장. HTTP/1.1 프로토콜 심화 ▶](ch11-HTTP11프로토콜심화.md)

---

브라우저에 `https://api.example.com`을 입력하면 TCP 3-Way Handshake보다 먼저 **DNS(Domain Name System) 이름 해석**이 일어납니다. DNS는 전 세계에 분산된 거대한 계층형 데이터베이스이며, 현대 웹 서비스에서 장애가 났을 때 가장 먼저 의심해야 할 "조용한 병목"이기도 합니다.

이 장에서는 DNS 계층 구조와 재귀/반복 질의 흐름, UDP/TCP 포트 53의 전환 규칙, 실무에서 반드시 알아야 할 레코드 유형, `dig` 명령어 분석법, 그리고 TTL 캐싱과 컨테이너(Kubernetes) 환경의 DNS 함정까지 깊이 있게 다룹니다.

---

## 10.1 DNS 계층 구조와 이름 해석의 여정

도메인 이름은 오른쪽에서 왼쪽으로 읽는 트리 구조입니다. 맨 끝의 루트(`.`)는 보통 생략하지만, `api.example.com.`처럼 끝까지 표기한 형태를 **FQDN(Fully Qualified Domain Name)**이라고 합니다.

```text
. (Root DNS Servers: a~m.root-servers.net, 13개 논리 클러스터 / Anycast로 전 세계 수백 대)
├── com. (TLD Name Server)
│   └── example.com. (Authoritative Name Server)
│       ├── www.example.com.
│       └── api.example.com.
├── org.
└── kr.
    └── co.kr.
```

### 재귀 질의(Recursive)와 반복 질의(Iterative)

클라이언트(브라우저/OS)가 `api.example.com`의 IP를 얻기까지의 전체 과정입니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트<br/>(Stub Resolver)
    participant R as 재귀 리졸버<br/>(ISP / 8.8.8.8 / 1.1.1.1)
    participant Root as 루트 네임서버 (.)
    participant TLD as TLD 네임서버 (.com)
    participant Auth as 권한 네임서버<br/>(example.com)

    C->>R: 1. api.example.com A? (재귀 질의)
    R->>Root: 2. api.example.com A? (반복 질의)
    Root-->>R: 3. .com TLD NS 목록 반환 (Referral)
    R->>TLD: 4. api.example.com A? (반복 질의)
    TLD-->>R: 5. example.com Auth NS 목록 반환
    R->>Auth: 6. api.example.com A? (반복 질의)
    Auth-->>R: 7. 93.184.216.34 (TTL 300)
    R-->>C: 8. 93.184.216.34 (캐시 후 반환)
```

- **재귀 질의(Recursive Query)**: 클라이언트는 리졸버에게 "최종 답을 알아다 달라"고 요청하고 기다립니다.
- **반복 질의(Iterative Query)**: 리졸버는 루트 → TLD → 권한 네임서버를 차례로 방문하며 다음으로 물어볼 서버의 주소(Referral)를 따라갑니다. 각 단계 결과는 캐시되므로, 이후 같은 `.com` 도메인 질의에서는 루트 서버를 건너뜁니다.

---

## 10.2 DNS 패킷 구조와 UDP/TCP 전환

DNS는 기본적으로 **UDP 포트 53**을 사용해 1 RTT 만에 빠르게 질의·응답합니다. 하지만 **TCP 포트 53**도 함께 사용합니다.

| 상황 | 사용 프로토콜 | 이유 |
| --- | --- | --- |
| 일반 질의/응답 | UDP 53 | 연결 수립 오버헤드 없이 1 RTT로 완료 |
| 응답 크기 > 512B (EDNS0 미사용) 또는 EDNS0 버퍼 초과 | **TCP 53** | 응답 헤더의 `TC(Truncated)` 플래그가 1로 오면 클라이언트가 TCP로 재질의 |
| 영역 전송 (`AXFR`/`IXFR`) | TCP 53 | 권한 서버 간 대량 존 데이터 동기화 |
| DoT (DNS over TLS) | TCP 853 | ISP/중간자 감청 및 변조 방지 |
| DoH (DNS over HTTPS) | TCP/UDP 443 | 일반 HTTPS 트래픽과 동일 포트로 프라이버시 강화 |

> [!NOTE]
> 최근에는 DNSSEC 서명이나 많은 TXT/AAAA 레코드 때문에 512바이트를 넘는 응답이 흔합니다. **방화벽에서 DNS를 허용할 때 UDP 53만 열고 TCP 53을 막아두면**, 간헐적으로 대용량 DNS 응답만 타임아웃되는 까다로운 장애가 발생합니다.

---

## 10.3 핵심 DNS 레코드 유형

| 레코드 | 의미 | 실무 예시 및 용도 |
| --- | --- | --- |
| `A` | IPv4 주소 매핑 | `api.example.com. → 203.0.113.10` |
| `AAAA` | IPv6 주소 매핑 | `api.example.com. → 2001:db8::1` |
| `CNAME` | 정식 이름(Canonical Name) 별칭 | `www.example.com. → cdn.provider.net.` |
| `ALIAS`/`ANAME` | 비표준(벤더 제공) 루트 별칭 | `example.com.`(Apex)에서 로드밸런서 도메인 매핑 시 A/AAAA로 동적 변환 |
| `MX` | 메일 서버 주소와 우선순위 | `10 mail1.example.com.` (숫자가 낮을수록 우선순위 높음) |
| `NS` | 도메인의 권한 네임서버 | `ns-1.awsdns.com.` |
| `TXT` | 임의 텍스트 정보 | 도메인 소유권 검증, SPF/DKIM/DMARC 이메일 보안 정책 |
| `SRV` | 서비스 위치(호스트+포트+우선순위) | `_http._tcp.service.consul.` 등 서비스 디스커버리 |
| `PTR` | 역방향 조회(IP → 도메인) | `10.113.0.203.in-addr.arpa. → mail.example.com.` (메일 평판 검증 필수) |
| `SOA` | 영역(Zone)의 권한 시작 정보 | 마스터 NS, 시리얼 번호, Refresh/Retry/Expire/Minimum TTL |
| `CAA` | 인증서 발급 허용 CA 지정 | `0 issue "letsencrypt.org"` (무단 인증서 발급 방지) |

### 왜 Zone Apex(`example.com`)에 `CNAME`을 둘 수 없는가?

RFC 1034 규칙상 **`CNAME` 레코드는 같은 이름의 다른 레코드(`SOA`, `NS`, `MX` 등)와 공존할 수 없습니다.** 도메인의 최상위(Zone Apex, 예: `example.com`)에는 반드시 `SOA`와 `NS` 레코드가 존재해야 하므로, 표준 DNS에서는 `example.com`에 `CNAME`을 설정할 수 없습니다. AWS Route 53의 `Alias`, Cloudflare의 `CNAME Flattening` 같은 기능이 이 제약을 우회하기 위해 권한 서버 단에서 최종 `A`/`AAAA`를 대신 반환합니다.

---

## 10.4 `dig` 명령어로 DNS 완전 해부

`nslookup`보다 훨씬 상세하고 정확한 `dig` 명령어는 네트워크 엔지니어의 필수 도구입니다.

### 기본 질의와 출력 섹션 읽기

```bash
dig @8.8.8.8 example.com A
```

```text
; <<>> DiG 9.18.18 <<>> @8.8.8.8 example.com A
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41234
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;example.com.                   IN      A

;; ANSWER SECTION:
example.com.            3600    IN      A       93.184.216.34

;; Query time: 24 msec
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)
;; MSG SIZE  rcvd: 56
```

눈여겨볼 핵심 항목:
- `status`: `NOERROR`(성공), `NXDOMAIN`(존재하지 않는 도메인), `SERVFAIL`(권한 서버 장애/DNSSEC 검증 실패), `REFUSED`(질의 거부)
- `flags`: `qr`(응답), `rd`(재귀 요청), `ra`(재귀 지원), `aa`(권한 서버의 직접 응답 — 캐시가 아님!), `tc`(UDP 잘림, TCP 재시도 필요)
- `3600`: 남은 TTL(초). 반복 실행하면 숫자가 줄어들며 캐시가 동작 중임을 확인할 수 있습니다.

### 실무에서 자주 쓰는 `dig` 옵션 모음

```bash
# IP만 깔끔하게 출력 (스크립트 활용)
dig +short example.com A

# 루트 네임서버부터 권한 네임서버까지 전체 경로 추적
dig +trace api.example.com

# MX / TXT / NS 레코드 조회
dig example.com MX +short
dig example.com TXT +short

# 역방향 조회 (PTR)
dig -x 8.8.8.8 +short

# TCP 강제 사용 (UDP 53 차단 여부나 대용량 응답 테스트)
dig +tcp example.com TXT
```

---

## 10.5 TTL, 캐싱 전략, Negative Caching

### TTL(Time To Live) 설계와 무중단 마이그레이션

- **긴 TTL(예: 3600~86400초)**: DNS 질의 수와 비용 감소, 권한 서버 장애 시에도 캐시로 일정 시간 버팀. 단, 장애 전환(Failover)이나 서버 이전이 느림.
- **짧은 TTL(예: 60~300초)**: 배포/마이그레이션/오토스케일링에 유리.

서버 IP를 무중단으로 변경할 때는 다음 순서를 지킵니다.
1. 이전 **하루 이상 전**에 TTL을 `3600` → `60`으로 낮춥니다(기존 긴 캐시가 만료될 시간을 벌어 줌).
2. 이전 당일, DNS 레코드를 새 IP로 변경합니다. (구/신 서버는 최소 몇 시간 이상 동시 가동)
3. 트래픽이 새 서버로 완전히 넘어온 것을 확인한 뒤 구 서버를 내리고 TTL을 원래대로 복구합니다.

### Negative Caching (존재하지 않는 도메인도 캐시된다)

존재하지 않는 도메인(`NXDOMAIN`)에 대한 응답도 재귀 리졸버에 캐시됩니다. 이때 유지 시간은 **SOA 레코드의 마지막 필드(Minimum TTL)**와 SOA 자체 TTL 중 작은 값을 따릅니다. 새로 배포할 도메인을 미리 잘못 조회해 `NXDOMAIN`이 캐시되면, 레코드를 생성한 뒤에도 한동안 접속이 안 될 수 있습니다.

---

## 10.6 OS 이름 해석, Kubernetes `ndots`, 애플리케이션 캐싱 함정

### Linux의 이름 해석 순서

Linux에서 `getaddrinfo()`를 호출하면 다음 순서로 설정을 참조합니다.

1. `/etc/nsswitch.conf`: `hosts: files dns` — 로컬 파일 먼저, 그다음 DNS 조회
2. `/etc/hosts`: 정적 IP-도메인 매핑 확인
3. `/etc/resolv.conf`: `nameserver`(리졸버 IP), `search`(검색 도메인), `options ndots:N`

### Kubernetes 환경의 `ndots:5` 함정

Kubernetes 파드의 기본 `/etc/resolv.conf`에는 보통 `options ndots:5`와 여러 `search` 도메인이 들어 있습니다. 점(`.`)이 5개 미만인 외부 도메인(예: `api.stripe.com`, 점 2개)을 조회하면 OS는 먼저 다음 순서로 모두 시도합니다.

```text
1. api.stripe.com.default.svc.cluster.local  (NXDOMAIN)
2. api.stripe.com.svc.cluster.local          (NXDOMAIN)
3. api.stripe.com.cluster.local              (NXDOMAIN)
4. api.stripe.com.ap-northeast-2.compute.internal (NXDOMAIN)
5. api.stripe.com                            (성공!)
```

A/AAAA를 동시에 조회하면 단 한 번의 요청에 **최대 10번의 DNS 질의**가 발생합니다! 지연 시간이 늘고 CoreDNS 부하가 커집니다. 외부 도메인 호출 시 **끝에 점을 붙인 FQDN(`api.stripe.com.`)**을 쓰거나, `dnsConfig`에서 `ndots` 값을 낮춰 최적화할 수 있습니다.

### Python `socket.getaddrinfo()`로 IPv4/IPv6 통합 해석

구식 `gethostbyname()` 대신 항상 `getaddrinfo()`를 사용하세요. IPv4/IPv6 듀얼 스택과 서비스 포트 변환을 표준적으로 처리합니다.

```python
import socket

def resolve_host(host: str, port: int = 443) -> list[tuple[str, str]]:
    results = []
    infos = socket.getaddrinfo(
        host, port, family=socket.AF_UNSPEC, type=socket.SOCK_STREAM
    )
    for family, _socktype, _proto, _canonname, sockaddr in infos:
        ver = "IPv6" if family == socket.AF_INET6 else "IPv4"
        results.append((ver, sockaddr[0]))
    return results

if __name__ == "__main__":
    for ver, ip in resolve_host("example.com", 443):
        print(f"{ver}: {ip}")
```

실행 결과 예시:

```text
IPv4: 93.184.216.34
IPv6: 2606:2800:220:1:248:1893:25c8:1946
```

> [!WARNING]
> **애플리케이션 레벨 DNS 캐싱 함정**
> - **JVM(Java)**: 보안 설정(`networkaddress.cache.ttl`)에 따라 과거 버전이나 SecurityManager 활성 환경에서 DNS 결과를 영구 캐시해, 클라우드 로드밸런서(ELB/ALB) IP가 바뀌면 장애가 날 수 있습니다.
> - **Nginx**: `proxy_pass http://upstream.example.com;`처럼 변수 없이 도메인을 쓰면 기동 시 1회만 해석합니다. 동적 재해석이 필요하면 `resolver` 지시어와 변수를 함께 사용하세요.

---

## 10.7 DNS 보안 기초

1. **캐시 포이즈닝(Cache Poisoning)**: 공격자가 리졸버의 반복 질의 응답을 위조해 가짜 IP를 캐시에 심는 공격입니다. 현대 리졸버는 **소스 포트 무작위화**와 16비트 Transaction ID 조합으로 방어하며, 근본적으로는 **DNSSEC**(공개키 기반 전자서명으로 응답의 무결성 검증)을 사용합니다.
2. **이메일 도메인 보안(`TXT` 레코드)**:
   - **SPF**: 해당 도메인 이름으로 메일을 보낼 수 있는 발신 서버 IP 허용 목록
   - **DKIM**: 발신 서버가 메일 헤더/본문에 붙인 전자서명의 공개키
   - **DMARC**: SPF/DKIM 검증 실패 시 수신 서버의 처리 정책(`none`/`quarantine`/`reject`) 및 리포트 주소

---

## 요약

- DNS는 루트(`.`) → TLD → 권한 네임서버로 이어지는 계층형 분산 데이터베이스이며, 리졸버가 반복 질의로 답을 찾아 캐시합니다.
- 일반 질의는 UDP 53을 쓰지만, 응답이 커서 `TC` 플래그가 켜지거나 영역 전송 시 **TCP 53**을 사용하므로 방화벽에서 UDP/TCP 53을 모두 고려해야 합니다.
- `CNAME`은 다른 레코드와 공존할 수 없어 Zone Apex(`example.com`)에 둘 수 없으며, `ALIAS`/`ANAME` 같은 벤더 확장 기능을 사용합니다.
- `dig +trace`, `dig +short`, `dig @<server>`, `dig +tcp`는 DNS 트러블슈팅의 핵심 도구입니다.
- 실무에서는 무중단 이전을 위한 TTL 사전 단축, Negative Caching, Kubernetes `ndots:5` 오버헤드, JVM/Nginx의 고정 DNS 캐싱을 주의해야 합니다.

---

## 연습문제

1. `dig +trace`를 사용해 자주 방문하는 도메인을 조회하고, 루트 → TLD → 권한 네임서버로 위임(Referral)되는 각 단계의 `NS` 레코드를 정리해 보세요.
2. 같은 도메인을 `dig @8.8.8.8 <도메인> A`로 10초 간격으로 두 번 조회하고, `ANSWER SECTION`의 TTL 값이 실제로 감소하는지 확인하세요.
3. 회사 도메인 `example.com`의 웹 서버를 구 IP(`198.51.100.10`)에서 신 IP(`203.0.113.20`)로 무중단 이전하려고 합니다. 현재 TTL이 `86400`(24시간)일 때 시간대별 작업 계획을 작성해 보세요.
4. Kubernetes 환경에서 `api.external.com`을 호출할 때 `ndots:5` 때문에 발생하는 불필요한 질의를 줄이는 두 가지 방법을 비교하고, 각각의 장단점을 설명해 보세요.

---

[◀ 이전: 9장. I/O 멀티플렉싱: select, poll, epoll, kqueue](ch09-IO멀티플렉싱_select_poll_epoll_kqueue.md) | [📖 목차](00-목차.md) | [다음: 11장. HTTP/1.1 프로토콜 심화 ▶](ch11-HTTP11프로토콜심화.md)
