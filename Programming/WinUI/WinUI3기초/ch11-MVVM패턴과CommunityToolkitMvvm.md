# 11장. MVVM 패턴과 CommunityToolkit.Mvvm

📖 [◀ 이전: 10장. 컬렉션 컨트롤과 UI 가상화](ch10-컬렉션컨트롤과UI가상화.md) | [목차](00-목차.md) | [다음: 12장. 의존성 주입과 내비게이션 서비스 ▶](ch12-의존성주입과내비게이션서비스.md)

---

앱 규모가 커지면 `MainPage.xaml.cs` 코드 비하인드에 파일 입출력, API 호출, 검증 로직, UI 상태 관리가 모두 뒤섞이기 쉽습니다. 이렇게 되면 화면을 수정할 때 비즈니스 로직이 깨지고, UI를 띄우지 않고는 핵심 로직을 단위 테스트할 수 없습니다.

**MVVM(Model–View–ViewModel)** 패턴은 UI(View)와 데이터·동작(ViewModel, Model)을 명확히 분리해 유지보수성과 테스트 가능성을 높여 줍니다. 이 장에서는 WinUI 3 실무의 사실상 표준 라이브러리인 **`CommunityToolkit.Mvvm`**을 설치하고, 소스 생성기(Source Generator) 기반의 `[ObservableProperty]`, `[RelayCommand]`, 그리고 느슨한 결합을 위한 `WeakReferenceMessenger`까지 깔끔하게 익힙니다.

---

## 11.1 MVVM 아키텍처와 역할 분리

MVVM은 세 계층으로 역할을 나눕니다.

| 계층 | 주요 역할 | WinUI 3에서의 예 | 참조 방향 |
| --- | --- | --- | --- |
| **Model** | 도메인 데이터, 규칙, 영속성 모델 | `NoteItem`, `UserProfile`, `AppSettings` | View/ViewModel을 모름 |
| **View** | 화면 레이아웃, 스타일, 애니메이션, 바인딩 선언 | `NotesPage.xaml`, `NotesPage.xaml.cs` | ViewModel만 참조 |
| **ViewModel** | UI 상태, 사용자 명령(Command), 검증, 서비스 조율 | `NotesViewModel`, `SettingsViewModel` | Model 및 서비스 참조 (View 타입 참조 금지) |

> **핵심 원칙**: ViewModel 안에는 `Page`, `TextBox`, `ContentDialog` 같은 `Microsoft.UI.Xaml` UI 컨트롤 타입을 직접 참조하지 않습니다. 덕분에 ViewModel은 순수 C# 클래스로 남아 xUnit 같은 테스트 프레임워크에서 손쉽게 검증할 수 있습니다.

---

## 11.2 `CommunityToolkit.Mvvm` 설치하기

과거에는 `INotifyPropertyChanged`, `SetProperty`, `ICommand` 구현 클래스를 매 프로젝트마다 수십 줄씩 직접 작성했습니다. **`CommunityToolkit.Mvvm`**은 Microsoft가 공식 관리하는 경량 MVVM 라이브러리로, Roslyn 소스 생성기를 사용해 **빌드 시점에 보일러플레이트 코드를 자동 생성**합니다.

NuGet 패키지 관리자 또는 .NET CLI로 설치합니다.

```powershell
dotnet add package CommunityToolkit.Mvvm
```

또는 `.csproj` 파일의 `<ItemGroup>`에 직접 추가합니다.

```xml
<PackageReference Include="CommunityToolkit.Mvvm" Version="8.4.0" />
```

---

## 11.3 `ObservableObject`와 `[ObservableProperty]`

소스 생성기가 작동하려면 ViewModel 클래스를 **`partial`**로 선언하고 **`ObservableObject`**를 상속해야 합니다.

### 기존 수동 구현 vs 소스 생성기 비교

기존 방식에서는 속성 하나마다 Backing Field, getter, setter, `SetProperty` 호출을 모두 적어야 했습니다.

```csharp
// 기존 방식 (보일러플레이트가 많음)
private string _title = string.Empty;
public string Title
{
    get => _title;
    set
    {
        if (SetProperty(ref _title, value))
            OnPropertyChanged(nameof(HasTitle));
    }
}
```

`CommunityToolkit.Mvvm`을 사용하면 어트리뷰트 몇 줄로 똑같은 기능을 구현합니다.

```csharp
// ViewModels/NoteEditorViewModel.cs
using CommunityToolkit.Mvvm.ComponentModel;

namespace WinUI3MvvmDemo.ViewModels;

public sealed partial class NoteEditorViewModel : ObservableObject
{
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(CharacterCount))]
    [NotifyPropertyChangedFor(nameof(CanSave))]
    private string _title = string.Empty;

    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(CharacterCount))]
    [NotifyPropertyChangedFor(nameof(CanSave))]
    private string _content = string.Empty;

    [ObservableProperty]
    private bool _isDirty;

    public int CharacterCount => Content.Length;

    public bool CanSave => !string.IsNullOrWhiteSpace(Title) && !string.IsNullOrWhiteSpace(Content);

    // 소스 생성기가 자동 호출하는 partial hook
    partial void OnTitleChanged(string value) => IsDirty = true;

    partial void OnContentChanged(string value) => IsDirty = true;
}
```

> **참고**: `_title` 필드에 `[ObservableProperty]`를 붙이면 소스 생성기가 대문자로 시작하는 **`Title`** 공개 프로퍼티를 자동 생성합니다. XAML `{x:Bind}`에서는 필드가 아니라 생성된 프로퍼티(`ViewModel.Title`)를 바인딩해야 합니다.

### 최신 C# `partial` 프로퍼티 문법 참고

`CommunityToolkit.Mvvm` 8.4+와 C# 13 이상에서는 필드 대신 **`partial` 프로퍼티**에 `[ObservableProperty]`를 붙이는 문법도 지원합니다.

```csharp
[ObservableProperty]
public partial string Summary { get; set; } = string.Empty;
```

프로젝트의 `<LangVersion>` 설정에 따라 필드 기반과 `partial` 프로퍼티 기반 중 일관된 스타일을 선택하면 됩니다.

---

## 11.4 `[RelayCommand]`로 사용자 명령 연결하기

MVVM에서는 버튼 클릭 같은 사용자 동작을 코드 비하인드 이벤트 핸들러 대신 **Command(`ICommand`)**로 처리합니다. `[RelayCommand]` 어트리뷰트를 메서드에 붙이면 소스 생성기가 `SaveCommand`, `DeleteCommand` 같은 커맨드 프로퍼티를 자동으로 만듭니다.

```csharp
// ViewModels/NoteEditorViewModel.cs (계속)
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

namespace WinUI3MvvmDemo.ViewModels;

public sealed partial class NoteEditorViewModel : ObservableObject
{
    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(SaveCommand))]
    private string _title = string.Empty;

    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(SaveCommand))]
    private string _content = string.Empty;

    [ObservableProperty]
    private string _statusMessage = "작성 중";

    [ObservableProperty]
    private bool _isSaving;

    public bool CanSave() =>
        !string.IsNullOrWhiteSpace(Title) &&
        !string.IsNullOrWhiteSpace(Content) &&
        !IsSaving;

    [RelayCommand(CanExecute = nameof(CanSave))]
    private async Task SaveAsync()
    {
        IsSaving = true;
        SaveCommand.NotifyCanExecuteChanged();
        StatusMessage = "저장 중...";

        try
        {
            await Task.Delay(800); // 실제 파일/DB 저장 호출 위치
            StatusMessage = $"'{Title}' 저장 완료 ({DateTime.Now:HH:mm:ss})";
        }
        finally
        {
            IsSaving = false;
            SaveCommand.NotifyCanExecuteChanged();
        }
    }

    [RelayCommand]
    private void Clear()
    {
        Title = string.Empty;
        Content = string.Empty;
        StatusMessage = "초기화됨";
    }
}
```

### `[RelayCommand]` 명명 규칙

| 메서드 이름 | 자동 생성되는 커맨드 프로퍼티 | 타입 |
| --- | --- | --- |
| `Clear()` | `ClearCommand` | `IRelayCommand` |
| `Delete(NoteItem item)` | `DeleteCommand` | `IRelayCommand<NoteItem>` |
| `SaveAsync()` | `SaveCommand` | `IAsyncRelayCommand` |
| `LoadAsync(CancellationToken ct)` | `LoadCommand` | `IAsyncRelayCommand` (취소 지원) |

`async Task` 메서드에 `[RelayCommand]`를 붙이면 `IAsyncRelayCommand`가 생성되어 **중복 실행 방지**, **`IsRunning` 상태 추적**, **`CancellationToken` 지원**까지 기본 제공됩니다.

---

## 11.5 View와 ViewModel 연결하기 (XAML + `{x:Bind}`)

`NoteEditorPage`는 ViewModel만 노출하고, 모든 입력과 버튼 동작은 `{x:Bind}`로 연결합니다.

```csharp
// Views/NoteEditorPage.xaml.cs
using Microsoft.UI.Xaml.Controls;
using WinUI3MvvmDemo.ViewModels;

namespace WinUI3MvvmDemo.Views;

public sealed partial class NoteEditorPage : Page
{
    public NoteEditorViewModel ViewModel { get; } = new();

    public NoteEditorPage()
    {
        InitializeComponent();
    }
}
```

```xml
<!-- Views/NoteEditorPage.xaml -->
<Page
    x:Class="WinUI3MvvmDemo.Views.NoteEditorPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <StackPanel Spacing="12" Padding="24" MaxWidth="640">
        <TextBox Header="제목"
                 PlaceholderText="메모 제목을 입력하세요"
                 Text="{x:Bind ViewModel.Title, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

        <TextBox Header="내용"
                 AcceptsReturn="True"
                 Height="180"
                 TextWrapping="Wrap"
                 Text="{x:Bind ViewModel.Content, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

        <StackPanel Orientation="Horizontal" Spacing="8">
            <Button Content="저장"
                    Style="{StaticResource AccentButtonStyle}"
                    Command="{x:Bind ViewModel.SaveCommand}" />
            <Button Content="초기화"
                    Command="{x:Bind ViewModel.ClearCommand}" />
            <ProgressRing IsActive="{x:Bind ViewModel.IsSaving, Mode=OneWay}"
                          Width="20" Height="20" />
        </StackPanel>

        <TextBlock Text="{x:Bind ViewModel.StatusMessage, Mode=OneWay}"
                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
    </StackPanel>
</Page>
```

제목이나 내용이 비어 있으면 `CanSave()`가 `false`를 반환하므로 **저장 버튼이 자동으로 비활성화**됩니다. 두 칸 모두 입력하는 즉시 `[NotifyCanExecuteChangedFor(nameof(SaveCommand))]` 덕분에 저장 버튼이 활성화됩니다.

---

## 11.6 `WeakReferenceMessenger`로 ViewModel 간 느슨한 통신하기

서로 직접 참조하지 않는 두 ViewModel(예: 왼쪽 목록 `NotesListViewModel`과 오른쪽 편집기 `NoteEditorViewModel`, 또는 상단 상태 바 `ShellViewModel`) 사이에 알림을 주고받아야 할 때가 있습니다. 직접 참조를 걸면 결합도가 높아지고 메모리 누수 위험이 커집니다.

`CommunityToolkit.Mvvm.Messaging.WeakReferenceMessenger`는 **약한 참조(WeakReference)** 기반의 발행/구독(Pub/Sub) 버스입니다. 구독자가 GC(가비지 컬렉션)에서 해제되는 것을 방해하지 않으므로 메모리 누수를 예방할 수 있습니다.

### 1. 메시지 타입 정의

```csharp
// Messages/NoteSavedMessage.cs
using CommunityToolkit.Mvvm.Messaging.Messages;

namespace WinUI3MvvmDemo.Messages;

public sealed class NoteSavedMessage : ValueChangedMessage<string>
{
    public NoteSavedMessage(string noteTitle) : base(noteTitle)
    {
    }
}
```

### 2. 메시지 발행 (Sender)

```csharp
using CommunityToolkit.Mvvm.Messaging;
using WinUI3MvvmDemo.Messages;

// SaveAsync() 성공 직후
WeakReferenceMessenger.Default.Send(new NoteSavedMessage(Title));
```

### 3. 메시지 구독 (Receiver)

```csharp
// ViewModels/ShellViewModel.cs
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Messaging;
using WinUI3MvvmDemo.Messages;

namespace WinUI3MvvmDemo.ViewModels;

public sealed partial class ShellViewModel : ObservableRecipient, IRecipient<NoteSavedMessage>
{
    [ObservableProperty]
    private string _lastNotification = "대기 중";

    public ShellViewModel()
    {
        IsActive = true; // 자동으로 Messenger.RegisterAll(this) 수행
    }

    public void Receive(NoteSavedMessage message)
    {
        LastNotification = $"최근 저장: {message.Value}";
    }
}
```

> **참고**: `ObservableRecipient`는 `ObservableObject`를 상속하며 `IsActive` 속성 하나로 메시지 등록/해제를 관리합니다. 페이지가 닫힐 때 `IsActive = false`로 설정하면 구독을 명시적으로 해제할 수 있습니다.

---

## 11.7 View와 ViewModel 분리의 실전 기준

MVVM을 지키겠다고 모든 UI 코드를 억지로 ViewModel에 밀어 넣을 필요는 없습니다. 다음 기준을 기억하면 실무에서 균형 잡힌 구조를 유지할 수 있습니다.

- **View(코드 비하인드)에 두어도 좋은 것**: 애니메이션 시작(`ConnectedAnimation`), 포커스 이동(`TitleBox.Focus(...)`), `VisualState` 전환, 키보드 단축키 처리, `InitializeWithWindow` 호출.
- **ViewModel에 두어야 하는 것**: 화면 상태 데이터(`Title`, `IsBusy`, `Items`), 유효성 검사, 버튼 활성화 조건(`CanSave`), 서비스 호출, 비즈니스 규칙.
- **다음 장(12장)에서 해결할 것**: ViewModel 안에서 `new NoteEditorViewModel()`을 직접 만들지 않고 **의존성 주입(DI)**으로 연결하는 방법, 그리고 페이지 전환(`INavigationService`)과 대화상자(`IDialogService`)를 ViewModel에서 안전하게 호출하는 방법.

---

## 요약

- MVVM은 UI(`View`), 화면 상태·명령(`ViewModel`), 도메인 데이터(`Model`)를 분리해 유지보수성과 테스트 가능성을 높입니다.
- `CommunityToolkit.Mvvm`은 Roslyn 소스 생성기를 사용해 `INotifyPropertyChanged`와 `ICommand` 보일러플레이트를 컴파일 시점에 자동 생성합니다.
- `ObservableObject`를 상속한 `partial` 클래스에서 `[ObservableProperty]`를 사용하면 프로퍼티, 변경 알림, `On<Name>Changed` 훅을 간결하게 작성할 수 있습니다.
- `[NotifyPropertyChangedFor]`와 `[NotifyCanExecuteChangedFor]`로 파생 속성과 버튼 활성화 상태를 선언적으로 동기화합니다.
- `[RelayCommand]`는 동기/비동기 메서드를 `IRelayCommand` / `IAsyncRelayCommand`로 변환하며 `CanExecute`를 깔끔하게 연동합니다.
- `WeakReferenceMessenger`를 사용하면 ViewModel 간 직접 의존 없이 메모리 누수에 안전한 Pub/Sub 통신을 구현할 수 있습니다.

---

## 연습문제

1. `ObservableObject`를 상속한 ViewModel 클래스가 반드시 `partial` 키워드를 가져야 하는 이유를 설명해 보세요.
2. `FirstName`과 `LastName`에 `[ObservableProperty]`를 선언하고, 둘 중 하나가 바뀔 때마다 `FullName`이 자동으로 UI에 갱신되도록 `[NotifyPropertyChangedFor]`를 적용해 보세요.
3. `[RelayCommand]`로 `async Task LoadDataAsync(CancellationToken ct)`를 작성하고, 취소 버튼을 눌렀을 때 작업이 중단되도록 `LoadDataCommand.Cancel()`을 연결해 보세요.
4. `NoteDeletedMessage`를 `ValueChangedMessage<string>`으로 정의하고, 편집기 ViewModel에서 삭제 메시지를 발행하면 목록 ViewModel이 상태를 갱신하도록 `WeakReferenceMessenger`로 연결해 보세요.
5. `NoteEditorViewModel`을 UI 프로젝트 없이 순수 C# 테스트 프로젝트(xUnit)에서 인스턴스화해 `CanSave()`가 제목/내용 유무에 따라 올바르게 변하는지 검증하는 단위 테스트를 작성해 보세요.

---

📖 [◀ 이전: 10장. 컬렉션 컨트롤과 UI 가상화](ch10-컬렉션컨트롤과UI가상화.md) | [목차](00-목차.md) | [다음: 12장. 의존성 주입과 내비게이션 서비스 ▶](ch12-의존성주입과내비게이션서비스.md)
