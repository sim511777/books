# 11장. 필터 설계와 `juce_dsp` 모듈

[◀ 이전: 10장. DSP 기초: 오실레이터와 게인/패닝](ch10-DSP기초_오실레이터와게인_패닝.md) | [📖 목차](00-목차.md) | [다음: 12장. 딜레이, 리버브, 다이나믹스 이펙트 ▶](ch12-딜레이_리버브_다이나믹스이펙트.md)

---

오실레이터가 소리의 원석이라면, **필터(Filter)**는 불필요한 주파수 대역을 깎아내거나 강조하여 악기의 음색을 조각하는 핵심 도구입니다. 또한 이퀄라이저(EQ), 신시사이저, 디에서(De-esser), 스피커 시뮬레이션 등 거의 모든 오디오 플러그인에 빠짐없이 들어갑니다.

이 장에서는 현대 JUCE 8의 표준 DSP 프레임워크인 `juce_dsp` 모듈의 핵심 구조(`ProcessSpec`, `AudioBlock`, `ProcessContextReplacing`, `ProcessorChain`)를 익히고, 실전에서 가장 널리 쓰이는 `IIR::Filter`와 `StateVariableTPTFilter`의 차이 및 구현 방법을 살펴봅니다.

## 11.1 디지털 필터의 핵심 개념

| 필터 타입 | 동작 설명 | 주요 용도 |
| --- | --- | --- |
| Low-Pass (LPF) | 컷오프보다 낮은 주파수 통과, 높은 주파수 감쇠 | 신스 음색 조각, 고주파 노이즈 제거 |
| High-Pass (HPF) | 컷오프보다 높은 주파수 통과, 낮은 주파수 감쇠 | 마이크 럼블 제거, 믹스 클린업 |
| Band-Pass (BPF) | 컷오프 주변 특정 대역만 통과 | 보이스/라디오 효과, 와우(Wah) 페달 |
| Peak / Bell | 중심 주파수 주변을 Q 폭으로 증폭 또는 감쇠 | 파라메트릭 EQ |
| Low / High Shelf | 기준 주파수 아래/위 전체를 일정 dB만큼 증폭·감쇠 | 톤 컨트롤(Bass / Treble) |

- **컷오프 주파수(Cutoff, $f_c$)**: 감쇠가 시작되는 기준 주파수(보통 -3 dB 지점). 항상 `0 < fc < sampleRate * 0.5`(나이퀴스트 주파수 미만)여야 합니다.
- **Q (Quality Factor / Resonance)**: 컷오프 주변 대역폭의 좁기. Butterworth 기준값인 `0.707f`($1/\sqrt{2}$)보다 높이면 컷오프 지점에 날카로운 공진 피크가 생깁니다.
- **슬로프(Slope / Order)**: 1차 필터는 `-6 dB/oct`, 2차(Biquad / SVF)는 `-12 dB/oct`, 4차(Ladder)는 `-24 dB/oct`의 감쇠 기울기를 가집니다.

## 11.2 `juce_dsp` 모듈의 아키텍처

`juce_dsp`는 모든 DSP 프로세서가 일관된 인터페이스(`prepare`, `reset`, `process`)를 공유하도록 설계된 현대적 템플릿 라이브러리입니다.

```mermaid
flowchart LR
    BUF["AudioBuffer<float>&\n(AudioProcessor 소유)"] --> BLK["dsp::AudioBlock<float>\n(Zero-copy 뷰)"]
    BLK --> CTX["dsp::ProcessContextReplacing<float>"]
    CTX --> CHAIN["dsp::ProcessorChain<P1, P2, P3>"]
    CHAIN --> P1["[0] Input Gain"]
    P1 --> P2["[1] StateVariableTPTFilter"]
    P2 --> P3["[2] Output Gain"]
```

핵심 구성 요소 4가지를 기억하면 됩니다.

1. **`juce::dsp::ProcessSpec`**: `sampleRate`, `maximumBlockSize`, `numChannels` 세 값을 묶어 `prepare()`에 전달합니다.
2. **`juce::dsp::AudioBlock<float>`**: `AudioBuffer<float>`를 **복사 없이** 가리키는 가벼운 뷰(view)입니다.
3. **`juce::dsp::ProcessContextReplacing<float>`**: 입력 버퍼에 결과를 제자리(in-place) 덮어쓰는 컨텍스트입니다. (입·출력 버퍼가 다르면 `ProcessContextNonReplacing`을 사용합니다.)
4. **`juce::dsp::ProcessorChain<Ts...>`**: 여러 DSP 단계를 컴파일 타임 튜플로 연결해 가상 함수 호출 오버헤드 없이 직렬 처리합니다.

## 11.3 `IIR::Filter` vs `StateVariableTPTFilter`

JUCE에는 대표적인 두 가지 필터 계열이 있습니다.

| 비교 항목 | `juce::dsp::IIR::Filter` (Biquad) | `juce::dsp::StateVariableTPTFilter` (TPT/ZDF) |
| --- | --- | --- |
| 내부 구조 | 2차 Biquad (Direct Form) | Topology-Preserving Transform (Zero-Delay Feedback) |
| 빠른 컷오프/Q 변조 | 계수 재계산 시 불안정·클릭 발생 가능 | **매우 안정적** (LFO/엔벨로프 모듈레이션에 최적) |
| 지원하는 필터 형태 | LPF, HPF, BPF, Notch, Peak, Shelf 등 전부 | LPF, BPF, HPF (3가지 핵심 모드) |
| 멀티채널 처리 | `ProcessorDuplicator`로 감싸야 함 | **자체적으로 멀티채널 상태 관리** |
| 권장 용도 | 정적·완만한 파라메트릭 EQ | **신시사이저, 오토 필터, 실시간 모듈레이션** |

> [!IMPORTANT]
> `juce::dsp::IIR::Filter<float>`는 기본적으로 **단일 채널 상태**만 가집니다. 스테레오 버퍼에 그대로 사용하면 좌·우 채널이 하나의 필터 상태를 공유하며 심하게 찌그러집니다. 스테레오 IIR 필터를 쓸 때는 반드시 `juce::dsp::ProcessorDuplicator<IIR::Filter<float>, IIR::Coefficients<float>>`를 사용하세요.

## 11.4 실전 예제: `ProcessorChain` + `StateVariableTPTFilter`

9장의 APVTS 파라미터(`gainDb`, `cutoffHz`, `resonance`, `mode`, `filterOn`)를 그대로 받아 동작하는 완전한 멀티모드 필터 프로세서입니다.

### 헤더 구성 (`PluginProcessor.h` 발췌)

```cpp
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>
#include <juce_dsp/juce_dsp.h>

class MultimodeFilterProcessor final : public juce::AudioProcessor
{
public:
    // ... 생성자/소멸자 및 표준 AudioProcessor 가상 함수 ...

    juce::AudioProcessorValueTreeState apvts;

private:
    enum ChainIndices
    {
        inputGainIndex = 0,
        filterIndex    = 1,
        outputGainIndex = 2
    };

    using FilterType = juce::dsp::StateVariableTPTFilter<float>;
    using GainType   = juce::dsp::Gain<float>;

    juce::dsp::ProcessorChain<GainType, FilterType, GainType> dspChain;

    std::atomic<float>* cutoffHzParam  = nullptr;
    std::atomic<float>* resonanceParam = nullptr;
    std::atomic<float>* gainDbParam    = nullptr;
    std::atomic<float>* modeParam      = nullptr;
    std::atomic<float>* filterOnParam  = nullptr;

    void updateFilterParameters();

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MultimodeFilterProcessor)
};
```

### `prepareToPlay()`와 `processBlock()` 구현

```cpp
void MultimodeFilterProcessor::prepareToPlay (double sampleRate, int samplesPerBlock)
{
    juce::dsp::ProcessSpec spec;
    spec.sampleRate       = sampleRate;
    spec.maximumBlockSize = static_cast<juce::uint32> (samplesPerBlock);
    spec.numChannels      = static_cast<juce::uint32> (getTotalNumOutputChannels());

    dspChain.prepare (spec);
    dspChain.reset();

    // Gain 내부 스무딩 램프 시간 설정 (20ms)
    dspChain.get<inputGainIndex>().setRampDurationSeconds (0.02);
    dspChain.get<outputGainIndex>().setRampDurationSeconds (0.02);
    dspChain.get<inputGainIndex>().setGainLinear (1.0f);

    updateFilterParameters();
}

void MultimodeFilterProcessor::releaseResources()
{
    dspChain.reset();
}

void MultimodeFilterProcessor::updateFilterParameters()
{
    const double sr = getSampleRate();
    const float maxSafeFreq = (sr > 0.0) ? static_cast<float> (sr * 0.45) : 18000.0f;

    const float cutoff    = juce::jlimit (20.0f, maxSafeFreq,
                                          cutoffHzParam->load (std::memory_order_relaxed));
    const float resonance = juce::jlimit (0.1f, 10.0f,
                                          resonanceParam->load (std::memory_order_relaxed));
    const int modeIdx     = static_cast<int> (modeParam->load (std::memory_order_relaxed));
    const bool isOn       = filterOnParam->load (std::memory_order_relaxed) > 0.5f;
    const float gainDb    = gainDbParam->load (std::memory_order_relaxed);

    auto& filter = dspChain.get<filterIndex>();
    filter.setCutoffFrequency (cutoff);
    filter.setResonance (resonance);

    using SVFType = juce::dsp::StateVariableTPTFilterType;
    switch (modeIdx)
    {
        case 0:  filter.setType (SVFType::lowpass);  break;
        case 1:  filter.setType (SVFType::bandpass); break;
        case 2:  filter.setType (SVFType::highpass); break;
        default: filter.setType (SVFType::lowpass);  break;
    }

    dspChain.setBypassed<filterIndex> (! isOn);
    dspChain.get<outputGainIndex>().setGainDecibels (gainDb);
}

void MultimodeFilterProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                             juce::MidiBuffer& midiMessages)
{
    juce::ScopedNoDenormals noDenormals;
    juce::ignoreUnused (midiMessages);

    for (int ch = getTotalNumInputChannels(); ch < getTotalNumOutputChannels(); ++ch)
        buffer.clear (ch, 0, buffer.getNumSamples());

    updateFilterParameters();

    juce::dsp::AudioBlock<float> block (buffer);
    juce::dsp::ProcessContextReplacing<float> context (block);
    dspChain.process (context);
}
```

## 11.5 `IIR::Filter`로 파라메트릭 피크 EQ 만들기

Shelf나 Peak(Bell) 필터가 필요하다면 `IIR::Coefficients<float>::makePeakFilter()`와 `ProcessorDuplicator`를 조합합니다.

```cpp
// 멤버 선언
using IIRBand = juce::dsp::ProcessorDuplicator<
    juce::dsp::IIR::Filter<float>,
    juce::dsp::IIR::Coefficients<float>>;

IIRBand midPeakFilter;

// prepareToPlay()
midPeakFilter.prepare (spec);

// 파라미터 변경 시 계수 갱신
void updateMidPeak (double sampleRate, float freqHz, float q, float gainDb)
{
    const float gainLinear = juce::Decibels::decibelsToGain (gainDb);
    *midPeakFilter.state = *juce::dsp::IIR::Coefficients<float>::makePeakFilter (
        sampleRate, freqHz, q, gainLinear);
}
```

> [!WARNING]
> 위 코드에서 `makePeakFilter()`는 내부적으로 `new`로 `ReferenceCountedObject`를 힙 할당합니다! 따라서 **오디오 스레드(`processBlock`) 안에서 매 블록마다 무조건 호출하면 실시간 안전성에 위배됩니다.**
> 실무에서는 (1) `APVTS` 파라미터가 실제로 바뀐 경우에만 계수를 갱신하거나, (2) 비실시간 스레드에서 계수를 계산해 Lock-Free 포인터로 교체하거나, (3) 힙 할당이 전혀 없는 `StateVariableTPTFilter` 또는 커스텀 Biquad 계수 계산 함수를 사용하세요.

## 11.6 4-Pole 아날로그 스타일 `LadderFilter`

두꺼운 베이스 신스나 -24 dB/oct 필터 스윕이 필요하면 `juce::dsp::LadderFilter<float>`도 바로 `ProcessorChain`에 끼워 넣을 수 있습니다.

```cpp
juce::dsp::LadderFilter<float> ladder;
ladder.prepare (spec);
ladder.setMode (juce::dsp::LadderFilterMode::LPF24);
ladder.setCutoffFrequencyHz (800.0f);
ladder.setResonance (0.6f); // 0.0 ~ 1.0 범위
ladder.setDrive (1.5f);     // 1.0 이상에서 아날로그 드라이브 특성
```

## 11.7 흔한 실수와 모범 사례

1. **`prepare()` 호출 시 `numChannels` 불일치**: `spec.numChannels`를 `2`로 하드코딩했다가 모노 트랙에 로드되면 채널 수 mismatch 단정(`jassert`)에 걸립니다. 항상 `getTotalNumOutputChannels()`를 사용하세요.
2. **나이퀴스트 주파수를 넘는 컷오프**: `sampleRate`가 44100 Hz일 때 22050 Hz 이상을 필터에 전달하면 발산(NaN)하거나 소리가 완전히 깨집니다. 항상 `sampleRate * 0.45` 이하로 클램핑하세요.
3. **고주파·고공진 시 음량 폭주**: Q 값을 5 이상으로 높이면 컷오프 주변의 에너지가 크게 증폭되어 클리핑이 발생할 수 있습니다. 필요하면 출력단에 리미터나 `std::tanh` 소프트 클리퍼를 배치하세요.

## 요약

- `juce_dsp` 모듈은 `ProcessSpec`, `AudioBlock`, `ProcessContextReplacing`, `ProcessorChain`으로 간결하고 고속인 DSP 파이프라인을 구성합니다.
- 실시간 컷오프/Q 모듈레이션이 필요한 플러그인에는 힙 할당이 없고 ZDF 기반으로 안정적인 `StateVariableTPTFilter`를 권장합니다.
- Peak/Shelf 같은 EQ 필터가 필요할 때는 `ProcessorDuplicator<IIR::Filter, IIR::Coefficients>`를 사용하되, `processBlock()` 내부의 불필요한 힙 할당(`makePeakFilter`)에 주의해야 합니다.
- 모든 필터는 컷오프를 `sampleRate * 0.45` 이하로 제한하고 `ScopedNoDenormals`와 함께 운용합니다.

## 연습문제

1. **-24 dB/oct 캐스케이드 LPF**: `ProcessorChain` 안에 `StateVariableTPTFilter<float>`를 **2개 직렬**로 연결하여 `-24 dB/oct` 슬로프의 저역 통과 필터를 만들어 보세요.
2. **오버샘플링과 `IIR` 비교**: 3-Band EQ(Low Shelf + Mid Peak + High Shelf)를 `ProcessorChain`과 `ProcessorDuplicator`로 설계하고, 파라미터가 실제로 변경되었을 때만(`std::abs(newVal - lastVal) > 1e-4f`) 계수를 갱신하도록 최적화해 보세요.
3. **필터 + 10장 오실레이터 결합**: 10장에서 만든 `SimpleOscillator`(PolyBLEP Saw)의 출력을 `StateVariableTPTFilter`(LPF)로 통과시켜 가장 기본적인 감산 합성(Subtractive Synthesis) 사운드를 만들어 보세요.
4. **드라이/웻(Dry/Wet) 믹스 추가**: `juce::dsp::DryWetMixer<float>`를 사용하여 원본 신호와 필터링된 신호를 `0% ~ 100%` 비율로 섞는 파라미터를 추가해 보세요.

---

[◀ 이전: 10장. DSP 기초: 오실레이터와 게인/패닝](ch10-DSP기초_오실레이터와게인_패닝.md) | [📖 목차](00-목차.md) | [다음: 12장. 딜레이, 리버브, 다이나믹스 이펙트 ▶](ch12-딜레이_리버브_다이나믹스이펙트.md)
