# 5장. 기본 컨트롤과 입력 UI

📖 [◀ 이전: 4장. 레이아웃 패널과 반응형 배치](ch04-레이아웃패널과반응형배치.md) | [목차](00-목차.md) | [다음: 6장. 라우티드 이벤트와 입력 처리 ▶](ch06-라우티드이벤트와입력처리.md)

---

레이아웃 패널로 화면의 뼈대를 세웠다면, 이제 그 안을 채워 사용자와 실제로 소통하는 **컨트롤(Control)**을 배치할 차례입니다. 텍스트를 보여 주는 `TextBlock`, 키보드 입력을 받는 `TextBox`, 명령을 실행하는 `Button`, 선택을 담당하는 `CheckBox`·`RadioButton`·`ComboBox`, 날짜를 고르는 `DatePicker`, 영역을 접고 펼치는 `Expander`는 거의 모든 데스크톱 업무 화면에서 매일 사용하는 기본 요소들입니다.

이 장에서는 WPF 컨트롤의 계층 구조를 간략히 짚어 본 뒤, 각 기본 컨트롤의 핵심 프로퍼티, 실무에서 자주 마주치는 함정, 그리고 .NET 8/9 환경에서 바로 실행할 수 있는 **회원 가입 입력 폼** 예제를 단계별로 살펴봅니다.

---

## 5.1 WPF 컨트롤의 계층 구조와 콘텐츠 모델

WPF의 모든 화면 요소가 동일한 방식으로 동작하지는 않습니다. 텍스트를 출력하는 `TextBlock`과 사용자가 클릭하는 `Button`은 상속 구조 자체가 다르며, 이 차이를 이해하면 "왜 이 컨트롤에는 `Content`가 없고 `Text`가 있는가?", "왜 `Button` 안에 이미지와 텍스트를 동시에 넣을 수 있는가?" 같은 질문이 자연스럽게 풀립니다.

| 기반 클래스 | 대표 컨트롤 | 핵심 특징 |
| --- | --- | --- |
| `FrameworkElement` | `TextBlock`, `Image`, `Border` | 가벼운 렌더링 요소. `Content` 속성이 없음 |
| `Control` | `TextBox`, `PasswordBox`, `DatePicker`, `Slider` | 템플릿(`ControlTemplate`), `Background`, `Foreground`, `FontFamily` 등 외형 속성 보유 |
| `ContentControl` | `Button`, `Label`, `CheckBox`, `RadioButton`, `Window` | 단일 `Content`(`object`) 속성에 문자열뿐 아니라 임의의 UI 요소 배치 가능 |
| `HeaderedContentControl` | `Expander`, `GroupBox`, `TabItem` | `Header`와 `Content`를 모두 갖는 영역형 컨트롤 |
| `ItemsControl` | `ComboBox`, `ListBox`, `Menu` | 여러 항목(`Items` / `ItemsSource`)을 표시·관리하는 컬렉션 컨트롤 |

WPF 컨트롤의 가장 큰 매력은 **임의의 콘텐츠 조합(Content Model)**입니다. WinForms에서는 버튼에 아이콘과 텍스트를 넣으려면 별도의 `ImageList`나 커스텀 그리기를 써야 했지만, WPF에서는 `Button.Content` 안에 `StackPanel`을 넣고 `Image`와 `TextBlock`을 나란히 배치하기만 하면 됩니다.

> **참고**: `ContentControl`은 하나의 자식만 가질 수 있습니다. 여러 요소를 함께 넣으려면 반드시 `StackPanel`이나 `Grid` 같은 레이아웃 패널로 감싸야 합니다.

---

## 5.2 텍스트 표시: `TextBlock` vs `Label`

화면에 안내 문구나 제목을 표시할 때 초보자가 가장 자주 헷갈리는 두 컨트롤이 `TextBlock`과 `Label`입니다.

### `TextBlock`: 가볍고 유연한 텍스트 출력

`TextBlock`은 `Control`을 상속받지 않고 `FrameworkElement`에서 바로 파생된 경량 요소입니다. 수백 개의 셀이나 목록 항목에 텍스트를 표시할 때는 성능상 `TextBlock`이 훨씬 유리합니다. 또한 `Inlines`(`Run`, `Bold`, `Italic`, `Hyperlink`, `LineBreak`)를 사용해 한 문장 안에서 부분 서식을 손쉽게 적용할 수 있습니다.

```xml
<TextBlock FontSize="14"
           TextWrapping="Wrap"
           LineHeight="22">
    <Run Text="안내: " FontWeight="Bold" Foreground="#0F6CBD" />
    <Run Text="비밀번호는 " />
    <Bold>영문, 숫자, 특수문자</Bold>
    <Run Text="를 포함해 8자 이상으로 입력해 주세요." />
    <LineBreak />
    <Hyperlink RequestNavigate="OnHyperlinkNavigate"
               NavigateUri="https://learn.microsoft.com/dotnet/desktop/wpf/">
        자세한 보안 정책 보기
    </Hyperlink>
</TextBlock>
```

`Hyperlink`의 `NavigateUri`는 일반 데스크톱 `Window` 안에서 자동 실행되지 않습니다. 코드 비하인드에서 `RequestNavigate` 이벤트를 처리하고 `Process.Start`에 `UseShellExecute = true`를 지정해야 기본 브라우저가 열립니다.

```csharp
using System.Diagnostics;
using System.Windows.Navigation;

private void OnHyperlinkNavigate(object sender, RequestNavigateEventArgs e)
{
    Process.Start(new ProcessStartInfo(e.Uri.AbsoluteUri)
    {
        UseShellExecute = true
    });
    e.Handled = true;
}
```

### `Label`: 액세스 키와 포커스 연동

`Label`은 `ContentControl`을 상속받아 내부적으로 `TextBlock`보다 무겁지만, 두 가지 고유한 장점이 있습니다.

1. **액세스 키(Access Key)**: 텍스트에 밑줄(`_`)을 넣으면 사용자가 `Alt + 문자`를 눌렀을 때 연결된 입력 컨트롤로 포커스가 이동합니다.
2. **`Target` 프로퍼티**: 포커스를 넘겨받을 대상 컨트롤을 명시적으로 지정할 수 있습니다.

```xml
<StackPanel Orientation="Horizontal" Margin="0,0,0,8">
    <Label Content="사용자 이름(_U):"
           Target="{Binding ElementName=UserNameBox}"
           Width="120"
           VerticalContentAlignment="Center" />
    <TextBox x:Name="UserNameBox" Width="200" />
</StackPanel>
```

위 XAML에서 `Alt+U`를 누르면 커서가 즉시 `UserNameBox`로 이동합니다. 반면 포커스 연동이 필요 없는 단순 표시용 문구나 제목에는 항상 `TextBlock`을 사용하는 것이 WPF의 표준 관례입니다.

---

## 5.3 텍스트 입력: `TextBox`와 `PasswordBox`

### `TextBox` 핵심 프로퍼티

`TextBox`는 한 줄 및 여러 줄 문자열 입력을 모두 지원합니다. 자주 쓰는 프로퍼티를 정리하면 다음과 같습니다.

| 프로퍼티 | 기본값 | 설명 |
| --- | --- | --- |
| `Text` | `""` | 입력된 문자열 값 |
| `MaxLength` | `0`(무제한) | 최대 입력 가능 문자 수 |
| `IsReadOnly` | `False` | 편집 불가 상태지만 텍스트 선택·복사는 허용 |
| `AcceptsReturn` | `False` | `True`면 `Enter` 키로 줄바꿈 입력 |
| `AcceptsTab` | `False` | `True`면 `Tab` 키로 탭 문자 삽입 |
| `TextWrapping` | `NoWrap` | `Wrap`으로 설정하면 컨트롤 너비에서 자동 줄바꿈 |
| `VerticalScrollBarVisibility` | `Hidden` | 여러 줄 입력 시 `Auto`로 설정해 스크롤바 표시 |
| `CharacterCasing` | `Normal` | `Upper` 또는 `Lower`로 대소문자 자동 변환 |

여러 줄 메모 입력란은 보통 다음처럼 구성합니다.

```xml
<TextBox x:Name="MemoTextBox"
         Height="100"
         MaxLength="500"
         AcceptsReturn="True"
         TextWrapping="Wrap"
         VerticalScrollBarVisibility="Auto"
         Padding="8,6"
         TextChanged="MemoTextBox_TextChanged" />
```

`TextChanged` 이벤트에서 글자 수를 세어 하단 상태 문구를 갱신하면 사용자 경험이 크게 좋아집니다.

```csharp
private void MemoTextBox_TextChanged(object sender, TextChangedEventArgs e)
{
    if (MemoCountText is null)
        return;

    int length = MemoTextBox.Text.Length;
    MemoCountText.Text = $"{length} / {MemoTextBox.MaxLength}자";
}
```

> **주의**: XAML 초기화 도중 `TextBox`에 기본 `Text` 값이 지정되어 있으면 `MemoCountText`가 아직 생성되기 전에 `TextChanged`가 먼저 호출될 수 있습니다. 코드 비하인드 이벤트 핸들러에서는 반드시 `null` 확인 습관을 들이는 것이 안전합니다.

### `PasswordBox`와 보안 고려 사항

비밀번호 입력에는 `TextBox` 대신 `PasswordBox`를 사용합니다. `PasswordBox`는 입력 문자를 마스킹 문자(`PasswordChar`, 기본값 `●`)로 가려 주며, **의도적으로 `Password`가 의존성 프로퍼티(DependencyProperty)가 아닙니다.** 따라서 일반 XAML 데이터 바인딩으로 `Password`를 직접 묶을 수 없습니다.

```xml
<PasswordBox x:Name="PasswordInput"
             MaxLength="32"
             PasswordChar="●"
             Padding="6,4"
             PasswordChanged="PasswordInput_PasswordChanged" />
```

코드 비하인드에서는 `PasswordInput.Password`로 값을 읽거나, 메모리에 평문 문자열을 오래 남기지 않기 위해 `SecureString` 기반의 `PasswordInput.SecurePassword`를 사용할 수 있습니다. 다만 현대 .NET(8/9)에서는 Microsoft 공식 문서에서도 `SecureString`이 메모리 보호를 완벽히 보장하지는 않는다고 안내하므로, 서버 전송 전 즉시 해시하거나 전송 버퍼를 최소화하는 설계를 함께 병행해야 합니다.

---

## 5.4 명령 실행: `Button`, `RepeatButton`, `ToggleButton`

### `Button`과 기본/취소 버튼

대화상자나 입력 폼에서는 `Enter` 키를 눌렀을 때 실행되는 **기본 버튼(`IsDefault="True"`)**과 `Esc` 키를 눌렀을 때 실행되는 **취소 버튼(`IsCancel="True"`)**을 지정하는 것이 데스크톱 앱의 기본 예절입니다.

```xml
<StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
    <Button Content="취소"
            Width="88"
            Margin="0,0,8,0"
            IsCancel="True"
            Click="CancelButton_Click" />
    <Button Content="저장"
            Width="88"
            IsDefault="True"
            Click="SaveButton_Click" />
</StackPanel>
```

`Button` 내부에 아이콘 텍스트와 설명을 함께 넣는 복합 콘텐츠 예시도 자주 쓰입니다.

```xml
<Button Padding="14,8" Click="ExportButton_Click">
    <StackPanel Orientation="Horizontal">
        <TextBlock Text="&#xE74E;"
                   FontFamily="Segoe MDL2 Assets"
                   FontSize="16"
                   VerticalAlignment="Center"
                   Margin="0,0,8,0" />
        <TextBlock Text="CSV로 내보내기"
                   VerticalAlignment="Center" />
    </StackPanel>
</Button>
```

> **참고**: `Button`은 `IsEnabled="False"`가 되면 클릭 이벤트를 받지 않고 기본 흐림 스타일로 전환됩니다. 11장에서 배울 MVVM의 `ICommand.CanExecute`를 연결하면 조건에 따라 버튼 활성/비활성을 자동으로 제어할 수 있습니다.

### 특수 버튼 변형

WPF는 `ButtonBase`에서 파생된 여러 버튼 컨트롤을 기본 제공합니다.

- **`RepeatButton`**: 사용자가 마우스를 누르고 있는 동안 `Delay` 이후 `Interval` 간격으로 `Click` 이벤트를 반복 발생시킵니다. 숫자 증감(Stepper) 버튼에 적합합니다.
- **`ToggleButton`**: 한 번 누르면 `IsChecked="True"` 상태가 유지되고, 다시 누르면 `False`로 돌아옵니다. 툴바의 굵게/기울임 버튼처럼 상태 토글이 필요할 때 사용합니다.

---

## 5.5 선택 컨트롤: `CheckBox`와 `RadioButton`

### `CheckBox`: 독립 선택과 3상태(`IsThreeState`)

`CheckBox`는 서로 독립적인 옵션을 켜고 끌 때 사용합니다. 특징적으로 `IsChecked` 프로퍼티의 타입이 `bool`이 아니라 `bool?`(Nullable Boolean)입니다. 덕분에 `IsThreeState="True"`로 설정하면 `true`(체크), `false`(해제), `null`(불확정/부분 선택)의 세 가지 상태를 표현할 수 있습니다.

```xml
<StackPanel Margin="0,4">
    <CheckBox x:Name="SelectAllCheck"
              Content="전체 약관 동의"
              IsThreeState="True"
              FontWeight="SemiBold"
              Click="SelectAllCheck_Click" />
    <StackPanel Margin="20,6,0,0">
        <CheckBox x:Name="TermsCheck"
                  Content="[필수] 서비스 이용약관 동의"
                  Checked="ChildCheck_Changed"
                  Unchecked="ChildCheck_Changed" />
        <CheckBox x:Name="PrivacyCheck"
                  Content="[필수] 개인정보 수집 및 이용 동의"
                  Margin="0,4,0,0"
                  Checked="ChildCheck_Changed"
                  Unchecked="ChildCheck_Changed" />
        <CheckBox x:Name="MarketingCheck"
                  Content="[선택] 이벤트 및 소식 수신 동의"
                  Margin="0,4,0,0"
                  Checked="ChildCheck_Changed"
                  Unchecked="ChildCheck_Changed" />
    </StackPanel>
</StackPanel>
```

하위 체크박스들의 상태에 따라 상위 체크박스를 `true`/`false`/`null`로 동기화하는 로직은 실무에서 매우 자주 등장합니다.

```csharp
private void SelectAllCheck_Click(object sender, RoutedEventArgs e)
{
    bool isChecked = SelectAllCheck.IsChecked == true;
    TermsCheck.IsChecked = isChecked;
    PrivacyCheck.IsChecked = isChecked;
    MarketingCheck.IsChecked = isChecked;
}

private void ChildCheck_Changed(object sender, RoutedEventArgs e)
{
    bool?[] states =
    [
        TermsCheck.IsChecked,
        PrivacyCheck.IsChecked,
        MarketingCheck.IsChecked
    ];

    if (states.All(s => s == true))
        SelectAllCheck.IsChecked = true;
    else if (states.All(s => s == false))
        SelectAllCheck.IsChecked = false;
    else
        SelectAllCheck.IsChecked = null;
}
```

### `RadioButton`: 상호 배타적 선택과 `GroupName`

같은 부모 패널 안에 놓인 `RadioButton`들은 자동으로 하나의 그룹이 되어 그중 하나만 선택할 수 있습니다. 만약 서로 다른 패널에 나뉘어 있는 라디오 버튼을 같은 그룹으로 묶거나, 반대로 같은 패널 안에 두 개의 독립 그룹을 만들고 싶다면 `GroupName` 프로퍼티를 명시합니다.

```xml
<StackPanel Orientation="Horizontal">
    <RadioButton Content="개인" GroupName="AccountType" IsChecked="True" Margin="0,0,16,0" />
    <RadioButton Content="기업" GroupName="AccountType" Margin="0,0,16,0" />
</StackPanel>
```

---

## 5.6 목록 선택: `ComboBox`

`ComboBox`는 화면 공간을 아끼면서 여러 옵션 중 하나를 선택하게 해 줍니다. 정적인 소규모 목록은 `ComboBoxItem`을 XAML에 직접 적을 수 있고, 실무에서는 대개 `ItemsSource`에 컬렉션을 연결합니다.

```xml
<ComboBox x:Name="DepartmentCombo"
          Width="220"
          DisplayMemberPath="Name"
          SelectedValuePath="Code"
          SelectionChanged="DepartmentCombo_SelectionChanged" />
```

C# 코드 비하인드에서 레코드 목록을 바인딩하면 선택된 값과 객체를 깔끔하게 다룰 수 있습니다.

```csharp
public record Department(string Code, string Name);

private void InitializeDepartments()
{
    DepartmentCombo.ItemsSource = new List<Department>
    {
        new("DEV", "플랫폼개발팀"),
        new("SEC", "정보보안팀"),
        new("OPS", "서비스운영팀"),
        new("QA",  "품질보증팀")
    };
    DepartmentCombo.SelectedValue = "DEV";
}

private void DepartmentCombo_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    if (DepartmentCombo.SelectedItem is Department dept)
    {
        StatusText.Text = $"선택 부서: {dept.Name} ({dept.Code})";
    }
}
```

`IsEditable="True"`로 설정하면 사용자가 목록에 없는 값을 직접 타이핑할 수 있습니다. 이때는 `SelectedItem`이 `null`이 될 수 있으므로 `Text` 프로퍼티를 함께 확인해야 합니다.

---

## 5.7 날짜 선택: `DatePicker`

`DatePicker`는 텍스트 입력과 달력 팝업을 결합한 컨트롤입니다. 날짜 형식과 선택 가능 범위를 손쉽게 제한할 수 있습니다.

```xml
<DatePicker x:Name="BirthDatePicker"
            SelectedDateFormat="Short"
            DisplayDateStart="1920-01-01"
            FirstDayOfWeek="Sunday"
            IsTodayHighlighted="True"
            SelectedDateChanged="BirthDatePicker_SelectedDateChanged" />
```

| 프로퍼티 | 설명 |
| --- | --- |
| `SelectedDate` | 선택된 날짜(`DateTime?`). 미선택 시 `null` |
| `DisplayDateStart` / `DisplayDateEnd` | 달력에서 이동·선택할 수 있는 최소/최대 날짜 |
| `BlackoutDates` | 공휴일 등 선택을 막을 날짜 범위 컬렉션 |
| `SelectedDateFormat` | `Short`(짧은 날짜) 또는 `Long`(긴 날짜) |

> **팁**: 미래 날짜 입력을 막으려면 초기화 코드에서 `BirthDatePicker.DisplayDateEnd = DateTime.Today;`를 지정하면 별도의 검증 코드 없이도 사용자가 오늘 이후 날짜를 고르지 못하게 됩니다.

---

## 5.8 영역 접기·펼치기: `Expander`

설정이 많은 화면에서 자주 쓰지 않는 고급 옵션을 처음부터 모두 펼쳐 두면 사용자가 압도됩니다. `Expander`는 `HeaderedContentControl`로, 제목을 클릭해 내부 영역을 부드럽게 접거나 펼칠 수 있게 합니다.

```xml
<Expander Header="고급 알림 설정"
          IsExpanded="False"
          ExpandDirection="Down"
          BorderBrush="#D0D7DE"
          BorderThickness="1"
          Padding="12">
    <StackPanel>
        <CheckBox Content="로그인 시 이메일 알림 받기" IsChecked="True" Margin="0,0,0,6" />
        <CheckBox Content="주간 리포트 자동 발송" Margin="0,0,0,6" />
        <StackPanel Orientation="Horizontal">
            <TextBlock Text="알림 주기(분):" VerticalAlignment="Center" Margin="0,0,8,0" />
            <Slider x:Name="IntervalSlider"
                    Minimum="5" Maximum="60" Value="15"
                    Width="160"
                    TickFrequency="5"
                    IsSnapToTickEnabled="True"
                    VerticalAlignment="Center" />
            <TextBlock Text="{Binding Value, ElementName=IntervalSlider, StringFormat='{}{0:F0}분'}"
                       Margin="8,0,0,0"
                       VerticalAlignment="Center" />
        </StackPanel>
    </StackPanel>
</Expander>
```

위 코드에서는 `Slider`의 현재 값을 `TextBlock`에 ElementName 바인딩으로 바로 표시했습니다. 데이터 바인딩의 세부 원리는 9장에서 본격적으로 다루지만, 간단한 UI 연동은 이렇게 XAML 한 줄로도 간결하게 표현할 수 있습니다.

---

## 5.9 종합 실습: 회원 가입 입력 폼

지금까지 살펴본 기본 컨트롤들을 조합해 깔끔한 회원 가입 폼(`MainWindow.xaml`)을 완성해 봅시다. `Grid`의 2열 구조(`Auto` + `*`)로 라벨과 입력란을 정렬하고, 하단에 `Expander`와 기본/취소 버튼을 배치합니다.

### `MainWindow.xaml`

```xml
<Window x:Class="ControlDemo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="회원 가입"
        Width="520" Height="640"
        MinWidth="460" MinHeight="560"
        WindowStartupLocation="CenterScreen">
    <Grid Margin="24">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>

        <StackPanel Grid.Row="0" Margin="0,0,0,18">
            <TextBlock Text="새 계정 만들기" FontSize="22" FontWeight="Bold" />
            <TextBlock Text="필수 항목(*)을 모두 입력한 뒤 가입하기 버튼을 누르세요."
                       Foreground="#57606A" Margin="0,4,0,0" />
        </StackPanel>

        <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto">
            <StackPanel>
                <Grid>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="120" />
                        <ColumnDefinition Width="*" />
                    </Grid.ColumnDefinitions>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="Auto" />
                    </Grid.RowDefinitions>

                    <Label Grid.Row="0" Grid.Column="0" Content="아이디(_I) *"
                           Target="{Binding ElementName=UserIdBox}" VerticalContentAlignment="Center" />
                    <TextBox Grid.Row="0" Grid.Column="1" x:Name="UserIdBox"
                             MaxLength="20" Padding="6,4" Margin="0,0,0,10" />

                    <Label Grid.Row="1" Grid.Column="0" Content="비밀번호(_P) *"
                           Target="{Binding ElementName=PasswordBox}" VerticalContentAlignment="Center" />
                    <PasswordBox Grid.Row="1" Grid.Column="1" x:Name="PasswordBox"
                                 MaxLength="32" Padding="6,4" Margin="0,0,0,10" />

                    <Label Grid.Row="2" Grid.Column="0" Content="소속 부서 *"
                           Target="{Binding ElementName=DeptCombo}" VerticalContentAlignment="Center" />
                    <ComboBox Grid.Row="2" Grid.Column="1" x:Name="DeptCombo"
                              DisplayMemberPath="Name" SelectedValuePath="Code"
                              Padding="6,4" Margin="0,0,0,10" />

                    <Label Grid.Row="3" Grid.Column="0" Content="생년월일"
                           Target="{Binding ElementName=BirthPicker}" VerticalContentAlignment="Center" />
                    <DatePicker Grid.Row="3" Grid.Column="1" x:Name="BirthPicker"
                                Margin="0,0,0,10" />

                    <TextBlock Grid.Row="4" Grid.Column="0" Text="계정 유형"
                               VerticalAlignment="Center" Margin="6,0,0,10" />
                    <StackPanel Grid.Row="4" Grid.Column="1" Orientation="Horizontal" Margin="0,0,0,10">
                        <RadioButton x:Name="PersonalRadio" Content="개인" GroupName="Role"
                                     IsChecked="True" Margin="0,0,18,0" />
                        <RadioButton x:Name="TeamRadio" Content="팀/기업" GroupName="Role" />
                    </StackPanel>

                    <TextBlock Grid.Row="5" Grid.Column="0" Text="소개 메모"
                               Margin="6,6,0,0" VerticalAlignment="Top" />
                    <StackPanel Grid.Row="5" Grid.Column="1">
                        <TextBox x:Name="MemoBox" Height="76" MaxLength="200"
                                 AcceptsReturn="True" TextWrapping="Wrap"
                                 VerticalScrollBarVisibility="Auto" Padding="6,4"
                                 TextChanged="MemoBox_TextChanged" />
                        <TextBlock x:Name="MemoCountText" Text="0 / 200자"
                                   FontSize="11" Foreground="#57606A"
                                   HorizontalAlignment="Right" Margin="0,2,0,10" />
                    </StackPanel>
                </Grid>

                <Expander Header="약관 동의 및 선택 옵션" IsExpanded="True"
                          BorderBrush="#D0D7DE" BorderThickness="1" Padding="12" Margin="0,4,0,0">
                    <StackPanel>
                        <CheckBox x:Name="TermsCheck" Content="[필수] 서비스 이용약관에 동의합니다."
                                  Margin="0,0,0,6" />
                        <CheckBox x:Name="NewsletterCheck" Content="[선택] 제품 업데이트 소식을 받겠습니다." />
                    </StackPanel>
                </Expander>
            </StackPanel>
        </ScrollViewer>

        <TextBlock Grid.Row="2" x:Name="ValidationText"
                   Foreground="#CF222E" Margin="0,12,0,8" TextWrapping="Wrap" />

        <StackPanel Grid.Row="3" Orientation="Horizontal" HorizontalAlignment="Right">
            <Button Content="초기화" Width="88" Height="32" Margin="0,0,8,0"
                    IsCancel="True" Click="ResetButton_Click" />
            <Button Content="가입하기" Width="100" Height="32"
                    IsDefault="True" Click="SubmitButton_Click" />
        </StackPanel>
    </Grid>
</Window>
```

### `MainWindow.xaml.cs`

```csharp
using System.Windows;
using System.Windows.Controls;

namespace ControlDemo;

public record DeptItem(string Code, string Name);

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        DeptCombo.ItemsSource = new List<DeptItem>
        {
            new("DEV", "플랫폼개발팀"),
            new("SEC", "정보보안팀"),
            new("OPS", "서비스운영팀"),
            new("QA",  "품질보증팀")
        };
        DeptCombo.SelectedIndex = 0;
        BirthPicker.DisplayDateEnd = DateTime.Today;
    }

    private void MemoBox_TextChanged(object sender, TextChangedEventArgs e)
    {
        if (MemoCountText is null)
            return;

        MemoCountText.Text = $"{MemoBox.Text.Length} / {MemoBox.MaxLength}자";
    }

    private void ResetButton_Click(object sender, RoutedEventArgs e)
    {
        UserIdBox.Clear();
        PasswordBox.Clear();
        DeptCombo.SelectedIndex = 0;
        BirthPicker.SelectedDate = null;
        PersonalRadio.IsChecked = true;
        MemoBox.Clear();
        TermsCheck.IsChecked = false;
        NewsletterCheck.IsChecked = false;
        ValidationText.Text = string.Empty;
        UserIdBox.Focus();
    }

    private void SubmitButton_Click(object sender, RoutedEventArgs e)
    {
        if (string.IsNullOrWhiteSpace(UserIdBox.Text))
        {
            ValidationText.Text = "아이디를 입력해 주세요.";
            UserIdBox.Focus();
            return;
        }

        if (PasswordBox.Password.Length < 8)
        {
            ValidationText.Text = "비밀번호는 8자 이상이어야 합니다.";
            PasswordBox.Focus();
            return;
        }

        if (TermsCheck.IsChecked != true)
        {
            ValidationText.Text = "필수 서비스 이용약관에 동의해 주세요.";
            return;
        }

        ValidationText.Text = string.Empty;
        string deptName = (DeptCombo.SelectedItem as DeptItem)?.Name ?? "미선택";
        string accountType = PersonalRadio.IsChecked == true ? "개인" : "팀/기업";

        MessageBox.Show(
            $"아이디: {UserIdBox.Text}\n부서: {deptName}\n유형: {accountType}",
            "가입 완료",
            MessageBoxButton.OK,
            MessageBoxImage.Information);
    }
}
```

이 예제는 단순한 컨트롤 배치를 넘어 `Target` 액세스 키, `IsDefault`/`IsCancel`, `DisplayDateEnd`, `null` 안전 이벤트 처리, 그리고 `ValidationText`를 통한 즉시 피드백까지 실무 입력 화면의 기본기를 모두 담고 있습니다.

---

## 요약

- WPF 컨트롤은 `FrameworkElement`, `Control`, `ContentControl`, `HeaderedContentControl`, `ItemsControl` 계층을 따르며, `ContentControl` 안에는 문자열뿐 아니라 임의의 UI 트리를 넣을 수 있습니다.
- 단순 텍스트 출력과 부분 서식은 가벼운 `TextBlock`을, 액세스 키(`Alt + 문자`)와 입력 포커스 연동(`Target`)이 필요할 때는 `Label`을 사용합니다.
- `PasswordBox.Password`는 보안을 위해 의존성 프로퍼티가 아니므로 일반 데이터 바인딩을 직접 사용할 수 없습니다.
- `Button`에는 `IsDefault="True"`(`Enter`)와 `IsCancel="True"`(`Esc`)를 지정해 키보드 조작성을 높입니다.
- `CheckBox.IsChecked`는 `bool?` 타입으로 `IsThreeState="True"`와 결합해 전체/부분/해제 상태를 표현하며, `RadioButton`은 `GroupName`으로 독립 그룹을 분리합니다.
- `ComboBox`는 `DisplayMemberPath`와 `SelectedValuePath`로 객체 컬렉션을 깔끔하게 연결하고, `DatePicker`는 `DisplayDateStart`/`DisplayDateEnd`/`BlackoutDates`로 입력 범위를 제어합니다.
- `Expander`를 활용하면 고급 옵션이나 부가 정보를 접어 두어 초기 화면의 복잡도를 낮출 수 있습니다.

---

## 연습문제

1. `TextBlock`과 `Label`의 상속 구조 차이를 설명하고, 업무용 데이터 테이블의 셀 1,000개에 텍스트를 표시할 때 어느 컨트롤을 선택해야 하는지 이유를 작성해 보세요.
2. 본문의 회원 가입 폼에 **"비밀번호 확인"** `PasswordBox`를 추가하고, 두 비밀번호가 일치하지 않을 때 `ValidationText`에 경고 메시지를 출력하도록 수정해 보세요.
3. 3상태 `CheckBox`를 이용해 "전체 선택" 체크박스와 4개의 하위 옵션 체크박스를 만들고, 부분 선택(`null`) 상태에서 "전체 선택"을 클릭했을 때 모두 체크되도록 구현해 보세요.
4. `ComboBox`의 `IsEditable="True"` 옵션을 켜서 사용자가 목록에 없는 부서명을 직접 입력할 수 있게 바꾸고, 제출 시 `SelectedItem`이 `null`이면 `ComboBox.Text` 값을 사용하도록 코드를 수정해 보세요.
5. `DatePicker`의 `BlackoutDates` 컬렉션을 사용해 오늘을 기준으로 지난 7일 동안의 날짜를 선택할 수 없도록 막는 초기화 코드를 작성해 보세요.

---

📖 [◀ 이전: 4장. 레이아웃 패널과 반응형 배치](ch04-레이아웃패널과반응형배치.md) | [목차](00-목차.md) | [다음: 6장. 라우티드 이벤트와 입력 처리 ▶](ch06-라우티드이벤트와입력처리.md)
