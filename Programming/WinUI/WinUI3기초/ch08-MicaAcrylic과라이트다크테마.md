# 8장. Mica, Acrylic과 라이트·다크 테마

📖 [◀ 이전: 7장. NavigationView와 페이지 내비게이션](ch07-NavigationView와페이지내비게이션.md) | [목차](00-목차.md) | [다음: 9장. x:Bind 컴파일 바인딩 완벽 가이드 ▶](ch09-xBind컴파일바인딩완벽가이드.md)

---

Windows 11 앱을 한눈에 알아볼 수 있게 만드는 가장 큰 시각적 특징은 바로 **재질(Material)** 과 **일관된 테마 시스템**입니다. 창 뒤쪽의 바탕화면 색상을 은은하게 투과시키는 **Mica**, 플라이아웃이나 보조 창에 투명감을 부여하는 **Acrylic**, 그리고 라이트·다크·고대비 모드를 매끄럽게 전환하는 `ThemeResource`가 결합되어 최신 네이티브 앱의 완성도가 만들어집니다.

이 장에서는 WinUI 3에서 `MicaBackdrop`과 `DesktopAcrylicBackdrop`을 적용하는 방법, `RequestedTheme`으로 런타임에 라이트·다크 테마를 전환하는 패턴, 앱 고유의 브랜드 컬러를 `ThemeDictionaries`로 정의하는 법, 그리고 벡터 아이콘(`FontIcon`, `PathIcon`)을 깔끔하게 다루는 방법을 알아보겠습니다.

---

## 1. Fluent Design의 두 가지 핵심 재질: Mica와 Acrylic

Windows App SDK는 `Window.SystemBackdrop` 속성을 통해 창 전체에 네이티브 재질을 손쉽게 입힐 수 있는 API를 제공합니다.

| 재질 | 클래스 | 특징 | 권장 사용처 |
| :--- | :--- | :--- | :--- |
| **Mica** | `MicaBackdrop` | **바탕화면 배경색**을 한 번 샘플링해 창 배경에 은은하게 반영. 비활성 창에서는 단색으로 자동 전환. 배터리 효율이 매우 우수함. | 앱의 **주 창(Main Window)** 전체 배경 |
| **Mica Alt** | `MicaBackdrop` (`Kind = BaseAlt`) | 일반 Mica보다 바탕화면 색상을 조금 더 깊고 뚜렷하게 반영. | 탭형 앱(터미널, 파일 탐색기, 브라우저)의 타이틀바·배경 |
| **Acrylic** | `DesktopAcrylicBackdrop` | 창 바로 **뒤의 다른 앱 창**까지 실시간으로 흐림(Blur) 처리하여 반투명하게 투과. | 보조 창, 팝업, `MenuFlyout`, `ToolTip` 같은 일시적 표면 |

> **참고**: `MicaBackdrop`은 **Windows 11 이상**에서 기본 동작하며, 지원되지 않는 환경(예: Windows 10)에서는 자동으로 단색 대체 배경(Solid Fallback)으로 안전하게 표시됩니다. 따라서 별도의 OS 버전 분기 코드를 복잡하게 넣지 않아도 앱이 충돌하지 않습니다.

---

## 2. Window.SystemBackdrop 적용하기

### 2.1 XAML에서 선언적으로 적용 (가장 간단한 방법)

Windows App SDK 1.3 이상에서는 `MainWindow.xaml`에서 `Window.SystemBackdrop`을 바로 선언할 수 있습니다.

```xml
<Window x:Class="WinUIThemeDemo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Window.SystemBackdrop>
        <MicaBackdrop Kind="Base" />
        <!-- 탭 중심 앱이라면: <MicaBackdrop Kind="BaseAlt" /> -->
        <!-- 반투명 보조 창이라면: <DesktopAcrylicBackdrop /> -->
    </Window.SystemBackdrop>

    <!-- 중요: 루트 패널에 불투명 Background를 지정하면 Mica가 가려집니다! -->
    <Grid x:Name="RootGrid" Padding="24">
        <Border Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                BorderThickness="1"
                CornerRadius="8"
                Padding="20"
                VerticalAlignment="Top">
            <TextBlock Text="이 카드 뒤로 Mica 배경이 은은하게 비칩니다." />
        </Border>
    </Grid>
</Window>
```

> **흔한 함정**: Mica를 설정했는데도 화면이 그냥 회색/흰색 단색으로 보인다면, `RootGrid`나 `Page`에 `Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"` 같은 불투명 배경이 덮여 있는지 확인하세요. `MicaBackdrop`을 제대로 드러내려면 최상위 컨테이너와 `Page`의 `Background`를 비워 두거나(`Transparent`) 반투명 계층 리소스(`LayerFillColorDefaultBrush`, `CardBackgroundFillColorDefaultBrush`)를 사용해야 합니다.

### 2.2 C# 코드로 동적으로 재질 전환하기

설정 화면에서 사용자가 **Mica / Mica Alt / Acrylic / 단색** 중 원하는 재질을 고르게 할 수도 있습니다.

```csharp
using Microsoft.UI.Composition.SystemBackdrops;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Media;

public enum BackdropOption
{
    Mica,
    MicaAlt,
    Acrylic,
    None
}

public sealed partial class MainWindow : Window
{
    public void ApplyBackdrop(BackdropOption option)
    {
        SystemBackdrop = option switch
        {
            BackdropOption.Mica => new MicaBackdrop { Kind = MicaKind.Base },
            BackdropOption.MicaAlt => new MicaBackdrop { Kind = MicaKind.BaseAlt },
            BackdropOption.Acrylic => new DesktopAcrylicBackdrop(),
            _ => null
        };
    }
}
```

---

## 3. 라이트·다크 테마와 RequestedTheme

WinUI 3의 `ThemeResource`는 기본적으로 Windows 시스템의 라이트/다크 설정을 자동으로 따라갑니다. 하지만 많은 데스크톱 앱이 설정 화면에서 **"시스템 설정 / 라이트 / 다크"** 옵션을 직접 제공합니다.

### 3.1 주의할 점: Application.RequestedTheme vs FrameworkElement.RequestedTheme

- `Application.Current.RequestedTheme`은 **앱 시작 시점**(`App` 생성자 등)에만 설정할 수 있으며, 실행 중에 바꾸면 예외가 발생합니다.
- **실행 중(런타임)에** 테마를 바꾸려면 `Window.Content`의 최상위 `FrameworkElement`(예: `RootGrid` 또는 `NavigationView`)에 `RequestedTheme` 속성을 변경해야 합니다.

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    public void SetTheme(ElementTheme theme)
    {
        if (Content is FrameworkElement rootElement)
        {
            rootElement.RequestedTheme = theme;
        }
    }
}
```

`SetTheme(ElementTheme.Dark)` 또는 `SetTheme(ElementTheme.Light)`, `SetTheme(ElementTheme.Default)`를 호출하면 해당 창 내부의 모든 `{ThemeResource ...}` 브러시가 즉시 다시 평가되어 부드럽게 색상이 전환됩니다.

### 3.2 커스텀 타이틀바 버튼 색상 동기화

커스텀 타이틀바(`ExtendsContentIntoTitleBar = true`)를 사용하는 경우, 런타임에 테마를 바꿀 때 창의 최소화·최대화·닫기(Caption) 버튼 전경색도 함께 맞춰 주어야 가독성이 유지됩니다.

```csharp
using Microsoft.UI;
using Microsoft.UI.Windowing;
using Microsoft.UI.Xaml;

private void UpdateTitleBarButtonColors(ElementTheme theme)
{
    if (AppWindow is null)
    {
        return;
    }

    bool isDark = theme switch
    {
        ElementTheme.Dark => true,
        ElementTheme.Light => false,
        _ => Application.Current.RequestedTheme == ApplicationTheme.Dark
    };

    var titleBar = AppWindow.TitleBar;
    titleBar.ButtonForegroundColor = isDark ? Colors.White : Colors.Black;
    titleBar.ButtonHoverForegroundColor = isDark ? Colors.White : Colors.Black;
}
```

---

## 4. ThemeDictionaries로 커스텀 브랜드 컬러 정의하기

앱 고유의 브랜드 컬러를 하드코딩(`#2563EB`)하면 라이트 모드에서는 잘 보여도 다크 모드에서 눈이 부시거나 대비가 무너질 수 있습니다. `App.xaml`의 `ResourceDictionary.ThemeDictionaries`에 **`Light`**, **`Dark`**, **`HighContrast`** 별 리소스를 정의하면 테마 전환 시 자동으로 알맞은 색상이 적용됩니다.

```xml
<!-- App.xaml -->
<Application x:Class="WinUIThemeDemo.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <XamlControlsResources xmlns="using:Microsoft.UI.Xaml.Controls" />
            </ResourceDictionary.MergedDictionaries>

            <ResourceDictionary.ThemeDictionaries>
                <ResourceDictionary x:Key="Light">
                    <SolidColorBrush x:Key="BrandAccentBrush" Color="#1D4ED8" />
                    <SolidColorBrush x:Key="BrandSurfaceBrush" Color="#EFF6FF" />
                    <SolidColorBrush x:Key="BrandTextOnAccentBrush" Color="#FFFFFF" />
                </ResourceDictionary>

                <ResourceDictionary x:Key="Dark">
                    <SolidColorBrush x:Key="BrandAccentBrush" Color="#60A5FA" />
                    <SolidColorBrush x:Key="BrandSurfaceBrush" Color="#172554" />
                    <SolidColorBrush x:Key="BrandTextOnAccentBrush" Color="#0F172A" />
                </ResourceDictionary>

                <ResourceDictionary x:Key="HighContrast">
                    <SolidColorBrush x:Key="BrandAccentBrush" Color="{ThemeResource SystemColorHighlightColor}" />
                    <SolidColorBrush x:Key="BrandSurfaceBrush" Color="{ThemeResource SystemColorWindowColor}" />
                    <SolidColorBrush x:Key="BrandTextOnAccentBrush" Color="{ThemeResource SystemColorHighlightTextColor}" />
                </ResourceDictionary>
            </ResourceDictionary.ThemeDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

정의한 리소스는 반드시 `{StaticResource}`가 아니라 **`{ThemeResource}`** 로 참조해야 런타임 테마 전환에 반응합니다.

```xml
<Border Background="{ThemeResource BrandSurfaceBrush}"
        CornerRadius="8"
        Padding="16">
    <StackPanel Spacing="8">
        <TextBlock Text="브랜드 배너"
                   Style="{ThemeResource SubtitleTextBlockStyle}"
                   Foreground="{ThemeResource BrandAccentBrush}" />
        <Button Content="시작하기"
                Background="{ThemeResource BrandAccentBrush}"
                Foreground="{ThemeResource BrandTextOnAccentBrush}" />
    </StackPanel>
</Border>
```

---

## 5. WinUI 3 아이콘 시스템: FontIcon, SymbolIcon, PathIcon

아이콘은 해상도(DPI)가 달라져도 선명해야 하며, 라이트/다크 테마에 맞춰 전경색(`Foreground`)이 자동으로 바뀌어야 합니다. WinUI 3는 세 가지 대표적인 벡터 아이콘 요소를 제공합니다.

| 컨트롤 | 특징 | 권장 사용처 |
| :--- | :--- | :--- |
| `FontIcon` | `Segoe Fluent Icons` 글꼴의 유니코드 글리프(`Glyph`)를 렌더링 | Windows 11 네이티브 스타일 아이콘 전반 (가장 권장) |
| `SymbolIcon` | `Symbol` 열거형 이름으로 간편하게 표시 (단, 최신 아이콘 일부 누락) | 기본적이고 흔한 아이콘(`Save`, `Delete`, `Add` 등) |
| `PathIcon` | SVG `path`와 동일한 `Data` 문자열로 커스텀 벡터 도형 표시 | 앱 로고, 브랜드 전용 아이콘 |

### 5.1 세 가지 아이콘 비교 예제

```xml
<StackPanel Orientation="Horizontal" Spacing="20" VerticalAlignment="Center">
    <!-- 1. FontIcon: Windows 11 기본 아이콘 폰트(Segoe Fluent Icons) -->
    <StackPanel Spacing="4" HorizontalAlignment="Center">
        <FontIcon Glyph="&#xE713;" FontSize="24" />
        <TextBlock Text="설정" Style="{ThemeResource CaptionTextBlockStyle}" />
    </StackPanel>

    <!-- 2. SymbolIcon: 열거형 기반 간편 사용 -->
    <StackPanel Spacing="4" HorizontalAlignment="Center">
        <SymbolIcon Symbol="Save" />
        <TextBlock Text="저장" Style="{ThemeResource CaptionTextBlockStyle}" />
    </StackPanel>

    <!-- 3. PathIcon: 커스텀 벡터(SVG Path 데이터) -->
    <StackPanel Spacing="4" HorizontalAlignment="Center">
        <PathIcon Foreground="{ThemeResource BrandAccentBrush}"
                  Data="M 12,2 L 22,8.5 L 22,15.5 L 12,22 L 2,15.5 L 2,8.5 Z" />
        <TextBlock Text="브랜드" Style="{ThemeResource CaptionTextBlockStyle}" />
    </StackPanel>
</StackPanel>
```

> **팁**: `FontIcon`의 글리프 코드는 Microsoft Store에서 제공하는 **WinUI 3 Gallery** 앱의 *Icons* 페이지에서 이름으로 검색해 `&#xE713;` 형식으로 바로 복사할 수 있습니다. Windows 10에서는 `Segoe MDL2 Assets`, Windows 11에서는 `Segoe Fluent Icons`가 기본 글꼴로 자동 사용됩니다.

---

## 6. 실전 예제: 테마 & 재질 설정 카드

지금까지 다룬 내용을 모아 사용자가 앱의 테마와 배경 재질을 즉시 변경하며 확인할 수 있는 설정 카드를 만들어 봅시다.

```xml
<Border Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
        BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
        BorderThickness="1"
        CornerRadius="8"
        Padding="20"
        MaxWidth="520">
    <StackPanel Spacing="16">
        <StackPanel Orientation="Horizontal" Spacing="10">
            <FontIcon Glyph="&#xE790;" Foreground="{ThemeResource BrandAccentBrush}" />
            <TextBlock Text="개인화 및 모양" Style="{ThemeResource SubtitleTextBlockStyle}" />
        </StackPanel>

        <ComboBox x:Name="ThemePicker"
                  Header="앱 테마"
                  SelectedIndex="0"
                  HorizontalAlignment="Stretch"
                  SelectionChanged="OnThemePickerChanged">
            <ComboBoxItem Content="시스템 설정 사용" Tag="Default" />
            <ComboBoxItem Content="라이트 모드" Tag="Light" />
            <ComboBoxItem Content="다크 모드" Tag="Dark" />
        </ComboBox>

        <ComboBox x:Name="BackdropPicker"
                  Header="창 배경 재질"
                  SelectedIndex="0"
                  HorizontalAlignment="Stretch"
                  SelectionChanged="OnBackdropPickerChanged">
            <ComboBoxItem Content="Mica (기본)" Tag="Mica" />
            <ComboBoxItem Content="Mica Alt" Tag="MicaAlt" />
            <ComboBoxItem Content="Acrylic (반투명)" Tag="Acrylic" />
            <ComboBoxItem Content="사용 안 함 (단색)" Tag="None" />
        </ComboBox>
    </StackPanel>
</Border>
```

```csharp
private void OnThemePickerChanged(object sender, SelectionChangedEventArgs e)
{
    if (ThemePicker.SelectedItem is not ComboBoxItem item || item.Tag is not string tag)
    {
        return;
    }

    ElementTheme theme = tag switch
    {
        "Light" => ElementTheme.Light,
        "Dark" => ElementTheme.Dark,
        _ => ElementTheme.Default
    };

    SetTheme(theme);
    UpdateTitleBarButtonColors(theme);
}

private void OnBackdropPickerChanged(object sender, SelectionChangedEventArgs e)
{
    if (BackdropPicker.SelectedItem is not ComboBoxItem item || item.Tag is not string tag)
    {
        return;
    }

    BackdropOption option = tag switch
    {
        "MicaAlt" => BackdropOption.MicaAlt,
        "Acrylic" => BackdropOption.Acrylic,
        "None" => BackdropOption.None,
        _ => BackdropOption.Mica
    };

    ApplyBackdrop(option);
}
```

---

## 요약

- `Window.SystemBackdrop`에 `MicaBackdrop`(`Kind="Base"` 또는 `BaseAlt`)이나 `DesktopAcrylicBackdrop`을 지정해 네이티브 Fluent Design 재질을 적용합니다.
- Mica 재질이 가려지지 않도록 루트 레이아웃 컨테이너에 불투명 `Background`를 지정하지 말고 `CardBackgroundFillColorDefaultBrush` 같은 계층 리소스를 사용합니다.
- 런타임에 라이트·다크 테마를 전환할 때는 `Application.Current.RequestedTheme`이 아니라 창 루트 `FrameworkElement`의 `RequestedTheme`을 변경합니다.
- `App.xaml`의 `ThemeDictionaries`에 `Light`, `Dark`, `HighContrast`별 커스텀 브랜드 컬러를 정의하고 반드시 `{ThemeResource}`로 참조합니다.
- 해상도와 테마에 자연스럽게 대응하도록 `FontIcon`(`Segoe Fluent Icons`), `SymbolIcon`, `PathIcon` 벡터 아이콘을 사용합니다.

## 연습문제

1. `MainWindow.xaml`에 `MicaBackdrop`(`Kind="Base"`)을 적용한 뒤, 루트 `Grid`에 불투명 `Background`를 넣었을 때와 제거했을 때의 시각적 차이를 비교해보세요.
2. 본문의 `App.xaml` `ThemeDictionaries`에 `BrandBorderBrush` 리소스를 `Light`, `Dark`, `HighContrast` 세 가지 버전으로 추가하고, 카드 테두리에 `{ThemeResource BrandBorderBrush}`를 적용해보세요.
3. `SetTheme` 메서드를 호출할 때 `ExtendsContentIntoTitleBar = true`인 창의 캡션 버튼 색상이 현재 테마에 맞춰 정상적으로 대비되는지 확인하고, 호버 배경색(`ButtonHoverBackgroundColor`)도 테마에 맞게 설정해보세요.
4. `PathIcon`의 `Data` 속성에 간단한 별 모양 또는 번개 모양 SVG Path를 넣어 커스텀 아이콘 버튼을 만들어 보세요.
5. `Mica`와 `Acrylic`의 렌더링 원리 및 성능·배터리 측면의 차이를 정리하고, 자신이 만들 앱의 주 창과 팝업 창에 각각 어떤 재질을 선택할지 이유와 함께 설명해보세요.

---

📖 [◀ 이전: 7장. NavigationView와 페이지 내비게이션](ch07-NavigationView와페이지내비게이션.md) | [목차](00-목차.md) | [다음: 9장. x:Bind 컴파일 바인딩 완벽 가이드 ▶](ch09-xBind컴파일바인딩완벽가이드.md)
