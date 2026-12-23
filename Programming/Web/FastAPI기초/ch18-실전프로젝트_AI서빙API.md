# 18장. 실전 프로젝트: AI 서빙 API

[◀ 이전: 17장. Docker 배포와 운영](ch17-Docker배포와운영.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 학습한 FastAPI, Pydantic v2, 비동기 SQLAlchemy 2.0, JWT 인증, Redis 캐싱/속도 제한, SSE 스트리밍, `pytest`, Docker Compose를 하나로 통합해 **실전 AI 문서/채팅 서빙 API**를 설계하고 구현합니다.

이 프로젝트의 목표는 다음과 같습니다.

- JWT 기반 사용자 인증 및 문서 소유권 검증
- PostgreSQL 비동기 저장소(문서·채팅 메시지 영속화)
- Redis를 활용한 **토큰 버킷/고정 윈도우 Rate Limiting**과 **문서 조회 캐싱**
- **SSE(Server-Sent Events)** 실시간 스트리밍 AI 응답
- `pytest` + `httpx.ASGITransport` 기반 통합 테스트
- `docker compose up --build` 한 번으로 실행되는 전체 스택

---

## 18.1 아키텍처와 프로젝트 구조

```text
                    ┌─────────────────────┐
   Client (Web/CLI) │  JWT Bearer Token   │
         │          └─────────────────────┘
         ▼
┌─────────────────────────────────────────────┐
│ FastAPI (ai-serving-api)                    │
│  ├─ /api/v1/auth/*      (회원가입/로그인)   │
│  ├─ /api/v1/documents/* (문서 CRUD + 캐시)  │
│  ├─ /api/v1/chat/stream (SSE 스트리밍 응답) │
│  └─ /health, /ready     (프로브)            │
└───────┬──────────────────────────┬──────────┘
        │                          │
        ▼                          ▼
  PostgreSQL 16                 Redis 7
  (users, documents,            (rate limit,
   chat_messages)                doc cache)
```

디렉터리 구조:

```text
ai-serving-api/
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── db/
│   │   ├── session.py
│   │   └── models.py
│   ├── schemas/
│   │   ├── auth.py
│   │   ├── document.py
│   │   └── chat.py
│   ├── services/
│   │   ├── redis_service.py
│   │   └── llm_service.py
│   └── api/
│       ├── deps.py
│       ├── auth.py
│       ├── documents.py
│       └── chat.py
└── tests/
    ├── conftest.py
    └── test_api.py
```

---

## 18.2 핵심 설정과 보안 (`config.py`, `security.py`)

```python
# app/core/config.py
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    app_name: str = "AI Serving API"
    app_env: str = "development"
    debug: bool = False

    secret_key: str = "change-this-secret-key-in-production-32bytes"
    jwt_algorithm: str = "HS256"
    access_token_expire_minutes: int = 60

    database_url: str = "postgresql+asyncpg://postgres:postgres@db:5432/aidb"
    redis_url: str = "redis://redis:6379/0"

    rate_limit_requests: int = 20
    rate_limit_window_seconds: int = 60
    doc_cache_ttl_seconds: int = 120


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

```python
# app/core/security.py
from __future__ import annotations

from datetime import datetime, timedelta, timezone

import jwt
from pwdlib import PasswordHash

from app.core.config import get_settings

password_hash = PasswordHash.recommended()


def hash_password(plain_password: str) -> str:
    return password_hash.hash(plain_password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)


def create_access_token(subject: str) -> str:
    settings = get_settings()
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.access_token_expire_minutes
    )
    payload = {"sub": subject, "exp": expire}
    return jwt.encode(payload, settings.secret_key, algorithm=settings.jwt_algorithm)


def decode_access_token(token: str) -> str | None:
    settings = get_settings()
    try:
        payload = jwt.decode(
            token, settings.secret_key, algorithms=[settings.jwt_algorithm]
        )
        sub = payload.get("sub")
        return str(sub) if sub is not None else None
    except jwt.PyJWTError:
        return None
```

---

## 18.3 비동기 데이터베이스 모델 (`SQLAlchemy 2.0`)

```python
# app/db/session.py
from collections.abc import AsyncIterator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from app.core.config import get_settings

settings = get_settings()

engine = create_async_engine(
    settings.database_url,
    pool_size=10,
    max_overflow=20,
    pool_pre_ping=True,
)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


async def get_db() -> AsyncIterator[AsyncSession]:
    async with AsyncSessionLocal() as session:
        yield session
```

```python
# app/db/models.py
from __future__ import annotations

from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, String, Text, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    hashed_password: Mapped[str] = mapped_column(String(255))
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )

    documents: Mapped[list[Document]] = relationship(back_populates="owner")


class Document(Base):
    __tablename__ = "documents"

    id: Mapped[int] = mapped_column(primary_key=True)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    title: Mapped[str] = mapped_column(String(200))
    content: Mapped[str] = mapped_column(Text)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )

    owner: Mapped[User] = relationship(back_populates="documents")
    messages: Mapped[list[ChatMessage]] = relationship(back_populates="document")


class ChatMessage(Base):
    __tablename__ = "chat_messages"

    id: Mapped[int] = mapped_column(primary_key=True)
    document_id: Mapped[int | None] = mapped_column(
        ForeignKey("documents.id", ondelete="SET NULL"), index=True, nullable=True
    )
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    role: Mapped[str] = mapped_column(String(20))  # "user" | "assistant"
    content: Mapped[str] = mapped_column(Text)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )

    document: Mapped[Document | None] = relationship(back_populates="messages")
```

---

## 18.4 Pydantic v2 스키마

```python
# app/schemas/auth.py
from pydantic import BaseModel, EmailStr, Field


class UserRegister(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=128)


class UserLogin(BaseModel):
    email: EmailStr
    password: str


class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"
```

```python
# app/schemas/document.py
from datetime import datetime
from pydantic import BaseModel, ConfigDict, Field


class DocumentCreate(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    content: str = Field(min_length=1)


class DocumentRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    owner_id: int
    title: str
    content: str
    created_at: datetime
```

```python
# app/schemas/chat.py
from pydantic import BaseModel, Field


class ChatStreamRequest(BaseModel):
    prompt: str = Field(min_length=1, max_length=4000)
    document_id: int | None = None
```

---

## 18.5 Redis Rate Limiting 및 캐시 서비스

`INCR`과 `EXPIRE`를 파이프라인 대신 원자적으로 실행하기 위해 Lua 스크립트를 사용하면 경쟁 상태(Race Condition) 없이 정확한 속도 제한을 구현할 수 있습니다.

```python
# app/services/redis_service.py
from __future__ import annotations

import json
from typing import Any

import redis.asyncio as aioredis

RATE_LIMIT_LUA = """
local current = redis.call("INCR", KEYS[1])
if current == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end
local ttl = redis.call("TTL", KEYS[1])
return {current, ttl}
"""


async def check_rate_limit(
    redis: aioredis.Redis,
    key: str,
    limit: int,
    window_seconds: int,
) -> tuple[bool, int, int]:
    """허용 여부, 남은 횟수, TTL(초) 반환."""
    current, ttl = await redis.eval(RATE_LIMIT_LUA, 1, key, window_seconds)
    current = int(current)
    ttl = max(int(ttl), 0)
    remaining = max(limit - current, 0)
    return current <= limit, remaining, ttl


async def get_cached_json(redis: aioredis.Redis, key: str) -> Any | None:
    raw = await redis.get(key)
    return json.loads(raw) if raw is not None else None


async def set_cached_json(
    redis: aioredis.Redis, key: str, value: Any, ttl_seconds: int
) -> None:
    await redis.set(key, json.dumps(value, default=str), ex=ttl_seconds)


async def invalidate_cache(redis: aioredis.Redis, key: str) -> None:
    await redis.delete(key)
```

---

## 18.6 AI SSE 스트리밍 서비스

실제 서비스에서는 OpenAI / Anthropic / vLLM 등의 스트리밍 SDK 응답을 `AsyncIterator[str]`로 감싸면 됩니다. 여기서는 로컬에서도 외부 API 키 없이 테스트할 수 있는 비동기 제너레이터 기반 스트리밍 어댑터를 구현합니다.

```python
# app/services/llm_service.py
from __future__ import annotations

import asyncio
from collections.abc import AsyncIterator


async def stream_ai_answer(
    prompt: str,
    document_context: str | None = None,
) -> AsyncIterator[str]:
    """토큰 단위로 AI 응답을 비동기 스트리밍."""
    if document_context:
        snippet = document_context[:120].replace("\n", " ")
        answer = (
            f"문서 컨텍스트(\"{snippet}...\")를 참고하여 답변드립니다. "
            f"질문하신 '{prompt}'에 대한 핵심 요약은 비동기 I/O, 캐싱, 그리고 명확한 예외 처리입니다."
        )
    else:
        answer = (
            f"질문 '{prompt}'에 대한 답변입니다. "
            "FastAPI의 async/await와 SSE 스트리밍을 결합하면 첫 토큰 응답 시간(TTFT)을 크게 줄일 수 있습니다."
        )

    for word in answer.split(" "):
        await asyncio.sleep(0.03)
        yield word + " "
```

---

## 18.7 의존성 및 API 라우터

```python
# app/api/deps.py
from __future__ import annotations

import redis.asyncio as aioredis
from fastapi import Depends, HTTPException, Request, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.config import get_settings
from app.core.security import decode_access_token
from app.db.models import User
from app.db.session import get_db
from app.services.redis_service import check_rate_limit

bearer_scheme = HTTPBearer(auto_error=False)


def get_redis(request: Request) -> aioredis.Redis:
    return request.app.state.redis


async def get_current_user(
    credentials: HTTPAuthorizationCredentials | None = Depends(bearer_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    if credentials is None or credentials.scheme.lower() != "bearer":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="인증 토큰이 필요합니다.",
        )

    user_id = decode_access_token(credentials.credentials)
    if user_id is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="유효하지 않거나 만료된 토큰입니다.",
        )

    result = await db.execute(select(User).where(User.id == int(user_id)))
    user = result.scalar_one_or_none()
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="사용자를 찾을 수 없습니다.",
        )
    return user


async def enforce_rate_limit(
    current_user: User = Depends(get_current_user),
    redis: aioredis.Redis = Depends(get_redis),
) -> User:
    settings = get_settings()
    allowed, remaining, ttl = await check_rate_limit(
        redis=redis,
        key=f"ratelimit:user:{current_user.id}",
        limit=settings.rate_limit_requests,
        window_seconds=settings.rate_limit_window_seconds,
    )
    if not allowed:
        raise HTTPException(
            status_code=status.HTTP_429_TOO_MANY_REQUESTS,
            detail="요청 한도를 초과했습니다. 잠시 후 다시 시도하세요.",
            headers={"Retry-After": str(ttl)},
        )
    return current_user
```

```python
# app/api/auth.py
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.security import create_access_token, hash_password, verify_password
from app.db.models import User
from app.db.session import get_db
from app.schemas.auth import TokenResponse, UserLogin, UserRegister

router = APIRouter(prefix="/api/v1/auth", tags=["Auth"])


@router.post("/register", response_model=TokenResponse, status_code=status.HTTP_201_CREATED)
async def register(payload: UserRegister, db: AsyncSession = Depends(get_db)) -> TokenResponse:
    exists = await db.execute(select(User).where(User.email == payload.email))
    if exists.scalar_one_or_none() is not None:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="이미 가입된 이메일입니다.",
        )

    user = User(email=payload.email, hashed_password=hash_password(payload.password))
    db.add(user)
    await db.commit()
    await db.refresh(user)
    return TokenResponse(access_token=create_access_token(str(user.id)))


@router.post("/login", response_model=TokenResponse)
async def login(payload: UserLogin, db: AsyncSession = Depends(get_db)) -> TokenResponse:
    result = await db.execute(select(User).where(User.email == payload.email))
    user = result.scalar_one_or_none()
    if user is None or not verify_password(payload.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="이메일 또는 비밀번호가 올바르지 않습니다.",
        )
    return TokenResponse(access_token=create_access_token(str(user.id)))
```

```python
# app/api/documents.py
import redis.asyncio as aioredis
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.api.deps import get_current_user, get_redis
from app.core.config import get_settings
from app.db.models import Document, User
from app.db.session import get_db
from app.schemas.document import DocumentCreate, DocumentRead
from app.services.redis_service import get_cached_json, invalidate_cache, set_cached_json

router = APIRouter(prefix="/api/v1/documents", tags=["Documents"])


@router.post("", response_model=DocumentRead, status_code=status.HTTP_201_CREATED)
async def create_document(
    payload: DocumentCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> Document:
    doc = Document(
        owner_id=current_user.id,
        title=payload.title,
        content=payload.content,
    )
    db.add(doc)
    await db.commit()
    await db.refresh(doc)
    return doc


@router.get("/{doc_id}", response_model=DocumentRead)
async def get_document(
    doc_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
) -> DocumentRead:
    cache_key = f"doc:{current_user.id}:{doc_id}"
    cached = await get_cached_json(redis, cache_key)
    if cached is not None:
        return DocumentRead.model_validate(cached)

    result = await db.execute(
        select(Document).where(
            Document.id == doc_id,
            Document.owner_id == current_user.id,
        )
    )
    doc = result.scalar_one_or_none()
    if doc is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="문서를 찾을 수 없습니다.",
        )

    schema = DocumentRead.model_validate(doc)
    await set_cached_json(
        redis,
        cache_key,
        schema.model_dump(mode="json"),
        ttl_seconds=get_settings().doc_cache_ttl_seconds,
    )
    return schema


@router.delete("/{doc_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_document(
    doc_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
) -> None:
    result = await db.execute(
        select(Document).where(
            Document.id == doc_id,
            Document.owner_id == current_user.id,
        )
    )
    doc = result.scalar_one_or_none()
    if doc is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="문서를 찾을 수 없습니다.",
        )

    await db.delete(doc)
    await db.commit()
    await invalidate_cache(redis, f"doc:{current_user.id}:{doc_id}")
```

```python
# app/api/chat.py
from __future__ import annotations

import json
from collections.abc import AsyncIterator

from fastapi import APIRouter, Depends, HTTPException, Request, status
from fastapi.responses import StreamingResponse
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.api.deps import enforce_rate_limit
from app.db.models import ChatMessage, Document, User
from app.db.session import AsyncSessionLocal, get_db
from app.schemas.chat import ChatStreamRequest
from app.services.llm_service import stream_ai_answer

router = APIRouter(prefix="/api/v1/chat", tags=["Chat"])


def _sse_event(event: str, data: dict[str, str]) -> str:
    return f"event: {event}\ndata: {json.dumps(data, ensure_ascii=False)}\n\n"


@router.post("/stream")
async def chat_stream(
    payload: ChatStreamRequest,
    request: Request,
    current_user: User = Depends(enforce_rate_limit),
    db: AsyncSession = Depends(get_db),
) -> StreamingResponse:
    doc_context: str | None = None
    if payload.document_id is not None:
        result = await db.execute(
            select(Document).where(
                Document.id == payload.document_id,
                Document.owner_id == current_user.id,
            )
        )
        doc = result.scalar_one_or_none()
        if doc is None:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail="참조할 문서를 찾을 수 없습니다.",
            )
        doc_context = doc.content

    # 사용자 질문 선저장
    user_msg = ChatMessage(
        document_id=payload.document_id,
        user_id=current_user.id,
        role="user",
        content=payload.prompt,
    )
    db.add(user_msg)
    await db.commit()

    async def event_generator() -> AsyncIterator[str]:
        chunks: list[str] = []
        try:
            async for token in stream_ai_answer(payload.prompt, doc_context):
                if await request.is_disconnected():
                    break
                chunks.append(token)
                yield _sse_event("token", {"text": token})

            full_answer = "".join(chunks).strip()
            if full_answer:
                async with AsyncSessionLocal() as save_db:
                    save_db.add(
                        ChatMessage(
                            document_id=payload.document_id,
                            user_id=current_user.id,
                            role="assistant",
                            content=full_answer,
                        )
                    )
                    await save_db.commit()

            yield _sse_event("done", {"status": "completed"})
        except Exception:
            yield _sse_event("error", {"message": "응답 생성 중 오류가 발생했습니다."})

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",  # Nginx 프록시 버퍼링 방지
        },
    )
```

> **Tip:** `StreamingResponse` 내부의 제너레이터는 라우트 함수 반환 이후에도 계속 실행되므로, 요청 스코프의 `db` 세션 대신 **새 `AsyncSessionLocal()` 컨텍스트**로 최종 AI 응답을 저장해야 세션 종료 오류(`Session is closed`)를 피할 수 있습니다.

---

## 18.8 메인 애플리케이션 (`app/main.py`)

```python
# app/main.py
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

import redis.asyncio as aioredis
from fastapi import FastAPI
from fastapi.responses import ORJSONResponse
from sqlalchemy import text

from app.api import auth, chat, documents
from app.core.config import get_settings
from app.db.models import Base
from app.db.session import engine


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()
    app.state.redis = aioredis.from_url(settings.redis_url, decode_responses=True)

    # 데모/개발 편의용 테이블 생성 (운영에서는 Alembic 마이그레이션 사용)
    if settings.app_env != "production":
        async with engine.begin() as conn:
            await conn.run_sync(Base.metadata.create_all)

    yield

    await app.state.redis.aclose()
    await engine.dispose()


app = FastAPI(
    title="AI Serving API",
    version="1.0.0",
    default_response_class=ORJSONResponse,
    lifespan=lifespan,
)

app.include_router(auth.router)
app.include_router(documents.router)
app.include_router(chat.router)


@app.get("/health", tags=["Health"])
async def health() -> dict[str, str]:
    return {"status": "ok"}


@app.get("/ready", tags=["Health"])
async def ready() -> dict[str, str]:
    async with engine.connect() as conn:
        await conn.execute(text("SELECT 1"))
    await app.state.redis.ping()
    return {"status": "ready"}
```

---

## 18.9 `pytest` 통합 테스트 스위트

외부 Redis나 PostgreSQL 컨테이너 없이도 빠르게 CI에서 실행할 수 있도록 의존성 오버라이드와 인메모리 더블(FakeRedis)을 조합한 테스트 예시입니다.

```python
# tests/conftest.py
from __future__ import annotations

from collections.abc import AsyncIterator

import pytest
import pytest_asyncio
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from app.api.deps import get_redis
from app.db.models import Base
from app.db.session import get_db
from app.main import app


class FakeRedis:
    """단위/통합 테스트용 경량 인메모리 Redis 대역."""

    def __init__(self) -> None:
        self.store: dict[str, str] = {}
        self.counters: dict[str, int] = {}

    async def get(self, key: str) -> str | None:
        return self.store.get(key)

    async def set(self, key: str, value: str, ex: int | None = None) -> None:
        self.store[key] = value

    async def delete(self, key: str) -> None:
        self.store.pop(key, None)

    async def eval(self, script: str, numkeys: int, key: str, window: int):
        self.counters[key] = self.counters.get(key, 0) + 1
        return [self.counters[key], window]

    async def ping(self) -> bool:
        return True

    async def aclose(self) -> None:
        return None


@pytest_asyncio.fixture
async def test_session_factory():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    factory = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
    yield factory
    await engine.dispose()


@pytest_asyncio.fixture
async def client(test_session_factory, monkeypatch) -> AsyncIterator[AsyncClient]:
    fake_redis = FakeRedis()
    app.state.redis = fake_redis

    # SSE 저장용 세션 팩토리도 테스트 DB로 교체
    monkeypatch.setattr("app.api.chat.AsyncSessionLocal", test_session_factory)

    async def override_get_db() -> AsyncIterator[AsyncSession]:
        async with test_session_factory() as session:
            yield session

    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_redis] = lambda: fake_redis

    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac

    app.dependency_overrides.clear()
```

```python
# tests/test_api.py
import pytest
from httpx import AsyncClient


@pytest.mark.asyncio
async def test_auth_document_cache_and_sse_flow(client: AsyncClient) -> None:
    # 1. 회원가입 및 JWT 발급
    reg = await client.post(
        "/api/v1/auth/register",
        json={"email": "dev@example.com", "password": "strongpassword123"},
    )
    assert reg.status_code == 201
    token = reg.json()["access_token"]
    headers = {"Authorization": f"Bearer {token}"}

    # 2. 문서 생성
    create_resp = await client.post(
        "/api/v1/documents",
        headers=headers,
        json={
            "title": "FastAPI Guide",
            "content": "FastAPI supports async I/O, Pydantic v2, and SSE streaming.",
        },
    )
    assert create_resp.status_code == 201
    doc_id = create_resp.json()["id"]

    # 3. 문서 조회 (1차 DB -> 캐시 저장, 2차 캐시 히트)
    get_1 = await client.get(f"/api/v1/documents/{doc_id}", headers=headers)
    get_2 = await client.get(f"/api/v1/documents/{doc_id}", headers=headers)
    assert get_1.status_code == 200
    assert get_2.status_code == 200
    assert get_1.json()["title"] == "FastAPI Guide"

    # 4. SSE 스트리밍 채팅 호출
    async with client.stream(
        "POST",
        "/api/v1/chat/stream",
        headers=headers,
        json={"prompt": "핵심이 뭐야?", "document_id": doc_id},
    ) as resp:
        assert resp.status_code == 200
        assert resp.headers["content-type"].startswith("text/event-stream")
        body = "".join([chunk async for chunk in resp.aiter_text()])

    assert "event: token" in body
    assert "event: done" in body

    # 5. 문서 삭제 후 404 확인 (캐시 무효화 검증)
    del_resp = await client.delete(f"/api/v1/documents/{doc_id}", headers=headers)
    assert del_resp.status_code == 204
    after_del = await client.get(f"/api/v1/documents/{doc_id}", headers=headers)
    assert after_del.status_code == 404


@pytest.mark.asyncio
async def test_unauthorized_document_access(client: AsyncClient) -> None:
    resp = await client.get("/api/v1/documents/1")
    assert resp.status_code == 401
```

실행:

```bash
uv run pytest -v
```

---

## 18.10 Docker Compose 전체 스택

```yaml
# docker-compose.yml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      APP_ENV: development
      SECRET_KEY: "${SECRET_KEY:-dev-secret-key-change-me-32bytes}"
      DATABASE_URL: "postgresql+asyncpg://postgres:postgres@db:5432/aidb"
      REDIS_URL: "redis://redis:6379/0"
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"]
      interval: 15s
      timeout: 5s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: aidb
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d aidb"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  pg_data:
  redis_data:
```

기동 및 SSE 스트리밍 테스트:

```bash
docker compose up --build -d

# 1. 회원가입 후 토큰 발급
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"strongpassword123"}' | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 2. SSE 스트리밍 확인 (-N 옵션으로 curl 버퍼링 해제)
curl -N -X POST http://localhost:8000/api/v1/chat/stream \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"FastAPI SSE 장점을 설명해줘"}'
```

---

## 요약

- 실전 AI 서빙 API는 인증(JWT), 영속성(PostgreSQL), 속도 제한 및 캐시(Redis), 실시간 출력(SSE)을 깔끔한 계층 구조로 분리할 때 유지보수가 쉬워집니다.
- Redis Lua 스크립트로 `INCR` + `EXPIRE`를 원자적으로 실행하면 경쟁 상태 없는 Rate Limiter를 구현할 수 있습니다.
- SSE `StreamingResponse` 내부에서는 `X-Accel-Buffering: no` 헤더를 설정하고, 응답 완료 후 DB 저장은 독립적인 `AsyncSessionLocal()`로 수행합니다.
- `pytest` + `httpx.ASGITransport`와 의존성 오버라이드를 활용하면 전체 인증·캐시·스트리밍 흐름을 CI에서 수 초 안에 검증할 수 있습니다.
- Docker Compose의 `healthcheck`와 `depends_on: condition: service_healthy`로 DB·Redis 준비 완료 이후 API가 안정적으로 기동되도록 구성합니다.

## 연습문제

1. `GET /api/v1/documents/{doc_id}`의 캐시 히트 여부를 확인하기 위해 응답 헤더에 `X-Cache: HIT` 또는 `X-Cache: MISS`를 추가하고 테스트 코드로 검증하세요.
2. `GET /api/v1/chat/history?document_id=...` 엔드포인트를 추가하여 현재 사용자의 대화 내역을 최신순 페이지네이션(`limit`, `cursor`)으로 반환하도록 구현하세요.
3. `enforce_rate_limit` 의존성에서 남은 요청 횟수를 `X-RateLimit-Remaining` 헤더로 응답에 포함하도록 확장하고, 한도 초과 시 `429 Too Many Requests`가 반환되는 테스트를 추가하세요.
4. `app/services/llm_service.py`를 실제 LLM 공급자 API(또는 로컬 Ollama `http://localhost:11434`)를 `httpx.AsyncClient.stream()`으로 호출하는 어댑터로 교체해 보세요.

---

[◀ 이전: 17장. Docker 배포와 운영](ch17-Docker배포와운영.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
