# 3장. Form 생명주기와 메시지 루프

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 기본 컨트롤과 이벤트 처리 ▶](ch04-기본컨트롤과이벤트처리.md)

---

콘솔 프로그램은 `Main()` 메서드의 첫 줄부터 마지막 줄까지 위에서 아래로 실행된 뒤 곧바로 종료됩니다. 반면 WinForms 같은 GUI 프로그램은 사용자가 버튼을 누르거나, 창 크기를 바꾸거나, 키보드를 입력할 때까지 **끝없이 기다리면서 반응**합니다.

이 장에서는 WinForms가 운영체제로부터 이벤트를 받아 처리하는 **메시지 루프(Message Loop)**의 원리를 이해하고, `Form`이 생성되어 화면에 나타나고 닫히고 메모리에서 해제될 때까지의 **생명주기(Lifecycle)**를 완벽하게 정리합니다.

## 3.1 Win32 메시지 루프와 Application.Run()

Windows 운영체제는 마우스 클릭, 키보드 입력, 창 이동, 화면 다시 그리기 요청 등 모든 사건을 **메시지(Message)**라는 데이터로 변환하여 각 애플리케이션의 스레드 **메시지 큐(Message Queue)**에 넣습니다.

`Program.cs`의 `Application.Run(new MainForm())`은 이 메시지 큐에서 메시지를 하나씩 꺼내 적절한 컨트롤의 `WndProc` 메서드로 전달하는 무한 루프(메시지 펌프)를 실행합니다.

![WinForms 메시지 루프와 Form 이벤트 흐름](images/ch03-event-loop.svg)

흐름을 단계별로 살펴보면 다음과 같습니다.

1. **Windows OS**: 사용자가 마우스로 버튼을 누르면 OS가 `WM_LBUTTONDOWN` 메시지를 앱의 메시지 큐에 적재합니다.
2. **메시지 큐와 `Application.Run()`**: UI 스레드(STA)는 메시지 큐에서 메시지를 순서대로 꺼냅니다.
3. **`WndProc` 디스패치**: `Application`은 대상 윈도우 핸들(`HWND`)을 가진 `Form`이나 컨트롤의 `WndProc(ref Message m)` 메서드를 호출합니다.
4. **이벤트 핸들러 실행**: `Control` 클래스의 기본 `WndProc`가 원시 Win32 메시지를 해석해 `Click`, `Paint`, `KeyDown`, `FormClosing` 같은 익숙한 C# 이벤트로 변환하고, 여러분이 등록한 이벤트 핸들러를 호출합니다.

개념적으로 `Application.Run()` 내부의 루프는 다음과 유사하게 동작합니다.

```text
while (GetMessage(out msg))
{
    TranslateMessage(ref msg);   // 가상 키 입력을 문자 메시지로 변환
    DispatchMessage(ref msg);    // 대상 컨트롤의 WndProc 호출
}
```

이 루프는 종료 메시지(`WM_QUIT`)가 도착할 때까지 계속 반복됩니다.

## 3.2 UI 스레드 블로킹과 응답 없음 현상

메시지 루프 구조를 이해하면 GUI 프로그래밍의 가장 중요한 황금률 하나를 자연스럽게 알 수 있습니다.

> **핵심 원칙**: **UI 스레드에서 오래 걸리는 작업을 절대 동기적으로 실행하지 마세요.**

예를 들어 버튼 클릭 이벤트 안에서 `Thread.Sleep(5000)`이나 대용량 파일 다운로드, 복잡한 DB 쿼리를 그대로 실행하면 어떻게 될까요? 그 5초 동안 UI 스레드는 이벤트 핸들러 안에 갇혀 **메시지 큐에서 다음 메시지를 꺼내지 못합니다.** 그 결과 창을 옮길 수도 없고, 다시 그릴 수도 없으며, Windows는 제목 표시줄에 **(응답 없음)**을 띄웁니다.

```csharp
// 잘못된 예: UI 스레드를 5초 동안 완전히 멈추게 합니다.
private void OnBadButtonClick(object? sender, EventArgs e)
{
    Thread.Sleep(5000);
    MessageBox.Show("작업 완료");
}
```

### `Application.DoEvents()`를 피해야 하는 이유

과거에는 긴 반복문 중간에 `Application.DoEvents()`를 호출해 UI를 억지로 갱신하는 코드가 자주 쓰였습니다. 하지만 이 방법은 **재진입(Re-entrancy) 버그**를 쉽게 일으킵니다. 사용자가 처리 도중 버튼을 다시 누르거나 폼을 닫아버리면 예측하기 어려운 예외와 데이터 손상이 발생합니다.

.NET 8/9의 현대적인 해법은 `async`/`await`를 사용해 시간이 걸리는 작업을 백그라운드로 넘기고 UI 스레드는 즉시 메시지 루프로 돌려보내는 것입니다.

```csharp
// 올바른 예: UI 스레드는 멈추지 않고 계속 메시지에 응답합니다.
private async void OnGoodButtonClick(object? sender, EventArgs e)
{
    _runButton.Enabled = false;
    _statusLabel.Text = "작업 진행 중...";

    try
    {
        await Task.Delay(5000); // 실제 업무에서는 비동기 I/O 또는 Task.Run 사용
        _statusLabel.Text = "작업 완료!";
    }
    finally
    {
        _runButton.Enabled = true;
    }
}
```

비동기 작업과 스레드 안전성(`Invoke`/`BeginInvoke`, `IProgress<T>`, `CancellationToken`)은 13장에서 집중적으로 다룹니다.

## 3.3 WndProc 오버라이드와 저수준 메시지 엿보기

대부분의 작업은 C# 표준 이벤트로 충분하지만, 가끔 Win32 메시지를 직접 가로채야 할 때가 있습니다. 예를 들어 제목 표시줄이 없는 폼을 마우스로 드래그하게 만들거나, 특정 시스템 명령(최소화·종료·모니터 전원 변경 등)을 감지하고 싶을 때입니다.

이때는 `Form`의 `WndProc(ref Message m)` 메서드를 재정의합니다. 다음은 사용자가 제목 표시줄의 닫기(`X`) 버튼을 눌렀는지, 아니면 클라이언트 영역에서 마우스 왼쪽 버튼을 눌렀는지 저수준으로 확인하는 예제입니다.

```csharp
using System;
using System.Diagnostics;
using System.Windows.Forms;

namespace LifecycleDemo;

public class MessageSpyForm : Form
{
    private const int WM_LBUTTONDOWN = 0x0201;
    private const int WM_SYSCOMMAND = 0x0112;
    private const int SC_CLOSE = 0xF060;

    protected override void WndProc(ref Message m)
    {
        switch (m.Msg)
        {
            case WM_LBUTTONDOWN:
                int x = (short)(m.LParam.ToInt64() & 0xFFFF);
                int y = (short)((m.LParam.ToInt64() >> 16) & 0xFFFF);
                Debug.WriteLine($"[WndProc] WM_LBUTTONDOWN at ({x}, {y})");
                break;

            case WM_SYSCOMMAND when ((int)m.WParam & 0xFFF0) == SC_CLOSE:
                Debug.WriteLine("[WndProc] 사용자가 시스템 닫기 명령을 보냈습니다.");
                break;
        }

        // 반드시 base.WndProc(ref m)를 호출해야 기본 폼 동작과 이벤트가 유지됩니다.
        base.WndProc(ref m);
    }
}
```

> **참고**: `WndProc`를 오버라이드할 때 **`base.WndProc(ref m)` 호출을 빠뜨리면** 창이 아예 그려지지 않거나 닫히지 않는 등 모든 기본 동작이 마비됩니다. 메시지를 완전히 소비하고 차단할 의도가 아니라면 항상 `base.WndProc(ref m)`를 호출하세요.

## 3.4 Form의 전체 생명주기 이벤트 순서

`Form`은 생성되어 화면에 나타난 뒤 닫히기까지 정해진 순서로 이벤트를 발생시킵니다. 각 이벤트가 언제 발생하며 어떤 코드를 넣어야 하는지 표로 정리했습니다.

| 순서 | 이벤트 / 단계 | 발생 시점 | 권장 작업 |
|---|---|---|---|
| 1 | **생성자 (`Constructor`)** | `new MainForm()` 호출 시 | `InitializeComponent()` 호출, 필드 초기화, 이벤트 연결 |
| 2 | **`HandleCreated`** | OS의 Win32 핸들(`HWND`)이 생성될 때 | 핸들이 필요한 Win32 API 연동 |
| 3 | **`Load`** | 폼이 **처음 화면에 표시되기 직전** | 초기 데이터 로드, DB/설정 읽기, 컨트롤 초기값 세팅 |
| 4 | **`Activated`** | 폼이 포커스(활성 상태)를 얻을 때 | 다른 창에서 돌아왔을 때 상태 갱신 |
| 5 | **`Shown`** | 폼이 **최초로 화면에 완전히 표시된 직후** | 무거운 비동기 초기 로드 시작, 초기 안내 대화상자 표시 |
| 6 | **`Deactivate`** | 다른 폼이나 앱으로 포커스가 넘어갈 때 | 편집 중인 임시 상태 저장 등 |
| 7 | **`FormClosing`** | 폼이 **닫히기 직전** (취소 가능) | 미저장 데이터 확인, `e.Cancel = true`로 종료 방지 |
| 8 | **`FormClosed`** | 폼이 **완전히 닫힌 직후** (취소 불가) | 마지막 설정 저장, 타이머 중지, 리소스 정리 |
| 9 | **`Dispose`** | 메모리와 비관리 리소스(`HWND`, GDI) 해제 | 관리/비관리 리소스 최종 해제 (`using` 또는 자동 호출) |

### `Load`와 `Shown`의 실무적 차이

입문자가 자주 혼동하는 부분이 `Load`와 `Shown`입니다.

- **`Load`**는 폼이 눈에 보이기 **직전**에 실행됩니다. 여기서 시간이 오래 걸리는 작업을 하면 사용자가 앱을 실행해도 창이 늦게 나타납니다.
- **`Shown`**은 폼이 화면에 그려진 **직후**에 단 한 번만 실행됩니다. 따라서 "먼저 화면을 즉시 보여주고, 그 위에 로딩 표시와 함께 데이터를 불러오겠다"면 `async void OnFormShown`을 사용하는 것이 훨씬 좋은 사용자 경험(UX)을 제공합니다.

```csharp
// 생성자에서 Shown 이벤트 구독
Shown += async (sender, e) =>
{
    _statusLabel.Text = "데이터를 불러오는 중...";
    var data = await LoadInitialDataAsync();
    _listBox.Items.AddRange(data);
    _statusLabel.Text = "준비 완료";
};
```

## 3.5 실전 예제: 생명주기 이벤트 로거 만들기

직접 눈으로 생명주기 순서를 확인해 보는 것이 가장 확실합니다. 폼이 열리고, 포커스를 잃고 다시 얻고, 닫힐 때마다 발생 순서를 기록하는 예제입니다.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.Windows.Forms;

namespace LifecycleDemo;

public sealed class LifecycleLoggerForm : Form
{
    private readonly ListBox _logListBox;
    private int _step;

    public LifecycleLoggerForm()
    {
        Text = "Form 생명주기 로거";
        ClientSize = new Size(480, 320);
        StartPosition = FormStartPosition.CenterScreen;

        _logListBox = new ListBox
        {
            Dock = DockStyle.Fill,
            Font = new Font("Consolas", 9.5f)
        };
        Controls.Add(_logListBox);

        Log("생성자(Constructor) 완료");

        HandleCreated += (_, _) => Log($"HandleCreated (HWND: 0x{Handle:X})");
        Load += (_, _) => Log("Load");
        Activated += (_, _) => Log("Activated");
        Shown += (_, _) => Log("Shown (최초 표시 완료)");
        Deactivate += (_, _) => Log("Deactivate");
        FormClosing += OnFormClosing;
        FormClosed += (_, e) => Log($"FormClosed (Reason: {e.CloseReason})");
    }

    private void OnFormClosing(object? sender, FormClosingEventArgs e)
    {
        Log($"FormClosing (Reason: {e.CloseReason})");
    }

    private void Log(string message)
    {
        _step++;
        string line = $"{_step:00}. [{DateTime.Now:HH:mm:ss.fff}] {message}";
        Debug.WriteLine(line);

        if (!_logListBox.IsDisposed && _logListBox.IsHandleCreated)
        {
            _logListBox.Items.Add(line);
            _logListBox.TopIndex = _logListBox.Items.Count - 1;
        }
        else if (!_logListBox.IsDisposed)
        {
            // 생성자나 HandleCreated 이전에는 Items 컬렉션에만 적재됩니다.
            _logListBox.Items.Add(line);
        }
    }
}
```

이 폼을 실행해 보면 `생성자 → HandleCreated → Load → Activated → Shown` 순서로 로그가 찍히며, 다른 프로그램을 클릭했다가 돌아오면 `Deactivate → Activated`가 추가됩니다. 닫기 버튼을 누르면 `FormClosing`과 `FormClosed`가 출력 창(Debug Output)에 순서대로 기록됩니다.

## 3.6 FormClosing으로 안전하게 종료 제어하기

문서 편집기나 업무 폼에서는 저장하지 않은 내용이 있을 때 실수로 창을 닫지 못하도록 확인 창을 띄워야 합니다. 이때 `FormClosing` 이벤트의 `FormClosingEventArgs`가 제공하는 두 가지 핵심 속성을 사용합니다.

- `e.Cancel`: `true`로 설정하면 창 닫기가 취소됩니다.
- `e.CloseReason`: 창이 닫히는 원인(`UserClosing`, `WindowsShutDown`, `ApplicationExitCall`, `TaskManagerClosing` 등)을 알려줍니다.

```csharp
private bool _isDirty = true; // 예제용: 저장되지 않은 변경사항이 있다고 가정

private void OnFormClosing(object? sender, FormClosingEventArgs e)
{
    // Windows 종료나 작업 관리자 강제 종료 시에는 확인 창으로 종료를 막지 않는 것이 관례입니다.
    if (e.CloseReason == CloseReason.WindowsShutDown ||
        e.CloseReason == CloseReason.TaskManagerClosing)
    {
        return;
    }

    if (!_isDirty)
    {
        return;
    }

    var result = MessageBox.Show(
        "저장하지 않은 변경사항이 있습니다. 정말 종료하시겠습니까?",
        "종료 확인",
        MessageBoxButtons.YesNo,
        MessageBoxIcon.Warning,
        MessageBoxDefaultButton.Button2);

    if (result == DialogResult.No)
    {
        e.Cancel = true;
    }
}
```

### `Close()` vs `Application.Exit()` vs `Environment.Exit()`

- `this.Close()`: 현재 폼만 닫습니다. `Application.Run()`에 전달한 메인 폼을 닫으면 앱 전체가 정상 종료됩니다.
- `Application.Exit()`: 열려 있는 모든 폼에 `FormClosing`/`FormClosed`를 차례로 요청하고 메시지 루프를 종료합니다. (어떤 폼이 `e.Cancel = true`로 막으면 종료가 취소됩니다.)
- `Environment.Exit(code)`: 메시지 루프와 정리 이벤트를 모두 건너뛰고 프로세스를 즉시 강제 종료합니다. 치명적인 오류 상황을 제외하면 일반 UI 코드에서는 사용하지 않아야 합니다.

## 3.7 모달(ShowDialog)과 모달리스(Show) 대화상자

메인 폼 외에 보조 창(설정 창, 검색 창, 상세 정보 창)을 띄우는 방법은 두 가지입니다.

| 구분 | 모달 (`ShowDialog()`) | 모달리스 (`Show()`) |
|---|---|---|
| 부모 창 조작 | 닫힐 때까지 **부모 창 클릭 불가** | 부모 창과 **동시에 조작 가능** |
| 코드 실행 흐름 | 창이 닫힐 때까지 **호출 위치에서 대기** | 창을 띄운 직후 **다음 코드 계속 실행** |
| 반환값 | `DialogResult` (`OK`, `Cancel`, `Yes`, `No` 등) | 없음 (`void`) |
| 자동 `Dispose` 여부 | **자동으로 호출되지 않음 (`using` 필수!)** | 사용자가 닫을 때 자동 호출됨 |
| 적합한 용도 | 로그인, 확인, 설정 변경, 항목 추가 대화상자 | 실시간 로그 창, 떠 있는 도구 창, 검색/바꾸기 창 |

### 모달 폼의 올바른 사용 패턴 (`using` 필수)

모달 대화상자는 닫혀도 숨겨지기만 하고 리소스가 자동 해제되지 않으므로, 반드시 **`using` 문**으로 감싸야 합니다.

```csharp
private void OnOpenSettingsClick(object? sender, EventArgs e)
{
    using var dialog = new SettingsDialog();
    DialogResult result = dialog.ShowDialog(this);

    if (result == DialogResult.OK)
    {
        // 대화상자 내부의 프로퍼티에서 사용자가 입력한 값을 읽어옵니다.
        ApplyTheme(dialog.SelectedTheme);
    }
}
```

### 모달리스 폼 중복 열림 방지 패턴

모달리스 창은 사용자가 버튼을 여러 번 누르면 똑같은 창이 여러 개 겹쳐 열릴 수 있습니다. 이미 열려 있는지 검사하고 있으면 앞으로 가져오는 패턴을 사용하는 것이 좋습니다.

```csharp
private LogViewerForm? _logViewerForm;

private void OnOpenLogViewerClick(object? sender, EventArgs e)
{
    if (_logViewerForm is { IsDisposed: false })
    {
        // 이미 열려 있으면 포커스를 주고 앞으로 가져옵니다.
        if (_logViewerForm.WindowState == FormWindowState.Minimized)
        {
            _logViewerForm.WindowState = FormWindowState.Normal;
        }
        _logViewerForm.Activate();
        return;
    }

    _logViewerForm = new LogViewerForm();
    _logViewerForm.FormClosed += (_, _) => _logViewerForm = null;
    _logViewerForm.Show(this);
}
```

---

## 요약

- WinForms는 `Application.Run()`이 실행하는 Win32 메시지 루프 위에서 동작하며, OS 메시지가 `WndProc`를 거쳐 C# 이벤트로 변환됩니다.
- UI 스레드에서 긴 작업을 동기적으로 실행하면 메시지 펌프가 멈춰 앱이 `(응답 없음)` 상태가 됩니다. `Application.DoEvents()` 대신 `async`/`await`를 사용하세요.
- `Form`의 주요 생명주기는 `생성자 → HandleCreated → Load → Activated → Shown → FormClosing → FormClosed → Dispose` 순서로 진행됩니다.
- `FormClosing`에서 `e.CloseReason`을 확인하고 `e.Cancel = true`를 설정하면 미저장 데이터 유실을 안전하게 방지할 수 있습니다.
- `ShowDialog()`(모달)는 닫혀도 자동 `Dispose`되지 않으므로 반드시 `using` 블록과 함께 사용하고, `Show()`(모달리스)는 중복 열림을 방지하는 패턴을 적용하세요.

## 연습문제

1. Windows OS에서 발생한 마우스 클릭이 이벤트 핸들러(`Click`)에 도달하기까지의 과정을 메시지 큐와 `WndProc`의 역할을 포함해 설명해 보세요.
2. 긴 작업 도중 `Thread.Sleep()`을 쓰면 생기는 문제와, `Application.DoEvents()`로 이를 회피하려 할 때 발생할 수 있는 위험성(재진입 문제)을 설명해 보세요.
3. 3.5절의 `LifecycleLoggerForm`을 직접 실행하고, 폼이 처음 열릴 때의 순서와 창을 닫을 때의 순서를 정리해 보세요.
4. `FormClosing` 이벤트에서 `CloseReason.WindowsShutDown`일 때 확인 대화상자를 띄우지 않는 이유를 설명해 보세요.
5. 모달 대화상자 `InputDialog`를 만들어 사용자로부터 문자열을 입력받고, `[확인]`(`DialogResult.OK`)을 눌렀을 때만 메인 폼의 `Label`에 결과를 표시하도록 구현해 보세요. (`using` 문을 반드시 사용하세요.)

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 기본 컨트롤과 이벤트 처리 ▶](ch04-기본컨트롤과이벤트처리.md)
