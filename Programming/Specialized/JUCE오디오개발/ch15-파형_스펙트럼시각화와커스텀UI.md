# 15장. 파형·스펙트럼 시각화와 커스텀 UI

[◀ 이전: 14장. 상태 저장, 프리셋 관리와 XML/ValueTree](ch14-상태저장_프리셋관리와XML_ValueTree.md) | [📖 목차](00-목차.md) | [다음: 16장. VST3/AU/Standalone 빌드와 검증 ▶](ch16-VST3_AU_Standalone빌드와검증.md)

오디오 플러그인의 완성도를 결정하는 마지막 퍼즐은 **시각적 피드백**과 **일관된 커스텀 UI**입니다. 이번 장에서는 오디오 스레드에서 UI 스레드로 샘플 데이터를 안전하게 넘기는 Lock-free FIFO 패턴, `juce::Path` 기반 실시간 오실로스코프, `juce::dsp::FFT`를 이용한 로그 스케일 스펙트럼 애널라이저, 그리고 `juce::LookAndFeel_V4`로 커스텀 로터리 노브를 그리는 방법을 구현합니다.

---

## 15.1 오디오 스레드 → UI 스레드 데이터 전달 패턴

파형이나 스펙트럼을 그릴 때 가장 흔한 실수는 `paint()` 안에서 오디오 버퍼를 직접 읽거나 뮤텍스로 잠그는 것입니다. 반드시 **Single-Producer, Single-Consumer(SPSC) Lock-free 큐**로 오디오 스레드가 데이터를 밀어 넣고(Push), GUI 스레드가 `juce::Timer`(30~60 Hz) 콜백에서 꺼내어(Pop) 그려야 합니다.

```mermaid
flowchart LR
    Audio["오디오 스레드<br/>processBlock()"] -->|pushSample()| FIFO["Lock-free Ring Buffer<br/>(AbstractFifo / Atomic Index)"]
    FIFO -->|popBlock()| Timer["UI 스레드<br/>timerCallback (30~60Hz)"]
    Timer --> FFT["Windowing + dsp::FFT"]
    FFT --> Paint["paint() / juce::Path 렌더링"]
```

### 경량 Lock-free 오디오 FIFO 구현

아래 클래스는 힙 할당 없이 오디오 스레드에서 `std::copy` 한 번으로 샘플을 적재하고, UI 스레드가 주기적으로 소비할 수 있는 SPSC FIFO입니다.

```cpp
// AudioSampleFifo.h
#pragma once
#include <juce_core/juce_core.h>
#include <array>
#include <atomic>
#include <cstring>

template <size_t Capacity>
class AudioSampleFifo
{
public:
    void push (const float* samples, int numSamples) noexcept
    {
        const auto scope = fifo.write (numSamples);

        if (scope.blockSize1 > 0)
            std::memcpy (buffer.data() + scope.startIndex1, samples,
                         static_cast<size_t> (scope.blockSize1) * sizeof (float));

        if (scope.blockSize2 > 0)
            std::memcpy (buffer.data() + scope.startIndex2, samples + scope.blockSize1,
                         static_cast<size_t> (scope.blockSize2) * sizeof (float));
    }

    int pop (float* dest, int maxSamples) noexcept
    {
        const int available = fifo.getNumReady();
        const int toRead = std::min (available, maxSamples);
        if (toRead <= 0)
            return 0;

        const auto scope = fifo.read (toRead);

        if (scope.blockSize1 > 0)
            std::memcpy (dest, buffer.data() + scope.startIndex1,
                         static_cast<size_t> (scope.blockSize1) * sizeof (float));

        if (scope.blockSize2 > 0)
            std::memcpy (dest + scope.blockSize1, buffer.data() + scope.startIndex2,
                         static_cast<size_t> (scope.blockSize2) * sizeof (float));

        return toRead;
    }

    void reset() noexcept { fifo.reset(); }

private:
    juce::AbstractFifo fifo { static_cast<int> (Capacity) };
    std::array<float, Capacity> buffer {};
};
```

`AudioProcessor::processBlock()`에서는 채널 0(또는 L/R 모노 평균)을 FIFO에 밀어 넣기만 하면 됩니다.

```cpp
// PluginProcessor.cpp::processBlock() 마지막 부분
if (buffer.getNumChannels() > 0)
    visualFifo.push (buffer.getReadPointer (0), buffer.getNumSamples());
```

---

## 15.2 `juce::dsp::FFT` 스펙트럼 애널라이저 구현

FFT(고속 푸리에 변환)로 시간 영역 신호를 주파수 영역으로 변환할 때 알아야 할 핵심 파라미터는 다음과 같습니다.

- **`fftOrder = 11` → `fftSize = 2^11 = 2048` 샘플**: 48 kHz 기준 약 23.4 Hz 주파수 해상도를 제공합니다.
- **윈도우 함수(Windowing)**: 버퍼 양 끝의 불연속으로 생기는 스펙트럼 누설(Spectral Leakage)을 줄이기 위해 **Hann 윈도우**를 적용합니다.
- **로그 주파수 축**: 인간의 청각은 옥타브(로그) 단위로 음높이를 인지하므로, X축은 `20 Hz ~ 20 kHz`를 `std::log10`으로 매핑해야 자연스럽습니다.
- **dB 스케일 및 스무딩**: Y축은 `-80 dB ~ 0 dB` 범위로 정규화하고, 이전 프레임과 지수 이동 평균(EMA)으로 부드럽게 감쇠시킵니다.

```cpp
// SpectrumAnalyzerComponent.h
#pragma once
#include <juce_gui_basics/juce_gui_basics.h>
#include <juce_dsp/juce_dsp.h>
#include "AudioSampleFifo.h"
#include <array>
#include <cmath>

class SpectrumAnalyzerComponent : public juce::Component,
                                  private juce::Timer
{
public:
    static constexpr int kFftOrder = 11;              // 2^11 = 2048
    static constexpr int kFftSize  = 1 << kFftOrder;
    static constexpr float kMinFreqHz = 20.0f;
    static constexpr float kMaxFreqHz = 20000.0f;
    static constexpr float kMinDb = -80.0f;
    static constexpr float kMaxDb = 0.0f;

    explicit SpectrumAnalyzerComponent (AudioSampleFifo<16384>& fifoRef, double sampleRateHz)
        : fifo (fifoRef), sampleRate (sampleRateHz)
    {
        setOpaque (true);
        smoothedMagnitudesDb.fill (kMinDb);
        startTimerHz (30); // 초당 30프레임 갱신
    }

    void setSampleRate (double newSampleRate) noexcept
    {
        sampleRate = (newSampleRate > 0.0) ? newSampleRate : 44100.0;
    }

    void paint (juce::Graphics& g) override
    {
        const auto bounds = getLocalBounds().toFloat();
        g.fillAll (juce::Colour (0xff12151c));

        drawFrequencyGrid (g, bounds);

        // 스펙트럼 곡선 및 그라데이션 채우기
        juce::Path spectrumPath;
        juce::Path fillPath;
        const float w = bounds.getWidth();
        const float h = bounds.getHeight();
        const int numBins = kFftSize / 2;

        bool started = false;
        for (int bin = 1; bin < numBins; ++bin)
        {
            const float freq = static_cast<float> (bin) * static_cast<float> (sampleRate) / static_cast<float> (kFftSize);
            if (freq < kMinFreqHz || freq > kMaxFreqHz)
                continue;

            const float normX = std::log10 (freq / kMinFreqHz) / std::log10 (kMaxFreqHz / kMinFreqHz);
            const float normY = juce::jmap (smoothedMagnitudesDb[bin], kMinDb, kMaxDb, 1.0f, 0.0f);
            const float x = bounds.getX() + normX * w;
            const float y = bounds.getY() + juce::jlimit (0.0f, 1.0f, normY) * h;

            if (! started)
            {
                spectrumPath.startNewSubPath (x, y);
                fillPath.startNewSubPath (x, bounds.getBottom());
                fillPath.lineTo (x, y);
                started = true;
            }
            else
            {
                spectrumPath.lineTo (x, y);
                fillPath.lineTo (x, y);
            }
        }

        if (started)
        {
            fillPath.lineTo (bounds.getRight(), bounds.getBottom());
            fillPath.closeSubPath();

            juce::ColourGradient grad (juce::Colour (0x6638bdf8), 0.0f, bounds.getY(),
                                       juce::Colour (0x0538bdf8), 0.0f, bounds.getBottom(), false);
            g.setGradientFill (grad);
            g.fillPath (fillPath);

            g.setColour (juce::Colour (0xff38bdf8));
            g.strokePath (spectrumPath, juce::PathStrokeType (1.8f));
        }
    }

private:
    void timerCallback() override
    {
        std::array<float, 2048> temp {};
        const int numRead = fifo.pop (temp.data(), static_cast<int> (temp.size()));

        if (numRead > 0)
        {
            for (int i = 0; i < numRead; ++i)
            {
                inputRing[inputIndex] = temp[static_cast<size_t> (i)];
                inputIndex = (inputIndex + 1) % kFftSize;
            }

            // FFT 작업 버퍼로 최신 kFftSize 샘플 복사
            for (int i = 0; i < kFftSize; ++i)
                fftData[static_cast<size_t> (i)] = inputRing[(inputIndex + i) % kFftSize];

            window.multiplyWithWindowingTable (fftData.data(), kFftSize);
            forwardFFT.performFrequencyOnlyForwardTransform (fftData.data());

            constexpr float smoothing = 0.72f;
            const int numBins = kFftSize / 2;

            for (int bin = 0; bin < numBins; ++bin)
            {
                const float mag = fftData[static_cast<size_t> (bin)] / static_cast<float> (kFftSize);
                const float db = juce::Decibels::gainToDecibels (mag * 2.0f, kMinDb);
                const float prev = smoothedMagnitudesDb[static_cast<size_t> (bin)];

                // 상승은 빠르게, 하강은 부드럽게 감쇠
                smoothedMagnitudesDb[static_cast<size_t> (bin)] =
                    (db > prev) ? db : (prev * smoothing + db * (1.0f - smoothing));
            }

            repaint();
        }
    }

    void drawFrequencyGrid (juce::Graphics& g, juce::Rectangle<float> bounds) const
    {
        constexpr std::array<float, 6> freqs { 50.0f, 100.0f, 500.0f, 1000.0f, 5000.0f, 10000.0f };
        g.setColour (juce::Colour (0x22ffffff));
        g.setFont (juce::FontOptions (11.0f));

        for (float freq : freqs)
        {
            const float normX = std::log10 (freq / kMinFreqHz) / std::log10 (kMaxFreqHz / kMinFreqHz);
            const float x = bounds.getX() + normX * bounds.getWidth();
            g.drawVerticalLine (static_cast<int> (x), bounds.getY(), bounds.getBottom());

            const juce::String label = (freq >= 1000.0f)
                ? juce::String (static_cast<int> (freq / 1000.0f)) + "k"
                : juce::String (static_cast<int> (freq));
            g.drawText (label, static_cast<int> (x) + 3, static_cast<int> (bounds.getBottom()) - 16,
                        32, 14, juce::Justification::left);
        }
    }

    AudioSampleFifo<16384>& fifo;
    double sampleRate { 44100.0 };

    juce::dsp::FFT forwardFFT { kFftOrder };
    juce::dsp::WindowingFunction<float> window { kFftSize, juce::dsp::WindowingFunction<float>::hann };

    std::array<float, kFftSize> inputRing {};
    size_t inputIndex { 0 };
    std::array<float, kFftSize * 2> fftData {};
    std::array<float, kFftSize / 2> smoothedMagnitudesDb {};
};
```

> **참고**: JUCE 8에서는 `juce::Font(11.0f)` 대신 `juce::FontOptions(11.0f)`를 넘기는 생성자가 권장됩니다. 구식 생성자 사용 시 컴파일 경고가 발생합니다.

---

## 15.3 실시간 파형 오실로스코프 그리기

동일한 `AudioSampleFifo`를 소비하는 간단한 오실로스코프 컴포넌트는 최근 512~1024 샘플을 `juce::Path`로 연결해 그립니다.

```cpp
// paint() 내부 파형 렌더링 핵심 로직
juce::Path wavePath;
const float midY = bounds.getCentreY();
const float ampScale = bounds.getHeight() * 0.42f;
const int count = static_cast<int> (displayBuffer.size());

for (int i = 0; i < count; ++i)
{
    const float x = bounds.getX() + (static_cast<float> (i) / static_cast<float> (count - 1)) * bounds.getWidth();
    const float y = midY - juce::jlimit (-1.0f, 1.0f, displayBuffer[static_cast<size_t> (i)]) * ampScale;

    if (i == 0)
        wavePath.startNewSubPath (x, y);
    else
        wavePath.lineTo (x, y);
}

g.setColour (juce::Colour (0xff22c55e));
g.strokePath (wavePath, juce::PathStrokeType (1.6f));
```

파형이 좌우로 흔들려 보일 때는 버퍼 앞부분에서 **상승 영점 교차(Rising Zero-Crossing)** 지점(`prev <= 0 && curr > 0`)을 찾아 거기서부터 그리기 시작하면(트리거 기능) 주기 파형이 안정적으로 고정됩니다.

---

## 15.4 `LookAndFeel_V4` 커스텀 로터리 노브 디자인

플러그인만의 브랜드 정체성을 살리려면 기본 회색 JUCE 슬라이더 대신 `juce::LookAndFeel_V4`를 상속해 `drawRotarySlider()`를 벡터 그래픽으로 직접 구현합니다.

```cpp
// ModernLookAndFeel.h
#pragma once
#include <juce_gui_basics/juce_gui_basics.h>
#include <cmath>

class ModernLookAndFeel : public juce::LookAndFeel_V4
{
public:
    ModernLookAndFeel()
    {
        setColour (juce::Slider::textBoxTextColourId, juce::Colour (0xffe2e8f0));
        setColour (juce::Slider::textBoxOutlineColourId, juce::Colours::transparentBlack);
    }

    void drawRotarySlider (juce::Graphics& g, int x, int y, int width, int height,
                           float sliderPosProportional,
                           float rotaryStartAngle, float rotaryEndAngle,
                           juce::Slider& slider) override
    {
        const auto bounds = juce::Rectangle<int> (x, y, width, height).toFloat().reduced (6.0f);
        const float radius = juce::jmin (bounds.getWidth(), bounds.getHeight()) * 0.5f;
        const float centreX = bounds.getCentreX();
        const float centreY = bounds.getCentreY();
        const float angle = rotaryStartAngle + sliderPosProportional * (rotaryEndAngle - rotaryStartAngle);
        const float lineW = juce::jmax (3.0f, radius * 0.14f);
        const float arcRadius = radius - lineW * 0.5f;

        // 1) 배경 트랙 호(Arc)
        juce::Path bgArc;
        bgArc.addCentredArc (centreX, centreY, arcRadius, arcRadius,
                             0.0f, rotaryStartAngle, rotaryEndAngle, true);
        g.setColour (juce::Colour (0xff2a3242));
        g.strokePath (bgArc, { lineW, juce::PathStrokeType::curved, juce::PathStrokeType::rounded });

        // 2) 활성 값 호(Arc)
        if (slider.isEnabled())
        {
            juce::Path valArc;
            valArc.addCentredArc (centreX, centreY, arcRadius, arcRadius,
                                  0.0f, rotaryStartAngle, angle, true);
            g.setColour (slider.findColour (juce::Slider::rotarySliderFillColourId, true)
                             .interpolatedWith (juce::Colour (0xff38bdf8), 0.85f));
            g.strokePath (valArc, { lineW, juce::PathStrokeType::curved, juce::PathStrokeType::rounded });
        }

        // 3) 노브 중앙 다이얼 몸체
        const float knobR = radius * 0.68f;
        g.setColour (juce::Colour (0xff1b212e));
        g.fillEllipse (centreX - knobR, centreY - knobR, knobR * 2.0f, knobR * 2.0f);
        g.setColour (juce::Colour (0xff334155));
        g.drawEllipse (centreX - knobR, centreY - knobR, knobR * 2.0f, knobR * 2.0f, 1.2f);

        // 4) 포인터 인디케이터 선
        juce::Path pointer;
        const float pointerLen = knobR * 0.55f;
        pointer.addRoundedRectangle (-1.5f, -knobR + 3.0f, 3.0f, pointerLen, 1.5f);
        pointer.applyTransform (juce::AffineTransform::rotation (angle).translated (centreX, centreY));
        g.setColour (juce::Colour (0xfff8fafc));
        g.fillPath (pointer);
    }
};
```

> **주의**: `Editor` 소멸자에서 반드시 `setLookAndFeel(nullptr);`를 호출해 커스텀 `LookAndFeel` 포인터를 해제하세요. 이를 누락하면 컴포넌트보다 `LookAndFeel`이 먼저 파괴되어 앱 종료 시 단언(Assert) 오류나 크래시가 발생합니다.

---

## 15.5 UI 성능 최적화 체크리스트

| 기법 | 효과 |
| :--- | :--- |
| `setOpaque(true)` 설정 | 불투명 컴포넌트 아래 영역의 중복 페인트 방지 |
| `startTimerHz(30)` ~ `60` | 과도한 `repaint()` 호출로 인한 GPU/CPU 점유율 억제 |
| `setBufferedToImage(true)` | 잘 변하지 않는 배경 패널이나 복잡한 그리드를 비트맵 캐시 |
| `paint()` 내 객체 생성 최소화 | `Font`, `ColourGradient`, 고정 격자 `Path` 등은 `resized()`에서 미리 계산 |
| 벡터 스케일링 유지 | HiDPI(Retina / 4K) 모니터에서도 선명한 화질 보장 |

---

## 요약

- 오디오 스레드의 파형·스펙트럼 데이터는 `juce::AbstractFifo` 기반 SPSC Lock-free 버퍼로 UI 스레드에 안전하게 전달합니다.
- `SpectrumAnalyzerComponent`는 `dsp::FFT`, Hann 윈도우, 로그 주파수 축, dB 스무딩을 조합해 30 FPS로 실시간 주파수 응답을 시각화합니다.
- `ModernLookAndFeel`에서 `drawRotarySlider()`를 벡터 `Path`로 구현하면 해상도 독립적인 세련된 커스텀 UI를 구축할 수 있으며, 종료 시 `setLookAndFeel(nullptr)` 해제가 필수입니다.

## 연습문제

1. `SpectrumAnalyzerComponent`에 **피크 홀드(Peak Hold)** 선(가장 높았던 dB 값을 1.5초간 유지한 뒤 천천히 떨어지는 선)을 추가해 보세요.
2. 오실로스코프 컴포넌트에 **상승 영점 교차(Rising Zero-Crossing) 트리거**를 구현해 440 Hz 사인파가 화면에 정지된 것처럼 보이도록 개선해 보세요.
3. `ModernLookAndFeel`에 **레벨 미터 컴포넌트**(`LevelMeterComponent`)를 추가해 -60 dB ~ 0 dB 구간을 녹색→노란색→빨간색 그라데이션 바로 표시하고 피크 클립 인디케이터를 붙여 보세요.
4. `AudioProcessorEditor::resized()`에서 비율 기반(FlexBox 또는 Grid) 레이아웃을 적용해 플러그인 창 크기를 조절해도 스펙트럼 화면과 노브들이 겹치지 않도록 구성해 보세요.

[◀ 이전: 14장. 상태 저장, 프리셋 관리와 XML/ValueTree](ch14-상태저장_프리셋관리와XML_ValueTree.md) | [📖 목차](00-목차.md) | [다음: 16장. VST3/AU/Standalone 빌드와 검증 ▶](ch16-VST3_AU_Standalone빌드와검증.md)
