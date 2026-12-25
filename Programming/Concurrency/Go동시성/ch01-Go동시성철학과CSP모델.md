# 1장. Go 동시성 철학과 CSP 모델

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 고루틴과 GMP 스케줄러 ▶](ch02-고루틴과GMP스케줄러.md)

---

Go를 처음 접하면 흔히 "고루틴이 가벼운 스레드다"라는 설명부터 듣게 됩니다. 틀린 말은 아니지만, Go 동시성의 진짜 강점은 **더 가벼운 스레드**가 아니라 **더 단순하게 사고할 수 있는 모델**에 있습니다. 이 장에서는 동시성과 병렬성의 차이, CSP(Communicating Sequential Processes) 모델이 Go에 어떻게 녹아 있는지 살펴보고, Go 1.22+ 기준으로 첫 동시성 프로그램을 작성해 봅니다.

## 학습 목표

- 동시성(concurrency)과 병렬성(parallelism)의 차이를 구조와 실행 관점에서 설명한다.
- CSP 모델과 "통신해서 메모리를 공유하라"는 Go의 설계 철학을 이해한다.
- `go` 키워드와 `sync.WaitGroup`으로 첫 고루틴을 안전하게 실행한다.
- Go 1.22에서 바뀐 반복 변수(loop variable) 의미론이 동시성 코드 버그를 어떻게 줄이는지 확인한다.
- 파이프라인·Fan-out/Fan-in 같은 상위 패턴이 고루틴과 채널에서 어떻게 자연스럽게 나오는지를 미리 살펴본다.

## 1.1 동시성 vs 병렬성

Go의 공동 설계자인 롭 파이크(Rob Pike)는 두 개념을 이렇게 요약했습니다.

- **동시성(Concurrency)**: 한 번에 많은 일을 **다루는(dealing with)** 것 — 프로그램의 **구조(structure)**에 관한 개념
- **병렬성(Parallelism)**: 한 번에 많은 일을 **실행하는(doing)** 것 — 프로그램의 **실행(execution)**에 관한 개념

단일 코어 CPU에서도 동시성 프로그램은 성립합니다. 네트워크 I/O를 기다리는 작업, 요청을 파싱하는 작업, 로그를 기록하는 작업을 서로 독립적인 흐름으로 분해해 두고 번갈아 진행하면 동시성입니다. 여기에 멀티 코어가 더해져 두 작업이 실제로 같은 순간에 서로 다른 코어에서 실행되면 병렬성이 됩니다.

```mermaid
flowchart LR
    subgraph C["동시성 (구조: 작업 분해)"]
        direction TB
        T1["요청 수신 흐름"]
        T2["DB 조회 흐름"]
        T3["로그 기록 흐름"]
    end

    subgraph P["병렬성 (실행: 멀티 코어)"]
        direction TB
        CPU1["CPU 0: 요청 수신 / 로그"]
        CPU2["CPU 1: DB 조회"]
    end

    C --> P
```

| 구분 | 동시성 (Concurrency) | 병렬성 (Parallelism) |
|------|----------------------|----------------------|
| 핵심 질문 | 독립적인 작업을 어떻게 구성할까? | 작업을 어떻게 동시에 빨리 끝낼까? |
| 관심사 | 설계, 구조, 상호작용, 제어 흐름 | 성능, 하드웨어 코어 활용, 처리량 |
| 단일 코어 가능 여부 | 가능 (시분할 전환) | 불가능 (최소 2개 코어 필요) |
| Go에서의 주 도구 | 고루틴, 채널, `select`, `context` | `GOMAXPROCS`, 워커 풀, 데이터 분할 |

> [!TIP]
> 동시성 설계를 잘 해 두면 병렬성은 런타임과 하드웨어가 자연스럽게 얻어다 줍니다. 반대로 병렬성만 쫓아 락을 덧대면 코어 수를 늘려도 성능이 오르지 않는 코드가 됩니다.

## 1.2 CSP 모델과 Go의 철학

전통적인 스레드 기반 언어는 보통 **공유 메모리 + 락(mutex, condition variable)**으로 협력합니다. 여러 스레드가 같은 변수나 자료구조를 읽고 쓰되, 충돌을 막기 위해 락을 겁니다.

Go는 토니 호어(Tony Hoare)가 1978년에 제안한 **CSP(Communicating Sequential Processes)** 모델에서 영감을 받았습니다. 핵심 아이디어는 단순합니다.

1. 각 작업은 순차적으로 실행되는 독립 프로세스(Go에서는 **고루틴**)다.
2. 프로세스는 공유 메모리를 직접 건드리는 대신 **채널(channel)**을 통해 메시지를 주고받으며 협력한다.

이 철학을 Go 커뮤니티에서는 다음 한 문장으로 압축합니다.

> *"Don't communicate by sharing memory; share memory by communicating."*
> (메모리를 공유해서 통신하지 말고, 통신해서 메모리를 공유하라.)

| 비교 항목 | 공유 메모리 모델 | CSP (메시지 패싱) 모델 |
|-----------|------------------|------------------------|
| 협력 방식 | 같은 변수를 여러 스레드가 접근 | 채널로 데이터 소유권/값 전달 |
| 동기화 도구 | Mutex, RWMutex, Semaphore | 채널 송수신, `select` |
| 흔한 버그 | 락 누락(데이터 레이스), 락 순서 역전 | 채널 미종료(고루틴 누수), 데드락 |
| 적합한 상황 | 캐시, 카운터, 인메모리 상태 맵 | 파이프라인, 작업 분배, 이벤트 흐름 |

> [!IMPORTANT]
> Go가 "락을 절대 쓰지 말라"고 말하는 것은 아닙니다. **데이터의 소유권을 넘기거나 작업 흐름을 조율할 때는 채널**이 깔끔하고, **단순한 내부 상태(카운터, 맵, 캐시)를 보호할 때는 `sync.Mutex`나 `sync/atomic`**이 더 단순하고 빠릅니다. 이 책의 5~7장에서 두 접근법의 경계를 명확히 다룹니다.

## 1.3 첫 고루틴과 Go 1.22+ 반복 변수 의미론

함수 호출 앞에 `go` 키워드만 붙이면 새로운 고루틴이 실행됩니다. 하지만 `main` 함수가 반환되면 프로그램 전체가 즉시 종료되므로, 자식 고루틴이 끝날 때까지 기다려야 합니다.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func fetch(id int) {
	time.Sleep(50 * time.Millisecond)
	fmt.Printf("작업 %d 완료\n", id)
}

func main() {
	var wg sync.WaitGroup

	for i := range 5 { // Go 1.22+: for range int
		wg.Add(1)
		go func() {
			defer wg.Done()
			fetch(i)
		}()
	}

	wg.Wait()
	fmt.Println("모든 작업 종료")
}
```

실행 결과 (출력 순서는 스케줄링에 따라 매번 달라질 수 있습니다):

```text
작업 4 완료
작업 1 완료
작업 0 완료
작업 3 완료
작업 2 완료
모든 작업 종료
```

위 코드에서 주목할 **Go 1.22의 핵심 변경점**이 두 가지 있습니다.

1. **`for i := range 5`**: 정수 범위 순회 문법이 추가되어 반복 코드가 간결해졌습니다.
2. **반복 변수(loop variable) per-iteration 의미론**: Go 1.21 이전에는 `i`가 루프 전체에서 단 하나의 변수를 재사용했기 때문에, 고루틴 클로저가 `i`를 캡처하면 대부분 마지막 값(`5`)만 출력되는 유명한 버그가 발생했습니다. Go 1.22부터는 `go.mod`의 `go` 버전이 `1.22` 이상이면 **반복마다 새로운 `i` 인스턴스**가 만들어집니다.

```text
Go 1.21 이전 출력 (버그 사례):
  작업 5 완료
  작업 5 완료
  작업 5 완료
  작업 5 완료
  작업 5 완료

Go 1.22+ 출력:
  0, 1, 2, 3, 4가 중복 없이 각각 한 번씩 출력됨
```

> [!WARNING]
> Go 1.22 이상 컴파일러를 사용하더라도 `go.mod`에 `go 1.21` 이하가 적혀 있으면 하위 호환성을 위해 옛날 반복 변수 의미론으로 컴파일됩니다. 팀 프로젝트에서는 `go.mod` 버전을 먼저 확인하고, 라이브러리 코드라면 여전히 함수 인자로 명시적 전달(`go func(id int) { ... }(i)`)하는 것도 안전한 습관입니다.

## 1.4 동시성 구조 미리보기: 파이프라인

CSP 모델의 진짜 힘은 **고루틴과 채널을 조합해 조립식 구조**를 만들 때 드러납니다. 아래 그림은 데이터를 생성(Generator)하고, 여러 워커로 분산 처리(Fan-out)한 뒤, 결과를 하나로 합쳐(Fan-in) 소비(Consumer)하는 전형적인 Go 파이프라인입니다.

![파이프라인 Fan-out Fan-in과 취소 전파](images/go-pipeline-fanout-fanin.svg)

다음은 이 아이디어를 최소 코드로 표현한 첫 예제입니다. (취소 전파와 `context` 결합은 8장과 9장에서 본격적으로 다룹니다.)

```go
package main

import "fmt"

func generate(nums ...int) <-chan int {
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
	in := generate(1, 2, 3, 4, 5)
	out := square(in)

	for v := range out {
		fmt.Println(v)
	}
}
```

```text
1
4
9
16
25
```

각 단계는 `<-chan int`를 받아 `<-chan int`를 돌려주는 순수한 파이프처럼 동작합니다. `generate`와 `square`는 서로의 내부 구현을 전혀 모르며, 오직 채널을 통해서만 통신합니다.

## 1.5 순차 실행 vs 동시 실행 실전 비교

고루틴이 실제로 어떤 체감 차이를 만드는지, 각각 `80ms`가 걸리는 I/O 작업 5개를 순차 실행과 동시 실행으로 비교해 봅니다.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func simulateIO(id int) int {
	time.Sleep(80 * time.Millisecond)
	return id * 10
}

func runSequential(n int) (int, time.Duration) {
	start := time.Now()
	total := 0
	for i := range n {
		total += simulateIO(i)
	}
	return total, time.Since(start)
}

func runConcurrent(n int) (int, time.Duration) {
	start := time.Now()
	results := make(chan int, n)
	var wg sync.WaitGroup

	for i := range n {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results <- simulateIO(i)
		}()
	}

	wg.Wait()
	close(results)

	total := 0
	for v := range results {
		total += v
	}
	return total, time.Since(start)
}

func main() {
	seqTotal, seqDur := runSequential(5)
	conTotal, conDur := runConcurrent(5)
	fmt.Printf("순차 실행: 합계=%d, 소요=%v\n", seqTotal, seqDur.Round(time.Millisecond))
	fmt.Printf("동시 실행: 합계=%d, 소요=%v\n", conTotal, conDur.Round(time.Millisecond))
}
```

```text
순차 실행: 합계=100, 소요=402ms
동시 실행: 합계=100, 소요=81ms
```

단일 코어 환경에서도 다섯 개의 대기 시간이 겹쳐 실행되므로 전체 소요 시간이 약 5분의 1로 줄어듭니다. 이것이 바로 동시성이 I/O 중심 백엔드 서버에서 큰 효과를 내는 이유입니다.

## 1.6 Go 고루틴 vs OS 스레드

왜 Go는 이런 구조를 부담 없이 수만 개씩 띄울 수 있을까요? OS 스레드와 고루틴의 비용 차이를 비교해 보면 금방 이해됩니다.

| 항목 | OS 스레드 | 고루틴 (Goroutine) |
|------|-----------|---------------------|
| 초기 스택 크기 | 보통 1~8 MB (고정) | 약 2 KB (필요 시 동적 성장/축소) |
| 생성/종료 비용 | 커널 개입 필요 (수십 µs) | 유저 공간 처리 (수백 ns) |
| 컨텍스트 스위칭 | 커널 모드 전환, 레지스터 전체 저장 | Go 런타임 스케줄러가 유저 공간에서 전환 |
| 수만 개 동시 실행 | 메모리 고갈 위험 | 수십만 개도 현실적으로 가능 |
| 관리 주체 | 운영체제 커널 | Go 런타임 (GMP 스케줄러) |

다음 장(2장)에서는 이 가벼운 고루틴이 실제로 CPU 코어 위에서 어떻게 스케줄링되는지 **GMP 스케줄러**를 해부합니다.

## 1.7 흔한 실수

| 실수 | 증상 | 해결 |
|------|------|------|
| `main`에서 고루틴 완료 대기 누락 | 일부 또는 전체 출력이 안 나옴 | `sync.WaitGroup`이나 채널로 종료 동기화 |
| 대기 용도로 `time.Sleep` 사용 | 느리거나, 부하 시 조기 종료(플레이키) | 명시적 동기화(`WaitGroup`, 채널) 사용 |
| `go.mod` 버전이 1.21 이하인데 1.22 loopvar 가정 | 모든 고루틴이 마지막 반복 값 참조 | `go.mod`를 `go 1.22` 이상으로 올리거나 인자로 전달 |
| "채널이 만능"이라고 믿고 모든 상태를 채널화 | 코드가 과도하게 복잡해지고 느려짐 | 단순 상태 보호는 `sync.Mutex`/`atomic` 고려 |
| 동시성으로 실행했으니 순서가 유지될 것이라 가정 | 비결정적 출력/결과 버그 | 순서가 필요하면 인덱스를 함께 전달하거나 파이프라인에서 정렬 |

## 요약

- **동시성**은 독립적인 작업을 구성하는 **구조**이고, **병렬성**은 멀티 코어에서 동시에 **실행**하는 것이다.
- Go는 **CSP 모델**을 기반으로 채널을 통해 메시지를 주고받으며 협력하도록 유도한다.
- 고루틴은 수 KB의 초기 스택과 유저 공간 스케줄링 덕분에 OS 스레드보다 훨씬 가볍다.
- Go 1.22+에서는 `for range int`와 반복 변수 per-iteration 의미론으로 흔한 클로저 캡처 버그가 크게 줄었다.
- 단순한 `go` + `WaitGroup`에서 시작해, 채널로 파이프라인을 합성하는 사고방식이 Go 동시성의 핵심이다.

## 연습문제

1. **동시성 vs 병렬성 실험**: `for range 10`으로 각 작업이 `100ms` 대기(`time.Sleep`)하는 고루틴 10개를 순차 실행할 때와 고루틴으로 실행할 때의 총 소요 시간을 `time.Since`로 비교하세요.
2. **loopvar 확인**: `go.mod`를 `go 1.22` 이상으로 둔 상태에서, 1.3절 예제를 `go func() { fmt.Println(i) }()`로 실행해 보고 결과를 확인하세요. 인자로 전달하는 버전과도 비교해 보세요.
3. **3단계 파이프라인 작성**: 1.4절 예제에 `filterEven(in <-chan int) <-chan int` 단계를 추가해, 짝수만 걸러 제곱한 결과를 출력하는 파이프라인을 완성하세요.
4. **레이스 감지기 첫 경험**: 전역 변수 `count := 0`을 1,000개의 고루틴에서 동시에 `count++` 한 뒤 `go run -race .`로 실행해 데이터 레이스 리포트를 직접 확인하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 고루틴과 GMP 스케줄러 ▶](ch02-고루틴과GMP스케줄러.md)
