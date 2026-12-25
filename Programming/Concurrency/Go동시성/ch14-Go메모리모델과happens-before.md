# 14장. Go 메모리 모델과 happens-before

[◀ 이전: 13장 동시성 패턴: Pub/Sub와 Rate Limiter](ch13-동시성패턴_PubSub_RateLimiter.md) | [📖 목차](00-목차.md) | [다음: 15장 net/http와 동시성 서버 ▶](ch15-net_http와동시성서버.md)

---

## 학습 목표

- 메모리 모델이 필요한 이유(컴파일러/CPU 재배치, 캐시)를 설명한다.
- *sequenced before*, *synchronized before*, *happens before*를 구분한다.
- 채널, 뮤텍스, Once, atomic, WaitGroup, `go` 문의 동기화 보장을 정확히 안다.
- 잘못된 동기화 관용구(이중 검사 잠금, busy-wait 플래그)를 식별하고 고친다.

---

## 14.1 왜 메모리 모델이 필요한가

다음 코드를 보세요.

```go
var a string
var done bool

func setup() {
	a = "hello, world"
	done = true
}

func main() {
	go setup()
	for !done {
	}
	print(a)
}
```

직관적으로는 `hello, world`가 출력될 것 같지만 **보장되지 않습니다.**

1. 컴파일러는 `for !done {}`에서 `done`을 레지스터에 올려 **무한 루프** 로 만들 수 있습니다.
2. `a`와 `done`의 쓰기 순서를 서로 바꿀 수 있습니다(서로 의존 관계가 없으므로 단일 고루틴 관점에서는 동일).
3. CPU 스토어 버퍼·캐시 때문에 다른 코어에는 쓰기가 다른 순서로 보일 수 있습니다.

```mermaid
flowchart TD
    S[소스 코드 순서] --> C[컴파일러 최적화: 재배치/레지스터화]
    C --> H[CPU: 비순차 실행, 스토어 버퍼]
    H --> M[캐시 계층]
    M --> O[다른 코어가 관측하는 순서]
```

**메모리 모델** 은 "어떤 조건에서 한 고루틴의 쓰기가 다른 고루틴의 읽기에 **반드시 보이는가**"를 정의하는 계약입니다. 개발자가 이 계약(동기화)을 지키면 컴파일러와 CPU는 그 안에서 자유롭게 최적화합니다.

> [!IMPORTANT]
> Go 메모리 모델(2022년 개정, Go 1.19~)의 핵심 조언: **"프로그램의 동작을 이해하려고 이 문서를 읽어야 한다면, 너무 영리하게 짜고 있는 것이다. 영리해지지 말라."** 대부분은 채널과 뮤텍스로 충분합니다.

---

## 14.2 핵심 용어

| 용어 | 의미 |
|------|------|
| **Sequenced before** | 한 고루틴 안에서의 프로그램 순서(표현식 평가 순서) |
| **Synchronized before** | 서로 다른 고루틴 간의 동기화 연산(예: 송신→수신) 순서 |
| **Happens before** | sequenced-before와 synchronized-before의 **전이적 폐포** |
| **Memory operation** | 읽기, 쓰기, 동기화 연산(atomic, mutex, channel 등) |

`e1`이 `e2`보다 happens-before이면, `e1`의 효과는 `e2`에서 관측 가능합니다. 둘 다 아니면 **동시(concurrent)** 입니다.

### 읽기가 쓰기를 관측할 조건

변수 `x`의 읽기 `r`이 쓰기 `w`를 관측하려면:

1. `w` happens-before `r`이고,
2. `w`와 `r` 사이에 `x`에 대한 다른 쓰기 `w'`가 happens-before 관계로 끼어들지 않아야 한다.

**데이터 레이스가 없는** 프로그램은 순차 일관(sequentially consistent) 실행처럼 동작합니다(DRF-SC). 즉 레이스만 없애면 인터리빙만 생각하면 됩니다.

---

## 14.3 초기화 보장

### 패키지 `init`

- `p` 패키지가 `q`를 import하면 `q`의 `init`이 `p`의 어떤 초기화보다 먼저 **완료** 됩니다.
- 모든 `init` 함수는 `main.main` 시작 전에 완료됩니다.

### `go` 문

`go` 문 실행은 새 고루틴의 시작 **이전에** 일어납니다.

```go
var msg string

func main() {
	msg = "ready"     // (1)
	go func() {
		fmt.Println(msg) // (2) (1) happens-before (2): 안전
	}()
	time.Sleep(time.Second)
}
```

반대로 **고루틴의 종료는 어떤 이벤트보다도 앞서 일어난다는 보장이 없습니다.**

```go
func main() {
	var a string
	go func() { a = "hello" }()
	time.Sleep(time.Second) // 동기화가 아님!
	print(a)                // 레이스
}
```

> [!WARNING]
> `time.Sleep`은 동기화가 아닙니다. "충분히 기다리면 되겠지"는 레이스를 가립니다. 테스트가 통과해도 `-race`는 실패합니다.

---

## 14.4 채널 동기화

채널은 Go에서 가장 기본적인 동기화 수단입니다. 규칙은 네 가지입니다.

| # | 규칙 |
|---|------|
| 1 | 채널 **송신** 은 해당 수신의 **완료 이전에** 일어난다 (synchronized before). |
| 2 | 채널의 **close** 는 close 때문에 반환되는 수신 **이전에** 일어난다. |
| 3 | **버퍼 없는** 채널의 **수신** 은 해당 송신의 **완료 이전에** 일어난다. |
| 4 | 용량이 C인 채널의 **k번째 수신** 은 **(k+C)번째 송신의 완료 이전에** 일어난다. |

### 규칙 1: 송신 → 수신

```go
var a string
var c = make(chan int, 10)

func f() {
	a = "hello, world" // (1)
	c <- 0             // (2)
}

func main() {
	go f()
	<-c        // (3) (2) sync-before (3)
	print(a)   // (1) → (2) → (3) → print : "hello, world" 보장
}
```

### 규칙 2: close → 수신

위에서 `c <- 0` 대신 `close(c)`로 바꿔도 동일하게 안전합니다. 이것이 "완료 신호로 `close`" 관용구의 근거입니다.

### 규칙 3: 무버퍼 수신 → 송신 완료

```go
var c = make(chan int)
var a string

func f() {
	a = "hello, world" // (1)
	<-c                // (2)
}

func main() {
	go f()
	c <- 0   // (3) (2) 수신이 (3) 송신 완료보다 먼저
	print(a) // 안전: (1) → (2) → (3)
}
```

버퍼 있는 채널(`make(chan int, 1)`)로 바꾸면 보장이 **사라져** 레이스가 됩니다. 버퍼 유무가 의미론을 바꾸는 예입니다.

### 규칙 4: 용량 C 채널로 동시성 제한

```go
var limit = make(chan int, 3)

func main() {
	for _, w := range work {
		go func() {
			limit <- 1  // k+C번째 송신은 k번째 수신 이후에야 완료
			w()
			<-limit
		}()
	}
	select {}
}
```

이 규칙이 세마포어 패턴(10장)이 올바른 이유입니다. 동시에 3개 초과로 `w()`가 실행되지 않습니다.

---

## 14.5 잠금(Lock) 동기화

`sync.Mutex`/`sync.RWMutex`에 대해:

- 임의의 `l`에서 `n < m`이면 `l.Unlock()`의 **n번째 호출** 은 `l.Lock()`의 **m번째 호출 반환 이전에** 일어난다.
- `RWMutex`: `Unlock` → 이후 `RLock` 반환, 그리고 `RUnlock` → 이후 `Lock` 반환.
- `TryLock`이 성공하면 `Lock` 호출처럼 동작한다.

```go
var l sync.Mutex
var a string

func f() {
	a = "hello, world" // (1)
	l.Unlock()         // (2)
}

func main() {
	l.Lock()
	go f()
	l.Lock()   // (3) (2) → (3)
	print(a)   // 안전
}
```

**임계 구역 안의 모든 쓰기는 다음 임계 구역 진입자에게 보입니다.** 그래서 락으로 보호한 변수는 `atomic` 없이도 안전합니다.

---

## 14.6 Once, atomic, WaitGroup, Cond

### `sync.Once`

`once.Do(f)`에서 `f()`의 **반환은** 어떤 `once.Do(...)` 호출의 반환보다 먼저 일어납니다.

```go
var a string
var once sync.Once

func setup() { a = "hello, world" }

func doprint() {
	once.Do(setup)
	print(a) // setup 완료가 보장됨
}

func twoprint() {
	go doprint()
	go doprint()
}
```

Go 1.21+에는 `sync.OnceFunc`, `sync.OnceValue`, `sync.OnceValues`도 있습니다.

```go
var loadConfig = sync.OnceValues(func() (*Config, error) {
	return parse("config.yaml")
})
cfg, err := loadConfig() // 첫 호출에서만 실행, 이후 캐시
```

### `sync/atomic`

Go 메모리 모델은 atomic 연산이 **순차 일관(sequentially consistent)** 이라고 명시합니다. atomic 연산 B가 atomic 연산 A의 쓰기 값을 관측하면, **A는 B보다 synchronized-before** 입니다.

```go
var (
	data  int
	ready atomic.Bool
)

func producer() {
	data = 42           // 일반 쓰기
	ready.Store(true)   // release 역할
}

func consumer() {
	for !ready.Load() { // acquire 역할
		runtime.Gosched()
	}
	fmt.Println(data) // 42 보장
}
```

C++의 relaxed/acquire/release 같은 약한 순서는 Go에 노출되어 있지 않습니다. 단순해진 대신 일부 성능 여지를 포기한 설계입니다.

### `sync.WaitGroup`

`wg.Done()` 호출은 그에 의해 해제되는 `wg.Wait()` 반환 **이전에** 일어납니다. 그러므로 `Wait()` 이후에는 모든 작업 고루틴의 쓰기를 읽을 수 있습니다.

```go
results := make([]int, 4)
var wg sync.WaitGroup
for i := range results {
	wg.Add(1)
	go func() { defer wg.Done(); results[i] = i * i }()
}
wg.Wait()
fmt.Println(results) // [0 1 4 9], 레이스 없음
```

### `sync.Cond`, `sync.Map`, `sync.Pool`

`Broadcast/Signal`은 그로 인해 깨어나는 `Wait`보다 먼저, `sync.Map`의 `Store`는 이를 관측하는 `Load`보다 먼저, `Pool.Put`은 이를 반환받는 `Get`보다 먼저 일어납니다.

### 보장 정리표

| 동기화 수단 | A (먼저) | B (나중) |
|-------------|----------|----------|
| `go f()` | `go` 문 | `f` 시작 |
| 채널 | 송신 | 대응하는 수신 완료 |
| 채널 | `close` | close로 인한 수신 반환 |
| 무버퍼 채널 | 수신 | 대응하는 송신 완료 |
| Mutex | `Unlock` | 이후의 `Lock` 반환 |
| Once | `f()` 반환 | 모든 `Do` 반환 |
| WaitGroup | `Done` | `Wait` 반환 |
| atomic | 값을 쓴 연산 | 그 값을 읽은 연산 |
| `context` | `cancel()` | `<-ctx.Done()` 수신 (close 규칙) |

---

## 14.7 잘못된 동기화 (Incorrect synchronization)

### 14.7.1 busy-wait 플래그

```go
var a string
var done bool

func setup() { a = "hello, world"; done = true }

func main() {
	go setup()
	for !done {} // 루프가 끝난다는 보장도, a가 보인다는 보장도 없음
	print(a)
}
```

수정: `done`을 `atomic.Bool`로 바꾸거나, 채널 `close(doneCh)`/`<-doneCh`를 사용합니다.

### 14.7.2 이중 검사 잠금(Double-Checked Locking)

```go
var a string
var done bool
var once sync.Once

func doprint() {
	if !done {              // 락 없이 읽음 → 레이스
		once.Do(func() {
			a = "hello"
			done = true
		})
	}
	print(a) // done == true를 봤더라도 a가 보인다는 보장 없음
}
```

수정: 그냥 `once.Do(setup)`를 매번 호출하세요. `Once`의 빠른 경로는 내부적으로 atomic 로드 한 번이라 충분히 빠릅니다.

### 14.7.3 포인터 게시(unsafe publication)

```go
type T struct{ msg string }
var g *T

func setup() {
	t := new(T)
	t.msg = "hello, world"
	g = t // 동기화 없이 포인터 게시
}

func main() {
	go setup()
	for g == nil {}
	print(g.msg) // g != nil이어도 g.msg가 비어 보일 수 있음
}
```

수정: `atomic.Pointer[T]`의 `Store`/`Load`를 사용하세요.

```go
var g atomic.Pointer[T]
func setup() { t := &T{msg: "hello, world"}; g.Store(t) }
func main() {
	go setup()
	for g.Load() == nil { runtime.Gosched() }
	print(g.Load().msg) // 안전
}
```

### 14.7.4 레이스에서의 관측 (제한적 보장)

Go는 C/C++과 달리 레이스를 **무조건 미정의 동작으로 취급하지 않습니다.** 워드 이하 크기 값의 레이스 읽기는 "과거에 쓰인 어떤 값 중 하나"를 보게 되고, 그 이상(문자열, 슬라이스, 인터페이스 같은 다중 워드)은 일부만 갱신된 값을 볼 수 있어 **메모리 손상** 이 발생합니다. 그렇다고 레이스를 허용해도 된다는 뜻은 아닙니다.

---

## 14.8 컴파일러 최적화와 메모리 모델

모델은 컴파일러에게 다음을 **금지** 합니다.

- 레이스 없는 프로그램에 대해, 원래 코드에 없던 쓰기를 새로 만들어 넣는(speculative write) 최적화.
- 레이스 없는 프로그램의 실행을 순차 일관 실행과 다르게 보이게 하는 변환.

즉 DRF-SC는 **컴파일러도 지켜야 하는** 계약이므로, 락이나 채널을 정확히 쓰는 한 재배치 걱정은 하지 않아도 됩니다.

---

## 14.9 실전: happens-before 체인 그려보기

복잡한 코드가 안전한지 확인하는 방법은 **쓰기에서 읽기까지 화살표 체인을 그리는 것** 입니다.

```go
type Server struct {
	cfg   *Config
	ready chan struct{}
}

func (s *Server) Init() {
	s.cfg = loadConfig() // W
	close(s.ready)       // C
}

func (s *Server) Handle(w http.ResponseWriter, r *http.Request) {
	<-s.ready            // R (close 때문에 반환)
	use(s.cfg)           // 읽기
}
```

```mermaid
flowchart LR
    W["s.cfg = loadConfig()"] -->|sequenced before| C["close(ready)"]
    C -->|synchronized before| R["<-ready 반환"]
    R -->|sequenced before| U["use(s.cfg)"]
```

W → C → R → U 체인이 성립하므로 안전합니다. 체인이 끊기는 곳이 레이스입니다.

### 실험으로 확인하기

```go
func TestPublish(t *testing.T) {
	for range 1000 {
		var data int
		var wg sync.WaitGroup
		done := make(chan struct{})
		wg.Add(1)
		go func() { defer wg.Done(); <-done; _ = data }()
		data = 1
		close(done)
		wg.Wait()
	}
}
```

```bash
go test -race -run TestPublish -count=1
```

```text
ok  	example.com/hb	0.412s
```

`close(done)`를 지워보면 `WARNING: DATA RACE`가 즉시 보고됩니다.

---

## 14.10 요약 규칙: 무엇을 쓸 것인가

| 목적 | 도구 |
|------|------|
| 값 전달/소유권 이전 | 채널 |
| 공유 상태 보호 | `Mutex`/`RWMutex` |
| 단일 값 플래그/카운터 | `atomic.Bool/Int64/Pointer[T]` |
| 일회성 초기화 | `sync.Once`/`OnceValue` |
| 완료 대기 | `WaitGroup`/`errgroup` |
| 취소/종료 알림 | `context`, 채널 close |

> [!TIP]
> 애매하면 **락을 쓰세요.** 락 경합이 프로파일링으로 입증된 뒤에야 atomic이나 lock-free로 내려갑니다.

---

## 요약

- 메모리 모델은 컴파일러·CPU 재배치 아래에서 "한 고루틴의 쓰기가 다른 고루틴에 보이는 조건"을 정의한다.
- happens-before는 고루틴 내 순서와 동기화 연산 간 순서의 전이적 폐포이다.
- 채널(송신→수신, close→수신, 무버퍼 수신→송신 완료, 용량 규칙), 뮤텍스, Once, WaitGroup, atomic이 동기화 지점을 만든다.
- `time.Sleep`, 일반 변수 플래그, 이중 검사 잠금, 동기화 없는 포인터 게시는 잘못된 동기화이다.
- 레이스 없는 프로그램은 순차 일관적으로 추론할 수 있으며, 체인을 그려 안전성을 검증한다.

## 연습문제

1. 14.7의 세 가지 잘못된 예제를 각각 `go run -race`로 실행해 보고, 채널/atomic/Once 버전으로 수정하세요.
2. 버퍼 크기가 0인 채널과 1인 채널에서 14.4의 규칙 3 예제가 어떻게 달라지는지 `-race`로 확인하고 이유를 설명하세요.
3. `sync.Mutex`로 보호되는 `map`을 읽기 전용 스냅샷(`atomic.Pointer[map[string]int]` + copy-on-write)으로 바꾸고, happens-before 체인을 도식으로 그려 보세요.
4. 다음 코드의 레이스 위치를 찾고 최소한의 변경으로 고치세요: 고루틴 3개가 슬라이스에 `append`하고, 메인이 `time.Sleep(100ms)` 후 `len`을 출력한다.

---

[◀ 이전: 13장 동시성 패턴: Pub/Sub와 Rate Limiter](ch13-동시성패턴_PubSub_RateLimiter.md) | [📖 목차](00-목차.md) | [다음: 15장 net/http와 동시성 서버 ▶](ch15-net_http와동시성서버.md)
