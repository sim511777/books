# 16장. 성능 분석: pprof, trace, race

[◀ 이전: 15장. net/http와 동시성 서버](ch15-net_http와동시성서버.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트 전략과 동시성 버그 재현 ▶](ch17-테스트전략과동시성버그재현.md)

---

동시성 프로그램은 "느리다"는 증상 하나에도 원인이 여러 가지입니다. CPU를 태우는 연산일 수도 있고, 락 경합일 수도 있고, 채널에서 기다리는 고루틴일 수도 있고, GC나 스케줄러 지연일 수도 있습니다. 이 장에서는 Go가 기본으로 제공하는 세 가지 도구를 다룹니다.

- **pprof**: 통계적 샘플링 기반 프로파일러 (CPU, heap, goroutine, block, mutex)
- **runtime/trace**: 이벤트 기반 실행 트레이서 (스케줄링, GC, 시스템 콜 타임라인)
- **race detector**: ThreadSanitizer 기반 데이터 레이스 탐지기

> [!NOTE]
> 이 장의 예제는 Go 1.22 이상을 기준으로 합니다. 트레이서는 Go 1.21부터 오버헤드가 크게 줄어(대략 1~2% 수준) 운영 환경에서도 짧게 켤 수 있게 되었습니다.

## 16.1 성능 분석의 기본 원칙

1. **측정 먼저, 최적화는 나중에.** 추측으로 락을 쪼개거나 채널을 버퍼링하면 대개 코드만 복잡해집니다.
2. **질문을 먼저 정한다.** "CPU가 부족한가, 기다리는 시간이 긴가?"에 따라 쓸 도구가 다릅니다.
3. **재현 가능한 부하**를 만든다. 벤치마크나 부하 도구(`hey`, `vegeta`, `wrk`)로 동일 조건을 유지합니다.
4. 하나씩 바꾸고 **전후를 비교**한다 (`benchstat`, `pprof -diff_base`).

| 증상 | 먼저 볼 것 | 도구 |
|------|-----------|------|
| CPU 사용률 높음 | 핫 함수 | CPU profile |
| 메모리 증가 | 할당 위치 | heap / allocs profile |
| 고루틴 수 계속 증가 | 멈춰 있는 위치 | goroutine profile |
| CPU는 한가한데 느림 | 블로킹 지점 | block profile, trace |
| 락 경합 의심 | 락 보유 시간 | mutex profile |
| 지연 시간 꼬리(p99) | 스케줄링/GC 지연 | trace |
| 가끔 이상한 값 | 데이터 레이스 | `-race` |

## 16.2 pprof 노출하기

### 16.2.1 net/http/pprof

가장 쉬운 방법은 `net/http/pprof`를 임포트하는 것입니다. 임포트만으로 `http.DefaultServeMux`에 `/debug/pprof/` 핸들러가 등록됩니다.

```go
package main

import (
	"log"
	"net/http"
	_ "net/http/pprof" // 부수효과로 핸들러 등록
)

func main() {
	// 관리용 포트는 외부에 노출하지 않는다.
	go func() {
		log.Println(http.ListenAndServe("127.0.0.1:6060", nil))
	}()

	runApp() // 실제 서비스 로직
}
```

> [!WARNING]
> pprof 엔드포인트는 힙 내용, 함수 이름, 실행 경로 등을 노출합니다. 공개 포트에 올리지 말고, 로컬호스트 바인딩 + 사내 인증 프록시/포트포워딩으로만 접근하세요. 서비스용 `ServeMux`와 분리하는 것이 안전합니다.

별도의 mux를 쓰는 경우에는 직접 등록합니다.

```go
import "net/http/pprof"

func debugMux() *http.ServeMux {
	mux := http.NewServeMux()
	mux.HandleFunc("/debug/pprof/", pprof.Index)
	mux.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
	mux.HandleFunc("/debug/pprof/profile", pprof.Profile)
	mux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
	mux.HandleFunc("/debug/pprof/trace", pprof.Trace)
	return mux
}
```

### 16.2.2 프로파일 종류

| 경로 | 내용 | 기본 활성 |
|------|------|-----------|
| `/debug/pprof/profile?seconds=30` | CPU 샘플링 | 요청 시 |
| `/debug/pprof/heap` | 살아있는 힙 객체 | 예 |
| `/debug/pprof/allocs` | 누적 할당 | 예 |
| `/debug/pprof/goroutine` | 모든 고루틴 스택 | 예 |
| `/debug/pprof/block` | 동기화 원시에서 블로킹된 시간 | **아니오** |
| `/debug/pprof/mutex` | 경합한 뮤텍스의 보유자 | **아니오** |
| `/debug/pprof/threadcreate` | OS 스레드 생성 스택 | 예 |
| `/debug/pprof/trace?seconds=5` | 실행 트레이스 | 요청 시 |

block과 mutex 프로파일은 샘플링 비율을 지정해야 동작합니다.

```go
import "runtime"

func init() {
	// 평균 1회 블로킹 이벤트당 1ns 이상이면 모두 기록 (1 = 전부)
	runtime.SetBlockProfileRate(1)
	// 경합 이벤트 중 1/5만 샘플링
	runtime.SetMutexProfileFraction(5)
}
```

> [!TIP]
> `SetBlockProfileRate(1)`은 오버헤드가 있습니다. 운영에서는 `10_000`(ns 단위, 대략 10µs 이상 블로킹만) 같은 값을 쓰거나, 문제 조사 중에만 켜세요.

## 16.3 CPU 프로파일 읽기

### 16.3.1 의도적으로 느린 예제

```go
package main

import (
	"crypto/sha256"
	"fmt"
	"sync"
)

func hashWork(data []byte, rounds int) [32]byte {
	h := sha256.Sum256(data)
	for i := 0; i < rounds; i++ {
		h = sha256.Sum256(h[:])
	}
	return h
}

func main() {
	var wg sync.WaitGroup
	results := make([][32]byte, 8)
	for i := range results {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results[i] = hashWork([]byte(fmt.Sprint(i)), 2_000_000)
		}()
	}
	wg.Wait()
	fmt.Printf("%x\n", results[0][:4])
}
```

### 16.3.2 수집과 분석

```bash
# 30초 동안 CPU 프로파일 수집 후 대화형 모드 진입
go tool pprof http://127.0.0.1:6060/debug/pprof/profile?seconds=30

# 웹 UI (flame graph 포함)
go tool pprof -http=:8081 cpu.pprof
```

대화형 모드에서 자주 쓰는 명령은 다음과 같습니다.

```text
(pprof) top 10
Showing nodes accounting for 7.41s, 96.88% of 7.65s total
      flat  flat%   sum%        cum   cum%
     5.12s 66.93% 66.93%      5.12s 66.93%  crypto/sha256.block
     1.20s 15.69% 82.62%      6.58s 86.01%  crypto/sha256.Sum256
     0.62s  8.10% 90.72%      7.30s 95.42%  main.hashWork
(pprof) list hashWork
(pprof) peek sha256.Sum256
(pprof) web
```

- **flat**: 그 함수 자체에서 소비한 시간
- **cum**: 그 함수가 호출한 하위 함수를 포함한 시간

flat이 큰 함수는 직접 최적화 대상이고, cum이 큰데 flat이 작으면 호출 구조를 바꿔야 합니다.

### 16.3.3 테스트·벤치마크에서 수집

```bash
go test -bench=BenchmarkProcess -benchmem -cpuprofile cpu.out -memprofile mem.out
go tool pprof -http=:8081 cpu.out
```

### 16.3.4 프로파일 비교

```bash
go tool pprof -diff_base=before.pprof after.pprof
```

음수(녹색)는 개선, 양수(빨강)는 악화입니다.

## 16.4 고루틴 프로파일: 누수와 정체 찾기

고루틴 수가 계속 늘어난다면 `goroutine` 프로파일이 가장 빠른 단서입니다.

```bash
# 텍스트 덤프 (debug=2는 고루틴별 전체 스택과 대기 시간)
curl -s 'http://127.0.0.1:6060/debug/pprof/goroutine?debug=1' | head -30
```

```text
goroutine profile: total 10243
10000 @ 0x43a1f6 0x40a5b7 0x40a190 0x6b21c5 0x4719a1
#	0x6b21c4	main.fetchAll.func1+0x64	/app/crawler.go:58

200 @ 0x43a1f6 0x44b1d2 0x4a3e85 0x6b3011 0x4719a1
#	0x6b3010	database/sql.(*DB).connectionOpener+0x70	...
```

첫 줄에서 10,000개의 고루틴이 `crawler.go:58`에 멈춰 있습니다. 해당 줄이 채널 송신이면 수신자가 없다는 뜻입니다.

`debug=2` 출력에는 대기 상태와 시간이 표시됩니다.

```text
goroutine 8421 [chan send, 12 minutes]:
main.fetchAll.func1(...)
	/app/crawler.go:58 +0x64
```

`chan send, 12 minutes`는 12분째 송신에서 막혀 있다는 의미로, 전형적인 누수 징후입니다. 고루틴 상태 표기에는 `chan receive`, `select`, `semacquire`(Mutex/WaitGroup), `IO wait`, `sleep`, `syscall` 등이 있습니다.

### 두 시점 비교로 누수 확정하기

```bash
curl -s http://127.0.0.1:6060/debug/pprof/goroutine > g1.pprof
sleep 300
curl -s http://127.0.0.1:6060/debug/pprof/goroutine > g2.pprof
go tool pprof -diff_base=g1.pprof -top g2.pprof
```

증가분만 보여주므로 정상적인 장기 고루틴(커넥션 풀 등)은 걸러집니다.

### 프로그램 내부에서 고루틴 수 노출

```go
import (
	"expvar"
	"runtime"
)

func init() {
	expvar.Publish("goroutines", expvar.Func(func() any {
		return runtime.NumGoroutine()
	}))
}
```

## 16.5 Block / Mutex 프로파일

### 16.5.1 경합이 있는 코드

```go
type Counter struct {
	mu sync.Mutex
	m  map[string]int
}

func (c *Counter) Inc(k string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	time.Sleep(50 * time.Microsecond) // 락 안에서 느린 작업 (나쁜 예)
	c.m[k]++
}
```

### 16.5.2 mutex 프로파일 해석

```bash
go tool pprof -http=:8081 http://127.0.0.1:6060/debug/pprof/mutex
```

```text
(pprof) top
Showing nodes accounting for 4.82s, 100% of 4.82s total
      flat  flat%   sum%        cum   cum%
     4.82s   100%   100%      4.82s   100%  sync.(*Mutex).Unlock
(pprof) list Counter.Inc
     .          .     12: func (c *Counter) Inc(k string) {
     .          .     13:   c.mu.Lock()
  4.82s      4.82s     14:   defer c.mu.Unlock()
```

mutex 프로파일은 **"락을 오래 쥐고 있어서 다른 고루틴을 기다리게 만든 위치"**(Unlock 지점)를 보여줍니다. 반대로 block 프로파일은 **"기다린 쪽"**의 위치를 보여줍니다.

| 프로파일 | 관점 | 대상 |
|---------|------|------|
| mutex | 대기시킨 쪽 (보유자) | `sync.Mutex`, `RWMutex` |
| block | 기다린 쪽 | 채널, select, Mutex, WaitGroup, Cond |

### 16.5.3 개선 전략

1. 락 안에서 I/O·sleep·로그 출력을 하지 않는다.
2. 임계 구역을 줄이고, 계산은 락 밖에서 한다.
3. 읽기 위주면 `RWMutex` 또는 `atomic.Pointer`로 스냅숏 교체.
4. 샤딩(shard): 키 해시로 N개의 락으로 분할.

```go
type ShardedCounter struct {
	shards [16]struct {
		mu sync.Mutex
		m  map[string]int
	}
}

func (s *ShardedCounter) Inc(k string) {
	h := fnv32(k) % uint32(len(s.shards))
	sh := &s.shards[h]
	sh.mu.Lock()
	sh.m[k]++
	sh.mu.Unlock()
}
```

> [!NOTE]
> 샤딩은 효과가 크지만 전체 합계 조회가 복잡해집니다. 반드시 프로파일로 경합을 확인한 뒤 적용하세요.

## 16.6 Heap 프로파일과 GC 압력

동시성 코드는 고루틴당 슬라이스·채널·클로저를 많이 만들기 때문에 할당 압력이 곧 지연 시간으로 이어집니다.

```bash
go tool pprof -sample_index=alloc_space http://127.0.0.1:6060/debug/pprof/allocs
go tool pprof -sample_index=inuse_space  http://127.0.0.1:6060/debug/pprof/heap
```

| sample_index | 의미 |
|--------------|------|
| `inuse_space` / `inuse_objects` | 현재 살아있는 메모리 |
| `alloc_space` / `alloc_objects` | 프로그램 시작 후 누적 할당 |

GC 상태는 환경변수로도 확인할 수 있습니다.

```bash
GODEBUG=gctrace=1 ./server 2>&1 | head -5
```

```text
gc 12 @3.201s 2%: 0.021+1.8+0.003 ms clock, 0.17+0.4/3.2/5.1+0.026 ms cpu, 45->47->23 MB, 48 MB goal, 8 P
```

`2%`는 GC가 쓴 CPU 비율, `45->47->23 MB`는 GC 시작 시/종료 시/생존 힙 크기입니다. 컨테이너에서는 `GOMEMLIMIT`을 함께 설정하면 OOM을 줄일 수 있습니다.

```bash
GOMEMLIMIT=900MiB GOGC=100 ./server
```

## 16.7 runtime/trace

pprof는 "어디에 시간이 쓰였나"를 통계로 알려주지만, **"언제 무엇이 일어났나"**는 trace가 답합니다.

### 16.7.1 트레이스 수집

```go
package main

import (
	"log"
	"os"
	"runtime/trace"
	"sync"
)

func main() {
	f, err := os.Create("trace.out")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()

	if err := trace.Start(f); err != nil {
		log.Fatal(err)
	}
	defer trace.Stop()

	var wg sync.WaitGroup
	for i := 0; i < 4; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			work(i)
		}()
	}
	wg.Wait()
}
```

```bash
go run .
go tool trace trace.out
# 브라우저가 열리며 다음 메뉴 제공:
#  View trace by proc / Goroutine analysis / Network blocking profile
#  Synchronization blocking profile / Syscall blocking profile / Scheduler latency profile
```

테스트에서는 `go test -trace=trace.out`, 서버에서는 `curl -o t.out 'http://127.0.0.1:6060/debug/pprof/trace?seconds=5'`가 편리합니다.

### 16.7.2 타임라인 읽는 법

- 각 가로줄은 **P(논리 프로세서)**입니다. GOMAXPROCS=8이면 8줄이 나옵니다.
- 색 블록은 그 P에서 실행된 고루틴 구간입니다.
- 줄에 빈 틈이 많다 → 실행할 고루틴이 부족(직렬화·I/O 대기).
- 블록이 매우 짧고 빽빽하다 → 고루틴 생성/전환 오버헤드 과다.
- GC 줄(STW, mark assist)이 길다 → 할당 압력.
- Goroutine analysis에서 한 고루틴의 시간을 `Execution / Sync block / Syscall / Scheduler wait / GC`로 분해해서 볼 수 있습니다.

### 16.7.3 사용자 정의 Task / Region / Log

```go
func handle(ctx context.Context, req Request) {
	ctx, task := trace.NewTask(ctx, "handleRequest")
	defer task.End()

	trace.Log(ctx, "userID", req.UserID)

	trace.WithRegion(ctx, "decode", func() {
		decode(req)
	})

	trace.WithRegion(ctx, "query", func() {
		query(ctx, req)
	})
}
```

User-defined tasks 화면에서 요청 단위의 지연 분포와 구간별 시간이 나타납니다. 트레이스가 꺼져 있으면 이 호출들은 거의 비용이 없습니다.

### 16.7.4 pprof와 trace의 선택

| 질문 | pprof | trace |
|------|:-----:|:-----:|
| 가장 CPU를 많이 쓰는 함수는? | ◎ | △ |
| 왜 이 요청만 느렸나? | △ | ◎ |
| 8코어 중 몇 개만 쓰이는 이유는? | △ | ◎ |
| GC가 지연에 영향을 주나? | ○ | ◎ |
| 장시간 상시 수집 | ◎ | △ (수 초 단위) |

### 16.7.5 Flight Recorder (개념)

Go 1.25부터 `runtime/trace`의 `FlightRecorder`가 도입되어, 최근 수 초의 트레이스를 메모리 링 버퍼에 유지하다가 이상 징후(예: 느린 요청 감지) 시점에 덤프할 수 있습니다. 사용하는 Go 버전을 확인하고 적용하세요. 이전 버전에서는 "느린 요청이 감지되면 5초 트레이스를 수집" 같은 외부 트리거 방식을 씁니다.

## 16.8 Race Detector

### 16.8.1 사용법

```bash
go run -race .
go test -race ./...
go build -race -o server-race ./cmd/server
```

레이스 디텍터는 **실행된 경로**에서 발생한 레이스만 찾습니다. 즉 "없다고 보고됨 ≠ 없음"이므로 테스트 커버리지와 동시 실행 시나리오가 중요합니다.

### 16.8.2 보고서 읽기

```go
package main

import (
	"fmt"
	"sync"
)

var total int

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			total++ // 레이스
		}()
	}
	wg.Wait()
	fmt.Println(total)
}
```

```text
==================
WARNING: DATA RACE
Read at 0x00c00001c0a8 by goroutine 8:
  main.main.func1()
      /app/main.go:15 +0x34

Previous write at 0x00c00001c0a8 by goroutine 7:
  main.main.func1()
      /app/main.go:15 +0x44

Goroutine 8 (running) created at:
  main.main()
      /app/main.go:13 +0x7c

Goroutine 7 (finished) created at:
  main.main()
      /app/main.go:13 +0x7c
==================
Found 1 data race(s)
exit status 66
```

읽는 순서는 ① 접근 종류(Read/Write)와 위치 ② "Previous" 접근 ③ 각 고루틴이 만들어진 위치입니다. 종료 코드 66은 레이스 감지를 의미합니다.

### 16.8.3 자주 만나는 레이스 유형

| 유형 | 예시 | 해결 |
|------|------|------|
| 공유 카운터 | `n++` | `atomic.Int64` 또는 Mutex |
| 맵 동시 접근 | 읽기+쓰기 | Mutex, `sync.Map`, 소유 고루틴 |
| 슬라이스 append | 여러 고루틴이 `append` | 인덱스별 쓰기 또는 채널 수집 |
| 인터페이스/구조체 교체 | 설정 포인터 교체 | `atomic.Pointer[T]` |
| 종료 플래그 | `done bool` | `context`, 채널 close, `atomic.Bool` |
| 테스트 종료 후 로깅 | 고루틴이 `t.Log` 호출 | 고루틴 종료를 기다림 |

### 16.8.4 옵션과 비용

```bash
GORACE="halt_on_error=1 log_path=./race strip_path_prefix=/app/" go test -race ./...
```

- 메모리 5~10배, CPU 2~20배의 오버헤드 → 운영 상시 사용은 부적합, **CI와 스테이징 필수**.
- 고루틴이 8128개를 초과하면 "limit on 8128 simultaneously alive goroutines" 오류가 났던 과거 제약은 최신 버전에서 완화되었지만, 대규모 테스트에서는 여전히 부하가 큽니다.
- cgo 코드 내부의 레이스는 탐지하지 못합니다.

> [!IMPORTANT]
> 레이스는 "대충 괜찮아 보이는" 버그가 아닙니다. Go 메모리 모델상 정의되지 않은 동작이며, 맵 동시 쓰기는 런타임이 `fatal error: concurrent map writes`로 프로세스를 종료시키기도 합니다.

## 16.9 실전 진단 시나리오

### 시나리오 A: 요청이 가끔 수 초 걸림

1. `trace`를 5초 수집 → User-defined tasks에서 느린 요청 선택
2. 해당 고루틴의 **Sync block** 시간이 길다 → 어떤 락/채널인지 확인
3. `mutex` 프로파일로 보유자 확인 → 락 안에서 외부 호출 발견
4. 락 밖으로 이동, 전후 p99 비교

### 시나리오 B: 메모리가 계속 증가

1. `goroutine` 프로파일 → 특정 줄에 고루틴 수만 개
2. `chan send` 대기 → 수신자가 `ctx.Done()`로 먼저 종료됨
3. 송신을 `select { case ch <- v: case <-ctx.Done(): return }`로 수정
4. 12장의 `goleak` 테스트(17장)로 회귀 방지

### 시나리오 C: 코어를 늘려도 처리량이 그대로

1. CPU 프로파일에서 `runtime.futex`, `runtime.lock` 비중 확인
2. `mutex` 프로파일 → 전역 락 경합
3. 샤딩 또는 per-worker 상태로 변경
4. `go test -bench . -cpu 1,2,4,8`로 확장성 곡선 확인

```bash
go test -bench=BenchmarkInc -cpu 1,2,4,8
```

```text
BenchmarkInc          	 5000000	       241 ns/op
BenchmarkInc-2        	 3000000	       412 ns/op
BenchmarkInc-4        	 2500000	       598 ns/op
BenchmarkInc-8        	 2000000	       775 ns/op
```

코어가 늘수록 ns/op이 **증가**하면 경합이 지배적이라는 신호입니다.

## 16.10 GOMAXPROCS와 컨테이너

Go 1.25부터 런타임은 cgroup CPU 제한을 인식하여 `GOMAXPROCS` 기본값을 조정합니다. 이전 버전에서는 컨테이너에서 호스트 코어 수를 그대로 사용해 CPU throttling으로 꼬리 지연이 발생했습니다. 이때는 `go.uber.org/automaxprocs`를 쓰거나 환경변수를 지정합니다.

```bash
GOMAXPROCS=4 ./server
```

```go
fmt.Println(runtime.NumCPU(), runtime.GOMAXPROCS(0), runtime.NumGoroutine())
```

## 16.11 모범 사례

- 개발·스테이징 서버에는 pprof 엔드포인트를 항상 준비해 둔다 (내부망 한정).
- CI에서 `go test -race ./...`를 필수 게이트로 둔다.
- 프로파일 파일을 이슈에 첨부하고, 최적화 전후 수치를 PR에 남긴다.
- 지속적 프로파일링(Pyroscope, Parca, Grafana Cloud Profiles 등)으로 회귀를 감시한다.
- 메트릭(`runtime/metrics`, Prometheus 클라이언트)으로 고루틴 수, GC 일시정지, 스케줄 지연을 대시보드화한다.

```go
import "runtime/metrics"

func schedLatency() {
	s := []metrics.Sample{{Name: "/sched/latencies:seconds"}}
	metrics.Read(s)
	h := s[0].Value.Float64Histogram()
	fmt.Println("buckets:", len(h.Counts))
}
```

## 16.12 흔한 함정

| 함정 | 설명 | 대책 |
|------|------|------|
| 짧은 프로파일 | 5초 미만 CPU 샘플은 노이즈 | 30초 이상 |
| 부하 없는 프로파일 | idle 상태 프로파일은 무의미 | 부하 중 수집 |
| block 프로파일 미활성 | 비어 있음 | `SetBlockProfileRate` |
| inlining 때문에 안 보임 | 작은 함수가 합쳐짐 | `-gcflags=-l`로 확인 (분석용) |
| 레이스를 `sleep`으로 회피 | 타이밍만 바꿀 뿐 | 동기화 도입 |
| 벤치마크의 컴파일러 최적화 | 결과가 버려짐 | 결과를 전역 sink에 저장 |
| `-race` 결과를 운영 성능으로 해석 | 오버헤드 큼 | 성능은 일반 빌드로 측정 |

## 요약

- pprof는 CPU/heap/goroutine/block/mutex를 통계적으로, trace는 시간축 이벤트로 보여 준다.
- block/mutex 프로파일은 명시적으로 활성화해야 한다.
- goroutine 프로파일의 `chan send, N minutes` 같은 상태가 누수의 단서다.
- race detector는 실행된 경로만 검사하므로 CI에서 동시 시나리오 테스트와 함께 사용한다.
- 최적화는 측정 → 가설 → 수정 → 재측정 순서를 지킨다.

## 연습문제

1. 16.3.1의 예제에 `net/http/pprof`를 붙이고 30초 CPU 프로파일을 수집하여 `top`과 `list hashWork` 결과를 분석해 보세요. GOMAXPROCS를 1, 4, 8로 바꿔 처리 시간이 어떻게 변하는지 표로 정리하세요.
2. 일부러 `chan send`에서 영원히 막히는 고루틴 1,000개를 만든 뒤, `goroutine?debug=2`와 `-diff_base` 비교로 누수 위치를 찾고 `context`로 수정하세요.
3. 16.5.1의 `Counter`를 mutex 프로파일로 진단하고, (a) 락 범위 축소 (b) 16샤드 분할 두 가지 개선안을 `-cpu 1,2,4,8` 벤치마크로 비교하세요.
4. `trace.WithRegion`으로 HTTP 핸들러에 `decode`/`query`/`render` 구간을 표시하고, `go tool trace`의 User-defined tasks에서 p99 요청의 병목 구간을 찾아 보고서로 작성하세요.

---

[◀ 이전: 15장. net/http와 동시성 서버](ch15-net_http와동시성서버.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트 전략과 동시성 버그 재현 ▶](ch17-테스트전략과동시성버그재현.md)
