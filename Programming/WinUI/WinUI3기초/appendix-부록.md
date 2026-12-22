# 부록. WinUI 3 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 파일·노트 워크벤치](ch18-실전프로젝트파일노트워크벤치.md) | [목차](00-목차.md)

---

실무에서 WinUI 3 앱을 개발하거나 WPF·UWP 코드를 마이그레이션할 때 자주 찾아보는 핵심 문법, 네임스페이스, interop 패턴, 전환 체크리스트를 한곳에 모았습니다.

## A.1 `x:Bind` 컴파일 바인딩 요약

`x:Bind`는 XAML 컴파일 시점에 C# 코드로 생성되므로 런타임 리플렉션이 없고 타입 오류를 빌드 타임에 잡아 줍니다.

### 바인딩 모드 비교

| 모드 | 기본값 여부 | 동작 방식 | 적합한 사용 사례 |
| --- | --- | --- | --- |
| `OneTime` | 예 (`x:Bind` 기본) | 초기 1회만 값을 읽음 | 정적 제목, 아이콘, 불변 목록 메타데이터 |
| `OneWay` | 아니오 | `INotifyPropertyChanged` / `DependencyProperty` 변경 시 갱신 | 상태 표시, 계산 결과, 필터링된 목록 |
| `TwoWay` | 아니오 | UI와 소스 양방향 동기화 | `TextBox`, `ToggleSwitch`, `ComboBox`, `SelectedItem` |

### 자주 쓰는 `x:Bind` 패턴

```xml
<!-- 기본 OneWay 바인딩 -->
<TextBlock Text="{x:Bind ViewModel.Title, Mode=OneWay}" />

<!-- 입력 즉시 반영되는 TwoWay 바인딩 -->
<TextBox Text="{x:Bind ViewModel.Query, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />

<!-- 함수 바인딩 (컨버터 대체) -->
<TextBlock Text="{x:Bind FormatCount(ViewModel.ItemCount), Mode=OneWay}" />

<!-- 이벤트 직접 바인딩 -->
<Button Content="저장" Click="{x:Bind ViewModel.SaveAsync}" />

<!-- DataTemplate 내부에서는 x:DataType 필수 -->
<DataTemplate x:DataType="models:NoteItem">
    <TextBlock Text="{x:Bind Title, Mode=OneWay}" />
</DataTemplate>
```

> **참고**: `x:Bind`를 사용하는 `TextBox`나 `DataTemplate`의 `Mode`를 명시하지 않으면 `OneTime`으로 동작합니다. 값이 바뀌어야 하는 바인딩에는 항상 `Mode=OneWay` 또는 `Mode=TwoWay`를 지정하세요.

## A.2 WinUI 3 핵심 패키지 및 네임스페이스 표

### 필수·권장 NuGet 패키지

| 패키지명 | 역할 |
| --- | --- |
| `Microsoft.WindowsAppSDK` | WinUI 3, `AppWindow`, `DispatcherQueue`, 알림, 배포 런타임 통합 |
| `Microsoft.Windows.SDK.BuildTools` | XAML 컴파일 및 패키징 빌드 도구 |
| `CommunityToolkit.Mvvm` | `[ObservableProperty]`, `[RelayCommand]`, `WeakReferenceMessenger` |
| `Microsoft.Extensions.DependencyInjection` | 의존성 주입 컨테이너 |
| `CommunityToolkit.WinUI.Controls.*` | WinUI 3용 확장 컨트롤(`SettingsCard`, `Segmented` 등) |
| `Microsoft.Data.Sqlite` | 로컬 SQLite 데이터베이스 액세스 |

### 핵심 네임스페이스

| 네임스페이스 | 주요 타입 및 기능 |
| --- | --- |
| `Microsoft.UI.Xaml` | `Application`, `Window`, `FrameworkElement`, `DependencyProperty` |
| `Microsoft.UI.Xaml.Controls` | `NavigationView`, `ListView`, `ItemsView`, `InfoBar`, `ContentDialog`, `WebView2` |
| `Microsoft.UI.Xaml.Media` | `MicaBackdrop`, `DesktopAcrylicBackdrop`, `Brush`, `ImageSource` |
| `Microsoft.UI.Xaml.Hosting` | `ElementCompositionPreview` |
| `Microsoft.UI.Composition` | `Compositor`, `Visual`, 키프레임/스프링/암시적 애니메이션 |
| `Microsoft.UI.Dispatching` | `DispatcherQueue`, `DispatcherQueueTimer` |
| `Microsoft.UI.Windowing` | `AppWindow`, `OverlappedPresenter`, `DisplayArea` |
| `Microsoft.Windows.AppNotifications` | `AppNotificationManager`, 토스트 알림 |
| `WinRT.Interop` | `WindowNative`, `InitializeWithWindow` |
| `Windows.Storage.Pickers` | `FileOpenPicker`, `FileSavePicker`, `FolderPicker` |

## A.3 `InitializeWithWindow` 패턴

WinUI 3 데스크톱 앱은 UWP처럼 단일 `CoreWindow`를 전제로 하지 않기 때문에, 일부 WinRT API를 호출하기 전에 반드시 소유 창 핸들(`HWND`)을 초기화해야 합니다. 누락하면 `InvalidOperationException` 또는 `COMException`이 발생합니다.

### 재사용 가능한 헬퍼 메서드

```csharp
using Microsoft.UI.Xaml;
using WinRT.Interop;

public static class WindowInteropHelper
{
    public static T InitializeWithWindowHandle<T>(T target, Window window)
    {
        nint hwnd = WindowNative.GetWindowHandle(window);
        InitializeWithWindow.Initialize(target, hwnd);
        return target;
    }
}
```

### 사용 예시

```csharp
using Windows.Storage.Pickers;

var picker = WindowInteropHelper.InitializeWithWindowHandle(
    new FileOpenPicker(),
    App.MainWindowInstance);

picker.FileTypeFilter.Add(".txt");
picker.FileTypeFilter.Add(".md");

var file = await picker.PickSingleFileAsync();
```

### `InitializeWithWindow`가 자주 필요한 API

- `Windows.Storage.Pickers.FileOpenPicker`
- `Windows.Storage.Pickers.FileSavePicker`
- `Windows.Storage.Pickers.FolderPicker`
- `Windows.UI.Popups.MessageDialog` (WinUI 3에서는 `ContentDialog` 사용 권장)
- `Windows.Graphics.Capture.GraphicsCapturePicker`

> **주의**: `ContentDialog`를 표시할 때는 `InitializeWithWindow` 대신 `dialog.XamlRoot = this.XamlRoot;`을 지정해야 합니다.

## A.4 `CommunityToolkit.Mvvm` 및 `AppWindow` 빠른 참조

### `CommunityToolkit.Mvvm` 핵심 특성

| 특성 / 타입 | 생성·동작 | 예시 |
| --- | --- | --- |
| `[ObservableProperty]` | private 필드에서 `PropertyChanged` 알림 속성 자동 생성 | `[ObservableProperty] private string _title = "";` |
| `[RelayCommand]` | 메서드에서 `ICommand` / `IAsyncRelayCommand` 자동 생성 | `[RelayCommand] private async Task SaveAsync()` |
| `[NotifyPropertyChangedFor]` | 특정 속성 변경 시 연관 계산 속성 알림 함께 발생 | `[NotifyPropertyChangedFor(nameof(FullTitle))]` |
| `WeakReferenceMessenger` | ViewModel 간 약한 참조 메시지 발행·구독 (누수 방지) | `WeakReferenceMessenger.Default.Send(new SavedMessage());` |

### `AppWindow` 자주 쓰는 제어 스니펫

```csharp
using Microsoft.UI;
using Microsoft.UI.Windowing;
using Windows.Graphics;
using WinRT.Interop;

public static AppWindow GetAppWindow(Microsoft.UI.Xaml.Window window)
{
    nint hwnd = WindowNative.GetWindowHandle(window);
    WindowId windowId = Win32Interop.GetWindowIdFromWindow(hwnd);
    return AppWindow.GetFromWindowId(windowId);
}

// 사용 예시: 크기, 아이콘, 최소/최대 버튼 설정
AppWindow appWindow = GetAppWindow(this);
appWindow.Resize(new SizeInt32(1200, 780));
appWindow.Title = "파일·노트 워크벤치";

if (appWindow.Presenter is OverlappedPresenter presenter)
{
    presenter.IsResizable = true;
    presenter.IsMaximizable = true;
    presenter.IsMinimizable = true;
}
```

### 자주 쓰는 `dotnet` CLI 명령

```powershell
# 솔루션 빌드 (Release, x64)
dotnet build -c Release -r win-x64

# 단위 테스트 실행
dotnet test .\NoteWorkbench.Tests\NoteWorkbench.Tests.csproj -c Release

# Unpackaged + Self-contained 게시
dotnet publish .\NoteWorkbench.App\NoteWorkbench.App.csproj `
  -c Release `
  -r win-x64 `
  --self-contained true `
  -p:WindowsPackageType=None `
  -p:WindowsAppSDKSelfContained=true `
  -p:PublishReadyToRun=true `
  -o .\publish\win-x64
```

## A.5 WPF / UWP → WinUI 3 전환 체크리스트

기존 WPF 또는 UWP 앱을 WinUI 3로 옮길 때 아래 항목을 순서대로 점검하면 시행착오를 크게 줄일 수 있습니다.

### UWP → WinUI 3 전환

- [ ] 네임스페이스 치환: `Windows.UI.Xaml.*` → `Microsoft.UI.Xaml.*`
- [ ] 스레드 디스패처 교체: `CoreDispatcher` / `Dispatcher.RunAsync` → `DispatcherQueue.TryEnqueue`
- [ ] 현재 창 참조 제거: `Window.Current` → `App.MainWindowInstance` 등 직접 참조 관리
- [ ] 창 크기/상태 제어 교체: `ApplicationView` → `AppWindow` / `OverlappedPresenter`
- [ ] 파일/폴더 피커에 `WindowNative.GetWindowHandle` + `InitializeWithWindow.Initialize` 추가
- [ ] `ContentDialog`에 `XamlRoot` 속성 명시
- [ ] UWP `Mica` / `AcrylicBrush` 대신 `Window.SystemBackdrop` (`MicaBackdrop` / `DesktopAcrylicBackdrop`) 적용

### WPF → WinUI 3 전환

- [ ] 바인딩 점검: `Binding` 위주 XAML을 컴파일 바인딩 `x:Bind`로 점진 전환
- [ ] 리소스 참조 점검: `DynamicResource` → `ThemeResource` (라이트·다크 테마 대응)
- [ ] 트리거 교체: `Style.Triggers`/`DataTrigger` → `VisualStateManager` + `x:Bind` 또는 `Behavior`
- [ ] 타이틀바 커스터마이징: `WindowStyle="None"` 대신 `ExtendsContentIntoTitleBar = true` + `SetTitleBar(...)`
- [ ] 다이얼로그 교체: `MessageBox.Show` → `ContentDialog` (`XamlRoot` 필수)
- [ ] 배포 방식 결정: MSIX 패키징 vs Unpackaged(`WindowsPackageType=None`) 및 `WindowsAppSDKSelfContained` 여부 확정

### 배포 전 최종 점검

- [ ] `Release` 구성에서 `x:Bind` 및 `x:Load` 지연 로딩 동작 확인
- [ ] 라이트·다크 테마 모두에서 텍스트 대비 및 커스텀 컨트롤 색상 확인
- [ ] 고해상도(DPI 125%, 150%, 200%) 모니터에서 타이틀바·아이콘 깨짐 여부 확인
- [ ] `Core` ViewModel 단위 테스트(`dotnet test`) 통과 여부 확인
- [ ] `Package.appxmanifest` 버전 번호 또는 설치 프로그램 버전 업데이트 확인

---

📖 [◀ 이전: 18장. 실전 프로젝트: 파일·노트 워크벤치](ch18-실전프로젝트파일노트워크벤치.md) | [목차](00-목차.md)
