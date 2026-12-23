# 부록. C++ 동시성 빠른 참조 및 트러블슈팅

[◀ 이전: 18장. 실전 고성능 병렬 작업 스케줄러 프로젝트](ch18-실전고성능병렬작업스케줄러프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 C++20/23 동시성 코드를 작성할 때 빠르게 찾아볼 수 있는 **표준 헤더 치트시트**, **`std::memory_order` 요약표**, **표준 버전별 도입 기능**, **트러블슈팅 가이드**, 그리고 **추천 학습 자료**를 모았다.

---

## A. 표준 동시성 헤더 치트시트

### 1. `<thread>` — 스레드 생성과 제어

| 항목 | 버전 | 핵심 역할 및 주의사항 |
|---|---|---|
| `std::thread` | C++11 | 소멸 전 `join()` 또는 `detach()` 필수 (미호출 시 `std::terminate`) |
| `std::jthread` | C++20 | RAII 자동 `join()` + 내장 `std::stop_source` 협력적 취소 지원 |
| `std::stop_token` / `std::stop_source` | C++20 | 스레드 안전한 취소 요청/확인 메커니즘 |
| `std::stop_callback` | C++20 | 취소 요청 시 즉시 실행될 콜백 등록 |
| `std::this_thread::yield()` | C++11 | 현재 스레드의 타임 슬라이스 양보 |
| `std::this_thread::sleep_for/until()` | C++11 | 지정된 시간/시각까지 대기 |
| `std::thread::hardware_concurrency()` | C++11 | 논리 코어 수 힌트 (0을 반환할 수 있으므로 `std::max(1u, ...)` 권장) |

### 2. `<mutex>` / `<shared_mutex>` — 상호 배제와 락 가드

| 항목 | 버전 | 핵심 역할 및 주의사항 |
|---|---|---|
| `std::mutex` | C++11 | 기본 비재귀적 상호 배제 뮤텍스 |
| `std::recursive_mutex` | C++11 | 동일 스레드 재획득 허용 (설계 악화 신호일 수 있음) |
| `std::timed_mutex` | C++11 | `try_lock_for()` / `try_lock_until()` 지원 |
| `std::shared_mutex` | C++17 | 읽기 다중(`shared_lock`) / 쓰기 단독(`unique_lock`) |
| `std::lock_guard<M>` | C++11 | 가장 가벼운 단일 뮤텍스 RAII 락 |
| `std::unique_lock<M>` | C++11 | 지연 락(`defer_lock`), 이동 가능, `condition_variable` 필수 |
| `std::scoped_lock<Ms...>` | C++17 | 여러 뮤텍스를 데드락 회피 알고리즘으로 동시 잠금 (가장 권장) |
| `std::once_flag` / `std::call_once` | C++11 | 스레드 안전한 1회 초기화 |

### 3. `<condition_variable>`, `<latch>`, `<barrier>`, `<semaphore>`

| 항목 | 버전 | 핵심 역할 및 주의사항 |
|---|---|---|
| `std::condition_variable` | C++11 | 반드시 **조건자(predicate) 오버로드**와 `unique_lock` 사용 (Spurious wakeup 방지) |
| `std::condition_variable_any` | C++11 | `std::stop_token` 연동 `wait(lock, st, pred)` 지원 |
| `std::latch` | C++20 | 1회성 카운트다운 게이트 (재사용 불가) |
| `std::barrier<Completion>` | C++20 | 재사용 가능한 단계별 동기화 배리어 |
| `std::counting_semaphore<Max>` | C++20 | 최대 N개의 동시 접근을 허용하는 경량 세마포어 |
| `std::binary_semaphore` | C++20 | `std::counting_semaphore<1>` 별칭 (이벤트 시그널용) |

### 4. `<atomic>` — 원자적 연산

| 항목 | 버전 | 핵심 역할 및 주의사항 |
|---|---|---|
| `std::atomic<T>` | C++11 | trivially copyable 타입의 데이터 경쟁 없는 연산 |
| `std::atomic_ref<T>` | C++20 | 기존 비원자 변수에 대해 일시적으로 원자적 연산 수행 |
| `std::atomic_flag` | C++11 | 항상 lock-free 보장. C++20부터 `test()`, `wait()`, `notify_*()` 지원 |
| `wait()` / `notify_one()` / `notify_all()` | C++20 | 원자 값 변경을 효율적으로 대기 (스핀 대기 대체) |
| `compare_exchange_weak` | C++11 | 루프 내부에서 사용 (ARM 등 LL/SC 아키텍처에서 더 효율적) |
| `compare_exchange_strong` | C++11 | 단일 시도 또는 가짜 실패를 허용하지 않을 때 사용 |

### 5. `<future>` — 비동기 결과 전달

| 항목 | 버전 | 핵심 역할 및 주의사항 |
|---|---|---|
| `std::async` | C++11 | `std::launch::async`를 명시하지 않으면 지연 실행(`deferred`)될 수 있음 |
| `std::packaged_task<Sig>` | C++11 | 콜러블을 감싸 결과/예외를 `std::future`로 전달 (스레드 풀 구현 핵심) |
| `std::promise<T>` | C++11 | 수동으로 값(`set_value`) 또는 예외(`set_exception`) 설정 |
| `std::future<T>` | C++11 | 단 1회 `get()` 가능 (이동 전용) |
| `std::shared_future<T>` | C++11 | 여러 스레드가 동일 결과를 복사해 대기/조회 가능 |

---

## B. `std::memory_order` 빠른 비교표

| 메모리 순서 | 의미 및 보장 | 주 사용처 | x86-64 비용 | ARM64 비용 |
|---|---|---|---|---|
| `memory_order_relaxed` | 해당 변수의 원자성과 수정 순서만 보장. 주변 읽기/쓰기 재정렬 제한 없음 | 단순 통계 카운터, 스레드 ID 발급 | 일반 `mov` / `lock xadd` | 일반 `ldr`/`str` / `ldadd` |
| `memory_order_acquire` | 이후의 모든 메모리 읽기/쓰기가 이 로드보다 앞으로 재배치되지 않음 (Load) | 락 획득, `release`로 발행된 데이터 읽기 | 일반 `mov` | `ldar` |
| `memory_order_release` | 이전의 모든 메모리 읽기/쓰기가 이 스토어보다 뒤로 재배치되지 않음 (Store) | 락 해제, 준비된 데이터를 다른 스레드에 공개 | 일반 `mov` | `stlr` |
| `memory_order_acq_rel` | `acquire` + `release` 동시 적용 (RMW 연산 전용) | `compare_exchange`, `fetch_add` 참조 카운팅 | `lock` 접두어 | `ldaxr`/`stlxr` 또는 LSE |
| `memory_order_seq_cst` | `acq_rel` + 모든 `seq_cst` 연산에 대한 **단일 전역 순서** 보장 | 기본값. 정확성이 최우선일 때 | Store에 `xchg`/`mfence` 필요 | `ldar`/`stlr` (강한 배리어) |
| `memory_order_consume` | 데이터 의존성 기반 (사실상 대부분 컴파일러가 `acquire`로 승격) | **실무에서 사용 지양** (`acquire` 사용 권장) | `acquire`와 동일 | `acquire`와 동일 |

> [!TIP]
> **기본 원칙**: 확신이 없으면 기본값인 `memory_order_seq_cst`를 그대로 써라. 프로파일링으로 병목이 확인된 경우에만 `acquire`/`release`로, 순수 통계 카운터처럼 순서 의존성이 전혀 없는 경우에만 `relaxed`로 완화한다.

---

## C. C++20/23 주요 동시성 기능 요약

| 표준 | 주요 기능 |
|---|---|
| **C++17** | `std::scoped_lock`, `std::shared_mutex`, 병렬 알고리즘 실행 정책(`std::execution::par`), `std::hardware_destructive_interference_size`, Over-aligned `new` |
| **C++20** | `std::jthread`, `std::stop_token`, `std::latch`, `std::barrier`, `std::counting_semaphore`, `std::atomic_ref`, `atomic::wait/notify`, 코루틴(`co_await`/`co_yield`/`co_return`), `std::osyncstream` |
| **C++23** | `std::move_only_function` (스레드 풀 태스크 래퍼 대체), `std::print` (출력 인터리빙 감소) |

---

## D. 자주 겪는 문제 트러블슈팅 가이드

| 증상 / 오류 | 흔한 원인 | 해결책 |
|---|---|---|
| 프로그램 종료 시 `terminate called without an active exception` | `std::thread`가 `join()`/`detach()` 없이 소멸됨 | `std::jthread`로 교체하거나 RAII 가드 사용 |
| `condition_variable::wait()`에서 깨어났는데 조건이 거짓 | Spurious wakeup 또는 다른 소비자가 먼저 처리 | 항상 `cv.wait(lock, [&]{ return cond; });` 조건자 버전 사용 |
| `std::cout` 출력 문장이 뒤섞임 | 여러 스레드가 동시에 `operator<<` 호출 | C++20 `std::osyncstream(std::cout)` 사용 또는 로깅 뮤텍스 보호 |
| 스레드 수를 늘릴수록 성능이 떨어짐 | False Sharing, 단일 뮤텍스 경합, 과도한 오버서브스크립션 | `alignas(64)` 격리, 스레드 로컬 집계, `perf c2c` 분석 |
| x86에서는 통과하는데 ARM64(Graviton/Apple Silicon)에서 깨짐 | `memory_order_relaxed` 오용 등 약한 메모리 모델 버그 | TSan 실행 + `acquire`/`release` 동기화 짝 점검 |
| `error: invalid use of incomplete type` / `std::mutex` 복사 오류 | 뮤텍스/원자 변수를 포함한 구조체를 `std::vector`에 복사/이동 | `std::unique_ptr` 또는 고정 크기 배열(`std::deque`/사전 할당) 사용 |
| GCC `-Winterference-size` 경고 | ABI 경계 헤더에서 `std::hardware_destructive_interference_size` 사용 | 공개 헤더는 고정 정렬(`alignas(64)`) 사용 또는 내부 구현으로 숨김 |
| TSan과 ASan 동시 링크 실패 | 두 새니타이저가 런타임 인터셉터를 공유하지 않음 | `CMakePresets.json`에서 `asan-ubsan`과 `tsan` 빌드를 분리 |

---

## E. 추천 참고 자료

1. **표준 및 레퍼런스**
   - cppreference — Concurrency support library: <https://en.cppreference.com/w/cpp/thread>
   - cppreference — Atomic operations library: <https://en.cppreference.com/w/cpp/atomic>
   - cppreference — Memory order: <https://en.cppreference.com/w/cpp/atomic/memory_order>
2. **도서**
   - Anthony Williams, *C++ Concurrency in Action* (2nd Edition)
   - Herb Sutter & Andrei Alexandrescu, *C++ Coding Standards* (동시성·예외 안전성)
   - Fedor Pikus, *The Art of Writing Efficient Programs* (캐시 친화성, 락프리, 메모리 모델)
3. **도구 문서**
   - ThreadSanitizer (Clang): <https://clang.llvm.org/docs/ThreadSanitizer.html>
   - Linux `perf` & `perf c2c`: <https://perf.wiki.kernel.org/>
   - Valgrind Helgrind / DRD: <https://valgrind.org/docs/manual/hg-manual.html>

---

[◀ 이전: 18장. 실전 고성능 병렬 작업 스케줄러 프로젝트](ch18-실전고성능병렬작업스케줄러프로젝트.md) | [📖 목차](00-목차.md)
