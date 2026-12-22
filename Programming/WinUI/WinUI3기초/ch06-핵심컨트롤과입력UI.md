# 6장. 핵심 컨트롤과 입력 UI

📖 [◀ 이전: 5장. 레이아웃 패널과 반응형 UI](ch05-레이아웃패널과반응형UI.md) | [목차](00-목차.md) | [다음: 7장. NavigationView와 페이지 내비게이션 ▶](ch07-NavigationView와페이지내비게이션.md)

---

레이아웃 패널로 화면의 뼈대를 세웠다면, 이제 사용자가 실제로 클릭하고, 값을 입력하고, 상태를 확인하는 **핵심 컨트롤**을 배치할 차례입니다. WinUI 3는 Windows 11의 Fluent Design 가이드라인을 기본으로 따르는 풍부한 네이티브 컨트롤 라이브러리를 제공합니다.

이 장에서는 실무 데스크톱 앱에서 가장 많이 사용하는 명령·입력 컨트롤(`Button`, `TextBox`, `NumberBox`, `ComboBox`, `ToggleSwitch`)과 사용자 피드백·대화상자 컨트롤(`InfoBar`, `TeachingTip`, `ContentDialog`)의 올바른 사용법과 WinUI 3만의 중요한 주의점을 예제 중심으로 살펴보겠습니다.

---

## 1. 버튼 계열 컨트롤과 명령 강조

WinUI 3는 작업의 중요도와 성격에 따라 버튼 스타일을 명확하게 구분합니다. 한 화면에서 가장 중요한 **주요 작업(Primary Action)** 에는 `AccentButtonStyle`을 적용하고, 보조 작업은 기본 스타일로 두어 시각적 위계를 만드는 것이 Fluent Design의 핵심입니다.

| 컨트롤 / 스타일 | 용도 | 예시 |
| :--- | :--- | :--- |
| `Button` (기본) | 일반적인 보조 명령 | 취소, 미리보기, 초기화 |
| `Button` + `AccentButtonStyle` | 화면의 핵심 실행 명령 | 저장, 게시, 생성 |
| `ToggleButton` | 켜짐/꺼짐 두 상태 전환 | 굵게(B), 사이드바 열기 |
| `DropDownButton` | 클릭 시 메뉴(`MenuFlyout`) 표시 | 내보내기 형식 선택 |
| `SplitButton` | 기본 실행 + 드롭다운 옵션 분리 | 실행 / 디버그 실행 |

### 1.1 실전 예제: 다양한 버튼과 MenuFlyout

```xml
<StackPanel Orientation="Horizontal" Spacing="8">
    <!-- 주요 작업: AccentButtonStyle -->
    <Button Content="문서 저장"
            Style="{ThemeResource AccentButtonStyle}"
            Click="OnSaveClicked" />

    <!-- 드롭다운 버튼 -->
    <DropDownButton Content="내보내기">
        <DropDownButton.Flyout>
            <MenuFlyout Placement="Bottom">
                <MenuFlyoutItem Text="PDF로 내보내기" Click="OnExportPdfClicked">
                    <MenuFlyoutItem.Icon>
                        <FontIcon Glyph="&#xEA90;" />
                    </MenuFlyoutItem.Icon>
                </MenuFlyoutItem>
                <MenuFlyoutItem Text="Markdown으로 내보내기" Click="OnExportMdClicked">
                    <MenuFlyoutItem.Icon>
                        <FontIcon Glyph="&#xE8A5;" />
                    </MenuFlyoutItem.Icon>
                </MenuFlyoutItem>
                <MenuFlyoutSeparator />
                <MenuFlyoutItem Text="클립보드에 복사" Click="OnCopyClicked" />
            </MenuFlyout>
        </DropDownButton.Flyout>
    </DropDownButton>

    <!-- 키보드 단축키가 있는 보조 버튼 -->
    <Button Content="새로 고침" Click="OnRefreshClicked">
        <Button.KeyboardAccelerators>
            <KeyboardAccelerator Key="F5" />
        </Button.KeyboardAccelerators>
    </Button>
</StackPanel>
```

> **참고**: WinUI 3에서는 `<Button.KeyboardAccelerators>`를 통해 단축키(`Ctrl+S`, `F5` 등)를 선언적으로 연결할 수 있으며, 사용자가 버튼 위에 마우스를 올렸을 때 툴팁에 단축키가 자동으로 표시됩니다.

---

## 2. 텍스트·숫자 입력: TextBox와 NumberBox

### 2.1 TextBox와 PasswordBox

`TextBox`는 WinUI 3에서 `Header`, `PlaceholderText`, `Description` 속성을 기본 제공하므로, 입력창 위 라벨과 아래 도움말을 위해 별도의 `TextBlock`을 쌓을 필요가 없습니다.

```xml
<StackPanel Spacing="12" MaxWidth="420">
    <TextBox x:Name="TitleTextBox"
             Header="프로젝트 이름"
             PlaceholderText="예: WinUI 3 노트 앱"
             MaxLength="60"
             Description="최대 60자까지 입력할 수 있습니다." />

    <TextBox x:Name="MemoTextBox"
             Header="상세 설명"
             PlaceholderText="프로젝트 목적을 간단히 적어주세요."
             AcceptsReturn="True"
             TextWrapping="Wrap"
             MinHeight="96" />

    <PasswordBox x:Name="ApiKeyBox"
                 Header="API 키"
                 PlaceholderText="비밀 키 입력"
                 PasswordRevealMode="Peek" />
</StackPanel>
```

`PasswordRevealMode="Peek"`을 사용하면 사용자가 눈 아이콘을 누르고 있는 동안에만 비밀번호가 잠시 보여 보안성과 편의성을 모두 챙길 수 있습니다.

### 2.2 NumberBox: 숫자 전용 입력과 검증

WPF에는 기본 숫자 전용 입력 컨트롤이 없어 직접 정규식 필터링을 구현해야 했지만, WinUI 3에는 강력한 `NumberBox`가 기본 포함되어 있습니다. 범위 제한(`Minimum`/`Maximum`), 스핀 버튼(`SpinButtonPlacementMode`), 그리고 간단한 수식 계산(`AcceptsExpression="True"`)까지 지원합니다.

```xml
<NumberBox x:Name="FontSizeBox"
           Header="글꼴 크기 (pt)"
           Value="14"
           Minimum="8"
           Maximum="72"
           SmallChange="1"
           LargeChange="4"
           SpinButtonPlacementMode="Inline"
           AcceptsExpression="True"
           ValidationMode="InvalidInputOverwritten"
           ValueChanged="OnFontSizeChanged" />
```

```csharp
private void OnFontSizeChanged(NumberBox sender, NumberBoxValueChangedEventArgs args)
{
    // 사용자가 입력을 지웠을 때 Value는 double.NaN이 될 수 있습니다.
    if (double.IsNaN(args.NewValue))
    {
        return;
    }

    ApplyFontSize(args.NewValue);
}
```

> **주의**: `NumberBox.Value`는 `double` 타입이며, 입력란을 완전히 비우면 `double.NaN`이 됩니다. 코드 비하인드나 ViewModel에서 값을 처리할 때는 반드시 `double.IsNaN(...)` 여부를 먼저 검사해야 합니다.

---

## 3. 선택과 토글: ComboBox, CheckBox, ToggleSwitch

### 3.1 ComboBox

`ComboBox`는 여러 옵션 중 하나를 선택할 때 사용합니다. 문자열 목록을 직접 넣거나, `DisplayMemberPath` 또는 `ItemTemplate`으로 객체 컬렉션을 표시할 수 있습니다.

```xml
<ComboBox x:Name="ThemeComboBox"
          Header="앱 테마"
          PlaceholderText="테마를 선택하세요"
          Width="240"
          SelectedIndex="0"
          SelectionChanged="OnThemeSelectionChanged">
    <ComboBoxItem Content="시스템 설정 따름" Tag="Default" />
    <ComboBoxItem Content="라이트 모드" Tag="Light" />
    <ComboBoxItem Content="다크 모드" Tag="Dark" />
</ComboBox>
```

```csharp
private void OnThemeSelectionChanged(object sender, SelectionChangedEventArgs e)
{
    if (ThemeComboBox.SelectedItem is ComboBoxItem item && item.Tag is string tag)
    {
        StatusText.Text = $"선택된 테마: {tag}";
    }
}
```

### 3.2 ToggleSwitch vs CheckBox

두 컨트롤 모두 참/거짓 상태를 다루지만 UX 용도가 다릅니다.

- **`ToggleSwitch`**: 변경 즉시 효과가 반영되는 **설정 토글**(예: 자동 저장, 다크 모드, 알림 켜기)에 사용합니다.
- **`CheckBox`**: 폼 제출 전 여러 항목을 **선택하거나 확인**(예: 이용약관 동의, 다중 선택 목록)할 때 사용합니다.

```xml
<StackPanel Spacing="12">
    <ToggleSwitch x:Name="AutoSaveSwitch"
                  Header="자동 저장"
                  OnContent="켜짐 (30초마다 저장)"
                  OffContent="꺼짐"
                  IsOn="True"
                  Toggled="OnAutoSaveToggled" />

    <CheckBox x:Name="AgreeCheckBox"
              Content="변경 사항을 저장하지 않고 종료할 때 항상 확인하기"
              IsChecked="True" />
</StackPanel>
```

---

## 4. 사용자 피드백 컨트롤: InfoBar와 TeachingTip

작업 결과나 경고, 기능 안내를 전달할 때마다 모달 팝업을 띄우면 사용자의 흐름을 끊습니다. WinUI 3는 작업 흐름을 방해하지 않으면서 명확하게 정보를 전달하는 `InfoBar`와 `TeachingTip`을 제공합니다.

### 4.1 InfoBar: 인라인 상태 및 오류 알림

`InfoBar`는 페이지 상단이나 폼 내부에 부드럽게 나타나 정보(`Informational`), 성공(`Success`), 경고(`Warning`), 오류(`Error`) 상태를 알립니다.

```xml
<InfoBar x:Name="StatusInfoBar"
         IsOpen="False"
         IsClosable="True"
         Severity="Informational"
         Title="알림"
         Message="">
    <InfoBar.ActionButton>
        <Button Content="자세히 보기" Click="OnInfoBarActionClicked" />
    </InfoBar.ActionButton>
</InfoBar>
```

```csharp
private void ShowInfoBar(InfoBarSeverity severity, string title, string message)
{
    StatusInfoBar.Severity = severity;
    StatusInfoBar.Title = title;
    StatusInfoBar.Message = message;
    StatusInfoBar.IsOpen = true;
}
```

### 4.2 TeachingTip: 특정 UI 요소에 붙는 안내 말풍선

`TeachingTip`은 `Target`으로 지정한 버튼이나 아이콘 근처에 떠서 새로운 기능이나 주의사항을 안내합니다. `IsLightDismissEnabled="True"`를 설정하면 바깥 영역을 클릭했을 때 자동으로 닫힙니다.

```xml
<Grid>
    <Button x:Name="NewFeatureButton"
            Content="빠른 요약"
            Click="OnShowTipClicked" />

    <TeachingTip x:Name="SummaryTip"
                 Target="{x:Bind NewFeatureButton}"
                 Title="새로운 기능: 빠른 요약"
                 Subtitle="현재 문서의 핵심 내용을 한눈에 정리합니다. Ctrl+Shift+S로도 실행할 수 있습니다."
                 PreferredPlacement="BottomLeft"
                 IsLightDismissEnabled="True"
                 CloseButtonContent="확인" />
</Grid>
```

```csharp
private void OnShowTipClicked(object sender, RoutedEventArgs e)
{
    SummaryTip.IsOpen = true;
}
```

---

## 5. ContentDialog: 모달 대화상자와 XamlRoot 필수 규칙

파일 삭제 확인, 저장 여부 묻기, 간단한 입력 모달처럼 **사용자의 명시적인 응답이 반드시 필요한 경우**에는 `ContentDialog`를 사용합니다.

### 5.1 WinUI 3 핵심 주의점: XamlRoot 지정

WinUI 3는 다중 창(Multi-Window)을 기본 지원하므로, `ContentDialog`가 **어느 창 위에** 떠야 하는지 알기 위해 `XamlRoot` 속성을 반드시 지정해야 합니다. 이를 빼먹으면 `ShowAsync()` 호출 시 `ArgumentException`이 발생합니다.

```csharp
using System;
using System.Threading.Tasks;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;

private async Task<bool> ConfirmDeleteAsync(string itemName)
{
    var dialog = new ContentDialog
    {
        Title = "항목 삭제",
        Content = $"'{itemName}' 항목을 정말 삭제하시겠습니까? 이 작업은 되돌릴 수 없습니다.",
        PrimaryButtonText = "삭제",
        CloseButtonText = "취소",
        DefaultButton = ContentDialogButton.Close,
        XamlRoot = this.XamlRoot // WinUI 3에서 필수!
    };

    ContentDialogResult result = await dialog.ShowAsync();
    return result == ContentDialogResult.Primary;
}
```

> **참고**: WinUI 3에서 **동시에 하나의 `ContentDialog`만** 열 수 있습니다. 이미 대화상자가 열려 있는 상태에서 두 번째 `ShowAsync()`를 호출하면 예외가 발생하므로, 비동기 이벤트가 연달아 발생할 가능성이 있다면 플래그나 대화상자 서비스(12장에서 다룹니다)로 중복 호출을 방지해야 합니다.

### 5.2 커스텀 입력 폼을 담은 ContentDialog

`Content` 속성에는 문자열뿐만 아니라 `StackPanel`, `TextBox`, `ComboBox` 같은 임의의 XAML 요소도 넣을 수 있습니다.

```csharp
private async Task<string?> PromptNewFolderNameAsync()
{
    var nameBox = new TextBox
    {
        Header = "새 폴더 이름",
        PlaceholderText = "예: 2026 프로젝트"
    };

    var dialog = new ContentDialog
    {
        Title = "폴더 만들기",
        Content = nameBox,
        PrimaryButtonText = "생성",
        CloseButtonText = "취소",
        DefaultButton = ContentDialogButton.Primary,
        XamlRoot = this.XamlRoot
    };

    // Primary 버튼 클릭 시 유효성 검사 후 닫힘 방지 가능
    dialog.PrimaryButtonClick += (sender, args) =>
    {
        if (string.IsNullOrWhiteSpace(nameBox.Text))
        {
            args.Cancel = true;
            nameBox.Description = "폴더 이름을 반드시 입력해야 합니다.";
        }
    };

    ContentDialogResult result = await dialog.ShowAsync();
    return result == ContentDialogResult.Primary ? nameBox.Text.Trim() : null;
}
```

---

## 6. 종합 실습: 프로젝트 설정 입력 폼

지금까지 살펴본 컨트롤을 조합해 깔끔한 프로젝트 설정 폼을 구성해봅시다.

```xml
<ScrollViewer Padding="24">
    <StackPanel Spacing="16" MaxWidth="520" HorizontalAlignment="Left">
        <TextBlock Text="새 프로젝트 설정" Style="{ThemeResource TitleTextBlockStyle}" />

        <InfoBar x:Name="ValidationInfoBar"
                 IsOpen="False"
                 Severity="Warning"
                 Title="입력 확인 필요" />

        <TextBox x:Name="ProjectNameBox"
                 Header="프로젝트 이름"
                 PlaceholderText="예: MyDesktopApp" />

        <NumberBox x:Name="BackupIntervalBox"
                   Header="자동 백업 주기 (분)"
                   Value="10"
                   Minimum="1"
                   Maximum="120"
                   SpinButtonPlacementMode="Inline" />

        <ComboBox x:Name="TemplateComboBox"
                  Header="프로젝트 템플릿"
                  SelectedIndex="0"
                  HorizontalAlignment="Stretch">
            <ComboBoxItem Content="빈 앱 (Blank App)" />
            <ComboBoxItem Content="내비게이션 앱 (NavigationView)" />
            <ComboBoxItem Content="대시보드 앱 (Dashboard)" />
        </ComboBox>

        <ToggleSwitch x:Name="GitInitSwitch"
                      Header="Git 저장소 자동 초기화"
                      IsOn="True" />

        <StackPanel Orientation="Horizontal" Spacing="8" Margin="0,8,0,0">
            <Button Content="생성"
                    Style="{ThemeResource AccentButtonStyle}"
                    Click="OnCreateProjectClicked" />
            <Button Content="초기화" Click="OnResetClicked" />
        </StackPanel>
    </StackPanel>
</ScrollViewer>
```

```csharp
private async void OnCreateProjectClicked(object sender, RoutedEventArgs e)
{
    string name = ProjectNameBox.Text.Trim();
    if (string.IsNullOrEmpty(name))
    {
        ValidationInfoBar.Message = "프로젝트 이름을 입력해주세요.";
        ValidationInfoBar.IsOpen = true;
        ProjectNameBox.Focus(FocusState.Programmatic);
        return;
    }

    if (double.IsNaN(BackupIntervalBox.Value))
    {
        ValidationInfoBar.Message = "자동 백업 주기를 숫자로 입력해주세요.";
        ValidationInfoBar.IsOpen = true;
        return;
    }

    ValidationInfoBar.IsOpen = false;

    var confirmDialog = new ContentDialog
    {
        Title = "생성 완료",
        Content = $"'{name}' 프로젝트가 준비되었습니다. (백업 주기: {BackupIntervalBox.Value}분)",
        CloseButtonText = "확인",
        XamlRoot = this.XamlRoot
    };
    await confirmDialog.ShowAsync();
}

private void OnResetClicked(object sender, RoutedEventArgs e)
{
    ProjectNameBox.Text = string.Empty;
    BackupIntervalBox.Value = 10;
    TemplateComboBox.SelectedIndex = 0;
    GitInitSwitch.IsOn = true;
    ValidationInfoBar.IsOpen = false;
}
```

---

## 요약

- `Button`에 `AccentButtonStyle`을 적용해 화면의 주요 작업을 강조하고, `DropDownButton`과 `KeyboardAccelerators`로 명령 접근성을 높입니다.
- `TextBox`는 `Header`, `PlaceholderText`, `Description`을 기본 제공하며, `PasswordBox`의 `PasswordRevealMode="Peek"`으로 비밀번호 입력 UX를 개선합니다.
- `NumberBox`는 숫자 입력, 범위 제한, 수식 계산을 지원하지만 빈 값일 때 `double.NaN`이 되므로 항상 검사해야 합니다.
- 즉시 적용되는 설정에는 `ToggleSwitch`, 폼 제출 전 선택·동의에는 `CheckBox`, 단일 옵션 선택에는 `ComboBox`를 사용합니다.
- `InfoBar`와 `TeachingTip`은 사용자의 작업 흐름을 끊지 않는 비모달 피드백 컨트롤입니다.
- `ContentDialog`는 WinUI 3에서 반드시 `XamlRoot`을 설정해야 하며, 한 번에 하나의 대화상자만 표시할 수 있습니다.

## 연습문제

1. 저장(`AccentButtonStyle`), 다른 이름으로 저장(`DropDownButton` + `MenuFlyout`), 닫기 버튼으로 구성된 상단 도구 모음을 작성하고 각 버튼에 `KeyboardAccelerator`(`Ctrl+S`, `Esc` 등)를 연결해보세요.
2. `NumberBox`를 이용해 할인율(0~100%)을 입력받고, 값이 변경될 때마다 원가(예: 10,000원)에 대한 최종 가격을 `TextBlock`에 실시간 표시하는 코드를 작성해보세요. (`double.NaN` 예외 처리 포함)
3. 본문의 종합 실습 폼에 `TeachingTip`을 추가하여, 사용자가 "자동 백업 주기" 옆의 물음표(`?`) 버튼을 눌렀을 때 설명 말풍선이 나타나도록 구현해보세요.
4. `ContentDialog`의 `PrimaryButtonClick` 이벤트를 활용해, 사용자가 입력한 이메일 주소에 `@` 기호가 없으면 대화상자가 닫히지 않고 오류 안내를 표시하도록 구현해보세요.
5. `InfoBar`의 `Severity` 속성 4가지(`Informational`, `Success`, `Warning`, `Error`)를 버튼 클릭으로 전환해보며 각각의 색상과 아이콘 변화를 확인하고, 실무에서 어떤 상황에 각 수준을 쓰면 좋을지 정리해보세요.

---

📖 [◀ 이전: 5장. 레이아웃 패널과 반응형 UI](ch05-레이아웃패널과반응형UI.md) | [목차](00-목차.md) | [다음: 7장. NavigationView와 페이지 내비게이션 ▶](ch07-NavigationView와페이지내비게이션.md)
