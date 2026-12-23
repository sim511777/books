# 16장. 캐시 친화성과 False Sharing 최적화

[◀ 이전: 15장. 코루틴 기반 비동기 I/O와 제너레이터](ch15-코루틴기반비동기I_O와제너레이터.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, TSan과 테스트 전략 ▶](ch17-디버깅_TSan과테스트전략.md)

---

멀티스레드 프로그램에서 락(lock)을 없애고 `std::atomic`을 사용했는데도 스레드 수를 늘릴수록 오히려 성능이 급격히 떨어지는 현상을 자주 경험한다. 알고리즘의 시간 복잡도도 같고 데이터 경쟁도 없는데 왜 이런 일이 벌어질까? 답은 대개 CPU와 메모리 사이에 위치한 **캐시 계층(Cache Hierarchy)**과 **캐시 일관성 프로토콜(Cache Coherence Protocol)**에 있다.

이 장에서는 CPU 캐시 라인(Cache Line)의 동작 원리와 MESI 프로토콜을 살펴보고, 멀티코어 환경의 대표적인 성능 저하 원인인 **False Sharing(거짓 공유)**과 **True Sharing(진짜 공유)**을 진단하고 해결하는 방법을 익힌다. 또한 C++17/20의 `std::hardware_destructive_interference_size`, SoA/AoS 메모리 레이아웃, NUMA 친화성, 그리고 실무에서 바로 사용할 수 있는 벤치마크 패턴까지 다룬다.

---

## 16.1 CPU 캐시 계층과 메모리 지연 시간

현대 CPU의 연산 속도는 메인 메모리(DRAM) 접근 속도보다 수백 배 빠르다. 이 격차를 메우기 위해 CPU는 L1, L2, L3로 이어지는 다단계 캐시를 사용한다.

| 계층 | 일반적 크기 (코어/소켓당) | 대략적 지연 시간 | 공유 범위 |
|---|---|---|---|
| 레지스터 | 수십 개 (수백 바이트) | < 0.5 ns (1 사이클) | 코어(하드웨어 스레드) 전용 |
| L1 캐시 (L1d/L1i) | 32–48 KB | ~1 ns (3–5 사이클) | 코어 전용 |
| L2 캐시 | 256 KB – 2 MB | ~3–5 ns (12–15 사이클) | 코어 전용 (일부 아키텍처 공유) |
| L3 캐시 (LLC) | 16–64 MB+ | ~10–25 ns (35–80 사이클) | 같은 소켓/CCD 내 코어 공유 |
| 메인 메모리 (DRAM) | 수십–수백 GB | ~60–100 ns+ | 시스템 전체 (NUMA 시 원격 노드 지연 증가) |

여기서 동시성 프로그래밍에 결정적인 사실이 하나 있다. **CPU는 메모리를 바이트 단위가 아니라 캐시 라인(Cache Line, 대부분의 x86-64/ARM 서버에서 64바이트) 단위로 읽고 쓴다.** (Apple Silicon M 시리즈처럼 128바이트 캐시 라인을 사용하는 아키텍처도 있다.)

---

## 16.2 캐시 일관성 프로토콜(MESI)과 False Sharing

여러 코어가 각자 L1/L2 캐시를 가지고 있을 때, 모든 코어가 메모리에 대해 일관된 뷰를 유지하도록 하드웨어는 **캐시 일관성 프로토콜**을 수행한다. 가장 널리 알려진 모델은 **MESI**(Modified, Exclusive, Shared, Invalid)다.

| 상태 | 의미 |
|---|---|
| **M (Modified)** | 현재 코어 캐시에만 존재하며, 메인 메모리 내용과 다름(더러움). |
| **E (Exclusive)** | 현재 코어 캐시에만 존재하며, 메인 메모리와 동일함. |
| **S (Shared)** | 여러 코어의 캐시에 동시에 존재하며, 메인 메모리와 동일함(읽기 가능). |
| **I (Invalid)** | 다른 코어가 수정하여 현재 캐시 라인이 무효화됨. 접근 시 캐시 미스 발생. |

### False Sharing(거짓 공유)이란?

서로 다른 스레드가 **논리적으로는 전혀 다른 변수**를 수정하고 있는데, 두 변수가 **물리적으로 같은 64바이트 캐시 라인**에 놓여 있을 때 발생하는 성능 저하 현상이다.

```text
[ 64바이트 캐시 라인 #0 ]
+------------------+------------------+-----------------------------+
| thread0_counter  | thread1_counter  |        (다른 데이터)        |
| (offset 0..7)    | (offset 8..15)   |       (offset 16..63)       |
+------------------+------------------+-----------------------------+
        ▲                  ▲
   Core 0 쓰기        Core 1 쓰기
        │                  │
        └── 캐시 라인 무효화(Invalidation) 핑퐁 발생! ──┘
```

1. Core 0이 `thread0_counter`를 수정하려면 해당 캐시 라인의 소유권(M 상태)을 얻어야 하므로, Core 1의 동일 캐시 라인을 **Invalid(I)** 상태로 만든다.
2. 직후 Core 1이 `thread1_counter`를 수정하려 하면 캐시 미스가 발생하고, Core 0의 캐시 라인을 **Invalid(I)**로 만들고 라인을 끌어온다.
3. 두 변수는 서로 독립적이지만 하드웨어는 64바이트 라인 전체를 **핑퐁(Cache Line Bouncing)**한다.

> [!NOTE]
> **True Sharing vs False Sharing**
> - **True Sharing**: 여러 스레드가 *같은 변수*(예: 공유 카운터, 뮤텍스 내부 플래그)에 동시에 접근해 캐시 라인이 오가는 현상. 알고리즘 변경(예: 스레드 로컬 집계 후 병합)으로 줄인다.
> - **False Sharing**: 서로 *다른 변수*가 같은 캐시 라인에 배치되어 캐시 라인이 오가는 현상. 메모리 패딩 및 정렬(`alignas`)로 완전히 제거할 수 있다.

---

## 16.3 `alignas`와 `std::hardware_destructive_interference_size`

C++17부터 `<new>` 헤더는 캐시 라인 간섭을 피하기 위한 표준 상수 두 가지를 제공한다.

- `std::hardware_destructive_interference_size`: **서로 다른 스레드가 동시에 수정할 때** False Sharing을 피하기 위한 최소 오프셋(정렬) 크기. (보통 64바이트)
- `std::hardware_constructive_interference_size`: **같은 스레드가 함께 읽을 데이터**를 한 캐시 라인에 모아 공간 지역성(Spatial Locality)을 높이기 위한 권장 최대 크기. (보통 64바이트)

### 이식성 있는 래퍼 정의

일부 컴파일러(GCC 등)는 ABI 안정성 경고(`-Winterference-size`)를 발생시키거나, 드물게 상수가 정의되지 않은 환경을 대비해 다음과 같이 안전하게 정의해 사용하는 것이 실무 관례다.

```cpp
#include <cstddef>
#include <new>

namespace perf {

#ifdef __cpp_lib_hardware_interference_size
    inline constexpr std::size_t kCacheLineSize =
        std::hardware_destructive_interference_size;
#else
    // x86-64/대부분의 서버 Linux 기준 64바이트 (Apple Silicon 등은 128바이트 고려)
    inline constexpr std::size_t kCacheLineSize = 64;
#endif

template <typename T>
struct alignas(kCacheLineSize) CacheLineAligned {
    T value{};
};

} // namespace perf
```

> [!WARNING]
> **GCC의 `-Winterference-size` 경고와 ABI 주의사항**
> GCC 12+에서 `std::hardware_destructive_interference_size`를 공개 헤더(라이브러리 ABI 경계)의 구조체 멤버 정렬에 사용하면 컴파일 옵션(`-march=native` 등)에 따라 크기가 달라질 수 있다는 경고가 출력된다. 외부 라이브러리 인터페이스(ABI)에 노출되는 타입에는 고정 상수(예: `alignas(64)` 또는 `alignas(128)`)를 명시하고, 내부 구현이나 실행 파일 내부 벤치마크에서만 `std::hardware_destructive_interference_size`를 사용하는 것이 안전하다.

### 실전 벤치마크: False Sharing 재현과 제거

다음 예제는 4개 스레드가 각각 자기 전용 `std::atomic<std::uint64_t>` 카운터를 증가시킬 때, 일반 배열과 캐시 라인 정렬 구조체 사이의 성능 차이를 측정한다.

```cpp
// false_sharing_bench.cpp
// 빌드: g++ -std=c++20 -O3 -pthread false_sharing_bench.cpp -o bench
#include <atomic>
#include <chrono>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <new>
#include <thread>
#include <vector>

constexpr std::size_t kNumThreads = 4;
constexpr std::uint64_t kIterations = 50'000'000;

#ifdef __cpp_lib_hardware_interference_size
constexpr std::size_t kLineSize = std::hardware_destructive_interference_size;
#else
constexpr std::size_t kLineSize = 64;
#endif

struct BadCounter {
    std::atomic<std::uint64_t> value{0};
};

struct alignas(kLineSize) GoodCounter {
    std::atomic<std::uint64_t> value{0};
};

template <typename CounterT>
double run_benchmark(const char* label) {
    alignas(kLineSize) std::vector<CounterT> counters(kNumThreads);

    const auto start = std::chrono::steady_clock::now();
    {
        std::vector<std::jthread> threads;
        threads.reserve(kNumThreads);
        for (std::size_t t = 0; t < kNumThreads; ++t) {
            threads.emplace_back([&counters, t] {
                for (std::uint64_t i = 0; i < kIterations; ++i) {
                    counters[t].value.fetch_add(1, std::memory_order_relaxed);
                }
            });
        }
    } // jthread 자동 join
    const auto end = std::chrono::steady_clock::now();

    std::uint64_t total = 0;
    for (const auto& c : counters) {
        total += c.value.load(std::memory_order_relaxed);
    }

    const double ms =
        std::chrono::duration<double, std::milli>(end - start).count();
    std::cout << std::left << std::setw(26) << label
              << " | 소요: " << std::right << std::setw(8) << std::fixed
              << std::setprecision(2) << ms << " ms"
              << " | sizeof=" << sizeof(CounterT)
              << " | total=" << total << '\n';
    return ms;
}

int main() {
    std::cout << "kLineSize = " << kLineSize << " bytes\n";
    const double bad_ms = run_benchmark<BadCounter>("False Sharing (Bad)");
    const double good_ms = run_benchmark<GoodCounter>("Cache-Aligned (Good)");
    std::cout << "속도 향상: " << std::fixed << std::setprecision(2)
              << (bad_ms / good_ms) << "x\n";
}
```

#### 실행 결과 예시 (4코어 이상 x86-64 Linux, `-O3`)

```text
kLineSize = 64 bytes
False Sharing (Bad)        | 소요:   892.41 ms | sizeof=8  | total=200000000
Cache-Aligned (Good)       | 소요:   194.12 ms | sizeof=64 | total=200000000
속도 향상: 4.60x
```

`BadCounter`는 8바이트 크기로 4개가 모두 한 64바이트 캐시 라인 안에 들어간다. 반면 `GoodCounter`는 64바이트 정렬로 각 카운터가 서로 다른 캐시 라인에 배치되어 캐시 핑퐁이 사라진다.

> [!TIP]
> 위 예제에서도 더 빠른 방법이 있다. 루프 안에서 `std::atomic::fetch_add`를 매번 수행하면 `lock xadd` 같은 원자적 명령의 비용이 여전히 남는다. **스레드 로컬 일반 변수(`std::uint64_t local = 0;`)로 합산한 뒤 루프 종료 시 단 한 번만 원자 변수에 반영**하면 `GoodCounter`보다도 10배 이상 빨라진다. 캐시 정렬 전에 먼저 **공유 쓰기 횟수 자체를 줄이는 것**이 최우선이다.

---

## 16.4 동적 할당과 C++17 Over-aligned Allocation

`struct alignas(64) Node { ... };`처럼 기본 정렬(`alignof(std::max_align_t)`, 보통 16바이트)보다 큰 정렬을 요구하는 타입을 `new`나 `std::vector`에 담을 때는 어떨까?

- **C++17 이전**: `operator new`가 64바이트 정렬을 보장하지 않아 정의되지 않은 동작(UB)이 발생할 수 있었고, `posix_memalign`이나 `_aligned_malloc`을 수동 호출해야 했다.
- **C++17 이후**: **Over-aligned Allocation**이 표준으로 지원되어 `new Node()`와 `std::vector<Node>` 모두 `alignof(Node)`에 맞춘 정렬된 `operator new(size, std::align_val_t)`를 자동으로 호출한다.

단, `std::atomic<T>` 멤버를 가진 구조체에 `alignas(64)`를 적용할 때 `sizeof`가 의도한 배수인지 `static_assert`로 검증하는 습관이 좋다.

```cpp
struct alignas(64) WorkerSlot {
    std::atomic<std::uint64_t> jobs_done{0};
    std::atomic<std::uint64_t> jobs_stolen{0};
};
static_assert(alignof(WorkerSlot) == 64);
static_assert(sizeof(WorkerSlot) == 64);
```

---

## 16.5 자료구조 설계: AoS vs SoA와 공간 지역성

캐시 최적화는 False Sharing 제거뿐만 아니라 **필요한 데이터를 좁은 영역에 촘촘히 채우는 것(공간 지역성)**도 중요하다.

- **AoS (Array of Structures)**: 객체 하나에 모든 필드를 묶고 배열로 나열한다. 한 객체의 모든 필드를 함께 다룰 때 유리하다.
- **SoA (Structure of Arrays)**: 필드별로 별도의 연속 배열을 둔다. 병렬 루프에서 일부 필드만 대량으로 갱신하거나 SIMD 벡터화를 적용할 때 캐시 효율이 극대화된다.

```cpp
#include <cstddef>
#include <vector>

// AoS: 위치만 업데이트해도 velocity, health, flags까지 캐시 라인에 실려 옴
struct ParticleAoS {
    float x, y, z;
    float vx, vy, vz;
    float mass;
    int   state;
};

// SoA: x/y/z 업데이트 시 필요한 데이터만 연속적으로 캐시에 적재 (SIMD/프리페치 친화적)
struct ParticlesSoA {
    std::vector<float> x, y, z;
    std::vector<float> vx, vy, vz;
    std::vector<float> mass;
    std::vector<int>   state;

    void resize(std::size_t n) {
        x.resize(n);  y.resize(n);  z.resize(n);
        vx.resize(n); vy.resize(n); vz.resize(n);
        mass.resize(n);
        state.resize(n);
    }
};
```

또한 구조체 내부에서 **자주 함께 읽히는 필드(Hot)**와 **거의 바뀌지 않거나 드물게 쓰이는 필드(Cold)**를 분리하면 캐시 오염을 줄일 수 있다.

### SPSC 큐에서의 읽기/쓰기 인덱스 분리

10장·12장에서 다룬 락프리 큐(링 버퍼)는 False Sharing이 발생하기 가장 쉬운 자료구조다. 생산자만 쓰는 `head_`와 소비자만 쓰는 `tail_`이 인접하면 매번 캐시 라인이 핑퐁된다.

```cpp
#include <atomic>
#include <cstddef>
#include <vector>

template <typename T>
class CacheFriendlySPSC {
public:
    explicit CacheFriendlySPSC(std::size_t capacity_pow2)
        : buffer_(capacity_pow2), mask_(capacity_pow2 - 1) {}

    bool try_push(const T& item) {
        const std::size_t head = head_.load(std::memory_order_relaxed);
        const std::size_t next = (head + 1) & mask_;
        // cached_tail_가 가득 찬 것처럼 보일 때만 원격 tail_을 acquire 로드
        if (next == cached_tail_) {
            cached_tail_ = tail_.load(std::memory_order_acquire);
            if (next == cached_tail_) {
                return false; // full
            }
        }
        buffer_[head] = item;
        head_.store(next, std::memory_order_release);
        return true;
    }

    bool try_pop(T& out) {
        const std::size_t tail = tail_.load(std::memory_order_relaxed);
        if (tail == cached_head_) {
            cached_head_ = head_.load(std::memory_order_acquire);
            if (tail == cached_head_) {
                return false; // empty
            }
        }
        out = buffer_[tail];
        tail_.store((tail + 1) & mask_, std::memory_order_release);
        return true;
    }

private:
    std::vector<T> buffer_;
    const std::size_t mask_;

    // 생산자 전용 캐시 라인
    alignas(64) std::atomic<std::size_t> head_{0};
    std::size_t cached_tail_{0};

    // 소비자 전용 캐시 라인
    alignas(64) std::atomic<std::size_t> tail_{0};
    std::size_t cached_head_{0};
};
```

여기에는 두 가지 핵심 최적화가 함께 들어가 있다.
1. `head_`와 `cached_tail_`을 하나의 64바이트 라인에, `tail_`과 `cached_head_`를 다른 64바이트 라인에 격리해 **False Sharing을 제거**했다.
2. **섀도우 인덱스(`cached_tail_`, `cached_head_`)**를 두어 상대방 코어의 캐시 라인을 매번 읽지 않고, 버퍼가 비거나 찼을 때만 원격 원자 변수를 읽도록 **True Sharing 트래픽을 줄였다**.

---

## 16.6 CPU 프리페처와 스트라이드 접근

현대 CPU의 하드웨어 프리페처(Hardware Prefetcher)는 순차적(`stride = 1`) 또는 일정한 작은 간격의 메모리 접근 패턴을 감지해 다음 캐시 라인을 미리 L1/L2로 가져온다.

- **프리페처 친화적**: `std::vector`, 평탄화된 2차원 배열(`row * width + col` 순서 순회)
- **프리페처 비친화적**: 포인터 체이싱(`std::list`, 트리 노드), 열 우선(column-major) 순회, 무작위 해시 테이블 점프

실무에서는 수동 `__builtin_prefetch`를 남용하기보다, **데이터를 연속 메모리에 배치해 하드웨어 프리페처가 스스로 잘 동작하게 만드는 것**이 더 안정적이고 이식성이 높다.

---

## 16.7 NUMA(Non-Uniform Memory Access) 인식

멀티 소켓 서버에서는 CPU 소켓마다 자신의 로컬 DRAM 컨트롤러가 붙어 있다. 다른 소켓의 메모리에 접근할 때는 인터커넥트(UPI/Infinity Fabric 등)를 거쳐야 하므로 지연 시간이 1.5배~3배까지 증가하고 대역폭이 제한된다.

실무 원칙은 다음과 같다.
1. **First-Touch 정책 이해**: Linux는 `malloc`/`new` 시점이 아니라 **해당 메모리 페이지에 처음으로 쓰는 시점**에 스레드가 실행 중인 NUMA 노드에 물리 페이지를 할당한다. 병렬 초기화 루프를 돌리면 각 스레드가 담당할 데이터가 자연스럽게 자신의 로컬 노드에 배치된다.
2. **스레드 어피니티(Affinity) 고정**: 지연 시간에 민감한 워커 스레드는 특정 코어에 고정(`pthread_setaffinity_np`, Windows `SetThreadAffinityMask`)해 OS 스케줄러의 코어 이주로 인한 L1/L2 캐시 손실을 방지한다.
3. **실행 시 제어**: 코드 수정 전 `numactl --cpunodebind=0 --membind=0 ./app` 또는 `taskset -c 0-7 ./app`으로 영향을 먼저 측정한다.

---

## 16.8 성능 분석 도구로 False Sharing 진단하기

추측으로 패딩을 남발하면 메모리 사용량만 늘고 오히려 캐시 용량이 낭비된다. 반드시 프로파일러로 측정하라.

```bash
# 1) 기본 캐시 미스 및 IPC 확인 (Linux perf)
perf stat -e cycles,instructions,cache-references,cache-misses,L1-dcache-load-misses ./bench

# 2) 캐시 라인 경합(False Sharing) 정밀 추적 (perf c2c)
perf c2c record -g ./bench
perf c2c report --stdio
```

`perf c2c report` 결과에서 `HITM`(Hit Modified) 비율이 높은 캐시 라인 오프셋이 발견된다면, 바로 그 주소 주변에 True Sharing 또는 False Sharing이 발생하고 있다는 결정적인 증거다.

> [!NOTE]
> **Windows / macOS 대안**
> - **Windows**: Intel VTune Profiler(Memory Access / Microarchitecture Exploration) 또는 Windows Performance Analyzer(WPA).
> - **macOS**: Xcode Instruments의 `Counters` / `Time Profiler` 템플릿.

---

## 16.9 흔한 실수와 모범 사례

| 실수 | 권장 모범 사례 |
|---|---|
| 모든 구조체에 습관적으로 `alignas(64)` 적용 | 서로 다른 스레드가 **자주 쓰는** 공유 핫 필드에만 선택적으로 적용 (읽기 전용 데이터는 패딩 불필요) |
| False Sharing만 고치고 `atomic::fetch_add`는 루프 내 유지 | 스레드 로컬 변수로 집계 후 루프 밖에서 한 번만 병합 |
| `std::hardware_destructive_interference_size`를 ABI 경계에 노출 | 외부 공개 헤더에는 고정 정렬값(`64` 등)을 사용하거나 PImpl로 숨김 |
| 측정 없이 패딩 추가 | `perf stat`, `perf c2c` 또는 마이크로 벤치마크로 전후 비교 |

---

## 요약

- CPU는 메모리를 **캐시 라인(보통 64바이트)** 단위로 주고받으며, MESI 프로토콜로 일관성을 유지한다.
- **False Sharing**은 서로 다른 변수가 같은 캐시 라인에 있어 발생하는 캐시 라인 핑퐁 현상이며, `alignas(std::hardware_destructive_interference_size)`(또는 이식성 상수 `kCacheLineSize`)로 격리해 제거할 수 있다.
- 공유 원자 변수를 루프 안에서 자주 갱신하기 전에, **스레드 로컬 집계**나 **섀도우 인덱스**로 공유 쓰기 횟수 자체를 줄이는 것이 더 근본적인 최적화다.
- **SoA 레이아웃**, **Hot/Cold 필드 분리**, **First-Touch 초기화**, **perf c2c 진단**을 결합해 멀티코어 확장성을 극대화한다.

---

## 연습문제

1. **False Sharing 측정**: 이 장의 `false_sharing_bench.cpp`에 스레드 로컬 변수(`std::uint64_t local = 0;`)로 집계한 뒤 마지막에 한 번만 `fetch_add`하는 `LocalAccumCounter` 버전을 추가하고, `BadCounter`, `GoodCounter`, `LocalAccumCounter`의 실행 시간을 스레드 1, 2, 4, 8개에서 비교해 보라.
2. **SPSC 큐 최적화 검증**: `CacheFriendlySPSC`에서 `alignas(64)`와 섀도우 인덱스(`cached_tail_`, `cached_head_`)를 제거한 버전과 있는 버전을 만들어 1,000만 개의 정수 메시지를 전송하는 처리량(ops/sec) 차이를 측정하라.
3. **AoS vs SoA 벤치마크**: 입자 100만 개에 대해 위치(`x += vx * dt; y += vy * dt; z += vz * dt;`)를 100회 갱신하는 병렬 루프를 AoS와 SoA로 각각 작성하고 실행 시간 및 `perf stat`의 `L1-dcache-load-misses`를 비교하라.
4. **패딩 낭비 분석**: 읽기 전용 설정(Config) 구조체에 `alignas(64)`를 필드마다 붙인 경우와 붙이지 않은 경우를 여러 스레드에서 동시에 읽을 때 성능 차이가 있는지 확인하고, 왜 **읽기 전용 공유**에서는 False Sharing이 발생하지 않는지 MESI 상태로 설명하라.

---

[◀ 이전: 15장. 코루틴 기반 비동기 I/O와 제너레이터](ch15-코루틴기반비동기I_O와제너레이터.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, TSan과 테스트 전략 ▶](ch17-디버깅_TSan과테스트전략.md)
