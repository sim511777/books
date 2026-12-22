# 15장. Windows 알림, WebView2와 다중 창

📖 [◀ 이전: 14장. 파일 피커, 설정 저장과 SQLite](ch14-파일피커설정저장및SQLite.md) | [목차](00-목차.md) | [다음: 16장. 그래픽, 애니메이션과 사용자 정의 컨트롤 ▶](ch16-그래픽애니메이션과사용자정의컨트롤.md)

---

최신 Windows 데스크톱 앱은 하나의 창 안에서만 정보를 보여 주는 데 그치지 않습니다. 백그라운드 작업이 완료되면 Windows 알림 센터로 토스트 알림을 보내고, 복잡한 HTML/마크다운 미리 보기나 웹 기반 OAuth 로그인을 위해 Chromium 기반 `WebView2`를 내장하며, 상세 편집기나 보조 도구 패널을 **독립된 다중 창(Multi-Window)**으로 띄워 사용자가 여러 모니터에 자유롭게 배치할 수 있도록 지원합니다.

이 장에서는 Windows App SDK의 `AppNotificationManager` 토스트 알림, `WebView2` 통합과 C#–JavaScript 양방향 통신, 그리고 다중 `Window` 및 `OverlappedPresenter`를 활용한 창 상태 제어 패턴을 실전 예제 중심으로 익힙니다.

## 15.1 `AppNotificationManager`로 토스트 알림 보내기

Windows App SDK는 UWP의 `ToastNotificationManager`를 대체하는 **`Microsoft.Windows.AppNotifications.AppNotificationManager`** API를 제공합니다. 이 API의 가장 큰 장점은 MSIX 패키지 앱뿐만 아니라 **Unpackaged 데스크톱 앱에서도 토스트 알림을 표시하고 사용자 클릭 이벤트를 받을 수 있다**는 점입니다.

### 알림 등록과 해제 생명주기

토스트 알림은 앱 시작 시 `Register()`를 호출해 알림 관리자를 등록하고, 앱 종료 시 `Unregister()`를 호출해 정리해야 합니다. 특히 알림 클릭(`NotificationInvoked`) 이벤트 구독은 반드시 `Register()` 호출 **이전**에 연결해야 앱이 알림 클릭으로 새로 실행되었을 때 이벤트를 놓치지 않습니다.

```csharp
using Microsoft.Windows.AppNotifications;
using Microsoft.Windows.AppNotifications.Builder;

public partial class App : Application
{
    public static MainWindow? MainWindow { get; private set; }

    public App()
    {
        InitializeComponent();
    }

    protected override void OnLaunched(LaunchActivatedEventArgs args)
    {
        // 반드시 Register() 호출 전에 이벤트 핸들러를 등록합니다.
        AppNotificationManager.Default.NotificationInvoked += OnNotificationInvoked;
        AppNotificationManager.Default.Register();

        MainWindow = new MainWindow();
        MainWindow.Closed += (_, _) =>
        {
            AppNotificationManager.Default.Unregister();
        };
        MainWindow.Activate();
    }

    private void OnNotificationInvoked(
        AppNotificationManager sender,
        AppNotificationActivatedEventArgs args)
    {
        // 알림 클릭 콜백은 백그라운드 스레드에서 호출될 수 있으므로 DispatcherQueue를 사용합니다.
        string action = args.Arguments.TryGetValue("action", out string? value) ? value : string.Empty;

        MainWindow?.DispatcherQueue.TryEnqueue(() =>
        {
            if (action == "openNote" && args.Arguments.TryGetValue("noteId", out string? noteId))
            {
                MainWindow.Activate();
                MainWindow.ShowStatus($"알림에서 노트 #{noteId} 열기 요청을 받았습니다.");
            }
        });
    }
}
```

> **참고**: `NotificationInvoked` 핸들러는 UI 스레드가 아닌 스레드에서 실행될 수 있습니다. 13장에서 배운 `DispatcherQueue.TryEnqueue`를 사용해 UI를 갱신해야 `RPC_E_WRONG_THREAD` 예외를 피할 수 있습니다.

### `AppNotificationBuilder`로 풍부한 알림 만들기

과거처럼 XML 문자열을 직접 이어 붙이는 대신 `AppNotificationBuilder`의 플루언트 API를 사용하면 텍스트, 버튼, 인수(argument)를 안전하게 조합할 수 있습니다.

```csharp
public sealed class NotificationService
{
    public void ShowExportCompleted(string fileName, string noteId)
    {
        AppNotification notification = new AppNotificationBuilder()
            .AddText("내보내기 완료")
            .AddText($"'{fileName}' 파일이 성공적으로 저장되었습니다.")
            .AddArgument("action", "openNote")
            .AddArgument("noteId", noteId)
            .AddButton(new AppNotificationButton("노트 열기")
                .AddArgument("action", "openNote")
                .AddArgument("noteId", noteId))
            .AddButton(new AppNotificationButton("닫기")
                .AddArgument("action", "dismiss"))
            .BuildNotification();

        AppNotificationManager.Default.Show(notification);
    }
}
```

| 메서드 | 역할 |
| --- | --- |
| `AddText(string)` | 첫 번째 호출은 굵은 제목, 이후 호출은 본문 줄 추가 |
| `AddArgument(key, value)` | 알림 본문 클릭 시 `args.Arguments`로 전달될 키-값 |
| `AddButton(AppNotificationButton)` | 알림 하단에 표시할 액션 버튼 추가 |
| `SetAudioEvent(...)` | 알림 사운드 지정 또는 무음 처리 |

> **참고**: Windows 설정의 "방해 금지 모드"가 켜져 있거나 사용자가 해당 앱의 알림 권한을 꺼 둔 경우 `Show()`를 호출해도 화면에 팝업이 뜨지 않고 알림 센터에만 기록되거나 무시될 수 있습니다. `AppNotificationManager.Default.Setting` 속성으로 현재 권한 상태(`Enabled`, `DisabledByUser` 등)를 점검할 수 있습니다.

## 15.2 `WebView2` 통합하기

`WebView2`는 Microsoft Edge(Chromium) 엔진을 WinUI 3 XAML 트리 안에 직접 삽입할 수 있는 컨트롤입니다. 마크다운/HTML 라이브 미리 보기, 대화형 차트, 지도, 문서 뷰어, 최신 웹 인증 페이지 등을 구현할 때 매우 유용합니다.

### XAML에 `WebView2` 배치

```xml
<Grid RowDefinitions="Auto,*">
    <StackPanel Grid.Row="0" Orientation="Horizontal" Spacing="8" Padding="12">
        <TextBox x:Name="UrlTextBox"
                 Width="420"
                 Text="https://learn.microsoft.com/ko-kr/windows/apps/winui/"
                 PlaceholderText="https://..." />
        <Button Content="이동" Click="NavigateButton_Click" Style="{StaticResource AccentButtonStyle}" />
        <Button Content="HTML 미리 보기" Click="PreviewHtmlButton_Click" />
    </StackPanel>

    <WebView2 x:Name="BrowserView"
              Grid.Row="1"
              HorizontalAlignment="Stretch"
              VerticalAlignment="Stretch" />
</Grid>
```

### 비동기 초기화와 HTML 문자열 렌더링

`WebView2`는 생성 직후에 곧바로 `NavigateToString`이나 `ExecuteScriptAsync`를 호출하면 내부 `CoreWebView2` 객체가 아직 준비되지 않아 `NullReferenceException`이 발생합니다. **반드시 `await BrowserView.EnsureCoreWebView2Async()`를 먼저 호출**해야 합니다.

```csharp
using Microsoft.UI.Xaml;
using Microsoft.Web.WebView2.Core;

public sealed partial class WebPreviewPage : Page
{
    public WebPreviewPage()
    {
        InitializeComponent();
        Loaded += WebPreviewPage_Loaded;
    }

    private async void WebPreviewPage_Loaded(object sender, RoutedEventArgs e)
    {
        await BrowserView.EnsureCoreWebView2Async();

        // 웹 페이지에서 C#으로 보낸 메시지를 수신합니다.
        BrowserView.CoreWebView2.WebMessageReceived += CoreWebView2_WebMessageReceived;

        // 외부 링크가 새 창으로 열릴 때의 기본 동작을 확인하거나 제어할 수 있습니다.
        BrowserView.CoreWebView2.Settings.AreDevToolsEnabled = true;
    }

    private void NavigateButton_Click(object sender, RoutedEventArgs e)
    {
        if (Uri.TryCreate(UrlTextBox.Text, UriKind.Absolute, out Uri? uri) &&
            (uri.Scheme == Uri.UriSchemeHttp || uri.Scheme == Uri.UriSchemeHttps))
        {
            BrowserView.Source = uri;
        }
    }

    private async void PreviewHtmlButton_Click(object sender, RoutedEventArgs e)
    {
        await BrowserView.EnsureCoreWebView2Async();

        const string html = """
            <!DOCTYPE html>
            <html lang="ko">
            <head>
              <meta charset="utf-8" />
              <style>
                body { font-family: 'Segoe UI', 'Malgun Gothic', sans-serif; padding: 24px; line-height: 1.6; }
                button { padding: 8px 16px; border-radius: 6px; border: 1px solid #2563eb; background: #2563eb; color: #fff; cursor: pointer; }
              </style>
            </head>
            <body>
              <h2>WebView2 미리 보기</h2>
              <p>로컬에서 생성한 HTML을 네이티브 WinUI 3 앱 안에 렌더링했습니다.</p>
              <button onclick="window.chrome.webview.postMessage('button-clicked')">C#으로 메시지 보내기</button>
            </body>
            </html>
            """;

        BrowserView.NavigateToString(html);
    }

    private void CoreWebView2_WebMessageReceived(CoreWebView2 sender, CoreWebView2WebMessageReceivedEventArgs args)
    {
        string message = args.TryGetWebMessageAsString();
        if (message == "button-clicked")
        {
            UrlTextBox.Text = $"웹에서 수신: {DateTime.Now:HH:mm:ss}";
        }
    }
}
```

### C#에서 JavaScript 호출하기

반대로 C#에서 페이지 내부의 스크립트를 실행하거나 결과를 받아오려면 `ExecuteScriptAsync`를 사용합니다.

```csharp
string jsonTitle = await BrowserView.ExecuteScriptAsync("document.title");
```

반환값은 JSON 인코딩된 문자열이므로(예: `"\"Microsoft Learn\""`) 필요에 따라 `System.Text.Json.JsonSerializer.Deserialize<string>(jsonTitle)`로 디코딩합니다.

### 실무 보안 및 리소스 주의사항

- **신뢰하지 않는 입력값**: 사용자 입력을 `NavigateToString`에 직접 넣을 때는 반드시 HTML 인코딩을 적용해 XSS를 방지하세요.
- **URL 검증**: `UrlTextBox` 입력을 `BrowserView.Source`에 대입하기 전에 `http`/`https` 스킴인지 검사합니다.
- **리소스 정리**: `WebView2`는 별도 Chromium 프로세스를 사용하므로, 페이지가 완전히 파괴되거나 창이 닫힐 때 `BrowserView.Close()`를 호출해 메모리를 반환하는 것이 좋습니다.
- **런타임 배포**: Windows 11에는 WebView2 런타임이 기본 탑재되어 있지만, Windows 10 환경을 지원한다면 설치 프로그램에서 Evergreen Bootstrapper 확인을 고려해야 합니다.

## 15.3 다중 `Window`와 `OverlappedPresenter` 제어

WinUI 3의 가장 반가운 발전 중 하나는 **단일 앱에서 여러 개의 최상위 `Window`를 매우 간단하게 생성**할 수 있다는 점입니다. `new Window()`를 호출하고 `Content`에 페이지나 컨트롤을 할당한 뒤 `Activate()`만 호출하면 됩니다.

### 보조 창 생성과 닫힘 추적

다중 창을 관리할 때는 열려 있는 창 참조를 컬렉션에 보관해 중복 생성을 막거나, 메인 창이 닫힐 때 함께 정리할 수 있도록 설계하는 것이 안전합니다.

```csharp
public sealed class WindowManager
{
    private readonly List<Window> _openWindows = new();

    public IReadOnlyList<Window> OpenWindows => _openWindows;

    public Window OpenInspectorWindow(string title, UIElement content)
    {
        var window = new Window
        {
            Title = title,
            Content = content
        };

        // 창 크기 지정 (AppWindow API)
        window.AppWindow.Resize(new Windows.Graphics.SizeInt32(640, 480));

        window.Closed += (_, _) => _openWindows.Remove(window);
        _openWindows.Add(window);

        window.Activate();
        return window;
    }

    public void CloseAll()
    {
        // Closed 이벤트에서 리스트가 수정되므로 복사본으로 순회합니다.
        foreach (Window window in _openWindows.ToList())
        {
            window.Close();
        }
    }
}
```

> **참고**: `Window` 객체는 생성된 UI 스레드에 소속됩니다. 위 `WindowManager`의 메서드는 메인 UI 스레드에서 호출하거나 `DispatcherQueue`를 거쳐 실행해야 합니다.

### `OverlappedPresenter`로 창 상태 제어하기

3장에서 살펴본 `AppWindow.Presenter`는 일반 데스크톱 창의 경우 `OverlappedPresenter` 타입입니다. 이 객체를 통해 항상 위(`IsAlwaysOnTop`), 크기 조절 가능 여부(`IsResizable`), 최대화/최소화 버튼 표시, 현재 창 상태(`Maximize()`, `Minimize()`, `Restore()`)를 세밀하게 제어할 수 있습니다.

```csharp
using Microsoft.UI.Windowing;

public static class WindowPresenterHelper
{
    public static void ConfigureFloatingToolWindow(Window window)
    {
        if (window.AppWindow.Presenter is not OverlappedPresenter presenter)
        {
            return;
        }

        presenter.IsAlwaysOnTop = true;
        presenter.IsMaximizable = false;
        presenter.IsMinimizable = true;
        presenter.IsResizable = true;
    }

    public static void ConfigureFixedDialogWindow(Window window)
    {
        if (window.AppWindow.Presenter is not OverlappedPresenter presenter)
        {
            return;
        }

        presenter.IsResizable = false;
        presenter.IsMaximizable = false;
        presenter.IsMinimizable = false;
        window.AppWindow.Resize(new Windows.Graphics.SizeInt32(460, 320));
    }

    public static void ToggleMaximize(Window window)
    {
        if (window.AppWindow.Presenter is not OverlappedPresenter presenter)
        {
            return;
        }

        if (presenter.State == OverlappedPresenterState.Maximized)
        {
            presenter.Restore();
        }
        else
        {
            presenter.Maximize();
        }
    }
}
```

### `OverlappedPresenter` 주요 속성 요약

| 속성 / 메서드 | 기본값 / 설명 |
| --- | --- |
| `IsAlwaysOnTop` | `false`. `true`면 다른 일반 창보다 항상 위에 표시 |
| `IsResizable` | `true`. 창 테두리 드래그로 크기 조절 허용 여부 |
| `IsMaximizable` / `IsMinimizable` | `true`. 타이틀바의 최대화/최소화 버튼 활성 여부 |
| `State` | `Maximized`, `Minimized`, `Restored` 현재 상태 반환 |
| `Maximize()` / `Minimize()` / `Restore()` | 창 상태를 프로그래밍 방식으로 전환 |

### 다중 창에서 테마와 상태 동기화

각 `Window`는 독립된 XAML 루트(`window.Content as FrameworkElement`)를 가집니다. 따라서 앱 설정에서 다크 테마로 변경했을 때 메인 창만 바뀌지 않도록, `WindowManager.OpenWindows`에 등록된 **모든 창의 루트 요소에 `RequestedTheme`를 일괄 적용**해 주어야 합니다.

```csharp
public void ApplyThemeToAllWindows(ElementTheme theme)
{
    foreach (Window window in _openWindows)
    {
        if (window.Content is FrameworkElement root)
        {
            root.RequestedTheme = theme;
        }
    }
}
```

### 다중 창에서의 `InitializeWithWindow` 주의점

14장에서 배운 파일 피커를 보조 창에서 열 때는 메인 창이 아니라 **현재 피커를 호출한 보조 창의 HWND**(`WindowNative.GetWindowHandle(inspectorWindow)`)를 전달하세요. 그래야 파일 대화상자가 메인 창 뒤에 숨지 않고 사용자가 방금 클릭한 보조 창 바로 위에 자연스럽게 나타납니다.

## 요약

- **`AppNotificationManager`**는 Packaged와 Unpackaged 앱 모두에서 토스트 알림을 지원하며, 반드시 `NotificationInvoked` 이벤트 구독 후에 `Register()`를 호출하고 종료 시 `Unregister()`로 정리합니다.
- 알림 클릭 콜백은 백그라운드 스레드에서 올 수 있으므로 UI 갱신 시 `DispatcherQueue.TryEnqueue`를 사용합니다.
- **`WebView2`**는 `await EnsureCoreWebView2Async()` 호출 후 사용하며, `NavigateToString`, `ExecuteScriptAsync`, `WebMessageReceived`로 C#과 JavaScript 간 양방향 통신이 가능합니다.
- WinUI 3에서는 `new Window()`로 다중 창을 손쉽게 띄울 수 있으며, `WindowManager` 패턴으로 창 참조·닫힘 정리·테마 동기화를 일괄 관리합니다.
- **`OverlappedPresenter`**로 `IsAlwaysOnTop`, `IsResizable`, `Maximize()`/`Restore()` 등 데스크톱 창의 동작을 세밀하게 제어할 수 있습니다.

## 연습문제

1. **개념 확인**: `AppNotificationManager.Default.NotificationInvoked` 이벤트 핸들러를 `Register()` 호출 **이전**에 등록해야 하는 이유와, 핸들러 내부에서 `DispatcherQueue.TryEnqueue`가 필요한 이유를 설명하세요.
2. **오류 분석**: 아래 코드에서 `NullReferenceException`이 발생할 수 있는 이유를 설명하고 안전하게 수정하세요.
   ```csharp
   var webView = new WebView2();
   webView.NavigateToString("<h1>Hello</h1>");
   ```
3. **실습 과제**: `NotificationService`에 알림 사운드를 무음으로 설정하거나, 작업 완료 시 "폴더 열기" 버튼이 달린 토스트 알림을 띄우는 메서드를 추가해 보세요.
4. **실습 과제**: `WebView2`에서 간단한 마크다운/HTML 편집 창을 만들어, `TextBox` 내용이 바뀔 때마다 `NavigateToString`으로 실시간 미리 보기가 갱신되도록 구현해 보세요.
5. **심화 과제**: `WindowManager`를 확장해 `OverlappedPresenter.IsAlwaysOnTop` 토글 버튼이 있는 보조 "미니 메모" 창을 띄우고, 메인 창에서 테마를 변경할 때 미니 메모 창의 `RequestedTheme`도 함께 바뀌도록 연동해 보세요.

---

📖 [◀ 이전: 14장. 파일 피커, 설정 저장과 SQLite](ch14-파일피커설정저장및SQLite.md) | [목차](00-목차.md) | [다음: 16장. 그래픽, 애니메이션과 사용자 정의 컨트롤 ▶](ch16-그래픽애니메이션과사용자정의컨트롤.md)
