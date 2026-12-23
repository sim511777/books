# 5장. 공유 상태: Mutex, RwLock, Arc

[◀ 이전: 4장. 메시지 패싱과 채널: mpsc와 Crossbeam](ch04-메시지패싱과채널_mpsc와Crossbeam.md) | [📖 목차](00-목차.md) | [다음: 6장. 원자적 타입과 Ordering ▶](ch06-원자적타입과Ordering.md)

---

모든 동시성 문제를 채널로만 풀 수 있는 것은 아닙니다. 수백만 건의 읽기 요청을 처리하는 인메모리 캐시, 여러 워커가 함께 갱신하는 메트릭 집계 테이블, 연결 풀(Connection Pool)처럼 **하나의 공유 상태를 여러 스레드가 제자리에서 읽고 수정해야 하는 상황**에서는 공유 상태 동시성이 훨씬 단순하고 빠릅니다.

다른 언어의 뮤텍스(Mutex)는 개발자의 주의력에 의존해 "락을 걸고 데이터에 접근한다"는 규약을 지킵니다. 하지만 Rust는 타입 시스템으로 **데이터 자체를 `Mutex<T>`나 `RwLock<T>` 안에 가두어**, 락을 획득한 가드(`MutexGuard<T>`)를 통해서만 내부 데이터에 접근할 수 있게 강제합니다. 이 장에서는 `Arc`, `Mutex`, `RwLock`의 내부 가변성과 동작 원리, 락 포이즈닝(Lock Poisoning), 데드락 방지 전략, 그리고 실무 성능 최적화 기법을 다룹니다.

---

## 5.1 내부 가변성과 `Arc<Mutex<T>>`의 결합 원리

Rust의 기본 빌림 규칙은 "불변 참조(`&T`)는 여러 개 가능하지만 가변 참조(`&mut T`)는 단 하나만 가능하다"입니다. 여러 스레드가 동시에 값을 수정하려면 이 규칙을 런타임 검증으로 옮겨 주는 **내부 가변성(Interior Mutability)** 타입이 필요합니다.

- 단일 스레드 환경: `Rc<RefCell<T>>`
- 멀티 스레드 환경: **`Arc<Mutex<T>>`** 또는 **`Arc<RwLock<T>>`**

```mermaid
flowchart TB
    T1["스레드 1 (Arc::clone)"] --> ARC["Arc 제어 블록 (원자적 참조 카운트)"]
    T2["스레드 2 (Arc::clone)"] --> ARC
    ARC --> M["Mutex&lt;T&gt; (락 상태 + 데이터 T)"]
```

각 타입의 역할을 분리해 이해하면 구조가 명확해집니다.

1. **`Arc<T>` (Atomically Reference Counted)**: 힙에 할당된 `T`의 소유권을 여러 스레드가 공유합니다. 복제(`Arc::clone`)와 드롭 시 내부 참조 카운터를 원자적(Atomic) 연산으로 증감합니다. 단, `Arc<T>`만으로는 `&T`만 얻을 수 있으므로 내부 값을 바꿀 수 없습니다.
2. **`Mutex<T>` (Mutual Exclusion)**: 런타임에 단 하나의 스레드만 `T`에 대한 배타적 가변 접근(`&mut T`)을 얻도록 보장합니다. `T: Send`이기만 하면 `Mutex<T>`는 `Send + Sync`가 됩니다.

### 기본 사용법과 `MutexGuard`의 수명

`lock()`을 호출하면 `Result<MutexGuard<'_, T>, PoisonError<...>>`를 반환합니다. `MutexGuard`는 **RAII(Resource Acquisition Is Initialization)** 패턴으로 구현되어 `Deref`/`DerefMut`을 통해 내부 `T`에 접근하고, 스코프를 벗어나 드롭되는 순간 자동으로 락을 해제합니다.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0_u64));
    let mut handles = Vec::new();

    for _ in 0..8 {
        let counter_ref = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..10_000 {
                let mut guard = counter_ref.lock().expect("뮤텍스 락 획득 실패");
                *guard += 1;
                // guard가 이 줄 끝에서 drop되며 락이 자동 해제됩니다.
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("최종 카운터 값: {}", *counter.lock().unwrap());
}
```

실행 결과:

```text
최종 카운터 값: 80000
```

> [!TIP]
> **`Arc::clone(&x)` vs `x.clone()`**
>
> 두 표현은 완전히 동일한 동작을 하지만, Rust 커뮤니티에서는 `Arc::clone(&counter)`처럼 명시적으로 호출해 "데이터를 깊은 복사하는 것이 아니라 참조 카운트만 1 증가시킨다"는 의도를 코드에 드러내는 것을 권장합니다.

---

## 5.2 임계 영역(Critical Section) 최소화하기

`MutexGuard`가 살아 있는 동안 다른 스레드는 모두 대기합니다. 파일 I/O, 네트워크 요청, 무거운 계산을 락 안에서 수행하면 멀티 스레드 프로그램이 사실상 싱글 스레드처럼 느려집니다.

```rust
use std::sync::{Arc, Mutex};

fn slow_compute(x: u64) -> u64 {
    // 비용이 큰 계산을 시뮬레이션
    (0..1000).fold(x, |acc, i| acc.wrapping_add(i))
}

fn bad_update(shared: &Arc<Mutex<Vec<u64>>>, input: u64) {
    let mut guard = shared.lock().unwrap();
    let result = slow_compute(input); // 나쁨: 계산 내내 락 점유!
    guard.push(result);
}

fn good_update(shared: &Arc<Mutex<Vec<u64>>>, input: u64) {
    let result = slow_compute(input); // 좋음: 락 밖에서 계산 수행
    let mut guard = shared.lock().unwrap();
    guard.push(result); // 아주 짧은 push만 락 안에서 수행
}
```

명시적인 중괄호 `{ ... }` 스코프나 `drop(guard)`를 사용하면 락이 해제되는 정확한 시점을 눈으로 쉽게 제어할 수 있습니다.

```rust
fn process_and_log(state: &Mutex<Vec<String>>, msg: String) {
    let snapshot_len = {
        let mut list = state.lock().unwrap();
        list.push(msg);
        list.len()
    }; // 여기서 MutexGuard 해제

    // I/O 작업은 락 해제 이후 수행
    println!("현재 누적 로그 수: {snapshot_len}");
}
```

> [!WARNING]
> **주의: `if let Ok(x) = m.lock()`의 숨은 수명 함정**
>
> Rust에서 `while let`이나 `if let` 조건식의 임시 값은 블록이 **끝날 때까지** 살아 있습니다. 따라서 다음 코드는 `sleep` 동안에도 락을 계속 잡고 있습니다.
>
> ```rust
> if let Some(val) = mutex.lock().unwrap().pop() {
>     // 주의! 여기서도 MutexGuard가 살아 있어 다른 스레드가 대기합니다!
>     std::thread::sleep(std::time::Duration::from_secs(1));
>     println!("{val}");
> }
> ```
>
> 락을 즉시 풀려면 값을 지역 변수로 먼저 꺼내야 합니다.
>
> ```rust
> let maybe_val = mutex.lock().unwrap().pop(); // 문장 끝에서 즉시 락 해제
> if let Some(val) = maybe_val {
>     std::thread::sleep(std::time::Duration::from_secs(1));
>     println!("{val}");
> }
> ```

---

## 5.3 락 포이즈닝(Lock Poisoning)의 이해와 대처

어떤 스레드가 `MutexGuard`를 보유한 채 **패닉(panic!)**하면, 보호하던 내부 데이터가 절반만 수정된 비일관적 상태에 놓일 수 있습니다. `std::sync::Mutex`와 `std::sync::RwLock`은 이를 감지해 해당 락을 **포이즈닝(Poisoned)** 상태로 표시합니다. 이후 다른 스레드가 `lock()`을 호출하면 `Err(PoisonError<MutexGuard<T>>)`를 반환합니다.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let data = Arc::new(Mutex::new(vec![1, 2, 3]));
    let data_clone = Arc::clone(&data);

    let handle = thread::spawn(move || {
        let mut v = data_clone.lock().unwrap();
        v.push(4);
        panic!("작업 중 예기치 않은 오류 발생!");
    });

    // 워커 스레드의 패닉을 확인
    assert!(handle.join().is_err());

    // 이후 메인 스레드에서 lock()을 호출하면 PoisonError 반환
    match data.lock() {
        Ok(guard) => println!("정상 데이터: {:?}", *guard),
        Err(poisoned) => {
            println!("경고: 락이 포이즈닝되었습니다. 상태를 복구합니다.");
            let mut guard = poisoned.into_inner();
            // 필요시 데이터 정합성 검사 및 복구 수행
            println!("복구 전 데이터: {:?}", *guard);
            guard.retain(|&x| x <= 3);
            println!("복구 후 데이터: {:?}", *guard);
            // 명시적으로 포이즈닝 상태를 해제(Rust 1.77+)
            data.clear_poison();
        }
    }

    assert!(!data.is_poisoned());
    println!("재접근 성공: {:?}", *data.lock().unwrap());
}
```

실행 결과:

```text
경고: 락이 포이즈닝되었습니다. 상태를 복구합니다.
복구 전 데이터: [1, 2, 3, 4]
복구 후 데이터: [1, 2, 3]
재접근 성공: [1, 2, 3]
```

> [!NOTE]
> **실무에서의 락 포이즈닝 대응 전략**
>
> - **엄격한 정합성이 필요한 상태**: `lock().unwrap()`으로 패닉을 전파해 잘못된 데이터로 계속 동작하지 않도록 중단합니다.
> - **단순 통계·캐시 등 복구 가능한 상태**: `unwrap_or_else(|e| e.into_inner())`로 가드를 회수해 정합성을 맞춘 뒤 `clear_poison()`으로 상태를 정상화할 수 있습니다. (포이즈닝 오버헤드 자체가 불필요하다면 아래에서 소개할 `parking_lot::Mutex`가 좋은 대안입니다.)

---

## 5.4 `RwLock<T>`: 읽기 다중, 쓰기 배타

읽기 요청이 쓰기 요청보다 압도적으로 많은 워크로드에서는 `Mutex<T>`보다 `RwLock<T>`(Reader-Writer Lock)가 더 높은 처리량을 제공합니다.

- **`read()`**: 여러 스레드가 동시에 `RwLockReadGuard<T>`를 획득해 `&T`로 읽을 수 있습니다.
- **`write()`**: 단 하나의 스레드만 `RwLockWriteGuard<T>`를 획득해 `&mut T`로 쓸 수 있습니다. 이때 다른 모든 읽기/쓰기 스레드는 대기합니다.

```rust
use std::collections::HashMap;
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let config = Arc::new(RwLock::new(HashMap::from([
        ("timeout_ms".to_string(), "3000".to_string()),
        ("region".to_string(), "ap-northeast-2".to_string()),
    ])));

    let mut readers = Vec::new();
    for id in 0..4 {
        let cfg = Arc::clone(&config);
        readers.push(thread::spawn(move || {
            let map = cfg.read().unwrap();
            let region = map.get("region").cloned().unwrap_or_default();
            println!("[리더 {id}] region = {region}");
        }));
    }

    let cfg_writer = Arc::clone(&config);
    let writer = thread::spawn(move || {
        let mut map = cfg_writer.write().unwrap();
        map.insert("timeout_ms".to_string(), "5000".to_string());
        println!("[라이터] timeout_ms 갱신 완료");
    });

    for r in readers {
        r.join().unwrap();
    }
    writer.join().unwrap();

    println!(
        "최종 timeout_ms: {}",
        config.read().unwrap().get("timeout_ms").unwrap()
    );
}
```

### `RwLock`을 쓸 때 반드시 알아야 할 함정

1. **쓰기 기아(Writer Starvation)**: OS 기본 구현에 따라 읽기 스레드가 끊임없이 들어오면 쓰기 스레드가 오랜 시간 락을 얻지 못할 수 있습니다.
2. **읽기-쓰기 업그레이드 데드락**: 같은 스레드가 `read()` 가드를 놓지 않은 상태에서 `write()`를 호출하면 자기 자신을 영원히 기다리는 데드락에 빠집니다.
3. **쓰기가 잦을 때의 역효과**: `RwLock`은 읽기 카운터까지 관리해야 하므로 `Mutex`보다 락 획득 비용이 더 큽니다. 읽기가 압도적으로 많고(예: 90% 이상) 임계 영역이 어느 정도 길 때만 `RwLock`이 유리합니다.

| 항목 | `Mutex<T>` | `RwLock<T>` |
| :--- | :--- | :--- |
| **동시 읽기** | 불가 (항상 1개 스레드) | 가능 (여러 스레드 동시) |
| **동시 쓰기** | 불가 | 불가 |
| **락 자체 오버헤드** | 매우 낮음 | 상대적으로 높음 |
| **업그레이드 데드락** | 재진입 시 데드락 | `read()` 보유 중 `write()` 시 데드락 |
| **권장 워크로드** | 읽기/쓰기 비율 비슷, 짧은 임계 영역 | 읽기 압도적 다수(캐시, 설정 맵) |

---

## 5.5 데드락 방지와 락 순서(Lock Ordering)

두 개 이상의 `Mutex`를 동시에 잡아야 할 때, 스레드마다 락을 잡는 순서가 다르면 전형적인 **AB-BA 데드락**이 발생합니다.

- 스레드 1: `A.lock()` → `B.lock()` 시도
- 스레드 2: `B.lock()` → `A.lock()` 시도

해결책은 **전역 락 순서(Lock Ordering)**를 강제하는 것입니다. 예를 들어 계좌 이체 함수라면 계좌 ID가 작은 락을 항상 먼저 획득합니다.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

struct Account {
    id: u64,
    balance: Mutex<i64>,
}

fn transfer(from: &Account, to: &Account, amount: i64) {
    // ID가 동일한 자기 자신으로의 이체 방지
    if from.id == to.id {
        return;
    }

    // 항상 id가 작은 계좌의 락을 먼저 획득하여 데드락 원천 차단
    let (first, second) = if from.id < to.id {
        (from, to)
    } else {
        (to, from)
    };

    let mut g1 = first.balance.lock().unwrap();
    let mut g2 = second.balance.lock().unwrap();

    if from.id < to.id {
        *g1 -= amount;
        *g2 += amount;
    } else {
        *g2 -= amount;
        *g1 += amount;
    }
}

fn main() {
    let a = Arc::new(Account { id: 1, balance: Mutex::new(1000) });
    let b = Arc::new(Account { id: 2, balance: Mutex::new(1000) });

    let a1 = Arc::clone(&a);
    let b1 = Arc::clone(&b);
    let t1 = thread::spawn(move || {
        for _ in 0..500 {
            transfer(&a1, &b1, 1);
        }
    });

    let a2 = Arc::clone(&a);
    let b2 = Arc::clone(&b);
    let t2 = thread::spawn(move || {
        for _ in 0..500 {
            transfer(&b2, &a2, 1);
        }
    });

    t1.join().unwrap();
    t2.join().unwrap();

    println!(
        "최종 잔액 - A: {}, B: {}",
        *a.balance.lock().unwrap(),
        *b.balance.lock().unwrap()
    );
}
```

실행 결과:

```text
최종 잔액 - A: 1000, B: 1000
```

> [!IMPORTANT]
> **Rust의 `Mutex`는 재진입(Reentrant)을 지원하지 않습니다.**
>
> 같은 스레드가 이미 잠근 `Mutex`를 해제하기 전에 다시 `lock()`하면 즉시 데드락에 걸립니다. 함수 A가 락을 잡은 채 함수 B를 호출하고, 함수 B도 같은 락을 잡으려 하면 멈추게 됩니다. 이런 경우 내부 헬퍼 함수가 `&mut T`를 직접 인자로 받도록 시그니처를 설계하세요.

---

## 5.6 실무 성능 팁: `parking_lot`과 샤딩(Sharding)

### 1. `parking_lot::Mutex` / `RwLock`

Rust 실무 프로젝트에서는 표준 라이브러리 대신 `parking_lot` 크레이트를 매우 자주 사용합니다.

- 메모리 크기가 훨씬 작습니다 (`parking_lot::Mutex<T>`는 내부적으로 1바이트 상태만 사용).
- 경합이 없는 빠른 경로(Fast Path)에서 유저 스페이스 원자적 연산만으로 처리되어 매우 빠릅니다.
- 락 포이즈닝이 없어 `.lock()`이 `Result`가 아닌 `MutexGuard<T>`를 바로 반환합니다.
- `parking_lot::RwLock`은 쓰기 기아를 방지하는 공정성 정책과 업그레이드 가능한 읽기 락(`upgradable_read()`)을 제공합니다.

### 2. 락 샤딩(Lock Sharding)

단일 `Mutex<HashMap<K, V>>`에 수십 개 스레드가 몰리면 락 경합 때문에 코어를 늘려도 성능이 떨어집니다. 맵을 여러 개의 독립된 버킷(예: 16개 또는 64개)으로 나누고 키의 해시값으로 버킷을 선택하면 경합을 획기적으로 줄일 수 있습니다.

```rust
use std::collections::hash_map::DefaultHasher;
use std::collections::HashMap;
use std::hash::{Hash, Hasher};
use std::sync::Mutex;

pub struct ShardedMap<K, V> {
    shards: Vec<Mutex<HashMap<K, V>>>,
}

impl<K: Hash + Eq, V> ShardedMap<K, V> {
    pub fn new(shard_count: usize) -> Self {
        let shards = (0..shard_count)
            .map(|_| Mutex::new(HashMap::new()))
            .collect();
        Self { shards }
    }

    fn shard_for(&self, key: &K) -> &Mutex<HashMap<K, V>> {
        let mut hasher = DefaultHasher::new();
        key.hash(&mut hasher);
        let idx = (hasher.finish() as usize) % self.shards.len();
        &self.shards[idx]
    }

    pub fn insert(&self, key: K, value: V) -> Option<V> {
        self.shard_for(&key).lock().unwrap().insert(key, value)
    }

    pub fn get_cloned(&self, key: &K) -> Option<V>
    where
        V: Clone,
    {
        self.shard_for(key).lock().unwrap().get(key).cloned()
    }
}
```

이 패턴을 프로덕션 수준으로 다듬은 대표 크레이트가 바로 `dashmap`입니다.

---

## 요약

- `Arc<Mutex<T>>`는 소유권 공유(`Arc`)와 내부 가변성 기반 상호 배제(`Mutex`)를 조합해 안전한 공유 상태 동시성을 제공합니다.
- `MutexGuard`의 수명이 곧 임계 영역의 길이입니다. I/O나 무거운 계산은 락 밖에서 수행하고, `if let` 조건식에서 가드가 오래 살아남지 않도록 주의하세요.
- 표준 라이브러리의 `Mutex`/`RwLock`은 스레드 패닉 시 포이즈닝 상태가 되며, 필요시 `into_inner()`로 복구하고 `clear_poison()`으로 해제할 수 있습니다.
- 읽기가 압도적으로 많을 때만 `RwLock`이 유리하며, `read()` 가드 보유 중 `write()`를 호출하면 데드락이 발생합니다.
- 여러 락을 동시에 잡을 때는 전역 락 순서(Lock Ordering)를 강제하고, 경합이 심한 맵 구조에는 샤딩(Sharding)이나 `parking_lot`을 고려하세요.

## 연습문제

1. **스레드 안전한 LRU 캐시 기초**: `Arc<Mutex<HashMap<String, String>>>`로 감싼 간단한 캐시를 만들고, 4개 스레드가 동시에 읽고 쓰는 테스트를 작성하세요. 단, 캐시 미스 시 데이터를 생성하는 모의 지연(10ms)은 반드시 락 밖에서 수행하도록 구현하세요.
2. **데드락 재현과 수정**: 두 개의 `Mutex<i32>`를 반대 순서로 잠그는 데드락 코드를 의도적으로 작성해 관찰한 뒤, `try_lock()` 또는 ID 기반 락 순서 정렬로 데드락을 해결하세요.
3. **포이즈닝 복구 시뮬레이션**: 공유 벡터를 수정하다가 짝수 번째 작업에서 패닉하는 워커 스레드를 만들고, 메인 스레드에서 `PoisonError`를 잡아 마지막으로 유효한 상태를 복구한 뒤 `clear_poison()`으로 정상화하세요.
4. **벤치마크 비교**: 단일 `Mutex<HashMap<usize, usize>>`와 16-샤드 `ShardedMap`에 8개 스레드가 각 50,000번씩 `insert`/`get_cloned`를 수행하는 소요 시간을 `std::time::Instant`로 측정하고 차이를 분석하세요.

---

[◀ 이전: 4장. 메시지 패싱과 채널: mpsc와 Crossbeam](ch04-메시지패싱과채널_mpsc와Crossbeam.md) | [📖 목차](00-목차.md) | [다음: 6장. 원자적 타입과 Ordering ▶](ch06-원자적타입과Ordering.md)
