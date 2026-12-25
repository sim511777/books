# 16장. VST3, AU, Standalone 빌드와 검증

[◀ 이전: 15장. 파형/스펙트럼 시각화와 커스텀 UI](ch15-파형_스펙트럼시각화와커스텀UI.md) | [📖 목차](00-목차.md) | [다음: 17장. CPU 성능 최적화와 SIMD, 프로파일링 ▶](ch17-CPU성능최적화와SIMD_프로파일링.md)

---

플러그인 개발의 마지막 관문은 **내 컴퓨터의 Debug 빌드를 넘어, 사용자의 DAW(Digital Audio Workstation)에서 안정적으로 로드되고 검증을 통과하는 배포 가능한 바이너리를 만드는 것**입니다. JUCE 8은 단일 CMake 프로젝트에서 VST3, Audio Unit(AU), Standalone, LV2 등 여러 포맷을 동시에 빌드할 수 있지만, 각 포맷의 디렉터리 구조, OS별 설치 경로, 서명·공증 요구사항, 자동 검증 도구(`pluginval`, `auval`, Steinberg `validator`)를 정확히 이해해야 배포 사고를 막을 수 있습니다.

이 장에서는 JUCE 8과 C++20 기준으로 **VST3 / AU / Standalone 멀티 포맷 빌드 설정**, **Release 빌드와 플랫폼별 서명·배포 준비**, **pluginval·auval·VST3 validator 기반 자동 검증**, 그리고 **CI/CD 연동과 DAW 실전 테스트 체크리스트**를 다룹니다.

---

## 16.1 플러그인 포맷 비교와 CMake 설정

JUCE의 `juce_add_plugin()` 함수는 공통 타깃(Shared Code)을 한 번만 컴파일한 뒤, 각 포맷별 래퍼(Wrapper)를 링크하여 여러 플러그인 바이너리를 생성합니다.

| 포맷 | 지원 OS | 대표 DAW | 확장자 / 번들 구조 | 비고 |
| --- | --- | --- | --- | --- |
| **VST3** | Windows, macOS, Linux | Cubase, Ableton Live, Reaper, FL Studio, Studio One | `.vst3` 번들 폴더 | 크로스플랫폼 표준 포맷, MIDI/자동화/다중 버스 지원 |
| **AU (Audio Unit)** | macOS 전용 | Logic Pro, GarageBand, MainStage, Ableton Live | `.component` 번들 폴더 | macOS 시스템 레지스트리(AudioComponent) 등록 필요 |
| **Standalone** | Windows, macOS, Linux | 독립 실행 앱 (DAW 불필요) | `.exe` / `.app` / 바이너리 | 빠른 디버깅, 라이브 연주, 오디오 장치 설정 창 자동 제공 |
| **LV2** | Linux, macOS, Windows | Ardour, Reaper, Carla | `.lv2` 번들 폴더 | 오픈소스 Linux 생태계 중심 |
| **AAX** | Windows, macOS | Pro Tools | `.aaxplugin` | 별도 Avid AAX SDK 및 서명(PACE) 계약 필요 |

### 프로덕션용 `CMakeLists.txt` 예시 (JUCE 8 / C++20)

아래 예시는 실제 배포를 염두에 두고 VST3, AU(macOS), Standalone을 한 번에 구성하는 `CMakeLists.txt`입니다.

```cmake
cmake_minimum_required(VERSION 3.22)
project(SynthForge VERSION 1.2.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# macOS 배포 최소 버전 및 Universal Binary(Apple Silicon + Intel) 설정
if(APPLE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS version")
    set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64" CACHE STRING "Build architectures for macOS")
endif()

# JUCE 서브모듈 또는 FetchContent
add_subdirectory(JUCE)

set(PLUGIN_FORMATS VST3 Standalone)
if(APPLE)
    list(APPEND PLUGIN_FORMATS AU)
endif()

juce_add_plugin(SynthForge
    COMPANY_NAME "KAudioLabs"
    COMPANY_WEBSITE "https://example.com"
    COMPANY_EMAIL "support@example.com"
    BUNDLE_ID "com.kaudiolabs.synthforge"

    # 4글자 고유 코드 (Manufacturer / Plugin Code) - 반드시 영문 대문자/숫자 조합 권장
    PLUGIN_MANUFACTURER_CODE Kalb
    PLUGIN_CODE Sfrg

    # 포맷 및 특성
    FORMATS ${PLUGIN_FORMATS}
    PRODUCT_NAME "SynthForge"
    VERSION "${PROJECT_VERSION}"

    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE

    # 개발 중 편의 옵션: 배포/CI에서는 OFF로 두고 패키징 스크립트로 복사하는 것을 권장
    COPY_PLUGIN_AFTER_BUILD OFF

    # VST3 / AU 메타데이터
    VST3_CATEGORIES Instrument Synth
    AU_MAIN_TYPE kAudioUnitType_MusicDevice
    VST3_AUTO_MANIFEST FALSE
)

target_sources(SynthForge
    PRIVATE
        Source/PluginProcessor.cpp
        Source/PluginEditor.cpp
)

target_compile_definitions(SynthForge
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_DISPLAY_SPLASH_SCREEN=0
        JUCE_REPORT_APP_USAGE=0
)

target_link_libraries(SynthForge
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
```

> **주의 (고유 코드 충돌과 AU 규칙)**
> `PLUGIN_MANUFACTURER_CODE`와 `PLUGIN_CODE`는 정확히 4바이트 문자여야 하며, Logic Pro의 `auval` 검증은 **제조사 코드에 최소 하나의 대문자**가 포함될 것을 요구합니다. 한 번 출시한 플러그인의 `PLUGIN_CODE`나 `BUNDLE_ID`를 변경하면 사용자의 기존 DAW 프로젝트가 플러그인을 찾지 못하므로 출시 전 반드시 확정해야 합니다.

### 빌드 커맨드 (Release 모드)

Debug 빌드는 최적화(`-O0`, `/Od`)가 꺼져 있고 런타임 어서션이 많아 실제 오디오 지연(underrun)을 유발합니다. 검증과 배포는 항상 **Release** 또는 **RelWithDebInfo**로 수행합니다.

```bash
# Windows (Visual Studio 2022, x64)
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release --parallel

# macOS (Ninja 또는 Xcode, Universal Binary)
cmake -B build -G Xcode -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel

# Linux (Ninja)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

빌드가 성공하면 `build/SynthForge_artefacts/Release/` 아래에 다음 산출물이 생성됩니다.

```text
build/SynthForge_artefacts/Release/
├── VST3/
│   └── SynthForge.vst3/
│       └── Contents/
│           ├── x86_64-win/SynthForge.vst3   (Windows)
│           └── MacOS/SynthForge             (macOS)
├── AU/                                      (macOS 전용)
│   └── SynthForge.component/
└── Standalone/
    ├── SynthForge.exe                       (Windows)
    └── SynthForge.app/                      (macOS)
```

> **팁: `JUCE_VST3_CAN_REPLACE_VST2=0`**
> 신규 VST3 플러그인을 개발할 때는 `JUCE_VST3_CAN_REPLACE_VST2=0`으로 설정하는 것이 표준입니다. 이 매크로를 `1`로 두면 VST2 호환 GUID 로직이 활성화되어 불필요한 경고나 매니페스트 불일치를 초래할 수 있습니다.

---

## 16.2 OS별 플러그인 설치 경로와 배포 주의사항

사용자의 DAW가 플러그인을 스캔할 수 있도록 지정된 시스템 경로에 번들을 배치해야 합니다.

| 플랫폼 | 포맷 | 시스템 표준 설치 경로 |
| --- | --- | --- |
| **Windows** | VST3 | `C:\Program Files\Common Files\VST3\` |
| **macOS** | VST3 | `/Library/Audio/Plug-Ins/VST3/` (전체) 또는 `~/Library/Audio/Plug-Ins/VST3/` (사용자) |
| **macOS** | AU | `/Library/Audio/Plug-Ins/Components/` (전체) 또는 `~/Library/Audio/Plug-Ins/Components/` (사용자) |
| **Linux** | VST3 | `/usr/lib/vst3/` (전체) 또는 `~/.vst3/` (사용자) |

### Windows 배포 체크리스트

1. **런타임 라이브러리 정적 링크 검토**: MSVC의 `/MT`(정적 CRT) 또는 `/MD`(동적 CRT + VC++ 재배포 패키지 설치) 중 하나를 일관되게 선택합니다.
2. **VST3 번들 구조 유지**: 최신 VST3는 단일 `.vst3` 파일이 아니라 **폴더 번들(`SynthForge.vst3/Contents/x86_64-win/SynthForge.vst3`)** 형태입니다. 인스톨러(Inno Setup, WiX 등)가 하위 디렉터리 구조를 그대로 복사해야 합니다.
3. **코드 서명(Authenticode)**: 서명되지 않은 `.exe` 인스톨러나 `.vst3` 바이너리는 Windows SmartScreen 경고를 유발합니다. `signtool.exe`로 SHA-256 타임스탬프 서명을 적용하는 것이 권장됩니다.

### macOS 코드 서명과 공증(Notarization)

Apple Silicon(arm64) 기반 macOS에서는 **서명되지 않은 바이너리는 아예 실행되거나 DAW에 로드되지 않습니다.** 로컬 테스트는 ad-hoc 서명(`-s -`)으로도 되지만, 외부 배포 시에는 Apple Developer ID 서명과 공증(notarization)이 필수입니다.

```bash
# 1. Hardened Runtime으로 VST3 / AU / App 서명
codesign --force --deep --options runtime --timestamp \
  --sign "Developer ID Application: KAudioLabs (TEAMID1234)" \
  build/SynthForge_artefacts/Release/VST3/SynthForge.vst3

codesign --force --deep --options runtime --timestamp \
  --sign "Developer ID Application: KAudioLabs (TEAMID1234)" \
  build/SynthForge_artefacts/Release/AU/SynthForge.component

# 2. 서명 검증
codesign --verify --deep --strict --verbose=2 \
  build/SynthForge_artefacts/Release/VST3/SynthForge.vst3

# 3. zip으로 묶어 공증 제출 (notarytool)
ditto -c -k --keepParent \
  build/SynthForge_artefacts/Release/VST3/SynthForge.vst3 \
  SynthForge-VST3.zip

xcrun notarytool submit SynthForge-VST3.zip \
  --keychain-profile "AC_PASSWORD" \
  --wait

# 4. 티켓 스테이플링 (번들 형태 배포 시 .pkg 또는 .dmg에 주로 적용)
xcrun stapler staple SynthForge.pkg
```

> **주의: AU 캐시 무효화**
> macOS에서 새 `.component`를 설치했는데도 Logic Pro가 구버전을 표시한다면, 터미널에서 `killall -9 AudioComponentRegistrar`를 실행하거나 `~/Library/Caches/AudioUnitCache/`를 비운 뒤 다시 스캔하세요.

---

## 16.3 `pluginval`로 자동 플러그인 검증하기

**pluginval**은 Tracktion이 관리하는 오픈소스 크로스플랫폼 오디오 플러그인 검증 도구입니다. 수많은 DAW에서 발생하는 크래시, 데드락, 상태 복원 버그, 파라미터 범위 오류를 출시 전에 자동으로 잡아냅니다.

### Strictness Level 이해하기

`pluginval`은 1부터 10까지 엄격도(strictness level)를 제공합니다.

| 레벨 | 주요 검증 내용 | 권장 시점 |
| --- | --- | --- |
| **1 ~ 3** | 기본 로딩, 메타데이터, 오디오 블록 처리 | 초기 프로토타입 점검 |
| **5** | 파라미터 읽기/쓰기, 상태 저장·복원, 다양한 버퍼 크기·샘플레이트 | 일반 개발 중 CI 검증 (최소 기준) |
| **7 ~ 8** | 멀티스레드 오디오/UI 동시 조작, fuzz 테스트(무작위 파라미터), 백그라운드 스레드 호출 | 베타 릴리스 전 |
| **10** | 가장 엄격한 스레드 안전성, 할당/재진입/예외 상황 극한 테스트 | 프로덕션 출시 필수 목표 |

### CLI 실행 예시

```bash
# Windows: Strictness Level 10으로 VST3 검증 (UI 테스트 포함)
pluginval.exe --strictness-level 10 --validate-in-process --timeout-ms 60000 ^
  --output-dir .\validation_logs ^
  --validate "build\SynthForge_artefacts\Release\VST3\SynthForge.vst3"

# macOS / Linux: 헤드리스(CI) 환경에서 실행
./pluginval --strictness-level 10 --validate-in-process --random-seed 42 \
  --validate "build/SynthForge_artefacts/Release/VST3/SynthForge.vst3"
```

정상적으로 통과하면 아래와 유사한 로그가 출력되고 종료 코드 `0`을 반환합니다.

```text
Random seed: 0x2a
Validation started: 25 Dec 2026 10:15:02am
Strictness level: 10
-----------------------------------------------------------------
Starting tests in: pluginval / Scan for plugins located in: .../SynthForge.vst3
Num plugins found: 1

Testing plugin: VST3-SynthForge-1a2b3c4d
KAudioLabs: SynthForge v1.2.0

Starting tests in: pluginval / Open plugin (cold)...
Completed tests in pluginval / Open plugin (cold)
Starting tests in: pluginval / Plugin info...
Completed tests in pluginval / Plugin info
Starting tests in: pluginval / Audio processing...
Testing with sample rate [44100] and block size [64]
Testing with sample rate [48000] and block size [512]
Testing with sample rate [96000] and block size [1024]
Completed tests in pluginval / Audio processing
Starting tests in: pluginval / Fuzz parameters...
Completed tests in pluginval / Fuzz parameters
Starting tests in: pluginval / Save and restore state...
Completed tests in pluginval / Save and restore state
-----------------------------------------------------------------
SUCCESS
```

### `pluginval`에서 자주 실패하는 원인 4가지

1. **가변 버퍼 크기 가정**: `prepareToPlay(sampleRate, samplesPerBlock)`에서 받은 `samplesPerBlock`은 **최대 예상 크기**일 뿐입니다. 실제 `processBlock`에서는 `1`, `13`, `64`, 혹은 `samplesPerBlock`보다 큰 버퍼가 들어올 수도 있으므로 방어 로직이 필요합니다.
2. **비정상 상태(NaN / Inf) 출력**: 필터 발산이나 `0`으로 나누기, 로그 입력 `<= 0` 때문에 오디오 버퍼에 `NaN`이나 `Inf`가 섞이면 `pluginval`이 즉시 실패시킵니다.
3. **에디터 미생성 상태에서 상태 복원 크래시**: 호스트는 GUI를 열지 않은 상태에서도 `setStateInformation()`을 호출합니다. `PluginProcessor`가 `PluginEditor`의 포인터에 직접 의존하면 크래시가 납니다.
4. **백그라운드 스레드에서 `MessageManagerLock` 데드락**: 헤드리스 환경이나 비-메시지 스레드에서 파라미터를 바꿀 때 UI 업데이트를 동기적으로 잠그면 타임아웃이 발생합니다.

---

## 16.4 `auval`과 Steinberg VST3 `validator`

`pluginval` 외에도 각 포맷의 **공식 검증기**를 함께 돌려야 합니다.

### macOS Audio Unit 공식 검증: `auval`

Logic Pro는 플러그인을 처음 열 때 `auval`을 내부적으로 실행합니다. 통과하지 못하면 Logic Pro의 Plug-in Manager에서 비활성화됩니다.

```bash
# 문법: auval -v <타입> <서브타입(PLUGIN_CODE)> <제조사코드(PLUGIN_MANUFACTURER_CODE)>
# 신시사이저(aumu), 이펙트(aufx), MIDI 이펙트(aumi)
auval -v aumu Sfrg Kalb
```

```text
AU Validation Tool
Version: 1.10.0
...
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
         PASS
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
```

### Steinberg VST3 공식 검증: `validator`

Steinberg VST3 SDK에 포함된 `validator`는 VST3 인터페이스 규격 준수 여부(버스 레이아웃, 파라미터 정규화 범위 `0.0~1.0`, 상태 직렬화 등)를 검사합니다. JUCE를 사용하면 `juce_vst3_helper`와 함께 빌드하거나, 별도로 빌드한 `validator` 실행 파일로 검증할 수 있습니다.

```bash
./validator -e build/SynthForge_artefacts/Release/VST3/SynthForge.vst3
```

---

## 16.5 GitHub Actions 기반 CI 자동 빌드 & 검증

커밋할 때마다 Windows와 macOS에서 Release 빌드와 `pluginval`을 자동 실행하면 회귀 버그를 즉시 발견할 수 있습니다.

```yaml
name: Build and Validate Plugin

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build-and-validate:
    strategy:
      fail-fast: false
      matrix:
        os: [ windows-latest, macos-latest ]

    runs-on: ${{ matrix.os }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Configure CMake
        run: cmake -B build -DCMAKE_BUILD_TYPE=Release

      - name: Build VST3 & Standalone
        run: cmake --build build --config Release --parallel

      - name: Download pluginval (macOS)
        if: runner.os == 'macOS'
        run: |
          curl -L -o pluginval.zip https://github.com/Tracktion/pluginval/releases/latest/download/pluginval_macOS.zip
          unzip -o pluginval.zip
          chmod +x pluginval.app/Contents/MacOS/pluginval

      - name: Run pluginval (macOS)
        if: runner.os == 'macOS'
        run: |
          ./pluginval.app/Contents/MacOS/pluginval \
            --strictness-level 10 \
            --validate-in-process \
            --validate "build/SynthForge_artefacts/Release/VST3/SynthForge.vst3"

      - name: Run pluginval (Windows)
        if: runner.os == 'Windows'
        shell: pwsh
        run: |
          Invoke-WebRequest -Uri "https://github.com/Tracktion/pluginval/releases/latest/download/pluginval_Windows.zip" -OutFile pluginval.zip
          Expand-Archive -Path pluginval.zip -DestinationPath . -Force
          .\pluginval.exe --strictness-level 10 --validate-in-process `
            --validate "build\SynthForge_artefacts\Release\VST3\SynthForge.vst3"
```

---

## 16.6 주요 DAW 실전 테스트 체크리스트

자동 검증 도구를 통과해도 실제 DAW의 미묘한 호스트 동작 차이 때문에 버그가 드러날 수 있습니다. 출시 전 아래 항목을 최소 2~3개 DAW(예: Reaper, Ableton Live, Logic Pro)에서 직접 확인하세요.

- [ ] **스캔 및 로드**: 새로 설치한 뒤 DAW 재스캔 시 정상 인식되는가?
- [ ] **오디오/MIDI 라우팅**: 신스라면 MIDI 노트 온/오프, 피치 벤드, 모듈레이션 휠이 반응하는가?
- [ ] **오토메이션**: DAW 트랙의 오토메이션 커브를 빠르게 그릴 때 지퍼 노이즈나 크래시가 없는가?
- [ ] **프로젝트 저장/재열기**: 파라미터와 프리셋을 바꾼 뒤 프로젝트를 저장하고 다시 열었을 때 동일한 소리가 나는가?
- [ ] **오프라인 바운스(Export/Render)**: 실시간보다 훨씬 빠르게 렌더링(offline rendering)해도 딜레이/리버브/LFO가 정상 동작하는가?
- [ ] **창 크기 조절 및 HiDPI**: 100%, 150%, 200%(Retina) 디스플레이에서 UI가 흐려지거나 잘리지 않는가?
- [ ] **멀티 인스턴스**: 동일 플러그인을 10개 이상 트랙에 띄워도 CPU/메모리 누수나 전역 변수 충돌이 없는가?
- [ ] **바이패스 및 리셋**: DAW의 플러그인 바이패스 버튼과 샘플레이트 변경(44.1kHz ↔ 48kHz ↔ 96kHz)이 매끄러운가?

---

## 요약

- JUCE 8의 `juce_add_plugin()`으로 단일 CMake 프로젝트에서 **VST3, AU(macOS), Standalone** 타깃을 통합 빌드할 수 있습니다.
- `PLUGIN_MANUFACTURER_CODE`와 `PLUGIN_CODE`는 출시 전에 4글자 고유 값으로 확정해야 하며, AU 규격상 제조사 코드에 대문자를 포함해야 합니다.
- macOS 배포 시에는 Universal Binary(`arm64;x86_64`), **Hardened Runtime 코드 서명**, **공증(notarization)**이 필수입니다.
- **pluginval** (Strictness Level 10), **`auval`**, Steinberg **`validator`**를 CI 파이프라인에 연동하면 크래시·NaN 출력·상태 복원 오류를 배포 전에 조기 차단할 수 있습니다.
- 자동 검증 이후에는 실제 DAW에서 오프라인 바운스, 멀티 인스턴스, HiDPI 스케일링, 프로젝트 재열기를 수동 점검해야 합니다.

---

## 연습문제

1. 자신의 플러그인 프로젝트 `CMakeLists.txt`에 `FORMATS VST3 AU Standalone`과 macOS Universal Binary(`arm64;x86_64`) 옵션을 추가하고, Release 모드로 빌드하여 각 번들의 디렉터리 구조를 확인해 보세요.
2. `pluginval`을 다운로드하여 자신의 플러그인에 `--strictness-level 5`와 `--strictness-level 10`을 각각 실행하고, 만약 실패 항목이 있다면 원인을 분석해 수정해 보세요.
3. `processBlock()` 내부에 의도적으로 `samplesPerBlock`을 가정한 버그나 `NaN` 출력을 넣어 `pluginval`이 어떤 테스트 단계에서 이를 검출하는지 확인해 보세요.
4. 본인의 GitHub 저장소에 이 장의 CI 워크플로 YAML을 추가하여 푸시 시 자동으로 VST3 빌드 및 검증이 수행되도록 구성해 보세요.

---

[◀ 이전: 15장. 파형/스펙트럼 시각화와 커스텀 UI](ch15-파형_스펙트럼시각화와커스텀UI.md) | [📖 목차](00-목차.md) | [다음: 17장. CPU 성능 최적화와 SIMD, 프로파일링 ▶](ch17-CPU성능최적화와SIMD_프로파일링.md)
