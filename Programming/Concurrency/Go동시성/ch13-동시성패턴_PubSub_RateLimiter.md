# 13장. 동시성 패턴: Pub/Sub와 Rate Limiter

[◀ 이전: 12장 고루틴 누수와 데이터 레이스 방지](ch12-고루틴누수와데이터레이스방지.md) | [📖 목차](00-목차.md) | [다음: 14장 Go 메모리 모델과 happens-before ▶](ch14-Go메모리모델과happens-before.md)

---

## 학습 목표

- 타입 안전한 제네릭 Pub/Sub 브로커를 구현하고 느린 구독자 정책을 설계한다.
- `golang.org/x/time/rate`로 토큰 버킷 레이트 리미터를 사용하고 직접 구현의 원리를 이해한다.
- `singleflight`로 중복 호출을 합치고, 캐시 스탬피드를 방지한다.
- 서킷 브레이커, 재시도(백오프+지터), 브로드캐스트 등 보조 패턴을 익힌다.

---

## 13.1 Pub/Sub 브로커

### 13.1.1 설계 질문

| 질문 | 선택지 |
|------|--------|
| 느린 구독자는? | 블로킹 / 드롭 / 가장 오래된 것 폐기 / 구독 해제 |
| 전달 보장? | at-most-once(인메모리 기본) |
| 순서? | 토픽·구독자별 FIFO |
| 종료? | `Close()`가 모든 구독 채널을 닫음 |
| 동시성 | 구독/해제/발행이 동시에 호출됨 |

```mermaid
flowchart LR
    P1[Publisher A] --> B((Broker))
    P2[Publisher B] --> B
    B -->|topic: orders| S1[Sub 1]
    B -->|topic: orders| S2[Sub 2]
    B -->|topic: logs| S3[Sub 3]
```

### 13.1.2 제네릭 브로커 구현

```go
package pubsub

import (
	"sync"
)

type Broker[T any] struct {
	mu     sync.RWMutex
	subs   map[string]map[*Subscription[T]]struct{}
	closed bool
}

type Subscription[T any] struct {
	C       <-chan T
	ch      chan T
	topic   string
	broker  *Broker[T]
	once    sync.Once
	dropped atomicCounter
}

func New[T any]() *Broker[T] {
	return &Broker[T]{subs: make(map[string]map[*Subscription[T]]struct{})}
}

// Subscribe는 버퍼 크기 buf인 구독을 만든다.
func (b *Broker[T]) Subscribe(topic string, buf int) *Subscription[T] {
	ch := make(chan T, buf)
	s := &Subscription[T]{C: ch, ch: ch, topic: topic, broker: b}

	b.mu.Lock()
	defer b.mu.Unlock()
	if b.closed {
		close(ch)
		return s
	}
	if b.subs[topic] == nil {
		b.subs[topic] = make(map[*Subscription[T]]struct{})
	}
	b.subs[topic][s] = struct{}{}
	return s
}

// Publish는 논블로킹이다. 가득 찬 구독자는 메시지를 드롭하고 카운트한다.
func (b *Broker[T]) Publish(topic string, msg T) (delivered, dropped int) {
	b.mu.RLock()
	defer b.mu.RUnlock()
	if b.closed {
		return 0, 0
	}
	for s := range b.subs[topic] {
		select {
		case s.ch <- msg:
			delivered++
		default:
			s.dropped.Inc()
			dropped++
		}
	}
	return
}

// Unsubscribe는 멱등이다.
func (s *Subscription[T]) Unsubscribe() {
	s.once.Do(func() {
		b := s.broker
		b.mu.Lock()
		defer b.mu.Unlock()
		if set := b.subs[s.topic]; set != nil {
			delete(set, s)
			if len(set) == 0 {
				delete(b.subs, s.topic)
			}
		}
		close(s.ch) // 맵에서 제거된 뒤 닫으므로 Publish와 경합하지 않음
	})
}

func (b *Broker[T]) Close() {
	b.mu.Lock()
	defer b.mu.Unlock()
	if b.closed {
		return
	}
	b.closed = true
	for _, set := range b.subs {
		for s := range set {
			s.once.Do(func() { close(s.ch) })
		}
	}
	b.subs = nil
}
```

`atomicCounter`는 `atomic.Int64`를 감싼 간단한 타입입니다.

```go
type atomicCounter struct{ n atomic.Int64 }

func (c *atomicCounter) Inc()       { c.n.Add(1) }
func (c *atomicCounter) Load() int64 { return c.n.Load() }
```

> [!IMPORTANT]
> `Publish`는 읽기 락을 쥔 채 `close`가 일어나지 않도록 `Unsubscribe`가 **쓰기 락** 을 얻은 뒤 `close`합니다. "닫힌 채널로 송신하면 panic" 문제를 락으로 직렬화해 해결한 핵심입니다.

### 13.1.3 사용 예

```go
func main() {
	b := pubsub.New[string]()
	defer b.Close()

	var wg sync.WaitGroup
	for i := 1; i <= 2; i++ {
		sub := b.Subscribe("orders", 8)
		wg.Add(1)
		go func() {
			defer wg.Done()
			for m := range sub.C {
				fmt.Printf("sub%d got %s\n", i, m)
			}
		}()
	}

	for _, m := range []string{"o-1", "o-2", "o-3"} {
		b.Publish("orders", m)
	}
	time.Sleep(50 * time.Millisecond)
	b.Close()
	wg.Wait()
}
```

```text
sub1 got o-1
sub2 got o-1
sub1 got o-2
sub2 got o-2
sub1 got o-3
sub2 got o-3
```

### 13.1.4 느린 구독자 정책 비교

| 정책 | 구현 | 장점 | 단점 |
|------|------|------|------|
| 블로킹 | `s.ch <- msg` | 손실 없음 | 한 구독자가 전체 정지 |
| 드롭(최신) | `select default` | 발행자 보호 | 메시지 손실 |
| 드롭(오래된 것) | 가득 차면 하나 꺼내고 삽입 | 최신 상태 유지 | 구현 복잡 |
| 타임아웃 | `select` + `time.After` | 절충 | 발행 지연 |
| 구독 해제 | 가득 차면 강제 close | 자원 보호 | 구독자 재가입 필요 |

---

## 13.2 레이트 리미팅

### 13.2.1 알고리즘 개요

| 알고리즘 | 특징 |
|----------|------|
| 고정 윈도 | 단순, 경계에서 2배 버스트 |
| 슬라이딩 윈도 | 정확, 메모리 사용 증가 |
| **토큰 버킷** | 평균 속도 + 버스트 허용, 가장 널리 사용 |
| 리키 버킷 | 출력 속도 일정(평탄화) |
| 동시성 제한 | 속도가 아닌 동시 실행 수 제한(세마포어, 10장) |

토큰 버킷: 초당 `r`개 토큰이 채워지고, 버킷 용량은 `b`. 요청은 토큰 1개를 소비합니다.

### 13.2.2 `x/time/rate` 사용

```bash
go get golang.org/x/time/rate
```

```go
import "golang.org/x/time/rate"

lim := rate.NewLimiter(rate.Limit(5), 10) // 초당 5개, 버스트 10
```

세 가지 사용 방식:

```go
// 1) Allow: 즉시 판단 (서버 보호용, 429 반환)
if !lim.Allow() {
	http.Error(w, "too many requests", http.StatusTooManyRequests)
	return
}

// 2) Wait: 토큰이 생길 때까지 대기 (클라이언트 측 스로틀링)
if err := lim.Wait(ctx); err != nil {
	return err // ctx 취소 또는 대기 시간이 데드라인 초과 예상
}

// 3) Reserve: 대기 시간을 알아내고 직접 결정
r := lim.Reserve()
if d := r.Delay(); d > 2*time.Second {
	r.Cancel() // 토큰 반환
	return errBusy
} else {
	time.Sleep(d)
}
```

### 13.2.3 클라이언트별(IP별) 리미터

```go
type visitor struct {
	lim  *rate.Limiter
	seen time.Time
}

type IPLimiter struct {
	mu  sync.Mutex
	m   map[string]*visitor
	r   rate.Limit
	b   int
}

func NewIPLimiter(r rate.Limit, b int) *IPLimiter {
	return &IPLimiter{m: map[string]*visitor{}, r: r, b: b}
}

func (l *IPLimiter) Get(ip string) *rate.Limiter {
	l.mu.Lock()
	defer l.mu.Unlock()
	v, ok := l.m[ip]
	if !ok {
		v = &visitor{lim: rate.NewLimiter(l.r, l.b)}
		l.m[ip] = v
	}
	v.seen = time.Now()
	return v.lim
}

// 오래된 항목 제거 (메모리 누수 방지)
func (l *IPLimiter) Janitor(ctx context.Context, ttl time.Duration) {
	t := time.NewTicker(ttl / 2)
	defer t.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case now := <-t.C:
			l.mu.Lock()
			for ip, v := range l.m {
				if now.Sub(v.seen) > ttl {
					delete(l.m, ip)
				}
			}
			l.mu.Unlock()
		}
	}
}

func (l *IPLimiter) Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		ip, _, _ := net.SplitHostPort(r.RemoteAddr)
		if !l.Get(ip).Allow() {
			w.Header().Set("Retry-After", "1")
			http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
			return
		}
		next.ServeHTTP(w, r)
	})
}
```

> [!WARNING]
> 리버스 프록시 뒤에서는 `RemoteAddr`이 프록시 IP입니다. `X-Forwarded-For`는 **신뢰 가능한 프록시에서만** 읽으세요. 조작 가능한 헤더를 그대로 키로 쓰면 우회됩니다.

### 13.2.4 직접 구현으로 원리 이해

```go
type TokenBucket struct {
	mu       sync.Mutex
	capacity float64
	tokens   float64
	rate     float64 // 초당 충전량
	last     time.Time
}

func NewTokenBucket(rate float64, capacity int) *TokenBucket {
	return &TokenBucket{capacity: float64(capacity), tokens: float64(capacity), rate: rate, last: time.Now()}
}

func (tb *TokenBucket) Allow() bool {
	tb.mu.Lock()
	defer tb.mu.Unlock()
	now := time.Now()
	tb.tokens = min(tb.capacity, tb.tokens+now.Sub(tb.last).Seconds()*tb.rate)
	tb.last = now
	if tb.tokens >= 1 {
		tb.tokens--
		return true
	}
	return false
}
```

타이머 고루틴으로 충전하지 않고 **요청 시점에 지연 계산(lazy refill)** 하는 것이 포인트입니다. 고루틴 누수도 없고 정확합니다. (`min`은 Go 1.21+ 내장 함수.)

### 13.2.5 분산 환경

인스턴스별 로컬 리미터는 전체 속도를 `N × r`로 만듭니다. 전역 제한이 필요하면 Redis(Lua 스크립트, `INCR`+`EXPIRE`, GCRA)나 API 게이트웨이를 사용하고, 로컬 리미터는 1차 방어선으로 둡니다.

---

## 13.3 singleflight: 중복 호출 합치기

같은 키에 대한 동시 호출을 **하나만 실행** 하고 결과를 공유합니다. 캐시 만료 직후 DB로 몰리는 **캐시 스탬피드** 를 막습니다.

```bash
go get golang.org/x/sync/singleflight
```

```go
var group singleflight.Group

func GetUser(ctx context.Context, id string) (*User, error) {
	if u, ok := cache.Get(id); ok {
		return u, nil
	}
	v, err, shared := group.Do(id, func() (any, error) {
		u, err := db.QueryUser(ctx, id) // 동시 100개 호출 → 1번만 실행
		if err == nil {
			cache.Set(id, u)
		}
		return u, err
	})
	_ = shared // 결과가 여러 호출자에게 공유되었는가
	if err != nil {
		return nil, err
	}
	return v.(*User), nil
}
```

```text
requests=100 db_calls=1 shared=true
```

주의점:

| 이슈 | 설명 |
|------|------|
| 컨텍스트 | 첫 호출자의 `ctx`가 취소되면 모두 실패. 분리된 컨텍스트(`context.WithoutCancel`) 고려 |
| 공유 결과 | 반환값을 **수정하지 말 것**(레이스). 필요하면 복사 |
| 에러 | 에러도 공유됨 → 일시적 오류가 대기자 전원에게 전파 |
| `DoChan` | 채널 반환형. `select`로 개별 타임아웃 가능 |
| `Forget(key)` | 느린 호출을 기다리지 않고 다음 호출이 새로 시작되게 함 |

```go
ch := group.DoChan(id, load)
select {
case res := <-ch:
	return res.Val, res.Err
case <-ctx.Done():
	return nil, ctx.Err() // 내 대기만 포기, 실제 작업은 계속
}
```

---

## 13.4 재시도: 지수 백오프 + 지터

```go
func Retry(ctx context.Context, attempts int, base time.Duration, fn func(context.Context) error) error {
	var err error
	for i := range attempts {
		if err = fn(ctx); err == nil {
			return nil
		}
		if !isRetryable(err) {
			return err
		}
		backoff := base << i                                // 100ms, 200ms, 400ms ...
		backoff = min(backoff, 10*time.Second)
		sleep := time.Duration(rand.Int64N(int64(backoff))) // full jitter
		t := time.NewTimer(sleep)
		select {
		case <-ctx.Done():
			t.Stop()
			return ctx.Err()
		case <-t.C:
		}
	}
	return fmt.Errorf("after %d attempts: %w", attempts, err)
}
```

(`rand`는 `math/rand/v2`.) **지터가 없으면** 모든 클라이언트가 같은 순간 재시도하는 thundering herd가 생깁니다. 멱등하지 않은 요청은 재시도하지 마세요.

---

## 13.5 서킷 브레이커

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: 연속 실패 >= 임계치
    Open --> HalfOpen: 쿨다운 경과
    HalfOpen --> Closed: 시험 호출 성공
    HalfOpen --> Open: 시험 호출 실패
```

```go
type Breaker struct {
	mu        sync.Mutex
	failures  int
	threshold int
	openUntil time.Time
	cooldown  time.Duration
}

var ErrOpen = errors.New("circuit open")

func (b *Breaker) Do(fn func() error) error {
	b.mu.Lock()
	if time.Now().Before(b.openUntil) {
		b.mu.Unlock()
		return ErrOpen
	}
	b.mu.Unlock()

	err := fn()

	b.mu.Lock()
	defer b.mu.Unlock()
	if err != nil {
		b.failures++
		if b.failures >= b.threshold {
			b.openUntil = time.Now().Add(b.cooldown) // Open
			b.failures = 0
		}
		return err
	}
	b.failures = 0
	return nil
}
```

이 단순 구현은 Half-Open에서 여러 요청이 동시에 통과할 수 있습니다. 운영에서는 `sony/gobreaker` 같은 검증된 라이브러리를 권장합니다.

---

## 13.6 브로드캐스트와 `sync.Cond` 대안

"설정이 바뀌었다" 같은 이벤트를 모두에게 알리는 가장 간단한 방법은 **채널 close** 입니다.

```go
type Notifier struct {
	mu sync.Mutex
	ch chan struct{}
}

func NewNotifier() *Notifier { return &Notifier{ch: make(chan struct{})} }

// Wait는 다음 Broadcast 때 닫힐 채널을 반환
func (n *Notifier) Wait() <-chan struct{} {
	n.mu.Lock()
	defer n.mu.Unlock()
	return n.ch
}

func (n *Notifier) Broadcast() {
	n.mu.Lock()
	defer n.mu.Unlock()
	close(n.ch)
	n.ch = make(chan struct{}) // 다음 라운드용
}
```

`select`와 함께 쓸 수 있어 `ctx.Done()`와 결합 가능하다는 점이 `sync.Cond`보다 유리합니다.

---

## 13.7 패턴 선택 가이드

| 상황 | 패턴 |
|------|------|
| 이벤트를 여러 소비자에게 | Pub/Sub 브로커 |
| 외부 API 호출 속도 제한 | `rate.Limiter.Wait` |
| 서버 보호, 429 반환 | `rate.Limiter.Allow` + IP별 맵 |
| 동일 키 동시 조회 | `singleflight` |
| 일시적 장애 | 재시도 + 지터 |
| 지속 장애 | 서킷 브레이커 |
| 상태 변경 알림 | 채널 close 브로드캐스트 |

---

## 요약

- Pub/Sub 브로커의 핵심은 락으로 보호된 구독 맵, 느린 구독자 정책(드롭/타임아웃), `close` 소유권의 명확화이다.
- 토큰 버킷은 평균 속도와 버스트를 동시에 제어하며, `x/time/rate`의 `Allow/Wait/Reserve`를 목적에 맞게 고른다.
- IP별 리미터는 만료 정리와 신뢰 가능한 클라이언트 식별이 필수다.
- `singleflight`는 캐시 스탬피드를 막지만 컨텍스트 취소와 결과 공유에 주의한다.
- 재시도는 백오프+지터, 지속 장애에는 서킷 브레이커를 사용한다.

## 연습문제

1. 13.1의 브로커에 "가장 오래된 메시지 폐기" 정책을 옵션으로 추가하고, 구독자 100개·발행 100만 건 벤치마크를 `go test -bench -race`로 실행하세요.
2. `IPLimiter`를 `httptest`로 테스트하세요. 같은 IP로 20번 연속 요청 시 몇 개가 200/429인지 검증하고, `synctest`로 시간 경과 후 토큰 충전을 확인하세요.
3. `singleflight`를 적용한 캐시 로더를 작성하고, 100개 고루틴 동시 호출 시 DB 호출이 1회인지 카운터로 검증하세요. 첫 호출자가 취소될 때의 문제를 재현하고 해결하세요.
4. 13.5의 서킷 브레이커를 Half-Open 상태에서 **시험 호출 1개만 허용** 하도록 개선하세요.

---

[◀ 이전: 12장 고루틴 누수와 데이터 레이스 방지](ch12-고루틴누수와데이터레이스방지.md) | [📖 목차](00-목차.md) | [다음: 14장 Go 메모리 모델과 happens-before ▶](ch14-Go메모리모델과happens-before.md)
