# 16장. Future와 비동기 동시성 프로그래밍

📖 [◀ 이전: 15장. 확장 메서드와 opaque 타입](ch15-확장메서드와opaque타입.md) | [목차](00-목차.md) | [다음: 17장. Java 상호운용, sbt 프로젝트와 테스트 ▶](ch17-Java상호운용과테스트.md)

---

현대 소프트웨어는 단일 스레드에서 순차적으로 계산만 수행하는 경우가 드뭅니다. 웹 API를 여러 번 호출해 응답을 합치거나, 데이터베이스 쿼리와 파일 입출력을 기다리는 동안 다른 요청을 처리해야 합니다. 이때 작업을 스레드 단위로 직접 관리하면 코드가 복잡해지고, 데드락(Deadlock)이나 경쟁 상태(Race Condition) 같은 찾기 어려운 버그가 쉽게 생깁니다.

Scala 표준 라이브러리는 이런 문제를 함수형 스타일로 다루기 위해 `scala.concurrent.Future`와 `Promise`를 제공합니다. 이 장에서는 `ExecutionContext`의 역할부터 `Future` 생성과 조합, 에러 복구, 병렬 실행 시 주의할 점, `Promise`를 이용한 저수준 연동, 그리고 실무에서 `Await.result`를 다루는 원칙까지 Scala 3 기준으로 살펴봅니다.

## 16.1 동시성, 병렬성, 그리고 Future

본격적으로 코드를 작성하기 전에 용어를 분명히 정리해 둡시다.

- **동시성(Concurrency)**: 여러 작업이 겹치는 시간 구간에 진행되는 구조적 특성입니다. 단일 코어에서도 작업을 잘게 쪼개 번갈아 실행하면 동시성을 구현할 수 있습니다.
- **병렬성(Parallelism)**: 여러 CPU 코어가 같은 시점에 서로 다른 작업을 실제로 동시에 수행하는 것입니다.
- **비동기(Asynchronous)**: 오래 걸리는 작업이 끝날 때까지 호출한 스레드를 붙잡아 두지(blocking) 않고, 결과가 준비되면 후속 동작을 이어 가는 방식입니다.

Scala의 `Future[T]`는 **"아직 계산 중이거나 앞으로 완료될 `T` 타입의 값"** 을 나타내는 불변 컨테이너입니다. `Option[T]`가 값의 존재 여부를, `Try[T]`가 계산의 성공과 실패를 표현한다면, `Future[T]`는 거기에 **시간(비동기 완료)** 이라는 차원을 더한 타입입니다.

| 상태 | 의미 | 보유 값 |
| --- | --- | --- |
| 진행 중(Pending) | 아직 결과가 도착하지 않음 | 없음 |
| 성공(Completed - Success) | 계산이 정상적으로 끝남 | `Success(value: T)` |
| 실패(Completed - Failure) | 예외로 계산이 중단됨 | `Failure(ex: Throwable)` |

`Future`는 한 번 성공하거나 실패하면 상태가 바뀌지 않습니다. 따라서 여러 스레드가 같은 `Future`의 결과를 동시에 읽더라도 안전합니다.

## 16.2 ExecutionContext와 Future 생성

`Future`는 스스로 스레드를 만들지 않습니다. 작업을 어느 스레드 풀에 맡길지 알려 주는 `ExecutionContext`가 필요합니다. Scala 3에서는 이 값이 `using` 파라미터로 전달되며, 간단한 예제나 애플리케이션에서는 전역 기본 풀을 `given`으로 가져와 사용합니다.

```scala
import scala.concurrent.{Await, ExecutionContext, Future}
import scala.concurrent.duration.*

given ExecutionContext = ExecutionContext.global

def fetchPrice(symbol: String): Future[Double] = Future:
  Thread.sleep(200) // 네트워크 지연을 흉내 냄
  symbol match
    case "SCALA" => 42.5
    case "JVM"   => 108.0
    case other   => throw new NoSuchElementException(s"알 수 없는 종목: $other")

@main def basicFutureDemo(): Unit =
  val priceFuture: Future[Double] = fetchPrice("SCALA")
  println("요청을 보냈습니다. 결과를 기다리는 중...")
  val price = Await.result(priceFuture, 2.seconds)
  println(s"SCALA 가격: $price")
```

실행 결과는 다음과 같습니다.

```text
요청을 보냈습니다. 결과를 기다리는 중...
SCALA 가격: 42.5
```

> **참고**: `ExecutionContext.Implicits.global`을 임포트해도 같은 전역 `ExecutionContext`가 스코프에 들어오지만, Scala 3에서는 `given ExecutionContext = ExecutionContext.global`처럼 명시적으로 선언해 두면 어떤 실행 컨텍스트를 쓰는지 한눈에 드러납니다.

### ExecutionContext 선택 시 주의점

`ExecutionContext.global`은 내부적으로 JVM의 `ForkJoinPool`을 사용하며, 기본 병렬도는 CPU 코어 수에 맞춰 설정됩니다. 따라서 CPU 연산 위주 작업에는 잘 맞지만, **파일 I/O나 블로킹 HTTP 호출, `Thread.sleep` 같은 블로킹 작업**을 많이 넣으면 스레드 풀이 금세 고갈됩니다.

실무에서 블로킹 작업을 다룰 때는 두 가지 전략을 씁니다.

1. **별도의 블로킹 전용 `ExecutionContext` 사용**: `Executors.newFixedThreadPool` 또는 `newCachedThreadPool`을 `ExecutionContext.fromExecutorService`로 감싸 블로킹 호출만 격리합니다.
2. **`scala.concurrent.blocking` 블록 활용**: `Future` 내부의 블로킹 구간을 `blocking { ... }`으로 감싸면, `ForkJoinPool`이 필요할 때 보완 스레드를 생성해 기아 상태(starvation)를 완화합니다.

```scala
import java.util.concurrent.Executors
import scala.concurrent.{ExecutionContext, Future, blocking}

val blockingPool = Executors.newFixedThreadPool(4)
val blockingEc: ExecutionContext = ExecutionContext.fromExecutorService(blockingPool)

def readLegacySource(): Future[String] =
  Future {
    blocking {
      Thread.sleep(300) // 블로킹 I/O 가정
      "레거시 데이터"
    }
  }(using blockingEc)
```

애플리케이션 종료 시에는 직접 만든 `blockingPool.shutdown()`을 호출해 스레드 자원을 정리해야 합니다.

### 이미 알고 있는 값으로 Future 만들기

캐시에 이미 값이 있거나 테스트에서 즉시 완료된 `Future`가 필요할 때는 `Future.successful`, `Future.failed`, `Future.fromTry`를 사용합니다. 이 메서드들은 별도의 스레드에 작업을 스케줄링하지 않아 가볍고 빠릅니다.

```scala
import scala.concurrent.Future
import scala.util.Try

val cached: Future[Int] = Future.successful(100)
val invalid: Future[Int] = Future.failed(new IllegalArgumentException("잘못된 입력"))
val parsed: Future[Int] = Future.fromTry(Try("42".toInt))
```

## 16.3 Future 변환과 조합

`Future`의 진가는 콜백을 중첩하지 않고도 `map`, `flatMap`, `filter`, 그리고 `for`-comprehension으로 비동기 파이프라인을 선언적으로 조합할 수 있다는 데 있습니다.

```scala
import scala.concurrent.{Await, ExecutionContext, Future}
import scala.concurrent.duration.*

given ExecutionContext = ExecutionContext.global

case class User(id: Int, name: String)
case class Order(id: Int, userId: Int, amount: Int)

def findUser(id: Int): Future[User] = Future:
  Thread.sleep(100)
  User(id, s"사용자$id")

def findLatestOrder(userId: Int): Future[Order] = Future:
  Thread.sleep(100)
  Order(501, userId, 35_000)

def formatReceipt(user: User, order: Order): String =
  s"${user.name}님의 최근 주문 #${order.id}: ${order.amount}원"

@main def composeFutureDemo(): Unit =
  val receiptFuture: Future[String] =
    for
      user  <- findUser(1)
      order <- findLatestOrder(user.id)
      if order.amount > 0
    yield formatReceipt(user, order)

  println(Await.result(receiptFuture, 2.seconds))
```

실행 결과:

```text
사용자1님의 최근 주문 #501: 35000원
```

### 매우 중요한 함정: 순차 실행 vs 병렬 실행

`for`-comprehension은 내부적으로 `flatMap`으로 변환됩니다. 즉, 앞선 `Future`가 **완료된 뒤에야** 다음 제너레이터의 표현식이 평가됩니다. 서로 의존성이 없는 두 작업을 `for` 안에서 바로 호출하면 병렬이 아니라 순차로 실행되어 실행 시간이 두 배가 됩니다.

```scala
import scala.concurrent.{Await, ExecutionContext, Future}
import scala.concurrent.duration.*

given ExecutionContext = ExecutionContext.global

def slowTask(name: String, ms: Long): Future[String] = Future:
  Thread.sleep(ms)
  s"$name 완료"

// 순차 실행: 약 400ms 소요
def sequential(): Future[(String, String)] =
  for
    a <- slowTask("A", 200)
    b <- slowTask("B", 200)
  yield (a, b)

// 병렬 실행: 약 200ms 소요 (for 바깥에서 먼저 시작)
def parallel(): Future[(String, String)] =
  val fa = slowTask("A", 200)
  val fb = slowTask("B", 200)
  for
    a <- fa
    b <- fb
  yield (a, b)

@main def parallelVsSequential(): Unit =
  val t1 = System.nanoTime()
  Await.result(sequential(), 2.seconds)
  println(s"순차 실행: ${(System.nanoTime() - t1) / 1_000_000}ms")

  val t2 = System.nanoTime()
  Await.result(parallel(), 2.seconds)
  println(s"병렬 실행: ${(System.nanoTime() - t2) / 1_000_000}ms")
```

Scala의 `Future`는 생성되는 즉시(**eager**) 실행을 시작합니다. 따라서 독립적인 작업들은 `for`-comprehension 바깥에서 `val`로 먼저 띄워 둔 뒤 `for` 또는 `zip`으로 결과를 합쳐야 실제로 병렬 실행됩니다.

### 여러 Future를 다루는 유틸리티 메서드

컬렉션 단위의 비동기 작업에는 `Future` 컴패니언 객체가 제공하는 조합기가 유용합니다.

| 메서드 | 시그니처 요약 | 동작 |
| --- | --- | --- |
| `Future.sequence` | `List[Future[A]] => Future[List[A]]` | 모든 `Future` 결과를 하나의 리스트로 모음(하나라도 실패하면 실패) |
| `Future.traverse` | `List[A] => (A => Future[B]) => Future[List[B]]` | 각 원소에 비동기 함수를 적용하고 결과를 모음 |
| `Future.firstCompletedOf` | `Iterable[Future[A]] => Future[A]` | 가장 먼저 완료된(성공 또는 실패) 결과를 반환 |
| `f1.zip(f2)` | `(Future[A], Future[B]) => Future[(A, B)]` | 두 `Future`의 결과를 튜플로 묶음 |
| `f1.zipWith(f2)(fn)` | `(Future[A], Future[B]) => Future[C]` | 두 결과를 바로 조합 함수에 전달 |

```scala
import scala.concurrent.{Await, ExecutionContext, Future}
import scala.concurrent.duration.*

given ExecutionContext = ExecutionContext.global

def squareAsync(n: Int): Future[Int] = Future:
  Thread.sleep(100)
  n * n

@main def batchDemo(): Unit =
  val numbers = List(1, 2, 3, 4, 5)
  val results: Future[List[Int]] = Future.traverse(numbers)(squareAsync)
  println(Await.result(results, 2.seconds)) // List(1, 4, 9, 16, 25)
```

`Future.traverse`는 모든 `squareAsync` 호출을 먼저 시작하므로 5개를 병렬로 실행해 전체 대기 시간을 크게 줄여 줍니다.

## 16.4 에러 처리와 콜백

비동기 작업은 네트워크 단절, 타임아웃, 파싱 오류 등 언제든 실패할 수 있습니다. `Future`는 예외를 스레드 밖으로 바로 던지지 않고 내부에 `Failure(exception)` 상태로 담아 둡니다. 이를 안전하게 처리하는 주요 메서드를 살펴봅니다.

- `recover`: `PartialFunction[Throwable, A]`로 특정 예외를 대체 값으로 복구합니다.
- `recoverWith`: `PartialFunction[Throwable, Future[A]]`로 실패 시 다른 비동기 작업(예: 캐시 조회, 재시도)을 수행합니다.
- `fallbackTo`: 앞의 `Future`가 실패하면 인자로 준 다른 `Future`의 결과를 반환합니다.
- `transform`: `Try[A] => Try[B]`로 성공과 실패를 한꺼번에 변환합니다.
- `onComplete`: 완료 시 부수 효과(로그 출력 등)를 실행합니다. 반환 타입은 `Unit`입니다.

```scala
import scala.concurrent.{Await, ExecutionContext, Future}
import scala.concurrent.duration.*
import scala.util.{Failure, Success}

given ExecutionContext = ExecutionContext.global

def callPrimary(key: String): Future[String] = Future:
  if key == "down" then throw new RuntimeException("주 서버 응답 없음")
  s"primary:$key"

def callBackup(key: String): Future[String] = Future:
  s"backup:$key"

@main def recoveryDemo(): Unit =
  val safeResult: Future[String] =
    callPrimary("down")
      .recoverWith { case _: RuntimeException => callBackup("down") }
      .recover { case _ => "default" }

  safeResult.onComplete {
    case Success(value) => println(s"성공: $value")
    case Failure(ex)    => println(s"실패: ${ex.getMessage}")
  }

  val value = Await.result(safeResult, 2.seconds)
  println(s"최종 값: $value")
```

> **주의**: `onComplete` 콜백들의 실행 순서는 보장되지 않으며, `Await.result`가 끝난 뒤에도 별도 스레드에서 출력 콜백이 실행 중일 수 있습니다. 비즈니스 로직은 `map`/`flatMap`/`recover`로 조합하고, `onComplete`는 관찰이나 로깅 용도로만 쓰는 것이 안전합니다.

### 재시도(Retry) 헬퍼 작성하기

`recoverWith`를 재귀적으로 활용하면 간결한 재시도 함수를 만들 수 있습니다.

```scala
import scala.concurrent.{ExecutionContext, Future}

def retry[A](times: Int)(task: => Future[A])(using ExecutionContext): Future[A] =
  task.recoverWith {
    case _ if times > 1 => retry(times - 1)(task)
  }
```

여기서 `task: => Future[A]`를 이름에 의한 호출(by-name parameter)로 받은 점이 핵심입니다. 일반 값 파라미터(`task: Future[A]`)로 받으면 이미 실행되어 실패한 같은 `Future` 인스턴스를 재시도하게 되므로 효과가 없습니다.

## 16.5 Promise: 완료 시점을 직접 제어하기

`Future`가 결과를 읽는 쪽(소비자)의 인터페이스라면, `Promise[T]`는 결과를 채워 넣는 쪽(생산자)의 인터페이스입니다. Java의 콜백 기반 API나 이벤트 리스너를 `Future` 세계로 감쌀 때 `Promise`가 필요합니다.

```scala
import scala.concurrent.{Await, Future, Promise}
import scala.concurrent.duration.*

def simulateCallbackApi(input: Int, onSuccess: Int => Unit, onError: Throwable => Unit): Unit =
  val worker = new Thread(() =>
    Thread.sleep(100)
    if input >= 0 then onSuccess(input * 2)
    else onError(new IllegalArgumentException("음수는 허용되지 않습니다"))
  )
  worker.start()

def wrapAsFuture(input: Int): Future[Int] =
  val promise = Promise[Int]()
  simulateCallbackApi(
    input,
    result => promise.trySuccess(result),
    error  => promise.tryFailure(error)
  )
  promise.future

@main def promiseDemo(): Unit =
  println(Await.result(wrapAsFuture(21), 2.seconds)) // 42
```

`Promise`는 단 한 번만 완료할 수 있습니다. `success`나 `failure`를 두 번 호출하면 `IllegalStateException`이 발생하므로, 여러 콜백 경로에서 호출될 여지가 있다면 `trySuccess` / `tryFailure`를 사용하는 편이 안전합니다.

## 16.6 Await 사용 원칙과 실무 팁

예제 코드에서는 프로그램이 끝나기 전에 결과를 출력하기 위해 `Await.result`를 자주 사용했지만, 실제 서비스 코드에서는 **애플리케이션의 가장 바깥 경계(`@main` 진입점, 테스트 코드 등)** 를 제외하고는 `Await.result`를 피해야 합니다.

`Await.result`를 비동기 핸들러 내부에서 호출하면 해당 스레드가 결과가 올 때까지 아무 일도 못 하고 멈춰 버립니다. 그 결과 전체 처리량이 급감하고, 스레드 풀의 모든 스레드가 서로의 결과를 기다리는 **스레드 풀 데드락**이 발생할 수 있습니다.

실무에서 `Future`를 잘 쓰기 위한 핵심 원칙을 정리하면 다음과 같습니다.

1. **끝까지 비동기 유지하기**: 중간 계층에서는 `Future[A]`를 그대로 반환하고, `map`/`flatMap`/`for`로만 변환합니다.
2. **참조 투명성 주의하기**: `Future`는 생성 즉시 실행되는 eager 타입입니다. 같은 `Future` 변수를 두 번 쓰면 두 번 계산하지 않고 이미 시작된 결과를 공유합니다. 재실행이 필요하면 `def`로 감싸거나 `Future`를 반환하는 함수를 사용하세요.
3. **고수준 동시성 라이브러리 고려하기**: 대규모 비동기 시스템에서는 취소(cancellation), 백프레셔, 자원 안전(Resource)을 더 엄밀하게 다루기 위해 **Cats Effect(`IO`)**, **ZIO**, **Ox**(JDK 21 가상 스레드 기반 Scala 3 동시성 라이브러리) 등을 채택하기도 합니다.

## 요약

- `Future[T]`는 비동기로 완료될 `T` 타입 값을 담는 불변 컨테이너이며, 진행 중·성공·실패의 세 상태를 가집니다.
- `Future`는 `ExecutionContext` 위에서 실행되며, 블로킹 I/O는 `blocking { ... }`이나 별도 스레드 풀로 격리해야 합니다.
- `for`-comprehension은 내부적으로 `flatMap`이므로 순차 실행됩니다. 독립적인 작업은 `for` 바깥에서 `val`로 먼저 시작해야 병렬로 실행됩니다.
- `Future.sequence`, `Future.traverse`, `zip` 등으로 여러 `Future`를 효율적으로 결합할 수 있습니다.
- 에러 처리는 `recover`, `recoverWith`, `fallbackTo`로 선언적으로 구성하고, `onComplete`는 로깅 같은 부수 효과에만 사용합니다.
- `Promise[T]`는 콜백 기반 API를 `Future[T]`로 변환할 때 사용하며, `trySuccess`/`tryFailure`로 안전하게 한 번만 완료합니다.
- `Await.result`는 테스트나 진입점 경계에서만 사용하고, 내부 로직에서는 블로킹을 피합니다.

## 연습문제

1. **병렬 가격 조회기**: 종목 코드 `List("AAPL", "GOOG", "MSFT", "NVDA")`를 받아 각 종목의 가격을 비동기로 조회한 뒤(`Thread.sleep(150)` 시뮬레이션), 전체 평균 가격을 `Future[Double]`로 반환하는 함수를 `Future.traverse`로 작성하세요. 순차 실행과 걸린 시간을 비교해 보세요.
2. **실패에 강한 조회**: `primaryLookup(id)`가 실패하면 `cacheLookup(id)`를 호출하고, 그마저 실패하면 `"알 수 없음"`을 반환하는 `safeLookup(id: Int): Future[String]` 함수를 `recoverWith`와 `recover`로 구현하세요.
3. **타임아웃이 있는 Promise**: 지정된 시간(예: 300ms) 안에 작업이 끝나지 않으면 `TimeoutException`으로 실패하는 `Future[A]`를 `Promise`와 `java.util.Timer` 또는 `ScheduledExecutorService`를 이용해 만들어 보세요.
4. **안전한 재시도 함수**: 본문의 `retry` 함수를 확장해, 실패 시마다 재시도 횟수와 예외 메시지를 출력하고, 지정된 지연 시간(`FiniteDuration`) 후에 재시도하는 버전을 구상해 보세요. 어떤 점에서 `Thread.sleep`을 쓰지 않는 방식이 더 나은지 설명하세요.
5. **버그 찾기**: 아래 코드가 왜 병렬로 실행되지 않는지 설명하고, 병렬로 실행되도록 고치세요.
   ```scala
   def loadDashboard(userId: Int)(using ExecutionContext) =
     for
       profile <- Future { Thread.sleep(200); s"profile-$userId" }
       alerts  <- Future { Thread.sleep(200); List("알림1") }
     yield (profile, alerts)
   ```

---

📖 [◀ 이전: 15장. 확장 메서드와 opaque 타입](ch15-확장메서드와opaque타입.md) | [목차](00-목차.md) | [다음: 17장. Java 상호운용, sbt 프로젝트와 테스트 ▶](ch17-Java상호운용과테스트.md)
