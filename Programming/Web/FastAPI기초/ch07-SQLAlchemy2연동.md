# 7장. SQLAlchemy 2.0 연동

[◀ 이전: 6장. 비동기 프로그래밍 기초](ch06-비동기프로그래밍기초.md) | [📖 목차](00-목차.md) | [다음: 8장. Alembic 마이그레이션 ▶](ch08-Alembic마이그레이션.md)

---

## 학습 목표

이 장을 마치면 다음 내용을 구현하고 설명할 수 있습니다.

- SQLAlchemy 2.0의 타입 안전한 Declarative 매핑(`Mapped`, `mapped_column`) 작성
- `create_async_engine`, `async_sessionmaker`, `AsyncSession`을 이용한 비동기 DB 연결 및 FastAPI `yield` 의존성 구성
- **Repository 패턴**으로 데이터 접근 로직과 엔드포인트(비즈니스 로직) 분리
- 비동기 환경에서 발생하는 `MissingGreenlet` 오류 원인과 **N+1 쿼리 문제**
- `selectinload` / `joinedload`를 활용한 즉시 로딩(Eager Loading)으로 쿼리 성능 최적화

---

## 7.1 SQLAlchemy 2.0 설치와 비동기 엔진 설정

SQLAlchemy 2.0은 Python 타입 힌트를 일급 시민으로 지원하며, 비동기 I/O(`asyncio`)를 공식적으로 내장하고 있습니다. 개발·학습 환경에서는 `aiosqlite`를, 운영 환경에서는 `asyncpg`(PostgreSQL) 드라이버를 주로 사용합니다.

```bash
pip install "sqlalchemy[asyncio]>=2.0.36" aiosqlite
# PostgreSQL 운영 환경의 경우:
# pip install "sqlalchemy[asyncio]>=2.0.36" asyncpg
```

### 비동기 엔진과 세션 팩토리 (`app/database.py`)

```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase

DATABASE_URL = "sqlite+aiosqlite:///./app.db"
# PostgreSQL 예시:
# DATABASE_URL = "postgresql+asyncpg://user:password@localhost:5432/mydb"

engine = create_async_engine(
    DATABASE_URL,
    echo=False,  # SQL 로그 확인이 필요할 때 True로 변경
    pool_pre_ping=True,
)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,  # 비동기 환경에서 커밋 후 속성 접근 시 재조회 오류 방지
)


class Base(DeclarativeBase):
    """모든 ORM 모델이 상속받는 기반 클래스."""


async def get_db() -> AsyncIterator[AsyncSession]:
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise


DBSessionDep = Annotated[AsyncSession, Depends(get_db)]
```

> **중요**: 비동기 SQLAlchemy에서는 **`expire_on_commit=False`** 설정이 매우 중요합니다. 기본값(`True`)이면 `await session.commit()` 이후 `user.id`나 `user.created_at`에 접근하는 순간 동기 지연 로딩(lazy load)을 시도하다가 **`MissingGreenlet`** 예외가 발생합니다.

---

## 7.2 `Mapped`와 `mapped_column`으로 모델 정의하기

SQLAlchemy 2.0에서는 구버전의 `Column(...)` 대신 **`Mapped[T]`**와 **`mapped_column(...)`**을 사용합니다. mypy/pyright 같은 정적 타입 체커가 컬럼의 null 허용 여부(`str | None`)와 Python 타입을 완벽하게 추론할 수 있습니다.

```python
from datetime import datetime, timezone
from sqlalchemy import ForeignKey, String, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.database import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    username: Mapped[str] = mapped_column(String(50), index=True)
    created_at: Mapped[datetime] = mapped_column(
        default=lambda: datetime.now(timezone.utc)
    )

    posts: Mapped[list["Post"]] = relationship(
        back_populates="author",
        cascade="all, delete-orphan",
    )


class Post(Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    title: Mapped[str] = mapped_column(String(200))
    body: Mapped[str] = mapped_column(Text)
    author_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    created_at: Mapped[datetime] = mapped_column(
        default=lambda: datetime.now(timezone.utc)
    )

    author: Mapped[User] = relationship(back_populates="posts")
```

### SQLAlchemy 1.4 vs 2.0 스타일 비교

| 구분 | 구버전 (1.x 스타일) | 권장 (2.0 스타일) |
|---|---|---|
| 컬럼 선언 | `name = Column(String, nullable=False)` | `name: Mapped[str] = mapped_column(String(50))` |
| 조회 쿼리 | `session.query(User).filter(User.id == 1).first()` | `await session.execute(select(User).where(User.id == 1))` |
| 단일 스칼라 결과 | `result.first()` | `result.scalar_one_or_none()` |
| 목록 스칼라 결과 | `query.all()` | `list(result.scalars().all())` |

---

## 7.3 Repository 패턴 구현

라우터 함수 안에 `select(...)`, `session.add(...)` 같은 SQL 쿼리 코드가 흩어져 있으면 테스트와 쿼리 최적화가 어려워집니다. **Repository 패턴**을 적용하면 데이터 접근 로직이 한곳에 응집되어 코드가 깔끔해지고 재사용성이 높아집니다.

### 스키마 정의 (`app/schemas.py`)

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict, EmailStr, Field


class PostCreate(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    body: str = Field(min_length=1)


class PostRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    title: str
    body: str
    author_id: int
    created_at: datetime


class UserCreate(BaseModel):
    email: EmailStr
    username: str = Field(min_length=2, max_length=50)


class UserRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    email: EmailStr
    username: str
    created_at: datetime


class UserWithPostsRead(UserRead):
    posts: list[PostRead] = []
```

### Repository 클래스 (`app/repositories.py`)

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload

from app.models import Post, User


class UserRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def get_by_id(self, user_id: int) -> User | None:
        stmt = select(User).where(User.id == user_id)
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()

    async def get_by_email(self, email: str) -> User | None:
        stmt = select(User).where(User.email == email)
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()

    async def create(self, *, email: str, username: str) -> User:
        user = User(email=email, username=username)
        self.session.add(user)
        # DB가 생성한 id, default 값을 즉시 반영 (트랜잭션은 get_db 종료 시 커밋)
        await self.session.flush()
        await self.session.refresh(user)
        return user

    async def list_with_posts(self, *, offset: int = 0, limit: int = 20) -> list[User]:
        stmt = (
            select(User)
            .options(selectinload(User.posts))
            .order_by(User.id)
            .offset(offset)
            .limit(limit)
        )
        result = await self.session.execute(stmt)
        return list(result.scalars().all())


class PostRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def create(self, *, author_id: int, title: str, body: str) -> Post:
        post = Post(author_id=author_id, title=title, body=body)
        self.session.add(post)
        await self.session.flush()
        await self.session.refresh(post)
        return post
```

> **팁**: Repository 내부에서는 `commit()` 대신 **`flush()`**를 호출하세요. 그러면 여러 Repository 작업을 하나의 요청 트랜잭션 안에서 원자적(atomic)으로 묶어 처리할 수 있고, 중간에 예외가 나면 `get_db()`의 `rollback()`이 모든 변경을 한 번에 되돌립니다.

---

## 7.4 N+1 쿼리 문제와 `selectinload` 최적화

관계형 데이터베이스 ORM에서 가장 흔한 성능 병목이 **N+1 쿼리 문제**입니다.

예를 들어 사용자 50명을 조회한 뒤 각 사용자의 게시글(`user.posts`)을 직렬화한다고 가정해 봅시다.

- 기본 **지연 로딩(Lazy Loading)**:
  - 1번 쿼리: `SELECT * FROM users LIMIT 50;`
  - 50번 추가 쿼리: `SELECT * FROM posts WHERE author_id = 1;`, `... = 2;`, ..., `... = 50;`
  - 총 **51번**의 DB 왕복(Round-trip) 발생! (심지어 `AsyncSession`에서는 암묵적 I/O를 허용하지 않으므로 `MissingGreenlet` 오류로 즉시 실패합니다.)

- **`selectinload(User.posts)` 적용 시**:
  - 1번 쿼리: `SELECT * FROM users LIMIT 50;`
  - 1번 추가 쿼리: `SELECT * FROM posts WHERE author_id IN (1, 2, ..., 50);`
  - 총 **2번**의 쿼리로 모든 데이터가 한 번에 로딩됩니다!

### `selectinload` vs `joinedload` 선택 기준

| 전략 | 생성 SQL | 적합한 관계 | 주의점 |
|---|---|---|---|
| `selectinload` | `SELECT ... WHERE fk IN (...)` (2회) | **1:N, M:N 컬렉션** (`User.posts`) | 결과 행이 중복되지 않아 `LIMIT`/`OFFSET` 페이지네이션이 정확함 |
| `joinedload` | `LEFT OUTER JOIN` (1회) | **N:1, 1:1 단일 객체** (`Post.author`) | 1:N 관계에 사용 시 `.unique()` 호출 필수이며 행 팽창 발생 가능 |

---

## 7.5 FastAPI 라우터와 연결하기 (`app/main.py`)

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, Query, status

from app.database import Base, DBSessionDep, engine
from app.repositories import PostRepository, UserRepository
from app.schemas import PostCreate, PostRead, UserCreate, UserRead, UserWithPostsRead


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    # 학습/개발 편의를 위한 테이블 자동 생성 (운영 환경은 8장 Alembic 사용!)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()


app = FastAPI(title="FastAPI + SQLAlchemy 2.0", lifespan=lifespan)


def get_user_repo(session: DBSessionDep) -> UserRepository:
    return UserRepository(session)


def get_post_repo(session: DBSessionDep) -> PostRepository:
    return PostRepository(session)


UserRepoDep = Annotated[UserRepository, Depends(get_user_repo)]
PostRepoDep = Annotated[PostRepository, Depends(get_post_repo)]


@app.post("/users", response_model=UserRead, status_code=status.HTTP_201_CREATED)
async def create_user(payload: UserCreate, repo: UserRepoDep) -> UserRead:
    existing = await repo.get_by_email(payload.email)
    if existing is not None:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="이미 등록된 이메일입니다.",
        )
    user = await repo.create(email=payload.email, username=payload.username)
    return UserRead.model_validate(user)


@app.post(
    "/users/{user_id}/posts",
    response_model=PostRead,
    status_code=status.HTTP_201_CREATED,
)
async def create_post(
    user_id: int,
    payload: PostCreate,
    user_repo: UserRepoDep,
    post_repo: PostRepoDep,
) -> PostRead:
    user = await user_repo.get_by_id(user_id)
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="작성자를 찾을 수 없습니다.",
        )
    post = await post_repo.create(
        author_id=user_id,
        title=payload.title,
        body=payload.body,
    )
    return PostRead.model_validate(post)


@app.get("/users", response_model=list[UserWithPostsRead])
async def list_users_with_posts(
    repo: UserRepoDep,
    offset: int = Query(default=0, ge=0),
    limit: int = Query(default=20, ge=1, le=100),
) -> list[UserWithPostsRead]:
    users = await repo.list_with_posts(offset=offset, limit=limit)
    return [UserWithPostsRead.model_validate(u) for u in users]
```

> **참고**: `Base.metadata.create_all`은 테이블이 없을 때 최초 생성만 수행하며, 기존 테이블에 컬럼을 추가·변경·삭제하지 못합니다. 실제 서비스의 스키마 변경 이력 관리는 다음 장인 **8장 Alembic 마이그레이션**에서 다룹니다.

---

## 7.6 흔한 실수와 모범 사례

1. **`MissingGreenlet` 오류 대처**
   - 대부분 두 가지 원인에서 발생합니다: ① `expire_on_commit=False` 누락 ② `selectinload`/`joinedload` 없이 관계 속성(`user.posts`)에 접근.
2. **Repository 내부에서 `commit()` 남발 금지**
   - 트랜잭션 경계는 유스케이스(요청 단위 `get_db`)에서 관리하고 Repository는 `flush()`만 호출해야 데이터 정합성을 지킬 수 있습니다.
3. **운영 환경에서 `echo=True` 끄기**
   - 모든 SQL과 바인딩 파라미터가 로그에 출력되면 성능 저하 및 개인정보 노출 위험이 있습니다.
4. **PostgreSQL 연결 풀 크기 점검**
   - `create_async_engine`의 `pool_size`와 `max_overflow`를 웹 서버 워커 수와 DB `max_connections` 한도에 맞춰 조정하세요.

---

## 요약

- SQLAlchemy 2.0은 `Mapped[T]` / `mapped_column()`과 `select()` API를 통해 정적 타입 안전성과 일관된 비동기 쿼리 인터페이스를 제공합니다.
- 비동기 환경에서는 `async_sessionmaker(..., expire_on_commit=False)`와 `yield` 기반 `get_db` 의존성으로 트랜잭션 생명주기를 관리합니다.
- Repository 패턴은 데이터 접근 로직을 분리하고 `flush()`를 활용해 요청 단위 원자적 트랜잭션을 가능하게 합니다.
- 1:N 관계는 `selectinload`, N:1 관계는 `joinedload`를 사용해 N+1 쿼리 문제와 `MissingGreenlet` 오류를 동시에 방지하세요.

---

## 연습문제

1. `PostRepository`에 게시글 ID로 조회하되 작성자 정보(`Post.author`)를 `joinedload`로 함께 가져오는 `get_with_author(post_id)` 메서드를 추가하고, `echo=True`로 실제 SQL에 `JOIN`이 생성되는지 확인하세요.
2. `UserRepository`에 `update_username(user_id, new_username)`와 `delete(user_id)` 메서드를 구현하고, 존재하지 않는 ID에 대해 `404 Not Found`를 반환하는 `PATCH` / `DELETE` 엔드포인트를 연결하세요.
3. `User`와 `Post` 테이블에 각각 `users` 3명과 `posts` 10개를 넣은 뒤, `GET /users` 호출 시 SQL 로그에 쿼리가 정확히 2번만 실행되는지 검증해 보세요.

---

[◀ 이전: 6장. 비동기 프로그래밍 기초](ch06-비동기프로그래밍기초.md) | [📖 목차](00-목차.md) | [다음: 8장. Alembic 마이그레이션 ▶](ch08-Alembic마이그레이션.md)
