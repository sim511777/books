# 부록. Python 비동기·동시성 실무 치트시트와 트러블슈팅

[◀ 이전: 18장. 실전 비동기 API 수집기와 워커 파이프라인 프로젝트](ch18-실전비동기API수집기와워커파이프라인프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 Python 비동기·동시성 코드를 작성하고 디버깅할 때 바로 펼쳐볼 수 있는 빠른 참조표입니다. `asyncio` 핵심 API 요약, 동시성 모델 선택 기준, 자주 마주치는 에러와 해결법, 검증된 라이브러리 생태계를 한곳에 정리했습니다.

---

## A.1 asyncio 핵심 API 치트시트 (Python 3.12/3.13 기준)

### 이벤트 루프 실행

| API | 용도 | 비고 |
| :--- | :--- | :--- |
| `asyncio.run(coro, debug=False)` | 최상위 코루틴 실행 및 루프 생성·정리 | 스크립트 진입점 기본 선택 |
| `asyncio.Runner(loop_factory=...)` | 커스텀 루프(`uvloop` 등) 재사용 컨텍스트 매니저 | Python 3.11+ |
| `asyncio.get_running_loop()` | 현재 실행 중인 이벤트 루프 반환 | `get_event_loop()` 대신 항상 사용 |

### Task와 구조적 동시성

| API | 용도 | 비고 |
| :--- | :--- | :--- |
| `async with asyncio.TaskGroup() as tg:` | 구조적 동시성 그룹, 예외 시 나머지 자동 취소 | Python 3.11+, 예외는 `ExceptionGroup` |
| `tg.create_task(coro, name="...")` | `TaskGroup` 내부 태스크 생성 | 디버깅을 위해 `name=` 지정 권장 |
| `asyncio.gather(*aws, return_exceptions=False)` | 여러 awaitable 병렬 실행 후 결과 리스트 반환 | 부분 실패 수집이 필요할 때 `return_exceptions=True` |
| `asyncio.wait(tasks, return_when=...)` | 완료/대기 태스크 집합을 세밀하게 제어 | `FIRST_COMPLETED`, `FIRST_EXCEPTION`, `ALL_COMPLETED` |
| `asyncio.as_completed(aws)` | 먼저 끝난 작업부터 순회 | Python 3.13부터 `async for` 네이티브 지원 |

### 타임아웃과 취소

| API | 용도 | 비고 |
| :--- | :--- | :--- |
| `async with asyncio.timeout(sec):` | 블록 단위 상대 시간 타임아웃 | Python 3.11+, 만료 시 `TimeoutError` |
| `async with asyncio.timeout_at(when):` | `loop.time()` 기준 절대 시간 타임아웃 | 여러 단계에 공통 마감 시간 부여 |
| `await asyncio.wait_for(aw, timeout=sec)` | 단일 awaitable 타임아웃 | 취소 완료까지 대기 |
| `await asyncio.shield(aw)` | 외부 취소가 내부 작업으로 전파되는 것을 차단 | 참조를 별도 보관해야 GC 방지 |
| `task.cancel(msg="...")` | 태스크 취소 요청 | 다음 `await` 지점에서 `CancelledError` 발생 |

### 동기화 원시 객체와 큐

| API | 용도 | 주의사항 |
| :--- | :--- | :--- |
| `asyncio.Lock()` | 코루틴 간 상호 배제 | 단일 스레드용(스레드 간 공유 불가) |
| `asyncio.Semaphore(n)` / `BoundedSemaphore(n)` | 동시 실행 개수 상한 제한 | 외부 API·DB 커넥션 보호 필수 |
| `asyncio.Event()` | 여러 대기 코루틴에 신호 브로드캐스트 | 종료 신호(`stop_event`)로 매우 유용 |
| `asyncio.Condition()` | 상태 조건이 만족될 때까지 대기/통지 | 내부적으로 `Lock`과 결합 |
| `asyncio.Queue(maxsize=n)` | FIFO 비동기 생산자-소비자 큐 | 백프레셔를 위해 반드시 `maxsize > 0` 지정 |
| `asyncio.PriorityQueue` / `LifoQueue` | 우선순위 / LIFO 큐 | 항목은 비교 가능해야 함 |

### 블로킹 오프로딩과 네트워크

| API | 용도 | 비고 |
| :--- | :--- | :--- |
| `await asyncio.to_thread(fn, *args, **kwargs)` | 블로킹 I/O 함수를 기본 스레드 풀에서 실행 | Python 3.9+, 가장 간결한 오프로딩 |
| `await loop.run_in_executor(executor, fn, *args)` | 커스텀 스레드/프로세스 풀에서 실행 | CPU 바운드는 `ProcessPoolExecutor` 전달 |
| `await asyncio.start_server(cb, host, port)` | TCP 비동기 서버 생성 | `writer.write()` 후 `await writer.drain()` 필수 |
| `await asyncio.open_connection(host, port)` | TCP 비동기 클라이언트 연결 | 종료 시 `close()` + `await wait_closed()` |
| `await asyncio.create_subprocess_exec(...)` | 비동기 외부 프로세스 실행 | `communicate()`로 파이프 데드락 방지 |

---

## A.2 동시성 모델 비교표

| 비교 항목 | `asyncio` | `threading` | `multiprocessing` | Python 3.13 자유 스레드 (`3.13t`) | 서브 인터프리터 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **주요 적합 워크로드** | 대량 네트워크 I/O | 레거시 블로킹 I/O | 무거운 CPU 병렬 연산 | 멀티코어 CPU + 공유 메모리 | 강한 격리가 필요한 병렬 실행 |
| **GIL 영향** | 단일 스레드 (무관) | 있음 (CPU 병렬 불가) | 프로세스별 독립 GIL | 없음 (빌드 옵션) | 인터프리터별 독립 GIL (PEP 684) |
| **컨텍스트 전환 비용** | 매우 낮음 (유저 공간) | 보통 (OS 커널) | 높음 (IPC/프로세스) | 보통 (OS 커널 + 락) | 낮음~보통 |
| **수만 개 동시 작업** | 가능 (메모리 KB 단위) | 비현실적 (스택 MB 단위) | 불가능 | 비현실적 | 제한적 |
| **메모리 공유** | 쉬움 (단일 주소 공간) | 쉬움 (동기화 주의) | 어려움 (Pickling/SharedMemory) | 쉬움 (데이터 레이스 주의) | 채널/버퍼 기반 격리 |
| **주요 위험 요소** | 루프 블로킹, 취소 누수 | 레이스 컨디션, 데드락 | IPC 오버헤드, 시작 비용 | C 확장 호환성, 락 경합 | 아직 초기 생태계/라이브러리 |

### 빠른 선택 의사결정 가이드

1. **수백~수만 개의 HTTP/TCP/WebSocket/DB 요청** → `asyncio`
2. **비동기 드라이버가 없는 동기 I/O 라이브러리 몇 개 병렬 호출** → `asyncio.to_thread()` 또는 `ThreadPoolExecutor`
3. **이미지/영상 처리, 대규모 수치 연산, 파싱 등 CPU 바운드 작업** → `ProcessPoolExecutor` (또는 C 확장/NumPy/Rust 바인딩)
4. **실험적/최신 고성능 멀티코어 공유 메모리 서버 검증** → Python 3.13t(자유 스레드) + 스레드 안전성 검증 필수

---

## A.3 실무 트러블슈팅 가이드

| 증상 / 에러 메시지 | 흔한 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `RuntimeWarning: coroutine '...' was never awaited` | 코루틴 호출 시 `await` 또는 `create_task()` 누락 | `await`를 붙이거나 `PYTHONASYNCIODEBUG=1`로 생성 위치 추적 |
| `RuntimeError: This event loop is already running` | 이미 루프가 도는 환경(Jupyter, FastAPI 내부)에서 `asyncio.run()` 호출 | `await`를 직접 사용하거나 별도 스레드에서 루프 실행 |
| `RuntimeError: Event loop is closed` | 루프가 닫힌 뒤 GC나 `finally`가 비동기 클라이언트 정리 시도 | `async with`로 루프 수명 안에서 리소스 정리 완료 |
| `RuntimeError: Task got Future attached to a different loop` | 전역 객체(`Lock`, `Queue`, `AsyncClient`)를 모듈 임포트 시점이나 다른 루프에서 생성 | `async def main()` 내부나 해당 루프의 픽스처에서 생성 |
| `CancelledError` 이후 작업이 안 끝남 | `except Exception:`이 아닌 `except BaseException:`에서 `CancelledError`를 삼킴 | `CancelledError`는 정리 후 반드시 `raise` |
| 전체 API/서버 응답이 주기적으로 멈춤 | 코루틴 내부에 `time.sleep()`, 무거운 JSON/정규식, 동기 DB 호출 혼입 | `slow_callback_duration`으로 탐지 후 `to_thread()` 또는 비동기 드라이버로 교체 |
| `OSError: [Errno 24] Too many open files` | 파일 디스크립터 한계(`ulimit -n`) 도달 또는 세션/소켓 미정리 | `async with`로 클라이언트 재사용, OS `LimitNOFILE` 상향 |
| 메모리가 서서히 증가(OOM) | 무제한 큐(`maxsize=0`), 느린 소비자 버퍼 폭주, `create_task()` 무한 생성 | `Semaphore`·유계 큐(`maxsize > 0`)·`await writer.drain()` 적용 |
| `BrokenPipeError` / `ConnectionResetError` | 상대방이 응답 수신 전에 TCP 연결을 끊음 | 정상 네트워크 이벤트로 간주하고 해당 세션만 안전하게 정리 |
| `PicklingError` (`ProcessPoolExecutor`) | 람다, 로컬 함수, 열린 소켓/락을 자식 프로세스로 전달 | 최상위 함수로 분리하고 순수 데이터(ID, bytes, dict)만 전달 |

### 취소 안전 정리 템플릿

```python
async def safe_worker() -> None:
    resource = await acquire_resource()
    try:
        await do_work(resource)
    except asyncio.CancelledError:
        # 취소 시점의 최소 정리 작업(로그, 상태 롤백 등)
        await resource.abort()
        raise  # 반드시 재발생시켜 상위 TaskGroup/호출자에게 취소 완료를 알림
    finally:
        await resource.close()
```

---

## A.4 권장 라이브러리 생태계

| 분야 | 권장 라이브러리 | 특징 |
| :--- | :--- | :--- |
| **HTTP 클라이언트** | `httpx`, `aiohttp` | `httpx`는 HTTP/2·동기/비동기 대칭 API, `aiohttp`는 고성능·저오버헤드 |
| **웹/API 서버** | `FastAPI` + `uvicorn`, `Litestar`, `Starlette` | ASGI 표준 기반 비동기 웹 프레임워크 |
| **WebSocket** | `websockets` | 표준 준수, `asyncio` 네이티브 서버/클라이언트 및 자동 재연결 |
| **PostgreSQL** | `asyncpg`, `psycopg` (v3 async), `SQLAlchemy` 2.0 async | `asyncpg`는 최고 수준 성능, `psycopg3`는 동기/비동기 통합 |
| **SQLite / 파일** | `aiosqlite`, `aiofiles` | 내부 스레드 풀 래퍼를 통한 간편한 비동기 인터페이스 |
| **Redis / 캐시** | `redis.asyncio` (`redis-py` 5.x+) | 연결 풀, Pub/Sub, Streams 네이티브 지원 |
| **고성능 루프** | `uvloop` | Linux/macOS 환경 `libuv` 기반 드롭인 대체 루프 |
| **테스트 / 프로파일링** | `pytest-asyncio`, `py-spy`, `memray` | 비동기 테스트 자동화 및 무중단 샘플링 프로파일링 |

---

## A.5 참고 문서 및 추천 자료

- Python 공식 문서 — [`asyncio` Asynchronous I/O](https://docs.python.org/3/library/asyncio.html)
- Python 공식 문서 — [Developing with asyncio (디버그 모드)](https://docs.python.org/3/library/asyncio-dev.html)
- Python 공식 문서 — [`concurrent.futures`](https://docs.python.org/3/library/concurrent.futures.html)
- PEP 654 — Exception Groups and `except*`
- PEP 684 — A Per-Interpreter GIL
- PEP 703 — Making the Global Interpreter Lock Optional in CPython (Free-Threaded Python 3.13)
- `httpx` 공식 문서 — [https://www.python-httpx.org/](https://www.python-httpx.org/)
- `websockets` 공식 문서 — [https://websockets.readthedocs.io/](https://websockets.readthedocs.io/)
- `pytest-asyncio` 공식 문서 — [https://pytest-asyncio.readthedocs.io/](https://pytest-asyncio.readthedocs.io/)

---

[◀ 이전: 18장. 실전 비동기 API 수집기와 워커 파이프라인 프로젝트](ch18-실전비동기API수집기와워커파이프라인프로젝트.md) | [📖 목차](00-목차.md)
