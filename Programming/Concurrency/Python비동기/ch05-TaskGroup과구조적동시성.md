# 5장. TaskGroup과 구조적 동시성

[◀ 이전: 4장. Task 생성과 스케줄링](ch04-Task생성과스케줄링.md) | [📖 목차](00-목차.md) | [다음: 6장. 취소, 타임아웃, 예외 처리 ▶](ch06-취소_타임아웃_예외처리.md)

---

전통적인 `asyncio.create_task()`나 `asyncio.gather()`는 여러 비동기 작업을 쉽게 띄울 수 있지만, **작업 중 하나가 실패하거나 부모 코루틴이 취소될 때 고아 태스크(orphan task)가 남는 문제**를 근본적으로 해결하지 못합니다.

Python 3.11에서 도입된 `asyncio.TaskGroup`과 `ExceptionGroup`(`except*`)은 동시성 코드에 **구조적 동시성(Structured Concurrency)**을 가져다줍니다. 이 장에서는 구조적 동시성의 핵심 원칙, `TaskGroup`의 동작 방식, `gather()`와의 차이점, 그리고 다중 예외 처리 패턴을 실무 예제와 함께 익힙니다.

---

## 5.1 구조적 동시성이란 무엇인가?

구조적 프로그래밍에서 `goto` 대신 `if`/`for`/`def` 블록을 사용해 제어 흐름이 반드시 한곳으로 수렴하게 만든 것처럼, **구조적 동시성**은 동시 실행되는 태스크의 생명주기를 **어휘적 블록(`async with`) 안에 가두는 패러다임**입니다.

핵심 불변식(invariant)은 다음 세 가지입니다.

1. **명확한 소유권**: `async with asyncio.TaskGroup() as tg:` 블록 안에서 생성된 모든 태스크는 해당 `tg`에 속합니다.
2. **종료 보장**: `async with` 블록을 빠져나갈 때는 반드시 그룹 내 모든 태스크가 완료(성공·실패·취소 중 하나)된 상태입니다. 고아 태스크가 절대 누수되지 않습니다.
3. **실패 전파와 자동 취소**: 그룹 내 태스크 중 하나라도 예외로 실패하면, 나머지 실행 중인 태스크가 **즉시 자동 취소**되고, 발생한 모든 예외가 `ExceptionGroup`으로 묶여 호출자에게 전달됩니다.

```mermaid
flowchart TD
    Enter["async with TaskGroup() as tg"] --> T1["tg.create_task(task_a)"]
    Enter --> T2["tg.create_task(task_b)"]
    Enter --> T3["tg.create_task(task_c)"]
    T1 -->|성공| Wait["블록 종료 대기"]
    T2 -->|예외 발생!| Cancel["나머지 실행 중 태스크 자동 취소"]
    Cancel --> T3
    T3 -->|CancelledError 처리 후 종료| Wait
    Wait --> Exit["ExceptionGroup으로 묶어 블록 밖으로 전파"]
```

---

## 5.2 `TaskGroup` 기본 사용법

`TaskGroup`은 `create_task()`로 태스크를 등록하고, `async with` 블록이 끝날 때 자동으로 모든 태스크의 완료를 기다립니다.

```python
import asyncio


async def fetch_profile(user_id: int) -> dict[str, object]:
    await asyncio.sleep(0.2)
    return {"id": user_id, "name": f"user-{user_id}"}


async def fetch_orders(user_id: int) -> list[str]:
    await asyncio.sleep(0.35)
    return [f"order-{user_id}-A", f"order-{user_id}-B"]


async def fetch_notifications(user_id: int) -> int:
    await asyncio.sleep(0.1)
    return 3


async def load_dashboard(user_id: int) -> dict[str, object]:
    async with asyncio.TaskGroup() as tg:
        profile_task = tg.create_task(fetch_profile(user_id), name="profile")
        orders_task = tg.create_task(fetch_orders(user_id), name="orders")
        notif_task = tg.create_task(fetch_notifications(user_id), name="notif")

    # 이 줄에 도달했을 때는 세 태스크가 모두 성공적으로 완료된 것이 보장됩니다.
    return {
        "profile": profile_task.result(),
        "orders": orders_task.result(),
        "unread": notif_task.result(),
    }


async def main() -> None:
    data = await load_dashboard(42)
    print(data)


asyncio.run(main())
```

실행 결과:

```text
{'profile': {'id': 42, 'name': 'user-42'}, 'orders': ['order-42-A', 'order-42-B'], 'unread': 3}
```

### `TaskGroup` vs `asyncio.gather()` 비교

| 항목 | `asyncio.gather()` | `asyncio.TaskGroup` |
| :--- | :--- | :--- |
| 도입 버전 | Python 3.4 | Python 3.11 |
| 강한 참조 관리 | 내부 관리 | 그룹이 강하게 보관(누수 없음) |
| 한 태스크 실패 시 나머지 태스크 | **계속 실행됨** (수동 취소 필요) | **즉시 자동 취소** |
| 동시 다발적 예외 수집 | 첫 예외만 전파(또는 `return_exceptions=True` 리스트) | `ExceptionGroup`으로 **모든 예외 보존** |
| 동적 태스크 추가 | 불가능(호출 시 인자 고정) | 가능(블록 내부나 자식 태스크가 `tg.create_task()` 호출) |
| 결과 반환 방식 | 리스트로 한 번에 반환 | 개별 `task.result()` 호출 |

> **권장 사항**: Python 3.11 이상으로 새 비동기 코드를 작성할 때는 `gather()`보다 `TaskGroup`을 기본 선택지로 삼으십시오. 단, 한 태스크의 실패가 다른 태스크의 성공 결과를 무효화하면 안 되는 **부분 성공(partial success)** 패턴에서는 `gather(..., return_exceptions=True)` 또는 태스크 내부 예외 처리가 여전히 유용합니다.

---

## 5.3 `ExceptionGroup`과 `except*` 문법

`TaskGroup`에서 하나 이상의 태스크가 예외를 던지면, 파이썬은 단일 예외라 하더라도 `ExceptionGroup`(또는 `BaseException` 포함 시 `BaseExceptionGroup`)으로 감싸서 발생시킵니다.

`except*` 문법을 사용하면 그룹 안에 섞여 있는 여러 예외 타입을 종류별로 우아하게 분리 처리할 수 있습니다.

```python
import asyncio


async def job_value_error() -> None:
    await asyncio.sleep(0.05)
    raise ValueError("잘못된 입력 형식")


async def job_timeout_error() -> None:
    await asyncio.sleep(0.05)
    raise TimeoutError("외부 API 응답 지연")


async def job_slow_ok() -> None:
    try:
        await asyncio.sleep(1.0)
    except asyncio.CancelledError:
        print("job_slow_ok: 다른 태스크 실패로 자동 취소됨")
        raise


async def main() -> None:
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(job_value_error())
            tg.create_task(job_timeout_error())
            tg.create_task(job_slow_ok())
    except* ValueError as eg:
        for exc in eg.exceptions:
            print(f"[ValueError 처리] {exc}")
    except* TimeoutError as eg:
        for exc in eg.exceptions:
            print(f"[TimeoutError 처리] {exc}")


asyncio.run(main())
```

실행 결과:

```text
job_slow_ok: 다른 태스크 실패로 자동 취소됨
[ValueError 처리] 잘못된 입력 형식
[TimeoutError 처리] 외부 API 응답 지연
```

### `except*` 핵심 규칙

- 일반 `except`와 `except*`는 **같은 `try` 블록에 혼용할 수 없습니다.**
- `except*` 절의 변수(`eg`)는 항상 단일 예외가 아니라 `ExceptionGroup` 객체입니다. 개별 예외는 `eg.exceptions` 튜플에 담겨 있습니다.
- 하나의 `ExceptionGroup`에 `ValueError`와 `TimeoutError`가 동시에 들어 있으면, 일치하는 **모든 `except*` 절이 순서대로 실행**됩니다.
- 처리되지 않은 나머지 예외는 자동으로 새로운 `ExceptionGroup`으로 묶여 상위로 재전파됩니다.
- `except*` 안에서는 `break`, `continue`, `return`을 사용할 수 없습니다(여러 절이 동시에 실행될 수 있기 때문).

---

## 5.4 동적 태스크 생성과 중첩 `TaskGroup`

`TaskGroup`의 큰 장점 중 하나는 실행 도중에 태스크 자체가 `tg`에 새 태스크를 추가할 수 있다는 점입니다. 예를 들어 웹 크롤러나 디렉터리 탐색기처럼 작업이 진행되면서 새로운 하위 작업이 발견되는 구조에 잘 맞습니다.

```python
import asyncio


async def crawl(url: str, depth: int, tg: asyncio.TaskGroup, visited: set[str]) -> None:
    if url in visited or depth > 2:
        return
    visited.add(url)

    print(f"{'  ' * depth}방문: {url}")
    await asyncio.sleep(0.05)

    # 현재 페이지에서 발견한 하위 링크를 같은 TaskGroup에 동적으로 등록
    links = [f"{url}/a", f"{url}/b"] if depth < 2 else []
    for link in links:
        tg.create_task(crawl(link, depth + 1, tg, visited))


async def main() -> None:
    visited: set[str] = set()
    async with asyncio.TaskGroup() as tg:
        tg.create_task(crawl("https://example.com", 0, tg, visited))
    print(f"총 방문 페이지 수: {len(visited)}")


asyncio.run(main())
```

실행 결과:

```text
방문: https://example.com
  방문: https://example.com/a
  방문: https://example.com/b
    방문: https://example.com/a/a
    방문: https://example.com/a/b
    방문: https://example.com/b/a
    방문: https://example.com/b/b
총 방문 페이지 수: 7
```

---

## 5.5 실무 패턴: `TaskGroup` + `Semaphore`로 부분 실패 허용하기

실무에서는 수백 개의 요청을 동시에 보내되,
1. 동시 실행 수는 `Semaphore`로 제한하고,
2. 일부 실패가 전체 배치를 중단시키지 않게 결과 객체(`Result` 패턴)로 수집하며,
3. 전체 생명주기와 취소 정리는 `TaskGroup`에 맡기는 패턴을 자주 씁니다.

```python
import asyncio
from dataclasses import dataclass


@dataclass(slots=True)
class FetchResult:
    item_id: int
    data: str | None = None
    error: str | None = None


async def fetch_item_safe(
    item_id: int,
    sem: asyncio.Semaphore,
) -> FetchResult:
    async with sem:
        try:
            await asyncio.sleep(0.05)
            if item_id % 4 == 0:
                raise ConnectionError(f"item {item_id} 일시 장애")
            return FetchResult(item_id=item_id, data=f"payload-{item_id}")
        except Exception as exc:
            # 예상 가능한 비즈니스/네트워크 오류를 결과 객체로 감싸
            # TaskGroup 전체 취소를 방지합니다.
            return FetchResult(item_id=item_id, error=str(exc))


async def main() -> None:
    sem = asyncio.Semaphore(3)
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch_item_safe(i, sem)) for i in range(1, 9)]

    results = [t.result() for t in tasks]
    ok = [r for r in results if r.error is None]
    fail = [r for r in results if r.error is not None]
    print(f"성공: {len(ok)}건, 실패: {len(fail)}건")
    for r in fail:
        print(f"  - item {r.item_id}: {r.error}")


asyncio.run(main())
```

---

## 5.6 `TaskGroup`에서 태스크 취소 시 주의할 점

`TaskGroup` 블록 안에서 **특정 태스크 하나만** `task.cancel()`하면 해당 태스크는 조용히 취소되고 그룹 내 다른 태스크는 계속 실행됩니다. 반면, **예외(`CancelledError`가 아닌 예외)**가 발생하면 그룹 전체가 취소됩니다.

또한 `TaskGroup`을 종료하는 시점에 `ExceptionGroup`과 `CancelledError`가 함께 발생하면, `CancelledError`가 우선 전파되어 구조적 취소 계약을 지킵니다. `TaskGroup` 자체를 일찍 중단하고 싶을 때는 내부에서 전용 예외(예: `class TerminateGroup(Exception): pass`)를 발생시키고 바깥에서 `except* TerminateGroup:`으로 잡는 패턴을 쓸 수 있습니다.

```python
import asyncio


class StopAll(Exception):
    pass


async def monitor(seconds: float) -> None:
    await asyncio.sleep(seconds)
    raise StopAll("목표 조건 달성으로 그룹 종료")


async def worker(name: str) -> None:
    try:
        while True:
            print(f"{name} 작업 중...")
            await asyncio.sleep(0.1)
    except asyncio.CancelledError:
        print(f"{name} 정리 완료")
        raise


async def main() -> None:
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(worker("A"))
            tg.create_task(worker("B"))
            tg.create_task(monitor(0.25))
    except* StopAll:
        print("모든 워커를 안전하게 종료했습니다.")


asyncio.run(main())
```

---

## 요약

- 구조적 동시성은 `async with TaskGroup()` 블록으로 태스크의 소유권과 종료 시점을 보장하여 고아 태스크 누수를 원천 차단합니다.
- `TaskGroup` 내 한 태스크에서 예외가 발생하면 나머지 태스크가 즉시 취소되고 모든 예외가 `ExceptionGroup`으로 묶여 전파됩니다.
- `except*` 문법은 `ExceptionGroup` 안의 여러 예외 타입을 손실 없이 분리 처리하게 해 줍니다.
- 부분 실패를 허용해야 하는 배치 작업은 태스크 내부에서 예외를 결과 객체(`FetchResult`)로 변환하고, 생명주기·동시성 제한은 `TaskGroup` + `Semaphore`로 관리하는 것이 깔끔합니다.

## 연습문제

1. `TaskGroup`을 사용하여 3개의 가상 마이크로서비스(`auth`, `billing`, `shipping`)를 병렬 호출하고, 결과를 하나의 딕셔너리로 합치는 함수를 작성해 보세요. 하나가 실패했을 때 나머지 두 태스크의 `finally` 정리 코드가 실행되는지 로그로 확인하세요.
2. 서로 다른 예외(`ValueError`, `KeyError`, `RuntimeError`)를 동시에 발생시키는 3개의 태스크를 `TaskGroup`으로 실행하고, `except* ValueError`와 `except* (KeyError, RuntimeError)`로 나누어 처리해 보세요.
3. 5.4절의 동적 크롤러 예제를 수정하여 `asyncio.Semaphore(2)`로 동시에 방문하는 페이지 수를 최대 2개로 제한하고, URL 길이가 25자를 넘는 경우 `ValueError`가 발생하도록 만든 뒤 예외 처리 흐름을 관찰해 보세요.
4. `StopAll` 예외 종료 패턴을 응용해, 5개의 병렬 작업 중 가장 먼저 결과를 찾은 태스크가 결과를 공유 변수에 저장하고 나머지 4개 태스크를 즉시 취소하는 "선착순 검색기"를 구현해 보세요.

---

[◀ 이전: 4장. Task 생성과 스케줄링](ch04-Task생성과스케줄링.md) | [📖 목차](00-목차.md) | [다음: 6장. 취소, 타임아웃, 예외 처리 ▶](ch06-취소_타임아웃_예외처리.md)
