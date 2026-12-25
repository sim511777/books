# 12장. TLS 암호화와 인증서, HTTPS

[◀ 이전: 11장. HTTP/1.1 프로토콜 심화](ch11-HTTP11프로토콜심화.md) | [📖 목차](00-목차.md) | [다음: 13장. HTTP/2와 HTTP/3(QUIC) ▶](ch13-HTTP2와HTTP3_QUIC.md)

HTTP/1.1 메시지는 평문으로 네트워크를 통과하므로, 중간에 위치한 라우터나 공용 Wi-Fi 공격자가 요청 헤더의 쿠키, Authorization 토큰, 본문 데이터를 그대로 열람하거나 변조할 수 있다. **TLS(Transport Layer Security)**는 TCP 위에서 HTTP(또는 임의의 애플리케이션 프로토콜)를 감싸 **기밀성(Confidentiality)**, **무결성(Integrity)**, **인증(Authentication)**을 제공하는 암호화 프로토콜이다. 이 장에서는 TLS 1.2와 TLS 1.3 핸드셰이크의 내부 동작, X.509 인증서와 PKI 신뢰 체인, `openssl` 실습, Python `ssl` 모듈 기반 HTTPS 클라이언트·서버 및 mTLS(상호 TLS) 구현을 다룬다.

---

## 12.1 TLS가 해결하는 보안 문제와 암호화 기본 요소

TLS는 단일 암호 알고리즘이 아니라 역할이 다른 여러 암호화 프리미티브를 조합하여 사용한다.

| 보안 목표 | 해결 방식 | 대표 알고리즘(TLS 1.3 기준) |
|---|---|---|
| **기밀성** (도청 방지) | 대칭키 스트림/블록 암호화 | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 |
| **무결성** (변조 감지) | AEAD 인증 태그(Authentication Tag) | GCM, Poly1305 내장 MAC |
| **키 교환** (안전한 세션 키 합의) | 임시 디피-헬만(ECDHE) | X25519, secp256r1(P-256) |
| **인증** (상대방 신원 확인) | 공개키 전자서명 + X.509 인증서 | RSA-PSS, ECDSA(P-256/P-384), Ed25519 |
| **키 유도** (마스터 비밀 → 트래픽 키) | 해시 기반 KDF | HKDF-SHA256, HKDF-SHA384 |

비대칭키 암호(RSA, ECDSA)는 대칭키 암호(AES-GCM)보다 수백 배 느리다. 따라서 TLS는 **핸드셰이크 단계에서 비대칭키와 ECDHE로 인증 및 세션 키 합의를 수행**하고, 실제 HTTP 데이터가 오가는 **레코드 계층(Record Layer)에서는 대칭키 AEAD 암호화**만 사용한다.

> [!NOTE]
> **완전 순방향 비밀성(PFS, Perfect Forward Secrecy)**: 과거의 정적 RSA 키 교환에서는 서버의 개인키가 나중에 유출되면 미리 녹화해 둔 과거 트래픽을 모두 복호화할 수 있었다. TLS 1.3은 모든 핸드셰이크에서 매번 새로 생성해 버리는 임시(ephemeral) 키 교환(ECDHE)만 허용하므로, 서버 개인키가 유출되어도 과거 세션은 복호화할 수 없다.

---

## 12.2 TLS 1.2 vs TLS 1.3 핸드셰이크

TLS 1.3(RFC 8446)은 오래된 암호 스위트(RC4, 3DES, CBC 모드, 정적 RSA 키 교환, SHA-1)를 모두 제거하고, 핸드셰이크 왕복 횟수(RTT)를 **2-RTT에서 1-RTT로 단축**했다.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: TCP 3-Way Handshake (1-RTT)
    C->>S: ClientHello (supported_versions=1.3, cipher_suites, key_share=X25519)
    Note over S: 세션 키 계산 완료 (Handshake Secret)
    S->>C: ServerHello (key_share) + [EncryptedExtensions + Certificate + CertificateVerify + Finished]
    Note over C: 인증서 검증 & 세션 키 계산 완료
    C->>S: [Finished] + HTTP 요청(암호화)
    S->>C: HTTP 응답(암호화)
```

위 흐름에서 `[...]`로 표시된 메시지는 이미 **핸드셰이크 트래픽 키로 암호화**되어 전송된다. TLS 1.2에서는 평문으로 오가던 서버 인증서조차 TLS 1.3에서는 암호화되어 수동적 감청자가 어떤 인증서인지 확인하기 어렵다.

### 주요 비교

| 항목 | TLS 1.2 | TLS 1.3 |
|---|---|---|
| 전체 핸드셰이크 RTT | 2-RTT | **1-RTT** |
| 세션 재개(0-RTT) | 미지원 (1-RTT 재개) | 지원 (Early Data, 재생 공격 주의) |
| 정적 RSA 키 교환 | 지원(권장되지 않음) | **제거됨** (ECDHE/DHE 필수) |
| 암호 스위트 수 | 수십 개 이상 | 핵심 **5개**로 단순화 |
| 암호화 방식 | CBC, GCM, ChaCha20 등 | **AEAD 전용** |
| 협상 다운그레이드 보호 | 제한적 | `ServerHello.random` 마지막 8바이트 센티널 값 |

### TLS 1.3 0-RTT Early Data와 주의점

이전에 접속해 `NewSessionTicket`을 받아 둔 클라이언트는 다음 연결의 첫 패킷(`ClientHello`)과 함께 HTTP 요청 데이터를 암호화해 보낼 수 있다. 이를 **0-RTT Early Data**라고 한다.

> [!WARNING]
> 0-RTT 데이터는 **재생 공격(Replay Attack)**에 취약하다. 네트워크 중간 공격자가 첫 패킷을 복사해 서버로 다시 전송할 수 있기 때문이다. 따라서 0-RTT는 `GET`, `HEAD`처럼 **멱등(idempotent)**이고 부작용이 없는 요청에만 제한적으로 허용하고, 결제·송금·상태 변경 `POST` 요청은 서버가 `425 Too Early` 응답으로 거부하거나 1-RTT 핸드셰이크 완료 후 처리해야 한다.

### 레코드 계층과 TLS 1.3 암호 스위트

TLS 1.3에서 자주 쓰이는 3가지 필수/권장 암호 스위트는 다음과 같다.

```text
TLS_AES_128_GCM_SHA256       # AES-NI 하드웨어 가속이 있는 서버에서 매우 빠름
TLS_AES_256_GCM_SHA384       # 높은 보안 수준이 필요한 금융/기관 환경
TLS_CHACHA20_POLY1305_SHA256 # AES 가속이 없는 저사양 모바일/ARM CPU에 유리
```

TLS 1.3 암호 스위트 이름은 키 교환·서명 알고리즘을 포함하지 않고 **대칭키 AEAD + 해시(HKDF)**만 명시한다. 키 교환과 서명은 각각 `key_share`, `signature_algorithms` 확장으로 독립 협상된다.

### SNI와 ALPN 확장

하나의 IP 주소에 수백 개의 도메인이 호스팅되는 현대 클라우드 환경에서 TLS는 두 가지 확장에 크게 의존한다.

- **SNI(Server Name Indication)**: 클라이언트가 `ClientHello`에 접속하려는 도메인 이름(`api.example.com`)을 평문으로 담아 보낸다. 서버는 이 값을 보고 어떤 인증서를 응답할지 결정한다.
- **ALPN(Application-Layer Protocol Negotiation)**: TLS 핸드셰이크 과정에서 애플리케이션 프로토콜(`h2`, `http/1.1` 등)을 동시에 협상한다. 별도의 왕복 없이 HTTP/2를 즉시 시작할 수 있게 해 준다.

---

## 12.3 X.509 인증서와 PKI 신뢰 체인

클라이언트는 서버가 보낸 공개키가 정말 `api.example.com`의 것인지 확인하기 위해 **X.509 v3 인증서**와 **PKI(Public Key Infrastructure)** 신뢰 체인을 검증한다.

```text
[Root CA 인증서] (OS/브라우저 신뢰 저장소에 사전 설치, 자체 서명)
       │ 서명
       ▼
[Intermediate CA 인증서] (서버가 핸드셰이크 시 체인으로 함께 전송)
       │ 서명
       ▼
[Leaf / End-Entity 인증서] (CN/SAN: api.example.com, 유효기간, 공개키)
```

클라이언트가 수행하는 핵심 검증 항목은 다음과 같다.

1. **서명 검증**: Leaf → Intermediate → Root CA 순서로 상위 인증서의 공개키를 이용해 서명을 검증한다.
2. **신뢰 앵커 확인**: 체인의 최상위 Root CA가 로컬 신뢰 저장소(`ca-certificates`, 브라우저 내장 목록 등)에 존재하는지 확인한다.
3. **유효기간 확인**: 현재 시각이 `notBefore`와 `notAfter` 사이인지 확인한다.
4. **호스트명 일치 확인**: 접속한 도메인(또는 IP)이 인증서의 **SAN(Subject Alternative Name)** 목록과 일치하는지 확인한다. 현대 클라이언트는 과거의 `CN(Common Name)`만으로는 호스트명 일치를 인정하지 않는다.
5. **폐기 여부 확인(Revocation)**: CRL(Certificate Revocation List) 또는 OCSP / **OCSP Stapling**을 통해 개인키 유출 등으로 폐기된 인증서인지 확인한다.

> [!TIP]
> 서버는 클라이언트가 추가 네트워크 요청 없이 폐기 여부를 확인하도록 **OCSP Stapling**을 활성화하는 것이 좋다. Nginx에서는 `ssl_stapling on; ssl_stapling_verify on;`으로 설정한다.

### PEM과 DER 형식

- **DER**: ASN.1 바이너리 인코딩 형식(`.der`, `.cer`). Java KeyStore나 일부 네트워크 장비에서 자주 쓰인다.
- **PEM**: DER 바이너리를 Base64로 인코딩하고 `-----BEGIN CERTIFICATE-----` / `-----END CERTIFICATE-----` 헤더·푸터로 감싼 텍스트 형식(`.pem`, `.crt`, `.key`). Linux, Nginx, OpenSSL, Python에서 표준처럼 사용된다.

---

## 12.4 `openssl`로 핸드셰이크 점검 및 사설 CA 인증서 발급

실무에서 HTTPS 장애를 가장 빠르게 진단하고 로컬 mTLS 테스트 환경을 만들 때 `openssl` CLI가 필수다.

### 실제 서버 TLS 핸드셰이크 확인

```bash
# 특정 도메인의 TLS 1.3 연결 정보, 인증서 체인, ALPN 협상 결과 확인
openssl s_client -connect example.com:443 -servername example.com \
  -alpn h2,http/1.1 -brief < /dev/null
```

예상 출력:

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: C = US, ST = California, O = Internet Corporation for Assigned Names and Numbers, CN = *.example.com
Hash used: SHA256
Signature type: ECDSA
Verification: OK
Supported Elliptic Curve Point Formats: uncompressed
ALPN protocol: h2
```

만약 `Verification error: unable to get local issuer certificate`가 발생한다면, 서버가 Intermediate CA 인증서를 누락하고 Leaf 인증서만 보냈을 가능성이 매우 높다.

### 로컬 테스트용 사설 CA → 서버 → 클라이언트 인증서 생성

```bash
# 1. 사설 Root CA 개인키 및 자체 서명 인증서 생성
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
  -nodes -keyout ca.key -out ca.crt -days 365 \
  -subj "/CN=Book-Local-CA"

# 2. 서버 개인키 및 CSR 생성
openssl req -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
  -nodes -keyout server.key -out server.csr \
  -subj "/CN=localhost"

# 3. SAN 확장을 포함한 서버 인증서 발급
cat > server.ext <<'EOF'
basicConstraints=CA:FALSE
keyUsage=digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:localhost,IP:127.0.0.1
EOF

openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 90 -extfile server.ext

# 4. mTLS용 클라이언트 인증서 발급
openssl req -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
  -nodes -keyout client.key -out client.csr \
  -subj "/CN=service-client-a"

cat > client.ext <<'EOF'
basicConstraints=CA:FALSE
keyUsage=digitalSignature
extendedKeyUsage=clientAuth
EOF

openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out client.crt -days 90 -extfile client.ext

# 5. 발급된 인증서 내용 확인 (SAN, 유효기간, 용도)
openssl x509 -in server.crt -noout -text | grep -A 3 "Validity\|Subject Alternative Name"
```

---

## 12.5 Python `ssl` 모듈로 HTTPS 서버·클라이언트 및 mTLS 구현

일반 HTTPS에서는 클라이언트만 서버 인증서를 검증한다. 반면 마이크로서비스 간 내부 통신이나 금융 API에서는 서버도 클라이언트 인증서를 검증하는 **mTLS(Mutual TLS)**를 사용해 양방향 신원 확인을 수행한다.

### mTLS HTTPS 서버 (`mtls_server.py`)

```python
import ssl
from http.server import BaseHTTPRequestHandler, HTTPServer


class HelloHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        # TLS 소켓에서 검증된 클라이언트 인증서 정보 추출
        peer_cert = self.connection.getpeercert()
        subject = dict(x[0] for x in peer_cert.get("subject", ()))
        client_cn = subject.get("commonName", "unknown")

        body = f"Hello, mTLS client: {client_cn}\n".encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)


def create_server_ssl_context() -> ssl.SSLContext:
    ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    ctx.minimum_version = ssl.TLSVersion.TLSv1_2
    ctx.load_cert_chain(certfile="server.crt", keyfile="server.key")

    # mTLS 설정: 클라이언트가 유효한 인증서를 제출하지 않으면 핸드셰이크 거부
    ctx.load_verify_locations(cafile="ca.crt")
    ctx.verify_mode = ssl.CERT_REQUIRED
    return ctx


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 8443), HelloHandler)
    server.socket = create_server_ssl_context().wrap_socket(
        server.socket, server_side=True
    )
    print("mTLS 서버 실행 중: https://127.0.0.1:8443")
    server.serve_forever()
```

### mTLS HTTPS 클라이언트 (`mtls_client.py`)

```python
import socket
import ssl


def request_mtls(host: str, port: int) -> None:
    ctx = ssl.create_default_context(cafile="ca.crt")
    ctx.minimum_version = ssl.TLSVersion.TLSv1_2
    ctx.check_hostname = True
    ctx.load_cert_chain(certfile="client.crt", keyfile="client.key")

    with socket.create_connection((host, port), timeout=5) as sock:
        with ctx.wrap_socket(sock, server_hostname=host) as tls_sock:
            print("협상된 버전:", tls_sock.version())
            print("협상된 암호 스위트:", tls_sock.cipher())

            req = (
                f"GET / HTTP/1.1\r\n"
                f"Host: {host}:{port}\r\n"
                f"Connection: close\r\n\r\n"
            ).encode("ascii")
            tls_sock.sendall(req)

            chunks = []
            while data := tls_sock.recv(4096):
                chunks.append(data)
            print(b"".join(chunks).decode("utf-8"))


if __name__ == "__main__":
    request_mtls("localhost", 8443)
```

실행 결과 예시:

```text
협상된 버전: TLSv1.3
협상된 암호 스위트: ('TLS_AES_256_GCM_SHA384', 'TLSv1.3', 256)
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.0
Content-Type: text/plain; charset=utf-8
Content-Length: 38

Hello, mTLS client: service-client-a
```

> [!IMPORTANT]
> **절대 운영 코드에 `verify=False`나 `ssl._create_unverified_context()`를 남기지 말 것.** 인증서 검증을 비활성화하면 암호화가 되어 있더라도 공격자가 가짜 인증서로 중간자 공격(MITM)을 손쉽게 수행할 수 있다. 사설 CA를 쓰는 환경이라면 검증을 끄는 대신 `cafile` 또는 `SSL_CERT_FILE` 환경변수로 해당 CA 인증서를 명시적으로 신뢰해야 한다.

---

## 12.6 실무 모범 사례와 흔한 장애 패턴

### HTTPS 보안 강화 체크리스트

- **TLS 1.2 이상만 허용**: TLS 1.0/1.1은 RFC 8996에 의해 공식 폐기되었다.
- **HSTS(HTTP Strict Transport Security)**: 응답에 `Strict-Transport-Security: max-age=31536000; includeSubDomains` 헤더를 내려 브라우저가 평문 HTTP로 다운그레이드 접속하지 않게 강제한다.
- **자동화된 인증서 갱신**: Let's Encrypt + ACME 클라이언트(`certbot`, `cert-manager`)로 만료 전 자동 갱신하고, 남은 유효기간이 14일 미만이면 알림이 울리도록 모니터링한다.
- **TLS 종료(Termination) 위치 설계**: 로드밸런서에서 TLS를 종료하고 내부망을 평문으로 두는 경우가 많지만, 제로 트러스트 환경에서는 내부 구간도 재암호화(End-to-End TLS 또는 서비스 메시 mTLS)한다.

### 자주 발생하는 TLS 오류와 원인

| 오류 메시지 / 증상 | 주요 원인 | 해결 방법 |
|---|---|---|
| `certificate verify failed: unable to get local issuer certificate` | 서버가 Intermediate CA 체인을 빠뜨림 또는 클라이언트 CA 번들 미갱신 | `fullchain.pem`(Leaf + Intermediate)을 서버에 설정 |
| `Hostname mismatch` / `IP address mismatch` | 인증서 SAN에 접속 도메인/IP 누락 | SAN을 포함한 인증서 재발급 |
| `certificate has expired` | 인증서 자동 갱신 실패 또는 클라이언트 시스템 시계 오차 | 인증서 갱신 및 NTP 시간 동기화 확인 |
| `SSLV3_ALERT_BAD_CERTIFICATE` | mTLS에서 클라이언트가 인증서를 보내지 않았거나 서버가 신뢰하지 않는 CA 발급 | 클라이언트 인증서 체인 및 서버 신뢰 CA 확인 |
| `PROTOCOL_VERSION` / 핸드셰이크 즉시 종료 | 양측이 지원하는 TLS 버전 또는 암호 스위트 교집합 없음 | `openssl s_client -tls1_3` 등으로 지원 프로토콜 점검 |

---

## 요약

- TLS는 **ECDHE 키 교환**, **비대칭키 인증서 서명**, **대칭키 AEAD 암호화**, **HKDF 키 유도**를 결합해 기밀성·무결성·인증·완전 순방향 비밀성(PFS)을 보장한다.
- **TLS 1.3**은 핸드셰이크를 **1-RTT**로 줄이고 안전하지 않은 구형 알고리즘을 제거했으며, 0-RTT Early Data는 재생 공격 위험이 있으므로 멱등 요청에만 제한적으로 사용해야 한다.
- **X.509 PKI 신뢰 체인**은 Root CA → Intermediate CA → Leaf 인증서 순서로 서명·유효기간·SAN·폐기 여부를 검증하며, **SNI**와 **ALPN** 확장으로 가상 호스팅과 HTTP/2 협상을 지원한다.
- `openssl s_client`로 실제 서버의 체인·버전·ALPN 상태를 진단하고, 내부 서비스 간 강한 인증이 필요할 때는 **mTLS**로 양방향 인증서를 검증한다.

## 연습문제

1. `openssl s_client` 명령으로 자주 방문하는 웹사이트 2곳에 접속하여 Negotiated Protocol, Cipher Suite, ALPN 프로토콜, 인증서 만료일(`notAfter`)을 비교해 보자.
2. 이 장에서 만든 사설 CA와 `mtls_server.py`를 실행한 뒤, `mtls_client.py`에서 `ctx.load_cert_chain(...)` 줄을 주석 처리하고 실행해 보자. 서버와 클라이언트에서 어떤 오류가 발생하는지 확인하고 원인을 설명하라.
3. 서버 인증서 발급 시 `server.ext`에서 `subjectAltName`을 제거한 채 인증서를 재발급하면 `mtls_client.py` 접속 시 어떤 오류가 발생하는지 확인하고, 왜 현대 브라우저와 Python이 CN만으로 호스트명 검증을 통과시키지 않는지 정리해 보자.
4. `0-RTT Early Data`가 결제 API(`POST /payments`)에 허용되었을 때 발생할 수 있는 공격 시나리오를 기술하고, 서버 측 방어 방법을 두 가지 이상 제시하라.

[◀ 이전: 11장. HTTP/1.1 프로토콜 심화](ch11-HTTP11프로토콜심화.md) | [📖 목차](00-목차.md) | [다음: 13장. HTTP/2와 HTTP/3(QUIC) ▶](ch13-HTTP2와HTTP3_QUIC.md)
