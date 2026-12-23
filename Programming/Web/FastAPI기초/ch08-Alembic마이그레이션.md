# 8장. Alembic 마이그레이션

[◀ 이전: 7장. SQLAlchemy 2 연동](ch07-SQLAlchemy2연동.md) | [📖 목차](00-목차.md) | [다음: 9장. 인증과 JWT 보안 ▶](ch09-인증과JWT보안.md)

개발 초기에는 `Base.metadata.create_all()`만으로 테이블을 손쉽게 생성할 수 있지만, 서비스가 운영 단계에 접어들면 스키마 변경을 안전하게 추적하고 되돌릴 수 있는 **데이터베이스 마이그레이션 도구**가 필수입니다. 이 장에서는 SQLAlchemy 2.0 비동기(async) 환경에 맞춰 **Alembic**을 설정하고, `autogenerate` 활용법, 생성된 스크립트 검토 및 롤백 전략, 멱등(idempotent) 시딩(seeding), 그리고 CI 파이프라인에서의 자동 검증까지 실전 워크플로우를 다룹니다.

---

## 8.1 왜 `create_all()`만으로는 부족한가?

`Base.metadata.create_all()`은 존재하지 않는 테이블만 새로 만들 뿐, 기존 테이블에 컬럼을 추가하거나 타입을 바꾸고 인덱스를 조정하는 작업은 전혀 수행하지 못합니다.

- **변경 이력 부재**: Git으로 애플리케이션 코드를 관리하듯, DB 스키마의 버전과 변경 순서를 코드로 추적해야 합니다.
- **무중단/안전한 롤백**: 배포 직후 문제가 발생했을 때 `downgrade`로 이전 스키마 상태로 복구할 수 있어야 합니다.
- **환경 간 일관성**: 로컬(SQLite/PostgreSQL), 스테이징, 프로덕션 환경이 정확히 동일한 리비전(revision)에 있는지 검증할 수 있습니다.

```mermaid
flowchart LR
    A["SQLAlchemy 모델 수정"] --> B["alembic revision --autogenerate"]
    B --> C["생성된 마이그레이션 스크립트 수동 검토"]
    C --> D["alembic upgrade head (로컬/테스트)"]
    D --> E["CI 검증 (head 일치 & upgrade/downgrade)"]
    E --> F["프로덕션 배포 시 upgrade head"]
```

---

## 8.2 비동기 Alembic 프로젝트 초기화와 설정

SQLAlchemy 2.0 + `asyncpg`(PostgreSQL) 또는 `aiosqlite`(SQLite) 환경에서는 Alembic의 `async` 템플릿을 사용해 초기화합니다.

### 패키지 설치 및 초기화

```bash
pip install alembic asyncpg sqlalchemy[asyncio] pydantic-settings
alembic init -t async alembic
```

명령을 실행하면 다음과 같은 구조가 생성됩니다.

```text
project/
├── alembic.ini
├── alembic/
│   ├── README
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
└── app/
    ├── core/
    │   └── config.py
    ├── db/
    │   ├── base.py
    │   └── session.py
    └── models/
        ├── user.py
        └── post.py
```

### 제약 조건 명명 규칙(`naming_convention`) 설정

제약 조건(Unique, ForeignKey, Index, PrimaryKey)에 일관된 이름 규칙을 지정하지 않으면 DBMS가 임의의 이름을 붙입니다. 나중에 `downgrade`나 `drop_constraint`를 수행할 때 이름을 예측할 수 없어 마이그레이션이 실패하기 쉽습니다. `app/db/base.py`에 `MetaData(naming_convention=...)`를 반드시 정의합니다.

```python
# app/db/base.py
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase

NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    """모든 SQLAlchemy ORM 모델의 공통 기반 클래스."""

    metadata = MetaData(naming_convention=NAMING_CONVENTION)
```

### 모델 패키지 자동 임포트

Alembic의 `autogenerate`는 `Base.metadata`에 **등록된** 모델만 감지합니다. 모델 파일이 임포트되지 않으면 변경 사항이 누락되므로 `app/models/__init__.py`에 모든 모델을 모아 둡니다.

```python
# app/models/__init__.py
from app.models.post import Post
from app.models.user import RefreshToken, Role, User

__all__ = ["User", "Role", "RefreshToken", "Post"]
```

### `alembic.ini` 정리

`alembic.ini`의 `sqlalchemy.url`에는 실제 비밀번호를 커밋하지 않습니다. 빈 값으로 두거나 `env.py`에서 애플리케이션 설정(`Settings.DATABASE_URL`)을 동적으로 주입합니다.

```ini
# alembic.ini (주요 항목)
[alembic]
script_location = alembic
file_template = %%(year)d%%(month).2d%%(day).2d_%%(hour).2d%%(minute).2d_%%(rev)s_%%(slug)s
prepend_sys_path = .
timezone = UTC

# env.py에서 환경 변수(DATABASE_URL)로 덮어씀
sqlalchemy.url =
```

> [!TIP]
> `file_template`에 날짜와 시간을 포함하면 `versions/` 디렉터리에서 파일 목록이 생성 순서대로 정렬되어 변경 이력을 한눈에 파악하기 좋습니다.

### 비동기 `alembic/env.py` 구성

`alembic/env.py`는 `run_migrations_offline()`(SQL 스크립트만 생성)과 `run_migrations_online()`(실제 DB 연결 후 실행) 두 경로를 지원합니다.

```python
# alembic/env.py
import asyncio
from logging.config import fileConfig

from alembic import context
from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config

from app.core.config import settings
from app.db.base import Base
import app.models  # noqa: F401  -- 모든 모델을 Base.metadata에 등록

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# 애플리케이션 설정에서 비동기 DB URL 주입
config.set_main_option("sqlalchemy.url", settings.DATABASE_URL)

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    """DB에 직접 연결하지 않고 SQL 스크립트를 출력하는 오프라인 모드."""
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,
        compare_server_default=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection: Connection) -> None:
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        compare_type=True,
        compare_server_default=True,
        # SQLite에서 ALTER TABLE 한계를 우회하려면 render_as_batch 활성화
        render_as_batch=connection.dialect.name == "sqlite",
    )

    with context.begin_transaction():
        context.run_migrations()


async def run_async_migrations() -> None:
    """비동기 엔진을 생성하고 run_sync로 마이그레이션을 실행."""
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


def run_migrations_online() -> None:
    asyncio.run(run_async_migrations())


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

핵심 옵션을 살펴보면 다음과 같습니다.

- `poolclass=pool.NullPool`: 마이그레이션은 일회성 작업이므로 커넥션 풀을 유지할 필요가 없습니다.
- `compare_type=True`: 컬럼 타입 변경(예: `String(50)` → `String(120)`)까지 감지합니다.
- `compare_server_default=True`: `server_default` 변경 사항을 감지합니다.
- `render_as_batch=connection.dialect.name == "sqlite"`: SQLite는 컬럼 삭제·제약조건 변경 등 `ALTER TABLE` 문법이 제한적이므로, 새 테이블 생성 → 데이터 복사 → 기존 테이블 교체 방식으로 처리합니다.

> [!NOTE]
> `settings.DATABASE_URL`에 `%` 문자가 포함되는 비밀번호(URL 인코딩 결과 등)가 있다면 `ConfigParser` 보간 오류를 피하기 위해 `settings.DATABASE_URL.replace("%", "%%")`로 이스케이프해야 합니다.

---

## 8.3 `autogenerate`로 마이그레이션 생성하기

예제로 `User` 모델과 `Post` 모델이 있다고 가정하고 첫 번째 리비전을 생성합니다.

```bash
alembic revision --autogenerate -m "create users and posts tables"
```

실행 출력 예시:

```text
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.autogenerate.compare] Detected added table 'users'
INFO  [alembic.autogenerate.compare] Detected added index 'ix_users_email' on '('email',)'
INFO  [alembic.autogenerate.compare] Detected added table 'posts'
  Generating /project/alembic/versions/20261223_1945_a1b2c3d4e5f6_create_users_and_posts_tables.py ...  done
```

생성된 파일은 다음과 같은 형태입니다.

```python
# alembic/versions/20261223_1945_a1b2c3d4e5f6_create_users_and_posts_tables.py
"""create users and posts tables

Revision ID: a1b2c3d4e5f6
Revises:
Create Date: 2026-12-23 19:45:00.000000+00:00
"""
from collections.abc import Sequence

import sqlalchemy as sa
from alembic import op

revision: str = "a1b2c3d4e5f6"
down_revision: str | None = None
branch_labels: str | Sequence[str] | None = None
depends_on: str | Sequence[str] | None = None


def upgrade() -> None:
    op.create_table(
        "users",
        sa.Column("id", sa.Integer(), nullable=False),
        sa.Column("email", sa.String(length=255), nullable=False),
        sa.Column("hashed_password", sa.String(length=255), nullable=False),
        sa.Column("is_active", sa.Boolean(), server_default=sa.text("true"), nullable=False),
        sa.Column("created_at", sa.DateTime(timezone=True), server_default=sa.func.now(), nullable=False),
        sa.PrimaryKeyConstraint("id", name=op.f("pk_users")),
    )
    op.create_index(op.f("ix_users_email"), "users", ["email"], unique=True)

    op.create_table(
        "posts",
        sa.Column("id", sa.Integer(), nullable=False),
        sa.Column("title", sa.String(length=200), nullable=False),
        sa.Column("content", sa.Text(), nullable=False),
        sa.Column("author_id", sa.Integer(), nullable=False),
        sa.Column("created_at", sa.DateTime(timezone=True), server_default=sa.func.now(), nullable=False),
        sa.ForeignKeyConstraint(
            ["author_id"],
            ["users.id"],
            name=op.f("fk_posts_author_id_users"),
            ondelete="CASCADE",
        ),
        sa.PrimaryKeyConstraint("id", name=op.f("pk_posts")),
    )


def downgrade() -> None:
    op.drop_table("posts")
    op.drop_index(op.f("ix_users_email"), table_name="users")
    op.drop_table("users")
```

### 마이그레이션 적용 및 SQL 미리보기

```bash
# 최신 리비전까지 적용
alembic upgrade head

# 실제 적용 없이 생성될 SQL만 확인 (오프라인 모드)
alembic upgrade head --sql

# 현재 DB 리비전 및 이력 확인
alembic current
alembic history --verbose
```

---

## 8.4 자동 생성 스크립트 검토와 안전한 롤백 전략

`autogenerate`는 강력한 보조 도구일 뿐 완벽하지 않습니다. 다음 항목은 **항상 사람이 직접 검토**해야 합니다.

| 상황 | `autogenerate` 동작 | 올바른 대응 |
|---|---|---|
| 컬럼 이름 변경 (`name` → `full_name`) | `drop_column` + `add_column`으로 감지 (데이터 유실!) | `op.alter_column(..., new_column_name="full_name")`로 수정 |
| `NOT NULL` 컬럼 추가 | 기존 행이 있으면 배포 즉시 실패 | nullable로 추가 → 백필(backfill) → `nullable=False` 변경 |
| PostgreSQL `ENUM` 값 추가/변경 | 변경 누락 또는 순서 오류 | 수동으로 `op.execute("ALTER TYPE ...")` 검토 |
| 테이블 이름 변경 | 삭제 후 재생성으로 감지 | `op.rename_table("old", "new")` 사용 |
| 대용량 테이블 인덱스 생성 | 테이블 쓰기 락(lock) 유발 | PostgreSQL에서 `postgresql_concurrently=True`와 `autocommit_block()` 사용 |

### 안전한 `NOT NULL` 컬럼 추가 패턴 (3단계)

기존 데이터가 수만~수백만 건 있는 `users` 테이블에 `display_name` 컬럼을 `NOT NULL`로 추가해야 한다면 다음과 같이 작성합니다.

```python
def upgrade() -> None:
    # 1단계: nullable=True로 컬럼 추가
    op.add_column(
        "users",
        sa.Column("display_name", sa.String(length=100), nullable=True),
    )

    # 2단계: 기존 행의 값을 백필 (이메일 앞부분으로 채우기)
    op.execute(
        """
        UPDATE users
        SET display_name = split_part(email, '@', 1)
        WHERE display_name IS NULL
        """
    )

    # 3단계: NOT NULL 제약 조건 적용
    op.alter_column("users", "display_name", nullable=False)


def downgrade() -> None:
    op.drop_column("users", "display_name")
```

### 롤백과 복구 명령어

```bash
# 바로 이전 리비전으로 1단계 롤백
alembic downgrade -1

# 특정 리비전으로 이동
alembic downgrade a1b2c3d4e5f6

# 모든 마이그레이션 되돌리기 (개발 환경 전용)
alembic downgrade base

# DB는 건드리지 않고 alembic_version 테이블만 갱신 (수동 복구 시 주의해서 사용)
alembic stamp head
```

> [!WARNING]
> 두 명의 개발자가 같은 `down_revision`에서 각자 마이그레이션을 만들면 **다중 head(multiple heads)** 충돌이 발생합니다. 이때는 `alembic heads`로 분기를 확인한 뒤 `alembic merge -m "merge heads" <rev1> <rev2>`로 병합 리비전을 생성합니다.

---

## 8.5 멱등(Idempotent) 데이터베이스 시딩

개발·테스트 환경의 초기 계정, 기본 역할(`admin`, `user`), 코드 테이블 데이터는 마이그레이션 스크립트와 분리해 **별도의 시딩 스크립트**로 관리하는 것이 좋습니다. 핵심은 여러 번 실행해도 중복 오류가 나지 않고 결과가 동일한 **멱등성(idempotency)** 입니다.

```python
# app/db/seed.py
import asyncio

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.security import hash_password
from app.db.session import AsyncSessionLocal
from app.models.user import Role, User

DEFAULT_ROLES = [
    {"name": "admin", "description": "시스템 관리자"},
    {"name": "editor", "description": "콘텐츠 편집자"},
    {"name": "user", "description": "일반 사용자"},
]


async def seed_roles(session: AsyncSession) -> dict[str, Role]:
    role_map: dict[str, Role] = {}
    for item in DEFAULT_ROLES:
        stmt = select(Role).where(Role.name == item["name"])
        role = (await session.execute(stmt)).scalar_one_or_none()
        if role is None:
            role = Role(**item)
            session.add(role)
            await session.flush()
        role_map[role.name] = role
    return role_map


async def seed_admin_user(session: AsyncSession, admin_role: Role) -> None:
    admin_email = "admin@example.com"
    stmt = select(User).where(User.email == admin_email)
    existing = (await session.execute(stmt)).scalar_one_or_none()
    if existing is not None:
        return

    admin = User(
        email=admin_email,
        hashed_password=hash_password("ChangeMe123!"),
        is_active=True,
        roles=[admin_role],
    )
    session.add(admin)


async def run_seed() -> None:
    async with AsyncSessionLocal() as session:
        role_map = await seed_roles(session)
        await seed_admin_user(session, role_map["admin"])
        await session.commit()
    print("시드 데이터 적재 완료.")


if __name__ == "__main__":
    asyncio.run(run_seed())
```

실행 방법:

```bash
python -m app.db.seed
```

---

## 8.6 CI 파이프라인에서 마이그레이션 검증

PR이 병합되기 전에 모델 변경 사항을 마이그레이션 스크립트에 반영했는지, 그리고 `upgrade` → `downgrade` → `upgrade`가 오류 없이 통과하는지 자동으로 검증합니다.

### 1. `alembic check`로 누락된 마이그레이션 감지

Alembic 1.9+부터 제공되는 `alembic check` 명령은 현재 모델의 `MetaData`와 마이그레이션이 적용된 DB 스키마를 비교해 차이가 있으면 0이 아닌 종료 코드를 반환합니다.

```bash
alembic upgrade head
alembic check
```

모델을 수정하고 마이그레이션 파일을 만들지 않은 경우 출력 예시:

```text
FAILED: New upgrade operations detected: [('add_column', None, 'users', Column('phone', String(length=20), table=<users>))]
```

### 2. GitHub Actions 워크플로우 예시

```yaml
# .github/workflows/ci.yml
name: Migration Check

on:
  pull_request:
    branches: [main]

jobs:
  alembic-check:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: app
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5

    env:
      DATABASE_URL: postgresql+asyncpg://app:app@localhost:5432/app_test

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: 의존성 설치
        run: pip install -r requirements.txt

      - name: 단일 head 여부 확인
        run: |
          HEADS=$(alembic heads | wc -l)
          if [ "$HEADS" -ne 1 ]; then
            echo "다중 Alembic head가 감지되었습니다."
            alembic heads
            exit 1
          fi

      - name: upgrade -> downgrade -> upgrade 검증
        run: |
          alembic upgrade head
          alembic downgrade base
          alembic upgrade head

      - name: 모델과 DB 스키마 일치 여부 검사
        run: alembic check
```

---

## 8.7 흔한 함정과 모범 사례

- **모든 모델을 `env.py`에서 임포트하지 않음**: `autogenerate`가 빈 `upgrade()`/`downgrade()`를 생성한다면 가장 먼저 `app/models/__init__.py` 임포트 누락을 확인합니다.
- **이미 배포된 리비전 파일 수정**: 이미 스테이징/프로덕션에 적용된 리비전 파일은 절대 수정하지 말고, 항상 새 리비전을 추가해 변경합니다.
- **FastAPI 앱 시작 시 `alembic upgrade head` 자동 실행**: 컨테이너가 여러 개 동시에 기동할 때 경쟁 상태(race condition)가 발생할 수 있습니다. 마이그레이션은 배포 파이프라인의 별도 단계나 Init Container에서 한 번만 실행하는 것이 안전합니다.
- **운영 DB 시딩 주의**: 시드 스크립트에 기본 관리자 비밀번호를 하드코딩하지 말고 환경 변수로 주입하며, 개발 전용 더미 데이터는 `ENVIRONMENT == "development"`일 때만 적재합니다.

---

## 요약

1. SQLAlchemy 2.0 비동기 환경에서는 `alembic init -t async alembic`으로 초기화하고, `env.py`에서 `settings.DATABASE_URL`과 `Base.metadata`를 연결합니다.
2. `MetaData(naming_convention=...)`를 정의하면 제약 조건 이름이 일관되게 유지되어 롤백과 유지보수가 쉬워집니다.
3. `autogenerate` 결과는 컬럼명 변경, `NOT NULL` 추가, `ENUM`, 대용량 인덱스 등을 중심으로 반드시 수동 검토합니다.
4. 시드 데이터는 마이그레이션과 분리해 여러 번 실행해도 안전한 멱등 스크립트로 작성합니다.
5. CI에서 단일 head 검사, `upgrade` → `downgrade` → `upgrade`, `alembic check`를 자동화해 스키마 불일치를 배포 전에 차단합니다.

---

## 연습문제

1. `app/db/base.py`에 `naming_convention`을 적용한 뒤 `User`와 `Post` 모델로 첫 번째 마이그레이션을 생성하고, 생성된 제약 조건 이름(`pk_`, `fk_`, `ix_`)을 확인하세요.
2. 기존 `users` 테이블에 `nickname` 컬럼을 추가하되, 데이터 유실 없이 **nullable 추가 → 기존 이메일 앞부분 백필 → `NOT NULL` 전환**의 3단계 마이그레이션을 직접 작성하고 `downgrade -1` 후 다시 `upgrade head`를 테스트하세요.
3. 두 개의 브랜치에서 각각 리비전을 만들어 다중 head 상황을 재현한 뒤, `alembic merge`로 하나의 head로 통합하세요.
4. `app/db/seed.py`를 확장해 `tags` 테이블에 기본 태그 5개를 멱등하게 적재하는 `seed_tags()` 함수를 작성하고, 스크립트를 두 번 연속 실행해 행 개수가 변하지 않는지 검증하세요.

[◀ 이전: 7장. SQLAlchemy 2 연동](ch07-SQLAlchemy2연동.md) | [📖 목차](00-목차.md) | [다음: 9장. 인증과 JWT 보안 ▶](ch09-인증과JWT보안.md)
