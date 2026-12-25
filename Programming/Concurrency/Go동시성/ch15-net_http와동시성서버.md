# 15장. net/http와 동시성 서버

[◀ 이전: 14장 Go 메모리 모델과 happens-before](ch14-Go메모리모델과happens-before.md) | [📖 목차](00-목차.md) | [다음: 16장 성능 분석: pprof, trace, race ▶](ch16-성능분석_pprof_trace_race.md)

---

## 학습 목표

- `net/http` 서버의 요청당 고루틴 모델과 `http.Server` 내부 동작을 이해한다.
- 요청 컨텍스트(`r.Context()`)로 클라이언트 연결 종료·타임아웃을 전파한다.
- 타임아웃 설정, 미들웨어, 동시성 제한, graceful shutdown을 갖춘 프로덕션 서버를 작성한다.
- 핸들러에서의 고루틴 사용 규칙과 `http.Client` 동시성 설정을 익힌다.
- Go 1.22+ `ServeMux` 패턴 라우팅을 사용한다.

---

## 15.1 요청당 고루틴 모델

`http.Server.Serve`는 리스너에서 `Accept`한 **연결마다 고루틴** 을 하나 만들고, 그 안에서 요청을 읽어 핸들러를 호출합니다. HTTP/2에서는 연결 하나에서 **스트림(요청)마다** 고루틴이 핸들러를 실행합니다.

```mermaid
flowchart TD
    L[Listener.Accept 루프] -->|연결마다| G1[conn goroutine 1]
    L --> G2[conn goroutine 2]
    L --> G3[conn goroutine N]
    G1 --> H1["Handler.ServeHTTP (keep-alive 루프)"]
    G2 --> H2[Handler.ServeHTTP]
```

핵심 결과:

1. **핸들러는 항상 동시에 실행** 됩니다. 핸들러가 접근하는 모든 공유 상태는 스레드 안전해야 합니다.
2. 블로킹 I/O를 해도 다른 요청을 막지 않습니다(고루틴은 저렴).
3. 하지만 **무제한** 입니다. 동시 연결 수·메모리·다운스트림 한도는 직접 제어해야 합니다.
4. 핸들러가 `panic`하면 `net/http`가 recover하여 로그를 남기고 해당 연결만 닫습니다(프로세스는 유지). 단 **핸들러가 만든 다른 고루틴의 panic은 프로세스를 죽입니다.**

---

## 15.2 최소 서버와 문제점

```go
func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "hello")
	})
	log.Fatal(http.ListenAndServe(":8080", nil)) // 타임아웃 없음, 전역 mux, 종료 처리 없음
}
```

> [!WARNING]
> `http.ListenAndServe` 기본값은 **모든 타임아웃이 0(무제한)** 입니다. 느린 클라이언트(Slowloris)가 연결을 붙들면 고루틴과 파일 디스크립터가 고갈됩니다. 반드시 `http.Server`를 직접 구성하세요.

---

## 15.3 `http.Server` 타임아웃

```go
srv := &http.Server{
	Addr:              ":8080",
	Handler:           mux,
	ReadHeaderTimeout: 5 * time.Second,   // 헤더 수신 제한 (Slowloris 방어)
	ReadTimeout:       15 * time.Second,  // 요청 전체(바디 포함) 수신 제한
	WriteTimeout:      30 * time.Second,  // 응답 쓰기 제한 (핸들러 실행 시간 포함 효과)
	IdleTimeout:       60 * time.Second,  // keep-alive 유휴 제한
	MaxHeaderBytes:    1 << 20,
	BaseContext: func(net.Listener) context.Context { return rootCtx },
}
```

| 설정 | 범위 | 비고 |
|------|------|------|
| `ReadHeaderTimeout` | 요청 헤더 읽기 | 거의 항상 설정 권장 |
| `ReadTimeout` | 헤더+바디 읽기 | 대용량 업로드에는 `ResponseController`로 연장 |
| `WriteTimeout` | 응답 쓰기 | 스트리밍/SSE에는 부적합, 동적 조정 필요 |
| `IdleTimeout` | keep-alive 대기 | 0이면 ReadTimeout 사용 |
| `http.TimeoutHandler` | 핸들러 실행 시간 | 시간 초과 시 503, 핸들러는 계속 실행될 수 있음 |

요청별로 데드라인을 조정하려면 Go 1.20+의 `ResponseController`를 씁니다.

```go
func upload(w http.ResponseWriter, r *http.Request) {
	rc := http.NewResponseController(w)
	_ = rc.SetReadDeadline(time.Now().Add(5 * time.Minute))
	_ = rc.SetWriteDeadline(time.Now().Add(5 * time.Minute))
	// ...
}
```

---

## 15.4 요청 컨텍스트

`r.Context()`는 다음 시점에 **취소** 됩니다.

- 클라이언트 연결이 닫힐 때 (HTTP/1.1은 연결 끊김, HTTP/2는 스트림 리셋)
- `ServeHTTP` 메서드가 반환될 때
- 서버의 `BaseContext`가 취소될 때

```go
func (h *Handler) report(w http.ResponseWriter, r *http.Request) {
	ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
	defer cancel()

	rows, err := h.db.QueryContext(ctx, "SELECT ... FROM orders WHERE id = $1", r.PathValue("id"))
	if err != nil {
		switch {
		case errors.Is(err, context.DeadlineExceeded):
			http.Error(w, "upstream timeout", http.StatusGatewayTimeout)
		case errors.Is(err, context.Canceled):
			return // 클라이언트가 떠남: 응답 불필요 (499 로깅)
		default:
			http.Error(w, "internal error", http.StatusInternalServerError)
		}
		return
	}
	defer rows.Close()
	// ...
}
```

### 핸들러에서 고루틴을 쓸 때의 규칙

```go
// ❌ 나쁜 예: 핸들러 반환 후 r.Context()가 취소되어 작업이 중단됨 + 누수/panic 위험
func bad(w http.ResponseWriter, r *http.Request) {
	go sendEmail(r.Context(), r.FormValue("to"))
	w.WriteHeader(http.StatusAccepted)
}

// ✅ 좋은 예 1: 요청 수명 안에서 끝내기 (errgroup)
func fanout(w http.ResponseWriter, r *http.Request) {
	g, ctx := errgroup.WithContext(r.Context())
	var user User
	var orders []Order
	g.Go(func() (err error) { user, err = fetchUser(ctx, r.PathValue("id")); return })
	g.Go(func() (err error) { orders, err = fetchOrders(ctx, r.PathValue("id")); return })
	if err := g.Wait(); err != nil {
		http.Error(w, err.Error(), http.StatusBadGateway)
		return
	}
	json.NewEncoder(w).Encode(map[string]any{"user": user, "orders": orders})
}

// ✅ 좋은 예 2: 요청 이후에도 계속되어야 하면 작업 큐로 위임하고, 값만 보존한 분리 컨텍스트 사용
func accept(w http.ResponseWriter, r *http.Request) {
	detached := context.WithoutCancel(r.Context()) // 값(trace id 등)은 유지, 취소는 분리
	if !queue.TrySubmit(func() { sendEmail(detached, r.FormValue("to")) }) {
		http.Error(w, "busy", http.StatusServiceUnavailable)
		return
	}
	w.WriteHeader(http.StatusAccepted)
}
```

> [!IMPORTANT]
> 핸들러가 반환된 뒤에는 `http.ResponseWriter`와 `*http.Request`(특히 Body)를 **절대 사용하지 마세요.** 다른 고루틴에서 `w`에 동시에 쓰는 것도 안전하지 않습니다. `ResponseWriter`는 스레드 안전하지 않습니다.

---

## 15.5 Go 1.22+ ServeMux 라우팅

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /healthz", health)
mux.HandleFunc("GET /orders/{id}", getOrder)       // r.PathValue("id")
mux.HandleFunc("POST /orders", createOrder)
mux.HandleFunc("GET /files/{path...}", serveFile)   // 나머지 경로 전체
mux.HandleFunc("GET /{$}", index)                    // 정확히 "/"
```

메서드 불일치는 자동으로 `405 Method Not Allowed`(+`Allow` 헤더)를 반환합니다. 별도 라우터 라이브러리 없이도 대부분의 REST API를 구성할 수 있습니다.

---

## 15.6 미들웨어: 복구, 로깅, 동시성 제한

```go
type Middleware func(http.Handler) http.Handler

func Chain(h http.Handler, ms ...Middleware) http.Handler {
	for i := len(ms) - 1; i >= 0; i-- {
		h = ms[i](h)
	}
	return h
}

// 요청 ID + 구조화 로깅
func Logging(log *slog.Logger) Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := time.Now()
			sw := &statusWriter{ResponseWriter: w, status: 200}
			next.ServeHTTP(sw, r)
			log.InfoContext(r.Context(), "request",
				"method", r.Method, "path", r.URL.Path,
				"status", sw.status, "dur", time.Since(start))
		})
	}
}

type statusWriter struct {
	http.ResponseWriter
	status int
}

func (s *statusWriter) WriteHeader(c int) { s.status = c; s.ResponseWriter.WriteHeader(c) }
func (s *statusWriter) Unwrap() http.ResponseWriter { return s.ResponseWriter } // ResponseController 호환

// panic 복구 (핸들러 고루틴 내에서만 유효)
func Recover(log *slog.Logger) Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			defer func() {
				if v := recover(); v != nil {
					log.Error("panic", "value", v, "stack", string(debug.Stack()))
					http.Error(w, "internal error", http.StatusInternalServerError)
				}
			}()
			next.ServeHTTP(w, r)
		})
	}
}

// 동시 처리 수 제한 (부하 차단, 세마포어)
func Limit(n int) Middleware {
	sem := make(chan struct{}, n)
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			select {
			case sem <- struct{}{}:
				defer func() { <-sem }()
				next.ServeHTTP(w, r)
			case <-r.Context().Done():
				return
			default:
				w.Header().Set("Retry-After", "1")
				http.Error(w, "server busy", http.StatusServiceUnavailable)
			}
		})
	}
}
```

> [!NOTE]
> 오버로드 시 **큐에 쌓지 말고 빠르게 거절(load shedding)** 하세요. 큐가 길어지면 모든 요청이 느려지고 클라이언트 타임아웃 후에도 서버는 이미 버려진 요청을 처리하게 됩니다.

---

## 15.7 Graceful Shutdown

`SIGINT`/`SIGTERM`을 받으면: ① 새 연결 수락 중지 ② 진행 중 요청 완료 대기 ③ 시간 초과 시 강제 종료.

```go
package main

import (
	"context"
	"errors"
	"log/slog"
	"net"
	"net/http"
	"os"
	"os/signal"
	"sync"
	"syscall"
	"time"
)

func main() {
	log := slog.New(slog.NewJSONHandler(os.Stdout, nil))

	// 신호 컨텍스트: SIGINT/SIGTERM 수신 시 취소
	sigCtx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	// 요청 컨텍스트의 부모: 강제 종료 단계에서 취소
	baseCtx, cancelBase := context.WithCancel(context.Background())
	defer cancelBase()

	var bg sync.WaitGroup // 백그라운드 작업 추적
	mux := http.NewServeMux()
	mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) { w.Write([]byte("ok")) })
	mux.HandleFunc("GET /slow", func(w http.ResponseWriter, r *http.Request) {
		select {
		case <-time.After(5 * time.Second):
			w.Write([]byte("done\n"))
		case <-r.Context().Done():
		}
	})

	srv := &http.Server{
		Addr:              ":8080",
		Handler:           Chain(mux, Recover(log), Logging(log), Limit(1000)),
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
		BaseContext:       func(net.Listener) context.Context { return baseCtx },
	}

	// 서버 종료 시 추가 정리 훅
	srv.RegisterOnShutdown(func() { log.Info("shutdown hook: closing long-lived streams") })

	errCh := make(chan error, 1)
	go func() {
		log.Info("listening", "addr", srv.Addr)
		if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
			errCh <- err
		}
		close(errCh)
	}()

	select {
	case err := <-errCh:
		if err != nil {
			log.Error("server failed", "err", err)
			os.Exit(1)
		}
	case <-sigCtx.Done():
		stop() // 두 번째 신호는 기본 동작(즉시 종료)으로 복원
		log.Info("shutdown signal received")
	}

	// 1단계: 진행 중 요청 완료 대기 (최대 20초)
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		log.Warn("graceful shutdown timed out, forcing close", "err", err)
		cancelBase()  // 남은 요청 컨텍스트 취소
		srv.Close()   // 연결 강제 종료
	}

	// 2단계: 백그라운드 작업 정리
	done := make(chan struct{})
	go func() { bg.Wait(); close(done) }()
	select {
	case <-done:
	case <-time.After(5 * time.Second):
		log.Warn("background tasks did not finish")
	}
	log.Info("bye")
}
```

실행과 종료 시연:

```bash
go run . &
curl localhost:8080/slow &     # 5초 걸리는 요청 진행 중
kill -TERM %1                  # 종료 신호
```

```text
{"time":"...","level":"INFO","msg":"listening","addr":":8080"}
{"time":"...","level":"INFO","msg":"shutdown signal received"}
{"time":"...","level":"INFO","msg":"shutdown hook: closing long-lived streams"}
done
{"time":"...","level":"INFO","msg":"request","method":"GET","path":"/slow","status":200,"dur":"5.001s"}
{"time":"...","level":"INFO","msg":"bye"}
```

### Shutdown 동작 세부

| 항목 | 설명 |
|------|------|
| `Shutdown(ctx)` | 리스너 닫고 유휴 연결 닫은 뒤 활성 연결이 유휴가 될 때까지 대기 |
| `Close()` | 모든 연결 즉시 닫기 |
| 반환값 | 정상 시 `nil`, 데드라인 초과 시 `ctx.Err()` |
| `ErrServerClosed` | `Shutdown` 후 `ListenAndServe`가 반환하는 정상 에러 |
| 하이재킹/WebSocket | `Shutdown`이 추적하지 않음 → `RegisterOnShutdown`으로 직접 종료 |
| Kubernetes | `terminationGracePeriodSeconds` > shutdown 타임아웃, readiness를 먼저 실패시켜 트래픽 차단 |

> [!TIP]
> 쿠버네티스에서는 SIGTERM 수신 직후 `/readyz`가 503을 반환하도록 전환하고 몇 초(예: 5초) 대기한 후 `Shutdown`을 호출하면, 엔드포인트 제거 전파 지연 동안 들어오는 요청도 안전하게 처리됩니다.

---

## 15.8 `http.Client` 동시성

`http.Client`와 `http.Transport`는 **동시 사용에 안전** 하며 재사용해야 합니다. 요청마다 새로 만들면 커넥션 풀 이점이 사라지고 소켓/고루틴이 누적됩니다.

```go
var client = &http.Client{
	Timeout: 10 * time.Second, // 전체 요청 한도 (연결~바디 읽기 완료)
	Transport: &http.Transport{
		Proxy:                 http.ProxyFromEnvironment,
		MaxIdleConns:          200,
		MaxIdleConnsPerHost:   50,              // 기본값 2 → 동일 호스트 다량 호출 시 반드시 상향
		MaxConnsPerHost:       100,             // 호스트당 동시 연결 상한(0=무제한)
		IdleConnTimeout:       90 * time.Second,
		TLSHandshakeTimeout:   5 * time.Second,
		ResponseHeaderTimeout: 5 * time.Second,
		ForceAttemptHTTP2:     true,
	},
}

func get(ctx context.Context, url string) ([]byte, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return nil, err
	}
	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		io.Copy(io.Discard, io.LimitReader(resp.Body, 4<<10)) // 연결 재사용을 위해 소진
		return nil, fmt.Errorf("unexpected status %s", resp.Status)
	}
	return io.ReadAll(io.LimitReader(resp.Body, 10<<20)) // 응답 크기 상한
}
```

| 함정 | 설명 |
|------|------|
| `http.DefaultClient` 사용 | 타임아웃 없음 |
| `MaxIdleConnsPerHost` 기본 2 | 동시 요청이 많으면 연결이 계속 새로 맺어짐 |
| Body 미소진/미종료 | 연결 재사용 실패, 고루틴 누수 |
| 컨텍스트 없는 요청 | 상위 취소가 전파되지 않음 |

---

## 15.9 서버 상태 공유와 스레드 안전

핸들러 구조체의 필드는 모든 요청이 공유합니다.

```go
type OrderHandler struct {
	store  OrderStore       // 스레드 안전해야 함 (DB 풀은 안전)
	hits   atomic.Int64     // 카운터는 atomic
	mu     sync.RWMutex
	cache  map[string]Order // 맵은 락 보호
	sf     singleflight.Group
}

func (h *OrderHandler) Get(w http.ResponseWriter, r *http.Request) {
	h.hits.Add(1)
	id := r.PathValue("id")

	h.mu.RLock()
	o, ok := h.cache[id]
	h.mu.RUnlock()
	if ok {
		json.NewEncoder(w).Encode(o)
		return
	}
	v, err, _ := h.sf.Do(id, func() (any, error) {
		o, err := h.store.Find(r.Context(), id)
		if err == nil {
			h.mu.Lock()
			h.cache[id] = o
			h.mu.Unlock()
		}
		return o, err
	})
	if err != nil {
		http.Error(w, "not found", http.StatusNotFound)
		return
	}
	json.NewEncoder(w).Encode(v)
}
```

> [!WARNING]
> 요청별 상태(사용자 ID, 트레이스 ID)를 구조체 필드나 전역에 저장하지 마세요. 요청 상태는 지역 변수와 `context.WithValue`(타입 있는 키 사용)로만 전달합니다.

---

## 15.10 스트리밍: SSE와 컨텍스트

```go
func events(b *pubsub.Broker[string]) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		fl, ok := w.(http.Flusher)
		if !ok {
			http.Error(w, "streaming unsupported", http.StatusInternalServerError)
			return
		}
		rc := http.NewResponseController(w)
		w.Header().Set("Content-Type", "text/event-stream")
		w.Header().Set("Cache-Control", "no-cache")

		sub := b.Subscribe("news", 16)
		defer sub.Unsubscribe() // 연결이 끊기면 반드시 구독 해제 (누수 방지)

		hb := time.NewTicker(15 * time.Second)
		defer hb.Stop()
		for {
			select {
			case <-r.Context().Done():
				return
			case m, ok := <-sub.C:
				if !ok {
					return
				}
				_ = rc.SetWriteDeadline(time.Now().Add(10 * time.Second)) // 느린 소비자 방어
				fmt.Fprintf(w, "data: %s\n\n", m)
				fl.Flush()
			case <-hb.C:
				fmt.Fprint(w, ": ping\n\n")
				fl.Flush()
			}
		}
	}
}
```

13장의 Pub/Sub 브로커와 결합한 예입니다. `r.Context().Done()` 분기가 클라이언트 이탈 시 고루틴·구독 누수를 막습니다.

---

## 15.11 서버 테스트

```go
func TestSlowHandlerCancelled(t *testing.T) {
	srv := httptest.NewServer(newMux())
	defer srv.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()
	req, _ := http.NewRequestWithContext(ctx, "GET", srv.URL+"/slow", nil)
	_, err := http.DefaultClient.Do(req)
	if !errors.Is(err, context.DeadlineExceeded) {
		t.Fatalf("want deadline exceeded, got %v", err)
	}
}
```

```bash
go test -race -count=1 ./...
```

```text
ok  	example.com/api	0.231s
```

부하 확인에는 `hey`나 `wrk`를 사용합니다.

```bash
hey -z 10s -c 200 http://localhost:8080/hello
```

---

## 15.12 프로덕션 체크리스트

- [ ] `http.Server` 직접 구성, `ReadHeaderTimeout` 설정
- [ ] 핸들러 외부 호출은 모두 `r.Context()` 기반 타임아웃
- [ ] 요청 이후 지속 작업은 작업 큐 + `WithoutCancel`
- [ ] 동시성 제한/레이트 리밋 및 오버로드 시 빠른 거절
- [ ] `signal.NotifyContext` + `Shutdown` + 강제 종료 폴백
- [ ] `http.Client` 재사용, 타임아웃, Body 소진/종료
- [ ] 공유 핸들러 상태는 락/atomic, `-race` 테스트
- [ ] pprof는 별도 내부 포트로 분리(공개 금지)

---

## 요약

- `net/http`는 연결(HTTP/2는 스트림)당 고루틴으로 핸들러를 실행하므로 핸들러 상태는 항상 스레드 안전해야 한다.
- 기본 서버는 타임아웃이 없으므로 `ReadHeaderTimeout` 등을 반드시 설정한다.
- `r.Context()`는 클라이언트 이탈과 핸들러 종료 시 취소되므로 모든 다운스트림 호출에 전달하고, 요청 이후 작업에는 쓰지 않는다.
- Graceful shutdown은 `NotifyContext` → `Shutdown(ctx)` → 실패 시 `Close()` 순서로 설계하고, 백그라운드 작업도 함께 정리한다.
- `http.Client`는 재사용하며 연결 풀·타임아웃·Body 처리에 신경 쓴다.

## 연습문제

1. 15.7 서버에 `/readyz`를 추가하고, 종료 신호 수신 시 먼저 503을 반환한 뒤 3초 후 `Shutdown`을 호출하도록 수정하세요. `curl` 루프로 요청 유실이 없는지 확인하세요.
2. `/orders/{id}` 핸들러가 `errgroup`으로 사용자·주문·결제 서비스를 병렬 호출하게 만들고, 한 서비스를 지연시켜 전체가 `504`로 끝나며 나머지 호출이 취소됨을 로그로 증명하세요.
3. 13장의 IP별 레이트 리미터와 15.6의 `Limit` 미들웨어를 결합하고, `hey -c 200`으로 429/503 비율을 측정하세요.
4. SSE 엔드포인트에서 클라이언트가 연결을 끊은 뒤에도 구독이 남는 버그를 일부러 만들고 `pprof goroutine` 프로파일로 확인한 다음 수정하세요.

---

[◀ 이전: 14장 Go 메모리 모델과 happens-before](ch14-Go메모리모델과happens-before.md) | [📖 목차](00-목차.md) | [다음: 16장 성능 분석: pprof, trace, race ▶](ch16-성능분석_pprof_trace_race.md)
