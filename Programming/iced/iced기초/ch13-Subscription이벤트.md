# 13장. Subscription으로 타이머·키보드 이벤트 받기

📖 [◀ 이전: 12장. Task로 비동기 작업 실행하기](ch12-Task비동기작업.md) | [목차](00-목차.md) | [다음: 14장. Canvas를 이용한 커스텀 2D 드로잉 ▶](ch14-Canvas커스텀드로잉.md)

---

12장에서 배운 `Task`는 "버튼을 눌렀을 때 API를 한 번 호출한다"처럼 **일회성 비동기 작업**을 실행할 때 이상적입니다. 그렇다면 앱이 실행되는 동안 계속해서 들어오는 외부 이벤트는 어떻게 처리해야 할까요? 매초 울리는 타이머 틱(tick), 전역 키보드 단축키, 창 크기 변경, WebSocket 스트림, 파일 감시 이벤트 등이 바로 여기에 해당합니다.

iced에서는 이러한 **수동적(passive)·지속적 이벤트 스트림**을 `Subscription<Message>`로 선언합니다. 이번 장에서는 `Subscription`의 선언적 모델과 생명주기를 이해하고, 타이머, 키보드 단축키, 전역 이벤트 필터링(`event::listen_with`), 창 이벤트, 그리고 커스텀 비동기 스트림까지 단계별로 구현해 보겠습니다.

## 13.1 Task와 Subscription의 차이

두 추상화는 모두 외부 세계의 일을 `Message`로 바꿔 `update`에 전달하지만, 설계 목적과 생명주기가 뚜렷하게 다릅니다.

| 구분 | `Task<Message>` | `Subscription<Message>` |
|------|-----------------|-------------------------|
| 발생 시점 | `update`나 `boot`에서 명령으로 반환 | `State`를 보고 선언적으로 구독 |
| 성격 | 능동적·일회성 (또는 짧은 체인) | 수동적·지속적 스트림 |
| 생명주기 | 완료되면 자동 종료 | 조건이 유지되는 동안 계속 활성 |
| 대표 예시 | HTTP GET 요청, 파일 저장, 창 열기 | 타이머 틱, 키보드 단축키, WebSocket |
| 비활성화 | 실행하지 않으면 됨 | `Subscription::none()` 반환 |

핵심은 **`subscription(&self) -> Subscription<Message>`가 현재 상태(`&State`)의 순수 함수**라는 점입니다. 상태가 바뀔 때마다 iced 런타임은 `subscription()`을 다시 호출하여 이전 구독 집합과 비교(diff)합니다.

- 새로 추가된 구독은 **자동으로 시작**합니다.
- 더 이상 반환되지 않는 구독은 **자동으로 취소·정리**됩니다.
- 동일한 식별자(ID)로 유지되는 구독은 **끊기지 않고 계속 실행**됩니다.

> **참고**: `subscription`을 직접 "시작"하거나 "중지"하는 명령 메서드는 없습니다. 대신 상태 필드(예: `is_running: bool`)를 바꾸면 `subscription()`이 다른 결과를 돌려주면서 런타임이 알아서 스트림을 켜고 끕니다.

## 13.2 타이머 구독: `iced::time::every`

가장 먼저 만나볼 구독은 일정 주기마다 메시지를 발생시키는 타이머입니다. 타이머를 사용하려면 `Cargo.toml`에 비동기 런타임 feature(보통 `tokio`)가 활성화되어 있어야 합니다.

```toml
[dependencies]
iced = { version = "0.13", features = ["tokio"] }
```

### 기본 스톱워치 만들기

`iced::time::every(Duration)`는 지정한 간격마다 `Instant` 값을 내보내는 `Subscription<Instant>`를 반환합니다. 여기에 `.map(...)`을 붙여 앱의 `Message`로 변환합니다.

```rust
use iced::widget::{button, column, row, text};
use iced::{Alignment, Element, Length, Subscription, Task, Theme};
use std::time::{Duration, Instant};

fn main() -> iced::Result {
    iced::application("스톱워치", Stopwatch::update, Stopwatch::view)
        .subscription(Stopwatch::subscription)
        .theme(|_| Theme::Dark)
        .window_size((360.0, 220.0))
        .run()
}

#[derive(Default)]
struct Stopwatch {
    elapsed: Duration,
    last_tick: Option<Instant>,
    running: bool,
}

#[derive(Debug, Clone)]
enum Message {
    Toggle,
    Reset,
    Tick(Instant),
}

impl Stopwatch {
    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::Toggle => {
                self.running = !self.running;
                self.last_tick = if self.running {
                    Some(Instant::now())
                } else {
                    None
                };
            }
            Message::Reset => {
                self.elapsed = Duration::ZERO;
                self.last_tick = if self.running {
                    Some(Instant::now())
                } else {
                    None
                };
            }
            Message::Tick(now) => {
                if let Some(prev) = self.last_tick {
                    self.elapsed += now.saturating_duration_since(prev);
                }
                self.last_tick = Some(now);
            }
        }
        Task::none()
    }

    fn subscription(&self) -> Subscription<Message> {
        if self.running {
            iced::time::every(Duration::from_millis(50)).map(Message::Tick)
        } else {
            Subscription::none()
        }
    }

    fn view(&self) -> Element<'_, Message> {
        let total_secs = self.elapsed.as_secs();
        let mins = total_secs / 60;
        let secs = total_secs % 60;
        let tenths = self.elapsed.subsec_millis() / 100;

        let display = text(format!("{mins:02}:{secs:02}.{tenths}")).size(48);
        let toggle_label = if self.running { "일시정지" } else { "시작" };

        column![
            display,
            row![
                button(toggle_label).on_press(Message::Toggle),
                button("초기화").on_press(Message::Reset),
            ]
            .spacing(12),
        ]
        .spacing(20)
        .align_x(Alignment::Center)
        .width(Length::Fill)
        .height(Length::Fill)
        .padding(24)
        .into()
    }
}
```

### 정확한 시간 계산의 함정 피하기

타이머 콜백에서 `self.elapsed += Duration::from_millis(50)`처럼 고정값을 더하는 방식은 **드리프트(drift)**를 일으킵니다. OS 스케줄러나 UI 렌더링 부하로 인해 실제 틱 간격이 52ms, 55ms로 밀릴 수 있기 때문입니다. 위 코드처럼 `Tick(now)`가 전달하는 `Instant`와 직전 시각의 차이(`now.saturating_duration_since(prev)`)를 누적하면 실제 벽시계 시간과 오차 없이 일치합니다.

또한 `self.running`이 `false`일 때 `Subscription::none()`을 반환하므로, 일시정지 상태에서는 불필요한 CPU 깨어남과 `update`/`view` 호출이 전혀 발생하지 않습니다.

> **팁**: 부드러운 60fps/120fps 애니메이션을 그릴 때는 `iced::time::every` 대신 디스플레이 주사율(vsync)에 동기화되는 `iced::window::frames()`를 사용하는 편이 화면 찢김(tearing)과 불필요한 재렌더링을 줄이는 데 유리합니다.

## 13.3 키보드 이벤트와 단축키 처리

GUI 앱에서는 버튼 클릭만큼이나 키보드 단축키가 중요합니다. `iced::keyboard` 모듈은 키 누름(`on_key_press`)과 키 뗌(`on_key_release`)을 구독하는 헬퍼를 제공합니다.

### `keyboard::on_key_press` 기본 사용법

`on_key_press`는 `Fn(Key, Modifiers) -> Option<Message>` 클로저를 받습니다. 관심 있는 키 조합만 `Some(message)`로 돌려주고, 나머지는 `None`을 반환해 무시합니다.

```rust
use iced::keyboard::{self, key::Named, Key, Modifiers};
use iced::Subscription;

fn subscription(&self) -> Subscription<Message> {
    keyboard::on_key_press(|key, modifiers| match (key.as_ref(), modifiers) {
        (Key::Named(Named::Space), _) => Some(Message::Toggle),
        (Key::Character("r"), m) if m.command() => Some(Message::Reset),
        (Key::Named(Named::Escape), _) => Some(Message::Cancel),
        _ => None,
    })
}
```

여기서 눈여겨볼 메서드는 두 가지입니다.

1. **`key.as_ref()`**: `Key::Character`는 내부적으로 `SmolStr`을 담고 있습니다. `as_ref()`를 호출하면 `Key<&str>`로 변환되어 `"r"`, `"s"` 같은 문자열 리터럴과 깔끔하게 패턴 매칭할 수 있습니다.
2. **`modifiers.command()`**: macOS에서는 `Cmd` 키, Windows/Linux에서는 `Ctrl` 키를 의미합니다. 크로스플랫폼 단축키를 구현할 때 `modifiers.control()` 대신 `modifiers.command()`를 사용하는 것이 관용적입니다.

> **주의**: `Shift`를 함께 누른 경우 `"r"` 대신 `"R"`이 들어오거나 레이아웃에 따라 물리 키 위치가 달라질 수 있습니다. 게임 컨트롤처럼 물리적 키 위치가 중요하다면 `event::listen_with`에서 `physical_key`(`keyboard::key::Physical`)를 함께 검사하세요.

### 여러 구독 결합하기: `Subscription::batch`

타이머와 키보드 단축키를 동시에 구독해야 할 때는 `Subscription::batch`를 사용합니다.

```rust
fn subscription(&self) -> Subscription<Message> {
    let timer = if self.running {
        iced::time::every(Duration::from_millis(50)).map(Message::Tick)
    } else {
        Subscription::none()
    };

    let hotkeys = keyboard::on_key_press(|key, modifiers| match (key.as_ref(), modifiers) {
        (Key::Named(Named::Space), _) => Some(Message::Toggle),
        (Key::Character("r"), m) if m.is_empty() => Some(Message::Reset),
        _ => None,
    });

    Subscription::batch([timer, hotkeys])
}
```

`Subscription::none()`을 배열 안에 포함시켜도 아무 문제가 없습니다. 런타임이 빈 구독은 자동으로 건너뛰기 때문입니다.

## 13.4 전역 이벤트와 `event::Status` 이해하기

키보드 단축키를 추가한 뒤 앱에 `text_input`을 함께 배치하면 흔히 버그가 발생합니다. 사용자가 입력창에 `"hello world"`를 치면서 스페이스바를 눌렀는데, `on_key_press`에 묶어둔 재생/일시정지 단축키가 같이 발동해 버리는 것입니다!

이 문제를 해결하려면 `iced::event::listen_with`를 사용해 **이벤트의 소비 상태(`event::Status`)**를 확인해야 합니다.

- `event::Status::Captured`: 이미 `text_input` 같은 위젯이 이 이벤트를 처리·소비했음을 뜻합니다.
- `event::Status::Ignored`: 어떤 위젯도 처리하지 않았으므로 앱 전역 단축키로 써도 안전함을 뜻합니다.

```rust
use iced::event::{self, Status};
use iced::keyboard::{self, key::Named, Key};
use iced::{Event, Subscription};

fn subscription(&self) -> Subscription<Message> {
    event::listen_with(|event, status, _window_id| {
        if status == Status::Captured {
            return None;
        }

        match event {
            Event::Keyboard(keyboard::Event::KeyPressed { key, modifiers, .. }) => {
                match key.as_ref() {
                    Key::Named(Named::Space) => Some(Message::Toggle),
                    Key::Character("r") if modifiers.is_empty() => Some(Message::Reset),
                    Key::Character("s") if modifiers.command() => Some(Message::Save),
                    _ => None,
                }
            }
            _ => None,
        }
    })
}
```

`Event::Keyboard` 외에도 `Event::Mouse`, `Event::Window`, `Event::Touch` 등 iced의 모든 저수준 이벤트를 `listen_with` 하나로 필터링할 수 있습니다. 다만 `listen_with`는 마우스 이동처럼 매우 빈번한 이벤트마다 클로저가 호출되므로, 클로저 안에서는 빠른 매칭과 `None` 반환에 집중하고 무거운 계산은 피해야 합니다.

## 13.5 자주 쓰는 창(Window) 관련 구독

`iced::window` 모듈에는 창 생명주기와 애니메이션을 다루기 위한 전용 구독 함수들이 준비되어 있습니다.

| 함수 | 전달 값 | 주 용도 |
|------|---------|---------|
| `window::frames()` | `Instant` | 모니터 주사율(vsync)에 맞춘 애니메이션 갱신 |
| `window::resize_events()` | `(window::Id, Size)` | 창 크기 변경에 반응한 데이터/캐시 재계산 |
| `window::close_events()` | `window::Id` | 다중 창 앱에서 닫힌 창 상태 정리(15장) |
| `window::close_requests()` | `window::Id` | 닫기 버튼 가로채기 및 저장 확인 다이얼로그 표시 |

예를 들어 사용자가 저장하지 않은 문서를 편집 중일 때 실수로 창을 닫지 못하게 하려면, 앱 설정에 `.exit_on_close_request(false)`를 지정한 뒤 `window::close_requests()`를 구독하여 확인 다이얼로그를 띄우는 패턴을 사용합니다.

## 13.6 커스텀 비동기 스트림 구독

내장 헬퍼로 제공되지 않는 외부 이벤트(예: WebSocket 수신, 시리얼 포트 읽기, 백그라운드 파일 감시, 서버 Sent Events 등)는 `iced::stream::channel`과 `Subscription::run` / `Subscription::run_with_id`를 조합해 직접 만들 수 있습니다.

### `Subscription::run`으로 백그라운드 워커 구독하기

`Subscription::run`은 외부 상태를 캡처하지 않는 함수(또는 함수 포인터)를 받아 `futures::Stream`을 실행합니다.

```rust
use iced::futures::{SinkExt, Stream};
use iced::stream;
use iced::Subscription;
use std::time::Duration;

#[derive(Debug, Clone)]
enum Message {
    Heartbeat(u64),
}

fn heartbeat_stream() -> impl Stream<Item = Message> {
    stream::channel(16, |mut output| async move {
        let mut count = 0_u64;
        loop {
            tokio::time::sleep(Duration::from_secs(2)).await;
            count += 1;
            if output.send(Message::Heartbeat(count)).await.is_err() {
                // 구독이 취소되면 채널이 닫히므로 루프를 종료합니다.
                break;
            }
        }
    })
}

fn subscription(&self) -> Subscription<Message> {
    Subscription::run(heartbeat_stream)
}
```

### 식별자가 필요한 경우: `Subscription::run_with_id`

URL이나 파일 경로처럼 **상태 값에 따라 스트림을 구분·재시작**해야 할 때는 `Subscription::run_with_id`를 사용합니다. 첫 번째 인자로 해시 가능한 ID(예: `url` 문자열, `u64` 등)를 넘기면, ID가 바뀔 때마다 iced가 기존 스트림을 취소하고 새 스트림을 시작합니다.

```rust
use iced::futures::{SinkExt, Stream};
use iced::stream;
use iced::Subscription;

fn watch_topic(topic: String) -> Subscription<Message> {
    Subscription::run_with_id(
        topic.clone(),
        stream::channel(32, move |mut output| async move {
            // topic에 맞는 외부 스트림 연결 로직
            let _ = output.send(Message::Heartbeat(0)).await;
            std::future::pending::<()>().await;
        }),
    )
}
```

> **주의**: `Subscription::run`과 `run_with_id` 안에서는 매 프레임 스트림이 새로 생성되지 않도록 ID 설계를 신중하게 해야 합니다. 매번 달라지는 값(예: `Instant::now()`)을 ID로 넘기면 구독이 끝없이 재시작되는 무한 루프에 빠집니다.

## 13.7 종합 예제: 단축키가 있는 포모도로 타이머

지금까지 배운 내용을 모두 묶어 집중(25분)/휴식(5분) 전환, 메모 입력, 전역 단축키(`Space` 시작/일시정지, `R` 초기화, `Tab` 모드 전환)를 지원하는 포모도로 타이머를 만들어 보겠습니다. 메모 입력창(`text_input`)에 포커스가 있을 때는 `Status::Captured` 덕분에 단축키가 오작동하지 않습니다.

```rust
use iced::event::{self, Status};
use iced::keyboard::{self, key::Named, Key};
use iced::widget::{button, column, container, row, text, text_input};
use iced::{Alignment, Element, Event, Length, Subscription, Task, Theme};
use std::time::{Duration, Instant};

const FOCUS_DURATION: Duration = Duration::from_secs(25 * 60);
const BREAK_DURATION: Duration = Duration::from_secs(5 * 60);

fn main() -> iced::Result {
    iced::application("포모도로 타이머", Pomodoro::update, Pomodoro::view)
        .subscription(Pomodoro::subscription)
        .theme(|_| Theme::CatppuccinMocha)
        .window_size((420.0, 300.0))
        .run()
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum Phase {
    Focus,
    Break,
}

impl Phase {
    fn duration(self) -> Duration {
        match self {
            Phase::Focus => FOCUS_DURATION,
            Phase::Break => BREAK_DURATION,
        }
    }

    fn label(self) -> &'static str {
        match self {
            Phase::Focus => "집중 시간",
            Phase::Break => "휴식 시간",
        }
    }

    fn next(self) -> Self {
        match self {
            Phase::Focus => Phase::Break,
            Phase::Break => Phase::Focus,
        }
    }
}

struct Pomodoro {
    phase: Phase,
    remaining: Duration,
    running: bool,
    last_tick: Option<Instant>,
    note: String,
}

impl Default for Pomodoro {
    fn default() -> Self {
        Self {
            phase: Phase::Focus,
            remaining: FOCUS_DURATION,
            running: false,
            last_tick: None,
            note: String::new(),
        }
    }
}

#[derive(Debug, Clone)]
enum Message {
    Toggle,
    Reset,
    SwitchPhase,
    Tick(Instant),
    NoteChanged(String),
}

impl Pomodoro {
    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::Toggle => {
                self.running = !self.running;
                self.last_tick = self.running.then(Instant::now);
            }
            Message::Reset => {
                self.running = false;
                self.last_tick = None;
                self.remaining = self.phase.duration();
            }
            Message::SwitchPhase => {
                self.phase = self.phase.next();
                self.running = false;
                self.last_tick = None;
                self.remaining = self.phase.duration();
            }
            Message::Tick(now) => {
                if let Some(prev) = self.last_tick {
                    let delta = now.saturating_duration_since(prev);
                    self.remaining = self.remaining.saturating_sub(delta);
                }
                self.last_tick = Some(now);

                if self.remaining.is_zero() {
                    self.phase = self.phase.next();
                    self.remaining = self.phase.duration();
                    self.running = false;
                    self.last_tick = None;
                }
            }
            Message::NoteChanged(value) => {
                self.note = value;
            }
        }
        Task::none()
    }

    fn subscription(&self) -> Subscription<Message> {
        let timer = if self.running {
            iced::time::every(Duration::from_millis(200)).map(Message::Tick)
        } else {
            Subscription::none()
        };

        let hotkeys = event::listen_with(|event, status, _| {
            if status == Status::Captured {
                return None;
            }
            match event {
                Event::Keyboard(keyboard::Event::KeyPressed { key, modifiers, .. }) => {
                    match key.as_ref() {
                        Key::Named(Named::Space) => Some(Message::Toggle),
                        Key::Character("r") if modifiers.is_empty() => Some(Message::Reset),
                        Key::Named(Named::Tab) => Some(Message::SwitchPhase),
                        _ => None,
                    }
                }
                _ => None,
            }
        });

        Subscription::batch([timer, hotkeys])
    }

    fn view(&self) -> Element<'_, Message> {
        let total = self.remaining.as_secs();
        let mins = total / 60;
        let secs = total % 60;

        let content = column![
            text(self.phase.label()).size(20),
            text(format!("{mins:02}:{secs:02}")).size(56),
            row![
                button(if self.running { "일시정지" } else { "시작" })
                    .on_press(Message::Toggle),
                button("초기화").on_press(Message::Reset),
                button("모드 전환").on_press(Message::SwitchPhase),
            ]
            .spacing(10),
            text_input("이번 세션 메모...", &self.note)
                .on_input(Message::NoteChanged)
                .padding(8),
            text("단축키: Space 시작/정지 · R 초기화 · Tab 모드 전환").size(12),
        ]
        .spacing(16)
        .align_x(Alignment::Center)
        .max_width(360);

        container(content)
            .center_x(Length::Fill)
            .center_y(Length::Fill)
            .padding(24)
            .into()
    }
}
```

## 요약

- `Subscription<Message>`는 현재 `&State`를 입력받아 활성 이벤트 스트림을 **선언적**으로 반환하는 모델입니다.
- `iced::time::every(Duration)`으로 주기적 타이머를 만들 수 있으며, 고정값을 더하기보다 전달된 `Instant`의 차이를 누적해야 드리프트를 피할 수 있습니다.
- 키보드 단축키는 `keyboard::on_key_press`로 간결하게 작성할 수 있지만, 입력창과의 충돌을 막으려면 `event::listen_with`에서 `event::Status::Captured`를 걸러내야 합니다.
- 여러 구독은 `Subscription::batch`로 묶어 반환하고, 필요 없을 때는 `Subscription::none()`을 반환하면 런타임이 자동으로 정리합니다.
- 외부 비동기 소스는 `stream::channel`과 `Subscription::run` / `run_with_id`를 조합해 커스텀 구독으로 통합합니다.

## 연습문제

1. 위 스톱워치 예제에 `L` 키(또는 "랩 기록" 버튼)를 눌러 현재 경과 시간을 `Vec<Duration>`에 저장하고 화면 하단에 목록으로 표시하는 기능을 추가해 보세요.
2. 포모도로 타이머에서 집중 시간이 0초에 도달했을 때 자동으로 멈추지 않고 곧바로 휴식 카운트다운으로 전환하도록 `update` 로직을 수정해 보세요.
3. `iced::time::every`로 100ms마다 카운터가 올라가는 앱과 `window::frames()`로 애니메이션을 갱신하는 앱을 비교하고, 각각의 장단점을 정리해 보세요.
4. `event::listen_with`에서 `modifiers.command()`와 `Key::Character("k")`를 감지해 검색 입력창으로 포커스를 이동하는 `text_input::focus` `Task`를 실행해 보세요.
5. `Subscription::run_with_id`를 사용하여 사용자가 입력한 초 단위 간격(`u64`)이 바뀔 때마다 스트림이 재시작되며 알림 메시지를 보내는 커스텀 타이머 구독을 작성해 보세요.

---

📖 [◀ 이전: 12장. Task로 비동기 작업 실행하기](ch12-Task비동기작업.md) | [목차](00-목차.md) | [다음: 14장. Canvas를 이용한 커스텀 2D 드로잉 ▶](ch14-Canvas커스텀드로잉.md)
