# 13장. 비동기 작업과 UI 스레드 안전성

📖 [◀ 이전: 12장. GDI+ 커스텀 드로잉과 더블 버퍼링](ch12-GDI플러스커스텀드로잉.md) | [목차](00-목차.md) | [다음: 14장. 파일 입출력과 설정 저장 ▶](ch14-파일입출력과설정저장.md)

---

데스크톱 애플리케이션에서 사용자가 가장 먼저 불편을 느끼는 순간은 프로그램이 갑자기 "응답 없음" 상태에 빠질 때입니다. 버튼 클릭 핸들러 안에서 대용량 파일을 읽거나, 웹 API 응답을 기다리거나, 복잡한 계산을 수행하면 UI 스레드가 그 작업에 묶여 메시지 루프를 돌리지 못하게 됩니다. 그동안 화면은 다시 그려지지 않고, 창을 옮길 수도 없으며, 취소 버튼조차 눌리지 않습니다.

이 장에서는 WinForms가 왜 단일 UI 스레드 모델을 사용하는지, 백그라운드 스레드에서 컨트롤을 건드리면 왜 예외가 발생하는지, 그리고 .NET 8/9 환경에서 `Invoke`/`BeginInvoke`, `async`/`await`, `IProgress<T>`, `CancellationToken`을 조합해 반응성과 안전성을 모두 확보하는 방법을 단계별로 살펴봅니다.

---

## 13.1 STA 스레드 모델과 UI가 멈추는 이유

WinForms의 `Program.cs`를 열어 보면 `Main` 메서드 위에 `[STAThread]` 특성이 붙어 있는 것을 볼 수 있습니다.

```csharp
internal static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new MainForm());
    }
}
```

**STA(Single-Threaded Apartment)**는 COM 컴포넌트와 Win32 창(HWND)이 생성된 하나의 스레드에서만 메시지를 주고받도록 보장하는 스레드 모델입니다. 클립보드(`Clipboard`), 파일 대화상자(`OpenFileDialog`), 드래그 앤 드롭처럼 Windows 셸과 연동하는 기능은 대부분 STA 스레드에서만 정상 동작합니다.

3장에서 다룬 것처럼 `Application.Run(new MainForm())`은 이 UI 스레드에서 Win32 메시지 루프를 실행합니다. 마우스 클릭, 키보드 입력, 화면 다시 그리기(`WM_PAINT`)가 모두 큐에 쌓이고 UI 스레드가 하나씩 꺼내어 처리합니다.

### UI 프리징(응답 없음) 재현하기

다음 코드는 버튼 클릭 이벤트에서 동기적으로 5초를 대기합니다.

```csharp
private void btnStart_Click(object? sender, EventArgs e)
{
    lblStatus.Text = "작업 중...";
    Thread.Sleep(5000); // UI 스레드를 5초 동안 점유
    lblStatus.Text = "완료!";
}
```

이 코드를 실행하고 버튼을 누르면 두 가지 현상이 나타납니다.

1. `lblStatus.Text = "작업 중..."`을 대입했음에도 화면에는 바로 바뀌지 않습니다. 텍스트 변경으로 인한 다시 그리기 메시지(`WM_PAINT`)가 큐에 들어갔지만, UI 스레드가 `Thread.Sleep`에 묶여 있어 5초가 지난 뒤에야 메시지를 처리하기 때문입니다.
2. 5초 동안 창 이동, 크기 조절, 닫기 버튼 클릭이 전혀 반응하지 않으며, Windows는 일정 시간이 지나면 창 제목 표시줄에 "(응답 없음)"을 표시합니다.

해결 방향은 명확합니다. **오래 걸리는 작업은 UI 스레드를 막지 않게 실행하고, 컨트롤의 속성을 변경하는 작업만 UI 스레드에서 수행하는 것**입니다.

---

## 13.2 크로스 스레드 예외와 `Invoke` / `BeginInvoke`

"오래 걸리는 작업을 다른 스레드에서 실행하면 되겠네"라고 생각해 바로 `Task.Run` 안에서 `Label.Text`를 수정하면 어떻게 될까요?

```csharp
private void btnStart_Click(object? sender, EventArgs e)
{
    Task.Run(() =>
    {
        Thread.Sleep(2000);
        // 위험: 백그라운드 스레드에서 UI 컨트롤에 직접 접근
        lblStatus.Text = "완료!";
    });
}
```

디버거로 실행하면 곧바로 다음 예외가 발생합니다.

```text
System.InvalidOperationException:
크로스 스레드 작업이 잘못되었습니다. 'lblStatus' 컨트롤이 만들어진 스레드가 아닌 스레드에서 액세스했습니다.
```

WinForms의 모든 컨트롤은 Win32 핸들(HWND)을 감싸는 래퍼 객체이며, 스레드 안전하지 않습니다. 디버그 빌드에서는 `Control.CheckForIllegalCrossThreadCalls` 속성이 기본적으로 `true`이기 때문에 이런 실수를 즉시 예외로 잡아 줍니다.

> **주의**: 인터넷의 오래된 답변처럼 `Control.CheckForIllegalCrossThreadCalls = false;`로 검사를 끄는 것은 절대 해서는 안 되는 방법입니다. 예외만 숨길 뿐, 릴리스 환경에서 간헐적인 화면 깨짐이나 메모리 손상, 앱 비정상 종료를 유발합니다.

### `InvokeRequired`, `Invoke`, `BeginInvoke`

백그라운드 스레드에서 컨트롤을 안전하게 갱신하는 전통적인 방법은 `InvokeRequired` 속성으로 현재 스레드가 UI 스레드인지 확인한 뒤, 아니라면 `Invoke` 또는 `BeginInvoke`로 델리게이트를 UI 스레드에 마샬링(marshaling)하는 것입니다.

```csharp
private void UpdateStatus(string message)
{
    if (IsDisposed || Disposing)
        return;

    if (lblStatus.InvokeRequired)
    {
        // 비동기적으로 UI 스레드 메시지 큐에 작업 전달
        lblStatus.BeginInvoke(() => UpdateStatus(message));
        return;
    }

    lblStatus.Text = message;
}
```

`Invoke`와 `BeginInvoke`의 차이를 정확히 이해해 두는 것이 중요합니다.

| 메서드 | 동작 방식 | 호출 스레드 대기 여부 | 주 용도 |
| :--- | :--- | :--- | :--- |
| `Control.Invoke` | UI 스레드가 델리게이트 실행을 마칠 때까지 대기 | **대기(동기)** | UI에서 값(예: 텍스트박스 입력값)을 즉시 반환받아야 할 때 |
| `Control.BeginInvoke` | 메시지 큐에 작업을 넣고 즉시 반환 | **대기 안 함(비동기)** | 진행 상태 표시, 로그 추가 등 결과를 기다릴 필요가 없을 때 |
| `Control.InvokeAsync` (.NET 9+) | UI 스레드로 마샬링하되 `ValueTask`로 비동기 대기 | **비동기 대기** | .NET 9 이상에서 최신 `async`/`await` 흐름과 결합할 때 |

`Invoke`를 남발하면 백그라운드 스레드가 UI 스레드와 서로 대기하며 **교착 상태(deadlock)**에 빠질 수 있습니다. 예를 들어 폼이 닫히는(`FormClosing`) 순간 UI 스레드가 백그라운드 스레드 종료를 기다리고 있는데, 백그라운드 스레드가 `Invoke`로 UI 스레드에 작업을 요청하면 두 스레드가 영원히 서로를 기다리게 됩니다.

반면 `BeginInvoke`는 큐에 넣은 뒤 바로 반환하므로 백그라운드 스레드가 막히지 않아 진행 상황 갱신에 훨씬 안전합니다. 단, 폼이 닫힌 뒤에 큐에 남아 있던 작업이 실행되지 않도록 `IsDisposed` / `Disposing` 검사를 습관화해야 합니다.

> **참고 (.NET 9)**: .NET 9 WinForms에는 `Control.InvokeAsync(Action)` 및 `InvokeAsync<T>(Func<T>)`가 추가되어 `CancellationToken`과 `ValueTask`를 네이티브로 지원합니다. 대상 프레임워크가 `net8.0-windows`라면 `Invoke`/`BeginInvoke` 또는 아래의 `async`/`await`·`IProgress<T>` 패턴을 사용하면 됩니다.

---

## 13.3 `async` / `await`와 `WindowsFormsSynchronizationContext`

현대 C#에서는 대부분의 비동기 UI 코드에 `Invoke`를 직접 호출하지 않고 `async` / `await`를 사용합니다. 그 비결은 WinForms가 UI 스레드에 자동으로 설치하는 `WindowsFormsSynchronizationContext`에 있습니다.

`async` 메서드에서 `await`를 만나면 컴파일러와 런타임은 현재 스레드의 `SynchronizationContext.Current`를 캡처합니다. 비동기 작업이 완료되면 캡처해 둔 컨텍스트(즉, UI 스레드)로 복귀해 `await` 이후의 코드를 실행합니다.

```csharp
private async void btnDownload_Click(object? sender, EventArgs e)
{
    btnDownload.Enabled = false;
    lblStatus.Text = "요청 전송 중...";

    try
    {
        using HttpClient client = new();
        string html = await client.GetStringAsync("https://example.com");

        // await 이후는 다시 UI 스레드에서 실행되므로 안전하게 컨트롤 갱신 가능
        lblStatus.Text = $"수신 완료 ({html.Length:N0}자)";
        txtOutput.Text = html;
    }
    catch (HttpRequestException ex)
    {
        lblStatus.Text = "요청 실패";
        MessageBox.Show(this, ex.Message, "네트워크 오류",
            MessageBoxButtons.OK, MessageBoxIcon.Error);
    }
    finally
    {
        btnDownload.Enabled = true;
    }
}
```

이 코드에서 `Invoke`가 한 번도 등장하지 않지만 크로스 스레드 예외가 발생하지 않습니다. `HttpClient.GetStringAsync`가 I/O 완료 포트를 기다리는 동안 UI 스레드는 메시지 루프로 돌아가 화면을 자유롭게 갱신하고, 응답이 도착하면 다시 UI 스레드로 돌아와 `lblStatus.Text`와 `txtOutput.Text`를 갱신하기 때문입니다.

> **참고**: `HttpClient`는 실제 앱에서는 매번 `new`로 생성하기보다 `static readonly` 필드나 DI 컨테이너로 수명을 재사용하는 것이 소켓 고갈(`TIME_WAIT`)을 막는 권장 방식입니다.

### I/O 바운드 vs CPU 바운드 작업

`async`/`await`를 쓸 때 가장 흔한 오해 중 하나가 "`await`를 붙이면 알아서 백그라운드 스레드에서 돈다"는 것입니다. 그렇지 않습니다.

- **I/O 바운드 작업** (`HttpClient`, `FileStream.ReadAsync`, DB 비동기 쿼리 등): OS 수준의 비동기 I/O를 사용하므로 별도의 스레드(`Task.Run`)로 감쌀 필요가 없습니다.
- **CPU 바운드 작업** (대용량 이미지 필터링, 압축, 파싱, 복잡한 수학 연산 등): UI 스레드를 직접 점유하므로 `Task.Run`으로 스레드 풀에 넘긴 뒤 `await`로 기다려야 합니다.

```csharp
private async void btnCalculate_Click(object? sender, EventArgs e)
{
    btnCalculate.Enabled = false;
    lblStatus.Text = "계산 중...";

    try
    {
        // CPU 바운드 작업은 Task.Run으로 스레드 풀에서 실행
        long primeCount = await Task.Run(() => CountPrimes(5_000_000));
        lblStatus.Text = $"소수 개수: {primeCount:N0}";
    }
    finally
    {
        btnCalculate.Enabled = true;
    }
}

private static long CountPrimes(int max)
{
    long count = 0;
    for (int n = 2; n <= max; n++)
    {
        bool isPrime = true;
        int limit = (int)Math.Sqrt(n);
        for (int i = 2; i <= limit; i++)
        {
            if (n % i == 0)
            {
                isPrime = false;
                break;
            }
        }
        if (isPrime) count++;
    }
    return count;
}
```

### `ConfigureAwait(false)` 주의사항

라이브러리 코드에서는 데드락 방지와 성능 향상을 위해 `await someTask.ConfigureAwait(false)`를 자주 사용합니다. 그러나 **UI 컨트롤을 건드리는 메서드 안에서는 `ConfigureAwait(false)`를 사용하면 안 됩니다.**

```csharp
private async void btnBad_Click(object? sender, EventArgs e)
{
    string data = await LoadDataAsync().ConfigureAwait(false);
    // 위험: ConfigureAwait(false) 이후는 스레드 풀 스레드에서 실행됨!
    txtOutput.Text = data; // 크로스 스레드 예외 발생
}
```

올바른 분리 원칙은 다음과 같습니다.
- **서비스/데이터 계층 메서드**: UI를 전혀 모르므로 `ConfigureAwait(false)`를 사용해도 안전합니다.
- **폼/컨트롤 이벤트 핸들러**: UI 스레드로 돌아와야 하므로 기본값(`ConfigureAwait(true)`)을 그대로 둡니다.

### `async void`는 이벤트 핸들러에만

`async void` 메서드는 호출자가 `await`할 수 없고, 예외가 발생하면 `try-catch`로 잡지 못하고 곧바로 `SynchronizationContext`(즉, UI 스레드의 전역 예외 처리기)로 전파되어 프로세스가 종료될 수 있습니다.

- **허용**: `btnSave_Click(object? sender, EventArgs e)` 같은 이벤트 핸들러 (단, 내부를 `try-catch`로 감쌉니다).
- **금지**: 일반 헬퍼 메서드, 서비스 메서드. 이들은 반드시 `async Task` 또는 `async Task<T>`를 반환해야 합니다.

### UI 스레드 데드락 방지

UI 스레드에서 비동기 메서드를 `.Result`나 `.Wait()`, `.GetAwaiter().GetResult()`로 동기 차단하면 전형적인 교착 상태가 발생합니다.

```csharp
// 절대 금지: UI 스레드 데드락 예제
private void btnDeadlock_Click(object? sender, EventArgs e)
{
    string text = FetchTextAsync().Result; // UI 스레드가 여기서 멈춤
    lblStatus.Text = text;
}

private async Task<string> FetchTextAsync()
{
    await Task.Delay(1000); // 완료 후 UI 스레드로 복귀하려 하지만 이미 막혀 있음!
    return "완료";
}
```

`FetchTextAsync` 내부의 `await Task.Delay(1000)`은 작업이 끝난 뒤 UI 스레드로 돌아와야 하는데, 정작 UI 스레드는 `.Result`에서 `FetchTextAsync`가 끝나기를 기다리고 있습니다. 해법은 **위에서 아래까지 모두 비동기(`async`/`await`)로 통일**하는 것입니다.

---

## 13.4 `IProgress<T>`로 안전하게 진행률 보고하기

장시간 작업의 진행률을 `ProgressBar`와 상태 `Label`에 표시할 때, 작업 메서드 안에 `Control` 참조나 `BeginInvoke`를 직접 넣으면 UI와 비즈니스 로직이 강하게 결합됩니다.

.NET은 이를 깔끔하게 분리하는 `IProgress<T>` 인터페이스와 `Progress<T>` 클래스를 제공합니다. `Progress<T>`는 **생성되는 시점의 `SynchronizationContext`를 캡처**합니다. 따라서 UI 스레드에서 `new Progress<T>(...)`를 생성해 백그라운드 작업에 넘겨주면, 백그라운드에서 `progress.Report(value)`를 호출할 때마다 등록된 콜백이 자동으로 UI 스레드에서 실행됩니다.

```csharp
// 진행 상태를 담을 불변 레코드
public sealed record BatchProgress(int Current, int Total, string Message)
{
    public int Percentage => Total == 0 ? 0 : (int)((double)Current / Total * 100);
}
```

서비스 계층(또는 헬퍼 메서드)은 WinForms에 의존하지 않고 `IProgress<BatchProgress>?`만 매개변수로 받습니다.

```csharp
public async Task ProcessFilesAsync(
    IReadOnlyList<string> filePaths,
    IProgress<BatchProgress>? progress,
    CancellationToken cancellationToken)
{
    int total = filePaths.Count;

    for (int i = 0; i < total; i++)
    {
        cancellationToken.ThrowIfCancellationRequested();

        string fileName = Path.GetFileName(filePaths[i]);
        progress?.Report(new BatchProgress(i, total, $"처리 중: {fileName}"));

        // 실제 파일 I/O 또는 변환 작업 시뮬레이션
        await Task.Delay(250, cancellationToken).ConfigureAwait(false);

        progress?.Report(new BatchProgress(i + 1, total, $"완료: {fileName}"));
    }
}
```

UI 폼에서는 `Progress<BatchProgress>` 인스턴스를 UI 스레드에서 생성해 전달합니다.

```csharp
Progress<BatchProgress> progress = new(info =>
{
    // 이 콜백은 항상 UI 스레드에서 실행됨
    progressBar.Value = Math.Clamp(info.Percentage, 0, 100);
    lblStatus.Text = $"[{info.Current}/{info.Total}] {info.Message}";
});

await ProcessFilesAsync(files, progress, _cts.Token);
```

> **팁**: `Progress<T>.Report()`는 내부적으로 `SynchronizationContext.Post`를 사용합니다. 수만 번의 루프에서 매 반복마다 `Report`를 호출하면 UI 메시지 큐가 포화되어 오히려 화면이 느려질 수 있습니다. 진행률이 1% 이상 바뀔 때나 50~100ms 간격으로 보고를 **쓰로틀링(throttling)** 하는 것이 실무에서 중요합니다.

---

## 13.5 `CancellationToken`으로 작업 취소와 안전한 종료 처리

사용자가 "취소" 버튼을 누르거나 작업 도중 창을 닫으려 할 때 백그라운드 작업을 안전하게 중단하려면 `CancellationTokenSource`와 `CancellationToken`을 사용합니다.

핵심 규칙은 세 가지입니다.

1. 폼 필드로 `private CancellationTokenSource? _cts;`를 유지합니다.
2. 취소 버튼 클릭 시 `_cts?.Cancel()`을 호출하고, 취소 버튼은 중복 클릭을 막기 위해 즉시 비활성화합니다.
3. 작업이 끝나면(`finally` 블록) `_cts.Dispose()`하고 `_cts = null`로 정리합니다.
4. `OperationCanceledException`은 오류가 아니므로 별도의 `catch` 블록으로 구분해 "취소됨" 상태로 표시합니다.

### 작업 도중 폼 닫기(`FormClosing`) 처리

작업이 실행 중일 때 사용자가 우측 상단 X 버튼을 누르면, 백그라운드 작업이 뒤늦게 UI 컨트롤을 건드리며 예외가 날 수 있습니다. `FormClosing`에서 실행 중인 작업을 취소하고 안내하거나, 안전하게 종료할 수 있도록 제어합니다.

```csharp
private bool _isWorking;

private void MainForm_FormClosing(object? sender, FormClosingEventArgs e)
{
    if (!_isWorking)
        return;

    DialogResult answer = MessageBox.Show(
        this,
        "작업이 진행 중입니다. 작업을 취소하고 창을 닫으시겠습니까?",
        "종료 확인",
        MessageBoxButtons.YesNo,
        MessageBoxIcon.Warning);

    if (answer == DialogResult.No)
    {
        e.Cancel = true;
        return;
    }

    _cts?.Cancel();
}
```

> **주의**: `FormClosing` 안에서 `await`를 호출한 뒤 폼을 닫으려 하면 이미 닫힘 절차가 진행 중이어서 의도치 않은 동작이 생길 수 있습니다. 실행 중인 작업의 완료를 기다린 후 확실히 닫고 싶다면 `e.Cancel = true;`로 닫기를 보류하고, 취소 요청을 보낸 뒤 작업 `finally` 블록에서 `Close()`를 다시 호출하는 패턴이 안전합니다.

---

## 13.6 실전 예제: 취소·진행률 지원 비동기 배치 처리기

지금까지 배운 개념을 모두 통합해, 여러 항목을 비동기로 처리하면서 진행률 표시·로그 출력·중간 취소·창 닫기 보호를 모두 갖춘 WinForms 폼을 작성해 보겠습니다.

```csharp
namespace AsyncBatchDemo;

public sealed record BatchProgress(int Current, int Total, string Message)
{
    public int Percentage => Total == 0 ? 0 : (int)((double)Current / Total * 100);
}

public class MainForm : Form
{
    private readonly Button _btnStart;
    private readonly Button _btnCancel;
    private readonly ProgressBar _progressBar;
    private readonly Label _lblStatus;
    private readonly ListBox _lstLog;

    private CancellationTokenSource? _cts;
    private bool _isWorking;
    private bool _closeAfterCancel;

    public MainForm()
    {
        Text = "비동기 배치 처리 예제";
        Size = new Size(560, 420);
        StartPosition = FormStartPosition.CenterScreen;

        _btnStart = new Button { Text = "작업 시작", Location = new Point(16, 16), Size = new Size(100, 32) };
        _btnCancel = new Button { Text = "취소", Location = new Point(124, 16), Size = new Size(80, 32), Enabled = false };
        _lblStatus = new Label { Text = "대기 중", Location = new Point(16, 60), AutoSize = true };
        _progressBar = new ProgressBar { Location = new Point(16, 86), Size = new Size(512, 24), Minimum = 0, Maximum = 100 };
        _lstLog = new ListBox
        {
            Location = new Point(16, 122),
            Size = new Size(512, 240),
            Anchor = AnchorStyles.Top | AnchorStyles.Bottom | AnchorStyles.Left | AnchorStyles.Right
        };

        _btnStart.Click += btnStart_Click;
        _btnCancel.Click += btnCancel_Click;
        FormClosing += MainForm_FormClosing;

        Controls.AddRange([_btnStart, _btnCancel, _lblStatus, _progressBar, _lstLog]);
    }

    private async void btnStart_Click(object? sender, EventArgs e)
    {
        if (_isWorking)
            return;

        _isWorking = true;
        _closeAfterCancel = false;
        _btnStart.Enabled = false;
        _btnCancel.Enabled = true;
        _progressBar.Value = 0;
        _lstLog.Items.Clear();

        _cts = new CancellationTokenSource();

        // UI 스레드에서 Progress<T> 생성 -> Report 호출이 UI 스레드로 자동 마샬링
        Progress<BatchProgress> progress = new(info =>
        {
            if (IsDisposed || Disposing)
                return;

            _progressBar.Value = Math.Clamp(info.Percentage, 0, 100);
            _lblStatus.Text = $"[{info.Current}/{info.Total}] {info.Message}";
            _lstLog.Items.Add($"{DateTime.Now:HH:mm:ss} - {info.Message}");
            _lstLog.TopIndex = Math.Max(0, _lstLog.Items.Count - 1);
        });

        try
        {
            List<string> items = Enumerable.Range(1, 20)
                .Select(i => $"data_part_{i:D2}.csv")
                .ToList();

            await RunBatchAsync(items, progress, _cts.Token);

            _lblStatus.Text = "모든 작업이 성공적으로 완료되었습니다.";
        }
        catch (OperationCanceledException)
        {
            _lblStatus.Text = "사용자에 의해 작업이 취소되었습니다.";
            _lstLog.Items.Add($"{DateTime.Now:HH:mm:ss} - [취소됨]");
        }
        catch (Exception ex)
        {
            _lblStatus.Text = "오류로 인해 작업이 중단되었습니다.";
            MessageBox.Show(this, ex.Message, "오류", MessageBoxButtons.OK, MessageBoxIcon.Error);
        }
        finally
        {
            _cts.Dispose();
            _cts = null;
            _isWorking = false;
            _btnStart.Enabled = true;
            _btnCancel.Enabled = false;

            if (_closeAfterCancel && !IsDisposed)
            {
                Close();
            }
        }
    }

    private void btnCancel_Click(object? sender, EventArgs e)
    {
        if (_cts is null || _cts.IsCancellationRequested)
            return;

        _btnCancel.Enabled = false;
        _lblStatus.Text = "취소 요청 중...";
        _cts.Cancel();
    }

    private void MainForm_FormClosing(object? sender, FormClosingEventArgs e)
    {
        if (!_isWorking)
            return;

        e.Cancel = true; // 작업이 안전하게 끝난 뒤 닫기 위해 일단 보류
        _closeAfterCancel = true;
        _btnCancel.Enabled = false;
        _lblStatus.Text = "종료하기 위해 작업 취소 중...";
        _cts?.Cancel();
    }

    private static async Task RunBatchAsync(
        IReadOnlyList<string> items,
        IProgress<BatchProgress> progress,
        CancellationToken cancellationToken)
    {
        for (int i = 0; i < items.Count; i++)
        {
            cancellationToken.ThrowIfCancellationRequested();

            string name = items[i];
            progress.Report(new BatchProgress(i, items.Count, $"{name} 처리 시작"));

            // I/O 대기 시뮬레이션 (UI 스레드를 차단하지 않음)
            await Task.Delay(300, cancellationToken).ConfigureAwait(false);

            progress.Report(new BatchProgress(i + 1, items.Count, $"{name} 처리 완료"));
        }
    }
}
```

이 예제에서 눈여겨볼 설계 포인트는 다음과 같습니다.

- **`RunBatchAsync`의 순수성**: 폼 컨트롤을 전혀 참조하지 않으며 `IProgress<T>`와 `CancellationToken`만 받으므로 향후 16장에서 다룰 MVP 패턴과 단위 테스트로 그대로 옮길 수 있습니다.
- **버튼 상태 전환**: 시작 즉시 `_btnStart`를 비활성화해 중복 실행을 방지하고, 취소 버튼을 누르면 `_btnCancel`도 비활성화해 중복 취소 요청을 막습니다.
- **안전한 종료(`_closeAfterCancel`)**: 작업 중 닫기 버튼을 눌러도 `finally` 블록에서 `_cts.Dispose()`가 끝난 뒤에 `Close()`가 호출되어 자원 누수나 크로스 스레드 예외가 발생하지 않습니다.

### 자주 하는 실수 점검표

| 증상 | 흔한 원인 | 해결 방법 |
| :--- | :--- | :--- |
| 화면이 몇 초간 하얗게 멈춤 | UI 스레드에서 `Thread.Sleep`, 동기 I/O, `.Result`/`.Wait()` 호출 | `async`/`await` 또는 `Task.Run`으로 비동기 전환 |
| 크로스 스레드 `InvalidOperationException` | `Task.Run` 내부 또는 `ConfigureAwait(false)` 이후 컨트롤 접근 | `IProgress<T>` 또는 `BeginInvoke`로 UI 스레드 마샬링 |
| 비동기 예외가 잡히지 않고 앱 종료 | `async void` 헬퍼 메서드 사용 또는 `try-catch` 누락 | `async Task` 반환, 이벤트 핸들러에 `try-catch` 적용 |
| 진행률 표시 시 UI가 버벅거림 | 너무 잦은 `progress.Report()` 호출 | 퍼센트 변화 또는 시간 간격(예: 50ms) 기준 쓰로틀링 |
| 폼 닫은 뒤 `ObjectDisposedException` | 취소되지 않은 백그라운드 작업이 늦게 UI 갱신 | `CancellationToken` 취소 + `IsDisposed`/`Disposing` 확인 |

---

## 요약

- WinForms는 **STA 단일 스레드 모델**과 Win32 메시지 루프로 동작하며, UI 스레드가 차단되면 화면이 "응답 없음" 상태가 됩니다.
- UI 컨트롤은 생성된 스레드에서만 접근해야 하며, `Control.CheckForIllegalCrossThreadCalls = false`로 검사를 꺼서는 안 됩니다.
- `InvokeRequired`와 `BeginInvoke`(또는 .NET 9의 `InvokeAsync`)로 백그라운드 스레드의 UI 갱신 작업을 안전하게 마샬링할 수 있습니다.
- `async`/`await`는 `WindowsFormsSynchronizationContext` 덕분에 `await` 이후 코드를 UI 스레드로 자동 복귀시킵니다. 단, UI를 갱신하는 메서드에서는 `ConfigureAwait(false)`와 `.Result`/`.Wait()`를 피해야 합니다.
- `IProgress<T>`는 UI 계층과 작업 로직의 결합을 낮추면서 진행률을 안전하게 보고할 수 있게 하며, `CancellationToken`은 작업 취소와 안전한 폼 종료를 구현하는 표준 도구입니다.

---

## 연습문제

1. 버튼 클릭 시 `Task.Delay(3000)` 대신 `Thread.Sleep(3000)`을 사용했을 때와 `await Task.Delay(3000)`을 사용했을 때, 창의 이동·리사이즈 및 상태 레이블 갱신이 각각 어떻게 다르게 동작하는지 직접 확인하고 원인을 설명해 보세요.
2. `async void btnTest_Click` 안에서 `await LoadDataAsync().ConfigureAwait(false);` 다음 줄에 `lblStatus.Text = "완료";`를 작성했을 때 어떤 예외가 발생하는지 확인하고, 올바르게 수정해 보세요.
3. 13.6절의 `MainForm`에 "일시 정지 / 재개" 버튼을 추가해 보세요. (힌트: `ManualResetEventSlim` 또는 `SemaphoreSlim` 대신 비동기 친화적인 `TaskCompletionSource` 패턴을 고민해 보세요.)
4. 지정한 폴더의 모든 텍스트 파일(`.txt`)에서 특정 키워드가 포함된 줄 수를 비동기로 집계하는 폼을 작성하세요. `IProgress<T>`로 현재 처리 중인 파일명과 누적 검색 줄 수를 표시하고, `CancellationToken`으로 언제든 중단할 수 있게 구현하세요.
5. `btnDownload_Click`에서 `HttpClient`로 5개의 URL을 동시에 다운로드(`Task.WhenAll`)하면서 각 작업이 끝날 때마다 `ListBox`에 URL과 응답 바이트 수를 추가하세요. 동시 실행 시 발생할 수 있는 UI 스레드 안전성 문제를 고려해 작성하세요.

---

📖 [◀ 이전: 12장. GDI+ 커스텀 드로잉과 더블 버퍼링](ch12-GDI플러스커스텀드로잉.md) | [목차](00-목차.md) | [다음: 14장. 파일 입출력과 설정 저장 ▶](ch14-파일입출력과설정저장.md)
