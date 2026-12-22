# 6장. 재사용 QML 컴포넌트와 모듈

📖 [◀ 이전: 5장. 앵커와 레이아웃 시스템](ch05-앵커와레이아웃시스템.md) | [목차](00-목차.md) | [다음: 7장. Qt Quick Controls 2 핵심 위젯 ▶](ch07-QtQuickControls2핵심위젯.md)

---

작은 화면 하나를 만들 때는 `Main.qml` 한 파일에 모든 UI를 작성해도 크게 불편하지 않습니다. 하지만 화면이 열 개, 스무 개로 늘어나면 똑같은 카드, 버튼, 배지, 입력 행이 여기저기 복사·붙여넣기되어 유지보수가 급격히 어려워집니다. 디자인 색상을 하나 바꾸기 위해 수십 곳을 수정해야 하는 상황은 실무에서 피해야 할 대표적인 안티패턴입니다.

QML은 파일 하나 자체가 곧 재사용 가능한 컴포넌트(타입)가 되는 간결한 설계를 제공합니다. 이 장에서는 커스텀 `.qml` 컴포넌트 설계 원칙, `property alias`와 `required property` 활용법, 인라인 컴포넌트, `qmldir`과 Qt 6 CMake `qt_add_qml_module`을 이용한 모듈화, 그리고 전역 상수·테마를 관리하는 `pragma Singleton`까지 단계별로 익혀 봅니다.

---

## 6.1 커스텀 `.qml` 컴포넌트 만들기

QML에서는 **대문자로 시작하는 `.qml` 파일 이름**이 곧 새로운 QML 타입 이름이 됩니다. 예를 들어 같은 디렉터리에 `StatusBadge.qml` 파일을 만들면, 다른 QML 파일에서 별도의 `import` 없이(같은 모듈 내) 곧바로 `StatusBadge { ... }`처럼 사용할 수 있습니다.

### 잘 설계된 컴포넌트의 기본 구조

재사용 가능한 컴포넌트는 내부 구현을 캡슐화하고, 외부에는 꼭 필요한 **프로퍼티(입력)**, **시그널(이벤트)**, **함수(동작)**만 공개하는 것이 좋습니다.

다음은 `StatusBadge.qml` 예제입니다.

```qml
// StatusBadge.qml
import QtQuick

Rectangle {
    id: root

    // 외부에서 반드시 또는 선택적으로 주입하는 공개 인터페이스
    property string label: "알 수 없음"
    property color dotColor: "#94a3b8"
    property color backgroundColor: "#f1f5f9"
    property color textColor: "#1e293b"

    // 부모 레이아웃이 자연 크기를 계산할 수 있도록 implicit 크기 명시
    implicitWidth: contentRow.implicitWidth + 20
    implicitHeight: Math.max(26, contentRow.implicitHeight + 8)
    radius: height / 2
    color: root.backgroundColor

    Row {
        id: contentRow
        anchors.centerIn: parent
        spacing: 6

        Rectangle {
            width: 8
            height: 8
            radius: 4
            color: root.dotColor
            anchors.verticalCenter: parent.verticalCenter
        }

        Text {
            text: root.label
            color: root.textColor
            font.pixelSize: 12
            font.bold: true
            anchors.verticalCenter: parent.verticalCenter
        }
    }
}
```

이 컴포넌트에서 주목할 점은 세 가지입니다.

1. 최상위 아이템에 `id: root`를 붙여 내부 바인딩이 외부 컨텍스트의 `id`와 혼동되지 않도록 합니다.
2. `width`/`height`를 고정하지 않고 **`implicitWidth`/`implicitHeight`를 제공**해 `QtQuick.Layouts` 안에서도 자연스럽게 동작하게 만듭니다.
3. 색상과 텍스트에 합리적인 기본값을 주어 최소 설정으로도 바로 쓸 수 있게 합니다.

사용하는 쪽에서는 다음과 같이 간결하게 작성할 수 있습니다.

```qml
Row {
    spacing: 8

    StatusBadge {
        label: "온라인"
        dotColor: "#10b981"
        backgroundColor: "#ecfdf5"
        textColor: "#065f46"
    }

    StatusBadge {
        label: "점검 중"
        dotColor: "#f59e0b"
        backgroundColor: "#fffbeb"
        textColor: "#92400e"
    }
}
```

---

## 6.2 `property alias`, `required property`, 시그널 공개

컴포넌트 내부의 자식 아이템 프로퍼티를 외부로 노출하거나, 필수 값을 컴파일·로드 시점에 강제해야 할 때 다음 기능들을 활용합니다.

### `property alias`로 내부 프로퍼티 위임하기

`property alias`는 새로운 저장 공간을 만들지 않고 내부 자식의 프로퍼티를 직접 가리키는 별칭을 생성합니다.

```qml
// LabeledCard.qml
import QtQuick
import QtQuick.Layouts

Rectangle {
    id: root

    property alias title: titleText.text
    property alias value: valueText.text
    property alias valueColor: valueText.color
    default property alias content: bodySlot.data

    implicitWidth: 200
    implicitHeight: layout.implicitHeight + 28
    radius: 10
    color: "#ffffff"
    border.color: "#e2e8f0"

    ColumnLayout {
        id: layout
        anchors.fill: parent
        anchors.margins: 14
        spacing: 6

        Text {
            id: titleText
            text: "지표 이름"
            font.pixelSize: 13
            color: "#64748b"
        }

        Text {
            id: valueText
            text: "0"
            font.pixelSize: 24
            font.bold: true
            color: "#0f172a"
        }

        ColumnLayout {
            id: bodySlot
            Layout.fillWidth: true
            spacing: 4
        }
    }
}
```

여기서 `default property alias content: bodySlot.data`는 매우 강력한 기법입니다. `default`로 지정하면 사용자가 `LabeledCard { ... }` 내부에 일반 자식 아이템을 직접 넣었을 때 자동으로 `bodySlot` 안에 배치됩니다.

```qml
LabeledCard {
    title: "CPU 사용률"
    value: "42%"
    valueColor: "#2563eb"

    Text {
        text: "이전 5분 평균: 39%"
        font.pixelSize: 11
        color: "#94a3b8"
    }
}
```

> **참고**: `property alias`는 반드시 같은 QML 파일 내부에 선언된 객체의 프로퍼티를 가리켜야 하며, `alias` 대상이 되는 프로퍼티에 표현식(`titleText.text + "!"`)을 넣을 수는 없습니다. 단순 매핑에만 사용합니다.

### `required property`로 필수 값 강제하기

Qt 6에서는 `required property`를 사용해 컴포넌트 생성 시 반드시 지정해야 하는 프로퍼티를 선언할 수 있습니다. 빠뜨리면 런타임에 즉시 에러가 발생하므로 `undefined`나 빈 문자열 버그를 조기에 발견할 수 있습니다.

```qml
// ActionButton.qml
import QtQuick
import QtQuick.Controls

Button {
    id: root
    required property string actionName
    signal triggered(string name)

    text: root.actionName
    onClicked: root.triggered(root.actionName)
}
```

`ActionButton { }`처럼 `actionName`을 생략하면 QML 엔진이 `Required property actionName was not initialized` 오류를 보고합니다.

### 인라인 컴포넌트 (`component`)

한 파일 안에서만 짧게 반복되는 작은 하위 컴포넌트라면 굳이 별도 `.qml` 파일을 만들지 않고 **`component`** 키워드로 인라인 컴포넌트를 선언할 수 있습니다.

```qml
import QtQuick
import QtQuick.Layouts

ColumnLayout {
    spacing: 8

    component MetricRow: RowLayout {
        required property string label
        required property string value
        Layout.fillWidth: true

        Text { text: label; color: "#475569"; Layout.fillWidth: true }
        Text { text: value; font.bold: true; color: "#0f172a" }
    }

    MetricRow { label: "메모리"; value: "8.2 GB / 16 GB" }
    MetricRow { label: "디스크"; value: "124 GB / 512 GB" }
    MetricRow { label: "네트워크"; value: "42 Mbps" }
}
```

---

## 6.3 싱글톤(`pragma Singleton`)으로 전역 상태·토큰 관리

색상 팔레트, 여백 단위, 폰트 크기 같은 디자인 토큰이나 앱 전반의 공통 상수를 여러 컴포넌트에서 공유할 때는 **싱글톤(Singleton)**이 가장 깔끔한 해법입니다.

파일 맨 위에 `pragma Singleton`을 선언하면 해당 타입은 인스턴스가 단 하나만 생성되며, 모든 파일에서 `Theme.primaryColor`처럼 타입 이름으로 직접 접근할 수 있습니다.

```qml
// Theme.qml
pragma Singleton
import QtQuick

QtObject {
    id: root

    property bool darkMode: false

    readonly property color background: darkMode ? "#0f172a" : "#f8fafc"
    readonly property color surface: darkMode ? "#1e293b" : "#ffffff"
    readonly property color border: darkMode ? "#334155" : "#e2e8f0"
    readonly property color textPrimary: darkMode ? "#f8fafc" : "#0f172a"
    readonly property color textSecondary: darkMode ? "#94a3b8" : "#64748b"
    readonly property color accent: darkMode ? "#60a5fa" : "#2563eb"

    readonly property int spacingSm: 6
    readonly property int spacingMd: 12
    readonly property int spacingLg: 20
    readonly property int radiusMd: 8

    function toggleDarkMode() {
        darkMode = !darkMode
    }
}
```

시각적 요소가 없는 싱글톤은 `Item` 대신 가벼운 **`QtObject`**를 루트로 사용하는 것이 메모리와 성능 면에서 유리합니다.

> **주의**: Qt 6에서 `pragma Singleton` 파일은 반드시 모듈에 등록되어 있어야 합니다(`qt_add_qml_module`의 `QT_QML_SINGLETON_TYPE` 속성 또는 `qmldir`의 `singleton` 키워드). 등록하지 않고 일반 `.qml`처럼 참조하면 `Theme is not a singleton` 오류가 발생합니다.

---

## 6.4 QML 모듈과 `qt_add_qml_module` (Qt 6 CMake)

프로젝트 규모가 커지면 `components/`, `views/`, `styles/`처럼 디렉터리를 나누고 각 영역을 **QML 모듈**로 묶어야 합니다. Qt 6에서는 수동으로 `qmldir` 파일을 작성하는 대신 CMake의 **`qt_add_qml_module`**을 사용하면 `qmldir`, 타입 정보(`qmltypes`), 리소스 번들(`qrc`), AOT 컴파일까지 자동으로 처리됩니다.

### `qmldir`의 역할 이해하기

CMake가 자동으로 생성해 주는 `qmldir` 파일의 구조는 다음과 같습니다.

```text
module MyApp.UI
typeinfo MyAppUI.qmltypes
prefer :/qt/qml/MyApp/UI/
StatusBadge 1.0 StatusBadge.qml
LabeledCard 1.0 LabeledCard.qml
singleton Theme 1.0 Theme.qml
```

- `module`: `import MyApp.UI`로 불러올 모듈 URI
- `singleton`: 해당 QML 파일을 싱글톤 타입으로 등록
- `prefer`: QML 엔진이 파일 시스템 대신 리소스(`qrc`)를 우선 검색하도록 지정

### 실전 CMake 프로젝트 구성

다음은 실행 파일 타깃과 별도의 재사용 UI 모듈(`MyApp.UI`)을 함께 정의하는 현대적인 Qt 6 CMake 예시입니다.

```cmake
cmake_minimum_required(VERSION 3.21)
project(ModularApp VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 REQUIRED COMPONENTS Quick QuickControls2)
qt_standard_project_setup(REQUIRES 6.5)

# 싱글톤으로 등록할 QML 파일 속성 지정
set_source_files_properties(ui/Theme.qml
    PROPERTIES QT_QML_SINGLETON_TYPE TRUE
)

# 재사용 UI 모듈 정의
qt_add_library(MyAppUI STATIC)
qt_add_qml_module(MyAppUI
    URI MyApp.UI
    VERSION 1.0
    RESOURCE_PREFIX /qt/qml
    QML_FILES
        ui/Theme.qml
        ui/StatusBadge.qml
        ui/LabeledCard.qml
)

# 메인 앱 타깃
qt_add_executable(appModularApp main.cpp)
qt_add_qml_module(appModularApp
    URI ModularApp
    VERSION 1.0
    QML_FILES
        Main.qml
)

target_link_libraries(appModularApp
    PRIVATE Qt6::Quick Qt6::QuickControls2 MyAppUIplugin
)
```

> **참고**: `STATIC` 라이브러리로 `qt_add_qml_module`을 생성할 때는 정적 링크 시 플러그인이 누락되지 않도록 `MyAppUIplugin` 타깃을 링크하는 것이 Qt 6의 권장 패턴입니다(CMake 3.21+, Qt 6.5+ 기준).

이제 `Main.qml`에서는 모듈 이름으로 깔끔하게 `import`해 사용할 수 있습니다.

```qml
import QtQuick
import QtQuick.Controls
import MyApp.UI

ApplicationWindow {
    width: 480
    height: 300
    visible: true
    color: Theme.background
    title: "모듈화된 Qt Quick 앱"

    Column {
        anchors.centerIn: parent
        spacing: Theme.spacingMd

        LabeledCard {
            title: "현재 테마"
            value: Theme.darkMode ? "다크 모드" : "라이트 모드"
            color: Theme.surface
            border.color: Theme.border
            valueColor: Theme.accent
        }

        Button {
            text: "테마 전환"
            onClicked: Theme.toggleDarkMode()
        }
    }
}
```

### 디렉터리 구조와 모듈 설계 팁

| 계층 | 권장 모듈 예시 | 포함 내용 |
| --- | --- | --- |
| 디자인 토큰 | `App.Theme` | `Theme.qml` (싱글톤), 색상·타이포·여백 상수 |
| 공용 컴포넌트 | `App.Components` | `StatusBadge`, `LabeledCard`, `AppButton` |
| 화면(페이지) | `App.Views` | `DashboardView`, `SettingsView`, `DetailView` |
| 앱 진입점 | `App` | `Main.qml` 및 앱 수준 라우팅 |

컴포넌트 간 의존성은 항상 **단방향**(Views → Components → Theme)으로 유지하면 순환 참조 없이 확장하기 쉬운 구조를 만들 수 있습니다.

---

## 요약

- QML에서는 대문자로 시작하는 `.qml` 파일 자체가 재사용 가능한 타입이 됩니다. 루트에 `id: root`를 두고 `implicitWidth`/`implicitHeight`를 제공해 레이아웃 친화적으로 설계합니다.
- `property alias`는 내부 자식 프로퍼티를 복사 없이 외부에 노출하며, `default property alias`를 활용하면 컨테이너 컴포넌트 안에 자식을 자연스럽게 감쌀 수 있습니다.
- `required property`로 필수 입력값을 강제하고, 파일 내부에서만 쓰는 작은 하위 컴포넌트는 `component` 키워드로 인라인 선언할 수 있습니다.
- `pragma Singleton`과 `QtObject`를 조합해 전역 디자인 토큰(`Theme.qml`)을 만들면 바인딩을 통해 앱 전체 테마가 즉시 반응합니다.
- Qt 6에서는 수동 `qmldir` 대신 CMake `qt_add_qml_module`과 `QT_QML_SINGLETON_TYPE` 속성을 사용해 타입 안전하고 배포하기 쉬운 모듈을 구성합니다.

---

## 연습문제

1. **커스텀 배지 확장**: 본문의 `StatusBadge.qml`에 `bool clickable: false` 프로퍼티와 `signal clicked()`를 추가하고, `clickable`이 `true`일 때만 클릭 가능하며 커서가 `Qt.PointingHandCursor`로 바뀌도록 확장해 보세요.
2. **필수 프로퍼티 검증**: `required property string title`과 `required property string subtitle`을 갖는 `SectionHeader.qml`을 작성한 뒤, 프로퍼티 하나를 빼고 인스턴스화했을 때 발생하는 런타임 오류 메시지를 확인해 보세요.
3. **`default property` 활용**: 테두리, 둥근 모서리, 상단 제목 바를 갖춘 `PanelCard.qml`을 만들고 `default property alias`로 임의의 자식 컨트롤(`Button`, `Slider`, `Text` 등)을 본문 영역에 넣을 수 있도록 구현해 보세요.
4. **싱글톤 간격·폰트 토큰**: `Theme.qml`에 `fontSizeSm`, `fontSizeMd`, `fontSizeLg`와 `spacingSm`, `spacingMd`, `spacingLg`를 추가해 두 개 이상의 서로 다른 `.qml` 컴포넌트에서 공통으로 참조해 보세요.
5. **모듈 설계**: 가상의 "메모 앱"을 가정해 `App.Theme`, `App.Components`, `App.Views`로 나누는 디렉터리 구조와 `qt_add_qml_module` CMake 스니펫을 작성하세요.

---

📖 [◀ 이전: 5장. 앵커와 레이아웃 시스템](ch05-앵커와레이아웃시스템.md) | [목차](00-목차.md) | [다음: 7장. Qt Quick Controls 2 핵심 위젯 ▶](ch07-QtQuickControls2핵심위젯.md)
