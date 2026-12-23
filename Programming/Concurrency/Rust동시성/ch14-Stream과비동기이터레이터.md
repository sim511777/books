# 14장. Stream과 비동기 이터레이터

[◀ 이전: 13장. Pin과 Unpin: 자기 참조 구조체](ch13-Pin과Unpin_자기참조구조체.md) | [📖 목차](00-목차.md) | [다음: 15장. 블로킹 작업과 백프레셔, 취소 안전성 ▶](ch15-블로킹작업과백프레셔_취소안전성.md)

`Future`가 **단 하나의 비동기 값**을 표현한다면, `Stream`은 **시간에 걸쳐 순차적으로 도착하는 여러 개의 비동기 값**을 표현합니다. 동기 Rust의 `Iterator`가 비동기 세계에서 그대로 확장된 개념이라고 이해하면 정확합니다.

TCP 리스너로 들어오는 클라이언트 연결, 데이터베이스 커서, WebSocket 메시지, `mpsc` 채널에서 흘러나오는 이벤트, 주기적인 타이머 틱 등은 모두 `Stream`으로 통일되게 다룰 수 있습니다. 이 장에서는 `Stream` 트레이트의 구조, `tokio-stream`과 `futures` 크레이트의 핵심 조합기(combinator), 동시성 제어(`buffer_unordered` vs `buffered`), 그리고 직접 `Stream`을 구현하는 방법까지 살펴봅니다.

---

## 14.1 `Iterator`, `Future`, `Stream`의 대응 관계

세 트레이트의 핵심 메서드를 나란히 놓고 보면 설계의 일관성이 한눈에 들어옵니다.

| 동기 / 비동기 | 단일 값 | 연속된 값 (시퀀스) |
| :--- | :--- | :--- |
| 동기 | `T` | `Iterator::next(&mut self) -> Option<Self::Item>` |
| 비동기 | `Future::poll(Pin<&mut Self>, &mut Context) -> Poll<Self::Output>` | `Stream::poll_next(Pin<&mut Self>, &mut Context) -> Poll<Option<Self::Item>>` |

`Stream::poll_next`의 반환 타입 `Poll<Option<Self::Item>>`은 정확히 세 가지 상태를 표현합니다.

- `Poll::Pending`: 아직 다음 값이 준비되지 않았으므로 나중에 다시 깨워(`Waker`) 달라는 뜻입니다.
- `Poll::Ready(Some(item))`: 다음 값 하나가 도착했습니다.
- `Poll::Ready(None)`: 스트림이 완전히 끝났으며 더 이상 `poll_next`를 호출하지 말라는 뜻입니다.

> [!NOTE]
> 현재 `Stream` 트레이트는 `futures_core::Stream`으로 제공되며 `tokio-stream`과 `futures`가 이를 재수출(re-export)합니다. 표준 라이브러리에는 `AsyncIterator`라는 이름으로 실험적(nightly) 설계가 진행 중입니다. 실무(Rust 1.80+ stable)에서는 `tokio-stream` + `futures::StreamExt` 조합이 사실상 표준입니다.

---

## 14.2 `tokio-stream`으로 기본 스트림 소비하기

`tokio-stream` 크레이트는 Tokio의 기존 타입들을 `Stream`으로 감싸는 래퍼(`wrappers` 모듈)와 `StreamExt` 확장 트레이트를 제공합니다.

```toml
# Cargo.toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-stream = { version = "0.1", features = ["sync", "time", "net"] }
futures = "0.3"
```

```rust
use tokio::sync::mpsc;
use tokio_stream::wrappers::ReceiverStream;
use tokio_stream::StreamExt;

#[tokio::main]
async fn main() {
    let (tx, rx) = mpsc::channel(8);

    tokio::spawn(async move {
        for n in 1..=6 {
            tx.send(n).await.unwrap();
        }
    });

    // mpsc::Receiver를 Stream으로 변환하고 동기 Iterator처럼 체이닝
    let stream = ReceiverStream::new(rx)
        .filter(|n| n % 2 == 0)
        .map(|n| n * 10);

    tokio::pin!(stream);
    while let Some(value) = stream.next().await {
        println!("수신: {value}");
    }
}
```

실행 결과:

```text
수신: 20
수신: 40
수신: 60
```

`while let Some(value) = stream.next().await` 패턴은 비동기 Rust에서 가장 널리 쓰이는 스트림 소비 관용구입니다. `StreamExt::next`가 `&mut self`에 `Self: Unpin` 바운드를 요구하므로, `async_stream`이나 조합기 결과처럼 `!Unpin`인 스트림을 소비할 때는 반드시 `tokio::pin!(stream)`으로 먼저 고정해야 합니다.

### 자주 쓰는 `tokio-stream` 래퍼

| Tokio 타입 | 래퍼 타입 | 비고 |
| :--- | :--- | :--- |
| `mpsc::Receiver<T>` | `ReceiverStream<T>` | 채널 종료 시 `None` 반환 |
| `broadcast::Receiver<T>` | `BroadcastStream<T>` | 지연 시 `Err(BroadcastStreamRecvError::Lagged(n))` 방출 |
| `watch::Receiver<T>` | `WatchStream<T>` | 초기값 및 변경될 때마다 클론해 방출 |
| `time::Interval` | `IntervalStream` | 각 틱마다 `Instant` 방출 |
| `net::TcpListener` | `TcpListenerStream` | 연결 수락마다 `io::Result<TcpStream>` 방출 |

---

## 14.3 스트림 조합기: 병합, 스로틀, 청크, 타임아웃

`tokio-stream`의 `StreamExt`와 `futures::StreamExt`를 함께 사용하면 복잡한 비동기 파이프라인을 선언적으로 표현할 수 있습니다.

### 1. 여러 스트림 병합 (`merge` / `StreamMap`)

정적인 두 스트림은 `s1.merge(s2)`로 합치고, 런타임에 동적으로 스트림을 추가·제거해야 할 때는 `tokio_stream::StreamMap`을 사용합니다.

```rust
use tokio::sync::mpsc;
use tokio_stream::wrappers::ReceiverStream;
use tokio_stream::{StreamExt, StreamMap};

#[tokio::main]
async fn main() {
    let (tx_a, rx_a) = mpsc::channel(4);
    let (tx_b, rx_b) = mpsc::channel(4);

    let mut map = StreamMap::new();
    map.insert("sensor-a", ReceiverStream::new(rx_a));
    map.insert("sensor-b", ReceiverStream::new(rx_b));

    tokio::spawn(async move {
        tx_a.send(21.5).await.unwrap();
        tx_b.send(19.0).await.unwrap();
        tx_a.send(22.1).await.unwrap();
    });

    while let Some((source, value)) = map.next().await {
        println!("[{source}] 온도: {value}°C");
    }
}
```

### 2. 배치 처리 (`chunks_timeout`)

로그 수집기나 DB 벌크 인서트에서는 **"최대 N개가 모이거나, T밀리초가 지나면 한 번에 플러시"**하는 패턴이 필수입니다. `tokio_stream::StreamExt::chunks_timeout`이 정확히 이 기능을 제공합니다.

```rust
use tokio::time::Duration;
use tokio_stream::{self as stream, StreamExt};

#[tokio::main]
async fn main() {
    let items = stream::iter(1..=7).throttle(Duration::from_millis(40));
    let batches = items.chunks_timeout(3, Duration::from_millis(100));

    tokio::pin!(batches);
    while let Some(batch) = batches.next().await {
        println!("배치 플러시: {batch:?}");
    }
}
```

### 3. 동시 실행 제어: `buffered` vs `buffer_unordered`

`futures::StreamExt`에서 제공하는 `buffered(n)`과 `buffer_unordered(n)`은 **수천 개의 비동기 작업을 최대 `n`개까지만 동시에 실행**하는 가장 깔끔한 동시성 제한 도구입니다.

| 조합기 | 출력 순서 보장 | 처리량 / 지연 특성 | 적합한 용도 |
| :--- | :--- | :--- | :--- |
| `then(f)` | 보장 | 순차 실행 (동시성 1) | 순서 의존성이 있는 작업 |
| `buffered(n)` | **입력 순서 보장** | 앞 작업이 느리면 뒤의 완료된 결과가 대기 (Head-of-Line Blocking) | 순서가 중요한 API 응답 집계 |
| `buffer_unordered(n)` | 순서 미보장 | 끝나는 즉시 반환 (최고 처리량) | 웹 크롤링, 독립 파일 업로드, 알림 발송 |

```rust
use futures::stream::{self, StreamExt};
use tokio::time::{sleep, Duration};

async fn fetch_user(id: u64) -> String {
    let delay = if id == 1 { 150 } else { 30 };
    sleep(Duration::from_millis(delay)).await;
    format!("user-{id}")
}

#[tokio::main]
async fn main() {
    // 최대 3개까지 동시 실행, 완료 순서대로 즉시 수신
    let results: Vec<String> = stream::iter(1..=5)
        .map(fetch_user)
        .buffer_unordered(3)
        .collect()
        .await;

    println!("결과 (완료 순서): {results:?}");
}
```

---

## 14.4 커스텀 `Stream` 직접 구현하기

실무에서 `Stream`을 직접 만들어야 할 때는 두 가지 방법이 있습니다.

### 방법 1: `async-stream` 크레이트의 `stream!` 매크로 (생산성 우선)

`async-stream`을 사용하면 `yield` 키워드와 일반 `async/await` 구문만으로 스트림을 빠르게 작성할 수 있습니다.

```rust
use async_stream::stream;
use futures::Stream;
use tokio::time::{sleep, Duration};

fn countdown(start: u32) -> impl Stream<Item = u32> {
    stream! {
        for n in (1..=start).rev() {
            sleep(Duration::from_millis(50)).await;
            yield n;
        }
    }
}
```

### 방법 2: `Stream` 트레이트 수동 구현 (성능/제어 우선)

매크로 오버헤드나 `!Unpin` 제약 없이 깔끔한 타입을 원한다면 `poll_next`를 직접 구현합니다.

```rust
use futures::Stream;
use pin_project_lite::pin_project;
use std::pin::Pin;
use std::task::{Context, Poll};
use tokio::time::{Duration, Interval};

pin_project! {
    pub struct LimitedTicks {
        #[pin]
        interval: Interval,
        remaining: usize,
    }
}

impl LimitedTicks {
    pub fn new(period: Duration, count: usize) -> Self {
        Self {
            interval: tokio::time::interval(period),
            remaining: count,
        }
    }
}

impl Stream for LimitedTicks {
    type Item = usize;

    fn poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        let this = self.project();
        if *this.remaining == 0 {
            return Poll::Ready(None);
        }

        match this.interval.poll_tick(cx) {
            Poll::Ready(_) => {
                let current = *this.remaining;
                *this.remaining -= 1;
                Poll::Ready(Some(current))
            }
            Poll::Pending => Poll::Pending,
        }
    }
}
```

> [!IMPORTANT]
> `Stream::poll_next`를 직접 구현할 때 `Poll::Pending`을 반환하기 전에는 반드시 하위 비동기 소스(`poll_tick`, `poll_recv` 등)를 통해 현재 `cx.waker()`가 등록되었는지 확인하세요. 그렇지 않으면 태스크가 영영 깨어나지 않습니다.

---

## 14.5 실무 팁과 주의사항

- **무제한 `for_each_concurrent(None, ...)` 주의**: 동시성 한도를 `None`으로 두면 입력 스트림의 크기만큼 태스크가 동시에 생성되어 DB 커넥션 풀 고갈이나 메모리 폭주를 일으킬 수 있습니다. 항상 `buffer_unordered(limit)`나 `for_each_concurrent(Some(limit), ...)`처럼 명시적 상한을 두세요.
- **스트림과 `select!` 조합**: 스트림은 기본적으로 **취소 안전(cancellation-safe)**합니다. `stream.next()`가 완료되기 전에 다른 `select!` 분기가 이기더라도 이미 소비된 항목 외의 다음 항목은 스트림 내부에 안전하게 유지됩니다.
- **대용량 스트림의 에러 처리**: `TryStreamExt`(`try_next`, `try_collect`, `try_filter_map`)를 사용하면 `Result<T, E>`를 흘려보내는 스트림을 `?` 연산자처럼 간결하게 다룰 수 있습니다.

---

## 요약

- `Stream`은 비동기 세계의 `Iterator`로, `poll_next`를 통해 `Poll::Pending`, `Poll::Ready(Some(item))`, `Poll::Ready(None)`을 반환합니다.
- `tokio-stream::wrappers`로 `mpsc`, `broadcast`, `watch`, `Interval`, `TcpListener`를 즉시 스트림으로 변환할 수 있습니다.
- `chunks_timeout`으로 배치 플러시를 구현하고, `buffered(n)`과 `buffer_unordered(n)`으로 명시적인 동시성 상한을 적용하세요.
- 커스텀 스트림은 빠른 프로토타이핑에는 `async-stream`, 제로 오버헤드 라이브러리 코드에는 `pin-project-lite` + 수동 `Stream` 구현이 적합합니다.

---

## 연습문제

1. **동시 URL 페처 시뮬레이션**: 1부터 20까지의 작업 ID에 대해 랜덤 지연(50~300ms)을 주는 비동기 함수를 만들고, `buffer_unordered(4)`를 사용해 전체 소요 시간이 순차 실행 대비 얼마나 단축되는지 측정해 보세요.
2. **스트림 에러 중단**: `futures::stream::iter`로 `Vec<Result<i32, &str>>`를 스트림으로 만들고, `TryStreamExt::try_collect`를 사용해 첫 번째 `Err`에서 즉시 중단되는지 확인하세요.
3. **`StreamMap` 동적 관리**: 두 개의 `mpsc` 채널을 `StreamMap`에 등록하고, 한 채널의 송신자가 먼저 드롭되었을 때 나머지 채널의 메시지가 정상적으로 계속 수신되는지 확인해 보세요.
4. **커스텀 피보나치 스트림**: 최대 `n`개의 피보나치 수를 비동기로(각 항목마다 20ms 간격) 방출하는 `FibonacciStream`을 수동 `Stream` 구현으로 작성해 보세요.

[◀ 이전: 13장. Pin과 Unpin: 자기 참조 구조체](ch13-Pin과Unpin_자기참조구조체.md) | [📖 목차](00-목차.md) | [다음: 15장. 블로킹 작업과 백프레셔, 취소 안전성 ▶](ch15-블로킹작업과백프레셔_취소안전성.md)
