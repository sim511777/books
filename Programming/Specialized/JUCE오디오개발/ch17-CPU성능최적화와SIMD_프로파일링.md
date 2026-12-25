# 17장. CPU 성능 최적화와 SIMD, 프로파일링

[◀ 이전: 16장. VST3, AU, Standalone 빌드와 검증](ch16-VST3_AU_Standalone빌드와검증.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 신스 및 이펙트 VST3 플러그인 프로젝트 ▶](ch18-실전신스및이펙트VST3플러그인프로젝트.md)

---

오디오 플러그인은 일반 소프트웨어와 달리 **엄격한 실시간 마감 시간(real-time deadline)**을 가집니다. 샘플레이트가 `48,000 Hz`이고 오디오 버퍼 크기가 `128 samples`라면, `processBlock()`은 단 **`2.67 ms`** 안에 모든 신스 보이스, 필터, 딜레이, 리버브 연산을 끝내야 합니다. 이 마감 시간을 단 한 번이라도 넘기면 **팝/클릭 노이즈(buffer underrun / XRun)**가 발생합니다.

이 장에서는 JUCE 8과 C++20 환경에서 오디오 CPU 사용량을 극적으로 줄이는 핵심 기법인 **데노멀(Denormals) 차단**, **`FloatVectorOperations`와 `juce::dsp::SIMDRegister`를 이용한 SIMD 벡터화**, **캐시 친화적 구조와 DSP 근사 연산**, 그리고 **프로파일링 기반 병목 측정 방법**을 실전 코드로 익힙니다.

---

## 17.1 실시간 오디오 마감 시간 계산하기

버퍼 크기와 샘플레이트에 따른 `processBlock()`의 최대 허용 시간은 다음과 같습니다.

$$\text{Deadline (ms)} = \frac{\text{Buffer Size}}{\text{Sample Rate}} \times 1000$$

| 샘플레이트 | 버퍼 크기 | 마감 시간 | 권장 목표 (단일 플러그인) |
| --- | --- | --- | --- |
| 44.1 kHz | 64 samples | 1.45 ms | < 0.15 ms (10% 미만) |
| 48 kHz | 128 samples | 2.67 ms | < 0.25 ms (10% 미만) |
| 48 kHz | 256 samples | 5.33 ms | < 0.50 ms (10% 미만) |
| 96 kHz | 64 samples | 0.67 ms | < 0.07 ms (10% 미만) |

사용자의 DAW에는 수십 개의 플러그인과 가상 악기가 동시에 올라가므로, 하나의 이펙트는 보통 CPU 코어 예산의 **1~5%**, 무거운 폴리포닉 신스도 **5~15%** 이내를 목표로 설계해야 합니다.

> **최적화의 제1원칙**
> 추측으로 최적화하지 마세요. 먼저 **Release 빌드에서 프로파일러로 병목 지점을 측정**하고, 전체 시간의 80%를 잡아먹는 상위 1~2개 핫 루프(hot loop)에 집중합니다.

---

## 17.2 데노멀(Denormals) 방지: 무음에서 CPU가 폭주하는 이유

리버브, IIR 필터, 딜레이 피드백 루프에 오디오 입력이 멈추면 출력 값이 $10^{-10}$, $10^{-25}$, $10^{-38}$처럼 점점 0에 가까워집니다. 이때 IEEE 754 부동소수점의 **데노멀(Denormal / Subnormal)** 영역(단정밀도 `float` 기준 약 `1.175e-38` 이하)에 진입하면, CPU가 하드웨어 고속 경로 대신 **마이크로코드 예외 처리 경로**를 타면서 연산 속도가 **10배~100배 느려질 수 있습니다**.

JUCE는 이를 한 줄로 차단하는 `juce::ScopedNoDenormals`를 제공합니다.

```cpp
void SynthForgeAudioProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                             juce::MidiBuffer& midiMessages)
{
    // 현재 스레드(오디오 스레드)의 FTZ(Flush-To-Zero) / DAZ(Denormals-Are-Zero) 플래그 활성화
    juce::ScopedNoDenormals noDenormals;

    auto totalNumInputChannels  = getTotalNumInputChannels();
    auto totalNumOutputChannels = getTotalNumOutputChannels();

    for (auto i = totalNumInputChannels; i < totalNumOutputChannels; ++i)
        buffer.clear (i, 0, buffer.getNumSamples());

    // ... DSP 처리 ...
}
```

### 동작 원리
- **x86/x64 (SSE/AVX)**: `MXCSR` 레지스터의 `FTZ`와 `DAZ` 비트를 켭니다.
- **ARM64 (Apple Silicon 등)**: `FPCR` 레지스터의 `FZ`(Flush-to-Zero) 비트를 켭니다.
- RAII 객체이므로 `processBlock()`이 끝나면 이전 CPU 레지스터 상태를 자동으로 복원합니다.

> **주의**
> `ScopedNoDenormals`는 반드시 **실시간 스레드 함수 최상단**에 두어야 하며, 필터 내부에서도 피드백 신호가 극단적으로 작아질 때 `1.0e-18f` 미만이면 `0.0f`로 플러시하는 보조 방어를 두는 것도 좋습니다.

---

## 17.3 `juce::FloatVectorOperations`로 손쉬운 SIMD 최적화

직접 어셈블리나 인트린식(`_mm_add_ps`, `vaddq_f32`)을 쓰지 않아도, **`juce::FloatVectorOperations`**를 사용하면 런타임에 CPU가 지원하는 최적의 SIMD 명령어(SSE, AVX, ARM NEON)로 버퍼 연산을 자동 가속합니다.

### 비효율적인 스칼라 루프 vs SIMD 벡터 연산

```cpp
// 느린 예: 단순 스칼라 루프 (복잡한 수식이나 alias 가능성 시 컴파일러 자동 벡터화 실패 가능)
void applyGainAndMixScalar (float* dest, const float* src, float gain, int numSamples) noexcept
{
    for (int i = 0; i < numSamples; ++i)
        dest[i] += src[i] * gain;
}

// 빠른 예: JUCE FloatVectorOperations (내부적으로 NEON / SSE / AVX 최적화)
void applyGainAndMixSimd (float* dest, const float* src, float gain, int numSamples) noexcept
{
    juce::FloatVectorOperations::addWithMultiply (dest, src, gain, numSamples);
}
```

자주 쓰이는 `FloatVectorOperations` 함수들입니다.

| 함수 | 수행 연산 | 활용 예 |
| --- | --- | --- |
| `clear (dest, n)` | `dest[i] = 0.0f` | 버퍼 초기화 |
| `copy (dest, src, n)` | `dest[i] = src[i]` | 드라이(Dry) 신호 백업 |
| `multiply (dest, gain, n)` | `dest[i] *= gain` | 게인 조절, 엔벨로프 적용 |
| `add (dest, src, n)` | `dest[i] += src[i]` | 버스 믹싱, Wet/Dry 합산 |
| `addWithMultiply (dest, src, g, n)` | `dest[i] += src[i] * g` | Send/Return 이펙트 믹스 |
| `clip (dest, src, min, max, n)` | `clamp(src[i], min, max)` | 하드 클리핑 / 리미터 보호 |
| `findMinAndMax (src, n)` | 최소/최대값 탐색 | 피크 미터 측정 |

> **팁: `juce::FloatVectorOperations::disableDenormalisedNumberSupport()`**
> `ScopedNoDenormals`와 같은 역할을 전역/함수 단위로 수행할 수도 있습니다. 버퍼 크기가 수십 샘플 이상일 때 `FloatVectorOperations`의 이득이 극대화됩니다.

---

## 17.4 `juce::dsp::SIMDRegister`로 병렬 보이스/채널 처리하기

`FloatVectorOperations`가 단일 버퍼의 선형 연산에 강하다면, **`juce::dsp::SIMDRegister<float>`**는 4개의 `float`(SSE/NEON 128비트) 또는 8개의 `float`(AVX 256비트)를 **하나의 레지스터 변수처럼 다루어** 4개 신스 보이스나 스테레오/쿼드 채널을 동시에 처리할 때 탁월합니다.

아래는 4개의 채널(또는 4개의 보이스)에 소프트 클리핑과 게인을 한 번의 SIMD 명령어로 적용하는 예시입니다.

```cpp
#include <juce_dsp/juce_dsp.h>

class SimdSoftClipper
{
public:
    using Vec = juce::dsp::SIMDRegister<float>;
    static constexpr size_t lanes = Vec::size(); // SSE/NEON에서 4, AVX에서 8

    void processBlockInterleaved (float* interleavedSamples,
                                  size_t numFrames,
                                  float driveGain) noexcept
    {
        const auto drive = Vec::expand (driveGain);
        const auto limit = Vec::expand (1.0f);
        const auto negLimit = Vec::expand (-1.0f);
        const auto oneThird = Vec::expand (1.0f / 3.0f);

        for (size_t i = 0; i < numFrames; ++i)
        {
            // 반드시 16바이트(또는 32바이트) 정렬된 버퍼에서 fromRawArray 사용
            auto* ptr = interleavedSamples + i * lanes;
            auto x = Vec::fromRawArray (ptr) * drive;

            // 3차 다항식 기반 빠른 소프트 클리퍼: f(x) = x - x^3 / 3 (구간 [-1, 1])
            x = Vec::min (Vec::max (x, negLimit), limit);
            const auto y = x - (x * x * x) * oneThird;

            y.copyToRawArray (ptr);
        }
    }
};
```

> **주의 (메모리 정렬)**
> `SIMDRegister<float>::fromRawArray()`는 플랫폼에 따라 **16바이트(SSE/NEON) 또는 32바이트(AVX) 메모리 정렬**을 요구합니다. `alignas(32)` 또는 `juce::HeapBlock`을 사용하거나, 정렬이 보장되지 않은 외부 포인터라면 `copyToRawArray` 대신 일반 배열과 `fromNative()`/로드 헬퍼를 통해 안전하게 처리해야 합니다.

### 폴리포닉 신스에서 SIMD를 극대화하는 구조: SoA (Structure of Arrays)

보이스를 객체 배열(`Voice voices[16]`)로 두는 **AoS(Array of Structures)** 구조는 한 번에 하나의 보이스만 계산하므로 CPU 캐시 효율과 SIMD 활용도가 떨어집니다. 반대로 상태 변수를 종류별 배열로 묶는 **SoA(Structure of Arrays)** 구조는 SIMD 레지스터에 4개 보이스의 `phase`, `increment`, `cutoff`를 한 번에 적재해 4배에 가까운 처리량을 낼 수 있습니다.

```cpp
// AoS: 보이스별 객체 (직관적이지만 SIMD 병렬화 불리)
struct VoiceAoS { float phase; float inc; float amp; };
VoiceAoS voices[4];

// SoA: 4개 보이스를 SIMD 레지스터 단위로 병렬 배치 (캐시 & SIMD 친화적)
struct VoiceGroupSoA
{
    juce::dsp::SIMDRegister<float> phase;
    juce::dsp::SIMDRegister<float> inc;
    juce::dsp::SIMDRegister<float> amp;
};
```

---

## 17.5 핫 루프 최적화 기법: 분기 제거와 고속 근사

오디오의 샘플 단위 루프(`for (int s = 0; s < numSamples; ++s)`) 안에서는 작은 오버헤드도 `48,000 * 채널 수 * 보이스 수`만큼 증폭됩니다.

1. **루프 불변 값 호이스팅(Hoisting)**: `std::sin`, `std::pow`, `std::exp`로 계산하는 필터 계수나 `dB -> gain` 변환은 샘플마다 하지 말고 **블록 단위 또는 제어 레이트(예: 32샘플마다)**로 계산합니다.
2. **가상 함수(virtual) 호출 제거**: 샘플당 1회씩 가상 함수를 호출하면 인라이닝이 막힙니다. `processBlock(buffer)` 같은 블록 단위 인터페이스에만 가상 함수를 사용하세요.
3. **고속 근사 함수 활용**: `std::tanh(x)`는 정확하지만 무겁습니다. 웨이브쉐이퍼나 아날로그 새추레이션에서는 Padé 근사를 자주 사용합니다.

```cpp
// 빠른 tanh(x) 근사 (|x| <= 3 구간에서 매우 정확하며 분기/초월함수 호출 없음)
inline float fastTanh (float x) noexcept
{
    const float clamped = juce::jlimit (-3.0f, 3.0f, x);
    const float x2 = clamped * clamped;
    return clamped * (27.0f + x2) / (27.0f + 9.0f * x2);
}
```

4. **스레드 안전 & 분기 없는 바이패스/뮤트**: `if (isMuted)` 같은 분기가 예측 실패를 일으킨다면, 블록 진입 시점에 한 번만 검사하고 전체 루프를 스킵(`return`)하거나 `FloatVectorOperations::clear()`를 수행합니다.

---

## 17.6 실전 프로파일링: 병목을 눈으로 확인하기

### 플랫폼별 추천 프로파일러

| OS | 추천 도구 | 강점 |
| --- | --- | --- |
| **Windows** | Visual Studio Profiler, Intel VTune, **Tracy** | 함수별 샘플링 CPU%, 캐시 미스, SIMD 명령어 비율 확인 |
| **macOS** | Xcode **Instruments (Time Profiler)**, **Tracy** | Apple Silicon 콜스택 및 스레드 스케줄링 정밀 분석 |
| **Linux** | `perf record / report`, Hotspot, **Tracy** | 커널/캐시/분기 예측 실패 카운터 직접 측정 |
| **크로스플랫폼** | **Tracy Profiler** | 실시간 프레임 단위 타임라인, 오디오 스레드 스파이크 추적 |

### 가벼운 내부 CPU 사용률 측정기 (오디오 스레드용)

플러그인 개발 중 `processBlock()`이 마감 시간의 몇 %를 쓰는지 실시간으로 보고 싶다면, `std::atomic<float>`로 지수 이동 평균(EMA)을 기록해 UI에서 표시할 수 있습니다. (락·할당 없음!)

```cpp
class AudioCpuMeter
{
public:
    void prepare (double sampleRate) noexcept
    {
        invSampleRate = (sampleRate > 0.0) ? (1.0 / sampleRate) : (1.0 / 48000.0);
    }

    struct Scope
    {
        AudioCpuMeter& meter;
        int numSamples;
        double startTicks;

        Scope (AudioCpuMeter& m, int n) noexcept
            : meter (m), numSamples (n), startTicks (juce::Time::getHighResolutionTicks()) {}

        ~Scope() noexcept
        {
            const double elapsedSec = juce::Time::highResolutionTicksToSeconds (
                juce::Time::getHighResolutionTicks() - startTicks);
            const double budgetSec = static_cast<double> (numSamples) * meter.invSampleRate;
            if (budgetSec > 0.0)
            {
                const float instantLoad = static_cast<float> (elapsedSec / budgetSec);
                const float prev = meter.load.load (std::memory_order_relaxed);
                meter.load.store (prev * 0.9f + instantLoad * 0.1f, std::memory_order_relaxed);
            }
        }
    };

    float getLoadPercent() const noexcept
    {
        return load.load (std::memory_order_relaxed) * 100.0f;
    }

private:
    double invSampleRate { 1.0 / 48000.0 };
    std::atomic<float> load { 0.0f };
};
```

`processBlock()` 상단에 `AudioCpuMeter::Scope cpuScope (cpuMeter, buffer.getNumSamples());`만 추가하면 UI 타이머에서 `cpuMeter.getLoadPercent()`를 읽어 CPU 부하를 즉시 확인할 수 있습니다.

> **주의 (실제 릴리스 빌드에서 프로파일링)**
> Debug 빌드의 프로파일 결과는 실제 성능과 전혀 다릅니다. 반드시 **RelWithDebInfo** (최적화 O2/O3 + 디버그 심볼 유지)로 빌드해 함수명과 줄 번호를 유지한 채 측정하세요.

---

## 17.7 오디오 성능 최적화 체크리스트

- [ ] `processBlock()` 최상단에 `juce::ScopedNoDenormals`가 있는가?
- [ ] Release 빌드 시 `LTO(Link Time Optimization)`(`juce::juce_recommended_lto_flags`)가 켜져 있는가?
- [ ] 샘플 루프 안에 `new`/`delete`, `std::vector::push_back`, `juce::String` 생성, `std::mutex` 잠금이 없는가?
- [ ] 단순 버퍼 연산(`clear`, `copy`, `add`, `multiply`)에 `juce::FloatVectorOperations`를 사용했는가?
- [ ] 필터 계수 계산이나 `std::pow`, `std::exp` 호출을 샘플 루프 바깥(또는 제어 레이트)으로 옮겼는가?
- [ ] 128 samples / 48kHz 조건에서 프로파일링하여 상위 병목 함수를 확인했는가?

---

## 요약

- 실시간 오디오 마감 시간은 `BufferSize / SampleRate * 1000 ms`이며, 단일 플러그인은 이 시간의 소수 퍼센트만 사용해야 DAW 전체가 안정적입니다.
- **`juce::ScopedNoDenormals`**는 무음 구간의 필터/리버브 데노멀 폭주를 하드웨어 레지스터 수준에서 즉시 차단합니다.
- **`juce::FloatVectorOperations`**는 버퍼 단위 선형 연산을, **`juce::dsp::SIMDRegister<float>`**는 다중 보이스/채널 병렬 DSP를 손쉽게 SIMD로 가속합니다.
- 샘플 루프 안의 가상 함수, 초월함수(`tanh`, `pow`), 메모리 할당을 제거하고 **RelWithDebInfo** 빌드에서 프로파일러(Instruments, VS Profiler, Tracy)로 병목을 검증하세요.

---

## 연습문제

1. `processBlock()`에서 1,000,000 샘플 규모의 버퍼 게인/믹스 연산을 일반 스칼라 루프와 `juce::FloatVectorOperations::addWithMultiply()`로 각각 측정하여 실행 시간 차이를 비교해 보세요.
2. `SimdSoftClipper`에 `fastTanh()` 기반 웨이브쉐이퍼를 추가하고, `RelWithDebInfo` 빌드에서 `std::tanh()` 대비 CPU 사용률이 얼마나 줄어드는지 `AudioCpuMeter`로 측정해 보세요.
3. 피드백이 있는 IIR 로우패스 필터에서 `ScopedNoDenormals`를 제거한 뒤 무음을 길게 입력했을 때와, 유지했을 때의 CPU 부하 변화를 비교해 보세요.
4. `AoS` 구조의 4보이스 사인파 신스를 `SoA + SIMDRegister<float>` 구조로 리팩터링하고 출력을 비교해 보세요.

---

[◀ 이전: 16장. VST3, AU, Standalone 빌드와 검증](ch16-VST3_AU_Standalone빌드와검증.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 신스 및 이펙트 VST3 플러그인 프로젝트 ▶](ch18-실전신스및이펙트VST3플러그인프로젝트.md)
