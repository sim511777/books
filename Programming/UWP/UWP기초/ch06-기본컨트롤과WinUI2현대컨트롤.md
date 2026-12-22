# 6장. 기본 컨트롤과 WinUI 2 현대 컨트롤

📖 [◀ 이전: 5장. 적응형 레이아웃과 VisualStateManager](ch05-적응형레이아웃과VisualStateManager.md) | [목차](00-목차.md) | [다음: 7장. 페이지 내비게이션과 NavigationView ▶](ch07-페이지내비게이션과NavigationView.md)

---

UWP는 Windows 운영체제에 내장된 기본 컨트롤(`Windows.UI.Xaml.Controls`)과 NuGet 패키지로 제공되는 WinUI 2 컨트롤(`Microsoft.UI.Xaml.Controls`)을 함께 사용합니다. 기본 컨트롤만으로도 폼과 입력 화면을 구성할 수 있지만, Windows 11 스타일의 세련된 UX와 `InfoBar`, `TeachingTip`, `NumberBox`, `ItemsRepeater` 같은 현대적 컨트롤을 활용하면 사용자 피드백과 코드 품질이 크게 향상됩니다.

이 장에서는 실무에서 가장 자주 사용하는 기본 입력·선택 컨트롤의 핵심 속성을 정리하고, WinUI 2가 제공하는 주요 현대 컨트롤을 실전 예제와 함께 살펴봅니다.

## 6.1 기본 컨트롤과 WinUI 2 네임스페이스

4장에서 `Microsoft.UI.Xaml` 패키지를 설치하고 `App.xaml`에 `XamlControlsResources`를 병합했다면, 각 페이지에서 다음 네임스페이스를 선언해 WinUI 2 컨트롤을 사용할 수 있습니다.

```xml
<Page
    x:Class="ControlsDemo.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:muxc="using:Microsoft.UI.Xaml.Controls">
```

> **참고**: `Button`, `TextBox`, `ToggleSwitch`, `ComboBox` 같은 기본 컨트롤은 접두사 없이 바로 사용하며, WinUI 2에 추가되거나 개선된 컨트롤(`InfoBar`, `TeachingTip`, `NumberBox`, `ItemsRepeater`, `NavigationView` 등)은 `muxc:` 접두사를 붙여 구분합니다.

## 6.2 버튼과 텍스트 입력 컨트롤

### Button, AccentButtonStyle, DropDownButton

UWP의 `Button`은 일반 텍스트뿐 아니라 아이콘과 텍스트를 조합한 임의의 XAML 콘텐츠를 담을 수 있습니다. 화면에서 가장 중요한 기본 작업(Primary Action)에는 `AccentButtonStyle`을 적용해 시각적 우선순위를 강조합니다.

```xml
<StackPanel Orientation="Horizontal" Spacing="12">
    <Button Content="취소" Click="CancelButton_Click" />

    <Button Content="저장"
            Style="{ThemeResource AccentButtonStyle}"
            Click="SaveButton_Click" />

    <Button Click="RefreshButton_Click">
        <StackPanel Orientation="Horizontal" Spacing="8">
            <SymbolIcon Symbol="Refresh" />
            <TextBlock Text="새로 고침" />
        </StackPanel>
    </Button>

    <muxc:DropDownButton Content="내보내기">
        <muxc:DropDownButton.Flyout>
            <MenuFlyout Placement="Bottom">
                <MenuFlyoutItem Text="PDF로 저장" Click="ExportPdf_Click" />
                <MenuFlyoutItem Text="CSV로 저장" Click="ExportCsv_Click" />
                <MenuFlyoutSeparator />
                <MenuFlyoutItem Text="클립보드로 복사" Click="CopyText_Click" />
            </MenuFlyout>
        </muxc:DropDownButton.Flyout>
    </muxc:DropDownButton>
</StackPanel>
```

### TextBox, PasswordBox, AutoSuggestBox

입력 폼을 작성할 때는 별도의 `TextBlock` 라벨을 일일이 배치하는 대신 `Header` 속성과 `PlaceholderText` 속성을 활용하면 접근성과 간격이 일관되게 유지됩니다.

```xml
<StackPanel Spacing="16" MaxWidth="420">
    <TextBox x:Name="EmailBox"
             Header="이메일"
             PlaceholderText="name@example.com"
             InputScope="EmailSmtpAddress" />

    <PasswordBox x:Name="PasswordInput"
                 Header="비밀번호"
                 PlaceholderText="8자 이상 입력" />

    <TextBox x:Name="MemoBox"
             Header="메모"
             PlaceholderText="추가 설명을 입력하세요"
             AcceptsReturn="True"
             TextWrapping="Wrap"
             Height="96" />

    <AutoSuggestBox x:Name="SearchBox"
                    Header="문서 검색"
                    PlaceholderText="검색어를 입력하세요"
                    QueryIcon="Find"
                    TextChanged="SearchBox_TextChanged"
                    QuerySubmitted="SearchBox_QuerySubmitted" />
</StackPanel>
```

`AutoSuggestBox`는 사용자가 글자를 입력할 때마다 `TextChanged` 이벤트를 발생시키므로, 제안 목록을 실시간으로 필터링해 보여줄 수 있습니다.

```csharp
private readonly List<string> _keywords = new List<string>
{
    "AdaptiveTrigger", "ContentDialog", "InfoBar",
    "ItemsRepeater", "NavigationView", "NumberBox", "TeachingTip"
};

private void SearchBox_TextChanged(
    AutoSuggestBox sender,
    AutoSuggestBoxTextChangedEventArgs args)
{
    if (args.Reason == AutoSuggestionBoxTextChangeReason.UserInput)
    {
        var query = sender.Text.Trim();
        sender.ItemsSource = string.IsNullOrEmpty(query)
            ? null
            : _keywords.Where(k => k.IndexOf(query, StringComparison.OrdinalIgnoreCase) >= 0)
                       .ToList();
    }
}

private void SearchBox_QuerySubmitted(
    AutoSuggestBox sender,
    AutoSuggestBoxQuerySubmittedEventArgs args)
{
    string selected = args.ChosenSuggestion?.ToString() ?? args.QueryText;
    // 선택된 검색어로 필터링 또는 페이지 이동 수행
}
```

## 6.3 선택과 토글 컨트롤

설정을 켜고 끄거나 여러 옵션 중 하나를 선택할 때는 용도에 맞는 컨트롤을 골라야 합니다.

| 컨트롤 | 적합한 용도 | 주요 속성/이벤트 |
| :--- | :--- | :--- |
| `ToggleSwitch` | **즉시 적용**되는 온/오프 설정(예: 다크 모드, 알림) | `IsOn`, `OnContent`, `OffContent`, `Toggled` |
| `CheckBox` | 제출 버튼을 누르기 전까지 대기하는 선택 항목, 다중 선택 | `IsChecked` (`bool?`), `IsThreeState` |
| `RadioButton` | 상호 배타적인 2~4개 옵션 선택 | `GroupName`, `IsChecked` |
| `ComboBox` | 5개 이상의 옵션 중 단일 선택 | `ItemsSource`, `SelectedItem`, `PlaceholderText` |

```xml
<StackPanel Spacing="12" MaxWidth="360">
    <ToggleSwitch x:Name="AutoSaveSwitch"
                  Header="자동 저장"
                  OnContent="켜짐"
                  OffContent="꺼짐"
                  IsOn="True"
                  Toggled="AutoSaveSwitch_Toggled" />

    <ComboBox x:Name="ThemeCombo"
              Header="앱 테마"
              PlaceholderText="테마 선택"
              SelectedIndex="0"
              HorizontalAlignment="Stretch">
        <x:String>시스템 설정 따름</x:String>
        <x:String>라이트 모드</x:String>
        <x:String>다크 모드</x:String>
    </ComboBox>

    <CheckBox x:Name="AgreeCheck"
              Content="변경 사항을 적용하기 전에 백업을 생성합니다."
              IsChecked="True" />
</StackPanel>
```

> **팁**: `CheckBox.IsChecked`는 `bool?`(Nullable bool) 타입입니다. C#에서 조건문을 작성할 때는 `if (AgreeCheck.IsChecked == true)`처럼 명확하게 비교하는 것이 안전합니다.

## 6.4 WinUI 2 현대 컨트롤: InfoBar, TeachingTip, NumberBox

### InfoBar: 비차단(Non-blocking) 상태 배너

예전에는 오류나 안내 메시지를 보여줄 때마다 팝업(`MessageDialog`나 `ContentDialog`)을 띄워 사용자 흐름을 끊는 경우가 많았습니다. WinUI 2의 `InfoBar`는 페이지 상단이나 폼 내부에 자연스럽게 표시되어 작업 흐름을 방해하지 않으면서 중요한 상태 변화를 전달합니다.

`Severity` 속성은 `Informational`, `Success`, `Warning`, `Error` 4가지를 지원하며, 심각도에 따라 아이콘과 배경색이 자동으로 바뀝니다.

```xml
<muxc:InfoBar x:Name="StatusInfoBar"
              IsOpen="False"
              IsClosable="True"
              Severity="Informational"
              Title="안내"
              Message="변경 사항이 저장되었습니다.">
    <muxc:InfoBar.ActionButton>
        <Button Content="실행 취소" Click="UndoButton_Click" />
    </muxc:InfoBar.ActionButton>
</muxc:InfoBar>
```

C# 코드에서는 작업 결과에 따라 `Severity`, `Title`, `Message`, `IsOpen`을 갱신하기만 하면 됩니다.

```csharp
private void ShowStatus(
    Microsoft.UI.Xaml.Controls.InfoBarSeverity severity,
    string title,
    string message)
{
    StatusInfoBar.Severity = severity;
    StatusInfoBar.Title = title;
    StatusInfoBar.Message = message;
    StatusInfoBar.IsOpen = true;
}
```

### TeachingTip: 문맥 기반 기능 안내

`TeachingTip`은 특정 UI 요소(`Target`)를 가리키며 새로운 기능이나 사용 팁을 부드럽게 안내할 때 사용합니다. 사용자가 바깥 영역을 클릭하면 자동으로 닫히게 하려면 `IsLightDismissEnabled="True"`를 설정합니다.

```xml
<Grid>
    <Button x:Name="SyncButton"
            Content="클라우드 동기화"
            Click="SyncButton_Click" />

    <muxc:TeachingTip x:Name="SyncTip"
                      Target="{x:Bind SyncButton}"
                      Title="자동 동기화 지원"
                      Subtitle="이제 작업 내용을 5분마다 자동으로 백업합니다."
                      IsLightDismissEnabled="True"
                      PreferredPlacement="Bottom"
                      ActionButtonContent="자세히 보기"
                      CloseButtonContent="확인"
                      ActionButtonClick="SyncTip_ActionButtonClick">
        <muxc:TeachingTip.IconSource>
            <muxc:SymbolIconSource Symbol="Sync" />
        </muxc:TeachingTip.IconSource>
    </muxc:TeachingTip>
</Grid>
```

```csharp
private void SyncButton_Click(object sender, RoutedEventArgs e)
{
    SyncTip.IsOpen = true;
}

private void SyncTip_ActionButtonClick(
    Microsoft.UI.Xaml.Controls.TeachingTip sender,
    object args)
{
    sender.IsOpen = false;
    ShowStatus(
        Microsoft.UI.Xaml.Controls.InfoBarSeverity.Informational,
        "동기화 설정",
        "설정 페이지에서 백업 주기를 변경할 수 있습니다.");
}
```

> **참고**: `TeachingTip`이 가리킬 `Target` 요소가 화면에 로드되기 전에 `IsOpen = true`로 설정하면 위치 계산이 어긋날 수 있습니다. 보통 사용자의 첫 동작 직후나 페이지의 `Loaded` 이벤트 이후에 여는 것이 안정적입니다.

### NumberBox: 검증과 수식 입력을 지원하는 숫자 입력기

기존 `TextBox`로 숫자를 입력받으려면 문자 입력 차단, 범위 검사, 증감 버튼 구현 등을 모두 직접 작성해야 했습니다. WinUI 2의 `NumberBox`는 이 기능을 기본으로 내장하며, 심지어 `12 + 8` 같은 간단한 사칙연산 수식을 입력하면 결과값(`20`)으로 자동 계산하는 `AcceptsExpression` 옵션까지 제공합니다.

```xml
<StackPanel Spacing="12" MaxWidth="280">
    <muxc:NumberBox x:Name="QuantityBox"
                    Header="주문 수량"
                    Value="1"
                    Minimum="1"
                    Maximum="99"
                    SmallChange="1"
                    LargeChange="5"
                    SpinButtonPlacementMode="Inline"
                    ValueChanged="QuantityBox_ValueChanged" />

    <muxc:NumberBox x:Name="BudgetBox"
                    Header="예산 (수식 입력 가능)"
                    Value="100000"
                    Minimum="0"
                    AcceptsExpression="True"
                    SpinButtonPlacementMode="Compact"
                    PlaceholderText="예: 50000 + 25000" />
</StackPanel>
```

```csharp
private void QuantityBox_ValueChanged(
    Microsoft.UI.Xaml.Controls.NumberBox sender,
    Microsoft.UI.Xaml.Controls.NumberBoxValueChangedEventArgs args)
{
    if (double.IsNaN(args.NewValue))
    {
        sender.Value = sender.Minimum;
        return;
    }

    int quantity = (int)Math.Round(args.NewValue);
    // quantity를 사용해 합계 금액 등을 갱신
}
```

> **주의**: 사용자가 `NumberBox`의 내용을 완전히 지우면 `Value`가 `double.NaN`이 됩니다. 따라서 `ValueChanged` 이벤트에서 `double.IsNaN(args.NewValue)` 여부를 반드시 확인해야 예외나 잘못된 계산을 방지할 수 있습니다.

## 6.5 ItemsRepeater로 고성능 커스텀 목록 만들기

WinUI 2의 `ItemsRepeater`는 데이터 기반 UI를 반복 렌더링하는 경량 컨트롤입니다. `ListView`처럼 기본 선택 모드, 드래그 앤 드롭, 스크롤 뷰어를 모두 내장하지 않는 대신, **원하는 레이아웃 객체(`StackLayout`, `UniformGridLayout`)를 자유롭게 교체**하고 불필요한 오버헤드를 없앤 것이 특징입니다.

| 비교 항목 | `ListView` / `GridView` | `ItemsRepeater` |
| :--- | :--- | :--- |
| 스크롤 기능 | 자체 `ScrollViewer` 내장 | 없음 (필요시 외부에 `ScrollViewer` 배치) |
| 항목 선택(Selection) | `SelectedItem`, `SelectionMode` 기본 제공 | 기본 미제공 (직접 구현 필요) |
| 레이아웃 확장성 | 제한적 | `Layout` 속성으로 자유롭게 교체 가능 |
| 적합한 용도 | 선택/드래그/정렬이 필요한 표준 목록 | 대시보드 카드, 중첩 목록, 커스텀 레이아웃 |

다음은 `UniformGridLayout`을 적용한 `ItemsRepeater`로 반응형 카드 그리드를 구성하는 예제입니다.

```xml
<ScrollViewer VerticalScrollBarVisibility="Auto">
    <muxc:ItemsRepeater x:Name="ToolRepeater"
                        ItemsSource="{x:Bind Tools}">
        <muxc:ItemsRepeater.Layout>
            <muxc:UniformGridLayout MinItemWidth="200"
                                    MinItemHeight="96"
                                    MinColumnSpacing="12"
                                    MinRowSpacing="12"
                                    ItemsStretch="Fill" />
        </muxc:ItemsRepeater.Layout>
        <muxc:ItemsRepeater.ItemTemplate>
            <DataTemplate x:DataType="local:ToolItem">
                <Border Padding="16"
                        CornerRadius="8"
                        Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                        BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                        BorderThickness="1">
                    <StackPanel Spacing="6">
                        <TextBlock Text="{x:Bind Name}"
                                   Style="{ThemeResource BodyStrongTextBlockStyle}" />
                        <TextBlock Text="{x:Bind Description}"
                                   Foreground="{ThemeResource TextFillColorSecondaryBrush}"
                                   TextWrapping="Wrap" />
                    </StackPanel>
                </Border>
            </DataTemplate>
        </muxc:ItemsRepeater.ItemTemplate>
    </muxc:ItemsRepeater>
</ScrollViewer>
```

```csharp
public sealed class ToolItem
{
    public string Name { get; set; }
    public string Description { get; set; }
}

public ObservableCollection<ToolItem> Tools { get; } = new ObservableCollection<ToolItem>
{
    new ToolItem { Name = "InfoBar", Description = "비차단 상태 배너" },
    new ToolItem { Name = "TeachingTip", Description = "문맥 기반 기능 안내" },
    new ToolItem { Name = "NumberBox", Description = "수식 지원 숫자 입력기" },
    new ToolItem { Name = "ItemsRepeater", Description = "경량 커스텀 컬렉션" }
};
```

> **팁**: `UniformGridLayout`에 `MinItemWidth="200"`과 `ItemsStretch="Fill"`을 주면 창 너비가 변할 때 열 개수가 자동으로 조정되고, 각 카드가 남은 너비를 고르게 채웁니다. `VisualStateManager` 없이도 자연스러운 반응형 카드 그리드를 만들 수 있습니다.

## 6.6 ContentDialog로 비동기 확인 대화 상자 띄우기

사용자의 명확한 동의가 필요한 파괴적 작업(예: 파일 삭제, 초기화)에는 `InfoBar` 대신 모달 대화 상자인 `ContentDialog`를 사용합니다. `ShowAsync()`는 비동기 메서드이므로 UI 스레드를 차단하지 않고 결과를 기다립니다.

```csharp
private async void DeleteButton_Click(object sender, RoutedEventArgs e)
{
    var dialog = new ContentDialog
    {
        Title = "항목 삭제",
        Content = "선택한 항목을 영구적으로 삭제하시겠습니까? 이 작업은 되돌릴 수 없습니다.",
        PrimaryButtonText = "삭제",
        CloseButtonText = "취소",
        DefaultButton = ContentDialogButton.Close
    };

    ContentDialogResult result = await dialog.ShowAsync();
    if (result == ContentDialogResult.Primary)
    {
        ShowStatus(
            Microsoft.UI.Xaml.Controls.InfoBarSeverity.Success,
            "삭제 완료",
            "선택한 항목이 삭제되었습니다.");
    }
}
```

> **주의**: UWP에서는 한 번에 **하나의 `ContentDialog`만** 화면에 띄울 수 있습니다. 이미 열린 상태에서 또 `ShowAsync()`를 호출하면 예외가 발생하므로, 동시에 여러 대화 상자가 호출될 수 있는 경로를 막아야 합니다.

## 요약

- UWP는 기본 컨트롤(`Windows.UI.Xaml.Controls`)과 WinUI 2 현대 컨트롤(`Microsoft.UI.Xaml.Controls`, `muxc:`)을 함께 사용합니다.
- `Button`의 `AccentButtonStyle`, `DropDownButton`, `AutoSuggestBox`, `ToggleSwitch`를 목적에 맞게 선택하면 일관된 Fluent UI를 구성할 수 있습니다.
- `InfoBar`는 비차단 피드백, `TeachingTip`은 문맥 기반 기능 안내, `NumberBox`는 범위·수식 검증이 포함된 숫자 입력에 최적화되어 있습니다.
- `ItemsRepeater`는 `UniformGridLayout` 등 레이아웃을 유연하게 교체할 수 있는 경량 반복 컨트롤이며, 선택 기능이나 스크롤이 필요하면 `ListView`를 사용하거나 `ScrollViewer`로 감싸야 합니다.
- `ContentDialog`는 중요한 확인 작업에만 제한적으로 사용하며, 동시에 두 개 이상 열 수 없다는 제약을 기억해야 합니다.

## 연습문제

1. `TextBox`, `PasswordBox`, `ComboBox`, `ToggleSwitch`를 활용해 회원가입 기본 정보 입력 폼을 작성하고, 필수 입력값이 비어 있을 때 `InfoBar`(`Severity="Error"`)로 오류를 안내하도록 구현하세요.
2. `AutoSuggestBox`를 사용해 10개 이상의 도시 이름을 자동 완성으로 필터링하고, 사용자가 항목을 선택하면 선택한 도시 이름을 `InfoBar`에 표시하는 코드를 작성하세요.
3. `NumberBox` 두 개(단가, 수량)와 `AcceptsExpression="True"` 옵션을 활용해 총액을 실시간 계산하는 간단한 견적 계산기를 만들고, 빈 값(`double.NaN`)을 안전하게 처리하세요.
4. `TeachingTip`을 사용해 페이지의 특정 버튼에 도움말 팝오버를 연결하고, "다시 보지 않기" 동작을 구현하기 위한 상태 변수 설계를 작성하세요.
5. `ListView` 대신 `ItemsRepeater` + `UniformGridLayout`을 선택하는 것이 더 유리한 시나리오 2가지와, 반대로 `ListView`가 더 적합한 시나리오 2가지를 비교해 서술하세요.

---

📖 [◀ 이전: 5장. 적응형 레이아웃과 VisualStateManager](ch05-적응형레이아웃과VisualStateManager.md) | [목차](00-목차.md) | [다음: 7장. 페이지 내비게이션과 NavigationView ▶](ch07-페이지내비게이션과NavigationView.md)
