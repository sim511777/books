# 2장. 스레드와 Scoped Threads

[◀ 이전: 1장. Rust 동시성 철학과 메모리 안전성](ch01-Rust동시성철학과메모리안전성.md) | [📖 목차](00-목차.md) | [다음: 3장. Send와 Sync 트레이트 심화 ▶](ch03-Send와Sync트레이트심화.md)

---

## 2.1 Rust의 스레드 모델: 1:1 OS 스레드

Rust 표준 라이브러리의 `std::thread`는 **1:1 모델**을 채택합니다. 즉, `thread::spawn`을 한 번 호출하면 운영체제(OS)의 네이티브 스레드(Linux의 `pthread`, Windows의 Win32 스레드)가 정확히 하나 생성됩니다. Go의 고루틴이나 Erlang의 프로세스 같은 M:N 그린 스레드 런타임을 기본으로 내장하지 않는 이유는 **제로 런타임 오버헤드** 원칙 때문입니다.

| 항목 | OS 스레드 (`std::thread`) | 비동기 태스크 (`tokio::spawn`) |
|---|---|---|
| **생성 비용** | 수십 마이크로초 (커널 진입 필요) | 수백 나노초 (힙 할당 + 큐 삽입) |
| **기본 메모리** | 수 MB 가상 스택(보통 2MB, 플랫폼별 상이) | 수백 바이트~수 KB 상태 머신 |
| **스케줄링 주체** | OS 커널 (선점형, Preemptive) | 유저 스페이스 런타임 (협력적, Cooperative) |
| **적합한 워크로드** | CPU 연산, 블로킹 C 라이브러리/파일 I/O | 수만~수십만 동시 네트워크 I/O |

> [!NOTE]
> 수백~수천 개 이상의 네트워크 연결을 다룰 때는 9장 이후의 비동기(Tokio) 모델을 사용하고, CPU 코어 수와 비슷한 개수의 장기 워커나 짧은 데이터 병렬 처리에는 OS 스레드(`std::thread` 또는 Rayon)를 사용하는 것이 정석입니다.

---

## 2.2 `thread::spawn`, `JoinHandle`, `move` 클로저

가장 기본적인 스레드 생성 API는 `std::thread::spawn`입니다. 시그니처는 다음과 같습니다.

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

이 시그니처 하나에 Rust 동시성의 핵심 제약이 모두 담겨 있습니다.

- `F: FnOnce() -> T`: 새 스레드는 클로저를 딱 한 번 실행하고 `T` 타입의 결과를 돌려줍니다.
- `F: Send`, `T: Send`: 클로저가 캡처한 환경과 반환값 `T`는 스레드 경계를 넘어 이동할 수 있어야 합니다(3장에서 심화 학습).
- `F: 'static`, `T: 'static`: 생성된 스레드가 호출자 함수보다 더 오래 살아남을 수 있으므로, 수명이 짧은 지역 참조를 캡처할 수 없습니다.

### 반환값 회수와 `move` 클로저

```rust
use std::thread;

fn compute_squares(numbers: Vec<i64>) -> Vec<i64> {
    let mid = numbers.len() / 2;
    let mut numbers = numbers;
    let right = numbers.split_off(mid);
    let left = numbers;

    let h1 = thread::spawn(move || left.into_iter().map(|x| x * x).collect::<Vec<_>>());
    let h2 = thread::spawn(move || right.into_iter().map(|x| x * x).collect::<Vec<_>>());

    let mut result = h1.join().expect("왼쪽 워커 패닉");
    result.extend(h2.join().expect("오른쪽 워커 패닉"));
    result
}

fn main() {
    let out = compute_squares(vec![1, 2, 3, 4, 5, 6]);
    println!("제곱 결과: {out:?}");
}
```

실행 결과:

```text
제곱 결과: [1, 4, 9, 16, 25, 36]
```

### 패닉 전파와 `JoinHandle` 누락 시 동작

자식 스레드 내부에서 `panic!`이 발생해도 프로세스 전체가 즉시 죽지 않습니다. 해당 패닉은 `JoinHandle::join()`의 반환값인 `Err(Box<dyn Any + Send + 'static>)`로 감싸져 부모 스레드에 전달됩니다.

```rust
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        panic!("워커 내부 오류 발생!");
    });

    match handle.join() {
        Ok(()) => println!("정상 종료"),
        Err(payload) => {
            if let Some(msg) = payload.downcast_ref::<&str>() {
                eprintln!("자식 스레드 패닉 감지: {msg}");
            } else if let Some(msg) = payload.downcast_ref::<String>() {
                eprintln!("자식 스레드 패닉 감지: {msg}");
            } else {
                eprintln!("자식 스레드 알 수 없는 패닉");
            }
        }
    }
}
```

실행 결과:

```text
자식 스레드 패닉 감지: 워커 내부 오류 발생!
```

> [!WARNING]
> `JoinHandle`을 `join()`하지 않고 그냥 버리면(Drop), 스레드가 종료되지 않고 **분리(detach)**됩니다. 그 상태에서 `main` 스레드가 끝나면 OS는 아직 실행 중인 자식 스레드를 정리 절차(`Drop`) 없이 강제 종료합니다. 실무에서는 항상 핸들을 모아 `join()`하거나 종료 채널을 연결하세요.

---

## 2.3 Scoped Threads (`std::thread::scope`)

`thread::spawn`의 `'static` 제약 때문에, 읽기 전용 큰 슬라이스나 지역 변수를 여러 스레드가 잠깐 나누어 처리하고 싶을 때도 매번 `Arc`로 감싸거나 데이터를 복제(`.clone()`)해야 했습니다. Rust 1.63에서 안정화된 **`std::thread::scope`**는 이 불편을 깔끔하게 해결합니다.

### 왜 `'static`이 필요 없는가?

`thread::scope(|s| { ... })`는 **클로저가 반환되기 전에 `s`에서 생성된 모든 스레드가 반드시 종료(`join`)됨을 보장**합니다. 명시적으로 `handle.join()`을 호출하지 않더라도, `scope`가 끝나는 시점에 컴파일러가 보장하는 구조적 라이프타임 안에서 모든 자식 스레드를 기다립니다.

따라서 자식 스레드는 바깥 스코프에 선언된 지역 변수의 **불변 참조(`&T`)**를 여러 개 동시에 빌리거나, 서로 겹치지 않는 슬라이스의 **가변 참조(`&mut [T]`)**를 안전하게 나눌 수 있습니다.

### 예제 1: 지역 변수를 불변 참조로 공유하기

```rust
use std::thread;

fn main() {
    let numbers = vec![10, 20, 30, 40, 50, 60];
    let threshold = 25;

    let (sum, count_above) = thread::scope(|s| {
        let h_sum = s.spawn(|| {
            // `numbers`는 Arc 없이 불변 참조 `&Vec<i32>`로 직접 빌림!
            numbers.iter().sum::<i32>()
        });

        let h_count = s.spawn(|| {
            // 여러 스레드가 동시에 `numbers`와 `threshold`를 읽어도 안전
            numbers.iter().filter(|&&n| n > threshold).count()
        });

        (h_sum.join().unwrap(), h_count.join().unwrap())
    });

    println!("합계: {sum}, {threshold} 초과 개수: {count_above}");
    // scope가 끝난 뒤에도 `numbers`의 소유권은 여전히 main에 있습니다.
    println!("원본 길이: {}", numbers.len());
}
```

실행 결과:

```text
합계: 210, 25 초과 개수: 4
원본 길이: 6
```

### 예제 2: `chunks_mut`로 가변 슬라이스 병렬 변환하기

`std::thread::scope`의 진가는 데이터를 복사하지 않고 **제자리(in-place)에서 병렬 수정**할 때 발휘됩니다.

```rust
use std::thread;

fn parallel_scale(data: &mut [i64], factor: i64, workers: usize) {
    let chunk_size = data.len().div_ceil(workers.max(1));

    thread::scope(|s| {
        for chunk in data.chunks_mut(chunk_size) {
            s.spawn(move || {
                for v in chunk.iter_mut() {
                    *v *= factor;
                }
            });
        }
    });
}

fn main() {
    let mut values: Vec<i64> = (1..=10).collect();
    parallel_scale(&mut values, 3, 4);
    println!("변환 결과: {values:?}");
}
```

실행 결과:

```text
변환 결과: [3, 6, 9, 12, 15, 18, 21, 24, 27, 30]
```

> [!TIP]
> `chunks_mut`는 반환하는 각 슬라이스가 메모리상에서 **절대 겹치지 않음**을 타입 시스템으로 보장합니다. 덕분에 각 스레드가 서로 다른 청크에 `&mut [i64]`로 접근해도 `Mutex`나 `Arc` 없이 100% 데이터 레이스 프리(Data-Race Free)로 병렬 연산이 가능합니다.

### 예제 3: `std::thread::scope`에서의 패닉 처리

만약 `scope` 내부의 자식 스레드가 패닉하고 사용자가 그 핸들을 직접 `join()`하지 않더라도, `scope` 함수 자체가 반환되기 전에 패닉을 감지하여 바깥으로 다시 패닉(`resume_unwind`)합니다. 따라서 자식 스레드의 실패가 조용히 삼켜지지 않습니다.

---

## 2.4 스레드 설정과 운영체제 튜닝 (`Builder`, `available_parallelism`)

프로덕션 환경에서는 스레드에 이름을 부여해 로그·프로파일러(`perf`, `htop`, 디버거)에서 쉽게 식별하고, 스택 크기나 병렬도를 제어해야 합니다.

### `available_parallelism()`으로 워커 수 결정

컨테이너(Docker/Kubernetes) 환경에서는 물리 코어 수보다 `cgroup` CPU 쿼터가 더 작을 수 있습니다. Rust 표준 라이브러리의 `std::thread::available_parallelism()`은 OS의 어피니티와 환경 제약을 반영한 권장 병렬도를 반환합니다.

```rust
use std::num::NonZeroUsize;
use std::thread;

fn worker_count() -> usize {
    thread::available_parallelism()
        .map(NonZeroUsize::get)
        .unwrap_or(1)
}
```

### `std::thread::Builder`로 이름과 스택 크기 지정

```rust
use std::io;
use std::thread;

fn main() -> io::Result<()> {
    let builder = thread::Builder::new()
        .name("metrics-flusher".into())
        .stack_size(1024 * 1024); // 1 MiB

    let handle = builder.spawn(|| {
        let current = thread::current();
        println!("실행 중인 스레드 이름: {:?}", current.name());
        42
    })?;

    let val = handle.join().expect("스레드 패닉");
    println!("반환값: {val}");
    Ok(())
}
```

실행 결과:

```text
실행 중인 스레드 이름: Some("metrics-flusher")
반환값: 42
```

> [!NOTE]
> `thread::spawn`은 스레드 생성 실패 시 즉시 패닉하지만, `Builder::spawn`은 `io::Result<JoinHandle<T>>`를 반환합니다. 리소스가 제한된 서버 환경에서는 `Builder::spawn`으로 실패를 안전하게 처리할 수 있습니다.

### 스레드 파킹(`park` / `unpark`)과 `thread_local!`

- **`thread::park()` / `Thread::unpark()`**: 스레드당 1개의 이진 토큰(Permit)을 이용해 스레드를 잠재우고 깨우는 저수준 프리미티브입니다. `unpark()`가 먼저 호출되어도 토큰이 유지되므로 신호 유실은 없지만, OS에 의해 **Spurious Wakeup(허위 기상)**이 발생할 수 있어 반드시 조건 루프와 함께 써야 합니다.
- **`thread_local!`**: 각 OS 스레드마다 독립적인 정적 변수를 갖습니다. 난수 생성기, 재사용 버퍼, 추적 컨텍스트 등을 락 없이 스레드별로 유지할 때 유용합니다.

```rust
use std::cell::RefCell;
use std::thread;

thread_local! {
    static SCRATCH_BUF: RefCell<String> = RefCell::new(String::with_capacity(256));
}

fn format_with_scratch(tag: &str) -> String {
    SCRATCH_BUF.with(|buf| {
        let mut s = buf.borrow_mut();
        s.clear();
        s.push_str(tag);
        s.push_str(":ok");
        s.clone()
    })
}

fn main() {
    let h = thread::spawn(|| format_with_scratch("worker"));
    println!("{} / {}", format_with_scratch("main"), h.join().unwrap());
}
```

---

## 2.5 흔한 함정과 모범 사례

1. **스레드 과다 생성 금지**: 요청마다 `thread::spawn`을 호출하는 구조는 트래픽 급증 시 메모리 고갈과 컨텍스트 스위칭 폭증으로 이어집니다. 작업 수보다 훨씬 적은 고정 워커 풀(Rayon)이나 비동기 런타임(Tokio)을 사용하세요.
2. **스레드 안의 `scope`에서 장시간 블로킹 주의**: `scope`는 **가장 느린 자식 스레드**가 끝날 때까지 호출자를 블로킹합니다. 작업 크기가 들쭉날쭉하면 전체 지연 시간이 꼬리 지연(Tail Latency)에 묶입니다.
3. **항상 스레드 이름 붙이기**: 운영 장애 시 `thread-12` 같은 이름 대신 `"db-pool-writer"`, `"log-rotator"` 같은 명확한 이름이 있으면 스택 트레이스 분석 시간이 극적으로 단축됩니다.
4. **불필요한 `move` 확인**: `thread::spawn`과 달리 `scope.spawn`에서는 가변 참조를 넘길 때 반복문 변수 수명을 위해 `move`를 붙이지만, 불변 참조는 단순히 빌리기만 해도 됩니다.

---

## 요약

- `std::thread`는 1:1 OS 네이티브 스레드이며, `spawn`은 `FnOnce() -> T + Send + 'static` 바운드를 요구합니다.
- `JoinHandle::join()`으로 반환값을 받고 자식 스레드의 패닉을 안전하게 처리해야 합니다.
- **`std::thread::scope`**는 스코프 종료 시 모든 자식 스레드의 완료를 보장하므로, `'static` 제약과 `Arc` 없이 지역 변수를 불변/가변으로 안전하게 빌려 병렬 처리할 수 있습니다.
- `Builder`로 스레드 이름·스택 크기·생성 실패(`io::Result`)를 제어하고, `available_parallelism()`으로 환경에 맞는 병렬도를 계산합니다.

## 연습문제

1. **병렬 단어 수 세기**: 긴 `&str` 텍스트를 공백 경계가 깨지지 않게 `N`개 청크로 나눈 뒤, `std::thread::scope`로 각 청크의 단어 수와 가장 긴 단어의 길이를 병렬로 계산해 합산하는 함수를 작성해 보세요.
2. **패닉 복구**: `thread::scope` 내부에서 3개의 스레드를 생성하고, 그중 1개가 패닉할 때 나머지 결과를 모두 잃지 않도록 각 `ScopedJoinHandle::join()`의 `Result`를 개별 처리하는 예제를 작성해 보세요.
3. **오버헤드 비교**: `1..=100_000`의 합을 구할 때 (a) 단일 스레드 합산과 (b) `thread::scope` 4스레드 합산의 실행 시간을 `std::time::Instant`로 측정해 보세요. 왜 작은 데이터에서는 스레드 생성 비용이 연산 시간보다 큰지 설명해 보세요.
4. **스레드 이름과 에러 처리**: `Builder::new().name(...)`을 사용해 4개의 워커 스레드를 생성하고, 각 스레드가 자신의 이름과 계산 결과를 튜플 `(String, u64)`로 반환하도록 구현해 보세요.

---

[◀ 이전: 1장. Rust 동시성 철학과 메모리 안전성](ch01-Rust동시성철학과메모리안전성.md) | [📖 목차](00-목차.md) | [다음: 3장. Send와 Sync 트레이트 심화 ▶](ch03-Send와Sync트레이트심화.md)
