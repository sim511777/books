# 3장. QML 기본 문법과 타입 시스템

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 프로퍼티 바인딩과 반응형 상태 ▶](ch04-프로퍼티바인딩과반응형상태.md)

---

2장에서 첫 Qt Quick 앱을 성공적으로 실행했습니다. 이제 QML 코드를 자유롭게 읽고 작성할 수 있도록 언어의 기본 문법과 타입 시스템을 체계적으로 익힐 차례입니다.

QML은 겉보기에 JSON과 비슷하지만, **강타입 프로퍼티**, **부모-자식 객체 트리**, **시그널과 핸들러**, 그리고 **JavaScript 표현식**이 결합된 본격적인 UI 언어입니다. 이 장에서는 QML 문서의 구조, 기본 값 타입, 핵심 시각 요소(`Item`, `Rectangle`, `Text`, `Image`), 커스텀 프로퍼티·시그널, 그리고 실무에서 자주 쓰는 JavaScript 활용 규칙을 살펴봅니다.

---

## 3.1 QML 문서의 구조

모든 `.qml` 파일은 크게 **임포트 영역**과 **단일 루트 객체 선언**으로 구성됩니다. 하나의 QML 파일에는 반드시 최상위 루트 객체가 **딱 하나**만 있어야 합니다.

```qml
// 1. 프라그마 (선택 사항: 컴파일러/바인딩 동작 제어)
pragma ComponentBehavior: Bound

// 2. import 문
import QtQuick
import QtQuick.Controls

// 3. 단일 루트 객체
Rectangle {
    id: root
    width: 320
    height: 180
    color: "#f8fafc"

    // 자식 객체
    Text {
        id: titleLabel
        anchors.centerIn: parent
        text: "QML 기본 구조"
        font.pixelSize: 20
        color: "#0f172a"
    }
}
```

### 핵심 문법 규칙

1. **타입 이름은 대문자, 프로퍼티 이름은 소문자**: `Rectangle`, `Text`처럼 QML 타입 이름은 대문자로 시작하며(PascalCase), `width`, `color`, `anchors` 같은 프로퍼티와 `id` 이름은 소문자로 시작합니다(camelCase).
2. **`id`는 고유 식별자(문자열 아님)**: `id: titleLabel`처럼 따옴표 없이 적습니다. `id`는 해당 `.qml` 파일의 컴포넌트 스코프 안에서 객체를 참조할 때 쓰이며, 런타임에 문자열로 바꾸거나 덮어쓸 수 없는 특별한 키워드입니다.
3. **세미콜론(`;`) 생략 가능**: 줄바꿈으로 속성을 구분하므로 보통 세미콜론을 쓰지 않습니다. 같은 줄에 여러 속성을 쓸 때만 `width: 100; height: 50`처럼 세미콜론으로 구분합니다.
4. **주석**: C++/JavaScript와 동일하게 한 줄 주석 `//`과 여러 줄 주석 `/* ... */`을 사용합니다.
5. **그룹드 프로퍼티(Grouped Properties)**: `font.pixelSize: 20`과 `font.bold: true`는 점 표기법으로 쓸 수도 있고, 블록 형태로 묶어 쓸 수도 있습니다.

```qml
Text {
    text: "그룹드 프로퍼티 예시"
    font {
        pixelSize: 20
        bold: true
        family: "Pretendard"
    }
}
```

> **참고**: `id`는 같은 `.qml` 파일 안에서는 어떤 중첩 깊이에 있더라도 직접 참조할 수 있습니다. 하지만 실무에서는 가독성과 재사용성을 위해 최상위 루트 객체에 `id: root`를 붙이는 관례를 널리 사용합니다.

---

## 3.2 핵심 기본 타입과 값 타입

QML은 정적 타입 기반의 프로퍼티 시스템을 갖추고 있어, C++ 타입과 자연스럽게 매핑되며 QML 컴파일러가 타입 오류를 미리 검출할 수 있습니다.

| QML 타입 | 설명 | 예시 값 | 대응하는 C++ 타입 |
| :--- | :--- | :--- | :--- |
| `int` | 부호 있는 정수 | `42`, `-7` | `int` |
| `double` / `real` | 배정밀도 부동소수점 실수 | `3.14`, `0.5` | `double` |
| `bool` | 불리언 참/거짓 | `true`, `false` | `bool` |
| `string` | UTF-16 문자열 | `"Qt 6"`, `` `값: ${x}` `` | `QString` |
| `color` | ARGB/RGB 색상 | `"#2563eb"`, `"#80ff0000"`, `"tomato"`, `Qt.rgba(0.1, 0.2, 0.8, 1)` | `QColor` |
| `url` | 리소스/파일/웹 경로 | `"images/logo.png"`, `"https://example.com"` | `QUrl` |
| `date` | 날짜·시간 객체 | `new Date()` | `QDateTime` |
| `point` | 2D 좌표 `(x, y)` | `Qt.point(10, 20)` | `QPointF` |
| `size` | 크기 `(width, height)` | `Qt.size(640, 480)` | `QSizeF` |
| `rect` | 사각형 `(x, y, width, height)` | `Qt.rect(0, 0, 100, 50)` | `QRectF` |
| `var` | 동적 타입(객체, 배열, 함수 등) | `[1, 2, 3]`, `{ a: 1, b: "ok" }` | `QVariant` |
| `list<Type>` | 특정 타입 객체의 리스트 | `list<Item>` | `QQmlListProperty<T>` |
| `enumeration` | 열거형 값 | `Text.AlignHCenter`, `Image.PreserveAspectFit` | C++ `enum` |

### `color`와 `var` 사용 시 주의점

- **`color` 투명도 표기**: 16진수 8자리를 쓸 때 QML(Qt)은 CSS와 달리 **`#AARRGGBB`** 순서입니다! 즉 `"#80ff0000"`은 반투명(50%) 빨간색입니다. 헷갈린다면 `Qt.rgba(r, g, b, a)` 또는 `Qt.alpha("#ff0000", 0.5)`(Qt 6.2+)를 쓰는 것이 훨씬 명확합니다.
- **`var` 남용 자제**: `var`는 JS 배열이나 딕셔너리처럼 구조가 동적인 값을 담을 때 편리하지만, 가능하면 `int`, `string`, `bool`처럼 구체적인 타입을 명시하세요. `qmllint`가 오타를 잡고 `qmlcachegen`이 AOT 컴파일을 수행하는 데 큰 도움이 됩니다.

---

## 3.3 필수 시각 요소: `Item`, `Rectangle`, `Text`, `Image`

Qt Quick의 거의 모든 시각적 UI 요소는 **`Item`**을 상속합니다. 이 네 가지 타입만 정확히 이해해도 대부분의 화면 구성을 직접 만들 수 있습니다.

### 1) `Item` — 모든 시각 요소의 기본 뼈대

`Item` 자체는 화면에 아무것도 그리지 않는 투명한 컨테이너입니다. 하지만 좌표(`x`, `y`), 크기(`width`, `height`), 겹침 순서(`z`), 투명도(`opacity`), 회전(`rotation`), 확대/축소(`scale`), 클리핑(`clip`), 가시성(`visible`), 활성화(`enabled`) 같은 공통 기하 속성을 모두 제공합니다.

- **`z`**: 형제 객체끼리의 그리기 순서입니다. 기본값은 `0`이며, 값이 클수록 앞쪽(위쪽)에 그려집니다.
- **`clip`**: 기본값은 `false`입니다. `true`로 설정하면 자식 요소가 부모의 `width × height` 영역 밖으로 삐져나오지 않도록 잘라냅니다. 단, 과도한 클리핑은 씬 그래프 배칭 효율을 떨어뜨릴 수 있으므로 필요한 곳에만 켭니다.
- **`opacity` vs `visible`**: `opacity: 0`이면 눈에만 보이지 않고 여전히 렌더링·마우스 입력 대상이 될 수 있지만, `visible: false`이면 렌더링과 입력 처리에서 완전히 제외됩니다.

### 2) `Rectangle` — 배경, 카드, 테두리, 그라디언트

`Rectangle`은 `Item`에 채우기 색상(`color`), 테두리(`border`), 둥근 모서리(`radius`), 그라디언트(`gradient`)를 더한 가장 자주 쓰이는 기본 도형입니다.

```qml
Rectangle {
    width: 240
    height: 110
    radius: 12
    border.width: 2
    border.color: "#cbd5e1"

    gradient: Gradient {
        orientation: Gradient.Horizontal
        GradientStop { position: 0.0; color: "#eff6ff" }
        GradientStop { position: 1.0; color: "#dbeafe" }
    }
}
```

> **참고**: `Rectangle`에 `color`와 `gradient`를 동시에 지정하면 `gradient`가 우선 적용됩니다. 배경이 투명한 테두리 상자를 만들고 싶다면 `color: "transparent"`로 지정합니다.

### 3) `Text` — 문자열 렌더링과 줄 바꿈/말줄임

`Text`는 폰트, 정렬, 줄 바꿈, 말줄임표(`...`), 리치 텍스트(간단한 HTML 마크업)를 지원합니다.

```qml
Text {
    width: 220
    text: "긴 제목은 지정된 너비를 넘어가면 자동으로 말줄임표로 표시됩니다."
    font.pixelSize: 15
    font.weight: Font.DemiBold
    color: "#1e293b"
    elide: Text.ElideRight
    maximumLineCount: 1
    horizontalAlignment: Text.AlignLeft
    verticalAlignment: Text.AlignVCenter
}
```

| 주요 프로퍼티 | 대표 값 | 동작 |
| :--- | :--- | :--- |
| `wrapMode` | `Text.NoWrap`, `Text.WordWrap`, `Text.Wrap` | 줄 바꿈 방식 (`width`가 지정되어 있어야 동작) |
| `elide` | `Text.ElideNone`, `Text.ElideRight`, `Text.ElideMiddle` | 영역을 넘칠 때 `...` 말줄임 처리 |
| `textFormat` | `Text.PlainText`, `Text.RichText`, `Text.StyledText` | 일반 텍스트 또는 HTML/스타일 해석 (성능과 보안상 `PlainText` 권장) |
| `font.pixelSize` / `pointSize` | 정수/실수 | 해상도 독립성이 필요하면 `pointSize`, 픽셀 정밀 제어는 `pixelSize` |

### 4) `Image` — 이미지 로딩과 비율 유지

`Image`는 로컬 파일, Qt 리소스(`qrc:` / 모듈 상대 경로), 또는 네트워크 URL에서 이미지를 불러옵니다.

```qml
Image {
    width: 160
    height: 120
    source: "assets/device.png"
    fillMode: Image.PreserveAspectFit
    asynchronous: true
    mipmap: true

    Text {
        anchors.centerIn: parent
        visible: parent.status === Image.Error
        text: "이미지를 불러올 수 없습니다."
        color: "#dc2626"
        font.pixelSize: 12
    }
}
```

| `fillMode` 값 | 설명 |
| :--- | :--- |
| `Image.Stretch` | (기본값) 비율을 무시하고 `width × height`에 억지로 맞춤 |
| `Image.PreserveAspectFit` | 원본 비율을 유지하면서 영역 안에 모두 들어오도록 축소/확대 |
| `Image.PreserveAspectCrop` | 원본 비율을 유지하면서 영역을 가득 채우고 남는 부분은 잘라냄 |
| `Image.Tile` | 원본 크기로 바둑판처럼 반복 채움 |

큰 이미지를 많이 보여 줄 때는 **`asynchronous: true`**로 UI 스레드 차단을 막고, **`sourceSize`**를 실제 표시 크기에 맞게 지정하면 디코딩 메모리 사용량을 크게 줄일 수 있습니다.

---

## 3.4 커스텀 프로퍼티, 시그널과 핸들러

QML 객체는 내장 프로퍼티와 시그널 외에 개발자가 직접 **사용자 정의 프로퍼티**, **커스텀 시그널**, **함수**를 선언할 수 있습니다.

### 커스텀 프로퍼티와 자동 변경 시그널

```qml
Item {
    id: sensor
    property string sensorName: "CPU 온도"
    property double temperature: 42.5
    property bool warning: temperature >= 70.0

    // temperature 값이 바뀔 때마다 QML이 자동으로 호출하는 핸들러
    onTemperatureChanged: {
        console.log(`${sensorName} 변경됨: ${temperature} °C`)
    }
}
```

모든 프로퍼티 `foo`에는 QML 엔진이 자동으로 **`fooChanged`** 시그널을 생성하며, 이에 대응하는 핸들러 이름은 **`onFooChanged`**(첫 글자 대문자)입니다.

### 커스텀 시그널과 `Connections`

객체 내부에서 발생한 이벤트를 외부(부모 컴포넌트 등)로 알리고 싶을 때 `signal`을 선언합니다.

```qml
Rectangle {
    id: actionCard
    width: 200
    height: 80
    radius: 10
    color: "#e2e8f0"

    // 타입이 명시된 커스텀 시그널
    signal activated(string label, int code)

    TapHandler {
        onTapped: actionCard.activated("온도 센서", 200)
    }

    // 같은 객체 내부에서 처리할 때는 on<Signal> 사용
    onActivated: (label, code) => {
        console.log(`카드 활성화: ${label} (코드: ${code})`)
    }
}
```

만약 시그널을 발생시키는 객체 **바깥의 별도 객체**에서 시그널을 수신해야 한다면 **`Connections`** 타입을 사용합니다.

```qml
Connections {
    target: actionCard
    function onActivated(label, code) {
        statusText.text = `${label} 응답: ${code}`
    }
}
```

> **참고**: Qt 6에서는 `onActivated: (label, code) => { ... }`처럼 화살표 함수 구문으로 매개변수 이름을 명시하는 것이 표준입니다. `Connections` 내부에서는 `function onActivated(...)` 구문을 사용해야 암묵적 인자 주입 경고(`qmllint`)를 피할 수 있습니다.

---

## 3.5 QML 안의 JavaScript 표현식과 문법 규칙

QML은 ECMAScript 기반의 JavaScript 엔진을 내장하고 있어, 프로퍼티 바인딩 식, 시그널 핸들러, 그리고 커스텀 `function` 내부에서 JavaScript를 사용할 수 있습니다.

### 인라인 함수와 타입 어노테이션

Qt 6에서는 QML 안의 함수에도 매개변수와 반환 타입을 명시하는 것이 좋습니다. 타입을 적으면 `qmlcachegen`이 JavaScript를 거치지 않고 C++ 네이티브 코드로 컴파일할 수 있기 때문입니다.

```qml
Item {
    function formatTemp(value: real): string {
        return `${value.toFixed(1)} °C`
    }

    function statusColor(value: real): color {
        if (value >= 80.0) return "#dc2626"
        if (value >= 60.0) return "#d97706"
        return "#16a34a"
    }
}
```

### 스코프와 디버깅 로깅

- **`id` vs `parent`**: `parent`는 바로 위 시각적 부모 객체만 가리키지만, `id`는 같은 `.qml` 파일 안의 어떤 객체든 명확히 가리킵니다. 중첩 구조에서는 `parent.parent.width`처럼 취약한 참조 대신 `root.width`를 사용하는 것이 훨씬 안전합니다.
- **콘솔 로깅**: 디버깅할 때는 `console.log()`, `console.warn()`, `console.error()`를 사용합니다. 출력은 Qt Creator의 Application Output 패널이나 실행 터미널에 표시됩니다.

---

## 3.6 종합 예제: 상태 표시 카드 컴포넌트

지금까지 배운 `Rectangle`, `Text`, 커스텀 프로퍼티, 커스텀 시그널, JavaScript 타입 어노테이션을 하나로 합쳐 재사용 가능한 상태 표시 카드를 만들어 보겠습니다.

```qml
// StatusCard.qml (또는 Main.qml 내부에서 직접 테스트)
import QtQuick

Rectangle {
    id: root
    width: 280
    height: 112
    radius: 14
    color: "#ffffff"
    border.width: 1
    border.color: "#cbd5e1"

    // 커스텀 프로퍼티
    property string title: "CPU 온도"
    property double value: 48.3
    property string unit: "°C"
    property double warningThreshold: 70.0
    property double criticalThreshold: 85.0

    // 커스텀 시그널
    signal clicked(string cardTitle, double currentValue)

    function levelColor(v: double): color {
        if (v >= root.criticalThreshold) return "#dc2626"
        if (v >= root.warningThreshold) return "#d97706"
        return "#16a34a"
    }

    function levelText(v: double): string {
        if (v >= root.criticalThreshold) return "위험"
        if (v >= root.warningThreshold) return "주의"
        return "정상"
    }

    // 왼쪽 상태 막대
    Rectangle {
        width: 6
        anchors {
            left: parent.left
            top: parent.top
            bottom: parent.bottom
            margins: 12
        }
        radius: 3
        color: root.levelColor(root.value)
    }

    Column {
        anchors {
            left: parent.left
            leftMargin: 30
            verticalCenter: parent.verticalCenter
            right: badge.left
            rightMargin: 12
        }
        spacing: 6

        Text {
            text: root.title
            font.pixelSize: 14
            color: "#64748b"
        }

        Text {
            text: `${root.value.toFixed(1)} ${root.unit}`
            font.pixelSize: 28
            font.bold: true
            color: "#0f172a"
        }
    }

    // 오른쪽 상태 배지
    Rectangle {
        id: badge
        width: 62
        height: 28
        radius: 14
        color: Qt.alpha(root.levelColor(root.value), 0.14)
        anchors {
            right: parent.right
            rightMargin: 16
            verticalCenter: parent.verticalCenter
        }

        Text {
            anchors.centerIn: parent
            text: root.levelText(root.value)
            font.pixelSize: 13
            font.bold: true
            color: root.levelColor(root.value)
        }
    }

    TapHandler {
        onTapped: root.clicked(root.title, root.value)
    }
}
```

이 예제는 단 하나의 외부 의존성(`import QtQuick`)만 사용하면서도, `value` 값이 바뀔 때마다 왼쪽 상태 막대, 큰 숫자, 그리고 오른쪽 배지의 배경색과 글자가 한꺼번에 갱신됩니다. 카드를 탭하면 `clicked` 시그널이 발생해 상위 화면에서 상세 창을 열거나 로그를 남길 수 있습니다.

---

## 요약

- QML 문서는 `import` 영역과 **단일 루트 객체**로 이루어지며, 타입은 대문자, 프로퍼티와 `id`는 소문자로 작성합니다.
- QML은 `int`, `double`/`real`, `bool`, `string`, `color`, `url`, `var`, `list<T>`, 열거형 등 C++과 매핑되는 정적 타입 시스템을 제공합니다.
- `Item`은 모든 시각 요소의 기본 클래스이며, `Rectangle`(배경/테두리/그라디언트), `Text`(정렬/줄 바꿈/말줄임), `Image`(비율 유지/비동기 로딩)가 핵심 UI 요소입니다.
- 커스텀 `property`를 선언하면 `on<Property>Changed` 핸들러가 자동 생성되며, `signal`과 `Connections`로 컴포넌트 간 이벤트를 주고받을 수 있습니다.
- Qt 6에서는 함수에 타입 어노테이션(`function f(x: real): string`)을 붙이고 `onSignal: (arg) => {}` 구문을 사용해 정적 분석과 AOT 컴파일 효율을 높이는 것이 권장됩니다.

---

## 연습문제

1. QML에서 `color` 프로퍼티를 8자리 16진수로 지정할 때의 채널 순서(`#AARRGGBB`)를 설명하고, 완전 불투명한 파란색과 50% 투명한 초록색을 각각 16진수와 `Qt.rgba()`로 표현해 보세요.
2. `Image`의 `fillMode` 중 `Stretch`, `PreserveAspectFit`, `PreserveAspectCrop`의 차이를 16:9 원본 이미지를 1:1 정사각형 영역에 넣는 상황으로 설명해 보세요.
3. 3.6절의 `StatusCard` 예제에 `subtitle` 프로퍼티를 추가하고, `subtitle`이 비어 있을 때는 화면에 표시되지 않도록(`visible`) 수정해 보세요.
4. `Rectangle` 안에 `TapHandler`를 넣어 클릭할 때마다 커스텀 시그널 `countReached(int current)`를 발생시키고, 바깥쪽 `Connections` 객체가 이를 받아 `console.log()`로 출력하는 예제를 작성해 보세요.
5. `var` 프로퍼티 대신 구체적인 기본 타입(`int`, `double`, `string`, `bool`)과 함수 타입 어노테이션을 사용하는 것이 Qt 6에서 왜 권장되는지 `qmllint`와 `qmlcachegen` 관점에서 설명해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 프로퍼티 바인딩과 반응형 상태 ▶](ch04-프로퍼티바인딩과반응형상태.md)
