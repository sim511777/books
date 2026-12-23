# 8장. C++ 메모리 모델과 원자적 연산

[◀ 이전: 7장. 비동기 작업: future, promise, async](ch07-비동기작업_future_promise_async.md) | [📖 목차](00-목차.md) | [다음: 9장. Memory Order 심화 ▶](ch09-MemoryOrder심화.md)

---

지금까지 살펴본 `std::mutex`, 조건 변수, 래치 등은 모두 **블로킹(blocking) 동기화**를 기반으로 동작한다. 하지만 수 나노초 단위의 지연 시간이 중요한 고빈도 트레이딩 엔진, 게임 엔진의 잡 시스템, 운영체제 커널, 고성능 로거에서는 뮤텍스의 컨텍스트 스위칭과 OS 커널 진입 비용조차 부담이 된다. 이 지점에서 등장하는 것이 **원자적 연산(`std::atomic`)**과 그 기반이 되는 **C++ 메모리 모델(memory model)**이다.

C++11에서 처음 도입되고 C++20에서 대폭 확장된 메모리 모델은 단순히 "어셈블리 명령어 하나"가 아니라, **멀티코어 CPU의 캐시 계층, 스토어 버퍼, 컴파일러 최적화 사이에서 스레드들이 메모리를 어떤 순서로 관측할 수 있는지 규정하는 공식 계약**이다. 이 장에서는 C++ 메모리 모델의 핵심 용어와 `std::atomic`의 모든 주요 기능을 실무 관점에서 정리한다.

---

## 8.1 왜 메모리 모델이 필요한가?

단일 스레드 프로그램에서는 "작성한 순서대로 실행된 것처럼 보인다(as-if rule)"는 규칙만으로 충분하다. 컴파일러가 명령어를 재배치하거나 값을 레지스터에 캐싱해도 관찰 가능한 결과는 변하지 않기 때문이다.

하지만 멀티스레드 환경에서는 두 가지 계층에서 직관이 깨진다.

1. **컴파일러 재배치(Compiler Reordering)**: 컴파일러는 단일 스레드 기준의 종속성만 보존하여 읽기/쓰기 순서를 바꾸거나 중복 읽기를 제거한다.
2. **하드웨어 재배치(Hardware Reordering)**: x86-64는 쓰기 후 읽기(Store-Load)를 스토어 버퍼(Store Buffer) 때문에 재배치할 수 있으며, ARM64·RISC-V 같은 약한 메모리 모델(weak memory model) 아키텍처는 거의 모든 방향의 읽기/쓰기 재배치를 허용한다.

```text
[ 스레드 A (CPU 코어 0) ]          [ 스레드 B (CPU 코어 1) ]
  x = 1;  // 스토어 버퍼에 기록      y = 1;  // 스토어 버퍼에 기록
  r1 = y; // 캐시에서 0을 읽음       r2 = x; // 캐시에서 0을 읽음
       \                                 /
        +---> [ L1/L2 캐시 & 일관성 프로토콜(MESI) ] <---
```

위 코드는 x86-64처럼 강한 하드웨어 메모리 모델에서도 `r1 == 0 && r2 == 0`이라는 결과를 실제로 만들어 낸다. C++ 메모리 모델은 이런 현상을 예측 가능한 규칙 아래 묶어 두고, 개발자가 필요한 만큼의 순서 보장만 명시적으로 요청할 수 있게 해 준다.

---

## 8.2 C++ 메모리 모델의 핵심 개념

### 메모리 위치(Memory Location)와 데이터 경쟁(Data Race)

C++ 표준에서 **메모리 위치(memory location)**는 다음 중 하나다.

- 스칼라 타입(정수, 부동소수점, 포인터, 열거형 등)의 객체
- 0이 아닌 비트 필드의 연속된 시퀀스

서로 다른 메모리 위치에 대한 동시 접근은 안전하다. 예를 들어 `struct Point { int x; int y; };`에서 스레드 A가 `p.x`를 쓰고 스레드 B가 `p.y`를 읽는 것은 데이터 경쟁이 아니다. 반면 비트 필드 `struct Flags { unsigned a : 1; unsigned b : 1; };`는 같은 메모리 위치를 공유하므로 동시 수정 시 **정의되지 않은 동작(Undefined Behavior, UB)**이 발생한다.

**데이터 경쟁(data race)**은 두 개의 서로 다른 스레드가 동일한 메모리 위치에 동시에 접근하며, 그중 적어도 하나가 쓰기이고, 적어도 하나가 비원자적(non-atomic)이며, 두 접근 사이에 **happens-before** 관계가 성립하지 않을 때 발생한다.

### Sequenced-before, Synchronizes-with, Happens-before

C++ 메모리 모델은 세 가지 핵심 관계로 메모리 가시성을 정의한다.

| 관계 | 범위 | 의미 |
| --- | --- | --- |
| **sequenced-before** | 단일 스레드 | 같은 스레드 내에서 연산 A의 평가가 연산 B보다 먼저 완료됨 |
| **synchronizes-with** | 스레드 간 | 스레드 A의 release 연산과 스레드 B의 acquire 연산이 같은 원자적 객체를 통해 짝을 이룸 |
| **happens-before** | 전체 | sequenced-before와 synchronizes-with의 추이적 결합. A happens-before B이면 A의 부수 효과가 B에서 반드시 관측 가능 |

```text
스레드 A: data = 42; ──(sequenced-before)──▶ ready.store(true, release);
                                                     │
                                            (synchronizes-with)
                                                     ▼
스레드 B: assert(data == 42); ◀─(sequenced-before)── ready.load(acquire) == true
```

`data` 자체는 일반(비원자적) 변수여도, `ready`를 매개로 `synchronizes-with` 관계가 형성되면 `data = 42`가 `assert(data == 42)`보다 **happens-before** 하므로 데이터 경쟁이 사라진다.

### 수정 순서(Modification Order)

모든 원자적 객체는 프로그램 실행 동안 자신이 거친 모든 쓰기 연산의 단일 전역 순서인 **수정 순서(modification order)**를 가진다. 모든 스레드는 특정 원자적 객체 하나에 대해 이 순서에 동의한다(단, 서로 다른 원자적 객체들 사이의 전역 순서는 `seq_cst`가 아니면 보장되지 않는다).

---

## 8.3 `std::atomic<T>` 기초와 타입 제약

`<atomic>` 헤더가 제공하는 `std::atomic<T>`는 연산이 중간 상태 없이 한 번에(atomically) 수행되도록 보장하는 템플릿 클래스다.

### 사용할 수 있는 타입 `T`

`std::atomic<T>`의 타입 `T`는 다음 조건을 모두 만족해야 한다.

- `std::is_trivially_copyable_v<T>`가 `true`
- `std::is_copy_constructible_v<T>` 및 `std::is_move_constructible_v<T>`가 `true`
- `std::is_copy_assignable_v<T>` 및 `std::is_move_assignable_v<T>`가 `true`

```cpp
#include <atomic>
#include <cstdint>
#include <iostream>
#include <type_traits>

struct alignas(8) PacketHeader {
    std::uint32_t seq;
    std::uint32_t length;
};

static_assert(std::is_trivially_copyable_v<PacketHeader>);

int main() {
    std::atomic<int> counter{0};
    std::atomic<PacketHeader> header{PacketHeader{1, 128}};

    std::cout << "int is_always_lock_free: "
              << std::atomic<int>::is_always_lock_free << '\n';
    std::cout << "PacketHeader is_always_lock_free: "
              << std::atomic<PacketHeader>::is_always_lock_free << '\n';
    std::cout << "PacketHeader is_lock_free(): "
              << header.is_lock_free() << '\n';

    counter.fetch_add(5);
    std::cout << "counter: " << counter.load() << '\n';
}
```

> [!NOTE]
> `std::atomic<T>`는 복사 생성자와 복사 대입 연산자가 삭제(deleted)되어 있다. 값을 읽거나 쓰려면 `load()` / `store()`를 사용해야 하며, `int x = a;`와 `a = 10;`은 각각 암시적인 `load()`와 `store()`로 동작한다. 실무에서는 비원자적 코드와 명확히 구분하기 위해 `load()`와 `store()`를 명시적으로 호출하는 것을 권장한다.

### 패딩 바이트 주의사항

사용자 정의 구조체 `T`에 컴파일러가 넣은 **패딩 바이트**가 있으면, `compare_exchange_weak/strong`은 값 비교가 아니라 **비트 단위(memcmp 유사) 비교**를 수행한다. 초기화되지 않은 패딩 바이트 때문에 논리적으로 같은 구조체라도 CAS가 계속 실패할 수 있다. 구조체를 `std::atomic`에 넣을 때는 패딩을 피하거나 `std::memset(&val, 0, sizeof(val))`로 0 초기화를 보장해야 한다.

### 락프리 여부 확인: `is_always_lock_free` vs `is_lock_free()`

크기가 CPU의 최대 원자적 명령어 폭(보통 64비트 또는 128비트)을 초과하는 `std::atomic<BigStruct>`는 컴파일되지만, 내부적으로 숨겨진 뮤텍스(stripe lock)를 사용해 동작한다.

- `std::atomic<T>::is_always_lock_free` (C++17): 컴파일 타임 `constexpr bool`. 해당 플랫폼에서 **항상** 락프리인지 알려 준다.
- `obj.is_lock_free()`: 런타임 확인. 특정 CPU 기능이나 정렬 상태에 따라 달라질 수 있는 경우 사용한다.

실시간 스레드나 시그널 핸들러에서 반드시 락프리여야 한다면 `static_assert(std::atomic<T>::is_always_lock_free);`로 컴파일 타임에 못 박아 두는 것이 안전하다.

---

## 8.4 핵심 원자적 연산과 CAS 루프

`std::atomic<T>`가 제공하는 연산은 크게 세 부류로 나뉜다.

| 분류 | 대표 메서드 | 설명 |
| --- | --- | --- |
| 읽기 / 쓰기 | `load()`, `store()` | 값을 원자적으로 읽거나 저장 |
| 읽기-수정-쓰기 (RMW) | `exchange()`, `fetch_add()`, `fetch_sub()`, `fetch_and()`, `fetch_or()`, `fetch_xor()` | 이전 값을 반환하면서 연산을 한 번에 수행 |
| 비교 후 교환 (CAS) | `compare_exchange_weak()`, `compare_exchange_strong()` | 현재 값이 `expected`와 같으면 `desired`로 교체, 다르면 `expected`를 현재 값으로 갱신 |

### `compare_exchange_weak` vs `compare_exchange_strong`

두 함수의 시그니처는 다음과 같다(기본 메모리 순서는 `seq_cst`).

```cpp
bool compare_exchange_weak(T& expected, T desired,
                           std::memory_order success,
                           std::memory_order failure) noexcept;

bool compare_exchange_strong(T& expected, T desired,
                             std::memory_order success,
                             std::memory_order failure) noexcept;
```

- **`compare_exchange_weak`**: ARM64·POWER 같은 LL/SC(Load-Linked / Store-Conditional) 아키텍처에서 `expected == current`여도 인터럽트나 캐시 라인 충돌로 **거짓 실패(spurious failure)**할 수 있다. 대신 **루프 안에서 사용할 때** 별도의 내부 재시도 루프가 없어 더 빠르다.
- **`compare_exchange_strong`**: 거짓 실패를 일으키지 않는다. **단발성(루프 없는) 검사**에 적합하다.

### 실전 예제: CAS로 구현하는 원자적 최댓값 갱신과 곱셈

`std::atomic<int>`에는 `fetch_max`나 `fetch_mul`이 표준으로 없다(단, C++26에서 `fetch_max`/`fetch_min` 추가 예정). 이런 연산은 CAS 루프로 직접 작성한다.

```cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

void atomic_update_max(std::atomic<int>& target, int candidate) noexcept {
    int current = target.load(std::memory_order_relaxed);
    while (current < candidate &&
           !target.compare_exchange_weak(current, candidate,
                                         std::memory_order_release,
                                         std::memory_order_relaxed)) {
        // 실패 시 current는 최신 target 값으로 자동 갱신된다.
    }
}

void atomic_multiply(std::atomic<int>& target, int factor) noexcept {
    int expected = target.load(std::memory_order_relaxed);
    while (!target.compare_exchange_weak(expected, expected * factor,
                                         std::memory_order_relaxed)) {
        // expected가 최신 값으로 갱신되므로 재시도한다.
    }
}

int main() {
    std::atomic<int> max_val{0};
    std::vector<std::jthread> workers;

    for (int i = 1; i <= 8; ++i) {
        workers.emplace_back([&max_val, i] {
            for (int k = 0; k < 1000; ++k) {
                atomic_update_max(max_val, i * 1000 + k);
            }
        });
    }
    workers.clear(); // 모든 jthread join

    std::cout << "Observed max: " << max_val.load() << '\n';

    std::atomic<int> product{1};
    for (int f : {2, 3, 5}) {
        atomic_multiply(product, f);
    }
    std::cout << "Product: " << product.load() << '\n';
}
```

**실행 결과 예시**:

```text
Observed max: 8999
Product: 30
```

---

## 8.5 `std::atomic_flag`와 C++20의 현대적 확장

### `std::atomic_flag`

`std::atomic_flag`는 C++ 표준에서 **모든 플랫폼에서 락프리가 보장되는 유일한 타입**이다. C++20부터는 `test()` 메서드와 `wait()` / `notify_one()` / `notify_all()`이 추가되었으며, 기본 생성자가 자동으로 `clear` 상태로 초기화된다.

```cpp
#include <atomic>
#include <iostream>
#include <thread>

class Spinlock {
public:
    void lock() noexcept {
        while (flag_.test_and_set(std::memory_order_acquire)) {
            // C++20: 쓰기 없이 캐시 친화적으로 대기(TTAS 패턴)
            while (flag_.test(std::memory_order_relaxed)) {
                flag_.wait(true, std::memory_order_relaxed);
            }
        }
    }

    void unlock() noexcept {
        flag_.clear(std::memory_order_release);
        flag_.notify_one();
    }

private:
    std::atomic_flag flag_{}; // C++20에서 false로 자동 초기화
};
```

> [!WARNING]
> 단순 스핀락은 경합이 길어지면 CPU 코어를 태우고 우선순위 역전(priority inversion)을 일으킬 수 있다. 일반 애플리케이션에서는 대부분 `std::mutex`가 더 낫고, 스핀락은 매우 짧은 임계 영역이나 프로파일링으로 병목이 입증된 곳에서만 사용한다.

### C++20 `std::atomic<T>::wait`, `notify_one`, `notify_all`

C++20 이전에는 원자적 변수의 값이 바뀔 때까지 효율적으로 대기하려면 `std::condition_variable` + `std::mutex`를 함께 써야 했다. 이제는 원자적 객체 자체에서 직접 대기하고 깨울 수 있다. 리눅스에서는 `futex`, Windows에서는 `WaitOnAddress`로 매핑되어 경합이 없을 때 커널 진입 없이 매우 빠르게 동작한다.

```cpp
#include <atomic>
#include <chrono>
#include <iostream>
#include <thread>

int main() {
    std::atomic<int> state{0}; // 0: 대기, 1: 작업 준비 완료

    std::jthread consumer([&state] {
        std::cout << "[Consumer] 신호 대기 중...\n";
        state.wait(0); // state != 0이 될 때까지 효율적으로 대기
        std::cout << "[Consumer] 상태 변경 감지: " << state.load() << '\n';
    });

    std::this_thread::sleep_for(std::chrono::milliseconds(50));
    state.store(1);
    state.notify_one();
}
```

### C++20 `std::atomic_ref<T>`

기존 라이브러리나 메모리 풀의 버퍼처럼 **객체 자체를 `std::atomic<T>`로 선언할 수 없는 상황**에서는 `std::atomic_ref<T>`를 사용한다. 특정 구간 동안만 일반 변수를 원자적 객체처럼 다룰 수 있다.

```cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

int main() {
    int shared_count = 0; // 비원자적 객체

    {
        std::vector<std::jthread> threads;
        for (int i = 0; i < 4; ++i) {
            threads.emplace_back([&shared_count] {
                std::atomic_ref<int> ref(shared_count);
                for (int k = 0; k < 10'000; ++k) {
                    ref.fetch_add(1, std::memory_order_relaxed);
                }
            });
        }
    } // 모든 atomic_ref 접근이 끝난 뒤에만 일반 접근 가능

    std::cout << "Final count: " << shared_count << '\n';
}
```

**규칙**: `std::atomic_ref<T>`의 수명 동안에는 원본 객체에 대한 **비원자적 접근을 절대 섞어서는 안 된다**. 또한 `required_alignment` 정렬 조건을 만족해야 한다.

---

## 8.6 자주 겪는 함정과 모범 사례

1. **`volatile`은 동시성 도구가 아니다**: C++에서 `volatile`은 메모리 매핑 I/O(MMIO)나 시그널 핸들러를 위한 것으로, **원자성도, 스레드 간 순서 보장도 제공하지 않는다**. 멀티스레드 플래그는 반드시 `std::atomic<bool>`을 사용해야 한다.
2. **체크-후-실행(Check-then-Act) 비원자성**:
   ```cpp
   // 잘못된 코드: load()와 store() 사이에 다른 스레드가 끼어들 수 있다.
   if (count.load() == 0) {
       count.store(1);
   }
   // 올바른 코드: compare_exchange_strong 또는 exchange 사용
   int expected = 0;
   count.compare_exchange_strong(expected, 1);
   ```
3. **두 개의 원자적 변수를 따로 읽고 일관성을 기대하지 않기**: `x.load()`와 `y.load()`는 각각 원자적일 뿐, 두 값을 묶은 스냅샷은 원자적이지 않다. 여러 필드를 함께 일관되게 갱신해야 한다면 작은 구조체로 묶어 `std::atomic<Struct>`에 넣거나 뮤텍스를 사용한다.
4. **기본 메모리 순서로 시작하기**: 처음부터 `memory_order_relaxed`로 최적화하려다 미묘한 버그를 만들기보다, 기본값(`seq_cst`)으로 정확성을 먼저 확보하고 프로파일링 결과가 필요할 때만 다음 장에서 다룰 더 약한 순서로 내려간다.

---

## 요약

- C++ 메모리 모델은 컴파일러와 CPU의 재배치 속에서 스레드 간 메모리 가시성을 `sequenced-before`, `synchronizes-with`, `happens-before` 관계로 정의한다.
- `std::atomic<T>`는 trivially copyable 타입에 대해 데이터 경쟁 없는 연산을 제공하며, 락프리 여부는 `is_always_lock_free`로 컴파일 타임에 확인할 수 있다.
- `compare_exchange_weak`는 루프 안의 CAS 연산에, `compare_exchange_strong`은 단발성 교체에 적합하다.
- C++20의 `wait`/`notify_one`/`notify_all`, `atomic_flag::test`, `std::atomic_ref<T>`는 현대적인 고성능 동기화 코드를 훨씬 간결하게 만들어 준다.

---

## 연습문제

1. **원자적 최솟값 갱신**: 이 장의 `atomic_update_max`를 참고해 `atomic_update_min(std::atomic<double>& target, double candidate)`를 작성하고, 8개 스레드가 동시에 난수를 넣어 최솟값을 검증하라. (힌트: `std::atomic<double>`의 CAS는 부동소수점 NaN/-0.0 비교에 주의해야 한다.)
2. **`atomic::wait` 기반 카운트다운**: `std::atomic<int>`와 `wait()`/`notify_all()`만을 이용해 4개의 워커 스레드가 모두 준비 완료 신호를 보낼 때까지 메인 스레드가 대기하는 간단한 래치를 구현하라.
3. **패딩 바이트 실험**: `struct S { char a; int b; };`에 패딩 바이트가 존재함을 `sizeof(S)`로 확인하고, 초기화하지 않은 지역 변수 `S`로 `compare_exchange_strong`을 수행했을 때 발생할 수 있는 문제를 재현·수정하라.

---

[◀ 이전: 7장. 비동기 작업: future, promise, async](ch07-비동기작업_future_promise_async.md) | [📖 목차](00-목차.md) | [다음: 9장. Memory Order 심화 ▶](ch09-MemoryOrder심화.md)
