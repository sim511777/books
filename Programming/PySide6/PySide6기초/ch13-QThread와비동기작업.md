# 13장. QThread, QRunnable과 비동기 작업

📖 [◀ 이전: 12장. 데이터 시각화: Matplotlib·PyQtGraph 연동](ch12-Matplotlib과PyQtGraph연동.md) | [목차](00-목차.md) | [다음: 14장. 파일 입출력, QSettings와 SQLite ▶](ch14-파일입출력QSettings와SQLite.md)

---

데스크톱 애플리케이션에서 대용량 CSV 파일을 읽거나, 네트워크 API를 호출하거나, 이미지 변환·데이터 분석처럼 몇 초 이상 걸리는 작업을 버튼 클릭 슬롯 안에서 직접 실행하면 화면이 하얗게 변하고 운영체제가 "응답 없음" 경고를 띄웁니다. 이를 **UI 프리징(UI Freezing)**이라고 합니다.

PySide6에서는 GUI를 담당하는 메인 스레드의 이벤트 루프를 막지 않기 위해 `QThread`와 워커 객체 패턴, 또는 `QThreadPool`/`QRunnable`을 사용해 시간이 오래 걸리는 작업을 백그라운드 스레드로 분리합니다. 이 장에서는 Qt의 스레드 친화도(Thread Affinity) 개념을 이해하고, 안전한 진행률 보고·취소 처리·종료 정리까지 실무에서 바로 쓸 수 있는 비동기 패턴을 익힙니다.

---

## 13.1 UI 프리징의 원인과 Qt 스레드 모델

PySide6 애플리케이션은 실행 시 `app.exec()`를 호출해 **메인 스레드(GUI 스레드)** 위에서 이벤트 루프를 돌립니다. 마우스 클릭, 키보드 입력, 창 다시 그리기, 타이머 이벤트가 모두 이 루프 안에서 하나씩 순서대로 처리됩니다.

따라서 어떤 슬롯 함수가 5초 동안 블로킹(Blocking)되면, 그동안 OS가 보낸 다시 그리기 요청이나 취소 버튼 클릭 이벤트가 큐에 쌓인 채 전혀 처리되지 못합니다.

```python
# 나쁜 예: 메인 스레드에서 블로킹 작업 실행 (UI가 완전히 멈춤)
import time
from PySide6.QtWidgets import QPushButton, QLabel

def on_start_clicked(self) -> None:
    self.label.setText("작업 중...")  # 화면에 그려질 기회조차 없음
    time.sleep(5)                     # 5초간 이벤트 루프 정지
    self.label.setText("완료!")
```

> **참고**: `QApplication.processEvents()`를 반복문 중간에 끼워 넣어 급한 불을 끄는 코드도 종종 보이지만, 재진입(Re-entrancy) 버그와 예상치 못한 창 종료 오류를 유발하기 쉽습니다. 장시간 작업에는 반드시 백그라운드 스레드를 사용하세요.

### Qt 스레드 설계의 핵심 원칙

PySide6에서 멀티스레딩 코드를 작성할 때는 다음 세 가지 규칙을 항상 지켜야 합니다.

1. **위젯은 메인 스레드에서만 조작한다**: `QWidget` 및 그 하위 클래스는 스레드 안전(Thread-safe)하지 않습니다. 워커 스레드에서 `self.label.setText(...)`나 `self.progress.setValue(...)`를 직접 호출하면 경고가 발생하거나 프로그램이 즉시 비정상 종료(크래시)될 수 있습니다.
2. **스레드 간 데이터 전달은 시그널과 슬롯으로 한다**: 워커 객체가 `Signal`을 방출(`emit`)하면, Qt가 수신 객체가 속한 스레드의 이벤트 큐에 이벤트를 자동으로 넣습니다(`QueuedConnection`). 덕분에 메인 스레드의 슬롯이 안전하게 UI를 갱신합니다.
3. **Python GIL의 특성을 고려한다**: I/O 바운드 작업(파일 읽기, 네트워크 요청, `time.sleep`, DB 쿼리)과 C/C++ 확장(`numpy`, `pandas`, OpenCV 등) 연산은 GIL을 해제하므로 스레드로 충분한 병렬 효과를 얻습니다. 반면 순수 Python CPU 바운드 연산을 여러 코어에 분산해야 한다면 `concurrent.futures.ProcessPoolExecutor`나 `multiprocessing`을 함께 검토해야 합니다.

### 스레드 친화도(Thread Affinity)

모든 `QObject` 인스턴스는 자신이 속한 스레드, 즉 **스레드 친화도**를 가집니다. `moveToThread(thread)`를 호출하면 해당 객체의 슬롯이 대상 `QThread`의 이벤트 루프에서 실행되도록 소속을 바꿀 수 있습니다. 단, **부모(`parent`)가 지정된 `QObject`는 `moveToThread()`로 옮길 수 없으며**, 반드시 `parent=None`인 상태에서 이동시켜야 합니다.

---

## 13.2 워커 객체 패턴과 moveToThread

Qt 공식 문서에서 권장하는 대표적인 비동기 패턴은 `QThread`를 상속하는 것이 아니라, **`QObject`를 상속한 워커(Worker) 객체를 만들어 `QThread`로 이동(`moveToThread`)**시키는 방식입니다.

![PySide6 QThread 워커 객체 패턴](images/ch13-qthread-worker.svg)

위 그림처럼 `MainWindow`(메인 스레드)는 `QThread`와 `Worker`를 생성하고 `worker.moveToThread(thread)`를 호출합니다. 그다음 시그널/슬롯으로 두 스레드를 느슨하게 연결합니다.

- `thread.started` → `worker.run` (스레드가 시작되면 워커 메서드 실행)
- `worker.progress` → `window.on_progress` (진행률 UI 갱신)
- `worker.finished` → `thread.quit` (작업이 끝나면 스레드 이벤트 루프 종료)
- `worker.finished` → `worker.deleteLater` (워커 객체 메모리 안전 해제)
- `thread.finished` → `thread.deleteLater` (스레드 객체 메모리 안전 해제)

### 왜 QThread 상속 대신 moveToThread를 권장하는가

`QThread` 자체를 상속해서 `run()`을 오버라이드하면, `QThread` 인스턴스 자체는 여전히 **생성한 쪽(메인 스레드)**에 소속됩니다. 그 결과 `QThread` 하위 클래스 안에 슬롯을 정의하면 개발자 의도와 달리 워커 스레드가 아니라 메인 스레드에서 실행되는 혼란스러운 버그가 자주 발생합니다. 반면 워커 객체를 분리하면 "스레드 관리자(`QThread`)"와 "실제 작업 로직(`Worker`)"의 책임이 명확히 분리됩니다.

### 실전 예제: 진행률과 취소를 지원하는 워커 앱

아래는 가상의 대용량 파일 처리 작업을 백그라운드 스레드에서 수행하면서 진행률을 실시간으로 갱신하고, 사용자가 언제든 취소하거나 창을 안전하게 닫을 수 있는 완전한 예제입니다.

```python
import sys
import time
from PySide6.QtCore import QObject, QThread, Signal, Slot
from PySide6.QtGui import QCloseEvent
from PySide6.QtWidgets import (
    QApplication,
    QHBoxLayout,
    QLabel,
    QMainWindow,
    QProgressBar,
    QPushButton,
    QVBoxLayout,
    QWidget,
)


class FileProcessWorker(QObject):
    """백그라운드 스레드에서 실행되는 워커 객체."""

    progress = Signal(int, str)   # (진행률 %, 현재 단계 설명)
    finished = Signal(str)        # 정상 완료 메시지
    cancelled = Signal()          # 사용자 취소 시그널
    error = Signal(str)           # 예외 발생 시그널

    def __init__(self, total_items: int = 20) -> None:
        super().__init__()  # parent를 지정하지 않아야 moveToThread 가능
        self._total_items = total_items
        self._is_cancelled = False

    def request_cancel(self) -> None:
        """협력적 취소 플래그를 설정합니다."""
        self._is_cancelled = True

    @Slot()
    def run(self) -> None:
        """QThread.started 시그널에 연결되어 워커 스레드에서 실행됩니다."""
        try:
            for i in range(1, self._total_items + 1):
                if self._is_cancelled:
                    self.cancelled.emit()
                    return

                # 실제 I/O 또는 분석 작업을 시뮬레이션
                time.sleep(0.2)

                percent = int((i / self._total_items) * 100)
                self.progress.emit(percent, f"항목 {i}/{self._total_items} 처리 중...")

            self.finished.emit(f"총 {self._total_items}개 항목 처리를 완료했습니다.")
        except Exception as exc:
            self.error.emit(str(exc))


class MainWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QThread 워커 객체 패턴")
        self.resize(460, 180)

        self._thread: QThread | None = None
        self._worker: FileProcessWorker | None = None

        self._status_label = QLabel("대기 중입니다.")
        self._progress_bar = QProgressBar()
        self._progress_bar.setRange(0, 100)
        self._progress_bar.setValue(0)

        self._start_btn = QPushButton("작업 시작")
        self._cancel_btn = QPushButton("취소")
        self._cancel_btn.setEnabled(False)

        self._start_btn.clicked.connect(self.start_task)
        self._cancel_btn.clicked.connect(self.cancel_task)

        btn_layout = QHBoxLayout()
        btn_layout.addWidget(self._start_btn)
        btn_layout.addWidget(self._cancel_btn)

        layout = QVBoxLayout()
        layout.addWidget(self._status_label)
        layout.addWidget(self._progress_bar)
        layout.addLayout(btn_layout)

        container = QWidget()
        container.setLayout(layout)
        self.setCentralWidget(container)

    @Slot()
    def start_task(self) -> None:
        if self._thread is not None:
            return

        self._progress_bar.setValue(0)
        self._status_label.setText("작업을 준비 중...")
        self._start_btn.setEnabled(False)
        self._cancel_btn.setEnabled(True)

        # 1. 스레드와 워커 생성 (parent=None 유지)
        self._thread = QThread(self)
        self._worker = FileProcessWorker(total_items=25)

        # 2. 워커를 백그라운드 스레드로 이동
        self._worker.moveToThread(self._thread)

        # 3. 시그널/슬롯 연결
        self._thread.started.connect(self._worker.run)
        self._worker.progress.connect(self._on_progress)
        self._worker.finished.connect(self._on_finished)
        self._worker.cancelled.connect(self._on_cancelled)
        self._worker.error.connect(self._on_error)

        # 4. 종료 및 메모리 정리 연결
        self._worker.finished.connect(self._thread.quit)
        self._worker.cancelled.connect(self._thread.quit)
        self._worker.error.connect(self._thread.quit)

        self._worker.finished.connect(self._worker.deleteLater)
        self._worker.cancelled.connect(self._worker.deleteLater)
        self._worker.error.connect(self._worker.deleteLater)

        self._thread.finished.connect(self._thread.deleteLater)
        self._thread.finished.connect(self._cleanup_refs)

        # 5. 스레드 시작
        self._thread.start()

    @Slot()
    def cancel_task(self) -> None:
        if self._worker is not None:
            self._cancel_btn.setEnabled(False)
            self._status_label.setText("취소 요청 중...")
            self._worker.request_cancel()

    @Slot(int, str)
    def _on_progress(self, percent: int, message: str) -> None:
        self._progress_bar.setValue(percent)
        self._status_label.setText(message)

    @Slot(str)
    def _on_finished(self, message: str) -> None:
        self._status_label.setText(message)
        self._progress_bar.setValue(100)

    @Slot()
    def _on_cancelled(self) -> None:
        self._status_label.setText("작업이 사용자에 의해 취소되었습니다.")

    @Slot(str)
    def _on_error(self, err_msg: str) -> None:
        self._status_label.setText(f"오류 발생: {err_msg}")

    @Slot()
    def _cleanup_refs(self) -> None:
        self._worker = None
        self._thread = None
        self._start_btn.setEnabled(True)
        self._cancel_btn.setEnabled(False)

    def closeEvent(self, event: QCloseEvent) -> None:
        """스레드가 실행 중일 때 창이 닫히면 안전하게 종료를 기다립니다."""
        if self._thread is not None and self._thread.isRunning():
            if self._worker is not None:
                self._worker.request_cancel()
            self._thread.quit()
            self._thread.wait(3000)  # 최대 3초 대기
        super().closeEvent(event)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())
```

실행 후 **작업 시작** 버튼을 누르면 진행률 막대가 부드럽게 올라가는 동안에도 창을 자유롭게 드래그하거나 크기를 조절할 수 있고, **취소** 버튼도 즉시 반응합니다.

> **주의**: `self._thread`와 `self._worker`를 지역 변수로만 두면 함수가 끝나는 순간 Python 가비지 컬렉터(GC)가 객체를 수거해 `QThread: Destroyed while thread is still running` 오류로 앱이 크래시합니다. 반드시 인스턴스 속성(`self._thread`, `self._worker`)이나 컬렉션에 참조를 보관하고, `thread.finished` 이후에 `None`으로 해제하세요.

---

## 13.3 진행률 보고와 안전한 작업 취소

실무에서는 취소와 예외 처리에서 미묘한 버그가 자주 발생합니다. 다음 세 가지 패턴을 기억해 두면 훨씬 견고한 코드를 작성할 수 있습니다.

### 1. 협력적 취소(Cooperative Cancellation)

`thread.terminate()`로 스레드를 강제로 죽이는 방식은 절대 사용하면 안 됩니다. 파일 핸들이나 DB 트랜잭션이 열린 채로 종료되거나 메모리 락(Lock)이 풀리지 않아 앱 전체가 멈출 수 있습니다. 대신 워커 내부에 취소 플래그(`_is_cancelled`) 또는 `threading.Event`를 두고 루프의 매 반복마다 확인해 스스로 종료하게 해야 합니다.

```python
import threading

class SafeWorker(QObject):
    def __init__(self) -> None:
        super().__init__()
        self._stop_event = threading.Event()

    def request_cancel(self) -> None:
        self._stop_event.set()

    @Slot()
    def run(self) -> None:
        for step in range(100):
            # time.sleep(1.0) 대신 wait(1.0)을 쓰면 취소 즉시 깨어납니다.
            if self._stop_event.wait(timeout=0.5):
                return
```

`time.sleep()` 대신 `threading.Event.wait(timeout=...)`을 사용하면 긴 대기 중에도 취소 버튼을 누른 즉시 대기가 풀려 반응성이 크게 좋아집니다.

### 2. 시그널 과다 방출 방지

워커가 100만 행의 데이터를 처리하면서 행마다 `progress.emit()`을 호출하면 메인 스레드의 이벤트 큐가 포화되어 오히려 UI가 버벅거립니다. 퍼센트가 바뀔 때만, 또는 100ms 간격으로 **쓰로틀링(Throttling)**해서 시그널을 보내세요.

```python
last_percent = -1
for idx, row in enumerate(rows, start=1):
    process(row)
    percent = (idx * 100) // total
    if percent != last_percent:
        last_percent = percent
        self.progress.emit(percent, f"{idx:,}/{total:,}행 처리")
```

### 3. closeEvent에서의 안전한 정리

실행 중인 스레드를 내버려 둔 채 `MainWindow`를 닫으면 프로세스가 바로 종료되지 않거나 파괴된 위젯으로 시그널이 전달됩니다. `closeEvent`에서 취소 요청 → `quit()` → `wait(timeout)` 순서로 정리하는 습관을 들이세요.

---

## 13.4 QThreadPool과 QRunnable로 작업 병렬 처리

이미지 썸네일 50장을 동시에 생성하거나, 여러 URL의 상태를 한꺼번에 조회하는 것처럼 **짧고 독립적인 작업이 많을 때**는 매번 `QThread`를 새로 만들고 파괴하는 오버헤드가 큽니다. 이때는 Qt가 미리 스레드를 재사용하는 **`QThreadPool`과 `QRunnable`**이 적합합니다.

주의할 점은 **`QRunnable`은 `QObject`를 상속하지 않기 때문에 직접 `Signal`을 가질 수 없다**는 것입니다. 따라서 별도의 `WorkerSignals(QObject)` 헬퍼 클래스를 만들어 `QRunnable` 인스턴스가 보유하도록 구성합니다.

```python
import sys
import time
import random
from PySide6.QtCore import QObject, QRunnable, QThreadPool, Signal, Slot
from PySide6.QtWidgets import (
    QApplication,
    QMainWindow,
    QPushButton,
    QTextEdit,
    QVBoxLayout,
    QWidget,
)


class TaskSignals(QObject):
    """QRunnable과 메인 스레드를 연결하는 시그널 컨테이너."""

    started = Signal(int)
    finished = Signal(int, str)
    error = Signal(int, str)


class DownloadTask(QRunnable):
    """스레드 풀에서 실행될 단일 작업."""

    def __init__(self, task_id: int) -> None:
        super().__init__()
        self.task_id = task_id
        self.signals = TaskSignals()
        self.setAutoDelete(True)  # 완료 후 C++ 객체 자동 해제

    @Slot()
    def run(self) -> None:
        self.signals.started.emit(self.task_id)
        try:
            delay = random.uniform(0.5, 2.0)
            time.sleep(delay)
            if self.task_id == 4:
                raise RuntimeError("네트워크 타임아웃 시뮬레이션")
            self.signals.finished.emit(self.task_id, f"완료 ({delay:.2f}초)")
        except Exception as exc:
            self.signals.error.emit(self.task_id, str(exc))


class PoolWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("QThreadPool과 QRunnable 예제")
        self.resize(500, 340)

        self._pool = QThreadPool.globalInstance()
        self._pool.setMaxThreadCount(4)  # 동시에 최대 4개 작업 실행

        self._log = QTextEdit()
        self._log.setReadOnly(True)
        self._btn = QPushButton("작업 8개 일괄 실행")
        self._btn.clicked.connect(self.launch_batch)

        layout = QVBoxLayout()
        layout.addWidget(self._btn)
        layout.addWidget(self._log)

        container = QWidget()
        container.setLayout(layout)
        self.setCentralWidget(container)

        self._log.append(f"스레드 풀 최대 동시 실행 수: {self._pool.maxThreadCount()}")

    @Slot()
    def launch_batch(self) -> None:
        self._log.append("\n--- 새 배치 시작 ---")
        for task_id in range(1, 9):
            task = DownloadTask(task_id)
            task.signals.started.connect(self._on_started)
            task.signals.finished.connect(self._on_finished)
            task.signals.error.connect(self._on_error)
            self._pool.start(task)

    @Slot(int)
    def _on_started(self, task_id: int) -> None:
        self._log.append(f"[시작] 작업 #{task_id}")

    @Slot(int, str)
    def _on_finished(self, task_id: int, detail: str) -> None:
        self._log.append(f"[성공] 작업 #{task_id}: {detail}")

    @Slot(int, str)
    def _on_error(self, task_id: int, err: str) -> None:
        self._log.append(f"[오류] 작업 #{task_id}: {err}")


if __name__ == "__main__":
    app = QApplication(sys.argv)
    win = PoolWindow()
    win.show()
    sys.exit(app.exec())
```

이 예제를 실행하면 작업 8개가 큐에 들어가고 최대 4개씩 병렬로 실행되며, 작업 #4에서 발생한 예외도 앱을 죽이지 않고 `[오류]` 로그로 안전하게 보고됩니다.

---

## 13.5 QThread와 QThreadPool, 다른 비동기 도구의 선택 기준

상황에 따라 가장 적합한 도구를 고르면 불필요한 복잡도를 줄일 수 있습니다.

| 도구 / 방식 | 장점 | 적합한 상황 | 주의할 점 |
| --- | --- | --- | --- |
| `QTimer.singleShot` | 스레드 동기화 불필요 | 아주 짧은 지연 실행, 애니메이션 | 블로킹 작업에는 사용 불가 |
| `QThread` + 워커 객체 | 자체 이벤트 루프 보유, 장기 실행·상태 관리 용이 | 대용량 파일 로딩, 시리얼 통신, 상시 폴링 워커 | 참조 보관 및 `quit()`/`wait()` 정리 필수 |
| `QThreadPool` + `QRunnable` | 스레드 재사용으로 오버헤드 적음, 동시성 제한 간편 | 이미지 일괄 변환, 다중 API 요청 | `QObject` 미상속 → 별도 `Signals` 클래스 필요 |
| `QNetworkAccessManager` | Qt 네이티브 비동기 HTTP 클라이언트 | REST API 호출, 파일 다운로드 | 별도 스레드 없이도 비동기 동작 |
| `ProcessPoolExecutor` | Python GIL 완전 우회 | 순수 Python CPU 집중 연산 | 프로세스 간 직렬화(pickle) 비용 발생 |

> **팁**: `aiohttp`, `httpx` 같은 Python `asyncio` 라이브러리를 PySide6와 결합해야 한다면 `qasync` 같은 패키지를 통해 `asyncio` 이벤트 루프와 Qt 이벤트 루프를 통합할 수 있습니다. 다만 대부분의 데스크톱 앱은 `QThread` 워커 또는 `QThreadPool`만으로도 깔끔하게 해결됩니다.

---

## 요약

- PySide6의 모든 위젯은 메인 스레드의 이벤트 루프에서 동작하므로, 장시간 블로킹 작업은 **UI 프리징**을 유발합니다.
- 워커 스레드에서는 위젯을 직접 조작하지 말고, 반드시 **`Signal`/`Slot`**을 통해 메인 스레드로 결과를 전달합니다.
- `QThread`를 상속하는 대신 `QObject` 기반 워커를 **`moveToThread()`**로 이동시키고, `finished` 시그널에 `quit()`와 `deleteLater()`를 연결하는 패턴이 표준입니다.
- 작업 취소는 강제 종료(`terminate`)가 아닌 **협력적 취소 플래그**로 구현하고, `closeEvent()`에서 `quit()`와 `wait()`로 안전하게 마무리합니다.
- 짧고 독립적인 다수의 작업에는 `QThreadPool`과 `QRunnable`을 사용하며, `TaskSignals(QObject)` 클래스를 조합해 시그널을 방출합니다.

---

## 연습문제

1. `13.2`절의 `FileProcessWorker` 예제를 수정하여 **일시정지(Pause) / 재개(Resume)** 버튼을 추가해 보세요. `threading.Event` 두 개(취소용, 실행 허용용)를 활용하면 깔끔하게 구현할 수 있습니다.
2. 대용량 텍스트 파일의 줄 수와 단어 수를 백그라운드에서 세는 앱을 `QThread` 워커 객체 패턴으로 작성하세요. 10% 단위로만 `progress` 시그널을 방출하도록 쓰로틀링을 적용하세요.
3. `QThreadPool` 예제에서 모든 작업(8개)이 완료되었을 때 상태를 `"모든 작업 완료 (성공 7 / 실패 1)"`처럼 요약해 `QLabel`에 표시하고 버튼을 다시 활성화하도록 확장해 보세요.
4. `worker.moveToThread(thread)`를 호출할 때 `worker`에 부모(`parent=self`)를 지정하면 어떤 일이 발생하는지 직접 테스트해 보고, 출력되는 경고 메시지와 원인을 설명하세요.
5. 다음 작업에 대해 `QThread`, `QThreadPool`, `ProcessPoolExecutor` 중 가장 적합한 선택과 그 이유를 적어 보세요.
   - (a) 폴더 내 PNG 이미지 200장의 썸네일 생성
   - (b) 블루투스 센서로부터 매초 데이터를 수신하는 상시 리스너
   - (c) 순수 Python 반복문으로 1억 이하의 소수를 계산하는 작업

---

📖 [◀ 이전: 12장. 데이터 시각화: Matplotlib·PyQtGraph 연동](ch12-Matplotlib과PyQtGraph연동.md) | [목차](00-목차.md) | [다음: 14장. 파일 입출력, QSettings와 SQLite ▶](ch14-파일입출력QSettings와SQLite.md)
