# 1장. WinForms란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Windows Forms(이하 WinForms)는 2002년 .NET Framework 1.0과 함께 등장한 Windows 데스크톱 GUI 프레임워크입니다. 20년이 훌쩍 지난 지금도 사내 업무 시스템, 산업용 장비 제어 프로그램, 데이터 관리 유틸리티, 레거시 마이그레이션 등 수많은 현장에서 활발하게 사용되고 있습니다.

이 장에서는 WinForms가 어떤 배경에서 태어나 .NET 8/9 시대에 어떻게 현대화되었는지 살펴보고, WPF·WinUI 3·Avalonia 같은 다른 UI 프레임워크와 비교하여 언제 WinForms를 선택하는 것이 가장 합리적인지 정리합니다.

## 1.1 WinForms의 탄생과 진화

WinForms의 역사를 알면 현재의 설계 철학과 장단점을 자연스럽게 이해할 수 있습니다. 2000년대 초반 Microsoft는 Visual Basic 6의 뛰어난 화면 개발 생산성과 C++ Win32 API의 강력한 성능을 하나의 관리되는 환경(Managed Code)으로 통합하고자 했습니다. 그 결과물이 바로 `System.Windows.Forms`입니다.

WinForms의 주요 이정표를 정리하면 다음과 같습니다.

| 시기 / 버전 | 주요 변화 |
|---|---|
| 2002 (.NET Framework 1.0) | WinForms 최초 출시. Win32 컨트롤 래핑 및 Visual Studio 폼 디자이너 제공 |
| 2005 (.NET Framework 2.0) | `DataGridView`, `TableLayoutPanel`, `FlowLayoutPanel`, `MenuStrip`, `ToolStrip`, `BackgroundWorker` 등 핵심 컨트롤 대거 추가 |
| 2019 (.NET Core 3.0) | WinForms 오픈소스화(GitHub `dotnet/winforms`), 크로스 플랫폼이 아닌 Windows 전용 데스크톱 워크로드로 편입 |
| 2021 (.NET 6 LTS) | `ApplicationConfiguration.Initialize()` 도입, C# 10 전역 `using` 및 Nullable 참조 형식 템플릿 기본화 |
| 2023 (.NET 8 LTS) | 고해상도(High DPI) 스케일링 개선, 접근성(UI Automation) 강화, 데이터 바인딩 API(`Command` 속성 등) 확장 |
| 2024 (.NET 9) | 실험적 다크 모드 지원(`Application.SetColorMode`), `FolderBrowserDialog` 등 최신 Windows 스타일 개선, GDI+·성능 최적화 |

> **참고**: .NET 8은 장기 지원(LTS, Long-Term Support) 버전이며, .NET 9은 표준 지원(STS) 버전입니다. 신규 사내 프로젝트나 유지보수 기간이 긴 앱은 .NET 8을 기본으로 삼고, 다크 모드 같은 최신 UI 실험 기능이 필요하다면 .NET 9을 함께 검토할 수 있습니다. 이 책의 모든 예제는 특별한 표기가 없는 한 .NET 8과 .NET 9 양쪽에서 그대로 동작합니다.

## 1.2 WinForms가 여전히 강력한 이유

새로운 UI 기술이 계속 등장함에도 많은 개발자와 기업이 WinForms를 선택하는 이유는 명확합니다.

1. **압도적인 화면 개발 속도**
   Visual Studio의 드래그 앤 드롭 디자이너에서 버튼, 입력창, 그리드를 배치하고 더블 클릭 한 번으로 이벤트 핸들러를 연결할 수 있습니다. 복잡한 XAML 마크업이나 바인딩 문법 없이도 몇 분 만에 동작하는 업무 화면을 만들 수 있습니다.
2. **낮은 학습 곡선**
   C#의 기본 문법(클래스, 프로퍼티, 이벤트, 델리게이트)만 알면 바로 화면을 제어할 수 있습니다. 웹 프론트엔드나 MVVM 패턴을 따로 익히지 않아도 직관적으로 코드를 읽고 수정할 수 있습니다.
3. **성숙하고 풍부한 생태계**
   `DataGridView`, `ListView`, `TreeView` 같은 기본 컨트롤이 이미 탄탄하며, DevExpress, Telerik, Syncfusion, Infragistics 같은 상용 UI 라이브러리와 수많은 오픈소스 패키지가 오랜 기간 검증되어 있습니다.
4. **예측 가능한 성능과 가벼운 실행**
   하드웨어 가속 렌더링 파이프라인을 거치는 프레임워크와 달리 OS의 네이티브 컨트롤을 직접 사용하므로, 일반적인 입력 폼과 테이블 중심 앱에서는 실행 속도가 빠르고 메모리 점유율이 낮습니다.
5. **방대한 레거시 자산과의 호환성**
   수많은 기업이 .NET Framework 4.x 기반의 WinForms 앱을 보유하고 있습니다. .NET 8/9으로 마이그레이션할 때 화면 구조를 완전히 갈아엎을 필요 없이 기존 WinForms 노하우와 코드를 상당 부분 유지할 수 있습니다.

## 1.3 WinForms의 내부 구조 한눈에 보기

WinForms는 완전히 새로 그려내는(Owner-drawn) UI 프레임워크가 아니라, **Windows 운영체제의 네이티브 Win32 API 위에 세워진 얇은 .NET 래퍼(Wrapper)**입니다.

```text
+-------------------------------------------------------+
|             작성한 C# WinForms 애플리케이션             |
|        (MainForm, Button, TextBox, DataGridView)      |
+-------------------------------------------------------+
|         System.Windows.Forms (.NET 8/9 관리 코드)      |
|    (Control, Form, Application, EventHandler, 바인딩)  |
+-------------------------------------------------------+
|        System.Drawing (GDI+ 그래픽·폰트·색상 처리)      |
+-------------------------------------------------------+
|   Windows OS 네이티브 계층 (User32, GDI32, ComCtl32)   |
+-------------------------------------------------------+
```

이 구조 덕분에 몇 가지 중요한 특징이 나타납니다.

- **윈도우 핸들(`HWND`) 기반 동작**: `Form`, `Button`, `TextBox` 같은 모든 컨트롤은 운영체제가 부여한 고유 정수 식별자인 윈도우 핸들(`Handle` 프로퍼티, `IntPtr`/`nint`)을 가집니다.
- **네이티브 외형과 호환성**: 버튼이나 스크롤바, 파일 대화상자가 Windows OS의 기본 모양과 동작을 그대로 따릅니다.
- **Windows 전용**: 내부적으로 `User32.dll`, `GDI32.dll` 등 Windows API를 직접 호출하므로 Linux나 macOS에서는 공식적으로 실행되지 않습니다.

실제로 폼이 실행될 때 OS가 할당한 윈도우 핸들(`Handle`)과 기본 클래스 정보를 코드로 확인해 볼 수 있습니다. 다음은 간단한 확인 예제입니다.

```csharp
using System;
using System.Windows.Forms;

namespace HandleInspector;

public sealed class MainForm : Form
{
    private readonly Label _infoLabel;

    public MainForm()
    {
        Text = "WinForms 내부 핸들 확인";
        Width = 420;
        Height = 200;
        StartPosition = FormStartPosition.CenterScreen;

        _infoLabel = new Label
        {
            Dock = DockStyle.Fill,
            TextAlign = ContentAlignment.MiddleCenter,
            Font = new Font("Segoe UI", 10f)
        };

        Controls.Add(_infoLabel);

        Load += OnFormLoad;
    }

    private void OnFormLoad(object? sender, EventArgs e)
    {
        // Load 시점에는 폼과 자식 컨트롤의 Win32 핸들(HWND)이 생성되어 있습니다.
        _infoLabel.Text =
            $"Form Handle (HWND): 0x{Handle:X}\n" +
            $"Label Handle (HWND): 0x{_infoLabel.Handle:X}\n" +
            $".NET 런타임 버전: {Environment.Version}";
    }
}
```

이 코드를 실행하면 운영체제가 `MainForm`과 `Label`에 각각 서로 다른 16진수 핸들 값을 할당한 것을 확인할 수 있습니다. WinForms의 모든 이벤트(마우스 클릭, 키보드 입력, 화면 다시 그리기)는 결국 이 핸들로 전달되는 Win32 메시지를 .NET 이벤트로 변환한 것입니다. 이 메커니즘은 3장에서 자세히 다룹니다.

위 폼을 실제로 실행하는 최소 `Program.cs` 진입점은 다음과 같습니다.

```csharp
using System;
using System.Windows.Forms;

namespace HandleInspector;

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new MainForm());
    }
}
```

> **참고**: `Form`의 생성자 내부에서 곧바로 `Handle` 프로퍼티에 접근하면 핸들이 의도보다 일찍 강제 생성될 수 있습니다. 핸들이 필요한 작업은 `Load` 이벤트나 `OnHandleCreated` 메서드를 재정의해 처리하는 것이 안전합니다.

### WinForms에서 핸들(`HWND`)이 중요한 이유

웹 개발이나 순수 콘솔 프로그램과 달리 WinForms에서는 OS 핸들을 이해해야 다음과 같은 실무 문제를 쉽게 해결할 수 있습니다.

- **리소스 누수 방지**: Windows는 프로세스당 사용할 수 있는 User/GDI 핸들 수에 기본 상한(보통 10,000개)이 있습니다. 사용하지 않는 폼, `Bitmap`, `Pen`, `Brush`를 `Dispose()`하지 않으면 앱이 갑자기 멈추거나 렌더링이 깨질 수 있습니다.
- **크로스 스레드 제약**: 각 `HWND`는 자신을 생성한 UI 스레드에 묶여 있습니다. 백그라운드 스레드에서 컨트롤 속성을 직접 수정하면 예외가 발생합니다(13장에서 해결).
- **외부 창 제어 및 P/Invoke**: 핸들 값만 있으면 `user32.dll` 함수를 호출해 창 투명도 조절, 전역 단축키 등록, 화면 캡처 같은 고급 Windows 기능을 손쉽게 추가할 수 있습니다.

## 1.4 .NET 8/9 환경에서의 WinForms 변화

기존 .NET Framework(4.7.2, 4.8) 기반 WinForms를 써본 경험이 있다면, .NET 8/9 환경에서 달라진 핵심 사항을 먼저 짚고 넘어가는 것이 좋습니다.

| 항목 | .NET Framework 4.8 | .NET 8 / .NET 9 |
|---|---|---|
| 프로젝트 파일(`.csproj`) | 장황한 구형 XML 형식 | 간결한 SDK 스타일 (`Microsoft.NET.Sdk`) |
| 타깃 프레임워크 | `<TargetFrameworkVersion>v4.8</TargetFrameworkVersion>` | `<TargetFramework>net8.0-windows</TargetFramework>` 또는 `net9.0-windows` |
| 런타임 배포 | OS에 설치된 .NET Framework 의존 | 프레임워크 종속 또는 자체 포함(Self-contained), 단일 파일 게시 가능 |
| 기본 폰트 | `Microsoft Sans Serif 8.25pt` | `Segoe UI 9pt` (가독성과 다국어 표현 개선) |
| High DPI 기본값 | 별도 `app.manifest` 설정 필요 | `ApplicationConfiguration.Initialize()`로 `SystemAware` 기본 적용(쉽게 `PerMonitorV2` 전환 가능) |
| 다크 모드 지원 | 공식 API 없음 | .NET 9에서 실험적 `Application.SetColorMode(SystemColorMode.Dark)` 제공 |
| C# 버전 | 공식적으로 C# 7.3 제한 | C# 12(.NET 8) / C# 13(.NET 9) 최신 문법 전면 사용 |
| 오픈소스 여부 | 비공개 소스 | MIT 라이선스 오픈소스(`github.com/dotnet/winforms`) |

### .NET 9의 실험적 다크 모드 미리 보기

.NET 9에서는 오랜 숙원이었던 다크 모드가 실험적(Experimental) 기능으로 추가되었습니다. `Program.cs`에서 다음과 같이 호출하면 Windows 시스템 테마 또는 강제 다크 모드를 적용할 수 있습니다.

```csharp
// .NET 9 이상에서만 사용 가능 (실험적 API이므로 경고 WFO5001 억제 필요)
#pragma warning disable WFO5001
Application.SetColorMode(SystemColorMode.Dark);
#pragma warning restore WFO5001
```

아직 실험적 단계이므로 일부 서드파티 컨트롤이나 커스텀 드로잉 영역에서는 색상을 직접 맞춰 주어야 하지만, Microsoft가 WinForms를 레거시로 방치하지 않고 꾸준히 현대화하고 있음을 보여주는 좋은 사례입니다.

### 레거시 API 제거 사항 주의

.NET Framework에서 .NET 8/9으로 넘어오면서 일부 오래된 API가 제거되거나 대체되었습니다. 대표적으로 다음과 같은 항목을 알아두면 이후 검색이나 마이그레이션 시 혼란을 줄일 수 있습니다.

- `Menu`, `MainMenu`, `ContextMenu` → `MenuStrip`, `ContextMenuStrip`으로 대체
- `StatusBar` → `StatusStrip`으로 대체
- `ToolBar` → `ToolStrip`으로 대체
- `DataGrid` → `DataGridView`로 대체
- `BinaryFormatter` → 보안 취약점으로 제거됨. `System.Text.Json` 사용 권장

이 책에서는 처음부터 .NET 8/9의 표준 컨트롤과 현대적인 C# 문법(Nullable 참조 형식, 패턴 매칭, `async`/`await`, `System.Text.Json`)만 사용합니다.

## 1.5 다른 .NET 데스크톱 UI 프레임워크와의 비교

오늘날 C#으로 데스크톱 앱을 만들 때 선택할 수 있는 대표적인 프레임워크는 WinForms 외에도 WPF, WinUI 3, Avalonia, .NET MAUI가 있습니다. 각 기술의 핵심 차이를 표로 비교해 보겠습니다.

| 기준 | WinForms | WPF | WinUI 3 | Avalonia | .NET MAUI |
|---|---|---|---|---|---|
| 출시/성숙도 | 매우 높음 (2002~) | 매우 높음 (2006~) | 보통~높음 (2021~) | 높음 (2013~) | 보통 (2022~) |
| 지원 플랫폼 | Windows 전용 | Windows 전용 | Windows 전용 | Windows, macOS, Linux 등 | Windows, macOS, iOS, Android |
| UI 정의 방식 | 코드 / 시각적 디자이너 | XAML / 코드 | XAML / 코드 | AXAML(XAML 계열) | XAML / C# |
| 렌더링 엔진 | Win32 / GDI+ | DirectX (벡터 기반) | DirectX / Composition | Skia (크로스 플랫폼) | 각 OS 네이티브 컨트롤 |
| 시각적 디자이너 | 매우 강력함 (VS 내장) | 우수함 | 제한적 | 프리뷰어 제공 | 제한적 (Hot Reload 중심) |
| 디자인·애니메이션 | 단순·기본적 | 매우 강력함 | 매우 강력함 (Fluent) | 매우 강력함 | 플랫폼 표준 |
| MVVM 적합성 | 수동 구현 (MVP 더 적합) | 매우 높음 | 높음 | 매우 높음 | 매우 높음 |
| 학습 곡선 | 가장 낮음 | 중간~높음 | 중간~높음 | 중간~높음 | 높음 |

### 프레임워크별 선택 가이드

각 프레임워크는 경쟁자라기보다 목적에 맞는 도구에 가깝습니다.

- **WinForms**: Windows 전용이며 데이터 입력, 조회, 파일 처리, 장비 제어 같은 **실용적인 업무 앱**을 가장 짧은 시간에 만들어야 할 때 최적입니다.
- **WPF**: Windows 전용이면서 세밀한 스타일링, 벡터 그래픽, 템플릿 커스터마이징, 강력한 데이터 바인딩(MVVM)이 필요할 때 유리합니다.
- **WinUI 3**: 최신 Windows 11 디자인 언어(Fluent Design)를 충실히 따르는 현대적인 소비자용 Windows 앱을 목표로 할 때 적합합니다.
- **Avalonia**: macOS나 Linux에서도 동일한 데스크톱 UI를 실행해야 하는 크로스 플랫폼 앱을 만들 때 강력한 선택지입니다.
- **.NET MAUI**: 데스크톱뿐만 아니라 iOS·Android 모바일 앱까지 하나의 코드베이스로 공유해야 할 때 고려합니다.

## 1.6 WinForms를 선택할 때와 피할 때

기술을 올바르게 사용하려면 장점을 극대화할 수 있는 영역과 한계가 뚜렷한 영역을 구분해야 합니다.

### WinForms가 빛나는 시나리오

- **사내 관리 도구**: 인사·재고·고객 관리, 보고서 생성, DB 조회/수정 도구
- **장비 제어 및 계측 유틸리티**: 시리얼 포트(`SerialPort`), Modbus, TCP/IP로 하드웨어와 통신하고 로그를 실시간으로 표시하는 앱
- **단순 유틸리티**: 파일 일괄 변환기, 이미지 리사이저, 로그 분석기, 트레이 상주 프로그램
- **빠른 프로토타입**: 아이디어를 하루 만에 눈으로 보이는 실행 파일로 검증해야 할 때

### WinForms가 부적합한 시나리오

- **크로스 플랫폼 필수**: macOS나 Linux에서 네이티브로 실행되어야 하는 경우(Avalonia 또는 웹 기반 기술 권장)
- **화려한 애니메이션·미디어 앱**: 부드러운 화면 전환, 투명 유리 효과, 복잡한 터치 제스처가 핵심인 앱(WPF/WinUI 3 권장)
- **극단적인 대규모 컨트롤 화면**: 한 화면에 수백~수천 개의 컨트롤을 동시에 배치하면 Win32 핸들(HWND) 생성 비용과 리소스 한계(프로세스당 기본 10,000개) 때문에 성능이 급격히 저하될 수 있습니다.

> **팁**: WinForms 앱에서도 `WebView2` 컨트롤을 내장해 일부 복잡한 대시보드나 차트 화면만 HTML/JavaScript로 구현하는 **하이브리드 방식**이 실무에서 매우 자주 활용됩니다. 반대로 일반 폼과 테이블, 로컬 파일 연동은 WinForms로 빠르게 처리할 수 있습니다.

## 1.7 WinForms에 대한 흔한 오해와 진실

WinForms를 처음 검토하는 팀이나 개발자들이 자주 가지는 오해들을 간단히 정리해 보겠습니다.

1. **"WinForms는 이제 지원이 중단된 구형 기술인가요?"**
   아닙니다. 구형 .NET Framework 4.x의 WinForms는 유지보수 모드이지만, **.NET 8/9의 WinForms는 GitHub(`dotnet/winforms`)에서 활발히 개발·개선 중인 현역 공식 프레임워크**입니다.
2. **"WinForms 앱은 항상 촌스럽고 흐릿하게 보이나요?"**
   초기 기본 설정이나 DPI 미대응 레거시 앱 때문에 생긴 인상입니다. `.NET 8/9`에서 `Segoe UI` 폰트, `PerMonitorV2` High DPI 모드, 적절한 여백과 레이아웃 컨테이너를 적용하면 충분히 깔끔하고 선명한 업무 UI를 만들 수 있습니다.
3. **"WinForms에서는 테스트 가능한 아키텍처를 쓸 수 없나요?"**
   모든 로직을 버튼 클릭 핸들러 안에 몰아넣으면 테스트가 어렵지만, **MVP(Model-View-Presenter)** 패턴으로 화면 인터페이스와 비즈니스 로직을 분리하면 xUnit 등으로 핵심 로직을 완벽하게 단위 테스트할 수 있습니다(16장 참조).
4. **"WinForms는 무조건 .NET Framework 4.8로 만들어야 하나요?"**
   전혀 그렇지 않습니다. 신규 프로젝트는 반드시 **`.NET 8`(LTS)** 또는 **`.NET 9`**으로 시작하세요. 최신 C# 문법, 향상된 성능, 단일 파일 배포, 보안 업데이트 혜택을 모두 누릴 수 있습니다.

## 1.8 이 책의 학습 로드맵

이 책은 처음부터 끝까지 따라 읽으면 하나의 완성된 실전 업무 앱을 직접 설계하고 배포할 수 있도록 5부로 구성되어 있습니다.

| 부 | 장 범위 | 핵심 주제 |
|---|---|---|
| 1부 | 1~4장 | 개발 환경 설정, WinForms 실행 구조(메시지 루프·생명주기), 기본 컨트롤과 이벤트 처리 |
| 2부 | 5~8장 | `Anchor`/`Dock`과 레이아웃 컨테이너, High DPI 대응, 메뉴·툴바·상태 표시줄, 표준 대화상자와 유효성 검사 |
| 3부 | 9~12장 | `DataGridView`와 데이터 바인딩, `ListView`/`TreeView`, 재사용 가능한 `UserControl`, GDI+ 커스텀 드로잉 |
| 4부 | 13~16장 | `async`/`await`와 UI 스레드 안전성, JSON·CSV·SQLite 저장, 타이머·트레이 아이콘, 테스트 가능한 MVP 아키텍처 |
| 5부 | 17~18장 | 전역 예외 처리, 단일 파일 배포, 고객·메모 관리 통합 실전 프로젝트 |

### 실습을 시작하기 전에

이제 막 WinForms를 배우기 시작했다면 각 장의 코드 예제를 단순히 눈으로 읽지 말고 직접 타이핑해 실행해 보시길 권합니다. 특히 3장의 메시지 루프와 4장의 이벤트 모델은 이후 모든 장에서 반복해서 쓰이는 핵심 토대입니다.

다음 장에서는 실제로 .NET 8/9 개발 환경을 구성하고, 프로젝트 구조와 `Program.cs`의 동작 원리를 하나씩 해부하면서 첫 번째 WinForms 앱을 실행해 보겠습니다.

---

## 요약

- WinForms는 Win32 API(`User32`, `GDI32`, `ComCtl32`) 위에 구축된 .NET 관리 코드 래퍼이며, 모든 컨트롤은 고유한 윈도우 핸들(`HWND`)을 가집니다.
- .NET 8/9 시대의 WinForms는 오픈소스로 활발히 개선되고 있으며, SDK 스타일 `.csproj`, `Segoe UI 9pt` 기본 폰트, High DPI 개선, 단일 파일 배포, .NET 9 실험적 다크 모드 등 현대적인 기능을 제공합니다.
- Windows 전용의 사내 업무 도구, 장비 제어 유틸리티, 데이터 입력/관리 앱에서는 여전히 가장 높은 개발 생산성을 보여줍니다.
- 크로스 플랫폼 지원이 필요하면 Avalonia나 .NET MAUI를, 화려한 벡터 UI와 MVVM 아키텍처가 핵심이라면 WPF나 WinUI 3을 선택하는 것이 합리적입니다.
- 레거시 컨트롤(`MainMenu`, `StatusBar`, `ToolBar`, `DataGrid`)과 `BinaryFormatter`는 .NET 8/9에서 제거되었으므로 최신 표준 API를 사용해야 합니다.

## 연습문제

1. WinForms가 macOS나 Linux에서 공식적으로 실행되지 않는 이유를 내부 아키텍처(Win32 API, `HWND`) 관점에서 설명해 보세요.
2. .NET Framework 4.8 기반 WinForms와 .NET 8/9 기반 WinForms의 차이점 중 배포 방식, 기본 폰트, 프로젝트 파일 형식 세 가지를 비교하여 정리해 보세요.
3. 다음 각 상황에 가장 적합한 .NET 데스크톱 UI 프레임워크를 고르고 이유를 적어 보세요.
   - (a) 공장의 시리얼 통신 장비를 점검하는 Windows 전용 유틸리티를 3일 안에 만들어야 한다.
   - (b) Windows, macOS, Linux에서 동일한 UI로 동작하는 음악 플레이어를 개발해야 한다.
   - (c) Windows 11의 Fluent Design을 적용한 최신 소비자용 캘린더 앱을 만들고 싶다.
4. `Form`의 생성자가 아닌 `Load` 이벤트나 `OnHandleCreated`에서 `Handle` 프로퍼티를 참조하는 것이 안전한 이유를 조사하거나 추론해 보세요.
5. 기존 .NET Framework 코드에서 `MainMenu`, `StatusBar`, `DataGrid`, `BinaryFormatter`를 발견했을 때 .NET 8/9에서 각각 어떤 최신 컨트롤/API로 대체해야 하는지 적어 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
