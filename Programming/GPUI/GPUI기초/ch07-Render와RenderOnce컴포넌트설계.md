# 7장. Render와 RenderOnce 컴포넌트 설계

📖 [◀ 이전: 6장. Entity와 상태 관리](ch06-Entity와상태관리.md) | [목차](00-목차.md) | [다음: 8장. 관찰(observe)과 이벤트 구독(subscribe) ▶](ch08-관찰과이벤트구독.md)

---

6장에서 상태를 보관하는 `Entity<T>`를 익혔다면, 이제 UI를 **어떻게 조각내고 재사용 가능한 컴포넌트로 조립할 것인가**를 고민할 차례입니다. 버튼, 배지, 카드처럼 값만 받아서 화면에 그려 주면 끝나는 단순한 UI 조각까지 모두 `Entity<T>`로 만들면 불필요한 슬롯 할당과 수명 관리 부담만 늘어납니다. 반대로 입력창, 사이드바, 탭 패널처럼 자체 상태와 이벤트 구독을 유지해야 하는 영역을 단순 함수로만 떼어 내면 코드가 금세 얽혀 버립니다.

GPUI는 이 문제를 해결하기 위해 **`Render`**와 **`RenderOnce`**라는 두 가지 명확한 컴포넌트 축을 제공합니다. 이 장에서는 두 트레이트의 차이를 정확히 비교하고, 빌더 패턴·`ParentElement`·`Styled` 구현, 자식 뷰 조합, `AnyElement` 조건부 분기까지 실무 수준의 컴포넌트 설계 기법을 익힙니다.

---

## 7.1 `Render` 뷰 vs `RenderOnce` 컴포넌트

GPUI에서 화면에 그릴 수 있는 커스텀 UI 단위는 크게 두 종류로 나뉩니다.

1. **상태를 유지하는 뷰 (`Render` + `Entity<T>`)**: `App` 저장소에 엔티티로 등록되어 프레임이 바뀌어도 살아남습니다. 자체 필드 상태, 포커스 핸들, 이벤트 구독(`Subscription`)을 보관하고, 상태가 바뀔 때 `cx.notify()`로 다시 그려집니다.
2. **매 프레임 소비되는 무상태 컴포넌트 (`RenderOnce` + `#[derive(IntoElement)]`)**: 일반 Rust 구조체로 매 프레임 `render()` 안에서 즉석으로 생성되어 한 번 그려지고(`self`를 값으로 소비) 즉시 사라집니다. 버튼, 태그, 아바타, 카드, 툴팁 같은 재사용 UI 부품에 이상적입니다.

두 방식의 차이를 한눈에 정리하면 다음과 같습니다.

| 비교 항목 | `Render` (Stateful View) | `RenderOnce` (Stateless Component) |
| --- | --- | --- |
| 핵심 트레이트 | `impl Render for MyView` | `#[derive(IntoElement)]` + `impl RenderOnce for MyComp` |
| `render` 시그니처 | `fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement` | `fn render(self, window: &mut Window, cx: &mut App) -> impl IntoElement` |
| 수명 | `Entity<T>`로서 여러 프레임에 걸쳐 유지됨 | 매 프레임 생성되어 `render(self, ...)` 호출 시 소비됨 |
| 자체 상태 보관 | 가능 (구조체 필드 + `cx.notify()`) | 불가 (생성 시 전달받은 props만 사용) |
| 이벤트 구독 / 포커스 | `cx.observe`, `cx.subscribe`, `FocusHandle` 보관 가능 | 직접 보관 불가 (필요시 외부에서 콜백이나 핸들을 주입) |
| 컨텍스트 | `&mut Context<Self>` (`cx.listener` 사용 가능) | `&mut App` (전역 테마 읽기 등 가능) |
| 대표적인 용도 | 앱 루트, 사이드바, 에디터 패널, 검색창, 폼 뷰 | `Button`, `Badge`, `Card`, `Icon`, `Avatar`, `Divider` |

> **참고**: `Render`를 구현한 `Entity<T>`를 부모의 `.child(...)`에 넣을 수 있는 이유는 GPUI가 `Entity<V>` (`V: Render`)에 대해 자동으로 `IntoElement`를 구현해 두었기 때문입니다. 반면 `RenderOnce` 구조체는 `#[derive(IntoElement)]` 매크로를 붙여야 `.child(...)`에 바로 전달할 수 있습니다.

---

## 7.2 `RenderOnce` 컴포넌트 작성법

`RenderOnce` 컴포넌트는 **매 프레임 값으로 생성되고 소비**되므로, Rust의 빌더 패턴(Builder Pattern)과 놀라울 만큼 잘 어울립니다. `div().px_4().bg(...)`처럼 메서드 체이닝으로 속성을 설정하는 인터페이스를 직접 설계할 수 있습니다.

### 기본 `RenderOnce`와 빌더 패턴: `Badge`

먼저 상태 라벨을 표시하는 `Badge` 컴포넌트를 만들어 보겠습니다.

```rust
use gpui::{
    div, prelude::*, px, rgb, App, IntoElement, RenderOnce, SharedString, Window,
};

#[derive(Clone, Copy, Default)]
pub enum BadgeVariant {
    #[default]
    Neutral,
    Success,
    Warning,
    Danger,
}

#[derive(IntoElement)]
pub struct Badge {
    label: SharedString,
    variant: BadgeVariant,
}

impl Badge {
    pub fn new(label: impl Into<SharedString>) -> Self {
        Self {
            label: label.into(),
            variant: BadgeVariant::default(),
        }
    }

    pub fn variant(mut self, variant: BadgeVariant) -> Self {
        self.variant = variant;
        self
    }

    pub fn success(self) -> Self {
        self.variant(BadgeVariant::Success)
    }

    pub fn danger(self) -> Self {
        self.variant(BadgeVariant::Danger)
    }
}

impl RenderOnce for Badge {
    fn render(self, _window: &mut Window, _cx: &mut App) -> impl IntoElement {
        let (bg, fg) = match self.variant {
            BadgeVariant::Neutral => (rgb(0x334155), rgb(0xe2e8f0)),
            BadgeVariant::Success => (rgb(0x14532d), rgb(0x86efac)),
            BadgeVariant::Warning => (rgb(0x713f12), rgb(0xfde047)),
            BadgeVariant::Danger => (rgb(0x7f1d1d), rgb(0xfca5a5)),
        };

        div()
            .inline_flex().items_center().px_2().py(px(2.0)).rounded_full()
            .text_xs().font_weight(gpui::FontWeight::SEMIBOLD)
            .bg(bg).text_color(fg)
            .child(self.label)
    }
}
```

사용하는 쪽에서는 아주 간결하게 쓸 수 있습니다.

```rust
div()
    .flex()
    .gap_2()
    .child(Badge::new("초안"))
    .child(Badge::new("배포됨").success())
    .child(Badge::new("오류 2건").danger())
```

`label` 인자에 `String` 대신 `impl Into<SharedString>`을 받은 점에 주목하십시오. 이렇게 하면 정적 문자열 리터럴(`"초안"`)은 힙 할당 없이 제로 카피로 들어가고, 동적으로 만든 `String`도 그대로 `.into()`로 변환되어 호출 측의 편의성과 성능을 모두 잡을 수 있습니다.

### 클릭 콜백을 받는 `RenderOnce`: `Button`

무상태 컴포넌트라도 클릭 이벤트를 받아야 하는 경우가 많습니다. 이때는 **고유 ID(`ElementId`)**와 **클릭 클로저(`Box<dyn Fn(&ClickEvent, &mut Window, &mut App) + 'static>`)**를 필드로 받으면 됩니다.

```rust
use gpui::{
    div, prelude::*, rgb, App, ClickEvent, ElementId, IntoElement, RenderOnce,
    SharedString, Window,
};

#[derive(Clone, Copy, Default)]
pub enum ButtonKind {
    #[default]
    Secondary,
    Primary,
    Ghost,
}

#[derive(IntoElement)]
pub struct Button {
    id: ElementId,
    label: SharedString,
    kind: ButtonKind,
    disabled: bool,
    on_click: Option<Box<dyn Fn(&ClickEvent, &mut Window, &mut App) + 'static>>,
}

impl Button {
    pub fn new(id: impl Into<ElementId>, label: impl Into<SharedString>) -> Self {
        Self {
            id: id.into(),
            label: label.into(),
            kind: ButtonKind::default(),
            disabled: false,
            on_click: None,
        }
    }

    pub fn primary(mut self) -> Self {
        self.kind = ButtonKind::Primary;
        self
    }

    pub fn ghost(mut self) -> Self {
        self.kind = ButtonKind::Ghost;
        self
    }

    pub fn disabled(mut self, disabled: bool) -> Self {
        self.disabled = disabled;
        self
    }

    pub fn on_click(
        mut self,
        handler: impl Fn(&ClickEvent, &mut Window, &mut App) + 'static,
    ) -> Self {
        self.on_click = Some(Box::new(handler));
        self
    }
}

impl RenderOnce for Button {
    fn render(self, _window: &mut Window, _cx: &mut App) -> impl IntoElement {
        let (bg, hover_bg, text_color) = match self.kind {
            ButtonKind::Primary => (rgb(0x2563eb), rgb(0x3b82f6), rgb(0xffffff)),
            ButtonKind::Secondary => (rgb(0x334155), rgb(0x475569), rgb(0xf1f5f9)),
            ButtonKind::Ghost => (rgb(0x0f172a), rgb(0x1e293b), rgb(0xcbd5e1)),
        };

        div()
            .id(self.id)
            .px_3().py_1p5().rounded_md()
            .text_sm().font_weight(gpui::FontWeight::MEDIUM)
            .bg(bg).text_color(text_color)
            .when(self.disabled, |el| el.opacity(0.45).cursor_not_allowed())
            .when(!self.disabled, |el| {
                el.cursor_pointer()
                    .hover(|s| s.bg(hover_bg))
                    .when_some(self.on_click, |el, handler| {
                        el.on_click(move |event, window, cx| handler(event, window, cx))
                    })
            })
            .child(self.label)
    }
}
```

여기서 `.on_click(...)`은 `StatefulInteractiveElement` 트레이트의 메서드이므로 반드시 `.id(self.id)`가 선행되어야 합니다. 또한 `.when(...)`과 `.when_some(...)`(GPUI의 `FluentBuilder` 트레이트)을 활용하면 비활성화 상태와 콜백 유무를 깔끔하게 분기할 수 있습니다.

### `ParentElement`와 `Styled` 구현으로 컨테이너 컴포넌트 만들기: `Card`

직접 만든 컴포넌트에도 `div()`처럼 `.child(...)`, `.children(...)`, `.w_full()`, `.p_6()` 같은 체이닝 메서드를 붙이고 싶다면 **`ParentElement`**와 **`Styled`** 트레이트를 구현합니다.

```rust
use gpui::{
    div, prelude::*, rgb, AnyElement, App, IntoElement, ParentElement, Refineable,
    RenderOnce, SharedString, StyleRefinement, Styled, Window,
};
use smallvec::SmallVec;

#[derive(IntoElement)]
pub struct Card {
    title: Option<SharedString>,
    style: StyleRefinement,
    children: SmallVec<[AnyElement; 2]>,
}

impl Card {
    pub fn new() -> Self {
        Self {
            title: None,
            style: StyleRefinement::default(),
            children: SmallVec::new(),
        }
    }

    pub fn title(mut self, title: impl Into<SharedString>) -> Self {
        self.title = Some(title.into());
        self
    }
}

/// .child(...)와 .children(...)을 자동으로 지원합니다.
impl ParentElement for Card {
    fn extend(&mut self, elements: impl IntoIterator<Item = AnyElement>) {
        self.children.extend(elements);
    }
}

/// .w_full(), .mt_4(), .bg(...) 등 모든 Styled 메서드를 자동으로 지원합니다.
impl Styled for Card {
    fn style(&mut self) -> &mut StyleRefinement {
        &mut self.style
    }
}

impl RenderOnce for Card {
    fn render(self, _window: &mut Window, _cx: &mut App) -> impl IntoElement {
        let mut container = div()
            .flex().flex_col().gap_3().p_4()
            .rounded_lg().border_1().border_color(rgb(0x334155)).bg(rgb(0x1e293b));

        // 호출자가 지정한 외부 스타일(.w_full(), .bg(...) 등)을 기본 스타일 위에 덮어씁니다.
        container.style().refine(&self.style);

        container
            .when_some(self.title, |el, title| {
                el.child(
                    div()
                        .text_sm().font_weight(gpui::FontWeight::SEMIBOLD)
                        .text_color(rgb(0x94a3b8))
                        .child(title),
                )
            })
            .children(self.children)
    }
}
```

`StyleRefinement`는 "명시적으로 설정된 스타일 속성만 덮어쓰는" GPUI의 스타일 병합 구조체입니다. `container.style().refine(&self.style)`을 호출하면 `Card`가 기본적으로 제공하는 `p_4()`, `rounded_lg()`는 유지하면서도, 호출자가 지정한 `.w_full()`이나 `.bg(rgb(0x0f172a))`만 정확히 덮어씌워집니다.

---

## 7.3 `Render` 뷰 작성법과 자식 뷰 조합

이제 상태를 유지하는 `Render` 뷰를 여러 개 조합하는 방법을 보겠습니다. 가장 중요한 규칙은 단 하나입니다.

> **절대 `render()` 메서드 안에서 `cx.new(...)`로 자식 뷰를 매번 생성하지 마십시오!**

초보자가 가장 자주 저지르는 실수부터 확인해 봅시다.

```rust
// 잘못된 안티패턴: render() 호출 때마다 새 Entity가 생성됨!
impl Render for BrokenApp {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        // 매 프레임마다 기존 상태가 초기화되고, 이전 Entity가 파괴되었다가 다시 생성됩니다.
        let sidebar = cx.new(|_| SidebarView::new());
        div().flex().child(sidebar)
    }
}
```

`render()`는 마우스를 올리거나 창 크기를 바꾸거나 상태가 갱신될 때마다 초당 수십 번도 호출될 수 있습니다. 그 안에서 `cx.new(...)`를 호출하면:

- 자식 뷰가 들고 있던 선택 항목, 스크롤 위치, 입력 중인 텍스트가 매 프레임 날아갑니다.
- 자식 뷰가 등록한 구독이나 포커스가 계속 끊기고 새로 맺어집니다.

### 올바른 패턴: 부모 뷰 생성 시점에 자식 `Entity<ChildView>`를 필드로 보관

자식 뷰는 부모 뷰의 `new(...)` 생성자(또는 항목이 추가되는 이벤트 핸들러)에서 한 번만 `cx.new(...)`로 만들고, 부모 구조체의 필드에 `Entity<ChildView>`로 보관합니다. 그리고 `render()`에서는 **`.child(self.sidebar.clone())`**처럼 핸들만 가볍게 복사해 넘깁니다.

```rust
use gpui::{div, prelude::*, Context, Entity, Render, Window};

struct SidebarView {
    collapsed: bool,
}

impl Render for SidebarView {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .w(if self.collapsed { gpui::px(56.0) } else { gpui::px(220.0) })
            .h_full()
            .p_3()
            .bg(gpui::rgb(0x1e293b))
            .child(
                Button::new("toggle-sidebar", if self.collapsed { "»" } else { "접기" })
                    .ghost()
                    .on_click(cx.listener(|this, _, _, cx| {
                        this.collapsed = !this.collapsed;
                        cx.notify();
                    })),
            )
    }
}

struct WorkspaceView {
    sidebar: Entity<SidebarView>,
}

impl WorkspaceView {
    fn new(cx: &mut Context<Self>) -> Self {
        // 자식 뷰는 여기서 한 번만 생성하여 필드에 보관합니다.
        let sidebar = cx.new(|_| SidebarView { collapsed: false });
        Self { sidebar }
    }
}

impl Render for WorkspaceView {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .size_full()
            // 핸들 복사는 참조 카운트 증가뿐이므로 매우 가볍습니다.
            .child(self.sidebar.clone())
            .child(div().flex_1().p_6().child("메인 콘텐츠 영역"))
    }
}
```

이 구조의 또 다른 장점은 **부분 재렌더링(Subtree Re-rendering)**입니다. `SidebarView` 내부의 "접기" 버튼을 눌러 `SidebarView`에서 `cx.notify()`가 호출되면, GPUI는 `SidebarView`만 효율적으로 갱신하고 무관한 다른 형제 뷰의 불필요한 상태 계산을 줄일 수 있습니다.

---

## 7.4 `AnyElement`와 조건부 분기 렌더링

Rust는 정적 타입 언어이므로 `if`/`else`나 `match` 분기의 각 갈래는 **반드시 같은 타입**을 반환해야 합니다. 하지만 GPUI의 빌더 체인은 메서드를 하나만 다르게 붙여도 구체적인 타입이 달라집니다. 예를 들어 한쪽 분기는 `Div`를, 다른 쪽 분기는 `Badge`나 `Entity<DetailView>`를 반환하면 컴파일 에러가 발생합니다.

```rust
// 컴파일 에러: if 분기는 Badge, else 분기는 Div로 타입이 다름
let status_view = if is_loading {
    Badge::new("불러오는 중...").variant(BadgeVariant::Warning)
} else {
    div().child("준비 완료")
};
```

이럴 때 사용하는 타입 소거(Type Erasure) 래퍼가 **`AnyElement`**이며, 모든 `IntoElement` 타입은 **`.into_any_element()`** 메서드를 제공합니다.

```rust
use gpui::{div, prelude::*, AnyElement};

fn render_status(is_loading: bool) -> AnyElement {
    if is_loading {
        Badge::new("불러오는 중...")
            .variant(BadgeVariant::Warning)
            .into_any_element()
    } else {
        div().text_sm().child("준비 완료").into_any_element()
    }
}
```

### 이종(Heterogeneous) 자식 컬렉션 처리

메뉴나 대시보드처럼 서로 다른 종류의 컴포넌트(`Badge`, `Button`, `Card`, `Entity<CustomView>`)를 하나의 `Vec`에 모아 `.children(...)`에 넘길 때도 `Vec<AnyElement>`를 사용합니다.

```rust
let mut items: Vec<AnyElement> = Vec::new();
items.push(Badge::new("LIVE").success().into_any_element());
items.push(Button::new("refresh", "새로고침").into_any_element());
items.push(self.sidebar.clone().into_any_element());

div().flex().gap_2().children(items)
```

> **팁**: `Option<E>`는 이미 GPUI에서 `IntoElement`를 구현하고 있으므로, "조건이 참일 때만 요소를 보여 주고 거짓이면 아무것도 그리지 않는" 경우에는 굳이 `.into_any_element()`를 쓰지 않고 `.when(cond, |el| el.child(...))` 또는 `.children(cond.then(|| ...))`를 쓰는 편이 훨씬 깔끔하고 박싱 비용도 없습니다.

---

## 7.5 컴포넌트 분리 기준과 실전 조합 예제

실제 프로젝트에서 `Render`, `RenderOnce`, 그리고 단순 헬퍼 함수(`fn render_header(&self, cx: &mut Context<Self>) -> impl IntoElement`) 중 무엇을 고를지 고민될 때는 다음 기준을 적용해 보십시오.

1. **단순 헬퍼 메서드 (`fn render_xxx(&self, ...) -> impl IntoElement`)**: 특정 뷰 안에서만 쓰이며 가독성을 위해 코드 블록만 분리하고 싶을 때 사용합니다.
2. **`RenderOnce` 컴포넌트**: 여러 뷰에서 재사용되고 자체 상태를 유지할 필요가 없는 UI 조각(`Button`, `Badge`, `Card`, `Avatar`, `SectionHeader`)에 사용합니다.
3. **`Render` 뷰 (`Entity<T>`)**: 독립적인 상태를 유지하거나, 다른 엔티티를 구독(`observe`/`subscribe`)하거나, 포커스를 받거나, 비동기 작업을 자체적으로 소유해야 할 때 사용합니다.

이제 7.2절에서 만든 `Badge`, `Button`, `Card` (`RenderOnce`)를 그대로 재사용하고, 여기에 자체 상태를 가진 `ToolbarView` (`Render`)와 최상위 `DashboardView` (`Render`)를 조합한 실전 구조를 살펴보겠습니다.

```rust
use gpui::{
    div, prelude::*, px, rgb, size, AnyElement, App, Application, Bounds, Context,
    Entity, IntoElement, Render, Window, WindowBounds, WindowOptions,
};

// 7.2절에서 정의한 Badge, BadgeVariant, Button, Card를 같은 모듈(또는 crate::ui)에 두고 사용합니다.

// --- 1. Render: 자체 상태를 유지하는 툴바 뷰 ---

struct ToolbarView {
    is_building: bool,
    build_count: usize,
}

impl ToolbarView {
    fn new() -> Self {
        Self { is_building: false, build_count: 0 }
    }
}

impl Render for ToolbarView {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let status_badge = if self.is_building {
            Badge::new("빌드 중...").variant(BadgeVariant::Warning)
        } else {
            Badge::new(format!("성공 ({}회)", self.build_count)).success()
        };

        div()
            .flex().items_center().justify_between().px_4().py_3()
            .border_b_1().border_color(rgb(0x334155)).bg(rgb(0x1e293b))
            .child(
                div()
                    .flex().items_center().gap_2()
                    .child(div().font_weight(gpui::FontWeight::BOLD).child("GPUI Workspace"))
                    .child(status_badge),
            )
            .child(
                Button::new(
                    "toggle-build",
                    if self.is_building { "완료 처리" } else { "빌드 시작" },
                )
                .primary()
                .on_click(cx.listener(|this, _, _, cx| {
                    if this.is_building {
                        this.build_count += 1;
                    }
                    this.is_building = !this.is_building;
                    cx.notify();
                })),
            )
    }
}

// --- 2. Render: 자식 뷰와 RenderOnce 컴포넌트를 조합하는 최상위 뷰 ---

struct DashboardView {
    toolbar: Entity<ToolbarView>,
    show_tips: bool,
}

impl DashboardView {
    fn new(cx: &mut Context<Self>) -> Self {
        let toolbar = cx.new(|_| ToolbarView::new());
        Self { toolbar, show_tips: true }
    }
}

impl Render for DashboardView {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        // 조건에 따라 서로 다른 요소 타입을 AnyElement로 통합
        let footer: AnyElement = if self.show_tips {
            Card::new()
                .title("설계 팁")
                .w_full()
                .child(
                    div()
                        .text_sm().text_color(rgb(0xcbd5e1))
                        .child("Card는 ParentElement와 Styled를 구현해 div()처럼 조합됩니다."),
                )
                .into_any_element()
        } else {
            Badge::new("팁 패널 숨김 상태").into_any_element()
        };

        div()
            .flex().flex_col().size_full()
            .bg(rgb(0x0f172a)).text_color(rgb(0xf8fafc))
            .child(self.toolbar.clone())
            .child(
                div()
                    .flex().flex_col().gap_4().p_6()
                    .child(
                        Card::new()
                            .title("프로젝트 요약")
                            .child(
                                div()
                                    .flex().gap_2()
                                    .child(Badge::new("Rust 1.85+"))
                                    .child(Badge::new("GPUI 0.2").success()),
                            )
                            .child(
                                Button::new(
                                    "toggle-tips",
                                    if self.show_tips { "팁 숨기기" } else { "팁 보기" },
                                )
                                .on_click(cx.listener(|this, _, _, cx| {
                                    this.show_tips = !this.show_tips;
                                    cx.notify();
                                })),
                            ),
                    )
                    .child(footer),
            )
    }
}

fn main() {
    Application::new().run(|cx: &mut App| {
        let bounds = Bounds::centered(None, size(px(560.0), px(420.0)), cx);
        cx.open_window(
            WindowOptions {
                window_bounds: Some(WindowBounds::Windowed(bounds)),
                ..Default::default()
            },
            |_window, cx| cx.new(DashboardView::new),
        )
        .unwrap();
    });
}
```

이 예제에서 주목할 점은 **`ToolbarView`와 `DashboardView`가 완전히 독립된 상태로 동작**한다는 사실입니다. 툴바의 "빌드 시작" 버튼을 누르면 `ToolbarView`의 상태만 바뀌어 상단 바만 다시 그려지고, "팁 숨기기" 버튼을 누르면 `DashboardView`의 `show_tips`만 바뀝니다. 반면 `Badge`, `Button`, `Card`는 어디서든 부담 없이 새 인스턴스를 만들어 끼워 넣을 수 있습니다.

---

## 요약

- GPUI 컴포넌트는 상태를 유지하는 **`Render` (`Entity<T>`)**와 매 프레임 생성·소비되는 무상태 **`RenderOnce` (`#[derive(IntoElement)]`)**로 나뉩니다.
- `RenderOnce` 컴포넌트는 소유권을 받아 반환하는 빌더 패턴(`pub fn variant(mut self, ...) -> Self`)으로 우아한 API를 만들 수 있으며, **`ParentElement`**와 **`Styled`**를 구현하면 `.child(...)`와 스타일 체이닝을 완벽하게 지원합니다.
- `Render` 뷰가 자식 뷰를 포함할 때는 생성자에서 한 번만 `cx.new(...)`로 만들어 필드에 보관하고, `render()`에서는 **`self.child_view.clone()`**만 넘겨야 합니다.
- 조건부 분기나 이종 자식 목록에서 타입이 다를 때는 **`.into_any_element()`**로 `AnyElement` 타입 소거를 활용합니다.

---

## 연습문제

1. `Render` 뷰와 `RenderOnce` 컴포넌트의 `render` 메서드 시그니처(`&mut self` vs `self`, `&mut Context<Self>` vs `&mut App`)가 왜 그렇게 다르게 설계되었는지 소유권과 수명 관점에서 설명해 보세요.
2. 7.2절의 `Button` 컴포넌트에 `leading_icon: Option<SharedString>` 빌더 메서드를 추가하고, 아이콘이 지정된 경우 라벨 왼쪽에 간격(`gap_1p5`)을 두고 함께 표시되도록 확장해 보세요.
3. 7.2절의 `Card` 컴포넌트에서 `container.style().refine(&self.style)`을 빼먹으면 호출자가 `Card::new().w_full().bg(rgb(0x000000))`처럼 지정한 스타일이 어떻게 되는지 생각해 보고, `StyleRefinement`의 역할을 설명해 보세요.
4. `render()` 안에서 `cx.new(|_| ChildView::new())`를 매번 호출하면 어떤 문제가 발생하는지 최소 두 가지 이상 나열하고, 동적으로 자식 뷰 목록이 늘어나는 상황(예: "새 탭 추가" 버튼 클릭)에서는 `cx.new`를 **어느 시점**에 호출해야 올바른지 설명해 보세요.
5. `AlertBanner`라는 `RenderOnce` 컴포넌트를 직접 설계해 보세요. `Info`, `Warning`, `Error` 세 가지 레벨에 따라 테두리와 배경색이 달라지고, `ParentElement`를 구현해 본문 자식을 자유롭게 넣을 수 있으며, 선택적 `on_dismiss` 콜백이 주어졌을 때만 오른쪽에 `×` 닫기 버튼을 표시해야 합니다.

---

📖 [◀ 이전: 6장. Entity와 상태 관리](ch06-Entity와상태관리.md) | [목차](00-목차.md) | [다음: 8장. 관찰(observe)과 이벤트 구독(subscribe) ▶](ch08-관찰과이벤트구독.md)
