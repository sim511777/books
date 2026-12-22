# 3장. Window 생명주기와 AppWindow

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. XAML 기초와 리소스 시스템 ▶](ch04-XAML기초와리소스시스템.md)

---

모든 데스크톱 애플리케이션은 **창(Window)**을 중심으로 사용자와 상호작용합니다. WinUI 3에서는 WPF의 `Window`나 UWP의 `ApplicationView`와는 다른, Win32 `HWND` 기반의 현대적 창 관리 모델인 **`AppWindow`**를 사용합니다.

이 장에서는 앱이 시작되는 순간(`App.xaml.cs`와 `OnLaunched`)부터 창이 활성화·크기 변경·종료되기까지의 생명주기를 살펴보고, `AppWindow` API로 크기·위치·아이콘·종료 확인·커스텀 타이틀바(`ExtendsContentIntoTitleBar`)를 자유롭게 제어하는 실무 패턴을 익혀 보겠습니다.

---

## 3.1 `App.xaml.cs`와 앱 시작 흐름

WinUI 3 프로젝트의 진입점은 기본적으로 자동 생성되는 `Program.Main`이며, 이어서 `App` 클래스가 인스턴스화되고 **`OnLaunched`** 메서드가 호출됩니다. 기본 템플릿의 `App.xaml.cs`는 다음과 같이 간결합니다.

```csharp
using Microsoft.UI.Xaml;

namespace HelloWinUI3;

public partial class App : Application
{
    private Window? _window;

    public App()
    {
        this.InitializeComponent();
        this.UnhandledException += App_UnhandledException;
    }

    protected override void OnLaunched(LaunchActivatedEventArgs args)
    {
        _window = new MainWindow();
        _window.Activate();
    }

    private void App_UnhandledException(object sender, UnhandledExceptionEventArgs e)
    {
        // 실무에서는 로깅 프레임워크에 예외를 기록합니다.
        System.Diagnostics.Debug.WriteLine($"처리되지 않은 UI 예외: {e.Message}");
    }
}
```

### 주의해야 할 핵심 포인트

1. **창 참조 유지**: `MainWindow`를 지역 변수로만 만들면 이후 앱 전역에서 메인 창에 접근하기 어렵습니다. 보통 `public static Window? MainWindow { get; private set; }`처럼 속성으로 노출하거나, 12장에서 배울 DI 컨테이너/서비스를 통해 관리합니다.
2. **`Activate()` 호출 필수**: `new MainWindow()`만 호출하면 창이 화면에 나타나지 않습니다. 반드시 `_window.Activate()`를 호출해야 창이 표시되고 포커스를 얻습니다.
3. **생성자보다 `OnLaunched`에 초기화 집중**: `App()` 생성자는 XAML 리소스를 불러오는 단계이므로, UI 창을 띄우거나 비동기 초기화를 시작하는 작업은 `OnLaunched`에서 수행하는 것이 안전합니다.

> **참고**: `args.Arguments`를 확인하면 커맨드라인이나 바로 가기에서 전달된 실행 인자를 읽을 수 있습니다. 다만 Packaged(MSIX) 앱에서는 일부 시나리오에서 `Environment.GetCommandLineArgs()`가 더 일관된 결과를 반환하기도 합니다.

---

## 3.2 `Window` 기본 생명주기 이벤트

`Microsoft.UI.Xaml.Window`는 창 자체의 상태 변화를 감지할 수 있는 세 가지 핵심 이벤트를 제공합니다.

| 이벤트 | 발생 시점 | 주요 활용 사례 |
|---|---|---|
| `Activated` | 창이 포커스를 얻거나(`CodeActivated`, `PointerActivated`) 잃을 때(`Deactivated`) | 타이틀바 텍스트 강조/흐림 처리, 백그라운드 절전 |
| `SizeChanged` | 창의 클라이언트 영역 크기가 변경될 때 | 레이아웃 계산, 상태 표시줄 업데이트 |
| `Closed` | 창이 완전히 닫힌 직후 | 이벤트 구독 해제, 타이머·리소스 정리 |

```csharp
using Microsoft.UI.Xaml;

namespace HelloWinUI3;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();

        this.Activated += MainWindow_Activated;
        this.SizeChanged += MainWindow_SizeChanged;
        this.Closed += MainWindow_Closed;
    }

    private void MainWindow_Activated(object sender, WindowActivatedEventArgs args)
    {
        bool isActive = args.WindowActivationState != WindowActivationState.Deactivated;
        System.Diagnostics.Debug.WriteLine($"창 활성 상태: {isActive}");
    }

    private void MainWindow_SizeChanged(object sender, WindowSizeChangedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"새 크기: {args.Size.Width} x {args.Size.Height}");
    }

    private void MainWindow_Closed(object sender, WindowEventArgs args)
    {
        // 메모리 누수 방지를 위해 이벤트 구독을 해제합니다.
        this.Activated -= MainWindow_Activated;
        this.SizeChanged -= MainWindow_SizeChanged;
        this.Closed -= MainWindow_Closed;
    }
}
```

> **참고**: `Window.Closed`는 창이 **이미 닫힌 뒤**에 발생하므로 종료를 취소할 수 없습니다. "저장하지 않은 변경 사항이 있습니다. 정말 닫으시겠습니까?"와 같은 종료 취소 로직은 뒤에서 다룰 **`AppWindow.Closing`** 이벤트를 사용해야 합니다.

---

## 3.3 `AppWindow` API로 창 완벽 제어하기

WinUI 3의 `Window` 클래스 자체는 의도적으로 가볍게 설계되어 있어 `Width`, `Height`, `Left`, `Top`, `Icon`, `WindowState` 같은 WPF 스타일 속성이 직접 존재하지 않습니다. 대신 이 모든 역할은 **`Microsoft.UI.Windowing.AppWindow`**가 담당합니다.

Windows App SDK 1.4 이상에서는 `Window` 인스턴스에 **`AppWindow` 속성**이 기본 내장되어 있어 별도의 `HWND` 변환 보일러플레이트 없이도 바로 접근할 수 있습니다. (구버전이나 Win32 API 직접 호출 시에는 `WindowNative.GetWindowHandle(this)`로 `HWND`를 얻습니다.)

### 창 크기, 위치, 아이콘 설정과 화면 중앙 배치

다음 코드는 창 크기를 1100×720으로 설정하고, 현재 모니터의 작업 영역(`DisplayArea`) 중앙에 창을 배치하는 실전 메서드입니다.

```csharp
using Microsoft.UI.Windowing;
using Microsoft.UI.Xaml;
using Windows.Graphics;

namespace HelloWinUI3;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
        ConfigureWindow();
    }

    private void ConfigureWindow()
    {
        // 창 제목과 아이콘 설정
        AppWindow.Title = "문서 워크벤치";
        AppWindow.SetIcon("Assets\\AppIcon.ico");

        // 원하는 창 크기 설정 (물리 픽셀 기준)
        var size = new SizeInt32(1100, 720);
        AppWindow.Resize(size);

        // 현재 창이 속한 모니터 작업 영역 중앙으로 이동
        var displayArea = DisplayArea.GetFromWindowId(
            AppWindow.Id,
            DisplayAreaFallback.Primary);

        if (displayArea is not null)
        {
            var workArea = displayArea.WorkArea;
            var centeredX = workArea.X + (workArea.Width - size.Width) / 2;
            var centeredY = workArea.Y + (workArea.Height - size.Height) / 2;
            AppWindow.Move(new PointInt32(centeredX, centeredY));
        }
    }
}
```

### `OverlappedPresenter`로 창 동작 제어하기

최대화/최소화 버튼 숨김, 창 크기 조절 차단, 항상 위에 표시(Always On Top) 같은 설정은 `AppWindow.Presenter`를 **`OverlappedPresenter`**로 캐스팅하여 제어합니다.

```csharp
if (AppWindow.Presenter is OverlappedPresenter presenter)
{
    presenter.IsResizable = true;
    presenter.IsMaximizable = true;
    presenter.IsMinimizable = true;
    presenter.IsAlwaysOnTop = false;

    // 필요 시 코드로 창을 최대화할 수 있습니다.
    // presenter.Maximize();
}
```

### `AppWindow.Closing`으로 종료 확인 구현하기

사용자가 X 버튼을 눌렀을 때 저장되지 않은 데이터가 있다면 종료를 가로채고 확인 대화상자를 띄워야 합니다. `AppWindow.Closing`의 `args.Cancel = true`를 설정하면 창 닫기가 즉시 취소됩니다.

```csharp
private bool _hasUnsavedChanges = true;

private void HookClosingConfirmation()
{
    AppWindow.Closing += AppWindow_Closing;
}

private async void AppWindow_Closing(
    AppWindow sender,
    AppWindowClosingEventArgs args)
{
    if (!_hasUnsavedChanges)
    {
        return;
    }

    // 먼저 닫기 동작을 취소합니다.
    args.Cancel = true;

    var dialog = new ContentDialog
    {
        Title = "변경 사항 저장",
        Content = "저장하지 않은 내용이 있습니다. 그대로 종료하시겠습니까?",
        PrimaryButtonText = "종료",
        CloseButtonText = "취소",
        DefaultButton = ContentDialogButton.Close,
        XamlRoot = this.Content.XamlRoot
    };

    var result = await dialog.ShowAsync();
    if (result == ContentDialogResult.Primary)
    {
        _hasUnsavedChanges = false;
        this.Close();
    }
}
```

> **참고**: `AppWindow.Closing`은 동기 이벤트이므로 `await` 이전에 반드시 `args.Cancel = true;`를 먼저 설정해야 합니다. 그렇지 않으면 대화상자가 뜨기도 전에 창이 닫혀 버립니다.

---

## 3.4 Win32 `HWND`가 필요한 경우

`AppWindow`가 대부분의 창 제어 기능을 제공하지만, 14장에서 배울 `FileOpenPicker` 연결(`InitializeWithWindow`)이나 일부 Win32 P/Invoke API 호출 시에는 여전히 `HWND` 핸들이 필요합니다. 이때는 `WinRT.Interop.WindowNative.GetWindowHandle`을 사용합니다.

```csharp
using System;
using WinRT.Interop;

IntPtr hwnd = WindowNative.GetWindowHandle(this);
```

그리고 역으로 `HWND`에서 `WindowId`나 `AppWindow`를 얻어야 할 때는 `Microsoft.UI.Win32Interop.GetWindowIdFromWindow(hwnd)`를 사용합니다.

```csharp
using Microsoft.UI;
using Microsoft.UI.Windowing;

WindowId windowId = Win32Interop.GetWindowIdFromWindow(hwnd);
AppWindow appWindow = AppWindow.GetFromWindowId(windowId);
```

---

## 3.5 커스텀 타이틀바(`ExtendsContentIntoTitleBar`)

최신 Windows 11 앱(엣지, 파일 탐색기, 터미널 등)은 상단 타이틀바 영역까지 앱의 Mica 배경과 콘텐츠를 확장하여 세련되고 넓은 화면을 제공합니다. WinUI 3에서는 **`ExtendsContentIntoTitleBar`**와 **`SetTitleBar`** 두 가지 API만으로 이를 손쉽게 구현할 수 있습니다.

### 1단계: XAML에서 타이틀바 영역 정의하기

타이틀바는 보통 높이 `32px`(또는 탭/검색창 포함 시 `48px`) 정도로 설계하고, 앱 아이콘·제목·상태 배지를 배치합니다.

```xml
<Window
    x:Class="HelloWinUI3.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="커스텀 타이틀바 앱">

    <Window.SystemBackdrop>
        <MicaBackdrop />
    </Window.SystemBackdrop>

    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="40" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>

        <!-- 드래그 가능한 커스텀 타이틀바 영역 -->
        <Grid
            x:Name="AppTitleBar"
            Grid.Row="0"
            Padding="16,0"
            VerticalAlignment="Stretch"
            Background="Transparent">
            <StackPanel Orientation="Horizontal" Spacing="10" VerticalAlignment="Center">
                <FontIcon Glyph="&#xE7C3;" FontSize="16" />
                <TextBlock
                    x:Name="TitleBarText"
                    Style="{StaticResource CaptionTextBlockStyle}"
                    Text="문서 워크벤치"
                    VerticalAlignment="Center" />
            </StackPanel>
        </Grid>

        <!-- 본문 영역 -->
        <Grid Grid.Row="1" Padding="24">
            <TextBlock
                Style="{StaticResource TitleTextBlockStyle}"
                Text="콘텐츠가 타이틀바와 자연스럽게 이어집니다." />
        </Grid>
    </Grid>
</Window>
```

### 2단계: 코드 비하인드에서 활성화 및 캡션 버튼 색상 맞추기

```csharp
using Microsoft.UI;
using Microsoft.UI.Windowing;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Media;

namespace HelloWinUI3;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
        SetupCustomTitleBar();
    }

    private void SetupCustomTitleBar()
    {
        if (!AppWindowTitleBar.IsCustomizationSupported())
        {
            return;
        }

        ExtendsContentIntoTitleBar = true;
        SetTitleBar(AppTitleBar);

        // 우측 최소화·최대화·닫기 버튼 배경을 투명하게 만들어 Mica와 어우러지게 합니다.
        var titleBar = AppWindow.TitleBar;
        titleBar.ButtonBackgroundColor = Colors.Transparent;
        titleBar.ButtonInactiveBackgroundColor = Colors.Transparent;

        // 창 활성/비활성 시 타이틀 텍스트 대비를 자연스럽게 조절합니다.
        this.Activated += (_, args) =>
        {
            bool isDeactivated = args.WindowActivationState == WindowActivationState.Deactivated;
            TitleBarText.Foreground = isDeactivated
                ? (Brush)Application.Current.Resources["TextFillColorDisabledBrush"]
                : (Brush)Application.Current.Resources["TextFillColorPrimaryBrush"];
        };
    }
}
```

### 커스텀 타이틀바 작성 시 자주 하는 실수

- **배경색 누락**: `AppTitleBar`에 `Background="Transparent"`가 없으면 드래그 히트 테스트가 정상 작동하지 않는 경우가 있습니다.
- **오른쪽 여백 무시**: 오른쪽 끝의 최소화·최대화·닫기 캡션 버튼 영역은 시스템이 그려 주므로, `titleBar.RightInset`만큼 우측 여백을 고려해야 타이틀바에 배치한 검색창이나 프로필 버튼이 겹치지 않습니다.
- **타이틀바 안에 버튼 배치**: `SetTitleBar(AppTitleBar)`로 지정된 영역 전체가 드래그 영역이 됩니다. 상호작용이 필요한 버튼이나 `AutoSuggestBox`는 `AppTitleBar` 밖의 형제 열에 두거나 `InputNonClientPointerSource`로 패스스루 영역을 지정해야 합니다.

---

## 요약

- WinUI 3 앱은 `App.xaml.cs`의 `OnLaunched`에서 시작되며, `MainWindow`를 생성한 뒤 반드시 `Activate()`를 호출해야 화면에 나타납니다.
- `Window`는 `Activated`, `SizeChanged`, `Closed` 생명주기 이벤트를 제공하며, `Closed` 시점에는 이미 닫기가 진행 완료되었으므로 종료 취소에는 사용할 수 없습니다.
- 창 크기·위치·아이콘·종료 확인(`AppWindow.Closing`)·프레젠터(`OverlappedPresenter`) 제어는 `Microsoft.UI.Windowing.AppWindow` API로 수행합니다.
- `ExtendsContentIntoTitleBar = true`와 `SetTitleBar(AppTitleBar)`를 조합하면 Windows 11의 Mica 배경과 자연스럽게 이어지는 커스텀 타이틀바를 구현할 수 있습니다.

---

## 연습문제

1. **생명주기 구분**: `Window.Closed` 이벤트와 `AppWindow.Closing` 이벤트의 차이를 설명하고, "저장하지 않은 문서를 보호하기 위한 종료 확인 창"에 어느 이벤트를 써야 하는지 이유를 적어 보세요.
2. **`AppWindow` API**: 현재 앱의 창 크기를 `960 x 640`으로 고정하고, 사용자가 최대화 버튼을 누르지 못하도록 비활성화하는 코드를 작성해 보세요.
3. **종료 확인 흐름**: `AppWindow.Closing` 핸들러에서 `await dialog.ShowAsync()`를 호출하기 **전**에 `args.Cancel = true;`를 먼저 작성해야 하는 이유를 설명해 보세요.
4. **커스텀 타이틀바 개선**: 3.5절의 `SetupCustomTitleBar()` 메서드에 `titleBar.PreferredHeightOption = TitleBarHeightOption.Tall;` 옵션을 적용하면 우측 캡션 버튼의 높이가 어떻게 변하는지 확인하고 정리해 보세요.
5. **`HWND` 변환**: `MainWindow` 인스턴스에서 Win32 `HWND`를 얻는 코드 한 줄과, 다시 그 `HWND`로부터 `AppWindow`를 복원하는 코드 두 줄을 작성해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. XAML 기초와 리소스 시스템 ▶](ch04-XAML기초와리소스시스템.md)
