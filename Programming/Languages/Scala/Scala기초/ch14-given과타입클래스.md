# 14장. given, using과 타입 클래스

📖 [◀ 이전: 13장. 제네릭과 변성(+T, -T)](ch13-제네릭과변성.md) | [목차](00-목차.md) | [다음: 15장. 확장 메서드와 opaque 타입 ▶](ch15-확장메서드와opaque타입.md)

---

소프트웨어를 설계하다 보면 "내가 소유하지 않은 기존 타입(예: `Int`, `String`, `java.time.LocalDate`)에 새로운 기능이나 규칙을 추가하고 싶다"는 요구가 자주 생깁니다. 객체지향의 전통적인 상속만으로는 이미 `final`로 닫혀 있거나 외부 라이브러리에 속한 타입을 확장할 수 없습니다.

Scala는 이 문제를 **컨텍스트 추상화(Contextual Abstractions)**와 **타입 클래스(Type Class)** 패턴으로 우아하게 해결합니다. Scala 2에서는 이 모든 역할을 `implicit`이라는 하나의 키워드가 담당해 초보자가 의미를 파악하기 어려웠지만, **Scala 3**에서는 역할이 명확하게 분리된 `given`과 `using` 키워드로 재탄생했습니다.

이 장에서는 `given`/`using`의 기본 문법과 탐색 규칙, 타입 클래스 설계 패턴, `Ordering`·`CanEqual` 같은 표준 타입 클래스, 그리고 Scala 2 `implicit`과의 대응 관계까지 살펴봅니다.

---

## 14.1 given과 using의 기본

`given`은 "특정 타입에 대한 기본 구현(인스턴스)을 컴파일러에게 제공한다"는 선언이고, `using`은 "이 메서드는 해당 타입의 `given` 인스턴스를 문맥에서 자동으로 받아 쓴다"는 매개변수 선언입니다.

```scala
case class Config(env: String, timeoutMs: Int)

// 컨텍스트 값 제공 (이름을 붙이거나 생략 가능)
given defaultConfig: Config = Config(env = "dev", timeoutMs = 3000)

// 컨텍스트 매개변수 요구
def fetchData(url: String)(using cfg: Config): String =
  s"[${cfg.env}] $url 요청 (타임아웃: ${cfg.timeoutMs}ms)"

@main def runGivenBasic(): Unit =
  // 1) using 인자를 생략하면 스코프 안의 given이 자동 전달됨
  println(fetchData("https://api.example.com/users"))

  // 2) 필요하다면 using 키워드로 명시적으로 덮어쓸 수 있음
  val prodConfig = Config(env = "prod", timeoutMs = 1000)
  println(fetchData("https://api.example.com/users")(using prodConfig))
```

실행 결과:

```text
[dev] https://api.example.com/users 요청 (타임아웃: 3000ms)
[prod] https://api.example.com/users 요청 (타임아웃: 1000ms)
```

`using` 매개변수를 명시적으로 전달할 때도 반드시 `(using prodConfig)`처럼 `using`을 붙여야 합니다. 덕분에 일반 인자와 컨텍스트 인자가 헷갈리지 않습니다.

### 익명 given과 summon

인스턴스의 이름을 호출 코드에서 직접 쓸 일이 없다면 이름을 생략한 **익명 `given`**을 작성할 수 있습니다. 스코프 안에서 현재 어떤 `given` 인스턴스가 선택되는지 확인하거나 꺼내고 싶을 때는 `summon[T]`를 사용합니다.

```scala
given Config = Config("staging", 2000)

@main def runSummon(): Unit =
  val current = summon[Config]
  println(current) // Config(staging,2000)
```

---

## 14.2 타입 클래스란 무엇인가

**타입 클래스(Type Class)**는 특정 타입이 갖추어야 할 동작(인터페이스)을 트레이트로 정의하고, 그 구현을 상속이 아닌 외부의 `given` 인스턴스로 제공하는 **애드혹 다형성(Ad-hoc Polymorphism)** 패턴입니다.

![Scala 3 타입 클래스 given/using 흐름](images/ch14-typeclass-given.svg)

타입 클래스는 항상 다음 세 가지 요소로 구성됩니다.

1. **타입 클래스 정의 (`trait`)**: 구현해야 할 연산을 타입 매개변수 `[A]`와 함께 선언합니다.
2. **타입 클래스 인스턴스 (`given`)**: `Int`, `String`, 사용자 정의 `case class` 등 각 타입별 구현을 제공합니다.
3. **인터페이스 함수 (`using`)**: `given` 인스턴스를 문맥에서 받아 호출부가 깔끔하게 사용할 수 있도록 돕습니다.

### 상속 vs 타입 클래스 비교

| 기준 | 객체지향 상속 (`extends`) | 타입 클래스 (`trait` + `given`) |
| :--- | :--- | :--- |
| 기존 타입(`Int`, `String` 등) 확장 | 불가능 | **가능** |
| 동작 결정 시점 | 클래스 정의 시점에 고정 | 호출 스코프의 `given`에 따라 교체 가능 |
| 다중 구현 교체 | 어려움 | 테스트·지역 스코프에서 다른 `given` 주입 가능 |
| 결합도 | 데이터 모델이 부가 기능(JSON 등)까지 알아야 함 | 데이터 모델과 기능을 완전히 분리 |

---

## 14.3 직접 만들어 보는 타입 클래스: Show와 JsonEncoder

### 1. 문자열 표현을 담당하는 `Show[A]`

`toString`은 모든 객체에 들어 있지만 디버깅용 출력에 불과해 포맷을 제어하기 어렵습니다. `Show[A]` 타입 클래스를 만들어 타입별 사용자 친화적 문자열 변환을 정의해 보겠습니다.

```scala
// 1) 타입 클래스 정의
trait Show[A]:
  def show(value: A): String

// 2) 기본 타입용 given 인스턴스를 컴패니언 객체에 배치
object Show:
  given Show[Int] with
    def show(value: Int): String = s"정수($value)"

  given Show[String] with
    def show(value: String): String = s"\"$value\""

  given Show[Boolean] with
    def show(value: Boolean): String = if value then "참" else "거짓"

  // 파생 인스턴스(Derived given): A의 Show가 있으면 Option[A]의 Show도 자동 생성!
  given [A](using s: Show[A]): Show[Option[A]] with
    def show(value: Option[A]): String = value match
      case Some(v) => s"있음(${s.show(v)})"
      case None    => "없음"

// 3) 인터페이스 함수
def render[A](value: A)(using s: Show[A]): String =
  s.show(value)

// 사용자 정의 타입과 인스턴스
case class User(name: String, age: Int)

object User:
  given Show[User] with
    def show(u: User): String = s"사용자(${u.name}, ${u.age}세)"

@main def runShow(): Unit =
  println(render(42))                       // 정수(42)
  println(render("Scala"))                  // "Scala"
  println(render(true))                     // 참
  println(render(Option(10)))               // 있음(정수(10))
  println(render(Option.empty[String]))     // 없음
  println(render(User("지민", 27)))         // 사용자(지민, 27세)
  println(render(Some(User("민수", 31))))   // 있음(사용자(민수, 31세))
```

`Show[Option[User]]`를 직접 정의한 적이 없는데도, 컴파일러가 `Show.given_Show_Option`과 `User.given_Show_User`를 자동으로 조합해 인스턴스를 만들어 냅니다. 이것이 타입 클래스가 실무에서 사랑받는 이유입니다.

### 2. 재귀적으로 합성되는 `JsonEncoder[A]`

같은 원리를 적용하면 `List[A]`를 JSON 배열로 직렬화하는 초소형 인코더도 몇 줄 만에 완성할 수 있습니다.

```scala
trait JsonEncoder[A]:
  def toJson(value: A): String

object JsonEncoder:
  given JsonEncoder[Int] = (v: Int) => v.toString
  given JsonEncoder[String] = (v: String) => s"\"${v.replace("\"", "\\\"")}\""

  given [A](using enc: JsonEncoder[A]): JsonEncoder[List[A]] =
    (list: List[A]) => list.map(enc.toJson).mkString("[", ", ", "]")

case class Product(name: String, price: Int)

object Product:
  given JsonEncoder[Product] = (p: Product) =>
    s"""{"name": ${summon[JsonEncoder[String]].toJson(p.name)}, "price": ${p.price}}"""

def encodeJson[A](value: A)(using enc: JsonEncoder[A]): String =
  enc.toJson(value)

@main def runJsonEncoder(): Unit =
  val items = List(Product("키보드", 89000), Product("마우스", 45000))
  println(encodeJson(items))
```

실행 결과:

```text
[{"name": "키보드", "price": 89000}, {"name": "마우스", "price": 45000}]
```

`JsonEncoder`는 단일 추상 메서드(SAM) 트레이트이므로 `given JsonEncoder[Int] = v => v.toString`처럼 람다식으로도 간결하게 정의할 수 있습니다.

---

## 14.4 컨텍스트 바운드(Context Bounds)와 summon

메서드 본문에서 `using` 매개변수 이름을 직접 쓰지 않고 다른 함수로 넘기거나 `summon`으로 꺼낼 때는 **컨텍스트 바운드 `[A: Show]`** 문법을 사용하면 시그니처가 훨씬 간결해집니다.

```scala
// 아래 두 선언은 의미가 완전히 같습니다.
def printShow1[A](value: A)(using s: Show[A]): Unit =
  println(s.show(value))

def printShow2[A: Show](value: A): Unit =
  println(summon[Show[A]].show(value))
```

컨텍스트 바운드는 여러 개를 콜론(`:`)으로 나란히 적을 수도 있습니다.

```scala
def showSorted[A: Ordering: Show](items: List[A]): String =
  val show = summon[Show[A]]
  items.sorted.map(show.show).mkString("[", ", ", "]")

@main def runContextBounds(): Unit =
  println(showSorted(List(30, 10, 20))) // [정수(10), 정수(20), 정수(30)]
```

`items.sorted`는 내부적으로 `using ord: Ordering[A]`를 요구하므로, `[A: Ordering: Show]` 덕분에 별도의 인자 전달 없이 그대로 동작합니다.

---

## 14.5 given 탐색 규칙과 import

컴파일러가 `using` 매개변수에 들어갈 `given` 인스턴스를 찾는 순서는 크게 두 단계로 이해하면 됩니다.

1. **어휘적 스코프(Lexical Scope)**: 현재 블록/메서드/클래스 안에 직접 정의되었거나 `import`된 `given` 인스턴스
2. **컴패니언 객체 스코프(Companion Scope)**: 찾는 타입 자체(`Show`)나 타입 인자(`User`, `Option`)의 컴패니언 객체 안에 정의된 `given` 인스턴스

### 왜 `import pkg.*`로 `given`이 들어오지 않을까?

Scala 3의 중요한 안전장치 중 하나는 일반 와일드카드 임포트(`import pkg.*`)가 **`given` 인스턴스를 자동으로 가져오지 않는다**는 점입니다. 의도치 않은 컨텍스트 충돌을 막기 위해 `given`을 가져올 때는 반드시 `.given`을 명시해야 합니다.

```scala
object CustomFormatters:
  given Show[Int] = (v: Int) => s"#$v"
  val label = "커스텀"

@main def runImportGiven(): Unit =
  import CustomFormatters.*
  println(label)      // 커스텀
  println(render(7))  // 정수(7) — Show.given이 그대로 쓰임!

  import CustomFormatters.given
  println(render(7))  // #7 — 이제 CustomFormatters의 given이 적용됨!
```

특정 타입의 `given`만 선별적으로 가져오고 싶다면 `import CustomFormatters.given Show[Int]`처럼 적을 수도 있습니다.

---

## 14.6 표준 라이브러리의 대표 타입 클래스

Scala 표준 라이브러리와 Scala 3 언어 자체도 타입 클래스 패턴을 폭넓게 활용합니다.

### `Ordering[T]` — 정렬 기준 제공

`List.sorted`는 원소 타입 `A`의 `Ordering[A]` 인스턴스를 `using`으로 받습니다. 사용자 정의 케이스 클래스에 `Ordering`을 제공하면 `.sorted`, `.min`, `.max` 메서드를 바로 쓸 수 있습니다.

```scala
case class Task(title: String, priority: Int)

object Task:
  // priority 오름차순, 같으면 title 사전순
  given Ordering[Task] = Ordering.by(t => (t.priority, t.title))

@main def runOrdering(): Unit =
  val tasks = List(
    Task("문서 작성", 2),
    Task("장애 대응", 1),
    Task("코드 리뷰", 2)
  )
  tasks.sorted.foreach(println)
```

실행 결과:

```text
Task(장애 대응,1)
Task(코드 리뷰,2)
Task(문서 작성,2)
```

### `Numeric[T]` — 숫자 타입 일반화

`Int`, `Long`, `Double`, `BigDecimal`을 아우르는 범용 수치 함수를 작성할 때 `Numeric[T]` 타입 클래스를 사용합니다.

```scala
def sumAll[A: Numeric](items: List[A]): A =
  items.sum

def average[A](items: List[A])(using num: Numeric[A]): Option[Double] =
  if items.isEmpty then None
  else Some(num.toDouble(items.sum) / items.size)

@main def runNumeric(): Unit =
  println(average(List(10, 20, 30)))        // Some(20.0)
  println(average(List(1.5, 2.5, 5.0)))     // Some(3.0)
  println(average(List.empty[Int]))         // None
```

### `CanEqual[T, U]` — Scala 3의 다중 동등성(Multiversal Equality)

전통적으로 JVM에서는 `"hello" == 42` 같은 말도 안 되는 비교가 컴파일되고 런타임에 `false`를 반환합니다. Scala 3에서는 `import scala.language.strictEquality`를 켜면 `CanEqual[A, B]` 타입 클래스 인스턴스가 없는 서로 다른 타입 간의 `==` 비교를 컴파일 에러로 막아 줍니다.

```scala
import scala.language.strictEquality

case class UserId(value: Long) derives CanEqual
case class OrderId(value: Long) derives CanEqual

@main def runStrictEquality(): Unit =
  val u = UserId(1L)
  val o = OrderId(1L)
  println(u == UserId(1L)) // true
  // println(u == o)       // 컴파일 에러! UserId와 OrderId는 비교 불가
```

`derives CanEqual` 한 줄로 같은 타입끼리의 비교는 허용하면서 서로 다른 도메인 ID를 실수로 비교하는 버그를 원천 차단할 수 있습니다.

---

## 14.7 자주 하는 실수와 주의점

### 1. 모호한 given(Ambiguous given) 에러

같은 스코프에 동일한 우선순위의 `given` 인스턴스가 둘 이상 있으면 컴파일러는 어느 쪽을 선택해야 할지 몰라 에러를 냅니다.

- 지역 스코프의 `given`이 컴패니언 객체의 `given`보다 우선합니다.
- 둘 다 같은 `import`로 들어왔다면 필요한 `given` 하나만 명시적으로 임포트하거나 호출부에서 `(using specificInstance)`로 지정하세요.

### 2. Scala 2 `implicit`과 Scala 3 `given`/`using` 대응표

기존 Scala 2 코드나 문서를 볼 때 아래 표를 참고하면 쉽게 변환할 수 있습니다.

| 목적 | Scala 2 | Scala 3 |
| :--- | :--- | :--- |
| 컨텍스트 값/인스턴스 제공 | `implicit val x: T = ...` | `given x: T = ...` 또는 `given T = ...` |
| 파생 인스턴스 | `implicit def f[A](implicit a: C[A]): C[List[A]]` | `given [A](using a: C[A]): C[List[A]]` |
| 컨텍스트 매개변수 | `(implicit x: T)` | `(using x: T)` |
| 명시적 인자 전달 | `f(arg)(myImplicit)` | `f(arg)(using myGiven)` |
| 인스턴스 조회 | `implicitly[T]` | `summon[T]` |
| 인스턴스 임포트 | `import pkg._` | `import pkg.given` |

> **참고**: `given`/`using`으로 타입 클래스를 작성해 두면 다음 장에서 배울 **확장 메서드(`extension`)**와 결합해 `"Scala".show`나 `items.toJson`처럼 훨씬 자연스러운 메서드 호출 문법으로 발전시킬 수 있습니다.

---

## 요약

- **`given`**은 타입에 대한 컨텍스트 값이나 타입 클래스 인스턴스를 제공하고, **`using`**은 이를 문맥에서 자동으로 전달받는 매개변수를 선언합니다.
- **타입 클래스**는 `trait`(동작 정의) + `given`(타입별 구현) + `using`(인터페이스)으로 구성되며, 기존 타입을 수정하거나 상속하지 않고 기능을 확장하는 **애드혹 다형성**을 제공합니다.
- 파생 `given`을 사용하면 `Option[A]`, `List[A]` 같은 복합 타입의 인스턴스를 컴파일러가 자동으로 합성합니다.
- **컨텍스트 바운드(`[A: Show]`)**와 **`summon[T]`**로 타입 클래스 시그니처를 간결하게 표현할 수 있습니다.
- Scala 3에서 `given` 인스턴스를 가져올 때는 반드시 **`import pkg.given`**을 사용해야 하며, `import pkg.*`에는 포함되지 않습니다.
- 표준 라이브러리의 `Ordering`, `Numeric`, `CanEqual`은 모두 타입 클래스 기반으로 동작합니다.

---

## 연습문제

1. 두 값을 결합하는 `trait Semigroup[A]`(`def combine(x: A, y: A): A`)와 빈 값을 나타내는 `trait Monoid[A] extends Semigroup[A]`(`def empty: A`)를 정의하고, `Int`(덧셈), `String`(이어 붙이기), `List[A]`(연결)에 대한 `given` 인스턴스를 구현해 보세요.
2. 연습문제 1의 `Monoid[A]`를 이용해 `def combineAll[A: Monoid](items: List[A]): A` 함수를 작성하고 다양한 타입의 리스트로 테스트하세요.
3. `case class Book(title: String, pages: Int, rating: Double)`에 대해 기본 `Ordering[Book]`(평점 내림차순)을 컴패니언 객체에 정의하고, 호출부에서는 지역 `given`으로 페이지 수 오름차순 정렬로 덮어써 보세요.
4. `JsonEncoder[A]`를 확장하여 `Map[String, A]`와 `Option[A]`(`None`은 `"null"`)에 대한 파생 `given` 인스턴스를 추가해 보세요.
5. `import scala.language.strictEquality`를 활성화한 상태에서 `Email(value: String)`과 `Username(value: String)` 케이스 클래스를 정의하고, 서로 비교하면 컴파일 에러가 나고 같은 타입끼리만 비교되도록 `derives CanEqual`을 적용해 보세요.

---

📖 [◀ 이전: 13장. 제네릭과 변성(+T, -T)](ch13-제네릭과변성.md) | [목차](00-목차.md) | [다음: 15장. 확장 메서드와 opaque 타입 ▶](ch15-확장메서드와opaque타입.md)
