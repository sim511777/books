# 4장. JUCE 애플리케이션 구조와 메시지 스레드

[◀ 이전: 3장. 디지털 오디오 기초: 샘플링과 버퍼](ch03-디지털오디오기초_샘플링과버퍼.md) | [📖 목차](00-목차.md) | [다음: 5장. GUI 컴포넌트와 레이아웃, LookAndFeel ▶](ch05-GUI컴포넌트와레이아웃_LookAndFeel.md)

---

오디오 애플리케이션은 크게 **사용자 입력과 화면 그리기를 담당하는 메시지 스레드(Message Thread)**, **실시간으로 오디오 샘플을 계산하는 오디오 스레드(Audio Thread)**, 그리고 **파일 I/O나 분석 같은 무거운 작업을 처리하는 백그라운드 스레드(Worker Thread)**라는 세 가지 축 위에서 동작합니다. 이 장에서는 JUCE 8 애플리케이션의 진입점부터 생명주기, 이벤트 루프, 메시지 스레드 기반의 비동기 통신 패턴까지 구조적으로 정리합니다.

## 4.1 `JUCEApplication`과 애플리케이션 생명주기

C++ 프로그램의 시작점은 `main()`이지만, JUCE 데스크톱·모바일 애플리케이션에서는 운영체제별 진입점(`WinMain`, `NSApplicationMain` 등) 차이를 추상화한 `juce::JUCEApplication` 클래스를 상속해 구현합니다.

```mermaid
flowchart LR
    A["START_JUCE_APPLICATION 매크로"] --> B["getApplicationName / Version"]
    B --> C["initialise(commandLine)"]
    C --> D["이벤트 루프 (Message Thread)"]
    D --> E["systemRequestedQuit()"]
    E --> F["quit() 호출"]
    F --> G["shutdown()"]
```

핵심 가상 함수의 역할은 다음과 같습니다.

| 메서드 | 호출 시점 | 주요 역할 |
| --- | --- | --- |
| `getApplicationName()` | 실행 직후 | 앱 이름 반환 (OS 메뉴, 설정 경로에 사용) |
| `getApplicationVersion()` | 실행 직후 | 버전 문자열 반환 (예: `"1.0.0"`) |
| `moreThanOneInstanceAllowed()` | 실행 직후 | 다중 인스턴스 실행 허용 여부 |
| `initialise(const juce::String&)` | 이벤트 루프 시작 전 | 메인 창 생성, 설정 파일 로드, 전역 리소스 초기화 |
| `systemRequestedQuit()` | 사용자가 닫기(X) 또는 Cmd+Q 입력 시 | 미저장 작업 확인 후 `quit()` 호출 여부 결정 |
| `shutdown()` | 이벤트 루프 종료 직전 | 메인 창 해제, 스레드 종료, 리소스 정리 |
| `anotherInstanceStarted(...)` | 단일 인스턴스 모드에서 재실행 시 | 기존 창 전면 배치, 전달된 파일 인자 처리 |

`Main.cpp`의 최소 골격은 다음과 같습니다.

```cpp
#include <JuceHeader.h>
#include "MainComponent.h"

class AudioNoteApp final : public juce::JUCEApplication
{
public:
    AudioNoteApp() = default;

    const juce::String getApplicationName() override       { return ProjectInfo::projectName; }
    const juce::String getApplicationVersion() override    { return ProjectInfo::versionString; }
    bool moreThanOneInstanceAllowed() override             { return true; }

    void initialise (const juce::String& commandLine) override
    {
        juce::ignoreUnused (commandLine);
        mainWindow = std::make_unique<MainWindow> (getApplicationName());
    }

    void shutdown() override
    {
        // 이벤트 루프가 끝날 때 반드시 창을 명시적으로 해제
        mainWindow.reset();
    }

    void systemRequestedQuit() override
    {
        quit();
    }

    void anotherInstanceStarted (const juce::String& commandLine) override
    {
        juce::ignoreUnused (commandLine);
        if (mainWindow != nullptr)
            mainWindow->toFront (true);
    }

    class MainWindow final : public juce::DocumentWindow
    {
    public:
        explicit MainWindow (juce::String name)
            : DocumentWindow (std::move (name),
                              juce::Desktop::getInstance().getDefaultLookAndFeel()
                                  .findColour (juce::ResizableWindow::backgroundColourId),
                              DocumentWindow::allButtons)
        {
            setUsingNativeTitleBar (true);
            setContentOwned (new MainComponent(), true);

           #if JUCE_IOS || JUCE_ANDROID
            setFullScreen (true);
           #else
            setResizable (true, true);
            setResizeLimits (640, 420, 2560, 1600);
            centreWithSize (getWidth(), getHeight());
           #endif

            setVisible (true);
        }

        void closeButtonPressed() override
        {
            JUCEApplication::getInstance()->systemRequestedQuit();
        }

    private:
        JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MainWindow)
    };

private:
    std::unique_ptr<MainWindow> mainWindow;
};

START_JUCE_APPLICATION (AudioNoteApp)
```

> [!IMPORTANT]
> `setContentOwned (new MainComponent(), true)`를 호출하면 `DocumentWindow`가 `MainComponent`의 소유권을 가져가며, 두 번째 인자 `true`에 의해 콘텐츠의 크기(예: `setSize(800, 500)`)에 맞춰 창 크기가 자동 조정됩니다. 이후 `mainWindow.reset()` 시 `MainComponent`도 함께 소멸합니다.

> [!NOTE]
> `JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MainWindow)` 매크로는 디버그 빌드에서 앱 종료 시 해제되지 않은 객체가 있으면 어설션을 발생시켜 메모리 누수를 즉시 알려 줍니다.

---

## 4.2 메시지 스레드와 이벤트 루프

JUCE의 모든 GUI 컴포넌트 생성·수정·페인팅(`paint()`), 버튼 클릭 콜백, 마우스/키보드 이벤트, `Timer::timerCallback()`은 **메시지 스레드(Message Thread)**에서 순차적으로 실행됩니다.

```text
[OS 이벤트 큐] ──► [JUCE MessageManager] ──► 컴포넌트 mouseDown / resized / paint
[타이머 큐]    ──► [JUCE MessageManager] ──► Timer::timerCallback()
[callAsync 큐] ──► [JUCE MessageManager] ──► 람다 콜백 실행
[AsyncUpdater] ──► [JUCE MessageManager] ──► handleAsyncUpdate()
```

이 구조 덕분에 GUI 코드 내부에서는 서로 다른 버튼 콜백이 동시에 실행되어 UI 상태가 깨지는 경쟁 상태(Race Condition)를 걱정할 필요가 없습니다. 반대로 **메시지 스레드에서 오래 걸리는 작업을 수행하면 화면이 멈추고(UI Freeze) OS로부터 "응답 없음" 상태**로 간주됩니다.

```cpp
// 나쁜 예: 메시지 스레드에서 3초간 블로킹
void MainComponent::buttonClicked()
{
    std::this_thread::sleep_for (std::chrono::seconds (3)); // UI 완전 정지!
    statusLabel.setText ("완료", juce::dontSendNotification);
}
```

### 현재 스레드가 메시지 스레드인지 확인하기

디버그 빌드에서 함수의 스레드 계약을 문서화하고 검증하는 가장 좋은 방법은 `JUCE_ASSERT_MESSAGE_THREAD`입니다.

```cpp
void MainComponent::updateStatusText (const juce::String& text)
{
    JUCE_ASSERT_MESSAGE_THREAD
    statusLabel.setText (text, juce::dontSendNotification);
}
```

조건부 분기가 필요하다면 `juce::MessageManager::getInstance()->isThisTheMessageThread()`를 호출할 수 있습니다.

---

## 4.3 백그라운드 스레드에서 안전하게 UI 갱신하기

백그라운드 스레드(예: 파일 분석 스레드)에서 `Label::setText()`나 `Component::repaint()`를 직접 호출하면 정의되지 않은 동작(UB)과 크래시가 발생합니다. JUCE는 이를 해결하기 위해 여러 가지 안전한 전환 수단을 제공합니다.

### 1) `juce::MessageManager::callAsync`

가장 간결하고 현대적인 방식입니다. 람다를 메시지 큐에 등록해 다음 이벤트 루프 턴에 실행시킵니다. 단, **람다가 실행되기 전에 컴포넌트가 먼저 소멸할 수 있으므로** `juce::Component::SafePointer`로 수명을 확인해야 합니다.

```cpp
void MainComponent::startAnalysisAsync()
{
    statusLabel.setText ("분석 중...", juce::dontSendNotification);

    juce::Component::SafePointer<MainComponent> safeThis (this);

    std::thread ([safeThis]()
    {
        // 백그라운드 스레드에서 무거운 작업 수행 (예: RMS 계산, FFT 등)
        double peakDb = -6.4;
        std::this_thread::sleep_for (std::chrono::milliseconds (600));

        juce::MessageManager::callAsync ([safeThis, peakDb]()
        {
            if (safeThis == nullptr)
                return;

            safeThis->statusLabel.setText (
                juce::String::formatted ("분석 완료 (Peak: %.1f dB)", peakDb),
                juce::dontSendNotification);
        });
    }).detach();
}
```

> [!WARNING]
> 위 예제에서 `std::thread::detach()`는 설명을 단순화한 것이며, 프로덕션 코드에서는 앱 종료 시 백그라운드 스레드가 끝날 때까지 기다려야 합니다. 다음 절의 `juce::Thread` 또는 `juce::ThreadPool`을 사용하는 것이 안전합니다.

### 2) `juce::MessageManagerLock` (주의해서 사용)

`MessageManagerLock`은 백그라운드 스레드에서 메시지 스레드 락을 잠시 획득해 UI를 직접 건드릴 때 사용합니다. 하지만 **메시지 스레드가 `stopThread()`로 백그라운드 스레드 종료를 기다리는 동안 백그라운드 스레드가 `MessageManagerLock`을 획득하려 하면 즉시 데드락(Deadlock)**이 발생합니다.

```cpp
// 안전한 MessageManagerLock 사용 패턴 (종료 신호 전달 필수)
const juce::MessageManagerLock mmLock (juce::Thread::getCurrentThread());
if (! mmLock.lockWasGained())
    return; // 스레드 종료 요청이 들어왔으므로 즉시 빠져나감

progressBarValue = 0.75;
```

> [!TIP]
> 실시간 오디오 스레드에서는 `callAsync`(내부적으로 메모리 할당과 뮤텍스 사용 가능)도, `MessageManagerLock`도 **절대 호출하면 안 됩니다.** 오디오 스레드와 메시지 스레드의 통신은 7장에서 다루는 락프리(Lock-Free) 기법과 `Timer` 폴링으로 처리합니다.

### 3) `juce::AsyncUpdater`

`triggerAsyncUpdate()`를 여러 번 호출해도 메시지 스레드에서는 `handleAsyncUpdate()`가 **최대 한 번만 병합(Coalescing)**되어 실행됩니다. 상태 변경 이벤트가 폭주할 때 UI 재그리기를 효율적으로 합칠 수 있습니다.

```cpp
class StatusBanner final : public juce::Component,
                           private juce::AsyncUpdater
{
public:
    ~StatusBanner() override
    {
        cancelPendingUpdate(); // 소멸 후 콜백 호출 방지
    }

    void postProgress (int percent)
    {
        latestPercent.store (percent, std::memory_order_relaxed);
        triggerAsyncUpdate();
    }

private:
    void handleAsyncUpdate() override
    {
        const int pct = latestPercent.load (std::memory_order_relaxed);
        displayText = juce::String (pct) + "%";
        repaint();
    }

    std::atomic<int> latestPercent { 0 };
    juce::String displayText { "0%" };
};
```

> [!NOTE]
> `triggerAsyncUpdate()`는 플랫폼에 따라 내부 메시지 큐에 이벤트를 게시할 수 있으므로, 엄격한 실시간 오디오 콜백에서는 `AsyncUpdater` 대신 `std::atomic` 플래그를 갱신하고 메시지 스레드의 `Timer`가 주기적으로 읽어 가는 방식이 더 안전합니다.

---

## 4.4 `Timer`, `MultiTimer`, `HighResolutionTimer`

주기적인 UI 갱신(레벨 미터, 플레이헤드, CPU 점유율 표시 등)에는 `juce::Timer`를 사용합니다.

| 클래스 | 실행 스레드 | 용도 |
| --- | --- | --- |
| `juce::Timer` | 메시지 스레드 | UI 갱신 (보통 30~60Hz, 즉 `startTimerHz(30)`) |
| `juce::MultiTimer` | 메시지 스레드 | ID별로 여러 주기의 타이머를 한 클래스에서 관리 |
| `juce::HighResolutionTimer` | 별도 전용 스레드 | 정밀한 주기의 비-GUI 작업 (UI 직접 접근 금지) |

`Timer` 사용 시에는 **반드시 소멸자에서 `stopTimer()`를 호출**해야 합니다. 기반 클래스인 `Timer`가 소멸될 때도 정리하지만, 파생 클래스 멤버가 이미 파괴된 직후 타이머 콜백이 진입할 여지를 완전히 차단하는 습관이 중요합니다.

---

## 4.5 관찰자 패턴: `ChangeBroadcaster` / `ActionBroadcaster`

JUCE는 느슨한 결합으로 컴포넌트 간 변경 사항을 전파하기 위해 두 가지 관찰자 인터페이스를 제공합니다.

- **`ChangeBroadcaster` / `ChangeListener`**: "무언가 바뀌었음"만 비동기(메시지 스레드)로 알립니다. 여러 번 `sendChangeMessage()`를 호출해도 한 번으로 병합됩니다. (예: `AudioDeviceManager`, `AudioThumbnail`)
- **`ActionBroadcaster` / `ActionListener`**: `juce::String` 메시지와 함께 비동기 알림을 보냅니다. 각 메시지가 순차적으로 전달되므로 간단한 이벤트 로그나 상태 명령 전달에 적합합니다.

```cpp
class PresetManager final : public juce::ChangeBroadcaster
{
public:
    void selectPreset (const juce::String& name)
    {
        currentPreset = name;
        sendChangeMessage(); // 등록된 모든 ChangeListener에게 비동기 통지
    }

    juce::String getCurrentPreset() const { return currentPreset; }

private:
    juce::String currentPreset { "Init" };
};
```

리스너 측에서는 생성자에서 `manager.addChangeListener(this)`를 등록하고, 소멸자에서 **반드시** `manager.removeChangeListener(this)`를 호출합니다.

---

## 4.6 실전 예제: 안전한 워커 스레드 기반 오디오 파일 분석기

`juce::Thread`를 상속해 백그라운드 스레드에서 작업을 수행하고, `juce::Timer`로 진행률을 UI에 반영하는 완전한 `MainComponent` 구조입니다.

```cpp
// MainComponent.h
#pragma once
#include <JuceHeader.h>
#include <atomic>

class MainComponent final : public juce::Component,
                            private juce::Thread,
                            private juce::Timer
{
public:
    MainComponent();
    ~MainComponent() override;

    void paint (juce::Graphics& g) override;
    void resized() override;

private:
    // juce::Thread
    void run() override;

    // juce::Timer (메시지 스레드)
    void timerCallback() override;

    juce::TextButton startButton { "분석 시작" };
    juce::TextButton cancelButton { "취소" };
    juce::Label statusLabel;

    std::atomic<float> progress { 0.0f };
    std::atomic<bool> isRunning { false };
    std::atomic<bool> completed { false };

    JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR (MainComponent)
};
```

```cpp
// MainComponent.cpp
#include "MainComponent.h"

MainComponent::MainComponent()
    : juce::Thread ("AudioAnalysisWorker")
{
    startButton.onClick = [this]
    {
        if (isThreadRunning())
            return;

        progress.store (0.0f, std::memory_order_relaxed);
        completed.store (false, std::memory_order_relaxed);
        isRunning.store (true, std::memory_order_relaxed);

        statusLabel.setText ("분석 중... 0%", juce::dontSendNotification);
        startButton.setEnabled (false);
        cancelButton.setEnabled (true);

        startThread();
        startTimerHz (30);
    };

    cancelButton.onClick = [this]
    {
        signalThreadShouldExit();
    };
    cancelButton.setEnabled (false);

    statusLabel.setJustificationType (juce::Justification::centred);
    statusLabel.setText ("대기 중", juce::dontSendNotification);

    addAndMakeVisible (startButton);
    addAndMakeVisible (cancelButton);
    addAndMakeVisible (statusLabel);

    setSize (520, 220);
}

MainComponent::~MainComponent()
{
    stopTimer();
    // 최대 2초 대기 후 종료 (정상적인 경우 signalThreadShouldExit로 즉시 빠져나감)
    stopThread (2000);
}

void MainComponent::run()
{
    constexpr int totalSteps = 100;
    for (int i = 1; i <= totalSteps; ++i)
    {
        if (threadShouldExit())
        {
            isRunning.store (false, std::memory_order_relaxed);
            return;
        }

        // 실제 파일 디코딩 / FFT / RMS 연산이 들어갈 자리
        juce::Thread::sleep (25);
        progress.store (static_cast<float> (i) / totalSteps, std::memory_order_relaxed);
    }

    completed.store (true, std::memory_order_relaxed);
    isRunning.store (false, std::memory_order_relaxed);
}

void MainComponent::timerCallback()
{
    const float pct = progress.load (std::memory_order_relaxed);

    if (isRunning.load (std::memory_order_relaxed))
    {
        statusLabel.setText (
            juce::String::formatted ("분석 중... %d%%", static_cast<int> (pct * 100.0f)),
            juce::dontSendNotification);
        repaint();
        return;
    }

    stopTimer();
    startButton.setEnabled (true);
    cancelButton.setEnabled (false);

    statusLabel.setText (
        completed.load (std::memory_order_relaxed) ? "분석 완료 (100%)" : "작업이 취소되었습니다",
        juce::dontSendNotification);
    repaint();
}

void MainComponent::paint (juce::Graphics& g)
{
    g.fillAll (juce::Colour (0xff1e1e2e));

    auto barArea = getLocalBounds().reduced (40).removeFromBottom (24);
    g.setColour (juce::Colour (0xff313244));
    g.fillRoundedRectangle (barArea.toFloat(), 6.0f);

    const float pct = progress.load (std::memory_order_relaxed);
    auto fillArea = barArea.toFloat().withWidth (barArea.getWidth() * pct);
    g.setColour (juce::Colour (0xff89b4fa));
    g.fillRoundedRectangle (fillArea, 6.0f);
}

void MainComponent::resized()
{
    auto area = getLocalBounds().reduced (40);
    auto buttons = area.removeFromTop (36);
    startButton.setBounds (buttons.removeFromLeft (140));
    buttons.removeFromLeft (12);
    cancelButton.setBounds (buttons.removeFromLeft (100));

    area.removeFromTop (16);
    statusLabel.setBounds (area.removeFromTop (32));
}
```

이 패턴의 핵심 장점은 다음과 같습니다.

1. 워커 스레드는 `MessageManagerLock`을 전혀 잡지 않으므로 데드락 위험이 없습니다.
2. 소멸자에서 `stopTimer()` 후 `stopThread(2000)`을 호출해 리소스 해제 순서를 명확히 보장합니다.
3. UI 갱신은 메시지 스레드의 30Hz 타이머가 `std::atomic` 값만 읽어 수행하므로 과도한 리페인트가 발생하지 않습니다.

---

## 4.7 자주 발생하는 함정과 베스트 프랙티스

| 함정 | 증상 | 해결 방법 |
| --- | --- | --- |
| `callAsync` 람다에 생(raw) `this` 캡처 | 창을 닫은 직후 크래시 | `Component::SafePointer`로 수명 검사 |
| 소멸자에서 `stopThread()` 누락 | 앱 종료 시 어설션 또는 크래시 | `~Class()`에서 `stopTimer()` → `stopThread()` 순서로 정리 |
| `ChangeListener` 해제 누락 | 브로드캐스터 알림 시 댕글링 포인터 접근 | 소멸자에서 `removeChangeListener(this)` 호출 |
| 메시지 스레드에서 파일 I/O/슬립 실행 | UI 프리징, 오디오 플러그인 호스트 응답 없음 | `Thread` 또는 `ThreadPool`로 작업 위임 |
| `shutdown()`에서 `mainWindow.reset()` 생략 | Leak detector 경고 및 정리 순서 꼬임 | `shutdown()`에서 명시적으로 최상위 창 해제 |

---

## 요약

- `JUCEApplication`은 `initialise()`, 이벤트 루프, `systemRequestedQuit()`, `shutdown()`의 명확한 생명주기를 제공합니다.
- 모든 GUI 조작과 이벤트 콜백은 메시지 스레드에서 직렬화되어 실행되며, 절대로 블로킹 작업을 수행해서는 안 됩니다.
- 백그라운드 스레드에서 UI를 갱신할 때는 `Component::SafePointer`를 동반한 `MessageManager::callAsync`, `AsyncUpdater`, 또는 `std::atomic` + `Timer` 폴링 패턴을 사용합니다.
- 스레드와 타이머, 리스너를 사용하는 모든 컴포넌트는 소멸자에서 등록 해제와 종료 대기를 명시적으로 수행해야 합니다.

## 연습문제

1. 위 `AudioNoteApp`의 `systemRequestedQuit()`을 수정해, 미저장 변경 사항(`hasUnsavedChanges == true`)이 있을 때 `juce::AlertWindow::showOkCancelBox()`로 종료 여부를 확인하도록 구현해 보세요.
2. `MainComponent`의 `juce::Thread` 대신 `juce::ThreadPool`과 `juce::ThreadPoolJob`을 사용해 3개의 분석 작업을 동시에 실행하고, 각 작업의 진행률 평균을 화면에 표시해 보세요.
3. `ChangeBroadcaster`를 상속한 간단한 `ThemeManager` 클래스를 만들고, 두 개의 서로 다른 자식 컴포넌트가 `ChangeListener`로서 테마 변경에 동기화되도록 구현해 보세요.
4. `AsyncUpdater`를 사용해 마우스 드래그 이벤트가 빠르게 발생할 때 `handleAsyncUpdate()` 호출 횟수가 `triggerAsyncUpdate()` 호출 횟수보다 적게 병합되는 것을 `DBG()` 로그로 확인해 보세요.

---

[◀ 이전: 3장. 디지털 오디오 기초: 샘플링과 버퍼](ch03-디지털오디오기초_샘플링과버퍼.md) | [📖 목차](00-목차.md) | [다음: 5장. GUI 컴포넌트와 레이아웃, LookAndFeel ▶](ch05-GUI컴포넌트와레이아웃_LookAndFeel.md)
