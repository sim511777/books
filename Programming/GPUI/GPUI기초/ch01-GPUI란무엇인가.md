# 1장. GPUI란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 창 ▶](ch02-개발환경설정과첫창.md)

---

Rust로 데스크톱 애플리케이션을 작성하려고 마음을 먹으면 곧바로 한 가지 고민에 부딪힙니다. "어떤 GUI 프레임워크를 선택해야 하는가?" 웹 기술을 감싸는 Electron이나 Tauri는 UI 생산성이 높지만 메모리 점유율과 입력 지연(latency)에서 아쉬움이 남고, 전통적인 네이티브 위젯 툴킷은 플랫폼마다 미묘하게 달라지는 동작과 복잡한 C/C++ FFI 바인딩을 떠안아야 합니다. **GPUI**는 바로 이 지점에서 출발한 GPU 가속 순수 Rust GUI 프레임워크입니다.

이 장에서는 GPUI가 어떤 공학적 문제를 해결하기 위해 탄생했는지 살펴보고, GPUI를 다른 프레임워크와 구별 짓는 **하이브리드 렌더링 아키텍처**와 세 가지 핵심 추상화(`Entity<T>`, `Render`/`RenderOnce`, `Element`)를 미리 둘러봅니다. 이어서 플랫폼별 GPU 백엔드와 오픈소스 생태계, 그리고 Slint·egui·iced·Tauri 등 기존 Rust GUI 도구들과의 비교를 통해 GPUI가 가장 빛나는 영역을 분명히 짚고 넘어가겠습니다.

---

## 1.1 GPUI의 탄생 배경: 왜 새 프레임워크를 만들었는가

GPUI는 고성능 협업 코드 에디터 **Zed**를 만들기 위해 Zed Industries가 직접 설계하고 구현한 UI 프레임워크입니다. Zed 개발팀(초기 Atom 에디터와 구문 분석기 Tree-sitter를 만들었던 주역들 포함)이 세운 첫 번째 목표는 매우 까다로웠습니다. **"120 FPS 고주사율 디스플레이에서도 키 입력에서 화면 출력까지의 지연을 인간이 체감할 수 없는 수준으로 낮추고, OS 네이티브에 가까운 감각을 유지하는 크로스플랫폼 데스크톱 앱을 만든다."**

### 120 FPS 프레임 예산과 텍스트 렌더링의 벽

60 FPS 환경에서 한 프레임을 그릴 수 있는 시간은 약 16.67ms이지만, 현대 노트북과 모니터에서 보편화된 **120 FPS 환경의 프레임 예산은 단 8.33ms**에 불과합니다. 이 8.33ms 안에 운영체제 입력 수신, 애플리케이션 상태 갱신, 레이아웃 계산, 텍스트 셰이핑, GPU 드로우 명령 제출, 화면 합성까지 모두 끝내야 화면 끊김(jank)이 발생하지 않습니다.

개발팀은 기존 선택지들을 면밀히 검토했지만, 코드 에디터처럼 텍스트 밀도가 극도로 높고 초당 수백 번의 스크롤·구문 강조·자동 완성 팝업이 일어나는 앱에는 각기 뚜렷한 한계가 있었습니다.

- **Electron / 웹뷰 기반 프레임워크**: HTML/CSS 생태계의 풍부함은 매력적이지만, 브라우저 엔진(Chromium)과 JavaScript 런타임이 차지하는 기본 메모리와 가비지 컬렉션(GC) 멈춤, DOM 노드 변경 시 발생하는 스타일 재계산과 리플로우(reflow) 비용 때문에 8.33ms 예산을 안정적으로 지키기 어렵습니다.
- **전통적 네이티브 툴킷(Qt, GTK 등)**: 성숙한 위젯을 제공하지만 C/C++ 객체 지향 상속 계층 위에 세워져 있어 Rust의 소유권·빌림 모델과 부자연스럽게 맞물립니다. 또한 에디터 캔버스처럼 커스텀 렌더링이 지배적인 화면에서는 결국 툴킷의 기본 위젯을 우회해 별도 그리기 계층을 작성해야 합니다.
- **기존 순수 Rust GUI 프레임워크(egui, iced 등)**:
  - **egui** 같은 순수 즉시 모드(immediate mode) 프레임워크는 개발 도구와 게임 오버레이에 훌륭하지만, 복잡한 중첩 키보드 포커스 트리, 정교한 텍스트 셰이핑(합자·다국어·OS IME 입력기), 네이티브 메뉴바와 창 통합을 대규모 데스크톱 앱 규모로 확장하기에는 구조적 제약이 큽니다.
  - **iced** 같은 순수 Elm 아키텍처 프레임워크는 단일 중앙 상태와 메시지 열거형(`Message`)을 통해 예측 가능한 데이터 흐름을 제공하지만, 수십 개의 패널·에디터 버퍼·터미널·비동기 LSP 클라이언트가 각기 독립적으로 갱신되는 대형 앱에서는 단일 거대 메시지 트리가 병목과 보일러플레이트로 이어지기 쉽습니다.

### 게임 엔진 수준의 GPU 파이프라인과 네이티브 텍스트의 결합

그래서 Zed 팀은 "웹의 Flexbox 레이아웃과 선언적 스타일링의 편리함", "게임 엔진 수준의 GPU 직접 렌더링 성능", 그리고 "Rust의 소유권·타입 안전성"을 하나로 결합한 자체 프레임워크 GPUI를 만들었습니다.

특히 **텍스트 렌더링**은 데스크톱 생산성 앱의 인상을 좌우하는 핵심 요소입니다. 게임 UI처럼 비트맵 폰트를 대충 확대해 그리면 글자가 흐릿해지고, CPU에서 매 프레임 텍스트를 다시 래스터화하면 프레임이 떨어집니다. GPUI는 각 운영체제의 네이티브 텍스트 엔진(macOS CoreText, Windows DirectWrite, Linux Fontconfig/FreeType)을 호출해 정확한 셰이핑과 서브픽셀 안티앨리어싱을 수행한 뒤, 생성된 글리프(glyph)를 **GPU 텍스처 아틀라스(glyph atlas)**에 캐싱합니다. 일단 캐시에 올라간 글자들은 다음 프레임부터 사각형 쿼드(quad)와 함께 GPU 인스턴싱 배치로 한꺼번에 그려지므로, 선명한 네이티브 텍스트 품질과 120 FPS 스크롤을 동시에 달성할 수 있습니다.

---

## 1.2 하이브리드 렌더링 아키텍처

GUI 프레임워크는 전통적으로 **보유 모드(Retained Mode)**와 **즉시 모드(Immediate Mode)** 두 진영으로 나뉩니다. GPUI는 어느 한쪽을 택하는 대신 두 방식의 강점을 결합한 **하이브리드 렌더링 아키텍처(Hybrid Rendering Architecture)**를 채택합니다. 핵심 아이디어는 단순합니다.

> **핵심 원칙**: 오래 살아남아야 하는 애플리케이션 상태는 **보유(Retained)**하고, 화면에 그릴 요소 트리는 매 프레임 가볍게 새로 만들어 **버린다(Ephemeral)**.

![GPUI 하이브리드 렌더링 아키텍처](images/ch01-gpui-architecture.svg)

위 다이어그램이 보여 주듯 GPUI의 한 프레임은 세 계층을 위에서 아래로 통과합니다. 각 계층이 맡은 역할을 차례대로 살펴보겠습니다.

### 1계층: 보유 상태 계층 (Retained State Layer)

애플리케이션의 모든 핵심 데이터와 뷰 상태는 프레임이 바뀌어도 사라지지 않고 `App` 내부의 중앙 엔티티 저장소(App Entity Store)에 보관됩니다.

- 개발자는 실제 데이터의 소유권을 직접 쥐는 대신 가벼운 핸들인 `Entity<T>`를 통해 상태에 접근합니다.
- `Render` 트레이트를 구현한 엔티티는 **뷰(View)** 역할을 합니다. 상태가 변경되었을 때 `cx.notify()`를 호출하면 해당 뷰만 "다시 그릴 필요가 있음(dirty)"으로 표시됩니다.
- 엔티티 간 의존성은 `cx.observe`와 `cx.subscribe`로 연결되고, 네트워크·파일 I/O 같은 비동기 작업은 `cx.spawn`으로 실행되어 결과가 도착하면 다시 엔티티를 갱신합니다.

### 2계층: 일시적 요소 트리 계층 (Ephemeral Element Tree)

뷰의 상태가 바뀌거나 창 크기가 변해 새 프레임이 필요해지면, GPUI는 변경된 뷰의 `render(&mut self, window: &mut Window, cx: &mut Context<Self>)` 메서드를 호출합니다.

- `render`는 `div()`, 텍스트, `RenderOnce` 컴포넌트 등을 조합해 **일시적인 요소(`Element`) 트리**를 반환합니다.
- 여기에는 **Virtual DOM이 전혀 없습니다.** 이전 프레임의 요소 트리와 새 프레임의 요소 트리를 비교(diffing)하는 대신, 매 프레임 요소 트리를 즉시 조립하고, 레이아웃을 계산하고, 화면에 그린 뒤 **그 프레임이 끝나면 곧바로 해제(drop)**합니다.
- 레이아웃 계산은 Rust로 작성된 CSS 레이아웃 엔진 **Taffy**가 담당하여 Flexbox와 CSS Grid 규칙에 따라 각 요소의 정확한 위치와 크기(`Bounds`)를 산출합니다.
- 이어서 **Prepaint** 단계에서 마우스 클릭·호버를 감지할 히트박스(hitbox)와 스크롤 오프셋을 등록하고, **Paint** 단계에서 사각형(quad), 테두리, 그림자, 텍스트 글리프, 이미지 같은 저수준 GPU 장면을 구성합니다.

### 3계층: GPU 가속 플랫폼 백엔드 (GPU-Accelerated Platform Backends)

Paint 단계가 끝나면 GPUI는 GPU가 이해할 수 있는 장면 프리미티브(scene primitives) 목록을 플랫폼별 그래픽스 백엔드로 넘깁니다. 셰이더는 둥근 모서리 사각형, 테두리, 그림자, 텍스처 아틀라스에서 가져온 텍스트 글리프를 인스턴싱(instancing) 기법으로 한꺼번에 GPU에 그려 넣습니다.

### 한 번의 클릭이 화면에 반영되기까지의 흐름

사용자가 화면의 버튼을 클릭했을 때 GPUI 내부에서 어떤 순서로 일이 벌어지는지 따라가 보면 하이브리드 구조가 훨씬 선명해집니다.

1. **OS 이벤트 수신**: 플랫폼 윈도우가 마우스 클릭 좌표와 버튼 정보를 GPUI `Window`로 전달합니다.
2. **히트 테스트(Hit Test)**: 직전 프레임의 Prepaint 단계에 등록해 둔 히트박스 목록에서 클릭 좌표와 겹치는 요소를 찾습니다.
3. **리스너 실행 및 상태 변경**: 해당 요소에 연결된 `on_click` 클로저(`cx.listener`)가 호출되어 `Entity<T>` 내부의 상태를 변경합니다.
4. **변경 알림(`cx.notify()`)**: 상태가 바뀐 뷰가 `cx.notify()`를 호출하면, GPUI는 이 뷰가 속한 창에 "다음 수직 동기화(vsync) 시점에 새 프레임을 그리라"는 표시를 남깁니다.
5. **요소 트리 재조립과 3단계 파이프라인**: 새 프레임이 시작되면 `render()`로 요소 트리를 만들고, `request_layout` → `prepaint` → `paint`를 거쳐 GPU에 제출한 뒤 요소 트리를 메모리에서 해제합니다.
6. **유휴 상태(Idle) 복귀**: 추가 이벤트나 애니메이션이 없으면 GPUI는 다음 입력이 올 때까지 렌더링 루프를 멈추고 CPU/GPU 사용량을 0%에 가깝게 유지합니다.

### 세 가지 GUI 패러다임 비교

| 비교 항목 | 전통적 보유 모드 (DOM / React) | 순수 즉시 모드 (egui / Dear ImGui) | GPUI 하이브리드 모드 |
| :--- | :--- | :--- | :--- |
| **상태 저장** | 컴포넌트 트리 또는 외부 스토어에 유지 | 사용자가 별도 구조체에 직접 보관 | `App` 저장소의 `Entity<T>`에 안전하게 보유 |
| **UI 트리 수명** | 메모리에 영구 유지, diffing으로 패치 | 매 프레임 함수 호출로 즉시 생성·소멸 | 매 프레임 `Element` 트리 생성 후 즉시 소멸 |
| **재렌더링 시점** | 상태 변경 시 가상 트리 비교 후 갱신 | 보통 매 프레임 또는 이벤트 시 전체 재실행 | `cx.notify()`나 입력 시 필요한 창만 갱신 |
| **Virtual DOM** | 필요 (React 등) | 없음 | 없음 |
| **복잡한 포커스·이벤트** | 잘 지원됨 | 중첩 구조가 깊어질수록 관리 어려움 | 포커스 트리·히트박스·액션 디스패치 내장 |

> **참고**: "매 프레임 요소 트리를 새로 만들면 느리지 않을까요?"라는 의문이 자연스럽게 들 수 있습니다. JavaScript 환경에서는 객체 할당과 GC 부담 때문에 Virtual DOM diffing이 필요하지만, Rust에는 GC가 없고 GPUI의 요소 빌더는 스택·아레나 친화적인 경량 구조체입니다. 실제로 수천 개의 `Element`를 조립하고 Taffy로 레이아웃을 계산하는 비용은 1ms 미만으로, 거대한 이전 트리를 메모리에 유지하며 재귀 비교하는 것보다 빠르고 메모리 사용량도 적습니다.

---

## 1.3 세 가지 핵심 기둥 미리보기

GPUI API는 겉으로 보기에 다양해 보이지만, 실제로는 **세 가지 추상화 기둥** 위에 서 있습니다. 이 세 기둥의 역할만 머릿속에 그려 두면 책의 나머지 내용을 훨씬 빠르게 소화할 수 있습니다.

| 기둥 | 대표 타입·트레이트 | 역할 | 수명 |
| :--- | :--- | :--- | :--- |
| **1. 상태 관리** | `Entity<T>`, `App`, `Context<T>` | 앱 데이터 보유, 관찰(`observe`), 이벤트 구독(`subscribe`), 비동기 갱신 | 앱 또는 참조가 유지되는 동안 지속 |
| **2. 선언적 뷰** | `Render`, `RenderOnce`, `IntoElement` | 상태를 UI 요소 트리로 변환, 재사용 가능한 컴포넌트 구성 | `Render` 엔티티는 지속, 반환된 요소는 1프레임 |
| **3. 저수준 요소** | `Element`, `div()`, `canvas()` | 레이아웃 요청(`request_layout`), 사전 준비(`prepaint`), GPU 그리기(`paint`) | 단일 프레임 내 생성 후 즉시 해제 |

### 첫 번째 기둥: `Entity<T>`로 Rust 소유권 문제 풀기

GUI 앱에서는 한 상태를 여러 위젯이 동시에 참조하고 수정해야 하는 상황이 흔합니다. 예를 들어 사이드바의 파일 목록, 상단 탭 바, 하단 상태 표시줄이 모두 현재 열린 문서 상태를 바라봅니다. 일반 Rust 코드에서 이를 `Rc<RefCell<T>>`로 직접 엮으면 순환 참조로 인한 메모리 누수나 중첩 콜백에서의 런타임 빌림 패닉(`BorrowMutError`)에 시달리기 쉽습니다.

GPUI는 모든 엔티티의 실제 메모리 소유권을 최상위 컨텍스트 `App`에 집중시키고, 사용자 코드에는 복사(`Clone`)가 가벼운 참조 카운트 핸들 `Entity<T>`만 건넵니다. 데이터를 읽거나 수정할 때는 반드시 `App` 컨텍스트를 통해 `entity.read(cx)` 또는 `entity.update(cx, |state, cx| ...)`를 호출합니다. 덕분에 Rust의 단일 가변 참조 규칙을 자연스럽게 지키면서도 여러 뷰가 안전하게 상태를 공유할 수 있습니다. 순환 참조를 끊어야 할 때는 약한 참조 핸들인 `WeakEntity<T>`를 사용합니다. (자세한 구조는 6장에서 깊이 다룹니다.)

### 두 번째 기둥: `Render`와 `RenderOnce`

GPUI는 UI 컴포넌트를 두 가지 역할로 명확히 구분합니다.

- **`Render`**: `Entity<Self>` 형태로 `App`에 등록되어 자체 상태와 생명주기를 가지는 **뷰(View)**입니다. 이벤트 리스너(`cx.listener`)를 연결하거나 `cx.notify()`로 자기 자신만 다시 그릴 수 있습니다.
- **`RenderOnce`**: 버튼, 배지, 카드처럼 자체 지속 상태 없이 부모가 넘겨준 속성(props)만 받아 한 번 렌더링되고 소비(`self` 이동)되는 **경량 컴포넌트**입니다. `#[derive(IntoElement)]`와 함께 사용하면 `Entity` 할당 비용조차 들지 않습니다.

### 세 번째 기둥: `Element`와 Tailwind풍 Rust 빌더 API

대부분의 UI는 `div()` 같은 내장 요소에 Tailwind CSS에서 영감을 받은 메서드 체이닝 빌더 API를 붙여 작성합니다. 아래 코드는 `RenderOnce`로 재사용 가능한 버튼 컴포넌트를 만들고, 이를 상태가 있는 `Render` 카운터 뷰 안에서 조합하는 맛보기 예제입니다.

```rust
use gpui::{
    div, prelude::*, px, rgb, App, ClickEvent, Context, FontWeight, SharedString, Window,
};

// 1) 상태 없는 경량 컴포넌트: RenderOnce
#[derive(IntoElement)]
struct PrimaryButton {
    id: SharedString,
    label: SharedString,
    on_click: Box<dyn Fn(&ClickEvent, &mut Window, &mut App) + 'static>,
}

impl RenderOnce for PrimaryButton {
    fn render(self, _window: &mut Window, _cx: &mut App) -> impl IntoElement {
        div()
            .id(self.id)
            .px_4()
            .py_2()
            .rounded(px(8.0))
            .bg(rgb(0x2563eb))
            .hover(|style| style.bg(rgb(0x1d4ed8)))
            .active(|style| style.bg(rgb(0x1e40af)))
            .cursor_pointer()
            .text_color(rgb(0xffffff))
            .on_click(move |event, window, cx| (self.on_click)(event, window, cx))
            .child(self.label)
    }
}

// 2) 자체 상태를 보유하는 뷰: Render
struct Counter {
    count: i32,
}

impl Render for Counter {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .flex_col()
            .items_center()
            .justify_center()
            .gap_4()
            .size_full()
            .bg(rgb(0x0f172a))
            .text_color(rgb(0xf8fafc))
            .child(
                div()
                    .text_xl()
                    .font_weight(FontWeight::BOLD)
                    .child(format!("현재 카운트: {}", self.count)),
            )
            .child(PrimaryButton {
                id: "increment-btn".into(),
                label: "1 증가".into(),
                on_click: Box::new(cx.listener(|this, _event, _window, cx| {
                    this.count += 1;
                    cx.notify();
                })),
            })
    }
}
```

이 짧은 코드에서도 GPUI의 핵심 설계 철학이 그대로 드러납니다.

1. **별도 마크업 언어 없음**: CSS 클래스 이름 오타나 런타임 문자열 파싱 오류 없이 모든 스타일 메서드(`.flex()`, `.gap_4()`, `.rounded(px(8.0))`)가 Rust 컴파일러의 타입 검사를 통과합니다.
2. **명시적인 소유권과 재렌더링**: `cx.listener(|this, event, window, cx| ...)`는 현재 뷰(`Entity<Counter>`)의 약한 핸들을 클로저에 캡처했다가 클릭 시점에 안전하게 `&mut Counter`와 `&mut Context<Counter>`를 빌려 줍니다. 상태를 바꾼 뒤에는 마법 같은 프록시 추적 대신 `cx.notify()`를 명시적으로 호출해 언제 다시 그려질지 코드만 보고도 정확히 알 수 있습니다.
3. **저수준으로 내려갈 수 있는 탈출구**: 표준 `div()`만으로 표현하기 어려운 차트, 코드 에디터 뷰포트, 커스텀 도형이 필요할 때는 `canvas()`나 `Element` 트레이트를 직접 구현해 GPU 프리미티브를 직접 그릴 수 있습니다.

예를 들어 `div()` 레이아웃 안에 GPU 사각형이나 커스텀 도형을 직접 그려 넣는 `canvas()` 요소는 다음과 같은 형태를 띱니다(세부 API는 14장에서 학습합니다).

```rust
use gpui::{canvas, fill, prelude::*, px, rgb, Window};

fn custom_accent_bar() -> impl gpui::IntoElement {
    canvas(
        // 1) prepaint 단계: 레이아웃이 확정된 bounds를 바탕으로 그릴 데이터를 준비
        |bounds, _window: &mut Window, _cx| bounds,
        // 2) paint 단계: GPU 장면(Scene)에 직접 프리미티브를 제출
        |bounds, _prepaint_data, window: &mut Window, _cx| {
            window.paint_quad(fill(bounds, rgb(0x38bdf8)));
        },
    )
    .w_full()
    .h(px(12.0))
}
```

이처럼 GPUI는 **고수준의 선언적 스타일링**(`div()`, `RenderOnce`)과 **저수준의 GPU 직접 제어**(`canvas()`, `Element`)를 하나의 요소 트리 안에서 자연스럽게 섞어 쓸 수 있도록 설계되어 있습니다.

### 세 가지 컨텍스트 타입 미리 익히기

앞으로 GPUI 코드를 읽을 때 가장 자주 마주치게 될 매개변수는 `window`와 `cx`입니다. 처음부터 세 컨텍스트 타입의 역할을 구분해 두면 함수 시그니처를 읽는 속도가 훨씬 빨라집니다.

| 타입 | 의미와 역할 | 주로 사용되는 위치 |
| :--- | :--- | :--- |
| **`App`** | 애플리케이션 전체의 최상위 상태·엔티티 저장소·전역(`Global`)·비동기 실행기를 소유 | `Application::run`, `RenderOnce::render`, 전역 콜백 |
| **`Window`** | 특정 데스크톱 창 하나의 크기, 포커스, 히트박스, GPU 장면 버퍼, 스케일 팩터 관리 | `Render::render`, `RenderOnce::render`, 이벤트 리스너 |
| **`Context<Self>`** | `App`을 감싸면서 현재 엔티티(`Self`)에 대한 기능(`cx.notify()`, `cx.listener()`, `cx.emit()`)을 추가 | `Render::render`, `entity.update`, `cx.new` 초기화 클로저 |

`Context<Self>`는 내부적으로 `Deref<Target = App>`과 `DerefMut`을 구현하므로, `App`이 제공하는 모든 메서드(`cx.new`, `cx.global`, `cx.open_window` 등)를 `Context<Self>` 위에서도 그대로 호출할 수 있습니다.

---

## 1.4 플랫폼별 GPU 백엔드와 독립 오픈소스 생태계

GPUI는 단일 그래픽 API에만 묶이지 않고, 각 운영체제에서 가장 안정적이고 성능이 뛰어난 네이티브 그래픽·윈도잉 백엔드를 직접 사용합니다.

| 운영체제 | GPU 렌더링 백엔드 | 윈도잉·텍스트·입력 통합 |
| :--- | :--- | :--- |
| **macOS** | **Metal** | Cocoa(`AppKit`), CoreText, 네이티브 메뉴바·트래픽 라이트 통합 |
| **Linux** | **Vulkan** (`blade-graphics` 경량 GPU 계층) | Wayland 및 X11 동시 지원, Fontconfig/FreeType, XKB 키맵 |
| **Windows** | **DirectX** (Direct3D 11) | Win32 API, DirectWrite 텍스트 셰이핑, DirectComposition |

각 플랫폼에서 OS의 네이티브 텍스트 셰이핑 엔진과 입력기(IME)를 연동하기 때문에, 한글·일본어·중국어 같은 조합형 문자 입력이나 고해상도 HiDPI(Retina) 디스플레이 스케일링도 웹뷰나 게임 UI 툴킷에 비해 훨씬 자연스럽게 동작합니다. 또한 리눅스 백엔드는 거대한 추상화 레이어 대신 경량 Vulkan 래퍼인 `blade-graphics`를 사용해 빌드 시간과 런타임 오버헤드를 함께 줄였습니다.

### 크로스플랫폼 일관성과 OS 네이티브 감각의 균형

GPU 직접 렌더링 프레임워크는 종종 "모든 플랫폼에서 똑같이 생겼지만, 어느 OS에서도 어색한 앱"을 만들기 쉽습니다. GPUI는 이 문제를 피하기 위해 시각적 레이아웃은 크로스플랫폼으로 통일하되, 운영체제 고유의 사용자 경험(UX)은 플랫폼 API로 직접 통합합니다.

- **창 크롬과 타이틀바**: macOS에서는 시스템 트래픽 라이트 버튼(닫기·최소화·전체화면)의 위치를 커스텀 타이틀바에 맞춰 정밀하게 배치할 수 있고, 투명 타이틀바나 네이티브 시스템 메뉴바와도 자연스럽게 연동됩니다.
- **플랫폼별 단축키 추상화**: 단축키 정의 시 macOS의 `Cmd`와 Windows/Linux의 `Ctrl` 차이를 다루기 위해 `secondary` 수정자 키를 지원하여, 하나의 코드베이스로 각 OS 관례에 맞는 키 바인딩을 구성할 수 있습니다.
- **하드웨어 가속 스크롤과 모멘텀**: 트랙패드 관성 스크롤, 핀치 줌, 창 리사이즈 동기화 등 사용자가 민감하게 느끼는 입력 반응성을 OS 이벤트 루프와 밀접하게 맞물려 처리합니다.

### `gpui` 본체와 `gpui-component` 생태계

초기 GPUI는 Zed 에디터 모노레포 내부에 강하게 결합된 크레이트였습니다. 하지만 Zed가 오픈소스로 공개되고 외부 개발자들의 관심이 커지면서 GPUI 역시 독립 크레이트(`gpui`)로 배포되고 공식 예제와 생태계가 빠르게 성장하고 있습니다.

한 가지 꼭 알고 넘어가야 할 현실적인 특징이 있습니다. GPUI 본체는 **저수준~중수준 UI 프레임워크**에 가깝습니다. 즉, 레이아웃·스타일링·포커스·액션·텍스트·가상화 리스트 같은 탄탄한 기반을 제공하지만, 웹 브라우저의 `<input>`, `<select>`, `<dialog>`처럼 완성된 고수준 폼 위젯을 전부 기본 내장하지는 않습니다.

이 간극을 메우는 대표적인 오픈소스 생태계가 바로 **`gpui-component`**(Longbridge 오픈소스 팀 주도)입니다. 두 계층의 역할 분담을 정리하면 다음과 같습니다.

| 계층 | 담당 라이브러리 | 제공하는 주요 기능 |
| :--- | :--- | :--- |
| **핵심 프레임워크** | `gpui` | `App`/`Entity<T>` 상태 관리, `div()` 빌더, Taffy Flexbox/Grid, 텍스트·SVG·이미지, 포커스·액션·단축키, `uniform_list`, 비동기 실행기, 커스텀 `Element`, `#[gpui::test]` |
| **고수준 UI 키트** | `gpui-component` | 버튼, 체크박스, 텍스트 입력창(Input), 드롭다운/셀렉트, 데이터 테이블, 트리 뷰, 모달/드로어, 탭·도크 패널, 다크/라이트 테마 토큰 |

이 책에서는 먼저 2~15장에 걸쳐 순수 `gpui`의 원리를 바닥부터 탄탄히 익힌 뒤, 16장에서 `gpui-component`를 활용해 실무 생산성을 극대화하는 방법까지 다룹니다.

> **주의**: GPUI는 아직 `0.x` 버전대로 활발히 발전 중인 프레임워크입니다. 특히 과거 초기 자료나 오래된 블로그 글에는 `Model<T>`, `View<T>`, `ViewContext`, `WindowContext` 같은 구버전 API 이름이 등장할 수 있습니다. 최신 GPUI(0.2+ 및 현대 Zed 통합 API)에서는 모델과 뷰가 모두 **`Entity<T>`**로 통합되었고, 컨텍스트도 **`App`**, **`Window`**, **`Context<T>`** 세 가지로 깔끔하게 정리되었습니다. 이 책의 모든 예제는 최신 통합 `Entity<T>` API를 기준으로 작성합니다.

---

## 1.5 Rust GUI 생태계에서의 위치 비교

GPUI가 모든 프로젝트의 정답은 아닙니다. Rust GUI 생태계에는 서로 다른 철학을 가진 훌륭한 선택지들이 공존하며, 프로젝트 성격에 따라 가장 적합한 도구가 달라집니다. 아래 표로 주요 프레임워크를 비교해 보겠습니다.

| 항목 | GPUI | Slint | egui | iced | Tauri |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **렌더링 방식** | GPU 하이브리드 (Metal / Vulkan / DX) | CPU 소프트웨어 또는 GPU (FemtoVG / Skia) | GPU 즉시 모드 (wgpu / OpenGL) | GPU (wgpu / tiny-skia) | OS 네이티브 웹뷰 (WebView2 / WKWebView) |
| **UI 정의 방식** | 순수 Rust Tailwind풍 빌더 API | 전용 선언적 DSL (`.slint`) + 컴파일 타임 변환 | 순수 Rust 즉시 모드 함수 호출 | 순수 Rust Elm 스타일 트리 빌더 | HTML / CSS / JS (React, Svelte 등) |
| **상태 관리** | 중앙 `App` + `Entity<T>` + `observe`/`subscribe` | `.slint` 프로퍼티 바인딩 + 콜백 | 앱 구조체 직접 참조 (매 프레임 실행) | Elm 아키텍처 (`State`, `Message`, `update`) | 프론트엔드 상태 + Rust IPC 커맨드 |
| **기본 위젯** | 최소 내장 (`gpui-component`로 보완) | 풍부한 네이티브풍 기본 위젯 제공 | 개발 도구용 위젯 다수 내장 | 주요 기본 위젯 내장 | 웹 생태계 전체 활용 가능 |
| **텍스트·성능 특성** | 매우 높음 (120 FPS, 고밀도 텍스트·대형 리스트 강점) | 임베디드·저사양 MCU까지 동작하는 경량성 | 빠른 프로토타이핑, 정교한 텍스트/IME는 제한적 | 준수한 성능, 예측 가능한 상태 흐름 | 웹뷰 메모리 오버헤드, UI는 브라우저 수준 |
| **주요 강점 분야** | 코드 에디터, IDE, 데이터베이스 툴, 고성능 데스크톱 앱 | 임베디드 HMI, 산업용 UI, 디자이너-개발자 협업 앱 | 디버그 툴, 게임 엔진 에디터, 과학 시각화 | 크로스플랫폼 유틸리티, 함수형 아키텍처 선호 앱 | 기존 웹 프론트엔드 팀의 데스크톱 패키징 |

### Slint와 GPUI의 철학 대조

이 저장소에는 별도 DSL 기반 Rust GUI 입문서인 [Slint로 배우는 Rust GUI 프로그래밍](../../Slint/SlintRust기초/00-목차.md)도 함께 수록되어 있습니다. 두 책을 비교하며 읽으면 현대 Rust GUI 설계의 두 갈래를 뚜렷하게 이해할 수 있습니다.

- **Slint**는 `.slint`라는 전용 선언적 언어로 화면 구조와 애니메이션을 분리하고, 컴파일 타임에 이를 Rust 코드로 변환합니다. UI와 비즈니스 로직의 경계가 선명하고 메모리 풋프린트가 작아 임베디드 기기부터 데스크톱까지 폭넓게 쓰입니다.
- **GPUI**는 별도 DSL이나 코드 생성 단계를 두지 않고, 100% Rust 코드 안에서 Flexbox/Grid 레이아웃, 조건문, 반복문, 제네릭 컴포넌트, 비동기 스트림, 커스텀 GPU 렌더링까지 한 번에 조합합니다. Rust 타입 시스템과 리팩터링 도구의 혜택을 UI 끝단까지 그대로 누리고 싶거나, 수십만 줄의 텍스트와 실시간 데이터 스트림을 120 FPS로 다루는 고성능 데스크톱 앱을 만들 때 특히 강력한 선택이 됩니다.

### 어떤 프로젝트에 GPUI를 선택해야 할까

실무에서 GPUI 도입을 검토할 때는 다음 네 가지 기준을 점검해 보세요.

1. **성능과 응답성이 핵심 가치인가**: 코드 에디터, 데이터베이스 클라이언트, API 테스터, 터미널 도구, 마크다운/지식 관리 앱처럼 장시간 켜 두고 빠르게 조작하는 생산성 데스크톱 도구라면 GPUI가 가장 잘 맞습니다.
2. **키보드 중심 워크플로가 중요한가**: GPUI는 Zed를 위해 탄생한 만큼 포커스 트리, 컨텍스트별 키 바인딩(`KeyBinding`), 액션 디스패치 시스템이 프레임워크 핵심에 녹아 있습니다.
3. **순수 Rust 단일 언어 스택을 원하는가**: 프론트엔드와 백엔드를 별도 언어·빌드 파이프라인으로 나누지 않고, `cargo build` 한 번으로 네이티브 단일 바이너리를 얻고 싶다면 GPUI가 큰 이점을 줍니다.
4. **배포 대상이 데스크톱인가**: GPUI는 현재 macOS, Linux, Windows 데스크톱에 집중되어 있습니다. 웹(WASM)이나 모바일(iOS/Android), 초저사양 MCU가 필수 대상이라면 Slint나 Tauri, iced 등 다른 선택지를 우선 검토하는 편이 현명합니다.

---

## 1.6 이 책의 학습 로드맵

이 책은 [Rust 기초부터 응용까지](../../Languages/Rust/Rust기초/00-목차.md) 수준의 Rust 문법(소유권, 빌림, 라이프타임, 트레이트, 클로저, `async`/`await` 기초)을 알고 있는 독자를 대상으로 하며, 총 6부에 걸쳐 GPUI의 핵심을 단계적으로 익히도록 구성했습니다.

- **1부. 시작하기 (1~2장)**: GPUI 아키텍처를 이해하고 플랫폼별 개발 환경을 구축해 첫 데스크톱 창을 띄웁니다.
- **2부. 선언적 UI와 레이아웃 (3~5장)**: `div()` 스타일링, Taffy 기반 Flexbox/Grid 레이아웃, 텍스트·이미지·SVG 에셋 로딩을 익힙니다.
- **3부. 상태 관리와 컴포넌트 (6~9장)**: `Entity<T>`와 `WeakEntity<T>` 생명주기, `Render`와 `RenderOnce` 설계, `observe`/`subscribe` 통신, `Global` 전역 상태와 테마 시스템을 정복합니다.
- **4부. 상호작용과 입력 (10~12장)**: 마우스·키보드 이벤트, 포커스 트리와 액션 단축키 시스템, 수만 개 항목도 부드럽게 넘기는 `uniform_list` 가상화 스크롤을 다룹니다.
- **5부. 심화 아키텍처와 커스텀 렌더링 (13~17장)**: `cx.spawn` 비동기·백그라운드 스레드 작업, 커스텀 `Element` 3단계 렌더링 파이프라인, 다중 창과 메뉴, `gpui-component` 활용, `#[gpui::test]` 자동화 테스트와 배포까지 다룹니다.
- **6부. 실전 프로젝트 (18장)**: 지금까지 배운 모든 개념을 통합해 검색·실시간 미리보기·다크/라이트 테마·단축키를 갖춘 **마크다운 메모 앱**을 처음부터 끝까지 완성합니다.

---

## 요약

- **GPUI**는 Zed 에디터가 120 FPS 고성능·저지연·고품질 네이티브 텍스트 렌더링을 달성하기 위해 Rust로 직접 개발한 GPU 가속 데스크톱 UI 프레임워크입니다.
- GPUI는 **보유되는 상태(`Entity<T>`)**와 **매 프레임 재생성되는 일시적 요소 트리(`Element`)**를 결합한 하이브리드 렌더링 아키텍처를 사용하며, Virtual DOM diffing 없이 Taffy 레이아웃과 GPU 배치 렌더링으로 화면을 그립니다.
- 핵심 API는 **상태(`Entity<T>` / `App`)**, **선언적 뷰(`Render` / `RenderOnce`)**, **저수준 요소(`Element` / `div()`)**라는 세 기둥으로 이루어집니다.
- macOS(Metal), Linux(Vulkan/Blade), Windows(DirectX)의 네이티브 GPU·텍스트 백엔드를 직접 사용하며, 완성된 고수준 위젯이 필요한 경우 `gpui-component` 같은 커뮤니티 생태계로 확장할 수 있습니다.
- 별도 DSL을 쓰는 Slint, 즉시 모드의 egui, Elm 아키텍처의 iced, 웹뷰 기반 Tauri와 비교했을 때, GPUI는 순수 Rust 코드로 고성능 데스크톱 애플리케이션을 구축하는 영역에서 독보적인 강점을 발휘합니다.

---

## 연습문제

1. Zed 개발팀이 Electron이나 전통적 C++ 네이티브 툴킷 대신 자체 GPU 가속 프레임워크 GPUI를 개발하기로 결정한 핵심 이유 세 가지를 120 FPS 프레임 예산과 텍스트 렌더링 관점에서 설명해 보세요.
2. GPUI가 Virtual DOM을 사용하지 않고 매 프레임 `Element` 트리를 새로 만들어 버리는 방식을 택하고도 높은 성능을 유지할 수 있는 이유를 Rust의 메모리 모델 및 `cx.notify()` 동작과 연결해 서술해 보세요.
3. GPUI의 세 가지 핵심 기둥 중 `Render`와 `RenderOnce`의 차이는 무엇이며, 실제 앱을 설계할 때 어떤 종류의 UI를 각각 `Render`와 `RenderOnce`로 나누는 것이 바람직한지 예시를 들어 설명해 보세요.
4. Rust GUI 프로젝트의 요구사항이 다음과 같을 때, 표에 나온 프레임워크(GPUI, Slint, egui, iced, Tauri) 중 어떤 도구가 가장 적합할지 근거와 함께 골라 보세요.
   - (a) 메모리 64MB 이하의 임베디드 터치스크린 장비 제어 패널
   - (b) 대용량 로그 파일 수백만 줄을 실시간 검색·필터링하며 단축키 중심으로 조작하는 데스크톱 분석 도구
   - (c) 게임 엔진 내부의 프레임 시간·물리 디버그 파라미터를 빠르게 띄우는 오버레이
5. GPUI에서 모든 상태의 소유권을 `App` 저장소에 집중시키고 사용자 코드에는 `Entity<T>` 핸들만 제공하는 설계가, 일반 Rust 코드에서 `Rc<RefCell<T>>`를 직접 사용하는 것과 비교해 어떤 장점을 주는지 생각해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 창 ▶](ch02-개발환경설정과첫창.md)
