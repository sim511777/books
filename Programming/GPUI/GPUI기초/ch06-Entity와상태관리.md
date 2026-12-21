# 6장. Entity와 상태 관리

📖 [◀ 이전: 5장. 텍스트, 이미지와 SVG 에셋](ch05-텍스트이미지와SVG에셋.md) | [목차](00-목차.md) | [다음: 7장. Render와 RenderOnce 컴포넌트 설계 ▶](ch07-Render와RenderOnce컴포넌트설계.md)

---

지금까지 1부~2부에서는 창을 열고, `div()`와 Flexbox/Grid로 화면을 배치하며, 텍스트·이미지·SVG 에셋을 그리는 방법을 살펴보았습니다. 하지만 지금까지 만든 화면은 정적인 데이터만 표시하거나, 단일 구조체 내부의 단순한 필드만 다루었습니다. 실제 데스크톱 애플리케이션에서는 사이드바, 에디터, 상태 표시줄, 설정 패널 등 수많은 UI 영역이 **같은 데이터를 동시에 참조하고 수정**해야 합니다.

이 장에서는 Rust에서 GUI 상태를 공유하기가 왜 까다로운지 짚어 보고, GPUI가 이 문제를 어떻게 우아하게 해결하는지 살펴봅니다. 핵심 주인공인 **`Entity<T>`**, **`WeakEntity<T>`**, 그리고 **`App`과 `Context<T>`의 관계**를 이해하고 나면, 이후 장에서 다룰 컴포넌트 설계와 이벤트 통신, 비동기 처리가 한눈에 들어오게 됩니다.

---

## 6.1 왜 Rust GUI에서 상태 공유가 어려운가?

Rust의 소유권(Ownership)과 빌림(Borrowing) 규칙은 데이터 경합과 메모리 오류를 컴파일 타임에 차단하는 강력한 무기입니다. 하지만 GUI 프로그래밍은 본질적으로 **그래프 형태의 상호 참조**가 빈번하게 발생하는 영역입니다. 예를 들어 다음과 같은 상황을 떠올려 보십시오.

- 상단 툴바와 하단 상태 표시줄이 모두 현재 열린 문서의 단어 수를 표시해야 합니다.
- 문서 편집 영역에서 글자를 입력하면 두 곳 모두 최신 상태로 갱신되어야 합니다.
- 비동기 네트워크 요청이 완료된 뒤에도 해당 화면이 여전히 살아 있다면 상태를 갱신해야 합니다.

전통적인 Rust 코드에서 여러 소유자가 하나의 가변 상태를 공유하려면 보통 `Rc<RefCell<T>>`를 떠올립니다. 하지만 GUI 앱 규모가 조금만 커져도 `Rc<RefCell<T>>`는 두 가지 심각한 한계에 부딪힙니다.

1. **런타임 빌림 패닉(`BorrowMutError`)**: 뷰 A가 상태를 `borrow_mut()`로 빌린 상태에서 콜백을 호출했는데, 그 콜백이 뷰 B를 거쳐 다시 같은 상태를 `borrow()`하면 즉시 패닉이 발생합니다. 콜백 체인이 깊어질수록 컴파일러가 이를 잡아 주지 못합니다.
2. **순환 참조로 인한 메모리 누수**: 부모 뷰가 자식을 `Rc`로 들고, 자식 뷰가 부모를 `Rc`로 참조하면 참조 카운트가 영원히 0이 되지 않아 창을 닫아도 메모리가 해제되지 않습니다.

### GPUI의 해법: 중앙 집중식 `App` 소유 저장소

GPUI는 개별 뷰가 데이터를 직접 `Rc<RefCell<T>>`로 소유하는 대신, **애플리케이션 최상위의 `App` 컨텍스트가 모든 상태 객체(엔티티)를 중앙의 슬롯 맵(Slot Map)에 일괄 소유**하는 구조를 택합니다.

각 뷰나 모델이 보관하는 **`Entity<T>`**는 실제 `T` 데이터를 담고 있는 스마트 포인터가 아닙니다. `App` 내부 저장소의 특정 슬롯을 가리키는 **가벼운 강한 참조 핸들(ID + 참조 카운트)**일 뿐입니다.

- `Entity<T>` 자체는 `Clone` 비용이 매우 낮고, 여러 뷰에 자유롭게 복사해 전달할 수 있습니다.
- 실제 데이터 `&T`나 `&mut T`에 접근하려면 반드시 `App` 컨텍스트(또는 이를 감싼 `Context<Self>`)를 거쳐야 합니다.
- 즉, 모든 상태 접근의 단일 관문(Single Gatekeeper)이 `&App` 또는 `&mut App`이므로, Rust의 표준 빌림 검사기가 대부분의 접근 규칙을 자연스럽게 조율합니다.

> **참고**: GPUI 초기 버전(0.1 시절)에서는 데이터 모델용 `Model<T>`와 UI 뷰용 `View<T>`, 그리고 `ViewContext`·`WindowContext`가 분리되어 있었습니다. 현대 GPUI(0.2+)에서는 이 개념이 **단일 `Entity<T>`**와 **`Context<T>` + `Window`**로 완전히 통합되었습니다. 이 책은 통합된 최신 API만 사용합니다.

---

## 6.2 `Entity<T>`의 생성, 읽기, 갱신과 `cx.notify()`

`App`이 중앙 저장소 역할을 하고 `Entity<T>`가 핸들 역할을 하는 전체 구조와 상태 갱신 흐름은 다음 다이어그램과 같습니다.

![Entity 소유권과 상태 갱신 생명주기](images/ch06-entity-lifecycle.svg)

다이어그램의 상단을 보면 `App (Central Entity Store)` 안에 `Slot #1: CounterState { count: 42 }`와 `Slot #2: MainView { counter: Entity }`가 저장되어 있습니다. 왼쪽의 `Entity<T>`는 강한 참조 카운트(`Strong RefCount`)를 증가시키는 핸들이며, `WeakEntity<T>`는 수명에 영향을 주지 않는 약한 핸들입니다. 오른쪽의 `.read(cx)`와 `.update(cx, ...)`가 실제 데이터에 접근하는 통로입니다.

이제 네 가지 핵심 연산을 코드로 하나씩 살펴보겠습니다.

### 1. 엔티티 생성: `cx.new(|cx| ...)`

어떤 Rust 구조체든 `'static` 수명을 만족하면 엔티티로 등록할 수 있습니다. 별도의 트레이트를 구현하지 않아도 됩니다.

```rust
use gpui::{App, AppContext, Context, Entity};

struct CounterState {
    count: i32,
    step: i32,
}

fn create_counter(cx: &mut App) -> Entity<CounterState> {
    cx.new(|_cx: &mut Context<CounterState>| CounterState {
        count: 0,
        step: 1,
    })
}
```

`cx.new`에 넘기는 클로저는 새로 만들어질 엔티티 전용의 `Context<CounterState>`를 받습니다. 이 컨텍스트를 이용하면 생성 시점에 자기 자신의 핸들(`cx.entity()`)이나 약한 핸들(`cx.weak_entity()`)을 얻거나, 다른 엔티티에 대한 관찰(8장)을 즉시 등록할 수 있습니다. 반환값은 슬롯을 가리키는 강한 핸들 `Entity<CounterState>`입니다.

### 2. 상태 읽기: `entity.read(cx)`

읽기 전용 접근은 `entity.read(cx)`를 사용합니다. `&App` 참조만 있으면 되며, `Context<Self>`는 `App`으로 자동 역참조(`Deref`)되므로 뷰의 `render` 메서드 안에서도 그대로 호출할 수 있습니다.

```rust
fn current_value(counter: &Entity<CounterState>, cx: &App) -> i32 {
    let state: &CounterState = counter.read(cx);
    state.count
}
```

`read(cx)`는 불변 참조 `&T`를 반환합니다. 여러 엔티티를 동시에 읽는 것도 문제없이 허용됩니다. 단, `read(cx)`가 반환한 `&T` 참조를 들고 있는 동안에는 같은 `cx`를 가변 빌림(`&mut`)으로 사용할 수 없으므로, 필요한 값(숫자, `SharedString`, `Clone`한 데이터 등)만 뽑아낸 뒤 참조 수명을 짧게 끝내는 것이 좋습니다.

### 3. 상태 갱신: `entity.update(cx, |this, cx| ...)`

엔티티 내부 필드를 수정하려면 `entity.update`를 호출합니다.

```rust
fn increment_counter(counter: &Entity<CounterState>, cx: &mut App) -> i32 {
    counter.update(cx, |this: &mut CounterState, cx: &mut Context<CounterState>| {
        this.count += this.step;
        cx.notify(); // 상태가 바뀌었음을 GPUI에 알림
        this.count   // 클로저 반환값이 update()의 반환값이 됨
    })
}
```

`update`는 내부적으로 다음과 같은 단계를 거칩니다.

1. `App` 저장소에서 해당 슬롯의 `CounterState`를 **임시로 임대(Lease)**해 클로저에 `&mut CounterState`로 넘겨줍니다.
2. 클로저에 해당 엔티티 전용의 `&mut Context<CounterState>`도 함께 전달합니다.
3. 클로저가 끝나면 수정된 데이터를 다시 슬롯에 안전하게 반납합니다.
4. 클로저의 반환값을 호출자에게 그대로 돌려줍니다.

### 4. 재렌더링 알림: `cx.notify()`

다이어그램 하단의 **State Mutation -> Re-render Cycle**을 주목해 보십시오.

1. **Mutate State**: `entity.update(cx, ...)`로 내부 필드를 변경합니다.
2. **`cx.notify()`**: 엔티티의 상태가 바뀌었다고 GPUI에 알립니다.
3. **Mark Dirty**: 이 엔티티가 뷰(`Render`)이거나, 이 엔티티를 관찰 중인 뷰가 있다면 해당 창을 "다시 그려야 할 대상(Dirty)"으로 표시하고 다음 프레임을 예약합니다.
4. **`render()`**: 다음 프레임 시점에 GPUI가 필요한 뷰의 `render()`를 호출해 새 UI를 그립니다.

> **주의**: 상태를 바꾸고 **`cx.notify()`를 호출하지 않으면 화면은 절대 갱신되지 않습니다.** GPUI는 Virtual DOM처럼 매 프레임 전체 상태를 비교(diffing)하지 않고, 명시적으로 `cx.notify()`가 호출된 엔티티와 그 관찰자만 다시 그리기 때문입니다. 같은 프레임 안에서 `cx.notify()`를 여러 번 호출하더라도 GPUI가 하나의 프레임 갱신으로 병합(coalesce)하므로 성능 걱정은 하지 않아도 됩니다.

---

## 6.3 리엔트런시(Re-entrancy) 규칙과 회피 패턴

`Entity<T>`의 임대(Lease) 메커니즘 덕분에 **서로 다른 두 엔티티 A와 B**를 번갈아 가며 갱신하는 작업은 완전히 안전합니다. 예를 들어 `entity_a.update(cx, ...)` 클로저 안에서 `entity_b.update(cx, ...)`를 호출하는 것은 아무런 문제가 없습니다.

하지만 **이미 `update`로 임대 중인 바로 그 엔티티 A를 클로저 내부에서 다시 `read`하거나 `update`하려고 하면 런타임 패닉이 발생**합니다. 이것이 GPUI의 **리엔트런시(Re-entrancy) 금지 규칙**입니다.

```rust
// 잘못된 코드: 같은 엔티티를 중첩해서 update하면 패닉 발생!
let handle = counter.clone();
counter.update(cx, |this, cx| {
    this.count += 1;
    // 패닉! Slot #1은 현재 바깥쪽 update가 임대 중입니다.
    // Cannot read/update CounterState while it is already being updated
    handle.update(cx, |inner, _| {
        inner.step = 2;
    });
});
```

왜 이런 패닉이 생길까요? Rust에서 동일한 데이터에 대해 두 개의 `&mut CounterState`가 동시에 존재하는 것은 미정의 동작(UB)이기 때문입니다. `App`이 슬롯에서 값을 임시로 꺼내 바깥 클로저에 `&mut`로 빌려준 상태이므로, 슬롯이 비어 있는 동안 다시 그 슬롯을 열려고 하면 GPUI가 즉시 패닉을 일으켜 메모리 안전성을 지킵니다.

실무에서 리엔트런시 패닉은 주로 **간접 호출(엔티티 A → 엔티티 B → 다시 엔티티 A)** 경로에서 나타납니다.

```text
A.update() 실행 중 (A 슬롯 임대 중)
  └─> B.update() 호출
        └─> B가 내부에서 A.read(cx) 또는 A.update(cx) 호출 -> 패닉!
```

### 리엔트런시를 피하는 3가지 설계 패턴

1. **필요한 값을 먼저 추출하고 인자로 넘기기**: `A.update` 안에서 `B`를 호출할 때, `B`가 다시 `A.read(cx)`를 하지 않도록 필요한 값(`count`, `title` 등)을 복사하거나 참조가 아닌 값으로 `B`의 메서드 인자로 직접 전달합니다.
2. **단방향 데이터 흐름 유지하기**: "모델(데이터) → 뷰(UI)" 또는 "부모 → 자식"의 계층을 지키고, 자식이 부모를 동기적으로 다시 `update`하지 않도록 합니다. 자식이 부모에게 변화를 알려야 할 때는 8장에서 배울 `cx.emit(...)` 이벤트를 사용합니다. (`cx.emit`과 `cx.notify`는 현재 `update`가 끝나고 슬롯이 반납된 뒤, 지연(deferred) 실행되므로 리엔트런시 패닉이 일어나지 않습니다!)
3. **업데이트 블록을 작게 쪼개기**: 하나의 거대한 `update` 클로저 안에서 다른 엔티티들을 연쇄적으로 조작하지 말고, 상태 계산 후 `update`를 닫고 다음 엔티티를 갱신합니다.

```rust
// 안전한 패턴: update를 분리해 슬롯 반납 후 다음 엔티티 갱신
let next_value = counter.update(cx, |this, cx| {
    this.count += this.step;
    cx.notify();
    this.count
});

// 이 시점에 counter 슬롯은 이미 반납된 상태
logger.update(cx, |log, cx| {
    log.entries.push(format!("카운트 변경: {next_value}"));
    cx.notify();
});
```

---

## 6.4 `WeakEntity<T>`와 순환 참조 방지

`Entity<T>`는 강한 참조(Strong Reference)입니다. 특정 슬롯을 가리키는 `Entity<T>`가 단 하나라도 살아 있으면 `App`은 그 슬롯의 데이터를 메모리에서 해제하지 않습니다. 모든 `Entity<T>`가 드롭되어 강한 참조 카운트가 0이 되는 순간, 비로소 슬롯의 `T`가 `Drop`됩니다.

따라서 다음과 같은 경우에는 반드시 **`WeakEntity<T>`**를 사용해야 합니다.

1. **부모-자식 간 양방향 참조**: 부모 뷰가 자식 `Entity<Child>`를 소유하고 있는데, 자식도 부모의 상태를 가끔 참조해야 한다면 자식은 반드시 `WeakEntity<Parent>`를 보관해야 합니다. 둘 다 `Entity`를 들고 있으면 창을 닫아도 메모리가 영원히 해제되지 않는 **순환 참조 누수**가 발생합니다.
2. **비동기 작업(`cx.spawn`)과 타이머 콜백**: 네트워크 요청이나 3초 뒤 실행되는 타이머가 끝났을 때, 사용자가 이미 그 패널이나 창을 닫았을 수 있습니다. 비동기 태스크가 강한 `Entity<T>`를 붙잡고 있으면 닫힌 화면의 메모리가 요청이 끝날 때까지 살아 있게 됩니다. `WeakEntity<T>`를 캡처해 두면 화면이 닫혔을 때 자연스럽게 해제되고, 나중에 `upgrade()`나 `update()`가 실패(`None`/`Err`)하면서 작업을 깔끔하게 종료할 수 있습니다.

### `WeakEntity<T>` 주요 메서드

| 메서드 | 반환 타입 | 동작 설명 |
| --- | --- | --- |
| `entity.downgrade()` | `WeakEntity<T>` | 강한 핸들에서 약한 핸들 생성 |
| `cx.weak_entity()` | `WeakEntity<Self>` | `Context<Self>` 안에서 자기 자신의 약한 핸들 획득 |
| `weak.upgrade()` | `Option<Entity<T>>` | 엔티티가 살아 있으면 `Some(Entity<T>)`, 해제됐으면 `None` |
| `weak.update(cx, \|this, cx\| ...)` | `anyhow::Result<R>` | 살아 있을 때만 갱신 수행, 이미 해제됐다면 `Err` 반환 |
| `weak.read_with(cx, \|this, cx\| ...)` | `anyhow::Result<R>` | 살아 있을 때만 읽기 수행, 이미 해제됐다면 `Err` 반환 |

실제 코드에서 `WeakEntity<T>`를 활용하는 모습을 보겠습니다.

```rust
use gpui::{App, Context, Entity, WeakEntity};

struct Workspace {
    title: String,
    active_panel: Option<Entity<DetailPanel>>,
}

struct DetailPanel {
    // 부모를 강한 참조(Entity)로 들고 있으면 순환 참조 발생!
    // 반드시 WeakEntity로 보관합니다.
    workspace: WeakEntity<Workspace>,
}

impl DetailPanel {
    fn rename_workspace(&self, new_title: String, cx: &mut Context<Self>) {
        // weak.update()는 부모가 이미 해제되었으면 Err를 반환하고 안전하게 무시합니다.
        let _ = self.workspace.update(cx, |workspace, cx| {
            workspace.title = new_title;
            cx.notify();
        });
    }

    fn workspace_title(&self, cx: &App) -> String {
        self.workspace
            .upgrade()
            .map(|ws| ws.read(cx).title.clone())
            .unwrap_or_else(|| "(닫힌 워크스페이스)".to_string())
    }
}
```

이처럼 `weak.update(cx, ...)`를 사용하면 `if let Some(entity) = weak.upgrade()`를 매번 풀어서 쓰지 않아도 간결하게 안전 갱신을 처리할 수 있습니다.

---

## 6.5 `Context<T>`와 `App` 컨텍스트의 관계

GPUI 코드를 읽다 보면 함수 인자로 어떤 곳은 `cx: &mut App`, 어떤 곳은 `cx: &mut Context<Self>`가 들어와 처음에는 헷갈리기 쉽습니다. 두 타입의 관계를 한 문장으로 정리하면 다음과 같습니다.

> **`Context<T>`는 "현재 `Entity<T>`의 관점에서 바라본 `App`"입니다.**

기술적으로 `Context<T>`는 `Deref<Target = App>`와 `DerefMut`를 구현합니다. 따라서 **`App`에서 호출할 수 있는 거의 모든 메서드(`cx.new`, `cx.global`, `cx.open_window` 등)를 `Context<T>`에서도 그대로 호출**할 수 있습니다. 여기에 더해 `Context<T>`는 "지금 작업 중인 주체가 `T`"라는 정보를 알고 있기 때문에 다음과 같은 엔티티 전용 메서드를 추가로 제공합니다.

| 기능 | `App`에서 가능? | `Context<T>`에서 가능? | 설명 |
| --- | :---: | :---: | --- |
| `cx.new(\|cx\| ...)` | O | O | 새 엔티티 생성 |
| `entity.read(cx)` / `entity.update(cx, ...)` | O | O | 다른 엔티티 읽기/갱신 |
| `cx.notify()` | X | O | **현재 `T`**의 변경 알림 |
| `cx.entity()` / `cx.weak_entity()` | X | O | **현재 `T`**의 핸들 획득 |
| `cx.listener(\|this, event, window, cx\| ...)` | X | O | **현재 `T`**에 바인딩된 이벤트 리스너 생성 |
| `cx.observe(&other, \|this, other, cx\| ...)` | X (별도 시그니처) | O | **현재 `T`**가 다른 엔티티를 관찰 |
| `cx.emit(event)` | X | O | **현재 `T`**가 이벤트 발행 |

### `cx.listener(...)`가 내부적으로 하는 일

2~3장에서 버튼 클릭 시 자주 사용했던 `cx.listener(...)`의 정체도 이제 명확히 이해할 수 있습니다.

```rust
div()
    .id("inc-btn")
    .on_click(cx.listener(|this: &mut Self, _event, _window, cx| {
        this.increment(cx);
    }))
```

`on_click` 핸들러는 원래 `Fn(&ClickEvent, &mut Window, &mut App)` 타입의 클로저를 요구합니다. `cx.listener`는 현재 뷰의 **`WeakEntity<Self>`를 자동으로 캡처**한 뒤, 클릭이 발생하면 내부에서 `weak.update(cx, |this, cx| ...)`를 호출해 주는 편리한 헬퍼입니다. 덕분에 개발자가 매번 `downgrade()`와 `update()`를 손수 작성할 필요가 없습니다.

---

## 6.6 실전 예제: 카운터와 히스토리 상태 분리하기

이제 배운 개념을 모두 결합해 실전 예제를 작성해 보겠습니다. 여기서는 **데이터 모델 엔티티(`CounterStore`)**와 **화면 렌더링 뷰 엔티티(`CounterAppView`)**를 명확히 분리합니다.

- `CounterStore`: 현재 값(`count`)과 변경 이력(`history: Vec<String>`)을 보관하는 순수 데이터 엔티티입니다. UI에 대해 전혀 알지 못합니다.
- `CounterAppView`: `Entity<CounterStore>`를 필드로 보유하고 화면을 그립니다. 버튼을 누르면 `self.store.update(cx, ...)`로 데이터를 변경한 뒤, 자기 자신도 갱신되도록 `cx.notify()`를 호출합니다. (8장에서 `cx.observe`를 배우면 뷰가 직접 `cx.notify()`를 부르지 않고도 모델 변화에 자동 반응하도록 더욱 깔끔하게 발전시킬 수 있습니다.)

```rust
use gpui::{
    div, prelude::*, px, rgb, size, App, Application, Bounds, Context, Entity,
    SharedString, Window, WindowBounds, WindowOptions,
};

/// 1. 순수 데이터 모델 엔티티 (Render를 구현하지 않음)
struct CounterStore {
    count: i32,
    history: Vec<SharedString>,
}

impl CounterStore {
    fn new() -> Self {
        Self {
            count: 0,
            history: vec!["초기값: 0".into()],
        }
    }

    fn apply_delta(&mut self, delta: i32, cx: &mut Context<Self>) {
        self.count += delta;
        let sign = if delta >= 0 { "+" } else { "" };
        self.history
            .push(format!("{sign}{delta} 적용 -> 현재 값: {}", self.count).into());
        // 최근 6개 기록만 유지
        if self.history.len() > 6 {
            self.history.remove(0);
        }
        cx.notify();
    }

    fn reset(&mut self, cx: &mut Context<Self>) {
        self.count = 0;
        self.history.push("0으로 초기화".into());
        if self.history.len() > 6 {
            self.history.remove(0);
        }
        cx.notify();
    }
}

/// 2. UI를 담당하는 뷰 엔티티
struct CounterAppView {
    store: Entity<CounterStore>,
}

impl CounterAppView {
    fn new(store: Entity<CounterStore>) -> Self {
        Self { store }
    }

    fn on_delta(&mut self, delta: i32, cx: &mut Context<Self>) {
        self.store.update(cx, |store, cx| {
            store.apply_delta(delta, cx);
        });
        // 아직 8장의 cx.observe를 연결하지 않았으므로 뷰 재렌더링을 직접 알림
        cx.notify();
    }

    fn on_reset(&mut self, cx: &mut Context<Self>) {
        self.store.update(cx, |store, cx| {
            store.reset(cx);
        });
        cx.notify();
    }
}

impl Render for CounterAppView {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        // store.read(cx)로 불변 참조를 얻어 필요한 값을 읽기
        let (count, history) = {
            let store = self.store.read(cx);
            (store.count, store.history.clone())
        };

        div()
            .flex().flex_col().size_full().p_6().gap_4()
            .bg(rgb(0x0f172a)).text_color(rgb(0xf8fafc))
            .child(
                div()
                    .text_xl().font_weight(gpui::FontWeight::BOLD)
                    .child("Entity 상태 분리 카운터"),
            )
            // 현재 카운트 표시 카드
            .child(
                div()
                    .flex().items_center().justify_between().p_4()
                    .rounded_lg().bg(rgb(0x1e293b))
                    .child(div().text_sm().text_color(rgb(0x94a3b8)).child("현재 값"))
                    .child(
                        div()
                            .text_2xl().font_weight(gpui::FontWeight::BOLD)
                            .text_color(rgb(0x38bdf8))
                            .child(count.to_string()),
                    ),
            )
            // 제어 버튼 영역
            .child(
                div()
                    .flex().gap_2()
                    .child(
                        div()
                            .id("btn-dec").px_4().py_2().rounded_md().cursor_pointer()
                            .bg(rgb(0x334155)).hover(|s| s.bg(rgb(0x475569)))
                            .on_click(cx.listener(|this, _, _, cx| this.on_delta(-1, cx)))
                            .child("-1"),
                    )
                    .child(
                        div()
                            .id("btn-inc").px_4().py_2().rounded_md().cursor_pointer()
                            .bg(rgb(0x2563eb)).hover(|s| s.bg(rgb(0x3b82f6)))
                            .on_click(cx.listener(|this, _, _, cx| this.on_delta(1, cx)))
                            .child("+1"),
                    )
                    .child(
                        div()
                            .id("btn-inc5").px_4().py_2().rounded_md().cursor_pointer()
                            .bg(rgb(0x0284c7)).hover(|s| s.bg(rgb(0x0ea5e9)))
                            .on_click(cx.listener(|this, _, _, cx| this.on_delta(5, cx)))
                            .child("+5"),
                    )
                    .child(
                        div()
                            .id("btn-reset").ml_auto().px_4().py_2().rounded_md().cursor_pointer()
                            .bg(rgb(0x7f1d1d)).hover(|s| s.bg(rgb(0x991b1b)))
                            .on_click(cx.listener(|this, _, _, cx| this.on_reset(cx)))
                            .child("초기화"),
                    ),
            )
            // 변경 이력 영역
            .child(
                div()
                    .flex().flex_col().gap_1().p_4().rounded_lg().bg(rgb(0x1e293b))
                    .child(
                        div()
                            .text_sm().font_weight(gpui::FontWeight::SEMIBOLD)
                            .text_color(rgb(0x94a3b8))
                            .child("변경 이력 (최근 6건)"),
                    )
                    .children(history.into_iter().map(|entry| {
                        div().text_sm().text_color(rgb(0xe2e8f0)).child(format!("• {entry}"))
                    })),
            )
    }
}

fn main() {
    Application::new().run(|cx: &mut App| {
        let bounds = Bounds::centered(None, size(px(460.0), px(380.0)), cx);
        cx.open_window(
            WindowOptions {
                window_bounds: Some(WindowBounds::Windowed(bounds)),
                ..Default::default()
            },
            |_window, cx| {
                // 먼저 데이터 엔티티를 만들고, 그 핸들을 뷰에 주입합니다.
                let store = cx.new(|_| CounterStore::new());
                cx.new(|_| CounterAppView::new(store))
            },
        )
        .unwrap();
    });
}
```

이 코드에서 눈여겨볼 부분이 있습니다. `render()` 메서드 첫머리에서 블록 `{ let store = self.store.read(cx); ... }`을 열어 `count`와 `history`를 꺼낸 뒤 곧바로 `store` 참조를 끝냈습니다. 왜 그렇게 했을까요? 만약 `let store = self.store.read(cx);`를 `render()` 끝까지 들고 있으면, 아래쪽 버튼의 `cx.listener(...)`를 호출할 때 `cx`를 가변 빌림(`&mut Context<Self>`)해야 하는데, `store`가 이미 `cx`를 불변 빌림(`&Context<Self>`)하고 있어 **컴파일 에러(E0502)**가 발생하기 때문입니다.

> **팁**: `render()` 시작 부분에서 `entity.read(cx)`로 필요한 값만 먼저 복사하거나 `SharedString`처럼 `Clone` 비용이 저렴한 타입으로 꺼내 두면, 나머지 요소 빌더 체인에서 `cx.listener(...)` 등을 자유롭게 사용할 수 있어 빌림 충돌을 깔끔하게 피할 수 있습니다.

---

## 요약

- GPUI는 `Rc<RefCell<T>>` 대신 **`App`이 모든 상태를 중앙 저장소에 소유**하고, 뷰와 모델은 가벼운 핸들인 **`Entity<T>`**만 주고받는 아키텍처를 사용합니다.
- 엔티티는 `cx.new(|cx| ...)`로 생성하고, `entity.read(cx)`로 읽으며, `entity.update(cx, |this, cx| ...)`로 수정합니다. 상태가 변한 뒤에는 반드시 **`cx.notify()`**를 호출해야 재렌더링이 예약됩니다.
- 이미 `update`로 임대 중인 동일한 엔티티를 내부에서 다시 `read`/`update`하면 **리엔트런시 패닉**이 발생합니다. 필요한 값을 인자로 넘기거나 업데이트 블록을 분리해 이를 방지합니다.
- 부모-자식 역참조나 비동기 콜백에서는 순환 참조와 메모리 누수를 막기 위해 **`WeakEntity<T>`**(`downgrade()`, `upgrade()`, `weak.update()`)를 사용합니다.
- `Context<T>`는 `App`으로 역참조(`Deref`)되면서도 현재 엔티티 `T`에 대한 `cx.notify()`, `cx.entity()`, `cx.listener()` 같은 전용 기능을 제공합니다.

---

## 연습문제

1. `Entity<T>`가 `Rc<RefCell<T>>`와 구조적으로 어떻게 다르며, 왜 여러 뷰에 핸들을 `.clone()`해서 넘겨도 런타임 빌림 충돌이 크게 줄어드는지 자신의 말로 설명해 보세요.
2. 아래 코드가 실행 시 패닉을 일으키는 이유를 찾고, 리엔트런시 규칙을 위반하지 않도록 수정해 보세요.
   ```rust
   let cloned = model.clone();
   model.update(cx, |this, cx| {
       this.value += 1;
       let doubled = cloned.read(cx).value * 2;
       this.doubled = doubled;
       cx.notify();
   });
   ```
3. 6.6절의 `CounterAppView` 예제에 **"실행 취소(Undo)"** 버튼을 추가해 보세요. `CounterStore`에 이전 값 스택(`undo_stack: Vec<i32>`)을 두고, 버튼을 누르면 직전 값으로 되돌아가도록 구현합니다.
4. `CounterAppView`의 `render()` 메서드에서 `let store = self.store.read(cx);`를 블록으로 감싸지 않고 메서드 끝까지 유지했을 때 어떤 Rust 컴파일 에러가 발생하는지 직접 실험해 보고, 왜 그런 에러가 나는지 `Context<Self>`의 빌림 관점에서 설명해 보세요.
5. 부모 뷰 `EditorWindow`가 자식 `TabBar`의 `Entity<TabBar>`를 들고 있고, `TabBar`도 닫기 버튼을 눌렀을 때 `EditorWindow`에 알림을 보내야 하는 상황을 가정해 봅시다. `TabBar`가 `Entity<EditorWindow>` 대신 `WeakEntity<EditorWindow>`를 가져야 하는 이유와, `weak.update(...)`가 `Err`를 반환할 수 있는 실제 시나리오를 서술해 보세요.

---

📖 [◀ 이전: 5장. 텍스트, 이미지와 SVG 에셋](ch05-텍스트이미지와SVG에셋.md) | [목차](00-목차.md) | [다음: 7장. Render와 RenderOnce 컴포넌트 설계 ▶](ch07-Render와RenderOnce컴포넌트설계.md)
