# 10장. DSP 기초: 오실레이터와 게인/패닝

[◀ 이전: 9장. APVTS 파라미터 관리와 자동화](ch09-APVTS파라미터관리와자동화.md) | [📖 목차](00-목차.md) | [다음: 11장. 필터 설계와 juce_dsp 모듈 ▶](ch11-필터설계와juce_dsp모듈.md)

---

8장과 9장에서 `AudioProcessor`와 APVTS라는 튼튼한 플러그인 뼈대를 세웠습니다. 이제 그 뼈대 안에서 실제로 소리를 만들고 변형하는 **DSP(Digital Signal Processing)** 알고리즘을 작성할 차례입니다.

이 장에서는 모든 오디오 이펙트와 신시사이저의 출발점이 되는 세 가지 핵심 요소—**파라미터 스무딩과 게인**, **등전력(Constant Power) 패닝**, 그리고 **위상 누적기 기반 오실레이터(Sine / Saw / PolyBLEP)**—를 수학적 직관과 실전 C++20/JUCE 8 코드로 함께 익힙니다.

## 10.1 지퍼 노이즈와 `juce::SmoothedValue`

사용자가 게인 노브를 빠르게 돌릴 때, `processBlock()`마다 게인 값을 즉시 바꿔서 적용하면 블록 경계에서 파형이 계단처럼 뚝뚝 끊깁니다. 이때 들리는 "지익-" 하는 고주파 잡음을 **지퍼 노이즈(Zipper Noise)**라고 합니다.

이를 해결하려면 목표 값으로 일정 시간(보통 5~50 ms)에 걸쳐 부드럽게 이동하는 **파라미터 스무딩**이 필수입니다. JUCE는 `juce::SmoothedValue<float, SmoothingType>`를 제공합니다.

| 스무딩 타입 | 보간 방식 | 적합한 파라미터 | 주의사항 |
| --- | --- | --- | --- |
| `ValueSmoothingTypes::Linear` | 등차수열(직선) | 패닝(`-1`~`+1`), 믹스(`0`~`1`), 선형 오프셋 | 주파수/dB에 쓰면 청감 속도가 불균일함 |
| `ValueSmoothingTypes::Multiplicative` | 등비수열(지수) | 주파수(Hz), 게인(0 초과 양수) | **목표 값이나 현재 값이 `0.0f`가 되면 안 됨!** |

```cpp
// PluginProcessor.h 멤버
juce::SmoothedValue<float, juce::ValueSmoothingTypes::Linear> gainSmoothed;

// prepareToPlay()
void GainPanProcessor::prepareToPlay (double sampleRate, int /*samplesPerBlock*/)
{
    // 20ms 동안 목표 값으로 부드럽게 이동
    gainSmoothed.reset (sampleRate, 0.02);

    const float initialGain = juce::Decibels::decibelsToGain (
        gainDbParam->load (std::memory_order_relaxed), -60.0f);
    gainSmoothed.setCurrentAndTargetValue (initialGain);
}
```

> [!TIP]
> `prepareToPlay()`에서는 `setTargetValue()` 대신 `setCurrentAndTargetValue()`를 호출해야 재생 시작 직후에 0에서 초기 게인으로 서서히 페이드인되는 어색한 현상을 막을 수 있습니다.

## 10.2 등전력(Constant Power) 패닝 법칙

스테레오 신호를 좌(L)·우(R)로 배치할 때 단순 선형 패닝($L = 1 - p, R = p$)을 쓰면 정중앙($p = 0.5$)에서 두 채널의 합산 에너지가 양끝보다 **-3 dB 낮아져** 소리가 가운데를 지나갈 때 움푹 꺼져 들립니다.

음향적으로 일정한 음량을 유지하려면 $L^2 + R^2 = 1$을 만족하는 **등전력 패닝(Constant Power Panning)**을 사용해야 합니다.

$$\theta = \frac{\pi}{2} \cdot p \quad (p \in [0, 1])$$
$$L = \cos(\theta), \qquad R = \sin(\theta)$$

여기서 $p = 0.5$일 때 $L = R = \frac{\sqrt{2}}{2} \approx 0.7071$ (-3.01 dB)이 되며, 스피커에서 합산된 음향 전력은 $L^2 + R^2 = 0.5 + 0.5 = 1.0$으로 전 구간에서 일정합니다.

### 게인 + 등전력 패닝 통합 `processBlock()` 예제

```cpp
void GainPanProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                     juce::MidiBuffer& midiMessages)
{
    juce::ScopedNoDenormals noDenormals;
    juce::ignoreUnused (midiMessages);

    const int numChannels = buffer.getNumChannels();
    const int numSamples  = buffer.getNumSamples();

    for (int ch = getTotalNumInputChannels(); ch < getTotalNumOutputChannels(); ++ch)
        buffer.clear (ch, 0, numSamples);

    const float targetGainDb = gainDbParam->load (std::memory_order_relaxed);
    const float targetGain   = juce::Decibels::decibelsToGain (targetGainDb, -60.0f);
    const float targetPan    = juce::jlimit (-1.0f, 1.0f,
                                             panParam->load (std::memory_order_relaxed));

    gainSmoothed.setTargetValue (targetGain);
    panSmoothed.setTargetValue (targetPan);

    // 모노 출력인 경우 게인만 스무딩 적용
    if (numChannels == 1)
    {
        auto* data = buffer.getWritePointer (0);
        for (int i = 0; i < numSamples; ++i)
            data[i] *= gainSmoothed.getNextValue();
        return;
    }

    auto* left  = buffer.getWritePointer (0);
    auto* right = buffer.getWritePointer (1);

    constexpr float halfPi = juce::MathConstants<float>::halfPi;

    for (int i = 0; i < numSamples; ++i)
    {
        const float g = gainSmoothed.getNextValue();
        // pan: [-1, +1] -> normPan: [0, 1]
        const float normPan = 0.5f * (panSmoothed.getNextValue() + 1.0f);
        const float angle   = normPan * halfPi;

        const float panL = std::cos (angle);
        const float panR = std::sin (angle);

        left[i]  *= g * panL;
        right[i] *= g * panR;
    }
}
```

> [!NOTE]
> 위 예제는 스테레오 입력에 좌/우 독립 게인(Balance 형태)을 곱합니다. 모노 소스를 스테레오 공간에 패닝할 때는 입력 샘플 `monoSample`에 대해 `left[i] = monoSample * g * panL; right[i] = monoSample * g * panR;`로 작성합니다.

## 10.3 위상 누적기(Phase Accumulator)와 기본 파형

오실레이터의 심장은 $[0, 1)$ 범위를 순환하는 **위상(Phase)** 변수입니다. 샘플레이트 $f_s$, 목표 주파수 $f$일 때 매 샘플마다 위상은 다음과 같이 증가합니다.

$$\Delta\phi = \frac{f}{f_s}$$
$$\phi[n] = (\phi[n-1] + \Delta\phi) \bmod 1.0$$

```mermaid
flowchart LR
    FREQ["목표 주파수 f (Hz)"] --> DIV["Δφ = f / sampleRate"]
    DIV --> ACC["위상 누적기 φ\n(φ += Δφ; wrap [0, 1))"]
    ACC --> WAVE["파형 함수\n(Sine / Tri / Saw / Square)"]
    WAVE --> OUT["출력 샘플 x[n] ∈ [-1, 1]"]
```

### 기본 파형 수식

| 파형 | 위상 $\phi \in [0, 1)$ 수식 | 특징 및 배음 구조 |
| --- | --- | --- |
| Sine | $\sin(2\pi\phi)$ | 기음만 존재하는 순수음 |
| Triangle | $4 \cdot |\phi - 0.5| - 1$ | 홀수 배음만 포함, 빠르게 감쇠 ($1/n^2$) |
| Naive Sawtooth | $2\phi - 1$ | 모든 정수 배음 포함 ($1/n$), 날카로움 |
| Naive Square | $\phi < 0.5 ? 1 : -1$ | 홀수 배음만 포함 ($1/n$), 굵고 속 빈 음색 |

## 10.4 에일리어싱과 PolyBLEP 안티에일리어싱

나이브(Naive) 톱니파나 사각파는 불연속점(수직으로 뚝 떨어지는 구간) 때문에 이론상 무한대의 고주파 배음을 가집니다. 나이퀴스트 주파수($f_s / 2$)를 넘는 배음은 디지털 샘플링 과정에서 저역으로 접혀 돌아와 불쾌한 금속성 노이즈인 **에일리어싱(Aliasing)**을 만듭니다.

실시간 신시사이저에서 가장 가볍고 효과적인 안티에일리어싱 기법 중 하나가 **PolyBLEP(Polynomial Band-Limited Step)**입니다. 불연속점 직전·직후 단 2개의 샘플만 2차 다항식으로 부드럽게 보정하여 CPU 부담을 거의 늘리지 않고도 에일리어싱을 크게 줄여 줍니다.

### 현대적 C++20 오실레이터 클래스 예제

```cpp
// SimpleOscillator.h
#pragma once
#include <cmath>
#include <juce_core/juce_core.h>

class SimpleOscillator
{
public:
    enum class Waveform
    {
        sine,
        saw,
        square,
        triangle
    };

    void prepare (double newSampleRate) noexcept
    {
        sampleRate = (newSampleRate > 0.0) ? newSampleRate : 44100.0;
        phase = 0.0;
        updatePhaseIncrement();
    }

    void reset() noexcept
    {
        phase = 0.0;
    }

    void setFrequency (double newFrequencyHz) noexcept
    {
        frequencyHz = juce::jlimit (1.0, sampleRate * 0.45, newFrequencyHz);
        updatePhaseIncrement();
    }

    void setWaveform (Waveform wf) noexcept { waveform = wf; }

    float processSample() noexcept
    {
        float out = 0.0f;

        switch (waveform)
        {
            case Waveform::sine:
                out = static_cast<float> (std::sin (phase * juce::MathConstants<double>::twoPi));
                break;

            case Waveform::saw:
                out = static_cast<float> (2.0 * phase - 1.0 - polyBlep (phase));
                break;

            case Waveform::square:
            {
                const double naive = (phase < 0.5) ? 1.0 : -1.0;
                const double p2 = (phase + 0.5 >= 1.0) ? (phase - 0.5) : (phase + 0.5);
                out = static_cast<float> (naive + polyBlep (phase) - polyBlep (p2));
                break;
            }

            case Waveform::triangle:
                out = static_cast<float> (4.0 * std::abs (phase - 0.5) - 1.0);
                break;
        }

        phase += phaseIncrement;
        if (phase >= 1.0)
            phase -= 1.0;

        return out;
    }

private:
    void updatePhaseIncrement() noexcept
    {
        phaseIncrement = frequencyHz / sampleRate;
    }

    double polyBlep (double t) const noexcept
    {
        const double dt = phaseIncrement;
        if (dt <= 0.0)
            return 0.0;

        if (t < dt)
        {
            t /= dt;
            return t + t - t * t - 1.0;
        }
        if (t > 1.0 - dt)
        {
            t = (t - 1.0) / dt;
            return t * t + t + t + 1.0;
        }
        return 0.0;
    }

    double sampleRate     = 44100.0;
    double frequencyHz    = 440.0;
    double phase          = 0.0;
    double phaseIncrement = 440.0 / 44100.0;
    Waveform waveform     = Waveform::saw;
};
```

> [!IMPORTANT]
> 위상 누적기(`phase`)와 `phaseIncrement`는 반드시 `double` 정밀도를 사용하세요. `float`를 사용하면 오랜 시간 재생할 때 부동소수점 반올림 오차가 누적되어 미세한 음정 드리프트(detune)가 발생할 수 있습니다.

## 10.5 소프트 클리핑과 `juce::dsp::Oscillator` 활용

게인을 올렸을 때 `[-1.0, 1.0]`을 넘는 샘플을 단순히 잘라내는 하드 클리핑 대신, 쌍곡탄젠트(`std::tanh`) 같은 **소프트 클리퍼**를 쓰면 아날로그 테이프와 비슷한 따뜻한 포화감(Saturation)을 얻을 수 있습니다.

```cpp
// Drive가 1.0 이상일 때 부드러운 새추레이션 적용
inline float softClip (float sample, float drive) noexcept
{
    return std::tanh (sample * drive);
}
```

직접 구현하는 대신 JUCE의 기본 모듈을 빠르게 프로토타이핑하고 싶다면 `juce::dsp::Oscillator<float>`를 사용할 수도 있습니다.

```cpp
juce::dsp::Oscillator<float> sineOsc { [] (float x) { return std::sin (x); } };
// prepareToPlay()에서
sineOsc.prepare ({ sampleRate, static_cast<juce::uint32> (samplesPerBlock), 2 });
sineOsc.setFrequency (440.0f);
```

## 10.6 흔한 실수와 모범 사례

1. **`while` 대신 `if`로 위상 래핑**: 주파수가 극단적으로 높아지면 한 번의 `if (phase >= 1.0) phase -= 1.0;`로는 부족할 수 있습니다. 물론 나이퀴스트 이하(`frequency < sampleRate * 0.45`)로 클램핑해 두면 `if`만으로 항상 안전합니다.
2. **채널마다 별도의 `SmoothedValue`를 호출**: 스테레오 처리 루프에서 좌·우 채널을 따로 돌면서 `gainSmoothed.getNextValue()`를 **두 번** 호출하면 스무딩 속도가 2배 빨라지고 좌우 게인이 어긋납니다. 샘플 `i`당 한 번만 `getNextValue()`를 꺼내 지역 변수 `g`에 담아 좌·우 모두에 곱하세요.
3. **고주파에서 Naive 파형 사용**: 2kHz 이상의 톱니파를 Naive 수식으로 생성하면 에일리어싱이 귀에 명확히 들립니다. 신시사이저에서는 PolyBLEP 또는 웨이브테이블(Wavetable)을 사용하세요.

## 요약

- 파라미터 급변 시 발생하는 지퍼 노이즈는 `juce::SmoothedValue`로 샘플 단위 보간하여 제거합니다.
- `Linear` 스무딩은 패닝/믹스에, `Multiplicative` 스무딩은 0을 지나지 않는 주파수/게인에 적합합니다.
- 등전력 패닝은 $\cos(\theta), \sin(\theta)$를 사용해 전 구간에서 $L^2 + R^2 = 1$을 유지합니다.
- 오실레이터 위상 누적기는 `double` 정밀도를 사용하고, 톱니파/사각파의 에일리어싱을 억제하기 위해 PolyBLEP 보정을 적용합니다.

## 연습문제

1. **스무딩 비교 실험**: `gainSmoothed`를 적용했을 때와 적용하지 않았을 때(바로 곱할 때), `gainDb` 파라미터를 급격히 움직이며 파형/음색 차이를 비교해 보세요. 스무딩 시간을 `2ms`, `20ms`, `200ms`로 바꿔가며 반응성 차이를 확인하세요.
2. **스테레오 펄스 폭(Pulse Width) 추가**: `SimpleOscillator`에 `pulseWidth`(0.05 ~ 0.95) 멤버를 추가하고, 사각파에서 `phase < pulseWidth` 조건과 PolyBLEP 오프셋을 조정해 가변 펄스파(PWM)를 구현해 보세요.
3. **소프트 클리퍼 내장**: `GainPanProcessor`에 `driveDb`(0 ~ +24 dB) 파라미터를 추가하고 `std::tanh(sample * drive)`를 적용한 뒤, 출력 레벨 보정(`outputGain`)과 조합해 보세요.
4. **LFO(저주파 오실레이터) 응용**: `SimpleOscillator`를 1 Hz ~ 10 Hz의 Sine 모드로 설정하고, 그 출력을 `panSmoothed` 대신 패닝 위치에 연결해 오토 패너(Auto-Panner) 이펙트를 만들어 보세요.

---

[◀ 이전: 9장. APVTS 파라미터 관리와 자동화](ch09-APVTS파라미터관리와자동화.md) | [📖 목차](00-목차.md) | [다음: 11장. 필터 설계와 juce_dsp 모듈 ▶](ch11-필터설계와juce_dsp모듈.md)
