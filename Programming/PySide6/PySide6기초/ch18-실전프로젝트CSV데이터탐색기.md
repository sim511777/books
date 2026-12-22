# 18장. 실전 프로젝트: CSV 데이터 탐색기

📖 [◀ 이전: 17장. 테스트, 디버깅과 실행 파일 패키징](ch17-테스트디버깅과패키징.md) | [목차](00-목차.md) | [다음: 부록. PySide6 빠른 참조 ▶](appendix-부록.md)

---

지금까지 배운 PySide6의 핵심 기술을 하나로 모아 실무에서 바로 활용할 수 있는 **CSV 데이터 탐색기**를 완성해 봅시다. 이 프로젝트는 다음 요소를 모두 통합합니다.

- **`QAbstractTableModel` + `QSortFilterProxyModel`**: 수만 행의 CSV 데이터를 부드럽게 표시하고, 실시간 검색·정렬을 수행합니다.
- **`QThread` 비동기 로더**: 파일 읽기 도중 UI가 멈추지 않으며, 진행률 표시와 취소를 지원합니다.
- **Matplotlib 차트 임베드**: 선택한 숫자형 컬럼의 히스토그램을 탭에서 즉시 시각화합니다.
- **라이트/다크 QSS 테마 전환 & `QSettings`**: 사용자가 고른 테마와 창 크기를 다음 실행 때도 기억합니다.

---

## 18.1 프로젝트 구조 설계

코드를 한 파일에 몰아넣지 않고 역할별로 모듈을 분리하면 테스트와 유지보수가 훨씬 쉬워집니다.

```text
csv_explorer/
├── main.py          # QApplication, QMainWindow, 메뉴/툴바, 테마·설정
├── model.py         # CsvTableModel (QAbstractTableModel)
├── worker.py        # CsvLoaderWorker (QThread 비동기 로딩)
├── chart.py         # HistogramCanvas (Matplotlib 임베드)
└── themes.py        # 라이트/다크 QSS 문자열
```

필요한 패키지를 설치합니다.

```bash
pip install PySide6 matplotlib
```

---

## 18.2 데이터 모델: `model.py`

CSV 데이터를 파이썬 `list[list[str]]`로 보관하는 경량 `QAbstractTableModel`을 구현합니다. `beginResetModel()` / `endResetModel()` 쌍을 사용하면 대량의 데이터를 한 번에 교체해도 뷰가 안전하게 갱신됩니다.

```python
# model.py
from __future__ import annotations

from PySide6.QtCore import QAbstractTableModel, QModelIndex, Qt


class CsvTableModel(QAbstractTableModel):
    def __init__(self, parent=None) -> None:
        super().__init__(parent)
        self._headers: list[str] = []
        self._rows: list[list[str]] = []

    def load_data(self, headers: list[str], rows: list[list[str]]) -> None:
        self.beginResetModel()
        self._headers = headers
        self._rows = rows
        self.endResetModel()

    def headers(self) -> list[str]:
        return list(self._headers)

    def column_values(self, col_index: int) -> list[float]:
        """지정한 열에서 숫자로 변환 가능한 값만 추출합니다."""
        values: list[float] = []
        for row in self._rows:
            if col_index >= len(row):
                continue
            raw = row[col_index].strip()
            if not raw:
                continue
            try:
                values.append(float(raw.replace(",", "")))
            except ValueError:
                continue
        return values

    def rowCount(self, parent: QModelIndex = QModelIndex()) -> int:
        return 0 if parent.isValid() else len(self._rows)

    def columnCount(self, parent: QModelIndex = QModelIndex()) -> int:
        return 0 if parent.isValid() else len(self._headers)

    def data(self, index: QModelIndex, role: int = Qt.ItemDataRole.DisplayRole):
        if not index.isValid():
            return None
        row = self._rows[index.row()]
        col = index.column()
        if col >= len(row):
            return None

        if role == Qt.ItemDataRole.DisplayRole:
            return row[col]
        if role == Qt.ItemDataRole.TextAlignmentRole:
            text = row[col].strip().replace(",", "")
            try:
                float(text)
                return int(
                    Qt.AlignmentFlag.AlignRight | Qt.AlignmentFlag.AlignVCenter
                )
            except ValueError:
                return int(
                    Qt.AlignmentFlag.AlignLeft | Qt.AlignmentFlag.AlignVCenter
                )
        return None

    def headerData(
        self,
        section: int,
        orientation: Qt.Orientation,
        role: int = Qt.ItemDataRole.DisplayRole,
    ):
        if role != Qt.ItemDataRole.DisplayRole:
            return None
        if orientation == Qt.Orientation.Horizontal:
            if 0 <= section < len(self._headers):
                return self._headers[section]
            return None
        return str(section + 1)
```

숫자 값처럼 보이는 셀은 자동으로 오른쪽 정렬되도록 `TextAlignmentRole`을 처리했습니다.

---

## 18.3 비동기 CSV 로더: `worker.py`

13장에서 배운 워커 객체 + `moveToThread` 패턴을 적용합니다. 파일 크기를 기준으로 진행률(0~100)을 1,000행 단위로 보고하고, 취소 플래그가 켜지면 안전하게 중단합니다.

```python
# worker.py
from __future__ import annotations

import csv
from pathlib import Path

from PySide6.QtCore import QObject, Signal, Slot


class CsvLoaderWorker(QObject):
    progress = Signal(int)
    loaded = Signal(list, list, str)  # headers, rows, file_name
    failed = Signal(str)
    cancelled = Signal()

    def __init__(self, file_path: Path) -> None:
        super().__init__()
        self._file_path = file_path
        self._is_cancelled = False

    def cancel(self) -> None:
        self._is_cancelled = True

    @Slot()
    def run(self) -> None:
        try:
            total_size = max(self._file_path.stat().st_size, 1)
            headers: list[str] = []
            rows: list[list[str]] = []
            bytes_read = 0

            with self._file_path.open("r", encoding="utf-8-sig", newline="") as f:
                reader = csv.reader(f)
                first = next(reader, None)
                if first is None:
                    self.loaded.emit([], [], self._file_path.name)
                    return
                headers = first
                bytes_read += len(",".join(first).encode("utf-8")) + 1

                for idx, row in enumerate(reader, start=1):
                    if self._is_cancelled:
                        self.cancelled.emit()
                        return
                    rows.append(row)
                    bytes_read += len(",".join(row).encode("utf-8")) + 1

                    if idx % 1000 == 0:
                        percent = min(int(bytes_read * 100 / total_size), 99)
                        self.progress.emit(percent)

            self.progress.emit(100)
            self.loaded.emit(headers, rows, self._file_path.name)
        except Exception as exc:
            self.failed.emit(f"CSV 파일을 읽지 못했습니다:\n{exc}")
```

`encoding="utf-8-sig"`를 사용하면 엑셀에서 저장한 UTF-8 BOM 포함 CSV 파일의 첫 번째 헤더 앞에 `\ufeff` 문자가 달라붙는 문제를 깔끔하게 방지할 수 있습니다.

---

## 18.4 Matplotlib 히스토그램 캔버스: `chart.py`

12장의 `FigureCanvasQTAgg`를 재사용해 선택한 숫자형 컬럼의 분포를 히스토그램으로 그립니다. 테마가 바뀔 때 배경색과 글자색도 함께 갱신되도록 `apply_theme()` 메서드를 제공합니다.

```python
# chart.py
from __future__ import annotations

from matplotlib.backends.backend_qtagg import FigureCanvasQTAgg
from matplotlib.figure import Figure


class HistogramCanvas(FigureCanvasQTAgg):
    def __init__(self, parent=None) -> None:
        self.figure = Figure(figsize=(6, 4), tight_layout=True)
        self.ax = self.figure.add_subplot(111)
        super().__init__(self.figure)
        self.setParent(parent)
        self._dark = False
        self._last_column = ""
        self._last_values: list[float] = []
        self.show_placeholder("CSV 파일을 열고 숫자형 컬럼을 선택하세요.")

    def show_placeholder(self, message: str) -> None:
        self.ax.clear()
        self._style_axes()
        self.ax.text(
            0.5,
            0.5,
            message,
            ha="center",
            va="center",
            transform=self.ax.transAxes,
            color="#E9ECEF" if self._dark else "#495057",
        )
        self.ax.set_xticks([])
        self.ax.set_yticks([])
        self.draw_idle()

    def plot_histogram(self, column_name: str, values: list[float]) -> None:
        self._last_column = column_name
        self._last_values = values

        if not values:
            self.show_placeholder(f"'{column_name}' 컬럼에 숫자 데이터가 없습니다.")
            return

        self.ax.clear()
        self._style_axes()
        bar_color = "#4DABF7" if self._dark else "#1C7ED6"
        self.ax.hist(values, bins=20, color=bar_color, edgecolor="white", alpha=0.85)
        self.ax.set_title(f"{column_name} 분포 (n={len(values):,})")
        self.ax.set_xlabel(column_name)
        self.ax.set_ylabel("빈도")
        self.ax.grid(True, linestyle="--", alpha=0.35)
        self.draw_idle()

    def apply_theme(self, dark: bool) -> None:
        self._dark = dark
        if self._last_values:
            self.plot_histogram(self._last_column, self._last_values)
        else:
            self._style_axes()
            self.draw_idle()

    def _style_axes(self) -> None:
        bg = "#1E1E2E" if self._dark else "#FFFFFF"
        fg = "#E9ECEF" if self._dark else "#212529"
        self.figure.patch.set_facecolor(bg)
        self.ax.set_facecolor(bg)
        self.ax.title.set_color(fg)
        self.ax.xaxis.label.set_color(fg)
        self.ax.yaxis.label.set_color(fg)
        self.ax.tick_params(colors=fg)
        for spine in self.ax.spines.values():
            spine.set_color("#495057" if self._dark else "#ADB5BD")
```

---

## 18.5 라이트/다크 QSS 테마: `themes.py`

```python
# themes.py
LIGHT_QSS = """
QMainWindow, QWidget {
    background-color: #F8F9FA;
    color: #212529;
    font-size: 13px;
}
QLineEdit, QComboBox, QTableView {
    background-color: #FFFFFF;
    border: 1px solid #CED4DA;
    border-radius: 4px;
    padding: 4px;
}
QHeaderView::section {
    background-color: #E9ECEF;
    padding: 5px;
    border: none;
    border-right: 1px solid #CED4DA;
    font-weight: bold;
}
QPushButton {
    background-color: #1C7ED6;
    color: #FFFFFF;
    border: none;
    border-radius: 4px;
    padding: 6px 12px;
}
QPushButton:hover { background-color: #1971C2; }
QPushButton:disabled { background-color: #ADB5BD; }
"""

DARK_QSS = """
QMainWindow, QWidget {
    background-color: #1E1E2E;
    color: #E9ECEF;
    font-size: 13px;
}
QLineEdit, QComboBox, QTableView {
    background-color: #2B2B3D;
    color: #E9ECEF;
    border: 1px solid #495057;
    border-radius: 4px;
    padding: 4px;
}
QHeaderView::section {
    background-color: #34344A;
    color: #E9ECEF;
    padding: 5px;
    border: none;
    border-right: 1px solid #495057;
    font-weight: bold;
}
QPushButton {
    background-color: #339AF0;
    color: #FFFFFF;
    border: none;
    border-radius: 4px;
    padding: 6px 12px;
}
QPushButton:hover { background-color: #228BE6; }
QPushButton:disabled { background-color: #495057; }
"""
```

---

## 18.6 메인 윈도우 통합: `main.py`

이제 `QMainWindow` 안에서 테이블 탭, 차트 탭, 검색 필터, 비동기 로딩 진행 표시줄, 테마 전환 액션을 모두 연결합니다.

```python
# main.py
from __future__ import annotations

from pathlib import Path
import sys

from PySide6.QtCore import QSettings, QSortFilterProxyModel, QThread, Qt
from PySide6.QtGui import QAction
from PySide6.QtWidgets import (
    QApplication,
    QComboBox,
    QFileDialog,
    QHBoxLayout,
    QLabel,
    QLineEdit,
    QMainWindow,
    QMessageBox,
    QProgressBar,
    QPushButton,
    QTableView,
    QTabWidget,
    QVBoxLayout,
    QWidget,
)

from chart import HistogramCanvas
from model import CsvTableModel
from themes import DARK_QSS, LIGHT_QSS
from worker import CsvLoaderWorker


class CsvExplorerWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("CSV 데이터 탐색기")
        self.settings = QSettings("PySide6Book", "CsvExplorer")

        self._dark_mode: bool = self.settings.value("dark_mode", False, type=bool)
        self._thread: QThread | None = None
        self._worker: CsvLoaderWorker | None = None

        self.model = CsvTableModel(self)
        self.proxy = QSortFilterProxyModel(self)
        self.proxy.setSourceModel(self.model)
        self.proxy.setFilterKeyColumn(-1)  # 모든 컬럼 검색
        self.proxy.setFilterCaseSensitivity(Qt.CaseSensitivity.CaseInsensitive)

        self._build_ui()
        self._build_menu()
        self._apply_theme(self._dark_mode)
        self._restore_geometry()

    def _build_ui(self) -> None:
        central = QWidget()
        root = QVBoxLayout(central)

        # 상단 컨트롤 바
        toolbar_row = QHBoxLayout()
        self.search_edit = QLineEdit()
        self.search_edit.setPlaceholderText("전체 컬럼 검색...")
        self.search_edit.textChanged.connect(self._on_filter_changed)

        self.cancel_btn = QPushButton("로딩 취소")
        self.cancel_btn.setEnabled(False)
        self.cancel_btn.clicked.connect(self._cancel_loading)

        toolbar_row.addWidget(QLabel("필터:"))
        toolbar_row.addWidget(self.search_edit)
        toolbar_row.addWidget(self.cancel_btn)
        root.addLayout(toolbar_row)

        # 탭 위젯 (데이터 테이블 / 히스토그램 차트)
        self.tabs = QTabWidget()

        self.table = QTableView()
        self.table.setModel(self.proxy)
        self.table.setSortingEnabled(True)
        self.table.setAlternatingRowColors(True)
        self.tabs.addTab(self.table, "데이터 테이블")

        chart_page = QWidget()
        chart_layout = QVBoxLayout(chart_page)
        col_row = QHBoxLayout()
        self.column_combo = QComboBox()
        self.column_combo.currentIndexChanged.connect(self._update_chart)
        col_row.addWidget(QLabel("시각화 컬럼:"))
        col_row.addWidget(self.column_combo)
        col_row.addStretch()
        chart_layout.addLayout(col_row)

        self.canvas = HistogramCanvas()
        chart_layout.addWidget(self.canvas)
        self.tabs.addTab(chart_page, "히스토그램")

        root.addWidget(self.tabs)
        self.setCentralWidget(central)

        # 상태 표시줄 + 진행률 바
        self.progress_bar = QProgressBar()
        self.progress_bar.setFixedWidth(180)
        self.progress_bar.setVisible(False)
        self.statusBar().addPermanentWidget(self.progress_bar)
        self.statusBar().showMessage("CSV 파일을 열어 시작하세요.")

    def _build_menu(self) -> None:
        file_menu = self.menuBar().addMenu("파일(&F)")

        open_action = QAction("CSV 열기(&O)...", self)
        open_action.setShortcut("Ctrl+O")
        open_action.triggered.connect(self._open_file_dialog)
        file_menu.addAction(open_action)

        file_menu.addSeparator()
        exit_action = QAction("종료(&Q)", self)
        exit_action.setShortcut("Ctrl+Q")
        exit_action.triggered.connect(self.close)
        file_menu.addAction(exit_action)

        view_menu = self.menuBar().addMenu("보기(&V)")
        self.theme_action = QAction("다크 테마", self, checkable=True)
        self.theme_action.setChecked(self._dark_mode)
        self.theme_action.toggled.connect(self._apply_theme)
        view_menu.addAction(self.theme_action)

    def _open_file_dialog(self) -> None:
        path_str, _ = QFileDialog.getOpenFileName(
            self,
            "CSV 파일 선택",
            "",
            "CSV Files (*.csv);;All Files (*)",
        )
        if not path_str:
            return
        self._start_loading(Path(path_str))

    def _start_loading(self, file_path: Path) -> None:
        if self._thread is not None and self._thread.isRunning():
            return

        self._thread = QThread(self)
        self._worker = CsvLoaderWorker(file_path)
        self._worker.moveToThread(self._thread)

        self._thread.started.connect(self._worker.run)
        self._worker.progress.connect(self.progress_bar.setValue)
        self._worker.loaded.connect(self._on_loaded)
        self._worker.failed.connect(self._on_failed)
        self._worker.cancelled.connect(self._on_cancelled)

        for sig in (self._worker.loaded, self._worker.failed, self._worker.cancelled):
            sig.connect(self._thread.quit)
            sig.connect(self._worker.deleteLater)
        self._thread.finished.connect(self._thread.deleteLater)
        self._thread.finished.connect(self._reset_loading_ui)

        self.progress_bar.setValue(0)
        self.progress_bar.setVisible(True)
        self.cancel_btn.setEnabled(True)
        self.statusBar().showMessage(f"로딩 중: {file_path.name}")
        self._thread.start()

    def _cancel_loading(self) -> None:
        if self._worker is not None:
            self._worker.cancel()

    def _on_loaded(self, headers: list[str], rows: list[list[str]], name: str) -> None:
        self.model.load_data(headers, rows)
        self.column_combo.blockSignals(True)
        self.column_combo.clear()
        self.column_combo.addItems(headers)
        self.column_combo.blockSignals(False)
        self._update_chart()
        self.setWindowTitle(f"CSV 데이터 탐색기 - {name}")
        self._update_row_status()

    def _on_failed(self, message: str) -> None:
        QMessageBox.critical(self, "파일 오류", message)
        self.statusBar().showMessage("파일 로딩에 실패했습니다.")

    def _on_cancelled(self) -> None:
        self.statusBar().showMessage("파일 로딩이 취소되었습니다.")

    def _reset_loading_ui(self) -> None:
        self.progress_bar.setVisible(False)
        self.cancel_btn.setEnabled(False)
        self._thread = None
        self._worker = None

    def _on_filter_changed(self, text: str) -> None:
        self.proxy.setFilterFixedString(text)
        self._update_row_status()

    def _update_row_status(self) -> None:
        total = self.model.rowCount()
        shown = self.proxy.rowCount()
        self.statusBar().showMessage(f"표시 행: {shown:,} / 전체 {total:,}행")

    def _update_chart(self) -> None:
        col_index = self.column_combo.currentIndex()
        if col_index < 0:
            return
        headers = self.model.headers()
        values = self.model.column_values(col_index)
        self.canvas.plot_histogram(headers[col_index], values)

    def _apply_theme(self, dark: bool) -> None:
        self._dark_mode = dark
        app = QApplication.instance()
        if app is not None:
            app.setStyleSheet(DARK_QSS if dark else LIGHT_QSS)
        self.canvas.apply_theme(dark)
        self.settings.setValue("dark_mode", dark)

    def _restore_geometry(self) -> None:
        geom = self.settings.value("geometry")
        if geom is not None:
            self.restoreGeometry(geom)
        else:
            self.resize(1000, 650)

    def closeEvent(self, event) -> None:
        self.settings.setValue("geometry", self.saveGeometry())
        if self._worker is not None:
            self._worker.cancel()
        if self._thread is not None and self._thread.isRunning():
            self._thread.quit()
            self._thread.wait(2000)
        super().closeEvent(event)


def main() -> int:
    app = QApplication(sys.argv)
    window = CsvExplorerWindow()
    window.show()
    return app.exec()


if __name__ == "__main__":
    raise SystemExit(main())
```

`closeEvent()`에서 창 크기를 저장하고 실행 중인 스레드를 정리해 두었기 때문에, 사용자가 로딩 도중 창을 닫아도 경고가 뜨거나 좀비 스레드가 남지 않습니다.

---

## 요약

- **`CsvTableModel` + `QSortFilterProxyModel`** 조합으로 대용량 CSV 데이터를 메모리 효율적으로 표시하고, 모든 컬럼에 대한 실시간 필터링·정렬을 구현했습니다.
- **`CsvLoaderWorker` + `QThread`** 패턴으로 파일 로딩을 백그라운드 스레드에 위임하여 진행률 표시와 취소 기능을 제공했습니다.
- **`HistogramCanvas` (`FigureCanvasQTAgg`)**를 탭으로 임베드해 선택한 컬럼의 숫자 분포를 시각화하고 다크/라이트 테마와 동기화했습니다.
- **`QSettings`**와 `closeEvent()`를 통해 테마 설정과 창 위치를 영속화하고 스레드를 안전하게 종료했습니다.

---

## 연습문제

1. **파일 드래그 앤 드롭 지원**: 9장의 내용을 적용해 사용자가 CSV 파일을 창 위에 끌어다 놓으면 즉시 `_start_loading(Path(...))`가 실행되도록 확장해 보세요.
2. **숫자 정렬 개선**: 현재 `QSortFilterProxyModel`은 모든 값을 문자열로 정렬하므로 `"10"`이 `"2"`보다 앞에 옵니다. `lessThan()`을 재정의한 커스텀 프록시 모델을 만들어 숫자형 컬럼은 수치 기준으로 정렬되도록 수정해 보세요.
3. **요약 통계 패널 추가**: 상태 표시줄이나 별도 도크 위젯(`QDockWidget`)에 현재 선택된 컬럼의 개수, 최소, 최대, 평균, 중앙값을 계산해 보여 주는 기능을 추가해 보세요.
4. **자동화 테스트 작성**: 17장의 `pytest-qt`로 `CsvTableModel`의 행/열 수, 검색 필터 결과 행 수, 숫자 정렬 정확성을 검증하는 테스트를 작성해 보세요.
5. **실행 파일 패키징**: `PyInstaller --onedir --windowed`로 CSV 데이터 탐색기를 빌드하고, 샘플 CSV 파일을 열어 테이블·필터·히스토그램·테마 전환이 모두 정상 동작하는지 확인해 보세요.

---

📖 [◀ 이전: 17장. 테스트, 디버깅과 실행 파일 패키징](ch17-테스트디버깅과패키징.md) | [목차](00-목차.md) | [다음: 부록. PySide6 빠른 참조 ▶](appendix-부록.md)
