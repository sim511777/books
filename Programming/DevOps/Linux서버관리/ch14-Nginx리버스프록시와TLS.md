# 14장. Nginx 리버스 프록시와 TLS

[◀ 이전: 13장. 성능 모니터링과 병목 분석](ch13-성능모니터링과병목분석.md) | [📖 목차](00-목차.md) | [다음: 15장. SELinux와 AppArmor 시스템 보안 ▶](ch15-SELinux와AppArmor_시스템보안.md)

---

프로덕션 웹 서비스에서 애플리케이션 서버(Node.js, Gunicorn, Spring Boot, Go 등)를 인터넷에 직접 노출하는 경우는 드물다. 앞단에 **Nginx 리버스 프록시**를 배치하면 TLS 종료(Termination), HTTP/2·압축 처리, 정적 파일 서빙, 요청 속도 제한(Rate Limiting), 무중단 재로드, 다중 백엔드 로드밸런싱을 일관되고 안전하게 중앙화할 수 있다.

이 장에서는 Nginx의 이벤트 기반 아키텍처와 디렉터리 구조, 프로덕션 리버스 프록시 설정, Let's Encrypt 자동 TLS 발급·갱신, HTTP/2 및 보안 헤더 강화, 그리고 장애 예방을 위한 운영 점검 기법을 다룬다.

---

## 14.1 Nginx 아키텍처와 디렉터리 구조

Nginx는 **1개의 Master 프로세스**와 코어 수에 맞춘 **다수의 Worker 프로세스**가 비동기 논블로킹 이벤트 루프(`epoll`)로 수만 개의 동시 연결을 처리한다. 설정을 바꾼 뒤 `nginx -s reload` 또는 `systemctl reload nginx`를 실행하면 기존 요청을 끊지 않고 새 Worker로 전환(Graceful Reload)한다.

배포판별 주요 설정 경로:

| 항목 | Ubuntu 24.04 LTS | RHEL 9+ |
| --- | --- | --- |
| 메인 설정 | `/etc/nginx/nginx.conf` | `/etc/nginx/nginx.conf` |
| 사이트/가상호스트 설정 | `/etc/nginx/sites-available/` → `sites-enabled/` 심볼릭 링크 | `/etc/nginx/conf.d/*.conf` |
| 기본 로그 | `/var/log/nginx/{access,error}.log` | `/var/log/nginx/{access,error}.log` |
| 설치 명령 | `sudo apt install -y nginx` | `sudo dnf install -y nginx` |

> **팁:** Ubuntu에서도 팀 표준을 맞추기 위해 `/etc/nginx/conf.d/*.conf`를 직접 사용하는 경우가 많다. 어느 방식을 쓰든 `nginx.conf`의 `include` 지시어가 가리키는 위치와 일관성만 유지하면 된다.

```bash
# 설치 및 활성화
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx

# 설정 문법 검사 후 무중단 반영
sudo nginx -t && sudo systemctl reload nginx
```

---

## 14.2 리버스 프록시와 로드밸런싱 구성

### 14.2.1 `upstream`과 기본 프록시 헤더

백엔드 서버가 원본 클라이언트 IP, 프로토콜(HTTP/HTTPS), 호스트명을 정확히 알 수 있도록 전달 헤더를 반드시 설정한다.

```nginx
# /etc/nginx/conf.d/app.conf
upstream app_backend {
    # least_conn 또는 ip_hash 선택 가능 (기본은 round-robin)
    least_conn;
    server 127.0.0.1:8080 max_fails=3 fail_timeout=15s;
    server 127.0.0.1:8081 max_fails=3 fail_timeout=15s;
    keepalive 32;
}

server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    # ACME 인증(Let's Encrypt) 경로 예외 처리
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

> **주의:** `upstream`에 `keepalive 32;`를 설정했더라도 `location` 블록에서 `proxy_http_version 1.1;`과 `proxy_set_header Connection "";`을 함께 지정하지 않으면 매 요청마다 TCP 연결을 새로 맺어 효과가 없다.

### 14.2.2 WebSocket, 타임아웃, 정적 파일 처리

WebSocket 업그레이드를 지원하는 공통 프록시 설정 패턴이다. `http` 컨텍스트(`/etc/nginx/conf.d/00-common.conf`)에 `map`을 선언해 두면 깔끔하다.

```nginx
# /etc/nginx/conf.d/00-common.conf
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# 버전 정보 노출 차단
server_tokens off;

# 클라이언트 요청 제한 (DoS 완화)
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;
```

---

## 14.3 Let's Encrypt TLS 자동 발급과 갱신

무료 공인 인증서 발급을 위해 `certbot`을 설치하고 webroot 방식(또는 nginx 플러그인)으로 발급받는다.

```bash
# Ubuntu 24.04
sudo apt install -y certbot python3-certbot-nginx

# RHEL 9 (EPEL 활성화 필요)
# sudo dnf install -y epel-release && sudo dnf install -y certbot python3-certbot-nginx

# 인증서 발급 (webroot 방식 - 기존 nginx 설정을 임의로 수정하지 않음)
sudo mkdir -p /var/www/certbot
sudo certbot certonly --webroot \
  -w /var/www/certbot \
  -d app.example.com \
  --agree-tos -m ops@example.com --no-eff-email
```

발급 후 자동 갱신 타이머가 활성화되어 있는지 확인하고, 드라이런 테스트를 수행한다.

```bash
systemctl list-timers | grep certbot
sudo certbot renew --dry-run
```

갱신이 성공했을 때 Nginx가 새 인증서를 즉시 읽도록 deploy hook을 등록한다.

```bash
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
nginx -t && systemctl reload nginx
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

---

## 14.4 프로덕션 HTTPS, HTTP/2, 보안 헤더 설정

최신 Nginx(1.25.1+)에서는 `listen 443 ssl http2;` 대신 `http2 on;` 지시어가 권장된다. 배포판 기본 버전이 그 미만이면 `listen 443 ssl http2;`를 사용한다(`nginx -v`로 확인).

```nginx
# /etc/nginx/conf.d/app-ssl.conf
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on; # Nginx 1.25.1 미만(Ubuntu 24.04 기본 1.24 등)에서는 listen 줄에 http2 작성
    server_name app.example.com;

    # TLS 인증서
    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    # TLS 프로토콜 및 암호화 스위트 (TLS 1.2/1.3만 허용)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;

    # 세션 재사용 성능 최적화
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;

    # 보안 응답 헤더 (always: 4xx/5xx 응답에도 포함)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # 업로드 크기 및 타임아웃
    client_max_body_size 20M;
    proxy_connect_timeout 5s;
    proxy_read_timeout 60s;
    proxy_send_timeout 60s;

    # 정적 자산 직접 서빙 및 캐시
    location /static/ {
        alias /var/www/app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # API Rate Limiting 적용
    location /api/ {
        limit_req zone=api_limit burst=20 nodelay;
        limit_conn conn_limit 20;

        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
    }

    # 일반/WebSocket 요청 프록시
    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

> **주의:** Nginx에서 `location` 블록 내부에 `add_header`를 하나라도 선언하면 상위 `server` 블록의 `add_header`가 **모두 상속되지 않고 덮어써진다.** 보안 헤더가 빠지는 것을 막으려면 별도 스니펫 파일(`/etc/nginx/snippets/security-headers.conf`)을 만들어 `include`하거나 `proxy_hide_header`와 함께 일관되게 관리해야 한다.

> **참고 (Ubuntu 24.04 기본 버전):** Ubuntu 24.04 LTS의 기본 패키지 Nginx는 `1.24.0`이므로 `http2 on;` 대신 `listen 443 ssl http2;` 문법을 사용한다. 적용 전 반드시 `nginx -v`와 `sudo nginx -t`로 확인한다.

---

## 14.5 구조화된 액세스 로그와 검증·트러블슈팅

성능 병목(업스트림 지연 vs Nginx 지연)을 한눈에 구분하려면 `log_format`에 `request_time`과 `upstream_response_time`을 JSON 형식으로 남겨 로그 수집기(Loki, OpenSearch 등)와 연동하는 것이 좋다.

```nginx
log_format json_combined escape=json
  '{"time":"$time_iso8601",'
  '"remote_addr":"$remote_addr",'
  '"request":"$request",'
  '"status":$status,'
  '"body_bytes":$body_bytes_sent,'
  '"req_time":$request_time,'
  '"upstream_time":"$upstream_response_time",'
  '"upstream_addr":"$upstream_addr"}';

access_log /var/log/nginx/access.log json_combined;
```

배포 후 필수 검증 명령어:

```bash
# HTTP -> HTTPS 리다이렉트 및 헤더 확인
curl -sI http://app.example.com | head -n 5
curl -sI --http2 https://app.example.com | head -n 10

# TLS 버전 및 인증서 만료일 확인
echo | openssl s_client -servername app.example.com -connect app.example.com:443 2>/dev/null \
  | openssl x509 -noout -dates -subject
```

자주 발생하는 Nginx 오류와 원인:

| 증상/상태 코드 | 주요 원인 | 점검 항목 |
| --- | --- | --- |
| `502 Bad Gateway` | 백엔드 프로세스 다운, 포트 불일치, SELinux 차단 | `ss -lntp`, 백엔드 로그, RHEL의 `httpd_can_network_connect` 부울 값 |
| `504 Gateway Timeout` | 백엔드 응답 지연 | `upstream_response_time`, `proxy_read_timeout`, DB 슬로우 쿼리 |
| `413 Request Entity Too Large` | 업로드 파일이 기본 제한(1MB) 초과 | `client_max_body_size` 상향 |
| `400 Bad Request` (업스트림 쿠키/헤더) | 긴 헤더 버퍼 부족 | `proxy_buffer_size` / `large_client_header_buffers` 조정 |

---

## 요약

- Nginx 리버스 프록시는 Master/Worker 비동기 아키텍처로 TLS 종료, 정적 자산 서빙, 로드밸런싱, Rate Limiting을 효율적으로 처리한다.
- 설정 변경 후에는 항상 `sudo nginx -t && sudo systemctl reload nginx` 순서로 문법 검증과 무중단 리로드를 수행한다.
- Let's Encrypt `certbot`의 webroot 방식과 deploy hook(`reload-nginx.sh`)을 조합하면 인증서 발급과 갱신을 안전하게 자동화할 수 있다.
- TLS 1.2/1.3, HSTS·`nosniff` 등의 보안 헤더, `server_tokens off`, 그리고 JSON 구조화 로그(`$upstream_response_time`)를 기본 적용하면 보안성과 관측성을 동시에 확보할 수 있다.

## 연습문제

1. `upstream` 블록에서 `keepalive 32;`를 설정했는데도 백엔드와의 TCP 연결이 매 요청마다 새로 생성되고 있다. 누락된 설정 두 가지를 지적하고 수정된 `location` 블록을 작성하라.
2. `server` 블록에 `Strict-Transport-Security` 헤더를 넣었으나 `/static/` 경로의 응답에서는 해당 헤더가 사라졌다. 원인과 해결 방법을 설명하라.
3. Let's Encrypt 인증서가 자동 갱신되었으나 Nginx가 만료된 이전 인증서를 계속 응답하는 문제를 방지하기 위해 어떤 deploy hook을 구성해야 하는지 작성하라.
4. RHEL 9 환경에서 Nginx가 `127.0.0.1:8080` 백엔드로 프록시할 때 백엔드가 정상 실행 중임에도 `502 Bad Gateway`가 발생한다. SELinux 관점에서 확인해야 할 항목과 해결 명령어를 설명하라(15장과 연계).

---

[◀ 이전: 13장. 성능 모니터링과 병목 분석](ch13-성능모니터링과병목분석.md) | [📖 목차](00-목차.md) | [다음: 15장. SELinux와 AppArmor 시스템 보안 ▶](ch15-SELinux와AppArmor_시스템보안.md)
