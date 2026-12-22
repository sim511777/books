# 8장. 스타일, 리소스와 Fluent Design

📖 [◀ 이전: 7장. 페이지 내비게이션과 NavigationView](ch07-페이지내비게이션과NavigationView.md) | [목차](00-목차.md) | [다음: 9장. x:Bind와 데이터 바인딩 심화 ▶](ch09-xBind와데이터바인딩심화.md)

---

기능이 완벽하게 동작하더라도 색상이 하드코딩되어 다크 모드에서 글씨가 보이지 않거나, 버튼과 여백 스타일이 페이지마다 제각각이면 완성도 높은 Windows 앱으로 보이지 않습니다. UWP는 `ResourceDictionary`, `ThemeResource`, `Style`을 통해 일관된 디자인 토큰을 관리하고, Fluent Design 머티리얼과 아이콘 체계를 통해 운영체제와 자연스럽게 어우러지는 UI를 제공합니다.

이 장에서는 `StaticResource`와 `ThemeResource`의 차이, 라이트·다크·고대비 테마 대응, 스타일 재사용 기법을 살펴봅니다. 이어서 `AcrylicBrush` 활용법, UWP에서 `Mica`를 다룰 때의 대안, `Reveal` 효과의 현재 위치, 그리고 `SymbolIcon`과 `FontIcon`을 중심으로 한 아이콘 시스템을 정리합니다.

## 8.1 StaticResource와 ThemeResource

XAML에서 리소스를 참조하는 방법은 크게 두 가지입니다.

| 구분 | `StaticResource` | `ThemeResource` |
| :--- | :--- | :--- |
| 평가 시점 | XAML이 처음 로드될 때 한 번만 조회 | 로드 시 조회 + **테마 변경 시 자동 재평가** |
| 런타임 테마 전환 | 색상·브러시가 이전 테마 값으로 고정됨 | 라이트/다크/고대비 전환에 즉시 반영 |
| 성능 비용 | 약간 더 빠름 | 테마 전환 추적 비용이 미세하게 있음 |
| 권장 용도 | 고정 크기, 간격, `DataTemplate`, 변하지 않는 `Style` | 배경/전경 브러시, 테두리 색, 테마별 강조 색 |

> **원칙**: 색상과 브러시에는 **항상 `ThemeResource`를 사용**하고, `#FFFFFF`나 `#000000` 같은 고정 16진수 색상 코드를 컨트롤에 직접 적는 습관은 피해야 합니다. 그래야 사용자가 Windows 설정에서 다크 모드로 바꾸거나 고대비 모드를 켤 때 앱이 깨지지 않습니다.

## 8.2 ThemeDictionaries와 라이트·다크·고대비 테마

브랜드 색상이나 커스텀 카드 배경처럼 앱 전용 테마 색을 정의할 때는 `ResourceDictionary.ThemeDictionaries`를 사용합니다. `App.xaml`에 직접 작성하거나 별도 파일(예: `Styles/ThemeResources.xaml`)로 분리해 `MergedDictionaries`에 포함하면 앱 전체에서 일관되게 참조할 수 있습니다.

```xml
<!-- App.xaml -->
<Application
    x:Class="FluentDemo.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:muxc="using:Microsoft.UI.Xaml.Controls">

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <muxc:XamlControlsResources />
            </ResourceDictionary.MergedDictionaries>

            <ResourceDictionary.ThemeDictionaries>
                <ResourceDictionary x:Key="Light">
                    <SolidColorBrush x:Key="AppBrandAccentBrush" Color="#0067C0" />
                    <SolidColorBrush x:Key="AppSurfaceCardBrush" Color="#FFFFFF" />
                    <SolidColorBrush x:Key="AppSubtleBorderBrush" Color="#14000000" />
                </ResourceDictionary>

                <ResourceDictionary x:Key="Dark">
                    <SolidColorBrush x:Key="AppBrandAccentBrush" Color="#4CC2FF" />
                    <SolidColorBrush x:Key="AppSurfaceCardBrush" Color="#2C2C2C" />
                    <SolidColorBrush x:Key="AppSubtleBorderBrush" Color="#1FFFFFFF" />
                </ResourceDictionary>

                <ResourceDictionary x:Key="HighContrast">
                    <SolidColorBrush x:Key="AppBrandAccentBrush"
                                     Color="{ThemeResource SystemColorHighlightColor}" />
                    <SolidColorBrush x:Key="AppSurfaceCardBrush"
                                     Color="{ThemeResource SystemColorWindowColor}" />
                    <SolidColorBrush x:Key="AppSubtleBorderBrush"
                                     Color="{ThemeResource SystemColorWindowTextColor}" />
                </ResourceDictionary>
            </ResourceDictionary.ThemeDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

페이지에서는 `{ThemeResource AppSurfaceCardBrush}`처럼 참조합니다.

### 런타임에 테마 전환하기

사용자가 앱 내 설정에서 "라이트 / 다크 / 시스템 기본값"을 고르게 하려면 루트 `FrameworkElement`(보통 `Window.Current.Content`)의 `RequestedTheme` 속성을 변경합니다.

```csharp
using Windows.UI.Xaml;

public static class ThemeService
{
    public static void ApplyTheme(ElementTheme theme)
    {
        if (Window.Current?.Content is FrameworkElement rootElement)
        {
            rootElement.RequestedTheme = theme;
        }
    }
}
```

설정 페이지에서는 `ComboBox`나 `ToggleSwitch`의 이벤트에서 `ThemeService.ApplyTheme`을 호출하면 앱 전체가 즉시 새 테마로 다시 렌더링됩니다.

```xml
<ComboBox x:Name="ThemeSelector"
          Header="앱 테마"
          SelectedIndex="0"
          SelectionChanged="ThemeSelector_SelectionChanged">
    <x:String>시스템 설정 따름</x:String>
    <x:String>라이트 모드</x:String>
    <x:String>다크 모드</x:String>
</ComboBox>
```

```csharp
private void ThemeSelector_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    switch (ThemeSelector.SelectedIndex)
    {
        case 1:
            ThemeService.ApplyTheme(ElementTheme.Light);
            break;
        case 2:
            ThemeService.ApplyTheme(ElementTheme.Dark);
            break;
        default:
            ThemeService.ApplyTheme(ElementTheme.Default);
            break;
    }
}
```

> **참고**: `Application.RequestedTheme`는 앱 시작 시(`App` 생성자) 한 번만 설정할 수 있으며 실행 중에는 변경할 수 없습니다. 실행 중에 즉시 테마를 바꾸려면 `Window.Current.Content`의 `RequestedTheme`(`ElementTheme.Light`, `ElementTheme.Dark`, `ElementTheme.Default`)를 변경하세요.

### 리소스 파일 분리와 MergedDictionaries

앱이 커지면 `App.xaml`에 모든 브러시와 스타일을 몰아넣지 말고 별도 XAML 파일로 분리해 `MergedDictionaries`에 병합합니다.

```xml
<!-- App.xaml 내부 -->
<ResourceDictionary.MergedDictionaries>
    <muxc:XamlControlsResources />
    <ResourceDictionary Source="ms-appx:///Styles/Colors.xaml" />
    <ResourceDictionary Source="ms-appx:///Styles/Cards.xaml" />
</ResourceDictionary.MergedDictionaries>
```

> **참고**: `ms-appx:///Styles/Colors.xaml`처럼 패키지 루트 기준 절대 경로를 사용하면 프로젝트 하위 폴더 어디에 있어도 일관되게 리소스를 찾을 수 있습니다.

## 8.3 Style 작성과 BasedOn 상속

반복되는 속성 조합(`Padding`, `CornerRadius`, `FontWeight` 등)은 `Style`로 추출해 중복을 줄입니다.

- **암시적 스타일(Implicit Style)**: `x:Key` 없이 `TargetType`만 지정하면 해당 범위의 모든 컨트롤에 자동 적용됩니다.
- **명시적 스타일(Explicit Style)**: `x:Key`를 지정해 필요한 컨트롤에서만 `Style="{StaticResource ...}"`로 적용합니다.
- **스타일 상속(`BasedOn`)**: WinUI 2 기본 스타일을 유지하면서 일부 속성만 덮어씁니다.

```xml
<Page.Resources>
    <!-- 공통 카드 Border 스타일 -->
    <Style x:Key="CardBorderStyle" TargetType="Border">
        <Setter Property="Background" Value="{ThemeResource CardBackgroundFillColorDefaultBrush}" />
        <Setter Property="BorderBrush" Value="{ThemeResource CardStrokeColorDefaultBrush}" />
        <Setter Property="BorderThickness" Value="1" />
        <Setter Property="CornerRadius" Value="8" />
        <Setter Property="Padding" Value="16" />
    </Style>

    <!-- 강조 카드 스타일 (기존 CardBorderStyle 상속) -->
    <Style x:Key="HighlightedCardBorderStyle"
           TargetType="Border"
           BasedOn="{StaticResource CardBorderStyle}">
        <Setter Property="BorderBrush" Value="{ThemeResource AppBrandAccentBrush}" />
        <Setter Property="BorderThickness" Value="2" />
    </Style>
</Page.Resources>

<StackPanel Spacing="12">
    <Border Style="{StaticResource CardBorderStyle}">
        <TextBlock Text="일반 카드" />
    </Border>
    <Border Style="{StaticResource HighlightedCardBorderStyle}">
        <TextBlock Text="강조 카드" />
    </Border>
</StackPanel>
```

> **주의**: `BasedOn` 없이 기본 `Button` 등에 암시적 스타일을 작성할 때는 기본 템플릿 스타일이 사라지지 않도록 `BasedOn="{StaticResource DefaultButtonStyle}"`처럼 기본 스타일을 상속하는 것이 안전합니다.

## 8.4 Fluent Design 머티리얼: AcrylicBrush와 Mica 대안

### AcrylicBrush 활용

`AcrylicBrush`는 반투명한 유리 질감 뒤에 배경의 블러(Blur)와 미세한 노이즈 텍스처를 입혀 깊이감을 표현하는 UWP의 대표 Fluent 머티리얼입니다. `BackgroundSource`는 두 가지를 제공합니다.

- **`HostBackdrop`**: 앱 창 뒤의 바탕화면이나 다른 창까지 흐리게 비춥니다(사이드바, 제목 표시줄 영역 등에 적합).
- **`Backdrop`**: 같은 앱 내부의 뒤쪽 XAML 요소를 흐리게 비춥니다(플라이아웃, 오버레이 배너 등에 적합).

```xml
<Page.Resources>
    <AcrylicBrush x:Key="AppSideAcrylicBrush"
                  BackgroundSource="HostBackdrop"
                  TintColor="{ThemeResource SystemChromeMediumColor}"
                  TintOpacity="0.65"
                  TintLuminosityOpacity="0.85"
                  FallbackColor="{ThemeResource SystemChromeMediumColor}" />
</Page.Resources>

<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="260" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>

    <Border Grid.Column="0"
            Background="{ThemeResource AppSideAcrylicBrush}"
            Padding="16">
        <TextBlock Text="반투명 아크릴 사이드 영역"
                   Style="{ThemeResource BodyStrongTextBlockStyle}" />
    </Border>

    <Grid Grid.Column="1"
          Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"
          Padding="24">
        <TextBlock Text="불투명 기본 콘텐츠 영역"
                   Style="{ThemeResource TitleTextBlockStyle}" />
    </Grid>
</Grid>
```

> **참고**: `AcrylicBrush`를 사용할 때는 반드시 **`FallbackColor`**를 지정하세요. 절전 모드(Battery Saver), 투명도 효과 끄기 설정, 또는 창이 비활성화(unfocused)된 상태에서는 시스템이 아크릴 대신 `FallbackColor`의 단색을 렌더링합니다.

### UWP에서 Mica를 사용할 수 없는 이유와 대안

Windows 11의 기본 창 배경 머티리얼인 **Mica**(`MicaBackdrop`)는 **WinUI 3(Windows App SDK)**에 도입된 API이며, UWP XAML(`Windows.UI.Xaml`)에서는 기본 제공되지 않습니다. 기존 UWP 앱에서 Mica와 유사한 차분하고 현대적인 계층감을 구현하려면 다음 대안을 권장합니다.

1. **WinUI 2 표면 브러시 조합**: `ApplicationPageBackgroundThemeBrush` 대신 `LayerFillColorDefaultBrush`, `CardBackgroundFillColorDefaultBrush`, `CardStrokeColorDefaultBrush` 같은 WinUI 2 토큰으로 배경과 카드 사이의 미묘한 명도 차이를 만듭니다.
2. **절제된 아크릴 적용**: 전체 본문이 아닌 `NavigationView`의 탐색 창이나 상단 헤더에만 `TintOpacity`와 `TintLuminosityOpacity`를 높게 조정한 `AcrylicBrush`를 적용합니다.
3. **장기 전환 고려**: 네이티브 Mica(`MicaBackdrop`)와 Windows 11 최신 창 제어 API가 꼭 필요한 신규 앱이라면 17장에서 다루는 WinUI 3(Windows App SDK) 전환을 검토하세요.

### Reveal Highlight의 현재 위치

초기 Windows 10 Fluent Design에서 유행했던 **Reveal Highlight**는 마우스 커서 주변의 버튼 테두리와 배경을 은은하게 밝히는 효과였습니다. 그러나 **Windows 11과 WinUI 2.6 이후** 디자인 언어가 개편되면서 Reveal 효과는 대부분 제거되었고, 현재는 미세한 배경색 변화와 깔끔한 1px 테두리(`CardStrokeColorDefaultBrush`)로 대체되었습니다. 기존 UWP 프로젝트를 유지보수하다 `RevealBackgroundBrush`나 `ButtonRevealStyle`을 발견하면, WinUI 2 최신 스타일(`DefaultButtonStyle` 등)로 점진적으로 정리하는 것이 좋습니다.

## 8.5 아이콘 시스템: SymbolIcon과 FontIcon

UWP에서는 해상도 독립적이고 테마 색상을 자동 추적하는 벡터/폰트 기반 아이콘을 우선 사용합니다.

| 아이콘 클래스 | 사용 방식 | 장점 / 특징 |
| :--- | :--- | :--- |
| `SymbolIcon` | `Symbol="Save"` 열거형 지정 | 코드가 간결하고 자동완성 지원(기본 아이콘 셋 한정) |
| `FontIcon` | `Glyph="&#xE74E;"` 유니코드 지정 | `Segoe MDL2 Assets` / `Segoe Fluent Icons`의 수천 개 아이콘 모두 사용 가능 |
| `PathIcon` | `Data="M0,0 L10,10..."` | 브랜드 로고나 커스텀 단색 벡터 아이콘 표현 |
| `BitmapIcon` | `UriSource="ms-appx:///..."` | PNG 기반 단색 마스크 아이콘 |

```xml
<StackPanel Orientation="Horizontal" Spacing="20">
    <!-- SymbolIcon: 자주 쓰는 표준 아이콘 -->
    <SymbolIcon Symbol="Home" />
    <SymbolIcon Symbol="Save" />
    <SymbolIcon Symbol="Setting" />

    <!-- FontIcon: Segoe MDL2 Assets / Fluent Icons 글리프 직접 지정 -->
    <FontIcon FontFamily="{ThemeResource SymbolThemeFontFamily}"
              Glyph="&#xE896;"
              FontSize="20" />

    <!-- AppBarButton 등에서 아이콘과 라벨 조합 -->
    <Button>
        <StackPanel Orientation="Horizontal" Spacing="8">
            <FontIcon Glyph="&#xE710;" FontSize="14" />
            <TextBlock Text="새 항목" />
        </StackPanel>
    </Button>
</StackPanel>
```

> **팁**: `FontIcon`의 `FontFamily`에 `"Segoe Fluent Icons"`를 직접 적으면 해당 폰트가 없는 Windows 10 PC에서 아이콘이 네모(□)로 깨질 수 있습니다. `{ThemeResource SymbolThemeFontFamily}`를 사용하면 Windows 10에서는 `Segoe MDL2 Assets`, Windows 11에서는 `Segoe Fluent Icons`가 자동으로 선택되어 호환성이 유지됩니다.

## 8.6 제목 표시줄 확장(ExtendViewIntoTitleBar) 기초

제목 표시줄 영역까지 앱의 배경과 `NavigationView`가 자연스럽게 이어지도록 확장하면 현대적인 Windows 앱 느낌이 살아납니다.

```csharp
using Windows.ApplicationModel.Core;
using Windows.UI;
using Windows.UI.ViewManagement;

private void ConfigureCustomTitleBar()
{
    var coreTitleBar = CoreApplication.GetCurrentView().TitleBar;
    coreTitleBar.ExtendViewIntoTitleBar = true;

    var titleBar = ApplicationView.GetForCurrentView().TitleBar;
    titleBar.ButtonBackgroundColor = Colors.Transparent;
    titleBar.ButtonInactiveBackgroundColor = Colors.Transparent;
}
```

이 메서드를 `MainPage` 생성자나 `App.OnLaunched`에서 호출한 뒤, 상단에 드래그 가능한 영역(`Window.Current.SetTitleBar(AppTitleBar)`)을 지정해 두면 사용자가 창을 자연스럽게 이동하고 최소화·최대화할 수 있습니다.

## 8.7 ThemeShadow와 깊이감(Elevation) 표현

Fluent Design에서는 색상뿐 아니라 그림자(Z축 높이)로 요소 간의 계층을 표현합니다. UWP에서는 `ThemeShadow`를 `UIElement.Shadow`에 연결하고, `Translation`의 Z 값을 지정해 카드나 플로팅 버튼에 자연스러운 그림자를 줄 수 있습니다.

```xml
<Page.Resources>
    <ThemeShadow x:Name="CardShadow" />
</Page.Resources>

<Grid x:Name="BackgroundGrid" Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <Border x:Name="FloatingCard"
            Width="280"
            Padding="20"
            CornerRadius="8"
            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
            Shadow="{StaticResource CardShadow}"
            Translation="0,0,24">
        <TextBlock Text="Z축 24 epx 위에 떠 있는 카드" />
    </Border>
</Grid>
```

코드 비하인드에서는 그림자를 받을 대상(`Receivers`)을 등록해야 그림자가 화면에 표시됩니다.

```csharp
public MainPage()
{
    this.InitializeComponent();
    CardShadow.Receivers.Add(BackgroundGrid);
}
```

> **참고**: `Receivers`에 배경 요소를 등록하지 않으면 `ThemeShadow`가 적용되지 않은 것처럼 보입니다. 또한 `FloatingCard`와 배경 요소가 서로 형제 관계여야 그림자가 정상적으로 투영됩니다.

## 8.8 스타일·리소스 작성 시 흔한 실수

1. **고정 색상 하드코딩**: `Foreground="Black"`을 적으면 다크 모드에서 검은 배경 위 검은 글씨가 되어 읽을 수 없습니다. 항상 `{ThemeResource TextFillColorPrimaryBrush}` 같은 시맨틱 브러시를 사용하세요.
2. **과도한 아크릴 남용**: 본문 전체나 스크롤되는 긴 리스트 배경에 `AcrylicBrush`를 겹쳐 사용하면 렌더링 성능과 텍스트 가독성이 모두 저하됩니다.
3. **고대비 테마 미검증**: `ThemeDictionaries`에 `Light`와 `Dark`만 정의하고 `HighContrast`를 빠뜨리면 접근성 요구 사항을 충족하지 못할 수 있습니다.

## 요약

- 색상·브러시는 런타임 테마 전환을 지원하는 **`ThemeResource`**, 변하지 않는 크기·스타일은 **`StaticResource`**로 참조합니다.
- `App.xaml`의 `ThemeDictionaries`에 `Light`, `Dark`, `HighContrast` 리소스를 정의하면 브랜드 색상을 유지하면서도 모든 테마에 대응할 수 있습니다.
- 실행 중 테마를 바꿀 때는 `Window.Current.Content`의 `RequestedTheme`을 변경합니다.
- UWP에서는 `AcrylicBrush`(`FallbackColor` 필수)를 활용해 깊이감을 표현하며, WinUI 3 전용인 `Mica` 대신 WinUI 2의 표면 계층 브러시(`CardBackgroundFillColorDefaultBrush` 등)를 조합합니다.
- `FontIcon`에는 `{ThemeResource SymbolThemeFontFamily}`를 지정해 Windows 10과 Windows 11 모두에서 아이콘이 깨지지 않도록 합니다.

## 연습문제

1. `StaticResource`와 `ThemeResource`의 동작 차이를 런타임 테마 변경 관점에서 설명하고, 각각에 적합한 리소스 예시를 3가지씩 들어보세요.
2. `App.xaml`의 `ThemeDictionaries`에 `Light`, `Dark`, `HighContrast` 3가지 테마를 모두 포함하는 커스텀 배지 배경·글자 브러시를 정의하세요.
3. `ToggleSwitch`를 조작하면 `Window.Current.Content`의 `RequestedTheme`이 `Light`와 `Dark` 사이를 즉시 전환하는 페이지 예제를 작성하세요.
4. `AcrylicBrush`에서 `HostBackdrop`과 `Backdrop`의 차이를 설명하고, `FallbackColor`를 반드시 지정해야 하는 상황을 2가지 이상 서술하세요.
5. `SymbolIcon`과 `FontIcon`의 장단점을 비교하고, `FontIcon` 사용 시 Windows 10과 Windows 11 호환성을 유지하는 방법을 코드로 작성하세요.

---

📖 [◀ 이전: 7장. 페이지 내비게이션과 NavigationView](ch07-페이지내비게이션과NavigationView.md) | [목차](00-목차.md) | [다음: 9장. x:Bind와 데이터 바인딩 심화 ▶](ch09-xBind와데이터바인딩심화.md)
