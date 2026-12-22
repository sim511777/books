# 12장. GDI+ 커스텀 드로잉과 더블 버퍼링

📖 [◀ 이전: 11장. UserControl과 커스텀 컨트롤](ch11-UserControl과커스텀컨트롤.md) | [목차](00-목차.md) | [다음: 13장. 비동기 작업과 UI 스레드 안전성 ▶](ch13-비동기작업과UI스레드안전성.md)

---

대부분의 업무 화면은 표준 컨트롤과 `UserControl` 조합만으로 충분하지만, 가끔은 기본 컨트롤이 제공하지 않는 화면을 직접 그려야 할 때가 있습니다. 실시간 센서 파형, 간단한 막대/선 차트, 장비 상태 맵, 커스텀 토글 스위치, 진행률 링(Circular Progress) 같은 UI가 대표적입니다.

WinForms는 Windows의 2D 벡터 그래픽 엔진인 **GDI+(`System.Drawing`)**를 내장하고 있어, 컨트롤의 `OnPaint` 메서드를 오버라이드하는 것만으로 선·도형·그라데이션·텍스트·이미지를 픽셀 단위로 자유롭게 그릴 수 있습니다. 다만 GDI+는 운영체제 리소스(핸들)를 직접 사용하므로, **리소스 해제(`using`)**와 **깜빡임 방지(더블 버퍼링)**를 제대로 지키지 않으면 메모리 누수와 화면 떨림이 발생합니다.

이 장에서는 `OnPaint`와 `Graphics`의 생명주기, `Pen`·`Brush`·`Font` 안전 관리, `DoubleBuffered`의 원리와 설정 방법, 그리고 실전에 바로 활용할 수 있는 **막대 차트 컨트롤**과 **원형 게이지 컨트롤** 제작을 단계별로 다룹니다.

---

## 12.1 `OnPaint`와 `CreateGraphics()`를 쓰면 안 되는 이유

초급 개발자가 가장 자주 저지르는 실수는 버튼 클릭 이벤트 안에서 `control.CreateGraphics()`를 호출해 도형을 그리는 것입니다. 이렇게 그리면 창을 최소화했다가 다시 열거나, 다른 창이 가렸다가 사라지는 순간 **그렸던 그림이 모두 사라집니다.**

WinForms(Win32)는 화면이 무효화(`WM_PAINT`)될 때마다 컨트롤을 다시 그립니다. 따라서 모든 커스텀 드로잉은 반드시 다음 원칙을 지켜야 합니다.

1. **그리기는 항상 `OnPaint(PaintEventArgs e)` 오버라이드(또는 `Paint` 이벤트) 안에서 수행합니다.**
2. **데이터가 바뀌어 다시 그려야 할 때는 `Invalidate()`를 호출해 OS에 다시 그리기를 요청합니다.**
3. **현재 컨트롤을 상속해 만들고 있다면 `Paint` 이벤트를 구독하는 대신 `OnPaint`를 오버라이드합니다.**

| 메서드 | 동작 | 권장 용도 |
| --- | --- | --- |
| `Invalidate()` | 지정 영역을 무효화하고 메시지 루프에서 `WM_PAINT`를 비동기 예약 | 대부분의 데이터 변경·마우스 이동 갱신 |
| `Update()` | 무효화된 영역이 있다면 즉시 동기적으로 다시 그림 | `Invalidate()` 직후 즉각 반영이 꼭 필요할 때 |
| `Refresh()` | `Invalidate(true)` + `Update()` | 남발하면 프레임 드롭 유발, 꼭 필요한 경우에만 사용 |

---

## 12.2 `Graphics`, `Pen`, `Brush`, `Font`와 리소스 관리

GDI+의 `Pen`, `SolidBrush`, `LinearGradientBrush`, `GraphicsPath`, `Font`, `Bitmap`은 모두 `IDisposable`을 구현합니다. 내부에 네이티브 Windows GDI 핸들을 보유하므로, **사용이 끝나는 즉시 `using` 문으로 해제**해야 합니다. 반면 `Brushes.Red`나 `Pens.Black`처럼 시스템이 캐싱해 둔 정적 객체는 **절대 `Dispose()`하면 안 됩니다.**

| 객체 종류 | `Dispose()` 필요 여부 | 예시 |
| --- | --- | --- |
| `e.Graphics` | 불필요(WinForms가 관리) | `OnPaint`의 매개변수 |
| 직접 생성한 GDI+ 객체 | **필수(`using`)** | `new Pen(...)`, `new SolidBrush(...)`, `new GraphicsPath()` |
| 시스템 정적 객체 | 금지(내부 공유 인스턴스) | `Pens.Gray`, `Brushes.White`, `SystemFonts.DefaultFont` |

### 안티앨리어싱과 텍스트 렌더링 품질

기본 설정의 `Graphics`는 대각선이나 원의 테두리가 계단처럼 거칠게 보입니다. 도형을 부드럽게 그리려면 `SmoothingMode.AntiAlias`를, 텍스트를 선명하게 그리려면 `TextRenderingHint.ClearTypeGridFit`을 지정하세요.

```csharp
protected override void OnPaint(PaintEventArgs e)
{
    base.OnPaint(e);

    Graphics g = e.Graphics;
    g.SmoothingMode = SmoothingMode.AntiAlias;
    g.TextRenderingHint = TextRenderingHint.ClearTypeGridFit;

    using Pen borderPen = new(Color.FromArgb(0, 120, 212), 2f);
    using SolidBrush fillBrush = new(Color.FromArgb(40, 0, 120, 212));

    Rectangle rect = new(16, 16, Width - 32, Height - 32);
    g.FillRectangle(fillBrush, rect);
    g.DrawRectangle(borderPen, rect);
}
```

> **참고**: `FillRectangle`이나 `DrawEllipse`를 그릴 때 1px 테두리가 컨트롤 오른쪽·아래쪽 끝에서 잘리는 현상을 자주 겪습니다. 좌표계가 `0`부터 시작하므로 `Width`가 아니라 **`Width - 1`**, `Height - 1`**을 기준으로 계산하거나 안쪽 여백(`Padding`)을 두어야 네 변이 모두 깔끔하게 보입니다.

---

## 12.3 깜빡임(Flickering) 원인과 더블 버퍼링

커스텀 컨트롤의 크기를 조절하거나 데이터를 빠르게 갱신하면 화면이 심하게 깜빡거립니다. 원인은 Win32가 기본적으로 **1단계: 배경 지우기(`WM_ERASEBKGND`)** → **2단계: 전경 그리기(`WM_PAINT`)**를 화면에 직접 순서대로 수행하기 때문입니다. 배경이 흰색으로 잠깐 지워지는 순간이 사용자 눈에 그대로 노출되는 것입니다.

**더블 버퍼링(Double Buffering)**은 이 과정을 메모리 상의 보이지 않는 오프스크린 버퍼에 모두 그린 뒤, 완성된 이미지 한 장을 화면에 한 번에 복사(`BitBlt`)하여 깜빡임을 없애는 기법입니다.

커스텀 컨트롤의 생성자에서 다음 세 가지 `ControlStyles` 플래그를 조합하면 가장 확실하게 더블 버퍼링이 활성화됩니다.

```csharp
public MyCanvasControl()
{
    SetStyle(
        ControlStyles.AllPaintingInWmPaint |
        ControlStyles.OptimizedDoubleBuffer |
        ControlStyles.UserPaint |
        ControlStyles.ResizeRedraw,
        true);
    UpdateStyles();
}
```

| 플래그 | 의미 |
| --- | --- |
| `AllPaintingInWmPaint` | 별도의 배경 지우기(`WM_ERASEBKGND`)를 건너뛰고 `WM_PAINT`에서 통합 처리 |
| `OptimizedDoubleBuffer` | 메모리 오프스크린 버퍼에 먼저 그린 뒤 화면으로 일괄 전송 |
| `UserPaint` | OS 기본 그리기를 끄고 컨트롤이 스스로 `OnPaint`로 그리도록 지정 |
| `ResizeRedraw` | 컨트롤 크기가 바뀔 때마다 자동으로 전체 영역을 무효화해 다시 그림 |

> **팁**: `Panel`이나 `DataGridView`처럼 직접 만들지 않은 기본 컨트롤은 `DoubleBuffered`가 `protected` 프로퍼티입니다. 상속 클래스를 하나 만들어 생성자에서 `DoubleBuffered = true;`만 설정해도 스크롤과 리사이즈 깜빡임이 눈에 띄게 줄어듭니다.

---

## 12.4 실전 예제 1: 간결한 막대 차트 컨트롤 (`SimpleBarChart`)

외부 차트 라이브러리를 설치하기엔 과하고, 월별 매출이나 부서별 처리 건수 정도만 깔끔하게 보여 주고 싶을 때 유용한 커스텀 막대 차트 컨트롤입니다.

```csharp
using System.ComponentModel;
using System.Drawing.Drawing2D;
using System.Drawing.Text;

namespace App.Controls;

public sealed record ChartPoint(string Label, double Value);

public sealed class SimpleBarChart : Control
{
    private List<ChartPoint> _points = [];
    private Color _barColor = Color.FromArgb(0, 120, 212);
    private Color _gridColor = Color.FromArgb(230, 230, 230);

    public SimpleBarChart()
    {
        SetStyle(
            ControlStyles.AllPaintingInWmPaint |
            ControlStyles.OptimizedDoubleBuffer |
            ControlStyles.UserPaint |
            ControlStyles.ResizeRedraw,
            true);
        UpdateStyles();

        BackColor = Color.White;
        ForeColor = Color.FromArgb(50, 50, 50);
        Font = new Font("Malgun Gothic", 8.5f);
        Size = new Size(420, 240);
    }

    [Category("Appearance")]
    public Color BarColor
    {
        get => _barColor;
        set
        {
            _barColor = value;
            Invalidate();
        }
    }

    [Browsable(false)]
    [DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
    public IReadOnlyList<ChartPoint> Points => _points;

    public void SetData(IEnumerable<ChartPoint> points)
    {
        _points = points.ToList();
        Invalidate();
    }

    protected override void OnPaint(PaintEventArgs e)
    {
        base.OnPaint(e);

        Graphics g = e.Graphics;
        g.SmoothingMode = SmoothingMode.AntiAlias;
        g.TextRenderingHint = TextRenderingHint.ClearTypeGridFit;

        g.Clear(BackColor);

        if (_points.Count == 0)
        {
            TextRenderer.DrawText(
                g, "표시할 데이터가 없습니다.", Font, ClientRectangle,
                Color.Gray, TextFormatFlags.HorizontalCenter | TextFormatFlags.VerticalCenter);
            return;
        }

        const int marginLeft = 48;
        const int marginRight = 20;
        const int marginTop = 26;
        const int marginBottom = 34;

        Rectangle plot = new(
            marginLeft,
            marginTop,
            Math.Max(10, Width - marginLeft - marginRight),
            Math.Max(10, Height - marginTop - marginBottom));

        double maxValue = Math.Max(1, _points.Max(p => p.Value));
        double niceMax = Math.Ceiling(maxValue * 1.15);

        // 가로 눈금선 및 Y축 값
        using Pen gridPen = new(_gridColor, 1f);
        using SolidBrush textBrush = new(ForeColor);
        const int gridSteps = 4;

        for (int i = 0; i <= gridSteps; i++)
        {
            float ratio = (float)i / gridSteps;
            float y = plot.Bottom - (plot.Height * ratio);
            g.DrawLine(gridPen, plot.Left, y, plot.Right, y);

            string tickLabel = $"{niceMax * ratio:N0}";
            Rectangle tickRect = new(0, (int)y - 9, marginLeft - 6, 18);
            TextRenderer.DrawText(
                g, tickLabel, Font, tickRect, Color.DimGray,
                TextFormatFlags.Right | TextFormatFlags.VerticalCenter);
        }

        // 막대와 X축 라벨, 값 표시
        float slotWidth = (float)plot.Width / _points.Count;
        float barWidth = Math.Max(8f, slotWidth * 0.56f);

        using SolidBrush barBrush = new(_barColor);

        for (int i = 0; i < _points.Count; i++)
        {
            ChartPoint pt = _points[i];
            float barHeight = (float)(pt.Value / niceMax * plot.Height);
            float x = plot.Left + (i * slotWidth) + ((slotWidth - barWidth) / 2f);
            float y = plot.Bottom - barHeight;

            RectangleF barRect = new(x, y, barWidth, barHeight);
            g.FillRectangle(barBrush, barRect);

            Rectangle labelRect = new(
                (int)(plot.Left + (i * slotWidth)), plot.Bottom + 6, (int)slotWidth, 22);
            TextRenderer.DrawText(
                g, pt.Label, Font, labelRect, ForeColor,
                TextFormatFlags.HorizontalCenter | TextFormatFlags.Top | TextFormatFlags.EndEllipsis);

            Rectangle valueRect = new(
                (int)(plot.Left + (i * slotWidth)), (int)y - 18, (int)slotWidth, 16);
            TextRenderer.DrawText(
                g, $"{pt.Value:N0}", Font, valueRect, ForeColor,
                TextFormatFlags.HorizontalCenter | TextFormatFlags.Bottom);
        }

        // X축 기준선
        using Pen axisPen = new(Color.Silver, 1f);
        g.DrawLine(axisPen, plot.Left, plot.Bottom, plot.Right, plot.Bottom);
    }
}
```

### 차트 컨트롤 사용 예시

```csharp
barChart.SetData([
    new ChartPoint("1월", 120),
    new ChartPoint("2월", 185),
    new ChartPoint("3월", 160),
    new ChartPoint("4월", 240),
    new ChartPoint("5월", 215)
]);
```

이처럼 `SetData`만 호출하면 `Invalidate()`를 통해 자동으로 다시 그려지며, 창 크기를 늘리거나 줄여도 `ResizeRedraw` 덕분에 막대 폭과 눈금선이 깜빡임 없이 부드럽게 재배치됩니다.

---

## 12.5 실전 예제 2: 원형 진행률 게이지 (`CircularGauge`)

장비 모니터링이나 파일 업로드 화면에서 자주 쓰는 원형 게이지는 `DrawArc`와 `LineCap.Round`만으로 매우 세련되게 만들 수 있습니다.

```csharp
using System.ComponentModel;
using System.Drawing.Drawing2D;
using System.Drawing.Text;

namespace App.Controls;

public sealed class CircularGauge : Control
{
    private int _value = 65;
    private int _thickness = 10;
    private Color _trackColor = Color.FromArgb(230, 234, 240);
    private Color _progressColor = Color.FromArgb(16, 137, 62);

    public CircularGauge()
    {
        SetStyle(
            ControlStyles.AllPaintingInWmPaint |
            ControlStyles.OptimizedDoubleBuffer |
            ControlStyles.UserPaint |
            ControlStyles.ResizeRedraw,
            true);
        UpdateStyles();

        Size = new Size(120, 120);
        Font = new Font("Malgun Gothic", 14f, FontStyle.Bold);
        BackColor = Color.White;
    }

    [Category("Gauge")]
    [DefaultValue(65)]
    public int Value
    {
        get => _value;
        set
        {
            int clamped = Math.Clamp(value, 0, 100);
            if (_value != clamped)
            {
                _value = clamped;
                Invalidate();
            }
        }
    }

    [Category("Gauge")]
    [DefaultValue(10)]
    public int Thickness
    {
        get => _thickness;
        set
        {
            _thickness = Math.Clamp(value, 2, 30);
            Invalidate();
        }
    }

    protected override void OnPaint(PaintEventArgs e)
    {
        base.OnPaint(e);

        Graphics g = e.Graphics;
        g.SmoothingMode = SmoothingMode.AntiAlias;
        g.TextRenderingHint = TextRenderingHint.ClearTypeGridFit;
        g.Clear(BackColor);

        int size = Math.Min(Width, Height) - _thickness - 4;
        if (size <= 4)
        {
            return;
        }

        Rectangle arcRect = new(
            (Width - size) / 2,
            (Height - size) / 2,
            size,
            size);

        using Pen trackPen = new(_trackColor, _thickness);
        g.DrawEllipse(trackPen, arcRect);

        if (_value > 0)
        {
            float sweepAngle = 360f * (_value / 100f);
            using Pen progressPen = new(_progressColor, _thickness)
            {
                StartCap = LineCap.Round,
                EndCap = LineCap.Round
            };
            // -90도는 12시 방향(위쪽)을 의미합니다.
            g.DrawArc(progressPen, arcRect, -90f, sweepAngle);
        }

        TextRenderer.DrawText(
            g, $"{_value}%", Font, ClientRectangle, ForeColor,
            TextFormatFlags.HorizontalCenter | TextFormatFlags.VerticalCenter);
    }
}
```

### 성능과 품질을 지키는 마무리 체크리스트

- `OnPaint` 안에서는 파일 I/O, 네트워크 호출, DB 조회 같은 무거운 작업을 절대 하지 않습니다.
- `OnPaint`에서 생성한 `Pen`, `Brush`, `GraphicsPath`, `Bitmap`은 예외 없이 `using`으로 즉시 해제합니다.
- 매 프레임 `Invalidate()`를 호출하기 전에, 실제 값(`_value != clamped`)이 바뀌었는지 먼저 확인합니다.
- DPI 배율이 달라질 수 있는 환경에서는 고정 픽셀 대신 `DeviceDpi / 96f` 스케일 팩터를 곱해 선 굵기와 여백을 조정합니다.

---

## 요약

- 커스텀 드로잉은 `CreateGraphics()`가 아닌 `OnPaint` 오버라이드 안에서 수행하고, 갱신이 필요할 때 `Invalidate()`를 호출합니다.
- 직접 생성한 GDI+ 객체(`Pen`, `Brush`, `GraphicsPath`, `Font`)는 반드시 `using`으로 해제하며, `Pens.*`·`Brushes.*` 같은 정적 공유 객체는 해제하지 않습니다.
- `AllPaintingInWmPaint`, `OptimizedDoubleBuffer`, `UserPaint`, `ResizeRedraw` 스타일 조합으로 깜빡임 없는 부드러운 렌더링을 구현합니다.
- `SmoothingMode.AntiAlias`와 `TextRenderingHint.ClearTypeGridFit`을 지정하면 도형과 텍스트 품질이 크게 향상됩니다.
- `TextRenderer.DrawText`를 사용하면 WinForms 기본 컨트롤과 일관된 선명한 텍스트 배치를 얻을 수 있습니다.

## 연습문제

1. `CreateGraphics()`로 그린 도형이 다른 창에 가려졌다가 나타날 때 사라지는 이유를 Win32 메시지(`WM_PAINT`) 관점에서 설명해 보세요.
2. `SimpleBarChart`에서 특정 막대 위에 마우스를 올렸을 때(`OnMouseMove`), 해당 막대의 색상을 강조하고 툴팁으로 정확한 값을 표시하도록 확장해 보세요.
3. `CircularGauge`에 `WarningThreshold`(예: `80`) 프로퍼티를 추가해, `Value`가 임계값 이상일 때 진행 색상이 빨간색으로 바뀌도록 수정해 보세요.
4. `OnPaint` 내부에서 `new SolidBrush(...)`를 `using` 없이 생성하고 타이머로 초당 30회씩 1분 동안 다시 그릴 때 어떤 리소스 문제가 발생할 수 있는지 설명해 보세요.
5. `SimpleBarChart`를 응용해 각 `ChartPoint`를 선(`DrawLine`)과 원형 마커(`FillEllipse`)로 연결하는 간단한 꺾은선 차트(`SimpleLineChart`)를 구현해 보세요.

---

📖 [◀ 이전: 11장. UserControl과 커스텀 컨트롤](ch11-UserControl과커스텀컨트롤.md) | [목차](00-목차.md) | [다음: 13장. 비동기 작업과 UI 스레드 안전성 ▶](ch13-비동기작업과UI스레드안전성.md)
