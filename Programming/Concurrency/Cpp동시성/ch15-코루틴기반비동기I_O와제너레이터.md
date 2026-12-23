# 15장. 코루틴 기반 비동기 I/O와 제너레이터

[◀ 이전: 14장. C++20 코루틴 기초](ch14-Cpp20코루틴기초.md) | [📖 목차](00-목차.md) | [다음: 16장. 캐시 친화성과 False Sharing 최적화 ▶](ch16-캐시친화성과FalseSharing최적화.md)

---

14장에서 C++20 코루틴의 언어적 기반과 최소 `Task<T>`를 익혔습니다. 이제 이 도구를 실제 프로덕션 문제에 적용할 차례입니다. 코루틴이 가장 빛나는 두 영역은 **지연 시퀀스를 생성하는 제너레이터(Generator)**와, **스레드를 블로킹하지 않고 대기하는 비동기 I/O 및 타이머 스케줄링**입니다.

이 장에서는 `co_yield`로 동작하는 커스텀 `Generator<T>`와 C++23 표준 `std::generator<T>`의 사용법을 비교하고, 이어서 단일 스레드 이벤트 루프(타이머 스케줄러)와 커스텀 Awaiter를 결합해 **수백 개의 동시 비동기 작업을 하나의 스레드에서 처리하는 모델**을 직접 구현합니다.

## 15.1 `co_yield` 기반 커스텀 `Generator<T>` 구현

데이터베이스 결과 셋, 대용량 로그 파일, 무한 수열 등을 모두 `std::vector`에 담아 반환하면 메모리가 급증합니다. `co_yield`를 활용한 **제너레이터**는 호출자가 다음 원소를 요청할 때마다 한 개씩 값을 계산해 반환하므로 O(1) 메모리로 지연(Lazy) 스트리밍이 가능합니다.

```cpp
// generator.hpp
#pragma once

#include <coroutine>
#include <exception>
#include <iterator>
#include <optional>
#include <utility>

template <typename T>
class Generator {
public:
    struct promise_type {
        std::optional<T> current_value;
        std::exception_ptr exception;

        Generator get_return_object() noexcept {
            return Generator{
                std::coroutine_handle<promise_type>::from_promise(*this)};
        }

        std::suspend_always initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }

        std::suspend_always yield_value(T value) noexcept(
            std::is_nothrow_move_constructible_v<T>) {
            current_value.emplace(std::move(value));
            return {};
        }

        void return_void() noexcept {}

        void unhandled_exception() noexcept {
            exception = std::current_exception();
        }
    };

    using handle_type = std::coroutine_handle<promise_type>;

    // range-based for 루프를 지원하는 최소 입력 반복자
    class iterator {
    public:
        using iterator_category = std::input_iterator_tag;
        using value_type = T;
        using difference_type = std::ptrdiff_t;
        using reference = T&;

        iterator() noexcept = default;
        explicit iterator(handle_type h) noexcept : handle_(h) {}

        iterator& operator++() {
            handle_.resume();
            if (handle_.done()) {
                if (handle_.promise().exception) {
                    std::rethrow_exception(handle_.promise().exception);
                }
                handle_ = nullptr;
            }
            return *this;
        }

        T& operator*() const noexcept {
            return *handle_.promise().current_value;
        }

        bool operator==(std::default_sentinel_t) const noexcept {
            return !handle_;
        }

    private:
        handle_type handle_{};
    };

    explicit Generator(handle_type h) noexcept : handle_(h) {}
    Generator(Generator&& other) noexcept
        : handle_(std::exchange(other.handle_, nullptr)) {}
    Generator& operator=(Generator&& other) noexcept {
        if (this != &other) {
            if (handle_) handle_.destroy();
            handle_ = std::exchange(other.handle_, nullptr);
        }
        return *this;
    }
    Generator(const Generator&) = delete;
    Generator& operator=(const Generator&) = delete;
    ~Generator() {
        if (handle_) handle_.destroy();
    }

    iterator begin() {
        if (handle_) {
            handle_.resume();
            if (handle_.done()) {
                if (handle_.promise().exception) {
                    std::rethrow_exception(handle_.promise().exception);
                }
                return iterator{};
            }
        }
        return iterator{handle_};
    }

    std::default_sentinel_t end() const noexcept { return {}; }

private:
    handle_type handle_{};
};
```

> **C++23 `std::generator<T>`:** GCC 14+ / MSVC 등 최신 C++23 표준 라이브러리에는 `<generator>` 헤더에 `std::generator<T>`가 내장되어 있습니다. 표준 구현은 참조 수율(`const T&`), 중첩 `std::ranges::elements_of` 재귀 수율, 커스텀 할당자까지 지원하므로, C++23 이상을 사용할 수 있다면 직접 구현하기보다 `std::generator<T>`를 우선 채택하는 것이 좋습니다.

```cpp
// C++23 std::generator 사용 예시
#if __has_include(<generator>)
#include <generator>
#include <iostream>

std::generator<long long> fibonacci(int limit) {
    long long a = 0, b = 1;
    for (int i = 0; i < limit; ++i) {
        co_yield a;
        auto next = a + b;
        a = b;
        b = next;
    }
}
#endif
```

커스텀 `Generator<T>`로 피보나치 수열과 조건 필터를 조합한 실행 예시:

```cpp
// generator_demo.cpp
#include "generator.hpp"

#include <iostream>
#include <ranges>

Generator<long long> fibonacci() {
    long long a = 0, b = 1;
    while (true) {
        co_yield a;
        long long next = a + b;
        a = b;
        b = next;
    }
}

int main() {
    auto seq = fibonacci();
    int count = 0;
    for (long long v : seq) {
        if (v % 2 == 0) {
            std::cout << v << ' ';
            if (++count == 8) break;
        }
    }
    std::cout << '\n';
    return 0;
}
```

출력 예시:

```text
0 2 8 34 144 610 2584 10946
```

무한 수열임에도 호출자가 8개만 소비하고 `break`하면 즉시 중단되며, `Generator` 소멸자가 코루틴 프레임을 깔끔하게 정리합니다.

## 15.2 비동기 I/O의 핵심 원리: 이벤트 루프와 Awaiter 결합

비동기 네트워크 I/O(`epoll`, `io_uring`, `kqueue`, IOCP)나 타이머 대기를 코루틴과 결합하는 구조는 매우 단순하고 일관적입니다.

```mermaid
sequenceDiagram
    participant Coro as 코루틴 (Task)
    participant Awaiter as Sleep/IO Awaiter
    participant Loop as 이벤트 루프 (Scheduler)

    Coro->>Awaiter: co_await async_sleep(100ms)
    Awaiter->>Loop: 만료 시각과 코루틴 핸들 등록
    Note over Coro,Loop: 스레드는 블로킹되지 않고 다른 코루틴 실행
    Loop->>Loop: 준비된 이벤트/타이머 대기 (sleep_until / epoll_wait)
    Loop->>Coro: handle.resume()
    Coro-->>Coro: 중단된 다음 줄부터 계속 실행
```

1. 코루틴이 `co_await async_read(sock, buf)` 또는 `co_await async_sleep(50ms)`를 호출합니다.
2. Awaiter의 `await_suspend(handle)`가 OS I/O 멀티플렉서 또는 타이머 힙에 **자신의 `handle`**을 등록하고 즉시 제어권을 이벤트 루프에 반환합니다.
3. 이벤트 루프는 다른 준비된 코루틴을 실행하거나, 완료된 I/O 이벤트를 대기합니다.
4. 이벤트가 완료되면 이벤트 루프가 저장해 둔 `handle.resume()`을 호출해 코루틴을 정확히 그 지점부터 재개합니다.

## 15.3 실전 예제: 단일 스레드 이벤트 루프와 `async_sleep`

외부 라이브러리 없이 표준 C++20만으로 동작하는 **타이머 기반 이벤트 루프(`EventLoop`)**와 `FireAndForget` 코루틴을 구현해, 수 개의 비동기 작업이 단일 스레드 위에서 서로 겹쳐 실행(Interleaving)되는 모습을 확인해 보겠습니다.

```cpp
// event_loop_demo.cpp
#include <chrono>
#include <coroutine>
#include <iostream>
#include <queue>
#include <string>
#include <thread>
#include <utility>
#include <vector>

using Clock = std::chrono::steady_clock;

class EventLoop {
public:
    struct TimerEntry {
        Clock::time_point wake_time;
        std::coroutine_handle<> handle;

        // 최소 힙을 만들기 위해 비교 연산자 반전
        bool operator>(const TimerEntry& other) const noexcept {
            return wake_time > other.wake_time;
        }
    };

    void schedule_at(Clock::time_point when, std::coroutine_handle<> h) {
        timers_.push(TimerEntry{when, h});
    }

    void run() {
        while (!timers_.empty()) {
            const auto next = timers_.top();
            const auto now = Clock::now();
            if (next.wake_time > now) {
                std::this_thread::sleep_until(next.wake_time);
            }
            timers_.pop();
            next.handle.resume();
        }
    }

private:
    std::priority_queue<TimerEntry, std::vector<TimerEntry>,
                        std::greater<TimerEntry>> timers_;
};

// 코루틴 기반 비블로킹 타이머 Awaiter
struct AsyncSleep {
    EventLoop& loop;
    Clock::duration duration;

    bool await_ready() const noexcept {
        return duration <= Clock::duration::zero();
    }

    void await_suspend(std::coroutine_handle<> h) const {
        loop.schedule_at(Clock::now() + duration, h);
    }

    void await_resume() const noexcept {}
};

// 예제용 자기 파괴 코루틴 타입 (데모 전용)
struct DetachedTask {
    struct promise_type {
        DetachedTask get_return_object() noexcept { return {}; }
        std::suspend_never initial_suspend() noexcept { return {}; }
        std::suspend_never final_suspend() noexcept { return {}; }
        void return_void() noexcept {}
        void unhandled_exception() noexcept { std::terminate(); }
    };
};

DetachedTask simulated_request(EventLoop& loop, std::string name,
                               int io1_ms, int io2_ms) {
    const auto t0 = Clock::now();
    auto elapsed = [&] {
        return std::chrono::duration_cast<std::chrono::milliseconds>(
                   Clock::now() - t0).count();
    };

    std::cout << "[" << name << "] 1차 DB 조회 요청\n";
    co_await AsyncSleep{loop, std::chrono::milliseconds(io1_ms)};

    std::cout << "[" << name << "] 1차 응답 수신 (" << elapsed()
              << "ms) -> 외부 API 호출\n";
    co_await AsyncSleep{loop, std::chrono::milliseconds(io2_ms)};

    std::cout << "[" << name << "] 완료 (총 " << elapsed() << "ms)\n";
}

int main() {
    EventLoop loop;
    const auto start = Clock::now();

    simulated_request(loop, "REQ-A", 120, 80);   // 순차 합 200ms
    simulated_request(loop, "REQ-B", 50, 90);    // 순차 합 140ms
    simulated_request(loop, "REQ-C", 150, 20);   // 순차 합 170ms

    loop.run();

    const auto total = std::chrono::duration_cast<std::chrono::milliseconds>(
                           Clock::now() - start).count();
    std::cout << "전체 소요 시간 (단일 스레드): " << total << "ms\n";
    return 0;
}
```

컴파일 및 실행:

```bash
g++ -std=c++20 -O2 event_loop_demo.cpp -o event_loop_demo
./event_loop_demo
```

출력 예시:

```text
[REQ-A] 1차 DB 조회 요청
[REQ-B] 1차 DB 조회 요청
[REQ-C] 1차 DB 조회 요청
[REQ-B] 1차 응답 수신 (50ms) -> 외부 API 호출
[REQ-A] 1차 응답 수신 (120ms) -> 외부 API 호출
[REQ-B] 완료 (총 140ms)
[REQ-C] 1차 응답 수신 (150ms) -> 외부 API 호출
[REQ-C] 완료 (총 170ms)
[REQ-A] 완료 (총 200ms)
전체 소요 시간 (단일 스레드): 200ms
```

단 **1개의 스레드**만 사용했음에도 총 510ms(200+140+170)가 아닌 **가장 긴 요청 시간인 200ms** 만에 세 요청이 모두 끝났습니다. 이 `AsyncSleep` 자리에 Linux `io_uring` / `epoll` 소켓 읽기/쓰기나 Windows IOCP 완료 콜백을 연결하면 그대로 고성능 비동기 서버의 뼈대가 됩니다.

## 15.4 스레드 풀과 코루틴의 결합: `ScheduleOn` Awaiter

비동기 I/O 이벤트 루프 스레드에서 무거운 CPU 연산(예: 압축, 암호화, JSON 파싱)을 수행하면 이벤트 루프 전체가 멈춥니다. 실무에서는 **I/O는 이벤트 루프에서, CPU 작업은 스레드 풀에서** 실행하도록 스레드를 전환하는 `ScheduleOn` Awaiter를 사용합니다.

```cpp
struct ScheduleOnPool {
    ThreadPool& pool; // 11장의 스레드 풀

    bool await_ready() const noexcept { return false; }

    void await_suspend(std::coroutine_handle<> h) const {
        pool.enqueue([h] { h.resume(); });
    }

    void await_resume() const noexcept {}
};
```

사용 코드의 가독성이 극적으로 높아집니다.

```cpp
Task<Response> handle_request(Socket sock, EventLoop& io, ThreadPool& cpu) {
    auto bytes = co_await io.async_read(sock);     // 이벤트 루프 스레드에서 대기
    co_await ScheduleOnPool{cpu};                  // CPU 워커 스레드로 전환
    auto parsed = heavy_parse_and_compute(bytes);  // 워커 스레드에서 병렬 연산
    co_await io.async_write(sock, serialize(parsed)); // 다시 비동기 쓰기
    co_return parsed;
}
```

## 15.5 실무 설계 원칙과 생태계 가이드

- **DetachedTask 지양**: 위 15.3절의 `DetachedTask`는 데모용입니다. 프로덕션에서는 부모가 자식의 수명과 예외, 취소를 관리하는 **구조적 동시성(Structured Concurrency)** 패턴을 사용하세요.
- **실무 라이브러리 활용**: 직접 코루틴 프레임을 밑바닥부터 유지보수하기보다, 검증된 생태계 라이브러리(**Boost.Asio C++20 `awaitable`**, **cppcoro**, **libunifex**, **C++26 `std::execution` sender/receiver**)를 채택하는 것이 안정적입니다.
- **블로킹 호출 금지**: 이벤트 루프 스레드 위에서 `std::this_thread::sleep_for`, 동기 파일 I/O, 오래 잡는 뮤텍스를 호출하면 같은 루프에 매달린 수만 개의 코루틴이 동시에 멈춥니다.
- **스레드 전환 후 `thread_local` 주의**: `co_await` 전후로 코루틴을 실행하는 OS 스레드가 바뀔 수 있으므로, 코루틴 본문에서 `thread_local` 변수를 캐싱해 두고 중단 지점을 넘어 사용하는 것은 위험합니다.

## 요약

- `co_yield` 기반 `Generator<T>`는 O(1) 메모리로 지연 시퀀스 및 무한 스트림을 표현할 수 있으며, C++23 환경에서는 표준 `std::generator<T>` 사용을 권장합니다.
- 비동기 I/O Awaiter는 `await_suspend`에 코루틴 핸들을 이벤트 루프/타이머 큐에 등록하고, 완료 시 `handle.resume()`으로 재개하는 단순한 프로토콜로 동작합니다.
- 이벤트 루프와 스레드 풀을 `co_await ScheduleOnPool{pool}` 같은 전환 Awaiter로 결합하면 I/O 확장성과 CPU 병렬성을 모두 얻을 수 있습니다.
- 프로덕션에서는 수명·취소·예외 관리를 위해 구조적 동시성 원칙을 따르고, `co_await`를 넘는 `thread_local` 사용과 루프 내 블로킹 호출을 피해야 합니다.

## 연습문제

1. 15.1절의 `Generator<T>`를 활용해 대용량 텍스트 파일을 한 줄씩 지연(Lazy) 읽기하는 `read_lines(std::string path)` 제너레이터를 작성하고, 10GB 파일에서도 메모리 사용량이 일정하게 유지되는 원리를 설명해 보세요.
2. 15.3절의 `EventLoop`에 `post(std::coroutine_handle<> h)` 메서드를 추가하고, `DetachedTask` 대신 14장의 `Task<T>`를 사용해 여러 요청의 반환 값을 수집하고 합산하도록 개선해 보세요.
3. `AsyncSleep`에 취소 토큰(`std::stop_token`)을 연동해, 타이머 만료 전에 취소가 요청되면 즉시 깨어나 예외 또는 `false`를 반환하도록 확장해 보세요.
4. Linux 환경(`epoll` 또는 `io_uring`) 또는 Windows 환경의 비동기 타이머/소켓 API를 `EventLoop::run()`에 연결하는 어댑터 구조를 설계하고, `simulated_request`를 1,000개 동시에 실행했을 때의 메모리 사용량을 `std::thread` 1,000개와 비교해 보세요.

---

[◀ 이전: 14장. C++20 코루틴 기초](ch14-Cpp20코루틴기초.md) | [📖 목차](00-목차.md) | [다음: 16장. 캐시 친화성과 False Sharing 최적화 ▶](ch16-캐시친화성과FalseSharing최적화.md)
