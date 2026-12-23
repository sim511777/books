# 10장. 실전 Compose 스택

[◀ 이전: 9장. Docker Compose 기초](ch09-DockerCompose기초.md) | [📖 목차](00-목차.md) | [다음: 11장. 레지스트리와 이미지 배포 ▶](ch11-레지스트리와이미지배포.md)

---

이번 장에서는 앞서 배운 이미지 빌드, 볼륨, 네트워크, Docker Compose 기초를 하나로 묶어 **실제 서비스와 유사한 4계층 풀 스택(Nginx + FastAPI + PostgreSQL + Redis)**을 구축합니다.

단순히 띄우는 것에 그치지 않고 네트워크 격리, 프로덕션과 개발 환경 분리(`compose.override.yaml`), 최신 **Compose Watch 모드**(`develop.watch`)로 빠른 개발 루프를 만드는 방법까지 단계별로 완성합니다.

---

## 1. 아키텍처와 디렉터리 구조

### 네트워크 격리 설계

외부 트래픽은 오직 **Nginx 리버스 프록시**만 통과합니다. API 서버는 두 네트워크(`frontend`, `backend`)에 모두 연결되어 요청을 받아 처리하며, 데이터베이스(PostgreSQL)와 캐시(Redis)는 `backend` 네트워크에만 배치해 외부 접근을 원천 차단합니다.

```mermaid
flowchart LR
    User["클라이언트 (브라우저/curl)"] -->|"127.0.0.1:8080"| Nginx["Nginx<br/>(리버스 프록시)"]
    subgraph Frontend["frontend 네트워크"]
        Nginx -->|"http://api:8000"| API["FastAPI<br/>(Web API)"]
    end
    subgraph Backend["backend 네트워크 (internal)"]
        API -->|"db:5432"| DB[("PostgreSQL 16")]
        API -->|"redis:6379"| Redis[("Redis 7")]
    end
```

### 프로젝트 디렉터리 구조

```text
fullstack-compose/
├── compose.yaml               # 공통/프로덕션 기준 스택 정의
├── compose.override.yaml      # 로컬 개발 환경 자동 오버라이드
├── .env.example               # 환경 변수 템플릿
├── .env                       # 로컬 비밀값 (.gitignore 등록)
├── nginx/
│   └── default.conf           # 리버스 프록시 설정
├── db/
│   └── init.sql               # 최초 기동 시 테이블 생성 스크립트
└── api/
    ├── Dockerfile
    ├── .dockerignore
    ├── requirements.txt
    └── main.py
```

---

## 2. 애플리케이션 구성 파일 작성

### 환경 변수 (`.env.example` 및 `.env`)

```dotenv
POSTGRES_DB=taskdb
POSTGRES_USER=taskuser
POSTGRES_PASSWORD=local_dev_password_123
REDIS_URL=redis://redis:6379/0
WEB_PORT=8080
```

### PostgreSQL 초기화 스크립트 (`db/init.sql`)

```sql
CREATE TABLE IF NOT EXISTS items (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO items (title)
VALUES ('Docker Compose 스택 구축 완료'), ('Redis 캐시 연동 테스트')
ON CONFLICT DO NOTHING;
```

### FastAPI 서버 (`api/requirements.txt`, `api/Dockerfile`, `api/main.py`)

`api/requirements.txt`:

```text
fastapi==0.115.6
uvicorn[standard]==0.34.0
psycopg[binary]==3.2.4
redis==5.2.1
```

`api/Dockerfile`:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

RUN useradd --create-home appuser
COPY . .
USER appuser

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`api/main.py`:

```python
import json
import os
import psycopg
import redis
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Compose Fullstack API")

DATABASE_URL = os.environ["DATABASE_URL"]
REDIS_URL = os.environ.get("REDIS_URL", "redis://redis:6379/0")
CACHE_KEY = "items:all"

rds = redis.from_url(REDIS_URL, decode_responses=True)


class ItemCreate(BaseModel):
    title: str


@app.get("/health")
def health():
    with psycopg.connect(DATABASE_URL) as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT 1")
    rds.ping()
    return {"status": "ok"}


@app.get("/api/items")
def list_items():
    cached = rds.get(CACHE_KEY)
    if cached:
        return {"source": "redis-cache", "items": json.loads(cached)}

    with psycopg.connect(DATABASE_URL) as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT id, title, created_at FROM items ORDER BY id DESC")
            rows = [
                {"id": r[0], "title": r[1], "created_at": r[2].isoformat()}
                for r in cur.fetchall()
            ]

    rds.setex(CACHE_KEY, 30, json.dumps(rows))
    return {"source": "postgresql", "items": rows}


@app.post("/api/items", status_code=201)
def create_item(item: ItemCreate):
    with psycopg.connect(DATABASE_URL) as conn:
        with conn.cursor() as cur:
            cur.execute(
                "INSERT INTO items (title) VALUES (%s) RETURNING id, title, created_at",
                (item.title,),
            )
            r = cur.fetchone()
        conn.commit()

    rds.delete(CACHE_KEY)
    return {"id": r[0], "title": r[1], "created_at": r[2].isoformat()}
```

### Nginx 리버스 프록시 (`nginx/default.conf`)

```nginx
upstream api_backend {
    server api:8000;
}

server {
    listen 80;
    server_name _;

    location /api/ {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /health {
        proxy_pass http://api_backend/health;
    }

    location / {
        default_type text/plain;
        return 200 "Compose Fullstack Gateway OK\n";
    }
}
```

---

## 3. 공통/프로덕션 `compose.yaml`

`compose.yaml`은 **외부 포트 노출을 최소화하고 헬스체크·네트워크 격리·데이터 영속성**을 모두 갖춘 기준 설정으로 작성합니다.

```yaml
name: fullstack-demo

services:
  nginx:
    image: nginx:1.27-alpine
    ports:
      - "${WEB_PORT:-8080}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      api:
        condition: service_healthy
    networks:
      - frontend
    restart: unless-stopped

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
      REDIS_URL: ${REDIS_URL}
    expose:
      - "8000"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 10s
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - frontend
      - backend
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:?POSTGRES_DB required}
      POSTGRES_USER: ${POSTGRES_USER:?POSTGRES_USER required}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?POSTGRES_PASSWORD required}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    networks:
      - backend
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend
    restart: unless-stopped

volumes:
  pgdata:
  redisdata:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
```

---

## 4. 개발 환경 오버라이드: `compose.override.yaml`

Docker Compose는 `docker compose up`을 실행할 때 같은 폴더의 **`compose.override.yaml`을 자동으로 찾아 `compose.yaml`에 병합**합니다. 이를 활용하면 프로덕션 설정 파일을 건드리지 않고도 로컬 개발 편의 기능을 깔끔하게 분리할 수 있습니다.

- `api`에 `--reload` 옵션을 붙여 코드 변경 시 자동 재시작
- 로컬 DB 클라이언트로 접속할 수 있도록 `127.0.0.1:5432` 바인딩 개방
- `develop.watch` 설정으로 **Compose Watch 모드** 활성화

```yaml
services:
  api:
    command: ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
    environment:
      LOG_LEVEL: debug
    develop:
      watch:
        - action: sync
          path: ./api
          target: /app
          ignore:
            - __pycache__/
            - "*.pyc"
        - action: rebuild
          path: ./api/requirements.txt

  db:
    ports:
      - "127.0.0.1:5432:5432"
```

> [!TIP]
> `compose.override.yaml` 없이 **순수 프로덕션 구성으로 실행·검증**하고 싶다면 `-f` 옵션을 명시합니다.
> ```bash
> docker compose -f compose.yaml up -d --build
> ```
> 반대로 운영 전용 오버라이드를 따로 둔다면 다음과 같이 여러 파일을 순서대로 병합합니다.
> ```bash
> docker compose -f compose.yaml -f compose.prod.yaml up -d
> ```

---

## 5. Compose Watch 모드 (`docker compose watch`)

Bind Mount(`- ./api:/app`)는 편리하지만 Windows/macOS에서 파일 I/O가 느려지거나, 의존성 파일(`requirements.txt`, `package.json`)이 바뀌어도 이미지를 다시 빌드하지 못하는 한계가 있습니다. **Compose Watch**는 변경된 파일 종류에 따라 세 가지 액션을 자동으로 수행합니다.

| `action` | 동작 | 적합한 대상 |
| :--- | :--- | :--- |
| **`sync`** | 호스트 변경 파일을 컨테이너 내부로 즉시 동기화 | 소스 코드(`*.py`, `*.ts`, `*.html`) |
| **`sync+restart`** | 파일 동기화 후 해당 컨테이너 자동 재시작 | 핫 리로드가 없는 설정 파일, Nginx 설정 |
| **`rebuild`** | 이미지를 다시 빌드하고 컨테이너 교체 | `requirements.txt`, `package.json`, `Dockerfile` |

### 스택 실행 및 Watch 모드 시작

```bash
# 전체 스택 실행 및 이미지 빌드
docker compose up -d --build

# Watch 모드 실행 (포그라운드에서 파일 변경 감지)
docker compose watch
```

Watch 모드 출력 예시:

```text
[+] Running 0/1
 ⠙ api Watching for changes...
Syncing "api" after changes were detected...
```

이제 `api/main.py`를 수정해 저장하면 이미지 재빌드 없이 컨테이너 내부 `/app/main.py`가 갱신되고 Uvicorn `--reload`가 즉시 반영합니다. `api/requirements.txt`를 수정하면 자동으로 `api` 이미지를 재빌드해 교체합니다.

---

## 6. 동작 검증 및 캐시 테스트

스택이 모두 `healthy` 상태인지 확인한 뒤 API와 Redis 캐시 동작을 테스트합니다.

```bash
# 상태 확인
docker compose ps

# 1) 첫 번째 GET 요청 (DB 조회 → Redis 캐시 저장)
curl -s http://127.0.0.1:8080/api/items

# 2) 두 번째 GET 요청 (Redis 캐시 히트)
curl -s http://127.0.0.1:8080/api/items

# 3) 새 항목 추가 (DB 저장 + 캐시 무효화)
curl -s -X POST http://127.0.0.1:8080/api/items \
  -H "Content-Type: application/json" \
  -d '{"title": "Watch 모드 검증"}'

# 4) 다시 조회 (postgresql에서 최신 목록 반환)
curl -s http://127.0.0.1:8080/api/items
```

예상 응답 흐름:

```json
{"source":"postgresql","items":[{"id":2,"title":"Redis 캐시 연동 테스트",...},{"id":1,"title":"Docker Compose 스택 구축 완료",...}]}
{"source":"redis-cache","items":[{"id":2,"title":"Redis 캐시 연동 테스트",...},{"id":1,"title":"Docker Compose 스택 구축 완료",...}]}
{"id":3,"title":"Watch 모드 검증",...}
{"source":"postgresql","items":[{"id":3,"title":"Watch 모드 검증",...},...]}
```

---

## 7. 흔한 실수와 트러블슈팅

| 증상 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| Nginx 접속 시 `502 Bad Gateway` | `api` 컨테이너가 아직 준비되지 않았거나 `nginx/default.conf`의 upstream 이름이 다름 | `docker compose logs api` 확인 및 `upstream`의 `api:8000`이 Compose 서비스명/포트와 일치하는지 점검 |
| `db/init.sql` 수정 후 반영되지 않음 | `postgres` 초기화 스크립트는 **데이터 볼륨이 비어 있을 때 최초 1회만** 실행됨 | 개발 환경에서는 `docker compose down -v` 후 재기동 (운영 DB는 별도 마이그레이션 도구 사용) |
| `db` 컨테이너에 외부 패키지 설치 불가 | `backend` 네트워크에 `internal: true`가 설정되어 외부 egress 차단됨 | 의도된 보안 동작! 패키지 설치나 이미지 빌드는 `Dockerfile` 빌드 시점에 끝내기 |
| Watch 모드가 동작하지 않음 | Docker Compose 버전이 낮음 (`v2.22.0` 이상 필요) | `docker compose version`으로 확인 후 Docker Desktop/CLI 업데이트 |

---

## 요약

- 실전 멀티 컨테이너 스택은 `frontend` / `backend (internal)` **네트워크 분리**로 DB·캐시의 외부 노출을 원천 차단합니다.
- `compose.yaml`에는 공통·프로덕션 기준을 담고, **`compose.override.yaml`**에 로컬 포트·리로드·Watch 설정을 분리합니다.
- `docker compose watch`의 `sync`, `sync+restart`, `rebuild` 액션을 사용하면 빠른 개발 루프와 의존성 자동 재빌드를 동시에 얻을 수 있습니다.
- `docker compose -f compose.yaml up -d`로 언제든 개발 오버라이드 없는 순수 구성을 검증할 수 있습니다.

---

## 연습문제

1. `nginx/default.conf`를 수정했을 때 자동으로 동기화 및 재시작되도록 `compose.override.yaml`의 `nginx` 서비스에 `develop.watch` (`action: sync+restart`)를 추가하세요.
2. `compose.yaml`에 `LOG_LEVEL: info`를 넣고, `compose.override.yaml`에 `LOG_LEVEL: debug`를 넣어 `docker compose config`와 `docker compose -f compose.yaml config`의 차이를 확인하세요.
3. `redis` 컨테이너를 잠시 중지(`docker compose stop redis`)한 상태에서 `GET /health`가 어떻게 응답하는지 확인한 뒤, 다시 시작(`docker compose start redis`)해 자동 복구되는지 점검하세요.
4. `compose.yaml`의 `db`와 `redis`에 로그가 무한정 쌓이지 않도록 `logging: { driver: json-file, options: { max-size: "10m", max-file: "3" } }` 설정을 추가해 보세요.

---

[◀ 이전: 9장. Docker Compose 기초](ch09-DockerCompose기초.md) | [📖 목차](00-목차.md) | [다음: 11장. 레지스트리와 이미지 배포 ▶](ch11-레지스트리와이미지배포.md)
