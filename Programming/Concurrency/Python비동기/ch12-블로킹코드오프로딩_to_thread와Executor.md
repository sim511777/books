# 12장. 블로킹 코드 오프로딩: to_thread와 Executor

[◀ 이전: 11장. 비동기 파일, DB, Redis 연동](ch11-비동기파일_DB_Redis연동.md) | [📖 목차](00-목차.md) | [다음: 13장. 멀티스레딩과 ThreadPoolExecutor ▶](ch13-멀티스레딩과ThreadPoolExecutor.md)

---

실무에서 `asyncio` 기반 서비스를 구축하다 보면 모든 라이브러리가 비동기를 지원하지는 않는다는 현실에 곧바로 부딪힌다. 오래된 사내 SDK, 동기식 ORM, `pandas`나 `openpyxl` 같은 데이터 처리 라이브러리, `Pillow` 이미지 리사이징, `bcrypt` 비밀번호 해싱 등은 호출하는 순간 이벤트 루프 스레드를 붙잡아 놓는다. 이 장에서는 이벤트 루프를 막지 않고 동기(블로킹) 코드를 안전하게 별도 스레드나 프로세스로 위임(offloading)하는 `asyncio.to_thread()`와 `loop.run_in_executor()`의 내부 동작과 실전 패턴을 다룬다.

---

## 12.1 블로킹 호출이 이벤트 루프에 미치는 영향

`asyncio`는 **단일 스레드 협력적 멀티태스킹(cooperative multitasking)** 모델로 동작한다. 어떤 코루틴이 `await`를 만나 이벤트 루프에 제어권을 양보하지 않고 동기적으로 오래 걸리는 작업을 수행하면, 같은 이벤트 루프에 등록된 다른 모든 태스크(헬스 체크, 다른 사용자의 HTTP 요청, 하트비트, 타임아웃 타이머)가 통째로 멈춘다.

```mermaid
flowchart LR
    subgraph Bad["블로킹 호출 직접 실행"]
        A1[Task A: 요청 처리] --> B1["time.sleep(2) / 무거운 연산"]
        B1 --> C1[Task B, C 대기...]
    end
    subgraph Good["Executor로 오프로딩"]
        A2[Task A: 요청 처리] -->|"await asyncio.to_thread(...)"| E["워커 스레드 / 프로세스 풀"]
        A2 --> C2[Task B, C 즉시 실행]
        E -->|"결과 Future 완료"| A2
    end
```

다음 예제는 동기 블로킹 함수가 동시 요청 처리 시간을 어떻게 망가뜨리는지 보여준다.

```python
import asyncio
import time


def blocking_io(task_id: int, delay: float = 1.0) -> str:
    """동기 블로킹 함수(예: 레거시 SDK, 동기 파일/네트워크 호출)."""
    time.sleep(delay)
    return f"task-{task_id} 완료"


async def bad_handler(task_id: int) -> None:
    start = time.perf_counter()
    result = blocking_io(task_id)  # 이벤트 루프를 1초간 점유!
    elapsed = time.perf_counter() - start
    print(f"[BAD] {result} (경과: {elapsed:.2f}s)")


async def good_handler(task_id: int) -> None:
    start = time.perf_counter()
    result = await asyncio.to_thread(blocking_io, task_id)
    elapsed = time.perf_counter() - start
    print(f"[GOOD] {result} (경과: {elapsed:.2f}s)")


async def main() -> None:
    t0 = time.perf_counter()
    await asyncio.gather(*(bad_handler(i) for i in range(3)))
    print(f"BAD 전체 소요: {time.perf_counter() - t0:.2f}s\n")

    t0 = time.perf_counter()
    await asyncio.gather(*(good_handler(i) for i in range(3)))
    print(f"GOOD 전체 소요: {time.perf_counter() - t0:.2f}s")


if __name__ == "__main__":
    asyncio.run(main())
```

실행 결과는 다음과 같다.

```text
[BAD] task-0 완료 (경과: 1.00s)
[BAD] task-1 완료 (경과: 1.00s)
[BAD] task-2 완료 (경과: 1.00s)
BAD 전체 소요: 3.00s

[GOOD] task-0 완료 (경과: 1.00s)
[GOOD] task-2 완료 (경과: 1.00s)
[GOOD] task-1 완료 (경과: 1.00s)
GOOD 전체 소요: 1.01s
```

`bad_handler`는 `asyncio.gather()`로 묶었음에도 실제로는 **직렬 실행**되어 3초가 걸렸다. 반면 `asyncio.to_thread()`를 사용한 `good_handler`는 별도 워커 스레드에서 `time.sleep`을 실행하는 동안 이벤트 루프가 즉시 제어권을 되찾아 1초 만에 3건을 모두 마쳤다.

> [!IMPORTANT]
> 블로킹 I/O는 수 밀리초(ms)만 넘어가도 p99 지연 시간을 크게 악화시킨다. Python 디버그 모드(`asyncio.run(main(), debug=True)` 또는 `PYTHONASYNCIODEBUG=1`)를 켜면 이벤트 루프가 **100ms 이상** 블로킹될 때마다 `Executing <Task ...> took 0.xxx seconds` 경고를 출력해 병목을 빠르게 찾을 수 있다.

---

## 12.2 `asyncio.to_thread()` 심층 이해

Python 3.9에 도입된 `asyncio.to_thread(func, /, *args, **kwargs)`는 블로킹 함수를 별도 스레드에서 실행하고 결과를 `await`할 수 있게 해 주는 고수준 API다. 내부 구현은 생각보다 간결하고 중요한 설계 디테일을 담고 있다.

```python
# CPython Lib/asyncio/threads.py 의 핵심 동작 개념
import contextvars
import functools
from asyncio import events


async def to_thread(func, /, *args, **kwargs):
    loop = events.get_running_loop()
    ctx = contextvars.copy_context()
    func_call = functools.partial(ctx.run, func, *args, **kwargs)
    return await loop.run_in_executor(None, func_call)
```

이 코드에서 반드시 기억해야 할 세 가지 핵심 포인트가 있다.

1. **키워드 인자 지원**: `loop.run_in_executor()`는 위치 인자(`*args`)만 받지만, `asyncio.to_thread()`는 `functools.partial`을 이용해 `*args`와 `**kwargs`를 모두 자연스럽게 전달한다.
2. **`contextvars` 자동 전파**: 현재 코루틴의 `ContextVar`(예: 분산 추적 Trace ID, 요청별 사용자 ID, 로깅 컨텍스트)를 `contextvars.copy_context()`로 복사해 워커 스레드에서 `ctx.run(...)`으로 실행한다. `loop.run_in_executor()`를 직접 호출하면 이 전파가 일어나지 않는다.
3. **기본 Executor 사용**: 첫 번째 인자에 `None`을 넘기므로 이벤트 루프의 기본 `ThreadPoolExecutor`를 사용한다. Python 3.8+ 기준 기본 워커 수는 `min(32, (os.cpu_count() or 1) + 4)`이다.

### `contextvars` 전파 확인 예제

```python
import asyncio
import contextvars

request_id_var: contextvars.ContextVar[str] = contextvars.ContextVar(
    "request_id", default="none"
)


def sync_audit_log(action: str) -> str:
    rid = request_id_var.get()
    return f"[request_id={rid}] action={action}"


async def handle_request(rid: str) -> None:
    request_id_var.set(rid)
    loop = asyncio.get_running_loop()

    # 1) asyncio.to_thread: ContextVar가 자동 복사됨
    via_to_thread = await asyncio.to_thread(sync_audit_log, "payment")
    # 2) run_in_executor: ContextVar가 복사되지 않음
    via_executor = await loop.run_in_executor(None, sync_audit_log, "payment")

    print("to_thread      ->", via_to_thread)
    print("run_in_executor->", via_executor)


async def main() -> None:
    await handle_request("req-9a8f1")


if __name__ == "__main__":
    asyncio.run(main())
```

출력:

```text
to_thread      -> [request_id=req-9a8f1] action=payment
run_in_executor-> [request_id=none] action=payment
```

> [!TIP]
> `run_in_executor()`에서 커스텀 `ThreadPoolExecutor`를 쓰면서도 `contextvars`를 유지하고 싶다면 `ctx = contextvars.copy_context()` 후 `loop.run_in_executor(pool, functools.partial(ctx.run, func, *args, **kwargs))` 패턴으로 직접 감싸면 된다.

---

## 12.3 `loop.run_in_executor()`와 커스텀 Executor 설계

`asyncio.to_thread()`는 편리하지만 **모든 블로킹 작업을 단일 기본 스레드 풀에 몰아넣는다**는 한계가 있다. 실무에서는 성격이 다른 작업을 전용 풀로 **격리(bulkhead 패턴)**해야 한다.

예를 들어:
- 느린 레거시 DB 동기 쿼리가 기본 스레드 풀 12개를 모두 점유하면, 빠른 비밀번호 검증(`bcrypt`)이나 로컬 설정 파일 읽기까지 굶주리게(starvation) 된다.
- CPU 집약적 작업(이미지 압축, PDF 파싱, 대규모 JSON 직렬화)은 GIL의 제약을 받으므로 `ThreadPoolExecutor`가 아니라 `ProcessPoolExecutor`로 보내야 진짜 병렬화가 된다.

| 기준 | `asyncio.to_thread()` | `loop.run_in_executor(thread_pool, ...)` | `loop.run_in_executor(process_pool, ...)` |
| --- | --- | --- | --- |
| 실행 위치 | 루프 기본 `ThreadPoolExecutor` | 지정한 `ThreadPoolExecutor` | 지정한 `ProcessPoolExecutor` |
| 적합한 작업 | 일반 블로킹 I/O, 짧은 동기 호출 | 격리가 필요한 블로킹 I/O, C 확장(GIL 해제) | 무거운 CPU 바운드 연산 |
| `contextvars` 전파 | 자동 지원 | 수동 래핑 필요 | 지원 안 됨 (별도 프로세스) |
| 인자 직렬화(pickle) | 불필요 | 불필요 | **필수** (함수·인자·반환값 모두) |
| 스레드/프로세스 격리 | 불가(공유 풀) | 가능 | 가능 |

### `ProcessPoolExecutor`와 `ThreadPoolExecutor` 혼합 활용

```python
import asyncio
import hashlib
import os
import time
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor


def cpu_heavy_pbkdf2(data: bytes, rounds: int = 250_000) -> str:
    """CPU 집약적 해시 계산 (최상위 함수여야 pickle 가능)."""
    return hashlib.pbkdf2_hmac("sha256", data, b"static-salt", rounds).hex()[:16]


def blocking_disk_read(path: str) -> int:
    """동기 파일 읽기 시뮬레이션."""
    time.sleep(0.2)
    return os.path.getsize(path) if os.path.exists(path) else 0


async def main() -> None:
    loop = asyncio.get_running_loop()

    # 전용 Executor는 수명 주기를 명시적으로 관리 (with 문 권장)
    with (
        ThreadPoolExecutor(max_workers=4, thread_name_prefix="io-worker") as io_pool,
        ProcessPoolExecutor(max_workers=2) as cpu_pool,
    ):
        t0 = time.perf_counter()
        cpu_tasks = [
            loop.run_in_executor(cpu_pool, cpu_heavy_pbkdf2, f"pw-{i}".encode())
            for i in range(4)
        ]
        io_tasks = [
            loop.run_in_executor(io_pool, blocking_disk_read, __file__)
            for _ in range(4)
        ]

        results = await asyncio.gather(*cpu_tasks, *io_tasks)
        elapsed = time.perf_counter() - t0
        print(f"CPU 결과: {results[:4]}")
        print(f"IO 결과 : {results[4:]}")
        print(f"총 소요 시간: {elapsed:.2f}s")


if __name__ == "__main__":
    asyncio.run(main())
```

### 기본 Executor 교체하기

애플리케이션 시작 시점에 `loop.set_default_executor(executor)`를 호출하면 이후 모든 `asyncio.to_thread()`와 `run_in_executor(None, ...)` 호출이 해당 풀을 사용한다. 다만 **스레드 수만 무작정 늘리는 것**은 컨텍스트 스위칭과 메모리 오버헤드를 키우므로, I/O 대기가 긴 작업이라도 대상 시스템의 커넥션 풀 한도(예: DB `max_connections`)에 맞춰 제한하는 것이 원칙이다.

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor


async def configure_default_executor() -> None:
    loop = asyncio.get_running_loop()
    executor = ThreadPoolExecutor(
        max_workers=16,
        thread_name_prefix="app-default",
    )
    loop.set_default_executor(executor)
    # asyncio.run() 종료 시 루프가 기본 executor를 자동으로 shutdown(wait=True)한다.
```

---

## 12.4 오프로딩의 함정: 취소(Cancellation)와 타임아웃

많은 개발자가 가장 쉽게 오해하는 부분이 바로 `asyncio.wait_for(asyncio.to_thread(fn), timeout=1.0)`의 동작이다.

> [!WARNING]
> **스레드에서 이미 실행 중인 Python 함수는 외부에서 강제로 취소하거나 중단할 수 없다.** `asyncio.wait_for()`가 타임아웃을 일으키거나 태스크에 `cancel()`을 호출하면 `await`하던 코루틴은 즉시 `TimeoutError` 또는 `CancelledError`를 받지만, **워커 스레드 내부의 함수는 끝날 때까지 계속 실행**되며 스레드 풀 슬롯을 계속 차지한다.

```python
import asyncio
import time


def uncancelable_work(name: str, stop_event: "threading.Event | None" = None) -> str:
    for i in range(1, 6):
        if stop_event and stop_event.is_set():
            return f"{name}: {i}단계에서 정상 중단"
        time.sleep(0.5)
        print(f"  [worker] {name} 진행 중... {i}/5")
    return f"{name}: 완료"


async def main() -> None:
    import threading

    stop_event = threading.Event()
    try:
        result = await asyncio.wait_for(
            asyncio.to_thread(uncancelable_work, "job-A", stop_event),
            timeout=1.1,
        )
        print(result)
    except TimeoutError:
        print("[main] 타임아웃 발생! 워커에 중단 신호 전송")
        stop_event.set()
        # 스레드가 신호를 확인하고 정리될 시간을 잠깐 확보
        await asyncio.sleep(0.6)


if __name__ == "__main__":
    asyncio.run(main())
```

출력:

```text
  [worker] job-A 진행 중... 1/5
  [worker] job-A 진행 중... 2/5
[main] 타임아웃 발생! 워커에 중단 신호 전송
  [worker] job-A 진행 중... 3/5
```

`stop_event`(`threading.Event`) 같은 **협력적 중단 플래그**를 넘겨주지 않으면, 타임아웃이 난 뒤에도 워커 스레드가 2.5초 동안 끝까지 돌게 된다. 이런 요청이 몰리면 스레드 풀이 금방 고갈되어 서비스 전체가 마비된다.

---

## 12.5 스레드 안전성(Thread Safety)과 이벤트 루프 재진입

워커 스레드로 코드를 오프로딩할 때 반드시 지켜야 할 두 가지 규칙이 있다.

1. **`asyncio` 객체는 스레드 안전하지 않다.** `asyncio.Queue`, `asyncio.Lock`, `asyncio.Event`, `Task` 등을 워커 스레드에서 직접 조작하면 경합 조건이나 `RuntimeError`가 발생한다.
2. **워커 스레드에서 이벤트 루프의 코루틴을 호출하려면 반드시 `asyncio.run_coroutine_threadsafe()`를 사용한다.** 일반 콜백은 `loop.call_soon_threadsafe()`를 사용한다.

```python
import asyncio
import time


def sync_worker_with_progress(
    loop: asyncio.AbstractEventLoop,
    progress_queue: asyncio.Queue[int],
) -> str:
    """워커 스레드에서 이벤트 루프의 Queue로 안전하게 진행률을 보고한다."""
    for step in (25, 50, 75, 100):
        time.sleep(0.15)
        # ❌ progress_queue.put_nowait(step)  -> 스레드 안전하지 않음!
        # ✅ 이벤트 루프 스레드에서 put_nowait가 실행되도록 예약
        loop.call_soon_threadsafe(progress_queue.put_nowait, step)
    loop.call_soon_threadsafe(progress_queue.put_nowait, -1)  # 종료 센티널
    return "변환 완료"


async def main() -> None:
    loop = asyncio.get_running_loop()
    progress_queue: asyncio.Queue[int] = asyncio.Queue()

    worker_task = asyncio.create_task(
        asyncio.to_thread(sync_worker_with_progress, loop, progress_queue)
    )

    while (pct := await progress_queue.get()) != -1:
        print(f"진행률: {pct}%")

    print(await worker_task)


if __name__ == "__main__":
    asyncio.run(main())
```

출력:

```text
진행률: 25%
진행률: 50%
진행률: 75%
진행률: 100%
변환 완료
```

---

## 12.6 실무 체크리스트: 언제 오프로딩해야 하는가?

- **항상 오프로딩할 것**: 블로킹 HTTP 클라이언트(`requests`), 동기 DB 드라이버(`psycopg` 동기 모드, `sqlite3`), 무거운 파일 압축·암호화·이미지 변환, 수십 ms 이상 걸리는 동기 SDK 호출.
- **오프로딩하지 말고 네이티브 `async`를 쓸 것**: 동시 연결 수가 수천~수만 건인 네트워크 I/O(스레드 풀은 수십~수백 개에서 한계에 부딪힌다).
- **스레드 안전하지 않은 라이브러리 주의**: `sqlite3` 연결, 일부 C 확장, 전역 상태를 공유하는 HTTP 세션은 스레드마다 전용 인스턴스(`threading.local()`)를 두거나 락으로 보호해야 한다.
- **워커 수와 `asyncio.Semaphore` 결합**: 외부 API를 호출하는 블로킹 작업을 오프로딩할 때는 `Semaphore`로 동시 실행 개수를 제한해 Executor 큐가 무한히 쌓이지 않게 **백프레셔(backpressure)**를 건다.

---

## 요약

- 이벤트 루프에서 동기 블로킹 함수를 직접 호출하면 전체 태스크가 멈추며, `debug=True` 모드로 100ms 이상의 블로킹을 탐지할 수 있다.
- `asyncio.to_thread()`는 키워드 인자와 `contextvars`를 자동 전파하며 기본 `ThreadPoolExecutor`를 사용한다.
- 성격이 다른 블로킹 I/O와 CPU 바운드 작업은 `loop.run_in_executor()`와 전용 `ThreadPoolExecutor`/`ProcessPoolExecutor`로 격리한다.
- 타임아웃이나 취소는 워커 스레드 내부 실행을 강제 중단하지 못하므로 `threading.Event` 같은 협력적 중단 패턴을 사용한다.
- 워커 스레드에서 이벤트 루프 상태를 갱신할 때는 반드시 `loop.call_soon_threadsafe()` 또는 `asyncio.run_coroutine_threadsafe()`를 사용한다.

## 연습문제

1. `requests.get()` 같은 동기 함수를 흉내 낸 `time.sleep(0.5)` 함수를 작성하고, `asyncio.gather()`로 10건을 실행할 때 직접 호출 대비 `asyncio.to_thread()`의 총 실행 시간 차이를 측정하라.
2. `contextvars.ContextVar`로 사용자 ID를 설정한 뒤, `loop.run_in_executor()`에 커스텀 `ThreadPoolExecutor`를 넘기면서도 `ContextVar`가 정상 전파되도록 헬퍼 함수 `run_with_context(pool, func, *args, **kwargs)`를 구현하라.
3. `asyncio.wait_for()`로 타임아웃이 발생했을 때 `threading.Event`를 이용해 워커 스레드의 루프를 1회 내에 안전하게 종료시키는 예제를 작성하고, 종료 여부를 로그로 확인하라.
4. `ProcessPoolExecutor`에 `lambda` 함수를 넘겼을 때 어떤 예외가 발생하는지 확인하고, 이를 최상위 함수로 수정하여 정상 동작하도록 고쳐라.

---

[◀ 이전: 11장. 비동기 파일, DB, Redis 연동](ch11-비동기파일_DB_Redis연동.md) | [📖 목차](00-목차.md) | [다음: 13장. 멀티스레딩과 ThreadPoolExecutor ▶](ch13-멀티스레딩과ThreadPoolExecutor.md)
