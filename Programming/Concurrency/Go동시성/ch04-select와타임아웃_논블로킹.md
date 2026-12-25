# 4장. select와 타임아웃, 논블로킹 패턴

[◀ 이전: 3장. 채널 기초와 방향성](ch03-채널기초와방향성.md) | [📖 목차](00-목차.md) | [다음: 5장. sync 패키지 ▶](ch05-sync패키지_Mutex_RWMutex_WaitGroup.md)

---

3장에서 채널 하나를 사용하는 방법을 배웠다면, 이번 장에서는 **여러 채널을 동시에 기다리는** 방법을 다룹니다. `select`는 Go 동시성 모델의 핵심 제어 구조이며, 타임아웃·취소·논블로킹 송수신·다중 이벤트 소스 결합 등 실무 동시성 코드의 대부분이 `select` 위에서 만들어집니다.

## 학습 목표

- `select` 문의 동작 규칙(준비된 case 선택, 무작위성, 블로킹)을 이해한다.
- `time.After`, `time.NewTimer`, `time.Ticker`로 타임아웃과 주기 작업을 구현한다.
- `default`를 이용한 논블로킹 송수신과 그 위험(busy loop)을 구분한다.
- `nil` 채널을 이용해 case를 동적으로 비활성화하는 기법을 익힌다.
- `select` 기반 종료 신호, 하트비트, 우선순위 처리 패턴을 작성한다.

## 4.1 select의 기본 문법과 동작 규칙

`select`는 `switch`와 비슷하게 생겼지만 각 `case`가 **채널 연산**(송신 또는 수신)이라는 점이 다릅니다.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	a := make(chan string)
	b := make(chan string)

	go func() { time.Sleep(100 * time.Millisecond); a <- "A 도착" }()
	go func() { time.Sleep(50 * time.Millisecond); b <- "B 도착" }()

	for range 2 {
		select {
		case msg := <-a:
			fmt.Println(msg)
		case msg := <-b:
			fmt.Println(msg)
		}
	}
}
```

```text
B 도착
A 도착
```

### 평가 규칙

1. `select`에 진입하면 모든 case의 채널 표현식과 송신 값이 **한 번씩, 소스 순서대로** 평가됩니다.
2. 진행 가능한(ready) case가 하나도 없고 `default`도 없으면 고루틴은 **블록**됩니다.
3. 진행 가능한 case가 여럿이면 런타임이 **균등한 의사 난수**로 하나를 고릅니다. 소스 순서는 우선순위가 아닙니다.
4. `default`가 있고 ready case가 없으면 즉시 `default`가 실행됩니다.
5. 선택된 case 하나만 실행되고 `select`는 종료됩니다. 반복하려면 `for`로 감쌉니다.

```mermaid
flowchart TD
    A[select 진입] --> B[모든 채널/값 평가]
    B --> C{ready case 존재?}
    C -- 하나 이상 --> D[무작위로 하나 선택 후 실행]
    C -- 없음 --> E{default 있음?}
    E -- 예 --> F[default 실행]
    E -- 아니오 --> G[고루틴 블록, 대기열 등록]
    G --> H[어느 채널이든 준비되면 깨어나 실행]
```

> **참고**: 빈 `select {}`는 영원히 블록됩니다. 메인 고루틴을 살려 두는 용도로 간혹 쓰이지만, 대부분 `signal.NotifyContext` 같은 명시적 종료 신호가 더 낫습니다.

### 무작위 선택 확인하기

```go
func main() {
	c1 := make(chan int, 1000)
	c2 := make(chan int, 1000)
	for range 1000 {
		c1 <- 1
		c2 <- 2
	}
	count := map[int]int{}
	for range 1000 {
		select {
		case v := <-c1:
			count[v]++
		case v := <-c2:
			count[v]++
		}
	}
	fmt.Println(count)
}
```

```text
map[1:512 2:488]
```

두 case가 거의 반반으로 선택됩니다. 이 공정성은 **기아(starvation) 방지**에 도움이 되지만, 우선순위를 직접 표현하지는 못합니다(4.7절 참고).

## 4.2 타임아웃 패턴

### time.After

가장 간단한 타임아웃은 `time.After`입니다. 지정 시간 후에 값이 도착하는 채널(`<-chan time.Time`)을 반환합니다.

```go
func fetch(ch <-chan string) (string, error) {
	select {
	case v := <-ch:
		return v, nil
	case <-time.After(2 * time.Second):
		return "", fmt.Errorf("fetch: 시간 초과")
	}
}
```

### time.After의 주의점

Go 1.23 이전에는 `time.After`가 만든 타이머가 **발화 전까지 GC되지 않아**, 루프 안에서 반복 호출하면 메모리가 쌓였습니다. Go 1.23부터는 참조되지 않는 타이머가 발화 전에도 회수되도록 개선되어 문제가 크게 줄었습니다. 그래도 다음 이유로 루프에서는 `time.NewTimer`가 여전히 권장됩니다.

- 타이머를 재사용(`Reset`)하여 할당을 줄일 수 있다.
- 명시적으로 `Stop`하여 의도를 드러낸다.
- 구버전 Go(`go.mod`의 `go 1.22` 이하 동작)와의 호환성을 유지한다.

```go
func consume(in <-chan int, idle time.Duration) {
	timer := time.NewTimer(idle)
	defer timer.Stop()

	for {
		select {
		case v, ok := <-in:
			if !ok {
				return
			}
			fmt.Println("받음:", v)
			// 활동이 있었으므로 타이머 재설정
			if !timer.Stop() {
				select {
				case <-timer.C:
				default:
				}
			}
			timer.Reset(idle)
		case <-timer.C:
			fmt.Println("유휴 시간 초과, 종료")
			return
		}
	}
}
```

> **Go 1.23 변경**: 모듈의 `go` 버전이 1.23 이상이면 `Timer.Reset`/`Stop` 이후 stale 값이 채널에 남지 않으므로 위의 "채널 비우기" 코드가 불필요해집니다. 하지만 라이브러리 코드는 하위 호환을 위해 방어적으로 작성하는 경우가 많습니다.

### 전체 작업 데드라인 vs 단계별 타임아웃

`select` 안에서 `time.After`를 쓰면 **한 번의 대기**에 대한 타임아웃입니다. 전체 작업에 대한 데드라인은 `context.WithTimeout`(8장)이 더 적합합니다.

| 요구 | 권장 도구 |
|------|-----------|
| 단일 채널 수신 대기 제한 | `select` + `time.After` |
| 반복 루프에서 유휴 감지 | `time.Timer` + `Reset` |
| 호출 체인 전체의 데드라인/취소 | `context.WithTimeout` |
| 주기적 실행 | `time.Ticker` |

## 4.3 논블로킹 송수신 (default)

`default`를 추가하면 `select`가 블록되지 않습니다.

```go
// 논블로킹 수신
select {
case v := <-ch:
	fmt.Println("받음", v)
default:
	fmt.Println("지금은 데이터 없음")
}

// 논블로킹 송신
select {
case ch <- 42:
	fmt.Println("전송 성공")
default:
	fmt.Println("가득 참, 버리기")
}
```

### 실무 활용: 부하 차단(Load Shedding)

버퍼가 가득 찼을 때 요청을 대기시키지 않고 즉시 거절하는 전략입니다.

```go
type Server struct {
	queue chan Job
}

var ErrBusy = errors.New("서버 과부하")

func (s *Server) Submit(j Job) error {
	select {
	case s.queue <- j:
		return nil
	default:
		return ErrBusy // 호출자가 429 응답 등으로 처리
	}
}
```

### 실무 활용: 최신 값만 유지하는 채널

```go
// 버퍼 1짜리 채널에서 오래된 값을 버리고 최신 값을 넣는다.
func publishLatest(ch chan int, v int) {
	for {
		select {
		case ch <- v:
			return
		default:
			select {
			case <-ch: // 오래된 값 제거
			default:
			}
		}
	}
}
```

### busy loop 함정

```go
// 나쁜 예: CPU 100%
for {
	select {
	case v := <-ch:
		handle(v)
	default:
		// 아무것도 안 함 → 무한 스핀
	}
}
```

`default`가 있는 `select`를 빈 루프에서 돌리면 CPU를 계속 소모합니다. 대기가 필요하면 `default`를 **제거**하여 블록시키거나, 다른 유용한 작업을 `default`에서 수행하세요.

```go
// 좋은 예: default에서 실제 다른 일을 한다
for {
	select {
	case v := <-ch:
		handle(v)
	default:
		if !doBackgroundWork() {
			time.Sleep(10 * time.Millisecond)
		}
	}
}
```

## 4.4 Ticker로 주기 작업 만들기

```go
func heartbeat(ctx context.Context, interval time.Duration) {
	t := time.NewTicker(interval)
	defer t.Stop() // 반드시 Stop

	for {
		select {
		case <-ctx.Done():
			fmt.Println("heartbeat 종료:", ctx.Err())
			return
		case now := <-t.C:
			fmt.Println("tick", now.Format("15:04:05.000"))
		}
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 350*time.Millisecond)
	defer cancel()
	heartbeat(ctx, 100*time.Millisecond)
}
```

```text
tick 09:00:00.100
tick 09:00:00.200
tick 09:00:00.300
heartbeat 종료: context deadline exceeded
```

`Ticker`의 채널은 버퍼 1이며, 소비자가 느리면 틱이 **드롭**됩니다. 모든 틱을 처리해야 하는 정밀 스케줄러는 `Ticker`가 아니라 다음 실행 시각을 직접 계산하세요.

> **주의**: `time.Tick`은 Stop할 수 없는 ticker를 반환합니다. Go 1.23 이전에는 누수의 원인이었으니, 장기 실행 코드에서는 `NewTicker`를 사용하세요.

## 4.5 nil 채널로 case 비활성화하기

`nil` 채널에 대한 송수신은 영원히 블록됩니다. `select`에서는 이 성질을 이용해 **특정 case를 동적으로 끌** 수 있습니다.

두 채널을 병합하되, 하나가 닫히면 그 case를 비활성화하는 예제입니다.

```go
func merge(a, b <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for a != nil || b != nil {
			select {
			case v, ok := <-a:
				if !ok {
					a = nil // 이 case는 이제 영원히 선택되지 않음
					continue
				}
				out <- v
			case v, ok := <-b:
				if !ok {
					b = nil
					continue
				}
				out <- v
			}
		}
	}()
	return out
}
```

만약 `a = nil` 처리를 하지 않으면 닫힌 채널은 항상 ready이므로 `select`가 제로값을 무한히 수신하는 **스핀 버그**가 생깁니다.

### 송신 case 켜고 끄기

```go
func batcher(in <-chan int, out chan<- []int) {
	var batch []int
	for {
		var sendCh chan<- []int // nil이면 송신 case 비활성
		if len(batch) >= 3 {
			sendCh = out
		}
		select {
		case v, ok := <-in:
			if !ok {
				if len(batch) > 0 {
					out <- batch
				}
				close(out)
				return
			}
			batch = append(batch, v)
		case sendCh <- batch:
			batch = nil
		}
	}
}
```

## 4.6 종료 신호와 취소 처리

고루틴을 안전하게 종료하는 전통적 방법은 `done` 채널을 `select`에서 감시하는 것입니다. 오늘날에는 `context.Context`가 표준이지만 원리는 동일합니다.

```go
func worker(ctx context.Context, id int, jobs <-chan int, results chan<- string) {
	for {
		select {
		case <-ctx.Done():
			return
		case j, ok := <-jobs:
			if !ok {
				return
			}
			// 결과 송신 중에도 취소를 감시해야 누수가 없다
			select {
			case results <- fmt.Sprintf("worker %d: job %d", id, j):
			case <-ctx.Done():
				return
			}
		}
	}
}
```

> **핵심 규칙**: 블로킹될 수 있는 모든 채널 연산(특히 송신)은 취소 case와 함께 `select`로 감싸세요. 소비자가 사라졌는데 생산자가 송신에서 영원히 대기하는 것이 가장 흔한 고루틴 누수 원인입니다(12장).

### 닫힌 done 채널의 브로드캐스트

`close(done)`은 대기 중인 **모든** 수신자를 동시에 깨웁니다. 값을 하나씩 보내는 방식과 달리 N명에게 알릴 때 적합합니다.

```go
done := make(chan struct{})
var wg sync.WaitGroup
for i := range 3 {
	wg.Add(1)
	go func() {
		defer wg.Done()
		<-done
		fmt.Println("worker", i, "종료")
	}()
}
close(done)
wg.Wait()
```

## 4.7 우선순위가 필요한 select

`select`는 균등 무작위이므로 "종료 신호를 먼저 확인"하려면 **중첩 select**를 사용합니다.

```go
func loop(quit <-chan struct{}, high, low <-chan Task) {
	for {
		// 1단계: 종료 신호 우선
		select {
		case <-quit:
			return
		default:
		}
		// 2단계: 높은 우선순위 먼저
		select {
		case t := <-high:
			t.Run()
			continue
		default:
		}
		// 3단계: 모두 대기
		select {
		case <-quit:
			return
		case t := <-high:
			t.Run()
		case t := <-low:
			t.Run()
		}
	}
}
```

완벽한 엄격 우선순위는 아니지만(2단계와 3단계 사이에 경쟁이 있음) 대부분의 실무 요구를 만족합니다.

## 4.8 응용: 타임아웃이 있는 요청과 재시도

```go
type Result struct {
	Body string
	Err  error
}

func callWithTimeout(timeout time.Duration, fn func() (string, error)) (string, error) {
	ch := make(chan Result, 1) // 버퍼 1: 타임아웃 후에도 고루틴이 누수되지 않음
	go func() {
		body, err := fn()
		ch <- Result{body, err}
	}()

	select {
	case r := <-ch:
		return r.Body, r.Err
	case <-time.After(timeout):
		return "", errors.New("timeout")
	}
}

func retry(attempts int, timeout time.Duration, fn func() (string, error)) (string, error) {
	var lastErr error
	for i := range attempts {
		body, err := callWithTimeout(timeout, fn)
		if err == nil {
			return body, nil
		}
		lastErr = err
		backoff := time.Duration(1<<i) * 100 * time.Millisecond
		time.Sleep(backoff)
	}
	return "", fmt.Errorf("모든 시도 실패: %w", lastErr)
}
```

`ch`를 **버퍼 1**로 만든 점이 중요합니다. 버퍼가 없다면 타임아웃 이후 `fn`이 끝났을 때 송신이 영원히 블록되어 고루틴이 누수됩니다. 단, 이 방식은 `fn` 자체를 중단시키지는 못합니다. 진정한 취소는 `fn`이 `context`를 받아 협력적으로 종료할 때 가능합니다.

## 4.9 흔한 실수

| 실수 | 증상 | 해결 |
|------|------|------|
| 루프 안의 `time.After` 남발 | 메모리 증가(구버전), 불필요한 할당 | `time.NewTimer` + `Reset` |
| `default`만 있는 빈 루프 | CPU 100% | `default` 제거 또는 sleep/작업 수행 |
| 닫힌 채널을 nil 처리하지 않음 | 제로값 무한 수신 | `ch = nil`로 case 비활성화 |
| 송신에 취소 case 누락 | 고루틴 누수 | 송신도 `select`로 감싸기 |
| 타임아웃용 채널이 비버퍼 | 타임아웃 후 고루틴 영구 블록 | 버퍼 1 사용 |
| `Ticker.Stop()` 누락 | 타이머 리소스 낭비 | `defer t.Stop()` |
| case 순서가 우선순위라 착각 | 의도와 다른 처리 순서 | 중첩 select |

## 요약

- `select`는 ready 상태인 case 중 **무작위로 하나**를 실행하며, 없으면 `default` 또는 블로킹.
- 타임아웃은 `time.After`(단발), `time.Timer`(반복/재사용), `context`(전체 데드라인)를 용도에 맞게 쓴다.
- `default`는 논블로킹 송수신·부하 차단에 유용하지만 빈 루프에서는 busy loop를 만든다.
- 닫힌 채널을 `nil`로 바꾸면 해당 case가 비활성화된다.
- 모든 블로킹 송수신에는 취소 경로(`ctx.Done()` 등)를 함께 둔다.
- 우선순위는 중첩 `select`로 근사한다.

## 연습문제

1. **타임아웃 래퍼**: 제네릭 함수 `func WithTimeout[T any](d time.Duration, fn func() T) (T, error)`를 작성하세요. 타임아웃 후 고루틴이 누수되지 않도록 채널 버퍼를 설계하고, `go test -race`로 확인하세요.
2. **채널 병합 확장**: 4.5절의 `merge`를 가변 인자 `merge(chans ...<-chan int)`로 확장하세요. `reflect.Select`를 쓰는 방법과 팬인 고루틴 방식의 장단점을 비교하세요.
3. **유휴 감지기**: 마지막 메시지 이후 5초 동안 입력이 없으면 "idle" 이벤트를 발생시키는 모니터를 `time.Timer`와 `Reset`으로 구현하세요. Go 1.22와 1.23 동작 차이를 주석으로 설명하세요.
4. **우선순위 큐 소비자**: 종료 > 긴급 > 일반 순서로 처리하는 소비자를 구현하고, 일반 큐에 계속 부하를 주어도 긴급 작업이 먼저 처리되는지 테스트로 검증하세요.

---

[◀ 이전: 3장. 채널 기초와 방향성](ch03-채널기초와방향성.md) | [📖 목차](00-목차.md) | [다음: 5장. sync 패키지 ▶](ch05-sync패키지_Mutex_RWMutex_WaitGroup.md)
