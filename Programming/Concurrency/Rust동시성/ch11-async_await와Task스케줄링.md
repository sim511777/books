# 11장. async/await와 Task 스케줄링

[◀ 이전: 10장. Tokio 런타임 아키텍처](ch10-Tokio런타임아키텍처.md) | [📖 목차](00-목차.md) | [다음: 12장. Tokio 채널과 select, 타이머 ▶](ch12-Tokio채널과select_타이머.md)

---

9장과 10장에서 `Future`가 어떻게 동작하고 Tokio 런타임이 내부적으로 어떤 구조를 갖는지 살펴보았다. 이제 실무 코드에서 매일 마주치는 **`async`/`await` 조합, `tokio::spawn`, `JoinHandle`, `JoinSet`, `LocalSet`**을 중심으로 동시성 태스크를 안전하고 예측 가능하게 스케줄링하는 방법을 익힌다.

특히 초보자들이 가장 많이 겪는 **"태스크가 왜 병렬로 안 돌지?"**, **"`Send` 바운드 에러를 어떻게 풀지?"**, **"자식 태스크가 패닉 나거나 고아(orphan)가 되면 어떻게 되지?"** 같은 실전 문제를 명확히 해결한다.

---

## 11.1 직렬 `.await`, 단일 태스크 동시성 `join!`, 멀티태스크 `spawn`

세 가지 실행 패턴의 차이를 정확히 구분해야 한다.

```rust
use std::time::{Duration, Instant};
use tokio::time::sleep;

async fn fetch_user() -> &'static str {
    sleep(Duration::from_millis(100)).await;
    "alice"
}

async fn fetch_orders() -> usize {
    sleep(Duration::from_millis(100)).await;
    3
}

#[tokio::main]
async fn main() {
    // 1. 직렬 실행 (~200ms)
    let t1 = Instant::now();
    let _u = fetch_user().await;
    let _o = fetch_orders().await;
    println!("직렬: {:?}", t1.elapsed());

    // 2. 단일 태스크 내 동시 실행 (~100ms, 추가 힙 할당·Send 불필요)
    let t2 = Instant::now();
    let (user, orders) = tokio::join!(fetch_user(), fetch_orders());
    println!("join!: user={user}, orders={orders}, {:?}", t2.elapsed());

    // 3. 별도 태스크로 스케줄링 (~100ms, 멀티코어 병렬 실행 가능)
    let t3 = Instant::now();
    let h1 = tokio::spawn(fetch_user());
    let h2 = tokio::spawn(fetch_orders());
    let (u3, o3) = tokio::try_join!(h1, h2).unwrap();
    println!("spawn: user={u3}, orders={o3}, {:?}", t3.elapsed());
}
```

| 패턴 | 동시성 | 멀티코어 병렬 | `Send` 필요 | 힙 할당 | 적합한 상황 |
| --- | --- | --- | --- | --- | --- |
| `a.await; b.await;` | 없음 | 없음 | 아니오 | 없음 | `b`가 `a`의 결과에 의존할 때 |
| `tokio::join!(a, b)` | 있음 | 없음 (한 워커) | 아니오 | 없음 | I/O 대기 겹치기, 낮은 오버헤드 |
| `tokio::spawn(a)` | 있음 | 가능 | 예 (`'static`) | 있음 | 독립적인 백그라운드 작업, CPU 분산 |

`Result`를 반환하는 여러 비동기 작업 중 **하나라도 실패하면 나머지를 즉시 취소**하고 싶다면 `tokio::try_join!`을 사용한다.

---

## 11.2 `tokio::spawn`과 `'static + Send` 요구사항

`tokio::spawn`의 시그니처는 다음과 같다.

```rust
pub fn spawn<F>(future: F) -> JoinHandle<F::Output>
where
    F: Future + Send + 'static,
    F::Output: Send + 'static,
```

### 1. 왜 `'static`이 필요한가?

스폰된 태스크는 자신을 생성한 함수가 반환된 뒤에도 계속 살아남아 실행될 수 있다. 따라서 지역 변수의 참조(`&local_var`)를 빌려 캡처하면 댕글링 포인터가 될 위험이 있다.

- 해법: `async move { ... }`로 소유권을 이동하거나, 공유 읽기가 필요하면 `Arc<T>`를 복제해 넘긴다.

### 2. 왜 `Send`가 필요한가?

Tokio의 `multi_thread` 런타임은 작업 훔치기 과정에서 태스크가 `.await` 지점에 멈춘 동안 다른 워커 스레드로 옮길 수 있다. 따라서 **`.await` 지점을 건너 살아남는 모든 지역 변수**는 `Send`여야 한다.

실무에서 가장 흔한 에러는 `std::sync::MutexGuard`를 `.await` 건너편까지 들고 있는 경우다.

```rust
use std::sync::{Arc, Mutex};
use std::time::Duration;

// ❌ 컴파일 에러: MutexGuard는 Send가 아니므로 .await를 건널 수 없음
// async fn bad(state: Arc<Mutex<i32>>) {
//     let mut guard = state.lock().unwrap();
//     *guard += 1;
//     tokio::time::sleep(Duration::from_millis(10)).await;
// }

// ✅ 해결 1: 블록 스코프로 .await 전에 락 해제 (가장 권장)
async fn good_scoped(state: Arc<Mutex<i32>>) {
    {
        let mut guard = state.lock().unwrap();
        *guard += 1;
    } // 여기서 MutexGuard drop!
    tokio::time::sleep(Duration::from_millis(10)).await;
}

// ✅ 해결 2: .await 동안 락을 유지해야 한다면 tokio::sync::Mutex 사용
async fn good_tokio_mutex(state: Arc<tokio::sync::Mutex<i32>>) {
    let mut guard = state.lock().await;
    *guard += 1;
    tokio::time::sleep(Duration::from_millis(10)).await;
}
```

> [!TIP]
> 락을 잡고 있는 동안 `.await`가 필요 없고 짧은 메모리 수정만 한다면 `std::sync::Mutex`를 스코프로 빠르게 해제하는 편이 `tokio::sync::Mutex`보다 훨씬 빠르다.

---

## 11.3 `JoinHandle` 수명주기, 패닉 처리, 그리고 Detached Task

`tokio::spawn`이 반환하는 `JoinHandle<T>`는 `std::thread::JoinHandle`과 **결정적으로 다른 점**이 하나 있다.

- `JoinHandle`을 `drop`해도 **태스크는 취소되지 않는다(detach)**. 백그라운드에서 계속 실행된다.
- 태스크를 강제로 취소하려면 `handle.abort()`를 호출해야 한다.
- 태스크 안에서 패닉이 발생해도 프로세스 전체가 바로 죽지 않고, `handle.await` 시 `Err(JoinError)`로 전파된다(`err.is_panic()` / `err.is_cancelled()`).

```rust
use std::time::Duration;

#[tokio::main]
async fn main() {
    // 1. 패닉 격리 확인
    let panic_handle = tokio::spawn(async {
        panic!("태스크 내부 오류");
    });
    match panic_handle.await {
        Ok(_) => println!("정상 완료"),
        Err(e) if e.is_panic() => println!("패닉 감지: {e}"),
        Err(e) => println!("취소 감지: {e}"),
    }

    // 2. 명시적 취소 (abort)
    let long_handle = tokio::spawn(async {
        tokio::time::sleep(Duration::from_secs(60)).await;
        42
    });
    long_handle.abort();
    match long_handle.await {
        Err(e) if e.is_cancelled() => println!("정상 취소됨"),
        other => println!("예상치 못한 결과: {other:?}"),
    }
}
```

---

## 11.4 구조화된 동시성: `JoinSet`으로 여러 태스크 관리하기

동적 개수의 태스크(예: 100개의 URL 동시 요청, 배치 샤드 처리)를 실행할 때 `Vec<JoinHandle<T>>`에 담아 순서대로 `.await`하면, **첫 번째 태스크가 가장 늦게 끝날 때 이미 끝난 나머지 결과를 처리하지 못하는 head-of-line blocking**이 발생한다.

**`tokio::task::JoinSet`**은 완료되는 순서대로 결과를 꺼내 주고, `JoinSet` 자체가 `drop`되면 남아 있는 모든 자식 태스크를 **자동으로 취소(abort)**해 준다. 고아 태스크 누수를 막는 현대적 구조화 동시성(structured concurrency)의 핵심 도구다.

```rust
use std::time::Duration;
use tokio::task::JoinSet;
use tokio::time::sleep;

#[tokio::main]
async fn main() {
    let mut set = JoinSet::new();
    let jobs = vec![(1, 150u64), (2, 40), (3, 90), (4, 10)];

    for (id, delay_ms) in jobs {
        set.spawn(async move {
            sleep(Duration::from_millis(delay_ms)).await;
            (id, delay_ms)
        });
    }

    // 완료된 순서대로 수신: 4 -> 2 -> 3 -> 1
    while let Some(res) = set.join_next().await {
        match res {
            Ok((id, ms)) => println!("작업 {id} 완료 ({ms}ms)"),
            Err(e) => eprintln!("작업 실패: {e}"),
        }
    }
}
```

> [!NOTE]
> `JoinSet`은 `set.abort_all()`로 모든 진행 중 태스크를 한꺼번에 취소할 수도 있고, `set.shutdown().await`로 취소 및 완전 정리까지 기다릴 수도 있다. 동시 실행 수(concurrency limit)를 제한해야 한다면 `tokio::sync::Semaphore`와 조합하거나, `set.len() >= MAX_CONCURRENCY`일 때 `join_next().await`로 한 칸을 비운 뒤 `spawn`하면 된다.

---

## 11.5 `!Send` 태스크를 위한 `LocalSet`

`Rc<RefCell<T>>`처럼 `Send`가 아닌 타입을 꼭 써야 하거나, 특정 스레드에 태스크를 고정(pin)해 스레드 로컬 상태를 공유해야 할 때는 `tokio::task::LocalSet`과 `spawn_local`을 사용한다.

```rust
use std::rc::Rc;
use std::cell::RefCell;
use tokio::task::LocalSet;

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let local = LocalSet::new();
    let counter = Rc::new(RefCell::new(0));

    local.run_until(async {
        let c1 = Rc::clone(&counter);
        let t1 = tokio::task::spawn_local(async move {
            *c1.borrow_mut() += 10;
        });

        let c2 = Rc::clone(&counter);
        let t2 = tokio::task::spawn_local(async move {
            *c2.borrow_mut() += 5;
        });

        let _ = tokio::join!(t1, t2);
        println!("Rc/RefCell 합계: {}", *counter.borrow());
    }).await;
}
```

`LocalSet` 내부에서 스폰된 태스크는 반드시 `run_until` 또는 `local.await` 안에서만 실행된다.

---

## 요약

- `a.await; b.await;`는 직렬, `tokio::join!`은 단일 태스크 동시성, `tokio::spawn`은 멀티코어 스케줄링 가능한 독립 태스크 생성이다.
- `tokio::spawn`은 `'static + Send`를 요구하므로 소유권 이동(`async move` / `Arc`)을 사용하고, `std::sync::MutexGuard` 같은 `!Send` 가드는 `.await` 전에 반드시 해제한다.
- `JoinHandle`을 `drop`해도 태스크는 취소되지 않는다(detach). 취소가 필요하면 `abort()`를 호출하거나 `JoinSet`을 사용해 구조화된 수명주기를 강제한다.
- `JoinSet::join_next()`는 완료 순서대로 결과를 반환하며, `drop` 시 남은 자식 태스크를 자동 취소해 누수를 막는다.
- `!Send` 타입(`Rc`, `RefCell`)이 필요한 경우에는 `LocalSet`과 `spawn_local`을 활용한다.

## 연습문제

1. **동시 실행 제한 크롤러 시뮬레이터**: 20개의 가상 작업(각 50~200ms 랜덤 또는 고정 패턴 대기)을 `JoinSet`에 넣되, 동시에 실행 중인 태스크 수가 **최대 4개**를 넘지 않도록 제어해 완료 순서대로 로그를 출력하라.
2. **MutexGuard 리팩터링**: 11.2절의 `good_scoped`를 수정해, `Vec<String>`을 공유 상태로 두고 5개 태스크가 각각 락을 짧게 잡아 항목을 추가한 뒤 `sleep`하고 다시 추가하도록 구현하라.
3. **고아 태스크 vs JoinSet**: `JoinHandle`을 변수에 받지 않고 버린 태스크와 `JoinSet`에 담은 뒤 `JoinSet`을 조기 `drop`한 태스크의 생존 차이를 `println!` 로그로 직접 확인해 보라.

---

[◀ 이전: 10장. Tokio 런타임 아키텍처](ch10-Tokio런타임아키텍처.md) | [📖 목차](00-목차.md) | [다음: 12장. Tokio 채널과 select, 타이머 ▶](ch12-Tokio채널과select_타이머.md)
