# 9장. Memory Order 심화

[◀ 이전: 8장. C++ 메모리 모델과 원자적 연산](ch08-Cpp메모리모델과원자적연산.md) | [📖 목차](00-목차.md) | [다음: 10장. 락프리 자료구조 입문 ▶](ch10-락프리자료구조입문.md)

---

8장에서 `std::atomic`을 사용할 때 별도 인자를 주지 않으면 기본값인 `std::memory_order_seq_cst`가 적용된다고 설명했다. 이 기본값은 가장 직관적이고 안전하지만, ARM64·RISC-V 같은 약한 메모리 모델 아키텍처에서는 매 읽기/쓰기마다 강한 메모리 펜스(barrier)를 생성하고, x86-64에서도 `seq_cst` 쓰기는 `MFENCE` 또는 `XCHG` 같은 무거운 명령어로 컴파일된다.

이 장에서는 C++가 제공하는 6가지 `std::memory_order`의 정확한 의미와 하드웨어 매핑, 그리고 실무에서 가장 자주 쓰이는 세 가지 패턴(`relaxed`, `acquire-release`, `seq_cst`)을 깊이 있게 다룬다.

---

## 9.1 `std::memory_order` 한눈에 보기

`<atomic>` 헤더의 `std::memory_order` 열거형에는 6개의 값이 정의되어 있다.

| 메모리 순서 | 적용 가능한 연산 | 핵심 보장 |
| --- | --- | --- |
| `memory_order_relaxed` | load, store, RMW | 원자성과 단일 객체의 수정 순서만 보장. 주변 메모리 재배치 허용 |
| `memory_order_consume` | load, RMW | 데이터 의존성이 있는 연산만 순서 보장 (실무에서는 사실상 **사용 지양**) |
| `memory_order_acquire` | load, RMW | 이 연산 **이후**의 읽기/쓰기가 이 연산 **앞으로** 재배치되지 않음 |
| `memory_order_release` | store, RMW | 이 연산 **이전**의 읽기/쓰기가 이 연산 **뒤로** 재배치되지 않음 |
| `memory_order_acq_rel` | RMW 전용 | 같은 연산에서 `acquire`와 `release` 효과를 동시에 수행 |
| `memory_order_seq_cst` | load, store, RMW | acquire/release 보장 + 모든 `seq_cst` 연산에 대해 **단일 전역 순서** 보장 |

> [!IMPORTANT]
> **허용되지 않는 조합**: `load()`에 `release`나 `acq_rel`을 넘기거나, `store()`에 `acquire`나 `acq_rel`을 넘기는 것은 잘못된 사용이다(C++20 이전에는 UB, 일부 컴파일러는 런타임 assert나 경고 발생). CAS의 `failure` 메모리 순서는 `success`보다 강할 수 없으며, `release`나 `acq_rel`을 지정할 수 없다.

---

## 9.2 `memory_order_relaxed`: 원자성만 필요한 경우

`memory_order_relaxed`는 스레드 간에 **다른 메모리의 가시성(`happens-before`)을 동기화할 필요가 없고**, 오직 그 변수 자체의 원자적 갱신과 단일 변수의 수정 순서만 필요할 때 사용한다.

### 대표 활용처

- 통계 카운터, 메트릭 수집, 프로파일링 틱
- 참조 카운트(`std::shared_ptr`)의 증가 연산 (`fetch_add(1, relaxed)`)
- 종료 플래그를 주기적으로 폴링하는 경우 (다른 비원자적 상태와 묶이지 않을 때)

```cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

int main() {
    std::atomic<std::uint64_t> total_requests{0};

    {
        std::vector<std::jthread> workers;
        for (int i = 0; i < 4; ++i) {
            workers.emplace_back([&total_requests] {
                for (int k = 0; k < 250'000; ++k) {
                    // 다른 메모리 접근과 순서를 맞출 필요가 없다.
                    total_requests.fetch_add(1, std::memory_order_relaxed);
                }
            });
        }
    } // join 완료가 메인 스레드와 happens-before를 형성한다.

    std::cout << "Total requests: "
              << total_requests.load(std::memory_order_relaxed) << '\n';
}
```

### 주의: `relaxed`가 만들어 내는 직관 밖의 결과

```cpp
// 초기값: x = 0, y = 0
// 스레드 A:
y.store(1, std::memory_order_relaxed);
x.store(1, std::memory_order_relaxed);

// 스레드 B:
int r1 = x.load(std::memory_order_relaxed);
int r2 = y.load(std::memory_order_relaxed);
```

스레드 A가 `y`를 먼저 쓰고 `x`를 썼더라도, 스레드 B에서 `r1 == 1 && r2 == 0`을 관측할 수 있다. `relaxed`는 서로 다른 변수 사이의 순서를 전혀 보장하지 않기 때문이다.

---

## 9.3 Acquire-Release 모델: 실무의 주력 무기

**Acquire-Release**는 "데이터를 쓰고 깃발을 올린 뒤(release), 다른 스레드가 깃발을 확인하고(acquire) 데이터를 읽는" **일대일(또는 생산자-소비자) 동기화**에 최적화된 모델이다.

```text
스레드 A (Producer)                      스레드 B (Consumer)
  payload = "ready";                       while (!flag.load(acquire)) {}
  flag.store(true, release);  ──pair──▶    std::cout << payload; // 안전!
     ▲ release 장벽: 위 코드가                 ▼ acquire 장벽: 아래 코드가
       아래로 내려오지 못함                      위로 올라가지 못함
```

`store(release)`와 `load(acquire)`는 반드시 **같은 원자적 변수**에 대해 실행되고, `load`가 `store`가 쓴 값을(또는 그 이후의 값을) 읽었을 때 `synchronizes-with` 관계가 성립한다.

### 릴리즈 시퀀스(Release Sequence)

여러 스레드가 중간에 RMW 연산(`fetch_add`, `exchange`, `compare_exchange`)을 끼워 넣어도 release-acquire 사슬이 끊어지지 않는 규칙이 **릴리즈 시퀀스(release sequence)**다. 덕분에 참조 카운팅(`std::shared_ptr`)이 안전하게 동작한다.

```cpp
#include <atomic>
#include <cassert>
#include <iostream>
#include <string>
#include <thread>

struct SharedData {
    std::string message;
    std::atomic<int> ref_count;

    explicit SharedData(std::string msg, int initial_refs)
        : message(std::move(msg)), ref_count(initial_refs) {}

    void add_ref() noexcept {
        // 증가는 이전 상태를 소비하지 않으므로 relaxed로 충분하다.
        ref_count.fetch_add(1, std::memory_order_relaxed);
    }

    void release() noexcept {
        // 마지막 참조를 놓는 스레드가 다른 모든 스레드의 쓰기를 관측해야 하므로 acq_rel!
        if (ref_count.fetch_sub(1, std::memory_order_acq_rel) == 1) {
            std::cout << "Deleting: " << message << '\n';
            delete this;
        }
    }
};

int main() {
    auto* data = new SharedData("Hello, C++20 Atomics!", 1);
    data->add_ref();

    std::jthread t1([data] { data->release(); });
    std::jthread t2([data] { data->release(); });
}
```

> [!TIP]
> 위 `release()`에서 `fetch_sub(1, std::memory_order_acq_rel)` 대신 `fetch_sub(1, std::memory_order_release)` 후 `== 1`일 때만 `std::atomic_thread_fence(std::memory_order_acquire)`를 호출하는 것이 `libc++`·`libstdc++`가 사용하는 최적화 기법이다. 마지막이 아닌 스레드에서 불필요한 acquire 비용을 피할 수 있다.

### `memory_order_acquire` / `release`의 전이성(Transitivity)

3개 이상의 스레드가 릴레이처럼 데이터를 넘길 때도 acquire-release는 추이적으로(transitively) 전파된다.

```cpp
#include <atomic>
#include <cassert>
#include <thread>

int data[2] = {0, 0};
std::atomic<int> sync{0};

void thread1() {
    data[0] = 10;
    data[1] = 20;
    sync.store(1, std::memory_order_release);
}

void thread2() {
    int expected = 1;
    // sync == 1을 읽으며 thread1의 release와 동기화하고,
    // sync = 2를 쓰며 thread3의 acquire에 데이터를 넘긴다.
    while (!sync.compare_exchange_strong(expected, 2,
                                         std::memory_order_acq_rel,
                                         std::memory_order_relaxed)) {
        expected = 1;
    }
}

void thread3() {
    while (sync.load(std::memory_order_acquire) < 2) {}
    assert(data[0] == 10 && data[1] == 20); // 항상 참!
}
```

---

## 9.4 `memory_order_seq_cst`가 꼭 필요한 순간

많은 개발자가 "`acquire-release`면 다 되는 것 아닌가?"라고 묻는다. 하지만 **두 개 이상의 서로 다른 원자적 변수에 대한 전역 관측 순서가 모든 스레드에서 일치해야 하는 알고리즘**에서는 `acquire-release`만으로 충분하지 않다.

대표 사례가 **Dekker 알고리즘** 또는 8장에서 본 **스토어 버퍼(Store-Load) 역전 패턴**이다.

```cpp
#include <atomic>
#include <iostream>
#include <thread>

// x와 y를 서로 다른 스레드가 쓰고, 상대방 변수를 읽는 패턴
std::atomic<bool> x{false};
std::atomic<bool> y{false};
std::atomic<int> z{0};

void write_x() { x.store(true, std::memory_order_seq_cst); }
void write_y() { y.store(true, std::memory_order_seq_cst); }

void read_x_then_y() {
    while (!x.load(std::memory_order_seq_cst)) {}
    if (y.load(std::memory_order_seq_cst)) {
        z.fetch_add(1, std::memory_order_relaxed);
    }
}

void read_y_then_x() {
    while (!y.load(std::memory_order_seq_cst)) {}
    if (x.load(std::memory_order_seq_cst)) {
        z.fetch_add(1, std::memory_order_relaxed);
    }
}
```

이 코드에서 `memory_order_seq_cst`를 사용하면 `write_x`와 `write_y` 중 어느 하나가 전역 순서에서 반드시 먼저 일어나므로 **종료 후 `z`는 절대로 0이 될 수 없다**. 반면 `x`와 `y`를 `release`/`acquire`로 바꾸면 `read_x_then_y`는 `x`가 먼저라고 보고, `read_y_then_x`는 `y`가 먼저라고 보아 **`z == 0`이 실제로 발생할 수 있다**.

---

## 9.5 하드웨어 아키텍처별 명령어 매핑

메모리 순서의 실제 비용은 타깃 CPU 아키텍처에 따라 크게 달라진다.

| 메모리 순서 | x86-64 (강한 모델) | ARM64 (약한 모델) |
| --- | --- | --- |
| `load(relaxed)` | `MOV` | `LDR` |
| `load(acquire)` | `MOV` (컴파일러 재배치만 차단) | `LDAR` |
| `load(seq_cst)` | `MOV` | `LDAR` |
| `store(relaxed)` | `MOV` | `STR` |
| `store(release)` | `MOV` (컴파일러 재배치만 차단) | `STLR` |
| `store(seq_cst)` | `XCHG` 또는 `MOV` + `MFENCE` | `STLR` (Store-Load 순서 보장 포함) |

> [!WARNING]
> **x86-64의 함정**: x86-64에서는 `load(acquire)`와 `store(release)`가 `relaxed`와 거의 같은 `MOV` 명령어로 컴파일된다. 그래서 x86-64 개발 PC에서 테스트하면 `relaxed` 버그가 수백만 번 실행해도 안 드러났다가, ARM64 서버(AWS Graviton)나 모바일 기기(Apple Silicon, Android)에 배포하는 순간 크래시로 터질 수 있다.

---

## 9.6 메모리 펜스(`std::atomic_thread_fence`)

특정 원자적 연산 하나가 아니라 **연산 묶음과 주변 메모리 사이**에 순서 장벽을 세우고 싶을 때 `std::atomic_thread_fence(order)`를 사용한다.

```cpp
#include <atomic>
#include <cassert>
#include <thread>

int payload = 0;
std::atomic<bool> ready{false};

void producer() {
    payload = 99;
    std::atomic_thread_fence(std::memory_order_release);
    ready.store(true, std::memory_order_relaxed);
}

void consumer() {
    while (!ready.load(std::memory_order_relaxed)) {}
    std::atomic_thread_fence(std::memory_order_acquire);
    assert(payload == 99);
}
```

펜스 기반 코드는 일반 원자적 연산의 `acquire`/`release`보다 추론이 까다롭기 때문에, 앞선 참조 카운트 최적화처럼 성능 이점이 명확한 곳에서만 제한적으로 사용하는 것이 좋다.

### `memory_order_consume`을 피해야 하는 이유

C++11에서 도입된 `memory_order_consume`은 데이터 의존성이 있는 포인터 역참조만 순서를 보장하려 했지만, 모든 주요 컴파일러(GCC, Clang, MSVC)가 구현의 복잡성 때문에 내부적으로 `memory_order_acquire`로 승격(promote)해 버린다. 실무에서는 `memory_order_consume`을 사용하지 말고 항상 `memory_order_acquire`를 사용한다.

---

## 요약

- **`relaxed`**: 단일 변수의 원자적 카운터·통계처럼 다른 메모리와 동기화할 필요가 없을 때만 사용한다.
- **`acquire-release`**: 데이터를 발행하고 소비하는 스레드 간 동기화의 표준 선택지다. `release` 이전의 쓰기가 `acquire` 이후의 읽기에 반드시 보인다.
- **`seq_cst`**: 두 개 이상의 원자적 변수에 대해 모든 스레드가 동의하는 단일 전역 순서가 필요할 때 사용한다.
- x86-64에서는 `relaxed` 버그가 숨기 쉬우므로, ARM64 환경과 17장에서 다룰 ThreadSanitizer 검증이 필수적이다.

---

## 연습문제

1. **전역 순서 실험**: 9.4절의 `write_x`/`write_y`/`read_x_then_y`/`read_y_then_x` 코드를 10만 번 반복 실행하는 테스트 하네스를 만들고, `seq_cst`일 때와 `release`/`acquire`일 때 `z == 0` 발생 횟수를 비교하라. (특히 ARM64 머신에서 테스트해 보라.)
2. **참조 카운트 최적화**: 9.3절 `SharedData::release()`를 `fetch_sub(1, release)` + `atomic_thread_fence(acquire)` 패턴으로 고쳐 쓰고, ThreadSanitizer(`-fsanitize=thread`)로 데이터 경쟁이 없음을 확인하라.
3. **Seqlock 원리 탐구**: 쓰기 스레드 1개와 읽기 스레드 여러 개가 있을 때, 짝수/홀수 시퀀스 번호(`std::atomic<uint64_t>`)와 `acquire`/`release` 메모리 순서로 읽는 동안 쓰기가 발생했는지 감지하는 간단한 버전 카운터를 구현하라.

---

[◀ 이전: 8장. C++ 메모리 모델과 원자적 연산](ch08-Cpp메모리모델과원자적연산.md) | [📖 목차](00-목차.md) | [다음: 10장. 락프리 자료구조 입문 ▶](ch10-락프리자료구조입문.md)
