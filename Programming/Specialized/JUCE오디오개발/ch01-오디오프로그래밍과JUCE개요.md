# 1장. 오디오 프로그래밍과 JUCE 개요

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 개발 환경 구축과 CMake 프로젝트 ▶](ch02-개발환경구축과CMake프로젝트.md)

---

일반적인 웹 서버나 데스크톱 애플리케이션은 응답이 50ms 정도 늦어져도 사용자가 큰 불편을 느끼지 못합니다. 하지만 실시간 오디오 소프트웨어에서는 **단 2~5ms만 처리가 지연되어도 뚝뚝 끊기는 팝(Pop) 노이즈와 글리치(Glitch)가 발생**합니다. 이 장에서는 실시간 오디오 프로그래밍이 다른 소프트웨어 분야와 근본적으로 다른 이유를 짚어보고, 현대 상용 오디오 업계의 사실상 표준 프레임워크인 **JUCE 8**의 아키텍처와 듀얼 스레드 모델을 살펴봅니다.

## 1.1 실시간 오디오 프로그래밍의 본질

오디오 하드웨어(오디오 인터페이스, 내장 DAC)는 일정한 주기(예: 1초에 48,000번)로 **반드시 다음 오디오 샘플 묶음(버퍼)을 요구**합니다. 운영체제(OS)의 오디오 드라이버(ASIO, CoreAudio, WASAPI, ALSA/JACK 등)는 이 요구를 만족시키기 위해 최고 우선순위의 **오디오 스레드(Real-time Audio Thread)**를 깨워 콜백 함수를 호출합니다.

예를 들어 샘플레이트가 48,000 Hz이고 버퍼 크기가 128 샘플이라면, 프로그램이 한 번의 콜백을 완료하는 데 주어진 **시간 예산(Deadline)**은 다음과 같습니다.

$$\text{버퍼 시간 예산} = \frac{128\text{ samples}}{48{,}000\text{ Hz}} \approx 2.67\text{ ms}$$

만약 이 2.67ms 안에 버퍼를 채우지 못하면 **버퍼 언더런(Buffer Underrun, XRUN)**이 발생해 소리가 끊기거나 찢어집니다. 따라서 실시간 오디오 코드는 평균 속도가 아니라 **최악의 경우의 실행 시간(Worst-Case Execution Time, WCET)**이 항상 예측 가능(Deterministic)해야 합니다.

### 오디오 콜백에서 절대 금지해야 할 작업

| 금지 작업 | 위험 이유 | 권장 대안 |
| :--- | :--- | :--- |
| `new`, `delete`, `malloc`, `std::vector::push_back` | 힙 메모리 할당자는 내부 락과 OS 페이지 폴트를 유발할 수 있음 | `prepareToPlay()`에서 사전 할당(Pre-allocation) |
| `std::mutex`, `CriticalSection` 락 대기 | 우선순위 역전(Priority Inversion)으로 오디오 스레드가 정지 | `std::atomic`, Lock-Free SPSC 큐(`AbstractFifo`) |
| 파일 읽기/쓰기, 네트워크 I/O | 디스크/네트워크 지연은 수십~수백 ms까지 불규칙 | 메시지 스레드나 별도 백그라운드 스레드에 위임 |
| `std::cout`, `DBG()` 로깅 (프로덕션) | 콘솔 출력 및 문자열 포맷팅은 할당과 락을 유발 | 디버깅 전용 또는 원자적 상태 플래그/링버퍼 기록 |
| 예외(`throw`) 및 복잡한 RTTI | 예측 불가능한 스택 언와인딩 비용 | 사전 검증 및 반환값/플래그 기반 오류 처리 |

> **핵심 원칙**: 오디오 스레드는 "빠르게 평균을 맞추는 코드"가 아니라 **"단 한 번도 멈추지 않는 코드"**여야 합니다.

---

## 1.2 오디오 플러그인 포맷과 생태계

현대 음악 제작 환경은 **DAW(Digital Audio Workstation)**를 호스트로 삼고, 그 안에서 동작하는 수많은 오디오 플러그인(이펙트, 가상악기)을 조합하는 구조입니다. 각 플랫폼과 DAW가 지원하는 대표 플러그인 포맷은 다음과 같습니다.

| 포맷 | 개발사 | 주요 OS | 대표 지원 DAW | 특징 |
| :--- | :--- | :--- | :--- | :--- |
| **VST3** | Steinberg | Windows, macOS, Linux | Cubase, Ableton Live, Reaper, FL Studio, Studio One | 가장 넓은 크로스 플랫폼 표준, 동적 채널·사이드체인·샘플 정확 오토메이션 지원 |
| **AU (Audio Unit)** | Apple | macOS, iOS | Logic Pro, GarageBand, Ableton Live | Apple OS 네이티브 포맷, macOS 생태계 및 Logic Pro 필수 |
| **AAX** | Avid | Windows, macOS | Pro Tools | 전문 스튜디오/포스트 프로덕션 표준, SDK 별도 계약 및 서명 필요 |
| **CLAP** | Bitwig / u-he | Windows, macOS, Linux | Bitwig, Reaper 등 | 오픈소스 현대 포맷(커뮤니티 확장 `clap-juce-extensions`로 JUCE 연동 가능) |
| **Standalone** | 자체 실행형 | Windows, macOS, Linux | 독립 실행 | DAW 없이도 테스트·라이브 연주·장치 설정 가능 |

직접 VST3 SDK와 AU API를 각각 구현해 관리하려면 수천 줄의 플랫폼별 보일러플레이트와 UI/MIDI/파라미터 변환 코드를 중복 작성해야 합니다. **JUCE는 하나의 C++ 코드베이스에서 VST3, AU, Standalone(및 AAX)을 동시에 빌드**할 수 있게 해주는 강력한 추상화 계층을 제공합니다.

---

## 1.3 JUCE 8 소개와 모듈 아키텍처

**JUCE(Jules' Utility Class Extensions)**는 C++ 기반의 크로스 플랫폼 오디오 애플리케이션 및 플러그인 프레임워크입니다. JUCE 8(최신 메이저 버전)은 현대 C++17/C++20 표준, CMake 중심의 빌드 시스템, 개선된 Direct2D/Metal/CoreGraphics 렌더링 파이프라인, 그리고 `WebBrowserComponent` 기반 하이브리드 UI(WebView2 등) 지원까지 폭넓게 갖추고 있습니다.

### 주요 JUCE 모듈 구성

JUCE는 기능별 모듈로 깔끔하게 분리되어 있어 필요한 모듈만 링크하여 빌드 시간과 바이너리 크기를 줄일 수 있습니다.

| 모듈명 | 역할 | 본 교재 관련 장 |
| :--- | :--- | :--- |
| `juce_core` | 문자열, 파일, 스레드, `AbstractFifo`, JSON/XML, 시간/메모리 유틸리티 | 전 장 공통 |
| `juce_data_structures` | `ValueTree`, `UndoManager`, `PropertiesFile` | 9장, 14장 |
| `juce_events` | 메시지 루프, `Timer`, `AsyncUpdater`, `ChangeBroadcaster` | 4장, 7장 |
| `juce_graphics` | 2D 벡터 드로잉(`Graphics`, `Path`), 이미지, 폰트, 컬러 | 5장, 15장 |
| `juce_gui_basics` | `Component`, `Slider`, `Button`, `LookAndFeel`, `FlexBox`/`Grid` | 4장, 5장, 15장 |
| `juce_audio_basics` | `AudioBuffer`, `MidiBuffer`, `Synthesiser`, `ADSR`, `SmoothedValue` | 3장, 10장, 13장 |
| `juce_audio_devices` | `AudioDeviceManager`, OS 오디오/MIDI 드라이버 연동 | 6장 |
| `juce_audio_processors` | `AudioProcessor`, `AudioProcessorEditor`, **APVTS** | 8장, 9장, 14장 |
| `juce_audio_utils` | `AudioAppComponent`, `AudioDeviceSelectorComponent`, 프리뷰 UI | 6장, 8장 |
| `juce_dsp` | 필터, 오실레이터, 딜레이, 리버브, 컴프레서, FFT, SIMD, 오버샘플링 | 10~12장, 15장, 17장 |

### 라이선스 요약

JUCE는 **GPLv3 / 오픈소스(AGPLv3 포함 조건 확인)**와 **상용 라이선스(Indie / Pro / Educational 등)**를 제공합니다. 학습 목적이나 소스코드를 GPLv3로 공개하는 프로젝트는 무료로 사용할 수 있으며, 소스코드를 비공개로 배포하는 상용 플러그인은 매출 구간에 맞는 JUCE 라이선스를 공식 웹사이트에서 확인해야 합니다.

> **참고**: VST3는 Steinberg의 SDK 라이선스를 따르며, JUCE 안에 기본 내장된 VST3 SDK를 통해 별도 다운로드 없이 즉시 VST3 플러그인을 빌드할 수 있습니다. (상용 배포 시 Steinberg 상표권·로고 사용 가이드라인 준수 필요)

---

## 1.4 듀얼 스레드 모델: 오디오 플러그인 아키텍처

JUCE 오디오 플러그인은 본질적으로 **두 개의 독립된 스레드** 위에서 동작하는 **모델-뷰(Model-View) 분리 구조**입니다.

![JUCE 오디오 플러그인 아키텍처](images/juce-audio-plugin-arch.svg)

위 다이어그램에서 볼 수 있듯이, 플러그인의 두 핵심 클래스는 철저히 분리됩니다.

1. **`juce::AudioProcessor` (오디오 엔진 / 모델)**
   - DAW의 **오디오 스레드**에서 `processBlock()`이 반복 호출됩니다.
   - GUI(`Editor`)가 닫혀 있거나 아예 생성되지 않은 **Headless 모드**(예: 오프라인 바운스/렌더링)에서도 완벽하게 단독 동작해야 합니다.
   - 모든 DSP 상태(필터 메모리, 딜레이 라인, 신스 보이스)와 파라미터 원본을 소유합니다.

2. **`juce::AudioProcessorEditor` (GUI / 뷰)**
   - OS의 **메시지/UI 스레드**에서 실행됩니다.
   - 사용자의 마우스 드래그로 노브를 돌리고, `Timer`나 `VBlankAttachment`로 주기적으로(30~60 FPS) 피크 미터와 스펙트럼을 다시 그립니다.
   - 사용자가 플러그인 창을 닫으면 즉시 소멸(Destroy)되며, 다시 열면 새로 생성됩니다.

3. **스레드 안전 연결 계층**
   - 두 스레드가 서로의 멤버 변수를 직접 락으로 보호하거나 UI 포인터를 오디오 스레드에서 역참조해서는 안 됩니다.
   - 단순 파라미터는 **`APVTS`(`AudioProcessorValueTreeState`)**, 미터 값이나 단일 상태 플래그는 **`std::atomic`**, 오디오 파형·FFT 데이터 묶음은 **Lock-Free FIFO(`juce::AbstractFifo`)**를 통해 안전하게 전달합니다.

> **주의**: 초보자가 가장 자주 저지르는 실수는 `processBlock()` 안에서 UI 컴포넌트(예: `levelMeter.setValue(...)` 또는 `repaint()`)를 직접 호출하는 것입니다. 이는 크래시, 화면 프리징, 오디오 글리치의 직접적인 원인입니다.

---

## 1.5 오디오 DSP 신호 처리 체인 한눈에 보기

실제 오디오 플러그인의 `processBlock()` 내부에서는 입력 버퍼가 여러 DSP 단계를 거쳐 출력 버퍼로 변환됩니다.

![오디오 DSP 신호 처리 체인](images/audio-dsp-signal-chain.svg)

각 단계의 역할은 다음과 같습니다.

1. **Audio / MIDI Input**: 호스트가 넘겨준 스테레오 입력 오디오 버퍼와 현재 블록 내 MIDI 이벤트(`MidiBuffer`).
2. **Oscillator / Filter**: 신시사이저라면 MIDI 노트를 받아 오실레이터로 파형을 만들고, 필터(LPF/HPF/BPF)로 배음을 조각합니다.
3. **Dynamics (Compressor)**: 입력 음량의 다이내믹 레인지를 제어하여 소리를 단단하고 균일하게 만듭니다.
4. **Delay / Reverb**: 시간 지연(에코)과 잔향을 추가해 공간감을 부여하며, 일반적으로 Dry/Wet 비율로 원음과 섞습니다.
5. **Gain / Limiter**: 최종 출력 레벨을 조정하고 0 dBFS를 넘는 디지털 클리핑을 방지합니다.
6. **Stereo Output Buffer**: 좌(Ch 0), 우(Ch 1) 채널에 최종 결과를 기록해 DAW의 다음 트랙/마스터 버스로 넘깁니다.

---

## 1.6 첫 번째로 읽어보는 JUCE `processBlock()` 코드

아직 개발 환경을 구축하기 전이지만, JUCE의 DSP 코드가 실제로 어떻게 생겼는지 간단한 게인(Gain) 플러그인 핵심 코드를 미리 살펴보겠습니다.

```cpp
// 예시: 최소한의 스테레오 게인 처리 (C++20 / JUCE 8)
void GainAudioProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                       juce::MidiBuffer& midiMessages)
{
    juce::ScopedNoDenormals noDenormals; // 1. 서브노멀 부동소수점 성능 저하 방지
    juce::ignoreUnused (midiMessages);

    const auto totalNumInputChannels  = getTotalNumInputChannels();
    const auto totalNumOutputChannels = getTotalNumOutputChannels();

    // 2. 입력이 없는 여분 출력 채널은 반드시 0으로 초기화 (쓰레기 값 방지)
    for (int ch = totalNumInputChannels; ch < totalNumOutputChannels; ++ch)
        buffer.clear (ch, 0, buffer.getNumSamples());

    // 3. 원자적(atomic)으로 현재 게인 값(dB -> 선형 배율) 읽기
    const float currentGain = juce::Decibels::decibelsToGain (gainDbParam.load (std::memory_order_relaxed));

    // 4. 채널별 · 샘플별 인플레이스(In-place) 게인 적용
    for (int ch = 0; ch < totalNumInputChannels; ++ch)
    {
        float* channelData = buffer.getWritePointer (ch);
        for (int i = 0; i < buffer.getNumSamples(); ++i)
            channelData[i] *= currentGain;
    }
}
```

이 20줄 남짓한 코드 안에도 중요한 실전 습관들이 모두 들어 있습니다.

- `juce::ScopedNoDenormals`: 아주 작은 부동소수점 값(Denormal)이 CPU 연산 속도를 수십 배 떨어뜨리는 현상을 막습니다.
- 여분 출력 채널 `clear()`: 버퍼가 재사용되므로 입력이 없는 채널을 비우지 않으면 직전 프레임의 굉음이 날 수 있습니다.
- `std::atomic` 읽기: UI 스레드가 `gainDbParam`을 변경해도 락 없이 안전하게 값을 읽어옵니다.
- 인플레이스(In-place) 연산: 새 버퍼를 할당하지 않고 전달받은 `buffer`의 메모리를 직접 수정합니다.

(실제 상용 플러그인에서는 급격한 게인 변화로 인한 클릭 노이즈를 막기 위해 `juce::SmoothedValue<float>`를 사용하며, 이는 9장과 10장에서 자세히 구현합니다.)

---

## 1.7 Standalone 오디오 앱 vs 오디오 플러그인

JUCE를 사용하면 두 가지 형태의 오디오 소프트웨어를 만들 수 있습니다.

| 비교 항목 | Standalone 앱 (`AudioAppComponent`) | 오디오 플러그인 (`AudioProcessor`) |
| :--- | :--- | :--- |
| 실행 주체 | 자체 OS 프로세스 | DAW 호스트 내부(또는 별도 샌드박스) |
| 오디오 장치 제어 | 앱이 `AudioDeviceManager`로 직접 관리 | DAW가 관리하고 플러그인에 버퍼만 전달 |
| 진입점 | `START_JUCE_APPLICATION` | `createPluginFilter()` |
| UI 수명주기 | 앱 종료 시까지 유지 | 창을 닫으면 `Editor`만 소멸 가능 |
| 대표 활용 | 라이브 믹서, 신스 에디터, 측정 도구 | EQ, 컴프레서, 리버브, 가상악기(VST3/AU) |

본 교재는 4~6장에서 Standalone 앱 구조를 통해 JUCE GUI와 오디오 장치 제어를 탄탄히 익힌 뒤, 8장부터 플러그인 아키텍처와 DSP·시각화·제품화까지 자연스럽게 확장합니다.

---

## 1.8 운영체제별 오디오 드라이버(백엔드) 비교

크로스 플랫폼 오디오 개발에서는 OS마다 서로 다른 오디오 드라이버 모델을 이해해 두면 문제 해결이 빨라집니다.

| OS | 주요 오디오 API | 지연 시간(레이턴시) | 특징 및 실무 참고 |
| :--- | :--- | :---: | :--- |
| **Windows** | **ASIO** | 매우 낮음 (수 ms) | 전문 오디오 인터페이스 표준, DAW·라이브 연주 권장 |
| **Windows** | **WASAPI (Shared / Exclusive)** | 낮음~중간 | OS 기본 내장 드라이버, 일반 사용자·Standalone 앱에 적합 |
| **macOS** | **CoreAudio** | 매우 낮음 | OS 수준 저지연 통합 아키텍처, 별도 드라이버 설치 불필요 |
| **Linux** | **ALSA / JACK / PipeWire** | 낮음~매우 낮음 | PipeWire가 PulseAudio/JACK을 통합하는 최신 추세 |

JUCE의 `juce_audio_devices` 모듈은 위 드라이버 차이를 단일 인터페이스로 감싸므로, 개발자는 플랫폼별 C API를 직접 호출하지 않고도 동일한 오디오 콜백 코드를 작성할 수 있습니다.

---

## 1.9 JUCE 8의 주요 변화와 현대 C++20 준비 체크리스트

오래된 블로그나 튜토리얼(JUCE 5/6 기준)과 JUCE 8을 함께 볼 때 헷갈리지 않도록 핵심 변화를 정리해 둡니다.

- **CMake 우선 워크플로**: Projucer 없이 `FetchContent`와 `juce_add_plugin`으로 CI/CD 자동화가 쉬워졌습니다.
- **렌더링 엔진 현대화**: Windows에서 **Direct2D** 백엔드를 지원하고, 폰트 설정 API는 `juce::FontOptions` 사용이 권장됩니다.
- **WebView 하이브리드 UI 지원**: 필요한 경우 `WebBrowserComponent`로 HTML/CSS/TypeScript UI를 플러그인 내부에 통합할 수 있습니다. (단, 본 교재는 네이티브 C++ 성능과 직관성을 중심으로 다룹니다.)
- **C++20 활용**: `std::span`, `constexpr` 수학 상수(`<numbers>`의 `std::numbers::pi_v<float>`), `std::atomic_ref`, `[[nodiscard]]` 등을 적극 활용하면 더 안전하고 깔끔한 DSP 코드를 작성할 수 있습니다.

```cpp
#include <numbers>
#include <span>

// C++20 std::span으로 원시 포인터 + 길이 대신 안전하게 버퍼 구간을 표현하는 예
void applySoftClip (std::span<float> samples, float drive) noexcept
{
    for (float& s : samples)
        s = std::tanh (s * drive);
}
```

---

## 요약

- 실시간 오디오는 짧은 시간 예산(예: 48 kHz / 128 samples ≈ 2.67 ms) 안에 **결정론적**으로 완료되어야 하며, 오디오 스레드에서는 동적 할당·락·I/O를 절대 피해야 합니다.
- JUCE 8은 단일 C++20 코드베이스에서 VST3, AU, Standalone 등을 빌드할 수 있게 해주는 모듈형 크로스 플랫폼 프레임워크입니다.
- 오디오 플러그인은 `AudioProcessor`(오디오 스레드)와 `AudioProcessorEditor`(메시지/UI 스레드)의 듀얼 스레드 구조로 동작하며, APVTS·`std::atomic`·Lock-Free FIFO로 통신합니다.
- `processBlock()`은 `ScopedNoDenormals`, 미사용 출력 채널 초기화, 인플레이스 버퍼 처리가 기본입니다.

---

## 연습문제

1. 샘플레이트가 **44,100 Hz**이고 버퍼 크기가 **64 샘플**일 때와 **512 샘플**일 때의 오디오 콜백 시간 예산(ms)을 각각 계산해 보세요. 레이턴시와 CPU 안정성 관점에서 두 설정의 트레이드오프를 한 문장으로 정리해 보세요.
2. 아래 작업 중 `processBlock()` 내부에서 **안전한 작업**과 **위험한 작업**을 구분하고, 위험한 작업의 대안을 적어 보세요.
   - (a) `std::atomic<float>::load()` 호출
   - (b) `std::string msg = "gain=" + std::to_string(g);`
   - (c) `std::array<float, 1024>` 스택 또는 사전 할당 멤버 배열 접근
   - (d) `juce::ScopedLock`으로 파라미터 구조체 잠그기
3. `GainAudioProcessor::processBlock()` 예제에서 `buffer.applyGain(currentGain);`를 사용하면 채널/샘플 루프를 한 줄로 줄일 수 있습니다. `applyGain`을 사용할 때와 직접 루프를 작성할 때(예: 샘플별 `SmoothedValue` 적용) 각각 어떤 상황이 더 적합한지 생각해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 개발 환경 구축과 CMake 프로젝트 ▶](ch02-개발환경구축과CMake프로젝트.md)
