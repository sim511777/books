# 12장. 데이터 시각화: Matplotlib·PyQtGraph 연동

📖 [◀ 이전: 11장. QPainter 커스텀 드로잉과 QGraphicsView](ch11-QPainter와QGraphicsView.md) | [목차](00-목차.md) | [다음: 13장. QThread, QRunnable과 비동기 작업 ▶](ch13-QThread와비동기작업.md)

---

`QPainter`로 간단한 게이지나 막대그래프는 직접 그릴 수 있지만, 로그 스케일 축, 범례, 오차 막대, 줌·팬 툴바, 수만 포인트의 실시간 센서 파형까지 직접 구현하는 것은 비효율적입니다. Python 생태계에는 이미 검증된 시각화 라이브러리인 **Matplotlib**과 **PyQtGraph**가 있으며, 두 라이브러리 모두 PySide6 위젯으로 손쉽게 임베드할 수 있습니다.

이 장에서는 두 라이브러리의 장단점과 선택 기준을 정리한 뒤, Matplotlib의 `FigureCanvasQTAgg` + `NavigationToolbar2QT` 임베드, 그리고 PyQtGraph로 초당 수십 프레임의 실시간 고속 그래프를 그리는 방법을 실습합니다.

## 1. Matplotlib vs PyQtGraph 선택 기준

먼저 필요한 패키지를 가상 환경에 설치합니다.

```bash
pip install matplotlib pyqtgraph numpy
```

두 라이브러리는 목적이 뚜렷하게 다릅니다.

| 비교 항목 | Matplotlib (`FigureCanvasQTAgg`) | PyQtGraph (`PlotWidget`) |
| --- | --- | --- |
| 강점 | 논문·보고서 수준의 정교한 정적/대화형 차트 | 실시간 고속 업데이트(Qt GraphicsView 기반) |
| 렌더링 속도 | 수천~수만 포인트 실시간 갱신 시 느림 | 수만 포인트, 30~60 FPS도 매끄럽게 처리 |
| 차트 종류 | 선, 막대, 산점도, 히스토그램, 박스플롯, 히트맵 등 매우 풍부 | 선, 산점도, 히스토그램, 이미지, ROI, 실시간 스코프에 특화 |
| 이미지 내보내기 | PNG/SVG/PDF 출판 품질 저장 매우 우수 | PNG/SVG 가능하나 보고서 조판 기능은 단순 |
| 대표 활용 | CSV 데이터 탐색기, 분석 리포트 앱 | 오실로스코프, IoT 센서 모니터, 금융 실시간 틱 차트 |

요약하면 **분석·리포트 중심 화면은 Matplotlib**, **실시간 스트리밍·대용량 인터랙티브 파형은 PyQtGraph**가 정답입니다.

## 2. Matplotlib `FigureCanvasQTAgg` 임베드하기

Qt 6(PySide6)에서 Matplotlib을 임베드할 때는 `matplotlib.backends.backend_qtagg` 모듈의 `FigureCanvasQTAgg`와 `NavigationToolbar2QT`를 사용합니다. 이 백엔드는 PySide6, PyQt6, PySide2, PyQt5를 모두 자동 지원합니다.

핵심 패턴은 다음과 같습니다.

1. `Figure(figsize=(6, 4), dpi=100)` 객체를 만듭니다. (`pyplot.figure()` 전역 상태를 쓰면 멀티 윈도우에서 충돌하기 쉽습니다.)
2. `FigureCanvasQTAgg(figure)`로 Qt 위젯을 생성합니다.
3. 필요하면 `NavigationToolbar2QT(canvas, parent)`를 함께 배치해 줌, 팬, 원본 복귀, 이미지 저장 버튼을 그대로 얻습니다.
4. 데이터를 갱신한 뒤 **`canvas.draw_idle()`**을 호출해 UI 이벤트 루프에 맞춰 효율적으로 다시 그립니다.

> **참고**: 그래프 안에 한글 제목이나 축 레이블을 넣을 때 네모(□□□)로 깨진다면 OS에 설치된 한글 폰트를 지정해야 합니다. Windows에서는 `"Malgun Gothic"`, macOS에서는 `"AppleGothic"`, Linux에서는 `"NanumGothic"`을 `matplotlib.rcParams["font.family"]`에 설정하고, 마이너스 기호 깨짐 방지를 위해 `matplotlib.rcParams["axes.unicode_minus"] = False`를 함께 설정합니다.

다음 예제는 콤보박스로 차트 종류(선 그래프 / 막대 그래프 / 산점도)를 즉시 바꾸고, 확대·저장 툴바까지 제공하는 완성된 Matplotlib 임베드 앱입니다.

```python
import sys
import numpy as np
import matplotlib
from matplotlib.backends.backend_qtagg import FigureCanvasQTAgg, NavigationToolbar2QT
from matplotlib.figure import Figure
from PySide6.QtWidgets import (
    QApplication,
    QComboBox,
    QHBoxLayout,
    QLabel,
    QMainWindow,
    QPushButton,
    QVBoxLayout,
    QWidget,
)

# 한글 및 마이너스 기호 깨짐 방지 (환경에 맞는 폰트 사용)
if sys.platform == "win32":
    matplotlib.rcParams["font.family"] = "Malgun Gothic"
elif sys.platform == "darwin":
    matplotlib.rcParams["font.family"] = "AppleGothic"
matplotlib.rcParams["axes.unicode_minus"] = False


class MplChartWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("Matplotlib + PySide6 연동")
        self.resize(760, 540)

        self.rng = np.random.default_rng(42)

        # 컨트롤 영역
        self.chart_combo = QComboBox()
        self.chart_combo.addItems(["선 그래프", "막대 그래프", "산점도"])
        self.chart_combo.currentTextChanged.connect(self.update_chart)

        refresh_btn = QPushButton("데이터 다시 생성")
        refresh_btn.clicked.connect(self.update_chart)

        controls = QHBoxLayout()
        controls.addWidget(QLabel("차트 유형:"))
        controls.addWidget(self.chart_combo)
        controls.addWidget(refresh_btn)
        controls.addStretch()

        # Matplotlib Figure + Canvas + Toolbar
        self.figure = Figure(figsize=(6, 4), dpi=100)
        self.ax = self.figure.add_subplot(111)
        self.canvas = FigureCanvasQTAgg(self.figure)
        self.toolbar = NavigationToolbar2QT(self.canvas, self)

        container = QWidget()
        layout = QVBoxLayout(container)
        layout.addLayout(controls)
        layout.addWidget(self.toolbar)
        layout.addWidget(self.canvas)
        self.setCentralWidget(container)

        self.update_chart()

    def update_chart(self) -> None:
        kind = self.chart_combo.currentText()
        self.ax.clear()

        if kind == "선 그래프":
            x = np.linspace(0, 10, 200)
            y = np.sin(x) + self.rng.normal(0, 0.12, size=x.size)
            self.ax.plot(x, y, color="#2563eb", linewidth=1.8, label="측정 신호")
            self.ax.plot(x, np.sin(x), color="#ef4444", linestyle="--", label="기준 sin(x)")
            self.ax.set_title("노이즈가 포함된 사인파")
            self.ax.set_xlabel("시간 (s)")
            self.ax.set_ylabel("진폭")
            self.ax.legend()

        elif kind == "막대 그래프":
            categories = ["1분기", "2분기", "3분기", "4분기"]
            values = self.rng.integers(50, 150, size=4)
            bars = self.ax.bar(categories, values, color=["#3b82f6", "#10b981", "#f59e0b", "#6366f1"])
            self.ax.bar_label(bars, padding=3)
            self.ax.set_title("분기별 매출 현황")
            self.ax.set_ylabel("매출 (백만 원)")

        else:
            x = self.rng.normal(0, 1, 180)
            y = x * 0.7 + self.rng.normal(0, 0.6, 180)
            self.ax.scatter(x, y, c=y, cmap="viridis", alpha=0.8, edgecolors="white", linewidth=0.5)
            self.ax.set_title("상관관계 산점도")
            self.ax.set_xlabel("변수 X")
            self.ax.set_ylabel("변수 Y")

        self.ax.grid(True, linestyle=":", alpha=0.6)
        self.figure.tight_layout()
        self.canvas.draw_idle()


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MplChartWindow()
    window.show()
    sys.exit(app.exec())
```

### Matplotlib 성능 팁

실시간까지는 아니더라도 자주 갱신해야 한다면 매번 `ax.clear()` 후 다시 그리는 대신, 처음 반환된 `line` 객체에 **`line.set_data(x, y)`**만 호출하고 `canvas.draw_idle()`을 부르면 훨씬 빠릅니다.

## 3. PyQtGraph로 실시간 고속 그래프 그리기

센서 모니터링이나 실시간 대시보드처럼 1초에 20~60번씩 그래프를 업데이트해야 할 때는 **PyQtGraph**가 압도적으로 유리합니다.

PyQtGraph는 내부적으로 Qt의 `QGraphicsView`와 NumPy 배열을 직접 사용하므로 프레임 드롭이 거의 없고, 마우스 드래그(패닝)·휠(확대/축소)·오른쪽 클릭 메뉴(축 범위, 내보내기)가 기본으로 내장되어 있습니다.

다음은 `QTimer`를 30ms(약 33 FPS) 간격으로 돌려 두 개의 실시간 파형을 동시에 갱신하는 예제입니다.

```python
import sys
import numpy as np
import pyqtgraph as pg
from PySide6.QtCore import QTimer
from PySide6.QtWidgets import (
    QApplication,
    QHBoxLayout,
    QLabel,
    QMainWindow,
    QPushButton,
    QVBoxLayout,
    QWidget,
)


class RealtimePlotWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("PyQtGraph 실시간 고속 그래프")
        self.resize(800, 480)

        # 전역 스타일 설정 (PlotWidget 생성 전 호출 권장)
        pg.setConfigOption("background", "w")
        pg.setConfigOption("foreground", "#1e293b")
        pg.setConfigOptions(antialias=True)

        self.plot_widget = pg.PlotWidget(title="실시간 센서 파형 모니터")
        self.plot_widget.showGrid(x=True, y=True, alpha=0.3)
        self.plot_widget.setLabel("left", "전압", units="V")
        self.plot_widget.setLabel("bottom", "샘플 인덱스")
        self.plot_widget.setYRange(-2.2, 2.2)
        self.plot_widget.addLegend()

        self.max_points = 300
        self.x = np.arange(self.max_points)
        self.ch1 = np.zeros(self.max_points)
        self.ch2 = np.zeros(self.max_points)
        self.phase = 0.0

        self.curve1 = self.plot_widget.plot(
            self.x, self.ch1, pen=pg.mkPen("#2563eb", width=2), name="채널 1 (Sin)"
        )
        self.curve2 = self.plot_widget.plot(
            self.x, self.ch2, pen=pg.mkPen("#ef4444", width=2), name="채널 2 (Cos)"
        )

        # 제어 버튼
        self.toggle_btn = QPushButton("일시 정지")
        self.toggle_btn.setCheckable(True)
        self.toggle_btn.toggled.connect(self._on_toggle)

        self.status_label = QLabel("상태: 수신 중 (약 33 FPS)")

        controls = QHBoxLayout()
        controls.addWidget(self.toggle_btn)
        controls.addWidget(self.status_label)
        controls.addStretch()

        container = QWidget()
        layout = QVBoxLayout(container)
        layout.addWidget(self.plot_widget)
        layout.addLayout(controls)
        self.setCentralWidget(container)

        # 30ms 타이머로 고속 갱신
        self.timer = QTimer(self)
        self.timer.setInterval(30)
        self.timer.timeout.connect(self._update_data)
        self.timer.start()

    def _update_data(self) -> None:
        self.phase += 0.12
        rng = np.random.default_rng()
        new_val1 = np.sin(self.phase) + rng.normal(0, 0.08)
        new_val2 = 0.8 * np.cos(self.phase * 1.5) + rng.normal(0, 0.06)

        # 링 버퍼처럼 왼쪽으로 밀고 새 값 추가
        self.ch1 = np.roll(self.ch1, -1)
        self.ch1[-1] = new_val1
        self.ch2 = np.roll(self.ch2, -1)
        self.ch2[-1] = new_val2

        # 기존 curve 객체의 데이터만 교체 (재생성하지 않음)
        self.curve1.setData(self.x, self.ch1)
        self.curve2.setData(self.x, self.ch2)

    def _on_toggle(self, paused: bool) -> None:
        if paused:
            self.timer.stop()
            self.toggle_btn.setText("재개")
            self.status_label.setText("상태: 일시 정지됨")
        else:
            self.timer.start()
            self.toggle_btn.setText("일시 정지")
            self.status_label.setText("상태: 수신 중 (약 33 FPS)")


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = RealtimePlotWindow()
    window.show()
    sys.exit(app.exec())
```

### PyQtGraph에서 자주 겪는 주의 사항

- **바인딩 충돌**: 가상 환경에 PyQt6와 PySide6가 함께 설치되어 있으면 PyQtGraph가 엉뚱한 바인딩을 선택할 수 있습니다. 프로그램 최상단에서 `import PySide6`를 먼저 하거나 환경 변수 `QT_API=pyside6`를 설정하세요.
- **객체 재생성 금지**: 타이머 콜백 안에서 `plot_widget.plot(...)`을 계속 호출하면 곡선 객체가 무한히 쌓여 메모리가 증가하고 급격히 느려집니다. 반드시 미리 만든 `curve` 객체에 **`curve.setData(...)`**만 호출해야 합니다.
- **다크 테마 대응**: `pg.setConfigOption("background", "#1e293b")`처럼 테마 전환 시점에 배경/전경색을 함께 맞춰 주면 앱 전체의 통일감이 살아납니다.

## 4. `QTabWidget`으로 두 라이브러리 함께 쓰기

실무 앱에서는 한쪽 탭에는 실시간 모니터링(`PyQtGraph`), 다른 쪽 탭에는 누적 데이터 통계 리포트(`Matplotlib`)를 배치하는 조합을 자주 씁니다. 두 라이브러리 모두 결국 `QWidget`이므로 `QVBoxLayout`, `QSplitter`, `QTabWidget` 어디에나 자유롭게 섞어 넣을 수 있습니다.

```python
tabs = QTabWidget()
tabs.addTab(realtime_plot_widget, "실시간 모니터 (PyQtGraph)")
tabs.addTab(mpl_canvas_container, "통계 리포트 (Matplotlib)")
```

## 요약

- 보고서·출판 품질의 다양한 통계 차트는 **Matplotlib**(`FigureCanvasQTAgg` + `NavigationToolbar2QT`), 실시간 고속 파형과 대용량 인터랙티브 그래프는 **PyQtGraph**(`PlotWidget`)가 적합합니다.
- Matplotlib 임베드 시에는 `pyplot` 전역 상태 대신 `Figure()` 객체를 직접 생성해 `FigureCanvasQTAgg`에 연결하고 `canvas.draw_idle()`로 갱신합니다.
- 한글 폰트 깨짐을 막기 위해 OS에 맞는 폰트와 `axes.unicode_minus = False`를 설정합니다.
- PyQtGraph 실시간 갱신 시에는 `plot()`으로 만든 곡선 객체에 `setData()`로 NumPy 배열만 교체해 메모리 누수와 성능 저하를 방지합니다.

## 연습문제

1. Matplotlib 예제에 "PNG로 저장" 버튼을 추가해 `QFileDialog.getSaveFileName()`으로 경로를 받은 뒤 `self.figure.savefig(path, dpi=200)`으로 저장하는 기능을 구현해 보세요.
2. Matplotlib 예제에 `QCheckBox("격자 표시")`를 추가해 체크 상태에 따라 `self.ax.grid()`를 켜고 끌 수 있게 만들어 보세요.
3. PyQtGraph 실시간 그래프에 `QSlider`를 연결해 타이머 갱신 주기(10ms~200ms)를 실행 중에 실시간으로 조절할 수 있게 해 보세요.
4. PyQtGraph에서 마우스 커서 위치를 따라 움직이는 수직/수평 십자선(`pg.InfiniteLine`)을 추가하고, 현재 좌표값을 상태 표시줄에 표시해 보세요.
5. `QTabWidget`을 사용해 탭 1에는 PyQtGraph 실시간 파형, 탭 2에는 현재 버퍼(`self.ch1`)의 분포를 보여주는 Matplotlib 히스토그램을 배치해 보세요.

---

📖 [◀ 이전: 11장. QPainter 커스텀 드로잉과 QGraphicsView](ch11-QPainter와QGraphicsView.md) | [목차](00-목차.md) | [다음: 13장. QThread, QRunnable과 비동기 작업 ▶](ch13-QThread와비동기작업.md)
