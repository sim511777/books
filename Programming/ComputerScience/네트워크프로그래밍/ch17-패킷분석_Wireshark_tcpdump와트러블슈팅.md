# 17장. 패킷 분석: Wireshark, tcpdump와 트러블슈팅

[◀ 이전: 16장. 프록시, 로드밸런서와 네트워크 보안](ch16-프록시_로드밸런서와네트워크보안.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 비동기 HTTP 프록시와 채팅 서버 프로젝트 ▶](ch18-실전비동기HTTP프록시와채팅서버프로젝트.md)

---

로그와 메트릭이 "무엇이 이상한가"를 알려준다면, 패킷 캡처는 "실제로 와이어(wire) 위에서 무슨 일이 일어났는가"를 거짓 없이 보여줍니다. TLS 핸드셰이크 실패, 간헐적 지연(Tail Latency), 설명할 수 없는 `RST`, MTU 블랙홀 같은 문제는 애플리케이션 로그만으로는 끝내 원인을 찾지 못하는 경우가 많습니다. 이 장에서는 리눅스 서버 환경의 `tcpdump`, 심층 GUI 분석 도구인 Wireshark, HTTPS 트래픽 복호화 방법(`SSLKEYLOGFILE`), 그리고 `ss`/`curl`/`mtr`/`dig`와 결합한 실전 트러블슈팅 워크플로를 익힙니다.

---

## 17.1 패킷 캡처의 원리와 도구 선택

패킷 캡처 도구는 OS 커널의 패킷 소켓(리눅스의 `AF_PACKET`, BSD/macOS의 BPF)을 통해 NIC가 송수신하는 프레임을 복사해 옵니다. 이때 캡처 필터는 커널 내부의 BPF(Berkeley Packet Filter) VM에서 실행되므로, **불필요한 패킷을 커널 단계에서 미리 걸러내는 것**이 서버 부하를 줄이는 핵심입니다.

| 도구 | 실행 환경 | 강점 | 주 용도 |
| --- | --- | --- | --- |
| **`tcpdump`** | Linux/macOS CLI | 초경량, SSH 원격 서버 즉시 실행, 스크립트화 용이 | 장애 현장 실시간 캡처, `.pcap` 파일 저장 |
| **`tshark`** | CLI (Wireshark 엔진) | Wireshark의 수천 개 디섹터와 디스플레이 필터를 CLI에서 사용 | 대용량 pcap 자동 분석, 통계 추출, 파이프라인 연동 |
| **`Wireshark`** | GUI | TCP 스트림 추적, 시퀀스/윈도우 그래프, 전문가 정보(Expert Info) | 복합 프로토콜(TLS, HTTP/2, gRPC) 심층 분석 |

```mermaid
flowchart LR
    NIC["NIC / 커널 네트워크 스택"] --> BPF["BPF 캡처 필터 (tcpdump -f)"]
    BPF --> PCAP["capture.pcap 저장"]
    PCAP --> WS["Wireshark / tshark 디스플레이 필터"]
    WS --> Diag["원인 진단 (RST, 재전송, TLS 오류, 지연)"]
```

---

## 17.2 `tcpdump` 실전 명령어와 BPF 필터

### 필수 옵션 정리

| 옵션 | 의미 | 실무 팁 |
| --- | --- | --- |
| `-i eth0` / `-i any` | 캡처할 인터페이스 지정 | `any`는 모든 인터페이스를 잡되 L2 헤더가 Linux Cooked Capture로 저장됨 |
| `-nn` | 호스트 이름과 포트 이름 역해석 비활성화 | DNS 지연 방지 및 출력 속도 대폭 향상 (항상 사용 권장) |
| `-s 0` | 패킷 전체 스냅샷 캡처 | 구버전 호환용으로 전체 페이로드 누락 방지 |
| `-w out.pcap` | 바이너리 `.pcap` 파일로 저장 | 운영 서버에서는 화면 출력 대신 파일로 저장 후 로컬 Wireshark로 분석 |
| `-r out.pcap` | 저장된 `.pcap` 파일 읽기 | 파이프라인 분석이나 필터 재적용 시 사용 |
| `-C 100 -W 5` | 100MB 단위로 최대 5개 파일 로테이션 | 장시간 캡처 시 디스크 고갈 방지 |
| `-tttt` | 사람이 읽기 쉬운 날짜+마이크로초 타임스탬프 | 애플리케이션 로그 시각과 대조할 때 필수 |
| `-X` / `-A` | 페이로드를 Hex+ASCII / ASCII로 출력 | 평문 HTTP, Redis, SMTP 디버깅 시 유용 |

### 자주 쓰는 `tcpdump` 명령 패턴

```bash
# 1) 특정 호스트와 443 포트의 트래픽을 pcap 파일로 저장 (로테이션 포함)
sudo tcpdump -i eth0 -nn -s 0 -C 100 -W 5 -w /tmp/api_443.pcap \
  'host 203.0.113.10 and tcp port 443'

# 2) TCP SYN, FIN, RST 패킷만 실시간 확인 (연결 생명주기 추적)
sudo tcpdump -i any -nn -tttt 'tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0 and port 8080'

# 3) HTTP 평문 요청 메서드(GET/POST 등)가 포함된 패킷만 보기
sudo tcpdump -i eth0 -nn -A -s 0 \
  'tcp port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'

# 4) DNS 쿼리/응답 확인
sudo tcpdump -i any -nn -tttt 'udp port 53'

# 5) 저장된 pcap에서 특정 IP 간 RST 패킷만 추려보기
tcpdump -r /tmp/api_443.pcap -nn -tttt 'tcp[tcpflags] & tcp-rst != 0'
```

출력 예시(연결 수립과 즉시 RST 종료):

```text
2026-12-25 14:22:01.104213 IP 10.0.1.15.54322 > 10.0.2.20.8080: Flags [S], seq 312948102, win 64240, options [mss 1460,sackOK,TS val 981234 ecr 0,nop,wscale 7], length 0
2026-12-25 14:22:01.104590 IP 10.0.2.20.8080 > 10.0.1.15.54322: Flags [S.], seq 884120031, ack 312948103, win 65160, options [mss 1460,sackOK,TS val 441298 ecr 981234,nop,wscale 7], length 0
2026-12-25 14:22:01.104612 IP 10.0.1.15.54322 > 10.0.2.20.8080: Flags [.], ack 1, win 502, options [nop,nop,TS val 981235 ecr 441298], length 0
2026-12-25 14:22:01.154911 IP 10.0.2.20.8080 > 10.0.1.15.54322: Flags [R.], seq 1, ack 1, win 0, length 0
```

위 로그에서 `win 502`에 `wscale 7`(×128)을 곱하면 실제 수신 윈도우 크기는 `502 * 128 = 64,256` 바이트입니다. 그리고 3-way handshake 완료 약 50ms 뒤 서버(`10.0.2.20.8080`)가 `Flags [R.]`로 연결을 강제 종료했습니다. 이는 애플리케이션 예외, Keep-Alive 유휴 타임아웃, 또는 미들박스/방화벽 개입을 의심해야 하는 전형적 신호입니다.

> [!CAUTION]
> 운영 서버에서 캡처 필터 없이 `-i any`로 화면에 출력하면 대량 트래픽이 그대로 SSH 세션으로 흘러들어 스스로 패킷 폭풍(Self-DDoS)을 일으킬 수 있습니다. 원격 캡처 시에는 항상 BPF 필터로 `not port 22`를 포함하거나 최소한의 `host`/`port` 조건과 `-w` 파일 저장을 함께 사용하세요.

---

## 17.3 Wireshark 디스플레이 필터와 핵심 기능

Wireshark의 **캡처 필터(BPF)**는 수집 시점에 걸러내고, **디스플레이 필터**는 수집된 패킷을 프로토콜 구조 기반으로 정밀 검색합니다.

### 실무 핵심 디스플레이 필터 치트 시트

| 진단 목적 | Wireshark 디스플레이 필터 |
| --- | --- |
| 특정 IP와 포트 통신만 보기 | `ip.addr == 10.0.2.20 && tcp.port == 8080` |
| TCP 재전송 및 손실 분석 | `tcp.analysis.retransmission \|\| tcp.analysis.fast_retransmission` |
| 중복 ACK / Zero Window 확인 | `tcp.analysis.duplicate_ack \|\| tcp.analysis.zero_window` |
| 연결 강제 종료(RST) 추적 | `tcp.flags.reset == 1` |
| 특정 TCP 스트림만 보기 | `tcp.stream == 3` |
| HTTP 오류 응답(4xx/5xx) | `http.response.code >= 400` |
| HTTP 느린 응답(1초 이상) | `http.time > 1.0` |
| TLS 핸드셰이크 및 알림(Alert) | `tls.handshake \|\| tls.alert_message` |
| DNS 오류 응답(NXDOMAIN, SERVFAIL 등) | `dns.flags.rcode != 0` |
| ICMP 도달 불가 / 단편화 필요 | `icmp.type == 3` |

### 꼭 써야 할 Wireshark 분석 화면

1. **Follow → TCP/HTTP/TLS Stream**: 요청과 응답을 대화 형태로 재조립해 보여줍니다.
2. **Analyze → Expert Information**: 재전송, 순서 뒤바뀜(Out-of-Order), Zero Window, 잘못된 체크섬, TLS 경고를 심각도별로 자동 요약합니다.
3. **Statistics → TCP Stream Graphs → Time-Sequence (Stevens / tcptrace)**: 시간이 지남에 따라 시퀀스 번호가 어떻게 증가하는지, 어느 구간에서 재전송과 윈도우 정체(flat line)가 발생했는지 한눈에 확인합니다.
4. **Edit → Time Reference / View → Time Display Format**: `Seconds Since Previous Displayed Packet`으로 설정하면 어느 홉·어느 단계에서 수백 ms 지연이 발생했는지 즉시 드러납니다.

---

## 17.4 HTTPS(TLS) 트래픽 복호화: `SSLKEYLOGFILE`

TLS 1.3은 PFS(완전 순방향 비밀성)를 강제하므로 서버 개인키만으로는 캡처된 패킷을 복호화할 수 없습니다. 대신 **클라이언트나 테스트 도구가 세션 키를 기록한 키 로그 파일**을 Wireshark에 연결하면 합법적인 개발·디버깅 환경에서 HTTP/2·gRPC 페이로드까지 평문으로 볼 수 있습니다.

```bash
# 1) 환경 변수에 키 로그 파일 경로 지정
export SSLKEYLOGFILE="$HOME/sslkeys.log"

# 2) curl 또는 브라우저 실행 (OpenSSL/BoringSSL 기반 도구가 자동 기록)
curl -v --http2 https://api.example.com/healthz
```

Wireshark 설정:
`Preferences → Protocols → TLS → (Pre)-Master-Secret log filename`에 `$HOME/sslkeys.log` 경로를 지정합니다.

> [!IMPORTANT]
> `SSLKEYLOGFILE`은 해당 세션의 모든 암호화 통신을 복호화할 수 있는 민감 파일입니다. **로컬/스테이징 디버깅 목적으로만** 사용하고, 분석이 끝나면 즉시 삭제하세요.

---

## 17.5 `tshark`를 이용한 대용량 pcap 자동 분석

CLI 환경이나 CI 파이프라인에서 수 GB짜리 `.pcap` 파일을 빠르게 요약할 때 `tshark`가 매우 유용합니다.

```bash
# 1) 프로토콜 분포 통계
tshark -r /tmp/api_443.pcap -q -z io,phs

# 2) TCP 대화(Conversation)별 바이트 수와 패킷 수 확인
tshark -r /tmp/api_443.pcap -q -z conv,tcp

# 3) HTTP 응답 코드 분포
tshark -r /tmp/http.pcap -Y "http.response" -T fields -e http.response.code | sort | uniq -c | sort -nr

# 4) 재전송이 가장 많은 출발지/목적지 IP 집계
tshark -r /tmp/api_443.pcap -Y "tcp.analysis.retransmission" \
  -T fields -e ip.src -e ip.dst | sort | uniq -c | sort -nr | head -10

# 5) 0.5초 이상 걸린 DNS 쿼리 추출
tshark -r /tmp/dns.pcap -Y "dns.time > 0.5" \
  -T fields -e frame.time_relative -e dns.qry.name -e dns.time
```

---

## 17.6 네트워크 장애 계층별 트러블슈팅 워크플로

실무에서 장애가 발생하면 추측하지 말고 **아래 계층(L1~L7) 순서대로** 빠르게 소거합니다.

### 1단계: `curl`로 단계별 타이밍 분리

```bash
curl -o /dev/null -s -w \
"dns_lookup:    %{time_namelookup}s\n\
tcp_connect:   %{time_connect}s\n\
tls_handshake: %{time_appconnect}s\n\
ttfb(start):   %{time_starttransfer}s\n\
total:         %{time_total}s\n\
http_code:     %{http_code}\n\
remote_ip:     %{remote_ip}:%{remote_port}\n" \
https://api.example.com/v1/items
```

- `dns_lookup`이 느림 → `/etc/resolv.conf`, CoreDNS, `ndots:5`(Kubernetes) 문제 의심
- `tcp_connect`가 느림(1s, 3s, 7s 패턴) → SYN 패킷 손실(재전송 백오프), 방화벽 드롭
- `tls_handshake`가 느림 → OCSP Stapling 미설정, 과도한 인증서 체인, CPU 포화
- `ttfb`만 느림 → 백엔드 애플리케이션, DB 쿼리, 커넥션 풀 대기

### 2단계: 소켓 상태 확인 (`ss`)

```bash
# TCP 요약 통계 (ESTAB, TIME-WAIT, CLOSE-WAIT 등)
ss -s

# 특정 포트(8080)의 리슨 백로그(Recv-Q / Send-Q) 및 소켓 확인
ss -lntpi '( sport = :8080 )'

# CLOSE-WAIT이 많이 쌓인 프로세스 찾기 (애플리케이션이 socket.close()를 누락한 신호)
ss -ntp state close-wait | head -20
```

| 증상 | 주요 원인 | 확인 명령 |
| --- | --- | --- |
| **`SYN_SENT` 증가** | 방화벽 DROP, 목적지 라우팅 실패, 서버 다운 | `mtr`, `tcpdump 'tcp[tcpflags] & tcp-syn != 0'` |
| **`CLOSE_WAIT` 누적** | 애플리케이션이 응답/연결 종료 후 소켓 `close()` 누락 | `ss -ntp state close-wait` |
| **`TIME_WAIT` 대량 발생** | 짧은 비지속 연결 과다(Keep-Alive 미사용) | `ss -s`, Nginx `keepalive` 설정 점검 |
| **`Recv-Q`가 `Send-Q`에 근접** | 서버 `accept()` 처리 지연(스레드/이벤트 루프 블로킹) | `ss -lnt` |
| **패킷 전송 후 응답 멈춤** | MTU 블랙홀(ICMP `Fragmentation Needed` 차단) | `ping -M do -s 1472 <host>` |

### 3단계: 경로 및 DNS 검증

```bash
# 홉별 지연과 패킷 손실률을 동시에 추적
mtr -rwzbc 30 203.0.113.10

# DNS 응답 시간 및 권한 네임서버 경로 추적
dig +trace api.example.com
```

---

## 17.7 실전 케이스 스터디: 간헐적 40ms 지연(Nagle + Delayed ACK)

HTTP 응답 헤더와 바디를 두 번의 `send()`로 나누어 전송하는 서버에서, 특정 클라이언트만 매 요청마다 정확히 **40ms(리눅스)** 또는 **200ms(윈도우)**씩 느려지는 현상이 발생할 수 있습니다.

- **Wireshark 징후**: 서버가 헤더 패킷(예: 120바이트)을 보낸 뒤 ACK를 받지 못한 상태에서 **40ms 정지** 후 바디 패킷이 전송됩니다.
- **원인**: 송신측의 **Nagle 알고리즘**은 이전 작은 패킷의 ACK가 오기 전까지 추가 데이터 전송을 보류하고, 수신측의 **Delayed ACK**는 40ms를 기다렸다가 ACK를 보냅니다.
- **해결**: 소켓 옵션 `TCP_NODELAY`를 활성화해 Nagle 알고리즘을 끄거나, 애플리케이션에서 헤더와 바디를 한 버퍼에 모아 한 번에 `send()`/`writev()`로 전송합니다.

---

## 요약

1. `tcpdump`는 커널 BPF 필터를 통해 운영 서버에서 저부하로 패킷을 수집하고 `.pcap`으로 저장하는 핵심 도구입니다.
2. Wireshark 디스플레이 필터(`tcp.analysis.retransmission`, `tcp.analysis.zero_window`, `tcp.flags.reset == 1`, `tls.alert_message`)와 Time-Sequence 그래프는 지연·손실·종료 원인을 명확하게 보여줍니다.
3. TLS 1.3 트래픽은 개발·테스트 환경에서 `SSLKEYLOGFILE`을 이용해 복호화 분석할 수 있으며, 분석 후 반드시 삭제해야 합니다.
4. 장애 트러블슈팅은 `curl` 단계별 타이밍 → `ss` 소켓 상태 → `mtr`/`dig` → `tcpdump`/Wireshark 순서로 좁혀가는 것이 가장 빠릅니다.

---

## 연습문제

1. 서버 `10.0.1.20`의 포트 `8443`과 통신하는 패킷 중 TCP `SYN`, `RST`, `FIN` 플래그가 설정된 패킷만 최대 50MB × 3개 파일로 로테이션 저장하는 `tcpdump` 명령을 작성하세요(호스트/포트 역해석 비활성화 포함).
2. `curl` 타이밍 측정 결과 `dns_lookup=0.004s`, `tcp_connect=0.012s`, `tls_handshake=0.031s`, `ttfb=2.450s`, `total=2.455s`가 나왔습니다. 어느 계층을 우선 조사해야 하며, `tcpdump`로 무엇을 추가로 확인할 수 있는지 설명하세요.
3. 리눅스 서버에서 `ss -s` 확인 결과 특정 백엔드 프로세스 포트에 `CLOSE_WAIT` 소켓이 5,000개 이상 누적되어 있습니다. `TIME_WAIT`과의 근본적 차이를 설명하고, 원인 코드와 수정 방향을 제시하세요.
4. Kubernetes 환경에서 내부 서비스 호출 시 `dns_lookup`이 정확히 5초 지연되는 경우가 종종 발생합니다. Wireshark에서 어떤 필터로 이를 확인할 수 있는지 설명하세요.

---

[◀ 이전: 16장. 프록시, 로드밸런서와 네트워크 보안](ch16-프록시_로드밸런서와네트워크보안.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 비동기 HTTP 프록시와 채팅 서버 프로젝트 ▶](ch18-실전비동기HTTP프록시와채팅서버프로젝트.md)
