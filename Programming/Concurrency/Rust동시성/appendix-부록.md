# 부록. 실무 치트시트와 트러블슈팅 가이드

[◀ 이전: 18장. 실전 비동기 채팅과 작업 큐 프로젝트](ch18-실전비동기채팅과작업큐프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 동시성 및 비동기 Rust 코드를 설계하거나 디버깅할 때 빠르게 펼쳐 볼 수 있는 **핵심 레퍼런스 모음**입니다. 동기화 프리미티브 선택 매트릭스, Tokio 생태계 주요 크레이트 비교표, 자주 만나는 오류와 해결책, 그리고 추가 학습 자료를 정리했습니다.

---

## A. 동기화 프리미티브 선택 매트릭스

동기(`std::sync`)와 비동기(`tokio::sync`) 도구를 혼동하면 데드락이나 성능 저하가 발생합니다. 상황에 맞는 최적의 도구를 선택하세요.

| 상황 / 요구사항 | 추천 도구 | `.await` 너머 유지 가능? | 핵심 주의사항 |
| :--- | :--- | :---: | :--- |
| 짧은 임계 영역의 공유 상태 (맵, 카운터) | `std::sync::Mutex` | ❌ (금지) | 락을 잡은 채 I/O나 `.await` 호출 금지 |
| 읽기가 압도적으로 많은 공유 설정/캐시 | `std::sync::RwLock` | ❌ (금지) | 쓰기 기아(Writer starvation) 주의 |
| `.await` 경계를 넘어 락을 유지해야 함 | `tokio::sync::Mutex` | ✅ | 정말 필요한지 먼저 메시지 패싱으로 재설계 검토 |
| 비동기 + 읽기 위주 공유 상태 | `tokio::sync::RwLock` | ✅ | 락 획득 순서 고정으로 데드락 방지 |
| 단순 카운터, 플래그, 통계 수치 | `Atomic*` (`std::sync::atomic`) | ✅ (락프리) | `Ordering`이 헷갈리면 `SeqCst`부터 시작 |
| 앱 시작 후 1회만 초기화되는 전역/공유 값 | `OnceLock` / `tokio::sync::OnceCell` | ✅ | `OnceLock`은 동기, `OnceCell`은 비동기 초기화 |
| 1회성 요청-응답 결과 전달 | `tokio::sync::oneshot` | ✅ | 송신자 드롭 시 수신자에 `Err(RecvError)` |
| 다중 생산자 → 단일 소비자 작업 큐 | `tokio::sync::mpsc` (유계) | ✅ | 무계(`unbounded`)는 메모리 폭주 위험 |
| 여러 구독자에게 최신 값 1개만 공유 (설정 리로드) | `tokio::sync::watch` | ✅ | 중간 값은 덮어씌워지며 최신 값만 유지 |
| 여러 구독자에게 모든 이벤트 팬아웃 (채팅, Pub/Sub) | `tokio::sync::broadcast` | ✅ | 느린 구독자의 `Lagged` 오류 반드시 처리 |
| 동시 실행 수/연결 수 상한 제한 | `tokio::sync::Semaphore` | ✅ | `acquire_owned`로 태스크에 소유권 이동 |
| 특정 조건이 될 때까지 알림 대기 | `tokio::sync::Notify` / `Condvar` | `Notify`만 ✅ | `Notify`는 단일 퍼밋 저장, `Condvar`는 동기 스레드용 |
| 여러 태스크/스레드가 특정 지점에서 합류 | `tokio::sync::Barrier` / `std::sync::Barrier` | `tokio`만 ✅ | 취소 시 다른 대기자 영구 대기 주의 |
| 고성능 CPU 바운드 데이터 병렬 처리 | `rayon::par_iter()` | ❌ | Tokio 워커 안에서 직접 호출하지 말고 `spawn_blocking` 경유 |

### 빠른 의사결정 흐름도

```mermaid
flowchart TD
    Q1{"공유 상태가 꼭 필요한가?"}
    Q1 -- 아니오 --> M1["채널(mpsc / oneshot / broadcast)로 소유권 이전"]
    Q1 -- 예 --> Q2{"단순 숫자/불리언인가?"}
    Q2 -- 예 --> M2["Atomic* (Ordering 선택)"]
    Q2 -- 아니오 --> Q3{"임계 영역 안에 .await가 있는가?"}
    Q3 -- 아니오 --> M3["std::sync::Mutex / RwLock"]
    Q3 -- 예 --> M4["tokio::sync::Mutex / RwLock"]
```

---

## B. Tokio 및 Rust 동시성 생태계 주요 크레이트

| 크레이트 | 영역 | 주요 기능 및 실무 활용처 |
| :--- | :--- | :--- |
| **`tokio`** | 비동기 런타임 | 멀티스레드 스케줄러, 비동기 I/O, 타이머, 시그널, 기본 동기화 프리미티브 |
| **`tokio-util`** | Tokio 유틸리티 | `codec`(`Framed`, `LinesCodec`, `LengthDelimitedCodec`), `CancellationToken`, `TaskTracker`, `Compat` |
| **`futures`** | Future/Stream 표준 유틸 | `StreamExt`, `SinkExt`, `join_all`, `FuturesUnordered`, `select!` |
| **`tokio-stream`** | Stream 어댑터 | `ReceiverStream`, `BroadcastStream`, `WatchStream`, `StreamMap` |
| **`bytes`** | 제로카피 버퍼 | `Bytes`, `BytesMut` — 네트워크 프레이밍 및 패킷 슬라이싱 최적화 |
| **`crossbeam`** | 동기 동시성 | 고속 MPMC 채널(`crossbeam-channel`), epoch 기반 회수, 락프리 큐 |
| **`rayon`** | 데이터 병렬성 | Work-stealing 기반 `par_iter()` 병렬 이터레이터 |
| **`dashmap`** | 동시성 해시맵 | 샤딩된 `RwLock` 기반 고동시성 `HashMap` (짧은 읽기/쓰기 전용) |
| **`parking_lot`** | 고속 동기 락 | `std::sync::Mutex`보다 작고 빠르며 Poisoning이 없는 `Mutex`/`RwLock` |
| **`axum` / `hyper` / `tonic`** | 네트워크/웹/RPC | Tokio 기반 HTTP/REST(`axum`), 저수준 HTTP(`hyper`), gRPC(`tonic`) |
| **`tower`** | 서비스 미들웨어 | `Service` 트레이트 기반 타임아웃, 재시도, 레이트 리밋, 부하 분산 |
| **`tokio-rustls`** | TLS 암호화 | 순수 Rust TLS(`rustls`)의 Tokio 비동기 스트림 래퍼 |
| **`tracing`** | 관측성 | 비동기 스팬 기반 구조화 로깅 (`tracing-subscriber`, `#[instrument]`) |
| **`console-subscriber` / `tokio-console`** | 실시간 디버깅 | 실행 중인 Tokio 태스크 상태, Busy/Idle 시간, 경고 실시간 TUI |
| **`loom`** | 모델 체킹 | 모든 스레드 인터리빙과 메모리 순서를 검증하는 단위 테스트 도구 |

---

## C. 실전 트러블슈팅 가이드

| 증상 / 컴파일 에러 | 대표 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `future cannot be sent between threads safely` | `.await` 경계 너머에 `!Send` 타입(`Rc`, `RefCell`, `MutexGuard` 등)이 생존함 | 락 가드는 블록 `{ ... }` 안에서 `.await` 전에 드롭하거나, `Rc`→`Arc`, `RefCell`→`Mutex`로 교체 |
| `higher-ranked lifetime error` (opaque type / `tokio::spawn`) | 빌린 참조(`&T`)를 `'static`이 필요한 `tokio::spawn`에 전달함 | 소유권(`String`, `Arc<T>`)을 `move`로 넘기거나, 수명이 분명하면 `JoinSet` 대신 구조화된 비동기 호출 사용 |
| **특정 요청이 가끔 영구히 멈춤 (Hang)** | `std::sync::Mutex`를 `.await` 너머에 보유했거나, 채널의 모든 `Sender`가 드롭되지 않아 `recv()`가 무한 대기 | `await_holding_lock` 클립피 경고 활성화, 필요 없는 `Sender` 클론 즉시 드롭, `tokio::time::timeout` 적용 |
| **CPU는 100%인데 응답 지연 급증** | 비동기 태스크 안에서 무거운 동기 연산(암호화, 압축, 파일 I/O, `std::thread::sleep`) 수행으로 워커 스레드 기아 발생 | `tokio::task::spawn_blocking`으로 오프로딩하거나 `rayon` 풀에 위임, `tokio-console`의 `Busy` 지표 확인 |
| **메모리가 서서히 계속 증가 (OOM)** | 무계 채널(`unbounded_channel`), 프레임 최대 크기 미검증, `TaskTracker`/`JoinHandle` 결과 미수거 | 모든 큐에 명시적 용량 상한(백프레셔) 설정, `MAX_FRAME_LEN` 검증, 종료된 핸들 주기적 정리 |
| **`tokio::select!`에서 데이터가 가끔 유실됨** | 취소 안전(Cancellation-safe)하지 않은 Future(`read_exact`, 커스텀 다단계 `async fn`)를 `select!` 분기 안에서 매 루프 재생성 | `Framed` 같은 내부 버퍼 기반 스트림을 사용하거나, Future를 루프 밖에서 `tokio::pin!`하여 재사용 |
| **클라이언트 종료 후에도 서버가 계속 로그를 찍음** | `broadcast::Receiver`의 `Lagged` 또는 `Closed` 오류를 무시하고 무한 루프 지속 | `match rx.recv().await`에서 `Closed` 시 즉시 `break`, 쓰기 오류(`BrokenPipe`) 발생 시 세션 종료 |
| **`tracing` 스팬이 다른 요청과 뒤섞임** | `async fn` 안에서 `let _g = span.enter();`를 `.await` 너머까지 유지 | `#[instrument]` 매크로 또는 `future.instrument(span)` 사용 |

### 추천 `Cargo.toml` / Clippy 안전망 설정

프로젝트 루트의 `Cargo.toml`에 아래 린트를 추가해 두면 컴파일 시점에 대표적인 동시성 실수를 미리 잡을 수 있습니다.

```toml
[lints.clippy]
await_holding_lock = "deny"
await_holding_refcell_ref = "deny"
let_underscore_future = "deny"
```

---

## D. 자주 쓰는 명령어 요약

```bash
# tokio-console 활성화 실행
RUSTFLAGS="--cfg tokio_unstable" cargo run

# tracing 로그 레벨 세밀하게 조정
RUST_LOG=info,my_app::session=trace cargo run

# Loom 모델 체킹 테스트 실행
RUSTFLAGS="--cfg loom" cargo test --release

# Miri로 unsafe 코드의 UB 및 메모리 누수 검사 (nightly 필요)
cargo +nightly miri test

# 특정 통합 테스트만 단일 스레드/출력 포함으로 실행
cargo test --test integration -- --nocapture --test-threads=1
```

---

## E. 추천 학습 자료

1. **Tokio 공식 튜토리얼 & API 문서**: `https://tokio.rs/tokio/tutorial` — 프레이밍, 공유 상태, `select!`, 우아한 종료의 표준 레퍼런스
2. **Rust Atomics and Locks (Mara Bos)**: 원자적 연산, 메모리 오더링, 락/조건 변수의 내부 구현을 깊이 있게 다루는 필독서
3. **The Rustonomicon**: `Send`/`Sync`, `Pin`, `unsafe`와 메모리 모델의 형식적 규칙 정리
4. **Tokio Blog**: 런타임 스케줄러 개선, `tracing` 아키텍처, `tokio-console` 설계 등 실무 사례 아카이브
5. **Crossbeam & Rayon 공식 문서**: 고성능 동기 동시성과 데이터 병렬성 패턴 모음

---

[◀ 이전: 18장. 실전 비동기 채팅과 작업 큐 프로젝트](ch18-실전비동기채팅과작업큐프로젝트.md) | [📖 목차](00-목차.md)
