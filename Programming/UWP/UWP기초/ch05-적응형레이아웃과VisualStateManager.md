# 5장. 적응형 레이아웃과 VisualStateManager

📖 [◀ 이전: 4장. UWP XAML과 WinUI 2 기초](ch04-UWPXAML과WinUI2기초.md) | [목차](00-목차.md) | [다음: 6장. 기본 컨트롤과 WinUI 2 현대 컨트롤 ▶](ch06-기본컨트롤과WinUI2현대컨트롤.md)

---

UWP(Universal Windows Platform) 앱은 데스크톱의 와이드 모니터에서 전체 화면으로 실행될 수도 있고, 화면 한쪽에 좁게 스냅(Snap)된 창이나 태블릿의 세로 모드에서 실행될 수도 있습니다. 사용자가 창 크기를 자유롭게 조절하는 환경에서 고정된 픽셀 좌표로 UI를 배치하면 텍스트가 잘리거나 불필요한 여백이 크게 생겨 사용성이 급격히 떨어집니다.

이 장에서는 UWP 레이아웃 시스템의 핵심 개념인 유효 픽셀(effective pixels)을 이해하고, `Grid`, `StackPanel`, `RelativePanel` 같은 주요 레이아웃 패널을 적재적소에 배치하는 방법을 살펴봅니다. 이어서 `VisualStateManager`와 `AdaptiveTrigger`로 화면 크기에 따라 레이아웃을 선언적으로 전환하는 기법과, `SplitView` 및 사용자 정의 트리거를 활용한 반응형 UI 설계 패턴을 실전 예제와 함께 익힙니다.

## 5.1 UWP 레이아웃 시스템과 유효 픽셀

UWP XAML에서 작성하는 `Width`, `Height`, `Margin`, `Padding` 값은 모니터의 물리적 픽셀이 아니라 **유효 픽셀(epx, effective pixels)** 단위입니다. Windows는 디스플레이의 해상도, 물리적 크기, 시청 거리를 고려해 배율(Scale Factor, 예: 100%, 125%, 150%, 200%)을 자동 적용합니다. 따라서 개발자가 `Width="400"`이라고 지정하면 고해상도 4K 모니터에서도 FHD 모니터와 비슷한 체감 크기로 렌더링됩니다.

UWP 레이아웃 엔진은 매 렌더링 사이클마다 두 단계를 거쳐 요소의 크기와 위치를 계산합니다.

1. **측정 단계(Measure pass)**: 부모 패널이 각 자식 요소에게 사용 가능한 최대 크기(`availableSize`)를 전달하고, 자식 요소가 원하는 크기(`DesiredSize`)를 계산해 반환합니다.
2. **배치 단계(Arrange pass)**: 부모 패널이 자신의 공간 안에서 각 자식 요소의 최종 위치와 실제 크기(`finalRect`)를 결정합니다.

> **참고**: 성능 저하를 막으려면 창 크기가 바뀔 때마다 `SizeChanged` 이벤트에서 C# 코드로 수많은 요소의 `Margin`과 `Width`를 직접 수정하기보다, XAML의 패널 규칙과 `VisualStateManager`를 우선 사용하는 것이 좋습니다.

### 주요 레이아웃 패널 비교

UWP에서 자주 사용하는 레이아웃 패널은 목적에 따라 특성이 뚜렷하게 나뉩니다.

| 패널 | 배치 방식 | 장점 | 주의할 점 |
| :--- | :--- | :--- | :--- |
| `Grid` | 행(Row)과 열(Column) 기반의 2차원 표 구조 | 복잡한 폼, 대시보드, 비율 분할에 가장 유연함 | 행/열 정의가 많아지면 가독성이 떨어질 수 있음 |
| `StackPanel` | 수직 또는 수평 한 방향으로 순서대로 쌓음 | 간단한 버튼 묶음이나 라벨+입력칸 배치에 간결함 | 무한 공간을 부여하므로 내부 `ListView` 가상화가 깨질 수 있음 |
| `RelativePanel` | 형제 요소나 패널 자체와의 상대적 위치로 배치 | `VisualStateManager`로 요소 배치를 재배열할 때 강력함 | 순환 참조를 만들면 예외가 발생함 |
| `Canvas` | `Left`/`Top` 절대 좌표로 배치 | 도형 그리기, 게임, 오버레이 좌표 제어에 적합 | 반응형 레이아웃에는 부적합함 |
| `VariableSizedWrapGrid` | 일정 격자 단위로 줄바꿈하며 배치 | 타일형 갤러리 구성에 유용함 | 항목 수천 개를 넣는 용도로는 가상화 미지원 |

## 5.2 Grid와 StackPanel 실전 활용

### Grid: 비율, Auto, 고정 크기와 간격(Spacing)

`Grid`의 행과 열 크기는 세 가지 단위로 지정합니다.

- **고정 크기(숫자)**: 유효 픽셀 단위 고정 크기(예: `Width="240"`)
- **자동 크기(`Auto`)**: 내부 자식 요소가 필요로 하는 크기에 맞춤
- **비율 크기(`*`)**: 남은 공간을 비율로 분할(예: `1*`, `2*`)

UWP와 WinUI 2에서는 `RowSpacing`과 `ColumnSpacing` 속성을 지원하므로 각 자식 요소마다 일일이 `Margin`을 주지 않고도 일관된 간격을 유지할 수 있습니다.

```xml
<Grid x:Name="RootGrid"
      Padding="24"
      RowSpacing="16"
      ColumnSpacing="20">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="2*" MinWidth="260" />
        <ColumnDefinition Width="1*" MinWidth="200" />
    </Grid.ColumnDefinitions>

    <!-- 상단 헤더: 2개 열 모두 차지 -->
    <TextBlock Grid.Row="0"
               Grid.ColumnSpan="2"
               Text="프로젝트 대시보드"
               Style="{ThemeResource HeaderTextBlockStyle}" />

    <!-- 본문 좌측 영역 -->
    <Border Grid.Row="1"
            Grid.Column="0"
            Padding="16"
            CornerRadius="8"
            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
            BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
            BorderThickness="1">
        <TextBlock Text="주요 작업 목록 영역"
                   Style="{ThemeResource SubtitleTextBlockStyle}" />
    </Border>

    <!-- 본문 우측 사이드 영역 -->
    <Border Grid.Row="1"
            Grid.Column="1"
            Padding="16"
            CornerRadius="8"
            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
            BorderBrush="{ThemeResource CardStrokeColorDefaultBrush}"
            BorderThickness="1">
        <TextBlock Text="요약 통계 영역"
                   Style="{ThemeResource SubtitleTextBlockStyle}" />
    </Border>

    <!-- 하단 액션 바 -->
    <StackPanel Grid.Row="2"
                Grid.ColumnSpan="2"
                Orientation="Horizontal"
                HorizontalAlignment="Right"
                Spacing="8">
        <Button Content="새로 고침" />
        <Button Content="내보내기"
                Style="{ThemeResource AccentButtonStyle}" />
    </StackPanel>
</Grid>
```

> **팁**: `ColumnDefinition`에 `MinWidth`를 지정하면 창이 좁아질 때 해당 열이 0으로 찌그러지지 않습니다. 다만 창 전체 너비가 모든 열의 `MinWidth` 합보다 작아질 수 있으므로, 이런 경우에는 `VisualStateManager`로 열 구조를 1열로 전환하는 편이 자연스럽습니다.

### StackPanel: Spacing 속성과 주의할 점

`StackPanel`은 요소들을 세로(`Vertical`, 기본값) 또는 가로(`Horizontal`)로 나열할 때 가장 간결합니다. `Spacing` 속성으로 항목 사이의 간격을 한 번에 제어할 수 있습니다.

```xml
<StackPanel Orientation="Vertical" Spacing="12" MaxWidth="420">
    <TextBlock Text="알림 설정" Style="{ThemeResource SubtitleTextBlockStyle}" />
    <CheckBox Content="이메일 알림 받기" IsChecked="True" />
    <CheckBox Content="작업 완료 시 토스트 표시" IsChecked="True" />
    <CheckBox Content="주간 요약 리포트 수신" />
</StackPanel>
```

`StackPanel` 내부에 `ListView`나 `GridView`를 넣을 때는 각별히 주의해야 합니다. `StackPanel`은 진행 방향으로 자식에게 무한대(`double.PositiveInfinity`)의 공간을 허용하므로, 내부 리스트 컨트롤이 화면에 보이지 않는 항목까지 모두 렌더링해 **UI 가상화(UI Virtualization)가 해제**됩니다. 스크롤 가능한 목록은 반드시 `Grid`의 `*` 행처럼 크기가 제한된 공간에 배치해야 합니다.

## 5.3 RelativePanel로 유연한 배치 만들기

`RelativePanel`은 요소의 위치를 패널 경계나 다른 형제 요소의 이름을 기준으로 지정합니다. 중첩된 `Grid`와 `StackPanel`을 깊이 쌓지 않고도 평탄한(flat) 시각 트리를 유지할 수 있어, 화면 크기에 따라 요소 배치를 크게 바꾸는 반응형 UI에 특히 유리합니다.

자주 사용하는 `RelativePanel` 연결 속성(Attached Property)은 다음과 같습니다.

- **패널 기준 정렬**: `AlignLeftWithPanel`, `AlignRightWithPanel`, `AlignTopWithPanel`, `AlignBottomWithPanel`, `AlignHorizontalCenterWithPanel`, `AlignVerticalCenterWithPanel`
- **형제 요소 기준 배치**: `LeftOf`, `RightOf`, `Above`, `Below`
- **형제 요소 기준 정렬**: `AlignLeftWith`, `AlignRightWith`, `AlignTopWith`, `AlignBottomWith`, `AlignVerticalCenterWith`

다음은 프로필 카드의 썸네일, 제목, 설명, 버튼을 `RelativePanel`로 배치한 예시입니다.

```xml
<RelativePanel Padding="16"
               Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
               CornerRadius="8">
    <Ellipse x:Name="Avatar"
             Width="56"
             Height="56"
             Fill="{ThemeResource AccentFillColorDefaultBrush}"
             RelativePanel.AlignLeftWithPanel="True"
             RelativePanel.AlignTopWithPanel="True" />

    <TextBlock x:Name="UserNameText"
               Text="김지훈"
               Margin="16,0,0,0"
               Style="{ThemeResource BodyStrongTextBlockStyle}"
               RelativePanel.RightOf="Avatar"
               RelativePanel.AlignTopWith="Avatar" />

    <TextBlock x:Name="UserRoleText"
               Text="Windows 앱 개발자 · 서울"
               Margin="16,4,0,0"
               Foreground="{ThemeResource TextFillColorSecondaryBrush}"
               RelativePanel.RightOf="Avatar"
               RelativePanel.Below="UserNameText" />

    <Button x:Name="EditButton"
            Content="프로필 편집"
            RelativePanel.AlignRightWithPanel="True"
            RelativePanel.AlignVerticalCenterWith="Avatar" />
</RelativePanel>
```

> **참고**: `RelativePanel`에서 A가 `RightOf="B"`이고 동시에 B가 `RightOf="A"`처럼 서로를 참조하면 레이아웃 시점에 순환 종속성(Circular dependency) 예외가 발생합니다. `VisualStateManager`로 속성을 변경할 때는 이전 상태에서 설정된 관계와 충돌하지 않도록 주의하세요.

## 5.4 VisualStateManager와 AdaptiveTrigger

반응형 UI의 핵심은 **화면 크기(브레이크포인트)에 따라 XAML 속성을 선언적으로 전환하는 것**입니다. UWP에서는 `VisualStateManager.VisualStateGroups`와 `AdaptiveTrigger`를 조합해 이 작업을 C# 코드 없이 처리합니다.

Microsoft Fluent Design에서 권장하는 대표적인 너비 브레이크포인트는 다음과 같습니다.

| 상태 이름 | `MinWindowWidth` | 대표 환경 | 일반적 레이아웃 전략 |
| :--- | :--- | :--- | :--- |
| `NarrowState` | `0` | 스냅된 좁은 창, 소형 화면 | 1열 수직 배치, 사이드 패널 숨김/오버레이 |
| `MediumState` | `641` | 태블릿, 중간 크기 데스크톱 창 | 여백 확대, 컴팩트 사이드바 또는 2열 축소 배치 |
| `WideState` | `1008` | 데스크톱 일반/와이드 모니터 | 다중 열 대시보드, 좌측 탐색 창 고정 펼침 |

### 실전 예제: 3단계 반응형 페이지 레이아웃

다음 예제는 창 너비에 따라 `DetailPanel`이 `SummaryPanel` 아래(좁은 화면)에서 오른쪽(중간/넓은 화면)으로 이동하고, 여백과 글꼴 스타일이 함께 바뀌는 완전한 페이지 구성입니다.

```xml
<Page
    x:Class="AdaptiveLayoutDemo.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

    <Grid x:Name="RootGrid">
        <VisualStateManager.VisualStateGroups>
            <VisualStateGroup x:Name="WindowSizeStates">
                <!-- 좁은 화면 (0 ~ 640 epx) -->
                <VisualState x:Name="NarrowState">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="0" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                        <Setter Target="RootGrid.Padding" Value="12" />
                        <Setter Target="HeaderText.FontSize" Value="22" />
                        <Setter Target="DetailPanel.(RelativePanel.Below)" Value="SummaryPanel" />
                        <Setter Target="DetailPanel.(RelativePanel.RightOf)" Value="" />
                        <Setter Target="DetailPanel.Margin" Value="0,12,0,0" />
                        <Setter Target="DetailPanel.Width" Value="NaN" />
                        <Setter Target="SummaryPanel.(RelativePanel.AlignRightWithPanel)" Value="True" />
                    </VisualState.Setters>
                </VisualState>

                <!-- 중간 화면 (641 ~ 1007 epx) -->
                <VisualState x:Name="MediumState">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="641" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                        <Setter Target="RootGrid.Padding" Value="20" />
                        <Setter Target="HeaderText.FontSize" Value="28" />
                        <Setter Target="SummaryPanel.Width" Value="260" />
                        <Setter Target="DetailPanel.(RelativePanel.RightOf)" Value="SummaryPanel" />
                        <Setter Target="DetailPanel.(RelativePanel.Below)" Value="" />
                        <Setter Target="DetailPanel.Margin" Value="16,0,0,0" />
                        <Setter Target="DetailPanel.(RelativePanel.AlignRightWithPanel)" Value="True" />
                    </VisualState.Setters>
                </VisualState>

                <!-- 넓은 화면 (1008 epx 이상) -->
                <VisualState x:Name="WideState">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="1008" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                        <Setter Target="RootGrid.Padding" Value="32" />
                        <Setter Target="HeaderText.FontSize" Value="34" />
                        <Setter Target="SummaryPanel.Width" Value="340" />
                        <Setter Target="DetailPanel.(RelativePanel.RightOf)" Value="SummaryPanel" />
                        <Setter Target="DetailPanel.(RelativePanel.Below)" Value="" />
                        <Setter Target="DetailPanel.Margin" Value="24,0,0,0" />
                        <Setter Target="DetailPanel.(RelativePanel.AlignRightWithPanel)" Value="True" />
                    </VisualState.Setters>
                </VisualState>
            </VisualStateGroup>
        </VisualStateManager.VisualStateGroups>

        <Grid RowSpacing="16">
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto" />
                <RowDefinition Height="*" />
            </Grid.RowDefinitions>

            <TextBlock x:Name="HeaderText"
                       Text="월간 서비스 현황"
                       FontWeight="SemiBold" />

            <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto">
                <RelativePanel>
                    <Border x:Name="SummaryPanel"
                            Padding="16"
                            CornerRadius="8"
                            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                            RelativePanel.AlignLeftWithPanel="True"
                            RelativePanel.AlignTopWithPanel="True">
                        <StackPanel Spacing="8">
                            <TextBlock Text="요약 지표" Style="{ThemeResource SubtitleTextBlockStyle}" />
                            <TextBlock Text="활성 사용자: 12,480명" />
                            <TextBlock Text="응답 속도: 평균 142ms" />
                            <TextBlock Text="오류율: 0.12%" />
                        </StackPanel>
                    </Border>

                    <Border x:Name="DetailPanel"
                            Padding="16"
                            CornerRadius="8"
                            Background="{ThemeResource CardBackgroundFillColorDefaultBrush}"
                            RelativePanel.AlignTopWithPanel="True">
                        <StackPanel Spacing="8">
                            <TextBlock Text="상세 로그" Style="{ThemeResource SubtitleTextBlockStyle}" />
                            <TextBlock TextWrapping="Wrap"
                                       Text="창 크기를 조절하면 요약 패널과 상세 패널이 좁은 화면에서는 세로로, 넓은 화면에서는 가로로 자동 재배치됩니다." />
                        </StackPanel>
                    </Border>
                </RelativePanel>
            </ScrollViewer>
        </Grid>
    </Grid>
</Page>
```

> **주의**: `Setter`로 연결 속성(Attached Property)을 변경할 때는 `Target="DetailPanel.(RelativePanel.Below)"`처럼 괄호로 감싸야 합니다. 또한 `VisualState`를 빠져나갈 때 이전 상태의 값이 남아 충돌하지 않도록 `RelativePanel.Below`를 해제하는 `Value=""` 설정을 명시하는 습관이 중요합니다.

## 5.5 SplitView로 반응형 셸과 사이드 패널 구현

7장에서 다룰 WinUI 2의 `NavigationView`는 내부적으로 `SplitView`와 유사한 반응형 동작을 자동으로 제공합니다. 하지만 사용자 정의 필터 패널, 문서 개요 창, 마스터-디테일 보조 창을 직접 설계할 때는 `SplitView`를 직접 사용하는 경우가 많습니다.

`SplitView`의 핵심 속성인 `DisplayMode`는 4가지 동작을 제공합니다.

| `DisplayMode` | 닫혀 있을 때 | 열려 있을 때 | 적합한 화면 크기 |
| :--- | :--- | :--- | :--- |
| `Overlay` | 패널이 보이지 않음 | 본문 위로 겹쳐서 표시됨 | 좁은 창(Narrow) |
| `Inline` | 패널이 보이지 않음 | 본문을 옆으로 밀어내고 나란히 표시 | 넓은 창(Wide) |
| `CompactOverlay` | 아이콘 너비(`CompactPaneLength`)만큼 표시 | 본문 위로 겹쳐서 펼쳐짐 | 중간 창(Medium) |
| `CompactInline` | 아이콘 너비만큼 표시 | 본문을 밀어내며 나란히 펼쳐짐 | 중간~넓은 창 |

다음은 `VisualStateManager`와 `SplitView`를 결합해 창 크기에 따라 `DisplayMode`와 열림 상태를 자동 전환하는 예제입니다.

```xml
<Grid>
    <VisualStateManager.VisualStateGroups>
        <VisualStateGroup>
            <VisualState x:Name="CompactView">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="0" />
                </VisualState.StateTriggers>
                <VisualState.Setters>
                    <Setter Target="MainSplitView.DisplayMode" Value="Overlay" />
                    <Setter Target="MainSplitView.IsPaneOpen" Value="False" />
                </VisualState.Setters>
            </VisualState>
            <VisualState x:Name="TabletView">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="641" />
                </VisualState.StateTriggers>
                <VisualState.Setters>
                    <Setter Target="MainSplitView.DisplayMode" Value="CompactOverlay" />
                    <Setter Target="MainSplitView.IsPaneOpen" Value="False" />
                </VisualState.Setters>
            </VisualState>
            <VisualState x:Name="DesktopView">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="1008" />
                </VisualState.StateTriggers>
                <VisualState.Setters>
                    <Setter Target="MainSplitView.DisplayMode" Value="CompactInline" />
                    <Setter Target="MainSplitView.IsPaneOpen" Value="True" />
                </VisualState.Setters>
            </VisualState>
        </VisualStateGroup>
    </VisualStateManager.VisualStateGroups>

    <SplitView x:Name="MainSplitView"
               OpenPaneLength="240"
               CompactPaneLength="48"
               DisplayMode="CompactInline"
               IsPaneOpen="True">
        <SplitView.Pane>
            <StackPanel Padding="4,12" Spacing="4">
                <Button x:Name="TogglePaneButton"
                        Click="TogglePaneButton_Click"
                        Width="40"
                        Height="40"
                        Background="Transparent">
                    <FontIcon Glyph="&#xE700;" FontSize="16" />
                </Button>
                <StackPanel Orientation="Horizontal" Spacing="16" Padding="10,8">
                    <FontIcon Glyph="&#xE80F;" FontSize="16" />
                    <TextBlock Text="홈" VerticalAlignment="Center" />
                </StackPanel>
                <StackPanel Orientation="Horizontal" Spacing="16" Padding="10,8">
                    <FontIcon Glyph="&#xE713;" FontSize="16" />
                    <TextBlock Text="설정" VerticalAlignment="Center" />
                </StackPanel>
            </StackPanel>
        </SplitView.Pane>

        <SplitView.Content>
            <Grid Padding="24">
                <TextBlock Text="본문 콘텐츠 영역" Style="{ThemeResource TitleTextBlockStyle}" />
            </Grid>
        </SplitView.Content>
    </SplitView>
</Grid>
```

코드 비하인드에서는 토글 버튼 클릭 시 `IsPaneOpen` 값만 반전시키면 됩니다.

```csharp
private void TogglePaneButton_Click(object sender, RoutedEventArgs e)
{
    MainSplitView.IsPaneOpen = !MainSplitView.IsPaneOpen;
}
```

## 5.6 사용자 정의 StateTriggerBase 만들기

기본 `AdaptiveTrigger`는 창의 너비(`MinWindowWidth`)와 높이(`MinWindowHeight`)만 감지합니다. 만약 **가로/세로 비율**, **입력 방식(터치/마우스)**, **네트워크 연결 상태** 같은 조건으로 `VisualState`를 전환하고 싶다면 `StateTriggerBase`를 상속해 사용자 정의 트리거를 구현할 수 있습니다.

다음은 창의 가로가 세로보다 긴지(Landscape) 여부를 판별하는 간단한 트리거입니다.

```csharp
using Windows.UI.Xaml;

namespace AdaptiveLayoutDemo.Triggers
{
    public sealed class OrientationTrigger : StateTriggerBase
    {
        public static readonly DependencyProperty IsLandscapeProperty =
            DependencyProperty.Register(
                nameof(IsLandscape),
                typeof(bool),
                typeof(OrientationTrigger),
                new PropertyMetadata(true, OnIsLandscapeChanged));

        public bool IsLandscape
        {
            get => (bool)GetValue(IsLandscapeProperty);
            set => SetValue(IsLandscapeProperty, value);
        }

        public OrientationTrigger()
        {
            Window.Current.SizeChanged += (s, e) => UpdateTrigger();
            UpdateTrigger();
        }

        private static void OnIsLandscapeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            ((OrientationTrigger)d).UpdateTrigger();
        }

        private void UpdateTrigger()
        {
            var bounds = Window.Current.Bounds;
            bool currentlyLandscape = bounds.Width >= bounds.Height;
            SetActive(currentlyLandscape == IsLandscape);
        }
    }
}
```

XAML에서는 일반 `AdaptiveTrigger`와 똑같은 위치에 배치해 사용합니다.

```xml
<VisualState x:Name="LandscapeState">
    <VisualState.StateTriggers>
        <triggers:OrientationTrigger IsLandscape="True" />
    </VisualState.StateTriggers>
    <VisualState.Setters>
        <Setter Target="ContentStack.Orientation" Value="Horizontal" />
    </VisualState.Setters>
</VisualState>
```

> **참고**: `Window.Current.SizeChanged` 이벤트를 구독하는 트리거를 페이지마다 반복 생성하면 페이지가 닫힌 뒤에도 참조가 남아 메모리 누수가 발생할 수 있습니다. 실제 서비스 앱에서는 `Unloaded` 시점에 이벤트를 해제하거나 `WeakEventListener` 패턴(또는 CommunityToolkit의 `StateTrigger` 계열 헬퍼)을 사용하는 것이 안전합니다.

## 5.7 적응형 레이아웃 작성 시 흔한 실수

1. **고정 너비 남발**: 카드나 버튼 컨테이너에 `Width="600"`을 고정하면 좁은 창(예: 500 epx)에서 화면 밖으로 잘립니다. 고정 너비 대신 `MaxWidth`와 `HorizontalAlignment="Stretch"`를 조합하세요.
2. **이름(`x:Name`) 누락**: `VisualState.Setters`의 `Target`은 대상 요소에 `x:Name`이 반드시 지정되어 있어야 작동합니다.
3. **비교 기준 혼동**: `AdaptiveTrigger`는 페이지(`Page`)의 너비가 아니라 **앱 창(`Window`)의 너비**를 기준으로 평가됩니다. 분할 영역 내부의 너비에 따라 반응해야 한다면 `UserControl` 내부에서 `SizeChanged`를 처리하거나 트리거를 별도로 구성해야 합니다.
4. **지나치게 많은 시각 상태**: 브레이크포인트가 6~7개로 늘어나면 유지보수가 급격히 어려워집니다. 대부분의 UWP 앱은 `Narrow(0)`, `Medium(641)`, `Wide(1008)` 2~3단계만으로 충분히 쾌적한 UX를 제공합니다.

## 요약

- UWP는 물리 픽셀이 아닌 **유효 픽셀(epx)** 단위를 사용해 다양한 해상도와 배율에서 일관된 체감 크기를 유지합니다.
- `Grid`는 행·열 기반 2차원 배치, `StackPanel`은 단일 방향 정렬, `RelativePanel`은 형제 요소 기준의 유연한 재배치에 적합합니다.
- `VisualStateManager`와 `AdaptiveTrigger`를 사용하면 창 너비 브레이크포인트(0 / 641 / 1008 epx)에 따라 XAML 속성을 선언적으로 전환할 수 있습니다.
- `SplitView`의 `DisplayMode`(`Overlay`, `Inline`, `CompactOverlay`, `CompactInline`)를 시각 상태와 연동하면 반응형 내비게이션과 사이드 패널을 쉽게 구현할 수 있습니다.
- 너비·높이 이외의 조건이 필요하면 `StateTriggerBase`를 상속해 사용자 정의 트리거를 작성하되, 이벤트 구독에 따른 메모리 누수에 주의해야 합니다.

## 연습문제

1. `Grid`의 `RowDefinitions`와 `ColumnDefinitions`, `RowSpacing`/`ColumnSpacing`을 사용해 상단 헤더, 좌측 메뉴, 중앙 본문, 하단 상태 표시줄로 구성된 4영역 대시보드 레이아웃을 XAML로 작성하세요.
2. `StackPanel` 내부에 `ListView`를 배치했을 때 발생할 수 있는 성능 문제를 UI 가상화 관점에서 설명하고, 올바른 해결 방법을 제시하세요.
3. 본문의 `RelativePanel` 프로필 카드 예제에 "메시지 보내기" 버튼을 추가하고, 창 너비가 `640 epx` 이하일 때는 두 버튼이 프로필 정보 아래로 나란히 내려오도록 `VisualStateManager`를 확장하세요.
4. `SplitView`의 4가지 `DisplayMode` 차이점을 정리하고, 데스크톱(1280 epx)과 소형 스냅 창(480 epx)에서 각각 어떤 모드를 선택하는 것이 사용자 경험에 유리한지 근거와 함께 서술하세요.
5. `StateTriggerBase`를 상속해 창의 너비가 높이의 1.5배 이상인 울트라 와이드 상태인지 판별하는 `UltraWideTrigger` 클래스를 작성하고, `Page.Unloaded` 시 이벤트 누수를 방지하는 방법을 코드에 반영하세요.

---

📖 [◀ 이전: 4장. UWP XAML과 WinUI 2 기초](ch04-UWPXAML과WinUI2기초.md) | [목차](00-목차.md) | [다음: 6장. 기본 컨트롤과 WinUI 2 현대 컨트롤 ▶](ch06-기본컨트롤과WinUI2현대컨트롤.md)
