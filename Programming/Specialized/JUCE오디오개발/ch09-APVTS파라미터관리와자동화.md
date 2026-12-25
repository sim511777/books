# 9장. APVTS 파라미터 관리와 자동화

[◀ 이전: 8장. AudioProcessor와 오디오 플러그인 아키텍처](ch08-AudioProcessor와오디오플러그인아키텍처.md) | [📖 목차](00-목차.md) | [다음: 10장. DSP 기초: 오실레이터와 게인/패닝 ▶](ch10-DSP기초_오실레이터와게인_패닝.md)

---

8장에서는 `std::atomic<float>` 하나만으로 간단한 게인 값을 전달했습니다. 하지만 실제 상용 플러그인에서는 파라미터가 수십~수백 개에 달하며, DAW 호스트의 자동화(Automation), 트랙 저장/복원, Undo/Redo, 단위 변환(dB, Hz, ms, %), 그리고 GUI 컨트롤과의 양방향 동기화가 모두 매끄럽게 동작해야 합니다.

JUCE는 이 복잡한 문제를 한 번에 해결하는 표준 클래스인 `juce::AudioProcessorValueTreeState`(이하 **APVTS**)를 제공합니다. 이 장에서는 APVTS의 내부 구조, 파라미터 레이아웃 설계, `NormalisableRange`를 활용한 로그 스케일 매핑, GUI Attachment 연결, 그리고 실시간 스레드에서 안전하게 파라미터를 읽는 방법을 학습합니다.

## 9.1 왜 APVTS가 필요한가?

단순한 멤버 변수나 `std::atomic`을 직접 관리할 때 생기는 문제를 APVTS가 어떻게 해결하는지 비교해 보겠습니다.

| 요구사항 | 직접 `std::atomic` 관리 | `AudioProcessorValueTreeState` (APVTS) |
| --- | --- | --- |
| DAW 호스트 자동화 등록 | `addParameter()` 수동 호출 및 동기화 | `ParameterLayout` 선언만으로 자동 등록 |
| 오디오 스레드 고속 읽기 | 가능 | `getRawParameterValue()`로 `std::atomic<float>*` 직접 제공 |
| GUI 양방향 동기화 (제스처 포함) | `beginChangeGesture()` 등 직접 구현 | `SliderAttachment` 등이 자동으로 처리 |
| 프리셋 직렬화 / 역직렬화 | 수동 XML/JSON 파싱 코드 작성 | `state.copyState()` / `replaceState()` 지원 |
| Undo / Redo 지원 | 직접 커맨드 패턴 구현 | `juce::UndoManager*` 주입만으로 즉시 지원 |

```mermaid
flowchart LR
    DAW["DAW 호스트\n(자동화 / 프리셋)"] <--> APVTS["APVTS\n(파라미터 + ValueTree)"]
    GUI["GUI 컨트롤\n(Slider / Button / ComboBox)"] <--> ATT["Attachment\n(Slider/Button/ComboBox)"]
    ATT <--> APVTS
    APVTS -. "std::atomic<float>*\n(Lock-Free)" .-> DSP["processBlock()\n(오디오 스레드)"]
```

## 9.2 `ParameterLayout`과 주요 파라미터 타입

APVTS를 초기화할 때는 `ParameterLayout` 객체를 생성하여 등록할 모든 파라미터를 한 번에 넘깁니다. JUCE 8(및 JUCE 7 이후)에서는 VST3 호환성과 안정적인 파라미터 해시 생성을 위해 `juce::ParameterID { "id", versionHint }` 형식을 사용해야 합니다.

### 파라미터 ID 상수 중앙화

문자열 오타를 막기 위해 네임스페이스로 ID를 관리하는 것이 좋은 습관입니다.

```cpp
// Parameters.h
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>

namespace ParamIDs
{
    inline constexpr const char* gainDb   = "gainDb";
    inline constexpr const char* cutoffHz = "cutoffHz";
    inline constexpr const char* filterOn = "filterOn";
    inline constexpr const char* mode     = "mode";
}
```

### 4가지 핵심 파라미터 타입 생성

```cpp
// PluginProcessor.cpp
juce::AudioProcessorValueTreeState::ParameterLayout
MyFilterProcessor::createParameterLayout()
{
    juce::AudioProcessorValueTreeState::ParameterLayout layout;

    // 1. 실수형 파라미터 (Gain, dB 단위)
    layout.add (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { ParamIDs::gainDb, 1 },
        "Output Gain",
        juce::NormalisableRange<float> (-60.0f, 12.0f, 0.1f),
        0.0f,
        juce::AudioParameterFloatAttributes{}
            .withLabel ("dB")
            .withStringFromValueFunction ([] (float value, int)
            {
                return value <= -59.9f ? "-inf" : juce::String (value, 1);
            })
    ));

    // 2. 로그 스케일 실수형 파라미터 (Cutoff 주파수, 20Hz ~ 20kHz)
    auto freqRange = juce::NormalisableRange<float> (20.0f, 20000.0f, 0.1f);
    freqRange.setSkewForCentre (1000.0f); // 슬라이더 중앙이 1kHz가 되도록 스큐 설정

    layout.add (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { ParamIDs::cutoffHz, 1 },
        "Cutoff Frequency",
        freqRange,
        1000.0f,
        juce::AudioParameterFloatAttributes{}.withLabel ("Hz")
    ));

    // 3. 불리언 파라미터 (On/Off 스위치)
    layout.add (std::make_unique<juce::AudioParameterBool> (
        juce::ParameterID { ParamIDs::filterOn, 1 },
        "Filter Active",
        true
    ));

    // 4. 선택형 파라미터 (필터 모드)
    layout.add (std::make_unique<juce::AudioParameterChoice> (
        juce::ParameterID { ParamIDs::mode, 1 },
        "Filter Mode",
        juce::StringArray { "Low-Pass", "Band-Pass", "High-Pass" },
        0
    ));

    return layout;
}
```

> [!NOTE]
> `ParameterID`의 두 번째 인자인 `versionHint`는 VST3/AU 포맷에서 파라미터 식별자를 안정적으로 생성하는 데 사용됩니다. 플러그인을 업데이트하며 새 파라미터를 추가할 때는 버전을 올리거나(`2`), 기존 파라미터는 원래 숫자를 **절대 바꾸지 말아야** 사용자의 기존 DAW 프로젝트 자동화가 깨지지 않습니다.

### `NormalisableRange`와 스큐(Skew Factor)

인간의 청각은 주파수를 선형(linear)이 아니라 로그(logarithmic) 스케일로 인지합니다. `20Hz ~ 20000Hz`를 선형 슬라이더에 그대로 매핑하면 중앙이 약 `10kHz`가 되어 정작 중요한 저음·중음역(`20Hz ~ 1kHz`)이 슬라이더의 맨 왼쪽 5% 구간에 몰리게 됩니다.

`freqRange.setSkewForCentre(1000.0f)`를 호출하면 내부적으로 지수/로그 곡선 계수가 계산되어 슬라이더의 중앙(정규화 값 `0.5`)이 정확히 `1000Hz`에 놓입니다.

| 파라미터 종류 | 권장 범위 | `setSkewForCentre()` 권장 값 |
| --- | --- | --- |
| 필터 컷오프 주파수 | `20.0f` ~ `20000.0f` Hz | `1000.0f` (또는 `632.0f` 기하평균) |
| 딜레이 타임 | `1.0f` ~ `2000.0f` ms | `250.0f` |
| 컴프레서 어택/릴리스 | `0.1f` ~ `500.0f` ms | `30.0f` |
| 리니어 게인 배율 | `0.0f` ~ `4.0f` | `1.0f` |

## 9.3 프로세서에서 APVTS 소유 및 고속 읽기

`AudioProcessor` 헤더에 `apvts` 멤버와 함께, `processBlock()`에서 매번 문자열 해시 검색을 피하기 위한 **원시 원자적 포인터 캐시**를 선언합니다.

```cpp
// PluginProcessor.h
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>
#include "Parameters.h"

class MyFilterProcessor final : public juce::AudioProcessor
{
public:
    MyFilterProcessor();
    // ... 기본 가상 함수 생략 ...

    juce::AudioProcessorValueTreeState apvts;

private:
    static juce::AudioProcessorValueTreeState::ParameterLayout createParameterLayout();

    // 오디오 스레드용 캐시 포인터 (생성자에서 한 번만 바인딩)
    std::atomic<float>* gainDbParam   = nullptr;
    std::atomic<float>* cutoffHzParam = nullptr;
    std::atomic<float>* filterOnParam = nullptr;
    std::atomic<float>* modeParam     = nullptr;

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MyFilterProcessor)
};
```

```cpp
// PluginProcessor.cpp
MyFilterProcessor::MyFilterProcessor()
    : AudioProcessor (BusesProperties()
                        .withInput  ("Input",  juce::AudioChannelSet::stereo(), true)
                        .withOutput ("Output", juce::AudioChannelSet::stereo(), true)),
      apvts (*this, nullptr, "PARAMETERS", createParameterLayout())
{
    gainDbParam   = apvts.getRawParameterValue (ParamIDs::gainDb);
    cutoffHzParam = apvts.getRawParameterValue (ParamIDs::cutoffHz);
    filterOnParam = apvts.getRawParameterValue (ParamIDs::filterOn);
    modeParam     = apvts.getRawParameterValue (ParamIDs::mode);

    jassert (gainDbParam != nullptr && cutoffHzParam != nullptr
             && filterOnParam != nullptr && modeParam != nullptr);
}
```

`processBlock()` 내부에서는 포인터가 가리키는 `std::atomic<float>`을 `.load()`로 즉시 읽어옵니다. 이 연산은 Lock-Free이며 힙 할당이나 문자열 비교가 전혀 없습니다.

```cpp
void MyFilterProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                      juce::MidiBuffer& midiMessages)
{
    juce::ScopedNoDenormals noDenormals;
    juce::ignoreUnused (midiMessages);

    const float gainDb   = gainDbParam->load (std::memory_order_relaxed);
    const float cutoffHz = cutoffHzParam->load (std::memory_order_relaxed);
    const bool  isOn     = filterOnParam->load (std::memory_order_relaxed) > 0.5f;
    const int   modeIdx  = static_cast<int> (modeParam->load (std::memory_order_relaxed));

    const float gainLinear = juce::Decibels::decibelsToGain (gainDb, -60.0f);

    // 이후 DSP 처리에서 gainLinear, cutoffHz, isOn, modeIdx 사용
    juce::ignoreUnused (cutoffHz, isOn, modeIdx);
    buffer.applyGain (gainLinear);
}
```

> [!TIP]
> `juce::Decibels::decibelsToGain(gainDb, -60.0f)`의 두 번째 인자는 `-infinity`로 취급할 하한값입니다. `gainDb`가 `-60.0f` 이하일 때 정확히 `0.0f`(완전 무음)를 반환해 줍니다.

## 9.4 GUI와 Attachment 양방향 바인딩

에디터에서 슬라이더, 토글 버튼, 콤보박스를 APVTS 파라미터에 연결할 때는 전용 Attachment 클래스를 사용합니다. Attachment는 다음을 자동으로 수행합니다.

1. 초기 파라미터 값을 GUI 컨트롤에 반영
2. 사용자가 마우스로 노브를 잡으면 `beginChangeGesture()`, 놓으면 `endChangeGesture()`를 호스트에 통지 (DAW Touch/Latch 자동화 필수 기능)
3. DAW 자동화로 파라미터가 변하면 GUI 컨트롤 위치를 자동으로 갱신

```cpp
// PluginEditor.h
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>
#include "PluginProcessor.h"

class MyFilterEditor final : public juce::AudioProcessorEditor
{
public:
    explicit MyFilterEditor (MyFilterProcessor& p);
    ~MyFilterEditor() override = default;

    void paint (juce::Graphics&) override;
    void resized() override;

private:
    MyFilterProcessor& audioProcessor;

    // 1. GUI 컴포넌트 먼저 선언
    juce::Slider       gainSlider;
    juce::Slider       cutoffSlider;
    juce::ToggleButton filterToggle { "Filter On" };
    juce::ComboBox     modeBox;

    // 2. Attachment는 반드시 컴포넌트보다 '아래'에 선언!
    using SliderAttachment   = juce::AudioProcessorValueTreeState::SliderAttachment;
    using ButtonAttachment   = juce::AudioProcessorValueTreeState::ButtonAttachment;
    using ComboBoxAttachment = juce::AudioProcessorValueTreeState::ComboBoxAttachment;

    std::unique_ptr<SliderAttachment>   gainAttachment;
    std::unique_ptr<SliderAttachment>   cutoffAttachment;
    std::unique_ptr<ButtonAttachment>   filterAttachment;
    std::unique_ptr<ComboBoxAttachment> modeAttachment;

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MyFilterEditor)
};
```

> [!WARNING]
> **멤버 선언 순서가 생명입니다!** C++은 클래스 멤버를 선언된 순서의 **역순**으로 소멸시킵니다. Attachment가 GUI 컴포넌트보다 먼저 선언되어 있으면, 에디터가 닫힐 때 이미 파괴된 `Slider`를 Attachment가 참조하려 하여 크래시가 발생합니다. **Attachment를 항상 컴포넌트 아래에 선언하세요.**

```cpp
// PluginEditor.cpp
#include "PluginEditor.h"

MyFilterEditor::MyFilterEditor (MyFilterProcessor& p)
    : AudioProcessorEditor (&p), audioProcessor (p)
{
    gainSlider.setSliderStyle (juce::Slider::RotaryHorizontalVerticalDrag);
    gainSlider.setTextBoxStyle (juce::Slider::TextBoxBelow, false, 70, 20);
    addAndMakeVisible (gainSlider);

    cutoffSlider.setSliderStyle (juce::Slider::RotaryHorizontalVerticalDrag);
    cutoffSlider.setTextBoxStyle (juce::Slider::TextBoxBelow, false, 80, 20);
    addAndMakeVisible (cutoffSlider);

    addAndMakeVisible (filterToggle);

    modeBox.addItemList ({ "Low-Pass", "Band-Pass", "High-Pass" }, 1);
    addAndMakeVisible (modeBox);

    // Attachment 연결 (내부적으로 파라미터 범위/단위/텍스트 포맷도 동기화됨)
    gainAttachment   = std::make_unique<SliderAttachment>   (audioProcessor.apvts, ParamIDs::gainDb,   gainSlider);
    cutoffAttachment = std::make_unique<SliderAttachment>   (audioProcessor.apvts, ParamIDs::cutoffHz, cutoffSlider);
    filterAttachment = std::make_unique<ButtonAttachment>   (audioProcessor.apvts, ParamIDs::filterOn, filterToggle);
    modeAttachment   = std::make_unique<ComboBoxAttachment> (audioProcessor.apvts, ParamIDs::mode,     modeBox);

    setSize (440, 260);
}

void MyFilterEditor::paint (juce::Graphics& g)
{
    g.fillAll (juce::Colour (0xff1a1b26));
    g.setColour (juce::Colours::white);
    g.setFont (juce::FontOptions (18.0f, juce::Font::bold));
    g.drawFittedText ("APVTS Filter Controls",
                      getLocalBounds().removeFromTop (40),
                      juce::Justification::centred, 1);
}

void MyFilterEditor::resized()
{
    auto area = getLocalBounds().reduced (20);
    area.removeFromTop (30);

    auto topRow = area.removeFromTop (140);
    gainSlider.setBounds   (topRow.removeFromLeft (topRow.getWidth() / 2).reduced (10));
    cutoffSlider.setBounds (topRow.reduced (10));

    auto bottomRow = area.reduced (10);
    filterToggle.setBounds (bottomRow.removeFromLeft (140));
    modeBox.setBounds      (bottomRow.reduced (4, 8));
}
```

## 9.5 상태 저장과 복원 미리보기

APVTS를 사용하면 DAW 프로젝트 저장(`getStateInformation`)과 불러오기(`setStateInformation`)가 매우 간결해집니다. (심화 프리셋/버전 마이그레이션은 14장에서 다룹니다.)

```cpp
void MyFilterProcessor::getStateInformation (juce::MemoryBlock& destData)
{
    auto state = apvts.copyState();
    std::unique_ptr<juce::XmlElement> xml (state.createXml());
    copyXmlToBinary (*xml, destData);
}

void MyFilterProcessor::setStateInformation (const void* data, int sizeInBytes)
{
    std::unique_ptr<juce::XmlElement> xmlState (getXmlFromBinary (data, sizeInBytes));
    if (xmlState != nullptr && xmlState->hasTagName (apvts.state.getType()))
        apvts.replaceState (juce::ValueTree::fromXml (*xmlState));
}
```

## 9.6 흔한 실수와 모범 사례

1. **`parameterChanged()`를 오디오 스레드 알림용으로 남용**: `APVTS::Listener::parameterChanged()` 콜백은 오디오 스레드에서 호출될 수도, 메시지 스레드에서 호출될 수도 있습니다. 콜백 안에서 무거운 계수 계산이나 메모리 할당, 직접적인 GUI 업데이트를 하면 안 됩니다. 단순한 파라미터 변경 플래그(`std::atomic<bool> dirty{true};`)만 세우거나 `processBlock()`에서 `getRawParameterValue()`로 폴링하세요.
2. **Attachment 생성 전에 `ComboBox` 아이템을 비워둠**: `ComboBoxAttachment`를 연결할 때는 반드시 아이템 목록을 먼저 `addItemList()`로 채워야 인덱스 매핑이 정상 동작합니다.
3. **문자열 파라미터 ID 중복 또는 오타**: 오타가 나도 컴파일 에러가 나지 않고 런타임에 `nullptr`가 반환됩니다. 반드시 `ParamIDs` 상수와 `jassert`를 함께 사용하세요.

## 요약

- APVTS는 DAW 자동화, Undo/Redo, GUI 양방향 동기화, 상태 직렬화를 통합 제공하는 표준 파라미터 관리 계층입니다.
- `ParameterLayout`에는 `ParameterID { id, versionHint }`를 사용해 `AudioParameterFloat`, `AudioParameterInt`, `AudioParameterBool`, `AudioParameterChoice`를 등록합니다.
- 주파수/시간 파라미터에는 `NormalisableRange::setSkewForCentre()`를 적용해 청각적으로 자연스러운 조작감을 확보합니다.
- `processBlock()`에서는 `getRawParameterValue()`로 캐시한 `std::atomic<float>*`를 읽어 할당 없이 파라미터를 참조합니다.
- GUI의 `SliderAttachment` / `ButtonAttachment` / `ComboBoxAttachment`는 소멸 순서 사고를 방지하기 위해 반드시 GUI 컴포넌트 멤버 **아래**에 선언합니다.

## 연습문제

1. **Q(Resonance) 파라미터 추가**: `MyFilterProcessor`에 `0.1f` ~ `10.0f` 범위, 중앙값 `0.707f`(Butterworth 기본값) 스큐를 가진 `resonance` 파라미터를 추가하고, 에디터에 회전 노브와 `SliderAttachment`를 연결해 보세요.
2. **커스텀 텍스트 포맷터**: `cutoffHz` 파라미터의 `withStringFromValueFunction`을 작성하여 `1000Hz` 미만은 `"450 Hz"`, `1000Hz` 이상은 `"2.45 kHz"`처럼 보기 좋게 표시되도록 만들어 보세요.
3. **dB ↔ Linear 변환 검증**: `gainDb` 파라미터가 `-60.0f`일 때 `-inf`가 표시되고 출력 샘플이 정확히 `0.0f`가 되도록 구현하고, `0.0f dB`일 때 배율이 `1.0f`, `+6.0f dB`일 때 약 `1.995f`가 되는지 확인해 보세요.
4. **Undo/Redo 연결**: `AudioProcessor`에 `juce::UndoManager undoManager;` 멤버를 추가해 APVTS 생성자에 전달하고, 에디터에 `Undo` / `Redo` 버튼을 추가하여 파라미터 변경 내역을 되돌려 보세요.

---

[◀ 이전: 8장. AudioProcessor와 오디오 플러그인 아키텍처](ch08-AudioProcessor와오디오플러그인아키텍처.md) | [📖 목차](00-목차.md) | [다음: 10장. DSP 기초: 오실레이터와 게인/패닝 ▶](ch10-DSP기초_오실레이터와게인_패닝.md)
