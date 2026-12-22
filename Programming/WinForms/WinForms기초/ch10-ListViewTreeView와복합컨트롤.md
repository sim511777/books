# 10장. ListView, TreeView와 복합 컨트롤

📖 [◀ 이전: 9장. DataGridView와 데이터 바인딩](ch09-DataGridView와데이터바인딩.md) | [목차](00-목차.md) | [다음: 11장. UserControl과 커스텀 컨트롤 ▶](ch11-UserControl과커스텀컨트롤.md)

---

모든 데이터가 평평한 표(`DataGridView`)에 잘 맞는 것은 아닙니다. Windows 파일 탐색기처럼 **왼쪽에는 폴더 계층(`TreeView`)을, 오른쪽에는 아이콘·세부 정보 보기(`ListView`)를** 나란히 배치해야 하는 화면은 데스크톱 앱에서 매우 익숙한 패턴입니다. 설정 화면, 부서/조직도 관리, 로그 뷰어, 파일 동기화 도구 등에서도 이 두 컨트롤은 자주 짝을 이뤄 사용됩니다.

이 장에서는 계층적 데이터를 표현하는 `TreeView`와 지연 로딩(Lazy Loading) 패턴, 다양한 보기 모드와 `ImageList`·다중 선택·그룹화를 지원하는 `ListView`, 그리고 수만 건 이상의 데이터를 끊김 없이 보여 주는 `VirtualMode`를 실습합니다.

---

## 10.1 언제 `DataGridView`, `ListView`, `TreeView`를 선택할까

세 컨트롤은 모두 여러 항목을 보여 주지만 목적과 강점이 뚜렷하게 다릅니다.

| 컨트롤 | 데이터 구조 | 강점 | 한계 |
| --- | --- | --- | --- |
| `DataGridView` | 평면 행/열 테이블 | 인라인 편집, 데이터 바인딩, 컬럼 타입 다양성 | 계층(트리) 표현 불가, 아이콘 뷰 미지원 |
| `ListView` | 평면 항목(그룹 가능) | `LargeIcon`/`Tile`/`Details` 전환, 체크박스·그룹·가상 모드 | 인라인 셀 편집 제한, 기본 데이터 바인딩 미지원 |
| `TreeView` | 계층(부모-자식) | 직관적인 트리 탐색, 확장/축소 이벤트, 드래그 앤 드롭 | 다중 컬럼 표 표현 불가 |

요약하면 **셀 단위 편집과 데이터 바인딩이 핵심이면 `DataGridView`**, **탐색기형 목록·다중 보기 모드·그룹 표시가 핵심이면 `ListView`**, **폴더·분류·메뉴 같은 트리 구조가 핵심이면 `TreeView`**를 선택하는 것이 정석입니다.

---

## 10.2 `TreeView`와 계층 데이터 지연 로딩

`TreeView`는 `TreeNode` 객체의 컬렉션(`Nodes`)으로 트리를 구성합니다. 가장 흔한 실수는 앱을 시작할 때 드라이브의 모든 폴더와 하위 폴더를 한 번에 끝까지 읽어서 `TreeNode`를 생성하는 것입니다. 이렇게 하면 UI가 수 초~수 분 동안 멈추고 메모리도 낭비됩니다.

실무에서는 **현재 보이는 노드만 채우고, 하위 항목이 있을 가능성이 있는 노드에 더미(Dummy) 자식 노드를 하나 넣어 둔 뒤, 사용자가 `+` 버튼을 눌러 확장할 때(`BeforeExpand`) 실제 자식을 읽는 지연 로딩** 패턴을 사용합니다.

```csharp
namespace ExplorerSample;

public partial class ExplorerForm : Form
{
    private const string DummyNodeKey = "__DUMMY__";

    public ExplorerForm()
    {
        InitializeComponent();
        SetupImageLists();
        InitializeTreeView();
        InitializeListView();
    }

    private void InitializeTreeView()
    {
        tvFolders.HideSelection = false;
        tvFolders.ShowLines = true;
        tvFolders.ShowPlusMinus = true;
        tvFolders.ImageList = _smallIcons;
        tvFolders.BeforeExpand += TvFolders_BeforeExpand;
        tvFolders.AfterSelect += TvFolders_AfterSelect;

        tvFolders.BeginUpdate();
        try
        {
            tvFolders.Nodes.Clear();
            foreach (DriveInfo drive in DriveInfo.GetDrives().Where(d => d.IsReady))
            {
                TreeNode driveNode = new(drive.Name)
                {
                    Tag = drive.RootDirectory.FullName,
                    ImageKey = "drive",
                    SelectedImageKey = "drive"
                };
                driveNode.Nodes.Add(new TreeNode("로딩 중...") { Name = DummyNodeKey });
                tvFolders.Nodes.Add(driveNode);
            }
        }
        finally
        {
            tvFolders.EndUpdate();
        }
    }

    private void TvFolders_BeforeExpand(object? sender, TreeViewCancelEventArgs e)
    {
        if (e.Node is null || e.Node.Nodes.Count != 1 || e.Node.Nodes[0].Name != DummyNodeKey)
        {
            return;
        }

        if (e.Node.Tag is not string path)
        {
            return;
        }

        e.Node.Nodes.Clear();
        tvFolders.BeginUpdate();
        try
        {
            foreach (string dir in Directory.EnumerateDirectories(path))
            {
                DirectoryInfo info = new(dir);
                TreeNode child = new(info.Name)
                {
                    Tag = info.FullName,
                    ImageKey = "folder",
                    SelectedImageKey = "folderOpen"
                };

                if (HasSubDirectories(info.FullName))
                {
                    child.Nodes.Add(new TreeNode("로딩 중...") { Name = DummyNodeKey });
                }

                e.Node.Nodes.Add(child);
            }
        }
        catch (UnauthorizedAccessException)
        {
            // 권한이 없는 시스템 폴더는 조용히 건너뜁니다.
        }
        catch (IOException)
        {
            // 네트워크 드라이브 연결 해제 등 일시적 I/O 오류 방어
        }
        finally
        {
            tvFolders.EndUpdate();
        }
    }

    private static bool HasSubDirectories(string path)
    {
        try
        {
            return Directory.EnumerateDirectories(path).Any();
        }
        catch
        {
            return false;
        }
    }
}
```

코드의 핵심 포인트를 짚어 보겠습니다.

- **`BeginUpdate()` / `EndUpdate()`**: 여러 노드를 추가할 때 반드시 `try`/`finally`로 감싸세요. 중간에 예외가 발생해도 화면 갱신이 멈춘 채로 남지 않습니다.
- **`Tag` 프로퍼티 활용**: 노드 표시 텍스트(`Text`)와 실제 경로(`Tag`)를 분리하면, 표시 이름을 바꾸더라도 원본 식별자를 잃어버리지 않습니다.
- **`HideSelection = false`**: 사용자가 오른쪽 `ListView`를 클릭해도 왼쪽 `TreeView`의 현재 선택된 폴더가 계속 강조 표시됩니다.

---

## 10.3 `ImageList` 구성과 `ListView` 다중 보기 모드

`ImageList`는 `TreeView`와 `ListView`에서 아이콘을 관리하는 컴포넌트입니다. High DPI 환경에서는 비트맵 크기를 적절히 설정하고 `ColorDepth = ColorDepth.Depth32Bit`를 지정해 알파 채널(투명도)이 깨지지 않도록 합니다.

```csharp
private readonly ImageList _smallIcons = new();
private readonly ImageList _largeIcons = new();

private void SetupImageLists()
{
    _smallIcons.ImageSize = new Size(16, 16);
    _smallIcons.ColorDepth = ColorDepth.Depth32Bit;

    _largeIcons.ImageSize = new Size(32, 32);
    _largeIcons.ColorDepth = ColorDepth.Depth32Bit;

    // 실제로는 프로젝트 리소스나 SVG 래스터화 결과를 넣습니다.
    _smallIcons.Images.Add("drive", SystemIcons.Information.ToBitmap());
    _smallIcons.Images.Add("folder", SystemIcons.Shield.ToBitmap());
    _smallIcons.Images.Add("folderOpen", SystemIcons.Application.ToBitmap());
    _smallIcons.Images.Add("file", SystemIcons.WinLogo.ToBitmap());

    _largeIcons.Images.Add("folder", SystemIcons.Shield.ToBitmap());
    _largeIcons.Images.Add("file", SystemIcons.WinLogo.ToBitmap());
}
```

> **주의**: `Form`이 닫힐 때 코드로 직접 생성한 `ImageList`는 `components`에 등록되어 있지 않으므로, `Dispose(bool disposing)`에서 함께 해제하거나 `components.Add(_smallIcons)`로 관리해 GDI 핸들 누수를 막아야 합니다.

### `ListView` 초기화와 `Details` / `LargeIcon` 전환

`ListView`의 `View` 속성을 바꾸는 것만으로 파일 목록을 표(`Details`), 큰 아이콘(`LargeIcon`), 작은 아이콘(`SmallIcon`), 목록(`List`), 타일(`Tile`) 형태로 자유롭게 전환할 수 있습니다.

```csharp
private void InitializeListView()
{
    lvFiles.View = View.Details;
    lvFiles.FullRowSelect = true;
    lvFiles.GridLines = false;
    lvFiles.MultiSelect = true;
    lvFiles.HideSelection = false;
    lvFiles.SmallImageList = _smallIcons;
    lvFiles.LargeImageList = _largeIcons;

    lvFiles.Columns.Add("이름", 240);
    lvFiles.Columns.Add("유형", 90);
    lvFiles.Columns.Add("크기", 100, HorizontalAlignment.Right);
    lvFiles.Columns.Add("수정 날짜", 150);

    lvFiles.SelectedIndexChanged += LvFiles_SelectedIndexChanged;
    lvFiles.ItemActivate += LvFiles_ItemActivate;
}

private void TvFolders_AfterSelect(object? sender, TreeViewEventArgs e)
{
    if (e.Node?.Tag is string path)
    {
        LoadFolderContents(path);
    }
}

private void LoadFolderContents(string path)
{
    lvFiles.BeginUpdate();
    try
    {
        lvFiles.Items.Clear();
        lvFiles.Groups.Clear();

        ListViewGroup folderGroup = new("folders", "폴더");
        ListViewGroup fileGroup = new("files", "파일");
        lvFiles.Groups.Add(folderGroup);
        lvFiles.Groups.Add(fileGroup);

        DirectoryInfo dirInfo = new(path);

        foreach (DirectoryInfo subDir in dirInfo.EnumerateDirectories())
        {
            ListViewItem item = new(subDir.Name, "folder", folderGroup)
            {
                Tag = subDir.FullName
            };
            item.SubItems.Add("폴더");
            item.SubItems.Add(string.Empty);
            item.SubItems.Add(subDir.LastWriteTime.ToString("yyyy-MM-dd HH:mm"));
            lvFiles.Items.Add(item);
        }

        foreach (FileInfo file in dirInfo.EnumerateFiles())
        {
            ListViewItem item = new(file.Name, "file", fileGroup)
            {
                Tag = file.FullName
            };
            item.SubItems.Add(string.IsNullOrEmpty(file.Extension) ? "파일" : $"{file.Extension} 파일");
            item.SubItems.Add(FormatFileSize(file.Length));
            item.SubItems.Add(file.LastWriteTime.ToString("yyyy-MM-dd HH:mm"));
            lvFiles.Items.Add(item);
        }
    }
    catch (UnauthorizedAccessException)
    {
        lblStatus.Text = "이 폴더에 접근할 권한이 없습니다.";
    }
    finally
    {
        lvFiles.EndUpdate();
    }
}

private static string FormatFileSize(long bytes) => bytes switch
{
    < 1024 => $"{bytes} B",
    < 1024 * 1024 => $"{bytes / 1024.0:F1} KB",
    _ => $"{bytes / (1024.0 * 1024.0):F2} MB"
};
```

다중 선택(`MultiSelect = true`)이 켜져 있을 때 선택된 항목들은 `lvFiles.SelectedItems`로 순회합니다. 더블 클릭 또는 Enter 키 처리는 `DoubleClick` 대신 `ItemActivate` 이벤트를 쓰면 키보드 접근성까지 자동으로 지원됩니다.

```csharp
private void LvFiles_SelectedIndexChanged(object? sender, EventArgs e)
{
    int count = lvFiles.SelectedItems.Count;
    lblStatus.Text = count == 0 ? "선택된 항목 없음" : $"{count}개 항목 선택됨";
}

private void LvFiles_ItemActivate(object? sender, EventArgs e)
{
    if (lvFiles.SelectedItems.Count == 0)
    {
        return;
    }

    if (lvFiles.SelectedItems[0].Tag is string path && Directory.Exists(path))
    {
        LoadFolderContents(path);
    }
}
```

---

## 10.4 대용량 데이터를 위한 `VirtualMode`

일반 모드에서 `ListView`에 50,000개의 `ListViewItem`을 추가하면 메모리 사용량이 급증하고 추가하는 데만 수 초가 걸립니다. 이럴 때 `VirtualMode = true`를 설정하면 WinForms가 **현재 화면에 보이는 영역의 항목만** `RetrieveVirtualItem` 이벤트로 요청합니다.

```csharp
public sealed record LogEntry(DateTime Timestamp, string Level, string Message);

public partial class VirtualLogForm : Form
{
    private readonly List<LogEntry> _logs = new();

    public VirtualLogForm()
    {
        InitializeComponent();
        SetupVirtualListView();
        GenerateSampleLogs(100_000);
    }

    private void SetupVirtualListView()
    {
        lvLogs.View = View.Details;
        lvLogs.FullRowSelect = true;
        lvLogs.VirtualMode = true;

        lvLogs.Columns.Add("시각", 160);
        lvLogs.Columns.Add("수준", 70);
        lvLogs.Columns.Add("메시지", 480);

        lvLogs.RetrieveVirtualItem += LvLogs_RetrieveVirtualItem;
    }

    private void GenerateSampleLogs(int count)
    {
        string[] levels = ["INFO", "WARN", "ERROR"];
        DateTime start = DateTime.Now.AddMinutes(-count);

        for (int i = 0; i < count; i++)
        {
            _logs.Add(new LogEntry(
                start.AddSeconds(i),
                levels[i % levels.Length],
                $"작업 #{i + 1:N0} 처리 상태 로그 메시지입니다."));
        }

        // VirtualListSize를 설정하는 순간 화면이 즉시 100,000건 스크롤을 준비합니다.
        lvLogs.VirtualListSize = _logs.Count;
    }

    private void LvLogs_RetrieveVirtualItem(object? sender, RetrieveVirtualItemEventArgs e)
    {
        LogEntry entry = _logs[e.ItemIndex];

        ListViewItem item = new(entry.Timestamp.ToString("yyyy-MM-dd HH:mm:ss"));
        item.SubItems.Add(entry.Level);
        item.SubItems.Add(entry.Message);

        if (entry.Level == "ERROR")
        {
            item.ForeColor = Color.Firebrick;
        }
        else if (entry.Level == "WARN")
        {
            item.ForeColor = Color.DarkOrange;
        }

        e.Item = item;
    }
}
```

100,000건의 로그라도 `VirtualListSize`만 지정하면 수 밀리초 안에 화면이 열립니다. 다만 `VirtualMode = true`에서는 `Items`, `SelectedItems` 대신 `SelectedIndices`를 사용해야 한다는 제약이 있습니다.

| 기능 | 일반 모드 | `VirtualMode = true` |
| --- | --- | --- |
| 항목 추가 방식 | `Items.Add(...)` | `VirtualListSize` 설정 + `RetrieveVirtualItem` |
| 선택 항목 조회 | `SelectedItems` | `SelectedIndices` (인덱스로 원본 리스트 조회) |
| 그룹(`Groups`) | 지원 | 미지원 |
| 체크박스(`CheckBoxes`) | 기본 지원 | 직접 상태 관리 필요 |

> **팁**: 스크롤 성능을 더 끌어올리려면 `CacheVirtualItems` 이벤트를 구독해 `e.StartIndex ~ e.EndIndex` 범위의 `ListViewItem` 배열을 미리 캐싱해 두세요. 빠르게 위아래로 스크롤할 때 객체 할당 횟수를 크게 줄일 수 있습니다.

---

## 10.5 `SplitContainer`로 복합 화면 구성하기

실무에서 `TreeView`와 `ListView`를 조합할 때는 5장에서 배운 `SplitContainer`를 `DockStyle.Fill`로 배치해 사용자가 좌우 너비를 자유롭게 조절하게 만듭니다. 이때 주의할 점은 `SplitterDistance`가 폼 생성 시점보다 너무 크거나 작아 `InvalidOperationException`이 발생하지 않도록 `Panel1MinSize`, `Panel2MinSize`를 적절히 설정하는 것입니다.

- `Panel1` (`TreeView`): `Dock = DockStyle.Fill`, `MinimumSize` 대신 `splitMain.Panel1MinSize = 180` 지정
- `Panel2` (`ListView`): `Dock = DockStyle.Fill`, `splitMain.Panel2MinSize = 300` 지정
- 상단 `ToolStrip`에는 보기 모드 전환 버튼(`Details`, `LargeIcon`, `Tile`)과 상위 폴더 이동 버튼을 배치

이렇게 하면 별도의 커스텀 레이아웃 코드 없이도 Windows 탐색기와 유사한 직관적인 복합 화면이 완성됩니다.

---

## 요약

- 계층 구조는 `TreeView`, 다양한 보기 모드와 그룹 목록은 `ListView`, 셀 편집·데이터 바인딩 중심 표는 `DataGridView`가 적합합니다.
- `TreeView`는 더미 노드와 `BeforeExpand` 이벤트를 활용한 지연 로딩으로 초기화 성능을 보호합니다.
- 대량 항목을 `TreeView`/`ListView`에 채울 때는 반드시 `BeginUpdate()`와 `EndUpdate()`를 `try`/`finally`로 감쌉니다.
- `ImageList`는 `Depth32Bit`로 구성하고, 직접 생성했다면 `Dispose`를 잊지 않습니다.
- 수만 건 이상의 읽기 전용 목록에는 `ListView.VirtualMode = true`와 `RetrieveVirtualItem`을 적용하며, 선택 상태는 `SelectedIndices`로 조회합니다.

## 연습문제

1. `DataGridView`, `ListView`, `TreeView` 중 각각 어떤 업무 화면에 가장 적합한지 예시를 하나씩 들어 비교해 보세요.
2. 본문의 `ExplorerForm`에 `ToolStripComboBox`를 추가해 `Details`, `LargeIcon`, `SmallIcon`, `List`, `Tile` 보기 모드를 실시간으로 전환하는 기능을 구현해 보세요.
3. `TreeView`에서 지연 로딩을 사용할 때 `try`/`finally` 블록 안에 `EndUpdate()`를 두지 않으면 어떤 문제가 발생할 수 있는지 설명해 보세요.
4. `VirtualLogForm`에 수준 필터(`전체`, `INFO`, `WARN`, `ERROR`)를 추가해 필터링된 목록을 `VirtualListSize`로 다시 반영하도록 확장해 보세요.
5. `VirtualMode = true`인 `ListView`에서 사용자가 선택한 여러 행(`SelectedIndices`)의 로그 메시지를 클립보드(`Clipboard.SetText`)로 복사하는 버튼을 추가해 보세요.

---

📖 [◀ 이전: 9장. DataGridView와 데이터 바인딩](ch09-DataGridView와데이터바인딩.md) | [목차](00-목차.md) | [다음: 11장. UserControl과 커스텀 컨트롤 ▶](ch11-UserControl과커스텀컨트롤.md)
