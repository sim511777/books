# 8장. asyncio 큐와 생산자-소비자 패턴

[◀ 이전: 7장. asyncio 동기화 원시 객체](ch07-asyncio동기화원시객체.md) | [📖 목차](00-목차.md) | [다음: 9장. 비동기 이터레이터와 제너레이터, 컨텍스트 ▶](ch09-비동기이터레이터와제너레이터_컨텍스트.md)

---

7장에서 다룬 `Lock`, `Event`, `Semaphore`는 코루틴 간의 **실행 순서와 접근 권한**을 조율하는 도구입니다. 하지만 실무 비동기 시스템에서 가장 자주 마주치는 문제는 "작업을 만드는 쪽"과 "작업을 처리하는 쪽" 사이의 **속도 차이**와 **데이터 전달**입니다. 이때 표준 해법이 바로 `asyncio.Queue`와 **생산자-소비자(Producer-Consumer) 패턴**입니다.

이 장에서는 `asyncio`가 제공하는 세 가지 큐의 내부 동작을 이해하고, 안전한 종료 전략(Python 3.13의 `shutdown()` 포함), 우선순위 큐, 백프레셔(Backpressure)가 적용된 다단계 파이프라인까지 실무 수준으로 구현하는 방법을 다룹니다.

---

## 8.1 왜 큐(Queue)가 필요한가?

웹 크롤러, 로그 수집기, webhook 처리 서버를 생각해 봅시다. 요청은 초당 수백 건씩 폭발적으로 들어오지만, 외부 API 호출이나 DB 적재는 한 번에 일정 개수만 처리할 수 있습니다. 생산자가 소비자를 직접 호출하면 다음과 같은 문제가 발생합니다.

- **결합도 상승**: 생산자가 소비자의 동시성 제한, 재시도 정책, 처리 속도를 모두 알아야 합니다.
- **버스트 흡수 불가**: 순간 트래픽 폭주 시 메모리나 커넥션 풀이 한꺼번에 고갈됩니다.
- **백프레셔 부재**: 소비자가 느려져도 생산자가 계속 작업을 쏟아내어 결국 OOM(Out of Memory)으로 이어집니다.

중간에 크기가 제한된 `asyncio.Queue`를 두면 생산자와 소비자를 시간적·구조적으로 분리할 수 있습니다.

```mermaid
flowchart LR
    P1["생산자 1 (API 수집)"] --> Q[("asyncio.Queue\nmaxsize=100")]
    P2["생산자 2 (메시지 수신)"] --> Q
    Q --> W1["워커 1 (파싱/저장)"]
    Q --> W2["워커 2 (파싱/저장)"]
    Q --> W3["워커 3 (파싱/저장)"]
```

> [!NOTE]
> `asyncio.Queue`는 **단일 이벤트 루프(단일 스레드) 전용**입니다. 스레드 간 데이터 전달에는 `queue.Queue`나 `loop.call_soon_threadsafe()`를 사용해야 하며, `asyncio.Queue`는 락 없이도 코루틴 전환 지점(`await`) 사이에서 원자적으로 동작하도록 설계되어 있어 오버헤드가 매우 작습니다.

---

## 8.2 asyncio.Queue 계열 3종 비교

`asyncio` 모듈은 세 가지 큐 클래스를 제공합니다. 모두 `Queue`를 상속하므로 기본 인터페이스는 동일하지만, 내부 자료구조와 꺼내는 순서가 다릅니다.

| 클래스 | 꺼내는 순서 | 내부 자료구조 | 삽입/추출 시간 복잡도 | 주요 활용 사례 |
| :--- | :--- | :--- | :--- | :--- |
| `asyncio.Queue` | FIFO (선입선출) | `collections.deque` | `O(1)` / `O(1)` | 일반 작업 큐, 로그/이벤트 파이프라인 |
| `asyncio.PriorityQueue` | 우선순위 오름차순 (최소값 우선) | `heapq` (최소 힙) | `O(log n)` / `O(log n)` | 긴급 알림 우선 처리, 스케줄링 |
| `asyncio.LifoQueue` | LIFO (후입선출, 스택) | `list` | `O(1)` / `O(1)` | 최신 데이터 우선 처리, 깊이 우선 탐색 |

### 핵심 메서드와 속성

| 메서드/속성 | 설명 | 블로킹(대기) 여부 |
| :--- | :--- | :--- |
| `await q.put(item)` | 큐에 항목 추가. 가득 찼으면 공간이 생길 때까지 대기 | 가능 |
| `q.put_nowait(item)` | 즉시 추가. 가득 찼으면 `asyncio.QueueFull` 발생 | 불가 |
| `await q.get()` | 큐에서 항목 추출. 비어 있으면 들어올 때까지 대기 | 가능 |
| `q.get_nowait()` | 즉시 추출. 비어 있으면 `asyncio.QueueEmpty` 발생 | 불가 |
| `q.task_done()` | 앞서 `get()`한 작업 1건의 처리 완료를 알림 | 불가 |
| `await q.join()` | 큐에 들어간 모든 항목이 `task_done()` 처리될 때까지 대기 | 가능 |
| `q.qsize()` / `empty()` / `full()` | 현재 크기 및 상태 조회 (조회 직후 바뀔 수 있어 참고용) | 불가 |
| `q.shutdown(immediate=False)` | *(Python 3.13+)* 큐를 종료 상태로 전환하고 대기 중인 코루틴에 `QueueShutDown` 발생 | 불가 |

> [!TIP]
> `maxsize`의 기본값은 `0`이며, 이는 **크기 무제한**을 의미합니다. 실무에서는 백프레셔를 위해 반드시 양수(`maxsize=100` 등)를 지정하는 습관을 들이는 것이 안전합니다.

---

## 8.3 기본 생산자-소비자 패턴과 안전한 종료

생산자-소비자 패턴에서 가장 까다로운 부분은 시작이 아니라 **종료(Graceful Shutdown)**입니다. "생산자가 끝났을 때, 소비자가 이미 꺼냈거나 큐에 남아 있는 작업을 모두 처리하고 깔끔하게 빠져나오게 하는 방법"은 크게 세 가지가 있습니다.

### 방법 1: `queue.join()` + 워커 취소(`cancel()`)

가장 전통적이고 널리 쓰이는 방법입니다. 워커가 무한 루프(`while True`)로 작업을 처리하다가 `await queue.join()`이 풀리는 시점에 모든 워커 태스크를 취소합니다.

```python
import asyncio
import random


async def producer(queue: asyncio.Queue[str], producer_id: int, count: int) -> None:
    for i in range(count):
        await asyncio.sleep(random.uniform(0.05, 0.15))
        item = f"P{producer_id}-job-{i}"
        await queue.put(item)
        print(f"[생산] {item} (대기열: {queue.qsize()})")


async def consumer(queue: asyncio.Queue[str], worker_id: int) -> None:
    while True:
        item = await queue.get()
        try:
            await asyncio.sleep(random.uniform(0.1, 0.25))
            print(f"  [완료] 워커-{worker_id}: {item}")
        finally:
            # 예외가 나더라도 task_done()은 반드시 호출해야 join()이 풀린다.
            queue.task_done()


async def main() -> None:
    queue: asyncio.Queue[str] = asyncio.Queue(maxsize=4)

    # 소비자 워커 3개 시작
    workers = [asyncio.create_task(consumer(queue, wid)) for wid in range(1, 4)]

    # 생산자 2개 실행 및 완료 대기
    async with asyncio.TaskGroup() as tg:
        for pid in range(1, 3):
            tg.create_task(producer(queue, pid, count=4))

    # 큐에 넣어진 모든 작업이 task_done() 될 때까지 대기
    await queue.join()

    # 대기 중인 소비자 워커 정리
    for w in workers:
        w.cancel()
    await asyncio.gather(*workers, return_exceptions=True)
    print("모든 작업 처리 및 워커 종료 완료")


if __name__ == "__main__":
    asyncio.run(main())
```

실행 결과 예시:

```text
[생산] P1-job-0 (대기열: 1)
[생산] P2-job-0 (대기열: 1)
  [완료] 워커-1: P1-job-0
[생산] P1-job-1 (대기열: 1)
[생산] P2-job-1 (대기열: 2)
  [완료] 워커-2: P2-job-0
...
  [완료] 워커-3: P2-job-3
모든 작업 처리 및 워커 종료 완료
```

`finally:` 블록 안에서 `queue.task_done()`을 호출한 점에 주목하세요. 소비 로직에서 예외가 발생해 `task_done()`이 누락되면 `await queue.join()`은 영원히 끝나지 않습니다.

### 방법 2: 보초병(Sentinel) 패턴

워커를 강제로 `cancel()`하지 않고, 생산이 끝난 뒤 워커 수만큼 특별한 종료 신호(`_SENTINEL`)를 큐에 넣어 자연스럽게 `return`하게 만드는 방식입니다. 취소 예외 처리가 필요 없어 코드가 읽기 쉽습니다.

```python
import asyncio

_SENTINEL = object()  # None이 유효한 데이터일 수 있으므로 고유 객체 사용


async def worker(queue: asyncio.Queue[object], worker_id: int) -> None:
    while True:
        item = await queue.get()
        try:
            if item is _SENTINEL:
                print(f"워커-{worker_id}: 종료 신호 수신")
                return
            await asyncio.sleep(0.05)
            print(f"워커-{worker_id}: {item} 처리")
        finally:
            queue.task_done()


async def main() -> None:
    queue: asyncio.Queue[object] = asyncio.Queue(maxsize=10)
    num_workers = 2

    async with asyncio.TaskGroup() as tg:
        for wid in range(1, num_workers + 1):
            tg.create_task(worker(queue, wid))

        for i in range(5):
            await queue.put(f"task-{i}")

        # 워커 수만큼 정확히 Sentinel을 넣어야 모든 워커가 종료된다.
        for _ in range(num_workers):
            await queue.put(_SENTINEL)

    print("TaskGroup을 통한 정상 종료 완료")


if __name__ == "__main__":
    asyncio.run(main())
```

### 방법 3: Python 3.13 `queue.shutdown()` 활용

Python 3.13부터는 표준 `asyncio.Queue`에 `shutdown(immediate=False)`와 `asyncio.QueueShutDown` 예외가 추가되었습니다. 워커 수만큼 보초병을 넣거나 외부에서 워커 목록을 추적해 `cancel()`할 필요가 없어졌습니다.

- `queue.shutdown(immediate=False)` (기본값): 새로운 `put()`은 즉시 `QueueShutDown`을 발생시키지만, **이미 큐에 들어 있는 항목은 소비자가 끝까지 꺼내 처리**할 수 있습니다. 큐가 비면 `get()`도 `QueueShutDown`을 발생시킵니다.
- `queue.shutdown(immediate=True)`: 큐에 남아 있는 항목도 모두 버리고 대기 중인 `put()`/`get()` 코루틴에 즉시 `QueueShutDown`을 발생시킵니다.

```python
import asyncio


async def consumer_313(queue: asyncio.Queue[int], worker_id: int) -> None:
    while True:
        try:
            item = await queue.get()
        except asyncio.QueueShutDown:
            print(f"워커-{worker_id}: 큐 shutdown 감지, 종료")
            return
        try:
            await asyncio.sleep(0.05)
            print(f"워커-{worker_id}: {item} 처리 완료")
        finally:
            queue.task_done()


async def main() -> None:
    queue: asyncio.Queue[int] = asyncio.Queue(maxsize=5)

    async with asyncio.TaskGroup() as tg:
        for wid in range(1, 3):
            tg.create_task(consumer_313(queue, wid))

        for i in range(6):
            await queue.put(i)

        # 남은 항목은 모두 처리한 뒤 종료하도록 shutdown 호출
        queue.shutdown()

    print("Python 3.13 shutdown으로 깔끔하게 종료")


if __name__ == "__main__":
    asyncio.run(main())
```

> [!WARNING]
> `queue.shutdown()`과 `asyncio.QueueShutDown`은 **Python 3.13 이상**에서만 사용할 수 있습니다. Python 3.12 이하 호환성이 필요한 라이브러리라면 Sentinel 패턴이나 `join()` + `cancel()` 방식을 사용해야 합니다.

---

## 8.4 PriorityQueue와 LifoQueue 실무 활용

### PriorityQueue: 우선순위 작업 큐

`PriorityQueue`는 Python의 `heapq`를 사용하므로 항목끼리 `<` 연산자로 비교할 수 있어야 합니다. 가장 실무적인 패턴은 `@dataclass(order=True)`를 정의하고, 실제 페이로드 필드에는 `compare=False`를 지정하는 것입니다.

```python
import asyncio
from dataclasses import dataclass, field
from typing import Any


@dataclass(order=True)
class PrioritizedJob:
    priority: int          # 숫자가 작을수록 먼저 처리됨
    seq: int               # 같은 우선순위일 때 FIFO 순서를 보장하기 위한 일련번호
    payload: Any = field(compare=False)


async def main() -> None:
    pq: asyncio.PriorityQueue[PrioritizedJob] = asyncio.PriorityQueue()

    events = [
        (3, {"type": "newsletter", "user": "alice"}),
        (1, {"type": "password_reset", "user": "bob"}),
        (2, {"type": "order_confirm", "user": "charlie"}),
        (1, {"type": "fraud_alert", "user": "dave"}),
    ]

    for seq, (priority, payload) in enumerate(events):
        await pq.put(PrioritizedJob(priority=priority, seq=seq, payload=payload))

    while not pq.empty():
        job = await pq.get()
        print(f"우선순위={job.priority}, 순번={job.seq}, 작업={job.payload}")
        pq.task_done()


if __name__ == "__main__":
    asyncio.run(main())
```

실행 결과:

```text
우선순위=1, 순번=1, 작업={'type': 'password_reset', 'user': 'bob'}
우선순위=1, 순번=3, 작업={'type': 'fraud_alert', 'user': 'dave'}
우선순위=2, 순번=2, 작업={'type': 'order_confirm', 'user': 'charlie'}
우선순위=3, 순번=0, 작업={'type': 'newsletter', 'user': 'alice'}
```

`seq` 필드를 넣지 않고 `(1, dict_a)`와 `(1, dict_b)`처럼 튜플을 넣으면, 우선순위가 같을 때 파이썬이 두 번째 요소(`dict`)를 비교하려다 `TypeError: '<' not supported between instances of 'dict' and 'dict'`를 발생시킵니다. `dataclass`와 `compare=False`를 조합하면 이 문제를 원천적으로 차단할 수 있습니다.

### LifoQueue: 최신 요청 우선 처리

실시간 대시보드 메트릭이나 검색 자동완성 요청처럼 "오래된 항목보다 방금 들어온 최신 항목을 먼저 처리하는 것"이 유리한 경우에는 `asyncio.LifoQueue`를 사용합니다. 과부하 시에는 큐가 가득 찼을 때 오래된 데이터를 버리는(drop-oldest) 정책과 결합해 지연 시간을 안정화할 수 있습니다.

---

## 8.5 다단계 파이프라인(Pipeline)과 백프레셔 제어

실무 데이터 처리 시스템은 대부분 **수집 → 변환/검증 → 저장**처럼 여러 단계가 큐로 연결된 파이프라인 형태를 띱니다. 각 단계에 서로 다른 워커 수와 `maxsize`를 부여하면 병목 지점에 자원을 집중할 수 있습니다.

```mermaid
flowchart LR
    F["수집기\n(2 workers)"] --> Q1[("raw_queue\nmaxsize=20")]
    Q1 --> T["파서/변환기\n(4 workers)"]
    T --> Q2[("parsed_queue\nmaxsize=10")]
    Q2 --> S["DB 저장기\n(2 workers)"]
```

아래 예제는 3단계 파이프라인에서 하류(저장기)가 느려지면 상류(`raw_queue` → 수집기)까지 자연스럽게 속도가 조절되는 **백프레셔 전파**를 보여줍니다.

```python
import asyncio
from dataclasses import dataclass

_END = object()


@dataclass
class RawEvent:
    event_id: int
    raw_text: str


@dataclass
class ParsedEvent:
    event_id: int
    length: int
    upper_text: str


async def fetcher(out_q: asyncio.Queue[object], total: int) -> None:
    for i in range(total):
        await asyncio.sleep(0.02)  # 빠른 수집
        await out_q.put(RawEvent(event_id=i, raw_text=f"event-{i}"))
        print(f"[수집] #{i} (raw_q={out_q.qsize()})")
    await out_q.put(_END)


async def transformer(
    in_q: asyncio.Queue[object],
    out_q: asyncio.Queue[object],
) -> None:
    while True:
        item = await in_q.get()
        try:
            if item is _END:
                await out_q.put(_END)
                return
            assert isinstance(item, RawEvent)
            await asyncio.sleep(0.05)  # 중간 속도 변환
            parsed = ParsedEvent(
                event_id=item.event_id,
                length=len(item.raw_text),
                upper_text=item.raw_text.upper(),
            )
            await out_q.put(parsed)
        finally:
            in_q.task_done()


async def saver(in_q: asyncio.Queue[object], results: list[ParsedEvent]) -> None:
    while True:
        item = await in_q.get()
        try:
            if item is _END:
                return
            assert isinstance(item, ParsedEvent)
            await asyncio.sleep(0.12)  # 느린 DB 저장 (병목)
            results.append(item)
            print(f"    [저장] #{item.event_id} -> {item.upper_text}")
        finally:
            in_q.task_done()


async def main() -> None:
    raw_q: asyncio.Queue[object] = asyncio.Queue(maxsize=3)
    parsed_q: asyncio.Queue[object] = asyncio.Queue(maxsize=2)
    results: list[ParsedEvent] = []

    async with asyncio.TaskGroup() as tg:
        tg.create_task(fetcher(raw_q, total=6))
        tg.create_task(transformer(raw_q, parsed_q))
        tg.create_task(saver(parsed_q, results))

    print(f"파이프라인 완료: 총 {len(results)}건 저장")


if __name__ == "__main__":
    asyncio.run(main())
```

### `maxsize` 튜닝 가이드

- **너무 작으면(`maxsize=1`)**: 단계 간 미세한 지연 변동에도 워커가 자주 대기하여 처리량(throughput)이 떨어집니다.
- **너무 크면(`maxsize=0` 또는 수십만)**: 백프레셔가 작동하지 않고 장애 시 메모리 사용량이 급증하며, 큐 체류 시간(latency)이 길어집니다.
- **실무 권장 출발점**: 보통 해당 단계의 **소비자 워커 수의 2~4배**에서 시작해 메모리 한도와 목표 지연 시간(p95/p99)을 보며 조정합니다.

---

## 8.6 흔한 실수와 안티패턴

1. **`task_done()` 누락으로 인한 교착(Deadlock)**
   - 소비자 로직 중간에서 `continue`나 예외가 발생해 `queue.task_done()`이 호출되지 않으면 `await queue.join()`이 영원히 대기합니다. 반드시 `try ... finally: queue.task_done()` 패턴을 사용하세요.
2. **생산자 실패 시 소비자의 무한 대기**
   - `TaskGroup` 없이 `asyncio.gather()`로 생산자와 소비자를 함께 돌렸을 때 생산자만 예외로 죽으면, 소비자는 `await queue.get()`에서 영구 대기합니다. `TaskGroup`을 사용해 한쪽 실패 시 다른 쪽도 취소되도록 하세요.
3. **무제한 큐(`maxsize=0`) 방치**
   - 테스트에서는 문제없어 보이지만, 운영 환경에서 외부 DB가 잠시 느려지는 순간 수백만 개의 객체가 메모리에 쌓여 프로세스가 OOM Kill됩니다.
4. **모니터링 부재**
   - 큐는 병목을 숨기는 완충지대입니다. 실무에서는 주기적으로 `queue.qsize()`를 메트릭(Prometheus 등)으로 노출해 적체가 누적되는지 감시해야 합니다.

> [!IMPORTANT]
> `asyncio.Queue`는 **프로세스 메모리**에 데이터를 저장합니다. 프로세스가 비정상 종료(SIGKILL, 장애 등)되어도 유실되면 안 되는 결제·주문 같은 핵심 작업에는 Redis Streams, RabbitMQ, Apache Kafka 같은 영속성 메시지 브로커를 함께 사용해야 합니다.

---

## 요약

- `asyncio.Queue`는 단일 이벤트 루프 내에서 생산자와 소비자를 분리하고, `maxsize`를 통해 자연스러운 **백프레셔(Backpressure)**를 제공합니다.
- FIFO는 `Queue`, 우선순위 처리는 `PriorityQueue`, 최신 항목 우선 처리는 `LifoQueue`를 사용하며 `PriorityQueue`에서는 `@dataclass(order=True)`와 `compare=False`로 비교 오류를 예방합니다.
- 종료 전략은 `join() + cancel()`, 고유 객체를 이용한 `Sentinel` 패턴, Python 3.13의 `queue.shutdown()` 중 실행 환경과 요구사항에 맞게 선택합니다.
- 어떤 종료 전략을 쓰더라도 `task_done()`은 `try ... finally` 블록에서 호출하고, 다단계 파이프라인에서는 `TaskGroup`으로 수명주기와 예외 전파를 함께 관리합니다.

---

## 연습문제

1. **다중 워커 안전 종료 구현**: 생산자 3개가 각각 10개의 작업(정수 ID)을 만들고, 소비자 4개가 이를 처리하는 프로그램을 작성하세요. Python 3.12 이하에서도 동작하도록 Sentinel 패턴으로 작성한 뒤, Python 3.13 환경이라면 `queue.shutdown()` 버전으로 리팩터링해 보세요.
2. **우선순위 알림 발송기**: `EMERGENCY(0)`, `HIGH(1)`, `NORMAL(2)`, `LOW(3)` 4단계 우선순위를 가진 알림 작업을 `asyncio.PriorityQueue`로 처리하세요. 같은 우선순위일 때는 먼저 들어온 알림이 먼저 발송되도록 보장해야 합니다.
3. **3단계 파이프라인 병목 실험**: 8.5절의 파이프라인에서 `saver` 워커 수를 1개에서 4개로 늘렸을 때, 전체 소요 시간과 `raw_q.qsize()`의 최대치가 어떻게 변하는지 측정해 보세요.
4. **에러 격리 및 데드레터 큐(DLQ)**: 소비자 처리 중 특정 작업에서 `ValueError`가 발생하더라도 워커가 죽지 않고 실패한 작업을 별도의 `dlq: asyncio.Queue`로 보내고 `task_done()`을 정상 호출하도록 파이프라인을 확장하세요.

---

[◀ 이전: 7장. asyncio 동기화 원시 객체](ch07-asyncio동기화원시객체.md) | [📖 목차](00-목차.md) | [다음: 9장. 비동기 이터레이터와 제너레이터, 컨텍스트 ▶](ch09-비동기이터레이터와제너레이터_컨텍스트.md)
