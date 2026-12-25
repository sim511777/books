# 5장. GUI 컴포넌트와 레이아웃, LookAndFeel

[◀ 이전: 4장. JUCE 애플리케이션 구조와 메시지 스레드](ch04-JUCE애플리케이션구조와메시지스레드.md) | [📖 목차](00-목차.md) | [다음: 6장. 오디오 장치 관리와 AudioAppComponent ▶](ch06-오디오장치관리와AudioAppComponent.md)

---

오디오 소프트웨어는 직관적인 노브(Knob), 페이더(Fader), 미터, 버튼이 어우러진 커스텀 인터페이스로 사용자 경험이 결정됩니다. 이 장에서는 JUCE 8의 핵심 UI 클래스인 `Component` 트리 구조와 `paint()` 렌더링 파이프라인, `FlexBox`/`Grid`를 활용한 반응형 레이아웃, 그리고 `LookAndFeel_V4` 커스터마이징 기법을 살펴봅니다.

## 5.1 `Component` 트리 구조와 좌표계

JUCE의 모든 화면 요소는 `juce::Component`를 상속하며, 부모-자식 트리 구조를 이룹니다.

- **`addAndMakeVisible(child)`**: 자식 컴포넌트를 트리에 추가하고 즉시 표시 상태로 만듭니다.
- **`getLocalBounds()`**: 자기 자신의 왼쪽 위를 `(0, 0)`으로 하는 사각형 영역(`juce::Rectangle<int>`)을 반환합니다.
- **`getBounds()`**: 부모 좌표계 기준의 위치와 크기를 반환합니다.
- **`resized()`**: 컴포넌트의 크기가 바뀔 때 호출되며, 자식 컴포넌트들의 배치(`setBounds`)를 담당합니다.
- **`paint(juce::Graphics&)`**: 자기 자신의 배경과 벡터 그래픽을 그립니다.
- **`paintOverChildren(juce::Graphics&)`**: 모든 자식이 그려진 뒤 그 위에 오버레이(예: 포커스 테두리,툴팁 배지)를 그립니다.

```mermaid
flowchart TD
    Root["MainComponent (800 x 500)"] --> Header["HeaderComponent"]
    Root --> Controls["ControlPanel"]
    Root --> Meter["LevelMeterComponent"]
    Controls --> GainKnob["Slider (Rotary)"]
    Controls --> MixKnob["Slider (Rotary)"]
    Controls --> BypassBtn["TextButton"]
```

> [!IMPORTANT]
> `resized()`에서는 `setBounds()`로 자식 위치만 지정하고, `paint()`에서는 그리기 작업만 수행하세요. `paint()` 내부에서 `setBounds()`나 `setText()` 같은 상태 변경 메서드를 호출하면 무한 리페인트 루프가 발생할 수 있습니다.

---

## 5.2 기본 컨트롤: `Slider`, `Button`, `Label`, `ComboBox`

오디오 플러그인에서 가장 많이 사용하는 내장 컴포넌트 설정 예시입니다.

```cpp
// 회전형 노브(Rotary Slider) 설정
gainSlider.setSliderStyle (juce::Slider::RotaryHorizontalVerticalDrag);
gainSlider.setTextBoxStyle (juce::Slider::TextBoxBelow, false, 72, 20);
gainSlider.setRange (-60.0, 12.0, 0.1);
gainSlider.setValue (0.0, juce::dontSendNotification);
gainSlider.setTextValueSuffix (" dB");
gainSlider.setDoubleClickReturnValue (true, 0.0); // 더블 클릭 시 0 dB 초기화
gainSlider.onValueChange = [this]
{
    currentGainDb = gainSlider.getValue();
};
addAndMakeVisible (gainSlider);

// 토글 버튼 설정
bypassButton.setClickingTogglesState (true);
bypassButton.onClick = [this]
{
    isBypassed = bypassButton.getToggleState();
};
addAndMakeVisible (bypassButton);

// 콤보박스 (필터 모드 선택)
modeBox.addItem ("Low-Pass", 1);
modeBox.addItem ("High-Pass", 2);
modeBox.addItem ("Band-Pass", 3);
modeBox.setSelectedId (1, juce::dontSendNotification);
modeBox.onChange = [this]
{
    selectedMode = modeBox.getSelectedId();
};
addAndMakeVisible (modeBox);
```

> [!TIP]
> JUCE의 `ComboBox` 아이템 ID는 반드시 **1 이상**이어야 합니다. `0`은 "아무것도 선택되지 않음"을 의미하는 예약 값입니다.

---

## 5.3 반응형 레이아웃: `Rectangle` 분할, `FlexBox`, `Grid`

JUCE에서 자식 컴포넌트를 배치하는 방법은 크게 세 가지입니다.

| 방식 | 장점 | 적합한 상황 |
| --- | --- | --- |
| `Rectangle::removeFromTop/Left/...` | 매우 빠르고 코드가 직관적 | 단순한 상하/좌우 분할, 고정 패딩 |
| `juce::FlexBox` | CSS Flexbox와 유사한 유연한 비율/정렬 | 가로·세로 툴바, 버튼 그룹, 노브 행 |
| `juce::Grid` | CSS Grid와 유사한 2차원 행·열 배치 | 이퀄라이저·채널 스트립·신스 패널 |

### 1) `Rectangle` 분할 기법

`removeFromTop()` 등의 메서드는 원본 `Rectangle`에서 잘라낸 영역을 반환하고 원본을 줄여 줍니다.

```cpp
void ChannelStrip::resized()
{
    auto area = getLocalBounds().reduced (12); // 바깥 여백 12px

    titleLabel.setBounds (area.removeFromTop (28));
    area.removeFromTop (8); // 간격

    bypassButton.setBounds (area.removeFromBottom (32));
    area.removeFromBottom (10);

    // 남은 중앙 영역을 좌우 2등분
    auto knobWidth = area.getWidth() / 2;
    panSlider.setBounds (area.removeFromLeft (knobWidth));
    gainSlider.setBounds (area);
}
```

### 2) `juce::FlexBox` 예제

```cpp
void ToolbarComponent::resized()
{
    juce::FlexBox fb;
    fb.flexDirection  = juce::FlexBox::Direction::row;
    fb.justifyContent = juce::FlexBox::JustifyContent::spaceBetween;
    fb.alignItems     = juce::FlexBox::AlignItems::center;

    const float itemMargin = 6.0f;
    fb.items.add (juce::FlexItem (presetBox).withFlex (2.0f).withHeight (30.0f).withMargin (itemMargin));
    fb.items.add (juce::FlexItem (saveButton).withFlex (0.7f).withHeight (30.0f).withMargin (itemMargin));
    fb.items.add (juce::FlexItem (bypassButton).withFlex (0.7f).withHeight (30.0f).withMargin (itemMargin));

    fb.performLayout (getLocalBounds().reduced (8).toFloat());
}
```

### 3) `juce::Grid` 예제

```cpp
void SynthPanel::resized()
{
    using Track = juce::Grid::TrackInfo;
    using Fr    = juce::Grid::Fr;

    juce::Grid grid;
    grid.setGap (juce::Grid::Px (10));
    grid.templateRows    = { Track (Fr (1)), Track (Fr (1)) };
    grid.templateColumns = { Track (Fr (1)), Track (Fr (1)), Track (Fr (1)) };

    grid.items = {
        juce::GridItem (attackKnob),
        juce::GridItem (decayKnob),
        juce::GridItem (sustainKnob),
        juce::GridItem (releaseKnob),
        juce::GridItem (cutoffKnob),
        juce::GridItem (resonanceKnob)
    };

    grid.performLayout (getLocalBounds().reduced (16));
}
```

---

## 5.4 `Graphics` 벡터 렌더링과 JUCE 8 성능 팁

`juce::Graphics`는 해상도 독립적인 2D 벡터 API를 제공합니다. 고해상도(Retina / HiDPI) 디스플레이에서도 선명한 UI를 그릴 수 있습니다.

```cpp
void CustomBadge::paint (juce::Graphics& g)
{
    auto bounds = getLocalBounds().toFloat().reduced (1.5f);

    // 그라데이션 배경
    juce::ColourGradient grad (
        juce::Colour (0xff2b2d42), bounds.getTopLeft(),
        juce::Colour (0xff1a1b26), bounds.getBottomRight(),
        false);
    g.setGradientFill (grad);
    g.fillRoundedRectangle (bounds, 10.0f);

    // 테두리
    g.setColour (juce::Colour (0xff7aa2f7).withAlpha (0.6f));
    g.drawRoundedRectangle (bounds, 10.0f, 1.5f);

    // 텍스트
    g.setColour (juce::Colours::white);
    g.setFont (juce::FontOptions (15.0f, juce::Font::bold));
    g.drawText ("DSP ACTIVE", bounds, juce::Justification::centred);
}
```

> [!NOTE]
> JUCE 8에서는 기존 `juce::Font (15.0f, juce::Font::bold)` 생성자가 deprecated 되었으며, `juce::FontOptions`를 전달하는 `juce::Font (juce::FontOptions (15.0f, juce::Font::bold))` 또는 `g.setFont (juce::FontOptions (...))` 사용을 권장합니다. 또한 JUCE 8은 Direct2D(Windows) 등 현대적인 백엔드를 지원하므로 불필요한 소프트웨어 비트맵 캐싱보다 직접 벡터 렌더링을 먼저 프로파일링하는 것이 좋습니다.

### `paint()` 최적화 원칙

1. `repaint(rect)`로 변경된 부분 영역만 무효화합니다.
2. 정적 배경이 매우 복잡하면 `Component::setBufferedToImage(true)` 또는 `juce::Image` 오프스크린 버퍼를 고려합니다.
3. `paint()` 내부에서 파일 로드, 폰트 검색, 무거운 `juce::Path` 재계산 대신 `resized()`에서 미리 경로(`Path`)를 계산해 멤버 변수에 저장합니다.

---

## 5.5 `LookAndFeel_V4` 커스터마이징

JUCE의 모든 내장 위젯은 실제 그리기 로직을 `juce::LookAndFeel` 객체에 위임합니다. `LookAndFeel_V4`를 상속하고 필요한 메서드만 오버라이드하면, 모든 슬라이더·버튼·콤보박스의 디자인을 일관된 브랜드 스타일로 통일할 수 있습니다.

### 모던 다크 테마 노브(`drawRotarySlider`) 구현 예제

```cpp
// ModernLookAndFeel.h
#pragma once
#include <JuceHeader.h>

class ModernLookAndFeel final : public juce::LookAndFeel_V4
{
public:
    ModernLookAndFeel()
    {
        setColour (juce::ResizableWindow::backgroundColourId, juce::Colour (0xff181825));
        setColour (juce::Label::textColourId, juce::Colour (0xffcdd6f4));
        setColour (juce::Slider::textBoxTextColourId, juce::Colour (0xffcdd6f4));
        setColour (juce::Slider::textBoxOutlineColourId, juce::Colours::transparentBlack);
        setColour (juce::TextButton::buttonColourId, juce::Colour (0xff313244));
        setColour (juce::TextButton::buttonOnColourId, juce::Colour (0xff89b4fa));
        setColour (juce::TextButton::textColourOnId, juce::Colour (0xff11111b));
    }

    void drawRotarySlider (juce::Graphics& g,
                           int x, int y, int width, int height,
                           float sliderPosProportional,
                           float rotaryStartAngle,
                           float rotaryEndAngle,
                           juce::Slider& slider) override
    {
        const auto bounds = juce::Rectangle<int> (x, y, width, height).toFloat().reduced (6.0f);
        const auto radius = juce::jmin (bounds.getWidth(), bounds.getHeight()) * 0.5f;
        const auto centre = bounds.getCentre();
        const auto arcRadius = radius - 3.0f;
        const auto lineWidth = 4.0f;
        const auto angle = rotaryStartAngle
                         + sliderPosProportional * (rotaryEndAngle - rotaryStartAngle);

        // 1) 배경 호(Track)
        juce::Path bgArc;
        bgArc.addCentredArc (centre.x, centre.y, arcRadius, arcRadius,
                             0.0f, rotaryStartAngle, rotaryEndAngle, true);
        g.setColour (juce::Colour (0xff313244));
        g.strokePath (bgArc, juce::PathStrokeType (lineWidth,
                                                   juce::PathStrokeType::curved,
                                                   juce::PathStrokeType::rounded));

        // 2) 현재 값 호(Active Arc)
        if (slider.isEnabled())
        {
            juce::Path valArc;
            valArc.addCentredArc (centre.x, centre.y, arcRadius, arcRadius,
                                  0.0f, rotaryStartAngle, angle, true);
            g.setColour (juce::Colour (0xff89b4fa));
            g.strokePath (valArc, juce::PathStrokeType (lineWidth,
                                                        juce::PathStrokeType::curved,
                                                        juce::PathStrokeType::rounded));
        }

        // 3) 중앙 다이얼 몸체
        const auto dialRadius = radius * 0.72f;
        g.setColour (juce::Colour (0xff1e1e2e));
        g.fillEllipse (centre.x - dialRadius, centre.y - dialRadius,
                       dialRadius * 2.0f, dialRadius * 2.0f);

        // 4) 포인터 인디케이터
        juce::Path pointer;
        const float pointerLength = dialRadius * 0.65f;
        const float pointerWidth  = 2.5f;
        pointer.addRoundedRectangle (-pointerWidth * 0.5f, -dialRadius + 4.0f,
                                     pointerWidth, pointerLength * 0.55f, 1.2f);
        pointer.applyTransform (juce::AffineTransform::rotation (angle)
                                .translated (centre.x, centre.y));
        g.setColour (juce::Colour (0xffcdd6f4));
        g.fillPath (pointer);
    }
};
```

### `LookAndFeel` 적용과 안전한 해제

`setLookAndFeel(&customLaf)`로 적용한 객체는 **반드시 해당 컴포넌트가 소멸하기 전에** `setLookAndFeel(nullptr)`로 해제해야 합니다. 그렇지 않으면 디버그 빌드에서 어설션이 발생합니다.

```cpp
class EffectEditor final : public juce::Component
{
public:
    EffectEditor()
    {
        setLookAndFeel (&modernLaf);
        addAndMakeVisible (gainSlider);
        // ...
    }

    ~EffectEditor() override
    {
        setLookAndFeel (nullptr); // 필수: 멤버 변수 modernLaf 파괴 전에 해제
    }

private:
    ModernLookAndFeel modernLaf;
    juce::Slider gainSlider;
};
```

> [!WARNING]
> 플러그인(VST3/AU)에서는 `LookAndFeel::setDefaultLookAndFeel()` 같은 전역 설정을 **피해야 합니다.** 같은 프로세스에 로드된 다른 JUCE 기반 플러그인의 UI까지 덮어쓸 위험이 있기 때문입니다. 대신 에디터 최상위 컴포넌트에 `setLookAndFeel(&modernLaf)`로 지역 적용하세요.

---

## 5.6 마우스·키보드 상호작용과 커스텀 컴포넌트

`Component`는 `mouseDown`, `mouseDrag`, `mouseUp`, `mouseWheelMove`, `keyPressed` 가상 함수를 제공합니다. 간단한 커스텀 패드나 XY 컨트롤러를 만들 때는 다음과 같이 구현합니다.

```cpp
class XYPad final : public juce::Component
{
public:
    std::function<void (float, float)> onValueChange;

    void mouseDown (const juce::MouseEvent& e) override { updateFromMouse (e); }
    void mouseDrag (const juce::MouseEvent& e) override { updateFromMouse (e); }

    void paint (juce::Graphics& g) override
    {
        auto b = getLocalBounds().toFloat().reduced (2.0f);
        g.setColour (juce::Colour (0xff1e1e2e));
        g.fillRoundedRectangle (b, 8.0f);

        const float px = b.getX() + xNorm * b.getWidth();
        const float py = b.getY() + (1.0f - yNorm) * b.getHeight();
        g.setColour (juce::Colour (0xfff38ba8));
        g.fillEllipse (px - 7.0f, py - 7.0f, 14.0f, 14.0f);
    }

private:
    void updateFromMouse (const juce::MouseEvent& e)
    {
        xNorm = juce::jlimit (0.0f, 1.0f, static_cast<float> (e.x) / juce::jmax (1, getWidth()));
        yNorm = juce::jlimit (0.0f, 1.0f, 1.0f - static_cast<float> (e.y) / juce::jmax (1, getHeight()));
        if (onValueChange)
            onValueChange (xNorm, yNorm);
        repaint();
    }

    float xNorm = 0.5f;
    float yNorm = 0.5f;
};
```

---

## 요약

- `Component`는 부모-자식 트리 구조로 동작하며, 배치는 `resized()`, 그리기는 `paint()`에 명확히 분리합니다.
- 단순 배치는 `Rectangle::removeFrom*`, 반응형 행/열 배치는 `FlexBox`, 2차원 패널은 `Grid`를 선택합니다.
- JUCE 8에서는 `juce::FontOptions`를 사용해 폰트를 생성하고, `paint()` 내부의 무거운 연산은 `resized()`나 멤버 캐시로 옮깁니다.
- `LookAndFeel_V4`를 상속하면 전체 위젯 스타일을 일관되게 커스터마이징할 수 있으며, 플러그인에서는 전역 `setDefaultLookAndFeel` 대신 최상위 컴포넌트 단위 적용 후 소멸자에서 `setLookAndFeel(nullptr)`로 해제합니다.

## 연습문제

1. `ModernLookAndFeel`에 `drawButtonBackground()`와 `drawLinearSlider()`를 오버라이드해 토글 버튼과 세로 페이더가 다크 테마와 어울리도록 커스터마이징해 보세요.
2. `juce::Grid`를 사용해 2×4(총 8개) 노브 매트릭스를 만들고, 창 크기를 줄이거나 늘려도 균등하게 리사이징되는지 확인해 보세요.
3. 위 `XYPad`에 더블 클릭 시 중앙 `(0.5, 0.5)`으로 초기화되고, Shift 키를 누른 채 드래그하면 미세 조정(감도 1/4)되도록 개선해 보세요.
4. `resized()`에서 `setBounds()`만 수행하도록 리팩터링하고, `paint()` 내부에서 현재 `XYPad`의 좌표를 소수점 2자리 텍스트로 오버레이해 보세요.

---

[◀ 이전: 4장. JUCE 애플리케이션 구조와 메시지 스레드](ch04-JUCE애플리케이션구조와메시지스레드.md) | [📖 목차](00-목차.md) | [다음: 6장. 오디오 장치 관리와 AudioAppComponent ▶](ch06-오디오장치관리와AudioAppComponent.md)
