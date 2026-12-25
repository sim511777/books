# 부록. 실무 치트 시트 & 트러블슈팅 가이드

[◀ 이전: 18장. 실전 비동기 HTTP 프록시와 채팅 서버 프로젝트](ch18-실전비동기HTTP프록시와채팅서버프로젝트.md) | [📖 목차](00-목차.md)

---

실무에서 네트워크 프로그래밍과 장애 분석을 수행할 때 빠르게 꺼내 볼 수 있는 **Well-Known 포트 표**, **HTTP 상태 코드 치트 시트**, **계층별 트러블슈팅 체크리스트**, **핵심 CLI/Wireshark 요약**, 그리고 **추천 학습 자료**를 모았습니다.

---

## A. 주요 Well-Known 및 등록 포트 표

| 포트 | 프로토콜 | 서비스 / 용도 | 비고 |
| --- | --- | --- | --- |
| `20` / `21` | TCP | FTP (데이터 / 제어) | 평문, SFTP(22)로 대체 권장 |
| `22` | TCP | SSH / SFTP / SCP | 원격 접속 및 파일 전송 |
| `25` | TCP | SMTP | 메일 서버 간 전송(릴레이) |
| `53` | UDP / TCP | DNS | 일반 질의 UDP, 대용량 응답·존 전송 TCP |
| `67` / `68` | UDP | DHCP (서버 / 클라이언트) | IP 자동 할당 |
| `80` | TCP | HTTP | 평문 웹 트래픽 |
| `123` | UDP | NTP | 시각 동기화 |
| `161` / `162` | UDP | SNMP / Trap | 네트워크 장비 모니터링 |
| `389` / `636` | TCP | LDAP / LDAPS | 디렉터리 서비스 |
| `443` | TCP / UDP | HTTPS (HTTP/1.1, H2 / H3 QUIC) | TLS 암호화 웹·gRPC 트래픽 |
| `465` / `587` | TCP | SMTPS / SMTP Submission | 클라이언트 메일 제출 |
| `993` | TCP | IMAPS | 암호화 메일 수신 |
| `1433` | TCP | Microsoft SQL Server | 데이터베이스 |
| `3306` | TCP | MySQL / MariaDB | 데이터베이스 |
| `3389` | TCP / UDP | RDP | 원격 데스크톱 |
| `5432` | TCP | PostgreSQL | 데이터베이스 |
| `5672` | TCP | AMQP (RabbitMQ) | 메시지 브로커 |
| `6379` | TCP | Redis | 인메모리 데이터 저장소 |
| `6443` | TCP | Kubernetes API Server | 클러스터 제어 플레인 |
| `9092` | TCP | Apache Kafka | 이벤트 스트리밍 브로커 |
| `27017` | TCP | MongoDB | 문서형 데이터베이스 |

---

## B. HTTP 상태 코드 치트 시트

| 범위 | 코드 | 이름 | 핵심 의미 및 실무 체크 포인트 |
| --- | --- | --- | --- |
| **1xx** | `100` | Continue | 대용량 `Expect: 100-continue` 요청 승인 |
| | `101` | Switching Protocols | WebSocket 업그레이드 전환 완료 |
| **2xx** | `200` | OK | 요청 성공 |
| | `201` | Created | 리소스 생성 성공 (`Location` 헤더 권장) |
| | `204` | No Content | 성공했으나 응답 바디 없음 (`DELETE` 등) |
| | `206` | Partial Content | `Range` 헤더 기반 부분 응답(스트리밍/이어받기) |
| **3xx** | `301` | Moved Permanently | 영구 이동 (브라우저 강력 캐싱 주의) |
| | `302` | Found | 임시 이동 (과거 관례로 POST→GET 변환 가능) |
| | `304` | Not Modified | 조건부 요청(`ETag`/`If-Modified-Since`) 캐시 유효 |
| | `307` / `308` | Temporary / Permanent Redirect | **HTTP 메서드와 바디를 보존**하는 리다이렉트 |
| **4xx** | `400` | Bad Request | 문법·파싱·유효성 오류 |
| | `401` | Unauthorized | 인증 필요(토큰 누락/만료) |
| | `403` | Forbidden | 인증되었으나 권한 없음 |
| | `404` | Not Found | 리소스 없음 |
| | `405` | Method Not Allowed | 허용되지 않는 HTTP 메서드 (`Allow` 헤더 확인) |
| | `408` | Request Timeout | 클라이언트가 요청을 시간 내에 끝내지 못함 |
| | `409` | Conflict | 리소스 상태 충돌(중복 키, 낙관적 락 실패) |
| | `413` | Content Too Large | 요청 바디 크기 초과 (Nginx `client_max_body_size`) |
| | `429` | Too Many Requests | 속도 제한 초과 (`Retry-After` 헤더 확인) |
| **5xx** | `500` | Internal Server Error | 서버 내부 미처리 예외 |
| | `502` | Bad Gateway | 프록시가 백엔드에서 유효하지 않은 응답/연결 실패 수신 |
| | `503` | Service Unavailable | 서버 과부하, 점검, 또는 가용 백엔드 없음 |
| | `504` | Gateway Timeout | 프록시가 백엔드 응답을 기다리다 타임아웃 |

---

## C. 네트워크 장애 트러블슈팅 체크리스트

장애 조사 시 아래 순서로 점검하면 불필요한 추측을 줄이고 원인을 빠르게 격리할 수 있습니다.

- [ ] **1. 이름 해석 (DNS)**
  - `dig +short api.example.com` 및 `dig +trace api.example.com`으로 IP 해석 및 응답 지연 확인
  - 컨테이너/Kubernetes 환경에서 `ndots` 설정과 CoreDNS 부하 확인
- [ ] **2. 도달성 및 경로 (L3)**
  - `ip route get <target_ip>`로 실제 나갈 인터페이스와 게이트웨이 확인
  - `mtr -rwzbc 30 <target_ip>`로 어느 홉에서 손실·지연이 시작되는지 파악
  - MTU 이슈 의심 시 `ping -M do -s 1472 <target_ip>` 테스트
- [ ] **3. 연결 및 포트 (L4)**
  - 대상 서버에서 `ss -lntp`로 리슨 주소(`127.0.0.1` vs `0.0.0.0`)와 포트 확인
  - `ss -s`로 `SYN_SENT`, `CLOSE_WAIT`, `TIME_WAIT` 급증 여부 확인
  - 방화벽(`iptables`/`nftables`, AWS Security Group, NACL) 인바운드·아웃바운드 규칙 확인
- [ ] **4. 암호화 (TLS)**
  - `openssl s_client -connect api.example.com:443 -servername api.example.com`으로 SNI, 인증서 만료일, 체인 누락, 지원 프로토콜 확인
- [ ] **5. 응용 계층 (HTTP/프록시)**
  - `curl -v` 및 타이밍 포맷(`time_namelookup`, `time_connect`, `time_appconnect`, `time_starttransfer`)으로 병목 구간 분리
  - 프록시 ↔ 백엔드 간 타임아웃 계층 일치 여부 및 `keepalive` + `Connection: ""` 설정 점검
- [ ] **6. 패킷 증거 확보 (최종 판결)**
  - `tcpdump -i any -nn -s 0 -w /tmp/capture.pcap 'host <ip> and port <port>'`로 캡처
  - Wireshark에서 `tcp.flags.reset == 1`, `tcp.analysis.retransmission`, `tcp.analysis.zero_window`, `tls.alert_message` 확인

---

## D. 자주 쓰는 리눅스 커널 네트워크 파라미터 참고

| 파라미터 (`sysctl`) | 설명 | 실무 체크 포인트 |
| --- | --- | --- |
| `net.core.somaxconn` | `listen()` 백로그 상한 | 고동시성 서버에서는 기본값보다 상향(예: 4096+) |
| `net.ipv4.tcp_max_syn_backlog` | Half-open(`SYN_RECV`) 큐 크기 | SYN 폭증 시 병목 완화 |
| `net.ipv4.tcp_syncookies` | SYN Flood 시 쿠키 기반 대응 | 일반적으로 `1` 유지 |
| `net.ipv4.ip_local_port_range` | 아웃바운드 임시 포트 범위 | 프록시/부하 테스트 클라이언트에서 부족 시 확장 |
| `net.ipv4.tcp_fin_timeout` | `FIN_WAIT_2` 유지 시간 | 기본 60초; 과도한 단축 전 영향 검증 |
| `net.ipv4.tcp_keepalive_time` | 유휴 TCP Keepalive 최초 탐지 시간 | NAT/LB 유휴 끊김 방지에 활용 |

---

## E. 핵심 RFC 및 추천 학습 자료

- **핵심 RFC 표준**
  - RFC 791 (IPv4) / RFC 8200 (IPv6)
  - RFC 9293 (TCP 명세 통합 개정판)
  - RFC 8446 (TLS 1.3)
  - RFC 9110 / RFC 9112 (HTTP Semantics / HTTP/1.1)
  - RFC 9113 (HTTP/2) / RFC 9000 & RFC 9114 (QUIC / HTTP/3)
  - RFC 6455 (The WebSocket Protocol)
  - RFC 7239 (Forwarded HTTP Extension)
- **도서 및 공식 문서**
  - *TCP/IP Illustrated, Volume 1* — W. Richard Stevens (프로토콜 동작의 고전 바이블)
  - *High Performance Browser Networking* — Ilya Grigorik (웹·HTTP/2·TLS·WebSocket 성능)
  - *Systems Performance* — Brendan Gregg (리눅스 커널·네트워크 스택 관측성)
  - Wireshark 공식 문서: <https://www.wireshark.org/docs/>
  - Envoy Proxy / Nginx 공식 문서

---

[◀ 이전: 18장. 실전 비동기 HTTP 프록시와 채팅 서버 프로젝트](ch18-실전비동기HTTP프록시와채팅서버프로젝트.md) | [📖 목차](00-목차.md)
