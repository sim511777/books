# 7장. NavigationView와 페이지 내비게이션

📖 [◀ 이전: 6장. 핵심 컨트롤과 입력 UI](ch06-핵심컨트롤과입력UI.md) | [목차](00-목차.md) | [다음: 8장. Mica, Acrylic과 라이트·다크 테마 ▶](ch08-MicaAcrylic과라이트다크테마.md)

---

현대의 Windows 11 앱(설정, Microsoft Store, 파일 탐색기, 터미널 등)은 대부분 왼쪽 사이드바(또는 상단 탭) 메뉴와 오른쪽 콘텐츠 영역으로 구성된 일관된 탐색 구조를 사용합니다. WinUI 3에서는 이 패턴을 직접 조립할 필요 없이 **`NavigationView`** 와 **`Frame`** 조합으로 몇 줄의 코드만으로 완성할 수 있습니다.

이 장에서는 `NavigationView`의 반응형 탐색 구조, `Frame.Navigate`를 이용한 페이지 전환, 매개변수 전달, 뒤로 가기 스택 관리, 계층적 경로를 보여주는 `BreadcrumbBar`, 그리고 부드러운 페이지 전환 애니메이션까지 실전 패턴을 단계별로 익혀보겠습니다.

---

## 1. NavigationView와 Frame의 역할 분담

WinUI 3의 페이지 내비게이션은 두 컨트롤의 협업으로 동작합니다.

- **`NavigationView`**: 메뉴 항목(`MenuItems`), 하단 고정 항목(`FooterMenuItems`), 기본 제공 **설정(Settings)** 버튼, 검색 상자(`AutoSuggestBox`), 뒤로 가기 버튼, 반응형 접기/펼치기 동작을 담당하는 껍데기(Shell) 컨트롤입니다.
- **`Frame`**: `NavigationView`의 콘텐츠 영역 안에 배치되어 실제 `Page` 인스턴스를 로드하고, 방문 기록(`BackStack`/`ForwardStack`)과 전환 애니메이션을 관리합니다.

### 1.1 PaneDisplayMode 주요 옵션

| `PaneDisplayMode` | 설명 | 권장 상황 |
| :--- | :--- | :--- |
| `Auto` (기본값) | 창 폭에 따라 `Left`, `LeftCompact`, `LeftMinimal` 자동 전환 | 대부분의 데스크톱 앱 |
| `Left` | 항상 왼쪽에 메뉴를 펼친 상태로 표시 | 넓은 창 전용 워크벤치 |
| `LeftCompact` | 아이콘만 보이는 좁은 레일 형태로 시작 | 콘텐츠 공간을 넓게 쓰고 싶을 때 |
| `Top` | 상단에 가로 메뉴 바로 표시 | 최상위 카테고리가 3~6개인 앱 |

---

## 2. 기본 NavigationView 셸 구현하기

먼저 `MainWindow.xaml` (또는 별도의 `ShellPage.xaml`)에 `NavigationView`와 `Frame`을 배치합니다. 각 `NavigationViewItem`의 `Tag` 속성에 이동할 페이지 식별자를 넣어 두면 코드 비하인드에서 깔끔하게 매핑할 수 있습니다.

### 2.1 XAML 구성

```xml
<Window x:Class="WinUINavDemo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <NavigationView x:Name="NavView"
                    PaneDisplayMode="Auto"
                    IsBackButtonVisible="Auto"
                    IsBackEnabled="{x:Bind ContentFrame.CanGoBack, Mode=OneWay}"
                    IsSettingsVisible="True"
                    SelectionChanged="OnNavViewSelectionChanged"
                    BackRequested="OnNavViewBackRequested"
                    Loaded="OnNavViewLoaded">

        <NavigationView.MenuItems>
            <NavigationViewItem Content="홈" Tag="home">
                <NavigationViewItem.Icon>
                    <FontIcon Glyph="&#xE80F;" />
                </NavigationViewItem.Icon>
            </NavigationViewItem>
            <NavigationViewItem Content="문서" Tag="documents">
                <NavigationViewItem.Icon>
                    <FontIcon Glyph="&#xE8A5;" />
                </NavigationViewItem.Icon>
            </NavigationViewItem>
            <NavigationViewItemHeader Content="도구" />
            <NavigationViewItem Content="작업 관리" Tag="tasks">
                <NavigationViewItem.Icon>
                    <FontIcon Glyph="&#xE762;" />
                </NavigationViewItem.Icon>
            </NavigationViewItem>
        </NavigationView.MenuItems>

        <NavigationView.FooterMenuItems>
            <NavigationViewItem Content="도움말" Tag="help">
                <NavigationViewItem.Icon>
                    <FontIcon Glyph="&#xE897;" />
                </NavigationViewItem.Icon>
            </NavigationViewItem>
        </NavigationView.FooterMenuItems>

        <Frame x:Name="ContentFrame"
               Navigated="OnContentFrameNavigated" />
    </NavigationView>
</Window>
```

> **참고**: `IsBackEnabled="{x:Bind ContentFrame.CanGoBack, Mode=OneWay}"`처럼 연결해 두면 뒤로 갈 페이지가 있을 때만 뒤로 가기 버튼이 활성화되어 매우 편리합니다. `x:Bind`의 자세한 동작 원리는 9장에서 깊게 다룹니다.

### 2.2 코드 비하인드: Frame.Navigate와 메뉴 동기화

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Microsoft.UI.Xaml.Media.Animation;
using Microsoft.UI.Xaml.Navigation;

namespace WinUINavDemo;

public sealed partial class MainWindow : Window
{
    // Tag와 Page 타입을 매핑하는 딕셔너리
    private readonly Dictionary<string, Type> _pages = new()
    {
        ["home"] = typeof(HomePage),
        ["documents"] = typeof(DocumentsPage),
        ["tasks"] = typeof(TasksPage),
        ["help"] = typeof(HelpPage),
    };

    public MainWindow()
    {
        InitializeComponent();
    }

    private void OnNavViewLoaded(object sender, RoutedEventArgs e)
    {
        // 앱 시작 시 첫 번째 메뉴('홈') 선택 및 이동
        NavView.SelectedItem = NavView.MenuItems.OfType<NavigationViewItem>().FirstOrDefault();
    }

    private void OnNavViewSelectionChanged(
        NavigationView sender,
        NavigationViewSelectionChangedEventArgs args)
    {
        if (args.IsSettingsSelected)
        {
            NavigateTo(typeof(SettingsPage), args.RecommendedNavigationTransitionInfo);
            return;
        }

        if (args.SelectedItemContainer is NavigationViewItem item &&
            item.Tag is string tag &&
            _pages.TryGetValue(tag, out Type? pageType))
        {
            NavigateTo(pageType, args.RecommendedNavigationTransitionInfo);
        }
    }

    private void NavigateTo(Type pageType, NavigationTransitionInfo? transitionInfo = null)
    {
        // 이미 같은 페이지가 표시 중이라면 중복 이동하지 않음
        if (ContentFrame.CurrentSourcePageType == pageType)
        {
            return;
        }

        ContentFrame.Navigate(
            pageType,
            parameter: null,
            transitionInfo ?? new EntranceNavigationTransitionInfo());
    }

    private void OnNavViewBackRequested(
        NavigationView sender,
        NavigationViewBackRequestedEventArgs args)
    {
        if (ContentFrame.CanGoBack)
        {
            ContentFrame.GoBack();
        }
    }

    // 뒤로 가기 후 NavigationView의 선택 표시를 현재 페이지와 동기화
    private void OnContentFrameNavigated(object sender, NavigationEventArgs e)
    {
        if (e.SourcePageType == typeof(SettingsPage))
        {
            NavView.SelectedItem = NavView.SettingsItem;
            return;
        }

        var match = _pages.FirstOrDefault(p => p.Value == e.SourcePageType);
        if (match.Key is null)
        {
            return;
        }

        var allItems = NavView.MenuItems
            .Concat(NavView.FooterMenuItems)
            .OfType<NavigationViewItem>();

        NavView.SelectedItem = allItems.FirstOrDefault(i => Equals(i.Tag, match.Key));
    }
}
```

> **주의**: `SelectionChanged`와 `OnContentFrameNavigated`가 서로를 호출해 무한 루프에 빠지지 않으려면 반드시 `if (ContentFrame.CurrentSourcePageType == pageType) return;` 검사를 넣어 중복 이동을 막아야 합니다.

---

## 3. 페이지 간 매개변수 전달과 생명주기 메서드

목록 페이지(`DocumentsPage`)에서 특정 문서를 클릭해 상세 페이지(`DocumentDetailPage`)로 이동할 때는 선택한 문서의 ID나 데이터 객체를 매개변수로 넘겨야 합니다.

### 3.1 매개변수 전달하기

`Page` 내부에서는 `this.Frame` 속성으로 자신을 호스팅하는 부모 `Frame`에 접근할 수 있습니다.

```csharp
// DocumentsPage.xaml.cs
private void OnOpenDocumentClicked(object sender, RoutedEventArgs e)
{
    var detailParam = new DocumentNavArgs(DocumentId: 42, Title: "2026년 4분기 로드맵");
    Frame.Navigate(
        typeof(DocumentDetailPage),
        detailParam,
        new DrillInNavigationTransitionInfo());
}

public sealed record DocumentNavArgs(int DocumentId, string Title);
```

### 3.2 대상 페이지에서 매개변수 받기 (`OnNavigatedTo`)

`Page` 클래스는 내비게이션과 관련된 세 가지 핵심 가상 메서드를 제공합니다.

| 메서드 | 호출 시점 | 주요 용도 |
| :--- | :--- | :--- |
| `OnNavigatedTo(NavigationEventArgs e)` | 페이지가 화면에 진입할 때 | `e.Parameter` 수신, 데이터 로드, 이벤트 구독 |
| `OnNavigatingFrom(NavigatingCancelEventArgs e)` | 다른 페이지로 떠나기 **직전** | 저장되지 않은 변경 사항이 있을 때 `e.Cancel = true`로 이동 취소 |
| `OnNavigatedFrom(NavigationEventArgs e)` | 다른 페이지로 완전히 떠난 직후 | 타이머 중지, 이벤트 구독 해제 등 리소스 정리 |

```csharp
// DocumentDetailPage.xaml.cs
using Microsoft.UI.Xaml.Controls;
using Microsoft.UI.Xaml.Navigation;

public sealed partial class DocumentDetailPage : Page
{
    public DocumentDetailPage()
    {
        InitializeComponent();
    }

    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        base.OnNavigatedTo(e);

        if (e.Parameter is DocumentNavArgs args)
        {
            DocumentTitleText.Text = args.Title;
            DocumentIdText.Text = $"문서 ID: {args.DocumentId}";
        }
    }

    protected override void OnNavigatingFrom(NavigatingCancelEventArgs e)
    {
        base.OnNavigatingFrom(e);
        // 예: 미저장 편집 내용이 있다면 여기서 경고하거나 e.Cancel = true 처리
    }
}
```

### 3.3 NavigationCacheMode로 페이지 상태 유지하기

기본적으로 `Frame.Navigate`를 호출할 때마다 새 `Page` 인스턴스가 생성됩니다. 사용자가 다른 탭에 다녀왔을 때 스크롤 위치나 입력 내용을 유지하고 싶다면 `Page` 생성자나 XAML에서 `NavigationCacheMode`를 설정할 수 있습니다.

```xml
<Page x:Class="WinUINavDemo.DocumentsPage"
      NavigationCacheMode="Enabled">
    <!-- 캐시된 페이지에서는 OnNavigatedTo는 다시 호출되지만 생성자는 다시 실행되지 않습니다. -->
</Page>
```

단, 캐시된 페이지가 많으면 메모리 사용량이 늘어나므로 검색/편집처럼 상태 보존이 중요한 핵심 페이지에만 제한적으로 적용하는 것이 좋습니다.

---

## 4. BreadcrumbBar: 계층적 경로 표시

폴더 구조나 깊은 설정 메뉴처럼 여러 단계를 거치는 화면에서는 사용자가 현재 위치를 쉽게 파악하고 상위 단계로 한 번에 돌아갈 수 있도록 **`BreadcrumbBar`** 를 제공합니다.

```xml
<StackPanel Spacing="12" Padding="24">
    <BreadcrumbBar x:Name="FolderBreadcrumb"
                   ItemClicked="OnBreadcrumbItemClicked" />
    <TextBlock x:Name="CurrentPathText"
               Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
</StackPanel>
```

```csharp
using System.Collections.ObjectModel;
using Microsoft.UI.Xaml.Controls;

public sealed partial class FolderBrowserPage : Page
{
    private readonly ObservableCollection<string> _segments =
    [
        "내 문서",
        "프로젝트",
        "WinUI3기초",
        "예제 코드"
    ];

    public FolderBrowserPage()
    {
        InitializeComponent();
        FolderBreadcrumb.ItemsSource = _segments;
        UpdatePathText();
    }

    private void OnBreadcrumbItemClicked(
        BreadcrumbBar sender,
        BreadcrumbBarItemClickedEventArgs args)
    {
        // 클릭한 항목 뒤의 하위 경로를 모두 제거
        for (int i = _segments.Count - 1; i > args.Index; i--)
        {
            _segments.RemoveAt(i);
        }

        UpdatePathText();
    }

    private void UpdatePathText()
    {
        CurrentPathText.Text = "현재 경로: " + string.Join(" > ", _segments);
    }
}
```

---

## 5. 페이지 전환 애니메이션 선택 가이드

`Frame.Navigate`의 세 번째 인자인 `NavigationTransitionInfo`를 상황에 맞게 선택하면 앱의 공간감이 훨씬 자연스러워집니다.

| 애니메이션 클래스 | 시각적 효과 | 적합한 전환 |
| :--- | :--- | :--- |
| `EntranceNavigationTransitionInfo` | 아래에서 위로 부드럽게 페이드 인 | 최상위 메뉴 전환 (기본 권장) |
| `DrillInNavigationTransitionInfo` | 확대되며 안으로 들어가는 느낌 | 목록 → 상세 페이지 진입 |
| `SlideNavigationTransitionInfo` | 좌/우에서 밀려 들어오는 효과 | 탭 간 이동, 단계별 마법사(`Effect = FromRight` / `FromLeft`) |
| `SuppressNavigationTransitionInfo` | 애니메이션 없이 즉시 전환 | 빠른 반복 전환, 테스트 환경 |

`NavigationView`의 `SelectionChanged` 이벤트에서 제공하는 `args.RecommendedNavigationTransitionInfo`를 그대로 전달하면 Windows 11 기본 가이드라인에 맞는 애니메이션이 자동 선택됩니다.

---

## 6. 뒤로 가기 UX 다듬기: 마우스 보조 버튼과 키보드

데스크톱 사용자는 화면 왼쪽 상단의 뒤로 가기 버튼 외에도 `Alt + Left` 키나 마우스의 뒤로 가기 버튼을 자주 누릅니다. `RootGrid`나 `Page`의 `KeyboardAccelerators`에 등록해 두면 네이티브 앱다운 완성도가 살아납니다.

```xml
<NavigationView x:Name="NavView" ...>
    <NavigationView.KeyboardAccelerators>
        <KeyboardAccelerator Key="Left" Modifiers="Menu" Invoked="OnBackAcceleratorInvoked" />
    </NavigationView.KeyboardAccelerators>
    <!-- ... -->
</NavigationView>
```

```csharp
private void OnBackAcceleratorInvoked(
    KeyboardAccelerator sender,
    KeyboardAcceleratorInvokedEventArgs args)
{
    if (ContentFrame.CanGoBack)
    {
        ContentFrame.GoBack();
        args.Handled = true;
    }
}
```

---

## 요약

- `NavigationView`는 탐색 UI 껍데기를, `Frame`은 실제 `Page` 로드와 방문 기록(`BackStack`)을 담당합니다.
- `NavigationView.SelectionChanged`와 `Frame.Navigated`를 함께 연결하고, 현재 페이지와 동일한 타입으로 중복 이동하지 않도록 방어 코드를 넣어야 합니다.
- `Frame.Navigate(typeof(TargetPage), parameter, transitionInfo)`로 매개변수를 넘기고, 대상 페이지의 `OnNavigatedTo`에서 `e.Parameter`를 수신합니다.
- `OnNavigatingFrom`에서 `e.Cancel = true`를 설정하면 미저장 문서가 있을 때 페이지 이탈을 막을 수 있습니다.
- `BreadcrumbBar`는 계층적 경로를 직관적으로 보여주고 상위 단계로 빠르게 복귀하게 해줍니다.
- `Entrance`, `DrillIn`, `Slide`, `Suppress` 등 상황에 맞는 `NavigationTransitionInfo`로 자연스러운 전환 애니메이션을 적용할 수 있습니다.

## 연습문제

1. 본문의 `NavigationView` 예제에 **"보고서"** 메뉴 항목(`Tag="reports"`)을 추가하고, `ReportsPage`로 이동하며 `Frame.Navigated` 시 선택 표시가 정확히 동기화되도록 구현해보세요.
2. `DocumentsPage`에서 3개의 더미 문서 버튼을 만들고, 각 버튼을 클릭하면 문서 ID와 제목을 `DocumentDetailPage`에 매개변수로 전달하여 표시하도록 구현해보세요.
3. `DocumentDetailPage`에 `ToggleSwitch`("수정된 내용 있음")를 두고, 스위치가 켜진 상태에서 뒤로 가기를 눌렀을 때 `OnNavigatingFrom`으로 이동을 막거나 경고 `InfoBar`를 표시하도록 만들어보세요.
4. `FolderBrowserPage`에 "하위 폴더 추가" 버튼을 만들어 `BreadcrumbBar`의 `_segments` 컬렉션에 새 폴더를 동적으로 추가하고, 상위 경로 클릭 시 하위 항목이 깔끔하게 제거되도록 확장해보세요.
5. `SlideNavigationTransitionInfo`의 `Effect`(`FromRight` / `FromLeft`)를 사용해 3단계 마법사(Step 1 → Step 2 → Step 3) 페이지를 만들고, "다음"/"이전" 버튼으로 방향감 있는 전환을 구현해보세요.

---

📖 [◀ 이전: 6장. 핵심 컨트롤과 입력 UI](ch06-핵심컨트롤과입력UI.md) | [목차](00-목차.md) | [다음: 8장. Mica, Acrylic과 라이트·다크 테마 ▶](ch08-MicaAcrylic과라이트다크테마.md)
