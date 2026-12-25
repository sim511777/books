# 5장. sync 패키지: Mutex, RWMutex, WaitGroup

[◀ 이전: 4장. select와 타임아웃](ch04-select와타임아웃_논블로킹.md) | [📖 목차](00-목차.md) | [다음: 6장. sync Once, Pool, Map, Cond ▶](ch06-sync_Once_Pool_Map_Cond.md)

---

"메모리를 공유하여 통신하지 말고, 통신하여 메모리를 공유하라"는 Go의 격언이 있지만, 실무에서는 **공유 상태를 뮤텍스로 보호하는 편이 더 단순하고 빠른 경우**가 많습니다. 캐시, 카운터, 설정 저장소, 연결 풀 상태 같은 것이 대표적입니다. 이번 장에서는 `sync.Mutex`, `sync.RWMutex`, `sync.WaitGroup`을 정확하게 사용하는 법을 다룹니다.

## 학습 목표

- 데이터 레이스가 왜 발생하며 Mutex가 이를 어떻게 막는지 설명한다.
- `Lock/Unlock`, `defer`, `TryLock`의 올바른 사용법을 익힌다.
- `RWMutex`가 유리한 조건과 불리한 조건을 판단한다.
- `WaitGroup`(Go 1.25의 `wg.Go` 포함)으로 고루틴 완료를 기다린다.
- 데드락, 락 복사, 락 순서 문제 등 대표적인 함정을 피한다.

## 5.1 데이터 레이스와 임계 구역

두 개 이상의 고루틴이 같은 메모리를 동시에 접근하고, 그중 하나 이상이 쓰기이며, 동기화가 없으면 **데이터 레이스**입니다.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	counter := 0
	for range 1000 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter++ // 읽기-수정-쓰기: 원자적이지 않다
		}()
	}
	wg.Wait()
	fmt.Println(counter)
}
```

```text
$ go run -race main.go
==================
WARNING: DATA RACE
Read at 0x00c0000a6010 by goroutine 8:
  main.main.func1()
      main.go:14 +0x...
Previous write at 0x00c0000a6010 by goroutine 7:
  ...
957
Found 1 data race(s)
```

`counter++`는 "읽기 → 증가 → 쓰기" 3단계이므로 중간에 다른 고루틴이 끼어들어 값이 유실됩니다.

## 5.2 sync.Mutex

```go
var (
	mu      sync.Mutex
	counter int
)

func inc() {
	mu.Lock()
	defer mu.Unlock()
	counter++
}
```

`Mutex`는 **상호 배제 잠금**입니다. `Lock`을 획득한 고루틴만 임계 구역에 들어갈 수 있고, 다른 고루틴은 `Unlock`될 때까지 블록됩니다. 제로값이 곧 "잠기지 않은 뮤텍스"이므로 별도 초기화가 필요 없습니다.

### 구조체에 뮤텍스를 내장하는 관례

```go
type SafeCounter struct {
	mu sync.Mutex // 보호 대상 필드 바로 위에 선언하는 것이 관례
	m  map[string]int
}

func NewSafeCounter() *SafeCounter {
	return &SafeCounter{m: make(map[string]int)}
}

func (c *SafeCounter) Inc(key string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.m[key]++
}

func (c *SafeCounter) Get(key string) int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.m[key]
}

func (c *SafeCounter) Snapshot() map[string]int {
	c.mu.Lock()
	defer c.mu.Unlock()
	cp := make(map[string]int, len(c.m))
	for k, v := range c.m { // maps.Clone(c.m)으로 대체 가능
		cp[k] = v
	}
	return cp
}
```

> **설계 원칙**: 뮤텍스는 **보호하는 데이터와 함께** 구조체 안에 숨기고, 외부에는 메서드만 노출합니다. `Lock`을 호출자에게 맡기면 실수가 반복됩니다. 내부 맵이나 슬라이스를 그대로 반환하지 말고 **복사본**을 반환하세요.

### defer Unlock의 비용과 이점

`defer`는 Go 1.14 이후 오픈 코딩 최적화로 거의 공짜입니다. 패닉이나 조기 `return`에서도 `Unlock`이 보장되므로 기본적으로 `defer mu.Unlock()`을 쓰세요. 임계 구역을 매우 짧게 해야 할 때만 명시적으로 푸세요.

```go
func (c *Cache) Load(key string) (Value, error) {
	c.mu.Lock()
	v, ok := c.m[key]
	c.mu.Unlock() // 느린 I/O 전에 락 해제
	if ok {
		return v, nil
	}
	return c.fetchFromDB(key) // 락 밖에서 느린 작업 수행
}
```

> **황금률**: 락을 잡은 채로 네트워크 호출, 디스크 I/O, 채널 송수신, 알 수 없는 콜백 호출을 하지 마세요.

### TryLock

Go 1.18부터 `TryLock`이 있습니다. 락을 즉시 얻으면 `true`, 아니면 블록하지 않고 `false`를 반환합니다.

```go
if mu.TryLock() {
	defer mu.Unlock()
	refresh()
} else {
	fmt.Println("다른 고루틴이 이미 갱신 중, 건너뜀")
}
```

문서도 "TryLock의 올바른 사용처는 드물다"고 경고합니다. 가능하면 채널이나 `singleflight` 같은 더 명시적인 설계를 고려하세요.

## 5.3 뮤텍스 내부 동작 맛보기

| 모드 | 설명 |
|------|------|
| 정상(normal) 모드 | 대기자는 FIFO로 깨어나지만 새로 도착한 고루틴과 경쟁. 처리량 우수 |
| 기아(starvation) 모드 | 대기자가 1ms 이상 락을 못 얻으면 전환. 락이 대기열 맨 앞에 직접 인계됨 |
| 스피닝 | 멀티코어에서 짧게 CPU를 돌며 락 해제를 기다린 뒤 파킹 |

```mermaid
stateDiagram-v2
    [*] --> Unlocked
    Unlocked --> Locked: Lock() 성공
    Locked --> Unlocked: Unlock()
    Locked --> Locked: 대기자 파킹 (세마포어)
    Locked --> Starving: 대기 1ms 초과
    Starving --> Unlocked: 대기열 선두에 직접 인계
```

뮤텍스는 **재진입 불가**(non-reentrant)입니다. 같은 고루틴이 이미 잡은 락을 다시 `Lock`하면 데드락입니다.

```go
func (c *SafeCounter) IncTwice(k string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.Inc(k) // Inc 안에서 또 Lock → 영원히 블록!
}
```

해결: 락을 잡지 않는 내부 메서드(`incLocked`)를 만들어 공개 메서드가 락을 잡은 뒤 호출하게 합니다. 관례상 이름에 `Locked` 접미사를 붙입니다.

```go
func (c *SafeCounter) Inc(k string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.incLocked(k)
}

func (c *SafeCounter) incLocked(k string) { c.m[k]++ } // 호출자가 mu를 보유해야 함
```

## 5.4 sync.RWMutex

읽기가 쓰기보다 훨씬 많다면 `RWMutex`로 읽기 동시성을 확보할 수 있습니다.

- `RLock/RUnlock`: 여러 고루틴이 **동시에** 읽기 락을 가질 수 있음
- `Lock/Unlock`: 쓰기 락은 **독점**, 읽기 락과도 배타적

```go
type Config struct {
	mu   sync.RWMutex
	data map[string]string
}

func (c *Config) Get(k string) (string, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	v, ok := c.data[k]
	return v, ok
}

func (c *Config) Set(k, v string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.data[k] = v
}
```

### RWMutex를 쓰면 안 되는 경우

| 상황 | 이유 |
|------|------|
| 임계 구역이 매우 짧음 | RWMutex의 원자 연산 오버헤드가 Mutex보다 큼 |
| 쓰기 비율이 높음 | 쓰기가 읽기를 기다리게 되어 오히려 느림 |
| 읽기 중 업그레이드(`RLock`→`Lock`) 시도 | **데드락**. Go는 업그레이드를 지원하지 않음 |
| 재귀적 `RLock` | 중간에 쓰기 대기자가 끼면 데드락 |

```go
// 위험: 재귀적 읽기 락
func (c *Config) A() {
	c.mu.RLock()
	defer c.mu.RUnlock()
	c.B() // B가 RLock을 또 호출하고, 그 사이 Lock 대기자가 있으면 데드락
}
```

Go의 `RWMutex`는 쓰기 대기자가 있으면 이후 도착하는 `RLock`을 막아 **쓰기 기아를 방지**합니다. 이 때문에 재귀 읽기 락이 위험합니다.

### 벤치마크로 판단하기

```go
func BenchmarkMutexRead(b *testing.B) {
	var mu sync.Mutex
	m := map[int]int{1: 1}
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			mu.Lock()
			_ = m[1]
			mu.Unlock()
		}
	})
}

func BenchmarkRWMutexRead(b *testing.B) {
	var mu sync.RWMutex
	m := map[int]int{1: 1}
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			mu.RLock()
			_ = m[1]
			mu.RUnlock()
		}
	})
}
```

```text
$ go test -bench=Read -cpu=1,8
BenchmarkMutexRead      	 60000000	  20.1 ns/op
BenchmarkMutexRead-8    	 12000000	  98.4 ns/op
BenchmarkRWMutexRead    	 50000000	  24.3 ns/op
BenchmarkRWMutexRead-8  	 40000000	  31.7 ns/op
```

(수치는 예시이며 하드웨어에 따라 다릅니다.) 코어 수가 늘수록 읽기 위주 작업에서 `RWMutex`가 유리해지지만, 임계 구역이 극히 짧으면 `atomic.Pointer`(7장)로 불변 스냅샷을 교체하는 방식이 더 빠를 수 있습니다.

## 5.5 sync.WaitGroup

`WaitGroup`은 **N개 고루틴의 완료를 기다리는** 카운터입니다.

| 메서드 | 의미 |
|--------|------|
| `Add(n)` | 카운터를 n 증가 (음수 가능) |
| `Done()` | `Add(-1)` |
| `Wait()` | 카운터가 0이 될 때까지 블록 |
| `Go(f)` | (Go 1.25+) `Add(1)` 후 고루틴 실행, 종료 시 `Done` |

```go
func main() {
	var wg sync.WaitGroup
	results := make([]int, 5)

	for i := range 5 {
		wg.Add(1) // 고루틴을 시작하기 "전에" 호출
		go func() {
			defer wg.Done()
			results[i] = i * i // 각 고루틴이 서로 다른 인덱스만 씀 → 레이스 없음
		}()
	}

	wg.Wait()
	fmt.Println(results)
}
```

```text
[0 1 4 9 16]
```

> Go 1.22부터 `for` 루프 변수는 **반복마다 새로 생성**되므로 `i := i` 복사 없이 클로저에서 안전하게 사용할 수 있습니다(`go.mod`가 `go 1.22` 이상일 때).

### Go 1.25의 wg.Go

```go
var wg sync.WaitGroup
for _, u := range urls {
	wg.Go(func() { // Add(1) + go + defer Done() 를 한 번에
		fetch(u)
	})
}
wg.Wait()
```

Go 1.24 이하에서는 `Add`/`Done`을 직접 작성합니다. `Add`를 고루틴 **안에서** 호출하는 실수를 `wg.Go`가 구조적으로 막아 줍니다.

### 대표적인 실수

```go
// 잘못된 예 1: 고루틴 안에서 Add → Wait가 먼저 통과할 수 있음
go func() {
	wg.Add(1)
	defer wg.Done()
	work()
}()
wg.Wait()

// 잘못된 예 2: WaitGroup을 값으로 복사
func run(wg sync.WaitGroup) { defer wg.Done() } // 복사본의 카운터만 감소 → 영원히 Wait

// 올바른 예: 포인터로 전달
func run(wg *sync.WaitGroup) { defer wg.Done() }
```

카운터가 음수가 되면 `panic: sync: negative WaitGroup counter`가 발생합니다. `go vet`의 `copylocks` 검사가 값 복사를 잡아 줍니다.

### 결과 수집 패턴

```go
func parallelSquares(nums []int) []int {
	out := make([]int, len(nums))
	var wg sync.WaitGroup
	for i, n := range nums {
		wg.Add(1)
		go func() {
			defer wg.Done()
			out[i] = n * n
		}()
	}
	wg.Wait()
	return out
}

// 채널로 수집: 닫기 담당 고루틴을 따로 둔다
func collect(jobs []int) <-chan int {
	ch := make(chan int)
	var wg sync.WaitGroup
	for _, j := range jobs {
		wg.Add(1)
		go func() {
			defer wg.Done()
			ch <- j * 2
		}()
	}
	go func() {
		wg.Wait()
		close(ch)
	}()
	return ch
}
```

에러 전파와 취소까지 필요하면 `errgroup`(11장)이 `WaitGroup`보다 적합합니다.

## 5.6 데드락과 락 순서

### 락 순서 역전

```go
// 고루틴 1: transfer(a, b)   고루틴 2: transfer(b, a)
func transfer(from, to *Account, amt int) {
	from.mu.Lock()
	defer from.mu.Unlock()
	to.mu.Lock() // 상대도 반대 순서로 잡으면 서로 영원히 대기
	defer to.mu.Unlock()
	from.balance -= amt
	to.balance += amt
}
```

해결: **전역 일관된 락 순서**를 정합니다(예: ID 오름차순).

```go
func transfer(from, to *Account, amt int) {
	first, second := from, to
	if first.id > second.id {
		first, second = second, first
	}
	first.mu.Lock()
	defer first.mu.Unlock()
	second.mu.Lock()
	defer second.mu.Unlock()
	from.balance -= amt
	to.balance += amt
}
```

### 런타임의 데드락 감지

모든 고루틴이 블록되면 런타임이 알려 줍니다.

```text
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [sync.Mutex.Lock]:
sync.runtime_SemacquireMutex(...)
```

단, 다른 고루틴(예: HTTP 서버, 타이머)이 하나라도 살아 있으면 감지되지 않고 **조용히 멈춥니다**. 이때는 `kill -QUIT`(SIGQUIT)으로 모든 고루틴의 스택을 덤프하거나 pprof의 goroutine 프로파일(16장)을 확인하세요.

### 락 관련 체크리스트

| 점검 항목 | 방법 |
|-----------|------|
| Mutex/WaitGroup 값 복사 | `go vet ./...` (`copylocks`) |
| 데이터 레이스 | `go test -race`, `go run -race` |
| 락 보유 시간 | 뮤텍스 프로파일 `runtime.SetMutexProfileFraction` |
| 락 순서 | 코드 리뷰 + 문서화 |

### 뮤텍스 프로파일 켜기

```go
import (
	_ "net/http/pprof"
	"runtime"
)

func init() {
	runtime.SetMutexProfileFraction(5) // 평균 1/5 확률로 경합 이벤트 샘플링
}
```

```bash
go tool pprof http://localhost:6060/debug/pprof/mutex
```

## 5.7 Mutex vs 채널: 무엇을 고를까

| 상황 | 권장 |
|------|------|
| 공유 캐시/카운터/맵 보호 | Mutex |
| 소유권 이전, 파이프라인, 이벤트 전달 | 채널 |
| 작업 완료 신호 | WaitGroup 또는 채널 close |
| 상태 머신을 한 고루틴이 소유 | 채널(액터 스타일) |
| 단순 플래그/카운터 | `sync/atomic` (7장) |

"공유 자원의 **상태**를 보호"하면 Mutex, "데이터의 **흐름**을 조율"하면 채널이라고 기억하세요.

## 5.8 종합 예제: TTL 캐시

```go
type entry struct {
	value   string
	expires time.Time
}

type TTLCache struct {
	mu    sync.RWMutex
	items map[string]entry
	ttl   time.Duration
}

func NewTTLCache(ttl time.Duration) *TTLCache {
	c := &TTLCache{items: make(map[string]entry), ttl: ttl}
	go c.janitor()
	return c
}

func (c *TTLCache) Set(k, v string) {
	c.mu.Lock()
	c.items[k] = entry{v, time.Now().Add(c.ttl)}
	c.mu.Unlock()
}

func (c *TTLCache) Get(k string) (string, bool) {
	c.mu.RLock()
	e, ok := c.items[k]
	c.mu.RUnlock()
	if !ok || time.Now().After(e.expires) {
		return "", false
	}
	return e.value, true
}

func (c *TTLCache) janitor() {
	t := time.NewTicker(c.ttl)
	defer t.Stop()
	for range t.C {
		now := time.Now()
		c.mu.Lock()
		for k, e := range c.items {
			if now.After(e.expires) {
				delete(c.items, k)
			}
		}
		c.mu.Unlock()
	}
}
```

이 코드는 `janitor` 고루틴을 종료할 방법이 없어 **누수**됩니다. 실무에서는 `Close()` 메서드와 `done` 채널 또는 `context`를 추가해야 합니다. 연습문제로 남깁니다.

## 요약

- 공유 상태는 `Mutex`로 보호하고, 뮤텍스는 데이터와 함께 캡슐화하며 `defer Unlock`을 기본으로 한다.
- 락을 쥔 채 느린 작업(I/O, 채널, 콜백)을 하지 않는다. `Mutex`는 재진입이 불가능하다.
- `RWMutex`는 읽기 위주·긴 임계 구역에서 유리하며, 락 업그레이드와 재귀 읽기 락은 데드락 위험이 있다.
- `WaitGroup`은 `Add`를 고루틴 시작 전에, 포인터로 전달한다. Go 1.25의 `wg.Go`를 활용한다.
- 락 순서를 일관되게 유지하고 `-race`, `go vet`, 뮤텍스 프로파일로 검증한다.

## 연습문제

1. **레이스 재현과 수정**: 5.1절 카운터 코드를 `-race`로 실행해 레이스를 확인하고, `Mutex`로 수정한 뒤 `sync/atomic`(7장 예고) 버전과 벤치마크로 비교하세요.
2. **RWMutex 손익분기점**: 읽기:쓰기 비율을 99:1, 90:10, 50:50으로 바꿔 `Mutex`와 `RWMutex`의 처리량을 `-cpu=1,4,8`로 측정하고 표로 정리하세요.
3. **종료 가능한 TTL 캐시**: 5.8절 캐시에 `Close()`를 추가해 janitor 고루틴이 확실히 종료되도록 하고, `goleak`(또는 `runtime.NumGoroutine`)으로 누수가 없음을 테스트하세요.
4. **은행 이체 데드락**: 락 순서 역전 데드락을 의도적으로 재현한 뒤 ID 순서로 수정하세요. SIGQUIT 스택 덤프에서 두 고루틴이 서로를 기다리는 위치를 찾아 설명하세요.

---

[◀ 이전: 4장. select와 타임아웃](ch04-select와타임아웃_논블로킹.md) | [📖 목차](00-목차.md) | [다음: 6장. sync Once, Pool, Map, Cond ▶](ch06-sync_Once_Pool_Map_Cond.md)
