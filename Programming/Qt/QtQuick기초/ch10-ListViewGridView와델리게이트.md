# 10장. ListView, GridView와 델리게이트

📖 [◀ 이전: 9장. 상태(State), 전환(Transition)과 애니메이션](ch09-상태전환과애니메이션.md) | [목차](00-목차.md) | [다음: 11장. QML 입력, 포커스와 단축키 ▶](ch11-QML입력포커스와단축키.md)

---

실무 애플리케이션의 화면 대부분은 목록과 격자 형태로 구성됩니다. 채팅 메시지, 설정 항목, 파일 탐색기, 센서 로그, 상품 카드 갤러리까지 수많은 데이터를 화면에 보여줄 때 수천 개의 QML 아이템을 한꺼번에 생성하면 메모리와 초기화 시간이 폭발적으로 증가합니다.

Qt Quick의 모델/뷰(Model/View) 아키텍처는 **데이터(Model)**, **배치와 스크롤을 담당하는 뷰(View)**, **각 항목의 시각적 표현(Delegate)**을 철저히 분리합니다. `ListView`와 `GridView`는 현재 화면에 보이는 항목(그리고 약간의 버퍼 영역)에 해당하는 델리게이트만 동적으로 생성하고, 화면 밖으로 벗어난 델리게이트는 파괴하거나 재사용하여 수만 건의 데이터도 60fps 이상으로 부드럽게 스크롤합니다.

이 장에서는 `Flickable`을 기반으로 한 `ListView`와 `GridView`의 구조, `ListModel`, 타입 안전한 `required property` 델리게이트 작성법, 섹션 그룹핑(`section`), 헤더·푸터·하이라이트, 항목 추가/삭제 애니메이션, 그리고 대용량 목록 최적화 핵심인 `cacheBuffer`와 `reuseItems`를 다룹니다.

---

## 1. 모델과 뷰의 분리: `Flickable`, `ListView`, `GridView`

Qt Quick의 모든 스크롤 가능 뷰는 **`Flickable`**을 상속합니다. `Flickable`은 콘텐츠의 실제 크기(`contentWidth`, `contentHeight`), 현재 스크롤 위치(`contentX`, `contentY`), 터치 관성 스크롤(flick) 물리 효과를 제공합니다.

- **`Flickable`**: 자유 형식의 2차원 콘텐츠(지도, 큰 폼 화면, 캔버스 등)를 스크롤할 때 사용합니다.
- **`ListView`**: `Flickable`을 상속하여 1차원 수직/수평 목록을 렌더링하고, 델리게이트 가상화(virtualization)를 수행합니다.
- **`GridView`**: `Flickable`을 상속하여 일정한 셀 크기(`cellWidth`, `cellHeight`)의 2차원 격자 목록을 렌더링합니다.

> **참고**: `Repeater`는 모델의 모든 항목을 즉시 한꺼번에 생성합니다. 10~20개 내외의 고정 메뉴나 짧은 태그 목록에는 `Row`/`Column` + `Repeater`가 간단하지만, 항목 수가 많거나 동적으로 변하는 목록에는 반드시 `ListView`나 `GridView`를 사용해야 합니다.

### 1.1 `ListModel`과 `ListView` 기본 예제

QML만으로 프로토타입을 만들거나 소규모 데이터를 다룰 때는 `ListModel`과 `ListElement`를 사용합니다. (실무 대용량 데이터와 C++ 연동은 14장의 `QAbstractListModel`에서 다룹니다.)

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

ApplicationWindow {
    width: 460
    height: 520
    visible: true
    title: "ListView 기본 예제"

    ListModel {
        id: deviceModel
        ListElement { name: "온도 센서 A"; location: "1층 서버실"; value: "23.4°C"; online: true }
        ListElement { name: "습도 센서 B"; location: "1층 서버실"; value: "45%"; online: true }
        ListElement { name: "전력 미터 C"; location: "2층 분전반"; value: "1.8 kW"; online: false }
        ListElement { name: "도어 센서 D"; location: "정문 출입구"; value: "닫힘"; online: true }
    }

    ListView {
        id: listView
        anchors.fill: parent
        anchors.margins: 12
        spacing: 8
        clip: true
        model: deviceModel

        ScrollBar.vertical: ScrollBar { }

        delegate: Rectangle {
            id: rowItem
            width: listView.width
            height: 68
            radius: 10
            color: ListView.isCurrentItem ? "#dbeafe" : "#f8fafc"
            border.color: ListView.isCurrentItem ? "#3b82f6" : "#e2e8f0"
            border.width: 1

            // Qt 6 권장: required property로 모델 역할을 명시적으로 선언
            required property int index
            required property string name
            required property string location
            required property string value
            required property bool online

            RowLayout {
                anchors.fill: parent
                anchors.margins: 14
                spacing: 12

                Rectangle {
                    width: 10
                    height: 10
                    radius: 5
                    color: rowItem.online ? "#16a34a" : "#dc2626"
                }

                ColumnLayout {
                    Layout.fillWidth: true
                    spacing: 2

                    Text {
                        text: rowItem.name
                        font.pixelSize: 15
                        font.bold: true
                        color: "#0f172a"
                    }
                    Text {
                        text: rowItem.location
                        font.pixelSize: 12
                        color: "#64748b"
                    }
                }

                Text {
                    text: rowItem.value
                    font.pixelSize: 15
                    font.bold: true
                    color: rowItem.online ? "#0284c7" : "#94a3b8"
                }
            }

            MouseArea {
                anchors.fill: parent
                onClicked: listView.currentIndex = rowItem.index
            }
        }
    }
}
```

### 1.2 `required property`를 써야 하는 이유

과거 Qt 5에서는 델리게이트 안에서 `model.name`이나 그냥 `name`처럼 암묵적 컨텍스트 프로퍼티에 접근했습니다. 하지만 이 방식은 이름 충돌(예: 델리게이트 자체의 `width`와 모델 역할 이름이 겹침)이 일어나기 쉽고, QML 컴파일러(`qmlcachegen`)가 타입을 추론하지 못해 성능이 떨어집니다.

Qt 6에서는 델리게이트 최상위에 **`required property`**로 사용할 역할과 `index`를 명시하는 것이 표준입니다.
- **주의**: 델리게이트에 `required property`를 **하나라도** 선언하면, 암묵적 컨텍스트 프로퍼티(`model.xxx`)는 더 이상 주입되지 않습니다. 필요한 모든 역할과 `index`를 `required property`로 선언해야 합니다.
- `ListView.view`나 `ListView.isCurrentItem` 같은 **첨부 프로퍼티(attached property)**는 계속 사용할 수 있으며, 델리게이트 내부의 루트 아이템에서 바로 접근하는 것이 안전합니다.

---

## 2. `ListView`의 고급 구성 요소

### 2.1 섹션(Section) 그룹핑과 헤더·푸터

연락처 앱의 초성 구분이나 날짜별 로그 구분처럼, 특정 프로퍼티 값이 바뀔 때마다 자동으로 구분 헤더를 삽입할 수 있습니다.

```qml
ListView {
    anchors.fill: parent
    model: deviceModel
    clip: true

    // 모델은 location 기준으로 미리 정렬되어 있어야 함
    section.property: "location"
    section.criteria: ViewSection.FullString
    section.labelPositioning: ViewSection.InlineLabels | ViewSection.CurrentLabelAtStart
    section.delegate: Rectangle {
        required property string section
        width: ListView.view.width
        height: 30
        color: "#e2e8f0"

        Text {
            anchors.verticalCenter: parent.verticalCenter
            anchors.left: parent.left
            anchors.leftMargin: 12
            text: parent.section
            font.pixelSize: 12
            font.bold: true
            color: "#334155"
        }
    }

    header: Item {
        width: ListView.view.width
        height: 44
        Text {
            anchors.centerIn: parent
            text: "장치 목록"
            font.pixelSize: 18
            font.bold: true
        }
    }

    footer: Item {
        width: ListView.view.width
        height: 36
        Text {
            anchors.centerIn: parent
            text: "총 " + deviceModel.count + "개 장치"
            font.pixelSize: 12
            color: "#64748b"
        }
    }

    delegate: Text {
        required property string name
        height: 40
        width: ListView.view.width
        verticalAlignment: Text.AlignVCenter
        leftPadding: 16
        text: name
    }
}
```

> **주의**: `ListView`의 `section`은 모델 데이터를 자동으로 정렬해 주지 않습니다. 같은 섹션 값이 떨어져 있으면 섹션 헤더가 중복으로 나타납니다. C++의 `QSortFilterProxyModel`(14장)이나 모델 삽입 단계에서 미리 정렬된 상태를 유지해야 합니다.

### 2.2 항목 추가·삭제·이동 애니메이션

`ListView`는 모델에서 항목이 추가(`add`), 제거(`remove`), 그리고 이로 인해 밀려나는(`displaced`) 시점에 자동으로 `Transition`을 실행할 수 있습니다.

```qml
ListView {
    id: animatedList
    anchors.fill: parent
    model: logModel
    spacing: 6

    add: Transition {
        NumberAnimation { property: "opacity"; from: 0; to: 1; duration: 220 }
        NumberAnimation { property: "x"; from: -40; to: 0; duration: 260; easing.type: Easing.OutCubic }
    }

    remove: Transition {
        NumberAnimation { property: "opacity"; to: 0; duration: 180 }
        NumberAnimation { property: "scale"; to: 0.9; duration: 180 }
    }

    displaced: Transition {
        NumberAnimation { properties: "x,y"; duration: 220; easing.type: Easing.OutCubic }
    }

    delegate: /* ... */
}
```

### 2.3 동적 `ListModel` 조작

QML에서 `ListModel`은 다음 메서드로 실시간 수정할 수 있습니다.
- `append(dict)`: 맨 뒤에 항목 추가
- `insert(index, dict)`: 지정 위치에 삽입
- `remove(index, count)`: 지정 위치부터 삭제
- `setProperty(index, property, value)`: 특정 역할 값 변경
- `move(from, to, count)`: 항목 순서 이동
- `clear()`: 모든 항목 제거

```qml
deviceModel.append({ name: "CO2 센서 E", location: "3층 회의실", value: "610 ppm", online: true })
deviceModel.setProperty(0, "value", "24.1°C")
```

---

## 3. `GridView`: 2차원 격자 목록

사진 갤러리, 아이콘 런처, 카드 대시보드에는 `GridView`를 사용합니다. `GridView`에서는 델리게이트의 `width`/`height`를 직접 묶기보다 `cellWidth`와 `cellHeight`로 격자 셀 크기를 정의하고, 델리게이트 내부의 시각적 카드에 여백을 두는 방식이 깔끔합니다.

```qml
import QtQuick
import QtQuick.Controls

ApplicationWindow {
    width: 640
    height: 480
    visible: true
    title: "GridView 반응형 갤러리"

    GridView {
        id: grid
        anchors.fill: parent
        anchors.margins: 12
        clip: true

        // 창 너비에 따라 열 개수를 자동 계산
        readonly property int columns: Math.max(2, Math.floor(width / 160))
        cellWidth: width / columns
        cellHeight: 140

        model: 24

        ScrollBar.vertical: ScrollBar { }

        delegate: Item {
            required property int index
            width: grid.cellWidth
            height: grid.cellHeight

            Rectangle {
                anchors.fill: parent
                anchors.margins: 6
                radius: 10
                color: grid.currentIndex === parent.index ? "#1d4ed8" : "#334155"

                Text {
                    anchors.centerIn: parent
                    text: "카드 #" + (parent.parent.index + 1)
                    color: "#f8fafc"
                    font.pixelSize: 15
                    font.bold: true
                }

                MouseArea {
                    anchors.fill: parent
                    onClicked: grid.currentIndex = parent.parent.index
                }
            }
        }
    }
}
```

위 코드처럼 `cellWidth`를 `width / columns`로 바인딩하면 창 크기를 조절해도 남는 여백 없이 반응형 격자가 유지됩니다.

---

## 4. 성능 최적화: `cacheBuffer`와 `reuseItems`

수천 건의 복잡한 카드 델리게이트를 빠르게 스크롤할 때 프레임이 끊긴다면, 다음 세 가지 최적화 지점을 점검해야 합니다.

| 기법 | 설명 | 주의사항 |
|---|---|---|
| `cacheBuffer` | 화면 위/아래로 미리 생성해 둘 픽셀 버퍼 크기 | 너무 크면 초기 로딩과 메모리 사용량 증가 (보통 뷰포트 높이의 0.5~1배 권장) |
| `reuseItems: true` | 화면 밖으로 나간 델리게이트를 파괴하지 않고 풀(Pool)에 보관해 재사용 | 재사용 시 `Component.onCompleted`는 다시 호출되지 않으므로 `ListView.onPooled` / `ListView.onReused`에서 상태 초기화 필요 |
| 델리게이트 경량화 | 중첩 `Rectangle`, 복잡한 `DropShadow`, `clip: true` 최소화 | 이미지에는 `asynchronous: true`와 `sourceSize` 지정 |

```qml
ListView {
    id: fastList
    anchors.fill: parent
    model: largeModel
    cacheBuffer: 400       // 화면 위/아래 각 400px 분량을 미리 준비
    reuseItems: true       // Qt 5.15+ / Qt 6 델리게이트 재사용 활성화

    delegate: Item {
        id: itemRoot
        required property string title
        required property string thumbnailUrl
        width: fastList.width
        height: 72

        property bool expanded: false

        // 재사용될 때 이전 항목의 로컬 UI 상태를 반드시 초기화!
        ListView.onReused: {
            itemRoot.expanded = false
        }

        Image {
            x: 12
            anchors.verticalCenter: parent.verticalCenter
            width: 48
            height: 48
            source: itemRoot.thumbnailUrl
            asynchronous: true
            sourceSize: Qt.size(96, 96)   // 고해상도 원본을 통째로 디코딩하지 않음
            fillMode: Image.PreserveAspectCrop
        }
    }
}
```

> **주의**: `reuseItems: true`를 켰을 때 가장 흔히 발생하는 버그는 **"스크롤을 내렸더니 아까 펼쳐둔 3번 카드 상태가 27번 카드에 그대로 남아 있는 현상"**입니다. 델리게이트 내부에 모델이 아닌 로컬 프로퍼티(예: `expanded`, 체크박스 임시 상태, 실행 중인 애니메이션)가 있다면 반드시 `ListView.onReused`에서 초기화하거나 모델 데이터로 승격시켜야 합니다.

---

## 5. `ListView`와 `Horizontal` 방향 / `snapMode`

`ListView`는 `orientation: ListView.Horizontal`을 지정해 가로 캐러셀(carousel)이나 탭 스트립으로 만들 수도 있습니다. 여기에 `snapMode`와 `highlightRangeMode`를 조합하면 모바일 앱처럼 한 페이지씩 딱딱 멈추는 스냅 스크롤을 손쉽게 구현할 수 있습니다.

- `snapMode: ListView.SnapOneItem`: 한 번의 스와이프로 한 항목씩 이동
- `snapMode: ListView.SnapToItem`: 스크롤이 멈출 때 가장 가까운 항목 경계에 정렬
- `boundsBehavior: Flickable.StopAtBounds`: 데스크톱 앱에서 끝부분의 고무줄 바운스(overshoot)를 끄고 싶을 때 사용

---

## 요약

- **`Flickable`**은 관성 스크롤의 기반 타입이며, **`ListView`**와 **`GridView`**는 그 위에 델리게이트 가상화를 결합한 모델/뷰 컴포넌트입니다.
- Qt 6 델리게이트에서는 암묵적 컨텍스트 프로퍼티 대신 **`required property`**로 사용할 모델 역할과 `index`를 명시해 타입 안정성과 컴파일 성능을 확보합니다.
- **`section`**으로 데이터를 그룹핑할 때는 모델 데이터가 섹션 프로퍼티 기준으로 미리 정렬되어 있어야 합니다.
- **`add`**, **`remove`**, **`displaced`** 트랜지션으로 동적 목록 변경에 자연스러운 시각적 피드백을 줄 수 있습니다.
- 대용량 목록의 성능은 **`cacheBuffer`**, **`reuseItems: true`**, 이미지 **`asynchronous`/`sourceSize`**, 그리고 `ListView.onReused` 상태 초기화로 최적화합니다.

---

## 연습문제

1. 이름, 부서, 이메일을 가진 `ListModel`을 만들고 `ListView`에 `required property` 델리게이트로 표시하세요. 각 항목을 클릭하면 선택 강조(`ListView.isCurrentItem`)가 이동하도록 구현해 보세요.
2. 위 목록에 `section.property: "department"`를 추가하고, 부서별로 구분 헤더가 표시되도록 구성하세요. 일부러 부서 순서가 섞인 데이터를 넣었을 때 어떤 현상이 일어나는지 확인해 보세요.
3. 입력 필드(`TextField`)와 "추가" 버튼을 상단에 배치하고, 각 목록 항목 오른쪽에 "삭제" 버튼을 두어 `ListModel`의 `append()`와 `remove()`를 호출하세요. `add`, `remove`, `displaced` 트랜지션을 적용해 애니메이션을 확인하세요.
4. 창 크기에 따라 열 개수가 2열~5열로 자동 조절되는 `GridView` 색상 팔레트 뷰를 만들어 보세요. 각 셀을 클릭하면 하단 상태 바에 선택한 색상의 HEX 코드가 표시되도록 합니다.
5. `ListView`에 `model: 1000`을 지정하고 `reuseItems: true`를 켠 상태에서, 델리게이트 안에 `property bool liked: false` 토글 버튼을 만들어 보세요. `ListView.onReused`가 없을 때 발생하는 상태 섞임 버그를 재현한 뒤, 이를 해결해 보세요.

---

📖 [◀ 이전: 9장. 상태(State), 전환(Transition)과 애니메이션](ch09-상태전환과애니메이션.md) | [목차](00-목차.md) | [다음: 11장. QML 입력, 포커스와 단축키 ▶](ch11-QML입력포커스와단축키.md)
