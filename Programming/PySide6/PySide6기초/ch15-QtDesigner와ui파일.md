# 15장. Qt Designer와 .ui 파일 활용

📖 [◀ 이전: 14장. 파일 입출력, QSettings와 SQLite](ch14-파일입출력QSettings와SQLite.md) | [목차](00-목차.md) | [다음: 16장. Qt Quick/QML과 PySide6 연동 개요 ▶](ch16-QtQuickQML연동개요.md)

---

지금까지 모든 화면을 Python 코드로 직접 작성했습니다. 코드만으로 UI를 구성하면 동적 위젯 생성이나 Git 버전 관리가 편리하지만, 입력 폼이 복잡해지거나 디자이너·기획자와 화면 배치를 실시간으로 조율해야 할 때는 결과를 눈으로 보면서 배치하는 편이 훨씬 빠릅니다.

PySide6를 설치하면 공식 비주얼 UI 편집기인 **Qt Designer(`pyside6-designer`)**가 함께 설치됩니다. 이 장에서는 Qt Designer로 `.ui` 파일을 만들고, `pyside6-uic` 컴파일 방식과 `QUiLoader` 동적 로딩 방식으로 Python 코드에 연결하는 법, 그리고 아이콘·이미지를 실행 파일 안에 깔끔하게 내장하는 `.qrc` 리소스 관리까지 익힙니다.

---

## 15.1 pyside6-designer 실행과 화면 구성

가상 환경이 활성화된 터미널에서 다음 명령을 실행하면 Qt Designer가 열립니다.

```bash
pyside6-designer
```

> **참고**: Windows/macOS에서 `pyside6-designer` 명령을 찾을 수 없다면 `python -m PySide6.scripts.pyside_tool designer`처럼 실행하거나, 가상 환경이 제대로 활성화되었는지 확인하세요.

새 폼을 만들 때 템플릿 선택 창이 나타나며, 일반적으로 다음 세 가지를 주로 사용합니다.

- **Main Window** (`QMainWindow`): 메뉴바, 툴바, 상태 표시줄이 있는 메인 창
- **Dialog without Buttons / Dialog with Buttons Bottom** (`QDialog`): 설정창, 로그인창 등 팝업 대화상자
- **Widget** (`QWidget`): 탭 내부 패널, 재사용 가능한 커스텀 컴포넌트

### 핵심 패널 역할

| 패널 | 역할 | 실무 팁 |
| --- | --- | --- |
| **Widget Box** (좌측) | 버튼, 라벨, 레이아웃 등을 드래그 | 위젯을 올린 뒤 꼭 레이아웃으로 묶기 |
| **Object Inspector** (우상단) | 위젯 트리 계층과 `objectName` 확인 | `pushButton_3` 대신 `btnSave`처럼 의미 있는 이름 지정 |
| **Property Editor** (우하단) | 텍스트, 폰트, 최소/최대 크기, `placeholderText` 수정 | 검색창으로 속성을 빠르게 필터링 가능 |
| **Resource Browser** (하단 탭) | `.qrc` 파일에 등록된 아이콘·이미지 연결 | 상대 경로 대신 `:/icons/...` 리소스 경로 사용 |

### Qt Designer 작업 시 가장 흔한 실수

초보자가 가장 많이 하는 실수는 위젯을 캔버스에 마우스로 대충 올려 두고 **레이아웃을 적용하지 않는 것**입니다. 이렇게 하면 창 크기를 조절하거나 다른 OS·DPI 환경에서 실행했을 때 글자가 잘리거나 위젯이 겹칩니다.

1. 최상위 창(`MainWindow` 또는 `Dialog`)의 빈 배경을 클릭합니다.
2. 상단 툴바에서 **Lay Out Vertically**(`Ctrl+L` 등) 또는 **Lay Out in a Grid**를 클릭합니다.
3. Object Inspector에서 최상위 아이콘에 빨간 금지 표시가 없다면 레이아웃이 올바르게 적용된 것입니다.

### 자주 쓰는 Qt Designer 단축키와 기능

작업을 더 빠르게 진행할 수 있는 핵심 단축키와 기능입니다.

| 단축키 / 기능 | 설명 |
| --- | --- |
| `Ctrl+R` | 현재 편집 중인 `.ui` 화면을 즉시 미리보기 창으로 실행 |
| `Ctrl+H` / `Ctrl+L` | 선택한 위젯들을 수평 / 수직 레이아웃으로 묶기 |
| `Ctrl+G` | 선택한 위젯들을 그리드 레이아웃으로 묶기 |
| **Edit Tab Order** | `Tab` 키로 포커스가 이동하는 순서를 캔버스에서 숫자로 지정 |
| **Promote to...** | 기본 `QWidget` 자리를 Python 커스텀 위젯(예: Matplotlib 캔버스)으로 치환 |

> **팁**: 12장에서 다룬 `FigureCanvasQTAgg`나 직접 만든 커스텀 위젯을 Qt Designer 레이아웃 안에 배치하고 싶다면, 빈 `QWidget`을 올린 뒤 우클릭 → **Promote to...** 메뉴에서 클래스 이름과 헤더 파일(`my_widgets`)을 등록하면 됩니다.

---

## 15.2 .ui 파일의 정체와 두 가지 활용 방식

Qt Designer에서 저장하는 `.ui` 파일은 단순한 **XML 문서**입니다. 예를 들어 라벨, 이름 입력창, 인사 버튼이 있는 간단한 화면은 다음과 같은 XML 구조를 가집니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>GreetingForm</class>
 <widget class="QWidget" name="GreetingForm">
  <layout class="QVBoxLayout" name="verticalLayout">
   <item>
    <widget class="QLabel" name="labelGreeting">
     <property name="text">
      <string>이름을 입력하세요.</string>
     </property>
    </widget>
   </item>
   <item>
    <widget class="QLineEdit" name="editName">
     <property name="placeholderText">
      <string>예: 홍길동</string>
     </property>
    </widget>
   </item>
   <item>
    <widget class="QPushButton" name="btnGreet">
     <property name="text">
      <string>인사하기</string>
     </property>
    </widget>
   </item>
  </layout>
 </widget>
</ui>
```

이 `.ui` 파일을 PySide6 애플리케이션에서 불러오는 방법은 크게 두 가지입니다.

| 비교 항목 | `pyside6-uic` 컴파일 방식 | `QUiLoader` 동적 로딩 방식 |
| --- | --- | --- |
| 변환 단계 | `.ui` → `ui_*.py` 사전 변환 필요 | 변환 없이 런타임에 `.ui` 직접 로드 |
| IDE 자동 완성 / 타입 체크 | 완벽 지원 (`self.ui.btnGreet`) | 제한적 (`findChild` 또는 동적 속성) |
| 실행 속도 및 배포 편의성 | 빠름, PyInstaller 패키징 매우 간편 | `.ui` 파일을 데이터 파일로 별도 포함 필요 |
| 추천 용도 | **실무 프로젝트 기본 선택** | 빠른 프로토타이핑, 런타임 스킨/폼 교체 |

---

## 15.3 pyside6-uic로 컴파일해서 사용하기

실무에서는 `pyside6-uic` 명령으로 `.ui` 파일을 Python 모듈로 변환해 사용하는 방식을 가장 많이 권장합니다. 프로젝트 폴더 구조를 다음과 같이 정리하면 깔끔합니다.

```text
my_app/
├── main.py
└── ui/
    ├── greeting_form.ui       # Qt Designer에서 편집
    └── ui_greeting_form.py    # pyside6-uic가 자동 생성 (직접 수정 금지!)
```

터미널에서 다음 명령을 실행합니다.

```bash
pyside6-uic ui/greeting_form.ui -o ui/ui_greeting_form.py
```

생성된 `ui_greeting_form.py` 파일을 열어 보면 `Ui_GreetingForm` 클래스와 `setupUi()` 메서드가 만들어져 있습니다. **이 파일은 `.ui`를 수정할 때마다 덮어씌워지므로 절대 직접 수정하지 마세요.**

### 컴포지션(Composition) 패턴으로 연결하기

비즈니스 로직은 `main.py`의 별도 클래스에 작성하고, `self.ui = Ui_GreetingForm()` 형태로 포함(Composition)시켜 사용합니다.

```python
import sys
from PySide6.QtCore import Slot
from PySide6.QtWidgets import QApplication, QWidget
from ui.ui_greeting_form import Ui_GreetingForm


class GreetingWindow(QWidget):
    def __init__(self) -> None:
        super().__init__()
        self.ui = Ui_GreetingForm()
        self.ui.setupUi(self)
        self.setWindowTitle("pyside6-uic 예제")

        # 시그널/슬롯 연결 (IDE 자동 완성 지원!)
        self.ui.btnGreet.clicked.connect(self.on_greet)
        self.ui.editName.returnPressed.connect(self.on_greet)

    @Slot()
    def on_greet(self) -> None:
        name = self.ui.editName.text().strip()
        if not name:
            self.ui.labelGreeting.setText("먼저 이름을 입력해 주세요.")
            return
        self.ui.labelGreeting.setText(f"안녕하세요, {name}님!")


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = GreetingWindow()
    window.show()
    sys.exit(app.exec())
```

> **참고**: `class GreetingWindow(QWidget, Ui_GreetingForm):`처럼 다중 상속을 쓸 수도 있지만, `self.ui`로 네임스페이스를 분리하는 **컴포지션 패턴**이 위젯 이름과 클래스 메서드 이름 충돌을 막아 주므로 유지보수에 훨씬 유리합니다.

### 자동 변환 팁

Qt Designer에서 화면을 고친 뒤 매번 명령을 치기 번거롭다면, 프로젝트 루트에 간단한 실행 스크립트나 `Makefile`을 두거나, VS Code 작업(Task)으로 등록해 두면 편리합니다.

```bash
# ui 폴더 안의 모든 .ui 파일을 일괄 변환하는 예시 (PowerShell)
Get-ChildItem ui\*.ui | ForEach-Object {
    pyside6-uic $_.FullName -o "ui\ui_$($_.BaseName).py"
}
```

---

## 15.4 QUiLoader로 .ui 파일 동적 로딩하기

`.ui` 파일을 Python으로 변환하는 단계 없이 바로 띄워 보고 싶을 때는 `PySide6.QtUiTools.QUiLoader`를 사용합니다.

```python
import sys
from pathlib import Path
from PySide6.QtCore import QFile, QIODevice
from PySide6.QtUiTools import QUiLoader
from PySide6.QtWidgets import QApplication, QLabel, QLineEdit, QPushButton, QWidget


def load_ui(ui_path: Path, parent: QWidget | None = None) -> QWidget:
    ui_file = QFile(str(ui_path))
    if not ui_file.open(QIODevice.OpenModeFlag.ReadOnly):
        raise RuntimeError(f"UI 파일을 열 수 없습니다: {ui_path}")

    loader = QUiLoader()
    widget = loader.load(ui_file, parent)
    ui_file.close()

    if widget is None:
        raise RuntimeError(loader.errorString())
    return widget


class DynamicGreetingApp:
    def __init__(self) -> None:
        ui_path = Path(__file__).parent / "ui" / "greeting_form.ui"
        self.window = load_ui(ui_path)
        self.window.setWindowTitle("QUiLoader 동적 로딩 예제")

        # findChild로 타입 안전한 위젯 참조 얻기
        self.label = self.window.findChild(QLabel, "labelGreeting")
        self.edit = self.window.findChild(QLineEdit, "editName")
        self.button = self.window.findChild(QPushButton, "btnGreet")

        assert self.label and self.edit and self.button
        self.button.clicked.connect(self.on_greet)

    def on_greet(self) -> None:
        name = self.edit.text().strip() or "방문자"
        self.label.setText(f"반갑습니다, {name}님!")


if __name__ == "__main__":
    app = QApplication(sys.argv)
    controller = DynamicGreetingApp()
    controller.window.show()
    sys.exit(app.exec())
```

`QUiLoader`는 빠르게 시안을 확인할 때 유용하지만, 오타가 나도 실행 전에는 알 수 없고(예: `"btnGret"`), PyInstaller 패키징 시 `.ui` 파일을 별도 데이터로 챙겨야 한다는 점을 염두에 두세요.

---

## 15.5 리소스 파일(.qrc)과 pyside6-rcc

아이콘이나 로고 이미지를 `"icons/save.png"`처럼 상대 경로로 참조하면, 다른 작업 디렉터리에서 앱을 실행하거나 단일 실행 파일로 패키징했을 때 이미지가 보이지 않을 수 있습니다. Qt의 **리소스 시스템(`.qrc`)**을 사용하면 이미지와 QSS 파일을 Python 바이트 데이터로 컴파일해 코드 안에 안전하게 내장할 수 있습니다.

### 1. `resources.qrc` 작성

```xml
<!DOCTYPE RCC>
<RCC version="1.0">
  <qresource prefix="/">
    <file>icons/save.png</file>
    <file>icons/open.png</file>
    <file>styles/dark.qss</file>
  </qresource>
</RCC>
```

Qt Designer의 **Resource Browser**에서 GUI로 추가해도 동일한 XML 파일이 생성됩니다.

### 2. `pyside6-rcc`로 Python 모듈 컴파일

```bash
pyside6-rcc resources.qrc -o resources_rc.py
```

### 3. 앱에서 임포트하고 `:/` 경로로 사용

```python
import resources_rc  # noqa: F401  (임포트 시 Qt 리소스 시스템에 자동 등록됨)
from PySide6.QtGui import QIcon
from PySide6.QtWidgets import QPushButton

save_button = QPushButton("저장")
save_button.setIcon(QIcon(":/icons/save.png"))
```

경로 맨 앞에 콜론(`:/`)을 붙이면 디스크가 아니라 컴파일된 메모리 리소스에서 아이콘을 불러옵니다. `import resources_rc` 줄은 코드 안에서 직접 쓰이지 않는 것처럼 보여도 **절대 삭제하면 안 됩니다**.

> **주의**: `pyside6-uic`로 생성된 `ui_*.py` 파일이 `import resources_rc`를 포함할 수 있습니다. 만약 `resources_rc.py`를 `ui/` 폴더가 아니라 프로젝트 루트나 `resources/` 패키지에 두었다면 `--from-imports` 옵션 등 import 경로가 맞는지 확인하세요.

---

## 15.6 코드 작성 vs Qt Designer 전략

모든 화면을 무조건 Qt Designer로 만들거나, 반대로 무조건 코드로만 작성할 필요는 없습니다. 실무에서는 아래 기준으로 **하이브리드 전략**을 많이 사용합니다.

| 상황 | 추천 방식 | 이유 |
| --- | --- | --- |
| 입력 필드가 많은 설정창·회원가입 폼 | Qt Designer (`pyside6-uic`) | 여백·정렬·탭 순서를 눈으로 보며 빠르게 조정 |
| 데이터에 따라 위젯 개수가 달라지는 화면 | Python 코드 | 반복문으로 동적 생성·제거하는 것이 훨씬 간결 |
| 커스텀 페인팅(`QPainter`), 차트 임베드 | Python 코드 | 디자이너에 없는 위젯이거나 코드 제어가 핵심 |
| `QMainWindow` 큰 틀 + 동적 중앙 패널 | 하이브리드 | 뼈대·메뉴·툴바는 `.ui`, 내부 차트/테이블은 코드 |

---

## 요약

- **`pyside6-designer`**로 위젯을 시각적으로 배치할 때는 항상 최상위 레이아웃을 적용하고, 코드에서 참조할 위젯에 의미 있는 **`objectName`**을 지정합니다.
- `.ui` 파일은 XML이며, 실무에서는 IDE 자동 완성·타입 체크·배포가 유리한 **`pyside6-uic` 컴파일 방식**을 기본으로 사용합니다.
- 자동 생성된 `ui_*.py` 파일은 직접 수정하지 말고, 별도의 Python 클래스에서 `self.ui = Ui_...()` **컴포지션 패턴**으로 감싸 시그널과 슬롯을 연결합니다.
- `QUiLoader`는 변환 없이 `.ui`를 런타임에 즉시 띄워야 할 때 유용합니다.
- 아이콘과 QSS 파일은 **`.qrc` + `pyside6-rcc`**로 컴파일하고 `:/` 경로로 참조하면 실행 위치나 패키징 환경과 무관하게 안정적으로 로드됩니다.

---

## 연습문제

1. `pyside6-designer`를 실행해 이름, 이메일, 부서(`QComboBox`), 확인/취소 버튼이 있는 사용자 정보 입력 `QDialog`를 `user_dialog.ui`로 만들고, `QFormLayout`과 전체 레이아웃을 적용하세요.
2. `pyside6-uic`로 `user_dialog.ui`를 `ui_user_dialog.py`로 변환한 뒤, 컴포지션 패턴의 Python 래퍼 클래스를 작성해 확인 버튼 클릭 시 입력값을 `dict`로 반환하도록 구현하세요.
3. 같은 `user_dialog.ui` 파일을 `QUiLoader`로 동적 로딩해 실행해 보고, `pyside6-uic` 방식과 비교해 자동 완성·예외 발생 시점의 차이를 정리해 보세요.
4. `icons/` 폴더에 임의의 PNG 아이콘 2개를 넣고 `resources.qrc`를 작성한 뒤 `pyside6-rcc`로 컴파일하세요. 버튼과 창 아이콘(`setWindowIcon`)에 `:/icons/...` 경로가 정상 동작하는지 확인하세요.
5. `15.6`절의 기준을 바탕으로, 자신이 만들고 싶은 데스크톱 앱(예: 할 일 관리자, 로그 뷰어, 이미지 변환기)에서 어떤 부분을 Qt Designer로 만들고 어떤 부분을 Python 코드로 작성할지 설계해 보세요.

---

📖 [◀ 이전: 14장. 파일 입출력, QSettings와 SQLite](ch14-파일입출력QSettings와SQLite.md) | [목차](00-목차.md) | [다음: 16장. Qt Quick/QML과 PySide6 연동 개요 ▶](ch16-QtQuickQML연동개요.md)
