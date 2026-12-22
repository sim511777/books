# 14장. BEAM 동시성과 gleam/otp 액터 기초

📖 [◀ 이전: 13장. 재귀와 gleam/list·dict·set 활용](ch13-재귀와표준컬렉션.md) | [목차](00-목차.md) | [다음: 15장. Erlang/Elixir와 JavaScript FFI 연동 ▶](ch15-Erlang과JS상호운용.md)

---

Gleam이 Erlang VM(BEAM)을 주요 타겟으로 선택한 가장 큰 이유 중 하나는 **검증된 동시성 모델**입니다. BEAM은 수십만 개에서 수백만 개에 이르는 **경량 프로세스(lightweight process)**를 동시에 실행하고, 공유 메모리 대신 **메시지 패싱(message passing)**으로 안전하게 통신합니다.

Erlang과 Elixir는 런타임의 유연성을 얻는 대신 잘못된 타입의 메시지를 보내도 컴파일 시점에는 알 수 없다는 한계가 있었습니다. Gleam은 **`Subject(message)`**라는 타입을 통해 OTP 액터 모델 위에 **컴파일 타임 타입 안전성**을 얹어 줍니다.

이 장에서는 필요한 패키지 설치부터 `gleam/erlang/process`의 기본 동작, `gleam/otp/actor`로 상태를 안전하게 관리하는 액터 만들기, 그리고 요청-응답 패턴까지 단계별로 살펴봅니다.

> **참고**: 이 장의 동시성 기능(`gleam/erlang/process`, `gleam/otp/actor`)은 **BEAM(Erlang) 타겟 전용**입니다. JavaScript 타겟에서는 싱글 스레드 이벤트 루프 모델(`Promise` 등)을 사용합니다.

---

## 14.1 BEAM 프로세스란 무엇인가?

운영체제(OS) 스레드와 달리 BEAM 프로세스는 VM이 직접 스케줄링하는 아주 가벼운 실행 단위입니다.

| 특성 | OS 스레드 | BEAM 프로세스 |
| --- | --- | --- |
| 생성 비용 | 무거움 (수 MB 스택 할당) | 매우 가벼움 (초기 수 KB 메모리) |
| 동시 실행 수 | 수백~수천 개 수준 | 수십만~수백만 개 가능 |
| 메모리 공유 | 메모리 공유 → 락(Lock)/뮤텍스 필요 | **완전 격리** → 불변 데이터 메시지 복사 |
| 장애 전파 | 한 스레드 크래시가 전체 프로세스 종료 가능 | 격리되어 슈퍼바이저가 해당 프로세스만 재시작 |

Gleam의 데이터는 모두 불변이므로, 두 프로세스가 동시에 같은 상태를 수정해 발생하는 경쟁 상태(race condition)가 원천적으로 차단됩니다. 상태를 유지하고 싶다면 **그 상태를 소유한 액터 프로세스 하나**를 띄우고, 다른 프로세스들은 오직 메시지를 보내 상태 변경을 요청합니다.

---

## 14.2 프로젝트에 패키지 추가하기

동시성과 OTP 액터를 사용하려면 `gleam_erlang`과 `gleam_otp` 패키지를 추가합니다.

```bash
gleam add gleam_erlang gleam_otp
```

`gleam.toml`의 `[dependencies]` 섹션에 두 패키지가 자동으로 등록됩니다.

---

## 14.3 `gleam/erlang/process`: `Subject`와 기본 메시지 패싱

Erlang/Elixir에서 `PID`는 아무 타입의 메시지나 받을 수 있는 주소입니다. 반면 Gleam의 **`Subject(message)`**는 "특정 `message` 타입만 받을 수 있는 타입 안전한 우편함(mailbox) 참조"입니다.

![Subject 기반 타입 안전 액터 통신](images/ch14-gleam-actor.svg)

위 그림처럼 호출자(Caller Process)가 `Subject(CounterMsg)`를 가지고 있다면, 컴파일러는 `process.send(subj, Inc)`처럼 `CounterMsg` 타입에 속하는 값만 보낼 수 있도록 엄격하게 검사합니다. 만약 엉뚱한 문자열이나 정수를 보내려 하면 **컴파일 에러**가 발생합니다.

### 간단한 프로세스 생성과 메시지 주고받기

```gleam
import gleam/erlang/process
import gleam/io

pub fn main() {
  // String 타입의 메시지만 받는 우편함 생성
  let inbox: process.Subject(String) = process.new_subject()

  // 새 경량 프로세스 실행
  process.spawn(fn() {
    process.sleep(100)
    process.send(inbox, "안녕하세요, 자식 프로세스입니다!")
  })

  io.println("메시지를 기다리는 중...")

  // 최대 1000ms 동안 메시지를 대기
  case process.receive(inbox, within: 1000) {
    Ok(msg) -> io.println("수신: " <> msg)
    Error(Nil) -> io.println("시간 초과!")
  }
}
```

실행 결과:

```text
메시지를 기다리는 중...
수신: 안녕하세요, 자식 프로세스입니다!
```

핵심 함수 세 가지를 정리하면 다음과 같습니다.

- `process.new_subject()`: 현재 프로세스가 메시지를 수신할 새 `Subject(a)`를 만듭니다.
- `process.spawn(fn)`: 새로운 BEAM 프로세스를 비동기로 시작합니다.
- `process.send(subject, message)`: 대상 `Subject`에 메시지를 보냅니다(기다리지 않고 즉시 반환).
- `process.receive(subject, within: ms)`: 지정한 시간(밀리초) 안에 메시지가 도착하면 `Ok(msg)`, 아니면 `Error(Nil)`을 반환합니다.

---

## 14.4 `gleam/otp/actor`: 상태 있는 액터 만들기

매번 `process.spawn`과 재귀 루프를 직접 작성하는 대신, 표준 OTP 패턴을 캡슐화한 **`gleam/otp/actor`** 모듈을 사용합니다. 액터를 설계할 때는 먼저 다음 세 가지를 정의합니다.

1. **메시지 타입(`Msg`)**: 액터가 처리할 수 있는 모든 명령과 질의
2. **상태 타입(`State`)**: 액터가 내부에 유지할 불변 상태
3. **메시지 핸들러(`handle_message`)**: 현재 상태와 메시지를 받아 다음 동작(`actor.continue(new_state)` 또는 `actor.stop()`)을 결정하는 함수

### 카운터 액터 예제

`gleam_otp` 1.x의 빌더 API로 타입 안전한 카운터 액터를 구현해 보겠습니다.

```gleam
import gleam/erlang/process.{type Subject}
import gleam/int
import gleam/io
import gleam/otp/actor

// 1. 액터가 받을 수 있는 메시지 정의
pub type CounterMessage {
  Increment
  Add(amount: Int)
  Get(reply_to: Subject(Int))
  Shutdown
}

// 2. 메시지 처리 함수
fn handle_message(
  state: Int,
  message: CounterMessage,
) -> actor.Next(Int, CounterMessage) {
  case message {
    Increment -> actor.continue(state + 1)

    Add(amount) -> actor.continue(state + amount)

    Get(reply_to) -> {
      process.send(reply_to, state)
      actor.continue(state)
    }

    Shutdown -> actor.stop()
  }
}

pub fn main() {
  // 3. 액터 시작 (초기 상태 0)
  let assert Ok(started) =
    actor.new(0)
    |> actor.on_message(handle_message)
    |> actor.start

  let counter: Subject(CounterMessage) = started.data

  // 비동기 상태 변경 (fire-and-forget)
  process.send(counter, Increment)
  process.send(counter, Add(10))
  process.send(counter, Increment)

  // 동기 요청-응답 (request-reply)
  let current = process.call(counter, waiting: 1000, sending: Get)
  io.println("현재 카운트: " <> int.to_string(current))

  // 액터 정상 종료
  process.send(counter, Shutdown)
}
```

실행 결과:

```text
현재 카운트: 12
```

> **참고**: 만약 예전 버전의 `gleam_otp` 0.x 문서를 보신다면 `actor.start(0, handle_message)` 형태를 마주칠 수 있습니다. `gleam_otp` 1.0부터는 위 예제처럼 `actor.new(state) |> actor.on_message(handler) |> actor.start` 빌더 스타일이 표준이며, 반환값의 `.data` 필드로 `Subject(msg)`를 꺼내 사용합니다. 또한 `process.call`의 타임아웃 인수 이름도 버전에 따라 `waiting:` 또는 위치 인수로 다를 수 있으니 프로젝트의 `gleam_erlang` 버전을 확인하세요.

### `process.call`이 동작하는 원리

`Get(reply_to: Subject(Int))`는 액터에 응답용 임시 우편함을 동봉해서 보내는 **요청-응답(request-reply)** 패턴입니다. `process.call`은 내부적으로 다음 과정을 대신 수행해 줍니다.

1. 호출자 프로세스가 일회용 `reply_subject`를 생성합니다.
2. `Get(reply_subject)` 메시지를 액터에게 보냅니다.
3. 지정한 타임아웃(`waiting: 1000`) 동안 `reply_subject`에서 응답을 기다립니다.
4. 액터가 `process.send(reply_to, state)`로 답을 보내면 그 값을 반환합니다.

호출자가 보낸 응답 우편함의 타입이 `Subject(Int)`로 고정되어 있으므로, 액터가 실수로 `String`을 답장으로 보내려 하면 **컴파일 단계에서 즉시 차단**됩니다.

---

## 14.5 실전 예제: 액터를 모듈로 감싸기

실무에서는 호출자가 메시지 변형(`Increment`, `Get` 등)을 직접 다루게 하기보다, **불투명 타입(Opaque Type)**과 공개 API 함수로 액터를 감싸는 것이 훨씬 안전하고 읽기 좋습니다.

```gleam
import gleam/dict.{type Dict}
import gleam/erlang/process.{type Subject}
import gleam/option.{type Option, None, Some}
import gleam/otp/actor

// 외부에 내부 메시지 구조를 감추기 위한 불투명 타입
pub opaque type Store {
  Store(subject: Subject(Message))
}

type Message {
  Put(key: String, value: String)
  Get(key: String, reply_to: Subject(Option(String)))
  Delete(key: String)
}

pub fn start() -> Result(Store, actor.StartError) {
  case
    actor.new(dict.new())
    |> actor.on_message(handle_message)
    |> actor.start
  {
    Ok(started) -> Ok(Store(subject: started.data))
    Error(err) -> Error(err)
  }
}

pub fn put(store: Store, key: String, value: String) -> Nil {
  process.send(store.subject, Put(key, value))
}

pub fn get(store: Store, key: String) -> Option(String) {
  process.call(store.subject, waiting: 1000, sending: fn(reply) {
    Get(key, reply)
  })
}

pub fn delete(store: Store, key: String) -> Nil {
  process.send(store.subject, Delete(key))
}

fn handle_message(
  state: Dict(String, String),
  message: Message,
) -> actor.Next(Dict(String, String), Message) {
  case message {
    Put(key, value) -> actor.continue(dict.insert(state, key, value))

    Get(key, reply_to) -> {
      let value = case dict.get(state, key) {
        Ok(v) -> Some(v)
        Error(Nil) -> None
      }
      process.send(reply_to, value)
      actor.continue(state)
    }

    Delete(key) -> actor.continue(dict.delete(state, key))
  }
}
```

이제 사용하는 쪽에서는 OTP나 `Subject`의 존재를 전혀 몰라도 일반 함수처럼 안전하게 호출할 수 있습니다.

```gleam
import gleam/io
import gleam/option.{None, Some}
import kv_store

pub fn main() {
  let assert Ok(store) = kv_store.start()

  kv_store.put(store, "lang", "Gleam")
  kv_store.put(store, "vm", "BEAM")

  case kv_store.get(store, "lang") {
    Some(value) -> io.println("lang = " <> value)
    None -> io.println("키를 찾을 수 없습니다.")
  }

  kv_store.delete(store, "vm")
}
```

---

## 14.6 장애 격리와 슈퍼바이저(Supervisor) 개념

BEAM 생태계의 유명한 철학은 **"그냥 죽게 두라(Let it crash)"**입니다. 예상치 못한 오류가 발생한 프로세스를 억지로 복구하려 애쓰는 대신, 해당 프로세스만 깨끗이 종료하고 **슈퍼바이저(supervisor)**가 깨끗한 초기 상태로 다시 시작하도록 맡기는 전략입니다.

`gleam_otp`는 `gleam/otp/static_supervisor`를 통해 정적으로 타입이 검사되는 슈퍼비전 트리를 제공합니다.

- **OneForOne**: 자식 액터 중 하나가 종료되면 **그 자식만** 재시작합니다. (가장 흔한 전략)
- **OneForAll**: 자식 중 하나가 종료되면 모든 자식을 종료한 뒤 전부 다시 시작합니다.
- **RestForOne**: 종료된 자식과 그 이후에 시작된 자식들만 순서대로 다시 시작합니다.

단순한 액터는 `actor.start`로 직접 띄워 학습하고, 실제 서버 애플리케이션에서는 웹 서버·DB 풀·캐시 액터 등을 슈퍼바이저 아래에 두어 장애 발생 시 자동으로 복구되도록 구성합니다.

---

## 14.7 동시성 사용 시 주의할 점

1. **긴 작업을 액터 안에서 블로킹하지 않기**: 액터는 메시지를 한 번에 하나씩 순서대로 처리합니다. 한 메시지 처리에 5초가 걸리면 그동안 뒤에 쌓인 모든 메시지가 대기합니다. 무거운 작업은 별도 프로세스로 `process.spawn`해 분리하세요.
2. **타임아웃 의식하기**: `process.call`이 영원히 멈추지 않도록 적절한 타임아웃(`waiting:`)을 설정하세요. 액터가 죽거나 과부하 상태일 때 호출자가 무한 대기하는 것을 막아 줍니다.
3. **불필요한 액터 남발 피하기**: 단순히 순수 계산을 병렬화하거나 데이터를 변환하는 작업이라면 굳이 상태를 가진 액터를 만들 필요 없이 함수와 컬렉션으로 처리하는 편이 훨씬 단순합니다.

---

## 요약

- BEAM은 메모리 공유 없이 **경량 프로세스**와 **메시지 패싱**으로 동시성을 안전하게 구현합니다.
- Gleam의 **`Subject(msg)`**는 특정 메시지 타입만 허용하는 우편함 참조로, 잘못된 메시지 전송을 **컴파일 타임에 차단**합니다.
- **`gleam/erlang/process`**는 `new_subject`, `spawn`, `send`, `receive`, `call` 같은 기본 동시성 도구를 제공합니다.
- **`gleam/otp/actor`**를 사용하면 상태 타입, 메시지 타입, 핸들러 함수를 조합해 깔끔하게 상태 있는 액터를 구현할 수 있습니다.
- 액터를 **불투명 타입(`opaque type`)**과 공개 함수로 감싸면 내부 메시지 구조를 숨기고 안전한 API를 제공할 수 있습니다.
- 장애 복구가 필요한 운영 환경에서는 **슈퍼바이저**를 사용해 종료된 액터를 자동으로 재시작합니다.

---

## 연습문제

1. **메시지 보강**: 본문의 `CounterMessage`에 `Decrement`와 `Reset` 변형을 추가하고, `handle_message`를 수정해 동작을 확인해 보세요.
2. **잔고 액터**: 초기 잔고(정수)를 받아 `Deposit(Int)`, `Withdraw(amount: Int, reply_to: Subject(Result(Int, String)))`, `Balance(Subject(Int))`를 처리하는 은행 계좌 액터를 구현해 보세요. 잔고가 부족할 때는 상태를 변경하지 않고 `Error("잔고 부족")`을 반환해야 합니다.
3. **병렬 작업 수집**: 3개의 `process.spawn`을 동시에 띄워 각각 다른 시간(`100ms`, `200ms`, `150ms`) 동안 `process.sleep`한 뒤 하나의 `Subject(String)`로 완료 메시지를 보내게 하고, 메인 프로세스에서 `process.receive`를 3번 호출해 모두 수집해 보세요.
4. **모듈 캡슐화**: 2번의 은행 계좌 액터를 `opaque type Account`로 감싸 `open`, `deposit`, `withdraw`, `balance` 함수만 공개하는 모듈로 리팩터링해 보세요.
5. **개념 확인**: `process.send`와 `process.call`의 차이를 설명하고, 어떤 상황에서 각각을 선택하는 것이 적절한지 정리해 보세요.

---

📖 [◀ 이전: 13장. 재귀와 gleam/list·dict·set 활용](ch13-재귀와표준컬렉션.md) | [목차](00-목차.md) | [다음: 15장. Erlang/Elixir와 JavaScript FFI 연동 ▶](ch15-Erlang과JS상호운용.md)
