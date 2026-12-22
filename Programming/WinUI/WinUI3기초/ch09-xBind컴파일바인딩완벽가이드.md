# 9장. x:Bind 컴파일 바인딩 완벽 가이드

📖 [◀ 이전: 8장. Mica, Acrylic과 라이트·다크 테마](ch08-MicaAcrylic과라이트다크테마.md) | [목차](00-목차.md) | [다음: 10장. 컬렉션 컨트롤과 UI 가상화 ▶](ch10-컬렉션컨트롤과UI가상화.md)

---

WinUI 3에서 UI와 데이터를 연결하는 가장 현대적이고 빠른 방법은 `{x:Bind}`입니다. WPF나 기존 UWP 초기 코드에서 익숙하게 사용하던 `{Binding}`도 여전히 지원하지만, WinUI 3 공식 문서와 실무에서는 성능, 타입 안정성, 디버깅 편의성 때문에 `{x:Bind}`를 기본 선택지로 삼습니다.

이 장에서는 `{x:Bind}`가 내부적으로 어떻게 동작해 `{Binding}`보다 빠른지 살펴보고, `OneTime`·`OneWay`·`TwoWay` 모드와 이벤트 바인딩, 함수 바인딩, `IValueConverter`, 그리고 지연 로딩을 위한 `x:Load`까지 실무에서 자주 쓰는 패턴을 단계별로 익힙니다.

---

## 9.1 `x:Bind` vs `Binding`: 왜 컴파일 바인딩인가?

`{Binding}`은 런타임에 리플렉션(Reflection)을 이용해 `DataContext` 객체에서 속성 이름을 문자열로 찾습니다. 오타가 있어도 컴파일은 통과하고 앱을 실행해 화면을 열어 보아야 값이 비어 있는 것을 알게 됩니다. 반면 `{x:Bind}`는 XAML 컴파일러가 빌드 시점에 C# 코드를 직접 생성합니다.

생성된 코드는 `obj\x64\Debug\...\*.g.cs` 파일에 저장되며, 일반적인 속성 접근 코드처럼 직접 값을 읽고 씁니다. 따라서 리플렉션 오버헤드가 없고, 속성 이름 오타나 타입 불일치를 빌드 단계에서 바로 잡아 줍니다.

| 비교 항목 | `{x:Bind}` | `{Binding}` |
| --- | --- | --- |
| 해석 시점 | 컴파일 타임 (코드 생성) | 런타임 (리플렉션) |
| 기본 데이터 컨텍스트 | 현재 `Page` / `UserControl` / `DataTemplate`의 `x:DataType` | `FrameworkElement.DataContext` |
| 기본 `Mode` | `OneTime` | `OneWay` |
| 타입 검사 | 빌드 시 강타입 검사 | 런타임 변환/오류(Output 창 경고) |
| 성능 | 매우 우수 (직접 메서드 호출) | 상대적으로 느림 (리플렉션·박싱) |
| 함수·이벤트 바인딩 | 직접 지원 | 미지원 (커맨드 등 우회 필요) |
| `UpdateSourceTrigger` | 지원 (`LostFocus`, `PropertyChanged`) | 지원 (`LostFocus`, `PropertyChanged`, `Explicit`) |
| `DataTemplate` 사용 | `x:DataType` 필수 지정 | `DataContext` 자동 상속 |

> **참고**: `{x:Bind}`가 `DataContext`를 바라보지 않는다는 점은 WPF 출신 개발자가 가장 먼저 겪는 차이입니다. `Page`의 코드 비하인드에 `ViewModel` 프로퍼티가 있다면 `{x:Bind ViewModel.Title}`처럼 페이지 자신을 기준으로 경로를 적습니다.

### DataContext와 x:Bind가 만나는 지점

다음 예제는 같은 `UserProfile` 정보를 `{x:Bind}`로 연결한 페이지입니다. `MainPage`에 `ViewModel` 속성이 노출되어 있어야 XAML 컴파일러가 타입을 추론할 수 있습니다.

```csharp
// Models/UserProfile.cs
namespace WinUI3BindingDemo.Models;

public sealed class UserProfile
{
    public string DisplayName { get; set; } = "김민수";
    public string Role { get; set; } = "데스크톱 개발자";
    public int UnreadCount { get; set; } = 3;
}
```

```csharp
// MainPage.xaml.cs
using Microsoft.UI.Xaml.Controls;
using WinUI3BindingDemo.Models;

namespace WinUI3BindingDemo;

public sealed partial class MainPage : Page
{
    public UserProfile Profile { get; } = new();

    public MainPage()
    {
        InitializeComponent();
    }
}
```

```xml
<!-- MainPage.xaml -->
<Page
    x:Class="WinUI3BindingDemo.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <StackPanel Spacing="8" Padding="24">
        <TextBlock Text="{x:Bind Profile.DisplayName}"
                   Style="{StaticResource TitleTextBlockStyle}" />
        <TextBlock Text="{x:Bind Profile.Role}"
                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
    </StackPanel>
</Page>
```

빌드 후 `MainPage.g.cs`를 열어 보면 `Update_Profile_DisplayName` 같은 메서드가 자동 생성되어 `obj.Text = value;` 형태로 직접 대입하는 모습을 확인할 수 있습니다. 이 구조 덕분에 Native AOT 배포 환경에서도 리플렉션 트리밍 문제에 훨씬 안전합니다.

---

## 9.2 바인딩 모드: `OneTime`, `OneWay`, `TwoWay`

`{x:Bind}`를 쓸 때 가장 자주 하는 실수는 **기본 모드가 `OneTime`이라는 사실을 잊는 것**입니다. `OneTime`은 페이지가 로드될 때(또는 `Bindings.Update()`를 호출할 때) 한 번만 값을 읽고, 이후 속성이 바뀌어도 UI가 갱신되지 않습니다.

| 모드 | 데이터 흐름 | `INotifyPropertyChanged` 필요 여부 | 대표 사용처 |
| --- | --- | --- | --- |
| `OneTime` | 소스 → 대상 (1회) | 불필요 | 앱 버전, 고정 라벨, 초기 제목 |
| `OneWay` | 소스 → 대상 (지속) | 필요 | 상태 메시지, 카운터, 필터링 결과 |
| `TwoWay` | 소스 ↔ 대상 (양방향) | 소스 변경 반영 시 필요 | `TextBox.Text`, `ToggleSwitch.IsOn`, `Slider.Value` |

### `INotifyPropertyChanged`와 `OneWay` / `TwoWay`

실시간으로 값이 변하는 속성을 UI에 반영하려면 소스가 `INotifyPropertyChanged`를 구현하고 `PropertyChanged` 이벤트를 발생시켜야 합니다. (11장에서는 `CommunityToolkit.Mvvm`으로 이 보일러플레이트를 대부분 자동화합니다.)

```csharp
// ViewModels/CounterViewModel.cs
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace WinUI3BindingDemo.ViewModels;

public sealed class CounterViewModel : INotifyPropertyChanged
{
    private string _userName = "홍길동";
    private int _count;

    public string UserName
    {
        get => _userName;
        set
        {
            if (_userName == value) return;
            _userName = value;
            OnPropertyChanged();
            OnPropertyChanged(nameof(Greeting));
        }
    }

    public int Count
    {
        get => _count;
        set
        {
            if (_count == value) return;
            _count = value;
            OnPropertyChanged();
        }
    }

    public string Greeting => $"{UserName}님, 환영합니다!";

    public event PropertyChangedEventHandler? PropertyChanged;

    private void OnPropertyChanged([CallerMemberName] string? propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    public void Increment() => Count++;
}
```

XAML에서는 `TextBox`에 `TwoWay`를 지정하고, 입력할 때마다 즉시 `Greeting`이 바뀌도록 `UpdateSourceTrigger=PropertyChanged`를 함께 설정합니다.

```xml
<StackPanel Spacing="12" Padding="24">
    <TextBox Header="이름"
             Text="{x:Bind ViewModel.UserName, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

    <TextBlock Text="{x:Bind ViewModel.Greeting, Mode=OneWay}"
               Style="{StaticResource SubtitleTextBlockStyle}" />

    <StackPanel Orientation="Horizontal" Spacing="12">
        <TextBlock Text="{x:Bind ViewModel.Count, Mode=OneWay}"
                   VerticalAlignment="Center" />
        <Button Content="증가"
                Click="{x:Bind ViewModel.Increment}" />
    </StackPanel>
</StackPanel>
```

> **주의**: `Button`의 `Click`에 `{x:Bind ViewModel.Increment}`처럼 메서드를 직접 연결할 수 있습니다. 이를 **이벤트 바인딩**이라고 합니다. 매개변수가 없는 메서드나, 이벤트 시그니처(`object sender, RoutedEventArgs e`)와 일치하는 메서드를 바로 연결할 수 있습니다.

### `Bindings.Update()`와 `Bindings.StopTracking()`

`OneTime` 바인딩이라도 코드 비하인드에서 `this.Bindings.Update();`를 호출하면 모든 바인딩을 강제로 다시 평가합니다. 반대로 페이지를 정리하거나 임시로 추적을 멈추고 싶다면 `this.Bindings.StopTracking();`을 호출합니다. `Mode=OneWay`나 `TwoWay` 바인딩이 많은 페이지에서는 `Unloaded` 이벤트와 함께 리소스 해제 흐름을 설계할 때 유용합니다.

### `FallbackValue`와 `TargetNullValue`

중첩 경로(`Order.Customer.Name`) 중간에 `null`이 있을 수 있는 경우, `{x:Bind}`는 자동으로 `null` 안전 검사를 수행합니다. 이때 빈 문자열 대신 기본 안내 문구를 보여 주고 싶다면 `TargetNullValue`와 `FallbackValue`를 활용합니다.

```xml
<TextBlock Text="{x:Bind SelectedOrder.Customer.Name, Mode=OneWay,
                        TargetNullValue='미지정 고객',
                        FallbackValue='주문을 선택하세요'}" />
```

---

## 9.3 함수 바인딩(Function Binding)

WPF에서는 값 하나를 표시하기 위해 매번 `IValueConverter` 클래스를 만들어야 했지만, WinUI 3의 `{x:Bind}`는 **정적 메서드나 인스턴스 메서드를 XAML에서 직접 호출**하는 함수 바인딩을 지원합니다. 코드가 훨씬 간결해지고 매개변수를 여러 개 넘길 수도 있습니다.

```csharp
// Helpers/FormatHelpers.cs
using Microsoft.UI.Xaml;

namespace WinUI3BindingDemo.Helpers;

public static class FormatHelpers
{
    public static string FormatBadge(int unreadCount) =>
        unreadCount <= 0 ? "모두 읽음" : $"읽지 않음 {unreadCount}건";

    public static Visibility VisibleIfPositive(int value) =>
        value > 0 ? Visibility.Visible : Visibility.Collapsed;

    public static string CombineNameAndRole(string name, string role) =>
        $"{name} · {role}";
}
```

XAML 상단에 네임스페이스를 선언하고, `helpers:FormatHelpers.메서드명(...)` 형태로 호출합니다.

```xml
<Page
    x:Class="WinUI3BindingDemo.DashboardPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:helpers="using:WinUI3BindingDemo.Helpers">

    <StackPanel Spacing="10" Padding="24">
        <TextBlock Text="{x:Bind helpers:FormatHelpers.CombineNameAndRole(Profile.DisplayName, Profile.Role), Mode=OneWay}"
                   Style="{StaticResource TitleTextBlockStyle}" />

        <InfoBar IsOpen="True"
                 IsClosable="False"
                 Severity="Informational"
                 Visibility="{x:Bind helpers:FormatHelpers.VisibleIfPositive(Profile.UnreadCount), Mode=OneWay}"
                 Message="{x:Bind helpers:FormatHelpers.FormatBadge(Profile.UnreadCount), Mode=OneWay}" />
    </StackPanel>
</Page>
```

### 함수 바인딩과 `BindBack`

양방향(`TwoWay`) 바인딩에서 함수 바인딩을 쓰려면 역변환 함수를 `BindBack`으로 지정합니다. 예를 들어 `DateTimeOffset?`나 숫자 단위를 UI 문자열과 주고받을 때 유용합니다.

```csharp
public static string SecondsToText(int seconds) => $"{seconds}";

public static void TextToSeconds(string text, Action<int> setValue)
{
    if (int.TryParse(text, out var parsed) && parsed >= 0)
        setValue(parsed);
}
```

실제 `BindBack` 메서드는 대개 페이지나 ViewModel의 `void SetTimeoutText(string text)`처럼 단일 매개변수 메서드로 작성해 내부에서 속성을 갱신합니다.

```xml
<TextBox Header="제한 시간(초)"
         Text="{x:Bind ViewModel.TimeoutSeconds.ToString(),
                       BindBack=ViewModel.SetTimeoutFromText,
                       Mode=TwoWay}" />
```

> **팁**: `{x:Bind}`에서 `bool`을 `Visibility`로 바꾸는 간단한 작업이라면 별도의 함수를 만들지 않아도 됩니다. WinUI 3의 `{x:Bind}`는 **`bool` → `Visibility` 자동 변환**을 기본 내장하고 있어 `Visibility="{x:Bind ViewModel.IsBusy, Mode=OneWay}"`처럼 그대로 적을 수 있습니다.

---

## 9.4 `IValueConverter` 구현과 활용

함수 바인딩이 편리하지만, 여러 페이지에서 일관되게 재사용하거나 `{Binding}`과 호환되어야 할 때, 또는 `Style`·`DataTemplate` 리소스 안에서 선언적으로 쓸 때는 여전히 `IValueConverter`가 적합합니다.

```csharp
// Converters/BoolNegationConverter.cs
using System;
using Microsoft.UI.Xaml.Data;

namespace WinUI3BindingDemo.Converters;

public sealed class BoolNegationConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        return value is bool flag ? !flag : false;
    }

    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        return value is bool flag ? !flag : false;
    }
}
```

```csharp
// Converters/StringFormatConverter.cs
using System;
using Microsoft.UI.Xaml.Data;

namespace WinUI3BindingDemo.Converters;

public sealed class StringFormatConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, string language)
    {
        if (parameter is string format && !string.IsNullOrEmpty(format))
            return string.Format(format, value);

        return value?.ToString() ?? string.Empty;
    }

    public object ConvertBack(object value, Type targetType, object parameter, string language)
    {
        throw new NotSupportedException("단방향 변환 전용 컨버터입니다.");
    }
}
```

컨버터는 `App.xaml`이나 페이지의 `Resources`에 등록하고 `{x:Bind}`의 `Converter` 매개변수로 연결합니다.

```xml
<Page.Resources>
    <converters:BoolNegationConverter x:Key="BoolNegationConverter" />
    <converters:StringFormatConverter x:Key="StringFormatConverter" />
</Page.Resources>

<StackPanel Spacing="12" Padding="24">
    <ToggleSwitch x:Name="LockSwitch"
                  Header="읽기 전용 모드"
                  IsOn="{x:Bind ViewModel.IsReadOnly, Mode=TwoWay}" />

    <TextBox Header="문서 메모"
             IsEnabled="{x:Bind ViewModel.IsReadOnly, Mode=OneWay,
                                Converter={StaticResource BoolNegationConverter}}" />

    <TextBlock Text="{x:Bind ViewModel.TotalBytes, Mode=OneWay,
                             Converter={StaticResource StringFormatConverter},
                             ConverterParameter='사용 용량: {0:N0} 바이트'}" />
</StackPanel>
```

> **참고**: WinUI 3에서는 `IValueConverter` 네임스페이스가 `Microsoft.UI.Xaml.Data`입니다. WPF(`System.Windows.Data`)나 UWP(`Windows.UI.Xaml.Data`)의 `using` 문을 복사해 오지 않도록 주의하세요.

---

## 9.5 `DataTemplate`과 `x:DataType`

컬렉션 컨트롤(`ListView`, `GridView`, `ItemsView` 등)의 `DataTemplate` 내부에서 `{x:Bind}`를 쓰려면 반드시 **`x:DataType`**을 선언해야 합니다. `x:DataType`은 XAML 컴파일러에게 각 항목의 정확한 타입을 알려 주는 역할을 합니다.

```xml
<ListView ItemsSource="{x:Bind ViewModel.Tasks}">
    <ListView.ItemTemplate>
        <DataTemplate x:DataType="models:TaskItem">
            <Grid ColumnDefinitions="Auto,*,Auto" ColumnSpacing="12" Padding="0,8">
                <CheckBox IsChecked="{x:Bind IsCompleted, Mode=TwoWay}" />
                <TextBlock Grid.Column="1"
                           Text="{x:Bind Title, Mode=OneWay}"
                           VerticalAlignment="Center" />
                <TextBlock Grid.Column="2"
                           Text="{x:Bind DueDateText, Mode=OneTime}"
                           Foreground="{ThemeResource TextFillColorSecondaryBrush}"
                           VerticalAlignment="Center" />
            </Grid>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

`x:DataType`을 지정하지 않고 `DataTemplate` 안에서 `{x:Bind}`를 사용하면 빌드 오류(`XLS0503` 또는 `x:Bind requires x:DataType`)가 발생합니다. `DataTemplate`은 10장의 `DataTemplateSelector`와 UI 가상화에서도 핵심으로 쓰입니다.

---

## 9.6 `x:Load`를 활용한 지연 로딩(Deferred Loading)

화면에 항상 보이지 않는 무거운 UI 영역(오류 상세 패널, 고급 검색 필터, 관리자 도구 영역 등)에 `Visibility="Collapsed"`를 쓰면 화면에 보이지 않을 뿐 **컨트롤 인스턴스는 메모리에 모두 생성되고 바인딩도 평가됩니다.**

WinUI 3의 `x:Load` 속성은 값이 `false`일 때 해당 요소를 시각 트리에 아예 생성하지 않습니다. `x:Load`가 `true`로 바뀌는 순간 요소가 생성되고, `false`로 돌아가면 시각 트리에서 제거됩니다.

```xml
<StackPanel Spacing="12" Padding="24">
    <ToggleSwitch Header="고급 필터 표시"
                  IsOn="{x:Bind ViewModel.ShowAdvancedFilter, Mode=TwoWay}" />

    <Border x:Name="AdvancedFilterPanel"
            x:Load="{x:Bind ViewModel.ShowAdvancedFilter, Mode=OneWay}"
            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
            BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
            BorderThickness="1"
            CornerRadius="8"
            Padding="16">
        <StackPanel Spacing="8">
            <TextBlock Text="고급 필터" Style="{StaticResource BodyStrongTextBlockStyle}" />
            <TextBox Header="작성자" Text="{x:Bind ViewModel.AuthorFilter, Mode=TwoWay}" />
            <ComboBox Header="정렬 기준" ItemsSource="{x:Bind ViewModel.SortOptions}" />
        </StackPanel>
    </Border>
</StackPanel>
```

### `x:Load` 사용 시 주의할 점

1. `x:Load`를 적용하는 요소에는 **`x:Name`을 지정하는 것을 권장**합니다. 코드 비하인드에서 요소에 접근하려면 `FindName("AdvancedFilterPanel")`을 호출하거나, 먼저 `x:Load` 조건이 `true`인지 확인해야 합니다.
2. `x:Load="False"`로 초기화된 요소는 `InitializeComponent()` 시점에 생성되지 않으므로, 생성자에서 해당 필드(`AdvancedFilterPanel`)에 바로 접근하면 `NullReferenceException`이 발생합니다.
3. 자주 깜빡이며 토글되는 작은 아이콘에는 `Visibility`가 더 빠르고, 생성 비용이 큰 패널·탭·오버레이에는 `x:Load`가 유리합니다.

| 비교 항목 | `Visibility="Collapsed"` | `x:Load="False"` |
| --- | --- | --- |
| 앱 시작 시 객체 생성 | 생성됨 | 생성 안 됨 (지연) |
| 메모리 사용량 | 차지함 | 최소화 |
| 전환 속도 | 매우 빠름 | 처음 생성 시 약간의 비용 발생 |
| 권장 대상 | 자주 바뀌는 작은 요소 | 무거운 패널, 조건부 섹션 |

---

## 9.7 자주 발생하는 `x:Bind` 컴파일 오류와 해결법

| 오류 / 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| 값이 바뀌는데 UI가 갱신되지 않음 | `{x:Bind}` 기본 모드가 `OneTime`임 | `Mode=OneWay` 또는 `Mode=TwoWay` 명시 |
| `Property not found` 컴파일 오류 | `DataContext` 기준 경로를 적음 | `Page`의 속성(`ViewModel.Prop`) 기준으로 수정 |
| `DataTemplate`에서 빌드 실패 | `x:DataType` 누락 | `<DataTemplate x:DataType="local:ItemModel">` 추가 |
| `bool` 속성이 `IsEnabled` 등에서 안 바뀜 | `INotifyPropertyChanged` 미구현 | `PropertyChanged` 발생 확인 |
| `x:Load` 요소가 `null` | 로드 전 코드 비하인드에서 직접 참조 | `FindName()` 확인 후 null 검사 |

---

## 요약

- `{x:Bind}`는 빌드 시점에 C# 코드를 생성하는 컴파일 바인딩으로, 리플렉션 기반 `{Binding}`보다 빠르고 타입 안전합니다.
- `{x:Bind}`의 기본 모드는 `OneTime`이므로, 실시간 갱신에는 `Mode=OneWay`, 사용자 입력 반영에는 `Mode=TwoWay`를 명시해야 합니다.
- `UpdateSourceTrigger=PropertyChanged`를 지정하면 `TextBox` 등의 포커스 이동을 기다리지 않고 즉시 소스를 갱신합니다.
- 함수 바인딩으로 간단한 포맷팅과 `Visibility` 변환을 `IValueConverter` 없이 깔끔하게 처리할 수 있으며, `bool` → `Visibility`는 자동 변환됩니다.
- 재사용성이 높은 변환 로직에는 `Microsoft.UI.Xaml.Data.IValueConverter`를 구현해 리소스에 등록합니다.
- `DataTemplate` 안에서 `{x:Bind}`를 사용하려면 `x:DataType`을 반드시 선언해야 합니다.
- `x:Load`는 조건이 `true`일 때만 UI 요소를 생성·연결해 시작 시간과 메모리 사용량을 줄입니다.

---

## 연습문제

1. `OneTime`이 `{x:Bind}`의 기본 모드로 설계된 이유를 성능과 메모리 관점에서 설명해 보세요.
2. `UserProfile` 모델에 `BirthYear`(int) 속성을 추가하고, 함수 바인딩으로 만 나이를 계산해 `"만 28세"` 형식으로 표시하는 `TextBlock`을 작성해 보세요.
3. `bool` 값을 받아 `"활성"` 또는 `"비활성"` 문자열을 반환하는 `BoolToStatusConverter`를 `IValueConverter`로 구현하고 `App.xaml` 리소스에 등록해 보세요.
4. `ToggleSwitch`의 값에 따라 무거운 `Grid` 패널이 지연 로딩되도록 `x:Load`를 적용하고, 로드된 직후 코드 비하인드에서 `FindName`으로 안전하게 접근하는 코드를 작성해 보세요.
5. `TextBox`에 숫자를 입력했을 때 `ViewModel.Quantity`가 즉시 갱신되고, 잘못된 문자열이 입력되어도 크래시 없이 기존 값을 유지하도록 `TwoWay` + `BindBack` 또는 `IValueConverter`로 구현해 보세요.

---

📖 [◀ 이전: 8장. Mica, Acrylic과 라이트·다크 테마](ch08-MicaAcrylic과라이트다크테마.md) | [목차](00-목차.md) | [다음: 10장. 컬렉션 컨트롤과 UI 가상화 ▶](ch10-컬렉션컨트롤과UI가상화.md)
