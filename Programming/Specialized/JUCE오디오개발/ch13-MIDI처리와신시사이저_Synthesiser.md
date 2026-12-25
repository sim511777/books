# 13장. MIDI 처리와 신시사이저(Synthesiser)

[◀ 이전: 12장. 딜레이·리버브·다이나믹스 이펙트](ch12-딜레이_리버브_다이나믹스이펙트.md) | [📖 목차](00-목차.md) | [다음: 14장. 상태 저장, 프리셋 관리와 XML/ValueTree ▶](ch14-상태저장_프리셋관리와XML_ValueTree.md)

오디오 플러그인의 양대 축은 **이펙트(Effect)**와 **가상악기(Instrument / Synth)**입니다. 이번 장에서는 `juce::MidiBuffer`의 실시간 이벤트를 정확하게 해석하고, `juce::Synthesiser` 프레임워크와 `juce::ADSR`, `juce::dsp::Oscillator`를 결합해 폴리포닉(Polyphonic) 감산 신시사이저를 구축하는 방법을 배웁니다.

---

## 13.1 `juce::MidiBuffer`와 `juce::MidiMessage` 기초

`processBlock(juce::AudioBuffer<float>& buffer, juce::MidiBuffer& midiMessages)`로 들어오는 `MidiBuffer`는 **오디오 버퍼와 시간적으로 정렬된(Sample-accurate) MIDI 이벤트 목록**입니다. 각 항목은 `metadata.samplePosition`(버퍼 내 샘플 인덱스 `0 ~ numSamples - 1`)과 `juce::MidiMessage` 객체를 갖습니다.

### 주요 MIDI 메시지 판별 API

| 메시지 종류 | 판별 메서드 | 주요 데이터 추출 메서드 |
| :--- | :--- | :--- |
| Note On | `msg.isNoteOn()` | `getNoteNumber()`, `getFloatVelocity()` (`0.0 ~ 1.0`) |
| Note Off | `msg.isNoteOff()` | `getNoteNumber()`, `getFloatVelocity()` |
| Control Change (CC) | `msg.isController()` | `getControllerNumber()`, `getControllerValue()` (`0 ~ 127`) |
| Pitch Wheel | `msg.isPitchWheel()` | `getPitchWheelValue()` (`0 ~ 16383`, 중앙 `8192`) |
| All Notes Off | `msg.isAllNotesOff()` | — |
| Sustain Pedal (CC64) | `msg.isSustainPedalOn()` / `Off()` | — |

```cpp
// processBlock() 안에서 MIDI 메시지 순회 및 수정 예제
juce::MidiBuffer processedMidi;

for (const auto metadata : midiMessages)
{
    const auto msg = metadata.getMessage();
    const int samplePos = metadata.samplePosition;

    if (msg.isNoteOn())
    {
        // 벨로시티 64 미만은 부드럽게 보정하거나, 옥타브를 +12 올려 트랜스포즈 가능
        const int transposedNote = juce::jlimit (0, 127, msg.getNoteNumber() + 12);
        auto newMsg = juce::MidiMessage::noteOn (
            msg.getChannel(), transposedNote, msg.getVelocity());
        processedMidi.addEvent (newMsg, samplePos);
    }
    else if (msg.isNoteOff())
    {
        const int transposedNote = juce::jlimit (0, 127, msg.getNoteNumber() + 12);
        auto newMsg = juce::MidiMessage::noteOff (
            msg.getChannel(), transposedNote, msg.getVelocity());
        processedMidi.addEvent (newMsg, samplePos);
    }
    else
    {
        processedMidi.addEvent (msg, samplePos);
    }
}

midiMessages.swapWith (processedMidi);
```

> **주의**: `midiMessages`를 순회하는 도중에 같은 버퍼에 `addEvent`를 호출하면 이터레이터 무효화나 중복 처리 버그가 생깁니다. 위 예제처럼 별도 `MidiBuffer`에 담은 뒤 `swapWith()`로 교체하거나, `MidiBuffer`를 멤버 변수로 미리 할당(`ensureSize`)해 실시간 힙 할당을 피하세요.

---

## 13.2 `juce::Synthesiser` 아키텍처

`juce::Synthesiser`는 폴리포닉 보이스 할당(Voice Allocation), 보이스 스틸링(Voice Stealing), 서스테인 페달(CC64) 관리, 샘플 정확한 MIDI 분할 렌더링을 자동으로 처리해 주는 JUCE의 핵심 가상악기 클래스입니다.

```mermaid
flowchart TD
    Host["DAW / AudioProcessor::processBlock"] --> Synth["juce::Synthesiser"]
    Synth --> Sound["SynthesiserSound<br/>(재생 가능한 노트/채널 정의)"]
    Synth --> V1["SynthesiserVoice #1"]
    Synth --> V2["SynthesiserVoice #2"]
    Synth --> VN["SynthesiserVoice #N"]
    V1 --> Mix["출력 AudioBuffer 누적 합산"]
    V2 --> Mix
    VN --> Mix
```

개발자는 다음 두 클래스를 상속해 구현하면 됩니다.

1. **`juce::SynthesiserSound`**: 특정 MIDI 노트 번호와 채널에 반응할 수 있는지(`appliesToNote`, `appliesToChannel`) 정의합니다. 샘플러라면 키보드 영역(Key Zone)과 매핑된 오디오 데이터를 보유합니다.
2. **`juce::SynthesiserVoice`**: 실제로 파형을 합성하고 엔벨로프·필터를 적용해 버퍼에 **더해(add)** 출력하는 하나의 발음 단위(Voice)입니다.

### `SynthesiserVoice` 핵심 가상 함수

- `canPlaySound(SynthesiserSound*)`: 이 보이스가 해당 사운드를 재생할 수 있는지 반환합니다.
- `startNote(midiNoteNumber, velocity, sound, currentPitchWheelPosition)`: 노트가 눌릴 때 호출됩니다. 주파수 계산 및 ADSR `noteOn()`을 수행합니다.
- `stopNote(velocity, allowTailOff)`: 노트가 떨어질 때 호출됩니다. `allowTailOff == true`면 ADSR `noteOff()`로 릴리스 꼬리를 남기고, `false`면 즉시(보이스 스틸링 등) 음을 끊고 `clearCurrentNote()`를 호출합니다.
- `pitchWheelMoved(newPitchWheelValue)`: 피치 벤드 휠 변화 처리 (`0 ~ 16383`).
- `controllerMoved(controllerNumber, newControllerValue)`: 모드 휠(CC1) 등 컨트롤러 변화 처리.
- `renderNextBlock(outputBuffer, startSample, numSamples)`: **기존 버퍼 내용에 덮어쓰지 말고 반드시 `addSample` 또는 `+=`로 누적**해야 여러 보이스가 정상적으로 섞입니다.

---

## 13.3 폴리포닉 감산 신시사이저 보이스 구현

아래 코드는 **톱니파(Sawtooth) 오실레이터 + 상태 변수 로우패스 필터 + Amp ADSR + Filter ADSR + 피치 벤드**를 갖춘 실전형 `SynthVoice`입니다.

```cpp
// SynthSound.h
#pragma once
#include <juce_audio_basics/juce_audio_basics.h>

class SynthSound : public juce::SynthesiserSound
{
public:
    bool appliesToNote (int /*midiNoteNumber*/) override { return true; }
    bool appliesToChannel (int /*midiChannel*/) override { return true; }
};
```

```cpp
// SynthVoice.h
#pragma once
#include <juce_audio_basics/juce_audio_basics.h>
#include <juce_dsp/juce_dsp.h>
#include "SynthSound.h"
#include <cmath>

class SynthVoice : public juce::SynthesiserVoice
{
public:
    SynthVoice()
    {
        // 폴리블렙(PolyBLEP)이 아닌 기본 톱니파 예시; 실무에서는 대역 제한 오실레이터 권장
        osc.initialise ([] (float x) { return x / juce::MathConstants<float>::pi; }, 128);
        filter.setType (juce::dsp::StateVariableTPTFilterType::lowpass);
    }

    bool canPlaySound (juce::SynthesiserSound* sound) override
    {
        return dynamic_cast<SynthSound*> (sound) != nullptr;
    }

    void prepareToPlay (double sampleRate, int samplesPerBlock, int outputChannels)
    {
        currentSampleRate = sampleRate;

        juce::dsp::ProcessSpec spec;
        spec.sampleRate       = sampleRate;
        spec.maximumBlockSize = static_cast<juce::uint32> (samplesPerBlock);
        spec.numChannels      = static_cast<juce::uint32> (outputChannels);

        osc.prepare (spec);
        filter.prepare (spec);

        ampAdsr.setSampleRate (sampleRate);
        filterAdsr.setSampleRate (sampleRate);

        voiceBuffer.setSize (outputChannels, samplesPerBlock, false, true, true);
        isPrepared = true;
    }

    void updateParameters (const juce::ADSR::Parameters& ampParams,
                           const juce::ADSR::Parameters& filtParams,
                           float cutoffHz, float resonance, float envAmountHz,
                           float pitchBendRangeSemitones)
    {
        ampAdsr.setParameters (ampParams);
        filterAdsr.setParameters (filtParams);
        baseCutoffHz = juce::jlimit (40.0f, 18000.0f, cutoffHz);
        filterResonance = juce::jlimit (0.5f, 12.0f, resonance);
        filterEnvAmountHz = envAmountHz;
        bendRangeSemitones = pitchBendRangeSemitones;
    }

    void startNote (int midiNoteNumber, float velocity,
                    juce::SynthesiserSound* /*sound*/,
                    int currentPitchWheelPosition) override
    {
        currentMidiNote = midiNoteNumber;
        currentVelocity = velocity;
        updatePitchBendFromWheel (currentPitchWheelPosition);
        updateOscillatorFrequency();

        osc.reset();
        filter.reset();
        ampAdsr.noteOn();
        filterAdsr.noteOn();
    }

    void stopNote (float /*velocity*/, bool allowTailOff) override
    {
        ampAdsr.noteOff();
        filterAdsr.noteOff();

        if (! allowTailOff || ! ampAdsr.isActive())
        {
            clearCurrentNote();
            ampAdsr.reset();
            filterAdsr.reset();
        }
    }

    void pitchWheelMoved (int newPitchWheelValue) override
    {
        updatePitchBendFromWheel (newPitchWheelValue);
        updateOscillatorFrequency();
    }

    void controllerMoved (int /*controllerNumber*/, int /*newControllerValue*/) override
    {
    }

    void renderNextBlock (juce::AudioBuffer<float>& outputBuffer,
                          int startSample, int numSamples) override
    {
        jassert (isPrepared);

        if (! isVoiceActive())
            return;

        // 호스트가 예상보다 큰 블록을 넘겨도 안전하게 분할 처리
        int remaining = numSamples;
        int offset = startSample;

        while (remaining > 0)
        {
            const int chunk = std::min (remaining, voiceBuffer.getNumSamples());
            voiceBuffer.clear (0, chunk);

            for (int i = 0; i < chunk; ++i)
            {
                const float ampEnv  = ampAdsr.getNextSample();
                const float filtEnv = filterAdsr.getNextSample();

                // 필터 컷오프에 엔벨로프 모듈레이션 적용
                const float modCutoff = juce::jlimit (
                    40.0f, 18000.0f, baseCutoffHz + filtEnv * filterEnvAmountHz);
                filter.setCutoffFrequency (modCutoff);
                filter.setResonance (filterResonance);

                const float rawOsc   = osc.processSample (0.0f);
                const float filtered = filter.processSample (0, rawOsc);
                const float sample   = filtered * ampEnv * currentVelocity * 0.25f;

                for (int ch = 0; ch < voiceBuffer.getNumChannels(); ++ch)
                    voiceBuffer.setSample (ch, i, sample);

                if (! ampAdsr.isActive())
                {
                    clearCurrentNote();
                    break;
                }
            }

            // 반드시 outputBuffer에 누적(addFrom)합니다!
            for (int ch = 0; ch < outputBuffer.getNumChannels(); ++ch)
                outputBuffer.addFrom (ch, offset, voiceBuffer, ch, 0, chunk);

            offset += chunk;
            remaining -= chunk;

            if (! ampAdsr.isActive())
                break;
        }
    }

private:
    void updatePitchBendFromWheel (int wheelValue) noexcept
    {
        // 8192가 중앙, 범위는 [-1.0, +1.0]
        const float normalized = (static_cast<float> (wheelValue) - 8192.0f) / 8192.0f;
        pitchBendSemitones = normalized * bendRangeSemitones;
    }

    void updateOscillatorFrequency() noexcept
    {
        const double noteWithBend = static_cast<double> (currentMidiNote) + pitchBendSemitones;
        const double freqHz = 440.0 * std::pow (2.0, (noteWithBend - 69.0) / 12.0);
        osc.setFrequency (static_cast<float> (freqHz), true);
    }

    double currentSampleRate { 44100.0 };
    bool isPrepared { false };

    int currentMidiNote { 60 };
    float currentVelocity { 0.0f };
    float pitchBendSemitones { 0.0f };
    float bendRangeSemitones { 2.0f };

    float baseCutoffHz { 2000.0f };
    float filterResonance { 1.0f };
    float filterEnvAmountHz { 3000.0f };

    juce::dsp::Oscillator<float> osc;
    juce::dsp::StateVariableTPTFilter<float> filter;
    juce::ADSR ampAdsr;
    juce::ADSR filterAdsr;
    juce::AudioBuffer<float> voiceBuffer;
};
```

> **성능 팁**: 위 예제에서는 이해를 돕기 위해 샘플마다 `filter.setCutoffFrequency()`를 호출했지만, 실제 고폴리포니(16~32 보이스) 신스에서는 **16~32 샘플 단위 컨트롤 레이트(Control Rate)**로 필터 계수를 갱신하면 음질 차이는 거의 없으면서 CPU 사용량을 크게 낮출 수 있습니다.

---

## 13.4 `AudioProcessor`와 온스크린 키보드(`MidiKeyboardState`) 연동

생성자에서 `Synthesiser`에 사운드와 원하는 수의 보이스(예: 8보이스)를 등록합니다.

```cpp
// PluginProcessor.h 멤버 변수
juce::Synthesiser synth;
juce::MidiKeyboardState keyboardState;

// PluginProcessor.cpp 생성자
constexpr int kNumVoices = 8;
synth.clearVoices();
for (int i = 0; i < kNumVoices; ++i)
    synth.addVoice (new SynthVoice());

synth.clearSounds();
synth.addSound (new SynthSound());

// prepareToPlay()
synth.setCurrentPlaybackSampleRate (sampleRate);
for (int i = 0; i < synth.getNumVoices(); ++i)
{
    if (auto* voice = dynamic_cast<SynthVoice*> (synth.getVoice (i)))
        voice->prepareToPlay (sampleRate, samplesPerBlock, getTotalNumOutputChannels());
}

// processBlock()
buffer.clear();

// 에디터의 온스크린 건반 입력을 midiMessages에 주입
keyboardState.processNextMidiBuffer (midiMessages, 0, buffer.getNumSamples(), true);

// APVTS에서 읽은 최신 파라미터를 모든 보이스에 반영
for (int i = 0; i < synth.getNumVoices(); ++i)
{
    if (auto* voice = dynamic_cast<SynthVoice*> (synth.getVoice (i)))
        voice->updateParameters (ampParams, filtParams, cutoff, resonance, envAmt, 2.0f);
}

// 샘플 정확한 MIDI 렌더링 수행
synth.renderNextBlock (buffer, midiMessages, 0, buffer.getNumSamples());
```

에디터(`AudioProcessorEditor`)에서는 `juce::MidiKeyboardComponent`를 `processor.keyboardState`에 연결하기만 하면 DAW MIDI 없이도 Standalone/플러그인 창에서 마우스와 컴퓨터 키보드로 즉시 연주할 수 있습니다.

```cpp
// PluginEditor.h
juce::MidiKeyboardComponent midiKeyboard { audioProcessor.keyboardState,
                                           juce::MidiKeyboardComponent::horizontalKeyboard };
```

---

## 13.5 신시사이저 개발 시 자주 겪는 함정

1. **`buffer.clear()` 누락**: 가상악기(`processBlock`)에 들어오는 오디오 버퍼에는 이전 블록의 쓰레기 값이 들어 있을 수 있습니다. `synth.renderNextBlock()`는 **더하기 연산**을 하므로 호출 전에 반드시 `buffer.clear()`를 실행하세요.
2. **`clearCurrentNote()` 미호출**: `ADSR` 릴리스가 끝났는데도 `clearCurrentNote()`를 호출하지 않으면 보이스가 영구적으로 "활성" 상태로 남아 8개 보이스가 모두 고갈된 뒤 소리가 끊깁니다.
3. **클릭 노이즈(Voice Stealing)**: 8보이스를 모두 쓰고 있을 때 9번째 노트가 들어오면 가장 오래된 보이스를 강제로 뺏어 옵니다. `stopNote(velocity, false)`에서 파형이 갑자기 0으로 떨어지면 "틱" 소리가 나므로, 실무에서는 2~5ms의 초단기 페이드아웃(Quick Release)을 넣습니다.
4. **에일리어싱(Aliasing)**: 나이브(Naive) 톱니파/사각파는 높은 음역에서 나이퀴스트 주파수를 넘는 배음이 접혀 들어와 거친 금속성 잡음을 만듭니다. 실전 신스에서는 **PolyBLEP**, **Wavetable**, 또는 **2x~4x 오버샘플링**을 사용합니다.

---

## 요약

- `juce::MidiBuffer`는 샘플 오프셋(`samplePosition`)과 함께 MIDI 이벤트를 전달하며, 수정 시에는 별도 버퍼에 기록한 뒤 `swapWith()`로 교체합니다.
- `juce::Synthesiser`는 `SynthesiserSound`와 `SynthesiserVoice`를 조합해 폴리포니, 보이스 스틸링, 서스테인 페달을 자동 관리합니다.
- `SynthVoice::renderNextBlock()`는 기존 버퍼에 **누적(addFrom)**해야 하며, 엔벨로프 종료 시 반드시 `clearCurrentNote()`를 호출해야 합니다.
- `juce::MidiKeyboardState`와 `MidiKeyboardComponent`를 연결하면 플러그인 UI 안에서 곧바로 연주 테스트가 가능합니다.

## 연습문제

1. `SynthVoice`에 두 번째 오실레이터(예: 1옥타브 아래 서브 사인파 또는 +7센트 디튠 톱니파)를 추가해 더 풍성한 신스 사운드를 만들어 보세요.
2. `controllerMoved()`를 구현해 MIDI CC1(Modulation Wheel)으로 필터 컷오프를 실시간 조절하거나 비브라토(LFO 피치 변조)를 걸어 보세요.
3. 단일 `SynthVoice`로 모노/레가토(Legato) 신시사이저를 동작시키려면 `startNote`와 `stopNote`에서 어떤 로직이 달라져야 하는지 설계하고 구현해 보세요.
4. `renderNextBlock()`에서 `filter.setCutoffFrequency()`를 32샘플마다 한 번씩만 갱신하도록 컨트롤 레이트 최적화를 적용해 보고, CPU 사용량 변화를 측정해 보세요.

[◀ 이전: 12장. 딜레이·리버브·다이나믹스 이펙트](ch12-딜레이_리버브_다이나믹스이펙트.md) | [📖 목차](00-목차.md) | [다음: 14장. 상태 저장, 프리셋 관리와 XML/ValueTree ▶](ch14-상태저장_프리셋관리와XML_ValueTree.md)
