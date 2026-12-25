# 10장. 비동기 HTTP 클라이언트: httpx와 aiohttp

[◀ 이전: 9장. 비동기 이터레이터와 제너레이터, 컨텍스트](ch09-비동기이터레이터와제너레이터_컨텍스트.md) | [📖 목차](00-목차.md) | [다음: 11장. 비동기 파일, DB, Redis 연동 ▶](ch11-비동기파일_DB_Redis연동.md)

---

실무 `asyncio` 애플리케이션에서 가장 흔한 I/O 대상은 외부 REST/GraphQL API와 마이크로서비스 간 HTTP 호출입니다. 동기 라이브러리인 `requests`를 `async def` 안에서 호출하면 이벤트 루프 전체가 멈춰 버리므로, 반드시 비동기 HTTP 클라이언트를 사용해야 합니다.

이 장에서는 Python 비동기 생태계의 양대 표준인 **`httpx`**와 **`aiohttp`**의 핵심 설정과 커넥션 풀 관리, `Semaphore` 기반 동시성 제한, 그리고 장애 확산을 막는 재시도·지수 백오프·지터(Jitter) 전략까지 실무 기준으로 정리합니다.

---

## 10.1 왜 `requests`는 `asyncio`에서 쓰면 안 되는가?

`requests.get()`은 소켓 연결, TLS 핸드셰이크, 응답 대기 동안 **OS 스레드를 블로킹**합니다. 이벤트 루프는 단일 스레드에서 수백 개의 코루틴을 번갈아 실행하므로, 단 한 번의 `requests.get()`이 2초 걸리면 그 2초 동안 다른 모든 API 요청, WebSocket 핑/퐁, 타이머가 함께 멈춥니다.

### `httpx` vs `aiohttp` 비교

| 비교 항목 | `httpx` | `aiohttp` |
| :--- | :--- | :--- |
| API 스타일 | `requests`와 매우 유사 (동기/비동기 모두 지원) | 비동기 전용, 명시적 컨텍스트 매니저 중심 |
| HTTP/2 지원 | 기본 지원 (`pip install "httpx[http2]"`) | 미지원 (HTTP/1.1 중심) |
| WebSocket 클라이언트/서버 | 클라이언트 미지원 | 내장 지원 (`ws_connect`, 서버 프레임워크 포함) |
| 처리량(Throughput) | 우수 (일반 API 호출에 충분) | 매우 우수 (고부하 스크래핑/프록시에서 강점) |
| 타임아웃 모델 | `connect`, `read`, `write`, `pool` 세분화 | `total`, `connect`, `sock_connect`, `sock_read` |
| FastAPI/ASGI 테스트 | `ASGITransport`로 네트워크 없이 인프로세스 테스트 가능 | `aiohttp.test_utils` 제공 |

**선택 기준 요약**:
- FastAPI/Starlette 기반 서비스, 동기·비동기 혼용 코드베이스, HTTP/2 필요, `requests`와 비슷한 직관적 API를 원하면 **`httpx`**.
- 초당 수만 건의 고동시성 크롤링·게이트웨이·WebSocket 클라이언트까지 한 라이브러리로 해결하고 싶다면 **`aiohttp`**.

---

## 10.2 `httpx.AsyncClient` 실무 가이드

`httpx`에서 가장 중요한 원칙은 **`AsyncClient`를 요청마다 생성하지 않고, 애플리케이션(또는 작업) 수명주기 동안 재사용하는 것**입니다. 재사용해야 TCP 커넥션과 TLS 세션이 풀에 유지되어 성능이 극적으로 좋아집니다.

```bash
pip install "httpx[http2]"
```

```python
import asyncio
import httpx


async def fetch_user(client: httpx.AsyncClient, user_id: int) -> dict:
    resp = await client.get(f"/users/{user_id}")
    resp.raise_for_status()
    return resp.json()


async def main() -> None:
    limits = httpx.Limits(
        max_connections=100,          # 전체 최대 동시 커넥션
        max_keepalive_connections=20, # 유휴 상태로 유지할 Keep-Alive 커넥션
        keepalive_expiry=30.0,        # 유휴 커넥션 만료 시간(초)
    )
    timeout = httpx.Timeout(
        connect=3.0,  # TCP/TLS 연결 제한
        read=10.0,    # 응답 바디 수신 대기 제한
        write=5.0,    # 요청 바디 전송 제한
        pool=2.0,     # 커넥션 풀에서 슬롯을 기다리는 제한
    )

    async with httpx.AsyncClient(
        base_url="https://jsonplaceholder.typicode.com",
        headers={"User-Agent": "my-async-service/1.0"},
        limits=limits,
        timeout=timeout,
        http2=True,
        follow_redirects=True,
    ) as client:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(fetch_user(client, uid)) for uid in range(1, 5)]

        for t in tasks:
            user = t.result()
            print(f"{user['id']}: {user['name']} ({user['email']})")


if __name__ == "__main__":
    asyncio.run(main())
```

### 대용량 응답 스트리밍 다운로드

파일 다운로드나 NDJSON/SSE 스트림처럼 응답이 클 때는 `resp.content`로 한꺼번에 메모리에 올리지 말고 `client.stream()`을 사용합니다.

```python
import httpx


async def download_stream(client: httpx.AsyncClient, url: str, target_path: str) -> int:
    total_bytes = 0
    async with client.stream("GET", url) as resp:
        resp.raise_for_status()
        with open(target_path, "wb") as f:
            async for chunk in resp.aiter_bytes(chunk_size=65_536):
                f.write(chunk)
                total_bytes += len(chunk)
    return total_bytes
```

---

## 10.3 `aiohttp.ClientSession` 실무 가이드

`aiohttp`는 `TCPConnector`와 `ClientTimeout`을 명시적으로 구성하는 것이 정석입니다.

```bash
pip install aiohttp
```

```python
import asyncio
import aiohttp


async def fetch_post(session: aiohttp.ClientSession, post_id: int) -> dict:
    async with session.get(f"/posts/{post_id}") as resp:
        resp.raise_for_status()
        return await resp.json()


async def main() -> None:
    connector = aiohttp.TCPConnector(
        limit=100,          # 전체 최대 동시 커넥션
        limit_per_host=20,  # 단일 호스트당 최대 동시 커넥션
        ttl_dns_cache=300,  # DNS 캐시 TTL(초)
        enable_cleanup_closed=True,
    )
    timeout = aiohttp.ClientTimeout(
        total=15.0,        # 요청 시작부터 완료까지 전체 제한
        connect=3.0,       # 풀 대기 + 연결
        sock_connect=3.0,  # 소켓 연결 자체
        sock_read=10.0,    # 데이터 읽기
    )

    async with aiohttp.ClientSession(
        base_url="https://jsonplaceholder.typicode.com",
        connector=connector,
        timeout=timeout,
        headers={"User-Agent": "my-aiohttp-worker/1.0"},
    ) as session:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(fetch_post(session, pid)) for pid in range(1, 5)]

        for t in tasks:
            post = t.result()
            print(f"[{post['id']}] {post['title'][:40]}")


if __name__ == "__main__":
    asyncio.run(main())
```

> [!NOTE]
> `aiohttp.ClientSession`은 생성 시 현재 실행 중인 이벤트 루프에 바인딩됩니다. 따라서 **모듈 전역 변수로 미리 `ClientSession()`을 생성하지 말고**, 반드시 `async def` 함수(예: FastAPI의 `lifespan`이나 `main()`) 내부에서 생성하고 `async with`로 닫아야 합니다.

---

## 10.4 대량 병렬 요청과 동시성 제어

URL 1,000개를 한꺼번에 `TaskGroup`에 넣으면 대상 서버에 DDoS 수준의 부하를 주거나 로컬 파일 디스크립터(FD) 고갈이 발생합니다. `asyncio.Semaphore`로 동시 비행 요청(in-flight request) 수를 제어하고, **부분 실패가 전체 배치를 중단시키지 않도록** 예외를 결과 객체로 감싸 반환하는 것이 실무 패턴입니다.

```mermaid
flowchart LR
    U["URL 1,000개"] --> S{"Semaphore(20)\n슬롯 획득"}
    S --> C["공유 AsyncClient\n커넥션 풀"]
    C --> API["외부 API 서버"]
    API --> R["성공/실패 결과 수집\n(부분 실패 격리)"]
```

```python
import asyncio
from dataclasses import dataclass
import httpx


@dataclass
class FetchResult:
    url: str
    status_code: int | None
    size: int
    error: str | None = None


async def fetch_one(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    url: str,
) -> FetchResult:
    async with sem:
        try:
            resp = await client.get(url)
            resp.raise_for_status()
            return FetchResult(url=url, status_code=resp.status_code, size=len(resp.content))
        except httpx.HTTPStatusError as exc:
            return FetchResult(url=url, status_code=exc.response.status_code, size=0, error=str(exc))
        except httpx.RequestError as exc:
            return FetchResult(url=url, status_code=None, size=0, error=type(exc).__name__)


async def fetch_all(urls: list[str], max_concurrency: int = 10) -> list[FetchResult]:
    sem = asyncio.Semaphore(max_concurrency)
    limits = httpx.Limits(
        max_connections=max_concurrency,
        max_keepalive_connections=max_concurrency,
    )
    timeout = httpx.Timeout(connect=3.0, read=10.0, write=5.0, pool=5.0)

    async with httpx.AsyncClient(limits=limits, timeout=timeout) as client:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(fetch_one(client, sem, u)) for u in urls]
    return [t.result() for t in tasks]


async def main() -> None:
    urls = [
        f"https://jsonplaceholder.typicode.com/todos/{i}"
        for i in range(1, 21)
    ]
    results = await fetch_all(urls, max_concurrency=5)
    ok = sum(1 for r in results if r.error is None)
    print(f"총 {len(results)}건 중 성공 {ok}건, 실패 {len(results) - ok}건")


if __name__ == "__main__":
    asyncio.run(main())
```

`Semaphore(max_concurrency)`와 `Limits(max_connections=max_concurrency)`를 맞추면 커넥션 풀 대기(`PoolTimeout`)와 소켓 폭주를 동시에 예방할 수 있습니다.

---

## 10.5 재시도(Retry), 지수 백오프, 지터(Jitter)

외부 API는 일시적인 네트워크 끊김, `429 Too Many Requests`, `502`/`503`/`504`를 언제든 반환할 수 있습니다. 하지만 **모든 오류를 무조건 즉시 재시도**하면 장애가 난 서버를 더 강하게 때리는 **재시도 폭풍(Retry Storm)**이 일어납니다.

실무 재시도의 4대 원칙:
1. **일시적 오류만 재시도**: `400`, `401`, `403`, `404` 같은 클라이언트 오류는 재시도하지 않습니다.
2. **멱등성(Idempotency) 확인**: `GET`/`PUT`/`DELETE`는 비교적 안전하지만, `POST`는 서버가 멱등성 키(`Idempotency-Key`)를 지원할 때만 재시도합니다.
3. **`Retry-After` 헤더 존중**: `429` 응답에 `Retry-After`가 있으면 해당 시간을 우선 사용합니다.
4. **지수 백오프 + 풀 지터(Full Jitter)**: 여러 클라이언트가 동시에 재시도하지 않도록 `random.uniform(0, min(cap, base * 2**attempt))`로 대기 시간을 분산합니다.

```python
import asyncio
import random
import httpx

RETRYABLE_STATUS = {429, 502, 503, 504}


async def get_with_retry(
    client: httpx.AsyncClient,
    url: str,
    max_retries: int = 3,
    base_delay: float = 0.5,
    max_delay: float = 8.0,
) -> httpx.Response:
    for attempt in range(max_retries + 1):
        try:
            resp = await client.get(url)
            if resp.status_code not in RETRYABLE_STATUS or attempt == max_retries:
                resp.raise_for_status()
                return resp

            # 429 응답의 Retry-After 헤더가 있으면 우선 존중
            retry_after = resp.headers.get("Retry-After")
            if retry_after and retry_after.isdigit():
                delay = min(float(retry_after), max_delay)
            else:
                delay = random.uniform(0, min(max_delay, base_delay * (2 ** attempt)))

            print(f"[재시도 {attempt + 1}/{max_retries}] HTTP {resp.status_code}, {delay:.2f}s 대기")
            await asyncio.sleep(delay)

        except httpx.TransportError as exc:
            if attempt == max_retries:
                raise
            delay = random.uniform(0, min(max_delay, base_delay * (2 ** attempt)))
            print(f"[재시도 {attempt + 1}/{max_retries}] {type(exc).__name__}, {delay:.2f}s 대기")
            await asyncio.sleep(delay)

    raise RuntimeError("unreachable")
```

> [!TIP]
> 상용 서비스에서는 위 로직을 직접 유지보수하는 대신 검증된 라이브러리인 `tenacity`의 `@retry` 데코레이터와 함께 사용하는 것도 좋은 선택입니다. 단, 내부에서 `Retry-After` 파싱과 멱등성 체크를 명시적으로 통제해야 할 때는 위 헬퍼 함수가 더 투명합니다.

---

## 10.6 흔한 실수와 안티패턴

1. **요청마다 `AsyncClient()` / `ClientSession()` 생성**
   - 매 요청마다 TCP 3-way handshake + TLS 핸드셰이크를 반복하고, `TIME_WAIT` 소켓이 쌓여 성능이 수 배 이상 저하됩니다.
2. **타임아웃 미설정**
   - 상대 서버가 응답 없이 멈추면 코루틴과 커넥션 슬롯이 영구 점유됩니다. 반드시 `connect`/`read`/`total` 타임아웃을 명시하세요.
3. **Semaphore 획득 전에 커넥션 풀 대기 발생**
   - `Semaphore`는 요청을 보내는 코루틴의 전체 동시 실행 수를 줄이는 데 효과적입니다. 반대로 `async with sem:` 안에서 수 분짜리 CPU 작업을 하면 불필요하게 HTTP 슬롯을 점유하게 되므로 **네트워크 호출 구간만** 감싸야 합니다.
4. **대용량 다운로드에서 `.content` / `.read()` 호출**
   - 500MB 파일을 동시에 10개 `.content`로 읽으면 순식간에 5GB RAM이 소모됩니다. 스트리밍 API(`aiter_bytes`, `iter_chunked`)를 사용하세요.

---

## 요약

- `requests`는 이벤트 루프를 블로킹하므로 비동기 코드에서는 `httpx.AsyncClient` 또는 `aiohttp.ClientSession`을 사용합니다.
- 두 라이브러리 모두 **클라이언트/세션 객체를 재사용**해야 커넥션 풀과 Keep-Alive의 이점을 얻을 수 있습니다.
- `Limits` / `TCPConnector`, 명시적 `Timeout`, 그리고 `asyncio.Semaphore`를 함께 조합해 외부 서버와 로컬 자원을 동시에 보호합니다.
- 재시도는 일시적 오류(`429`, `5xx`, 전송 오류)에만 한정하고, `Retry-After` 헤더와 **지수 백오프 + 풀 지터**를 적용해 재시도 폭풍을 예방합니다.

---

## 연습문제

1. **클라이언트 재사용 벤치마크**: 동일한 엔드포인트 20건을 요청할 때 (a) 매 요청마다 `httpx.AsyncClient()`를 새로 생성하는 방식과 (b) 단일 클라이언트를 재사용하는 방식의 총 소요 시간을 측정해 비교하세요.
2. **호스트별 동시성 제한**: 여러 도메인(`api-a`, `api-b`)의 URL 목록이 섞여 있을 때, 전체 동시성은 10으로 제한하되 **도메인당 동시성은 2로 제한**하는 스케줄러를 `dict[str, asyncio.Semaphore]`로 구현하세요.
3. **`get_with_retry` 단위 테스트**: `httpx.MockTransport`를 사용해 첫 2번은 `503 Service Unavailable`, 3번째는 `200 OK`를 반환하는 모의 서버를 만들고, 재시도 로직이 성공하는지 검증하세요.
4. **`aiohttp` 스트리밍 해시 계산**: `aiohttp.ClientSession`으로 바이너리 응답을 `iter_chunked(8192)`로 읽어 메모리에 전체를 올리지 않고 SHA-256 해시를 계산하는 코루틴을 작성하세요.

---

[◀ 이전: 9장. 비동기 이터레이터와 제너레이터, 컨텍스트](ch09-비동기이터레이터와제너레이터_컨텍스트.md) | [📖 목차](00-목차.md) | [다음: 11장. 비동기 파일, DB, Redis 연동 ▶](ch11-비동기파일_DB_Redis연동.md)
