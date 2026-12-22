# 7장. Qt Quick Controls 2 핵심 위젯

📖 [◀ 이전: 6장. 재사용 QML 컴포넌트와 모듈](ch06-재사용QML컴포넌트와모듈.md) | [목차](00-목차.md) | [다음: 8장. 내비게이션과 스타일·테마 ▶](ch08-내비게이션과스타일테마.md)

---

`Rectangle`과 `Text`, 입력 핸들러만으로 버튼, 체크박스, 드롭다운, 슬라이더, 다이얼로그를 처음부터 직접 구현할 수도 있지만, 포커스 처리, 키보드 내비게이션, 접근성(Accessibility), 터치 피드백, 플랫폼 스타일링까지 모두 챙기기에는 많은 비용이 듭니다.

**Qt Quick Controls 2**(`import QtQuick.Controls`)는 가볍고 빠른 C++ 기반 기본 구현 위에 QML 템플릿과 스타일을 얹어 제공하는 공식 UI 컨트롤 라이브러리입니다. Qt 6에서는 버전 번호 없이 `import QtQuick.Controls`로 불러옵니다. 이 장에서는 실무 앱의 대부분을 구성하는 핵심 위젯들의 사용법과 상호작용 패턴을 살펴봅니다.

---

## 7.1 `ApplicationWindow`와 앱 뼈대

일반 `Window`와 달리 **`ApplicationWindow`**는 데스크톱과 모바일 앱의 표준 뼈대인 `header`, `footer`, `menuBar`, 그리고 `contentItem`을 내장 프로퍼티로 제공합니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

ApplicationWindow {
    id: window
    width: 720
    height: 480
    visible: true
    title: "디바이스 설정 도구"

    menuBar: MenuBar {
        Menu {
            title: "파일(&F)"
            Action { text: "새로 만들기"; shortcut: StandardKey.New }
            Action { text: "저장"; shortcut: StandardKey.Save }
            MenuSeparator {}
            Action {
                text: "종료"
                shortcut: StandardKey.Quit
                onTriggered: Qt.quit()
            }
        }
        Menu {
            title: "도움말(&H)"
            Action { text: "정보"; onTriggered: aboutDialog.open() }
        }
    }

    header: ToolBar {
        RowLayout {
            anchors.fill: parent
            ToolButton {
                text: "메뉴"
                onClicked: navDrawer.open()
            }
            Label {
                text: "대시보드"
                font.bold: true
                horizontalAlignment: Qt.AlignHCenter
                Layout.fillWidth: true
            }
            ToolButton {
                text: "정보"
                onClicked: aboutDialog.open()
            }
        }
    }

    footer: ToolBar {
        Label {
            anchors.verticalCenter: parent.verticalCenter
            anchors.left: parent.left
            anchors.leftMargin: 12
            text: "준비 완료"
            font.pixelSize: 12
        }
    }

    Drawer {
        id: navDrawer
        width: Math.min(window.width * 0.65, 240)
        height: window.height

        ColumnLayout {
            anchors.fill: parent
            anchors.margins: 12
            spacing: 8

            Label { text: "탐색"; font.bold: true; font.pixelSize: 16 }
            Button { text: "개요"; Layout.fillWidth: true; onClicked: navDrawer.close() }
            Button { text: "장치 목록"; Layout.fillWidth: true; onClicked: navDrawer.close() }
            Button { text: "환경 설정"; Layout.fillWidth: true; onClicked: navDrawer.close() }
            Item { Layout.fillHeight: true }
        }
    }

    Dialog {
        id: aboutDialog
        title: "프로그램 정보"
        standardButtons: Dialog.Ok
        anchors.centerIn: Overlay.overlay
        modal: true

        Label {
            text: "Qt 6 Quick Controls 2 예제 애플리케이션 v1.0"
        }
    }

    Label {
        anchors.centerIn: parent
        text: "본문 영역"
        font.pixelSize: 18
    }
}
```

### `Overlay.overlay`의 중요성

`ApplicationWindow`를 사용하면 `Dialog`, `Popup`, `Drawer`, `ToolTip` 등이 자동으로 최상단 레이어(`Overlay.overlay`)에 표시됩니다. 특히 `Dialog`에 `anchors.centerIn: Overlay.overlay`를 지정하면 어느 중첩 컴포넌트 내부에 선언되어 있더라도 항상 **창의 정중앙**에 안정적으로 뜹니다.

> **참고**: `Action` 객체는 `text`, `icon`, `shortcut`, `enabled`, `checkable`을 하나로 묶어 `MenuBar`, `ToolBar`, `Button` 등에서 동시에 공유할 수 있는 유용한 타입입니다.

---

## 7.2 버튼과 선택 컨트롤

사용자 동작을 트리거하거나 켜짐/꺼짐 및 단일 선택을 처리하는 컨트롤들입니다.

| 컨트롤 | 주요 용도 | 핵심 프로퍼티/시그널 |
| --- | --- | --- |
| `Button` | 일반 명령 실행 | `text`, `highlighted`, `flat`, `onClicked` |
| `ToolButton` | 툴바용 간결한 버튼 | `text`, `display`, `icon.source` |
| `CheckBox` | 다중 선택 / 옵션 토글 | `checked`, `tristate`, `checkState`, `onToggled` |
| `Switch` | 모바일·설정 스타일 On/Off 스위치 | `checked`, `onToggled` |
| `RadioButton` | 상호 배타적 단일 선택 | `checked`, `ButtonGroup`과 함께 사용 |

### `ButtonGroup`으로 `RadioButton` 묶기

같은 부모 컨테이너 아래에 있는 `RadioButton`은 자동으로 서로 배타적이지만, 레이아웃을 나누어 배치하거나 프로그래밍적으로 선택 항목을 관리하고 싶을 때는 `ButtonGroup`을 명시적으로 사용합니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

GroupBox {
    title: "출력 모드"

    ButtonGroup {
        id: modeGroup
        onClicked: (button) => console.log("선택됨:", button.text)
    }

    ColumnLayout {
        RadioButton {
            text: "표준 모드"
            checked: true
            ButtonGroup.group: modeGroup
        }
        RadioButton {
            text: "고성능 모드"
            ButtonGroup.group: modeGroup
        }
        RadioButton {
            text: "절전 모드"
            ButtonGroup.group: modeGroup
        }
    }
}
```

> **팁**: `CheckBox`나 `Switch`에서 사용자의 직접 조작만 감지하려면 `onCheckedChanged` 대신 **`onToggled`** 시그널을 사용하세요. `onCheckedChanged`는 코드에서 `checked = true`로 바꿀 때도 호출되지만, `onToggled`는 사용자가 클릭·터치했을 때만 발생합니다.

---

## 7.3 텍스트 입력 컨트롤 (`TextField`, `TextArea`)

### 한 줄 입력: `TextField`

로그인, 검색, 이름, 숫자 입력 등 한 줄 입력에는 `TextField`를 사용합니다.

```qml
ColumnLayout {
    width: 300
    spacing: 10

    TextField {
        id: emailField
        Layout.fillWidth: true
        placeholderText: "이메일 주소"
        inputMethodHints: Qt.ImhEmailCharactersOnly
        selectByMouse: true
    }

    TextField {
        id: passwordField
        Layout.fillWidth: true
        placeholderText: "비밀번호 (6자 이상)"
        echoMode: TextInput.Password
        selectByMouse: true
        onAccepted: loginButton.clicked()
    }

    TextField {
        id: portField
        Layout.fillWidth: true
        placeholderText: "포트 (1~65535)"
        validator: IntValidator { bottom: 1; top: 65535 }
    }

    Button {
        id: loginButton
        text: "로그인"
        Layout.fillWidth: true
        highlighted: true
        enabled: emailField.text.length > 0 && passwordField.text.length >= 6
        onClicked: console.log("로그인 시도:", emailField.text, "포트:", portField.text)
    }
}
```

`validator`에 `IntValidator`, `DoubleValidator`, `RegularExpressionValidator`를 붙이면 유효하지 않은 문자가 아예 입력되지 않도록 막을 수 있습니다. 또한 `portField.acceptableInput`으로 현재 값이 범위 안에 있는지 손쉽게 확인할 수 있습니다.

### 여러 줄 입력: `TextArea`

`TextArea`는 자체 스크롤 기능이 없으므로 긴 글을 입력받을 때는 반드시 **`ScrollView`**로 감싸야 합니다.

```qml
ScrollView {
    Layout.fillWidth: true
    Layout.preferredHeight: 120
    clip: true

    TextArea {
        placeholderText: "메모 내용을 여러 줄로 입력하세요..."
        wrapMode: TextEdit.Wrap
        selectByMouse: true
    }
}
```

---

## 7.4 범위·목록 선택 컨트롤 (`ComboBox`, `SpinBox`, `Slider`, `ProgressBar`)

### `ComboBox`

드롭다운 목록에서 항목을 선택할 때 사용합니다. 문자열 배열뿐 아니라 `ListModel`이나 객체 배열(`textRole` / `valueRole`)도 바로 연결할 수 있습니다.

```qml
ComboBox {
    id: regionCombo
    Layout.preferredWidth: 200
    textRole: "label"
    valueRole: "code"
    model: [
        { label: "서울 (ap-northeast-2)", code: "kr" },
        { label: "도쿄 (ap-northeast-1)", code: "jp" },
        { label: "싱가포르 (ap-southeast-1)", code: "sg" }
    ]
    onActivated: (index) => {
        console.log("선택 지역:", currentText, "코드:", currentValue)
    }
}
```

### `SpinBox`, `Slider`, `ProgressBar`

수치 입력과 상태 표시는 서로 자연스럽게 연동할 수 있습니다.

```qml
ColumnLayout {
    Layout.fillWidth: true
    spacing: 12

    RowLayout {
        Label { text: "목표 밝기:"; Layout.preferredWidth: 80 }
        Slider {
            id: brightnessSlider
            from: 0
            to: 100
            stepSize: 5
            value: 60
            Layout.fillWidth: true
        }
        SpinBox {
            from: 0
            to: 100
            stepSize: 5
            value: brightnessSlider.value
            onValueModified: brightnessSlider.value = value
        }
    }

    ProgressBar {
        from: 0
        to: 100
        value: brightnessSlider.value
        Layout.fillWidth: true
    }

    // 진행률을 알 수 없는 작업의 대기 표시
    BusyIndicator {
        running: false
        Layout.alignment: Qt.AlignHCenter
    }
}
```

`Slider`와 `SpinBox`를 양방향으로 연동할 때 `onValueChanged` 대신 **`onValueModified`**를 사용하면 서로 값이 바뀔 때 불필요한 재호출이 일어나는 문제를 방지할 수 있습니다.

---

## 7.5 `Dialog`, `Popup`, `ToolTip`

일시적인 확인 창, 필터 팝오버, 짧은 안내 문구는 모두 `Overlay` 계층 위에서 동작합니다.

### 확인/입력용 `Dialog`

```qml
Dialog {
    id: confirmDeleteDialog
    title: "항목 삭제"
    anchors.centerIn: Overlay.overlay
    modal: true
    standardButtons: Dialog.Yes | Dialog.Cancel

    Label {
        text: "선택한 장치를 목록에서 삭제하시겠습니까?\n이 작업은 되돌릴 수 없습니다."
    }

    onAccepted: {
        console.log("삭제 실행")
    }
    onRejected: {
        console.log("삭제 취소")
    }
}
```

`standardButtons`에 `Dialog.Ok`, `Dialog.Cancel`, `Dialog.Yes`, `Dialog.No`, `Dialog.Save`, `Dialog.Close` 등을 비트 OR(`|`)로 조합해 지정할 수 있습니다. `Dialog.Ok`/`Dialog.Yes`/`Dialog.Save`는 `accepted()` 시그널을, `Dialog.Cancel`/`Dialog.No`/`Dialog.Close`는 `rejected()` 시그널을 발생시킵니다.

### 가벼운 팝오버: `Popup`과 `ToolTip`

제목 바와 표준 버튼이 필요 없는 커스텀 플로팅 패널(예: 색상 선택기, 필터 패널)은 `Popup`을 사용합니다.

```qml
Button {
    id: filterButton
    text: "필터"
    onClicked: filterPopup.open()

    ToolTip.visible: hovered
    ToolTip.delay: 500
    ToolTip.text: "장치 상태별로 필터링합니다."

    Popup {
        id: filterPopup
        y: filterButton.height + 6
        width: 200
        padding: 12
        modal: false
        focus: true
        closePolicy: Popup.CloseOnEscape | Popup.CloseOnPressOutside

        ColumnLayout {
            anchors.fill: parent
            CheckBox { text: "온라인만 보기"; checked: true }
            CheckBox { text: "경고 포함"; checked: true }
            CheckBox { text: "오프라인 숨기기" }
        }
    }
}
```

`Popup.CloseOnEscape | Popup.CloseOnPressOutside`를 지정하면 사용자가 `Esc` 키를 누르거나 팝업 바깥을 클릭했을 때 자연스럽게 닫힙니다.

---

## 7.6 컨트롤 커스터마이징 맛보기

Qt Quick Controls 2는 동작(logic)과 모양(visuals)을 분리하는 구조로 설계되어 있습니다. 각 컨트롤은 `background`, `contentItem`, `indicator` 같은 프로퍼티를 교체해 고유 디자인을 입힐 수 있습니다.

```qml
Button {
    id: customBtn
    text: "배포 시작"
    implicitWidth: 140
    implicitHeight: 40

    contentItem: Text {
        text: customBtn.text
        font.bold: true
        font.pixelSize: 14
        color: customBtn.enabled ? "white" : "#94a3b8"
        horizontalAlignment: Text.AlignHCenter
        verticalAlignment: Text.AlignVCenter
    }

    background: Rectangle {
        radius: 8
        color: {
            if (!customBtn.enabled) return "#cbd5e1"
            if (customBtn.down) return "#1d4ed8"
            if (customBtn.hovered) return "#2563eb"
            return "#3b82f6"
        }
    }
}
```

주의할 점은 `background`나 `contentItem`을 교체할 때 **네이티브 스타일(Windows, macOS)**을 사용 중이면 경고 또는 스타일 무시 현상이 발생할 수 있다는 것입니다. 커스터마이징이 많은 앱은 다음 장에서 배울 `Basic`, `Fusion`, `Material` 스타일 중 하나를 명시적으로 선택하는 것이 좋습니다.

---

## 요약

- `ApplicationWindow`는 `menuBar`, `header`, `footer`, `Overlay.overlay`를 기본 제공해 데스크톱·모바일 앱 뼈대를 손쉽게 구성할 수 있게 합니다.
- `Button`, `ToolButton`, `CheckBox`, `Switch`, `RadioButton`은 `ButtonGroup`, `Action`과 결합해 일관된 입력 흐름을 만듭니다. 사용자 직접 입력만 받을 때는 `onToggled`를 활용합니다.
- `TextField`는 `echoMode`, `validator`, `placeholderText`로 한 줄 입력을 처리하고, `TextArea`는 `ScrollView`로 감싸 여러 줄 입력을 지원합니다.
- `ComboBox`는 `textRole`/`valueRole`로 객체 모델을 바인딩할 수 있으며, `Slider`/`SpinBox` 연동 시 `onValueModified`를 사용하면 안전합니다.
- `Dialog`는 `anchors.centerIn: Overlay.overlay`와 `standardButtons`로 구성하고, 경량 플로팅 패널은 `Popup`과 `closePolicy`로 구현합니다.

---

## 연습문제

1. **간단한 회원가입 폼**: `ApplicationWindow` 안에 이름(`TextField`), 이메일(`TextField`), 비밀번호(`TextField`, 마스킹), 비밀번호 확인(`TextField`), 약관 동의(`CheckBox`)를 배치하고 모든 조건이 충족될 때만 "가입하기" `Button`이 활성화(`enabled`)되도록 구현해 보세요.
2. **밝기·음량 제어 패널**: `Slider`, `SpinBox`, `ProgressBar`를 한 쌍으로 묶어 어느 쪽을 조작해도 나머지 두 위젯이 실시간 동기화되는 컨트롤 패널을 만들어 보세요.
3. **종료 확인 다이얼로그**: `ApplicationWindow`의 `onClosing` 핸들러에서 `close.accepted = false`로 즉시 종료를 막고 `Dialog`를 띄워 "종료"(`Yes`)를 눌렀을 때만 `Qt.quit()`이 실행되도록 구현해 보세요.
4. **카테고리 필터 팝업**: 툴바의 "필터" `ToolButton` 아래에 `Popup`을 띄워 `CheckBox` 3개를 선택할 수 있게 하고, 바깥 영역 클릭이나 `Esc` 키로 닫히도록 작성해 보세요.
5. **커스텀 토글 버튼**: `Switch`의 `indicator`와 `contentItem`을 교체해 둥근 캡슐 모양의 커스텀 스위치를 만들어 보세요.

---

📖 [◀ 이전: 6장. 재사용 QML 컴포넌트와 모듈](ch06-재사용QML컴포넌트와모듈.md) | [목차](00-목차.md) | [다음: 8장. 내비게이션과 스타일·테마 ▶](ch08-내비게이션과스타일테마.md)
