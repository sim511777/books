# 13장. Canvas 2D 드로잉과 애니메이션

📖 [◀ 이전: 12장. 테마(Theme)와 커스텀 스타일](ch12-테마와커스텀스타일.md) | [목차](00-목차.md) | [다음: 14장. 커스텀 위젯 작성하기 ▶](ch14-커스텀위젯작성하기.md)

---

지금까지 우리는 `Label`, `Button`, `List`, `Table`처럼 Fyne이 미리 만들어 둔 위젯을 조합해 화면을 구성했습니다. 하지만 데이터 시각화 차트, 상태 표시 배지, 커스텀 배경 카드, 실시간 게이지, 부드러운 전환 효과처럼 기본 위젯만으로는 표현하기 어려운 화면을 만들어야 할 때가 있습니다.

이때 사용하는 것이 저수준 2D 그래픽 패키지인 `fyne.io/fyne/v2/canvas`와 애니메이션 API입니다. 이 장에서는 사각형·원·선·텍스트 같은 기본 도형부터 픽셀 단위 렌더링(`canvas.Raster`), 애니메이션(`canvas.NewPositionAnimation`, `fyne.NewAnimation`), 그리고 이를 종합한 간단한 막대 차트 예제까지 차례대로 살펴봅니다.

---

## 1. `canvas` 패키지와 `Widget`의 차이

Fyne의 모든 화면 요소는 `fyne.CanvasObject` 인터페이스를 구현합니다. 이 인터페이스를 구현하는 요소는 크게 두 부류로 나뉩니다.

| 구분 | `canvas` 프리미티브 | `widget` 컴포넌트 |
| --- | --- | --- |
| 역할 | 도형, 선, 텍스트, 이미지, 픽셀 버퍼 같은 순수 시각 요소 | 사용자 입력·상태·테마·접근성을 가진 대화형 요소 |
| 예시 | `Rectangle`, `Circle`, `Line`, `Text`, `Raster` | `Button`, `Entry`, `Label`, `List`, `Slider` |
| 이벤트 처리 | 기본적으로 없음 (클릭/호버 처리 불가) | `Tapped`, `MouseIn`, `TypedKey` 등 지원 |
| 테마 연동 | 색상·크기를 직접 지정 | 현재 활성 `theme.Theme`에 자동 반응 |
| 변경 반영 | 필드 수정 후 `obj.Refresh()` 호출 | 보통 `SetText()` 등 내부에서 `Refresh()` 호출 |

> **핵심 원칙**: `canvas` 도형의 속성(`FillColor`, `StrokeWidth`, `Position1`, `Text` 등)을 코드로 변경한 뒤에는 **반드시 `obj.Refresh()`를 호출**해야 화면에 반영됩니다. 반대로 `Move()`와 `Resize()`는 일반적으로 내부에서 배치 갱신을 수행하지만, 여러 속성을 동시에 바꿀 때는 마지막에 한 번 `Refresh()`를 호출하는 습관이 안전합니다.

---

## 2. 기본 2D 도형 프리미티브

`canvas` 패키지는 화면을 구성하는 핵심 도형들을 제공합니다.

### 2.1 주요 도형과 속성 정리

| 생성 함수 | 주요 필드 | 용도 |
| --- | --- | --- |
| `canvas.NewRectangle(fill)` | `FillColor`, `StrokeColor`, `StrokeWidth`, `CornerRadius` | 배경 박스, 카드, 버튼 외곽선, 막대 그래프 바 |
| `canvas.NewCircle(fill)` | `FillColor`, `StrokeColor`, `StrokeWidth` | 상태 점(dot), 토글 노브, 원형 배지 |
| `canvas.NewLine(stroke)` | `StrokeColor`, `StrokeWidth`, `Position1`, `Position2` | 구분선, 차트 축, 그리드 라인, 화살표 |
| `canvas.NewText(text, col)` | `Text`, `Color`, `TextSize`, `Alignment`, `TextStyle` | 저수준 텍스트 렌더링, 차트 라벨, 숫자 표시 |
| `canvas.NewLinearGradient(c1, c2, angle)` | `StartColor`, `EndColor`, `Angle` | 선형 그라데이션 배경 |
| `canvas.NewRadialGradient(c1, c2)` | `StartColor`, `EndColor`, `CenterOffsetX`, `CenterOffsetY` | 방사형 그라데이션, 조명 효과 |
| `canvas.NewRasterWithPixels(fn)` | `Generator` | 픽셀 `(x, y)` 좌표마다 색상을 직접 계산 |

### 2.2 Fyne 2D 좌표계와 `container.NewWithoutLayout`

Fyne의 2D 좌표계는 **좌상단이 원점 `(0, 0)`**이며, 오른쪽으로 갈수록 `X`가 증가하고 아래로 갈수록 `Y`가 증가합니다. 단위는 물리 픽셀이 아니라 **DPI 스케일이 자동 적용되는 논리 좌표(`float32`)**입니다. 따라서 고해상도(HiDPI / Retina) 모니터에서도 별도 계산 없이 선명하게 렌더링됩니다.

도형을 원하는 좌표와 크기로 직접 배치하려면 `container.NewWithoutLayout(...)`을 사용합니다.

```go
package main

import (
	"image/color"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/canvas"
	"fyne.io/fyne/v2/container"
)

func main() {
	a := app.New()
	w := a.NewWindow("Canvas 기본 도형")

	// 1. 둥근 사각형 (카드 배경)
	card := canvas.NewRectangle(color.NRGBA{R: 241, G: 245, B: 249, A: 255})
	card.StrokeColor = color.NRGBA{R: 148, G: 163, B: 184, A: 255}
	card.StrokeWidth = 2
	card.CornerRadius = 12
	card.Move(fyne.NewPos(24, 24))
	card.Resize(fyne.NewSize(320, 140))

	// 2. 원 (상태 아이콘)
	badge := canvas.NewCircle(color.NRGBA{R: 34, G: 197, B: 94, A: 255})
	badge.StrokeColor = color.White
	badge.StrokeWidth = 2
	badge.Move(fyne.NewPos(44, 46))
	badge.Resize(fyne.NewSize(28, 28))

	// 3. 텍스트 (제목과 설명)
	title := canvas.NewText("Server Status: Online", color.NRGBA{R: 15, G: 23, B: 42, A: 255})
	title.TextSize = 18
	title.TextStyle = fyne.TextStyle{Bold: true}
	title.Move(fyne.NewPos(84, 48))

	// 4. 선 (구분선)
	divider := canvas.NewLine(color.NRGBA{R: 203, G: 213, B: 225, A: 255})
	divider.StrokeWidth = 1.5
	divider.Position1 = fyne.NewPos(44, 90)
	divider.Position2 = fyne.NewPos(324, 90)

	// 5. 그라데이션 박스
	grad := canvas.NewLinearGradient(
		color.NRGBA{R: 59, G: 130, B: 246, A: 255},
		color.NRGBA{R: 14, G: 165, B: 233, A: 255},
		45,
	)
	grad.Move(fyne.NewPos(44, 108))
	grad.Resize(fyne.NewSize(280, 36))

	desc := canvas.NewText("CPU 24%  |  MEM 1.8 GB / 8.0 GB", color.White)
	desc.TextSize = 13
	desc.Alignment = fyne.TextAlignCenter
	desc.Move(fyne.NewPos(44, 117))
	desc.Resize(fyne.NewSize(280, 20))

	content := container.NewWithoutLayout(card, badge, title, divider, grad, desc)
	w.SetContent(content)
	w.Resize(fyne.NewSize(370, 190))
	w.ShowAndRun()
}
```

이 예제에서 눈여겨볼 점은 두 가지입니다.

1. **그리기 순서(z-order)**: `container.NewWithoutLayout(a, b, c)`에서 먼저 전달한 요소(`card`)가 뒤쪽에, 나중에 전달한 요소(`desc`)가 앞쪽에 그려집니다.
2. **`canvas.Text`의 정렬**: `desc.Alignment = fyne.TextAlignCenter`를 지정하더라도 `Resize()`로 너비(`280`)를 지정하지 않으면 텍스트 자체의 너비 안에서만 정렬되어 가운데 정렬 효과가 보이지 않습니다.

> **한글 폰트 참고**: `canvas.Text`는 현재 활성 테마의 `Font()`를 사용해 글자를 그립니다. 7장에서 설정한 한글 폰트 테마를 앱에 적용해 두었다면 `canvas.Text`에서도 한글이 깨지지 않고 정상 출력됩니다.

---

## 3. `canvas.Raster`로 픽셀 단위 그래픽 그리기

기본 도형만으로 표현하기 힘든 색상 스펙트럼, 히트맵, 파형, 노이즈, 프랙탈 같은 이미지는 `canvas.Raster`를 사용합니다. `canvas.Raster`는 두 가지 생성 함수를 제공합니다.

- `canvas.NewRasterWithPixels(func(x, y, w, h int) color.Color)`: 각 픽셀 좌표 `(x, y)`의 색상을 즉시 계산해 반환합니다. 코드가 간결하고 학습·프로토타이핑에 적합합니다.
- `canvas.NewRaster(func(w, h int) image.Image)`: Go 표준 라이브러리의 `image.RGBA` 버퍼를 직접 채워 반환합니다. 픽셀 수가 많거나 외부 이미지 처리 라이브러리를 함께 쓸 때 더 빠릅니다.

다음 예제는 `canvas.NewRasterWithPixels`로 부드러운 2D 색상 그라데이션과 파동(sine wave) 간섭 무늬를 렌더링합니다.

```go
package main

import (
	"image/color"
	"math"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/canvas"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("Raster 픽셀 렌더링")

	mode := 0
	raster := canvas.NewRasterWithPixels(func(x, y, width, height int) color.Color {
		if width == 0 || height == 0 {
			return color.Black
		}
		fx := float64(x) / float64(width)
		fy := float64(y) / float64(height)

		if mode == 0 {
			// 파동 간섭 무늬
			v := math.Sin(fx*16) + math.Cos(fy*16)
			norm := uint8((v + 2) / 4 * 255)
			return color.NRGBA{R: norm / 2, G: norm, B: 220, A: 255}
		}

		// 원형 컬러 스펙트럼
		dx, dy := fx-0.5, fy-0.5
		dist := math.Sqrt(dx*dx + dy*dy)
		r := uint8(math.Max(0, math.Min(255, (1-dist*2)*255)))
		g := uint8(fx * 255)
		b := uint8(fy * 255)
		return color.NRGBA{R: r, G: g, B: b, A: 255}
	})
	raster.SetMinSize(fyne.NewSize(360, 260))

	toggle := widget.NewButton("패턴 전환", func() {
		mode = (mode + 1) % 2
		raster.Refresh()
	})

	w.SetContent(container.NewBorder(nil, toggle, nil, nil, raster))
	w.Resize(fyne.NewSize(420, 340))
	w.ShowAndRun()
}
```

> **성능 팁**: `NewRasterWithPixels`의 콜백은 창 크기를 조절할 때마다 픽셀 수(`w * h`)만큼 호출됩니다. `400x300` 창만 되어도 한 번 리프레시할 때 12만 번 실행되므로, 콜백 내부에서 메모리 할당이나 무거운 파일 I/O를 수행하지 않도록 주의해야 합니다. 고해상도 영역에 복잡한 그래픽을 그린다면 `canvas.NewRaster`로 `image.RGBA`의 `Pix` 슬라이스를 직접 채우는 방식이 훨씬 유리합니다.

---

## 4. 애니메이션 시스템 활용하기

Fyne은 별도의 `time.Ticker` 루프를 직접 작성하지 않아도 부드러운 60FPS 수준의 전환 효과를 만들 수 있는 내장 애니메이션 API를 제공합니다.

### 4.1 주요 애니메이션 함수

참고로 Fyne v2에서는 위치·크기·색상 전용 애니메이션 헬퍼가 **`canvas` 패키지**에, 범용 진행률(`0.0 ~ 1.0`) 애니메이션이 **`fyne` 패키지**에 들어 있습니다.

| 함수 | 용도 |
| --- | --- |
| `canvas.NewPositionAnimation(start, stop, duration, fn)` | 객체의 위치(`fyne.Position`)를 부드럽게 이동 |
| `canvas.NewSizeAnimation(start, stop, duration, fn)` | 객체의 크기(`fyne.Size`)를 부드럽게 변경 |
| `canvas.NewColorRGBAAnimation(start, stop, duration, fn)` | 색상을 시작 색에서 목표 색으로 보간 |
| `fyne.NewAnimation(duration, func(p float32))` | `0.0`에서 `1.0`까지 진행률을 받아 원하는 속성을 자유롭게 계산 |

모든 `*fyne.Animation` 객체는 다음과 같은 공통 필드로 동작을 제어합니다.

- `Curve`: 가속도 곡선 (`fyne.AnimationEaseInOut`, `fyne.AnimationEaseIn`, `fyne.AnimationEaseOut`, `fyne.AnimationLinear`)
- `RepeatCount`: 반복 횟수 (무한 반복은 `fyne.AnimationRepeatForever`)
- `AutoReverse`: `true`이면 끝 지점에 도달한 뒤 다시 시작 지점으로 되돌아옴
- `Start()` / `Stop()`: 애니메이션 시작과 중지

### 4.2 위치와 색상을 함께 애니메이션하는 예제

```go
package main

import (
	"image/color"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/canvas"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("Fyne 애니메이션")

	ball := canvas.NewCircle(color.NRGBA{R: 59, G: 130, B: 246, A: 255})
	ball.Resize(fyne.NewSize(48, 48))
	ball.Move(fyne.NewPos(20, 40))

	stage := container.NewWithoutLayout(ball)
	stage.Resize(fyne.NewSize(400, 140))

	posAnim := canvas.NewPositionAnimation(
		fyne.NewPos(20, 40),
		fyne.NewPos(330, 40),
		900*time.Millisecond,
		func(p fyne.Position) {
			ball.Move(p)
			ball.Refresh()
		},
	)
	posAnim.Curve = fyne.AnimationEaseInOut
	posAnim.AutoReverse = true
	posAnim.RepeatCount = fyne.AnimationRepeatForever

	colorAnim := canvas.NewColorRGBAAnimation(
		color.NRGBA{R: 59, G: 130, B: 246, A: 255},
		color.NRGBA{R: 236, G: 72, B: 153, A: 255},
		900*time.Millisecond,
		func(c color.Color) {
			ball.FillColor = c
			ball.Refresh()
		},
	)
	colorAnim.AutoReverse = true
	colorAnim.RepeatCount = fyne.AnimationRepeatForever

	startBtn := widget.NewButton("시작", func() {
		posAnim.Start()
		colorAnim.Start()
	})
	stopBtn := widget.NewButton("정지", func() {
		posAnim.Stop()
		colorAnim.Stop()
	})

	controls := container.NewHBox(startBtn, stopBtn)
	w.SetContent(container.NewBorder(nil, controls, nil, nil, stage))
	w.Resize(fyne.NewSize(420, 210))
	w.ShowAndRun()
}
```

`posAnim`과 `colorAnim`은 내부적으로 Fyne의 애니메이션 스케줄러에 의해 메인 루프와 동기화되어 실행됩니다. 따라서 `Start()`와 `Stop()`을 반복해서 눌러도 고루틴을 따로 관리할 부담이 거의 없습니다.

> **참고 (Fyne v2.6+ 스레드 안전성)**: 최신 Fyne 버전에서는 애니메이션 콜백이 UI 스레드와 안전하게 연동되도록 설계되어 있습니다. 다만 애니메이션을 `go` 고루틴 내부에서 시작하거나 멈출 경우에는 15장에서 배울 `fyne.Do(func() { ... })`로 감싸야 안전합니다.

---

## 5. 실전 예제: 인터랙티브 막대 차트 만들기

이제 앞에서 배운 `canvas.Rectangle`, `canvas.Line`, `canvas.Text`, 그리고 `fyne.NewAnimation`을 결합해 데이터가 바뀔 때마다 부드럽게 높이가 변하는 간단한 막대 차트(Bar Chart)를 만들어 봅시다.

```go
package main

import (
	"fmt"
	"image/color"
	"math/rand/v2"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/canvas"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

type barItem struct {
	label string
	value float64
	rect  *canvas.Rectangle
	valTx *canvas.Text
	lblTx *canvas.Text
}

type barChart struct {
	container *fyne.Container
	items     []*barItem
	maxValue  float64
	width     float32
	height    float32
	padLeft   float32
	padBottom float32
	padTop    float32
	anim      *fyne.Animation
}

func newBarChart(labels []string, initial []float64, width, height float32) *barChart {
	bc := &barChart{
		container: container.NewWithoutLayout(),
		maxValue:  100,
		width:     width,
		height:    height,
		padLeft:   40,
		padBottom: 34,
		padTop:    28,
	}

	// 배경과 축선
	bg := canvas.NewRectangle(color.NRGBA{R: 248, G: 250, B: 252, A: 255})
	bg.CornerRadius = 8
	bg.StrokeColor = color.NRGBA{R: 226, G: 232, B: 240, A: 255}
	bg.StrokeWidth = 1
	bg.Resize(fyne.NewSize(width, height))
	bc.container.Add(bg)

	// 가로 기준선 (0, 50, 100)
	plotH := height - bc.padTop - bc.padBottom
	for _, tick := range []float64{0, 50, 100} {
		y := bc.padTop + plotH*float32(1-tick/bc.maxValue)
		line := canvas.NewLine(color.NRGBA{R: 203, G: 213, B: 225, A: 255})
		line.Position1 = fyne.NewPos(bc.padLeft, y)
		line.Position2 = fyne.NewPos(width-16, y)
		line.StrokeWidth = 1
		bc.container.Add(line)

		t := canvas.NewText(fmt.Sprintf("%.0f", tick), color.NRGBA{R: 100, G: 116, B: 139, A: 255})
		t.TextSize = 11
		t.Alignment = fyne.TextAlignTrailing
		t.Move(fyne.NewPos(4, y-8))
		t.Resize(fyne.NewSize(bc.padLeft-10, 16))
		bc.container.Add(t)
	}

	palette := []color.Color{
		color.NRGBA{R: 59, G: 130, B: 246, A: 255},
		color.NRGBA{R: 16, G: 185, B: 129, A: 255},
		color.NRGBA{R: 245, G: 158, B: 11, A: 255},
		color.NRGBA{R: 239, G: 68, B: 68, A: 255},
		color.NRGBA{R: 139, G: 92, B: 246, A: 255},
	}

	for i, lbl := range labels {
		rect := canvas.NewRectangle(palette[i%len(palette)])
		rect.CornerRadius = 4

		valTx := canvas.NewText("", color.NRGBA{R: 30, G: 41, B: 59, A: 255})
		valTx.TextSize = 11
		valTx.TextStyle = fyne.TextStyle{Bold: true}
		valTx.Alignment = fyne.TextAlignCenter

		lblTx := canvas.NewText(lbl, color.NRGBA{R: 71, G: 85, B: 105, A: 255})
		lblTx.TextSize = 12
		lblTx.Alignment = fyne.TextAlignCenter

		item := &barItem{
			label: lbl,
			value: initial[i],
			rect:  rect,
			valTx: valTx,
			lblTx: lblTx,
		}
		bc.items = append(bc.items, item)
		bc.container.Add(rect)
		bc.container.Add(valTx)
		bc.container.Add(lblTx)
	}

	bc.drawBars(initial)
	return bc
}

func (bc *barChart) drawBars(values []float64) {
	n := float32(len(bc.items))
	plotW := bc.width - bc.padLeft - 16
	plotH := bc.height - bc.padTop - bc.padBottom
	slotW := plotW / n
	barW := slotW * 0.58
	baseY := bc.padTop + plotH

	for i, item := range bc.items {
		v := values[i]
		if v < 0 {
			v = 0
		}
		if v > bc.maxValue {
			v = bc.maxValue
		}
		barH := plotH * float32(v/bc.maxValue)
		x := bc.padLeft + float32(i)*slotW + (slotW-barW)/2
		y := baseY - barH

		item.rect.Move(fyne.NewPos(x, y))
		item.rect.Resize(fyne.NewSize(barW, barH))
		item.rect.Refresh()

		item.valTx.Text = fmt.Sprintf("%.0f", v)
		item.valTx.Move(fyne.NewPos(x-4, y-18))
		item.valTx.Resize(fyne.NewSize(barW+8, 16))
		item.valTx.Refresh()

		item.lblTx.Move(fyne.NewPos(bc.padLeft+float32(i)*slotW, baseY+8))
		item.lblTx.Resize(fyne.NewSize(slotW, 18))
		item.lblTx.Refresh()
	}
}

func (bc *barChart) updateAnimated(next []float64) {
	if bc.anim != nil {
		bc.anim.Stop()
	}
	start := make([]float64, len(bc.items))
	for i, it := range bc.items {
		start[i] = it.value
	}
	current := make([]float64, len(bc.items))

	bc.anim = fyne.NewAnimation(450*time.Millisecond, func(p float32) {
		for i := range start {
			current[i] = start[i] + (next[i]-start[i])*float64(p)
			bc.items[i].value = current[i]
		}
		bc.drawBars(current)
	})
	bc.anim.Curve = fyne.AnimationEaseOut
	bc.anim.Start()
}

func main() {
	a := app.New()
	w := a.NewWindow("Canvas 막대 차트")

	labels := []string{"Mon", "Tue", "Wed", "Thu", "Fri"}
	initVals := []float64{45, 72, 38, 86, 61}
	chart := newBarChart(labels, initVals, 460, 260)

	btn := widget.NewButton("랜덤 데이터 갱신", func() {
		next := make([]float64, len(labels))
		for i := range next {
			next[i] = float64(15 + rand.IntN(80))
		}
		chart.updateAnimated(next)
	})

	w.SetContent(container.NewBorder(nil, btn, nil, nil, chart.container))
	w.Resize(fyne.NewSize(480, 320))
	w.ShowAndRun()
}
```

이 코드는 단순한 정적 그래프를 넘어, 새 값이 들어올 때마다 이전 값(`start[i]`)에서 목표 값(`next[i]`)까지 선형 보간(linear interpolation)하며 `EaseOut` 곡선으로 부드럽게 움직이는 실용적인 차트 구조를 보여 줍니다.

---

## 6. 자주 하는 실수와 주의사항

1. **속성 변경 후 `Refresh()` 누락**
   `rect.FillColor = color.Black`만 실행하고 `rect.Refresh()`를 호출하지 않으면 화면은 여전히 이전 색상을 보여 줍니다. 특히 애니메이션 콜백 안에서 `Refresh()`를 빼먹으면 아무런 변화가 일어나지 않는 것처럼 보입니다.
2. **기존 애니메이션을 멈추지 않고 중첩 실행**
   버튼을 빠르게 연속 클릭하면 두 개 이상의 `Animation`이 같은 도형을 동시에 제어하며 깜빡이거나 튀는 현상이 생깁니다. 앞선 차트 예제처럼 새 애니메이션을 시작하기 전에 `if bc.anim != nil { bc.anim.Stop() }`으로 이전 애니메이션을 정리하세요.
3. **`container.NewWithoutLayout`의 반응형 한계**
   고정 좌표를 쓰는 `NewWithoutLayout`은 사용자가 창 크기를 늘이거나 줄여도 도형이 자동으로 재배치되지 않습니다. 창 크기에 맞춰 동적으로 반응하는 재사용 가능 그래픽 컴포넌트를 만들려면 **14장에서 배울 커스텀 위젯(`widget.BaseWidget` + `fyne.WidgetRenderer`)**으로 감싸야 합니다.

---

## 요약

- `canvas` 패키지는 `Rectangle`, `Circle`, `Line`, `Text`, `LinearGradient`, `RadialGradient`, `Raster` 등 저수준 2D 그래픽 프리미티브를 제공합니다.
- `canvas` 객체의 속성을 수정한 뒤에는 반드시 `Refresh()`를 호출해야 화면에 반영됩니다.
- Fyne의 2D 좌표계는 좌상단이 원점 `(0, 0)`이며, DPI 스케일이 자동 적용되는 논리 좌표를 사용합니다.
- 픽셀 단위 연산이 필요한 그래픽은 `canvas.NewRasterWithPixels`(간편함) 또는 `canvas.NewRaster`(고성능 `image.Image` 버퍼)를 사용합니다.
- 위치·크기·색상 애니메이션은 `canvas.NewPositionAnimation`, `canvas.NewSizeAnimation`, `canvas.NewColorRGBAAnimation`을, 범용 보간 애니메이션은 `fyne.NewAnimation`을 사용합니다.

---

## 연습문제

1. `canvas.Rectangle`, `canvas.Circle`, `canvas.Line`, `canvas.Text`만 사용해 현재 온도와 날씨 상태 텍스트를 보여 주는 미니 날씨 카드를 `container.NewWithoutLayout`으로 작성해 보세요.
2. `canvas.NewRasterWithPixels`를 이용해 가로·세로 각 8칸인 흑백 체커보드(체스판)를 그리는 프로그램을 작성하고, 버튼 클릭 시 색상이 반전되도록 만들어 보세요.
3. `canvas.NewColorRGBAAnimation`과 `fyne.AnimationRepeatForever`, `AutoReverse = true`를 조합해 부드럽게 숨 쉬듯 밝아졌다 어두워지는 원형 알림 표시등(펄스 효과)을 구현해 보세요.
4. 본문의 막대 차트 예제에 "모두 0으로 초기화" 버튼을 추가하고, `updateAnimated`를 호출해 모든 막대가 부드럽게 바닥으로 내려가는지 확인해 보세요.
5. 막대 차트의 `drawBars`를 수정해 값이 80 이상인 막대는 강조색(빨간색)으로, 나머지는 기본색(파란색)으로 자동 표시되도록 변경해 보세요.

---

📖 [◀ 이전: 12장. 테마(Theme)와 커스텀 스타일](ch12-테마와커스텀스타일.md) | [목차](00-목차.md) | [다음: 14장. 커스텀 위젯 작성하기 ▶](ch14-커스텀위젯작성하기.md)
