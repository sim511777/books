# 4장. UWP XAML과 WinUI 2 기초

📖 [◀ 이전: 3장. 앱 생명주기와 활성화 모델](ch03-앱생명주기와활성화모델.md) | [목차](00-목차.md) | [다음: 5장. 적응형 레이아웃과 VisualStateManager ▶](ch05-적응형레이아웃과VisualStateManager.md)

---

UWP의 화면은 선언형 마크업 언어인 **XAML(eXtensible Application Markup Language)**과 C# 코드비하인드의 조합으로 구성됩니다. 여기에 **WinUI 2(`Microsoft.UI.Xaml`)** 라이브러리를 추가하면 OS 버전과 무관하게 Windows 11 스타일의 현대적인 컨트롤과 Fluent Design 스타일을 UWP 앱에 바로 적용할 수 있습니다.

이 장에서는 UWP XAML의 기본 구조와 WPF XAML과의 차이, `Page`와 `Frame`의 계층 관계, UWP의 핵심 무기인 **`x:Bind` 컴파일 바인딩**의 기초를 익힙니다. 이어서 WinUI 2를 프로젝트에 설치하고 `InfoBar`, `NumberBox`, `ProgressBar` 같은 현대 컨트롤을 활용하는 실전 예제를 함께 구현합니다.

---

## 4.1 UWP XAML의 구조와 네임스페이스

UWP XAML 파일의 상단에는 여러 XML 네임스페이스(`xmlns`)가 선언됩니다.

```xml
<Page
    x:Class="TaskQuickEntry.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:TaskQuickEntry"
    xmlns:muxc="using:Microsoft.UI.Xaml.Controls"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">
```

각 네임스페이스의 의미는 다음과 같습니다.

- **`xmlns="..."`**: 기본 XAML 네임스페이스입니다. `Page`, `Grid`, `Button`, `TextBox` 같은 UWP 기본 UI 컨트롤이 여기에 속합니다.
- **`xmlns:x="..."`**: `x:Class`, `x:Name`, `x:Bind`, `x:Key` 같은 XAML 언어 지시어를 제공합니다.
- **`xmlns:local="using:..."`**: 현재 프로젝트의 C# 네임스페이스입니다. WPF의 `clr-namespace:` 대신 UWP는 `using:` 문법을 사용합니다.
- **`xmlns:muxc="using:Microsoft.UI.Xaml.Controls"`**: WinUI 2 컨트롤을 구분할 때 관례적으로 사용하는 접두사입니다.
- **`mc:Ignorable="d"`**: 디자인 타임 전용 속성(`d:`)을 런타임 컴파일 시 무시하도록 지정합니다.

### WPF XAML과 UWP XAML의 주요 차이

WPF 경험이 있는 개발자라면 아래 차이점을 먼저 기억해 두면 혼동을 크게 줄일 수 있습니다.

| 항목 | WPF XAML | UWP XAML |
| --- | --- | --- |
| **루트 네임스페이스** | `System.Windows.*` | `Windows.UI.Xaml.*` |
| **사용자 네임스페이스 참조** | `clr-namespace:MyApp` | `using:MyApp` |
| **기본 창 단위** | `Window` | `Page` (`Frame` 안에서 표시) |
| **주요 바인딩** | `{Binding}` | `{x:Bind}` (컴파일 타임) + `{Binding}` |
| **동적 테마 리소스** | `{DynamicResource}` | `{ThemeResource}` |
| **레이아웃 간격 속성** | Margin 위주 | `StackPanel`/`Grid`에서 `Spacing`, `RowSpacing`, `ColumnSpacing` 지원 |

---

## 4.2 `Page`와 `Frame`: UWP 화면의 기본 단위

WPF 앱은 보통 여러 `Window`를 직접 열어 화면을 구성하지만, UWP 앱은 기본적으로 **하나의 `Window` → 하나의 `Frame` → 여러 `Page`** 계층으로 동작합니다.

```text
Window.Current
  └── Content: Frame (페이지 이동 및 뒤로 가기 스택 관리)
        └── Content: Page (예: MainPage, SettingsPage)
              └── Grid / StackPanel / Controls ...
```

### `Page`의 주요 이벤트와 메서드

화면이 열리고 닫힐 때 `Page`에서는 다음 생명주기 지점을 자주 사용합니다.

| 메서드 / 이벤트 | 호출 시점 | 주요 용도 |
| --- | --- | --- |
| 생성자 (`MainPage()`) | 페이지 인스턴스 생성 시 | `InitializeComponent()`, 기본 초기화 |
| `OnNavigatedTo` | `Frame.Navigate()`로 페이지에 진입할 때 | 전달받은 `e.Parameter` 처리 |
| `Loaded` | UI 요소가 시각 트리에 완전히 배치된 직후 | 포커스 설정, 애니메이션 시작, 비동기 초기 데이터 로드 |
| `OnNavigatedFrom` | 다른 페이지로 이동해 나갈 때 | 작성 중 임시 상태 보존 |
| `Unloaded` | 시각 트리에서 제거될 때 | 전역 이벤트 구독 해제(메모리 누수 방지) |

### 페이지 캐싱(`NavigationCacheMode`)

기본적으로 `Frame.Navigate`로 다른 페이지에 다녀오면 이전 페이지 인스턴스가 새로 생성됩니다. 스크롤 위치나 입력 상태를 유지하고 싶다면 페이지 생성자나 XAML에 캐시 모드를 지정합니다.

```xml
<Page
    x:Class="TaskQuickEntry.MainPage"
    NavigationCacheMode="Required"
    ...>
```

다만 캐시된 페이지는 메모리에 계속 남아 있으므로 대용량 이미지를 다루는 페이지에는 `NavigationCacheMode="Disabled"`(기본값)를 유지하는 것이 좋습니다.

---

## 4.3 `x:Bind` 컴파일 바인딩 기초

UWP의 **`{x:Bind}`**는 XAML 컴파일 시점에 C# 코드를 직접 생성하는 바인딩 문법입니다. WPF의 `{Binding}`이 런타임 리플렉션을 사용하는 것과 달리 속도가 훨씬 빠르고, 속성 이름에 오타가 있으면 **컴파일 오류**로 즉시 잡아줍니다.

| 비교 항목 | `{Binding}` | `{x:Bind}` |
| --- | --- | --- |
| **검증 시점** | 런타임 (오타 시 조용히 실패) | **컴파일 타임** (오타 시 빌드 오류) |
| **바인딩 기준 객체** | `DataContext` | **코드비하인드 클래스**(`this`, 예: `MainPage`) |
| **기본 Mode** | `OneWay` | **`OneTime`** (핵심 주의 사항) |
| **성능** | 리플렉션 오버헤드 있음 | 정적 생성 코드 호출로 매우 빠름 |

> **가장 흔한 실수**: `{x:Bind}`의 기본 모드는 `OneTime`입니다. ViewModel이나 페이지의 속성 값이 바뀔 때 UI가 자동으로 갱신되지 않는다면 **① `Mode=OneWay` (또는 `Mode=TwoWay`)를 명시했는지**, **② `INotifyPropertyChanged`를 구현하고 `PropertyChanged` 이벤트를 발생시켰는지** 두 가지를 반드시 확인하세요.

### 간단한 `x:Bind` 동작 예제

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;
using Windows.UI.Xaml.Controls;

public sealed partial class GreetingPage : Page, INotifyPropertyChanged
{
    private string _userName = "개발자";

    public string UserName
    {
        get => _userName;
        set
        {
            if (_userName != value)
            {
                _userName = value;
                OnPropertyChanged();
                OnPropertyChanged(nameof(GreetingMessage));
            }
        }
    }

    public string GreetingMessage => $"안녕하세요, {UserName}님!";

    public event PropertyChangedEventHandler PropertyChanged;

    public GreetingPage()
    {
        this.InitializeComponent();
    }

    private void OnPropertyChanged([CallerMemberName] string propertyName = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

```xml
<StackPanel Padding="24" Spacing="12">
    <TextBox Header="이름 입력"
             Text="{x:Bind UserName, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
    <TextBlock Text="{x:Bind GreetingMessage, Mode=OneWay}"
               FontSize="20"
               FontWeight="SemiBold" />
</StackPanel>
```

`UpdateSourceTrigger=PropertyChanged`를 지정하면 사용자가 `TextBox`에서 포커스를 옮기지 않아도 키보드를 입력할 때마다 `UserName`과 `GreetingMessage`가 즉시 갱신됩니다. (`x:Bind`의 심화 기능인 함수 바인딩과 이벤트 바인딩은 9장에서 자세히 다룹니다.)

---

## 4.4 WinUI 2(`Microsoft.UI.Xaml`)란 무엇이며 왜 필요한가

초기 UWP 컨트롤은 Windows 10 OS 자체에 내장되어 있었습니다. 이 구조 때문에 새로운 컨트롤이나 디자인 개선 사항을 배포하려면 사용자가 Windows 10 메이저 업데이트를 설치할 때까지 기다려야 했습니다.

**WinUI 2**는 이 문제를 해결하기 위해 최신 UWP 컨트롤(`NavigationView`, `InfoBar`, `TeachingTip`, `NumberBox`, `ItemsRepeater` 등)과 Windows 11 스타일 템플릿을 **NuGet 패키지(`Microsoft.UI.Xaml`)**로 분리한 라이브러리입니다.

| 구분 | WinUI 2 | WinUI 3 |
| --- | --- | --- |
| **대상 앱 플랫폼** | **UWP** | Windows App SDK 데스크톱(Win32) |
| **NuGet 패키지** | `Microsoft.UI.Xaml` | `Microsoft.WindowsAppSDK` |
| **렌더링 엔진** | OS 내장 `Windows.UI.Xaml` 위에서 동작 | 독립 배포되는 `Microsoft.UI.Xaml` |
| **신규 프로젝트 권장 여부** | 기존 UWP 앱 개선·유지보수용 | **신규 Windows 앱 공식 권장** |

> **참고**: 신규 Windows 데스크톱 프로젝트를 시작할 때는 WinUI 3(Windows App SDK)를 선택하는 것이 권장됩니다. 하지만 기존 UWP 앱을 유지보수하거나 Xbox/HoloLens 앱을 개발할 때는 WinUI 2를 적용하는 것만으로 UI 품질과 개발 생산성을 크게 높일 수 있습니다.

---

## 4.5 프로젝트에 WinUI 2 설치 및 설정하기

WinUI 2를 UWP 프로젝트에 적용하는 과정은 세 단계입니다.

### 1. NuGet 패키지 설치

Visual Studio에서 프로젝트 우클릭 → **NuGet 패키지 관리(Manage NuGet Packages)** → **찾아보기(Browse)** 탭에서 **`Microsoft.UI.Xaml`**을 검색하고 최신 안정 버전(2.8.x 계열)을 설치합니다.

### 2. `App.xaml`에 `XamlControlsResources` 등록

설치가 끝나면 `App.xaml`에 WinUI 2 컨트롤의 스타일과 테마 리소스를 반드시 등록해야 합니다.

```xml
<Application
    x:Class="TaskQuickEntry.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:muxc="using:Microsoft.UI.Xaml.Controls">

    <Application.Resources>
        <muxc:XamlControlsResources>
            <muxc:XamlControlsResources.MergedDictionaries>
                <!-- 사용자 정의 리소스 사전이 있다면 여기에 배치 -->
            </muxc:XamlControlsResources.MergedDictionaries>
        </muxc:XamlControlsResources>
    </Application.Resources>
</Application>
```

이 단계를 빠뜨리면 앱이 실행되자마자 `InfoBar`나 `NumberBox`의 스타일을 찾지 못해 런타임 XAML 예외가 발생합니다.

### 3. 사용할 페이지에 `muxc` 네임스페이스 선언

WinUI 2가 제공하는 컨트롤은 `xmlns:muxc="using:Microsoft.UI.Xaml.Controls"` 접두사로 호출해 OS 기본 컨트롤과 명확하게 구분합니다. (예: `muxc:InfoBar`, `muxc:NumberBox`, `muxc:ProgressBar`)

---

## 4.6 실전 예제: WinUI 2 컨트롤과 `x:Bind`로 만드는 작업 등록 페이지

이제 WinUI 2의 `InfoBar`, `NumberBox`, `ProgressBar`와 `x:Bind` 컴파일 바인딩을 조합해 "빠른 작업 등록" 화면을 완성해 보겠습니다.

### `MainPage.xaml`

```xml
<Page
    x:Class="TaskQuickEntry.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:muxc="using:Microsoft.UI.Xaml.Controls"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

    <ScrollViewer Padding="24">
        <StackPanel MaxWidth="560" Spacing="16">
            <TextBlock Text="빠른 작업 등록 (WinUI 2 + x:Bind)"
                       Style="{ThemeResource TitleTextBlockStyle}" />

            <muxc:InfoBar IsOpen="{x:Bind IsBannerOpen, Mode=TwoWay}"
                          Severity="{x:Bind BannerSeverity, Mode=OneWay}"
                          Title="{x:Bind BannerTitle, Mode=OneWay}"
                          Message="{x:Bind BannerMessage, Mode=OneWay}"
                          IsClosable="True" />

            <TextBox Header="작업 제목"
                     PlaceholderText="예: 주간 보고서 초안 작성"
                     Text="{x:Bind TaskTitle, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

            <muxc:NumberBox Header="예상 소요 시간 (분)"
                            Value="{x:Bind EstimatedMinutes, Mode=TwoWay}"
                            Minimum="5"
                            Maximum="480"
                            SmallChange="5"
                            LargeChange="30"
                            SpinButtonPlacementMode="Inline" />

            <StackPanel Spacing="6">
                <TextBlock Text="{x:Bind SummaryText, Mode=OneWay}"
                           Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                <muxc:ProgressBar Value="{x:Bind TimeRatioPercent, Mode=OneWay}"
                                  Maximum="100" />
            </StackPanel>

            <StackPanel Orientation="Horizontal" Spacing="12">
                <Button Content="작업 등록"
                        Style="{ThemeResource AccentButtonStyle}"
                        Click="SubmitButton_Click" />
                <Button Content="입력 초기화"
                        Click="ResetButton_Click" />
            </StackPanel>
        </StackPanel>
    </ScrollViewer>
</Page>
```

### `MainPage.xaml.cs`

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;
using Microsoft.UI.Xaml.Controls;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace TaskQuickEntry
{
    public sealed partial class MainPage : Page, INotifyPropertyChanged
    {
        private string _taskTitle = string.Empty;
        private double _estimatedMinutes = 30;
        private bool _isBannerOpen;
        private InfoBarSeverity _bannerSeverity = InfoBarSeverity.Informational;
        private string _bannerTitle = string.Empty;
        private string _bannerMessage = string.Empty;

        public event PropertyChangedEventHandler PropertyChanged;

        public string TaskTitle
        {
            get => _taskTitle;
            set
            {
                if (_taskTitle != value)
                {
                    _taskTitle = value;
                    OnPropertyChanged();
                    OnPropertyChanged(nameof(SummaryText));
                }
            }
        }

        public double EstimatedMinutes
        {
            get => _estimatedMinutes;
            set
            {
                double safeValue = double.IsNaN(value) ? 5 : value;
                if (_estimatedMinutes != safeValue)
                {
                    _estimatedMinutes = safeValue;
                    OnPropertyChanged();
                    OnPropertyChanged(nameof(SummaryText));
                    OnPropertyChanged(nameof(TimeRatioPercent));
                }
            }
        }

        public bool IsBannerOpen
        {
            get => _isBannerOpen;
            set { _isBannerOpen = value; OnPropertyChanged(); }
        }

        public InfoBarSeverity BannerSeverity
        {
            get => _bannerSeverity;
            set { _bannerSeverity = value; OnPropertyChanged(); }
        }

        public string BannerTitle
        {
            get => _bannerTitle;
            set { _bannerTitle = value; OnPropertyChanged(); }
        }

        public string BannerMessage
        {
            get => _bannerMessage;
            set { _bannerMessage = value; OnPropertyChanged(); }
        }

        public string SummaryText =>
            $"하루 8시간(480분) 중 {EstimatedMinutes:F0}분 배정 ({TimeRatioPercent:F0}%)";

        public double TimeRatioPercent => (EstimatedMinutes / 480.0) * 100.0;

        public MainPage()
        {
            this.InitializeComponent();
        }

        private void SubmitButton_Click(object sender, RoutedEventArgs e)
        {
            if (string.IsNullOrWhiteSpace(TaskTitle))
            {
                ShowBanner(InfoBarSeverity.Warning, "입력 확인", "작업 제목을 입력해 주세요.");
                return;
            }

            ShowBanner(
                InfoBarSeverity.Success,
                "등록 완료",
                $"'{TaskTitle.Trim()}' ({EstimatedMinutes:F0}분) 작업이 등록되었습니다.");
        }

        private void ResetButton_Click(object sender, RoutedEventArgs e)
        {
            TaskTitle = string.Empty;
            EstimatedMinutes = 30;
            IsBannerOpen = false;
        }

        private void ShowBanner(InfoBarSeverity severity, string title, string message)
        {
            BannerSeverity = severity;
            BannerTitle = title;
            BannerMessage = message;
            IsBannerOpen = true;
        }

        private void OnPropertyChanged([CallerMemberName] string propertyName = null)
            => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

이 예제에서 주목할 실무 팁이 있습니다.

- `muxc:NumberBox`에서 사용자가 값을 완전히 지우면 `Value`가 `double.NaN`으로 전달됩니다. setter에서 `double.IsNaN(value)` 방어 코드를 넣어 UI 계산식이 깨지지 않도록 처리했습니다.
- `AccentButtonStyle`은 `XamlControlsResources`에 의해 자동으로 Windows 11 스타일의 강조 버튼으로 렌더링됩니다.
- `x:Bind` 덕분에 모든 속성 이름과 타입(`InfoBarSeverity`, `double`, `bool`, `string`)이 컴파일 시점에 검증됩니다.

---

## 요약

- UWP XAML은 `Windows.UI.Xaml` 네임스페이스와 `using:` 참조 문법을 사용하며, 화면은 기본적으로 `Window` → `Frame` → `Page` 구조로 구성됩니다.
- `{x:Bind}`는 컴파일 타임에 타입 검증과 코드 생성을 수행해 `{Binding}`보다 안전하고 빠릅니다. **기본 모드가 `OneTime`**이므로 값 변화를 반영하려면 `Mode=OneWay`/`TwoWay`와 `INotifyPropertyChanged`가 필요합니다.
- WinUI 2(`Microsoft.UI.Xaml`)는 OS와 분리된 UWP 최신 컨트롤 라이브러리로, `App.xaml`에 `XamlControlsResources`를 반드시 등록해야 합니다.
- 신규 Windows 데스크톱 앱은 WinUI 3(Windows App SDK)가 권장되지만, WinUI 2 기반의 UWP XAML 지식은 WinUI 3에서도 거의 그대로 이어집니다.

---

## 연습문제

1. UWP XAML의 `{x:Bind}`가 기존 `{Binding}`과 비교해 갖는 장점 2가지와, 기본 `Mode` 때문에 초보자가 자주 겪는 함정 1가지를 설명하세요.
2. WPF의 `clr-namespace:` 문법과 `DynamicResource`는 UWP XAML에서 각각 어떤 문법으로 대응되는지 작성하세요.
3. `Microsoft.UI.Xaml`(WinUI 2) NuGet 패키지를 설치한 직후 `App.xaml`에서 `XamlControlsResources`를 등록하지 않으면 어떤 현상이 발생하는지 설명하세요.
4. 본문 4.6절 예제에서 `muxc:NumberBox`의 `Value` setter에 `double.IsNaN(value)` 검사를 넣은 이유를 설명하세요.
5. 4.6절의 작업 등록 페이지에 "중요 작업" `ToggleSwitch`를 추가하고, `IsOn` 속성을 `x:Bind Mode=TwoWay`로 연결해 등록 완료 `InfoBar` 메시지에 `[중요]` 태그가 붙도록 기능을 확장해 보세요.

---

📖 [◀ 이전: 3장. 앱 생명주기와 활성화 모델](ch03-앱생명주기와활성화모델.md) | [목차](00-목차.md) | [다음: 5장. 적응형 레이아웃과 VisualStateManager ▶](ch05-적응형레이아웃과VisualStateManager.md)
