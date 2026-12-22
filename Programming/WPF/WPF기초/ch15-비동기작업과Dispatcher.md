# 15장. 비동기 작업과 Dispatcher

📖 [◀ 이전: 14장. 사용자 정의 컨트롤과 커스텀 컨트롤](ch14-사용자정의컨트롤과커스텀컨트롤.md) | [목차](00-목차.md) | [다음: 16장. 파일 입출력, 설정과 다국어 ▶](ch16-파일입출력설정과다국어.md)

---

데스크톱 애플리케이션에서 대용량 파일을 읽거나, 웹 API를 호출하거나, 수십만 건의 데이터를 계산할 때 UI 스레드를 오래 점유하면 창이 하얗게 변하며 **"응답 없음(Not Responding)"** 상태에 빠집니다. 반대로 무작정 백그라운드 스레드에서 UI 컨트롤의 속성을 건드리면 곧바로 예외가 발생하며 앱이 충돌합니다.

WPF는 단일 스레드 친화성(STA, Single-Threaded Apartment) 모델을 기반으로 **UI 스레드**와 **`Dispatcher`** 메시지 큐를 운영합니다. 이 장에서는 `Dispatcher`로 UI 스레드 안전성을 확보하는 방법부터, `async`/`await`, `IProgress<T>`, `CancellationToken`, 그리고 `CommunityToolkit.Mvvm`의 비동기 커맨드까지 현대적인 WPF 비동기 패턴을 실전 예제와 함께 익혀봅니다.

---

## 15.1 Dispatcher와 UI 스레드 안전성

WPF의 `DependencyObject`를 상속하는 거의 모든 객체(`Window`, `Button`, `TextBlock`, `SolidColorBrush` 등)는 **자신을 생성한 UI 스레드에서만 접근**할 수 있습니다. 백그라운드 스레드(`Task.Run` 내부 등)에서 `StatusText.Text = "완료";`를 실행하면 다음 예외가 발생합니다.

```text
System.InvalidOperationException:
다른 스레드가 이 개체를 소유하고 있어 호출 스레드가 해당 개체에 액세스할 수 없습니다.
```

이 문제를 해결하려면 **`Dispatcher`**를 통해 UI 스레드에 작업을 위임(마샬링)해야 합니다.

| 메서드 | 실행 방식 | 특징 |
| --- | --- | --- |
| `CheckAccess()` | 동기 검사 | 현재 스레드가 UI 스레드이면 `true` 반환 |
| `Invoke(Action)` | 동기(블로킹) | UI 스레드가 작업을 끝낼 때까지 백그라운드 스레드가 대기 |
| `InvokeAsync(Action)` | 비동기(논블로킹) | 큐에 작업을 넣고 즉시 반환 (`DispatcherOperation` 반환) |
| `BeginInvoke(Action)` | 비동기(레거시) | 구버전 호환용. 신규 코드에서는 `InvokeAsync` 권장 |

### `Dispatcher` 안전하게 호출하기

```csharp
using System.Windows;
using System.Windows.Threading;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void UpdateStatusSafe(string message)
    {
        if (Dispatcher.CheckAccess())
        {
            StatusText.Text = message;
        }
        else
        {
            Dispatcher.InvokeAsync(
                () => StatusText.Text = message,
                DispatcherPriority.Normal);
        }
    }
}
```

### `DispatcherPriority` 우선순위

`Dispatcher`는 단순 FIFO 큐가 아니라 우선순위별로 작업을 정렬해 실행합니다.

| 우선순위 | 설명 |
| --- | --- |
| `Send` | 가장 높은 우선순위(동기 즉시 처리 수준) |
| `Normal` | 일반적인 UI 업데이트 및 이벤트 처리 |
| `Render` | 화면 렌더링 작업 |
| `Input` | 키보드·마우스 사용자 입력 처리 |
| `Background` | 레이아웃·입력·렌더링이 모두 끝난 뒤 실행 |
| `ApplicationIdle` | 앱이 완전히 유휴 상태일 때 실행 |

> **참고**: `Dispatcher.Invoke`를 남발하면 백그라운드 스레드가 UI 스레드를 기다리느라 느려지거나, 반대로 UI 스레드가 `Task.Wait()`로 백그라운드 스레드를 기다리고 있을 때 **데드락(Deadlock)**이 발생합니다. 특별한 이유가 없다면 `InvokeAsync` 또는 아래에서 배울 `async`/`await`를 사용하세요.

---

## 15.2 async/await와 WPF 동기화 컨텍스트

WPF 앱이 시작되면 UI 스레드에 **`DispatcherSynchronizationContext`**가 자동으로 설치됩니다. 덕분에 UI 스레드에서 `await`로 비동기 작업을 기다렸다가 완료되면, 별도의 `Dispatcher.Invoke`를 호출하지 않아도 **`await` 이후의 코드가 자동으로 다시 UI 스레드에서 이어서 실행**됩니다.

```csharp
using System.Net.Http;
using System.Windows;

private static readonly HttpClient Http = new();

private async void LoadDataButton_Click(object sender, RoutedEventArgs e)
{
    LoadButton.IsEnabled = false;
    StatusText.Text = "데이터를 불러오는 중...";

    try
    {
        // I/O 바운드 작업: 스레드를 점유하지 않고 대기
        string json = await Http.GetStringAsync("https://api.example.com/items");

        // 여기부터는 다시 UI 스레드! Dispatcher.Invoke 불필요
        ResultTextBox.Text = json;
        StatusText.Text = "불러오기 완료";
    }
    catch (HttpRequestException ex)
    {
        StatusText.Text = $"네트워크 오류: {ex.Message}";
    }
    finally
    {
        LoadButton.IsEnabled = true;
    }
}
```

### 자주 하는 실수 3가지

1. **`.Result` 또는 `.Wait()`로 동기 대기하기**: UI 스레드가 대기하는 동안 `await` 이후의 연속 작업(Continuation)이 같은 UI 스레드로 돌아오려고 하면서 **영구 데드락**이 발생합니다. 반드시 끝까지 `async`/`await`로 비동기를 전파하세요.
2. **UI 업데이트 전에 `ConfigureAwait(false)` 쓰기**: 라이브러리 내부 메서드에서는 `ConfigureAwait(false)`가 권장되지만, `await` 바로 다음에 UI 컨트롤을 만지는 이벤트 핸들러나 ViewModel 코드에서 `ConfigureAwait(false)`를 쓰면 이후 코드가 스레드풀 스레드에서 실행되어 예외가 발생합니다.
3. **무거운 계산을 `async` 메서드에 그냥 넣기**: 메서드에 `async` 키워드만 붙인다고 자동으로 백그라운드 스레드에서 실행되지 않습니다. CPU를 오래 쓰는 연산(이미지 변환, 대규모 정렬, 암호화 해시 등)은 **`Task.Run`**으로 스레드풀에 위임해야 합니다.

```csharp
// CPU 바운드 작업은 Task.Run으로 분리
long sum = await Task.Run(() =>
{
    long total = 0;
    for (long i = 1; i <= 500_000_000; i++)
        total += i;
    return total;
});

StatusText.Text = $"계산 결과: {sum:N0}";
```

---

## 15.3 진행률 보고(`IProgress<T>`)와 취소(`CancellationToken`)

장시간 실행되는 작업은 사용자에게 **진행률**을 보여주고 언제든 **취소**할 수 있게 만들어야 합니다. .NET은 이를 위해 `IProgress<T>`와 `CancellationToken`이라는 표준 계약을 제공합니다.

핵심은 **`new Progress<T>(handler)`를 반드시 UI 스레드에서 생성**하는 것입니다. 생성 시점의 `SynchronizationContext`를 자동으로 캡처하므로, 백그라운드 스레드 안에서 `progress.Report(...)`를 호출해도 `handler` 콜백은 항상 UI 스레드에서 안전하게 실행됩니다.

```csharp
using System.Windows;

public sealed record WorkProgress(int Percent, string Message);

public partial class MainWindow : Window
{
    private CancellationTokenSource? _cts;

    public MainWindow()
    {
        InitializeComponent();
    }

    private async void StartWorkButton_Click(object sender, RoutedEventArgs e)
    {
        _cts?.Dispose();
        _cts = new CancellationTokenSource();

        StartButton.IsEnabled = false;
        CancelButton.IsEnabled = true;

        // UI 스레드에서 생성 -> Report() 호출 시 자동으로 UI 스레드로 마샬링됨
        IProgress<WorkProgress> progress = new Progress<WorkProgress>(p =>
        {
            WorkProgressBar.Value = p.Percent;
            StatusText.Text = p.Message;
        });

        try
        {
            await ProcessFilesAsync(50, progress, _cts.Token);
            StatusText.Text = "모든 작업이 완료되었습니다.";
        }
        catch (OperationCanceledException)
        {
            StatusText.Text = "사용자에 의해 작업이 취소되었습니다.";
        }
        finally
        {
            StartButton.IsEnabled = true;
            CancelButton.IsEnabled = false;
            _cts.Dispose();
            _cts = null;
        }
    }

    private void CancelWorkButton_Click(object sender, RoutedEventArgs e)
    {
        _cts?.Cancel();
    }

    private static async Task ProcessFilesAsync(
        int count,
        IProgress<WorkProgress> progress,
        CancellationToken ct)
    {
        for (int i = 1; i <= count; i++)
        {
            ct.ThrowIfCancellationRequested();

            // 실제 파일 처리 시뮬레이션
            await Task.Delay(60, ct);

            int percent = i * 100 / count;
            progress.Report(new WorkProgress(percent, $"{i}/{count} 처리 중..."));
        }
    }
}
```

> **참고**: 수십만 번 도는 루프의 매 반복마다 `progress.Report()`를 호출하면 UI 스레드의 `Dispatcher` 큐가 포화 상태가 되어 오히려 앱이 버벅거립니다. 퍼센트 값이 실제로 변할 때만 보고하거나, `100ms` 정도의 간격으로 스로틀링(Throttling)하는 것이 좋습니다.

---

## 15.4 MVVM에서의 비동기 커맨드 (`CommunityToolkit.Mvvm`)

MVVM 패턴에서는 버튼의 `Click` 이벤트 핸들러 대신 ViewModel의 커맨드를 사용합니다. `CommunityToolkit.Mvvm`의 `[RelayCommand]` 특성은 `Task`를 반환하는 메서드에 붙이기만 하면 **`AsyncRelayCommand`**와 취소 커맨드(`CancelCommand`), 실행 중 상태(`IsRunning`)까지 자동으로 생성해줍니다.

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

namespace WpfDemo.ViewModels;

public partial class SyncViewModel : ObservableObject
{
    [ObservableProperty]
    private int _progressValue;

    [ObservableProperty]
    private string _statusMessage = "대기 중";

    [RelayCommand(IncludeCancelCommand = true)]
    private async Task SyncDataAsync(CancellationToken ct)
    {
        ProgressValue = 0;
        StatusMessage = "동기화 시작...";

        var progress = new Progress<int>(value =>
        {
            ProgressValue = value;
            StatusMessage = $"동기화 진행 중... {value}%";
        });

        try
        {
            await RunSyncCoreAsync(progress, ct);
            StatusMessage = "동기화 완료!";
        }
        catch (OperationCanceledException)
        {
            StatusMessage = "동기화가 취소되었습니다.";
        }
    }

    private static async Task RunSyncCoreAsync(IProgress<int> progress, CancellationToken ct)
    {
        for (int i = 1; i <= 20; i++)
        {
            ct.ThrowIfCancellationRequested();
            await Task.Delay(120, ct);
            progress.Report(i * 5);
        }
    }
}
```

XAML에서는 소스 제너레이터가 만들어준 `SyncDataCommand`와 `SyncDataCancelCommand`, 그리고 `IsRunning` 속성을 그대로 바인딩하면 됩니다.

```xml
<StackPanel Margin="20">
    <ProgressBar Value="{Binding ProgressValue}" Maximum="100" Height="18" Margin="0,0,0,8" />
    <TextBlock Text="{Binding StatusMessage}" Margin="0,0,0,12" />

    <StackPanel Orientation="Horizontal">
        <Button Content="동기화 시작"
                Command="{Binding SyncDataCommand}"
                Padding="16,6"
                Margin="0,0,8,0" />
        <Button Content="취소"
                Command="{Binding SyncDataCancelCommand}"
                Padding="16,6" />
    </StackPanel>

    <TextBlock Text="작업이 진행 중입니다..."
               Foreground="#1976D2"
               Margin="0,8,0,0">
        <TextBlock.Style>
            <Style TargetType="TextBlock">
                <Setter Property="Visibility" Value="Collapsed" />
                <Style.Triggers>
                    <DataTrigger Binding="{Binding SyncDataCommand.IsRunning}" Value="True">
                        <Setter Property="Visibility" Value="Visible" />
                    </DataTrigger>
                </Style.Triggers>
            </Style>
        </TextBlock.Style>
    </TextBlock>
</StackPanel>
```

별도로 `IsBusy` 불리언 프로퍼티를 선언하거나 버튼 중복 클릭 방지 코드를 짜지 않아도, `AsyncRelayCommand`가 작업 실행 중에는 자동으로 버튼을 비활성화하고 `SyncDataCancelCommand`만 활성화해줍니다.

---

## 15.5 백그라운드 스레드와 ObservableCollection<T>

단순 프로퍼티(`INotifyPropertyChanged`)는 WPF가 백그라운드 스레드에서 발생해도 자동으로 마샬링해주지만, **`ObservableCollection<T>`의 `Add`/`Remove`/`Clear`는 반드시 UI 스레드에서 호출**해야 합니다. 그렇지 않으면 `NotSupportedException: 이러한 유형의 CollectionView는 Dispatcher 스레드와 다른 스레드에서의 SourceCollection 변경 내용을 지원하지 않습니다` 예외가 발생합니다.

해결 방법은 두 가지입니다.

1. **권장**: 데이터를 백그라운드에서 모두 수집·가공해 `List<T>`로 반환한 뒤, `await` 이후 UI 스레드에서 한 번에 `ObservableCollection<T>`에 추가합니다.
2. **실시간 스트리밍이 필요한 경우**: `BindingOperations.EnableCollectionSynchronization(items, _lockObject)`로 컬렉션과 잠금 객체를 WPF 바인딩 엔진에 등록합니다.

```csharp
using System.Collections.ObjectModel;
using System.Windows.Data;

public class LogViewModel
{
    private readonly object _logsLock = new();
    public ObservableCollection<string> Logs { get; } = new();

    public LogViewModel()
    {
        // UI 스레드에서 초기화 시 1회 등록
        BindingOperations.EnableCollectionSynchronization(Logs, _logsLock);
    }

    public void AddLogFromAnyThread(string message)
    {
        lock (_logsLock)
        {
            Logs.Add($"[{DateTime.Now:HH:mm:ss}] {message}");
        }
    }
}
```

---

## 요약

- WPF UI 요소는 생성한 UI 스레드에서만 접근할 수 있으며, 다른 스레드에서 접근해야 할 때는 `Dispatcher.InvokeAsync`를 사용합니다.
- WPF의 `DispatcherSynchronizationContext` 덕분에 `await` 이후 코드는 별도 마샬링 없이 다시 UI 스레드에서 실행됩니다.
- UI 스레드에서 `.Result`/`.Wait()`를 호출하면 데드락이 발생하며, UI 업데이트 코드 직전에는 `ConfigureAwait(false)`를 쓰지 않습니다.
- I/O 바운드 작업은 `async`/`await`로 바로 대기하고, CPU 바운드 작업은 `Task.Run`으로 스레드풀에 위임합니다.
- `Progress<T>`를 UI 스레드에서 생성하면 백그라운드의 `Report()` 호출이 자동으로 UI 스레드로 마샬링되며, `CancellationToken`으로 안전한 취소를 구현합니다.
- `CommunityToolkit.Mvvm`의 `[RelayCommand(IncludeCancelCommand = true)]`는 비동기 실행, 중복 클릭 방지, 취소 커맨드, `IsRunning` 상태를 자동으로 제공합니다.

---

## 연습문제

1. 버튼 클릭 시 5초 동안 1부터 100까지 카운트하는 작업을 `Task.Run`으로 실행하되, `Dispatcher.CheckAccess()`와 `InvokeAsync()`를 사용해 `TextBlock`을 안전하게 갱신하는 코드를 작성해보세요.
2. `Task.Delay`와 `IProgress<WorkProgress>`를 활용해 10개의 가짜 파일을 다운로드하는 진행률 UI를 만들고, **진행률 값이 정수 단위로 바뀔 때만** `Report()`가 호출되도록 개선해보세요.
3. `[RelayCommand(IncludeCancelCommand = true)]`를 사용하여 폴더 내 텍스트 파일 목록을 비동기로 검색하고, 도중에 사용자가 취소 버튼을 누르면 지금까지 찾은 결과는 유지한 채 상태 메시지만 "검색 취소됨"으로 바꾸는 ViewModel을 구현해보세요.
4. UI 스레드에서 `async` 메서드의 `.Result`를 호출해 일부러 데드락이 발생하는 상황을 재현해보고, `async`/`await` 패턴으로 고쳐 해결되는 원리를 정리해보세요.
5. `BindingOperations.EnableCollectionSynchronization`을 사용해 3개의 백그라운드 태스크가 동시에 로그를 추가해도 예외가 나지 않는 실시간 로그 뷰어를 만들어보세요.

---

📖 [◀ 이전: 14장. 사용자 정의 컨트롤과 커스텀 컨트롤](ch14-사용자정의컨트롤과커스텀컨트롤.md) | [목차](00-목차.md) | [다음: 16장. 파일 입출력, 설정과 다국어 ▶](ch16-파일입출력설정과다국어.md)
