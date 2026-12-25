# 14장. 멀티프로세싱과 ProcessPoolExecutor

[◀ 이전: 13장. 멀티스레딩과 ThreadPoolExecutor](ch13-멀티스레딩과ThreadPoolExecutor.md) | [📖 목차](00-목차.md) | [다음: 15장. Python 3.13 자유 스레드와 서브인터프리터 ▶](ch15-Python313자유스레드와서브인터프리터.md)

---

암호화, 영상·이미지 인코딩, 대용량 데이터 파싱, 수치 시뮬레이션처럼 순수 CPU를 오래 점유하는 작업은 기본 CPython(GIL 활성)에서 스레드를 아무리 늘려도 빨라지지 않는다. 이 장에서는 프로세스 단위로 독립된 인터프리터와 메모리 공간을 생성해 진정한 멀티 코어 병렬 처리를 달성하는 `multiprocessing`과 `ProcessPoolExecutor`의 동작 원리, 시작 방식(`spawn`/`fork`/`forkserver`), 직렬화(`pickle`) 제약, 그리고 대용량 데이터를 복사 없이 공유하는 `shared_memory` 기법을 다룬다.

---

## 14.1 프로세스 시작 방식: `spawn`, `fork`, `forkserver`

멀티프로세싱에서 OS와 Python 버전에 따라 동작이 크게 달라지는 핵심 개념이 **start method**다.

| 시작 방식 | 동작 원리 | 지원 OS | 장점 | 주의점 |
| --- | --- | --- | --- | --- |
| `spawn` | 새 Python 인터프리터를 처음부터 기동하고 대상 모듈을 다시 import | Windows, macOS, Linux | 가장 안전함, 스레드·락 상태 오염 없음 | 시작 오버헤드가 큼, `if __name__ == "__main__":` 필수 |
| `fork` | 부모 프로세스 주소 공간을 복제(Copy-on-Write) | Linux 등 POSIX | 기동이 빠르고 읽기 전용 메모리 공유 유리 | **멀티스레드 프로세스에서 사용 시 데드락 위험**, macOS에서는 비권장 |
| `forkserver` | 미리 띄운 깨끗한 서버 프로세스에서 `fork` | Linux 등 POSIX | `fork`의 속도와 `spawn`의 안전성 절충 | 일부 환경에서만 지원 |

> [!WARNING]
> Python 3.12+에서는 **멀티스레드가 이미 존재하는 프로세스에서 `fork()`를 호출하면 `DeprecationWarning`이 발생**하며, Python 3.14부터 Linux 기본값이 `fork`에서 `forkserver`로 변경된다. 특히 `asyncio` 앱, gRPC, OpenMP, `ThreadPoolExecutor`와 함께 쓸 때는 `spawn` 또는 `forkserver`를 명시적으로 선택해야 한다.

```python
import multiprocessing as mp


def main() -> None:
    ctx = mp.get_context("spawn")  # 플랫폼 간 일관된 안전한 동작 보장
    print(f"현재 프로세스 시작 방식: {ctx.get_start_method()}")


if __name__ == "__main__":
    main()
```

### `if __name__ == "__main__":` 가드가 필수인 이유

`spawn` 방식은 자식 프로세스를 띄울 때 현재 스크립트 파일을 다시 import한다. 최상위 레벨에 `ProcessPoolExecutor` 생성 코드가 가드 없이 놓여 있으면 **자식 프로세스가 또 자식을 무한 생성**하는 `RuntimeError`가 발생한다.

---

## 14.2 `ProcessPoolExecutor` 실전 패턴

대부분의 병렬 CPU 연산에는 저수준 `mp.Process`보다 `concurrent.futures.ProcessPoolExecutor`가 훨씬 깔끔하고 안전하다.

```python
import math
import os
import time
from concurrent.futures import ProcessPoolExecutor


def count_primes_in_range(bounds: tuple[int, int]) -> int:
    """지정된 구간 [start, end)의 소수 개수를 계산한다."""
    start, end = bounds
    count = 0
    for n in range(max(2, start), end):
        is_prime = True
        limit = math.isqrt(n)
        for d in range(2, limit + 1):
            if n % d == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count


def main() -> None:
    upper = 250_000
    workers = min(4, os.cpu_count() or 1)
    chunk_size = upper // workers
    ranges = [
        (i * chunk_size, upper if i == workers - 1 else (i + 1) * chunk_size)
        for i in range(workers)
    ]

    t0 = time.perf_counter()
    serial = count_primes_in_range((2, upper))
    t_serial = time.perf_counter() - t0

    t0 = time.perf_counter()
    with ProcessPoolExecutor(max_workers=workers) as pool:
        parallel = sum(pool.map(count_primes_in_range, ranges))
    t_parallel = time.perf_counter() - t0

    print(f"단일 프로세스: {serial}개 ({t_serial:.2f}s)")
    print(f"{workers}개 프로세스: {parallel}개 ({t_parallel:.2f}s)")
    print(f"속도 향상: {t_serial / t_parallel:.2f}x")


if __name__ == "__main__":
    main()
```

### `chunksize`로 IPC 오버헤드 줄이기

작업을 수만 개의 아주 작은 조각으로 나누어 `pool.map()`에 넘기면, 실제 계산 시간보다 **인자 직렬화(pickle)와 파이프 통신 시간**이 더 커질 수 있다. 이때 `chunksize`를 지정해 여러 항목을 묶어 한 번에 보내면 처리량이 크게 향상된다.

```python
with ProcessPoolExecutor(max_workers=4) as pool:
    # 10,000개 항목을 500개씩 묶어 워커에 전달 -> IPC 횟수 20회로 감소
    results = list(pool.map(compute_item, items, chunksize=500))
```

### `initializer`로 워커당 1회만 무거운 리소스 로드

모델 가중치, 정규식 묶음, 거대한 읽기 전용 딕셔너리처럼 매 호출마다 `pickle`로 넘기기 아까운 리소스는 `initializer`를 이용해 각 워커 프로세스 시작 시 **딱 한 번만** 로드한다.

```python
from concurrent.futures import ProcessPoolExecutor

_worker_table: dict[str, int] = {}


def init_worker(config_path: str) -> None:
    """각 워커 프로세스가 시작될 때 1회만 실행된다."""
    global _worker_table
    _worker_table = {"alpha": 10, "beta": 20, "source": len(config_path)}


def process_key(key: str) -> int:
    return _worker_table.get(key, 0)


def main() -> None:
    with ProcessPoolExecutor(
        max_workers=2,
        initializer=init_worker,
        initargs=("rules.json",),
    ) as pool:
        print(list(pool.map(process_key, ["alpha", "beta", "gamma"])))


if __name__ == "__main__":
    main()
```

---

## 14.3 직렬화(`pickle`) 제약과 해결법

`ProcessPoolExecutor`와 `mp.Queue`를 통해 오가는 **함수, 인자, 반환값은 모두 `pickle`로 직렬화 가능**해야 한다. 실무에서 자주 만나는 실패 사례는 다음과 같다.

| 직렬화 불가 대상 | 원인 | 해결 방법 |
| --- | --- | --- |
| `lambda` 함수 | 모듈 전역 이름으로 참조 불가 | 최상위 `def` 함수로 정의 |
| 중첩 함수(closure) | 지역 스코프 캡처 | 최상위 함수 + 명시적 인자 또는 `functools.partial` |
| 열린 파일/소켓/DB 연결 | OS 핸들 소유 | 워커의 `initializer`에서 각자 새로 오픈 |
| `threading.Lock` 등 락 객체 | 프로세스 메모리 종속 | `mp.Manager().Lock()` 또는 큐 기반 메시지 전달 |

```python
from concurrent.futures import ProcessPoolExecutor
from functools import partial


def scale(factor: int, x: int) -> int:
    return factor * x


def main() -> None:
    with ProcessPoolExecutor(max_workers=2) as pool:
        # ❌ list(pool.map(lambda x: x * 3, [1, 2, 3]))  -> PicklingError
        # ✅ 최상위 함수 + partial은 pickle 가능
        print(list(pool.map(partial(scale, 3), [1, 2, 3])))


if __name__ == "__main__":
    main()
```

---

## 14.4 프로세스 간 통신(IPC)과 공유 메모리(`shared_memory`)

프로세스들은 메모리를 공유하지 않으므로 데이터를 주고받으려면 별도 메커니즘이 필요하다.

| 방법 | 적합한 데이터 크기 | 복사 비용 | 비고 |
| --- | --- | --- | --- |
| `mp.Queue` / `mp.Pipe` | 소~중형 메시지 | 직렬화 + 파이프 복사 | 가장 단순하고 안전한 생산자-소비자 구조 |
| `mp.Manager` | 소형 공유 dict/list | 프록시 프로세스 IPC | 편리하지만 매우 느림(핫 루프 금지) |
| `mp.Value` / `mp.Array` | 단일 숫자, C 배열 | 없음 (공유 메모리) | `get_lock()`으로 동기화 |
| `shared_memory.SharedMemory` | 대용량 바이너리/배열 | **없음 (Zero-copy)** | 수십 MB~GB 배열 병렬 처리에 최적 |

### `multiprocessing.shared_memory`로 복사 없는 대용량 배열 처리

Python 3.8+의 `shared_memory`를 사용하면 수백 MB 배열을 `pickle`로 복사하지 않고 모든 워커 프로세스가 같은 물리 메모리 블록을 읽고 쓸 수 있다.

```python
from concurrent.futures import ProcessPoolExecutor
from multiprocessing import shared_memory
import array


def double_slice(shm_name: str, total_len: int, start: int, end: int) -> int:
    """공유 메모리의 지정 구간 [start, end) 값을 2배로 갱신한다."""
    existing = shared_memory.SharedMemory(name=shm_name)
    try:
        # memoryview로 zero-copy 접근 ('q' = 64비트 부호 있는 정수)
        view = existing.buf.cast("q")
        for i in range(start, end):
            view[i] *= 2
        return end - start
    finally:
        # 워커는 close()만 호출 (unlink는 생성한 부모 프로세스 책임!)
        existing.close()


def main() -> None:
    data = array.array("q", range(1, 1001))
    raw_bytes = data.tobytes()

    shm = shared_memory.SharedMemory(create=True, size=len(raw_bytes))
    try:
        shm.buf[: len(raw_bytes)] = raw_bytes
        mid = len(data) // 2

        with ProcessPoolExecutor(max_workers=2) as pool:
            f1 = pool.submit(double_slice, shm.name, len(data), 0, mid)
            f2 = pool.submit(double_slice, shm.name, len(data), mid, len(data))
            processed = f1.result() + f2.result()

        result = array.array("q")
        result.frombytes(shm.buf[: len(raw_bytes)])
        print(f"처리 항목 수: {processed}, 앞 5개: {result[:5].tolist()}, 끝 3개: {result[-3:].tolist()}")
    finally:
        shm.close()
        shm.unlink()  # 반드시 해제해야 OS 공유 메모리 누수를 막는다


if __name__ == "__main__":
    main()
```

출력:

```text
처리 항목 수: 1000, 앞 5개: [2, 4, 6, 8, 10], 끝 3개: [1996, 1998, 2000]
```

> [!IMPORTANT]
> `SharedMemory`를 사용할 때는 **부모 프로세스만 `unlink()`를 호출**하고, 워커 프로세스는 `close()`만 호출해야 한다. 부모에서 `try ... finally: shm.close(); shm.unlink()`를 빼먹으면 프로세스가 비정상 종료된 뒤에도 OS의 `/dev/shm` 메모리가 해제되지 않고 남는다.

---

## 14.5 프로세스 풀의 숨은 비용과 장애 대응

- **워커 수 과다 설정 금지**: CPU 코어 수(`os.cpu_count()`)보다 훨씬 많은 프로세스를 띄우면 메모리 사용량만 폭증하고 OS 스케줄러 오버헤드로 느려진다.
- **워커 크래시(`BrokenProcessPool`)**: 워커 프로세스가 C 확장 세그폴트나 OOM 킬러(SIGKILL)로 죽으면 풀 전체가 `BrokenProcessPool` 상태가 된다. 대량 배치 작업에서는 메모리 상한을 관리하고, 필요시 `max_tasks_per_child`(Python 3.11+)를 지정해 일정 작업 수마다 워커를 주기적으로 교체하여 C 라이브러리 메모리 누수를 방지한다.

```python
with ProcessPoolExecutor(max_workers=4, max_tasks_per_child=100) as pool:
    # 워커 하나가 100개 작업을 처리하면 깔끔하게 종료되고 새 워커로 대체됨
    ...
```

- **컨테이너 환경의 CPU 개수 착각**: Docker/Kubernetes에서 `os.cpu_count()`는 **호스트 전체 코어 수**를 반환할 수 있다. Python 3.13+에서는 `os.process_cpu_count()`를 사용하면 cgroup/CPU 어피니티를 반영한 실제 사용 가능 코어 수를 얻기 쉽다.

---

## 요약

- `multiprocessing`은 프로세스별 독립 GIL과 메모리를 사용해 CPU 바운드 작업을 멀티 코어에서 진짜 병렬로 실행한다.
- 멀티스레드 환경이나 크로스 플랫폼 코드에서는 `spawn`(또는 Linux의 `forkserver`)을 사용하고, 항상 `if __name__ == "__main__":` 가드를 둔다.
- `ProcessPoolExecutor`에서는 `chunksize`로 IPC 오버헤드를 줄이고, `initializer`로 무거운 읽기 전용 리소스를 워커당 1회만 로드하며, `max_tasks_per_child`로 메모리 누수를 완화한다.
- `pickle` 불가 객체(`lambda`, 클로저, 락, 열린 파일)는 전달할 수 없으며, 대용량 배열은 `shared_memory.SharedMemory`로 복사 없이 공유한다.

## 연습문제

1. 1,000만 개의 정수 리스트를 제곱하는 작업을 `ProcessPoolExecutor.map()`에서 `chunksize=1`, `chunksize=1000`, `chunksize=10000`으로 각각 실행해 소요 시간 차이를 측정하고 원인을 설명하라.
2. `initializer`를 이용해 각 워커 프로세스가 시작될 때 자신의 PID를 출력하고 큰 정규식 패턴을 한 번만 컴파일하도록 구성한 뒤, 여러 텍스트를 병렬 검사하는 스크립트를 작성하라.
3. `shared_memory.SharedMemory`를 사용해 100×100 정수 행렬(1차원 배열로 평탄화)의 각 원소에 10을 더하는 작업을 4개 워커 프로세스로 분할 처리하고, `finally`에서 `close()`와 `unlink()`가 확실히 호출되도록 구현하라.
4. `spawn` 방식으로 `ProcessPoolExecutor`를 사용하는 코드에서 일부러 `lambda`를 넘겼을 때 발생하는 오류를 확인하고, `functools.partial`과 최상위 함수로 수정하라.

---

[◀ 이전: 13장. 멀티스레딩과 ThreadPoolExecutor](ch13-멀티스레딩과ThreadPoolExecutor.md) | [📖 목차](00-목차.md) | [다음: 15장. Python 3.13 자유 스레드와 서브인터프리터 ▶](ch15-Python313자유스레드와서브인터프리터.md)
