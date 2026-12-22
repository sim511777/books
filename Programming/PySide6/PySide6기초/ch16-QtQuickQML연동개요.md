# 16장. Qt Quick/QML과 PySide6 연동 개요

📖 [◀ 이전: 15장. Qt Designer와 .ui 파일 활용](ch15-QtDesigner와ui파일.md) | [목차](00-목차.md) | [다음: 17장. 테스트, 디버깅과 실행 파일 패키징 ▶](ch17-테스트디버깅과패키징.md)

---

지금까지 1~15장에서는 **Qt Widgets**를 중심으로 데스크톱 GUI를 구축해 왔습니다. 버튼, 표, 메뉴, 툴바, 도크 위젯처럼 전통적인 데스크톱 업무 앱에 최적화된 도구들입니다. 하지만 최근에는 부드러운 애니메이션, 터치·제스처 친화적 인터페이스, 현대적인 카드형 대시보드, 임베디드 터치스크린 UI를 요구하는 경우가 늘어나고 있습니다.

Qt는 이러한 요구를 위해 **Qt Quick**과 선언형 UI 언어인 **QML(Qt Modeling Language)**을 제공합니다. 이 장에서는 Qt Widgets와 Qt Quick/QML의 차이점을 짚어 보고, `QQmlApplicationEngine`으로 QML 화면을 띄우는 방법과 `QObject`·`@Property`·`@Slot`·`@QmlElement`를 활용해 Python 백엔드와 QML 프런트엔드를 연결하는 핵심 패턴을 맛봅니다.

---

## 16.1 Qt Widgets vs Qt Quick/QML

PySide6는 Qt Widgets와 Qt Quick을 모두 지원합니다. 두 기술은 대체 관계가 아니라 **용도에 따라 선택하는 상호 보완 관계**입니다.

| 비교 항목 | Qt Widgets | Qt Quick / QML |
| --- | --- | --- |
| UI 정의 방식 | 명령형 Python 코드 또는 `.ui`(XML) | 선언형 QML + JavaScript 표현식 |
| 렌더링 백엔드 | 주로 CPU 기반(OS 네이티브 스타일) | GPU 하드웨어 가속(Qt Scene Graph) |
| 강점 | 복잡한 폼, `QTableView`, 도크, 메뉴, 사내 업무 도구 | 애니메이션, 트랜지션, 터치 UI, 현대적 시각 효과 |
| 학습 곡선 | Python 개발자에게 직관적 | QML 문법과 바인딩 모델 추가 학습 필요 |
| 생태계 | 성숙하고 레퍼런스가 풍부함 | 모바일/임베디드/모던 데스크톱 앱에 강점 |
| 실행 클래스 | `QApplication` + `QMainWindow` | `QGuiApplication` + `QQmlApplicationEngine` |

> **참고**: `QChart`나 Matplotlib/PyQtGraph 같은 기존 Qt Widgets 기반 구성 요소를 함께 사용해야 한다면 `QGuiApplication` 대신 `QApplication`을 사용해야 합니다. 순수 QML 앱이라면 더 가벼운 `QGuiApplication`으로 충분합니다.

### 언제 QML을 선택하면 좋을까요?

- 화면 전환 애니메이션, 슬라이더 인터랙션, 반투명 글래스 효과 등 **시각적 완성도**가 중요할 때
- 키오스크, 차량용 인포테인먼트, 산업용 HMI처럼 **고정 해상도 터치스크린** UI를 만들 때
- 디자이너(UI)와 Python 개발자(비즈니스 로직)의 역할을 **파일 단위로 명확히 분리**하고 싶을 때

반대로 엑셀과 유사한 대용량 데이터 그리드, 복잡한 트리·도크 창, OS 네이티브 메뉴가 핵심이라면 지금까지 배운 **Qt Widgets**가 여전히 훨씬 생산적입니다.

---

## 16.2 첫 번째 QML 앱 실행하기

QML은 CSS·JSON과 닮은 선언형 문법을 사용합니다. 계층 구조로 컴포넌트를 선언하고, 프로퍼티끼리 **반응형 바인딩(Property Binding)**을 걸 수 있다는 것이 가장 큰 특징입니다.

### 16.2.1 `main.qml` 작성

프로젝트 폴더에 `main.qml` 파일을 만들고 다음과 같이 작성합니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

ApplicationWindow {
    id: root
    width: 480
    height: 300
    visible: true
    title: "PySide6 + QML 첫 앱"

    property int count: 0

    ColumnLayout {
        anchors.centerIn: parent
        spacing: 16

        Label {
            Layout.alignment: Qt.AlignHCenter
            text: `클릭 횟수: ${root.count}`
            font.pixelSize: 28
            font.bold: true
            color: root.count >= 5 ? "#D9480F" : "#1C7ED6"
        }

        RowLayout {
            Layout.alignment: Qt.AlignHCenter
            spacing: 12

            Button {
                text: "증가 (+1)"
                onClicked: root.count += 1
            }

            Button {
                text: "초기화"
                enabled: root.count > 0
                onClicked: root.count = 0
            }
        }
    }
}
```

위 코드에서 `text`, `color`, `enabled` 프로퍼티는 모두 `root.count`에 바인딩되어 있습니다. Python에서처럼 별도의 `update_ui()` 함수를 호출하지 않아도 `count` 값이 바뀔 때마다 QML 엔진이 의존하는 모든 UI 속성을 자동으로 다시 계산합니다.

> **참고**: Qt 6부터는 `import QtQuick 2.15`처럼 버전 번호를 붙이지 않고 `import QtQuick` 형태로 작성하는 것이 권장됩니다.

### 16.2.2 Python에서 `QQmlApplicationEngine`으로 로드하기

이제 같은 폴더에 `main.py`를 작성하여 QML 파일을 로드합니다.

```python
from pathlib import Path
import sys

from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine


def main() -> int:
    app = QGuiApplication(sys.argv)

    engine = QQmlApplicationEngine()
    qml_file = Path(__file__).resolve().parent / "main.qml"
    engine.load(qml_file)

    if not engine.rootObjects():
        print("QML 파일을 로드하지 못했습니다.", file=sys.stderr)
        return -1

    return app.exec()


if __name__ == "__main__":
    raise SystemExit(main())
```

`engine.load()`는 QML 문법 오류나 잘못된 경로가 있어도 예외를 던지지 않고 조용히 실패하는 경우가 많습니다. 따라서 `if not engine.rootObjects(): return -1` 검사를 항상 넣어 두어야 디버깅 시간을 크게 줄일 수 있습니다.

---

## 16.3 Python-QML 브리지: `QObject`, `@Property`, `@Slot`, `Signal`

실무에서는 UI만 QML로 만들고 파일 입출력, 네트워크, 데이터 분석, DB 작업 같은 핵심 로직은 Python으로 작성합니다. Python 객체를 QML에서 안전하게 사용하려면 다음 네 가지 요소를 조합합니다.

1. **`QObject` 상속**: Qt 메타 오브젝트 시스템에 편입되어야 QML 엔진이 객체의 속성과 메서드를 인식합니다.
2. **`Signal`**: Python에서 값이 바뀌거나 이벤트가 발생했음을 QML에 알립니다.
3. **`@Property`**: Python 속성(getter/setter)을 QML 프로퍼티로 노출합니다. `notify` 시그널을 연결하면 QML 바인딩이 자동으로 갱신됩니다.
4. **`@Slot`**: QML의 버튼 클릭 핸들러 등에서 호출할 수 있는 Python 메서드를 노출합니다.

### 16.3.1 백엔드 클래스 설계

단위 변환기 겸 상태 메시지를 관리하는 간단한 백엔드 클래스를 작성해 봅시다.

```python
from __future__ import annotations

from PySide6.QtCore import Property, QObject, Signal, Slot


class TemperatureBackend(QObject):
    celsiusChanged = Signal()
    statusChanged = Signal()

    def __init__(self, parent: QObject | None = None) -> None:
        super().__init__(parent)
        self._celsius: float = 20.0
        self._status: str = "적정 온도입니다."

    def _get_celsius(self) -> float:
        return self._celsius

    def _set_celsius(self, value: float) -> None:
        if self._celsius == value:
            return
        self._celsius = value
        self.celsiusChanged.emit()
        self._update_status()

    celsius = Property(
        float,
        _get_celsius,
        _set_celsius,
        notify=celsiusChanged,
    )

    def _get_fahrenheit(self) -> float:
        return round(self._celsius * 9.0 / 5.0 + 32.0, 1)

    fahrenheit = Property(
        float,
        _get_fahrenheit,
        notify=celsiusChanged,
    )

    def _get_status(self) -> str:
        return self._status

    status = Property(
        str,
        _get_status,
        notify=statusChanged,
    )

    def _update_status(self) -> None:
        if self._celsius <= 5.0:
            new_status = "춥습니다. 난방을 확인하세요."
        elif self._celsius >= 28.0:
            new_status = "덥습니다. 냉방을 권장합니다."
        else:
            new_status = "적정 온도입니다."

        if self._status != new_status:
            self._status = new_status
            self.statusChanged.emit()

    @Slot(float)
    def adjust(self, delta: float) -> None:
        """현재 섭씨 온도를 delta만큼 증감합니다."""
        self._set_celsius(round(self._celsius + delta, 1))

    @Slot(result=str)
    def summary(self) -> str:
        """QML로 문자열 반환값을 전달하는 슬롯 예시입니다."""
        return f"섭씨 {self._celsius:.1f}°C = 화씨 {self._get_fahrenheit():.1f}°F"
```

위 코드의 핵심 포인트는 두 가지입니다.

- `fahrenheit`는 별도의 setter 없이 `notify=celsiusChanged`만 공유합니다. 섭씨 온도가 바뀌면 화씨 온도 바인딩도 함께 갱신됩니다.
- `@Slot(float)`처럼 인자 타입을 명시하고, 반환값이 있다면 `@Slot(result=str)`처럼 반환 타입을 명시해야 QML/JavaScript 엔진과 정확하게 타입 변환이 이루어집니다.

### 16.3.2 QML에 Python 객체 노출하기: `setContextProperty` vs `@QmlElement`

Python 객체를 QML에 연결하는 방법은 크게 두 가지입니다.

#### 방법 A: `rootContext().setContextProperty()` (간단한 프로토타입)

가장 빠르게 시도할 수 있는 방법입니다. 엔진의 루트 컨텍스트에 이름으로 객체를 주입합니다.

```python
from pathlib import Path
import sys

from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine

from backend import TemperatureBackend


def main() -> int:
    app = QGuiApplication(sys.argv)
    backend = TemperatureBackend()

    engine = QQmlApplicationEngine()
    engine.rootContext().setContextProperty("backend", backend)

    qml_file = Path(__file__).resolve().parent / "temperature.qml"
    engine.load(qml_file)

    if not engine.rootObjects():
        return -1

    return app.exec()


if __name__ == "__main__":
    raise SystemExit(main())
```

> **주의**: `backend = TemperatureBackend()`를 지역 변수로 유지하고 있기 때문에 이벤트 루프가 끝날 때까지 가비지 컬렉션되지 않습니다. 만약 `engine.rootContext().setContextProperty("backend", TemperatureBackend())`처럼 바로 넘기면 Python 쪽 참조가 사라져 런타임 오류나 크래시가 발생할 수 있습니다.

#### 방법 B: `@QmlElement` (Qt 6 권장 방식)

규모가 커지면 전역 컨텍스트 이름이 충돌하기 쉽고, QML 에디터가 타입을 정적으로 추론하지 못합니다. Qt 6에서는 `QML_IMPORT_NAME`과 `@QmlElement` 데코레이터로 Python 클래스를 정식 QML 타입으로 등록하는 방식을 권장합니다.

```python
from PySide6.QtCore import Property, QObject, Signal, Slot
from PySide6.QtQml import QmlElement

QML_IMPORT_NAME = "App.Backend"
QML_IMPORT_MAJOR_VERSION = 1


@QmlElement
class TemperatureController(QObject):
    celsiusChanged = Signal()

    def __init__(self, parent: QObject | None = None) -> None:
        super().__init__(parent)
        self._celsius: float = 22.0

    @Property(float, notify=celsiusChanged)
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, value: float) -> None:
        if self._celsius != value:
            self._celsius = value
            self.celsiusChanged.emit()

    @Slot(float)
    def step(self, delta: float) -> None:
        self.celsius = round(self._celsius + delta, 1)
```

이제 QML 파일 상단에 `import App.Backend`를 선언하면 일반 QML 컴포넌트처럼 인스턴스를 생성해 사용할 수 있습니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import App.Backend

ApplicationWindow {
    width: 460
    height: 320
    visible: true
    title: "온도 제어기 (QML + Python)"

    TemperatureController {
        id: controller
    }

    ColumnLayout {
        anchors.centerIn: parent
        spacing: 16

        Label {
            Layout.alignment: Qt.AlignHCenter
            text: `${controller.celsius.toFixed(1)} °C`
            font.pixelSize: 36
            font.bold: true
        }

        Slider {
            Layout.preferredWidth: 280
            from: -10
            to: 40
            stepSize: 0.5
            value: controller.celsius
            onMoved: controller.celsius = value
        }

        RowLayout {
            Layout.alignment: Qt.AlignHCenter
            spacing: 12

            Button {
                text: "-1°C"
                onClicked: controller.step(-1)
            }
            Button {
                text: "+1°C"
                onClicked: controller.step(1)
            }
        }
    }
}
```

`Slider`의 `onMoved` 시그널을 사용하면 사용자가 슬라이더를 직접 움직일 때만 `controller.celsius`를 대입하므로, 바인딩 루프(binding loop)를 깔끔하게 피할 수 있습니다.

---

## 16.4 리스트 데이터 연동과 QML 애니메이션 맛보기

10장에서 배운 `QAbstractListModel`은 QML에서도 그대로 동작합니다. QML의 `ListView`나 `Repeater`가 모델의 역할을 이름으로 접근할 수 있도록 `roleNames()` 메서드를 재정의하기만 하면 됩니다.

```python
from PySide6.QtCore import QAbstractListModel, QModelIndex, Qt


class TaskListModel(QAbstractListModel):
    TitleRole = Qt.ItemDataRole.UserRole + 1
    DoneRole = Qt.ItemDataRole.UserRole + 2

    def __init__(self, items: list[dict[str, object]]) -> None:
        super().__init__()
        self._items = items

    def rowCount(self, parent: QModelIndex = QModelIndex()) -> int:
        return 0 if parent.isValid() else len(self._items)

    def data(self, index: QModelIndex, role: int = Qt.ItemDataRole.DisplayRole):
        if not index.isValid() or not (0 <= index.row() < len(self._items)):
            return None
        item = self._items[index.row()]
        if role == self.TitleRole:
            return item["title"]
        if role == self.DoneRole:
            return item["done"]
        return None

    def roleNames(self) -> dict[int, bytes]:
        return {
            self.TitleRole: b"title",
            self.DoneRole: b"done",
        }
```

QML 쪽에서는 `ListView`의 `delegate`에서 `model.title`, `model.done`으로 바로 바인딩할 수 있으며, `NumberAnimation`이나 `Behavior on`을 한 줄 추가하는 것만으로 부드러운 전환 효과를 얻을 수 있습니다.

```qml
Rectangle {
    width: 240
    height: 44
    radius: 8
    color: hovered ? "#E7F5FF" : "#F8F9FA"

    Behavior on color {
        ColorAnimation { duration: 150 }
    }
}
```

### Qt Widgets 앱 안에 QML 일부만 임베드하기

기존 Qt Widgets 프로젝트에 QML 대시보드 카드나 애니메이션 위젯만 부분적으로 삽입하고 싶다면 `QQuickWidget`을 사용할 수 있습니다.

```python
from pathlib import Path
from PySide6.QtCore import QUrl
from PySide6.QtQuickWidgets import QQuickWidget

quick_widget = QQuickWidget()
quick_widget.setResizeMode(QQuickWidget.ResizeMode.SizeRootObjectToView)
quick_widget.setSource(QUrl.fromLocalFile(str(Path("card.qml").resolve())))
```

다만 `QQuickWidget`은 내부적으로 오프스크린 렌더링을 사용하므로 성능이나 DPI 스케일링 특성이 일반 `QWidget`과 다를 수 있습니다. 전체 앱을 QML로 설계하거나 Widgets로 통일하는 것이 유지보수 측면에서는 더 단순합니다.

---

## 요약

- **Qt Widgets**는 복잡한 폼, 대용량 테이블, 메뉴/도크 중심의 업무용 앱에 유리하며, **Qt Quick/QML**은 GPU 가속 애니메이션, 터치 친화적 UI, 현대적인 시각 효과에 강점이 있습니다.
- `QQmlApplicationEngine`으로 `.qml` 파일을 로드한 뒤에는 반드시 `engine.rootObjects()`가 비어 있지 않은지 확인해야 합니다.
- Python 로직을 QML에 노출하려면 `QObject`를 상속하고 `Signal`, `@Property(notify=...)`, `@Slot`을 조합합니다.
- 간단한 프로토타입에는 `setContextProperty()`가 편리하지만, 규모 있는 앱에서는 `@QmlElement`와 `QML_IMPORT_NAME`을 사용해 정식 QML 타입으로 등록하는 것이 권장됩니다.
- Python의 `QAbstractListModel`에서 `roleNames()`만 정의하면 QML의 `ListView`와 즉시 연동할 수 있습니다.

---

## 연습문제

1. **카운터 앱 확장**: 16.2절의 `main.qml`을 수정하여 `count`가 10 이상이면 "목표 달성!"이라는 배지 문구가 나타나고, 증가 버튼이 비활성화되도록 구현해 보세요.
2. **섭씨-화씨 양방향 변환기**: `TemperatureBackend`에 `fahrenheit` setter를 추가해 QML에서 화씨 값을 입력하거나 조정해도 섭씨 값이 자동으로 갱신되도록 만들어 보세요. (`notify` 시그널 루프가 생기지 않도록 값이 달라질 때만 emit 해야 합니다.)
3. **`@QmlElement` 전환**: `setContextProperty()`로 작성한 Python 백엔드를 `@QmlElement` 기반으로 리팩터링하고, QML 화면에서 두 개의 독립적인 인스턴스를 나란히 배치해 각자 다른 상태를 가지는지 확인해 보세요.
4. **할 일 목록 뷰**: `TaskListModel`에 `toggle(row: int)` 슬롯을 추가하고, QML `ListView`의 `CheckBox`를 클릭했을 때 해당 항목의 `done` 상태가 토글되도록 구현해 보세요.
5. **기술 선택 시나리오**: (a) 로그 50만 행을 필터링·편집하는 사내 데이터 분석 도구, (b) 매장 키오스크의 터치 주문 화면을 각각 만든다면 Qt Widgets와 Qt Quick/QML 중 무엇을 선택할지와 그 이유를 3줄 이상으로 정리해 보세요.

---

📖 [◀ 이전: 15장. Qt Designer와 .ui 파일 활용](ch15-QtDesigner와ui파일.md) | [목차](00-목차.md) | [다음: 17장. 테스트, 디버깅과 실행 파일 패키징 ▶](ch17-테스트디버깅과패키징.md)
