# 2장. 개발 환경 구축과 CMake 프로젝트

[◀ 이전: 1장. 오디오 프로그래밍과 JUCE 개요](ch01-오디오프로그래밍과JUCE개요.md) | [📖 목차](00-목차.md) | [다음: 3장. 디지털 오디오 기초: 샘플링과 버퍼 ▶](ch03-디지털오디오기초_샘플링과버퍼.md)

---

과거 JUCE 프로젝트는 전용 GUI 도구인 **Projucer**로 `.jucer` 파일을 관리했습니다. 그러나 현대 JUCE 8 실무에서는 **CMake**가 사실상 표준입니다. CMake를 사용하면 Git 버전 관리와 코드 리뷰가 깔끔해지고, GitHub Actions 같은 CI/CD 파이프라인에서 Windows·macOS·Linux 플러그인을 자동 빌드할 수 있으며, `FetchContent`로 JUCE 버전과 외부 라이브러리(Catch2, nlohmann/json 등)를 코드로 고정할 수 있습니다.

이 장에서는 운영체제별 C++20 개발 환경을 준비하고, JUCE 8을 `FetchContent`로 연동한 첫 번째 **VST3 / AU / Standalone** 플러그인 CMake 프로젝트를 직접 빌드합니다.

---

## 2.1 운영체제별 필수 개발 도구 설치

### 공통 필수 도구

- **CMake 3.22 이상** (JUCE 8 및 `CMakePresets.json` 권장: 3.25+)
- **Git** (JUCE 소스 가져오기 및 버전 관리)
- **Ninja** (선택 사항이지만 증분 빌드 속도가 매우 빠름)

### Windows 10 / 11

1. **Visual Studio 2022** (Community 무료 버전 가능) 설치 시 **"C++를 사용한 데스크톱 개발"** 워크로드를 선택합니다.
2. **CMake**, **Git for Windows**를 설치합니다(`winget` 활용 가능).

```powershell
winget install --id Kitware.CMake -e
winget install --id Git.Git -e
winget install --id Ninja-build.Ninja -e
```

### macOS (Apple Silicon / Intel)

1. App Store에서 **Xcode**를 설치하고 최초 실행 후 명령줄 도구를 설치합니다.

```bash
xcode-select --install
brew install cmake ninja git
```

> **팁**: Apple Silicon(M1~M4) Mac에서 유니버설 바이너리(arm64 + x86_64)로 배포하려면 CMake 구성 시 `-DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"` 옵션을 추가하면 됩니다.

### Linux (Ubuntu / Debian 기준)

Linux에서는 오디오 백엔드(ALSA/JACK)와 그래픽/폰트/브라우저 관련 시스템 개발 패키지가 필요합니다.

```bash
sudo apt update
sudo apt install -y \
    build-essential cmake ninja-build git pkg-config \
    libasound2-dev libjack-jackd2-dev \
    libfreetype6-dev libx11-dev libxinerama-dev \
    libxrandr-dev libxcursor-dev libxcomposite-dev \
    libcurl4-openssl-dev libwebkit2gtk-4.1-dev \
    libgtk-3-dev mesa-common-dev
```

> **주의**: JUCE 8에서 WebView 기반 UI(`juce_gui_extra`)를 사용하지 않는다면 `JUCE_WEB_BROWSER=0` 및 `JUCE_USE_CURL=0`을 컴파일 정의에 추가해 Linux 패키지 의존성과 빌드 시간을 크게 줄일 수 있습니다.

### 설치 확인

```bash
cmake --version
git --version
```

정상 출력 예시는 다음과 같습니다.

```text
cmake version 3.30.5
git version 2.47.0
```

---

## 2.2 권장 프로젝트 디렉터리 구조

유지보수가 쉬운 JUCE 플러그인 프로젝트의 기본 폴더 구조입니다.

```text
HelloGain/
├── CMakeLists.txt
├── CMakePresets.json          # (선택) Debug/Release 빌드 프리셋
├── Source/
│   ├── PluginProcessor.h
│   ├── PluginProcessor.cpp
│   ├── PluginEditor.h
│   └── PluginEditor.cpp
└── build/                     # Git에서 제외(.gitignore)
```

- `build/` 디렉터리는 반드시 `.gitignore`에 추가합니다.
- **소스 파일(Source)**과 **빌드 산출물(build)**을 분리하는 **Out-of-source 빌드**가 CMake의 기본 원칙입니다.

---

## 2.3 CMake + FetchContent로 JUCE 8 연동하기

### 방법 비교: `FetchContent` vs Git Submodule

| 방식 | 장점 | 단점 | 추천 상황 |
| :--- | :--- | :--- | :--- |
| **`FetchContent`** | `CMakeLists.txt`만으로 버전 고정, 저장소가 가벼움 | 최초 구성 시 인터넷 필요(캐시 후 오프라인 가능) | 개인 학습, 팀 표준, CI/CD |
| **Git Submodule** | 오프라인 환경·커스텀 포크 패치 관리 용이 | `git submodule update` 관리 번거로움 | 사내 포크 유지, 완전 오프라인 빌드 |
| **시스템 사전 설치 (`CPM` / `CPM_SOURCE_CACHE`)** | 여러 프로젝트에서 JUCE 캐시 공유 | 초기 환경 변수 설정 필요 | 다수의 플러그인을 동시 개발 |

실전 팁으로, `FETCHCONTENT_SOURCE_DIR_JUCE` 또는 환경 변수 `JUCE_DIR`을 활용하면 JUCE를 프로젝트마다 다시 내려받지 않고 한 번 받아 둔 폴더를 재사용할 수 있습니다.

### 플러그인용 `CMakeLists.txt` 전체 예제

아래는 **VST3, AU(macOS), Standalone** 타깃을 동시에 생성하는 C++20 기반 `CMakeLists.txt`입니다.

```cmake
cmake_minimum_required(VERSION 3.22)

project(HelloGain VERSION 0.1.0 LANGUAGES C CXX)

# C++20 표준 전역 설정
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# FetchContent로 JUCE 8 태그 가져오기
include(FetchContent)
FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG        8.0.4
    GIT_SHALLOW    TRUE
)
FetchContent_MakeAvailable(JUCE)

# 오디오 플러그인 타깃 정의
juce_add_plugin(HelloGain
    COMPANY_NAME                "MyAudioLab"
    BUNDLE_ID                   "com.myaudiolab.hellogain"
    IS_SYNTH                    FALSE
    NEEDS_MIDI_INPUT            FALSE
    NEEDS_MIDI_OUTPUT           FALSE
    IS_MIDI_EFFECT              FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD     TRUE

    PLUGIN_MANUFACTURER_CODE    Malb       # 반드시 4글자, 대문자 1개 이상 포함
    PLUGIN_CODE                 Hgan       # 반드시 4글자, 플러그인별 고유 ID
    FORMATS                     AU VST3 Standalone
    PRODUCT_NAME                "Hello Gain"
)

# 소스 파일 등록 (GLOB 대신 명시적 나열 권장)
target_sources(HelloGain
    PRIVATE
        Source/PluginProcessor.h
        Source/PluginProcessor.cpp
        Source/PluginEditor.h
        Source/PluginEditor.cpp
)

# 컴파일 타임 옵션 및 경고 수준 설정
target_compile_definitions(HelloGain
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_DISPLAY_SPLASH_SCREEN=0
)

# 필요한 JUCE 모듈 링크
target_link_libraries(HelloGain
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
```

### 주요 `juce_add_plugin` 옵션 해설

| 옵션 | 설명 |
| :--- | :--- |
| `COMPANY_NAME` / `BUNDLE_ID` | 제조사 이름과 macOS/iOS 역도메인 번들 식별자 |
| `IS_SYNTH` | 가상악기(신시사이저/샘플러)면 `TRUE`, 오디오 이펙트면 `FALSE` |
| `NEEDS_MIDI_INPUT` | 이펙트라도 MIDI 제어(사이드체인/보코더 등)가 필요하면 `TRUE` |
| `COPY_PLUGIN_AFTER_BUILD` | 빌드 직후 OS의 표준 플러그인 폴더(VST3/AU)로 자동 복사 |
| `PLUGIN_MANUFACTURER_CODE` | 4바이트 고유 제조사 코드 (**최소 대문자 1개 필수** — AU 규칙) |
| `PLUGIN_CODE` | 4바이트 고유 플러그인 코드 (같은 제조사 내 중복 금지) |
| `FORMATS` | `VST3`, `AU`(macOS 전용), `Standalone`, `AAX` 등 원하는 포맷 지정 |

> **참고**: `juce::juce_audio_utils`를 링크하면 의존성으로 `juce_core`, `juce_events`, `juce_graphics`, `juce_gui_basics`, `juce_audio_basics`, `juce_audio_devices`, `juce_audio_processors` 등이 자동으로 함께 링크됩니다.

### (비교) Standalone GUI 오디오 앱일 때: `juce_add_gui_app`

4~6장에서 다룰 독립 실행형 오디오 애플리케이션은 `juce_add_plugin` 대신 `juce_add_gui_app`을 사용합니다.

```cmake
juce_add_gui_app(MyAudioApp
    PRODUCT_NAME "My Audio App"
    COMPANY_NAME "MyAudioLab"
)
```

---

## 2.4 최소 플러그인 소스 파일 작성

빌드 테스트를 위해 최소한의 `PluginProcessor`와 `PluginEditor`를 작성합니다.

### `Source/PluginProcessor.h`

```cpp
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>

class HelloGainProcessor : public juce::AudioProcessor
{
public:
    HelloGainProcessor();
    ~HelloGainProcessor() override = default;

    void prepareToPlay (double sampleRate, int samplesPerBlock) override;
    void releaseResources() override;
    bool isBusesLayoutSupported (const BusesLayout& layouts) const override;
    void processBlock (juce::AudioBuffer<float>&, juce::MidiBuffer&) override;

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
    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (HelloGainProcessor)
};
```

### `Source/PluginProcessor.cpp`

```cpp
#include "PluginProcessor.h"
#include "PluginEditor.h"

HelloGainProcessor::HelloGainProcessor()
    : AudioProcessor (BusesProperties()
                          .withInput  ("Input",  juce::AudioChannelSet::stereo(), true)
                          .withOutput ("Output", juce::AudioChannelSet::stereo(), true))
{
}

void HelloGainProcessor::prepareToPlay (double, int) {}
void HelloGainProcessor::releaseResources() {}

bool HelloGainProcessor::isBusesLayoutSupported (const BusesLayout& layouts) const
{
    const auto outSet = layouts.getMainOutputChannelSet();
    if (outSet != juce::AudioChannelSet::mono() && outSet != juce::AudioChannelSet::stereo())
        return false;

    return outSet == layouts.getMainInputChannelSet();
}

void HelloGainProcessor::processBlock (juce::AudioBuffer<float>& buffer,
                                       juce::MidiBuffer& midiMessages)
{
    juce::ScopedNoDenormals noDenormals;
    juce::ignoreUnused (midiMessages);

    for (int ch = getTotalNumInputChannels(); ch < getTotalNumOutputChannels(); ++ch)
        buffer.clear (ch, 0, buffer.getNumSamples());

    // 현재는 패스스루 + -6 dB 감쇠 테스트
    buffer.applyGain (0.5f);
}

juce::AudioProcessorEditor* HelloGainProcessor::createEditor()
{
    return new HelloGainEditor (*this);
}

void HelloGainProcessor::getStateInformation (juce::MemoryBlock&) {}
void HelloGainProcessor::setStateInformation (const void*, int) {}

// DAW / Standalone이 호출하는 진입점 팩토리 함수
juce::AudioProcessor* JUCE_CALLTYPE createPluginFilter()
{
    return new HelloGainProcessor();
}
```

### `Source/PluginEditor.h` & `Source/PluginEditor.cpp`

```cpp
// PluginEditor.h
#pragma once
#include "PluginProcessor.h"

class HelloGainEditor : public juce::AudioProcessorEditor
{
public:
    explicit HelloGainEditor (HelloGainProcessor&);
    ~HelloGainEditor() override = default;

    void paint (juce::Graphics&) override;
    void resized() override;

private:
    HelloGainProcessor& audioProcessor;
    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (HelloGainEditor)
};
```

```cpp
// PluginEditor.cpp
#include "PluginEditor.h"

HelloGainEditor::HelloGainEditor (HelloGainProcessor& p)
    : AudioProcessorEditor (&p), audioProcessor (p)
{
    juce::ignoreUnused (audioProcessor);
    setSize (400, 240);
}

void HelloGainEditor::paint (juce::Graphics& g)
{
    g.fillAll (juce::Colour::fromRGB (24, 28, 36));
    g.setColour (juce::Colours::white);
    g.setFont (juce::FontOptions (22.0f, juce::Font::bold));
    g.drawFittedText ("Hello JUCE 8 Gain!", getLocalBounds(),
                      juce::Justification::centred, 1);
}

void HelloGainEditor::resized() {}
```

---

## 2.5 CMake 구성, 빌드 및 실행

터미널에서 프로젝트 루트로 이동해 아래 명령을 실행합니다.

### macOS / Linux (Ninja 기준)

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

### Windows (Visual Studio 2022)

```powershell
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release --parallel
```

빌드가 성공하면 `build/HelloGain_artefacts/` 아래에 포맷별 산출물이 생성됩니다.

```text
build/HelloGain_artefacts/Release/
├── Standalone/
│   └── Hello Gain.exe          (macOS: Hello Gain.app)
├── VST3/
│   └── Hello Gain.vst3/
└── AU/                         (macOS 전용)
    └── Hello Gain.component/
```

`COPY_PLUGIN_AFTER_BUILD TRUE`를 설정했다면 OS의 기본 플러그인 경로에도 자동 복사됩니다.

| OS | VST3 기본 경로 | AU 기본 경로 |
| :--- | :--- | :--- |
| Windows | `C:\Program Files\Common Files\VST3\` | 미지원 |
| macOS | `~/Library/Audio/Plug-Ins/VST3/` | `~/Library/Audio/Plug-Ins/Components/` |
| Linux | `~/.vst3/` | 미지원 |

> **팁**: Windows에서 `C:\Program Files\Common Files\VST3\` 복사가 권한 오류로 실패하면, `COPY_PLUGIN_AFTER_BUILD FALSE`로 바꾸고 개발용 사용자 폴더(예: `%LOCALAPPDATA%\Programs\Common\VST3\`)에 복사하거나 `DAW`의 커스텀 VST3 스캔 경로로 `build/HelloGain_artefacts/Release/VST3/`를 직접 지정하면 관리자 권한 없이도 편하게 테스트할 수 있습니다.

---

## 2.6 자주 만나는 빌드 오류와 해결

1. **JUCE 헤더를 찾지 못함 (`#include <juce_audio_processors/...>`)**
   - `target_link_libraries`에 `juce::juce_audio_utils` 또는 `juce::juce_audio_processors`가 포함되었는지 확인하세요.
2. **CMake 구성 시 Git clone이 너무 느림**
   - `GIT_SHALLOW TRUE` 옵션을 넣었는지 확인하고, 한 번 클론한 JUCE 디렉터리를 `-DFETCHCONTENT_SOURCE_DIR_JUCE=/path/to/JUCE`로 지정해 재사용하세요.
3. **AU 빌드에서 플러그인 코드 경고/실패**
   - `PLUGIN_MANUFACTURER_CODE`와 `PLUGIN_CODE`는 정확히 **4글자**여야 하며, 제조사 코드는 대문자를 **최소 1개 이상** 포함해야 합니다.
4. **VST3 빌드 직후 DAW에 보이지 않음**
   - DAW 설정에서 **Rescan Plugins**를 실행하고, 개발 중에는 `Standalone` 타깃으로 UI/DSP를 먼저 검증한 뒤 VST3를 호스트에 로드하는 것이 훨씬 빠릅니다.

---

## 요약

- 현대 JUCE 8 프로젝트는 Projucer 대신 **CMake + `FetchContent` + C++20** 조합이 표준입니다.
- `juce_add_plugin()` 하나로 VST3, AU, Standalone 타깃을 동시에 선언하고, `target_link_libraries()`로 필요한 JUCE 모듈만 깔끔하게 링크합니다.
- `createPluginFilter()`는 DAW와 Standalone 래퍼가 `AudioProcessor` 인스턴스를 생성하는 진입점입니다.
- `Release` 빌드로 최적화 성능을 확인하고, `Debug` 빌드로 브레이크포인트 및 `JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR` 메모리 누수 검사를 병행하세요.

---

## 연습문제

1. 위 `HelloGain` 프로젝트를 직접 구성하고 **Standalone** 타깃을 빌드·실행하여 `"Hello JUCE 8 Gain!"` 창이 뜨는지 확인하세요.
2. `CMakeLists.txt`에서 `PLUGIN_NAME`, `PRODUCT_NAME`, `PLUGIN_CODE`를 자신의 이니셜을 반영한 고유 값으로 수정하고 다시 빌드하여 `HelloGain_artefacts/` 아래의 산출물 이름이 어떻게 바뀌는지 확인하세요.
3. `CMakePresets.json` 파일을 직접 작성해 `debug` 프리셋(`CMAKE_BUILD_TYPE=Debug`)과 `release` 프리셋(`CMAKE_BUILD_TYPE=Release`)을 분리하고 `cmake --preset debug`로 구성해 보세요.

---

[◀ 이전: 1장. 오디오 프로그래밍과 JUCE 개요](ch01-오디오프로그래밍과JUCE개요.md) | [📖 목차](00-목차.md) | [다음: 3장. 디지털 오디오 기초: 샘플링과 버퍼 ▶](ch03-디지털오디오기초_샘플링과버퍼.md)
