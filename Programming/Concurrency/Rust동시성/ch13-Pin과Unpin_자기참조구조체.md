# 13장. Pin과 Unpin: 자기 참조 구조체

[◀ 이전: 12장. Tokio 채널과 select!, 타이머](ch12-Tokio채널과select_타이머.md) | [📖 목차](00-목차.md) | [다음: 14장. Stream과 비동기 이터레이터 ▶](ch14-Stream과비동기이터레이터.md)

비동기 Rust를 처음 공부하다가 `Future::poll`의 시그니처인 `fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>`을 마주치면 누구나 잠시 멈칫하게 됩니다. 왜 단순한 `&mut self`가 아니라 `Pin<&mut Self>`를 요구할까요?

결론부터 말하면, **`async fn`이 컴파일되면서 만들어내는 상태 머신이 자기 참조 구조체(self-referential struct)가 될 수 있기 때문**입니다. 이 장에서는 왜 메모리 이동(move)이 자기 참조 포인터를 망가뜨리는지, `Pin<P>`가 타입 시스템 수준에서 이동을 어떻게 막는지, `Unpin` 마커 트레이트의 의미와 `std::pin::pin!` / `pin-project-lite`를 이용한 실전 패턴까지 명확하게 정리합니다.

---

## 13.1 왜 Rust에서 이동(Move)이 문제가 되는가

Rust에서 값은 기본적으로 언제든지 이동(`memcpy` 후 원본 무효화)될 수 있습니다. `std::mem::swap`, `Box::new`, 함수 반환, `Vec` 재할당 모두 값을 다른 메모리 주소로 이동시킵니다.

일반적인 구조체에서는 필드들이 힙이나 외부 데이터를 가리키기 때문에 구조체 자체가 스택의 다른 주소로 옮겨가도 문제가 없습니다. 하지만 **구조체 내부의 한 필드가 같은 구조체의 다른 필드 주소를 포인터로 들고 있는 경우**는 완전히 다릅니다.

```rust
// 개념 설명용 async 함수
async fn compute() {
    let buf = [1u8, 2, 3, 4]; // 상태 머신 내부 필드가 됨
    let ref_to_buf = &buf[..]; // 같은 상태 머신 내부의 buf 주소를 가리킴!
    tokio::task::yield_now().await; // suspend 지점: buf와 ref_to_buf가 모두 보존돼야 함
    println!("{:?}", ref_to_buf);
}
```

컴파일러는 위 `async fn`을 다음과 유사한 상태 머신 `enum`으로 변환합니다.

```mermaid
flowchart LR
    subgraph Before["이동 전 (주소 0x1000)"]
        B1["buf: [1, 2, 3, 4] (0x1000)"]
        R1["ref_to_buf: 0x1000"]
        R1 -.->|"유효한 참조"| B1
    end
    subgraph After["이동 후 (주소 0x2000)"]
        B2["buf: [1, 2, 3, 4] (0x2000)"]
        R2["ref_to_buf: 0x1000 (댕글링!)"]
        R2 -.->|"잘못된 주소 참조 (UB)"| Old["해제/재사용된 0x1000"]
    end
    Before -->|"mem::swap / move"| After
```

`Future`가 한 번이라도 `poll`되어 `yield_now().await` 지점까지 실행되고 나면, 상태 머신 내부에 `buf`의 주소를 담은 `ref_to_buf`가 생깁니다. 그 뒤 이 `Future`를 다른 메모리 주소로 이동시키면 `ref_to_buf`는 옛날 주소를 가리키는 **댕글링 포인터(dangling pointer)**가 되어 정의되지 않은 동작(UB)을 일으킵니다.

---

## 13.2 `Pin<P>`의 정확한 의미

`std::pin::Pin<P>`는 그 자체로 값을 고정하는 마법의 메모리가 아니라, **포인터 타입 `P`(`&mut T`, `Box<T>` 등)를 감싸는 래퍼(wrapper)**입니다.

`Pin<P>`가 보장하는 핵심 불변식(pinning invariant)은 다음과 같습니다.

> `T: !Unpin`인 타입에 대해 `Pin<P>`로 한 번 감싸진 값 `T`는, **메모리가 해제(`Drop`)되기 전까지 절대 다른 주소로 이동되거나 덮어씌워지지 않는다.**

따라서 `Pin<&mut T>`는 다음을 강제합니다.

- `T`가 `!Unpin`이라면, 안전한 코드에서는 절대 `&mut T`를 꺼낼 수 없습니다(`Pin::get_mut` 호출 불가).
- `&mut T`를 얻을 수 없으므로 `std::mem::swap`, `std::mem::replace` 등을 호출해 값을 바깥으로 이동시킬 수도 없습니다.
- 반대로 `Pin::new(&mut val)`을 안전한 코드에서 호출하는 것 역시 `T: Unpin`일 때만 허용됩니다.

### `Unpin` 마커 트레이트

이름 때문에 헷갈리기 쉽지만, `Unpin`은 **"Pin으로 감싸더라도 여전히 자유롭게 이동해도 안전한 타입"**을 뜻하는 자동 트레이트(auto trait)입니다.

- `i32`, `String`, `Vec<T>`, `Mutex<T>`, 대부분의 일반 구조체는 **모두 `Unpin`**입니다.
- 자기 참조가 가능한 `async` 블록이 생성하는 `Future`와 `std::marker::PhantomPinned`를 필드로 가진 타입만이 **`!Unpin`**입니다.

| 구분 | `T: Unpin` | `T: !Unpin` |
| :--- | :--- | :--- |
| `Pin::new(&mut x)` | 가능 (Safe) | 불가능 (`unsafe` 필요) |
| `pin.get_mut()` → `&mut T` | 가능 (Safe) | 불가능 (`unsafe` 필요) |
| `mem::swap` 가능 여부 | 가능 | 불가능 (이동 금지) |
| 예시 타입 | `i32`, `String`, `tokio::sync::Mutex` | `async fn` Future, `tokio::time::Sleep`, `PhantomPinned` 포함 구조체 |

---

## 13.3 안전한 Pinning: `Box::pin`과 `std::pin::pin!`

실무 코드의 95% 이상은 **`unsafe`를 단 한 줄도 쓰지 않고** 값을 고정할 수 있습니다. 가장 대표적인 두 가지 방법은 다음과 같습니다.

### 1. 힙 고정: `Box::pin`

값을 힙에 할당한 뒤 `Pin<Box<T>>`로 감쌉니다. `Pin<Box<T>>` 자체는 다른 함수로 이동하거나 반환할 수 있지만, **힙에 놓인 `T`의 실제 주소는 절대 바뀌지 않습니다.**

```rust
use std::future::Future;
use std::pin::Pin;

fn make_future(flag: bool) -> Pin<Box<dyn Future<Output = u32> + Send>> {
    if flag {
        Box::pin(async { 42 })
    } else {
        Box::pin(async { 100 })
    }
}

#[tokio::main]
async fn main() {
    let f1 = make_future(true);
    let f2 = make_future(false);
    println!("결과: {}, {}", f1.await, f2.await);
}
```

### 2. 스택 고정: `std::pin::pin!` (Rust 1.68+)

힙 할당 비용이 아까운 루프나 핫패스에서는 표준 라이브러리의 `std::pin::pin!` 매크로를 사용합니다(Tokio의 `tokio::pin!`과 같은 역할). 이 매크로는 원본 변수를 섀도잉(shadowing)하여 이동시킬 수 없는 스택 슬롯에 고정하고 `Pin<&mut T>`를 반환합니다.

```rust
use std::pin::pin;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let mut timer = pin!(sleep(Duration::from_millis(150)));

    for i in 1..=2 {
        timer.as_mut().await;
        println!("타이머 만료 #{i}");
        timer
            .as_mut()
            .reset(tokio::time::Instant::now() + Duration::from_millis(150));
    }
}
```

> [!TIP]
> `pin!`으로 고정된 `timer`는 소유권이 아니라 `Pin<&mut Sleep>`입니다. 따라서 루프 안에서 여러 번 폴링하거나 `reset()`을 호출할 때는 반드시 **`timer.as_mut()`**으로 재대여(reborrow)해야 합니다.

---

## 13.4 직접 자기 참조 구조체 만들어보기

내부 동작을 확실히 이해하기 위해 `PhantomPinned`와 `unsafe`를 사용해 직접 자기 참조 구조체를 구현해 봅시다.

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;
use std::ptr::NonNull;

struct SelfRef {
    data: String,
    // data의 내부 슬라이스를 가리키는 원시 포인터
    slice: NonNull<str>,
    // 이 마커가 있으면 SelfRef는 !Unpin이 됨
    _pin: PhantomPinned,
}

impl SelfRef {
    fn new(text: &str) -> Pin<Box<Self>> {
        let mut boxed = Box::pin(Self {
            data: text.to_owned(),
            slice: NonNull::dangling(),
            _pin: PhantomPinned,
        });

        let slice_ptr: NonNull<str> = NonNull::from(boxed.data.as_str());
        // SAFETY: boxed는 이미 힙에 고정되어 이동하지 않으며,
        // slice 필드만 초기화하고 data를 이동시키지 않는다.
        unsafe {
            let mut_ref: Pin<&mut Self> = Pin::as_mut(&mut boxed);
            Pin::get_unchecked_mut(mut_ref).slice = slice_ptr;
        }
        boxed
    }

    fn as_str(self: Pin<&Self>) -> &str {
        // SAFETY: self가 Pin으로 고정되어 있으므로 data와 slice 주소가 항상 일치한다.
        unsafe { self.get_ref().slice.as_ref() }
    }
}

fn main() {
    let a = SelfRef::new("안녕하세요, Pin!");
    let b = SelfRef::new("이동 금지!");
    println!("a = {}", a.as_ref().as_str());
    println!("b = {}", b.as_ref().as_str());
}
```

이 코드에서 `std::mem::swap(&mut a, &mut b)`를 호출해도 **힙 안의 `SelfRef` 주소가 아니라 `Pin<Box<SelfRef>>` 포인터 두 개만 교환**되므로 `a.as_str()`와 `b.as_str()`는 여전히 안전하게 자기 자신의 `data`를 가리킵니다.

---

## 13.5 구조체 핀 프로젝션(Pin Projection)과 `pin-project-lite`

커스텀 `Future`나 `Stream` 조합기를 만들다 보면 `self: Pin<&mut MyFuture>`에서 내부 필드 `inner: F`를 `Pin<&mut F>`로 꺼내어 `poll`해야 할 때가 많습니다. 이를 **핀 프로젝션(pin projection)**이라고 합니다.

직접 `unsafe { self.map_unchecked_mut(|s| &mut s.inner) }`를 작성하면 다음 규칙을 실수 없이 지켜야 합니다.

1. 구조체에 커스텀 `Drop`을 구현할 때 고정된 필드를 이동시켜서는 안 됩니다.
2. 구조체가 `Unpin`을 구현한다면 고정된 필드도 `Unpin`이어야 합니다.
3. 고정된 필드의 `&mut` 참조를 외부에 절대 노출하지 않아야 합니다.

실무에서는 이 규칙을 컴파일 타임에 검증해 주는 **`pin-project-lite`**(매우 가벼운 매크로 크레이트)를 사용하는 것이 표준입니다.

```rust
use pin_project_lite::pin_project;
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::Instant;

pin_project! {
    pub struct TimedFuture<F> {
        #[pin]
        inner: F,
        started: Option<Instant>,
    }
}

impl<F: Future> Future for TimedFuture<F> {
    type Output = (F::Output, std::time::Duration);

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        let started = this.started.get_or_insert_with(Instant::now);

        match this.inner.poll(cx) {
            Poll::Ready(output) => Poll::Ready((output, started.elapsed())),
            Poll::Pending => Poll::Pending,
        }
    }
}

#[tokio::main]
async fn main() {
    let fut = TimedFuture {
        inner: async {
            tokio::time::sleep(std::time::Duration::from_millis(80)).await;
            "완료"
        },
        started: None,
    };

    let (val, elapsed) = fut.await;
    println!("결과: {val}, 소요 시간: {elapsed:?}");
}
```

`#[pin]`을 붙인 `inner`는 `this.inner`로 접근할 때 `Pin<&mut F>`가 되고, 붙이지 않은 `started`는 일반 `&mut Option<Instant>`로 안전하게 꺼내 쓸 수 있습니다.

> [!WARNING]
> 제네릭 래퍼 `struct MyWrapper<F>(F);`가 `Future`를 구현했는데 `F`에 `Unpin` 바운드를 걸지 않았다면, 호출자가 `MyWrapper`를 `select!`나 `.await`에 넘길 때 *"cannot be unpinned"* 컴파일 에러를 만날 수 있습니다. `pin-project-lite`는 내부 필드의 `Unpin` 여부에 따라 자동으로 조건부 `Unpin`을 구현해 줍니다.

---

## 13.6 요약 및 자주 만나는 에러 해결법

| 컴파일 에러 메시지 | 원인 | 해결책 |
| :--- | :--- | :--- |
| `` `impl Future` cannot be unpinned `` | `!Unpin` Future를 `Pin` 없이 `&mut`로 poll하려 함 | `let fut = std::pin::pin!(fut);` 또는 `Box::pin(fut)` |
| `use of moved value: timer` | `Pin<&mut T>`를 `as_mut()` 없이 반복문에서 소비함 | `timer.as_mut()`으로 재대여 |
| `cannot borrow *self as mutable` in `poll` | `Pin<&mut Self>`에서 필드를 직접 변경하려 함 | `pin_project!` 사용 또는 `T: Unpin` 확인 |

---

## 요약

- `async fn`이 만드는 상태 머신은 `await` 지점을 가로지르는 지역 변수 참조 때문에 자기 참조 구조체가 될 수 있으며, 한 번 poll된 뒤 메모리에서 이동하면 댕글링 포인터가 발생합니다.
- `Pin<P>`는 포인터 대상 `T`(`!Unpin`)의 이동을 막는 래퍼이며, `Unpin`은 "Pin 안에서도 안전하게 이동 가능함"을 뜻하는 자동 트레이트입니다.
- 실무에서는 `Box::pin`(힙 고정), `std::pin::pin!`(스택 고정), `pin-project-lite`(구조체 필드 프로젝션)를 사용하면 `unsafe` 없이 안전하게 Pinning을 다룰 수 있습니다.

---

## 연습문제

1. **컴파일 에러 체험**: `tokio::time::sleep(Duration::from_millis(100))`을 `Pin` 없이 `tokio::select!` 분기에서 `&mut s`로 폴링해 보고, 발생하는 에러 메시지를 읽은 뒤 `std::pin::pin!`으로 수정하세요.
2. **안전한 래퍼 작성**: `pin_project!`를 사용해 `Future`를 최대 `N`번만 poll하고 그 전에 끝나지 않으면 `None`을 반환하는 `PollBudget<F>` 구조체를 작성해 보세요.
3. **`Unpin` 확인 함수**: 어떤 타입이 `Unpin`인지 컴파일 타임에 검사하는 `fn assert_unpin<T: Unpin>() {}` 함수를 만들고, `i32`, `String`, `async {}`, `PhantomPinned`에 각각 적용해 결과를 확인하세요.
4. **Drop 안전성 분석**: 13.4절의 `SelfRef` 구조체가 `Drop`될 때 `slice`가 댕글링되지 않고 안전하게 해제되는 이유를 메모리 레이아웃 관점에서 설명해 보세요.

[◀ 이전: 12장. Tokio 채널과 select!, 타이머](ch12-Tokio채널과select_타이머.md) | [📖 목차](00-목차.md) | [다음: 14장. Stream과 비동기 이터레이터 ▶](ch14-Stream과비동기이터레이터.md)
