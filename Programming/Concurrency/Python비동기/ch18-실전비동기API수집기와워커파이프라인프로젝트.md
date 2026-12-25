# 18장. 실전 비동기 API 수집기와 워커 파이프라인 프로젝트

[◀ 이전: 17장. 테스트, 디버깅과 성능 프로파일링](ch17-테스트_디버깅과성능프로파일링.md) | [📖 목차](00-목차.md) | [다음: 부록. Python 비동기·동시성 실무 치트시트와 트러블슈팅 ▶](appendix-부록.md)

---

이번 장에서는 책에서 배운 모든 개념을 하나로 묶어 **프로덕션 수준의 비동기 API 수집기 및 워커 파이프라인**을 처음부터 끝까지 완성합니다. 외부 API를 대량으로 호출하면서도 **속도 제한(Rate Limiting), 지수 백오프 재시도, 유계 큐 기반 백프레셔, 부분 실패 격리(DLQ), 배치 저장, 우아한 종료(Graceful Shutdown), 실시간 지표 리포트**를 모두 갖춘 실전 아키텍처입니다.

---

## 18.1 프로젝트 목표와 전체 아키텍처

수집할 대상 URL(또는 아이템 ID)이 수만 건에 달한다고 가정해 봅시다. 단순히 `asyncio.gather()`로 모든 요청을 한꺼번에 던지면 다음과 같은 사고가 납니다.

- 외부 API 서버가 `429 Too Many Requests`를 반환하며 IP를 차단
- 메모리와 열린 소켓이 폭주해 `Too many open files` 또는 OOM 발생
- 1건의 일시적 네트워크 오류로 전체 `TaskGroup`이 취소되어 기존 수집 결과까지 유실

이를 해결하기 위해 3단계 **유계 큐(Bounded Queue) 워커 파이프라인**을 설계합니다.

```mermaid
flowchart LR
    P["Producer\n(수집 대상 생성)"] --> Q1[("fetch_queue\n(maxsize=200)")]
    Q1 --> F1["Fetcher Worker 1..N\n(RateLimiter + Retry)"]
    F1 -->|"실패/초과"| DLQ["DLQ 기록기\n(JSONL 파일)"]
    F1 --> Q2[("process_queue\n(maxsize=200)")]
    Q2 --> W1["Processor Worker 1..M\n(정규화·검증)"]
    W1 --> Q3[("write_queue\n(maxsize=500)")]
    Q3 --> S["Batch Writer\n(배치 적재/플러시)"]
```

### 권장 디렉터리 구조

```text
async_collector/
├── pyproject.toml
├── src/
│   └── collector/
│       ├── __init__.py
│       ├── models.py        # 설정, 도메인 모델, 통계 카운터
│       ├── rate_limiter.py  # 토큰 버킷 레이트 리미터
│       ├── client.py        # 재시도·백오프·429 처리 HTTP 클라이언트
│       ├── pipeline.py      # 3단계 유계 큐 워커 파이프라인
│       └── main.py          # 실행 진입점 및 시그널 처리
└── tests/
    └── test_pipeline.py
```

---

## 18.2 설정 모델과 도메인 데이터 클래스

파이프라인의 모든 동시성 파라미터(큐 크기, 워커 수, RPS, 배치 크기)를 `AppConfig` 한곳에 모아 튜닝과 테스트를 쉽게 만듭니다. 메모리 효율을 위해 `dataclass(slots=True)`를 사용합니다.

```python
# src/collector/models.py
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Any


@dataclass(slots=True, frozen=True)
class AppConfig:
    base_url: str
    item_ids: list[int]
    fetcher_workers: int = 8
    processor_workers: int = 2
    max_rps: float = 20.0
    max_retries: int = 3
    request_timeout_sec: float = 5.0
    fetch_queue_size: int = 200
    process_queue_size: int = 200
    write_queue_size: int = 500
    batch_size: int = 25


@dataclass(slots=True, frozen=True)
class FetchResult:
    item_id: int
    payload: dict[str, Any]
    fetched_at: datetime = field(default_factory=lambda: datetime.now(timezone.utc))


@dataclass(slots=True, frozen=True)
class ProcessedRecord:
    item_id: int
    title: str
    score: float
    fetched_at: str


@dataclass(slots=True)
class FailedItem:
    item_id: int
    reason: str
    attempts: int


@dataclass(slots=True)
class PipelineStats:
    total_scheduled: int = 0
    fetched: int = 0
    processed: int = 0
    written: int = 0
    failed: int = 0
    retries: int = 0
```

---

## 18.3 토큰 버킷 레이트 리미터와 회복탄력적 HTTP 클라이언트

외부 API의 호출 제한을 안정적으로 지키기 위해 **토큰 버킷(Token Bucket)** 알고리즘을 `asyncio.Lock`과 `time.monotonic()`으로 구현합니다.

```python
# src/collector/rate_limiter.py
import asyncio
import time


class TokenBucketRateLimiter:
    """초당 rate 개의 토큰을 보충하는 비동기 토큰 버킷."""

    def __init__(self, rate: float, capacity: float | None = None) -> None:
        if rate <= 0:
            raise ValueError("rate는 0보다 커야 합니다.")
        self._rate = rate
        self._capacity = capacity if capacity is not None else max(1.0, rate)
        self._tokens = self._capacity
        self._updated_at = time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self, tokens: float = 1.0) -> None:
        while True:
            async with self._lock:
                now = time.monotonic()
                elapsed = now - self._updated_at
                self._updated_at = now
                self._tokens = min(self._capacity, self._tokens + elapsed * self._rate)

                if self._tokens >= tokens:
                    self._tokens -= tokens
                    return

                wait_time = (tokens - self._tokens) / self._rate

            # 락을 푼 상태에서 대기해 다른 코루틴이 차단되지 않게 함
            await asyncio.sleep(wait_time)
```

이제 `httpx.AsyncClient` 위에 레이트 리미터, **Full Jitter 지수 백오프**, **`429 Retry-After` 헤더** 처리, 일시적 오류와 영구 오류(404 등) 구분을 결합합니다.

```python
# src/collector/client.py
import asyncio
import random
from typing import Any

import httpx

from .models import FetchResult, PipelineStats
from .rate_limiter import TokenBucketRateLimiter

RETRYABLE_STATUS_CODES = {429, 500, 502, 503, 504}


class PermanentFetchError(Exception):
    """재시도해도 복구되지 않는 오류(예: 400, 404)."""


class ResilientApiClient:
    def __init__(
        self,
        http: httpx.AsyncClient,
        limiter: TokenBucketRateLimiter,
        stats: PipelineStats,
        *,
        max_retries: int = 3,
        timeout_sec: float = 5.0,
    ) -> None:
        self._http = http
        self._limiter = limiter
        self._stats = stats
        self._max_retries = max_retries
        self._timeout_sec = timeout_sec

    async def fetch_item(self, item_id: int) -> FetchResult:
        last_error: Exception | None = None

        for attempt in range(1, self._max_retries + 2):
            await self._limiter.acquire()
            try:
                async with asyncio.timeout(self._timeout_sec):
                    resp = await self._http.get(f"/items/{item_id}")

                if resp.status_code == 200:
                    data: dict[str, Any] = resp.json()
                    return FetchResult(item_id=item_id, payload=data)

                if resp.status_code not in RETRYABLE_STATUS_CODES:
                    raise PermanentFetchError(f"HTTP {resp.status_code} (item_id={item_id})")

                last_error = httpx.HTTPStatusError(
                    f"HTTP {resp.status_code}",
                    request=resp.request,
                    response=resp,
                )
                retry_after = self._parse_retry_after(resp.headers.get("Retry-After"))
            except PermanentFetchError:
                raise
            except (httpx.TransportError, TimeoutError, ValueError) as exc:
                last_error = exc
                retry_after = None

            if attempt > self._max_retries:
                break

            self._stats.retries += 1
            delay = retry_after if retry_after is not None else self._backoff_with_jitter(attempt)
            await asyncio.sleep(delay)

        raise RuntimeError(f"최대 재시도 초과(item_id={item_id}): {last_error}") from last_error

    @staticmethod
    def _parse_retry_after(header_value: str | None) -> float | None:
        if not header_value:
            return None
        try:
            return max(0.0, float(header_value))
        except ValueError:
            return None

    @staticmethod
    def _backoff_with_jitter(attempt: int) -> float:
        base = min(8.0, 0.2 * (2 ** (attempt - 1)))
        return random.uniform(0.0, base)  # Full Jitter로 재시도 폭주 방지
```

---

## 18.4 유계 큐 기반 3단계 워커 파이프라인

이제 **Producer → Fetcher → Processor → Batch Writer**를 연결하고, 단계별 센티넬(`None`) 또는 `queue.join()`으로 한 건의 유실 없이 정상 종료되도록 조율합니다.

```python
# src/collector/pipeline.py
import asyncio
import json
import logging
from pathlib import Path

from .client import PermanentFetchError, ResilientApiClient
from .models import (
    AppConfig,
    FailedItem,
    FetchResult,
    PipelineStats,
    ProcessedRecord,
)

logger = logging.getLogger("collector.pipeline")
_SENTINEL = object()


def transform_record(raw: FetchResult) -> ProcessedRecord:
    """외부 API 응답을 내부 저장 스키마로 정규화한다."""
    title = str(raw.payload.get("title", "")).strip()
    if not title:
        raise ValueError("필수 필드 'title' 누락")
    score = round(float(raw.payload.get("score", 0.0)), 2)
    return ProcessedRecord(
        item_id=raw.item_id,
        title=title,
        score=score,
        fetched_at=raw.fetched_at.isoformat(),
    )


class CollectorPipeline:
    def __init__(
        self,
        config: AppConfig,
        client: ResilientApiClient,
        output_path: Path,
        dlq_path: Path,
    ) -> None:
        self._cfg = config
        self._client = client
        self._output_path = output_path
        self._dlq_path = dlq_path
        self.stats = PipelineStats()

        self._fetch_q: asyncio.Queue[int | object] = asyncio.Queue(config.fetch_queue_size)
        self._process_q: asyncio.Queue[FetchResult | object] = asyncio.Queue(
            config.process_queue_size
        )
        self._write_q: asyncio.Queue[ProcessedRecord | object] = asyncio.Queue(
            config.write_queue_size
        )
        self._dlq_lock = asyncio.Lock()

    async def _record_dlq(self, item: FailedItem) -> None:
        line = json.dumps(
            {"item_id": item.item_id, "reason": item.reason, "attempts": item.attempts},
            ensure_ascii=False,
        )
        async with self._dlq_lock:
            await asyncio.to_thread(self._append_lines, self._dlq_path, [line])

    @staticmethod
    def _append_lines(path: Path, lines: list[str]) -> None:
        path.parent.mkdir(parents=True, exist_ok=True)
        with path.open("a", encoding="utf-8") as fp:
            fp.write("\n".join(lines) + "\n")

    async def _producer(self, stop_event: asyncio.Event) -> None:
        try:
            for item_id in self._cfg.item_ids:
                if stop_event.is_set():
                    logger.info("중단 신호 감지 -> 신규 작업 투입 중지")
                    break
                await self._fetch_q.put(item_id)
                self.stats.total_scheduled += 1
        finally:
            for _ in range(self._cfg.fetcher_workers):
                await self._fetch_q.put(_SENTINEL)

    async def _fetcher_worker(self, worker_id: int) -> None:
        while True:
            item = await self._fetch_q.get()
            try:
                if item is _SENTINEL:
                    return
                assert isinstance(item, int)
                try:
                    result = await self._client.fetch_item(item)
                except PermanentFetchError as exc:
                    self.stats.failed += 1
                    await self._record_dlq(FailedItem(item, str(exc), 1))
                    continue
                except Exception as exc:
                    self.stats.failed += 1
                    await self._record_dlq(
                        FailedItem(item, str(exc), self._cfg.max_retries + 1)
                    )
                    continue

                self.stats.fetched += 1
                await self._process_q.put(result)
            finally:
                self._fetch_q.task_done()

    async def _processor_worker(self, worker_id: int) -> None:
        while True:
            raw = await self._process_q.get()
            try:
                if raw is _SENTINEL:
                    return
                assert isinstance(raw, FetchResult)
                try:
                    record = transform_record(raw)
                except Exception as exc:
                    self.stats.failed += 1
                    await self._record_dlq(FailedItem(raw.item_id, f"변환 오류: {exc}", 1))
                    continue

                self.stats.processed += 1
                await self._write_q.put(record)
            finally:
                self._process_q.task_done()

    async def _batch_writer(self) -> None:
        buffer: list[str] = []

        async def flush() -> None:
            if not buffer:
                return
            await asyncio.to_thread(self._append_lines, self._output_path, buffer.copy())
            self.stats.written += len(buffer)
            buffer.clear()

        try:
            while True:
                item = await self._write_q.get()
                try:
                    if item is _SENTINEL:
                        await flush()
                        return
                    assert isinstance(item, ProcessedRecord)
                    buffer.append(
                        json.dumps(
                            {
                                "item_id": item.item_id,
                                "title": item.title,
                                "score": item.score,
                                "fetched_at": item.fetched_at,
                            },
                            ensure_ascii=False,
                        )
                    )
                    if len(buffer) >= self._cfg.batch_size:
                        await flush()
                finally:
                    self._write_q.task_done()
        except asyncio.CancelledError:
            await flush()
            raise

    async def run(self, stop_event: asyncio.Event | None = None) -> PipelineStats:
        stop = stop_event or asyncio.Event()

        producer_task = asyncio.create_task(self._producer(stop), name="producer")
        fetchers = [
            asyncio.create_task(self._fetcher_worker(i), name=f"fetcher-{i}")
            for i in range(self._cfg.fetcher_workers)
        ]
        processors = [
            asyncio.create_task(self._processor_worker(i), name=f"processor-{i}")
            for i in range(self._cfg.processor_workers)
        ]
        writer_task = asyncio.create_task(self._batch_writer(), name="batch-writer")

        # 단계별 드레인(Drain) 순서 보장
        await producer_task
        await asyncio.gather(*fetchers)

        for _ in range(self._cfg.processor_workers):
            await self._process_q.put(_SENTINEL)
        await asyncio.gather(*processors)

        await self._write_q.put(_SENTINEL)
        await writer_task

        return self.stats
```

> [!NOTE]
> `batch_writer`의 `except asyncio.CancelledError: await flush(); raise` 블록 덕분에, 예기치 않은 취소 상황이 발생해도 메모리에 쌓여 있던 마지막 배치를 디스크에 안전하게 기록하고 종료됩니다. 또한 파일 쓰기 I/O는 `asyncio.to_thread()`로 오프로딩해 이벤트 루프를 막지 않습니다.

---

## 18.5 실행 진입점, 시그널 처리 및 MockTransport 통합 데모

외부 네트워크 없이도 파이프라인 전체를 즉시 실행하고 검증할 수 있도록 `httpx.MockTransport`를 활용한 실행 예제를 작성합니다.

```python
# src/collector/main.py
import asyncio
import logging
import signal
import time
from pathlib import Path

import httpx

from .client import ResilientApiClient
from .models import AppConfig
from .pipeline import CollectorPipeline
from .rate_limiter import TokenBucketRateLimiter


def build_demo_transport() -> httpx.MockTransport:
    """성공/일시 실패(429, 503)/영구 실패(404)를 섞어 반환하는 데모 트랜스포트."""
    attempts: dict[int, int] = {}

    async def handler(request: httpx.Request) -> httpx.Response:
        await asyncio.sleep(0.02)  # 네트워크 지연 시뮬레이션
        item_id = int(request.url.path.rsplit("/", 1)[-1])
        attempts[item_id] = attempts.get(item_id, 0) + 1

        if item_id % 17 == 0:
            return httpx.Response(404, json={"error": "not found"})
        if item_id % 10 == 0 and attempts[item_id] == 1:
            return httpx.Response(429, headers={"Retry-After": "0.05"})
        if item_id % 13 == 0 and attempts[item_id] <= 2:
            return httpx.Response(503, json={"error": "temporary"})

        return httpx.Response(200, json={"title": f"Item #{item_id}", "score": item_id * 1.5})

    return httpx.MockTransport(handler)


async def run_demo() -> None:
    cfg = AppConfig(
        base_url="https://api.example.local",
        item_ids=list(range(1, 101)),
        fetcher_workers=10,
        processor_workers=2,
        max_rps=80.0,
        max_retries=3,
        batch_size=20,
    )

    stop_event = asyncio.Event()
    loop = asyncio.get_running_loop()
    for sig in (signal.SIGINT, signal.SIGTERM):
        try:
            loop.add_signal_handler(sig, stop_event.set)
        except NotImplementedError:
            pass

    output_path = Path("out/items.jsonl")
    dlq_path = Path("out/dlq.jsonl")
    for p in (output_path, dlq_path):
        if p.exists():
            p.unlink()

    limiter = TokenBucketRateLimiter(rate=cfg.max_rps)
    limits = httpx.Limits(max_connections=cfg.fetcher_workers * 2, max_keepalive_connections=cfg.fetcher_workers)

    t0 = time.perf_counter()
    async with httpx.AsyncClient(
        base_url=cfg.base_url,
        transport=build_demo_transport(),
        limits=limits,
    ) as http:
        client = ResilientApiClient(http, limiter, stats := _dummy_or_real(), max_retries=cfg.max_retries)
        pipeline = CollectorPipeline(cfg, client, output_path, dlq_path)
        client._stats = pipeline.stats  # 파이프라인 통계 객체 공유
        result = await pipeline.run(stop_event)

    elapsed = time.perf_counter() - t0
    print(
        f"완료 ({elapsed:.2f}s) | scheduled={result.total_scheduled} "
        f"written={result.written} failed={result.failed} retries={result.retries}"
    )


def _dummy_or_real():
    from .models import PipelineStats
    return PipelineStats()


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
    asyncio.run(run_demo())
```

실행 결과 예시:

```text
완료 (1.42s) | scheduled=100 written=95 failed=5 retries=24
```

(100건 중 17의 배수 5건은 영구 실패로 `out/dlq.jsonl`에 격리되고, 429·503이 발생한 항목들은 자동 재시도 후 모두 `out/items.jsonl`에 정상 저장됩니다.)

---

## 18.6 프로덕션 확장 아이디어

이 프로젝트를 실제 서비스 수준으로 확장할 때는 다음 요소를 단계적으로 추가해 보세요.

1. **CPU 바운드 파싱 분리**: HTML/대용량 JSON 파싱이나 임베딩 계산이 무겁다면 `_processor_worker` 내부에서 `ProcessPoolExecutor`(14장)나 Python 3.13 자유 스레드(15장)를 활용합니다.
2. **DB 배치 업서트(Upsert)**: 파일 출력 대신 `asyncpg`의 `executemany()`/`COPY` 또는 `aiosqlite` 트랜잭션 배치로 교체해 멱등성을 보장합니다.
3. **체크포인트와 재개**: 수집 완료된 `item_id`를 SQLite나 Redis Set에 기록해 프로세스가 재시작되어도 중단 지점부터 이어서 수집합니다.
4. **실시간 대시보드**: 16장의 WebSocket 서버를 같은 이벤트 루프에 함께 띄우고, 1초마다 `PipelineStats` 스냅샷을 브라우저로 푸시해 모니터링합니다.

---

## 요약

- 대량 비동기 API 수집기는 **유계 큐(Bounded Queue)**로 단계를 분리해야 백프레셔와 메모리 안정성을 동시에 확보할 수 있습니다.
- `TokenBucketRateLimiter`와 Full Jitter 지수 백오프, `Retry-After` 헤더 존중을 결합하면 외부 API를 안전하고 빠르게 호출할 수 있습니다.
- 영구 실패와 최대 재시도 초과 항목은 예외로 파이프라인을 중단시키는 대신 **DLQ(Dead Letter Queue)**에 격리해 전체 처리율을 지킵니다.
- `httpx.MockTransport`를 활용하면 외부 네트워크 의존성 없이 재시도·실패 격리·배치 플러시까지 통합 테스트할 수 있습니다.

---

## 연습문제

1. **의존성 주입 정리**: `main.py`에서 `client._stats = pipeline.stats`처럼 내부 속성을 덮어쓰지 않도록 `PipelineStats`를 생성자에서 먼저 만들고 두 객체에 주입하는 깔끔한 구조로 리팩터링하세요.
2. **시간 기반 배치 플러시**: 현재 `_batch_writer`는 `batch_size`가 찰 때만 저장합니다. `asyncio.wait_for(self._write_q.get(), timeout=2.0)`을 적용해 소량 데이터가 들어와도 최대 2초마다 디스크에 플러시되도록 개선하세요.
3. **통합 테스트 작성**: `pytest-asyncio`와 `tmp_path` 픽스처를 사용해 `CollectorPipeline`을 실행하고, `written + failed == total_scheduled` 불변식과 DLQ 파일 내용을 검증하는 테스트를 작성하세요.
4. **주기적 진행률 로거**: 파이프라인 실행 동안 0.5초마다 현재 `fetched`, `written`, `retries`, 각 큐의 `qsize()`를 출력하는 모니터링 태스크를 추가하고 종료 시 깔끔하게 취소하세요.

---

[◀ 이전: 17장. 테스트, 디버깅과 성능 프로파일링](ch17-테스트_디버깅과성능프로파일링.md) | [📖 목차](00-목차.md) | [다음: 부록. Python 비동기·동시성 실무 치트시트와 트러블슈팅 ▶](appendix-부록.md)
