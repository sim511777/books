# 15장. 확장 메서드와 opaque 타입

📖 [◀ 이전: 14장. given, using과 타입 클래스](ch14-given과타입클래스.md) | [목차](00-목차.md) | [다음: 16장. Future와 비동기 동시성 프로그래밍 ▶](ch16-Future와동시성.md)

---

실무 코드를 작성하다 보면 두 가지 갈증을 자주 느낍니다. 첫째는 `String`, `Int`, `List`처럼 내가 정의하지 않은 타입에도 `text.truncate(20)`이나 `order.toJson`처럼 자연스러운 점(`.`) 메서드 호출을 붙이고 싶은 마음입니다. 둘째는 `userId: Long`, `orderId: Long`, `amount: Long`처럼 모두 같은 원시 타입으로 선언했다가 인자 순서를 바꿔 버리는 버그를 막으면서도, 래퍼 객체 할당으로 인한 메모리·성능 비용은 지불하고 싶지 않은 마음입니다.

**Scala 3**는 이 두 가지 요구에 각각 **확장 메서드(`extension`)**와 **`opaque type`**이라는 깔끔한 해답을 제공합니다. 둘을 함께 조합하면 런타임 오버헤드가 전혀 없으면서도 읽는 사람에게 의도가 선명하게 전달되는 도메인 모델을 만들 수 있습니다.

---

## 15.1 확장 메서드(extension)

`extension` 키워드를 사용하면 기존 타입의 소스 코드를 건드리거나 상속하지 않고도 새로운 메서드를 추가할 수 있습니다. Scala 2에서는 이를 위해 번거로운 `implicit class`를 작성해야 했지만, Scala 3에서는 전용 문법으로 훨씬 명확해졌습니다.

### 단일 확장 메서드

```scala
extension (s: String)
  def truncate(maxLen: Int): String =
    if s.length <= maxLen then s
    else s.take(maxLen) + "..."

@main def runSingleExtension(): Unit =
  println("안녕하세요, Scala 3입니다!".truncate(8)) // 안녕하세요, S...
  println("짧음".truncate(8))                      // 짧음
```

### 여러 메서드를 묶는 그룹 확장(Collective Extension)

같은 대상 타입에 여러 메서드를 추가할 때는 하나의 `extension` 블록 안에 나란히 작성합니다.

```scala
extension (s: String)
  def isBlankText: Boolean = s.trim.isEmpty
  def words: List[String]  = s.trim.split("\\s+").toList.filter(_.nonEmpty)
  def toSlug: String       = s.trim.toLowerCase.replaceAll("\\s+", "-")

@main def runCollectiveExtension(): Unit =
  val title = "  Scala 3 Extension Methods  "
  println(title.isBlankText) // false
  println(title.words)       // List(Scala, 3, Extension, Methods)
  println(title.toSlug)      // scala-3-extension-methods
```

내부적으로 확장 메서드는 일반 정적 메서드 호출과 동일하게 컴파일되므로, 추가적인 래퍼 객체가 절대 생성되지 않습니다.

---

## 15.2 제네릭 확장 메서드와 using 결합

확장 메서드는 제네릭 타입 매개변수 `[A]`와 14장에서 배운 `using` 컨텍스트 매개변수를 함께 사용할 수 있습니다. 특히 **타입 클래스**와 결합할 때 진가가 발휘됩니다.

### 제네릭 컬렉션 확장

```scala
extension [A](list: List[A])
  def secondOption: Option[A] = list match
    case _ :: second :: _ => Some(second)
    case _                => None

  def pairWithNext: List[(A, A)] =
    list.zip(list.drop(1))

@main def runGenericExtension(): Unit =
  println(List(10, 20, 30).secondOption)  // Some(20)
  println(List(10).secondOption)          // None
  println(List("a", "b", "c").pairWithNext) // List((a,b), (b,c))
```

### 타입 클래스 트레이트 안에 확장 메서드 넣기

14장에서 작성한 `Show[A]` 트레이트 자체에 확장 메서드를 정의하면, `Show` 인스턴스가 스코프에 있는 모든 타입에서 `.show`를 바로 호출할 수 있습니다.

```scala
trait Show[A]:
  extension (value: A)
    def show: String

object Show:
  given Show[Int] with
    extension (value: Int)
      def show: String = s"정수($value)"

  given Show[String] with
    extension (value: String)
      def show: String = s"\"$value\""

  given [A](using s: Show[A]): Show[List[A]] with
    extension (list: List[A])
      def show: String = list.map(_.show).mkString("[", ", ", "]")

@main def runTypeClassExtension(): Unit =
  println(42.show)              // 정수(42)
  println("Hello".show)         // "Hello"
  println(List(1, 2, 3).show)   // [정수(1), 정수(2), 정수(3)]
```

`render(42)`처럼 함수로 감쌀 필요 없이 `42.show`, `List(1, 2, 3).show`처럼 자연스러운 객체지향 스타일로 호출할 수 있게 됩니다.

### 연산자 확장 메서드

`extension`으로 중위 연산자(`infix`)나 기호 연산자도 정의할 수 있습니다.

```scala
extension (a: Int)
  infix def times(block: => Unit): Unit =
    for _ <- 0 until a do block

@main def runOperatorExtension(): Unit =
  3 times {
    println("반복 실행!")
  }
```

> **참고**: Scala 3에서는 알파벳으로 된 메서드를 점(`.`) 없이 중위 호출하려면 `infix` 키워드를 붙이는 것이 권장됩니다.

---

## 15.3 확장 메서드의 스코프와 탐색 규칙

컴파일러가 `x.foo`라는 호출을 만났을 때 `x`의 실제 클래스에 `foo`가 없으면 다음 순서로 확장 메서드를 찾습니다.

1. 현재 어휘적 스코프에 직접 정의된 확장 메서드
2. 명시적으로 `import`된 확장 메서드 (`import StringOps.*` 또는 `import StringOps.truncate`)
3. `x`의 타입과 관련된 컴패니언 객체 안에 정의된 확장 메서드
4. 스코프 안의 `given` 인스턴스에 정의된 확장 메서드 (위 `Show[A]` 예제처럼!)

```scala
object StringOps:
  extension (s: String)
    def maskEmail: String = s.split("@") match
      case Array(local, domain) if local.length > 2 =>
        s"${local.take(2)}***@$domain"
      case _ => "***"

@main def runExtensionImport(): Unit =
  import StringOps.maskEmail
  println("developer@example.com".maskEmail) // de***@example.com
```

명시적으로 `import`하거나 컴패니언 객체에 두면 전역 네임스페이스를 오염시키지 않고 깔끔하게 관리할 수 있습니다.

---

## 15.4 opaque 타입: 런타임 비용 없는 도메인 타입

이제 두 번째 문제를 해결해 보겠습니다. 다음과 같은 함수가 있다고 가정해 봅시다.

```scala
def cancelOrder(userId: Long, orderId: Long): Unit =
  println(s"사용자 $userId 의 주문 $orderId 취소")

// 인자 순서를 실수로 바꿨는데도 컴파일이 통과함!
cancelOrder(9001L, 42L)
```

`case class UserId(value: Long)`으로 감싸면 컴파일 시점에 버그를 잡을 수 있지만, 값이 수백만 개 생성되는 고성능 시스템에서는 매번 힙 객체가 할당(Boxing)되는 비용이 부담될 수 있습니다.

Scala 3의 **`opaque type`**은 이 딜레마를 완벽히 해결합니다.
- **컴파일 시점**: 정의된 스코프 밖에서는 `UserId`와 `Long`이 **완전히 다른 별개의 타입**으로 취급됩니다.
- **런타임 시점**: 별도의 래퍼 객체 없이 **원래 타입(`Long`) 그대로 실행**됩니다(오버헤드 0).

```scala
object DomainIds:
  opaque type UserId  = Long
  opaque type OrderId = Long

  object UserId:
    def apply(id: Long): UserId = id
    extension (id: UserId)
      def value: Long = id

  object OrderId:
    def apply(id: Long): OrderId = id
    extension (id: OrderId)
      def value: Long = id

@main def runOpaqueIds(): Unit =
  import DomainIds.*

  val user  = UserId(42L)
  val order = OrderId(9001L)

  def cancelOrder(userId: UserId, orderId: OrderId): Unit =
    println(s"사용자 ${userId.value} 의 주문 ${orderId.value} 취소")

  cancelOrder(user, order) // OK!
  // cancelOrder(order, user) // 컴파일 에러! Required: UserId, Found: OrderId
  // cancelOrder(42L, 9001L)  // 컴파일 에러! Required: UserId, Found: Long
```

`DomainIds` 객체 **안에서는** `UserId`와 `Long`이 동일함이 알려져 있으므로 `def apply(id: Long): UserId = id`처럼 변환 비용 없이 반환할 수 있습니다. 하지만 **밖에서는** 타입의 실제 표현(`Long`)이 불투명(opaque)하게 가려져 실수로 섞어 쓰는 것이 원천 차단됩니다.

---

## 15.5 opaque 타입의 상한 바운드와 검증 패턴

### 상한 바운드(`<:`): 읽기 전용 호환성 열기

외부에서 `opaque type`의 일부 메서드를 그대로 쓰고 싶다면 상한 바운드 `<:`를 붙일 수 있습니다. 예를 들어 `NonEmptyString <: String`으로 선언하면 외부에서는 `String`으로 **읽는 것(업캐스팅)**은 가능하지만, 검증되지 않은 일반 `String`을 `NonEmptyString` 자리에 넣는 것은 여전히 막힙니다.

```scala
object Refined:
  opaque type NonEmptyString <: String = String

  object NonEmptyString:
    def from(raw: String): Option[NonEmptyString] =
      val trimmed = raw.trim
      if trimmed.nonEmpty then Some(trimmed) else None

  opaque type Email <: String = String

  object Email:
    def from(raw: String): Either[String, Email] =
      val trimmed = raw.trim
      if trimmed.contains("@") && trimmed.contains(".") then Right(trimmed)
      else Left(s"올바르지 않은 이메일 형식입니다: '$raw'")

@main def runSmartConstructor(): Unit =
  import Refined.*

  val nameOpt: Option[NonEmptyString] = NonEmptyString.from("  지민  ")
  nameOpt.foreach { name =>
    // <: String 덕분에 .length, .toUpperCase 같은 String 메서드를 그대로 호출 가능!
    println(s"이름: $name, 길이: ${name.length}")
  }

  println(NonEmptyString.from("   "))          // None
  println(Email.from("user@scala-lang.org"))    // Right(user@scala-lang.org)
  println(Email.from("not-an-email"))           // Left(올바르지 않은 이메일 형식입니다: 'not-an-email')
```

이렇게 검증을 통과해야만 생성자를 통해 만들 수 있는 패턴을 **스마트 생성자(Smart Constructor)**라고 부릅니다. 함수 시그니처에 `def sendWelcome(email: Email)`이라고 적혀 있으면, 함수 내부에서 매번 이메일 형식을 재검증할 필요가 없습니다.

---

## 15.6 실전 예제: 단위 안전 결제 도메인 모델

확장 메서드와 `opaque type`을 결합해 금액(`KRW`)과 수량(`Quantity`)을 안전하게 계산하는 예제를 만들어 봅시다.

```scala
object Commerce:
  opaque type KRW = Long
  object KRW:
    def apply(amount: Long): KRW =
      require(amount >= 0, s"금액은 음수일 수 없습니다: $amount")
      amount

    extension (a: KRW)
      def amount: Long = a
      def +(b: KRW): KRW = a + b
      def *(qty: Quantity): KRW = a * qty.count
      def formatted: String = f"${a}%,d원"

  opaque type Quantity = Int
  object Quantity:
    def apply(count: Int): Quantity =
      require(count > 0, s"수량은 1 이상이어야 합니다: $count")
      count

    extension (q: Quantity)
      def count: Int = q

case class LineItem(name: String, unitPrice: Commerce.KRW, qty: Commerce.Quantity):
  def subtotal: Commerce.KRW = unitPrice * qty

@main def runCommerce(): Unit =
  import Commerce.*

  val cart = List(
    LineItem("Scala 3 입문서", KRW(32000), Quantity(2)),
    LineItem("기계식 키보드", KRW(89000), Quantity(1))
  )

  cart.foreach { item =>
    println(s"${item.name}: ${item.unitPrice.formatted} x ${item.qty.count} = ${item.subtotal.formatted}")
  }

  val total = cart.map(_.subtotal).reduce(_ + _)
  println(s"총 결제 금액: ${total.formatted}")
```

실행 결과:

```text
Scala 3 입문서: 32,000원 x 2 = 64,000원
기계식 키보드: 89,000원 x 1 = 89,000원
총 결제 금액: 153,000원
```

단위 가격과 수량을 `Long`과 `Int`로 저장하므로 런타임 메모리 할당이 전혀 없고, `KRW + Quantity` 같은 잘못된 연산은 컴파일 시점에 즉시 거부됩니다.

---

## 15.7 비교: case class vs AnyVal vs opaque type

Scala에서 도메인 타입을 표현하는 세 가지 방법을 비교해 보겠습니다.

| 기준 | `case class UserId(v: Long)` | `class UserId(val v: Long) extends AnyVal` | `opaque type UserId = Long` |
| :--- | :---: | :---: | :---: |
| 컴파일 타임 타입 안전성 | O | O | O |
| 런타임 박싱(힙 할당) | 항상 발생 | 제네릭/`Option`/컬렉션에서는 발생 | **전혀 없음 (0 비용)** |
| 자동 `equals`/`hashCode`/`toString` | O | O | 직접 정의하거나 `given` 활용 |
| 패턴 매칭 추출 | O (`case UserId(v)`) | O | 불가 (래퍼가 없으므로) |
| 상한 바운드 `<:`로 읽기 호환 | 불가 | 불가 | **O** |
| 권장 용도 | 여러 필드를 묶은 값 객체 | Scala 2 호환 코드 | 단일 원시 타입 기반 고성능 도메인 타입 |

---

## 15.8 자주 하는 실수와 주의점

### 1. `opaque type`의 정의 스코프가 너무 넓은 경우

`opaque type UserId = Long`을 `@main` 함수와 같은 최상위 파일에 선언하면 **같은 파일 전체**에서 `UserId`가 `Long`으로 보입니다. 반드시 별도의 `object`(예: `object DomainIds`) 안에 감싸야 그 밖의 코드에서 불투명성이 유지됩니다.

### 2. 런타임 타입 체크(`isInstanceOf`)와 패턴 매칭

런타임에는 `UserId`라는 클래스가 아예 존재하지 않고 `Long`만 남아 있습니다. 따라서 `x.isInstanceOf[UserId]`나 `case id: UserId =>` 같은 패턴 매칭은 `Long`과 구분할 수 없으며 컴파일러가 경고를 표시합니다.

### 3. `CanEqual`과 함께 쓰기

14장의 `strictEquality`를 사용한다면 `opaque type`의 컴패니언 객체에 `given CanEqual[UserId, UserId] = CanEqual.derived`를 추가해 주면 안전한 동등성 비교가 가능합니다.

---

## 요약

- **`extension`**은 상속이나 소스 수정 없이 기존 타입에 메서드와 연산자를 추가하는 Scala 3 전용 문법이며, Scala 2의 `implicit class`를 대체합니다.
- 제네릭 확장 메서드와 `using`/타입 클래스를 결합하면 `42.show`, `items.toJson`처럼 자연스러운 API를 만들 수 있습니다.
- 확장 메서드는 현재 스코프, 명시적 `import`, 대상 타입의 컴패니언 객체, 스코프 내 `given` 인스턴스에서 탐색됩니다.
- **`opaque type`**은 컴파일 시점에는 완전히 별개의 타입으로 안전하게 구분하고, 런타임에는 래퍼 객체 없이 원래 타입 그대로 실행되는 **비용 0의 추상화**입니다.
- **상한 바운드(`<:`)**와 **스마트 생성자(`from`)**를 함께 쓰면 불변식(검증 규칙)이 타입 수준에 보장됩니다.
- `opaque type`은 반드시 전용 `object` 안에 정의해야 외부 코드에서 실제 표현 타입이 감춰집니다.

---

## 연습문제

1. `List[Int]`와 `List[Double]`이 아니라 일반 `List[A]`에 대해, 조건 `p: A => Boolean`을 만족하는 원소의 개수를 세는 확장 메서드 `countWhere`와 두 리스트를 교대로 섞는 `interleave` 확장 메서드를 작성해 보세요.
2. 14장에서 만든 `JsonEncoder[A]` 트레이트 안에 `extension (value: A) def toJson: String`을 추가하여 `Product("노트북", 1200000).toJson`처럼 호출할 수 있도록 리팩터링해 보세요.
3. `object Units` 안에 `opaque type Meters = Double`과 `opaque type Seconds = Double`, `opaque type MetersPerSecond = Double`을 정의하고, `Meters`를 `Seconds`로 나누면 `MetersPerSecond`가 반환되는 `/` 확장 메서드를 구현해 보세요.
4. `opaque type Percentage <: Int = Int`를 정의하고, `0` 이상 `100` 이하일 때만 `Right(value)`를 반환하는 스마트 생성자 `from(value: Int): Either[String, Percentage]`를 작성해 보세요.
5. `case class Temperature(celsius: Double)`과 `opaque type Celsius = Double`의 차이를 런타임 메모리 할당, 패턴 매칭 가능 여부, 타입 안전성 관점에서 정리해 보세요.

---

📖 [◀ 이전: 14장. given, using과 타입 클래스](ch14-given과타입클래스.md) | [목차](00-목차.md) | [다음: 16장. Future와 비동기 동시성 프로그래밍 ▶](ch16-Future와동시성.md)
