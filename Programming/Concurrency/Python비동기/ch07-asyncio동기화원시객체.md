# 7장. asyncio 동기화 원시 객체

[◀ 이전: 6장. 취소, 타임아웃, 예외 처리](ch06-취소_타임아웃_예외처리.md) | [📖 목차](00-목차.md) | [다음: 8장. asyncio 큐와 생산자-소비자 패턴 ▶](ch08-asyncio큐와생산자소비자패턴.md)

---

`asyncio`는 단일 스레드 이벤트 루프 위에서 실행되므로, "락(Lock)이나 동기화 객체가 정말 필요한가?"라는 질문을 자주 받습니다. 답은 **그렇다**입니다. 스레드 간 선점(preemption)은 없지만, 코루틴이 **`await` 지점에서 실행을 양보할 때** 다른 코루틴이 공유 상태를 읽고 수정하여 **논리적 경쟁 상태(race condition)**가 쉽게 발생하기 때문입니다.

이 장에서는 `asyncio` 표준 라이브러리가 제공하는 5가지 동기화 원시 객체(`Lock`, `Event`, `Condition`, `Semaphore` / `BoundedSemaphore`, `Barrier`)의 동작 원리와 실무 활용 패턴, 그리고 데드락(deadlock) 예방법을 살펴봅니다.

---

## 7.1 단일 스레드 `asyncio`에서 경쟁 상태가 발생하는 이유

다음 예제는 단순한 잔액 출금 로직이지만, 조회와 갱신 사이에 `await`가 끼어 있어 동시 실행 시 잔액이 음수가 되는 버그를 일으킵니다.

```python
import asyncio


class BankAccount:
    def __init__(self, balance: int) -> None:
        self.balance = balance

    async def withdraw_unsafe(self, amount: int, who: str) -> bool:
        if self.balance >= amount:
            # I/O 대기 중 다른 코루틴이 끼어들어 동일한 잔액을 확인합니다!
            await asyncio.sleep(0.05)
            self.balance -= amount
            print(f"[{who}] {amount}원 출금 성공 → 잔액: {self.balance}원")
            return True
        print(f"[{who}] 잔액 부족")
        return False


async def main() -> None:
    account = BankAccount(100)
    await asyncio.gather(
        account.withdraw_unsafe(80, "A"),
        account.withdraw_unsafe(80, "B"),
    )


asyncio.run(main())
```

실행 결과:

```text
[A] 80원 출금 성공 → 잔액: 20원
[B] 80원 출금 성공 → 잔액: -60원
```

### 동기화 원시 객체 한눈에 보기

| 객체 | 핵심 역할 | 대표 사용 사례 |
| :--- | :--- | :--- |
| `asyncio.Lock` | 한 번에 하나의 코루틴만 임계 구역 진입 | 공유 상태(캐시/잔액/파일) 갱신 보호 |
| `asyncio.Event` | 불리언 플래그를 통해 여러 대기자에게 신호 브로드캐스트 | 초기화 완료 대기, 우아한 종료 신호 |
| `asyncio.Condition` | `Lock` + 대기/알림(`wait`/`notify`) 결합 | 특정 조건이 충족될 때까지 대기하는 상태 머신 |
| `asyncio.Semaphore` / `BoundedSemaphore` | 동시 진입 가능한 코루틴 수를 `N`개로 제한 | 외부 API 호출, DB 커넥션 동시성 제어 |
| `asyncio.Barrier` (Python 3.11+) | `N`개의 코루틴이 모두 도착할 때까지 상호 대기 | 분산 단계(phase) 동기화, 병렬 테스트 동시 출발 |

> **주의**: `asyncio`의 동기화 객체는 **스레드 안전(thread-safe)하지 않습니다**. 단일 이벤트 루프 내부의 코루틴 간 조율에만 사용해야 합니다. 스레드 간 동기화가 필요하면 `threading` 모듈의 원시 객체를 사용하십시오.

---

## 7.2 `asyncio.Lock`: 임계 구역 보호

`async with lock:`을 사용하면 예외나 취소가 발생하더라도 락이 반드시 해제됩니다.

```python
import asyncio


class SafeBankAccount:
    def __init__(self, balance: int) -> None:
        self.balance = balance
        self._lock = asyncio.Lock()

    async def withdraw(self, amount: int, who: str) -> bool:
        async with self._lock:
            if self.balance >= amount:
                await asyncio.sleep(0.05)
                self.balance -= amount
                print(f"[{who}] {amount}원 출금 성공 → 잔액: {self.balance}원")
                return True
            print(f"[{who}] 잔액 부족 (현재: {self.balance}원)")
            return False


async def main() -> None:
    account = SafeBankAccount(100)
    await asyncio.gather(
        account.withdraw(80, "A"),
        account.withdraw(80, "B"),
    )


asyncio.run(main())
```

실행 결과:

```text
[A] 80원 출금 성공 → 잔액: 20원
[B] 잔액 부족 (현재: 20원)
```

> **팁**: `await`를 포함하지 않는 단순한 딕셔너리 조회·대입은 단일 스레드 이벤트 루프에서 원자적으로 실행되므로 굳이 `Lock`을 걸 필요가 없습니다. **상태를 읽고-비교하고-쓰는 사이에 `await`가 존재할 때** `Lock`이 필수입니다.

---

## 7.3 `asyncio.Event`: 신호 전파와 초기화 동기화

`Event`는 내부 플래그(`set()` / `clear()` / `is_set()`)를 가지며, `await event.wait()`를 호출한 모든 코루틴이 `set()` 시점에 동시에 깨어납니다.

```python
import asyncio


async def load_config(ready: asyncio.Event, config: dict[str, str]) -> None:
    print("설정 로딩 중...")
    await asyncio.sleep(0.2)
    config["db_url"] = "postgresql://localhost/app"
    print("설정 로드 완료 → 대기자들에게 알림")
    ready.set()


async def worker(name: str, ready: asyncio.Event, config: dict[str, str]) -> None:
    print(f"[{name}] 설정 준비 대기...")
    await ready.wait()
    print(f"[{name}] DB 연결 시작: {config['db_url']}")


async def main() -> None:
    ready = asyncio.Event()
    config: dict[str, str] = {}

    async with asyncio.TaskGroup() as tg:
        tg.create_task(worker("api", ready, config))
        tg.create_task(worker("batch", ready, config))
        tg.create_task(load_config(ready, config))


asyncio.run(main())
```

실행 결과:

```text
[api] 설정 준비 대기...
[batch] 설정 준비 대기...
설정 로딩 중...
설정 로드 완료 → 대기자들에게 알림
[api] DB 연결 시작: postgresql://localhost/app
[batch] DB 연결 시작: postgresql://localhost/app
```

---

## 7.4 `asyncio.Condition`: 조건 기반 대기

`Condition`은 `Lock`과 대기 큐를 결합하여, "특정 조건 함수가 `True`가 될 때까지 대기"하는 `wait_for(predicate)` 메서드를 제공합니다.

```python
import asyncio
from collections import deque


class BoundedBuffer:
    def __init__(self, max_size: int) -> None:
        self._buf: deque[int] = deque()
        self._max_size = max_size
        self._cond = asyncio.Condition()

    async def put(self, item: int) -> None:
        async with self._cond:
            await self._cond.wait_for(lambda: len(self._buf) < self._max_size)
            self._buf.append(item)
            print(f"생산: {item} (현재 크기: {len(self._buf)})")
            self._cond.notify_all()

    async def get(self) -> int:
        async with self._cond:
            await self._cond.wait_for(lambda: len(self._buf) > 0)
            item = self._buf.popleft()
            print(f"소비: {item} (현재 크기: {len(self._buf)})")
            self._cond.notify_all()
            return item


async def main() -> None:
    buf = BoundedBuffer(max_size=2)

    async def producer() -> None:
        for i in range(1, 5):
            await buf.put(i)

    async def consumer() -> None:
        for _ in range(4):
            await asyncio.sleep(0.05)
            await buf.get()

    await asyncio.gather(producer(), consumer())


asyncio.run(main())
```

> 참고: 단순한 생산자-소비자 큐는 직접 `Condition`으로 구현하지 않고 8장에서 다룰 `asyncio.Queue`를 쓰는 것이 훨씬 간결하고 안전합니다. `Condition`은 여러 복합 상태 조건을 한 번에 조율할 때 빛을 발합니다.

---

## 7.5 `asyncio.Semaphore`와 `BoundedSemaphore`: 동시성 제한

외부 API에 1,000개의 요청을 한꺼번에 던지면 상대 서버의 Rate Limit(429)이나 자신의 파일 디스크립터 한계에 부딪힙니다. `Semaphore(N)`은 동시에 실행 가능한 코루틴 수를 `N`개로 제한하는 **비동기 백프레셔(backpressure)**의 가장 기본 도구입니다.

```python
import asyncio
import time


async def fetch_url(url: str, sem: asyncio.Semaphore) -> str:
    async with sem:
        print(f"  [시작] {url}")
        await asyncio.sleep(0.2)
        print(f"  [완료] {url}")
        return f"200 {url}"


async def main() -> None:
    start = time.perf_counter()
    urls = [f"https://api.example.com/item/{i}" for i in range(1, 7)]
    sem = asyncio.Semaphore(2)  # 동시에 최대 2개만 요청

    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch_url(u, sem)) for u in urls]

    elapsed = time.perf_counter() - start
    print(f"총 {len(tasks)}건 완료, 소요 시간: {elapsed:.2f}s")


asyncio.run(main())
```

실행 결과:

```text
  [시작] https://api.example.com/item/1
  [시작] https://api.example.com/item/2
  [완료] https://api.example.com/item/1
  [완료] https://api.example.com/item/2
  [시작] https://api.example.com/item/3
  [시작] https://api.example.com/item/4
  [완료] https://api.example.com/item/3
  [완료] https://api.example.com/item/4
  [시작] https://api.example.com/item/5
  [시작] https://api.example.com/item/6
  [완료] https://api.example.com/item/5
  [완료] https://api.example.com/item/6
총 6건 완료, 소요 시간: 0.60s
```

### `Semaphore` vs `BoundedSemaphore`

일반 `Semaphore`는 실수로 `release()`를 `acquire()`보다 많이 호출해도 내부 카운터가 초기값 이상으로 커집니다. 반면 `BoundedSemaphore`는 초기값을 초과해 `release()`하면 즉시 `ValueError`를 발생시켜 버그를 빠르게 드러냅니다. 물론 `async with` 문법을 사용하면 획득과 해제가 항상 짝을 이루므로 안전합니다.

---

## 7.6 `asyncio.Barrier` (Python 3.11+): 단계별 상호 대기

`Barrier(parties)`는 지정된 수(`parties`)의 코루틴이 모두 `await barrier.wait()` 지점에 도착할 때까지 기다렸다가 한꺼번에 통과시킵니다. 다중 단계(multi-phase) 시뮬레이션이나 병렬 부하 테스트의 "동시 출발선" 구현에 유용합니다.

```python
import asyncio


async def runner(name: str, prep_time: float, barrier: asyncio.Barrier) -> None:
    await asyncio.sleep(prep_time)
    print(f"[{name}] 준비 완료 (도착 대기 중)")
    index = await barrier.wait()
    print(f"[{name}] 동시 출발! (barrier index={index})")


async def main() -> None:
    barrier = asyncio.Barrier(3)
    async with asyncio.TaskGroup() as tg:
        tg.create_task(runner("A", 0.1, barrier))
        tg.create_task(runner("B", 0.3, barrier))
        tg.create_task(runner("C", 0.2, barrier))


asyncio.run(main())
```

실행 결과:

```text
[A] 준비 완료 (도착 대기 중)
[C] 준비 완료 (도착 대기 중)
[B] 준비 완료 (도착 대기 중)
[B] 동시 출발! (barrier index=2)
[A] 동시 출발! (barrier index=0)
[C] 동시 출발! (barrier index=1)
```

---

## 7.7 데드락(Deadlock)과 흔한 함정 예방하기

`asyncio`에서도 데드락은 언제든 발생할 수 있습니다.

1. **비재진입(Non-reentrant) `Lock`**: `asyncio.Lock`은 같은 코루틴이 이미 잡은 락을 다시 `acquire()`하면 영원히 대기합니다. 중첩 호출 구조라면 내부 헬퍼 함수는 락을 잡지 않는 `_helper_locked()`로 분리하십시오.
2. **락 획득 순서 불일치**: 태스크 1이 `A → B` 순서로, 태스크 2가 `B → A` 순서로 락을 잡으면 교착 상태에 빠집니다. 항상 전역적으로 동일한 순서로 락을 획득하십시오.
3. **락을 잡은 채 긴 I/O 수행**: `Lock` 안에서 불필요한 외부 네트워크 요청을 수행하면 전체 동시성이 급격히 떨어집니다. 임계 구역은 가능한 한 짧게 유지하고, 필요하면 `asyncio.timeout()`으로 락 대기 시간에도 상한을 둡니다.

```python
# 락 획득에 타임아웃을 걸어 데드락을 빠르게 탐지
async def safe_acquire(lock: asyncio.Lock, timeout: float = 1.0) -> None:
    async with asyncio.timeout(timeout):
        async with lock:
            # 짧은 임계 구역 작업
            await asyncio.sleep(0.01)
```

---

## 요약

- 단일 스레드 `asyncio`에서도 `await` 양보로 인해 read-modify-write 경쟁 상태가 발생하므로 동기화 원시 객체가 필요합니다.
- `Lock`은 임계 구역 보호, `Event`는 다수 대기자에게 신호 브로드캐스트, `Condition`은 복합 조건 대기, `Semaphore`는 동시성 상한 제어, `Barrier`는 단계별 상호 대기에 사용합니다.
- 모든 `asyncio` 동기화 객체는 **스레드 안전하지 않으며**, 항상 `async with`로 사용하여 예외·취소 시에도 안전하게 해제되도록 합니다.
- `asyncio.Lock`은 재진입이 불가능하므로 헬퍼 함수 분리, 고정된 락 순서, 짧은 임계 구역, 대기 타임아웃으로 데드락을 예방합니다.

## 연습문제

1. `Lock`을 사용하여 동일한 키에 대한 중복 캐시 미스를 한 번의 DB 조회로 합치는(singleflight 패턴) `AsyncCache.get_or_load(key, loader)` 메서드를 구현해 보세요.
2. `Event` 두 개(`start_event`, `stop_event`)를 조합해, 제어 태스크의 신호로 여러 워커가 동시에 작업을 시작하고 동시에 정리 후 종료하는 코디네이터를 작성해 보세요.
3. `BoundedSemaphore(3)`을 이용해 10개의 가상 API 요청을 처리할 때, 동시에 실행 중인 요청 수가 절대로 3을 초과하지 않음을 카운터 변수로 검증하는 테스트 스크립트를 작성해 보세요.
4. `asyncio.Barrier(4)`를 사용해 2단계(1단계: 데이터 다운로드 → 배리어 대기 → 2단계: 병합 및 저장)로 동작하는 병렬 파이프라인을 구현해 보세요.

---

[◀ 이전: 6장. 취소, 타임아웃, 예외 처리](ch06-취소_타임아웃_예외처리.md) | [📖 목차](00-목차.md) | [다음: 8장. asyncio 큐와 생산자-소비자 패턴 ▶](ch08-asyncio큐와생산자소비자패턴.md)
