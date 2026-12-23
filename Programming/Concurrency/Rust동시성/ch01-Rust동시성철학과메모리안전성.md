# 1장. Rust 동시성 철학과 메모리 안전성

[📖 목차](00-목차.md) | [다음: 2장. 스레드와 Scoped Threads ▶](ch02-스레드와ScopedThreads.md)

---

## 1.1 왜 Rust의 동시성이 다른가?

소프트웨어에서 동시성(Concurrency) 버그는 재현이 어렵고 원인 추적이 까다롭기로 악명이 높습니다. 단일 스레드 프로그램에서는 매번 같은 입력에 같은 결과가 나오지만, 여러 스레드가 공유 메모리에 접근하기 시작하면 OS 스케줄러의 미세한 타이밍 차이에 따라 프로그램이 성공하기도 하고, 알 수 없는 메모리 손상(Memory Corruption)이나 크래시로 이어지기도 합니다.

전통적인 시스템 언어인 C/C++은 데이터 레이스(Data Race)를 **정의되지 않은 동작(Undefined Behavior, UB)**으로 규정하며 안전 책임을 전적으로 개발자에게 맡깁니다. 반대로 GC(Garbage Collector)를 갖춘 언어들은 메모리 해제 오류는 막아 주지만, 여러 스레드가 가변 상태를 동시에 읽고 쓸 때 발생하는 데이터 레이스나 예상치 못한 런타임 오버헤드까지 완전히 제거하지는 못합니다.

Rust는 **"두려움 없는 동시성(Fearless Concurrency)"**이라는 철학 아래 전혀 다른 접근을 취합니다. Rust의 해법은 별도의 런타임 마법이 아니라, 이미 단일 스레드 코드의 메모리 안전성을 보장하기 위해 설계된 **소유권(Ownership), 대여(Borrowing), 라이프타임(Lifetime)** 규칙과 **`Send` / `Sync` 타입 시스템**을 그대로 동시성 영역에 확장하는 것입니다.

> [!NOTE]
> Rust에서는 동시성 안전성이 대부분 **컴파일 타임**에 검증됩니다. 즉, "일단 실행해 보고 며칠 동안 스트레스 테스트를 돌려야 겨우 발견되던" 수많은 데이터 레이스 버그가 이제는 빌드조차 통과하지 못하는 컴파일 에러로 바뀝니다.

---

## 1.2 동시성 vs 병렬성

동시성 프로그래밍을 시작하기 전에 두 용어를 명확히 구분해야 합니다.

| 구분 | 동시성 (Concurrency) | 병렬성 (Parallelism) |
|---|---|---|
| **핵심 개념** | 여러 작업을 **구조적으로 나누어 번갈아 진행**하는 능력 | 여러 작업을 **같은 시각에 물리적으로 동시에 실행**하는 능력 |
| **하드웨어 조건** | 단일 코어에서도 가능 (시분할, 비동기 이벤트 루프) | 멀티코어 CPU 또는 GPU가 필수 |
| **대표 사례** | 웹 서버가 수만 개 소켓 I/O를 논블로킹으로 처리 (Tokio) | 대용량 배열을 8개 코어로 분할해 병렬 정렬/합산 (Rayon) |
| **핵심 관심사** | 작업 조율(Coordination), 대기 시간 활용, 취소 안전성 | 처리량(Throughput), 캐시 지역성, 로드 밸런싱 |

실무 시스템은 대부분 두 가지를 결합합니다. 예를 들어 API 서버는 Tokio로 수천 개의 동시 HTTP 요청을 다루면서(동시성), 이미지 리사이징이나 암호화 해싱 같은 CPU 집중 작업은 별도의 워커 스레드 풀에 넘겨 여러 코어에서 처리합니다(병렬성).

---

## 1.3 데이터 레이스의 정확한 정의

Rust가 컴파일 타임에 원천 차단하는 대상은 **데이터 레이스(Data Race)**입니다. 데이터 레이스는 다음 **세 가지 조건이 동시에 만족**될 때 발생합니다.

1. 둘 이상의 스레드가 **같은 메모리 위치**에 동시에 접근한다.
2. 그중 적어도 **하나의 접근이 쓰기(Write)**이다.
3. 접근을 순서화하는 **동기화(Synchronization)** 수단이 없다.

이 세 조건 중 하나라도 깨지면 데이터 레이스는 발생하지 않습니다. 흥미롭게도 이 구조는 Rust가 단일 스레드에서 강제하는 **Aliasing XOR Mutability(공유와 가변의 배타성)** 규칙과 정확히 일치합니다.

- 여러 개의 불변 참조(`&T`) → **쓰기가 없음** (조건 2 위배 → 안전)
- 정확히 하나의 가변 참조(`&mut T`) → **동시 접근 자체가 불가능** (조건 1 위배 → 안전)
- 여러 스레드에서 수정해야 하는 값 → `Mutex<T>`, `RwLock<T>`, `Atomic*` 등 **명시적 동기화** 필요 (조건 3 위배 → 안전)

아래 다이어그램은 소유권과 대여 규칙이 어떻게 `Send`/`Sync` 트레이트로 이어지고, 최종적으로 `Arc<Mutex<T>>` 같은 멀티스레드 표준 타입과 연결되는지 한눈에 보여 줍니다.

![Rust 소유권과 Send/Sync, Rc/RefCell 대 Arc/Mutex 비교](images/rust-send-sync-arc-mutex.svg)

---

## 1.4 컴파일러가 막아주는 대표적인 버그들

Rust의 타입 시스템이 실제로 어떤 버그를 컴파일 시점에 잡아내는지 코드로 확인해 보겠습니다.

### 예제 1: 댕글링 참조(Dangling Reference)를 통한 Use-After-Free 차단

다음 코드는 지역 변수 `data`의 참조를 새 스레드로 넘기려 시도합니다.

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3];

    let handle = thread::spawn(|| {
        // 에러! data가 메인 스레드 스택에 있으므로,
        // 새 스레드가 끝나기 전에 data가 먼저 해제될 수 있습니다.
        println!("벡터 내용: {data:?}");
    });

    handle.join().unwrap();
}
```

이 코드를 `cargo run`으로 컴파일하면 다음과 같은 에러가 발생합니다.

```text
error[E0373]: closure may outlive the current function, but it borrows `data`, which is owned by the current function
 --> src/main.rs:6:32
  |
6 |     let handle = thread::spawn(|| {
  |                                ^^ may outlive borrowed value `data`
7 |         println!("벡터 내용: {data:?}");
  |                               ---- `data` is borrowed here
  |
help: to force the closure to take ownership of `data` (and any other referenced variables), use the `move` keyword
```

`thread::spawn`은 생성된 스레드가 호출자 함수보다 더 오래 살아남을 수 있다고 가정하므로 클로저에 `'static` 바운드를 요구합니다. 해결책은 `move` 키워드로 소유권을 새 스레드에 이전하거나, 2장에서 배울 `std::thread::scope`를 사용하는 것입니다.

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("벡터 내용: {data:?}");
    });

    // 이 시점부터 메인 스레드는 `data`에 접근할 수 없습니다.
    // println!("{data:?}"); // 컴파일 에러: borrow of moved value: `data`

    handle.join().unwrap();
}
```

실행 결과:

```text
벡터 내용: [1, 2, 3]
```

### 예제 2: 비동기적 데이터 레이스를 허용하는 타입(`Rc<T>`) 차단

이번에는 여러 스레드가 참조 카운트 스마트 포인터 `Rc<T>`를 공유하려 시도해 보겠습니다. `Rc<T>`는 성능 최적화를 위해 참조 카운트를 **비원자적(non-atomic)** 연산으로 증가·감소시킵니다.

```rust
use std::rc::Rc;
use std::thread;

fn main() {
    let counter = Rc::new(0);
    let cloned = Rc::clone(&counter);

    let handle = thread::spawn(move || {
        println!("자식 스레드 값: {cloned}");
    });

    handle.join().unwrap();
}
```

컴파일 결과:

```text
error[E0277]: `Rc<i32>` cannot be sent between threads safely
 --> src/main.rs:8:32
  |
8 |       let handle = thread::spawn(move || {
  |  __________________-------------_^
  | |                  |
  | |                  required by a bound introduced by this call
9 | |         println!("자식 스레드 값: {cloned}");
10| |     });
  | |_____^ `Rc<i32>` cannot be sent between threads safely
  |
  = help: the trait `Send` is not implemented for `Rc<i32>`
```

C++에서 `std::shared_ptr`은 항상 원자적 참조 카운트를 사용해 단일 스레드에서도 불필요한 비용을 치르거나, 반대로 개발자가 비원자적 카운터를 실수로 스레드 간에 공유해 치명적인 버그를 만듭니다. Rust는 단일 스레드 전용 `Rc<T>`와 멀티스레드 안전 `Arc<T>`를 타입 수준에서 분리해 두었습니다.

### 예제 3: `Arc<Mutex<T>>`로 안전한 공유 상태 변경

여러 스레드가 카운터를 안전하게 함께 증가시키려면 `Arc`(Atomic Reference Counting)와 `Mutex`(Mutual Exclusion)를 조합합니다.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0_u64));
    let mut handles = Vec::new();

    for _ in 0..8 {
        let counter_ref = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            for _ in 0..10_000 {
                let mut guard = counter_ref.lock().expect("뮤텍스가 오염되지 않아야 함");
                *guard += 1;
                // `guard`가 스코프를 벗어나면 자동으로 락이 해제(Drop)됩니다.
            }
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().expect("워커 스레드 패닉");
    }

    println!("최종 카운터: {}", *counter.lock().unwrap());
}
```

실행 결과:

```text
최종 카운터: 80000
```

> [!TIP]
> Rust의 `Mutex<T>`는 "락"과 "보호 대상 데이터 `T`"를 별도의 변수로 두지 않고, **데이터를 `Mutex` 안에 소유(wrap)**시킵니다. 덕분에 락을 획득(`.lock()`)하지 않고는 구조적으로 `T`에 접근할 수 없으며, 반환된 `MutexGuard`가 `Drop`될 때 RAII 패턴으로 락이 반드시 해제됩니다.

---

## 1.5 두려움 없는 동시성이 **막아주지 못하는** 것

"데이터 레이스가 없다"는 말이 곧 "동시성 버그가 전혀 없다"는 뜻은 아닙니다. Rust 컴파일러가 막아주지 못하며, **설계와 테스트로 직접 해결해야 하는 문제**들이 분명히 존재합니다.

### 1. 데드락(Deadlock)

두 스레드가 서로가 쥔 락을 영원히 기다리면 프로그램이 멈춥니다. 데드락은 메모리 안전성을 위반하지 않으므로 Rust에서 `unsafe` 없이도 발생합니다.

```rust
use std::sync::{Arc, Mutex};
use std::thread;
use std::time::Duration;

fn deadlock_example() {
    let lock_a = Arc::new(Mutex::new(1));
    let lock_b = Arc::new(Mutex::new(2));

    let a1 = Arc::clone(&lock_a);
    let b1 = Arc::clone(&lock_b);
    let t1 = thread::spawn(move || {
        let _ga = a1.lock().unwrap();
        thread::sleep(Duration::from_millis(10));
        let _gb = b1.lock().unwrap(); // lock_b 대기
    });

    let a2 = Arc::clone(&lock_a);
    let b2 = Arc::clone(&lock_b);
    let t2 = thread::spawn(move || {
        let _gb = b2.lock().unwrap();
        thread::sleep(Duration::from_millis(10));
        let _ga = a2.lock().unwrap(); // lock_a 대기 -> 교착!
    });

    let _ = (t1.join(), t2.join());
}
```

5장에서 다루듯, 여러 락을 동시에 잡아야 할 때는 항상 **전역적인 락 획득 순서(Lock Ordering)**를 정하거나, 락을 쥐는 범위를 최소화해야 합니다.

### 2. 논리적 경쟁 상태(Race Condition)와 TOCTOU

메모리 단위 데이터 레이스는 없더라도, **검사 시점과 사용 시점 사이의 간극(Time-of-Check to Time-of-Use)** 때문에 비즈니스 로직이 깨질 수 있습니다.

```rust
// 잘못된 패턴: 락을 두 번에 나누어 획득하여 잔액 이중 출금이 가능해짐
fn withdraw_wrong(balance: &Mutex<u64>, amount: u64) -> bool {
    let current = *balance.lock().unwrap(); // 1) 체크 시 락 획득 후 즉시 해제
    if current >= amount {
        // 이 순간 다른 스레드가 먼저 출금할 수 있습니다!
        let mut bal = balance.lock().unwrap(); // 2) 사용 시 다시 획득
        *bal -= amount;
        true
    } else {
        false
    }
}
```

해결책은 "잔액 확인"과 "차감"을 **단일 임계 구역(Critical Section)** 안에서 원자적으로 수행하는 것입니다.

### 3. 라이브락(Livelock)과 기아(Starvation)

- **라이브락**: 스레드가 계속 상태를 바꾸고 CPU를 소모하지만, 서로 양보하느라 실제 진전이 없는 상태입니다.
- **기아**: 특정 스레드나 비동기 태스크가 락 경합이나 블로킹 작업 때문에 실행 기회를 오래 얻지 못하는 상태입니다. 특히 Tokio 런타임의 비동기 태스크에서 동기 `std::thread::sleep`이나 무거운 CPU 루프를 실행하면 같은 워커 스레드에 올라탄 다른 수백 개의 태스크가 굶주립니다.

### 4. 메모리 누수와 `Arc` 순환 참조

`Arc`는 참조 카운트가 0이 되어야 메모리를 해제합니다. 두 구조체가 서로를 `Arc`로 가리키면 참조 카운트가 영원히 0이 되지 않아 메모리가 누수됩니다. 부모-자식 관계나 콜백 등록에서는 반드시 `Weak<T>`로 순환을 끊어야 합니다.

> [!WARNING]
> Rust에서 메모리 누수는 정의되지 않은 동작(UB)이 아니므로 `safe` 코드에서도 허용됩니다. 서버처럼 장시간 실행되는 프로세스에서는 `Arc` 순환 참조와 무제한 큐(Unbounded Channel)로 인한 OOM을 반드시 점검하세요.

---

## 1.6 Rust 동시성 도구 선택 지도

이 책에서 다룰 핵심 도구들을 목적별로 정리하면 다음과 같습니다.

| 작업 유형 | 권장 도구 | 주요 챕터 |
|---|---|---|
| 짧은 지역 데이터 병렬 처리 | `std::thread::scope` | 2장 |
| 스레드 간 작업/이벤트 전달 | `std::sync::mpsc`, `crossbeam-channel` | 4장 |
| 공유 가변 상태 보호 | `Arc<Mutex<T>>`, `Arc<RwLock<T>>` | 5장 |
| 초저지연 카운터/플래그/락프리 | `std::sync::atomic::*` (`Ordering`) | 6장 |
| 조건 대기 / 단계 동기화 / 전역 초기화 | `Condvar`, `Barrier`, `OnceLock`, `LazyLock` | 7장 |
| CPU 바운드 데이터 병렬성 | `rayon` (`par_iter`, `join`) | 8장 |
| 대규모 I/O 바운드 동시성 | `tokio` (`async/await`, `select!`, 채널) | 9장~16장 |
| 동시성 버그 정밀 검증/관측 | `loom`, `tracing`, `tokio-console` | 17장 |

---

## 요약

- Rust의 **두려움 없는 동시성**은 소유권·대여 규칙(Aliasing XOR Mutability)과 `Send`/`Sync` 마커 트레이트로 **데이터 레이스를 컴파일 타임에 차단**하는 데서 나옵니다.
- **동시성**은 여러 작업의 구조적 조율(예: 비동기 I/O), **병렬성**은 멀티코어에서의 물리적 동시 실행(예: Rayon)을 의미합니다.
- `Mutex<T>`는 데이터를 내부에 소유하므로 락 없이 접근하는 실수를 구조적으로 방지합니다.
- Rust는 **데드락, 논리적 경쟁 상태(TOCTOU), 기아, `Arc` 순환 참조 누수**는 자동으로 막아주지 않으므로 설계 원칙과 검증 도구(`loom`, `tracing`)가 함께 필요합니다.

## 연습문제

1. **데이터 레이스 조건 분석**: 어떤 스레드는 `AtomicUsize`에 `fetch_add(1, Ordering::Relaxed)`를 호출하고, 다른 스레드는 같은 값을 `load(Ordering::Relaxed)`로 읽습니다. 이 상황은 데이터 레이스인가요? 1.3절의 세 조건에 근거해 설명해 보세요.
2. **TOCTOU 수정**: 본문의 `withdraw_wrong` 함수를 단일 임계 구역을 사용하도록 수정하고, 10개 스레드가 잔액 100원에서 각각 20원씩 출금을 시도할 때 정확히 5번만 성공하는지 테스트 코드를 작성해 보세요.
3. **컴파일 에러 관찰**: `std::cell::RefCell<i32>`를 `Arc`로 감싼 뒤 `thread::spawn`으로 넘겨 보고, 컴파일러가 어떤 트레이트가 부족하다고 보고하는지 직접 확인해 보세요.
4. **도구 선택**: 다음 세 가지 요구사항에 각각 어떤 Rust 동시성 도구(OS 스레드 / Rayon / Tokio)가 가장 적합한지 이유와 함께 답해 보세요.
   - (a) 1억 개의 부동소수점 배열의 이동 평균 계산
   - (b) 초당 2만 건의 HTTP 요청을 받아 외부 API 3곳을 병렬 호출한 뒤 응답 조합
   - (c) 외부 C 라이브러리의 블로킹 함수 4개를 주기적으로 호출하는 데몬

---

[📖 목차](00-목차.md) | [다음: 2장. 스레드와 Scoped Threads ▶](ch02-스레드와ScopedThreads.md)
