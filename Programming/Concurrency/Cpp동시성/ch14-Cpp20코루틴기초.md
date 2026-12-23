# 14장. C++20 코루틴 기초

[◀ 이전: 13장. 병렬 알고리즘과 실행 정책](ch13-병렬알고리즘과실행정책.md) | [📖 목차](00-목차.md) | [다음: 15장. 코루틴 기반 비동기 I/O와 제너레이터 ▶](ch15-코루틴기반비동기I_O와제너레이터.md)

---

지금까지 배운 스레드, 뮤텍스, 조건 변수, 스레드 풀은 모두 **운영체제 스레드(OS Thread)** 기반의 선점형(Preemptive) 동시성 모델입니다. 하지만 수만 개의 동시 네트워크 연결이나 복잡한 상태 머신을 스레드 1개당 1~8MB의 스택 메모리로 감당하기는 어렵습니다.

C++20에서 도입된 **코루틴(Coroutine)**은 실행 도중 스스로 상태를 보존한 채 일시 중단(Suspend)하고, 나중에 정확한 지점부터 재개(Resume)할 수 있는 **스택리스(Stackless) 협력적 함수**입니다. 이 장에서는 C++20 코루틴의 핵심 키워드(`co_await`, `co_yield`, `co_return`), 프레임 메모리 구조, `promise_type`과 `Awaiter` 프로토콜, 그리고 실무에서 바로 이해하고 확장할 수 있는 최소 `Task<T>` 구현을 다룹니다.

## 14.1 일반 함수 vs 스레드 vs C++20 코루틴

| 구분 | 일반 함수 | OS 스레드 (`std::jthread`) | C++20 코루틴 |
| --- | --- | --- | --- |
| 실행 제어 | 호출 → 완료 (단일 반환) | OS 스케줄러에 의한 선점형 전환 | `co_await`/`co_yield`로 협력적 중단/재개 |
| 스택/상태 메모리 | 호출 스택 (리턴 시 소멸) | 보통 1~8 MB 고정 예약 | 힙(또는 HALO 최적화된) 코루틴 프레임 수십~수백 바이트 |
| 컨텍스트 스위칭 비용 | 없음 | 수천~수만 CPU 사이클 (커널 진입) | 수십 사이클 수준 (일반 함수 호출에 근접) |
| 동시성/병렬성 | 순차 | 다중 코어 진정한 병렬 실행 | 단일 스레드 동시성 또는 스레드 풀 위에서 병렬 실행 가능 |

C++20 코루틴은 **스택리스(Stackless)**입니다. 즉, 코루틴 자신만 중단/재개할 수 있으며, 코루틴이 호출한 일반 하위 함수 내부 깊은 곳에서 직접 `co_await`로 코루틴을 중단할 수는 없습니다. 대신 호출자/피호출자 체인 전체에 `co_await`가 명시적으로 드러나므로 컴파일러가 정확한 크기의 **코루틴 프레임(Coroutine Frame)**을 계산해 최적화할 수 있습니다.

## 14.2 3가지 핵심 키워드와 코루틴 판별 규칙

C++20에서 함수 본문에 다음 키워드 중 **하나라도** 등장하면 그 함수는 일반 함수가 아니라 코루틴이 됩니다.

- **`co_await expr`**: `expr`의 결과가 준비될 때까지 코루틴을 중단(필요 시)하고, 재개 시 결과를 꺼냅니다.
- **`co_yield expr`**: 값을 호출자에게 산출(Yield)하고 코루틴 실행을 중단합니다. 내부적으로 `co_await promise.yield_value(expr)`로 변환됩니다.
- **`co_return expr`** (또는 `co_return;`): 코루틴을 최종 종료하고 결과를 `promise`에 저장합니다.

> **참고:** 코루틴은 일반 `return` 문을 사용할 수 없으며, `main()` 함수, 생성자, 소멸자, `constexpr` 함수, 가변 인자(`...`) 함수는 코루틴이 될 수 없습니다.

## 14.3 코루틴 프레임과 생명주기 내부 동작

함수가 코루틴으로 컴파일되면 컴파일러는 대략 다음과 같은 구조로 코드를 변환합니다.

```mermaid
flowchart TD
    A["코루틴 호출"] --> B["코루틴 프레임 할당 (매개변수 + 지역변수 + promise_type + 재개 지점)"]
    B --> C["promise.get_return_object() 생성"]
    C --> D["co_await promise.initial_suspend()"]
    D --> E["코루틴 본문 실행"]
    E --> F{"종료 또는 예외?"}
    F -- "정상 co_return" --> G["promise.return_value() / return_void()"]
    F -- "미처리 예외" --> H["promise.unhandled_exception()"]
    G --> I["co_await promise.final_suspend()"]
    H --> I
    I --> J["handle.destroy() 호출 시 프레임 해제"]
```

여기서 개발자가 직접 제어하는 두 개의 핵심 인터페이스가 있습니다.

1. **`promise_type`**: 코루틴의 반환 타입(`Task<T>`, `Generator<T>` 등) 내부에 정의하는 중첩 타입으로, 코루틴의 **생명주기, 결과 저장, 예외 처리, 시작/종료 시 중단 여부**를 결정합니다.
2. **`std::coroutine_handle<Promise>`**: 힙에 있는 코루틴 프레임을 가리키는 가벼운 비소유 포인터입니다. `resume()`으로 재개하고, `done()`으로 완료 여부를 확인하며, `destroy()`로 프레임을 해제합니다.

> **경고 (수명 관리):** `std::coroutine_handle`은 스마트 포인터가 아닙니다. 코루틴 타입의 소멸자에서 `handle_.destroy()`를 호출하고 복사 생성자를 삭제(이동 전용)하는 RAII 패턴을 반드시 지키세요. 그렇지 않으면 메모리 누수 또는 이중 해제(Double Free)가 발생합니다.

## 14.4 Awaitable과 Awaiter 프로토콜

`co_await expr`를 만나면 컴파일러는 다음 3개의 메서드를 가진 **Awaiter** 객체를 확보해 호출합니다.

1. **`bool await_ready() noexcept`**: 이미 결과가 준비되어 있어 중단할 필요가 없는지 확인합니다. `true`를 반환하면 중단하지 않고 바로 `await_resume()`으로 넘어갑니다.
2. **`await_suspend(std::coroutine_handle<> h)`**: 코루틴이 실제로 중단된 직후 호출됩니다. 반환 타입에 따라 동작이 달라집니다.
   - `void`: 현재 호출자(이전 실행 지점)에게 제어권을 돌려줍니다.
   - `bool`: `true`면 중단 상태를 유지해 호출자에게 돌아가고, `false`면 즉시 다시 재개합니다.
   - `std::coroutine_handle<>`: **대칭 전이(Symmetric Transfer)** — 스택을 쌓지 않고 지정한 다른 코루틴 핸들로 곧바로 점프합니다!
3. **`T await_resume()`**: 코루틴이 재개될 때 호출되며, `co_await expr` 표현식 전체의 평가 값이 됩니다.

표준 라이브러리는 가장 자주 쓰이는 두 가지 기본 Awaiter를 `<coroutine>` 헤더에 제공합니다.

- `std::suspend_always`: `await_ready()`가 항상 `false` (항상 중단)
- `std::suspend_never`: `await_ready()`가 항상 `true` (절대 중단하지 않음)

## 14.5 실전 예제: 대칭 전이 기반 최소 `Task<T>` 구현

이제 실무 코루틴 라이브러리의 핵심인 **지연 시작(Lazy) `Task<T>`**를 구현해 보겠습니다. `Task<T>`는 다음 특징을 가집니다.

- 생성 시 바로 실행되지 않고(`initial_suspend() -> suspend_always`), 호출자가 `co_await` 하거나 `sync_wait()`할 때 시작됩니다.
- 내부 코루틴이 끝나면 `final_suspend()`에서 **대칭 전이(Symmetric Transfer)**를 사용해 대기 중이던 부모 코루틴으로 스택 오버플로우 없이 복귀합니다.
- 발생한 예외는 `std::exception_ptr`로 캡처해 결과를 꺼낼 때(`co_await`) 다시 던집니다.

```cpp
// simple_task.hpp
#pragma once

#include <coroutine>
#include <exception>
#include <optional>
#include <utility>

template <typename T = void>
class Task {
public:
    struct promise_type {
        std::optional<T> value;
        std::exception_ptr exception;
        std::coroutine_handle<> continuation = std::noop_coroutine();

        Task get_return_object() noexcept {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }

        // 지연 시작: 호출자가 co_await 할 때까지 실행 보류
        std::suspend_always initial_suspend() noexcept { return {}; }

        // 최종 중단: 대칭 전이로 부모(continuation) 코루틴에 제어권 반환
        struct FinalAwaiter {
            bool await_ready() const noexcept { return false; }
            std::coroutine_handle<> await_suspend(
                std::coroutine_handle<promise_type> h) const noexcept {
                return h.promise().continuation;
            }
            void await_resume() const noexcept {}
        };
        FinalAwaiter final_suspend() noexcept { return {}; }

        void return_value(T v) noexcept(std::is_nothrow_move_constructible_v<T>) {
            value.emplace(std::move(v));
        }

        void unhandled_exception() noexcept {
            exception = std::current_exception();
        }
    };

    using handle_type = std::coroutine_handle<promise_type>;

    explicit Task(handle_type h) noexcept : handle_(h) {}
    Task(Task&& other) noexcept
        : handle_(std::exchange(other.handle_, nullptr)) {}
    Task& operator=(Task&& other) noexcept {
        if (this != &other) {
            if (handle_) handle_.destroy();
            handle_ = std::exchange(other.handle_, nullptr);
        }
        return *this;
    }
    Task(const Task&) = delete;
    Task& operator=(const Task&) = delete;

    ~Task() {
        if (handle_) handle_.destroy();
    }

    // co_await 지원 Awaiter
    bool await_ready() const noexcept { return !handle_ || handle_.done(); }

    handle_type await_suspend(std::coroutine_handle<> awaiting) noexcept {
        handle_.promise().continuation = awaiting;
        return handle_; // 대칭 전이로 자식 코루틴 즉시 시작
    }

    T await_resume() {
        if (handle_.promise().exception) {
            std::rethrow_exception(handle_.promise().exception);
        }
        return std::move(*handle_.promise().value);
    }

    // 동기적으로 최상위 Task 실행
    T sync_wait() {
        handle_.resume();
        if (handle_.promise().exception) {
            std::rethrow_exception(handle_.promise().exception);
        }
        return std::move(*handle_.promise().value);
    }

private:
    handle_type handle_{};
};
```

이제 `Task<T>`를 중첩 호출해 비동기 파이프라인처럼 작성해 보겠습니다.

```cpp
// task_demo.cpp
#include "simple_task.hpp"

#include <iostream>
#include <stdexcept>

Task<int> fetch_base_value() {
    std::cout << "[child] 기본 값 계산\n";
    co_return 21;
}

Task<int> compute_total(bool fail) {
    std::cout << "[parent] 시작\n";
    int base = co_await fetch_base_value();
    if (fail) {
        throw std::runtime_error("계산 중 오류 발생!");
    }
    std::cout << "[parent] 자식 결과 수신: " << base << "\n";
    co_return base * 2;
}

int main() {
    auto ok_task = compute_total(false);
    std::cout << "결과: " << ok_task.sync_wait() << "\n\n";

    try {
        auto err_task = compute_total(true);
        std::cout << "결과: " << err_task.sync_wait() << "\n";
    } catch (const std::exception& e) {
        std::cout << "예외 포착: " << e.what() << "\n";
    }
    return 0;
}
```

컴파일 및 실행:

```bash
g++ -std=c++20 -O2 task_demo.cpp -o task_demo
./task_demo
```

출력 예시:

```text
[parent] 시작
[child] 기본 값 계산
[parent] 자식 결과 수신: 21
결과: 42

[parent] 시작
[child] 기본 값 계산
예외 포착: 계산 중 오류 발생!
```

## 14.6 코루틴 사용 시 흔한 함정: 댕글링 참조(Dangling Reference)

코루틴에서 가장 치명적인 버그는 **지역 변수나 임시 객체에 대한 참조를 매개변수로 받는 것**입니다. 코루틴이 중단된 시점에는 이미 호출자의 스택 프레임이 사라졌을 수 있습니다.

```cpp
// 위험: const std::string& 참조가 코루틴 프레임에 복사되지 않고 주소만 저장됨!
Task<int> bad_coro(const std::string& name) {
    co_await something();
    co_return static_cast<int>(name.size()); // UAF (Use-After-Free) 위험!
}

// 안전: 값으로 전달해 코루틴 프레임 내부에 소유권을 확보
Task<int> good_coro(std::string name) {
    co_await something();
    co_return static_cast<int>(name.size());
}
```

특히 람다(Lambda)를 코루틴으로 작성할 때도 캡처 리스트 `[&]`를 사용하면 람다 임시 객체가 파괴된 뒤 캡처 멤버에 접근해 Undefined Behavior가 발생합니다. 코루틴 람다는 반드시 **값 캡처 또는 명시적 매개변수 전달**을 사용해야 합니다.

## 요약

- C++20 코루틴은 스택리스(Stackless) 협력적 함수로, `co_await`, `co_yield`, `co_return` 키워드가 포함된 함수가 코루틴이 됩니다.
- 코루틴의 생명주기는 `promise_type`, 제어 핸들은 `std::coroutine_handle<P>`, 중단/재개 규약은 Awaiter(`await_ready`, `await_suspend`, `await_resume`)가 담당합니다.
- `await_suspend`가 다른 `std::coroutine_handle<>`를 반환하는 **대칭 전이(Symmetric Transfer)**를 사용하면 깊은 코루틴 체인에서도 스택 오버플로우가 발생하지 않습니다.
- 코루틴 매개변수와 람다 캡처는 중단 지점을 넘어 수명이 유지되도록 **값으로 전달**하는 것이 원칙입니다.

## 연습문제

1. 14.5절의 `Task<T>`에 대해 `Task<void>` 특수화를 직접 구현해 `co_return;`과 예외 전파가 정상 동작하도록 확장해 보세요.
2. `compute_total`이 `fetch_base_value`를 100,000번 반복 호출할 때, `FinalAwaiter`를 대칭 전이(`coroutine_handle<>` 반환) 방식과 `void` 반환 + 직접 `resume()` 방식으로 각각 구현해 스택 사용량을 비교해 보세요.
3. 코루틴의 진입·초기 중단·재개·최종 중단·소멸 시점을 모두 로그로 출력하는 `LoggingTask`를 작성해 정확한 실행 순서를 눈으로 확인해 보세요.
4. `std::string`을 `const std::string&`로 받는 잘못된 코루틴을 작성하고, ASan(`-fsanitize=address`)으로 실행해 Use-After-Free 오류가 발생하는 것을 확인한 뒤 값 전달로 수정하세요.

---

[◀ 이전: 13장. 병렬 알고리즘과 실행 정책](ch13-병렬알고리즘과실행정책.md) | [📖 목차](00-목차.md) | [다음: 15장. 코루틴 기반 비동기 I/O와 제너레이터 ▶](ch15-코루틴기반비동기I_O와제너레이터.md)
