# 1장. WinUI 3와 Windows App SDK란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Windows 데스크톱 애플리케이션 생태계는 지난 20여 년간 Win32, Windows Forms, WPF, UWP를 거치며 꾸준히 진화해 왔습니다. 그러나 각 기술은 장단점이 뚜렷했습니다. Win32와 WPF는 강력한 시스템 접근 권한을 가지지만 최신 Windows 11 디자인 언어(Fluent Design)를 기본으로 제공하지 못했고, UWP는 현대적인 UI와 터치·애니메이션 경험을 제공했지만 엄격한 샌드박스(AppContainer) 제약 때문에 데스크톱 실무 앱에 적용하기 까다로웠습니다.

**WinUI 3**와 **Windows App SDK**는 바로 이 오랜 간극을 해소하기 위해 Microsoft가 설계한 최신 Windows 네이티브 앱 플랫폼입니다. 이 장에서는 WinUI 3와 Windows App SDK의 정확한 관계를 파악하고, WinUI 2와의 차이점, 그리고 WPF·UWP·Avalonia 같은 다른 UI 프레임워크와의 비교를 통해 어떤 상황에서 WinUI 3를 선택해야 하는지 명확한 기준을 세워 보겠습니다.

---

## 1.1 Win32와 UWP의 결합: 왜 Windows App SDK가 등장했는가

과거에는 Windows 데스크톱 앱을 만들 때 "강력한 기능(Win32)"과 "아름다운 최신 UI(UWP)" 중 하나를 선택해야 했습니다. Windows App SDK(구 Project Reunion)는 이 둘을 통합하여 **OS 버전과 독립적으로 최신 UI와 시스템 API를 제공하는 단일 SDK**입니다.

### 기존 모델의 한계

- **OS 종속적 UI 업데이트**: UWP의 UI 프레임워크(`Windows.UI.Xaml`)는 Windows 운영체제에 내장되어 있어, 새로운 컨트롤이나 버그 수정이 필요해도 사용자가 Windows를 업데이트하기 전에는 적용하기 어려웠습니다.
- **샌드박스 제약**: UWP 앱은 AppContainer 안에서 실행되므로 임의의 파일 경로에 접근하거나, 다른 프로세스를 실행하거나, 레지스트리를 읽는 데 제한이 많았습니다.
- **WPF/WinForms의 현대화 부담**: 기존 .NET 데스크톱 앱은 Windows 11의 Mica 재질, 둥근 모서리, 부드러운 `Composition` 애니메이션, 최신 컨트롤 스타일을 일관되게 구현하기 위해 별도의 서드파티 라이브러리나 복잡한 커스텀 템플릿이 필요했습니다.

### Windows App SDK가 제시하는 해법

Windows App SDK는 NuGet 패키지(`Microsoft.WindowsAppSDK`) 형태로 배포됩니다. 따라서 OS 업그레이드를 기다리지 않고도 최신 Windows App SDK 버전을 프로젝트에 참조하기만 하면 Windows 10(1809 이상)과 Windows 11에서 일관된 UI와 앱 수명 주기 API를 사용할 수 있습니다. 동시에 앱은 **일반 Win32 데스크톱 프로세스**로 실행되므로 파일 시스템, 네트워크, 레지스트리, 네이티브 DLL 호출 등 전체 데스크톱 권한을 그대로 활용할 수 있습니다.

> **참고**: Windows App SDK는 "UWP를 Win32로 대체하는 기술"이 아니라, UWP가 검증해 낸 현대적 XAML UI·렌더링·앱 서비스 장점을 Win32 실행 모델 위에 그대로 올려놓은 결합체입니다.

---

## 1.2 WinUI 3와 Windows App SDK 아키텍처

입문자가 가장 자주 혼동하는 개념이 **WinUI 3**와 **Windows App SDK**의 구분입니다. 간단히 말해 Windows App SDK는 전체 플랫폼 패키지이고, WinUI 3는 그 안에 포함된 **네이티브 UI 프레임워크**입니다.

![WinUI 3와 Windows App SDK 아키텍처](images/ch01-wasdk-architecture.svg)

위 아키텍처 다이어그램의 각 계층은 다음과 같은 역할을 담당합니다.

### 최상단: 애플리케이션 계층

개발자가 작성하는 C# / .NET 8 이상 기반의 애플리케이션 코드가 위치합니다. XAML로 선언한 UI, `x:Bind` 컴파일 바인딩, MVVM 패턴(`CommunityToolkit.Mvvm`) 등이 모두 이 계층에 속합니다. 배포 방식으로는 **Packaged(MSIX)**와 **Unpackaged(일반 실행 파일)**를 모두 선택할 수 있습니다.

### 중간 계층: Windows App SDK의 세 가지 축

Windows App SDK는 애플리케이션과 운영체제 사이에서 크게 세 가지 핵심 영역을 제공합니다.

1. **WinUI 3 (`Microsoft.UI.Xaml`)**: 버튼, `NavigationView`, `DataGrid` 계열 컨트롤, Fluent Design 스타일, Mica/Acrylic 백드롭, DirectX 기반 렌더링 등 사용자 인터페이스 전반을 담당합니다.
2. **Windowing & Lifecycle (`Microsoft.UI.Windowing`, `Microsoft.UI.Dispatching`)**: 창 크기·위치·타이틀바·전체 화면 등을 제어하는 `AppWindow` API, UI 스레드와 백그라운드 스레드 간 작업을 조율하는 `DispatcherQueue`, 앱 인스턴싱 및 활성화(Activation) 수명 주기를 제공합니다.
3. **App Services**: Windows 토스트 알림을 보내는 `AppNotificationManager`, 최신 Chromium 기반 웹 뷰인 `WebView2`, 푸시 알림, 배포 관리 등 OS 통합 서비스를 제공합니다.

### 최하단: Windows 10 / 11 OS 계층

Windows App SDK의 모든 구성 요소는 결국 Windows OS의 Win32 API, DirectX / Windows Composition 엔진, 그리고 전체 데스크톱 권한 위에서 동작합니다. 덕분에 별도의 브라우저 엔진이나 가상 DOM을 끼워 넣는 하이브리드 프레임워크와 달리 메모리 효율이 높고 네이티브 렌더링 성능을 발휘합니다.

---

## 1.3 WinUI 2와 WinUI 3의 결정적 차이

이름이 비슷해서 혼동하기 쉽지만, **WinUI 2**와 **WinUI 3**는 대상 플랫폼과 네임스페이스부터 완전히 다릅니다.

| 구분 | WinUI 2 | WinUI 3 |
|---|---|---|
| **대상 앱 모델** | UWP 전용 (AppContainer) | Windows App SDK (Win32 데스크톱) |
| **네임스페이스** | `Windows.UI.Xaml.*` (컨트롤 일부는 `Microsoft.UI.Xaml.Controls`) | 전면 `Microsoft.UI.Xaml.*` |
| **OS 결합도** | XAML 코어는 OS 내장, 일부 컨트롤만 NuGet | XAML 코어와 컨트롤 전체가 OS와 분리(NuGet) |
| **권한 모델** | 샌드박스(기능 선언/권한 필요) | 전체 데스크톱 권한(Full Trust) |
| **배포 방식** | MSIX 필수 | MSIX(Packaged) 또는 Unpackaged 선택 가능 |
| **신규 기능 투자** | 유지보수 중심 | Microsoft의 적극적 기능 개발 대상 |

### 네임스페이스 변화에 주목하기

UWP나 WinUI 2 코드를 WinUI 3로 옮길 때 가장 먼저 마주치는 컴파일 오류가 네임스페이스 차이입니다. 아래 예시는 같은 `Button`과 `Window`를 다루지만, 사용하는 `using` 지시문이 완전히 다름을 보여 줍니다.

```csharp
// [UWP / WinUI 2] OS 내장 Windows.UI.Xaml 네임스페이스 사용
// using Windows.UI.Xaml;
// using Windows.UI.Xaml.Controls;

// [WinUI 3 / Windows App SDK] 모든 UI 타입이 Microsoft.UI.Xaml로 이동
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;

namespace HelloWinUI3;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
        Title = "WinUI 3 데스크톱 앱";
    }

    private void OnActionClick(object sender, RoutedEventArgs e)
    {
        if (sender is Button button)
        {
            button.Content = "클릭 완료!";
        }
    }
}
```

XAML 파일에서도 기본 XML 네임스페이스 주소가 `http://schemas.microsoft.com/winfx/2006/xaml/presentation`으로 동일해 보이지만, 내부적으로는 `Microsoft.UI.Xaml` 어셈블리에 매핑됩니다. 특히 WPF와 달리 `ContentDialog`, `NavigationView`, `InfoBar`, `TeachingTip` 같은 최신 Fluent 컨트롤을 별도 라이브러리 없이 기본으로 사용할 수 있습니다.

> **참고**: 인터넷에서 WinUI 관련 예제를 검색할 때 `Windows.UI.Xaml`이 보인다면 이는 UWP/WinUI 2용 코드입니다. WinUI 3 프로젝트에 그대로 붙여 넣으면 컴파일되지 않으므로 반드시 `Microsoft.UI.Xaml` 기준으로 변환해야 합니다.

---

## 1.4 WPF, UWP, Avalonia, .NET MAUI와의 비교

신규 프로젝트를 시작할 때 "왜 WinUI 3인가?"라는 질문에 답하려면 주요 대안들과 객관적으로 비교해 보아야 합니다.

| 비교 항목 | WinUI 3 | WPF | UWP | Avalonia | .NET MAUI |
|---|---|---|---|---|---|
| **지원 플랫폼** | Windows 10/11 | Windows | Windows 10/11 | 크로스 플랫폼 | 크로스 플랫폼 |
| **UI 렌더링** | 네이티브 DirectX / Composition | DirectX 9 기반 | 네이티브 DirectX | Skia 자체 렌더링 | 플랫폼별 네이티브 매핑(Windows는 WinUI 3) |
| **Fluent Design** | 기본 내장(Mica/Acrylic) | 별도 라이브러리 필요 | 기본 내장 | 커뮤니티 테마 | Windows에서 제한적 |
| **데이터 바인딩** | `x:Bind`(컴파일 타임) + `Binding` | `Binding`(런타임) | `x:Bind` + `Binding` | 컴파일 바인딩 지원 | 컴파일 바인딩 지원 |
| **생태계 성숙도** | 빠르게 성장 중 | 매우 성숙 | 레거시화 진행 | 활발한 오픈소스 | 모바일 중심 성장 |
| **시스템 접근** | Full Trust (제한 없음) | Full Trust | 샌드박스 제한 | Full Trust | 플랫폼별 권한 |

### 기술 선택 가이드라인

- **WinUI 3를 선택해야 하는 경우**: Windows 10/11 전용으로 최신 Fluent Design(Mica, 둥근 창, 부드러운 전환 효과)을 갖춘 고성능 네이티브 앱을 새로 구축할 때 가장 적합합니다. Microsoft의 공식 Windows 앱(메모장, 파일 탐색기, 설정, PowerToys 일부 등)도 WinUI 3 방향으로 수렴하고 있습니다.
- **WPF를 유지하거나 선택해야 하는 경우**: 이미 방대한 WPF 자산과 상용 컨트롤(DevExpress, Telerik 등)에 크게 의존하고 있거나, Windows 7/8 같은 구버전 OS를 지원해야 하는 경우입니다.
- **Avalonia를 선택해야 하는 경우**: 동일한 데스크톱 UI 코드베이스를 Windows뿐만 아니라 macOS와 Linux에도 픽셀 단위로 일관되게 배포해야 하는 경우입니다.
- **.NET MAUI를 선택해야 하는 경우**: Android와 iOS 모바일 앱이 핵심 타깃이며 Windows 데스크톱을 함께 지원하려는 경우입니다. (실제로 .NET MAUI의 Windows 백엔드 자체가 WinUI 3를 사용합니다.)

---

## 1.5 실제 WinUI 3 코드로 맛보는 철학

이 책의 2장부터 본격적으로 프로젝트를 생성하겠지만, 먼저 WinUI 3 앱이 어떻게 선언되고 동작하는지 아주 작은 XAML/C# 조각으로 전체 인상을 잡아 보겠습니다.

```xml
<!-- MainWindow.xaml: WinUI 3의 간결한 선언형 UI 예시 -->
<Window
    x:Class="QuickTour.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="WinUI 3 시작하기">

    <Window.SystemBackdrop>
        <MicaBackdrop />
    </Window.SystemBackdrop>

    <Grid Padding="32" RowSpacing="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>

        <TextBlock
            Grid.Row="0"
            Style="{StaticResource TitleTextBlockStyle}"
            Text="안녕하세요, WinUI 3!" />

        <StackPanel Grid.Row="1" Orientation="Horizontal" Spacing="12">
            <Button
                x:Name="GreetButton"
                Style="{StaticResource AccentButtonStyle}"
                Content="인사하기"
                Click="GreetButton_Click" />
            <TextBlock
                x:Name="StatusText"
                VerticalAlignment="Center"
                Text="버튼을 눌러 상태를 변경해 보세요." />
        </StackPanel>
    </Grid>
</Window>
```

이 짧은 코드만으로도 WinUI 3의 세 가지 핵심 강점이 드러납니다.

1. **선언적 Mica 재질 적용**: `<Window.SystemBackdrop><MicaBackdrop /></Window.SystemBackdrop>` 세 줄만으로 Windows 11 바탕화면 색상을 은은하게 투영하는 네이티브 창 배경이 완성됩니다.
2. **표준 타이포그래피와 악센트 스타일**: `TitleTextBlockStyle`, `AccentButtonStyle` 같은 기본 리소스 덕분에 사용자가 설정한 Windows 테마 색상과 라이트·다크 모드를 자동으로 따릅니다.
3. **명확한 간격 속성(`RowSpacing`, `Spacing`)**: 과거 WPF에서 각 자식 요소마다 일일이 `Margin`을 주던 번거로움이 크게 줄었습니다.

이제 대응하는 C# 코드 비하인드에서 현재 실행 중인 OS와 프로세스 환경을 확인하는 간단한 핸들러를 살펴봅시다. Win32 기반이므로 `System.Environment`나 파일 시스템 API를 제약 없이 곧바로 호출할 수 있습니다.

```csharp
// MainWindow.xaml.cs
using System;
using Microsoft.UI.Xaml;

namespace QuickTour;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
    }

    private void GreetButton_Click(object sender, RoutedEventArgs e)
    {
        var osVersion = Environment.OSVersion.VersionString;
        var machine = Environment.MachineName;
        StatusText.Text = $"{machine} ({osVersion})에서 실행 중입니다.";
    }
}
```

이 코드를 실행하면 샌드박스 차단이나 복잡한 브리지 없이도 즉시 머신 이름과 OS 버전이 화면에 표시됩니다.

---

## 1.6 Windows App SDK 릴리스 채널과 OS 호환성 관리

Windows App SDK는 OS와 분리되어 빠르게 발전하기 때문에, 프로젝트가 어떤 릴리스 채널을 따르는지 이해하는 것이 실무에서 매우 중요합니다.

| 릴리스 채널 | 목적 | 권장 사용 시점 |
|---|---|---|
| **Stable (안정)** | 충분한 검증을 거친 공식 프로덕션 버전 | 모든 실제 배포 앱의 기본 선택 |
| **Preview (미리 보기)** | 다음 안정 버전에 포함될 신규 API 사전 체험 | 내부 검증, 기능 평가 |
| **Experimental (실험적)** | 설계가 바뀔 수 있는 초기 기능 테스트 | 연구·프로토타입 전용 |

또한 Windows 10(1809)과 Windows 11을 동시에 지원하는 앱에서는, 특정 최신 기능(예: `MicaController` 또는 최신 타이틀바 커스터마이징)을 호출하기 전에 **런타임 지원 여부**를 확인하는 방어 코드를 작성하는 것이 좋습니다.

```csharp
using Microsoft.UI.Composition.SystemBackdrops;
using Microsoft.UI.Windowing;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Media;

namespace QuickTour;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
        ApplyAdaptiveBackdrop();
    }

    private void ApplyAdaptiveBackdrop()
    {
        // Windows 11 이상 등 Mica를 지원하는 환경에서만 적용
        if (MicaController.IsSupported())
        {
            SystemBackdrop = new MicaBackdrop();
        }
        else if (DesktopAcrylicController.IsSupported())
        {
            SystemBackdrop = new DesktopAcrylicBackdrop();
        }

        // 타이틀바 커스터마이징 지원 여부도 안전하게 검사
        if (AppWindowTitleBar.IsCustomizationSupported())
        {
            ExtendsContentIntoTitleBar = true;
        }
    }
}
```

이처럼 `IsSupported()` / `IsCustomizationSupported()` 같은 런타임 가드를 두면, 구버전 Windows 10 사용자에게는 안전한 폴백(Fallback) UI를 제공하고 최신 Windows 11 사용자에게는 완벽한 Mica 경험을 제공할 수 있습니다.

---

## 1.7 WinUI 3의 핵심 개념 미리 보기

본격적인 실습에 앞서, 앞으로 책 전반에서 반복해서 등장할 다섯 가지 핵심 용어를 간단히 정리해 두겠습니다.

- **MSIX 패키징 vs Unpackaged**: MSIX는 Windows Store와 엔터프라이즈 배포에 최적화된 모던 패키지 포맷이며, Unpackaged는 기존 `.exe` 배포 방식과 유사합니다. 2장에서 두 방식의 `.csproj` 설정과 차이를 자세히 다룹니다.
- **`AppWindow`**: Win32 `HWND` 핸들과 밀접하게 연결된 창 제어 API입니다. 창 크기, 위치, 아이콘, 커스텀 타이틀바(`ExtendsContentIntoTitleBar`)를 제어할 때 사용합니다.
- **`x:Bind` 컴파일 바인딩**: 기존 WPF의 리플렉션 기반 `Binding`과 달리 컴파일 타임에 타입을 검증하고 C# 코드로 생성되어 훨씬 빠르고 안전합니다.
- **`DispatcherQueue`**: WinUI 3에서 백그라운드 스레드 작업을 UI 스레드로 안전하게 마샬링하는 객체입니다(UWP의 `CoreDispatcher` 및 WPF의 `Dispatcher` 역할).
- **`InitializeWithWindow`**: `FileOpenPicker` 같은 일부 WinRT API가 데스크톱 창(Win32 `HWND`)과 연결되도록 핸들을 주입하는 필수 패턴입니다.

---

## 1.8 전환 시 흔히 겪는 오해와 주의점

WPF나 UWP 경험자가 WinUI 3로 처음 넘어올 때 다음 사항을 미리 알고 있으면 시행착오를 크게 줄일 수 있습니다.

1. **"WinUI 3는 디자인 타임 디자이너가 필수다?"**: 현재 WinUI 3는 WPF 같은 정적 드래그 앤 드롭 디자이너 대신 **XAML 핫 리로드(Hot Reload)**와 **라이브 비주얼 트리(Live Visual Tree)** 중심의 워크플로를 권장합니다. 앱을 실행한 상태에서 XAML을 수정하면 즉시 화면에 반영되므로 실제 데이터·Mica·애니메이션이 적용된 결과를 곧바로 확인할 수 있습니다.
2. **"UWP와 동일한 `ApplicationView` API가 있다?"**: WinUI 3 데스크톱 앱에서는 `Windows.UI.ViewManagement.ApplicationView` 대신 `Microsoft.UI.Windowing.AppWindow`를 사용해야 합니다.
3. **"모든 데스크톱 API가 별도 패키지 없이 동작한다?"**: UI 외에 SQLite, MVVM 도구, DI 컨테이너 등은 일반 .NET 생태계의 NuGet 패키지(`Microsoft.Data.Sqlite`, `CommunityToolkit.Mvvm`, `Microsoft.Extensions.DependencyInjection`)를 그대로 조합해서 사용합니다.

---

## 요약

- **Windows App SDK**는 Win32의 전체 데스크톱 권한과 UWP의 현대적 XAML UI·앱 서비스를 OS와 분리된 NuGet 패키지로 통합한 최신 Windows 플랫폼입니다.
- **WinUI 3**는 Windows App SDK에 포함된 핵심 UI 프레임워크로, 모든 타입이 `Microsoft.UI.Xaml.*` 네임스페이스 아래에 위치합니다.
- **WinUI 2**는 UWP 전용(AppContainer, `Windows.UI.Xaml`)인 반면, **WinUI 3**는 Packaged(MSIX)와 Unpackaged를 모두 지원하는 Win32 기반 네이티브 데스크톱 프레임워크입니다.
- Windows 10/11 전용으로 Fluent Design(Mica/Acrylic), `x:Bind` 컴파일 바인딩, 고성능 네이티브 렌더링이 필요하다면 WinUI 3가 가장 적합한 선택지입니다.

---

## 연습문제

1. **개념 확인**: Windows App SDK와 WinUI 3의 포함 관계를 설명하고, Windows App SDK가 제공하는 세 가지 주요 축(UI, Windowing & Lifecycle, App Services)에 속하는 API 예시를 각각 하나씩 적어 보세요.
2. **비교 분석**: 기존 UWP(WinUI 2) 앱과 WinUI 3 데스크톱 앱의 차이를 **네임스페이스**, **실행 권한 모델**, **OS 종속성**, **배포 방식** 네 가지 기준으로 정리해 보세요.
3. **기술 선택**: 다음 두 프로젝트에 각각 어떤 프레임워크(WinUI 3, WPF, Avalonia, .NET MAUI)가 가장 적합한지 이유와 함께 제시해 보세요.
   - (a) Windows 11의 Mica 디자인과 로컬 파일 시스템 감시 기능이 필요한 사내 로그 분석 도구
   - (b) 동일한 UI 코드로 Windows, macOS, Linux용 설정 도구를 만들어야 하는 오픈소스 프로젝트
4. **코드 판별**: 다음 `using` 문이 포함된 코드는 WinUI 2용인지 WinUI 3용인지 판별하고, WinUI 3 프로젝트에서 사용하려면 어떻게 수정해야 하는지 작성해 보세요.
   ```csharp
   using Windows.UI.Xaml;
   using Windows.UI.Xaml.Controls;
   ```
5. **설계 사고**: 본문의 `MainWindow.xaml` 예시에서 `MicaBackdrop` 대신 사용자가 클릭할 때마다 `StatusText`가 현재 실행 중인 디렉터리 경로(`Environment.CurrentDirectory`)를 표시하도록 변경한다면, UWP와 비교했을 때 어떤 점이 유리한지 생각해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
