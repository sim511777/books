# 10장. Tokio 런타임 아키텍처

[◀ 이전: 9장. 비동기 Rust와 Future트레이트](ch09-비동기Rust와Future트레이트.md) | [📖 목차](00-목차.md) | [다음: 11장. async/await와 Task 스케줄링 ▶](ch11-async_await와Task스케줄링.md)

---

9장에서 만든 `mini_block_on`은 한 번에 하나의 `Future`만 실행할 수 있고, OS의 비동기 I/O(`epoll`, `kqueue`, `IOCP`)와 연동되지도 않았다. 프로덕션 서비스에서 수만 개의 소켓, 타이머, 시그널, 백그라운드 태스크를 안정적으로 조율하려면 성숙한 비동기 런타임이 필요하다.

**Tokio**는 Rust 비동기 생태계의 사실상 표준 런타임이다. 단순한 `Future` 실행기를 넘어 **작업 훔치기 멀티스레드 스케줄러**, **I/O 드라이버(mio 기반 리액터)**, **계층형 타이머 휠**, **블로킹 스레드 풀**이 유기적으로 결합된 하나의 실행 엔진이다.

---

## 10.1 Tokio 런타임의 전체 구조

Tokio 런타임은 크게 네 개의 서브시스템으로 구성된다.

```mermaid
flowchart TB
    App["사용자 비동기 코드 (async fn / Task)"]

    subgraph RT["Tokio Runtime"]
        Sched["스케줄러 (Scheduler)\nGlobal Queue + Worker Local Queues + LIFO Slot"]
        Reactor["I/O 드라이버 (Reactor)\nmio -> epoll / kqueue / IOCP"]
        Timer["타이머 드라이버\nHierarchical Timing Wheel"]
        Blocking["블로킹 스레드 풀\nspawn_blocking / 파일 I/O"]
    end

    App -->|"tokio::spawn"| Sched
    Sched -->|"poll(cx)"| App
    App -->|"TcpStream, UdpSocket"| Reactor
    App -->|"sleep, timeout"| Timer
    App -->|"spawn_blocking, tokio::fs"| Blocking
    Reactor -->|"waker.wake()"| Sched
    Timer -->|"waker.wake()"| Sched
    Blocking -->|"완료 통지"| Sched
```

| 서브시스템 | 역할 |
| --- | --- |
| **스케줄러** | 준비(ready) 상태인 태스크를 워커 스레드에 배분하고 `poll` 호출 |
| **I/O 드라이버 (리액터)** | OS 이벤트 루프(`epoll`/`kqueue`/`IOCP`)로 수만 개 소켓 감시 후 준비 시 `Waker` 깨움 |
| **타이머 드라이버** | 계층형 타이머 휠(hashed timing wheel)로 O(1) 근사 비용의 `sleep`/`timeout` 관리 |
| **블로킹 스레드 풀** | 비동기 OS API가 약한 파일 I/O(`tokio::fs`)와 CPU/블로킹 작업을 별도 스레드로 격리 |

`Cargo.toml` 설정 예시:

```toml
[dependencies]
tokio = { version = "1.40", features = ["full"] }
```

> [!TIP]
> 라이브러리나 바이너리 크기를 줄이고 컴파일 시간을 최적화하려면 프로덕션에서는 `full` 대신 필요한 피처(`rt-multi-thread`, `macros`, `net`, `time`, `sync`, `io-util`, `signal` 등)만 선택해 활성화하는 것이 좋다.

---

## 10.2 Multi-Thread vs Current-Thread 런타임

Tokio는 두 가지 핵심 런타임 플레이버(flavor)를 제공한다.

### 1. Multi-Thread 런타임 (기본값)

`#[tokio::main]`은 기본적으로 `flavor = "multi_thread"`를 사용한다. 논리 CPU 코어 수만큼 워커 스레드를 띄우고 작업 훔치기 스케줄러로 태스크를 분산한다.

```rust
#[tokio::main]
async fn main() {
    let workers = tokio::runtime::Handle::current()
        .metrics()
        .num_workers();
    println!("활성 워커 스레드 수: {workers}");
}
```

### 2. Current-Thread 런타임

모든 비동기 태스크가 **단일 스레드**에서만 실행된다. `Send`가 필요 없는 `tokio::task::LocalSet`을 쓸 때, 워커 간 동기화 비용을 없애고 싶을 때, CLI 도구나 단위 테스트에서 유용하다.

```rust
#[tokio::main(flavor = "current_thread")]
async fn main() {
    println!("단일 스레드 런타임 실행 중");
}
```

| 비교 항목 | `multi_thread` | `current_thread` |
| --- | --- | --- |
| 워커 스레드 수 | 기본 코어 수 (조정 가능) | 1개 |
| `tokio::spawn` 요구사항 | `Send + 'static` | `Send + 'static` (단, `LocalSet`은 `!Send` 허용) |
| 멀티코어 활용 | 가능 (작업 훔치기) | 불가 (단일 코어 내 동시성) |
| 컨텍스트 스위칭/원자 연산 | 스레드 간 동기화 비용 존재 | 매우 낮음 |
| 적합한 워크로드 | 일반 웹/RPC 서버, 고처리량 백엔드 | CLI, 테스트, thread-per-core 설계 |

---

## 10.3 `Builder`로 런타임 세밀하게 제어하기

`#[tokio::main]` 매크로는 실제로 `tokio::runtime::Builder`를 감싼 편리한 껍데기일 뿐이다. 실무에서는 스레드 수, 이름, 스택 크기, 종료 훅 등을 직접 설정해야 하는 경우가 많다.

```rust
use std::time::Duration;
use tokio::runtime::Builder;

fn main() -> std::io::Result<()> {
    let runtime = Builder::new_multi_thread()
        .worker_threads(4)
        .max_blocking_threads(64)
        .thread_name("app-worker")
        .thread_stack_size(3 * 1024 * 1024)
        .enable_all()
        .build()?;

    runtime.block_on(async {
        println!("커스텀 Tokio 런타임 시작");
        tokio::time::sleep(Duration::from_millis(50)).await;
    });

    // 남은 백그라운드 작업이 최대 2초 안에 끝나길 대기하며 안전 종료
    runtime.shutdown_timeout(Duration::from_secs(2));
    Ok(())
}
```

> [!WARNING]
> **이미 실행 중인 런타임 안에서 `runtime.block_on()`을 호출하면 패닉이 발생한다.**
> `Cannot start a runtime from within a runtime` 오류는 대부분 비동기 함수 내부에서 동기 래퍼 함수가 자체적으로 `Builder::new_current_thread().build().block_on(...)`을 호출할 때 발생한다. 라이브러리 코드는 런타임을 직접 만들지 말고 `async fn`으로 노출해야 한다.

---

## 10.4 워커 로컬 큐, LIFO 슬롯, 그리고 글로벌 큐

Tokio의 멀티스레드 스케줄러는 지연 시간(latency)과 처리량(throughput)을 모두 잡기 위해 3계층 큐 구조를 사용한다.

1. **LIFO 슬롯(각 워커당 1칸)**: 방금 현재 태스크가 깨운(wake) 태스크 하나를 락 없이 즉시 저장한다. 메시지 파이프라인(예: 채널 송신 → 수신 태스크)에서 캐시 적중률을 극대화한다. 단, 기아(starvation)를 막기 위해 연속 실행 횟수 제한(기본 3회)이 있다.
2. **로컬 고정 크기 큐(256칸)**: 각 워커 전용 락프리 링 버퍼다. 가득 차면 절반을 글로벌 큐로 넘긴다.
3. **글로벌 주입 큐(Global Queue)**: 런타임 외부 스레드에서 `spawn`하거나 로컬 큐가 넘친 태스크가 모인다. 각 워커는 일정 주기(기본 61틱마다)로 글로벌 큐를 확인해 외부 태스크가 굶주리지 않게 보장한다.

### 리액터는 별도 스레드가 아니다

많은 입문자가 "epoll을 돌리는 별도의 리액터 스레드가 있다"고 오해한다. 실제로 Tokio는 **유휴 상태가 된 워커 스레드 중 하나가 I/O 드라이버 락을 잡고 `epoll_wait`(또는 `kqueue`/`IOCP`)로 잠드는 방식**을 쓴다. 새 I/O 이벤트나 타이머 만료가 발생하면 깨어난 워커가 해당 태스크를 로컬 큐나 글로벌 큐에 넣고 즉시 실행한다.

이 구조 덕분에 불필요한 스레드 홉(hop)이 줄어든다.

---

## 10.5 협력적 스케줄링과 Budget(작업 예산)

Tokio는 선점형(preemptive) 스케줄러가 아니라 **협력적(cooperative) 스케줄러**다. 태스크가 `.await`에서 `Poll::Pending`을 반환해야만 워커 스레드가 다른 태스크를 실행할 수 있다.

문제는 **항상 즉시 `Poll::Ready`를 반환하는 루프**다. 예를 들어 수신 버퍼에 데이터가 가득 차 있는 소켓이나 항상 준비된 채널에서 무한 루프를 돌며 읽으면, `.await` 문법이 있어도 실제로는 한 번도 양보(yield)하지 않아 같은 워커의 다른 태스크(특히 타이머와 네트워크 I/O)가 굶주린다.

이를 완화하기 위해 Tokio 0.2.14+부터 **cooperative budget(태스크당 기본 128회 폴링 예산)**을 도입했다.

- Tokio의 기본 리소스(`TcpStream`, `mpsc`, `time::sleep` 등)는 `poll`할 때마다 현재 태스크의 예산을 1씩 차감한다.
- 예산이 0이 되면 데이터가 준비되어 있어도 의도적으로 `Poll::Pending`을 반환하고 스스로를 다시 깨워 워커를 다른 태스크에 양보한다.
- 사용자가 순수 계산 루프를 오래 돌릴 때는 `tokio::task::yield_now().await`를 명시적으로 호출해 양보할 수 있다.

```rust
use tokio::task;

async fn heavy_cooperative_loop(iterations: usize) -> usize {
    let mut acc = 0;
    for i in 0..iterations {
        acc += i;
        if i % 10_000 == 0 && i > 0 {
            // 다른 태스크에 실행 기회를 명시적으로 양보
            task::yield_now().await;
        }
    }
    acc
}
```

> [!IMPORTANT]
> **budget은 I/O 없는 순수 CPU 블로킹을 막아주지 못한다.**
> `.await`가 전혀 없는 긴 계산이나 `std::thread::sleep`은 Tokio가 끼어들 수 없다. 이런 작업은 반드시 `tokio::task::spawn_blocking` 또는 전용 스레드 풀(Rayon)로 보내야 한다.

---

## 10.6 Gracefully Shutting Down & `Handle`

실무 서비스는 `Ctrl+C`(SIGINT)나 `SIGTERM`을 받았을 때 현재 처리 중인 요청을 마무리하고 깔끔하게 종료해야 한다. `tokio::runtime::Handle`은 런타임 소유권을 옮기지 않고도 외부 스레드에서 태스크를 주입하거나 메트릭을 읽게 해준다.

```rust
use tokio::runtime::Handle;

async fn inspect_runtime() {
    let handle = Handle::current();
    let metrics = handle.metrics();
    println!(
        "워커: {}, 현재 살아있는 태스크: {}",
        metrics.num_workers(),
        metrics.num_alive_tasks(),
    );
}

#[tokio::main]
async fn main() {
    inspect_runtime().await;
}
```

---

## 요약

- Tokio 런타임은 **스케줄러, I/O 드라이버(리액터), 계층형 타이머 휠, 블로킹 스레드 풀**의 4개 서브시스템으로 구성된다.
- 서버 워크로드에는 작업 훔치기 기반 `multi_thread`, 테스트·CLI·단일 스레드 모델에는 `current_thread` 런타임을 선택한다.
- `tokio::runtime::Builder`로 워커 수, 블로킹 스레드 상한, 스레드 이름, 스택 크기를 운영 환경에 맞게 제어한다.
- 3계층 큐(LIFO 슬롯, 로컬 링 버퍼, 글로벌 큐)와 협력적 Budget 덕분에 높은 처리량과 공정한 지연 시간을 동시에 달성한다.
- 런타임 내부에서 `block_on()`을 중첩 호출하거나 워커 스레드를 블로킹하는 패턴은 반드시 피해야 한다.

## 연습문제

1. **런타임 설정 비교**: `Builder::new_multi_thread().worker_threads(2)`와 `Builder::new_current_thread()`에서 각각 8개의 `tokio::spawn` 태스크를 실행하고, 각 태스크 내부의 `std::thread::current().id()`를 출력해 스레드 배치를 비교해 보라.
2. **cooperative budget 관찰**: `tokio::sync::mpsc::channel(1024)`에 10,000개의 메시지를 미리 채워 두고 두 개의 수신 태스크가 동시에 읽도록 작성한 뒤, `tokio::task::unconstrained`를 씌웠을 때와 안 씌웠을 때 실행 순서를 비교해 보라.
3. **안전한 종료 구현**: `tokio::signal::ctrl_c().await`를 대기하다가 종료 신호가 오면 `tokio::time::sleep`으로 1초간 정리 작업을 수행하고 종료하는 최소 서버 골격을 작성하라.

---

[◀ 이전: 9장. 비동기 Rust와 Future트레이트](ch09-비동기Rust와Future트레이트.md) | [📖 목차](00-목차.md) | [다음: 11장. async/await와 Task 스케줄링 ▶](ch11-async_await와Task스케줄링.md)
