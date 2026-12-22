# 16장. MVP 패턴과 테스트 가능한 설계

📖 [◀ 이전: 15장. 타이머, 트레이 아이콘과 다중 폼](ch15-타이머트레이아이콘과다중폼.md) | [목차](00-목차.md) | [다음: 17장. 디버깅, 예외 처리와 배포 ▶](ch17-디버깅예외처리와배포.md)

---

WinForms는 Visual Studio 디자이너로 빠르게 화면을 구성할 수 있다는 강력한 장점이 있습니다. 하지만 버튼의 `Click` 이벤트 핸들러 안에 입력 검증, 비즈니스 규칙, 파일 입출력, 예외 처리, 메시지 박스 호출을 모두 밀어 넣기 시작하면 `Form1.cs` 파일이 순식간에 수천 줄로 비대해집니다. 이렇게 화면 코드와 업무 로직이 강하게 결합된 상태를 흔히 **스마트 UI(Smart UI) 안티패턴** 또는 **코드 비하인드 비대화**라고 부릅니다.

이 장에서는 WinForms 환경에 가장 자연스럽게 어울리는 **MVP(Model-View-Presenter) 패턴**을 통해 화면과 로직을 깔끔하게 분리하고, UI 없이도 xUnit으로 핵심 비즈니스 로직을 자동 테스트할 수 있는 설계 방법을 익힙니다.

## 왜 WinForms에서는 MVVM보다 MVP가 잘 맞을까?

데스크톱 UI 아키텍처를 이야기할 때 MVVM(Model-View-ViewModel)과 MVP가 자주 비교됩니다. WPF나 WinUI 3에서는 강력한 XAML 데이터 바인딩, `ICommand`, `INotifyPropertyChanged`, 값 변환기(Value Converter)가 프레임워크 수준에서 내장되어 있어 MVVM이 표준처럼 자리 잡았습니다.

반면 WinForms는 전통적으로 이벤트 기반(Event-Driven) 모델이며 양방향 바인딩과 커맨드 지원이 상대적으로 제한적입니다. 물론 .NET 8/9의 WinForms에서 `Control.DataBindings`와 `Command` 지원이 일부 개선되었지만, 실무에서 디자이너 친화성과 단순성을 모두 챙기려면 **MVP 패턴**이 훨씬 예측 가능하고 유지보수하기 쉽습니다.

| 항목 | Smart UI (코드 비하인드 집중) | MVP (Passive View) | MVVM |
| :--- | :--- | :--- | :--- |
| 핵심 구조 | `Form`이 UI + 로직 + 데이터 모두 담당 | `Form`은 View 인터페이스만 구현, `Presenter`가 흐름 제어 | XAML 바인딩과 `ViewModel` 중심 |
| WinForms 적합성 | 소규모 프로토타입에만 적합 | 매우 높음 (이벤트 기반과 자연스럽게 호환) | 보통 (바인딩 보일러플레이트 증가) |
| 단위 테스트 용이성 | 매우 어려움 (UI 핸들 필요) | 매우 높음 (가짜 View로 Presenter 테스트) | 높음 |
| 학습 곡선 | 매우 낮음 | 낮음~중간 | 중간~높음 |

## MVP 패턴의 세 가지 구성 요소

MVP 패턴은 책임을 명확하게 세 가지 역할로 나눕니다.

- **Model**: 도메인 데이터(예: `Customer`, `MemoItem`), 비즈니스 규칙, 저장소 인터페이스(`ICustomerRepository`)와 실제 데이터 접근 구현을 담당합니다. UI 관련 네임스페이스(`System.Windows.Forms`)를 절대 참조하지 않습니다.
- **View**: 화면에 데이터를 표시하고 사용자 입력 이벤트를 외부로 전달합니다. WinForms에서는 `Form`이나 `UserControl`이 **View 인터페이스**(예: `ICustomerView`)를 구현합니다. 특히 수동 뷰(**Passive View**) 스타일에서는 View가 어떠한 업무 판단도 하지 않고 Presenter가 시키는 대로 화면만 갱신합니다.
- **Presenter**: View에서 발생한 이벤트를 구독하고, Model이나 서비스에서 데이터를 읽거나 저장한 뒤, 결과를 View 인터페이스 프로퍼티와 메서드를 통해 화면에 반영합니다. `Presenter` 역시 `System.Windows.Forms`를 참조하지 않아야 합니다.

> **참고**: `Presenter` 클래스 파일 상단에 `using System.Windows.Forms;`가 등장하는 순간, 테스트 가능성과 계층 분리가 무너지기 시작합니다. 메시지 박스 표시, 파일 선택 대화상자, 포커스 이동 같은 작업도 View 인터페이스의 메서드로 추상화하세요.

## 나쁜 설계: 비대해진 코드 비하인드

먼저 리팩터링 전의 전형적인 WinForms 코드를 살펴보겠습니다. 할 일 목록(To-Do)을 추가하는 간단한 폼이지만, 벌써 여러 책임이 한 곳에 섞여 있습니다.

```csharp
// 나쁜 예: UI, 검증, 저장, 알림이 모두 Form 안에 강하게 결합됨
public partial class TodoForm : Form
{
    private readonly List<string> _items = new();

    public TodoForm()
    {
        InitializeComponent();
    }

    private void btnAdd_Click(object sender, EventArgs e)
    {
        string title = txtTitle.Text.Trim();

        if (string.IsNullOrEmpty(title))
        {
            MessageBox.Show("할 일 제목을 입력하세요.", "입력 오류",
                MessageBoxButtons.OK, MessageBoxIcon.Warning);
            txtTitle.Focus();
            return;
        }

        if (_items.Contains(title, StringComparer.OrdinalIgnoreCase))
        {
            MessageBox.Show("이미 등록된 항목입니다.", "중복 오류",
                MessageBoxButtons.OK, MessageBoxIcon.Information);
            return;
        }

        _items.Add(title);
        File.WriteAllLines("todos.txt", _items);
        lstTodos.DataSource = null;
        lstTodos.DataSource = _items;
        txtTitle.Clear();
        lblStatus.Text = $"총 {_items.Count}건";
    }
}
```

이 코드의 문제는 분명합니다.

1. "빈 제목은 허용하지 않는다", "중복 제목은 막는다" 같은 업무 규칙을 검증하려면 실제 `TodoForm`을 띄워 `txtTitle.Text`를 채우고 버튼을 눌러야 합니다.
2. 저장 방식이 텍스트 파일에서 JSON이나 SQLite로 바뀌면 폼 코드를 직접 뜯어고쳐야 합니다.
3. 테스트 실행 중 `MessageBox.Show()`가 뜨면 자동화된 테스트 파이프라인(CI)이 영원히 멈춰 버립니다.

## MVP로 리팩터링하기

이제 위 코드를 **Model → Repository → View 인터페이스 → Presenter → Form(View 구현)** 순서로 분리해 보겠습니다.

### 1. Model과 Repository 인터페이스 정의

순수 C# 클래스와 인터페이스로 도메인과 저장 추상화를 정의합니다.

```csharp
namespace TodoApp.Core.Models;

public sealed record TodoItem(Guid Id, string Title, bool IsDone, DateTime CreatedAt);
```

```csharp
namespace TodoApp.Core.Repositories;

using TodoApp.Core.Models;

public interface ITodoRepository
{
    IReadOnlyList<TodoItem> GetAll();
    void SaveAll(IReadOnlyList<TodoItem> items);
}
```

### 2. View 인터페이스 정의

View 인터페이스는 "어떤 컨트롤을 쓰는가"가 아니라 "화면이 어떤 데이터를 보여주고 어떤 사용자 의도(이벤트)를 발생시키는가"를 표현해야 합니다. `TextBox`나 `ListBox` 같은 컨트롤 타입을 인터페이스에 노출하지 마세요.

```csharp
namespace TodoApp.Core.Views;

using TodoApp.Core.Models;

public interface ITodoView
{
    string TitleInput { get; set; }
    Guid? SelectedTodoId { get; }

    event EventHandler? LoadRequested;
    event EventHandler? AddRequested;
    event EventHandler? ToggleDoneRequested;
    event EventHandler? DeleteRequested;

    void DisplayTodos(IReadOnlyList<TodoItem> items);
    void ShowStatus(string message);
    void ShowError(string message);
    void FocusTitleInput();
    bool ConfirmDelete(string title);
}
```

이 인터페이스의 좋은 점은 `ITodoView`가 `System.Windows.Forms`에 전혀 의존하지 않는다는 것입니다. 따라서 `TodoApp.Core` 프로젝트는 플랫폼 독립적인 클래스 라이브러리(`.NET 8/9` `net8.0`)로 분리할 수 있고, Linux 환경의 CI 서버에서도 xUnit 단위 테스트가 그대로 돌아갑니다.

### 3. Presenter 구현

Presenter는 생성자 주입(Constructor Injection)으로 `ITodoView`와 `ITodoRepository`를 전달받고, View의 이벤트를 구독해 모든 업무 흐름을 조율합니다.

```csharp
namespace TodoApp.Core.Presenters;

using TodoApp.Core.Models;
using TodoApp.Core.Repositories;
using TodoApp.Core.Views;

public sealed class TodoPresenter : IDisposable
{
    private readonly ITodoView _view;
    private readonly ITodoRepository _repository;
    private readonly List<TodoItem> _items = new();

    public TodoPresenter(ITodoView view, ITodoRepository repository)
    {
        _view = view ?? throw new ArgumentNullException(nameof(view));
        _repository = repository ?? throw new ArgumentNullException(nameof(repository));

        _view.LoadRequested += OnLoadRequested;
        _view.AddRequested += OnAddRequested;
        _view.ToggleDoneRequested += OnToggleDoneRequested;
        _view.DeleteRequested += OnDeleteRequested;
    }

    private void OnLoadRequested(object? sender, EventArgs e)
    {
        _items.Clear();
        _items.AddRange(_repository.GetAll());
        RefreshView();
    }

    private void OnAddRequested(object? sender, EventArgs e)
    {
        string title = (_view.TitleInput ?? string.Empty).Trim();

        if (string.IsNullOrEmpty(title))
        {
            _view.ShowError("할 일 제목을 입력하세요.");
            _view.FocusTitleInput();
            return;
        }

        if (_items.Any(x => string.Equals(x.Title, title, StringComparison.OrdinalIgnoreCase)))
        {
            _view.ShowError("이미 등록된 항목입니다.");
            return;
        }

        var item = new TodoItem(Guid.NewGuid(), title, false, DateTime.Now);
        _items.Add(item);
        _repository.SaveAll(_items);

        _view.TitleInput = string.Empty;
        RefreshView();
        _view.ShowStatus($"'{title}' 항목을 추가했습니다.");
    }

    private void OnToggleDoneRequested(object? sender, EventArgs e)
    {
        if (_view.SelectedTodoId is not Guid id)
        {
            _view.ShowError("상태를 변경할 항목을 선택하세요.");
            return;
        }

        int index = _items.FindIndex(x => x.Id == id);
        if (index < 0) return;

        var current = _items[index];
        _items[index] = current with { IsDone = !current.IsDone };
        _repository.SaveAll(_items);
        RefreshView();
    }

    private void OnDeleteRequested(object? sender, EventArgs e)
    {
        if (_view.SelectedTodoId is not Guid id)
        {
            _view.ShowError("삭제할 항목을 선택하세요.");
            return;
        }

        var target = _items.FirstOrDefault(x => x.Id == id);
        if (target is null) return;

        if (!_view.ConfirmDelete(target.Title))
            return;

        _items.Remove(target);
        _repository.SaveAll(_items);
        RefreshView();
        _view.ShowStatus($"'{target.Title}' 항목을 삭제했습니다.");
    }

    private void RefreshView()
    {
        _view.DisplayTodos(_items.AsReadOnly());
        int doneCount = _items.Count(x => x.IsDone);
        _view.ShowStatus($"전체 {_items.Count}건 / 완료 {doneCount}건");
    }

    public void Dispose()
    {
        _view.LoadRequested -= OnLoadRequested;
        _view.AddRequested -= OnAddRequested;
        _view.ToggleDoneRequested -= OnToggleDoneRequested;
        _view.DeleteRequested -= OnDeleteRequested;
    }
}
```

> **참고**: `Presenter`에서 이벤트 구독을 해제하는 `Dispose()`를 구현해 두면, 다중 폼 환경에서 폼이 닫힌 뒤에도 Presenter가 메모리에서 해제되지 않는 누수를 예방할 수 있습니다.

### 4. Form에서 View 인터페이스 구현

이제 WinForms 프로젝트(`net8.0-windows`)의 `TodoForm`은 철저히 UI 위임만 담당합니다.

```csharp
namespace TodoApp.WinForms.Forms;

using TodoApp.Core.Models;
using TodoApp.Core.Views;

public partial class TodoForm : Form, ITodoView
{
    private readonly BindingSource _bindingSource = new();

    public TodoForm()
    {
        InitializeComponent();

        lstTodos.DataSource = _bindingSource;
        lstTodos.DisplayMember = nameof(TodoItem.Title);
        lstTodos.ValueMember = nameof(TodoItem.Id);

        Load += (_, _) => LoadRequested?.Invoke(this, EventArgs.Empty);
        btnAdd.Click += (_, _) => AddRequested?.Invoke(this, EventArgs.Empty);
        btnToggleDone.Click += (_, _) => ToggleDoneRequested?.Invoke(this, EventArgs.Empty);
        btnDelete.Click += (_, _) => DeleteRequested?.Invoke(this, EventArgs.Empty);
    }

    public string TitleInput
    {
        get => txtTitle.Text;
        set => txtTitle.Text = value;
    }

    public Guid? SelectedTodoId =>
        lstTodos.SelectedItem is TodoItem item ? item.Id : null;

    public event EventHandler? LoadRequested;
    public event EventHandler? AddRequested;
    public event EventHandler? ToggleDoneRequested;
    public event EventHandler? DeleteRequested;

    public void DisplayTodos(IReadOnlyList<TodoItem> items)
    {
        _bindingSource.DataSource = items.ToList();
        _bindingSource.ResetBindings(false);
    }

    public void ShowStatus(string message) => lblStatus.Text = message;

    public void ShowError(string message) =>
        MessageBox.Show(this, message, "알림", MessageBoxButtons.OK, MessageBoxIcon.Warning);

    public void FocusTitleInput() => txtTitle.Focus();

    public bool ConfirmDelete(string title) =>
        MessageBox.Show(this, $"'{title}' 항목을 삭제하시겠습니까?", "삭제 확인",
            MessageBoxButtons.YesNo, MessageBoxIcon.Question) == DialogResult.Yes;
}
```

### 5. `Program.cs`에서 객체 조립(Composition Root)

의존성을 연결하는 작업은 애플리케이션의 진입점인 `Program.cs` 한 곳에서 수행합니다.

```csharp
using TodoApp.Core.Presenters;
using TodoApp.WinForms.Forms;
using TodoApp.WinForms.Infrastructure;

namespace TodoApp.WinForms;

internal static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();

        string dataPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
            "TodoApp",
            "todos.json");

        var repository = new JsonTodoRepository(dataPath);
        using var form = new TodoForm();
        using var presenter = new TodoPresenter(form, repository);

        Application.Run(form);
    }
}
```

규모가 커져 폼과 서비스가 수십 개가 되면 `Microsoft.Extensions.DependencyInjection`의 `ServiceCollection`을 도입해 `Program.cs`에서 의존성을 일괄 등록할 수 있습니다.

## xUnit으로 Presenter 단위 테스트 작성하기

MVP 패턴의 진가는 단위 테스트를 작성할 때 바로 드러납니다. WinForms 창을 하나도 띄우지 않고, 메모리에서 동작하는 가짜 View(`FakeTodoView`)와 가짜 저장소(`InMemoryTodoRepository`)만으로 모든 시나리오를 수 밀리초 만에 검증할 수 있습니다.

```csharp
namespace TodoApp.Tests;

using TodoApp.Core.Models;
using TodoApp.Core.Presenters;
using TodoApp.Core.Repositories;
using TodoApp.Core.Views;
using Xunit;

public sealed class TodoPresenterTests
{
    private sealed class FakeTodoView : ITodoView
    {
        public string TitleInput { get; set; } = string.Empty;
        public Guid? SelectedTodoId { get; set; }
        public List<TodoItem> DisplayedItems { get; } = new();
        public List<string> Errors { get; } = new();
        public string LastStatus { get; private set; } = string.Empty;
        public bool FocusCalled { get; private set; }
        public bool NextConfirmResult { get; set; } = true;

        public event EventHandler? LoadRequested;
        public event EventHandler? AddRequested;
        public event EventHandler? ToggleDoneRequested;
        public event EventHandler? DeleteRequested;

        public void RaiseLoad() => LoadRequested?.Invoke(this, EventArgs.Empty);
        public void RaiseAdd() => AddRequested?.Invoke(this, EventArgs.Empty);
        public void RaiseToggleDone() => ToggleDoneRequested?.Invoke(this, EventArgs.Empty);
        public void RaiseDelete() => DeleteRequested?.Invoke(this, EventArgs.Empty);

        public void DisplayTodos(IReadOnlyList<TodoItem> items)
        {
            DisplayedItems.Clear();
            DisplayedItems.AddRange(items);
        }

        public void ShowStatus(string message) => LastStatus = message;
        public void ShowError(string message) => Errors.Add(message);
        public void FocusTitleInput() => FocusCalled = true;
        public bool ConfirmDelete(string title) => NextConfirmResult;
    }

    private sealed class InMemoryTodoRepository : ITodoRepository
    {
        public List<TodoItem> Stored { get; } = new();
        public int SaveCount { get; private set; }

        public IReadOnlyList<TodoItem> GetAll() => Stored.ToList();

        public void SaveAll(IReadOnlyList<TodoItem> items)
        {
            Stored.Clear();
            Stored.AddRange(items);
            SaveCount++;
        }
    }

    [Fact]
    public void AddRequested_EmptyTitle_ShowsErrorAndFocusesInput()
    {
        var view = new FakeTodoView { TitleInput = "   " };
        var repo = new InMemoryTodoRepository();
        using var presenter = new TodoPresenter(view, repo);

        view.RaiseAdd();

        Assert.Single(view.Errors);
        Assert.True(view.FocusCalled);
        Assert.Equal(0, repo.SaveCount);
    }

    [Fact]
    public void AddRequested_ValidTitle_SavesAndClearsInput()
    {
        var view = new FakeTodoView { TitleInput = "주간 보고서 작성" };
        var repo = new InMemoryTodoRepository();
        using var presenter = new TodoPresenter(view, repo);

        view.RaiseAdd();

        Assert.Empty(view.Errors);
        Assert.Single(repo.Stored);
        Assert.Equal("주간 보고서 작성", repo.Stored[0].Title);
        Assert.Equal(string.Empty, view.TitleInput);
    }

    [Fact]
    public void DeleteRequested_UserCancels_DoesNotDelete()
    {
        var existing = new TodoItem(Guid.NewGuid(), "회의 준비", false, DateTime.Now);
        var repo = new InMemoryTodoRepository();
        repo.Stored.Add(existing);

        var view = new FakeTodoView
        {
            SelectedTodoId = existing.Id,
            NextConfirmResult = false
        };

        using var presenter = new TodoPresenter(view, repo);
        view.RaiseLoad();
        view.RaiseDelete();

        Assert.Single(repo.Stored);
        Assert.Equal(0, repo.SaveCount);
    }
}
```

터미널에서 테스트를 실행하면 실제 UI 창 없이도 순식간에 검증이 완료됩니다.

```text
dotnet test
```

## MVP 실무 적용 팁과 주의할 점

1. **과도한 추상화를 경계하세요**: 단순한 정보 안내 창(`AboutForm`)이나 정적 설정 표시 화면까지 모두 View 인터페이스와 Presenter를 만들 필요는 없습니다. 비즈니스 규칙과 상태 전이가 있는 핵심 화면에 집중적으로 적용하세요.
2. **비동기 작업은 `Task`를 반환하는 패턴을 고려하세요**: `event EventHandler` 안의 `async void` 핸들러는 예외 처리가 까다롭습니다. Presenter에 `public async Task LoadAsync(CancellationToken ct = default)` 같은 메서드를 두고, 폼에서 `await _presenter.LoadAsync()`를 호출하는 하이브리드 방식도 테스트에 매우 유리합니다.
3. **프로젝트 구조를 2~3개로 나누세요**: `MyApp.Core`(Models, Views, Presenters, Repository 인터페이스 — `net8.0`), `MyApp.WinForms`(Forms, UserControls, 실제 파일/DB 저장소 — `net8.0-windows`), `MyApp.Tests`(xUnit 테스트 — `net8.0`)로 분리하면 `System.Windows.Forms` 의존성이 핵심 로직으로 새어 들어오는 것을 컴파일러가 자동으로 막아줍니다.
4. **모달 대화상자도 서비스로 분리하세요**: 파일 열기/저장 대화상자가 필요하다면 `IFileDialogService` 인터페이스를 만들어 `string? PickOpenFile(string filter)` 같은 메서드로 추상화하면 테스트가 깔끔해집니다.

## 요약

- 코드 비하인드에 모든 로직을 몰아넣는 Smart UI 방식은 변경과 테스트를 어렵게 만듭니다.
- WinForms의 이벤트 기반 구조에는 MVVM보다 **MVP(Passive View)** 패턴이 단순하고 잘 맞습니다.
- **Model**, **View 인터페이스**, **Presenter**로 책임을 분리하고 `Presenter`에서 `System.Windows.Forms` 참조를 제거하세요.
- `MyApp.Core`를 플랫폼 독립 클래스 라이브러리(`net8.0`)로 분리하면 가짜 View(Fake)와 xUnit으로 UI 없이도 비즈니스 로직을 빠르게 검증할 수 있습니다.
- `Program.cs`를 조합 루트(Composition Root)로 삼아 Form, Repository, Presenter의 의존성을 연결합니다.

## 연습문제

1. 위 `TodoPresenter`에 `SearchRequested` 이벤트와 `string SearchQuery { get; }` 프로퍼티를 추가하여, 입력한 검색어가 제목에 포함된 항목만 `DisplayTodos()`로 전달하도록 확장해 보세요.
2. 이미 완료(`IsDone == true`)된 항목만 한꺼번에 삭제하는 `ClearCompletedRequested` 기능을 View 인터페이스와 Presenter에 추가하고, xUnit 단위 테스트 2개를 작성해 보세요.
3. `TodoPresenter`의 `OnAddRequested`에서 저장소가 `IOException`을 던질 때 앱이 비정상 종료되지 않고 `_view.ShowError(...)`로 안내하도록 예외 처리를 추가하고 테스트해 보세요.
4. 파일 선택 대화상자를 추상화하는 `IFileDialogService` 인터페이스를 설계하고, `SaveFileDialog`를 감싸는 WinForms 구현체를 작성해 보세요.
5. 기존에 작성했던 폼 코드 하나를 골라 `Form` 안에 남아 있는 검증·계산·저장 코드를 `Presenter`로 옮기고, `Form`에 어떤 코드만 남아야 하는지 비교해 보세요.

---

📖 [◀ 이전: 15장. 타이머, 트레이 아이콘과 다중 폼](ch15-타이머트레이아이콘과다중폼.md) | [목차](00-목차.md) | [다음: 17장. 디버깅, 예외 처리와 배포 ▶](ch17-디버깅예외처리와배포.md)
