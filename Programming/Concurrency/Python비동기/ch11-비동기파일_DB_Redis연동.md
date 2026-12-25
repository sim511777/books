# 11장. 비동기 파일, DB, Redis 연동

[◀ 이전: 10장. 비동기 HTTP 클라이언트: httpx와 aiohttp](ch10-비동기HTTP클라이언트_httpx와aiohttp.md) | [📖 목차](00-목차.md) | [다음: 12장. 블로킹 코드 오프로딩: to_thread와 Executor ▶](ch12-블로킹코드오프로딩_to_thread와Executor.md)

---

HTTP 클라이언트만 비동기로 바꿨다고 해서 서비스 전체가 논블로킹이 되는 것은 아닙니다. 요청 핸들러 안에서 동기 파일 읽기, `psycopg2` 쿼리, 동기 `redis-py` 호출이 하나라도 섞이면 그 순간 이벤트 루프가 멈추며 동시성 이점이 무너집니다.

이 장에서는 실무 백엔드에서 가장 많이 쓰이는 세 가지 저장소 연동 스택인 **`aiofiles`(파일), `asyncpg` & SQLAlchemy 2.0 Async(PostgreSQL), `redis.asyncio`(Redis)**의 핵심 패턴과 커넥션 풀 관리, 그리고 자주 빠지는 함정을 다룹니다.

---

## 11.1 비동기 I/O 생태계 지도

소켓 기반 I/O(HTTP, PostgreSQL, Redis)와 로컬 디스크 파일 I/O는 운영체제 수준에서 동작 방식이 다릅니다.

```mermaid
flowchart TB
    L["asyncio 이벤트 루프\n(단일 스레드)"]
    L -->|epoll / kqueue / IOCP| S["네트워크 소켓 I/O\n(httpx, asyncpg, redis.asyncio)"]
    L -->|스레드풀 위임| T["ThreadPoolExecutor\n(aiofiles)"]
    S --> DB[("PostgreSQL")]
    S --> RD[("Redis")]
    T --> FS[("로컬 디스크 파일")]
```

| 대상 | 대표 라이브러리 | 실제 논블로킹 구현 방식 |
| :--- | :--- | :--- |
| 로컬 파일 | `aiofiles` | 내부적으로 **스레드풀(`run_in_executor`)**에 동기 파일 I/O 위임 |
| PostgreSQL | `asyncpg` | Cython 기반 자체 비동기 프로토콜 + 소켓 이벤트 루프 직접 통합 |
| ORM (PostgreSQL 등) | SQLAlchemy 2.0 Async | `asyncpg` 같은 드라이버 위에서 `greenlet`으로 동기 스타일 API 브릿징 |
| Redis | `redis.asyncio` | `asyncio` 스트림 기반 논블로킹 RESP 프로토콜 |

> [!NOTE]
> Linux의 `epoll`과 macOS의 `kqueue`는 일반 디스크 파일에 대해서는 항상 "읽기/쓰기 준비 완료"로 보고합니다. 따라서 `aiofiles`는 진정한 커널 비동기 파일 I/O(`io_uring`)가 아니라, **파일 I/O를 별도 스레드풀로 넘겨 이벤트 루프가 멈추지 않게 보호하는 래퍼**입니다.

---

## 11.2 `aiofiles`로 비동기 파일 처리하기

```bash
pip install aiofiles
```

대용량 로그 파일을 읽거나 업로드된 파일을 디스크에 저장할 때 `aiofiles.open()`은 표준 `open()`과 거의 동일한 인터페이스를 `async with`로 제공합니다.

```python
import asyncio
import aiofiles


async def write_and_stream_log(path: str) -> None:
    # 비동기 파일 쓰기
    async with aiofiles.open(path, mode="w", encoding="utf-8") as f:
        for i in range(1, 6):
            await f.write(f"2026-12-25T10:00:0{i}Z INFO event_id={i}\n")

    # 비동기 라인 단위 스트리밍 읽기
    async with aiofiles.open(path, mode="r", encoding="utf-8") as f:
        async for line in f:
            if "event_id=3" in line or "event_id=5" in line:
                print(line.strip())


async def copy_file_chunked(src: str, dst: str, chunk_size: int = 1024 * 1024) -> int:
    total = 0
    async with aiofiles.open(src, "rb") as fin, aiofiles.open(dst, "wb") as fout:
        while chunk := await fin.read(chunk_size):
            await fout.write(chunk)
            total += len(chunk)
    return total


async def main() -> None:
    await write_and_stream_log("app.log")
    copied = await copy_file_chunked("app.log", "app.log.bak")
    print(f"복사 완료: {copied} bytes")


if __name__ == "__main__":
    asyncio.run(main())
```

> [!TIP]
> 몇 KB 수준의 작은 설정 파일 한두 개를 앱 시작 시점에 읽는다면 굳이 `aiofiles`를 쓰지 않고 일반 `open()`을 써도 무방합니다. 반대로 **요청 경로(hot path)에서 수 MB 이상의 파일을 다루거나 느린 NFS/네트워크 볼륨에 접근**한다면 반드시 `aiofiles`나 `asyncio.to_thread()`로 오프로딩하세요.

---

## 11.3 `asyncpg`로 고성능 PostgreSQL 연동

`asyncpg`는 Python에서 PostgreSQL에 접근하는 가장 빠른 비동기 드라이버 중 하나입니다. 핵심은 **커넥션 풀(`create_pool`)을 앱 전체에서 공유**하고, SQL 인젝션을 방지하는 위치 기반 파라미터(`$1`, `$2`)를 사용하는 것입니다.

```bash
pip install asyncpg
```

```python
import asyncio
import os
import asyncpg


async def main() -> None:
    dsn = os.getenv("DATABASE_URL", "postgresql://postgres:postgres@localhost:5432/appdb")

    pool = await asyncpg.create_pool(
        dsn=dsn,
        min_size=2,
        max_size=10,
        command_timeout=15.0,
    )
    try:
        async with pool.acquire() as conn:
            # 트랜잭션 블록: 예외 발생 시 자동 롤백
            async with conn.transaction():
                await conn.execute(
                    """
                    CREATE TABLE IF NOT EXISTS users (
                        id SERIAL PRIMARY KEY,
                        email TEXT UNIQUE NOT NULL,
                        name TEXT NOT NULL
                    )
                    """
                )
                user_id = await conn.fetchval(
                    """
                    INSERT INTO users (email, name)
                    VALUES ($1, $2)
                    ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name
                    RETURNING id
                    """,
                    "alice@example.com",
                    "Alice",
                )

            row = await conn.fetchrow(
                "SELECT id, email, name FROM users WHERE id = $1",
                user_id,
            )
            print("조회 결과:", dict(row) if row else None)

            # 대량 적재는 executemany 또는 copy_records_to_table 사용
            records = [("bob@example.com", "Bob"), ("carol@example.com", "Carol")]
            await conn.executemany(
                "INSERT INTO users (email, name) VALUES ($1, $2) ON CONFLICT DO NOTHING",
                records,
            )

            all_users = await conn.fetch("SELECT id, email, name FROM users ORDER BY id")
            print("전체 사용자:", [dict(r) for r in all_users])
    finally:
        await pool.close()


if __name__ == "__main__":
    asyncio.run(main())
```

### `asyncpg` 메서드 선택 기준

- `fetch(sql, *args)` — 여러 행(`list[Record]`) 반환
- `fetchrow(sql, *args)` — 단건(`Record | None`) 반환
- `fetchval(sql, *args)` — 첫 번째 행의 첫 번째 컬럼 값 반환 (`COUNT(*)`, `RETURNING id`)
- `execute(sql, *args)` — 상태 문자열(`"UPDATE 3"`)만 반환
- `copy_records_to_table(...)` — 수만~수백만 건 적재 시 PostgreSQL `COPY` 프로토콜을 사용해 `executemany`보다 훨씬 빠름

---

## 11.4 SQLAlchemy 2.0 Async ORM 핵심 패턴

비즈니스 로직이 복잡해지면 ORM을 함께 쓰게 됩니다. SQLAlchemy 2.0의 비동기 모드는 동기 코드와 거의 비슷해 보이지만 **두 가지 핵심 차이**를 반드시 알아야 합니다.

1. **`expire_on_commit=False`**: 커밋 후 ORM 객체의 속성(`user.name`)에 접근할 때 암묵적인 DB 재조회를 막아 줍니다. 비동기에서는 암묵적 I/O가 불가능하므로 사실상 필수 설정입니다.
2. **명시적 Eager Loading (`selectinload` / `joinedload`)**: 관계 속성(`user.posts`)을 지연 로딩(lazy load)하려고 하면 `MissingGreenlet` 예외가 발생합니다.

```bash
pip install "sqlalchemy[asyncio]" asyncpg
```

```python
import asyncio
from sqlalchemy import ForeignKey, String, select
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, selectinload


class Base(DeclarativeBase):
    pass


class Author(Base):
    __tablename__ = "authors"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    books: Mapped[list["Book"]] = relationship(back_populates="author")


class Book(Base):
    __tablename__ = "books"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"))
    author: Mapped[Author] = relationship(back_populates="books")


async def get_authors_with_books(
    session_factory: async_sessionmaker[AsyncSession],
) -> list[Author]:
    async with session_factory() as session:
        # selectinload로 관계를 미리 불러와 MissingGreenlet 오류를 방지한다.
        stmt = select(Author).options(selectinload(Author.books)).order_by(Author.id)
        result = await session.scalars(stmt)
        return list(result.all())


async def main() -> None:
    engine = create_async_engine(
        "postgresql+asyncpg://postgres:postgres@localhost:5432/appdb",
        pool_size=10,
        max_overflow=20,
        pool_pre_ping=True,
    )
    session_factory = async_sessionmaker(
        bind=engine,
        expire_on_commit=False,  # 비동기 ORM 필수 권장 설정
    )
    try:
        async with engine.begin() as conn:
            await conn.run_sync(Base.metadata.create_all)

        async with session_factory() as session:
            author = Author(name="Kim", books=[Book(title="Python Async")])
            session.add(author)
            await session.commit()
            print(f"저장 완료: id={author.id}, name={author.name}")

        authors = await get_authors_with_books(session_factory)
        for a in authors:
            print(a.name, [b.title for b in a.books])
    finally:
        await engine.dispose()


if __name__ == "__main__":
    asyncio.run(main())
```

> [!WARNING]
> **`AsyncSession`은 코루틴 간에 공유하면 안 됩니다!** `engine`과 `session_factory`는 앱 전역에서 재사용하지만, 실제 쿼리를 실행하는 `session`은 **요청/태스크마다 새로 생성**해 `async with session_factory() as session:`으로 짧게 쓰고 닫아야 합니다.

---

## 11.5 `redis.asyncio`로 캐싱, 파이프라인, Pub/Sub 구현

`redis-py` 4.2+부터는 별도 패키지(`aioredis`) 없이 `redis.asyncio`가 기본 내장되어 있습니다.

```bash
pip install redis
```

### Cache-Aside 패턴 + 파이프라인

여러 키를 조회·저장할 때는 `pipeline(transaction=False)`로 명령을 한 번에 묶어 왕복 지연(RTT)을 획기적으로 줄일 수 있습니다.

```python
import asyncio
import json
import redis.asyncio as redis


async def get_user_cached(client: redis.Redis, user_id: int) -> dict:
    key = f"user:{user_id}"
    cached = await client.get(key)
    if cached is not None:
        return json.loads(cached)

    # 실제로는 DB에서 조회
    await asyncio.sleep(0.05)
    user = {"id": user_id, "name": f"user-{user_id}"}

    # TTL(ex=60초)을 반드시 지정해 메모리 누수를 방지한다.
    await client.set(key, json.dumps(user), ex=60)
    return user


async def bulk_set_metrics(client: redis.Redis, metrics: dict[str, int]) -> None:
    async with client.pipeline(transaction=False) as pipe:
        for name, value in metrics.items():
            pipe.set(f"metric:{name}", value, ex=300)
        await pipe.execute()


async def main() -> None:
    client = redis.from_url(
        "redis://localhost:6379/0",
        encoding="utf-8",
        decode_responses=True,
        max_connections=20,
    )
    try:
        user1 = await get_user_cached(client, 42)
        user2 = await get_user_cached(client, 42)  # 캐시 히트
        print("user:", user1, user2)

        await bulk_set_metrics(client, {"cpu": 37, "mem": 64, "qps": 1200})
        values = await client.mget("metric:cpu", "metric:mem", "metric:qps")
        print("metrics:", values)
    finally:
        await client.aclose()


if __name__ == "__main__":
    asyncio.run(main())
```

### Pub/Sub 실시간 메시지 수신

```python
import asyncio
import redis.asyncio as redis


async def subscriber(client: redis.Redis, channel: str) -> None:
    async with client.pubsub() as pubsub:
        await pubsub.subscribe(channel)
        print(f"구독 시작: {channel}")
        async for message in pubsub.listen():
            if message["type"] != "message":
                continue
            print(f"수신 [{message['channel']}]: {message['data']}")
            if message["data"] == "stop":
                return


async def main() -> None:
    client = redis.from_url("redis://localhost:6379/0", decode_responses=True)
    try:
        sub_task = asyncio.create_task(subscriber(client, "jobs"))
        await asyncio.sleep(0.1)
        await client.publish("jobs", "job-101")
        await client.publish("jobs", "stop")
        await sub_task
    finally:
        await client.aclose()


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 11.6 실전 통합: 수명주기 관리 체크리스트

실무 서비스(FastAPI `lifespan`, 워커 데몬 등)에서는 외부 연결 자원을 `AsyncExitStack`이나 컨텍스트 매니저로 묶어 **시작 시 1회 생성, 종료 시 역순 정리**합니다.

- **커넥션 풀 크기 산정**: `DB max_connections`는 (애플리케이션 워커 프로세스 수 × `pool_size`)보다 여유 있게 커야 합니다.
- **헬스체크와 재연결**: SQLAlchemy는 `pool_pre_ping=True`, Redis는 타임아웃/소켓 keepalive 옵션을 켜 유휴 연결 끊김을 감지합니다.
- **트랜잭션 범위 최소화**: DB 트랜잭션(`async with conn.transaction():`) 안에서 **외부 HTTP 호출이나 `await asyncio.sleep()`을 절대 실행하지 마세요.** 느린 외부 API 하나가 DB 커넥션과 행 락(row lock)을 장시간 붙잡아 전체 서비스 장애로 번집니다.

---

## 11.7 흔한 실수와 안티패턴

1. **요청마다 `asyncpg.create_pool()` 또는 `redis.from_url()` 호출**
   - 커넥션 풀을 요청마다 만들고 버리면 TCP/인증 오버헤드와 DB `too many connections` 장애가 발생합니다.
2. **SQLAlchemy Async에서 암묵적 지연 로딩(Lazy Loading)**
   - 관계 필드 접근 시 `MissingGreenlet` 오류가 터집니다. 항상 `selectinload()` / `joinedload()`로 명시적 로딩하세요.
3. **운영 Redis에서 `KEYS *` 실행**
   - Redis는 단일 스레드로 명령을 처리합니다. 수백만 개의 키가 있는 환경에서 `KEYS *`는 수 초간 Redis 전체를 멈춥니다. 비동기 `client.scan_iter(match="user:*")`를 사용하세요.
4. **캐시 TTL 미지정**
   - `ex`나 `px` 없이 캐시를 쌓으면 Redis 메모리가 가득 차 `OOM` 또는 중요 키의 의도치 않은 eviction이 발생합니다.

---

## 요약

- 네트워크 소켓(`httpx`, `asyncpg`, `redis.asyncio`)은 이벤트 루프의 논블로킹 소켓과 직접 통합되며, 일반 파일(`aiofiles`)은 스레드풀 위임으로 이벤트 루프를 보호합니다.
- `asyncpg`는 `create_pool()`을 앱 전체에서 공유하고 `$1`, `$2` 파라미터 바인딩과 `transaction()`으로 안전하고 빠르게 쿼리합니다.
- SQLAlchemy 2.0 Async에서는 **`expire_on_commit=False`**, **요청별 `AsyncSession`**, 그리고 **`selectinload`/`joinedload`** 세 가지 원칙을 반드시 지킵니다.
- `redis.asyncio`에서는 `decode_responses=True`, TTL 지정, `pipeline()`, `scan_iter()`, 그리고 종료 시 `await client.aclose()`를 기본 습관으로 삼습니다.

---

## 연습문제

1. **비동기 로그 파서**: `aiofiles`를 사용해 1만 줄짜리 가상 로그 파일을 생성한 뒤, 라인 단위로 스트리밍하며 `ERROR` 레벨 로그의 시간대별 개수를 집계하는 코루틴을 작성하세요.
2. **배치 UPSERT 파이프라인**: `asyncpg`의 `executemany` 또는 `copy_records_to_table`을 사용해 1,000건의 레코드를 적재하는 벤치마크를 작성하고, 건별 `execute` 루프와 소요 시간을 비교하세요.
3. **Redis 스탬피드(Cache Stampede) 방지**: 10개의 코루틴이 동시에 만료된 키 `hot:item`을 조회할 때, DB 조회가 10번 모두 발생하지 않도록 `asyncio.Lock` 또는 키별 락을 결합한 Cache-Aside 함수를 작성하세요.
4. **안전한 `SCAN` 삭제 유틸리티**: `KEYS *`를 쓰지 않고 `redis.scan_iter(match="tmp:*", count=100)`와 파이프라인을 조합해 임시 키를 배치 단위로 삭제하는 코루틴을 구현하세요.

---

[◀ 이전: 10장. 비동기 HTTP 클라이언트: httpx와 aiohttp](ch10-비동기HTTP클라이언트_httpx와aiohttp.md) | [📖 목차](00-목차.md) | [다음: 12장. 블로킹 코드 오프로딩: to_thread와 Executor ▶](ch12-블로킹코드오프로딩_to_thread와Executor.md)
