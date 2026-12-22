# 11장. QPainter 커스텀 드로잉과 QGraphicsView

📖 [◀ 이전: 10장. Model/View 아키텍처와 QTableView](ch10-ModelView와QTableView.md) | [목차](00-목차.md) | [다음: 12장. 데이터 시각화: Matplotlib·PyQtGraph 연동 ▶](ch12-Matplotlib과PyQtGraph연동.md)

---

Qt가 제공하는 기본 위젯과 QSS 스타일만으로도 대부분의 업무용 화면을 만들 수 있습니다. 하지만 아날로그 게이지, 원형 프로그레스 링, 노드 다이어그램, 이미지 주석 편집기, 2D 지도 뷰어처럼 표준 위젯에 없는 시각 요소가 필요할 때는 화면에 직접 그림을 그려야 합니다.

PySide6는 이를 위해 두 가지 도구를 제공합니다. 첫 번째는 위젯 표면에 픽셀·벡터 명령을 직접 내리는 저수준 2D 엔진 **`QPainter`**, 두 번째는 수백~수만 개의 도형 객체를 씬(Scene) 위에 올려두고 확대·축소·드래그·충돌 감지를 자동으로 관리하는 **`QGraphicsView` 프레임워크**입니다. 이 장에서는 두 방식의 원리와 선택 기준을 익히고 실전 예제를 작성합니다.

## 1. `QPainter`와 `paintEvent`의 기본 규칙

Qt에서 위젯에 직접 그림을 그릴 때는 반드시 **`paintEvent(self, event: QPaintEvent)`** 메서드 안에서만 `QPainter`를 생성해 그려야 합니다.

- 버튼 클릭 슬롯이나 타이머에서 직접 `QPainter(self)`를 호출하지 않습니다.
- 대신 상태를 변경한 뒤 **`self.update()`**를 호출해 Qt 이벤트 루프에 "다시 그리기가 필요합니다"라고 요청합니다.
- `self.repaint()`는 즉시 강제로 다시 그리지만, `update()`는 여러 요청을 병합해 깜빡임과 불필요한 CPU 낭비를 막아 줍니다.

### `QPen`과 `QBrush`

`QPainter`의 그리기 도구는 크게 세 가지입니다.

| 클래스 | 역할 | 주요 속성 |
| --- | --- | --- |
| `QPen` | 도형의 외곽선과 선 스타일 | 색상, 굵기(`width`), 선 패턴(`SolidLine`, `DashLine`), 끝 모양(`RoundCap`) |
| `QBrush` | 도형 내부 채우기 | 단색, 패턴, 그라디언트(`QLinearGradient`, `QRadialGradient`) |
| `QFont` | 텍스트 글꼴 | 패밀리, 크기, 굵기 |

안티앨리어싱을 켜려면 `painter.setRenderHint(QPainter.RenderHint.Antialiasing)`를 호출합니다. 곡선과 원, 대각선이 훨씬 매끄럽게 표현됩니다.

## 2. 기본 도형과 그라디언트 그리기

다음 예제는 한 캔버스 위에 둥근 사각형, 선형 그라디언트, 점선, 원호, 텍스트를 모두 그려 보는 기초 예제입니다.

```python
import sys
from PySide6.QtCore import QRectF, Qt
from PySide6.QtGui import (
    QBrush,
    QColor,
    QFont,
    QLinearGradient,
    QPainter,
    QPaintEvent,
    QPen,
)
from PySide6.QtWidgets import QApplication, QMainWindow, QWidget


class BasicCanvas(QWidget):
    def __init__(self) -> None:
        super().__init__()
        self.setMinimumSize(460, 280)

    def paintEvent(self, event: QPaintEvent) -> None:
        painter = QPainter(self)
        painter.setRenderHint(QPainter.RenderHint.Antialiasing)

        # 1) 배경 그라디언트
        grad = QLinearGradient(0, 0, self.width(), self.height())
        grad.setColorAt(0.0, QColor("#f8fafc"))
        grad.setColorAt(1.0, QColor("#e2e8f0"))
        painter.fillRect(self.rect(), QBrush(grad))

        # 2) 둥근 사각형 (외곽선 + 채우기)
        painter.setPen(QPen(QColor("#2563eb"), 3))
        painter.setBrush(QBrush(QColor("#dbeafe")))
        painter.drawRoundedRect(QRectF(30, 30, 170, 100), 14, 14)

        # 3) 원 (채우기만)
        painter.setPen(Qt.PenStyle.NoPen)
        painter.setBrush(QBrush(QColor("#10b981")))
        painter.drawEllipse(QRectF(240, 30, 100, 100))

        # 4) 점선
        dash_pen = QPen(QColor("#475569"), 2, Qt.PenStyle.DashLine)
        painter.setPen(dash_pen)
        painter.drawLine(30, 170, 420, 170)

        # 5) 텍스트
        painter.setPen(QColor("#0f172a"))
        painter.setFont(QFont("맑은 고딕", 13, QFont.Weight.Bold))
        painter.drawText(QRectF(30, 190, 400, 40), Qt.AlignmentFlag.AlignCenter, "QPainter 2D 드로잉")

        painter.end()


class MainWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QPainter 기초")
        self.setCentralWidget(BasicCanvas())


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())
```

> **참고**: Qt의 `drawArc()` / `drawPie()` 각도 단위는 **1/16도**입니다. 즉 90도는 `90 * 16`, 360도는 `360 * 16`으로 전달해야 하며, 0도는 3시 방향이고 반시계 방향이 양수(+)입니다.

## 3. 실전 커스텀 위젯: 원형 프로그레스 게이지

`QPainter`의 진가는 재사용 가능한 커스텀 위젯을 만들 때 드러납니다. 다음 예제는 `QSlider`와 연결되어 부드럽게 회전하는 원형 게이지 위젯입니다.

```python
import sys
from PySide6.QtCore import QRectF, Qt
from PySide6.QtGui import QColor, QFont, QPainter, QPaintEvent, QPen
from PySide6.QtWidgets import (
    QApplication,
    QMainWindow,
    QSlider,
    QVBoxLayout,
    QWidget,
)


class CircularGauge(QWidget):
    def __init__(self, value: int = 65) -> None:
        super().__init__()
        self._value = value
        self.setMinimumSize(220, 220)

    def value(self) -> int:
        return self._value

    def setValue(self, value: int) -> None:
        clamped = max(0, min(100, value))
        if clamped != self._value:
            self._value = clamped
            self.update()  # paintEvent 요청

    def paintEvent(self, event: QPaintEvent) -> None:
        painter = QPainter(self)
        painter.setRenderHint(QPainter.RenderHint.Antialiasing)

        size = min(self.width(), self.height()) - 28
        x = (self.width() - size) / 2
        y = (self.height() - size) / 2
        rect = QRectF(x, y, size, size)

        # 배경 트랙 원
        track_pen = QPen(QColor("#e2e8f0"), 14)
        track_pen.setCapStyle(Qt.PenCapStyle.RoundCap)
        painter.setPen(track_pen)
        painter.drawArc(rect, 0, 360 * 16)

        # 값에 따른 색상 결정
        if self._value >= 80:
            arc_color = QColor("#10b981")
        elif self._value >= 40:
            arc_color = QColor("#3b82f6")
        else:
            arc_color = QColor("#ef4444")

        # 진행 호 (12시 방향 = 90도에서 시계 방향 = 음수 각도)
        progress_pen = QPen(arc_color, 14)
        progress_pen.setCapStyle(Qt.PenCapStyle.RoundCap)
        painter.setPen(progress_pen)
        span_angle = int(-self._value * 3.6 * 16)
        painter.drawArc(rect, 90 * 16, span_angle)

        # 중앙 퍼센트 텍스트
        painter.setPen(QColor("#0f172a"))
        painter.setFont(QFont("맑은 고딕", 24, QFont.Weight.Bold))
        painter.drawText(rect, Qt.AlignmentFlag.AlignCenter, f"{self._value}%")

        painter.end()


class GaugeWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("커스텀 원형 게이지")
        self.resize(300, 320)

        self.gauge = CircularGauge(65)
        self.slider = QSlider(Qt.Orientation.Horizontal)
        self.slider.setRange(0, 100)
        self.slider.setValue(65)
        self.slider.valueChanged.connect(self.gauge.setValue)

        container = QWidget()
        layout = QVBoxLayout(container)
        layout.addWidget(self.gauge)
        layout.addWidget(self.slider)
        self.setCentralWidget(container)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = GaugeWindow()
    window.show()
    sys.exit(app.exec())
```

### 좌표계 변환: `save()`와 `restore()`

도형을 회전시키거나 이동시킬 때는 `painter.translate()`, `painter.rotate()`, `painter.scale()`을 사용합니다. 변환이 다음 도형에 영향을 주지 않도록 반드시 **`painter.save()`**와 **`painter.restore()`**로 묶어 둡니다.

```python
painter.save()
painter.translate(center_x, center_y)
painter.rotate(angle_deg)
painter.drawLine(0, 0, 0, -needle_length)
painter.restore()
```

## 4. `QPainter` vs `QGraphicsView` 언제 무엇을 쓸까?

간단한 게이지나 차트 한 장은 `QPainter`로 충분합니다. 하지만 화면에 있는 수십·수백 개의 도형을 각각 선택하고, 마우스로 끌어서 위치를 옮기고, 휠로 전체 화면을 확대/축소해야 한다면 `QPainter`만으로 모든 히트 테스트(hit-test)와 좌표 변환을 직접 짜는 것은 너무 버겁습니다.

| 기준 | `QPainter` (단일 위젯) | `QGraphicsView` (씬 그래프) |
| --- | --- | --- |
| 적합 용도 | 게이지, 커스텀 버튼, 단순 차트, 오버레이 | 노드 에디터, 다이어그램, 도면·지도, 2D 게임 |
| 객체 선택·드래그 | 직접 좌표 계산 필요 | `ItemIsSelectable`, `ItemIsMovable` 플래그로 자동 지원 |
| 줌/팬(Zoom/Pan) | 직접 변환 행렬 관리 | `view.scale()`과 `DragMode`로 손쉽게 지원 |
| 대량 아이템 성능 | 전체 다시 그리기 부담 | 화면에 보이는 영역만 추려 효율적 렌더링 |

## 5. `QGraphicsView` / `QGraphicsScene` 기초 구조

`QGraphicsView` 프레임워크도 Model/View처럼 세 계층으로 나뉩니다.

- **`QGraphicsScene`**: 2D 월드(도화지) 그 자체. 아이템들을 보관하고 충돌·선택 상태를 관리합니다.
- **`QGraphicsItem`**: 씬 위에 올라가는 개별 도형(`QGraphicsRectItem`, `QGraphicsEllipseItem`, `QGraphicsTextItem`, `QGraphicsLineItem`, 커스텀 아이템).
- **`QGraphicsView`**: 씬을 화면에 비추는 카메라(창). 하나의 씬에 여러 뷰(예: 메인 뷰 + 미니맵)를 연결할 수 있습니다.

다음 예제는 마우스로 자유롭게 선택·이동할 수 있는 노드 사각형·원·텍스트 아이템을 배치하고, 마우스 휠로 캔버스를 확대/축소하는 2D 씬 뷰어입니다.

```python
import sys
from PySide6.QtCore import Qt
from PySide6.QtGui import QBrush, QColor, QFont, QPainter, QPen, QWheelEvent
from PySide6.QtWidgets import (
    QApplication,
    QGraphicsEllipseItem,
    QGraphicsItem,
    QGraphicsRectItem,
    QGraphicsScene,
    QGraphicsTextItem,
    QGraphicsView,
    QMainWindow,
)


class ZoomableGraphicsView(QGraphicsView):
    def __init__(self, scene: QGraphicsScene) -> None:
        super().__init__(scene)
        self.setRenderHint(QPainter.RenderHint.Antialiasing)
        self.setDragMode(QGraphicsView.DragMode.RubberBandDrag)
        self.setTransformationAnchor(QGraphicsView.ViewportAnchor.AnchorUnderMouse)
        self._zoom_factor = 1.15

    def wheelEvent(self, event: QWheelEvent) -> None:
        if event.angleDelta().y() > 0:
            self.scale(self._zoom_factor, self._zoom_factor)
        else:
            factor = 1.0 / self._zoom_factor
            self.scale(factor, factor)


class SceneWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QGraphicsView 2D 씬 그래프 예제")
        self.resize(680, 440)

        self.scene = QGraphicsScene(0, 0, 620, 380)
        self.scene.setBackgroundBrush(QBrush(QColor("#f8fafc")))

        # 이동·선택 가능한 사각형 노드
        rect_item = QGraphicsRectItem(40, 60, 150, 90)
        rect_item.setBrush(QBrush(QColor("#dbeafe")))
        rect_item.setPen(QPen(QColor("#2563eb"), 2))
        rect_item.setFlags(
            QGraphicsItem.GraphicsItemFlag.ItemIsMovable
            | QGraphicsItem.GraphicsItemFlag.ItemIsSelectable
        )
        self.scene.addItem(rect_item)

        label = QGraphicsTextItem("드래그해 보세요", rect_item)
        label.setDefaultTextColor(QColor("#1e3a8a"))
        label.setFont(QFont("맑은 고딕", 10, QFont.Weight.Bold))
        label.setPos(52, 92)

        # 이동·선택 가능한 원형 노드
        ellipse_item = QGraphicsEllipseItem(300, 120, 120, 120)
        ellipse_item.setBrush(QBrush(QColor("#dcfce7")))
        ellipse_item.setPen(QPen(QColor("#16a34a"), 2))
        ellipse_item.setFlags(
            QGraphicsItem.GraphicsItemFlag.ItemIsMovable
            | QGraphicsItem.GraphicsItemFlag.ItemIsSelectable
        )
        self.scene.addItem(ellipse_item)

        # 씬 안내 텍스트
        hint = QGraphicsTextItem("도형을 끌어 이동하고, 마우스 휠로 확대/축소해 보세요.")
        hint.setDefaultTextColor(QColor("#475569"))
        hint.setPos(20, 12)
        self.scene.addItem(hint)

        self.view = ZoomableGraphicsView(self.scene)
        self.setCentralWidget(self.view)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = SceneWindow()
    window.show()
    sys.exit(app.exec())
```

### 부모-자식 아이템 묶기

위 코드에서 `QGraphicsTextItem("드래그해 보세요", rect_item)`처럼 두 번째 인자로 `rect_item`을 넘기면 텍스트가 사각형의 **자식 아이템**이 됩니다. 따라서 사각형을 마우스로 끌어 옮길 때 텍스트도 함께 따라다닙니다. 단, 자식 아이템의 좌표(`setPos`)는 부모 아이템의 로컬 좌표계 기준임을 기억하세요.

### 커스텀 `QGraphicsItem` 만들기

복잡한 노드(예: 입출력 포트가 있는 블록)를 만들 때는 `QGraphicsItem`을 상속해 두 가지 메서드를 재정의합니다.

- `boundingRect(self) -> QRectF`: 아이템이 차지하는 최소 사각형 영역(충돌 검사와 다시 그리기 범위에 사용)
- `paint(self, painter, option, widget)`: 실제 드로잉 코드

`boundingRect()`가 실제로 그리는 영역보다 작으면 화면을 이동할 때 잔상이 남습니다. 외곽선 두께(`pen_width / 2`)만큼 여유를 두어 반환하는 것이 안전합니다.

## 요약

- 직접 그리는 커스텀 위젯은 `paintEvent()` 내부에서 `QPainter`를 생성해 그리며, 갱신이 필요할 때는 `self.update()`를 호출합니다.
- `QPen`은 선·외곽선, `QBrush`는 채우기, `QFont`는 텍스트 스타일을 담당하며, `RenderHint.Antialiasing`으로 매끄러운 곡선을 그립니다.
- `drawArc()`의 각도는 1/16도 단위이고, 좌표계 변환은 `save()`/`restore()`로 범위를 격리합니다.
- 단일 커스텀 위젯은 `QPainter`로, 다수의 선택·이동·확대/축소 가능한 도형 객체는 `QGraphicsScene` / `QGraphicsView` / `QGraphicsItem`으로 구현합니다.

## 연습문제

1. `CircularGauge` 위젯에 제목 문자열(예: `"CPU 사용률"`)을 중앙 숫자 아래에 함께 표시하는 옵션을 추가해 보세요.
2. `QPainter`로 현재 시각을 아날로그 시계 바늘(시침, 분침, 초침)로 표시하는 위젯을 만들고, `QTimer(1000)`로 1초마다 `update()`를 호출해 보세요.
3. `QGraphicsView` 예제에 "노드 추가" 버튼을 달아 클릭할 때마다 무작위 위치에 번호가 매겨진 이동 가능한 사각형 노드가 추가되게 만들어 보세요.
4. `QGraphicsScene`에서 두 노드를 선택한 뒤 "삭제" 버튼이나 `Delete` 키를 누르면 선택된 아이템이 모두 제거되도록 구현해 보세요(`scene.selectedItems()` 활용).
5. `setTransformationAnchor(AnchorUnderMouse)`를 제거했을 때와 유지했을 때 마우스 휠 확대/축소 중심이 어떻게 달라지는지 비교해 보세요.

---

📖 [◀ 이전: 10장. Model/View 아키텍처와 QTableView](ch10-ModelView와QTableView.md) | [목차](00-목차.md) | [다음: 12장. 데이터 시각화: Matplotlib·PyQtGraph 연동 ▶](ch12-Matplotlib과PyQtGraph연동.md)
