# 4장. 메시지 패싱과 채널: mpsc와 Crossbeam

[◀ 이전: 3장. Send와 Sync 트레이트 심화](ch03-Send와Sync트레이트심화.md) | [📖 목차](00-목차.md) | [다음: 5장. 공유 상태: Mutex, RwLock, Arc ▶](ch05-공유상태_Mutex_RwLock_Arc.md)

---

동시성 프로그래밍의 가장 유명한 격언 중 하나는 Go 언어에서 널리 알려진 **"메모리를 공유하여 통신하지 말고, 통신하여 메모리를 공유하라(Do not communicate by sharing memory; instead, share memory by communicating)"**입니다. Rust의 소유권(Ownership) 시스템은 이 철학과 놀라울 정도로 잘 맞습니다. 한 스레드가 데이터를 채널(Channel)로 전송하면, 그 데이터의 소유권이 수신 스레드로 완전히 이동하므로 두 스레드가 동시에 같은 데이터를 수정하는 데이터 레이스가 컴파일 타임에 원천적으로 차단됩니다.

이 장에서는 Rust 표준 라이브러리의 `std::sync::mpsc`와 실무에서 표준처럼 쓰이는 `crossbeam-channel`의 구조, 내부 동작 원리, 성능 차이, 그리고 백프레셔(Backpressure)와 `select!` 기반의 멀티플렉싱 패턴을 깊이 있게 살펴봅니다.

---

## 4.1 메시지 패싱 모델과 Rust 소유권

공유 상태(Shared State) 기반 동시성은 여러 스레드가 하나의 메모리 공간을 `Mutex`나 `RwLock`으로 보호하며 접근합니다. 반면 메시지 패싱(Message Passing)은 스레드 간에 데이터를 직접 복사하거나 소유권을 이전하는 단방향 또는 양방향 파이프라인을 구성합니다.

```mermaid
flowchart LR
    P1["Producer 1"] -->|send(T)| CH["Channel Queue"]
    P2["Producer 2"] -->|send(T)| CH
    CH -->|recv() -> T| C1["Consumer"]
```

Rust에서 채널을 통해 값 `T`를 보낼 때의 핵심 조건은 다음과 같습니다.

- `Sender<T>`가 `Send`이려면 `T: Send`여야 합니다. (`T`의 소유권이 다른 스레드로 안전하게 이동할 수 있어야 하기 때문입니다.)
- `Receiver<T>`가 `Send`이려면 `T: Send`여야 합니다.
- `Rc<T>`처럼 `Send`가 아닌 타입은 채널로 보내려고 하는 순간 컴파일 에러가 발생합니다.

| 구분 | 공유 상태 (`Arc<Mutex<T>>`) | 메시지 패싱 (채널) |
| :--- | :--- | :--- |
| **데이터 흐름** | 여러 스레드가 같은 위치에 접근 | 생산자 → 소비자 단방향 소유권 이동 |
| **주요 장점** | 큰 데이터 구조 제자리 수정에 유리 | 결합도가 낮고 논리 흐름이 명확함 |
| **주요 위험** | 데드락, 락 경합, 포이즈닝 | 큐 무한 적체(OOM), 채널 폐쇄 처리 누락 |
| **적합한 사례** | 캐시, 인메모리 인덱스, 상태 테이블 | 작업 큐, 이벤트 파이프라인, 로그 수집기 |

---

## 4.2 `std::sync::mpsc` 완벽 정리

`mpsc`는 **Multiple Producer, Single Consumer(다중 생산자, 단일 소비자)**의 약자입니다. 여러 스레드가 `Sender`를 복제(`clone()`)해 동시에 메시지를 보낼 수 있지만, `Receiver`는 단 하나만 존재합니다.

### 기본 채널(`channel`)과 동기식 채널(`sync_channel`)

Rust 표준 라이브러리는 두 종류의 채널 생성 함수를 제공합니다.

1. **`mpsc::channel()`**: 버퍼 크기가 제한되지 않는 비동기식(Unbounded) 채널입니다. `send()`는 버퍼가 가득 차서 블로킹되지 않고 즉시 반환됩니다. 단, 소비자가 생산 속도를 따라오지 못하면 메모리가 계속 증가해 OOM(Out of Memory)에 빠질 수 있습니다.
2. **`mpsc::sync_channel(bound)`**: 버퍼 크기가 고정된 동기식(Bounded) 채널입니다. 버퍼가 가득 차면 `send()`는 소비자가 공간을 비울 때까지 현재 스레드를 블로킹합니다. `bound`를 `0`으로 설정하면 생산자와 소비자가 정확히 만날 때까지 대기하는 랑데부(Rendezvous) 채널이 됩니다.

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    for id in 0..3 {
        let tx_clone = tx.clone();
        thread::spawn(move || {
            for seq in 0..2 {
                let msg = format!("worker-{id}: event-{seq}");
                if tx_clone.send(msg).is_err() {
                    // Receiver가 이미 drop된 경우
                    break;
                }
                thread::sleep(Duration::from_millis(30));
            }
        });
    }

    // 원본 tx를 drop하지 않으면 rx 반복문이 영원히 종료되지 않습니다!
    drop(tx);

    for received in rx {
        println!("수신: {received}");
    }
    println!("모든 생산자가 종료되어 채널이 닫혔습니다.");
}
```

실행 결과 예시(스레드 스케줄링에 따라 출력 순서는 달라질 수 있습니다):

```text
수신: worker-0: event-0
수신: worker-1: event-0
수신: worker-2: event-0
수신: worker-0: event-1
수신: worker-2: event-1
수신: worker-1: event-1
모든 생산자가 종료되어 채널이 닫혔습니다.
```

> [!WARNING]
> **가장 흔한 실수: 원본 `Sender`의 `drop` 누락**
>
> `tx`를 복제해 워커 스레드에 넘긴 뒤 메인 스레드에서 원본 `tx`를 `drop(tx)` 하지 않으면, 모든 워커가 종료되어도 살아 있는 `Sender`가 1개 남아 있다고 판단해 `for msg in rx` 루프가 영원히 블로킹(데드락)됩니다.

### `recv`, `try_recv`, `recv_timeout`

`Receiver`는 상황에 맞는 세 가지 수신 메서드를 제공합니다.

- **`recv()`**: 메시지가 올 때까지 스레드를 블로킹합니다. 모든 `Sender`가 드롭되면 `Err(RecvError)`를 반환합니다.
- **`try_recv()`**: 블로킹하지 않고 즉시 반환합니다. 메시지가 없으면 `Err(TryRecvError::Empty)`, 채널이 닫혔으면 `Err(TryRecvError::Disconnected)`를 반환합니다.
- **`recv_timeout(dur)`**: 지정한 시간 동안만 대기하고, 초과하면 `Err(RecvTimeoutError::Timeout)`을 반환합니다.

### 백프레셔(Backpressure)와 `sync_channel`

생산자가 소비자보다 빠르게 데이터를 밀어 넣는 환경에서는 반드시 `sync_channel` 같은 바운드(Bounded) 채널로 백프레셔를 걸어야 합니다.

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    // 버퍼 크기 2: 최대 2개까지만 대기 가능
    let (tx, rx) = mpsc::sync_channel(2);

    let producer = thread::spawn(move || {
        for i in 1..=5 {
            println!("[생산자] {i} 전송 시도...");
            tx.send(i).expect("수신자가 종료되었습니다");
            println!("[생산자] {i} 전송 완료");
        }
    });

    thread::sleep(Duration::from_millis(100));
    for item in rx {
        println!("  [소비자] {item} 처리 시작");
        thread::sleep(Duration::from_millis(80));
    }

    producer.join().unwrap();
}
```

실행 결과 예시:

```text
[생산자] 1 전송 시도...
[생산자] 1 전송 완료
[생산자] 2 전송 시도...
[생산자] 2 전송 완료
[생산자] 3 전송 시도...
  [소비자] 1 처리 시작
[생산자] 3 전송 완료
[생산자] 4 전송 시도...
  [소비자] 2 처리 시작
[생산자] 4 전송 완료
[생산자] 5 전송 시도...
  [소비자] 3 처리 시작
[생산자] 5 전송 완료
  [소비자] 4 처리 시작
  [소비자] 5 처리 시작
```

`3`을 전송하려 할 때 버퍼가 가득 차 있으므로, 소비자가 `1`을 꺼내 갈 때까지 생산자 스레드가 자연스럽게 속도를 늦추는 모습을 확인할 수 있습니다.

### 응답 채널(One-shot Request/Response) 패턴

`mpsc`는 단방향이지만, 메시지 안에 일회용 응답 채널의 `Sender`를 함께 담아 보내면 요청-응답(RPC) 패턴을 쉽게 구현할 수 있습니다.

```rust
use std::sync::mpsc;
use std::thread;

struct Request {
    payload: u64,
    reply_to: mpsc::SyncSender<u64>,
}

fn main() {
    let (req_tx, req_rx) = mpsc::channel::<Request>();

    let server = thread::spawn(move || {
        while let Ok(req) = req_rx.recv() {
            let answer = req.payload * req.payload;
            let _ = req.reply_to.send(answer);
        }
    });

    let (reply_tx, reply_rx) = mpsc::sync_channel(1);
    req_tx
        .send(Request {
            payload: 12,
            reply_to: reply_tx,
        })
        .unwrap();

    println!("응답 결과: {}", reply_rx.recv().unwrap());

    drop(req_tx);
    server.join().unwrap();
}
```

```text
응답 결과: 144
```

---

## 4.3 `std::sync::mpsc`의 한계와 내부 발전

Rust 1.67 이후 `std::sync::mpsc` 내부 구현은 `crossbeam-channel`의 설계를 기반으로 교체되어 과거보다 성능과 안정성이 크게 향상되었습니다. 하지만 API 수준에서는 여전히 다음과 같은 실무적 한계가 있습니다.

1. **단일 소비자(Single Consumer) 전용**: `Receiver<T>`는 `Clone`도 아니고 `Sync`도 아닙니다. 따라서 여러 워커 스레드가 하나의 작업 큐에서 작업을 나눠 가져가는 **MPMC(Multi-Producer, Multi-Consumer)** 패턴을 만들려면 `Arc<Mutex<Receiver<T>>>`로 감싸는 비효율적인 우회가 필요합니다.
2. **`select!` 매크로 부재**: 여러 채널 중 먼저 준비된 채널 하나를 동시에 대기(멀티플렉싱)할 수 없습니다.
3. **`Sender`와 `Receiver`의 타임아웃 전송 부재**: `sync_channel`의 `SyncSender`에는 `send_timeout`이 없습니다(오직 `send`와 `try_send`만 존재).

---

## 4.4 `crossbeam-channel` 심화

`crossbeam-channel`은 위 한계를 모두 해결한 Rust 생태계의 사실상 표준 동기 채널 라이브러리입니다.

`Cargo.toml`에 다음과 같이 의존성을 추가합니다.

```toml
[dependencies]
crossbeam-channel = "0.5"
```

### `std::sync::mpsc`와 `crossbeam-channel` 비교

| 기능 | `std::sync::mpsc` | `crossbeam-channel` |
| :--- | :--- | :--- |
| **패턴 지원** | MPSC 전용 | MPSC, SPMC, **MPMC** 모두 지원 |
| **`Receiver` 복제 및 공유** | 불가 (`!Clone`, `!Sync`) | 가능 (`Clone`, `Sync`) |
| **채널 멀티플렉싱** | 미지원 | `select!` 매크로 지원 |
| **전송 타임아웃** | 미지원 | `send_timeout`, `send_deadline` |
| **특수 채널** | 없음 | `after()`, `tick()`, `never()` |
| **제로 버퍼(랑데부)** | `sync_channel(0)` | `bounded(0)` |
| **내부 알고리즘** | list/array/zero (Crossbeam 유래) | flavor별 최적화(Array, List, Zero, Tick, After) |

> [!TIP]
> **내부 아키텍처의 비밀: Flavor 최적화**
>
> `crossbeam-channel`은 생성 시점에 용량에 따라 서로 다른 내부 자료구조를 선택합니다.
> - `bounded(0)`: 버퍼가 없는 제로(Zero) 채널로, 두 스레드가 락 없이 직접 포인터를 교환합니다.
> - `bounded(n)`: 고정 크기 원형 배열(Array) 큐와 시퀀스 번호 기반 락프리 알고리즘으로 캐시 친화적입니다.
> - `unbounded()`: 청크 단위 연결 리스트(List)로 메모리 재할당 비용을 줄입니다.

### MPMC 워커 풀(Work Queue) 구현

`Receiver`가 `Clone`되므로, 여러 워커 스레드가 별도의 `Mutex` 없이도 하나의 채널에서 경합이 적은 방식으로 작업을 분산 처리할 수 있습니다.

```rust
use crossbeam_channel::bounded;
use std::thread;

fn main() {
    let (tx, rx) = bounded::<usize>(16);

    let mut handles = Vec::new();
    for worker_id in 0..4 {
        let rx_worker = rx.clone();
        handles.push(thread::spawn(move || {
            let mut processed = 0usize;
            while let Ok(job_id) = rx_worker.recv() {
                // 실제 작업 수행 시뮬레이션
                let _ = job_id * job_id;
                processed += 1;
            }
            println!("워커 {worker_id}: 총 {processed}개 작업 완료");
        }));
    }

    for job in 0..20 {
        tx.send(job).unwrap();
    }
    drop(tx); // 모든 워커에게 작업 종료 신호 전달

    for handle in handles {
        handle.join().unwrap();
    }
}
```

실행 결과 예시:

```text
워커 1: 총 6개 작업 완료
워커 0: 총 5개 작업 완료
워커 3: 총 5개 작업 완료
워커 2: 총 4개 작업 완료
```

### `select!` 매크로와 타이머 채널

`crossbeam_channel::select!`는 여러 송수신 연산을 동시에 대기하다가 가장 먼저 준비된 분기를 실행합니다. 또한 `after()`, `tick()` 채널과 조합하면 종료 신호, 주기적 헬스체크, 타임아웃을 매우 깔끔하게 표현할 수 있습니다.

```rust
use crossbeam_channel::{after, select, tick, unbounded};
use std::thread;
use std::time::Duration;

fn main() {
    let (event_tx, event_rx) = unbounded::<String>();
    let (shutdown_tx, shutdown_rx) = bounded_signal();

    let producer = thread::spawn(move || {
        for i in 1..=4 {
            thread::sleep(Duration::from_millis(60));
            let _ = event_tx.send(format!("주문 #{i}"));
        }
        let _ = shutdown_tx.send(());
    });

    let heartbeat = tick(Duration::from_millis(100));
    let deadline = after(Duration::from_secs(1));

    loop {
        select! {
            recv(event_rx) -> msg => match msg {
                Ok(order) => println!("[이벤트] {order} 처리"),
                Err(_) => break,
            },
            recv(heartbeat) -> _ => {
                println!("[헬스체크] 시스템 정상 동작 중");
            },
            recv(shutdown_rx) -> _ => {
                println!("[종료] 정상 종료 신호 수신");
                break;
            },
            recv(deadline) -> _ => {
                println!("[타임아웃] 전체 처리 제한 시간 초과");
                break;
            }
        }
    }

    producer.join().unwrap();
}

fn bounded_signal() -> (crossbeam_channel::Sender<()>, crossbeam_channel::Receiver<()>) {
    crossbeam_channel::bounded(1)
}
```

실행 결과 예시:

```text
[이벤트] 주문 #1 처리
[헬스체크] 시스템 정상 동작 중
[이벤트] 주문 #2 처리
[이벤트] 주문 #3 처리
[헬스체크] 시스템 정상 동작 중
[이벤트] 주문 #4 처리
[종료] 정상 종료 신호 수신
```

### `select!`의 `default` 분기와 논블로킹 폴링 주의점

`select!` 내부에 `default => { ... }`를 추가하면 즉시 준비된 채널이 없을 때 블로킹하지 않고 바로 해당 블록을 실행합니다.

```rust
select! {
    recv(rx) -> msg => println!("메시지: {msg:?}"),
    default => {
        // 준비된 메시지가 없을 때 즉시 실행
    }
}
```

> [!CAUTION]
> **`loop { select! { ..., default => {} } }`는 CPU 100% 바쁜 대기(Busy-Wait)를 유발합니다.**
>
> `default` 분기를 루프 안에서 아무런 대기 없이 돌리면 OS 스케줄러가 스레드를 재우지 못하고 코어 하나를 완전히 소모합니다. 주기적 확인이 필요하다면 `default(Duration::from_millis(10))`처럼 타임아웃을 지정하거나 `tick()` 채널을 사용하세요.

---

## 4.5 실무 설계 패턴과 흔한 함정

### 1. 채널을 통한 그레이스풀 셧다운(Graceful Shutdown)

프로덕션 서비스에서는 작업을 강제 중단하지 않고 **① 신규 작업 수신 중단 → ② 큐에 남은 작업 모두 처리 → ③ 스레드 종료 대기(`join`)** 순서를 지켜야 합니다.

`Sender`를 드롭하면 채널이 닫히지만, `recv()`는 큐에 이미 들어 있던 모든 메시지를 끝까지 반환한 뒤에야 `Err`를 돌려줍니다. 따라서 이 성질 자체가 자연스러운 **드레인(Drain)** 기반 종료를 보장합니다.

### 2. 데드락이 발생하는 채널 안티패턴

`bounded` 채널 두 개가 서로의 응답을 기다리며 가득 차면 메시지 패싱에서도 데드락이 발생합니다.

```mermaid
flowchart LR
    A["스레드 A"] -->|ch1.send() 대기| CH1["ch1 (FULL)"]
    CH1 --> B["스레드 B"]
    B -->|ch2.send() 대기| CH2["ch2 (FULL)"]
    CH2 --> A
```

이를 방지하려면 다음 원칙 중 하나를 적용하세요.

1. 파이프라인을 DAG(방향성 비순환 그래프) 형태로 설계해 순환 의존성을 제거합니다.
2. 양방향 통신이 꼭 필요하면 `try_send`나 `send_timeout`으로 대기 상한을 두고, 실패 시 백오프 또는 드롭 정책을 적용합니다.
3. 응답 채널은 요청마다 일회용 `bounded(1)`로 생성해 요청자가 먼저 수신 대기 상태에 진입하게 만듭니다.

### 3. 큰 데이터를 채널로 보낼 때의 성능 고려사항

`Vec<u8>`이나 `String`은 힙 포인터·길이·용량(24바이트)만 복사되어 채널을 이동하므로 매우 빠릅니다. 하지만 수 킬로바이트짜리 거대한 인라인 배열(`[u8; 8192]`)이나 큰 구조체를 값으로 직접 보내면 `memcpy` 비용이 커질 수 있습니다. 이럴 때는 `Box<LargeStruct>`로 힙에 올려 포인터 크기(8바이트)만 채널로 넘기는 것이 유리합니다.

### 4. 언제 `mpsc`, 언제 `crossbeam-channel`, 언제 `tokio::sync`를 쓸까?

- 외부 의존성을 최소화해야 하는 단순 도구·라이브러리: `std::sync::mpsc`
- OS 스레드 기반의 고성능 MPMC 워커 풀, `select!`, 타임아웃 전송이 필요한 경우: `crossbeam-channel`
- `async/await` 기반 비동기 태스크 간 통신: `tokio::sync::mpsc` / `oneshot` / `broadcast` (12장에서 자세히 다룹니다)

> [!IMPORTANT]
> **비동기(`async`) 컨텍스트에서 동기 채널을 블로킹 호출하지 마세요.**
>
> Tokio 워커 스레드 안에서 `std::sync::mpsc::Receiver::recv()`나 `crossbeam_channel::Receiver::recv()`를 호출하면 OS 스레드 자체가 잠들어 같은 스레드 위의 다른 수백 개 비동기 태스크가 멈춥니다. 비동기 코드에서는 반드시 `tokio::sync` 채널을 사용해야 합니다.

---

## 요약

- 메시지 패싱은 소유권을 채널로 이전하여 데이터 레이스를 컴파일 타임에 방지합니다.
- `std::sync::mpsc`는 `channel()`(언바운드)과 `sync_channel(n)`(바운드)을 제공하며, 원본 `Sender`를 `drop`해야 소비 루프가 종료됩니다.
- 실무에서는 백프레셔 제어가 가능한 바운드 채널을 기본으로 선택해 메모리 폭주를 방지해야 합니다.
- `crossbeam-channel`은 MPMC, `select!`, `send_timeout`, `tick()`/`after()`를 지원하며, 내부적으로 채널 종류별 최적화 자료구조를 사용합니다.
- 채널 순환 참조는 데드락을 유발할 수 있으므로 DAG 구조 설계와 타임아웃/드레인 종료 패턴을 병행해야 합니다.

## 연습문제

1. **멀티 워커 로그 수집기**: 4개의 생산자 스레드가 `crossbeam_channel::bounded(32)` 채널로 구조화된 로그(`struct LogEntry { level, thread_id, message }`)를 전송하고, 1개의 소비자 스레드가 이를 받아 레벨별 카운트를 집계한 뒤 모든 생산자 종료 시 요약을 출력하는 프로그램을 작성하세요.
2. **MPMC 소수 판별 워커 풀**: `2..=100_000` 범위의 정수를 바운드 채널에 넣고, CPU 코어 수만큼의 워커 스레드가 복제된 `Receiver`에서 숫자를 꺼내 소수인지 판별한 뒤 결과 채널로 돌려보내는 프로그램을 구현하세요.
3. **`select!` 기반 타임아웃 감시**: 작업 스레드가 임의의 지연(50ms~400ms) 후 결과를 보내고, 메인 스레드는 `crossbeam_channel::select!`와 `after(Duration::from_millis(200))`를 사용해 200ms 이내에 오지 않는 요청을 타임아웃 처리하는 코드를 작성하세요.
4. **백프레셔 비교 실험**: `unbounded()` 채널과 `bounded(10)` 채널에 생산자는 지연 없이 10,000개의 메시지를 보내고 소비자는 메시지마다 1ms 지연하도록 만든 뒤, 최대 대기 큐 길이(`tx.len()`)와 전체 소요 시간을 비교해 보세요.

---

[◀ 이전: 3장. Send와 Sync 트레이트 심화](ch03-Send와Sync트레이트심화.md) | [📖 목차](00-목차.md) | [다음: 5장. 공유 상태: Mutex, RwLock, Arc ▶](ch05-공유상태_Mutex_RwLock_Arc.md)
