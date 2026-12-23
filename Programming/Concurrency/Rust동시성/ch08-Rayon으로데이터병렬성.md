# 8장. Rayon으로 데이터 병렬성

[◀ 이전: 7장. Condvar, Barrier, OnceLock](ch07-Condvar_Barrier_OnceLock.md) | [📖 목차](00-목차.md) | [다음: 9장. 비동기 Rust와 Future 트레이트 ▶](ch09-비동기Rust와Future트레이트.md)

---

앞선 장들에서는 스레드를 직접 생성하고 `Mutex`, `RwLock`, 채널, `Condvar`, `Barrier` 같은 동기화 프리미티브를 조합해 동시성을 제어했다. 하지만 실제 애플리케이션에서 성능 병목이 되는 작업의 상당수는 "서로 독립적인 대량 데이터를 같은 방식으로 변환·필터링·집계하는 계산(data parallelism)"이다. 이때 매번 스레드 풀을 직접 만들고 청크(chunk)를 나누며 작업 부하를 균등하게 배분하는 코드를 작성하면, 코드가 장황해질 뿐 아니라 코어 간 부하 불균형 때문에 기대한 속도 향상을 얻기 어렵다.

**Rayon**은 Rust 생태계의 대표적인 데이터 병렬성(data parallelism) 라이브러리다. 기존 이터레이터 체인의 `.iter()`를 `.par_iter()`로 바꾸는 것만으로 안전한 병렬 처리를 시작할 수 있으며, 내부적으로는 **작업 훔치기(work-stealing)** 스케줄러를 사용해 CPU 코어 활용도를 높인다. 컴파일 타임에 `Send`/`Sync` 바운드를 강제하므로 데이터 경쟁(data race)은 여전히 원천 차단된다.

---

## 8.1 데이터 병렬성과 Rayon의 핵심 철학

데이터 병렬성과 작업 병렬성(task parallelism)은 성격이 다르다. 작업 병렬성은 서로 다른 역할의 작업(예: 네트워크 수신, 디스크 저장, 메트릭 전송)을 동시에 실행하는 것이고, 데이터 병렬성은 **같은 연산을 큰 컬렉션의 여러 원소에 동시에 적용**하는 것이다.

| 구분 | 데이터 병렬성 (Rayon) | 비동기 동시성 (Tokio) |
| --- | --- | --- |
| 주 병목 | CPU 연산 집중(CPU-bound) | I/O 대기 집중(I/O-bound) |
| 실행 단위 | 워커 스레드 위 분할 작업 | 경량 비동기 태스크(`Future`) |
| 스케줄링 | 작업 훔치기(work-stealing) | 협력적 멀티태스킹(poll/wake) |
| 대표 작업 | 이미지 처리, 파싱, 정렬, 수치 집계 | HTTP/TCP 서버, DB 쿼리, 스트리밍 |
| API 감각 | `par_iter()`, `join()`, `scope()` | `async/await`, `tokio::spawn`, `select!` |

`Cargo.toml`에 Rayon을 추가해 실습 환경을 준비하자.

```toml
[dependencies]
rayon = "1.10"
```

> [!NOTE]
> Rayon은 기본적으로 전역 스레드 풀(global thread pool)을 지연 초기화한다. 별도로 스레드 수를 지정하지 않으면 논리 CPU 코어 수(`std::thread::available_parallelism`)만큼 워커 스레드를 생성한다.

---

## 8.2 병렬 이터레이터 기초: `par_iter`, `par_iter_mut`, `into_par_iter`

Rayon의 `rayon::prelude::*`를 임포트하면 표준 컬렉션(`Vec`, 슬라이스, `HashMap`, `Range` 등)에 세 가지 병렬 이터레이터 진입 메서드가 열린다.

- `par_iter()`: 불변 참조(`&T`) 병렬 순회
- `par_iter_mut()`: 가변 참조(`&mut T`) 병렬 순회
- `into_par_iter()`: 소유권(`T`) 이동 병렬 순회

```rust
use rayon::prelude::*;

fn main() {
    let numbers: Vec<i64> = (1..=10_000_000).collect();

    // 1. 불변 참조 병렬 순회: 짝수의 제곱 합 계산
    let sum_of_even_squares: i64 = numbers
        .par_iter()
        .filter(|&&x| x % 2 == 0)
        .map(|&x| x * x)
        .sum();
    println!("짝수 제곱 합: {sum_of_even_squares}");

    // 2. 가변 참조 병렬 순회: 각 원소 제자리(in-place) 변환
    let mut scores = vec![10, 20, 30, 40, 50];
    scores.par_iter_mut().for_each(|score| {
        *score += 5;
    });
    println!("보정 점수: {scores:?}");

    // 3. 소유권 이동 병렬 순회: 문자열 파싱 후 Vec 수집
    let raw = vec!["100", "200", "invalid", "300"];
    let parsed: Vec<i32> = raw
        .into_par_iter()
        .filter_map(|s| s.parse::<i32>().ok())
        .collect();
    println!("파싱 결과: {parsed:?}");
}
```

### `IndexedParallelIterator`와 순서 보장

많은 개발자가 "병렬로 `collect()`하면 순서가 섞이는 것 아닌가?"라고 걱정한다. Rayon의 `Vec`, 슬라이스, `Range`는 `IndexedParallelIterator`를 구현한다. 즉, 각 원소의 정확한 인덱스를 사전에 알 수 있으므로 병렬로 처리하더라도 `collect::<Vec<_>>()`의 결과는 **항상 원본 순서를 유지**한다.

반면 `filter`처럼 개수가 줄어드는 연산 뒤에 `zip`이나 `enumerate`를 사용하려 하면 컴파일 에러가 발생한다. `filter` 이후에는 출력 원소 수가 고정되지 않아 `IndexedParallelIterator`가 아니기 때문이다.

```rust
use rayon::prelude::*;

fn main() {
    let data = vec!["alpha", "beta", "gamma", "delta"];

    // OK: map 전후 길이가 같으므로 IndexedParallelIterator 유지
    let indexed: Vec<(usize, usize)> = data
        .par_iter()
        .enumerate()
        .map(|(idx, s)| (idx, s.len()))
        .collect();
    println!("{indexed:?}");

    // 정렬도 병렬 버전 제공
    let mut nums = vec![42, 7, 19, 3, 88, 12];
    nums.par_sort_unstable();
    println!("정렬 결과: {nums:?}");
}
```

> [!TIP]
> 비교 함수가 단순하고 동일 원소의 상대 순서(stability)가 중요하지 않다면 `par_sort()`보다 `par_sort_unstable()`이 추가 메모리 할당이 없어 훨씬 빠르다.

---

## 8.3 작업 훔치기(Work-Stealing) 스케줄러 동작 원리

Rayon이 정적 분할(`chunks`)보다 뛰어난 이유는 **동적 분할과 작업 훔치기** 덕분이다. 각 워커 스레드는 자신만의 로컬 **Deque(양방향 큐)**를 가진다.

```mermaid
flowchart LR
    subgraph W1["워커 1"]
        D1["로컬 Deque: [T4, T3, T2, T1]"]
    end
    subgraph W2["워커 2 (유휴 상태)"]
        D2["로컬 Deque: []"]
    end
    subgraph W3["워커 3"]
        D3["로컬 Deque: [T6, T5]"]
    end

    W1 -- "pop (LIFO)" --> D1
    W2 -- "steal (FIFO, 오래된 큰 작업)" --> D1
    W3 -- "pop (LIFO)" --> D3
```

1. **자기 큐에서는 LIFO**: 방금 쪼개진 작은 하위 작업을 즉시 꺼내 처리한다. 데이터가 CPU 캐시에 남아 있을 확률이 높아 **캐시 지역성(cache locality)**이 뛰어나다.
2. **유휴 스레드는 다른 큐의 반대쪽에서 FIFO로 훔치기**: 다른 스레드의 오래된 작업(대개 아직 분할되지 않은 큰 덩어리)을 통째로 가져와 다시 절반으로 나눈다.
3. **적응형 분할**: 작업량이 충분하고 모든 스레드가 바쁘면 불필요한 스레드 간 동기화를 줄이기 위해 더 이상 잘게 쪼개지 않고 순차 루프로 실행한다.

따라서 원소마다 연산 비용이 들쭉날쭉한 작업(예: 소수 판별, 크기가 다른 JSON 문서 파싱, 재귀 트리 탐색)에서도 특정 코어만 먼저 끝나 놀고 있는 현상(tail latency)을 크게 줄일 수 있다.

---

## 8.4 분할 정복: `rayon::join`과 `rayon::scope`

모든 병렬 알고리즘이 평평한 이터레이터에 맞아떨어지지는 않는다. 퀵소트, 병합정렬, 디렉터리 트리 순회, AST 분석 같은 **재귀적 분할 정복**에는 `rayon::join`이 적합하다.

### `rayon::join`

`join(a, b)`는 두 클로저를 병렬로 실행할 **기회**를 제공한다. 실제로 두 스레드가 필요한지 여부는 Rayon 런타임이 결정한다. 다른 워커 스레드가 놀고 있으면 하나를 훔쳐 가고, 모두 바쁘면 현재 스레드가 두 작업을 순서대로 처리한다.

```rust
use rayon::join;

fn parallel_quicksort<T: Ord + Send>(slice: &mut [T]) {
    // 작은 구간은 순차 정렬로 전환해 오버헤드 방지
    const SEQ_THRESHOLD: usize = 2048;
    if slice.len() <= SEQ_THRESHOLD {
        slice.sort_unstable();
        return;
    }

    let mid = partition(slice);
    let (left, right) = slice.split_at_mut(mid);
    join(
        || parallel_quicksort(left),
        || parallel_quicksort(&mut right[1..]),
    );
}

fn partition<T: Ord>(slice: &mut [T]) -> usize {
    let pivot_idx = slice.len() / 2;
    slice.swap(pivot_idx, slice.len() - 1);
    let last = slice.len() - 1;
    let mut store = 0;

    for i in 0..last {
        if slice[i] <= slice[last] {
            slice.swap(i, store);
            store += 1;
        }
    }
    slice.swap(store, last);
    store
}

fn main() {
    let mut data: Vec<i32> = (0..100_000).rev().collect();
    parallel_quicksort(&mut data);
    assert!(data.windows(2).all(|w| w[0] <= w[1]));
    println!("정렬 완료: 앞 5개 = {:?}", &data[..5]);
}
```

`join` 호출 시 주의할 점은 **항상 순차 임계값(threshold)**을 두는 것이다. 원소가 2개 남았을 때까지 `join`을 호출하면 정렬 비용보다 스케줄링 오버헤드가 커진다.

### `rayon::scope`

작업 개수가 실행 시점에 동적으로 정해지고 지역 변수를 빌려(`&T`) 써야 할 때는 `rayon::scope`를 사용한다. 표준 라이브러리의 `std::thread::scope`와 마찬가지로 스코프가 끝나기 전에 모든 스폰된 작업이 완료됨을 보장한다.

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let items = vec!["rust", "rayon", "parallel", "work-stealing"];
    let total_chars = AtomicUsize::new(0);

    rayon::scope(|s| {
        for item in &items {
            s.spawn(|_| {
                total_chars.fetch_add(item.len(), Ordering::Relaxed);
            });
        }
    });

    println!("총 문자 수: {}", total_chars.load(Ordering::Relaxed));
}
```

---

## 8.5 병렬 집계: `fold` + `reduce` vs `try_reduce`

병렬 환경에서 상태를 누적할 때 `Mutex`로 감싼 누적기를 `for_each` 안에서 계속 잠그면 경합(contention) 때문에 오히려 순차 코드보다 느려진다. Rayon의 관용적인 해법은 **스레드별 로컬 누적기(`fold`) → 병합(`reduce`)** 패턴이다.

```rust
use std::collections::HashMap;
use rayon::prelude::*;

fn word_count_parallel(lines: &[&str]) -> HashMap<String, usize> {
    lines
        .par_iter()
        .fold(
            HashMap::<String, usize>::new,
            |mut local_map, line| {
                for word in line.split_whitespace() {
                    *local_map.entry(word.to_lowercase()).or_insert(0) += 1;
                }
                local_map
            },
        )
        .reduce(
            HashMap::new,
            |mut acc, part| {
                for (word, count) in part {
                    *acc.entry(word).or_insert(0) += count;
                }
                acc
            },
        )
}

fn main() {
    let lines = vec![
        "Rust makes fearless concurrency practical",
        "Rayon makes data parallelism easy in Rust",
        "Concurrency and parallelism solve different problems",
    ];
    let counts = word_count_parallel(&lines);
    println!("rust={} parallelism={}", counts["rust"], counts["parallelism"]);
}
```

> [!IMPORTANT]
> `reduce`의 결합 연산은 **결합 법칙(associativity)**을 만족해야 하고, 항등원 클로저(예: `HashMap::new`, `|| 0`)를 인자로 받는다. 순서가 비결정적으로 병합되더라도 항상 같은 결과가 나와야 한다.

실패 가능한 연산은 `try_fold` + `try_reduce` 또는 `collect::<Result<Vec<_>, _>>()`를 사용한다.

```rust
use rayon::prelude::*;

fn main() {
    let inputs = vec!["10", "20", "bad", "40"];
    let result: Result<Vec<i32>, _> = inputs
        .par_iter()
        .map(|s| s.parse::<i32>())
        .collect();

    println!("결과: {result:?}");
}
```

`Err`가 하나라도 발생하면 Rayon은 가능한 한 빨리 나머지 작업을 조기 종료(short-circuit)하고 오류를 반환한다.

---

## 8.6 커스텀 `ThreadPool`과 Tokio와의 격리

실무 서버에서는 Rayon의 전역 스레드 풀을 그대로 쓰는 대신 **전용 `ThreadPool`을 명시적으로 구성**하는 경우가 많다.

- CPU 코어 수를 제한해 I/O 런타임(Tokio)이나 다른 서비스에 코어를 양보하고 싶을 때
- 워커 스레드 이름과 스택 크기를 운영 환경에 맞게 지정하고 싶을 때
- 우선순위가 다른 두 CPU 작업 풀이 서로를 굶주리게(starvation) 하지 않도록 격리하고 싶을 때

```rust
use rayon::prelude::*;
use rayon::ThreadPoolBuilder;

fn main() -> Result<(), rayon::ThreadPoolBuildError> {
    let pool = ThreadPoolBuilder::new()
        .num_threads(4)
        .thread_name(|idx| format!("rayon-compute-{idx}"))
        .stack_size(4 * 1024 * 1024)
        .build()?;

    let sum: u64 = pool.install(|| {
        (1u64..=1_000_000).into_par_iter().sum()
    });

    println!("전용 풀 계산 결과: {sum}");
    Ok(())
}
```

`pool.install(|| ...)` 내부에서 실행되는 모든 Rayon 병렬 이터레이터와 `join` 호출은 전역 풀이 아닌 `pool`을 사용한다.

> [!WARNING]
> **Rayon 워커 내부에서 블로킹 I/O를 하지 말 것.**
> 파일·네트워크 대기를 Rayon 작업 안에 넣으면 CPU 연산용 워커 스레드가 I/O 대기로 묶여 전체 처리량이 급락한다. 반대로 Tokio의 `async fn` 안에서 무거운 `par_iter()`를 직접 실행하면 Tokio 워커가 블로킹된다. 두 세계를 연결할 때는 `tokio::sync::oneshot` 채널과 `pool.spawn`을 조합해 완료 신호만 비동기로 기다려야 한다(15장에서 상세히 다룬다).

---

## 8.7 성능 측정과 흔한 실수

병렬화가 항상 빠르지는 않다. 다음 체크리스트를 기준으로 반드시 `cargo bench`(예: `criterion`)나 `--release` 빌드로 실측해야 한다.

| 상황 | 권장 대응 |
| --- | --- |
| 입력 크기가 작음(수천 개 미만 단순 연산) | 순차 `iter()` 유지 또는 `with_min_len(n)` 지정 |
| `for_each` 내부에서 `Mutex` 잠금 | `fold` + `reduce` 또는 `map` + `collect`로 전환 |
| 재귀 `join`이 바닥까지 분할 | 순차 전환 임계값(threshold) 설정 |
| `--release` 없이 디버그 모드로 벤치마크 | 반드시 `cargo run --release` / `criterion` 사용 |
| `par_iter` 안에서 `println!` 대량 호출 | stdout 락 경합 발생 → 결과 수집 후 한 번에 출력 |

```rust
use rayon::prelude::*;

fn tuned_sum(data: &[i64]) -> i64 {
    // 최소 청크 크기를 지정해 지나친 분할 오버헤드 방지
    data.par_iter()
        .with_min_len(16_384)
        .copied()
        .sum()
}

fn main() {
    let data: Vec<i64> = (1..=1_000_000).collect();
    println!("합계: {}", tuned_sum(&data));
}
```

---

## 요약

- **Rayon**은 CPU-bound 데이터 병렬성을 안전하고 간결하게 구현하는 라이브러리이며, `Send`/`Sync` 바운드로 데이터 경쟁을 컴파일 타임에 차단한다.
- `.par_iter()`, `.par_iter_mut()`, `.into_par_iter()`로 기존 이터레이터 코드를 최소 변경만으로 병렬화할 수 있고, `IndexedParallelIterator`는 결과 순서를 유지한다.
- 내부 **작업 훔치기(work-stealing)** 스케줄러는 자기 Deque에서는 LIFO로 캐시 지역성을 살리고, 유휴 스레드는 다른 Deque에서 FIFO로 큰 작업을 훔쳐 부하를 균형 잡는다.
- 재귀 분할 정복에는 `rayon::join`, 동적 개수의 스코프 작업에는 `rayon::scope`, 상태 집계에는 `Mutex` 대신 `fold` + `reduce` 패턴을 사용한다.
- 실무에서는 `ThreadPoolBuilder`로 스레드 수·이름을 제어하고, `with_min_len` 및 실측 벤치마크로 오버헤드보다 이득이 큰지 검증한다.

## 연습문제

1. **병렬 소수 카운터**: `1..=5_000_000` 범위의 소수 개수를 순차 `iter()`와 Rayon `par_iter()`로 각각 계산하고, `--release` 모드에서 `std::time::Instant`로 실행 시간을 비교해 보라. `with_min_len` 값을 바꿨을 때의 변화도 기록하라.
2. **병렬 로그 집계기**: 가상의 HTTP 로그 라인 벡터(`"GET /api/users 200"`, `"POST /api/orders 500"` 등)를 입력받아 `fold` + `reduce`로 상태 코드별 건수와 경로별 건수를 동시에 집계하는 함수를 작성하라.
3. **재귀 병렬 합계**: 슬라이스를 절반씩 나누어 `rayon::join`으로 합계를 구하는 함수를 작성하라. 임계값을 `1`, `64`, `4096`, `65536`으로 변경하며 성능이 가장 좋은 구간을 찾아보라.
4. **격리된 ThreadPool**: `ThreadPoolBuilder`로 2개 스레드짜리 풀을 만들고, `thread::current().name()`을 출력해 모든 병렬 작업이 지정한 스레드 이름 접두사로 실행됨을 확인하라.

---

[◀ 이전: 7장. Condvar, Barrier, OnceLock](ch07-Condvar_Barrier_OnceLock.md) | [📖 목차](00-목차.md) | [다음: 9장. 비동기 Rust와 Future 트레이트 ▶](ch09-비동기Rust와Future트레이트.md)
