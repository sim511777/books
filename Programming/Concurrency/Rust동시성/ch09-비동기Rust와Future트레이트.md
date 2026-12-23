# 9장. 비동기 Rust와 Future 트레이트

[◀ 이전: 8장. Rayon으로 데이터 병렬성](ch08-Rayon으로데이터병렬성.md) | [📖 목차](00-목차.md) | [다음: 10장. Tokio 런타임 아키텍처 ▶](ch10-Tokio런타임아키텍처.md)

---

8장의 Rayon은 CPU 코어를 100% 활용하기 위한 **병렬성** 도구였다. 하지만 웹 서버, API 게이트웨이, 메시지 브로커처럼 수만 개의 네트워크 연결을 동시에 처리해야 하는 시스템에서는 CPU 연산 시간보다 **I/O 대기 시간**이 훨씬 길다. 연결마다 OS 스레드를 하나씩 할당하면 스택 메모리(수 MB)와 컨텍스트 스위칭 비용 때문에 수천~수만 연결에서 한계에 부딪힌다.

Rust의 **비동기 프로그래밍(`async`/`await`)**은 적은 수의 OS 스레드 위에서 수많은 I/O 대기 작업을 효율적으로 멀티플렉싱한다. JavaScript의 Promise나 Go의 goroutine과 달리 Rust는 표준 라이브러리에 런타임을 내장하지 않으며, **게으른(lazy) `Future` 트레이트와 제로 비용(zero-cost) 상태 머신**이라는 독자적인 설계를 택했다.

---

## 9.1 왜 Rust는 Pull 기반 비동기를 선택했는가?

비동기 모델은 크게 **Push 기반(eager)**과 **Pull 기반(lazy)**으로 나뉜다.

- **Push 기반 (예: JavaScript `Promise`, C# `Task`)**: 비동기 함수를 호출하는 순간 작업이 즉시 시작되고, 완료되면 런타임이 등록된 콜백을 호출한다. 편의성은 높지만 힙 할당과 런타임 내장이 사실상 필수다.
- **Pull 기반 (Rust `Future`)**: `async fn`을 호출해도 **아무 작업도 실행되지 않는다**. 단지 실행 상태를 담은 `Future` 값을 반환할 뿐이며, 실행자(executor)가 `.poll()`을 호출할 때만 다음 `.await` 지점까지 전진한다.

```mermaid
sequenceDiagram
    participant E as Executor
    participant F as Future
    participant R as Reactor (OS epoll/kqueue/IOCP)

    E->>F: poll(cx)
    F->>R: I/O 준비 여부 확인 (비차단)
    R-->>F: 아직 준비 안 됨 (Waker 등록)
    F-->>E: Poll::Pending
    Note over E: 다른 태스크 실행 또는 스레드 파킹
    R-->>E: 소켓 읽기 가능! waker.wake()
    E->>F: poll(cx) 재호출
    F->>R: 데이터 읽기 성공
    F-->>E: Poll::Ready(Ok(data))
```

이 설계 덕분에 Rust는 다음을 동시에 달성한다.

1. **런타임 독립성**: 서버용 Tokio, 임베디드용 Embassy, 테스트용 `pollster` 등 목적에 맞는 런타임을 교체할 수 있다.
2. **제로 비용 취소(cancellation)**: 진행 중인 `Future`를 더 이상 `poll`하지 않고 `drop`하기만 하면 작업이 즉시 취소된다.
3. **최소 메모리 할당**: `async fn` 본문은 컴파일 타임에 단일 `enum` 상태 머신으로 컴파일되며, 실행 전에 필요한 크기를 정확히 알 수 있다.

---

## 9.2 `Future` 트레이트와 `Poll` 해부

표준 라이브러리의 `std::future::Future` 정의는 놀라울 정도로 간결하다.

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

각 구성 요소의 역할을 정확히 짚고 넘어가자.

- `type Output`: 이 `Future`가 완료되었을 때 돌려주는 최종 값의 타입이다.
- `self: Pin<&mut Self>`: 컴파일러가 생성한 `Future` 상태 머신은 `.await`를 건너 살아남는 지역 변수의 참조를 자기 내부에 보관할 수 있다(자기 참조 구조체). `Pin`은 메모리 주소가 이동하지 않음을 보장한다(13장에서 심화 학습).
- `cx: &mut Context<'_>`: 현재는 주로 `cx.waker()`를 꺼내기 위해 존재한다. `Poll::Pending`을 반환할 때는 **반드시** 나중에 이 `Waker`를 통해 `wake()`가 호출되도록 어딘가에 등록해야 한다. 그렇지 않으면 영원히 다시 `poll`되지 않는 **Lost Wakeup(데드락 유사 상태)**가 발생한다.
- `Poll::Ready(T)`: 작업 완료. 완료된 `Future`는 원칙적으로 다시 `poll`해서는 안 된다(재호출 시 패닉이 발생할 수 있다).

---

## 9.3 `Future` 직접 구현하기: 타이머 Future

이해를 굳히기 위해 `std::future::Future`를 직접 구현하는 간단한 `Delay` Future를 만들어 보자. 실제 런타임은 OS 타이머 휠을 사용하지만, 여기서는 동작 원리를 명확히 보기 위해 별도 스레드에서 지정 시간만큼 대기한 뒤 `waker.wake()`를 호출한다.

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::task::{Context, Poll, Waker};
use std::thread;
use std::time::Duration;

struct SharedState {
    completed: bool,
    waker: Option<Waker>,
}

pub struct Delay {
    shared: Arc<Mutex<SharedState>>,
}

impl Delay {
    pub fn new(duration: Duration) -> Self {
        let shared = Arc::new(Mutex::new(SharedState {
            completed: false,
            waker: None,
        }));
        let shared_clone = Arc::clone(&shared);

        thread::spawn(move || {
            thread::sleep(duration);
            let mut state = shared_clone.lock().unwrap();
            state.completed = true;
            if let Some(waker) = state.waker.take() {
                waker.wake();
            }
        });

        Self { shared }
    }
}

impl Future for Delay {
    type Output = &'static str;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let mut state = self.shared.lock().unwrap();
        if state.completed {
            Poll::Ready("타이머 완료")
        } else {
            // 매 poll마다 최신 Waker로 갱신해야 함!
            state.waker = Some(cx.waker().clone());
            Poll::Pending
        }
    }
}
```

> [!IMPORTANT]
> **왜 매 `poll`마다 `state.waker = Some(cx.waker().clone())`로 덮어쓰는가?**
> `Future`가 태스크 간 이동하거나 `select!`/`join!` 같은 조합기 안으로 옮겨지면 이전과 **다른 `Waker`**가 넘어올 수 있다. 최초 한 번만 저장하고 갱신하지 않으면 낡은 `Waker`를 깨워 영원히 멈추는 버그가 생긴다.

---

## 9.4 `Waker`와 최소한의 Executor 구현

`Waker`가 실제로 어떻게 깨움 신호를 실행기로 전달하는지 확인하기 위해, 외부 크레이트 없이 표준 라이브러리만으로 동작하는 초미니 `block_on` 실행기를 작성해 보자.

```rust
use std::future::Future;
use std::pin::pin;
use std::sync::Arc;
use std::task::{Context, Poll, Wake, Waker};
use std::thread::{self, Thread};
use std::time::Duration;

struct ThreadWaker {
    thread: Thread,
}

impl Wake for ThreadWaker {
    fn wake(self: Arc<Self>) {
        self.thread.unpark();
    }

    fn wake_by_ref(self: &Arc<Self>) {
        self.thread.unpark();
    }
}

pub fn mini_block_on<F: Future>(future: F) -> F::Output {
    let mut future = pin!(future);
    let waker = Waker::from(Arc::new(ThreadWaker {
        thread: thread::current(),
    }));
    let mut cx = Context::from_waker(&waker);

    loop {
        match future.as_mut().poll(&mut cx) {
            Poll::Ready(output) => return output,
            Poll::Pending => {
                // Waker가 unpark()를 호출할 때까지 현재 스레드를 대기
                thread::park();
            }
        }
    }
}

fn main() {
    let msg = mini_block_on(async {
        println!("대기 시작...");
        let result = Delay::new(Duration::from_millis(200)).await;
        println!("결과: {result}");
        result
    });
    println!("최종 반환: {msg}");
}
```

이 코드가 비동기 런타임의 가장 단순한 원형이다. `thread::park()`와 `unpark()`는 내부적으로 1비트 토큰을 유지하므로, `poll`이 `Pending`을 반환한 직후 `park()`를 호출하기 전에 다른 스레드가 먼저 `unpark()`를 호출하더라도 깨움 신호를 잃어버리지 않는다.

> [!NOTE]
> `std::pin::pin!` 매크로는 Rust 1.68+에 표준화되었다. 힙 할당(`Box::pin`) 없이 스택 위에서 안전하게 `Pin<&mut F>`를 만들 수 있게 해준다.

---

## 9.5 `async fn`의 실체: 컴파일러가 만드는 상태 머신

`async fn`은 마법이 아니라 `Future`를 반환하는 문법적 설탕(syntax sugar)이다.

```rust
async fn fetch_and_add(a: u32, b: u32) -> u32 {
    let x = compute_async(a).await;
    let y = compute_async(b).await;
    x + y
}
```

컴파일러는 위 함수를 개념적으로 아래와 유사한 **상태 머신 `enum`**으로 변환한다.

```text
enum FetchAndAddFuture {
    Start { a: u32, b: u32 },
    WaitingX { b: u32, fut: ComputeFuture },
    WaitingY { x: u32, fut: ComputeFuture },
    Done,
}
```

1. 처음 `poll` 호출: `Start`에서 `compute_async(a)`를 만들고 `WaitingX`로 전이한다. 아직 끝나지 않았으면 `Poll::Pending`.
2. `x`가 준비되어 다시 `poll`: `x`를 지역 변수에서 상태 머신 필드로 저장하고, `compute_async(b)`를 생성해 `WaitingY`로 전이한다.
3. `y`가 준비되어 다시 `poll`: `x + y`를 계산해 `Done`으로 전이하고 `Poll::Ready(x + y)`를 반환한다.

따라서 `async fn`의 크기는 **동시에 살아남는 가장 큰 상태 변형(variant)**의 크기와 같다. `.await`를 건너 살아남는 큰 버퍼(예: `[u8; 65536]`)가 있으면 `Future` 전체 크기가 수십 KB로 부풀어 오르므로, 실무에서는 큰 버퍼를 별도 블록 스코프로 먼저 drop하거나 `Box`로 감싸는 최적화가 자주 쓰인다.

---

## 9.6 흔한 오해와 함정

| 오해/함정 | 실제 동작과 해결책 |
| --- | --- |
| `let _ = my_async_fn();`하면 실행될 줄 앎 | `Future`만 만들고 즉시 `drop`되어 **아무 일도 일어나지 않음** (컴파일러 `unused_must_use` 경고 발생) |
| `Poll::Pending` 반환 시 `Waker` 미등록 | 태스크가 영원히 깨어나지 않음 → 항상 `cx.waker()` 저장/전달 |
| `poll()` 안에서 `thread::sleep()`이나 무거운 루프 실행 | 실행기 스레드를 통째로 막아 다른 모든 태스크가 지연됨 → 비차단 대기 또는 별도 스레드 사용 |
| `async fn` 두 개를 순차 `.await`하면 병렬일 줄 앎 | `a.await; b.await;`는 **직렬 실행** → 동시 실행은 `join!` 또는 `spawn` 사용 |

---

## 요약

- Rust의 비동기 모델은 **Pull 기반(lazy)**이며, `Future`는 `poll()`이 호출되기 전까지 아무 작업도 하지 않는다.
- `Future::poll(self: Pin<&mut Self>, cx: &mut Context<'_>)`는 완료 시 `Poll::Ready(T)`, 대기 필요 시 `Waker`를 등록하고 `Poll::Pending`을 반환한다.
- 매 `poll` 호출마다 전달받은 최신 `cx.waker().clone()`으로 갱신해야 잃어버린 깨움(lost wakeup)을 방지할 수 있다.
- `async`/`await`는 컴파일 타임에 단일 `enum` 상태 머신으로 변환되므로 힙 할당과 콜백 중첩 없이 효율적으로 동작한다.
- 다음 장에서는 실제 프로덕션에서 가장 널리 쓰이는 비동기 런타임인 **Tokio의 내부 아키텍처**를 살펴본다.

## 연습문제

1. **카운트다운 Future**: `poll`이 호출될 때마다 카운트를 1씩 줄이고, 0이 되면 `Poll::Ready(())`를 반환하며 그 전까지는 즉시 `cx.waker().wake_by_ref()`를 호출하고 `Poll::Pending`을 반환하는 `YieldCount` Future를 구현해 `mini_block_on`으로 실행해 보라.
2. **Waker 미등록 실험**: 9.3절의 `Delay`에서 `state.waker = Some(cx.waker().clone())` 줄을 주석 처리하면 어떤 현상이 발생하는지 실행해 확인하고 원인을 한 문장으로 정리하라.
3. **Future 크기 확인**: `std::mem::size_of_val(&my_future)`를 사용해, `.await`를 건너 살아남는 `[u8; 4096]` 배열이 있을 때와 `.await` 전에 블록으로 스코프를 끝냈을 때 `Future` 크기가 어떻게 달라지는지 비교해 보라.

---

[◀ 이전: 8장. Rayon으로 데이터 병렬성](ch08-Rayon으로데이터병렬성.md) | [📖 목차](00-목차.md) | [다음: 10장. Tokio 런타임 아키텍처 ▶](ch10-Tokio런타임아키텍처.md)
