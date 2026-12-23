# 3장. 데이터 경쟁과 상호 배제: mutex

[◀ 이전: 2장. 스레드 생성과 관리](ch02-스레드생성과관리_std_thread와jthread.md) | [📖 목차](00-목차.md) | [다음: 4장. 락 가드와 교착 상태 방지 ▶](ch04-락가드와교착상태방지.md)

---

여러 스레드가 동일한 메모리를 공유할 때 가장 먼저 맞닥뜨리는 적은 **데이터 경쟁(Data Race)**입니다. 이 장에서는 데이터 경쟁이 왜 단순한 "값 오차"가 아니라 치명적인 **미정의 동작(Undefined Behavior)**인지 이해하고, C++ 표준이 제공하는 다양한 뮤텍스(`std::mutex`, `std::recursive_mutex`, `std::timed_mutex`, `std::shared_mutex`)로 **상호 배제(Mutual Exclusion)**를 구현하는 실무 설계 원칙을 학습합니다.

---

## 3.1 데이터 경쟁(Data Race)과 경쟁 조건(Race Condition)

두 개념은 비슷해 보이지만 엄밀히 다릅니다.

- **데이터 경쟁(Data Race)**: 두 개 이상의 스레드가 **동기화 없이** 같은 메모리 위치에 동시에 접근하며, 그중 최소 하나가 **쓰기(Write)** 연산인 상황입니다. C++ 표준에서 데이터 경쟁은 **미정의 동작(UB)**입니다. 컴파일러가 값이 변하지 않는다고 가정하고 읽기를 최적화로 제거하거나, 깨진 포인터/크래시로 이어질 수 있습니다.
- **경쟁 조건(Race Condition)**: 프로그램의 결과가 스레드들의 **실행 순서나 타이밍**에 따라 달라지는 논리적 버그입니다. 데이터 경쟁이 전혀 없더라도(예: 모든 메서드가 뮤텍스로 보호되어 있어도) 경쟁 조건은 발생할 수 있습니다.

### 전형적인 데이터 경쟁 예제

```cpp
// file: ch03_data_race.cpp
// 빌드(TSan 탐지): g++ -std=c++20 -O1 -g -fsanitize=thread -pthread ch03_data_race.cpp -o ch03_data_race
#include <iostream>
#include <thread>

int counter = 0; // 동기화 없는 공유 변수

int main() {
    {
        std::jthread t1([] {
            for (int i = 0; i < 100'000; ++i) ++counter;
        });
        std::jthread t2([] {
            for (int i = 0; i < 100'000; ++i) ++counter;
        });
    }
    std::cout << "기댓값: 200000, 실제값: " << counter << '\n';
    return 0;
}
```

**실행 결과 예시**:

```text
기댓값: 200000, 실제값: 118473
```

`++counter`는 소스 코드에서는 한 줄이지만, 기계어 수준에서는 **(1) 메모리 읽기 → (2) 레지스터 증가 → (3) 메모리 쓰기**의 세 단계입니다. 두 스레드가 동시에 같은 값을 읽으면 한쪽의 증가 결과가 덮어씌워집니다.

### 개별 연산이 안전해도 발생하는 경쟁 조건 (TOCTOU)

```cpp
// 스택의 empty()와 top()/pop()이 각각 개별적으로 뮤텍스를 잡아도
// 두 호출 사이에 다른 스레드가 마지막 원소를 꺼내면 버그 발생!
if (!safe_stack.empty()) {
    auto value = safe_stack.top(); // 여기서 빈 스택 접근 위험!
    safe_stack.pop();
}
```

이러한 **Check-Then-Act(TOCTOU: Time-of-Check to Time-of-Use)** 문제는 인터페이스를 설계할 때 `try_pop()`처럼 확인과 제거를 **하나의 임계 구역**으로 묶어 해결해야 합니다.

---

## 3.2 상호 배제와 `std::mutex`

**상호 배제(Mutual Exclusion)**는 어떤 시점에 단 하나의 스레드만 **임계 구역(Critical Section)**에 진입하도록 보장하는 기법입니다. `<mutex>` 헤더의 `std::mutex`는 가장 기본적이고 가벼운 상호 배제 프리미티브입니다.

| 메서드 | 동작 |
| :--- | :--- |
| `lock()` | 뮤텍스를 소유할 때까지 현재 스레드를 블로킹 |
| `try_lock()` | 즉시 잠금 시도. 성공하면 `true`, 이미 잠겨 있으면 기다리지 않고 `false` 반환 |
| `unlock()` | 뮤텍스 소유권 해제 (**반드시 잠근 스레드가 호출해야 함**) |

### 왜 `lock()` / `unlock()`을 직접 호출하면 위험한가?

```cpp
std::mutex mtx;
void bad_update() {
    mtx.lock();
    if (should_abort()) return; // unlock() 누락 → 영구 교착 상태!
    do_risky_work();            // 예외 발생 시 unlock() 누락!
    mtx.unlock();
}
```

따라서 실무에서는 **절대 `lock()`/`unlock()`을 직접 호출하지 말고**, 4장에서 자세히 다룰 RAII 래퍼(`std::lock_guard`, `std::unique_lock`, `std::scoped_lock`, `std::shared_lock`)를 사용합니다.

```cpp
std::mutex mtx;
int counter = 0;

void safe_increment() {
    std::lock_guard<std::mutex> lock(mtx); // C++17+: std::lock_guard lock(mtx);
    ++counter;
} // 스코프 종료 시 예외 여부와 관계없이 자동 unlock()
```

> [!IMPORTANT]
> **뮤텍스는 코드가 아니라 데이터를 보호합니다.** 어떤 뮤텍스가 어떤 멤버 변수를 보호하는지 주석과 네이밍(`data_mtx_`, `queue_mtx_`)으로 명확히 드러내고, 가급적 데이터와 뮤텍스를 같은 클래스 내부에 캡슐화하세요.

---

## 3.3 C++ 표준 뮤텍스 패밀리 비교

| 타입 | 헤더 | 재진입 | 시간 제한 | 읽기 공유 | 주 용도 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `std::mutex` | `<mutex>` | X | X | X | 대부분의 기본 상호 배제 (가장 빠르고 단순) |
| `std::recursive_mutex` | `<mutex>` | O | X | X | 같은 스레드가 재귀적으로 잠가야 할 때 (설계 재검토 권장) |
| `std::timed_mutex` | `<mutex>` | X | O | X | `try_lock_for` / `try_lock_until`로 타임아웃이 필요할 때 |
| `std::recursive_timed_mutex` | `<mutex>` | O | O | X | 재진입 + 타임아웃이 모두 필요한 특수 상황 |
| `std::shared_mutex` | `<shared_mutex>` | X | X | O | **읽기가 압도적으로 많고 쓰기가 드문** 공유 데이터 |
| `std::shared_timed_mutex` | `<shared_mutex>` | X | O | O | 공유 락 + 타임아웃이 필요할 때 |

### `std::recursive_mutex`는 왜 신중해야 할까?

`std::recursive_mutex`는 같은 스레드가 여러 번 `lock()`을 호출해도 데드락이 걸리지 않고, 같은 횟수만큼 `unlock()`해야 해제됩니다. 하지만 이는 **불변식(invariant)이 깨진 중간 상태**에서 내부 public 메서드를 호출하는 나쁜 설계를 감추는 경우가 많습니다. 가능한 한 잠금을 획득하는 public 메서드와 잠금 없이 동작하는 private `*_locked()` 헬퍼 메서드로 분리하세요.

---

## 3.4 읽기-쓰기 락: `std::shared_mutex`

설정 테이블, DNS/라우팅 캐시, 메타데이터 맵처럼 **90% 이상이 읽기이고 쓰기가 매우 드문** 자료구조에서는 일반 `std::mutex`가 읽기 스레드끼리도 서로 막아 병목을 만듭니다. C++17의 `std::shared_mutex`는 다음 두 가지 모드를 제공합니다.

- **공유 락(`std::shared_lock`)**: 여러 읽기 스레드가 **동시에** 진입 가능
- **독점 락(`std::unique_lock` / `std::lock_guard`)**: 단 하나의 쓰기 스레드만 진입 가능 (모든 읽기·쓰기 스레드 배제)

### 실습 예제: 스레드 안전한 인메모리 캐시

```cpp
// file: ch03_shared_mutex_cache.cpp
// 빌드: g++ -std=c++20 -O2 -pthread ch03_shared_mutex_cache.cpp -o ch03_shared_mutex_cache
#include <iostream>
#include <mutex>
#include <optional>
#include <shared_mutex>
#include <string>
#include <thread>
#include <unordered_map>
#include <vector>

class ConfigCache {
public:
    void set(const std::string& key, std::string value) {
        std::unique_lock lock(mutex_); // 독점 쓰기 락
        map_[key] = std::move(value);
    }

    std::optional<std::string> get(const std::string& key) const {
        std::shared_lock lock(mutex_); // 공유 읽기 락 (다수 동시 진입 가능)
        if (auto it = map_.find(key); it != map_.end()) {
            return it->second;
        }
        return std::nullopt;
    }

private:
    mutable std::shared_mutex mutex_; // const 멤버 함수에서 lock을 위해 mutable 선언
    std::unordered_map<std::string, std::string> map_;
};

int main() {
    ConfigCache cache;
    cache.set("timeout_ms", "1500");

    std::vector<std::jthread> readers;
    for (int i = 0; i < 4; ++i) {
        readers.emplace_back([&cache, i] {
            for (int r = 0; r < 1000; ++r) {
                auto v = cache.get("timeout_ms");
                if (r == 999) {
                    std::cout << "Reader " << i << " 값: " << v.value_or("없음") << '\n';
                }
            }
        });
    }

    std::jthread writer([&cache] {
        cache.set("timeout_ms", "2000");
    });
    return 0;
}
```

> [!TIP]
> **`mutable` 키워드**: `get()` 같은 조회 메서드는 논리적으로 객체 상태를 바꾸지 않으므로 `const`로 선언하는 것이 맞습니다. 뮤텍스는 잠금/해제를 위해 내부 상태를 수정하므로 멤버 선언에 `mutable`을 붙입니다.

> [!WARNING]
> **쓰기가 잦다면 `std::shared_mutex`가 오히려 느립니다.** 공유 락의 원자적 카운터 갱신 비용 때문에, 읽기가 짧은 임계 구역이거나 쓰기 비율이 높으면(예: 10~20% 이상) 단순한 `std::mutex`가 더 빠른 경우가 많습니다. 반드시 벤치마크로 확인하세요.

---

## 3.5 락 세분화(Lock Granularity)와 보호 범위 설계

뮤텍스로 보호하는 구간이 너무 넓으면 병렬성이 사라지고, 너무 좁으면 락 획득/해제 오버헤드가 커집니다.

| 전략 | 특징 | 적합한 상황 |
| :--- | :--- | :--- |
| **굵은 락 (Coarse-grained)** | 자료구조 전체를 뮤텍스 1개로 보호 | 단순성 우선, 경합이 적은 저빈도 상태 |
| **중간 락 (Lock Striping)** | 버킷/샤드별로 $K$개의 뮤텍스를 분산 배치 | 해시맵, 캐시 등 키 기반 동시 접근이 많은 구조 |
| **가는 락 (Fine-grained)** | 노드/엔트리 단위로 개별 뮤텍스 보유 | 극단적 고경합 환경 (교착 상태·설계 복잡도 주의) |

### 보호 범위를 줄이는 실무 패턴

임계 구역 안에서는 **공유 상태 접근만** 수행하고, 파일/네트워크 I/O, 무거운 파싱, 로깅, 사용자 콜백 호출은 반드시 **락 바깥**에서 수행하세요.

```cpp
// 나쁜 예: 락을 잡은 채로 디스크 I/O와 콜백 호출
void process_bad() {
    std::lock_guard lock(mtx_);
    auto item = queue_.front();
    queue_.pop();
    write_to_disk(item);   // 매우 느림! 다른 모든 스레드가 블로킹됨
    on_processed_(item);   // 콜백이 다시 mtx_를 잠그면 데드락 위험!
}

// 좋은 예: 데이터만 꺼낸 뒤 즉시 락 해제
void process_good() {
    Item item;
    {
        std::lock_guard lock(mtx_);
        item = std::move(queue_.front());
        queue_.pop();
    } // 여기서 즉시 unlock()
    write_to_disk(item);
    on_processed_(item);
}
```

---

## 3.6 흔한 함정 체크리스트

1. **보호 중인 데이터의 참조/포인터를 외부로 반환하기**: `T& get()`이 락 해제 후에도 유효한 내부 참조를 반환하면, 호출자가 락 없이 데이터를 읽고 쓰며 데이터 경쟁이 발생합니다. 값 복사(`std::optional<T>`) 또는 `std::shared_ptr<const T>`를 반환하세요.
2. **뮤텍스 자체의 복사/이동 시도**: 모든 표준 뮤텍스는 복사 및 이동이 불가능합니다. 뮤텍스를 멤버로 갖는 클래스도 자동으로 복사/이동이 삭제되므로 필요 시 별도의 정책(예: 스레드 안전한 `swap` 등)을 정의해야 합니다.
3. **잘못된 락 순서**: 두 개 이상의 뮤텍스를 동시에 잡을 때 스레드마다 다른 순서로 잠그면 교착 상태(Deadlock)에 빠집니다. 이 해결책은 다음 장(4장)에서 집중적으로 다룹니다.

---

## 요약

- **데이터 경쟁**은 동기화 없는 동시 접근(최소 1개 쓰기)으로 C++ 표준에서 **미정의 동작(UB)**입니다. **경쟁 조건**은 타이밍에 의존하는 논리 오류입니다.
- `std::mutex`는 기본 상호 배제 수단이며, 예외 안전을 위해 항상 RAII 락 가드와 함께 사용해야 합니다.
- 읽기가 압도적으로 많고 쓰기가 드문 경우에만 `std::shared_mutex` + `std::shared_lock`을 고려하고, 반드시 벤치마크로 효과를 검증하세요.
- 임계 구역에는 순수 공유 상태 조작만 남기고, I/O·긴 연산·외부 콜백은 락 밖으로 빼세요.

---

## 연습문제

1. `ch03_data_race.cpp`를 `-fsanitize=thread` 옵션으로 컴파일하고 실행해 ThreadSanitizer 리포트를 직접 확인해 보세요. 그다음 `std::mutex`와 `std::lock_guard`를 적용해 경고가 0건이 되는지 확인하세요.
2. `ConfigCache` 클래스에 `erase(const std::string& key)`와 `get_or_set(const std::string& key, Fn&& factory)` 메서드를 추가해 보세요. `get_or_set`에서 `shared_lock`으로 먼저 확인한 뒤 없으면 `unique_lock`으로 전환할 때 **더블 체크(Double-Checked Locking)**가 필요한 이유를 설명하세요.
3. 해시맵을 16개 샤드(shard)로 분할하여 각 샤드마다 독립된 `std::mutex`를 갖는 **락 스트라이핑(Lock Striping)** 기반 `ShardedMap<K, V>` 클래스를 스케치해 보세요.
4. 왜 `std::stack` 같은 컨테이너의 `empty()`와 `top()`/`pop()`이 개별적으로 뮤텍스로 보호되어도 스레드 안전하지 않은지, 그리고 이를 해결하는 `try_pop()` 인터페이스 시그니처를 설계해 보세요.

---

[◀ 이전: 2장. 스레드 생성과 관리](ch02-스레드생성과관리_std_thread와jthread.md) | [📖 목차](00-목차.md) | [다음: 4장. 락 가드와 교착 상태 방지 ▶](ch04-락가드와교착상태방지.md)
