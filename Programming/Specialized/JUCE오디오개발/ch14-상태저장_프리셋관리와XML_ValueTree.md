# 14장. 상태 저장, 프리셋 관리와 XML/ValueTree

[◀ 이전: 13장. MIDI 처리와 신시사이저(Synthesiser)](ch13-MIDI처리와신시사이저_Synthesiser.md) | [📖 목차](00-목차.md) | [다음: 15장. 파형·스펙트럼 시각화와 커스텀 UI ▶](ch15-파형_스펙트럼시각화와커스텀UI.md)

사용자가 힘들게 조절한 파라미터와 패치가 DAW 프로젝트를 닫았다 열었을 때 초기화된다면 실무에서 쓸 수 없는 플러그인입니다. 이번 장에서는 JUCE의 핵심 데이터 모델인 `juce::ValueTree`와 XML 직렬화, DAW 세션 저장 훅(`getStateInformation` / `setStateInformation`), 버전 호환성 전략, 그리고 자체 **프리셋 관리자(Preset Manager)** 구현 방법을 다룹니다.

---

## 14.1 `juce::ValueTree`와 XML의 관계

`juce::ValueTree`는 계층적 키-값(Key-Value) 트리 구조로, JUCE에서 플러그인 상태·Undo/Redo·UI 바인딩을 통합 관리하는 표준 데이터 컨테이너입니다. `juce::AudioProcessorValueTreeState`(APVTS)의 내부 저장소 역시 `ValueTree`입니다.

| 특성 | `juce::ValueTree` | `juce::XmlElement` |
| :--- | :--- | :--- |
| 메모리 모델 | 참조 카운트 기반(공유 가능) | 단일 소유(트리 복사 비용 발생) |
| 변경 알림 | `ValueTree::Listener` 내장 | 없음 |
| Undo/Redo | `UndoManager` 자동 지원 | 없음 |
| 파일 저장 | `createXml()` / `fromXml()`로 손쉽게 변환 | 사람이 읽기 좋은 텍스트 직렬화 |
| 스레드 안전성 | **메시지 스레드 전용** | **메시지 스레드 전용** |

```mermaid
flowchart LR
    APVTS["APVTS (ValueTree)"] -->|copyState()| VT["스냅샷 ValueTree"]
    VT -->|createXml()| XML["XmlElement"]
    XML -->|copyXmlToBinary()| Bin["MemoryBlock (DAW 세션)"]
    XML -->|writeTo()| File["로컬 프리셋 파일 (.xml)"]
```

---

## 14.2 `getStateInformation` / `setStateInformation` 표준 패턴

DAW가 프로젝트를 저장할 때 `getStateInformation()`, 불러올 때 `setStateInformation()`을 호출합니다. 호스트마다 이 메서드를 호출하는 타이밍이 다르므로, **방어적 파싱(버전 확인·예외/널 체크)**이 필수입니다.

```cpp
// PluginProcessor.cpp
void MyAudioProcessor::getStateInformation (juce::MemoryBlock& destData)
{
    auto state = apvts.copyState();

    // 스키마 버전과 현재 프리셋 이름 같은 커스텀 메타데이터를 함께 저장
    state.setProperty ("schemaVersion", 2, nullptr);
    state.setProperty ("currentPresetName", presetManager.getCurrentPresetName(), nullptr);

    std::unique_ptr<juce::XmlElement> xml (state.createXml());
    if (xml != nullptr)
        copyXmlToBinary (*xml, destData);
}

void MyAudioProcessor::setStateInformation (const void* data, int sizeInBytes)
{
    if (data == nullptr || sizeInBytes <= 0)
        return;

    std::unique_ptr<juce::XmlElement> xmlState (getXmlFromBinary (data, sizeInBytes));
    if (xmlState == nullptr)
        return;

    if (! xmlState->hasTagName (apvts.state.getType()))
        return;

    auto loadedTree = juce::ValueTree::fromXml (*xmlState);
    if (! loadedTree.isValid())
        return;

    // 이전 버전 프로젝트 파일의 마이그레이션 처리
    migrateStateIfNeeded (loadedTree);

    apvts.replaceState (loadedTree);
}
```

### APVTS 외의 추가 상태 저장하기

샘플러의 로드된 오디오 파일 경로, 스텝 시퀀서 패턴, 사용자 커스텀 이름처럼 **자동화 파라미터가 아닌 상태**도 `apvts.state`의 자식 노드나 속성(Property)으로 함께 직렬화할 수 있습니다.

```cpp
// 예: 커스텀 시퀀서 패턴을 자식 ValueTree로 저장
juce::ValueTree patternTree ("StepPattern");
for (int step = 0; step < 16; ++step)
{
    juce::ValueTree s ("Step");
    s.setProperty ("index", step, nullptr);
    s.setProperty ("active", steps[step].active, nullptr);
    s.setProperty ("velocity", steps[step].velocity, nullptr);
    patternTree.appendChild (s, nullptr);
}
state.removeChild (state.getChildWithName ("StepPattern"), nullptr);
state.appendChild (patternTree, nullptr);
```

> **주의**: `apvts.copyState()`로 가져온 `ValueTree`는 **메시지 스레드**에서 다루어야 하며, 오디오 스레드(`processBlock`)에서 `state.getProperty()`를 직접 읽는 것은 데이터 레이스와 성능 저하를 유발합니다. 오디오 스레드는 항상 `apvts.getRawParameterValue("id")` 같은 `std::atomic<float>*` 포인터를 사용하세요.

---

## 14.3 하위 호환성과 스키마 마이그레이션

플러그인을 v1.0에서 v2.0으로 업데이트할 때 파라미터 ID가 바뀌거나 새 파라미터가 추가되는 일은 매우 흔합니다. 기존 사용자의 DAW 프로젝트가 깨지지 않게 하려면 `schemaVersion` 속성으로 단계적 마이그레이션을 수행하세요.

```cpp
void MyAudioProcessor::migrateStateIfNeeded (juce::ValueTree& tree)
{
    const int version = static_cast<int> (tree.getProperty ("schemaVersion", 1));

    if (version < 2)
    {
        // 예: v1에서 "gain"이 dB가 아닌 선형 게인(0.0~1.0)이었다면 변환
        for (auto child : tree)
        {
            if (child.hasType ("PARAM") && child.getProperty ("id").toString() == "gain")
            {
                const float oldLinear = static_cast<float> (child.getProperty ("value", 1.0f));
                const float newDb = juce::Decibels::gainToDecibels (oldLinear, -60.0f);
                child.setProperty ("value", newDb, nullptr);
            }
        }
        tree.setProperty ("schemaVersion", 2, nullptr);
    }
}
```

### 실무 호환성 원칙

1. **기존 파라미터 ID는 가능한 한 절대 변경하지 마세요.** DAW 오토메이션 레인도 파라미터 ID/인덱스에 묶여 있습니다.
2. **새 파라미터는 합리적인 기본값을 가져야 합니다.** 예전 상태 XML에 새 파라미터가 없어도 `apvts.replaceState()`가 기본값으로 안전하게 유지되도록 설계합니다.
3. **손상된 파일에 대해 절대 크래시하지 마세요.** `getXmlFromBinary()`가 `nullptr`을 반환하거나 태그가 다르면 조용히 무시하고 기본 상태를 유지합니다.

---

## 14.4 사용자 프리셋 관리자(`PresetManager`) 설계

DAW 세션 저장과 별도로, 플러그인 UI 상단에서 사용자가 프리셋을 **저장 / 불러오기 / 삭제 / 이전·다음 탐색**할 수 있는 `PresetManager`를 만들어 보겠습니다.

### 플랫폼별 기본 프리셋 저장 경로

`juce::File::getSpecialLocation(juce::File::commonApplicationDataDirectory)`를 사용하면 OS 관례에 맞는 표준 경로를 안전하게 얻을 수 있습니다.

- **Windows**: `C:\ProgramData\<CompanyName>\<PluginName>\Presets`
- **macOS**: `/Library/Application Support/<CompanyName>/<PluginName>/Presets`
- 사용자 전용 프리셋은 `juce::File::userApplicationDataDirectory`를 활용하면 관리자 권한 문제 없이 쓰기 가능합니다.

### `PresetManager.h` 구현

```cpp
// PresetManager.h
#pragma once
#include <juce_audio_processors/juce_audio_processors.h>

class PresetManager : private juce::ValueTree::Listener
{
public:
    static inline const juce::String kExtension { "xml" };
    static inline const juce::Identifier kPresetProperty { "presetName" };

    explicit PresetManager (juce::AudioProcessorValueTreeState& apvtsRef,
                            const juce::String& companyName,
                            const juce::String& productName)
        : apvts (apvtsRef),
          defaultDirectory (juce::File::getSpecialLocation (
                                juce::File::userApplicationDataDirectory)
                                .getChildFile (companyName)
                                .getChildFile (productName)
                                .getChildFile ("Presets"))
    {
        if (! defaultDirectory.exists())
        {
            const auto result = defaultDirectory.createDirectory();
            if (result.failed())
                DBG ("프리셋 디렉터리 생성 실패: " + result.getErrorMessage());
        }

        apvts.state.addListener (this);
        currentPreset.referTo (apvts.state.getPropertyAsValue (kPresetProperty, nullptr));
    }

    ~PresetManager() override
    {
        apvts.state.removeListener (this);
    }

    bool savePreset (const juce::String& presetName)
    {
        if (presetName.trim().isEmpty())
            return false;

        const auto safeName = juce::File::createLegalFileName (presetName.trim());
        const auto presetFile = defaultDirectory.getChildFile (safeName + "." + kExtension);

        auto state = apvts.copyState();
        state.setProperty (kPresetProperty, safeName, nullptr);

        if (auto xml = state.createXml())
        {
            if (xml->writeTo (presetFile))
            {
                currentPreset.setValue (safeName);
                return true;
            }
        }
        return false;
    }

    bool loadPreset (const juce::String& presetName)
    {
        if (presetName.isEmpty())
            return false;

        const auto presetFile = defaultDirectory.getChildFile (presetName + "." + kExtension);
        if (! presetFile.existsAsFile())
            return false;

        auto xml = juce::XmlDocument::parse (presetFile);
        if (xml == nullptr || ! xml->hasTagName (apvts.state.getType()))
            return false;

        auto tree = juce::ValueTree::fromXml (*xml);
        if (! tree.isValid())
            return false;

        apvts.replaceState (tree);
        currentPreset.setValue (presetName);
        return true;
    }

    bool deletePreset (const juce::String& presetName)
    {
        const auto presetFile = defaultDirectory.getChildFile (presetName + "." + kExtension);
        if (! presetFile.existsAsFile())
            return false;

        const bool deleted = presetFile.deleteFile();
        if (deleted && getCurrentPresetName() == presetName)
            currentPreset.setValue ("");
        return deleted;
    }

    juce::StringArray getAllPresets() const
    {
        juce::StringArray presets;
        const auto files = defaultDirectory.findChildFiles (
            juce::File::findFiles, false, "*." + kExtension);

        for (const auto& file : files)
            presets.add (file.getFileNameWithoutExtension());

        presets.sortNatural();
        return presets;
    }

    int loadNextPreset()
    {
        const auto presets = getAllPresets();
        if (presets.isEmpty())
            return -1;

        const int currentIdx = presets.indexOf (getCurrentPresetName());
        const int nextIdx = (currentIdx + 1) % presets.size();
        loadPreset (presets[nextIdx]);
        return nextIdx;
    }

    int loadPreviousPreset()
    {
        const auto presets = getAllPresets();
        if (presets.isEmpty())
            return -1;

        const int currentIdx = presets.indexOf (getCurrentPresetName());
        const int prevIdx = (currentIdx <= 0) ? (presets.size() - 1) : (currentIdx - 1);
        loadPreset (presets[prevIdx]);
        return prevIdx;
    }

    juce::String getCurrentPresetName() const
    {
        return currentPreset.toString();
    }

    juce::File getDefaultDirectory() const { return defaultDirectory; }

private:
    void valueTreeRedirected (juce::ValueTree& treeWhichHasBeenChanged) override
    {
        currentPreset.referTo (treeWhichHasBeenChanged.getPropertyAsValue (kPresetProperty, nullptr));
    }

    juce::AudioProcessorValueTreeState& apvts;
    juce::File defaultDirectory;
    juce::Value currentPreset;
};
```

> **핵심 포인트**: `apvts.replaceState(tree)`가 호출되면 내부 `ValueTree`의 루트 자체가 교체되므로 `valueTreeRedirected()` 콜백을 오버라이드해 `currentPreset.referTo(...)`를 다시 연결해야 합니다. 이 처리를 빼먹으면 DAW에서 프로젝트를 불러온 뒤 프리셋 이름이 갱신되지 않는 미묘한 버그가 발생합니다.

---

## 14.5 비동기 `FileChooser`로 내보내기/불러오기

JUCE 7/8에서는 모달 루프를 차단하는 구식 `browseForFileToSave()` 대신 **비동기 `launchAsync()`**를 사용해야 합니다. 또한 `FileChooser` 객체는 비동기 콜백이 끝날 때까지 살아 있어야 하므로 멤버 변수 `std::unique_ptr<juce::FileChooser>`로 보관합니다.

```cpp
// PresetPanel.h/.cpp 내부 예시
void PresetPanel::openSaveDialog()
{
    fileChooser = std::make_unique<juce::FileChooser> (
        "프리셋 저장",
        presetManager.getDefaultDirectory(),
        "*." + PresetManager::kExtension);

    constexpr auto flags = juce::FileBrowserComponent::saveMode
                         | juce::FileBrowserComponent::canSelectFiles
                         | juce::FileBrowserComponent::warnAboutOverwriting;

    fileChooser->launchAsync (flags, [this] (const juce::FileChooser& chooser)
    {
        const auto file = chooser.getResult();
        if (file == juce::File{})
            return;

        presetManager.savePreset (file.getFileNameWithoutExtension());
        refreshPresetList();
    });
}
```

---

## 요약

- `juce::ValueTree`는 계층 구조와 리스너를 갖춘 JUCE 표준 데이터 컨테이너이며, `createXml()` / `fromXml()`로 XML과 양방향 변환됩니다.
- `getStateInformation()`과 `setStateInformation()`에서는 `apvts.copyState()` / `replaceState()` 패턴과 `schemaVersion` 기반 마이그레이션을 사용해 하위 호환성을 확보합니다.
- `PresetManager`는 `userApplicationDataDirectory`에 `.xml` 파일을 저장하고, `valueTreeRedirected()`로 루트 교체 시 바인딩을 유지합니다.
- 파일 대화상자는 `std::unique_ptr<juce::FileChooser>`와 `launchAsync()`로 비동기 처리해 DAW UI 블로킹을 피합니다.

## 연습문제

1. `PresetManager`에 "Factory Presets" 폴더(읽기 전용)와 "User Presets" 폴더(읽기/쓰기)를 구분해 목록에 표시하는 기능을 추가해 보세요.
2. 파라미터 값이 변경되었을 때 현재 프리셋 이름 옆에 `*` (Modified 표시)가 붙도록 `AudioProcessorValueTreeState::Listener`를 연동해 보세요.
3. `migrateStateIfNeeded()`를 확장해 v2→v3 업데이트에서 파라미터 ID가 `"cutoff"`에서 `"filterCutoff"`로 바뀐 구버전 XML을 자동 변환하도록 작성해 보세요.
4. `PresetPanel` UI 컴포넌트(이전 `<`, `ComboBox`, 다음 `>`, `Save`, `Delete` 버튼)를 만들어 `PresetManager`에 연결하고 `AudioProcessorEditor` 상단에 배치해 보세요.

[◀ 이전: 13장. MIDI 처리와 신시사이저(Synthesiser)](ch13-MIDI처리와신시사이저_Synthesiser.md) | [📖 목차](00-목차.md) | [다음: 15장. 파형·스펙트럼 시각화와 커스텀 UI ▶](ch15-파형_스펙트럼시각화와커스텀UI.md)
