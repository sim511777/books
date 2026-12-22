# 16장. MailboxProcessor(에이전트)와 동시성

📖 [◀ 이전: 15장. 객체지향 기능과 C#/.NET 상호운용](ch15-객체지향과닷넷상호운용.md) | [목차](00-목차.md) | [다음: 17장. 테스트(xUnit/Expecto)와 도구 생태계 ▶](ch17-테스트와도구생태계.md)

---

현대의 애플리케이션은 수많은 비동기 요청과 백그라운드 작업을 동시에 처리해야 합니다. 14장에서 `async`와 `task` 컴퓨테이션 표현식으로 개별 비동기 작업을 깔끔하게 작성하는 방법을 배웠지만, 여러 비동기 작업이 **공유 상태(shared state)** 를 동시에 읽고 수정하기 시작하면 전혀 다른 차원의 문제가 나타납니다.

C#이나 Java 같은 전통적인 명령형 언어에서는 공유 메모리를 보호하기 위해 `lock`, `Monitor`, `SemaphoreSlim`, 동시성 컬렉션 등을 사용합니다. 그러나 락(lock)을 잘못 설계하면 데드락(deadlock), 경쟁 조건(race condition), 기아(starvation) 같은 재현하기 어려운 버그가 발생합니다.

F#은 .NET의 기본 동시성 도구를 그대로 활용할 수 있으면서도, 함수형 언어답게 **메시지 패싱(message passing)** 기반의 액터(Actor) 모델 구현체인 `MailboxProcessor<'Msg>`를 표준 라이브러리(`FSharp.Core`)에 기본 내장하고 있습니다. 이 장에서는 `MailboxProcessor`를 이용해 상태를 안전하게 캡슐화하고, 락 없는(lock-free) 동시성 프로그래밍을 구현하는 방법을 살펴봅니다.

---

## 16.1 동시성 문제와 액터 모델

먼저 왜 공유 가변 상태가 위험한지 짧은 예제로 확인해 보겠습니다. 다음 코드는 `mutable` 변수를 100개의 비동기 작업에서 동시에 증가시킵니다.

```fsharp
let runUnsafeCounter () =
    let mutable count = 0

    let incrementTask () = async {
        for _ in 1 .. 1000 do
            count <- count + 1
    }

    [ for _ in 1 .. 100 -> incrementTask () ]
    |> Async.Parallel
    |> Async.RunSynchronously
    |> ignore

    printfn "최종 카운트: %d (기대값: 100000)" count

runUnsafeCounter ()
```

실행해 보면 기대값인 `100000`이 아니라 실행할 때마다 다른 작은 숫자가 출력됩니다.

```text
최종 카운트: 73412 (기대값: 100000)
```

`count <- count + 1`은 겉보기에는 한 줄이지만 CPU 수준에서는 "읽기 → 1 더하기 → 쓰기"의 세 단계로 나뉩니다. 두 스레드가 동시에 같은 값을 읽고 각각 1을 더한 뒤 덮어쓰면 한 번의 증가가 증발해 버립니다.

### 공유 메모리 방식 vs 메시지 패싱 방식

| 구분 | 공유 메모리 + 락(`lock`) | 액터 모델(`MailboxProcessor`) |
| --- | --- | --- |
| 상태 접근 | 여러 스레드가 락을 획득해 직접 접근 | 에이전트 하나만 상태를 소유하고 수정 |
| 통신 방식 | 메서드 호출 + 메모리 공유 | 불변 메시지를 큐(메일박스)에 전송 |
| 주요 위험 | 데드락, 락 순서 오류, 경쟁 조건 | 메일박스 큐 적체, 단일 에이전트 병목 |
| 코드 가독성 | 락 범위가 커지면 추적 어려움 | 메시지 프로토콜(DU)이 명확하게 드러남 |
| F# 궁합 | 가변 상태 관리가 필요해 이질적 | 불변 상태 + 재귀 루프 + DU와 완벽히 호환 |

액터 모델의 핵심 원칙은 단순합니다. **"메모리를 공유해서 통신하지 말고, 통신으로 메모리를 공유하라."** 에이전트(MailboxProcessor)는 내부에 하나의 우편함(큐)을 두고, 외부에서 도착한 메시지를 **한 번에 하나씩 순차적으로** 꺼내어 처리합니다. 따라서 에이전트 내부의 상태에는 두 스레드가 동시에 접근할 수 없으며, 별도의 락 없이도 스레드 안전성(thread safety)이 보장됩니다.

---

## 16.2 MailboxProcessor 기본 구조

`MailboxProcessor<'Msg>`(별칭 `Agent<'T>`)를 생성하는 가장 일반적인 방법은 `MailboxProcessor.Start`를 호출하는 것입니다. 인자로는 `MailboxProcessor<'Msg> -> Async<unit>` 타입의 함수(에이전트 본문)를 넘깁니다.

가장 단순한 형태의 로거 에이전트를 만들어 보겠습니다.

```fsharp
type LogMessage =
    | Info of string
    | Warning of string
    | Error of string

let loggerAgent =
    MailboxProcessor<LogMessage>.Start(fun inbox ->
        let rec loop () = async {
            let! msg = inbox.Receive()
            match msg with
            | Info text    -> printfn "[INFO]  %s" text
            | Warning text -> printfn "[WARN]  %s" text
            | Error text   -> printfn "[ERROR] %s" text

            return! loop ()
        }

        loop ())

loggerAgent.Post(Info "서버가 시작되었습니다.")
loggerAgent.Post(Warning "응답 시간이 느려지고 있습니다.")
loggerAgent.Post(Error "데이터베이스 연결에 실패했습니다.")
```

위 코드의 동작 흐름을 하나씩 짚어 보겠습니다.

1. `inbox.Receive()`: 우편함에 메시지가 도착할 때까지 스레드를 블로킹하지 않고 비동기로 대기합니다. 메시지가 하나 이상 들어 있으면 가장 먼저 들어온(FIFO) 메시지를 꺼냅니다.
2. `let rec loop () = async { ... return! loop () }`: 하나의 메시지를 처리한 뒤 다시 `loop ()`를 꼬리 재귀(tail call) 형태로 호출합니다. F#의 `async` 계산식에서 `return!`을 사용하면 스택 오버플로우 없이 무한 루프를 유지할 수 있습니다.
3. `loggerAgent.Post(msg)`: 메시지를 우편함에 넣고 **즉시 반환**하는 비차단(fire-and-forget) 메서드입니다.

> **참고**: `MailboxProcessor.Start`는 생성과 동시에 에이전트를 시작합니다. 만약 에이전트를 생성한 뒤 이벤트 핸들러 등을 먼저 연결하고 나중에 시작하고 싶다면 `new MailboxProcessor<'Msg>(body)`로 인스턴스를 만든 후 `agent.Start()`를 호출하세요.

`MailboxProcessor`는 `type Agent<'T> = MailboxProcessor<'T>`처럼 타입 별칭을 정의해 사용하면 코드가 훨씬 간결해집니다.

---

## 16.3 상태를 안전하게 캡슐화하기

`MailboxProcessor`의 진가는 **상태(state)** 를 다룰 때 드러납니다. 가변(`mutable`) 변수를 외부에 노출하지 않고, 재귀 루프 함수의 **매개변수**로 현재 상태를 넘기면 완벽하게 불변이면서도 스레드 안전한 상태 머신이 완성됩니다.

16.1절에서 경쟁 조건이 발생했던 카운터를 `MailboxProcessor`로 다시 구현해 보겠습니다.

```fsharp
type CounterMsg =
    | Increment of amount: int
    | Decrement of amount: int
    | Reset
    | PrintCurrent

let counterAgent =
    MailboxProcessor<CounterMsg>.Start(fun inbox ->
        let rec loop currentCount = async {
            let! msg = inbox.Receive()
            let nextCount =
                match msg with
                | Increment n -> currentCount + n
                | Decrement n -> currentCount - n
                | Reset       -> 0
                | PrintCurrent ->
                    printfn "현재 카운트: %d" currentCount
                    currentCount

            return! loop nextCount
        }

        loop 0)

[ for _ in 1 .. 100 ->
    async {
        for _ in 1 .. 1000 do
            counterAgent.Post(Increment 1)
    } ]
|> Async.Parallel
|> Async.RunSynchronously
|> ignore

counterAgent.Post(PrintCurrent)
```

잠시 후 콘솔에 다음 결과가 출력됩니다.

```text
현재 카운트: 100000
```

락이 단 한 줄도 없고 `mutable` 키워드도 없지만, 100개의 비동기 작업이 동시에 1,000번씩 보낸 메시지 10만 개가 단 하나도 유실되지 않고 정확히 합산됩니다. `currentCount`는 `loop` 함수 내부에만 존재하므로 외부에서 임의로 값을 변경할 수 없습니다.

### 실용적인 패턴: 상태 캡슐화 클래스 래퍼

라이브러리나 애플리케이션 모듈에서 에이전트를 노출할 때는 `MailboxProcessor` 자체를 공개하기보다 멤버 메서드로 감싸는 것이 좋습니다. 호출자는 내부가 에이전트로 구현되었는지 신경 쓸 필요 없이 깔끔한 API만 사용할 수 있습니다.

```fsharp
type ShoppingCartItem = {
    ProductId: string
    Name: string
    Price: decimal
    Quantity: int
}

type private CartMsg =
    | Add of ShoppingCartItem
    | Remove of productId: string
    | Clear
    | GetItems of AsyncReplyChannel<ShoppingCartItem list>

type ShoppingCart() =
    let agent =
        MailboxProcessor<CartMsg>.Start(fun inbox ->
            let rec loop (items: Map<string, ShoppingCartItem>) = async {
                let! msg = inbox.Receive()
                match msg with
                | Add item ->
                    let updated =
                        match Map.tryFind item.ProductId items with
                        | Some existing ->
                            { existing with Quantity = existing.Quantity + item.Quantity }
                        | None -> item
                    return! loop (Map.add item.ProductId updated items)

                | Remove productId ->
                    return! loop (Map.remove productId items)

                | Clear ->
                    return! loop Map.empty

                | GetItems replyChannel ->
                    items |> Map.values |> Seq.toList |> replyChannel.Reply
                    return! loop items
            }

            loop Map.empty)

    member _.Add(item) = agent.Post(Add item)
    member _.Remove(productId) = agent.Post(Remove productId)
    member _.Clear() = agent.Post(Clear)
    member _.GetItemsAsync() = agent.PostAndAsyncReply(GetItems)
```

---

## 16.4 PostAndReply와 양방향 통신

앞의 `ShoppingCart` 예제에서 처음 등장한 `AsyncReplyChannel<'Reply>`는 에이전트에게 요청을 보내고 **응답을 받아야 할 때** 사용합니다.

| 메서드 | 동작 방식 | 권장 상황 |
| --- | --- | --- |
| `Post(msg)` | 메시지 전송 후 즉시 반환 | 응답이 필요 없는 단방향 알림(로깅 등) |
| `PostAndReply(buildMsg, ?timeout)` | 응답이 올 때까지 현재 스레드를 블로킹 | FSI 테스트, 단순 동기 코드 |
| `PostAndAsyncReply(buildMsg, ?timeout)` | 응답이 올 때까지 **비동기 대기** | 실제 서비스 코드, `async` 블록 내부 |
| `TryPostAndReply(buildMsg, ?timeout)` | 응답 또는 타임아웃 시 `None` 반환 | 응답 지연에 대비해야 하는 동기 코드 |
| `PostAndTryAsyncReply(buildMsg, ?timeout)` | 비동기 대기 후 타임아웃 시 `None` 반환 | 타임아웃 처리가 필요한 비동기 코드 |

> **참고**: `async` 워크플로 내부에서는 스레드 풀 고갈을 막기 위해 `PostAndReply` 대신 반드시 `PostAndAsyncReply`를 사용해야 합니다.

타임아웃 처리를 포함한 양방향 통신 예제를 살펴보겠습니다.

```fsharp
type CalcMsg =
    | Add of int * int * AsyncReplyChannel<int>
    | SlowDouble of int * AsyncReplyChannel<int>

let calcAgent =
    MailboxProcessor<CalcMsg>.Start(fun inbox ->
        let rec loop () = async {
            let! msg = inbox.Receive()
            match msg with
            | Add(a, b, reply) ->
                reply.Reply(a + b)
            | SlowDouble(x, reply) ->
                do! Async.Sleep 2000
                reply.Reply(x * 2)
            return! loop ()
        }
        loop ())

let demo () = async {
    let! sum = calcAgent.PostAndAsyncReply(fun ch -> Add(10, 25, ch))
    printfn "10 + 25 = %d" sum

    // 500ms 타임아웃 지정
    let! maybeDouble =
        calcAgent.PostAndTryAsyncReply((fun ch -> SlowDouble(7, ch)), timeout = 500)

    match maybeDouble with
    | Some v -> printfn "결과: %d" v
    | None   -> printfn "응답 시간이 초과되었습니다."
}

demo () |> Async.RunSynchronously
```

실행 결과는 다음과 같습니다.

```text
10 + 25 = 35
응답 시간이 초과되었습니다.
```

중요한 점 하나는 `reply.Reply(...)` 호출을 누락하지 않는 것입니다. 만약 특정 분기에서 예외가 발생하거나 `reply.Reply`를 호출하지 않고 루프로 돌아가면, 호출자는 타임아웃이 만료될 때까지 영원히 기다리게 됩니다.

---

## 16.5 에러 처리와 수명 주기 관리

`MailboxProcessor` 내부에서 처리되지 않은 예외가 발생하면 **에이전트 루프가 조용히 종료**됩니다. 이후에도 `Post`는 예외 없이 성공하는 것처럼 보이지만 메시지는 더 이상 처리되지 않고 큐에만 쌓입니다. 따라서 예외 처리와 `Error` 이벤트 구독은 필수입니다.

### 루프 내부의 방어적 예외 처리

메시지 하나가 잘못되어 예외가 나더라도 에이전트 전체가 죽지 않도록 `try ... with`로 메시지 처리부를 감싸는 것이 안전합니다.

```fsharp
type WorkMsg =
    | Divide of numerator: int * denominator: int * AsyncReplyChannel<Result<int, string>>

let safeAgent =
    MailboxProcessor<WorkMsg>.Start(fun inbox ->
        let rec loop () = async {
            let! msg = inbox.Receive()
            match msg with
            | Divide(a, b, reply) ->
                try
                    reply.Reply(Ok (a / b))
                with ex ->
                    reply.Reply(Error $"계산 실패: {ex.Message}")
            return! loop ()
        }
        loop ())
```

### Error 이벤트와 CancellationToken

예상치 못한 치명적 오류를 감시하기 위해 `agent.Error` 이벤트를 구독하고, 애플리케이션 종료 시 깔끔하게 에이전트를 멈추기 위해 `CancellationTokenSource`를 전달할 수 있습니다.

```fsharp
open System
open System.Threading

let cts = new CancellationTokenSource()

let monitoredAgent =
    new MailboxProcessor<string>(
        (fun inbox ->
            let rec loop () = async {
                let! msg = inbox.Receive()
                if msg = "boom" then
                    failwith "치명적 오류가 발생했습니다!"
                printfn "처리 완료: %s" msg
                return! loop ()
            }
            loop ()),
        cancellationToken = cts.Token)

monitoredAgent.Error.Add(fun ex ->
    printfn "[ALERT] 에이전트 비정상 종료: %s" ex.Message)

monitoredAgent.Start()
monitoredAgent.Post("정상 작업")
monitoredAgent.Post("boom")

// 종료 시
cts.Cancel()
cts.Dispose()
```

---

## 16.6 실전 예제: TTL 인메모리 캐시 에이전트

이제 지금까지 배운 내용을 모두 종합해 만료 시간(TTL)을 지원하는 스레드 안전한 인메모리 캐시를 만들어 보겠습니다.

```fsharp
open System

type CacheEntry<'V> = {
    Value: 'V
    ExpiresAt: DateTimeOffset
}

type private CacheMsg<'K, 'V> =
    | Set of key: 'K * value: 'V * ttl: TimeSpan
    | TryGet of key: 'K * AsyncReplyChannel<'V option>
    | Remove of key: 'K
    | PurgeExpired
    | Count of AsyncReplyChannel<int>

type TtlCache<'K, 'V when 'K: comparison>() =
    let agent =
        MailboxProcessor<CacheMsg<'K, 'V>>.Start(fun inbox ->
            let isExpired now entry = entry.ExpiresAt <= now

            let rec loop (store: Map<'K, CacheEntry<'V>>) = async {
                let! msg = inbox.Receive()
                let now = DateTimeOffset.UtcNow

                match msg with
                | Set(key, value, ttl) ->
                    let entry = { Value = value; ExpiresAt = now.Add(ttl) }
                    return! loop (Map.add key entry store)

                | TryGet(key, reply) ->
                    match Map.tryFind key store with
                    | Some entry when not (isExpired now entry) ->
                        reply.Reply(Some entry.Value)
                        return! loop store
                    | Some _ ->
                        // 만료된 항목은 즉시 정리
                        reply.Reply(None)
                        return! loop (Map.remove key store)
                    | None ->
                        reply.Reply(None)
                        return! loop store

                | Remove key ->
                    return! loop (Map.remove key store)

                | PurgeExpired ->
                    let active =
                        store |> Map.filter (fun _ entry -> not (isExpired now entry))
                    return! loop active

                | Count reply ->
                    reply.Reply(store.Count)
                    return! loop store
            }

            loop Map.empty)

    member _.Set(key, value, ttl) = agent.Post(Set(key, value, ttl))
    member _.TryGetAsync(key) = agent.PostAndAsyncReply(fun ch -> TryGet(key, ch))
    member _.Remove(key) = agent.Post(Remove key)
    member _.PurgeExpired() = agent.Post(PurgeExpired)
    member _.CountAsync() = agent.PostAndAsyncReply(Count)

let testCache () = async {
    let cache = TtlCache<string, string>()

    cache.Set("user:1", "김민수", TimeSpan.FromSeconds 2.0)
    cache.Set("user:2", "이서연", TimeSpan.FromMilliseconds 300.0)

    let! u1 = cache.TryGetAsync("user:1")
    printfn "즉시 조회 user:1 = %A" u1

    do! Async.Sleep 500

    let! u2 = cache.TryGetAsync("user:2")
    let! count = cache.CountAsync()
    printfn "500ms 후 user:2 = %A, 남은 항목 수 = %d" u2 count
}

testCache () |> Async.RunSynchronously
```

실행 결과는 다음과 같습니다.

```text
즉시 조회 user:1 = Some "김민수"
500ms 후 user:2 = None, 남은 항목 수 = 1
```

여러 비동기 작업이 동시에 `Set`과 `TryGetAsync`를 호출하더라도 내부 `Map<'K, CacheEntry<'V>>`는 오직 하나의 에이전트 루프에서만 갱신되므로 데이터 손상이나 예외가 발생하지 않습니다.

---

## 16.7 MailboxProcessor 사용 시 주의점과 대안

`MailboxProcessor`는 매우 강력하지만 만능은 아닙니다. 실무에서 자주 겪는 주의점과 대안을 정리해 두겠습니다.

1. **에이전트 내부에서 블로킹 I/O를 하지 마세요**: 하나의 메시지를 처리하는 동안 동기적 네트워크 호출이나 `Thread.Sleep`을 수행하면 뒤에 줄 서 있는 모든 메시지가 지연됩니다. 반드시 `do!`, `let!`을 이용한 비동기 I/O를 사용하세요.
2. **단일 에이전트 병목 주의**: 모든 요청이 단일 에이전트로 몰리면 CPU 코어를 하나만 사용하는 것과 같아집니다. 무거운 계산은 에이전트 밖에서 `Async.Parallel`로 병렬 처리하고, 에이전트는 상태 조율(coordination)만 담당하게 하세요.
3. **무제한 큐 크기**: `MailboxProcessor`의 내부 큐는 크기에 제한이 없습니다. 생산자(producer)가 소비자(consumer)보다 훨씬 빠르면 메모리 사용량이 계속 늘어날 수 있습니다.
4. **대안 도구 선택**: 배압(backpressure)이 필요한 고성능 생산자-소비자 파이프라인에서는 .NET 표준 `System.Threading.Channels.Channel<'T>`가 더 적합할 수 있습니다.

| 상황 | 추천 도구 |
| --- | --- |
| 소~중규모 상태 캡슐화, 순차 처리 보장 | `MailboxProcessor<'Msg>` |
| 배압(bounded queue)과 고처리량 스트리밍 필요 | `System.Threading.Channels.Channel<'T>` |
| 상태 없는 독립적인 작업의 병렬 실행 | `Async.Parallel` 또는 `Task.WhenAll` |
| 다중 노드/서버 간 분산 액터 시스템 | Akka.NET 또는 Microsoft Orleans |

> **참고**: `MailboxProcessor`에는 우선순위나 특정 조건에 맞는 메시지를 먼저 꺼내는 `inbox.Scan` 메서드도 있습니다. 하지만 큐 전체를 매번 스캔하므로 메시지가 많이 쌓이면 성능이 저하될 수 있으니 신중하게 사용해야 합니다.

---

## 요약

- 공유 가변 상태에 여러 스레드가 접근하면 경쟁 조건이 발생하며, 락(lock)을 잘못 다루면 데드락 등 복잡한 버그가 생깁니다.
- `MailboxProcessor<'Msg>`는 내부 메일박스에서 메시지를 **한 번에 하나씩 순차적으로** 처리하여 락 없이도 스레드 안전성을 보장합니다.
- 불변 상태를 `let rec loop state = async { ... return! loop nextState }` 형태로 전달하면 판별 공용체(DU) 메시지 프로토콜과 완벽하게 어우러집니다.
- `Post`는 단방향 비차단 전송이며, 응답이 필요할 때는 `AsyncReplyChannel<'Reply>`와 `PostAndAsyncReply`를 사용합니다.
- 에이전트 내부의 미처리 예외는 루프를 종료시키므로, `try ... with`, `Error` 이벤트 구독, `CancellationToken` 관리가 중요합니다.
- 에이전트 안에서는 블로킹 호출을 피하고, 제한된 큐(배압)가 필요한 고성능 파이프라인에서는 `System.Threading.Channels`를 고려하세요.

---

## 연습문제

1. **은행 계좌 에이전트**: `Deposit of decimal`, `Withdraw of decimal * AsyncReplyChannel<Result<decimal, string>>`, `GetBalance of AsyncReplyChannel<decimal>` 메시지를 처리하는 `BankAccountAgent`를 작성해 보세요. 잔액이 부족할 때 `Withdraw`는 `Error "잔액이 부족합니다."`를 반환하고 잔액을 변경하지 않아야 합니다.
2. **메시지 로거 버퍼링**: 16.2절의 `loggerAgent`를 확장하여, 로그가 즉시 출력되지 않고 내부 리스트에 쌓였다가 5개가 모이거나 `Flush` 메시지를 받을 때 한꺼번에 출력하도록 수정해 보세요.
3. **경쟁 조건 재현과 해결**: 16.1절의 안전하지 않은 카운터 코드와 `MailboxProcessor` 기반 카운터 코드를 모두 실행해 보고, 왜 전자는 매번 다른 결과가 나오고 후자는 항상 `100000`이 나오는지 자신의 말로 설명해 보세요.
4. **타임아웃 실험**: 16.4절의 `calcAgent`에서 `SlowDouble`을 호출할 때 타임아웃을 `500ms`와 `3000ms`로 각각 설정해 보고 결과의 차이를 확인하세요.
5. **설계 판단**: 다음 두 상황 중 각각 `MailboxProcessor`와 `Async.Parallel` 중 무엇이 더 적합한지 선택하고 이유를 적어 보세요.
   - (a) 1,000개의 서로 다른 URL에서 HTML을 동시에 다운로드하기
   - (b) 여러 웹소켓 연결에서 들어오는 채팅 메시지를 방별로 순서대로 브로드캐스트하기

---

📖 [◀ 이전: 15장. 객체지향 기능과 C#/.NET 상호운용](ch15-객체지향과닷넷상호운용.md) | [목차](00-목차.md) | [다음: 17장. 테스트(xUnit/Expecto)와 도구 생태계 ▶](ch17-테스트와도구생태계.md)
