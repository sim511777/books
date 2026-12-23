# 15장. 테스트 전략: pytest

[◀ 이전: 14장. Redis 캐싱과 레이트 리미팅](ch14-Redis캐싱과레이트리미팅.md) | [📖 목차](00-목차.md) | [다음: 16장. 로깅, 관측 가능성, 성능 ▶](ch16-로깅_관측가능성_성능.md)

---

빠르게 변하는 API 서비스에서 자동화 테스트는 리팩터링과 배포를 가능하게 하는 안전망입니다. 특히 FastAPI는 비동기(`async/await`), 의존성 주입(`Depends`), Pydantic v2 검증, SQLAlchemy 2.0 비동기 세션이 결합되어 있어, 이를 깔끔하게 격리하는 테스트 패턴을 처음부터 잡아 두는 것이 중요합니다.

이 장에서는 `pytest-asyncio`, `httpx.AsyncClient` + `ASGITransport`, `app.dependency_overrides`, 그리고 **트랜잭션 롤백 기반의 완벽한 DB 격리 픽스처**를 실전 코드로 정리합니다.

---

## 15.1 테스트 환경 구성

권장 테스트 패키지를 설치합니다.

```bash
pip install pytest pytest-asyncio pytest-cov httpx aiosqlite
```

`pyproject.toml`에 `pytest`와 `pytest-asyncio` 옵션을 미리 선언해 두면 매 테스트마다 `@pytest.mark.asyncio`를 붙이지 않아도 됩니다.

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
filterwarnings = [
    "ignore::DeprecationWarning",
]
```

권장 디렉터리 구조는 다음과 같습니다.

```text
my-fastapi-app/
├── app/
│   ├── main.py
│   ├── db.py
│   ├── models.py
│   ├── deps.py
│   └── routers/
│       └── items.py
└── tests/
    ├── conftest.py
    ├── test_items_api.py
    ├── test_auth.py
    └── test_realtime.py
```

---

## 15.2 `TestClient` vs `httpx.AsyncClient` + `ASGITransport`

| 비교 항목 | `fastapi.testclient.TestClient` | `httpx.AsyncClient` + `ASGITransport` |
| --- | --- | --- |
| 호출 방식 | 동기 (`def test_...`) | **비동기 (`async def test_...`)** |
| 내부 동작 | 별도 스레드(portal)에서 ASGI 앱 실행 | **테스트와 동일한 이벤트 루프**에서 실행 |
| 비동기 DB 픽스처 궁합 | 이벤트 루프 충돌 위험 높음 | **매우 좋음** (SQLAlchemy Async 안전) |
| WebSocket 테스트 | `with client.websocket_connect(...)` 지원 | 기본 미지원 (`TestClient` 사용) |
| `lifespan` 실행 | `with TestClient(app) as client:`로 자동 실행 | `asgi-lifespan` 또는 명시적 컨텍스트 필요 |

비동기 SQLAlchemy 세션을 테스트에서 공유한다면 반드시 **`httpx.AsyncClient` + `ASGITransport(app=app)`** 조합을 사용해야 합니다.

---

## 15.3 트랜잭션 롤백 DB 픽스처와 `dependency_overrides`

매 테스트마다 테이블을 `DROP/CREATE`하면 테스트가 수백 개만 되어도 느려집니다. 대신 다음 패턴을 사용하면 **속도와 완벽한 격리**를 동시에 얻을 수 있습니다.

1. 테스트 세션당 1회만 스키마를 생성합니다.
2. 각 테스트 시작 시 DB 커넥션을 열고 바깥쪽 트랜잭션을 시작합니다.
3. SQLAlchemy 2.0의 `join_transaction_mode="create_savepoint"` 옵션을 주어, 애플리케이션 코드가 `await session.commit()`을 호출하더라도 실제로는 **SAVEPOINT**만 커밋되게 만듭니다.
4. 테스트가 끝나면 바깥쪽 트랜잭션을 **ROLLBACK**하여 모든 변경을 즉시 되돌립니다.

### 실전 `tests/conftest.py`

```python
# tests/conftest.py
from collections.abc import AsyncGenerator
import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.pool import StaticPool

from app.db import Base, get_db
from app.deps import get_current_user
from app.main import app

TEST_DATABASE_URL = "sqlite+aiosqlite:///:memory:"


@pytest.fixture(scope="session")
async def test_engine():
    engine = create_async_engine(
        TEST_DATABASE_URL,
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield engine
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()


@pytest.fixture
async def db_session(test_engine) -> AsyncGenerator[AsyncSession, None]:
    """각 테스트마다 SAVEPOINT 기반 트랜잭션을 열고 종료 시 롤백합니다."""
    async with test_engine.connect() as conn:
        outer_tx = await conn.begin()
        session_factory = async_sessionmaker(
            bind=conn,
            class_=AsyncSession,
            expire_on_commit=False,
            join_transaction_mode="create_savepoint",
        )
        async with session_factory() as session:
            yield session
        await outer_tx.rollback()


@pytest.fixture
async def client(db_session: AsyncSession) -> AsyncGenerator[AsyncClient, None]:
    """get_db 의존성을 테스트 세션으로 교체한 비동기 HTTP 클라이언트."""

    async def override_get_db() -> AsyncGenerator[AsyncSession, None]:
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    transport = ASGITransport(app=app)
    try:
        async with AsyncClient(transport=transport, base_url="http://test") as ac:
            yield ac
    finally:
        # 누수 방지: 테스트 종료 시 반드시 override 정리
        app.dependency_overrides.clear()


@pytest.fixture
async def auth_client(client: AsyncClient) -> AsyncGenerator[AsyncClient, None]:
    """인증된 일반 사용자 의존성을 주입한 클라이언트."""

    async def override_current_user() -> dict:
        return {"id": 42, "email": "tester@example.com", "role": "user"}

    app.dependency_overrides[get_current_user] = override_current_user
    try:
        yield client
    finally:
        app.dependency_overrides.pop(get_current_user, None)
```

> [!IMPORTANT]
> `test_engine`의 스코프를 `session`으로 쓸 때 `pytest-asyncio` 0.23+에서는 `asyncio_default_fixture_loop_scope = "session"`으로 맞추거나, 이벤트 루프 충돌을 피하기 위해 `test_engine`도 기본 `function` 스코프를 쓰는 것이 안전합니다.

---

## 15.4 API CRUD, 검증 실패, 파라미터화 테스트

```python
# tests/test_items_api.py
import pytest
from httpx import AsyncClient


async def test_create_and_get_item(auth_client: AsyncClient):
    create_resp = await auth_client.post(
        "/items",
        json={"name": "키보드", "price": 129000},
    )
    assert create_resp.status_code == 201
    created = create_resp.json()
    assert created["name"] == "키보드"
    assert created["price"] == 129000
    item_id = created["id"]

    get_resp = await auth_client.get(f"/items/{item_id}")
    assert get_resp.status_code == 200
    assert get_resp.json()["id"] == item_id


@pytest.mark.parametrize(
    "payload",
    [
        {"name": "", "price": 1000},          # 빈 이름
        {"name": "마우스", "price": -500},     # 음수 가격
        {"price": 1000},                       # 필수 필드 누락
    ],
)
async def test_create_item_validation_error(auth_client: AsyncClient, payload: dict):
    resp = await auth_client.post("/items", json=payload)
    assert resp.status_code == 422


async def test_get_nonexistent_item_returns_404(client: AsyncClient):
    resp = await client.get("/items/999999")
    assert resp.status_code == 404
    assert "detail" in resp.json()


async def test_create_item_requires_auth(client: AsyncClient):
    resp = await client.post("/items", json={"name": "모니터", "price": 300000})
    assert resp.status_code == 401
```

실행 및 커버리지 확인:

```bash
pytest -v --cov=app --cov-report=term-missing
```

```text
============================= test session starts =============================
collected 6 items

tests/test_items_api.py::test_create_and_get_item PASSED                 [ 16%]
tests/test_items_api.py::test_create_item_validation_error[payload0] PASSED [ 33%]
tests/test_items_api.py::test_create_item_validation_error[payload1] PASSED [ 50%]
tests/test_items_api.py::test_create_item_validation_error[payload2] PASSED [ 66%]
tests/test_items_api.py::test_get_nonexistent_item_returns_404 PASSED    [ 83%]
tests/test_items_api.py::test_create_item_requires_auth PASSED           [100%]

============================== 6 passed in 0.28s ==============================
```

---

## 15.5 WebSocket과 SSE 스트리밍 테스트

### WebSocket 테스트 (`TestClient`)

WebSocket 엔드포인트는 `fastapi.testclient.TestClient`의 `websocket_connect()`가 가장 직관적입니다.

```python
# tests/test_realtime.py
from fastapi.testclient import TestClient
from app.main import app


def test_websocket_echo():
    client = TestClient(app)
    with client.websocket_connect("/ws/echo?token=valid-alice") as ws:
        welcome = ws.receive_json()
        assert "alice" in welcome["system"]

        ws.send_json({"msg": "ping"})
        echoed = ws.receive_json()
        assert echoed == {"sender": "alice", "echo": {"msg": "ping"}}
```

### SSE 스트리밍 테스트 (`AsyncClient.stream`)

`StreamingResponse`는 `client.stream(...)`으로 청크 단위로 읽어 검증합니다.

```python
# tests/test_realtime.py (계속)
from httpx import AsyncClient


async def test_sse_stream_response(client: AsyncClient):
    chunks: list[str] = []
    async with client.stream("POST", "/ai/stream", json={"prompt": "테스트"}) as resp:
        assert resp.status_code == 200
        assert resp.headers["content-type"].startswith("text/event-stream")
        async for line in resp.aiter_lines():
            if line:
                chunks.append(line)

    assert any(line.startswith("event: token") for line in chunks)
    assert any(line == "data: [DONE]" for line in chunks)
```

---

## 15.6 자주 겪는 함정과 모범 사례

- **`dependency_overrides` 누수**: 한 테스트에서 오버라이드한 의존성을 `clear()` / `pop()`하지 않으면 다음 테스트가 가짜 사용자나 가짜 Redis로 실행되어 거짓 양성(False Positive)이 발생합니다.
- **SQLite vs PostgreSQL 차이**: SQLite는 `JSONB`, 배열 타입, 일부 인덱스/제약조건 동작이 PostgreSQL과 다릅니다. CI 파이프라인에서는 `docker compose`나 `testcontainers`로 실제 PostgreSQL을 띄워 통합 테스트를 함께 돌리는 것이 안전합니다.
- **시간/랜덤 의존성**: TTL, 토큰 만료, 지터 테스트는 `freezegun`이나 `monkeypatch`로 시계/난수를 고정해 플레이키(Flaky) 테스트를 없앱니다.

---

## 요약

- 비동기 FastAPI 앱과 SQLAlchemy Async 세션 테스트는 `pytest-asyncio` + `httpx.AsyncClient(transport=ASGITransport(app=app))` 조합이 이벤트 루프 충돌 없이 가장 깔끔합니다.
- `join_transaction_mode="create_savepoint"`와 바깥쪽 `rollback()` 픽스처로 테스트 속도와 데이터 격리를 동시에 확보합니다.
- `app.dependency_overrides`는 반드시 `try ... finally`에서 정리해 테스트 간 누수를 차단합니다.
- WebSocket은 `TestClient.websocket_connect()`, SSE는 `AsyncClient.stream()`으로 검증합니다.

---

## 연습문제

1. `tests/conftest.py`에 `fakeredis.aioredis` 또는 `unittest.mock.AsyncMock`을 사용해 `get_redis` 의존성을 오버라이드하는 픽스처를 추가하고, 14장의 `RateLimiter`가 한도 초과 시 `429`와 `Retry-After` 헤더를 반환하는지 검증하는 테스트를 작성해 보세요.
2. `auth_client` 픽스처를 일반화해 `make_auth_client(role="admin")`처럼 역할을 인자로 받아 권한별 `403 Forbidden` 인가 테스트를 작성해 보세요.
3. 12장의 단일 파일 업로드 엔드포인트에 대해 정상 PNG(매직 바이트 포함), 위장 확장자(텍스트 내용을 `.png`로 전송 → `415`), 크기 초과(`413`) 세 가지 테스트 케이스를 `io.BytesIO`로 작성해 보세요.
4. GitHub Actions 워크플로 YAML을 작성해 푸시할 때마다 PostgreSQL/Redis 서비스 컨테이너를 띄우고 `pytest --cov=app --cov-fail-under=80`을 실행하도록 구성해 보세요.

---

[◀ 이전: 14장. Redis 캐싱과 레이트 리미팅](ch14-Redis캐싱과레이트리미팅.md) | [📖 목차](00-목차.md) | [다음: 16장. 로깅, 관측 가능성, 성능 ▶](ch16-로깅_관측가능성_성능.md)
