# 4장. XAML 기초와 리소스 시스템

📖 [◀ 이전: 3장. Window 생명주기와 AppWindow](ch03-Window생명주기와AppWindow.md) | [목차](00-목차.md) | [다음: 5장. 레이아웃 패널과 반응형 UI ▶](ch05-레이아웃패널과반응형UI.md)

---

WinUI 3 애플리케이션의 사용자 인터페이스는 **XAML(eXtensible Application Markup Language)**로 선언하고, 동작 로직은 C#으로 구현합니다. XAML을 제대로 이해하면 UI 구조를 깔끔하게 유지할 수 있을 뿐만 아니라, 라이트·다크 테마 자동 전환, 일관된 디자인 토큰(색상·여백·글꼴) 관리, 재사용 가능한 스타일 아키텍처를 손쉽게 구축할 수 있습니다.

이 장에서는 WinUI 3 XAML의 핵심 문법과 네임스페이스 규칙, `x:Name`과 코드 비하인드의 연결 원리, 그리고 **`StaticResource`와 `ThemeResource`의 결정적 차이** 및 리소스 딕셔너리 활용법을 실전 예제와 함께 살펴보겠습니다.

---

## 4.1 XAML 기본 문법과 네임스페이스

XAML은 XML 기반의 객체 선언 언어입니다. XAML의 모든 태그는 실제로는 .NET / WinRT 클래스의 인스턴스 생성에 대응하며, 특성은 해당 클래스의 속성이나 이벤트 핸들러에 대응합니다.

### 핵심 XML 네임스페이스

일반적인 WinUI 3 페이지나 창의 루트 요소에는 다음과 같은 네임스페이스 선언이 들어갑니다.

```xml
<Page
    x:Class="HelloWinUI3.Views.HomePage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:HelloWinUI3.Views"
    xmlns:controls="using:HelloWinUI3.Controls"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">
```

| 접두사 | 의미 |
|---|---|
| 기본 (`xmlns`) | WinUI 3 표준 UI 컨트롤과 타입(`Microsoft.UI.Xaml.*`) |
| `xmlns:x` | XAML 언어 자체 기능(`x:Class`, `x:Name`, `x:Key`, `x:Bind`, `x:Load`) |
| `xmlns:local` | 현재 프로젝트의 C# 네임스페이스 (`using:` 구문 사용 — WPF의 `clr-namespace:`와 다름) |
| `xmlns:d` / `xmlns:mc` | 디자인 타임 힌트용 네임스페이스 (`mc:Ignorable="d"`로 런타임에 무시됨) |

> **참고**: WPF에서 넘어온 개발자가 가장 자주 하는 실수 중 하나가 `clr-namespace:`를 그대로 사용하는 것입니다. WinUI 3에서는 반드시 **`using:네임스페이스명`** 형식을 써야 합니다.

### 속성 요소 구문과 첨부 속성(Attached Property)

간단한 문자열·숫자 값은 XML 특성으로 작성하지만, 브러시나 복잡한 객체 계층은 **속성 요소 구문(`<클래스.속성>`)**으로 작성합니다.

```xml
<!-- 특성 구문 -->
<Button Content="저장" Width="120" Margin="0,8,0,0" />

<!-- 속성 요소 구문 -->
<Button Width="120">
    <Button.Background>
        <SolidColorBrush Color="#0F6CBD" />
    </Button.Background>
    <Button.Content>
        <StackPanel Orientation="Horizontal" Spacing="6">
            <FontIcon Glyph="&#xE74E;" FontSize="14" />
            <TextBlock Text="저장" />
        </StackPanel>
    </Button.Content>
</Button>
```

또한 **`Grid.Row="1"`**, **`Grid.Column="0"`**, **`Canvas.Left="24"`**처럼 부모 패널이 자식 요소의 배치 정보를 읽기 위해 부여하는 속성을 **첨부 속성(Attached Property)**이라고 합니다.

---

## 4.2 `x:Class`, `x:Name`과 코드 비하인드 연결

XAML 파일(`MainPage.xaml`)과 C# 코드 비하인드(`MainPage.xaml.cs`)는 컴파일 시 하나의 **`partial` 클래스**로 병합됩니다.

- **`x:Class="HelloWinUI3.MainPage"`**: 이 XAML이 어느 C# 클래스와 짝을 이루는지 지정합니다.
- **`x:Name="StatusText"`**: 해당 UI 요소를 코드 비하인드에서 직접 참조할 수 있는 필드(`private TextBlock StatusText;`)를 자동 생성합니다.

```xml
<Grid Padding="24" RowSpacing="12">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <TextBox
        x:Name="NameInput"
        Grid.Row="0"
        Header="사용자 이름"
        PlaceholderText="이름을 입력하세요" />

    <StackPanel Grid.Row="1" Orientation="Horizontal" Spacing="12">
        <Button
            Content="확인"
            Style="{StaticResource AccentButtonStyle}"
            Click="ConfirmButton_Click" />
        <TextBlock
            x:Name="GreetingText"
            VerticalAlignment="Center" />
    </StackPanel>
</Grid>
```

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;

namespace HelloWinUI3;

public sealed partial class MainPage : Page
{
    public MainPage()
    {
        this.InitializeComponent();
    }

    private void ConfirmButton_Click(object sender, RoutedEventArgs e)
    {
        var name = NameInput.Text.Trim();
        GreetingText.Text = string.IsNullOrEmpty(name)
            ? "이름을 먼저 입력해 주세요."
            : $"{name}님, 환영합니다!";
    }
}
```

### 주의 사항

- **`InitializeComponent()` 호출 순서**: `NameInput`이나 `GreetingText` 같은 `x:Name` 필드는 `InitializeComponent()`가 실행될 때 초기화됩니다. 그보다 먼저 접근하면 `NullReferenceException`이 발생합니다.
- **모든 요소에 `x:Name`을 붙이지 않기**: 코드 비하인드에서 직접 제어하거나 9장의 `x:Bind` 대상이 되는 요소에만 `x:Name`을 부여하는 것이 성능과 가독성 면에서 유리합니다.

---

## 4.3 리소스 시스템과 탐색 순서

리소스(`ResourceDictionary`)는 색상, 브러시, 여백(`Thickness`), 스타일(`Style`), 데이터 템플릿(`DataTemplate`)처럼 앱 전반에서 재사용하는 값을 한곳에 모아 관리하는 메커니즘입니다.

리소스 키를 찾을 때는 **가장 가까운 요소에서 바깥쪽으로** 탐색합니다.

1. 현재 요소의 `Resources`
2. 부모 패널/컨트롤의 `Resources` (루트까지 반복)
3. 현재 `Page` 또는 `Window`의 `Resources`
4. `App.xaml`의 `Application.Resources`
5. WinUI 3 기본 시스템 리소스(`XamlControlsResources`)

가장 먼저 일치하는 키를 찾으면 탐색을 멈추므로, 특정 페이지에서만 전역 스타일을 덮어쓰는 것도 자연스럽게 가능합니다.

---

## 4.4 `StaticResource` vs `ThemeResource`

WinUI 3에서 리소스를 참조하는 마크업 확장은 크게 두 가지입니다. **라이트·다크 테마 전환**을 제대로 지원하려면 둘의 차이를 반드시 구분해야 합니다.

| 비교 항목 | `{StaticResource ...}` | `{ThemeResource ...}` |
|---|---|---|
| **값 평가 시점** | XAML 로드 시 **딱 한 번** | 로드 시 + **OS/앱 테마 변경 시 자동 재평가** |
| **라이트·다크 대응** | 자동으로 바뀌지 않음 | 즉시 새 테마 값으로 갱신됨 |
| **성능** | 미세하게 더 빠름 | 테마 전환 추적 비용이 아주 작게 추가됨 |
| **권장 사용처** | `Style`, 크기, `Thickness`, 변하지 않는 `CornerRadius` | 색상, `Brush`, 전경색, 배경색, 테두리색 |

실무에서는 아주 단순한 규칙 하나만 지켜도 대부분의 테마 버그를 예방할 수 있습니다.

> **참고**: **색상(`Color`)과 브러시(`Brush`)에는 항상 `{ThemeResource}`를 사용하고, 스타일(`Style`)·여백(`Thickness`)·폰트 크기 같은 고정 값에는 `{StaticResource}`를 사용하세요.**

```xml
<!-- 올바른 사용 예: 테마 변경 시 배경과 텍스트 색상이 모두 자동 전환됩니다. -->
<Border
    Padding="{StaticResource CardPadding}"
    Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
    BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
    BorderThickness="1"
    CornerRadius="8">
    <TextBlock
        Style="{StaticResource BodyStrongTextBlockStyle}"
        Foreground="{ThemeResource TextFillColorPrimaryBrush}"
        Text="라이트 모드와 다크 모드에서 모두 선명하게 보입니다." />
</Border>
```

---

## 4.5 `ThemeDictionaries`와 커스텀 리소스 파일 분리

앱의 규모가 커지면 모든 리소스를 `App.xaml`에 직접 쌓아 두는 대신 별도 XAML 파일로 분리하고 `MergedDictionaries`로 병합합니다. 이때 `ThemeDictionaries`를 활용하면 라이트·다크·고대비 테마별로 서로 다른 브랜드 색상을 깔끔하게 정의할 수 있습니다.

### 1단계: `Styles/AppStyles.xaml` 생성

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <!-- 테마별 색상 정의 -->
    <ResourceDictionary.ThemeDictionaries>
        <ResourceDictionary x:Key="Light">
            <SolidColorBrush x:Key="BrandSurfaceBrush" Color="#F0F6FC" />
            <SolidColorBrush x:Key="BrandAccentBrush" Color="#0F6CBD" />
        </ResourceDictionary>
        <ResourceDictionary x:Key="Dark">
            <SolidColorBrush x:Key="BrandSurfaceBrush" Color="#1B2A38" />
            <SolidColorBrush x:Key="BrandAccentBrush" Color="#60CDFF" />
        </ResourceDictionary>
        <ResourceDictionary x:Key="HighContrast">
            <SolidColorBrush x:Key="BrandSurfaceBrush" Color="{ThemeResource SystemColorWindowColor}" />
            <SolidColorBrush x:Key="BrandAccentBrush" Color="{ThemeResource SystemColorHighlightColor}" />
        </ResourceDictionary>
    </ResourceDictionary.ThemeDictionaries>

    <!-- 공통 레이아웃 토큰 -->
    <Thickness x:Key="CardPadding">20</Thickness>
    <CornerRadius x:Key="CardCornerRadius">8</CornerRadius>

    <!-- 재사용 가능한 카드 컨테이너 스타일 -->
    <Style x:Key="InfoCardStyle" TargetType="Border">
        <Setter Property="Padding" Value="{StaticResource CardPadding}" />
        <Setter Property="CornerRadius" Value="{StaticResource CardCornerRadius}" />
        <Setter Property="Background" Value="{ThemeResource BrandSurfaceBrush}" />
        <Setter Property="BorderBrush" Value="{ThemeResource CardStrokeColorDefaultBrush}" />
        <Setter Property="BorderThickness" Value="1" />
    </Style>
</ResourceDictionary>
```

### 2단계: `App.xaml`에 병합하기

WinUI 3의 `App.xaml`에는 반드시 `XamlControlsResources`가 포함되어 있어야 기본 Fluent 컨트롤 스타일이 적용됩니다. 커스텀 딕셔너리는 그 아래에 병합합니다.

```xml
<Application
    x:Class="HelloWinUI3.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <XamlControlsResources xmlns="using:Microsoft.UI.Xaml.Controls" />
                <ResourceDictionary Source="Styles/AppStyles.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

### 3단계: 화면에서 커스텀 스타일과 리소스 사용하기

```xml
<Border Style="{StaticResource InfoCardStyle}">
    <StackPanel Spacing="8">
        <TextBlock
            Style="{StaticResource SubtitleTextBlockStyle}"
            Foreground="{ThemeResource BrandAccentBrush}"
            Text="브랜드 카드 컴포넌트" />
        <TextBlock
            Style="{StaticResource BodyTextBlockStyle}"
            Text="Windows 테마를 라이트에서 다크로 전환해 색상이 즉시 바뀌는지 확인해 보세요."
            TextWrapping="Wrap" />
    </StackPanel>
</Border>
```

### 리소스 관리의 모범 사례

- **하드코딩 색상 피하기**: `#FFFFFF`, `#000000`을 XAML에 직접 적으면 다크 모드 전환 시 텍스트가 안 보이게 되는 치명적 버그로 이어집니다. 항상 시스템 또는 커스텀 `ThemeResource`를 사용합니다.
- **의미 기반 키 이름(Semantic Naming)**: `BlueTextBrush` 같은 색상명 기반 이름보다 `BrandAccentBrush`, `WarningSurfaceBrush`처럼 역할 기반 이름을 사용하면 추후 디자인 리뉴얼이 훨씬 쉽습니다.
- **병합 순서 주의**: `MergedDictionaries`에 나중에 추가된 딕셔너리가 앞선 딕셔너리의 같은 키를 덮어씁니다. 따라서 `XamlControlsResources`는 항상 맨 위에 둡니다.

---

## 4.6 스타일 상속(`BasedOn`), 암시적 스타일과 코드에서 리소스 읽기

스타일을 체계적으로 설계하면 중복 XAML을 대폭 줄일 수 있습니다.

### 명시적 스타일과 `BasedOn` 상속

`x:Key`를 가진 스타일은 **명시적 스타일**로, 필요한 컨트롤에만 `{StaticResource ...}`로 지정합니다. 기존 WinUI 3 기본 스타일을 유지하면서 일부 속성만 바꾸고 싶다면 **`BasedOn`**으로 상속합니다.

```xml
<Style
    x:Key="PrimaryFormButtonStyle"
    TargetType="Button"
    BasedOn="{StaticResource AccentButtonStyle}">
    <Setter Property="MinWidth" Value="120" />
    <Setter Property="Padding" Value="16,8" />
    <Setter Property="CornerRadius" Value="6" />
</Style>
```

### 암시적 스타일(Implicit Style)

`x:Key`를 생략하고 `TargetType`만 지정하면 해당 범위 안의 **모든 같은 타입 컨트롤**에 자동으로 스타일이 적용됩니다.

```xml
<Page.Resources>
    <!-- 이 페이지의 모든 TextBlock에 기본 여백을 일괄 적용 -->
    <Style TargetType="TextBlock">
        <Setter Property="TextWrapping" Value="Wrap" />
    </Style>
</Page.Resources>
```

> **참고**: 암시적 스타일을 `App.xaml`에 전역 등록하면 서드파티 컨트롤이나 `NavigationView` 내부 텍스트까지 의도치 않게 영향을 줄 수 있으므로, 특정 `Page`나 `UserControl` 범위 안에 제한해 사용하는 것이 안전합니다.

### C# 코드 비하인드에서 리소스 조회하기

동적으로 UI 요소를 생성하거나 상태를 바꿀 때는 `Application.Current.Resources`에서 `TryGetValue`로 리소스를 안전하게 가져올 수 있습니다.

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Media;

if (Application.Current.Resources.TryGetValue("BrandAccentBrush", out var resource)
    && resource is Brush accentBrush)
{
    StatusLabel.Foreground = accentBrush;
}
```

---

## 요약

- WinUI 3 XAML은 `using:` 구문으로 로컬 C# 네임스페이스를 참조하며, `x:Class`와 `partial` 클래스를 통해 코드 비하인드와 결합됩니다.
- `x:Name`으로 지정한 요소는 `InitializeComponent()` 호출 이후에 코드 비하인드에서 직접 접근할 수 있습니다.
- 리소스는 가장 가까운 요소 → 부모 → 페이지/창 → `App.xaml` → 시스템 기본값 순서로 탐색됩니다.
- **색상/브러시에는 `{ThemeResource}`**, **스타일/여백/크기에는 `{StaticResource}`**를 사용해야 라이트·다크 테마 전환이 매끄럽게 동작합니다.
- `Styles/AppStyles.xaml`처럼 별도 파일로 `ThemeDictionaries`와 `Style`을 분리하고 `App.xaml`의 `MergedDictionaries`에 병합하면 유지보수성이 크게 높아집니다.

---

## 연습문제

1. **네임스페이스 문법**: WPF에서 쓰던 `xmlns:local="clr-namespace:MyApp.Views"`를 WinUI 3 XAML에서 그대로 사용하면 오류가 발생합니다. 올바른 WinUI 3 형식으로 고쳐 보세요.
2. **리소스 탐색**: `App.xaml`과 특정 `Page`의 `Resources`에 모두 `CardPadding`이라는 키가 정의되어 있다면, 해당 `Page` 안의 `Border`는 어느 값을 적용받는지 설명해 보세요.
3. **테마 버그 진단**: 한 개발자가 `Background="{StaticResource CardBackgroundFillColorDefaultBrush}"`로 작성했더니, 앱 실행 중 Windows 테마를 라이트에서 다크로 바꿔도 카드 배경이 하얀색으로 남아 있습니다. 원인과 해결 방법을 설명해 보세요.
4. **스타일 작성**: `Styles/AppStyles.xaml`에 `PrimaryActionButtonStyle`이라는 `Style`을 추가하여, `BasedOn="{StaticResource AccentButtonStyle}"`를 지정하고 `MinWidth="140"`과 `CornerRadius="6"`을 공통 적용해 보세요.
5. **테마 확장**: 4.5절의 `ThemeDictionaries`에 `WarningTextBrush`(라이트: `#9A3412`, 다크: `#FDBA74`)를 추가하고, 이를 사용하는 `TextBlock`을 화면에 배치해 보세요.

---

📖 [◀ 이전: 3장. Window 생명주기와 AppWindow](ch03-Window생명주기와AppWindow.md) | [목차](00-목차.md) | [다음: 5장. 레이아웃 패널과 반응형 UI ▶](ch05-레이아웃패널과반응형UI.md)
