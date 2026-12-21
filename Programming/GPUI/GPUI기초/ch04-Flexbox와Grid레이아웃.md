# 4장. Flexbox와 Grid 레이아웃

📖 [◀ 이전: 3장. 엘리먼트와 스타일링 기초](ch03-엘리먼트와스타일링기초.md) | [목차](00-목차.md) | [다음: 5장. 텍스트, 이미지와 SVG 에셋 ▶](ch05-텍스트이미지와SVG에셋.md)

---

3장에서 엘리먼트 하나하나에 크기, 여백, 색상, 그림자를 입히는 법을 배웠습니다. 하지만 실제 데스크톱 애플리케이션은 수십, 수백 개의 엘리먼트가 창 크기 변화에 맞춰 유기적으로 자리를 나누고 정렬되어야 합니다. 예를 들어 코드 에디터 창을 옆으로 늘리면 사이드바 너비는 그대로 유지되면서 가운데 편집 영역만 부드럽게 넓어져야 합니다.

GPUI는 이러한 기하학적 배치 문제를 해결하기 위해 현대 웹 표준인 **Flexbox**와 **CSS Grid** 레이아웃 모델을 그대로 채택했습니다. 이 장에서는 GPUI의 레이아웃 계산을 책임지는 **Taffy 엔진**의 원리를 살펴보고, Flexbox의 주축·교차축 정렬, 실무에서 가장 자주 마주치는 `min_w_0()` 함정, CSS Grid를 활용한 대시보드 구성, `relative`/`absolute` 오버레이 배치까지 단계별로 마스터합니다. 마지막에는 IDE 스타일의 3단 레이아웃을 직접 조립해 보겠습니다.

---

## 4.1 Taffy 레이아웃 엔진 소개

GPUI는 자체적으로 레이아웃 알고리즘을 바닥부터 구현하는 대신, Rust 생태계의 검증된 CSS 레이아웃 엔진인 **Taffy**를 내부에 통합해 사용합니다. Taffy는 브라우저 엔진 수준의 Flexbox와 CSS Grid 명세를 순수 Rust로 구현한 고성능 크레이트입니다.

매 프레임이 그려질 때 GPUI의 레이아웃 단계는 다음 순서로 진행됩니다.

1. **스타일 수집**: 여러분이 `div().flex().gap_4().w(px(240.))`처럼 작성한 `StyleRefinement`가 Taffy가 이해하는 `taffy::Style` 노드로 변환됩니다.
2. **트리 구축 (`request_layout`)**: 엘리먼트 트리를 순회하며 부모-자식 관계를 Taffy 트리에 등록합니다. 텍스트나 이미지처럼 고유한 내재 크기(intrinsic size)를 가진 리프(leaf) 요소는 측정 콜백(measure function)과 함께 등록됩니다.
3. **기하 계산 (`compute_layout`)**: Taffy가 루트 창 크기(`AvailableSpace`)를 기준으로 전체 트리의 모든 노드 좌표(`x`, `y`)와 최종 크기(`width`, `height`)를 계산합니다.
4. **그리기 준비 및 페인팅 (`prepaint` → `paint`)**: 계산된 `Bounds<Pixels>`(위치 + 크기)를 바탕으로 히트박스 등록, 클리핑, 그리고 GPU 렌더링 명령 생성을 수행합니다.

이 구조 덕분에 개발자는 픽셀 좌표를 일일이 손으로 더하고 뺄 필요 없이, **"어떻게 배치할 것인가"를 선언적으로 기술**하기만 하면 창 리사이즈나 HiDPI 스케일 변화에도 깨지지 않는 견고한 레이아웃을 얻을 수 있습니다.

---

## 4.2 Flexbox 핵심 개념

Flexbox는 1차원 축(가로 또는 세로)을 따라 자식 요소들을 정렬하고 남는 공간을 분배하는 데 최적화된 레이아웃 모델입니다. GPUI UI 코드의 80% 이상이 Flexbox로 작성됩니다.

### 컨테이너 선언과 방향 설정

어떤 `div()`를 Flex 컨테이너로 만들려면 `.flex()`를 호출합니다. 그다음 자식 요소들이 나열되는 방향인 **주축(Main Axis)**을 지정합니다.

- `.flex().flex_row()`: **가로 방향** 배치 (왼쪽 → 오른쪽, 기본값)
- `.flex().flex_col()`: **세로 방향** 배치 (위쪽 → 아래쪽)
- `.flex().flex_row_reverse()` / `.flex_col_reverse()`: 반대 방향 배치

> **주의**: `.flex_col()`만 호출하고 `.flex()`를 빠뜨리면 `display: flex`가 활성화되지 않아 `flex_col()`이 적용되지 않는 경우가 있습니다. (버전에 따라 단축 동작이 다를 수 있으므로) 항상 `.flex().flex_col()` 또는 `.flex().flex_row()`처럼 **`.flex()`를 명시적으로 함께 쓰는 습관**을 들이는 것이 안전합니다.

### 주축(Main Axis)과 교차축(Cross Axis)

Flexbox에서 가장 중요한 개념은 **주축**과 **교차축**의 구분입니다.

- **`justify_*`**: **주축** 방향의 정렬과 간격 분배를 결정합니다.
- **`items_*`**: 주축에 수직인 **교차축** 방향의 정렬을 결정합니다.

![Flexbox 주축과 교차축 정렬 규칙](images/ch04-flexbox-layout.svg)

위 다이어그램을 기준으로 `flex_row()`와 `flex_col()`에서 축의 방향이 어떻게 바뀌는지 꼭 확인해 두세요.

| 설정 | 주축 (`justify_*`) | 교차축 (`items_*`) |
| :--- | :--- | :--- |
| `.flex().flex_row()` | 수평 (좌 ↔ 우) | 수직 (상 ↕ 하) |
| `.flex().flex_col()` | 수직 (상 ↕ 하) | 수평 (좌 ↔ 우) |

### 주요 정렬 메서드 정리

**주축 정렬 (`justify_*`)**:
- `.justify_start()`: 주축 시작점에 밀착 (기본값)
- `.justify_center()`: 주축 중앙에 모음
- `.justify_end()`: 주축 끝점에 밀착
- `.justify_between()`: 첫 항목과 마지막 항목을 양 끝에 붙이고 사이 간격을 균등 분배 (헤더 좌우 배치에 가장 많이 쓰임)
- `.justify_around()` / `.justify_evenly()`: 각 항목 주변에 균등한 여백 배분

**교차축 정렬 (`items_*`)**:
- `.items_stretch()`: 교차축 전체 크기로 자식을 늘림 (기본값)
- `.items_start()`: 교차축 시작점에 맞춤
- `.items_center()`: 교차축 중앙에 맞춤 (아이콘과 텍스트 수직 중앙 정렬의 필수 메서드)
- `.items_end()`: 교차축 끝점에 맞춤

```rust
use gpui::{div, prelude::*, px, rgb};

// 좌측 로고, 중앙 타이틀, 우측 액션 버튼이 배치되는 헤더 바
fn header_bar() -> impl IntoElement {
    div()
        .w_full()
        .h_12()
        .px_4()
        .bg(rgb(0x181825))
        .border_b_1()
        .border_color(rgb(0x313244))
        .flex()
        .flex_row()
        .items_center()      // 수직(교차축) 가운데 정렬
        .justify_between()   // 수평(주축) 양 끝 및 균등 분배
        .child(div().text_color(rgb(0x89b4fa)).child("GPUI Studio"))
        .child(div().text_color(rgb(0xa6adc8)).child("main.rs — 편집 중"))
        .child(
            div()
                .flex()
                .flex_row()
                .items_center()
                .gap_2()
                .child(div().px_2().py_1().rounded_md().bg(rgb(0x313244)).child("빌드"))
                .child(div().px_2().py_1().rounded_md().bg(rgb(0x89b4fa)).text_color(rgb(0x11111b)).child("실행")),
        )
}
```

---

## 4.3 크기 분배, 줄바꿈과 `min_w_0()` 함정

Flex 컨테이너 내부에 남는 공간이 있거나, 반대로 공간이 부족할 때 각 자식이 얼마나 늘어나고 줄어들지를 제어하는 것이 `flex_grow`, `flex_shrink`, `flex_basis`입니다.

### 유연한 크기 분배 단축 메서드

| 메서드 | CSS 동등 속성 | 실무 용도 |
| :--- | :--- | :--- |
| `.flex_1()` | `flex: 1 1 0%` | 남은 공간을 모두 차지 (본문 영역, 가변 입력창) |
| `.flex_auto()` | `flex: 1 1 auto` | 자신의 콘텐츠 크기를 기준으로 남는 공간을 나눠 가짐 |
| `.flex_none()` | `flex: none` (`0 0 auto`) | 늘어나지도 줄어들지도 않음 (고정 크기 버튼, 배지) |
| `.flex_grow()` | `flex-grow: 1` | 여유 공간이 있을 때만 늘어남 |
| `.flex_shrink_0()` | `flex-shrink: 0` | 공간이 부족해도 절대 찌그러지지 않음 (사이드바, 아이콘 필수!) |
| `.flex_wrap()` | `flex-wrap: wrap` | 공간이 부족하면 다음 줄로 자동 줄바꿈 (태그 목록, 칩 UI) |

특히 **고정 너비 사이드바나 아바타 아이콘에 `.flex_shrink_0()`을 붙이는 습관**은 매우 중요합니다. 이 속성이 없으면 창을 좁혔을 때 고정 너비로 지정한 사이드바(`w(px(240.))`)나 원형 아바타(`size_10()`)가 찌그러져 타원형으로 변해 버립니다.

```rust
// 태그 목록: 공간이 부족하면 자동으로 다음 줄로 넘어감
fn tag_list(tags: &[&'static str]) -> impl IntoElement {
    div()
        .flex()
        .flex_row()
        .flex_wrap()
        .gap_2()
        .children(tags.iter().map(|tag| {
            div()
                .flex_none()
                .px_2p5()
                .py_1()
                .rounded_full()
                .bg(rgb(0x313244))
                .text_xs()
                .text_color(rgb(0xcdd6f4))
                .child(*tag)
        }))
}
```

### 실무에서 가장 자주 겪는 함정: `min_w_0()`과 `min_h_0()`

Flexbox 명세(그리고 Taffy의 정확한 구현)에는 초보자가 100% 한 번은 당하는 규칙이 있습니다. 바로 **Flex 아이템의 기본 최소 크기(`min-width`, `min-height`)가 `0`이 아니라 `auto`(내부 콘텐츠의 최소 크기)**라는 점입니다.

다음 시나리오를 생각해 봅시다. `flex_1()`을 준 본문 컨테이너 안에 아주 긴 파일 경로 텍스트가 들어 있고, 넘치는 부분을 말줄임(`truncate()`)하거나 잘라내고(`overflow_hidden()`) 싶습니다.

```rust
// ❌ 흔한 실수: min_w_0()이 없어서 긴 텍스트가 부모 밖으로 밀고 나감!
div()
    .flex()
    .flex_row()
    .w(px(300.))
    .child(div().w(px(80.)).flex_shrink_0().child("파일:"))
    .child(
        div()
            .flex_1()
            .overflow_hidden()
            .child("c:/very/long/path/to/my/rust/project/src/components/editor_pane.rs"),
    )
```

위 코드를 실행하면 `flex_1()`이 남은 `220px` 안에 갇히지 않고, 긴 문자열의 원래 너비만큼 늘어나 버려 전체 레이아웃이 깨집니다. `min-width: auto` 때문에 Taffy가 "콘텐츠보다 작아질 수 없다"고 판단하기 때문입니다.

해결책은 단 한 줄, **`.min_w_0()`**을 추가하는 것입니다(세로 방향 `flex_col()`에서 스크롤 영역이 넘칠 때는 **`.min_h_0()`**).

```rust
// ✅ 올바른 패턴: flex_1()과 min_w_0()을 짝지어 사용
div()
    .flex()
    .flex_row()
    .w(px(300.))
    .child(div().w(px(80.)).flex_shrink_0().child("파일:"))
    .child(
        div()
            .flex_1()
            .min_w_0()          // 최소 너비를 0으로 풀어주어 축소를 허용!
            .overflow_hidden()
            .whitespace_nowrap()
            .truncate()
            .child("c:/very/long/path/to/my/rust/project/src/components/editor_pane.rs"),
    )
```

> **팁**: `flex_1()`로 가변 영역을 만들 때, 가로 축이면 `.flex_1().min_w_0()`, 세로 축이면 `.flex_1().min_h_0()`을 공식처럼 함께 적어 두면 레이아웃 넘침 버그의 대부분을 사전에 예방할 수 있습니다.

---

## 4.4 CSS Grid 레이아웃

Flexbox가 1차원(행 또는 열) 배치에 강하다면, **CSS Grid**는 행과 열을 동시에 제어하는 **2차원 격자 레이아웃**에 최적화되어 있습니다. 대시보드 통계 카드, 이미지 갤러리, 설정 폼(라벨 열 + 입력 열) 등을 만들 때 Flexbox를 여러 겹 중첩하는 것보다 훨씬 간결합니다.

### Grid 주요 메서드

- `.grid()`: `display: grid` 활성화
- `.grid_cols(n)`: `n`개의 균등 너비 열 생성 (`repeat(n, minmax(0, 1fr))`)
- `.grid_rows(n)`: `n`개의 균등 높이 행 생성
- `.col_span(n)` / `.col_span_full()`: 자식 요소가 `n`개의 열(또는 전체 열)을 가로질러 차지
- `.row_span(n)` / `.row_span_full()`: 자식 요소가 `n`개의 행을 세로로 차지
- `.gap_4()`, `.gap_x_4()`, `.gap_y_3()`: 셀 사이 간격 지정

### 예제: 3열 대시보드 카드 그리드

다음은 상단에 3개의 요약 지표 카드를 나란히 두고, 하단에는 2열을 차지하는 메인 차트 영역과 1열을 차지하는 최근 활동 패널을 배치하는 대시보드 예제입니다.

```rust
use gpui::{div, prelude::*, px, rgb};

fn stat_card(title: &'static str, value: &'static str, delta: &'static str) -> impl IntoElement {
    div()
        .p_4()
        .rounded_xl()
        .bg(rgb(0x1e1e2e))
        .border_1()
        .border_color(rgb(0x313244))
        .flex()
        .flex_col()
        .gap_2()
        .child(div().text_xs().text_color(rgb(0xa6adc8)).child(title))
        .child(div().text_2xl().text_color(rgb(0xcdd6f4)).child(value))
        .child(div().text_xs().text_color(rgb(0xa6e3a1)).child(delta))
}

fn dashboard_grid() -> impl IntoElement {
    div()
        .w_full()
        .p_6()
        .grid()
        .grid_cols(3)    // 3개의 균등한 열
        .gap_4()         // 행/열 간격 모두 16px
        // 1행: 1칸씩 차지하는 지표 카드 3개
        .child(stat_card("일일 빌드 수", "1,428", "+12.4% 지난주 대비"))
        .child(stat_card("평균 프레임 시간", "2.1 ms", "480 FPS 여유"))
        .child(stat_card("메모리 사용량", "64 MB", "-8.2% 최적화됨"))
        // 2행 좌측: 2개 열을 병합(col_span(2))하는 넓은 차트 패널
        .child(
            div()
                .col_span(2)
                .h(px(220.))
                .p_5()
                .rounded_xl()
                .bg(rgb(0x1e1e2e))
                .border_1()
                .border_color(rgb(0x313244))
                .flex()
                .flex_col()
                .justify_between()
                .child(div().text_sm().text_color(rgb(0xcdd6f4)).child("프레임 타임 추이 (2열 병합)"))
                .child(div().text_xs().text_color(rgb(0x6c7086)).child("[여기에 캔버스 차트가 배치됩니다]")),
        )
        // 2행 우측: 나머지 1개 열을 차지하는 로그 패널
        .child(
            div()
                .col_span(1)
                .h(px(220.))
                .p_5()
                .rounded_xl()
                .bg(rgb(0x1e1e2e))
                .border_1()
                .border_color(rgb(0x313244))
                .flex()
                .flex_col()
                .gap_2()
                .child(div().text_sm().text_color(rgb(0xcdd6f4)).child("최근 이벤트"))
                .child(div().text_xs().text_color(rgb(0xa6adc8)).child("• 셰이더 파이프라인 초기화 완료"))
                .child(div().text_xs().text_color(rgb(0xa6adc8)).child("• 워크스페이스 인덱싱 완료"))
                .child(div().text_xs().text_color(rgb(0xa6adc8)).child("• LSP 서버 연결됨")),
        )
}
```

`grid_cols(3)`은 각 열의 최소 크기를 자동으로 `0`으로 설정(`minmax(0, 1fr)`)하므로, Flexbox와 달리 긴 텍스트가 열 너비를 망가뜨리는 문제가 훨씬 적습니다.

---

## 4.5 위치 지정(Positioning)과 쌓임 순서

일반적인 문서 흐름(Flexbox/Grid)에서 벗어나 다른 요소 위에 배지(Badge), 플로팅 툴바, 드롭다운 메뉴, 모달 백드롭을 겹쳐 그려야 할 때는 **절대 위치 지정(`absolute`)**을 사용합니다.

### `relative()`와 `absolute()`의 짝꿍 관계

- **기준 컨테이너**: `.relative()`를 지정합니다.
- **오버레이 자식**: `.absolute()`와 함께 `.top_*()`, `.right_*()`, `.bottom_*()`, `.left_*()` 또는 네 방향을 모두 `0`으로 채우는 `.inset_0()`을 지정합니다.

`absolute()` 요소는 일반 레이아웃 흐름에서 완전히 빠지므로 형제 요소들의 위치 계산에 영향을 주지 않으며, 가장 가까운 `.relative()` 조상의 경계 상자를 기준으로 좌표가 결정됩니다.

### 쌓임 순서(Paint Order)와 `overflow_hidden()`

GPUI는 CSS의 `z-index`를 별도로 두는 대신, **엘리먼트 트리의 선언 순서(뒤에 추가된 자식이 위에 그려짐)**를 기본 쌓임 순서로 삼습니다. 따라서 오버레이나 배지는 기준 컨테이너 안에서 **가장 마지막 `.child(...)`**로 배치하면 자연스럽게 다른 콘텐츠 위에 그려집니다. (팝업이나 툴팁처럼 모든 클리핑을 뚫고 최상단에 띄워야 할 때는 후반 장에서 다룰 `deferred(...)` 엘리먼트를 사용합니다.)

또한 컨테이너 바깥으로 삐져나오는 자식(예: 둥근 카드 모서리를 넘는 이미지나 배경 효과)을 깔끔하게 잘라내려면 부모에 `.overflow_hidden()`을 지정합니다.

```rust
use gpui::{div, hsla, prelude::*, px, rgb};

// 1. 아이콘 우상단에 알림 개수 배지 띄우기
fn notification_icon(unread: usize) -> impl IntoElement {
    div()
        .relative()                 // 절대 위치의 기준점
        .size_10()
        .rounded_lg()
        .bg(rgb(0x313244))
        .flex()
        .items_center()
        .justify_center()
        .child("🔔")
        .when(unread > 0, |this| {
            this.child(
                div()
                    .absolute()
                    .top(px(-4.))   // 음수 오프셋으로 모서리에 살짝 걸치기
                    .right(px(-4.))
                    .min_w(px(18.))
                    .h(px(18.))
                    .px_1()
                    .rounded_full()
                    .bg(rgb(0xf38ba8))
                    .text_color(rgb(0x11111b))
                    .text_xs()
                    .flex()
                    .items_center()
                    .justify_center()
                    .child(format!("{unread}")),
            )
        })
}

// 2. 카드 위에 반투명 모달/로딩 오버레이 덮기
fn card_with_overlay(is_loading: bool) -> impl IntoElement {
    div()
        .relative()
        .overflow_hidden()          // 오버레이도 부모의 rounded_xl 모서리에 맞춰 잘림
        .w(px(300.))
        .h(px(160.))
        .p_4()
        .rounded_xl()
        .bg(rgb(0x1e1e2e))
        .child("카드 본문 콘텐츠입니다.")
        .when(is_loading, |this| {
            this.child(
                div()
                    .absolute()
                    .inset_0()      // top: 0, right: 0, bottom: 0, left: 0
                    .bg(hsla(0.0, 0.0, 0.0, 0.55))
                    .flex()
                    .items_center()
                    .justify_center()
                    .text_color(rgb(0xcdd6f4))
                    .child("불러오는 중..."),
            )
        })
}
```

> **주의**: 위 `notification_icon`처럼 배지가 음수 오프셋(`top(px(-4.))`)으로 부모 경계 밖으로 살짝 나와야 하는 경우에는 부모에 `.overflow_hidden()`을 걸면 배지가 잘려 버립니다. 반면 `card_with_overlay`처럼 둥근 모서리 안쪽에 딱 맞게 채워야 할 때는 `.overflow_hidden()`이 필수입니다.

---

## 4.6 실전 레이아웃 예제: IDE 스타일 3단 레이아웃

Zed나 VS Code 같은 데스크톱 개발 도구의 전형적인 뼈대는 **상단 헤더 + 중앙 영역(좌측 고정 사이드바 + 가변 메인 에디터) + 하단 상태바** 구조입니다. 지금까지 배운 Flexbox, 크기 고정(`flex_shrink_0`), 가변 확장(`flex_1` + `min_w_0` / `min_h_0`), Grid, 절대 위치 오버레이를 모두 통합해 실행 가능한 IDE 껍데기를 완성해 봅시다.

```rust
use gpui::{
    div, prelude::*, px, rgb, App, Application, Bounds, Context, Render, Window, WindowBounds,
    WindowOptions,
};

struct IdeShell {
    selected_file: usize,
    files: Vec<&'static str>,
}

impl IdeShell {
    fn new() -> Self {
        Self {
            selected_file: 0,
            files: vec!["src/main.rs", "src/layout.rs", "src/theme.rs", "Cargo.toml"],
        }
    }
}

impl Render for IdeShell {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let bg_crust = rgb(0x11111b);
        let bg_mantle = rgb(0x181825);
        let bg_base = rgb(0x1e1e2e);
        let border = rgb(0x313244);
        let accent = rgb(0x89b4fa);

        // 최상위 루트: 창 전체를 채우는 세로 Flex 컨테이너
        div()
            .size_full()
            .bg(bg_base)
            .text_color(rgb(0xcdd6f4))
            .flex()
            .flex_col()
            // 1. 상단 헤더 (고정 높이 44px)
            .child(
                div()
                    .h(px(44.))
                    .flex_shrink_0()
                    .px_4()
                    .bg(bg_crust)
                    .border_b_1()
                    .border_color(border)
                    .flex()
                    .flex_row()
                    .items_center()
                    .justify_between()
                    .child(div().text_sm().text_color(accent).child("⚡ GPUI IDE"))
                    .child(
                        div()
                            .px_3()
                            .py_1()
                            .rounded_md()
                            .bg(bg_base)
                            .border_1()
                            .border_color(border)
                            .text_xs()
                            .text_color(rgb(0xa6adc8))
                            .child(format!("열린 파일: {}", self.files[self.selected_file])),
                    )
                    .child(div().text_xs().text_color(rgb(0xa6e3a1)).child("● Ready")),
            )
            // 2. 중앙 본문 영역 (남은 세로 공간 전체 차지: flex_1 + min_h_0)
            .child(
                div()
                    .flex_1()
                    .min_h_0()
                    .flex()
                    .flex_row()
                    // 2-A. 좌측 고정 사이드바 (너비 220px, 축소 금지)
                    .child(
                        div()
                            .w(px(220.))
                            .flex_shrink_0()
                            .h_full()
                            .bg(bg_mantle)
                            .border_r_1()
                            .border_color(border)
                            .p_3()
                            .flex()
                            .flex_col()
                            .gap_1()
                            .child(
                                div()
                                    .px_2()
                                    .pb_2()
                                    .text_xs()
                                    .text_color(rgb(0x6c7086))
                                    .child("탐색기 (EXPLORER)"),
                            )
                            .children(self.files.iter().enumerate().map(|(ix, name)| {
                                let is_selected = ix == self.selected_file;
                                div()
                                    .id(("file-item", ix))
                                    .px_2()
                                    .py_1p5()
                                    .rounded_md()
                                    .cursor_pointer()
                                    .text_sm()
                                    .when_else(
                                        is_selected,
                                        |d| d.bg(rgb(0x313244)).text_color(accent),
                                        |d| {
                                            d.text_color(rgb(0xbac2de))
                                                .hover(|s| s.bg(rgb(0x262637)))
                                        },
                                    )
                                    .on_click(cx.listener(move |this, _, _, cx| {
                                        this.selected_file = ix;
                                        cx.notify();
                                    }))
                                    .child(*name)
                            })),
                    )
                    // 2-B. 우측 가변 에디터 + 하단 요약 그리드 (남은 가로 공간 차지: flex_1 + min_w_0)
                    .child(
                        div()
                            .relative()
                            .flex_1()
                            .min_w_0()
                            .h_full()
                            .p_6()
                            .flex()
                            .flex_col()
                            .gap_4()
                            .child(
                                div()
                                    .text_lg()
                                    .child(format!("// {}", self.files[self.selected_file])),
                            )
                            .child(
                                div()
                                    .flex_1()
                                    .min_h_0()
                                    .p_4()
                                    .rounded_lg()
                                    .bg(bg_mantle)
                                    .border_1()
                                    .border_color(border)
                                    .text_sm()
                                    .text_color(rgb(0xa6adc8))
                                    .child("창의 크기를 자유롭게 조절해 보세요.\n좌측 사이드바는 220px로 고정되고, 이 본문 영역만 유연하게 확장됩니다."),
                            )
                            // 우하단 플로팅 단축키 힌트 (absolute 오버레이)
                            .child(
                                div()
                                    .absolute()
                                    .bottom_4()
                                    .right_4()
                                    .px_3()
                                    .py_1p5()
                                    .rounded_full()
                                    .bg(rgb(0x313244))
                                    .border_1()
                                    .border_color(rgb(0x45475a))
                                    .text_xs()
                                    .text_color(rgb(0xcdd6f4))
                                    .child("⌘P 빠른 열기"),
                            ),
                    ),
            )
            // 3. 하단 상태바 (고정 높이 28px)
            .child(
                div()
                    .h(px(28.))
                    .flex_shrink_0()
                    .px_3()
                    .bg(bg_crust)
                    .border_t_1()
                    .border_color(border)
                    .flex()
                    .flex_row()
                    .items_center()
                    .justify_between()
                    .text_xs()
                    .text_color(rgb(0xa6adc8))
                    .child("main*  •  UTF-8  •  Rust")
                    .child("Ln 1, Col 1  •  Spaces: 4"),
            )
    }
}

fn main() {
    Application::new().run(|cx: &mut App| {
        let bounds = Bounds::centered(None, gpui::size(px(900.), px(600.)), cx);
        cx.open_window(
            WindowOptions {
                window_bounds: Some(WindowBounds::Windowed(bounds)),
                ..Default::default()
            },
            |_window, cx| cx.new(|_cx| IdeShell::new()),
        )
        .unwrap();
    });
}
```

이 코드를 실행하고 창 모서리를 드래그해 크기를 키워 보거나 줄여 보세요. 상단 헤더(`44px`), 하단 상태바(`28px`), 좌측 사이드바(`220px`)는 `.flex_shrink_0()` 덕분에 크기가 흔들리지 않고, 중앙 본문만 `.flex_1().min_w_0()`과 `.flex_1().min_h_0()`의 조합으로 매끄럽게 반응하는 것을 확인할 수 있습니다.

---

## 요약

- GPUI는 Rust로 작성된 CSS 레이아웃 엔진 **Taffy**를 내장하여 선언적인 Flexbox 및 CSS Grid 레이아웃을 고속으로 계산합니다.
- Flexbox에서는 주축 방향(`flex_row()`, `flex_col()`)을 기준으로 **주축 정렬은 `justify_*`**, **교차축 정렬은 `items_*`**로 제어합니다.
- 고정 크기 영역에는 `.flex_shrink_0()`을, 남는 공간을 채우는 가변 영역에는 **`.flex_1().min_w_0()`**(가로) 또는 **`.flex_1().min_h_0()`**(세로)을 함께 지정해 콘텐츠 넘침 함정을 방지합니다.
- 2차원 격자 구조에는 `.grid()`, `.grid_cols(n)`, `.col_span(n)`, `.row_span(n)`을 사용해 깔끔한 대시보드나 카드 목록을 구성할 수 있습니다.
- 배지나 플로팅 툴바 같은 오버레이는 부모에 `.relative()`, 자식에 `.absolute()`와 오프셋(`.top_*`, `.right_*`, `.inset_0()`)을 지정하며, 나중에 선언된 자식이 위에 그려집니다.

---

## 연습문제

1. **축 방향 이해**: `.flex().flex_col().items_center().justify_between()`을 적용한 높이 `400px` 컨테이너 안에 자식 `div`가 2개 들어 있습니다. 두 자식은 수평과 수직 방향으로 각각 어디에 배치될까요?
2. **넘침 버그 수정**: 가로 `flex_row()` 안에 좌측 아이콘(`size_8()`), 중앙 긴 제목 텍스트, 우측 날짜 라벨(`2026-12-21`)을 배치했더니 창을 좁힐 때 아이콘이 찌그러지고 날짜가 화면 밖으로 밀려났습니다. 어떤 요소에 어떤 메서드를 추가해야 올바르게 동작할까요?
3. **사이드바 토글 추가**: 4.6절의 `IdeShell` 예제에 `sidebar_open: bool` 상태와 상단 헤더의 "사이드바 토글" 버튼을 추가해 보세요. 버튼 클릭 시 좌측 사이드바가 사라지고 에디터가 전체 너비를 차지하도록 `.when(self.sidebar_open, ...)`으로 구현합니다.
4. **4열 비대칭 대시보드**: CSS Grid를 사용해 4열(`grid_cols(4)`) 레이아웃을 구성하되, 왼쪽에는 2행을 세로로 차지(`row_span(2)`)하는 큰 요약 카드를 두고, 오른쪽 3열에는 상단 3개 카드와 하단 3열 병합(`col_span(3)`) 차트 패널을 배치해 보세요.
5. **우측 인스펙터 패널 확장**: `IdeShell`의 중앙 영역에 우측 인스펙터 패널(`w(px(260.))`, `flex_shrink_0()`)을 추가해 3단(탐색기 - 에디터 - 인스펙터) 구조를 완성하고, 에디터 영역 우상단에 닫기 버튼(`×`)이 달린 알림 배너를 `relative`/`absolute`로 띄워 보세요.

---

📖 [◀ 이전: 3장. 엘리먼트와 스타일링 기초](ch03-엘리먼트와스타일링기초.md) | [목차](00-목차.md) | [다음: 5장. 텍스트, 이미지와 SVG 에셋 ▶](ch05-텍스트이미지와SVG에셋.md)
