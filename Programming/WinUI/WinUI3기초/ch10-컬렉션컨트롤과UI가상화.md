# 10장. 컬렉션 컨트롤과 UI 가상화

📖 [◀ 이전: 9장. x:Bind 컴파일 바인딩 완벽 가이드](ch09-xBind컴파일바인딩완벽가이드.md) | [목차](00-목차.md) | [다음: 11장. MVVM 패턴과 CommunityToolkit.Mvvm ▶](ch11-MVVM패턴과CommunityToolkitMvvm.md)

---

현대의 데스크톱 앱은 파일 목록, 채팅 로그, 사진 갤러리, 대시보드 카드처럼 수많은 항목을 스크롤로 탐색합니다. 만약 데이터 10,000건에 대해 XAML 컨트롤을 한꺼번에 10,000개 생성하면 앱이 몇 초간 멈추고 메모리가 급증합니다. WinUI 3의 컬렉션 컨트롤들은 **UI 가상화(UI Virtualization)**를 통해 현재 화면(뷰포트)에 보이는 항목과 그 주변 버퍼만 생성하고, 스크롤될 때마다 컨테이너를 재활용해 60fps 이상의 부드러운 스크롤을 유지합니다.

이 장에서는 `ListView`, `GridView`, `ItemsRepeater`, `ItemsView`의 특징과 선택 기준을 정리하고, `DataTemplateSelector`, `ObservableCollection<T>`, 그리고 가상화를 깨뜨리는 흔한 안티 패턴을 실전 예제와 함께 살펴봅니다.

---

## 10.1 WinUI 3 컬렉션 컨트롤 한눈에 비교하기

WinUI 3는 용도에 따라 네 가지 대표 컬렉션 컨트롤을 제공합니다. 과거 UWP 초기에는 `ListView`/`GridView`가 중심이었지만, Windows App SDK에서는 유연한 레이아웃과 성능을 갖춘 `ItemsRepeater`와 통합형 최신 컨트롤인 `ItemsView`까지 선택지가 넓어졌습니다.

| 컨트롤 | 기본 레이아웃 | 내장 선택(Selection) | 내장 스크롤 | UI 가상화 | 추천 용도 |
| --- | --- | --- | --- | --- | --- |
| `ListView` | 세로 목록 (`ItemsStackPanel`) | 단일/다중/확장 | 있음 | 있음 | 설정 목록, 채팅, 메일 리스트 |
| `GridView` | 격자 (`ItemsWrapGrid`) | 단일/다중/확장 | 있음 | 있음 | 사진 썸네일, 앱 타일 갤러리 |
| `ItemsRepeater` | 커스텀 (`StackLayout`, `UniformGridLayout` 등) | 없음 (직접 구현) | 없음 (`ScrollViewer` 필요) | 있음 | 중첩 리스트, 비정형/커스텀 카드 |
| `ItemsView` | 교체 가능 (`StackLayout`, `UniformGridLayout`, `LinedFlowLayout`) | 단일/다중/확장 | 있음 | 있음 | 최신 갤러리, 레이아웃 전환 UI |

> **참고**: `ListView`와 `GridView`는 여전히 가장 안정적이고 문서가 풍부합니다. 반면 목록/격자 뷰 전환 버튼이 필요하거나 `LinedFlowLayout` 같은 고급 레이아웃을 쓰고 싶다면 `ItemsView`가 간결합니다.

---

## 10.2 `ObservableCollection<T>`로 동적 목록 바인딩하기

`List<T>`를 `ItemsSource`에 바인딩하면 초기 항목은 보이지만, 이후 `Add()`나 `Remove()`를 호출해도 UI는 변화하지 않습니다. 동적으로 항목이 추가·삭제·이동될 때는 `INotifyCollectionChanged`를 구현한 **`ObservableCollection<T>`**를 사용해야 합니다.

```csharp
// Models/NoteItem.cs
namespace WinUI3CollectionDemo.Models;

public enum NoteKind
{
    Text,
    Checklist,
    Image
}

public sealed class NoteItem
{
    public string Id { get; init; } = Guid.NewGuid().ToString("N");
    public string Title { get; set; } = string.Empty;
    public string Summary { get; set; } = string.Empty;
    public NoteKind Kind { get; set; } = NoteKind.Text;
    public bool IsPinned { get; set; }
    public DateTime UpdatedAt { get; set; } = DateTime.Now;
}
```

```csharp
// ViewModels/NotesViewModel.cs
using System.Collections.ObjectModel;
using WinUI3CollectionDemo.Models;

namespace WinUI3CollectionDemo.ViewModels;

public sealed class NotesViewModel
{
    public ObservableCollection<NoteItem> Notes { get; } =
    [
        new NoteItem { Title = "릴리스 체크리스트", Summary = "MSIX 서명 및 버전 확인", Kind = NoteKind.Checklist, IsPinned = true },
        new NoteItem { Title = "아키텍처 메모", Summary = "DI 컨테이너와 내비게이션 서비스 분리", Kind = NoteKind.Text },
        new NoteItem { Title = "UI 시안 캡처", Summary = "Mica 배경 라이트/다크 비교", Kind = NoteKind.Image }
    ];

    public void AddQuickNote()
    {
        Notes.Insert(0, new NoteItem
        {
            Title = $"새 메모 #{Notes.Count + 1}",
            Summary = $"{DateTime.Now:HH:mm:ss}에 생성됨",
            Kind = NoteKind.Text
        });
    }

    public void RemoveNote(NoteItem? item)
    {
        if (item is not null)
            Notes.Remove(item);
    }
}
```

> **주의**: `ObservableCollection<T>`는 **항목의 추가/삭제**는 알리지만, 개별 항목 내부 속성(`Title` 등)이 바뀐 것은 알리지 않습니다. 항목 내부 값까지 실시간으로 UI에 반영하려면 `NoteItem` 자체도 `INotifyPropertyChanged`를 구현해야 합니다.

### 대량 추가 시 성능 팁

`ObservableCollection<T>`에 루프로 1,000건을 `Add()`하면 `CollectionChanged` 이벤트가 1,000번 발생해 UI 레이아웃이 반복적으로 계산됩니다. 초기 데이터나 필터 결과를 통째로 바꿀 때는 새 컬렉션 인스턴스를 만들어 통째로 교체하거나, `AddRange` 패턴으로 이벤트를 한 번만 발생시키는 전용 컬렉션을 사용하는 것이 훨씬 빠릅니다.

---

## 10.3 `ListView`와 `GridView` 실전 사용법

`ListView`는 세로 목록과 항목 선택, 재정렬(`CanReorderItems`), 스와이프 등 데스크톱 앱에서 필요한 기능을 두루 갖추고 있습니다.

```xml
<!-- Pages/NotesListPage.xaml -->
<Grid RowDefinitions="Auto,*" Padding="24" RowSpacing="12">
    <StackPanel Orientation="Horizontal" Spacing="8">
        <Button Content="메모 추가" Click="{x:Bind ViewModel.AddQuickNote}" />
        <TextBlock Text="{x:Bind ViewModel.Notes.Count, Mode=OneWay}"
                   VerticalAlignment="Center"
                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
    </StackPanel>

    <ListView Grid.Row="1"
              ItemsSource="{x:Bind ViewModel.Notes}"
              SelectionMode="Single"
              IsItemClickEnabled="True"
              ItemClick="NotesListView_ItemClick">
        <ListView.ItemTemplate>
            <DataTemplate x:DataType="models:NoteItem">
                <Grid ColumnDefinitions="*,Auto" Padding="0,8">
                    <StackPanel Spacing="2">
                        <TextBlock Text="{x:Bind Title}"
                                   Style="{StaticResource BodyStrongTextBlockStyle}" />
                        <TextBlock Text="{x:Bind Summary}"
                                   Foreground="{ThemeResource TextFillColorSecondaryBrush}"
                                   TextTrimming="CharacterEllipsis" />
                    </StackPanel>
                    <FontIcon Grid.Column="1"
                              Glyph="&#xE718;"
                              FontSize="14"
                              Visibility="{x:Bind IsPinned}"
                              Foreground="{ThemeResource AccentTextFillColorPrimaryBrush}"
                              VerticalAlignment="Center" />
                </Grid>
            </DataTemplate>
        </ListView.ItemTemplate>
    </ListView>
</Grid>
```

`GridView`는 이미지 갤러리나 대시보드 타일처럼 가로로 흐르다가 다음 줄로 줄바꿈되는 레이아웃에 적합합니다.

```xml
<GridView ItemsSource="{x:Bind ViewModel.Notes}" SelectionMode="None">
    <GridView.ItemTemplate>
        <DataTemplate x:DataType="models:NoteItem">
            <Border Width="220" Height="120" Margin="4" Padding="14"
                    CornerRadius="8"
                    Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                    BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                    BorderThickness="1">
                <StackPanel Spacing="6">
                    <TextBlock Text="{x:Bind Title}"
                               Style="{StaticResource BodyStrongTextBlockStyle}"
                               TextTrimming="CharacterEllipsis" />
                    <TextBlock Text="{x:Bind Summary}"
                               TextWrapping="Wrap"
                               MaxLines="3"
                               Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                </StackPanel>
            </Border>
        </DataTemplate>
    </GridView.ItemTemplate>
</GridView>
```

> **팁**: `ListView`나 `GridView`에서 항목을 클릭해 상세 페이지로 이동하려면 `SelectionChanged`보다 `IsItemClickEnabled="True"` + `ItemClick` 이벤트 조합이 자연스럽습니다. `SelectionChanged`는 이미 선택된 항목을 다시 클릭해도 발생하지 않기 때문입니다.

---

## 10.4 `ItemsRepeater`와 커스텀 레이아웃

`ItemsRepeater`는 선택 상태나 스크롤 뷰어를 강제하지 않는 가벼운 가상화 엔진입니다. 다른 콘텐츠와 함께 하나의 `ScrollViewer` 안에서 스크롤되거나, 중첩 리스트, 혹은 독창적인 레이아웃(`UniformGridLayout`, `StackLayout`)을 구성할 때 강력한 성능을 발휘합니다.

```xml
<ScrollViewer VerticalScrollBarVisibility="Auto">
    <StackPanel Spacing="16" Padding="24">
        <TextBlock Text="추천 카드" Style="{StaticResource SubtitleTextBlockStyle}" />

        <ItemsRepeater ItemsSource="{x:Bind ViewModel.Notes}">
            <ItemsRepeater.Layout>
                <UniformGridLayout MinItemWidth="220"
                                   MinItemHeight="110"
                                   MinColumnSpacing="12"
                                   MinRowSpacing="12"
                                   ItemsStretch="Fill" />
            </ItemsRepeater.Layout>
            <ItemsRepeater.ItemTemplate>
                <DataTemplate x:DataType="models:NoteItem">
                    <Border Padding="14"
                            CornerRadius="8"
                            Background="{ThemeResource LayerFillColorDefaultBrush}"
                            BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                            BorderThickness="1">
                        <StackPanel Spacing="4">
                            <TextBlock Text="{x:Bind Title}"
                                       Style="{StaticResource BodyStrongTextBlockStyle}" />
                            <TextBlock Text="{x:Bind Summary}"
                                       TextWrapping="Wrap"
                                       Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                        </StackPanel>
                    </Border>
                </DataTemplate>
            </ItemsRepeater.ItemTemplate>
        </ItemsRepeater>
    </StackPanel>
</ScrollViewer>
```

`ItemsRepeater`는 자체 스크롤 기능이 없으므로 바깥을 반드시 `ScrollViewer`로 감싸야 가상화가 정상적으로 동작합니다.

---

## 10.5 `ItemsView`: 최신 통합 컬렉션 컨트롤

Windows App SDK에 추가된 `ItemsView`는 `ItemsRepeater`의 유연한 레이아웃과 `ListView`/`GridView`의 내장 스크롤·선택·애니메이션을 하나로 결합한 컨트롤입니다. 항목 컨테이너로 `ItemContainer`를 사용하며, 런타임에 `Layout` 속성만 교체해 목록 뷰와 격자 뷰를 부드럽게 전환할 수 있습니다.

```xml
<ItemsView x:Name="NotesItemsView"
           ItemsSource="{x:Bind ViewModel.Notes}"
           SelectionMode="Single"
           IsItemInvokedEnabled="True"
           ItemInvoked="NotesItemsView_ItemInvoked">
    <ItemsView.Layout>
        <StackLayout Spacing="6" />
    </ItemsView.Layout>
    <ItemsView.ItemTemplate>
        <DataTemplate x:DataType="models:NoteItem">
            <ItemContainer>
                <Grid Padding="12,10" ColumnDefinitions="*,Auto">
                    <StackPanel Spacing="2">
                        <TextBlock Text="{x:Bind Title}"
                                   Style="{StaticResource BodyStrongTextBlockStyle}" />
                        <TextBlock Text="{x:Bind Summary}"
                                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                    </StackPanel>
                </Grid>
            </ItemContainer>
        </DataTemplate>
    </ItemsView.ItemTemplate>
</ItemsView>
```

코드 비하인드에서 레이아웃을 즉시 전환하는 예제입니다.

```csharp
private void SwitchToGridView()
{
    NotesItemsView.Layout = new UniformGridLayout
    {
        MinItemWidth = 220,
        MinItemHeight = 120,
        MinColumnSpacing = 12,
        MinRowSpacing = 12
    };
}

private void SwitchToListView()
{
    NotesItemsView.Layout = new StackLayout { Spacing = 6 };
}
```

---

## 10.6 `DataTemplateSelector`로 항목별 다른 UI 렌더링하기

메모 앱이나 채팅 앱에서는 항목 종류에 따라 완전히 다른 디자인을 보여 주어야 할 때가 많습니다. 이때 `DataTemplateSelector`를 상속하면 데이터 타입이나 속성 값에 따라 적절한 `DataTemplate`을 동적으로 선택할 수 있습니다.

```csharp
// Selectors/NoteTemplateSelector.cs
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using WinUI3CollectionDemo.Models;

namespace WinUI3CollectionDemo.Selectors;

public sealed class NoteTemplateSelector : DataTemplateSelector
{
    public DataTemplate? TextTemplate { get; set; }
    public DataTemplate? ChecklistTemplate { get; set; }
    public DataTemplate? ImageTemplate { get; set; }

    protected override DataTemplate? SelectTemplateCore(object item, DependencyObject container)
    {
        if (item is NoteItem note)
        {
            return note.Kind switch
            {
                NoteKind.Checklist => ChecklistTemplate,
                NoteKind.Image => ImageTemplate,
                _ => TextTemplate
            };
        }

        return base.SelectTemplateCore(item, container);
    }
}
```

XAML 리소스에 각 템플릿과 `NoteTemplateSelector`를 등록하고 `ItemTemplateSelector` 속성에 지정합니다.

```xml
<Page.Resources>
    <DataTemplate x:Key="TextNoteTemplate" x:DataType="models:NoteItem">
        <StackPanel Padding="0,8">
            <TextBlock Text="{x:Bind Title}" Style="{StaticResource BodyStrongTextBlockStyle}" />
            <TextBlock Text="{x:Bind Summary}" Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
        </StackPanel>
    </DataTemplate>

    <DataTemplate x:Key="ChecklistNoteTemplate" x:DataType="models:NoteItem">
        <StackPanel Orientation="Horizontal" Spacing="8" Padding="0,8">
            <FontIcon Glyph="&#xE762;" Foreground="{ThemeResource AccentTextFillColorPrimaryBrush}" />
            <TextBlock Text="{x:Bind Title}" VerticalAlignment="Center" />
        </StackPanel>
    </DataTemplate>

    <DataTemplate x:Key="ImageNoteTemplate" x:DataType="models:NoteItem">
        <StackPanel Orientation="Horizontal" Spacing="8" Padding="0,8">
            <FontIcon Glyph="&#xEB9F;" Foreground="{ThemeResource SystemFillColorSuccessBrush}" />
            <TextBlock Text="{x:Bind Title}" VerticalAlignment="Center" />
        </StackPanel>
    </DataTemplate>

    <selectors:NoteTemplateSelector
        x:Key="NoteTemplateSelector"
        TextTemplate="{StaticResource TextNoteTemplate}"
        ChecklistTemplate="{StaticResource ChecklistNoteTemplate}"
        ImageTemplate="{StaticResource ImageNoteTemplate}" />
</Page.Resources>

<ListView ItemsSource="{x:Bind ViewModel.Notes}"
          ItemTemplateSelector="{StaticResource NoteTemplateSelector}" />
```

---

## 10.7 UI 가상화를 깨뜨리는 흔한 실수와 최적화

컬렉션 컨트롤은 기본적으로 UI 가상화를 활성화하지만, **부모 패널이 무한 높이를 주면** 화면에 보이는 영역이 얼마인지 계산할 수 없어 모든 항목을 한꺼번에 생성합니다.

### 가상화가 깨지는 대표 패턴

1. **`StackPanel` 안에 `ListView` 넣기**: `StackPanel`은 자식에게 높이 제한(`Infinity`)을 전달합니다.
2. **`ScrollViewer` 안에 `ListView` 넣기**: 이중 스크롤이 생기며 `ListView`가 전체 높이를 차지하려 합니다.
3. **`ItemsPanel`을 일반 `StackPanel`로 교체하기**: `ItemsStackPanel` 대신 일반 `StackPanel`을 넣으면 가상화가 꺼집니다.

```xml
<!-- 나쁜 예: StackPanel이 무한 높이를 주어 가상화가 해제됨 -->
<StackPanel>
    <TextBlock Text="목록" />
    <ListView ItemsSource="{x:Bind ViewModel.LargeItems}" />
</StackPanel>

<!-- 좋은 예: Grid의 * 행이 남은 뷰포트 높이를 정확히 제한함 -->
<Grid RowDefinitions="Auto,*">
    <TextBlock Text="목록" />
    <ListView Grid.Row="1" ItemsSource="{x:Bind ViewModel.LargeItems}" />
</Grid>
```

### 추가 최적화 체크리스트

- `DataTemplate` 내부 시각 트리 깊이를 얇게 유지합니다. 불필요한 중첩 `Grid`/`Border`를 줄이면 컨테이너 재활용 비용이 크게 줄어듭니다.
- `DataTemplate`에서는 `{Binding}` 대신 `{x:Bind}`를 사용합니다.
- 수천 건 이상의 목록에서 실시간으로 바뀌지 않는 텍스트는 `Mode=OneTime`(기본값)으로 둡니다.
- `ListView`에서는 `ContainerContentChanging` 이벤트와 `x:Phase`를 활용해 이미지 등 무거운 요소의 로딩을 지연시킬 수 있습니다.

---

## 요약

- WinUI 3의 대표 컬렉션 컨트롤은 `ListView`, `GridView`, `ItemsRepeater`, `ItemsView`이며, 모두 UI 가상화를 지원합니다.
- 동적인 항목 추가·삭제를 UI에 반영하려면 `ObservableCollection<T>`를 사용하고, 항목 내부 속성 갱신에는 `INotifyPropertyChanged`를 함께 구현합니다.
- `ItemsRepeater`는 자체 스크롤·선택이 없는 가벼운 가상화 컨트롤이므로 `ScrollViewer`와 함께 사용합니다.
- `ItemsView`는 `Layout`을 런타임에 교체할 수 있는 최신 통합 컨트롤로, 목록/격자 전환 UI에 적합합니다.
- `DataTemplateSelector`를 사용하면 항목의 타입이나 속성에 따라 서로 다른 `DataTemplate`을 유연하게 적용할 수 있습니다.
- `ListView`를 `StackPanel`이나 `ScrollViewer` 안에 넣으면 UI 가상화가 깨지므로 반드시 `Grid`의 `*` 행처럼 높이가 제한된 컨테이너에 배치해야 합니다.

---

## 연습문제

1. `ListView`와 `ItemsView`의 공통점과 차이점을 설명하고, 각각 어떤 화면에 적합한지 예를 들어 보세요.
2. 10,000건의 더미 데이터를 `ListView`에 바인딩할 때, `StackPanel` 내부에 둔 경우와 `Grid`의 `*` 행에 둔 경우의 메모리/초기 렌더링 차이를 직접 테스트해 보세요.
3. `NoteItem`에 `IsCompleted` 속성과 `INotifyPropertyChanged`를 추가하고, `ListView`에서 체크박스를 토글할 때 항목 스타일이나 배지가 갱신되도록 구현해 보세요.
4. `ItemsView` 상단에 "목록" / "격자" 토글 버튼을 배치해 `StackLayout`과 `UniformGridLayout` 사이를 전환하는 페이지를 만들어 보세요.
5. `DataTemplateSelector`를 확장해 `IsPinned == true`인 메모는 항상 강조된 카드 템플릿으로 표시되도록 수정해 보세요.

---

📖 [◀ 이전: 9장. x:Bind 컴파일 바인딩 완벽 가이드](ch09-xBind컴파일바인딩완벽가이드.md) | [목차](00-목차.md) | [다음: 11장. MVVM 패턴과 CommunityToolkit.Mvvm ▶](ch11-MVVM패턴과CommunityToolkitMvvm.md)
