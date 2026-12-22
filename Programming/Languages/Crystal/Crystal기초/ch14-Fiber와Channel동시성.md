# 14장. Fiber와 Channel 동시성 프로그래밍

📖 [◀ 이전: 13장. 예외 처리와 안전한 파일/JSON 입출력](ch13-예외처리와파일JSON.md) | [목차](00-목차.md) | [다음: 15장. 컴파일 타임 매크로 기초 ▶](ch15-컴파일타임매크로.md)

---

현대 서버 프로그램은 수천 개의 HTTP 요청, 데이터베이스 질의, 파일 I/O를 동시에 처리해야 합니다. 하지만 OS 스레드를 요청마다 하나씩 생성하면 메모리(스레드당 수 MB)와 컨텍스트 스위칭 비용 때문에 금세 한계에 부딪힙니다.

Crystal은 Go의 goroutine에서 영감을 받은 **경량 코루틴 `Fiber`**와 CSP(Communicating Sequential Processes) 스타일 메시지 전달 통로인 **`Channel(T)`**를 언어 핵심 기능으로 제공합니다. 이 장에서는 `Fiber`의 동작 원리, `spawn` 사용 시 주의할 함정, `Channel`과 `select`를 이용한 동시성 패턴, 그리고 실무에서 바로 쓸 수 있는 워커 풀(Worker Pool)과 파이프라인을 차근차근 익힙니다.

## 14.1 동시성 vs 병렬성과 Crystal의 협력적 멀티태스킹

먼저 두 개념을 분명히 구분해야 합니다.

- **동시성(Concurrency)**: 여러 작업을 **논리적으로 동시에 다루는 구조**입니다. 하나의 코어에서도 작업 A가 I/O를 기다리는 동안 작업 B를 실행하는 식으로 번갈아 진행할 수 있습니다.
- **병렬성(Parallelism)**: 여러 CPU 코어에서 여러 작업을 **물리적으로 같은 순간에 실행**하는 것입니다.

Crystal의 `Fiber`는 OS 스레드보다 훨씬 가벼운 **사용자 공간(user-space) 실행 단위**입니다. 기본적으로 단일 OS 스레드 위에서 **협력적 멀티태스킹(cooperative multitasking)** 방식으로 스케줄링됩니다.

- 하나의 `Fiber`가 `sleep`, 소켓/파일 I/O, `Channel#send`/`receive`, 또는 `Fiber.yield`를 만나면 스스로 제어권을 이벤트 루프에 양보합니다.
- 이벤트 루프는 대기 중이던 다른 실행 가능한 `Fiber`로 즉시 전환합니다.
- I/O 대기가 준비되면 이벤트 루프가 해당 `Fiber`를 다시 깨워 이어서 실행합니다.

> **참고**: Crystal 1.x의 기본 빌드는 단일 스레드 이벤트 루프를 사용합니다. 덕분에 일반적인 `Fiber` 간 전환에서 무거운 OS 잠금(lock) 비용이 거의 없지만, **하나의 `Fiber`가 I/O 없이 오래 걸리는 CPU 연산(예: 큰 루프)을 계속하면 다른 `Fiber`도 멈춰 버립니다**. 긴 계산 루프에서는 중간중간 `Fiber.yield`를 호출해야 합니다. 멀티 스레드 실행은 `-Dpreview_mt` 컴파일 플래그로 실험적으로 지원됩니다.

## 14.2 `spawn`으로 Fiber 생성하기

새 `Fiber`는 `spawn`으로 만듭니다. 별도의 클래스 임포트 없이 곧바로 사용할 수 있습니다.

```crystal
puts "메인 시작"

spawn do
  puts "Fiber A 시작"
  sleep 100.milliseconds
  puts "Fiber A 완료"
end

spawn(name: "worker-b") do
  puts "Fiber B(#{Fiber.current.name}) 시작"
  sleep 50.milliseconds
  puts "Fiber B 완료"
end

puts "메인 작업 중..."
sleep 200.milliseconds
puts "메인 종료"
```

예상 실행 결과:

```text
메인 시작
메인 작업 중...
Fiber A 시작
Fiber B(worker-b) 시작
Fiber B 완료
Fiber A 완료
메인 종료
```

출력 순서를 주의 깊게 보세요. `spawn`을 호출한 즉시 새 `Fiber`가 실행되는 것이 아니라 **스케줄러의 실행 대기열에 등록**됩니다. 이후 메인 `Fiber`가 `sleep 200.milliseconds`를 호출해 제어권을 양보할 때 비로소 `Fiber A`와 `Fiber B`가 실행됩니다.

### 주의해야 할 두 가지 함정

**함정 1: 메인 `Fiber`가 먼저 종료되면 프로그램 전체가 끝납니다.**

```crystal
spawn do
  sleep 50.milliseconds
  puts "이 메시지는 출력되지 않습니다!"
end

# sleep이나 Channel 대기 없이 메인이 끝나면 모든 Fiber도 강제 종료됨
```

실제 프로그램에서는 임의의 `sleep`으로 기다리는 대신, 뒤에서 배울 **`Channel`로 완료 신호를 받는 방식**을 사용해야 합니다.

**함정 2: 반복문에서 클로저 변수를 잘못 캡처하는 문제**

`while` 같은 반복문 안에서 변경되는 변수를 `spawn` 블록이 그대로 참조하면 모든 `Fiber`가 최종 값만 보게 됩니다.

```crystal
# 잘못된 예: 모든 Fiber가 3을 출력할 수 있음
i = 0
while i < 3
  spawn do
    puts "bad: #{i}"
  end
  i += 1
end
sleep 50.milliseconds

# 올바른 예: 메서드 인자 형태로 호출하면 spawn 매크로가 현재 값을 캡처
def report(n : Int32)
  puts "good: #{n}"
end

j = 0
while j < 3
  spawn report(j)
  j += 1
end
sleep 50.milliseconds
```

`spawn report(j)`처럼 호출 표현식을 넘기면 `spawn` 매크로가 `j`의 **현재 값**을 임시 변수로 고정한 뒤 `Fiber`를 생성하므로 의도한 대로 `0`, `1`, `2`가 출력됩니다. 블록 형식이 필요하다면 반복문 안에서 별도의 로컬 변수에 복사하거나, `3.times do |k|`처럼 매 반복마다 새 블록 변수가 생기는 이터레이터를 사용하는 것이 안전합니다.

## 14.3 `Channel(T)`로 안전하게 통신하기

Go와 Crystal 동시성 모델의 핵심 격언은 **"메모리를 공유해서 통신하지 말고, 통신을 통해 메모리를 공유하라"**입니다. `Channel(T)`는 타입이 지정된 FIFO 큐이며, 한 `Fiber`에서 다른 `Fiber`로 값을 안전하게 넘기는 통로 역할을 합니다.

![Fiber와 Channel 동시성 통신](images/ch14-fiber-channel.svg)

위 다이어그램처럼 생산자(Producer) `Fiber`는 `ch.send(v)`로 값을 보내고, 소비자(Consumer) `Fiber`는 `ch.receive`로 값을 꺼냅니다.

### 버퍼 없는(Unbuffered) 채널 vs 버퍼 있는(Buffered) 채널

| 종류 | 생성 방법 | `send` 동작 | `receive` 동작 |
| --- | --- | --- | --- |
| 버퍼 없음 (동기식) | `Channel(Int32).new` | 상대가 `receive`할 때까지 대기 | 상대가 `send`할 때까지 대기 |
| 버퍼 있음 (비동기 큐) | `Channel(Int32).new(10)` | 버퍼가 가득 찼을 때만 대기 | 버퍼가 비어 있을 때만 대기 |

버퍼 없는 채널은 값을 전달함과 동시에 **두 `Fiber`의 실행 시점을 동기화(rendezvous)**하는 효과가 있습니다.

```crystal
ch = Channel(Int32).new

spawn do
  puts "생산자: 값 전송 준비"
  ch.send(42)
  puts "생산자: 전송 완료 (소비자가 받았음!)"
end

puts "소비자: 잠시 대기 후 수신"
sleep 100.milliseconds
value = ch.receive
puts "소비자: 받은 값 = #{value}"
sleep 50.milliseconds
```

실행 결과:

```text
소비자: 잠시 대기 후 수신
생산자: 값 전송 준비
소비자: 받은 값 = 42
생산자: 전송 완료 (소비자가 받았음!)
```

### 채널 닫기(`close`)와 안전한 수신(`receive?`)

더 이상 보낼 값이 없음을 알릴 때는 `ch.close`를 호출합니다. 닫힌 채널에 `send`하거나 `receive`를 호출하면 `Channel::ClosedError`가 발생하므로, 소비자는 보통 `receive?`를 사용합니다. `receive?`는 채널이 닫히고 버퍼도 비어 있으면 예외 대신 `nil`을 반환합니다.

```crystal
ch = Channel(Int32).new(3)

spawn do
  [10, 20, 30, 40].each do |n|
    ch.send(n)
  end
  ch.close
end

sum = 0
while value = ch.receive?
  puts "수신: #{value}"
  sum += value
end
puts "합계: #{sum}"
```

> **참고**: 만약 채널 타입 자체가 `Channel(Int32 | Nil)`처럼 `nil`을 정상 값으로 담아야 한다면 `receive?`의 반환값 `nil`이 "전송된 값 `nil`"인지 "채널 종료"인지 모호해집니다. 그런 경우에는 `loop { break if ... }` + `rescue Channel::ClosedError`를 사용하거나, 종료 상태를 별도 타입으로 감싸세요.

## 14.4 `select`로 여러 채널과 타임아웃 다루기

여러 `Channel` 중 먼저 준비된 쪽을 처리하거나, 일정 시간 동안 응답이 없을 때 타임아웃을 걸고 싶다면 `select`문을 사용합니다.

```crystal
ch1 = Channel(String).new
ch2 = Channel(String).new

spawn do
  sleep 120.milliseconds
  ch1.send("느린 서비스 응답")
end

spawn do
  sleep 40.milliseconds
  ch2.send("빠른 서비스 응답")
end

select
when msg = ch1.receive
  puts "ch1 선택됨: #{msg}"
when msg = ch2.receive
  puts "ch2 선택됨: #{msg}"
when timeout(200.milliseconds)
  puts "모든 서비스 응답 시간 초과"
end
```

실행 결과:

```text
ch2 선택됨: 빠른 서비스 응답
```

### `else`로 논블로킹(Non-blocking) 처리

`select`에 `else` 절을 추가하면 준비된 채널이 없을 때 대기하지 않고 즉시 `else`를 실행합니다.

```crystal
jobs = Channel(String).new(1)

select
when job = jobs.receive
  puts "즉시 처리: #{job}"
else
  puts "현재 대기 중인 작업이 없습니다."
end
```

> **참고**: `select` 안에 `timeout(...)`과 `else`를 동시에 쓰면 준비된 채널이 없을 때 `else`가 즉시 실행되므로 `timeout`이 의미가 없어집니다. 두 절 중 상황에 맞는 하나만 사용하세요.

## 14.5 실전 동시성 패턴

### 패턴 1: Fan-out / 워커 풀(Worker Pool)

수백 개의 작업을 처리할 때 `Fiber`를 무제한으로 띄우면 외부 서버나 DB에 과부하를 줄 수 있습니다. 고정 개수의 워커 `Fiber`가 작업 채널에서 일을 꺼내 처리하고 결과 채널로 돌려주는 **워커 풀** 패턴이 실무의 표준 해법입니다.

```crystal
alias Job = Int32
alias Result = NamedTuple(job: Int32, value: Int32, worker: Int32)

jobs = Channel(Job).new(16)
results = Channel(Result).new(16)

worker_count = 3
job_count = 9

# 워커 Fiber 3개 기동
worker_count.times do |worker_id|
  spawn do
    while job = jobs.receive?
      # I/O 또는 지연 작업 시뮬레이션
      sleep 30.milliseconds
      results.send({job: job, value: job * job, worker: worker_id})
    end
  end
end

# 작업 투입 후 jobs 채널 닫기
spawn do
  1.upto(job_count) do |n|
    jobs.send(n)
  end
  jobs.close
end

# 정확히 job_count개의 결과 수집
collected = [] of Result
job_count.times do
  collected << results.receive
end

collected.sort_by(&.[:job]).each do |res|
  puts "작업 #{res[:job]} -> 결과 #{res[:value]} (worker ##{res[:worker]})"
end
```

이 코드는 어떤 임의의 `sleep` 없이도 모든 작업이 완료될 때까지 정확히 기다렸다가 결과를 정렬해 출력하고 종료합니다.

### 패턴 2: 파이프라인(Pipeline)

각 단계를 독립된 `Fiber`로 구성하고 채널로 연결하면 데이터 흐름이 깔끔하게 분리됩니다.

```crystal
def generate(numbers : Array(Int32)) : Channel(Int32)
  out = Channel(Int32).new
  spawn do
    numbers.each { |n| out.send(n) }
    out.close
  end
  out
end

def filter_even(input : Channel(Int32)) : Channel(Int32)
  out = Channel(Int32).new
  spawn do
    while n = input.receive?
      out.send(n) if n.even?
    end
    out.close
  end
  out
end

def square(input : Channel(Int32)) : Channel(Int32)
  out = Channel(Int32).new
  spawn do
    while n = input.receive?
      out.send(n * n)
    end
    out.close
  end
  out
end

stage1 = generate((1..8).to_a)
stage2 = filter_even(stage1)
stage3 = square(stage2)

while result = stage3.receive?
  puts result
end
```

실행 결과:

```text
4
16
36
64
```

### 패턴 3: 타임아웃과 예외 전파

`Fiber` 안에서 발생한 **처리되지 않은 예외는 메인 `Fiber`로 자동 전파되지 않고**, 해당 `Fiber`만 종료되며 표준 에러(`STDERR`)에 경고만 출력합니다. 작업 실패 여부를 호출자가 반드시 알아야 한다면 **결과 타입을 유니온(`T | Exception`)**으로 채널에 실어 보내세요.

```crystal
ch = Channel(String | Exception).new

spawn do
  begin
    sleep 30.milliseconds
    raise "원격 서버 연결 실패"
  rescue ex
    ch.send(ex)
  end
end

select
when outcome = ch.receive
  case outcome
  when Exception
    puts "작업 실패: #{outcome.message}"
  when String
    puts "작업 성공: #{outcome}"
  end
when timeout(200.milliseconds)
  puts "요청 시간 초과"
end
```

이 방식은 Crystal의 정적 타입 시스템과 완벽하게 어울리며, 호출자가 성공/실패/타임아웃을 빠짐없이 처리하도록 컴파일러가 강제합니다.

## 14.6 공유 상태가 꼭 필요할 때: `Mutex`와 `Atomic`

대부분의 문제는 `Channel`로 깔끔하게 해결되지만, 여러 `Fiber`가 공통 캐시나 카운터를 직접 갱신해야 하는 경우에는 동기화 도구가 필요합니다.

- `Mutex`: 임계 영역(critical section)을 한 번에 하나의 `Fiber`만 통과하도록 보호합니다. `mutex.synchronize { ... }` 블록 형태를 쓰면 예외가 발생해도 잠금이 안전하게 해제됩니다.
- `Atomic(T)`: 단순 정수 카운터나 플래그를 잠금 없이 원자적으로 증가/변경할 때 유용합니다.

```crystal
mutex = Mutex.new
counter = 0
done = Channel(Nil).new

5.times do
  spawn do
    10.times do
      mutex.synchronize do
        current = counter
        Fiber.yield # 경쟁 상태 시뮬레이션
        counter = current + 1
      end
    end
    done.send(nil)
  end
end

5.times { done.receive }
puts "최종 카운터: #{counter}" # 항상 50
```

`mutex.synchronize`가 없다면 `Fiber.yield` 사이에서 여러 `Fiber`가 같은 `current` 값을 읽어 카운터가 50보다 훨씬 작아집니다.

## 14.7 동시성 디버깅 팁

1. **교착 상태(Deadlock) 주의**: 버퍼 없는 채널에 `send`하는 쪽만 있고 `receive`하는 쪽이 없으면 해당 `Fiber`는 영원히 멈춥니다. 모든 실행 가능 `Fiber`가 대기 상태가 되면 Crystal 런타임은 `Fatal error: Unhandled exception: Deadlock`을 보고하고 종료합니다.
2. **Fiber 이름 붙이기**: `spawn(name: "db-writer") { ... }`처럼 이름을 붙여 두면 로그에서 어느 작업인지 파악하기 쉽습니다.
3. **긴 CPU 작업 분리**: 대용량 압축, 이미지 변환, 암호화처럼 CPU를 오래 점유하는 작업은 이벤트 루프를 막지 않도록 `Fiber.yield`를 적절히 넣거나 별도 워커 프로세스로 분리하는 것을 검토하세요.

---

## 요약

- Crystal의 `Fiber`는 이벤트 루프 위에서 협력적 멀티태스킹으로 동작하는 경량 코루틴이며, I/O 대기나 `Channel` 연산, `Fiber.yield` 시 다른 `Fiber`로 제어권을 넘깁니다.
- 메인 `Fiber`가 종료되면 다른 `Fiber`도 함께 종료되므로 `Channel`로 완료를 기다려야 합니다. `while` 반복문에서 `spawn`을 쓸 때는 클로저 캡처 문제를 피하기 위해 `spawn method(arg)` 형태로 값을 고정하세요.
- `Channel(T)`는 타입 안전한 CSP 스타일 통신 통로입니다. 버퍼 없는 채널은 동기화를 겸하고, 버퍼 있는 채널은 지정된 크기만큼 비동기 큐로 동작합니다. `close`와 `receive?`로 깔끔한 종료 루프를 구성할 수 있습니다.
- `select`를 사용하면 여러 채널 중 먼저 준비된 이벤트를 처리하거나 `timeout(...)`, `else`(논블로킹)를 조합할 수 있습니다.
- `Fiber` 내부의 미처리 예외는 호출자에게 자동 전파되지 않으므로 `Channel(T | Exception)`으로 오류를 명시적으로 전달하는 패턴이 안전합니다.

## 연습문제

1. `spawn`으로 5개의 `Fiber`를 생성하되, 각 `Fiber`가 서로 다른 시간(`10ms`~`100ms`)을 `sleep`한 뒤 자신의 ID와 대기 시간을 `Channel`로 전송하고 메인이 도착한 순서대로 출력하도록 구현해 보세요.
2. `Channel(Int32)` 파이프라인을 확장해 `1..20` 숫자를 생성 → 3의 배수만 필터링 → 10을 곱하기 → 최종 합계 출력하는 4단계 프로그램을 작성해 보세요.
3. 워커 풀 예제에서 각 작업이 임의로 실패(예: `job % 4 == 0`일 때 예외 발생)할 수 있다고 가정하고, `Channel(Result | Exception)`을 사용해 전체 작업을 중단하지 않고 성공 결과와 실패 목록을 각각 집계해 출력하세요.
4. 두 개의 가짜 API `Fiber`를 동시에 호출해 먼저 응답한 결과를 반환하되, 둘 다 `100.milliseconds` 안에 응답하지 않으면 `"fallback"`을 반환하는 `fetch_fastest` 메서드를 `select`와 `timeout`으로 작성해 보세요.
5. `Mutex`를 제거한 상태에서 위 14.6절의 카운터 예제를 실행해 보고, 왜 `50`이 나오지 않는지 협력적 멀티태스킹(`Fiber.yield`) 관점에서 설명해 보세요.

---

📖 [◀ 이전: 13장. 예외 처리와 안전한 파일/JSON 입출력](ch13-예외처리와파일JSON.md) | [목차](00-목차.md) | [다음: 15장. 컴파일 타임 매크로 기초 ▶](ch15-컴파일타임매크로.md)
