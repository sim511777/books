# 11장. HTTP/1.1 프로토콜 심화

[◀ 이전: 10장. DNS 원리와 이름 해석](ch10-DNS원리와이름해석.md) | [📖 목차](00-목차.md) | [다음: 12장. TLS 암호화와 인증서, HTTPS ▶](ch12-TLS_암호화와인증서_HTTPS.md)

---

HTTP/1.1(RFC 9110/9112)은 1997년에 표준화된 이후 약 30년 가까이 웹과 백엔드 API의 공통 언어로 자리 잡았습니다. HTTP/2와 HTTP/3가 널리 보급된 지금도, 리버스 프록시 내부(Nginx ↔ 업스트림 앱) 통신이나 디버깅(`curl`, 로그 분석)의 대부분은 여전히 HTTP/1.1의 의미 체계(메서드, 상태 코드, 캐싱, CORS) 위에 동작합니다.

이 장에서는 HTTP/1.1의 와이어 포맷을 직접 뜯어보고, 지속 연결과 HOL 블로킹, `Transfer-Encoding: chunked`, 캐싱/조건부 요청(`ETag`), 그리고 프론트엔드-백엔드 연동에서 가장 흔히 부딪히는 CORS를 실무 관점으로 깊이 다룹니다.

---

## 11.1 HTTP/1.1 메시지 구조와 의미론

HTTP/1.1은 TCP 바이트 스트림 위에서 동작하는 **텍스트 기반 프로토콜**입니다. 각 줄은 반드시 **`CRLF(\r\n)`**로 끝나며, 헤더와 본문(Body) 사이는 빈 줄(`\r\n\r\n`)로 구분됩니다.

### 요청과 응답 예시

```http
GET /api/v1/users/42 HTTP/1.1\r\n
Host: api.example.com\r\n
Accept: application/json\r\n
Accept-Encoding: gzip, br\r\n
Connection: keep-alive\r\n
\r\n
```

```http
HTTP/1.1 200 OK\r\n
Date: Mon, 21 Apr 2026 09:00:00 GMT\r\n
Content-Type: application/json; charset=utf-8\r\n
Content-Length: 43\r\n
ETag: "a1b2c3d4"\r\n
Cache-Control: private, max-age=60\r\n
\r\n
{"id":42,"name":"Kim","role":"engineering"}
```

- **`Host` 헤더 필수**: 하나의 IP에서 여러 도메인을 서비스하는 **가상 호스팅(Virtual Hosting)**을 위해 HTTP/1.1부터 필수 헤더가 되었습니다. 누락 시 `400 Bad Request`를 반환합니다.

### 메서드 안전성(Safe)과 멱등성(Idempotent)

| 메서드 | 안전(Safe) | 멱등(Idempotent) | 핵심 의미 |
| --- | :---: | :---: | --- |
| `GET`, `HEAD` | O | O | 리소스 조회 (서버 상태 변경 없음) |
| `OPTIONS` | O | O | 지원 메서드/CORS Preflight 확인 |
| `PUT` | X | O | 리소스 **전체 교체** (여러 번 실행해도 최종 상태 동일) |
| `DELETE` | X | O | 리소스 삭제 (재시도해도 삭제된 상태 유지) |
| `POST` | X | X | 리소스 생성/비멱등 작업 (자동 재시도 주의!) |
| `PATCH` | X | 상황에 따라 다름 | 리소스 부분 수정 (`{"count": +1}`은 비멱등) |

> [!TIP]
> 로드밸런서나 HTTP 클라이언트는 네트워크 오류가 났을 때 `GET`/`PUT`/`DELETE`처럼 **멱등한 메서드**만 안전하게 자동 재시도할 수 있습니다. 결제나 주문 같은 `POST` 요청은 `Idempotency-Key` 헤더를 설계해 중복 처리를 막아야 합니다.

### 실무 핵심 상태 코드

- `200 OK`, `201 Created`, `204 No Content`, `206 Partial Content`(범위 요청)
- `301 Moved Permanently`(영구 이동), `302 Found`(임시 이동), `304 Not Modified`(캐시 유효, 본문 없음), `307`/`308`(메서드와 본문 보존 리다이렉트)
- `400 Bad Request`, `401 Unauthorized`(인증 필요), `403 Forbidden`(권한 없음), `404 Not Found`, `409 Conflict`, `429 Too Many Requests`(Rate Limit)
- `500 Internal Server Error`, `502 Bad Gateway`(업스트림 비정상 응답), `503 Service Unavailable`, `504 Gateway Timeout`(업스트림 타임아웃)

---

## 11.2 지속 연결(Keep-Alive)과 HOL 블로킹

HTTP/1.0에서는 요청마다 TCP 3-Way Handshake와 4-Way Termination을 반복했습니다. HTTP/1.1에서는 **지속 연결(`Connection: keep-alive`)이 기본값**이므로, 하나의 TCP 연결을 여러 요청/응답이 재사용합니다.

### 파이프라이닝의 실패와 HTTP/1.1 HOL 블로킹

HTTP/1.1은 응답을 기다리지 않고 여러 요청을 연속으로 보내는 **파이프라이닝(Pipelining)**을 정의했지만, **응답은 반드시 요청한 순서대로 돌아와야 한다**는 제약 때문에 실패했습니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버 (단일 TCP 연결)

    C->>S: 요청 1 (무거운 DB 조회, 3초 소요)
    C->>S: 요청 2 (작은 CSS, 10ms 소요)
    Note over S: 요청 2가 먼저 끝나도<br/>요청 1 뒤에 줄 서서 대기!
    S-->>C: 응답 1 (3.00s 시점)
    S-->>C: 응답 2 (3.01s 시점)
```

이것이 **애플리케이션 계층 HOL(Head-of-Line) 블로킹**입니다. 현대 브라우저는 이를 완화하기 위해 도메인당 **최대 6개의 병렬 TCP 연결**을 엽니다. (HTTP/2는 단일 TCP 연결 위에서 멀티플렉싱으로 이 문제를 해결합니다.)

> [!WARNING]
> **Keep-Alive 타임아웃 레이스 컨디션 (`Connection Reset` / `502 Bad Gateway`)**
> 리버스 프록시(클라이언트 역할)와 백엔드 서버가 keep-alive 연결을 재사용할 때, **백엔드가 먼저 유휴 연결을 닫는 순간** 프록시가 새 요청을 보내면 `502 Bad Gateway`가 발생합니다.
> 실무 철칙: **항상 서버(업스트림)의 `keep-alive timeout`을 클라이언트/프록시의 유휴 타임아웃보다 길게 설정하세요.** (예: 프록시 60초, 업스트림 65~75초)

---

## 11.3 본문 경계 결정: `Content-Length` vs `Transfer-Encoding: chunked`

TCP는 메시지 경계가 없는 바이트 스트림이므로, HTTP/1.1 수신자는 응답 본문이 어디서 끝나는지 반드시 알아야 합니다.

1. **`Content-Length`**: 본문 크기를 미리 알고 있을 때 정확한 바이트 수를 헤더에 명시합니다.
2. **`Transfer-Encoding: chunked`**: 스트리밍 응답이나 동적 생성 데이터처럼 전체 크기를 미리 모를 때, 본문을 여러 조각(Chunk)으로 나누어 각 조각 앞에 **16진수 길이 + `\r\n`**를 붙입니다. 마지막은 **`0\r\n\r\n`**로 종료합니다.

```text
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Transfer-Encoding: chunked\r\n
\r\n
5\r\n
Hello\r\n
6\r\n
 World\r\n
0\r\n
\r\n
```

> [!CAUTION]
> **HTTP 요청 스머글링(Request Smuggling) 주의**
> `Content-Length`와 `Transfer-Encoding: chunked` 헤더가 **동시에** 들어오면, 앞단 프록시(LB)와 뒷단 앱 서버가 서로 다른 헤더를 신뢰해 본문 경계를 다르게 해석하는 보안 취약점(`CL.TE`, `TE.CL`)이 생길 수 있습니다. 최신 서버/프록시는 두 헤더가 동시에 존재하는 요청을 **즉시 `400 Bad Request`로 거부**해야 합니다.

---

## 11.4 HTTP 캐싱과 조건부 요청(`ETag`, `304`)

HTTP 캐싱은 네트워크 비용과 서버 부하를 줄이는 가장 강력한 도구입니다.

### 핵심 `Cache-Control` 디렉티브

| 디렉티브 | 의미 |
| --- | --- |
| `public` | 브라우저와 공용 프록시/CDN 모두 캐시 가능 |
| `private` | **사용자 브라우저만** 캐시 가능 (개인화 응답, CDN 저장 금지) |
| `no-cache` | 캐시에 저장은 하되, **사용 전마다 서버에 검증(재확인)** 필수 |
| `no-store` | **디스크/메모리에 절대 저장 금지** (금융, 개인 민감 정보) |
| `max-age=3600` | 브라우저 기준 3,600초 동안 신선(Fresh)함 유지 |
| `s-maxage=86400` | CDN/공용 프록시 전용 만료 시간 (`max-age`보다 우선) |
| `immutable` | 해시가 붙은 정적 파일(`app.8f2a1c.js`)이 만료 전 절대 바뀌지 않음을 명시 |
| `must-revalidate` | 만료 후에는 오프라인이라도 반드시 서버 검증을 거침 |

### 조건부 요청과 `304 Not Modified` 흐름

```mermaid
sequenceDiagram
    participant B as 브라우저 캐시
    participant S as 오리진 서버

    B->>S: 1. GET /bundle.js
    S-->>B: 200 OK<br/>ETag: "v1-9a8b"<br/>Cache-Control: no-cache<br/>(본문 500KB)

    Note over B: 다음 요청 시 재검증 필요
    B->>S: 2. GET /bundle.js<br/>If-None-Match: "v1-9a8b"
    S-->>B: 304 Not Modified<br/>(본문 없음, 헤더만 전송!)
```

- **`ETag` / `If-None-Match`**: 콘텐츠 해시·버전 기반 검증자. `Last-Modified`(초 단위 정확도)보다 정밀하며 우선 적용됩니다.
- **`Vary` 헤더**: 같은 URL이라도 응답이 달라지는 요청 헤더를 지정합니다. 예를 들어 서버가 압축 응답을 준다면 `Vary: Accept-Encoding`을, 다국어 응답을 준다면 `Vary: Accept-Language`를 반드시 내려줘야 CDN이 잘못된 응답을 섞어 주지 않습니다.

---

## 11.5 CORS (Cross-Origin Resource Sharing)

브라우저는 보안(동일 출처 정책, **SOP**)을 위해 `Scheme + Host + Port` 중 하나라도 다른 **교차 출처(Cross-Origin)** 요청의 응답 읽기를 기본적으로 차단합니다. CORS는 서버가 응답 헤더로 "이 출처는 내 API 응답을 읽어도 좋다"고 명시하는 표준 메커니즘입니다.

### 단순 요청(Simple Request) vs 사전 요청(Preflight)

- **Simple Request**: `GET`/`HEAD`/`POST` 중 하나이고, 허용된 안전 헤더와 특정 `Content-Type`(`text/plain`, `application/x-www-form-urlencoded`, `multipart/form-data`)만 사용할 때 브라우저가 바로 요청을 보냅니다.
- **Preflight Request**: `application/json`, `Authorization` 커스텀 헤더, `PUT`/`DELETE` 메서드 등을 사용하면 브라우저가 본 요청 전에 **`OPTIONS` 사전 요청**을 먼저 보내 허용 여부를 확인합니다.

```http
# 1. 브라우저의 Preflight 요청
OPTIONS /api/orders HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization, content-type

# 2. 서버의 응답
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 86400
Vary: Origin
```

> [!IMPORTANT]
> **자주 만나는 CORS 실수**
> - `Access-Control-Allow-Credentials: true`(쿠키/인증 헤더 포함)를 사용할 때는 **`Access-Control-Allow-Origin: *`를 쓸 수 없습니다.** 반드시 요청의 `Origin`을 검증한 뒤 정확한 출처 문자열을 반환하고 `Vary: Origin`을 추가하세요.
> - CORS는 **브라우저의 보안 정책**입니다. `curl`이나 서버-투-서버 호출에서는 동작하지 않습니다.

---

## 11.6 실습: 원시 TCP 소켓과 `curl`로 HTTP/1.1 확인하기

### Python 원시 TCP 소켓으로 HTTP/1.1 GET 요청 보내기

고수준 라이브러리 없이 TCP 소켓만으로 HTTP/1.1 요청을 직접 조립해 보내 보면 프로토콜 구조가 한눈에 들어옵니다.

```python
# raw_http_client.py
import socket

def fetch_http_head(host: str, path: str = "/", port: int = 80) -> None:
    request = (
        f"GET {path} HTTP/1.1\r\n"
        f"Host: {host}\r\n"
        f"User-Agent: raw-http-book/1.0\r\n"
        f"Connection: close\r\n"
        f"\r\n"
    ).encode("ascii")

    with socket.create_connection((host, port), timeout=5.0) as sock:
        sock.sendall(request)
        chunks = []
        while True:
            data = sock.recv(4096)
            if not data:
                break
            chunks.append(data)

    raw = b"".join(chunks)
    header_bytes, _, body_bytes = raw.partition(b"\r\n\r\n")
    print("=== RESPONSE HEADERS ===")
    print(header_bytes.decode("iso-8859-1"))
    print(f"=== BODY PREVIEW ({len(body_bytes)} bytes) ===")
    print(body_bytes[:200].decode("utf-8", errors="replace"))

if __name__ == "__main__":
    fetch_http_head("example.com", "/")
```

### `curl`로 HTTP/1.1 헤더와 조건부 요청 점검하기

```bash
# HTTP/1.1 강제, 응답 헤더만 확인
curl --http1.1 -sS -D - -o /dev/null http://example.com/

# ETag 기반 조건부 요청 테스트 (304 Not Modified 확인)
curl -i -H 'If-None-Match: "3147526947"' https://example.com/

# CORS Preflight 요청 시뮬레이션
curl -i -X OPTIONS https://api.example.com/orders \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: Content-Type, Authorization"
```

---

## 요약

- HTTP/1.1은 `CRLF(\r\n)` 기반 텍스트 프로토콜이며, 가상 호스팅을 위해 `Host` 헤더가 필수입니다.
- `GET`/`PUT`/`DELETE`는 멱등하지만 `POST`는 비멱등하므로, 재시도 정책과 `Idempotency-Key`를 신중히 설계해야 합니다.
- 지속 연결(`keep-alive`)은 기본값이지만 순서 보장 제약으로 HOL 블로킹이 발생하며, 업스트림의 유휴 타임아웃은 프록시보다 길게 설정해야 `502` 레이스를 막을 수 있습니다.
- 본문 경계는 `Content-Length` 또는 `Transfer-Encoding: chunked`(`0\r\n\r\n` 종료)로 결정하며, 두 헤더 동시 전송은 요청 스머글링 방어를 위해 차단해야 합니다.
- `Cache-Control`, `ETag`/`304`, `Vary` 헤더를 정확히 조합하고, CORS는 Preflight와 `Credentials` 규칙(`*` 금지)을 준수해야 합니다.

---

## 연습문제

1. `raw_http_client.py`에서 `Connection: close`를 `Connection: keep-alive`로 바꿨을 때 `while True: sock.recv(4096)` 루프가 왜 곧바로 끝나지 않고 타임아웃이 발생하는지 설명하고, `Content-Length`를 파싱해 정확히 본문만큼만 읽도록 개선해 보세요.
2. `curl -i`로 실제 웹사이트 하나를 호출해 `ETag`, `Cache-Control`, `Vary` 헤더를 확인하고, `If-None-Match` 헤더를 붙여 다시 호출해 `304 Not Modified` 응답을 받아 보세요.
3. 브라우저가 `https://shop.example.com`에서 `https://api.example.com/cart`로 `Authorization` 헤더와 쿠키(`credentials: 'include'`)를 포함한 `POST` JSON 요청을 보냅니다. 이때 필요한 Preflight 응답 헤더 목록을 모두 작성해 보세요.
4. `Content-Length: 4`와 `Transfer-Encoding: chunked`가 동시에 들어오는 악의적인 요청이 있을 때, 앞단 프록시와 뒷단 서버의 해석 차이가 어떻게 HTTP 요청 스머글링으로 이어지는지 시나리오를 정리해 보세요.

---

[◀ 이전: 10장. DNS 원리와 이름 해석](ch10-DNS원리와이름해석.md) | [📖 목차](00-목차.md) | [다음: 12장. TLS 암호화와 인증서, HTTPS ▶](ch12-TLS_암호화와인증서_HTTPS.md)
