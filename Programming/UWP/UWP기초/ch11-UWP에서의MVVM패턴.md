# 11장. UWP에서의 MVVM 패턴

📖 [◀ 이전: 10장. 컬렉션 컨트롤과 UI 가상화](ch10-컬렉션컨트롤과UI가상화.md) | [목차](00-목차.md) | [다음: 12장. 비동기 I/O와 CoreDispatcher ▶](ch12-비동기IO와CoreDispatcher.md)

---

앱의 화면이 두세 개일 때는 코드 비하인드(`MainPage.xaml.cs`)에 버튼 클릭 핸들러와 데이터 로딩 로직을 함께 작성해도 큰 불편이 없습니다. 하지만 기능이 늘어나고 여러 개발자가 협업하거나 단위 테스트를 작성하려 하면 UI 코드와 비즈니스 로직이 뒤엉켜 유지보수가 급격히 어려워집니다.

**MVVM(Model-View-ViewModel)** 패턴은 이 문제를 해결하는 XAML 애플리케이션의 표준 아키텍처입니다. 특히 현대적인 UWP와 WinUI 3 생태계에서는 Microsoft가 공식 지원하는 **`CommunityToolkit.Mvvm`** 라이브러리 덕분에 보일러플레이트 코드를 극적으로 줄이면서도 깔끔한 소스 생성기(Source Generator) 기반 MVVM 구조를 구축할 수 있습니다.

이 장에서는 MVVM의 세 계층 책임, `CommunityToolkit.Mvvm` 설치 및 핵심 특성(`ObservableObject`, `[ObservableProperty]`, `[RelayCommand]`), ViewModel 간 느슨한 통신을 위한 `WeakReferenceMessenger`, 그리고 `Microsoft.Extensions.DependencyInjection`을 활용한 의존성 주입 기초까지 다룹니다.

---

## 11.1 MVVM 세 계층의 역할

| 계층 | 담당 역할 | UWP에서의 실제 파일 예 | 알아야 할 대상 |
| --- | --- | --- | --- |
| **Model** | 도메인 데이터 구조, 유효성 규칙, 저장소/API 엔티티 | `Models/TaskItem.cs`, `Services/TaskRepository.cs` | UI 프레임워크를 전혀 모름 |
| **View** | 화면 레이아웃, 스타일, 애니메이션, 사용자 입력 전달 | `Views/TaskListPage.xaml`, `.xaml.cs` | ViewModel만 참조 (`x:Bind`) |
| **ViewModel** | 화면 상태, 컬렉션, 사용자 명령(`Command`), Model 호출 | `ViewModels/TaskListViewModel.cs` | Model·Service만 알고, **View(컨트롤)를 직접 참조하지 않음** |

> **핵심 원칙**: ViewModel 안에서 `TextBox`, `MessageDialog`, `Frame` 같은 UI 타입을 직접 참조하지 않아야 합니다. 그래야 화면 없이도 ViewModel을 단위 테스트할 수 있고, 훗날 UWP에서 WinUI 3로 이전할 때도 ViewModel 코드를 거의 그대로 재사용할 수 있습니다.

---

## 11.2 `CommunityToolkit.Mvvm` 시작하기

과거 UWP에서는 `MvvmLight`나 `Prism`, 또는 직접 구현한 `ViewModelBase`를 사용했지만, 현재는 .NET Community Toolkit의 **`CommunityToolkit.Mvvm`**이 사실상 표준입니다.

### NuGet 패키지 설치

Visual Studio의 **NuGet 패키지 관리자**에서 다음 두 패키지를 설치합니다(의존성 주입까지 함께 실습할 예정입니다).

- `CommunityToolkit.Mvvm`
- `Microsoft.Extensions.DependencyInjection`

> **참고**: `CommunityToolkit.Mvvm`의 소스 생성기(`[ObservableProperty]`, `[RelayCommand]`)는 C# 8.0/9.0 이상에서 최적으로 동작합니다. UWP 프로젝트(`.csproj`)가 구버전 C#으로 설정되어 있다면 `<LangVersion>latest</LangVersion>`을 추가하고, ViewModel 클래스에 **`partial`** 키워드를 붙여야 합니다.

---

## 11.3 `ObservableObject`와 `[ObservableProperty]`

기존 방식대로라면 속성 하나를 만들 때마다 backing field, getter, setter, `SetProperty` 호출까지 약 10줄씩 반복 작성해야 했습니다. `CommunityToolkit.Mvvm`에서는 필드 위에 `[ObservableProperty]` 특성만 붙이면 컴파일 타임에 C# 소스 생성기가 변경 알림 속성과 `On<Property>Changed` 훅 메서드를 자동으로 생성해 줍니다.

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Mvvm.ComponentModel;

namespace MvvmDemo.ViewModels
{
    public partial class TaskListViewModel : ObservableObject
    {
        [ObservableProperty]
        [NotifyPropertyChangedFor(nameof(SummaryText))]
        [NotifyCanExecuteChangedFor(nameof(AddTaskCommand))]
        private string _newTaskTitle = string.Empty;

        [ObservableProperty]
        [NotifyPropertyChangedFor(nameof(SummaryText))]
        private int _completedCount;

        [ObservableProperty]
        private bool _isBusy;

        public ObservableCollection<string> Tasks { get; } = new ObservableCollection<string>();

        public string SummaryText => $"완료: {CompletedCount} / 전체: {Tasks.Count}";

        // 소스 생성기가 제공하는 부분 메서드: 값이 바뀔 때 추가 로직 실행
        partial void OnNewTaskTitleChanged(string value)
        {
            // 예: 실시간 검색 필터링 트리거 또는 입력 검증 로깅
        }
    }
}
```

위 코드에서 주목할 특성 세 가지가 있습니다.

1. **`[ObservableProperty]`**: `_newTaskTitle` 필드로부터 `public string NewTaskTitle { get; set; }` 속성을 자동 생성합니다.
2. **`[NotifyPropertyChangedFor(...)]`**: 해당 필드가 바뀔 때 계산 속성(`SummaryText`)의 `PropertyChanged` 알림도 함께 발생시킵니다.
3. **`[NotifyCanExecuteChangedFor(...)]`**: 해당 필드가 바뀔 때 버튼 활성화 상태(`CanExecute`)를 다시 계산하도록 커맨드에 알립니다.

---

## 11.4 `[RelayCommand]`로 커맨드 분리하기

View에서 버튼의 `Click` 이벤트 대신 `Command` 속성에 바인딩하면, 실행 로직과 **활성화/비활성화 조건(`CanExecute`)**을 ViewModel 한곳에 모을 수 있습니다.

동기 메서드와 비동기 메서드(`Task` 반환) 모두 `[RelayCommand]` 하나로 깔끔하게 변환됩니다.

```csharp
using System.Threading.Tasks;
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

namespace MvvmDemo.ViewModels
{
    public partial class TaskListViewModel : ObservableObject
    {
        // ... 위 속성들 생략 ...

        private bool CanAddTask() => !string.IsNullOrWhiteSpace(NewTaskTitle) && !IsBusy;

        // 자동 생성되는 커맨드 이름: AddTaskCommand
        [RelayCommand(CanExecute = nameof(CanAddTask))]
        private void AddTask()
        {
            Tasks.Insert(0, NewTaskTitle.Trim());
            NewTaskTitle = string.Empty;
            OnPropertyChanged(nameof(SummaryText));
        }

        // 자동 생성되는 커맨드 이름: LoadSampleDataCommand (Async 접미사는 제거됨)
        [RelayCommand]
        private async Task LoadSampleDataAsync()
        {
            if (IsBusy) return;

            IsBusy = true;
            try
            {
                await Task.Delay(500);
                Tasks.Add("UWP MVVM 아키텍처 정리");
                Tasks.Add("x:Bind 함수 바인딩 실습");
                OnPropertyChanged(nameof(SummaryText));
            }
            finally
            {
                IsBusy = false;
            }
        }

        // 파라미터를 받는 커맨드: RemoveTaskCommand
        [RelayCommand]
        private void RemoveTask(string taskTitle)
        {
            if (taskTitle != null && Tasks.Remove(taskTitle))
            {
                OnPropertyChanged(nameof(SummaryText));
            }
        }
    }
}
```

### View(`TaskListPage.xaml`)와의 연결

`TaskListPage.xaml`은 ViewModel의 공개 속성과 자동 생성된 커맨드에만 바인딩합니다.

```xml
<Page
    x:Class="MvvmDemo.Views.TaskListPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Grid Padding="24" RowSpacing="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>

        <TextBlock Text="할 일 목록" Style="{ThemeResource TitleTextBlockStyle}" />

        <Grid Grid.Row="1" ColumnSpacing="8">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition Width="Auto" />
            </Grid.ColumnDefinitions>

            <TextBox PlaceholderText="새 할 일을 입력하세요"
                     Text="{x:Bind ViewModel.NewTaskTitle, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
            <Button Grid.Column="1"
                    Content="추가"
                    Command="{x:Bind ViewModel.AddTaskCommand}"
                    Style="{ThemeResource AccentButtonStyle}" />
            <Button Grid.Column="2"
                    Content="샘플 불러오기"
                    Command="{x:Bind ViewModel.LoadSampleDataCommand}" />
        </Grid>

        <ListView Grid.Row="2" ItemsSource="{x:Bind ViewModel.Tasks, Mode=OneWay}">
            <ListView.ItemTemplate>
                <DataTemplate x:DataType="x:String">
                    <Grid Padding="8,6">
                        <TextBlock Text="{x:Bind}" VerticalAlignment="Center" />
                    </Grid>
                </DataTemplate>
            </ListView.ItemTemplate>
        </ListView>

        <StackPanel Grid.Row="3" Orientation="Horizontal" Spacing="12">
            <ProgressRing IsActive="{x:Bind ViewModel.IsBusy, Mode=OneWay}" Width="20" Height="20" />
            <TextBlock Text="{x:Bind ViewModel.SummaryText, Mode=OneWay}" VerticalAlignment="Center" />
        </StackPanel>
    </Grid>
</Page>
```

---

## 11.5 `WeakReferenceMessenger`로 ViewModel 간 통신하기

사이드바(목록 ViewModel)에서 항목을 선택했을 때 상태 표시줄(Shell ViewModel)이나 상세 패널(Detail ViewModel)을 갱신해야 하는 상황이 자주 생깁니다. 이때 두 ViewModel이 서로를 직접 참조하면 결합도가 높아지고 메모리 누수 위험이 커집니다.

`WeakReferenceMessenger`는 **약한 참조(Weak Reference)** 기반의 발행-구독(Pub/Sub) 허브를 제공하므로, 구독자가 해제되지 않아 생기는 메모리 누수를 예방합니다.

### 메시지 정의

```csharp
using CommunityToolkit.Mvvm.Messaging.Messages;

namespace MvvmDemo.Messages
{
    public sealed class TaskAddedMessage : ValueChangedMessage<string>
    {
        public TaskAddedMessage(string taskTitle) : base(taskTitle)
        {
        }
    }
}
```

### 발행(Send)과 구독(Register)

```csharp
using CommunityToolkit.Mvvm.Messaging;
using MvvmDemo.Messages;

// 발행 측 (TaskListViewModel 내부)
WeakReferenceMessenger.Default.Send(new TaskAddedMessage(title));

// 구독 측 (ShellViewModel 생성자 또는 활성화 시점)
public sealed partial class ShellViewModel : ObservableObject, IRecipient<TaskAddedMessage>
{
    [ObservableProperty]
    private string _statusMessage = "준비 완료";

    public ShellViewModel()
    {
        WeakReferenceMessenger.Default.Register(this);
    }

    public void Receive(TaskAddedMessage message)
    {
        StatusMessage = $"최근 추가됨: {message.Value}";
    }
}
```

> **주의**: `WeakReferenceMessenger`를 사용하면 가비지 컬렉션 시 누수를 막아 주지만, 페이지가 비활성화될 때 중복 수신을 피하려면 `OnNavigatedFrom`에서 `UnregisterAll`을 호출하거나, `ObservableRecipient` 베이스 클래스의 `IsActive` 속성을 켜고 끄는 방식으로 구독 생명주기를 관리하는 것이 가장 깔끔합니다.

---

## 11.6 의존성 주입(DI) 기초

실무 앱에서는 ViewModel이 데이터 저장소(`ITaskRepository`), 다이얼로그 서비스(`IDialogService`), 로거 등을 생성자 매개변수로 주입받아야 합니다. 그래야 테스트 코드에서 가짜(Mock) 서비스로 쉽게 교체할 수 있습니다.

### 서비스 인터페이스 정의

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;

namespace MvvmDemo.Services
{
    public interface ITaskRepository
    {
        Task<IReadOnlyList<string>> GetTasksAsync();
        Task SaveTaskAsync(string title);
    }

    public sealed class InMemoryTaskRepository : ITaskRepository
    {
        private readonly List<string> _items = new List<string>
        {
            "프로젝트 구조 설계",
            "DI 컨테이너 구성"
        };

        public Task<IReadOnlyList<string>> GetTasksAsync()
            => Task.FromResult<IReadOnlyList<string>>(_items.AsReadOnly());

        public Task SaveTaskAsync(string title)
        {
            _items.Insert(0, title);
            return Task.CompletedTask;
        }
    }
}
```

### `App.xaml.cs`에서 컨테이너 구성

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;
using Windows.UI.Xaml;
using MvvmDemo.Services;
using MvvmDemo.ViewModels;

namespace MvvmDemo
{
    sealed partial class App : Application
    {
        public new static App Current => (App)Application.Current;

        public IServiceProvider Services { get; }

        public App()
        {
            this.InitializeComponent();
            Services = ConfigureServices();
        }

        private static IServiceProvider ConfigureServices()
        {
            var services = new ServiceCollection();

            // 서비스: 앱 전체에서 단일 인스턴스 공유
            services.AddSingleton<ITaskRepository, InMemoryTaskRepository>();

            // ViewModel: 페이지가 열릴 때마다 새 인스턴스 생성
            services.AddTransient<TaskListViewModel>();
            services.AddSingleton<ShellViewModel>();

            return services.BuildServiceProvider();
        }
    }
}
```

### 페이지 코드 비하인드에서 ViewModel 주입

```csharp
using Microsoft.Extensions.DependencyInjection;
using Windows.UI.Xaml.Controls;
using MvvmDemo.ViewModels;

namespace MvvmDemo.Views
{
    public sealed partial class TaskListPage : Page
    {
        public TaskListViewModel ViewModel { get; }

        public TaskListPage()
        {
            this.InitializeComponent();
            ViewModel = App.Current.Services.GetRequiredService<TaskListViewModel>();
        }
    }
}
```

이 패턴을 사용하면 `TaskListPage.xaml.cs`는 10줄 남짓으로 극도로 단순해지며, 비즈니스 로직과 테스트 가능성은 모두 ViewModel과 Service 계층으로 깔끔하게 분리됩니다.

---

## 11.7 흔한 MVVM 실수와 방지법

1. **과도한 추상화**: 단순 포커스 이동(`TextBox.Focus()`)이나 짧은 UI 애니메이션까지 억지로 ViewModel로 밀어 넣으면 코드만 복잡해집니다. 순수한 **표시(View) 전용 동작**은 코드 비하인드에 두어도 괜찮습니다.
2. **생성자에서의 무거운 비동기 호출**: ViewModel 생성자에서 `Task.Wait()`나 `.Result`를 호출하면 UI 스레드가 교착 상태(Deadlock)에 빠집니다. 데이터 로딩은 `Page.Loaded`나 `[RelayCommand]`로 실행하세요.
3. **`Singleton`과 `Transient` 혼동**: 페이지마다 독립적인 상태를 가져야 하는 상세 화면 ViewModel을 `Singleton`으로 등록하면, 이전 화면의 잔여 데이터가 다음 화면에 남아 버그를 일으킵니다.

---

## 요약

- MVVM은 UI(View), 화면 상태·명령(ViewModel), 도메인·데이터(Model)를 분리하여 유지보수성과 테스트 가능성을 높입니다.
- `CommunityToolkit.Mvvm`의 `ObservableObject`, `[ObservableProperty]`, `[RelayCommand]`는 소스 생성기를 통해 보일러플레이트 코드를 획기적으로 줄여 줍니다.
- `[NotifyPropertyChangedFor]`와 `[NotifyCanExecuteChangedFor]`로 파생 속성과 커맨드 활성화 상태를 선언적으로 동기화할 수 있습니다.
- `WeakReferenceMessenger`는 ViewModel 간 결합도를 낮추고 약한 참조로 메모리 누수를 예방하는 Pub/Sub 메시징 도구입니다.
- `Microsoft.Extensions.DependencyInjection`으로 서비스와 ViewModel을 등록하면 코드 비하인드를 얇게 유지하면서 의존성을 체계적으로 관리할 수 있습니다.

---

## 연습문제

1. ViewModel이 `Windows.UI.Xaml.Controls.MessageDialog` 같은 UI 타입을 직접 참조하면 어떤 문제가 발생하는지 설명하고, 인터페이스 기반의 해결 방법을 제시하세요.
2. `[ObservableProperty]`를 적용한 `_firstName`, `_lastName` 필드로부터 `FullName` 계산 속성이 자동으로 UI에 갱신되도록 ViewModel 코드를 작성하세요.
3. `CanExecute`를 활용해 체크박스(`IsAgreed`)가 선택되었을 때만 `SubmitCommand` 버튼이 활성화되도록 XAML과 ViewModel을 구현하세요.
4. `WeakReferenceMessenger`를 사용하여 `SettingsViewModel`이 테마 변경 메시지를 보내면 `ShellViewModel`이 이를 수신해 상태 메시지를 갱신하는 예제를 작성하세요.
5. `ServiceCollection`에서 `AddSingleton`과 `AddTransient`의 차이를 설명하고, UWP 앱의 서비스와 ViewModel에 각각 어느 수명 주기를 적용해야 하는지 근거와 함께 정리하세요.

---

📖 [◀ 이전: 10장. 컬렉션 컨트롤과 UI 가상화](ch10-컬렉션컨트롤과UI가상화.md) | [목차](00-목차.md) | [다음: 12장. 비동기 I/O와 CoreDispatcher ▶](ch12-비동기IO와CoreDispatcher.md)
