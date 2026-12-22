# 10장. 컬렉션 뷰와 DataGrid

📖 [◀ 이전: 9장. 데이터 바인딩 완벽 가이드](ch09-데이터바인딩완벽가이드.md) | [목차](00-목차.md) | [다음: 11장. MVVM 패턴과 CommunityToolkit.Mvvm ▶](ch11-MVVM패턴과CommunityToolkitMvvm.md)

---

실무 데스크톱 애플리케이션은 단일 입력 폼보다 **목록 데이터**를 다루는 시간이 훨씬 깁니다. 고객 목록, 주문 내역, 작업 티켓, 로그 테이블처럼 수십에서 수만 건의 데이터를 화면에 표시하고, 정렬·필터링·그룹화하며, 사용자가 선택한 항목을 편집할 수 있어야 합니다.

이 장에서는 컬렉션 변경을 UI에 자동 통지하는 `ObservableCollection<T>`, 항목의 생김새를 자유롭게 설계하는 `DataTemplate`, 대표 목록 컨트롤(`ListBox`, `ListView`, `DataGrid`), 그리고 원본 데이터를 건드리지 않고 정렬·필터·그룹화를 적용하는 `CollectionViewSource`와 `ICollectionView`를 살펴봅니다.

---

## 10.1 ObservableCollection<T>

9장에서 `INotifyPropertyChanged`가 단일 프로퍼티 값 변경을 알린다는 것을 배웠습니다. 그러나 `List<T>`에 항목을 `Add()`하거나 `Remove()`해도 `ListBox`나 `DataGrid`는 화면을 갱신하지 않습니다. 컬렉션 자체의 항목 추가·삭제·이동·초기화를 UI에 알리려면 `INotifyCollectionChanged` 인터페이스를 구현한 **`ObservableCollection<T>`**를 사용해야 합니다.

```csharp
using System.Collections.ObjectModel;

namespace CollectionDemo;

public class TaskItem
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Category { get; set; } = "일반";
    public bool IsDone { get; set; }
    public DateTime DueDate { get; set; }
    public int Priority { get; set; } = 2; // 1: 높음, 2: 보통, 3: 낮음
}

public class MainViewModel
{
    public ObservableCollection<TaskItem> Tasks { get; } = new()
    {
        new TaskItem { Id = 1, Title = "요구사항 정의서 검토", Category = "기획", IsDone = true, DueDate = DateTime.Today.AddDays(-1), Priority = 1 },
        new TaskItem { Id = 2, Title = "데이터 바인딩 예제 작성", Category = "개발", IsDone = false, DueDate = DateTime.Today.AddDays(1), Priority = 1 },
        new TaskItem { Id = 3, Title = "UI 스타일 가이드 정리", Category = "디자인", IsDone = false, DueDate = DateTime.Today.AddDays(3), Priority = 2 },
        new TaskItem { Id = 4, Title = "단위 테스트 코드 추가", Category = "개발", IsDone = false, DueDate = DateTime.Today.AddDays(2), Priority = 2 }
    };
}
```

> **주의**: `ObservableCollection<T>`는 **항목이 추가·삭제**될 때만 알림을 보냅니다. 컬렉션 안에 들어 있는 `TaskItem` 객체의 `Title`이나 `IsDone` 프로퍼티가 바뀔 때 UI를 갱신하려면, **`TaskItem` 클래스 자체도 `INotifyPropertyChanged`를 구현**해야 합니다.

### 대량 추가 시 성능 팁

`ObservableCollection<T>`에 루프로 10,000건을 하나씩 `Add()`하면 `CollectionChanged` 이벤트가 10,000번 발생해 UI가 잠시 멈출 수 있습니다. 초기 데이터나 대량 조회 결과는 다음처럼 `List<T>`로 모은 뒤 새 `ObservableCollection<T>(list)`를 생성해 통째로 교체하거나, `Reset` 알림을 한 번만 보내는 확장 컬렉션을 사용하는 것이 좋습니다.

```csharp
// 교체 방식: PropertyChanged 1회로 모든 항목을 한 번에 갱신
Tasks = new ObservableCollection<TaskItem>(loadedItems);
```

---

## 10.2 ItemsControl, ListBox, ListView 비교

WPF의 목록 컨트롤은 모두 `ItemsControl`을 상속합니다. 요구 사항에 맞는 컨트롤을 선택하면 불필요한 커스터마이징을 줄일 수 있습니다.

| 컨트롤 | 선택 기능 | 열(Column) 지원 | 인라인 편집 | 주 사용처 |
| :--- | :---: | :---: | :---: | :--- |
| **`ItemsControl`** | 없음 | 없음 | 없음 | 카드 대시보드, 태그 목록, 버튼 툴바 |
| **`ListBox`** | 단일/다중 | 없음 | 없음 | 단순 목록, 사이드바 내비게이션 |
| **`ListView`** | 단일/다중 | `GridView`로 지원 | 제한적 | 파일 탐색기 스타일, 읽기 전용 표 |
| **`DataGrid`** | 단일/다중 | 풍부한 전용 열 타입 | 기본 지원 | 업무용 ERP 그리드, 엑셀형 편집 테이블 |

### DataTemplate으로 항목 디자인하기

`ItemTemplate` 안에 `DataTemplate`을 정의하면 문자열 대신 원하는 WPF 레이아웃으로 각 항목을 그릴 수 있습니다. `DataTemplate` 내부의 `DataContext`는 자동으로 해당 항목 객체(`TaskItem`)가 됩니다.

```xml
<ListBox ItemsSource="{Binding Tasks}"
         SelectedItem="{Binding SelectedTask}"
         HorizontalContentAlignment="Stretch"
         BorderThickness="0">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <Border Padding="12,8" Margin="0,2" CornerRadius="6"
                    Background="#F8FAFC" BorderBrush="#E2E8F0" BorderThickness="1">
                <Grid>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="Auto" />
                        <ColumnDefinition Width="*" />
                        <ColumnDefinition Width="Auto" />
                    </Grid.ColumnDefinitions>

                    <CheckBox Grid.Column="0"
                              IsChecked="{Binding IsDone}"
                              VerticalAlignment="Center"
                              Margin="0,0,10,0" />

                    <StackPanel Grid.Column="1">
                        <TextBlock Text="{Binding Title}" FontWeight="SemiBold" FontSize="13" />
                        <TextBlock Text="{Binding DueDate, StringFormat='마감: {0:yyyy-MM-dd}'}"
                                   Foreground="#64748B" FontSize="11" Margin="0,2,0,0" />
                    </StackPanel>

                    <Border Grid.Column="2" Background="#DBEAFE" CornerRadius="10"
                            Padding="8,2" VerticalAlignment="Center">
                        <TextBlock Text="{Binding Category}" Foreground="#1D4ED8" FontSize="11" />
                    </Border>
                </Grid>
            </Border>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

> **참고**: `DisplayMemberPath="Title"`처럼 간단한 속성 하나만 표시할 때는 `DataTemplate`을 생략할 수 있지만, `ItemTemplate`과 `DisplayMemberPath`는 동시에 사용할 수 없습니다.

### `ItemsPanel`로 배치 방식 바꾸기

`ListBox`나 `ItemsControl`은 기본적으로 세로 `VirtualizingStackPanel`에 항목을 배치합니다. 가로 카드 목록이나 자동 줄바꿈 갤러리를 만들고 싶다면 `ItemsPanel`만 교체하면 됩니다.

```xml
<ItemsControl ItemsSource="{Binding Tasks}">
    <ItemsControl.ItemsPanel>
        <ItemsPanelTemplate>
            <WrapPanel Orientation="Horizontal" />
        </ItemsPanelTemplate>
    </ItemsControl.ItemsPanel>
</ItemsControl>
```

---

## 10.3 ListView와 GridView

간단한 열(Column) 정렬이 필요하지만 `DataGrid`의 복잡한 인라인 편집 기능까지는 필요 없을 때 `ListView` + `GridView` 조합이 가볍고 깔끔합니다.

```xml
<ListView ItemsSource="{Binding Tasks}">
    <ListView.View>
        <GridView>
            <GridViewColumn Header="ID" Width="50" DisplayMemberBinding="{Binding Id}" />
            <GridViewColumn Header="작업명" Width="220" DisplayMemberBinding="{Binding Title}" />
            <GridViewColumn Header="분류" Width="90" DisplayMemberBinding="{Binding Category}" />
            <GridViewColumn Header="완료" Width="60">
                <GridViewColumn.CellTemplate>
                    <DataTemplate>
                        <CheckBox IsChecked="{Binding IsDone}" HorizontalAlignment="Center" />
                    </DataTemplate>
                </GridViewColumn.CellTemplate>
            </GridViewColumn>
        </GridView>
    </ListView.View>
</ListView>
```

---

## 10.4 DataGrid 실전 활용

업무용 WPF 앱에서 가장 자주 쓰이는 컨트롤은 **`DataGrid`**입니다. `AutoGenerateColumns="True"`가 기본값이라 빠른 프로토타이핑에는 편하지만, 실무에서는 열 순서·너비·헤더명·포맷·편집 가능 여부를 통제하기 위해 **`AutoGenerateColumns="False"`**로 설정하고 열을 명시적으로 정의합니다.

### 주요 DataGrid 열 타입

| 열 타입 | 표시/편집 컨트롤 | 용도 |
| :--- | :--- | :--- |
| **`DataGridTextColumn`** | `TextBlock` / `TextBox` | 문자열, 숫자, 날짜 |
| **`DataGridCheckBoxColumn`** | `CheckBox` | 불리언 상태(`IsDone`) |
| **`DataGridComboBoxColumn`** | `ComboBox` | 제한된 선택지(분류, 상태) |
| **`DataGridHyperlinkColumn`** | `Hyperlink` | URL, 상세 링크 |
| **`DataGridTemplateColumn`** | 임의의 `DataTemplate` | 버튼, 배지, 진행률 바, 복합 UI |

```xml
<DataGrid ItemsSource="{Binding Tasks}"
          SelectedItem="{Binding SelectedTask}"
          AutoGenerateColumns="False"
          CanUserAddRows="False"
          CanUserDeleteRows="False"
          IsReadOnly="False"
          GridLinesVisibility="Horizontal"
          AlternatingRowBackground="#F8FAFC"
          SelectionMode="Single"
          SelectionUnit="FullRow"
          RowHeight="34"
          HeadersVisibility="Column">
    <DataGrid.Columns>
        <DataGridTextColumn Header="ID"
                            Binding="{Binding Id}"
                            IsReadOnly="True"
                            Width="55" />

        <DataGridCheckBoxColumn Header="완료"
                                Binding="{Binding IsDone, UpdateSourceTrigger=PropertyChanged}"
                                Width="60" />

        <DataGridTextColumn Header="작업명"
                            Binding="{Binding Title, UpdateSourceTrigger=LostFocus}"
                            Width="*" />

        <DataGridComboBoxColumn Header="분류"
                                SelectedItemBinding="{Binding Category}"
                                ItemsSource="{Binding Source={StaticResource Categories}}"
                                Width="100" />

        <DataGridTextColumn Header="마감일"
                            Binding="{Binding DueDate, StringFormat=yyyy-MM-dd}"
                            Width="110" />

        <DataGridTemplateColumn Header="작업" Width="90">
            <DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <Button Content="상세"
                            Padding="8,2"
                            Margin="4,2"
                            Command="{Binding DataContext.ShowDetailCommand,
                                      RelativeSource={RelativeSource AncestorType=DataGrid}}"
                            CommandParameter="{Binding}" />
                </DataTemplate>
            </DataGridTemplateColumn.CellTemplate>
        </DataGridTemplateColumn>
    </DataGrid.Columns>
</DataGrid>
```

> **핵심 팁**: `DataGridTemplateColumn` 안의 `Button`은 `DataContext`가 개별 행 객체(`TaskItem`)입니다. ViewModel의 커맨드를 호출하려면 예제처럼 `RelativeSource={RelativeSource AncestorType=DataGrid}`로 올라가 `DataContext.ShowDetailCommand`를 찾고, `CommandParameter="{Binding}"`로 현재 행 데이터를 넘겨주어야 합니다.

### 편집 가능한 `DataGridComboBoxColumn` 주의점

`DataGrid` 열은 시각적 트리(Visual Tree)의 자식이 아니라 논리적 구조에만 속하기 때문에, `DataGridComboBoxColumn.ItemsSource`에 일반 `{Binding Categories}`를 쓰면 `DataContext`를 찾지 못합니다. 이 때문에 `StaticResource`로 배열/컬렉션을 제공하거나 `x:Reference` 또는 `BindingProxy` 패턴을 사용합니다.

---

## 10.5 CollectionViewSource와 ICollectionView

원본 `ObservableCollection<T>`를 직접 정렬하거나 필터링해 항목을 지워버리면, 필터 조건을 해제했을 때 원본 데이터를 다시 불러와야 합니다. WPF는 이 문제를 해결하기 위해 원본 컬렉션을 감싸는 **뷰(View) 계층**인 **`ICollectionView`**를 제공합니다.

모든 `ItemsControl`이 컬렉션에 바인딩되면 WPF는 자동으로 기본 `ICollectionView`를 생성합니다. 이를 통해 **원본을 전혀 수정하지 않고** 다음 작업을 수행할 수 있습니다.

- **정렬(Sorting)**: `SortDescriptions`
- **필터링(Filtering)**: `Filter` 콜백 (`Predicate<object>`)
- **그룹화(Grouping)**: `GroupDescriptions`
- **현재 항목 추적(Currency)**: `CurrentItem`, `MoveCurrentToNext()`

### C# 코드에서 정렬·필터·그룹화 적용하기

```csharp
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Windows.Data;

namespace CollectionDemo;

public class TaskListViewModel : INotifyPropertyChanged
{
    public ObservableCollection<TaskItem> Tasks { get; } = new();
    public ICollectionView TasksView { get; }

    private string _searchText = string.Empty;
    private bool _hideCompleted;

    public event PropertyChangedEventHandler? PropertyChanged;

    public string SearchText
    {
        get => _searchText;
        set
        {
            if (_searchText == value) return;
            _searchText = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(SearchText)));
            TasksView.Refresh(); // 필터 재평가
        }
    }

    public bool HideCompleted
    {
        get => _hideCompleted;
        set
        {
            if (_hideCompleted == value) return;
            _hideCompleted = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(HideCompleted)));
            TasksView.Refresh();
        }
    }

    public TaskListViewModel()
    {
        // 기본 컬렉션 뷰 획득
        TasksView = CollectionViewSource.GetDefaultView(Tasks);

        // 1) 정렬: 우선순위 오름차순, 같은 우선순위면 마감일 오름차순
        TasksView.SortDescriptions.Add(new SortDescription(nameof(TaskItem.Priority), ListSortDirection.Ascending));
        TasksView.SortDescriptions.Add(new SortDescription(nameof(TaskItem.DueDate), ListSortDirection.Ascending));

        // 2) 그룹화: Category 기준
        TasksView.GroupDescriptions.Add(new PropertyGroupDescription(nameof(TaskItem.Category)));

        // 3) 필터
        TasksView.Filter = FilterTask;
    }

    private bool FilterTask(object obj)
    {
        if (obj is not TaskItem task) return false;

        if (HideCompleted && task.IsDone)
            return false;

        if (!string.IsNullOrWhiteSpace(SearchText) &&
            !task.Title.Contains(SearchText, StringComparison.OrdinalIgnoreCase))
        {
            return false;
        }

        return true;
    }
}
```

### XAML에서 그룹 헤더 스타일링하기

`GroupDescriptions`가 설정된 `ICollectionView`를 `DataGrid`나 `ListBox`에 바인딩하고 `GroupStyle`을 정의하면 깔끔한 접기/펼치기 그룹 UI를 만들 수 있습니다.

```xml
<DataGrid ItemsSource="{Binding TasksView}" AutoGenerateColumns="False">
    <DataGrid.GroupStyle>
        <GroupStyle>
            <GroupStyle.ContainerStyle>
                <Style TargetType="{x:Type GroupItem}">
                    <Setter Property="Template">
                        <Setter.Value>
                            <ControlTemplate TargetType="{x:Type GroupItem}">
                                <Expander IsExpanded="True" Margin="0,4,0,2">
                                    <Expander.Header>
                                        <StackPanel Orientation="Horizontal">
                                            <TextBlock Text="{Binding Name}" FontWeight="Bold" FontSize="13" />
                                            <TextBlock Text="{Binding ItemCount, StringFormat=' ({0}건)'}"
                                                       Foreground="#64748B" Margin="4,0,0,0" />
                                        </StackPanel>
                                    </Expander.Header>
                                    <ItemsPresenter />
                                </Expander>
                            </ControlTemplate>
                        </Setter.Value>
                    </Setter>
                </Style>
            </GroupStyle.ContainerStyle>
        </GroupStyle>
    </DataGrid.GroupStyle>
</DataGrid>
```

> **성능 참고**: `GroupStyle`을 `DataGrid`나 `ListBox`에 적용하면 기본적으로 UI 가상화(Virtualization)가 꺼질 수 있습니다. 수만 건의 데이터를 그룹화해 표시할 때는 .NET 4.5+에서 지원하는 `VirtualizingPanel.IsVirtualizingWhenGrouping="True"` 속성을 함께 설정해야 스크롤 성능이 유지됩니다.

### XAML의 `CollectionViewSource` 선언

코드 없이 XAML 리소스만으로 정렬과 그룹화를 선언하고 싶다면 `CollectionViewSource`를 사용합니다.

```xml
<Window.Resources>
    <CollectionViewSource x:Key="SortedTasks" Source="{Binding Tasks}">
        <CollectionViewSource.SortDescriptions>
            <scm:SortDescription PropertyName="DueDate" Direction="Ascending" />
        </CollectionViewSource.SortDescriptions>
        <CollectionViewSource.GroupDescriptions>
            <PropertyGroupDescription PropertyName="Category" />
        </CollectionViewSource.GroupDescriptions>
    </CollectionViewSource>
</Window.Resources>

<ListBox ItemsSource="{Binding Source={StaticResource SortedTasks}}" />
```

(`scm` 네임스페이스는 `clr-namespace:System.ComponentModel;assembly=WindowsBase`입니다.)

---

## 10.6 DataTemplateSelector로 조건부 템플릿 선택

목록 안의 항목 종류에 따라 서로 다른 디자인을 적용하고 싶을 때(예: 채팅 메시지의 "내 메시지" vs "상대방 메시지", 우선순위가 높은 경고 카드 vs 일반 카드) `DataTemplateSelector`를 상속합니다.

```csharp
using System.Windows;
using System.Windows.Controls;

namespace CollectionDemo;

public class TaskTemplateSelector : DataTemplateSelector
{
    public DataTemplate? HighPriorityTemplate { get; set; }
    public DataTemplate? NormalTemplate { get; set; }

    public override DataTemplate? SelectTemplate(object item, DependencyObject container)
    {
        if (item is TaskItem task && task.Priority == 1)
        {
            return HighPriorityTemplate;
        }

        return NormalTemplate;
    }
}
```

XAML에서 `ItemTemplateSelector`에 연결해 사용하면 됩니다.

---

## 요약

- `ObservableCollection<T>`는 항목의 추가·삭제·이동을 UI에 자동 통지합니다. 개별 항목의 프로퍼티 변경까지 반영하려면 항목 클래스도 `INotifyPropertyChanged`를 구현해야 합니다.
- 단순 목록은 `ListBox`, 가벼운 열 목록은 `ListView` + `GridView`, 인라인 편집과 복합 열이 필요한 업무용 표는 `DataGrid`를 선택합니다.
- `DataTemplate`으로 항목의 시각 구조를 자유롭게 설계하고, `DataTemplateSelector`로 항목 조건에 따라 다른 템플릿을 선택할 수 있습니다.
- `DataGrid`는 `AutoGenerateColumns="False"`로 열을 명시적으로 제어하며, 행 안의 버튼에서 ViewModel 커맨드를 호출할 때는 `RelativeSource AncestorType=DataGrid`를 활용합니다.
- `ICollectionView`와 `CollectionViewSource`는 원본 컬렉션을 훼손하지 않고 정렬(`SortDescriptions`), 필터링(`Filter`), 그룹화(`GroupDescriptions`)를 제공합니다.

## 연습문제

1. **항목 변경 알림 확인**: `TaskItem`이 `INotifyPropertyChanged`를 구현하지 않은 상태와 구현한 상태를 비교해, 코드에서 `Tasks[0].Title = "수정됨"`을 실행했을 때 `DataGrid` 화면이 어떻게 다르게 반응하는지 테스트해 보세요.
2. **실시간 필터 & 완료 숨기기**: `TextBox`(검색어)와 `CheckBox`(완료 항목 숨기기)를 `ICollectionView.Filter`에 연결해 `TasksView.Refresh()`로 실시간 필터링되는 화면을 만들어 보세요.
3. **그룹화 및 건수 표시**: `Category` 기준으로 그룹화하고, 각 그룹 헤더에 카테고리 이름과 항목 건수를 `Expander`로 표시하는 `ListBox` 또는 `DataGrid`를 작성해 보세요.
4. **행 삭제 버튼 열 추가**: `DataGridTemplateColumn`에 "삭제" 버튼을 추가하고, 클릭 시 `RelativeSource`를 통해 ViewModel의 삭제 로직으로 해당 행을 `ObservableCollection<T>`에서 제거해 보세요.
5. **조건부 템플릿 선택기**: `Priority == 1`인 긴급 작업은 붉은색 왼쪽 강조 바가 있는 카드 디자인으로, 나머지는 기본 카드 디자인으로 렌더링하는 `TaskTemplateSelector`를 구현해 보세요.

---

📖 [◀ 이전: 9장. 데이터 바인딩 완벽 가이드](ch09-데이터바인딩완벽가이드.md) | [목차](00-목차.md) | [다음: 11장. MVVM 패턴과 CommunityToolkit.Mvvm ▶](ch11-MVVM패턴과CommunityToolkitMvvm.md)
