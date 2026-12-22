# 6장. High DPI와 반응형 창 설계

📖 [◀ 이전: 5장. 레이아웃 컨테이너와 Anchor·Dock](ch05-레이아웃컨테이너와AnchorDock.md) | [목차](00-목차.md) | [다음: 7장. 메뉴, 툴바, 상태 표시줄 ▶](ch07-메뉴툴바상태표시줄.md)

---

5장에서 `Anchor`, `Dock`, `TableLayoutPanel` 같은 컨테이너로 창 크기 변화에 대응하는 법을 배웠습니다. 하지만 현대 Windows 환경에는 창 크기 변화 말고도 또 하나의 큰 변수가 있습니다. 바로 **DPI(Dots Per Inch) 배율**입니다.

개발자의 데스크톱 모니터는 100%(96 DPI)인데, 사용자의 노트북은 150%(144 DPI)이고 외부 4K 모니터는 200%(192 DPI)인 경우가 흔합니다. 사용자가 150% 화면에서 100% 모니터로 창을 드래그해 옮기는 일도 매일 일어납니다. 이번 장에서는 .NET 8/9 WinForms에서 흐릿한 글씨, 잘린 라벨, 너무 작은 아이콘 문제를 근본적으로 해결하는 High DPI 설정과 반응형 창 설계 원칙을 다룹니다.

---

## 6.1 DPI와 배율(Scaling)이 무엇인가

Windows의 전통적인 논리 기준 해상도는 **96 DPI(배율 100%)**입니다. 고해상도 모니터에서 픽셀이 작아지면 글씨가 지나치게 작게 보이기 때문에, Windows는 사용자가 선택한 배율에 따라 논리 좌표를 물리 픽셀로 확대합니다.

| Windows 배율 설정 | 실제 DPI 값 | 기준 대비 배율 | 100px 컨트롤의 실제 픽셀 |
| --- | --- | --- | --- |
| 100% | 96 DPI | 1.0x | 100 px |
| 125% | 120 DPI | 1.25x | 125 px |
| 150% | 144 DPI | 1.5x | 150 px |
| 175% | 168 DPI | 1.75x | 175 px |
| 200% | 192 DPI | 2.0x | 200 px |

애플리케이션이 DPI를 제대로 인식하지 못하면(DPI Unaware), Windows가 앱을 96 DPI로 그린 뒤 비트맵으로 강제 확대합니다. 결과적으로 **글씨와 테두리가 뿌옇게 번져 보입니다**. 반대로 최신 `PerMonitorV2` 모드를 활성화하면 앱이 각 모니터의 실제 DPI에 맞춰 벡터 글꼴과 레이아웃을 선명하게 다시 그립니다.

---

## 6.2 .NET 8/9의 High DPI 모드 설정

.NET 8/9 WinForms 프로젝트 템플릿의 `Program.cs`에는 기본적으로 다음 한 줄이 들어 있습니다.

```csharp
internal static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new MainForm());
    }
}
```

`ApplicationConfiguration.Initialize()`는 컴파일 시 소스 생성기가 만들어 주는 메서드로, 내부에서 다음 세 가지 핵심 설정을 수행합니다.

1. `Application.EnableVisualStyles();`
2. `Application.SetCompatibleTextRenderingDefault(false);`
3. `Application.SetHighDpiMode(HighDpiMode.SystemAware);` (기본값)

실무에서 멀티 모니터와 배율 변경까지 깔끔하게 지원하려면 `.csproj` 파일에서 **`PerMonitorV2`**를 지정하는 것이 권장됩니다.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net9.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode>
    <ApplicationDefaultFont>Malgun Gothic, 9.5pt</ApplicationDefaultFont>
  </PropertyGroup>
</Project>
```

> **참고**: `.csproj`에 `<ApplicationHighDpiMode>`와 `<ApplicationDefaultFont>`를 지정하면 `ApplicationConfiguration.Initialize()` 호출 코드가 자동으로 그 설정을 반영합니다. 별도로 `Application.SetHighDpiMode(...)`를 코드로 호출할 필요가 없으며, `Program.cs`에서 호출한다면 반드시 어떤 `Form`이나 `Control`이 생성되기 **전**이어야 합니다.

### HighDpiMode 주요 옵션 비교

| `HighDpiMode` 값 | 동작 방식 | 권장 여부 |
| --- | --- | --- |
| `DpiUnaware` | 96 DPI 고정, OS가 비트맵 확대(흐릿함) | 비권장 |
| `SystemAware` | 앱 시작 시 주 모니터 DPI 기준으로 고정 | 단일 모니터 환경 |
| `PerMonitor` | 모니터 이동 시 DPI 알림 수신(비클라이언트 영역 제한) | 레거시 호환 |
| `PerMonitorV2` | 모니터별 DPI 동적 스케일링, 제목 표시줄·메뉴·대화상자 모두 선명 | **.NET 8/9 권장** |

---

## 6.3 AutoScaleMode: Font vs Dpi

폼과 `UserControl`은 `AutoScaleMode` 속성을 통해 내부 컨트롤들의 크기와 위치를 어떻게 비례 확대·축소할지 결정합니다.

| `AutoScaleMode` 값 | 스케일링 기준 | 특징 및 주의사항 |
| --- | --- | --- |
| `Font` (디자이너 기본) | 기본 글꼴의 문자 크기(`AutoScaleDimensions`) | 글꼴 변경·시스템 DPI 모두 반응. 단, 디자인 시점과 실행 시점의 폰트가 다르면 오차 발생 가능 |
| `Dpi` | 모니터 DPI(`96F, 96F` 등) | **PerMonitorV2 환경에서 예측 가능성이 높음**. 픽셀 기준 배율 적용 |
| `Inherit` | 부모 컨테이너의 설정을 따름 | `UserControl`에서 유용 |
| `None` | 자동 스케일링 끔 | 직접 수동 계산할 때만 사용 |

### 어떤 모드를 선택해야 할까?

Visual Studio 디자이너로 폼을 만들고 기본 글꼴(`Segoe UI` 또는 `Malgun Gothic`)을 일관되게 유지한다면 `AutoScaleMode.Font`도 잘 동작합니다. 그러나 **개발 PC와 사용자 PC의 Windows 기본 폰트가 다르거나**, `PerMonitorV2`로 100%~200% 모니터를 오가는 앱이라면 `AutoScaleMode.Dpi`가 오차가 적고 안정적입니다.

코드로 폼을 작성할 때는 다음처럼 `AutoScaleDimensions`와 `AutoScaleMode`를 함께 지정합니다.

```csharp
public sealed class DpiAwareForm : Form
{
    public DpiAwareForm()
    {
        AutoScaleDimensions = new SizeF(96F, 96F);
        AutoScaleMode = AutoScaleMode.Dpi;

        Text = "High DPI 대응 폼";
        ClientSize = new Size(640, 420);
        MinimumSize = new Size(420, 300);
    }
}
```

> **주의**: `AutoScaleMode.Dpi`를 사용할 때 `ClientSize`는 96 DPI 기준 값으로 생각하고 작성하면 됩니다. 150% 모니터에서 실행될 때 WinForms가 `AutoScaleDimensions`(96 DPI)와 현재 `DeviceDpi`(144 DPI)의 비율(1.5배)만큼 자동으로 확대합니다.

### 코드로 작성한 픽셀 값 보정하기: `LogicalToDeviceUnits`

`TableLayoutPanel`의 `Padding`, `Margin`, 커스텀 `Width`/`Height` 등 코드에서 직접 지정한 숫자들은 `Form` 생성자에서 초기화할 때와, 실행 도중 DPI가 바뀐 뒤 동적으로 컨트롤을 추가할 때 동작이 달라집니다.

런타임에 동적으로 컨트롤이나 여백을 생성할 때는 `Control.LogicalToDeviceUnits(int)` 메서드를 사용해 96 DPI 기준 논리 픽셀을 현재 모니터의 물리 픽셀로 변환하세요.

```csharp
private Button CreateDynamicButton(string text)
{
    return new Button
    {
        Text = text,
        Width = LogicalToDeviceUnits(110),
        Height = LogicalToDeviceUnits(32),
        Margin = new Padding(LogicalToDeviceUnits(6))
    };
}
```

`LogicalToDeviceUnits`는 `Size`나 `Padding` 오버로드도 제공하므로, 예를 들어 `LogicalToDeviceUnits(new Size(24, 24))`처럼 아이콘 크기를 현재 DPI에 맞게 계산할 때 매우 편리합니다.

---

## 6.4 폰트 스케일링과 기본 폰트 전략

WinForms에서 `Font` 크기는 **포인트(pt)** 단위로 정의됩니다. 1포인트는 1/72인치로 물리적 크기 단위이므로 DPI가 높아지면 WinForms가 자동으로 픽셀 크기를 키웁니다.

### 폰트 설정 시 흔한 실수

1. **모든 컨트롤에 개별 폰트를 하드코딩하는 실수**
   부모 `Form.Font`를 지정하면 자식 컨트롤은 `Ambient` 속성으로 폰트를 상속받습니다. 개별 컨트롤에 굳이 `new Font("맑은 고딕", 9f)`를 반복해 두면, 나중에 전체 글꼴을 키우거나 접근성 설정을 반영할 때 일괄 적용되지 않습니다.

2. **픽셀 단위(`GraphicsUnit.Pixel`)로 폰트를 생성하는 실수**
   `new Font("Malgun Gothic", 12, GraphicsUnit.Pixel)`처럼 픽셀 단위를 쓰면 200% 모니터에서 글씨가 절반 크기로 보입니다. 반드시 기본값인 `GraphicsUnit.Point`를 사용하세요.

3. **굵은 제목 폰트만 바꿀 때 기존 폰트 상속 활용**
   제목 `Label`처럼 크기나 굵기만 다르게 주고 싶다면 현재 폼의 폰트를 기반으로 파생합니다.

```csharp
var titleLabel = new Label
{
    Text = "월간 판매 리포트",
    AutoSize = true,
    Font = new Font(Font.FontFamily, Font.Size + 4f, FontStyle.Bold)
};
```

> **참고**: `Font`는 비관리 리소스를 감싸는 `IDisposable` 객체입니다. 폼의 `Controls`를 동적으로 자주 교체하거나 `OnPaint`에서 폰트를 생성할 때는 반드시 `using` 또는 `Dispose()`로 해제해야 합니다.

### DPI 변경(`DpiChanged`) 이벤트 활용

`PerMonitorV2` 모드에서는 사용자가 창을 배율이 다른 모니터로 옮기면 `Form.DpiChanged` 이벤트가 발생합니다. `TableLayoutPanel`이나 `Dock`/`Anchor` 기반의 일반 컨트롤은 자동으로 스케일링되지만, `ImageList` 아이콘 크기, `DataGridView`의 고정 행 높이, 직접 생성한 `Font` 등 일부 요소는 직접 갱신해 주면 훨씬 완성도가 높아집니다.

```csharp
using System.Windows.Forms;

public sealed class DpiMonitorForm : Form
{
    private readonly Label _dpiInfoLabel = new()
    {
        AutoSize = true,
        Dock = DockStyle.Top,
        Padding = new Padding(12)
    };

    private readonly Button _actionButton = new()
    {
        Text = "작업 실행",
        AutoSize = true,
        Margin = new Padding(12)
    };

    public DpiMonitorForm()
    {
        AutoScaleDimensions = new SizeF(96F, 96F);
        AutoScaleMode = AutoScaleMode.Dpi;

        Text = "DPI 변경 감지 예제";
        ClientSize = new Size(460, 220);

        Controls.Add(_actionButton);
        Controls.Add(_dpiInfoLabel);

        Load += (_, _) => UpdateDpiInfo();
        DpiChanged += OnFormDpiChanged;
    }

    private void OnFormDpiChanged(object? sender, DpiChangedEventArgs e)
    {
        UpdateDpiInfo(e.DeviceDpiOld, e.DeviceDpiNew);
        // 동적 고정 크기 요소가 있다면 여기서 새 DPI 기준으로 재계산합니다.
        _actionButton.MinimumSize = LogicalToDeviceUnits(new Size(120, 36));
    }

    private void UpdateDpiInfo(int? oldDpi = null, int? newDpi = null)
    {
        int current = newDpi ?? DeviceDpi;
        double scalePercent = Math.Round(current / 96.0 * 100.0);

        _dpiInfoLabel.Text = oldDpi is null
            ? $"현재 DPI: {current} ({scalePercent}%)"
            : $"DPI 변경: {oldDpi} → {current} ({scalePercent}%)";
    }
}
```

이 폼을 100% 모니터에서 150% 모니터로 드래그해 옮겨 보면 `DPI 변경: 96 → 144 (150%)`처럼 즉시 값이 갱신되고 버튼의 최소 크기도 함께 조정됩니다.

---

## 6.5 고해상도 아이콘과 이미지 대응

레이아웃과 폰트가 선명해져도 16×16 비트맵 아이콘을 200% 모니터에 띄우면 계단 현상과 뭉개짐이 두드러집니다. 아이콘을 선명하게 유지하는 실무 전략은 크게 두 가지입니다.

### 전략 1: 배율별 다중 해상도 PNG 준비

16px(100%), 20px(125%), 24px(150%), 32px(200%) 크기의 PNG 리소스를 준비하고 현재 `DeviceDpi`에 맞는 이미지를 선택합니다.

```csharp
public static Image SelectIconForDpi(int deviceDpi, Image icon16, Image icon24, Image icon32)
{
    return deviceDpi switch
    {
        >= 168 => icon32, // 175% ~ 200%
        >= 120 => icon24, // 125% ~ 150%
        _ => icon16       // 100%
    };
}
```

### 전략 2: ToolStrip / Button의 스케일링 속성 활용

`ToolStrip`은 `ImageScalingSize` 속성을 통해 아이콘 영역 크기를 결정합니다. DPI 변경 시 이 크기를 `LogicalToDeviceUnits`로 갱신하고, 고해상도 원본 이미지(예: 32×32 또는 48×48 PNG)를 다운스케일링해서 보여 주면 100%~200% 모든 구간에서 꽤 선명합니다.

```csharp
private void ConfigureToolbarDpi(ToolStrip toolStrip)
{
    int iconSize = LogicalToDeviceUnits(20);
    toolStrip.ImageScalingSize = new Size(iconSize, iconSize);
}
```

> **팁**: `Button`이나 `PictureBox`에 이미지를 넣을 때는 항상 `SizeMode = PictureBoxSizeMode.Zoom` (비율 유지)을 사용하세요. `StretchImage`는 가로·세로 비율이 달라질 때 아이콘을 찌그러뜨립니다.

### Windows 내장 아이콘 / 유니코드 기호 활용

간단한 업무 도구라면 외부 PNG를 많이 관리하는 대신 `Segoe Fluent Icons` 또는 `Segoe MDL2 Assets`(Windows 10/11 기본 내장 벡터 글꼴)를 활용할 수 있습니다. 벡터 폰트 기반이므로 100%부터 400%까지 완벽하게 선명하며 추가 리소스 파일이 필요 없습니다.

---

## 6.6 반응형 창 설계 패턴

단순히 비율만 키우는 것(Scaling)과 창 크기에 맞춰 **레이아웃 구성을 유연하게 유지하는 것(Responsive Design)**은 다릅니다. 다음 세 가지 패턴을 익혀 두면 다양한 노트북 해상도(1366×768 ~ 3840×2160)에서 모두 편안한 UI를 만들 수 있습니다.

### 1. 해상도 초과 방지(`WorkingArea` 기준 초기 크기)

폼의 `ClientSize`를 1600×900으로 고정해 버리면 1366×768 노트북이나 150% 배율 화면에서 창이 화면 밖으로 삐져나갑니다. `Screen.FromControl(this).WorkingArea`를 확인해 작업 표시줄을 제외한 실제 가용 영역 안에 들어오도록 제한하는 습관이 좋습니다.

```csharp
private void FitWindowToWorkingArea(int desiredWidth, int desiredHeight)
{
    Rectangle area = Screen.FromControl(this).WorkingArea;
    int width = Math.Min(desiredWidth, (int)(area.Width * 0.9));
    int height = Math.Min(desiredHeight, (int)(area.Height * 0.9));
    Size = new Size(width, height);
}
```

### 2. 고정 크기 라벨 금지 (`AutoSize = true`)

DPI가 변하거나 다국어(예: 한국어 → 영어/독일어)로 번역될 때 텍스트 폭은 예상보다 크게 달라집니다. `Label`, `CheckBox`, `RadioButton`은 항상 `AutoSize = true`로 두고, `TableLayoutPanel`의 라벨 열을 `SizeType.AutoSize`로 설정하면 글자가 잘리는 사고를 거의 없앨 수 있습니다.

### 3. `Resize` 시 임계값 기반 레이아웃 전환

창 너비가 충분히 넓을 때는 좌우 2단(목록 + 상세)으로 보여 주고, 사용자가 창을 좁게 줄이면 상하 1단 또는 압축 형태로 바꿀 수 있습니다.

```csharp
using System.Windows.Forms;

public sealed class ResponsiveSplitForm : Form
{
    private readonly SplitContainer _split = new() { Dock = DockStyle.Fill };
    private readonly int _verticalThresholdLogical = 720;

    public ResponsiveSplitForm()
    {
        AutoScaleDimensions = new SizeF(96F, 96F);
        AutoScaleMode = AutoScaleMode.Dpi;

        Text = "반응형 SplitContainer 예제";
        ClientSize = new Size(900, 560);
        MinimumSize = new Size(420, 360);

        _split.Panel1.Controls.Add(new ListBox { Dock = DockStyle.Fill });
        _split.Panel2.Controls.Add(new TextBox { Multiline = true, Dock = DockStyle.Fill });
        Controls.Add(_split);

        SizeChanged += (_, _) => UpdateOrientation();
        Load += (_, _) => UpdateOrientation();
    }

    private void UpdateOrientation()
    {
        int threshold = LogicalToDeviceUnits(_verticalThresholdLogical);
        Orientation target = ClientSize.Width >= threshold
            ? Orientation.Vertical
            : Orientation.Horizontal;

        if (_split.Orientation != target)
        {
            _split.Orientation = target;
            _split.SplitterDistance = target == Orientation.Vertical
                ? _split.Width / 3
                : _split.Height / 2;
        }
    }
}
```

임계값(`_verticalThresholdLogical`) 자체도 `LogicalToDeviceUnits`로 보정했기 때문에 100% 모니터에서는 720px, 150% 모니터에서는 1080px 기준으로 일관되게 전환됩니다.

---

## 6.7 High DPI 테스트 방법과 체크리스트

High DPI 버그는 개발 PC에서만 확인하면 절대 발견되지 않습니다. 출시 전 최소한 다음 환경에서 테스트해 보세요.

1. Windows 디스플레이 설정에서 배율을 **100%, 125%, 150%, 200%**로 변경해 실행합니다. (일부 앱은 로그아웃 후 재로그인해야 시스템 기본값이 완전히 반영됩니다.)
2. **듀얼 모니터 환경**(예: 노트북 150% + 외부 모니터 100%)에서 창을 모니터 사이로 여러 번 드래그해 옮깁니다.
3. 확인 항목:
   - 텍스트가 잘리거나 말줄임표(`...`) 없이 완전히 보이는가?
   - 버튼과 입력 상자가 서로 겹치지 않는가?
   - 아이콘이 지나치게 작거나 흐릿하게 번지지 않는가?
   - 창이 열릴 때 화면 밖으로 벗어나지 않는가?
   - `SplitContainer` 구분선이나 `DataGridView` 열 너비가 어색하게 좁아지지 않는가?

---

## 요약

- High DPI 환경에서 흐릿한 화면을 방지하려면 `.csproj`에 `<ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode>`를 설정합니다.
- `AutoScaleMode.Dpi`는 `PerMonitorV2` 환경에서 픽셀 배율 기준을 명확하게 유지해 주며, `Font` 모드는 글꼴 변경에 대응합니다.
- 런타임에 동적으로 지정하는 픽셀 크기나 여백은 `LogicalToDeviceUnits()`로 현재 모니터 DPI에 맞게 변환합니다.
- 폰트는 `GraphicsUnit.Point`를 유지하고 폼의 `Font`를 상속받도록 설계합니다.
- 아이콘은 배율별 다중 해상도 PNG, 고해상도 원본의 다운스케일링, 또는 벡터 글꼴 아이콘을 활용해 선명도를 지킵니다.
- `WorkingArea` 기반 초기 크기 제한, `AutoSize = true` 라벨, 임계값 기반 `SplitContainer` 방향 전환으로 반응형 창을 구현합니다.

---

## 연습문제

1. `.csproj`에 `<ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode>`와 `<ApplicationDefaultFont>`를 추가하고, `Program.cs`의 `ApplicationConfiguration.Initialize()`가 어떻게 동작하는지 확인해 보세요.
2. 6.4절의 `DpiMonitorForm`을 확장하여, 현재 `DeviceDpi`와 배율(%)뿐 아니라 현재 폼이 위치한 모니터의 `WorkingArea` 해상도도 함께 표시하도록 수정해 보세요.
3. `LogicalToDeviceUnits`를 사용해 100%, 150%, 200% DPI에서 각각 같은 물리적 크기로 보이는 툴바 아이콘 크기와 버튼 여백을 계산하는 유틸리티 메서드를 작성해 보세요.
4. 6.6절의 `ResponsiveSplitForm`에서 창 너비가 좁아져 `Horizontal`로 전환될 때 상단 패널과 하단 패널의 최소 크기가 확보되도록 `Panel1MinSize`, `Panel2MinSize` 처리를 추가해 보세요.
5. `AutoScaleMode.Font`로 작성된 기존 폼을 `AutoScaleMode.Dpi`로 바꿀 때 생길 수 있는 차이점을 2가지 이상 정리해 보세요.

---

📖 [◀ 이전: 5장. 레이아웃 컨테이너와 Anchor·Dock](ch05-레이아웃컨테이너와AnchorDock.md) | [목차](00-목차.md) | [다음: 7장. 메뉴, 툴바, 상태 표시줄 ▶](ch07-메뉴툴바상태표시줄.md)
