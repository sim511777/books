# 11장. errgroup과 구조적 동시성

[◀ 이전: 10장. 워커 풀과 세마포어 패턴](ch10-워커풀과세마포어패턴.md) | [📖 목차](00-목차.md) | [다음: 12장. 고루틴 누수와 데이터 레이스 방지 ▶](ch12-고루틴누수와데이터레이스방지.md)

---

## 학습 목표

- `sync.WaitGroup`의 한계와 `errgroup`이 해결하는 문제를 설명한다.
- `errgroup.Group`, `errgroup.WithContext`, `SetLimit`, `TryGo`를 사용한다.
- **구조적 동시성**의 원칙(고루틴 수명이 함수 범위 안에 갇힌다)을 이해하고 코드에 적용한다.
- 에러 수집 전략(첫 에러 vs 모든 에러)과 결과 수집 패턴을 구현한다.
- errgroup의 함정(루프 변수, 부모 ctx, 패닉, Wait 후 재사용)을 피한다.

---

## 11.1 WaitGroup의 한계

5장에서 본 `WaitGroup`은 "모든 고루틴이 끝나길 기다리기"만 해 줍니다. 실무에서는 곧 이런 요구가 붙습니다.

1. 고루틴이 **에러**를 반환하면 호출자에게 전달하고 싶다.
2. 한 작업이 실패하면 **나머지를 취소**하고 싶다.
3. 동시에 실행되는 수를 **제한**하고 싶다.

`WaitGroup`으로 구현하면 에러 슬라이스 + 뮤텍스 + `sync.Once` + `cancel`을 매번 손으로 엮어야 합니다.

```go
// WaitGroup으로 직접 구현: 장황하고 실수하기 쉽다
var (
	wg      sync.WaitGroup
	once    sync.Once
	firstErr error
)
ctx, cancel := context.WithCancel(ctx)
defer cancel()
for _, u := range urls {
	wg.Add(1)
	go func() {
		defer wg.Done()
		if err := fetch(ctx, u); err != nil {
			once.Do(func() { firstErr = err; cancel() })
		}
	}()
}
wg.Wait()
return firstErr
```

`golang.org/x/sync/errgroup`은 정확히 이 패턴을 표준화한 것입니다.

```bash
go get golang.org/x/sync/errgroup
```

---

## 11.2 errgroup 기본

```go
package main

import (
	"context"
	"fmt"
	"net/http"

	"golang.org/x/sync/errgroup"
)

func main() {
	var g errgroup.Group

	urls := []string{"https://go.dev", "https://example.com", "https://invalid.invalid"}
	for _, u := range urls {
		g.Go(func() error {
			resp, err := http.Get(u)
			if err != nil {
				return fmt.Errorf("%s: %w", u, err)
			}
			resp.Body.Close()
			fmt.Println("OK", u, resp.StatusCode)
			return nil
		})
	}

	if err := g.Wait(); err != nil {
		fmt.Println("에러:", err)
	}
}
```

```text
OK https://go.dev 200
OK https://example.com 200
에러: https://invalid.invalid: Get "https://invalid.invalid": dial tcp: lookup invalid.invalid: no such host
```

동작 규칙:

- `g.Go(f)`는 새 고루틴에서 `f`를 실행한다.
- `g.Wait()`는 **모든 고루틴이 끝날 때까지** 기다린 뒤 **처음으로 반환된 non-nil 에러**를 돌려준다. (이후 에러는 버려진다.)
- 제로값 `Group`은 바로 쓸 수 있다.
- Go 1.22+에서는 루프 변수 `u`를 반복마다 새로 만들어 위 코드가 안전하다. (이전 버전은 `u := u` 필요)

---

## 11.3 WithContext: 첫 에러 시 나머지 취소

```go
func fetchAll(ctx context.Context, urls []string) error {
	g, ctx := errgroup.WithContext(ctx)

	for _, u := range urls {
		g.Go(func() error {
			req, err := http.NewRequestWithContext(ctx, http.MethodGet, u, nil)
			if err != nil {
				return err
			}
			resp, err := http.DefaultClient.Do(req)
			if err != nil {
				return fmt.Errorf("%s: %w", u, err)
			}
			defer resp.Body.Close()
			if resp.StatusCode >= 500 {
				return fmt.Errorf("%s: 서버 오류 %d", u, resp.StatusCode)
			}
			return nil
		})
	}
	return g.Wait()
}
```

`WithContext`가 돌려주는 `ctx`는 다음 중 **먼저 일어나는 시점**에 취소됩니다.

1. `g.Go`로 실행한 함수가 **처음으로 non-nil 에러**를 반환할 때
2. `g.Wait()`가 반환할 때 (Wait는 항상 내부 cancel을 호출한다)
3. 부모 ctx가 취소될 때

```mermaid
sequenceDiagram
    participant M as main
    participant G as errgroup
    participant A as 작업 A
    participant B as 작업 B
    M->>G: WithContext(parent)
    M->>G: Go(A), Go(B)
    A-->>G: error 반환
    G->>G: cancel(ctx) + 첫 에러 기록
    G-->>B: ctx.Done() 닫힘
    B-->>G: ctx.Err() 로 반환
    M->>G: Wait()
    G-->>M: A의 에러 (첫 에러)
```

> [!IMPORTANT]
> 작업 B는 **ctx를 확인해야만** 중단됩니다. errgroup이 고루틴을 강제 종료하지는 않습니다. 또한 B가 취소 때문에 반환한 `context.Canceled`는 첫 에러가 아니므로 `Wait`의 결과에 영향을 주지 않습니다(A가 먼저였으니까요).

### 흔한 실수: 그룹 ctx 대신 부모 ctx 사용

```go
g, gctx := errgroup.WithContext(ctx)
g.Go(func() error {
	return doWork(ctx) // 버그! gctx를 써야 형제의 실패로 취소됨
})
```

변수 섀도잉(`g, ctx := ...`)으로 이름을 같게 두면 이 실수를 예방할 수 있습니다.

---

## 11.4 SetLimit: 동시성 제한 내장

10장에서 세마포어를 직접 만들었다면, errgroup은 한 줄입니다 (`x/sync` v0.0.0-2022 이후).

```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(8) // 동시에 최대 8개

for _, id := range ids { // ids가 100만 개여도 안전
	g.Go(func() error { // 한도에 도달하면 Go 호출 자체가 블록됨
		return process(ctx, id)
	})
}
return g.Wait()
```

- `SetLimit(n)`: n < 0이면 무제한, **0이면 어떤 작업도 시작할 수 없다**(`Go`가 영원히 블록).
- **`g.Go`가 빈 슬롯을 기다리며 블록**하므로 생산 루프에 자연스러운 배압이 생깁니다. 반면 고루틴은 최대 n개만 존재합니다.
- 활성 고루틴이 있는 동안 `SetLimit`을 변경하면 패닉이 납니다.

### TryGo: 논블로킹 제출

```go
if !g.TryGo(func() error { return process(ctx, id) }) {
	// 한도 초과: 건너뛰거나, 큐에 넣거나, 거절
	return ErrBusy
}
```

---

## 11.5 구조적 동시성(Structured Concurrency)

구조적 동시성이란 **동시 작업의 수명이 코드 블록(함수)의 범위와 일치**해야 한다는 원칙입니다. 순차 코드의 `if`/`for`/함수가 "들어가면 반드시 나온다"는 구조를 갖는 것과 같은 이치입니다.

```mermaid
flowchart TD
    subgraph 비구조적
    F1["함수 f()"] -->|go| X1["고루틴 (f가 끝나도 계속 실행)"]
    F1 --> R1["f 반환"]
    end
    subgraph 구조적
    F2["함수 f()"] --> S["g.Go x N"]
    S --> W["g.Wait()"]
    W --> R2["f 반환 (모든 자식 종료 보장)"]
    end
```

### 원칙

| 원칙 | 의미 | errgroup에서의 구현 |
|------|------|--------------------|
| 함수가 반환하면 그 안에서 시작한 고루틴은 모두 끝나 있다 | 누수 없음, 호출자가 수명을 추론 가능 | `defer`/끝부분 `g.Wait()` |
| 에러는 호출자에게 전파된다 | 고루틴 안에서 삼켜지지 않음 | `Wait()`의 반환값 |
| 취소는 부모에서 자식으로 전파된다 | 한 곳의 실패가 형제를 중단 | `WithContext` |
| 동시성 수준을 호출부에서 통제한다 | 폭주 방지 | `SetLimit` |

Go 언어는 `go` 문을 자유롭게 허용하므로 구조는 **관례와 라이브러리**로 만듭니다. "fire-and-forget" 고루틴(`go doSomething()`만 하고 잊는 것)은 구조를 깨는 신호입니다.

### 구조를 깨는 코드 vs 지키는 코드

```go
// 비구조적: 핸들러가 반환된 후에도 고루틴이 요청 ctx를 사용 → 취소됨/누수/에러 소실
func handler(w http.ResponseWriter, r *http.Request) {
	go sendEmail(r.Context(), user) // 요청이 끝나면 ctx 취소로 실패
	w.WriteHeader(http.StatusAccepted)
}

// 구조적: 요청 범위 안에서 완료
func handler(w http.ResponseWriter, r *http.Request) {
	g, ctx := errgroup.WithContext(r.Context())
	var profile Profile
	var orders []Order
	g.Go(func() (err error) { profile, err = loadProfile(ctx, id); return })
	g.Go(func() (err error) { orders, err = loadOrders(ctx, id); return })
	if err := g.Wait(); err != nil {
		http.Error(w, err.Error(), http.StatusBadGateway)
		return
	}
	json.NewEncoder(w).Encode(Page{profile, orders})
}
```

정말 요청과 무관한 백그라운드 작업이 필요하면, **수명이 서버와 같은 별도의 그룹**(예: 애플리케이션 전체 `errgroup`)에 넘기고 종료 시 `Wait`하도록 하세요.

---

## 11.6 결과 수집 패턴

errgroup은 반환값을 직접 모아 주지 않습니다. 레이스 없이 모으는 세 가지 방법입니다.

### (a) 인덱스별 슬롯 (가장 단순, 추천)

```go
func fetchAll(ctx context.Context, urls []string) ([]string, error) {
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(5)
	bodies := make([]string, len(urls)) // 각 고루틴이 서로 다른 인덱스에만 씀 → 레이스 없음

	for i, u := range urls {
		g.Go(func() error {
			b, err := get(ctx, u)
			if err != nil {
				return err
			}
			bodies[i] = string(b)
			return nil
		})
	}
	if err := g.Wait(); err != nil {
		return nil, err
	}
	return bodies, nil // Wait 이후에는 happens-before 보장
}
```

`Wait`가 반환된 시점에 모든 쓰기가 완료되고 가시성이 보장됩니다(14장).

### (b) 뮤텍스로 보호되는 맵/슬라이스

```go
var (
	mu      sync.Mutex
	results = map[string]int{}
)
g.Go(func() error {
	n, err := count(ctx, u)
	if err != nil {
		return err
	}
	mu.Lock()
	results[u] = n
	mu.Unlock()
	return nil
})
```

### (c) 결과 채널 + 소비 고루틴

```go
results := make(chan Item)
g, ctx := errgroup.WithContext(ctx)

g.Go(func() error { // 생산 그룹을 닫는 책임
	defer close(results)
	inner, ictx := errgroup.WithContext(ctx)
	inner.SetLimit(8)
	for _, id := range ids {
		inner.Go(func() error {
			it, err := load(ictx, id)
			if err != nil {
				return err
			}
			select {
			case results <- it:
				return nil
			case <-ictx.Done():
				return ictx.Err()
			}
		})
	}
	return inner.Wait()
})

g.Go(func() error { // 소비자
	for it := range results {
		if err := store(ctx, it); err != nil {
			return err
		}
	}
	return nil
})
return g.Wait()
```

패턴 (c)는 9장의 파이프라인을 errgroup으로 구조화한 형태입니다. 에러가 나면 `ctx`가 취소되어 생산·소비 모두 정리됩니다.

---

## 11.7 모든 에러 수집하기

기본 `errgroup`은 첫 에러만 반환합니다. 모든 에러가 필요하면(예: 배치 검증) 직접 모읍니다.

```go
func validateAll(ctx context.Context, items []Item) error {
	var g errgroup.Group // WithContext를 쓰지 않음: 한 건 실패로 나머지를 취소하지 않으려고
	g.SetLimit(10)
	errs := make([]error, len(items))

	for i, it := range items {
		g.Go(func() error {
			errs[i] = validate(ctx, it)
			return nil // 그룹에는 에러를 보고하지 않음
		})
	}
	_ = g.Wait()
	return errors.Join(errs...) // nil 항목은 무시됨
}
```

```text
item[3]: 가격이 음수입니다
item[7]: SKU 형식 오류
```

`errors.Join`은 줄바꿈으로 구분된 에러를 만들고 `errors.Is`/`As`로 각각 검사할 수 있습니다.

---

## 11.8 첫 에러 vs 근본 원인 구분

`WithContext` 사용 시, 취소를 **받은** 형제 작업이 `context.Canceled`를 반환하더라도 `Wait`는 **먼저 실패한 원본 에러**를 줍니다. 그러나 경합이 있을 수 있습니다. 두 작업이 거의 동시에 실패하면 어느 쪽이 첫 에러가 될지 비결정적입니다. 로그에는 모든 에러를 기록하고, 반환값으로 대표 에러를 쓰는 습관을 들이세요.

```go
g.Go(func() error {
	if err := step(ctx); err != nil {
		slog.Error("step 실패", "err", err, "id", id)
		return err
	}
	return nil
})
```

취소 이유를 정확히 남기고 싶다면 8장의 `WithCancelCause`와 결합할 수 있습니다.

```go
ctx, cancel := context.WithCancelCause(parent)
defer cancel(nil)
g, gctx := errgroup.WithContext(ctx)
g.Go(func() error {
	err := doA(gctx)
	if err != nil {
		cancel(fmt.Errorf("doA 실패: %w", err))
	}
	return err
})
```

(Go 1.20+ errgroup 구현 자체도 내부적으로 `WithCancelCause`를 사용하여 `context.Cause(gctx)`로 첫 에러를 조회할 수 있습니다.)

---

## 11.9 패닉 처리

errgroup은 **패닉을 잡지 않습니다.** 어떤 작업이 패닉하면 프로세스가 종료됩니다. 외부 입력을 처리하는 작업이라면 래핑하세요.

```go
func safeGo(g *errgroup.Group, f func() error) {
	g.Go(func() (err error) {
		defer func() {
			if r := recover(); r != nil {
				err = fmt.Errorf("패닉 복구: %v\n%s", r, debug.Stack())
			}
		}()
		return f()
	})
}
```

> [!WARNING]
> 패닉을 모두 에러로 바꾸면 버그가 숨을 수 있습니다. 스택을 반드시 로깅하고, 불변식 위반 같은 프로그래머 오류는 크래시가 나은 경우도 많습니다. 서버의 요청 단위 격리에서는 복구가 합리적입니다.

---

## 11.10 종합 예제: 병렬 사이트 크롤링 (깊이 1)

```go
package main

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"sync"
	"time"

	"golang.org/x/sync/errgroup"
)

type Page struct {
	URL   string
	Bytes int
	Took  time.Duration
}

func crawl(ctx context.Context, urls []string, limit int) ([]Page, error) {
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(limit)

	var (
		mu    sync.Mutex
		pages = make([]Page, 0, len(urls))
	)

	for _, u := range urls {
		g.Go(func() error {
			start := time.Now()
			rctx, cancel := context.WithTimeout(ctx, 3*time.Second)
			defer cancel()

			req, err := http.NewRequestWithContext(rctx, http.MethodGet, u, nil)
			if err != nil {
				return err
			}
			resp, err := http.DefaultClient.Do(req)
			if err != nil {
				return fmt.Errorf("GET %s: %w", u, err)
			}
			defer resp.Body.Close()

			n, err := io.Copy(io.Discard, resp.Body)
			if err != nil {
				return fmt.Errorf("read %s: %w", u, err)
			}

			mu.Lock()
			pages = append(pages, Page{URL: u, Bytes: int(n), Took: time.Since(start)})
			mu.Unlock()
			return nil
		})
	}

	if err := g.Wait(); err != nil {
		return nil, err
	}
	return pages, nil
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	pages, err := crawl(ctx, []string{
		"https://go.dev", "https://pkg.go.dev", "https://example.com",
	}, 2)
	if err != nil {
		fmt.Println("크롤링 실패:", err)
		return
	}
	for _, p := range pages {
		fmt.Printf("%-24s %7d bytes  %v\n", p.URL, p.Bytes, p.Took.Round(time.Millisecond))
	}
}
```

```text
https://example.com         1256 bytes  96ms
https://go.dev             61204 bytes  143ms
https://pkg.go.dev         28931 bytes  187ms
```

---

## 11.11 errgroup과 서버 수명 관리

애플리케이션 최상위에서 여러 장기 실행 컴포넌트(HTTP 서버, 워커, 메트릭 서버)를 **하나의 그룹**으로 관리하면 "하나가 죽으면 전체를 정리"하는 구조가 됩니다.

```go
func run(ctx context.Context) error {
	ctx, stop := signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
	defer stop()

	g, ctx := errgroup.WithContext(ctx)

	srv := &http.Server{Addr: ":8080", Handler: newMux()}

	g.Go(func() error {
		if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
			return err
		}
		return nil
	})

	g.Go(func() error { // ctx 취소(시그널 또는 다른 컴포넌트 실패) → 서버 종료
		<-ctx.Done()
		shutdownCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 10*time.Second)
		defer cancel()
		return srv.Shutdown(shutdownCtx)
	})

	g.Go(func() error { return runWorkers(ctx) })

	return g.Wait()
}

func main() {
	if err := run(context.Background()); err != nil {
		slog.Error("종료", "err", err)
		os.Exit(1)
	}
}
```

```text
^C
2026/12/24 09:12:44 INFO 종료 신호 수신
2026/12/24 09:12:44 INFO 워커 드레인 시작
2026/12/24 09:12:45 INFO 정상 종료
```

- 시그널, 컴포넌트 실패, 부모 취소가 모두 같은 `ctx`로 수렴합니다.
- 종료 시에는 이미 취소된 ctx 대신 `WithoutCancel` + 새 타임아웃을 사용합니다(8장).

---

## 11.12 대안과 비교

| 도구 | 에러 | 취소 | 동시성 제한 | 결과 |
|------|------|------|-------------|------|
| `sync.WaitGroup` | ❌ | ❌ | ❌ | ❌ |
| `errgroup` | 첫 에러 | `WithContext` | `SetLimit` | 직접 수집 |
| `x/sync/semaphore` | ❌ | ctx 지원 | 가중치 | ❌ |
| `sourcegraph/conc` (서드파티) | 패닉 전파, 에러 | 지원 | 풀 | 제네릭 결과 수집 |
| 직접 구현 | 자유 | 자유 | 자유 | 자유 |

표준에 가까운 `errgroup`으로 시작해 대부분을 해결하고, 결과 수집·패닉 전파가 반복적으로 필요하면 서드파티를 검토하세요.

### 제네릭 헬퍼 직접 만들기

```go
// ParallelMap은 입력 순서를 유지하며 병렬로 f를 적용한다.
func ParallelMap[In, Out any](ctx context.Context, in []In, limit int,
	f func(context.Context, In) (Out, error)) ([]Out, error) {

	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(limit)
	out := make([]Out, len(in))
	for i, v := range in {
		g.Go(func() error {
			o, err := f(ctx, v)
			if err != nil {
				return err
			}
			out[i] = o
			return nil
		})
	}
	if err := g.Wait(); err != nil {
		return nil, err
	}
	return out, nil
}
```

```go
sizes, err := ParallelMap(ctx, urls, 4, func(ctx context.Context, u string) (int, error) {
	b, err := get(ctx, u)
	return len(b), err
})
```

---

## 11.13 흔한 함정

| 함정 | 설명 | 해결 |
|------|------|------|
| 작업이 ctx를 확인하지 않음 | 취소해도 끝까지 계산 | 모든 블로킹 호출에 ctx 전달 |
| `Go` 안에서 `Go` 중첩 + `SetLimit` | 부모 작업이 슬롯을 쥔 채 자식 슬롯을 기다려 교착 | 중첩 그룹은 별도 `Group` 사용 |
| `SetLimit(0)` | `Go`가 영원히 블록 | 양수 사용 |
| `Wait` 후 그룹 재사용 | WithContext 그룹은 ctx가 이미 취소됨 | 매번 새 그룹 생성 |
| `Wait`를 호출하지 않음 | 고루틴 누수, 에러 유실 | 항상 `Wait` (보통 반환 직전) |
| 첫 에러만 반환됨을 모름 | 나머지 에러 유실 | 로깅 또는 7.7 패턴 |
| 루프 변수 캡처(Go ≤1.21) | 같은 값 공유 | go.mod `go 1.22` 이상 |
| 고루틴 안에서 `g.Go` 호출 후 `Wait` 경합 | 카운터 레이스 | 모든 `Go`가 `Wait` **전에** 호출되도록 |

> [!NOTE]
> 마지막 항목 정확히 말하면: `Wait`가 시작된 이후 다른 곳에서 `Go`를 호출하는 것은 허용되지만 결과가 불명확합니다. 작업 안에서 추가 작업을 낳아야 한다면 자식 작업을 같은 그룹에 `Go`하되, 부모 작업이 끝나기 전에(= `Wait`가 반환하기 전에) 호출하도록 하세요.

---

## 11.14 테스트

```go
func TestFetchAll_CancelsSiblingsOnError(t *testing.T) {
	var cancelled atomic.Int32
	g, ctx := errgroup.WithContext(t.Context())

	g.Go(func() error { return errors.New("boom") })
	for range 3 {
		g.Go(func() error {
			select {
			case <-ctx.Done():
				cancelled.Add(1)
				return ctx.Err()
			case <-time.After(5 * time.Second):
				return nil
			}
		})
	}

	err := g.Wait()
	if err == nil || err.Error() != "boom" {
		t.Fatalf("첫 에러 boom 기대, 실제 %v", err)
	}
	if got := cancelled.Load(); got != 3 {
		t.Fatalf("취소된 형제 3개 기대, 실제 %d", got)
	}
}
```

```bash
go test -race -count=100 ./...
```

`-count`를 크게 주어 스케줄링 변동에 따른 간헐적 실패를 찾아내세요(17장).

---

## 요약

- `errgroup`은 `WaitGroup` + 에러 전파 + 취소 + 동시성 제한을 한 타입으로 제공한다.
- `WithContext`의 ctx는 첫 에러, `Wait` 반환, 부모 취소 중 가장 빠른 시점에 취소된다. 작업은 반드시 **그 ctx**를 사용해야 한다.
- `SetLimit`은 `Go`를 블로킹해 배압을 만들고, 고루틴 수를 상한으로 묶는다. `TryGo`는 논블로킹 제출이다.
- 구조적 동시성은 "함수가 반환되면 하위 고루틴도 끝난다"는 원칙이며, errgroup은 이를 구현하는 표준 도구이다.
- 결과는 인덱스 슬롯, 뮤텍스, 채널 중 하나로 레이스 없이 모은다.
- 패닉은 잡히지 않고, `Wait`는 첫 에러만 준다. 필요한 경우 직접 처리한다.

## 연습문제

1. `ParallelMap`에 "최대 실패 허용 수(maxFailures)" 옵션을 추가해 지정한 수 이상 실패해야 전체 취소가 일어나도록 만드세요. (힌트: `WithContext` 대신 직접 `WithCancelCause`)
2. HTTP 서버, 백그라운드 워커, 헬스체크 서버를 하나의 errgroup으로 구성하고, `SIGTERM` 시 모두 10초 안에 종료하는 `main`을 작성하세요. 한 컴포넌트를 강제로 실패시켜 나머지가 정리되는지 확인하세요.
3. 11.13의 "중첩 `Go` + `SetLimit` 교착" 상황을 코드로 재현하고, 별도 그룹을 사용해 해결하세요.
4. 디렉터리 트리를 병렬 순회하며 파일 해시를 계산하는 프로그램을 errgroup + 결과 채널 패턴(11.6-c)으로 작성하고 `-race`로 검증하세요.

---

[◀ 이전: 10장. 워커 풀과 세마포어 패턴](ch10-워커풀과세마포어패턴.md) | [📖 목차](00-목차.md) | [다음: 12장. 고루틴 누수와 데이터 레이스 방지 ▶](ch12-고루틴누수와데이터레이스방지.md)
