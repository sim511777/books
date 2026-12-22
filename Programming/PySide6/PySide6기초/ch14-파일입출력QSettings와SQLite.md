# 14장. 파일 입출력, QSettings와 SQLite

📖 [◀ 이전: 13장. QThread, QRunnable과 비동기 작업](ch13-QThread와비동기작업.md) | [목차](00-목차.md) | [다음: 15장. Qt Designer와 .ui 파일 활용 ▶](ch15-QtDesigner와ui파일.md)

---

데스크톱 애플리케이션이 실무에서 신뢰를 얻으려면 사용자가 창 크기나 다크 모드 설정을 바꿨을 때 다음 실행에도 그대로 기억하고, 작업 데이터를 파일이나 로컬 데이터베이스에 안전하게 보관해야 합니다. 반대로 실행 파일 옆의 현재 작업 디렉터리(`./data.db`)에 무작정 파일을 저장하면, Windows의 `Program Files`나 macOS 앱 번들처럼 쓰기 권한이 없는 경로에 설치했을 때 즉시 오류가 발생합니다.

이 장에서는 운영체제별 표준 데이터 경로를 알려주는 `QStandardPaths`, 사용자 설정을 영속화하는 `QSettings`, 그리고 `json`/`csv` 파일 처리와 `sqlite3`·`QSqlDatabase` 로컬 데이터베이스 연동 방법을 체계적으로 익힙니다.

---

## 14.1 QStandardPaths로 OS 표준 경로 얻기

PySide6의 `QStandardPaths`는 Windows, macOS, Linux 각각의 관례에 맞는 사용자 전용 디렉터리 경로를 자동으로 반환합니다. `app.setOrganizationName()`과 `app.setApplicationName()`을 먼저 설정해 두면, 앱 이름에 맞춘 전용 하위 폴더 경로를 얻을 수 있습니다.

| 열거형 상수 (`StandardLocation`) | 용도 | Windows 예시 |
| --- | --- | --- |
| `AppDataLocation` | 앱 영구 데이터(SQLite DB, 캐시 외 파일) | `%APPDATA%\<Org>\<App>` |
| `AppConfigLocation` | 사용자 설정 파일(`config.ini`, `settings.json`) | `%LOCALAPPDATA%\<Org>\<App>` |
| `CacheLocation` | 재생성 가능한 임시 캐시(썸네일 등) | `%LOCALAPPDATA%\<Org>\<App>\cache` |
| `DocumentsLocation` | 사용자 문서 폴더 | `C:\Users\<User>\Documents` |
| `TempLocation` | OS 임시 파일 폴더 | `%TEMP%` |

다음 함수는 앱 전용 데이터 폴더를 구하고, 아직 폴더가 없다면 자동으로 생성한 뒤 `pathlib.Path` 객체로 반환합니다.

```python
from pathlib import Path
from PySide6.QtCore import QStandardPaths
from PySide6.QtWidgets import QApplication


def get_app_data_dir() -> Path:
    """OS 표준 앱 데이터 디렉터리를 반환하고 필요 시 생성합니다."""
    raw_path = QStandardPaths.writableLocation(
        QStandardPaths.StandardLocation.AppDataLocation
    )
    path = Path(raw_path)
    path.mkdir(parents=True, exist_ok=True)
    return path


if __name__ == "__main__":
    app = QApplication([])
    app.setOrganizationName("MyStudio")
    app.setApplicationName("NoteKeeper")

    data_dir = get_app_data_dir()
    print("데이터 폴더:", data_dir)
    print("DB 파일 경로:", data_dir / "notes.db")
```

> **참고**: `QStandardPaths.writableLocation()`은 경로 문자열만 반환할 뿐 **실제 폴더를 만들어 주지 않습니다**. 반드시 `path.mkdir(parents=True, exist_ok=True)`로 디렉터리를 생성한 뒤 파일을 열어야 합니다.

---

## 14.2 QSettings로 사용자 설정과 창 상태 저장

`QSettings`는 간단한 키-값(Key-Value) 형태의 앱 설정을 OS 표준 저장소에 저장하고 읽어 오는 클래스입니다.

- **Windows**: 레지스트리 (`HKEY_CURRENT_USER\Software\<Org>\<App>`)
- **macOS**: `~/Library/Preferences/` 아래 `.plist` 파일
- **Linux**: `~/.config/<Org>/<App>.conf` (INI 형식)

만약 OS에 관계없이 사람이 직접 열어 보기 쉬운 **INI 파일**로 통일하고 싶다면, `QSettings(str(ini_path), QSettings.Format.IniFormat)`처럼 파일 경로와 포맷을 명시하면 됩니다.

### value() 사용 시 반드시 type을 지정하자

`QSettings`가 INI 파일로 값을 저장했다가 다시 읽어올 때, 불리언(`True`/`False`)이나 정수(`12`)가 문자열(`"true"`, `"12"`)로 반환되는 경우가 있습니다. Python에서 문자열 `"false"`는 `bool("false") == True`로 평가되어 치명적인 버그가 됩니다. 따라서 `settings.value()`를 호출할 때는 항상 **`type=` 키워드 인자**를 명시하세요.

```python
dark_mode = settings.value("ui/dark_mode", False, type=bool)
font_size = settings.value("editor/font_size", 12, type=int)
recent_files = settings.value("files/recent", [], type=list)
```

### 창 위치·크기 및 툴바 상태 저장/복원

`QMainWindow`는 `saveGeometry()`/`restoreGeometry()`와 `saveState()`/`restoreState()`를 기본 제공합니다. 이 바이트 배열을 `QSettings`에 저장해 두면, 사용자가 창을 옮기고 도크 패널을 배치한 상태가 그대로 복원됩니다.

```python
import sys
from PySide6.QtCore import QByteArray, QSettings
from PySide6.QtGui import QCloseEvent
from PySide6.QtWidgets import (
    QApplication, QCheckBox, QLabel, QMainWindow, QSpinBox, QVBoxLayout, QWidget,
)


class SettingsDemoWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QSettings 저장/복원 예제")
        self.settings = QSettings("MyStudio", "SettingsDemo")

        self.dark_check = QCheckBox("다크 모드 사용")
        self.font_spin = QSpinBox()
        self.font_spin.setRange(8, 32)
        self.font_spin.setSuffix(" pt")

        info = QLabel("창 크기와 옵션을 바꾼 뒤 앱을 닫고 다시 실행해 보세요.")

        layout = QVBoxLayout()
        layout.addWidget(info)
        layout.addWidget(self.dark_check)
        layout.addWidget(self.font_spin)

        container = QWidget()
        container.setLayout(layout)
        self.setCentralWidget(container)

        self._load_settings()

    def _load_settings(self) -> None:
        geometry = self.settings.value("window/geometry")
        if isinstance(geometry, QByteArray):
            self.restoreGeometry(geometry)
        else:
            self.resize(420, 200)

        dark_mode = self.settings.value("ui/dark_mode", False, type=bool)
        font_size = self.settings.value("ui/font_size", 12, type=int)
        self.dark_check.setChecked(dark_mode)
        self.font_spin.setValue(font_size)

    def _save_settings(self) -> None:
        self.settings.setValue("window/geometry", self.saveGeometry())
        self.settings.setValue("ui/dark_mode", self.dark_check.isChecked())
        self.settings.setValue("ui/font_size", self.font_spin.value())
        self.settings.sync()  # 즉시 디스크에 기록

    def closeEvent(self, event: QCloseEvent) -> None:
        self._save_settings()
        super().closeEvent(event)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    win = SettingsDemoWindow()
    win.show()
    sys.exit(app.exec())
```

---

## 14.3 JSON과 CSV 파일 입출력

PySide6에는 `QFile`과 `QJsonDocument`도 있지만, Python으로 작성할 때는 표준 라이브러리인 `pathlib`, `json`, `csv`를 사용하는 것이 훨씬 간결하고 파이썬답습니다(Pythonic). 다만 GUI 앱에서는 **한글 인코딩**, **Excel 호환성**, 그리고 **예외 안내**에 주의해야 합니다.

### JSON 저장 및 불러오기

```python
import json
from pathlib import Path
from typing import Any


def save_json(path: Path, data: Any) -> None:
    """UTF-8 인코딩으로 보기 좋게 들여쓴 JSON 파일을 저장합니다."""
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)


def load_json(path: Path, default: Any = None) -> Any:
    """JSON 파일을 읽어 반환합니다. 파일이 없으면 기본값을 반환합니다."""
    if not path.exists():
        return default
    with path.open("r", encoding="utf-8") as f:
        return json.load(f)
```

`ensure_ascii=False`를 지정해야 한글이 `\uc548\ub155`처럼 이스케이프되지 않고 읽기 쉬운 형태로 저장됩니다.

### CSV 저장 및 불러오기 (Excel 한글 깨짐 방지)

Windows의 Microsoft Excel은 UTF-8 BOM(`utf-8-sig`)이 없는 CSV 파일을 열 때 한글이 깨질 수 있습니다. 반대로 읽을 때도 `utf-8-sig`를 사용하면 BOM 유무와 상관없이 깔끔하게 처리됩니다.

```python
import csv
from pathlib import Path


def export_csv(path: Path, headers: list[str], rows: list[list[str]]) -> None:
    """Excel에서도 한글이 깨지지 않도록 UTF-8 BOM CSV를 저장합니다."""
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8-sig", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(headers)
        writer.writerows(rows)


def import_csv(path: Path) -> tuple[list[str], list[list[str]]]:
    """CSV 파일의 헤더와 행 데이터를 읽어 반환합니다."""
    with path.open("r", encoding="utf-8-sig", newline="") as f:
        reader = csv.reader(f)
        headers = next(reader, [])
        rows = list(reader)
    return headers, rows
```

> **참고**: `csv` 모듈을 쓸 때는 항상 `newline=""` 옵션을 지정하세요. 누락하면 Windows에서 줄바꿈이 `\r\r\n`으로 들어가 빈 행이 한 줄씩 끼어들게 됩니다.

---

## 14.4 SQLite 연동: sqlite3 vs QSqlDatabase

데이터가 수천~수만 건 이상 늘어나거나 검색·정렬·부분 업데이트가 필요해지면 JSON 파일 대신 내장형 관계형 데이터베이스 **SQLite**를 사용하는 것이 유리합니다. PySide6에서는 Python 표준 `sqlite3` 모듈과 Qt의 `QSqlDatabase` 모듈 중 하나를 선택할 수 있습니다.

| 비교 항목 | Python `sqlite3` | Qt `QSqlDatabase` (`QtSql`) |
| --- | --- | --- |
| 의존성 및 익숙함 | Python 기본 내장, 자료 매우 풍부 | Qt 전용 API 학습 필요 |
| Model/View 연동 | `QAbstractTableModel` 직접 작성 | `QSqlTableModel`로 `QTableView` 즉시 연결 |
| 스레드 안전성 | 스레드마다 별도 연결 생성으로 명확 | Qt 스레드 친화도 제약 주의 필요 |
| 추천 상황 | 비즈니스 로직과 UI를 분리한 실무 앱 | 빠른 CRUD 프로토타입, 간단한 DB 테이블 뷰어 |

### 방법 1: Python `sqlite3` 저장소 클래스

실무에서는 UI 코드 안에 SQL을 직접 섞기보다 아래처럼 저장소(Repository) 클래스로 캡슐화하는 것이 유지보수에 좋습니다. **문자열 포맷팅(f-string) 대신 반드시 `?` 파라미터 바인딩**을 사용해 SQL 인젝션을 방지하세요.

```python
import sqlite3
from dataclasses import dataclass
from pathlib import Path


@dataclass(slots=True)
class NoteRecord:
    id: int
    title: str
    content: str
    created_at: str


class NoteRepository:
    def __init__(self, db_path: Path) -> None:
        self.db_path = db_path
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        self._init_schema()

    def _connect(self) -> sqlite3.Connection:
        conn = sqlite3.connect(self.db_path)
        conn.row_factory = sqlite3.Row
        return conn

    def _init_schema(self) -> None:
        with self._connect() as conn:
            conn.execute(
                "CREATE TABLE IF NOT EXISTS notes ("
                "id INTEGER PRIMARY KEY AUTOINCREMENT, "
                "title TEXT NOT NULL, content TEXT NOT NULL, "
                "created_at TEXT DEFAULT (datetime('now', 'localtime')))"
            )

    def add(self, title: str, content: str) -> int:
        with self._connect() as conn:
            cur = conn.execute("INSERT INTO notes (title, content) VALUES (?, ?)", (title, content))
            return int(cur.lastrowid)

    def list_all(self, keyword: str = "") -> list[NoteRecord]:
        with self._connect() as conn:
            if keyword:
                pattern = f"%{keyword}%"
                rows = conn.execute(
                    "SELECT id, title, content, created_at FROM notes "
                    "WHERE title LIKE ? OR content LIKE ? ORDER BY id DESC",
                    (pattern, pattern),
                ).fetchall()
            else:
                rows = conn.execute(
                    "SELECT id, title, content, created_at FROM notes ORDER BY id DESC"
                ).fetchall()
        return [NoteRecord(r["id"], r["title"], r["content"], r["created_at"]) for r in rows]

    def delete(self, note_id: int) -> None:
        with self._connect() as conn:
            conn.execute("DELETE FROM notes WHERE id = ?", (note_id,))
```

### 방법 2: `QSqlDatabase` + `QSqlTableModel` 빠른 연동

간단한 테이블 편집기를 빠르게 만들어야 한다면 `QtSql` 모듈이 매우 편리합니다. 몇 줄만으로 `QTableView`와 SQLite 테이블이 양방향으로 연결됩니다.

```python
import sys
from PySide6.QtCore import Qt
from PySide6.QtSql import QSqlDatabase, QSqlTableModel
from PySide6.QtWidgets import QApplication, QMainWindow, QMessageBox, QTableView


class SqlTableDemo(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QSqlTableModel + QTableView 예제")
        self.resize(600, 360)

        db = QSqlDatabase.addDatabase("QSQLITE")
        db.setDatabaseName("sample.db")
        if not db.open():
            QMessageBox.critical(self, "DB 오류", db.lastError().text())
            sys.exit(1)

        # 실습용 테이블 생성
        db.exec(
            """
            CREATE TABLE IF NOT EXISTS items (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                price INTEGER NOT NULL
            )
            """
        )

        self.model = QSqlTableModel(self, db)
        self.model.setTable("items")
        self.model.setEditStrategy(QSqlTableModel.EditStrategy.OnFieldChange)
        self.model.setHeaderData(0, Qt.Orientation.Horizontal, "ID")
        self.model.setHeaderData(1, Qt.Orientation.Horizontal, "품목명")
        self.model.setHeaderData(2, Qt.Orientation.Horizontal, "가격")
        self.model.select()

        view = QTableView()
        view.setModel(self.model)
        view.setSortingEnabled(True)
        self.setCentralWidget(view)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    win = SqlTableDemo()
    win.show()
    sys.exit(app.exec())
```

---

## 14.5 실전 예제: QStandardPaths + QSettings + SQLite 미니 메모 앱

이제 앞서 배운 세 가지 요소를 하나로 묶어, 앱을 껐다 켜도 창 크기와 메모 데이터가 그대로 유지되고 JSON 내보내기까지 지원하는 미니 메모 앱을 만들어 보겠습니다.

```python
import json
import sys
from pathlib import Path
from PySide6.QtCore import QByteArray, QSettings, QStandardPaths, Slot
from PySide6.QtGui import QCloseEvent
from PySide6.QtWidgets import (
    QApplication, QFileDialog, QHBoxLayout, QLineEdit, QListWidget,
    QListWidgetItem, QMainWindow, QMessageBox, QPushButton, QTextEdit,
    QVBoxLayout, QWidget,
)
from note_repo import NoteRepository  # 14.4절의 NoteRepository 클래스


class MiniNoteApp(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("PySide6 미니 메모장")

        data_dir = Path(
            QStandardPaths.writableLocation(
                QStandardPaths.StandardLocation.AppDataLocation
            )
        )
        data_dir.mkdir(parents=True, exist_ok=True)
        self.repo = NoteRepository(data_dir / "notes.db")
        self.settings = QSettings(str(data_dir / "settings.ini"), QSettings.Format.IniFormat)

        self.search_input = QLineEdit()
        self.search_input.setPlaceholderText("제목/내용 검색...")
        self.list_widget = QListWidget()

        self.title_input = QLineEdit()
        self.title_input.setPlaceholderText("메모 제목")
        self.body_input = QTextEdit()

        self.add_btn = QPushButton("저장")
        self.del_btn = QPushButton("삭제")
        self.export_btn = QPushButton("JSON 내보내기")

        self.search_input.textChanged.connect(self.refresh_list)
        self.add_btn.clicked.connect(self.add_note)
        self.del_btn.clicked.connect(self.delete_selected)
        self.export_btn.clicked.connect(self.export_json)

        btn_row = QHBoxLayout()
        for btn in (self.add_btn, self.del_btn, self.export_btn):
            btn_row.addWidget(btn)

        layout = QVBoxLayout()
        for w in (self.search_input, self.list_widget, self.title_input, self.body_input):
            layout.addWidget(w)
        layout.addLayout(btn_row)

        container = QWidget()
        container.setLayout(layout)
        self.setCentralWidget(container)

        self._restore_ui_state()
        self.refresh_list()

    def _restore_ui_state(self) -> None:
        geom = self.settings.value("window/geometry")
        if isinstance(geom, QByteArray):
            self.restoreGeometry(geom)
        else:
            self.resize(520, 560)

    @Slot()
    def refresh_list(self) -> None:
        keyword = self.search_input.text().strip()
        self.list_widget.clear()
        for note in self.repo.list_all(keyword):
            item = QListWidgetItem(f"[{note.created_at}] {note.title}")
            item.setData(1000, note.id)
            self.list_widget.addItem(item)

    @Slot()
    def add_note(self) -> None:
        title = self.title_input.text().strip()
        body = self.body_input.toPlainText().strip()
        if not title:
            QMessageBox.warning(self, "입력 확인", "제목을 입력해 주세요.")
            return
        self.repo.add(title, body)
        self.title_input.clear()
        self.body_input.clear()
        self.refresh_list()

    @Slot()
    def delete_selected(self) -> None:
        item = self.list_widget.currentItem()
        if item is None:
            return
        note_id = item.data(1000)
        self.repo.delete(int(note_id))
        self.refresh_list()

    @Slot()
    def export_json(self) -> None:
        file_path, _ = QFileDialog.getSaveFileName(
            self, "JSON으로 내보내기", "notes_backup.json", "JSON Files (*.json)"
        )
        if not file_path:
            return
        records = [
            {"id": n.id, "title": n.title, "content": n.content, "created_at": n.created_at}
            for n in self.repo.list_all()
        ]
        Path(file_path).write_text(
            json.dumps(records, ensure_ascii=False, indent=2), encoding="utf-8"
        )
        QMessageBox.information(self, "완료", f"{len(records)}건을 내보냈습니다.")

    def closeEvent(self, event: QCloseEvent) -> None:
        self.settings.setValue("window/geometry", self.saveGeometry())
        self.settings.sync()
        super().closeEvent(event)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    app.setOrganizationName("MyStudio")
    app.setApplicationName("MiniNoteApp")
    window = MiniNoteApp()
    window.show()
    sys.exit(app.exec())
```

> **팁**: `QListWidgetItem.setData(1000, note.id)`처럼 `Qt.ItemDataRole.UserRole`(값 `256`) 이상의 커스텀 롤을 사용하면 화면에 보이는 텍스트와 내부 DB 기본 키(`id`)를 깔끔하게 분리할 수 있습니다. 실전 코드에서는 매직 넘버 `1000` 대신 `Qt.ItemDataRole.UserRole`을 사용하는 것을 권장합니다.

---

## 요약

- 파일과 DB는 실행 디렉터리가 아닌 **`QStandardPaths.writableLocation()`**이 반환하는 OS 표준 앱 데이터 폴더에 저장하고, `mkdir(parents=True, exist_ok=True)`로 디렉터리를 먼저 생성합니다.
- **`QSettings`**로 창 지오메트리(`saveGeometry`)와 사용자 옵션을 저장할 때는 `value()` 호출 시 **`type=` 인자**를 명시해 타입 오류를 예방합니다.
- JSON은 `ensure_ascii=False`와 `encoding="utf-8"`, Excel 호환 CSV는 `encoding="utf-8-sig"`와 `newline=""`을 사용합니다.
- SQLite 연동 시 비즈니스 로직과 UI 분리가 중요하면 Python **`sqlite3`**, 빠른 테이블 편집기가 필요하면 **`QSqlDatabase` + `QSqlTableModel`**을 선택합니다.
- 모든 SQL 쿼리는 `?` 파라미터 바인딩을 사용해 SQL 인젝션과 따옴표 파싱 오류를 방지합니다.

---

## 연습문제

1. `14.2`절의 `SettingsDemoWindow`에 **최근 연 파일 목록(최대 5개)** 기능을 추가하고, `QSettings`에 리스트로 저장·복원하도록 구현해 보세요.
2. `NoteRepository` 클래스에 기존 메모의 제목과 내용을 수정하는 `update(note_id: int, title: str, content: str)` 메서드를 추가하고, `MiniNoteApp`에서 목록 항목을 더블클릭해 수정할 수 있게 확장하세요.
3. `MiniNoteApp`에 **CSV 내보내기** 버튼을 추가하고, `encoding="utf-8-sig"`와 `newline=""`을 적용해 Excel에서 한글이 정상적으로 열리는지 확인해 보세요.
4. `QSqlTableModel` 예제에 **새 행 추가** 버튼과 **선택 행 삭제** 버튼을 추가하고, `self.model.insertRow()` 및 `self.model.removeRow()` 호출 후 `select()`로 화면을 갱신해 보세요.
5. `QSettings`에서 `settings.value("flag", False)`처럼 `type=bool`을 생략한 상태로 INI 파일에 저장·복원할 때 발생할 수 있는 버그를 직접 재현하고 원인을 정리해 보세요.

---

📖 [◀ 이전: 13장. QThread, QRunnable과 비동기 작업](ch13-QThread와비동기작업.md) | [목차](00-목차.md) | [다음: 15장. Qt Designer와 .ui 파일 활용 ▶](ch15-QtDesigner와ui파일.md)
