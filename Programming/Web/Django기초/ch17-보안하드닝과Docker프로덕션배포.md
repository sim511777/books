# 17장. 보안 하드닝과 Docker 프로덕션 배포

[◀ 이전: 16장. 테스트 전략과 pytest-django](ch16-테스트전략_pytest_django.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 커뮤니티 API 서비스 프로젝트 ▶](ch18-실전커뮤니티_API서비스프로젝트.md)

---

로컬에서 `python manage.py runserver`로 잘 동작하는 코드라도 운영 환경(Production)에 그대로 올리면 심각한 보안 사고와 성능 장애로 이어집니다. Django의 내장 개발 서버는 단일 프로세스 중심으로 보안 감사나 고부하 트래픽 처리를 고려하지 않았기 때문입니다. 이 장에서는 Django 5.1 기준 운영 보안 하드닝 체크리스트, 환경 변수 기반 설정 분리, Gunicorn + Uvicorn(ASGI) 애플리케이션 서버 구성, Nginx 리버스 프록시, 그리고 멀티 스테이지 Dockerfile과 Docker Compose 기반 배포 아키텍처를 실무 수준으로 구축합니다.

## 17.1 프로덕션 요청 처리 아키텍처

실무 Django 서비스는 브라우저의 요청을 곧바로 Python 프로세스로 보내지 않고, 앞단에 Nginx 리버스 프록시를 배치해 정적 파일·TLS 종료·버퍼링·요청 제한을 전담시킵니다.

```mermaid
flowchart LR
    CLIENT["클라이언트 (HTTPS)"] --> NGINX["Nginx 리버스 프록시\n(TLS, 정적파일, Rate Limit)"]
    NGINX -->|"/static/, /media/"| STATIC["공유 볼륨 / 오브젝트 스토리지"]
    NGINX -->|"/api/, /admin/"| APP["Gunicorn + UvicornWorker\n(Django ASGI)"]
    APP --> DB["PostgreSQL 16"]
    APP --> REDIS["Redis 7 (캐시 / Celery 브로커)"]
    WORKER["Celery Worker"] --> REDIS
    WORKER --> DB
```

- **Nginx**: 정적/미디어 파일 서빙, gzip 압축, 느린 클라이언트(Slowloris) 방어, SSL/TLS 종료
- **Gunicorn + UvicornWorker**: WSGI 전용이라면 Gunicorn 동기/스레드 워커로 충분하지만, 비동기 뷰나 WebSocket(Channels)을 함께 쓴다면 `uvicorn.workers.UvicornWorker`로 ASGI 앱을 안정적으로 멀티프로세스 운영
- **PostgreSQL / Redis**: 컨테이너 내부 네트워크로만 통신하며 외부 포트(5432, 6379)를 공개하지 않음

## 17.2 Django 보안 하드닝 설정 체크리스트

Django는 `python manage.py check --deploy` 명령으로 운영 배포 보안 누락 사항을 자동 점검해 줍니다. `config/settings/prod.py`에는 아래 핵심 보안 옵션을 반드시 반영합니다.

```python
# config/settings/prod.py
import os

from .base import *  # noqa: F403

DEBUG = False

# 시크릿 키는 절대 코드에 하드코딩하지 않고 환경 변수에서 주입
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]

ALLOWED_HOSTS = [
    host.strip()
    for host in os.environ.get("DJANGO_ALLOWED_HOSTS", "").split(",")
    if host.strip()
]

CSRF_TRUSTED_ORIGINS = [
    origin.strip()
    for origin in os.environ.get("DJANGO_CSRF_TRUSTED_ORIGINS", "").split(",")
    if origin.strip()
]

# 리버스 프록시(Nginx)가 전달하는 HTTPS 스키마 헤더 신뢰
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
USE_X_FORWARDED_HOST = True

# HTTPS 강제 및 HSTS
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000  # 1년 (초기 검증 시 3600부터 점진적 상향 권장)
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True

# 쿠키 보안 속성
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_SAMESITE = "Lax"

# 브라우저 보안 헤더
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_REFERRER_POLICY = "same-origin"
X_FRAME_OPTIONS = "DENY"

# 정적 파일 (WhiteNoise 미사용 시 Nginx 볼륨 공유)
STATIC_ROOT = BASE_DIR / "staticfiles"  # noqa: F405
MEDIA_ROOT = BASE_DIR / "mediafiles"  # noqa: F405

# 관리자 페이지 경로 난독화 권장 (urls.py와 함께 환경 변수화)
ADMIN_URL = os.environ.get("DJANGO_ADMIN_URL", "manage-portal/")
```

주요 보안 취약점과 Django의 대응 메커니즘을 표로 정리합니다.

| 위협 유형 | Django 대응 및 실무 수칙 |
| :--- | :--- |
| SQL Injection | ORM 파라미터 바인딩 기본 사용; `raw()`/`extra()` 사용 시 반드시 `%s` 인자 분리 |
| XSS | 템플릿 자동 이스케이프 유지; `|safe`나 `mark_safe()`는 신뢰된 정제 HTML(예: Bleach)에만 허용 |
| CSRF | `CsrfViewMiddleware` 활성화, `CSRF_COOKIE_SECURE=True`, API는 JWT/토큰 기반 분리 |
| 클릭재킹 | `X_FRAME_OPTIONS = "DENY"` 및 `XFrameOptionsMiddleware` 유지 |
| 민감 정보 노출 | `DEBUG = False`, 커스텀 404/500 핸들러, `.env` 파일 `.gitignore` 등록 및 시크릿 매니저 사용 |
| 의존성 취약점 | `pip-audit` 또는 GitHub Dependabot으로 주기적 보안 패치 |

운영 배포 전 점검 명령을 실행해 경고가 0건인지 확인합니다.

```bash
DJANGO_SETTINGS_MODULE=config.settings.prod \
DJANGO_SECRET_KEY="$(python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())')" \
DJANGO_ALLOWED_HOSTS="api.example.com" \
python manage.py check --deploy
```

출력 예시:

```text
System check identified no issues (0 silenced).
```

> [!CAUTION]
> `SECURE_HSTS_SECONDS = 31536000`을 잘못된 HTTPS 설정으로 한 번 응답하면, 브라우저가 1년 동안 HTTP 접속을 자체 차단합니다. 최초 배포 시에는 `3600`(1시간)으로 설정해 정상 동작을 확인한 뒤 단계적으로 `31536000`으로 올리세요.

## 17.3 멀티 스테이지 Dockerfile 작성

멀티 스테이지 빌드를 사용하면 컴파일 도구(`gcc`, `libpq-dev`)가 최종 런타임 이미지에 남지 않아 이미지 크기가 줄고 공격 표면도 최소화됩니다. 또한 `root`가 아닌 전용 비특권 사용자(`appuser`)로 프로세스를 실행합니다.

```dockerfile
# Dockerfile
# ---- Stage 1: Builder ----
FROM python:3.12-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements/prod.txt /build/requirements.txt
RUN pip install --upgrade pip \
    && pip wheel --wheel-dir /wheels -r /build/requirements.txt


# ---- Stage 2: Runtime ----
FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DJANGO_SETTINGS_MODULE=config.settings.prod

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 1000 appuser \
    && useradd --uid 1000 --gid appuser --shell /bin/bash --create-home appuser

COPY --from=builder /wheels /wheels
COPY requirements/prod.txt /app/requirements.txt
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r /app/requirements.txt \
    && rm -rf /wheels

COPY --chown=appuser:appuser . /app
COPY --chown=appuser:appuser docker/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh \
    && mkdir -p /app/staticfiles /app/mediafiles \
    && chown -R appuser:appuser /app/staticfiles /app/mediafiles

USER appuser

EXPOSE 8000

ENTRYPOINT ["/entrypoint.sh"]
CMD ["gunicorn", "config.asgi:application", "-k", "uvicorn.workers.UvicornWorker", "--bind", "0.0.0.0:8000", "--workers", "3", "--access-logfile", "-"]
```

`.dockerignore` 파일로 불필요한 파일과 로컬 비밀값이 빌드 컨텍스트에 섞여 들어가지 않도록 차단합니다.

```text
.git
.venv
__pycache__
*.pyc
.env
.env.*
!.env.example
db.sqlite3
staticfiles/
mediafiles/
.pytest_cache/
```

`docker/entrypoint.sh`는 컨테이너 시작 시 선택적으로 DB 대기나 정적 파일 수집을 수행합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ "${RUN_COLLECTSTATIC:-0}" = "1" ]; then
  python manage.py collectstatic --noinput
fi

if [ "${RUN_MIGRATIONS:-0}" = "1" ]; then
  python manage.py migrate --noinput
fi

exec "$@"
```

> [!WARNING]
> 웹 컨테이너를 여러 개(Replica)로 확장할 때 모든 컨테이너가 동시에 `migrate`를 실행하면 경합 조건(Race Condition)이 발생합니다. 배포 파이프라인의 **단일 릴리스 잡(Release Job)**에서 마이그레이션을 한 번만 실행하는 것이 안전합니다.

## 17.4 Gunicorn 워커 튜닝과 헬스 체크

워커 수 계산의 일반적인 출발점은 다음과 같습니다.

- **동기 WSGI 워커**: `(2 × CPU 코어 수) + 1`
- **ASGI (`UvicornWorker`)**: CPU 코어 수 ~ `CPU 코어 수 × 2` (I/O 대기가 이벤트 루프에서 처리되므로 과도한 워커는 메모리만 낭비)

컨테이너 오케스트레이션(Docker Compose, Kubernetes)이 서비스 상태를 판별할 수 있도록 가벼운 헬스 체크 엔드포인트를 제공합니다.

```python
# config/health.py
from django.db import connection
from django.http import JsonResponse


def healthz(request):
    with connection.cursor() as cursor:
        cursor.execute("SELECT 1")
    return JsonResponse({"status": "ok"})
```

## 17.5 Nginx 리버스 프록시 설정

Nginx가 정적 파일(`/static/`)과 미디어 파일(`/media/`)을 직접 응답하고, 나머지 요청만 Django 컨테이너로 프록시하도록 구성합니다.

```nginx
# docker/nginx/default.conf
upstream django_app {
    server web:8000;
}

server {
    listen 80;
    server_name api.example.com;

    client_max_body_size 10M;

    # 보안 헤더 보강
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;

    # 정적 파일 직접 서빙
    location /static/ {
        alias /app/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location /media/ {
        alias /app/mediafiles/;
        expires 7d;
    }

    # Django 애플리케이션 프록시
    location / {
        proxy_pass http://django_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

## 17.6 Docker Compose 프로덕션 스택

웹(Django), Celery 워커, PostgreSQL, Redis, Nginx를 하나의 `compose.prod.yaml`로 묶어 실행합니다.

```yaml
# compose.prod.yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    env_file: .env.prod
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  web:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    env_file: .env.prod
    environment:
      RUN_COLLECTSTATIC: "1"
      RUN_MIGRATIONS: "1"
    volumes:
      - static_volume:/app/staticfiles
      - media_volume:/app/mediafiles
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8000/healthz/"]
      interval: 15s
      timeout: 5s
      retries: 3

  worker:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    env_file: .env.prod
    command: ["celery", "-A", "config", "worker", "-l", "INFO", "--concurrency=2"]
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  nginx:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - static_volume:/app/staticfiles:ro
      - media_volume:/app/mediafiles:ro
    depends_on:
      web:
        condition: service_healthy

volumes:
  postgres_data:
  redis_data:
  static_volume:
  media_volume:
```

빌드 및 기동 명령과 무중단 점검 순서는 다음과 같습니다.

```bash
# 1. 환경 변수 템플릿 복사 후 실제 비밀값 입력
cp .env.example .env.prod

# 2. 이미지 빌드 및 백그라운드 기동
docker compose -f compose.prod.yaml up -d --build

# 3. 서비스 상태 및 로그 확인
docker compose -f compose.prod.yaml ps
docker compose -f compose.prod.yaml logs -f web --tail=50
```

> [!TIP]
> 실제 외부 도메인 HTTPS 인증서는 서버 앞단에서 Caddy/Traefik을 두거나, Nginx + Certbot(Let's Encrypt)을 연동해 자동 갱신하거나, 클라우드 로드밸런서(AWS ALB, Cloudflare)에서 TLS를 종료하는 방식이 가장 유지보수하기 쉽습니다.

## 17.7 구조화된 로깅 설정

컨테이너 환경에서는 파일 대신 표준 출력(`stdout`)으로 로그를 보내 Docker/Kubernetes 로그 수집기가 자동으로 모으도록 구성합니다.

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "verbose": {
            "format": "{asctime} [{levelname}] {name} {message}",
            "style": "{",
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "verbose",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": "INFO",
    },
    "loggers": {
        "django.security": {
            "handlers": ["console"],
            "level": "WARNING",
            "propagate": False,
        },
    },
}
```

## 요약

- 프로덕션 환경은 Nginx → Gunicorn/Uvicorn → Django → PostgreSQL/Redis 구조로 역할을 분리한다.
- `DEBUG = False`, 환경 변수 `SECRET_KEY`, `ALLOWED_HOSTS`, HTTPS/HSTS, `Secure`/`HttpOnly` 쿠키를 설정하고 `check --deploy`로 검증한다.
- 멀티 스테이지 Dockerfile과 비특권 사용자(`appuser`), `.dockerignore`로 가볍고 안전한 런타임 이미지를 만든다.
- Docker Compose의 `healthcheck`와 `condition: service_healthy`로 DB·Redis 준비 이후 웹/워커가 기동되도록 보장하고, 로그는 `stdout`으로 출력한다.

## 연습문제

1. 자신의 Django 프로젝트에 `config/settings/prod.py`를 작성하고 `python manage.py check --deploy` 결과가 `0 issues`가 될 때까지 경고를 모두 해결하세요.
2. 멀티 스테이지 빌드를 적용하기 전(단일 스테이지 `python:3.12`)과 후(`python:3.12-slim` + 2단계)의 이미지 크기를 `docker images`로 비교해 보세요.
3. `compose.prod.yaml`에 `beat`(Celery Beat 스케줄러) 서비스를 추가하고, 중복 스케줄 방지를 위해 `beat`는 단일 컨테이너로만 실행되도록 구성하세요.
4. `healthz` 엔드포인트에 Redis `ping()` 확인 로직을 추가하고, Redis 연결이 끊겼을 때 HTTP `503 Service Unavailable`을 반환하도록 수정하세요.

---

[◀ 이전: 16장. 테스트 전략과 pytest-django](ch16-테스트전략_pytest_django.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 커뮤니티 API 서비스 프로젝트 ▶](ch18-실전커뮤니티_API서비스프로젝트.md)
