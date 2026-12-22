# 14장. 파일 피커, 설정 저장과 SQLite

📖 [◀ 이전: 13장. 비동기 작업과 DispatcherQueue](ch13-비동기작업과DispatcherQueue.md) | [목차](00-목차.md) | [다음: 15장. Windows 알림, WebView2와 다중 창 ▶](ch15-Windows알림WebView2와다중창.md)

---

실무 데스크톱 앱은 사용자가 로컬 파일을 열고 저장하며, 창 크기나 테마 같은 환경 설정을 기억하고, 수백~수만 건의 구조화된 데이터를 빠르게 조회하고 수정할 수 있어야 합니다. WinUI 3에서는 UWP 시절에 사용하던 파일 피커(`FileOpenPicker`, `FileSavePicker`, `FolderPicker`) API를 그대로 활용하면서도, **Win32 데스크톱 앱의 창 핸들(HWND)을 반드시 연결**해야 하는 중요한 차이가 있습니다.

이 장에서는 `WindowNative.GetWindowHandle`과 `InitializeWithWindow.Initialize`를 활용한 파일 피커 구현 방법, Packaged/Unpackaged 앱 모두에서 안전하게 동작하는 `System.Text.Json` 기반 설정 저장소, 그리고 `Microsoft.Data.Sqlite`로 로컬 데이터베이스를 구축하는 실전 패턴을 다룹니다.

## 14.1 WinUI 3 파일 피커와 HWND 초기화

UWP 앱에서는 운영체제가 현재 활성 `CoreWindow`를 자동으로 알고 있었기 때문에 `FileOpenPicker`를 생성하고 바로 `PickSingleFileAsync()`를 호출하면 되었습니다. 하지만 WinUI 3는 일반 Win32 데스크톱 프로세스 위에서 동작하며 다중 창(Window)을 지원합니다. 따라서 피커가 **어느 창 위에 모달 대화상자로 떠야 하는지** 명시적으로 알려 주지 않으면 다음과 같은 예외가 발생합니다.

```text
System.Runtime.InteropServices.COMException:
Invalid window handle. (0x80070578)
```

이 문제를 해결하기 위한 초기화 흐름은 다음 네 단계로 고정되어 있습니다.

![WinUI 3 파일 피커와 HWND 초기화 흐름](images/ch14-picker-hwnd.svg)

1. 소유할 `Window` 인스턴스에서 `WinRT.Interop.WindowNative.GetWindowHandle(window)`를 호출해 네이티브 창 핸들(`nint`)을 얻습니다.
2. `FileOpenPicker`, `FileSavePicker`, `FolderPicker` 객체를 생성합니다.
3. `WinRT.Interop.InitializeWithWindow.Initialize(picker, hwnd)`를 호출해 피커와 창 핸들을 연결합니다.
4. 필터와 옵션을 설정한 뒤 `await picker.PickSingleFileAsync()` 같은 비동기 메서드를 호출합니다.

### `FileOpenPicker`와 `FileSavePicker` 기본 예제

```csharp
using Windows.Storage;
using Windows.Storage.Pickers;
using WinRT.Interop;

public sealed partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    public async Task<StorageFile?> OpenTextFileAsync()
    {
        var picker = new FileOpenPicker
        {
            SuggestedStartLocation = PickerLocationId.DocumentsLibrary,
            ViewMode = PickerViewMode.List
        };
        picker.FileTypeFilter.Add(".txt");
        picker.FileTypeFilter.Add(".md");

        // 필수: 현재 창의 HWND를 피커에 연결합니다.
        nint hwnd = WindowNative.GetWindowHandle(this);
        InitializeWithWindow.Initialize(picker, hwnd);

        return await picker.PickSingleFileAsync();
    }

    public async Task<StorageFile?> SaveTextFileAsync(string suggestedName)
    {
        var picker = new FileSavePicker
        {
            SuggestedStartLocation = PickerLocationId.DocumentsLibrary,
            SuggestedFileName = suggestedName,
            DefaultFileExtension = ".md"
        };
        picker.FileTypeChoices.Add("Markdown 문서", new List<string> { ".md" });
        picker.FileTypeChoices.Add("텍스트 파일", new List<string> { ".txt" });

        nint hwnd = WindowNative.GetWindowHandle(this);
        InitializeWithWindow.Initialize(picker, hwnd);

        return await picker.PickSaveFileAsync();
    }
}
```

### `FolderPicker` 사용 시 주의사항

`FolderPicker`는 파일 확장자 필터가 필요 없지만, WinRT API 규약상 **`FileTypeFilter`에 최소 하나의 항목(`"*"`)을 추가**하지 않으면 예외가 발생합니다.

```csharp
public async Task<StorageFolder?> PickFolderAsync(Window ownerWindow)
{
    var picker = new FolderPicker
    {
        SuggestedStartLocation = PickerLocationId.Desktop
    };
    picker.FileTypeFilter.Add("*");

    nint hwnd = WindowNative.GetWindowHandle(ownerWindow);
    InitializeWithWindow.Initialize(picker, hwnd);

    return await picker.PickSingleFolderAsync();
}
```

> **참고**: WinUI 3에서는 `FileOpenPicker`가 여러 파일을 선택할 수 있도록 `PickMultipleFilesAsync()`도 제공합니다. 사용자가 대화상자를 취소하면 `null`(다중 선택은 빈 컬렉션)을 반환하므로 항상 `null` 검사를 수행하세요.

### MVVM과 DI를 위한 `IFilePickerService` 추상화

ViewModel에서 `Window`나 `WinRT.Interop`를 직접 참조하면 테스트하기 어려워집니다. 12장에서 배운 DI 패턴을 적용해 파일 피커를 서비스 인터페이스로 감싸 보세요.

```csharp
public interface IFilePickerService
{
    Task<string?> PickOpenFileAsync(params string[] extensions);
    Task<string?> PickSaveFileAsync(string suggestedFileName, string extension, string fileTypeLabel);
    Task<string?> PickFolderAsync();
}

public sealed class WinUIFilePickerService : IFilePickerService
{
    private readonly Func<Window> _windowProvider;

    public WinUIFilePickerService(Func<Window> windowProvider)
    {
        _windowProvider = windowProvider;
    }

    private nint GetHwnd() => WindowNative.GetWindowHandle(_windowProvider());

    public async Task<string?> PickOpenFileAsync(params string[] extensions)
    {
        var picker = new FileOpenPicker();
        if (extensions.Length == 0)
        {
            picker.FileTypeFilter.Add("*");
        }
        else
        {
            foreach (string ext in extensions)
            {
                picker.FileTypeFilter.Add(ext.StartsWith('.') ? ext : $".{ext}");
            }
        }

        InitializeWithWindow.Initialize(picker, GetHwnd());
        StorageFile? file = await picker.PickSingleFileAsync();
        return file?.Path;
    }

    public async Task<string?> PickSaveFileAsync(string suggestedFileName, string extension, string fileTypeLabel)
    {
        string normalizedExt = extension.StartsWith('.') ? extension : $".{extension}";
        var picker = new FileSavePicker
        {
            SuggestedFileName = suggestedFileName,
            DefaultFileExtension = normalizedExt
        };
        picker.FileTypeChoices.Add(fileTypeLabel, new List<string> { normalizedExt });

        InitializeWithWindow.Initialize(picker, GetHwnd());
        StorageFile? file = await picker.PickSaveFileAsync();
        return file?.Path;
    }

    public async Task<string?> PickFolderAsync()
    {
        var picker = new FolderPicker();
        picker.FileTypeFilter.Add("*");

        InitializeWithWindow.Initialize(picker, GetHwnd());
        StorageFolder? folder = await picker.PickSingleFolderAsync();
        return folder?.Path;
    }
}
```

반환 타입을 `StorageFile?` 대신 `string?`(파일 경로)로 설계하면 ViewModel이 WinRT 타입에 의존하지 않아 xUnit 단위 테스트 작성이 매우 쉬워집니다.

### `Windows.Storage.FileIO` vs `System.IO.File`

WinUI 3 데스크톱 앱에서는 파일 경로를 얻은 뒤 `System.IO.File.ReadAllTextAsync(path)`나 `File.WriteAllTextAsync(path, content)`를 그대로 사용할 수 있습니다. 일반적으로 일반 경로 기반 읽기·쓰기는 `System.IO`가 더 빠르고 크로스 플랫폼/서비스 재사용성도 높습니다.

## 14.2 앱 설정 저장: `System.Text.Json`

UWP에서는 `ApplicationData.Current.LocalSettings`를 흔히 사용했지만, **Unpackaged(비패키징) WinUI 3 앱에서 `ApplicationData.Current`에 접근하면 예외가 발생합니다.** Packaged와 Unpackaged 배포 방식 모두에서 동일하게 작동하려면 `%LocalAppData%\<앱이름>\settings.json` 파일에 `System.Text.Json`으로 저장하는 방식이 가장 안전합니다.

### 설정 저장 위치 비교

| 방식 | Packaged (MSIX) | Unpackaged | 추천 용도 |
| --- | --- | --- | --- |
| `ApplicationData.Current.LocalSettings` | 지원 | **예외 발생** | MSIX 전용 앱의 소규모 키-값 |
| `%LocalAppData%\<앱이름>\settings.json` | 지원 | **지원** | **대부분의 WinUI 3 앱 (권장)** |
| `%LocalAppData%\<앱이름>\app.db` (SQLite) | 지원 | **지원** | 검색·정렬·관계가 필요한 구조화 데이터 |

### 설정 모델과 `JsonSettingsService` 구현

```csharp
using System.Text.Json;

public sealed class AppSettings
{
    public string Theme { get; set; } = "Default";
    public string LastOpenedFolder { get; set; } = string.Empty;
    public int FontSize { get; set; } = 14;
    public bool AutoSaveEnabled { get; set; } = true;
}

public sealed class JsonSettingsService
{
    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        WriteIndented = true,
        PropertyNameCaseInsensitive = true
    };

    private readonly string _filePath;
    private readonly SemaphoreSlim _gate = new(1, 1);

    public AppSettings Current { get; private set; } = new();

    public JsonSettingsService(string appFolderName = "MyWinUI3App")
    {
        string baseDir = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
            appFolderName);

        Directory.CreateDirectory(baseDir);
        _filePath = Path.Combine(baseDir, "settings.json");
    }

    public async Task LoadAsync(CancellationToken cancellationToken = default)
    {
        await _gate.WaitAsync(cancellationToken).ConfigureAwait(false);
        try
        {
            if (!File.Exists(_filePath))
            {
                Current = new AppSettings();
                return;
            }

            await using FileStream stream = File.OpenRead(_filePath);
            AppSettings? loaded = await JsonSerializer
                .DeserializeAsync<AppSettings>(stream, JsonOptions, cancellationToken)
                .ConfigureAwait(false);

            Current = loaded ?? new AppSettings();
        }
        catch (JsonException)
        {
            // 설정 파일이 손상되었을 때는 기본값으로 안전하게 복구합니다.
            Current = new AppSettings();
        }
        finally
        {
            _gate.Release();
        }
    }

    public async Task SaveAsync(CancellationToken cancellationToken = default)
    {
        await _gate.WaitAsync(cancellationToken).ConfigureAwait(false);
        try
        {
            string tempPath = _filePath + ".tmp";
            await using (FileStream stream = File.Create(tempPath))
            {
                await JsonSerializer
                    .SerializeAsync(stream, Current, JsonOptions, cancellationToken)
                    .ConfigureAwait(false);
            }

            // 원자적 교체로 쓰기 도중 강제 종료 시 파일 손상을 방지합니다.
            File.Move(tempPath, _filePath, overwrite: true);
        }
        finally
        {
            _gate.Release();
        }
    }
}
```

위 코드의 두 가지 핵심 안전장치를 눈여겨보세요.

- **`SemaphoreSlim(1, 1)`**: 여러 비동기 작업이 동시에 `settings.json`에 쓰려고 할 때 `IOException` 충돌을 막아 줍니다.
- **임시 파일 후 `File.Move(..., overwrite: true)`**: 저장 도중 전원이 꺼지거나 앱이 강제 종료되어도 기존 설정 파일이 절반만 기록된 채 깨지는 일을 방지합니다.

## 14.3 `Microsoft.Data.Sqlite`로 로컬 데이터베이스 구축하기

노트, 할 일 목록, 즐겨찾기, 캐시된 기록처럼 **검색·필터링·정렬·대량 CRUD**가 필요한 데이터는 JSON 파일 하나에 통째로 읽고 쓰는 것보다 SQLite가 훨씬 효율적입니다.

### NuGet 패키지 설치

Visual Studio 패키지 관리자 콘솔 또는 터미널에서 `Microsoft.Data.Sqlite`를 설치합니다.

```powershell
dotnet add package Microsoft.Data.Sqlite
```

> **참고**: `Microsoft.Data.Sqlite`는 별도의 데이터베이스 서버 설치 없이 앱 폴더 안에 단일 `.db` 파일로 동작하며, `SQLitePCLRaw.bundle_e_sqlite3` 네이티브 엔진을 함께 포함합니다.

### 데이터 모델과 저장소 클래스

```csharp
using Microsoft.Data.Sqlite;

public sealed record NoteItem(long Id, string Title, string Content, DateTime UpdatedAt);

public sealed class SqliteNoteRepository
{
    private readonly string _connectionString;

    public SqliteNoteRepository(string appFolderName = "MyWinUI3App")
    {
        string baseDir = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
            appFolderName);
        Directory.CreateDirectory(baseDir);

        string dbPath = Path.Combine(baseDir, "notes.db");
        _connectionString = new SqliteConnectionStringBuilder
        {
            DataSource = dbPath,
            Mode = SqliteOpenMode.ReadWriteCreate
        }.ToString();
    }

    public async Task InitializeAsync(CancellationToken cancellationToken = default)
    {
        await using var connection = new SqliteConnection(_connectionString);
        await connection.OpenAsync(cancellationToken).ConfigureAwait(false);

        const string sql = """
            CREATE TABLE IF NOT EXISTS Notes (
                Id INTEGER PRIMARY KEY AUTOINCREMENT,
                Title TEXT NOT NULL,
                Content TEXT NOT NULL,
                UpdatedAt TEXT NOT NULL
            );
            """;

        await using var command = new SqliteCommand(sql, connection);
        await command.ExecuteNonQueryAsync(cancellationToken).ConfigureAwait(false);
    }

    public async Task<long> InsertAsync(string title, string content, CancellationToken cancellationToken = default)
    {
        await using var connection = new SqliteConnection(_connectionString);
        await connection.OpenAsync(cancellationToken).ConfigureAwait(false);

        const string sql = """
            INSERT INTO Notes (Title, Content, UpdatedAt)
            VALUES ($title, $content, $updatedAt);
            SELECT last_insert_rowid();
            """;

        await using var command = new SqliteCommand(sql, connection);
        command.Parameters.AddWithValue("$title", title);
        command.Parameters.AddWithValue("$content", content);
        command.Parameters.AddWithValue("$updatedAt", DateTime.UtcNow.ToString("O"));

        object? scalar = await command.ExecuteScalarAsync(cancellationToken).ConfigureAwait(false);
        return Convert.ToInt64(scalar);
    }

    public async Task<List<NoteItem>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        var results = new List<NoteItem>();

        await using var connection = new SqliteConnection(_connectionString);
        await connection.OpenAsync(cancellationToken).ConfigureAwait(false);

        const string sql = """
            SELECT Id, Title, Content, UpdatedAt
            FROM Notes
            ORDER BY UpdatedAt DESC;
            """;

        await using var command = new SqliteCommand(sql, connection);
        await using SqliteDataReader reader = await command.ExecuteReaderAsync(cancellationToken).ConfigureAwait(false);

        while (await reader.ReadAsync(cancellationToken).ConfigureAwait(false))
        {
            long id = reader.GetInt64(0);
            string title = reader.GetString(1);
            string content = reader.GetString(2);
            DateTime updatedAt = DateTime.Parse(reader.GetString(3)).ToLocalTime();

            results.Add(new NoteItem(id, title, content, updatedAt));
        }

        return results;
    }

    public async Task DeleteAsync(long id, CancellationToken cancellationToken = default)
    {
        await using var connection = new SqliteConnection(_connectionString);
        await connection.OpenAsync(cancellationToken).ConfigureAwait(false);

        const string sql = "DELETE FROM Notes WHERE Id = $id;";
        await using var command = new SqliteCommand(sql, connection);
        command.Parameters.AddWithValue("$id", id);
        await command.ExecuteNonQueryAsync(cancellationToken).ConfigureAwait(false);
    }
}
```

### 실무에서 SQLite를 안전하게 쓰는 팁

- **항상 매개변수화 쿼리(`$title`, `$id`)를 사용하세요.** 문자열 보간으로 SQL을 조립하면 SQL 인젝션 취약점과 따옴표 이스케이프 버그가 발생합니다.
- **날짜/시간은 ISO 8601 UTC 문자열(`"O"`)로 저장하세요.** SQLite에는 전용 `DATETIME` 타입이 없지만, ISO 8601 형식은 문자열 정렬(`ORDER BY UpdatedAt DESC`) 결과가 시간 순서와 정확히 일치합니다.
- **DI 컨테이너 등록**: `JsonSettingsService`와 `SqliteNoteRepository`는 상태를 조율하는 단일 서비스로 `AddSingleton` 등록하고, 앱 시작 시 `InitializeAsync()` / `LoadAsync()`를 한 번 호출해 둡니다.

## 14.4 피커 + JSON + SQLite 통합 흐름 예시

예를 들어 "노트 내보내기" 버튼을 눌렀을 때 세 가지 기술을 함께 엮으면 다음과 같은 깔끔한 ViewModel 커맨드가 완성됩니다.

```csharp
[RelayCommand]
private async Task ExportSelectedNoteAsync()
{
    if (SelectedNote is null)
    {
        return;
    }

    string? path = await _filePickerService.PickSaveFileAsync(
        suggestedFileName: SelectedNote.Title,
        extension: ".md",
        fileTypeLabel: "Markdown 문서");

    if (string.IsNullOrEmpty(path))
    {
        return;
    }

    string markdown = $"# {SelectedNote.Title}\n\n{SelectedNote.Content}";
    await File.WriteAllTextAsync(path, markdown);

    _settingsService.Current.LastOpenedFolder = Path.GetDirectoryName(path) ?? string.Empty;
    await _settingsService.SaveAsync();
}
```

피커가 선택한 경로를 받아 파일을 쓰고, 마지막으로 작업한 폴더를 `settings.json`에 기록하는 흐름은 18장 실전 프로젝트에서도 그대로 활용합니다.

## 요약

- WinUI 3 데스크톱 앱에서 `FileOpenPicker`, `FileSavePicker`, `FolderPicker`를 호출하기 전에는 반드시 `WindowNative.GetWindowHandle`과 **`InitializeWithWindow.Initialize(picker, hwnd)`**로 소유 창 핸들을 연결해야 합니다.
- `FolderPicker`는 최소 하나의 `FileTypeFilter` 항목(`"*"`)을 추가해야 예외 없이 동작합니다.
- ViewModel 테스트 가능성을 높이려면 피커를 `IFilePickerService`로 추상화하고 `string?` 경로를 반환하도록 설계합니다.
- Unpackaged 앱에서는 `ApplicationData.Current`를 사용할 수 없으므로, **`%LocalAppData%\<앱이름>\settings.json` + `System.Text.Json`** 방식과 임시 파일 원자적 교체가 가장 안전합니다.
- 구조화된 로컬 데이터는 `Microsoft.Data.Sqlite`로 관리하며, 매개변수화 쿼리와 ISO 8601 UTC 날짜 형식을 사용합니다.

## 연습문제

1. **개념 확인**: UWP 앱과 달리 WinUI 3 앱의 `FileOpenPicker`에서 `InitializeWithWindow.Initialize` 호출이 필수인 이유를 설명하세요.
2. **오류 수정**: 아래 `FolderPicker` 코드가 런타임에 실패하는 두 가지 원인을 찾아 수정하세요.
   ```csharp
   var picker = new FolderPicker();
   StorageFolder folder = await picker.PickSingleFolderAsync();
   ```
3. **실습 과제**: `IFilePickerService`에 다중 파일 선택 메서드 `Task<IReadOnlyList<string>> PickOpenFilesAsync(params string[] extensions)`를 추가하고 `PickMultipleFilesAsync()`를 이용해 구현해 보세요.
4. **실습 과제**: `SqliteNoteRepository`에 `UpdateAsync(long id, string title, string content)` 메서드와 제목 키워드로 검색하는 `SearchByTitleAsync(string keyword)` 메서드를 매개변수화 쿼리로 추가해 보세요.
5. **심화 과제**: 앱 시작 시 `JsonSettingsService.LoadAsync()`를 호출해 저장된 `Theme`(`"Light"`/`"Dark"`/`"Default"`) 값을 읽고, 사용자가 설정 화면에서 테마를 바꿀 때마다 즉시 파일에 저장하며 `RootElement.RequestedTheme`에 반영하도록 연결해 보세요.

---

📖 [◀ 이전: 13장. 비동기 작업과 DispatcherQueue](ch13-비동기작업과DispatcherQueue.md) | [목차](00-목차.md) | [다음: 15장. Windows 알림, WebView2와 다중 창 ▶](ch15-Windows알림WebView2와다중창.md)
