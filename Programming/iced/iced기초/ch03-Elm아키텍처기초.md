# 3장. State, Message, update와 view

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 레이아웃(row, column, container) ▶](ch04-레이아웃기초.md)

---

2장에서는 첫 번째 iced 앱을 실행해 보았습니다. 이 장에서는 iced의 심장부인 **Elm 아키텍처(The Elm Architecture)**의 네 가지 기둥 — `State`, `Message`, `update`, `view` — 을 깊이 있게 파헤칩니다. 단순히 문법을 외우는 데 그치지 않고, **버그가 생기기 어려운 상태(`State`) 설계 원칙**, **읽기 쉬운 `Message` 네이밍**, **순수한 `update`와 `view` 분리**, 그리고 Rust 라이프타임(`Element<'_, Message>`)과 `Task<Message>`의 역할까지 확실히 익혀 봅시다.

---

## 3.1 단방향 데이터 흐름의 전체 그림

iced 애플리케이션은 항상 한 방향으로만 데이터가 흐르는 닫힌 고리(loop) 안에서 동작합니다.

![iced Elm 아키텍처 흐름](images/ch03-elm-architecture.svg)

흐름을 단계별로 따라가 봅시다.

1. **초기 상태 생성**: 앱이 시작되면 `State::default()` 또는 `run_with`에 넘긴 초기화 함수가 최초의 `State`를 만듭니다.
2. **화면 묘사 (`view`)**: 런타임이 `view(&state)`를 호출해 현재 상태를 반영한 위젯 트리(`Element<Message>`)를 얻고, 이를 레이아웃 계산 뒤 화면에 그립니다.
3. **사용자 상호작용 → `Message` 발생**: 사용자가 버튼을 클릭하거나 텍스트를 입력하면, 위젯에 연결된 `Message` 값이 런타임의 이벤트 큐에 전달됩니다.
4. **상태 갱신 (`update`)**: 런타임이 `update(&mut state, message)`를 호출합니다. 여기서 `state`가 변경되고, 필요하다면 비동기 작업(`Task<Message>`)이 런타임에 반환됩니다.
5. **재렌더링**: 상태 변경이 일어나면 런타임은 다시 `view(&state)`를 호출하여 바뀐 상태를 화면에 반영합니다.

이 구조의 가장 큰 장점은 **예측 가능성**입니다. 화면에 이상한 값이 보인다면, 확인할 곳은 딱 두 군데뿐입니다.

- 데이터가 잘못 바뀌었는가? → `update`만 확인하면 됩니다.
- 데이터는 맞는데 잘못 그려졌는가? → `view`만 확인하면 됩니다.

---

## 3.2 `State`: 단일 진실 공급원(Single Source of Truth)

`State`는 애플리케이션이 기억해야 할 모든 데이터를 담는 Rust 구조체(`struct`)입니다.

### 원칙 1: 파생 가능한 값은 저장하지 않기

초보자가 가장 자주 하는 실수는 계산으로 언제든 구할 수 있는 값을 `State`에 중복 저장하는 것입니다. 예를 들어 장바구니 앱에서 상품 목록과 총합을 함께 저장해 두면, 상품을 추가·삭제·수량 변경할 때마다 `total_price`를 갱신하는 코드를 빼먹을 위험이 생깁니다.

```rust
// 피해야 할 설계: items와 total_price가 어긋날 수 있습니다.
struct BadCart {
    items: Vec<CartItem>,
    total_price: u32,
    item_count: usize,
}

// 권장하는 설계: 원본 데이터만 저장하고 나머지는 메서드로 계산합니다.
struct Cart {
    items: Vec<CartItem>,
}

impl Cart {
    fn total_price(&self) -> u32 {
        self.items.iter().map(|i| i.price * i.quantity).sum()
    }

    fn item_count(&self) -> usize {
        self.items.iter().map(|i| i.quantity as usize).sum()
    }
}
```

### 원칙 2: 불가능한 상태(Impossible States)를 타입으로 막기

여러 개의 `bool`과 `Option<T>`를 조합하면 이론적으로 존재할 수 없는 상태가 만들어집니다.

```rust
// 피해야 할 설계: is_loading == true 이면서 error == Some(...) 일 수 있습니다.
struct BadFetchState {
    is_loading: bool,
    data: Option<String>,
    error: Option<String>,
}

// 권장하는 설계: enum으로 상호 배타적인 상태를 정확히 표현합니다.
enum FetchState {
    Idle,
    Loading,
    Loaded(String),
    Failed(String),
}
```

Rust의 `enum`은 Elm 아키텍처와 환상적인 궁합을 이룹니다. `FetchState`를 `match`로 분기하면 컴파일러가 모든 상태를 빠짐없이 처리했는지 검사해 줍니다.

### 원칙 3: `Default` 활용하기

`iced::application(...).run()`을 사용하려면 `State`가 `Default` 트레이트를 구현해야 합니다. 모든 필드가 기본값을 가지면 `#[derive(Default)]`를 붙이고, 특별한 초기값이 필요하다면 직접 `impl Default for State`를 작성합니다.

---

## 3.3 `Message`: 앱에서 일어날 수 있는 모든 사건

`Message`는 사용자가 UI에서 일으키는 행동이나 비동기 작업의 결과를 나타내는 열거형(`enum`)입니다.

```rust
#[derive(Debug, Clone)]
enum Message {
    AddItem(MenuItem),
    RemoveItem(usize),
    IncreaseQty(usize),
    DecreaseQty(usize),
    ClearCart,
    SubmitOrder,
}
```

`Message`를 설계할 때 유용한 관례는 다음과 같습니다.

1. **`#[derive(Debug, Clone)]` 붙이기**: 거의 모든 iced 위젯은 `.on_press(msg)`처럼 메시지를 소유하고 필요할 때 복제해야 하므로 `Clone` 트레이트 바운드가 자주 요구됩니다. `Debug`는 로깅과 디버깅에 필수적입니다. 복사 비용이 없는 작은 타입이라면 `Copy`도 함께 붙이면 편리합니다.
2. **페이로드(Payload)로 맥락 전달하기**: 각 버튼마다 `IncreaseItem1`, `IncreaseItem2`처럼 변형을 늘리지 말고, `IncreaseQty(usize)`처럼 인덱스나 ID를 함께 담습니다.
3. **데이터 대신 의도(Intent)로 이름 짓기**: `Button1Clicked`보다는 `SubmitOrder`나 `ClearCart`처럼 도메인 의미를 드러내는 이름을 사용하세요. UI 레이아웃이 바뀌어도 `Message` 이름은 그대로 유지됩니다.

---

## 3.4 `update`: 유일한 상태 변경 지점

`update` 함수는 `&mut self`와 `message: Message`를 받아 상태를 갱신하는 곳입니다. iced 0.13+에서는 두 가지 시그니처를 모두 지원합니다.

### 형태 1: 동기식 `update` (부수 효과 없음)

```rust
fn update(&mut self, message: Message) {
    match message {
        Message::ClearCart => self.items.clear(),
        // ...
    }
}
```

단순한 로컬 앱이나 초반 학습 단계에서는 반환 타입 없이 `()`를 반환하는 형태가 가장 깔끔합니다.

### 형태 2: 비동기 지원 `update` (`Task<Message>` 반환)

네트워크 요청, 파일 입출력, 클립보드 복사, 창 닫기, 포커스 이동 같은 부수 효과(Side Effect)가 필요하면 `Task<Message>`를 반환합니다.

```rust
use iced::Task;

fn update(&mut self, message: Message) -> Task<Message> {
    match message {
        Message::ClearCart => {
            self.items.clear();
            Task::none()
        }
        // Task::perform 등으로 비동기 작업을 반환할 수 있습니다 (12장)
    }
}
```

> **참고**: `Task`는 iced 0.12 이전의 `Command`와 `window` 명령이 통합된 타입입니다. 당장 실행할 부수 효과가 없을 때는 `Task::none()`을 반환합니다. `Task`의 강력한 조합법(`perform`, `batch`, `chain`)은 12장에서 본격적으로 다룹니다.

`update` 함수는 가능한 한 **순수하게(side-effect 없이)** 유지하는 것이 좋습니다. 그래야 나중에 GUI 창을 띄우지 않고도 일반 `#[test]` 단위 테스트로 `app.update(Message::AddItem(...))`를 호출해 상태를 검증할 수 있습니다.

---

## 3.5 `view`: 상태를 위젯 트리로 사상하기

`view` 함수는 현재 상태의 불변 참조(`&self`)를 받아 `Element<'_, Message>`를 반환합니다.

```rust
use iced::Element;

fn view(&self) -> Element<'_, Message> {
    // ...
}
```

### `Element<'_, Message>` 라이프타임 이해하기

iced 0.13에서는 `text(&self.name)`처럼 상태의 문자열 슬라이스(`&str`)를 빌려 위젯을 만들 수 있습니다. 이때 반환되는 `Element`는 `&self`의 라이프타임에 묶여 있습니다.

- `fn view(&self) -> Element<Message>`: Rust의 라이프타임 생략 규칙에 따라 작동하지만, 최신 Rust 컴파일러(1.80+)에서는 **hidden lifetime 경고(`mismatched_lifetime_syntaxes`)**가 뜰 수 있습니다.
- `fn view(&self) -> Element<'_, Message>`: 익명 라이프타임 `'_`를 명시하면 경고가 사라지고, "반환되는 위젯 트리가 `&self`를 빌릴 수 있다"는 뜻이 분명하게 드러납니다.

앞으로 이 책에서는 `fn view(&self) -> Element<'_, Message>` 표기를 기본으로 사용합니다.

### 헬퍼 함수로 `view` 분리하기

`view` 함수 하나가 100줄을 넘어가면 읽기 어려워집니다. 상태를 받는 작은 메서드나 함수로 분리하면 각 조각의 역할이 명확해집니다.

```rust
impl App {
    fn view(&self) -> Element<'_, Message> {
        column![
            self.view_header(),
            self.view_menu(),
            self.view_cart(),
        ]
        .spacing(16)
        .into()
    }

    fn view_header(&self) -> Element<'_, Message> {
        text("iced 카페 주문").size(28).into()
    }
}
```

> **참고**: 모든 위젯을 반드시 `Element<'_, Message>`로 변환해야 하는 것은 아닙니다. 구체 타입인 `Column<'_, Message>`나 `Container<'_, Message>`를 그대로 반환해도 `iced::application`이 받아주지만, 여러 분기(`if/else`, `match`)에서 서로 다른 종류의 위젯을 반환할 때는 반드시 `.into()`로 `Element<'_, Message>` 타입을 통일해야 합니다.

---

## 3.6 실전 예제: 카페 주문 장바구니 앱

지금까지 배운 원칙들을 모두 적용하여, 메뉴를 담고 수량을 조절하며 주문 상태까지 전환하는 작은 앱을 만들어 봅시다.

- **단일 진실 공급원**: `total_price()`와 `total_count()`는 필드로 저장하지 않고 계산합니다.
- **불가능한 상태 방지**: 주문 단계를 `enum OrderStage { Ordering, Submitted { order_no: u32 } }`로 모델링합니다.
- **페이로드가 있는 `Message`**: 메뉴 선택, 수량 증가/감소에 데이터를 담아 처리합니다.

```rust
use iced::widget::{button, column, container, horizontal_rule, row, text};
use iced::{Alignment, Element, Length};

pub fn main() -> iced::Result {
    iced::application("iced 카페 주문", CafeApp::update, CafeApp::view)
        .window_size((520.0, 480.0))
        .centered()
        .run()
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum MenuItem {
    Americano,
    CafeLatte,
    MatchaLatte,
}

impl MenuItem {
    const ALL: [MenuItem; 3] = [
        MenuItem::Americano,
        MenuItem::CafeLatte,
        MenuItem::MatchaLatte,
    ];

    fn name(self) -> &'static str {
        match self {
            MenuItem::Americano => "아메리카노",
            MenuItem::CafeLatte => "카페 라떼",
            MenuItem::MatchaLatte => "말차 라떼",
        }
    }

    fn price(self) -> u32 {
        match self {
            MenuItem::Americano => 4_000,
            MenuItem::CafeLatte => 4_800,
            MenuItem::MatchaLatte => 5_500,
        }
    }
}

#[derive(Debug, Clone)]
struct CartItem {
    menu: MenuItem,
    qty: u32,
}

#[derive(Debug, Clone, Default)]
enum OrderStage {
    #[default]
    Ordering,
    Submitted {
        order_no: u32,
    },
}

#[derive(Default)]
struct CafeApp {
    cart: Vec<CartItem>,
    stage: OrderStage,
    next_order_no: u32,
}

#[derive(Debug, Clone, Copy)]
enum Message {
    AddItem(MenuItem),
    IncreaseQty(MenuItem),
    DecreaseQty(MenuItem),
    ClearCart,
    SubmitOrder,
    StartNewOrder,
}

impl CafeApp {
    fn total_price(&self) -> u32 {
        self.cart.iter().map(|c| c.menu.price() * c.qty).sum()
    }

    fn total_count(&self) -> u32 {
        self.cart.iter().map(|c| c.qty).sum()
    }

    fn update(&mut self, message: Message) {
        match message {
            Message::AddItem(menu) | Message::IncreaseQty(menu) => {
                if let Some(item) = self.cart.iter_mut().find(|c| c.menu == menu) {
                    item.qty += 1;
                } else {
                    self.cart.push(CartItem { menu, qty: 1 });
                }
            }
            Message::DecreaseQty(menu) => {
                if let Some(pos) = self.cart.iter().position(|c| c.menu == menu) {
                    if self.cart[pos].qty > 1 {
                        self.cart[pos].qty -= 1;
                    } else {
                        self.cart.remove(pos);
                    }
                }
            }
            Message::ClearCart => {
                self.cart.clear();
            }
            Message::SubmitOrder => {
                if !self.cart.is_empty() {
                    self.next_order_no += 1;
                    self.stage = OrderStage::Submitted {
                        order_no: self.next_order_no,
                    };
                }
            }
            Message::StartNewOrder => {
                self.cart.clear();
                self.stage = OrderStage::Ordering;
            }
        }
    }

    fn view(&self) -> Element<'_, Message> {
        let body = match self.stage {
            OrderStage::Ordering => self.view_ordering(),
            OrderStage::Submitted { order_no } => self.view_submitted(order_no),
        };

        container(body)
            .width(Length::Fill)
            .height(Length::Fill)
            .padding(24)
            .into()
    }

    fn view_ordering(&self) -> Element<'_, Message> {
        let mut menu_col = column![text("메뉴 선택").size(20)].spacing(8);

        for item in MenuItem::ALL {
            let line = row![
                text(format!("{} — {}원", item.name(), item.price())).width(Length::Fill),
                button("담기").on_press(Message::AddItem(item)),
            ]
            .spacing(12)
            .align_y(Alignment::Center);

            menu_col = menu_col.push(line);
        }

        let mut cart_col = column![text(format!("장바구니 ({}잔)", self.total_count())).size(20)]
            .spacing(8);

        if self.cart.is_empty() {
            cart_col = cart_col.push(text("장바구니가 비어 있습니다."));
        } else {
            for item in &self.cart {
                let subtotal = item.menu.price() * item.qty;
                let line = row![
                    text(item.menu.name()).width(Length::Fill),
                    button("-").on_press(Message::DecreaseQty(item.menu)),
                    text(format!("{}", item.qty)),
                    button("+").on_press(Message::IncreaseQty(item.menu)),
                    text(format!("{}원", subtotal)).width(Length::Fixed(80.0)),
                ]
                .spacing(8)
                .align_y(Alignment::Center);

                cart_col = cart_col.push(line);
            }
        }

        let footer = row![
            text(format!("합계: {}원", self.total_price()))
                .size(20)
                .width(Length::Fill),
            button("비우기").on_press_maybe((!self.cart.is_empty()).then_some(Message::ClearCart)),
            button("주문하기")
                .on_press_maybe((!self.cart.is_empty()).then_some(Message::SubmitOrder)),
        ]
        .spacing(10)
        .align_y(Alignment::Center);

        column![
            text("iced 카페 주문").size(28),
            horizontal_rule(1),
            menu_col,
            horizontal_rule(1),
            cart_col,
            horizontal_rule(1),
            footer,
        ]
        .spacing(16)
        .into()
    }

    fn view_submitted(&self, order_no: u32) -> Element<'_, Message> {
        let content = column![
            text("주문이 접수되었습니다!").size(28),
            text(format!("주문 번호: #{}", order_no)).size(22),
            text(format!(
                "총 {}잔 / 결제 금액 {}원",
                self.total_count(),
                self.total_price()
            )),
            button("새 주문 시작하기").on_press(Message::StartNewOrder),
        ]
        .spacing(16)
        .align_x(Alignment::Center);

        container(content)
            .width(Length::Fill)
            .height(Length::Fill)
            .center_x(Length::Fill)
            .center_y(Length::Fill)
            .into()
    }
}
```

이 코드에서 특히 눈여겨볼 관용적 패턴(idiom) 두 가지가 있습니다.

1. **조건부 버튼 활성화: `.on_press_maybe(Option<Message>)`**
   장바구니가 비어 있을 때 `None`을 넘기면 버튼이 자동으로 비활성화(disabled)되어 클릭할 수 없게 됩니다. 별도의 `disabled: bool` 상태를 둘 필요가 없습니다.
2. **동적 위젯 추가: `column.push(...)`**
   `column![...]` 매크로는 고정된 개수의 위젯을 나열할 때 편리하고, 반복문으로 항목을 추가할 때는 `col = col.push(widget)`을 사용합니다.

---

## 요약

- iced의 Elm 아키텍처는 `State` → `view` → `Message` → `update` → `State`의 **단방향 데이터 흐름**으로 동작합니다.
- `State`는 계산 가능한 값을 중복 저장하지 않는 **단일 진실 공급원**으로 유지하고, `enum`을 활용해 불가능한 상태를 타입 수준에서 제거합니다.
- `Message`는 도메인 의도가 드러나도록 이름 짓고, `#[derive(Debug, Clone)]`을 붙이며, 필요한 맥락을 페이로드로 전달합니다.
- `update`는 유일한 상태 변경 지점이며, 비동기 부수 효과가 필요할 때는 `Task<Message>`를 반환합니다.
- `view(&self) -> Element<'_, Message>`는 불변 참조로 화면을 묘사하며, 규모가 커지면 헬퍼 메서드로 분리하고 `.on_press_maybe(...)` 같은 선언형 패턴을 적극 활용합니다.

## 연습문제

1. `CafeApp`의 `MenuItem`에 `Espresso(3_500원)`와 `VanillaLatte(5_200원)`를 추가하고 실행해 보세요. `update`와 `view` 코드를 수정할 필요가 있는지 확인해 보세요.
2. 장바구니에서 특정 메뉴를 수량과 관계없이 한 번에 제거하는 `Message::RemoveItem(MenuItem)`과 `"삭제"` 버튼을 추가해 보세요.
3. 주문 완료 화면(`OrderStage::Submitted`)에서 주문 시각이나 선택한 포장 여부(`TakeOut` / `DineIn`)가 함께 보이도록 `State`와 `Message`를 확장해 보세요.
4. `CafeApp`에 `#[cfg(test)] mod tests` 블록을 추가하고, GUI 창을 띄우지 않은 채 `AddItem`, `DecreaseQty`, `SubmitOrder` 시나리오를 검증하는 단위 테스트를 작성해 보세요.
5. 아래의 `BadState`를 `enum`을 사용하여 불가능한 상태가 표현되지 않도록 리팩터링해 보세요.

```rust
struct BadState {
    is_authenticated: bool,
    username: Option<String>,
    login_error: Option<String>,
}
```

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 레이아웃(row, column, container) ▶](ch04-레이아웃기초.md)
