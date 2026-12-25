# 15장. Python 3.13 자유 스레드와 서브인터프리터

[◀ 이전: 14장. 멀티프로세싱과 ProcessPoolExecutor](ch14-멀티프로세싱과ProcessPoolExecutor.md) | [📖 목차](00-목차.md) | [다음: 16장. TCP와 WebSocket 비동기 서버 실전 ▶](ch16-TCP_WebSocket비동기서버실전.md)

---

수십 년 동안 Python 동시성 모델의 가장 큰 벽은 **GIL(Global Interpreter Lock)**이었다. 하지만 Python 3.13(2024년 10월 릴리스)은 Python 역사상 가장 큰 동시성 전환점을 열었다. 바로 **PEP 703 기반의 자유 스레드(Free-Threaded) 빌드(`python3.13t`)**의 실험적 도입과, **PEP 684의 인터프리터별 GIL(Per-Interpreter GIL)**을 갖춘 서브인터프리터(subinterpreters)의 기반 마련이다. 이 장에서는 두 기술의 내부 원리, 실행·검증 방법, 기존 코드와의 호환성, 그리고 실무에서의 선택 기준을 정리한다.

---

## 15.1 왜 두 가지 해법이 동시에 등장했는가?

GIL을 우회해 멀티 코어 CPU 병렬화를 달성하려는 시도는 크게 두 방향으로 진화해 왔다.

```mermaid
flowchart TB
    Root["Python CPU 멀티 코어 병렬화 전략"]
    Root --> MP["멀티프로세싱<br/>(프로세스별 메모리 격리, 높은 IPC 비용)"]
    Root --> FT["자유 스레드 (PEP 703)<br/>(단일 프로세스 메모리 공유, GIL 제거)"]
    Root --> SI["서브인터프리터 (PEP 684)<br/>(단일 프로세스, 인터프리터별 독립 GIL)"]
```

| 비교 항목 | 멀티프로세싱 (`ProcessPoolExecutor`) | 자유 스레드 (`python3.13t`, PEP 703) | 서브인터프리터 (PEP 684) |
| --- | --- | --- | --- |
| 메모리 공간 | 프로세스별 완전 분리 | **완전 공유** (스레드와 동일) | 기본 격리 (채널/공유 객체로 통신) |
| GIL | 프로세스별 독립 GIL | **없음** (비활성 가능) | **인터프리터별 독립 GIL** |
| 시작/메모리 비용 | 높음 | 매우 낮음 | 낮음~중간 |
| 데이터 공유 비용 | 높음 (`pickle` / `shared_memory`) | 없음 (직접 참조, 락 필요) | 낮음~중간 (명시적 전달) |
| 스레드 안전성 부담 | 낮음 | **높음** (경합 조건 주의) | 낮음 (격리된 실행 모델) |
| Python 3.13 상태 | 프로덕션 표준 | 실험적(opt-in 빌드) | 내부 C API/실험적 모듈(`_xxsubinterpreters`) |

- **자유 스레드(PEP 703)**: 스레드 모델을 그대로 쓰면서 메모리 복사 없이 진정한 CPU 병렬화를 얻고 싶을 때 유리하다. 특히 AI/ML, 수치 연산, 데이터 프레임 처리 생태계가 크게 기대한다.
- **서브인터프리터(PEP 684)**: 멀티프로세싱처럼 안전한 격리를 유지하면서도 프로세스 기동·메모리 비용을 줄이고 싶을 때 유리하다.

---

## 15.2 PEP 703: 자유 스레드 Python (`python3.13t`)

### 내부 핵심 변경 사항

단순히 `PyEval_AcquireLock()` 한 줄을 지우는 것만으로 GIL이 사라지지 않는다. 자유 스레드 CPython은 데이터 손상과 심각한 캐시 경합을 막기 위해 다음과 같은 아키텍처 변경을 도입했다.

1. **편향 참조 카운팅(Biased Reference Counting)**: 객체의 참조 카운트를 소유 스레드의 로컬 카운터와 다른 스레드의 공유 카운터로 분리한다. 대부분 객체는 한 스레드에서만 접근되므로 원자적 연산(atomic instruction) 비용을 크게 줄인다.
2. **불멸 객체(Immortal Objects, PEP 683)**: `None`, `True`, `False`, 작은 정수, 인터닝된 문자열 등은 참조 카운트를 아예 변경하지 않아 스레드 간 캐시 라인 바운싱을 제거한다.
3. **세밀한 락(Fine-Grained Locking)**: `list`, `dict`, `set` 등 핵심 내장 컨테이너는 내부에 객체별 경량 뮤텍스를 두고, 읽기 경로는 가능한 한 락 없이(lock-free) 처리한다.
4. **mimalloc 메모리 할당자**: CPython 기본 `pymalloc` 대신 멀티스레드 확장성이 검증된 `mimalloc`을 통합해 동시 할당/해제 병목을 해소한다.
5. **Stop-the-World GC**: 순환 참조 가비지 컬렉터가 동작할 때는 안전하게 모든 스레드를 잠시 멈춰 일관된 객체 그래프를 순회한다.

### GIL 활성 여부 확인 및 제어

자유 스레드 빌드는 보통 `python3.13t`(또는 Windows 인스톨러의 free-threaded 옵션)로 설치된다. 실행 중인 인터프리터에서 GIL 상태는 `sys._is_gil_enabled()`로 확인한다.

```bash
# 자유 스레드 빌드로 GIL 비활성 확인
python3.13t -c "import sys; print('GIL enabled:', sys._is_gil_enabled())"

# 필요 시 환경 변수나 플래그로 GIL 다시 켜기/끄기
PYTHON_GIL=1 python3.13t -c "import sys; print('GIL enabled:', sys._is_gil_enabled())"
python3.13t -X gil=0 app.py
```

예상 출력:

```text
GIL enabled: False
GIL enabled: True
```

> [!WARNING]
> **C 확장 모듈이 자동으로 GIL을 다시 켤 수 있다.** 어떤 C 확장이 자유 스레드 호환 선언(`Py_MOD_GIL_NOT_USED`)을 하지 않았다면, 해당 모듈을 `import`하는 순간 Python 3.13t는 안전을 위해 **GIL을 자동으로 재활성화**하고 경고를 출력한다. 이때 `PYTHON_GIL=0` 또는 `-X gil=0`을 강제로 지정하면 재활성화를 막고 호환성 문제를 즉시 테스트할 수 있다.

---

## 15.3 자유 스레드 빌드 CPU 병렬화 실전 테스트

다음 코드는 동일한 `ThreadPoolExecutor` 코드가 일반 `python3.13`과 자유 스레드 `python3.13t`에서 어떻게 다른 성능을 보이는지 비교할 수 있는 벤치마크다.

```python
import sys
import threading
import time
from concurrent.futures import ThreadPoolExecutor


def cpu_burn(n: int) -> int:
    total = 0
    for i in range(n):
        total += (i * i) % 97
    return total


def main() -> None:
    gil_fn = getattr(sys, "_is_gil_enabled", lambda: True)
    print(f"Python: {sys.version.split()[0]}, GIL enabled: {gil_fn()}")

    workers = 4
    iterations = 4_000_000

    # 단일 스레드 기준
    t0 = time.perf_counter()
    single = [cpu_burn(iterations) for _ in range(workers)]
    t_single = time.perf_counter() - t0

    # 멀티 스레드 실행
    t0 = time.perf_counter()
    with ThreadPoolExecutor(max_workers=workers) as pool:
        multi = list(pool.map(cpu_burn, [iterations] * workers))
    t_multi = time.perf_counter() - t0

    assert single == multi
    print(f"단일 스레드: {t_single:.2f}s")
    print(f"{workers} 스레드  : {t_multi:.2f}s (배속: {t_single / t_multi:.2f}x)")


if __name__ == "__main__":
    main()
```

전형적인 멀티 코어 환경에서의 실행 결과 추이(하드웨어에 따라 상이):

```text
# 일반 python3.13 (GIL 활성)
Python: 3.13.x, GIL enabled: True
단일 스레드: 1.45s
4 스레드  : 1.52s (배속: 0.95x)

# 자유 스레드 python3.13t (GIL 비활성)
Python: 3.13.x, GIL enabled: False
단일 스레드: 1.65s   # 단일 스레드 오버헤드 소폭 존재
4 스레드  : 0.46s (배속: 3.59x)
```

여기서 두 가지 현실적인 관찰을 할 수 있다.
- **단일 스레드 성능 트레이드오프**: Python 3.13t 초기 빌드에서는 편향 참조 카운팅과 추가 동기화 때문에 단일 스레드 작업이 일반 빌드보다 소폭 느릴 수 있다. (후속 3.14+에서 특수화 인터프리터 도입 등으로 격차가 지속 축소되고 있다.)
- **확실한 멀티 코어 확장성**: GIL이 꺼져 있으면 순수 Python 루프에서도 4스레드가 거의 3.5배 이상 빨라진다.

---

## 15.4 자유 스레드 환경에서의 스레드 안전성 재점검

그동안 GIL이 "우연히" 막아주던 버그가 자유 스레드 빌드에서는 실제로 드러난다.

```python
import threading

# ❌ 자유 스레드에서 안전하지 않은 패턴
results: list[int] = []
counter = 0


def unsafe_work() -> None:
    global counter
    for _ in range(100_000):
        counter += 1  # 읽기-더하기-쓰기 경합!
```

실무 마이그레이션 시 체크해야 할 항목:
- **공유 가변 상태**: 전역 변수, 클래스 변수, 모듈 수준 캐시(`dict`)에 동시 쓰기가 있다면 명시적 `threading.Lock`으로 감싼다.
- **복합 연산(Check-then-Act)**: `if key not in cache: cache[key] = build()`는 개별 `dict` 메서드가 스레드 안전해도 전체 흐름은 원자적이지 않으므로 락이 필요하다.
- **스트레스 테스트**: `ThreadPoolExecutor`로 동일 함수를 여러 번 병렬 실행해 간헐적 데이터 손상이나 `RuntimeError`가 없는지 CI에서 검증한다.

---

## 15.5 PEP 684: 서브인터프리터와 인터프리터별 GIL

**서브인터프리터(Subinterpreter)**는 하나의 OS 프로세스 안에 여러 개의 독립된 Python 실행 환경(`main` 모듈, 전역 네임스페이스, 임포트된 모듈 상태)을 공존시키는 기술이다. PEP 684를 통해 각 서브인터프리터가 **자신만의 독립 GIL**을 갖게 되면서, 멀티 코어 병렬화와 격리성을 동시에 노릴 수 있게 되었다.

Python 3.13에서는 표준 라이브러리에 안정화된 고수준 `interpreters` 모듈이 아직 최종 공개되지 않았으며(PEP 734를 통해 3.14에서 `concurrent.interpreters` 등으로 도입 예정), 3.13 시점에서는 내부/실험적 모듈(`_interpreters` / `_xxsubinterpreters`)이나 C API를 통해 동작을 확인할 수 있다.

```python
# Python 3.13에서 실험적 _interpreters 모듈 가용 여부 확인 예제
import sys


def check_subinterpreter_support() -> None:
    print(f"Python 버전: {sys.version}")
    try:
        import _interpreters as interpreters  # Python 3.13 내부 모듈

        interp_id = interpreters.create()
        print(f"서브인터프리터 생성 성공: id={interp_id}")
        interpreters.run_string(
            interp_id,
            "import os; print(f'  [subinterp] pid={os.getpid()}, 독립 전역 공간 실행!')",
        )
        interpreters.destroy(interp_id)
    except Exception as exc:
        print(f"실험적 서브인터프리터 모듈 사용 불가: {exc}")


if __name__ == "__main__":
    check_subinterpreter_support()
```

### 서브인터프리터와 자유 스레드의 보완 관계

두 기술은 경쟁 관계라기보다 **상호 보완적**이다.
- 플러그인 샌드박싱, 멀티테넌트 스크립트 실행, 전역 상태를 공유하면 안 되는 라이브러리 격리에는 **서브인터프리터**가 잘 맞는다.
- 거대한 메모리 구조체(예: AI 텐서, 그래프, 대용량 캐시)를 복사 없이 여러 스레드가 동시에 병렬 계산해야 할 때는 **자유 스레드(`python3.13t`)**가 잘 맞는다.

---

## 15.6 `asyncio`와 자유 스레드 Python의 만남

자유 스레드 빌드에서도 `asyncio` 이벤트 루프 하나는 여전히 단일 스레드에서 코루틴을 협력적으로 스케줄링한다. 따라서 **이벤트 루프와 태스크 간에는 기존의 깔끔한 동시성 안전성이 그대로 유지**된다.

진짜 시너지는 **`asyncio.to_thread()` / `ThreadPoolExecutor`와 결합할 때** 터진다. 이제 CPU 바운드 작업을 `ProcessPoolExecutor`로 직렬화(pickle)해 넘길 필요 없이, 같은 프로세스 안에서 `asyncio.to_thread()`만으로 멀티 코어를 태울 수 있게 된다.

```python
import asyncio
import time


def pure_python_cpu_task(n: int) -> int:
    total = 0
    for i in range(n):
        total += (i * 3) % 101
    return total


async def main() -> None:
    t0 = time.perf_counter()
    # python3.13t 환경에서는 ProcessPoolExecutor 없이도 멀티 코어 병렬 실행!
    results = await asyncio.gather(
        *(asyncio.to_thread(pure_python_cpu_task, 3_000_000) for _ in range(4))
    )
    print(f"결과 합계: {sum(results)}, 소요: {time.perf_counter() - t0:.2f}s")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 15.7 실무 도입 전략

1. **현재 프로덕션 서비스(기본)**: 안정성이 검증된 일반 CPython 3.12/3.13과 `asyncio`(I/O) + `ProcessPoolExecutor`(CPU) 조합을 유지한다.
2. **사전 검증(PoC)**: CI 파이프라인에 `python3.13t` 매트릭스를 추가해 사용 중인 C 확장 패키지들의 자유 스레드 호환성 경고(`GIL was re-enabled`)와 스레드 안전성 버그를 조기에 파악한다.
3. **자유 스레드 적합 대상**: 자체 C/Rust 확장 관리가 가능하거나 순수 Python CPU 연산이 많고, 프로세스 간 메모리 복사가 병목인 데이터/ML 워크로드부터 점진적으로 테스트한다.

---

## 요약

- Python 3.13은 PEP 703 자유 스레드 빌드(`python3.13t`)와 PEP 684 인터프리터별 GIL이라는 두 가지 차세대 병렬화 기반을 도입했다.
- 자유 스레드는 편향 참조 카운팅, 불멸 객체, 세밀한 락, `mimalloc`으로 GIL 없이도 안전한 메모리 공유 멀티 코어 병렬화를 가능하게 한다.
- `sys._is_gil_enabled()`로 GIL 상태를 확인하고, 미지원 C 확장 때문에 GIL이 재활성화되는지 반드시 점검해야 한다.
- 서브인터프리터는 낮은 비용의 격리 실행 환경을 제공하며, `asyncio` + 자유 스레드 스레드 풀 조합은 향후 `ProcessPoolExecutor`의 pickle 오버헤드를 크게 줄여 줄 것이다.

## 연습문제

1. 자신의 환경에 설치된 Python 버전에서 `sys._is_gil_enabled()` 존재 여부와 반환값을 확인하고, `python3.13t`가 있다면 `cpu_burn` 벤치마크를 일반 빌드와 비교해 보라.
2. 자유 스레드 빌드(또는 일반 빌드)에서 `dict`에 여러 스레드가 동시에 `if key not in d: d[key] = ...`를 수행할 때 발생할 수 있는 경합 조건을 재현하고, `threading.Lock`으로 해결하라.
3. 14장의 소수 개수 세기 문제를 `ProcessPoolExecutor` 대신 `ThreadPoolExecutor`로 바꿔 실행한 뒤, 일반 Python과 자유 스레드 Python에서의 확장성 차이를 비교 정리하라.
4. 팀에서 사용 중인 주요 서드파티 패키지(예: `numpy`, `pydantic`, `psycopg`, `cryptography`) 3개를 골라 Python 3.13 자유 스레드 빌드 지원 현황을 조사하고 표로 정리하라.

---

[◀ 이전: 14장. 멀티프로세싱과 ProcessPoolExecutor](ch14-멀티프로세싱과ProcessPoolExecutor.md) | [📖 목차](00-목차.md) | [다음: 16장. TCP와 WebSocket 비동기 서버 실전 ▶](ch16-TCP_WebSocket비동기서버실전.md)
