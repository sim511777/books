# 부록. 치트시트, 트러블슈팅, 추천 자료

[◀ 이전: 18장. 실전: 동시성 웹 크롤러와 작업 큐 프로젝트](ch18-실전동시성웹크롤러와작업큐프로젝트.md) | [📖 목차](00-목차.md)

---

현장에서 빠르게 찾아볼 수 있는 Go 동시성 핵심 표, CLI 명령어, 트러블슈팅 가이드, 추천 자료입니다.

## A.1 채널 상태별 동작 표

`ch`의 상태에 따른 각 연산의 동작은 Go 동시성 버그를 피하기 위해 반드시 외워 두어야 할 기본 규칙입니다.

| 채널 상태 | 송신 `ch <- v` | 수신 `v, ok := <-ch` | `close(ch)` | `for v := range ch` | `len(ch)` |
|-----------|----------------|----------------------|-------------|---------------------|-----------|
| `nil` | 영구 블로킹 | 영구 블로킹 | **panic** | 영구 블로킹 | `0` |
| 열림 (비버퍼) | 수신자 대기까지 블로킹 | 송신자 대기까지 블로킹 | 닫힘 상태로 전환 | 닫힐 때까지 반복 수신 | `0` |
| 열림 (버퍼 비어 있음) | 즉시 삽입 | 송신자 대기까지 블로킹 | 닫힘 상태로 전환 | 닫힐 때까지 반복 수신 | `0` |
| 열림 (버퍼 여유 있음) | 즉시 삽입 | 즉시 추출 | 닫힘 상태로 전환 | 닫힐 때까지 반복 수신 | 현재 요소 수 |
| 열림 (버퍼 가득 참) | 공간 생길 때까지 블로킹 | 즉시 추출 | 닫힘 상태로 전환 | 닫힐 때까지 반복 수신 | `cap(ch)` |
| 닫힘 (버퍼 잔존) | **panic** | 남은 값 즉시 반환, `ok == true` | **panic** | 남은 값 모두 수신 후 종료 | 남은 요소 수 |
| 닫힘 (비어 있음) | **panic** | 제로값 즉시 반환, `ok == false` | **panic** | 즉시 종료 | `0` |

> [!TIP]
> `select` 문에서 특정 케이스를 일시 비활성화하고 싶을 때 채널 변수를 `nil`로 설정하는 관용구는 위 표의 "`nil` 채널은 영구 블로킹" 성질을 활용한 것입니다.

## A.2 동기화 도구 선택 치트시트

| 상황 | 권장 도구 | 비고 |
|------|-----------|------|
| 고루틴 간 데이터 소유권 전달, 작업 큐 | `chan T` | 송신자(또는 코디네이터)만 `close` |
| 공유 구조체/맵의 짧은 보호 | `sync.Mutex` | 읽기가 압도적이면 `sync.RWMutex` |
| 단순 카운터, 플래그, 포인터 교체 | `sync/atomic` | `atomic.Int64`, `atomic.Bool`, `atomic.Pointer[T]` |
| 딱 한 번 초기화 | `sync.Once`, `OnceFunc`, `OnceValue` | 초기화 함수 내부에서 재진입 금지 |
| 여러 고루틴의 완료 대기 | `sync.WaitGroup` | `Add`는 `go` 호출 전에 수행 |
| 완료 대기 + 첫 에러/취소 전파 | `errgroup.WithContext` | `SetLimit(n)`으로 동시성 제한 가능 |
| 요청 단위 취소, 데드라인, 타임아웃 | `context.Context` | 함수 첫 번째 인자로 전달, 구조체 저장 지양 |
| 자주 재사용되는 임시 버퍼 | `sync.Pool` | GC에 의해 언제든 비워질 수 있음 |
| 여러 채널 대기/타임아웃 | `select` | Go 1.23+는 `time.After` 누수 완화, 이전 버전은 `time.NewTimer` |

## A.3 자주 쓰는 패턴 스니펫 (Go 1.22+)

```go
// 1. errgroup으로 동시성 제한 + 첫 에러 취소 전파
g, ctx := errgroup.WithContext(parentCtx)
g.SetLimit(4)
for _, url := range urls {
	g.Go(func() error {
		return fetch(ctx, url)
	})
}
if err := g.Wait(); err != nil {
	return err
}

// 2. select + nil 채널로 송신 조건부 활성화
var out chan<- int
if hasData {
	out = results
}
select {
case out <- value:
	hasData = false
case <-ctx.Done():
	return ctx.Err()
}

// 3. time.NewTimer 안전 사용 (Go 1.23 미만에서도 타이머 누수 방지)
timer := time.NewTimer(timeout)
defer timer.Stop()
select {
case v := <-ch:
	return v, nil
case <-timer.C:
	return 0, errors.New("timeout")
case <-ctx.Done():
	return 0, ctx.Err()
}
```

## A.4 자주 쓰는 CLI 명령어

```bash
# 레이스 감지기와 함께 테스트 실행 (CI 필수)
go test -race ./...

# 플래키 테스트 재현: 반복 실행, GOMAXPROCS 변형, 순서 무작위화
go test -race -count=100 -cpu=1,2,4,8 -shuffle=on ./...

# 정적 분석 (값 복사된 Mutex 등 탐지)
go vet ./...

# pprof 프로파일 수집 및 웹 UI 확인
go test -cpuprofile=cpu.out -memprofile=mem.out -blockprofile=block.out -bench=.
go tool pprof -http=:8080 cpu.out

# 실행 트레이스 수집 및 확인
go test -trace=trace.out -run TestMyPipeline
go tool trace trace.out
```

## A.5 동시성 트러블슈팅 가이드

| 증상 | 주요 원인 | 진단 방법 | 해결 방향 |
|------|-----------|-----------|-----------|
| `fatal error: all goroutines are asleep - deadlock!` | `WaitGroup.Done()` 누락, 닫히지 않는 채널, 워커 자가 송신 블로킹 | 스택 트레이스에서 대기 라인 확인 | 단일 소유자 `close`, `defer wg.Done()`, 코디네이터 패턴 |
| 메모리/고루틴 수 우상향 | 취소 없는 채널 송/수신, `resp.Body.Close()` 누락, `Ticker.Stop()` 누락 | `/debug/pprof/goroutine?debug=2`, `goleak` | 모든 고루틴에 `ctx.Done()` 종료 경로 확보 |
| 간헐적 오답 / 맵 동시 쓰기 crash | 공유 상태 비동기 접근 | `go test -race` | `Mutex` 보호, 채널 소유권 이전, 불변 스냅샷 |
| CPU 사용률은 낮은데 처리량 정체 | 과도한 `Mutex` 경합, 너무 작은 워커/버퍼 | `mutex`/`block` 프로파일, `go tool trace` | 임계 구역 축소, 샤딩, 배치 처리 |
| 취소했는데 응답이 늦게 끝남 | 하위 I/O에 `ctx` 미전달, `time.Sleep` 사용 | 스택 트레이스, 타임아웃 테스트 | `NewRequestWithContext`, `select` + `ctx.Done()` |
| `panic: send on closed channel` | 다수 송신자가 각자 `close`, 수신자에서 `close` | 스택 트레이스 | 송신 종료 책임을 한 고루틴(`wg.Wait()` 뒤)으로 단일화 |
| `panic: sync: negative WaitGroup counter` | `Done()` 중복 호출, `Add()`가 고루틴 내부에 있음 | `-race` 및 코드 검사 | `wg.Add(1)`을 `go` 문 직전으로 이동 |

## A.6 코드 리뷰 체크리스트

- [ ] 새로 생성한 모든 고루틴에 대해 **누가, 언제, 어떤 신호로 종료시키는지** 설명할 수 있는가?
- [ ] `close(ch)`는 오직 한 곳(송신 소유자 또는 `wg.Wait()` 직후)에서만 호출되는가?
- [ ] `context.Context`가 함수의 첫 번째 인자이고 모든 블로킹 연산(`select`, HTTP, DB)에 전달되는가?
- [ ] `sync.Mutex`를 보유한 채로 네트워크 I/O나 채널 송수신 같은 긴 작업을 수행하지 않는가?
- [ ] `sync.Mutex`, `sync.WaitGroup`, `sync.Once`를 값으로 복사하지 않고 포인터로 전달하는가?
- [ ] `go test -race -count=20 ./...`가 로컬과 CI에서 모두 통과하는가?

## A.7 추천 자료

### 공식 문서와 블로그
- **The Go Memory Model**: `https://go.dev/ref/mem` — Go의 happens-before 규칙과 동기화 보장 정의
- **Effective Go (Concurrency)**: `https://go.dev/doc/effective_go#concurrency` — 고루틴/채널 기본 관용구
- **Go Concurrency Patterns: Pipelines and cancellation**: `https://go.dev/blog/pipelines` — 파이프라인과 `done` 채널 설계 원전
- **Go Blog — Race Detector**: `https://go.dev/doc/articles/race_detector` — `-race` 동작 원리와 한계

### 발표 자료 (영상)
- Rob Pike, *Go Concurrency Patterns* (Google I/O 2012)
- Sameer Ajmani, *Advanced Go Concurrency Patterns* (Google I/O 2013)
- Bryan C. Mills, *Rethinking Classical Concurrency Patterns* (GopherCon 2018)

### 도서
- Katherine Cox-Buday, *Concurrency in Go* (O'Reilly) — Go 동시성 패턴과 메모리 관점의 고전
- Teiva Harsanyi, *100 Go Mistakes and How to Avoid Them* (Manning) — 실무에서 자주 겪는 동시성 실수 모음

---

[◀ 이전: 18장. 실전: 동시성 웹 크롤러와 작업 큐 프로젝트](ch18-실전동시성웹크롤러와작업큐프로젝트.md) | [📖 목차](00-목차.md)
