# 6장. 오디오 장치 관리와 AudioAppComponent

[◀ 이전: 5장. GUI 컴포넌트와 레이아웃, LookAndFeel](ch05-GUI컴포넌트와레이아웃_LookAndFeel.md) | [📖 목차](00-목차.md) | [다음: 7장. 실시간 오디오 스레드 안전성과 Lock-Free ▶](ch07-실시간오디오스레드안전성과LockFree.md)

---

플러그인(VST3/AU)이 아닌 독립 실행형(Standalone) 오디오 애플리케이션을 만들 때는 운영체제의 오디오 드라이버(Windows WASAPI/ASIO, macOS CoreAudio, Linux ALSA/JACK)를 직접 열고 관리해야 합니다. JUCE는 이를 `AudioDeviceManager`, `AudioIODeviceCallback`, 그리고 편리한 래퍼 클래스인 `AudioAppComponent`로 추상화합니다. 이 장에서는 오디오 장치 초기화부터 콜백 파이프라인, 입출력 라우팅, 장치 설정 UI(`AudioDeviceSelectorComponent`), XML 설정 저장까지 실전 패턴을 익힙니다.

## 6.1 JUCE 오디오 I/O 아키텍처

오디오 애플리케이션에서 하드웨어와 사용자 DSP 코드 사이의 계층 구조는 다음과 같습니다.

```mermaid
flowchart LR
    HW["오디오 인터페이스 / 스피커 / 마이크"] --> OS["OS 드라이버 (WASAPI / CoreAudio / ALSA)"]
    OS --> ADM["juce::AudioDeviceManager"]
    ADM --> CB["AudioIODeviceCallback"]
    CB --> AAC["juce::AudioAppComponent"]
    AAC --> DSP["prepareToPlay / getNextAudioBlock / releaseResources"]
```

| 클래스 | 역할 |
| --- | --- |
| `AudioDeviceManager` | 시스템 오디오/MIDI 장치 열거, 선택, 샘플레이트·버퍼 크기 변경, 현재 장치 상태 XML 저장/복원 |
| `AudioIODeviceCallback` | 오디오 스레드에서 실제 샘플 버퍼를 주고받는 저수준 콜백 인터페이스 |
| `AudioSource` | `prepareToPlay`, `getNextAudioBlock`, `releaseResources` 생명주기를 갖는 고수준 오디오 소스 |
| `AudioAppComponent` | `Component` + `AudioSource` + 내부 `AudioDeviceManager`를 하나로 결합한 편의 클래스 |

---

## 6.2 `AudioAppComponent` 생명주기

`AudioAppComponent`는 독립 오디오 앱의 `MainComponent`에서 가장 빠르게 오디오 입출력을 시작할 수 있는 기반 클래스입니다.

```cpp
// MainComponent.h
#pragma once
#include <JuceHeader.h>
#include <atomic>

class MainComponent final : public juce::AudioAppComponent,
                            private juce::Timer
{
public:
    MainComponent();
    ~MainComponent() override;

    // AudioAppComponent (AudioSource 생명주기)
    void prepareToPlay (int samplesPerBlockExpected, double sampleRate) override;
    void getNextAudioBlock (const juce::AudioSourceChannelInfo& bufferToFill) override;
    void releaseResources() override;

    // Component
    void paint (juce::Graphics& g) override;
    void resized() override;

private:
    void timerCallback() override;
    void updateAngleDelta();

    double currentSampleRate = 48000.0;
    double currentAngle = 0.0;
    double angleDelta = 0.0;

    std::atomic<float> targetFrequency { 440.0f };
    std::atomic<float> targetGain { 0.15f };
    std::atomic<bool> isMuted { false };
    std::atomic<float> outputPeak { 0.0f };

    juce::Slider freqSlider;
    juce::Slider gainSlider;
    juce::TextButton muteButton { "Mute" };

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MainComponent)
};
```

```cpp
// MainComponent.cpp
#include "MainComponent.h"

MainComponent::MainComponent()
{
    freqSlider.setSliderStyle (juce::Slider::LinearHorizontal);
    freqSlider.setRange (110.0, 1760.0, 1.0);
    freqSlider.setSkewFactorFromMidPoint (440.0);
    freqSlider.setValue (440.0, juce::dontSendNotification);
    freqSlider.setTextValueSuffix (" Hz");
    freqSlider.onValueChange = [this]
    {
        targetFrequency.store (static_cast<float> (freqSlider.getValue()),
                               std::memory_order_relaxed);
    };
    addAndMakeVisible (freqSlider);

    gainSlider.setSliderStyle (juce::Slider::LinearHorizontal);
    gainSlider.setRange (0.0, 0.5, 0.01);
    gainSlider.setValue (0.15, juce::dontSendNotification);
    gainSlider.onValueChange = [this]
    {
        targetGain.store (static_cast<float> (gainSlider.getValue()),
                          std::memory_order_relaxed);
    };
    addAndMakeVisible (gainSlider);

    muteButton.setClickingTogglesState (true);
    muteButton.onClick = [this]
    {
        isMuted.store (muteButton.getToggleState(), std::memory_order_relaxed);
    };
    addAndMakeVisible (muteButton);

    setSize (560, 260);

    // 입력 0채널, 출력 2채널(스테레오)로 기본 오디오 장치 열기
    setAudioChannels (0, 2);
    startTimerHz (30);
}

MainComponent::~MainComponent()
{
    stopTimer();
    // 반드시 소멸자에서 shutdownAudio()를 호출해 오디오 스레드를 먼저 정지!
    shutdownAudio();
}

void MainComponent::prepareToPlay (int samplesPerBlockExpected, double sampleRate)
{
    juce::ignoreUnused (samplesPerBlockExpected);
    currentSampleRate = sampleRate;
    currentAngle = 0.0;
    updateAngleDelta();
}

void MainComponent::updateAngleDelta()
{
    const auto cyclesPerSample =
        static_cast<double> (targetFrequency.load (std::memory_order_relaxed))
        / juce::jmax (1.0, currentSampleRate);
    angleDelta = cyclesPerSample * juce::MathConstants<double>::twoPi;
}

void MainComponent::getNextAudioBlock (const juce::AudioSourceChannelInfo& bufferToFill)
{
    if (isMuted.load (std::memory_order_relaxed))
    {
        bufferToFill.clearActiveBufferRegion();
        outputPeak.store (0.0f, std::memory_order_relaxed);
        return;
    }

    updateAngleDelta();
    const float gain = targetGain.load (std::memory_order_relaxed);

    auto* left  = bufferToFill.buffer->getWritePointer (0, bufferToFill.startSample);
    auto* right = bufferToFill.buffer->getNumChannels() > 1
                ? bufferToFill.buffer->getWritePointer (1, bufferToFill.startSample)
                : nullptr;

    float blockPeak = 0.0f;
    for (int sample = 0; sample < bufferToFill.numSamples; ++sample)
    {
        const float value = static_cast<float> (std::sin (currentAngle)) * gain;
        currentAngle += angleDelta;
        if (currentAngle >= juce::MathConstants<double>::twoPi)
            currentAngle -= juce::MathConstants<double>::twoPi;

        left[sample] = value;
        if (right != nullptr)
            right[sample] = value;

        blockPeak = juce::jmax (blockPeak, std::abs (value));
    }

    outputPeak.store (blockPeak, std::memory_order_relaxed);
}

void MainComponent::releaseResources()
{
    // prepareToPlay에서 할당한 버퍼나 리소스 정리
}

void MainComponent::timerCallback()
{
    repaint();
}

void MainComponent::paint (juce::Graphics& g)
{
    g.fillAll (juce::Colour (0xff181825));

    // 간단한 출력 레벨 바
    const float peak = juce::jlimit (0.0f, 1.0f, outputPeak.load (std::memory_order_relaxed) * 2.0f);
    auto meterArea = getLocalBounds().reduced (28).removeFromBottom (22).toFloat();

    g.setColour (juce::Colour (0xff313244));
    g.fillRoundedRectangle (meterArea, 6.0f);
    g.setColour (juce::Colour (0xffa6e3a1));
    g.fillRoundedRectangle (meterArea.withWidth (meterArea.getWidth() * peak), 6.0f);
}

void MainComponent::resized()
{
    auto area = getLocalBounds().reduced (28);
    freqSlider.setBounds (area.removeFromTop (36));
    area.removeFromTop (12);
    gainSlider.setBounds (area.removeFromTop (36));
    area.removeFromTop (16);
    muteButton.setBounds (area.removeFromLeft (120).removeFromTop (34));
}
```

> [!CAUTION]
> `AudioAppComponent`를 상속한 클래스의 소멸자에서는 **반드시 `shutdownAudio()`를 호출**해야 합니다. 호출하지 않으면 파생 클래스의 멤버 변수가 파괴되는 동안 오디오 스레드가 `getNextAudioBlock()`을 계속 호출해 크래시가 발생합니다.

> [!NOTE]
> `bufferToFill.startSample`과 `bufferToFill.numSamples`는 항상 존중해야 합니다. 전체 버퍼 크기가 `bufferToFill.buffer->getNumSamples()`와 같다고 가정하면 호스트나 내부 분할 처리 시 버퍼 범위 밖 접근(Out-of-Bounds) 버그가 발생합니다.

---

## 6.3 런타임 권한과 입력 채널 안전 처리

마이크 입력(예: `setAudioChannels (2, 2)`)을 사용할 때는 두 가지 실전 사항을 반드시 챙겨야 합니다.

### 1) macOS / iOS / Android 런타임 마이크 권한

```cpp
if (juce::RuntimePermissions::isRequired (juce::RuntimePermissions::recordAudio)
    && ! juce::RuntimePermissions::isGranted (juce::RuntimePermissions::recordAudio))
{
    juce::RuntimePermissions::request (juce::RuntimePermissions::recordAudio,
        [this] (bool granted)
        {
            setAudioChannels (granted ? 2 : 0, 2);
        });
}
else
{
    setAudioChannels (2, 2);
}
```

### 2) 입력 버퍼를 읽지 않을 때 출력 클리어

입출력을 모두 열었을 때(`setAudioChannels(2, 2)`), `getNextAudioBlock()`에서 출력 채널에 값을 덮어쓰지 않으면 마이크 입력이 그대로 스피커로 나가 **심한 하울링(Feedback)**이 발생할 수 있습니다. 사용하지 않는 출력 채널이나 전체 영역은 `bufferToFill.clearActiveBufferRegion()`으로 반드시 비워야 합니다.

```cpp
// 안전 패턴: 입력이 출력보다 많거나 적을 수 있으므로 현재 장치 채널 수를 확인
auto* device = deviceManager.getCurrentAudioDevice();
const auto activeInputChannels  = device != nullptr ? device->getActiveInputChannels()  : juce::BigInteger();
const auto activeOutputChannels = device != nullptr ? device->getActiveOutputChannels() : juce::BigInteger();
const int maxInputChannels  = activeInputChannels.getHighestBit() + 1;
const int maxOutputChannels = activeOutputChannels.getHighestBit() + 1;

for (int ch = 0; ch < maxOutputChannels; ++ch)
{
    if (! activeOutputChannels[ch] || maxInputChannels == 0)
    {
        bufferToFill.buffer->clear (ch, bufferToFill.startSample, bufferToFill.numSamples);
    }
    else
    {
        const int inCh = ch % maxInputChannels;
        if (! activeInputChannels[inCh])
            bufferToFill.buffer->clear (ch, bufferToFill.startSample, bufferToFill.numSamples);
    }
}
```

---

## 6.4 오디오 장치 설정 UI: `AudioDeviceSelectorComponent`

사용자가 오디오 인터페이스, 샘플레이트(44.1 / 48 / 96 kHz), 버퍼 크기(64 ~ 1024 samples), 입출력 채널을 직접 선택할 수 있게 하려면 JUCE 내장 `AudioDeviceSelectorComponent`를 그대로 임베딩하면 됩니다.

```cpp
class SettingsComponent final : public juce::Component
{
public:
    explicit SettingsComponent (juce::AudioDeviceManager& manager)
        : selector (manager,
                    0, 2,    // 최소/최대 입력 채널 수
                    0, 2,    // 최소/최대 출력 채널 수
                    true,    // MIDI 입력 선택 표시
                    false,   // MIDI 출력 선택 표시
                    true,    // 스테레오 페어 표시
                    false)   // 고급 설정 숨김
    {
        addAndMakeVisible (selector);
        setSize (500, 380);
    }

    void resized() override
    {
        selector.setBounds (getLocalBounds().reduced (10));
    }

private:
    juce::AudioDeviceSelectorComponent selector;
};
```

### 장치 설정을 XML로 저장하고 복원하기

`AudioDeviceManager::createStateXml()`을 사용하면 사용자가 선택한 장치, 샘플레이트, 버퍼 크기를 설정 파일로 손쉽게 유지할 수 있습니다.

```cpp
// 저장 (앱 종료 시)
void saveAudioSettings (juce::AudioDeviceManager& dm, const juce::File& file)
{
    if (auto xml = dm.createStateXml())
        xml->writeTo (file);
}

// 복원 (앱 시작 시)
void loadAudioSettings (juce::AudioDeviceManager& dm, const juce::File& file)
{
    std::unique_ptr<juce::XmlElement> xml;
    if (file.existsAsFile())
        xml = juce::XmlDocument::parse (file);

    const auto error = dm.initialise (2, 2, xml.get(), true);
    if (error.isNotEmpty())
        DBG ("AudioDeviceManager 초기화 오류: " + error);
}
```

---

## 6.5 버퍼 크기와 레이턴시 계산

실시간 오디오 시스템에서 왕복 레이턴시(Round-Trip Latency)는 버퍼 크기와 샘플레이트에 크게 좌우됩니다.

$$\text{단방향 버퍼 레이턴시 (ms)} = \frac{\text{버퍼 크기 (samples)}}{\text{샘플레이트 (Hz)}} \times 1000$$

| 샘플레이트 | 버퍼 64 | 버퍼 128 | 버퍼 256 | 버퍼 512 |
| --- | --- | --- | --- | --- |
| 44,100 Hz | 1.45 ms | 2.90 ms | 5.80 ms | 11.61 ms |
| 48,000 Hz | 1.33 ms | 2.67 ms | 5.33 ms | 10.67 ms |
| 96,000 Hz | 0.67 ms | 1.33 ms | 2.67 ms | 5.33 ms |

버퍼가 작을수록 반응성은 좋아지지만, 오디오 스레드가 주어진 시간 안에 샘플 계산을 끝내지 못해 드롭아웃(클릭·팝 노이즈)이 발생할 확률이 높아집니다.

`AudioDeviceManager`의 현재 CPU 사용량은 다음처럼 읽어 UI에 표시할 수 있습니다.

```cpp
const double cpuPercent = deviceManager.getCpuUsage() * 100.0;
```

---

## 6.6 `AudioAppComponent` 대신 `AudioDeviceManager` 직접 사용하기

더 큰 앱에서는 UI 컴포넌트와 오디오 엔진의 책임을 분리하는 것이 바람직합니다. 이 경우 `AudioDeviceManager`와 `AudioIODeviceCallback`을 별도의 `AudioEngine` 클래스에 두고, `MainComponent`는 참조만 받아 제어합니다.

- **장점**: UI를 재생성하거나 여러 창으로 나누어도 오디오 스트림이 끊기지 않습니다.
- **장점**: 오디오 콜백을 단위 테스트하거나 `AudioSourcePlayer`를 통해 여러 `AudioSource`를 `MixerAudioSource`로 조합하기 쉽습니다.

---

## 요약

- `AudioDeviceManager`는 OS별 오디오 드라이버를 추상화하고, `AudioAppComponent`는 `Component`와 `AudioSource`를 결합해 빠르게 오디오 앱을 구성하도록 돕습니다.
- `AudioAppComponent` 파생 클래스의 소멸자에서는 반드시 `shutdownAudio()`를 호출해야 합니다.
- `getNextAudioBlock()`에서는 항상 `bufferToFill.startSample`과 `bufferToFill.numSamples` 범위만 읽고 쓰며, 사용하지 않는 출력 채널은 `clearActiveBufferRegion()`으로 비웁니다.
- `AudioDeviceSelectorComponent`와 `createStateXml()`을 결합하면 장치 선택 UI와 설정 영속화를 손쉽게 구현할 수 있습니다.

## 연습문제

1. 위 사인파 예제에 **부드러운 게인 스무딩(`juce::SmoothedValue<float>`)**을 적용해 `Mute` 버튼을 누르거나 게인 슬라이더를 빠르게 움직여도 클릭 노이즈가 나지 않도록 개선해 보세요.
2. `DialogWindow::LaunchOptions`로 "오디오 설정" 팝업 창을 열어 `AudioDeviceSelectorComponent`를 표시하고, 창을 닫을 때 설정을 XML 파일로 저장하도록 구현해 보세요.
3. `timerCallback()`에서 `deviceManager.getCpuUsage()`와 현재 샘플레이트·버퍼 크기를 읽어 화면 상단 상태 바에 표시해 보세요.
4. `bufferToFill.buffer->getNumChannels() == 1`(모노 출력 장치)에서도 안전하게 동작하도록 `getNextAudioBlock()`의 채널 처리 코드를 검증하고 보완해 보세요.

---

[◀ 이전: 5장. GUI 컴포넌트와 레이아웃, LookAndFeel](ch05-GUI컴포넌트와레이아웃_LookAndFeel.md) | [📖 목차](00-목차.md) | [다음: 7장. 실시간 오디오 스레드 안전성과 Lock-Free ▶](ch07-실시간오디오스레드안전성과LockFree.md)
