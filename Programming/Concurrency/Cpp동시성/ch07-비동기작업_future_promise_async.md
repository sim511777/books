# 7장. 비동기 작업: future, promise, async

[◀ 이전: 6장. 래치, 배리어, 세마포어](ch06-래치_배리어_세마포어.md) | [📖 목차](00-목차.md) | [다음: 8장. C++ 메모리 모델과 원자적 연산 ▶](ch08-Cpp메모리모델과원자적연산.md)

---

`std::thread`나 `std::jthread`는 작업의 **반환값**이나 작업 중 발생한 **예외**를 호출 스레드로 돌려주는 기본 통로가 없습니다. 직접 결과 변수를 뮤텍스로 보호하고 `std::exception_ptr`을 잡아 전달하는 코드를 매번 작성하는 것은 번거롭고 오류가 생기기 쉽습니다.

C++ 표준 라이브러리(`<future>`)는 "지금은 없지만 미래에 도착할 값(또는 예외)"을 추상화하는 **`std::future`**, 그 값을 채워 넣는 **`std::promise`**, 호출 가능 객체를 감싸 결과를 연결하는 **`std::packaged_task`**, 그리고 한 줄로 비동기 작업을 실행하는 **`std::async`**를 제공합니다.

---

## 7.1 공유 상태(Shared State) 모델 이해하기

`<future>`의 모든 도구는 내부적으로 **공유 상태(shared state)**라는 참조 카운트 기반 객체를 공유합니다.

```mermaid
flowchart LR
    subgraph Producer ["생산자 측 (값/예외 저장)"]
        P1["std::promise"]
        P2["std::packaged_task"]
        P3["std::async 내부 태스크"]
    end
    SS["공유 상태 (Shared State)<br/>값 또는 exception_ptr + ready 플래그"]
    subgraph Consumer ["소비자 측 (결과 대기/수신)"]
        F1["std::future (단일 소유)"]
        F2["std::shared_future (복수 소유)"]
    end
    P1 --> SS
    P2 --> SS
    P3 --> SS
    SS --> F1
    SS --> F2
```

- **생산자(provider)**가 `set_value()` 또는 `set_exception()`으로 공유 상태를 채우면 상태가 **준비됨(ready)**으로 전환됩니다.
- **소비자(consumer)**는 `future.get()`으로 결과를 꺼내거나 `future.wait()` / `wait_for()`로 완료를 기다립니다.
- 작업 내부에서 던져진 예외는 공유 상태에 `std::exception_ptr` 형태로 포획되었다가, 소비자가 **`get()`을 호출하는 순간 호출 스레드에서 다시 던져집니다.**

---

## 7.2 `std::async`와 실행 정책(`std::launch`)

`std::async`는 가장 간단하게 비동기 작업을 시작하고 `std::future<R>`을 돌려받는 고수준 API입니다.

| 실행 정책 | 의미 | 주의점 |
| :--- | :--- | :--- |
| `std::launch::async` | **반드시 별도 스레드**에서 즉시 비동기 실행 | 스레드 생성 비용이 있으며, 시스템 자원 한계 시 예외 발생 가능 |
| `std::launch::deferred` | 지연 실행. 나중에 `get()`/`wait()`를 호출한 **호출 스레드**에서 실행 | `wait_for()`가 즉시 `deferred` 상태를 반환하므로 무한 루프 주의 |
| `async \| deferred` (기본값) | 구현(라이브러리)이 자유롭게 선택 | 실행 시점을 예측하기 어렵고 디버깅이 까다로움 |

```cpp
#include <chrono>
#include <future>
#include <iostream>
#include <numeric>
#include <stdexcept>
#include <vector>

long long sum_range(const std::vector<int>& data, std::size_t begin, std::size_t end) {
    if (begin > end || end > data.size()) {
        throw std::out_of_range("잘못된 인덱스 범위");
    }
    return std::accumulate(data.begin() + static_cast<std::ptrdiff_t>(begin),
                           data.begin() + static_cast<std::ptrdiff_t>(end), 0LL);
}

int main() {
    std::vector<int> numbers(1'000'000, 1);
    const std::size_t mid = numbers.size() / 2;

    // 명시적으로 std::launch::async 지정 권장
    auto f1 = std::async(std::launch::async, sum_range, std::cref(numbers), 0, mid);
    auto f2 = std::async(std::launch::async, sum_range, std::cref(numbers), mid, numbers.size());

    try {
        long long total = f1.get() + f2.get();
        std::cout << "전체 합계: " << total << '\n';
    } catch (const std::exception& e) {
        std::cerr << "비동기 작업 예외: " << e.what() << '\n';
    }
    return 0;
}
```

실행 결과:

```text
전체 합계: 1000000
```

> **실무 함정: `std::async` 임시 객체 블로킹!**
> ```cpp
> // 아래 두 줄은 병렬이 아니라 순차 실행됩니다!
> std::async(std::launch::async, heavy_task_1);
> std::async(std::launch::async, heavy_task_2);
> ```
> `std::async(std::launch::async, ...)`가 반환한 `std::future`의 **소멸자는 공유 상태가 완료될 때까지 블로킹**합니다. 따라서 반환값을 변수에 저장하지 않으면 세미콜론(`;`) 직후 임시 객체가 파괴되면서 작업이 끝날 때까지 그 자리에서 멈춰 버립니다. 반드시 `auto f = std::async(...);`로 수명을 관리하세요.

---

## 7.3 `std::promise`: 값과 예외의 명시적 전달

`std::promise<T>`는 스레드 간에 임의의 시점에 단 한 번 값이나 예외를 전달할 때 사용합니다. 외부 콜백 기반 API를 동기/future 스타일로 감싸거나, 스레드 초기화 결과를 부모 스레드로 돌려줄 때 특히 유용합니다.

```cpp
#include <exception>
#include <future>
#include <iostream>
#include <stdexcept>
#include <thread>

void compute_division(std::promise<int> prom, int a, int b) {
    try {
        if (b == 0) {
            throw std::invalid_argument("0으로 나눌 수 없습니다.");
        }
        prom.set_value(a / b);
    } catch (...) {
        // 현재 발생한 예외를 포획해 future로 전달
        prom.set_exception(std::current_exception());
    }
}

int main() {
    std::promise<int> prom;
    std::future<int> fut = prom.get_future();

    std::jthread worker(compute_division, std::move(prom), 10, 0);

    try {
        std::cout << "결과: " << fut.get() << '\n';
    } catch (const std::exception& e) {
        std::cout << "전달받은 예외: " << e.what() << '\n';
    }
    return 0;
}
```

실행 결과:

```text
전달받은 예외: 0으로 나눌 수 없습니다.
```

> **주의**: `std::promise`가 `set_value()` 또는 `set_exception()`을 한 번도 호출하지 않은 채 소멸되면, 연결된 `future.get()`은 **`std::future_error` (`broken_promise`)** 예외를 던집니다.

---

## 7.4 `std::packaged_task`: 작업과 결과 채널의 결합

`std::packaged_task<R(Args...)>`는 일반 함수, 람다, 함수 객체를 감싸서 **호출 시 반환값/예외를 자동으로 내부 `std::future<R>`에 저장**해 주는 래퍼입니다. 스레드 풀(11장)에서 작업 큐에 임의의 작업을 넣고 호출자에게 `std::future`를 돌려줄 때 핵심 부품으로 사용됩니다.

```cpp
#include <future>
#include <iostream>
#include <queue>
#include <thread>

int main() {
    std::queue<std::packaged_task<int()>> task_queue;

    // 1. 작업 생성 및 future 획득
    std::packaged_task<int()> task([] { return 6 * 7; });
    std::future<int> result = task.get_future();

    // 2. 작업 큐로 소유권 이동 (packaged_task는 복사 불가, 이동만 가능)
    task_queue.push(std::move(task));

    // 3. 다른 스레드에서 꺼내 실행
    std::jthread worker([&task_queue] {
        auto job = std::move(task_queue.front());
        task_queue.pop();
        job(); // 반환값이 자동으로 result의 공유 상태에 기록됨
    });

    std::cout << "packaged_task 결과: " << result.get() << '\n';
    return 0;
}
```

---

## 7.5 `std::future` vs `std::shared_future`

`std::future<T>`는 **단일 소유권** 모델이므로 복사가 불가능하며 `get()`을 **단 한 번**만 호출할 수 있습니다(호출 후 `valid()`가 `false`가 됨).

여러 스레드가 **동일한 비동기 결과**를 각자 기다리고 읽어야 한다면 **`std::shared_future<T>`**로 변환합니다.

```cpp
#include <future>
#include <iostream>
#include <thread>
#include <vector>

int main() {
    std::promise<int> config_prom;
    std::shared_future<int> shared_cfg = config_prom.get_future().share();

    std::vector<std::jthread> readers;
    for (int i = 0; i < 3; ++i) {
        // shared_future는 각 스레드로 복사해 전달 가능
        readers.emplace_back([i, shared_cfg] {
            std::cout << "스레드 " << i << "가 받은 설정값: " << shared_cfg.get() << '\n';
        });
    }

    config_prom.set_value(8080); // 3개 스레드가 동시에 깨어나 안전하게 읽기
    return 0;
}
```

- `std::future::get()`은 이동(`T`) 또는 참조를 반환하며 1회 소비됩니다.
- `std::shared_future::get()`은 **`const T&`**를 반환하며 여러 스레드가 각자의 `shared_future` 복사본에서 반복 호출해도 스레드 안전합니다.

---

## 7.6 상태 폴링과 `std::future_status`

`wait_for()` / `wait_until()`은 결과를 꺼내지 않고 완료 여부만 확인하며 `std::future_status` 열거형을 반환합니다.

- `std::future_status::ready`: 결과가 준비됨.
- `std::future_status::timeout`: 지정 시간 내에 준비되지 않음.
- `std::future_status::deferred`: 지연 실행 상태(`std::launch::deferred`). 아직 시작되지 않았음.

```cpp
auto fut = std::async(std::launch::async, [] {
    std::this_thread::sleep_for(std::chrono::milliseconds(150));
    return 100;
});

while (fut.wait_for(std::chrono::milliseconds(50)) != std::future_status::ready) {
    std::cout << "대기 중...\n";
}
std::cout << "완료 값: " << fut.get() << '\n';
```

---

## 7.7 `std::future`의 구조적 한계와 대안 방향

표준 `<future>`는 편리하지만 실무 대규모 시스템에서는 다음 한계를 인지해야 합니다.

1. **연속 실행(continuation) 부재**: `fut.then(...)` 같은 비블로킹 체이닝이 C++20/23 표준에 없습니다. 결과를 쓰려면 결국 어딘가에서 `get()`으로 블로킹해야 합니다.
2. **조합(composition) 부재**: `when_all`, `when_any`가 표준에 없어 여러 future 중 먼저 끝난 것을 고르기 번거롭습니다.
3. **스레드 재사용 미보장**: `std::async(std::launch::async, ...)`는 매 호출마다 새 스레드를 생성할 수 있어 고빈도 소규모 작업에는 **스레드 풀**(11장)이 훨씬 유리합니다.
4. **취소 인터페이스 부재**: 이미 시작된 `std::future` 작업을 외부에서 표준적으로 취소할 방법이 없습니다(`std::stop_token`을 작업에 직접 전달해야 함).

이러한 한계는 이후 장에서 다룰 **스레드 풀(11장)**과 **C++20 코루틴(14~15장)**으로 해결합니다.

---

## 7.8 요약

- `<future>`의 도구들은 **공유 상태**를 통해 작업의 결과와 예외를 스레드 간 안전하게 전달합니다.
- **`std::async`**는 항상 `std::launch::async`를 명시하고, 반환된 `std::future`는 반드시 변수에 저장해 의도치 않은 동기 블로킹을 피하세요.
- **`std::promise`**는 값/예외를 수동으로 주입할 때, **`std::packaged_task`**는 작업 큐/스레드 풀과 결과를 연결할 때 적합합니다.
- 여러 스레드가 하나의 결과를 공유해야 한다면 `.share()`로 **`std::shared_future`**를 만들어 각 스레드에 복사해 전달하세요.

---

## 7.9 연습문제

1. **병렬 배열 합산 비교**: 크기 1,000만짜리 `std::vector<int>`의 합을 단일 스레드와 4개의 `std::async(std::launch::async, ...)` 호출로 각각 구해 실행 시간을 비교하세요. 또한 반환된 `future`를 변수에 담지 않았을 때 어떤 일이 생기는지 확인하세요.
2. **`promise`로 다중 단계 신호**: 스레드 A가 파일을 파싱하는 대신 200ms 대기 후 설정 문자열을 `std::promise<std::string>`에 넣고, 스레드 B와 C가 `std::shared_future<std::string>`으로 동시에 받아 출력하는 프로그램을 작성하세요.
3. **타임아웃 폴링**: `std::async`로 500ms 걸리는 작업을 실행하되, `wait_for(100ms)` 루프를 돌며 `"진행 중..."`을 출력하다가 완료되면 결과를 출력하도록 구현하세요.
4. **예외 전파 테스트**: `std::packaged_task<int(int)>`에 음수가 들어오면 `std::domain_error`를 던지는 람다를 감싸고, 워커 스레드에서 실행한 뒤 메인 스레드의 `future.get()`에서 예외를 잡아 처리해 보세요.

---

[◀ 이전: 6장. 래치, 배리어, 세마포어](ch06-래치_배리어_세마포어.md) | [📖 목차](00-목차.md) | [다음: 8장. C++ 메모리 모델과 원자적 연산 ▶](ch08-Cpp메모리모델과원자적연산.md)
