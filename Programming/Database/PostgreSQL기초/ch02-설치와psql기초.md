# 2장. 설치와 psql 기초

[◀ 이전: 1장. PostgreSQL 소개와 아키텍처](ch01-PostgreSQL소개와아키텍처.md) | [📖 목차](00-목차.md) | [다음: 3장. 데이터 타입과 테이블 설계 ▶](ch03-데이터타입과테이블설계.md)

---

PostgreSQL을 제대로 배우려면 직접 쿼리를 실행하고, 메타 정보를 조회하며, 실행 계획을 확인하는 손에 익은 도구가 필요합니다. 이 장에서는 **Docker Compose와 로컬 환경**에 PostgreSQL 16/17을 설치하고, 연결 문자열과 `pg_isready`로 상태를 점검한 뒤, 실무 필수 CLI 도구인 `psql`을 자유자재로 다루는 방법을 익힙니다.

## 2.1 Docker로 빠르게 실습 환경 구축하기

가장 깔끔하고 재현 가능한 방법은 Docker를 사용하는 것입니다. 프로젝트 디렉터리에 `compose.yaml` 파일을 작성해 두면 언제든 동일한 버전과 로캘(Locale)의 실습 DB를 띄울 수 있습니다.

```yaml
# compose.yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: pg-shopdb
    restart: unless-stopped
    environment:
      POSTGRES_DB: shopdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: app_password_123!
      TZ: Asia/Seoul
      POSTGRES_INITDB_ARGS: "--encoding=UTF8 --locale=C.UTF-8"
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d shopdb"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

> [!TIP]
> 실무와 동일한 안정성 검증을 위해 `postgres:16-alpine`이나 `postgres:17-alpine`처럼 메이저 버전을 고정하세요. `latest` 태그는 어느 날 예고 없이 메이저 버전이 바뀌어 기존 데이터 볼륨과 호환되지 않을 수 있습니다.

컨테이너를 시작하고 상태를 확인합니다.

```bash
docker compose up -d
docker compose ps
```

**예상 출력:**

```text
NAME        IMAGE                COMMAND                  SERVICE    STATUS                   PORTS
pg-shopdb   postgres:17-alpine   "docker-entrypoint.s…"   postgres   Up 12 seconds (healthy)  0.0.0.0:5432->5432/tcp
```

## 2.2 로컬 설치 방법 요약

컨테이너 대신 OS에 직접 설치할 수도 있습니다.

- **macOS (Homebrew)**
  ```bash
  brew install postgresql@17
  brew services start postgresql@17
  ```
- **Ubuntu / Debian**
  ```bash
  sudo apt update && sudo apt install -y postgresql postgresql-client
  sudo systemctl status postgresql
  ```
- **Windows**
  - [EDB PostgreSQL Installer](https://www.postgresql.org/download/windows/) 또는 `winget install PostgreSQL.PostgreSQL.17` 사용
  - 클라이언트 도구(`psql`)만 필요하다면 `psql` 경로를 `PATH` 환경 변수에 추가합니다.

## 2.3 연결 상태 점검 (`pg_isready`)과 연결 문자열

애플리케이션 배포 스크립트나 컨테이너 초기화 시에는 단순히 포트가 열렸는지 확인하는 것보다 `pg_isready`를 쓰는 것이 정확합니다.

```bash
# 컨테이너 내부에서 확인
docker exec pg-shopdb pg_isready -h localhost -p 5432 -U appuser -d shopdb

# 로컬에 postgresql-client가 설치된 경우
pg_isready -h 127.0.0.1 -p 5432 -U appuser -d shopdb
```

**예상 출력:**

```text
127.0.0.1:5432 - accepting connections
```

종료 코드(Exit Code)는 다음과 같이 해석합니다.
- `0`: 정상적으로 연결 수신 중
- `1`: 서버가 기동 중이거나 종료 중이라 연결 거부
- `2`: 서버 응답 없음
- `3`: 시도 자체 실패(잘못된 인자 등)

### 표준 연결 문자열(URI)과 환경 변수

PostgreSQL 생태계(`psql`, `psycopg`, `pg`, Spring, SQLAlchemy 등)는 모두 다음 URI 형식을 표준으로 사용합니다.

```text
postgresql://[user[:password]@][host][:port][/dbname][?param1=value1&...]
```

실제 예시:

```bash
# 기본 연결 문자열
postgresql://appuser:app_password_123!@127.0.0.1:5432/shopdb

# 운영 환경: TLS 필수 + 타임아웃 지정
postgresql://appuser@db.example.com:5432/shopdb?sslmode=verify-full&connect_timeout=5&application_name=order-api
```

> [!WARNING]
> 비밀번호가 포함된 연결 문자열을 Git 저장소에 커밋하거나 셸 히스토리에 남기지 마세요. 대신 `PGPASSWORD`, `.pgpass` 파일(권한 `0600`), 또는 환경 변수 `DATABASE_URL`을 사용하세요.

자주 쓰는 `libpq` 표준 환경 변수:

| 환경 변수 | 의미 | 예시 |
| :--- | :--- | :--- |
| `PGHOST` | 서버 호스트 | `127.0.0.1` |
| `PGPORT` | 포트 번호 | `5432` |
| `PGDATABASE` | 기본 데이터베이스 | `shopdb` |
| `PGUSER` | 접속 사용자(Role) | `appuser` |
| `PGSSLMODE` | TLS 모드 | `require`, `verify-full` |

## 2.4 `psql` 시작하기

Docker 환경에서 `psql`로 접속합니다.

```bash
docker exec -it pg-shopdb psql -U appuser -d shopdb
```

로컬 `psql` 클라이언트가 있다면 다음처럼 URI로 바로 접속할 수도 있습니다.

```bash
psql "postgresql://appuser:app_password_123!@127.0.0.1:5432/shopdb"
```

접속하면 다음과 같은 프롬프트가 표시됩니다.

```text
psql (17.2)
Type "help" for help.

shopdb=>
```

프롬프트 끝의 기호가 `=>`이면 일반 사용자, `=#`이면 슈퍼유저(`postgres`)임을 의미합니다.

## 2.5 실무 필수 `psql` 메타 명령어

`psql`에서 백슬래시(`\`)로 시작하는 명령은 SQL이 아닌 `psql` 자체 명령어입니다. 끝에는 세미콜론(`;`)을 붙이지 않습니다.

| 메타 명령어 | 설명 | 비고 |
| :--- | :--- | :--- |
| `\l` / `\l+` | 데이터베이스 목록 조회 | `+`는 크기·인코딩 등 상세 정보 |
| `\c dbname` | 다른 데이터베이스로 전환 | 예: `\c postgres` |
| `\dn` | 스키마(Schema) 목록 조회 | 기본은 `public` |
| `\dt` / `\dt+` | 현재 `search_path`의 테이블 목록 | `\dt *.*`로 전체 스키마 확인 |
| `\d table_name` | 테이블 컬럼, 타입, 인덱스, 제약조건 상세 | 가장 많이 쓰는 명령어 |
| `\d+ table_name` | `\d` + 저장 크기, 압축, 컬럼 설명 | |
| `\di` | 인덱스 목록 조회 | |
| `\df` / `\dv` | 함수 목록 / 뷰 목록 | |
| `\du` | 사용자(Role) 및 권한 속성 조회 | |
| `\x auto` | 컬럼이 많을 때 자동으로 세로 확장 출력 | 가독성 대폭 향상 |
| `\timing on` | 모든 쿼리의 실행 시간(ms) 표시 | 성능 확인 필수 |
| `\i path/to/file.sql` | SQL 파일 실행 | |
| `\e` | 기본 에디터에서 직전 쿼리 편집 후 실행 | 긴 쿼리 작성 시 편리 |
| `\watch 2` | 직전 쿼리를 2초마다 반복 실행 | 실시간 모니터링 |
| `\q` | `psql` 종료 | `Ctrl+D`도 동일 |

### 비대화형(스크립트/CI) 실행 옵션

자동화 스크립트에서는 다음 옵션을 조합해 사용하세요.

```bash
# 단일 쿼리를 헤더 없이 값만 출력하고, 에러 발생 시 즉시 종료
psql -U appuser -d shopdb -v ON_ERROR_STOP=1 -Atc "SELECT current_database(), now();"

# SQL 파일 전체를 단일 트랜잭션으로 실행
psql -U appuser -d shopdb -v ON_ERROR_STOP=1 --single-transaction -f init.sql
```

> [!IMPORTANT]
> 기본적으로 `psql -f script.sql`은 중간 구문에서 에러가 나도 계속 다음 줄을 실행합니다. CI/CD나 마이그레이션 스크립트에서는 반드시 **`-v ON_ERROR_STOP=1`**을 붙이세요.

## 2.6 `~/.psqlrc`로 `psql` 생산성 높이기

홈 디렉터리에 `.psqlrc` 파일을 만들어 두면 `psql` 실행 시 자동으로 보기 좋은 설정이 적용됩니다.

```sql
-- ~/.psqlrc
\set QUIET 1

-- NULL 값을 눈으로 명확히 구분
\pset null '∅'

-- 실행 시간 항상 표시
\timing on

-- 컬럼이 많으면 자동으로 세로(Expanded) 보기
\x auto

-- 명령어 대문자 자동 완성
\set COMP_KEYWORD_CASE upper

-- DB명·사용자·트랜잭션 상태 표시 (%x: 트랜잭션 중이면 *, 에러 상태면 !)
\set PROMPT1 '%n@%/%R%x%# '

-- 히스토리 파일 데이터베이스별 분리
\set HISTFILE ~/.psql_history- :DBNAME
\set HISTSIZE 5000

\unset QUIET
```

`PROMPT1`의 `%x`는 트랜잭션을 열어 두고(`BEGIN;`) 실수로 방치하는 일을 막아 주는 실무 꿀팁입니다. 트랜잭션 안에서는 `appuser@shopdb=*>`처럼 별표가 표시됩니다.

## 요약

- Docker Compose로 `postgres:17-alpine`(또는 `16`) 버전을 고정하고 `healthcheck`에 `pg_isready`를 연결하면 재현 가능한 실습 환경을 쉽게 구성할 수 있습니다.
- 표준 연결 URI(`postgresql://...`)와 `PG*` 환경 변수는 `psql`뿐 아니라 모든 언어 드라이버에서 공통으로 사용됩니다.
- `\d`, `\dt+`, `\x auto`, `\timing on`, `\watch`는 매일 쓰게 되는 `psql` 핵심 명령입니다.
- 자동화 스크립트에서는 반드시 `-v ON_ERROR_STOP=1`을 지정해 실패를 즉시 감지해야 합니다.

## 연습문제

1. `compose.yaml`을 이용해 PostgreSQL 17 컨테이너를 띄우고, `pg_isready`로 연결 가능 상태와 종료 코드 `0`을 확인해 보세요.
2. `psql`에 접속해 `\timing on`과 `\x auto`를 켠 뒤 `SELECT * FROM pg_stat_database;`를 실행해 세로 확장 출력 결과를 확인해 보세요.
3. `psql -v ON_ERROR_STOP=1 -Atc "SELECT current_user, current_database();"` 명령을 실행해 출력 형식이 대화형 모드와 어떻게 다른지 비교해 보세요.
4. `~/.psqlrc`에 `\pset null '∅'`와 `%x`가 포함된 프롬프트를 적용하고, `BEGIN; SELECT NULL;` 실행 후 프롬프트 모양과 `NULL` 표시가 어떻게 바뀌는지 확인해 보세요.

---

[◀ 이전: 1장. PostgreSQL 소개와 아키텍처](ch01-PostgreSQL소개와아키텍처.md) | [📖 목차](00-목차.md) | [다음: 3장. 데이터 타입과 테이블 설계 ▶](ch03-데이터타입과테이블설계.md)
