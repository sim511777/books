# 14장. Redis 캐싱과 레이트 리미팅

[◀ 이전: 13장. WebSocket과 SSE](ch13-WebSocket과SSE.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트 전략: pytest ▶](ch15-테스트전략_pytest.md)

---

데이터베이스 조회 속도가 API 전체 응답 시간의 병목이 되거나, 악의적·비정상적 트래픽이 서버를 마비시키는 것을 막기 위해 프로덕션 FastAPI 서비스는 거의 필수적으로 **Redis**를 도입합니다.

이 장에서는 `redis.asyncio` 클라이언트를 FastAPI `lifespan`에 통합하는 방법부터, **Cache-Aside 데코레이터**, **안전한 캐시 무효화 전략**, 그리고 **Lua 스크립트 기반 원자적 레이트 리미팅**까지 실전 코드를 중심으로 살펴봅니다.

---

## 14.1 `redis.asyncio` 연결 풀과 `lifespan` 통합

Redis 연결은 매 요청마다 새로 맺지 말고 애플리케이션 수명주기 동안 공유하는 **비동기 연결 풀**을 사용해야 합니다.

```bash
pip install "redis[hiredis]>=5.0"
```

```python
# app/core/redis.py
from collections.abc import AsyncGenerator
from fastapi import Request
from redis.asyncio import ConnectionPool, Redis

REDIS_URL = "redis://localhost:6379/0"


def create_redis_client(url: str = REDIS_URL) -> Redis:
    pool = ConnectionPool.from_url(
        url,
        decode_responses=True,  # bytes 대신 str 반환
        max_connections=50,
        socket_connect_timeout=2.0,
        socket_timeout=2.0,
    )
    return Redis(connection_pool=pool)


async def get_redis(request: Request) -> AsyncGenerator[Redis, None]:
    """FastAPI 의존성으로 공유 Redis 클라이언트를 제공합니다."""
    yield request.app.state.redis
```

`app/main.py`의 `lifespan`에서 연결을 초기화하고 종료 시 안전하게 풀을 닫습니다.

```python
# app/main_redis.py
from contextlib import asynccontextmanager
from fastapi import Depends, FastAPI
from redis.asyncio import Redis
from app.core.redis import create_redis_client, get_redis


@asynccontextmanager
async def lifespan(app: FastAPI):
    redis = create_redis_client()
    await redis.ping()  # 기동 시 연결 검증 (Fail-fast)
    app.state.redis = redis
    try:
        yield
    finally:
        await redis.aclose()


app = FastAPI(title="FastAPI + Redis Demo", lifespan=lifespan)


@app.get("/health/redis")
async def redis_health(redis: Redis = Depends(get_redis)):
    pong = await redis.ping()
    return {"redis": "ok" if pong else "down"}
```

---

## 14.2 Cache-Aside 패턴과 데코레이터 구현

가장 널리 쓰이는 캐싱 전략은 **Cache-Aside(Lazy Loading)**입니다.

```mermaid
flowchart TD
    Req[API 요청] --> Check{Redis 캐시 조회}
    Check -->|Cache Hit| Return[캐시 데이터 즉시 반환]
    Check -->|Cache Miss| DB[(DB 조회 / 연산)]
    DB --> Set[Redis SETEX + TTL 지터]
    Set --> Return2[데이터 반환]
```

실무에서 쓰기 좋은 Cache-Aside 데코레이터는 다음 조건을 만족해야 합니다.

1. **결정론적 캐시 키**: 함수 이름과 인자(정렬된 kwargs)를 해시하여 충돌과 키 길이 폭발을 방지합니다.
2. **TTL 지터(Jitter)**: 수많은 키가 동시에 만료되는 현상(Cache Avalanche)을 막기 위해 TTL에 임의의 오차를 더합니다.
3. **Fail-open**: Redis가 일시적으로 장애가 나더라도 전체 API가 죽지 않도록 예외를 로깅하고 원본 DB 조회로 폴백합니다.
4. **명시적 직렬화**: `pickle` 대신 보안상 안전한 **JSON**을 사용합니다.

```python
# app/core/cache.py
import functools
import hashlib
import json
import logging
import random
from collections.abc import Awaitable, Callable
from typing import Any, ParamSpec, TypeVar
from pydantic import BaseModel
from redis.asyncio import Redis
from redis.exceptions import RedisError

logger = logging.getLogger(__name__)
P = ParamSpec("P")
T = TypeVar("T")


def build_cache_key(prefix: str, *args: Any, **kwargs: Any) -> str:
    """인자를 정규화해 충돌이 적은 짧은 캐시 키를 생성합니다."""
    raw = json.dumps(
        {"args": args, "kwargs": kwargs},
        sort_keys=True,
        default=str,
        ensure_ascii=False,
    )
    digest = hashlib.sha256(raw.encode("utf-8")).hexdigest()[:16]
    return f"cache:{prefix}:{digest}"


def cache_aside(
    prefix: str,
    *,
    ttl: int = 60,
    jitter: int = 10,
    response_model: type[BaseModel] | None = None,
) -> Callable[[Callable[P, Awaitable[T]]], Callable[P, Awaitable[T]]]:
    """첫 번째 인자 또는 키워드 인자 `redis: Redis`를 사용하는 비동기 캐시 데코레이터."""

    def decorator(func: Callable[P, Awaitable[T]]) -> Callable[P, Awaitable[T]]:
        @functools.wraps(func)
        async def wrapper(*args: P.args, **kwargs: P.kwargs) -> T:
            redis: Redis | None = kwargs.get("redis")  # type: ignore[assignment]
            if redis is None:
                return await func(*args, **kwargs)

            key_kwargs = {k: v for k, v in kwargs.items() if k != "redis"}
            key = build_cache_key(prefix, *args, **key_kwargs)

            try:
                cached = await redis.get(key)
                if cached is not None:
                    data = json.loads(cached)
                    if response_model is not None:
                        return response_model.model_validate(data)  # type: ignore[return-value]
                    return data  # type: ignore[return-value]
            except RedisError as exc:
                logger.warning("Redis cache GET 실패 key=%s err=%s", key, exc)

            result = await func(*args, **kwargs)

            try:
                payload = (
                    result.model_dump(mode="json")
                    if isinstance(result, BaseModel)
                    else result
                )
                effective_ttl = ttl + random.randint(0, max(jitter, 0))
                await redis.set(key, json.dumps(payload, ensure_ascii=False), ex=effective_ttl)
            except RedisError as exc:
                logger.warning("Redis cache SET 실패 key=%s err=%s", key, exc)

            return result

        return wrapper

    return decorator
```

### 사용 예시

```python
# app/routers/products.py
from fastapi import APIRouter, Depends
from pydantic import BaseModel
from redis.asyncio import Redis
from app.core.cache import cache_aside
from app.core.redis import get_redis

router = APIRouter(prefix="/products", tags=["products"])


class ProductOut(BaseModel):
    id: int
    name: str
    price: int


@cache_aside("product_detail", ttl=120, jitter=15, response_model=ProductOut)
async def fetch_product(product_id: int, *, redis: Redis) -> ProductOut:
    # 실제로는 DB 비동기 쿼리 실행
    return ProductOut(id=product_id, name=f"상품 {product_id}", price=15000)


@router.get("/{product_id}", response_model=ProductOut)
async def get_product(product_id: int, redis: Redis = Depends(get_redis)):
    return await fetch_product(product_id, redis=redis)
```

---

## 14.3 캐시 무효화와 장애 방어 패턴

데이터가 변경(`POST`/`PUT`/`DELETE`)되면 오래된 캐시를 지워야 합니다.

### `KEYS *` 금지, `SCAN` 사용

운영 환경 Redis에서 `KEYS cache:product:*`를 실행하면 단일 스레드 이벤트 루프가 수백 ms 이상 멈춰 모든 서비스가 블로킹됩니다. 패턴 기반 무효화가 필요하면 반드시 `scan_iter()`를 사용하세요.

```python
# app/core/cache_invalidation.py
from redis.asyncio import Redis


async def invalidate_prefix(redis: Redis, pattern: str, batch_size: int = 200) -> int:
    """SCAN 기반으로 Redis를 블로킹하지 않고 패턴 일치 키를 삭제합니다."""
    deleted = 0
    batch: list[str] = []

    async for key in redis.scan_iter(match=pattern, count=batch_size):
        batch.append(key)
        if len(batch) >= batch_size:
            deleted += await redis.delete(*batch)
            batch.clear()

    if batch:
        deleted += await redis.delete(*batch)
    return deleted
```

> [!TIP]
> 대규모 서비스에서는 `SCAN`조차 비용이 클 수 있습니다. **네임스페이스 버전 키**(예: `catalog:version = 42`)를 두어 캐시 키에 버전을 포함시키면, 갱신 시 `INCR catalog:version` 한 번으로 전체 그룹을 O(1)에 무효화할 수 있습니다.

### 대표적인 캐시 장애와 대응

- **Cache Penetration (없는 데이터 반복 조회)**: DB에도 없는 ID(`-1`, 존재하지 않는 UUID)가 대량으로 들어오면 매번 DB를 때립니다. 빈 결과도 짧은 TTL(예: 15~30초)로 캐싱(Negative Caching)합니다.
- **Cache Stampede (핫 키 만료 시 동시 폭주)**: 인기 키가 만료되는 순간 수천 개 요청이 동시에 DB로 몰립니다. 짧은 TTL 분산 락(`SET lock:key 1 NX PX 3000`)으로 단 하나의 요청만 DB를 조회해 캐시를 채우게 합니다.

---

## 14.4 Lua 스크립트 기반 원자적 레이트 리미팅

레이트 리미터를 Python에서 `GET` → 비교 → `INCR` → `EXPIRE` 순서로 호출하면, 네트워크 왕복 사이에 동시 요청이 끼어들어 제한이 뚫리는 **경쟁 조건(Race Condition)**이 발생합니다. 특히 `INCR` 직후 프로세스가 죽으면 TTL이 없는 영구 키가 남을 수 있습니다.

Redis는 **Lua 스크립트를 단일 원자적 명령**으로 실행하므로 경쟁 조건을 완벽하게 제거할 수 있습니다.

### 고정 윈도우(Fixed Window) Lua 스크립트

```python
# app/core/rate_limit.py
import math
from fastapi import Depends, HTTPException, Request, Response, status
from redis.asyncio import Redis
from app.core.redis import get_redis

# 반환값: {현재 요청 수, 남은 TTL(초)}
FIXED_WINDOW_LUA = """
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[1]))
end
local ttl = redis.call('TTL', KEYS[1])
return {current, ttl}
"""


class RateLimiter:
    """클라이언트 IP 기준 고정 윈도우 레이트 리미터 의존성."""

    def __init__(self, limit: int = 60, window_seconds: int = 60) -> None:
        self.limit = limit
        self.window_seconds = window_seconds

    async def __call__(
        self,
        request: Request,
        response: Response,
        redis: Redis = Depends(get_redis),
    ) -> None:
        client_ip = request.client.host if request.client else "unknown"
        route_path = request.url.path
        key = f"rl:fw:{route_path}:{client_ip}"

        current, ttl = await redis.eval(
            FIXED_WINDOW_LUA,
            1,
            key,
            self.window_seconds,
        )
        remaining = max(self.limit - int(current), 0)
        reset_in = max(int(ttl), 1)

        response.headers["X-RateLimit-Limit"] = str(self.limit)
        response.headers["X-RateLimit-Remaining"] = str(remaining)
        response.headers["X-RateLimit-Reset"] = str(reset_in)

        if int(current) > self.limit:
            raise HTTPException(
                status_code=status.HTTP_429_TOO_MANY_REQUESTS,
                detail="요청 한도를 초과했습니다. 잠시 후 다시 시도해 주세요.",
                headers={
                    "Retry-After": str(math.ceil(reset_in)),
                    "X-RateLimit-Limit": str(self.limit),
                    "X-RateLimit-Remaining": "0",
                    "X-RateLimit-Reset": str(reset_in),
                },
            )
```

라우트에 의존성으로 붙이면 선언적으로 요청 제한을 적용할 수 있습니다.

```python
# app/routers/search.py
from fastapi import APIRouter, Depends
from app.core.rate_limit import RateLimiter

router = APIRouter(prefix="/search", tags=["search"])


@router.get(
    "",
    dependencies=[Depends(RateLimiter(limit=10, window_seconds=60))],
)
async def search_items(q: str):
    return {"query": q, "items": []}
```

### 알고리즘 선택 가이드

| 알고리즘 | 장점 | 단점 |
| --- | --- | --- |
| **Fixed Window** | 구현 단순, 키 1개로 메모리 최소 | 윈도우 경계에서 순간 2배 버스트 허용 |
| **Sliding Window Log (ZSET)** | 경계 버스트 없이 정확 | 요청마다 멤버 저장으로 메모리 사용량 증가 |
| **Token Bucket / GCRA** | 일정 버스트 허용 + 매끄러운 평균 속도 제어 | 구현 복잡도 약간 높음 |

> [!WARNING]
> 리버스 프록시(Nginx, Cloudflare, AWS ALB) 뒤에서는 `request.client.host`가 프록시 IP로 고정될 수 있습니다. 신뢰할 수 있는 프록시 목록을 확인한 뒤 `X-Forwarded-For` 헤더를 파싱하거나, 로그인 API라면 **사용자 ID + IP 조합**을 키로 사용하세요.

---

## 요약

- `redis.asyncio` 연결 풀은 `lifespan`에서 한 번 생성해 `app.state`에 저장하고 의존성으로 주입합니다.
- Cache-Aside 데코레이터는 JSON 직렬화, TTL 지터, Fail-open 예외 처리를 기본으로 갖추어야 합니다.
- 무효화 시 운영 환경에서 `KEYS *`는 절대 사용하지 말고 `SCAN` 또는 버전 네임스페이스 키를 사용합니다.
- 레이트 리미팅은 Lua 스크립트로 `INCR`과 `EXPIRE`를 원자적으로 묶어 경쟁 조건을 차단하고, `429` 응답에 `Retry-After`와 `X-RateLimit-*` 헤더를 제공합니다.

---

## 연습문제

1. `RateLimiter`를 확장하여 인증된 사용자는 `user:{user_id}`, 비인증 사용자는 `ip:{client_ip}`를 키로 사용하도록 수정해 보세요.
2. Redis `ZSET`(`ZREMRANGEBYSCORE`, `ZADD`, `ZCARD`, `EXPIRE`)과 Lua 스크립트를 사용해 **슬라이딩 윈도우 로그(Sliding Window Log)** 레이트 리미터를 구현해 보세요.
3. `cache_aside` 데코레이터에 **Negative Caching**(결과가 `None`일 때도 짧은 TTL로 캐싱) 옵션을 추가해 보세요.
4. 상품 수정(`PUT /products/{product_id}`) 엔드포인트에서 해당 단건 캐시와 목록 캐시 네임스페이스 버전을 함께 무효화하는 흐름을 작성해 보세요.

---

[◀ 이전: 13장. WebSocket과 SSE](ch13-WebSocket과SSE.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트 전략: pytest ▶](ch15-테스트전략_pytest.md)
