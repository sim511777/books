# 12장. Tokio 채널과 select!, 타이머

[◀ 이전: 11장. async/await와 Task 스케줄링](ch11-async_await와Task스케줄링.md) | [📖 목차](00-목차.md) | [다음: 13장. Pin과 Unpin: 자기 참조 구조체 ▶](ch13-Pin과Unpin_자기참조구조체.md)

비동기 태스크가 서로 독립적으로만 동작하는 시스템은 드뭅니다. 실제 서버 애플리케이션에서는 수많은 태스크가 데이터를 주고받고, 가장 먼저 도착하는 이벤트에 반응하며, 일정 시간이 지나면 타임아웃을 처리해야 합니다. 동기 코드에서 `std::sync::mpsc`나 `thread::sleep`을 사용했다면, 비동기 코드에서는 절대 블로킹하지 않고 런타임에 제어권을 양보하는 Tokio 전용 프리미티브를 사용해야 합니다.

이 장에서는 Tokio가 제공하는 네 가지 핵심 채널(`mpsc`, `oneshot`, `broadcast`, `watch`), 여러 비동기 연산을 동시에 경합시키는 `tokio::select!` 매크로, 그리고 계층형 타이밍 휠(hierarchical timing wheel) 기반의 `tokio::time` 타이머 도구를 실무 관점에서 깊이 살펴봅니다.

---

## 12.1 Tokio의 네 가지 채널 비교

Tokio의 `tokio::sync` 모듈은 용도에 따라 정확히 분리된 네 가지 채널을 제공합니다. 하나의 채널로 모든 문제를 해결하려 하기보다, 생산자-소비자 카디널리티(cardinality)와 메모리 보관 정책에 따라 올바른 채널을 선택하는 것이 중요합니다.

| 채널 | 패턴 (생산자:소비자) | 용량 정책 | 핵심 용도 |
| :--- | :--- | :--- | :--- |
| `mpsc` | 다중:단일 (N:1) | 유계(bounded) / 무계(unbounded) | 작업 큐, 액터 메일박스, 로그 수집 |
| `oneshot` | 단일:단일 (1:1) | 정확히 1개 메시지 | 요청-응답(RPC) 결과 회신, 태스크 완료 통지 |
| `broadcast` | 다중:다중 (N:M) | 고정 링 버퍼 (느린 수신자 lag 발생) | Pub/Sub 이벤트 버스, 채팅방 메시지 팬아웃 |
| `watch` | 단일:다중 (1:M) | 최신 값 1개만 유지 | 동적 설정 배포, Graceful Shutdown 신호 전파 |

> [!TIP]
> 실무에서는 **채널을 중첩해 조합하는 패턴**을 자주 사용합니다. 예를 들어 `mpsc` 채널로 명령을 보내면서 각 명령 구조체 안에 `oneshot::Sender<Response>`를 함께 담아 보내면, 액터(Actor) 패턴의 비동기 요청-응답을 락 없이 구현할 수 있습니다.

---

## 12.2 `mpsc`와 `oneshot`: 액터 패턴의 핵심

`tokio::sync::mpsc`는 여러 태스크가 하나의 수신 태스크로 메시지를 보낼 때 사용합니다. 반드시 **유계 채널(`mpsc::channel(capacity)`)**을 기본값으로 삼아야 합니다. 무계 채널(`unbounded_channel`)은 소비자가 느려질 때 메모리가 무한히 증가해 OOM(Out of Memory)을 유발할 수 있습니다.

다음 예제는 인메모리 키-값 저장소를 단일 태스크(액터)로 감싸고, `mpsc`로 요청을 받으며 `oneshot`으로 응답을 돌려주는 구조입니다.

```rust
use std::collections::HashMap;
use tokio::sync::{mpsc, oneshot};

#[derive(Debug)]
enum Command {
    Get {
        key: String,
        resp: oneshot::Sender<Option<String>>,
    },
    Set {
        key: String,
        val: String,
        resp: oneshot::Sender<()>,
    },
}

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel::<Command>(32);

    // 상태를 독점 소유하는 매니저 태스크 (Mutex 불필요)
    let manager = tokio::spawn(async move {
        let mut store: HashMap<String, String> = HashMap::new();

        while let Some(cmd) = rx.recv().await {
            match cmd {
                Command::Get { key, resp } => {
                    let value = store.get(&key).cloned();
                    // 수신자가 이미 드롭되었더라도 패닉하지 않고 무시
                    let _ = resp.send(value);
                }
                Command::Set { key, val, resp } => {
                    store.insert(key, val);
                    let _ = resp.send(());
                }
            }
        }
        println!("모든 송신자가 드롭되어 매니저 태스크를 종료합니다.");
    });

    // 쓰기 요청 태스크
    let tx_set = tx.clone();
    let writer = tokio::spawn(async move {
        let (resp_tx, resp_rx) = oneshot::channel();
        tx_set
            .send(Command::Set {
                key: "lang".into(),
                val: "Rust".into(),
                resp: resp_tx,
            })
            .await
            .expect("매니저가 종료됨");
        resp_rx.await.expect("응답 채널 닫힘");
    });

    writer.await.unwrap();

    // 읽기 요청
    let (resp_tx, resp_rx) = oneshot::channel();
    tx.send(Command::Get {
        key: "lang".into(),
        resp: resp_tx,
    })
    .await
    .unwrap();

    println!("조회 결과: {:?}", resp_rx.await.unwrap());

    // 마지막 송신자를 드롭해야 매니저의 while let 루프가 종료됨
    drop(tx);
    manager.await.unwrap();
}
```

실행 결과는 다음과 같습니다.

```text
조회 결과: Some("Rust")
모든 송신자가 드롭되어 매니저 태스크를 종료합니다.
```

> [!WARNING]
> `tx`를 드롭하지 않은 채 `manager.await`를 호출하면 **교착 상태(deadlock)**에 빠집니다. `rx.recv().await`는 모든 `Sender`가 드롭될 때까지 `None`을 반환하지 않기 때문입니다.

### `try_send`와 `send_timeout`, `permit` API

`mpsc::Sender`는 상황에 맞는 전송 전략을 제공합니다.

- `tx.send(msg).await`: 버퍼에 빈 공간이 생길 때까지 대기합니다(자연스러운 백프레셔).
- `tx.try_send(msg)`: 즉시 실패(`TrySendError::Full` 또는 `Closed`)를 반환하므로 드롭 허용 메트릭/로그에 유용합니다.
- `tx.reserve().await`: 메시지를 실제로 생성하기 전에 먼저 버퍼 슬롯(`Permit`)을 예약합니다. `permit.send(msg)`는 실패할 수 없으며, `select!` 분기에서 취소 안전성을 확보할 때 핵심적인 역할을 합니다(15장에서 자세히 다룹니다).

---

## 12.3 `broadcast`와 `watch`: 다중 소비자 통신

### `broadcast`: 고정 크기 링 버퍼 팬아웃

`broadcast`는 한 번 전송된 메시지를 모든 활성 `Receiver`가 각각 독립적으로 수신합니다. 내부적으로 고정 크기의 링 버퍼를 사용하므로, 어떤 수신자가 메시지를 제때 소비하지 못해 한 바퀴 추월당하면 `RecvError::Lagged(n)` 에러가 반환됩니다.

```rust
use tokio::sync::broadcast;
use tokio::sync::broadcast::error::RecvError;

#[tokio::main]
async fn main() {
    let (tx, _rx) = broadcast::channel::<u32>(4);
    let mut rx_fast = tx.subscribe();
    let mut rx_slow = tx.subscribe();

    for i in 1..=7 {
        // 수신자가 모두 드롭되었을 때만 Err 반환
        let _ = tx.send(i);
    }

    // 빠른 소비자는 최근 4개(4, 5, 6, 7)만 남아 있고 3개를 놓쳤음을 통지받음
    loop {
        match rx_fast.try_recv() {
            Ok(v) => println!("[fast] 수신: {v}"),
            Err(RecvError::Lagged(skipped)) => {
                println!("[fast] 지연 발생: {skipped}개 메시지 건너뜀");
            }
            Err(_) => break,
        }
    }

    // rx_slow도 독립적인 커서를 가지므로 동일하게 Lagged를 처리 가능
    match rx_slow.recv().await {
        Ok(v) => println!("[slow] 수신: {v}"),
        Err(RecvError::Lagged(n)) => println!("[slow] {n}개 누락 후 최신 위치로 이동"),
        Err(RecvError::Closed) => println!("[slow] 채널 닫힘"),
    }
}
```

### `watch`: 최신 상태 공유와 종료 신호

`watch` 채널은 중간 이력이 중요하지 않고 **가장 최신 상태 하나**만 중요할 때 최적입니다. 예를 들어 런타임 설정 리로드, 헬스 체크 상태, Graceful Shutdown 신호 전파에 널리 쓰입니다.

```rust
use tokio::sync::watch;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let (shutdown_tx, shutdown_rx) = watch::channel(false);

    let mut worker_rx = shutdown_rx.clone();
    let worker = tokio::spawn(async move {
        loop {
            tokio::select! {
                _ = worker_rx.changed() => {
                    if *worker_rx.borrow_and_update() {
                        println!("워커: 종료 신호 수신, 정리 후 종료합니다.");
                        break;
                    }
                }
                _ = sleep(Duration::from_millis(200)) => {
                    println!("워커: 주기 작업 수행 중...");
                }
            }
        }
    });

    sleep(Duration::from_millis(550)).await;
    let _ = shutdown_tx.send(true);
    worker.await.unwrap();
}
```

> [!NOTE]
> `watch::Receiver::changed().await`는 마지막으로 확인(`borrow_and_update()` 또는 이전 `changed()` 완료)한 시점 이후 값이 바뀌었을 때 깨어납니다. `borrow()`만 호출하면 내부 버전 번호가 갱신되지 않으므로 주의해야 합니다.

---

## 12.4 `tokio::select!` 동작 원리와 공정성

`tokio::select!`는 **동일한 태스크 안에서** 여러 Future를 동시에 폴링(poll)하다가 가장 먼저 완료되는 분기 하나를 실행하고, 나머지 분기들은 즉시 **드롭(drop)**합니다.

```mermaid
flowchart TD
    S["select! 진입"] --> P1["분기 1: rx.recv() poll"]
    S --> P2["분기 2: sleep.as_mut() poll"]
    S --> P3["분기 3: signal.changed() poll"]
    P1 -->|"Ready(msg)"| H1["분기 1 본문 실행\n(분기 2, 3 즉시 Drop)"]
    P2 -->|"Pending"| W["런타임 대기 (Task Park)"]
    P3 -->|"Pending"| W
```

### 의사 난수 순서와 `biased;`

기본적으로 `select!`는 특정 분기가 계속 준비(Ready) 상태일 때 다른 분기가 굶주리는(starvation) 현상을 막기 위해 **매 폴링마다 분기 확인 순서를 무작위로 섞습니다**.

반면 종료 신호나 우선순위가 높은 제어 채널을 항상 먼저 확인해야 한다면 `biased;` 옵션을 붙입니다.

```rust
use tokio::sync::mpsc;

async fn process_loop(
    mut ctrl_rx: mpsc::Receiver<&'static str>,
    mut data_rx: mpsc::Receiver<u64>,
) {
    loop {
        tokio::select! {
            biased; // 위에서 아래 순서대로 폴링

            Some(cmd) = ctrl_rx.recv() => {
                println!("제어 명령 우선 처리: {cmd}");
                if cmd == "stop" {
                    break;
                }
            }
            Some(item) = data_rx.recv() => {
                println!("데이터 처리: {item}");
            }
            else => break,
        }
    }
}
```

### 루프 안에서 Future 재사용과 조건부 분기(`if`)

`select!`를 `loop` 안에서 사용할 때 흔히 하는 실수는 `tokio::time::sleep(...)`을 루프 안쪽 분기에 매번 새로 작성하는 것입니다. 그러면 다른 분기가 완료될 때마다 타이머가 계속 초기화되어 영영 만료되지 않습니다.

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, Duration};

async fn batch_or_timeout(mut rx: mpsc::Receiver<u32>) {
    let mut buffer = Vec::with_capacity(10);
    let timer = sleep(Duration::from_secs(2));
    tokio::pin!(timer);

    loop {
        tokio::select! {
            msg = rx.recv(), if buffer.len() < 10 => {
                match msg {
                    Some(v) => buffer.push(v),
                    None => break,
                }
            }
            _ = &mut timer => {
                if !buffer.is_empty() {
                    println!("타임아웃 플러시: {:?}", buffer);
                    buffer.clear();
                }
                // 기존 Sleep 인스턴스를 재설정 (새 할당 없음)
                timer.as_mut().reset(tokio::time::Instant::now() + Duration::from_secs(2));
            }
        }
    }
}
```

위 코드에서 눈여겨볼 점은 두 가지입니다.
1. `tokio::pin!(timer)`로 `Sleep` Future를 스택에 고정하고, `&mut timer`로 참조해 매 반복마다 타이머가 초기화되지 않도록 유지했습니다.
2. `if buffer.len() < 10` 가드 조건을 사용해 버퍼가 가득 찼을 때는 `rx.recv()` 분기를 아예 비활성화했습니다.

---

## 12.5 Tokio 타이머: `sleep`, `timeout`, `interval`

Tokio의 타이머는 **계층형 타이밍 휠(Hierarchical Timing Wheel)** 자료구조를 사용해 수십만 개의 타이머를 O(1)에 가까운 비용으로 등록·취소·만료 처리합니다.

### `tokio::time::timeout`

외부 I/O나 RPC 호출에 상한 시간을 둘 때 가장 직관적인 도구입니다.

```rust
use tokio::time::{sleep, timeout, Duration};

#[tokio::main]
async fn main() {
    let slow_task = async {
        sleep(Duration::from_secs(2)).await;
        "완료"
    };

    match timeout(Duration::from_millis(300), slow_task).await {
        Ok(res) => println!("결과: {res}"),
        Err(_elapsed) => println!("요청 시간 초과(300ms)"),
    }
}
```

### `tokio::time::interval`과 `MissedTickBehavior`

주기적인 작업에는 `sleep`을 루프에 넣는 것보다 `interval`을 사용해야 드리프트(시간 누적 오차)를 방지할 수 있습니다. 작업이 한 주기보다 오래 걸렸을 때의 동작은 `MissedTickBehavior`로 제어합니다.

| 정책 | 동작 방식 | 적합한 경우 |
| :--- | :--- | :--- |
| `Burst` (기본값) | 놓친 틱을 가능한 한 빠르게 연속 실행 | 누적 카운터/정산이 정확히 N회 실행돼야 할 때 |
| `Delay` | 마지막 완료 시점부터 새 주기를 다시 계산 | 폴링 간 최소 휴식 시간을 보장하고 싶을 때 |
| `Skip` | 놓친 틱은 건너뛰고 원래 시간표의 다음 틱 대기 | 주기적 메트릭 스냅샷, 하트비트 전송 |

```rust
use tokio::time::{interval, Duration, MissedTickBehavior};

#[tokio::main]
async fn main() {
    let mut ticker = interval(Duration::from_millis(100));
    ticker.set_missed_tick_behavior(MissedTickBehavior::Skip);

    // 첫 번째 tick()은 즉시 완료되므로 주의!
    ticker.tick().await;
    for i in 1..=3 {
        ticker.tick().await;
        println!("하트비트 #{i}");
    }
}
```

> [!IMPORTANT]
> `interval`의 **첫 번째 `tick().await`는 기다리지 않고 즉시 완료**됩니다. 즉시 실행을 원하지 않으면 `interval_at(Instant::now() + period, period)`를 사용하거나 첫 틱을 소비하세요.

---

## 12.6 실전 패턴과 흔한 함정

1. **`select!`는 병렬(parallel) 실행이 아닙니다**: `select!`의 모든 분기는 같은 태스크에서 순차적으로 폴링됩니다. 어느 한 분기의 본문 블록(`=> { ... }`)에서 오래 걸리는 동기 연산을 수행하면 다른 분기들의 응답성도 함께 떨어집니다.
2. **참조로 폴링할 때는 `Pin`이 필요합니다**: `select!`에서 Future를 재사용하려면 `tokio::pin!(fut)`로 고정한 뒤 `&mut fut`를 넘겨야 합니다. 왜 고정(`Pin`)이 필요한지는 13장에서 본격적으로 다룹니다.
3. **종료 시 채널 잔여 데이터 처리**: `ctrl_rx`나 종료 신호와 함께 `data_rx`를 사용할 때, `select!`가 종료 분기를 선택하면 아직 버퍼에 남아 있는 데이터 메시지를 버리게 됩니다. 데이터 유실이 허용되지 않는다면 `rx.close()`로 신규 입력만 막고 `while let Some(msg) = rx.recv().await`로 드레인(drain)하는 절차를 두세요.
4. **가상 시간 테스트**: 타이머 로직을 단위 테스트할 때 실제 `sleep`을 기다릴 필요는 없습니다. `#[tokio::test(start_paused = true)]`와 `tokio::time::advance(Duration::from_secs(60)).await`를 사용하면 수 시간짜리 타임아웃 테스트도 밀리초 안에 끝납니다.

---

## 요약

- `mpsc`는 N:1 작업 큐(유계 권장), `oneshot`은 1:1 요청-응답, `broadcast`는 링 버퍼 기반 N:M 팬아웃(느린 소비자 `Lagged` 발생), `watch`는 최신 값 하나만 유지하는 1:M 상태 전파 채널입니다.
- `tokio::select!`는 단일 태스크 내에서 여러 Future를 경합시키고 먼저 끝난 분기 외에는 즉시 드롭합니다. 기본은 무작위 순서로 공정성을 유지하며, 우선순위가 필요할 때 `biased;`를 사용합니다.
- 루프에서 타이머를 재사용하려면 `tokio::pin!`과 `reset()`을 활용하고, 주기 작업은 `interval`과 `MissedTickBehavior`로 제어합니다.

---

## 연습문제

1. **액터 타임아웃 확장**: 본문의 `Command` 액터 예제에서 `Command::Set` 처리 시 의도적으로 500ms 지연을 추가하고, 클라이언트 측에서 `tokio::time::timeout(Duration::from_millis(200), ...)`으로 타임아웃을 처리해 보세요. 타임아웃이 발생한 뒤에도 액터가 정상 동작하는지 확인합니다.
2. **드레인 가능한 Graceful Shutdown**: `mpsc::channel(16)`으로 10개의 작업을 보낸 뒤 `watch` 채널로 종료 신호를 보낼 때, 이미 채널에 들어온 작업은 모두 마치고 종료하도록 `rx.close()` 기반의 드레인 루프를 작성해 보세요.
3. **가상 시간 테스트 작성**: 30초 동안 메시지가 오지 않으면 `"idle"`을 반환하는 함수를 구현하고, `#[tokio::test(start_paused = true)]`를 사용해 실제 대기 없이 1초 이내에 통과하는 테스트를 작성하세요.
4. **`biased;` 기아(starvation) 실험**: 항상 즉시 준비되는 `ready()` 분기와 가끔 도착하는 `mpsc` 수신 분기를 `select!`에 넣고, `biased;` 유무에 따라 두 번째 분기가 실행되는 빈도를 비교해 보세요.

[◀ 이전: 11장. async/await와 Task 스케줄링](ch11-async_await와Task스케줄링.md) | [📖 목차](00-목차.md) | [다음: 13장. Pin과 Unpin: 자기 참조 구조체 ▶](ch13-Pin과Unpin_자기참조구조체.md)
