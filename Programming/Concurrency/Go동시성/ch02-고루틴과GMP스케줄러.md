# 2장. 고루틴과 GMP 스케줄러

[◀ 이전: 1장. Go 동시성 철학과 CSP 모델](ch01-Go동시성철학과CSP모델.md) | [📖 목차](00-목차.md) | [다음: 3장. 채널 기초와 방향성 ▶](ch03-채널기초와방향성.md)

---

1장에서 고루틴이 OS 스레드보다 훨씬 가볍다는 사실을 확인했습니다. 그렇다면 수만 개의 고루틴은 도대체 어떻게 제한된 수의 CPU 코어 위에서 효율적으로 돌아갈까요? 이 장에서는 Go 런타임의 심장인 **GMP 스케줄러**의 구조, 워크 스틸링(work stealing), 시스템 콜 처리, 선점(preemption), 그리고 실무에서 자주 만지는 `GOMAXPROCS` 설정을 깊이 있게 살펴봅니다.

## 학습 목표

- 고루틴 스택이 2 KB에서 시작해 동적으로 성장·축소되는 원리를 이해한다.
- G(Goroutine), M(Machine/OS Thread), P(Processor)의 역할과 협력 구조를 설명한다.
- 로컬 큐, 전역 큐, `runnext`, 워크 스틸링의 스케줄링 우선순위를 파악한다.
- 협력적 선점과 Go 1.14+ 비동기 선점의 차이를 안다.
- `GOMAXPROCS`와 컨테이너 CPU 제한 환경에서의 주의사항을 익힌다.

## 2.1 고루틴의 내부 구조와 스택 성장

Go 런타임에서 하나의 고루틴은 `runtime.g` 구조체로 표현됩니다. 그 안에는 실행 스택 포인터, 현재 상태(`_Grunnable`, `_Grunning`, `_Gwaiting` 등), 패닉/디퍼 목록, 채널 대기 정보 등이 들어 있습니다.

OS 스레드가 보통 1~8 MB의 고정 스택을 미리 예약하는 것과 달리, 고루틴은 **약 2 KB의 연속 스택(contiguous stack)**으로 시작합니다.

- 함수 호출 시 스택이 부족해지면 런타임이 기존 크기의 **2배 크기로 새 스택을 할당**합니다.
- 기존 스택의 데이터를 새 스택으로 복사하고, 스택 내부 포인터를 갱신합니다.
- 반대로 가비지 컬렉션(GC) 시점에 스택 사용량이 크게 줄어든 것이 확인되면 절반으로 축소해 메모리를 돌려줍니다.

> [!NOTE]
> 고루틴 스택은 힙 영역에 할당되며 필요할 때마다 동적으로 이동합니다. 따라서 C/C++처럼 스택 변수의 주소를 외부에 장기간 캐싱하거나 포인터 산술에 기대는 것은 Go의 메모리 안전 모델과 맞지 않습니다.

## 2.2 GMP 스케줄러 아키텍처

Go 스케줄러는 **M:N 스케줄러**입니다. M개의 OS 스레드 위에 N개의 고루틴을 올려 실행하되, 그 사이에 **P(Processor)**라는 논리적 실행 컨텍스트를 두어 경합을 줄입니다.

![Go GMP 스케줄러 구조](images/go-gmp-scheduler.svg)

| 구성 요소 | 이름 | 역할 | 개수 |
|-----------|------|------|------|
| **G** | Goroutine | 실행할 Go 코드, 스택, 현재 실행 상태를 담은 경량 실행 단위 | 수개 ~ 수십만 개 |
| **M** | Machine (OS Thread) | 실제로 CPU 코어에서 코드를 실행하는 OS 스레드 | 필요에 따라 증감 (기본 한도 10,000) |
| **P** | Processor | Go 코드를 실행하기 위한 논리적 자원(로컬 실행 큐, 메모리 캐시 `mcache` 보유) | `GOMAXPROCS` 값 (기본값: CPU 코어 수) |

핵심 불변식은 단순합니다.

- **G가 Go 코드를 실행하려면 반드시 P에 연결된 M 위에 올라가야 합니다.**
- 하나의 P에는 한 순간에 **최대 하나의 M**만 붙을 수 있습니다.
- M이 P 없이 존재할 수는 있습니다(예: 블로킹 시스템 콜 실행 중). 하지만 그 상태에서는 다른 고루틴을 실행할 수 없습니다.

## 2.3 로컬 큐, 전역 큐, 워크 스틸링

만약 모든 고루틴이 단 하나의 전역 큐를 공유한다면, 고루틴을 꺼낼 때마다 전역 뮤텍스를 잡아야 하므로 코어 수가 많아질수록 심각한 병목이 생깁니다. Go는 이를 해결하기 위해 **분산 큐 + 워크 스틸링**을 사용합니다.

1. **로컬 실행 큐 (LRQ)**: 각 P는 크기 **256**의 락-프리(lock-free)에 가까운 로컬 큐를 가집니다.
2. **`runnext` 슬롯**: P마다 방금 생성되거나 깨어난 고루틴 1개를 담아 즉시 실행하는 우선 슬롯입니다. 생산자-소비자 패턴에서 캐시 지역성(locality)을 높입니다.
3. **전역 실행 큐 (GRQ)**: 로컬 큐가 가득 찼거나 스케줄러가 균형을 맞출 때 사용하는 공용 큐입니다.

### M이 다음 G를 찾는 순서

```mermaid
flowchart TD
    A[P가 실행할 다음 G 탐색] --> B{61틱마다 한 번인가?}
    B -- 예 --> C[전역 큐 GRQ 확인 - 기아 방지]
    B -- 아니오 --> D{runnext 슬롯에 G 있음?}
    C --> D
    D -- 예 --> E[runnext의 G 실행]
    D -- 아니오 --> F{로컬 큐 LRQ에 G 있음?}
    F -- 예 --> G[LRQ에서 꺼내 실행]
    F -- 아니오 --> H[GRQ 확인]
    H --> I{여전히 없음?}
    I -- 예 --> J[네트워크 폴러 확인]
    J --> K[다른 P의 LRQ 절반 스틸링]
    K --> L[작업이 없으면 M 파킹]
```

> [!TIP]
> 매 **61번째 스케줄링 틱**마다 전역 큐를 먼저 확인하는 이유는 기아(starvation) 방지입니다. 두 고루틴이 서로를 계속 `runnext`로 깨우며 핑퐁하더라도 전역 큐에 대기 중인 다른 고루틴이 영원히 밀리지 않도록 보장합니다.

### 블로킹 시스템 콜 vs 네트워크 I/O

고루틴이 멈추는 상황은 크게 두 가지로 다르게 처리됩니다.

- **네트워크 I/O (소켓 읽기/쓰기 등)**: Go 런타임은 **네트워크 폴러(netpoller)**(Linux `epoll`, macOS `kqueue`, Windows `IOCP`)를 사용합니다. 대기 중인 G를 netpoller에 맡기고 M과 P는 즉시 다른 G를 실행합니다. 스레드 낭비가 거의 없습니다.
- **블로킹 시스템 콜 (일반 파일 I/O, CGO 등)**: M이 커널 안에서 묶여 돌아오지 않으므로, **sysmon** 백그라운드 모니터가 P를 해당 M에서 분리(handoff)해 다른 유휴 M에 붙여 나머지 고루틴이 멈추지 않도록 합니다.

## 2.4 협력적 선점과 비동기 선점

Go 초기 버전은 함수 프롤로그(스택 체크 지점)에서만 스케줄러가 개입하는 **협력적 선점**을 사용했습니다. 그래서 함수 호출이 전혀 없는 빡빡한 `for {}` 무한 루프는 P 하나를 독점해 GC 정지 시간(STW)을 길게 만들었습니다.

**Go 1.14부터**는 **비동기 선점(asynchronous preemption)**이 도입되었습니다.

- `sysmon`이 한 고루틴이 **10ms 이상** 계속 실행되는 것을 감지하면,
- 유닉스 계열에서는 `SIGURG` 시그널을 보내고 Windows에서는 스레드를 일시 중단해 안전한 지점에서 컨텍스트를 스케줄러로 넘깁니다.
- 개발자가 수동으로 양보하고 싶을 때는 `runtime.Gosched()`를 호출할 수 있지만, 실무에서는 거의 필요하지 않습니다.

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
)

func main() {
	runtime.GOMAXPROCS(1) // 단일 P 환경에서도 선점 확인

	var wg sync.WaitGroup
	wg.Add(2)

	go func() {
		defer wg.Done()
		for i := range 3 {
			fmt.Println("A:", i)
			runtime.Gosched() // 현재 P를 다른 고루틴에 명시적으로 양보
		}
	}()

	go func() {
		defer wg.Done()
		for i := range 3 {
			fmt.Println("B:", i)
			runtime.Gosched()
		}
	}()

	wg.Wait()
}
```

```text
B: 0
A: 0
B: 1
A: 1
B: 2
A: 2
```

(첫 실행 고루틴은 `runnext` 배치와 스케줄링에 따라 `A` 또는 `B`가 먼저 나올 수 있습니다.)

## 2.5 `GOMAXPROCS`와 런타임 관찰

`GOMAXPROCS`는 동시에 Go 코드를 실행할 수 있는 **P의 개수**를 제어합니다. 기본값은 논리 CPU 코어 수(`runtime.NumCPU()`)입니다.

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func main() {
	fmt.Printf("논리 CPU 수: %d\n", runtime.NumCPU())
	fmt.Printf("현재 GOMAXPROCS: %d\n", runtime.GOMAXPROCS(0))
	fmt.Printf("초기 고루틴 수: %d\n", runtime.NumGoroutine())

	var wg sync.WaitGroup
	for range 10 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			time.Sleep(50 * time.Millisecond)
		}()
	}

	fmt.Printf("생성 직후 고루틴 수: %d\n", runtime.NumGoroutine())
	wg.Wait()
	fmt.Printf("종료 후 고루틴 수: %d\n", runtime.NumGoroutine())
}
```

```text
논리 CPU 수: 8
현재 GOMAXPROCS: 8
초기 고루틴 수: 1
생성 직후 고루틴 수: 11
종료 후 고루틴 수: 1
```

> [!WARNING]
> **컨테이너(Kubernetes/Docker) 환경 주의**: 리눅스 호스트 코어가 64개인데 컨테이너 CPU limit을 `2`로 제한해도, Go 1.24 이전 런타임의 `runtime.NumCPU()`는 호스트 코어 수(64)를 반환하는 경우가 많습니다. P가 너무 많으면 불필요한 컨텍스트 스위칭과 CFS 스로틀링이 발생합니다. 실무에서는 `GOMAXPROCS` 환경 변수를 직접 지정하거나 `go.uber.org/automaxprocs` 같은 라이브러리를 사용하세요.

## 2.6 CPU 바운드 작업에서 `GOMAXPROCS` 효과 측정

아래 예제는 CPU를 많이 쓰는 계산을 8개의 고루틴으로 나눠 `GOMAXPROCS` 값을 1, 2, 4로 바꿔 가며 실행 시간을 비교합니다.

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func heavyWork(n int) int64 {
	var sum int64
	for i := range n {
		sum += int64(i * i)
	}
	return sum
}

func benchmark(procs int) time.Duration {
	prev := runtime.GOMAXPROCS(procs)
	defer runtime.GOMAXPROCS(prev)

	start := time.Now()
	var wg sync.WaitGroup
	for range 8 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			_ = heavyWork(20_000_000)
		}()
	}
	wg.Wait()
	return time.Since(start)
}

func main() {
	for _, p := range []int{1, 2, 4} {
		fmt.Printf("GOMAXPROCS=%d -> %v\n", p, benchmark(p).Round(time.Millisecond))
	}
}
```

4코어 이상 머신에서의 전형적인 출력 예시:

```text
GOMAXPROCS=1 -> 124ms
GOMAXPROCS=2 -> 66ms
GOMAXPROCS=4 -> 38ms
```

CPU 바운드 작업은 `GOMAXPROCS`를 실제 물리 코어 수까지 올릴 때 확연히 빨라지지만, **코어 수를 넘어 계속 키우면 캐시 미스와 스케줄링 오버헤드만 늘어납니다.** 반면 I/O 바운드 작업은 netpoller 덕분에 적은 수의 P로도 수천~수만 개의 동시 요청을 무리 없이 처리합니다.

## 2.7 `GODEBUG=schedtrace`로 스케줄러 직접 보기

성능 병목이 스케줄러에서 비롯되었는지 빠르게 확인하고 싶을 때는 환경 변수 `GODEBUG=schedtrace=1000`을 붙여 실행하면 1,000ms마다 런타임 요약이 출력됩니다.

```bash
GODEBUG=schedtrace=1000 go run .
```

```text
SCHED 1002ms: gomaxprocs=8 idleprocs=5 threads=11 spinningthreads=1 needspinning=0 idlethreads=4 runqueue=0 [2 1 0 0 0 0 0 0]
```

| 필드 | 의미 | 점검 포인트 |
|------|------|-------------|
| `gomaxprocs` | 현재 P의 개수 | 컨테이너 CPU 한도와 일치하는가? |
| `idleprocs` | 놀고 있는 P의 개수 | CPU 바운드인데 높다면 병렬화 부족 또는 락 경합 의심 |
| `threads` | 생성된 OS 스레드(M) 총수 | 계속 증가한다면 블로킹 syscall/Cgo 폭주 의심 |
| `idlethreads` | 대기 중인 M의 개수 | `threads - idlethreads`가 실제 활성 M 수 |
| `runqueue` | 전역 실행 큐(GRQ)의 G 수 | 계속 크다면 스케줄러가 부하를 따라가지 못하는 신호 |
| `[2 1 0 ...]` | 각 P의 로컬 실행 큐(LRQ) 길이 | 한 P에만 쏠리지 않고 고르게 분포하는지 확인 |

> [!TIP]
> 더 정밀한 타임라인 분석(어느 고루틴이 왜 멈췄는지, GC/네트워크 대기 구간)이 필요할 때는 16장에서 다룰 `go tool trace`를 사용합니다.

## 2.8 흔한 실수

| 실수 | 증상 | 해결 |
|------|------|------|
| `GOMAXPROCS`를 수백~수천으로 무작정 상향 | 지연 시간 급증, 컨텍스트 스위칭 오버헤드 | 기본값(코어 수) 유지, 컨테이너는 cgroup 한도에 맞춤 |
| 고루틴 수와 병렬도를 동일시 | 고루틴 1만 개 띄워도 CPU 바운드는 코어 수만큼만 실행 | CPU 바운드 작업은 `runtime.NumCPU()` 기반 워커 풀 사용 |
| Cgo 호출을 대량으로 병렬 실행 | OS 스레드(M) 급증, 메모리 증가 | Cgo 호출 동시성 제한(세마포어/워커 풀) |
| `runtime.Gosched()`로 순서 제어 시도 | 실행 환경마다 결과가 달라짐 | 채널/`sync` 같은 명시적 동기화 사용 |
| `NumGoroutine()`이 항상 1로 돌아올 거라 가정 | 테스트에서 간헐적 실패 | 백그라운드 라이브러리 고루틴이나 종료 지연 고려 |

## 요약

- 고루틴은 약 2 KB 연속 스택으로 시작해 필요에 따라 동적으로 성장·축소된다.
- **GMP 스케줄러**는 G(고루틴), M(OS 스레드), P(논리 프로세서)로 구성되며, 각 P는 크기 256의 로컬 큐와 `runnext` 슬롯을 갖는다.
- 빈 P는 전역 큐, netpoller를 확인하고, 그래도 없으면 다른 P의 로컬 큐에서 절반을 **워크 스틸링**한다.
- 네트워크 I/O는 netpoller가, 블로킹 시스템 콜은 P 핸드오프가 담당하며, Go 1.14+부터는 비동기 선점으로 긴 루프도 안전하게 전환된다.
- `GOMAXPROCS`는 CPU 코어 수(컨테이너라면 할당 CPU 수)에 맞추는 것이 원칙이다.

## 연습문제

1. **GOMAXPROCS 실험**: 2.6절 코드를 직접 실행하면서 `p`를 `1, 2, 4, runtime.NumCPU(), runtime.NumCPU()*2`로 늘려 보세요. 어느 지점부터 시간이 더 이상 줄지 않거나 오히려 느려지는지 기록하세요.
2. **스케줄러 트레이스 관찰**: 2.5절 예제를 `GODEBUG=schedtrace=1000 go run .`으로 실행해 출력되는 `gomaxprocs`, `threads`, `runqueue`, `idleprocs` 필드의 의미를 확인하세요.
3. **고루틴 수 모니터링**: HTTP 서버나 워커 루프에서 1초마다 `runtime.NumGoroutine()`을 출력해 작업이 끝난 뒤 고루틴 수가 원래대로 돌아오는지 확인하는 간단한 모니터 함수를 작성하세요.
4. **블로킹 vs 비블로킹**: `time.Sleep`과 CPU 루프를 섞어 실행할 때 `runtime.NumGoroutine()`과 실행 시간이 어떻게 달라지는지 비교해 보세요.

---

[◀ 이전: 1장. Go 동시성 철학과 CSP 모델](ch01-Go동시성철학과CSP모델.md) | [📖 목차](00-목차.md) | [다음: 3장. 채널 기초와 방향성 ▶](ch03-채널기초와방향성.md)
