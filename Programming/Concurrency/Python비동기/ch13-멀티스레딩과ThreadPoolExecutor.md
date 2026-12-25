# 13장. 멀티스레딩과 ThreadPoolExecutor

[◀ 이전: 12장. 블로킹 코드 오프로딩: to_thread와 Executor](ch12-블로킹코드오프로딩_to_thread와Executor.md) | [📖 목차](00-목차.md) | [다음: 14장. 멀티프로세싱과 ProcessPoolExecutor ▶](ch14-멀티프로세싱과ProcessPoolExecutor.md)

---

`asyncio`가 대세라고 해서 Python의 `threading`과 `concurrent.futures.ThreadPoolExecutor`가 구식 기술이 된 것은 아니다. 여전히 수많은 CLI 도구, 데이터 수집 스크립트, 동기 기반 웹 프레임워크(Flask, Django WSGI), C 확장 기반 과학 연산 라이브러리가 스레드 기반 동시성을 사용한다. 이 장에서는 스레드 생명 주기, GIL과 I/O 바운드 동시성, 필수 동기화 프리미티브, 그리고 실무의 표준 인터페이스인 `ThreadPoolExecutor` 패턴을 체계적으로 살펴본다.

---

## 13.1 Python 스레딩의 원리와 GIL의 영향

운영체제 스레드(OS thread)는 같은 프로세스 안의 **메모리 주소 공간(힙, 전역 변수, 열린 파일 디스크립터)을 공유**하면서 독립적인 스택과 레지스터 상태를 가진다. 프로세스 생성보다 훨씬 가볍지만, 일반 CPython(3.12 및 기본 3.13 빌드)에서는 **GIL(Global Interpreter Lock)** 때문에 한 순간에 오직 하나의 스레드만 Python 바이트코드를 실행할 수 있다.

그럼에도 멀티스레딩이 강력한 이유는 다음 두 가지 때문이다.

1. **I/O 대기 중 GIL 해제**: 소켓 송수신, 파일 읽기/쓰기, `time.sleep()`, DB 드라이버 대기 중에는 GIL을 놓아주므로 다른 스레드가 즉시 실행된다.
2. **네이티브 C 확장의 GIL 해제**: `numpy`, `zlib`, `hashlib`, `sqlite3`, `OpenCV` 등 많은 C/Rust 확장은 연산 도중 `Py_BEGIN_ALLOW_THREADS`로 GIL을 해제해 실제로 멀티 코어를 활용한다.

```text
스레드 1 (I/O):  [Python]---(소켓 대기: GIL 해제)---[Python]
스레드 2 (I/O):           [Python]---(파일 대기: GIL 해제)---[Python]
CPU 시간축    :  ─────────────────────────────────────────────>
```

> [!NOTE]
> Python 3.13부터는 GIL을 제거한 실험적 **자유 스레드(free-threaded) 빌드(`python3.13t`)**가 도입되었다. 이 주제는 [15장](ch15-Python313자유스레드와서브인터프리터.md)에서 자세히 다룬다.

---

## 13.2 `threading.Thread` 기본과 데몬 스레드

저수준 `threading.Thread`는 장시간 실행되는 백그라운드 모니터나 데몬 워커를 만들 때 유용하다.

```python
import threading
import time


def worker(name: str, count: int) -> None:
    tid = threading.get_ident()
    for i in range(1, count + 1):
        print(f"[{name} | tid={tid}] 작업 {i}/{count}")
        time.sleep(0.1)


def main() -> None:
    threads = [
        threading.Thread(target=worker, args=(f"W{i}", 3), name=f"worker-{i}")
        for i in range(2)
    ]

    for t in threads:
        t.start()

    for t in threads:
        t.join()  # 모든 스레드가 끝날 때까지 대기

    print("모든 스레드 종료 완료")


if __name__ == "__main__":
    main()
```

### 데몬 스레드(`daemon=True`) 주의점

데몬 스레드는 메인 스레드와 모든 비데몬 스레드가 종료될 때 **정리(cleanup) 코드 없이 프로세스와 함께 강제 종료**된다. 따라서 다음 작업에는 데몬 스레드를 쓰지 않는 것이 좋다.

- 파일이나 DB에 버퍼링된 데이터를 flush해야 하는 작업
- 트랜잭션 커밋/롤백이나 외부 락 해제가 필요한 작업

메트릭 전송이나 상태 점검 같은 백그라운드 루프라도 `threading.Event`로 종료 신호를 보내고 `join(timeout=...)`으로 정상 종료(graceful shutdown)시키는 편이 안전하다.

---

## 13.3 공유 상태와 동기화 프리미티브

여러 스레드가 같은 객체나 전역 변수를 수정하면 **경합 조건(race condition)**이 발생한다. Python에서 `counter += 1`조차도 읽기 → 더하기 → 쓰기의 여러 바이트코드로 나뉘기 때문에 원자적(atomic)이지 않다.

| 프리미티브 | 용도 | 주요 특징 |
| --- | --- | --- |
| `Lock` | 상호 배제(Mutex) | 한 번에 하나의 스레드만 진입. 동일 스레드가 두 번 획득하면 데드락 |
| `RLock` | 재진입 가능 락 | 같은 스레드가 여러 번 `acquire()` 가능 (획득 횟수만큼 `release()` 필요) |
| `Semaphore(n)` | 동시 접근 수 제한 | 커넥션 수, API 동시 호출 수 제어 |
| `BoundedSemaphore(n)` | 안전한 세마포어 | 초기값보다 많이 `release()`하면 `ValueError` 발생 |
| `Event` | 스레드 간 신호 플래그 | `set()`, `clear()`, `wait(timeout=...)` |
| `Condition` | 조건 대기/통지 | 락과 결합하여 특정 상태가 될 때까지 대기 (`wait_for`) |
| `Barrier(n)` | 단계별 동기화 | `n`개 스레드가 모두 도달할 때까지 대기 |

### `Lock`으로 경쟁 조건 해결하기

```python
import threading


class ThreadSafeCounter:
    def __init__(self) -> None:
        self._value = 0
        self._lock = threading.Lock()

    def increment(self) -> None:
        with self._lock:
            self._value += 1

    @property
    def value(self) -> int:
        with self._lock:
            return self._value


def main() -> None:
    counter = ThreadSafeCounter()
    threads = [
        threading.Thread(
            target=lambda: [counter.increment() for _ in range(50_000)]
        )
        for _ in range(4)
    ]
    for t in threads:
        t.start()
    for t in threads:
        t.join()

    print(f"기대값: 200000, 실제값: {counter.value}")


if __name__ == "__main__":
    main()
```

### 데드락(Deadlock) 예방 원칙

서로 다른 두 스레드가 `lock_a`와 `lock_b`를 반대 순서로 획득하면 영구 교착 상태에 빠진다.

- **락 획득 순서 통일**: 여러 락이 필요하면 항상 동일한 순서(예: 리소스 ID 오름차순)로 획득한다.
- **락 보유 시간 최소화**: `with lock:` 블록 안에는 빠른 메모리 상태 변경만 두고, 네트워크·디스크 I/O는 락 바깥에서 수행한다.
- **스레드 안전 큐 활용**: 직접 공유 상태를 락으로 보호하기보다 `queue.Queue`로 메시지를 주고받는 구조가 훨씬 안전하고 유지보수하기 쉽다.

### `threading.local()`로 스레드별 독립 상태 관리

스레드 안전하지 않은 객체(예: 동기 `sqlite3.Connection`, HTTP `Session`)는 `threading.local()`에 저장하면 각 스레드가 자기만의 인스턴스를 재사용할 수 있다.

```python
import threading

thread_local = threading.local()


def get_thread_buffer() -> list[str]:
    if not hasattr(thread_local, "buf"):
        thread_local.buf = []
    return thread_local.buf
```

---

## 13.4 `queue.Queue`를 이용한 생산자-소비자 패턴

`queue.Queue`는 내부적으로 `Lock`과 `Condition`을 사용해 스레드 안전하게 구현된 FIFO 큐다. `maxsize`를 지정해 백프레셔를 걸고, `task_done()`과 `join()`으로 작업 완료를 정확히 기다릴 수 있다.

```python
import queue
import threading
import time

SENTINEL = object()


def producer(q: queue.Queue, items: list[str]) -> None:
    for item in items:
        q.put(item)  # maxsize 도달 시 소비자가 꺼낼 때까지 블로킹
        print(f"[생산] {item}")
    q.put(SENTINEL)  # 단일 소비자 종료 신호 (N개면 N번 put)


def consumer(q: queue.Queue, name: str) -> None:
    while True:
        item = q.get()
        try:
            if item is SENTINEL:
                print(f"[{name}] 종료 신호 수신")
                return
            time.sleep(0.1)
            print(f"[{name}] 처리 완료: {item}")
        finally:
            q.task_done()


def main() -> None:
    q: queue.Queue = queue.Queue(maxsize=3)
    t_prod = threading.Thread(target=producer, args=(q, ["A", "B", "C", "D", "E"]))
    t_cons = threading.Thread(target=consumer, args=(q, "C1"))

    t_prod.start()
    t_cons.start()

    t_prod.join()
    q.join()  # 모든 항목에 task_done()이 호출될 때까지 대기
    t_cons.join()
    print("파이프라인 종료")


if __name__ == "__main__":
    main()
```

---

## 13.5 실무의 표준: `ThreadPoolExecutor`

직접 `threading.Thread`를 생성·관리하면 스레드 폭증, 예외 유실, 반환값 수집의 번거로움이 따른다. `concurrent.futures.ThreadPoolExecutor`는 스레드 재사용, `Future` 기반 결과/예외 전파, 깔끔한 컨텍스트 매니저 종료를 제공한다.

### `map()` vs `submit()` + `as_completed()`

- **`executor.map(func, iterable)`**: 입력 순서대로 결과를 반환하지만, 어떤 항목에서 예외가 발생해도 해당 항목을 소비하는 시점에 예외가 터지고 개별 타임아웃 제어가 불편하다.
- **`executor.submit()` + `as_completed()`**: 완료된 순서대로 결과를 즉시 처리할 수 있으며, 작업별 예외를 격리해 부분 실패(partial failure)를 우아하게 다룰 수 있다.

```python
import time
from concurrent.futures import ThreadPoolExecutor, as_completed


def fetch_url_mock(url: str) -> tuple[str, int]:
    """외부 API 호출 시뮬레이션."""
    latency = {"fast": 0.1, "medium": 0.25, "slow": 0.5, "broken": 0.15}
    for key, sec in latency.items():
        if key in url:
            time.sleep(sec)
            if key == "broken":
                raise ConnectionError(f"연결 실패: {url}")
            return url, 200
    return url, 404


def main() -> None:
    urls = [
        "https://api.example.com/slow",
        "https://api.example.com/broken",
        "https://api.example.com/medium",
        "https://api.example.com/fast",
    ]

    t0 = time.perf_counter()
    results: dict[str, int] = {}
    errors: dict[str, str] = {}

    with ThreadPoolExecutor(max_workers=4, thread_name_prefix="fetcher") as pool:
        future_to_url = {pool.submit(fetch_url_mock, url): url for url in urls}

        for future in as_completed(future_to_url):
            url = future_to_url[future]
            try:
                _, status = future.result()
                results[url] = status
                print(f"[OK] {url} -> {status}")
            except Exception as exc:
                errors[url] = str(exc)
                print(f"[ERR] {url} -> {exc}")

    elapsed = time.perf_counter() - t0
    print(f"\n성공: {len(results)}건, 실패: {len(errors)}건, 총 소요: {elapsed:.2f}s")


if __name__ == "__main__":
    main()
```

출력:

```text
[OK] https://api.example.com/fast -> 200
[ERR] https://api.example.com/broken -> 연결 실패: https://api.example.com/broken
[OK] https://api.example.com/medium -> 200
[OK] https://api.example.com/slow -> 200

성공: 3건, 실패: 1건, 총 소요: 0.51s
```

### `max_workers` 산정 가이드

| 작업 특성 | 권장 `max_workers` 출발점 | 주의사항 |
| --- | --- | --- |
| 네트워크 I/O 바운드 | `min(32, cpu_count + 4)` ~ 수십 개 | 대상 서버/DB 커넥션 풀 한도 초과 금지 |
| 디스크 I/O 바운드 | SSD 기준 4~16개 | 과도한 동시 읽기는 오히려 처리량 저하 |
| C 확장(GIL 해제) 연산 | `os.cpu_count()` | 코어 수 이상은 컨텍스트 스위칭만 증가 |

### `cancel_futures=True`로 빠른 종료

Python 3.9+에서는 `pool.shutdown(wait=False, cancel_futures=True)`로 아직 시작되지 않은 대기 작업들을 한꺼번에 취소할 수 있다. 다만 이미 워커 스레드에 들어가 실행 중인 함수는 여전히 끝까지 실행된다.

---

## 13.6 스레드 작업의 예외 처리와 로깅

`threading.Thread` 내부에서 잡히지 않은 예외는 메인 스레드로 자동 전파되지 않고 stderr에만 출력된다. Python 3.8+의 `threading.excepthook`을 등록하면 누락된 스레드 예외를 중앙 로깅/모니터링 시스템으로 보낼 수 있다.

```python
import threading


def log_thread_exception(args: threading.ExceptHookArgs) -> None:
    print(
        f"[ALERT] 스레드={args.thread.name if args.thread else 'unknown'} "
        f"예외={args.exc_type.__name__}: {args.exc_value}"
    )


threading.excepthook = log_thread_exception
```

반면 `ThreadPoolExecutor`를 사용하면 `future.result()`를 호출하는 시점에 예외가 호출 스레드로 그대로 재발생하므로 추적이 훨씬 명확하다. 단, `future.result()`를 호출하지 않고 버리면 예외가 조용히 사라진다는 점을 주의하자.

---

## 요약

- 일반 CPython에서는 GIL 때문에 CPU 바운드 병렬화는 어렵지만, I/O 대기 및 GIL을 해제하는 C 확장 작업에서는 멀티스레딩이 매우 효율적이다.
- 공유 상태는 `Lock`/`RLock`으로 보호하되 락 획득 순서를 통일하고 보유 시간을 최소화하며, 가능하면 `queue.Queue` 기반 메시지 전달 구조를 선호한다.
- 실무에서는 `threading.Thread`를 직접 관리하기보다 `ThreadPoolExecutor`와 `submit()` + `as_completed()` 패턴으로 예외 격리 및 깔끔한 종료를 보장한다.
- `threading.local()`로 스레드 안전하지 않은 리소스를 격리하고, `threading.excepthook`으로 처리되지 않은 예외를 감지한다.

## 연습문제

1. `Lock`을 제거한 상태와 유지한 상태에서 4개 스레드가 각각 100,000번씩 공유 카운터를 증가시켰을 때 결과 차이를 비교해 보라.
2. `ThreadPoolExecutor`와 `concurrent.futures.wait(..., return_when=FIRST_COMPLETED)`를 사용해 작업 큐에 항상 최대 `N`개의 작업만 동시에 올라가도록 제한하는(슬라이딩 윈도) 함수를 구현하라.
3. 2개의 생산자 스레드와 3개의 소비자 스레드가 `queue.Queue(maxsize=5)`를 통해 문자열 작업을 처리하고, 모든 생산이 끝나면 정확히 3개의 센티널을 넣어 소비자 전원이 정상 종료되도록 작성하라.
4. `threading.Event`를 이용해 백그라운드 스레드가 0.5초마다 상태를 출력하다가 `Ctrl+C`(`KeyboardInterrupt`)를 받으면 최대 0.5초 이내에 정리 메시지를 출력하고 종료하도록 구현하라.

---

[◀ 이전: 12장. 블로킹 코드 오프로딩: to_thread와 Executor](ch12-블로킹코드오프로딩_to_thread와Executor.md) | [📖 목차](00-목차.md) | [다음: 14장. 멀티프로세싱과 ProcessPoolExecutor ▶](ch14-멀티프로세싱과ProcessPoolExecutor.md)
