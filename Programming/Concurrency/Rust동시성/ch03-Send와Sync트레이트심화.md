# 3장. Send와 Sync 트레이트 심화

[◀ 이전: 2장. 스레드와 Scoped Threads](ch02-스레드와ScopedThreads.md) | [📖 목차](00-목차.md) | [다음: 4장. 메시지 패싱과 채널: mpsc와 Crossbeam ▶](ch04-메시지패싱과채널_mpsc와Crossbeam.md)

---

## 3.1 `Send`와 `Sync`의 본질

Rust 표준 라이브러리의 `std::marker` 모듈에는 메서드가 단 하나도 없는 두 개의 특별한 마커 트레이트(Marker Trait)가 있습니다.

```rust
pub unsafe auto trait Send { }
pub unsafe auto trait Sync { }
```

두 트레이트에는 각각 `unsafe`와 `auto`라는 키워드가 붙어 있습니다.

- **`auto`**: 구조체나 열거형의 모든 필드가 `Send`이면 그 타입도 자동으로 `Send`가 됩니다(`Sync`도 동일).
- **`unsafe`**: 컴파일러가 논리적 스레드 안전성을 스스로 증명할 수 없는 저수준 타입(예: 원시 포인터 래퍼)에 대해, 개발자가 책임을 지고 수동 구현해야 합니다.

두 트레이트의 정확한 의미는 다음과 같습니다.

- **`T: Send`**: `T`의 **소유권**을 다른 스레드로 안전하게 **이동(transfer)**할 수 있다.
- **`T: Sync`**: `T`의 **불변 참조(`&T`)**를 여러 스레드에서 안전하게 동시에 **공유(share)**할 수 있다.

여기서 반드시 기억해야 할 **핵심 등가 관계**가 있습니다.

> **`T: Sync` ⇔ `&T: Send`**

"타입 `T`를 여러 스레드에서 불변 참조로 공유해도 안전하다(`Sync`)"는 말은 곧 "불변 참조 `&T` 자체를 다른 스레드로 보내도 안전하다(`&T: Send`)"와 논리적으로 완전히 동치입니다.

![Rust 소유권과 Send/Sync, Rc/RefCell 대 Arc/Mutex 비교](images/rust-send-sync-arc-mutex.svg)

---

## 3.2 주요 표준 타입의 `Send` / `Sync` 매트릭스

실무에서 가장 자주 마주치는 타입들의 `Send`/`Sync` 구현 여부와 그 이유를 표로 정리했습니다.

| 타입 | `Send` 여부 | `Sync` 여부 | 이유 |
|---|---|---|---|
| `i32`, `bool`, `String`, `Vec<T>` | `T: Send` 시 `Send` | `T: Sync` 시 `Sync` | 독점 소유, 내부 가변성 없음 |
| `Box<T>` | `T: Send` 시 `Send` | `T: Sync` 시 `Sync` | 힙 포인터를 단일 소유 |
| `Rc<T>` | **`!Send`** | **`!Sync`** | 비원자적 참조 카운트 증가/감소 |
| `Arc<T>` | `T: Send + Sync` 시 `Send` | `T: Send + Sync` 시 `Sync` | 원자적 참조 카운트, 마지막 스레드에서 `Drop` 수행 |
| `Cell<T>` | `T: Send` 시 `Send` | **`!Sync`** | 동기화 없는 내부 가변성(값 교체) |
| `RefCell<T>` | `T: Send` 시 `Send` | **`!Sync`** | 비원자적 대여 카운터(런타임 borrow 검사) |
| `Mutex<T>` | `T: Send` 시 `Send` | **`T: Send` 시 `Sync`** | 락으로 독점 접근 보장(`T: !Sync`인 `RefCell`도 감싸면 `Sync`!) |
| `RwLock<T>` | `T: Send` 시 `Send` | `T: Send + Sync` 시 `Sync` | 여러 스레드가 `&T`로 동시에 읽을 수 있으므로 `T: Sync` 필수 |
| `MutexGuard<'a, T>` | **`!Send`** | `T: Sync` 시 `Sync` | OS 뮤텍스는 락을 잡은 스레드에서만 해제해야 함 |
| `AtomicUsize` 등 | `Send` | `Sync` | CPU 원자 명령어로 동기화 보장 |
| `*const T`, `*mut T` | **`!Send`** | **`!Sync`** | 별칭·수명·동기화를 컴파일러가 검증할 수 없음 |

---

## 3.3 헷갈리기 쉬운 핵심 케이스 파헤치기

### 케이스 1: `RefCell<T>`는 왜 `Send`이지만 `!Sync`인가?

많은 개발자가 "`RefCell`은 단일 스레드용이니 `!Send`이고 `!Sync`겠지?"라고 오해합니다. 하지만 실제로 `RefCell<i32>`는 **`Send`입니다!**

- **소유권 이동(`Send`)**: `RefCell<i32>` 자체를 다른 스레드로 완전히 넘겨버리면, 이전 스레드는 더 이상 그 값에 접근할 수 없습니다. 오직 새 스레드 하나만 `borrow()`/`borrow_mut()`를 호출하므로 데이터 레이스가 발생할 수 없습니다.
- **참조 공유(`!Sync`)**: 반대로 `&RefCell<i32>`를 여러 스레드가 공유하면, 두 스레드가 동시에 비원자적 대여 플래그를 수정해 데이터 레이스가 발생합니다. 따라서 `!Sync`입니다.

### 케이스 2: `Arc<T>`가 왜 `T: Send + Sync`를 모두 요구하는가?

`Arc<T>`는 참조 카운트만 원자적일 뿐, 내부의 `T`에 대한 락을 제공하지 않습니다.

- `Arc::clone`을 통해 여러 스레드가 `&T`를 동시에 얻을 수 있으므로 **`T: Sync`**가 필요합니다.
- 마지막으로 `Arc`를 버리는(Drop) 스레드가 `T`의 소멸자를 실행할 수 있으므로, `T`가 다른 스레드에서 해제되어도 안전한 **`T: Send`**가 필요합니다.

### 케이스 3: `Mutex<T>`가 `T: Send`만으로 `Sync`가 되는 마법

`RwLock<T>`와 달리 `Mutex<T>`는 `T: Sync`를 요구하지 않습니다. `Mutex`는 한 번에 오직 **하나의 스레드**에만 `&T` 또는 `&mut T` 접근을 허용하므로, 내부의 `T`를 절대 동시에 읽을 일이 없기 때문입니다. 따라서 `Mutex<RefCell<i32>>`나 `Mutex<Sender<i32>>`처럼 `!Sync`인 타입도 `Mutex`로 감싸면 스레드 간 공유(`Sync`)가 가능해집니다.

```rust
use std::cell::RefCell;
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    // RefCell은 !Sync이지만 Send이므로, Mutex로 감싸면 Sync가 됩니다.
    let shared = Arc::new(Mutex::new(RefCell::new(0_i32)));
    let s1 = Arc::clone(&shared);

    let handle = thread::spawn(move || {
        let guard = s1.lock().unwrap();
        *guard.borrow_mut() += 10;
    });

    handle.join().unwrap();
    println!("값: {}", shared.lock().unwrap().borrow());
}
```

### 케이스 4: `MutexGuard<'a, T>`가 왜 `!Send`인가?

Linux의 `pthread_mutex_unlock` 등 여러 OS 뮤텍스 구현은 **"락을 획득한 동일한 스레드에서 락을 해제해야 한다"**는 규칙을 갖습니다. 만약 `MutexGuard`를 다른 스레드로 넘겨 그곳에서 `Drop`되면 정의되지 않은 동작(UB)이 발생합니다.

이 성질은 11장의 **비동기 Rust(`async/await`)**에서 매우 중요해집니다. Tokio의 멀티스레드 런타임은 `.await` 지점에서 태스크를 다른 워커 스레드로 옮길 수 있으므로, `std::sync::MutexGuard`를 쥔 채 `.await`를 호출하면 **"`Future`가 `Send`가 아니다"**라는 컴파일 에러가 발생합니다.

```rust
// 잘못된 패턴: std::sync::MutexGuard가 .await 경계를 넘어감
// async fn bad(state: &std::sync::Mutex<u32>) {
//     let mut g = state.lock().unwrap();
//     *g += 1;
//     tokio::time::sleep(std::time::Duration::from_millis(10)).await; // 컴파일 에러!
// }

// 올바른 패턴: 락 범위를 블록으로 감싸 .await 전에 guard를 drop
async fn good(state: &std::sync::Mutex<u32>) {
    {
        let mut g = state.lock().unwrap();
        *g += 1;
    } // 여기서 MutexGuard 즉시 해제!
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
}
```

---

## 3.4 Auto Trait 전파와 의도적 `!Send` / `!Sync` 표현

사용자 정의 구조체는 모든 필드의 `Send`/`Sync` 성질을 자동으로 상속합니다.

```rust
use std::rc::Rc;

struct SafeConfig {
    name: String,      // Send + Sync
    retries: usize,    // Send + Sync
}
// SafeConfig는 자동으로 Send + Sync

struct LocalContext {
    name: String,      // Send + Sync
    cache: Rc<String>, // !Send + !Sync
}
// LocalContext는 자동으로 !Send + !Sync
```

### 안정 Rust에서 타입을 의도적으로 `!Send` / `!Sync`로 만들기

`impl !Send for MyType {}` 같은 부정 구현(Negative Impl) 문법은 아직 nightly 전용입니다. 안정(Stable) Rust에서 어떤 타입을 명시적으로 `!Send` 또는 `!Sync`로 제한하고 싶다면 **`PhantomData`**를 사용합니다.

```rust
use std::cell::Cell;
use std::marker::PhantomData;
use std::rc::Rc;

// !Send + !Sync로 만들고 싶을 때
pub struct LocalOnly {
    id: u64,
    _marker: PhantomData<Rc<()>>, // 런타임 메모리 크기 0 바이트
}

// Send는 허용하되 !Sync로만 만들고 싶을 때
pub struct NotSync {
    id: u64,
    _marker: PhantomData<Cell<()>>,
}

fn assert_send<T: Send>() {}
fn assert_sync<T: Sync>() {}

fn main() {
    assert_send::<NotSync>();
    // assert_sync::<NotSync>();   // 컴파일 에러!
    // assert_send::<LocalOnly>(); // 컴파일 에러!
}
```

> [!TIP]
> `PhantomData`는 ZST(Zero-Sized Type)이므로 구조체의 런타임 메모리 크기를 단 1바이트도 늘리지 않으면서 컴파일 타임 타입 제약만 정확히 부여합니다. 위 예제처럼 `fn assert_send<T: Send>()` 정적 단언 함수를 테스트 코드에 두면, 향후 리팩터링 중 실수로 `!Send` 필드가 추가되는 일을 즉시 잡아낼 수 있습니다.

---

## 3.5 `unsafe impl Send / Sync` 작성 시 불변식

원시 포인터(`*const T`, `*mut T`)를 포함하는 안전한 추상화를 만들 때에는 컴파일러가 `Send`/`Sync`를 자동 구현해 주지 않습니다. 이 경우 개발자가 직접 `unsafe impl Send` 또는 `unsafe impl Sync`를 작성할 수 있지만, **단 하나의 조건이라도 어기면 UB(데이터 레이스)**가 됩니다.

```rust
use std::ptr::NonNull;

/// 소유권을 독점하며 절대 별칭(Alias)을 외부로 노출하지 않는 단순 래퍼 예시
pub struct UniquePtr<T> {
    ptr: NonNull<T>,
}

// SAFETY: `UniquePtr<T>`는 `Box<T>`와 동일하게 힙 할당된 `T`의 유일한 소유권을 가집니다.
// 소유권 이전 시 `T`가 다른 스레드에서 사용·해제되므로 `T: Send`가 요구됩니다.
unsafe impl<T: Send> Send for UniquePtr<T> {}

// SAFETY: `UniquePtr<T>`에 대한 `&UniquePtr<T>`는 내부 `T`의 `&T`만 허용하며
// 동기화 없는 내부 가변성을 제공하지 않으므로 `T: Sync`이면 스레드 간 공유가 안전합니다.
unsafe impl<T: Sync> Sync for UniquePtr<T> {}
```

`unsafe impl Send / Sync`를 작성할 때는 다음 체크리스트를 반드시 검증하세요.

1. **제네릭 바운드 누락 여부**: `unsafe impl<T> Send for Wrapper<T>`처럼 `T: Send` 바운드를 빼먹으면, `Wrapper<Rc<i32>>`가 `Send`가 되는 치명적 건전성(Soundness) 버그가 발생합니다.
2. **외부 FFI/OS 스레드 어피니티**: 내부 핸들이 C 라이브러리의 TLS(Thread-Local Storage)나 GUI 메인 스레드에 묶여 있다면 `Send`를 구현해서는 안 됩니다.
3. **`// SAFETY:` 주석 필수**: 왜 이 구현이 데이터 레이스와 UB를 일으키지 않는지 불변식을 명시적으로 기록합니다.

---

## 3.6 실무에서 자주 만나는 `Send`/`Sync` 컴파일 에러 해결법

### 1. 트레이트 객체 `Box<dyn Error>`를 스레드 간에 넘길 때

```rust
use std::error::Error;

// 에러 반환 타입에 `+ Send + Sync`를 붙이면 thread::spawn / Tokio 태스크에서 안전하게 전달 가능
type BoxError = Box<dyn Error + Send + Sync + 'static>;

fn parse_port(s: &str) -> Result<u16, BoxError> {
    let port: u16 = s.parse()?;
    Ok(port)
}
```

### 2. 컴파일러 에러 메시지 읽는 법

`error[E0277]: Future cannot be sent between threads safely` 같은 에러는 길어 보이지만, 핵심은 맨 아래 `note: future is not Send as this value is used across an await` 한 줄에 있습니다. 문제의 변수가 어느 줄에서 생성되어 어느 `.await`까지 살아남는지 확인한 뒤, 블록 `{ ... }`으로 조기에 `drop`하거나 `Arc`·`tokio::sync::Mutex`로 교체하면 대부분 깔끔하게 해결됩니다.

---

## 요약

- **`Send`**는 소유권의 스레드 간 이동, **`Sync`**는 불변 참조(`&T`)의 스레드 간 공유를 뜻하며 **`T: Sync ⇔ &T: Send`** 관계가 성립합니다.
- `Rc<T>`는 `!Send + !Sync`, `RefCell<T>`는 `Send + !Sync`, `Mutex<T>`는 `T: Send`만으로 `Sync`, `MutexGuard<T>`는 OS 제약 때문에 `!Send`입니다.
- 안정 Rust에서 의도적으로 스레드 이동/공유를 금지할 때는 0바이트 마커인 `PhantomData<Rc<()>>` 또는 `PhantomData<Cell<()>>`를 사용합니다.
- `unsafe impl Send / Sync`는 제네릭 바운드(`T: Send`, `T: Sync`)와 FFI 스레드 제약을 철저히 검증하고 `// SAFETY:` 주석으로 근거를 남겨야 합니다.

## 연습문제

1. **등가 관계 증명**: `std::cell::Cell<u64>`가 `Send`이지만 `!Sync`인 이유를 `T: Sync ⇔ &T: Send` 등가 관계에 대입하여 설명해 보세요.
2. **정적 단언 테스트 작성**: `fn assert_send_sync<T: Send + Sync>() {}` 함수를 작성하고, `Arc<Mutex<Vec<String>>>`, `Mutex<RefCell<u8>>`, `Box<dyn std::error::Error + Send + Sync>` 세 타입이 모두 통과하는지 `cargo test`로 검증해 보세요.
3. **잘못된 `unsafe impl` 찾기**: 어떤 개발자가 `struct MyBox<T>(*mut T);`에 대해 `unsafe impl<T> Send for MyBox<T> {}`를 작성했습니다. `T`에 대한 바운드 누락이 어떤 데이터 레이스로 이어질 수 있는지 구체적인 코드 시나리오를 들어 설명해 보세요.
4. **`Send` 미래(Future) 고치기**: `std::sync::Mutex<Vec<i32>>`를 인자로 받아 값을 추가하고 10ms 대기한 뒤 길이를 반환하는 `async fn`을 작성할 때, `MutexGuard`가 `.await` 경계를 넘지 않도록 블록 스코프를 이용해 수정해 보세요.

---

[◀ 이전: 2장. 스레드와 Scoped Threads](ch02-스레드와ScopedThreads.md) | [📖 목차](00-목차.md) | [다음: 4장. 메시지 패싱과 채널: mpsc와 Crossbeam ▶](ch04-메시지패싱과채널_mpsc와Crossbeam.md)
