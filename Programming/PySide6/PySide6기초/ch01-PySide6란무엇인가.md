# 1장. PySide6란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Python은 데이터 분석, 업무 자동화, 인공지능, 과학 계산 등 수많은 분야에서 가장 널리 쓰이는 언어입니다. 하지만 터미널에서 실행하는 스크립트만으로는 개발자가 아닌 동료나 고객에게 결과물을 전달하기 어렵습니다. 파일을 끌어다 놓고, 버튼을 누르며, 표와 차트를 눈으로 확인하고 싶은 사용자에게는 직관적인 **데스크톱 GUI(Graphical User Interface)**가 필요합니다.

이 장에서는 Python 데스크톱 GUI 개발의 가장 강력한 선택지 중 하나인 **PySide6**가 무엇인지, Qt 생태계에서 어떤 위치를 차지하는지, 라이선스와 다른 GUI 프레임워크와의 차이는 무엇인지 체계적으로 살펴봅니다.

## 1.1 Qt와 Qt for Python(PySide6)

**Qt(큐트)**는 1990년대 중반부터 발전해 온 크로스플랫폼 C++ 애플리케이션 프레임워크입니다. 하나의 코드베이스로 Windows, macOS, Linux에서 네이티브에 가까운 외형과 높은 성능으로 동작하는 프로그램을 만들 수 있어, Autodesk Maya, Blender 일부 도구, VirtualBox, Wireshark, KDE 데스크톱 환경 같은 대규모 상용·오픈소스 소프트웨어에 폭넓게 사용되어 왔습니다.

**PySide6**는 Qt를 개발·유지보수하는 **The Qt Company**가 공식적으로 제공하는 Python 바인딩인 **Qt for Python** 프로젝트의 패키지 이름입니다. 뒤에 붙은 숫자 `6`은 **Qt 6** 시리즈를 기반으로 한다는 뜻입니다.

### Shiboken6: Python과 C++를 연결하는 다리

PySide6를 설치하면 `PySide6`와 함께 `shiboken6`라는 패키지도 설치됩니다. Python으로 GUI를 작성하더라도 실제 화면을 그리고 이벤트를 처리하는 무거운 작업은 대부분 C++로 작성된 Qt 라이브러리가 수행합니다.

- **Shiboken6**: Qt의 C++ 헤더 파일을 분석하여 Python에서 호출할 수 있는 바인딩 코드를 생성하는 도구이자 런타임입니다.
- **높은 실행 성능**: 위젯 렌더링, 테이블 스크롤, 그래픽 드로잉 같은 핵심 연산이 컴파일된 C++ 코드로 실행되므로 순수 Python 구현보다 훨씬 빠릅니다.
- **공식 지원과 최신성**: Qt 6의 새 기능이 출시될 때 Qt Company의 공식 로드맵에 맞춰 PySide6도 함께 업데이트됩니다.

다음은 PySide6의 계층 구조를 단순화해 나타낸 것입니다.

```text
+--------------------------------------------------+
|        Python 애플리케이션 코드 (Python 3.12)      |
+--------------------------------------------------+
|       PySide6 (QtCore, QtGui, QtWidgets 등)       |
+--------------------------------------------------+
|         Shiboken6 (Python <-> C++ 바인딩)         |
+--------------------------------------------------+
|            Qt 6 C++ 네이티브 라이브러리            |
+--------------------------------------------------+
|      운영체제 (Windows / macOS / Linux)           |
+--------------------------------------------------+
```

개발자는 익숙하고 생산성 높은 Python 문법으로 UI 로직과 데이터 처리를 작성하면서도, 내부적으로는 30년 가까이 다듬어진 Qt 6 엔진의 안정성과 속도를 그대로 누릴 수 있습니다.

## 1.2 PySide6의 주요 모듈 구성

PySide6는 모든 기능을 하나의 거대한 네임스페이스에 넣지 않고, 역할에 따라 모듈(서브패키지)로 나눕니다. 덕분에 필요한 기능만 골라 임포트할 수 있고, 코드의 의도도 명확해집니다.

| 모듈 | 주요 역할 | 대표 클래스 |
| :--- | :--- | :--- |
| `QtCore` | GUI와 무관한 핵심 기능(이벤트 루프, 시그널/슬롯, 스레드, 타이머, 파일/경로) | `QObject`, `Signal`, `Slot`, `QThread`, `QTimer`, `QSettings` |
| `QtGui` | 그래픽, 창 시스템, 폰트, 색상, 아이콘, 커스텀 페인팅 | `QPainter`, `QColor`, `QFont`, `QIcon`, `QPixmap`, `QAction` |
| `QtWidgets` | 데스크톱 전통 위젯(버튼, 입력창, 표, 트리, 대화상자, 레이아웃) | `QApplication`, `QMainWindow`, `QWidget`, `QPushButton`, `QTableView` |
| `QtNetwork` | HTTP/TCP/UDP 네트워크 통신 및 SSL | `QNetworkAccessManager`, `QTcpSocket`, `QUrl` |
| `QtSql` | SQLite, PostgreSQL, MySQL 등 데이터베이스 연동 | `QSqlDatabase`, `QSqlQuery`, `QSqlTableModel` |
| `QtCharts` | Qt 기본 차트(선, 막대, 파이, 산점도 등) | `QChart`, `QChartView`, `QLineSeries` |
| `QtMultimedia` | 오디오/비디오 재생, 카메라 제어 | `QMediaPlayer`, `QAudioOutput`, `QCamera` |
| `QtWebEngineWidgets` | Chromium 기반 내장 웹 브라우저 위젯 | `QWebEngineView` |
| `QtQml` / `QtQuick` | 선언형 UI 언어(QML) 기반 모던·애니메이션 UI | `QQmlApplicationEngine`, `QQuickView` |
| `QtUiTools` | Qt Designer의 `.ui` 파일을 런타임에 동적 로드 | `QUiLoader` |

이 책에서는 데스크톱 업무용·분석용 앱의 중심축인 **`QtCore`**, **`QtGui`**, **`QtWidgets`** 세 모듈을 집중적으로 다루고, 후반부에서 `QtSql`과 `QtQml`/`QtQuick` 연동까지 확장합니다.

> **참고**: Qt 5에서는 `QAction`이 `QtWidgets`에 있었지만, **Qt 6(PySide6)**부터는 `QWidget`과 `QML` 양쪽에서 공통으로 사용할 수 있도록 `QtGui`로 이동했습니다. 과거 블로그나 Qt 5 예제 코드를 참고할 때 임포트 오류가 발생한다면 이 점을 먼저 확인하세요.

### 세 핵심 모듈의 관계 한눈에 보기

처음 PySide6를 배울 때는 "어떤 클래스를 어느 모듈에서 임포트해야 하지?"라는 고민을 자주 하게 됩니다. 다음 기준을 기억해 두면 대부분의 경우 한 번에 찾을 수 있습니다.

- **`QtCore`**: 화면에 직접 **보이지 않는** 기반 기능입니다.
  - 타이머(`QTimer`), 스레드(`QThread`), 설정 저장(`QSettings`), 시그널과 슬롯(`Signal`, `Slot`) 등
  - CLI 도구나 백엔드 워커 로직처럼 GUI 창이 없는 코드에서도 단독으로 사용할 수 있습니다.
- **`QtGui`**: 화면에 **그리거나 표현하는** 저수준 시각 요소입니다.
  - 색상(`QColor`), 글꼴(`QFont`), 아이콘(`QIcon`), 이미지(`QPixmap`, `QImage`), 그리기 도구(`QPainter`), 키보드/마우스 이벤트 클래스
- **`QtWidgets`**: 사용자가 직접 **클릭하고 입력하는** 완성된 데스크톱 컨트롤입니다.
  - 창(`QMainWindow`, `QDialog`), 버튼(`QPushButton`), 입력창(`QLineEdit`), 표(`QTableView`), 레이아웃(`QVBoxLayout`) 등

```python
# 역할에 따라 자연스럽게 나뉜 임포트 예시
from PySide6.QtCore import Qt, QTimer, Signal, Slot
from PySide6.QtGui import QAction, QFont, QIcon
from PySide6.QtWidgets import QApplication, QMainWindow, QPushButton
```

실제 프로젝트에서는 파일 상단의 임포트 문장만 보아도 이 파일이 순수 로직(`QtCore`만 사용)인지, UI 컴포넌트(`QtWidgets` 포함)인지 한눈에 파악할 수 있다는 큰 장점이 있습니다.

## 1.3 라이선스 이해: LGPL과 상용 배포

데스크톱 앱을 사내에 배포하거나 외부 고객에게 판매할 계획이라면, 기술적 성능만큼이나 **라이선스**를 정확히 이해해야 합니다. PySide6가 많은 기업과 프리랜서 개발자에게 사랑받는 가장 큰 이유 중 하나가 바로 **LGPLv3** 라이선스입니다.

### PySide6 vs PyQt6 라이선스 비교

| 항목 | PySide6 (Qt for Python) | PyQt6 (Riverbank Computing) |
| :--- | :--- | :--- |
| 제공 주체 | The Qt Company (공식) | Riverbank Computing (제3자) |
| 오픈소스 라이선스 | **LGPLv3** (일부 모듈은 GPL/상용) | **GPLv3** |
| 상용 라이선스 | Qt Commercial License 제공 | PyQt Commercial License 제공 |
| 비공개(상용) 앱 배포 | LGPLv3 조건 준수 시 무료 배포 가능 | 별도 상용 라이선스 구매 필요(미구매 시 소스 공개 의무) |

### LGPLv3를 준수할 때의 핵심 원칙

PySide6의 핵심 모듈(`QtCore`, `QtGui`, `QtWidgets` 등)은 LGPLv3 라이선스로 제공됩니다. 비공개 상용 애플리케이션을 만들 때 일반적으로 지켜야 할 핵심 사항은 다음과 같습니다.

1. **동적 링크 유지**: Qt/PySide6 라이브러리를 애플리케이션 코드와 분리된 동적 라이브러리 형태로 배포합니다. PyInstaller 등의 도구는 기본 구성에서 Qt의 `.dll`/`.so`/`.dylib` 파일을 분리된 바이너리로 함께 묶습니다.
2. **라이선스 고지**: 앱의 '정보(About)' 창이나 문서, 동봉된 `THIRD_PARTY_LICENSES.txt` 등에 Qt 및 PySide6를 LGPLv3로 사용한다는 사실과 라이선스 전문을 포함합니다.
3. **라이브러리 교체 가능성**: 사용자가 원할 경우 앱에 포함된 LGPL 라이브러리(Qt/PySide6)를 호환되는 수정 버전으로 교체하여 실행할 수 있어야 합니다.
4. **자체 코드 비공개 가능**: PySide6 자체를 수정하지 않고 라이브러리로 호출해 사용하는 한, 여러분이 작성한 Python 비즈니스 로직 소스코드를 공개할 의무는 없습니다.

> **주의**: `QtCharts`, `QtDataVisualization`, `QtWebEngine` 등 일부 부가 모듈은 버전과 세부 구성 요소에 따라 GPL 또는 별도 라이선스 조건이 적용될 수 있습니다. 또한 PyInstaller의 `--onefile` 단일 실행 파일 패키징이 LGPL의 "라이브러리 교체 가능성" 요건을 충족하는지에 대해서는 해석이 갈릴 수 있으므로, **실제 상용 제품을 배포하기 전에는 반드시 해당 모듈의 공식 라이선스 문서와 법무 전문가의 검토**를 거치시기 바랍니다.

## 1.4 Python GUI 프레임워크 비교

Python에는 PySide6 외에도 다양한 GUI 도구가 존재합니다. 프로젝트의 규모와 목적에 따라 적절한 도구를 고르는 것이 중요합니다.

| 프레임워크 | 라이선스 | 외형·테마 품질 | 학습 곡선 | 위젯·기능 풍부도 | 패키징 크기 | 추천 용도 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PySide6** | LGPLv3 / 상용 | 매우 우수 (네이티브 + QSS) | 중상 | 매우 풍부 (표, 도크, 차트, 스레드 등) | 중간~큼 (60~150MB+) | 상용급 데스크톱 앱, 데이터 분석 도구, 복잡한 업무 프로그램 |
| **PyQt6** | GPLv3 / 상용 | 매우 우수 (네이티브 + QSS) | 중상 | 매우 풍부 | 중간~큼 | 오픈소스(GPL) 프로젝트, 기존 PyQt 자산 유지보수 |
| **Tkinter** | PSF (표준 라이브러리) | 기본적 (올드한 인상) | 낮음 | 기본 위젯 위주 | 매우 작음 (10~20MB) | 빠른 프로토타입, 설치 없는 간단한 교육용/개인용 스크립트 |
| **CustomTkinter** | MIT | 깔끔한 모던 다크/라이트 | 낮음 | Tkinter 기반 확장 위젯 | 작음 | 가벼운 유틸리티, 현대적 외형의 소규모 도구 |
| **Flet** | Apache 2.0 | 매우 우수 (Flutter 기반) | 낮음~중간 | 모던 모바일/웹 스타일 컴포넌트 | 중간 | 데스크톱·웹·모바일 동시 대응, 간단한 대시보드 |
| **wxPython** | wxWindows License | 매우 우수 (OS 네이티브 컨트롤) | 중간 | 풍부 | 중간 | OS 기본 네이티브 컨트롤 느낌이 최우선인 앱 |

### 간단한 코드 비교: Tkinter vs PySide6

같은 "버튼이 있는 창"을 Tkinter와 PySide6로 작성해 보면 설계 철학의 차이를 직관적으로 느낄 수 있습니다.

먼저 Python 표준 라이브러리인 Tkinter 예제입니다.

```python
import tkinter as tk

root = tk.Tk()
root.title("Tkinter 인사")
root.geometry("300x120")

label = tk.Label(root, text="안녕하세요, Tkinter!")
label.pack(pady=12)

button = tk.Button(root, text="클릭", command=lambda: label.config(text="버튼이 클릭되었습니다!"))
button.pack()

root.mainloop()
```

이번에는 같은 기능을 PySide6로 작성한 예제입니다.

```python
import sys
from PySide6.QtWidgets import QApplication, QLabel, QPushButton, QVBoxLayout, QWidget

app = QApplication(sys.argv)

window = QWidget()
window.setWindowTitle("PySide6 인사")
window.resize(300, 120)

layout = QVBoxLayout(window)
label = QLabel("안녕하세요, PySide6!")
button = QPushButton("클릭")
button.clicked.connect(lambda: label.setText("버튼이 클릭되었습니다!"))

layout.addWidget(label)
layout.addWidget(button)

window.show()
sys.exit(app.exec())
```

짧은 예제에서는 두 코드의 길이가 비슷합니다. 하지만 앱이 커져 **수만 행의 CSV 데이터를 보여주는 테이블**, **화면 분할(Dock/Splitter)**, **키보드 단축키와 메뉴바**, **UI가 멈추지 않게 하는 백그라운드 스레드**, **다크 테마 전환**이 필요해지는 순간 PySide6의 진가가 드러납니다. Tkinter에서는 외부 패키지를 조합하거나 직접 구현해야 하는 기능들이 PySide6에는 일관된 설계로 기본 내장되어 있습니다.

### 언제 어떤 도구를 선택해야 할까요?

- **Tkinter / CustomTkinter**: 입력 필드 몇 개와 실행 버튼 하나만 있으면 되는 가벼운 자동화 래퍼, 실행 파일 크기를 최소화해야 하는 도구.
- **Flet**: Python만으로 웹·모바일·데스크톱 UI를 비슷하게 만들고 싶을 때, Flutter 스타일의 반응형 UI를 빠르게 구성하고 싶을 때.
- **PySide6**: 데이터 테이블과 차트, 여러 창/대화상자, 드래그 앤 드롭, 비동기 작업, 테마 전환 등 **본격적인 데스크톱 소프트웨어**를 장기적으로 유지보수하며 개발하고 싶을 때.

## 1.5 PySide6 vs PyQt6 주요 차이점

웹에서 Qt 관련 자료를 검색하다 보면 PyQt5나 PyQt6 예제를 매우 자주 만나게 됩니다. 두 바인딩은 모두 Qt를 감싸고 있기 때문에 95% 이상의 클래스 이름과 메서드가 동일하지만, 몇 가지 핵심적인 API 이름이 다릅니다.

| 구분 | PySide6 | PyQt6 |
| :--- | :--- | :--- |
| 임포트 패키지명 | `from PySide6.QtWidgets import ...` | `from PyQt6.QtWidgets import ...` |
| 시그널 선언 | `Signal` (`QtCore.Signal`) | `pyqtSignal` (`QtCore.pyqtSignal`) |
| 슬롯 데코레이터 | `@Slot` (`QtCore.Slot`) | `@pyqtSlot` (`QtCore.pyqtSlot`) |
| 프로퍼티 선언 | `Property` (`QtCore.Property`) | `pyqtProperty` (`QtCore.pyqtProperty`) |
| `.ui` 파일 컴파일 도구 | `pyside6-uic` | `pyuic6` |
| 리소스 `.qrc` 컴파일 도구 | `pyside6-rcc` | `pyrcc6` |
| `.ui` 런타임 동적 로드 | `QUiLoader` (`QtUiTools`) | `uic.loadUi()` |
| 메서드·시그널 명명 규칙 | Qt C++ 표준에 가깝고 일관적 (`Signal`, `Slot`) | `pyqt` 접두사 사용 |
| 이벤트 루프 실행 | `app.exec()` | `app.exec()` |

특히 **Qt 6**로 올라오면서 **열거형(Enum)의 스코프가 엄격해졌다**는 점은 PySide6와 PyQt6 모두에 해당됩니다. 예를 들어 Qt 5에서는 `Qt.AlignCenter`처럼 축약해 쓸 수 있었지만, Qt 6에서는 다음과 같이 전체 열거형 이름을 명시해야 합니다.

```python
from PySide6.QtCore import Qt

# Qt 6 / PySide6 권장 표기 (명시적 열거형 스코프)
alignment = Qt.AlignmentFlag.AlignCenter
```

> **팁**: 인터넷에서 찾은 예제가 `from PyQt6...` 또는 `from PyQt5...`로 되어 있다면, 대부분 임포트 경로와 `pyqtSignal` -> `Signal`, `pyqtSlot` -> `Slot`, 그리고 열거형 스코프만 수정하면 PySide6에서 그대로 동작합니다. 책의 부록에는 PyQt6에서 PySide6로 옮길 때 참고할 수 있는 상세 API 대응표를 수록해 두었습니다.

## 1.6 Qt Widgets vs Qt Quick(QML) 선택 기준

PySide6로 UI를 만들 때는 크게 두 가지 방식을 선택할 수 있습니다.

- **Qt Widgets (`QtWidgets`)**: Python 코드(또는 Qt Designer `.ui` 파일)로 버튼, 표, 메뉴, 대화상자를 조립하는 전통적인 데스크톱 방식입니다.
  - 업무용 프로그램, 데이터 분석 도구, 복잡한 테이블·트리·도크 화면에 최적화되어 있습니다.
  - 운영체제 네이티브 스타일과 잘 어울리며, Python 개발자가 가장 빠르게 실무 결과물을 낼 수 있습니다.
- **Qt Quick (`QtQml` / `QtQuick`)**: JSON과 비슷한 선언형 언어인 **QML**로 화면을 구성하고, 비즈니스 로직은 Python으로 작성해 연결하는 모던 방식입니다.
  - 부드러운 60fps 애니메이션, 터치 친화적 인터페이스, 커스텀 대시보드, 임베디드 기기 UI에 강합니다.

| 비교 항목 | Qt Widgets | Qt Quick (QML) |
| :--- | :--- | :--- |
| UI 작성 언어 | Python / `.ui`(Qt Designer) | QML (선언형) + Python (로직) |
| 학습 진입 장벽 | 낮음 (Python만 알면 시작 가능) | 중간 (QML 문법 및 바인딩 학습 필요) |
| 복잡한 표/메뉴/도크 | **매우 강함** | 상대적으로 구현 비용이 큼 |
| 애니메이션/터치 UI | 기본 수준 | **매우 강함** |
| 이 책에서의 비중 | 1~15장, 17~18장 (핵심) | 16장 (연동 개요) |

> **참고**: 데이터 분석 도구, 사내 자동화 유틸리티, 관리자 프로그램이 목표라면 고민 없이 **Qt Widgets**로 시작하시면 됩니다. 필요해질 때 16장에서 배우는 방식으로 QML을 점진적으로 연동할 수 있습니다.

## 1.7 PySide6로 만들 수 있는 애플리케이션과 학습 로드맵

PySide6의 활용 범위는 단순한 입력 폼을 훨씬 뛰어넘습니다.

- **데이터 분석 및 사내 업무 도구**: 대용량 CSV/Excel 탐색기, 로그 분석기, SQLite 기반 고객·재고 관리 프로그램
- **자동화 스크립트 GUI 래퍼**: PDF 병합/변환기, 이미지 일괄 리사이저, 웹 크롤러 제어 패널
- **과학·공학 및 계측 애플리케이션**: `pyqtgraph`·`matplotlib` 연동 실시간 센서 모니터링, 실험 데이터 시각화
- **크리에이티브·미디어 도구**: 오디오/비디오 배치 인코더, 간단한 노드 에디터 및 2D 캔버스 도구

### Python 버전과 Qt 6 지원 주기

이 책은 **Python 3.12**와 **PySide6 (Qt 6)**를 기준으로 작성되었습니다.

- **타입 힌트와 모던 문법**: `def setup_ui(self) -> None:`, `str | None` 같은 Python 3.10~3.12의 간결한 타입 표기법을 적극 사용합니다.
- **Qt 6 LTS(장기 지원) 생태계**: Qt 6는 Windows 10/11, macOS(Intel 및 Apple Silicon), 주요 Linux 배포판을 모두 지원하며, High-DPI(고해상도) 모니터 스케일링이 Qt 5보다 크게 개선되어 별도 설정 없이도 선명한 화면을 보여 줍니다.

### 이 책의 학습 로드맵

이 책은 초보자가 핵심 개념을 단단히 익힌 뒤 실무 수준의 앱을 완성할 수 있도록 5부로 구성되어 있습니다.

1. **1부 (1~4장) — PySide6 시작하기**: 개발 환경 설정, 첫 창 띄우기, 시그널/슬롯 핵심 원리, 기본 위젯과 입력 폼을 익힙니다.
2. **2부 (5~8장) — 레이아웃, 메뉴, 스타일링**: 반응형 레이아웃, `QMainWindow`의 메뉴/툴바/도크/상태 표시줄, 대화상자, QSS 기반 라이트/다크 테마를 다룹니다.
3. **3부 (9~12장) — 이벤트, Model/View, 시각화**: 마우스·키보드 이벤트와 드래그 앤 드롭, 대용량 표를 다루는 Model/View, `QPainter` 드로잉, Matplotlib·PyQtGraph 연동을 학습합니다.
4. **4부 (13~16장) — 멀티스레딩, 데이터, Qt Designer**: UI 프리징을 막는 `QThread`/`QRunnable`, `QSettings`/SQLite 저장소, Qt Designer와 `.ui` 파일 활용, Qt Quick/QML 연동을 살펴봅니다.
5. **5부 (17~18장) — 실무 완성**: `pytest-qt` 테스트와 실행 파일 패키징(PyInstaller 등)을 익힌 뒤, 최종 통합 프로젝트로 **CSV 데이터 탐색기**를 완성합니다.

### 효과적으로 실습하는 팁

- **예제 코드를 직접 타이핑해 보세요**: 특히 `QMainWindow`의 중앙 위젯 설정과 시그널/슬롯 연결 패턴은 몇 번 손으로 쳐 보면 자연스럽게 몸에 익습니다.
- **장별 연습문제를 건너뛰지 마세요**: 각 장 마지막에 있는 5개의 연습문제는 그 장의 코드를 조금씩 변형해 보며 개념을 확인하도록 설계되었습니다.
- **오류를 두려워하지 마세요**: PySide6에서 가장 자주 만나는 오류(`QApplication` 생성 순서, `Qt 6` 열거형 스코프, `QObject` 상속 누락)는 한 번 직접 겪고 고쳐 보면 오래 기억에 남습니다.

## 요약

- **PySide6**는 The Qt Company가 공식 지원하는 **Qt for Python(Qt 6 기반)** 바인딩으로, Shiboken6를 통해 Python 코드에서 고성능 C++ Qt 6 라이브러리를 호출합니다.
- 핵심 모듈은 비-GUI 기반의 `QtCore`, 그래픽/창 시스템의 `QtGui`, 데스크톱 위젯의 `QtWidgets`로 역할이 명확히 나뉘어 있습니다.
- PySide6 핵심 모듈은 **LGPLv3** 라이선스를 따르므로, 동적 링크 유지·고지·교체 가능성 등 조건을 준수하면 비공개 상용 앱에서도 무료로 배포할 수 있습니다. (단, 일부 부가 모듈과 단일 파일 패키징은 법무 검토를 권장합니다.)
- Tkinter, CustomTkinter, Flet 등 다른 도구에 비해 PySide6는 복잡한 위젯, Model/View, 멀티스레딩, 스타일링이 모두 통합된 상용급 데스크톱 앱 개발에 최적화되어 있습니다.
- PyQt6와 API가 매우 유사하며, `pyqtSignal`/`pyqtSlot` 대신 `Signal`/`Slot`을 사용한다는 점만 기억하면 대부분의 자료를 쉽게 참고할 수 있습니다.

## 연습문제

1. **개념 확인**: PySide6에서 Python 코드로 작성한 UI가 높은 성능을 낼 수 있는 이유를 `Shiboken6`과 Qt 6 C++ 라이브러리의 관계로 설명해 보세요.

2. **모듈 분류**: 다음 클래스들이 각각 `QtCore`, `QtGui`, `QtWidgets` 중 어느 모듈에 속하는지 분류해 보세요.
   - `QMainWindow`, `QTimer`, `QAction`, `QPushButton`, `QPainter`, `QThread`, `QIcon`, `QLabel`

3. **라이선스 판단**: 사내 업무용 비공개 프로그램에 PySide6(`QtCore`, `QtGui`, `QtWidgets`)를 사용해 배포하려고 합니다. PyQt6(오픈소스 버전)와 비교했을 때 PySide6가 유리한 이유와, 배포 시 챙겨야 할 LGPLv3 체크리스트 3가지를 정리해 보세요.

4. **프레임워크 선택**: 아래 세 가지 프로젝트에 각각 가장 적합한 Python GUI 프레임워크(PySide6, Tkinter, CustomTkinter, Flet 등)를 고르고 이유를 적어 보세요.
   - (a) 10만 행 CSV 파일을 필터링하고 실시간 차트를 그려야 하는 사내 분석 도구
   - (b) 폴더 경로 하나를 입력받아 파일 이름을 일괄 변경하는 30줄짜리 개인용 스크립트
   - (c) 하나의 코드베이스로 모바일과 웹에서도 동작하는 간단한 할 일 앱

5. **PyQt6 → PySide6 변환**: 웹에서 찾은 아래 PyQt6 코드 조각에서 PySide6에 맞게 수정해야 할 부분을 모두 찾아 고쳐 보세요.
   ```python
   from PyQt6.QtCore import QObject, Qt, pyqtSignal, pyqtSlot

   class Worker(QObject):
       finished = pyqtSignal(str)

       @pyqtSlot()
       def run(self):
           self.finished.emit("완료")
   ```

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
