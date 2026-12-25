# 1장. Python 동시성 개요와 GIL

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. async/await와 코루틴 기초 ▶](ch02-async_await와코루틴기초.md)

---

## 1.1 왜 동시성과 병렬성을 구분해야 하는가

Python에서 성능 문제를 마주했을 때 많은 개발자가 가장 먼저 "멀티스레드로 돌리면 빨라지지 않을까?" 혹은 "`async`/`await`를 붙이면 무조건 빨라지겠지?"라고 생각합니다. 하지만 동시성(Concurrency)과 병렬성(Parallelism)은 해결하려는 문제가 다릅니다.

- **동시성(Concurrency)**: 여러 작업의 실행을 **구조적으로 겹쳐(interleaving)** 다루는 능력입니다. CPU 코어가 하나뿐이더라도, 작업 A가 네트워크 응답을 기다리는 동안 작업 B를 실행해 전체 대기 시간을 숨깁니다.
- **병렬성(Parallelism)**: 여러 작업을 **물리적으로 같은 순간에** 실행하는 것입니다. 반드시 둘 이상의 CPU 코어가 필요합니다.

커피숍으로 비유하면 이해가 쉽습니다. 바리스타 1명이 에스프레소를 내리면서 동시에 우유를 데우고 컵을 준비해 주문을 빠르게 소화하는 것이 **동시성**입니다. 바리스타가 4명으로 늘어나 4개의 주문을 실제로 동시에 만드는 것이 **병렬성**입니다.

| 구분 | 핵심 질문 | 대표 기법 | 효과적인 작업 유형 |
|---|---|---|---|
| **동시성** | 대기 시간을 어떻게 효율적으로 활용할까? | `asyncio`, `threading` | I/O-bound (HTTP API, DB, 소켓, 파일) |
| **병렬성** | CPU 코어를 어떻게 모두 활용할까? | `multiprocessing`, `ProcessPoolExecutor`, Python 3.13t(`free-threaded`) | CPU-bound (이미지 처리, 암호화, 대규모 연산) |

---

## 1.2 I/O-bound와 CPU-bound 작업

올바른 도구를 고르는 출발점은 **병목이 어디에 있는지** 파악하는 것입니다.

### I/O-bound 작업

대부분의 시간을 외부 자원(네트워크, 디스크, 데이터베이스, Redis, 외부 REST API)의 응답을 기다리는 데 쓰는 작업입니다. CPU 사용률은 낮지만 지연 시간(latency)이 길고 동시 요청 수가 늘어나면 대기 시간이 그대로 누적됩니다.

- 예: 외부 마이크로서비스 50곳에 HTTP 요청 보내기, PostgreSQL 쿼리 수행, WebSocket 채팅 브로드캐스트, 로그 파일 업로드

### CPU-bound 작업

대부분의 시간을 CPU 연산 자체에 쓰는 작업입니다. 외부 응답을 기다리지 않으므로 작업 하나를 끝내는 동안 코어 하나가 거의 100% 바쁘게 동작합니다.

- 예: 순수 Python 루프로 대량 데이터 집계, SHA-256 해시 반복 계산, JSON/정규식 파싱 폭주, 이미지 리사이징, 수치 시뮬레이션

### 혼합형(Hybrid) 작업

실무 서비스는 거의 항상 두 특성이 섞여 있습니다. 예를 들어, "외부 API에서 대용량 JSON을 내려받고(`I/O-bound`) → 압축을 풀고 검증·집계한 뒤(`CPU-bound`) → DB에 저장하는(`I/O-bound`)" 파이프라인이 대표적입니다.

![Python 동시성·병렬성 모델 선택 의사결정 흐름](images/python-concurrency-decision.svg)

---

## 1.3 CPython GIL(Global Interpreter Lock)의 정확한 이해

Python 동시성 논의에서 빼놓을 수 없는 주제가 **GIL(Global Interpreter Lock)**입니다. GIL은 표준 CPython 인터프리터가 **한 시점에 오직 하나의 스레드만 Python 바이트코드를 실행**하도록 제한하는 뮤텍스(mutex)입니다.

### GIL이 존재하는 이유

CPython은 메모리 관리를 위해 **참조 카운팅(reference counting)**을 사용합니다. 모든 Python 객체는 자신을 참조하는 횟수(`ob_refcnt`)를 갖고 있으며, 이 값이 0이 되면 즉시 메모리가 해제됩니다. 만약 여러 스레드가 동기화 없이 동시에 참조 카운트를 증가/감소시키면:

- 메모리 누수(카운트가 실제보다 크게 남음)
- 조기 해제 및 크래시(카운트가 0이 되어 사용 중인 객체가 해제됨)

가 발생합니다. 모든 객체마다 개별 락을 걸면 단일 스레드 성능이 급격히 떨어지고 데드락 위험이 커지기 때문에, CPython은 초기부터 **인터프리터 전체를 보호하는 하나의 전역 락(GIL)**을 채택했습니다.

### GIL은 언제 해제되는가?

GIL에 대한 가장 큰 오해는 "Python 스레드는 무조건 아무 효과가 없다"는 생각입니다. 실제로 GIL은 다음 상황에서 **해제**됩니다.

1. **블로킹 I/O 시스템 콜 수행 시**: 소켓 `recv()`/`send()`, 파일 읽기/쓰기, `time.sleep()` 등은 OS에 제어권을 넘기기 직전에 GIL을 해제합니다. 따라서 **I/O-bound 작업에서는 `threading`도 충분한 성능 향상을 보입니다.**
2. **일정 실행 시간(switch interval) 경과 시**: Python 3.2+ 기준 기본 `sys.getswitchinterval()`은 `0.005`초(5ms)입니다. 다른 스레드가 대기 중이면 바이트코드 실행 도중 주기적으로 GIL을 양보합니다.
3. **C/Rust 확장 라이브러리가 명시적으로 해제할 때**: NumPy, SciPy, PyTorch, Polars, `zlib`, `hashlib`(일부 대용량 연산) 등은 네이티브 코드 구간에서 `Py_BEGIN_ALLOW_THREADS` 매크로로 GIL을 해제합니다.

```python
import sys

print("Python 버전:", sys.version.split()[0])
print("스레드 전환 간격(초):", sys.getswitchinterval())
if hasattr(sys, "_is_gil_enabled"):
    print("GIL 활성화 여부:", sys._is_gil_enabled())
else:
    print("GIL 활성화 여부: True (Python 3.12 이하 표준 빌드)")
```

실행 예시(Python 3.13 표준 빌드):

```text
Python 버전: 3.13.1
스레드 전환 간격(초): 0.005
GIL 활성화 여부: True
```

> [!NOTE]
> Python 3.13에서는 **PEP 703** 기반의 실험적 **free-threaded 빌드(`python3.13t`)**가 도입되어 `sys._is_gil_enabled()`가 `False`인 상태로 진정한 멀티코어 스레드 병렬 처리를 수행할 수 있습니다. 자세한 동작과 주의사항은 **15장**에서 다룹니다.

---

## 1.4 Python의 주요 동시성·병렬성 모델 비교

Python 표준 라이브러리가 제공하는 네 가지 핵심 실행 모델과 특성을 비교해 보겠습니다.

| 모델 | 실행 주체 | 스케줄링 방식 | 메모리 공유 | GIL 영향 | 권장 동시 작업 수 | 주요 강점 |
|---|---|---|---|---|---|---|
| `asyncio` | 단일 스레드 코루틴 | **협력적**(Cooperative) | 공유 (명시적 `await` 지점에서만 전환) | 단일 스레드이므로 경합 없음 | 수천 ~ 수만 | 낮은 메모리, 높은 네트워크 확장성 |
| `threading` / `ThreadPoolExecutor` | OS 스레드 | **선점형**(Preemptive) | 공유 (`Lock` 필요) | I/O 대기 시 해제, Python CPU 연산은 제한 | 수십 ~ 수백 | 기존 동기 라이브러리 그대로 활용 |
| `multiprocessing` / `ProcessPoolExecutor` | OS 프로세스 | OS 스케줄러 | 격리 (IPC/`SharedMemory` 필요) | 프로세스별 독립 GIL (완전 우회) | CPU 코어 수 내외 | 진정한 멀티코어 CPU 병렬화 |
| Free-threaded `3.13t` / 서브인터프리터 | OS 스레드 / 독립 인터프리터 | OS 스케줄러 | 공유(3.13t) / 격리(서브인터프리터) | GIL 비활성 또는 인터프리터별 GIL | CPU 코어 수 내외 | IPC 없이 병렬화(성숙도·호환성 확인 필수) |

### 협력적 vs 선점형 스케줄링

- **협력적(Cooperative) — `asyncio`**: 현재 실행 중인 코루틴이 `await`를 만나 스스로 제어권을 양보할 때까지 다른 코루틴으로 절대 전환되지 않습니다. 덕분에 단순한 공유 변수 갱신(`counter += 1`)에서 `await`가 끼어 있지 않으면 원자적으로 동작하는 것처럼 보이지만, 반대로 누군가 블로킹 함수를 호출하면 **루프 전체가 멈추는 치명적 위험**이 있습니다.
- **선점형(Preemptive) — `threading`**: OS와 인터프리터가 임의의 시점에 스레드를 중단하고 다른 스레드로 전환합니다. 개발자가 신경 쓰지 않아도 한 스레드가 다른 스레드를 굶기지 않지만, **레이스 컨디션(race condition)**과 **데드락(deadlock)**을 막기 위해 `Lock` 등의 동기화가 필수입니다.

---

## 1.5 실습: I/O-bound vs CPU-bound 벤치마크 비교

직접 측정해 보는 것만큼 확실한 이해는 없습니다. 아래 스크립트는 같은 환경에서 I/O 대기 작업과 순수 CPU 연산 작업을 순차, 스레드 풀, `asyncio`, 프로세스 풀로 각각 실행하고 소요 시간을 비교합니다.

```python
from __future__ import annotations

import asyncio
import math
import time
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor


def blocking_io(task_id: int, delay: float = 0.15) -> int:
    """네트워크 I/O 대기를 모사하는 블로킹 함수."""
    time.sleep(delay)
    return task_id


async def async_io(task_id: int, delay: float = 0.15) -> int:
    """비동기 네트워크 I/O 대기를 모사하는 코루틴."""
    await asyncio.sleep(delay)
    return task_id


def cpu_heavy(n: int) -> int:
    """순수 Python CPU-bound 연산(소수 개수 집계)."""
    count = 0
    for num in range(2, n):
        is_prime = True
        limit = int(math.isqrt(num)) + 1
        for d in range(2, limit):
            if num % d == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count


async def run_asyncio_io(count: int) -> list[int]:
    return await asyncio.gather(*(async_io(i) for i in range(count)))


def main() -> None:
    # 1. I/O-bound 비교 (0.15초 대기 작업 20개)
    io_count = 20
    t0 = time.perf_counter()
    for i in range(io_count):
        blocking_io(i)
    print(f"[I/O] 순차 실행:              {time.perf_counter() - t0:.3f}s")

    t0 = time.perf_counter()
    with ThreadPoolExecutor(max_workers=io_count) as pool:
        list(pool.map(blocking_io, range(io_count)))
    print(f"[I/O] ThreadPoolExecutor(20): {time.perf_counter() - t0:.3f}s")

    t0 = time.perf_counter()
    asyncio.run(run_asyncio_io(io_count))
    print(f"[I/O] asyncio.gather(20):     {time.perf_counter() - t0:.3f}s")

    print("-" * 50)

    # 2. CPU-bound 비교 (소수 개수 계산 4개)
    workloads = [180_000, 180_000, 180_000, 180_000]
    t0 = time.perf_counter()
    [cpu_heavy(n) for n in workloads]
    print(f"[CPU] 순차 실행:              {time.perf_counter() - t0:.3f}s")

    t0 = time.perf_counter()
    with ThreadPoolExecutor(max_workers=4) as pool:
        list(pool.map(cpu_heavy, workloads))
    print(f"[CPU] ThreadPoolExecutor(4):  {time.perf_counter() - t0:.3f}s")

    t0 = time.perf_counter()
    with ProcessPoolExecutor(max_workers=4) as pool:
        list(pool.map(cpu_heavy, workloads))
    print(f"[CPU] ProcessPoolExecutor(4): {time.perf_counter() - t0:.3f}s")


if __name__ == "__main__":
    main()
```

대표적인 실행 결과(4코어 이상 머신 기준, 수치는 하드웨어에 따라 달라집니다):

```text
[I/O] 순차 실행:              3.008s
[I/O] ThreadPoolExecutor(20): 0.156s
[I/O] asyncio.gather(20):     0.152s
--------------------------------------------------
[CPU] 순차 실행:              1.284s
[CPU] ThreadPoolExecutor(4):  1.312s
[CPU] ProcessPoolExecutor(4): 0.421s
```

이 결과가 이 책 전체를 관통하는 핵심 원칙을 보여 줍니다.

1. **I/O-bound**: 순차 실행(3.0초) 대비 `ThreadPoolExecutor`와 `asyncio` 모두 약 20배 가까이 빨라집니다. 동시 작업 수가 20개가 아니라 2,000개, 20,000개가 되면 스레드 생성 비용과 메모리 때문에 `asyncio`가 압도적으로 유리해집니다.
2. **CPU-bound**: 표준 CPython에서 `ThreadPoolExecutor`는 GIL 경합과 컨텍스트 스위칭 오버헤드 때문에 오히려 순차 실행보다 미세하게 느려집니다. 반면 `ProcessPoolExecutor`는 프로세스 기동 비용을 포함해도 약 3배 이상 빨라집니다.

> [!IMPORTANT]
> Windows와 macOS에서는 `ProcessPoolExecutor`가 기본적으로 `spawn` 방식을 사용하므로, 진입점 코드를 반드시 `if __name__ == "__main__":` 블록으로 보호해야 합니다. 그렇지 않으면 자식 프로세스가 모듈을 다시 임포트하며 무한히 프로세스를 생성하는 오류가 발생합니다.

---

## 1.6 실무 의사결정 가이드와 흔한 함정

실무 프로젝트에서는 무조건 가장 복잡하거나 최신 기술을 쓰기보다 아래 순서대로 점진적으로 도입하는 것이 안전합니다.

1. **단일 스레드 알고리즘·쿼리 최적화**: N+1 쿼리, 불필요한 중첩 루프, 비효율적 직렬화를 먼저 제거합니다.
2. **I/O-bound 병목 확인 시**:
   - `httpx`, `aiohttp`, `asyncpg`, `redis.asyncio` 등 네이티브 비동기 라이브러리가 있고 동시 연결이 많다면 → **`asyncio`**
   - 동기 전용 SDK(`boto3` 등)나 소규모 동시성이라면 → **`ThreadPoolExecutor`** (또는 `asyncio` 내부에서 `asyncio.to_thread()`)
3. **CPU-bound 병목 확인 시**:
   - NumPy/Polars 등 GIL을 해제하는 벡터화 라이브러리가 가능한지 먼저 검토합니다.
   - 순수 Python 연산이 멀티코어를 필요로 하면 → **`ProcessPoolExecutor`**
   - 실험적 도입이 가능하고 모든 C 확장이 호환된다면 → **Python 3.13t(`free-threaded`)** 검토

### 흔한 함정

- **함정 1: "비동기면 CPU 연산도 빨라진다"** — `async def`만 붙인다고 병렬 실행되지 않습니다. `await` 없는 무거운 계산은 이벤트 루프를 통째로 막아 오히려 처리량(throughput)을 급감시킵니다.
- **함정 2: 과도한 멀티프로세싱** — 작업 하나가 0.1ms밖에 걸리지 않는 작은 계산에 `ProcessPoolExecutor`를 쓰면 프로세스 생성 및 `pickle` 직렬화 비용이 본 작업보다 훨씬 커집니다.
- **함정 3: 측정 없는 최적화** — 추측으로 `threading`/`asyncio`/`multiprocessing`을 섞으면 코드 복잡도만 올라갑니다. 항상 `time.perf_counter()`로 기준선(baseline)을 먼저 기록하세요.

---

## 요약

- **동시성**은 대기 시간을 겹쳐 처리량을 높이는 구조이고, **병렬성**은 여러 CPU 코어로 실제 동시 연산을 수행하는 것입니다.
- 표준 CPython의 **GIL**은 한 순간에 하나의 스레드만 Python 바이트코드를 실행하게 하지만, **블로킹 I/O 대기 시**와 **많은 C/Rust 확장 구간**에서는 해제됩니다.
- I/O-bound 대규모 동시 연결에는 `asyncio`, 동기 라이브러리 병렬화에는 `ThreadPoolExecutor`, 순수 Python CPU 병렬화에는 `ProcessPoolExecutor`(또는 Python 3.13t)를 선택합니다.
- 모든 동시성 최적화는 **병목 유형 파악 → 벤치마크 기준선 측정 → 최소 복잡도 모델 적용** 순으로 진행해야 합니다.

---

## 연습문제

1. 위 1.5절 벤치마크에서 `io_count`를 `20`, `200`, `1000`으로 늘려 실행하고, `ThreadPoolExecutor`와 `asyncio.gather`의 실행 시간 및 메모리 사용량 차이를 관찰해 보세요.
2. `cpu_heavy` 작업의 `n` 값을 `1_000`으로 줄였을 때 `ProcessPoolExecutor`가 순차 실행보다 느려지는 이유를 IPC와 직렬화 비용 관점에서 설명해 보세요.
3. 자신이 최근에 개발했거나 운영 중인 서비스의 엔드포인트/배치 작업 3가지를 골라, 각각 I/O-bound / CPU-bound / 혼합형으로 분류하고 적합한 Python 동시성 모델을 근거와 함께 적어 보세요.
4. `sys.getswitchinterval()` 값을 `0.001`과 `0.05`로 바꾸어 보고, `ThreadPoolExecutor` 환경의 I/O 및 CPU 작업 응답성에 어떤 변화가 있는지 실험해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. async/await와 코루틴 기초 ▶](ch02-async_await와코루틴기초.md)
