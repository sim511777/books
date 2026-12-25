# 4장. Task 생성과 스케줄링

[◀ 이전: 3장. asyncio 이벤트 루프 아키텍처](ch03-asyncio이벤트루프아키텍처.md) | [📖 목차](00-목차.md) | [다음: 5장. TaskGroup과 구조적 동시성 ▶](ch05-TaskGroup과구조적동시성.md)

---

코루틴 함수(`async def`)를 호출하는 것만으로는 코드가 실행되지 않으며, `await coro()`를 직접 호출하면 해당 코루틴이 끝날 때까지 현재 코루틴이 기다리므로 사실상 순차 실행과 다르지 않습니다. `asyncio`에서 여러 I/O 작업을 진정으로 **동시에(concurrently)** 진행하려면 코루틴을 이벤트 루프의 스케줄링 대상인 `Task` 객체로 감싸야 합니다.

이 장에서는 `Task`의 내부 동작과 생명주기, 강한 참조(strong reference) 유지 패턴, `gather()`와 `as_completed()` 등 다중 작업 조율 도구, 그리고 Python 3.12에 도입된 `eager_task_factory`까지 실무 중심으로 살펴봅니다.

---

## 4.1 Future, Coroutine, Task의 관계

`asyncio`에는 실행 가능한(awaitable) 세 가지 핵심 타입이 존재합니다.

| 구분 | 설명 | 스케줄링 여부 | 주요 용도 |
| :--- | :--- | :--- | :--- |
| **Coroutine** | `async def` 함수 호출 결과. 자체적으로 상태를 보관하는 프레임 객체 | 스스로 스케줄링되지 않음 | 비동기 로직의 기본 단위 |
| **Future** | 미래에 결정될 결과(또는 예외)를 표현하는 저수준 컨테이너 | 콜백 등록 및 결과 설정(`set_result`) | 콜백 기반 API를 `await`로 브리징 |
| **Task** | `Future`의 서브클래스. 코루틴을 이벤트 루프에서 자동 구동 | 이벤트 루프의 ready queue에 자동 등록 | 다중 코루틴의 동시 실행과 취소 |

`Task`는 내부적으로 코루틴의 `send(None)`을 호출하여 첫 번째 `await` 지점까지 진행하고, 반환된 `Future`에 완료 콜백(`_wakeup`)을 등록합니다. 해당 `Future`가 완료되면 콜백이 다시 이벤트 루프에 `Task._step()`을 예약하여 코루틴을 다음 중단 지점까지 밀어줍니다.

```mermaid
stateDiagram-v2
    [*] --> Pending: create_task(coro)
    Pending --> Running: 이벤트 루프가 _step() 실행
    Running --> Suspended: await 미완료 Future
    Suspended --> Pending: Future 완료 → _wakeup 콜백
    Running --> Done: return 값 반환
    Running --> Cancelled: task.cancel() 및 CancelledError 전파
    Running --> Failed: 처리되지 않은 예외 발생
    Done --> [*]
    Cancelled --> [*]
    Failed --> [*]
```

---

## 4.2 `create_task()`와 강한 참조(Strong Reference) 패턴

코루틴을 백그라운드 태스크로 즉시 예약하는 가장 기본적인 방법은 `asyncio.create_task()`입니다.

```python
import asyncio
import time


async def fetch_data(name: str, delay: float) -> str:
    print(f"[{name}] 요청 시작")
    await asyncio.sleep(delay)
    print(f"[{name}] 응답 완료")
    return f"{name}: ok ({delay}s)"


async def main() -> None:
    start = time.perf_counter()

    # 순차 실행이라면 1.0 + 0.5 + 0.8 = 2.3초가 걸리지만
    # create_task()로 예약하면 동시에 I/O 대기를 시작합니다.
    t1 = asyncio.create_task(fetch_data("users", 1.0), name="fetch-users")
    t2 = asyncio.create_task(fetch_data("orders", 0.5), name="fetch-orders")
    t3 = asyncio.create_task(fetch_data("inventory", 0.8), name="fetch-inventory")

    results = [await t1, await t2, await t3]
    elapsed = time.perf_counter() - start
    print(f"결과: {results}")
    print(f"총 소요 시간: {elapsed:.2f}s")


asyncio.run(main())
```

실행 결과:

```text
[users] 요청 시작
[orders] 요청 시작
[inventory] 요청 시작
[orders] 응답 완료
[inventory] 응답 완료
[users] 응답 완료
결과: ['users: ok (1.0s)', 'orders: ok (0.5s)', 'inventory: ok (0.8s)']
총 소요 시간: 1.00s
```

### 주의: 이벤트 루프는 Task에 대한 약한 참조만 보관합니다

Python 공식 문서에서 가장 강조하는 실수 중 하나는 반환된 `Task` 객체를 변수에 저장하지 않는 것입니다.

```python
# ❌ 위험한 코드: Task가 GC 대상이 되어 실행 도중 조용히 사라질 수 있음
asyncio.create_task(send_audit_log(event))
```

`asyncio` 이벤트 루프는 태스크에 대해 **약한 참조(weak reference)**만 유지합니다. 다른 곳에서 참조하지 않으면 가비지 컬렉터(GC)가 완료 전인 태스크를 수거해 버릴 수 있습니다.

"Fire-and-forget" 방식으로 태스크를 띄워야 한다면 반드시 집합(`set`)에 강한 참조를 저장하고 `add_done_callback(background_tasks.discard)`로 완료 시 자동 제거해야 합니다.

```python
import asyncio
from typing import Any


class BackgroundTaskRunner:
    """강한 참조를 안전하게 관리하는 백그라운드 태스크 실행기."""

    def __init__(self) -> None:
        self._tasks: set[asyncio.Task[Any]] = set()

    def spawn(self, coro: Any, *, name: str | None = None) -> asyncio.Task[Any]:
        task = asyncio.create_task(coro, name=name)
        self._tasks.add(task)
        task.add_done_callback(self._on_done)
        return task

    def _on_done(self, task: asyncio.Task[Any]) -> None:
        self._tasks.discard(task)
        if not task.cancelled():
            exc = task.exception()
            if exc is not None:
                print(f"[경고] 백그라운드 태스크 {task.get_name()} 실패: {exc!r}")

    async def wait_all(self) -> None:
        if self._tasks:
            await asyncio.gather(*list(self._tasks), return_exceptions=True)


async def send_email(to: str, delay: float) -> None:
    await asyncio.sleep(delay)
    if to == "bad@example.com":
        raise RuntimeError("SMTP 연결 거부")
    print(f"이메일 발송 완료: {to}")


async def main() -> None:
    runner = BackgroundTaskRunner()
    runner.spawn(send_email("alice@example.com", 0.2), name="mail-alice")
    runner.spawn(send_email("bad@example.com", 0.1), name="mail-bad")
    runner.spawn(send_email("bob@example.com", 0.3), name="mail-bob")

    await runner.wait_all()


asyncio.run(main())
```

> **팁**: Python 3.11+ 환경에서는 단순히 `background_tasks`를 관리하기보다 다음 장에서 다룰 `asyncio.TaskGroup`을 사용하는 것이 생명주기 관리와 예외 전파 면에서 훨씬 안전합니다.

---

## 4.3 태스크 이름, 조회 및 인트로스펙션

프로덕션 환경에서 수많은 태스크가 동시에 돌아갈 때 디버깅을 위해 태스크에 명확한 이름을 부여하는 습관이 중요합니다.

- `asyncio.create_task(coro, name="worker-1")` / `task.set_name("...")` / `task.get_name()`
- `asyncio.current_task()`: 현재 실행 중인 `Task` 객체 반환
- `asyncio.all_tasks()`: 현재 이벤트 루프에 존재하는 아직 완료되지 않은 모든 `Task` 집합 반환

```python
import asyncio


async def worker(worker_id: int) -> None:
    me = asyncio.current_task()
    print(f"시작: {me.get_name() if me else 'unknown'}")
    await asyncio.sleep(0.3)


async def monitor() -> None:
    await asyncio.sleep(0.1)
    pending = asyncio.all_tasks()
    print(f"현재 활성 태스크 수: {len(pending)}")
    for task in sorted(pending, key=lambda t: t.get_name()):
        print(f"  - {task.get_name()} (done={task.done()})")


async def main() -> None:
    tasks = [asyncio.create_task(worker(i), name=f"worker-{i}") for i in range(3)]
    tasks.append(asyncio.create_task(monitor(), name="monitor"))
    await asyncio.gather(*tasks)


asyncio.run(main())
```

실행 결과:

```text
시작: worker-0
시작: worker-1
시작: worker-2
현재 활성 태스크 수: 5
  - Task-1 (done=False)
  - monitor (done=False)
  - worker-0 (done=False)
  - worker-1 (done=False)
  - worker-2 (done=False)
```

---

## 4.4 다중 태스크 조율: `gather`, `wait`, `as_completed`

여러 태스크를 묶어 결과를 수집하거나 완료 순서대로 처리할 때는 상황에 맞는 표준 API를 선택해야 합니다.

| 함수 | 반환 형태 | 완료 순서 | 예외 처리 기본 동작 | 실무 적합 사례 |
| :--- | :--- | :--- | :--- | :--- |
| `asyncio.gather(*aws)` | 결과 `list` | 입력 순서 유지 | 첫 예외 즉시 전파(나머지 계속 실행) | 모든 결과가 필요한 병렬 조회 |
| `asyncio.wait(aws, return_when=...)` | `(done, pending)` 세트 | 무관 | 예외를 즉시 올리지 않음(`task.exception()` 확인) | 첫 완료 응답만 취하거나(`FIRST_COMPLETED`) 세밀한 취소 제어 |
| `asyncio.as_completed(aws)` | 이터레이터(Python 3.13에서 async iterator도 지원) | **완료된 순서** | 해당 `await` 시점에 예외 발생 | 스트리밍/점진적 UI 갱신 |

### `asyncio.gather()`와 `return_exceptions=True`

```python
import asyncio


async def fetch_score(user_id: int) -> int:
    await asyncio.sleep(0.1 * user_id)
    if user_id == 2:
        raise ValueError(f"사용자 {user_id} 점수 조회 실패")
    return user_id * 100


async def main() -> None:
    results = await asyncio.gather(
        fetch_score(1),
        fetch_score(2),
        fetch_score(3),
        return_exceptions=True,
    )
    for uid, res in enumerate(results, start=1):
        if isinstance(res, Exception):
            print(f"user {uid}: 오류 ({res})")
        else:
            print(f"user {uid}: 점수 {res}")


asyncio.run(main())
```

실행 결과:

```text
user 1: 점수 100
user 2: 오류 (사용자 2 점수 조회 실패)
user 3: 점수 300
```

> **주의**: `return_exceptions=False`(기본값)일 때 한 태스크에서 예외가 발생해도 **나머지 태스크는 자동으로 취소되지 않습니다**. 이 문제를 해결하는 구조적 동시성이 바로 5장의 `TaskGroup`입니다.

### `asyncio.wait()`로 첫 번째 성공 응답만 채택하기

```python
import asyncio


async def query_replica(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"from {name} ({delay}s)"


async def main() -> None:
    tasks = {
        asyncio.create_task(query_replica("replica-a", 0.5), name="replica-a"),
        asyncio.create_task(query_replica("replica-b", 0.15), name="replica-b"),
        asyncio.create_task(query_replica("replica-c", 0.4), name="replica-c"),
    }

    done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)

    winner = done.pop()
    print(f"최단 응답: {winner.result()}")

    # 나머지 대기 중인 태스크 정리
    for task in pending:
        task.cancel()
    await asyncio.gather(*pending, return_exceptions=True)


asyncio.run(main())
```

### `asyncio.as_completed()`로 완료 순서대로 처리하기

```python
import asyncio


async def download(file_id: int, size_sec: float) -> tuple[int, float]:
    await asyncio.sleep(size_sec)
    return file_id, size_sec


async def main() -> None:
    coros = [
        download(1, 0.4),
        download(2, 0.1),
        download(3, 0.25),
    ]
    for fut in asyncio.as_completed(coros):
        file_id, elapsed = await fut
        print(f"파일 {file_id} 완료 ({elapsed}s)")


asyncio.run(main())
```

Python 3.13에서는 `as_completed()`가 **비동기 이터레이터(`async for`)**로도 확장되어, 내부적으로 생성된 `Task` 객체 자체를 직접 받아 상태와 이름을 확인할 수 있습니다.

---

## 4.5 Python 3.12+ `eager_task_factory`와 스케줄링 최적화

기존 `asyncio.create_task()`는 태스크를 생성한 뒤 **즉시 실행하지 않고** 이벤트 루프의 ready queue에 넣습니다. 따라서 다음 `await` 양보가 발생해야 코루틴의 첫 번째 줄이 실행됩니다.

문제는 **캐시 히트처럼 I/O 없이 즉시 끝나는 코루틴**이 많을 때입니다. 매번 태스크 객체를 힙에 할당하고 ready queue를 한 바퀴 도는 오버헤드가 누적됩니다. Python 3.12에서 추가된 `asyncio.eager_task_factory`는 `create_task()` 호출 시 **즉시 동기적으로 첫 번째 중단점까지 실행**하고, 코루틴이 그 자리에서 `return`해 버리면 이벤트 루프 스케줄링을 아예 생략합니다.

```python
import asyncio


cache: dict[str, str] = {"user:1": "Kim"}


async def get_user(key: str) -> str:
    # 캐시 히트 시 await가 전혀 없음!
    if key in cache:
        return cache[key]
    await asyncio.sleep(0.05)  # DB 조회 시뮬레이션
    return f"DB-{key}"


async def main() -> None:
    loop = asyncio.get_running_loop()
    loop.set_task_factory(asyncio.eager_task_factory)

    # eager_task_factory 적용 시 캐시 히트 태스크는 생성 즉시 done 상태가 됩니다.
    t_hit = asyncio.create_task(get_user("user:1"))
    t_miss = asyncio.create_task(get_user("user:2"))

    print(f"t_hit 즉시 완료 여부: {t_hit.done()}")   # True
    print(f"t_miss 즉시 완료 여부: {t_miss.done()}")  # False

    print("결과:", await t_hit, await t_miss)


asyncio.run(main())
```

실행 결과:

```text
t_hit 즉시 완료 여부: True
t_miss 즉시 완료 여부: False
결과: Kim DB-user:2
```

### `eager_task_factory` 사용 시 주의할 점

1. **실행 순서 가정 깨짐**: 기존 코드가 "`create_task()` 후 아래 줄에서 상태를 초기화해도 태스크가 아직 시작 안 했으니 안전하다"는 암묵적 가정에 의존한다면 버그가 발생할 수 있습니다.
2. **예외 타이밍 변화**: `create_task()` 호출 중에 예외가 발생할 수 있는 구조가 아닌, 태스크 내부에 예외가 저장되는 것은 동일하지만, `asyncio.current_task()` 반환값이 기대와 달라질 수 있습니다.
3. **권장 적용 대상**: 캐시 계층, 이미 완료된 데이터를 자주 반환하는 고처리량 API 서버나 RPC 게이트웨이에서 벤치마크로 효과를 검증한 뒤 적용하십시오.

---

## 4.6 공정한 스케줄링과 `await asyncio.sleep(0)`

단일 스레드 이벤트 루프는 선점형(preemptive)이 아니라 **협력형(cooperative)**입니다. 어떤 태스크가 `await` 없이 긴 루프를 돌면 다른 모든 태스크가 굶주림(starvation) 상태에 빠집니다.

CPU 연산량이 적당히 있는 루프를 여러 태스크가 나눠 실행해야 한다면 주기적으로 `await asyncio.sleep(0)`을 호출하여 ready queue의 다른 태스크에게 실행 기회를 양보할 수 있습니다. (무거운 CPU 연산은 12~14장의 스레드/프로세스 풀로 오프로딩해야 합니다.)

```python
import asyncio


async def cooperative_loop(name: str) -> None:
    for step in range(3):
        print(f"{name}: step {step}")
        await asyncio.sleep(0)  # 현재 틱의 다른 준비된 태스크에게 양보


async def main() -> None:
    await asyncio.gather(
        cooperative_loop("A"),
        cooperative_loop("B"),
    )


asyncio.run(main())
```

실행 결과:

```text
A: step 0
B: step 0
A: step 1
B: step 1
A: step 2
B: step 2
```

---

## 4.7 흔한 실수와 모범 사례

- **코루틴을 저장하지 않고 버리기**: `asyncio.create_task()`의 반환값을 무시하면 GC 수거 위험이 있습니다. 항상 변수에 담거나 강한 참조 집합/TaskGroup으로 관리합니다.
- **불필요한 `await create_task(...)`**: 생성 직후 바로 `await`만 할 것이라면 그냥 `await coro()`를 호출하는 것이 오버헤드가 적습니다. 동시 실행은 여러 태스크를 **먼저 모두 생성**한 뒤 기다릴 때 발생합니다.
- **예외 무시 방지**: `gather(..., return_exceptions=True)` 결과를 로그나 분기로 검사하지 않으면 장애가 조용히 묻힙니다.
- **태스크 이름 지정**: `name=` 인자를 일관된 규칙(`"{role}-{id}"`)으로 지정하면 로그 및 프로파일링 가독성이 크게 향상됩니다.

---

## 요약

- `Task`는 `Future`를 상속해 이벤트 루프가 코루틴의 단계를 자동 구동하게 만드는 스케줄링 단위입니다.
- 이벤트 루프는 `Task`를 약한 참조로만 보관하므로, fire-and-forget 태스크는 반드시 `set`과 `add_done_callback(tasks.discard)`로 강한 참조를 유지해야 합니다.
- `gather()`는 입력 순서 보존, `wait()`는 `FIRST_COMPLETED` 등 세밀한 제어, `as_completed()`는 완료 순서 스트리밍에 적합합니다.
- Python 3.12+의 `asyncio.eager_task_factory`는 I/O 없이 즉시 끝나는 코루틴이 많을 때 스케줄링 오버헤드를 줄여줍니다.

## 연습문제

1. `BackgroundTaskRunner` 클래스를 확장하여, 실행 중인 태스크가 10개를 넘지 않도록 제한하고 `cancel_all()` 메서드를 호출하면 모든 태스크를 안전하게 취소하고 완료를 기다리도록 구현해 보세요.
2. 서로 다른 지연 시간을 가진 5개의 가상 API 호출을 `asyncio.wait(..., return_when=asyncio.FIRST_COMPLETED)`로 실행하되, **가장 먼저 성공한 2개**의 응답만 수집하고 나머지 3개는 취소하는 코드를 작성해 보세요.
3. 캐시 히트율이 80%인 코루틴 10,000개를 실행할 때 기본 태스크 팩토리와 `asyncio.eager_task_factory`의 실행 시간을 `time.perf_counter()`로 비교 벤치마크해 보세요.
4. `asyncio.as_completed()`를 사용하여 6개의 다운로드 작업 중 하나에서 예외가 발생하더라도 나머지 작업의 결과를 계속 출력하고 마지막에 실패 목록을 요약하는 스크립트를 작성해 보세요.

---

[◀ 이전: 3장. asyncio 이벤트 루프 아키텍처](ch03-asyncio이벤트루프아키텍처.md) | [📖 목차](00-목차.md) | [다음: 5장. TaskGroup과 구조적 동시성 ▶](ch05-TaskGroup과구조적동시성.md)
