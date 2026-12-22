# 8장. QSS 스타일시트와 테마 전환

📖 [◀ 이전: 7장. 표준 대화상자와 커스텀 다이얼로그](ch07-표준대화상자와커스텀다이얼로그.md) | [목차](00-목차.md) | [다음: 9장. 이벤트 처리와 드래그 앤 드롭 ▶](ch09-이벤트처리와드래그앤드롭.md)

---

기본 Qt 위젯은 실행되는 OS의 네이티브 외형을 따르므로 기능적으로는 안정적이지만, 때로는 조금 투박하게 느껴지거나 Windows/macOS/Linux 간 디자인 일관성이 떨어집니다. 특히 현대적인 데스크톱 앱에서는 **라이트/다크 테마 전환**이나 브랜드 컬러가 적용된 버튼·카드 UI가 거의 기본처럼 요구됩니다.

PySide6는 웹의 CSS와 매우 닮은 **QSS(Qt Style Sheets)**를 제공합니다. 이 장에서는 QSS 선택자, 의사 상태, 서브 컨트롤, 박스 모델, `Fusion` 스타일과 `QPalette`의 조합, 그리고 런타임에 라이트/다크 테마를 깔끔하게 전환하는 실전 구조를 살펴보겠습니다.

---

## 8.1 QSS란 무엇인가?

QSS(Qt Style Sheets)는 CSS2 문법을 기반으로 위젯의 색상, 테두리, 여백, 글꼴, 둥근 모서리 등을 선언적으로 지정하는 스타일 언어입니다.

- **유사점**: 선택자(Selector), `{ property: value; }` 규칙, 의사 상태(`:hover`, `:pressed`, `:disabled`), 박스 모델(`margin`, `border`, `padding`) 개념이 CSS와 거의 같습니다.
- **차이점**: CSS3의 `flexbox`, `grid`, `transition`, `animation`, `box-shadow`는 QSS에서 지원하지 않습니다. 배치는 5장에서 배운 Qt 레이아웃 매니저가 담당하고, QSS는 오직 **시각적 외형**에 집중합니다.

### 적용 범위와 우선순위

1. **앱 전체 적용**: `app.setStyleSheet(qss_text)` — 모든 창과 위젯에 일괄 적용됩니다. 테마 전환 시 가장 권장하는 방식입니다.
2. **특정 위젯 적용**: `widget.setStyleSheet("color: #EF4444;")` — 해당 위젯과 자식 위젯에 적용되며, 앱 전체 스타일시트보다 우선합니다.

---

## 8.2 QSS 선택자(Selectors) 정리

CSS에 익숙하다면 아래 표만 봐도 바로 QSS 규칙을 작성할 수 있습니다.

| 선택자 유형 | 예시 | 적용 대상 |
|---|---|---|
| 유니버설 | `* { font-size: 13px; }` | 모든 위젯 |
| 타입(상속 포함) | `QPushButton { ... }` | `QPushButton` 및 그 하위 클래스 |
| 클래스(정확히 일치) | `.QFrame { ... }` | `QFrame` 자체만 (하위 클래스 제외) |
| ID (`objectName`) | `QPushButton#primaryBtn { ... }` | `setObjectName("primaryBtn")`인 버튼 |
| 속성(Property) | `QPushButton[role="danger"] { ... }` | `setProperty("role", "danger")`인 버튼 |
| 자손 | `QFrame QLabel { ... }` | `QFrame` 내부 모든 `QLabel` |
| 직계 자식 | `QFrame > QLabel { ... }` | `QFrame`의 직계 자식 `QLabel` |
| 그룹화 | `QLineEdit, QTextEdit { ... }` | 여러 위젯에 동일 규칙 적용 |

### 동적 속성(`setProperty`) 갱신 주의사항

실행 도중에 `btn.setProperty("role", "danger")`처럼 동적 속성을 바꾸면 Qt가 스타일을 즉시 다시 계산하지 않습니다. 다음과 같이 `unpolish()`와 `polish()`를 호출해 강제로 재적용해야 합니다.

```python
widget.setProperty("status", "error")
widget.style().unpolish(widget)
widget.style().polish(widget)
widget.update()
```

---

## 8.3 의사 상태(Pseudo-states)와 서브 컨트롤(Sub-controls)

위젯의 상태나 내부 구성 요소를 세밀하게 꾸밀 때 의사 상태(`:`)와 서브 컨트롤(`::`)을 사용합니다.

### 주요 의사 상태

- `:hover` — 마우스 커서가 위에 올라간 상태
- `:pressed` — 마우스로 누르고 있는 상태
- `:disabled` / `:enabled` — 비활성화/활성화 상태
- `:checked` / `:unchecked` — 체크박스, 라디오 버튼, 토글 버튼의 선택 상태
- `:focus` — 키보드 입력 포커스를 받은 상태
- `:selected` — 목록·탭·테이블에서 선택된 항목

### 주요 서브 컨트롤

| 위젯 | 서브 컨트롤 | 설명 |
|---|---|---|
| `QCheckBox` / `QRadioButton` | `::indicator` | 체크 사각형 또는 라디오 원 |
| `QComboBox` | `::drop-down`, `::down-arrow` | 드롭다운 버튼과 화살표 |
| `QTabBar` | `::tab`, `::pane` | 개별 탭과 탭 본문 영역 |
| `QProgressBar` | `::chunk` | 채워지는 진행 막대 |
| `QScrollBar` | `::handle`, `::add-line`, `::sub-line` | 스크롤 막대 손잡이와 양 끝 화살표 |

```css
QPushButton {
    background-color: #2563EB;
    color: #FFFFFF;
    border: none;
    border-radius: 6px;
    padding: 8px 16px;
    font-weight: 600;
}
QPushButton:hover {
    background-color: #1D4ED8;
}
QPushButton:pressed {
    background-color: #1E40AF;
}
QPushButton:disabled {
    background-color: #94A3B8;
    color: #E2E8F0;
}
```

---

## 8.4 `Fusion` 스타일과 `QPalette`의 조합

Windows의 기본 스타일(`windowsvista`)이나 macOS의 기본 스타일은 일부 위젯의 배경색·테두리 커스터마이징을 무시하는 경우가 있습니다. 크로스플랫폼에서 QSS와 다크 모드가 가장 일관되게 동작하게 하려면 앱 시작 시 **`Fusion` 스타일**을 지정하는 것이 정석입니다.

```python
app = QApplication(sys.argv)
app.setStyle("Fusion")
```

또한 QSS는 모든 세부 영역(예: 파일 다이얼로그 내부 색상, 비활성 텍스트 힌트 등)을 일일이 적기 번거로울 수 있습니다. 이때 `QPalette`로 기본 색상 팔레트를 먼저 지정하고, 그 위에 QSS로 버튼·카드·입력창의 마감 디자인을 얹으면 훨씬 적은 코드로 완성도 높은 다크 모드를 구현할 수 있습니다.

> **참고**: Qt 6.5 이상(PySide6 6.5+)에서는 `app.styleHints().colorScheme()`으로 OS가 라이트 모드(`Qt.ColorScheme.Light`)인지 다크 모드(`Qt.ColorScheme.Dark`)인지 감지할 수 있으며, `colorSchemeChanged` 시그널에 연결해 OS 설정 변경에 실시간으로 반응하는 앱도 만들 수 있습니다.

---

## 8.5 외부 `.qss` 파일로 스타일 관리하기

테마가 길어지면 Python 코드 안에 문자열로 섞어두기보다 `themes/light.qss`, `themes/dark.qss` 같은 별도 파일로 분리해 관리하는 편이 유지보수에 유리합니다. `pathlib.Path`를 사용하면 경로 처리가 깔끔합니다.

```python
from pathlib import Path
from PySide6.QtWidgets import QApplication


def load_stylesheet(qss_path: Path) -> str:
    return qss_path.read_text(encoding="utf-8")


# 예: app.setStyleSheet(load_stylesheet(Path(__file__).parent / "themes" / "dark.qss"))
```

실무에서는 프로젝트 규모가 커질수록 이 방식으로 스타일 파일을 분리하고, 공통 크기/여백 규칙과 색상 팔레트 변수를 치환해 중복을 줄이는 패턴을 많이 사용합니다.

---

## 8.6 실전 종합 예제: 라이트/다크 테마 동적 전환기

아래 예제는 `Fusion` 스타일 + `QPalette` + QSS 선택자(`#objectName`, `[role="..."]`) + 의사 상태 + 서브 컨트롤(`QProgressBar::chunk`, `QTabBar::tab`)을 활용해 다양한 위젯의 라이트/다크 테마를 즉시 전환하는 데모 앱입니다.

```python
import sys
from PySide6.QtCore import Qt
from PySide6.QtGui import QColor, QPalette
from PySide6.QtWidgets import (
    QApplication,
    QCheckBox,
    QComboBox,
    QFrame,
    QHBoxLayout,
    QLabel,
    QLineEdit,
    QMainWindow,
    QProgressBar,
    QPushButton,
    QSlider,
    QTabWidget,
    QVBoxLayout,
    QWidget,
)

LIGHT_QSS = """
QWidget {
    background-color: #F8FAFC;
    color: #0F172A;
    font-size: 13px;
}
QFrame#card {
    background-color: #FFFFFF;
    border: 1px solid #E2E8F0;
    border-radius: 10px;
}
QLabel#title {
    font-size: 18px;
    font-weight: bold;
    color: #0F172A;
    background: transparent;
}
QLabel#subtitle {
    color: #64748B;
    background: transparent;
}
QLineEdit, QComboBox {
    background-color: #FFFFFF;
    border: 1px solid #CBD5E1;
    border-radius: 6px;
    padding: 6px 10px;
}
QLineEdit:focus, QComboBox:focus {
    border: 1px solid #2563EB;
}
QPushButton {
    background-color: #E2E8F0;
    color: #0F172A;
    border: 1px solid #CBD5E1;
    border-radius: 6px;
    padding: 7px 14px;
    font-weight: 600;
}
QPushButton:hover {
    background-color: #CBD5E1;
}
QPushButton[role="primary"] {
    background-color: #2563EB;
    color: #FFFFFF;
    border: none;
}
QPushButton[role="primary"]:hover {
    background-color: #1D4ED8;
}
QPushButton[role="danger"] {
    background-color: #DC2626;
    color: #FFFFFF;
    border: none;
}
QPushButton[role="danger"]:hover {
    background-color: #B91C1C;
}
QProgressBar {
    background-color: #E2E8F0;
    border: none;
    border-radius: 5px;
    text-align: center;
    height: 18px;
}
QProgressBar::chunk {
    background-color: #2563EB;
    border-radius: 5px;
}
QTabWidget::pane {
    border: 1px solid #E2E8F0;
    border-radius: 6px;
    background-color: #FFFFFF;
}
QTabBar::tab {
    background-color: #E2E8F0;
    color: #334155;
    padding: 7px 14px;
    border-top-left-radius: 6px;
    border-top-right-radius: 6px;
    margin-right: 4px;
}
QTabBar::tab:selected {
    background-color: #FFFFFF;
    color: #2563EB;
    font-weight: bold;
}
"""

DARK_QSS = """
QWidget {
    background-color: #0F172A;
    color: #F1F5F9;
    font-size: 13px;
}
QFrame#card {
    background-color: #1E293B;
    border: 1px solid #334155;
    border-radius: 10px;
}
QLabel#title {
    font-size: 18px;
    font-weight: bold;
    color: #F8FAFC;
    background: transparent;
}
QLabel#subtitle {
    color: #94A3B8;
    background: transparent;
}
QLineEdit, QComboBox {
    background-color: #0F172A;
    border: 1px solid #475569;
    border-radius: 6px;
    padding: 6px 10px;
    color: #F1F5F9;
}
QLineEdit:focus, QComboBox:focus {
    border: 1px solid #3B82F6;
}
QPushButton {
    background-color: #334155;
    color: #F1F5F9;
    border: 1px solid #475569;
    border-radius: 6px;
    padding: 7px 14px;
    font-weight: 600;
}
QPushButton:hover {
    background-color: #475569;
}
QPushButton[role="primary"] {
    background-color: #3B82F6;
    color: #FFFFFF;
    border: none;
}
QPushButton[role="primary"]:hover {
    background-color: #2563EB;
}
QPushButton[role="danger"] {
    background-color: #EF4444;
    color: #FFFFFF;
    border: none;
}
QPushButton[role="danger"]:hover {
    background-color: #DC2626;
}
QProgressBar {
    background-color: #334155;
    border: none;
    border-radius: 5px;
    text-align: center;
    height: 18px;
    color: #F8FAFC;
}
QProgressBar::chunk {
    background-color: #3B82F6;
    border-radius: 5px;
}
QTabWidget::pane {
    border: 1px solid #334155;
    border-radius: 6px;
    background-color: #1E293B;
}
QTabBar::tab {
    background-color: #0F172A;
    color: #94A3B8;
    padding: 7px 14px;
    border-top-left-radius: 6px;
    border-top-right-radius: 6px;
    margin-right: 4px;
}
QTabBar::tab:selected {
    background-color: #1E293B;
    color: #60A5FA;
    font-weight: bold;
}
"""


def build_palette(dark: bool) -> QPalette:
    palette = QPalette()
    if dark:
        palette.setColor(QPalette.ColorRole.Window, QColor("#0F172A"))
        palette.setColor(QPalette.ColorRole.WindowText, QColor("#F1F5F9"))
        palette.setColor(QPalette.ColorRole.Base, QColor("#1E293B"))
        palette.setColor(QPalette.ColorRole.Text, QColor("#F1F5F9"))
        palette.setColor(QPalette.ColorRole.Button, QColor("#334155"))
        palette.setColor(QPalette.ColorRole.ButtonText, QColor("#F1F5F9"))
        palette.setColor(QPalette.ColorRole.Highlight, QColor("#3B82F6"))
    else:
        palette.setColor(QPalette.ColorRole.Window, QColor("#F8FAFC"))
        palette.setColor(QPalette.ColorRole.WindowText, QColor("#0F172A"))
        palette.setColor(QPalette.ColorRole.Base, QColor("#FFFFFF"))
        palette.setColor(QPalette.ColorRole.Text, QColor("#0F172A"))
        palette.setColor(QPalette.ColorRole.Button, QColor("#E2E8F0"))
        palette.setColor(QPalette.ColorRole.ButtonText, QColor("#0F172A"))
        palette.setColor(QPalette.ColorRole.Highlight, QColor("#2563EB"))
    return palette


class ThemeShowcase(QMainWindow):
    def __init__(self, app: QApplication) -> None:
        super().__init__()
        self.app = app
        self.is_dark = False

        self.setWindowTitle("QSS 테마 전환 데모")
        self.resize(540, 420)

        central = QWidget()
        self.setCentralWidget(central)
        root = QVBoxLayout(central)
        root.setContentsMargins(20, 20, 20, 20)
        root.setSpacing(14)

        # 상단 헤더 카드
        card = QFrame()
        card.setObjectName("card")
        card_layout = QHBoxLayout(card)
        card_layout.setContentsMargins(16, 14, 16, 14)

        title_box = QVBoxLayout()
        title = QLabel("PySide6 테마 스튜디오")
        title.setObjectName("title")
        subtitle = QLabel("QSS 선택자와 QPalette로 라이트/다크 테마를 전환합니다.")
        subtitle.setObjectName("subtitle")
        title_box.addWidget(title)
        title_box.addWidget(subtitle)

        self.toggle_btn = QPushButton("다크 모드로 전환")
        self.toggle_btn.setProperty("role", "primary")
        self.toggle_btn.clicked.connect(self.toggle_theme)

        card_layout.addLayout(title_box, stretch=1)
        card_layout.addWidget(self.toggle_btn)
        root.addWidget(card)

        # 탭 위젯 쇼케이스
        tabs = QTabWidget()

        form_tab = QWidget()
        form_layout = QVBoxLayout(form_tab)
        form_layout.setSpacing(10)

        edit = QLineEdit()
        edit.setPlaceholderText("이곳에 텍스트를 입력해 포커스 테두리를 확인하세요")
        combo = QComboBox()
        combo.addItems(["옵션 A", "옵션 B", "옵션 C"])
        check = QCheckBox("알림 수신 동의")
        check.setChecked(True)

        progress = QProgressBar()
        progress.setValue(68)
        slider = QSlider(Qt.Orientation.Horizontal)
        slider.setRange(0, 100)
        slider.setValue(68)
        slider.valueChanged.connect(progress.setValue)

        btn_row = QHBoxLayout()
        normal_btn = QPushButton("일반 버튼")
        primary_btn = QPushButton("저장")
        primary_btn.setProperty("role", "primary")
        danger_btn = QPushButton("삭제")
        danger_btn.setProperty("role", "danger")
        btn_row.addStretch(1)
        btn_row.addWidget(normal_btn)
        btn_row.addWidget(primary_btn)
        btn_row.addWidget(danger_btn)

        form_layout.addWidget(edit)
        form_layout.addWidget(combo)
        form_layout.addWidget(check)
        form_layout.addWidget(progress)
        form_layout.addWidget(slider)
        form_layout.addStretch(1)
        form_layout.addLayout(btn_row)

        info_tab = QWidget()
        info_layout = QVBoxLayout(info_tab)
        info_layout.addWidget(QLabel("동적 속성([role=\"primary\"])과 ID(#card) 선택자 예제입니다."))
        info_layout.addStretch(1)

        tabs.addTab(form_tab, "위젯 미리보기")
        tabs.addTab(info_tab, "스타일 정보")
        root.addWidget(tabs, stretch=1)

        self.apply_theme(dark=False)

    def apply_theme(self, dark: bool) -> None:
        self.is_dark = dark
        self.app.setPalette(build_palette(dark))
        self.app.setStyleSheet(DARK_QSS if dark else LIGHT_QSS)
        self.toggle_btn.setText("라이트 모드로 전환" if dark else "다크 모드로 전환")

    def toggle_theme(self) -> None:
        self.apply_theme(not self.is_dark)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    app.setStyle("Fusion")
    window = ThemeShowcase(app)
    window.show()
    sys.exit(app.exec())
```

---

## 8.7 QSS 작성 시 자주 겪는 함정

1. **커스텀 `QWidget` 하위 클래스에 `background-color`가 적용되지 않음**: `QWidget`을 상속해 만든 커스텀 위젯은 기본적으로 QSS 배경을 그리지 않습니다. 생성자에서 `self.setAttribute(Qt.WidgetAttribute.WA_StyledBackground, True)`를 설정하거나 `QFrame`을 상속하세요.
2. **버튼 배경색이 네이티브 스타일에 묻힘**: `border`를 명시하지 않으면 일부 플랫폼 스타일에서 `background-color`가 무시됩니다. `border: none;` 또는 `border: 1px solid ...;`를 함께 지정하세요.
3. **카드 내부 라벨 뒤에 사각형 배경이 생김**: 상위 `QWidget { background-color: ...; }` 규칙을 자식 `QLabel`이 그대로 상속받기 때문입니다. `QLabel#title { background: transparent; }`처럼 투명 배경을 지정하면 깔끔해집니다.

---

## 요약

- QSS는 CSS2와 유사한 문법으로 위젯의 색상, 테두리, 여백, 글꼴을 선언적으로 꾸미는 Qt 스타일 시스템입니다.
- `#objectName`, `[role="primary"]` 같은 선택자와 `:hover`, `:pressed`, `:focus`, `::chunk`, `::tab` 같은 의사 상태·서브 컨트롤을 활용하면 세밀한 UI를 구현할 수 있습니다.
- `app.setStyle("Fusion")`과 `QPalette`를 기반으로 QSS를 얹으면 OS 간 차이가 줄어들고 다크 모드가 훨씬 깔끔해집니다.
- 런타임에 `setProperty()`로 속성을 바꾼 뒤에는 `unpolish()` → `polish()` → `update()` 순서로 스타일을 재적용해야 합니다.

## 연습문제

1. `ThemeShowcase`의 `LIGHT_QSS`와 `DARK_QSS`를 각각 `light.qss`, `dark.qss` 파일로 분리하고, `pathlib.Path.read_text()`로 불러오도록 리팩터링해보세요.
2. `QPushButton[role="success"]`(초록색 계열) 스타일을 추가하고 `"테스트 완료"` 버튼을 배치해보세요.
3. `QApplication.styleHints().colorScheme()`을 확인해 앱 시작 시 OS의 현재 다크/라이트 모드에 맞춰 초기 테마를 자동으로 선택하도록 수정해보세요. (힌트: `Qt.ColorScheme.Dark`)
4. `status_btn`을 클릭할 때마다 동적 속성 `state`가 `"ok"` ↔ `"error"`로 바뀌고, `unpolish()`/`polish()`를 호출해 버튼 색상이 즉시 변경되도록 구현해보세요.
5. `QSlider::groove:horizontal`과 `QSlider::handle:horizontal` 서브 컨트롤을 추가해 슬라이더의 트랙과 손잡이를 커스텀 디자인으로 꾸며보세요.

---

📖 [◀ 이전: 7장. 표준 대화상자와 커스텀 다이얼로그](ch07-표준대화상자와커스텀다이얼로그.md) | [목차](00-목차.md) | [다음: 9장. 이벤트 처리와 드래그 앤 드롭 ▶](ch09-이벤트처리와드래그앤드롭.md)
