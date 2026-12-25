# 18장. 실전 신스 및 이펙트 VST3 플러그인 프로젝트

[◀ 이전: 17장. CPU 성능 최적화와 SIMD, 프로파일링](ch17-CPU성능최적화와SIMD_프로파일링.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 모든 기술 — **CMake 빌드**, **APVTS 파라미터 관리**, **실시간 스레드 안전성**, **`juce::Synthesiser` 기반 폴리포닉 신스**, **`juce_dsp` 필터와 딜레이**, **상태 저장/복원**, **GUI 바인딩**, **성능 최적화(`ScopedNoDenormals`)**, **`pluginval` 검증** — 을 하나로 결합해 **실전에서 바로 빌드하고 DAW에 로드할 수 있는 VST3/AU/Standalone 플러그인 `MiniSynthDelay`**를 완성합니다.

---

## 18.1 프로젝트 아키텍처와 신호 흐름

`MiniSynthDelay`는 **8보이스 폴리포닉 신시사이저** 뒤에 **TPT(Topology-Preserving Transform) 로우패스 필터**, **스테레오 피드백 딜레이**, 그리고 **마스터 게인**을 직렬로 연결한 하이브리드 악기+이펙트 플러그인입니다.

```text
[MIDI Input]
     │
     ▼
┌──────────────────────────────┐
│  juce::Synthesiser (8 Voices)│  ← Waveform (Saw / Sine), ADSR
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│  StateVariableTPTFilter (LP) │  ← Cutoff (20~20000 Hz), Resonance
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│  Stereo DelayLine + Feedback │  ← Delay Time (ms), Feedback, Wet Mix
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│  Master Gain (Smoothed)      │  ← Gain (dB)
└──────────────┬───────────────┘
               ▼
        [Stereo Output]
```

### 디렉터리 구조

```text
MiniSynthDelay/
├── CMakeLists.txt
├── JUCE/                      # JUCE 8 서브모듈
└── Source/
    ├── SynthVoice.h           # 오실레이터 + ADSR 보이스
    ├── PluginProcessor.h
    ├── PluginProcessor.cpp
    ├── PluginEditor.h
    └── PluginEditor.cpp
```

### `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.22)
project(MiniSynthDelay VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(JUCE)

set(PLUGIN_FORMATS VST3 Standalone)
if(APPLE)
    list(APPEND PLUGIN_FORMATS AU)
endif()

juce_add_plugin(MiniSynthDelay
    COMPANY_NAME "KAudioLabs"
    BUNDLE_ID "com.kaudiolabs.minisynthdelay"
    PLUGIN_MANUFACTURER_CODE Kalb
    PLUGIN_CODE Msdl
    FORMATS ${PLUGIN_FORMATS}
    PRODUCT_NAME "MiniSynthDelay"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS TRUE
    COPY_PLUGIN_AFTER_BUILD OFF
    VST3_CATEGORIES Instrument Synth Delay
    AU_MAIN_TYPE kAudioUnitType_MusicDevice
)

target_sources(MiniSynthDelay
    PRIVATE
        Source/PluginProcessor.cpp
        Source/PluginEditor.cpp
)

target_compile_definitions(MiniSynthDelay
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_DISPLAY_SPLASH_SCREEN=0
)

target_link_libraries(MiniSynthDelay
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
```

---

## 18.2 폴리포닉 보이스 구현: `Source/SynthVoice.h`

`juce::SynthesiserSound`와 `juce::SynthesiserVoice`를 상속하여 파형(Saw / Sine)과 ADSR 엔벨로프를 처리합니다. 실시간 안전성을 위해 `prepare()` 시점에만 `ProcessSpec`을 적용하고, `renderNextBlock()` 안에서는 동적 메모리 할당을 전혀 하지 않습니다.

```cpp
#pragma once
#include <juce_audio_basics/juce_audio_basics.h>
#include <juce_dsp/juce_dsp.h>

class SynthSound final : public juce::SynthesiserSound
{
public:
    bool appliesToNote (int) override    { return true; }
    bool appliesToChannel (int) override { return true; }
};

class SynthVoice final : public juce::SynthesiserVoice
{
public:
    SynthVoice()
    {
        osc.initialise ([] (float x) { return x / juce::MathConstants<float>::pi; }, 128);
    }

    bool canPlaySound (juce::SynthesiserSound* sound) override
    {
        return dynamic_cast<SynthSound*> (sound) != nullptr;
    }

    void prepare (double sampleRate, int samplesPerBlock, int numChannels)
    {
        adsr.setSampleRate (sampleRate);

        juce::dsp::ProcessSpec spec {
            sampleRate,
            static_cast<juce::uint32> (samplesPerBlock),
            static_cast<juce::uint32> (numChannels)
        };
        osc.prepare (spec);
        gain.prepare (spec);
        gain.setGainLinear (0.25f);
        isPrepared = true;
    }

    void setWaveform (int waveformIndex)
    {
        if (waveformIndex == currentWaveform)
            return;

        currentWaveform = waveformIndex;
        if (waveformIndex == 0)
            osc.initialise ([] (float x) { return x / juce::MathConstants<float>::pi; }, 128); // Saw
        else
            osc.initialise ([] (float x) { return std::sin (x); }, 128);                         // Sine
    }

    void setAdsrParams (float attack, float decay, float sustain, float release) noexcept
    {
        adsrParams = { attack, decay, sustain, release };
        adsr.setParameters (adsrParams);
    }

    void startNote (int midiNoteNumber, float velocity,
                    juce::SynthesiserSound*, int) override
    {
        osc.setFrequency (static_cast<float> (juce::MidiMessage::getMidiNoteInHertz (midiNoteNumber)));
        gain.setGainLinear (velocity * 0.25f);
        adsr.noteOn();
    }

    void stopNote (float, bool allowTailOff) override
    {
        adsr.noteOff();
        if (! allowTailOff || ! adsr.isActive())
            clearCurrentNote();
    }

    void pitchWheelMoved (int) override {}
    void controllerMoved (int, int) override {}

    void renderNextBlock (juce::AudioBuffer<float>& outputBuffer,
                          int startSample, int numSamples) override
    {
        jassert (isPrepared);
        if (! isVoiceActive())
            return;

        if (voiceBuffer.getNumSamples() < numSamples ||
            voiceBuffer.getNumChannels() < outputBuffer.getNumChannels())
        {
            // prepare()에서 충분히 크게 확보하므로 일반적인 실시간 경로에서는 호출되지 않음
            return;
        }

        voiceBuffer.setSize (outputBuffer.getNumChannels(), numSamples, false, false, true);
        voiceBuffer.clear();

        juce::dsp::AudioBlock<float> block (voiceBuffer);
        juce::dsp::ProcessContextReplacing<float> context (block);
        osc.process (context);
        gain.process (context);

        adsr.applyEnvelopeToBuffer (voiceBuffer, 0, numSamples);

        for (int ch = 0; ch < outputBuffer.getNumChannels(); ++ch)
            outputBuffer.addFrom (ch, startSample, voiceBuffer, ch, 0, numSamples);

        if (! adsr.isActive())
            clearCurrentNote();
    }

    void allocateTempBuffer (int numChannels, int maxBlockSize)
    {
        voiceBuffer.setSize (numChannels, maxBlockSize);
    }

private:
    juce::dsp::Oscillator<float> osc;
    juce::dsp::Gain<float> gain;
    juce::ADSR adsr;
    juce::ADSR::Parameters adsrParams { 0.01f, 0.1f, 0.8f, 0.25f };
    juce::AudioBuffer<float> voiceBuffer;
    int currentWaveform { 0 };
    bool isPrepared { false };
};
```

> **주의 (실시간 메모리 할당 방지)**
> `renderNextBlock()`에서 `voiceBuffer.setSize()`를 호출하면 힙 할당이 일어날 수 있습니다. 반드시 `prepareToPlay()`에서 `allocateTempBuffer()`로 최대 버퍼 크기를 미리 확보하고, `renderNextBlock()`에서는 크기를 넘기지 않도록 방어해야 합니다.

---

## 18.3 오디오 프로세서: `Source/PluginProcessor.h` & `.cpp`

### `Source/PluginProcessor.h`

```cpp
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>
#include <juce_dsp/juce_dsp.h>
#include "SynthVoice.h"

class MiniSynthDelayProcessor final : public juce::AudioProcessor
{
public:
    MiniSynthDelayProcessor();
    ~MiniSynthDelayProcessor() override = default;

    void prepareToPlay (double sampleRate, int samplesPerBlock) override;
    void releaseResources() override {}

    bool isBusesLayoutSupported (const BusesLayout& layouts) const override;
    void processBlock (juce::AudioBuffer<float>&, juce::MidiBuffer&) override;

    juce::AudioProcessorEditor* createEditor() override;
    bool hasEditor() const override { return true; }

    const juce::String getName() const override { return JucePlugin_Name; }
    bool acceptsMidi() const override  { return true; }
    bool producesMidi() const override { return false; }
    bool isMidiEffect() const override { return false; }
    double getTailLengthSeconds() const override { return 2.0; }

    int getNumPrograms() override { return 1; }
    int getCurrentProgram() override { return 0; }
    void setCurrentProgram (int) override {}
    const juce::String getProgramName (int) override { return {}; }
    void changeProgramName (int, const juce::String&) override {}

    void getStateInformation (juce::MemoryBlock& destData) override;
    void setStateInformation (const void* data, int sizeInBytes) override;

    static juce::AudioProcessorValueTreeState::ParameterLayout createParameterLayout();

    juce::AudioProcessorValueTreeState apvts;
    juce::MidiKeyboardState keyboardState;

private:
    static constexpr int numVoices = 8;
    static constexpr int maxDelaySamples = 192000; // 최대 96kHz에서 2초

    juce::Synthesiser synth;
    juce::dsp::StateVariableTPTFilter<float> filter;
    juce::dsp::DelayLine<float, juce::dsp::DelayLineInterpolationTypes::Linear> delayLine { maxDelaySamples };
    juce::SmoothedValue<float, juce::ValueSmoothingTypes::Linear> smoothedDelaySamples;
    juce::SmoothedValue<float, juce::ValueSmoothingTypes::Linear> smoothedGain;

    std::atomic<float>* waveParam     = nullptr;
    std::atomic<float>* attackParam   = nullptr;
    std::atomic<float>* decayParam    = nullptr;
    std::atomic<float>* sustainParam  = nullptr;
    std::atomic<float>* releaseParam  = nullptr;
    std::atomic<float>* cutoffParam   = nullptr;
    std::atomic<float>* resParam      = nullptr;
    std::atomic<float>* delayMsParam  = nullptr;
    std::atomic<float>* feedbackParam = nullptr;
    std::atomic<float>* mixParam      = nullptr;
    std::atomic<float>* gainDbParam   = nullptr;

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MiniSynthDelayProcessor)
};
```

### `Source/PluginProcessor.cpp`

```cpp
#include "PluginProcessor.h"
#include "PluginEditor.h"

MiniSynthDelayProcessor::MiniSynthDelayProcessor()
    : AudioProcessor (BusesProperties().withOutput ("Output", juce::AudioChannelSet::stereo(), true)),
      apvts (*this, nullptr, "PARAMETERS", createParameterLayout())
{
    for (int i = 0; i < numVoices; ++i)
        synth.addVoice (new SynthVoice());
    synth.addSound (new SynthSound());

    waveParam     = apvts.getRawParameterValue ("waveform");
    attackParam   = apvts.getRawParameterValue ("attack");
    decayParam    = apvts.getRawParameterValue ("decay");
    sustainParam  = apvts.getRawParameterValue ("sustain");
    releaseParam  = apvts.getRawParameterValue ("release");
    cutoffParam   = apvts.getRawParameterValue ("cutoff");
    resParam      = apvts.getRawParameterValue ("resonance");
    delayMsParam  = apvts.getRawParameterValue ("delayMs");
    feedbackParam = apvts.getRawParameterValue ("feedback");
    mixParam      = apvts.getRawParameterValue ("mix");
    gainDbParam   = apvts.getRawParameterValue ("gainDb");
}

juce::AudioProcessorValueTreeState::ParameterLayout MiniSynthDelayProcessor::createParameterLayout()
{
    std::vector<std::unique_ptr<juce::RangedAudioParameter>> params;

    params.push_back (std::make_unique<juce::AudioParameterChoice> (
        juce::ParameterID { "waveform", 1 }, "Waveform",
        juce::StringArray { "Saw", "Sine" }, 0));

    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "attack", 1 }, "Attack",
        juce::NormalisableRange<float> (0.005f, 2.0f, 0.001f, 0.4f), 0.02f));
    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "decay", 1 }, "Decay",
        juce::NormalisableRange<float> (0.01f, 2.0f, 0.001f, 0.4f), 0.15f));
    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "sustain", 1 }, "Sustain",
        juce::NormalisableRange<float> (0.0f, 1.0f, 0.01f), 0.7f));
    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "release", 1 }, "Release",
        juce::NormalisableRange<float> (0.01f, 3.0f, 0.001f, 0.4f), 0.35f));

    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "cutoff", 1 }, "Filter Cutoff",
        juce::NormalisableRange<float> (20.0f, 20000.0f, 1.0f, 0.25f), 2500.0f));
    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "resonance", 1 }, "Resonance",
        juce::NormalisableRange<float> (0.1f, 10.0f, 0.01f, 0.5f), 0.707f));

    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "delayMs", 1 }, "Delay (ms)",
        juce::NormalisableRange<float> (10.0f, 1000.0f, 0.1f, 0.5f), 280.0f));
    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "feedback", 1 }, "Feedback",
        juce::NormalisableRange<float> (0.0f, 0.9f, 0.01f), 0.38f));
    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "mix", 1 }, "Delay Mix",
        juce::NormalisableRange<float> (0.0f, 1.0f, 0.01f), 0.28f));

    params.push_back (std::make_unique<juce::AudioParameterFloat> (
        juce::ParameterID { "gainDb", 1 }, "Master Gain (dB)",
        juce::NormalisableRange<float> (-48.0f, 6.0f, 0.1f), -6.0f));

    return { params.begin(), params.end() };
}

bool MiniSynthDelayProcessor::isBusesLayoutSupported (const BusesLayout& layouts) const
{
    return layouts.getMainOutputChannelSet() == juce::AudioChannelSet::stereo();
}

void MiniSynthDelayProcessor::prepareToPlay (double sampleRate, int samplesPerBlock)
{
    synth.setCurrentPlaybackSampleRate (sampleRate);

    const int safeBlockSize = juce::jmax (samplesPerBlock, 2048);
    const int numChannels = getTotalNumOutputChannels();

    for (int i = 0; i < synth.getNumVoices(); ++i)
    {
        if (auto* v = dynamic_cast<SynthVoice*> (synth.getVoice (i)))
        {
            v->allocateTempBuffer (numChannels, safeBlockSize);
            v->prepare (sampleRate, safeBlockSize, numChannels);
        }
    }

    juce::dsp::ProcessSpec spec {
        sampleRate,
        static_cast<juce::uint32> (safeBlockSize),
        static_cast<juce::uint32> (numChannels)
    };

    filter.prepare (spec);
    filter.setType (juce::dsp::StateVariableTPTFilterType::lowpass);
    filter.reset();

    delayLine.prepare (spec);
    delayLine.reset();

    smoothedDelaySamples.reset (sampleRate, 0.03);
    smoothedDelaySamples.setCurrentAndTargetValue (
        static_cast<float> (delayMsParam->load() * 0.001 * sampleRate));

    smoothedGain.reset (sampleRate, 0.02);
    smoothedGain.setCurrentAndTargetValue (juce::Decibels::decibelsToGain (gainDbParam->load()));
}

void MiniSynthDelayProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                            juce::MidiBuffer& midiMessages)
{
    juce::ScopedNoDenormals noDenormals;
    buffer.clear();

    // 화면의 가상 키보드 입력 병합
    keyboardState.processNextMidiBuffer (midiMessages, 0, buffer.getNumSamples(), true);

    // 1. 보이스 파라미터 업데이트 및 신스 렌더링
    const int wave = static_cast<int> (waveParam->load (std::memory_order_relaxed));
    const float a  = attackParam->load (std::memory_order_relaxed);
    const float d  = decayParam->load (std::memory_order_relaxed);
    const float s  = sustainParam->load (std::memory_order_relaxed);
    const float r  = releaseParam->load (std::memory_order_relaxed);

    for (int i = 0; i < synth.getNumVoices(); ++i)
    {
        if (auto* v = dynamic_cast<SynthVoice*> (synth.getVoice (i)))
        {
            v->setWaveform (wave);
            v->setAdsrParams (a, d, s, r);
        }
    }

    synth.renderNextBlock (buffer, midiMessages, 0, buffer.getNumSamples());

    // 2. TPT 로우패스 필터 적용
    filter.setCutoffFrequency (cutoffParam->load (std::memory_order_relaxed));
    filter.setResonance (resParam->load (std::memory_order_relaxed));

    juce::dsp::AudioBlock<float> block (buffer);
    juce::dsp::ProcessContextReplacing<float> context (block);
    filter.process (context);

    // 3. 스테레오 딜레이 + 피드백
    const double sr = getSampleRate();
    const float targetDelaySamples = juce::jlimit (
        1.0f,
        static_cast<float> (maxDelaySamples - 1),
        static_cast<float> (delayMsParam->load (std::memory_order_relaxed) * 0.001 * sr));
    smoothedDelaySamples.setTargetValue (targetDelaySamples);

    const float feedback = juce::jlimit (0.0f, 0.9f, feedbackParam->load (std::memory_order_relaxed));
    const float wetMix   = juce::jlimit (0.0f, 1.0f, mixParam->load (std::memory_order_relaxed));
    const float dryMix   = 1.0f - wetMix;

    const int numChannels = buffer.getNumChannels();
    const int numSamples  = buffer.getNumSamples();

    for (int n = 0; n < numSamples; ++n)
    {
        const float currentDelay = smoothedDelaySamples.getNextValue();

        for (int ch = 0; ch < numChannels; ++ch)
        {
            float* data = buffer.getWritePointer (ch);
            const float dry = data[n];
            const float delayed = delayLine.popSample (ch, currentDelay);

            // 미세한 비정상 값 방어
            const float safeFeedback = std::abs (delayed) < 1.0e-18f ? 0.0f : delayed * feedback;
            delayLine.pushSample (ch, dry + safeFeedback);

            data[n] = dry * dryMix + delayed * wetMix;
        }
    }

    // 4. 마스터 게인 (스무딩 적용)
    smoothedGain.setTargetValue (juce::Decibels::decibelsToGain (gainDbParam->load (std::memory_order_relaxed)));
    for (int n = 0; n < numSamples; ++n)
    {
        const float g = smoothedGain.getNextValue();
        for (int ch = 0; ch < numChannels; ++ch)
            buffer.setSample (ch, n, juce::jlimit (-1.0f, 1.0f, buffer.getSample (ch, n) * g));
    }
}

void MiniSynthDelayProcessor::getStateInformation (juce::MemoryBlock& destData)
{
    auto state = apvts.copyState();
    std::unique_ptr<juce::XmlElement> xml (state.createXml());
    copyXmlToBinary (*xml, destData);
}

void MiniSynthDelayProcessor::setStateInformation (const void* data, int sizeInBytes)
{
    std::unique_ptr<juce::XmlElement> xml (getXmlFromBinary (data, sizeInBytes));
    if (xml != nullptr && xml->hasTagName (apvts.state.getType()))
        apvts.replaceState (juce::ValueTree::fromXml (*xml));
}

juce::AudioProcessorEditor* MiniSynthDelayProcessor::createEditor()
{
    return new MiniSynthDelayEditor (*this);
}

juce::AudioProcessor* JUCE_CALLTYPE createPluginFilter()
{
    return new MiniSynthDelayProcessor();
}
```

---

## 18.4 커스텀 UI 에디터: `Source/PluginEditor.h` & `.cpp`

### `Source/PluginEditor.h`

```cpp
#pragma once
#include <juce_audio_utils/juce_audio_utils.h>
#include "PluginProcessor.h"

class MiniSynthDelayEditor final : public juce::AudioProcessorEditor
{
public:
    explicit MiniSynthDelayEditor (MiniSynthDelayProcessor&);
    ~MiniSynthDelayEditor() override = default;

    void paint (juce::Graphics&) override;
    void resized() override;

private:
    using SliderAttach = juce::AudioProcessorValueTreeState::SliderAttachment;
    using ComboAttach  = juce::AudioProcessorValueTreeState::ComboBoxAttachment;

    MiniSynthDelayProcessor& processor;

    juce::ComboBox waveformBox;
    juce::Label waveformLabel { {}, "Wave" };
    std::unique_ptr<ComboAttach> waveformAttach;

    struct RotaryControl
    {
        juce::Slider slider;
        juce::Label label;
        std::unique_ptr<SliderAttach> attachment;
    };

    RotaryControl attack, decay, sustain, release;
    RotaryControl cutoff, resonance;
    RotaryControl delayMs, feedback, mix, gainDb;

    juce::MidiKeyboardComponent keyboard;

    void setupKnob (RotaryControl& ctrl, const juce::String& paramId, const juce::String& text);

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MiniSynthDelayEditor)
};
```

### `Source/PluginEditor.cpp`

```cpp
#include "PluginEditor.h"

MiniSynthDelayEditor::MiniSynthDelayEditor (MiniSynthDelayProcessor& p)
    : AudioProcessorEditor (&p),
      processor (p),
      keyboard (p.keyboardState, juce::MidiKeyboardComponent::horizontalKeyboard)
{
    waveformBox.addItem ("Saw", 1);
    waveformBox.addItem ("Sine", 2);
    addAndMakeVisible (waveformBox);
    waveformLabel.setJustificationType (juce::Justification::centred);
    addAndMakeVisible (waveformLabel);
    waveformAttach = std::make_unique<ComboAttach> (processor.apvts, "waveform", waveformBox);

    setupKnob (attack,    "attack",    "Attack");
    setupKnob (decay,     "decay",     "Decay");
    setupKnob (sustain,   "sustain",   "Sustain");
    setupKnob (release,   "release",   "Release");
    setupKnob (cutoff,    "cutoff",    "Cutoff");
    setupKnob (resonance, "resonance", "Reso");
    setupKnob (delayMs,   "delayMs",   "Delay ms");
    setupKnob (feedback,  "feedback",  "Feedback");
    setupKnob (mix,       "mix",       "Mix");
    setupKnob (gainDb,    "gainDb",    "Gain dB");

    addAndMakeVisible (keyboard);
    setSize (780, 360);
    setResizable (true, true);
    setResizeLimits (640, 300, 1280, 640);
}

void MiniSynthDelayEditor::setupKnob (RotaryControl& ctrl,
                                      const juce::String& paramId,
                                      const juce::String& text)
{
    ctrl.slider.setSliderStyle (juce::Slider::RotaryHorizontalVerticalDrag);
    ctrl.slider.setTextBoxStyle (juce::Slider::TextBoxBelow, false, 64, 18);
    addAndMakeVisible (ctrl.slider);

    ctrl.label.setText (text, juce::dontSendNotification);
    ctrl.label.setJustificationType (juce::Justification::centred);
    addAndMakeVisible (ctrl.label);

    ctrl.attachment = std::make_unique<SliderAttach> (processor.apvts, paramId, ctrl.slider);
}

void MiniSynthDelayEditor::paint (juce::Graphics& g)
{
    g.fillAll (juce::Colour (0xff1c2129));
    g.setColour (juce::Colours::white);
    g.setFont (juce::FontOptions (20.0f, juce::Font::bold));
    g.drawText ("MiniSynthDelay", 20, 12, 300, 28, juce::Justification::centredLeft);
}

void MiniSynthDelayEditor::resized()
{
    auto area = getLocalBounds().reduced (16);
    area.removeFromTop (36); // 타이틀 영역

    auto keyboardArea = area.removeFromBottom (88);
    keyboard.setBounds (keyboardArea);

    area.removeFromBottom (10);

    auto topRow = area.removeFromTop (area.getHeight() / 2);
    auto bottomRow = area;

    auto layoutCell = [] (juce::Rectangle<int> cell, juce::Component& label, juce::Component& ctrl)
    {
        label.setBounds (cell.removeFromTop (20));
        ctrl.setBounds (cell);
    };

    const int topCols = 5;
    const int topW = topRow.getWidth() / topCols;
    auto wfCell = topRow.removeFromLeft (topW).reduced (4);
    waveformLabel.setBounds (wfCell.removeFromTop (20));
    waveformBox.setBounds (wfCell.reduced (0, 24));
    layoutCell (topRow.removeFromLeft (topW).reduced (4), attack.label, attack.slider);
    layoutCell (topRow.removeFromLeft (topW).reduced (4), decay.label, decay.slider);
    layoutCell (topRow.removeFromLeft (topW).reduced (4), sustain.label, sustain.slider);
    layoutCell (topRow.removeFromLeft (topW).reduced (4), release.label, release.slider);

    const int botCols = 6;
    const int botW = bottomRow.getWidth() / botCols;
    layoutCell (bottomRow.removeFromLeft (botW).reduced (4), cutoff.label, cutoff.slider);
    layoutCell (bottomRow.removeFromLeft (botW).reduced (4), resonance.label, resonance.slider);
    layoutCell (bottomRow.removeFromLeft (botW).reduced (4), delayMs.label, delayMs.slider);
    layoutCell (bottomRow.removeFromLeft (botW).reduced (4), feedback.label, feedback.slider);
    layoutCell (bottomRow.removeFromLeft (botW).reduced (4), mix.label, mix.slider);
    layoutCell (bottomRow.removeFromLeft (botW).reduced (4), gainDb.label, gainDb.slider);
}
```

---

## 18.5 빌드 및 `pluginval` 검증

```bash
# 1. CMake 구성 및 Release 빌드
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel

# 2. Standalone 빠른 실행 테스트 (Windows 기준)
.\build\MiniSynthDelay_artefacts\Release\Standalone\MiniSynthDelay.exe

# 3. pluginval 검증 (Strictness Level 10)
.\pluginval.exe --strictness-level 10 --validate-in-process `
  --validate ".\build\MiniSynthDelay_artefacts\Release\VST3\MiniSynthDelay.vst3"
```

---

## 18.6 다음 단계: 상용 수준으로 확장하기

1. **필터 엔벨로프 & LFO 추가**: `cutoff`를 ADSR과 LFO로 모듈레이션하여 클래식 아날로그 신스 사운드를 구현하세요.
2. **오버샘플링(`juce::dsp::Oversampling`)**: 비선형 새추레이션/웨이브쉐이퍼나 고주파 톱니파의 에일리어싱을 줄이세요.
3. **핑퐁 딜레이**: L/R 채널을 교차 피드백해 넓은 스테레오 이미지를 만드세요.
4. **프리셋 시스템 & 커스텀 `LookAndFeel`**: 14~15장의 프리셋 브라우저와 오실로스코프 시각화를 결합하세요.

---

## 요약

- `MiniSynthDelay`는 **`juce::Synthesiser` + `StateVariableTPTFilter` + `DelayLine` + `APVTS` + `MidiKeyboardComponent`**를 결합한 완전한 실전 VST3/AU/Standalone 프로젝트입니다.
- `prepareToPlay()`에서 버퍼와 DSP 사양을 미리 할당하고, `processBlock()`에서 `ScopedNoDenormals`와 `SmoothedValue`로 클릭 노이즈 및 데노멀을 방지했습니다.
- `getStateInformation()`/`setStateInformation()`을 통해 DAW 프로젝트 저장/복원과 호환되며, `pluginval` 검증까지 한 흐름으로 완료할 수 있습니다.

---

## 연습문제

1. `SynthVoice`에 **Square 파형**과 **Sub-Oscillator(1옥타브 아래 Sine파)** 옵션을 추가하고 `waveform` 파라미터를 3가지 선택지로 확장해 보세요.
2. `delayLine`의 피드백 경로를 좌우 교차(`L -> R`, `R -> L`)로 수정해 **스테레오 핑퐁 딜레이**로 업그레이드해 보세요.
3. `MiniSynthDelayEditor` 하단에 `15장`에서 배운 실시간 파형(오실로스코프) 컴포넌트를 Lock-free FIFO로 연동해 보세요.
4. `MiniSynthDelay`를 Release 모드로 빌드하고 `pluginval --strictness-level 10`을 통과시킨 뒤, Reaper 또는 Ableton Live에서 오토메이션과 프로젝트 저장/재열기를 테스트해 보세요.

---

[◀ 이전: 17장. CPU 성능 최적화와 SIMD, 프로파일링](ch17-CPU성능최적화와SIMD_프로파일링.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
