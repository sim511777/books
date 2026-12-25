# 3장. asyncio 이벤트 루프 아키텍처

[◀ 이전: 2장. async/await와 코루틴 기초](ch02-async_await와코루틴기초.md) | [📖 목차](00-목차.md) | [다음: 4장. Task 생성과 스케줄링 ▶](ch04-Task생성과스케줄링.md)

---

## 3.1 이벤트 루프란 무엇인가

2장에서 우리는 코루틴이 `await` 지점에서 일시 정지하고 제어권을 돌려준다는 사실을 배웠습니다. 그렇다면 **"누가 언제 어떤 코루틴을 다시 실행시킬지"** 결정하는 중앙 스케줄러는 누구일까요? 바로 **이벤트 루프(Event Loop)**입니다.

이벤트 루프는 본질적으로 **단일 스레드 안에서 도는 무한 `while` 루프**입니다. 다음 네 가지 구성요소를 끊임없이 조율하며 수천, 수만 개의 I/O 작업을 하나의 스레드로 처리합니다.

1. **Ready Queue (준비 큐)**: 지금 당장 실행 가능한 콜백(`Handle`)들이 담긴 `collections.deque`
2. **Scheduled Heap (타이머 힙)**: 미래의 특정 시점에 실행할 콜백(`TimerHandle`)들이 담긴 최소 힙(`heapq`)
3. **Task Step 실행**: 준비 큐에서 꺼낸 태스크의 `coro.send(None)`을 호출해 다음 `await`까지 진행
4. **OS Selector (I/O 멀티플렉싱)**: OS 커널의 `epoll`(Linux), `kqueue`(macOS), `IOCP`/`select`(Windows)를 이용해 수많은 논블로킹 소켓의 읽기/쓰기 준비 완료 이벤트를 한 번에 대기

![Python asyncio 이벤트 루프 아키텍처](images/python-asyncio-event-loop.svg)

---

## 3.2 이벤트 루프의 한 사이클(`_run_once()`) 해부

CPython 표준 `asyncio.BaseEventLoop._run_once()` 메서드가 매 반복(tick)마다 수행하는 일은 놀라울 정도로 명쾌합니다.

1. **타임아웃 계산**:
   - Ready Queue에 이미 실행할 항목이 있거나 루프가 곧 중단될 예정이면 `timeout = 0` (블로킹 없이 즉시 반환)
   - 그렇지 않고 타이머 힙(`_scheduled`)이 비어 있지 않으면, 가장 이른 만료 시각까지의 남은 시간(`when - loop.time()`)을 `timeout`으로 설정
   - 둘 다 비어 있으면 `timeout = None` (I/O 이벤트가 올 때까지 대기)
2. **OS Selector 대기**:
   - `event_list = self._selector.select(timeout)` 호출
   - 준비된 소켓·파이프 이벤트가 도착하면 대응하는 콜백을 Ready Queue에 추가
3. **만료된 타이머 이동**:
   - 현재 단조 시계(`self.time()`, 내부적으로 `time.monotonic()`) 기준으로 만료된 `TimerHandle`을 힙에서 꺼내 Ready Queue로 이동
4. **Ready Queue 실행**:
   - 이번 사이클 시작 시점에 Ready Queue에 **들어 있던 개수(`ntodo`)만큼만** 순서대로 꺼내 실행
   - 실행 도중 새로 등록된 콜백은 다음 사이클로 미뤄 **특정 태스크가 무한히 루프를 독점하지 못하도록** 방지

```python
import asyncio


async def demo_scheduling_order() -> None:
    loop = asyncio.get_running_loop()

    print("현재 단조 시계:", f"{loop.time():.3f}")
    loop.call_soon(print, "1. call_soon (Ready Queue 즉시 등록)")
    loop.call_later(0.05, print, "3. call_later(0.05) (Timer Heap 만료 후 실행)")
    loop.call_at(loop.time() + 0.02, print, "2. call_at(+0.02) (더 이른 타이머)")

    await asyncio.sleep(0.1)


asyncio.run(demo_scheduling_order())
```

출력:

```text
현재 단조 시계: 12345.678
1. call_soon (Ready Queue 즉시 등록)
2. call_at(+0.02) (더 이른 타이머)
3. call_later(0.05) (Timer Heap 만료 후 실행)
```

> [!TIP]
> `asyncio`의 타이머는 시스템 벽시계(`time.time()`)가 아니라 **`time.monotonic()`(단조 시계)**를 사용합니다. NTP 동기화로 시스템 시간이 뒤로 조정되더라도 타이머가 꼬이거나 영구 대기하는 일이 없습니다.

---

## 3.3 OS Selector와 논블로킹 I/O의 원리

왜 `asyncio`는 수만 개의 TCP 연결을 스레드 1개로 감시할 수 있을까요? 핵심은 **논블로킹 소켓**과 **I/O 멀티플렉싱**입니다.

- 기존 **블로킹 소켓**: 데이터가 올 때까지 스레드 자체가 OS에서 잠들어 버립니다. 연결 10,000개를 처리하려면 스레드도 10,000개가 필요해 메모리(스레드당 수 MB)와 컨텍스트 스위칭 비용이 폭발합니다.
- **`asyncio` 논블로킹 소켓**: 소켓에 `O_NONBLOCK` 플래그를 걸고, 모든 파일 디스크립터(fd)를 OS 커널의 `epoll`/`kqueue`/`IOCP`에 등록합니다. 루프는 "10,000개 중 **데이터가 도착한 소켓만** 알려줘"라고 커널에 단 한 번의 시스템 콜로 물어봅니다.

현재 OS에서 사용 중인 기본 이벤트 루프와 셀렉터 구현체는 아래 코드로 확인할 수 있습니다.

```python
import asyncio
import selectors


async def inspect_loop() -> None:
    loop = asyncio.get_running_loop()
    print("이벤트 루프 클래스:", type(loop).__module__, type(loop).__name__)
    selector = getattr(loop, "_selector", None)
    if selector is not None:
        print("OS Selector 클래스:", type(selector).__name__)
    print("selectors.DefaultSelector:", selectors.DefaultSelector.__name__)


asyncio.run(inspect_loop())
```

환경별 출력 예시:

- Linux: `asyncio.unix_events _UnixSelectorEventLoop` / `EpollSelector`
- macOS: `asyncio.unix_events _UnixSelectorEventLoop` / `KqueueSelector`
- Windows: `asyncio.windows_events ProactorEventLoop` (IOCP 기반)

> [!NOTE]
> Windows의 기본 `ProactorEventLoop`는 `select`가 아니라 **IOCP(I/O Completion Ports)**를 사용해 서브프로세스, 파이프, 대량 소켓을 고성능으로 처리합니다. 다만 일부 구형 서드파티 라이브러리가 `SelectorEventLoop` 전용 API(`add_reader` 등)를 호출할 때 `NotImplementedError`가 발생할 수 있습니다.

---

## 3.4 콜백 기반 저수준 API: `call_soon`, `call_later`, `call_soon_threadsafe`

고수준 코드에서는 대부분 `async`/`await`와 `Task`를 사용하지만, 프레임워크나 다른 스레드와 연동할 때는 이벤트 루프의 저수준 스케줄링 메서드가 꼭 필요합니다.

| 메서드 | 실행 시점 | 주요 용도 |
|---|---|---|
| `loop.call_soon(cb, *args)` | 다음 이벤트 루프 틱에 즉시 | 같은 스레드에서 가벼운 콜백 예약 |
| `loop.call_later(delay, cb, *args)` | `delay`초 후 | 상대 시간 기반 타이머 예약 |
| `loop.call_at(when, cb, *args)` | 단조 시계 `when` 시점 | 절대 단조 시각 기반 스케줄링 |
| `loop.call_soon_threadsafe(cb, *args)` | 안전하게 즉시(루프 wake-up) | **다른 스레드**에서 이벤트 루프로 작업 전달 |

### 다른 스레드에서 루프로 안전하게 알림 보내기

`asyncio`의 이벤트 루프와 대부분의 객체는 **스레드 안전(thread-safe)하지 않습니다.** 별도 스레드에서 `loop.call_soon()`을 호출하거나 `Future.set_result()`를 직접 부르면 Ready Queue 손상이나 루프가 깨어나지 않는 버그가 생깁니다. 반드시 `call_soon_threadsafe()`를 사용해야 합니다.

```python
import asyncio
import threading
import time


def background_worker(
    loop: asyncio.AbstractEventLoop,
    done_event: asyncio.Event,
) -> None:
    """별도 OS 스레드에서 작업 완료 후 이벤트 루프에 안전하게 통지."""
    time.sleep(0.1)
    # ❌ done_event.set() 직접 호출 금지!
    loop.call_soon_threadsafe(done_event.set)


async def main() -> None:
    loop = asyncio.get_running_loop()
    done_event = asyncio.Event()

    thread = threading.Thread(
        target=background_worker,
        args=(loop, done_event),
        daemon=True,
    )
    thread.start()

    print("백그라운드 스레드 대기 중...")
    await done_event.wait()
    print("스레드 완료 신호를 이벤트 루프에서 안전하게 수신!")
    thread.join()


asyncio.run(main())
```

출력:

```text
백그라운드 스레드 대기 중...
스레드 완료 신호를 이벤트 루프에서 안전하게 수신!
```

---

## 3.5 `asyncio.run()`, `asyncio.Runner`, 그리고 `get_running_loop()`

Python 3.11+에서는 이벤트 루프 수명 주기를 관리하는 표준 API가 훨씬 깔끔해졌습니다.

- **`asyncio.run(coro, *, debug=None, loop_factory=None)`**: 새 이벤트 루프를 생성하고, `coro`를 실행한 뒤, 남은 비동기 제너레이터·디폴트 Executor까지 정리하고 루프를 닫습니다. (단, 3.12부터 `loop_factory` 인자로 커스텀 루프 팩토리를 직접 전달할 수 있습니다.)
- **`asyncio.Runner`**: 하나의 이벤트 루프를 여러 `run()` 호출에 걸쳐 **재사용**해야 할 때(예: 대화형 도구, 벤치마크, 테스트 러너) 사용하는 컨텍스트 매니저입니다.
- **`asyncio.get_running_loop()`**: 현재 실행 중인 코루틴 안에서 루프를 가져옵니다. 루프가 없으면 즉시 `RuntimeError`를 발생시킵니다. 구형 `get_event_loop()`는 Python 3.12+에서 실행 중인 루프가 없을 때 `DeprecationWarning`을 발생시키므로 새 코드에서는 **`get_running_loop()`만 사용**하세요.

```python
import asyncio


async def add_async(a: int, b: int) -> int:
    await asyncio.sleep(0.01)
    return a + b


def main() -> None:
    # 동일 이벤트 루프를 여러 호출에서 재사용
    with asyncio.Runner() as runner:
        r1 = runner.run(add_async(1, 2))
        r2 = runner.run(add_async(10, 20))
        print("결과:", r1, r2)


if __name__ == "__main__":
    main()
```

출력:

```text
결과: 3 30
```

---

## 3.6 블로킹 코드가 이벤트 루프를 망가뜨리는 방식

이벤트 루프가 단일 스레드이기 때문에, 한 태스크가 **0.5초짜리 동기 블로킹 함수**를 호출하면 그 시간 동안:

- 다른 수천 개 HTTP 요청의 응답 수신이 멈추고,
- 타이머(`asyncio.sleep`, 타임아웃)도 정확한 시각에 발동하지 못하며,
- 헬스체크 엔드포인트까지 타임아웃으로 실패할 수 있습니다.

Python의 `asyncio`는 이를 탐지할 수 있도록 **디버그 모드(`debug=True`)**를 기본 제공합니다. 기본값으로 **100ms(0.1초)** 이상 걸린 콜백/코루틴 스텝을 자동으로 경고 로그에 기록합니다.

```python
import asyncio
import time


async def slow_blocking_task() -> None:
    time.sleep(0.25)  # 의도적인 블로킹!


async def main() -> None:
    await slow_blocking_task()


# 디버그 모드에서 실행 (slow callback 경고 출력)
asyncio.run(main(), debug=True)
```

실행하면 다음과 같은 경고가 출력됩니다.

```text
Executing <Task finished name='Task-1' coro=<main() done, defined at ...> result=None created at ...> took 0.251 seconds
```

> [!WARNING]
> 디버그 모드는 성능 오버헤드가 있으므로 프로덕션에서는 꺼 두고, 로컬 개발과 CI/스테이징 테스트에서 활성화하는 것을 권장합니다. 임계값은 `loop.slow_callback_duration = 0.05`(50ms)처럼 조정할 수 있습니다.

---

## 3.7 `uvloop`과 커스텀 루프 팩토리

Linux와 macOS 환경에서 순수 Python 이벤트 루프 오버헤드 자체가 병목이 될 정도로 초고성능 I/O 서버(예: 초당 수만 건의 API 게이트웨이/프록시)를 운영한다면, C/Cython과 `libuv` 기반으로 구현된 **`uvloop`**를 드롭인(drop-in) 대체재로 사용할 수 있습니다.

```python
import asyncio

# 설치: pip install uvloop (Linux/macOS 전용, Windows 미지원)
try:
    import uvloop
except ImportError:
    loop_factory = None
else:
    loop_factory = uvloop.new_event_loop


async def main() -> None:
    loop = asyncio.get_running_loop()
    print("실행 중인 루프:", type(loop))


asyncio.run(main(), loop_factory=loop_factory)
```

Python 3.12+의 `loop_factory` 인자 덕분에 전역 정책(`asyncio.set_event_loop_policy`)을 변경하는 부작용 없이 깔끔하게 `uvloop`을 적용할 수 있습니다.

---

## 요약

- `asyncio` 이벤트 루프는 단일 스레드에서 **Ready Queue → Timer Heap → Task Step → OS Selector(`epoll`/`kqueue`/`IOCP`)** 사이클을 반복합니다.
- 타이머는 시스템 시계 변경의 영향을 받지 않는 **단조 시계(`time.monotonic()`)**를 사용합니다.
- 이벤트 루프는 스레드 안전하지 않으므로, 외부 스레드에서 루프를 깨워야 할 때는 반드시 **`loop.call_soon_threadsafe()`**를 사용합니다.
- Python 3.12+에서는 `asyncio.get_running_loop()`, `asyncio.Runner`, `asyncio.run(..., loop_factory=...)`를 표준으로 사용하며, 개발 환경에서는 `debug=True`로 블로킹 콜백을 조기에 탐지합니다.

---

## 연습문제

1. `loop.call_soon()` 콜백 안에서 또 다른 `loop.call_soon()`을 등록해 보고, 실행 순서가 현재 틱의 콜백들 뒤로 밀리는지 확인해 보세요.
2. `asyncio.run(main(), debug=True)`와 `loop.slow_callback_duration = 0.05`를 설정한 상태에서 0.08초짜리 `time.sleep()`을 실행해 경고 로그가 뜨는지 확인해 보세요.
3. 별도 스레드에서 `0.05`초 간격으로 숫자를 5번 생성해 `loop.call_soon_threadsafe(queue.put_nowait, n)`으로 메인 `asyncio` 루프의 `asyncio.Queue`에 안전하게 전달하는 예제를 작성해 보세요.
4. `asyncio.Runner`를 사용해 서로 다른 코루틴 3개를 순차 실행할 때 `id(asyncio.get_running_loop())`가 동일한지 검증해 보세요.

---

[◀ 이전: 2장. async/await와 코루틴 기초](ch02-async_await와코루틴기초.md) | [📖 목차](00-목차.md) | [다음: 4장. Task 생성과 스케줄링 ▶](ch04-Task생성과스케줄링.md)
