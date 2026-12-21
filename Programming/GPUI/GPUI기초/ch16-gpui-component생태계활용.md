# 16장. gpui-component 생태계 활용

📖 [◀ 이전: 15장. 다중 창, 메뉴와 오버레이](ch15-다중창메뉴와오버레이.md) | [목차](00-목차.md) | [다음: 17장. 테스트, 디버깅과 배포 ▶](ch17-테스트디버깅과배포.md)

---

15장까지 GPUI의 핵심 원리를 따라오며 직접 버튼, 슬라이더, 리스트, 팝오버, 모달을 만들어 보았습니다. 그런데 실제 업무용 데스크톱 앱을 개발하려다 보면 문득 이런 생각이 듭니다. "한글 IME 조합과 커서 이동·복사/붙여넣기·실행 취소가 완벽히 되는 텍스트 입력창(`Input`), 드래그로 크기를 조절하는 분할 패널, 정렬 가능한 대용량 테이블, 탭 도킹 시스템까지 전부 바닥부터 짜야 할까?"

이 장에서는 왜 GPUI 코어 자체가 저수준 엔진에 집중하는지 이해하고, 현재 GPUI 커뮤니티의 사실상 표준 위젯 라이브러리로 자리 잡은 **`gpui-component`**(Longbridge 제작)를 프로젝트에 통합해 실전 생산성을 극대화하는 방법을 배웁니다.

## 16.1 왜 GPUI 코어에는 표준 위젯이 적을까

GPUI는 처음부터 범용 위젯 툴킷이 아니라 **Zed 에디터를 위한 고성능 렌더링·상태·레이아웃 코어**로 탄생했습니다. 웹 생태계에 비유하면 GPUI는 "브라우저 DOM + Tailwind 엔진 + React 상태 런타임"에 해당하고, `gpui-component`는 그 위에 올라가는 "shadcn/ui + Radix UI + TanStack Table" 같은 컴포넌트 라이브러리 역할을 합니다.

`gpui-component`는 Longbridge 팀이 크로스 플랫폼 금융 트레이딩 데스크톱 앱을 GPUI로 구축하면서 오픈소스로 공개한 라이브러리로, 다음과 같은 특징을 가집니다.

- **60여 종 이상의 실전 데스크톱 위젯**: `Button`, `Input`(IME·선택·다중 줄 지원), `Checkbox`, `Switch`, `Select`, `DatePicker`, `TabBar`, `Notification`, `Dialog`, `Sheet`, `Tooltip`, `Popover`, `ColorPicker`, `Chart` 등.
- **데스크톱 전용 고급 레이아웃**: 크기 조절 분할 패널(`Resizable`), IDE 스타일 도킹 레이아웃(`DockArea`), 가상화 데이터 테이블(`Table`), 가상화 트리(`Tree`).
- **체계적인 테마 시스템**: shadcn/ui 스타일의 시맨틱 컬러 토큰(`background`, `foreground`, `primary`, `muted`, `border`, `danger` 등)과 라이트/다크 모드 즉시 전환.

## 16.2 `gpui-component` 초기 설정과 `Root` 래퍼 구조

`Cargo.toml`에 `gpui`와 호환되는 버전의 `gpui-component`를 추가합니다.

```toml
[dependencies]
gpui = "0.2"
gpui-component = "0.5" # 사용 중인 gpui 버전과 호환되는 최신 버전 지정
```

> **주의**: GPUI 생태계는 빠르게 발전하고 있으므로 `gpui`와 `gpui-component`가 서로 다른 `gpui` 버전을 참조하면 트레이트 불일치 컴파일 오류가 발생합니다. 반드시 `gpui-component`의 공식 `README.md`나 `Cargo.toml`에 명시된 호환 `gpui` 버전을 맞춰 주세요.

`gpui-component`를 사용할 때 꼭 지켜야 하는 초기화 절차는 **두 가지**입니다.

1. `Application::new().run(|cx| { ... })` 안에서 창을 열기 전에 `gpui_component::init(cx);`를 호출합니다. (기본 테마, 키 바인딩, 내장 액션 등록)
2. `cx.open_window(...)`에서 여러분의 메인 뷰를 직접 루트로 반환하지 않고, **`Root::new(view, window, cx)`로 한 번 감싸서** 창 루트로 등록합니다.

```rust
use gpui::*;
use gpui_component::{button::*, ActiveTheme, Root, StyledExt};

struct MyAppView {
    counter: usize,
}

impl MyAppView {
    fn new(_window: &mut Window, _cx: &mut Context<Self>) -> Self {
        Self { counter: 0 }
    }
}

impl Render for MyAppView {
    fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .v_flex()
            .size_full()
            .items_center()
            .justify_center()
            .gap_4()
            .bg(cx.theme().background)
            .text_color(cx.theme().foreground)
            .child(format!("클릭 횟수: {}", self.counter))
            .child(
                Button::new("inc-btn")
                    .primary()
                    .label("카운트 증가")
                    .on_click(cx.listener(|this, _ev, _window, cx| {
                        this.counter += 1;
                        cx.notify();
                    })),
            )
            // Root가 관리하는 모달·시트·알림 오버레이 레이어 렌더링
            .children(Root::render_dialog_layer(window, cx))
            .children(Root::render_sheet_layer(window, cx))
            .children(Root::render_notification_layer(window, cx))
    }
}

fn main() {
    Application::new().run(|cx: &mut App| {
        // 1. gpui-component 전역 초기화 (테마, 단축키, 액션)
        gpui_component::init(cx);

        cx.open_window(WindowOptions::default(), |window, cx| {
            let app_view = cx.new(|cx| MyAppView::new(window, cx));
            // 2. 반드시 Root로 감싸야 Dialog / Sheet / Notification / ContextMenu 동작
            cx.new(|cx| Root::new(app_view, window, cx))
        })
        .expect("창 열기 실패");
    });
}
```

`Root` 래퍼가 있는 이유는 15장에서 배운 오버레이 레이어(`deferred`)를 중앙에서 통합 관리하기 위해서입니다. 어떤 하위 깊은 컴포넌트에서든 `window.open_dialog(...)`나 `window.push_notification(...)`을 호출하면 `Root`가 해당 레이어에 다이얼로그와 토스트 알림을 자동으로 띄워 줍니다.

## 16.3 핵심 무상태·상태 위젯 둘러보기

7장에서 배운 **`RenderOnce`(무상태) vs `Entity<T>` + `Render`(상태 보유)** 구분이 `gpui-component` 전체 설계에 일관되게 반영되어 있습니다.

| 분류 | 대표 위젯 | 사용 패턴 |
| :--- | :--- | :--- |
| **무상태 위젯** (`RenderOnce`) | `Button`, `Checkbox`, `Switch`, `Tag`, `Progress`, `TabBar` | 매 프레임 빌더 메서드로 값과 `on_click` 콜백을 넘겨 렌더링 |
| **상태 위젯** (`State` 엔티티 분리) | `Input`(`InputState`), `Select`(`SelectState`), `Table`(`TableState`) | 초기화 시 `Entity<*State>`를 생성해 보관하고, `cx.subscribe_in`으로 이벤트 수신 |

텍스트 입력, 체크박스, 스위치, 버튼 로딩 상태, 토스트 알림을 한 화면에 조합한 폼 예제를 살펴보겠습니다.

```rust
use gpui::*;
use gpui_component::{
    button::*,
    checkbox::Checkbox,
    input::{Input, InputEvent, InputState},
    notification::Notification,
    switch::Switch,
    ActiveTheme, Root, StyledExt, WindowExt,
};

struct ProjectForm {
    name_input: Entity<InputState>,
    include_readme: bool,
    private_repo: bool,
    submitting: bool,
    _subscriptions: Vec<Subscription>,
}

impl ProjectForm {
    fn new(window: &mut Window, cx: &mut Context<Self>) -> Self {
        // 상태 위젯: InputState 엔티티 생성
        let name_input = cx.new(|cx| {
            InputState::new(window, cx).placeholder("프로젝트 이름을 입력하세요")
        });

        // InputEvent 구독 (값 변경, Enter 키 입력 등)
        let sub = cx.subscribe_in(
            &name_input,
            window,
            |this, _state, event: &InputEvent, window, cx| {
                if let InputEvent::PressEnter { .. } = event {
                    this.submit(window, cx);
                }
            },
        );

        Self {
            name_input,
            include_readme: true,
            private_repo: false,
            submitting: false,
            _subscriptions: vec![sub],
        }
    }

    fn submit(&mut self, window: &mut Window, cx: &mut Context<Self>) {
        let project_name = self.name_input.read(cx).value().to_string();
        if project_name.trim().is_empty() {
            window.push_notification(
                Notification::warning("프로젝트 이름을 입력해 주세요."),
                cx,
            );
            return;
        }

        self.submitting = true;
        cx.notify();

        // 비동기 생성 시뮬레이션 후 성공 알림 표시
        cx.spawn_in(window, async move |this, cx| {
            cx.background_executor()
                .timer(std::time::Duration::from_millis(400))
                .await;

            let _ = this.update_in(cx, |view, window, cx| {
                view.submitting = false;
                window.push_notification(
                    Notification::success(format!("'{project_name}' 프로젝트가 생성되었습니다.")),
                    cx,
                );
                cx.notify();
            });
        })
        .detach();
    }
}

impl Render for ProjectForm {
    fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .v_flex()
            .size_full()
            .p_6()
            .gap_4()
            .bg(cx.theme().background)
            .text_color(cx.theme().foreground)
            .child(div().text_lg().font_semibold().child("새 Rust 프로젝트"))
            // 1. 상태 위젯: InputState 엔티티 참조 전달
            .child(Input::new(&self.name_input))
            // 2. 무상태 위젯: Checkbox & Switch
            .child(
                Checkbox::new("chk-readme")
                    .label("README.md 자동 생성")
                    .checked(self.include_readme)
                    .on_click(cx.listener(|this, checked: &bool, _, cx| {
                        this.include_readme = *checked;
                        cx.notify();
                    })),
            )
            .child(
                div()
                    .h_flex()
                    .items_center()
                    .justify_between()
                    .child("비공개 저장소")
                    .child(
                        Switch::new("sw-private")
                            .checked(self.private_repo)
                            .on_click(cx.listener(|this, checked: &bool, _, cx| {
                                this.private_repo = *checked;
                                cx.notify();
                            })),
                    ),
            )
            // 3. 버튼 변형(primary / ghost / danger) 및 로딩 상태
            .child(
                div()
                    .h_flex()
                    .justify_end()
                    .gap_2()
                    .child(
                        Button::new("reset-btn")
                            .ghost()
                            .label("초기화")
                            .on_click(cx.listener(|this, _, window, cx| {
                                this.name_input.update(cx, |input, cx| {
                                    input.set_value("", window, cx);
                                });
                            })),
                    )
                    .child(
                        Button::new("create-btn")
                            .primary()
                            .loading(self.submitting)
                            .label("프로젝트 생성")
                            .on_click(cx.listener(|this, _, window, cx| {
                                this.submit(window, cx);
                            })),
                    ),
            )
            .children(Root::render_notification_layer(window, cx))
    }
}
```

이 패턴에서 `Input`이 커서 위치, 선택 영역, IME 조합 버퍼, 스크롤 오프셋을 모두 `InputState` 엔티티에 캡슐화해 주기 때문에, 부모 뷰는 단지 `self.name_input.read(cx).value()`로 문자열을 읽고 `InputEvent`만 구독하면 됩니다. `Select` 역시 동일한 구조(`SelectState` + `SelectEvent::Confirm` + `Select::new(&state)`)를 따릅니다. 탭 전환이 필요할 때는 무상태 위젯인 `TabBar`를 다음처럼 간결하게 조합합니다.

```rust
use gpui_component::tab::{Tab, TabBar};

TabBar::new("settings-tabs")
    .selected_index(self.active_tab)
    .on_click(cx.listener(|this, ix: &usize, _, cx| {
        this.active_tab = *ix;
        cx.notify();
    }))
    .child(Tab::new().label("일반"))
    .child(Tab::new().label("편집기"))
    .child(Tab::new().label("단축키"))
```

## 16.4 데스크톱 레이아웃 위젯: Resizable, DockArea, Table

웹과 달리 생산성 데스크톱 앱에서는 사용자가 작업 공간을 자유롭게 나누고 배치할 수 있어야 합니다. `gpui-component`는 이를 위한 세 가지 핵심 레이아웃 위젯을 제공합니다.

### 1. 리사이즈 가능한 분할 패널 (`h_resizable` / `v_resizable`)

사이드바와 본문 사이의 경계선을 마우스로 드래그해 너비나 높이를 조절하는 분할 패널입니다.

```rust
use gpui::*;
use gpui_component::resizable::{h_resizable, resizable_panel, v_resizable};

fn render_workspace(cx: &App) -> impl IntoElement {
    h_resizable("workspace-h-split")
        .child(
            resizable_panel()
                .size(px(240.0))
                .size_range(px(160.0)..px(400.0))
                .child(div().size_full().p_3().child("파일 탐색기")),
        )
        .child(
            resizable_panel().child(
                v_resizable("editor-v-split")
                    .child(resizable_panel().child(div().size_full().p_3().child("코드 에디터")))
                    .child(
                        resizable_panel()
                            .size(px(180.0))
                            .size_range(px(100.0)..px(360.0))
                            .child(div().size_full().p_3().child("하단 터미널 / 출력")),
                    ),
            ),
        )
}
```

### 2. 도킹 레이아웃 (`DockArea`)

VS Code나 IntelliJ, 트레이딩 터미널처럼 탭 패널을 드래그해 상·하·좌·우로 떼어내거나 합칠 수 있는 레이아웃이 필요하다면 `DockArea`를 사용합니다. 각 패널 뷰에 `Panel` 트레이트를 구현한 뒤 `DockItem::tabs(...)`, `DockItem::split(...)`으로 초기 배치를 정의하고 `DockArea`에 전달하면, 드래그 앤 드롭 분할·탭 재배치·패널 확대/축소·레이아웃 직렬화까지 자동으로 지원됩니다.

### 3. 가상화 데이터 테이블 (`Table`)

수만 행의 로그나 재무 데이터를 다중 컬럼으로 보여 줄 때는 `TableDelegate` 트레이트를 구현하고 `Entity<TableState<MyDelegate>>`를 생성합니다. 내부적으로 GPUI의 가상화 스크롤을 활용하므로 컬럼 리사이징, 정렬 헤더, 행 선택, 고정 컬럼(pinned column)을 지원하면서도 120fps에 가까운 스크롤 성능을 유지합니다.

```rust
// TableDelegate의 핵심 메서드 구조
impl TableDelegate for LogTableDelegate {
    fn columns_count(&self, _cx: &App) -> usize { 3 }
    fn rows_count(&self, _cx: &App) -> usize { self.rows.len() }

    fn column(&self, col_ix: usize, _cx: &App) -> &Column {
        &self.columns[col_ix]
    }

    fn render_td(
        &self,
        row_ix: usize,
        col_ix: usize,
        _window: &mut Window,
        _cx: &mut Context<TableState<Self>>,
    ) -> impl IntoElement {
        let row = &self.rows[row_ix];
        match col_ix {
            0 => row.timestamp.clone(),
            1 => row.level.clone(),
            _ => row.message.clone(),
        }
    }
}
```

## 16.5 테마 시스템과 자체 커스텀 컴포넌트의 조화

`gpui-component`의 진가는 **자체 제작한 `div()`나 커스텀 `Element`와 섞어 쓸 때** 드러납니다. `ActiveTheme` 트레이트를 임포트하면 어떤 뷰에서든 `cx.theme()`로 현재 활성 테마의 시맨틱 색상에 접근할 수 있습니다.

```rust
use gpui::*;
use gpui_component::{ActiveTheme, Theme, ThemeMode};

/// gpui-component 테마 토큰을 그대로 따르는 자체 커스텀 상태 카드
#[derive(IntoElement)]
struct StatusCard {
    title: SharedString,
    value: SharedString,
}

impl RenderOnce for StatusCard {
    fn render(self, _window: &mut Window, cx: &mut App) -> impl IntoElement {
        let theme = cx.theme();
        div()
            .flex()
            .flex_col()
            .gap_1()
            .p_4()
            .rounded(theme.radius)
            .bg(theme.secondary)
            .border_1()
            .border_color(theme.border)
            .child(
                div()
                    .text_xs()
                    .text_color(theme.muted_foreground)
                    .child(self.title),
            )
            .child(
                div()
                    .text_xl()
                    .font_weight(FontWeight::BOLD)
                    .text_color(theme.foreground)
                    .child(self.value),
            )
    }
}

/// 버튼 클릭 한 번으로 앱 전체(라이브러리 위젯 + 자체 컴포넌트) 라이트/다크 전환
fn toggle_theme(window: &mut Window, cx: &mut App) {
    let next_mode = if cx.theme().is_dark() {
        ThemeMode::Light
    } else {
        ThemeMode::Dark
    };
    Theme::change(next_mode, Some(window), cx);
}
```

자체 컴포넌트에서도 하드코딩된 `rgb(0x1e293b)` 대신 `cx.theme().background`, `cx.theme().border`, `cx.theme().muted_foreground`, `cx.theme().primary`를 사용하면, 사용자가 다크/라이트 모드를 전환하거나 커스텀 JSON 테마를 불러올 때 라이브러리 위젯과 자체 위젯이 한 몸처럼 일관되게 바뀝니다.

## 16.6 직접 구현 vs 라이브러리 도입 의사결정 기준

실무 프로젝트에서 모든 것을 `gpui-component`에 맡길지, 일부는 직접 구현할지 고민될 때는 다음 기준을 참고하세요.

| 판단 기준 | `gpui-component` 도입 권장 | 순수 GPUI 직접 구현 권장 |
| :--- | :--- | :--- |
| **텍스트 입력(IME, 복사/붙여넣기, 선택)** | 강력 권장 (직접 구현 난이도가 매우 높음) | 특수한 코드 에디터 엔진을 자체 설계할 때만 |
| **복잡한 데스크톱 위젯 (Table, Dock, Select, DatePicker)** | 개발 기간을 수 주 이상 단축 | 요구사항이 아주 단순한 1~2개 컴포넌트뿐일 때 |
| **디자인 자유도와 브랜드 개성** | 테마 토큰·radius·폰트 커스터마이징으로 충분할 때 | 게임 런처·오디오 DAW처럼 완전히 독창적인 UI일 때 |
| **의존성 크기 및 컴파일 시간** | 일반 업무용·생산성 앱에서는 충분히 감수 가능 | 초경량 유틸리티·최소 바이너리가 최우선일 때 |

가장 이상적인 실무 전략은 **하이브리드 접근**입니다. `Input`, `Button`, `Select`, `Resizable`, `Notification`처럼 구현 비용이 크고 표준화된 영역은 `gpui-component`로 빠르게 구축하고, 앱의 핵심 차별화 기능(예: 실시간 파형 캔버스, 커스텀 노드 에디터, 전용 카드 뷰)은 14장에서 배운 커스텀 `Element`와 `cx.theme()` 토큰으로 직접 구현하는 것입니다.

## 요약

- GPUI 코어는 렌더링·레이아웃·상태 엔진에 집중하며, `gpui-component`는 그 위에 실전 데스크톱 위젯과 테마 시스템을 제공하는 커뮤니티 표준 라이브러리입니다.
- `gpui_component::init(cx)` 호출과 창 루트를 `Root::new(view, window, cx)`로 감싸는 두 단계를 거쳐야 다이얼로그·시트·알림·컨텍스트 메뉴가 정상 동작합니다.
- `Button`, `Checkbox`, `Switch` 같은 무상태 위젯은 `RenderOnce` 빌더로, `Input`, `Select`, `Table` 같은 상태 위젯은 `*State` 엔티티와 이벤트 구독(`cx.subscribe_in`) 패턴으로 사용합니다.
- `h_resizable`/`v_resizable`, `DockArea`, `Table`을 활용하면 생산성 데스크톱 앱에 필수적인 분할·도킹·대용량 테이블 UI를 빠르게 완성할 수 있습니다.
- 자체 제작한 컴포넌트에서도 `ActiveTheme`(`cx.theme()`) 토큰을 공유하면 라이브러리 위젯과 자연스럽게 어우러지는 하이브리드 UI를 설계할 수 있습니다.

## 연습문제

1. `gpui-component`를 도입할 때 메인 뷰를 `Root::new(view, window, cx)`로 감싸고 `Root::render_dialog_layer` 등을 호출해야 하는 이유를 15장의 `deferred` 오버레이 개념과 연결해 설명해 보세요.
2. 16.3절의 `ProjectForm`에 `gpui-component`의 `Select` 위젯을 추가하여 프로젝트 템플릿(`"바이너리(bin)"`, `"라이브러리(lib)"`, `"워크스페이스"`)을 선택할 수 있게 확장해 보세요.
3. `h_resizable`과 `v_resizable`을 조합해 왼쪽 파일 트리(초기 220px), 오른쪽 상단 미리보기, 오른쪽 하단 속성 패널로 구성된 3분할 데스크톱 레이아웃을 작성해 보세요.
4. `Theme::change(ThemeMode::Dark / Light, Some(window), cx)`를 호출하는 테마 전환 스위치를 상단 바에 배치하고, 자체 제작한 `StatusCard`(`RenderOnce`)와 `gpui-component`의 `Button`, `Input`이 동시에 색상이 바뀌는 것을 확인해 보세요.
5. 여러분이 만들고 싶은 데스크톱 앱 아이디어를 하나 정해, 어떤 화면 요소는 `gpui-component` 위젯을 쓰고 어떤 핵심 영역은 직접 커스텀 `Element`로 구현할지 아키텍처 설계표를 작성해 보세요.

---

📖 [◀ 이전: 15장. 다중 창, 메뉴와 오버레이](ch15-다중창메뉴와오버레이.md) | [목차](00-목차.md) | [다음: 17장. 테스트, 디버깅과 배포 ▶](ch17-테스트디버깅과배포.md)
