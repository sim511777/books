# 8장. context 패키지와 취소 전파

[◀ 이전: 7장. 원자적 연산과 sync/atomic](ch07-원자적연산과sync_atomic.md) | [📖 목차](00-목차.md) | [다음: 9장. 파이프라인과 Fan-Out/Fan-In ▶](ch09-파이프라인과FanOut_FanIn.md)

---

## 학습 목표

- `context.Context`가 해결하는 문제(취소, 데드라인, 요청 범위 값)를 설명한다.
- `WithCancel`, `WithTimeout`, `WithDeadline`, `WithCancelCause`, `AfterFunc`, `WithoutCancel`을 상황에 맞게 사용한다.
- 취소 신호가 컨텍스트 트리를 따라 전파되는 내부 동작을 이해한다.
- 고루틴, 채널, `select`, 블로킹 I/O에 취소를 올바르게 연결한다.
- `context.Value`의 올바른 사용 범위와 흔한 안티패턴을 안다.

---

## 8.1 왜 context가 필요한가

고루틴은 값싸게 만들 수 있지만, **스스로 끝내라고 외부에서 강제할 방법**은 언어 차원에서 제공되지 않습니다. 고루틴을 멈추려면 고루틴이 협력해야 합니다. 3장과 4장에서는 `done` 채널로 이 협력을 구현했습니다. 하지만 실무 서버에서는 다음 요구가 한꺼번에 나타납니다.

| 요구 | done 채널만으로 해결할 때의 문제 |
|------|-------------------------------|
| 클라이언트가 연결을 끊으면 하위 작업 모두 중단 | 모든 함수 시그니처에 `done` 채널을 일일이 전달해야 함 |
| 요청 전체에 3초 제한 | 타이머 관리 코드를 곳곳에 반복 |
| 취소 **이유** 전달 (타임아웃인지, 사용자 취소인지) | 별도 채널 필요 |
| 요청 ID, 인증 정보 같은 요청 범위 데이터 | 전역 맵이나 파라미터 폭발 |
| 라이브러리(DB, HTTP)와의 일관된 취소 규약 | 라이브러리마다 다른 방식 |

`context` 패키지는 이를 **표준 인터페이스 하나**로 통일합니다.

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key any) any
}
```

- `Done()`: 취소되면 닫히는 채널. 취소되지 않는 컨텍스트는 `nil`을 돌려줄 수 있다(`nil` 채널은 영원히 블록).
- `Err()`: `Done`이 닫히기 전에는 `nil`, 이후에는 `context.Canceled` 또는 `context.DeadlineExceeded`(혹은 Cause 관련 오류).
- `Deadline()`: 마감 시각이 있으면 `ok == true`.
- `Value()`: 요청 범위 값 조회.

> [!NOTE]
> `Context`는 **읽기 전용**입니다. 컨텍스트를 받은 함수는 스스로 취소할 수 없고, 취소 권한은 `cancel` 함수를 가진 쪽에만 있습니다. 이 비대칭이 설계의 핵심입니다.

---

## 8.2 루트 컨텍스트

```go
ctx := context.Background() // main, init, 테스트, 최상위 요청의 루트
ctx2 := context.TODO()      // 아직 어떤 컨텍스트를 써야 할지 불명확할 때의 자리표시자
```

둘 다 절대 취소되지 않고, 값도 데드라인도 없습니다. 차이는 **의도 표기**뿐입니다. `TODO`는 정적 분석 도구와 리뷰어에게 "여기 나중에 채워야 한다"는 신호입니다.

---

## 8.3 WithCancel: 수동 취소

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func ticker(ctx context.Context, name string) {
	t := time.NewTicker(100 * time.Millisecond)
	defer t.Stop()
	for {
		select {
		case <-ctx.Done():
			fmt.Printf("[%s] 종료: %v\n", name, ctx.Err())
			return
		case <-t.C:
			fmt.Printf("[%s] tick\n", name)
		}
	}
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel() // 반드시 호출: 자원 해제

	done := make(chan struct{})
	go func() {
		defer close(done)
		ticker(ctx, "worker")
	}()

	time.Sleep(350 * time.Millisecond)
	cancel()
	<-done
}
```

```text
[worker] tick
[worker] tick
[worker] tick
[worker] 종료: context canceled
```

### cancel을 반드시 호출해야 하는 이유

`WithCancel`, `WithTimeout`은 부모 컨텍스트에 자식을 **등록**합니다. `cancel`을 호출하지 않으면 부모가 살아 있는 동안 자식 레코드(그리고 타이머)가 해제되지 않아 누수가 됩니다. `go vet`의 `lostcancel` 분석기가 이를 잡아 줍니다. 습관처럼 `defer cancel()`을 쓰세요. `cancel`은 **여러 번 호출해도 안전**(멱등)합니다.

---

## 8.4 WithTimeout과 WithDeadline

```go
func fetch(ctx context.Context, d time.Duration) (string, error) {
	select {
	case <-time.After(d):
		return "응답 도착", nil
	case <-ctx.Done():
		return "", ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()

	if _, err := fetch(ctx, time.Second); err != nil {
		fmt.Println("에러:", err)
		fmt.Println("타임아웃인가?", errors.Is(err, context.DeadlineExceeded))
	}
}
```

```text
에러: context deadline exceeded
타임아웃인가? true
```

- `WithTimeout(parent, d)` ≡ `WithDeadline(parent, time.Now().Add(d))`.
- **부모의 데드라인이 더 빠르면** 자식의 데드라인은 사실상 부모 것을 따릅니다. 자식이 부모보다 오래 살 수는 없습니다.
- `DeadlineExceeded`는 `net.Error`의 `Timeout() == true`를 만족하므로 네트워크 오류 처리에서도 일관되게 다룰 수 있습니다.

### 남은 시간 확인

```go
if dl, ok := ctx.Deadline(); ok {
	remaining := time.Until(dl)
	if remaining < 50*time.Millisecond {
		return errors.New("남은 시간이 너무 적어 시작하지 않음")
	}
}
```

비싼 작업을 시작하기 전에 남은 예산을 확인하면 헛수고를 줄일 수 있습니다.

---

## 8.5 컨텍스트 트리와 취소 전파

컨텍스트는 **불변 트리**입니다. `With...` 함수는 부모를 바꾸지 않고 새 자식을 만듭니다.

```mermaid
flowchart TD
    B["Background"] --> R["WithCancel: 서버 수명"]
    R --> Q1["WithTimeout: 요청 1 (3s)"]
    R --> Q2["WithTimeout: 요청 2 (3s)"]
    Q1 --> D1["WithValue: requestID"]
    D1 --> W1["WithCancel: 하위 작업 A"]
    D1 --> W2["WithCancel: 하위 작업 B"]
```

규칙은 단순합니다.

1. **부모가 취소되면 모든 자손이 취소**된다.
2. **자식이 취소되어도 부모는 영향 없다.**
3. 형제끼리는 서로 영향이 없다.

```go
func main() {
	parent, cancelParent := context.WithCancel(context.Background())
	child, cancelChild := context.WithCancel(parent)
	defer cancelChild()

	cancelParent()
	<-child.Done()
	fmt.Println("child:", child.Err())   // context canceled
	fmt.Println("parent:", parent.Err()) // context canceled
}
```

### 내부 동작 요약

`cancelCtx`는 내부에 `children map[canceler]struct{}`와 뮤텍스, 그리고 지연 생성되는 `done` 채널(atomic.Value)을 갖습니다. `cancel()`은 (1) 오류를 기록하고, (2) `done` 채널을 닫고, (3) 모든 자식의 `cancel`을 재귀 호출하고, (4) 자신을 부모의 `children`에서 제거합니다. 부모가 표준 구현이 아닌 사용자 정의 `Context`라면 `propagateCancel`이 고루틴 하나를 띄워 부모의 `Done()`을 감시합니다. (커스텀 구현이 `afterFuncer`를 구현한 경우 등은 예외.) 그래서 **Context를 직접 구현하는 일은 드뭅니다.**

---

## 8.6 WithCancelCause: 취소 이유 전달 (Go 1.20+)

`ctx.Err()`는 `Canceled`와 `DeadlineExceeded` 둘뿐이라 "왜" 취소됐는지 알기 어렵습니다. `WithCancelCause`는 임의 오류를 이유로 남깁니다.

```go
var ErrQuotaExceeded = errors.New("할당량 초과")

func main() {
	ctx, cancel := context.WithCancelCause(context.Background())

	go func() {
		time.Sleep(100 * time.Millisecond)
		cancel(ErrQuotaExceeded)
	}()

	<-ctx.Done()
	fmt.Println("Err  :", ctx.Err())
	fmt.Println("Cause:", context.Cause(ctx))
	fmt.Println(errors.Is(context.Cause(ctx), ErrQuotaExceeded))
}
```

```text
Err  : context canceled
Cause: 할당량 초과
true
true
```

- `ctx.Err()`는 여전히 `context.Canceled`를 반환하므로 기존 코드와 호환된다.
- `cancel(nil)`이면 Cause는 `context.Canceled`.
- **처음 호출한 cancel의 원인만 기록**된다.

### 타임아웃에 원인 붙이기 (Go 1.21+)

```go
ctx, cancel := context.WithTimeoutCause(
	context.Background(), 2*time.Second,
	errors.New("결제 서비스 응답 지연"),
)
defer cancel()
// ... 타임아웃 후
fmt.Println(context.Cause(ctx)) // 결제 서비스 응답 지연
fmt.Println(ctx.Err())          // context deadline exceeded
```

로그에 `context deadline exceeded`만 찍히는 것보다 어떤 호출 때문인지 알려주는 원인이 장애 분석에 훨씬 유용합니다.

---

## 8.7 AfterFunc: 취소 시 콜백 (Go 1.21+)

`context.AfterFunc(ctx, f)`는 ctx가 끝나면 **별도 고루틴에서 f를 한 번 실행**합니다. 취소를 모르는 오래된 API(예: `sync.Cond`, 소켓 `SetDeadline`)에 취소를 연결할 때 유용합니다.

```go
type Queue struct {
	mu    sync.Mutex
	cond  *sync.Cond
	items []int
}

func NewQueue() *Queue {
	q := &Queue{}
	q.cond = sync.NewCond(&q.mu)
	return q
}

// Pop은 ctx가 취소되면 대기를 중단한다. sync.Cond는 취소를 모르므로 AfterFunc로 깨운다.
func (q *Queue) Pop(ctx context.Context) (int, error) {
	stop := context.AfterFunc(ctx, func() {
		q.mu.Lock()
		defer q.mu.Unlock()
		q.cond.Broadcast()
	})
	defer stop()

	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.items) == 0 {
		if err := ctx.Err(); err != nil {
			return 0, err
		}
		q.cond.Wait()
	}
	v := q.items[0]
	q.items = q.items[1:]
	return v, nil
}
```

`AfterFunc`가 돌려주는 `stop()`은 콜백이 아직 시작되지 않았다면 등록을 해제하고 `true`를 반환합니다. 이미 시작했다면 `false`입니다(끝나기를 기다려 주지는 않습니다).

> [!WARNING]
> `AfterFunc`의 콜백은 별도 고루틴에서 돕니다. 콜백 안에서 공유 상태를 만지면 반드시 동기화하세요. 또한 완료를 기다려야 한다면 `WaitGroup`이나 채널을 직접 쓰세요.

---

## 8.8 WithoutCancel: 취소를 끊고 값만 유지 (Go 1.21+)

요청이 취소돼도 **반드시 끝내야 하는 후처리**(감사 로그 기록, 정리 작업)가 있습니다. 이때 값(추적 ID 등)은 유지하되 취소만 끊고 싶다면 `WithoutCancel`을 씁니다.

```go
func handle(ctx context.Context) {
	defer func() {
		// 요청이 취소돼도 감사 로그는 남긴다. 단, 자체 타임아웃을 건다.
		auditCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 2*time.Second)
		defer cancel()
		writeAudit(auditCtx)
	}()
	// ... 본 작업
}
```

반드시 새 타임아웃을 함께 거세요. 안 그러면 영원히 안 끝나는 작업이 될 수 있습니다.

---

## 8.9 취소를 코드에 연결하는 방법

### (1) select로 채널 연산에 연결

```go
func produce(ctx context.Context, out chan<- int) error {
	for i := 0; ; i++ {
		select {
		case out <- i:
		case <-ctx.Done():
			return ctx.Err()
		}
	}
}
```

**송신과 수신 모두** `ctx.Done()`과 함께 `select`해야 합니다. 한쪽만 걸면 반대쪽에서 영원히 블록할 수 있습니다.

### (2) CPU 바운드 루프에서 주기적 확인

```go
func sum(ctx context.Context, data []int) (int, error) {
	total := 0
	for i, v := range data {
		if i%1024 == 0 { // 매 반복마다 확인하면 비용이 큼
			if err := ctx.Err(); err != nil {
				return 0, err
			}
		}
		total += v
	}
	return total, nil
}
```

`ctx.Err()`는 mutex 한 번을 잡는 정도라 저렴하지만 핫 루프에서는 N회마다 확인하세요.

### (3) 표준 라이브러리 API

| 영역 | 컨텍스트 지원 API |
|------|------------------|
| HTTP 클라이언트 | `http.NewRequestWithContext(ctx, ...)` |
| HTTP 서버 | `r.Context()` (연결 종료/핸들러 반환 시 취소) |
| 데이터베이스 | `db.QueryContext`, `ExecContext`, `BeginTx` |
| 네트워크 | `net.Dialer.DialContext`, `net.Resolver` |
| 명령 실행 | `exec.CommandContext` |
| gRPC | 모든 RPC의 첫 인자 |

```go
func get(ctx context.Context, url string) ([]byte, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return nil, err
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, fmt.Errorf("GET %s: %w", url, err)
	}
	defer resp.Body.Close()
	return io.ReadAll(resp.Body)
}
```

### (4) 컨텍스트를 모르는 블로킹 I/O

`net.Conn.Read` 같은 호출은 `ctx`를 받지 않습니다. `AfterFunc`로 데드라인을 당겨 깨우는 것이 정석입니다.

```go
func readWithCtx(ctx context.Context, conn net.Conn, buf []byte) (int, error) {
	stop := context.AfterFunc(ctx, func() {
		conn.SetReadDeadline(time.Unix(1, 0)) // 과거 시각 → 즉시 깨어남
	})
	defer stop()

	n, err := conn.Read(buf)
	if ctxErr := ctx.Err(); ctxErr != nil {
		return n, ctxErr
	}
	return n, err
}
```

---

## 8.10 context.Value: 요청 범위 데이터

```go
type ctxKey int // 외부 패키지와 충돌하지 않도록 비공개 타입 사용

const requestIDKey ctxKey = iota

func WithRequestID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey, id)
}

func RequestID(ctx context.Context) (string, bool) {
	id, ok := ctx.Value(requestIDKey).(string)
	return id, ok
}
```

### 써도 되는 것 / 쓰면 안 되는 것

| 적합 | 부적합 |
|------|--------|
| 요청/추적 ID, trace span | DB 핸들, 로거, 설정 같은 **의존성** |
| 인증된 주체(principal) | 함수의 선택적 파라미터 |
| 로케일 등 요청 메타데이터 | 비즈니스 로직에 필수적인 입력 |

원칙: **"이 값이 없어도 함수가 올바르게 동작해야 하는가?"** 아니라면 명시적 인자로 받으세요. `Value`는 타입 안전성이 없고 조회가 부모 체인을 선형 탐색하므로 깊은 체인에서는 느립니다. 문자열 같은 내장 타입을 키로 쓰면 `go vet`/`staticcheck`가 경고합니다.

---

## 8.11 설계 규칙 (Go 공식 가이드 요약)

1. **ctx는 함수의 첫 번째 인자**, 이름은 `ctx`.
2. **구조체에 저장하지 않는다.** 요청 수명과 구조체 수명이 달라 혼란을 낳는다. (예외: 요청 자체를 표현하는 `http.Request` 같은 타입)
3. **nil을 전달하지 않는다.** 불확실하면 `context.TODO()`.
4. `cancel`은 `defer`로 항상 호출한다.
5. 취소 가능한 함수는 `ctx.Err()`를 **래핑해서 반환**한다 (`fmt.Errorf("...: %w", err)`), 호출자가 `errors.Is`로 판단할 수 있게.
6. 컨텍스트를 받고도 무시하는 함수는 버그다.

```go
// 나쁜 예: 구조체에 ctx 저장
type Service struct{ ctx context.Context }

// 좋은 예: 메서드마다 받기
func (s *Service) Do(ctx context.Context) error { /* ... */ return nil }
```

---

## 8.12 흔한 함정

### 함정 1: cancel 누락

```go
func bad(parent context.Context) {
	ctx, _ := context.WithTimeout(parent, time.Second) // vet: lostcancel
	_ = ctx
}
```

### 함정 2: 루프 안의 defer cancel

```go
for _, u := range urls {
	ctx, cancel := context.WithTimeout(parent, time.Second)
	defer cancel() // 함수 종료까지 쌓임!
	fetch(ctx, u)
}
```

해결: 반복 본문을 함수로 분리하거나 반복마다 `cancel()`을 직접 호출합니다.

```go
for _, u := range urls {
	func() {
		ctx, cancel := context.WithTimeout(parent, time.Second)
		defer cancel()
		fetch(ctx, u)
	}()
}
```

### 함정 3: 취소된 컨텍스트로 후처리

요청 ctx가 취소된 뒤 그 ctx로 DB 롤백이나 로그 기록을 시도하면 즉시 실패합니다. 8.8의 `WithoutCancel` + 새 타임아웃을 쓰세요.

### 함정 4: time.After를 루프에서 사용

Go 1.23 이전에는 `time.After`가 만든 타이머가 만료 전까지 GC되지 않았습니다. 1.23부터는 개선되었지만, 루프에서는 `time.NewTimer` + `Reset`이나 `context.WithTimeout`이 여전히 의도가 분명합니다.

### 함정 5: Done 채널을 닫힌 뒤에도 폴링

`select`에 `default`를 넣고 바쁜 루프로 `ctx.Done()`을 확인하면 CPU를 태웁니다. 블로킹 `select`를 쓰세요.

### 함정 6: 취소 ≠ 즉시 중단

취소는 **요청**입니다. 협력하지 않는 고루틴은 계속 돕니다. 반환을 보장하려면 `WaitGroup`/채널로 종료를 **기다려야** 합니다.

---

## 8.13 종합 예제: 계층적 타임아웃과 부분 실패

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"math/rand/v2"
	"sync"
	"time"
)

type Result struct {
	Source string
	Value  int
	Err    error
}

func query(ctx context.Context, src string) Result {
	delay := time.Duration(rand.IntN(400)) * time.Millisecond
	select {
	case <-time.After(delay):
		return Result{Source: src, Value: int(delay / time.Millisecond)}
	case <-ctx.Done():
		return Result{Source: src, Err: context.Cause(ctx)}
	}
}

func main() {
	// 전체 요청 예산 300ms
	ctx, cancel := context.WithTimeoutCause(context.Background(),
		300*time.Millisecond, errors.New("전체 예산 초과"))
	defer cancel()

	sources := []string{"cache", "db", "search", "recommend"}
	results := make([]Result, len(sources))

	var wg sync.WaitGroup
	for i, s := range sources {
		wg.Add(1)
		go func() {
			defer wg.Done()
			// 각 소스는 최대 250ms (부모 예산이 더 짧으면 그쪽을 따름)
			sctx, scancel := context.WithTimeout(ctx, 250*time.Millisecond)
			defer scancel()
			results[i] = query(sctx, s)
		}()
	}
	wg.Wait()

	for _, r := range results {
		if r.Err != nil {
			fmt.Printf("%-10s 실패: %v\n", r.Source, r.Err)
			continue
		}
		fmt.Printf("%-10s 성공: %dms\n", r.Source, r.Value)
	}
}
```

```text
cache      성공: 42ms
db         성공: 187ms
search     실패: context deadline exceeded
recommend  성공: 260ms
```

(실행마다 결과가 다릅니다. 각 고루틴이 서로 다른 인덱스 `results[i]`에만 쓰므로 레이스가 없습니다. Go 1.22부터 루프 변수가 반복마다 새로 만들어져 `i, s` 캡처가 안전합니다.)

---

## 8.14 테스트에서의 컨텍스트

```go
func TestFetchTimeout(t *testing.T) {
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()

	start := time.Now()
	_, err := slowOp(ctx)
	if !errors.Is(err, context.DeadlineExceeded) {
		t.Fatalf("DeadlineExceeded 기대, 실제 %v", err)
	}
	if elapsed := time.Since(start); elapsed > 200*time.Millisecond {
		t.Fatalf("취소 반응이 너무 느림: %v", elapsed)
	}
}
```

Go 1.24부터 `t.Context()`가 제공되어 테스트 종료 시 자동 취소되는 컨텍스트를 바로 쓸 수 있습니다.

```go
func TestWorker(t *testing.T) {
	ctx := t.Context() // 테스트 정리 직전에 취소됨 (Go 1.24+)
	go worker(ctx)
}
```

---

## 요약

- `Context`는 취소·데드라인·요청 범위 값을 전달하는 표준 인터페이스이며, 취소 권한은 `cancel` 함수를 쥔 쪽에만 있다.
- 취소는 트리를 따라 **부모→자손**으로만 전파된다.
- `WithCancelCause`/`WithTimeoutCause`로 이유를 남기고 `context.Cause`로 읽는다.
- `AfterFunc`와 `WithoutCancel`은 레거시 API 연동과 후처리에 유용하다.
- `cancel`은 항상 `defer`로 호출하고, ctx는 첫 인자로 전달하며 구조체에 저장하지 않는다.
- 취소는 협력적이다. 종료를 보장하려면 기다려야 한다.

## 연습문제

1. `WithTimeout`으로 3개의 HTTP 서버(`httptest.Server`)에 동시에 요청하고, **가장 먼저 성공한 응답**만 사용한 뒤 나머지를 취소하는 `firstResponse(ctx, urls)`를 작성하세요.
2. `WithCancelCause`를 이용해, 하위 작업 중 하나가 `ErrFatal`로 실패하면 나머지를 모두 취소하고 호출자가 `context.Cause`로 원인을 확인하도록 구현하세요.
3. `bufio.Scanner`로 `net.Conn`을 읽는 루프가 ctx 취소에 반응하도록 `AfterFunc`를 이용해 수정하세요.
4. 다음 코드의 문제점 3가지를 찾아 고치세요: 구조체에 ctx 저장, 루프 속 `defer cancel()`, `context.WithValue`에 `string` 키 사용.

---

[◀ 이전: 7장. 원자적 연산과 sync/atomic](ch07-원자적연산과sync_atomic.md) | [📖 목차](00-목차.md) | [다음: 9장. 파이프라인과 Fan-Out/Fan-In ▶](ch09-파이프라인과FanOut_FanIn.md)
