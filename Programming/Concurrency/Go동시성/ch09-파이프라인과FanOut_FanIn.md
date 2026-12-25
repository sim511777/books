# 9장. 파이프라인과 Fan-Out/Fan-In

[◀ 이전: 8장. context 패키지와 취소 전파](ch08-context패키지와취소전파.md) | [📖 목차](00-목차.md) | [다음: 10장. 워커 풀과 세마포어 패턴 ▶](ch10-워커풀과세마포어패턴.md)

---

## 학습 목표

- 채널로 연결된 **파이프라인 단계(stage)** 의 기본 형태와 소유권 규칙을 익힌다.
- 제네릭으로 재사용 가능한 `Map`, `Filter`, `Batch`, `Merge` 스테이지를 만든다.
- Fan-Out(여러 워커에 분배)과 Fan-In(결과 병합)을 구현한다.
- 취소, 에러 전파, 순서 보장, 배압(backpressure)을 올바르게 다룬다.
- `iter.Seq`(Go 1.23 range-over-func)와 채널 파이프라인의 선택 기준을 안다.

---

## 9.1 파이프라인이란

파이프라인은 **데이터를 변환하는 단계들을 채널로 이어 붙인 구조**입니다. 유닉스의 `cat | grep | sort`와 같은 발상입니다.

```mermaid
flowchart LR
    G["생성기 (source)"] -->|chan int| S1["스테이지 1: 제곱"]
    S1 -->|chan int| S2["스테이지 2: 필터"]
    S2 -->|chan int| K["싱크 (sink)"]
```

각 스테이지는 다음 규칙을 지킵니다.

1. **입력 채널을 받아 출력 채널을 반환**한다 (`<-chan T` → `<-chan U`).
2. **출력 채널은 그 채널에 쓰는 스테이지가 만들고 닫는다.** (소유권 원칙)
3. 입력 채널이 닫힐 때까지 읽고, 끝나면 출력 채널을 닫는다.
4. 취소(`ctx.Done()`)에 반응해 즉시 빠져나온다.

이 구조의 이점은 각 단계가 독립적이고 테스트하기 쉬우며, 단계마다 동시에 실행되므로 **처리 시간이 겹쳐진다**(파이프라이닝)는 점입니다.

---

## 9.2 기본 파이프라인 (취소 없음)

먼저 가장 단순한 형태입니다.

```go
func gen(nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for _, n := range nums {
			out <- n
		}
	}()
	return out
}

func square(in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := range in {
			out <- n * n
		}
	}()
	return out
}

func main() {
	for v := range square(square(gen(1, 2, 3))) {
		fmt.Println(v)
	}
}
```

```text
1
16
81
```

이 코드는 소비자가 끝까지 읽을 때만 안전합니다. 소비자가 중간에 그만두면 상류 고루틴들이 `out <-`에서 영원히 블록됩니다. 이것이 **고루틴 누수**(12장)의 대표 원인입니다.

---

## 9.3 취소 가능한 파이프라인 (context + 제네릭)

모든 스테이지에 `ctx`를 넣고, **송신을 항상 `select`로 감쌉니다.**

```go
package pipeline

import "context"

// Source는 슬라이스를 채널로 내보낸다.
func Source[T any](ctx context.Context, items ...T) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for _, it := range items {
			select {
			case out <- it:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

// Map은 각 요소에 f를 적용한다.
func Map[In, Out any](ctx context.Context, in <-chan In, f func(In) Out) <-chan Out {
	out := make(chan Out)
	go func() {
		defer close(out)
		for v := range in {
			select {
			case out <- f(v):
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

// Filter는 조건을 만족하는 요소만 통과시킨다.
func Filter[T any](ctx context.Context, in <-chan T, pred func(T) bool) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for v := range in {
			if !pred(v) {
				continue
			}
			select {
			case out <- v:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

// Take는 처음 n개만 전달하고 종료한다.
func Take[T any](ctx context.Context, in <-chan T, n int) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for i := 0; i < n; i++ {
			select {
			case v, ok := <-in:
				if !ok {
					return
				}
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}
```

사용 예:

```go
func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel() // Take가 끝난 뒤 상류를 정리

	nums := pipeline.Source(ctx, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
	sq := pipeline.Map(ctx, nums, func(n int) int { return n * n })
	even := pipeline.Filter(ctx, sq, func(n int) bool { return n%2 == 0 })
	for v := range pipeline.Take(ctx, even, 2) {
		fmt.Println(v)
	}
}
```

```text
4
16
```

`Take`가 끝나면 `main`이 반환되며 `defer cancel()`이 상류 모든 스테이지를 깨웁니다.

> [!TIP]
> 규칙 한 줄 요약: **채널에 보내거나 받는 모든 곳에 `ctx.Done()` 분기가 있어야 한다.** 한 곳이라도 빠지면 그곳이 누수 지점이 됩니다. (위 `Map`의 `for v := range in`은 상류가 닫아 주리라 믿는 곳이므로, 상류가 ctx로 닫히는 한 안전합니다.)

---

## 9.4 Fan-Out: 한 입력을 여러 워커로

스테이지가 느리면(예: 네트워크 호출, 해시 계산) **같은 입력 채널을 여러 고루틴이 동시에 읽게** 하면 처리량이 올라갑니다. 채널은 수신자가 여럿이어도 각 값을 정확히 한 수신자에게만 전달하므로 별도 분배 로직이 필요 없습니다.

```go
// FanOut은 in을 n개 워커가 나눠 읽어 각각의 출력 채널을 반환한다.
func FanOut[In, Out any](ctx context.Context, in <-chan In, n int, f func(In) Out) []<-chan Out {
	outs := make([]<-chan Out, n)
	for i := range n {
		outs[i] = Map(ctx, in, f) // 같은 in을 n개의 Map이 공유
	}
	return outs
}
```

> [!NOTE]
> `for i := range n`은 Go 1.22의 정수 range 문법입니다.

---

## 9.5 Fan-In: 여러 채널을 하나로

```go
func Merge[T any](ctx context.Context, ins ...<-chan T) <-chan T {
	out := make(chan T)
	var wg sync.WaitGroup
	wg.Add(len(ins))
	for _, in := range ins {
		go func() {
			defer wg.Done()
			for v := range in {
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			}
		}()
	}
	// 모든 입력 소진 후 단 한 번 close
	go func() {
		wg.Wait()
		close(out)
	}()
	return out
}
```

핵심은 **`close(out)`을 `WaitGroup`으로 조율해 한 곳에서만** 하는 것입니다. 입력마다 닫으면 `panic: close of closed channel`이 납니다.

### 조합: 병렬 해시 계산

```go
func hashFile(path string) Digest { /* sha256 계산 */ return Digest{Path: path} }

type Digest struct {
	Path string
	Sum  string
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	paths := pipeline.Source(ctx, listFiles("./data")...)
	workers := pipeline.FanOut(ctx, paths, runtime.NumCPU(), hashFile)
	for d := range pipeline.Merge(ctx, workers...) {
		fmt.Printf("%s  %s\n", d.Sum, d.Path)
	}
}
```

```mermaid
flowchart LR
    P["Source: 파일 경로"] --> W1["worker 1"]
    P --> W2["worker 2"]
    P --> W3["worker N"]
    W1 --> M["Merge"]
    W2 --> M
    W3 --> M
    M --> S["Sink"]
```

---

## 9.6 순서 보장 문제

Fan-Out 후 Merge하면 **출력 순서는 입력 순서와 달라집니다.** 순서가 필요하면 선택지는 세 가지입니다.

| 방법 | 설명 | 비용 |
|------|------|------|
| 인덱스 부착 후 재정렬 | `struct{Idx int; Val T}`로 보내고 싱크에서 정렬 | 버퍼링 메모리 |
| 결과 슬롯 배열 | 입력 크기를 알 때 `results[i]`에 직접 기록 | 가장 단순 |
| 채널의 채널 | 입력 순서대로 "결과 채널"을 큐에 넣고 순서대로 대기 | 구현 복잡 |

### 인덱스 부착 + 재정렬 예

```go
type Indexed[T any] struct {
	Idx int
	Val T
}

// Reorder는 Idx 순서대로 값을 방출한다. 빠진 인덱스가 오면 대기한다.
func Reorder[T any](ctx context.Context, in <-chan Indexed[T]) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		pending := map[int]T{}
		next := 0
		for it := range in {
			pending[it.Idx] = it.Val
			for {
				v, ok := pending[next]
				if !ok {
					break
				}
				delete(pending, next)
				next++
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			}
		}
	}()
	return out
}
```

> [!WARNING]
> 느린 한 항목이 `pending` 맵을 무한정 키울 수 있습니다. 워커 수 또는 in-flight 개수를 제한해(10장의 세마포어) 메모리를 묶어 두세요.

---

## 9.7 에러 처리: 값과 에러를 함께 흘리기

채널로는 `error`를 따로 반환할 수 없으므로 **결과 구조체에 에러를 포함**하는 것이 가장 단순합니다.

```go
type Result[T any] struct {
	Val T
	Err error
}

func MapErr[In, Out any](ctx context.Context, in <-chan In,
	f func(context.Context, In) (Out, error)) <-chan Result[Out] {

	out := make(chan Result[Out])
	go func() {
		defer close(out)
		for v := range in {
			o, err := f(ctx, v)
			select {
			case out <- Result[Out]{Val: o, Err: err}:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}
```

소비 쪽 전략 두 가지:

1. **Fail-fast**: 첫 에러에서 `cancel()` 하고 종료.
2. **Collect-all**: 에러를 모아 끝에서 `errors.Join`.

```go
func collect[T any](ctx context.Context, cancel context.CancelFunc, in <-chan Result[T]) ([]T, error) {
	var vals []T
	var errs []error
	for r := range in {
		if r.Err != nil {
			errs = append(errs, r.Err)
			continue // fail-fast 원한다면 cancel(); break
		}
		vals = append(vals, r.Val)
	}
	return vals, errors.Join(errs...)
}
```

에러 전파를 더 간결하게 하려면 11장의 `errgroup`이 적합합니다.

---

## 9.8 Batch: 묶어서 처리

DB 삽입이나 API 호출은 건당보다 **배치**가 효율적입니다. 크기 또는 시간 조건 중 먼저 오는 쪽으로 방출합니다.

```go
func Batch[T any](ctx context.Context, in <-chan T, size int, maxWait time.Duration) <-chan []T {
	out := make(chan []T)
	go func() {
		defer close(out)
		buf := make([]T, 0, size)
		timer := time.NewTimer(maxWait)
		defer timer.Stop()

		flush := func() bool {
			if len(buf) == 0 {
				return true
			}
			batch := buf
			buf = make([]T, 0, size) // 새 슬라이스: 수신자와 메모리 공유 방지
			select {
			case out <- batch:
				return true
			case <-ctx.Done():
				return false
			}
		}

		for {
			select {
			case v, ok := <-in:
				if !ok {
					flush()
					return
				}
				buf = append(buf, v)
				if len(buf) >= size && !flush() {
					return
				}
			case <-timer.C:
				if !flush() {
					return
				}
				timer.Reset(maxWait)
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}
```

> [!NOTE]
> Go 1.23부터 `Timer.Reset`/`Stop`의 의미가 개선되어(채널이 비동기가 아닌 동기 형태) 예전처럼 `Stop` 후 채널을 비우는 의식이 필요 없습니다. 모듈의 `go` 지시어가 1.23 이상일 때 적용됩니다.

---

## 9.9 배압(backpressure)과 버퍼 크기

무버퍼 채널은 소비자가 느리면 생산자가 자동으로 멈춥니다. 이것이 **배압**이며 파이프라인의 안전장치입니다.

| 버퍼 선택 | 효과 | 주의 |
|----------|------|------|
| 0 (무버퍼) | 엄격한 동기, 메모리 최소 | 단계 간 결합이 단단해 처리량 변동에 민감 |
| 작은 버퍼 (워커 수 정도) | 지터 흡수 | 가장 무난한 시작점 |
| 큰 버퍼 | 처리량 변동 흡수 | **문제를 숨김**, 메모리 증가, 종료 시 유실 가능 |

> [!IMPORTANT]
> 버퍼는 성능 튜닝이 아니라 **의도된 설계값**이어야 합니다. 큐가 계속 차오른다면 버퍼를 키울 게 아니라 소비 속도를 올리거나 생산을 제한해야 합니다. 큐 길이를 `len(ch)`로 모니터링해 두세요.

---

## 9.10 Tee와 Or-Done

### Or-Done: 취소 가능한 range

외부에서 받은 채널을 읽을 때, 그 채널이 닫히지 않아도 ctx로 빠져나오게 해 주는 래퍼입니다.

```go
func OrDone[T any](ctx context.Context, in <-chan T) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for {
			select {
			case <-ctx.Done():
				return
			case v, ok := <-in:
				if !ok {
					return
				}
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			}
		}
	}()
	return out
}
```

### Tee: 같은 값을 두 곳에

```go
func Tee[T any](ctx context.Context, in <-chan T) (<-chan T, <-chan T) {
	a, b := make(chan T), make(chan T)
	go func() {
		defer close(a)
		defer close(b)
		for v := range OrDone(ctx, in) {
			ca, cb := a, b // 복사본을 nil 처리하며 둘 다 보낼 때까지 반복
			for range 2 {
				select {
				case ca <- v:
					ca = nil
				case cb <- v:
					cb = nil
				case <-ctx.Done():
					return
				}
			}
		}
	}()
	return a, b
}
```

`nil` 채널은 `select`에서 절대 선택되지 않는 성질(4장)을 이용해, 두 수신자가 모두 받을 때까지 기다립니다. 한쪽이 느리면 전체가 느려집니다.

---

## 9.11 대안: iter.Seq (Go 1.23+)

단일 고루틴에서 순차 변환만 필요하다면 채널·고루틴 없이 **이터레이터**가 더 가볍습니다.

```go
func MapSeq[In, Out any](seq iter.Seq[In], f func(In) Out) iter.Seq[Out] {
	return func(yield func(Out) bool) {
		for v := range seq {
			if !yield(f(v)) {
				return
			}
		}
	}
}

for v := range MapSeq(slices.Values([]int{1, 2, 3}), func(n int) int { return n * 2 }) {
	fmt.Println(v)
}
```

| 기준 | 채널 파이프라인 | iter.Seq |
|------|----------------|----------|
| 병렬 실행 | 가능 (단계/워커별) | 없음 (호출 스레드) |
| 오버헤드 | 고루틴 + 채널 동기화 | 함수 호출 수준 |
| 취소 | ctx 필요 | `yield`가 false 반환 시 중단 |
| 적합 | I/O 대기, CPU 병렬 | 순수 변환, 지연 평가 |

I/O가 섞이거나 단계 사이에 시간 겹침이 필요할 때만 채널을 쓰세요. "병렬이 필요 없다면 고루틴도 필요 없다."

---

## 9.12 종합 예제: URL 상태 점검 파이프라인

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"sync"
	"time"
)

type Check struct {
	URL    string
	Status int
	Took   time.Duration
	Err    error
}

func checkURL(ctx context.Context, url string) Check {
	start := time.Now()
	ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, http.MethodHead, url, nil)
	if err != nil {
		return Check{URL: url, Err: err}
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return Check{URL: url, Took: time.Since(start), Err: err}
	}
	resp.Body.Close()
	return Check{URL: url, Status: resp.StatusCode, Took: time.Since(start)}
}

func merge[T any](ctx context.Context, ins ...<-chan T) <-chan T {
	out := make(chan T)
	var wg sync.WaitGroup
	for _, in := range ins {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for v := range in {
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			}
		}()
	}
	go func() { wg.Wait(); close(out) }()
	return out
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	urls := []string{
		"https://go.dev", "https://pkg.go.dev", "https://example.com",
		"https://invalid.invalid", "https://github.com",
	}

	in := make(chan string)
	go func() {
		defer close(in)
		for _, u := range urls {
			select {
			case in <- u:
			case <-ctx.Done():
				return
			}
		}
	}()

	const workers = 3
	outs := make([]<-chan Check, workers)
	for i := range workers {
		ch := make(chan Check)
		outs[i] = ch
		go func() {
			defer close(ch)
			for u := range in {
				select {
				case ch <- checkURL(ctx, u):
				case <-ctx.Done():
					return
				}
			}
		}()
	}

	for c := range merge(ctx, outs...) {
		if c.Err != nil {
			fmt.Printf("FAIL %-28s %v\n", c.URL, c.Err)
			continue
		}
		fmt.Printf("%d  %-28s %v\n", c.Status, c.URL, c.Took.Round(time.Millisecond))
	}
}
```

```text
200  https://go.dev               118ms
200  https://example.com          143ms
FAIL https://invalid.invalid      Head "https://invalid.invalid": dial tcp: lookup invalid.invalid: no such host
200  https://pkg.go.dev           201ms
200  https://github.com           256ms
```

출력 순서는 완료 순서이며 실행마다 달라집니다.

---

## 9.13 흔한 함정 정리

| 함정 | 증상 | 해결 |
|------|------|------|
| 송신에 `ctx.Done()` 분기 누락 | 소비자 이탈 시 고루틴 누수 | 모든 송·수신을 `select`로 |
| 입력 채널을 스테이지가 닫음 | 상류 `panic: send on closed channel` | 채널은 쓰는 쪽이 닫는다 |
| Merge에서 다중 close | `close of closed channel` | `WaitGroup` 후 단일 close |
| 에러 채널 별도 운영 후 미소비 | 에러 송신에서 블록 | 결과 구조체에 에러 포함 또는 버퍼 1 |
| 큰 버퍼로 느림 해결 시도 | 메모리 증가, 종료 지연 | 병목 해소, 배압 유지 |
| 순서 가정 | 간헐적으로 순서 뒤바뀜 | 인덱스 부착/슬롯 배열 |
| 슬라이스 재사용 후 전송 | 수신 측 데이터 오염 | 전송 후에는 새 슬라이스 할당 |

---

## 요약

- 파이프라인 스테이지는 `<-chan In → <-chan Out` 함수이며, **출력 채널은 만든 쪽이 닫는다.**
- 모든 채널 연산에 `ctx.Done()`을 곁들이면 취소와 누수 방지가 동시에 해결된다.
- Fan-Out은 같은 입력 채널을 여러 워커가 읽는 것으로 충분하고, Fan-In은 `WaitGroup`으로 단일 close를 보장한다.
- 순서, 에러, 배압은 병렬화와 함께 반드시 설계해야 하는 세 가지 축이다.
- 병렬성이 필요 없는 변환은 `iter.Seq`가 더 단순하고 빠르다.

## 연습문제

1. `Map`을 확장해 `MapN(ctx, in, n, f)`로 n개 워커가 처리하면서도 **입력 순서대로** 출력하는 스테이지를 만드세요. (힌트: `Indexed` + `Reorder`, in-flight 제한)
2. 텍스트 파일 디렉터리를 순회하는 파이프라인(경로 → 읽기 → 단어 분리 → 집계)을 작성하고, `-race`로 검증하세요.
3. `Batch`에 대한 테스트를 작성해 (a) 크기 도달, (b) 시간 도달, (c) 입력 종료 시 잔여 flush, (d) ctx 취소 시 고루틴 종료를 확인하세요.
4. 9.12 예제를 `Result[T]` 기반으로 리팩터링하고, 실패 비율이 50%를 넘으면 전체를 취소하도록 하세요.

---

[◀ 이전: 8장. context 패키지와 취소 전파](ch08-context패키지와취소전파.md) | [📖 목차](00-목차.md) | [다음: 10장. 워커 풀과 세마포어 패턴 ▶](ch10-워커풀과세마포어패턴.md)
