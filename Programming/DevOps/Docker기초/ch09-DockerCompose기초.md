# 9장. Docker Compose 기초

[◀ 이전: 8장. 네트워크 기초](ch08-네트워크기초.md) | [📖 목차](00-목차.md) | [다음: 10장. 실전 Compose 스택 ▶](ch10-실전Compose스택.md)

---

애플리케이션이 웹 서버, API 서버, 데이터베이스, 캐시, 백그라운드 워커로 늘어나면 매번 긴 `docker run` 명령어를 여러 번 입력하기가 매우 번거롭습니다. 옵션 하나만 빠져도 네트워크가 끊기거나 환경 변수가 누락되는 실수가 반복됩니다.

**Docker Compose**는 여러 컨테이너로 구성된 애플리케이션의 모든 설정(서비스, 네트워크, 볼륨, 환경 변수, 의존성)을 **단일 YAML 파일(`compose.yaml`)**에 선언적으로 정의하고, 명령어 한 줄로 전체 스택을 생성·실행·중지·정리하는 도구입니다.

---

## 1. Docker Compose v2 핵심 변화

과거 Python 기반의 독립 바이너리였던 v1(`docker-compose`)은 지원이 종료되었습니다. 현재는 Go로 재작성된 **Docker Compose v2**가 Docker CLI의 공식 플러그인(`docker compose`, 하이픈 없음)으로 통합되어 있습니다.

| 항목 | Compose v1 (구버전) | Compose v2 (표준) |
| :--- | :--- | :--- |
| 실행 명령어 | `docker-compose` (하이픈 있음) | `docker compose` (공백) |
| 권장 파일명 | `docker-compose.yml` | **`compose.yaml`** (하위 호환으로 기존 이름도 인식) |
| `version:` 필드 | `version: "3.8"` 필수 | **불필요(폐지됨)** — 작성 시 경고 출력 |
| 스펙 표준 | 버전별 문법 분기 | 통합 **Compose Specification** |

버전 확인:

```bash
docker compose version
```

출력 예시:

```text
Docker Compose version v2.32.4
```

---

## 2. `compose.yaml` 기본 구조

Compose 파일의 최상위 핵심 키는 크게 `services`, `networks`, `volumes` 세 가지입니다. (필요에 따라 `configs`, `secrets`를 추가합니다.)

```yaml
services:
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      APP_ENV: ${APP_ENV:-development}
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    depends_on:
      db:
        condition: service_healthy
    networks:
      - app-net
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
    networks:
      - app-net

volumes:
  pgdata:

networks:
  app-net:
    driver: bridge
```

### 자주 쓰는 서비스 속성 정리

- **`image` / `build`**: 레지스트리에서 가져올 이미지 또는 로컬 `Dockerfile` 빌드 설정을 지정합니다.
- **`ports` vs `expose`**:
  - `ports`: 호스트와 컨테이너를 연결해 외부에서 접속할 수 있게 합니다(`"127.0.0.1:8000:8000"`).
  - `expose`: 호스트에는 열지 않고, 같은 Compose 네트워크의 다른 컨테이너에 사용하는 포트만 문서화·선언합니다.
- **`environment` / `env_file`**: 컨테이너 내부에 주입할 환경 변수를 지정합니다.
- **`volumes`**: Named Volume이나 Bind Mount를 연결합니다. Named Volume은 최상위 `volumes:`에 반드시 선언해야 합니다.
- **`restart`**: 재시작 정책(`no`, `always`, `on-failure`, `unless-stopped`)을 지정합니다.

> [!NOTE]
> `networks:`를 별도로 적지 않아도 Compose는 `<프로젝트명>_default`라는 **사용자 정의 브리지 네트워크**를 자동 생성하고 모든 서비스를 연결합니다. 따라서 Compose 안에서는 별도 설정 없이도 서비스 이름(`db`, `api`)으로 DNS 통신이 됩니다.

---

## 3. 시작 순서 제어: `depends_on`과 `service_healthy`

입문자가 가장 자주 겪는 장애는 **API 서버가 DB보다 먼저 준비 완료를 시도하다가 `Connection refused`로 죽는 현상**입니다.

단순히 다음과 같이 쓰면:

```yaml
depends_on:
  - db
```

Compose는 **`db` 컨테이너 프로세스가 시작(started)되는 것만** 기다리고 곧바로 `api`를 실행합니다. PostgreSQL이 내부 데이터를 초기화하고 실제 포트 `5432`에서 접속을 받을 준비가 끝났는지는 확인하지 않습니다.

### 해결책: `healthcheck` + `condition: service_healthy`

```mermaid
flowchart LR
    DBStart["db 컨테이너 시작"] --> HC{"healthcheck<br/>pg_isready 통과?"}
    HC -->|"재시도 (5s 간격)"| HC
    HC -->|"healthy 상태 전환"| APIStart["api 컨테이너 시작"]
    Migrate["migrate 서비스<br/>(일회성 마이그레이션)"] -->|"service_completed_successfully"| APIStart
```

`condition`에서 자주 사용하는 세 가지 값은 다음과 같습니다.

| `condition` 값 | 의미 | 대표 사용 사례 |
| :--- | :--- | :--- |
| `service_started` | 컨테이너 시작 직후 진행 (기본값) | 상태 확인이 필요 없는 단순 의존성 |
| `service_healthy` | `healthcheck`가 정상(healthy)이 될 때까지 대기 | DB, Redis, 메시지 브로커 |
| `service_completed_successfully` | 컨테이너가 종료 코드 `0`으로 완료될 때까지 대기 | DB 마이그레이션, 초기 시드 스크립트 |

> [!WARNING]
> **최소 이미지에서의 `healthcheck` 도구 누락 주의**
> `alpine`이나 `slim` 기반 이미지에는 `curl`이 설치되어 있지 않은 경우가 많습니다. `healthcheck` 명령으로 `curl`을 썼다면 컨테이너가 영원히 `unhealthy` 상태에 빠집니다. PostgreSQL은 `pg_isready`, Redis는 `redis-cli ping`, Python 앱은 `python -c "import urllib.request; ..."`처럼 이미지에 이미 들어 있는 도구를 우선 사용하세요.

---

## 4. `.env` 파일과 환경 변수 관리

설정값과 비밀번호를 `compose.yaml`에 직접 하드코딩하지 말고 `.env` 파일로 분리합니다. Compose는 `compose.yaml`과 같은 디렉터리의 `.env` 파일을 **자동으로 읽어 변수 치환**에 사용합니다.

### `.env.example` (Git에 커밋)

```dotenv
APP_ENV=development
POSTGRES_USER=appuser
POSTGRES_PASSWORD=change_me_in_local_env
POSTGRES_DB=appdb
API_PORT=8000
```

실제 `.env` 파일은 `.gitignore`에 반드시 추가합니다.

### 변수 치환 문법

Compose YAML 안에서 강력한 기본값/필수값 문법을 사용할 수 있습니다.

- `${VAR:-default}`: `VAR`가 설정되지 않았거나 **빈 문자열**이면 `default` 사용
- `${VAR-default}`: `VAR`가 **설정되지 않았을 때만** `default` 사용
- `${VAR:?에러 메시지}`: `VAR`가 없거나 비어 있으면 **에러를 내고 즉시 중단** (운영 비밀값 누락 방지에 매우 유용)

### `.env` vs `env_file` 차이

많은 분이 이 둘을 헷갈립니다.

- **프로젝트 루트의 `.env`**: `compose.yaml` 내부의 `${VAR}` 치환에 사용됩니다. 컨테이너 안으로 자동 주입되지 않습니다.
- **서비스의 `env_file:`**: 지정한 파일의 모든 `KEY=VALUE`를 **해당 컨테이너의 환경 변수**로 주입합니다.

```yaml
services:
  api:
    image: my-api:1.0
    env_file:
      - .env.api
```

> [!TIP]
> 치환 결과가 의도대로 되었는지 실행 전에 `docker compose config` 명령으로 항상 검증하세요. 모든 변수가 대입되고 병합된 최종 YAML을 확인할 수 있습니다.

---

## 5. `profiles`로 선택적 서비스 제어

개발할 때만 필요한 DB 관리 도구(pgAdmin, Adminer)나 디버깅 컨테이너를 매번 `up` 할 때마다 띄울 필요는 없습니다. `profiles`를 지정하면 평소에는 비활성화하고, 필요할 때만 골라서 실행할 수 있습니다.

```yaml
services:
  db:
    image: postgres:16-alpine
    # profiles가 없으면 항상 실행

  adminer:
    image: adminer:4
    ports:
      - "127.0.0.1:8088:8080"
    profiles:
      - tools
      - debug

  mock-smtp:
    image: axllent/mailpit:latest
    ports:
      - "127.0.0.1:8025:8025"
    profiles:
      - debug
```

실행 방법:

```bash
# 기본 서비스(db)만 실행
docker compose up -d

# tools 프로필 서비스(adminer)까지 함께 실행
docker compose --profile tools up -d

# 여러 프로필 동시 활성화
docker compose --profile tools --profile debug up -d
```

환경 변수 `COMPOSE_PROFILES=tools`를 `.env`나 셸에 설정해 두고 사용할 수도 있습니다.

---

## 6. 핵심 Compose CLI 명령어

```bash
# 전체 스택 백그라운드 실행 (필요시 이미지 빌드)
docker compose up -d --build

# 실행 상태 및 헬스체크 확인
docker compose ps

# 로그 실시간 확인 (특정 서비스만, 최근 50줄)
docker compose logs -f --tail=50 api

# 실행 중인 컨테이너 안에서 셸 열기
docker compose exec api sh

# 일회성 명령 실행 후 컨테이너 자동 삭제 (마이그레이션, 테스트 등)
docker compose run --rm api pytest

# 최종 병합/치환된 Compose 설정 확인
docker compose config

# 컨테이너와 네트워크만 중지·삭제 (Named Volume 보존)
docker compose down

# 주의: Named Volume과 고아 컨테이너까지 모두 삭제!
docker compose down -v --remove-orphans
```

`docker compose ps` 출력 예시:

```text
NAME           IMAGE                COMMAND                  SERVICE   CREATED          STATUS                    PORTS
demo-api-1     demo-api             "uvicorn main:app ..."   api       42 seconds ago   Up 34 seconds             127.0.0.1:8000->8000/tcp
demo-db-1      postgres:16-alpine   "docker-entrypoint.s…"   db        42 seconds ago   Up 41 seconds (healthy)   5432/tcp
```

---

## 7. 모범 사례와 흔한 실수

- **프로젝트 이름 충돌 방지**: Compose는 기본 프로젝트명으로 폴더 이름을 사용합니다. 같은 이름의 폴더가 여러 곳에 있다면 최상단에 `name: my-shop`을 명시하거나 `docker compose -p my-shop up -d`로 격리하세요.
- **이미지 태그 고정**: `postgres:latest` 대신 `postgres:16-alpine`처럼 메이저 버전을 고정해 예기치 않은 호환성 깨짐을 방지합니다.
- **데이터 손실 방지**: DB 초기화가 목적이 아니라면 `docker compose down -v`를 무심코 습관화하지 마세요. Named Volume이 영구 삭제됩니다.
- **`secrets` 활용 고려**: 프로덕션 환경에서는 환경 변수로 비밀번호를 노출하기보다 Docker `secrets`나 외부 시크릿 매니저를 검토합니다.

---

## 요약

- Docker Compose v2는 **`docker compose`** 명령어와 `version:` 없는 **`compose.yaml`**을 표준으로 사용합니다.
- `services`, `networks`, `volumes`를 선언적으로 관리하며, 기본 사용자 정의 브리지 네트워크를 통해 서비스 이름으로 DNS 통신합니다.
- DB·캐시 준비 완료 대기는 단순 `depends_on`이 아니라 **`healthcheck` + `condition: service_healthy`** 조합으로 구현합니다.
- `.env`는 Compose 파일 내 변수 치환용, `env_file`은 컨테이너 내부 주입용이며, `${VAR:?}` 문법으로 필수 값 누락을 방지합니다.
- `profiles`를 활용하면 개발·디버깅 보조 도구를 선택적으로 실행할 수 있습니다.

---

## 연습문제

1. `redis:7-alpine`과 `nginx:1.27-alpine`으로 구성된 `compose.yaml`을 작성하고, `redis`에 `redis-cli ping` 기반 `healthcheck`를 추가한 뒤 `nginx`가 `service_healthy` 이후에 시작되도록 설정하세요.
2. `.env` 파일에서 `WEB_PORT=8090`을 읽어 `nginx`의 호스트 포트(`127.0.0.1:${WEB_PORT:-8080}:80`)에 매핑되도록 수정하고 `docker compose config`로 치환 결과를 확인하세요.
3. `adminer` 서비스에 `profiles: ["tools"]`를 추가한 뒤 `docker compose up -d`와 `docker compose --profile tools up -d`의 차이를 `docker compose ps`로 비교하세요.
4. `docker compose down`으로 스택을 내렸을 때와 `docker compose down -v`로 내렸을 때 `docker volume ls` 결과가 어떻게 다른지 확인하세요.

---

[◀ 이전: 8장. 네트워크 기초](ch08-네트워크기초.md) | [📖 목차](00-목차.md) | [다음: 10장. 실전 Compose 스택 ▶](ch10-실전Compose스택.md)
