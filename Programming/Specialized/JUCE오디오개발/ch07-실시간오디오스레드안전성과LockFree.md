# 7장. 실시간 오디오 스레드 안전성과 Lock-Free

[◀ 이전: 6장. 오디오 장치 관리와 AudioAppComponent](ch06-오디오장치관리와AudioAppComponent.md) | [📖 목차](00-목차.md) | [다음: 8장. AudioProcessor와 오디오 플러그인 아키텍처 ▶](ch08-AudioProcessor와오디오플러그인아키텍처.md)

---

일반 소프트웨어에서 "가끔 2ms 늦어지는 것"은 아무도 눈치채지 못하지만, 실시간 오디오 소프트웨어에서 **2ms의 지연은 곧바로 틱·팝·드롭아웃(Audio Glitch)**으로 들립니다. 48 kHz / 128 샘플 버퍼 환경에서는 단 **2.67ms**마다 오디오 스레드가 버퍼를 완벽히 채워 반환해야 합니다. 이 장에서는 실시간 오디오 스레드의 절대 규칙과 `std::atomic`, `juce::AbstractFifo`, 스냅샷(Double Buffering) 같은 락프리(Lock-Free) 통신 기법을 체계적으로 다룹니다.

## 7.1 실시간 오디오 스레드의 절대 금기

오디오 콜백(`getNextAudioBlock`, `processBlock`, `audioDeviceIOCallbackWithContext`) 내부에서는 **실행 시간의 상한을 보장할 수 없는 모든 연산**을 금지합니다.

| 금지 항목 | 구체적인 예 | 위험 이유 |
| --- | --- | --- |
| 힙 메모리 할당/해제 | `new`, `delete`, `std::vector::push_back`, `juce::String` 생성, `std::function` 재할당 | 전역 힙 뮤텍스 경합, OS 페이지 폴트 |
| 블로킹 락(Lock) | `std::mutex::lock()`, `juce::CriticalSection`, `MessageManagerLock` | **우선순위 역전(Priority Inversion)** 으로 오디오 정지 |
| 파일/네트워크 I/O | `std::ifstream`, `DBG()`/`std::cout`, 로그 기록, 소켓 통신 | 디스크/터미널 지연이 수십 ms 이상 발생 가능 |
| 시스템 콜/대기 | `sleep()`, `WaitableEvent::wait()`, 스레드 생성 | OS 스케줄러에 의해 제어권 박탈 |
| Objective-C/GUI 호출 | `repaint()`, `setText()`, `callAsync()` | 내부 락 및 메시지 큐 할당 유발 |

> [!WARNING]
> 특히 `DBG()`나 `std::cout`은 디버그 중에 무심코 오디오 콜백 안에 넣기 쉽지만, 콘솔 출력 자체가 I/O 블로킹이므로 즉시 글리치를 유발합니다. 실시간 콜백의 상태를 관찰할 때는 `std::atomic` 카운터에 기록하고 메시지 스레드의 타이머에서 출력하세요.

### 실시간 스레드에 허용되는 안전한 연산

- `prepareToPlay()`에서 미리 할당해 둔 고정 버퍼(`AudioBuffer`, `std::vector`, `std::array`) 읽기·쓰기
- 스택 변수와 기본 산술/SIMD 연산
- `std::atomic` 중 **lock-free임이 보장된 타입** (`is_always_lock_free == true`)의 `load`/`store`
- `juce::AbstractFifo`를 이용한 단일 생산자-단일 소비자(SPSC) 링 버퍼 읽기·쓰기

---

## 7.2 우선순위 역전(Priority Inversion) 이해하기

오디오 스레드는 OS에서 매우 높은 실시간 우선순위를 가집니다. 만약 낮은 우선순위의 메시지 스레드가 뮤텍스를 잡은 상태에서 OS 스케줄러에 의해 선점(Preempt)되고, 이어서 높은 우선순위의 오디오 스레드가 같은 뮤텍스를 기다리면 어떻게 될까요?

```mermaid
sequenceDiagram
    participant L as 메시지 스레드 (낮은 우선순위)
    participant M as 일반 백그라운드 스레드 (중간 우선순위)
    participant H as 오디오 스레드 (실시간 우선순위)
    L->>L: mutex.lock() 획득
    M->>L: 선점하여 실행
    H->>H: 오디오 콜백 진입
    H--xL: mutex.lock() 대기 (블록됨!)
    Note over H: 중간 우선순위 작업이 끝날 때까지 드롭아웃 발생
```

이것이 **우선순위 역전**입니다. 오디오 스레드에서는 `try_lock()`조차 신중히 써야 하며, 가장 깔끔한 해법은 **데이터 구조를 락프리(Lock-Free)로 설계하는 것**입니다.

---

## 7.3 `std::atomic`과 메모리 오더링(Memory Ordering)

단일 스칼라 값(게인, 컷오프 주파수, 바이패스 플래그, 피크 레벨 등)을 스레드 간에 공유할 때는 `std::atomic`이 가장 간단하고 빠릅니다.

### 메모리 오더링 실전 선택표

| 오더링 | 보장하는 것 | 오디오 프로그래밍 용도 |
| --- | --- | --- |
| `memory_order_relaxed` | 해당 변수 자체의 원자성만 보장 | 독립된 파라미터(`gain`, `frequency`), UI용 피크 레벨 |
| `memory_order_release` / `acquire` | 쓰기 이전의 일반 메모리 쓰기들이 읽기 이후에 가시적으로 보임 | 포인터/인덱스 게시, SPSC 링 버퍼(`AbstractFifo`), 플래그 핸드오프 |
| `memory_order_seq_cst` | 전역적으로 단일 순서 보장 (기본값) | 가장 안전하지만 일부 아키텍처(ARM 등)에서 비용 증가 |

```cpp
// 컴파일 타임에 진짜 lock-free인지 검증 (C++17/20)
static_assert (std::atomic<float>::is_always_lock_free,
               "std::atomic<float> must be lock-free on this platform");
static_assert (std::atomic<bool>::is_always_lock_free,
               "std::atomic<bool> must be lock-free on this platform");
```

### 주의: 여러 개의 `atomic`은 묶음으로 원자적이지 않다

예를 들어 `std::atomic<float> x`와 `std::atomic<float> y`를 각각 따로 갱신하면, 오디오 스레드가 "새 `x`와 옛 `y`"를 동시에 읽는 순간(Tearing)이 생길 수 있습니다. 서로 일관성이 필요한 구조체는 다음 절의 **링 버퍼**나 **스냅샷 교체** 패턴을 사용해야 합니다.

---

## 7.4 `juce::AbstractFifo`로 SPSC 링 버퍼 만들기

오디오 스레드에서 UI 스레드로 **파형 샘플, FFT 데이터, MIDI 이벤트 로그** 같은 연속 데이터를 보낼 때(또는 그 반대로 보낼 때) 표준적으로 쓰는 도구가 `juce::AbstractFifo`입니다.

`AbstractFifo`는 실제 메모리 버퍼를 소유하지 않고, **읽기/쓰기 인덱스만 원자적으로 관리**하는 SPSC(Single-Producer, Single-Consumer) 인덱스 관리자입니다.

```text
   버퍼 크기 = 8
   [ 0 ][ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
          ▲ readPos          ▲ writePos
          └── 읽을 수 있는 구간 ──┘
```

### 실전 예제: 오디오 → UI 스코프용 락프리 FIFO

```cpp
// LockFreeSampleFifo.h
#pragma once
#include <JuceHeader.h>
#include <vector>

class LockFreeSampleFifo final
{
public:
    explicit LockFreeSampleFifo (int capacitySamples = 16384)
        : fifo (capacitySamples),
          buffer (static_cast<size_t> (capacitySamples), 0.0f)
    {
    }

    // 오디오 스레드(단일 생산자)에서 호출: 힙 할당 없음, 락 없음
    void push (const float* samples, int numSamples) noexcept
    {
        int start1 = 0, size1 = 0, start2 = 0, size2 = 0;
        fifo.prepareToWrite (numSamples, start1, size1, start2, size2);

        if (size1 > 0)
            std::copy_n (samples, size1, buffer.data() + start1);

        if (size2 > 0)
            std::copy_n (samples + size1, size2, buffer.data() + start2);

        fifo.finishedWrite (size1 + size2);
    }

    // 메시지 스레드(단일 소비자)에서 호출: 가능한 만큼 꺼냄
    int pop (float* destination, int maxSamples) noexcept
    {
        int start1 = 0, size1 = 0, start2 = 0, size2 = 0;
        fifo.prepareToRead (maxSamples, start1, size1, start2, size2);

        if (size1 > 0)
            std::copy_n (buffer.data() + start1, size1, destination);

        if (size2 > 0)
            std::copy_n (buffer.data() + start2, size2, destination + size1);

        fifo.finishedRead (size1 + size2);
        return size1 + size2;
    }

    int getNumReady() const noexcept { return fifo.getNumReady(); }

    void reset() noexcept { fifo.reset(); }

private:
    juce::AbstractFifo fifo;
    std::vector<float> buffer;
};
```

> [!IMPORTANT]
> `AbstractFifo`는 **반드시 생산자 스레드 1개, 소비자 스레드 1개(SPSC)** 조건에서만 안전합니다. 여러 UI 스레드가 동시에 `push()`를 호출하거나 여러 소비자가 동시에 `pop()`을 호출하면 데이터 손상이 발생합니다.

---

## 7.5 무거운 객체의 안전한 교체: 릴리즈 큐(Release Queue) 패턴

EQ 커브, 임펄스 응답(IR), 웨이브테이블 같은 큰 객체를 UI/워커 스레드에서 새로 만들어 오디오 스레드에 넘길 때 흔히 저지르는 실수는 다음과 같습니다.

```cpp
// 위험! 오디오 스레드가 이전 포인터를 아직 사용 중일 때 delete 발생
currentIR.reset (newIR);
```

이를 안전하게 처리하는 핵심 아이디어는 **오디오 스레드에서 절대 `delete`를 호출하지 않는 것**입니다.

1. 워커/메시지 스레드에서 새 객체(`newData`)를 힙에 생성하고 초기화를 끝냅니다.
2. 포인터(`std::atomic<Data*>`) 또는 SPSC FIFO를 통해 새 포인터를 오디오 스레드로 전달합니다.
3. 오디오 스레드는 블록 시작 시 새 포인터로 교체하고, **이전 포인터는 쓰레기 수거용(Release) SPSC FIFO에 넣어** 메시지 스레드로 되돌려 보냅니다.
4. 메시지 스레드의 `Timer`가 Release FIFO에서 이전 포인터를 꺼내 `delete` 합니다.

```cpp
// 개념 예시: 오디오 스레드에서는 swap과 push만 수행 (delete 절대 금지)
struct AudioData
{
    std::vector<float> wavetable;
};

// 오디오 블록 시작 시 (processBlock)
void checkForNewData() noexcept
{
    if (auto* incoming = pendingData.exchange (nullptr, std::memory_order_acq_rel))
    {
        if (activeData != nullptr)
            garbagePointerFifo.push (activeData); // 실제 해제는 UI 스레드가 담당
        activeData = incoming;
    }
}
```

이 패턴은 할당과 해제를 모두 비실시간 스레드에 가두면서, 오디오 스레드는 단 한 번의 `exchange`와 포인터 저장만으로 락 없이 새 데이터를 받아올 수 있게 합니다.

---

## 7.6 파라미터 변경 스무딩과 `ScopedNoDenormals`

실시간 오디오 안전성에서 빼놓을 수 없는 두 가지 필수 기법입니다.

### 1) `juce::ScopedNoDenormals`

IIR 필터나 리버브가 무음에 가까워지면 IEEE 754 부동소수점 **비정규화 수(Denormal Number, 예: $10^{-40}$)**가 발생해 CPU 성능이 수십 배까지 폭락할 수 있습니다. `processBlock` / `getNextAudioBlock` 최상단에 다음 한 줄을 추가하면 하드웨어 FTZ/DAZ 모드가 활성화됩니다.

```cpp
juce::ScopedNoDenormals noDenormals;
```

### 2) `juce::SmoothedValue`

UI에서 `atomic`으로 넘어온 파라미터를 샘플마다 즉시 적용하면 계단형 불연속 때문에 클릭 노이즈(Zipper Noise)가 생깁니다.

```cpp
// prepareToPlay()에서 램프 시간 설정 (예: 20ms)
smoothedGain.reset (sampleRate, 0.02);
smoothedGain.setCurrentAndTargetValue (1.0f);

// getNextAudioBlock() / processBlock()에서 목표값 갱신
smoothedGain.setTargetValue (targetGain.load (std::memory_order_relaxed));

for (int i = 0; i < numSamples; ++i)
{
    const float g = smoothedGain.getNextValue();
    // 모든 채널에 동일한 g를 적용하려면 먼저 계산해 두고 루프 안쪽에서 곱함
    for (int ch = 0; ch < numChannels; ++ch)
        buffer.getWritePointer (ch)[i] *= g;
}
```

---

## 7.7 실전 점검 체크리스트

오디오 콜백 코드를 작성한 뒤에는 다음 항목을 확인하세요.

- [ ] `processBlock` / `getNextAudioBlock` 내에 `new`, `delete`, `malloc`, `std::vector::push_back`, `juce::String` 생성이 없는가?
- [ ] 뮤텍스, `CriticalSection`, `MessageManagerLock`이 없는가?
- [ ] `DBG()`, 파일 I/O, `callAsync()`, `repaint()`가 없는가?
- [ ] `juce::ScopedNoDenormals`가 콜백 최상단에 있는가?
- [ ] 공유 `std::atomic` 타입이 모두 `is_always_lock_free`를 만족하는가?
- [ ] `AbstractFifo`가 정확히 단일 생산자-단일 소비자(SPSC) 관계로만 사용되는가?
- [ ] 파라미터 급변에 대해 `SmoothedValue`로 지퍼 노이즈를 방지했는가?

---

## 요약

- 실시간 오디오 스레드에서는 힙 할당, 락(우선순위 역전 위험), 파일/콘솔 I/O, GUI 호출을 절대 수행하면 안 됩니다.
- 단일 스칼라 값은 `std::atomic`으로, 연속 샘플/이벤트 스트림은 `juce::AbstractFifo` 기반 SPSC 링 버퍼로 안전하게 전달합니다.
- 큰 객체를 교체할 때는 릴리즈 큐 패턴을 사용해 메모리 할당과 해제를 모두 비실시간 스레드에 위임합니다.
- `ScopedNoDenormals`와 `SmoothedValue`는 실시간 오디오 코드의 기본 방어선입니다.

## 연습문제

1. 6장의 `MainComponent`에 `LockFreeSampleFifo`를 연결해, 오디오 스레드에서 출력 샘플을 `push()`하고 `Timer`가 `pop()`해 간단한 실시간 오실로스코프 파형을 그려 보세요.
2. `std::atomic<float>` 대신 `std::atomic<double>`과 `std::atomic<std::array<float, 4>>`가 현재 개발 머신에서 `is_always_lock_free`인지 `static_assert`로 테스트해 보세요.
3. `prepareToPlay()`에서 `SmoothedValue<float>`의 램프 시간을 `0.001`, `0.02`, `0.1`초로 각각 바꿔 가며 급격한 게인 변경 시 청감상 차이를 비교해 보세요.
4. 위 릴리즈 큐 패턴을 활용해, UI 버튼 클릭 시 새로운 길이의 웨이브테이블(예: 사인파 / 사각파 / 삼각파)을 오디오 스레드에 크래시 없이 교체 전달하는 미니 예제를 작성해 보세요.

---

[◀ 이전: 6장. 오디오 장치 관리와 AudioAppComponent](ch06-오디오장치관리와AudioAppComponent.md) | [📖 목차](00-목차.md) | [다음: 8장. AudioProcessor와 오디오 플러그인 아키텍처 ▶](ch08-AudioProcessor와오디오플러그인아키텍처.md)
