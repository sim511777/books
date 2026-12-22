# 11장. QML 입력, 포커스와 단축키

📖 [◀ 이전: 10장. ListView, GridView와 델리게이트](ch10-ListViewGridView와델리게이트.md) | [목차](00-목차.md) | [다음: 12장. QML 2D 그래픽: Canvas, Shapes와 셰이더 ▶](ch12-QML2D그래픽Canvas와Shapes.md)

---

사용자와의 상호작용은 크게 포인터(마우스·터치·스타일러스) 입력과 키보드 입력으로 나뉩니다. Qt Quick 초창기에는 모든 마우스 처리를 `MouseArea` 하나에 몰아넣었지만, 멀티 터치와 중첩 제스처(예: `Flickable` 안의 버튼, 확대/축소와 드래그가 동시에 동작하는 캔버스)가 늘어나면서 `MouseArea`가 이벤트를 독점해 버리는 문제가 자주 발생했습니다.

Qt 6에서는 `MouseArea`를 보완하고 대체하는 선언적 **입력 핸들러(Input Handlers)** 패밀리(`TapHandler`, `DragHandler`, `WheelHandler`, `HoverHandler`, `PinchHandler`)가 완전히 성숙했습니다. 이 장에서는 `MouseArea`와 입력 핸들러의 차이를 명확히 비교하고, 실전 드래그·확대·휠 처리 패턴, 키보드 포커스를 안전하게 캡슐화하는 `FocusScope`, 그리고 전역 단축키 `Shortcut`을 다룹니다.

---

## 1. `MouseArea` vs Qt 6 입력 핸들러(Input Handlers)

`MouseArea`는 시각적 아이템(`Item`) 계층에 포함되는 무거운 객체이며, 기본적으로 포인터 이벤트를 한 곳에서 선점합니다. 반면 입력 핸들러(`TapHandler`, `DragHandler` 등)는 `PointerHandler` 계열의 경량 객체로, 부모 아이템의 크기를 자동으로 채우고 여러 핸들러가 같은 아이템 위에서 협력할 수 있습니다.

| 구분 | `MouseArea` | 입력 핸들러 (`TapHandler`, `DragHandler` 등) |
|---|---|---|
| 성격 | `Item` 파생 (시각 계층 참여) | `PointerHandler` 파생 (경량 비시각 객체) |
| 영역 지정 | `anchors.fill: parent` 등 명시 필요 | 기본적으로 부모 아이템 전체에 자동 적용 |
| 멀티 터치 | 제한적 (단일 포인터 중심) | 터치/마우스/스타일러스 완벽 지원 |
| 중첩 제스처 | 자식과 부모 간 이벤트 충돌 잦음 | `grabPermissions`로 세밀한 협력 가능 |
| 적합한 용도 | 간단한 단일 클릭, 커서 모양 제어, 호환 코드 | 모던 Qt 6 앱, 복합 제스처, `ListView`/`Flickable` 내부 |

> **참고**: 마우스 커서 모양(`cursorShape: Qt.PointingHandCursor`)은 여전히 `HoverHandler`의 `cursorShape` 프로퍼티(Qt 6.2+)나 `MouseArea`로 지정할 수 있습니다. 신규 Qt 6 코드에서는 **클릭/롱프레스 → `TapHandler`**, **드래그 → `DragHandler`**, **호버 → `HoverHandler`**, **휠 → `WheelHandler`** 조합을 우선 고려하세요.

---

## 2. 포인터 입력 핸들러 실전

### 2.1 `TapHandler`와 `HoverHandler`

`TapHandler`는 탭/클릭, 더블 클릭, 롱프레스(`onLongPressed`), 눌린 상태(`pressed`)를 매우 간결하게 제공합니다.

```qml
import QtQuick
import QtQuick.Controls

ApplicationWindow {
    width: 420
    height: 300
    visible: true
    title: "TapHandler와 HoverHandler"

    Rectangle {
        id: actionCard
        width: 220
        height: 90
        anchors.centerIn: parent
        radius: 14
        color: tapHandler.pressed ? "#1d4ed8"
             : hoverHandler.hovered ? "#2563eb" : "#334155"
        scale: tapHandler.pressed ? 0.97 : 1.0

        Behavior on color { ColorAnimation { duration: 120 } }
        Behavior on scale { NumberAnimation { duration: 100 } }

        property int tapCount: 0

        Text {
            anchors.centerIn: parent
            text: "탭 횟수: " + actionCard.tapCount
            color: "white"
            font.pixelSize: 16
            font.bold: true
        }

        HoverHandler {
            id: hoverHandler
            cursorShape: Qt.PointingHandCursor
        }

        TapHandler {
            id: tapHandler
            onTapped: actionCard.tapCount++
            onLongPressed: actionCard.tapCount = 0
        }
    }
}
```

### 2.2 `DragHandler`: 3줄로 완성하는 드래그

과거 `MouseArea`의 `drag.target`을 쓰면 경계 제한, 축 제한, 터치 충돌 처리가 번거로웠습니다. `DragHandler`는 별도의 `target` 지정 없이도 기본적으로 부모 아이템을 드래그해 주며, `xAxis`/`yAxis`로 축과 범위를 선언적으로 제한합니다.

```qml
import QtQuick

Item {
    width: 520
    height: 360

    Rectangle {
        id: stage
        anchors.fill: parent
        anchors.margins: 24
        radius: 12
        color: "#0f172a"
        border.color: "#334155"

        Rectangle {
            id: draggableBox
            width: 96
            height: 96
            x: 40
            y: 40
            radius: 12
            color: dragHandler.active ? "#38bdf8" : "#0284c7"

            Text {
                anchors.centerIn: parent
                text: dragHandler.active ? "이동 중" : "드래그"
                color: "white"
                font.bold: true
            }

            DragHandler {
                id: dragHandler
                // 부모(stage) 영역 안으로 이동 범위 제한
                xAxis.minimum: 0
                xAxis.maximum: stage.width - draggableBox.width
                yAxis.minimum: 0
                yAxis.maximum: stage.height - draggableBox.height
            }
        }
    }
}
```

`DragHandler`는 `snapMode`를 통해 드래그 시작 시 점프를 방지하며, `yAxis.enabled: false`처럼 한 축을 잠가 슬라이더 손잡이를 만드는 데도 아주 적합합니다.

### 2.3 `WheelHandler`: 마우스 휠과 확대/축소

`WheelHandler`는 휠 회전을 프로퍼티 변화로 직접 연결하거나 `onWheel` 핸들러로 받을 수 있습니다. 다음 예제는 휠로 아이템의 확대/축소(`scale`)를 조절합니다.

```qml
import QtQuick

Rectangle {
    width: 480
    height: 320
    color: "#1e293b"

    Rectangle {
        id: zoomTarget
        width: 160
        height: 120
        anchors.centerIn: parent
        radius: 10
        color: "#f59e0b"

        Text {
            anchors.centerIn: parent
            text: Math.round(zoomTarget.scale * 100) + "%"
            font.pixelSize: 20
            font.bold: true
            color: "#1e293b"
        }

        WheelHandler {
            target: zoomTarget
            property: "scale"
            rotationScale: 1 / 120   // 휠 한 칸당 적절한 변화량
            acceptedDevices: PointerDevice.Mouse | PointerDevice.TouchPad
            onWheel: (event) => {
                // 확대/축소 범위를 50% ~ 250%로 제한
                zoomTarget.scale = Math.max(0.5, Math.min(2.5, zoomTarget.scale))
            }
        }
    }
}
```

### 2.4 `MouseArea`의 `propagateComposedEvents`와 `onPressed`

기존 코드나 오른쪽 클릭 메뉴(`acceptedButtons: Qt.LeftButton | Qt.RightButton`) 때문에 `MouseArea`를 사용할 때, 하위 `MouseArea`가 클릭을 가로채지 않고 부모로 흘려보내야 할 경우가 있습니다. 이때는 `propagateComposedEvents: true`를 설정하고 핸들러 안에서 `mouse.accepted = false`를 지정합니다.

```qml
MouseArea {
    anchors.fill: parent
    acceptedButtons: Qt.LeftButton | Qt.RightButton
    propagateComposedEvents: true
    onClicked: (mouse) => {
        if (mouse.button === Qt.RightButton) {
            contextMenu.popup()
        } else {
            mouse.accepted = false  // 왼쪽 클릭은 아래 아이템으로 전달
        }
    }
}
```

---

## 3. 키보드 포커스와 `FocusScope`

마우스 입력과 달리 키보드 이벤트는 **현재 활성 포커스(Active Focus)**를 가진 단 하나의 아이템으로 먼저 전달되고, 처리되지 않으면 부모 방향으로 버블링(bubbling)됩니다.

### 3.1 `focus`와 `activeFocus`의 차이

- `focus: true`: "내 부모 스코프 안에서 내가 포커스를 받을 자격(희망)이 있다"는 뜻입니다.
- `activeFocus` (읽기 전용): "실제로 창 전체에서 지금 키보드 이벤트를 받고 있다"는 뜻입니다.

단일 `Item`이 아니라 여러 입력 위젯이 들어있는 커스텀 컴포넌트(예: 검색 바, 로그인 폼)를 만들 때, 컴포넌트 내부의 `TextInput`에 `focus: true`만 적어두면 컴포넌트를 2개 배치했을 때 서로 포커스 충돌이 발생합니다. 이때 컴포넌트를 **`FocusScope`**로 감싸면 포커스가 컴포넌트 단위로 깔끔하게 캡슐화됩니다.

```qml
// SearchBox.qml
import QtQuick

FocusScope {
    id: root
    implicitWidth: 260
    implicitHeight: 40

    property alias text: input.text
    signal submitted(string query)

    Rectangle {
        anchors.fill: parent
        radius: 8
        color: "#f8fafc"
        border.width: 2
        // 컴포넌트 자체가 activeFocus를 얻었을 때 강조 표시
        border.color: root.activeFocus ? "#2563eb" : "#cbd5e1"

        TextInput {
            id: input
            anchors.fill: parent
            anchors.margins: 10
            verticalAlignment: TextInput.AlignVCenter
            font.pixelSize: 14
            focus: true   // FocusScope 내부의 기본 포커스 대상
            clip: true

            onAccepted: root.submitted(text)
        }
    }
}
```

이제 외부 화면에서 `SearchBox`에 `forceActiveFocus()`를 호출하거나 `Tab` 키로 이동하면, 포커스가 `FocusScope`를 거쳐 내부의 `TextInput`에 정확히 전달되고 `root.activeFocus`가 `true`가 됩니다.

### 3.2 `Keys` 첨부 프로퍼티와 탭 순서

커스텀 아이템에서 방향키, `Enter`, `Esc` 등을 직접 처리하려면 `Keys` 첨부 프로퍼티를 사용합니다.

```qml
Item {
    focus: true

    Keys.onPressed: (event) => {
        if (event.key === Qt.Key_Escape) {
            closeDialog()
            event.accepted = true   // 상위 아이템으로 버블링 방지
        } else if (event.key === Qt.Key_Return || event.key === Qt.Key_Enter) {
            confirmAction()
            event.accepted = true
        }
    }

    // 자주 쓰는 키는 전용 핸들러도 제공됨
    Keys.onSpacePressed: togglePause()
}
```

`KeyNavigation.tab`과 `KeyNavigation.backtab`을 지정하면 사용자가 `Tab` / `Shift+Tab`으로 이동하는 포커스 순서를 명시적으로 제어할 수 있습니다. (Qt Quick Controls 2 위젯들은 기본적으로 합리적인 탭 체인을 지원합니다.)

---

## 4. 전역 단축키: `Shortcut`

포커스가 어느 위젯에 있든 관계없이 창 전체(`Qt.WindowShortcut`)나 애플리케이션 전체(`Qt.ApplicationShortcut`)에서 동작하는 단축키는 `Keys` 대신 **`Shortcut`** 타입으로 정의하는 것이 표준입니다. 특히 `StandardKey`를 사용하면 Windows/Linux(`Ctrl+S`)와 macOS(`Cmd+S`)의 플랫폼 관례를 자동으로 따릅니다.

```qml
import QtQuick
import QtQuick.Controls

ApplicationWindow {
    id: win
    width: 480
    height: 320
    visible: true
    title: "Shortcut 예제"

    property string statusText: "단축키를 눌러 보세요 (Ctrl+S, Ctrl+Shift+N, Esc)"

    Text {
        anchors.centerIn: parent
        text: win.statusText
        font.pixelSize: 15
    }

    // 플랫폼 표준 저장 단축키 (Win/Linux: Ctrl+S, macOS: Cmd+S)
    Shortcut {
        sequence: StandardKey.Save
        onActivated: win.statusText = "저장 실행됨 (" + nativeText + ")"
    }

    // 커스텀 조합 단축키
    Shortcut {
        sequence: "Ctrl+Shift+N"
        context: Qt.WindowShortcut
        onActivated: win.statusText = "새 창/항목 생성 실행됨"
    }

    // 조건부 활성화
    Shortcut {
        sequence: "Escape"
        enabled: true
        onActivated: win.statusText = "작업 취소됨"
    }
}
```

> **참고**: `Shortcut`의 `nativeText` 프로퍼티는 현재 OS에 맞는 문자열(예: Windows는 `"Ctrl+S"`, macOS는 `"⌘S"`)을 반환하므로, 툴팁이나 메뉴 라벨에 단축키 힌트를 표시할 때 매우 유용합니다.

---

## 요약

- Qt 6에서는 단일 포인터 중심의 `MouseArea`보다 경량이고 멀티 터치·중첩 제스처에 강한 **`TapHandler`**, **`DragHandler`**, **`HoverHandler`**, **`WheelHandler`** 사용을 권장합니다.
- **`DragHandler`**는 `xAxis`/`yAxis`의 `minimum`/`maximum`으로 이동 영역을 손쉽게 제한할 수 있습니다.
- 키보드 이벤트는 **`activeFocus`**를 가진 아이템으로 전달됩니다. 재사용 가능한 입력 컴포넌트는 **`FocusScope`**로 감싸 내부 포커스 충돌을 방지합니다.
- **`Keys`** 첨부 프로퍼티는 특정 아이템이 포커스를 가졌을 때의 키 처리를, **`Shortcut`**은 포커스 위치와 무관한 전역 단축키(`StandardKey` 포함)를 담당합니다.

---

## 연습문제

1. `TapHandler`, `HoverHandler`, `DragHandler`를 함께 사용해 호버 시 커서가 바뀌고, 짧게 클릭하면 색이 변하며, 드래그하면 부모 영역 안에서만 이동하는 인터랙티브 카드 컴포넌트를 구현해 보세요.
2. `WheelHandler`를 이용해 마우스 휠로 이미지(또는 사각형)를 0.5배~3.0배까지 확대/축소하고, 더블 탭(`TapHandler.onDoubleTapped`)하면 원래 크기(1.0배)로 복귀하도록 만들어 보세요.
3. `FocusScope`를 사용해 라벨과 `TextInput`이 결합된 `LabeledInput.qml` 컴포넌트를 만들고, 화면에 3개를 배치한 뒤 `Tab` 키로 이동할 때 현재 포커스를 받은 입력창의 테두리만 강조되도록 구성해 보세요.
4. `Keys.onPressed`로 상/하/좌/우 방향키를 입력받아 사각형 캐릭터를 16px씩 이동시키는 미니 컨트롤러를 작성하고, `Shift` 키를 누른 채 이동할 때는 32px씩 빠르게 이동하도록 확장해 보세요.
5. `Shortcut`과 `StandardKey.ZoomIn`, `StandardKey.ZoomOut`, `"Ctrl+0"`을 사용해 텍스트 크기를 키우거나 줄이고 기본 크기로 되돌리는 단축키 세트를 `ApplicationWindow`에 추가해 보세요.

---

📖 [◀ 이전: 10장. ListView, GridView와 델리게이트](ch10-ListViewGridView와델리게이트.md) | [목차](00-목차.md) | [다음: 12장. QML 2D 그래픽: Canvas, Shapes와 셰이더 ▶](ch12-QML2D그래픽Canvas와Shapes.md)
