# 6장. QMainWindow: 메뉴, 툴바, 도크, 상태 표시줄

📖 [◀ 이전: 5장. 레이아웃 매니저와 창 배치](ch05-레이아웃매니저와창배치.md) | [목차](00-목차.md) | [다음: 7장. 표준 대화상자와 커스텀 다이얼로그 ▶](ch07-표준대화상자와커스텀다이얼로그.md)

---

실제 데스크톱 애플리케이션은 본문 영역만으로 이루어지지 않습니다. 상단의 메뉴바와 툴바, 양옆이나 아래에 도킹할 수 있는 보조 패널, 그리고 하단의 상태 표시줄이 조화롭게 어우러져야 비로소 "프로그램답다"는 인상을 줍니다.

Qt에서 이러한 표준 창 골격을 제공하는 클래스가 바로 `QMainWindow`입니다. 이 장에서는 `QAction`을 중심으로 메뉴바(`QMenuBar`), 툴바(`QToolBar`), 도크 위젯(`QDockWidget`), 상태 표시줄(`QStatusBar`), 단축키, 아이콘, 컨텍스트 메뉴를 깔끔하게 설계하는 방법을 익혀보겠습니다.

---

## 6.1 `QMainWindow`의 영역 구조

`QMainWindow`는 내부적으로 다섯 가지 전용 영역을 관리합니다. 아래 도식으로 전체 배치를 한눈에 파악해보세요.

```text
+-------------------------------------------------------+
|                   QMenuBar (메뉴바)                    |
+-------------------------------------------------------+
|                   QToolBar (툴바 영역)                 |
+------------+-----------------------------+------------+
|            |                             |            |
| QDockWidget|       Central Widget        | QDockWidget|
|   (좌측)    |        (중앙 핵심 영역)       |   (우측)    |
|            |                             |            |
+------------+-----------------------------+------------+
|                QDockWidget (하단 도크)                 |
+-------------------------------------------------------+
|                QStatusBar (상태 표시줄)                |
+-------------------------------------------------------+
```

- **Central Widget**: 앱의 핵심 콘텐츠(에디터, 테이블, 캔버스 등)가 놓이는 자리입니다. `setCentralWidget()`으로 하나만 지정할 수 있으며, 여러 위젯을 넣고 싶다면 레이아웃을 적용한 컨테이너 `QWidget`을 설정합니다.
- **ToolBar / Dock Area**: 상·하·좌·우 가장자리에 배치할 수 있으며, 사용자가 드래그해서 위치를 옮기거나 별도의 부동 창으로 떼어낼 수 있습니다.
- **MenuBar / StatusBar**: 각각 창의 최상단과 최하단에 고정됩니다. (macOS에서는 `QMenuBar`가 화면 상단 시스템 메뉴바에 자동으로 통합됩니다.)

---

## 6.2 모든 명령의 중심: `QAction`

PySide6에서 메뉴 항목과 툴바 버튼을 따로 만들지 않는 이유는 `QAction` 때문입니다. `QAction`은 **하나의 명령(예: 저장, 열기, 실행 취소)**을 추상화한 객체입니다. 하나의 `QAction`을 만들어 메뉴와 툴바에 동시에 추가하면 텍스트, 아이콘, 단축키, 활성화 여부(`setEnabled`), 체크 상태(`setChecked`)가 자동으로 동기화됩니다.

> **Qt 6 주의사항**: Qt 5(PyQt5/PySide2)에서는 `QAction`이 `QtWidgets` 모듈에 있었지만, **Qt 6(PySide6)**에서는 `PySide6.QtGui` 모듈로 이동했습니다. `from PySide6.QtGui import QAction, QKeySequence, QIcon`으로 임포트해야 합니다.

### `QAction` 주요 메서드와 시그널

| 기능 | 메서드 / 시그널 |
|---|---|
| 아이콘 지정 | `setIcon(icon)` |
| 단축키 지정 | `setShortcut(QKeySequence.StandardKey.Save)` 또는 `setShortcut("Ctrl+Shift+S")` |
| 툴팁 / 상태 팁 | `setToolTip("문서 저장")`, `setStatusTip("현재 문서를 파일로 저장합니다.")` |
| 활성화 제어 | `setEnabled(False)` (메뉴와 툴바가 동시에 비활성화됨) |
| 토글 가능 설정 | `setCheckable(True)`, `setChecked(True)` |
| 실행 시그널 | `triggered` (클릭/단축키로 실행), `toggled(bool)` (체크 상태가 바뀔 때) |

### 표준 아이콘과 단축키 활용

별도의 이미지 파일이 없어도 Qt가 내장한 표준 아이콘(`QStyle.StandardPixmap`)과 OS 관례에 맞는 표준 단축키(`QKeySequence.StandardKey`)를 바로 사용할 수 있습니다.

```python
from PySide6.QtGui import QAction, QKeySequence
from PySide6.QtWidgets import QStyle

save_action = QAction(
    self.style().standardIcon(QStyle.StandardPixmap.SP_DialogSaveButton),
    "저장(&S)",
    self,
)
save_action.setShortcut(QKeySequence.StandardKey.Save)  # Windows: Ctrl+S, macOS: Cmd+S
save_action.setStatusTip("현재 문서를 저장합니다.")
```

`QKeySequence.StandardKey.Save`처럼 표준 키를 사용하면 Windows/Linux에서는 `Ctrl+S`, macOS에서는 `Cmd+S`로 자동 변환되므로 크로스플랫폼 앱에서 특히 유리합니다.

---

## 6.3 메뉴바(`QMenuBar`)와 컨텍스트 메뉴(`QMenu`)

`QMainWindow.menuBar()`를 호출하면 메뉴바 객체가 자동으로 생성되어 반환됩니다. 여기에 `addMenu()`로 메뉴를 추가하고, 각 메뉴에 `QAction`, 구분선(`addSeparator()`), 서브메뉴(`addMenu()`)를 붙입니다.

- **니모닉(Mnemonic)**: `"파일(&F)"`처럼 `&` 뒤에 문자를 두면 Windows/Linux에서 `Alt+F`로 메뉴를 열 수 있습니다.
- **우클릭 컨텍스트 메뉴**: 위젯의 컨텍스트 메뉴 정책을 `Qt.ContextMenuPolicy.CustomContextMenu`로 설정하고 `customContextMenuRequested` 시그널에 슬롯을 연결한 뒤 `menu.exec(widget.mapToGlobal(pos))`를 호출합니다.

```python
# 메뉴바 구성 예시
file_menu = self.menuBar().addMenu("파일(&F)")
file_menu.addAction(self.new_action)
file_menu.addAction(self.open_action)
file_menu.addSeparator()

export_menu = file_menu.addMenu("내보내기")
export_menu.addAction(self.export_txt_action)

file_menu.addSeparator()
file_menu.addAction(self.quit_action)
```

---

## 6.4 툴바(`QToolBar`) 구성하기

자주 쓰는 액션을 아이콘 버튼으로 노출하는 영역이 `QToolBar`입니다. `addToolBar("이름")`으로 생성하고 `addAction()`으로 액션을 등록합니다.

- `setMovable(False)`: 사용자가 툴바를 드래그해 옮기지 못하게 고정합니다.
- `setFloatable(False)`: 툴바가 창 밖으로 떨어져 나오지 않게 합니다.
- `setIconSize(QSize(20, 20))`: 툴바 아이콘 크기를 지정합니다.
- `setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonTextBesideIcon)`: 아이콘 옆에 텍스트를 함께 표시합니다. (기본값은 아이콘만 표시)
- `addWidget(widget)`: `QComboBox`, `QSpinBox`, `QLineEdit` 같은 일반 위젯도 툴바에 직접 넣을 수 있습니다.

---

## 6.5 도크 위젯(`QDockWidget`)

IDE의 프로젝트 탐색기, 디버그 콘솔, 속성 패널처럼 열고 닫거나 위치를 바꿀 수 있는 보조 창은 `QDockWidget`으로 구현합니다.

```python
from PySide6.QtCore import Qt
from PySide6.QtWidgets import QDockWidget, QListWidget

outline_dock = QDockWidget("문서 개요", self)
outline_dock.setObjectName("OutlineDock")  # 향후 상태 저장(saveState)에 사용
outline_dock.setAllowedAreas(
    Qt.DockWidgetArea.LeftDockWidgetArea
    | Qt.DockWidgetArea.RightDockWidgetArea
)
outline_dock.setWidget(QListWidget())
self.addDockWidget(Qt.DockWidgetArea.LeftDockWidgetArea, outline_dock)

# 메뉴에서 도크를 손쉽게 켜고 끌 수 있는 내장 QAction
view_menu.addAction(outline_dock.toggleViewAction())
```

`outline_dock.toggleViewAction()`은 도크가 닫히거나 열릴 때 체크 상태가 자동으로 동기화되는 `QAction`을 반환합니다. 이를 `"보기"` 메뉴에 그대로 넣으면 별도 시그널 연결 없이도 토글 기능을 완성할 수 있습니다.

---

## 6.6 상태 표시줄(`QStatusBar`)

`self.statusBar()`는 화면 하단에 간단한 안내 메시지나 현재 문서 상태를 표시합니다.

- `showMessage("저장되었습니다.", 3000)`: 3초 동안 일시적 메시지를 표시합니다. (`0`을 넘기면 다음 메시지가 올 때까지 유지됩니다.)
- `addWidget(widget)`: 왼쪽에 일반 위젯을 추가합니다. (임시 메시지에 가려질 수 있습니다.)
- `addPermanentWidget(widget)`: 오른쪽에 영구 위젯을 추가합니다. (일시적 메시지에 가려지지 않으므로 글자 수, 인코딩, 줄/열 정보 등에 적합합니다.)

> **팁**: `QAction.setStatusTip(...)`을 설정해두면 사용자가 메뉴 항목에 마우스를 올릴 때 `QStatusBar`가 자동으로 해당 설명을 보여줍니다.

---

## 6.7 실전 종합 예제: 미니 노트 에디터

지금까지 배운 `QAction`, `QMenuBar`, `QToolBar`, `QDockWidget`, `QStatusBar`, 컨텍스트 메뉴, 단축키, 표준 아이콘을 모두 조합해 깔끔한 미니 노트 에디터를 만들어보겠습니다.

```python
import sys
from PySide6.QtCore import QPoint, QSize, Qt
from PySide6.QtGui import QAction, QKeySequence
from PySide6.QtWidgets import (
    QApplication,
    QDockWidget,
    QFontComboBox,
    QLabel,
    QListWidget,
    QMainWindow,
    QMenu,
    QSpinBox,
    QStyle,
    QTextEdit,
    QToolBar,
)


class MiniNoteEditor(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("미니 노트 에디터")
        self.resize(900, 580)

        # 중앙 위젯: 텍스트 에디터
        self.editor = QTextEdit()
        self.editor.setPlaceholderText("여기에 메모를 작성하세요...")
        self.editor.setContextMenuPolicy(Qt.ContextMenuPolicy.CustomContextMenu)
        self.editor.customContextMenuRequested.connect(self.show_editor_context_menu)
        self.setCentralWidget(self.editor)

        self._create_actions()
        self._create_docks()
        self._create_menus()
        self._create_toolbars()
        self._create_statusbar()

        # 에디터 상태 변경 시그널 연결
        self.editor.cursorPositionChanged.connect(self.update_status_metrics)
        self.editor.textChanged.connect(self.update_status_metrics)
        self.editor.textChanged.connect(self.update_outline)
        self.update_status_metrics()

    def _create_actions(self) -> None:
        style = self.style()

        self.new_action = QAction(
            style.standardIcon(QStyle.StandardPixmap.SP_FileIcon), "새 문서(&N)", self
        )
        self.new_action.setShortcut(QKeySequence.StandardKey.New)
        self.new_action.setStatusTip("새 빈 문서를 작성합니다.")
        self.new_action.triggered.connect(self.on_new_document)

        self.save_action = QAction(
            style.standardIcon(QStyle.StandardPixmap.SP_DialogSaveButton), "저장(&S)", self
        )
        self.save_action.setShortcut(QKeySequence.StandardKey.Save)
        self.save_action.setStatusTip("현재 문서를 저장합니다. (데모 메시지)")
        self.save_action.triggered.connect(
            lambda: self.statusBar().showMessage("문서를 저장했습니다.", 3000)
        )

        self.quit_action = QAction(
            style.standardIcon(QStyle.StandardPixmap.SP_DialogCloseButton), "종료(&Q)", self
        )
        self.quit_action.setShortcut(QKeySequence.StandardKey.Quit)
        self.quit_action.setStatusTip("애플리케이션을 종료합니다.")
        self.quit_action.triggered.connect(self.close)

        self.undo_action = QAction(
            style.standardIcon(QStyle.StandardPixmap.SP_ArrowBack), "실행 취소(&U)", self
        )
        self.undo_action.setShortcut(QKeySequence.StandardKey.Undo)
        self.undo_action.setEnabled(False)
        self.undo_action.triggered.connect(self.editor.undo)
        self.editor.undoAvailable.connect(self.undo_action.setEnabled)

        self.redo_action = QAction(
            style.standardIcon(QStyle.StandardPixmap.SP_ArrowForward), "다시 실행(&R)", self
        )
        self.redo_action.setShortcut(QKeySequence.StandardKey.Redo)
        self.redo_action.setEnabled(False)
        self.redo_action.triggered.connect(self.editor.redo)
        self.editor.redoAvailable.connect(self.redo_action.setEnabled)

        self.clear_action = QAction("모두 지우기", self)
        self.clear_action.setStatusTip("에디터의 모든 내용을 삭제합니다.")
        self.clear_action.triggered.connect(self.editor.clear)

        self.wrap_action = QAction("자동 줄 바꿈", self)
        self.wrap_action.setCheckable(True)
        self.wrap_action.setChecked(True)
        self.wrap_action.toggled.connect(self.on_toggle_wrap)

    def _create_docks(self) -> None:
        # 좌측 문서 개요 도크
        self.outline_dock = QDockWidget("줄 미리보기", self)
        self.outline_dock.setObjectName("OutlineDock")
        self.outline_dock.setAllowedAreas(
            Qt.DockWidgetArea.LeftDockWidgetArea
            | Qt.DockWidgetArea.RightDockWidgetArea
        )
        self.outline_list = QListWidget()
        self.outline_list.setMinimumWidth(180)
        self.outline_dock.setWidget(self.outline_list)
        self.addDockWidget(Qt.DockWidgetArea.LeftDockWidgetArea, self.outline_dock)

        # 하단 메모/로그 도크
        self.log_dock = QDockWidget("작업 로그", self)
        self.log_dock.setObjectName("LogDock")
        self.log_dock.setAllowedAreas(
            Qt.DockWidgetArea.BottomDockWidgetArea
            | Qt.DockWidgetArea.TopDockWidgetArea
        )
        self.log_list = QListWidget()
        self.log_list.setMaximumHeight(130)
        self.log_list.addItem("에디터가 준비되었습니다.")
        self.log_dock.setWidget(self.log_list)
        self.addDockWidget(Qt.DockWidgetArea.BottomDockWidgetArea, self.log_dock)

    def _create_menus(self) -> None:
        menubar = self.menuBar()

        file_menu = menubar.addMenu("파일(&F)")
        file_menu.addAction(self.new_action)
        file_menu.addAction(self.save_action)
        file_menu.addSeparator()
        file_menu.addAction(self.quit_action)

        edit_menu = menubar.addMenu("편집(&E)")
        edit_menu.addAction(self.undo_action)
        edit_menu.addAction(self.redo_action)
        edit_menu.addSeparator()
        edit_menu.addAction(self.clear_action)

        view_menu = menubar.addMenu("보기(&V)")
        view_menu.addAction(self.wrap_action)
        view_menu.addSeparator()
        view_menu.addAction(self.outline_dock.toggleViewAction())
        view_menu.addAction(self.log_dock.toggleViewAction())

    def _create_toolbars(self) -> None:
        main_tb = QToolBar("주요 도구", self)
        main_tb.setObjectName("MainToolBar")
        main_tb.setIconSize(QSize(20, 20))
        main_tb.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonTextBesideIcon)
        main_tb.setMovable(False)

        main_tb.addAction(self.new_action)
        main_tb.addAction(self.save_action)
        main_tb.addSeparator()
        main_tb.addAction(self.undo_action)
        main_tb.addAction(self.redo_action)
        main_tb.addSeparator()

        # 툴바에 일반 위젯 직접 배치: 글꼴 & 크기
        font_box = QFontComboBox()
        font_box.setMaximumWidth(180)
        font_box.currentFontChanged.connect(self.editor.setCurrentFont)
        main_tb.addWidget(font_box)

        size_spin = QSpinBox()
        size_spin.setRange(8, 48)
        size_spin.setValue(11)
        size_spin.setSuffix(" pt")
        size_spin.valueChanged.connect(self.editor.setFontPointSize)
        main_tb.addWidget(size_spin)

        self.addToolBar(Qt.ToolBarArea.TopToolBarArea, main_tb)

    def _create_statusbar(self) -> None:
        status = self.statusBar()
        self.cursor_label = QLabel("줄 1, 열 1")
        self.count_label = QLabel("글자 0자")
        status.addPermanentWidget(self.cursor_label)
        status.addPermanentWidget(self.count_label)
        status.showMessage("준비됨", 2000)

    def on_new_document(self) -> None:
        self.editor.clear()
        self.log_list.addItem("새 문서를 생성했습니다.")
        self.statusBar().showMessage("새 문서", 2000)

    def on_toggle_wrap(self, checked: bool) -> None:
        mode = (
            QTextEdit.LineWrapMode.WidgetWidth
            if checked
            else QTextEdit.LineWrapMode.NoWrap
        )
        self.editor.setLineWrapMode(mode)
        state = "켜짐" if checked else "꺼짐"
        self.log_list.addItem(f"자동 줄 바꿈: {state}")

    def update_status_metrics(self) -> None:
        cursor = self.editor.textCursor()
        line = cursor.blockNumber() + 1
        col = cursor.columnNumber() + 1
        length = len(self.editor.toPlainText())
        self.cursor_label.setText(f"줄 {line}, 열 {col}")
        self.count_label.setText(f"글자 {length}자")

    def update_outline(self) -> None:
        self.outline_list.clear()
        for idx, line in enumerate(self.editor.toPlainText().splitlines(), start=1):
            preview = line.strip()[:22]
            if preview:
                self.outline_list.addItem(f"{idx}: {preview}")

    def show_editor_context_menu(self, pos: QPoint) -> None:
        menu = QMenu(self)
        menu.addAction(self.undo_action)
        menu.addAction(self.redo_action)
        menu.addSeparator()
        menu.addAction(self.clear_action)
        menu.exec(self.editor.mapToGlobal(pos))


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MiniNoteEditor()
    window.show()
    sys.exit(app.exec())
```

위 코드에서 `undo_action`과 `redo_action`은 에디터의 `undoAvailable`/`redoAvailable` 시그널에 연결되어 있으므로, 메뉴바, 툴바, 우클릭 컨텍스트 메뉴 세 곳의 활성화 상태가 별도 코드 없이 항상 일치합니다. 이것이 `QAction` 기반 설계의 가장 큰 장점입니다.

---

## 6.8 실무 팁: 도크와 툴바 레이아웃 저장

모든 `QDockWidget`과 `QToolBar`에 고유한 `setObjectName(...)`을 지정해두면, 14장에서 배울 `QSettings`와 `self.saveState()` / `self.restoreState()`를 조합해 사용자가 배치한 창 구조를 다음 실행 시 그대로 복원할 수 있습니다. `objectName`이 비어 있으면 콘솔에 경고가 발생하며 복원되지 않으므로 습관적으로 이름을 지정하는 것이 좋습니다.

---

## 요약

- `QMainWindow`는 메뉴바, 툴바, 도크 위젯, 중앙 위젯, 상태 표시줄의 5개 영역으로 구성됩니다.
- `QAction`(PySide6에서는 `PySide6.QtGui` 소속)을 사용하면 메뉴, 툴바, 컨텍스트 메뉴의 텍스트·아이콘·단축키·활성화 상태를 한 곳에서 관리할 수 있습니다.
- `QKeySequence.StandardKey`와 `QStyle.StandardPixmap`을 활용하면 크로스플랫폼 표준 단축키와 아이콘을 손쉽게 적용할 수 있습니다.
- `QDockWidget.toggleViewAction()`을 `"보기"` 메뉴에 연결하면 도크의 표시/숨김 토글이 자동으로 구현됩니다.
- `QStatusBar`의 `showMessage()`는 일시 안내에, `addPermanentWidget()`은 글자 수나 좌표 같은 상시 정보에 적합합니다.

## 연습문제

1. `MiniNoteEditor`에 `"복사(Ctrl+C)"`, `"잘라내기(Ctrl+X)"`, `"붙여넣기(Ctrl+V)"` 액션을 추가해 편집 메뉴와 우클릭 컨텍스트 메뉴에 모두 연결해보세요.
2. `"보기"` 메뉴에 툴바의 표시/숨김을 전환할 수 있는 `main_tb.toggleViewAction()`을 추가해보세요.
3. `QToolBar`에 `"읽기 전용 모드"` 체크 가능 `QAction`을 추가하고, 토글할 때마다 `self.editor.setReadOnly(checked)`가 호출되며 상태 표시줄에 현재 모드가 표시되도록 만들어보세요.
4. 좌측 `outline_list`의 항목을 클릭했을 때 해당 줄로 에디터 커서가 이동하도록 시그널과 슬롯을 연결해보세요. (힌트: `QTextCursor.MoveOperation.Down`)
5. `"도움말(&H)"` 메뉴를 추가하고 `"단축키 안내"` 액션을 넣어, 실행 시 상태 표시줄에 주요 단축키 목록이 5초간 표시되도록 구현해보세요.

---

📖 [◀ 이전: 5장. 레이아웃 매니저와 창 배치](ch05-레이아웃매니저와창배치.md) | [목차](00-목차.md) | [다음: 7장. 표준 대화상자와 커스텀 다이얼로그 ▶](ch07-표준대화상자와커스텀다이얼로그.md)
