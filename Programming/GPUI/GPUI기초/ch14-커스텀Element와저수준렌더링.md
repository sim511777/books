# 14장. 커스텀 Element와 저수준 렌더링

📖 [◀ 이전: 13장. 비동기 작업과 백그라운드 실행](ch13-비동기작업과백그라운드실행.md) | [목차](00-목차.md) | [다음: 15장. 다중 창, 메뉴와 오버레이 ▶](ch15-다중창메뉴와오버레이.md)

---

지금까지 우리는 `div()`, `img()`, `svg()` 같은 고수준 엘리먼트를 조합해 대부분의 화면을 구성했습니다. 일반적인 폼, 목록, 대시보드 레이아웃이라면 이 조합만으로도 충분합니다. 하지만 실시간 주가 차트나 오디오 파형, 노드 그래프 에디터, 코드 에디터의 구문 강조 및 커서 렌더링, 2D 색상 피커처럼 픽셀 단위의 정밀한 드로잉과 커스텀 히트 테스트가 필요한 순간이 반드시 찾아옵니다.

GPUI의 가장 큰 매력 중 하나는 고수준 `div()`와 저수준 GPU 프리미티브가 **동일한 `Element` 트레이트 위에서 매끄럽게 공존**한다는 점입니다. 실제로 `div()` 역시 내부적으로는 `Element` 트레이트를 구현한 구조체에 불과합니다. 이 장에서는 간편한 `canvas()` 헬퍼부터 `Element` 트레이트의 3단계 프레임 파이프라인, 히트박스 기반 마우스 상호작용, `TextSystem` 직접 셰이핑, 그리고 GPU 친화적 성능 최적화 기법까지 깊이 있게 다룹니다.

## 14.1 언제 저수준 렌더링이 필요한가

무조건 커스텀 `Element`를 작성할 필요는 없습니다. 유지보수 비용과 표현력 사이의 균형을 잡기 위해 다음 기준으로 선택하는 것이 좋습니다.

| 요구사항 | 권장 접근 방식 | 이유 |
| :--- | :--- | :--- |
| 카드, 버튼, 툴바, 일반 레이아웃 | `div()` + `RenderOnce` | Flexbox/Grid, 호버 스타일, 이벤트 처리가 이미 완성되어 있음 |
| 차트, 스파크라인, 오디오 파형, 2D 캔버스 | `canvas(prepaint, paint)` | 레이아웃은 `Styled`에 맡기고 그리기와 간단한 계산에만 집중 가능 |
| 커스텀 자식 레이아웃, 정밀 히트박스, 코드 에디터 본문 | `impl Element` 직접 구현 | 레이아웃 요청, 히트박스 등록, 텍스트 셰이핑, 입력 이벤트를 완전 제어 |

특히 수천 개의 데이터 포인트를 `div()` 막대로 표현하면 Taffy 레이아웃 노드가 수천 개 생겨 프레임 시간이 급격히 늘어납니다. 이를 단일 `canvas`나 커스텀 `Element` 안에서 `paint_quad` / `paint_path`로 직접 그리면 레이아웃 노드는 단 1개로 줄어들고 120fps도 가볍게 유지할 수 있습니다.

## 14.2 `canvas()`로 빠르게 커스텀 2D 그래픽 그리기

자식 엘리먼트를 직접 배치할 필요 없이, 할당된 사각형 영역(`Bounds<Pixels>`) 안에 자유롭게 도형과 경로를 그리고 싶다면 `canvas(prepaint_fn, paint_fn)`이 가장 빠른 진입점입니다. `Canvas`는 `Styled` 트레이트를 구현하므로 `.w_full().h(px(220.0))`처럼 일반 `div()`와 똑같이 크기와 여백을 지정할 수 있습니다.

다음 예제는 실시간 데이터 배열을 받아 배경 격자, 채워진 영역, 꺾은선 그래프를 그리는 스파크라인 차트입니다.

```rust
use gpui::*;

struct LineChartView {
    samples: Vec<f32>, // 0.0 ~ 100.0 범위의 값
}

impl Render for LineChartView {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        let samples = self.samples.clone();

        div()
            .flex().flex_col().size_full().p_4().gap_3().bg(rgb(0x0f172a))
            .child(
                div().text_sm().font_weight(FontWeight::SEMIBOLD).text_color(rgb(0xe2e8f0))
                    .child("CPU 사용률 실시간 차트"),
            )
            .child(
                canvas(
                    // Phase 2 (prepaint): 확정된 bounds를 바탕으로 Path 기하 계산
                    move |bounds: Bounds<Pixels>, _window: &mut Window, _cx: &mut App| {
                        build_chart_path(bounds, &samples)
                    },
                    // Phase 3 (paint): GPU 프리미티브 드로우 콜 발행
                    move |bounds: Bounds<Pixels>, chart_path: Option<Path<Pixels>>, window: &mut Window, _cx: &mut App| {
                        // 1. 차트 배경 사각형
                        window.paint_quad(fill(bounds, rgb(0x1e293b)));

                        // 2. 수평 기준선 3개 (25%, 50%, 75%)
                        for step in 1..=3 {
                            let y = bounds.origin.y + bounds.size.height * (step as f32 / 4.0);
                            let line = Bounds::new(point(bounds.origin.x, y), size(bounds.size.width, px(1.0)));
                            window.paint_quad(fill(line, rgba(0x94a3b833)));
                        }

                        // 3. prepaint에서 계산해 둔 꺾은선 경로 페인팅
                        if let Some(path) = chart_path {
                            window.paint_path(path, rgb(0x38bdf8));
                        }
                    },
                )
                .w_full().h(px(200.0)).rounded_md(),
            )
    }
}

fn build_chart_path(bounds: Bounds<Pixels>, samples: &[f32]) -> Option<Path<Pixels>> {
    if samples.len() < 2 || bounds.size.width <= px(0.0) {
        return None;
    }

    let pad = px(12.0);
    let inner_w = (bounds.size.width - pad * 2.0).max(px(1.0));
    let inner_h = (bounds.size.height - pad * 2.0).max(px(1.0));
    let step_x = inner_w / (samples.len() - 1) as f32;

    let mut builder = PathBuilder::stroke(px(2.5));
    for (i, &val) in samples.iter().enumerate() {
        let clamped = val.clamp(0.0, 100.0) / 100.0;
        let x = bounds.origin.x + pad + step_x * i as f32;
        // 화면 좌표계는 위에서 아래로 y가 증가하므로 (1.0 - clamped) 적용
        let y = bounds.origin.y + pad + inner_h * (1.0 - clamped);
        let pt = point(x, y);

        if i == 0 {
            builder.move_to(pt);
        } else {
            builder.line_to(pt);
        }
    }

    builder.build().ok()
}
```

여기서 `canvas`가 클로저를 두 개(`prepaint_fn`, `paint_fn`)로 나누어 받는 이유에 주목해 보세요. `PathBuilder::build()`는 베지어·폴리곤 테셀레이션(삼각형 분할)을 수행하므로 레이아웃이 확정된 직후인 `prepaint` 단계에서 준비해 두고, `paint` 단계에서는 이미 만들어진 `Path<Pixels>`를 GPU 장면에 바로 제출하는 것이 정석입니다.

## 14.3 `Element` 트레이트의 3단계 생명주기 완전 해부

`canvas()`의 내부 구조이자 GPUI 모든 UI 요소의 근간인 `Element` 트레이트는 매 프레임마다 **3단계 파이프라인**을 순서대로 실행합니다.

![커스텀 Element 3단계 렌더링 파이프라인](images/ch14-element-pipeline.svg)

각 단계의 역할과 데이터 전달 방식은 다음과 같습니다.

1. **`request_layout` (1단계: 레이아웃 요청)**
   - 이 시점에는 아직 요소의 최종 픽셀 좌표(`Bounds<Pixels>`)가 정해지지 않았습니다.
   - `Style` 구조체(너비, 높이, 패딩, Flex 속성 등)를 구성하고, 자식이 있다면 자식의 `request_layout`을 먼저 호출해 얻은 `LayoutId` 목록을 모아 `window.request_layout(style, &child_ids, cx)`를 호출합니다.
   - 반환값 `(LayoutId, Self::RequestLayoutState)` 중 두 번째 값은 다음 단계(`prepaint`, `paint`)로 넘길 임시 상태입니다.
   - 1단계가 트리 전체에서 끝나면 GPUI가 **Taffy 레이아웃 엔진**을 한 번 실행해 모든 노드의 최종 `Bounds<Pixels>`를 일괄 계산합니다.

2. **`prepaint` (2단계: 페인팅 전 준비)**
   - 이제 Taffy가 계산한 정확한 `bounds: Bounds<Pixels>`를 전달받습니다.
   - 이 단계에서 **히트박스(`window.insert_hitbox`) 등록**, 텍스트 셰이핑(`shape_line`), 벡터 경로 계산, 자식 엘리먼트의 `prepaint` 호출을 수행합니다.
   - 왜 히트박스를 `paint`가 아니라 `prepaint`에서 등록할까요? 겹쳐 있는 형제·부모 요소 중 누가 마우스 이벤트를 가로챌지(occlusion)와 호버 상태를 `paint` 전에 확정해야, `paint` 단계에서 `hitbox.is_hovered(window)`를 정확히 판별해 호버 색상을 그릴 수 있기 때문입니다.
   - 반환값 `Self::PrepaintState`는 3단계 `paint`로 전달됩니다.

3. **`paint` (3단계: GPU 드로우 명령 발행 및 이벤트 연결)**
   - `window.paint_quad(...)`, `window.paint_path(...)`, `window.paint_shadows(...)`, `ShapedLine::paint(...)` 같은 메서드로 현재 프레임의 장면(`Scene`)에 프리미티브를 쌓습니다.
   - `window.on_mouse_event(...)`나 `window.on_key_event(...)`로 다음 프레임의 입력을 받을 리스너를 등록합니다.
   - `paint`가 끝나면 `Element` 인스턴스와 `RequestLayoutState`, `PrepaintState`는 모두 드롭됩니다. 영속 상태는 오직 `Entity<T>`에만 남습니다.

`Element` 트레이트의 기본 골격은 다음과 같습니다.

```rust
use gpui::*;

struct CustomBox {
    color: Hsla,
}

impl Element for CustomBox {
    type RequestLayoutState = ();
    type PrepaintState = Hitbox;

    fn id(&self) -> Option<ElementId> { None }
    fn source_location(&self) -> Option<&'static core::panic::Location<'static>> { None }

    fn request_layout(
        &mut self,
        _id: Option<&GlobalElementId>,
        _inspector_id: Option<&InspectorElementId>,
        window: &mut Window,
        cx: &mut App,
    ) -> (LayoutId, Self::RequestLayoutState) {
        let mut style = Style::default();
        style.size.width = px(160.0).into();
        style.size.height = px(48.0).into();
        (window.request_layout(style, [], cx), ())
    }

    fn prepaint(
        &mut self,
        _id: Option<&GlobalElementId>,
        _inspector_id: Option<&InspectorElementId>,
        bounds: Bounds<Pixels>,
        _request_layout: &mut Self::RequestLayoutState,
        window: &mut Window,
        _cx: &mut App,
    ) -> Self::PrepaintState {
        window.insert_hitbox(bounds, HitboxBehavior::Normal)
    }

    fn paint(
        &mut self,
        _id: Option<&GlobalElementId>,
        _inspector_id: Option<&InspectorElementId>,
        bounds: Bounds<Pixels>,
        _request_layout: &mut Self::RequestLayoutState,
        hitbox: &mut Self::PrepaintState,
        window: &mut Window,
        _cx: &mut App,
    ) {
        let bg = if hitbox.is_hovered(window) { self.color.opacity(0.85) } else { self.color };
        window.paint_quad(PaintQuad {
            bounds,
            corner_radii: Corners::all(px(8.0)),
            background: bg.into(),
            border_widths: Edges::all(px(1.5)),
            border_color: rgba(0xffffff44).into(),
            border_style: BorderStyle::Solid,
        });
    }
}

impl IntoElement for CustomBox {
    type Element = Self;
    fn into_element(self) -> Self::Element { self }
}
```

> **참고**: `Element`를 `div().child(CustomBox { ... })`처럼 다른 요소의 자식으로 넣으려면 반드시 `IntoElement`도 함께 구현해야 합니다. `RenderOnce`에서는 `#[derive(IntoElement)]`를 썼지만, 저수준 `Element`에서는 위처럼 `type Element = Self;`로 3줄 구현하면 바로 사용할 수 있습니다.

## 14.4 히트박스와 마우스 이벤트로 커스텀 슬라이더 구현하기

이제 `Element`의 3단계 파이프라인을 실전에 적용해 클릭과 드래그로 0.0~1.0 값을 조절하는 **커스텀 슬라이더**를 만들어 보겠습니다. 상태(`value`, `dragging`)는 `Entity<SliderState>`에 보관하고, `SliderElement`는 매 프레임 상태를 읽어 그린 뒤 마우스 이벤트를 다시 엔티티로 전달합니다.

```rust
use gpui::*;

struct SliderState {
    value: f32,    // 0.0 ~ 1.0
    dragging: bool,
}

impl SliderState {
    fn set_from_x(&mut self, x: Pixels, bounds: Bounds<Pixels>, cx: &mut Context<Self>) {
        if bounds.size.width <= px(0.0) {
            return;
        }
        let ratio = ((x - bounds.origin.x) / bounds.size.width).clamp(0.0, 1.0);
        if (self.value - ratio).abs() > f32::EPSILON {
            self.value = ratio;
            cx.notify();
        }
    }
}

struct SliderElement {
    state: Entity<SliderState>,
}

impl Element for SliderElement {
    type RequestLayoutState = ();
    type PrepaintState = Hitbox;

    fn id(&self) -> Option<ElementId> { None }
    fn source_location(&self) -> Option<&'static core::panic::Location<'static>> { None }

    fn request_layout(
        &mut self, _id: Option<&GlobalElementId>, _insp: Option<&InspectorElementId>,
        window: &mut Window, cx: &mut App,
    ) -> (LayoutId, Self::RequestLayoutState) {
        let mut style = Style::default();
        style.size.width = relative(1.0).into();
        style.size.height = px(28.0).into();
        (window.request_layout(style, [], cx), ())
    }

    fn prepaint(
        &mut self, _id: Option<&GlobalElementId>, _insp: Option<&InspectorElementId>,
        bounds: Bounds<Pixels>, _layout: &mut Self::RequestLayoutState,
        window: &mut Window, _cx: &mut App,
    ) -> Self::PrepaintState {
        window.insert_hitbox(bounds, HitboxBehavior::Normal)
    }

    fn paint(
        &mut self, _id: Option<&GlobalElementId>, _insp: Option<&InspectorElementId>,
        bounds: Bounds<Pixels>, _layout: &mut Self::RequestLayoutState,
        hitbox: &mut Self::PrepaintState, window: &mut Window, cx: &mut App,
    ) {
        let value = self.state.read(cx).value;
        let hovered = hitbox.is_hovered(window);
        window.set_cursor_style(CursorStyle::PointingHand, hitbox);

        // 1. 트랙과 채워진 진행 막대 그리기
        let track_h = px(6.0);
        let track_y = bounds.origin.y + (bounds.size.height - track_h) / 2.0;
        let fill_w = bounds.size.width * value;
        window.paint_quad(fill(Bounds::new(point(bounds.origin.x, track_y), size(bounds.size.width, track_h)), rgb(0x334155)));
        window.paint_quad(fill(Bounds::new(point(bounds.origin.x, track_y), size(fill_w, track_h)), rgb(0x38bdf8)));

        // 2. 원형 노브(Thumb) 그리기
        let thumb_d = if hovered { px(18.0) } else { px(16.0) };
        let thumb_pos = point(bounds.origin.x + fill_w - thumb_d / 2.0, bounds.origin.y + (bounds.size.height - thumb_d) / 2.0);
        window.paint_quad(PaintQuad {
            bounds: Bounds::new(thumb_pos, size(thumb_d, thumb_d)),
            corner_radii: Corners::all(thumb_d / 2.0),
            background: rgb(0xf8fafc).into(),
            border_widths: Edges::all(px(2.0)),
            border_color: rgb(0x0284c7).into(),
            border_style: BorderStyle::Solid,
        });

        // 3. 마우스 다운: 드래그 시작 및 즉시 값 반영
        let (state_down, hitbox_down) = (self.state.clone(), hitbox.clone());
        window.on_mouse_event(move |event: &MouseDownEvent, phase, window, cx| {
            if phase == DispatchPhase::Bubble && event.button == MouseButton::Left && hitbox_down.is_hovered(window) {
                state_down.update(cx, |s, cx| { s.dragging = true; s.set_from_x(event.position.x, bounds, cx); });
            }
        });

        // 4. 마우스 이동: 드래그 중이면 히트박스 밖으로 나가도 계속 추적
        let state_move = self.state.clone();
        window.on_mouse_event(move |event: &MouseMoveEvent, phase, _window, cx| {
            if phase == DispatchPhase::Bubble && state_move.read(cx).dragging {
                state_move.update(cx, |s, cx| s.set_from_x(event.position.x, bounds, cx));
            }
        });

        // 5. 마우스 업: 드래그 종료
        let state_up = self.state.clone();
        window.on_mouse_event(move |_event: &MouseUpEvent, phase, _window, cx| {
            if phase == DispatchPhase::Bubble && state_up.read(cx).dragging {
                state_up.update(cx, |s, cx| { s.dragging = false; cx.notify(); });
            }
        });
    }
}

impl IntoElement for SliderElement {
    type Element = Self;
    fn into_element(self) -> Self::Element { self }
}
```

`MouseMoveEvent`와 `MouseUpEvent`에서 `hitbox.is_hovered(window)`를 검사하지 않은 이유를 생각해 보세요. 사용자가 슬라이더 노브를 누른 채 마우스를 슬라이더 바깥 위아래로 끌고 가더라도 드래그가 끊기지 않고 매끄럽게 추적되어야 자연스럽기 때문입니다. `HitboxBehavior::Normal` 대신 다른 아래 요소로의 이벤트 전달을 완전히 막고 싶다면 `HitboxBehavior::BlockMouse`를 사용할 수 있습니다.

## 14.5 `TextSystem`으로 직접 텍스트 셰이핑과 페인팅하기

차트의 축 라벨, 코드 에디터의 줄 번호와 구문 강조, 커스텀 캔버스 주석처럼 정확한 픽셀 좌표에 텍스트를 직접 그려야 할 때는 `window.text_system()`을 사용합니다.

GPUI의 텍스트 렌더링은 두 단계로 나뉩니다.

1. **셰이핑 (`prepaint` 단계)**: `window.text_system().shape_line(text, font_size, &runs, None)`을 호출해 유니코드 문자열을 글리프 위치 정보와 너비를 담은 `ShapedLine`으로 변환합니다. `TextRun` 배열을 여러 개 넘기면 한 줄 안에서도 구간별로 서로 다른 색상, 굵기, 밑줄(예: 문법 강조)을 적용할 수 있습니다.
2. **페인팅 (`paint` 단계)**: `shaped_line.paint(origin, line_height, window, cx)`를 호출해 GPU 글리프 아틀라스에서 해당 문자들을 화면에 찍습니다.

```rust
use gpui::*;

struct AxisLabelElement {
    text: SharedString,
}

impl Element for AxisLabelElement {
    type RequestLayoutState = ();
    type PrepaintState = ShapedLine;

    fn id(&self) -> Option<ElementId> { None }
    fn source_location(&self) -> Option<&'static core::panic::Location<'static>> { None }

    fn request_layout(
        &mut self, _id: Option<&GlobalElementId>, _insp: Option<&InspectorElementId>,
        window: &mut Window, cx: &mut App,
    ) -> (LayoutId, Self::RequestLayoutState) {
        let mut style = Style::default();
        style.size.width = px(180.0).into();
        style.size.height = px(24.0).into();
        (window.request_layout(style, [], cx), ())
    }

    fn prepaint(
        &mut self, _id: Option<&GlobalElementId>, _insp: Option<&InspectorElementId>,
        _bounds: Bounds<Pixels>, _layout: &mut Self::RequestLayoutState,
        window: &mut Window, _cx: &mut App,
    ) -> Self::PrepaintState {
        let text_style = window.text_style();
        let run = TextRun {
            len: self.text.len(), // 반드시 UTF-8 바이트 길이!
            font: text_style.font(),
            color: rgb(0xe2e8f0).into(),
            background_color: None,
            underline: None,
            strikethrough: None,
        };
        window.text_system().shape_line(self.text.clone(), px(13.0), &[run], None)
    }

    fn paint(
        &mut self, _id: Option<&GlobalElementId>, _insp: Option<&InspectorElementId>,
        bounds: Bounds<Pixels>, _layout: &mut Self::RequestLayoutState,
        shaped_line: &mut Self::PrepaintState, window: &mut Window, cx: &mut App,
    ) {
        // 오른쪽 정렬 계산: ShapedLine이 제공하는 실제 픽셀 너비(width) 활용
        let x = bounds.origin.x + (bounds.size.width - shaped_line.width).max(px(0.0));
        let _ = shaped_line.paint(point(x, bounds.origin.y + px(3.0)), px(18.0), window, cx);
    }
}

impl IntoElement for AxisLabelElement {
    type Element = Self;
    fn into_element(self) -> Self::Element { self }
}
```

> **주의**: `TextRun::len`은 문자 수(`chars().count()`)가 아니라 **UTF-8 바이트 길이(`str::len()`)**입니다. 한글 한 글자는 UTF-8에서 3바이트이므로 여러 구간으로 `TextRun`을 나눌 때 각 구간의 `len` 합이 전체 `text.len()`과 정확히 일치하고 문자 경계에 맞도록 주의해야 합니다.

`ShapedLine`은 `x_for_index(byte_idx)`와 `closest_index_for_x(x)` 같은 메서드도 제공합니다. 커스텀 텍스트 입력기나 코드 에디터를 만들 때 마우스 클릭 좌표에서 커서 인덱스(바이트 오프셋)를 역산하는 핵심 도구가 바로 이 메서드들입니다.

## 14.6 성능 고려사항: 프레임당 할당 최소화와 GPU 배칭

저수준 `Element`를 작성하는 주된 이유가 고성능이라면, 다음 원칙을 습관화해야 합니다.

1. **프레임마다 거대한 데이터를 복제하지 마세요**: `render()`나 `paint()` 안에서 수만 개 포인트를 가진 `Vec<f32>`를 매번 `.clone()`하면 메모리 대역폭이 낭비됩니다. 불변 데이터는 `Arc<Vec<f32>>`로 공유하거나, `Entity<T>`를 넘겨 `prepaint`/`paint` 안에서 `.read(cx)`로 빌려 쓰세요.
2. **화면 밖 프리미티브는 컬링(Culling)하세요**: 차트나 타임라인에 100,000개의 데이터 포인트가 있더라도 현재 `bounds`에 보이는 구간만 슬라이싱해 `PathBuilder`나 `paint_quad`에 넘기세요.
3. **클리핑과 레이어 전환을 최소화하세요**: GPUI 렌더러는 같은 종류의 프리미티브(예: 연속된 `paint_quad` 호출들)를 하나의 GPU 인스턴스 버퍼로 묶어 **배칭(batching)**합니다. 불필요하게 `window.with_content_mask(...)`를 수백 번 중첩하거나 `paint_quad`와 `paint_path`를 무작위로 번갈아 호출하기보다, 배경 사각형들 → 경로들 → 텍스트 순서로 모아 그리면 GPU 드로우 콜 횟수를 크게 줄일 수 있습니다.
4. **텍스트 셰이핑 캐시 활용**: `TextSystem::shape_line`은 내부적으로 글리프와 라인 캐시를 갖추고 있지만, 전혀 변하지 않는 정적 텍스트를 매 프레임 수천 줄씩 새로 셰이핑하는 것은 여전히 CPU 비용이 듭니다. 화면에 보이는 줄만 `shape_line`으로 처리하세요.

## 요약

- 일반 UI는 `div()`로, 단순 커스텀 2D 그래픽은 `canvas(prepaint, paint)`로, 정밀한 레이아웃·히트박스·텍스트 제어가 필요할 때는 `Element` 트레이트를 직접 구현합니다.
- `Element`는 매 프레임 **`request_layout` → (Taffy 계산) → `prepaint` → `paint`**의 3단계 파이프라인을 거치며, `RequestLayoutState`와 `PrepaintState`로 단계 간 데이터를 타입 안전하게 전달합니다.
- `prepaint`에서 `window.insert_hitbox(bounds, ...)`로 히트박스를 등록해야 `paint` 단계에서 `hitbox.is_hovered(window)` 판별과 `window.on_mouse_event(...)` 연결이 정확히 동작합니다.
- `window.text_system().shape_line(...)`과 `ShapedLine::paint(...)`를 사용하면 픽셀 정밀도의 텍스트 배치, 구문 강조(`TextRun`), 마우스-커서 위치 변환까지 직접 구현할 수 있습니다.
- 고성능 저수준 렌더링을 위해서는 `Arc` 공유나 `Entity::read`로 복제를 피하고, 화면 밖 데이터를 컬링하며, 같은 종류의 프리미티브끼리 모아 GPU 배칭 효율을 높입니다.

## 연습문제

1. `Element`의 3단계 생명주기에서 왜 히트박스 등록(`window.insert_hitbox`)을 `request_layout`이나 `paint`가 아닌 `prepaint`에서 수행해야 하는지 설명해 보세요.
2. 14.2절의 `LineChartView`를 확장해, 꺾은선 아래쪽을 반투명 색상(`rgba(0x38bdf833)`)으로 채우는 **영역 차트(Area Chart)**를 `PathBuilder::fill()`을 사용해 추가해 보세요.
3. 14.4절의 `SliderElement`를 2차원 평면으로 확장해, X축으로 채도(Saturation), Y축으로 명도(Lightness)를 조절하는 **2D 색상 피커 `Element`**를 구현해 보세요.
4. 14.5절의 `AxisLabelElement`를 수정하여 `"ERROR: 연결 실패"` 같은 문자열에서 `"ERROR:"` 부분만 빨간색 굵은 글씨로, 나머지 부분은 흰색 일반 글씨로 출력하도록 두 개의 `TextRun`을 구성해 보세요.
5. `canvas()`로 100개의 수직 막대 그래프를 그리되, 마우스를 올린 막대만 밝은 색으로 강조하고 상단에 해당 막대의 수치를 `ShapedLine`으로 표시하는 인터랙티브 차트를 만들어 보세요.

---

📖 [◀ 이전: 13장. 비동기 작업과 백그라운드 실행](ch13-비동기작업과백그라운드실행.md) | [목차](00-목차.md) | [다음: 15장. 다중 창, 메뉴와 오버레이 ▶](ch15-다중창메뉴와오버레이.md)
