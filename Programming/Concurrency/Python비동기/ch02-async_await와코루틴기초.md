# 2장. async/await와 코루틴 기초

[◀ 이전: 1장. Python 동시성 개요와 GIL](ch01-Python동시성개요와GIL.md) | [📖 목차](00-목차.md) | [다음: 3장. asyncio 이벤트 루프 아키텍처 ▶](ch03-asyncio이벤트루프아키텍처.md)

---

## 2.1 일반 함수, 제너레이터, 그리고 코루틴

Python에서 `async def`와 `await`가 어떻게 동작하는지 제대로 이해하려면 **일반 함수(서브루틴)**와 **제너레이터(generator)**, 그리고 **네이티브 코루틴(native coroutine)**의 차이를 살펴보는 것이 가장 빠른 길입니다.

- **일반 함수(`def`)**: 호출되면 처음부터 `return`을 만날 때까지 한 번에 실행되고, 스택 프레임이 사라집니다. 중간에 멈췄다가 이어서 실행할 수 없습니다.
- **제너레이터(`def` + `yield`)**: 실행을 잠시 **일시 정지(suspend)**하고 호출자에게 값을 반환한 뒤, 다음 `next()` 또는 `send()` 호출에서 **멈췄던 정확한 위치부터 재개(resume)**할 수 있습니다.
- **네이티브 코루틴(`async def`)**: Python 3.5(PEP 492)에서 도입된 전용 문법입니다. 제너레이터와 마찬가지로 실행을 일시 정지하고 재개할 수 있지만, **비동기 I/O 대기**와 **일반 데이터 반복(iteration)**의 의미를 문법적으로 명확히 분리합니다.

```python
import inspect


def normal_func() -> int:
    return 1


def gen_func():
    yield 1


async def coro_func() -> int:
    return 1


print("normal_func:", inspect.iscoroutinefunction(normal_func))
print("gen_func:   ", inspect.isgeneratorfunction(gen_func))
print("coro_func:  ", inspect.iscoroutinefunction(coro_func))

coro = coro_func()
print("coro 객체:  ", type(coro), inspect.iscoroutine(coro))
# 경고 방지를 위해 생성만 하고 실행하지 않은 코루틴은 닫아 줍니다.
coro.close()
```

출력:

```text
normal_func: False
gen_func:    True
coro_func:   True
coro 객체:   <class 'coroutine'> True
```

> [!IMPORTANT]
> `async def` 함수를 호출해도 **함수 본문은 단 한 줄도 실행되지 않습니다.** 호출 결과는 실행될 준비가 된 **코루틴 객체(coroutine object)**일 뿐입니다. 코루틴을 실제로 구동하려면 `await`하거나, `asyncio.create_task()`로 예약하거나, `asyncio.run()`에 전달해야 합니다.

---

## 2.2 코루틴의 생명주기와 상태

`inspect.getcoroutinestate()`를 사용하면 코루틴이 현재 어떤 상태인지 직접 관찰할 수 있습니다. 코루틴은 정확히 4가지 상태를 거칩니다.

1. `CORO_CREATED`: 호출되어 객체는 만들어졌지만 아직 한 번도 실행되지 않은 상태
2. `CORO_RUNNING`: 현재 실행 중인 상태
3. `CORO_SUSPENDED`: `await` 지점에서 일시 정지되어 결과를 기다리는 상태
4. `CORO_CLOSED`: 정상 반환(`return`), 예외 발생, 또는 `close()` 호출로 종료된 상태

```python
import asyncio
import inspect


async def step_demo() -> str:
    print("  [안] 실행 시작")
    await asyncio.sleep(0.05)
    print("  [안] 재개 후 종료 직전")
    return "완료"


async def main() -> None:
    coro = step_demo()
    print("1. 호출 직후:", inspect.getcoroutinestate(coro))

    task = asyncio.create_task(coro)
    await asyncio.sleep(0.01)
    print("2. 대기 중:  ", inspect.getcoroutinestate(coro))

    result = await task
    print("3. 완료 후:  ", inspect.getcoroutinestate(coro), "| 결과:", result)


asyncio.run(main())
```

출력:

```text
1. 호출 직후: CORO_CREATED
  [안] 실행 시작
2. 대기 중:   CORO_SUSPENDED
  [안] 재개 후 종료 직전
3. 완료 후:   CORO_CLOSED | 결과: 완료
```

### 코루틴은 일회용이다

한 번 `await`되어 `CORO_CLOSED` 상태가 된 코루틴 객체는 **다시 `await`할 수 없습니다.** 같은 작업을 다시 실행하고 싶다면 코루틴 함수를 새로 호출해 새 코루틴 객체를 만들어야 합니다.

```python
import asyncio


async def greet() -> str:
    return "안녕하세요"


async def main() -> None:
    coro = greet()
    print(await coro)
    try:
        print(await coro)  # RuntimeError!
    except RuntimeError as exc:
        print("재실행 오류:", exc)


asyncio.run(main())
```

출력:

```text
안녕하세요
재실행 오류: cannot reuse already awaited coroutine
```

---

## 2.3 Awaitable 프로토콜: `await` 뒤에 올 수 있는 것들

`await expr`에서 `expr`은 반드시 **Awaitable 객체**여야 합니다. Python 공식 데이터 모델에서 Awaitable은 `__await__()` 매직 메서드를 구현한 객체(타입 힌트로는 `collections.abc.Awaitable[T]`)이며, 실무에서는 주로 다음 세 가지를 만납니다.

| 종류 | 생성 방법 | 특징 |
|---|---|---|
| **Coroutine (코루틴)** | `async def` 함수 호출 | 호출만으로는 실행되지 않음. 직접 `await`하면 **순차 실행**됨 |
| **Task (태스크)** | `asyncio.create_task(coro)` | 코루틴을 이벤트 루프에 **즉시 예약**해 동시 실행을 시작함 |
| **Future (퓨처)** | `loop.create_future()` 등 | 저수준 결과 컨테이너. 나중에 `set_result()` / `set_exception()`으로 완료됨 |

타입 힌트에서는 일반 함수가 반환하는 모든 awaitable을 포괄하고 싶을 때 `Coroutine`보다 `Awaitable`을 주로 사용합니다.

```python
from __future__ import annotations

import asyncio
from collections.abc import Awaitable


async def measure[T](label: str, awaitable: Awaitable[T]) -> T:
    """임의의 Awaitable 실행 시간을 측정해 반환하는 제네릭 헬퍼."""
    loop = asyncio.get_running_loop()
    start = loop.time()
    try:
        return await awaitable
    finally:
        elapsed = loop.time() - start
        print(f"[{label}] {elapsed:.3f}s")


class SimpleAwaitable:
    """__await__를 직접 구현한 커스텀 Awaitable 예시."""

    def __init__(self, value: int) -> None:
        self._value = value

    def __await__(self):
        # asyncio.sleep(0)의 이터레이터에 위임하여 이벤트 루프에 한 번 양보
        yield from asyncio.sleep(0).__await__()
        return self._value * 2


async def main() -> None:
    res1 = await measure("coroutine", asyncio.sleep(0.05, result="ok"))
    res2 = await measure("custom", SimpleAwaitable(21))
    print("결과:", res1, res2)


asyncio.run(main())
```

출력:

```text
[coroutine] 0.051s
[custom] 0.000s
결과: ok 42
```

> [!TIP]
> 위 예제처럼 Python 3.12+의 새로운 제네릭 문법(`async def measure[T](...) -> T:`)을 사용하면 `TypeVar`를 따로 선언하지 않고도 깔끔하고 타입 안전한 비동기 헬퍼를 작성할 수 있습니다.

---

## 2.4 `await`는 동시 실행이 아니라 "기다림"이다

입문자가 가장 자주 빠지는 오해는 `async def` 안에서 `await`를 두 번 쓰면 두 작업이 동시에 실행된다고 착각하는 것입니다. 아래 두 함수를 비교해 보세요.

```python
import asyncio
import time


async def fetch_data(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"{name} 완료"


async def sequential_version() -> None:
    t0 = time.perf_counter()
    # 첫 번째가 완전히 끝난 뒤에야 두 번째 코루틴이 호출·실행됨
    a = await fetch_data("A", 0.3)
    b = await fetch_data("B", 0.3)
    print(f"순차 결과: {a}, {b} ({time.perf_counter() - t0:.3f}s)")


async def concurrent_version() -> None:
    t0 = time.perf_counter()
    # create_task로 두 코루틴을 동시에 이벤트 루프에 등록
    task_a = asyncio.create_task(fetch_data("A", 0.3))
    task_b = asyncio.create_task(fetch_data("B", 0.3))
    a = await task_a
    b = await task_b
    print(f"동시 결과: {a}, {b} ({time.perf_counter() - t0:.3f}s)")


async def main() -> None:
    await sequential_version()
    await concurrent_version()


asyncio.run(main())
```

출력:

```text
순차 결과: A 완료, B 완료 (0.605s)
동시 결과: A 완료, B 완료 (0.303s)
```

핵심은 단순합니다.
- `await coro()` → `coro()`를 실행하고 끝날 때까지 **그 자리에서 기다림(순차)**.
- `task = asyncio.create_task(coro())` → 작업을 백그라운드로 **예약**하고, 나중에 `await task`로 결과를 회수(동시).

Task 생성과 `gather()`, `TaskGroup`을 통한 다중 작업 조율은 **4장**과 **5장**에서 집중적으로 다룹니다.

---

## 2.5 코루틴 내부는 실제로 어떻게 움직이는가?

Python이 `await`를 어떻게 처리하는지 내부적으로 엿보면, 결국 저수준 `send(None)`과 `StopIteration` 프로토콜 위에 구축되어 있음을 알 수 있습니다.

```python
async def simple() -> str:
    return "즉시 반환"


coro = simple()
try:
    coro.send(None)
except StopIteration as stop:
    print("반환값:", stop.value)
```

출력:

```text
반환값: 즉시 반환
```

`await` 대상이 아직 완료되지 않았으면 코루틴은 내부적으로 `Future` 객체를 `yield`하며 제어권을 **이벤트 루프**로 넘깁니다. 이벤트 루프는 해당 `Future`가 완료될 때까지 다른 태스크들을 실행하다가, 완료되는 순간 `coro.send(None)`을 다시 호출해 중단되었던 지점부터 코드를 이어 나갑니다.

---

## 2.6 흔한 실수와 안티패턴

### 실수 1: `await`를 빼먹어 `RuntimeWarning: coroutine '...' was never awaited` 발생

```python
import asyncio


async def save_audit_log(message: str) -> None:
    await asyncio.sleep(0.01)
    print("로그 저장:", message)


async def main() -> None:
    # 잘못된 코드: 호출만 하고 await 하지 않음
    save_audit_log("사용자 로그인")


asyncio.run(main())
```

실행하면 `로그 저장`은 **절대 출력되지 않으며**, 가비지 컬렉션 시점에 다음 경고가 남습니다.

```text
RuntimeWarning: coroutine 'save_audit_log' was never awaited
```

실무에서는 테스트 환경에서 경고를 오류로 승격(`pytest -W error::RuntimeWarning`)해 이런 버그를 배포 전에 잡아내는 것이 좋습니다.

### 실수 2: "함수 색깔(Function Coloring)" 문제

동기 함수 안에서는 `await` 키워드를 직접 쓸 수 없습니다. 또한 `asyncio.run()`을 이미 실행 중인 이벤트 루프 안에서 또 호출하면 `RuntimeError: asyncio.run() cannot be called from a running event loop`가 발생합니다. 따라서:

- 애플리케이션의 **진입점(entry point)** 한 곳에서 `asyncio.run()`으로 루프를 열고,
- 그 아래 비동기 흐름은 일관되게 `async def`와 `await`로 유지합니다.
- 레거시 동기 라이브러리나 블로킹 코드는 직접 호출하지 말고 `asyncio.to_thread()`로 격리합니다(12장).

### 실수 3: `async def` 내부에서 블로킹 함수 호출

```python
async def bad_handler() -> None:
    import time
    time.sleep(2)  # ❌ 이벤트 루프 전체를 2초간 정지시킴!
```

대기해야 한다면 반드시 `await asyncio.sleep(2)`를 사용해야 합니다.

---

## 요약

- `async def` 함수는 호출 시 코루틴 객체를 반환할 뿐, 실행은 `await` / `create_task()` / `asyncio.run()`으로 구동될 때 시작됩니다.
- 코루틴은 `CORO_CREATED` → `CORO_RUNNING` ↔ `CORO_SUSPENDED` → `CORO_CLOSED` 상태를 거치며 **재사용할 수 없습니다**.
- `await` 뒤에 올 수 있는 객체는 `Coroutine`, `Task`, `Future` 등 `__await__()`를 구현한 `Awaitable`입니다.
- `await`는 동시 실행 명령이 아니라 **제어권을 루프에 양보하고 결과를 기다리는 키워드**입니다. 동시 실행을 위해서는 Task로 예약해야 합니다.

---

## 연습문제

1. `async def` 함수가 3단계 비동기 작업을 수행할 때, 각 단계마다 `inspect.getcoroutinestate()`를 출력해 상태 전환을 눈으로 확인해 보세요.
2. `await asyncio.sleep()`을 쓰지 않고, `__await__()`에서 단순 `yield` 한 번으로 동작하는 커스텀 Awaitable을 작성해 `coro.send(None)`으로 직접 수동 구동해 보세요.
3. 2.4절의 `fetch_data` 예제를 수정해 5개의 서로 다른 지연 시간(`0.1`, `0.4`, `0.2`, `0.5`, `0.3`)을 가진 작업을 순차 실행과 동시 실행으로 비교하고, 왜 총 시간이 `sum`과 `max`로 각각 수렴하는지 확인해 보세요.
4. `RuntimeWarning: coroutine '...' was never awaited`를 발생시키는 코드를 일부러 작성한 뒤, `python -W error` 옵션으로 실행했을 때 어떻게 예외로 변환되는지 확인해 보세요.

---

[◀ 이전: 1장. Python 동시성 개요와 GIL](ch01-Python동시성개요와GIL.md) | [📖 목차](00-목차.md) | [다음: 3장. asyncio 이벤트 루프 아키텍처 ▶](ch03-asyncio이벤트루프아키텍처.md)
