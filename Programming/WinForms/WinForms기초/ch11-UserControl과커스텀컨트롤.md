# 11장. UserControl과 커스텀 컨트롤

📖 [◀ 이전: 10장. ListView, TreeView와 복합 컨트롤](ch10-ListViewTreeView와복합컨트롤.md) | [목차](00-목차.md) | [다음: 12장. GDI+ 커스텀 드로잉과 더블 버퍼링 ▶](ch12-GDI플러스커스텀드로잉.md)

---

프로젝트가 커지면 여러 폼에 똑같은 컨트롤 조합이 반복되기 시작합니다. 예를 들어 "검색어 입력창 + 검색 버튼 + 초기화 버튼" 바, "라벨 + 입력창 + 단위 + 오류 표시" 필드, 또는 "제목 + 수치 + 증감률"을 보여 주는 대시보드 KPI 카드 같은 UI 요소들입니다. 이것을 폼마다 복사해서 붙여 넣으면, 디자인이나 동작이 바뀔 때마다 모든 폼을 일일이 수정해야 합니다.

WinForms는 이러한 UI 조각을 하나의 독립된 컴포넌트로 캡슐화하는 두 가지 방법을 제공합니다. 바로 여러 기존 컨트롤을 묶어 조합하는 **`UserControl`**과, `Control` 또는 기존 컨트롤을 상속받아 외형과 동작을 직접 설계하는 **커스텀 컨트롤(Custom Control)**입니다.

이 장에서는 두 방식의 차이점과 선택 기준, 재사용 가능한 `SearchBarControl`과 `KpiCardControl` 제작 실습, 커스텀 프로퍼티와 이벤트 설계, 그리고 .NET 8/9 WinForms 디자이너에서 필수적으로 요구되는 직렬화 호환 속성(`DesignerSerializationVisibility`, `DefaultValue`, `Browsable` 등)을 다룹니다.

---

## 11.1 `UserControl` vs 커스텀 컨트롤

재사용 가능한 컨트롤을 만들기 전에 어떤 기반 클래스를 선택할지 명확히 정해야 합니다.

| 구분 | `UserControl` | 커스텀 컨트롤 (`Control` 또는 기존 컨트롤 상속) |
| --- | --- | --- |
| 구현 방식 | Visual Studio 디자이너에서 여러 컨트롤을 배치해 조합 | 주로 코드로 작성, 필요 시 `OnPaint` 직접 그리기 |
| 적합한 용도 | 업무용 복합 입력 패널, 검색 바, 주소 입력기, 카드 UI | 토글 스위치, 원형 게이지, 커스텀 버튼, 기존 컨트롤 기능 확장 |
| 성능/메모리 | 자식 컨트롤 핸들(HWND)이 여러 개 생성됨 | 단일 핸들로 가볍고 렌더링 제어가 자유로움 |
| 난이도 | 낮음(빠른 개발) | 중간~높음(GDI+ 및 상태 관리 필요) |

대부분의 업무 애플리케이션에서는 **80% 이상을 `UserControl`로 해결**하고, 표준 컨트롤 조합으로 표현하기 어려운 고유한 시각화나 고성능 렌더링이 필요할 때만 `Control`을 상속한 커스텀 컨트롤(12장 연계)을 선택하는 것이 효율적입니다.

---

## 11.2 재사용 가능한 `UserControl` 설계: `SearchBarControl`

가장 흔한 재사용 사례인 검색 바 컨트롤을 만들어 보겠습니다. 내부에는 `TextBox`, 검색 `Button`, 초기화 `Button`을 두지만, **외부 폼은 내부 `TextBox`나 `Button`을 직접 건드리지 못하도록 캡슐화**해야 합니다. 대신 깔끔한 프로퍼티(`Query`, `PlaceholderText`, `ShowClearButton`)와 의미 있는 이벤트(`SearchRequested`, `QueryCleared`)를 공개합니다.

```csharp
using System.ComponentModel;

namespace App.Controls;

public sealed class SearchBarControl : UserControl
{
    private readonly TableLayoutPanel _layout;
    private readonly TextBox _txtQuery;
    private readonly Button _btnSearch;
    private readonly Button _btnClear;

    public event EventHandler<SearchEventArgs>? SearchRequested;
    public event EventHandler? QueryCleared;

    public SearchBarControl()
    {
        _layout = new TableLayoutPanel
        {
            Dock = DockStyle.Fill,
            ColumnCount = 3,
            RowCount = 1,
            Margin = Padding.Empty
        };
        _layout.ColumnStyles.Add(new ColumnStyle(SizeType.Percent, 100f));
        _layout.ColumnStyles.Add(new ColumnStyle(SizeType.AutoSize));
        _layout.ColumnStyles.Add(new ColumnStyle(SizeType.AutoSize));
        _layout.RowStyles.Add(new RowStyle(SizeType.Percent, 100f));

        _txtQuery = new TextBox
        {
            Dock = DockStyle.Fill,
            Anchor = AnchorStyles.Left | AnchorStyles.Right,
            PlaceholderText = "검색어를 입력하세요...",
            Margin = new Padding(0, 3, 4, 3)
        };
        _txtQuery.KeyDown += TxtQuery_KeyDown;
        _txtQuery.TextChanged += (_, _) => UpdateClearButtonState();

        _btnSearch = new Button
        {
            Text = "검색",
            AutoSize = true,
            Margin = new Padding(0, 2, 4, 2)
        };
        _btnSearch.Click += (_, _) => RaiseSearch();

        _btnClear = new Button
        {
            Text = "초기화",
            AutoSize = true,
            Margin = new Padding(0, 2, 0, 2)
        };
        _btnClear.Click += (_, _) => ClearQuery();

        _layout.Controls.Add(_txtQuery, 0, 0);
        _layout.Controls.Add(_btnSearch, 1, 0);
        _layout.Controls.Add(_btnClear, 2, 0);

        Controls.Add(_layout);
        Height = 34;
        MinimumSize = new Size(200, 30);

        UpdateClearButtonState();
    }

    [Category("SearchBar")]
    [Description("현재 입력된 검색어입니다.")]
    [DefaultValue("")]
    public string Query
    {
        get => _txtQuery.Text;
        set
        {
            if (_txtQuery.Text != value)
            {
                _txtQuery.Text = value;
                UpdateClearButtonState();
            }
        }
    }

    [Category("SearchBar")]
    [Description("검색 입력창에 표시할 안내 문구입니다.")]
    [DefaultValue("검색어를 입력하세요...")]
    public string PlaceholderText
    {
        get => _txtQuery.PlaceholderText;
        set => _txtQuery.PlaceholderText = value;
    }

    [Category("SearchBar")]
    [Description("초기화 버튼을 표시할지 여부입니다.")]
    [DefaultValue(true)]
    public bool ShowClearButton
    {
        get => _btnClear.Visible;
        set => _btnClear.Visible = value;
    }

    public void FocusInput() => _txtQuery.Focus();

    public void ClearQuery()
    {
        _txtQuery.Clear();
        _txtQuery.Focus();
        QueryCleared?.Invoke(this, EventArgs.Empty);
    }

    private void RaiseSearch()
    {
        SearchRequested?.Invoke(this, new SearchEventArgs(_txtQuery.Text.Trim()));
    }

    private void TxtQuery_KeyDown(object? sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.Enter)
        {
            e.SuppressKeyPress = true; // '띵' 경고음 방지
            RaiseSearch();
        }
        else if (e.KeyCode == Keys.Escape)
        {
            e.SuppressKeyPress = true;
            ClearQuery();
        }
    }

    private void UpdateClearButtonState()
    {
        _btnClear.Enabled = !string.IsNullOrEmpty(_txtQuery.Text);
    }
}

public sealed class SearchEventArgs(string query) : EventArgs
{
    public string Query { get; } = query;
}
```

### 외부 폼에서 사용하는 모습

이제 검색 기능이 필요한 어떤 폼이든 도구 상자에서 `SearchBarControl`을 끌어다 놓거나 코드로 추가해 단 몇 줄로 연결할 수 있습니다.

```csharp
searchBar.SearchRequested += (_, e) => ApplyFilter(e.Query);
searchBar.QueryCleared += (_, _) => ApplyFilter(string.Empty);
```

내부에 `TextBox`가 있는지, Enter 키 처리를 어떻게 하는지, 버튼 이름이 무엇인지 부모 폼은 전혀 알 필요가 없습니다.

---

## 11.3 .NET 8/9 디자이너 호환 속성 제대로 쓰기

.NET 8/9의 WinForms 컴파일러는 디자이너 코드 생성 안전성을 높이기 위해 **`WFO1000` 분석기 경고**를 엄격하게 적용합니다. 커스텀 컨트롤이나 `UserControl`에 public 프로퍼티를 추가했을 때, 디자이너가 이 값을 `.Designer.cs`에 저장(직렬화)해야 하는지 말아야 하는지 명시하지 않으면 경고가 발생합니다.

| 특성(Attribute) | 역할 | 사용 예시 |
| --- | --- | --- |
| `[Category("...")]` | 속성 창에서 분류될 그룹 이름 | `[Category("Appearance")]` |
| `[Description("...")]` | 속성 창 하단에 표시될 설명 문구 | `[Description("카드 제목 텍스트입니다.")]` |
| `[DefaultValue(...)]` | 기본값 지정(기본값과 같으면 `.Designer.cs`에 코드 생략) | `[DefaultValue(true)]` |
| `[Browsable(false)]` | 속성 창에 숨김(런타임 전용 프로퍼티) | `SelectedItem`, `IsBusy` |
| `[DesignerSerializationVisibility(...)]` | 디자이너 코드 생성 방식 지정 | `Visible`, `Hidden`, `Content` |

> **참고**: `List<string>`처럼 복합 객체 프로퍼티를 직렬화하지 않거나, 런타임에만 쓰이는 프로퍼티라면 반드시 `[Browsable(false)]`와 `[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]`을 함께 붙이세요. 이렇게 하면 디자이너가 `.Designer.cs`에 잘못된 코드를 생성해 폼이 열리지 않는 사고를 예방할 수 있습니다.

```csharp
[Browsable(false)]
[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
public string TrimmedQuery => _txtQuery.Text.Trim();
```

### 디자이너 모드 감지하기 (`DesignMode`와 주의점)

`UserControl`이 생성자에서 DB 조회나 파일 읽기를 시도하면 Visual Studio 폼 디자이너에서 폼을 열 때 예외가 발생해 화면이 깨집니다.

- **`DesignMode` 프로퍼티는 생성자 안에서 항상 `false`를 반환합니다.** (아직 `Site`가 연결되기 전이기 때문입니다.)
- 따라서 디자이너에서 실행되지 않아야 하는 런타임 초기화 코드는 **`OnLoad` 오버라이드 내부**에 두고 `if (DesignMode) return;`으로 보호하세요.

---

## 11.4 기존 컨트롤 상속으로 커스텀 컨트롤 만들기

단순히 기존 컨트롤의 동작만 조금 개선하고 싶다면 `UserControl`로 감싸기보다 해당 컨트롤을 직접 상속하는 것이 훨씬 가볍습니다. 예를 들어 숫자만 허용하고 포커스를 받으면 전체 선택되는 `NumericTextBox`는 다음과 같이 간결하게 작성할 수 있습니다.

```csharp
using System.ComponentModel;

namespace App.Controls;

public sealed class NumericTextBox : TextBox
{
    public NumericTextBox()
    {
        TextAlign = HorizontalAlignment.Right;
    }

    [Category("Behavior")]
    [Description("음수 입력을 허용할지 여부입니다.")]
    [DefaultValue(false)]
    public bool AllowNegative { get; set; }

    [Category("Behavior")]
    [Description("소수점 입력을 허용할지 여부입니다.")]
    [DefaultValue(false)]
    public bool AllowDecimal { get; set; }

    [Browsable(false)]
    [DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
    public decimal NumericValue => decimal.TryParse(Text, out decimal value) ? value : 0m;

    protected override void OnEnter(EventArgs e)
    {
        base.OnEnter(e);
        BeginInvoke(SelectAll);
    }

    protected override void OnKeyPress(KeyPressEventArgs e)
    {
        base.OnKeyPress(e);

        if (char.IsControl(e.KeyChar) || char.IsDigit(e.KeyChar))
        {
            return;
        }

        if (AllowNegative && e.KeyChar == '-' && SelectionStart == 0 && !Text.Contains('-'))
        {
            return;
        }

        if (AllowDecimal && e.KeyChar == '.' && !Text.Contains('.'))
        {
            return;
        }

        e.Handled = true;
    }
}
```

`OnEnter`에서 `SelectAll()`을 직접 호출하지 않고 `BeginInvoke(SelectAll)`을 사용한 이유는, 마우스 클릭으로 포커스가 들어올 때 `OnEnter` 직후에 발생하는 마우스 업 처리 때문에 선택 영역이 곧바로 풀리는 현상을 막기 위해서입니다.

---

## 11.5 대시보드용 `KpiCardControl` 예제

마지막으로 프로퍼티 변경 시 UI를 즉시 갱신하고, 카드 전체 클릭 이벤트를 자연스럽게 전달하는 `KpiCardControl`을 살펴보겠습니다.

```csharp
using System.ComponentModel;

namespace App.Controls;

public sealed class KpiCardControl : UserControl
{
    private readonly Label _lblTitle;
    private readonly Label _lblValue;
    private readonly Label _lblDelta;
    private Color _accentColor = Color.FromArgb(0, 120, 212);

    public KpiCardControl()
    {
        BackColor = Color.White;
        Padding = new Padding(16, 12, 16, 12);
        Size = new Size(210, 108);
        BorderStyle = BorderStyle.FixedSingle;

        _lblTitle = new Label
        {
            Dock = DockStyle.Top,
            Height = 22,
            ForeColor = Color.DimGray,
            Font = new Font("Malgun Gothic", 9f, FontStyle.Regular),
            Text = "제목"
        };

        _lblValue = new Label
        {
            Dock = DockStyle.Fill,
            ForeColor = Color.FromArgb(32, 32, 32),
            Font = new Font("Malgun Gothic", 18f, FontStyle.Bold),
            TextAlign = ContentAlignment.MiddleLeft,
            Text = "0"
        };

        _lblDelta = new Label
        {
            Dock = DockStyle.Bottom,
            Height = 20,
            ForeColor = Color.SeaGreen,
            Font = new Font("Malgun Gothic", 8.5f, FontStyle.Regular),
            Text = "+0.0% 전일 대비"
        };

        Controls.Add(_lblValue);
        Controls.Add(_lblDelta);
        Controls.Add(_lblTitle);

        // 자식 라벨을 클릭해도 카드의 Click 이벤트가 발생하도록 연결
        foreach (Control child in Controls)
        {
            child.Click += (_, _) => OnClick(EventArgs.Empty);
        }
    }

    [Category("KPI")]
    [DefaultValue("제목")]
    public string Title
    {
        get => _lblTitle.Text;
        set => _lblTitle.Text = value;
    }

    [Category("KPI")]
    [DefaultValue("0")]
    public string DisplayValue
    {
        get => _lblValue.Text;
        set => _lblValue.Text = value;
    }

    [Category("KPI")]
    [DefaultValue("+0.0% 전일 대비")]
    public string DeltaText
    {
        get => _lblDelta.Text;
        set => _lblDelta.Text = value;
    }

    [Category("KPI")]
    public Color AccentColor
    {
        get => _accentColor;
        set
        {
            _accentColor = value;
            _lblDelta.ForeColor = value;
            Invalidate();
        }
    }

    protected override void OnPaint(PaintEventArgs e)
    {
        base.OnPaint(e);
        using SolidBrush barBrush = new(_accentColor);
        e.Graphics.FillRectangle(barBrush, 0, 0, 5, Height);
    }
}
```

이 예제처럼 `UserControl`이면서도 왼쪽 강조 막대 하나만 `OnPaint`로 깔끔하게 그려 주면, 기본 컨트롤의 생산성과 커스텀 그래픽의 완성도를 동시에 얻을 수 있습니다.

---

## 요약

- 여러 기존 컨트롤의 조합은 `UserControl`로, 단일 컨트롤 기능 확장이나 완전히 새로운 외형은 상속 커스텀 컨트롤로 설계합니다.
- 내부 자식 컨트롤은 `private`으로 숨기고, 외부에는 명확한 프로퍼티와 의미 있는 커스텀 이벤트만 공개합니다.
- .NET 8/9 디자이너 호환성과 `WFO1000` 경고 방지를 위해 `Category`, `Description`, `DefaultValue`, `Browsable`, `DesignerSerializationVisibility` 특성을 적극 활용합니다.
- `DesignMode`는 생성자가 아닌 `OnLoad`에서 검사해야 디자이너 오류를 막을 수 있습니다.
- `UserControl`에 `Click` 이벤트를 노출할 때는 내부 `Label` 등 자식 컨트롤의 클릭도 `OnClick`으로 전달하는 것이 자연스럽습니다.

## 연습문제

1. `UserControl`과 `Control`을 직접 상속하는 커스텀 컨트롤의 장단점을 비교하고, "이메일 입력 필드"와 "원형 진행률 표시기"에 각각 어느 쪽이 적합한지 설명해 보세요.
2. `SearchBarControl`에 `SearchButtonText` 프로퍼티를 추가하고, 디자이너 속성 창에 `"검색 버튼에 표시할 문구입니다."`라는 설명이 나오도록 특성을 붙여 보세요.
3. `NumericTextBox`에서 사용자가 클립보드로 `"12abc"` 같은 잘못된 문자열을 붙여 넣는(`Ctrl+V`) 경우를 막기 위해 어떤 방식을 추가할 수 있을지 설계해 보세요.
4. `KpiCardControl`의 `AccentColor` 프로퍼티에 `ShouldSerializeAccentColor()`와 `ResetAccentColor()` 메서드를 추가해 디자이너에서 기본값 재설정이 동작하도록 개선해 보세요.
5. `Label`, `TextBox`, `Label`(단위)를 조합해 `LabeledInputControl`을 만들고, 필수 입력 여부(`IsRequired`)와 유효성 오류 메시지(`ErrorMessage`)를 표시하는 재사용 컴포넌트를 작성해 보세요.

---

📖 [◀ 이전: 10장. ListView, TreeView와 복합 컨트롤](ch10-ListViewTreeView와복합컨트롤.md) | [목차](00-목차.md) | [다음: 12장. GDI+ 커스텀 드로잉과 더블 버퍼링 ▶](ch12-GDI플러스커스텀드로잉.md)
