# 12장. Task로 비동기 작업 실행하기

📖 [◀ 이전: 11장. 대규모 앱을 위한 화면/컴포넌트 분리](ch11-컴포넌트분리.md) | [목차](00-목차.md) | [다음: 13장. Subscription으로 타이머·키보드 이벤트 받기 ▶](ch13-Subscription이벤트.md)

---

GUI 앱의 `update` 함수는 반드시 **즉시 반환**되어야 합니다. 만약 `update` 안에서 `std::thread::sleep`을 호출하거나 동기 HTTP 요청·대용량 파일 읽기를 수행하면, 작업이 끝날 때까지 창 전체가 멈추고(freezing) 클릭이나 다시 그리기가 전혀 이루어지지 않습니다.

iced는 이런 **부수 효과(Side Effect)**를 순수한 `update` 로직 밖에서 안전하게 실행하기 위해 **`Task<Message>`** 타입을 제공합니다. (iced 0.12 이전 버전에서 사용하던 `Command`가 iced 0.13에서 더 직관적이고 조합하기 쉬운 `Task`로 통합·개편되었습니다.)

---

## 1. iced의 부수 효과 모델: `Task`와 `Subscription`

iced에서 외부 세계와 상호작용하는 수단은 크게 두 가지입니다.

![Task와 Subscription 부수 효과 흐름](images/ch12-task-subscription.svg)

| 구분 | `Task<Message>` | `Subscription<Message>` |
| :--- | :--- | :--- |
| 성격 | **일회성** 명령 (One-Shot) | **지속적인** 이벤트 스트림 (Stream) |
| 반환 위치 | `update()` 또는 초기화 함수 `App::new()` | `subscription()` |
| 실행 종료 | 작업 완료 시 메시지를 1회(또는 유한 횟수) 전달하고 종료 | 조건이 바뀌거나 앱이 종료될 때까지 계속 메시지 방출 |
| 대표 사례 | HTTP 요청, 파일 읽기/쓰기, 클립보드, 창 제어 | 주기적 타이머, 키보드/마우스 이벤트, WebSocket |

이 장에서는 일회성 비동기 작업인 **`Task`**를 집중적으로 다루고, 13장에서 `Subscription`을 이어서 살펴봅니다.

---

## 2. 비동기 런타임(`tokio`) 활성화하기

`Task::perform`이나 `Task::future`로 `async` 블록을 실행하려면 `Cargo.toml`에서 비동기 런타임 피처를 켜야 합니다. Rust 생태계에서 가장 보편적인 조합은 `tokio`입니다.

```toml
[dependencies]
iced = { version = "0.13", features = ["tokio"] }
tokio = { version = "1", features = ["time"] }
```

> **참고**: HTTP 클라이언트(`reqwest`)처럼 Tokio 런타임을 요구하는 크레이트를 함께 사용할 때는 반드시 `features = ["tokio"]`를 활성화해야 합니다. `smol`을 선호한다면 `features = ["smol"]`을 선택할 수 있습니다.

---

## 3. `update`에서 `Task<Message>` 반환하기

이전 장까지 우리가 작성한 `update`는 `()`를 반환했습니다. 이제 `update`의 반환 타입을 `Task<Message>`로 바꾸면, iced는 앱 상태 갱신이 끝난 뒤 반환된 `Task`를 백그라운드 비동기 런타임에서 실행합니다.

앱 **시작 시점**에도 초기 `Task`(예: 설정 파일 로드, 첫 API 데이터 가져오기)를 실행하고 싶다면 `.run()` 대신 **`.run_with(App::new)`**를 사용합니다.

```rust
use iced::Task;

pub fn main() -> iced::Result {
    iced::application("Task 기본 예제", App::update, App::view)
        .run_with(App::new)
}

struct App {
    status: String,
}

#[derive(Debug, Clone)]
enum Message {
    InitDone(String),
}

impl App {
    fn new() -> (Self, Task<Message>) {
        let state = Self {
            status: String::from("초기화 중..."),
        };

        let init_task = Task::perform(
            async {
                tokio::time::sleep(std::time::Duration::from_secs(1)).await;
                String::from("초기 데이터 로드 완료")
            },
            Message::InitDone,
        );

        (state, init_task)
    }

    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::InitDone(text) => {
                self.status = text;
                Task::none()
            }
        }
    }

    fn view(&self) -> iced::Element<'_, Message> {
        iced::widget::text(&self.status).into()
    }
}
```

---

## 4. 핵심 `Task` 생성자와 조합자

`Task`는 함수형 파이프라인처럼 생성·변환·결합할 수 있는 풍부한 메서드를 제공합니다.

| 메서드 | 역할 |
| :--- | :--- |
| `Task::none()` | 아무 작업도 하지 않는 빈 태스크 반환 |
| `Task::done(msg)` | 즉시 지정한 `msg`를 `update`로 다시 전달 |
| `Task::perform(future, f)` | `future`를 실행한 결과 `T`에 함수 `f: FnOnce(T) -> Message`를 적용해 메시지로 전달 |
| `Task::future(future)` | 이미 `Message`를 반환하는 `future`를 그대로 실행 |
| `Task::batch(iter)` | 여러 `Task`를 **동시에(병렬로)** 실행 |
| `task1.chain(task2)` | `task1`이 끝난 뒤 `task2`를 **순차적으로** 실행 |
| `task.map(f)` | `Task<A>`를 `Task<B>`로 변환 (11장의 컴포넌트 분리에 필수) |
| `task.discard()` | 출력값을 버리고 `Task<T>`를 `Task<U>`(결과 없음)로 변환 |

### 4.1 `Task::batch`로 동시 실행하기

대시보드 화면을 열 때 사용자 프로필과 최근 알림을 동시에 불러오고 싶다면 `Task::batch`를 사용합니다.

```rust
use iced::Task;

#[derive(Debug, Clone)]
enum Message {
    ProfileLoaded(String),
    NotificationsLoaded(usize),
}

fn load_dashboard() -> Task<Message> {
    let profile_task = Task::perform(fetch_profile(), Message::ProfileLoaded);
    let notif_task = Task::perform(fetch_notification_count(), Message::NotificationsLoaded);

    Task::batch([profile_task, notif_task])
}

async fn fetch_profile() -> String {
    tokio::time::sleep(std::time::Duration::from_millis(600)).await;
    String::from("홍길동")
}

async fn fetch_notification_count() -> usize {
    tokio::time::sleep(std::time::Duration::from_millis(900)).await;
    3
}
```

### 4.2 `chain`으로 순차 실행하기

먼저 A 작업이 끝난 뒤에 B 작업을 실행해야 한다면 `.chain(...)`으로 이어 붙입니다.

```rust
let sequential = Task::done(Message::Step1)
    .chain(Task::perform(do_step_2(), Message::Step2Done));
```

---

## 5. 비동기 상태 모델링과 오류 처리

실전 비동기 UI에서는 단순히 `Option<T>`나 `bool` 플래그 여러 개를 섞어 쓰면 "로딩 중이면서 동시에 에러 메시지도 보이는" 불가능한 상태가 생기기 쉽습니다. Rust의 **열거형**으로 상태를 배타적으로 모델링하면 이런 버그를 컴파일 시점에 원천 차단할 수 있습니다.

```rust
#[derive(Debug, Clone)]
enum LoadState<T> {
    Idle,
    Loading,
    Ready(T),
    Failed(String),
}
```

이 패턴을 쓰면 `view()`의 `match &self.data` 문이 모든 경우의 수를 빠짐없이 처리하도록 강제됩니다.

### `Message`에 `Result<T, String>`을 담는 이유

iced의 `Message` 타입은 보통 `Clone`과 `Debug`를 요구합니다. 그런데 `reqwest::Error`나 `std::io::Error`처럼 많은 외부 에러 타입은 `Clone`을 구현하지 않습니다. 따라서 `Task::perform` 내부에서 에러를 **`String`**(또는 `Arc<Error>`)으로 변환해 `Result<T, String>`으로 감싸 메시지에 담는 것이 가장 실용적인 패턴입니다.

---

## 6. 진행 중인 작업 취소하기 (`abortable`)

사용자가 검색어를 빠르게 입력하거나 "취소" 버튼을 눌렀을 때, 이미 시작된 오래된 비동기 작업을 중단해야 하는 경우가 많습니다. iced 0.13의 `Task::abortable()`은 취소 가능한 새 `Task`와 **`task::Handle`**을 함께 반환합니다.

```rust
use iced::task::{self, Task};

struct SearchApp {
    running: Option<task::Handle>,
}

#[derive(Debug, Clone)]
enum Message {
    StartSearch,
    CancelSearch,
    SearchFinished(String),
}

impl SearchApp {
    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::StartSearch => {
                // 이전 작업이 남아 있다면 먼저 취소
                if let Some(handle) = self.running.take() {
                    handle.abort();
                }

                let (task, handle) = Task::perform(
                    async {
                        tokio::time::sleep(std::time::Duration::from_secs(3)).await;
                        String::from("검색 결과 42건")
                    },
                    Message::SearchFinished,
                )
                .abortable();

                self.running = Some(handle);
                task
            }
            Message::CancelSearch => {
                if let Some(handle) = self.running.take() {
                    handle.abort();
                }
                Task::none()
            }
            Message::SearchFinished(_result) => {
                self.running = None;
                Task::none()
            }
        }
    }
}
```

> **팁**: `handle.abort_on_drop()`을 호출해 두면, 앱 상태(`struct`)나 화면이 드롭될 때 실행 중이던 `Task`가 자동으로 취소되어 리소스 누수와 불필요한 백그라운드 작업을 막을 수 있습니다.

---

## 7. 종합 예제: 로딩·성공·실패·취소를 갖춘 비동기 페치 앱

`reqwest` 없이도 `tokio::time::sleep`으로 네트워크 지연과 간헐적 오류를 시뮬레이션해 바로 실행해 볼 수 있는 완전한 예제입니다.

```rust
use std::time::Duration;

use iced::task::{self, Task};
use iced::widget::{button, column, container, row, text};
use iced::{Alignment, Element, Length, Theme};

pub fn main() -> iced::Result {
    iced::application("Task 비동기 작업 데모", FetchApp::update, FetchApp::view)
        .theme(|_| Theme::TokyoNight)
        .window_size((520.0, 340.0))
        .run_with(FetchApp::new)
}

#[derive(Debug, Clone)]
enum LoadState {
    Idle,
    Loading,
    Ready(String),
    Failed(String),
}

struct FetchApp {
    state: LoadState,
    request_count: u32,
    active_task: Option<task::Handle>,
}

#[derive(Debug, Clone)]
enum Message {
    FetchPressed,
    CancelPressed,
    FetchFinished(Result<String, String>),
}

impl FetchApp {
    fn new() -> (Self, Task<Message>) {
        (
            Self {
                state: LoadState::Idle,
                request_count: 0,
                active_task: None,
            },
            Task::none(),
        )
    }

    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::FetchPressed => {
                if let Some(handle) = self.active_task.take() {
                    handle.abort();
                }

                self.request_count += 1;
                self.state = LoadState::Loading;
                let attempt = self.request_count;

                let (task, handle) = Task::perform(simulate_fetch(attempt), Message::FetchFinished)
                    .abortable();

                self.active_task = Some(handle);
                task
            }
            Message::CancelPressed => {
                if let Some(handle) = self.active_task.take() {
                    handle.abort();
                }
                self.state = LoadState::Idle;
                Task::none()
            }
            Message::FetchFinished(result) => {
                self.active_task = None;
                self.state = match result {
                    Ok(data) => LoadState::Ready(data),
                    Err(err) => LoadState::Failed(err),
                };
                Task::none()
            }
        }
    }

    fn view(&self) -> Element<'_, Message> {
        let is_loading = matches!(self.state, LoadState::Loading);

        let status_view: Element<'_, Message> = match &self.state {
            LoadState::Idle => text("버튼을 눌러 데이터를 불러오세요.").into(),
            LoadState::Loading => text("서버에서 데이터를 불러오는 중...").style(text::primary).into(),
            LoadState::Ready(data) => text(data).style(text::success).into(),
            LoadState::Failed(err) => text(format!("오류: {err}")).style(text::danger).into(),
        };

        let fetch_btn = if is_loading {
            button("요청 중...").style(button::primary)
        } else {
            button("데이터 불러오기")
                .on_press(Message::FetchPressed)
                .style(button::primary)
        };

        let cancel_btn = if is_loading {
            button("취소")
                .on_press(Message::CancelPressed)
                .style(button::danger)
        } else {
            button("취소").style(button::secondary)
        };

        let content = column![
            text("비동기 Task 예제").size(24),
            status_view,
            row![fetch_btn, cancel_btn]
                .spacing(12)
                .align_y(Alignment::Center),
            text(format!("누적 요청 횟수: {}회", self.request_count))
                .size(13)
                .style(text::secondary),
        ]
        .spacing(18)
        .align_x(Alignment::Center);

        container(content)
            .width(Length::Fill)
            .height(Length::Fill)
            .center_x(Length::Fill)
            .center_y(Length::Fill)
            .into()
    }
}

async fn simulate_fetch(attempt: u32) -> Result<String, String> {
    tokio::time::sleep(Duration::from_millis(1800)).await;

    // 3번째마다 의도적으로 오류를 반환해 실패 경로를 확인
    if attempt % 3 == 0 {
        Err(String::from("네트워크 시간 초과 (시뮬레이션)"))
    } else {
        Ok(format!("요청 #{attempt} 응답: 사용자 128명, 활성 세션 19개"))
    }
}
```

### 자주 하는 실수

- **블로킹 I/O를 `async` 블록 안에서 그대로 실행**: `std::fs::read_to_string`이나 CPU 집약적인 루프를 `async` 블록 안에 그냥 넣으면 비동기 워커 스레드를 막을 수 있습니다. 파일 I/O는 `tokio::fs`를, 무거운 계산은 `tokio::task::spawn_blocking`을 사용하세요.
- **실행 중인 요청 중복 허용**: 로딩 중일 때 버튼을 비활성화(`on_press` 생략)하거나, 새 요청 전에 이전 `handle.abort()`를 호출하지 않으면 늦게 도착한 이전 응답이 최신 상태를 덮어쓰는 경쟁 상태(race condition)가 발생할 수 있습니다.
- **에러 타입에 `Clone`이 없어 컴파일 실패**: `Result<T, String>`처럼 `Clone`을 구현한 타입으로 변환해 메시지에 담으세요.

---

## 요약

- iced 0.13+에서 `Task<Message>`(구 `Command`)는 HTTP 요청, 파일 I/O 같은 **일회성 비동기 부수 효과**를 표현합니다.
- `Cargo.toml`에 `features = ["tokio"]`를 켜고, `update(&mut self, msg: Message) -> Task<Message>`와 `.run_with(App::new)`로 태스크를 실행합니다.
- `Task::none`, `Task::done`, `Task::perform`, `Task::batch`, `Task::chain`, `Task::map`을 조합해 복잡한 비동기 흐름을 선언적으로 구성합니다.
- `enum LoadState<T>`로 로딩·성공·실패 상태를 명확히 분리하고, `abortable()`과 `task::Handle`로 취소 및 경쟁 상태를 안전하게 관리합니다.

## 연습문제

1. `simulate_fetch` 대신 `Task::batch`를 사용해 3개의 서로 다른 API 응답(서로 다른 지연 시간: 500ms, 1200ms, 2000ms)을 동시에 불러오고, 각 결과가 도착하는 순서대로 화면에 갱신되는 대시보드를 만들어 보세요.
2. 검색어 `text_input`에 글자를 입력할 때마다 300ms 지연 후 검색 `Task`를 실행하되, 새 글자가 입력되면 이전 `task::Handle`을 `abort()`하는 디바운스(debounce) 검색기를 구현해 보세요.
3. `LoadState::Failed` 상태에서 바로 재시도할 수 있는 "다시 시도" 버튼을 추가해 보세요.
4. `tokio::fs::read_to_string`을 사용해 로컬 텍스트 파일을 비동기로 읽어 화면에 표시하는 간단한 파일 뷰어를 작성해 보세요. (파일이 없을 때 오류 메시지를 보여 주도록 처리하세요.)
5. 11장에서 만든 `Action` 패턴과 결합해, 자식 화면이 `Action::Run(Task<ChildMessage>)`을 반환하면 부모가 `.map(Message::Child)`로 변환해 반환하도록 리팩터링해 보세요.

---

📖 [◀ 이전: 11장. 대규모 앱을 위한 화면/컴포넌트 분리](ch11-컴포넌트분리.md) | [목차](00-목차.md) | [다음: 13장. Subscription으로 타이머·키보드 이벤트 받기 ▶](ch13-Subscription이벤트.md)
