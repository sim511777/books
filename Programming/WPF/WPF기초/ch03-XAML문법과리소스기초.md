# 3장. XAML 문법과 리소스 기초

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 레이아웃 패널과 반응형 배치 ▶](ch04-레이아웃패널과반응형배치.md)

---

XAML(Extensible Application Markup Language)은 겉보기에는 HTML이나 일반 XML처럼 보이지만, 실제로는 **.NET 객체를 생성하고 프로퍼티를 설정하며 계층 구조를 조립하는 언어**입니다. XAML의 `<Button Content="확인" Width="100" />` 태그는 C#의 `new Button { Content = "확인", Width = 100 }`과 정확히 대응됩니다.

이 장에서는 XAML의 네임스페이스 규칙, 속성 구문과 프로퍼티 요소 구문, 문자열을 풍부한 .NET 객체로 바꾸는 타입 변환기(Type Converter), WPF 고유의 첨부 프로퍼티(Attached Property), 그리고 색상·브러시·문자열 등을 재사용하기 위한 마크업 확장(`StaticResource` vs `DynamicResource`)과 리소스 딕셔너리를 체계적으로 익힙니다.

---

## 3.1 XAML의 기본 원리와 네임스페이스

WPF의 모든 XAML 파일 루트 태그에는 여러 개의 `xmlns` 선언이 붙습니다.

```xml
<Window x:Class="MyApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MyApp"
        xmlns:models="clr-namespace:MyApp.Models"
        mc:Ignorable="d"
        Title="XAML 네임스페이스" Height="300" Width="400">
    <!-- UI 요소 -->
</Window>
```

이 URL들은 실제로 인터넷에 접속해 파일을 내려받는 주소가 아니라, 여러 .NET 네임스페이스를 묶어 식별하는 **고유 식별자(URI)**입니다.

| 접두사 | URI / 매핑 | 역할 |
| :--- | :--- | :--- |
| (기본 없음) | `http://schemas.microsoft.com/winfx/2006/xaml/presentation` | `Window`, `Button`, `Grid`, `SolidColorBrush` 등 WPF 핵심 컨트롤 및 클래스 |
| `x:` | `http://schemas.microsoft.com/winfx/2006/xaml` | XAML 언어 자체 기능 (`x:Class`, `x:Name`, `x:Key`, `x:Static`, `x:Null`, `x:Type`) |
| `d:` | `http://schemas.microsoft.com/expression/blend/2008` | Visual Studio 디자이너 전용 속성 (`d:DesignWidth`, `d:DataContext`) |
| `mc:` | `http://schemas.openxmlformats.org/markup-compatibility/2006` | `mc:Ignorable="d"`와 함께 써서 런타임에는 `d:` 속성을 무시하도록 지시 |
| `local:` | `clr-namespace:MyApp` | 현재 프로젝트의 사용자 정의 C# 네임스페이스 참조 |

### 외부 어셈블리의 네임스페이스 참조하기

다른 클래스 라이브러리(예: `MyApp.Shared.dll`)에 있는 컨트롤이나 컨버터를 XAML에서 쓰려면 `;assembly=`를 덧붙입니다.

```xml
xmlns:shared="clr-namespace:MyApp.Shared.Controls;assembly=MyApp.Shared"
```

---

## 3.2 객체 생성과 프로퍼티 설정 구문

XAML에서 프로퍼티에 값을 넣는 방법은 크게 세 가지입니다.

### 1. 속성 구문(Attribute Syntax)

가장 간결한 방식이며, 문자열이나 숫자로 표현할 수 있는 단순 값에 사용합니다.

```xml
<Button Content="저장" Width="100" Height="32" Background="#2563EB" Foreground="White" />
```

### 2. 프로퍼티 요소 구문(Property Element Syntax)

복잡한 객체(그라디언트 브러시, 도형, 여러 줄의 레이아웃 등)를 프로퍼티에 대입할 때는 `<타입명.프로퍼티명>` 형태의 자식 태그를 사용합니다.

```xml
<Button Width="160" Height="44" Foreground="White" BorderThickness="0">
    <Button.Content>
        <StackPanel Orientation="Horizontal">
            <TextBlock Text="★ " Foreground="#FACC15" />
            <TextBlock Text="즐겨찾기" />
        </StackPanel>
    </Button.Content>
    <Button.Background>
        <LinearGradientBrush StartPoint="0,0" EndPoint="1,0">
            <GradientStop Color="#2563EB" Offset="0.0" />
            <GradientStop Color="#4F46E5" Offset="1.0" />
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

### 3. 콘텐츠 프로퍼티(Content Property)

매번 `<Button.Content>`나 `<StackPanel.Children>`을 적으면 XAML이 지나치게 길어집니다. 그래서 WPF 클래스들은 `[ContentProperty("...")]` 특성으로 **기본 콘텐츠 프로퍼티**를 지정해 둡니다.

- `Window`, `Button`, `ContentControl`: `Content`
- `Panel`(`Grid`, `StackPanel` 등): `Children`
- `Border`: `Child` (오직 1개의 자식만 허용)
- `TextBlock`: `Inlines` (`Text`)
- `ItemsControl`(`ListBox`, `ComboBox`): `Items`

덕분에 다음과 같이 깔끔하게 줄여 쓸 수 있습니다.

```xml
<Border CornerRadius="8" Background="#F1F5F9" Padding="12">
    <StackPanel>
        <TextBlock Text="안내" FontWeight="Bold" />
        <Button Content="닫기" Margin="0,8,0,0" />
    </StackPanel>
</Border>
```

### `x:Name` vs `x:Key`

초보자가 자주 헷갈리는 두 XAML 지시자입니다.

- **`x:Name`**: C# 코드 비하인드에서 필드로 참조할 수 있도록 **요소에 이름**을 붙입니다. (대부분의 컨트롤은 `Name` 프로퍼티와 동일하게 동작합니다.)
- **`x:Key`**: `ResourceDictionary` 안에서 리소스를 저장하고 꺼내 쓸 때 사용하는 **고유 키(사전 키)**입니다.

---

## 3.3 타입 변환기(Type Converter)

앞선 예제에서 `Background="#2563EB"`, `Margin="10,20,10,5"`, `StartPoint="0,0"`처럼 모든 값을 **문자열**로 작성했는데도, 런타임에는 `SolidColorBrush`, `Thickness`, `Point` 타입의 .NET 객체로 정확히 변환되었습니다. 이를 가능하게 해 주는 것이 **타입 변환기(Type Converter)**입니다.

WPF에서 자주 쓰이는 타입 변환기 예시는 다음과 같습니다.

| XAML 문자열 | 변환되는 .NET 타입 | 의미 |
| :--- | :--- | :--- |
| `Background="RoyalBlue"` 또는 `"#2563EB"` | `Brush` (`SolidColorBrush`) | 단색 브러시 생성 |
| `Margin="12"` | `Thickness(12, 12, 12, 12)` | 상하좌우 모두 12 DIP |
| `Margin="12,8"` | `Thickness(12, 8, 12, 8)` | 좌우 12, 상하 8 DIP |
| `Margin="10,20,30,40"` | `Thickness(10, 20, 30, 40)` | 좌, 상, 우, 하 순서 |
| `CornerRadius="8,8,0,0"` | `CornerRadius` | 좌상, 우상, 우하, 좌하 순서 |
| `Cursor="Hand"` | `Cursor` | 손가락 모양 마우스 커서 |
| `FontWeight="SemiBold"` | `FontWeight` | 글꼴 굵기 |
| `Width="Auto"` | `double.NaN` | 콘텐츠 크기에 맞춤 |
| `Grid.ColumnDefinitions`의 `"2*"` | `GridLength(2, GridUnitType.Star)` | 남은 공간의 비율 배분 |

> **참고**: `Margin`과 `Padding`의 네 값 순서는 CSS(`상, 우, 하, 좌`)와 **다릅니다.** WPF에서는 **`좌, 상, 우, 하` (`Left, Top, Right, Bottom`)** 순서이므로 웹 개발 경험이 있다면 특히 주의해야 합니다.

### 문자 이스케이프와 공백 처리

XAML은 XML 기반이므로 특수 문자는 이스케이프 엔티티를 사용해야 합니다.
- `<` → `&lt;`
- `>` → `&gt;`
- `&` → `&amp;`
- `"` → `&quot;`

속성 값의 맨 앞이 중괄호 `{`로 시작하면 XAML 파서는 이를 **마크업 확장**으로 해석합니다. 만약 리터럴 문자열 `"{알림}"`을 그대로 `Text`에 넣고 싶다면 앞에 `{}`를 붙여 이스케이프합니다.

```xml
<TextBlock Text="{}{알림} 새 메시지가 도착했습니다." />
```

---

## 3.4 첨부 프로퍼티(Attached Property) 기초

XAML을 읽다 보면 아래처럼 `버튼(Button)`에 `Grid.Row`나 `Canvas.Left` 같은 속성이 붙어 있는 모습을 자주 보게 됩니다.

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>

    <TextBlock Grid.Row="0" Text="제목 영역" />
    <Button Grid.Row="1" Content="본문 버튼" />
</Grid>
```

`Button` 클래스 자체에는 `Row`라는 프로퍼티가 존재하지 않습니다. `Grid`가 **"내 안에 들어오는 자식 요소들에게 부착할 수 있는 추가 정보"**로 `Grid.Row`와 `Grid.Column`을 정의해 둔 것입니다. 이를 **첨부 프로퍼티(Attached Property)**라고 합니다.

C# 코드로 표현하면 다음과 같은 정적 메서드 호출과 같습니다.

```csharp
Grid.SetRow(myButton, 1);
int row = Grid.GetRow(myButton);
```

첨부 프로퍼티는 레이아웃 패널뿐만 아니라 툴팁(`ToolTipService.ToolTip`), 스크롤(`ScrollViewer.VerticalScrollBarVisibility`), 키보드 이동(`KeyboardNavigation.TabNavigation`) 등 WPF 전역에서 매우 폭넓게 사용됩니다. (7장에서 직접 커스텀 첨부 프로퍼티를 만드는 방법을 다룹니다.)

---

## 3.5 마크업 확장(Markup Extension)

XAML에서 중괄호 `{ ... }`로 감싸진 표현식을 **마크업 확장(Markup Extension)**이라고 합니다. 단순 문자열이 아니라 실행 시점에 특정 객체나 값을 동적으로 계산해 반환하는 문법입니다.

대표적인 내장 마크업 확장은 다음과 같습니다.

| 마크업 확장 | 설명 및 예시 |
| :--- | :--- |
| `{x:Static ...}` | 정적 프로퍼티, 상수, 열거형 값을 참조 (`Text="{x:Static local:AppConstants.AppTitle}"`) |
| `{x:Null}` | 프로퍼티에 명시적으로 `null` 대입 (`Background="{x:Null}"`) |
| `{x:Type ...}` | `typeof(...)`에 해당하는 `Type` 객체 반환 (`TargetType="{x:Type Button}"`) |
| `{Binding ...}` | 데이터 바인딩 연결 (`Text="{Binding UserName}"`) |
| `{StaticResource ...}` | 리소스를 **로드 시점에 한 번** 찾아 대입 |
| `{DynamicResource ...}` | 리소스를 **런타임에 동적으로** 참조(값이 바뀌면 UI 자동 갱신) |

### `{x:Static}` 사용 예제

C#에 정의된 앱 버전이나 상수를 XAML에서 바로 표시할 수 있습니다.

```csharp
namespace MyApp;

public static class AppConstants
{
    public const string AppTitle = "업무 관리 도구";
    public static string Version => "v1.0.0";
}
```

```xml
<TextBlock Text="{x:Static local:AppConstants.AppTitle}" FontSize="18" FontWeight="Bold" />
<TextBlock Text="{x:Static local:AppConstants.Version}" Foreground="#64748B" />
```

---

## 3.6 리소스 시스템: `StaticResource` vs `DynamicResource`

실무 앱에서 색상 코드 `#2563EB`를 수십 개의 XAML 파일에 직접 하드코딩하면, 나중에 브랜드 컬러를 바꾸거나 다크 모드를 지원할 때 모든 파일을 뒤져 수정해야 합니다. WPF의 **리소스(Resource)** 시스템을 사용하면 색상, 브러시, 폰트 크기, 여백, 스타일, 데이터 템플릿을 한곳에 정의하고 이름으로 재사용할 수 있습니다.

### 리소스 정의 위치와 탐색 범위

리소스는 어떤 `FrameworkElement`의 `.Resources` 컬렉션에든 넣을 수 있습니다. 일반적으로 다음 세 계층에 정의합니다.

1. **개별 컨트롤/패널** (`StackPanel.Resources`): 해당 패널과 그 자식 안에서만 사용 가능
2. **창 단위** (`Window.Resources`): 해당 창 내부 전체에서 사용 가능
3. **애플리케이션 전역** (`App.xaml`의 `Application.Resources`): 앱의 모든 창에서 사용 가능

XAML 파서가 `{StaticResource PrimaryBrush}`를 만나면, 현재 요소에서 시작해 **논리적 트리를 따라 부모 방향으로 올라가며** 가장 먼저 발견한 키(`PrimaryBrush`)를 사용합니다. `Window.Resources`에도 없으면 `Application.Resources`, 그다음은 시스템 리소스 순으로 찾습니다.

```xml
<Window x:Class="MyApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sys="clr-namespace:System;assembly=mscorlib"
        Title="리소스 예제" Width="440" Height="280">
    <Window.Resources>
        <Color x:Key="BrandColor">#2563EB</Color>
        <SolidColorBrush x:Key="BrandBrush" Color="{StaticResource BrandColor}" />
        <SolidColorBrush x:Key="CardBgBrush" Color="#F8FAFC" />
        <Thickness x:Key="CardPadding">16</Thickness>
        <sys:Double x:Key="HeadingFontSize">18</sys:Double>
    </Window.Resources>

    <Border Background="{DynamicResource CardBgBrush}"
            Padding="{StaticResource CardPadding}"
            Margin="20"
            CornerRadius="10"
            BorderBrush="{DynamicResource BrandBrush}"
            BorderThickness="1">
        <StackPanel>
            <TextBlock Text="리소스 재사용 예제"
                       FontSize="{StaticResource HeadingFontSize}"
                       FontWeight="Bold"
                       Foreground="{DynamicResource BrandBrush}" />
            <Button Content="테마 색상 바꾸기"
                    Margin="0,16,0,0"
                    Padding="12,8"
                    Foreground="White"
                    Background="{DynamicResource BrandBrush}"
                    BorderThickness="0"
                    Click="ChangeTheme_Click" />
        </StackPanel>
    </Border>
</Window>
```

> **주의**: `{StaticResource ...}`는 **참조하는 시점보다 먼저(위쪽에) 정의**되어 있어야 합니다. 같은 파일에서 리소스 정의가 사용 위치보다 아래에 있으면 XAML 로드 시 예외가 발생합니다. 반면 `{DynamicResource ...}`는 실제 렌더링/변경 시점에 조회하므로 순서 제약이 덜합니다.

### `StaticResource`와 `DynamicResource`의 차이

| 비교 항목 | `StaticResource` | `DynamicResource` |
| :--- | :--- | :--- |
| 조회 시점 | XAML 로드 시 **딱 한 번** | 런타임에 리소스가 바뀔 때마다 **다시 조회** |
| 성능 | 빠름 (오버헤드 거의 없음) | 약간의 조회 비용 발생 |
| 런타임 리소스 교체 반영 | **반영되지 않음** | **즉시 반영됨** |
| 리소스 미존재 시 | 즉시 `XamlParseException` 발생 | 예외 없이 무시(속성 기본값 유지) |
| 적합한 용도 | 변하지 않는 고정 값, 스타일, 컨버터 | **라이트/다크 테마 전환**, 다국어 문자열, OS 테마 색상 |

앞선 XAML의 버튼 클릭 핸들러에서 `Resources["BrandBrush"]`를 런타임에 교체해 보겠습니다.

```csharp
using System.Windows;
using System.Windows.Media;

namespace MyApp;

public partial class MainWindow : Window
{
    private bool _isBlue = true;

    public MainWindow()
    {
        InitializeComponent();
    }

    private void ChangeTheme_Click(object sender, RoutedEventArgs e)
    {
        _isBlue = !_isBlue;

        var newBrush = _isBlue
            ? new SolidColorBrush(Color.FromRgb(0x25, 0x63, 0xEB))
            : new SolidColorBrush(Color.FromRgb(0x05, 0x96, 0x69));

        // DynamicResource로 참조한 모든 요소의 색상이 즉시 바뀝니다!
        Resources["BrandBrush"] = newBrush;
    }
}
```

이 코드에서 `Border.BorderBrush`, `TextBlock.Foreground`, `Button.Background`는 모두 `{DynamicResource BrandBrush}`로 연결되어 있으므로, 버튼을 누를 때마다 세 곳의 색상이 동시에 파란색(`#2563EB`)과 초록색(`#059669`)으로 전환됩니다. 만약 `{StaticResource BrandBrush}`를 사용했다면 색상이 전혀 바뀌지 않습니다.

---

## 3.7 `ResourceDictionary`로 리소스 분리하기

프로젝트가 커지면 `App.xaml`에 모든 리소스를 몰아넣기 어렵습니다. 이때 **리소스 딕셔너리(Resource Dictionary)** XAML 파일로 주제별로 분리한 뒤 `MergedDictionaries`로 합칩니다.

### `Resources/Colors.xaml`

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <SolidColorBrush x:Key="PrimaryBrush" Color="#2563EB" />
    <SolidColorBrush x:Key="SurfaceBrush" Color="#FFFFFF" />
    <SolidColorBrush x:Key="TextPrimaryBrush" Color="#0F172A" />
    <SolidColorBrush x:Key="BorderBrush" Color="#E2E8F0" />
</ResourceDictionary>
```

### `App.xaml`에서 병합하기

```xml
<Application x:Class="MyApp.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Resources/Colors.xaml" />
                <ResourceDictionary Source="Resources/Styles.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

> **팁**: `MergedDictionaries`에서 같은 키가 여러 파일에 중복 정의되어 있으면 **나중에 추가된(아래쪽) 딕셔너리**가 우선합니다. 이 원리를 활용하면 16장에서 다룰 **라이트/다크 테마 전환**이나 **다국어 문자열 교체**를 몇 줄의 코드만으로 깔끔하게 구현할 수 있습니다.

---

## 요약

- **XAML**은 XML 문법으로 .NET 객체 트리를 조립하는 선언적 언어이며, 기본 `xmlns`는 WPF 컨트롤을, `xmlns:x`는 XAML 언어 기능을, `clr-namespace:`는 사용자 정의 C# 네임스페이스를 가리킵니다.
- 프로퍼티는 **속성 구문**, **프로퍼티 요소 구문**, **콘텐츠 프로퍼티**의 세 가지 방식으로 설정하며, **타입 변환기**가 문자열을 `Brush`, `Thickness`, `GridLength` 등의 객체로 자동 변환합니다.
- WPF의 `Margin`/`Padding` 네 값 순서는 **`좌, 상, 우, 하`**입니다.
- **첨부 프로퍼티**(`Grid.Row`, `Canvas.Left` 등)는 부모 컨테이너가 자식 요소에 부여하는 확장 속성입니다.
- 리소스는 **`StaticResource`**(로드 시 1회 조회, 빠름)와 **`DynamicResource`**(런타임 변경 자동 반영, 테마 전환용)로 구분해 사용하며, 규모가 커지면 `ResourceDictionary`와 `MergedDictionaries`로 분리해 관리합니다.

---

## 연습문제

1. **구문 변환**: 다음 C# 코드와 동일한 UI를 생성하는 XAML 코드를 작성해 보세요(단, `StackPanel`의 콘텐츠 프로퍼티와 `Thickness` 타입 변환기를 활용하세요).
   ```csharp
   var panel = new StackPanel { Margin = new Thickness(16, 12, 16, 12) };
   panel.Children.Add(new TextBlock { Text = "환영합니다", FontSize = 20 });
   panel.Children.Add(new Button { Content = "시작", Margin = new Thickness(0, 8, 0, 0) });
   ```

2. **`x:Name`과 `x:Key`**: `x:Name`과 `x:Key`의 용도 차이를 설명하고, `ResourceDictionary` 안에 정의된 `SolidColorBrush`에 `x:Name` 대신 `x:Key`를 사용해야 하는 이유를 정리해 보세요.

3. **순서 주의**: XAML에서 `Margin="4, 8, 12, 16"`으로 지정했을 때, 왼쪽·위·오른쪽·아래 여백은 각각 몇 DIP인지 적고, CSS의 `margin: 4px 8px 12px 16px;`와 어떻게 다른지 비교해 보세요.

4. **마크업 확장**: `{StaticResource}`와 `{DynamicResource}`의 차이를 **조회 시점**, **성능**, **런타임 변경 반영 여부** 세 가지 기준으로 비교하고, 각각이 어울리는 실무 사례를 2가지씩 들어 보세요.

5. **실습**: 3.6절의 예제에서 `Resources["BrandBrush"]`뿐만 아니라 `Resources["CardBgBrush"]`도 함께 변경하도록 수정해 **라이트 모드 ↔ 다크 모드** 토글 버튼을 구현해 보세요(힌트: 다크 모드일 때 `CardBgBrush`는 `#1E293B`, 텍스트 색상은 `#F8FAFC`로 변경).

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 레이아웃 패널과 반응형 배치 ▶](ch04-레이아웃패널과반응형배치.md)
