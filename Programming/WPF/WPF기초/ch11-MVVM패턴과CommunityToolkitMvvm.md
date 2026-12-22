# 11장. MVVM 패턴과 CommunityToolkit.Mvvm

📖 [◀ 이전: 10장. 컬렉션 뷰와 DataGrid](ch10-컬렉션뷰와DataGrid.md) | [목차](00-목차.md) | [다음: 12장. 의존성 주입과 내비게이션 ▶](ch12-의존성주입과내비게이션.md)

---

WPF의 강력한 데이터 바인딩, `DataTemplate`, 커맨드 시스템은 하나의 아키텍처 패턴을 위해 설계되었다고 해도 과언이 아닙니다. 바로 **MVVM(Model–View–ViewModel)** 패턴입니다. WinForms 시절에는 버튼 클릭 핸들러(`btnSave_Click`) 안에 화면 제어, 입력 검증, 파일 저장, 오류 팝업 코드가 한데 뒤섞이기 쉬웠습니다. 이런 코드는 UI를 살짝만 고쳐도 비즈니스 로직이 깨지고, 자동화된 단위 테스트를 작성하기가 거의 불가능합니다.

이 장에서는 MVVM의 세 계층 역할을 명확히 구분하고, `ICommand`의 원리를 이해한 뒤, 현재 .NET 8/9 WPF 실무 표준으로 자리 잡은 **`CommunityToolkit.Mvvm`** 패키지를 활용해 깔끔하고 테스트 가능한 애플리케이션을 작성하는 방법을 배웁니다.

---

## 11.1 MVVM 아키텍처의 세 계층

![WPF MVVM 아키텍처와 데이터 바인딩 흐름](images/ch11-mvvm-flow.svg)

MVVM은 관심사의 분리(Separation of Concerns)를 통해 UI와 로직을 철저히 디커플링합니다.

| 계층 | 파일 형태 | 책임 | 참조 금지 대상 |
| :--- | :--- | :--- | :--- |
| **Model** | 순수 C# 클래스/인터페이스 | 도메인 엔티티, 비즈니스 규칙, DB/API/JSON 저장소 | View, ViewModel |
| **View** | XAML (`.xaml` + 최소 `.xaml.cs`) | 레이아웃, 스타일, 애니메이션, 바인딩 선언 | 비즈니스 로직, DB 직접 접근 |
| **ViewModel** | 순수 C# 클래스 | View가 표시할 상태, 사용자 명령(`ICommand`), Model 호출 조율 | `Window`, `TextBox` 같은 UI 컨트롤 타입 |

핵심 규칙은 단 한 문장으로 요약됩니다.

> **View는 ViewModel을 알고 있지만, ViewModel과 Model은 View 타입을 직접 참조하지 않습니다.**

이 규칙을 지키면 얻는 이점은 매우 큽니다.

- **테스트 용이성**: UI를 띄우지 않고도 xUnit/NUnit에서 ViewModel 메서드를 호출해 상태를 검증할 수 있습니다.
- **유지보수성**: 디자인(XAML)을 전면 개편해도 ViewModel과 Model 코드는 거의 건드리지 않습니다.
- **재사용성**: 같은 ViewModel이나 Model을 추후 MAUI, Avalonia, Blazor 등으로 이식하기가 수월합니다.

> **오해 바로잡기**: "MVVM에서는 코드 비하인드(`.xaml.cs`)가 완전히 0줄이어야 한다"는 것은 지나친 교조주의입니다. 포커스 이동, 스크롤 위치 제어, 창 닫기/최소화 애니메이션처럼 **순수한 View 관심사**는 코드 비하인드에 작성하는 것이 오히려 깔끔합니다.

---

## 11.2 ICommand 직접 이해하기

MVVM에서는 버튼의 `Click` 이벤트 대신 `Command` 프로퍼티에 ViewModel의 **`ICommand`** 객체를 바인딩합니다.

`System.Windows.Input.ICommand` 인터페이스는 세 멤버로 구성됩니다.

```csharp
public interface ICommand
{
    event EventHandler? CanExecuteChanged;
    bool CanExecute(object? parameter);
    void Execute(object? parameter);
}
```

- **`CanExecute`**: 현재 명령을 실행할 수 있는지 반환합니다. `false`를 반환하면 연결된 `Button`이 자동으로 비활성화(`IsEnabled = false`)됩니다.
- **`Execute`**: 사용자가 버튼을 클릭하거나 단축키를 눌렀을 때 실행할 실제 동작입니다.
- **`CanExecuteChanged`**: 실행 가능 상태가 바뀌었음을 UI에 알리는 이벤트입니다.

직접 `RelayCommand` 클래스를 만들어 보면 원리가 한눈에 보입니다.

```csharp
using System.Windows.Input;

namespace MvvmDemo;

public class SimpleRelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool>? _canExecute;

    public SimpleRelayCommand(Action execute, Func<bool>? canExecute = null)
    {
        _execute = execute ?? throw new ArgumentNullException(nameof(execute));
        _canExecute = canExecute;
    }

    public event EventHandler? CanExecuteChanged
    {
        add => CommandManager.RequerySuggested += value;
        remove => CommandManager.RequerySuggested -= value;
    }

    public bool CanExecute(object? parameter) => _canExecute?.Invoke() ?? true;

    public void Execute(object? parameter) => _execute();
}
```

직접 구현하면 원리는 명확하지만, 매번 `INotifyPropertyChanged`와 `RelayCommand`를 반복 작성해야 하는 번거로움이 있습니다. 실무에서는 Microsoft가 공식 관리하는 **`CommunityToolkit.Mvvm`**을 사용합니다.

---

## 11.3 CommunityToolkit.Mvvm 설치와 핵심 기능

NuGet 패키지 관리자 또는 .NET CLI로 패키지를 설치합니다.

```powershell
dotnet add package CommunityToolkit.Mvvm
```

`CommunityToolkit.Mvvm`의 가장 큰 강점은 **C# 소스 생성기(Source Generator)**입니다. 어트리뷰트만 붙이면 컴파일 시점에 `INotifyPropertyChanged`, `RelayCommand`, `AsyncRelayCommand` 코드를 자동으로 생성해 주므로 리플렉션 비용이 없고, 런타임 성능이 뛰어납니다.

### 주요 구성 요소

| 구성 요소 | 역할 |
| :--- | :--- |
| **`ObservableObject`** | `INotifyPropertyChanged`와 `INotifyPropertyChanging` 기본 구현 기반 클래스 |
| **`[ObservableProperty]`** | 필드에 붙이면 공개 프로퍼티와 변경 알림 코드를 자동 생성 |
| **`[NotifyPropertyChangedFor]`** | 계산된 프로퍼티도 함께 갱신 알림 |
| **`[NotifyCanExecuteChangedFor]`** | 값 변경 시 지정한 커맨드의 `CanExecute` 재평가 |
| **`[RelayCommand]`** | 메서드에 붙이면 `ICommand`/`IAsyncRelayCommand` 프로퍼티 자동 생성 |
| **`WeakReferenceMessenger`** | ViewModel 간 느슨한 결합(Pub/Sub) 메시징 |

---

## 11.4 [ObservableProperty]와 [RelayCommand] 실전 예제

메모를 추가·삭제하고 검색할 수 있는 `NotesViewModel`을 `CommunityToolkit.Mvvm`으로 작성해 보겠습니다. 소스 생성기가 코드를 추가할 수 있도록 **클래스에 반드시 `partial` 키워드를 붙여야 합니다.**

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

namespace MvvmDemo.ViewModels;

public partial class NoteItem : ObservableObject
{
    [ObservableProperty]
    private string _title = string.Empty;

    [ObservableProperty]
    private string _content = string.Empty;

    [ObservableProperty]
    private DateTime _updatedAt = DateTime.Now;
}

public partial class NotesViewModel : ObservableObject
{
    public ObservableCollection<NoteItem> Notes { get; } = new();

    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(AddNoteCommand))]
    [NotifyPropertyChangedFor(nameof(CanAddPreviewText))]
    private string _newTitle = string.Empty;

    [ObservableProperty]
    private string _newContent = string.Empty;

    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(DeleteNoteCommand))]
    private NoteItem? _selectedNote;

    public string CanAddPreviewText =>
        string.IsNullOrWhiteSpace(NewTitle) ? "제목을 입력하면 추가할 수 있습니다." : $"새 메모: {NewTitle}";

    // 값이 바뀔 때 실행되는 partial 훅 메서드 (선택 사항)
    partial void OnNewTitleChanged(string value)
    {
        // 예: 로그 기록이나 실시간 검색 트리거
    }

    private bool CanAddNote() => !string.IsNullOrWhiteSpace(NewTitle);

    [RelayCommand(CanExecute = nameof(CanAddNote))]
    private void AddNote()
    {
        var note = new NoteItem
        {
            Title = NewTitle.Trim(),
            Content = NewContent.Trim(),
            UpdatedAt = DateTime.Now
        };

        Notes.Insert(0, note);
        SelectedNote = note;
        NewTitle = string.Empty;
        NewContent = string.Empty;
    }

    private bool CanDeleteNote() => SelectedNote is not null;

    [RelayCommand(CanExecute = nameof(CanDeleteNote))]
    private void DeleteNote()
    {
        if (SelectedNote is null) return;
        Notes.Remove(SelectedNote);
        SelectedNote = null;
    }

    [RelayCommand]
    private async Task LoadSampleDataAsync(CancellationToken cancellationToken)
    {
        // 비동기 작업 시뮬레이션
        await Task.Delay(500, cancellationToken);
        Notes.Add(new NoteItem { Title = "MVVM 기초", Content = "ViewModel은 View를 모릅니다." });
        Notes.Add(new NoteItem { Title = "Toolkit 활용", Content = "소스 생성기로 코드량을 절반 이하로 줄입니다." });
    }
}
```

소스 생성기의 명명 규칙을 기억하면 매우 직관적입니다.

- 필드 `_newTitle` → 공개 프로퍼티 **`NewTitle`** 생성
- 메서드 `AddNote()` → 커맨드 프로퍼티 **`AddNoteCommand`** 생성
- 비동기 메서드 `LoadSampleDataAsync(CancellationToken)` → **`LoadSampleDataCommand`** (`IAsyncRelayCommand`) 생성 (실행 중 버튼 자동 비활성화 및 취소 지원!)

### View(XAML) 연결

```xml
<Window x:Class="MvvmDemo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vm="clr-namespace:MvvmDemo.ViewModels"
        Title="MVVM 메모장" Height="460" Width="680">
    <Window.DataContext>
        <vm:NotesViewModel />
    </Window.DataContext>

    <Grid Margin="16">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="260" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>

        <!-- 왼쪽: 목록 -->
        <DockPanel Grid.Column="0" Margin="0,0,12,0">
            <Button DockPanel.Dock="Bottom"
                    Content="삭제"
                    Command="{Binding DeleteNoteCommand}"
                    Margin="0,8,0,0"
                    Padding="0,6" />
            <Button DockPanel.Dock="Bottom"
                    Content="샘플 불러오기"
                    Command="{Binding LoadSampleDataCommand}"
                    Margin="0,8,0,0"
                    Padding="0,6" />
            <ListBox ItemsSource="{Binding Notes}"
                     SelectedItem="{Binding SelectedNote}"
                     DisplayMemberPath="Title" />
        </DockPanel>

        <!-- 오른쪽: 새 메모 입력 -->
        <StackPanel Grid.Column="1">
            <TextBlock Text="새 메모 제목" FontWeight="SemiBold" />
            <TextBox Text="{Binding NewTitle, UpdateSourceTrigger=PropertyChanged}"
                     Margin="0,4,0,4" Padding="6,4" />
            <TextBlock Text="{Binding CanAddPreviewText}"
                       Foreground="#64748B" FontSize="11" Margin="0,0,0,10" />

            <TextBlock Text="내용" FontWeight="SemiBold" />
            <TextBox Text="{Binding NewContent, UpdateSourceTrigger=PropertyChanged}"
                     AcceptsReturn="True"
                     TextWrapping="Wrap"
                     Height="180"
                     Margin="0,4,0,12" Padding="6,4" />

            <Button Content="메모 추가"
                    Command="{Binding AddNoteCommand}"
                    HorizontalAlignment="Right"
                    Padding="18,6" />
        </StackPanel>
    </Grid>
</Window>
```

코드 비하인드(`MainWindow.xaml.cs`)에는 `InitializeComponent();` 한 줄 외에 아무 로직도 필요하지 않습니다.

> **참고**: `CommunityToolkit.Mvvm` 8.4 이상에서는 .NET 8/9 C# 13의 **partial property** 기능(`[ObservableProperty] public partial string NewTitle { get; set; }`)도 지원하지만, 기존 필드 기반 문법(`[ObservableProperty] private string _newTitle = string.Empty;`)도 여전히 널리 사용됩니다.

---

## 11.5 WeakReferenceMessenger로 ViewModel 간 통신하기

화면이 커지면 여러 ViewModel이 서로 데이터를 주고받아야 합니다. 예를 들어 `SettingsViewModel`에서 테마를 바꾸었을 때 `MainViewModel`이 알아차리거나, `EditorViewModel`에서 저장을 완료했을 때 `ListViewModel`이 목록을 새로 고쳐야 합니다.

이때 한 ViewModel이 다른 ViewModel을 직접 참조하면 강한 결합이 생기고 메모리 누수 위험이 커집니다. **`WeakReferenceMessenger`**는 약한 참조(Weak Reference) 기반의 발행-구독(Pub/Sub) 허브를 제공하여, 수신자가 가비지 컬렉션(GC) 대상이 되어도 누수가 발생하지 않게 합니다.

```csharp
using CommunityToolkit.Mvvm.Messaging;
using CommunityToolkit.Mvvm.Messaging.Messages;

namespace MvvmDemo.Messages;

// 1) 메시지 정의
public sealed class NoteAddedMessage(string title) : ValueChangedMessage<string>(title);

// 2) 송신 측 (EditorViewModel)
// WeakReferenceMessenger.Default.Send(new NoteAddedMessage(note.Title));

// 3) 수신 측 (StatusBarViewModel)
public partial class StatusBarViewModel : ObservableObject, IRecipient<NoteAddedMessage>
{
    [ObservableProperty]
    private string _statusMessage = "준비됨";

    public StatusBarViewModel()
    {
        WeakReferenceMessenger.Default.Register<NoteAddedMessage>(this);
    }

    public void Receive(NoteAddedMessage message)
    {
        StatusMessage = $"'{message.Value}' 메모가 추가되었습니다.";
    }
}
```

> **팁**: `ObservableRecipient` 클래스를 상속하고 `IsActive = true`로 설정하면 `IRecipient<T>` 등록과 해제를 자동으로 관리할 수 있습니다.

---

## 11.6 이벤트에서 커맨드로 연결하기 (Behaviors)

`Button`에는 `Command` 속성이 있지만, `ListBox.MouseDoubleClick`이나 `Window.Loaded` 같은 일반 라우티드 이벤트는 `Command` 속성이 없습니다. 이 경우 `Microsoft.Xaml.Behaviors.Wpf` 패키지를 설치하면 XAML에서 이벤트를 커맨드로 깔끔하게 바인딩할 수 있습니다.

```powershell
dotnet add package Microsoft.Xaml.Behaviors.Wpf
```

```xml
<Window xmlns:i="http://schemas.microsoft.com/xaml/behaviors" ...>
    <i:Interaction.Triggers>
        <i:EventTrigger EventName="Loaded">
            <i:InvokeCommandAction Command="{Binding LoadSampleDataCommand}" />
        </i:EventTrigger>
    </i:Interaction.Triggers>
</Window>
```

---

## 요약

- MVVM은 **Model**(데이터/비즈니스 규칙), **View**(XAML UI), **ViewModel**(상태/커맨드 조율)로 역할을 분리해 유지보수성과 단위 테스트 가능성을 극대화합니다.
- View는 ViewModel을 알고 있지만, ViewModel과 Model은 View 타입을 직접 참조하지 않습니다.
- `ICommand`는 실행(`Execute`), 실행 가능 여부(`CanExecute`), 변경 알림(`CanExecuteChanged`) 세 멤버로 버튼 클릭을 선언적으로 연결합니다.
- `CommunityToolkit.Mvvm`은 소스 생성기를 통해 `[ObservableProperty]`와 `[RelayCommand]`로 보일러플레이트를 대폭 줄이며, 비동기 메서드는 자동으로 `IAsyncRelayCommand`로 변환합니다.
- ViewModel 간 느슨한 통신에는 `WeakReferenceMessenger`를, 일반 UI 이벤트를 커맨드에 연결할 때는 `Microsoft.Xaml.Behaviors.Wpf`를 활용합니다.

## 연습문제

1. **카운터 ViewModel 만들기**: `ObservableObject`, `[ObservableProperty]`, `[RelayCommand]`를 사용해 증가, 감소(0 미만 불가 `CanExecute`), 초기화 버튼이 있는 카운터 앱을 만들어 보세요.
2. **비동기 작업 취소**: `LoadSampleDataAsync(CancellationToken token)`에서 `Task.Delay(3000, token)`을 사용하고, `IAsyncRelayCommand.CancelCommand`를 "취소" 버튼에 바인딩해 작업 도중 취소되는지 확인해 보세요.
3. **프로퍼티 변경 훅 활용**: `partial void OnSearchKeywordChanged(string value)`를 사용해 검색어가 바뀔 때마다 필터된 결과 개수가 갱신되도록 구현해 보세요.
4. **메신저 알림 연동**: `NotesViewModel`에서 메모를 삭제할 때 `NoteDeletedMessage`를 발행하고, 별도의 `StatusBarViewModel`이 이를 수신해 하단 상태 표시줄 문구를 바꾸도록 구성해 보세요.
5. **순수 코드 비하인드 vs MVVM 비교**: 11.4절의 메모 추가/삭제 기능을 코드 비하인드(`Click` 이벤트)로 작성한 경우와 MVVM으로 작성한 경우의 차이점을 단위 테스트 관점에서 정리해 보세요.

---

📖 [◀ 이전: 10장. 컬렉션 뷰와 DataGrid](ch10-컬렉션뷰와DataGrid.md) | [목차](00-목차.md) | [다음: 12장. 의존성 주입과 내비게이션 ▶](ch12-의존성주입과내비게이션.md)
