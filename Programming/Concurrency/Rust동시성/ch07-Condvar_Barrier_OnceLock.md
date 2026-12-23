# 7장. Condvar, Barrier, OnceLock

[◀ 이전: 6장. 원자적 타입과 Ordering](ch06-원자적타입과Ordering.md) | [📖 목차](00-목차.md) | [다음: 8장. Rayon으로 데이터 병렬성 ▶](ch08-Rayon으로데이터병렬성.md)

---

앞 장들에서 데이터를 안전하게 전달하는 채널(4장), 상태를 보호하는 `Mutex`/`RwLock`(5장), 락 없는 단일 연산인 원자적 타입(6장)을 익혔습니다. 그런데 실무에서는 **"특정 조건이 만족될 때까지 스레드를 효율적으로 재우기"**, **"N개 스레드가 모두 준비될 때까지 대기했다가 동시에 출발하기"**, **"무거운 전역 설정을 딱 한 번만 스레드 안전하게 초기화하기"** 같은 제어 흐름 동기화 도구가 자주 필요합니다.

이 장에서는 Rust 표준 라이브러리의 `Condvar`, `Barrier`, `Once`, `OnceLock`, 그리고 Rust 1.80에서 안정화된 **`LazyLock`**을 예제와 함께 정리합니다.

---

## 7.1 `Condvar`(조건 변수): 조건을 만족할 때까지 대기하기

`Mutex`만으로 "큐에 데이터가 들어올 때까지 대기"를 구현하면 루프 안에서 락을 계속 걸고 푸는 바쁜 대기(Busy-Wait)가 됩니다. `std::sync::Condvar`는 반드시 **`Mutex<T>`와 짝을 이루어** 동작하며, 조건이 만족되지 않았을 때 **① 뮤텍스 락을 해제하고 ② 현재 스레드를 OS 수준에서 재웠다가 ③ 알림(`notify_one` / `notify_all`)이 오면 깨어나 ④ 락을 다시 획득**하는 일련의 동작을 원자적으로 수행합니다.

```mermaid
sequenceDiagram
    participant C as 소비자 스레드
    participant M as Mutex&lt;bool&gt; + Condvar
    participant P as 생산자 스레드
    C->>M: lock() 획득 후 조건 확인 (false)
    C->>M: condvar.wait(guard) → 락 해제 후 대기
    P->>M: lock() 획득 → 상태 true 변경 → 락 해제
    P->>M: notify_one()
    M-->>C: 깨어나서 락 재획득 → while 재검사 (true)
    C->>C: 작업 진행
```

### 반드시 `while` 루프로 조건을 검사하라 (가짜 깨어남)

> [!IMPORTANT]
> **Spurious Wakeup(가짜 깨어남) 대비**
>
> OS 스케줄러의 특성상 아무도 `notify`를 호출하지 않았는데도 `wait()`가 반환될 수 있습니다. 또한 다른 스레드가 먼저 깨어나 상태를 다시 바꿔 놓았을 수도 있습니다. 따라서 `condvar.wait(guard)`는 **항상 `if`가 아닌 `while` 루프**(또는 `wait_while` 메서드) 안에서 호출해야 합니다.

### 예제: `Condvar`로 직접 만든 바운드 작업 큐

```rust
use std::collections::VecDeque;
use std::sync::{Arc, Condvar, Mutex};
use std::thread;

struct BoundedQueue<T> {
    items: Mutex<VecDeque<T>>,
    not_empty: Condvar,
    not_full: Condvar,
    capacity: usize,
}

impl<T> BoundedQueue<T> {
    fn new(capacity: usize) -> Self {
        Self {
            items: Mutex::new(VecDeque::with_capacity(capacity)),
            not_empty: Condvar::new(),
            not_full: Condvar::new(),
            capacity,
        }
    }

    fn push(&self, value: T) {
        let mut queue = self.items.lock().unwrap();
        // 큐가 가득 차 있는 동안 대기 (wait_while이 while 루프를 내장)
        queue = self
            .not_full
            .wait_while(queue, |q| q.len() >= self.capacity)
            .unwrap();
        queue.push_back(value);
        // 대기 중인 소비자 하나를 깨움
        self.not_empty.notify_one();
    }

    fn pop(&self) -> T {
        let mut queue = self.items.lock().unwrap();
        // 큐가 비어 있는 동안 대기
        queue = self.not_empty.wait_while(queue, |q| q.is_empty()).unwrap();
        let value = queue.pop_front().unwrap();
        // 대기 중인 생산자 하나를 깨움
        self.not_full.notify_one();
        value
    }
}

fn main() {
    let queue = Arc::new(BoundedQueue::new(2));

    let q_prod = Arc::clone(&queue);
    let producer = thread::spawn(move || {
        for i in 1..=5 {
            q_prod.push(i);
            println!("[생산] {i}");
        }
    });

    let q_cons = Arc::clone(&queue);
    let consumer = thread::spawn(move || {
        for _ in 1..=5 {
            let item = q_cons.pop();
            println!("  [소비] {item}");
        }
    });

    producer.join().unwrap();
    consumer.join().unwrap();
}
```

실행 결과 예시:

```text
[생산] 1
[생산] 2
  [소비] 1
  [소비] 2
[생산] 3
[생산] 4
  [소비] 3
[생산] 5
  [소비] 4
  [소비] 5
```

### `notify_one` vs `notify_all`

- **`notify_one()`**: 조건을 만족해 대기 중인 스레드 중 **하나만** 깨워도 충분할 때 사용합니다(예: 작업 큐에 아이템 1개 추가). 불필요한 경합(Thundering Herd)을 줄입니다.
- **`notify_all()`**: 상태 변화가 **모든 대기 스레드**에게 영향을 줄 때 사용합니다(예: 전체 종료 플래그 설정, 다수 스레드가 기다리는 초기화 완료 신호).

> [!TIP]
> **`notify` 호출 전에 `MutexGuard`를 드롭하는 것이 유리합니다.**
>
> 락을 잡은 채 `notify_one()`을 호출하면 방금 깨어난 스레드가 곧바로 뮤텍스에서 다시 블로킹됩니다. 가능하면 상태를 수정한 직후 `drop(guard);`로 락을 풀고 나서 알림을 보내세요.

### 타임아웃 대기: `wait_timeout`

영원히 대기하지 않도록 `wait_timeout(guard, duration)`을 사용하면 지정 시간이 지났을 때 `(guard, WaitTimeoutResult)`를 돌려받습니다. `result.timed_out()`이 `true`라면 타임아웃으로 깨어난 것입니다.

---

## 7.2 `Barrier`: 여러 스레드의 단계별 동기화

`std::sync::Barrier`는 지정한 개수(`n`)의 스레드가 모두 `wait()` 지점에 도달할 때까지 먼저 도착한 스레드들을 대기시켰다가, 마지막 `n`번째 스레드가 도착하는 순간 모두를 동시에 출발시킵니다.

```mermaid
flowchart LR
    T1["스레드 1 (1단계)"] --> B["Barrier(3)"]
    T2["스레드 2 (1단계)"] --> B
    T3["스레드 3 (1단계)"] --> B
    B --> T1_2["스레드 1 (2단계)"]
    B --> T2_2["스레드 2 (2단계)"]
    B --> T3_2["스레드 3 (2단계)"]
```

특히 `Barrier::wait()`가 반환하는 `BarrierWaitResult`의 `is_leader()` 메서드는 매 세대(Generation)마다 **정확히 하나의 스레드**에 대해서만 `true`를 반환하므로, 단계 전환 직후의 집계나 로깅을 중복 없이 수행하기 좋습니다.

```rust
use std::sync::{Arc, Barrier};
use std::thread;
use std::time::Duration;

fn main() {
    let worker_count = 3;
    let barrier = Arc::new(Barrier::new(worker_count));
    let mut handles = Vec::new();

    for id in 0..worker_count {
        let b = Arc::clone(&barrier);
        handles.push(thread::spawn(move || {
            println!("[스레드 {id}] 1단계 데이터 로딩 중...");
            thread::sleep(Duration::from_millis((id as u64 + 1) * 40));

            let res = b.wait();
            if res.is_leader() {
                println!("--- 리더(스레드 {id}): 모든 워커 로딩 완료, 2단계 시작! ---");
            }

            println!("[스레드 {id}] 2단계 병렬 계산 수행");
        }));
    }

    for h in handles {
        h.join().unwrap();
    }
}
```

실행 결과 예시:

```text
[스레드 0] 1단계 데이터 로딩 중...
[스레드 1] 1단계 데이터 로딩 중...
[스레드 2] 1단계 데이터 로딩 중...
--- 리더(스레드 2): 모든 워커 로딩 완료, 2단계 시작! ---
[스레드 2] 2단계 병렬 계산 수행
[스레드 0] 2단계 병렬 계산 수행
[스레드 1] 2단계 병렬 계산 수행
```

> [!WARNING]
> **데드락 주의**: `Barrier::new(n)`을 생성했는데 실제로 `wait()`에 도달하는 스레드가 `n - 1`개뿐이라면(예: 한 스레드가 중간에 조기 반환하거나 패닉함), 나머지 모든 스레드는 영원히 멈춰 있게 됩니다.

`Barrier`는 한 번 해제되면 자동으로 다음 세대로 재사용되므로, 다중 라운드 시뮬레이션이나 병렬 테스트의 출발선 맞추기에 매우 유용합니다.

---

## 7.3 일회성 초기화: `Once`, `OnceLock`, `LazyLock`

과거 Rust에서는 전역 변수를 런타임에 한 번만 초기화하려면 `lazy_static`이나 `once_cell` 같은 외부 크레이트가 필수였습니다. 하지만 최신 표준 라이브러리(Rust 1.70 `OnceLock`, **Rust 1.80 `LazyLock`**)는 이 기능을 모두 내장하고 있습니다.

| 타입 | 안정화 버전 | 특징 | 적합한 사용처 |
| :--- | :--- | :--- | :--- |
| **`Once`** | 1.0 | 값 없이 클로저만 딱 한 번 실행 | C FFI 전역 초기화, 로거 1회 등록 |
| **`OnceLock<T>`** | 1.70 | 런타임에 외부 값으로 **한 번만** 채울 수 있는 셀 | `main`에서 인자를 받아 초기화하는 전역 설정 |
| **`LazyLock<T>`** | **1.80** | 첫 역참조(`Deref`) 시 지정한 클로저로 자동 초기화 | 정규표현식 컴파일, 정적 룩업 테이블, 전역 클라이언트 |

### `Once`: 부수 효과(Side Effect) 1회 실행

```rust
use std::sync::Once;
use std::thread;

static INIT_LOGGER: Once = Once::new();

fn ensure_logger() {
    INIT_LOGGER.call_once(|| {
        println!("로거가 정확히 한 번 초기화되었습니다.");
    });
}

fn main() {
    let handles: Vec<_> = (0..4)
        .map(|id| {
            thread::spawn(move || {
                ensure_logger();
                println!("스레드 {id} 작업 시작");
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }
}
```

### `OnceLock<T>`: 외부 인자를 받아 전역 설정 주입하기

`OnceLock<T>`는 `const fn new()`를 제공해 `static` 변수에 바로 선언할 수 있으며, `set(value)`로 단 한 번 값을 저장하고 `get()`으로 `&T`를 얻습니다.

```rust
use std::sync::OnceLock;
use std::thread;

#[derive(Debug)]
struct AppConfig {
    host: String,
    port: u16,
}

static CONFIG: OnceLock<AppConfig> = OnceLock::new();

fn init_config(host: &str, port: u16) -> Result<(), AppConfig> {
    CONFIG.set(AppConfig {
        host: host.to_string(),
        port,
    })
}

fn get_config() -> &'static AppConfig {
    CONFIG.get().expect("CONFIG가 아직 초기화되지 않았습니다")
}

fn main() {
    init_config("127.0.0.1", 8080).expect("최초 초기화 실패");

    // 두 번째 호출은 Err로 안전하게 거부됩니다.
    assert!(init_config("0.0.0.0", 9090).is_err());

    let h = thread::spawn(|| {
        let cfg = get_config();
        println!("워커 스레드에서 읽은 설정: {}:{}", cfg.host, cfg.port);
    });
    h.join().unwrap();
}
```

실행 결과:

```text
워커 스레드에서 읽은 설정: 127.0.0.1:8080
```

여러 스레드가 동시에 초기화 값을 계산하고 그중 먼저 도착한 하나만 저장되게 하려면 `get_or_init(|| ...)`를 사용하세요.

### `LazyLock<T>` (Rust 1.80+): 첫 접근 시 자동 초기화

`LazyLock<T>`는 초기화 로직이 고정되어 있을 때 가장 깔끔한 선택입니다. `Deref<Target = T>`를 구현하므로 마치 일반 정적 변수처럼 바로 사용할 수 있습니다.

```rust
use std::collections::HashMap;
use std::sync::LazyLock;
use std::thread;

static HTTP_STATUS_TEXT: LazyLock<HashMap<u16, &'static str>> = LazyLock::new(|| {
    println!("[초기화] HTTP 상태 코드 맵 생성");
    HashMap::from([
        (200, "OK"),
        (404, "Not Found"),
        (500, "Internal Server Error"),
    ])
});

fn main() {
    println!("main 시작 (아직 LazyLock 초기화 전)");

    let handles: Vec<_> = [200, 404, 500]
        .into_iter()
        .map(|code| {
            thread::spawn(move || {
                let text = HTTP_STATUS_TEXT.get(&code).copied().unwrap_or("Unknown");
                println!("{code} -> {text}");
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }
}
```

실행 결과 예시:

```text
main 시작 (아직 LazyLock 초기화 전)
[초기화] HTTP 상태 코드 맵 생성
200 -> OK
404 -> Not Found
500 -> Internal Server Error
```

---

## 7.4 도구 선택 가이드: 무엇을 언제 쓸까?

Part 2(4~7장)에서 배운 모든 동기화 도구를 상황별로 정리해 봅니다.

| 요구사항 | 권장 도구 |
| :--- | :--- |
| 스레드 간 작업·이벤트 스트림 전달 | `crossbeam-channel` (또는 `std::sync::mpsc`) |
| 단순 공유 상태를 안전하게 읽고 수정 | `Mutex<T>` (`parking_lot::Mutex`) |
| 읽기가 압도적으로 많은 공유 설정/캐시 | `RwLock<T>` |
| 단일 정수·불리언 카운터 또는 락프리 플래그 | `Atomic*` + `Ordering` |
| 특정 조건이 참이 될 때까지 스레드 대기 | `Condvar` + `Mutex<T>` |
| N개 스레드의 단계별 동시 출발선 맞추기 | `Barrier` |
| 부수 효과 1회 실행 | `Once` |
| 런타임 인자를 받아 1회 저장하는 전역 변수 | `OnceLock<T>` |
| 고정 로직으로 첫 접근 시 자동 초기화되는 전역 변수 | `LazyLock<T>` (Rust 1.80+) |

> [!TIP]
> **`Condvar`는 비동기 코드에서 사용하지 마세요.**
>
> `Condvar::wait`는 OS 스레드를 직접 블로킹합니다. Tokio 같은 비동기 런타임에서는 `tokio::sync::Notify`, `tokio::sync::Barrier`, `tokio::sync::OnceCell`을 사용해야 합니다.

---

## 요약

- `Condvar`는 반드시 `Mutex`와 함께 쓰며, 가짜 깨어남(Spurious Wakeup)을 막기 위해 `while` 루프나 `wait_while` 안에서 대기해야 합니다.
- 단일 대기 스레드만 깨우면 되면 `notify_one()`, 전체 상태를 알릴 때는 `notify_all()`을 사용하며 가능하면 락 해제 후 호출합니다.
- `Barrier`는 N개 스레드가 모두 도달할 때까지 기다렸다 동시에 출발시키며, `is_leader()`로 단계별 단일 실행 지점을 지정할 수 있습니다.
- Rust 1.70의 `OnceLock`과 Rust 1.80의 `LazyLock` 덕분에 이제 외부 크레이트 없이도 안전하고 깔끔한 전역 1회 초기화가 가능합니다.

## 연습문제

1. **스레드 안전한 셧다운 래치(Latch)**: `Mutex<usize>`와 `Condvar`를 이용해 초기 카운트가 `0`이 될 때까지 메인 스레드가 대기(`wait()`)하고, 워커 스레드가 종료될 때마다 `count_down()`을 호출해 `0`이 되면 모든 대기자를 깨우는 `CountDownLatch`를 구현하세요.
2. **동시성 부하 테스트 출발선**: `Barrier::new(8)`을 사용해 8개의 워커 스레드가 연결 준비를 마친 뒤 정확히 동시에 공유 `AtomicU64` 카운터를 100,000번씩 증가시키고 소요 시간을 측정하세요.
3. **`OnceLock` 전역 설정 관리자**: 프로그램 시작 시 명령행 인자 또는 환경변수에서 포트 번호를 읽어 `OnceLock<ServerConfig>`에 저장하고, 여러 워커 스레드가 이를 안전하게 참조하는 예제를 작성하세요.
4. **`LazyLock` vs `OnceLock` 리팩터링**: 초기화 로직이 고정된 `HashMap` 룩업 테이블을 `OnceLock`과 `get_or_init`으로 먼저 구현한 뒤, Rust 1.80의 `LazyLock`으로 리팩터링해 코드 간결성을 비교하세요.

---

[◀ 이전: 6장. 원자적 타입과 Ordering](ch06-원자적타입과Ordering.md) | [📖 목차](00-목차.md) | [다음: 8장. Rayon으로 데이터 병렬성 ▶](ch08-Rayon으로데이터병렬성.md)
