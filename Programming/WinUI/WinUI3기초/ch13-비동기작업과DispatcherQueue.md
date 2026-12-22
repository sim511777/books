# 13장. 비동기 작업과 DispatcherQueue

📖 [◀ 이전: 12장. 의존성 주입과 내비게이션 서비스](ch12-의존성주입과내비게이션서비스.md) | [목차](00-목차.md) | [다음: 14장. 파일 피커, 설정 저장과 SQLite ▶](ch14-파일피커설정저장및SQLite.md)

---

데스크톱 애플리케이션에서 UI 스레드가 단 몇 초만 멈춰도 사용자는 프로그램이 고장 났다고 느낍니다. 창을 옮기거나 버튼을 누를 때 Windows가 "응답 없음" 표시를 띄우는 순간, 아무리 뛰어난 기능을 갖춘 앱이라도 신뢰를 잃게 됩니다. 파일 입출력, 네트워크 요청, 데이터베이스 조회, 대용량 이미지 처리처럼 시간이 걸리는 작업은 반드시 UI 스레드 밖에서 비동기로 실행해야 합니다.

WinUI 3에서는 .NET의 `async`/`await` 패턴과 더불어 UI 스레드로 안전하게 복귀하기 위한 **`Microsoft.UI.Dispatching.DispatcherQueue`** API를 제공합니다. 이 장에서는 WinUI 3의 스레딩 모델과 `DispatcherQueue`의 동작 원리, 진행률 보고(`IProgress<T>`), 작업 취소(`CancellationToken`), 그리고 `CommunityToolkit.Mvvm`의 비동기 커맨드를 실전 예제와 함께 체계적으로 익힙니다.

## 13.1 UI 스레드와 WinUI 3 스레딩 모델

WinUI 3 애플리케이션이 시작되면 창(Window)과 모든 XAML 컨트롤은 **단일 UI 스레드(Single-Threaded Apartment, STA)**에서 생성되고 관리됩니다. 버튼의 `Content`, 텍스트 블록의 `Text`, `ObservableCollection<T>`에 바인딩된 리스트 항목 등 UI에 연결된 속성은 반드시 해당 컨트롤을 소유한 UI 스레드에서만 읽거나 수정할 수 있습니다.

다른 백그라운드 스레드(예: `Task.Run` 내부)에서 UI 컨트롤의 속성을 직접 변경하면 다음과 같은 예외가 발생합니다.

```text
System.Runtime.InteropServices.COMException (0x8001010E):
응용 프로그램이 다른 스레드에 대해 마샬링된 인터페이스를 호출했습니다.
(RPC_E_WRONG_THREAD)
```

이 제약이 존재하는 이유는 UI 프레임워크가 내부 레이아웃 트리와 렌더링 상태를 잠금(lock) 없이 빠르게 갱신하도록 설계되었기 때문입니다. 모든 스레드가 자유롭게 UI 객체에 접근하면 경쟁 상태(race condition)와 교착 상태(deadlock)가 빈번하게 발생합니다. 따라서 **무거운 연산은 백그라운드 스레드에서 처리하고, 결과 반영만 UI 스레드로 넘기는 구조**를 유지하는 것이 핵심 원칙입니다.

### WPF / UWP / WinUI 3의 디스패처 비교

기존 WPF나 UWP에서 넘어온 개발자라면 디스패처 네임스페이스가 달라진 점을 가장 먼저 확인해야 합니다.

| 프레임워크 | 디스패처 클래스 | UI 스레드 실행 메서드 | 현재 창에서 얻기 |
| --- | --- | --- | --- |
| WPF | `System.Windows.Threading.Dispatcher` | `Invoke` / `InvokeAsync` | `Application.Current.Dispatcher` |
| UWP | `Windows.UI.Core.CoreDispatcher` | `RunAsync` | `CoreWindow.GetForCurrentThread().Dispatcher` |
| **WinUI 3** | **`Microsoft.UI.Dispatching.DispatcherQueue`** | **`TryEnqueue` / `TryEnqueueWithPriority`** | **`window.DispatcherQueue` 또는 `DispatcherQueue.GetForCurrentThread()`** |

> **참고**: WinUI 3 프로젝트에서 `Windows.System.DispatcherQueue`가 아니라 **`Microsoft.UI.Dispatching.DispatcherQueue`**를 사용해야 합니다. 두 타입은 이름이 같지만 서로 다른 네임스페이스에 속해 있어 혼동하면 컴파일 오류가 발생하거나 예상대로 동작하지 않습니다.

## 13.2 `async` / `await`와 동기화 컨텍스트

C#의 `async`/`await`는 비동기 코드를 동기 코드처럼 읽기 쉽게 작성하게 해 줍니다. UI 스레드에서 `async` 메서드를 호출하고 `await`를 만나면, 현재 메서드 실행을 잠시 중단하고 제어권을 **UI 스레드로 돌려줍니다**. 덕분에 대기하는 동안에도 창 이동, 스크롤, 버튼 클릭이 정상적으로 동작합니다.

```csharp
private async void LoadDataButton_Click(object sender, RoutedEventArgs e)
{
    StatusTextBlock.Text = "데이터를 불러오는 중...";
    LoadDataButton.IsEnabled = false;

    try
    {
        // UI 스레드에서 호출되었으므로 await 이후 자동으로 UI 스레드로 복귀합니다.
        string result = await _dataService.FetchSummaryAsync();
        StatusTextBlock.Text = result;
    }
    catch (Exception ex)
    {
        StatusTextBlock.Text = $"오류 발생: {ex.Message}";
    }
    finally
    {
        LoadDataButton.IsEnabled = true;
    }
}
```

### `ConfigureAwait(false)` 사용 시 주의점

서비스 계층이나 라이브러리 코드에서는 불필요한 UI 스레드 복귀 비용을 줄이기 위해 `ConfigureAwait(false)`를 자주 사용합니다. 그러나 **`ConfigureAwait(false)` 이후에는 더 이상 UI 스레드에 있다는 보장이 없습니다.**

```csharp
// 올바른 예: 서비스 계층 내부의 순수 I/O 작업에만 ConfigureAwait(false) 적용
public async Task<string> FetchSummaryAsync(CancellationToken cancellationToken = default)
{
    using HttpResponseMessage response = await _httpClient
        .GetAsync("https://example.com/api/summary", cancellationToken)
        .ConfigureAwait(false);

    response.EnsureSuccessStatusCode();
    return await response.Content
        .ReadAsStringAsync(cancellationToken)
        .ConfigureAwait(false);
}
```

반면 ViewModel이나 페이지 코드 비하인드처럼 `await` 직후에 UI 속성(`StatusTextBlock.Text` 등)이나 `ObservableCollection<T>`을 갱신해야 하는 곳에서는 `ConfigureAwait(false)`를 붙이지 마세요. 붙이게 되면 `RPC_E_WRONG_THREAD` 예외로 이어집니다.

### `async void`는 이벤트 핸들러에만 사용합니다

`async void` 메서드는 호출자가 완료 시점을 기다릴 수 없으며, 내부에서 발생한 예외를 `try`/`catch`로 잡지 못하면 앱 프로세스가 그대로 종료될 수 있습니다. 다음 원칙을 반드시 지키세요.

- `Button_Click`, `Page_Loaded` 같은 XAML 이벤트 핸들러에만 예외적으로 `async void`를 허용합니다.
- 일반 비즈니스 메서드와 서비스 메서드는 항상 `Task` 또는 `Task<T>`를 반환합니다.
- `async void` 내부에는 항상 `try`/`catch` 블록을 두어 예외가 처리되지 않은 채 빠져나가지 않도록 합니다.

## 13.3 `DispatcherQueue` 마스터하기

`await`만으로는 해결되지 않는 상황도 많습니다. 예를 들어 타이머 콜백, `FileSystemWatcher` 이벤트, 백그라운드 `Task.Run` 내부의 중간 상태 보고, 또는 다른 스레드에서 발생한 `WeakReferenceMessenger` 메시지 수신처럼 **UI 스레드가 아닌 곳에서 UI를 갱신해야 할 때** `DispatcherQueue`가 필수입니다.

### `DispatcherQueue` 인스턴스 얻기

WinUI 3에서는 주로 다음 세 가지 방법으로 `DispatcherQueue`를 가져옵니다.

1. **코드 비하인드(Page / UserControl / Window)**: `this.DispatcherQueue` 속성을 사용합니다.
2. **DI 서비스 / ViewModel**: 생성자나 초기화 시점에 `App.MainWindow.DispatcherQueue`를 주입받거나, UI 스레드에서 `DispatcherQueue.GetForCurrentThread()`를 호출해 필드에 저장해 둡니다.
3. **정적 호출**: 백그라운드 스레드에서 `DispatcherQueue.GetForCurrentThread()`를 호출하면 `null`이 반환된다는 점에 주의하세요. 반드시 **UI 스레드에서 미리 캡처**해 두어야 합니다.

### `TryEnqueue`와 우선순위

`TryEnqueue`는 지정한 대리자(delegate)를 UI 스레드의 작업 큐에 넣고 즉시 반환합니다. 반환값이 `bool`이며, 창이 이미 닫히는 중이라 큐에 넣을 수 없다면 `false`를 반환합니다.

```csharp
using Microsoft.UI.Dispatching;

public sealed class LogViewModel : ObservableObject
{
    private readonly DispatcherQueue _dispatcherQueue;

    public ObservableCollection<string> Logs { get; } = new();

    public LogViewModel(DispatcherQueue dispatcherQueue)
    {
        _dispatcherQueue = dispatcherQueue;
    }

    // 어떤 백그라운드 스레드에서 호출되어도 안전하게 UI 컬렉션을 갱신합니다.
    public void AppendLogFromAnyThread(string message)
    {
        if (_dispatcherQueue.HasThreadAccess)
        {
            Logs.Add(message);
            return;
        }

        _dispatcherQueue.TryEnqueue(DispatcherQueuePriority.Normal, () =>
        {
            Logs.Add(message);
        });
    }
}
```

`HasThreadAccess` 속성을 먼저 확인하면 이미 UI 스레드에서 호출되었을 때 불필요하게 큐에 넣지 않고 즉시 실행할 수 있습니다. `DispatcherQueuePriority`는 세 가지 값을 제공합니다.

| 우선순위 | 용도 |
| --- | --- |
| `DispatcherQueuePriority.High` | 사용자 입력에 즉시 반응해야 하는 긴급 UI 업데이트 |
| `DispatcherQueuePriority.Normal` | 일반적인 속성 변경, 로그 추가, 데이터 반영 (기본값) |
| `DispatcherQueuePriority.Low` | 백그라운드 인덱싱 결과 표시, 덜 급한 상태 표시줄 갱신 |

### `DispatcherQueueTimer`로 주기적 UI 작업 수행

주기적인 시계 표시, 자동 저장, 상태 폴링에는 `System.Threading.Timer` 대신 `DispatcherQueueTimer`를 사용하면 콜백이 항상 UI 스레드에서 실행됩니다.

```csharp
private DispatcherQueueTimer? _clockTimer;

private void StartClock()
{
    _clockTimer = DispatcherQueue.CreateTimer();
    _clockTimer.Interval = TimeSpan.FromSeconds(1);
    _clockTimer.IsRepeating = true;
    _clockTimer.Tick += (_, _) =>
    {
        ClockTextBlock.Text = DateTime.Now.ToString("HH:mm:ss");
    };
    _clockTimer.Start();
}

private void StopClock()
{
    _clockTimer?.Stop();
}
```

### `await` 가능한 `EnqueueAsync` 확장 패턴

백그라운드 코드에서 UI 스레드 작업이 끝날 때까지 기다리거나 UI 스레드에서 읽은 값을 돌려받고 싶다면 `TaskCompletionSource`로 간단한 확장 메서드를 만들어 둘 수 있습니다. (참고로 `CommunityToolkit.WinUI` 패키지는 `EnqueueAsync` 확장 메서드를 기본 제공합니다.)

```csharp
public static class DispatcherQueueExtensions
{
    public static Task EnqueueAsync(
        this DispatcherQueue dispatcherQueue,
        Action action,
        DispatcherQueuePriority priority = DispatcherQueuePriority.Normal)
    {
        if (dispatcherQueue.HasThreadAccess)
        {
            action();
            return Task.CompletedTask;
        }

        var tcs = new TaskCompletionSource();
        bool enqueued = dispatcherQueue.TryEnqueue(priority, () =>
        {
            try
            {
                action();
                tcs.SetResult();
            }
            catch (Exception ex)
            {
                tcs.SetException(ex);
            }
        });

        if (!enqueued)
        {
            tcs.SetCanceled();
        }

        return tcs.Task;
    }
}
```

> **참고**: `TaskCompletionSource`는 .NET 5+에서 기본 제공되며, `TryEnqueue`가 실패(예: 앱 종료 중)할 경우 영원히 대기하지 않도록 반드시 `SetCanceled()` 또는 `SetException()`을 호출해 주어야 합니다.

## 13.4 `IProgress<T>`와 `CancellationToken` 실전 패턴

대용량 파일을 분석하거나 수백 개의 항목을 내려받을 때는 단순히 "로딩 중" 아이콘만 보여 주는 것보다 **정확한 진행률과 취소 버튼**을 제공하는 것이 훨씬 좋은 사용자 경험입니다. .NET 표준의 `IProgress<T>`와 `CancellationToken`은 WinUI 3와 완벽하게 호흡합니다.

### `Progress<T>`가 스레드 안전한 이유

`new Progress<T>(handler)`를 **UI 스레드에서 생성**하면, `Progress<T>`는 내부적으로 생성 시점의 `SynchronizationContext`를 캡처합니다. 이후 백그라운드 스레드에서 `progress.Report(value)`를 호출해도 콜백 핸들러는 자동으로 UI 스레드에서 실행됩니다.

```csharp
public sealed record ScanProgress(int ProcessedCount, int TotalCount, string CurrentFile)
{
    public double Percentage => TotalCount == 0 ? 0 : (double)ProcessedCount / TotalCount * 100.0;
}
```

### 진행률 보고와 취소를 지원하는 서비스 메서드

```csharp
public sealed class FileScanService
{
    public async Task<int> ScanDirectoryAsync(
        string folderPath,
        IProgress<ScanProgress>? progress = null,
        CancellationToken cancellationToken = default)
    {
        return await Task.Run(() =>
        {
            string[] files = Directory.GetFiles(folderPath, "*", SearchOption.AllDirectories);
            int total = files.Length;
            int matchedCount = 0;

            for (int i = 0; i < total; i++)
            {
                cancellationToken.ThrowIfCancellationRequested();

                string file = files[i];
                if (file.EndsWith(".md", StringComparison.OrdinalIgnoreCase))
                {
                    matchedCount++;
                }

                // UI 부하를 줄이기 위해 10개 단위 또는 마지막 항목에서만 보고합니다.
                if (i % 10 == 0 || i == total - 1)
                {
                    progress?.Report(new ScanProgress(i + 1, total, Path.GetFileName(file)));
                }

                // 실제 I/O/분석 작업 시뮬레이션
                Thread.Sleep(5);
            }

            return matchedCount;
        }, cancellationToken).ConfigureAwait(false);
    }
}
```

> **참고**: 수만 건의 루프에서 매 반복마다 `progress.Report(...)`를 호출하면 `DispatcherQueue`에 메시지가 폭주해 오히려 UI가 느려집니다. **일정 간격(예: 10~50건마다 또는 50~100ms마다)**으로 보고(throttling)하는 습관을 들이세요.

## 13.5 `CommunityToolkit.Mvvm` 비동기 커맨드와 XAML 연동

11장에서 배운 `[RelayCommand]`는 `Task`를 반환하는 메서드에 붙이면 자동으로 **`IAsyncRelayCommand`**를 생성해 줍니다. 여기에 `IncludeCancelCommand = true` 옵션을 주면 취소 커맨드(`ScanCancelCommand`)까지 한 번에 만들어 주어 매우 간결한 MVVM 코드를 작성할 수 있습니다.

### ViewModel 구현

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

public partial class ScanViewModel : ObservableObject
{
    private readonly FileScanService _scanService;

    [ObservableProperty]
    private string _targetFolder = @"C:\Users\Public\Documents";

    [ObservableProperty]
    private double _progressValue;

    [ObservableProperty]
    private string _statusMessage = "대기 중";

    public ScanViewModel(FileScanService scanService)
    {
        _scanService = scanService;
    }

    [RelayCommand(IncludeCancelCommand = true)]
    private async Task ScanAsync(CancellationToken cancellationToken)
    {
        ProgressValue = 0;
        StatusMessage = "파일을 검색하는 중입니다...";

        // UI 스레드에서 생성되므로 콜백이 UI 스레드에서 실행됩니다.
        var progress = new Progress<ScanProgress>(report =>
        {
            ProgressValue = report.Percentage;
            StatusMessage = $"({report.ProcessedCount}/{report.TotalCount}) {report.CurrentFile}";
        });

        try
        {
            int count = await _scanService.ScanDirectoryAsync(TargetFolder, progress, cancellationToken);
            ProgressValue = 100;
            StatusMessage = $"완료: 마크다운 파일 {count}개를 찾았습니다.";
        }
        catch (OperationCanceledException)
        {
            StatusMessage = "사용자에 의해 작업이 취소되었습니다.";
        }
        catch (DirectoryNotFoundException)
        {
            StatusMessage = "지정한 폴더를 찾을 수 없습니다.";
        }
        catch (Exception ex)
        {
            StatusMessage = $"오류가 발생했습니다: {ex.Message}";
        }
    }
}
```

### XAML UI 바인딩

`ScanCommand`가 실행 중일 때는 `ScanCommand.IsRunning`이 자동으로 `true`가 됩니다. 이를 `ProgressRing.IsActive`, 버튼 활성화, 취소 버튼 표시 여부에 연결해 보세요.

```xml
<StackPanel Spacing="12" Padding="24" MaxWidth="520">
    <TextBox Header="검색할 폴더 경로"
             Text="{x:Bind ViewModel.TargetFolder, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

    <StackPanel Orientation="Horizontal" Spacing="8">
        <Button Content="검색 시작"
                Style="{StaticResource AccentButtonStyle}"
                Command="{x:Bind ViewModel.ScanCommand}" />

        <Button Content="취소"
                Command="{x:Bind ViewModel.ScanCancelCommand}" />

        <ProgressRing IsActive="{x:Bind ViewModel.ScanCommand.IsRunning, Mode=OneWay}"
                      Width="20" Height="20"
                      VerticalAlignment="Center" />
    </StackPanel>

    <ProgressBar Minimum="0" Maximum="100"
                 Value="{x:Bind ViewModel.ProgressValue, Mode=OneWay}" />

    <TextBlock Text="{x:Bind ViewModel.StatusMessage, Mode=OneWay}"
               TextWrapping="Wrap"
               Style="{StaticResource CaptionTextBlockStyle}" />
</StackPanel>
```

### 실행 중 중복 클릭 방지

`IAsyncRelayCommand`는 기본적으로 `AllowConcurrentExecutions = false`로 동작합니다. 따라서 작업이 이미 진행 중이면 **검색 시작 버튼이 자동으로 비활성화**되어 사용자가 실수로 두 번 눌러 중복 작업이 도는 문제를 별도의 `bool isBusy` 플래그 없이 깔끔하게 차단합니다.

## 13.6 비동기 작업에서의 흔한 실수와 디버깅 팁

실무에서 자주 마주치는 비동기 안티패턴을 미리 점검해 두면 안정적인 WinUI 3 앱을 만들 수 있습니다.

1. **`.Result` 또는 `.Wait()`로 UI 스레드 차단**: `Task`를 동기적으로 기다리면 UI 스레드가 멈추며, 내부 `await`가 UI 스레드로 복귀하려 할 때 **즉시 교착 상태(Deadlock)**에 빠집니다. 항상 `await`를 사용하세요.
2. **페이지 이탈 후 UI 갱신**: 사용자가 비동기 작업 도중 다른 페이지로 이동하거나 창을 닫았을 때, `Page.OnNavigatedFrom` 또는 `Window.Closed`에서 `CancellationTokenSource.Cancel()`을 호출하지 않으면 불필요한 백그라운드 작업이 계속 실행됩니다.
3. **UI 루프 안에서 과도한 `TryEnqueue`**: 수천 번 `TryEnqueue`를 호출하면 UI 메시지 큐가 포화되어 입력 반응이 느려집니다. 데이터를 먼저 백그라운드 컬렉션에 모은 뒤, 한 번의 `TryEnqueue`로 일괄 반영하세요.
4. **백그라운드 스레드에서 `DispatcherQueue.GetForCurrentThread()` 호출**: 반환값이 `null`이므로 `NullReferenceException`이 발생합니다. 앱 시작 시점이나 View/ViewModel 생성 시점에 미리 UI 스레드에서 확보해 전달해야 합니다.

## 요약

- WinUI 3의 모든 XAML 컨트롤과 바인딩된 UI 상태는 단일 UI 스레드에서만 접근할 수 있으며, 다른 스레드에서 접근하면 `RPC_E_WRONG_THREAD` 예외가 발생합니다.
- WinUI 3에서는 `Windows.System.DispatcherQueue`가 아니라 **`Microsoft.UI.Dispatching.DispatcherQueue`**를 사용합니다.
- `TryEnqueue`는 백그라운드 스레드에서 UI 스레드로 작업을 안전하게 전달하며, `HasThreadAccess`로 이미 UI 스레드인지 먼저 검사할 수 있습니다.
- UI 스레드에서 `new Progress<T>()`를 생성하고 `CancellationToken`과 조합하면 스레드 안전한 진행률 표시와 취소가 가능합니다.
- `CommunityToolkit.Mvvm`의 `[RelayCommand(IncludeCancelCommand = true)]`는 `IAsyncRelayCommand`, 취소 커맨드, 중복 실행 방지, `IsRunning` 상태를 자동으로 제공합니다.
- UI 스레드에서 `.Result`/`.Wait()`를 호출하는 교착 상태 패턴과 `async void` 남용을 피하고, 진행률 보고는 적절히 간격을 두고 호출합니다.

## 연습문제

1. **개념 확인**: WPF의 `Dispatcher`, UWP의 `CoreDispatcher`, WinUI 3의 `DispatcherQueue`의 네임스페이스와 대표 실행 메서드를 비교 설명하세요.
2. **오류 분석**: 아래 코드에서 `RPC_E_WRONG_THREAD` 예외가 발생하는 이유를 설명하고, `DispatcherQueue`를 이용해 올바르게 수정하세요.
   ```csharp
   Task.Run(() =>
   {
       StatusTextBlock.Text = "백그라운드 작업 완료";
   });
   ```
3. **실습 과제**: `DispatcherQueueTimer`를 사용해 1초마다 현재 시각을 갱신하고, "일시 정지" / "계속" 버튼으로 타이머를 제어하는 간단한 스톱워치 또는 시계 화면을 구현해 보세요.
4. **실습 과제**: 13.5절의 `FileScanService`를 확장해 사용자가 지정한 확장자(예: `.cs`, `.xaml`, `.md`)를 필터링하고, 50개 파일마다 `IProgress<ScanProgress>`를 보고하도록 수정해 보세요.
5. **심화 과제**: `ScanViewModel`이 있는 페이지를 벗어나 다른 페이지로 이동(`OnNavigatedFrom`)할 때 실행 중인 `ScanCommand`가 자동으로 취소되도록 라이프사이클 처리를 추가해 보세요.

---

📖 [◀ 이전: 12장. 의존성 주입과 내비게이션 서비스](ch12-의존성주입과내비게이션서비스.md) | [목차](00-목차.md) | [다음: 14장. 파일 피커, 설정 저장과 SQLite ▶](ch14-파일피커설정저장및SQLite.md)
