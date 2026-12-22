# 7장. 페이지 내비게이션과 NavigationView

📖 [◀ 이전: 6장. 기본 컨트롤과 WinUI 2 현대 컨트롤](ch06-기본컨트롤과WinUI2현대컨트롤.md) | [목차](00-목차.md) | [다음: 8장. 스타일, 리소스와 Fluent Design ▶](ch08-스타일리소스와FluentDesign.md)

---

단일 페이지로 끝나는 간단한 유틸리티가 아니라면 대부분의 Windows 앱은 홈, 목록, 상세, 설정 같은 여러 화면을 오가는 탐색 구조를 갖습니다. UWP에서는 `Frame`이 페이지 전환과 방문 기록(Back Stack)을 담당하고, WinUI 2의 `NavigationView`가 Windows 11 표준 탐색 셸(Shell) UI를 제공합니다.

이 장에서는 `Frame.Navigate`를 이용한 페이지 이동과 파라미터 전달, 뒤로 가기 스택 관리, 페이지 전환 애니메이션을 다룹니다. 이어서 `NavigationView`로 반응형 탐색 셸을 구축하고 뒤로 가기 버튼과 선택 상태를 일관되게 동기화하는 실전 패턴을 익힙니다.

## 7.1 UWP 내비게이션 아키텍처

일반적인 UWP 앱의 시각 트리는 다음과 같은 계층으로 구성됩니다.

- **`Window.Current.Content`**: 앱의 최상위 루트 `Frame` (초기에는 `MainPage`를 로드)
- **`MainPage` (Shell 페이지)**: `NavigationView`와 본문 영역의 내부 `ContentFrame`을 보유
- **`ContentFrame` 내부의 개별 `Page`**: `HomePage`, `ProjectsPage`, `ProjectDetailPage`, `SettingsPage` 등이 필요할 때 교체됨

이 구조를 사용하면 사용자가 페이지를 이동해도 좌측 메뉴나 상단 탭(`NavigationView`)은 유지되고, 본문 영역(`ContentFrame`)만 매끄럽게 전환됩니다.

## 7.2 Frame.Navigate와 파라미터 전달

`Frame.Navigate` 메서드는 대상 페이지의 `Type`, 전달할 파라미터(`object`), 그리고 선택적 전환 애니메이션(`NavigationTransitionInfo`)을 받습니다.

```csharp
// 1. 파라미터 없이 이동
ContentFrame.Navigate(typeof(HomePage));

// 2. 단순 문자열/숫자 파라미터 전달
ContentFrame.Navigate(typeof(ProjectDetailPage), "proj-2026-01");

// 3. 사용자 정의 객체와 전환 애니메이션 전달
var navParam = new ProjectNavParam
{
    ProjectId = 42,
    Title = "포커스 메모 v2"
};

ContentFrame.Navigate(
    typeof(ProjectDetailPage),
    navParam,
    new DrillInNavigationTransitionInfo());
```

이동 대상 페이지(`ProjectDetailPage`)에서는 `OnNavigatedTo` 메서드를 재정의(override)해 파라미터를 수신합니다.

```csharp
public sealed partial class ProjectDetailPage : Page
{
    public ProjectDetailPage()
    {
        this.InitializeComponent();
    }

    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        base.OnNavigatedTo(e);

        if (e.Parameter is ProjectNavParam param)
        {
            TitleText.Text = param.Title;
            ProjectIdText.Text = $"ID: {param.ProjectId}";
        }
        else if (e.Parameter is string id)
        {
            TitleText.Text = "프로젝트 상세";
            ProjectIdText.Text = $"ID: {id}";
        }
    }
}
```

> **주의**: 3장에서 다룬 앱 일시 중단(`Suspending`) 시 `Frame.GetNavigationState()`로 탐색 기록을 저장하려는 경우, `Frame.Navigate`의 파라미터는 문자열, 숫자, `bool`, `Guid` 같은 **기본 타입만** 사용하는 것이 좋습니다. 복잡한 사용자 정의 클래스를 넘기면 `GetNavigationState()` 호출 시 직렬화 예외가 발생할 수 있습니다. 대용량 객체가 필요하면 ID만 넘기고 대상 페이지에서 저장소나 서비스로부터 데이터를 다시 조회하세요.

### 페이지 전환 애니메이션

| 전환 정보 클래스 | 시각 효과 | 적합한 상황 |
| :--- | :--- | :--- |
| `EntranceNavigationTransitionInfo` | 살짝 위로 올라오며 페이드 인 | 최상위 메뉴 전환(홈, 설정 등) |
| `DrillInNavigationTransitionInfo` | 안쪽으로 확대되며 진입 | 목록에서 상세 페이지로 들어갈 때 |
| `SlideNavigationTransitionInfo` | 좌/우로 슬라이드 이동 | 탭 전환, 단계별 마법사(Wizard) |
| `SuppressNavigationTransitionInfo` | 애니메이션 없이 즉시 전환 | 초기화, 빠른 재탐색 |

## 7.3 뒤로 가기 스택과 페이지 캐싱

`Frame`은 탐색 기록을 내부 스택으로 자동 관리합니다.

- `BackStack`: 이전 페이지 기록 목록 (`IList<PageStackEntry>`)
- `ForwardStack`: 뒤로 간 뒤 다시 앞으로 갈 수 있는 페이지 기록 목록
- `CanGoBack` / `CanGoForward`: 이동 가능 여부 (`bool`)
- `GoBack()` / `GoForward()`: 실제 이동 수행

```csharp
// 뒤로 이동
if (ContentFrame.CanGoBack)
{
    ContentFrame.GoBack();
}

// 로그아웃처럼 이전 기록을 지워야 하는 경우
ContentFrame.Navigate(typeof(LoginPage));
ContentFrame.BackStack.Clear();
```

### NavigationCacheMode로 페이지 상태 유지

기본적으로 `Frame.Navigate`로 페이지를 이동하면 이전 페이지 인스턴스가 파괴되고, 뒤로 돌아올 때 생성자와 `OnNavigatedTo`가 다시 실행됩니다. 스크롤 위치나 입력 중이던 검색어를 유지하고 싶다면 `Page`의 `NavigationCacheMode`를 설정합니다.

| 값 | 동작 |
| :--- | :--- |
| `Disabled` (기본값) | 탐색할 때마다 새 페이지 인스턴스 생성 |
| `Enabled` | `Frame.CacheSize`(기본 10) 한도 내에서 페이지 인스턴스 재사용 |
| `Required` | 캐시 한도와 무관하게 항상 인스턴스 유지(메모리 사용 주의) |

```xml
<Page
    x:Class="NavDemo.ProjectsPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    NavigationCacheMode="Enabled">
    <!-- 페이지 콘텐츠 -->
</Page>
```

> **참고**: `NavigationCacheMode="Enabled"`를 설정하면 뒤로 돌아올 때 생성자는 다시 호출되지 않지만, **`OnNavigatedTo`는 여전히 호출**됩니다. 데이터 새로 고침이나 파라미터 확인은 생성자가 아니라 `OnNavigatedTo`에 작성하는 것이 안전합니다.

## 7.4 WinUI 2 NavigationView로 앱 셸 구성

WinUI 2의 `NavigationView`는 좌측 사이드바와 상단 탭 모드를 모두 지원하며, 창 너비에 따라 메뉴를 자동으로 접거나 오버레이로 전환합니다.

주요 `PaneDisplayMode` 옵션은 다음과 같습니다.

- `Auto` (기본값): 창 너비에 따라 `Left`, `LeftCompact`, `LeftMinimal` 사이를 자동 전환
- `Left` / `LeftCompact` / `LeftMinimal`: 좌측 메뉴 고정 스타일
- `Top`: 상단 가로 탭 내비게이션 스타일

### Shell(MainPage.xaml) 전체 예제

```xml
<Page
    x:Class="NavDemo.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:muxc="using:Microsoft.UI.Xaml.Controls"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

    <muxc:NavigationView x:Name="NavView"
                         PaneTitle="작업 관리"
                         PaneDisplayMode="Auto"
                         IsBackButtonVisible="Auto"
                         IsBackEnabled="{x:Bind ContentFrame.CanGoBack, Mode=OneWay}"
                         IsSettingsVisible="True"
                         SelectionChanged="NavView_SelectionChanged"
                         BackRequested="NavView_BackRequested">
        <muxc:NavigationView.MenuItems>
            <muxc:NavigationViewItem Content="홈"
                                     Tag="home"
                                     Icon="Home" />
            <muxc:NavigationViewItem Content="프로젝트"
                                     Tag="projects"
                                     Icon="Folder" />
            <muxc:NavigationViewItemHeader Content="도구" />
            <muxc:NavigationViewItem Content="통계"
                                     Tag="analytics">
                <muxc:NavigationViewItem.Icon>
                    <FontIcon Glyph="&#xE9D2;" />
                </muxc:NavigationViewItem.Icon>
            </muxc:NavigationViewItem>
        </muxc:NavigationView.MenuItems>

        <muxc:NavigationView.AutoSuggestBox>
            <AutoSuggestBox PlaceholderText="페이지나 작업 검색"
                            QueryIcon="Find"
                            QuerySubmitted="SearchBox_QuerySubmitted" />
        </muxc:NavigationView.AutoSuggestBox>

        <Frame x:Name="ContentFrame"
               Padding="24"
               Navigated="ContentFrame_Navigated" />
    </muxc:NavigationView>
</Page>
```

> **참고**: `IsBackEnabled="{x:Bind ContentFrame.CanGoBack, Mode=OneWay}"`처럼 바인딩해 두면 뒤로 갈 페이지가 있을 때만 뒤로 가기 버튼이 자동으로 활성화됩니다.

### Shell 코드 비하인드(MainPage.xaml.cs)

`NavigationView`에서 자주 놓치는 부분은 **뒤로 가기 후 메뉴의 선택 하이라이트(`SelectedItem`)가 이전 페이지와 어긋나는 현상**입니다. 이를 해결하려면 페이지 타입과 메뉴 `Tag`를 매핑하는 딕셔너리를 두고, `ContentFrame.Navigated` 이벤트에서 `SelectedItem`을 동기화합니다.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media.Animation;
using Windows.UI.Xaml.Navigation;
using muxc = Microsoft.UI.Xaml.Controls;

namespace NavDemo
{
    public sealed partial class MainPage : Page
    {
        private readonly List<(string Tag, Type PageType)> _pages = new List<(string, Type)>
        {
            ("home", typeof(HomePage)),
            ("projects", typeof(ProjectsPage)),
            ("analytics", typeof(AnalyticsPage))
        };

        public MainPage()
        {
            this.InitializeComponent();
            Loaded += MainPage_Loaded;
        }

        private void MainPage_Loaded(object sender, RoutedEventArgs e)
        {
            // 초기 진입 시 홈 페이지로 이동
            NavigateTo("home", new EntranceNavigationTransitionInfo());
            NavView.SelectedItem = NavView.MenuItems.OfType<muxc.NavigationViewItem>().FirstOrDefault();
        }

        private void NavView_SelectionChanged(
            muxc.NavigationView sender,
            muxc.NavigationViewSelectionChangedEventArgs args)
        {
            if (args.IsSettingsSelected)
            {
                NavigateToType(typeof(SettingsPage), args.RecommendedNavigationTransitionInfo);
            }
            else if (args.SelectedItemContainer is muxc.NavigationViewItem item &&
                     item.Tag is string tag)
            {
                NavigateTo(tag, args.RecommendedNavigationTransitionInfo);
            }
        }

        private void NavView_BackRequested(
            muxc.NavigationView sender,
            muxc.NavigationViewBackRequestedEventArgs args)
        {
            if (ContentFrame.CanGoBack)
            {
                ContentFrame.GoBack();
            }
        }

        private void NavigateTo(string tag, NavigationTransitionInfo transitionInfo)
        {
            var entry = _pages.FirstOrDefault(p => p.Tag == tag);
            if (entry.PageType != null)
            {
                NavigateToType(entry.PageType, transitionInfo);
            }
        }

        private void NavigateToType(Type pageType, NavigationTransitionInfo transitionInfo)
        {
            // 이미 같은 페이지가 열려 있으면 중복 탐색 방지
            if (ContentFrame.CurrentSourcePageType == pageType)
            {
                return;
            }

            ContentFrame.Navigate(pageType, null, transitionInfo);
        }

        private void ContentFrame_Navigated(object sender, NavigationEventArgs e)
        {
            if (ContentFrame.SourcePageType == typeof(SettingsPage))
            {
                NavView.SelectedItem = (muxc.NavigationViewItem)NavView.SettingsItem;
                return;
            }

            var entry = _pages.FirstOrDefault(p => p.PageType == ContentFrame.SourcePageType);
            if (!string.IsNullOrEmpty(entry.Tag))
            {
                NavView.SelectedItem = NavView.MenuItems
                    .OfType<muxc.NavigationViewItem>()
                    .FirstOrDefault(item => item.Tag?.ToString() == entry.Tag);
            }
        }

        private void SearchBox_QuerySubmitted(
            AutoSuggestBox sender,
            AutoSuggestBoxQuerySubmittedEventArgs args)
        {
            var query = args.QueryText.Trim();
            if (!string.IsNullOrEmpty(query))
            {
                ContentFrame.Navigate(typeof(ProjectsPage), query);
            }
        }
    }
}
```

## 7.5 상세 페이지 이동과 셸 연계 패턴

실무에서는 `ProjectsPage` 내부의 리스트 항목을 클릭했을 때 `ProjectDetailPage`로 이동하고, 상세 페이지가 열려 있는 동안에도 `NavigationView`의 "프로젝트" 메뉴가 계속 선택된 상태로 유지되길 원합니다.

이 경우 `ProjectsPage`에서 직접 `this.Frame.Navigate(...)`를 호출하면 `MainPage`의 `ContentFrame`이 전환됩니다. `ContentFrame_Navigated`에서 `SourcePageType`이 `typeof(ProjectDetailPage)`일 때 `Tag == "projects"` 항목을 선택하도록 한 줄만 추가하면 UX가 자연스럽게 이어집니다.

```csharp
// ProjectsPage.xaml.cs
private void ProjectList_ItemClick(object sender, ItemClickEventArgs e)
{
    if (e.ClickedItem is ProjectSummary project)
    {
        Frame.Navigate(
            typeof(ProjectDetailPage),
            project.Id,
            new DrillInNavigationTransitionInfo());
    }
}
```

```csharp
// MainPage.xaml.cs의 ContentFrame_Navigated 내부 보강
if (ContentFrame.SourcePageType == typeof(ProjectDetailPage))
{
    NavView.SelectedItem = NavView.MenuItems
        .OfType<muxc.NavigationViewItem>()
        .FirstOrDefault(item => item.Tag?.ToString() == "projects");
    return;
}
```

## 7.6 내비게이션 구현 시 흔한 실수

1. **중복 스택 쌓기**: 사용자가 현재 열려 있는 메뉴를 다시 클릭했을 때 `CurrentSourcePageType == pageType` 검사를 하지 않으면 똑같은 페이지가 `BackStack`에 계속 쌓여 뒤로 가기를 여러 번 눌러야 합니다.
2. **하드웨어/마우스 뒤로 가기 미처리**: 마우스 측면 뒤로 가기 버튼이나 Alt+Left 키를 지원하려면 `NavigationView.BackRequested` 외에 `SystemNavigationManager.GetForCurrentView().BackRequested`나 `Page.KeyboardAccelerators`도 함께 고려하는 것이 좋습니다.
3. **`Frame.BackStack`과 `NavigationView.SelectedItem` 불일치**: `ContentFrame.Navigated`에서 선택 상태를 동기화하지 않으면 뒤로 가기 버튼을 눌렀을 때 화면은 홈인데 메뉴 하이라이트는 여전히 설정에 남아 있게 됩니다.

## 요약

- UWP 앱은 최상위 셸(`MainPage`의 `NavigationView`)과 본문 `ContentFrame`을 분리해 일관된 내비게이션 경험을 제공합니다.
- `Frame.Navigate(pageType, parameter, transitionInfo)`로 페이지를 전환하며, 대상 페이지의 `OnNavigatedTo`에서 파라미터를 받습니다.
- `GetNavigationState()` 직렬화를 고려한다면 파라미터로 기본 타입(문자열, 숫자, `Guid` 등)을 전달하는 것이 안전합니다.
- `NavigationCacheMode="Enabled"`를 사용하면 뒤로 돌아왔을 때 페이지 인스턴스와 스크롤 상태를 유지할 수 있습니다.
- `NavigationView`는 `SelectionChanged`, `BackRequested`, `ContentFrame.Navigated`를 서로 동기화해야 중복 탐색과 선택 하이라이트 불일치를 방지할 수 있습니다.

## 연습문제

1. `HomePage`, `TasksPage`, `CalendarPage`, `SettingsPage` 4개 페이지로 구성된 `NavigationView` 셸의 XAML과 C# 코드를 작성하세요.
2. `TasksPage`에서 작업 항목의 `Id`(`string`)를 파라미터로 넘겨 `TaskDetailPage`로 이동하고, `DrillInNavigationTransitionInfo`를 적용하세요.
3. `TaskDetailPage`가 열려 있을 때 `NavigationView`의 `Tasks` 메뉴 항목이 계속 선택된 상태로 유지되도록 `ContentFrame_Navigated` 이벤트를 수정하세요.
4. `NavigationCacheMode`의 3가지 값(`Disabled`, `Enabled`, `Required`)을 비교하고, 대용량 이미지를 많이 표시하는 갤러리 페이지에 적합한 설정과 이유를 설명하세요.
5. `Frame.BackStack`에 같은 페이지가 중복으로 쌓이는 문제를 재현하고, 이를 방지하는 로직과 로그아웃 시 `BackStack.Clear()`가 필요한 이유를 서술하세요.

---

📖 [◀ 이전: 6장. 기본 컨트롤과 WinUI 2 현대 컨트롤](ch06-기본컨트롤과WinUI2현대컨트롤.md) | [목차](00-목차.md) | [다음: 8장. 스타일, 리소스와 Fluent Design ▶](ch08-스타일리소스와FluentDesign.md)
