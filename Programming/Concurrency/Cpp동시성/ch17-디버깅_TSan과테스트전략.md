# 17장. 디버깅, TSan과 테스트 전략

[◀ 이전: 16장. 캐시 친화성과 False Sharing 최적화](ch16-캐시친화성과FalseSharing최적화.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 고성능 병렬 작업 스케줄러 프로젝트 ▶](ch18-실전고성능병렬작업스케줄러프로젝트.md)

---

동시성 버그는 단일 스레드 버그와 본질적으로 다르다. 개발자 노트북에서는 1,000번 실행해도 통과하던 코드가 운영 서버의 고코어 환경에서 일주일에 한 번 깨지거나, 디버거로 중단점을 거는 순간 스레드 타이밍이 바뀌어 증상이 사라지는 **하이젠버그(Heisenbug)**가 흔하기 때문이다.

이 장에서는 동시성 결함을 "운에 맡기지 않고" 체계적으로 찾아내기 위한 **ThreadSanitizer(TSan)**, **AddressSanitizer(ASan)/UBSan**, **Helgrind/DRD**, **재현 가능한 스트레스 테스트 패턴**, 그리고 **CI 파이프라인 통합 전략**을 실무 중심으로 다룬다.

---

## 17.1 동시성 버그의 주요 유형

| 버그 유형 | 설명 | 대표 탐지 도구 |
|---|---|---|
| **데이터 경쟁 (Data Race)** | 동기화 없이 둘 이상의 스레드가 같은 메모리 위치에 접근하며 그중 최소 하나가 쓰기 (C++ UB) | TSan, Helgrind, DRD |
| **교착 상태 (Deadlock)** | 둘 이상의 스레드가 서로가 보유한 락을 기다리며 영구 정지 | TSan(lock-order-inversion), Helgrind, 타임아웃 워치독 |
| **라이브락 / 기아 (Livelock / Starvation)** | 스레드가 계속 상태를 바꾸거나 대기하지만 진행하지 못함 | 스트레스 테스트, 트레이싱, 진행률 타임아웃 |
| **메모리 순서 버그 (Memory Ordering Bug)** | `memory_order_relaxed` 오용 등으로 x86에서는 안 터지지만 ARM에서 깨짐 | TSan, ARM/QEMU 테스트, 모델 체커(CDSChecker 등) |
| **수명/Use-After-Free** | 참조를 넘긴 객체가 스레드 작업 완료 전에 파괴됨 | ASan + TSan(별도 빌드) |

> [!IMPORTANT]
> **데이터 경쟁은 "가끔 틀린 값이 나오는 문제"가 아니다**
> C++ 표준 메모리 모델에서 데이터 경쟁은 **정의되지 않은 동작(UB)**이다. 컴파일러 최적화기가 데이터 경쟁이 없다고 가정하고 루프 조건을 레지스터에 캐싱하거나 코드 순서를 재정렬할 수 있으므로, 디버그 빌드에서는 정상처럼 보여도 `-O2`/`-O3` 릴리스 빌드에서 무한 루프나 크래시가 발생한다.

---

## 17.2 ThreadSanitizer (TSan) 실전 활용

**ThreadSanitizer(TSan)**는 GCC와 Clang에 내장된 고속 동적 데이터 경쟁 탐지기다. 컴파일 시 모든 메모리 접근과 동기화 연산에 계측(instrumentation) 코드를 삽입하고, 런타임에 **Happens-Before 관계**와 **Lockset**을 추적해 동기화되지 않은 동시 접근을 보고한다.

- **오버헤드**: 실행 속도 약 5~15배 저하, 메모리 사용량 약 5~10배 증가.
- **제한 사항**: ASan(`-fsanitize=address`)과 동시에 링크할 수 없다. 반드시 **별도의 TSan 빌드 프리셋**을 두어야 한다.
- **플랫폼**: Linux x86-64/ARM64, macOS(Clang). Windows MSVC는 별도의 도구나 Clang-cl 환경이 제한적이므로 CI에서 Linux TSan 잡을 함께 돌리는 것이 일반적이다.

### TSan 빌드 및 실행

```bash
# CMake가 아닌 단일 파일 빠른 테스트
g++ -std=c++20 -O1 -g -fsanitize=thread -fno-omit-frame-pointer -pthread race_demo.cpp -o race_demo
./race_demo
```

`-O1` 또는 `-O2`와 `-g -fno-omit-frame-pointer`를 함께 주면 성능 손실을 줄이면서도 읽기 쉬운 스택 트레이스를 얻을 수 있다.

### 데이터 경쟁 탐지 예제와 출력 해석

```cpp
// race_demo.cpp
#include <iostream>
#include <thread>
#include <vector>

int shared_counter = 0; // 의도적 버그: 동기화 없음

int main() {
    std::vector<std::jthread> threads;
    for (int t = 0; t < 4; ++t) {
        threads.emplace_back([] {
            for (int i = 0; i < 100'000; ++i) {
                ++shared_counter;
            }
        });
    }
    threads.clear();
    std::cout << "counter = " << shared_counter << '\n';
}
```

실행하면 TSan이 다음과 같은 경고와 스택 트레이스를 출력한다.

```text
==================
WARNING: ThreadSanitizer: data race (pid=14822)
  Read of size 4 at 0x55a8c4a12040 by thread T2:
    #0 main::{lambda()#1}::operator()() const race_demo.cpp:12 (race_demo+0x134a)
    #1 std::__invoke_impl<...>(...) ...

  Previous write of size 4 at 0x55a8c4a12040 by thread T1:
    #0 main::{lambda()#1}::operator()() const race_demo.cpp:12 (race_demo+0x1356)

  Location is global 'shared_counter' of size 4 at 0x55a8c4a12040 (race_demo+0x4040)

  Thread T2 (tid=14825, running) created by main thread at:
    #0 pthread_create ...
    #1 main race_demo.cpp:10 (race_demo+0x1291)
...
SUMMARY: ThreadSanitizer: data race race_demo.cpp:12 in main::{lambda()#1}::operator()() const
==================
```

리포트에서 꼭 읽어야 할 세 가지는 다음과 같다.
1. **두 접근의 종류와 위치**: `Read of size 4 ... by thread T2`와 `Previous write ... by thread T1`.
2. **메모리 위치의 정체**: 전역 변수인지, 힙에 할당된 어떤 객체인지.
3. **스레드 생성 지점**: 어느 코드 경로에서 해당 스레드가 만들어졌는지.

### TSan의 락 순서 역전(Lock-Order-Inversion) 탐지

TSan은 실제 교착 상태가 발생하지 않더라도 **서로 다른 락 획득 순서**를 감지해 잠재적 데드락을 미리 경고한다!

```cpp
// deadlock_order.cpp
#include <mutex>
#include <thread>

std::mutex m1, m2;

int main() {
    std::jthread t1([] {
        std::lock_guard g1(m1);
        std::lock_guard g2(m2);
    });
    std::jthread t2([] {
        std::lock_guard g2(m2);
        std::lock_guard g1(m1);
    });
}
```

이 코드는 운 좋게 동시에 실행되지 않아 정상 종료될 수도 있지만, TSan으로 실행하면 `WARNING: ThreadSanitizer: lock-order-inversion (potential deadlock)`을 출력하며 `m1 → m2`와 `m2 → m1` 사이클을 정확히 짚어 준다. 해결책은 `std::scoped_lock lock(m1, m2);`를 사용하거나 전역 락 순서를 고정하는 것이다.

### `TSAN_OPTIONS` 환경 변수 활용

```bash
# 경고 발생 시 즉시 비정상 종료(CI용), 상세 스택과 감지된 경쟁 모두 출력
export TSAN_OPTIONS="halt_on_error=1:second_deadlock_stack=1:history_size=7:detect_deadlocks=1"

# 서드파티 라이브러리의 불가피한 오탐 억제 파일 지정
export TSAN_OPTIONS="suppressions=$(pwd)/tsan.supp:halt_on_error=1"
```

`tsan.supp` 작성 예시:

```text
# 확인된 외부 라이브러리 오탐만 최소 범위로 억제
race:third_party_legacy_logger::write
```

> [!CAUTION]
> **자사 코드의 경고를 `tsan.supp`로 덮지 말 것!**
> 억제 파일은 소스 수정이 불가능한 외부 라이브러리나 TSan이 인식하지 못하는 커스텀 동기화 원시 객체에 한해 사유를 주석으로 남기고 최소한으로만 사용한다.

### 커스텀 동기화/메모리 풀에서의 TSan 주석

커스텀 락프리 동기화나 객체 풀을 직접 작성할 때, 때로 TSan이 어셈블리 명령이나 커스텀 시그널링의 Happens-Before 관계를 추론하지 못해 오탐을 낼 수 있다. 이때는 런타임 인터페이스 헤더 대신 표준 `std::atomic`을 우선 사용하고, 꼭 필요한 경우에만 `<sanitizer/tsan_interface.h>`의 `__tsan_acquire`/`__tsan_release` 주석을 조건부 매크로로 감싸 사용한다.

---

## 17.3 Helgrind / DRD (Valgrind 계열)

TSan이 재컴파일을 요구하는 것과 달리, **Valgrind의 Helgrind와 DRD**는 기존 바이너리(디버그 심볼 포함)를 그대로 계측해 데이터 경쟁과 락 오용을 검사한다.

```bash
# Helgrind 실행
valgrind --tool=helgrind ./my_app

# DRD 실행 (메모리 오버헤드가 Helgrind보다 적은 편)
valgrind --tool=drd ./my_app
```

| 항목 | ThreadSanitizer (TSan) | Helgrind / DRD |
|---|---|---|
| 재컴파일 필요 | 예 (`-fsanitize=thread`) | 아니오 (`-g` 권장) |
| 실행 속도 저하 | 약 5~15x | 약 20~50x |
| C++20 `std::atomic` 정밀도 | 매우 높음 | 상대적으로 오탐이 있을 수 있음 |
| CI 적합성 | 매우 높음 | 보조 진단용으로 적합 |

실무에서는 **기본 CI 게이트로 TSan**을 사용하고, 재컴파일이 어려운 외부 바이너리 분석 시 **Helgrind/DRD**를 보조 수단으로 쓴다.

---

## 17.4 재현 가능한 동시성 테스트 작성 패턴

단순히 "한 번 실행해서 값이 맞는지" 확인하는 단위 테스트는 동시성 버그를 거의 잡지 못한다. 다음 세 가지 패턴을 조합해야 한다.

### 1. 배리어(Barrier)를 이용한 동시 출발

스레드가 생성되는 시간 차이 때문에 실제로는 순차 실행되는 착시를 없애려면 `std::barrier`나 `std::latch`로 모든 스레드를 출발선에 세운 뒤 동시에 발사한다.

```cpp
// test_concurrent_queue.cpp
#include <atomic>
#include <cassert>
#include <latch>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>

template <typename T>
class ThreadSafeQueue {
public:
    void push(T value) {
        std::lock_guard lock(mtx_);
        q_.push(std::move(value));
    }

    bool try_pop(T& out) {
        std::lock_guard lock(mtx_);
        if (q_.empty()) return false;
        out = std::move(q_.front());
        q_.pop();
        return true;
    }

private:
    std::mutex mtx_;
    std::queue<T> q_;
};

void stress_test_queue() {
    constexpr int kProducers = 4;
    constexpr int kConsumers = 4;
    constexpr int kItemsPerProducer = 25'000;
    constexpr int kTotalItems = kProducers * kItemsPerProducer;

    ThreadSafeQueue<int> queue;
    std::latch start_gate(kProducers + kConsumers);
    std::atomic<int> consumed{0};
    std::atomic<long long> sum_consumed{0};

    long long expected_sum = 0;
    for (int i = 1; i <= kTotalItems; ++i) {
        expected_sum += i;
    }

    std::vector<std::jthread> workers;
    workers.reserve(kProducers + kConsumers);

    for (int p = 0; p < kProducers; ++p) {
        workers.emplace_back([&, p] {
            start_gate.arrive_and_wait();
            const int base = p * kItemsPerProducer;
            for (int i = 1; i <= kItemsPerProducer; ++i) {
                queue.push(base + i);
            }
        });
    }

    for (int c = 0; c < kConsumers; ++c) {
        workers.emplace_back([&] {
            start_gate.arrive_and_wait();
            int value = 0;
            while (consumed.load(std::memory_order_relaxed) < kTotalItems) {
                if (queue.try_pop(value)) {
                    sum_consumed.fetch_add(value, std::memory_order_relaxed);
                    consumed.fetch_add(1, std::memory_order_relaxed);
                } else {
                    std::this_thread::yield();
                }
            }
        });
    }

    workers.clear(); // 모두 join
    assert(consumed.load() == kTotalItems);
    assert(sum_consumed.load() == expected_sum);
}

int main() {
    for (int round = 0; round < 5; ++round) {
        stress_test_queue();
    }
    return 0;
}
```

### 2. 불변식(Invariant) 검증과 보존 법칙

동시성 자료구조는 실행 순서를 예측할 수 없으므로, 특정 시점의 정확한 스냅샷 대신 **항상 참이어야 하는 불변식**을 검증한다.

- **보존 법칙**: 생산된 총 개수 == 소비된 총 개수, 생산된 ID의 합/XOR == 소비된 ID의 합/XOR.
- **유일성**: 각 작업 ID가 정확히 한 번만 처리되었는가(중복 처리/유실 방지).
- **단조성**: 시퀀스 번호나 타임스탬프가 역전되지 않는가.

### 3. 교차 인터리빙 확대와 데드락 타임아웃

- 테스트 스레드 수를 `std::thread::hardware_concurrency()`의 **2~4배(오버서브스크립션)**로 설정하면 OS 선점 스케줄링이 활발해져 드문 인터리빙이 훨씬 잘 노출된다.
- 테스트 러너 레벨에서 타임아웃(예: CTest `PROPERTIES TIMEOUT 60`)을 걸어 데드락이 나더라도 CI가 무한 대기하지 않게 한다.

---

## 17.5 CMake 프리셋과 CI 통합 전략

실무 프로젝트에서는 일반 빌드, ASan+UBSan 빌드, TSan 빌드를 `CMakePresets.json`으로 분리해 매 PR마다 자동 실행한다.

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "asan-ubsan",
      "binaryDir": "${sourceDir}/build-asan",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "RelWithDebInfo",
        "CMAKE_CXX_FLAGS": "-fsanitize=address,undefined -fno-omit-frame-pointer"
      }
    },
    {
      "name": "tsan",
      "binaryDir": "${sourceDir}/build-tsan",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "RelWithDebInfo",
        "CMAKE_CXX_FLAGS": "-fsanitize=thread -fno-omit-frame-pointer"
      }
    }
  ]
}
```

GitHub Actions 예시:

```yaml
jobs:
  concurrency-sanitizers:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        preset: [asan-ubsan, tsan]
    steps:
      - uses: actions/checkout@v4
      - name: Configure
        run: cmake --preset ${{ matrix.preset }}
      - name: Build
        run: cmake --build --preset ${{ matrix.preset }} -j
      - name: Test
        env:
          TSAN_OPTIONS: "halt_on_error=1:second_deadlock_stack=1"
          ASAN_OPTIONS: "detect_leaks=1:halt_on_error=1"
        run: ctest --test-dir build-${{ matrix.preset == 'tsan' && 'tsan' || 'asan' }} --output-on-failure --timeout 120
```

---

## 17.6 하이젠버그 디버깅 체크리스트

버그가 재현되지 않고 간헐적으로 터질 때 다음 순서로 좁혀 간다.

1. **코어 덤프 활성화**: `ulimit -c unlimited` 설정 후 크래시 발생 시 `gdb ./app core`에서 `thread apply all bt`로 모든 스레드의 콜스택을 확보한다.
2. **TSan + 오버서브스크립션**: `TSAN_OPTIONS=halt_on_error=1`로 반복 실행(`for i in {1..50}; do ./test || break; done`).
3. **ARM64 아키텍처 검증**: x86-64의 강한 메모리 모델(TSO)에서는 숨겨진 `memory_order` 버그가 ARM64(Graviton, Apple Silicon, Raspberry Pi 등)의 약한 메모리 모델에서는 즉시 터지는 경우가 많다.
4. **구조적 로깅/링 버퍼 트레이싱**: `std::cout`은 자체 동기화로 타이밍을 바꾼다. 버그 추적 시에는 스레드 로컬 링 버퍼에 이벤트와 타임스탬프만 기록하고 크래시 직전에 덤프한다.

---

## 요약

- C++에서 데이터 경쟁은 **UB**이며, 디버그 빌드에서는 숨어 있다가 릴리스 빌드나 다른 CPU 아키텍처에서 치명적으로 드러난다.
- **TSan**은 데이터 경쟁과 잠재적 **lock-order-inversion** 데드락을 가장 효율적으로 잡아내는 1차 방어선이다.
- **ASan+UBSan**과 **TSan**은 동시에 사용할 수 없으므로 `CMakePresets.json`으로 별도 빌드를 구성하고 CI에 매트릭스로 편입한다.
- 동시성 테스트는 **배리어 동시 출발**, **불변식(보존 법칙/유일성) 검증**, **오버서브스크립션**, **타임아웃**을 조합해 작성한다.

---

## 연습문제

1. **TSan 실습**: 17.2절의 `race_demo.cpp`를 `-fsanitize=thread`로 컴파일해 실행하고 경고를 확인한 뒤, `std::atomic<int>`와 `std::mutex` 두 가지 방식으로 수정하여 TSan 경고가 완전히 사라지는지 검증하라.
2. **잠재적 데드락 탐지**: `deadlock_order.cpp`를 TSan으로 실행해 `lock-order-inversion` 경고를 재현하고, `std::scoped_lock`으로 수정해 해결하라.
3. **스트레스 테스트 확장**: `ThreadSafeQueue` 테스트에 생산된 모든 정수 ID가 중복 없이 정확히 한 번씩 소비되었는지 검증하는 `std::vector<std::atomic<int>> seen(kTotalItems)` 또는 비트셋 불변식을 추가하라.
4. **CI 프리셋 구성**: 자신의 C++ CMake 프로젝트에 `tsan` 프리셋을 추가하고, `CTest` 타임아웃을 설정해 실행해 보라.

---

[◀ 이전: 16장. 캐시 친화성과 False Sharing 최적화](ch16-캐시친화성과FalseSharing최적화.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 고성능 병렬 작업 스케줄러 프로젝트 ▶](ch18-실전고성능병렬작업스케줄러프로젝트.md)
