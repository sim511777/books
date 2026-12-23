# 6장. 원자적 타입과 Ordering

[◀ 이전: 5장. 공유 상태: Mutex, RwLock, Arc](ch05-공유상태_Mutex_RwLock_Arc.md) | [📖 목차](00-목차.md) | [다음: 7장. Condvar, Barrier, OnceLock ▶](ch07-Condvar_Barrier_OnceLock.md)

---

`Mutex<u64>`로 단순한 요청 카운터를 보호하면 안전하지만, OS 스케줄러와 락 상태 관리를 거치는 오버헤드가 생깁니다. 하드웨어(CPU)는 단일 워드 크기의 정수나 포인터를 락 없이도 쪼개지지 않게 읽고 쓰는 **원자적 명령어(Atomic Instructions)**를 제공합니다. Rust의 `std::sync::atomic` 모듈은 이 하드웨어 기능을 안전하게 감싼 타입과, 멀티 코어 환경에서 명령어 재배치(Reordering)를 통제하는 **메모리 순서(Memory Ordering)** 모델을 제공합니다.

이 장에서는 원자적 타입의 종류와 핵심 메서드(`load`, `store`, `fetch_add`, `compare_exchange`), 컴파일러와 CPU가 왜 코드 순서를 바꾸는지, 그리고 `Relaxed`, `Acquire`, `Release`, `AcqRel`, `SeqCst` 다섯 가지 `Ordering`을 실무에서 어떻게 정확하게 선택하는지 살펴봅니다.

---

## 6.1 원자적 타입(`std::sync::atomic`) 개요

Rust 표준 라이브러리는 다음과 같은 주요 원자적 타입을 제공합니다.

- `AtomicBool`
- `AtomicI8`, `AtomicI16`, `AtomicI32`, `AtomicI64`, `AtomicIsize`
- `AtomicU8`, `AtomicU16`, `AtomicU32`, `AtomicU64`, `AtomicUsize`
- `AtomicPtr<T>`

원자적 타입의 가장 큰 특징은 **불변 참조(`&self`)만으로 값을 수정할 수 있는 내부 가변성**과 **데이터 레이스가 없다는 보장**입니다. `Mutex`와 달리 별도 스레드를 잠재우지 않으며, `Sync`이므로 `Arc<AtomicUsize>`나 `static` 변수로 여러 스레드가 직접 공유할 수 있습니다.

> [!NOTE]
> **원자적 연산은 공짜가 아닙니다.**
>
> 멀티 코어 CPU에서 여러 스레드가 같은 원자적 변수를 동시에 수정하면 **캐시 라인 바운싱(Cache Line Bouncing)**이 발생해 코어 간 캐시 무효화 트래픽이 급증합니다. 따라서 원자적 연산이 락보다 항상 빠르다는 가정은 금물이며, 경합이 극심할 때는 스레드 로컬 카운터를 합산하는 편이 훨씬 빠릅니다.

### 기본 카운터와 종료 플래그 예제

```rust
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;
use std::time::Duration;

fn main() {
    let running = Arc::new(AtomicBool::new(true));
    let processed = Arc::new(AtomicU64::new(0));

    let r = Arc::clone(&running);
    let p = Arc::clone(&processed);
    let worker = thread::spawn(move || {
        while r.load(Ordering::Relaxed) {
            p.fetch_add(1, Ordering::Relaxed);
        }
    });

    thread::sleep(Duration::from_millis(50));
    running.store(false, Ordering::Relaxed);
    worker.join().unwrap();

    println!("50ms 동안 처리한 횟수: {}", processed.load(Ordering::Relaxed));
}
```

실행 결과 예시(CPU 환경에 따라 수치는 달라집니다):

```text
50ms 동안 처리한 횟수: 38412904
```

---

## 6.2 왜 메모리 순서(Memory Ordering)가 필요한가?

단일 스레드 프로그램은 코드가 작성된 순서대로 실행되는 것처럼 보입니다. 하지만 성능을 극대화하기 위해 다음 두 계층이 **코드 실행 순서를 바꿉니다(Reordering)**.

1. **컴파일러 최적화**: 데이터 의존성이 없는 명령어를 레지스터 효율이 좋게 재배치합니다.
2. **CPU 비순차 실행(Out-of-Order Execution) 및 스토어 버퍼(Store Buffer)**: 쓰기 결과가 다른 코어의 캐시에 즉시 보이지 않고 지연되어 보일 수 있습니다.

```mermaid
flowchart LR
    CODE["Rust 소스 코드"] --> COMP["컴파일러 재배치"]
    COMP --> CPU["CPU 비순차 실행 / 스토어 버퍼"]
    CPU --> MEM["다른 코어에 보이는 메모리 상태"]
```

따라서 "원자적 변수 `READY`가 `true`가 되었다면 그 전에 써 둔 일반 데이터 `DATA`도 다른 스레드에 당연히 보이겠지"라는 가정은 **메모리 순서를 제대로 지정하지 않으면 깨집니다.**

Rust의 `std::sync::atomic::Ordering`은 C++20 메모리 모델과 동일한 5가지 순서를 제공합니다.

| `Ordering` | 사용 가능한 연산 | 핵심 의미 | 대표적인 사용 사례 |
| :--- | :--- | :--- | :--- |
| **`Relaxed`** | 모든 원자적 연산 | 해당 변수 자체의 원자성만 보장. 다른 메모리 연산과의 순서 관계 없음 | 통계 카운터, 단순 중단 플래그 |
| **`Acquire`** | `load`, RMW, `fence` | 이 연산 이후의 읽기/쓰기가 이 연산 이전으로 앞당겨지지 않음 | 락 획득, `READY` 플래그 확인 |
| **`Release`** | `store`, RMW, `fence` | 이 연산 이전의 읽기/쓰기가 이 연산 이후로 밀려나지 않음 | 락 해제, 데이터 준비 후 `READY` 설정 |
| **`AcqRel`** | RMW (`fetch_add`, `swap`, CAS 등) | 읽기에 `Acquire`, 쓰기에 `Release`를 동시에 적용 | `Arc` 참조 카운트 감소, 락프리 큐 연산 |
| **`SeqCst`** | 모든 원자적 연산 | `AcqRel` 보장에 더해 모든 스레드가 동의하는 단일 전역 실행 순서 보장 | 정확한 순서 추론이 필요한 복잡한 동기화, 초기 프로토타입 |

> [!TIP]
> **RMW란?**
>
> **Read-Modify-Write**의 약자로, 값을 읽고 수정해 다시 쓰는 작업을 하나의 원자적 단계로 수행하는 연산(`fetch_add`, `fetch_sub`, `swap`, `compare_exchange`)을 뜻합니다.

---

## 6.3 `Release` - `Acquire` 동기화 쌍(Synchronizes-With)

`Release`와 `Acquire`는 **같은 원자적 변수** 위에서 짝을 이루어 동작할 때 **Happens-Before** 관계를 만듭니다.

```mermaid
sequenceDiagram
    participant P as 생산자 스레드
    participant A as AtomicBool READY
    participant C as 소비자 스레드
    P->>P: 1. 데이터 쓰기 (DATA = 42)
    P->>A: 2. store(true, Release)
    C->>A: 3. load(Acquire) == true
    Note over P,C: Release와 Acquire가 happens-before 형성
    C->>C: 4. 데이터 읽기 (반드시 42가 보임!)
```

스레드 P가 `store(true, Release)`를 수행하기 **전**에 실행한 모든 메모리 쓰기는, 스레드 C가 `load(Acquire)`로 그 `true`를 읽은 **후**에 반드시 보이게 됩니다.

```rust
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
use std::thread;

static DATA: AtomicU64 = AtomicU64::new(0);
static READY: AtomicBool = AtomicBool::new(false);

fn main() {
    let consumer = thread::spawn(|| {
        // Acquire로 READY가 true가 될 때까지 대기
        while !READY.load(Ordering::Acquire) {
            std::hint::spin_loop();
        }
        // Release-Acquire 쌍 덕분에 DATA는 반드시 42로 보입니다.
        let value = DATA.load(Ordering::Relaxed);
        assert_eq!(value, 42);
        println!("소비자가 안전하게 읽은 값: {value}");
    });

    let producer = thread::spawn(|| {
        DATA.store(42, Ordering::Relaxed);
        // 이전 쓰기(DATA = 42)가 다른 스레드에 보이도록 Release 저장
        READY.store(true, Ordering::Release);
    });

    producer.join().unwrap();
    consumer.join().unwrap();
}
```

실행 결과:

```text
소비자가 안전하게 읽은 값: 42
```

위 코드에서 `DATA`는 이미 `READY`의 Release-Acquire 관계로 순서가 보장되므로 `Relaxed`로 읽고 써도 완전히 안전합니다.

---

## 6.4 `SeqCst`(순차 일관성)는 언제 필요한가?

`Release`와 `Acquire`만으로는 풀리지 않는 대표적인 사례가 **두 개의 독립된 원자적 변수**를 교차로 확인하는 패턴(Dekker 알고리즘류)입니다.

- 스레드 A: `X.store(true, Release)` 후 `Y.load(Acquire)`
- 스레드 B: `Y.store(true, Release)` 후 `X.load(Acquire)`

`Acquire`/`Release`만 사용하면 x86/ARM 등의 아키텍처에서 두 스레드 모두 `false`를 읽는 결과가 합법적으로 발생할 수 있습니다. 모든 스레드가 "X와 Y 중 어느 쪽이 먼저 `true`가 되었는지"에 대해 **단 하나의 전역 순서**에 합의하게 하려면 `Ordering::SeqCst`가 필요합니다.

- **실무 원칙**:
  - 카운터·통계처럼 다른 데이터와의 순서 의존성이 전혀 없다면 `Relaxed`
  - 락이나 플래그로 데이터 공개(Publish)를 보호한다면 `Release` / `Acquire`
  - 여러 원자적 변수의 전역 순서를 따져야 하거나 확신이 서지 않는다면 먼저 `SeqCst`로 정확성을 확보한 뒤 프로파일링 근거가 있을 때만 완화하세요.

---

## 6.5 `compare_exchange` (CAS)와 락프리 패턴

**CAS(Compare-And-Swap)**는 락프리 알고리즘의 심장입니다. "현재 값이 `current`와 같다면 `new`로 바꾸고, 다르면 실패하며 실제 현재 값을 돌려준다"는 연산을 단 하나의 원자적 명령어로 수행합니다.

Rust에는 두 가지 메서드가 있습니다.

1. **`compare_exchange(current, new, success, failure)`**: 강한(Strong) 버전. 값이 같으면 반드시 성공합니다.
2. **`compare_exchange_weak(current, new, success, failure)`**: 약한(Weak) 버전. ARM 같은 LL/SC 아키텍처에서 값이 같아도 **가짜 실패(Spurious Failure)**가 일어날 수 있지만, 루프 안에서 실행할 때 불필요한 내부 재시도가 없어 더 빠릅니다.

### 예제 1: CAS 루프로 원자적 최댓값 갱신하기

```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

fn update_max(target: &AtomicU64, candidate: u64) {
    let mut current = target.load(Ordering::Relaxed);
    while candidate > current {
        match target.compare_exchange_weak(
            current,
            candidate,
            Ordering::Relaxed, // 성공 시 순서
            Ordering::Relaxed, // 실패 시 순서
        ) {
            Ok(_) => break,
            Err(actual) => current = actual,
        }
    }
}

fn main() {
    let max_val = Arc::new(AtomicU64::new(0));
    let mut handles = Vec::new();

    for t in 1..=8_u64 {
        let m = Arc::clone(&max_val);
        handles.push(thread::spawn(move || {
            for i in 1..=100 {
                update_max(&m, t * 100 + i);
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("최종 최댓값: {}", max_val.load(Ordering::Relaxed));
}
```

실행 결과:

```text
최종 최댓값: 900
```

> [!NOTE]
> `compare_exchange`에서 `failure` ordering은 `success` ordering보다 강할 수 없으며, `Release`나 `AcqRel`을 지정할 수 없습니다. 실패 시에는 쓰기가 일어나지 않기 때문입니다.

### 예제 2: 최소형 스핀락(SpinLock) 구현으로 `Acquire`/`Release` 체득하기

실무에서는 OS 스케줄러와 잘 협력하는 `std::sync::Mutex`나 `parking_lot::Mutex`를 써야 하지만, 직접 스핀락을 구현해 보면 `Acquire`/`Release`와 `UnsafeCell`의 관계를 완벽히 이해할 수 있습니다.

```rust
use std::cell::UnsafeCell;
use std::ops::{Deref, DerefMut};
use std::sync::atomic::{AtomicBool, Ordering};

pub struct SpinLock<T> {
    locked: AtomicBool,
    data: UnsafeCell<T>,
}

// T가 Send라면 여러 스레드가 SpinLock<T>를 공유해도 안전
unsafe impl<T: Send> Sync for SpinLock<T> {}

pub struct SpinGuard<'a, T> {
    lock: &'a SpinLock<T>,
}

impl<T> SpinLock<T> {
    pub const fn new(value: T) -> Self {
        Self {
            locked: AtomicBool::new(false),
            data: UnsafeCell::new(value),
        }
    }

    pub fn lock(&self) -> SpinGuard<'_, T> {
        while self
            .locked
            .compare_exchange_weak(false, true, Ordering::Acquire, Ordering::Relaxed)
            .is_err()
        {
            // CPU 파이프라인과 전력 효율을 위해 힌트 제공 (x86의 PAUSE 등)
            std::hint::spin_loop();
        }
        SpinGuard { lock: self }
    }
}

impl<T> Deref for SpinGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &Self::Target {
        unsafe { &*self.lock.data.get() }
    }
}

impl<T> DerefMut for SpinGuard<'_, T> {
    fn deref_mut(&mut self) -> &mut Self::Target {
        unsafe { &mut *self.lock.data.get() }
    }
}

impl<T> Drop for SpinGuard<'_, T> {
    fn drop(&mut self) {
        self.lock.locked.store(false, Ordering::Release);
    }
}
```

### 예제 3: `fetch_update`로 더 간결하게 쓰기

Rust는 CAS 루프를 보일러플레이트 없이 표현하는 `fetch_update` 메서드를 제공합니다. 앞의 `update_max`는 다음 한 줄로 줄어듭니다.

```rust
use std::sync::atomic::{AtomicU64, Ordering};

fn update_max_concise(target: &AtomicU64, candidate: u64) {
    let _ = target.fetch_update(Ordering::Relaxed, Ordering::Relaxed, |cur| {
        (candidate > cur).then_some(candidate)
    });
}
```

---

## 6.6 거짓 공유(False Sharing)와 캐시 라인 패딩

두 스레드가 **서로 다른** `AtomicU64`를 수정하더라도 두 변수가 같은 64바이트(또는 Apple Silicon의 128바이트) 캐시 라인 안에 나란히 놓여 있으면, 한 코어가 쓸 때마다 다른 코어의 캐시 라인 전체가 무효화됩니다. 이를 **거짓 공유(False Sharing)**라고 합니다.

```rust
#[repr(align(64))]
struct AlignedCounter(std::sync::atomic::AtomicU64);

struct Metrics {
    requests: AlignedCounter,
    errors: AlignedCounter,
}
```

`#[repr(align(64))]`(또는 `crossbeam_utils::CachePadded<AtomicU64>`)를 사용하면 각 원자적 변수가 서로 다른 캐시 라인에 배치되어 경합으로 인한 성능 저하를 크게 줄일 수 있습니다.

> [!WARNING]
> **ARM과 x86의 차이: 테스트 통과가 안전을 보장하지 않습니다.**
>
> x86-64는 하드웨어 메모리 모델이 비교적 강해서(`TSO`), 잘못된 `Relaxed` 코드가 개발자 PC에서는 수백만 번 돌아도 통과할 수 있습니다. 하지만 ARM64 서버(AWS Graviton 등)에서는 즉시 재정렬 버그가 터집니다. 락프리·원자적 코드는 반드시 **Miri** 또는 17장에서 다룰 **Loom**으로 검증해야 합니다.

---

## 요약

- 원자적 타입(`AtomicBool`, `AtomicU64`, `AtomicPtr` 등)은 OS 락 없이 단일 워드 단위의 데이터 레이스 없는 연산을 제공합니다.
- 컴파일러와 CPU의 재배치 때문에 `Relaxed`만으로는 다른 일반 변수와의 순서가 보장되지 않습니다.
- `Release` 쓰기와 `Acquire` 읽기가 같은 원자적 변수에서 만나면 Happens-Before 관계가 형성되어 데이터를 안전하게 공개할 수 있습니다.
- `compare_exchange_weak`는 루프 기반 CAS 알고리즘의 기본이며, 단순 조건부 갱신에는 `fetch_update`가 간결합니다.
- 서로 다른 원자적 변수가 같은 캐시 라인을 공유해 느려지는 거짓 공유는 `#[repr(align(64))]` 또는 `CachePadded`로 방지할 수 있습니다.

## 연습문제

1. **원자적 ID 발급기**: `AtomicU64`를 사용해 8개 스레드가 동시에 호출해도 중복 없이 `1`부터 증가하는 전역 ID를 발급하는 `next_id() -> u64` 함수를 작성하고, `HashSet`으로 중복이 없음을 검증하세요.
2. **CAS 기반 최솟값/최댓값 동시 통계**: `fetch_update`를 이용해 여러 스레드에서 보고되는 응답 시간의 최솟값, 최댓값, 총합, 호출 횟수를 락 없이 집계하는 `LatencyStats` 구조체를 구현하세요.
3. **한 번만 실행되는 초기화 플래그**: `AtomicUsize`의 상태값(`0`: 미초기화, `1`: 초기화 중, `2`: 완료)과 `compare_exchange`를 이용해 여러 스레드가 동시에 호출해도 초기화 함수가 정확히 1번만 실행되도록 만들어 보세요.
4. **거짓 공유 벤치마크**: 인접한 `[AtomicU64; 2]`를 두 스레드가 각자 `10_000_000`번 증가시키는 시간과, `#[repr(align(64))]`로 패딩한 `[AlignedCounter; 2]`를 증가시키는 시간을 측정해 비교하세요.

---

[◀ 이전: 5장. 공유 상태: Mutex, RwLock, Arc](ch05-공유상태_Mutex_RwLock_Arc.md) | [📖 목차](00-목차.md) | [다음: 7장. Condvar, Barrier, OnceLock ▶](ch07-Condvar_Barrier_OnceLock.md)
