# 6장. sync 패키지: Once, Pool, Map, Cond

[◀ 이전: 5장. sync 패키지 Mutex, RWMutex, WaitGroup](ch05-sync패키지_Mutex_RWMutex_WaitGroup.md) | [📖 목차](00-목차.md) | [다음: 7장. 원자적 연산과 sync/atomic ▶](ch07-원자적연산과sync_atomic.md)

---

`sync` 패키지에는 Mutex와 WaitGroup 외에도 특정 문제에 특화된 도구들이 있습니다. 한 번만 실행하기(`Once`), 객체 재사용(`Pool`), 동시성 맵(`Map`), 조건 변수(`Cond`)가 그것입니다. 각각은 **쓰임새가 좁고**, 잘못 쓰면 일반 Mutex보다 못하므로 "언제 쓰는가"를 정확히 아는 것이 중요합니다.

## 학습 목표

- `sync.Once`, `OnceFunc`, `OnceValue`, `OnceValues`로 지연 초기화를 안전하게 구현한다.
- `sync.Pool`로 할당을 줄이고, 풀의 수명 규칙을 이해한다.
- `sync.Map`이 적합한 두 가지 상황을 구분한다.
- `sync.Cond`로 조건 대기/통지를 구현하고 채널과 비교한다.

## 6.1 sync.Once: 딱 한 번만 실행

여러 고루틴이 동시에 호출해도 함수를 **정확히 한 번만** 실행하고, 다른 호출자는 첫 실행이 끝날 때까지 기다립니다.

```go
package main

import (
	"fmt"
	"sync"
)

type Config struct{ DSN string }

var (
	cfg  *Config
	once sync.Once
)

func GetConfig() *Config {
	once.Do(func() {
		fmt.Println("설정 로딩 (한 번만)")
		cfg = &Config{DSN: "postgres://localhost/app"}
	})
	return cfg
}

func main() {
	var wg sync.WaitGroup
	for range 5 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			_ = GetConfig()
		}()
	}
	wg.Wait()
	fmt.Println(GetConfig().DSN)
}
```

```text
설정 로딩 (한 번만)
postgres://localhost/app
```

`Do`가 반환되면 초기화 함수의 모든 쓰기가 이후 호출자에게 **보인다**는 happens-before 관계가 성립합니다(14장).

### Once의 규칙과 함정

| 규칙 | 설명 |
|------|------|
| 성공/실패 불문 한 번 | 함수가 에러를 반환·패닉해도 `Do`는 "실행됨"으로 간주 |
| 재귀 호출 금지 | `Do` 안에서 같은 `Once`의 `Do`를 호출하면 데드락 |
| 값 복사 금지 | `Once`를 복사하면 상태가 분리됨(`go vet` 경고) |
| 인자 없음 | 매개변수가 필요하면 클로저 사용 |

초기화 실패 시 재시도하고 싶다면 `Once`가 아니라 Mutex로 직접 구현해야 합니다.

```go
var (
	mu   sync.Mutex
	conn *Conn
)

func GetConn() (*Conn, error) {
	mu.Lock()
	defer mu.Unlock()
	if conn != nil {
		return conn, nil
	}
	c, err := dial()
	if err != nil {
		return nil, err // 다음 호출에서 다시 시도
	}
	conn = c
	return conn, nil
}
```

### Go 1.21+의 OnceFunc / OnceValue / OnceValues

전역 변수와 `Once`를 따로 선언하는 보일러플레이트를 줄여 줍니다.

```go
// OnceFunc: 한 번만 실행되는 함수를 반환
var initLogger = sync.OnceFunc(func() {
	fmt.Println("로거 초기화")
})

// OnceValue: 결과 값을 캐싱
var loadConfig = sync.OnceValue(func() *Config {
	return &Config{DSN: os.Getenv("DSN")}
})

// OnceValues: (값, 에러) 쌍을 캐싱
var openDB = sync.OnceValues(func() (*sql.DB, error) {
	return sql.Open("pgx", os.Getenv("DSN"))
})

func handler() {
	initLogger()
	cfg := loadConfig()
	db, err := openDB()
	if err != nil {
		log.Fatal(err)
	}
	_, _ = cfg, db
}
```

> `OnceFunc`류는 함수가 **패닉하면 이후 호출에서도 같은 패닉을 다시 발생**시킵니다. 반면 `OnceValues`의 에러는 값으로 반환되어 **영구 캐싱**되므로, 일시적 오류가 영원히 남을 수 있음에 유의하세요.

## 6.2 sync.Pool: 임시 객체 재사용

`Pool`은 **할당 비용이 큰 임시 객체**(버퍼, 인코더 등)를 재사용하여 GC 부담을 줄입니다. 캐시가 아닙니다.

```go
var bufPool = sync.Pool{
	New: func() any {
		return new(bytes.Buffer)
	},
}

func render(name string) string {
	buf := bufPool.Get().(*bytes.Buffer)
	defer func() {
		buf.Reset()      // 반드시 초기 상태로 되돌린 뒤
		bufPool.Put(buf) // 반환
	}()

	fmt.Fprintf(buf, "안녕하세요, %s님!", name)
	return buf.String() // String()은 복사본을 만든다
}
```

### 핵심 성질

1. **GC가 풀을 비울 수 있다**: 풀에 넣은 객체는 언제든 사라질 수 있습니다(2회 GC 사이클을 거치는 victim cache 구조). 따라서 객체의 **유일한 소유처로 삼으면 안 됩니다**.
2. **P(프로세서)별 로컬 저장소**: 락 경합이 적도록 각 P마다 private/shared 슬롯을 가집니다.
3. **크기가 불균일한 객체는 주의**: 한 번 거대해진 버퍼가 풀에 계속 남아 메모리를 점유할 수 있습니다.

```go
const maxPooledCap = 64 << 10 // 64KiB

func putBuf(b *bytes.Buffer) {
	if b.Cap() > maxPooledCap {
		return // 너무 큰 버퍼는 풀에 돌려주지 않고 GC에 맡김
	}
	b.Reset()
	bufPool.Put(b)
}
```

### 제네릭 래퍼

`any` 타입 단언이 번거롭다면 얇은 제네릭 래퍼를 만들 수 있습니다.

```go
type Pool[T any] struct {
	p sync.Pool
}

func NewPool[T any](newFn func() *T) *Pool[T] {
	return &Pool[T]{p: sync.Pool{New: func() any { return newFn() }}}
}

func (p *Pool[T]) Get() *T  { return p.p.Get().(*T) }
func (p *Pool[T]) Put(x *T) { p.p.Put(x) }
```

### 벤치마크로 효과 확인

```go
func BenchmarkNoPool(b *testing.B) {
	b.ReportAllocs()
	for b.Loop() { // Go 1.24+: b.Loop()
		buf := new(bytes.Buffer)
		buf.WriteString("hello world")
		_ = buf.Len()
	}
}

func BenchmarkPool(b *testing.B) {
	b.ReportAllocs()
	for b.Loop() {
		buf := bufPool.Get().(*bytes.Buffer)
		buf.WriteString("hello world")
		_ = buf.Len()
		buf.Reset()
		bufPool.Put(buf)
	}
}
```

```text
BenchmarkNoPool-8   18000000   64.2 ns/op   64 B/op   1 allocs/op
BenchmarkPool-8     90000000   12.8 ns/op    0 B/op   0 allocs/op
```

### Pool 사용 시 흔한 실수

| 실수 | 결과 |
|------|------|
| `Put` 후 객체 계속 사용 | 다른 고루틴이 같은 객체를 받아 **데이터 오염/레이스** |
| `Reset` 누락 | 이전 요청의 데이터가 다음 요청에 노출 (보안 사고 가능) |
| 값 타입 `Put` | 인터페이스 박싱으로 매번 할당 발생 → 포인터를 넣을 것 |
| 연결/파일 같은 리소스 풀링 | GC가 정리 없이 버림 → 누수. 별도 커넥션 풀을 사용 |
| 효과 측정 없이 도입 | 복잡도만 증가 |

> **원칙**: 프로파일링으로 할당이 병목임을 확인한 뒤에 도입하세요. 표준 라이브러리의 `fmt`, `encoding/json`도 내부적으로 `Pool`을 사용합니다.

## 6.3 sync.Map: 특수 목적 동시성 맵

일반 `map`은 동시 읽기/쓰기에 안전하지 않으며, 동시 쓰기 시 런타임이 `fatal error: concurrent map writes`로 프로세스를 종료시킵니다.

`sync.Map`은 다음 **두 경우에만** 일반 `map + Mutex/RWMutex`보다 낫도록 최적화되어 있습니다.

1. 키가 한 번만 쓰이고 이후 **읽기만** 많은 경우 (예: 한 번 채워지는 캐시)
2. 여러 고루틴이 **서로 겹치지 않는 키 집합**을 읽고/쓰는 경우

```go
var m sync.Map

func main() {
	m.Store("a", 1)
	m.Store("b", 2)

	if v, ok := m.Load("a"); ok {
		fmt.Println("a =", v.(int))
	}

	// LoadOrStore: 없으면 저장하고 loaded=false, 있으면 기존 값 반환
	actual, loaded := m.LoadOrStore("a", 100)
	fmt.Println(actual, loaded)

	// LoadAndDelete, CompareAndSwap, CompareAndDelete, Swap(1.20+)
	m.CompareAndSwap("b", 2, 20)

	m.Range(func(k, v any) bool {
		fmt.Println(k, v)
		return true // false를 반환하면 순회 중단
	})

	m.Clear() // Go 1.23+
}
```

```text
a = 1
1 true
a 1
b 20
```

### 타입 안전한 래퍼

`sync.Map`은 `any`를 쓰므로 컴파일 타임 타입 검사가 없습니다. 제네릭 래퍼가 도움이 됩니다.

```go
type TypedMap[K comparable, V any] struct {
	m sync.Map
}

func (t *TypedMap[K, V]) Load(k K) (V, bool) {
	v, ok := t.m.Load(k)
	if !ok {
		var zero V
		return zero, false
	}
	return v.(V), true
}

func (t *TypedMap[K, V]) Store(k K, v V) { t.m.Store(k, v) }

func (t *TypedMap[K, V]) LoadOrStore(k K, v V) (V, bool) {
	a, loaded := t.m.LoadOrStore(k, v)
	return a.(V), loaded
}
```

### 언제 map + Mutex가 나은가

| 기준 | `map + RWMutex` | `sync.Map` |
|------|-----------------|------------|
| 타입 안전성 | 있음 | 없음 (`any`) |
| 쓰기 많음 | 보통 | 불리 |
| 키 개수 조회 `len` | 가능 | 불가(Range로 세야 함) |
| 읽기 압도적/키 분리 | 락 경합 가능 | 유리 |
| 복합 연산(읽고-수정-쓰기) | 락으로 묶어 원자적 | 불가능 (CAS 루프 필요) |

> Go 1.24부터 `sync.Map`의 내부 구현이 해시 트라이(HashTrieMap) 기반으로 교체되어 쓰기 성능과 경합 특성이 개선되었습니다. 그래도 **기본 선택은 `map + Mutex`**이고, 벤치마크로 이득이 확인될 때만 `sync.Map`을 선택하세요.

## 6.4 sync.Cond: 조건 변수

`Cond`는 "어떤 조건이 참이 될 때까지 대기"하는 도구입니다. 항상 `Locker`(보통 `*sync.Mutex`)와 함께 사용합니다.

| 메서드 | 동작 |
|--------|------|
| `Wait()` | 락을 풀고 대기 → 깨어나면 **락을 다시 획득**한 채 반환 |
| `Signal()` | 대기자 하나를 깨움 |
| `Broadcast()` | 모든 대기자를 깨움 |

### 표준 사용 형태

```go
c.L.Lock()
for !condition() { // if가 아니라 반드시 for!
	c.Wait()
}
// 조건이 참이고 락을 보유한 상태
doWork()
c.L.Unlock()
```

`for`를 쓰는 이유: 깨어난 시점에 조건이 이미 다른 고루틴에 의해 바뀌었을 수 있고(허위 깨어남 포함), `Signal`과 조건 확인 사이에 경쟁이 있기 때문입니다.

### 예제: 크기가 제한된 큐

```go
type BoundedQueue[T any] struct {
	mu       sync.Mutex
	notEmpty *sync.Cond
	notFull  *sync.Cond
	items    []T
	cap      int
}

func NewBoundedQueue[T any](capacity int) *BoundedQueue[T] {
	q := &BoundedQueue[T]{cap: capacity}
	q.notEmpty = sync.NewCond(&q.mu)
	q.notFull = sync.NewCond(&q.mu)
	return q
}

func (q *BoundedQueue[T]) Put(v T) {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.items) == q.cap {
		q.notFull.Wait()
	}
	q.items = append(q.items, v)
	q.notEmpty.Signal()
}

func (q *BoundedQueue[T]) Get() T {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.items) == 0 {
		q.notEmpty.Wait()
	}
	v := q.items[0]
	q.items = q.items[1:]
	q.notFull.Signal()
	return v
}
```

```go
func main() {
	q := NewBoundedQueue[int](2)
	var wg sync.WaitGroup

	wg.Add(1)
	go func() {
		defer wg.Done()
		for i := 1; i <= 5; i++ {
			q.Put(i)
			fmt.Println("put", i)
		}
	}()

	wg.Add(1)
	go func() {
		defer wg.Done()
		for range 5 {
			time.Sleep(50 * time.Millisecond)
			fmt.Println("  got", q.Get())
		}
	}()
	wg.Wait()
}
```

```text
put 1
put 2
  got 1
put 3
  got 2
put 4
  got 3
put 5
  got 4
  got 5
```

### Broadcast 예: 시작 신호 / 설정 변경 알림

```go
type Gate struct {
	mu   sync.Mutex
	cond *sync.Cond
	open bool
}

func NewGate() *Gate {
	g := &Gate{}
	g.cond = sync.NewCond(&g.mu)
	return g
}

func (g *Gate) Wait() {
	g.mu.Lock()
	for !g.open {
		g.cond.Wait()
	}
	g.mu.Unlock()
}

func (g *Gate) Open() {
	g.mu.Lock()
	g.open = true
	g.mu.Unlock()
	g.cond.Broadcast()
}
```

### Cond 대신 채널을 쓰면?

`Cond`는 **타임아웃과 취소를 지원하지 않습니다**. `Wait`을 `select`에 넣을 수 없기 때문입니다. 위의 `Gate`는 `close(chan struct{})`로 더 간단하게 구현됩니다.

```go
type Gate struct{ ch chan struct{} }

func NewGate() *Gate  { return &Gate{ch: make(chan struct{})} }
func (g *Gate) Open() { close(g.ch) }                    // 중복 호출 시 패닉 → Once로 보호
func (g *Gate) Wait(ctx context.Context) error {
	select {
	case <-g.ch:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

| 요구 | 권장 |
|------|------|
| 일회성 이벤트 브로드캐스트 | `close(ch)` |
| 취소·타임아웃 필요 | 채널 + `select` |
| 반복적 상태 변화 + 여러 조건 + 락 보호 상태 | `Cond` |
| 단순 생산자-소비자 | 버퍼 채널 |

현대 Go 코드에서 `Cond`는 드뭅니다. 표준 라이브러리 내부나 저수준 자료구조에서 주로 만나게 됩니다.

## 6.5 선택 가이드

```mermaid
flowchart TD
    A[어떤 문제인가?] --> B{한 번만 초기화?}
    B -- 예 --> C[sync.Once / OnceValue]
    A --> D{임시 객체 할당이 병목?}
    D -- 예 --> E[sync.Pool]
    A --> F{동시 접근 맵?}
    F -- 읽기 위주/키 분리 --> G[sync.Map]
    F -- 그 외 --> H[map + Mutex/RWMutex]
    A --> I{조건 대기/통지?}
    I -- 취소 필요 --> J[채널 + select]
    I -- 락 보호 상태 --> K[sync.Cond]
```

## 6.6 흔한 실수 요약

| 도구 | 실수 | 예방 |
|------|------|------|
| Once | `Do` 내부에서 재귀 `Do` | 초기화 로직 분리 |
| Once | 실패한 초기화가 영구 고정 | Mutex 기반 재시도 구현 |
| Pool | `Put` 후 재사용, `Reset` 누락 | `defer`로 정리 후 반환, 코드 리뷰 |
| Pool | 연결 객체 풀링 | 전용 커넥션 풀 사용 |
| Map | 복합 연산을 `Load`+`Store`로 처리 | `LoadOrStore`/`CompareAndSwap` 또는 Mutex |
| Cond | `if`로 조건 검사 | 항상 `for` 루프 |
| Cond | `Signal` 시 락 누락 상태에서 조건 변경 | 조건 변경은 항상 락 아래에서 |

## 요약

- `Once`는 성공/실패와 무관하게 한 번만 실행하며, `OnceFunc/OnceValue/OnceValues`가 보일러플레이트를 줄인다.
- `Pool`은 GC에 비워질 수 있는 **임시 객체 재사용기**이며, `Reset`과 `Put` 후 미사용 규칙이 필수다.
- `sync.Map`은 읽기 위주·키 분리 같은 특수 상황용이며 기본은 `map + Mutex`다.
- `Cond`는 `for` 루프 + 락과 함께 쓰지만 취소를 지원하지 않아 채널로 대체되는 경우가 많다.

## 연습문제

1. **지연 초기화 비교**: DB 연결을 `sync.Once`, `sync.OnceValues`, Mutex 재시도 방식 세 가지로 구현하고, 초기 연결 실패 시 동작 차이를 테스트로 보이세요.
2. **JSON 인코딩 풀**: `bytes.Buffer` 풀을 적용한 JSON 응답 렌더러를 만들고 `-benchmem`으로 할당 감소량을 측정하세요. 큰 버퍼를 풀에서 버리는 기준도 실험하세요.
3. **맵 선택 실험**: 읽기 99%, 쓰기 1% 워크로드와 키가 겹치지 않는 쓰기 워크로드에서 `map+RWMutex`와 `sync.Map`을 `RunParallel`로 비교해 표로 정리하세요.
4. **Cond → 채널 리팩터링**: 6.4절 `BoundedQueue`를 `context` 취소를 지원하는 채널 기반 구현으로 바꾸고, 두 방식의 장단점을 서술하세요.

---

[◀ 이전: 5장. sync 패키지 Mutex, RWMutex, WaitGroup](ch05-sync패키지_Mutex_RWMutex_WaitGroup.md) | [📖 목차](00-목차.md) | [다음: 7장. 원자적 연산과 sync/atomic ▶](ch07-원자적연산과sync_atomic.md)
