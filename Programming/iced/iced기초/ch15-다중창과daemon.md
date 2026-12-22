# 15장. 다중 창(daemon)과 창 제어

📖 [◀ 이전: 14장. Canvas를 이용한 커스텀 2D 드로잉](ch14-Canvas커스텀드로잉.md) | [목차](00-목차.md) | [다음: 16장. 파일 입출력, 설정 영속성과 에러 처리 ▶](ch16-파일입출력과설정저장.md)

---

지금까지 만든 예제들은 모두 `iced::application`을 사용해 **단 하나의 창**만 열었습니다. 하지만 실제 데스크톱 앱에서는 설정 창을 따로 띄우거나, 여러 개의 메모 창을 동시에 열어 두거나, 메인 창과 별개로 도구 패널을 분리하는 등 **다중 창(multi-window)** 지원이 필요한 경우가 많습니다.

iced에서는 이런 요구를 `iced::daemon`으로 해결합니다. 이번 장에서는 `daemon`이 `application`과 어떻게 다른지 이해하고, `window::Id` 기반 상태 관리, 창 열기·닫기·제어 `Task`, 창별 동적 제목과 테마, 그리고 닫기 요청 가로채기까지 실전 수준으로 다뤄 보겠습니다.

## 15.1 `iced::application`과 `iced::daemon`의 차이

두 빌더는 같은 Elm 아키텍처를 공유하지만, 창 생명주기 모델이 다릅니다.

| 구분 | `iced::application` | `iced::daemon` |
|------|---------------------|----------------|
| 시작 시 창 | 기본 창 1개를 자동으로 염 | 창을 **열지 않고** 백그라운드로 시작 |
| `view` 시그니처 | `fn(&State) -> Element` | `fn(&State, window::Id) -> Element` |
| `title` 시그니처 | `fn(&State) -> String` (또는 `&str`) | `fn(&State, window::Id) -> String` |
| `theme` 시그니처 | `fn(&State) -> Theme` | `fn(&State, window::Id) -> Theme` |
| 모든 창이 닫히면 | 앱이 자동 종료 | 프로세스가 **계속 유지**됨 (`iced::exit()` 필요) |
| 주 용도 | 단일 창 데스크톱 앱 | 다중 창 앱, 트레이 상주형 백그라운드 앱 |

> **참고 (iced 0.13 vs 0.14 시그니처)**: iced 0.13에서는 `iced::daemon(State::title, State::update, State::view).run_with(State::new)`처럼 `title`이 첫 번째 인자입니다. iced 0.14 이상에서는 `iced::daemon(State::new, State::update, State::view).title(State::title).run()`으로 `application`과 일관되게 `boot` 함수를 첫 번째 인자로 받도록 바뀌었습니다. 프로젝트의 `Cargo.toml` 버전에 맞춰 확인하세요.

## 15.2 `window::Id`로 다중 창 상태 관리하기

`daemon`에서는 `view`, `title`, `theme`, `scale_factor` 같은 콜백이 호출될 때마다 **"어느 창을 대상으로 하는가"**를 알려주는 `window::Id`가 함께 전달됩니다.

따라서 다중 창 앱의 상태는 보통 `BTreeMap<window::Id, WindowState>`(또는 `HashMap`)로 관리합니다. `BTreeMap`을 쓰면 창 ID가 생성 순서대로 정렬되어 순회할 때 순서가 안정적입니다.

```rust
use iced::window;
use std::collections::BTreeMap;

struct App {
    windows: BTreeMap<window::Id, NoteWindow>,
    next_number: usize,
}

struct NoteWindow {
    title: String,
    body: String,
    is_pinned: bool,
}
```

### 새 창 열기: `window::open`

새 창을 여는 작업은 `iced::window::open(settings)`로 생성합니다. 이 함수는 `(window::Id, Task<window::Id>)` 튜플을 반환합니다.

```rust
let settings = window::Settings {
    size: iced::Size::new(360.0, 280.0),
    min_size: Some(iced::Size::new(240.0, 180.0)),
    position: window::Position::Default,
    resizable: true,
    decorations: true,
    ..window::Settings::default()
};

let (id, open_task) = window::open(settings);
self.windows.insert(id, NoteWindow::new(self.next_number));
self.next_number += 1;

return open_task.map(Message::WindowOpened);
```

반환된 `id`는 OS 창이 실제로 생성되기 전부터 **미리 할당된 고유 식별자**이므로, 즉시 `BTreeMap`에 초기 상태를 삽입해 두면 `view(id)`가 처음 호출될 때 상태가 없는 상황을 방지할 수 있습니다.

> **주의**: `window::open`이 반환하는 `open_task`를 `Task::none()`으로 버리지 말고 반드시 `update`에서 반환해야 창이 실제로 열립니다. `Task`는 반환되어야만 런타임이 실행하기 때문입니다.

### 창 닫기 정리와 프로세스 종료

사용자가 창의 X 버튼을 눌러 창을 닫으면 `window::close_events()` 구독으로 해당 `window::Id`가 전달됩니다. 이때 `BTreeMap`에서 해당 창 상태를 제거해야 메모리 누수가 생기지 않습니다.

또한 `daemon`은 모든 창이 닫혀도 자동 종료되지 않으므로, 보통 다음과 같이 마지막 창이 닫혔을 때 `iced::exit()`를 반환합니다.

```rust
Message::WindowClosed(id) => {
    self.windows.remove(&id);

    if self.windows.is_empty() {
        return iced::exit();
    }
    Task::none()
}
```

## 15.3 창 제어 `Task` 모음

`iced::window` 모듈은 실행 중인 창을 제어하기 위한 다양한 `Task` 생성 함수를 제공합니다. 모두 첫 번째 인자로 제어할 `window::Id`를 받습니다.

| 함수 | 역할 |
|------|------|
| `window::close(id)` | 특정 창을 코드에서 닫습니다. |
| `window::resize(id, size)` | 창 크기를 논리 픽셀 단위로 변경합니다. |
| `window::move_to(id, point)` | 창 좌상단 위치를 이동합니다. |
| `window::change_mode(id, mode)` | `Windowed`, `Fullscreen`, `Hidden` 모드를 전환합니다. |
| `window::minimize(id, bool)` | 창을 최소화(`true`)하거나 복원(`false`)합니다. |
| `window::maximize(id, bool)` | 창을 최대화(`true`)하거나 복원(`false`)합니다. |
| `window::gain_focus(id)` | 해당 창을 앞으로 가져오고 포커스를 줍니다. |
| `window::change_level(id, level)` | `Normal`, `AlwaysOnTop`, `AlwaysOnBottom` Z-순서를 바꿉니다. |
| `window::drag(id)` | 타이틀 바를 숨긴(`decorations: false`) 커스텀 창을 마우스로 끌 때 호출합니다. |

`Task::batch`를 사용하면 여러 창을 한꺼번에 제어하거나, 창을 연 직후 포커스를 주는 등의 조합을 깔끔하게 표현할 수 있습니다.

### 창 닫기 요청 가로채기 (저장 확인)

편집 중인 문서가 있는데 사용자가 실수로 X 버튼을 눌렀다면 곧바로 닫지 않고 확인 메시지를 띄우고 싶을 수 있습니다. 이때는 `window::Settings`에 **`exit_on_close_request: false`**를 지정하고 `window::close_requests()`를 구독합니다.

```rust
let settings = window::Settings {
    exit_on_close_request: false,
    ..window::Settings::default()
};
```

그리고 `subscription`에서 `window::close_requests().map(Message::CloseRequested)`를 구독하면, X 버튼을 눌렀을 때 창이 바로 닫히지 않고 `Message::CloseRequested(id)`가 `update`로 도착합니다.

- 저장되지 않은 변경 사항이 **없으면** `window::close(id)`를 반환해 정상적으로 닫습니다.
- 변경 사항이 **있으면** 해당 창 내부에 확인 배너를 띄우고 사용자가 "저장 안 하고 닫기"를 눌렀을 때 `window::close(id)`를 반환합니다.

> **팁**: `window::close_requests()`는 X 버튼을 눌렀을 때 호출되고, `window::close_events()`는 창이 **실제로 닫힌 직후** 호출됩니다. 두 이벤트를 혼동하지 마세요.

## 15.4 창별 동적 제목·테마 적용하기

`daemon`에서는 `title`과 `theme` 함수도 `window::Id`를 받으므로, 각 창마다 서로 다른 제목과 테마를 자유롭게 적용할 수 있습니다.

```rust
impl NotesApp {
    fn title(&self, window_id: window::Id) -> String {
        self.windows
            .get(&window_id)
            .map(|w| {
                let mark = if w.dirty { " *" } else { "" };
                format!("{}{mark} — 다중 메모", w.title)
            })
            .unwrap_or_else(|| "다중 메모".to_string())
    }

    fn theme(&self, window_id: window::Id) -> Theme {
        self.windows
            .get(&window_id)
            .map(|w| if w.dark_mode { Theme::Dark } else { Theme::Light })
            .unwrap_or(Theme::Dark)
    }
}
```

이 패턴 덕분에 하나의 창은 다크 모드, 다른 창은 라이트 모드로 동시에 열어 두는 것도 몇 줄의 코드만으로 완성됩니다.

## 15.5 실전 예제: 다중 창 스티커 메모 앱

지금까지 배운 모든 요소를 종합해 다중 창 스티커 메모 앱을 만들어 보겠습니다. 다음 기능을 갖추고 있습니다.

1. 시작할 때 첫 번째 메모 창이 자동으로 열립니다.
2. 각 창에서 **새 메모 창 열기**, **항상 위 고정(AlwaysOnTop)**, **테마 전환(Dark/Light)**, **창 닫기** 버튼을 제공합니다.
3. 내용을 수정하면 창 제목에 `*` 표시가 붙고, 닫기 버튼(X)을 눌렀을 때 즉시 닫히지 않고 확인 안내를 표시합니다.
4. 모든 창이 닫히면 `iced::exit()`로 앱이 깔끔하게 종료됩니다.

```rust
use iced::widget::{button, column, container, row, text, text_editor};
use iced::{window, Alignment, Element, Length, Size, Subscription, Task, Theme};
use std::collections::BTreeMap;

fn main() -> iced::Result {
    iced::daemon(NotesApp::title, NotesApp::update, NotesApp::view)
        .subscription(NotesApp::subscription)
        .theme(NotesApp::theme)
        .run_with(NotesApp::new)
}

struct NotesApp {
    windows: BTreeMap<window::Id, NoteWindow>,
    next_number: usize,
}

struct NoteWindow {
    title: String,
    content: text_editor::Content,
    dirty: bool,
    pinned: bool,
    dark_mode: bool,
    confirm_close: bool,
}

impl NoteWindow {
    fn new(number: usize) -> Self {
        Self {
            title: format!("메모 #{number}"),
            content: text_editor::Content::new(),
            dirty: false,
            pinned: false,
            dark_mode: true,
            confirm_close: false,
        }
    }
}

#[derive(Debug, Clone)]
enum Message {
    NewWindow,
    WindowOpened(window::Id),
    CloseRequested(window::Id),
    ForceClose(window::Id),
    CancelClose(window::Id),
    WindowClosed(window::Id),
    EditorAction(window::Id, text_editor::Action),
    TogglePin(window::Id),
    ToggleTheme(window::Id),
    MarkSaved(window::Id),
}

fn default_note_settings() -> window::Settings {
    window::Settings {
        size: Size::new(380.0, 300.0),
        min_size: Some(Size::new(280.0, 200.0)),
        exit_on_close_request: false,
        ..window::Settings::default()
    }
}

impl NotesApp {
    fn new() -> (Self, Task<Message>) {
        let mut app = Self {
            windows: BTreeMap::new(),
            next_number: 1,
        };
        let open_task = app.open_note_window();
        (app, open_task)
    }

    fn open_note_window(&mut self) -> Task<Message> {
        let (id, task) = window::open(default_note_settings());
        self.windows.insert(id, NoteWindow::new(self.next_number));
        self.next_number += 1;
        task.map(Message::WindowOpened)
    }

    fn title(&self, id: window::Id) -> String {
        self.windows
            .get(&id)
            .map(|w| {
                let mark = if w.dirty { " *" } else { "" };
                format!("{}{mark}", w.title)
            })
            .unwrap_or_else(|| "메모".to_string())
    }

    fn theme(&self, id: window::Id) -> Theme {
        self.windows
            .get(&id)
            .map(|w| if w.dark_mode { Theme::Dark } else { Theme::Light })
            .unwrap_or(Theme::Dark)
    }

    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::NewWindow => self.open_note_window(),
            Message::WindowOpened(_id) => Task::none(),
            Message::EditorAction(id, action) => {
                if let Some(win) = self.windows.get_mut(&id) {
                    let is_edit = action.is_edit();
                    win.content.perform(action);
                    if is_edit {
                        win.dirty = true;
                        win.confirm_close = false;
                    }
                }
                Task::none()
            }
            Message::MarkSaved(id) => {
                if let Some(win) = self.windows.get_mut(&id) {
                    win.dirty = false;
                    win.confirm_close = false;
                }
                Task::none()
            }
            Message::TogglePin(id) => {
                if let Some(win) = self.windows.get_mut(&id) {
                    win.pinned = !win.pinned;
                    let level = if win.pinned {
                        window::Level::AlwaysOnTop
                    } else {
                        window::Level::Normal
                    };
                    return window::change_level(id, level);
                }
                Task::none()
            }
            Message::ToggleTheme(id) => {
                if let Some(win) = self.windows.get_mut(&id) {
                    win.dark_mode = !win.dark_mode;
                }
                Task::none()
            }
            Message::CloseRequested(id) => {
                if let Some(win) = self.windows.get_mut(&id) {
                    if win.dirty {
                        win.confirm_close = true;
                        return Task::none();
                    }
                }
                window::close(id)
            }
            Message::CancelClose(id) => {
                if let Some(win) = self.windows.get_mut(&id) {
                    win.confirm_close = false;
                }
                Task::none()
            }
            Message::ForceClose(id) => window::close(id),
            Message::WindowClosed(id) => {
                self.windows.remove(&id);
                if self.windows.is_empty() {
                    return iced::exit();
                }
                Task::none()
            }
        }
    }

    fn subscription(&self) -> Subscription<Message> {
        Subscription::batch([
            window::close_requests().map(Message::CloseRequested),
            window::close_events().map(Message::WindowClosed),
        ])
    }

    fn view(&self, id: window::Id) -> Element<'_, Message> {
        let Some(win) = self.windows.get(&id) else {
            return text("창 상태를 찾을 수 없습니다.").into();
        };

        let pin_label = if win.pinned { "고정 해제" } else { "항상 위" };
        let theme_label = if win.dark_mode { "라이트" } else { "다크" };

        let toolbar = row![
            button("+ 새 창").on_press(Message::NewWindow),
            button("저장 표시").on_press(Message::MarkSaved(id)),
            button(pin_label).on_press(Message::TogglePin(id)),
            button(theme_label).on_press(Message::ToggleTheme(id)),
        ]
        .spacing(8)
        .align_y(Alignment::Center);

        let mut layout = column![toolbar].spacing(10);

        if win.confirm_close {
            let banner = row![
                text("저장하지 않은 변경이 있습니다.").size(13),
                button("닫기").on_press(Message::ForceClose(id)),
                button("취소").on_press(Message::CancelClose(id)),
            ]
            .spacing(8)
            .align_y(Alignment::Center);
            layout = layout.push(container(banner).padding(8));
        }

        let editor = text_editor(&win.content)
            .placeholder("여기에 메모를 입력하세요...")
            .on_action(move |action| Message::EditorAction(id, action))
            .height(Length::Fill);

        layout = layout.push(editor);

        container(layout)
            .padding(12)
            .width(Length::Fill)
            .height(Length::Fill)
            .into()
    }
}
```

이 코드에서 가장 중요한 설계 습관은 **`on_action(move |action| Message::EditorAction(id, action))`**처럼 창별 위젯의 메시지에 항상 `window::Id`를 함께 실어 보내는 것입니다. 이 덕분에 `update`는 수십 개의 창이 동시에 열려 있어도 정확히 어느 창에서 발생한 이벤트인지 헷갈리지 않고 상태를 갱신할 수 있습니다.

## 15.6 자주 하는 실수와 점검 목록

- **`open_task`를 반환하지 않음**: `let (id, task) = window::open(...);`만 호출하고 `Task::none()`을 반환하면 창이 영원히 열리지 않습니다.
- **닫힌 창 상태 미정리**: `window::close_events()`에서 `self.windows.remove(&id)`를 빼먹으면 닫힌 창의 메모 데이터가 메모리에 계속 남습니다.
- **프로그램이 종료되지 않음**: `daemon`은 창이 0개가 되어도 실행을 유지합니다. 원할 때 `iced::exit()` `Task`를 명시적으로 반환해야 합니다.
- **창 생성 직후 `view(id)` 패닉**: `window::open`을 호출한 즉시 `self.windows.insert(id, ...)`를 하지 않고 `WindowOpened(id)`에서만 넣으면, 그 사이에 `view`가 먼저 호출될 수 있습니다.

## 요약

- `iced::daemon`은 시작 시 창을 자동으로 열지 않으며, `window::Id`별로 다른 `view`, `title`, `theme`을 반환하는 다중 창·백그라운드 앱 빌더입니다.
- 창 상태는 `BTreeMap<window::Id, WindowState>`로 관리하고, 각 위젯 메시지에도 `window::Id`를 담아 어느 창에서 온 이벤트인지 명확히 구분합니다.
- `window::open(settings)`로 새 창을 열고 반환된 `Task`를 반드시 `update`에서 반환해야 합니다.
- `window::close_requests()`(`exit_on_close_request: false`)는 닫기를 가로채 확인 UI를 띄울 때, `window::close_events()`는 닫힌 창 상태를 정리하고 필요 시 `iced::exit()`를 호출할 때 사용합니다.
- `window::change_level`, `window::change_mode`, `window::resize`, `window::move_to`, `window::gain_focus` 같은 `Task`로 실행 중인 창을 자유롭게 제어할 수 있습니다.

## 연습문제

1. 다중 메모 앱의 툴바에 "모두 열기 목록" 기능을 추가하거나, `window::gain_focus(other_id)`를 호출해 열려 있는 다른 메모 창으로 바로 전환하는 버튼을 만들어 보세요.
2. `App`에 `settings_window: Option<window::Id>` 필드를 추가하고, `설정` 버튼을 눌렀을 때 이미 설정 창이 열려 있으면 새 창을 열지 않고 기존 창에 `window::gain_focus`만 주도록 싱글톤 설정 창 패턴을 구현해 보세요.
3. `decorations: false`로 타이틀 바가 없는 미니 위젯 창을 만들고, 상단 영역을 클릭·드래그할 때 `window::drag(id)`를 호출해 창을 이동할 수 있게 해 보세요.
4. `Message::TileWindows`를 추가해 현재 열려 있는 모든 창을 `window::move_to`와 `window::resize` `Task::batch`로 가로로 나란히 정렬해 보세요.
5. `iced::daemon`의 `window::close_events()`에서 모든 창이 닫혀도 종료하지 않는 모드와 자동 종료 모드를 상태 플래그(`keep_alive: bool`)로 전환하도록 수정해 보세요.

---

📖 [◀ 이전: 14장. Canvas를 이용한 커스텀 2D 드로잉](ch14-Canvas커스텀드로잉.md) | [목차](00-목차.md) | [다음: 16장. 파일 입출력, 설정 영속성과 에러 처리 ▶](ch16-파일입출력과설정저장.md)
