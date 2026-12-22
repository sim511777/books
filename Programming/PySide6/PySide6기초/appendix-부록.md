# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: CSV 데이터 탐색기](ch18-실전프로젝트CSV데이터탐색기.md) | [목차](00-목차.md)

---

이 부록은 PySide6 (Qt 6) 데스크톱 GUI 개발 중 자주 찾아보게 되는 핵심 위젯과 레이아웃, `pyside6-*` 명령줄 도구, 그리고 PyQt6 코드를 PySide6로 옮길 때의 API 대응표를 한눈에 볼 수 있도록 정리한 빠른 참조입니다.

---

## A.1 핵심 위젯 요약

| 위젯 클래스 | 모듈 | 주요 용도 | 대표 시그널 |
| --- | --- | --- | --- |
| `QLabel` | `QtWidgets` | 텍스트, 이미지, 링크 표시 | `linkActivated` |
| `QPushButton` | `QtWidgets` | 클릭 액션 버튼 | `clicked`, `toggled` |
| `QLineEdit` | `QtWidgets` | 한 줄 텍스트 입력 (비밀번호, 검색창) | `textChanged`, `returnPressed` |
| `QTextEdit` / `QPlainTextEdit` | `QtWidgets` | 여러 줄 서식/일반 텍스트 편집 | `textChanged` |
| `QCheckBox` | `QtWidgets` | 참/거짓 다중 선택 | `stateChanged`, `toggled` |
| `QRadioButton` | `QtWidgets` | 그룹 내 단일 선택 | `toggled`, `clicked` |
| `QComboBox` | `QtWidgets` | 드롭다운 목록 선택 | `currentIndexChanged`, `currentTextChanged` |
| `QSpinBox` / `QDoubleSpinBox` | `QtWidgets` | 정수·실수 범위 입력 | `valueChanged` |
| `QSlider` / `QDial` | `QtWidgets` | 범위 값 직관적 조절 | `valueChanged`, `sliderMoved` |
| `QProgressBar` | `QtWidgets` | 작업 진행률 표시 | `valueChanged` |
| `QListWidget` / `QListView` | `QtWidgets` | 항목 목록 표시 | `currentRowChanged`, `itemClicked` |
| `QTableWidget` / `QTableView` | `QtWidgets` | 2차원 표 데이터 표시 | `cellClicked`, `doubleClicked` |
| `QTreeWidget` / `QTreeView` | `QtWidgets` | 계층 구조(트리) 표시 | `itemSelectionChanged` |
| `QTabWidget` | `QtWidgets` | 탭 기반 화면 전환 | `currentChanged`, `tabCloseRequested` |
| `QStackedWidget` | `QtWidgets` | 화면을 겹쳐 두고 인덱스로 전환 | `currentChanged` |
| `QDialog` | `QtWidgets` | 모달/모달리스 대화상자 기반 클래스 | `accepted`, `rejected` |
| `QMainWindow` | `QtWidgets` | 메뉴·툴바·도크·상태 표시줄 통합 메인 창 | — |

> **참고**: 행 수가 수천~수십만 건 이상이거나 정렬·필터가 필요하다면 `*Widget` 편의 클래스보다 `QAbstractTableModel`/`QSortFilterProxyModel`과 `*View` 조합을 사용하세요.

---

## A.2 레이아웃 및 컨테이너 요약

| 클래스 | 배치 방식 | 자주 쓰는 메서드 |
| --- | --- | --- |
| `QVBoxLayout` | 위에서 아래로 수직 배치 | `addWidget()`, `addLayout()`, `addStretch()` |
| `QHBoxLayout` | 왼쪽에서 오른쪽으로 수평 배치 | `addWidget()`, `addSpacing()`, `addStretch()` |
| `QGridLayout` | 행(row)·열(column) 격자 배치 | `addWidget(w, row, col, rowSpan, colSpan)` |
| `QFormLayout` | 라벨–입력 위젯 2열 폼 배치 | `addRow("이름", line_edit)` |
| `QSplitter` | 사용자가 드래그해 크기 조절 가능한 분할기 | `addWidget()`, `setSizes()`, `setOrientation()` |
| `QScrollArea` | 영역을 넘는 위젯에 스크롤바 자동 부여 | `setWidget()`, `setWidgetResizable(True)` |
| `QGroupBox` | 제목 테두리가 있는 논리적 그룹 컨테이너 | `setTitle()`, `setLayout()`, `setCheckable()` |
| `QFrame` | 구분선이나 스타일 박스를 만드는 경량 프레임 | `setFrameShape()`, `setFrameShadow()` |

### 레이아웃 배치 기본 팁

- 여백과 간격은 `setContentsMargins(left, top, right, bottom)`과 `setSpacing(px)`으로 조정합니다.
- `QMainWindow`에는 직접 `setLayout()`을 호출하지 않고, `centralWidget = QWidget()`에 레이아웃을 지정한 뒤 `self.setCentralWidget(centralWidget)`로 등록합니다.
- 반응형 크기 비율은 `addWidget(widget, stretch=2)`처럼 `stretch` 인자로 제어합니다.

---

## A.3 `pyside6-*` CLI 도구 표

PySide6 패키지를 설치하면 가상 환경의 `Scripts/`(Windows) 또는 `bin/`(macOS/Linux) 경로에 다음 명령줄 도구가 함께 설치됩니다.

| 명령어 | 역할 | 대표 사용 예시 |
| --- | --- | --- |
| `pyside6-designer` | Qt Designer GUI 시각적 폼 편집기 실행 | `pyside6-designer main.ui` |
| `pyside6-uic` | `.ui` 파일을 Python 코드(`.py`)로 변환 | `pyside6-uic main.ui -o ui_main.py` |
| `pyside6-rcc` | `.qrc` 리소스 파일을 Python 모듈로 컴파일 | `pyside6-rcc res.qrc -o res_rc.py` |
| `pyside6-lupdate` | 소스·UI에서 번역 대상 문자열(`.ts`) 추출 | `pyside6-lupdate main.py -ts ko.ts` |
| `pyside6-lrelease` | `.ts` 번역 파일을 바이너리(`.qm`)로 컴파일 | `pyside6-lrelease ko.ts -qm ko.qm` |
| `pyside6-linguist` | 번역(`.ts`) 편집용 GUI 도구 실행 | `pyside6-linguist ko.ts` |
| `pyside6-qml` | QML 파일을 빠르게 단독 미리보기 실행 | `pyside6-qml main.qml` |
| `pyside6-qmllint` | QML 문법·바인딩·성능 정적 검사 | `pyside6-qmllint main.qml` |
| `pyside6-qmlformat` | QML 코드 자동 포맷팅 | `pyside6-qmlformat -i main.qml` |
| `pyside6-deploy` | PySide6 앱 배포용 실행 파일 빌드 (Nuitka 기반) | `pyside6-deploy main.py --name MyApp` |
| `pyside6-project` | Qt for Python 프로젝트 스캐폴드/빌드/실행 관리 | `pyside6-project run` |
| `pyside6-assistant` | 오프라인 Qt 문서 브라우저 실행 | `pyside6-assistant` |

---

## A.4 PyQt6 → PySide6 API 대응표

PyQt6로 작성된 예제나 사내 코드를 PySide6로 마이그레이션할 때 대부분의 클래스와 메서드는 동일하지만, 아래 항목들은 반드시 치환해야 합니다.

| 항목 | PyQt6 | PySide6 |
| --- | --- | --- |
| 최상위 패키지명 | `from PyQt6.QtWidgets import ...` | `from PySide6.QtWidgets import ...` |
| 시그널 정의 | `from PyQt6.QtCore import pyqtSignal` | `from PySide6.QtCore import Signal` |
| 슬롯 데코레이터 | `from PyQt6.QtCore import pyqtSlot` | `from PySide6.QtCore import Slot` |
| 프로퍼티 데코레이터 | `from PyQt6.QtCore import pyqtProperty` | `from PySide6.QtCore import Property` |
| `.ui` 동적 로드 | `from PyQt6 import uic` (`uic.loadUi`) | `from PySide6.QtUiTools import QUiLoader` |
| `.ui` 컴파일 도구 | `pyuic6` | `pyside6-uic` |
| 버전 상수 | `QT_VERSION_STR`, `PYQT_VERSION_STR` | `qVersion()`, `PySide6.__version__` |
| `QFileDialog` 반환값 | `(file_name, selected_filter)` 튜플 | `(file_name, selected_filter)` 튜플 (동일) |
| 이벤트 루프 실행 | `app.exec()` | `app.exec()` (동일) |
| 라이선스 | GPLv3 또는 상용 라이선스 | LGPLv3 또는 상용 라이선스 |
| 열거형(Enum) 접근 | `Qt.AlignmentFlag.AlignCenter` (완전 수식 필수) | `Qt.AlignmentFlag.AlignCenter` (권장) |

> **참고**: `PySide6`에서 `Signal`, `Slot`, `Property`를 사용할 때는 아래처럼 `PySide6.QtCore`에서 가져와야 합니다.
>
> ```python
> # PySide6 방식
> from PySide6.QtCore import Property, Signal, Slot
> ```

---

## A.5 자주 쓰는 디버깅 환경 변수 및 실행 옵션

| 환경 변수 / 옵션 | 설명 |
| --- | --- |
| `QT_QPA_PLATFORM=offscreen` | GUI 창을 띄우지 않는 헤드리스 환경(CI, 서버)에서 `pytest-qt` 실행 |
| `QT_DEBUG_PLUGINS=1` | 플랫폼 플러그인(`qwindows`, `xcb` 등) 로드 실패 원인을 상세 출력 |
| `QT_AUTO_SCREEN_SCALE_FACTOR=1` | 고해상도(HiDPI) 모니터에서 배율 자동 조정 |
| `QSG_INFO=1` | Qt Quick/QML 씬 그래프와 GPU 렌더링 정보 출력 |
| `QML_IMPORT_TRACE=1` | QML 엔진의 모듈 탐색 경로와 import 실패 원인 추적 |

---

## A.6 표준 대화상자(`QDialog`) 빠른 참조

| 클래스 | 정적 편의 메서드 | 용도 |
| --- | --- | --- |
| `QMessageBox` | `information()`, `warning()`, `critical()`, `question()` | 알림, 경고, 오류, 예/아니요 확인 |
| `QFileDialog` | `getOpenFileName()`, `getOpenFileNames()`, `getSaveFileName()`, `getExistingDirectory()` | 파일·폴더 열기/저장 선택 |
| `QInputDialog` | `getText()`, `getInt()`, `getDouble()`, `getItem()` | 간단한 단일 값 입력 |
| `QColorDialog` | `getColor()` | 색상 선택 |
| `QFontDialog` | `getFont()` | 글꼴·크기·스타일 선택 |

```python
from PySide6.QtWidgets import QFileDialog, QMessageBox

path, _ = QFileDialog.getOpenFileName(
    self, "파일 열기", "", "CSV Files (*.csv);;All Files (*)"
)
if path:
    QMessageBox.information(self, "선택 완료", f"선택한 파일:\n{path}")
```

---

## A.7 핵심 코드 스니펫 모음

### A.7.1 `Signal` / `@Slot` 기본 패턴

```python
from PySide6.QtCore import QObject, Signal, Slot


class Counter(QObject):
    changed = Signal(int)

    def __init__(self) -> None:
        super().__init__()
        self._value = 0

    @Slot()
    def increment(self) -> None:
        self._value += 1
        self.changed.emit(self._value)
```

### A.7.2 `QSettings` 및 `QStandardPaths`

```python
from pathlib import Path
from PySide6.QtCore import QSettings, QStandardPaths

settings = QSettings("MyCompany", "MyApp")
settings.setValue("theme", "dark")
theme = settings.value("theme", "light", type=str)

data_dir = Path(
    QStandardPaths.writableLocation(
        QStandardPaths.StandardLocation.AppLocalDataLocation
    )
)
data_dir.mkdir(parents=True, exist_ok=True)
```

### A.7.3 최소 `QMainWindow` 시작 템플릿

```python
import sys
from PySide6.QtWidgets import QApplication, QLabel, QMainWindow


class MainWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("PySide6 앱")
        self.resize(800, 600)
        self.setCentralWidget(QLabel("안녕하세요, PySide6!"))


def main() -> int:
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    return app.exec()


if __name__ == "__main__":
    raise SystemExit(main())
```

### A.7.4 자주 발생하는 오류와 해결 체크리스트

| 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| 버튼 클릭 시 창이 닫히거나 무반응 | 슬롯 내부 예외 무시 또는 `lambda` 참조 오류 | `sys.excepthook`과 로깅 연결(17장 참고) |
| `QThread: Destroyed while thread is still running` | 스레드 종료 전 객체 가비지 컬렉션 | `self._thread` 멤버 유지, `closeEvent()`에서 `quit()` + `wait()` |
| 워커에서 위젯 직접 수정 시 크래시 | 백그라운드 스레드에서 GUI 접근 | `Signal`을 통해 메인 스레드 슬롯으로 데이터 전달 |
| QML 화면이 빈 창으로 열림 | QML 문법 오류 또는 파일 경로 오류 | `engine.rootObjects()` 검사 및 `pyside6-qmllint` 실행 |
| 패키징 후 아이콘/QSS 누락 | `__file__` 상대 경로 가정 | `sys._MEIPASS` 대응 `resource_path()` 헬퍼 사용 |

---

## A.8 학습을 마치며

이 책에서 다룬 핵심 위젯, 시그널/슬롯, Model/View, `QThread`, Matplotlib/PyQtGraph, Qt Designer, Qt Quick/QML, 그리고 `pytest-qt`와 패키징까지 익히셨다면, 이제 어떤 형태의 Python 데스크톱 앱이든 스스로 설계하고 배포할 수 있는 탄탄한 기반을 갖추신 것입니다.

작은 사내 업무 자동화 도구부터 시작해 점차 테스트, 로깅, 다크 테마, 비동기 처리를 하나씩 더해 보시기 바랍니다. 직접 만든 실행 파일이 다른 사람의 PC에서 매끄럽게 동작하는 순간이 데스크톱 GUI 개발의 가장 큰 즐거움입니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: CSV 데이터 탐색기](ch18-실전프로젝트CSV데이터탐색기.md) | [목차](00-목차.md)
