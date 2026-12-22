# 9장. x:Bind와 데이터 바인딩 심화

📖 [◀ 이전: 8장. 스타일, 리소스와 Fluent Design](ch08-스타일리소스와FluentDesign.md) | [목차](00-목차.md) | [다음: 10장. 컬렉션 컨트롤과 UI 가상화 ▶](ch10-컬렉션컨트롤과UI가상화.md)

---

4장에서 `x:Bind` 컴파일 바인딩의 기초를 살펴보았습니다. 이제 실무에서 가장 자주 마주치는 복잡한 바인딩 시나리오를 본격적으로 다룰 차례입니다. UWP의 데이터 바인딩은 WPF나 전통적인 XAML 프레임워크에서 사용하던 런타임 리플렉션 기반 `Binding`과 더불어, XAML 컴파일러가 강타입 C# 코드를 생성하는 `x:Bind`를 제공합니다.

이 장에서는 `x:Bind`와 `Binding`의 내부 동작 차이를 명확히 비교하고, `OneTime`, `OneWay`, `TwoWay` 모드의 기본값과 주의점을 정리합니다. 이어서 UWP `x:Bind`의 강력한 무기인 함수 바인딩(Function Binding), 이벤트 바인딩(Event Binding), `BindBack`, 그리고 `IValueConverter`와 `x:DataType` 활용법까지 단계별로 익혀 보겠습니다.

---

## 9.1 `x:Bind`와 `Binding`의 구조적 차이

두 바인딩 문법은 XAML에서 비슷하게 보이지만, 실행 시점과 오류 검출 방식, 성능 특성이 크게 다릅니다.

| 구분 | `x:Bind` (컴파일 바인딩) | `Binding` (클래식 바인딩) |
| --- | --- | --- |
| 해석 시점 | **컴파일 타임** (XAML 컴파일러가 `.g.cs` 코드 생성) | **런타임** (리플렉션으로 속성 탐색) |
| 기본 데이터 컨텍스트 | 페이지/컨트롤 자체(`this`) 또는 `DataTemplate`의 `x:DataType` | `DataContext` 속성 |
| 기본 `Mode` | **`OneTime`** | **`OneWay`** |
| 오류 검출 | 빌드 시 컴파일 오류로 즉시 발견 | 런타임 출력 창(Output)에 바인딩 경고만 표시 |
| 성능 및 메모리 | 빠름(직접 속성 접근), 박싱(Boxing) 최소화 | 상대적으로 느림(리플렉션 및 박싱 오버헤드) |
| 함수·이벤트 바인딩 | 지원 | 미지원 |
| 딕셔너리/동적 객체 | 제한적(강타입 필요) | 자유로움 |
| WinUI 3 호환성 | 동일하게 권장되는 표준 문법 | 지원되나 `x:Bind` 권장 |

### `x:Bind`가 빠른 이유

`MainPage.xaml`에 `{x:Bind ViewModel.Title, Mode=OneWay}`라고 작성하면 UWP 빌드 도구는 `obj/` 폴더 아래에 `MainPage.g.cs` 파일을 자동 생성합니다. 그 안에는 리플렉션 대신 다음과 같은 형태의 직접 C# 호출 코드가 들어갑니다.

```csharp
// 개념 설명용: XAML 컴파일러가 생성하는 바인딩 코드의 형태
private void Update_ViewModel_Title(string obj, int phase)
{
    if ((phase & ((1 << 0) | NOT_PHASED | DATA_CHANGED)) != 0)
    {
        XamlBindingSetters.Set_Windows_UI_Xaml_Controls_TextBlock_Text(this.TitleTextBlock, obj, null);
    }
}
```

이처럼 속성 접근자가 일반 C# 메서드로 직접 컴파일되기 때문에 오타가 있으면 즉시 빌드가 실패하며, 런타임에서도 리플렉션 비용이 발생하지 않습니다.

> **참고**: `x:Bind`를 기본으로 사용하되, 런타임에 타입이 결정되는 동적 시나리오나 `Style`의 `Setter` 내부처럼 `x:Bind`를 쓸 수 없는 곳에서는 클래식 `Binding`을 함께 사용하는 것이 실무의 현실적인 전략입니다.

---

## 9.2 바인딩 모드: `OneTime`, `OneWay`, `TwoWay`

`x:Bind`에서 가장 흔하게 겪는 버그는 **"속성 값을 바꿨는데 화면이 갱신되지 않는다"**는 현상입니다. 원인의 대부분은 `x:Bind`의 기본 모드가 `OneTime`이라는 점을 놓친 데 있습니다.

| 모드 | 데이터 흐름 | 갱신 조건 | 주로 쓰는 곳 |
| --- | --- | --- | --- |
| `OneTime` | 소스 → 대상 (최초 1회) | 초기 로드 또는 `Bindings.Update()` 호출 시 | 정적 텍스트, 변경되지 않는 메타데이터, 아이콘 |
| `OneWay` | 소스 → 대상 (지속) | `INotifyPropertyChanged.PropertyChanged` 발생 시 | 계산된 값, 상태 표시, 읽기 전용 라벨 |
| `TwoWay` | 소스 ↔ 대상 (양방향) | 소스 변경 알림 + UI 컨트롤의 값 변경 이벤트 | `TextBox.Text`, `ToggleSwitch.IsOn`, `Slider.Value` |

### `OneWay`와 `INotifyPropertyChanged`

`OneWay` 바인딩이 자동으로 화면을 갱신하려면 바인딩 대상 객체가 `INotifyPropertyChanged` 인터페이스를 구현해야 합니다.

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace BindDemo.Models
{
    public class ProfileModel : INotifyPropertyChanged
    {
        private string _displayName = "홍길동";
        private int _unreadCount = 3;

        public string DisplayName
        {
            get => _displayName;
            set => SetProperty(ref _displayName, value);
        }

        public int UnreadCount
        {
            get => _unreadCount;
            set => SetProperty(ref _unreadCount, value);
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected bool SetProperty<T>(ref T field, T value, [CallerMemberName] string propertyName = null)
        {
            if (Equals(field, value))
            {
                return false;
            }

            field = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
            return true;
        }
    }
}
```

### `TwoWay`와 `UpdateSourceTrigger`

`TextBox`에 `TwoWay` 바인딩을 걸면 기본 동작은 **포커스를 잃을 때(`LostFocus`)** 소스를 업데이트합니다. 사용자가 입력하는 즉시 ViewModel 속성이 반영되어야 하는 검색창이나 실시간 검증 폼에서는 `UpdateSourceTrigger=PropertyChanged`를 명시해야 합니다.

```xml
<StackPanel Spacing="12" Padding="24">
    <!-- OneTime (기본값): 초기값만 표시 -->
    <TextBlock Text="{x:Bind Profile.DisplayName}" FontSize="20" FontWeight="SemiBold" />

    <!-- OneWay: UnreadCount가 바뀔 때마다 즉시 갱신 -->
    <TextBlock Text="{x:Bind Profile.UnreadCount, Mode=OneWay}" Foreground="{ThemeResource AccentTextFillColorPrimaryBrush}" />

    <!-- TwoWay + PropertyChanged: 한 글자 입력할 때마다 소스 갱신 -->
    <TextBox Header="표시 이름"
             Text="{x:Bind Profile.DisplayName, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

    <!-- 명시적으로 OneTime 바인딩까지 강제 갱신 -->
    <Button Content="수동 갱신" Click="RefreshButton_Click" />
</StackPanel>
```

코드 비하인드에서 `Bindings.Update()`를 호출하면 `OneTime`으로 바인딩된 요소까지 포함하여 페이지의 모든 `x:Bind` 바인딩을 다시 평가합니다.

```csharp
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using BindDemo.Models;

namespace BindDemo
{
    public sealed partial class MainPage : Page
    {
        public ProfileModel Profile { get; } = new ProfileModel();

        public MainPage()
        {
            this.InitializeComponent();
        }

        private void RefreshButton_Click(object sender, RoutedEventArgs e)
        {
            Profile.UnreadCount++;
            this.Bindings.Update();
        }
    }
}
```

> **주의**: `this.Bindings.Update()`는 `InitializeComponent()`가 호출된 이후에만 안전하게 사용할 수 있습니다. 또한 `OneWay`가 필요한 속성에 매번 `Bindings.Update()`를 수동으로 호출하는 것은 안티패턴이므로, 동적 데이터에는 `INotifyPropertyChanged`와 `Mode=OneWay`를 조합하세요.

---

## 9.3 `FallbackValue`, `TargetNullValue`와 중첩 경로

실제 앱에서는 네트워크 응답 전이나 초기 상태에서 객체 참조가 `null`인 경우가 많습니다. `x:Bind`는 경로 중간에 `null`이 있어도 `NullReferenceException`을 던지지 않고 안전하게 멈추지만, 사용자에게 빈 화면 대신 의미 있는 기본값을 보여 주고 싶을 때 `FallbackValue`와 `TargetNullValue`를 사용합니다.

- **`TargetNullValue`**: 바인딩 경로의 최종 값이 `null`일 때 대신 표시할 값
- **`FallbackValue`**: 바인딩 경로를 해석할 수 없거나(중간 객체가 `null` 등) 변환에 실패했을 때 표시할 값

```xml
<StackPanel Spacing="8">
    <TextBlock Text="{x:Bind User.Nickname, Mode=OneWay, TargetNullValue='별명 없음', FallbackValue='불러오는 중...'}" />
    <Image Source="{x:Bind User.AvatarUrl, Mode=OneWay, TargetNullValue='ms-appx:///Assets/default-avatar.png'}"
           Width="64" Height="64" />
</StackPanel>
```

---

## 9.4 함수 바인딩(Function Binding)

UWP `x:Bind`의 가장 매력적인 기능 중 하나는 XAML 안에서 C# 메서드를 직접 호출할 수 있다는 점입니다. 과거 WPF에서는 단순한 문자열 포맷팅이나 `bool` → `Visibility` 변환을 위해서도 별도의 `IValueConverter` 클래스를 수십 개씩 만들어야 했지만, UWP에서는 간결한 정적 또는 인스턴스 메서드 하나로 해결됩니다.

### 단방향 함수 바인딩

`Mode=OneWay`와 함께 함수를 바인딩하면, **매개변수로 전달된 속성 중 어느 하나라도 변경 알림을 보낼 때** XAML이 함수를 자동으로 다시 호출합니다.

```csharp
using Windows.UI.Xaml;

namespace BindDemo.Helpers
{
    public static class FormatHelpers
    {
        public static string FormatUnreadBadge(string name, int count)
        {
            if (count <= 0)
            {
                return $"{name}님, 새 알림이 없습니다.";
            }
            return $"{name}님, 읽지 않은 알림이 {count}건 있습니다.";
        }

        public static Visibility BoolToVisibility(bool isVisible)
            => isVisible ? Visibility.Visible : Visibility.Collapsed;

        public static Visibility InvertBoolToVisibility(bool isHidden)
            => isHidden ? Visibility.Collapsed : Visibility.Visible;
    }
}
```

XAML에서는 네임스페이스를 `xmlns:helpers="using:BindDemo.Helpers"`로 선언한 뒤 정적 메서드를 바로 호출합니다.

```xml
<Page
    x:Class="BindDemo.FunctionBindPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:helpers="using:BindDemo.Helpers">

    <StackPanel Spacing="12" Padding="24">
        <!-- 여러 속성을 인자로 전달: 둘 중 하나라도 바뀌면 자동 재계산 -->
        <TextBlock Text="{x:Bind helpers:FormatHelpers.FormatUnreadBadge(Profile.DisplayName, Profile.UnreadCount), Mode=OneWay}"
                   Style="{ThemeResource SubtitleTextBlockStyle}" />

        <!-- bool -> Visibility 변환기 대체 -->
        <Border Padding="8,4"
                CornerRadius="4"
                Background="{ThemeResource AccentFillColorDefaultBrush}"
                Visibility="{x:Bind helpers:FormatHelpers.BoolToVisibility(HasUnread), Mode=OneWay}">
            <TextBlock Text="NEW" Foreground="White" FontSize="12" />
        </Border>

        <!-- 간단한 논리 부정(!)도 x:Bind에서는 직접 지원 -->
        <Button Content="저장"
                IsEnabled="{x:Bind IsSaving, Mode=OneWay, Converter={StaticResource BoolNegationConverter}}" />
    </StackPanel>
</Page>
```

### 함수 바인딩 제약 사항

1. 함수의 매개변수는 반드시 바인딩 가능한 속성 경로이거나 리터럴(`'문자열'`, `10`, `true`, `x:Null`)이어야 합니다.
2. 오버로드된 메서드가 여러 개 있으면 XAML 컴파일러는 **매개변수 개수가 일치하는** 메서드를 선택하므로, 같은 인자 개수를 가진 오버로드는 피하는 것이 좋습니다.
3. 함수 바인딩 결과는 컴파일 타임에 반환 타입이 대상 속성과 일치하는지 검사됩니다.

### 양방향 함수 바인딩과 `BindBack`

함수 바인딩은 기본적으로 단방향(`OneTime`/`OneWay`)이지만, `BindBack` 속성을 지정하면 `TwoWay`로도 동작합니다. 예를 들어 ViewModel의 `DateTime`을 `TextBox`에서 특정 문자열 형식으로 편집하게 만들고 싶을 때 유용합니다.

```csharp
// Page 또는 ViewModel 내부
public string FormatPrice(decimal price) => price.ToString("N0");

public void ParsePrice(string text)
{
    if (decimal.TryParse(text, out var parsed) && parsed >= 0)
    {
        UnitPrice = parsed;
    }
}
```

```xml
<TextBox Header="단가 (원)"
         Text="{x:Bind FormatPrice(UnitPrice), BindBack=ParsePrice, Mode=TwoWay}" />
```

---

## 9.5 이벤트 바인딩(Event Binding)

`x:Bind`는 속성뿐만 아니라 **이벤트**에도 바인딩할 수 있습니다. 이를 통해 코드 비하인드의 보일러플레이트 이벤트 핸들러 없이 ViewModel이나 헬퍼 메서드를 직접 연결할 수 있습니다.

이벤트 바인딩이 지원하는 메서드 시그니처는 세 가지입니다.

1. **매개변수 없음**: `public void Save()`
2. **원래 이벤트 핸들러 시그니처**: `public void Save(object sender, RoutedEventArgs e)`
3. **공변(Covariant) 매개변수**: `public void Save(object sender, object e)`

```csharp
// ViewModel 내부
public class EditorViewModel
{
    public string StatusMessage { get; private set; }

    public void SaveDocument()
    {
        StatusMessage = "문서가 저장되었습니다.";
    }

    public void OnTextChanged(object sender, TextChangedEventArgs e)
    {
        // 필요한 경우 원본 이벤트 인자도 받을 수 있습니다.
    }
}
```

```xml
<StackPanel Spacing="12" Padding="24">
    <TextBox TextChanged="{x:Bind ViewModel.OnTextChanged}" />
    <Button Content="저장" Click="{x:Bind ViewModel.SaveDocument}" />
</StackPanel>
```

> **참고**: `Button`처럼 `Command` 속성을 가진 컨트롤은 MVVM 관점에서 `Command` 바인딩을 권장합니다(11장에서 자세히 다룹니다). 반면 `PointerEntered`, `KeyDown`, `TextChanged`처럼 `Command` 속성이 없는 이벤트에는 이벤트 바인딩이 매우 깔끔한 해법이 됩니다.

---

## 9.6 `IValueConverter` 구현과 재사용

함수 바인딩이 간결하긴 하지만, 여러 페이지에서 공통으로 쓰거나 **클래식 `Binding`에서도 재사용**해야 하는 변환 로직, 혹은 `ConverterParameter`가 필요한 경우에는 여전히 `IValueConverter`가 적합합니다.

UWP의 `IValueConverter`는 `Windows.UI.Xaml.Data` 네임스페이스에 정의되어 있으며, WPF와 달리 네 번째 매개변수 타입이 `CultureInfo`가 아니라 **`string language`**라는 점에 주의해야 합니다.

```csharp
using System;
using Windows.UI.Xaml.Data;

namespace BindDemo.Converters
{
    public class FileSizeConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, string language)
        {
            if (value is long bytes)
            {
                if (bytes < 1024) return $"{bytes} B";
                if (bytes < 1024 * 1024) return $"{bytes / 1024.0:F1} KB";
                if (bytes < 1024L * 1024 * 1024) return $"{bytes / (1024.0 * 1024):F1} MB";
                return $"{bytes / (1024.0 * 1024 * 1024):F2} GB";
            }

            return "0 B";
        }

        public object ConvertBack(object value, Type targetType, object parameter, string language)
        {
            throw new NotSupportedException("FileSizeConverter는 단방향 변환만 지원합니다.");
        }
    }
}
```

```xml
<Page.Resources>
    <converters:FileSizeConverter x:Key="FileSizeConverter" />
</Page.Resources>

<TextBlock Text="{x:Bind SelectedFile.SizeBytes, Mode=OneWay, Converter={StaticResource FileSizeConverter}}" />
```

---

## 9.7 `DataTemplate`과 `x:DataType`, 그리고 캐스팅

리스트 아이템의 `DataTemplate` 내부에서 `x:Bind`를 사용하려면 반드시 `x:DataType`을 지정해야 합니다. 그래야 XAML 컴파일러가 아이템 타입을 알고 강타입 바인딩 코드를 생성할 수 있습니다.

```xml
<DataTemplate x:DataType="models:TaskItem">
    <Grid Padding="12,8">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>

        <CheckBox IsChecked="{x:Bind IsCompleted, Mode=TwoWay}" />
        <TextBlock Grid.Column="1"
                   Text="{x:Bind Title, Mode=OneWay}"
                   VerticalAlignment="Center" />
        <TextBlock Grid.Column="2"
                   Text="{x:Bind DueDate.ToString('MM/dd'), Mode=OneWay}"
                   Foreground="{ThemeResource TextFillColorSecondaryBrush}"
                   VerticalAlignment="Center" />
    </Grid>
</DataTemplate>
```

참고로 `x:Bind`는 괄호 캐스팅 구문도 지원합니다. `object` 타입 속성을 구체적인 타입으로 변환해야 할 때 다음과 같이 작성할 수 있습니다.

```xml
<TextBlock Text="{x:Bind ((models:BookItem)SelectedItem).Title, Mode=OneWay}" />
```

---

## 9.8 바인딩 디버깅 팁

1. **생성된 코드 직접 확인**: `obj/x64/Debug/` 아래의 `*.g.cs` 파일을 열어 보면 `x:Bind`가 어떤 C# 코드를 만들었는지 정확히 확인할 수 있으며, 브레이크포인트를 걸어 실행 흐름을 추적할 수도 있습니다.
2. **XAML 바인딩 오류 창**: Visual Studio 디버깅 중 **XAML 바인딩 오류(XAML Binding Failures)** 창을 열어 두면 런타임 `Binding` 실패나 `Convert` 예외를 즉시 잡아낼 수 있습니다.
3. **모드 실수 점검 체크리스트**: 화면이 갱신되지 않을 때는 (1) `Mode=OneWay`를 빠뜨리지 않았는지, (2) `PropertyChanged`가 정확한 속성 이름으로 호출되는지, (3) `UI 스레드`에서 속성을 변경했는지 순서대로 확인합니다.

---

## 요약

- `x:Bind`는 컴파일 타임에 강타입 C# 코드를 생성하여 오류 검출과 성능 면에서 클래식 `Binding`보다 우수합니다.
- `x:Bind`의 기본 모드는 `OneTime`이므로, 변경되는 데이터를 표시할 때는 반드시 `Mode=OneWay`를, 사용자 입력을 되돌릴 때는 `Mode=TwoWay`를 명시합니다.
- `INotifyPropertyChanged`와 `UpdateSourceTrigger=PropertyChanged`를 조합하면 실시간 UI 동기화를 구현할 수 있습니다.
- 함수 바인딩과 `BindBack`을 사용하면 단순 변환용 `IValueConverter` 클래스를 크게 줄일 수 있습니다.
- 이벤트 바인딩은 `Command` 속성이 없는 컨트롤의 이벤트를 ViewModel 메서드와 간결하게 연결합니다.
- UWP의 `IValueConverter`는 네 번째 매개변수 타입이 `string language`이며, 여러 곳에서 재사용하거나 `ConverterParameter`가 필요한 변환에 적합합니다.

---

## 연습문제

1. `x:Bind`의 기본 모드가 `OneTime`인 이유를 성능 및 메모리 관점에서 설명하고, `Binding`의 기본 모드와 비교해 보세요.
2. `TextBox`에 사용자가 입력한 텍스트가 즉시 대문자 미리보기 `TextBlock`에 반영되도록 `x:Bind`, `Mode=TwoWay`, `UpdateSourceTrigger=PropertyChanged`를 이용해 XAML과 ViewModel을 작성하세요.
3. `int score` 값을 받아 90점 이상이면 `"A"`, 80점 이상이면 `"B"`, 그 외에는 `"C"`를 반환하는 정적 함수를 만들고 함수 바인딩으로 `TextBlock`에 표시해 보세요.
4. `IValueConverter`를 구현하여 `DateTime` 값을 `"오늘"`, `"어제"`, 또는 `"yyyy-MM-dd"` 형식의 문자열로 변환하는 `RelativeDateConverter`를 작성하세요.
5. `DataTemplate` 내부에서 `x:Bind`를 사용할 때 `x:DataType`이 필수인 이유를 설명하고, 이를 누락했을 때 어떤 오류가 발생하는지 정리해 보세요.

---

📖 [◀ 이전: 8장. 스타일, 리소스와 Fluent Design](ch08-스타일리소스와FluentDesign.md) | [목차](00-목차.md) | [다음: 10장. 컬렉션 컨트롤과 UI 가상화 ▶](ch10-컬렉션컨트롤과UI가상화.md)
