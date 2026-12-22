# 10장. Model/View 아키텍처와 QTableView

📖 [◀ 이전: 9장. 이벤트 처리와 드래그 앤 드롭](ch09-이벤트처리와드래그앤드롭.md) | [목차](00-목차.md) | [다음: 11장. QPainter 커스텀 드로잉과 QGraphicsView ▶](ch11-QPainter와QGraphicsView.md)

---

수십 건의 데이터를 표시할 때는 `QListWidget`이나 `QTableWidget` 같은 편의 위젯으로도 충분합니다. 하지만 수만 행의 CSV 파일이나 실시간으로 갱신되는 주식 호가, 필터링과 정렬이 자유로운 관리 테이블을 다루기 시작하면 위젯 안에 데이터를 직접 복사해 넣는 방식은 메모리 낭비와 성능 저하, 코드 복잡성이라는 한계에 부딪힙니다.

Qt의 **Model/View 아키텍처**는 데이터 저장소(Model), 화면 표현(View), 셀 단위 그리기 및 편집(Delegate)을 분리해 이 문제를 깔끔하게 해결합니다. 이 장에서는 `QAbstractTableModel`과 `QAbstractListModel` 구현, `QSortFilterProxyModel`을 이용한 실시간 검색·정렬, 그리고 커스텀 `QStyledItemDelegate`로 진행률 막대와 콤보박스 편집기를 붙이는 방법을 익힙니다.

## 1. Model/View/Delegate의 역할 분담

Qt Model/View 패턴은 세 가지 구성 요소가 협력하는 구조입니다.

| 구성 요소 | 역할 | 대표 클래스 |
| --- | --- | --- |
| **Model** | 원본 데이터를 보관하고 요청받은 셀의 값·권한·역할(Role)을 반환 | `QAbstractTableModel`, `QAbstractListModel` |
| **View** | 모델에서 화면에 보이는 영역의 데이터만 물어와 배치·스크롤·선택 처리 | `QTableView`, `QListView`, `QTreeView` |
| **Delegate** | 개별 셀을 화면에 어떻게 그리고, 편집 시 어떤 위젯을 띄울지 결정 | `QStyledItemDelegate` |

`QTableView`는 10만 행짜리 모델이 연결되어 있어도 지금 스크롤 화면에 보이는 30행의 데이터만 모델의 `data()` 메서드에 요청합니다. 이 **지연 조회(lazy fetching)** 구조 덕분에 대용량 데이터도 순식간에 열 수 있습니다.

### 핵심 개념: `QModelIndex`와 `ItemDataRole`

뷰가 모델에게 "2행 1열의 값이 무엇인가요?"라고 물을 때는 `QModelIndex`를 넘깁니다. 그리고 "텍스트로 보여줄 값인지, 배경색인지, 정렬용 값인지"를 **`Qt.ItemDataRole`**로 구분합니다.

| Role 상수 | 용도 | 반환 타입 예시 |
| --- | --- | --- |
| `Qt.ItemDataRole.DisplayRole` | 화면에 표시할 텍스트 | `str`, `int`, `float` |
| `Qt.ItemDataRole.EditRole` | 사용자가 셀을 편집할 때 편집기에 넣을 원본 값 | `str`, `int`, `float` |
| `Qt.ItemDataRole.TextAlignmentRole` | 셀 텍스트 정렬 | `Qt.AlignmentFlag` |
| `Qt.ItemDataRole.ForegroundRole` | 글자색 | `QColor` / `QBrush` |
| `Qt.ItemDataRole.BackgroundRole` | 셀 배경색 | `QColor` / `QBrush` |
| `Qt.ItemDataRole.ToolTipRole` | 마우스 오버 시 툴팁 | `str` |
| `Qt.ItemDataRole.UserRole` | 개발자가 정의하는 커스텀 데이터(필터/정렬/델리게이트용) | 아무 Python 객체 |

## 2. `QAbstractListModel` 기초

1차원 목록 데이터는 `QAbstractListModel`을 상속해 구현합니다. 최소한 **`rowCount()`**와 **`data()`** 두 메서드만 재정의하면 동작합니다.

```python
import sys
from typing import Any
from PySide6.QtCore import QAbstractListModel, QModelIndex, QPersistentModelIndex, Qt
from PySide6.QtGui import QColor
from PySide6.QtWidgets import (
    QApplication,
    QHBoxLayout,
    QLineEdit,
    QListView,
    QMainWindow,
    QPushButton,
    QVBoxLayout,
    QWidget,
)


class TodoListModel(QAbstractListModel):
    def __init__(self, items: list[str] | None = None) -> None:
        super().__init__()
        self._items: list[str] = items or []

    def rowCount(self, parent: QModelIndex | QPersistentModelIndex = QModelIndex()) -> int:
        if parent.isValid():
            return 0
        return len(self._items)

    def data(
        self,
        index: QModelIndex | QPersistentModelIndex,
        role: int = Qt.ItemDataRole.DisplayRole,
    ) -> Any:
        if not index.isValid() or not (0 <= index.row() < len(self._items)):
            return None

        text = self._items[index.row()]
        if role == Qt.ItemDataRole.DisplayRole:
            return text
        if role == Qt.ItemDataRole.ForegroundRole and text.startswith("[완료]"):
            return QColor("#64748b")
        return None

    def add_item(self, text: str) -> None:
        row = len(self._items)
        self.beginInsertRows(QModelIndex(), row, row)
        self._items.append(text)
        self.endInsertRows()

    def remove_row(self, row: int) -> None:
        if not (0 <= row < len(self._items)):
            return
        self.beginRemoveRows(QModelIndex(), row, row)
        del self._items[row]
        self.endRemoveRows()


class TodoWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QAbstractListModel 할 일 목록")
        self.resize(400, 340)

        self.model = TodoListModel(["[완료] PySide6 설치", "QTableView 예제 작성", "배포 테스트"])
        self.view = QListView()
        self.view.setModel(self.model)

        self.input_edit = QLineEdit()
        self.input_edit.setPlaceholderText("새 할 일을 입력하세요")
        add_btn = QPushButton("추가")
        del_btn = QPushButton("선택 삭제")

        add_btn.clicked.connect(self._on_add)
        del_btn.clicked.connect(self._on_delete)
        self.input_edit.returnPressed.connect(self._on_add)

        top = QHBoxLayout()
        top.addWidget(self.input_edit)
        top.addWidget(add_btn)

        container = QWidget()
        layout = QVBoxLayout(container)
        layout.addLayout(top)
        layout.addWidget(self.view)
        layout.addWidget(del_btn)
        self.setCentralWidget(container)

    def _on_add(self) -> None:
        text = self.input_edit.text().strip()
        if text:
            self.model.add_item(text)
            self.input_edit.clear()

    def _on_delete(self) -> None:
        index = self.view.currentIndex()
        if index.isValid():
            self.model.remove_row(index.row())


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = TodoWindow()
    window.show()
    sys.exit(app.exec())
```

> **주의**: 행을 추가하거나 삭제할 때는 반드시 **`beginInsertRows()` / `endInsertRows()`**, **`beginRemoveRows()` / `endRemoveRows()`** 쌍으로 감싸야 합니다. 이 알림을 생략하면 뷰가 내부 캐시를 갱신하지 못해 화면이 깨지거나 앱이 충돌할 수 있습니다.

## 3. `QAbstractTableModel`: 표 데이터와 인라인 편집

행과 열이 있는 표 데이터는 `QAbstractTableModel`을 상속합니다.

필수 메서드:
- `rowCount()`
- `columnCount()`
- `data()`
- `headerData()` (권장: 열 제목 표시)

편집까지 지원하려면 추가로 다음 두 메서드를 재정의합니다.
- `flags()`: `Qt.ItemFlag.ItemIsEditable` 포함
- `setData()`: 값 변경 후 `self.dataChanged.emit(index, index, [role])` 방출

다음 예제는 `dataclass` 리스트를 보관하고, 정렬·검색·커스텀 델리게이트까지 연결할 수 있는 탄탄한 테이블 모델입니다.

```python
from dataclasses import dataclass
from typing import Any
from PySide6.QtCore import (
    QAbstractTableModel,
    QModelIndex,
    QPersistentModelIndex,
    Qt,
)
from PySide6.QtGui import QColor


@dataclass
class Task:
    title: str
    owner: str
    status: str
    progress: int  # 0 ~ 100


class TaskTableModel(QAbstractTableModel):
    HEADERS = ("작업명", "담당자", "상태", "진행률")

    def __init__(self, tasks: list[Task]) -> None:
        super().__init__()
        self._tasks = tasks

    def rowCount(self, parent: QModelIndex | QPersistentModelIndex = QModelIndex()) -> int:
        return 0 if parent.isValid() else len(self._tasks)

    def columnCount(self, parent: QModelIndex | QPersistentModelIndex = QModelIndex()) -> int:
        return 0 if parent.isValid() else len(self.HEADERS)

    def headerData(
        self,
        section: int,
        orientation: Qt.Orientation,
        role: int = Qt.ItemDataRole.DisplayRole,
    ) -> Any:
        if role != Qt.ItemDataRole.DisplayRole:
            return None
        if orientation == Qt.Orientation.Horizontal:
            return self.HEADERS[section]
        return str(section + 1)

    def data(
        self,
        index: QModelIndex | QPersistentModelIndex,
        role: int = Qt.ItemDataRole.DisplayRole,
    ) -> Any:
        if not index.isValid():
            return None

        task = self._tasks[index.row()]
        col = index.column()

        if role in (Qt.ItemDataRole.DisplayRole, Qt.ItemDataRole.EditRole):
            if col == 0:
                return task.title
            if col == 1:
                return task.owner
            if col == 2:
                return task.status
            if col == 3:
                return task.progress

        if role == Qt.ItemDataRole.TextAlignmentRole:
            if col in (2, 3):
                return Qt.AlignmentFlag.AlignCenter
            return Qt.AlignmentFlag.AlignVCenter | Qt.AlignmentFlag.AlignLeft

        if role == Qt.ItemDataRole.ForegroundRole and col == 2:
            colors = {
                "완료": "#15803d",
                "진행 중": "#1d4ed8",
                "대기": "#64748b",
            }
            if task.status in colors:
                return QColor(colors[task.status])

        return None

    def flags(self, index: QModelIndex | QPersistentModelIndex) -> Qt.ItemFlag:
        if not index.isValid():
            return Qt.ItemFlag.NoItemFlags
        return (
            Qt.ItemFlag.ItemIsEnabled
            | Qt.ItemFlag.ItemIsSelectable
            | Qt.ItemFlag.ItemIsEditable
        )

    def setData(
        self,
        index: QModelIndex | QPersistentModelIndex,
        value: Any,
        role: int = Qt.ItemDataRole.EditRole,
    ) -> bool:
        if not index.isValid() or role != Qt.ItemDataRole.EditRole:
            return False

        task = self._tasks[index.row()]
        col = index.column()

        if col == 0:
            task.title = str(value).strip()
        elif col == 1:
            task.owner = str(value).strip()
        elif col == 2:
            task.status = str(value)
        elif col == 3:
            try:
                num = int(value)
            except (TypeError, ValueError):
                return False
            task.progress = max(0, min(100, num))
        else:
            return False

        self.dataChanged.emit(index, index, [Qt.ItemDataRole.DisplayRole, role])
        return True
```

`data()`에서 `DisplayRole`과 `EditRole`을 함께 처리해 두면, 셀을 더블 클릭해 편집기를 열었을 때 기존 값이 빈 칸이 아니라 현재 값으로 채워진 상태에서 편집을 시작합니다.

## 4. `QSortFilterProxyModel`: 원본을 건드리지 않는 검색·정렬

원본 리스트를 직접 정렬하거나 필터링하면 되돌리기 어렵고, 필터가 해제될 때 데이터를 다시 불러와야 합니다. **`QSortFilterProxyModel`**을 모델과 뷰 사이에 끼워 넣으면 원본 모델은 그대로 둔 채 검색과 정렬을 즉시 처리할 수 있습니다.

- `proxy.setSourceModel(model)`로 원본 연결
- `view.setModel(proxy)`로 뷰에 프록시 연결
- `view.setSortingEnabled(True)`로 열 헤더 클릭 정렬 활성화
- `proxy.setFilterKeyColumn(-1)`로 모든 열 검색 (특정 열만 검색하려면 `0`, `1` 등 지정)
- `proxy.setFilterCaseSensitivity(Qt.CaseSensitivity.CaseInsensitive)`로 대소문자 무시

> **중요**: 프록시 모델을 사용할 때 뷰에서 선택한 `index`는 **프록시 인덱스**입니다. 원본 모델의 데이터를 직접 수정하거나 행을 삭제하려면 반드시 `source_index = proxy.mapToSource(proxy_index)`로 변환해야 합니다.

## 5. 커스텀 델리게이트(`QStyledItemDelegate`)

기본 델리게이트는 모든 값을 평범한 텍스트와 `QLineEdit`으로 표현합니다. **`QStyledItemDelegate`**를 상속하면 셀을 진행률 막대(`QStyleOptionProgressBar`)로 그리거나, 편집 시 `QComboBox`나 `QSpinBox`를 띄우는 등 세련된 테이블을 만들 수 있습니다.

다음은 `진행률` 열(3번 열)을 진행률 막대로 그리고, `상태` 열(2번 열)을 편집할 때 드롭다운 콤보박스를 보여주는 두 가지 델리게이트입니다.

```python
from PySide6.QtCore import QAbstractItemModel, QModelIndex, Qt
from PySide6.QtGui import QPainter
from PySide6.QtWidgets import (
    QApplication,
    QComboBox,
    QStyle,
    QStyledItemDelegate,
    QStyleOptionProgressBar,
    QStyleOptionViewItem,
    QWidget,
)


class ProgressBarDelegate(QStyledItemDelegate):
    def paint(
        self,
        painter: QPainter,
        option: QStyleOptionViewItem,
        index: QModelIndex,
    ) -> None:
        value = index.data(Qt.ItemDataRole.DisplayRole)
        if not isinstance(value, (int, float)):
            super().paint(painter, option, index)
            return

        progress = QStyleOptionProgressBar()
        progress.rect = option.rect.adjusted(4, 4, -4, -4)
        progress.minimum = 0
        progress.maximum = 100
        progress.progress = int(value)
        progress.text = f"{int(value)}%"
        progress.textVisible = True
        progress.textAlignment = Qt.AlignmentFlag.AlignCenter

        QApplication.style().drawControl(
            QStyle.ControlElement.CE_ProgressBar, progress, painter
        )


class StatusComboDelegate(QStyledItemDelegate):
    OPTIONS = ("대기", "진행 중", "완료")

    def createEditor(
        self,
        parent: QWidget,
        option: QStyleOptionViewItem,
        index: QModelIndex,
    ) -> QWidget:
        combo = QComboBox(parent)
        combo.addItems(self.OPTIONS)
        return combo

    def setEditorData(self, editor: QWidget, index: QModelIndex) -> None:
        if isinstance(editor, QComboBox):
            current = str(index.data(Qt.ItemDataRole.EditRole) or "대기")
            pos = editor.findText(current)
            if pos >= 0:
                editor.setCurrentIndex(pos)

    def setModelData(
        self,
        editor: QWidget,
        model: QAbstractItemModel,
        index: QModelIndex,
    ) -> None:
        if isinstance(editor, QComboBox):
            model.setData(index, editor.currentText(), Qt.ItemDataRole.EditRole)
```

## 6. 통합 실행 예제: 검색·정렬·델리게이트 작업 보드

앞서 작성한 `TaskTableModel`, `QSortFilterProxyModel`, `ProgressBarDelegate`, `StatusComboDelegate`를 한 화면에 조립한 완전한 실행 예제입니다.

```python
import sys
from PySide6.QtCore import QSortFilterProxyModel, Qt
from PySide6.QtWidgets import (
    QApplication,
    QHBoxLayout,
    QHeaderView,
    QLabel,
    QLineEdit,
    QMainWindow,
    QTableView,
    QVBoxLayout,
    QWidget,
)

# 위에서 정의한 Task, TaskTableModel, ProgressBarDelegate, StatusComboDelegate를 임포트했다고 가정합니다.


class TaskBoardWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("Model/View 작업 관리 보드")
        self.resize(700, 420)

        tasks = [
            Task("요구사항 정의서 작성", "김민수", "완료", 100),
            Task("DB 스키마 설계", "이서연", "완료", 100),
            Task("메인 화면 UI 구현", "박지훈", "진행 중", 65),
            Task("CSV 내보내기 기능", "최유진", "진행 중", 40),
            Task("통합 테스트 시나리오", "정현우", "대기", 10),
        ]

        self.model = TaskTableModel(tasks)
        self.proxy = QSortFilterProxyModel(self)
        self.proxy.setSourceModel(self.model)
        self.proxy.setFilterKeyColumn(-1)
        self.proxy.setFilterCaseSensitivity(Qt.CaseSensitivity.CaseInsensitive)

        self.table = QTableView()
        self.table.setModel(self.proxy)
        self.table.setSortingEnabled(True)
        self.table.setAlternatingRowColors(True)
        self.table.setSelectionBehavior(QTableView.SelectionBehavior.SelectRows)
        self.table.horizontalHeader().setSectionResizeMode(0, QHeaderView.ResizeMode.Stretch)
        self.table.setItemDelegateForColumn(2, StatusComboDelegate(self.table))
        self.table.setItemDelegateForColumn(3, ProgressBarDelegate(self.table))

        self.search_edit = QLineEdit()
        self.search_edit.setPlaceholderText("작업명·담당자·상태 검색...")
        self.search_edit.textChanged.connect(self.proxy.setFilterFixedString)

        top_bar = QHBoxLayout()
        top_bar.addWidget(QLabel("검색:"))
        top_bar.addWidget(self.search_edit)

        container = QWidget()
        layout = QVBoxLayout(container)
        layout.addLayout(top_bar)
        layout.addWidget(self.table)
        self.setCentralWidget(container)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = TaskBoardWindow()
    window.show()
    sys.exit(app.exec())
```

실행 후 다음을 직접 확인해 보세요.

1. 검색창에 `진행`을 입력하면 해당 행만 즉시 남습니다.
2. `진행률` 열 헤더를 클릭하면 숫자 기준으로 오름차순/내림차순 정렬됩니다.
3. `상태` 열 셀을 더블 클릭하면 드롭다운 콤보박스가 열리고, 값을 바꾸면 글자색도 함께 바뀝니다.
4. `진행률` 열 셀을 더블 클릭해 숫자를 `90`으로 바꾸면 진행률 막대가 바로 다시 그려집니다.

> **팁**: `QTableView.setItemDelegateForColumn(col, delegate)`를 사용할 때 델리게이트의 부모(`self.table`)를 지정해 두면 Python 가비지 컬렉터에 의해 델리게이트가 조기 해제되는 버그를 방지할 수 있습니다.

## 요약

- Qt Model/View 아키텍처는 데이터(Model), 화면(View), 셀 표현·편집(Delegate)을 분리해 대용량 데이터와 복잡한 UI를 깔끔하게 유지합니다.
- `QAbstractListModel`은 `rowCount()`와 `data()`, `QAbstractTableModel`은 여기에 `columnCount()`와 `headerData()`를 구현합니다.
- 행 추가/삭제는 `beginInsertRows()`/`endInsertRows()`, `beginRemoveRows()`/`endRemoveRows()`로 감싸고, 값 수정은 `dataChanged` 시그널을 방출해야 뷰가 정확히 갱신됩니다.
- `QSortFilterProxyModel`을 모델과 뷰 사이에 배치하면 원본 데이터를 수정하지 않고 실시간 필터링과 정렬을 적용할 수 있습니다.
- `QStyledItemDelegate`의 `paint()`와 `createEditor()`/`setEditorData()`/`setModelData()`를 재정의해 커스텀 렌더링과 편집 위젯을 구현합니다.

## 연습문제

1. `TaskTableModel`에 "우선순위(높음/보통/낮음)" 열을 추가하고, `QComboBox` 델리게이트로 편집할 수 있게 확장해 보세요.
2. `StatusComboDelegate`를 사용할 때 상태가 `"완료"`로 변경되면 해당 행의 `진행률`을 자동으로 `100`으로 업데이트하도록 `setData()`를 수정해 보세요.
3. `QSortFilterProxyModel`의 서브클래스를 만들고 `filterAcceptsRow()`를 재정의해 "진행률이 50% 이상인 작업만 보기" 체크박스 필터를 추가해 보세요.
4. 선택된 행을 삭제하는 버튼을 추가하되, 반드시 `proxy.mapToSource(index)`로 원본 인덱스를 구해 삭제하도록 구현해 보세요.
5. `10000`개의 임의 행을 `TaskTableModel`에 넣어 실행하고, 스크롤과 정렬이 얼마나 부드럽게 동작하는지 직접 체감해 보세요.

---

📖 [◀ 이전: 9장. 이벤트 처리와 드래그 앤 드롭](ch09-이벤트처리와드래그앤드롭.md) | [목차](00-목차.md) | [다음: 11장. QPainter 커스텀 드로잉과 QGraphicsView ▶](ch11-QPainter와QGraphicsView.md)
