# 11장. Painter를 이용한 커스텀 2D 드로잉

📖 [◀ 이전: 10장. 이미지와 텍스처 로딩](ch10-이미지와텍스처.md) | [목차](00-목차.md) | [다음: 12장. egui_plot으로 실시간 차트 그리기 ▶](ch12-egui_plot실시간차트.md)

---

기본 제공되는 버튼, 슬라이더, 프로그레스 바만으로도 많은 애플리케이션을 만들 수 있지만, 아날로그 계기판(게이지), 노드 그래프 편집기, 미니맵, 스케치 캔버스처럼 **독자적인 시각 표현과 상호작용**이 필요한 순간이 반드시 찾아옵니다.

이때 사용하는 도구가 `egui::Painter`입니다. `Painter`는 사각형, 원, 선분, 화살표, 베지어 곡선, 텍스트 같은 2D 벡터 도형을 `epaint`의 정점(vertex) 메시로 즉시 변환해 그려 줍니다. 이번 장에서는 `Painter`의 좌표계와 클리핑 원리부터 커스텀 게이지 위젯과 인터랙티브 자유 곡선 그림판 제작까지 실습해 봅니다.

---

## 11.1 egui 좌표계와 공간 할당

`egui`의 화면 좌표계는 **왼쪽 위 모서리가 원점 `(0.0, 0.0)`** 이며, 오른쪽으로 갈수록 `x`가 증가하고 아래로 갈수록 `y`가 증가합니다. 단위는 HiDPI 배율이 자동 반영되는 논리 포인트(point)입니다.

커스텀 드로잉을 시작할 때는 먼저 레이아웃 엔진에서 그릴 영역(`Rect`)을 예약하고, 마우스 상호작용(`Sense`)을 등록해야 합니다. 가장 자주 쓰는 메서드는 `ui.allocate_painter`입니다.

```rust
use eframe::egui::{self, Color32, Sense, Stroke, StrokeKind, vec2};

fn draw_canvas_box(ui: &mut egui::Ui) {
    // 1. 원하는 크기와 상호작용(Sense)을 지정해 영역과 Painter를 동시에 확보합니다.
    // 반환된 painter는 자동으로 해당 rect에 클리핑(clip)되어 있습니다.
    let (response, painter) = ui.allocate_painter(vec2(300.0, 180.0), Sense::click_and_drag());
    let rect = response.rect;

    // 2. 배경과 테두리 그리기
    painter.rect_filled(rect, 8.0, Color32::from_rgb(24, 28, 36));
    painter.rect_stroke(
        rect,
        8.0,
        Stroke::new(1.5, Color32::from_rgb(99, 102, 241)),
        StrokeKind::Inside,
    );

    // 3. 마우스 포인터가 영역 위에 있으면 현재 좌표에 원을 그리기
    if let Some(pos) = response.hover_pos() {
        painter.circle_filled(pos, 6.0, Color32::from_rgb(250, 204, 21));
    }
}
```

### 좌표계 변환: `RectTransform`

차트나 지도처럼 **데이터 좌표계(또는 정규화 좌표 `0.0..=1.0`)** 와 **화면 픽셀 좌표계(`rect`)** 를 오가야 할 때는 `egui::emath::RectTransform`을 쓰면 변환식이 훨씬 깔끔하고 버그가 줄어듭니다.

```rust
use eframe::egui::{Rect, emath::RectTransform, pos2};

fn map_to_screen(screen_rect: Rect, data_x: f32, data_y: f32) -> eframe::egui::Pos2 {
    // 데이터 영역: x는 0..100, y는 0..100 (아래가 0, 위가 100이 되도록 y축을 뒤집음)
    let from = Rect::from_min_max(pos2(0.0, 100.0), pos2(100.0, 0.0));
    let to_screen = RectTransform::from_to(from, screen_rect);
    to_screen * pos2(data_x, data_y)
}
```

> **참고**: `ui.allocate_painter` 대신 `let (rect, response) = ui.allocate_exact_size(...)`와 `ui.painter_at(rect)`를 조합해도 동일한 결과를 얻을 수 있습니다. `ui.painter()`는 클리핑 범위가 부모 `Ui` 전체로 넓으므로, 그리기 내용이 다른 위젯을 덮어쓰지 않도록 항상 `allocate_painter`나 `painter_at`을 사용하는 습관을 들이세요.

---

## 11.2 Painter 기본 도형 메서드

`Painter`는 자주 쓰는 도형에 대해 편리한 헬퍼 메서드를 제공하며, 더 복잡한 벡터 도형은 `epaint::Shape`를 직접 생성해 `painter.add(shape)`로 추가합니다.

| 메서드 / 타입 | 용도 |
| --- | --- |
| `rect_filled(rect, corner_radius, fill)` | 채워진 사각형(모서리 둥글기 지원) |
| `rect_stroke(rect, corner_radius, stroke, kind)` | 테두리만 있는 사각형 |
| `circle_filled(center, radius, fill)` | 채워진 원 |
| `circle_stroke(center, radius, stroke)` | 원 테두리 |
| `line_segment([p1, p2], stroke)` | 두 점을 잇는 직선 |
| `arrow(origin, vec, stroke)` | 시작점에서 방향 벡터 `vec`만큼의 화살표 |
| `text(pos, anchor, text, font_id, color)` | 지정 좌표와 정렬 기준(`Align2`)에 텍스트 출력 |
| `add(Shape::line(points, stroke))` | 여러 점을 연결한 폴리라인(꺾은선) |
| `add(Shape::convex_polygon(points, fill, stroke))` | 볼록 다각형 채우기 및 테두리 |
| `add(CubicBezierShape::from_points_stroke(...))` | 3차 베지어 곡선 |

> **참고**: `egui 0.31`부터 `rect_stroke`와 `Shape::rect_stroke`의 마지막 인자로 `StrokeKind`(`Inside`, `Middle`, `Outside`)를 명시합니다. 테두리가 위젯 경계를 벗어나지 않게 하려면 `StrokeKind::Inside`를 선택하세요.

---

## 11.3 레이어(LayerId)와 그리기 순서

일반적으로 도형은 호출된 순서대로 위에 덧그려집니다. 하지만 드래그 중인 객체나 십자선(crosshair), 커스텀 오버레이처럼 **다른 패널이나 위젯 위에 반드시 떠 있어야 하는 그림**이라면 `LayerId`를 지정해 별도 레이어의 `Painter`를 가져옵니다.

`egui`의 레이어 순서는 `Order` 열거형으로 관리됩니다(아래로 갈수록 앞쪽에 렌더링됨).

1. `Order::Background` — 배경 장식
2. `Order::Middle` — 일반 패널, 창, 위젯
3. `Order::Foreground` — 팝업, 드래그 프리뷰, 강조 오버레이
4. `Order::Tooltip` — 툴팁
5. `Order::Debug` — 디버그 시각화

```rust
use eframe::egui::{self, Color32, Id, LayerId, Order, Stroke, pos2};

fn draw_foreground_crosshair(ctx: &egui::Context) {
    if let Some(pointer) = ctx.pointer_hover_pos() {
        let screen = ctx.screen_rect();
        let layer = LayerId::new(Order::Foreground, Id::new("global_crosshair"));
        let painter = ctx.layer_painter(layer);
        let stroke = Stroke::new(1.0, Color32::from_rgba_unmultiplied(255, 255, 255, 80));

        painter.line_segment([pos2(pointer.x, screen.top()), pos2(pointer.x, screen.bottom())], stroke);
        painter.line_segment([pos2(screen.left(), pointer.y), pos2(screen.right(), pointer.y)], stroke);
    }
}
```

---

## 11.4 실습 1: 커스텀 아날로그 게이지 위젯 만들기

CPU 사용률이나 속도계를 표현할 때 유용한 원형 아날로그 게이지 위젯을 함수로 분리해 만들어 보겠습니다. 삼각함수(`cos`, `sin`)로 원호 점들을 계산하고 `Shape::line`으로 눈금과 배경 호를 그린 뒤, 값에 따라 회전하는 바늘(needle)을 그립니다.

```rust
use eframe::egui::{self, Align2, Color32, FontId, Pos2, Sense, Shape, Stroke, pos2, vec2};
use std::f32::consts::PI;

/// 0.0..=100.0 범위의 값을 아날로그 게이지로 그립니다.
fn analog_gauge(ui: &mut egui::Ui, value: f32, label: &str) -> egui::Response {
    let desired_size = vec2(200.0, 200.0);
    let (response, painter) = ui.allocate_painter(desired_size, Sense::hover());
    let rect = response.rect;
    let center = rect.center() + vec2(0.0, 10.0);
    let radius = rect.width().min(rect.height()) * 0.38;

    let value = value.clamp(0.0, 100.0);
    // 시작 각도: 왼쪽 아래(135도), 끝 각도: 오른쪽 아래(405도) → 총 270도 회전
    let start_angle = 135.0_f32.to_radians();
    let end_angle = 405.0_f32.to_radians();
    let sweep = end_angle - start_angle;

    // 1. 배경 원판
    painter.circle_filled(center, radius + 16.0, Color32::from_rgb(28, 32, 42));
    painter.circle_stroke(center, radius + 16.0, Stroke::new(1.5, Color32::from_gray(70)));

    // 2. 배경 트랙 원호
    let track_points: Vec<Pos2> = (0..=60)
        .map(|i| {
            let t = i as f32 / 60.0;
            let angle = start_angle + sweep * t;
            pos2(center.x + radius * angle.cos(), center.y + radius * angle.sin())
        })
        .collect();
    painter.add(Shape::line(track_points, Stroke::new(10.0, Color32::from_gray(55))));

    // 3. 위험 구간(80% ~ 100%) 강조 원호
    let danger_points: Vec<Pos2> = (0..=16)
        .map(|i| {
            let t = 0.8 + 0.2 * (i as f32 / 16.0);
            let angle = start_angle + sweep * t;
            pos2(center.x + radius * angle.cos(), center.y + radius * angle.sin())
        })
        .collect();
    painter.add(Shape::line(danger_points, Stroke::new(10.0, Color32::from_rgb(239, 68, 68))));

    // 4. 현재 값 원호
    let ratio = value / 100.0;
    let active_color = if value >= 80.0 {
        Color32::from_rgb(248, 113, 113)
    } else {
        Color32::from_rgb(56, 189, 248)
    };
    let steps = (ratio * 60.0).ceil().max(1.0) as usize;
    let active_points: Vec<Pos2> = (0..=steps)
        .map(|i| {
            let t = ratio * (i as f32 / steps as f32);
            let angle = start_angle + sweep * t;
            pos2(center.x + radius * angle.cos(), center.y + radius * angle.sin())
        })
        .collect();
    painter.add(Shape::line(active_points, Stroke::new(6.0, active_color)));

    // 5. 눈금(11개)
    for i in 0..=10 {
        let t = i as f32 / 10.0;
        let angle = start_angle + sweep * t;
        let inner = radius - 14.0;
        let outer = radius - 6.0;
        let p1 = pos2(center.x + inner * angle.cos(), center.y + inner * angle.sin());
        let p2 = pos2(center.x + outer * angle.cos(), center.y + outer * angle.sin());
        let width = if i % 2 == 0 { 2.0 } else { 1.0 };
        painter.line_segment([p1, p2], Stroke::new(width, Color32::from_gray(180)));
    }

    // 6. 바늘(needle)과 중심 축
    let needle_angle = start_angle + sweep * ratio;
    let tip = pos2(
        center.x + (radius - 10.0) * needle_angle.cos(),
        center.y + (radius - 10.0) * needle_angle.sin(),
    );
    let tail = pos2(
        center.x + 12.0 * (needle_angle + PI).cos(),
        center.y + 12.0 * (needle_angle + PI).sin(),
    );
    painter.line_segment([tail, tip], Stroke::new(3.0, Color32::WHITE));
    painter.circle_filled(center, 6.0, Color32::from_rgb(226, 232, 240));

    // 7. 수치와 라벨 텍스트
    painter.text(
        center + vec2(0.0, 34.0),
        Align2::CENTER_CENTER,
        format!("{value:.1}%"),
        FontId::proportional(20.0),
        Color32::WHITE,
    );
    painter.text(
        center + vec2(0.0, 56.0),
        Align2::CENTER_CENTER,
        label,
        FontId::proportional(13.0),
        Color32::from_gray(170),
    );

    response
}
```

이 함수는 어떤 `ui` 컨테이너에서도 `analog_gauge(ui, self.cpu_usage, "CPU 사용률");` 한 줄로 호출할 수 있는 완전한 재사용 위젯이 됩니다.

---

## 11.5 실습 2: 인터랙티브 자유 곡선 그림판

이번에는 사용자의 드래그 입력을 받아 캔버스에 자유 곡선을 그리고, 색상·굵기 변경, 실행 취소(Undo), 전체 지우기를 지원하는 미니 그림판을 만들어 봅시다.

```rust
use eframe::egui::{self, Color32, Pos2, Rect, Sense, Shape, Stroke, StrokeKind, vec2};

fn main() -> eframe::Result {
    let options = eframe::NativeOptions::default();
    eframe::run_native(
        "Painter 자유 곡선 그림판",
        options,
        Box::new(|_cc| Ok(Box::new(PaintApp::default()))),
    )
}

struct PaintStroke {
    color: Color32,
    width: f32,
    points: Vec<Pos2>,
}

struct PaintApp {
    strokes: Vec<PaintStroke>,
    current_color: Color32,
    current_width: f32,
}

impl Default for PaintApp {
    fn default() -> Self {
        Self {
            strokes: Vec::new(),
            current_color: Color32::from_rgb(56, 189, 248),
            current_width: 3.5,
        }
    }
}

impl eframe::App for PaintApp {
    fn update(&mut self, ctx: &egui::Context, _frame: &mut eframe::Frame) {
        egui::TopBottomPanel::top("toolbar").show(ctx, |ui| {
            ui.horizontal(|ui| {
                ui.label("색상:");
                ui.color_edit_button_srgba(&mut self.current_color);
                ui.separator();
                ui.label("굵기:");
                ui.add(egui::Slider::new(&mut self.current_width, 1.0..=16.0));
                ui.separator();
                if ui.button("실행 취소").clicked() {
                    self.strokes.pop();
                }
                if ui.button("모두 지우기").clicked() {
                    self.strokes.clear();
                }
            });
        });

        egui::CentralPanel::default().show(ctx, |ui| {
            let desired_size = ui.available_size();
            let (response, painter) = ui.allocate_painter(desired_size, Sense::drag());
            let rect = response.rect;

            // 배경과 테두리
            painter.rect_filled(rect, 6.0, Color32::from_rgb(18, 22, 28));
            painter.rect_stroke(rect, 6.0, Stroke::new(1.0, Color32::from_gray(70)), StrokeKind::Inside);

            // 캔버스 좌상단 기준의 상대 좌표로 변환해 저장하면 창 크기를 바꿔도 위치가 유지됩니다.
            let to_canvas = |p: Pos2| p - rect.min;
            let to_screen = |offset: egui::Vec2| rect.min + offset;

            if response.drag_started() {
                if let Some(pos) = response.interact_pointer_pos() {
                    let local = to_canvas(pos).to_pos2();
                    self.strokes.push(PaintStroke {
                        color: self.current_color,
                        width: self.current_width,
                        points: vec![local],
                    });
                }
            } else if response.dragged() {
                if let (Some(pos), Some(stroke)) =
                    (response.interact_pointer_pos(), self.strokes.last_mut())
                {
                    let local = to_canvas(pos).to_pos2();
                    // 너무 가까운 중복 포인트는 생략해 메모리를 절약합니다.
                    let should_push = stroke
                        .points
                        .last()
                        .map_or(true, |last| last.distance(local) > 1.5);
                    if should_push && rect.contains(pos) {
                        stroke.points.push(local);
                    }
                }
            }

            // 저장된 모든 선 그리기
            let shapes: Vec<Shape> = self
                .strokes
                .iter()
                .filter(|s| s.points.len() >= 2)
                .map(|s| {
                    let pts: Vec<Pos2> = s
                        .points
                        .iter()
                        .map(|p| to_screen(p.to_vec2()))
                        .collect();
                    Shape::line(pts, Stroke::new(s.width, s.color))
                })
                .collect();

            painter.extend(shapes);
        });
    }
}
```

포인트 좌표를 화면 절대 좌표 대신 `rect.min` 기준의 **상대 좌표**로 저장한 덕분에, 창 크기를 조절해도 그림이 캔버스의 왼쪽 위 모서리를 기준으로 제자리를 유지합니다.

---

## 11.6 성능과 안티앨리어싱 팁

- **배치 추가(`painter.extend`)**: 수백~수천 개의 도형을 그릴 때는 매번 `painter.add(...)`를 호출하는 것보다 `Vec<Shape>`에 모아 `painter.extend(shapes)`로 한 번에 넘기는 편이 깔끔하고 효율적입니다.
- **선명한 1px 격자선**: 두께 `1.0`의 가로·세로 직선이 픽셀 경계 사이에 걸리면 흐릿하게 번질 수 있습니다. 좌표를 `x.floor() + 0.5`처럼 반 픽셀 정렬하면 또렷하게 렌더링됩니다.
- **화면 밖 도형 컬링(culling)**: 캔버스가 크고 객체가 많다면 `painter.clip_rect().intersects(item_rect)`로 현재 보이는 영역 안에 들어오는 도형만 그려 CPU·GPU 부하를 줄이세요.
- **불필요한 리페인트 피하기**: 정적 다이어그램을 그릴 때는 `ctx.request_repaint()`를 호출하지 마세요. `egui`는 마우스 이동이나 상태 변경이 있을 때만 프레임을 다시 그립니다.

---

## 요약

- `ui.allocate_painter(size, sense)`로 레이아웃 공간 예약, 마우스 입력 감지, 클리핑이 적용된 `Painter` 확보를 한 번에 처리할 수 있습니다.
- 데이터 좌표계와 화면 좌표계 변환에는 `RectTransform`을, 복잡한 도형에는 `Shape::line`, `Shape::convex_polygon`, `CubicBezierShape` 등을 활용합니다.
- 다른 위젯 위에 떠 있어야 하는 오버레이나 십자선은 `ctx.layer_painter(LayerId::new(Order::Foreground, ...))`로 그립니다.
- 커스텀 그림판처럼 좌표를 저장할 때는 화면 절대 좌표 대신 `rect.min` 기준의 상대 좌표를 사용하면 리사이즈에도 안전합니다.
- 대량 도형은 `painter.extend(shapes)`와 클리핑 영역 컬링으로 최적화할 수 있습니다.

## 연습문제

1. 11.4절의 `analog_gauge` 함수를 앱에 연결해 `Slider`로 값을 조절할 수 있게 만들고, 바늘 끝이 목표 값을 향해 부드럽게 따라가도록 간단한 선형 보간(`lerp`) 애니메이션을 추가해 보세요.
2. 11.5절의 자유 곡선 그림판에 **지우개 모드** 토글과 현재 저장된 선의 개수·전체 포인트 개수를 상태바에 표시하는 기능을 추가해 보세요.
3. `Painter`와 `RectTransform`을 사용해 `rect` 안에 일정 간격의 격자(grid)를 그리고, 마우스 클릭으로 배치한 원형 노드들을 직선 또는 `CubicBezierShape`로 연결하는 미니 노드 캔버스를 만들어 보세요.
4. `analog_gauge`를 변형해 가로로 긴 막대형 VU 미터(초록 → 노랑 → 빨강 구간으로 나뉜 세그먼트) 위젯을 작성해 보세요.
5. `painter.text`의 `Align2` 정렬 옵션 9가지(좌상·중상·우상 등)를 3×3 격자로 시각화해 기준점이 어떻게 달라지는지 확인해 보세요.

---

📖 [◀ 이전: 10장. 이미지와 텍스처 로딩](ch10-이미지와텍스처.md) | [목차](00-목차.md) | [다음: 12장. egui_plot으로 실시간 차트 그리기 ▶](ch12-egui_plot실시간차트.md)
