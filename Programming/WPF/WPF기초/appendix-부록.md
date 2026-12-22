# 부록. WPF 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 업무용 태스크 대시보드](ch18-실전프로젝트업무용태스크대시보드.md) | [목차](00-목차.md)

---

실무 개발 중 자주 찾아보는 XAML 레이아웃, 데이터 바인딩, 라우티드 이벤트, MVVM 설계 원칙, 그리고 WinForms에서 WPF로 전환할 때의 대응표를 한곳에 정리했습니다.

---

## A.1 XAML 레이아웃 패널 치트시트

| 패널 | 배치 방식 | 주요 첨부 프로퍼티 | 대표적인 사용처 |
| --- | --- | --- | --- |
| `Grid` | 행·열 테이블 (`Auto`, `*`, 고정 px) | `Grid.Row`, `Grid.Column`, `RowSpan`, `ColumnSpan` | 창 전체 골격, 입력 폼, 반응형 분할 화면 |
| `StackPanel` | 수평/수직 한 방향 순차 배치 | `Orientation` | 버튼 그룹, 툴바, 단순 항목 나열 |
| `DockPanel` | 상·하·좌·우 가장자리 고정 + 나머지 채우기 | `DockPanel.Dock`, `LastChildFill` | 메뉴/툴바/상태바가 있는 메인 프레임 |
| `WrapPanel` | 공간 부족 시 다음 줄로 자동 줄바꿈 | `Orientation`, `ItemWidth`, `ItemHeight` | 태그 목록, 썸네일 갤러리 |
| `UniformGrid` | 모든 셀이 동일한 크기 | `Rows`, `Columns` | KPI 요약 카드, 계산기 키패드 |
| `Canvas` | 절대 좌표(`X`, `Y`) 배치 | `Canvas.Left`, `Canvas.Top` | 도형 그리기, 다이어그램 편집기 |

```xml
<Grid Margin="12">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />   <!-- 내용 크기에 맞춤 -->
        <RowDefinition Height="*" />      <!-- 남은 공간 모두 차지 -->
        <RowDefinition Height="32" />     <!-- 고정 32 DIP -->
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="2*" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
</Grid>
```

> **참고**: `Margin`은 바깥쪽 여백, `Padding`은 안쪽 여백입니다. 값은 `"전체"`, `"좌우,상하"`, `"좌,상,우,하"` 순서로 지정합니다.

---

## A.2 데이터 바인딩 치트시트

### 주요 바인딩 모드 (`BindingMode`)

| 모드 | 흐름 | 기본 적용 예시 |
| --- | --- | --- |
| `OneWay` | 소스 → 타깃 | `TextBlock.Text`, 읽기 전용 라벨 |
| `TwoWay` | 소스 ↔ 타깃 | `TextBox.Text`, `CheckBox.IsChecked`, `ComboBox.SelectedItem` |
| `OneTime` | 최초 1회 소스 → 타깃 | 변하지 않는 ID, 정적 메타데이터 (성능 최적) |
| `OneWayToSource` | 타깃 → 소스 | 읽기 전용 UI 상태를 ViewModel에 전달할 때 |

### `UpdateSourceTrigger`

- `PropertyChanged`: 입력할 때마다 즉시 소스 갱신 (`TextBox` 검색창에 필수)
- `LostFocus`: 포커스를 잃을 때 갱신 (`TextBox` 기본값)
- `Explicit`: 코드에서 `BindingExpression.UpdateSource()` 호출 시 갱신

### 자주 쓰는 바인딩 문법

```xml
<!-- 기본 양방향 + 즉시 갱신 -->
<TextBox Text="{Binding SearchText, UpdateSourceTrigger=PropertyChanged}" />

<!-- 다른 컨트롤의 속성 참조 -->
<TextBlock Text="{Binding ElementName=TitleBox, Path=Text}" />

<!-- 문자열 포맷팅 (중괄호 이스케이프 {} 주의) -->
<TextBlock Text="{Binding Price, StringFormat={}{0:N0}원}" />
<TextBlock Text="{Binding DueDate, StringFormat=yyyy-MM-dd}" />

<!-- null 및 바인딩 실패 대체값 -->
<TextBlock Text="{Binding Nickname, TargetNullValue=(없음), FallbackValue=-}" />

<!-- 상위 컨트롤의 DataContext 접근 (DataGrid 행 내부 버튼 등) -->
<Button Command="{Binding DataContext.DeleteCommand,
                  RelativeSource={RelativeSource AncestorType=DataGrid}}"
        CommandParameter="{Binding}" />

<!-- 런타임 리소스 참조 vs 정적 리소스 참조 -->
<Border Background="{DynamicResource CardSurfaceBrush}"
        CornerRadius="{StaticResource DefaultCornerRadius}" />
```

---

## A.3 라우티드 이벤트 요약

WPF 이벤트는 시각적 트리를 따라 이동하며, 세 가지 라우팅 전략을 가집니다.

| 전략 | 이동 방향 | 네이밍 규칙 | 대표 이벤트 |
| --- | --- | --- | --- |
| 터널링(Tunneling) | 루트(`Window`) → 대상 컨트롤 | `Preview` 접두사 | `PreviewKeyDown`, `PreviewMouseDown` |
| 버블링(Bubbling) | 대상 컨트롤 → 루트(`Window`) | 접두사 없음 | `KeyDown`, `MouseDown`, `Click` |
| 직접(Direct) | 발생 컨트롤에서만 처리 | 일반 이름 | `MouseEnter`, `MouseLeave` |

- `e.Handled = true`로 설정하면 일반 핸들러로의 추가 전파가 중단됩니다.
- 터널링 이벤트에서 입력을 미리 가로채면 버블링 이벤트와 컨트롤 기본 동작(예: 문자 입력)을 차단할 수 있습니다.
- `PreviewMouseDown` → `MouseDown` 순서처럼 **항상 터널링이 먼저 실행된 뒤 버블링이 실행**됩니다.
- 이미 `Handled = true`가 된 이벤트를 감시해야 한다면 코드에서 `AddHandler(event, handler, handledEventsToo: true)`를 사용합니다.

---

## A.4 MVVM 실무 체크리스트

- [ ] **ViewModel의 순수성**: ViewModel에 `System.Windows.*` UI 컨트롤, `Window`, `MessageBox` 참조가 없는가?
- [ ] **서비스 추상화**: 파일 대화상자, JSON 저장, 설정, 테마, 다국어, 알림 창을 인터페이스(`I*Service`)로 분리했는가?
- [ ] **변경 알림**: UI에 바인딩되는 모든 가변 모델과 ViewModel이 `ObservableObject`(`INotifyPropertyChanged`)를 구현하는가?
- [ ] **커맨드 사용**: `Click` 이벤트 핸들러 대신 `ICommand` / `[RelayCommand]`를 사용하는가?
- [ ] **비동기 안전성**: 장시간 작업은 `async`/`await`로 처리하고, 백그라운드 스레드에서 `ObservableCollection<T>`을 직접 수정하지 않는가?
- [ ] **가상화 유지**: 대량 `ListView`/`DataGrid`를 `ScrollViewer` 안에 중첩하지 않고 `VirtualizationMode="Recycling"`을 설정했는가?
- [ ] **메모리 누수 방지**: 이벤트 구독 해제(`-=`) 또는 `WeakReferenceMessenger`를 사용하며, 정적 값 바인딩에 `Mode=OneTime`을 적용했는가?
- [ ] **바인딩 오류 점검**: 디버그 실행 후 출력(Output) 창에 `System.Windows.Data Error`가 없는가?
- [ ] **단위 테스트**: 핵심 필터, 계산, 유효성 검사, 저장/복구 로직에 대한 `xUnit` 테스트가 존재하는가?

---

## A.5 WinForms → WPF 전환 가이드

| 개념 / 컨트롤 | WinForms | WPF |
| --- | --- | --- |
| 화면 정의 | `*.Designer.cs` (C# 절대 좌표) | `*.xaml` (선언적 벡터 레이아웃) |
| 레이아웃 배치 | `Anchor`, `Dock`, `Location` | `Grid`, `StackPanel`, `DockPanel`, `Margin` |
| 텍스트 표시 / 입력 | `Label` / `TextBox` | `TextBlock` / `TextBox` |
| 리스트 / 표 | `ListView`, `DataGridView` | `ListBox`, `ListView`, `DataGrid` + `DataTemplate` |
| UI 스레드 호출 | `Control.Invoke` / `BeginInvoke` | `Dispatcher.Invoke` / `InvokeAsync` |
| 타이머 | `System.Windows.Forms.Timer` | `System.Windows.Threading.DispatcherTimer` |
| 모양 커스터마이징 | `OnPaint` / `Graphics` (GDI+) | `Style`, `ControlTemplate`, `Trigger`, `DrawingContext` |
| 데이터 연동 | 수동 컨트롤 대입, `BindingSource` | `Binding`, `DataContext`, `INotifyPropertyChanged`, MVVM |
| 단위 | 픽셀(Pixel) | 장치 독립 픽셀(DIP, 1/96인치) |
| 폴더 선택 대화상자 | `FolderBrowserDialog` | `Microsoft.Win32.OpenFolderDialog` (.NET 8+) |

### 전환 시 가장 중요한 사고방식 변화 3가지

1. **컨트롤을 이름으로 직접 조작하지 않기**: `txtTitle.Text = ...` 대신 ViewModel 프로퍼티를 바꾸고 데이터 바인딩으로 화면이 자동으로 갱신되게 합니다.
2. **좌표가 아닌 비율과 흐름으로 배치하기**: `Location`/`Size` 고정 배치 대신 `Grid`의 `Auto`와 `*`를 사용해 고해상도(DPI)와 창 크기 변화에 자연스럽게 대응합니다.
3. **데이터와 표현을 분리하기**: 목록에 문자열을 직접 `Items.Add()` 하지 말고, 도메인 모델 컬렉션을 바인딩하고 `DataTemplate`으로 시각적 표현을 정의합니다.

---

## A.6 의존성 프로퍼티 값 우선순위 요약

WPF에서 하나의 의존성 프로퍼티에 여러 경로로 값이 지정되면, 높은 우선순위가 낮은 우선순위를 덮어씁니다. (상위일수록 강함)

| 순위 | 소스 | 예시 |
| --- | --- | --- |
| 1 | 강제 변환(Coercion) | `CoerceValueCallback` 결과 |
| 2 | 애니메이션(Animation) | `Storyboard`, `DoubleAnimation` |
| 3 | 로컬 값(Local Value) | XAML 속성 직접 지정, 코드 대입, `Binding` |
| 4 | 템플릿 트리거 | `ControlTemplate.Triggers` |
| 5 | 스타일 트리거 | `Style.Triggers` |
| 6 | 테마 스타일 트리거 | OS 기본 테마 트리거 |
| 7 | 스타일 Setter | `Style.Setters` |
| 8 | 상속 값 | `FontSize`, `Foreground`, `DataContext` 등 |
| 9 | 기본값 | `PropertyMetadata`의 기본값 |

> **참고**: XAML에 `Background="Red"`처럼 로컬 값을 직접 적어 두면 `Style.Triggers`에서 `Background`를 바꿔도 반영되지 않습니다. 트리거로 제어할 속성은 반드시 `Style.Setters` 안에 기본값을 두어야 합니다.

---

## A.7 자주 쓰는 `IValueConverter` 패턴

```csharp
using System.Globalization;
using System.Windows;
using System.Windows.Data;

namespace TaskDashboard.Converters;

public sealed class InverseBooleanToVisibilityConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture) =>
        value is true ? Visibility.Collapsed : Visibility.Visible;

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture) =>
        value is not Visibility.Visible;
}
```

---

## A.8 자주 쓰는 .NET CLI 명령어

```powershell
# 새 WPF 프로젝트 생성
dotnet new wpf -n MyWpfApp

# 핵심 패키지 설치
dotnet add package CommunityToolkit.Mvvm
dotnet add package Microsoft.Extensions.DependencyInjection

# 빌드 및 테스트
dotnet build -c Release
dotnet test

# 단일 파일 Self-contained 배포 (win-x64)
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true `
  -o ./publish
```

---

📖 [◀ 이전: 18장. 실전 프로젝트: 업무용 태스크 대시보드](ch18-실전프로젝트업무용태스크대시보드.md) | [목차](00-목차.md)
