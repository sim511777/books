# 5장. 레이아웃 컨테이너와 Anchor·Dock

📖 [◀ 이전: 4장. 기본 컨트롤과 이벤트 처리](ch04-기본컨트롤과이벤트처리.md) | [목차](00-목차.md) | [다음: 6장. High DPI와 반응형 창 설계 ▶](ch06-HighDPI와반응형창설계.md)

---

4장까지 기본 컨트롤을 폼 위에 배치하고 이벤트를 연결해 보았습니다. 하지만 실제 업무 애플리케이션은 개발자의 모니터에서만 실행되지 않습니다. 사용자는 창을 최대화하거나, 가로 폭을 좁히거나, 듀얼 모니터의 다른 해상도로 옮겨 사용합니다. 컨트롤의 `Location`과 `Size`를 픽셀 좌표로만 고정해 두면 창 크기가 바뀌는 순간 여백이 텅 비거나 버튼이 잘려 나갑니다.

이번 장에서는 WinForms에서 절대 좌표를 벗어나는 핵심 메커니즘인 `Anchor`와 `Dock`을 살펴보고, 실무 화면의 뼈대를 이루는 `TableLayoutPanel`, `FlowLayoutPanel`, `SplitContainer`, `TabControl`의 조합 패턴을 체계적으로 익힙니다.

![WinForms 핵심 레이아웃 컨테이너 비교](images/ch05-layout-containers.svg)

위 그림처럼 WinForms 레이아웃은 크게 **가장자리 채우기(`Dock`)**, **행·열 격자(`TableLayoutPanel`)**, **순차 흐름 배치(`FlowLayoutPanel`)** 세 축으로 이해하면 대부분의 업무 화면을 깔끔하게 설계할 수 있습니다.

---

## 5.1 절대 좌표 배치가 실패하는 이유

Visual Studio 디자이너에서 컨트롤을 드래그해 놓으면 기본적으로 `Location = new Point(120, 48)`처럼 고정 좌표가 기록됩니다. 이 방식은 다음과 같은 상황에서 즉시 문제를 일으킵니다.

- 사용자가 창을 키우면 `TextBox`나 목록 영역이 함께 늘어나지 않고 오른쪽·아래쪽이 회색 빈 공간으로 남습니다.
- 사용자가 창을 줄이면 오른쪽 끝의 [저장], [취소] 버튼이 화면 밖으로 잘립니다.
- 고해상도(DPI 125%~200%) 모니터나 다국어 번역으로 라벨 텍스트 길이가 달라지면 옆 컨트롤과 겹칩니다.

따라서 WinForms 레이아웃의 기본 원칙은 **"컨트롤의 위치와 크기를 직접 계산하지 않고, 부모 컨테이너에 규칙을 위임한다"**는 것입니다.

---

## 5.2 Anchor와 Dock의 원리

### Anchor: 부모 가장자리와의 거리 유지

`Anchor`는 컨트롤의 각 변(상, 하, 좌, 우)을 부모 컨테이너의 같은 변에 고정하여 **거리(여백)를 일정하게 유지**하는 속성입니다. 기본값은 `AnchorStyles.Top | AnchorStyles.Left`입니다.

| `Anchor` 조합 | 창 크기 변경 시 동작 | 대표적인 사용처 |
| --- | --- | --- |
| `Top \| Left` (기본) | 좌상단 고정, 크기 불변 | 라벨, 고정 크기 아이콘 |
| `Top \| Right` | 우상단 고정, 창이 넓어지면 오른쪽으로 이동 | 우측 상단 [검색], [닫기] 버튼 |
| `Bottom \| Right` | 우하단 고정 | 대화상자의 [확인], [취소] 버튼 |
| `Top \| Left \| Right` | 좌우로 늘어남, 높이 고정 | 한 줄 입력 `TextBox`, 검색 바 |
| `Top \| Bottom \| Left \| Right` | 상하좌우 모두 늘어남 | 메모 입력창, `DataGridView`, `ListView` |

다음 예제는 창을 어떻게 늘리고 줄여도 검색 입력창은 가로로 늘어나고, 결과 목록은 전체 공간을 채우며, 하단 버튼은 항상 우하단에 고정되는 코드입니다.

```csharp
using System.Windows.Forms;

public sealed class AnchorDemoForm : Form
{
    public AnchorDemoForm()
    {
        Text = "Anchor 레이아웃 예제";
        ClientSize = new Size(520, 340);
        MinimumSize = new Size(360, 240);

        var keywordLabel = new Label
        {
            Text = "검색어:",
            AutoSize = true,
            Location = new Point(16, 20),
            Anchor = AnchorStyles.Top | AnchorStyles.Left
        };

        var keywordBox = new TextBox
        {
            Location = new Point(76, 16),
            Size = new Size(340, 25),
            Anchor = AnchorStyles.Top | AnchorStyles.Left | AnchorStyles.Right
        };

        var searchButton = new Button
        {
            Text = "검색",
            Location = new Point(426, 14),
            Size = new Size(78, 29),
            Anchor = AnchorStyles.Top | AnchorStyles.Right
        };

        var resultList = new ListBox
        {
            Location = new Point(16, 54),
            Size = new Size(488, 230),
            Anchor = AnchorStyles.Top | AnchorStyles.Bottom
                   | AnchorStyles.Left | AnchorStyles.Right
        };

        var closeButton = new Button
        {
            Text = "닫기",
            Location = new Point(426, 296),
            Size = new Size(78, 29),
            Anchor = AnchorStyles.Bottom | AnchorStyles.Right
        };
        closeButton.Click += (_, _) => Close();

        Controls.AddRange([keywordLabel, keywordBox, searchButton, resultList, closeButton]);
    }
}
```

> **참고**: `MinimumSize`를 지정해 두면 사용자가 창을 너무 작게 줄여 컨트롤들이 겹치는 현상을 예방할 수 있습니다.

### Dock: 부모 영역의 한쪽 면에 붙이기

`Dock`은 컨트롤을 부모 컨테이너의 특정 면(`Top`, `Bottom`, `Left`, `Right`)에 빈틈없이 붙이거나, 남은 공간 전체(`Fill`)를 차지하게 합니다. `Dock`을 사용하면 `Location`과 반대쪽 방향의 크기가 컨테이너에 의해 자동 결정됩니다.

| `DockStyle` 값 | 배치 동작 |
| --- | --- |
| `None` (기본) | 도킹하지 않고 `Location`/`Size`/`Anchor`를 따름 |
| `Top` / `Bottom` | 부모의 상단·하단에 가로 전체 폭으로 부착 |
| `Left` / `Right` | 부모의 좌측·우측에 세로 전체 높이로 부착 |
| `Fill` | 다른 도킹 컨트롤이 차지하고 남은 영역을 전부 채움 |

### Dock에서 반드시 알아야 할 Z-order 규칙

`Dock`을 여러 개 함께 쓸 때 초보자가 가장 자주 겪는 함정이 **도킹 우선순위(Z-order)**입니다. WinForms는 **`Controls` 컬렉션의 뒤쪽 인덱스(먼저 추가한 컨트롤이 아니라, 더 뒤쪽/아래쪽 레이어에 있는 컨트롤)부터 바깥쪽 가장자리를 먼저 할당**합니다.

코드로 `Controls.Add(...)`를 호출할 때는 순서가 직관적이지 않을 수 있습니다.

```csharp
// 올바른 Z-order: Fill 컨트롤을 가장 먼저 Add(앞쪽 인덱스, 최후 계산)하거나
// 명시적으로 BringToFront()를 호출합니다.
var topHeader = new Panel { Dock = DockStyle.Top, Height = 48, BackColor = Color.SteelBlue };
var leftNav = new Panel { Dock = DockStyle.Left, Width = 160, BackColor = Color.Gainsboro };
var bottomBar = new Panel { Dock = DockStyle.Bottom, Height = 28, BackColor = Color.WhiteSmoke };
var content = new Panel { Dock = DockStyle.Fill, BackColor = Color.White };

Controls.Add(content);   // 가장 안쪽(마지막에 남은 공간 차지)
Controls.Add(leftNav);   // 그다음 좌측
Controls.Add(bottomBar); // 그다음 하단
Controls.Add(topHeader); // 가장 바깥쪽 상단(전체 폭 차지)
```

위 코드에서 `topHeader`는 마지막에 추가되었기 때문에 가장 바깥쪽 영역인 상단 전체 폭을 차지합니다. 반대로 `content`를 마지막에 추가하면 `content`가 전체 영역을 먼저 잡아 버려 `leftNav`나 `topHeader` 위로 겹쳐 보이게 됩니다. 코드가 헷갈릴 때는 컨트롤을 모두 추가한 뒤 `content.BringToFront();`를 호출해 의도를 명확히 드러내는 것이 안전합니다.

### Margin과 Padding의 차이

WinForms의 모든 컨테이너와 컨트롤은 여백을 두 속성으로 구분합니다.

- **`Padding`**: 컨테이너 **안쪽** 여백입니다. 자식 컨트롤들이 컨테이너 테두리에서 얼마나 떨어져 배치될지 결정합니다.
- **`Margin`**: 컨트롤 **바깥쪽** 여백입니다. `TableLayoutPanel`, `FlowLayoutPanel` 같은 레이아웃 컨테이너 안에서 이웃 컨트롤과의 간격을 조절합니다.

---

## 5.3 TableLayoutPanel: 격자 기반 입력 폼의 정석

실무에서 가장 자주 만드는 화면은 "라벨 - 입력 컨트롤"이 여러 줄로 정렬된 입력 폼입니다. `TableLayoutPanel`은 HTML 테이블이나 CSS Grid처럼 행과 열을 정의하고 각 셀에 컨트롤을 하나씩 배치하는 컨테이너입니다.

### SizeType 이해하기

행(`RowStyle`)과 열(`ColumnStyle`)의 크기는 세 가지 `SizeType`으로 지정합니다.

| `SizeType` | 의미 | 적합한 사용처 |
| --- | --- | --- |
| `Absolute` | 고정 픽셀 크기 | 고정 너비 버튼 열, 구분 여백 행 |
| `Percent` | 남은 공간의 비율(%)로 분배 | 창 크기에 따라 늘어나는 입력 열, 본문 행 |
| `AutoSize` | 자식 컨트롤의 실제 크기에 맞춤 | 다국어 대응 라벨 열, 높이 고정 행 |

실무에서는 **라벨 열은 `AutoSize`**, **입력 열은 `Percent(100F)`**, **일반 입력 행은 `AutoSize`**, **여러 줄 메모나 목록 행은 `Percent(100F)`**로 조합하는 것이 가장 안정적입니다.

### 실전 예제: 고객 등록 폼

다음 코드는 2열 격자에 이름, 이메일, 메모(여러 줄 확장), 하단 버튼 바를 배치한 예제입니다.

```csharp
using System.Windows.Forms;

public sealed class CustomerForm : Form
{
    private readonly TextBox _nameBox = new() { Dock = DockStyle.Fill, Margin = new Padding(4) };
    private readonly TextBox _emailBox = new() { Dock = DockStyle.Fill, Margin = new Padding(4) };
    private readonly TextBox _memoBox = new()
    {
        Multiline = true,
        ScrollBars = ScrollBars.Vertical,
        Dock = DockStyle.Fill,
        Margin = new Padding(4)
    };

    public CustomerForm()
    {
        Text = "고객 정보 등록";
        ClientSize = new Size(480, 320);
        MinimumSize = new Size(340, 260);
        StartPosition = FormStartPosition.CenterParent;

        var table = new TableLayoutPanel
        {
            Dock = DockStyle.Fill,
            Padding = new Padding(12),
            ColumnCount = 2,
            RowCount = 4
        };

        table.ColumnStyles.Add(new ColumnStyle(SizeType.AutoSize));
        table.ColumnStyles.Add(new ColumnStyle(SizeType.Percent, 100F));

        table.RowStyles.Add(new RowStyle(SizeType.AutoSize));
        table.RowStyles.Add(new RowStyle(SizeType.AutoSize));
        table.RowStyles.Add(new RowStyle(SizeType.Percent, 100F));
        table.RowStyles.Add(new RowStyle(SizeType.AutoSize));

        table.Controls.Add(CreateFieldLabel("이름"), 0, 0);
        table.Controls.Add(_nameBox, 1, 0);

        table.Controls.Add(CreateFieldLabel("이메일"), 0, 1);
        table.Controls.Add(_emailBox, 1, 1);

        var memoLabel = CreateFieldLabel("메모");
        memoLabel.Anchor = AnchorStyles.Top | AnchorStyles.Left;
        memoLabel.Margin = new Padding(4, 8, 8, 4);
        table.Controls.Add(memoLabel, 0, 2);
        table.Controls.Add(_memoBox, 1, 2);

        var buttonPanel = new FlowLayoutPanel
        {
            FlowDirection = FlowDirection.RightToLeft,
            AutoSize = true,
            Dock = DockStyle.Fill,
            Margin = new Padding(0, 8, 0, 0)
        };

        var cancelButton = new Button { Text = "취소", AutoSize = true, DialogResult = DialogResult.Cancel };
        var saveButton = new Button { Text = "저장", AutoSize = true, DialogResult = DialogResult.OK };
        buttonPanel.Controls.AddRange([cancelButton, saveButton]);

        table.Controls.Add(buttonPanel, 0, 3);
        table.SetColumnSpan(buttonPanel, 2);

        Controls.Add(table);
        AcceptButton = saveButton;
        CancelButton = cancelButton;
    }

    private static Label CreateFieldLabel(string text) => new()
    {
        Text = text,
        AutoSize = true,
        Anchor = AnchorStyles.Left,
        Margin = new Padding(4, 4, 8, 4)
    };
}
```

이 코드에서 눈여겨볼 점은 두 가지입니다.

1. `table.SetColumnSpan(buttonPanel, 2)`로 하단 버튼 영역이 두 열을 합쳐 쓰도록 지정했습니다.
2. `FlowLayoutPanel`의 `FlowDirection = FlowDirection.RightToLeft` 덕분에 우측 정렬된 [취소], [저장] 버튼이 창 너비와 무관하게 깔끔하게 붙습니다. (`RightToLeft` 방향에서는 **먼저 추가한 `cancelButton`이 가장 오른쪽**에 배치된다는 점에 유의하세요.)

### TableLayoutPanel 사용 시 성능 팁

`TableLayoutPanel`에 수십 개 이상의 컨트롤을 동적으로 추가할 때는 매번 레이아웃이 재계산되어 화면이 깜빡일 수 있습니다. 이때는 `SuspendLayout()` / `ResumeLayout()` 쌍으로 감싸서 한 번에 계산하도록 합니다.

```csharp
table.SuspendLayout();
try
{
    for (int i = 0; i < 20; i++)
    {
        table.RowStyles.Add(new RowStyle(SizeType.AutoSize));
        table.Controls.Add(new Label { Text = $"항목 {i + 1}", AutoSize = true }, 0, i);
        table.Controls.Add(new TextBox { Dock = DockStyle.Fill }, 1, i);
    }
}
finally
{
    table.ResumeLayout(performLayout: true);
}
```

> **주의**: `TableLayoutPanel` 한 셀에는 원칙적으로 **하나의 컨트롤**만 들어갈 수 있습니다. 한 셀에 여러 컨트롤을 넣고 싶다면 `Panel`이나 `FlowLayoutPanel`로 한 번 감싸서 배치하세요.

---

## 5.4 FlowLayoutPanel: 동적 칩·태그·버튼 모음

`FlowLayoutPanel`은 자식 컨트롤을 지정된 방향으로 차례대로 늘어놓고, 공간이 부족하면 다음 줄(또는 다음 열)로 자동 줄바꿈하는 컨테이너입니다.

주요 속성은 다음과 같습니다.

- **`FlowDirection`**: `LeftToRight`(기본), `TopDown`, `RightToLeft`, `BottomUp`
- **`WrapContents`**: `true`(기본)이면 공간 부족 시 줄바꿈, `false`이면 한 줄 유지
- **`AutoScroll`**: `true`로 설정하면 내용이 넘칠 때 자동으로 스크롤바 표시

다음 예제는 사용자가 태그를 추가하고 클릭해서 삭제할 수 있는 동적 태그 바입니다.

```csharp
using System.Windows.Forms;

public sealed class TagBarForm : Form
{
    private readonly TextBox _inputBox = new() { Width = 180 };
    private readonly FlowLayoutPanel _tagPanel = new()
    {
        Dock = DockStyle.Fill,
        FlowDirection = FlowDirection.LeftToRight,
        WrapContents = true,
        AutoScroll = true,
        Padding = new Padding(8),
        BackColor = Color.White
    };

    public TagBarForm()
    {
        Text = "FlowLayoutPanel 태그 예제";
        ClientSize = new Size(460, 260);

        var addButton = new Button { Text = "추가", AutoSize = true };
        addButton.Click += (_, _) => AddTag(_inputBox.Text.Trim());

        var topBar = new FlowLayoutPanel
        {
            Dock = DockStyle.Top,
            AutoSize = true,
            Padding = new Padding(8),
            WrapContents = false
        };
        topBar.Controls.AddRange([_inputBox, addButton]);

        Controls.Add(_tagPanel);
        Controls.Add(topBar);

        AddTag("WinForms");
        AddTag(".NET 9");
        AddTag("Layout");
    }

    private void AddTag(string tagText)
    {
        if (string.IsNullOrWhiteSpace(tagText))
        {
            return;
        }

        var tagButton = new Button
        {
            Text = $"{tagText} ×",
            AutoSize = true,
            Margin = new Padding(0, 0, 6, 6),
            FlatStyle = FlatStyle.Flat,
            BackColor = Color.AliceBlue
        };
        tagButton.Click += (sender, _) =>
        {
            if (sender is Button btn)
            {
                _tagPanel.Controls.Remove(btn);
                btn.Dispose();
            }
        };

        _tagPanel.Controls.Add(tagButton);
        _inputBox.Clear();
        _inputBox.Focus();
    }
}
```

동적으로 제거한 컨트롤은 반드시 `Dispose()`를 호출해 Win32 핸들(GDI/USER 리소스)이 누수되지 않도록 정리해야 합니다.

---

## 5.5 SplitContainer: 사용자가 크기를 조절하는 분할 화면

파일 탐색기나 IDE처럼 좌측 트리 메뉴와 우측 상세 화면 사이의 경계를 마우스로 드래그해 조절하게 하고 싶을 때 `SplitContainer`를 사용합니다. 내부에는 `Panel1`과 `Panel2` 두 개의 패널이 들어 있으며, `Orientation` 속성으로 좌우(`Vertical`, 기본) 또는 상하(`Horizontal`) 분할을 선택합니다.

| 속성 | 설명 |
| --- | --- |
| `Orientation` | `Vertical`(좌/우 분할) 또는 `Horizontal`(상/하 분할) |
| `SplitterDistance` | `Panel1`의 픽셀 크기 |
| `FixedPanel` | 창 크기 변경 시 크기를 유지할 패널(`Panel1`, `Panel2`, `None`) |
| `Panel1MinSize` / `Panel2MinSize` | 각 패널의 최소 크기(너무 좁아지는 것 방지) |
| `SplitterWidth` | 구분선(스플리터) 두께 |

```csharp
var split = new SplitContainer
{
    Dock = DockStyle.Fill,
    Orientation = Orientation.Vertical,
    FixedPanel = FixedPanel.Panel1,
    SplitterWidth = 5,
    Panel1MinSize = 140,
    Panel2MinSize = 200
};

var navTree = new TreeView { Dock = DockStyle.Fill };
var detailBox = new TextBox { Multiline = true, Dock = DockStyle.Fill };

split.Panel1.Controls.Add(navTree);
split.Panel2.Controls.Add(detailBox);

Controls.Add(split);
// 폼에 추가해 크기가 확보된 뒤 SplitterDistance를 설정하면 예외를 피할 수 있습니다.
Load += (_, _) => split.SplitterDistance = 200;
```

> **주의**: `SplitContainer` 생성 시점에 `Width`가 아직 기본값(150px)일 때 `Panel1MinSize`나 `SplitterDistance`를 큰 값으로 설정하면 `InvalidOperationException`이 발생할 수 있습니다. `Load` 이벤트나 `Shown` 이벤트, 또는 `Dock = DockStyle.Fill`이 적용된 뒤에 `SplitterDistance`를 지정하는 것이 안전합니다.

---

## 5.6 TabControl: 복잡한 화면을 탭으로 정리하기

설정 창이나 다중 뷰 대시보드처럼 한 화면에 모든 입력 항목을 우겨넣기 어려울 때는 `TabControl`과 `TabPage`를 사용합니다. 각 `TabPage`는 독립적인 컨테이너이므로 그 안에 다시 `TableLayoutPanel`이나 `SplitContainer`를 배치할 수 있습니다.

```csharp
using System.Windows.Forms;

public sealed class SettingsTabForm : Form
{
    public SettingsTabForm()
    {
        Text = "환경 설정";
        ClientSize = new Size(520, 360);

        var tabControl = new TabControl { Dock = DockStyle.Fill, Padding = new Point(12, 6) };

        var generalPage = new TabPage("일반") { Padding = new Padding(12) };
        var autoSaveCheck = new CheckBox
        {
            Text = "시작 시 마지막 작업 복원",
            AutoSize = true,
            Location = new Point(12, 16)
        };
        generalPage.Controls.Add(autoSaveCheck);

        var networkPage = new TabPage("네트워크") { Padding = new Padding(12) };
        var table = new TableLayoutPanel { Dock = DockStyle.Top, AutoSize = true, ColumnCount = 2 };
        table.ColumnStyles.Add(new ColumnStyle(SizeType.AutoSize));
        table.ColumnStyles.Add(new ColumnStyle(SizeType.Percent, 100F));
        table.Controls.Add(new Label { Text = "서버 주소", AutoSize = true, Anchor = AnchorStyles.Left }, 0, 0);
        table.Controls.Add(new TextBox { Dock = DockStyle.Fill, Text = "https://api.example.com" }, 1, 0);
        networkPage.Controls.Add(table);

        tabControl.TabPages.AddRange([generalPage, networkPage]);

        var bottomBar = new FlowLayoutPanel
        {
            Dock = DockStyle.Bottom,
            FlowDirection = FlowDirection.RightToLeft,
            AutoSize = true,
            Padding = new Padding(8)
        };
        bottomBar.Controls.Add(new Button { Text = "닫기", AutoSize = true, DialogResult = DialogResult.Cancel });
        bottomBar.Controls.Add(new Button { Text = "적용", AutoSize = true });

        Controls.Add(tabControl);
        Controls.Add(bottomBar);
    }
}
```

### 숨은 탭 초기화 주의사항

`TabControl`은 성능 최적화를 위해 **한 번도 선택되지 않은 `TabPage` 안의 컨트롤 핸들을 지연 생성**하는 특성이 있습니다. 따라서 `Load` 이벤트에서 아직 열리지 않은 탭의 컨트롤에 `BeginInvoke`를 호출하거나 포커스를 주려 하면 예외나 무반응이 발생할 수 있습니다. 데이터 바인딩이나 UI 갱신은 `SelectedIndexChanged` 이벤트에서 지연 초기화하거나, 핸들 생성 여부를 `IsHandleCreated`로 확인하세요.

---

## 5.7 실무 레이아웃 설계 체크리스트

여러 컨테이너를 중첩해 복합 화면을 구성할 때는 다음 순서를 따르면 유지보수하기 쉽습니다.

1. 폼 최상위는 `Dock`으로 큰 구역(메뉴·툴바·상태 표시줄·본문)을 나눕니다.
2. 좌우/상하 분할이 필요하면 본문 영역에 `SplitContainer`를 둡니다.
3. 입력 폼 영역에는 `TableLayoutPanel`을 사용하고 라벨 열은 `AutoSize`, 입력 열은 `Percent(100F)`로 지정합니다.
4. 동적 버튼이나 태그 목록에는 `FlowLayoutPanel`을 사용합니다.
5. `MinimumSize`를 지정해 창을 과도하게 줄였을 때 컨트롤이 겹치지 않도록 합니다.
6. 컨테이너를 너무 깊게(5단계 이상) 중첩하면 리사이즈 시 레이아웃 계산 비용과 깜빡임이 커지므로 필요한 만큼만 사용합니다.

---

## 요약

- 절대 좌표(`Location`/`Size`) 고정 방식은 창 크기 변경과 해상도·언어 변화에 취약합니다.
- `Anchor`는 부모 가장자리와의 거리를 유지하고, `Dock`은 특정 면에 밀착하거나 남은 영역(`Fill`)을 채웁니다.
- `Dock`을 여러 개 사용할 때는 **Z-order(`Controls` 컬렉션 순서)**를 주의해야 하며, `Fill` 컨트롤이 가장 안쪽(최후 계산)에 오도록 배치합니다.
- `TableLayoutPanel`은 격자형 입력 폼의 표준 컨테이너이며, `AutoSize`·`Percent`·`Absolute` 조합과 `ColumnSpan`/`RowSpan`으로 유연한 구조를 만듭니다.
- `FlowLayoutPanel`은 동적 태그·버튼 모음을 자동 줄바꿈으로 배치할 때 적합하고, 동적으로 제거한 컨트롤은 `Dispose()`로 정리합니다.
- `SplitContainer`와 `TabControl`을 조합하면 탐색기형·설정형 복합 화면을 깔끔하게 구성할 수 있습니다.

---

## 연습문제

1. `Anchor` 속성만을 사용하여 상단 검색바(라벨 + 가로 확장 `TextBox` + [검색] 버튼), 중앙 확장 `ListView`, 우하단 [확인]/[취소] 버튼이 있는 폼을 구현하세요.
2. `Dock`을 사용해 상단 헤더(`Top`), 좌측 내비게이션(`Left`), 하단 상태 바(`Bottom`), 중앙 본문(`Fill`)을 배치할 때, `Controls.Add` 순서를 잘못 지정하면 어떤 현상이 생기는지 직접 재현하고 `BringToFront()`로 해결해 보세요.
3. 5.3절의 `CustomerForm`을 확장하여 "전화번호" 행과 "수신 동의" 체크박스 행을 추가하고, [저장] 버튼 클릭 시 입력값을 `MessageBox`로 출력해 보세요.
4. `FlowLayoutPanel`을 사용해 10개의 동적 버튼을 추가하되, 창 너비를 줄이면 자동으로 다음 줄로 넘어가고 높이가 넘치면 세로 스크롤바가 나타나도록 설정해 보세요.
5. `SplitContainer` 안에 `TreeView`(좌측)와 `TabControl`(우측)을 조합하여, 왼쪽 항목을 선택하면 오른쪽 탭 내용이 바뀌는 간단한 문서 뷰어 뼈대를 설계해 보세요.

---

📖 [◀ 이전: 4장. 기본 컨트롤과 이벤트 처리](ch04-기본컨트롤과이벤트처리.md) | [목차](00-목차.md) | [다음: 6장. High DPI와 반응형 창 설계 ▶](ch06-HighDPI와반응형창설계.md)
