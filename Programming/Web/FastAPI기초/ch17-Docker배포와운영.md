# 17장. Docker 배포와 운영

[◀ 이전: 16장. 로깅, 관측 가능성 및 성능 최적화](ch16-로깅_관측가능성_성능.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: AI 서빙 API ▶](ch18-실전프로젝트_AI서빙API.md)

---

로컬에서 잘 동작하던 FastAPI 애플리케이션도 컨테이너 환경에서는 전혀 다른 문제를 만납니다. 이미지 크기가 1GB를 넘거나, `root` 권한으로 실행되어 보안 경고가 발생하거나, 배포 중 진행 중이던 요청이 강제로 끊겨 `502 Bad Gateway`가 발생하는 일이 대표적입니다.

이 장에서는 `uv` 기반 멀티 스테이지 `Dockerfile`로 빠르고 가벼운 프로덕션 이미지를 빌드하고, `Gunicorn + Uvicorn workers`와 `fastapi run`의 차이를 비교하며, Liveness/Readiness 프로브와 Graceful Shutdown을 통해 무중단 배포에 대응하는 운영 전략을 살펴봅니다.

---

## 17.1 `uv` 기반 멀티 스테이지 Dockerfile

### 17.1.1 왜 멀티 스테이지 빌드와 `uv`인가?

- **빌드 속도:** Rust 기반 패키지 관리자인 `uv`는 `pip` 대비 의존성 해석과 설치가 수십 배 빠르며, `uv.lock`으로 모든 환경에서 동일한 버전을 재현합니다.
- **이미지 크기 및 보안:** 빌드 도구(`gcc`, 헤더 파일, `uv` 캐시)를 최종 런타임 스테이지에서 제외하고, 비루트(non-root) 사용자로 프로세스를 실행해 공격 표면을 최소화합니다.
- **레이어 캐싱:** 소스 코드보다 변경 빈도가 낮은 `pyproject.toml`과 `uv.lock`을 먼저 복사해 의존성 레이어를 재사용합니다.

### 17.1.2 프로덕션용 `Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1.7

# ---------------------------------------------------------
# Stage 1: Builder (의존성 설치)
# ---------------------------------------------------------
FROM python:3.12-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:0.5.14 /uv /uvx /bin/

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# 의존성 파일만 먼저 복사하여 캐시 효율 극대화
COPY pyproject.toml uv.lock ./

# 프로젝트 본체 없이 외부 의존성만 먼저 설치
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-install-project --no-dev

# 애플리케이션 소스 복사 후 프로젝트 설치 (editable 미사용)
COPY app ./app
COPY alembic ./alembic
COPY alembic.ini ./

RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-editable


# ---------------------------------------------------------
# Stage 2: Runtime (경량 실행 이미지)
# ---------------------------------------------------------
FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

# 보안: 비루트 시스템 사용자 생성
RUN groupadd --system --gid 10001 appgroup && \
    useradd --system --uid 10001 --gid appgroup --create-home appuser

WORKDIR /app

# 빌더에서 가상환경과 필요한 소스만 복사
COPY --from=builder --chown=appuser:appgroup /app/.venv /app/.venv
COPY --from=builder --chown=appuser:appgroup /app/app /app/app
COPY --from=builder --chown=appuser:appgroup /app/alembic /app/alembic
COPY --from=builder --chown=appuser:appgroup /app/alembic.ini /app/alembic.ini

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"]

CMD ["gunicorn", "app.main:app", "-c", "app/core/gunicorn_conf.py"]
```

### 17.1.3 필수 `.dockerignore`

빌드 컨텍스트에 `.venv`, `.git`, 테스트 캐시, `.env`가 포함되면 빌드가 느려지고 비밀정보가 이미지에 유출될 수 있습니다.

```text
.git
.gitignore
.venv
__pycache__
*.pyc
.pytest_cache
.mypy_cache
.ruff_cache
.env
.env.*
tests
docs
*.md
Dockerfile*
docker-compose*.yml
```

> **Tip:** Docker 빌드 이미지에 `.env` 파일을 절대 `COPY`하지 마세요. 운영 환경 변수는 Kubernetes Secret, AWS Secrets Manager, Docker Compose `env_file` 등 런타임 주입 방식을 사용합니다.

---

## 17.2 `Gunicorn + UvicornWorker` vs `fastapi run`

FastAPI를 프로덕션에서 실행하는 대표적인 방식은 두 가지입니다.

### 17.2.1 두 방식 비교

| 항목 | `fastapi run app/main.py` | `gunicorn` + `uvicorn.workers.UvicornWorker` |
| :--- | :--- | :--- |
| **내부 구조** | `fastapi-cli`가 `uvicorn` 실행 (`--workers` 지정 가능) | Gunicorn 마스터 프로세스가 다수의 Uvicorn 워커 관리 |
| **권장 환경** | Kubernetes/ECS 등 오케스트레이터에서 파드 1개 = 1프로세스로 확장할 때 | 단일 VM/대형 컨테이너에서 멀티코어를 직접 활용할 때 |
| **워커 장애 복구** | 멀티 워커 시 기본 감독 기능 제한적 | 워커 크래시 시 마스터가 자동 재시작, `max_requests`로 메모리 누수 완화 |
| **설정 유연성** | CLI 플래그 중심 | Python 설정 파일(`gunicorn_conf.py`), 세밀한 타임아웃/그레이스풀 튜닝 |
| **단순성** | 매우 간단, 최신 FastAPI 공식 권장 | 설정 파일 관리 필요 |

> **참고:** Kubernetes 환경에서는 **파드당 1개 워커(`fastapi run --workers 1` 또는 `uvicorn`)** 로 띄우고 HPA(Horizontal Pod Autoscaler)로 파드 수를 늘리는 패턴을 많이 사용합니다. 메모리 제한, 메트릭 스크래핑, 크래시 추적이 더 단순하고 예측 가능하기 때문입니다.

### 17.2.2 `gunicorn_conf.py` 실전 설정

`uv add gunicorn uvicorn[standard]`로 설치한 뒤 아래와 같이 설정 파일을 작성합니다.

```python
# app/core/gunicorn_conf.py
import multiprocessing
import os

bind = os.getenv("BIND", "0.0.0.0:8000")

# CPU 코어 수 기반 기본 워커 수 (I/O 바운드 기준)
default_workers = min(multiprocessing.cpu_count() * 2 + 1, 8)
workers = int(os.getenv("WEB_CONCURRENCY", default_workers))
worker_class = "uvicorn.workers.UvicornWorker"

# 요청/연결 타임아웃
timeout = int(os.getenv("GUNICORN_TIMEOUT", "60"))
graceful_timeout = int(os.getenv("GUNICORN_GRACEFUL_TIMEOUT", "30"))
keepalive = int(os.getenv("GUNICORN_KEEPALIVE", "5"))

# 메모리 누수 방지를 위한 주기적 워커 재활용
max_requests = int(os.getenv("GUNICORN_MAX_REQUESTS", "10000"))
max_requests_jitter = int(os.getenv("GUNICORN_MAX_REQUESTS_JITTER", "1000"))

# 로그는 stdout/stderr로 출력 (structlog와 통합)
accesslog = None  # 앱 미들웨어에서 구조화 접근 로그 출력
errorlog = "-"
loglevel = os.getenv("LOG_LEVEL", "info").lower()

# 워커당 메모리 효율을 위해 앱 코드는 포크 이후 로드(async DB 풀 안전)
preload_app = False
```

> **주의:** `preload_app = True`를 설정한 채 모듈 임포트 시점에 DB 커넥션 풀이나 Redis 클라이언트를 생성하면 `fork()` 이후 워커 간 소켓을 공유하여 심각한 오류가 발생합니다. FastAPI `lifespan`에서 리소스를 초기화하고 `preload_app = False`를 유지하는 것이 안전합니다.

### 17.2.3 Kubernetes에서 `fastapi run` 사용 예시

```dockerfile
CMD ["fastapi", "run", "app/main.py", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers"]
```

리버스 프록시(Nginx, ALB, Ingress) 뒤에서 실행할 때는 `--proxy-headers` 옵션(또는 Gunicorn 환경에서 `forwarded_allow_ips`)을 설정해야 `X-Forwarded-Proto`, `X-Forwarded-For`를 올바르게 신뢰합니다.

---

## 17.3 Health / Readiness / Startup 프로브 설계

컨테이너 오케스트레이터는 애플리케이션의 상태를 세 가지 프로브로 구분하여 판단합니다.

| 프로브 | 경로 | 의미 | 실패 시 동작 |
| :--- | :--- | :--- | :--- |
| **Liveness Probe** | `/health` | 이벤트 루프가 살아 있고 프로세스가 응답 가능한가? | 컨테이너 **재시작** |
| **Readiness Probe** | `/ready` | DB·Redis 등 의존성이 정상이라 트래픽을 받아도 되는가? | 서비스 로드밸런서에서 **일시 제외** |
| **Startup Probe** | `/health` | 앱 초기 부팅(모델 로드 등)이 끝났는가? | 완료 전까지 Liveness 검사 유예 |

> **중요:** `/health`(Liveness)에서 DB 연결을 검사하면 DB에 일시적 장애가 발생했을 때 모든 API 파드가 연쇄적으로 재시작되는 **재시작 폭풍(Restart Storm)** 이 발생합니다. 외부 의존성 체크는 반드시 `/ready`(Readiness)에만 두세요.

```python
# app/api/health.py
from __future__ import annotations

import asyncio

from fastapi import APIRouter, Request, Response, status
from sqlalchemy import text

router = APIRouter(tags=["Health"])


@router.get("/health", status_code=status.HTTP_200_OK)
async def liveness() -> dict[str, str]:
    """프로세스 생존 여부 확인 (외부 의존성 검사 금지)."""
    return {"status": "ok"}


@router.get("/ready")
async def readiness(request: Request, response: Response) -> dict[str, object]:
    """트래픽 수신 가능 여부 확인 (DB, Redis 등 필수 의존성 체크)."""
    checks: dict[str, str] = {}
    is_shutting_down: bool = getattr(request.app.state, "shutting_down", False)

    if is_shutting_down:
        response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE
        return {"status": "shutting_down", "checks": checks}

    # PostgreSQL 확인
    try:
        async with asyncio.timeout(2.0):
            async with request.app.state.db_engine.connect() as conn:
                await conn.execute(text("SELECT 1"))
        checks["postgres"] = "ok"
    except Exception:
        checks["postgres"] = "unavailable"

    # Redis 확인
    try:
        async with asyncio.timeout(2.0):
            await request.app.state.redis.ping()
        checks["redis"] = "ok"
    except Exception:
        checks["redis"] = "unavailable"

    if any(v != "ok" for v in checks.values()):
        response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE
        return {"status": "degraded", "checks": checks}

    return {"status": "ready", "checks": checks}
```

### Kubernetes Deployment 프로브 설정 예시

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 15
  timeoutSeconds: 3
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
```

---

## 17.4 Graceful Shutdown (우아한 종료)

배포 시 오케스트레이터는 컨테이너에 `SIGTERM` 시그널을 보냅니다. 일정 유예 시간(Kubernetes 기본 `terminationGracePeriodSeconds: 30`)이 지나면 `SIGKILL`로 강제 종료합니다.

무중단 배포를 위해서는 다음 순서가 지켜져야 합니다.

```text
SIGTERM 수신
   │
   ├─ 1. shutting_down = True (이후 /ready는 503 반환)
   ├─ 2. 로드밸런서 엔드포인트 제거 대기 (preStop / 짧은 sleep)
   ├─ 3. 진행 중인 HTTP 요청 완료 대기 (graceful_timeout)
   └─ 4. lifespan 종료 블록: HTTP 클라이언트, Redis, DB 엔진 정상 해제
```

```python
# app/main.py
from __future__ import annotations

import asyncio
import signal
from contextlib import asynccontextmanager
from typing import AsyncIterator

import httpx
import redis.asyncio as aioredis
import structlog
from fastapi import FastAPI
from sqlalchemy.ext.asyncio import create_async_engine

from app.api.health import router as health_router

logger = structlog.get_logger("app.lifecycle")


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    # 1) 시작(Startup): 리소스 초기화
    app.state.shutting_down = False
    app.state.db_engine = create_async_engine(
        "postgresql+asyncpg://user:pass@db:5432/appdb",
        pool_size=10,
        max_overflow=20,
        pool_pre_ping=True,
    )
    app.state.redis = aioredis.from_url(
        "redis://redis:6379/0", decode_responses=True
    )
    app.state.http_client = httpx.AsyncClient(timeout=15.0)

    logger.info("application_started")
    yield

    # 2) 종료(Shutdown): 새 트래픽 차단 표시 및 리소스 정리
    app.state.shutting_down = True
    logger.info("application_shutting_down")

    await app.state.http_client.aclose()
    await app.state.redis.aclose()
    await app.state.db_engine.dispose()

    logger.info("application_stopped")


app = FastAPI(title="Production API", lifespan=lifespan)
app.include_router(health_router)
```

> **Tip:** Kubernetes에서는 파드 종료 시 `preStop` 훅에 `sleep 5`를 추가하면, kube-proxy/Ingress가 파드를 엔드포인트 목록에서 제거하는 전파 시간 동안 새 요청이 끊기지 않고 기존 요청을 마무리할 수 있습니다.

### 빌드 및 실행 검증

```bash
# 이미지 빌드
docker build -t fastapi-service:1.0.0 .

# 이미지 크기 확인
docker images fastapi-service:1.0.0

# 로컬 실행
docker run --rm -p 8000:8000 --name api fastapi-service:1.0.0

# 종료 시그널(SIGTERM) 테스트
docker stop --time 30 api
```

---

## 요약

- `uv`와 멀티 스테이지 빌드를 결합하면 의존성 레이어 캐시가 빠르고, 크기가 작으며 비루트 사용자로 실행되는 안전한 프로덕션 이미지를 만들 수 있습니다.
- 단일 VM/컨테이너 멀티코어 활용에는 `Gunicorn + UvicornWorker`가, Kubernetes 파드 단위 수평 확장에는 `fastapi run --workers 1`이 단순하고 효과적입니다.
- Liveness(`/health`)는 프로세스 생존만 검사하고, DB·Redis 등 외부 의존성 검사는 Readiness(`/ready`)에만 배치해 연쇄 재시작을 예방합니다.
- `lifespan` 컨텍스트 매니저에서 HTTP 클라이언트, Redis, DB 엔진을 순서대로 생성·해제하고 `SIGTERM`을 존중하는 `graceful_timeout`으로 무중단 배포를 달성합니다.

## 연습문제

1. 본문의 멀티 스테이지 `Dockerfile`을 작성해 빌드한 뒤, 단일 스테이지 빌드 이미지와 용량(`docker images`) 및 실행 사용자(`docker exec api id`)를 비교해 보세요.
2. `docker-compose.yml`에서 Redis 컨테이너를 일시 중지(`docker compose stop redis`)했을 때 `/health`는 `200 OK`를 유지하고 `/ready`는 `503 Service Unavailable`을 반환하는지 확인하세요.
3. 5초 대기 후 응답하는 `/slow` 엔드포인트를 만들고, 요청 직후 `docker stop --time 15 api`로 `SIGTERM`을 보내 해당 요청이 끊기지 않고 정상 `200 OK`로 완료되는지 검증하세요.
4. `gunicorn_conf.py`에서 `max_requests`와 `max_requests_jitter`를 동시에 설정해야 하는 이유를 설명해 보세요.

---

[◀ 이전: 16장. 로깅, 관측 가능성 및 성능 최적화](ch16-로깅_관측가능성_성능.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: AI 서빙 API ▶](ch18-실전프로젝트_AI서빙API.md)
