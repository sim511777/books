# 8장. AudioProcessor와 오디오 플러그인 아키텍처

[◀ 이전: 7장. 실시간 오디오 스레드 안전성과 Lock-Free](ch07-실시간오디오스레드안전성과LockFree.md) | [📖 목차](00-목차.md) | [다음: 9장. APVTS 파라미터 관리와 자동화 ▶](ch09-APVTS파라미터관리와자동화.md)

---

지금까지 학습한 `AudioAppComponent`는 독립 실행형 오디오 애플리케이션에 적합하지만, Ableton Live, Logic Pro, Cubase, FL Studio, Reaper 같은 DAW(Digital Audio Workstation) 안에서 동작하는 오디오 플러그인(VST3, AU, AAX 등)을 만들려면 JUCE의 플러그인 추상화 계층인 `juce::AudioProcessor`와 `juce::AudioProcessorEditor`를 사용해야 합니다.

이 장에서는 DAW 호스트가 플러그인을 로드하고 실행하는 전체 아키텍처, `AudioProcessor`의 생명주기, 멀티 버스 레이아웃 협상, 그리고 오디오 스레드와 GUI 에디터의 안전한 분리 구조를 심도 있게 다룹니다.

## 8.1 오디오 플러그인 아키텍처 개요

JUCE는 단일 C++ 코드베이스로 VST3, AU(Audio Unit), AAX, LV2, 그리고 Standalone 실행 파일까지 동시에 빌드할 수 있도록 **포맷 래퍼(Format Wrapper)** 패턴을 사용합니다. 개발자는 오직 `juce::AudioProcessor`를 상속받아 DSP 로직을 작성하고, `juce::AudioProcessorEditor`를 상속받아 UI를 작성하면 됩니다.

```mermaid
flowchart TB
    subgraph DAW["DAW 호스트 (Ableton / Logic / Cubase / Reaper)"]
        HOST_AUDIO["호스트 오디오 엔진\n(실시간 스레드)"]
        HOST_UI["호스트 창 관리자\n(메시지 스레드)"]
    end

    subgraph WRAP["JUCE 포맷 래퍼 (VST3 / AU / AAX / Standalone)"]
        W_PROC["VST3/AU 클라이언트 인터페이스"]
        W_EDIT["네이티브 뷰 호스팅 (HWND / NSView)"]
    end

    subgraph PLUGIN["개발자 플러그인 코드"]
        PROC["MyAudioProcessor\n(: juce::AudioProcessor)"]
        EDIT["MyAudioProcessorEditor\n(: juce::AudioProcessorEditor)"]
    end

    HOST_AUDIO <--> W_PROC
    W_PROC <--> PROC
    HOST_UI <--> W_EDIT
    W_EDIT <--> EDIT
    EDIT -. "파라미터 / Atomic / FIFO" .-> PROC
```

핵심 설계 원칙은 **소유권의 단방향성**입니다.

- `AudioProcessor`는 DAW가 플러그인 인스턴스를 트랙에 삽입할 때 생성되어, 트랙에서 제거하거나 프로젝트를 닫을 때까지 살아 있습니다.
- `AudioProcessorEditor`는 사용자가 플러그인 창을 열 때만 생성되고, 창을 닫으면 즉시 파괴됩니다. **창이 닫혀 있어도 오디오는 계속 처리되어야 합니다.**
- 따라서 모든 DSP 상태, 파라미터 값, 프리셋 데이터는 반드시 `AudioProcessor`가 소유해야 하며, `AudioProcessorEditor`는 프로세서에 대한 참조만 보관해야 합니다.

| 구분 | `AudioAppComponent` | `AudioProcessor` + `AudioProcessorEditor` |
| --- | --- | --- |
| 실행 환경 | 독립 실행형 앱 | VST3, AU, AAX, LV2, Standalone |
| 오디오 장치 제어 | `AudioDeviceManager` 직접 관리 | DAW 호스트가 오디오 버퍼 공급 |
| DSP와 GUI 결합도 | 단일 클래스에 공존 | 엄격히 분리 (에디터는 선택적·임시적) |
| 파라미터 자동화/상태 저장 | 직접 구현 필요 | 호스트 자동화·XML/바이너리 직렬화 표준 지원 |
| 진입점 팩토리 | `START_JUCE_APPLICATION` | `createPluginFilter()` |

## 8.2 CMake로 플러그인 타깃 구성하기

JUCE 8에서는 Projucer 대신 CMake의 `juce_add_plugin()` 함수를 사용하는 것이 현대적인 표준입니다. 다음은 스테레오 이펙트 플러그인의 기본 `CMakeLists.txt` 예시입니다.

```cmake
cmake_minimum_required(VERSION 3.22)
project(SimpleGainPlugin VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# JUCE가 서브모듈 또는 FetchContent로 준비되었다고 가정
add_subdirectory(JUCE)

juce_add_plugin(SimpleGainPlugin
    COMPANY_NAME "MyAudioLab"
    BUNDLE_ID "com.myaudiolab.simplegain"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    PLUGIN_MANUFACTURER_CODE MaLb
    PLUGIN_CODE Sg01
    FORMATS VST3 Standalone
    PRODUCT_NAME "Simple Gain"
)

target_sources(SimpleGainPlugin
    PRIVATE
        Source/PluginProcessor.cpp
        Source/PluginEditor.cpp
)

target_compile_definitions(SimpleGainPlugin
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(SimpleGainPlugin
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
```

> [!IMPORTANT]
> `PLUGIN_MANUFACTURER_CODE`와 `PLUGIN_CODE`는 정확히 4글자(FourCC)여야 하며, `PLUGIN_CODE`에는 **반드시 대문자가 최소 1개 포함**되어야 합니다. Logic Pro(AU) 검증 도구인 `auval`은 이 규칙을 엄격하게 검사합니다.

## 8.3 `AudioProcessor`의 생명주기

호스트가 플러그인을 로드하고 실행할 때 호출되는 주요 가상 함수의 흐름은 다음과 같습니다.

```mermaid
flowchart LR
    A["createPluginFilter()"] --> B["생성자\n(버스/파라미터 초기화)"]
    B --> C["isBusesLayoutSupported()"]
    C --> D["prepareToPlay(sr, blockSize)"]
    D --> E["processBlock(buffer, midi)"]
    E -->|반복 호출| E
    E --> F["releaseResources()"]
    F -. "샘플레이트 변경 시" .-> D
    F --> G["소멸자"]
```

각 콜백의 책임과 실행 스레드는 반드시 숙지해야 합니다.

| 콜백 함수 | 실행 스레드 | 주요 역할 | 메모리 할당 허용 여부 |
| --- | --- | --- | --- |
| `createPluginFilter()` | 메시지 스레드 | 프로세서 인스턴스 생성 (전역 팩토리) | 가능 |
| `isBusesLayoutSupported()` | 메시지/호스트 스레드 | 모노·스테레오·사이드체인 버스 지원 여부 반환 | 지양 |
| `prepareToPlay(sampleRate, samplesPerBlock)` | 비실시간/준비 스레드 | DSP 계수 계산, 딜레이 버퍼 등 메모리 사전 할당 | **가능 (권장 위치)** |
| `processBlock(buffer, midiMessages)` | **실시간 오디오 스레드** | 실제 오디오/MIDI 샘플 처리 | **절대 금지** |
| `processBlockBypassed(buffer, midiMessages)` | **실시간 오디오 스레드** | 바이패스 상태에서의 처리 (예: 레이턴시 보정) | **절대 금지** |
| `releaseResources()` | 비실시간 스레드 | 재생 중지 시 임시 리소스 해제 | 해제 가능 |
| `createEditor()` | 메시지 스레드 | GUI 에디터 생성 및 반환 | 가능 |

> [!WARNING]
> 호스트에 따라 `prepareToPlay()`가 여러 번 연속 호출되거나, `samplesPerBlock`보다 **더 작은** 버퍼(또는 일부 DAW에서 드물게 **더 큰** 버퍼)가 `processBlock()`에 전달될 수 있습니다. 버퍼 크기가 `samplesPerBlock` 이하라는 가정을 맹신하지 말고 항상 `buffer.getNumSamples()`를 기준으로 루프를 돌려야 합니다.

## 8.4 버스 레이아웃 협상 (`BusesProperties`)

오디오 플러그인은 모노(1→1), 스테레오(2→2), 모노→스테레오(1→2), 혹은 컴프레서의 사이드체인(메인 2 + 사이드체인 2 → 출력 2)처럼 다양한 채널 구성을 가질 수 있습니다.

### 생성자에서 기본 버스 선언

```cpp
// PluginProcessor.h
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>

class SimpleGainProcessor final : public juce::AudioProcessor
{
public:
    SimpleGainProcessor();
    ~SimpleGainProcessor() override = default;

    void prepareToPlay (double sampleRate, int samplesPerBlock) override;
    void releaseResources() override;
    bool isBusesLayoutSupported (const BusesLayout& layouts) const override;

    void processBlock (juce::AudioBuffer<float>&, juce::MidiBuffer&) override;
    void processBlockBypassed (juce::AudioBuffer<float>&, juce::MidiBuffer&) override;

    juce::AudioProcessorEditor* createEditor() override;
    bool hasEditor() const override { return true; }

    const juce::String getName() const override { return JucePlugin_Name; }

    bool acceptsMidi() const override { return false; }
    bool producesMidi() const override { return false; }
    bool isMidiEffect() const override { return false; }
    double getTailLengthSeconds() const override { return 0.0; }

    int getNumPrograms() override { return 1; }
    int getCurrentProgram() override { return 0; }
    void setCurrentProgram (int) override {}
    const juce::String getProgramName (int) override { return {}; }
    void changeProgramName (int, const juce::String&) override {}

    void getStateInformation (juce::MemoryBlock& destData) override;
    void setStateInformation (const void* data, int sizeInBytes) override;

private:
    std::atomic<float> gainLinear { 1.0f };

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (SimpleGainProcessor)
};
```

```cpp
// PluginProcessor.cpp (생성자 및 버스 협상)
#include "PluginProcessor.h"
#include "PluginEditor.h"

SimpleGainProcessor::SimpleGainProcessor()
    : AudioProcessor (BusesProperties()
                        .withInput  ("Input",  juce::AudioChannelSet::stereo(), true)
                        .withOutput ("Output", juce::AudioChannelSet::stereo(), true))
{
}

bool SimpleGainProcessor::isBusesLayoutSupported (const BusesLayout& layouts) const
{
    const auto mainOut = layouts.getMainOutputChannelSet();

    // 모노 또는 스테레오 출력만 허용
    if (mainOut != juce::AudioChannelSet::mono()
        && mainOut != juce::AudioChannelSet::stereo())
    {
        return false;
    }

    // 이펙트 플러그인: 입력과 출력의 채널 구성이 동일해야 함
    if (mainOut != layouts.getMainInputChannelSet())
        return false;

    return true;
}
```

### 사이드체인 입력을 추가하는 경우

다이나믹스 이펙트나 덕킹(ducking) 플러그인처럼 외부 키 신호가 필요하면 `BusesProperties`에 비활성 기본값(`false`)으로 입력 버스를 추가하고, `processBlock()`에서 `getBusBuffer()`로 안전하게 접근합니다.

```cpp
// 생성자
AudioProcessor (BusesProperties()
                    .withInput  ("Input",     juce::AudioChannelSet::stereo(), true)
                    .withOutput ("Output",    juce::AudioChannelSet::stereo(), true)
                    .withInput  ("Sidechain", juce::AudioChannelSet::stereo(), false))

// processBlock 내부에서 사이드체인 버스 읽기
auto mainInput  = getBusBuffer (buffer, true, 0);
auto sidechain  = getBusBuffer (buffer, true, 1);
const bool hasSidechain = (sidechain.getNumChannels() > 0);
```

## 8.5 `processBlock()`의 표준 방어 패턴

실시간 오디오 콜백인 `processBlock()`에서는 CPU 성능 이상, NaN/Denormal 폭주, 미사용 채널의 가비지 데이터 출력을 막기 위해 다음 패턴을 습관화해야 합니다.

```cpp
void SimpleGainProcessor::prepareToPlay (double sampleRate, int samplesPerBlock)
{
    juce::ignoreUnused (sampleRate, samplesPerBlock);
    // 필요 시 이 지점에서 DSP 객체를 초기화하고 내부 버퍼를 할당합니다.
    // 예: filter.prepare ({ sampleRate, static_cast<juce::uint32> (samplesPerBlock),
    //                      static_cast<juce::uint32> (getTotalNumOutputChannels()) });
}

void SimpleGainProcessor::releaseResources()
{
    // 재생 종료 시 임시 상태를 비우거나 리소스를 정리합니다.
}

void SimpleGainProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                        juce::MidiBuffer& midiMessages)
{
    // 1. Denormal(비정규 부동소수점) 수를 0으로 플러시하여 CPU 스파이크 방지
    juce::ScopedNoDenormals noDenormals;
    juce::ignoreUnused (midiMessages);

    const auto totalNumInputChannels  = getTotalNumInputChannels();
    const auto totalNumOutputChannels = getTotalNumOutputChannels();
    const auto numSamples             = buffer.getNumSamples();

    // 2. 입력 채널보다 출력 채널이 많을 경우, 잉여 출력 채널의 쓰레기 값 제거
    for (int ch = totalNumInputChannels; ch < totalNumOutputChannels; ++ch)
        buffer.clear (ch, 0, numSamples);

    // 3. 파라미터 값을 원자적으로 읽기
    const float currentGain = gainLinear.load (std::memory_order_relaxed);

    // 4. 실제 오디오 처리
    for (int ch = 0; ch < totalNumInputChannels; ++ch)
    {
        auto* channelData = buffer.getWritePointer (ch);
        for (int i = 0; i < numSamples; ++i)
            channelData[i] *= currentGain;
    }
}

void SimpleGainProcessor::processBlockBypassed (juce::AudioBuffer<float>& buffer,
                                                juce::MidiBuffer& midiMessages)
{
    // 기본 구현은 입력을 그대로 통과시킵니다.
    // 플러그인이 레이턴시를 발생시킨다면 여기서 동일한 지연만큼만 통과시켜야 합니다.
    juce::AudioProcessor::processBlockBypassed (buffer, midiMessages);
}
```

> [!TIP]
> `juce::AudioBuffer<float>::applyGain(currentGain)` 또는 10장에서 다룰 `juce::SmoothedValue`와 결합하면 코드가 간결해지고 SIMD 가속 이점까지 얻을 수 있습니다. 또한 실수형 64비트(`double`) 호스트를 명시적으로 지원하려면 `supportsDoublePrecisionProcessing()`을 오버라이드하고 `processBlock(AudioBuffer<double>&, MidiBuffer&)`를 함께 구현해야 합니다.

### 레이턴시와 테일 길이 보고

- **레이턴시(`setLatencySamples`)**: 선형 위상 EQ나 룩어헤드(Lookahead) 리미터처럼 내부 버퍼링으로 지연이 발생하면 `prepareToPlay()`에서 `setLatencySamples(latencyInSamples)`를 호출합니다. DAW는 이를 읽어 자동 지연 보상(PDC, Plugin Delay Compensation)을 수행합니다.
- **테일 길이(`getTailLengthSeconds`)**: 리버브나 딜레이처럼 입력이 멈춘 뒤에도 잔향이 남는 이펙트는 초 단위로 테일 길이를 반환해야 DAW가 오프라인 바운스 시 잔향을 중간에 자르지 않습니다.

## 8.6 `AudioProcessorEditor`와 팩토리 함수 연결

에디터는 `AudioProcessor`의 참조를 받아 생성됩니다. 반대로 `AudioProcessor` 내부에 `AudioProcessorEditor*` 멤버를 직접 들고 생명주기를 관리하려 해서는 안 됩니다. (필요하면 `getActiveEditor()`를 사용하되, 항상 `nullptr` 가능성을 검사해야 합니다.)

```cpp
// PluginEditor.h
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>
#include "PluginProcessor.h"

class SimpleGainEditor final : public juce::AudioProcessorEditor
{
public:
    explicit SimpleGainEditor (SimpleGainProcessor& p);
    ~SimpleGainEditor() override = default;

    void paint (juce::Graphics&) override;
    void resized() override;

private:
    SimpleGainProcessor& audioProcessor;

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (SimpleGainEditor)
};
```

```cpp
// PluginEditor.cpp
#include "PluginEditor.h"

SimpleGainEditor::SimpleGainEditor (SimpleGainProcessor& p)
    : AudioProcessorEditor (&p), audioProcessor (p)
{
    setSize (400, 220);
    setResizable (true, true);
    setResizeLimits (300, 180, 800, 480);
}

void SimpleGainEditor::paint (juce::Graphics& g)
{
    g.fillAll (juce::Colour (0xff1e1f26));

    g.setColour (juce::Colours::white);
    g.setFont (juce::FontOptions (20.0f, juce::Font::bold));
    g.drawFittedText ("Simple Gain (JUCE 8)",
                      getLocalBounds().reduced (16),
                      juce::Justification::centredTop, 1);
}

void SimpleGainEditor::resized()
{
    // 컴포넌트 배치 로직 (9장에서 슬라이더 및 APVTS Attachment 연결)
}
```

마지막으로 `PluginProcessor.cpp` 하단에 에디터 생성 메서드와 호스트 진입점인 `createPluginFilter()`를 정의합니다.

```cpp
juce::AudioProcessorEditor* SimpleGainProcessor::createEditor()
{
    return new SimpleGainEditor (*this);
}

void SimpleGainProcessor::getStateInformation (juce::MemoryBlock& destData)
{
    juce::ignoreUnused (destData);
    // 14장에서 XML / ValueTree 직렬화로 구현합니다.
}

void SimpleGainProcessor::setStateInformation (const void* data, int sizeInBytes)
{
    juce::ignoreUnused (data, sizeInBytes);
}

// 호스트가 플러그인 인스턴스를 만들 때 호출하는 전역 팩토리 함수
juce::AudioProcessor* JUCE_CALLTYPE createPluginFilter()
{
    return new SimpleGainProcessor();
}
```

## 8.7 흔한 실수와 모범 사례

1. **에디터에 DSP 상태를 저장하는 실수**: 플러그인 창을 닫으면 오디오가 멈추거나 상태가 초기화됩니다. 상태는 언제나 `AudioProcessor`가 소유해야 합니다.
2. **생성자에서 `getSampleRate()` 호출**: 생성 시점에는 호스트가 샘플레이트를 알려주지 않았으므로 `0.0`이 반환됩니다. 샘플레이트 의존 계산은 반드시 `prepareToPlay()`에서 수행하세요.
3. **고정 채널 수 가정(`channel 0`, `channel 1`)**: 모노 트랙에 플러그인이 삽입되었을 때 `buffer.getWritePointer(1)`을 호출하면 즉시 크래시(또는 UB)가 발생합니다.
4. **미니멀한 `ScopedNoDenormals` 누락**: IIR 필터나 리버브가 무음 구간에서 Denormal 수치에 빠지면 CPU 사용량이 10배 이상 치솟을 수 있습니다.

## 요약

- JUCE의 플러그인 아키텍처는 단일 `AudioProcessor`와 `AudioProcessorEditor` 쌍을 VST3, AU, AAX, Standalone 래퍼로 감싸는 구조입니다.
- `AudioProcessor`는 트랙이 살아 있는 동안 유지되며 모든 오디오/파라미터 상태를 소유하는 반면, `AudioProcessorEditor`는 창을 열고 닫을 때마다 생성·파괴됩니다.
- `BusesProperties`와 `isBusesLayoutSupported()`로 채널 구성을 협상하고, `prepareToPlay()`에서 리소스를 준비하며, `processBlock()`에서는 `ScopedNoDenormals`와 잉여 출력 채널 클리어 패턴을 반드시 지킵니다.
- 지연이 발생하는 플러그인은 `setLatencySamples()`, 잔향이 남는 플러그인은 `getTailLengthSeconds()`를 호스트에 보고해야 합니다.

## 연습문제

1. **모노→스테레오 확장**: `isBusesLayoutSupported()`를 수정하여 모노 입력·모노 출력(1→1), 스테레오 입력·스테레오 출력(2→2)뿐만 아니라 모노 입력·스테레오 출력(1→2)도 허용하도록 작성해 보세요. 그리고 `processBlock()`에서 모노 입력을 좌·우 출력 채널에 동일하게 복사해 보세요.
2. **사이드체인 버스 추가**: 컴프레서용 플러그인 스켈레톤을 가정하고, `BusesProperties`에 비활성 기본값의 스테레오 `"Sidechain"` 입력 버스를 추가해 보세요. 사이드체인이 활성화되었을 때만 해당 버스의 피크 레벨을 계산하는 코드를 작성하세요.
3. **바이패스 안전성 검토**: `processBlock()`과 `processBlockBypassed()`의 차이를 설명하고, 256샘플의 내부 룩어헤드 딜레이를 가진 리미터가 `processBlockBypassed()`에서 해야 할 일을 정리해 보세요.
4. **CMake 플러그인 코드 검증**: `PLUGIN_MANUFACTURER_CODE`와 `PLUGIN_CODE`에 잘못된 값을 넣었을 때 어떤 호스트/포맷에서 문제가 발생하는지 확인하고, 본인만의 규칙에 맞는 유효한 `juce_add_plugin()` 선언을 작성해 보세요.

---

[◀ 이전: 7장. 실시간 오디오 스레드 안전성과 Lock-Free](ch07-실시간오디오스레드안전성과LockFree.md) | [📖 목차](00-목차.md) | [다음: 9장. APVTS 파라미터 관리와 자동화 ▶](ch09-APVTS파라미터관리와자동화.md)
