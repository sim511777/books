# 5장. 레이아웃 패널과 반응형 UI

📖 [◀ 이전: 4장. XAML 기초와 리소스 시스템](ch04-XAML기초와리소스시스템.md) | [목차](00-목차.md) | [다음: 6장. 핵심 컨트롤과 입력 UI ▶](ch06-핵심컨트롤과입력UI.md)

---

Windows 데스크톱 앱은 스마트폰 앱과 달리 실행 중에 창 크기가 수시로 바뀝니다. 사용자가 넓은 4K 모니터에서 전체 화면으로 쓰다가, 곧바로 화면 절반 크기로 줄여 문서와 나란히 띄우기도 합니다. 고정 좌표(`Canvas`)나 하드코딩된 `Width`/`Height`로 UI를 배치하면 창이 작아졌을 때 버튼이 잘리거나, 반대로 커졌을 때 어색한 여백이 크게 남게 됩니다.

WinUI 3는 유연한 레이아웃 패널(`Grid`, `StackPanel`, `RelativePanel`, `SplitView` 등)과 상태 기반 반응형 메커니즘(`VisualStateManager`, `AdaptiveTrigger`)을 제공하여 다양한 해상도와 창 크기에서도 자연스럽게 적응하는 UI를 손쉽게 구축할 수 있게 합니다. 이 장에서는 WinUI 3의 레이아웃 측정·배치 원리부터 실무에서 가장 자주 쓰는 패널들과 반응형 UI 설계 패턴까지 차례대로 살펴보겠습니다.

---

## 1. WinUI 3 레이아웃 시스템의 동작 원리

레이아웃 패널을 제대로 활용하려면 WinUI 3가 화면에 요소를 배치하는 두 단계 과정인 **Measure(측정)** 와 **Arrange(배치)** 를 이해하는 것이 좋습니다.

1. **Measure 단계**: 부모 패널이 각 자식 요소에게 "사용할 수 있는 최대 크기(`availableSize`)"를 전달합니다. 자식 요소는 자신이 실제로 필요한 크기(`DesiredSize`)를 계산해 부모에게 돌려줍니다.
2. **Arrange 단계**: 부모 패널이 모든 자식의 `DesiredSize`와 정렬 속성(`HorizontalAlignment`, `VerticalAlignment`), 여백(`Margin`, `Padding`)을 종합해 각 자식의 최종 위치와 크기(`finalRect`)를 확정합니다.

이때 자주 혼동하는 핵심 속성을 정리하면 다음과 같습니다.

| 속성 | 적용 대상 | 역할 |
| :--- | :--- | :--- |
| `Margin` | 모든 `FrameworkElement` | 요소의 **바깥쪽** 여백입니다. 형제 요소나 부모 경계와의 간격을 확보합니다. |
| `Padding` | `Control`, `Border`, `Grid` 등 | 요소의 **안쪽** 여백입니다. 테두리와 내부 콘텐츠 사이의 간격을 확보합니다. |
| `HorizontalAlignment` | 모든 `FrameworkElement` | 할당된 가로 공간 내 배치 방식(`Left`, `Center`, `Right`, `Stretch`)입니다. |
| `VerticalAlignment` | 모든 `FrameworkElement` | 할당된 세로 공간 내 배치 방식(`Top`, `Center`, `Bottom`, `Stretch`)입니다. |
| `MinWidth` / `MaxWidth` | 모든 `FrameworkElement` | 창 크기 변경 시 요소가 지나치게 작아지거나 넓어지지 않도록 한계를 제한합니다. |
| `RowSpacing` / `ColumnSpacing` | `Grid` | 행과 열 사이의 균일한 간격을 지정합니다. |
| `Spacing` | `StackPanel` | 자식 요소 사이의 균일한 간격을 지정합니다. |

> **참고**: WPF에서 넘어온 개발자라면 `Grid`의 `RowSpacing`/`ColumnSpacing`과 `StackPanel`의 `Spacing` 속성이 특히 반가우실 것입니다. WinUI 3에서는 자식마다 일일이 `Margin="0,0,0,8"`을 붙이지 않아도 패널 차원에서 간격을 깔끔하게 관리할 수 있습니다.

---

## 2. Grid: 가장 강력하고 기본이 되는 2차원 레이아웃

`Grid`는 행(Row)과 열(Column)로 화면을 분할해 요소를 배치하는 2차원 패널입니다. WinUI 3에서 페이지 전체의 골격을 잡을 때 가장 먼저 선택하는 컨트롤입니다.

### 2.1 행·열 크기 지정 방식: Fixed, Auto, Star(*)

`Grid`의 크기 단위는 세 가지입니다.

- **고정 크기(Pixels)**: `Width="240"`처럼 논리 픽셀(DIP) 단위로 크기를 고정합니다.
- **자동 크기(`Auto`)**: 해당 행이나 열에 포함된 가장 큰 자식 요소의 `DesiredSize`에 맞춥니다.
- **비율 크기(`*`, Star)**: 고정 및 `Auto` 영역을 배치하고 **남은 공간**을 비율대로 나눕니다. `1*`과 `2*`가 있다면 남은 공간을 1:2로 분배합니다.

### 2.2 실전 예제: 앱 기본 골격(헤더 · 사이드바 · 본문 · 상태바)

```xml
<Grid x:Name="RootGrid"
      RowDefinitions="Auto, *, Auto"
      ColumnDefinitions="240, *"
      RowSpacing="0"
      ColumnSpacing="0"
      Padding="0">

    <!-- 상단 헤더: 2개 열을 모두 차지 -->
    <Border Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="2"
            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
            BorderBrush="{ThemeResource DividerStrokeColorDefaultBrush}"
            BorderThickness="0,0,0,1"
            Padding="16,12">
        <TextBlock Text="노트 워크벤치"
                   Style="{ThemeResource SubtitleTextBlockStyle}" />
    </Border>

    <!-- 왼쪽 사이드바 -->
    <Border Grid.Row="1" Grid.Column="0"
            Background="{ThemeResource LayerFillColorDefaultBrush}"
            BorderBrush="{ThemeResource DividerStrokeColorDefaultBrush}"
            BorderThickness="0,0,1,0"
            Padding="12">
        <StackPanel Spacing="4">
            <TextBlock Text="작업 폴더" Style="{ThemeResource BodyStrongTextBlockStyle}" Margin="0,0,0,8" />
            <Button Content="전체 노트" HorizontalAlignment="Stretch" HorizontalContentAlignment="Left" />
            <Button Content="즐겨찾기" HorizontalAlignment="Stretch" HorizontalContentAlignment="Left" />
            <Button Content="휴지통" HorizontalAlignment="Stretch" HorizontalContentAlignment="Left" />
        </StackPanel>
    </Border>

    <!-- 오른쪽 본문 영역 -->
    <Grid Grid.Row="1" Grid.Column="1" Padding="24" RowSpacing="12">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <TextBlock Grid.Row="0" Text="최근 문서" Style="{ThemeResource TitleTextBlockStyle}" />
        <Border Grid.Row="1"
                Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                BorderThickness="1"
                CornerRadius="8"
                Padding="16">
            <TextBlock Text="여기에 문서 편집기 또는 목록이 표시됩니다."
                       Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
        </Border>
    </Grid>

    <!-- 하단 상태바 -->
    <Border Grid.Row="2" Grid.Column="0" Grid.ColumnSpan="2"
            Background="{ThemeResource SolidBackgroundFillColorBaseBrush}"
            BorderBrush="{ThemeResource DividerStrokeColorDefaultBrush}"
            BorderThickness="0,1,0,0"
            Padding="16,6">
        <TextBlock Text="준비됨 | UTF-8 | 줄 1, 열 1"
                   Style="{ThemeResource CaptionTextBlockStyle}"
                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
    </Border>
</Grid>
```

> **팁**: WinUI 3에서는 `<Grid.RowDefinitions>` 대신 `RowDefinitions="Auto, *, Auto"`와 `ColumnDefinitions="240, *"` 축약 문법을 사용할 수 있어 XAML 가독성이 크게 높아집니다. 단, 코드 비하인드에서 특정 `ColumnDefinition`에 `x:Name`을 붙여 크기를 동적으로 제어해야 할 때는 기존 요소 문법(`<Grid.ColumnDefinitions>`)을 사용합니다.

### 2.3 흔한 함정: Grid 내부 ScrollViewer

`Grid`의 `RowDefinition`이 `Auto`로 되어 있는 행에 `ScrollViewer`나 `ListView`를 넣으면, 해당 패널이 자식에게 무한한 세로 공간을 허용하여 스크롤이 정상적으로 동작하지 않는 경우가 있습니다. 스크롤이 필요한 영역은 반드시 `*` 행에 배치해야 합니다.

---

## 3. StackPanel: 단순하고 명확한 1차원 배치

`StackPanel`은 자식 요소를 수직(`Vertical`, 기본값) 또는 수평(`Horizontal`)으로 한 줄로 쌓습니다. 폼 입력 항목, 툴바 버튼 묶음, 카드 내부의 제목·본문 배치 등 국소적인 영역에서 매우 유용합니다.

### 3.1 Orientation과 Spacing 활용

```xml
<Border Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
        BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
        BorderThickness="1"
        CornerRadius="8"
        Padding="20"
        MaxWidth="480">
    <StackPanel Spacing="12">
        <TextBlock Text="프로필 설정" Style="{ThemeResource SubtitleTextBlockStyle}" />
        <TextBox Header="표시 이름" PlaceholderText="홍길동" />
        <TextBox Header="이메일" PlaceholderText="name@example.com" />

        <!-- 하단 버튼 그룹: 수평 배치 -->
        <StackPanel Orientation="Horizontal"
                    Spacing="8"
                    HorizontalAlignment="Right"
                    Margin="0,8,0,0">
            <Button Content="취소" />
            <Button Content="저장" Style="{ThemeResource AccentButtonStyle}" />
        </StackPanel>
    </StackPanel>
</Border>
```

### 3.2 StackPanel과 UI 가상화 주의사항

`StackPanel`은 배치 방향(수직일 때 세로, 수평일 때 가로)으로 **무한 크기**를 측정합니다. 따라서 다음과 같은 상황에서는 `StackPanel` 대신 `Grid`를 써야 합니다.

- `ListView`나 `ItemsRepeater`를 `StackPanel` 안에 넣으면 모든 항목을 한꺼번에 렌더링하여 UI 가상화가 깨지고 메모리 사용량이 급증합니다.
- 카드 내부의 오른쪽 버튼만 끝으로 밀고 싶을 때(`HorizontalAlignment="Right"`) `Horizontal` `StackPanel`에서는 남은 공간을 인식하지 못하므로 `Grid`의 `ColumnDefinitions="*, Auto"`를 쓰는 것이 정확합니다.

---

## 4. RelativePanel: 형제 요소 기준의 유연한 배치

`RelativePanel`은 자식 요소 간의 **상대적 관계**와 **패널 경계 정렬**을 첨부 속성(Attached Property)으로 선언합니다. 중첩된 `Grid`와 `StackPanel`의 깊이를 줄이고 싶을 때, 특히 화면 크기에 따라 요소의 배치 순서를 바꾸는 반응형 UI를 만들 때 강력합니다.

주요 첨부 속성은 다음과 같습니다.

| 분류 | 첨부 속성 | 설명 |
| :--- | :--- | :--- |
| 패널 경계 기준 | `AlignLeftWithPanel`, `AlignRightWithPanel`, `AlignTopWithPanel`, `AlignBottomWithPanel` | 부모 `RelativePanel`의 각 가장자리에 맞춥니다. |
| 패널 중앙 기준 | `AlignHorizontalCenterWithPanel`, `AlignVerticalCenterWithPanel` | 부모 `RelativePanel`의 가로/세로 중앙에 배치합니다. |
| 형제 기준 위치 | `RightOf`, `LeftOf`, `Above`, `Below` | 지정한 `x:Name` 형제 요소의 옆이나 위/아래에 배치합니다. |
| 형제 기준 정렬 | `AlignLeftWith`, `AlignRightWith`, `AlignTopWith`, `AlignBottomWith` | 지정한 형제 요소와 같은 기준선에 맞춥니다. |

### 4.1 실전 예제: 썸네일 · 제목 · 설명 · 작업 버튼 카드

```xml
<Border Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
        BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
        BorderThickness="1"
        CornerRadius="8"
        Padding="16">
    <RelativePanel>
        <Border x:Name="Thumbnail"
                Width="56" Height="56"
                CornerRadius="6"
                Background="{ThemeResource AccentFillColorDefaultBrush}"
                RelativePanel.AlignLeftWithPanel="True"
                RelativePanel.AlignVerticalCenterWithPanel="True">
            <FontIcon Glyph="&#xE8A5;" Foreground="White" FontSize="24" />
        </Border>

        <TextBlock x:Name="TitleText"
                   Text="2026년 4분기 제품 로드맵.docx"
                   Style="{ThemeResource BodyStrongTextBlockStyle}"
                   TextTrimming="CharacterEllipsis"
                   Margin="16,0,12,0"
                   RelativePanel.RightOf="Thumbnail"
                   RelativePanel.LeftOf="ActionButton"
                   RelativePanel.AlignTopWith="Thumbnail" />

        <TextBlock x:Name="DescText"
                   Text="마지막 수정: 오늘 오후 2:15 · 2.4 MB"
                   Style="{ThemeResource CaptionTextBlockStyle}"
                   Foreground="{ThemeResource TextFillColorSecondaryBrush}"
                   Margin="16,4,12,0"
                   RelativePanel.RightOf="Thumbnail"
                   RelativePanel.Below="TitleText"
                   RelativePanel.LeftOf="ActionButton" />

        <Button x:Name="ActionButton"
                Content="열기"
                RelativePanel.AlignRightWithPanel="True"
                RelativePanel.AlignVerticalCenterWithPanel="True" />
    </RelativePanel>
</Border>
```

위 코드에서 `TitleText`는 `Thumbnail`의 오른쪽이면서 동시에 `ActionButton`의 왼쪽에 배치되므로, 창 폭이 좁아지면 자동으로 말줄임(`CharacterEllipsis`) 처리되고 버튼과 겹치지 않습니다. 단, 참조 대상 요소에는 반드시 `x:Name`이 지정되어야 하며 순환 참조(A가 B의 오른쪽이고 B가 A의 오른쪽)가 발생하면 레이아웃 예외가 발생하므로 주의해야 합니다.

---

## 5. SplitView: 사이드 패널과 마스터-디테일 구조

`SplitView`는 앱의 주요 콘텐츠 영역(`Content`)과 필요할 때 열리고 닫히는 보조 패널(`Pane`)로 구성된 컨트롤입니다. `NavigationView`의 내부 구현 기반이기도 하며, 필터 패널, 속성 인스펙터, 검색 창 등 보조 도구를 접었다 펼치는 UI에 아주 적합합니다.

### 5.1 DisplayMode 네 가지 비교

| `DisplayMode` | 닫혔을 때 | 열렸을 때 | 적합한 창 크기 |
| :--- | :--- | :--- | :--- |
| `Inline` | 패널 숨김 | 본문을 밀어내며 나란히 표시 | 넓은 데스크톱 창 |
| `CompactInline` | 아이콘 폭(`CompactPaneLength`)만 표시 | 본문을 밀어내며 전체 폭 표시 | 중간~넓은 창 |
| `Overlay` | 패널 숨김 | 본문 **위에** 덮어서 표시 | 좁은 창, 모바일/태블릿 |
| `CompactOverlay` | 아이콘 폭만 표시 | 본문 **위에** 덮어서 표시 | 중간 창 |

### 5.2 SplitView 토글 예제

```xml
<SplitView x:Name="InspectorSplitView"
           IsPaneOpen="True"
           DisplayMode="Inline"
           PanePlacement="Right"
           OpenPaneLength="280"
           CompactPaneLength="48"
           PaneBackground="{ThemeResource LayerFillColorDefaultBrush}">
    <SplitView.Pane>
        <StackPanel Padding="16" Spacing="12">
            <TextBlock Text="속성 검사기" Style="{ThemeResource SubtitleTextBlockStyle}" />
            <TextBox Header="파일명" Text="report.md" />
            <ToggleSwitch Header="읽기 전용" />
            <ToggleSwitch Header="자동 줄바꿈" IsOn="True" />
        </StackPanel>
    </SplitView.Pane>

    <SplitView.Content>
        <Grid Padding="24" RowDefinitions="Auto, *">
            <StackPanel Orientation="Horizontal" Spacing="12" Margin="0,0,0,16">
                <ToggleButton Content="속성 패널"
                              IsChecked="{x:Bind InspectorSplitView.IsPaneOpen, Mode=TwoWay}" />
                <TextBlock Text="문서 편집 영역"
                           VerticalAlignment="Center"
                           Style="{ThemeResource TitleTextBlockStyle}" />
            </StackPanel>
            <TextBox Grid.Row="1"
                     AcceptsReturn="True"
                     TextWrapping="Wrap"
                     PlaceholderText="여기에 내용을 입력하세요..." />
        </Grid>
    </SplitView.Content>
</SplitView>
```

---

## 6. VisualStateManager와 AdaptiveTrigger로 반응형 UI 구현

단순히 패널의 비율만 늘리고 줄이는 것으로는 부족할 때가 있습니다. 예를 들어 넓은 화면에서는 양옆에 나란히 보이던 **편집기**와 **미리보기**를, 창이 좁아지면 위아래로 쌓거나 `SplitView`를 `Inline`에서 `Overlay`로 전환해야 사용자 경험이 유지됩니다. 이때 사용하는 것이 `VisualStateManager`와 `AdaptiveTrigger`입니다.

### 6.1 AdaptiveTrigger의 동작 방식

`AdaptiveTrigger`는 현재 창의 가로 폭(`MinWindowWidth`) 또는 세로 높이(`MinWindowHeight`)가 지정된 임계값 **이상**일 때 해당 `VisualState`를 자동으로 활성화합니다. 여러 상태가 조건을 만족하면 임계값이 가장 큰 상태가 선택됩니다.

Windows 디자인 가이드라인에서 자주 사용하는 브레이크포인트는 다음과 같습니다.

| 상태 이름 | `MinWindowWidth` | 대표 레이아웃 전략 |
| :--- | :--- | :--- |
| `NarrowState` | `0` | 1열 세로 배치, 보조 패널은 `Overlay`, 여백 축소 |
| `MediumState` | `641` | 2열 균형 배치 또는 `CompactOverlay` |
| `WideState` | `1008` | 2~3열 확장 배치, `Inline` 사이드바 상시 표시 |

### 6.2 실전 예제: 창 크기에 따라 1열 ↔ 2열로 전환되는 대시보드

```xml
<Page x:Class="WinUIResponsiveDemo.DashboardPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Grid x:Name="RootLayout" Padding="24" RowSpacing="16" ColumnSpacing="16">
        <VisualStateManager.VisualStateGroups>
            <VisualStateGroup x:Name="WindowSizeStates">
                <!-- 좁은 창 (0 ~ 719px): 1열 세로 배치 -->
                <VisualState x:Name="NarrowState">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="0" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                        <Setter Target="RootLayout.Padding" Value="12" />
                        <Setter Target="ContentGrid.ColumnDefinitions[1].Width" Value="0" />
                        <Setter Target="SummaryCard.(Grid.Row)" Value="0" />
                        <Setter Target="SummaryCard.(Grid.Column)" Value="0" />
                        <Setter Target="SummaryCard.(Grid.ColumnSpan)" Value="2" />
                        <Setter Target="DetailCard.(Grid.Row)" Value="1" />
                        <Setter Target="DetailCard.(Grid.Column)" Value="0" />
                        <Setter Target="DetailCard.(Grid.ColumnSpan)" Value="2" />
                        <Setter Target="InspectorSplitView.DisplayMode" Value="Overlay" />
                        <Setter Target="InspectorSplitView.IsPaneOpen" Value="False" />
                    </VisualState.Setters>
                </VisualState>

                <!-- 넓은 창 (720px 이상): 2열 가로 배치 -->
                <VisualState x:Name="WideState">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="720" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                        <Setter Target="RootLayout.Padding" Value="24" />
                        <Setter Target="SummaryCard.(Grid.Row)" Value="0" />
                        <Setter Target="SummaryCard.(Grid.Column)" Value="0" />
                        <Setter Target="SummaryCard.(Grid.ColumnSpan)" Value="1" />
                        <Setter Target="DetailCard.(Grid.Row)" Value="0" />
                        <Setter Target="DetailCard.(Grid.Column)" Value="1" />
                        <Setter Target="DetailCard.(Grid.ColumnSpan)" Value="1" />
                        <Setter Target="InspectorSplitView.DisplayMode" Value="Inline" />
                        <Setter Target="InspectorSplitView.IsPaneOpen" Value="True" />
                    </VisualState.Setters>
                </VisualState>
            </VisualStateGroup>
        </VisualStateManager.VisualStateGroups>

        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>

        <TextBlock Text="시스템 대시보드" Style="{ThemeResource TitleTextBlockStyle}" />

        <SplitView x:Name="InspectorSplitView"
                   Grid.Row="1"
                   PanePlacement="Right"
                   OpenPaneLength="240"
                   DisplayMode="Inline"
                   IsPaneOpen="True">
            <SplitView.Pane>
                <Border Background="{ThemeResource LayerFillColorDefaultBrush}"
                        CornerRadius="8"
                        Padding="16"
                        Margin="12,0,0,0">
                    <StackPanel Spacing="8">
                        <TextBlock Text="알림" Style="{ThemeResource BodyStrongTextBlockStyle}" />
                        <TextBlock Text="모든 서비스가 정상 동작 중입니다."
                                   TextWrapping="Wrap"
                                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                    </StackPanel>
                </Border>
            </SplitView.Pane>

            <Grid x:Name="ContentGrid" RowSpacing="16" ColumnSpacing="16">
                <Grid.RowDefinitions>
                    <RowDefinition Height="Auto" />
                    <RowDefinition Height="*" />
                </Grid.RowDefinitions>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*" />
                    <ColumnDefinition Width="2*" />
                </Grid.ColumnDefinitions>

                <Border x:Name="SummaryCard"
                        Grid.Row="0" Grid.Column="0"
                        Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                        BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                        BorderThickness="1"
                        CornerRadius="8"
                        Padding="20">
                    <StackPanel Spacing="8">
                        <TextBlock Text="CPU 사용률" Style="{ThemeResource BodyStrongTextBlockStyle}" />
                        <TextBlock Text="24%" Style="{ThemeResource TitleLargeTextBlockStyle}" />
                    </StackPanel>
                </Border>

                <Border x:Name="DetailCard"
                        Grid.Row="0" Grid.Column="1"
                        Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                        BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
                        BorderThickness="1"
                        CornerRadius="8"
                        Padding="20">
                    <StackPanel Spacing="8">
                        <TextBlock Text="최근 작업 로그" Style="{ThemeResource BodyStrongTextBlockStyle}" />
                        <TextBlock Text="창 크기를 좌우로 조절해 레이아웃 전환을 확인해보세요."
                                   TextWrapping="Wrap"
                                   Foreground="{ThemeResource TextFillColorSecondaryBrush}" />
                    </StackPanel>
                </Border>
            </Grid>
        </SplitView>
    </Grid>
</Page>
```

> **참고**: `Setter.Target`에서 첨부 속성(`Grid.Row`, `RelativePanel.Below` 등)을 지정할 때는 반드시 괄호로 감싸 `SummaryCard.(Grid.Row)`처럼 작성해야 합니다. 또한 `VisualStateManager`는 일반적으로 `Page`나 `UserControl`의 **최상위 레이아웃 패널**(여기서는 `RootLayout`) 바로 아래에 선언해야 정상적으로 적용됩니다.

---

## 7. 레이아웃 디버깅 및 코드 비하인드 팁

복잡한 화면을 구성할 때 `SizeChanged` 이벤트로 현재 창 폭에 따른 추가 로직을 수행하거나, `VisualStateManager.GoToState`로 상태를 수동 전환해야 하는 경우도 있습니다.

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;

namespace WinUIResponsiveDemo;

public sealed partial class DashboardPage : Page
{
    public DashboardPage()
    {
        InitializeComponent();
        SizeChanged += OnPageSizeChanged;
    }

    private void OnPageSizeChanged(object sender, SizeChangedEventArgs e)
    {
        // 예: 세로 공간이 매우 좁을 때 추가 여백을 동적으로 조정
        if (e.NewSize.Height < 500)
        {
            RootLayout.RowSpacing = 8;
        }
        else
        {
            RootLayout.RowSpacing = 16;
        }
    }

    // 필요 시 특정 상태로 직접 전환할 수도 있습니다.
    private void ForceNarrowLayout()
    {
        VisualStateManager.GoToState(this, "NarrowState", useTransitions: true);
    }
}
```

### 실무 레이아웃 설계 체크리스트

1. **기본은 `Grid`로 잡고 내부 작은 묶음에만 `StackPanel`을 씁니다.** 불필요하게 중첩된 `StackPanel`은 측정 비용과 스크롤 버그의 원인이 됩니다.
2. **하드코딩된 `Width`/`Height`를 최소화합니다.** 버튼이나 카드의 너비 대신 `MinWidth`, `MaxWidth`, `Padding`, `*` 비율을 우선 사용합니다.
3. **고정 간격은 `Spacing`, `RowSpacing`, `ColumnSpacing`으로 일원화합니다.**
4. **반응형 전환 시 두 가지 상태(`NarrowState`, `WideState`)부터 설계하고**, 실제 필요할 때 중간 상태(`MediumState`)를 추가합니다.
5. **창 최소 크기를 `AppWindow`에서 설정**해 극단적으로 좁은 크기에서 UI가 붕괴하는 것을 방지합니다.

---

## 요약

- WinUI 3 레이아웃은 부모가 크기를 묻고(`Measure`) 최종 위치를 확정하는(`Arrange`) 두 단계로 동작합니다.
- `Grid`는 `Auto`, 고정 픽셀, `*` 비율을 조합해 2차원 구조를 만드는 기본 패널이며, `RowSpacing`/`ColumnSpacing`으로 간격을 깔끔하게 관리할 수 있습니다.
- `StackPanel`은 1차원 배치에 간편하지만 배치 방향으로 무한 크기를 허용하므로, `ListView`처럼 가상화가 필요한 컨트롤을 담거나 남은 공간을 채울 때는 `Grid`를 사용해야 합니다.
- `RelativePanel`은 형제 요소와 패널 경계를 기준으로 상대적 배치를 선언해 중첩 깊이를 줄일 수 있습니다.
- `SplitView`는 `Inline`, `CompactInline`, `Overlay`, `CompactOverlay` 모드를 통해 보조 패널을 유연하게 열고 닫습니다.
- `VisualStateManager`와 `AdaptiveTrigger`를 조합하면 코드 비하인드 없이도 창 크기에 따라 열 배치, 여백, `SplitView.DisplayMode` 등을 선언적으로 전환할 수 있습니다.

## 연습문제

1. `Grid`의 `Auto`, 고정 픽셀(`220`), `*` 비율을 모두 활용하여 왼쪽 탐색 영역, 상단 도구 모음, 중앙 콘텐츠, 하단 상태바가 있는 4영역 메모 앱 골격을 XAML로 작성해보세요.
2. 카드 UI 안에 아이콘, 제목, 부제목, 날짜, 삭제 버튼이 들어가는 레이아웃을 `RelativePanel`로 구현하고, 창 폭이 줄어들 때 제목이 버튼과 겹치지 않도록 `TextTrimming="CharacterEllipsis"`를 적용해보세요.
3. `ListView`를 `StackPanel` 안에 넣었을 때와 `Grid`의 `*` 행에 넣었을 때 스크롤 및 레이아웃 동작이 어떻게 다른지 설명해보세요.
4. `SplitView`를 이용해 왼쪽에 너비 `260`의 필터 패널을 두고, `ToggleButton`으로 패널의 `IsPaneOpen` 상태를 전환하는 화면을 작성해보세요.
5. 본문의 대시보드 예제에 `MediumState`(`MinWindowWidth="641"`)를 추가하여, `NarrowState`(1열 + `Overlay`), `MediumState`(2열 + `CompactOverlay`), `WideState`(2열 + `Inline`)의 3단계 반응형 레이아웃으로 확장해보세요.

---

📖 [◀ 이전: 4장. XAML 기초와 리소스 시스템](ch04-XAML기초와리소스시스템.md) | [목차](00-목차.md) | [다음: 6장. 핵심 컨트롤과 입력 UI ▶](ch06-핵심컨트롤과입력UI.md)
