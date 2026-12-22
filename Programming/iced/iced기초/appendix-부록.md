# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: Elm 아키텍처 할 일 관리 앱](ch18-실전프로젝트할일앱.md) | [목차](00-목차.md)

---

이 부록은 iced 0.13+ 개발 시 자주 찾는 핵심 API 치트시트, Rust 대표 GUI 프레임워크 비교(egui / GPUI / Slint / iced), 자주 만나는 문제 해결표, 그리고 공식 참고 자료를 한곳에 정리한 레퍼런스입니다.

---

## A. iced 0.13+ 핵심 API 치트시트

### A.1 앱 진입점 (`iced::application` / `iced::daemon`)

iced 0.13부터는 구버전의 `Sandbox` / `Application` 트레이트 구현 대신 함수형 빌더인 `iced::application`과 `iced::daemon`을 기본으로 사용합니다.

```rust
// 단일 창 앱 (기본)
fn main() -> iced::Result {
    iced::application("앱 제목", App::update, App::view)
        .theme(App::theme)
        .subscription(App::subscription)
        .window_size((800.0, 600.0))
        .font(include_bytes!("../assets/NotoSansKR-Regular.ttf"))
        .default_font(iced::Font::with_name("Noto Sans KR"))
        .run_with(App::new)
}

// 다중 창 / 백그라운드 데몬 앱
fn main() -> iced::Result {
    iced::daemon(App::title, App::update, App::view)
        .theme(App::theme)
        .subscription(App::subscription)
        .run_with(App::new)
}
```

| 메서드 | 설명 |
|---|---|
| `.run()` | `App: Default`일 때 초기 상태만 생성해 실행 |
| `.run_with(App::new)` | `App::new() -> (App, Task<Message>)`로 초기 비동기 작업과 함께 실행 |
| `.theme(App::theme)` | 동적 테마(`Theme`) 지정 |
| `.subscription(App::subscription)` | 타이머, 키보드, 창 이벤트 등 외부 스트림 연결 |
| `.window_size((w, h))` | 초기 창 크기 설정 |
| `.font(bytes)` | 임베딩 폰트 등록 |

### A.2 `Task<Message>` (구 `Command`)

| API | 용도 |
|---|---|
| `Task::none()` | 부수 효과 없음 |
| `Task::done(message)` | 즉시 단일 `Message` 전달 |
| `Task::perform(future, Message::Loaded)` | 비동기 `Future` 실행 후 결과를 `Message`로 변환 |
| `Task::batch([task1, task2])` | 여러 `Task`를 병렬로 실행 |
| `task1.chain(task2)` | `task1` 완료 후 `task2`를 순차 실행 |
| `task.map(OuterMessage::Inner)` | 자식 컴포넌트의 `Task`를 부모 메시지로 변환 |
| `window::open(settings)` | 새 창 열기 (`daemon`에서 주로 사용) |
| `window::close(id)` | 특정 창 닫기 |
| `text_input::focus(id)` | 특정 텍스트 입력 위젯에 포커스 부여 |

### A.3 `Subscription<Message>`

| API | 용도 |
|---|---|
| `Subscription::none()` | 구독 없음 |
| `Subscription::batch([sub1, sub2])` | 여러 구독을 동시에 활성화 |
| `iced::time::every(Duration)` | 주기적인 타이머 이벤트 발생 |
| `iced::keyboard::on_key_press(\|key, mods\| ...)` | 전역 키보드 입력 감지 |
| `iced::window::close_events()` | 창 닫힘 이벤트 수신 |
| `iced::window::events()` | 창 크기 변경, 포커스, 닫기 요청 등 수신 |

### A.4 레이아웃 및 길이(`Length`)

| 상수 / 위젯 | 설명 |
|---|---|
| `Length::Fill` | 부모의 남은 공간을 모두 차지 |
| `Length::FillPortion(n)` | 비율 가중치에 따라 남은 공간 분배 |
| `Length::Shrink` | 자식 콘텐츠의 최소 크기에 맞춤 |
| `Length::Fixed(px)` | 고정 픽셀 크기 |
| `row![...]` / `column![...]` | 가로 / 세로 스택 배치 (`.spacing(px)`, `.padding(px)`) |
| `container(child)` | 여백, 정렬, 배경/테두리 스타일 래퍼 |
| `scrollable(child)` | 콘텐츠가 영역을 넘을 때 스크롤 제공 |
| `horizontal_space()` / `vertical_space()` | 남은 공간을 채우는 빈 스페이서 |

### A.5 자주 쓰는 기본 위젯

| 위젯 | 주요 빌더 메서드 |
|---|---|
| `text("...")` | `.size(px)`, `.color(...)`, `.font(...)`, `.width(...)` |
| `button("...")` | `.on_press(msg)`, `.style(...)`, `.padding(...)` |
| `text_input(placeholder, value)` | `.on_input(msg)`, `.on_submit(msg)`, `.secure(true)` |
| `checkbox(label, is_checked)` | `.on_toggle(msg)` |
| `toggler(is_toggled)` | `.label(...)`, `.on_toggle(msg)` |
| `slider(range, value, on_change)` | `.step(...)`, `.on_release(msg)` |
| `pick_list(options, selected, on_select)` | `.placeholder(...)`, `.width(...)` |
| `progress_bar(range, value)` | `.height(...)` |
| `image(handle)` / `svg(handle)` | `.width(...)`, `.height(...)`, `.content_fit(...)` |
| `canvas(program)` | 커스텀 2D 드로잉 (`Canvas` 트레이트 구현) |

### A.6 주요 `Cargo.toml` 피처 플래그

| 피처 | 역할 |
|---|---|
| `tokio` | `tokio` 비동기 런타임 연동 (`Task::perform`) |
| `smol` | 가벼운 `smol` 런타임 사용 |
| `image` | 래스터 이미지(PNG, JPEG 등) 위젯 활성화 |
| `svg` | SVG 벡터 이미지 위젯 활성화 |
| `canvas` | `Canvas` 2D 드로잉 위젯 활성화 |
| `lazy` | `iced::widget::lazy` 서브트리 메모이제이션 활성화 |
| `advanced` | 커스텀 위젯 제작용 저수준 API 공개 |
| `tiny-skia` | CPU 기반 소프트웨어 렌더러 활성화 |

---

## B. Rust GUI 프레임워크 비교: egui / GPUI / Slint / iced

프로젝트 성격에 따라 적합한 Rust GUI 프레임워크가 다릅니다. 아래 표를 참고해 아키텍처와 요구사항에 맞는 도구를 선택하십시오.

| 비교 항목 | **iced** | **egui** | **GPUI** | **Slint** |
|---|---|---|---|---|
| **패러다임** | Elm 아키텍처 (단방향, 유지 모드) | 즉시 모드 (Immediate Mode) | 하이브리드 (상태 기반 + GPU) | 선언형 DSL(`.slint`) + Rust |
| **상태 관리** | `State → Message → update → view` | 매 프레임 상태 직접 읽고 수정 | `Entity` / `Context` 기반 반응형 | 양방향 프로퍼티 바인딩 |
| **렌더링** | `wgpu` / `tiny-skia` | `glow` / `wgpu` | Metal / Vulkan / DirectX GPU 가속 | Skia / FemtoVG / 소프트웨어 |
| **학습 곡선** | 중간 (Elm 흐름 이해 필요) | 매우 낮음 (빠른 프로토타이핑) | 높음 (고급 Rust·생명주기 활용) | 중간 (`.slint` 문법 학습) |
| **테스트 용이성** | 높음 (`update` 순수 단위 테스트) | 중간 | 중간 | 높음 (UI/로직 분리) |
| **적합한 용도** | 데스크톱 생산성 앱, 대시보드, 도메인 툴 | 개발자 도구, 디버거, 게임 내 UI | 초고속 에디터·복잡한 인터랙티브 앱 | 임베디드 UI, 경량 크로스플랫폼 앱 |

### 선택 가이드

- **명확한 상태 흐름과 테스트 가능성** 이 중요하다면 **iced** 를 선택하십시오.
- **최소한의 보일러플레이트로 빠르게 내부 도구** 를 만들고 싶다면 **egui** 가 가장 유리합니다.
- **수만 줄 코드 에디터 수준의 120fps GPU 렌더링** 이 필요하다면 **GPUI** 를 검토해 보십시오.
- **임베디드 장치나 디자이너와의 UI 협업(DSL 분리)** 이 핵심이라면 **Slint** 가 적합합니다.

---

## C. 자주 만나는 오류와 해결 체크리스트

| 증상 / 오류 메시지 | 흔한 원인 | 해결 방법 |
|---|---|---|
| 한글이 `□□□`로 깨짐 | OS 기본 폰트에 한글 글리프가 없음 | `NotoSansKR-Regular.ttf` 등을 `.font()`와 `.default_font()`에 등록 |
| `there is no reactor running` 패닉 | `tokio` 피처 없이 `tokio::fs` / `sleep` 호출 | `iced = { version = "0.13", features = ["tokio"] }` 활성화 |
| `Message`에 `Clone` 미구현 오류 | `std::io::Error` 등 `!Clone` 타입을 직접 보관 | 에러를 `String` 또는 `Clone` 가능한 열거형으로 변환해 전달 |
| 앱이 창을 닫을 때 설정이 안 저장됨 | 디바운스 대기 중 종료 | 즉시 저장이 필요한 중요 변경은 디바운스 없이 저장하거나 닫기 이벤트에서 플러시 |
| Windows에서 검은 콘솔 창이 같이 뜸 | 기본 서브시스템이 콘솔 | `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` 추가 |
| Debug 빌드에서 스크롤/렌더링이 느림 | 최적화 미적용 | `cargo run --release`로 실제 성능 확인 |

---

## D. 참고 자료

### 공식 문서 및 저장소

- **iced 공식 웹사이트**: https://iced.rs/
- **iced 공식 GitHub 저장소 (예제 포함)**: https://github.com/iced-rs/iced
- **iced API 문서 (docs.rs)**: https://docs.rs/iced/latest/iced/
- **Elm 아키텍처 가이드**: https://guide.elm-lang.org/architecture/

### 함께 사용하는 핵심 Rust 크레이트

- **serde / serde_json**: https://serde.rs/ — 구조체 직렬화 및 역직렬화
- **tokio**: https://tokio.rs/ — 비동기 런타임 및 파일/타이머 API
- **directories**: https://docs.rs/directories/ — 크로스플랫폼 설정·데이터 디렉터리
- **rfd**: https://docs.rs/rfd/ — 네이티브 비동기 파일 대화상자
- **thiserror**: https://docs.rs/thiserror/ — 도메인 에러 열거형 매크로

### 이 저장소의 연관 도서

- [Rust 기초부터 응용까지](../../Languages/Rust/Rust기초/00-목차.md)
- [egui (Rust)](../../egui/egui기초/00-목차.md)
- [GPUI (Rust)](../../GPUI/GPUI기초/00-목차.md)

---

📖 [◀ 이전: 18장. 실전 프로젝트: Elm 아키텍처 할 일 관리 앱](ch18-실전프로젝트할일앱.md) | [목차](00-목차.md)
