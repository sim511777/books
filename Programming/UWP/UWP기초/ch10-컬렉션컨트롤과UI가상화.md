# 10장. 컬렉션 컨트롤과 UI 가상화

📖 [◀ 이전: 9장. x:Bind와 데이터 바인딩 심화](ch09-xBind와데이터바인딩심화.md) | [목차](00-목차.md) | [다음: 11장. UWP에서의 MVVM 패턴 ▶](ch11-UWP에서의MVVM패턴.md)

---

대부분의 데스크톱·모바일 앱은 메모 목록, 메일함, 사진 갤러리, 검색 결과처럼 **데이터 컬렉션**을 화면에 표시합니다. 항목이 10개일 때는 어떤 방식으로 그려도 문제없지만, 10,000개나 100,000개로 늘어나면 UI 컨테이너를 한 번에 생성하는 즉시 메모리가 폭증하고 앱이 멈추게 됩니다.

UWP의 `ListView`와 `GridView`는 이 문제를 **UI 가상화(UI Virtualization)**와 **컨테이너 재활용(Container Recycling)**으로 해결합니다. 이 장에서는 `ListView`/`GridView`의 핵심 구조와 `DataTemplate`, 변경 알림을 제공하는 `ObservableCollection<T>`, 가상화를 깨뜨리는 흔한 함정, 그리고 대용량 데이터를 스크롤에 맞춰 점진적으로 불러오는 `ISupportIncrementalLoading`까지 실전 예제와 함께 살펴봅니다.

---

## 10.1 `ListView`와 `GridView` 선택 기준

두 컨트롤은 모두 `ListViewBase`를 상속하며 선택, 드래그 앤 드롭, 그룹화, UI 가상화 기능을 공통으로 제공합니다. 차이는 기본 배치 패널(`ItemsPanel`)에 있습니다.

| 컨트롤 | 기본 `ItemsPanel` | 적합한 UI 패턴 |
| --- | --- | --- |
| `ListView` | `ItemsStackPanel` (세로 단일 열) | 메일 목록, 채팅, 설정 리스트, 작업 목록 |
| `GridView` | `ItemsWrapGrid` (가로/세로 격자) | 사진 앨범, 앱 스토어 카드, 파일 타일 |

### 기본 구성과 선택 모드

`SelectionMode` 속성을 통해 단일 선택(`Single`), 다중 선택(`Multiple`), 확장 선택(`Extended`, Shift/Ctrl 키 지원), 선택 불가(`None`)를 손쉽게 전환할 수 있습니다.

```xml
<ListView x:Name="NoteListView"
          ItemsSource="{x:Bind Notes, Mode=OneWay}"
          SelectedItem="{x:Bind SelectedNote, Mode=TwoWay}"
          SelectionMode="Single"
          IsItemClickEnabled="True"
          ItemClick="NoteListView_ItemClick"
          ItemTemplate="{StaticResource NoteItemTemplate}" />
```

> **참고**: `ListView`에서 항목을 클릭해 상세 페이지로 이동하는 마스터-디테일 패턴에서는 `SelectionChanged`보다 `IsItemClickEnabled="True"`와 `ItemClick` 이벤트를 사용하는 편이 자연스럽습니다. 선택 상태를 유지하지 않고도 같은 항목을 다시 클릭할 수 있기 때문입니다.

---

## 10.2 `ObservableCollection<T>`와 동적 갱신

일반 `List<T>`에 항목을 추가(`Add`)하거나 삭제(`Remove`)해도 `ListView`는 변경 사실을 알지 못합니다. 컬렉션의 구조 변경을 UI에 자동으로 알리려면 `INotifyCollectionChanged`를 구현한 `ObservableCollection<T>`를 사용해야 합니다.

```csharp
using System;
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace CollectionDemo.Models
{
    public class NoteItem : INotifyPropertyChanged
    {
        private string _title;
        private bool _isPinned;

        public string Id { get; } = Guid.NewGuid().ToString("N");
        public string Preview { get; set; }
        public DateTime ModifiedAt { get; set; } = DateTime.Now;

        public string Title
        {
            get => _title;
            set
            {
                if (_title == value) return;
                _title = value;
                OnPropertyChanged();
            }
        }

        public bool IsPinned
        {
            get => _isPinned;
            set
            {
                if (_isPinned == value) return;
                _isPinned = value;
                OnPropertyChanged();
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        private void OnPropertyChanged([CallerMemberName] string name = null)
            => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
    }
}
```

### 두 가지 알림을 구분해야 합니다

- **`ObservableCollection<T>` (`INotifyCollectionChanged`)**: 항목이 **추가·삭제·이동·초기화**될 때 UI에 알립니다.
- **`INotifyPropertyChanged`**: 컬렉션 안의 **개별 항목 속성**(`Title`, `IsPinned` 등)이 바뀔 때 해당 행의 UI만 갱신합니다.

```csharp
public ObservableCollection<NoteItem> Notes { get; } = new ObservableCollection<NoteItem>();

private void AddNoteButton_Click(object sender, RoutedEventArgs e)
{
    Notes.Insert(0, new NoteItem
    {
        Title = $"새 메모 {Notes.Count + 1}",
        Preview = "방금 작성한 메모입니다.",
        ModifiedAt = DateTime.Now
    });
}
```

> **주의**: 1,000개의 항목을 한꺼번에 `Add()`로 반복 호출하면 매번 `CollectionChanged` 이벤트가 발생해 레이아웃이 1,000번 재계산됩니다. 대량 삽입 시에는 데이터를 먼저 `List<T>`로 준비한 뒤 새 `ObservableCollection<T>(list)` 인스턴스로 교체하거나, 커스텀 `AddRange` 메서드를 사용하는 것이 성능에 유리합니다.

---

## 10.3 `DataTemplate`과 `DataTemplateSelector`

컬렉션의 각 항목이 어떻게 보일지는 `DataTemplate`으로 정의합니다. `x:DataType`을 명시하면 템플릿 내부에서도 컴파일 바인딩(`x:Bind`)을 사용할 수 있습니다.

```xml
<Page.Resources>
    <DataTemplate x:Key="NoteItemTemplate" x:DataType="models:NoteItem">
        <Grid Padding="12,10" ColumnSpacing="12">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="Auto" />
            </Grid.ColumnDefinitions>

            <FontIcon Glyph="&#xE718;"
                      FontSize="16"
                      Foreground="{ThemeResource AccentTextFillColorPrimaryBrush}"
                      Visibility="{x:Bind IsPinned, Mode=OneWay}"
                      VerticalAlignment="Center" />

            <StackPanel Grid.Column="1" Spacing="2">
                <TextBlock Text="{x:Bind Title, Mode=OneWay}"
                           Style="{ThemeResource BaseTextBlockStyle}"
                           TextTrimming="CharacterEllipsis" />
                <TextBlock Text="{x:Bind Preview}"
                           Style="{ThemeResource CaptionTextBlockStyle}"
                           Foreground="{ThemeResource TextFillColorSecondaryBrush}"
                           MaxLines="1"
                           TextTrimming="CharacterEllipsis" />
            </StackPanel>

            <TextBlock Grid.Column="2"
                       Text="{x:Bind ModifiedAt.ToString('MM/dd HH:mm')}"
                       Style="{ThemeResource CaptionTextBlockStyle}"
                       Foreground="{ThemeResource TextFillColorTertiaryBrush}"
                       VerticalAlignment="Top" />
        </Grid>
    </DataTemplate>
</Page.Resources>
```

### 항목 종류에 따라 다른 템플릿 적용하기

채팅 앱의 보낸 메시지/받은 메시지처럼 같은 컬렉션 안에 서로 다른 레이아웃이 필요할 때는 `DataTemplateSelector`를 상속합니다.

```csharp
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using CollectionDemo.Models;

namespace CollectionDemo.Selectors
{
    public class NoteTemplateSelector : DataTemplateSelector
    {
        public DataTemplate PinnedTemplate { get; set; }
        public DataTemplate NormalTemplate { get; set; }

        protected override DataTemplate SelectTemplateCore(object item)
        {
            if (item is NoteItem note && note.IsPinned)
            {
                return PinnedTemplate;
            }
            return NormalTemplate;
        }
    }
}
```

```xml
<ListView ItemsSource="{x:Bind Notes, Mode=OneWay}"
          ItemTemplateSelector="{StaticResource NoteTemplateSelector}" />
```

---

## 10.4 UI 가상화(Virtualization)의 원리와 함정

UI 가상화란 **현재 화면에 보이는 항목(과 약간의 버퍼 영역)에 대해서만 XAML 컨테이너(`ListViewItem`, `GridViewItem`)를 생성하고**, 스크롤되어 화면 밖으로 나간 컨테이너는 새 데이터로 덮어써서 재활용하는 최적화 기법입니다.

### 가상화가 자동으로 깨지는 대표적인 실수

실무에서 스크롤이 뚝뚝 끊기거나 메모리 사용량이 비정상적으로 늘어나는 경우, 90% 이상은 아래 실수 중 하나입니다.

1. **`ListView`를 `ScrollViewer` 안에 넣는 경우**: `ScrollViewer`는 자식에게 무한 높이(`Infinity`)를 전달합니다. 그 결과 `ListView`는 화면에 몇 개가 들어가는지 알 수 없어 **모든 항목을 한 번에 생성**합니다.
2. **`StackPanel` 안에 `ListView`를 배치하는 경우**: 세로 방향 `StackPanel`도 자식에게 무한 높이를 줍니다. 대신 `Grid`의 `Height="*"` 행에 배치해야 합니다.
3. **`ItemsPanel`을 일반 `StackPanel`로 교체하는 경우**: 가상화 패널(`ItemsStackPanel`, `ItemsWrapGrid`) 대신 일반 `StackPanel`을 지정하면 가상화가 완전히 꺼집니다.

```xml
<!-- 잘못된 예: ScrollViewer와 StackPanel이 가상화를 깨뜨림 -->
<ScrollViewer>
    <StackPanel>
        <TextBlock Text="헤더" />
        <ListView ItemsSource="{x:Bind Notes}" />
    </StackPanel>
</ScrollViewer>

<!-- 올바른 예: Grid의 * 행이 ListView에 유한한 높이를 제공 -->
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>

    <TextBlock Grid.Row="0" Text="헤더" Padding="12" />
    <ListView Grid.Row="1"
              ItemsSource="{x:Bind Notes}"
              ItemTemplate="{StaticResource NoteItemTemplate}" />
</Grid>
```

### `ShowsScrollingPlaceholders`와 `x:Phase`

고화질 이미지나 복잡한 텍스트가 들어간 `GridView`에서 빠르게 스크롤할 때, `x:Bind`의 **`x:Phase`**를 사용하면 가벼운 배경·제목부터 먼저 렌더링하고 무거운 이미지와 부가 정보는 다음 프레임에 단계적으로 채워 스크롤 체감 성능을 크게 끌어올릴 수 있습니다.

```xml
<DataTemplate x:DataType="models:PhotoItem">
    <StackPanel Width="180" Padding="8">
        <!-- Phase 0: 즉시 렌더링되는 제목 -->
        <TextBlock Text="{x:Bind Title}" FontWeight="SemiBold" />
        <!-- Phase 1: 한 박자 뒤에 채워지는 설명 -->
        <TextBlock Text="{x:Bind Location}" x:Phase="1"
                   Style="{ThemeResource CaptionTextBlockStyle}" />
        <!-- Phase 2: 스크롤이 느려질 때 로드되는 썸네일 -->
        <Image Source="{x:Bind ThumbnailUrl}" x:Phase="2"
               Height="120" Stretch="UniformToFill" />
    </StackPanel>
</DataTemplate>
```

---

## 10.5 `ISupportIncrementalLoading`으로 증분 로딩 구현하기

수만 건의 서버 API 데이터나 로컬 DB 레코드를 한 번에 메모리에 올리는 대신, 사용자가 목록 하단에 가까워질 때마다 다음 페이지를 자동으로 가져오는 패턴을 **증분 로딩(Incremental Loading)** 또는 무한 스크롤이라고 합니다. UWP의 `ListView`와 `GridView`는 컬렉션이 `ISupportIncrementalLoading` 인터페이스를 구현하고 있기만 하면 이 동작을 기본으로 지원합니다.

핵심 멤버는 두 가지입니다.

- `bool HasMoreItems { get; }`: 더 불러올 데이터가 남아 있는지 반환합니다.
- `IAsyncOperation<LoadMoreItemsResult> LoadMoreItemsAsync(uint count)`: 요청된 개수만큼 비동기로 데이터를 가져와 컬렉션에 추가하고 실제 추가된 개수를 반환합니다.

```csharp
using System;
using System.Collections.ObjectModel;
using System.Runtime.InteropServices.WindowsRuntime;
using System.Threading;
using System.Threading.Tasks;
using Windows.Foundation;
using Windows.UI.Xaml.Data;

namespace CollectionDemo.Collections
{
    public class IncrementalNoteCollection : ObservableCollection<NoteItem>, ISupportIncrementalLoading
    {
        private readonly int _totalItems;
        private int _currentPage = 0;
        private const int PageSize = 30;
        private bool _isLoading = false;

        public IncrementalNoteCollection(int totalItems = 500)
        {
            _totalItems = totalItems;
        }

        public bool HasMoreItems => Count < _totalItems;

        public IAsyncOperation<LoadMoreItemsResult> LoadMoreItemsAsync(uint count)
        {
            return AsyncInfo.Run(token => LoadMoreInternalAsync(token));
        }

        private async Task<LoadMoreItemsResult> LoadMoreInternalAsync(CancellationToken token)
        {
            if (_isLoading || !HasMoreItems)
            {
                return new LoadMoreItemsResult { Count = 0 };
            }

            _isLoading = true;
            try
            {
                // 실제 앱에서는 이 부분에서 REST API나 SQLite 페이징 쿼리를 호출합니다.
                await Task.Delay(600, token);

                uint added = 0;
                int startIndex = _currentPage * PageSize;
                int endIndex = Math.Min(startIndex + PageSize, _totalItems);

                for (int i = startIndex; i < endIndex; i++)
                {
                    token.ThrowIfCancellationRequested();
                    Add(new NoteItem
                    {
                        Title = $"문서 #{i + 1}",
                        Preview = $"증분 로딩으로 가져온 {_currentPage + 1}페이지 항목입니다.",
                        ModifiedAt = DateTime.Now.AddMinutes(-i)
                    });
                    added++;
                }

                _currentPage++;
                return new LoadMoreItemsResult { Count = added };
            }
            finally
            {
                _isLoading = false;
            }
        }
    }
}
```

XAML 쪽에서는 `DataFetchSize`와 `IncrementalLoadingThreshold`로 언제 미리 다음 페이지를 요청할지 미세 조정할 수 있습니다.

```xml
<ListView ItemsSource="{x:Bind IncrementalNotes}"
          ItemTemplate="{StaticResource NoteItemTemplate}"
          IncrementalLoadingTrigger="Edge"
          IncrementalLoadingThreshold="2"
          DataFetchSize="2" />
```

---

## 10.6 `GridView` 반응형 카드 배치와 `CollectionViewSource` 그룹화

`GridView`에서는 `ItemsWrapGrid`의 `Orientation`과 `ItemWidth`/`ItemHeight`를 조절해 깔끔한 카드 레이아웃을 만들 수 있습니다. 또한 데이터를 카테고리별로 묶어 표시해야 할 때는 `CollectionViewSource`를 사용합니다.

```xml
<Page.Resources>
    <CollectionViewSource x:Name="GroupedNotesViewSource"
                          IsSourceGrouped="True"
                          Source="{x:Bind NoteGroups, Mode=OneWay}" />
</Page.Resources>

<ListView ItemsSource="{x:Bind GroupedNotesViewSource.View, Mode=OneWay}"
          ItemTemplate="{StaticResource NoteItemTemplate}">
    <ListView.GroupStyle>
        <GroupStyle>
            <GroupStyle.HeaderTemplate>
                <DataTemplate x:DataType="models:NoteGroup">
                    <TextBlock Text="{x:Bind Key}"
                               Style="{ThemeResource SubtitleTextBlockStyle}"
                               Padding="12,16,12,4" />
                </DataTemplate>
            </GroupStyle.HeaderTemplate>
        </GroupStyle>
    </ListView.GroupStyle>
</ListView>
```

그룹 데이터를 만드는 모델은 `IEnumerable<T>`(또는 `ObservableCollection<T>`)를 상속하고 `Key` 속성을 갖는 간단한 클래스면 충분합니다.

```csharp
public class NoteGroup : ObservableCollection<NoteItem>
{
    public string Key { get; }

    public NoteGroup(string key, IEnumerable<NoteItem> items) : base(items)
    {
        Key = key;
    }
}
```

---

## 요약

- 세로 단일 열 목록은 `ListView`(`ItemsStackPanel`), 격자형 카드/갤러리 UI는 `GridView`(`ItemsWrapGrid`)를 선택합니다.
- `ObservableCollection<T>`는 항목 추가·삭제를 UI에 알리며, 개별 항목의 속성 변경을 반영하려면 항목 클래스가 `INotifyPropertyChanged`를 구현해야 합니다.
- `DataTemplate`에 `x:DataType`을 지정하면 템플릿 내부에서도 고성능 `x:Bind`를 사용할 수 있으며, 조건별 레이아웃이 필요할 때는 `DataTemplateSelector`를 활용합니다.
- `ListView`를 `ScrollViewer`나 세로 `StackPanel` 안에 넣으면 UI 가상화가 깨져 성능이 급락하므로 반드시 유한한 높이(`Grid`의 `*` 행)를 제공해야 합니다.
- `x:Phase`는 빠른 스크롤 시 가벼운 요소를 먼저 그리고 무거운 이미지를 나중에 채우는 단계적 렌더링 기법입니다.
- 대용량 데이터는 `ISupportIncrementalLoading`과 `AsyncInfo.Run`을 구현해 스크롤에 맞춘 증분 로딩으로 처리합니다.

---

## 연습문제

1. `List<T>` 대신 `ObservableCollection<T>`를 `ListView.ItemsSource`에 연결해야 하는 이유와, `INotifyPropertyChanged`와의 역할 차이를 설명하세요.
2. `ListView`가 `ScrollViewer` 내부에 배치되었을 때 발생하는 UI 가상화 문제를 설명하고, 헤더·목록·하단 버튼이 함께 있는 화면의 올바른 `Grid` XAML 구조를 작성하세요.
3. `DataTemplateSelector`를 구현하여 읽지 않은 메일은 굵은 글씨와 파란색 강조 점으로, 읽은 메일은 일반 글씨로 렌더링하는 구조를 작성하세요.
4. `ISupportIncrementalLoading` 예제에서 `_isLoading` 플래그가 왜 필요한지, 만약 없으면 어떤 버그가 생길 수 있는지 설명하세요.
5. `CollectionViewSource`의 `IsSourceGrouped="True"` 속성을 이용해 `NoteItem` 컬렉션을 `"고정된 메모"`와 `"일반 메모"` 두 그룹으로 나누는 C# 코드와 XAML을 작성하세요.

---

📖 [◀ 이전: 9장. x:Bind와 데이터 바인딩 심화](ch09-xBind와데이터바인딩심화.md) | [목차](00-목차.md) | [다음: 11장. UWP에서의 MVVM 패턴 ▶](ch11-UWP에서의MVVM패턴.md)
