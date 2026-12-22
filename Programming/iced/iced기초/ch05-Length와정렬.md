# 5장. Length(Fill, Shrink, Fixed)와 정렬

📖 [◀ 이전: 4장. 레이아웃(row, column, container)](ch04-레이아웃기초.md) | [목차](00-목차.md) | [다음: 6장. 기본 위젯과 상호작용 ▶](ch06-기본위젯과상호작용.md)

---

4장에서는 `row`, `column`, `container`를 조합해 화면의 기본 골격을 세우는 방법을 살펴보았습니다. 하지만 레이아웃을 실제로 배치해 보면 곧바로 "이 버튼은 왜 왼쪽에 쪼그라들어 있을까?", "가운데 정렬을 했는데 왜 꿈쩍도 하지 않을까?", "창 크기를 늘렸을 때 사이드바는 고정되고 본문만 넓어지게 하려면 어떻게 해야 할까?" 같은 질문과 마주하게 됩니다.

iced에서 이러한 크기 분배와 위치 결정은 **`Length` 열거형**과 **정렬(Alignment)** 규칙이 담당합니다. 이 규칙을 정확히 이해하면 어떤 화면 크기에서도 무너지지 않는 반응형 데스크톱 UI를 의도대로 설계할 수 있습니다.

이 장에서는 `Length`의 네 가지 변형(`Fill`, `FillPortion`, `Shrink`, `Fixed`), 부모-자식 간 크기 제약 전파 원리, `container`·`row`·`column`의 정렬 메서드, 여백 위젯(`Space`)과 간격(`spacing`, `padding`), 그리고 자주 겪는 레이아웃 오류와 해결법을 차근차근 정리합니다.

---

## 1. `Length` 열거형 이해하기

iced의 거의 모든 위젯은 `.width(...)`와 `.height(...)` 메서드로 자신의 너비와 높이를 지정할 수 있으며, 이 메서드의 인자가 바로 `iced::Length`입니다.

```rust
pub enum Length {
    Fill,
    FillPortion(u16),
    Shrink,
    Fixed(f32),
}
```

각 변형이 레이아웃 계산 시 어떤 의미를 가지는지 표로 비교해 보겠습니다.

| `Length` 변형 | 의미 | 대표 사용처 |
|---|---|---|
| `Length::Fill` | 부모가 허용하는 남은 공간을 가득 채웁니다 (`FillPortion(1)`과 동일). | 본문 영역, 전체 화면 컨테이너, 유연한 버튼 행 |
| `Length::FillPortion(n)` | 같은 축의 다른 `Fill`/`FillPortion` 형제들과 `n`의 비율로 남은 공간을 나눕니다. | 1:3 사이드바·본문, 대시보드 3열 그리드 |
| `Length::Shrink` | 자식 내용물(텍스트, 아이콘 등)이 필요한 최소 크기만큼만 차지합니다. | 짧은 라벨, 기본 버튼, 배지, 칩 |
| `Length::Fixed(px)` | 논리 픽셀(`f32`) 단위의 고정 크기를 지정합니다. | 사이드바(220px), 아바타(48px), 툴바 높이(56px) |

> **참고**: `iced::widget`의 `container`, `row`, `column` 등 많은 헬퍼는 `Length` 타입을 직접 받으며, `Fill`, `Shrink` 같은 변형은 `use iced::Length;` 또는 `use iced::{Fill, Shrink};`로 간단히 가져와 쓸 수 있습니다. 또한 `u16`이나 `f32`와 달리 `Fixed(200.0)`처럼 실수 값을 넘겨야 합니다.

### `Fill`과 `Shrink`의 기본값 차이

위젯마다 기본 너비·높이 전략이 다릅니다. 예를 들어 `text`와 `button`은 기본적으로 `Shrink`로 동작하여 글자 크기만큼만 자리를 차지합니다. 반면 `text_input`이나 `slider`, `progress_bar`는 기본 너비가 `Fill`이어서 부모의 가로폭을 따라 늘어납니다.

```rust
use iced::widget::{button, column, container, text, text_input};
use iced::{Element, Length};

fn view(state: &State) -> Element<'_, Message> {
    column![
        text("기본값 비교"),                       // 너비: Shrink
        button("Shrink 버튼"),                     // 너비: Shrink
        button("Fill 버튼").width(Length::Fill),   // 너비: Fill
        button("Fixed 버튼").width(Length::Fixed(200.0)), // 너비: 200px 고정
        text_input("기본 너비는 Fill", &state.query),      // 너비: Fill
        container(text("컨테이너 안 텍스트"))
            .width(Length::Fill)
            .padding(12),
    ]
    .spacing(12)
    .padding(20)
    .into()
}
```

### `FillPortion`으로 비율 분할하기

고정 픽셀만 사용하면 창을 키웠을 때 빈 공간이 남거나, 반대로 창을 줄였을 때 위젯이 잘릴 수 있습니다. 비율 레이아웃이 필요할 때는 `Length::FillPortion(u16)`을 사용합니다.

```rust
use iced::widget::{container, row, text};
use iced::{Element, Length};

fn three_column_layout<'a, Message: 'a>() -> Element<'a, Message> {
    row![
        container(text("탐색기 (1)")).width(Length::FillPortion(1)).padding(12),
        container(text("편집기 (3)")).width(Length::FillPortion(3)).padding(12),
        container(text("속성창 (1)")).width(Length::FillPortion(1)).padding(12),
    ]
    .spacing(8)
    .height(Length::Fill)
    .into()
}
```

위 코드에서 세 영역은 전체 너비에서 `spacing` 합계(`16px`)를 제외한 나머지 공간을 **1 : 3 : 1**, 즉 **20% : 60% : 20%** 비율로 나누어 가집니다. `Length::Fill`은 내부적으로 `Length::FillPortion(1)`과 같으므로, `Fill`과 `FillPortion(2)`를 나란히 놓으면 **1 : 2** 비율이 됩니다.

> **주의**: `Length::FillPortion(0)`은 사실상 남은 공간을 0으로 나누어 받지 않으므로, 숨기려는 의도가 아니라면 최소 `1` 이상의 값을 사용하세요.

---

## 2. iced의 제약 기반 레이아웃 계산 원리

`Length`가 기대대로 동작하지 않을 때는 iced가 부모에서 자식으로, 다시 자식에서 부모로 크기를 계산하는 흐름을 떠올려 보면 원인이 금방 드러납니다.

1. **부모가 자식에게 `Limits`(최소/최대 크기 제약)를 전달합니다.** 루트 창이 800×600이라면 루트 위젯은 최대 `800×600`이라는 제약을 받습니다.
2. **`row`와 `column`은 주축(main axis)에서 `Fixed`와 `Shrink` 자식을 먼저 배치합니다.** 그다음 남은 공간(remaining space)을 `Fill` 및 `FillPortion` 자식들에게 비율대로 분배합니다.
3. **자식은 자신의 실제 `Size`를 결정해 부모에게 반환합니다.**
4. **부모는 반환된 자식 크기를 기준으로 정렬(`align_x`, `align_y`)을 적용해 각 자식의 좌표(`Point`)를 확정합니다.**

이 원리에서 매우 중요한 규칙 두 가지가 나옵니다.

- **부모가 `Shrink`이면 자식의 `Fill`은 의미가 제한됩니다.** 부모가 "내 크기는 자식 크기에 맞춰 줄어들겠다"고 선언했는데, 자식이 "부모가 남기는 공간을 가득 채우겠다"고 하면 채울 여유 공간 자체가 없습니다. 예를 들어 `container`가 기본값인 `Shrink` 크기일 때 그 안에 `center_x(Length::Fill)`를 기대해도 아무 변화가 없습니다.
- **`row` 안의 모든 자식이 `Fixed` + `Shrink`뿐이라면 `row`는 내용물만큼만 차지합니다.** 반대로 `row` 안에 `Fill` 자식이 하나라도 있으면 `row`는 부모가 허락한 가로폭 전체로 늘어납니다.

```rust
// 잘못된 예: container의 width가 Shrink이므로 가운데 정렬이 보이지 않습니다.
container(text("가운데로 가고 싶어요"))
    .align_x(iced::alignment::Horizontal::Center);

// 올바른 예: container가 먼저 부모의 너비를 채운 뒤 자식을 가운데로 정렬합니다.
container(text("가운데 정렬 완료!"))
    .width(Length::Fill)
    .align_x(iced::alignment::Horizontal::Center);
```

> **참고**: `iced 0.13`에서는 자주 쓰는 "크기 채우기 + 정렬" 조합을 줄여주는 편의 메서드 `.center_x(width)`, `.center_y(height)`, `.center(size)`를 제공합니다. 위 올바른 예시는 `container(text("가운데 정렬 완료!")).center_x(Length::Fill)`로 더 간결하게 쓸 수 있습니다.

---

## 3. 축별 정렬: `container`, `row`, `column`

정렬 API는 위젯마다 조금씩 다르지만, **가로축은 `align_x`, 세로축은 `align_y`**라는 일관된 명명 규칙을 따릅니다.

### 정렬 관련 타입

- `iced::Alignment`: `Start`, `Center`, `End` 세 가지 변형을 가집니다.
- `iced::alignment::Horizontal`: `Left`, `Center`, `Right` (`From<Alignment>` 구현)
- `iced::alignment::Vertical`: `Top`, `Center`, `Bottom` (`From<Alignment>` 구현)

`iced 0.13`의 `align_x` / `align_y`는 `Into<Horizontal>` / `Into<Vertical>`을 받으므로 `Alignment::Center`를 넘겨도 되고 `Horizontal::Center`, `Vertical::Bottom`처럼 더 명확한 타입을 넘겨도 됩니다.

### 위젯별 정렬 메서드 정리

| 위젯 | 가로 정렬 | 세로 정렬 | 핵심 포인트 |
|---|---|---|---|
| `container` | `.align_x(...)` / `.align_left(...)` / `.align_right(...)` / `.center_x(...)` | `.align_y(...)` / `.align_top(...)` / `.align_bottom(...)` / `.center_y(...)` | 단일 자식을 영역 안에서 배치할 때 가장 많이 사용합니다. |
| `row` | (주축: `Space` 또는 `Fill`로 제어) | `.align_y(...)` | 교차축(세로) 기준선을 맞출 때 사용합니다. |
| `column` | `.align_x(...)` | (주축: `Space` 또는 `Fill`로 제어) | 교차축(가로) 정렬을 통일할 때 사용합니다. |
| `text` | `.align_x(...)` | `.align_y(...)` | 텍스트 박스 자체가 글자보다 클 때 내부 정렬을 결정합니다. |

### `row`와 `column`의 교차축 정렬 예시

```rust
use iced::widget::{button, column, row, text};
use iced::{Alignment, Element, Length};

fn alignment_demo<'a, Message: Clone + 'a>(on_click: Message) -> Element<'a, Message> {
    let header_row = row![
        text("큰 제목").size(28),
        text("부제목").size(14),
        button("확인").on_press(on_click.clone()),
    ]
    .spacing(12)
    .align_y(Alignment::Center); // 높이가 다른 위젯들을 세로 중앙선에 맞춥니다.

    let centered_col = column![
        text("제목"),
        text("조금 더 긴 설명 문장입니다."),
        button("실행").on_press(on_click),
    ]
    .spacing(8)
    .width(Length::Fill)
    .align_x(Alignment::Center); // 모든 자식을 가로 중앙에 배치합니다.

    column![header_row, centered_col]
        .spacing(24)
        .padding(20)
        .into()
}
```

### 텍스트 자체의 정렬 주의사항

`text("안녕").align_x(Horizontal::Right)`처럼 작성했는데도 왼쪽에 붙어 있다면, `text`의 기본 너비가 `Shrink`이기 때문입니다. 글자 폭과 박스 폭이 같으니 오른쪽으로 붙어도 움직일 공간이 없는 것입니다. 반드시 `.width(Length::Fill)`이나 `.width(Length::Fixed(200.0))`을 함께 지정해야 내부 정렬 효과가 보입니다.

---

## 4. 주축 공간 배분: `Space`, `horizontal_space`, `vertical_space`

`row`에는 CSS Flexbox의 `justify-content: space-between` 같은 전용 속성이 없습니다. 대신 iced에서는 **투명하게 공간을 차지하는 `Space` 위젯**을 배치해 매우 직관적으로 간격을 벌립니다.

- `horizontal_space()`: `Space::with_width(Length::Fill)`의 축약 함수입니다. `row` 안에서 양쪽 위젯을 좌우 끝으로 밀어낼 때 씁니다.
- `vertical_space()`: `Space::with_height(Length::Fill)`의 축약 함수입니다. `column` 안에서 푸터(footer)를 화면 맨 아래로 고정할 때 씁니다.
- `Space::new(width, height)`: 고정 크기 여백이나 비율(`FillPortion`) 여백이 필요할 때 사용합니다.

```rust
use iced::widget::{button, column, horizontal_space, row, text, vertical_space};
use iced::{Alignment, Element, Length};

fn app_shell<'a, Message: Clone + 'a>(save_msg: Message, cancel_msg: Message) -> Element<'a, Message> {
    // 상단 바: 제목은 왼쪽, 버튼은 오른쪽 끝으로 밀어냅니다.
    let top_bar = row![
        text("문서 편집기").size(22),
        horizontal_space(),
        button("저장").on_press(save_msg),
    ]
    .align_y(Alignment::Center)
    .width(Length::Fill);

    // 본문 영역
    let body = text("여기에 본문 내용이 들어갑니다.");

    // 하단 바: 상태를 왼쪽, 닫기 버튼을 오른쪽에 배치합니다.
    let bottom_bar = row![
        text("준비됨").size(13),
        horizontal_space(),
        button("취소").on_press(cancel_msg),
    ]
    .align_y(Alignment::Center)
    .width(Length::Fill);

    column![
        top_bar,
        body,
        vertical_space(), // 남은 세로 공간을 모두 흡수해 bottom_bar를 하단에 고정합니다.
        bottom_bar,
    ]
    .spacing(16)
    .padding(20)
    .width(Length::Fill)
    .height(Length::Fill)
    .into()
}
```

> **팁**: `horizontal_space()` 두 개로 어떤 위젯을 감싸면(`row![horizontal_space(), widget, horizontal_space()]`) 해당 위젯이 정확히 가로 중앙에 배치됩니다. 다만 단일 위젯을 중앙 정렬할 때는 `container(widget).center_x(Length::Fill)`이 더 의도가 분명합니다.

---

## 5. `padding`, `spacing`, `max_width`와 `clip`

레이아웃의 완성도는 크기 분배뿐 아니라 **여백의 리듬**과 **창 크기 극단값 대응**에서 결정됩니다.

### `Padding` 지정 방법

`padding`은 `Into<Padding>`을 받기 때문에 상황에 따라 여러 문법으로 간결하게 쓸 수 있습니다.

```rust
use iced::widget::container;
use iced::Padding;

// 1. 사방 동일 여백
container(content).padding(16);

// 2. [상하, 좌우] 대칭 여백 (iced::padding::horizontal/vertical도 가능)
container(content).padding([12, 24]);

// 3. 개별 지정 (top, right, bottom, left 순서)
container(content).padding(Padding {
    top: 8.0,
    right: 16.0,
    bottom: 24.0,
    left: 16.0,
});

// 4. iced::padding 모듈 헬퍼 (iced 0.13+)
container(content).padding(iced::padding::top(12).bottom(24).left(16).right(16));
```

### `max_width`로 가독성 있는 본문 폭 제한하기

와이드 모니터에서 창을 최대화했을 때 텍스트나 입력 폼이 화면 끝에서 끝까지 늘어나면 읽기 매우 불편해집니다. `column`이나 `container`에 `.max_width(720)`을 지정하고 그 바깥을 `container(...).center_x(Length::Fill)`로 감싸면, 좁은 창에서는 유연히 줄어들고 넓은 창에서는 깔끔한 최대 폭을 유지합니다.

```rust
use iced::widget::{column, container, text};
use iced::{Element, Length};

fn readable_page<'a, Message: 'a>() -> Element<'a, Message> {
    let inner = column![
        text("가독성 있는 본문 레이아웃").size(26),
        text("창이 아무리 넓어져도 본문 폭은 640px을 넘지 않습니다."),
    ]
    .spacing(12)
    .max_width(640);

    container(inner)
        .center_x(Length::Fill)
        .padding(24)
        .into()
}
```

### `clip(true)`로 영역 밖 넘침 방지하기

고정 크기 컨테이너 안의 내용이 넘칠 때 다른 위젯을 침범하지 않도록 하려면 `container(...).clip(true)`를 호출합니다. 반대로 스크롤이 필요하다면 8장에서 다룰 `scrollable`로 감싸야 합니다.

---

## 6. 실습 예제: 반응형 대시보드 골격 만들기

지금까지 배운 `Length::Fixed`, `Length::Fill`, `Length::FillPortion`, 정렬, `Space`, `max_width`를 모두 결합해 실제 데스크톱 앱과 닮은 반응형 대시보드 레이아웃을 완성해 보겠습니다. 창 크기를 자유롭게 늘리고 줄이며 각 영역이 어떻게 반응하는지 확인해 보세요.

```rust
use iced::widget::{button, column, container, horizontal_space, row, text, vertical_space};
use iced::{Alignment, Element, Length, Task, Theme};

fn main() -> iced::Result {
    iced::application("Length와 정렬 실습 - 대시보드", Dashboard::update, Dashboard::view)
        .theme(|_| Theme::Light)
        .window_size((960.0, 600.0))
        .run()
}

#[derive(Default)]
struct Dashboard {
    selected_menu: usize,
    compact_sidebar: bool,
}

#[derive(Debug, Clone)]
enum Message {
    SelectMenu(usize),
    ToggleSidebar,
}

impl Dashboard {
    fn update(&mut self, message: Message) -> Task<Message> {
        match message {
            Message::SelectMenu(idx) => self.selected_menu = idx,
            Message::ToggleSidebar => self.compact_sidebar = !self.compact_sidebar,
        }
        Task::none()
    }

    fn view(&self) -> Element<'_, Message> {
        let menu_items = ["개요", "통계", "알림", "설정"];

        let sidebar_width = if self.compact_sidebar {
            Length::Fixed(84.0)
        } else {
            Length::Fixed(200.0)
        };

        let mut sidebar_col = column![
            button(if self.compact_sidebar { "▶" } else { "◀ 접기" })
                .width(Length::Fill)
                .on_press(Message::ToggleSidebar),
        ]
        .spacing(8);

        for (idx, label) in menu_items.iter().enumerate() {
            let prefix = if idx == self.selected_menu { "● " } else { "" };
            let text_label = if self.compact_sidebar {
                label.chars().next().unwrap_or('?').to_string()
            } else {
                format!("{prefix}{label}")
            };

            sidebar_col = sidebar_col.push(
                button(text(text_label).align_x(iced::alignment::Horizontal::Left))
                    .width(Length::Fill)
                    .on_press(Message::SelectMenu(idx)),
            );
        }

        sidebar_col = sidebar_col
            .push(vertical_space())
            .push(text("v0.1").size(12));

        let sidebar = container(sidebar_col)
            .width(sidebar_width)
            .height(Length::Fill)
            .padding(12)
            .style(container::bordered_box);

        // 상단 헤더 바
        let header = row![
            text(format!("현재 화면: {}", menu_items[self.selected_menu])).size(22),
            horizontal_space(),
            text("창 크기를 조절해 보세요").size(13),
        ]
        .align_y(Alignment::Center)
        .width(Length::Fill);

        // FillPortion으로 비율이 다른 3개의 카드 배치 (1 : 2 : 1)
        let cards = row![
            stat_card("방문자", "1,280명", 1),
            stat_card("주간 활성 프로젝트", "14개 진행 중", 2),
            stat_card("이슈", "3건", 1),
        ]
        .spacing(12)
        .width(Length::Fill);

        let main_area = container(
            column![
                header,
                cards,
                container(text("본문 영역 (가로·세로 남은 공간 전체 차지)"))
                    .center(Length::Fill)
                    .style(container::bordered_box),
                row![
                    text("상태: 정상").size(12),
                    horizontal_space(),
                    text("마지막 갱신: 방금 전").size(12),
                ]
                .align_y(Alignment::Center),
            ]
            .spacing(16)
            .height(Length::Fill),
        )
        .width(Length::Fill)
        .height(Length::Fill)
        .padding(20);

        row![sidebar, main_area]
            .width(Length::Fill)
            .height(Length::Fill)
            .into()
    }
}

fn stat_card<'a>(title: &'a str, value: &'a str, portion: u16) -> Element<'a, Message> {
    container(
        column![
            text(title).size(13),
            text(value).size(24),
        ]
        .spacing(6),
    )
    .width(Length::FillPortion(portion))
    .padding(16)
    .style(container::bordered_box)
    .into()
}
```

### 코드에서 주목할 포인트

1. **고정 + 유연 조합**: `sidebar`는 `Fixed(200.0)`(또는 접혔을 때 `Fixed(84.0)`)이고, `main_area`는 `Fill`이므로 창 너비를 조절해도 사이드바는 유지되고 본문만 유연히 변합니다.
2. **`FillPortion` 비율 카드**: `cards` 행에서 `1 : 2 : 1` 비율을 지정해 가운데 카드가 항상 양옆 카드의 두 배 너비를 유지합니다.
3. **`center(Length::Fill)`**: 중앙 안내 문구는 컨테이너를 남은 공간 전체로 채운 동시에 가로·세로 정중앙에 배치했습니다.
4. **푸터 하단 고정**: `main_area` 내부 `column`에서 `container(...).center(Length::Fill)`이 남은 세로 공간을 모두 흡수하므로 하단 상태 표시줄이 자연스럽게 바닥에 붙습니다.

---

## 7. 자주 겪는 레이아웃 함정과 해결법

| 증상 | 주요 원인 | 해결 방법 |
|---|---|---|
| `align_x(Center)`를 줬는데 움직이지 않음 | 부모 `container`/`column`/`text`의 `width`가 `Shrink`임 | `.width(Length::Fill)` 또는 `.center_x(Length::Fill)` 추가 |
| `row` 안의 버튼 하나가 사라지거나 0px로 줄어듦 | 다른 자식이 고정 폭으로 공간을 모두 쓰거나 `FillPortion(0)` 사용 | `Fill` 사용, 창 최소 크기 설정, `max_width` 활용 |
| 창을 줄일 때 내용이 오른쪽으로 잘림 | `Fixed` 너비 합계가 창 폭보다 큼 | `Fixed`를 `FillPortion`으로 바꾸거나 `scrollable` 사용 |
| `vertical_space()`가 동작하지 않음 | 부모 `column`의 `height`가 `Shrink`임 | `column`에 `.height(Length::Fill)` 지정 |
| `text`가 가운데 정렬되지 않음 | `text`의 기본 너비가 `Shrink`임 | `text(...).width(Length::Fill).align_x(Center)` 지정 |

---

## 요약

- `Length`는 `Fill`, `FillPortion(u16)`, `Shrink`, `Fixed(f32)` 네 가지 변형으로 위젯 크기를 결정합니다.
- `row`와 `column`은 `Fixed`/`Shrink` 자식을 먼저 계산한 뒤 남은 공간을 `Fill`/`FillPortion` 자식에게 비율로 나눕니다.
- 정렬(`align_x`, `align_y`)이 효과를 내려면 컨테이너가 자식보다 커야 합니다. 편의 메서드 `center_x`, `center_y`, `center`를 적극 활용하세요.
- 주축(가로 `row`, 세로 `column`)의 공간 배분에는 `horizontal_space()`, `vertical_space()`, `Space::new`를 사용합니다.
- `max_width`로 긴 줄의 가독성을 지키고, `padding`과 `spacing`의 일관된 단위로 시각적 균형을 잡으세요.

---

## 연습문제

1. `row` 안에 세 개의 색 박스(또는 `bordered_box` 컨테이너)를 놓고 너비를 각각 `FillPortion(1)`, `FillPortion(2)`, `FillPortion(3)`으로 설정한 뒤, 창 너비를 600px에서 1200px로 늘릴 때 각 박스의 너비 비율이 어떻게 유지되는지 확인해 보세요.
2. 로그인 카드를 화면 정중앙에 배치하세요. 카드 자체는 `max_width(360)`을 갖고 내부 요소는 세로 간격 `12px`로 정렬되도록 구현해 보세요.
3. 상단 툴바를 만들어 왼쪽에는 앱 로고 텍스트, 가운데에는 "검색" 표시 박스(고정 폭 240px), 오른쪽에는 "알림"·"프로필" 버튼이 놓이게 `horizontal_space()`를 활용해 배치해 보세요.
4. `Dashboard` 예제의 `stat_card`를 수정해 `title`은 왼쪽 위, `value`는 오른쪽 아래에 정렬되도록 `container`와 `vertical_space()`를 조합해 보세요.
5. `Length::Fill`이 지정된 자식을 `Length::Shrink`인 부모 `container` 안에 넣으면 어떤 일이 일어나는지 직접 코드를 작성해 관찰하고, 그 이유를 제약 전파 원리로 설명해 보세요.

---

📖 [◀ 이전: 4장. 레이아웃(row, column, container)](ch04-레이아웃기초.md) | [목차](00-목차.md) | [다음: 6장. 기본 위젯과 상호작용 ▶](ch06-기본위젯과상호작용.md)
