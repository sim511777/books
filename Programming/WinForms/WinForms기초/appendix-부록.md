# 부록. WinForms 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 고객·메모 관리 앱](ch18-실전프로젝트고객메모관리앱.md) | [목차](00-목차.md)

---

실무 개발 중 자주 찾아보는 WinForms 핵심 컨트롤과 속성, `Form`과 입력 컨트롤의 이벤트 발생 순서, 그리고 레거시 .NET Framework WinForms 프로젝트를 .NET 8/9으로 이전할 때 점검해야 할 마이그레이션 체크리스트를 한곳에 정리했습니다.

## A. 핵심 컨트롤 및 주요 속성 요약표

| 컨트롤 | 주요 용도 | 자주 쓰는 속성 | 핵심 이벤트 |
| :--- | :--- | :--- | :--- |
| `Form` | 최상위 창, 모달 대화상자 | `Text`, `ClientSize`, `StartPosition`, `AcceptButton`, `CancelButton`, `KeyPreview` | `Load`, `Shown`, `FormClosing`, `FormClosed` |
| `Label` | 정적 텍스트 안내 | `Text`, `AutoSize`, `TextAlign`, `UseMnemonic` | `Click` |
| `TextBox` | 단일/다중 줄 텍스트 입력 | `Text`, `PlaceholderText`, `Multiline`, `ReadOnly`, `PasswordChar`, `ScrollBars` | `TextChanged`, `KeyDown`, `Validating` |
| `Button` | 명령 실행 트리거 | `Text`, `DialogResult`, `Enabled`, `Image`, `AutoSize` | `Click` |
| `CheckBox` | 다중 선택·켜기/끄기 | `Checked`, `CheckState`, `ThreeState` | `CheckedChanged` |
| `RadioButton` | 그룹 내 단일 선택 | `Checked`, `Appearance` | `CheckedChanged` |
| `ComboBox` | 드롭다운 목록 선택 | `DropDownStyle`, `DataSource`, `DisplayMember`, `ValueMember`, `SelectedItem` | `SelectedIndexChanged` |
| `ListBox` | 항목 목록 표시·선택 | `DataSource`, `SelectionMode`, `SelectedItem`, `SelectedItems` | `SelectedIndexChanged` |
| `DataGridView` | 표 형태 데이터 표시·편집 | `DataSource`, `AutoGenerateColumns`, `SelectionMode`, `ReadOnly`, `AllowUserToAddRows` | `SelectionChanged`, `CellFormatting`, `CellValidating` |
| `ListView` | 상세·아이콘 목록, 가상 모드 | `View`, `Columns`, `Items`, `VirtualMode`, `SmallImageList` | `SelectedIndexChanged`, `RetrieveVirtualItem` |
| `TreeView` | 계층 구조 트리 | `Nodes`, `SelectedNode`, `CheckBoxes`, `ImageList` | `AfterSelect`, `BeforeExpand` |
| `TableLayoutPanel` | 행·열 기반 반응형 격자 | `RowCount`, `ColumnCount`, `RowStyles`, `ColumnStyles` | — |
| `FlowLayoutPanel` | 흐름 기반 자동 배치 | `FlowDirection`, `WrapContents`, `AutoScroll` | — |
| `SplitContainer` | 크기 조절 가능한 2분할 | `Orientation`, `SplitterDistance`, `Panel1MinSize`, `Panel2MinSize` | `SplitterMoved` |
| `TabControl` | 탭 페이지 전환 | `TabPages`, `SelectedIndex`, `SelectedTab` | `SelectedIndexChanged` |
| `MenuStrip` / `ToolStrip` | 상단 메뉴와 툴바 | `Items`, `ShortcutKeys`, `GripStyle` | `ItemClicked` |
| `StatusStrip` | 하단 상태 표시줄 | `Items`, `SizingGrip`, `Spring`(Label) | — |
| `ErrorProvider` | 입력 오류 아이콘 표시 | `ContainerControl`, `BlinkStyle` | — |
| `NotifyIcon` | 시스템 트레이 아이콘 | `Icon`, `Text`, `Visible`, `ContextMenuStrip` | `DoubleClick`, `BalloonTipClicked` |
| `Timer` | UI 스레드 주기적 작업 | `Interval`, `Enabled` | `Tick` |

## B. 주요 이벤트 발생 순서

### 1. `Form` 생명주기 (시작 → 종료)

```text
[생성 및 표시]
1. 생성자 (InitializeComponent 호출)
2. HandleCreated      — OS 창 핸들 생성
3. Load               — 폼 표시 직전(초기 데이터 로드)
4. VisibleChanged
5. Activated          — 포커스 획득
6. Shown              — 화면에 완전히 그려진 직후(최초 1회)

[종료]
7. FormClosing        — e.Cancel = true로 종료 취소 가능
8. FormClosed         — 리소스 해제, 상태 저장
9. HandleDestroyed
10. Disposed
```

> **참고**: `ShowDialog()`로 띄운 모달 폼은 닫힐 때 자동으로 `Dispose()`되지 않으므로 반드시 `using var dialog = new MyDialog();` 형태로 사용해야 합니다.

### 2. 포커스 및 입력 유효성 검사 순서

사용자가 `txtName`에서 `Tab` 키를 눌러 `txtEmail`로 이동할 때의 이벤트 순서입니다.

```text
1. txtName.Leave      — 컨트롤 떠나기 시작
2. txtName.Validating — e.Cancel = true 시 포커스 이동 차단
3. txtName.Validated  — 검증 통과 후 후처리
4. txtEmail.Enter     — 새 컨트롤 진입
5. txtEmail.GotFocus
```

### 3. 키보드 및 마우스 이벤트 순서

```text
[키보드 입력]
KeyDown  →  KeyPress (문자 키만)  →  KeyUp

[마우스 클릭]
MouseDown  →  Click  →  MouseClick  →  MouseUp
```

## C. .NET Framework → .NET 8/9 마이그레이션 체크리스트

기존 .NET Framework 4.x WinForms 프로젝트를 .NET 8/9으로 이전할 때는 다음 순서로 점검하세요.

### 1. 사전 분석

- [ ] 현재 사용 중인 NuGet 패키지가 .NET 8/9(`net8.0-windows` / `net9.0-windows`)을 지원하는지 확인합니다.
- [ ] COM 참조(Office Interop 등)나 32비트 전용 네이티브 DLL(`x86`) 의존 여부를 파악합니다.
- [ ] `try-catch`로 감싸지 않은 `System.Web`, `System.Runtime.Remoting`, `BinaryFormatter` 사용처를 검색합니다.

### 2. 프로젝트 파일 변환

- [ ] 구형 `.csproj`를 SDK 스타일 `.csproj`로 변환합니다(`upgrade-assistant` 도구 활용 권장).
- [ ] `<TargetFramework>net8.0-windows</TargetFramework>` 및 `<UseWindowsForms>true</UseWindowsForms>`를 지정합니다.
- [ ] `Properties\AssemblyInfo.cs`의 버전·회사 정보는 `.csproj` 속성으로 이관하고 중복 정의를 제거합니다.

### 3. 코드 및 동작 변경점 대응

- [ ] `Program.cs`에 `ApplicationConfiguration.Initialize();`를 추가합니다(High DPI 기본값 PerMonitorV2/SystemAware 및 기본 폰트 `Segoe UI` 설정 포함).
- [ ] `App.config`의 `<appSettings>`와 `Properties.Settings` 대신 `appsettings.json` 또는 `System.Text.Json` 기반 설정 저장을 검토합니다.
- [ ] .NET 8/9에서 기본적으로 비활성화·제거된 **`BinaryFormatter`** 사용 코드를 `System.Text.Json`으로 교체합니다.
- [ ] `DataGridView`나 커스텀 컨트롤에서 DPI 변경(100% → 125% → 150%) 시 폰트 크기, 열 너비, 아이콘 깨짐이 없는지 확인합니다.
- [ ] 기본 폰트 변경(`Microsoft Sans Serif` 8.25pt → `Segoe UI` 9pt)으로 인해 기존 폼의 레이아웃이 좁아지지 않았는지 점검합니다. 필요 시 `Application.SetDefaultFont()`로 조정할 수 있습니다.

### 4. 테스트 및 배포 검증

- [ ] `dotnet build -c Release` 경고 및 오류를 모두 확인합니다.
- [ ] `dotnet publish`로 프레임워크 종속 또는 자체 포함(`--self-contained`) 배포 결과를 생성합니다.
- [ ] **WinForms에서는 `PublishTrimmed`를 사용하지 않습니다.**
- [ ] 깨끗한 Windows 환경(또는 Windows Sandbox)에서 실행, 파일 저장, 인쇄, 트레이 아이콘, 종료 시 예외 로깅을 최종 검증합니다.

## D. 자주 쓰는 `dotnet` CLI 명령 요약

```text
# 새 WinForms 프로젝트 생성
dotnet new winforms -n MyWinFormsApp

# Debug 빌드 및 실행
dotnet build
dotnet run

# xUnit 단위 테스트 실행
dotnet test

# 자체 포함 단일 파일 배포 (Windows x64)
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true
```

## E. 핵심 네임스페이스 빠른 색인

| 네임스페이스 | 포함 기능 |
| :--- | :--- |
| `System.Windows.Forms` | `Form`, 컨트롤, 이벤트, 대화상자, `Application`, `NotifyIcon` |
| `System.Drawing` | `Color`, `Point`, `Size`, `Rectangle`, `Font`, `Graphics`, `Pen`, `Brush` |
| `System.ComponentModel` | `BindingList<T>`, `CancelEventArgs`, `DesignerSerializationVisibility` |
| `System.Text.Json` | JSON 직렬화/역직렬화(`JsonSerializer`, `JsonSerializerOptions`) |
| `System.IO` | `File`, `Directory`, `Path`, `StreamReader`, `StreamWriter` |
| `System.Diagnostics` | `Debug`, `Trace`, `Process`, `Stopwatch` |

## F. 표준 대화상자 빠른 참조

| 대화상자 | 용도 | 주요 속성 | 반환값 확인 |
| :--- | :--- | :--- | :--- |
| `MessageBox` | 알림, 경고, 예/아니오 확인 | `Buttons`, `Icon`, `DefaultButton` | `DialogResult.Yes` / `OK` 등 |
| `OpenFileDialog` | 파일 열기 경로 선택 | `Title`, `Filter`, `Multiselect`, `InitialDirectory` | `ShowDialog() == DialogResult.OK` |
| `SaveFileDialog` | 파일 저장 경로 선택 | `Title`, `Filter`, `FileName`, `OverwritePrompt` | `ShowDialog() == DialogResult.OK` |
| `FolderBrowserDialog` | 폴더 선택 | `Description`, `UseDescriptionForTitle`, `SelectedPath` | `ShowDialog() == DialogResult.OK` |
| `ColorDialog` | 색상 선택 | `Color`, `FullOpen`, `AnyColor` | `ShowDialog() == DialogResult.OK` |
| `FontDialog` | 글꼴 선택 | `Font`, `ShowColor`, `AllowVectorFonts` | `ShowDialog() == DialogResult.OK` |

> **참고**: `OpenFileDialog`나 `SaveFileDialog` 같은 공통 대화상자는 비관리형 리소스를 사용하므로 반드시 `using var dialog = new OpenFileDialog();`로 감싸서 해제하세요.

## G. 자주 발생하는 WinForms 오류와 해결 방법

| 증상 / 예외 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `InvalidOperationException`: 크로스 스레드 작업 | 백그라운드 스레드에서 컨트롤 속성 직접 수정 | `BeginInvoke` / `Invoke` 또는 `IProgress<T>` 사용 |
| `ObjectDisposedException` | 이미 닫힌 폼이나 해제된 컨트롤·GDI 개체 접근 | `IsDisposed` 확인, 이벤트 구독 해제, 비동기 취소(`CancellationToken`) |
| `ExternalException` / 화면 검은색 깜빡임 | `Pen`, `Brush`, `Bitmap`, `Font` GDI 핸들 누수 | 모든 GDI 개체를 `using` 블록으로 즉시 해제 |
| `UnauthorizedAccessException` | `Program Files` 폴더에 설정·로그 파일 쓰기 | `Environment.SpecialFolder.LocalApplicationData` 사용 |
| `DataGridView` 화면 깜빡임·스크롤 지연 | 대량 행 갱신 시 매번 다시 그림 | `DoubleBuffered` 활성화, `SuspendLayout()` / `BindingSource.RaiseListChangedEvents = false` 활용 |
| 트레이 아이콘이 종료 후에도 남아 있음 | 폼 종료 시 `NotifyIcon.Visible = false` 미호출 | `FormClosed` / `FormClosing`에서 `Visible = false` 후 `Dispose()` |
| 모달 폼에서 `DialogResult`가 즉시 닫힘 | 버튼의 `DialogResult`가 설정되어 유효성 검사 무시 | `AcceptButton`과 `FormClosing` 또는 `Validating`에서 검증 후 취소 |
| 단일 파일 배포 시 런타임 오류 | WinForms에 `PublishTrimmed=true` 활성화 | `.csproj`에서 트리밍 옵션을 제거하거나 `false`로 설정 |

## H. High DPI 및 반응형 레이아웃 빠른 점검표

- [ ] `Program.cs`에 `ApplicationConfiguration.Initialize();`가 포함되어 있는가?
- [ ] `Form`과 `UserControl`의 `AutoScaleMode`가 일관되게 설정되어 있는가(권장: `Font` 또는 `Dpi`)?
- [ ] 절대 좌표(`Location`)와 고정 크기(`Size`) 대신 `TableLayoutPanel`, `FlowLayoutPanel`, `SplitContainer`, `Anchor`, `Dock`을 사용했는가?
- [ ] `Button`, `Label`의 `AutoSize = true` 또는 충분한 여백을 두어 125%/150% 배율이나 다국어 번역 시 텍스트가 잘리지 않는가?
- [ ] 아이콘 리소스는 고해상도 이미지 또는 `ImageList` 배율 대응을 적용했는가?
- [ ] 실행 전 Windows 디스플레이 배율을 125%, 150%로 바꿔 실제 화면을 확인했는가?

---

📖 [◀ 이전: 18장. 실전 프로젝트: 고객·메모 관리 앱](ch18-실전프로젝트고객메모관리앱.md) | [목차](00-목차.md)
