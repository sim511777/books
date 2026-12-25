# 13장. HTTP/2와 HTTP/3(QUIC)

[◀ 이전: 12장. TLS 암호화와 인증서, HTTPS](ch12-TLS_암호화와인증서_HTTPS.md) | [📖 목차](00-목차.md) | [다음: 14장. WebSocket과 SSE 장기 연결 ▶](ch14-WebSocket과SSE_장기연결.md)

HTTP/1.1은 사람이 읽기 쉬운 텍스트 기반 프로토콜이라는 장점이 있었지만, 현대 웹 페이지가 수십~수백 개의 JS·CSS·이미지·API 리소스를 동시에 불러오는 환경에서는 **헤드 오브 라인 블로킹(Head-of-Line Blocking, HOL Blocking)**, 중복된 헤더 전송, 다중 TCP 연결 유지 비용 때문에 성능 한계에 부딪혔다. 이 장에서는 이를 해결하기 위해 등장한 **HTTP/2의 바이너리 프레이밍·멀티플렉싱·HPACK**, 그리고 TCP 자체의 한계까지 넘어선 **HTTP/3과 QUIC(UDP 기반)**의 내부 동작을 비교하고 실습한다.

---

## 13.1 HTTP/1.1에서 HTTP/2, HTTP/3으로의 진화

| 구분 | HTTP/1.1 (RFC 9112) | HTTP/2 (RFC 9113) | HTTP/3 (RFC 9114) |
|---|---|---|---|
| 전송 계층 | TCP | TCP | **QUIC (UDP 기반)** |
| 암호화 | 선택(평문 가능) | 사실상 TLS 1.2+ 필수(`h2`) | **TLS 1.3 내장 필수** |
| 메시지 형식 | 텍스트(줄바꿈 구분) | **바이너리 프레임** | **바이너리 프레임** |
| 동시 요청 처리 | 파이프라이닝(실무 미사용) / 다중 TCP 연결 | **단일 TCP 위 스트림 멀티플렉싱** | **단일 QUIC 위 독립 스트림 멀티플렉싱** |
| 헤더 압축 | 없음(매 요청 반복 전송) | **HPACK** | **QPACK** |
| HTTP 계층 HOL 블로킹 | 있음 | **해결됨** | **해결됨** |
| 전송 계층 HOL 블로킹 | 있음 | **여전히 있음 (TCP 패킷 손실 시)** | **해결됨 (스트림별 독립 전달)** |
| 연결 핸드셰이크(신규) | TCP(1) + TLS(1~2) = 2~3 RTT | TCP(1) + TLS(1~2) = 2~3 RTT | **QUIC+TLS 1.3 = 1 RTT** (재연결 0-RTT) |
| 연결 마이그레이션 | 불가(IP/Port 변경 시 끊김) | 불가 | **지원 (Connection ID 기반)** |

> [!NOTE]
> HTTP의 **시맨틱(Semantics)**—메서드(`GET`, `POST`), 상태 코드(`200`, `404`), 헤더 의미, URL 구조—은 HTTP/1.1, HTTP/2, HTTP/3 모두 **RFC 9110**으로 동일하게 공유한다. 달라지는 것은 메시지가 네트워크 위에서 **어떻게 프레이밍·압축·전송되는가**이다.

---

## 13.2 HTTP/2의 핵심 메커니즘

### 바이너리 프레이밍(Binary Framing)

HTTP/2는 하나의 TCP 연결 안에서 메시지를 **프레임(Frame)**이라는 작은 바이너리 조각으로 나눈다. 모든 프레임은 고정 **9바이트 헤더**로 시작한다.

```text
+-----------------------------------------------+
|                 Length (24)                   |  페이로드 길이(기본 최대 16KB)
+---------------+---------------+---------------+
|   Type (8)    |   Flags (8)   |
+-+-------------+---------------+-------------------------------+
|R|                 Stream Identifier (31)                      |
+=+=============================================================+
|                   Frame Payload (0...)                        |
+---------------------------------------------------------------+
```

주요 프레임 타입은 다음과 같다.

| 프레임 타입 | 역할 |
|---|---|
| `HEADERS` | 요청/응답 헤더 전송(HPACK으로 압축된 블록 포함) |
| `DATA` | 요청/응답 본문 데이터 전송 |
| `SETTINGS` | 최대 동시 스트림 수, 초기 윈도 크기, 헤더 테이블 크기 협상 |
| `WINDOW_UPDATE` | 스트림 단위 또는 연결 단위 흐름 제어 윈도 증가 |
| `PING` | 왕복 지연 시간(RTT) 측정 및 유휴 연결 생존 확인 |
| `RST_STREAM` | 전체 TCP 연결을 끊지 않고 특정 스트림 하나만 즉시 취소 |
| `GOAWAY` | 정상 종료 시 새로 수락하지 않을 스트림 범위를 알리고 안전하게 드레인 |

### 스트림(Stream)과 멀티플렉싱

**스트림**은 단일 TCP 연결 안에서 양방향으로 흐르는 독립적인 논리 채널이다. 클라이언트가 여는 스트림은 **홀수 ID(1, 3, 5, ...)**를 사용하고, 서버가 여는 스트림은 짝수 ID를 사용한다.

```text
TCP 연결 (단일)
  ├─ Stream 1: HEADERS(GET /index.html) ────────────────────►
  ├─ Stream 3: HEADERS(GET /app.js) ────────────────────────►
  ├─ Stream 5: HEADERS(GET /style.css) ─────────────────────►
  ◄──────────────── DATA(stream=5, style.css) ───────────────
  ◄──────────────── DATA(stream=3, app.js 조각1) ────────────
  ◄──────────────── DATA(stream=1, index.html) ──────────────
  ◄──────────────── DATA(stream=3, app.js 조각2) ────────────
```

서로 다른 스트림의 프레임이 섞여서(interleaved) 전송되므로, 하나의 느린 API 응답이 다른 빠른 정적 파일 응답을 가로막지 않는다.

### HPACK 헤더 압축

HTTP/1.1에서는 요청마다 `User-Agent`, `Accept`, `Cookie` 같은 긴 헤더가 반복 전송된다. HTTP/2의 **HPACK(RFC 7541)**은 다음 세 가지 기법으로 헤더 크기를 70~90% 가까이 줄인다.

1. **정적 테이블(Static Table)**: `:method: GET`, `:scheme: https`, `:status: 200` 등 자주 쓰이는 61개 헤더-값 쌍을 미리 번호로 매겨 두고 1바이트 인덱스로 전송한다.
2. **동적 테이블(Dynamic Table)**: 연결별로 최근에 오간 커스텀 헤더(예: `authorization`, `x-trace-id`)를 FIFO 테이블에 저장하고, 다음 요청부터는 인덱스 번호만 보낸다.
3. **허프만 코딩(Huffman Coding)**: 테이블에 없는 문자열도 정적 허프만 트리로 압축한다.

> [!NOTE]
> HTTP/2에서는 `Host` 대신 **가상 헤더(Pseudo-header)**인 `:method`, `:scheme`, `:authority`, `:path`, `:status`를 사용한다. 가상 헤더는 반드시 일반 헤더보다 먼저 위치해야 하며, 모든 헤더 이름은 **소문자**여야 한다.

### 흐름 제어와 HTTP/2의 한계

HTTP/2는 TCP 흐름 제어 위에 **연결 수준 + 스트림 수준 흐름 제어**를 추가로 둔다. 서버가 `WINDOW_UPDATE`로 수신 버퍼 여유분을 알려주므로, 한 대용량 파일 다운로드 스트림이 연결 전체 버퍼를 독점해 다른 스트림을 굶기는 일을 막는다.

그럼에도 HTTP/2에는 근본적인 약점이 하나 남는다. **패킷 손실이 발생하면 TCP 계층에서 HOL 블로킹이 일어난다.**

```text
서버 전송: [Stream 1 패킷 A] [Stream 3 패킷 B] [Stream 5 패킷 C]
네트워크:  [  손실(Lost)!  ] [  정상 도착   ] [  정상 도착   ]
TCP 수신:  패킷 A 재전송이 올 때까지 커널이 B와 C를 애플리케이션(HTTP/2)에 넘기지 못함!
```

패킷 손실률이 1~2%만 넘어도(예: 불안정한 모바일 LTE/5G, 지하철 환경), 단일 TCP 연결을 쓰는 HTTP/2가 오히려 여러 TCP 연결을 쓰는 HTTP/1.1보다 느려지는 역전 현상이 발생할 수 있다.

---

## 13.3 HTTP/3와 QUIC의 아키텍처

**QUIC(RFC 9000)**은 Google의 실험 프로토콜에서 출발해 IETF 표준이 된 **UDP 기반 다중 스트림 보안 전송 프로토콜**이다. HTTP/3(RFC 9114)는 HTTP/2의 장점을 유지한 채 전송 계층을 TCP+TLS에서 QUIC으로 통째로 교체했다.

```text
  HTTP/1.1          HTTP/2           HTTP/3
+----------+      +----------+     +----------+
| HTTP/1.1 |      |  HTTP/2  |     |  HTTP/3  |
+----------+      +----------+     +----------+
| (TLS)    |      | TLS 1.2+ |     |   QUIC   | (TLS 1.3 통합, 스트림별
+----------+      +----------+     |          |  독립 재전송, 혼잡 제어)
|   TCP    |      |   TCP    |     +----------+
+----------+      +----------+     |   UDP    |
|    IP    |      |    IP    |     +----------+
+----------+      +----------+     |    IP    |
                                   +----------+
```

### QUIC이 해결한 4가지 핵심 문제

1. **전송 계층 HOL 블로킹 제거**: Stream 1의 UDP 패킷이 손실되더라도, QUIC은 Stream 3과 Stream 5의 데이터를 즉시 상위 HTTP/3 계층에 전달한다. 재전송과 순서 재조립이 **스트림 단위로 독립** 수행된다.
2. **1-RTT 통합 핸드셰이크 및 0-RTT**: QUIC은 전송 연결 수립과 TLS 1.3 핸드셰이크를 한 번에 묶어 **신규 연결도 1-RTT**, 이전 연결 세션 재개 시 **0-RTT**로 데이터를 전송한다.
3. **연결 마이그레이션(Connection Migration)**: TCP는 `(출발지 IP, 출발지 포트, 목적지 IP, 목적지 포트)` 4-튜플로 연결을 식별한다. 스마트폰이 Wi-Fi에서 5G로 전환되면 IP가 바뀌어 연결이 끊긴다. 반면 QUIC은 64비트 이상의 **Connection ID(CID)**로 연결을 식별하므로, IP나 포트가 바뀌어도 진행 중인 다운로드나 화상 통화가 끊기지 않는다.
4. **패킷 헤더 암호화와 OSSification 방지**: QUIC은 패킷 번호와 제어 프레임 대부분을 암호화해, 중간 네트워크 장비(방화벽·미들박스)가 프로토콜 진화를 가로막는 현상을 줄인다.

### QPACK: 순서가 바뀌어도 안전한 헤더 압축

HTTP/2의 HPACK은 TCP가 프레임 순서를 완벽히 보장한다는 가정 위에 설계되었다. HTTP/3에서는 서로 다른 스트림이 독립적으로 도착할 수 있으므로, 동적 테이블을 갱신하는 제어 프레임이 늦게 도착하면 디코딩이 막힐 수 있다. **QPACK(RFC 9204)**은 별도의 단방향 인코더/디코더 스트림을 두어 동적 테이블 참조와 일반 헤더 스트림의 결합도를 낮추고 HOL 블로킹을 피한다.

### 서버가 HTTP/3 지원을 알리는 방법: `Alt-Svc`

브라우저는 보통 처음에 HTTPS(TCP 443)로 접속한다. 서버는 응답 헤더에 `Alt-Svc`를 담아 UDP 443에서 HTTP/3(`h3`)가 열려 있음을 알린다.

```http
HTTP/2 200 OK
content-type: text/html; charset=utf-8
alt-svc: h3=":443"; ma=86400
```

이 응답을 받은 브라우저는 다음 요청부터 QUIC(UDP 443)과 TCP(443)를 경주시키거나(Happy Eyeballs), `ma`(max-age, 초) 동안 UDP 443의 HTTP/3 연결을 우선 사용한다.

> [!WARNING]
> 사내 방화벽이나 일부 클라우드 보안 그룹에서 **아웃바운드/인바운드 UDP 443**을 차단하면 HTTP/3 연결이 실패한다. 실무에서는 반드시 **UDP 443을 개방**하되, 차단된 환경의 사용자를 위해 HTTP/2·HTTP/1.1 **폴백(Fallback)**을 항상 유지해야 한다.

---

## 13.4 CLI와 Python으로 HTTP/2 멀티플렉싱 실습

### `curl`로 HTTP/2 및 HTTP/3 확인

```bash
# HTTP/2 지원 여부 및 프레임 버전 확인
curl -I --http2 https://www.cloudflare.com

# HTTP/3 지원 여부 확인 (curl이 http3 지원 빌드인 경우)
curl -I --http3-only https://cloudflare-quic.com
```

예상 출력(HTTP/2):

```text
HTTP/2 200
date: Sat, 26 Dec 2026 00:00:00 GMT
content-type: text/html; charset=UTF-8
alt-svc: h3=":443"; ma=86400
```

### Python `httpx`로 HTTP/2 단일 연결 멀티플렉싱 확인

표준 `urllib`는 HTTP/1.1만 지원한다. `httpx`를 사용하면 HTTP/2를 간편하게 테스트할 수 있다(`pip install "httpx[http2]"`).

```python
import asyncio
import time
import httpx


async def fetch(client: httpx.AsyncClient, url: str) -> tuple[str, int, str]:
    resp = await client.get(url)
    return url, resp.status_code, resp.http_version


async def main() -> None:
    targets = [
        "https://www.cloudflare.com/cdn-cgi/trace",
        "https://www.cloudflare.com/robots.txt",
        "https://www.cloudflare.com/",
    ] * 2

    start = time.perf_counter()
    # http2=True 활성화: 동일 호스트에 대해 하나의 TCP 연결 위 스트림을 공유
    async with httpx.AsyncClient(http2=True, timeout=10.0) as client:
        results = await asyncio.gather(*(fetch(client, url) for url in targets))

    elapsed = (time.perf_counter() - start) * 1000
    for url, status, version in results:
        print(f"[{version}] {status} {url}")
    print(f"총 {len(results)}개 요청 완료: {elapsed:.1f} ms")


if __name__ == "__main__":
    asyncio.run(main())
```

### Nginx에서 HTTP/2와 HTTP/3 활성화 설정 예시

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    # HTTP/3 (QUIC) 수신 소켓 (Nginx 1.25+ 기본 지원)
    listen 443 quic reuseport;
    listen [::]:443 quic reuseport;

    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols       TLSv1.3 TLSv1.2;

    # 브라우저에 HTTP/3 지원 알림
    add_header Alt-Svc 'h3=":443"; ma=86400' always;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
    }
}
```

---

## 13.5 실무 튜닝과 흔한 오해

### 자주 겪는 실무 포인트

1. **도메인 샤딩과 CSS 스프라이트 제거**: HTTP/1.1 시절 브라우저의 호스트당 연결 수 제한(보통 6개)을 우회하기 위해 `img1.example.com`, `img2.example.com`으로 쪼개던 **도메인 샤딩(Domain Sharding)**은 HTTP/2·HTTP/3에서는 오히려 연결과 TLS 핸드셰이크를 중복 생성하고 헤더 압축 효율을 떨어뜨리는 안티패턴이다.
2. **HTTP/2 Server Push 폐기**: HTTP/2 초기 기대 기능이었지만 브라우저 캐시 상태를 서버가 정확히 알기 어려워 대역폭 낭비가 심했다. 현재 주요 브라우저는 Server Push를 제거했으며, 대신 **`103 Early Hints`** 응답으로 핵심 리소스 `Link: <...>; rel=preload`를 먼저 알리는 방식이 표준으로 자리 잡았다.
3. **CPU 비용과 UDP 버퍼 튜닝**: QUIC은 커널 TCP 스택 대신 유저 공간(OpenSSL/BoringSSL/quiche 등)에서 암호화·재전송·혼잡 제어를 수행한다. 대용량 트래픽을 처리하는 HTTP/3 서버에서는 Linux의 UDP 수신/송신 버퍼(`net.core.rmem_max`, `net.core.wmem_max`)를 넉넉히 늘려야 드롭을 줄일 수 있다.

```bash
# HTTP/3 서버용 UDP 버퍼 크기 확인 및 임시 상향 예시
sysctl net.core.rmem_max net.core.wmem_max
sudo sysctl -w net.core.rmem_max=7500000
sudo sysctl -w net.core.wmem_max=7500000
```

---

## 요약

- **HTTP/2**는 바이너리 프레이밍, 단일 TCP 연결 위 **스트림 멀티플렉싱**, **HPACK** 헤더 압축으로 HTTP 계층의 HOL 블로킹을 해결했지만, TCP 패킷 손실 시 발생하는 **전송 계층 HOL 블로킹**은 남아 있다.
- **HTTP/3**는 UDP 기반 **QUIC** 위에 구축되어 TLS 1.3을 내장하고, **스트림별 독립 재전송**, **1-RTT(재연결 0-RTT)**, **Connection ID 기반 연결 마이그레이션**, **QPACK** 헤더 압축을 제공한다.
- 실무에서는 `Alt-Svc` 헤더로 HTTP/3 지원을 알리고 UDP 443을 개방하되, HTTP/2·HTTP/1.1 폴백을 유지하고 UDP 커널 버퍼와 방화벽 정책을 함께 점검해야 한다.

## 연습문제

1. HTTP/2 환경에서 `도메인 샤딩(Domain Sharding)`을 계속 유지하면 성능에 어떤 불리한 점이 발생하는지 TCP 연결, TLS 핸드셰이크, HPACK 동적 테이블 관점에서 각각 설명하라.
2. 패킷 손실률이 0%인 유선 LAN 환경과 손실률이 2%인 모바일 환경에서 HTTP/2와 HTTP/3의 체감 지연 시간이 어떻게 달라지는지 HOL 블로킹 원리를 이용해 비교하라.
3. 위 `httpx` 실습 코드를 실행해 보면서 동일 호스트로 10개 요청을 동시에 보낼 때 `http2=False`(HTTP/1.1)와 `http2=True`(HTTP/2)의 소요 시간과 협상 버전을 비교해 보자.
4. 사내 보안 정책상 UDP 443 아웃바운드가 차단된 환경에서 브라우저가 HTTP/3 서버(`alt-svc: h3=":443"; ma=86400`)에 접속하면 어떤 과정으로 정상 통신하게 되는지 단계별로 서술하라.

[◀ 이전: 12장. TLS 암호화와 인증서, HTTPS](ch12-TLS_암호화와인증서_HTTPS.md) | [📖 목차](00-목차.md) | [다음: 14장. WebSocket과 SSE 장기 연결 ▶](ch14-WebSocket과SSE_장기연결.md)
