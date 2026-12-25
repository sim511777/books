# 부록. JUCE 모듈 레퍼런스, 오디오 수학 공식 & 실시간 안전성 체크리스트

[◀ 이전: 18장. 실전 신스 및 이펙트 VST3 플러그인 프로젝트](ch18-실전신스및이펙트VST3플러그인프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 JUCE 8 기반 오디오 애플리케이션 및 플러그인을 개발할 때 책상 옆에 두고 바로 찾아볼 수 있는 **JUCE 핵심 모듈 요약**, **오디오 수학 공식 치트시트**, **실시간 오디오 스레드 안전성 체크리스트**, **트러블슈팅 가이드**, **추천 리소스**를 정리했습니다.

---

## A.1 JUCE 주요 모듈 요약 표 (JUCE 8 기준)

CMake의 `target_link_libraries()`에서 `juce::모듈명` 형태로 링크합니다.

| 모듈명 | 주요 역할 및 핵심 클래스 | 대표 활용처 |
| --- | --- | --- |
| `juce_core` | 문자열(`String`), 파일(`File`), 시간(`Time`), JSON, 스레드, `AbstractFifo`, 메모리 관리 | 모든 JUCE 프로젝트의 기반 |
| `juce_events` | `MessageManager`, `Timer`, `AsyncUpdater`, `ChangeBroadcaster` | 메시지 스레드 이벤트 루프 |
| `juce_data_structures` | `ValueTree`, `UndoManager`, `PropertySet`, `ApplicationProperties` | 상태/프리셋 데이터 모델, 실행 취소 |
| `juce_graphics` | `Graphics`, `Colour`, `Font`, `Path`, `Image`, `AffineTransform` | 2D 벡터 렌더링, 커스텀 UI 드로잉 |
| `juce_gui_basics` | `Component`, `Slider`, `Button`, `ComboBox`, `LookAndFeel`, `FlexBox`, `Grid` | 데스크톱/플러그인 GUI 위젯 |
| `juce_gui_extra` | `CodeEditorComponent`, `WebBrowserComponent`, `FileBrowserComponent` | 확장 UI 및 임베디드 웹 뷰 |
| `juce_audio_basics` | `AudioBuffer`, `MidiBuffer`, `MidiMessage`, `Synthesiser`, `ADSR`, `SmoothedValue`, `FloatVectorOperations` | 오디오/MIDI 기본 데이터와 DSP 유틸리티 |
| `juce_audio_devices` | `AudioDeviceManager`, `AudioIODevice`, `MidiInput`, `MidiOutput` | Standalone 앱의 오디오/MIDI 장치 제어 |
| `juce_audio_formats` | `AudioFormatManager`, `AudioFormatReader`, WAV/AIFF/FLAC/MP3 입출력 | 오디오 파일 로드/저장, 샘플러 |
| `juce_audio_processors` | `AudioProcessor`, `AudioProcessorEditor`, `AudioProcessorValueTreeState`(APVTS), VST3/AU/LV2 래퍼 | 오디오 플러그인 핵심 아키텍처 |
| `juce_audio_utils` | `AudioAppComponent`, `AudioDeviceSelectorComponent`, `MidiKeyboardComponent`, `AudioThumbnail` | 빠른 오디오 앱/플러그인 UI 컴포넌트 |
| `juce_dsp` | `ProcessorChain`, `Oscillator`, `StateVariableTPTFilter`, `IIR`, `DelayLine`, `Reverb`, `Compressor`, `FFT`, `SIMDRegister`, `Oversampling` | 고성능 모던 C++ DSP 빌딩 블록 |
| `juce_opengl` | `OpenGLContext`, `OpenGLShaderProgram` | GPU 가속 스펙트럼/파형 시각화 |
| `juce_cryptography` | `MD5`, `SHA256`, `RSAKey` | 체크섬 및 라이선스 검증 |

> **팁**: `juce_audio_utils`는 `juce_audio_processors`, `juce_audio_formats`, `juce_audio_devices`, `juce_gui_basics` 등을 전이적(transitive)으로 의존하므로, 플러그인 프로젝트에서는 `juce::juce_audio_utils`와 `juce::juce_dsp` 두 개만 명시적으로 링크해도 대부분의 핵심 기능을 사용할 수 있습니다.

---

## A.2 오디오 수학 공식 치트시트

### 1. 데시벨(dB) ↔ 선형 게인(Linear Gain)

$$G_{\text{linear}} = 10^{\frac{L_{\text{dB}}}{20}}, \qquad L_{\text{dB}} = 20 \log_{10}\left(G_{\text{linear}}\right)$$

| 데시벨 (dB) | 선형 진폭 비율 | 의미 |
| --- | --- | --- |
| `+6.0 dB` | ≈ `2.00` | 진폭 2배 (전력 4배) |
| `0.0 dB` | `1.00` | 유니티 게인 (변화 없음) |
| `-3.0 dB` | ≈ `0.707` ($1/\sqrt{2}$) | 전력 절반 (Equal-power 패닝 중앙값) |
| `-6.0 dB` | ≈ `0.50` | 진폭 절반 |
| `-12.0 dB` | ≈ `0.25` | 진폭 1/4 |
| `-inf dB` | `0.00` | 완전 무음 |

```cpp
float gain = juce::Decibels::decibelsToGain (-6.0f);            // ~0.501f
float db   = juce::Decibels::gainToDecibels (0.5f, -100.0f);    // ~-6.02f
```

### 2. MIDI 노트 번호 ↔ 주파수(Hz)

12평균율(A4 = MIDI 69 = 440 Hz) 기준:

$$f = 440 \times 2^{\frac{n - 69}{12}}, \qquad n = 69 + 12 \log_2\left(\frac{f}{440}\right)$$

| 음이름 | MIDI 번호 | 주파수 (Hz) |
| --- | --- | --- |
| C2 | 36 | 65.41 Hz |
| C3 | 48 | 130.81 Hz |
| C4 (중앙 도) | 60 | 261.63 Hz |
| A4 (기준음) | 69 | 440.00 Hz |
| C5 | 72 | 523.25 Hz |

```cpp
double hz = juce::MidiMessage::getMidiNoteInHertz (69); // 440.0
```

### 3. 반음(Semitones) / 센트(Cents) ↔ 피치 비율

$$\text{ratio} = 2^{\frac{\text{semitones}}{12}} = 2^{\frac{\text{cents}}{1200}}$$

### 4. 샘플레이트, 시간(ms), 샘플 수, 나이퀴스트 주파수

$$\text{samples} = \frac{\text{ms}}{1000} \times f_s, \qquad \text{ms} = \frac{\text{samples}}{f_s} \times 1000, \qquad f_{\text{Nyquist}} = \frac{f_s}{2}$$

### 5. BPM ↔ 음표 길이(ms) (딜레이/LFO 싱크)

$$\text{Quarter Note (ms)} = \frac{60000}{\text{BPM}}$$

| 음표 | 120 BPM 기준 ms | 공식 |
| --- | --- | --- |
| 1/4 음표 (Quarter) | `500 ms` | `60000 / BPM` |
| 1/8 음표 (Eighth) | `250 ms` | `30000 / BPM` |
| 점 1/8 음표 (Dotted 8th) | `375 ms` | `(60000 / BPM) * 0.75` |
| 1/8 셋잇단음 (8th Triplet) | `166.7 ms` | `(60000 / BPM) / 3` |
| 1/16 음표 (Sixteenth) | `125 ms` | `15000 / BPM` |

### 6. Equal-Power 스테레오 패닝 ($p \in [0, 1]$)

$$G_L = \cos\left(p \cdot \frac{\pi}{2}\right), \qquad G_R = \sin\left(p \cdot \frac{\pi}{2}\right)$$

중앙($p = 0.5$)에서 $G_L = G_R \approx 0.707$이므로 $G_L^2 + G_R^2 = 1$이 유지되어 음량 저하가 발생하지 않습니다.

### 7. RMS(실효값)

$$x_{\text{RMS}} = \sqrt{\frac{1}{N}\sum_{n=0}^{N-1} x[n]^2}$$

---

## A.3 실시간 오디오 스레드 안전성 체크리스트

`processBlock()`(및 거기서 호출되는 모든 함수)에서는 아래 규칙을 반드시 지켜야 합니다.

### 절대 금지 (Never Do in `processBlock`)
- [ ] **동적 메모리 할당/해제**: `new`, `delete`, `malloc`, `free`, `std::vector::push_back`, `std::string` 재할당, `juce::String` 결합, `std::function` 큰 캡처
- [ ] **블로킹 락(Lock)**: `std::mutex::lock()`, `juce::CriticalSection`, `MessageManagerLock`, 조건 변수 대기
- [ ] **파일/네트워크/콘솔 I/O**: `std::cout`, `DBG()` (대량 호출), `File::loadFileAsString()`, 로깅 파일 쓰기
- [ ] **UI 직접 조작**: `repaint()`, `Component::setBounds()`, `Label::setText()`
- [ ] **OS 시스템 콜 / sleep**: `std::this_thread::sleep_for()`

### 권장 패턴 (Best Practices)
- [x] **사전 할당(Pre-allocation)**: 모든 버퍼, 딜레이 라인, 보이스 임시 버퍼는 `prepareToPlay()`에서 확보
- [x] **원자적 변수(`std::atomic`)**: 단순 파라미터(float/bool/int) 전달은 `memory_order_relaxed`로 읽기
- [x] **Lock-free FIFO**: 파형·스펙트럼·미디 로그 등 대량 데이터 전달은 `juce::AbstractFifo` 기반 SPSC 큐 사용
- [x] **데노멀 차단**: `processBlock()` 최상단에 `juce::ScopedNoDenormals noDenormals;` 선언
- [x] **파라미터 스무딩**: 급격한 게인·컷오프·딜레이 시간 변경에는 `juce::SmoothedValue` 적용
- [x] **가변 버퍼 크기 방어**: `buffer.getNumSamples()`가 `prepareToPlay()`의 예상치보다 크거나 작아도 안전하게 처리
- [x] **비정상 값 차단**: 필터/피드백 출력에서 `NaN`/`Inf`가 발생하지 않도록 클램핑 및 리셋 방어

---

## A.4 빠른 트러블슈팅 가이드

| 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| **DAW에서 플러그인이 보이지 않음** | 잘못된 설치 경로, macOS 서명 누락, AU 캐시 오래됨 | 설치 경로 확인, macOS는 `codesign` 적용, `killall -9 AudioComponentRegistrar` |
| **무음 구간에서 CPU 급상승** | 데노멀(Subnormal) 부동소수점 연산 | `processBlock()` 맨 위에 `juce::ScopedNoDenormals` 추가 |
| **노브 조작 시 지직거리는 소리(Zipper Noise)** | 파라미터 계단식 점프 | `juce::SmoothedValue`로 10~30ms 선형/곱셈 보간 적용 |
| **오프라인 바운스 시 노트가 잘리거나 노이즈** | `getTailLengthSeconds()` 누락 또는 버퍼 크기 가정 오류 | 정확한 tail 시간 반환, 가변 블록 크기 방어 |
| **`pluginval` 상태 복원 테스트 실패** | GUI 미생성 상태에서 에디터 포인터 역참조 | `APVTS` / `ValueTree` 중심으로 프로세서 단독 상태 복원 보장 |
| **빌드 속도가 너무 느림** | 매번 전체 클린 빌드 또는 병렬 옵션 누락 | `cmake --build build --parallel` 및 `ccache` / Ninja 사용 |

---

## A.5 추천 학습 리소스

- **JUCE 공식 문서 & API 레퍼런스**: [https://docs.juce.com](https://docs.juce.com)
- **JUCE 공식 GitHub 및 예제 모음**: [https://github.com/juce-framework/JUCE](https://github.com/juce-framework/JUCE)
- **pluginval (오픈소스 플러그인 검증기)**: [https://github.com/Tracktion/pluginval](https://github.com/Tracktion/pluginval)
- **The Audio Programmer (커뮤니티 & 튜토리얼)**: [https://www.theaudioprogrammer.com](https://www.theaudioprogrammer.com)
- **Designing Audio Effect Plugins in C++ (Will C. Pirkle)**: 클래식 DSP 이펙트 설계 이론서
- **DAFX: Digital Audio Effects (Udo Zölzer)**: 디지털 오디오 이펙트 수학/알고리즘 바이블
- **Tracy Profiler**: [https://github.com/wolfpld/tracy](https://github.com/wolfpld/tracy) (실시간 C++ 프로파일링)

---

[◀ 이전: 18장. 실전 신스 및 이펙트 VST3 플러그인 프로젝트](ch18-실전신스및이펙트VST3플러그인프로젝트.md) | [📖 목차](00-목차.md)
