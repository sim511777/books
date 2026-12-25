# 7장. 원자적 연산과 sync/atomic

[◀ 이전: 6장. sync Once, Pool, Map, Cond](ch06-sync_Once_Pool_Map_Cond.md) | [📖 목차](00-목차.md) | [다음: 8장. context 패키지와 취소 전파 ▶](ch08-context패키지와취소전파.md)

---

뮤텍스는 강력하지만 고루틴을 파킹시킬 수 있어 비용이 있습니다. 카운터, 플래그, 설정 스냅샷처럼 **단일 값**만 동시에 다룬다면 CPU가 제공하는 **원자적(atomic) 명령**으로 락 없이 안전하게 처리할 수 있습니다. 이번 장에서는 Go 1.19에 도입된 타입 기반 API(`atomic.Int64`, `atomic.Pointer[T]` 등)를 중심으로 다룹니다.

## 학습 목표

- 원자적 연산이 보장하는 것과 보장하지 않는 것을 구분한다.
- `atomic.Int32/Int64/Uint64/Bool/Value/Pointer[T]`를 활용한다.
- Compare-And-Swap(CAS) 루프로 락 없는 갱신을 구현한다.
- `atomic.Pointer`로 불변 스냅샷을 교체하는 읽기 최적화 패턴을 익힌다.
- 원자 연산의 한계(ABA, 복합 불변식)와 Mutex 선택 기준을 안다.

## 7.1 왜 원자적 연산인가

5장의 `counter++`는 3단계였기 때문에 레이스가 발생했습니다. 원자 연산은 "읽기-수정-쓰기"를 **하나의 분할 불가능한 명령**으로 실행합니다.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var counter atomic.Int64
	var wg sync.WaitGroup

	for range 1000 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter.Add(1)
		}()
	}
	wg.Wait()
	fmt.Println(counter.Load())
}
```

```text
1000
```

### 원자 연산이 보장하는 것

| 보장 | 설명 |
|------|------|
| 원자성 | 연산 중간 상태를 다른 고루틴이 볼 수 없음 |
| 가시성/순서 | Go의 원자 연산은 **순차 일관성(sequentially consistent)**. 한 원자 연산의 효과가 이를 관측한 다른 원자 연산 이전의 쓰기를 함께 보이게 함(14장) |
| 레이스 디텍터 인식 | 원자 연산은 `-race`에서 레이스로 보고되지 않음 |

원자 연산이 보장하지 **않는** 것: **여러 변수 간의 불변식**. 두 개의 원자 변수를 각각 갱신하는 사이에 다른 고루틴이 일관되지 않은 상태를 볼 수 있습니다.

## 7.2 타입 기반 API (Go 1.19+)

옛 함수형 API(`atomic.AddInt64(&x, 1)`)는 일반 변수에 아무 곳에서나 비원자 접근을 섞을 위험이 있었습니다. 타입 기반 API는 값을 **메서드로만** 접근하게 하여 이를 방지합니다.

| 타입 | 주요 메서드 |
|------|-------------|
| `atomic.Int32`, `Int64`, `Uint32`, `Uint64`, `Uintptr` | `Load`, `Store`, `Add`, `Swap`, `CompareAndSwap`, `And`/`Or`(1.23+) |
| `atomic.Bool` | `Load`, `Store`, `Swap`, `CompareAndSwap` |
| `atomic.Pointer[T]` | `Load`, `Store`, `Swap`, `CompareAndSwap` |
| `atomic.Value` | `Load`, `Store`, `Swap`, `CompareAndSwap` (`any` 저장) |

```go
var (
	requests atomic.Int64
	healthy  atomic.Bool
	state    atomic.Int32
)

func init() { healthy.Store(true) }

func handle() {
	requests.Add(1)
	if !healthy.Load() {
		return
	}
	// ...
}

func demo() {
	old := requests.Swap(0) // 값을 0으로 바꾸고 이전 값을 얻음 (주기적 통계 리셋)
	fmt.Println("지난 구간 요청 수:", old)

	// 상태 전이: 0(대기) → 1(실행)은 한 고루틴만 성공
	if state.CompareAndSwap(0, 1) {
		fmt.Println("내가 실행 권한 획득")
	}
}
```

### 정렬과 복사 주의

- 타입 기반 값은 내부에 `noCopy`를 가져, **복사하면 `go vet`이 경고**합니다. 구조체 필드로 둘 때 구조체를 값으로 복사하지 마세요.
- 32비트 플랫폼에서 64비트 원자 연산은 8바이트 정렬이 필요합니다. `atomic.Int64` 같은 타입 기반 API는 정렬을 자동 보장하므로 옛 `atomic.AddInt64`보다 안전합니다.

```go
type Stats struct {
	Hits   atomic.Int64
	Misses atomic.Int64
}

// 올바른 사용: 포인터로 공유
func (s *Stats) Ratio() float64 {
	h, m := s.Hits.Load(), s.Misses.Load()
	if h+m == 0 {
		return 0
	}
	return float64(h) / float64(h+m)
}
```

위 `Ratio`는 `Hits`와 `Misses`를 서로 다른 시점에 읽으므로 **근사치**입니다. 통계 용도로는 충분하지만 정확한 스냅샷이 필요하면 Mutex를 쓰세요.

## 7.3 CAS 루프: 락 없는 갱신

`CompareAndSwap(old, new)`는 "현재 값이 `old`와 같을 때만 `new`로 교체"하고 성공 여부를 반환합니다. 실패하면 값을 다시 읽어 재시도하는 **CAS 루프**가 기본 패턴입니다.

```go
// 최댓값 갱신
func updateMax(m *atomic.Int64, v int64) {
	for {
		cur := m.Load()
		if v <= cur {
			return
		}
		if m.CompareAndSwap(cur, v) {
			return
		}
		// 다른 고루틴이 먼저 바꿈 → 다시 읽고 재시도
	}
}

func main() {
	var peak atomic.Int64
	var wg sync.WaitGroup
	for i := range 100 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			updateMax(&peak, int64(i*3%97))
		}()
	}
	wg.Wait()
	fmt.Println("최댓값:", peak.Load())
}
```

```text
최댓값: 96
```

### 락 없는 스핀락(교육용)

```go
type SpinLock struct{ locked atomic.Bool }

func (s *SpinLock) Lock() {
	for !s.locked.CompareAndSwap(false, true) {
		runtime.Gosched() // 양보하지 않으면 CPU를 낭비
	}
}
func (s *SpinLock) Unlock() { s.locked.Store(false) }
```

> 실무에서는 `sync.Mutex`가 스피닝과 파킹을 훨씬 잘 조합하므로 직접 만든 스핀락을 쓰지 마세요. 위 코드는 원리 이해용입니다.

### ABA 문제

CAS는 "값이 같다"만 확인합니다. 값이 A → B → A로 바뀌었다면 중간 변화를 감지하지 못합니다. 값만 비교하는 카운터·최댓값 갱신에는 문제가 없지만, **포인터 기반 락 프리 자료구조**에서는 재활용된 노드가 같은 주소를 가질 때 위험합니다. Go는 GC가 있어 해제된 메모리 주소가 즉시 재사용되지 않으므로 포인터 ABA가 상당 부분 완화되지만, **논리적 ABA**(상태 값이 되돌아옴)는 여전히 주의해야 합니다. 버전 번호를 함께 포장해 비교하면 해결됩니다.

## 7.4 atomic.Pointer[T]: 불변 스냅샷 교체

가장 실용적인 패턴입니다. 설정·라우팅 테이블 같은 **읽기가 압도적이고 가끔 통째로 교체**되는 데이터를 락 없이 제공합니다.

```go
type Config struct {
	Timeout  time.Duration
	Features map[string]bool
}

var current atomic.Pointer[Config]

func init() {
	current.Store(&Config{Timeout: 3 * time.Second, Features: map[string]bool{"beta": false}})
}

// 읽기: 락 없음, 매우 빠름
func Timeout() time.Duration {
	return current.Load().Timeout
}

// 갱신: 새 객체를 만들어 통째로 교체 (기존 객체는 수정하지 않는다!)
func Reload(newTimeout time.Duration, features map[string]bool) {
	next := &Config{Timeout: newTimeout, Features: maps.Clone(features)}
	current.Store(next)
}
```

핵심 규칙은 **저장한 객체를 이후 절대 수정하지 않는 것(불변성)**입니다. 수정이 필요하면 복사 후 `Store`하거나, 동시 갱신이 있다면 CAS 루프를 씁니다(Copy-On-Write).

```go
// 동시 갱신이 있는 Copy-On-Write
func EnableFeature(name string) {
	for {
		old := current.Load()
		next := &Config{Timeout: old.Timeout, Features: maps.Clone(old.Features)}
		next.Features[name] = true
		if current.CompareAndSwap(old, next) {
			return
		}
	}
}
```

```mermaid
sequenceDiagram
    participant R as 읽기 고루틴들
    participant P as atomic.Pointer
    participant W as 갱신 고루틴
    R->>P: Load() → 설정 v1
    W->>W: v1 복사 후 v2 생성/수정
    W->>P: CompareAndSwap(v1, v2)
    R->>P: Load() → 설정 v2
    Note over R: 이미 v1을 쥔 읽기는 끝까지 v1을 일관되게 봄
```

### Mutex 방식과의 비교

```go
func BenchmarkConfigRWMutex(b *testing.B) {
	var mu sync.RWMutex
	cfg := &Config{Timeout: time.Second}
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			mu.RLock()
			_ = cfg.Timeout
			mu.RUnlock()
		}
	})
}

func BenchmarkConfigAtomicPointer(b *testing.B) {
	var p atomic.Pointer[Config]
	p.Store(&Config{Timeout: time.Second})
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			_ = p.Load().Timeout
		}
	})
}
```

```text
BenchmarkConfigRWMutex-8          30000000   38.5 ns/op
BenchmarkConfigAtomicPointer-8   1000000000   0.31 ns/op
```

(예시 수치) RWMutex는 모든 코어가 같은 캐시라인의 카운터를 갱신하느라 경합하지만, `atomic.Load`는 읽기 전용이라 코어 수에 비례해 확장됩니다.

## 7.5 atomic.Value (레거시 호환)

제네릭 이전에 임의 값을 저장하던 타입입니다.

```go
var v atomic.Value
v.Store(Config{Timeout: time.Second})
cfg := v.Load().(Config)
```

규칙: **항상 같은 구체 타입**으로 저장해야 하며, 다른 타입을 `Store`하면 패닉, `nil` 저장도 패닉입니다. 새 코드에서는 타입 안전한 `atomic.Pointer[T]`를 우선 고려하세요.

## 7.6 실전 패턴

### 1) 정상 종료 플래그

```go
type Server struct {
	closing atomic.Bool
	active  atomic.Int32
}

func (s *Server) Serve(req Request) error {
	if s.closing.Load() {
		return errors.New("종료 중")
	}
	s.active.Add(1)
	defer s.active.Add(-1)
	// ... 처리
	return nil
}

func (s *Server) Shutdown() {
	s.closing.Store(true)
	for s.active.Load() > 0 {
		time.Sleep(10 * time.Millisecond)
	}
}
```

주의: `closing` 확인과 `active.Add(1)` 사이에 틈이 있어 `Shutdown`이 놓칠 수 있습니다. 완전한 정확성이 필요하면 `WaitGroup`이나 Mutex로 두 동작을 묶어야 합니다. 이것이 **복합 불변식은 원자 연산만으로 해결하지 못한다**는 전형적 사례입니다.

### 2) 간단한 ID/시퀀스 발급기

```go
var nextID atomic.Uint64

func NewID() uint64 { return nextID.Add(1) }
```

### 3) 한 번만 실행하는 가벼운 가드

```go
var started atomic.Bool

func Start() {
	if !started.CompareAndSwap(false, true) {
		return // 이미 시작됨
	}
	go runLoop()
}
```

이 패턴은 `sync.Once`와 달리 **다른 호출자가 초기화 완료를 기다려 주지 않는다**는 차이가 있습니다. 초기화 결과를 즉시 써야 한다면 `Once`를 쓰세요.

### 4) 경량 통계 수집기

```go
type Metrics struct {
	reqTotal atomic.Uint64
	reqErr   atomic.Uint64
	inFlight atomic.Int64
	latSumNs atomic.Int64
}

func (m *Metrics) Observe(d time.Duration, err error) {
	m.reqTotal.Add(1)
	if err != nil {
		m.reqErr.Add(1)
	}
	m.latSumNs.Add(int64(d))
}
```

### 5) 비트 플래그 (Go 1.23+ `And`/`Or`)

```go
const (
	FlagRead  uint32 = 1 << iota // 1
	FlagWrite                    // 2
	FlagExec                     // 4
)

var perms atomic.Uint32

func grant(f uint32)  { perms.Or(f) }
func revoke(f uint32) { perms.And(^f) }
func has(f uint32) bool { return perms.Load()&f != 0 }
```

## 7.7 거짓 공유(False Sharing)

서로 다른 고루틴이 **인접한 서로 다른 변수**를 갱신해도 같은 캐시라인(보통 64바이트)에 있으면 코어 간 캐시라인 무효화가 반복되어 느려집니다.

```go
type CountersBad struct {
	a atomic.Int64 // a와 b가 같은 캐시라인
	b atomic.Int64
}

type CountersGood struct {
	a atomic.Int64
	_ [56]byte // 패딩으로 64바이트 경계 분리
	b atomic.Int64
	_ [56]byte
}
```

핫 카운터를 코어별로 분산하는 샤딩(sharding)도 흔한 해법입니다. 다만 이런 최적화는 **프로파일링으로 병목이 확인된 뒤**에만 도입하세요.

## 7.8 Mutex vs Atomic 선택 기준

| 질문 | atomic | Mutex |
|------|:------:|:-----:|
| 보호 대상이 **단일 변수**인가? | ✅ | ✅ |
| 여러 필드가 함께 일관돼야 하는가? | ❌ | ✅ |
| 읽기가 매우 빈번하고 값을 통째로 교체 가능한가? | ✅ (`Pointer`) | △ |
| 임계 구역에 조건 분기/루프/맵 수정이 있는가? | ❌ | ✅ |
| 코드 가독성/유지보수 우선인가? | △ | ✅ |

```mermaid
flowchart TD
    A[공유 상태 보호 필요] --> B{단일 값인가?}
    B -- 아니오 --> M[Mutex]
    B -- 예 --> C{읽고-판단-쓰기가 복잡?}
    C -- 예 --> M
    C -- 아니오 --> D{통째 교체형 읽기 위주?}
    D -- 예 --> P[atomic.Pointer + 불변 객체]
    D -- 아니오 --> I[atomic.Int64 / Bool]
```

## 7.9 흔한 실수

| 실수 | 증상 | 해결 |
|------|------|------|
| 원자 변수를 일반 변수처럼 읽음 (`x.v` 직접 접근 등) | 레이스 | 반드시 메서드 사용 |
| `atomic` 구조체 복사 | `go vet` 경고, 상태 분리 | 포인터로 전달 |
| 저장한 객체 수정 | 읽기 고루틴과 레이스 | 불변 객체 + 교체 |
| 여러 원자 변수로 불변식 유지 시도 | 일시적 불일치 관측 | Mutex로 묶기 |
| CAS 루프에서 부작용 있는 계산 | 재시도 시 중복 실행 | 루프 안은 순수 계산만 |
| `atomic.Value`에 다른 타입 저장 | 패닉 | `atomic.Pointer[T]` 사용 |
| 과도한 마이크로 최적화 | 가독성 저하 | 측정 후 적용 |

## 요약

- 원자 연산은 **단일 변수**에 대한 분할 불가능한 읽기/수정/쓰기를 제공하며, Go에서는 순차 일관성을 보장한다.
- Go 1.19+의 타입 기반 API(`atomic.Int64`, `Bool`, `Pointer[T]`)를 사용하고 값을 복사하지 않는다.
- CAS 루프는 락 없는 갱신의 기본형이며, 루프 내부는 부작용 없는 계산이어야 한다.
- `atomic.Pointer[T]` + 불변 객체는 읽기 위주 설정/라우팅 데이터를 매우 빠르게 제공한다.
- 여러 값에 걸친 불변식이나 복잡한 임계 구역은 `Mutex`가 정답이다.

## 연습문제

1. **카운터 3종 비교**: `int + Mutex`, `atomic.Int64`, 코어별 샤딩 카운터를 구현해 `RunParallel` 벤치마크로 비교하세요. 거짓 공유 패딩 효과도 측정해 보세요.
2. **핫 리로드 설정**: 파일 변경을 감지(`time.Ticker`로 폴링해도 됨)해 `atomic.Pointer[Config]`를 교체하는 로더를 만들고, 읽기 고루틴 100개가 항상 일관된 설정을 보는지 `-race` 테스트로 검증하세요.
3. **락 없는 스택**: `atomic.Pointer`와 CAS로 Treiber 스택(Push/Pop)을 구현하세요. GC 덕분에 포인터 ABA가 어떻게 완화되는지, 그래도 남는 위험이 무엇인지 주석으로 설명하세요.
4. **셧다운 경쟁 수정**: 7.6절 1)의 `Server`가 종료 중 요청을 놓치는 시나리오를 테스트로 재현하고, `WaitGroup` 또는 Mutex로 수정하세요.

---

[◀ 이전: 6장. sync Once, Pool, Map, Cond](ch06-sync_Once_Pool_Map_Cond.md) | [📖 목차](00-목차.md) | [다음: 8장. context 패키지와 취소 전파 ▶](ch08-context패키지와취소전파.md)
