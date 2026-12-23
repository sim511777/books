# 2장. 스레드 생성과 관리: std::thread와 std::jthread

[◀ 이전: 1장. 동시성과 병렬성 개요](ch01-동시성과병렬성개요.md) | [📖 목차](00-목차.md) | [다음: 3장. 데이터 경쟁과 상호 배제 ▶](ch03-데이터경쟁과상호배제_mutex.md)

---

C++에서 스레드를 직접 생성하고 생명주기를 관리하는 일은 동시성 프로그래밍의 첫 관문입니다. 이 장에서는 C++11의 `std::thread`가 가진 핵심 동작과 함정, 예외 안전성을 지키는 RAII 패턴, 그리고 C++20에서 도입된 현대적 대안인 `std::jthread`와 협력적 취소(`std::stop_token`, `std::stop_source`, `std::stop_callback`)를 깊이 있게 다룹니다.

---

## 2.1 `std::thread`로 스레드 시작하기

`<thread>` 헤더의 `std::thread`는 생성자에 **호출 가능 객체(Callable)**와 인자를 전달하는 즉시 새로운 OS 스레드를 시작합니다. 함수 포인터, 람다 표현식, 함수 객체(Functor), 멤버 함수 포인터를 모두 사용할 수 있습니다.

```cpp
// file: ch02_thread_basics.cpp
// 빌드: g++ -std=c++20 -O2 -pthread ch02_thread_basics.cpp -o ch02_thread_basics
#include <iostream>
#include <string>
#include <thread>

void free_func(int id) {
    std::cout << "[일반 함수] 작업자 " << id << " 실행\n";
}

struct Worker {
    void operator()(const std::string& name) const {
        std::cout << "[함수 객체] " << name << " 실행\n";
    }
};

class Service {
public:
    void run(int port) const {
        std::cout << "[멤버 함수] 포트 " << port << " 리슨 중\n";
    }
};

int main() {
    std::thread t1(free_func, 1);

    Worker worker;
    std::thread t2(worker, "Indexer");

    std::thread t3([] {
        std::cout << "[람다] 임시 작업 실행\n";
    });

    Service svc;
    std::thread t4(&Service::run, &svc, 8080);

    t1.join();
    t2.join();
    t3.join();
    t4.join();
    return 0;
}
```

**실행 결과 예시** (스레드 스케줄링에 따라 출력 순서는 매번 달라집니다):

```text
[일반 함수] 작업자 1 실행
[함수 객체] Indexer 실행
[멤버 함수] 포트 8080 리슨 중
[람다] 임시 작업 실행
```

> [!WARNING]
> 위 예제의 `std::cout << ... << ...`는 여러 스레드가 동시에 호출할 때 글자가 뒤섞여(interleaved) 출력될 수 있습니다. C++20의 `<syncstream>` (`std::osyncstream(std::cout)`)이나 뮤텍스를 사용하면 한 줄 단위로 원자적 출력을 보장할 수 있습니다.

---

## 2.2 인자 전달 규칙과 대표적인 함정

`std::thread`의 생성자는 전달된 인자들을 **내부 저장소로 복사(또는 이동)**한 뒤 새 스레드에서 호출합니다. 이 규칙 때문에 자주 발생하는 두 가지 함정을 반드시 기억해야 합니다.

### 함정 1: 참조 인자는 `std::ref` / `std::cref`로 감싸야 한다

```cpp
void accumulate(int x, int& out) {
    out = x * 2;
}

int result = 0;
// std::thread t(accumulate, 21, result);        // 컴파일 에러! 복사된 rvalue를 비const 참조에 바인딩 불가
std::thread t(accumulate, 21, std::ref(result)); // OK: 참조 래퍼 전달
t.join();
```

### 함정 2: 암시적 변환과 댕글링 포인터

`const char*` 포인터를 `std::string`을 받는 스레드 함수에 넘기면, 포인터 자체가 복사된 뒤 새 스레드에서 `std::string`으로 변환됩니다. 만약 호출 스레드가 버퍼를 먼저 해제하거나 함수를 빠져나가면 **댕글링 포인터(UB)**가 발생합니다.

```cpp
void print_msg(const std::string& s) {
    std::cout << s << '\n';
}

void unsafe_spawn() {
    char buffer[] = "hello";
    // 위험! buffer가 스레드 시작 전에 파괴될 수 있음
    // std::thread t(print_msg, buffer);

    // 안전: 호출 시점에 명시적으로 std::string으로 복사
    std::thread t(print_msg, std::string(buffer));
    t.detach();
}
```

### 이동 전용(Move-Only) 객체 전달

`std::unique_ptr`처럼 복사가 불가능한 객체는 `std::move`로 소유권을 새 스레드에 이전할 수 있습니다.

```cpp
#include <memory>
#include <thread>

void process_payload(std::unique_ptr<int> data) {
    // data 소유권이 이 스레드에 있음
    (void)*data;
}

auto ptr = std::make_unique<int>(99);
std::thread t(process_payload, std::move(ptr));
t.join();
```

---

## 2.3 스레드 생명주기: `join()`, `detach()`, `std::terminate()`

`std::thread` 객체가 스레드를 소유하고 있는 상태(`t.joinable() == true`)에서 소멸되면, 런타임은 즉시 **`std::terminate()`를 호출해 프로그램을 비정상 종료**시킵니다. 따라서 소멸 전에 반드시 아래 둘 중 하나를 호출해야 합니다.

| 메서드 | 동작 | 실무 권장도 |
| :--- | :--- | :--- |
| **`join()`** | 대상 스레드가 종료될 때까지 호출 스레드를 블로킹하고 자원을 회수 | **권장** (명확한 종료 시점 보장) |
| **`detach()`** | 스레드를 백그라운드(데몬)로 분리. 소유권을 잃으며 `joinable()`이 `false`가 됨 | **주의** (수명 관리·예외 처리·종료 동기화가 매우 어려움) |

> [!CAUTION]
> **`detach()`는 만능 해법이 아닙니다.** 분리된 스레드가 지역 변수, `this` 포인터, 혹은 종료 중인 전역 객체에 접근하면 프로그램 종료 시점이나 스코프 이탈 후 치명적인 크래시가 발생합니다. 실무에서는 대부분 `std::jthread`나 스레드 풀로 대체해야 합니다.

---

## 2.4 예외 안전성과 RAII `ThreadGuard`

`t.join()`을 함수 맨 마지막 줄에 적어두었더라도, 그 전에 예외가 발생해 스택이 풀리면 `t`의 소멸자가 호출되면서 `std::terminate()`가 발생합니다. C++11~17 환경에서는 RAII 래퍼 클래스로 이를 해결합니다.

```cpp
class ThreadGuard {
public:
    explicit ThreadGuard(std::thread t) noexcept : thread_(std::move(t)) {}

    ~ThreadGuard() {
        if (thread_.joinable()) {
            thread_.join();
        }
    }

    ThreadGuard(const ThreadGuard&) = delete;
    ThreadGuard& operator=(const ThreadGuard&) = delete;
    ThreadGuard(ThreadGuard&&) noexcept = default;
    ThreadGuard& operator=(ThreadGuard&&) noexcept = default;

private:
    std::thread thread_;
};
```

하지만 C++20부터는 이런 보일러플레이트 클래스를 직접 작성할 필요가 없습니다. 바로 **`std::jthread`**가 표준으로 들어왔기 때문입니다.

---

## 2.5 C++20 `std::jthread`와 협력적 취소

`std::jthread`("joining thread")는 `std::thread`의 두 가지 큰 약점을 해결합니다.

1. **자동 조인**: 소멸자에서 `request_stop()`을 호출한 뒤 `joinable()`이면 자동으로 `join()`합니다. 예외로 스택이 풀려도 프로그램이 죽지 않습니다.
2. **내장된 협력적 취소(Cooperative Cancellation)**: `std::stop_source`를 내장하여, 스레드 함수의 첫 번째 매개변수가 `std::stop_token`이면 자동으로 토큰을 주입해 줍니다.

### 핵심 취소 타입 3종

| 타입 | 역할 |
| :--- | :--- |
| **`std::stop_source`** | 취소 요청을 발행하는 주체 (`request_stop()`). `get_token()`으로 토큰 발급 |
| **`std::stop_token`** | 워커 스레드가 취소 요청 여부를 확인하는 읽기 전용 핸들 (`stop_requested()`, `stop_possible()`) |
| **`std::stop_callback`** | 취소가 요청될 때 즉시 실행할 콜백 함수를 등록 (예: 블로킹 소켓 닫기, CV 깨우기) |

### 실습 예제: `std::jthread` + `std::stop_token` + `std::stop_callback`

```cpp
// file: ch02_jthread_cancel.cpp
// 빌드: g++ -std=c++20 -O2 -pthread ch02_jthread_cancel.cpp -o ch02_jthread_cancel
#include <chrono>
#include <iostream>
#include <syncstream>
#include <thread>

using namespace std::chrono_literals;

void polling_worker(std::stop_token stoken, int worker_id) {
    // 취소 요청 시 즉시 실행되는 콜백 등록
    std::stop_callback on_stop(stoken, [worker_id] {
        std::osyncstream(std::cout)
            << "[콜백] 워커 " << worker_id << " 취소 신호 수신!\n";
    });

    int tick = 0;
    while (!stoken.stop_requested()) {
        std::osyncstream(std::cout)
            << "[워커 " << worker_id << "] 작업 수행 #" << ++tick << '\n';
        std::this_thread::sleep_for(120ms);
    }

    std::osyncstream(std::cout)
        << "[워커 " << worker_id << "] 안전하게 정리 후 종료\n";
}

int main() {
    {
        std::jthread w1(polling_worker, 1);
        std::jthread w2(polling_worker, 2);

        std::this_thread::sleep_for(320ms);
        std::osyncstream(std::cout) << "[메인] 스코프 종료 → 자동 request_stop() 및 join()\n";
    } // 여기서 w2, w1 역순으로 취소 요청 + join 자동 수행

    std::cout << "[메인] 모든 워커 종료 확인\n";
    return 0;
}
```

**실행 결과 예시**:

```text
[워커 1] 작업 수행 #1
[워커 2] 작업 수행 #1
[워커 1] 작업 수행 #2
[워커 2] 작업 수행 #2
[워커 1] 작업 수행 #3
[워커 2] 작업 수행 #3
[메인] 스코프 종료 → 자동 request_stop() 및 join()
[콜백] 워커 2 취소 신호 수신!
[워커 2] 안전하게 정리 후 종료
[콜백] 워커 1 취소 신호 수신!
[워커 1] 안전하게 정리 후 종료
[메인] 모든 워커 종료 확인
```

> [!TIP]
> 여러 워커 스레드를 하나의 스위치로 동시에 취소하려면, 외부에서 `std::stop_source`를 하나 만들고 각 스레드에 `source.get_token()`을 전달하면 됩니다. `std::jthread`는 스레드 풀의 워커 생명주기 관리에도 매우 적합합니다.

![C++20 스레드 풀 아키텍처](images/cpp-thread-pool.svg)

---

## 2.6 하드웨어 동시성과 스레드 식별

### 적절한 스레드 수 결정: `hardware_concurrency()`

```cpp
unsigned int hw = std::thread::hardware_concurrency();
unsigned int worker_count = (hw == 0) ? 2u : hw; // 0을 반환할 수 있으므로 방어 코드 필수
```

`std::thread::hardware_concurrency()`는 현재 시스템에서 동시에 실행 가능한 논리 코어(하이퍼스레딩 포함) 수를 힌트로 반환합니다. 플랫폼에 따라 값을 얻지 못하면 `0`을 반환하므로 항상 기본값(fallback)을 준비하세요.

### 스레드 ID와 `std::this_thread` 유틸리티

| 기능 | 설명 |
| :--- | :--- |
| `std::this_thread::get_id()` | 현재 스레드의 고유 `std::thread::id` 반환 (로깅, 해시 키, 재진입 체크 등에 활용) |
| `std::this_thread::sleep_for(dur)` | 지정 시간만큼 현재 스레드를 대기 상태로 전환 |
| `std::this_thread::sleep_until(tp)` | 특정 시각까지 대기 |
| `std::this_thread::yield()` | OS 스케줄러에 현재 타임 슬라이스를 양보(스핀 대기 루프에서만 신중히 사용) |

---

## 2.7 스레드 생성과 관리 모범 사례

1. **기본 선택지는 `std::jthread`**: C++20 이상에서는 `std::thread` 대신 `std::jthread`를 기본으로 사용합니다.
2. **소멸 순서 주의**: 클래스 멤버로 `std::jthread`를 둘 때는 **가장 마지막 멤버**로 선언하세요. C++ 소멸자는 선언의 역순으로 실행되므로, 워커 스레드가 먼저 조인되고 종료된 뒤에 뮤텍스·큐·데이터 멤버가 파괴되어 Use-After-Free를 방지합니다.
3. **이동 시맨틱 활용**: `std::vector<std::jthread>`에 스레드를 담을 때는 `emplace_back()`을 사용하면 불필요한 이동/임시 객체 생성을 줄일 수 있습니다.
4. **예외를 스레드 밖으로 탈출시키지 않기**: 스레드 진입 함수 내부에서 처리되지 않은 예외가 발생하면 즉시 `std::terminate()`가 호출됩니다. 예외를 호출자에게 전달해야 한다면 `std::exception_ptr` 또는 `std::future`를 사용하세요(7장).

---

## 요약

- `std::thread`는 생성 즉시 새 스레드를 시작하며, 인자를 기본 복사하므로 참조 전달에는 `std::ref`/`std::cref`, 소유권 이전에는 `std::move`를 사용합니다.
- `joinable()` 상태의 `std::thread`가 파괴되면 `std::terminate()`가 호출되므로 예외 안전성을 위해 RAII 래퍼가 필요합니다.
- C++20 **`std::jthread`**는 소멸 시 자동 `request_stop()` + `join()`을 수행하며, **`std::stop_token` / `std::stop_source` / `std::stop_callback`**으로 안전한 협력적 취소를 제공합니다.
- 클래스 멤버로 스레드를 보관할 때는 반드시 **다른 공유 멤버보다 뒤에 선언**하여 소멸 순서 버그를 예방하세요.

---

## 연습문제

1. `std::vector<int>`의 합을 `hardware_concurrency()`개의 `std::jthread`로 분할 계산하는 병렬 합산 함수를 작성해 보세요. 각 워커가 자신만의 지역 결과 슬롯에 값을 저장한 뒤, 메인 스레드가 합산하도록 하여 락 없이 데이터 경쟁을 피하세요.
2. 2.5절의 `polling_worker` 예제를 수정하여, 하나의 `std::stop_source`로 4개의 워커를 제어하고 메인 스레드에서 사용자가 Enter 키를 입력하면 모든 워커가 즉시 취소되고 종료되도록 만들어 보세요.
3. `std::jthread`를 멤버 변수로 갖는 `BackgroundLogger` 클래스를 설계할 때, `std::queue<std::string>` 멤버보다 `std::jthread` 멤버를 **먼저** 선언하면 어떤 버그가 발생할 수 있는지 설명하세요.
4. `std::thread` 생성자에 댕글링 참조가 전달되는 짧은 버그 예제를 만들고, 이를 수정한 버전과 비교해 보세요.

---

[◀ 이전: 1장. 동시성과 병렬성 개요](ch01-동시성과병렬성개요.md) | [📖 목차](00-목차.md) | [다음: 3장. 데이터 경쟁과 상호 배제 ▶](ch03-데이터경쟁과상호배제_mutex.md)
