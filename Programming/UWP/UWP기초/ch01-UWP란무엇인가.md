# 1장. UWP란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Windows 데스크톱 앱을 개발할 때 가장 먼저 마주하는 질문은 "어떤 UI 프레임워크를 선택해야 하는가"입니다. Win32, Windows Forms, WPF, UWP(Universal Windows Platform), 그리고 WinUI 3(Windows App SDK)까지 Windows 앱 생태계는 오랜 시간에 걸쳐 발전해 왔습니다.

이 장에서는 UWP가 어떤 배경에서 탄생했고 어떤 아키텍처적 특징을 갖는지 살펴봅니다. 또한 Windows 10 및 Windows 11 환경에서의 UWP의 현재 위치, WPF·Windows Forms·WinUI 3와의 비교, 그리고 실무에서 기존 UWP 앱을 유지보수하거나 신규 프로젝트를 시작할 때 어떤 기준으로 기술을 선택해야 하는지 명확히 정리합니다.

---

## 1.1 UWP의 등장 배경과 핵심 철학

UWP는 2015년 Windows 10과 함께 공식 발표된 애플리케이션 플랫폼입니다. 그 뿌리는 Windows 8 시절의 Windows 스토어 앱(Metro 스타일 앱)과 Windows 런타임(WinRT) API에 있습니다.

### Win32의 한계와 Windows 8의 시도

전통적인 Win32 기반 앱(C/C++, Windows Forms, WPF)은 강력한 시스템 접근 권한과 높은 자유도를 제공했습니다. 하지만 다음과 같은 구조적 과제가 있었습니다.

- **보안과 시스템 오염**: 설치 프로그램이 시스템 폴더와 레지스트리를 자유롭게 수정할 수 있어, 제거 후에도 찌꺼기 파일이 남거나 악성 동작을 원천적으로 차단하기 어려웠습니다.
- **디바이스 파편화**: 데스크톱, 태블릿, 2-in-1 터치 기기, Xbox, HoloLens 등 입력 방식과 화면 크기가 전혀 다른 장치가 등장하면서 마우스·키보드 중심의 고정된 UI 설계로는 대응하기 힘들었습니다.
- **배터리 및 백그라운드 제어**: 포그라운드에 보이지 않는 앱이 CPU와 메모리를 계속 점유하면 모바일·태블릿 환경에서 배터리 수명이 급격히 줄어듭니다.

Windows 8은 이 문제를 해결하기 위해 앱 샌드박스와 터치 친화적인 UI, WinRT API를 도입했습니다. 그러나 Windows 8 앱은 데스크톱 창 모드 지원이 부족했고, Windows Phone용 앱과 바이너리를 공유하기 어려웠습니다.

### Windows 10과 "One Windows" 비전

Windows 10은 이러한 한계를 보완하여 **Universal Windows Platform(UWP)**을 제시했습니다. UWP의 핵심 철학은 "하나의 코드베이스와 하나의 패키지(API 계약)로 다양한 Windows 디바이스에서 실행되는 앱"을 만드는 것입니다.

- **공통 코어 API 계층(Device Families)**: 모든 Windows 10/11 장치가 공유하는 핵심 WinRT API 집합(`Windows.Foundation`, `Windows.Storage`, `Windows.UI.Xaml` 등) 위에, 데스크톱 전용·Xbox 전용·HoloLens 전용 확장 API(Extension SDK)를 얹는 구조입니다.
- **적응형 UI(Adaptive UI)**: 단일 해상도나 단일 입력 장치에 묶이지 않고 창 크기, DPI 스케일링, 마우스·터치·펜·게임패드 입력에 자연스럽게 반응합니다.
- **현대적 배포 모델**: Microsoft Store와 AppX/MSIX 패키징을 통해 신뢰할 수 있는 설치, 자동 업데이트, 깨끗한 제거를 보장합니다.

---

## 1.2 UWP의 아키텍처와 핵심 특징

UWP 앱은 기존 .NET 데스크톱 앱과 실행 환경부터 설계 원칙까지 여러 면에서 다릅니다. 다음 다섯 가지 특징을 이해하면 이후 장의 내용을 훨씬 쉽게 받아들일 수 있습니다.

### 1. Windows 런타임(WinRT)과 언어 프로젝션

WinRT는 운영체제가 제공하는 현대적 네이티브 API 계층입니다. 내부적으로는 COM(Component Object Model) 기반으로 설계되었지만, **메타데이터(`.winmd`)**를 통해 다양한 언어로 자연스럽게 노출(언어 프로젝션, Language Projection)됩니다.

| 개발 언어 | WinRT 프로젝션 특징 |
| --- | --- |
| C# / Visual Basic | `.NET` 클래스, `Task`, `async`/`await`, 이벤트 문법으로 자연스럽게 매핑 |
| C++/WinRT | 표준 C++17 헤더 기반 프로젝션으로 높은 성능과 적은 오버헤드 |
| JavaScript | 과거 Windows 8/10 초기에 지원되었으나 현재는 사실상 사용되지 않음 |

예를 들어 C# 개발자는 네이티브 WinRT 비동기 객체인 `IAsyncOperation<T>`를 일반 `Task<T>`처럼 `await` 키워드로 호출할 수 있습니다.

### 2. AppContainer 샌드박스 모델

모든 UWP 앱은 **AppContainer**라는 격리된 프로세스 환경에서 실행됩니다. 일반 Win32 앱이 로그인한 사용자의 모든 파일과 레지스트리에 접근할 수 있는 것과 달리, UWP 앱은 다음 원칙을 따릅니다.

- 기본적으로 앱 전용 데이터 폴더(`ApplicationData.Current.LocalFolder` 등)에만 자유롭게 읽고 쓸 수 있습니다.
- 사용자 문서, 사진, 마이크, 웹캠, 인터넷, 블루투스 같은 리소스에 접근하려면 `Package.appxmanifest`에 **기능(Capabilities)**을 명시적으로 선언해야 합니다.
- 외부 파일이나 폴더에 접근할 때는 `FileOpenPicker`, `FolderPicker`처럼 사용자가 직접 선택한 경로에 대해서만 임시 권한을 받습니다.

이 구조 덕분에 보안성은 크게 향상되지만, 기존 데스크톱 유틸리티처럼 임의의 경로에 파일을 쓰거나 다른 프로세스를 자유롭게 제어해야 하는 앱에는 제약이 됩니다.

### 3. 엄격한 프로세스 생명주기 관리(PLM)

UWP 앱은 사용자가 창을 최소화하거나 다른 앱으로 전환해 일정 시간이 지나면 OS에 의해 **일시중단(Suspended)** 상태로 전환됩니다. 일시중단된 앱은 메모리에 상태를 유지하되 CPU 스케줄링을 받지 않습니다. 시스템 메모리가 부족해지면 OS가 경고 없이 프로세스를 **종료(Terminated)**할 수 있으므로, 앱은 `Suspending` 시점에 상태를 저장하고 재실행 시 복원해야 합니다. 이 모델은 3장에서 자세히 다룹니다.

### 4. UWP XAML과 적응형 UI

UWP는 WPF의 XAML 문법을 계승하면서도 성능과 크로스 디바이스 대응을 위해 처음부터 다시 설계된 `Windows.UI.Xaml` 엔진을 사용합니다.

- 컴파일 타임에 타입 검증과 코드 생성을 수행하는 **`x:Bind`** 컴파일 바인딩을 지원합니다.
- `VisualStateManager`와 `AdaptiveTrigger`를 활용해 창 너비에 따라 레이아웃을 선언적으로 바꿀 수 있습니다.
- **Fluent Design System**(아크릴 효과, 라이트/다크 테마, `NavigationView`, `Reveal` 등)을 기본 제공합니다.

### 5. MSIX/AppX 패키징과 .NET Native

UWP 앱은 기본적으로 AppX 또는 MSIX 패키지로 묶여 배포됩니다. 또한 **Release 빌드**에서는 `.NET Native` 툴체인을 사용하여 C# IL 코드를 네이티브 기계어 코드로 사전 컴파일(AOT)할 수 있습니다. 이를 통해 시작 속도가 빨라지고 메모리 사용량이 줄어들지만, 동적 리플렉션 사용 시 런타임 지시문(`Default.rd.xml`)을 신경 써야 한다는 특징이 있습니다.

---

## 1.3 Windows 10/11에서의 UWP의 현재 위치

실무 개발자가 UWP를 공부할 때 가장 현실적으로 알아야 할 부분은 **Microsoft의 현재 전략**입니다.

### 안정화·유지보수 단계에 진입한 UWP

Microsoft는 Windows 10 후반부터 UWP의 엄격한 샌드박스 및 OS 결합 구조가 기존 Win32/WPF/WinForms 생태계와 통합되기 어렵다는 한계를 인식했습니다. 그 결과 두 가지 큰 변화가 일어났습니다.

1. **WinUI 2의 분리**: UWP 컨트롤과 Fluent Design 스타일을 OS 업데이트와 분리하여 NuGet 패키지(`Microsoft.UI.Xaml`)로 빠르게 배포하도록 했습니다.
2. **Windows App SDK와 WinUI 3의 등장**: UWP의 현대적 XAML UI(`WinUI`)를 샌드박스 제약 없는 데스크톱(Win32) 앱 모델 위에서 실행할 수 있게 만든 차세대 플랫폼입니다.

> **참고 (신규 프로젝트 선택 원칙)**: 오늘날 **완전히 새로운 Windows 데스크톱 앱을 시작한다면 WinUI 3(Windows App SDK)** 또는 크로스 플랫폼이 필요한 경우 .NET MAUI·Avalonia·Uno Platform 등을 선택하는 것이 공식 권장 방향입니다. UWP는 새로운 대규모 기능 추가보다는 Windows 10/11에서의 안정적 유지보수와 보안 업데이트 중심으로 운영됩니다.

### 그럼에도 UWP를 배워야 하는 이유

그렇다면 지금 시점에 UWP를 이해하는 가치는 어디에 있을까요?

- **기존 앱 유지보수**: 수많은 사내 업무 앱, 키오스크 앱, Microsoft Store 앱이 여전히 UWP로 운영되고 있습니다.
- **특수 디바이스 지원**: Xbox 콘솔 앱이나 HoloLens 2 앱 개발에서는 여전히 UWP 앱 모델이 핵심적인 역할을 합니다.
- **WinUI 3로의 완벽한 다리**: WinUI 3의 XAML 문법, `x:Bind`, `NavigationView`, `TeachingTip`, `InfoBar`, MVVM 패턴, WinRT API의 대부분이 UWP에서 그대로 이어집니다. 네임스페이스가 `Windows.UI.Xaml`에서 `Microsoft.UI.Xaml`로 바뀐 것을 제외하면 설계 감각이 거의 동일합니다.

---

## 1.4 WPF, Windows Forms, UWP, WinUI 3 비교

Windows 데스크톱 개발의 주요 네 가지 선택지를 한눈에 비교해 보겠습니다.

| 비교 항목 | Windows Forms | WPF | UWP | WinUI 3 (Windows App SDK) |
| --- | --- | --- | --- | --- |
| **출시 및 성숙도** | 매우 성숙 (레거시 강점) | 매우 성숙 (사내 업무 강점) | 안정화·유지보수 단계 | Microsoft의 신규 표준 방향 |
| **UI 기술** | GDI+ 기반 폼 디자이너 | XAML (`System.Windows`) | XAML (`Windows.UI.Xaml`) + WinUI 2 | XAML (`Microsoft.UI.Xaml`) |
| **실행 런타임** | .NET Framework / .NET 8+ | .NET Framework / .NET 8+ | .NET Core(UWP) / .NET Native | .NET 8+ (일반 데스크톱) |
| **앱 모델** | Win32 (무제한 권한) | Win32 (무제한 권한) | AppContainer 샌드박스 | Win32 (패키징/비패키징 선택) |
| **바인딩** | DataBinding | `{Binding}` (리플렉션) | `x:Bind`(컴파일) + `{Binding}` | `x:Bind`(컴파일) + `{Binding}` |
| **다중 디바이스** | 데스크톱 전용 | 데스크톱 전용 | 데스크톱, Xbox, HoloLens | 주로 데스크톱 (Win 10/11) |
| **배포 방식** | MSI, EXE, ClickOnce, MSIX | MSI, EXE, ClickOnce, MSIX | AppX / MSIX, Store | MSIX 또는 비패키지 EXE |
| **권장 시나리오** | 단순 유틸리티, 레거시 유지 | 복잡한 사내 ERP, 기존 자산 | 기존 UWP 유지보수, Xbox/HoloLens | 신규 Windows 10/11 현대적 앱 |

### 네임스페이스와 창 모델의 차이

UWP와 WinUI 3는 XAML과 C# 코드가 매우 닮아 있지만, 기반 앱 모델의 차이로 인해 네임스페이스와 창 제어 API가 다릅니다.

```csharp
// [UWP] UI 네임스페이스와 창 접근 방식
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

public sealed partial class MainPage : Page
{
    public MainPage()
    {
        this.InitializeComponent();
        var currentWindow = Window.Current;
    }
}
```

```csharp
// [WinUI 3] UI 네임스페이스와 창 접근 방식 (비교용)
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
        this.Title = "WinUI 3 창 제목";
    }
}
```

이처럼 WinUI 3에서는 `Windows.UI.Xaml` 대신 `Microsoft.UI.Xaml`을 사용하며, UWP의 `Window.Current` 정적 속성 대신 `Window` 인스턴스를 직접 다루는 점이 가장 눈에 띄는 차이입니다.

---

## 1.5 실무에서 UWP를 선택하거나 유지해야 하는 기준

프로젝트 상황에 따라 다음 기준으로 기술 스택을 판단하면 합리적입니다.

- **기존 UWP 앱을 운영·개선하는 경우**: 당장 무리하게 전면 재작성하기보다 WinUI 2 컨트롤을 최신화하고, 비즈니스 로직을 클래스 라이브러리(.NET Standard 2.0 호환)로 분리하며 점진적으로 마이그레이션 준비를 합니다.
- **Xbox 또는 HoloLens 대상 앱인 경우**: UWP 앱 모델과 전용 SDK가 사실상 표준이므로 UWP를 선택합니다.
- **신규 Windows 10/11 데스크톱 앱인 경우**: 샌드박스 제약이 없고 최신 .NET 버전을 사용할 수 있는 **WinUI 3(Windows App SDK)**를 우선 검토합니다.
- **macOS, Linux, 모바일 지원이 필수인 경우**: .NET MAUI, Avalonia, Uno Platform 같은 크로스 플랫폼 프레임워크를 선택합니다.

### 향후 WinUI 3 전환을 쉽게 만드는 3가지 습관

이 책의 예제를 작성하거나 실무 UWP 코드를 다룰 때 아래 원칙을 지키면 나중에 WinUI 3로 전환할 때 비용을 크게 줄일 수 있습니다.

1. **비즈니스 로직과 UI의 분리**: `CommunityToolkit.Mvvm` 같은 MVVM 패턴을 사용해 ViewModel과 서비스 계층에 `Windows.UI.Xaml` 참조가 섞이지 않게 합니다.
2. **`x:Bind` 우선 사용**: UWP의 `{Binding}`보다 타입 안전한 `x:Bind`는 WinUI 3에서도 거의 수정 없이 그대로 동작합니다.
3. **WinRT 플랫폼 의존성 캡슐화**: 파일 선택기, 알림, 설정 저장소처럼 OS API를 직접 호출하는 부분은 인터페이스로 감싸둡니다.

예를 들어 설정 값을 저장하는 로직을 ViewModel에 직접 쓰지 않고 다음과 같이 인터페이스로 분리해 두면, UWP에서는 `ApplicationData.Current.LocalSettings` 구현체를 사용하고 나중에 비패키지 WinUI 3로 옮길 때는 JSON 파일 구현체로 손쉽게 교체할 수 있습니다.

```csharp
public interface ISettingsService
{
    string GetString(string key, string defaultValue = "");
    void SetString(string key, string value);
}

// UWP 전용 구현체 (UI/ViewModel에서 직접 참조하지 않고 DI로 주입)
public sealed class UwpSettingsService : ISettingsService
{
    private readonly Windows.Storage.ApplicationDataContainer _local =
        Windows.Storage.ApplicationData.Current.LocalSettings;

    public string GetString(string key, string defaultValue = "")
    {
        if (_local.Values.TryGetValue(key, out object value) && value is string text)
        {
            return text;
        }
        return defaultValue;
    }

    public void SetString(string key, string value)
    {
        _local.Values[key] = value ?? string.Empty;
    }
}
```

### 다양한 Windows 버전에 대응하는 API 계약(API Contract)

실무 UWP 앱은 최소 지원 버전(`MinVersion`)과 대상 버전(`TargetVersion`)이 서로 다른 여러 PC에 설치될 수 있습니다. 최신 Windows 빌드에서만 추가된 API를 그대로 호출하면 구버전 OS에서 런타임 예외가 발생하므로, `ApiInformation` 클래스로 API 존재 여부를 먼저 확인하는 것이 UWP의 표준 관용구입니다.

```csharp
using Windows.Foundation.Metadata;
using Windows.UI.Xaml.Controls;

public static class PlatformFeatureHelper
{
    public static bool SupportsCompactOverlay()
    {
        return ApiInformation.IsTypePresent("Windows.UI.ViewManagement.ApplicationView") &&
               ApiInformation.IsMethodPresent(
                   "Windows.UI.ViewManagement.ApplicationView",
                   "IsViewModeSupported");
    }

    public static void ApplyModernHint(TextBlock hintTextBlock)
    {
        if (ApiInformation.IsApiContractPresent("Windows.Foundation.UniversalApiContract", 10))
        {
            hintTextBlock.Text = "Windows 10 2004(19041) 이상 기능을 사용할 수 있습니다.";
        }
        else
        {
            hintTextBlock.Text = "구버전 Windows 환경에 맞는 기본 모드로 동작합니다.";
        }
    }
}
```

이처럼 디바이스 패밀리와 API 계약 버전을 명시적으로 다루는 것이 Win32 앱과 구별되는 UWP만의 설계 감각입니다.

---

## 1.6 간단한 UWP 코드로 맛보는 WinRT API

UWP 앱에서 WinRT API를 호출하는 느낌을 미리 살펴보겠습니다. 아래 코드는 현재 앱이 실행 중인 디바이스 패밀리(`Windows.Desktop`, `Windows.Xbox` 등), OS 버전, 패키지 버전을 읽어오는 예제입니다.

```csharp
using System;
using Windows.ApplicationModel;
using Windows.System.Profile;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace UwpIntroSample
{
    public sealed partial class MainPage : Page
    {
        public MainPage()
        {
            this.InitializeComponent();
            this.Loaded += MainPage_Loaded;
        }

        private void MainPage_Loaded(object sender, RoutedEventArgs e)
        {
            // 현재 디바이스 패밀리 확인
            string deviceFamily = AnalyticsInfo.VersionInfo.DeviceFamily;

            // OS 빌드 번호 디코딩 (64비트 정수에서 메이저/마이너/빌드/리비전 추출)
            string versionString = AnalyticsInfo.VersionInfo.DeviceFamilyVersion;
            ulong version = ulong.Parse(versionString);
            ulong major = (version & 0xFFFF000000000000L) >> 48;
            ulong minor = (version & 0x0000FFFF00000000L) >> 32;
            ulong build = (version & 0x00000000FFFF0000L) >> 16;
            ulong revision = (version & 0x000000000000FFFFL);

            // 현재 앱 패키지 정보
            PackageVersion pkgVer = Package.Current.Id.Version;
            string appVersion = $"{pkgVer.Major}.{pkgVer.Minor}.{pkgVer.Build}.{pkgVer.Revision}";

            InfoTextBlock.Text =
                $"디바이스 패밀리: {deviceFamily}\n" +
                $"OS 버전: {major}.{minor}.{build}.{revision}\n" +
                $"앱 패키지 버전: {appVersion}";
        }
    }
}
```

Windows 11 데스크톱 환경에서 이 코드를 실행하면 다음과 비슷한 출력이 화면에 표시됩니다.

```text
디바이스 패밀리: Windows.Desktop
OS 버전: 10.0.22631.4169
앱 패키지 버전: 1.0.0.0
```

이처럼 Windows 11에서도 내부 OS 메이저 버전은 `10.0`으로 보고되며 빌드 번호(22000 이상)로 Windows 11 여부를 구분합니다. 또한 `Package.Current`처럼 별도의 외부 라이브러리 없이 WinRT API만으로 앱 패키지 메타데이터에 깔끔하게 접근할 수 있는 것이 UWP의 장점입니다.

---

## 요약

- UWP는 Windows 10과 함께 등장한 플랫폼으로, WinRT API, AppContainer 샌드박스, 엄격한 프로세스 생명주기(PLM), 적응형 XAML UI, MSIX 패키징을 핵심 특징으로 합니다.
- UWP는 현재 안정화 및 유지보수 단계에 있으며, **신규 Windows 데스크톱 앱은 WinUI 3(Windows App SDK)를 사용하는 것이 권장**됩니다.
- 기존 UWP 앱의 유지보수, Xbox/HoloLens 개발, 그리고 WinUI 3로의 매끄러운 전환을 위해 UWP의 설계 원칙과 XAML/WinRT 기본기를 익히는 것은 여전히 매우 유용합니다.
- WPF·WinForms와 달리 UWP는 기본적으로 앱 전용 저장소 외 접근이 제한되며, 필요한 권한은 `Package.appxmanifest`에 선언해야 합니다.
- ViewModel 분리, `x:Bind` 사용, WinRT 의존성 캡슐화 습관을 들이면 향후 WinUI 3 전환 비용을 크게 낮출 수 있습니다.

---

## 연습문제

1. 전통적인 Win32 앱(Windows Forms, WPF)과 비교했을 때 UWP의 AppContainer 샌드박스 모델이 제공하는 보안상 장점과 실무 개발에서의 제약 사항을 각각 2가지씩 설명하세요.
2. WinRT가 C#과 C++/WinRT 등 여러 프로그래밍 언어에서 자연스럽게 사용될 수 있게 해주는 핵심 메커니즘(메타데이터와 언어 프로젝션)을 간단히 정리하세요.
3. 회사에서 "Windows 11 사내 업무용 신규 데스크톱 앱"을 만들려 할 때 UWP와 WinUI 3 중 어떤 플랫폼을 권장하겠습니까? 그 이유를 두 가지 이상 근거로 들어 설명하세요.
4. 본문 1.4절의 코드 예제를 참고하여, UWP와 WinUI 3에서 UI 네임스페이스와 `Window` 객체를 다루는 방식이 어떻게 다른지 작성해 보세요.
5. 1.6절의 예제에서 `AnalyticsInfo.VersionInfo.DeviceFamilyVersion` 값을 비트 시프트 연산으로 분해하는 이유를 설명하고, Windows 10과 Windows 11을 빌드 번호로 구분하는 간단한 C# 조건식을 작성해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
