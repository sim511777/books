# 9장. DataGridView와 데이터 바인딩

📖 [◀ 이전: 8장. 표준 대화상자와 유효성 검사](ch08-표준대화상자와유효성검사.md) | [목차](00-목차.md) | [다음: 10장. ListView, TreeView와 복합 컨트롤 ▶](ch10-ListViewTreeView와복합컨트롤.md)

---

사내 업무 도구나 데이터 관리 애플리케이션에서 가장 자주 등장하는 화면은 표(테이블) 형태로 수십~수만 건의 레코드를 보여 주고, 검색·정렬·인라인 편집까지 지원하는 목록 화면입니다. WinForms에서 이 역할을 맡는 핵심 컨트롤이 바로 `DataGridView`입니다.

`DataGridView`에 행을 직접 `Rows.Add(...)`로 밀어 넣는 방식으로도 간단한 화면은 만들 수 있지만, 데이터가 늘어나거나 다른 컨트롤(`TextBox`, `ComboBox`, 상세 패널)과 같은 레코드를 공유해야 할 때는 코드가 순식간에 복잡해집니다. 이때 `BindingSource`와 `BindingList<T>`를 결합한 데이터 바인딩 구조를 사용하면 모델과 UI를 깔끔하게 동기화하고, 정렬·필터링·편집 검증까지 일관된 패턴으로 구현할 수 있습니다.

이 장에서는 .NET 8/9 환경을 기준으로 `DataGridView`의 구조, `BindingList<T>`와 `INotifyPropertyChanged`를 활용한 양방향 바인딩, `BindingSource`의 역할, 컬럼 구성과 셀 포매팅, 정렬·필터링, 그리고 편집 검증과 오류 처리까지 실무에 바로 쓸 수 있는 패턴을 단계별로 살펴봅니다.

---

## 9.1 `DataGridView` 기본 구조와 바인딩 전략

`DataGridView`는 데이터를 표시하는 방식에 따라 크게 세 가지 모드로 나뉩니다.

| 모드 | 데이터 관리 방식 | 적합한 상황 |
| --- | --- | --- |
| 언바운드(Unbound) | `Rows.Add()`로 셀 값을 직접 삽입·수정 | 행 수가 적고 단순한 임시 표, 계산 결과 미리보기 |
| 바운드(Bound) | `DataSource`에 컬렉션이나 `DataTable` 연결 | 대부분의 업무 화면, 상세 폼과 동기화가 필요한 CRUD 화면 |
| 가상(Virtual) | `VirtualMode = true`, `CellValueNeeded` 이벤트로 필요 셀만 공급 | 수십만 행 이상의 대용량 데이터, 지연 로딩 |

일반적인 업무 화면에서는 **바운드 모드**를 기본으로 선택하고, 자동 컬럼 생성(`AutoGenerateColumns`)에 의존하기보다 코드나 디자이너에서 컬럼을 명시적으로 정의하는 것이 훨씬 안전합니다. 모델 클래스의 프로퍼티 이름이 바뀌거나 표시 순서·너비·포맷을 제어해야 할 때 예측 가능하게 동작하기 때문입니다.

### 실전용 모델 클래스 정의 (`INotifyPropertyChanged`)

`BindingList<T>`에 담길 항목 클래스가 `INotifyPropertyChanged`를 구현하면, 코드에서 프로퍼티 값을 바꿨을 때 `DataGridView` 셀과 연결된 다른 입력 컨트롤이 즉시 갱신됩니다.

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace OrderManager.Models;

public sealed class OrderItem : INotifyPropertyChanged
{
    private int _id;
    private string _customerName = string.Empty;
    private string _category = "일반";
    private int _quantity = 1;
    private decimal _unitPrice;
    private bool _isPaid;
    private DateTime _orderDate = DateTime.Today;

    public int Id
    {
        get => _id;
        set => SetProperty(ref _id, value);
    }

    public string CustomerName
    {
        get => _customerName;
        set => SetProperty(ref _customerName, value);
    }

    public string Category
    {
        get => _category;
        set => SetProperty(ref _category, value);
    }

    public int Quantity
    {
        get => _quantity;
        set
        {
            if (SetProperty(ref _quantity, value))
            {
                OnPropertyChanged(nameof(TotalAmount));
            }
        }
    }

    public decimal UnitPrice
    {
        get => _unitPrice;
        set
        {
            if (SetProperty(ref _unitPrice, value))
            {
                OnPropertyChanged(nameof(TotalAmount));
            }
        }
    }

    public decimal TotalAmount => Quantity * UnitPrice;

    public bool IsPaid
    {
        get => _isPaid;
        set => SetProperty(ref _isPaid, value);
    }

    public DateTime OrderDate
    {
        get => _orderDate;
        set => SetProperty(ref _orderDate, value);
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    private bool SetProperty<T>(ref T field, T value, [CallerMemberName] string? propertyName = null)
    {
        if (EqualityComparer<T>.Default.Equals(field, value))
        {
            return false;
        }

        field = value;
        OnPropertyChanged(propertyName);
        return true;
    }

    private void OnPropertyChanged([CallerMemberName] string? propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

`Quantity`나 `UnitPrice`가 바뀔 때 `OnPropertyChanged(nameof(TotalAmount))`를 함께 호출한 점에 주목하세요. 계산 프로퍼티인 `TotalAmount`는 별도의 setter가 없지만, 이렇게 알림을 보내면 그리드의 합계 셀이 수량·단가 변경과 동시에 자동 갱신됩니다.

---

## 9.2 `BindingList<T>`와 `BindingSource` 조합

많은 초급 개발자가 `List<T>`를 `DataGridView.DataSource`에 그대로 대입한 뒤, "`list.Add(...)`를 했는데 화면에 새 행이 안 보여요"라는 문제를 겪습니다. `List<T>`는 항목 추가·삭제를 UI에 알려 주는 `IBindingList` 인터페이스를 구현하지 않기 때문입니다.

| 타입 | 항목 추가/삭제 자동 반영 | 프로퍼티 변경 자동 반영 | 정렬/검색 지원 |
| --- | --- | --- | --- |
| `List<T>` | 불가 | 불가 | 불가 |
| `BindingList<T>` | 가능 | `T`가 `INotifyPropertyChanged` 구현 시 가능 | 기본 미지원(확장 필요) |
| `DataTable` / `DataView` | 가능 | 가능 | 기본 지원(`Sort`, `RowFilter`) |

여기에 `BindingSource`를 중간 매개체로 두면 `DataGridView`와 상세 입력 컨트롤(`TextBox`, `NumericUpDown`, `CheckBox`, `DateTimePicker`)이 모두 같은 **현재 행(Current)**을 바라보게 됩니다.

```csharp
using System.ComponentModel;
using OrderManager.Models;

namespace OrderManager;

public partial class OrderForm : Form
{
    private readonly BindingList<OrderItem> _orders = new();
    private readonly BindingSource _orderSource = new();

    public OrderForm()
    {
        InitializeComponent();
        SetupGridColumns();
        SetupDataBindings();
        SeedSampleData();
    }

    private void SetupDataBindings()
    {
        _orderSource.DataSource = _orders;
        dgvOrders.DataSource = _orderSource;

        // 상세 입력 컨트롤을 같은 BindingSource에 연결
        txtCustomer.DataBindings.Add(
            nameof(TextBox.Text), _orderSource, nameof(OrderItem.CustomerName),
            formattingEnabled: true, DataSourceUpdateMode.OnPropertyChanged);

        nudQuantity.DataBindings.Add(
            nameof(NumericUpDown.Value), _orderSource, nameof(OrderItem.Quantity),
            formattingEnabled: true, DataSourceUpdateMode.OnPropertyChanged);

        chkPaid.DataBindings.Add(
            nameof(CheckBox.Checked), _orderSource, nameof(OrderItem.IsPaid),
            formattingEnabled: true, DataSourceUpdateMode.OnPropertyChanged);

        dtpOrderDate.DataBindings.Add(
            nameof(DateTimePicker.Value), _orderSource, nameof(OrderItem.OrderDate),
            formattingEnabled: true, DataSourceUpdateMode.OnPropertyChanged);

        _orderSource.CurrentChanged += (_, _) => UpdateStatusLabel();
        _orders.ListChanged += (_, _) => UpdateStatusLabel();
    }

    private void SeedSampleData()
    {
        _orders.RaiseListChangedEvents = false;
        try
        {
            _orders.Add(new OrderItem { Id = 1, CustomerName = "한빛물산", Category = "정기", Quantity = 10, UnitPrice = 12000m, IsPaid = true });
            _orders.Add(new OrderItem { Id = 2, CustomerName = "서연테크", Category = "긴급", Quantity = 3, UnitPrice = 85000m, IsPaid = false });
            _orders.Add(new OrderItem { Id = 3, CustomerName = "다온로지스", Category = "일반", Quantity = 25, UnitPrice = 4500m, IsPaid = true });
        }
        finally
        {
            _orders.RaiseListChangedEvents = true;
            _orders.ResetBindings();
        }
    }

    private void UpdateStatusLabel()
    {
        decimal total = _orders.Sum(x => x.TotalAmount);
        lblSummary.Text = $"총 {_orders.Count}건 | 합계: {total:N0}원";
    }
}
```

> **참고**: 수백~수천 건의 초기 데이터를 `BindingList<T>`에 한꺼번에 넣을 때는 `RaiseListChangedEvents = false`로 알림을 잠시 끄고, `finally` 블록에서 다시 `true`로 되돌린 뒤 `ResetBindings()`를 호출하세요. 행마다 레이아웃과 페인팅을 반복하는 비용을 크게 줄일 수 있습니다.

`DataSourceUpdateMode.OnPropertyChanged`는 사용자가 `TextBox`에 글자를 입력할 때마다 즉시 모델에 반영합니다. 기본값인 `OnValidation`은 포커스를 잃을 때만 반영되므로, 실시간 미리보기나 버튼 활성화 상태가 바뀌는 화면에서는 `OnPropertyChanged`가 직관적입니다. 단, 숫자나 날짜처럼 입력 도중 임시로 잘못된 상태가 생길 수 있는 필드는 `OnValidation`을 유지하는 편이 안전합니다.

---

## 9.3 명시적 컬럼 구성과 셀 포매팅

`AutoGenerateColumns = false`로 설정하면 모델 프로퍼티를 그대로 노출하지 않고, 각 컬럼의 타입(`TextBox`, `CheckBox`, `ComboBox`, `Button` 등)과 표시 형식(`DefaultCellStyle.Format`)을 세밀하게 제어할 수 있습니다.

```csharp
private void SetupGridColumns()
{
    dgvOrders.AutoGenerateColumns = false;
    dgvOrders.AllowUserToAddRows = false;
    dgvOrders.AllowUserToDeleteRows = false;
    dgvOrders.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
    dgvOrders.MultiSelect = false;
    dgvOrders.RowHeadersVisible = false;
    dgvOrders.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;

    dgvOrders.Columns.AddRange(
        new DataGridViewTextBoxColumn
        {
            DataPropertyName = nameof(OrderItem.Id),
            HeaderText = "번호",
            ReadOnly = true,
            FillWeight = 45,
            DefaultCellStyle = new DataGridViewCellStyle { Alignment = DataGridViewContentAlignment.MiddleCenter }
        },
        new DataGridViewTextBoxColumn
        {
            DataPropertyName = nameof(OrderItem.CustomerName),
            HeaderText = "고객사",
            FillWeight = 120
        },
        new DataGridViewComboBoxColumn
        {
            DataPropertyName = nameof(OrderItem.Category),
            HeaderText = "유형",
            Items = { "일반", "정기", "긴급" },
            FillWeight = 75
        },
        new DataGridViewTextBoxColumn
        {
            DataPropertyName = nameof(OrderItem.Quantity),
            HeaderText = "수량",
            FillWeight = 60,
            DefaultCellStyle = new DataGridViewCellStyle
            {
                Format = "N0",
                Alignment = DataGridViewContentAlignment.MiddleRight
            }
        },
        new DataGridViewTextBoxColumn
        {
            DataPropertyName = nameof(OrderItem.UnitPrice),
            HeaderText = "단가",
            FillWeight = 85,
            DefaultCellStyle = new DataGridViewCellStyle
            {
                Format = "N0",
                Alignment = DataGridViewContentAlignment.MiddleRight
            }
        },
        new DataGridViewTextBoxColumn
        {
            DataPropertyName = nameof(OrderItem.TotalAmount),
            HeaderText = "합계",
            ReadOnly = true,
            FillWeight = 95,
            DefaultCellStyle = new DataGridViewCellStyle
            {
                Format = "N0",
                Alignment = DataGridViewContentAlignment.MiddleRight
            }
        },
        new DataGridViewCheckBoxColumn
        {
            DataPropertyName = nameof(OrderItem.IsPaid),
            HeaderText = "결제",
            FillWeight = 50
        },
        new DataGridViewTextBoxColumn
        {
            DataPropertyName = nameof(OrderItem.OrderDate),
            HeaderText = "주문일",
            FillWeight = 90,
            DefaultCellStyle = new DataGridViewCellStyle
            {
                Format = "yyyy-MM-dd",
                Alignment = DataGridViewContentAlignment.MiddleCenter
            }
        }
    );

    dgvOrders.CellFormatting += DgvOrders_CellFormatting;
}
```

### `CellFormatting`으로 조건부 스타일링 적용하기

단순한 숫자·날짜 서식을 넘어, 결제 여부에 따라 배경색을 바꾸거나 긴급 주문을 강조하려면 `CellFormatting` 이벤트를 사용합니다. 주의할 점은 `CellFormatting`이 화면을 스크롤하거나 다시 그릴 때마다 매우 자주 호출된다는 것입니다. 따라서 이벤트 안에서 `new Font(...)` 같은 GDI+ 리소스를 매번 생성하지 말고 폼 필드로 미리 만들어 재사용하세요.

```csharp
private readonly Color _unpaidBackColor = Color.FromArgb(255, 240, 240);
private readonly Color _urgentForeColor = Color.FromArgb(180, 40, 40);

private void DgvOrders_CellFormatting(object? sender, DataGridViewCellFormattingEventArgs e)
{
    if (e.RowIndex < 0 || e.RowIndex >= dgvOrders.Rows.Count)
    {
        return;
    }

    if (dgvOrders.Rows[e.RowIndex].DataBoundItem is not OrderItem item)
    {
        return;
    }

    if (e.CellStyle is not null)
    {
        if (!item.IsPaid)
        {
            e.CellStyle.BackColor = _unpaidBackColor;
        }

        if (item.Category == "긴급" && dgvOrders.Columns[e.ColumnIndex].DataPropertyName == nameof(OrderItem.Category))
        {
            e.CellStyle.ForeColor = _urgentForeColor;
        }
    }
}
```

> **주의**: `DataGridViewCheckBoxColumn`은 기본적으로 체크 박스를 클릭한 뒤 **다른 셀로 포커스가 이동해야** `CellValueChanged` 이벤트가 발생합니다. 즉시 반영하고 싶다면 `CurrentCellDirtyStateChanged` 이벤트에서 `if (dgvOrders.IsCurrentCellDirty) dgvOrders.CommitEdit(DataGridViewDataErrorContexts.Commit);`를 호출하세요.

---

## 9.4 정렬과 필터링 구현하기

`BindingList<T>`의 가장 큰 아쉬움은 기본 상태에서는 `SupportsSorting`이 `false`라서 컬럼 헤더를 클릭해도 정렬이 되지 않고, `BindingSource.Filter` 문자열도 `DataView` 같은 `IBindingListView` 구현체가 아니면 무시된다는 점입니다.

실무에서 가장 깔끔하고 디버깅하기 쉬운 방법은 **원본 컬렉션(`List<OrderItem>`)**과 **화면 표시용 컬렉션(`BindingList<OrderItem>`)**을 분리하고, 검색어나 정렬 상태가 바뀔 때 LINQ로 재적용하는 패턴입니다.

```csharp
private readonly List<OrderItem> _allOrders = new();
private readonly BindingList<OrderItem> _viewOrders = new();
private string _sortColumn = nameof(OrderItem.OrderDate);
private bool _sortAscending = false;

private void ApplyFilterAndSort(string? keyword, bool unpaidOnly)
{
    IEnumerable<OrderItem> query = _allOrders;

    if (!string.IsNullOrWhiteSpace(keyword))
    {
        string trimmed = keyword.Trim();
        query = query.Where(x =>
            x.CustomerName.Contains(trimmed, StringComparison.OrdinalIgnoreCase) ||
            x.Category.Contains(trimmed, StringComparison.OrdinalIgnoreCase));
    }

    if (unpaidOnly)
    {
        query = query.Where(x => !x.IsPaid);
    }

    query = (_sortColumn, _sortAscending) switch
    {
        (nameof(OrderItem.CustomerName), true) => query.OrderBy(x => x.CustomerName),
        (nameof(OrderItem.CustomerName), false) => query.OrderByDescending(x => x.CustomerName),
        (nameof(OrderItem.TotalAmount), true) => query.OrderBy(x => x.TotalAmount),
        (nameof(OrderItem.TotalAmount), false) => query.OrderByDescending(x => x.TotalAmount),
        (nameof(OrderItem.OrderDate), true) => query.OrderBy(x => x.OrderDate),
        _ => query.OrderByDescending(x => x.OrderDate)
    };

    _viewOrders.RaiseListChangedEvents = false;
    try
    {
        _viewOrders.Clear();
        foreach (OrderItem item in query)
        {
            _viewOrders.Add(item);
        }
    }
    finally
    {
        _viewOrders.RaiseListChangedEvents = true;
        _viewOrders.ResetBindings();
    }
}

private void DgvOrders_ColumnHeaderMouseClick(object? sender, DataGridViewCellMouseEventArgs e)
{
    string propertyName = dgvOrders.Columns[e.ColumnIndex].DataPropertyName;
    if (string.IsNullOrEmpty(propertyName))
    {
        return;
    }

    if (_sortColumn == propertyName)
    {
        _sortAscending = !_sortAscending;
    }
    else
    {
        _sortColumn = propertyName;
        _sortAscending = true;
    }

    ApplyFilterAndSort(txtSearch.Text, chkUnpaidOnly.Checked);
}
```

이 방식은 `BindingSource.Filter`의 취약한 문자열 쿼리(따옴표 이스케이프 오류, 타입 불일치)를 피할 수 있고, 컴파일 타임에 프로퍼티 이름과 타입을 검증할 수 있습니다. 수천 건 이하의 목록에서는 체감 지연 없이 매우 빠르게 동작합니다.

---

## 9.5 인라인 편집 검증과 `DataError` 처리

`DataGridView`에서 사용자가 셀을 직접 편집할 때는 두 종류의 오류가 자주 발생합니다.

1. **업무 규칙 위반**: 고객사 이름을 비워 두거나, 수량에 `0` 이하의 숫자를 입력한 경우 → `CellValidating` 이벤트에서 검증하고 `e.Cancel = true`로 이탈을 막습니다.
2. **타입 변환·바인딩 오류**: `int` 컬럼에 `"abc"`를 입력했거나, `ComboBox` 컬럼의 현재 값이 목록(`Items`)에 없는 경우 → `DataError` 이벤트에서 처리하지 않으면 기본 팝업 대화상자가 떠서 사용자 경험을 해칩니다.

```csharp
private void DgvOrders_CellValidating(object? sender, DataGridViewCellValidatingEventArgs e)
{
    if (e.RowIndex < 0)
    {
        return;
    }

    DataGridViewRow row = dgvOrders.Rows[e.RowIndex];
    string propertyName = dgvOrders.Columns[e.ColumnIndex].DataPropertyName;
    string text = e.FormattedValue?.ToString()?.Trim() ?? string.Empty;

    row.ErrorText = string.Empty;

    if (propertyName == nameof(OrderItem.CustomerName) && string.IsNullOrEmpty(text))
    {
        row.ErrorText = "고객사 이름을 입력해야 합니다.";
        e.Cancel = true;
    }
    else if (propertyName == nameof(OrderItem.Quantity))
    {
        if (!int.TryParse(text, out int quantity) || quantity <= 0)
        {
            row.ErrorText = "수량은 1 이상의 정수여야 합니다.";
            e.Cancel = true;
        }
    }
    else if (propertyName == nameof(OrderItem.UnitPrice))
    {
        if (!decimal.TryParse(text, out decimal price) || price < 0)
        {
            row.ErrorText = "단가는 0 이상의 숫자여야 합니다.";
            e.Cancel = true;
        }
    }
}

private void DgvOrders_CellValidated(object? sender, DataGridViewCellEventArgs e)
{
    if (e.RowIndex >= 0)
    {
        dgvOrders.Rows[e.RowIndex].ErrorText = string.Empty;
    }
}

private void DgvOrders_DataError(object? sender, DataGridViewDataErrorEventArgs e)
{
    e.ThrowException = false;
    lblSummary.Text = $"입력 오류 ({e.RowIndex + 1}행): 올바른 형식의 값을 입력하세요.";
}
```

> **팁**: `RowHeadersVisible = false` 상태에서는 `row.ErrorText` 아이콘이 화면에 보이지 않을 수 있습니다. 대신 `dgvOrders.Rows[e.RowIndex].Cells[e.ColumnIndex].ErrorText`를 설정하면 해당 셀 오른쪽에 빨간색 느낌표 아이콘이 표시되어 사용자가 어느 셀을 고쳐야 하는지 바로 알 수 있습니다.

---

## 9.6 실전 팁: 행 선택·추가·삭제와 더블 버퍼링

마지막으로 실무에서 `DataGridView`를 다룰 때 놓치기 쉬운 세 가지 디테일을 정리합니다.

- **현재 선택된 모델 객체 안전하게 꺼내기**: `dgvOrders.CurrentRow?.DataBoundItem as OrderItem` 또는 `_orderSource.Current as OrderItem` 패턴을 사용하세요. `Cells[0].Value`로 값을 파싱하는 방식보다 훨씬 안전하고 리팩터링에 강합니다.
- **스크롤 깜빡임 줄이기**: `DataGridView.DoubleBuffered`는 `protected` 속성이므로 직접 설정할 수 없습니다. 하지만 상속 클래스나 리플렉션 헬퍼로 활성화하면 대량 행 스크롤 시 깜빡임이 크게 줄어듭니다. (12장에서 더블 버퍼링의 원리를 자세히 다룹니다.)
- **행 삭제 시 확인과 포커스**: `btnDelete_Click`에서 `_orderSource.Current is OrderItem current`를 확인한 뒤, `MessageBox`로 사용자 확인을 거쳐 원본 컬렉션과 `_viewOrders`에서 모두 제거하세요.

```csharp
private void DeleteSelectedOrder()
{
    if (_orderSource.Current is not OrderItem current)
    {
        return;
    }

    DialogResult result = MessageBox.Show(
        $"'{current.CustomerName}' 주문을 삭제하시겠습니까?",
        "삭제 확인",
        MessageBoxButtons.YesNo,
        MessageBoxIcon.Warning);

    if (result != DialogResult.Yes)
    {
        return;
    }

    _allOrders.Remove(current);
    _viewOrders.Remove(current);
}
```

---

## 요약

- `DataGridView`는 단순한 표라도 `AutoGenerateColumns = false`로 두고 컬럼을 명시적으로 정의하는 것이 유지보수에 유리합니다.
- 모델 클래스에 `INotifyPropertyChanged`를 구현하고 `BindingList<T>`와 `BindingSource`를 조합하면, 그리드와 상세 입력 컨트롤이 같은 레코드를 실시간으로 공유합니다.
- 대량 데이터를 초기 적재할 때는 `RaiseListChangedEvents = false`와 `ResetBindings()`로 불필요한 UI 재계산을 줄입니다.
- 정렬과 필터링은 원본 `List<T>`와 표시용 `BindingList<T>`를 분리해 LINQ로 처리하면 타입 안전하고 예측 가능하게 동작합니다.
- `CellValidating`으로 업무 규칙을 검증하고, `DataError`를 구독해 바인딩/타입 변환 오류 시 기본 예외 팝업을 제어합니다.

## 연습문제

1. `List<T>`와 `BindingList<T>`를 `DataGridView.DataSource`에 연결했을 때 항목 추가·삭제 시 UI 반응 차이를 설명하고, `INotifyPropertyChanged`가 추가로 필요한 이유를 정리해 보세요.
2. 본문의 `OrderItem` 클래스에 `DiscountRate`(할인율, `0m`~`0.5m`) 프로퍼티를 추가하고, `TotalAmount`가 할인율을 반영해 자동 갱신되도록 수정해 보세요.
3. `CellFormatting` 이벤트를 사용해 `TotalAmount`가 `500,000`원 이상인 행의 합계 셀 글자색을 굵은 파란색으로 표시하되, `Font` 객체를 이벤트 안에서 매번 새로 생성하지 않도록 구현해 보세요.
4. `txtSearch`에 텍스트를 입력할 때 매번 전체를 즉시 필터링하는 대신, `Category` 드롭다운(`전체`, `일반`, `정기`, `긴급`)과 조합해 필터링하도록 `ApplyFilterAndSort` 메서드를 확장해 보세요.
5. `CellValidating`에서 오류가 발생했을 때 `row.ErrorText` 대신 해당 셀의 `ErrorText`를 표시하고, `ESC` 키를 눌러 편집을 취소했을 때도 오류 아이콘이 깔끔하게 지워지는지 확인해 보세요.

---

📖 [◀ 이전: 8장. 표준 대화상자와 유효성 검사](ch08-표준대화상자와유효성검사.md) | [목차](00-목차.md) | [다음: 10장. ListView, TreeView와 복합 컨트롤 ▶](ch10-ListViewTreeView와복합컨트롤.md)
