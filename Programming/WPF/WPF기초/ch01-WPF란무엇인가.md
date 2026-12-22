# 1장. WPF란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Windows 데스크톱 애플리케이션을 처음 개발하거나 오랜 기간 WinForms로 업무용 프로그램을 유지보수해 온 개발자라면, 한 번쯤은 "왜 여전히 WPF를 배우는가?"라는 질문을 던지게 됩니다. 웹 프레임워크와 크로스 플랫폼 UI 도구가 넘쳐나는 지금도 금융권 트레이딩 시스템, 제조 공정의 산업용 HMI(Human-Machine Interface), 병원·물류 ERP, 사내 관제 대시보드 등 높은 신뢰성과 정교한 화면 구성이 필요한 Windows 현장에서 WPF(Windows Presentation Foundation)는 가장 검증된 선택지입니다.

이 장에서는 WPF가 기존의 WinForms와 근본적으로 무엇이 다른지, 왜 DirectX 기반 벡터 렌더링이 고해상도(High-DPI) 환경에서 유리한지 살펴봅니다. 또한 WPF 화면을 지탱하는 핵심 구조인 논리적 트리(Logical Tree)와 시각적 트리(Visual Tree), 그리고 .NET 8/9 시대에 WinUI 3·Avalonia·MAUI와 비교했을 때 WPF가 차지하는 위치를 정리합니다.

---

## 1.1 WPF의 등장 배경과 핵심 철학

WPF는 Microsoft가 .NET Framework 3.0(2006년)과 함께 공개한 차세대 Windows GUI 프레임워크입니다. 이후 .NET Core 3.0부터 오픈소스로 전환되어 현대적인 .NET(현재 .NET 8 LTS, .NET 9) 런타임 위에서 계속 유지·발전하고 있습니다. .NET 9에서는 Windows 11의 Fluent 테마가 공식적으로 내장되어, 별도의 외부 라이브러리 없이도 현대적인 외관을 구현할 수 있게 되었습니다.

WPF가 WinForms의 단순한 후속작이 아닌 완전히 새로운 아키텍처로 설계된 이유는 다음 세 가지 철학에 있습니다.

### 1. 선언적 UI(XAML)와 비즈니스 로직(C#)의 분리

WinForms에서는 디자이너가 폼 위에 버튼을 올려놓으면 Visual Studio가 자동으로 C# 코드(`*.Designer.cs`)를 생성했습니다. UI 구조가 절차적 C# 코드로 뒤섞여 있다 보니, 디자이너와 개발자가 협업하거나 대규모 화면을 유지보수하기가 어려웠습니다.

WPF는 화면의 계층 구조, 스타일, 애니메이션, 데이터 연결 방식을 XML 기반의 선언적 마크업 언어인 **XAML**(Extensible Application Markup Language)로 기술합니다. 덕분에 화면 설계와 애플리케이션 로직이 명확하게 분리되며, 이는 이후에 배울 MVVM(Model-View-ViewModel) 아키텍처의 토대가 됩니다.

### 2. 모양(Appearance)과 동작(Behavior)의 분리

WinForms의 버튼은 운영체제가 그려 주는 사각형 버튼입니다. 모서리를 둥글게 만들거나 그라디언트를 넣고, 마우스를 올렸을 때 부드러운 전환 효과를 주려면 개발자가 `OnPaint` 메서드를 직접 재정의해 픽셀 단위로 그려야 했습니다.

WPF의 컨트롤은 **"무엇을 할 수 있는가(동작)"**만 정의합니다. 예를 들어 `Button`은 "클릭할 수 있는 컨트롤"이라는 의미와 동작을 가질 뿐, 반드시 직사각형일 필요가 없습니다. XAML의 `ControlTemplate`을 교체하면 클릭 이벤트와 키보드 포커스 기능은 그대로 유지한 채, 원형 아이콘이나 대시보드 카드 형태로 완전히 탈바꿈시킬 수 있습니다.

### 3. 데이터 중심의 UI 설계

WPF는 UI 컨트롤에 데이터를 직접 밀어 넣는 명령형 방식(`textBox.Text = user.Name;`) 대신, 데이터가 변하면 UI가 자동으로 갱신되는 **데이터 바인딩(Data Binding)**을 프레임워크의 중심에 둡니다. 목록의 정렬, 필터링, 그룹화, 유효성 검사 역시 UI 이벤트 핸들러에 일일이 작성하지 않고 선언적으로 연결할 수 있습니다.

---

## 1.2 GDI+에서 DirectX로: 벡터 기반 렌더링과 DIP

기존 WinForms는 Windows의 오래된 그래픽 서브시스템인 GDI/GDI+(그리고 Win32 User32 컨트롤)를 사용합니다. GDI는 본래 CPU가 비트맵 픽셀을 직접 계산해 화면에 찍어 주는 **래스터(Raster) 기반** 엔진입니다. 반면 WPF는 처음부터 **DirectX 기반 벡터(Vector) 렌더링 엔진**(내부 구성 요소: `milcore.dll`)을 사용합니다.

이 차이는 현대적인 Windows 데스크톱 환경에서 세 가지 큰 장점으로 이어집니다.

### 하드웨어 가속

WPF는 도형, 텍스트, 이미지, 애니메이션, 투명도 블렌딩을 GPU(그래픽 카드)로 가속합니다. 복잡한 관제 화면에서 수십 개의 게이지가 동시에 움직이거나 부드러운 전환 애니메이션이 재생되어도 CPU 점유율이 낮게 유지됩니다.

> **참고**: 그래픽 드라이버나 가상 머신(RDP 등) 환경에서 하드웨어 가속을 사용할 수 없으면, WPF는 자동으로 소프트웨어 렌더링 모드로 전환하여 화면이 깨지지 않도록 보장합니다.

### 해상도 독립성(Resolution Independence)과 DIP

4K 모니터(배율 150% 또는 200%)와 일반 FHD 노트북(배율 100%)을 함께 연결해 쓰는 듀얼 모니터 환경에서, 픽셀(Pixel) 단위로 좌표를 고정하는 UI는 쉽게 뭉개지거나 글자가 잘립니다.

WPF는 물리적 픽셀 대신 **장치 독립적 픽셀(DIP, Device-Independent Pixel)**을 기본 단위로 사용합니다. WPF에서 `1 DIP`는 **1/96 인치**로 정의됩니다.

- 96 DPI 화면(배율 100%)에서는 `1 DIP = 1 물리적 픽셀`입니다.
- 144 DPI 화면(배율 150%)에서는 `1 DIP = 1.5 물리적 픽셀`입니다.
- 192 DPI 화면(배율 200%)에서는 `1 DIP = 2 물리적 픽셀`입니다.

따라서 XAML에서 버튼의 너비를 `Width="120"`으로 지정하면, 운영체제의 배율 설정이 100%이든 200%이든 실제 모니터 상의 물리적 크기는 거의 동일하게(약 1.25인치) 유지되며, 모든 선과 글자가 벡터로 다시 그려지기 때문에 계단 현상(흐려짐) 없이 선명합니다.

### 벡터 변환의 자유로움

모든 UI 요소가 수학적 벡터 정보로 표현되므로, 확대(`ScaleTransform`), 회전(`RotateTransform`), 기울이기(`SkewTransform`), 이동(`TranslateTransform`) 같은 변환을 컨트롤 전체에 적용해도 화질이 저하되지 않습니다. 심지어 텍스트 상자나 버튼이 15도 기울어진 상태에서도 사용자가 글자를 입력하거나 마우스로 클릭하는 히트 테스트(Hit Testing)가 정확하게 동작합니다.

| 구분 | WinForms (GDI+ / User32) | WPF (DirectX / milcore) |
| :--- | :--- | :--- |
| 렌더링 엔진 | CPU 기반 GDI / GDI+ | GPU 가속 DirectX 기반 벡터 렌더링 |
| 좌표 단위 | 물리적 픽셀(Pixel) | 장치 독립적 픽셀(DIP, 1/96인치) |
| 고해상도(High-DPI) | 별도 설정 및 보정 코드 필요 | 기본적으로 선명하게 자동 스케일링 |
| 컨트롤 구조 | OS 네이티브 HWND 핸들 래핑 | 경량 벡터 요소(컨트롤당 별도 HWND 없음) |
| UI 정의 방식 | C# 코드(`*.Designer.cs`) | 선언적 XAML 마크업 |
| 스타일·커스터마이징 | `OnPaint` 오버라이드 위주 | `Style`, `Trigger`, `ControlTemplate` |
| 데이터 연동 | 수동 대입 및 제한적 바인딩 | 강력한 양방향 바인딩과 MVVM 지원 |

---

## 1.3 WPF의 핵심 아키텍처와 계층 구조

WPF 애플리케이션이 실행되면 내부적으로 여러 계층의 어셈블리가 협력하여 화면을 구성합니다. 크게 관리 코드(Managed Code) 계층과 비관리 코드(Unmanaged Code) 계층으로 나뉩니다.

1. **`PresentationFramework.dll` (상위 프레임워크 계층)**
   `Window`, `Button`, `TextBox`, `DataGrid` 같은 컨트롤과 레이아웃, 스타일, 템플릿, 데이터 바인딩, 애니메이션 스토리보드 등 개발자가 주로 직접 다루는 클래스가 들어 있습니다.
2. **`PresentationCore.dll` (핵심 UI 계층)**
   UI 요소의 기본 클래스인 `UIElement`, `Visual`, 라우티드 이벤트, 입력 시스템(마우스·키보드), 2D/3D 기본 그래픽 프리미티브를 제공합니다.
3. **`WindowsBase.dll` (기반 인프라 계층)**
   UI 스레드를 관리하는 `Dispatcher`, 의존성 프로퍼티 시스템의 핵심인 `DependencyObject`와 `DependencyProperty`, 스레드 안전성을 지원하는 기본 타입들이 모여 있습니다.
4. **`milcore.dll` (미디어 통합 계층, Unmanaged C++)**
   성능이 가장 중요한 렌더링 합성 엔진입니다. 관리 코드 계층에서 보낸 그리기 명령을 받아 DirectX 호출로 변환합니다.
5. **Direct3D / Desktop Window Manager (DWM)**
   실제 GPU를 제어해 화면에 프레임을 출력합니다.

### WinForms와 다른 창(Window) 핸들 구조

WinForms에서는 버튼, 라벨, 패널 하나하나가 모두 Windows 운영체제의 고유한 창 핸들(`HWND`)을 가집니다. 화면에 수백 개의 컨트롤을 배치하면 OS 리소스(USER 객체)를 많이 소모하고, 투명 배경을 겹치기(오버랩) 어렵습니다.

반면 WPF에서는 최상위 `Window`만 하나의 `HWND`를 가집니다. 그 안의 모든 버튼, 텍스트, 아이콘, 패널은 별도의 `HWND` 없이 WPF의 단일 캔버스 위에 직접 합성됩니다. 이를 **컨트롤리스(Control-less) 또는 HWND-less 아키텍처**라고 부르며, 덕분에 투명도(`Opacity`), 자유로운 중첩 배치, 벡터 클리핑, 회전 효과를 아무런 제약 없이 사용할 수 있습니다.

> **주의**: 이러한 구조 때문에 구형 Win32 컨트롤이나 WinForms 컨트롤을 `WindowsFormsHost`로 WPF 창 안에 띄울 때는 항상 **에어스페이스(Airspace) 문제**가 발생합니다. `HWND`를 가진 영역은 WPF가 그리는 다른 요소보다 항상 맨 위에 표시되므로, 그 위에 반투명 팝업이나 WPF 그래픽을 겹쳐 그릴 수 없습니다.

---

## 1.4 논리적 트리와 시각적 트리

WPF UI는 계층적인 트리(Tree) 구조로 표현됩니다. 특이한 점은 WPF가 같은 화면을 **두 가지 관점의 트리**로 동시에 바라본다는 것입니다.

### 논리적 트리(Logical Tree)

개발자가 XAML에 직접 작성한 요소들의 부모-자식 관계입니다. 컨트롤의 **내용(Content)**과 의미론적 구조를 나타냅니다.

예를 들어 다음과 같은 간단한 XAML이 있다고 가정해 보겠습니다.

```xml
<Window x:Class="WpfIntro.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="트리 구조 예제" Height="200" Width="320">
    <StackPanel Margin="20">
        <TextBlock Text="안녕하세요, WPF!" FontSize="16" />
        <Button Content="확인" Margin="0,12,0,0" />
    </StackPanel>
</Window>
```

이 XAML의 **논리적 트리**는 매우 단순합니다.

```text
Window
└── StackPanel
    ├── TextBlock
    └── Button
        └── "확인" (문자열 콘텐츠)
```

논리적 트리는 다음과 같은 작업에 사용됩니다.
- **리소스 탐색**: 자식 요소에서 `StaticResource`나 `DynamicResource`를 찾을 때 논리적 트리를 따라 부모 방향으로 올라갑니다.
- **프로퍼티 상속**: `Window`에 `FontSize="14"`를 설정하면 그 아래의 `StackPanel`, `TextBlock`, `Button`에 글꼴 크기가 자동으로 상속됩니다.
- **`DataContext` 상속**: 상위 패널에 지정한 ViewModel이 하위 컨트롤들에 자연스럽게 전달됩니다.

### 시각적 트리(Visual Tree)

실제로 화면에 **렌더링되는 모든 시각 요소**를 전개한 상세 트리입니다. 논리적 트리에서는 단순히 `Button` 하나로 보였던 요소가, 시각적 트리 안에서는 테두리(`Border`), 여백과 콘텐츠 배치자(`ContentPresenter`), 텍스트 출력기(`TextBlock`) 등으로 펼쳐집니다.

앞선 예제의 `Button` 부분을 시각적 트리로 확장하면 다음과 같은 형태가 됩니다.

```text
Window
└── Border (창 테두리)
    └── AdornerDecorator
        └── ContentPresenter
            └── StackPanel
                ├── TextBlock
                └── Button
                    └── ButtonChrome (또는 Border - 테마에 따라 다름)
                        └── ContentPresenter
                            └── TextBlock ("확인")
```

시각적 트리는 다음과 같은 작업에 사용됩니다.
- **렌더링 및 레이아웃 계산**: 요소의 크기 측정(`Measure`)과 위치 배치(`Arrange`)를 수행합니다.
- **라우티드 이벤트 전파**: 마우스 클릭이나 키보드 입력이 버블링·터널링될 때 시각적 트리를 따라 이동합니다.
- **히트 테스트(Hit Testing)**: 마우스 커서 아래에 어떤 시각 요소가 있는지 판별합니다.

> **팁**: WPF에서는 `LogicalTreeHelper`와 `VisualTreeHelper` 클래스를 사용해 두 트리를 코드에서 직접 순회할 수 있습니다. 또한 Visual Studio 실행 중에 **라이브 비주얼 트리(Live Visual Tree)** 창을 열면 현재 화면의 실제 시각적 트리를 실시간으로 검사할 수 있어, UI 버그를 찾을 때 매우 유용합니다.

### 코드로 두 트리 확인하기

아래 C# 코드는 창이 로드된 뒤 `LogicalTreeHelper`와 `VisualTreeHelper`를 이용해 논리적 트리와 시각적 트리의 차이를 디버그 출력 창에 표시하는 예제입니다.

```csharp
using System.Diagnostics;
using System.Windows;
using System.Windows.Media;

namespace WpfIntro;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        Loaded += MainWindow_Loaded;
    }

    private void MainWindow_Loaded(object sender, RoutedEventArgs e)
    {
        Debug.WriteLine("=== 논리적 트리 ===");
        PrintLogicalTree(this, 0);

        Debug.WriteLine("=== 시각적 트리 ===");
        PrintVisualTree(this, 0);
    }

    private static void PrintLogicalTree(DependencyObject? node, int depth)
    {
        if (node is null) return;

        Debug.WriteLine($"{new string(' ', depth * 2)}{node.GetType().Name}");

        foreach (var child in LogicalTreeHelper.GetChildren(node))
        {
            if (child is DependencyObject childObj)
            {
                PrintLogicalTree(childObj, depth + 1);
            }
            else if (child is not null)
            {
                Debug.WriteLine($"{new string(' ', (depth + 1) * 2)}{child}");
            }
        }
    }

    private static void PrintVisualTree(DependencyObject? node, int depth)
    {
        if (node is null) return;

        Debug.WriteLine($"{new string(' ', depth * 2)}{node.GetType().Name}");

        int count = VisualTreeHelper.GetChildrenCount(node);
        for (int i = 0; i < count; i++)
        {
            PrintVisualTree(VisualTreeHelper.GetChild(node, i), depth + 1);
        }
    }
}
```

이 코드를 실행해 보면 논리적 트리는 대략 5줄 안팎으로 끝나지만, 시각적 트리는 컨트롤 템플릿 내부의 `Border`, `ContentPresenter`, `AdornerDecorator`, `TextBlock`까지 포함되어 훨씬 깊고 자세하게 출력되는 것을 확인할 수 있습니다.

---

## 1.5 .NET 8/9 시대의 Windows UI 프레임워크 비교

WPF를 선택하기 전에 현재 .NET 생태계에서 선택할 수 있는 주요 데스크톱 UI 프레임워크들을 객관적으로 비교해 볼 필요가 있습니다.

| 프레임워크 | 지원 OS | UI 언어 | 렌더링 기반 | 성숙도 및 생태계 | 적합한 프로젝트 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WPF** | Windows 전용 | XAML | DirectX 벡터 | 매우 높음 (풍부한 상용 컨트롤·자료) | 사내 ERP, 산업용 HMI, 금융·관제 앱, 대규모 Windows 업무 SW |
| **WinForms** | Windows 전용 | C# 코드 | GDI+ / Win32 | 매우 높음 (레거시 강점) | 아주 단순한 내부 유틸리티, 기존 WinForms 유지보수 |
| **WinUI 3** | Windows 10/11 | XAML | DirectComposition | 성장 중 (최신 Fluent UI 기본) | Windows 11 네이티브 외관이 최우선인 신규 소비자용 앱 |
| **Avalonia** | Windows, macOS, Linux | XAML (WPF 유사) | Skia | 높음 (빠르게 성장) | Windows·macOS·Linux를 동시에 지원해야 하는 데스크톱 앱 |
| **.NET MAUI** | Windows, macOS, iOS, Android | XAML | 플랫폼 네이티브 | 보통 (모바일 중심) | 모바일 앱이 주력이고 데스크톱을 함께 지원하는 프로젝트 |

### 그럼에도 지금 WPF를 배워야 하는 이유

1. **압도적인 안정성과 서드파티 생태계**
   DevExpress, Telerik, Syncfusion, Infragistics 같은 상용 UI 벤더와 MaterialDesignInXaml, WPF UI, MahApps.Metro 같은 오픈소스 라이브러리 모두 WPF에서 가장 완성도 높은 컴포넌트(특히 고성능 `DataGrid`, 차트, 도킹 레이아웃, 리포트)를 제공합니다.
2. **전환 비용이 낮은 XAML·MVVM 지식**
   WPF에서 익힌 XAML 문법, 데이터 바인딩, `ICommand`, MVVM 패턴, 의존성 프로퍼티 개념은 **WinUI 3, Avalonia, .NET MAUI, Uno Platform**으로 거의 그대로 이어집니다. 특히 Avalonia는 의도적으로 WPF와 매우 유사한 API를 채택하고 있습니다.
3. **최신 .NET 8/9 지원 지속**
   WPF는 과거의 .NET Framework 4.8에만 머물러 있지 않습니다. .NET 8/9에서는 최신 C# 문법(Primary Constructor, Collection Expressions, Source Generator 등), 고성능 `System.Text.Json`, 의존성 주입(`Microsoft.Extensions.DependencyInjection`), AOT 친화적 생태계 도구들을 그대로 활용할 수 있습니다.
4. **.NET 9의 Windows 11 Fluent 테마 도입**
   .NET 9부터 `App.xaml`에 한 줄의 리소스 딕셔너리(`ThemeMode="System"` 등)만 설정하면 기본 컨트롤들이 Windows 11의 라이트/다크 모드와 Fluent 디자인으로 자연스럽게 렌더링됩니다.

> **참고**: 만약 macOS와 Linux를 반드시 지원해야 하는 신규 프로젝트라면 **Avalonia**가 훌륭한 대안입니다. 반대로 대상 환경이 Windows로 확정되어 있고, 복잡한 화면 구성과 검증된 안정성이 중요하다면 **WPF**는 여전히 가장 생산적인 선택입니다.

---

## 1.6 요약: 이 책에서 배울 여정

WPF는 단순히 버튼을 배치하고 클릭 이벤트를 연결하는 수준을 넘어, 제대로 설계된 아키텍처를 익혔을 때 진가가 발휘됩니다. 앞으로의 장들은 다음 순서로 진행됩니다.

- **1부 (1~4장)**: WPF의 렌더링 원리, 개발 환경 설정, XAML 문법, 레이아웃 패널을 익혀 반응형 화면의 뼈대를 세웁니다.
- **2부 (5~8장)**: 기본 컨트롤과 함께 WPF만의 강력한 메커니즘인 라우티드 이벤트, 의존성 프로퍼티, 스타일·트리거·컨트롤 템플릿을 다룹니다.
- **3부 (9~12장)**: 데이터 바인딩, 컬렉션 뷰와 `DataGrid`, `CommunityToolkit.Mvvm`을 활용한 MVVM 패턴, 의존성 주입(DI)으로 유지보수 가능한 앱 구조를 설계합니다.
- **4부 (13~16장)**: 2D 벡터 그래픽과 애니메이션, 사용자 정의 컨트롤, `Dispatcher`와 비동기 처리, 파일 입출력 및 테마·다국어 전환을 구현합니다.
- **5부 (17~18장)**: 성능 최적화, 단위 테스트, 단일 파일 배포를 익히고, 모든 개념을 통합한 업무용 태스크 대시보드를 완성합니다.

---

## 요약

- **WPF**는 선언적 UI(XAML)와 비즈니스 로직(C#), 컨트롤의 모양(템플릿)과 동작, 데이터와 화면(바인딩)을 철저히 분리하는 현대적 Windows GUI 프레임워크입니다.
- **DirectX 기반 벡터 렌더링** 덕분에 GPU 가속을 활용하며, 물리적 픽셀이 아닌 **DIP(1/96인치)** 단위를 사용해 고해상도(High-DPI) 모니터에서도 선명하게 출력됩니다.
- WPF는 최상위 `Window`에만 OS 창 핸들(`HWND`)을 할당하므로 투명도, 중첩 배치, 벡터 변환이 자유롭지만, Win32/WinForms 컨트롤과 혼용할 때는 에어스페이스 제약에 주의해야 합니다.
- **논리적 트리(Logical Tree)**는 XAML에 작성된 의미론적 구조(리소스·`DataContext` 상속에 사용)이며, **시각적 트리(Visual Tree)**는 컨트롤 템플릿까지 전개된 실제 렌더링 구조(레이아웃·히트 테스트·라우티드 이벤트에 사용)입니다.
- .NET 8/9 환경에서 WPF는 여전히 가장 성숙한 Windows 데스크톱 생태계를 갖추고 있으며, WPF에서 익힌 XAML과 MVVM 역량은 Avalonia, WinUI 3, MAUI로 자연스럽게 확장됩니다.

---

## 연습문제

1. **개념 비교**: WinForms가 사용하는 GDI+ 렌더링 방식과 WPF가 사용하는 DirectX 벡터 렌더링 방식의 차이를 **하드웨어 가속**, **고해상도(High-DPI) 대응**, **HWND 구조**의 세 가지 관점에서 비교해 설명해 보세요.

2. **DIP 계산**: DPI 설정이 100%(96 DPI), 125%(120 DPI), 150%(144 DPI), 200%(192 DPI)인 네 개의 모니터가 있습니다. XAML에서 너비가 `Width="240"`, 높이가 `Height="60"`인 버튼은 각 모니터에서 물리적으로 몇 픽셀로 렌더링됩니까?

3. **트리 분석**: 다음 XAML의 **논리적 트리**를 들여쓰기 형태로 그려 보고, `CheckBox`가 시각적 트리로 펼쳐질 때 추가로 나타날 만한 내부 요소들(예: 체크박스 사각형, 콘텐츠 표시 영역, 텍스트)을 추측해 보세요.
   ```xml
   <Window Title="설정">
       <Border Padding="16">
           <StackPanel>
               <TextBlock Text="알림 설정" />
               <CheckBox Content="소리 알림 사용" />
           </StackPanel>
       </Border>
   </Window>
   ```

4. **에어스페이스 이해**: WPF 창 안에 레거시 WinForms `PictureBox`를 배치한 뒤, 그 위에 반투명한 WPF 알림 배너를 겹쳐 띄우려 할 때 어떤 문제가 발생하며 그 근본 원인은 무엇인지 설명해 보세요.

5. **기술 선정**: 여러분이 아래 세 가지 프로젝트를 새로 시작한다고 가정할 때, 각각 WPF, WinUI 3, Avalonia, WinForms 중 어떤 프레임워크를 선택할지 이유와 함께 제시해 보세요.
   - (a) 제조 공장 Windows 터치 패널에서 24시간 가동되는 실시간 설비 모니터링 HMI
   - (b) Windows와 macOS 디자이너가 함께 사용하는 로컬 이미지 변환 유틸리티
   - (c) Windows 11 최신 UI 가이드라인을 최우선으로 따르는 개인용 메모 앱

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
