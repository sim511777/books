# 17장. 디버깅, Loom, Tracing과 테스트

[◀ 이전: 16장. Tokio 기반 네트워크 서버 실전](ch16-Tokio기반네트워크서버실전.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 비동기 채팅과 작업 큐 프로젝트 ▶](ch18-실전비동기채팅과작업큐프로젝트.md)

---

동시성과 비동기 코드의 버그는 일반 순차 코드와 차원이 다르게 악명 높습니다. 로컬에서는 1,000번 통과하던 테스트가 CI 서버나 프로덕션 트래픽이 몰리는 새벽에만 단 한 번 실패합니다. 메모리 오더링(Ordering) 실수, 락 순서 역전으로 인한 데드락, 비동기 태스크가 블로킹 함수를 호출해 워커 스레드를 잠식하는 현상 등은 전통적인 `println!` 디버깅만으로는 거의 잡아낼 수 없습니다.

이 장에서는 Rust 생태계가 제공하는 강력한 **관측(Observability)** 및 **검증(Verification)** 도구 네 가지를 실전 수준으로 다룹니다.

- **`tracing`**: 비동기 태스크 간 컨텍스트를 잃지 않는 구조화된 로그·스팬(Span) 계측
- **`tokio-console`**: 실행 중인 Tokio 런타임의 태스크 상태, 폴링 횟수, 블로킹 징후를 실시간으로 확인하는 TUI 프로파일러
- **`loom`**: 메모리 모델 수준에서 가능한 모든 스레드 인터리빙을 체계적으로 탐색해 동시성 버그를 100% 재현하는 모델 체커
- **`tokio::test`와 시간 제어**: `start_paused = true`와 `advance`로 타임아웃·재시도 로직을 밀리초 만에 결정론적으로 테스트하는 기법

---

## 17.1 비동기 관측 가능성의 핵심: `tracing`

멀티스레드 비동기 서버에서는 일반 `log` 크레이트의 평문 로그가 거의 무용지물이 됩니다. 수천 개의 요청이 하나의 스레드 풀을 번갈아 타며 실행되므로, 로그 줄만 봐서는 어느 로그가 어떤 요청에 속하는지 구분할 수 없기 때문입니다.

`tracing`은 로그 이벤트를 **스팬(Span, 시간 구간)**의 계층 구조 안에 기록합니다.

- **Span**: 시작과 끝이 있는 작업 단위 (예: `handle_connection`, `db_query`). `enter`/`exit` 이벤트를 가지며 비동기 컨텍스트를 따라 이동합니다.
- **Event**: 특정 시점에 발생한 사건 (`info!`, `warn!`, `error!`, `debug!`). 현재 활성 스팬의 필드를 자동으로 상속받습니다.

```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json", "fmt"] }
```

### 올바른 `Span` 전파와 `#[instrument]`

비동기 함수에서 **가장 흔한 실수**는 `let _guard = span.enter();`를 `.await` 경계 너머까지 들고 있는 것입니다.

```rust
use tracing::{info, info_span, instrument, Instrument};

// ❌ 잘못된 패턴: .await를 넘어 _guard를 유지하면
// 태스크가 yield된 동안 다른 태스크의 로그가 이 스팬으로 섞여 들어감!
async fn bad_example(req_id: u64) {
    let span = info_span!("request", req_id);
    let _guard = span.enter(); // async에서 위험!
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
    info!("처리 완료");
}

// ✅ 올바른 패턴 1: #[instrument] 매크로 사용 (가장 권장)
#[instrument(skip(payload), fields(bytes = payload.len()))]
async fn handle_request(req_id: u64, payload: &[u8]) {
    info!("요청 수신");
    query_db(req_id).await;
    info!("응답 준비 완료");
}

#[instrument]
async fn query_db(req_id: u64) {
    tokio::time::sleep(std::time::Duration::from_millis(5)).await;
    info!("쿼리 성공");
}

// ✅ 올바른 패턴 2: spawn 시 .instrument(span)으로 스팬 소유권을 Future에 부착
async fn spawn_with_span(req_id: u64) {
    let span = info_span!("bg_job", req_id);
    tokio::spawn(
        async move {
            info!("백그라운드 작업 실행 중");
        }
        .instrument(span),
    )
    .await
    .unwrap();
}
```

> [!WARNING]
> Clippy의 `#[warn(clippy::await_holding_lock)]`과 마찬가지로 `tracing` 스팬 가드를 `.await` 너머로 유지하면 스팬 트리가 완전히 오염됩니다. `async fn`에서는 반드시 **`#[instrument]`** 또는 **`.instrument(span)`**을 사용하세요.

### 구독자(Subscriber) 초기화

개발 환경에서는 읽기 쉬운 포맷, 운영 환경에서는 로그 수집기(Loki, OpenSearch 등)가 파싱하기 좋은 JSON 포맷으로 전환할 수 있습니다.

```rust
use tracing_subscriber::{fmt, layer::SubscriberExt, util::SubscriberInitExt, EnvFilter};

pub fn init_tracing(json_output: bool) {
    let filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info,my_server=debug"));

    if json_output {
        tracing_subscriber::registry()
            .with(filter)
            .with(fmt::layer().json().with_current_span(true))
            .init();
    } else {
        tracing_subscriber::registry()
            .with(filter)
            .with(fmt::layer().with_target(true).with_thread_ids(true))
            .init();
    }
}
```

`RUST_LOG=info,my_server=trace cargo run`으로 실행하면 런타임 재컴파일 없이 로그 레벨을 세밀하게 제어할 수 있습니다.

---

## 17.2 `tokio-console`로 런타임 실시간 진단

로그만으로는 "왜 갑자기 응답 지연이 500ms로 튀었지?" 혹은 "어느 태스크가 워커 스레드를 놓지 않고 있지?" 같은 질문을 답하기 어렵습니다. **`tokio-console`**은 Tokio의 내부 계측 이벤트를 gRPC로 수집해 터미널 UI로 실시간 보여주는 전용 디버거입니다.

### 설정 방법

1. `Cargo.toml`에 `console-subscriber` 추가 및 Tokio의 `tracing` feature 활성화:

```toml
[dependencies]
tokio = { version = "1.40", features = ["full", "tracing"] }
console-subscriber = "0.4"
```

2. `main` 함수 최상단에서 초기화 (기존 `tracing_subscriber`를 함께 쓸 때는 `layer()`로 합성):

```rust
use tracing_subscriber::prelude::*;

fn init_with_console() {
    let console_layer = console_subscriber::spawn();
    tracing_subscriber::registry()
        .with(console_layer)
        .with(tracing_subscriber::fmt::layer())
        .init();
}
```

3. 반드시 `--cfg tokio_unstable` 플래그와 함께 빌드·실행:

```bash
# 터미널 1: 서버 실행
RUSTFLAGS="--cfg tokio_unstable" cargo run

# 터미널 2: tokio-console 접속 (cargo install tokio-console)
tokio-console
```

### 화면에서 주목해야 할 핵심 지표

| 지표 | 의미 | 이상 징후 및 원인 |
| :--- | :--- | :--- |
| **Busy** | 태스크가 실제로 CPU에서 `poll`된 누적 시간 | 유난히 높으면 비동기 안에서 무거운 동기 연산(JSON 파싱, 암호화 등) 수행 중 |
| **Idle** | 스케줄링되지 않고 웨이크업 대기한 시간 | Busy는 낮고 Idle만 길면 정상 I/O 대기이거나 **Lost Wakeup / 데드락** 의심 |
| **Scheduled** | 깨워졌지만 워커 스레드 대기열에서 기다린 시간 | 전체 태스크가 동시에 높다면 런타임 **기아(Starvation)** 발생 |
| **Polls** | `Future::poll` 호출 횟수 | 짧은 시간에 수십만 번 증가하면 **Spin loop**(즉시 Ready 반환 반복) 의심 |
| **Warnings** | 자동 경고 | `lost waker`, `large poll duration`, `never yielded` 등 즉시 점검 필요 |

> [!TIP]
> `tokio::task::Builder::new().name("accept-loop").spawn(...)`처럼 태스크에 이름을 붙여 두면 `tokio-console` 화면에서 익명 Future 대신 사람이 읽을 수 있는 이름으로 바로 식별할 수 있습니다. (이 역시 `tokio_unstable` 플래그가 필요합니다.)

---

## 17.3 `loom`으로 동시성 버그를 100% 재현하기

6장에서 배운 `AtomicUsize`와 `Ordering`으로 락프리(lock-free) 자료구조를 직접 작성했다고 가정해 봅시다. 일반 단위 테스트를 10만 번 돌려 통과하더라도 **메모리 순서 버그가 없다는 증명**이 되지 않습니다.

**`loom`**은 C++11/Rust 메모리 모델에 기반한 **모델 체커(Model Checker)**입니다. `std::sync` 대신 `loom::sync`의 모의(mock) 프리미티브를 사용해 코드가 실행 가능한 **모든 스레드 인터리빙과 메모리 순서**를 체계적으로 탐색합니다.

### 예제: 미묘한 버그가 숨은 락프리 코드 검증

먼저 `Cargo.toml`의 `dev-dependencies`에 `loom`을 추가하고 `cfg` 플래그로 일반 빌드와 모델 체킹 빌드를 분리합니다.

```toml
[target.'cfg(loom)'.dependencies]
loom = "0.7"
```

```rust
#[cfg(loom)]
use loom::sync::{
    atomic::{AtomicUsize, Ordering},
    Arc,
};
#[cfg(not(loom))]
use std::sync::{
    atomic::{AtomicUsize, Ordering},
    Arc,
};

/// 의도적으로 버그를 심은 비원자적 카운터 증가 함수 (read-modify-write 분리)
pub fn buggy_increment(counter: &AtomicUsize) {
    let current = counter.load(Ordering::Acquire);
    counter.store(current + 1, Ordering::Release);
}

/// 올바른 원자적 증가 함수
pub fn correct_increment(counter: &AtomicUsize) {
    counter.fetch_add(1, Ordering::SeqCst);
}

#[cfg(loom)]
#[test]
fn test_counter_with_loom() {
    loom::model(|| {
        let counter = Arc::new(AtomicUsize::new(0));

        let c1 = Arc::clone(&counter);
        let t1 = loom::thread::spawn(move || buggy_increment(&c1));

        let c2 = Arc::clone(&counter);
        let t2 = loom::thread::spawn(move || buggy_increment(&c2));

        t1.join().unwrap();
        t2.join().unwrap();

        assert_eq!(counter.load(Ordering::SeqCst), 2);
    });
}
```

다음 명령으로 Loom 테스트를 실행합니다.

```bash
RUSTFLAGS="--cfg loom" cargo test test_counter_with_loom --release
```

`buggy_increment`는 두 스레드가 동시에 `0`을 읽고 둘 다 `1`을 쓰는 인터리빙을 Loom이 단 몇 밀리초 만에 찾아내어 다음과 같이 실패합니다.

```text
thread 'test_counter_with_loom' panicked at 'assertion `left == right` failed
  left: 1
 right: 2'
```

`buggy_increment`를 `correct_increment`로 바꾸면 모든 인터리빙에서 통과합니다.

> [!IMPORTANT]
> **Loom의 상태 공간 폭발(State-Space Explosion)에 유의하세요.**
> 스레드 4개, 반복문 10회 같은 큰 시나리오는 인터리빙 수가 지수적으로 폭증해 끝나지 않습니다. Loom 테스트는 반드시 **스레드 2~3개, 연산 1~3회** 수준의 최소 핵심 단위(예: SPSC 큐의 `push`/`pop` 경계, 참조 카운트 `drop` 경쟁)에만 집중적으로 작성해야 합니다.

---

## 17.4 `#[tokio::test]`와 결정론적 비동기 테스트

실제 벽시계(wall clock)에 의존하는 `tokio::time::sleep(Duration::from_secs(30))` 테스트는 CI를 느리고 불안정(flaky)하게 만듭니다. Tokio의 `test-util` 기능을 켜면 **가상 시간(paused clock)**을 사용해 30초짜리 타임아웃 테스트를 1밀리초도 안 되어 정확하게 검증할 수 있습니다.

```toml
[dev-dependencies]
tokio = { version = "1.40", features = ["full", "test-util"] }
```

### 가상 시간(`start_paused = true`)으로 재시도·백오프 테스트하기

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::time::Duration;
use tokio::time::{sleep, timeout};

/// 최대 3회까지 지수 백오프로 재시도하는 함수
async fn fetch_with_retry<F, Fut>(mut op: F) -> Result<String, &'static str>
where
    F: FnMut() -> Fut,
    Fut: std::future::Future<Output = Result<String, &'static str>>,
{
    for attempt in 0..3 {
        match op().await {
            Ok(val) => return Ok(val),
            Err(err) => {
                if attempt == 2 {
                    return Err(err);
                }
                let backoff = Duration::from_secs(1 << attempt); // 1s, 2s
                sleep(backoff).await;
            }
        }
    }
    unreachable!()
}

#[tokio::test(start_paused = true)]
async fn retry_backoff_completes_deterministically() {
    let calls = Arc::new(AtomicUsize::new(0));
    let calls_clone = Arc::clone(&calls);

    let handle = tokio::spawn(async move {
        fetch_with_retry(|| {
            let n = calls_clone.fetch_add(1, Ordering::SeqCst);
            async move {
                if n < 2 {
                    Err("일시적 오류")
                } else {
                    Ok("성공".to_string())
                }
            }
        })
        .await
    });

    // 첫 호출 즉시 실행되도록 양보
    tokio::task::yield_now().await;
    assert_eq!(calls.load(Ordering::SeqCst), 1);

    // 1초 경과 시 2번째 시도
    tokio::time::advance(Duration::from_secs(1)).await;
    tokio::task::yield_now().await;
    assert_eq!(calls.load(Ordering::SeqCst), 2);

    // 2초 더 경과 시 3번째 시도 및 성공
    tokio::time::advance(Duration::from_secs(2)).await;
    let res = handle.await.unwrap();
    assert_eq!(res, Ok("성공".to_string()));
    assert_eq!(calls.load(Ordering::SeqCst), 3);
}

#[tokio::test(start_paused = true)]
async fn timeout_fires_without_real_waiting() {
    let result = timeout(Duration::from_secs(60), sleep(Duration::from_secs(120))).await;
    assert!(result.is_err()); // 실제 대기 시간 0ms에 가깝게 즉시 통과!
}
```

### 인메모리 소켓 `tokio::io::duplex`

네트워크 프로토콜이나 `Codec`을 테스트할 때 매번 OS TCP 포트를 열 필요도 없습니다. `tokio::io::duplex(buf_size)`는 메모리 기반 양방향 비동기 스트림 쌍을 반환합니다.

```rust
#[tokio::test]
async fn echo_codec_roundtrip_in_memory() {
    use futures::{SinkExt, StreamExt};
    use tokio_util::codec::{Framed, LinesCodec};

    let (client_io, server_io) = tokio::io::duplex(1024);

    let server = tokio::spawn(async move {
        let mut framed = Framed::new(server_io, LinesCodec::new());
        if let Some(Ok(line)) = framed.next().await {
            framed.send(format!("ECHO: {line}")).await.unwrap();
        }
    });

    let mut client = Framed::new(client_io, LinesCodec::new());
    client.send("hello".to_string()).await.unwrap();
    let reply = client.next().await.unwrap().unwrap();
    assert_eq!(reply, "ECHO: hello");

    server.await.unwrap();
}
```

---

## 17.5 도구 선택 가이드

| 상황 | 추천 도구 | 이유 |
| :--- | :--- | :--- |
| 프로덕션 요청 흐름 추적 | `tracing` + JSON Layer | `.await` 경계를 넘어 스팬 계층을 유지 |
| 태스크 멈춤, CPU 스파이크 진단 | `tokio-console` | 실시간 Busy/Idle/Scheduled/Polls 확인 |
| 락프리·Atomic·채널 버그 검증 | `loom` | 모든 인터리빙의 결정론적 탐색 |
| 타임아웃·백오프 단위 테스트 | `tokio::test(start_paused = true)` | 빠르고 안정적인 가상 시간 제어 |
| 프로토콜·프레이밍 단위 테스트 | `tokio::io::duplex` | 포트 충돌 없는 인메모리 양방향 테스트 |
| 멀티스레드 메모리 누수·UB 검사 | `Miri` (`cargo +nightly miri test`) | `unsafe` 코드의 정의되지 않은 동작 탐지 |

---

## 요약

- `tracing`을 비동기 함수에 쓸 때는 `_guard = span.enter()`를 `.await` 너머로 유지하지 말고 **`#[instrument]`** 또는 **`.instrument(span)`**을 사용해야 합니다.
- `tokio-console`은 `tokio_unstable`과 `console-subscriber`를 통해 실행 중인 태스크의 기아, 블로킹, Lost Wakeup을 실시간으로 진단합니다.
- `loom`은 `Atomic`과 락 프리미티브를 모의 구현해 가능한 인터리빙을 탐색하므로, 작은 핵심 동시성 단위의 메모리 순서 버그를 확실하게 잡아냅니다.
- `#[tokio::test(start_paused = true)]`와 `tokio::io::duplex`를 결합하면 느리고 불안정한 통합 테스트를 빠르고 결정론적인 단위 테스트로 바꿀 수 있습니다.

## 연습문제

1. **스팬 계측 추가**: 16장의 `handle_connection`과 `run_server`에 `#[instrument]`를 추가하고, 연결별 `peer_addr`와 요청별 프레임 크기가 JSON 로그에 함께 기록되도록 수정하세요.
2. **의도적 블로킹 탐지**: 비동기 태스크 안에서 `std::thread::sleep(Duration::from_millis(500))`을 호출하는 엔드포인트를 만들고, `tokio-console`에서 해당 태스크의 `Busy` 시간과 경고가 어떻게 나타나는지 관찰한 뒤 `tokio::time::sleep`으로 수정해 비교하세요.
3. **Loom으로 `Release`/`Acquire` 검증**: 두 스레드가 `data: UnsafeCell<usize>`(또는 `AtomicUsize`)와 `ready: AtomicBool`로 값을 넘기는 간단한 시나리오를 작성하고, `Ordering::Relaxed`를 썼을 때 Loom이 실패하며 `Release`/`Acquire`로 바꾸면 통과하는 것을 확인하세요.
4. **가상 시간 슬라이딩 테스트**: 16장의 유휴 타임아웃(30초) 로직을 `tokio::io::duplex`와 `#[tokio::test(start_paused = true)]`로 테스트하여, 29초까지는 연결이 살아 있고 31초가 되면 정상 종료되는지 확인하세요.

---

[◀ 이전: 16장. Tokio 기반 네트워크 서버 실전](ch16-Tokio기반네트워크서버실전.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 비동기 채팅과 작업 큐 프로젝트 ▶](ch18-실전비동기채팅과작업큐프로젝트.md)
