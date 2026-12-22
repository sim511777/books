# 12장. 비동기 I/O와 CoreDispatcher

📖 [◀ 이전: 11장. UWP에서의 MVVM 패턴](ch11-UWP에서의MVVM패턴.md) | [목차](00-목차.md) | [다음: 13장. 앱 샌드박스와 파일 시스템 ▶](ch13-앱샌드박스와파일시스템.md)

---

UWP는 설계 철학상 **50ms 이상 걸릴 수 있는 모든 I/O API를 비동기(Asynchronous)로만 제공**합니다. 파일 읽기, 네트워크 요청, 데이터베이스 쿼리, 다이얼로그 표시, 위치 정보 조회까지 동기 메서드가 아예 존재하지 않는 경우가 대부분입니다. 덕분에 개발자가 자연스럽게 UI 스레드를 막지 않는(Non-blocking) 반응형 앱을 만들 수 있습니다.

이 장에서는 WinRT 비동기 인터페이스(`IAsyncAction`, `IAsyncOperation<T>`)와 .NET의 `Task`/`async`/`await`가 어떻게 연결되는지, 백그라운드 스레드에서 UI를 안전하게 갱신하는 `CoreDispatcher.RunAsync`의 원리, 데드락(Deadlock)을 피하는 방법, 그리고 사용자 취소와 타임아웃을 처리하는 `CancellationToken` 패턴까지 실전 중심으로 정리합니다.

---

## 12.1 WinRT 비동기 타입과 .NET `Task`

Windows 런타임(WinRT)은 C#, C++/WinRT, JavaScript 등 여러 언어에서 호출할 수 있어야 하므로, .NET 전용 `Task` 대신 다음 네 가지 표준 인터페이스를 정의합니다.

| WinRT 인터페이스 | 반환값 | 진행률 보고 | 대응하는 .NET 패턴 |
| --- | --- | --- | --- |
| `IAsyncAction` | 없음 | 없음 | `Task` |
| `IAsyncOperation<TResult>` | `TResult` | 없음 | `Task<TResult>` |
| `IAsyncActionWithProgress<TProgress>` | 없음 | `TProgress` | `Task` + `IProgress<TProgress>` |
| `IAsyncOperationWithProgress<TResult, TProgress>` | `TResult` | `TProgress` | `Task<TResult>` + `IProgress<TProgress>` |

C#에서는 `System.Runtime.WindowsRuntime` 확장 덕분에 `IAsyncOperation<T>`에도 바로 `await` 키워드를 붙일 수 있습니다. 또한 **`AsTask()`** 확장 메서드를 호출하면 표준 `CancellationToken`과 `IProgress<T>`를 그대로 연결할 수 있습니다.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Windows.Storage;

namespace AsyncDemo.Services
{
    public class FileReaderService
    {
        public async Task<string> ReadTextWithCancelAsync(
            StorageFile file,
            CancellationToken cancellationToken)
        {
            // IAsyncOperation<string>을 Task<string>으로 변환하여 취소 토큰 전달
            return await FileIO.ReadTextAsync(file).AsTask(cancellationToken);
        }
    }
}
```

> **참고**: `AsTask()` 없이 `await FileIO.ReadTextAsync(file)`를 호출하는 것도 가능하지만, 취소(`CancellationToken`)나 진행률(`Progress`)을 연결하려면 `AsTask(token)` 변환을 사용해야 합니다.

---

## 12.2 `async` / `await`와 UI 스레드 복귀

UI 스레드에서 `await`를 만나면 제어권이 즉시 메시지 루프(Message Loop)로 반환되어 사용자는 여전히 스크롤하거나 버튼을 누를 수 있습니다. 비동기 작업이 끝나면 .NET의 `SynchronizationContext`가 기본적으로 **원래의 UI 스레드로 컨텍스트를 복귀**시켜 주기 때문에, `await` 다음 줄에서 바로 UI 속성을 갱신할 수 있습니다.

```csharp
private async void LoadButton_Click(object sender, RoutedEventArgs e)
{
    // UI 스레드에서 실행
    StatusTextBlock.Text = "데이터를 불러오는 중...";
    LoadingRing.IsActive = true;

    try
    {
        // 비동기 대기 중에는 UI가 멈추지 않음
        string data = await FetchRemoteDataAsync();

        // await 이후 다시 UI 스레드로 복귀하므로 직접 UI 갱신 가능
        ResultTextBlock.Text = data;
        StatusTextBlock.Text = "완료되었습니다.";
    }
    catch (Exception ex)
    {
        StatusTextBlock.Text = $"오류: {ex.Message}";
    }
    finally
    {
        LoadingRing.IsActive = false;
    }
}
```

### `ConfigureAwait(false)`는 언제 쓰나?

라이브러리 코드나 UI와 전혀 무관한 서비스 계층에서 `await someTask.ConfigureAwait(false)`를 사용하면, 작업 완료 후 굳이 UI 스레드로 되돌아가지 않고 스레드 풀에서 즉시 후속 코드를 실행합니다.

- **UI 코드 비하인드 / ViewModel**: UI 속성이나 `ObservableCollection<T>`를 갱신해야 하므로 `ConfigureAwait(false)`를 **쓰지 않는 것**이 기본입니다.
- **저수준 서비스 / Repository 계층**: UI를 전혀 만지지 않으므로 `ConfigureAwait(false)`를 써서 컨텍스트 전환 비용과 잠재적 데드락 위험을 줄입니다.

---

## 12.3 UI 스레드 교착 상태(Deadlock) 피하기

초보자가 가장 많이 겪는 치명적인 버그는 UI 스레드에서 비동기 메서드를 동기로 기다리려고 **`.Result` 또는 `.Wait()`**를 호출하는 것입니다.

```csharp
// 절대 금지: UI 스레드에서 실행하면 데드락(앱 멈춤) 발생!
private void BadButton_Click(object sender, RoutedEventArgs e)
{
    string data = FetchRemoteDataAsync().Result; // UI 스레드가 여기서 멈춤
    ResultTextBlock.Text = data;
}
```

왜 멈출까요? `FetchRemoteDataAsync()` 내부의 `await`가 끝난 뒤 UI 스레드로 복귀하려고 대기하는데, 정작 UI 스레드는 `.Result`에서 비동기 메서드가 끝나기만을 기다리고 있기 때문입니다. 서로가 서로를 놓아주지 않는 전형적인 교착 상태입니다.

### 지켜야 할 3가지 규칙

1. **Async All the Way**: 비동기 메서드를 호출하는 상위 메서드도 `async Task`로 작성합니다.
2. **`async void`는 최상위 이벤트 핸들러에만**: 예외가 `try/catch`를 빠져나가면 앱이 즉시 종료되므로, 일반 메서드는 반드시 `async Task`를 반환합니다.
3. **`.Result` / `.Wait()` / `.GetAwaiter().GetResult()` 금지**: 특히 UI 스레드에서는 절대 사용하지 않습니다.

---

## 12.4 `CoreDispatcher.RunAsync`와 백그라운드 스레드

CPU 연산이 무거운 작업(`Task.Run(...)`)이나 타이머·센서·네트워크 콜백처럼 **UI가 아닌 백그라운드 스레드**에서 실행 중인 코드가 UI 컨트롤이나 바인딩된 `ObservableCollection<T>`를 직접 건드리면, **`RPC_E_WRONG_THREAD` (0x8001010E)** 예외가 발생합니다.

UWP에서는 **`CoreDispatcher.RunAsync`**를 사용하여 UI 스레드 큐에 작업을 안전하게 위임합니다.

```csharp
using System;
using System.Threading.Tasks;
using Windows.ApplicationModel.Core;
using Windows.UI.Core;
using Windows.UI.Xaml.Controls;

namespace AsyncDemo
{
    public sealed partial class MainPage : Page
    {
        private async Task RunHeavyCalculationAsync()
        {
            // 스레드 풀(백그라운드)에서 CPU 집중 작업 실행
            await Task.Run(async () =>
            {
                long sum = 0;
                for (int i = 1; i <= 100_000_000; i++)
                {
                    sum += i;

                    if (i % 25_000_000 == 0)
                    {
                        int percent = i / 1_000_000;

                        // UI 스레드로 마샬링하여 안전하게 화면 갱신
                        await Dispatcher.RunAsync(CoreDispatcherPriority.Normal, () =>
                        {
                            ProgressBarControl.Value = percent;
                            StatusTextBlock.Text = $"계산 진행률: {percent}%";
                        });
                    }
                }

                await Dispatcher.RunAsync(CoreDispatcherPriority.Normal, () =>
                {
                    ResultTextBlock.Text = $"합계: {sum:N0}";
                });
            });
        }
    }
}
```

### ViewModel이나 서비스에서 `CoreDispatcher` 얻기

ViewModel이나 백그라운드 서비스에는 `Page.Dispatcher` 속성이 없습니다. 이 경우 `CoreApplication.MainView.CoreWindow.Dispatcher`를 사용하거나, 생성자에서 `CoreDispatcher`를 주입받아 사용합니다.

```csharp
CoreDispatcher dispatcher = CoreApplication.MainView.CoreWindow.Dispatcher;

if (dispatcher.HasThreadAccess)
{
    // 이미 UI 스레드라면 즉시 실행
    StatusMessage = "완료";
}
else
{
    await dispatcher.RunAsync(CoreDispatcherPriority.Normal, () =>
    {
        StatusMessage = "완료";
    });
}
```

> **참고 (WinUI 3 전환 대비)**: UWP의 `CoreDispatcher`는 WinUI 3(Windows App SDK)에서 **`Microsoft.UI.Dispatching.DispatcherQueue`**로 대체됩니다. UWP에서도 최신 앱에서는 `DispatcherQueue.GetForCurrentThread()`가 존재하므로, 추상화된 디스패처 헬퍼를 두면 추후 WinUI 3 이전 시 수정 범위를 크게 줄일 수 있습니다.

---

## 12.5 `CancellationToken`으로 작업 취소와 타임아웃 구현하기

사용자가 검색어를 빠르게 타이핑하거나, 오래 걸리는 다운로드를 중간에 취소하고 페이지를 이탈할 때 불필요한 비동기 작업을 계속 실행하면 리소스가 낭비되고 오래된 응답이 최신 화면을 덮어쓰는 경쟁 상태(Race Condition)가 발생합니다.

`CancellationTokenSource`를 사용하면 실행 중인 작업을 깔끔하게 중단할 수 있습니다.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace AsyncDemo
{
    public sealed partial class SearchPage : Page
    {
        private CancellationTokenSource _searchCts;

        private async void SearchBox_TextChanged(object sender, TextChangedEventArgs e)
        {
            // 1. 이전 검색 요청이 진행 중이면 즉시 취소하고 정리
            _searchCts?.Cancel();
            _searchCts?.Dispose();
            _searchCts = new CancellationTokenSource();
            var token = _searchCts.Token;

            string query = SearchBox.Text.Trim();
            if (string.IsNullOrEmpty(query))
            {
                ResultTextBlock.Text = string.Empty;
                return;
            }

            try
            {
                // 2. 디바운싱: 사용자가 입력을 멈출 때까지 300ms 대기
                await Task.Delay(300, token);

                StatusTextBlock.Text = $"'{query}' 검색 중...";
                string result = await ExecuteSearchAsync(query, token);
                ResultTextBlock.Text = result;
                StatusTextBlock.Text = "검색 완료";
            }
            catch (OperationCanceledException)
            {
                // 사용자가 새 글자를 입력해 정상적으로 취소된 경우이므로 오류로 처리하지 않음
            }
        }

        private async Task<string> ExecuteSearchAsync(string query, CancellationToken token)
        {
            // 타임아웃 5초를 기존 사용자 취소 토큰과 결합
            using (var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(5)))
            using (var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(token, timeoutCts.Token))
            {
                await Task.Delay(800, linkedCts.Token);
                return $"'{query}'에 대한 검색 결과 12건";
            }
        }

        protected override void OnNavigatedFrom(Windows.UI.Xaml.Navigation.NavigationEventArgs e)
        {
            _searchCts?.Cancel();
            _searchCts?.Dispose();
            _searchCts = null;
            base.OnNavigatedFrom(e);
        }
    }
}
```

### `IProgress<T>`와 함께 사용하는 진행률 보고

`Task.Run` 안에서 `Dispatcher.RunAsync`를 직접 호출하는 대신 **`IProgress<T>`**를 사용하면 코드가 훨씬 간결해지고 ViewModel과 UI 스레드 의존성도 자연스럽게 분리됩니다. `Progress<T>` 인스턴스를 **UI 스레드에서 생성**하면 `Report()` 호출 시 자동으로 UI 스레드로 마샬링됩니다.

```csharp
var progress = new Progress<int>(percent =>
{
    ProgressBarControl.Value = percent;
    StatusTextBlock.Text = $"{percent}% 완료";
});

await Task.Run(() =>
{
    for (int i = 0; i <= 100; i += 10)
    {
        ((IProgress<int>)progress).Report(i);
        Thread.Sleep(150);
    }
});
```

---

## 12.6 여러 비동기 작업 병렬 실행과 예외 처리

서로 의존성이 없는 여러 API나 파일을 순차적으로 `await`하면 전체 대기 시간이 단순 합산됩니다. **`Task.WhenAll`**을 사용하면 동시에 실행해 응답 시간을 크게 줄일 수 있습니다.

```csharp
Task<string> profileTask = LoadProfileAsync(token);
Task<string> noticesTask = LoadNoticesAsync(token);
Task<string> settingsTask = LoadSettingsAsync(token);

try
{
    string[] results = await Task.WhenAll(profileTask, noticesTask, settingsTask);
    // results[0], results[1], results[2] 사용
}
catch (OperationCanceledException)
{
    // 취소 처리
}
catch (Exception ex)
{
    // Task.WhenAll은 첫 번째 예외를 다시 던지며,
    // 모든 개별 예외가 필요하면 각 Task의 Exception 속성을 확인합니다.
    StatusTextBlock.Text = $"병렬 로딩 실패: {ex.Message}";
}
```

---

## 요약

- WinRT의 비동기 API는 `IAsyncAction` / `IAsyncOperation<T>`를 반환하며, C#에서는 바로 `await`하거나 `AsTask(token)`으로 변환해 취소·진행률을 연결합니다.
- UI 스레드에서 시작한 `await`는 완료 후 기본적으로 UI 스레드로 복귀하므로 후속 코드에서 UI 속성을 바로 갱신할 수 있습니다.
- UI 스레드에서 `.Result`나 `.Wait()`를 호출하면 교착 상태(Deadlock)가 발생하므로 반드시 `async Task`를 전파해야 합니다.
- 백그라운드 스레드에서 UI 요소를 수정할 때는 `CoreDispatcher.RunAsync`를 사용하거나 UI 스레드에서 생성한 `Progress<T>`를 통해 마샬링합니다.
- `CancellationTokenSource`로 디바운싱·사용자 취소·타임아웃(`CreateLinkedTokenSource`)을 구현하면 불필요한 연산과 경쟁 상태를 예방할 수 있습니다.
- 독립적인 비동기 작업 여러 개는 `Task.WhenAll`로 병렬 실행하여 체감 성능을 높입니다.

---

## 연습문제

1. WinRT의 `IAsyncOperation<T>`와 .NET의 `Task<T>`의 차이를 설명하고, `AsTask()`가 꼭 필요한 상황을 두 가지 들어 보세요.
2. UI 스레드에서 `.Result`를 호출했을 때 데드락이 발생하는 과정을 단계별로 설명하세요.
3. `Task.Run` 안에서 `TextBlock.Text`를 직접 수정할 때 발생하는 예외의 이름과 원인을 설명하고, 이를 `CoreDispatcher.RunAsync`와 `Progress<T>` 두 가지 방법으로 각각 해결해 보세요.
4. `CancellationTokenSource`를 이용해 "취소" 버튼 클릭 시 10초짜리 가짜 다운로드 작업을 즉시 중단하고 `"취소되었습니다"`라고 표시하는 페이지를 작성하세요.
5. 세 개의 독립적인 `Task<int>`를 순차적으로 `await`할 때와 `Task.WhenAll`로 병렬 실행할 때의 소요 시간 차이를 비교하는 콘솔 또는 UWP 예제 코드를 작성하세요.

---

📖 [◀ 이전: 11장. UWP에서의 MVVM 패턴](ch11-UWP에서의MVVM패턴.md) | [목차](00-목차.md) | [다음: 13장. 앱 샌드박스와 파일 시스템 ▶](ch13-앱샌드박스와파일시스템.md)
