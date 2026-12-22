# 14장. Canvas를 이용한 커스텀 2D 드로잉

📖 [◀ 이전: 13장. Subscription으로 타이머·키보드 이벤트 받기](ch13-Subscription이벤트.md) | [목차](00-목차.md) | [다음: 15장. 다중 창(daemon)과 창 제어 ▶](ch15-다중창과daemon.md)

---

버튼, 텍스트 입력, 슬라이더 같은 표준 위젯만으로도 대부분의 업무용 UI를 만들 수 있습니다. 하지만 차트와 그래프, 아날로그 시계, 회로도, 노드 에디터, 간단한 페인트 툴처럼 **자유로운 2D 벡터 그래픽과 마우스 상호작용**이 필요한 순간에는 `iced::widget::canvas`가 답입니다.

`Canvas`는 iced의 Elm 아키텍처 안에 자연스럽게 녹아든 벡터 드로잉 위젯입니다. CPU 기반 `tiny-skia`와 GPU 기반 `wgpu` 백엔드 양쪽 모두에서 동일한 코드로 선명한 도형을 그릴 수 있으며, `canvas::Cache`를 통해 불필요한 재드로잉 비용을 획기적으로 줄일 수 있습니다.

## 14.1 준비: `canvas` feature 활성화

`Canvas` 위젯은 기본 빌드에 포함되어 있지 않으므로 `Cargo.toml`에서 `canvas` feature를 명시해야 합니다.

```toml
[dependencies]
iced = { version = "0.13", features = ["canvas", "tokio"] }
```

`tokio`는 이 장의 시계 예제처럼 타이머(`iced::time::every`)를 함께 사용할 때 필요합니다.

## 14.2 `canvas::Program` 트레이트의 구조

iced에서 커스텀 그림을 그리려면 `canvas::Program<Message>` 트레이트를 구현한 타입을 만들고, `view`에서 `canvas(&self.program)` 위젯으로 감싸 반환합니다.

```rust
use iced::mouse;
use iced::widget::canvas::{self, Action, Event, Geometry};
use iced::{Rectangle, Renderer, Theme};

impl canvas::Program<Message> for MyProgram {
    type State = ();

    fn update(
        &self,
        _state: &mut Self::State,
        _event: &Event,
        _bounds: Rectangle,
        _cursor: mouse::Cursor,
    ) -> Option<Action<Message>> {
        None
    }

    fn draw(
        &self,
        _state: &Self::State,
        renderer: &Renderer,
        theme: &Theme,
        bounds: Rectangle,
        cursor: mouse::Cursor,
    ) -> Vec<Geometry> {
        vec![]
    }

    fn mouse_interaction(
        &self,
        _state: &Self::State,
        _bounds: Rectangle,
        _cursor: mouse::Cursor,
    ) -> mouse::Interaction {
        mouse::Interaction::default()
    }
}
```

각 요소의 역할은 다음과 같습니다.

| 요소 | 역할 |
|------|------|
| `type State` | 드래그 여부, 호버 위치처럼 캔버스 **내부에만 국한된 임시 UI 상태**를 보관합니다. 앱의 전역 `State`를 지저분하게 만들지 않아도 됩니다. |
| `draw` | `Frame`에 도형을 기록하고 `Vec<Geometry>`(레이어 목록)를 반환합니다. 여러 레이어를 반환하면 순서대로 겹쳐 그려집니다. |
| `update` | 캔버스 영역에 들어온 마우스·키보드·터치 이벤트를 처리하고, 필요하면 `Action::publish(message)`로 앱의 `update`에 메시지를 보냅니다. |
| `mouse_interaction` | 커서가 캔버스 위에 있을 때 손가락(`Pointer`), 십자선(`Crosshair`), 이동(`Grabbing`) 같은 커서 모양을 지정합니다. |

> **참고**: `draw`에서 전달되는 `bounds.size()`는 위젯이 레이아웃에서 실제로 할당받은 논리 픽셀 크기입니다. `Frame::new(renderer, bounds.size())` 안에서 쓰는 모든 좌표는 캔버스 **좌상단을 `(0.0, 0.0)`**으로 하는 로컬 좌표입니다.

## 14.3 `Frame`, `Path`, `Stroke`로 기본 도형 그리기

실제 그림은 `canvas::Frame` 위에 `Path`(경로)를 채우거나(`fill`) 외곽선을 그려(`stroke`) 완성합니다.

### 주요 경로 생성 메서드

| 메서드 | 설명 |
|--------|------|
| `Path::line(a, b)` | 두 점을 잇는 선분 |
| `Path::rectangle(top_left, size)` | 직사각형 |
| `Path::rounded_rectangle(top_left, size, radius)` | 둥근 모서리 직사각형 |
| `Path::circle(center, radius)` | 원 |
| `Path::new(\|builder\| { ... })` | `move_to`, `line_to`, `bezier_curve_to`, `arc`, `close`로 자유 곡선/다각형 구성 |

### 채우기, 선 스타일, 텍스트 그리기

```rust
use iced::widget::canvas::{self, Frame, LineCap, LineDash, LineJoin, Path, Stroke, Text};
use iced::{Color, Point, Size};

fn draw_shapes(frame: &mut Frame) {
    // 1. 단색 직사각형 채우기
    frame.fill_rectangle(
        Point::new(20.0, 20.0),
        Size::new(140.0, 80.0),
        Color::from_rgb(0.20, 0.45, 0.85),
    );

    // 2. 둥근 사각형 외곽선(점선)
    let rounded = Path::rounded_rectangle(Point::new(190.0, 20.0), Size::new(140.0, 80.0), 12.0.into());
    frame.stroke(
        &rounded,
        Stroke {
            style: canvas::Style::Solid(Color::from_rgb(0.95, 0.70, 0.25)),
            width: 3.0,
            line_cap: LineCap::Round,
            line_join: LineJoin::Round,
            line_dash: LineDash {
                segments: &[8.0, 5.0],
                offset: 0,
            },
        },
    );

    // 3. Path::new로 삼각형 만들기
    let triangle = Path::new(|b| {
        b.move_to(Point::new(90.0, 125.0));
        b.line_to(Point::new(150.0, 215.0));
        b.line_to(Point::new(30.0, 215.0));
        b.close();
    });
    frame.fill(&triangle, Color::from_rgb(0.25, 0.75, 0.55));

    // 4. 텍스트 출력
    frame.fill_text(Text {
        content: "iced Canvas 2D".to_string(),
        position: Point::new(190.0, 155.0),
        color: Color::WHITE,
        size: 18.0.into(),
        ..Text::default()
    });
}
```

### 선형 그라데이션 채우기

`canvas::Style`은 단색뿐만 아니라 `gradient::Linear`도 지원합니다. 막대 그래프의 배경이나 게이지에 입체감을 줄 때 유용합니다.

```rust
use iced::widget::canvas::{self, gradient, Frame, Path};
use iced::{Color, Point, Size};

fn draw_gradient_bar(frame: &mut Frame) {
    let grad = gradient::Linear::new(Point::new(0.0, 0.0), Point::new(200.0, 0.0))
        .add_stop(0.0, Color::from_rgb(0.25, 0.55, 0.95))
        .add_stop(1.0, Color::from_rgb(0.65, 0.35, 0.95));

    let bar = Path::rounded_rectangle(Point::new(20.0, 20.0), Size::new(200.0, 28.0), 14.0.into());
    frame.fill(&bar, grad);
}
```

## 14.4 좌표 변환: `translate`, `rotate`, `scale`, `with_save`

시계 바늘, 파이 차트, 회전하는 아이콘을 그릴 때 삼각함수(`sin`, `cos`)로 모든 좌표를 직접 계산하면 코드가 쉽게 복잡해집니다. 대신 **`Frame`의 좌표계 자체를 이동·회전**시키는 편이 훨씬 읽기 쉽습니다.

중요한 규칙은 변환이 **누적**된다는 점입니다. 한 도형을 그리기 위해 바꾼 좌표계가 다음 도형에 영향을 주지 않도록 반드시 `frame.with_save(|frame| { ... })`로 감싸야 합니다.

```rust
use std::f32::consts::TAU;

// frame의 원점을 캔버스 정중앙으로 이동한 뒤,
// 시계 바늘 1개를 0..1 사이 비율(progress)만큼 회전시켜 그립니다.
frame.with_save(|frame| {
    frame.translate(frame.center() - Point::ORIGIN);
    frame.rotate(progress * TAU);

    let hand = Path::line(Point::ORIGIN, Point::new(0.0, -radius * 0.7));
    frame.stroke(&hand, hand_stroke);
});
```

`frame.with_save` 블록이 끝나면 `translate`와 `rotate` 상태가 자동으로 복원됩니다.

## 14.5 성능 최적화: `canvas::Cache`

복잡한 차트나 배경 눈금을 매 프레임 다시 테셀레이션(tessellation)하면 CPU/GPU 자원을 낭비합니다. `canvas::Cache`는 한 번 그려진 `Geometry`를 메모리에 보관했다가 다음 프레임에 재사용합니다.

- 데이터가 바뀌지 않았으면 `cache.draw(renderer, size, |frame| ...)`는 클로저를 실행하지 않고 **기존 `Geometry`를 즉시 반환**합니다.
- 데이터가 바뀐 시점(예: 1초 틱 도착, 새 데이터 로드)에만 `self.cache.clear()`를 호출해 다시 그리도록 신호합니다.
- 캔버스 크기가 바뀌면 `Cache`가 자동으로 무효화하고 다시 그립니다.

## 14.6 실습 1: `Cache`와 좌표 변환으로 만든 아날로그 시계

배경 다이얼(눈금)과 움직이는 시침·분침·초침을 **서로 다른 `Cache` 레이어**로 분리하면 더 효율적입니다. 배경 눈금은 사실상 한 번만 그려지고, 바늘만 1초마다 갱신되기 때문입니다.

```rust
use iced::mouse;
use iced::widget::canvas::{self, Cache, Frame, Geometry, LineCap, Path, Stroke};
use iced::widget::{canvas, container};
use iced::{Color, Element, Length, Point, Rectangle, Renderer, Subscription, Task, Theme};
use std::f32::consts::TAU;
use std::time::{Duration, SystemTime, UNIX_EPOCH};

fn main() -> iced::Result {
    iced::application("아날로그 시계", Clock::update, Clock::view)
        .subscription(Clock::subscription)
        .theme(|_| Theme::Dark)
        .window_size((360.0, 360.0))
        .run()
}

struct Clock {
    seconds_of_day: u64,
    dial_cache: Cache,
    hands_cache: Cache,
}

#[derive(Debug, Clone)]
enum Message {
    Tick,
}

fn current_seconds_of_day() -> u64 {
    // 간단히 UTC 기준 초를 사용합니다. (실제 앱에서는 chrono 등으로 로컬 시간 계산)
    SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap_or_default()
        .as_secs()
        % 86_400
}

impl Default for Clock {
    fn default() -> Self {
        Self {
            seconds_of_day: current_seconds_of_day(),
            dial_cache: Cache::default(),
            hands_cache: Cache::default(),
        }
    }
}

impl Clock {
    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::Tick => {
                let now = current_seconds_of_day();
                if now != self.seconds_of_day {
                    self.seconds_of_day = now;
                    // 바늘 레이어만 무효화하고 배경 dial_cache는 유지합니다.
                    self.hands_cache.clear();
                }
            }
        }
        Task::none()
    }

    fn subscription(&self) -> Subscription<Message> {
        iced::time::every(Duration::from_millis(250)).map(|_| Message::Tick)
    }

    fn view(&self) -> Element<'_, Message> {
        container(canvas(self).width(Length::Fill).height(Length::Fill))
            .padding(20)
            .width(Length::Fill)
            .height(Length::Fill)
            .into()
    }
}

impl canvas::Program<Message> for Clock {
    type State = ();

    fn draw(
        &self,
        _state: &Self::State,
        renderer: &Renderer,
        theme: &Theme,
        bounds: Rectangle,
        _cursor: mouse::Cursor,
    ) -> Vec<Geometry> {
        let palette = theme.extended_palette();
        let center = Point::new(bounds.width / 2.0, bounds.height / 2.0);
        let radius = bounds.width.min(bounds.height) / 2.0 - 8.0;

        let dial = self.dial_cache.draw(renderer, bounds.size(), |frame| {
            let face = Path::circle(center, radius);
            frame.fill(&face, palette.background.weak.color);
            frame.stroke(
                &face,
                Stroke::default()
                    .with_width(3.0)
                    .with_color(palette.background.strong.color),
            );

            // 12시간 눈금 그리기
            for i in 0..60 {
                let angle = (i as f32 / 60.0) * TAU;
                let is_hour = i % 5 == 0;
                let inner = if is_hour { radius * 0.84 } else { radius * 0.91 };

                frame.with_save(|frame| {
                    frame.translate(center - Point::ORIGIN);
                    frame.rotate(angle);
                    let tick = Path::line(Point::new(0.0, -inner), Point::new(0.0, -radius * 0.96));
                    frame.stroke(
                        &tick,
                        Stroke::default()
                            .with_width(if is_hour { 3.0 } else { 1.2 })
                            .with_color(palette.background.base.text),
                    );
                });
            }
        });

        let hands = self.hands_cache.draw(renderer, bounds.size(), |frame| {
            let secs = (self.seconds_of_day % 60) as f32;
            let mins = ((self.seconds_of_day / 60) % 60) as f32 + secs / 60.0;
            let hours = ((self.seconds_of_day / 3600) % 12) as f32 + mins / 60.0;

            let draw_hand = |frame: &mut Frame, progress: f32, len: f32, width: f32, color: Color| {
                frame.with_save(|frame| {
                    frame.translate(center - Point::ORIGIN);
                    frame.rotate(progress * TAU);
                    let line = Path::line(Point::ORIGIN, Point::new(0.0, -len));
                    frame.stroke(
                        &line,
                        Stroke {
                            style: canvas::Style::Solid(color),
                            width,
                            line_cap: LineCap::Round,
                            ..Stroke::default()
                        },
                    );
                });
            };

            draw_hand(frame, hours / 12.0, radius * 0.50, 6.0, palette.background.base.text);
            draw_hand(frame, mins / 60.0, radius * 0.72, 4.0, palette.background.base.text);
            draw_hand(frame, secs / 60.0, radius * 0.80, 2.0, Color::from_rgb(0.95, 0.35, 0.30));

            let pin = Path::circle(center, 5.0);
            frame.fill(&pin, palette.primary.base.color);
        });

        vec![dial, hands]
    }
}
```

## 14.7 실습 2: 마우스 상호작용이 있는 자유 드로잉(스케치패드)

이제 `canvas::Program::update`와 `type State`를 활용해 사용자가 마우스를 드래그하며 선을 그릴 수 있는 미니 스케치패드를 만들어 봅시다.

핵심 아이디어는 다음과 같습니다.

- 완성된 선분 목록(`strokes: Vec<Vec<Point>>`)은 앱 `State`에 저장해 "지우기" 버튼 같은 다른 위젯과 연동합니다.
- **드래그 중인 현재 상태**(`drawing: Option<Vec<Point>>`)는 캔버스 로컬 `Program::State`에 둡니다.
- 마우스를 뗄 때(`ButtonReleased`) 완성된 선분 하나를 `Action::publish(Message::AddStroke(points))`로 앱에 넘깁니다.

```rust
use iced::mouse;
use iced::widget::canvas::{self, Action, Cache, Event, Geometry, LineCap, LineJoin, Path, Stroke};
use iced::widget::{button, canvas, column, row, text};
use iced::{Color, Element, Length, Point, Rectangle, Renderer, Task, Theme};

fn main() -> iced::Result {
    iced::application("미니 스케치패드", Sketchpad::update, Sketchpad::view)
        .theme(|_| Theme::Light)
        .window_size((640.0, 480.0))
        .run()
}

#[derive(Default)]
struct Sketchpad {
    strokes: Vec<Vec<Point>>,
    cache: Cache,
}

#[derive(Debug, Clone)]
enum Message {
    AddStroke(Vec<Point>),
    Clear,
}

impl Sketchpad {
    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::AddStroke(points) => {
                self.strokes.push(points);
                self.cache.clear();
            }
            Message::Clear => {
                self.strokes.clear();
                self.cache.clear();
            }
        }
        Task::none()
    }

    fn view(&self) -> Element<'_, Message> {
        let toolbar = row![
            button("모두 지우기").on_press(Message::Clear),
            text(format!("선 개수: {}", self.strokes.len())),
        ]
        .spacing(12)
        .padding(10);

        column![
            toolbar,
            canvas(self).width(Length::Fill).height(Length::Fill),
        ]
        .into()
    }
}

#[derive(Default)]
struct CanvasState {
    active_stroke: Option<Vec<Point>>,
}

impl canvas::Program<Message> for Sketchpad {
    type State = CanvasState;

    fn update(
        &self,
        state: &mut Self::State,
        event: &Event,
        bounds: Rectangle,
        cursor: mouse::Cursor,
    ) -> Option<Action<Message>> {
        let pos = cursor.position_in(bounds)?;

        match event {
            Event::Mouse(mouse::Event::ButtonPressed(mouse::Button::Left)) => {
                state.active_stroke = Some(vec![pos]);
                Some(Action::request_redraw().and_capture())
            }
            Event::Mouse(mouse::Event::CursorMoved { .. }) => {
                if let Some(points) = &mut state.active_stroke {
                    points.push(pos);
                    return Some(Action::request_redraw().and_capture());
                }
                None
            }
            Event::Mouse(mouse::Event::ButtonReleased(mouse::Button::Left)) => {
                if let Some(points) = state.active_stroke.take() {
                    if points.len() >= 2 {
                        return Some(Action::publish(Message::AddStroke(points)).and_capture());
                    }
                }
                None
            }
            _ => None,
        }
    }

    fn draw(
        &self,
        state: &Self::State,
        renderer: &Renderer,
        _theme: &Theme,
        bounds: Rectangle,
        _cursor: mouse::Cursor,
    ) -> Vec<Geometry> {
        let stroke_style = Stroke {
            style: canvas::Style::Solid(Color::from_rgb(0.15, 0.25, 0.45)),
            width: 3.0,
            line_cap: LineCap::Round,
            line_join: LineJoin::Round,
            ..Stroke::default()
        };

        // 확정된 선들은 Cache에 저장해 빠르게 재사용합니다.
        let saved = self.cache.draw(renderer, bounds.size(), |frame| {
            for points in &self.strokes {
                if points.len() < 2 {
                    continue;
                }
                let path = Path::new(|b| {
                    b.move_to(points[0]);
                    for &p in &points[1..] {
                        b.line_to(p);
                    }
                });
                frame.stroke(&path, stroke_style);
            }
        });

        // 현재 드래그 중인 선만 매 프레임 즉시 그립니다.
        let mut live_frame = canvas::Frame::new(renderer, bounds.size());
        if let Some(points) = &state.active_stroke {
            if points.len() >= 2 {
                let path = Path::new(|b| {
                    b.move_to(points[0]);
                    for &p in &points[1..] {
                        b.line_to(p);
                    }
                });
                live_frame.stroke(&path, stroke_style);
            }
        }

        vec![saved, live_frame.into_geometry()]
    }

    fn mouse_interaction(
        &self,
        state: &Self::State,
        bounds: Rectangle,
        cursor: mouse::Cursor,
    ) -> mouse::Interaction {
        if state.active_stroke.is_some() || cursor.is_over(bounds) {
            mouse::Interaction::Crosshair
        } else {
            mouse::Interaction::default()
        }
    }
}
```

이 코드에서 `Action::request_redraw().and_capture()`는 두 가지 일을 동시에 수행합니다.
1. 화면을 다시 그리도록 요청해 사용자가 드래그하는 동안 실시간으로 선이 나타나게 합니다.
2. 이벤트를 소비(capture)해 바깥쪽 위젯에 같은 마우스 이벤트가 중복 전달되지 않게 막습니다.

> **참고**: `iced::widget::canvas`와 `iced::widget::canvas(...)` 헬퍼 함수는 모듈 이름과 함수 이름이 같습니다. 위 코드처럼 `use iced::widget::canvas::{self, ...}`와 `use iced::widget::canvas;`를 함께 쓰면 `canvas(self)`로 위젯을 생성하고 `canvas::Program`으로 트레이트를 참조할 수 있습니다. 만약 이름 충돌 경고가 거슬린다면 `use iced::widget::canvas as cv;`처럼 별칭을 지정해도 좋습니다.

## 요약

- `Canvas`를 사용하려면 `Cargo.toml`에 `features = ["canvas"]`를 추가하고, `canvas::Program<Message>`를 구현해야 합니다.
- `Frame` 위에서 `Path`를 만들어 `fill`/`stroke`로 채우거나 외곽선을 그리며, `fill_text`와 `gradient::Linear`도 바로 사용할 수 있습니다.
- 회전·이동은 `frame.translate` / `frame.rotate`를 `frame.with_save` 블록으로 감싸 누적 부작용을 막는 것이 관용적입니다.
- `canvas::Cache`로 정적 레이어와 동적 레이어를 분리하고, 데이터가 바뀔 때만 `cache.clear()`를 호출하면 복잡한 그래픽도 부드럽게 유지할 수 있습니다.
- `Program::update`와 `type State`로 드래그 같은 임시 상호작용을 캡슐화하고, 완성된 결과만 `Action::publish(Message)`로 앱의 `update`에 전달합니다.

## 연습문제

1. 아날로그 시계 예제를 수정해 `chrono` 크레이트 없이도 UTC 대신 사용자가 선택한 시간대 오프셋(예: `+9` KST, `0` UTC, `-5` EST)을 버튼으로 바꿀 수 있게 만들어 보세요.
2. 아날로그 시계에 `window::frames()`를 구독하고 초침이 1초마다 딱딱 끊기지 않고 부드럽게 회전하도록(연속 초 계산) 변경해 보세요.
3. 미니 스케치패드에 색상 팔레트 버튼(검정, 빨강, 파랑)과 선 굵기 `slider`를 추가해 각 선분(`StrokeData { points, color, width }`)이 고유한 스타일을 유지하도록 확장해 보세요.
4. "실행 취소(Undo)" 버튼을 추가해 마지막으로 그린 선분 하나를 제거하고 `self.cache.clear()`로 화면을 갱신해 보세요.
5. `Vec<f32>` 데이터를 받아 막대 그래프를 그리는 `BarChart` 캔버스를 구현하고, 마우스가 올라간 막대의 색상을 강조하며 `mouse_interaction`을 `Pointer`로 바꿔 보세요.

---

📖 [◀ 이전: 13장. Subscription으로 타이머·키보드 이벤트 받기](ch13-Subscription이벤트.md) | [목차](00-목차.md) | [다음: 15장. 다중 창(daemon)과 창 제어 ▶](ch15-다중창과daemon.md)
