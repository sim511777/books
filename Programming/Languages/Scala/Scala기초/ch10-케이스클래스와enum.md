# 10장. 케이스 클래스, enum과 대수적 데이터 타입

📖 [◀ 이전: 9장. 트레이트(trait)와 믹스인](ch09-트레이트와믹스인.md) | [목차](00-목차.md) | [다음: 11장. 패턴 매칭 완전 정복 ▶](ch11-패턴매칭완전정복.md)

---

데이터를 표현하는 클래스를 작성할 때마다 생성자, `equals`, `hashCode`, `toString`, 복사 메서드를 손수 작성하는 일은 지루하고 버그가 생기기 쉽습니다. 또한 "주문 상태는 대기·결제완료·배송중·취소 중 하나다"처럼 **정해진 선택지 중 하나**를 표현하려 할 때 문자열이나 상수 정수를 쓰면 잘못된 값이 스며들기 마련입니다.

Scala 3는 **케이스 클래스(`case class`)**와 새로 도입된 **`enum`**으로 이 문제를 매우 우아하게 해결합니다. 이 두 도구를 결합하면 함수형 프로그래밍의 핵심 모델링 기법인 **대수적 데이터 타입(Algebraic Data Type, ADT)**을 간결하고 타입 안전하게 작성할 수 있습니다.

## 1. 케이스 클래스(`case class`)

클래스 선언 앞에 `case` 키워드를 붙이면, 컴파일러가 **불변 데이터 모델**에 필요한 메서드를 자동으로 생성해 줍니다.

```scala
case class User(id: Long, name: String, email: String)

@main def runCaseClass(): Unit =
  val u1 = User(1L, "민수", "minsu@example.com")
  val u2 = User(1L, "민수", "minsu@example.com")
  val u3 = u1.copy(email = "minsu.kim@example.com")

  println(u1)              // 자동 toString
  println(u1 == u2)        // 구조적 동등성 (true)
  println(u1 eq u2)        // 참조 동등성 (false)
  println(u3)              // copy로 만든 새 인스턴스
  println(u1.name)         // 생성자 매개변수는 기본 val
```

실행 결과:

```text
User(1,민수,minsu@example.com)
true
false
User(1,민수,minsu.kim@example.com)
민수
```

### 컴파일러가 자동으로 만들어 주는 것들

| 자동 생성 요소 | 설명 |
|---|---|
| `val` 필드 | 모든 생성자 매개변수가 기본적으로 공개 불변 필드(`val`)가 됨 |
| 컴패니언 `apply` | `new` 없이 `User(...)` 형태로 생성 가능 (Scala 3는 일반 클래스도 `new` 생략 가능) |
| 컴패니언 `unapply` | 11장에서 배울 패턴 매칭에서 구조 분해 가능 (`case User(id, name, _) =>`) |
| `equals` / `hashCode` | 참조 주소가 아닌 **필드 값** 기준의 구조적 동등성 |
| `toString` | 디버깅에 친화적인 `User(1,민수,minsu@example.com)` 형식 |
| `copy` | 특정 필드만 바꾼 새 불변 인스턴스 생성 |
| `Serializable` | JVM 직렬화 인터페이스 기본 구현 |
| `Product` | 필드 수(`productArity`), 이름(`productElementName`) 등 메타 정보 제공 |

### `copy` 메서드와 불변 업데이트

불변 데이터 모델에서는 객체의 필드를 직접 고치는 대신 `copy`로 변경된 복사본을 만듭니다. 기본값이 그대로 유지되므로 중첩된 구조에서도 원하는 부분만 안전하게 갱신할 수 있습니다.

```scala
case class Address(city: String, zipCode: String)
case class Member(name: String, address: Address, active: Boolean = true)

@main def runNestedCopy(): Unit =
  val m1 = Member("지민", Address("서울", "06236"))
  val m2 = m1.copy(address = m1.address.copy(city = "부산", zipCode = "48058"))

  println(m1)
  println(m2)
```

실행 결과:

```text
Member(지민,Address(서울,06236),true)
Member(지민,Address(부산,48058),true)
```

원본 `m1`은 전혀 바뀌지 않았기 때문에, 여러 함수나 스레드가 `m1`을 동시에 참조해도 안전합니다.

### 주의: `case class`에 `var`를 넣지 마세요

문법적으로는 `case class Bad(var count: Int)`가 허용되지만, `var` 필드가 바뀌면 `hashCode`도 함께 바뀝니다. 이 객체를 `Set`이나 `Map`의 키로 넣어 둔 상태에서 필드를 수정하면 컬렉션에서 영원히 찾을 수 없게 됩니다. 케이스 클래스는 **항상 불변**으로 유지하세요.

## 2. `case object`

상태(필드)가 없는 싱글턴 데이터 값은 `case object`로 선언합니다. `case class Empty()`처럼 매번 새 인스턴스를 만들 필요가 없을 때 메모리와 가독성 모두 유리하며, `toString`, `equals`, `hashCode`, `Serializable`을 자동으로 얻습니다.

```scala
sealed trait LogLevel
case object Debug extends LogLevel
case object Info extends LogLevel
case object Error extends LogLevel
```

Scala 3에서는 이런 단순한 열거형에 `sealed trait` + `case object` 조합 대신 바로 다음에 배울 **`enum`**을 사용하는 것이 훨씬 간결합니다.

## 3. Scala 3의 `enum`

Scala 3는 오랜 숙원이었던 일급 `enum` 문법을 도입했습니다. 단순한 상수 열거부터 매개변수와 메서드를 가진 합 타입(sum type)까지 모두 하나의 일관된 문법으로 표현할 수 있습니다.

### 단순 열거형

```scala
enum Direction:
  case North, South, East, West

@main def runSimpleEnum(): Unit =
  val dir = Direction.North
  println(dir)                     // North
  println(dir.ordinal)             // 0
  println(Direction.fromOrdinal(2)) // East
  println(Direction.valueOf("West")) // West
  println(Direction.values.mkString(", ")) // North, South, East, West
```

모든 단순 `enum`은 컴파일러가 다음 메서드를 자동으로 제공합니다.

- `values`: 모든 항목을 담은 `Array`
- `valueOf(name: String)`: 이름으로 항목을 찾음 (없으면 `IllegalArgumentException`)
- `fromOrdinal(n: Int)`: 0부터 시작하는 순서 번호로 항목을 찾음
- `ordinal`: 각 항목의 순서 번호(`Int`)

### 매개변수와 메서드를 가진 `enum`

각 열거 항목에 고유한 데이터를 담고, `enum` 본문에 메서드를 추가할 수도 있습니다.

```scala
enum Color(val hex: String):
  case Red   extends Color("#FF0000")
  case Green extends Color("#00FF00")
  case Blue  extends Color("#0000FF")

  def isPrimary: Boolean = true

  def cssDeclaration: String = s"color: $hex;"

@main def runParamEnum(): Unit =
  val c = Color.Blue
  println(c.hex)            // #0000FF
  println(c.cssDeclaration) // color: #0000FF;
```

### Java `enum`과의 상호운용

단순 `enum`이나 매개변수만 있는 `enum`이 Java의 `enum`과 호환되어야 한다면 `java.lang.Enum`을 명시적으로 상속하면 됩니다.

```scala
enum HttpMethod extends java.lang.Enum[HttpMethod]:
  case Get, Post, Put, Delete
```

이렇게 하면 Java 코드에서도 표준 `enum`과 똑같이 `HttpMethod.GET`처럼은 아니더라도(이름은 그대로 `Get`) `values()`, `name()`, `ordinal()` 등을 그대로 사용할 수 있습니다.

## 4. 대수적 데이터 타입(ADT)

**대수적 데이터 타입(Algebraic Data Type, ADT)**은 타입들을 두 가지 방식으로 조합해 도메인 데이터를 정확하게 모델링하는 기법입니다. 이름에 "대수적"이 붙은 이유는 각 타입이 가질 수 있는 **값의 개수**를 곱셈과 덧셈으로 계산할 수 있기 때문입니다.

### 곱 타입(Product Type): "A **그리고** B"

`case class`와 튜플이 대표적인 곱 타입입니다. 예를 들어 `Boolean`(2가지)과 `Boolean`(2가지)을 함께 가진 `Pair(a: Boolean, b: Boolean)`이 가질 수 있는 값의 개수는 2 × 2 = 4가지입니다.

```scala
case class Coordinate(x: Double, y: Double) // x 그리고 y
```

### 합 타입(Sum Type): "A **또는** B"

Scala 3의 `enum`(또는 `sealed trait`)이 대표적인 합 타입입니다. `enum Payment`가 `Cash`(1가지) **또는** `Card(number)` **또는** `BankTransfer(bank, account)`라면, 가능한 값의 개수는 각 케이스의 값의 개수를 **더한 것**과 같습니다.

```scala
enum PaymentMethod:
  case Cash
  case Card(cardNumber: String, expiry: String)
  case BankTransfer(bankCode: String, accountNumber: String)
```

이것이 기존 객체지향에서 "필드를 다 때려 넣고 `null`로 구분하는 방식"보다 훨씬 뛰어난 이유는 **불가능한 상태를 타입 수준에서 원천 차단**하기 때문입니다.

예를 들어 결제 상태를 다음처럼 잘못 설계해 보겠습니다.

```scala
// 나쁜 예: 불가능한 상태가 허용됨 (결제 완료인데 실패 사유가 있거나, 승인번호가 null)
case class BadPayment(
  status: String,
  approvedCode: Option[String],
  failureReason: Option[String],
  refundedAmount: Option[Int]
)
```

`BadPayment`에서는 `status = "COMPLETED"`이면서 `failureReason = Some("잔액 부족")`인 모순된 객체가 아무 문제 없이 만들어집니다. 이제 같은 도메인을 ADT(`enum`)로 모델링해 보겠습니다.

```scala
// 좋은 예: 각 상태에 꼭 필요한 데이터만 존재함
enum PaymentState:
  case Pending(orderId: String)
  case Approved(orderId: String, approvalCode: String, amount: Int)
  case Failed(orderId: String, reason: String)
  case Refunded(orderId: String, refundedAmount: Int)

def describePayment(state: PaymentState): String = state match
  case PaymentState.Pending(id) =>
    s"주문 $id: 결제 대기 중"
  case PaymentState.Approved(id, code, amount) =>
    s"주문 $id: ${amount}원 승인 완료 (승인번호: $code)"
  case PaymentState.Failed(id, reason) =>
    s"주문 $id: 결제 실패 ($reason)"
  case PaymentState.Refunded(id, amount) =>
    s"주문 $id: ${amount}원 환불 완료"

@main def runAdt(): Unit =
  val s1 = PaymentState.Approved("ORD-101", "APP-9921", 45000)
  val s2 = PaymentState.Failed("ORD-102", "한도 초과")
  println(describePayment(s1))
  println(describePayment(s2))
```

실행 결과:

```text
주문 ORD-101: 45000원 승인 완료 (승인번호: APP-9921)
주문 ORD-102: 결제 실패 (한도 초과)
```

이제는 "승인 완료 상태인데 승인번호가 없는 경우"나 "실패 상태인데 환불 금액이 들어 있는 경우"가 애초에 컴파일조차 되지 않습니다. 실무에서 이 원칙은 **"불가능한 상태를 표현할 수 없게 만들어라(Make illegal states unrepresentable)"**라는 유명한 설계 지침으로 불립니다.

## 5. `enum` vs `sealed trait`

Scala 3에서 합 타입(ADT)을 만들 때는 `enum`이 기본 선택지이지만, 상황에 따라 `sealed trait`가 더 나은 경우도 있습니다.

| 비교 항목 | `enum` (Scala 3) | `sealed trait` + `case class`/`case object` |
|---|---|---|
| 문법 간결성 | 매우 간결함 | 상대적으로 장황함 |
| 타입 추론(WIDENING) | 모든 케이스의 기본 타입이 `enum` 타입으로 깔끔하게 추론 | 때때로 구체 `case class` 타입으로 좁게 추론됨 |
| `values` / `fromOrdinal` | 단순 케이스에서 자동 제공 | 직접 작성해야 함 |
| 여러 계층의 중간 트레이트 | 불가능 (단일 계층) | 가능 (계층화 ADT) |
| 파일 간 확장 | 같은 파일 안에서만 가능 | 같은 파일 안에서만 가능 |
| 권장 용도 | 대부분의 ADT와 열거형 | 복잡한 계층 구조나 믹스인이 필요한 ADT |

> **참고**: `enum`의 케이스 안에서 제네릭 타입 매개변수(`enum Tree[+A]`)를 사용할 수 있습니다. 바로 다음 절에서 재귀 ADT를 통해 직접 확인해 보겠습니다.

## 6. 재귀적 ADT

ADT는 자기 자신을 포함할 수 있어 트리, 수식, JSON 같은 **재귀적 데이터 구조**를 표현할 때 탁월합니다.

### 산술 수식 평가기

```scala
enum Expr:
  case Num(value: Double)
  case Add(left: Expr, right: Expr)
  case Mul(left: Expr, right: Expr)
  case Neg(inner: Expr)

  def eval: Double = this match
    case Num(v)    => v
    case Add(l, r) => l.eval + r.eval
    case Mul(l, r) => l.eval * r.eval
    case Neg(e)    => -e.eval

@main def runExpr(): Unit =
  import Expr.*
  // -(2 + 3 * 4) = -14.0
  val expression = Neg(Add(Num(2), Mul(Num(3), Num(4))))
  println(s"결과: ${expression.eval}")
```

실행 결과:

```text
결과: -14.0
```

### 제네릭 이진 트리

```scala
enum Tree[+A]:
  case Empty
  case Node(value: A, left: Tree[A], right: Tree[A])

  def size: Int = this match
    case Empty         => 0
    case Node(_, l, r) => 1 + l.size + r.size

  def map[B](f: A => B): Tree[B] = this match
    case Empty         => Empty
    case Node(v, l, r) => Node(f(v), l.map(f), r.map(f))

@main def runTree(): Unit =
  import Tree.*
  val tree = Node(1, Node(2, Empty, Empty), Node(3, Node(4, Empty, Empty), Empty))
  println(s"크기: ${tree.size}")
  println(s"2배: ${tree.map(_ * 2)}")
```

실행 결과:

```text
크기: 4
2배: Node(2,Node(4,Empty,Empty),Node(6,Node(8,Empty,Empty),Empty))
```

## 7. 스마트 생성자(Smart Constructor) 패턴

케이스 클래스가 불변 데이터를 보장해 주지만, "나이는 0 이상이어야 한다" 또는 "이메일은 `@`를 포함해야 한다" 같은 **도메인 불변식(invariant)**은 타입만으로는 검사할 수 없습니다. 이때 생성자를 숨기고 컴패니언 객체의 `of`나 `from` 메서드를 통해서만 생성하도록 제한하는 패턴을 **스마트 생성자**라고 합니다.

```scala
final case class Email private (value: String):
  override def toString: String = value

object Email:
  def from(raw: String): Either[String, Email] =
    val trimmed = raw.trim
    if trimmed.contains("@") && trimmed.length >= 5 then
      Right(new Email(trimmed))
    else
      Left(s"유효하지 않은 이메일 형식입니다: '$raw'")

@main def runSmartConstructor(): Unit =
  println(Email.from("alice@example.com"))
  println(Email.from("invalid-email"))
```

실행 결과:

```text
Right(alice@example.com)
Left(유효하지 않은 이메일 형식입니다: 'invalid-email')
```

> **참고**: `private` 생성자 때문에 `Email("...")` 직접 호출은 막히지만, `case class`는 기본적으로 `copy`와 컴패니언 `apply`가 같은 파일에서 여전히 생성할 수 있습니다. 엄격한 검증이 필요할 때는 `Email.from`을 사용하도록 유도하거나, 15장에서 배울 **`opaque type`**을 활용하면 런타임 오버헤드 없이 더욱 강력하게 캡슐화할 수 있습니다.

## 8. `case class` + `enum` 실전 모델링 예제

온라인 쇼핑몰의 주문 도메인을 하나의 작은 모델로 정리해 보겠습니다.

```scala
enum OrderStatus:
  case Created
  case Paid(transactionId: String)
  case Shipped(trackingNumber: String)
  case Delivered
  case Cancelled(reason: String)

case class OrderItem(productName: String, unitPrice: Int, quantity: Int):
  require(quantity > 0, "수량은 1 이상이어야 합니다.")
  def subtotal: Int = unitPrice * quantity

case class Order(
  id: String,
  items: List[OrderItem],
  status: OrderStatus = OrderStatus.Created
):
  def totalAmount: Int = items.map(_.subtotal).sum

  def markPaid(txId: String): Order = status match
    case OrderStatus.Created => copy(status = OrderStatus.Paid(txId))
    case other               => this

@main def runOrderModel(): Unit =
  val order = Order(
    id = "ORD-2026-001",
    items = List(
      OrderItem("Scala 3 입문서", 32000, 1),
      OrderItem("기계식 키캡", 15000, 2)
    )
  )
  val paidOrder = order.markPaid("TX-778899")
  println(s"총액: ${paidOrder.totalAmount}원")
  println(s"상태: ${paidOrder.status}")
```

실행 결과:

```text
총액: 62000원
상태: Paid(TX-778899)
```

이처럼 데이터 구조는 `case class`와 `enum`으로 순수하게 정의하고, 상태 전이는 `copy`와 패턴 매칭으로 표현하면 코드가 읽기 쉽고 테스트하기가 매우 간단해집니다.

## 요약

- `case class`는 불변 `val` 필드, `equals`/`hashCode`/`toString`, `copy`, 패턴 매칭용 `unapply`를 자동으로 생성합니다.
- `case object`는 상태가 없는 싱글턴 데이터 값을 표현할 때 사용합니다.
- Scala 3의 `enum`은 단순 열거형부터 매개변수·메서드를 가진 합 타입(ADT)까지 간결하게 표현합니다.
- **대수적 데이터 타입(ADT)**은 곱 타입(`case class`)과 합 타입(`enum`/`sealed trait`)의 조합으로 "불가능한 상태를 표현할 수 없게" 만듭니다.
- 재귀적 ADT는 수식, 트리 같은 계층 데이터를 표현하고 처리하는 데 매우 적합합니다.
- 스마트 생성자는 `Either`나 `Option`을 반환해 도메인 불변식을 만족하는 값만 생성하도록 돕습니다.

## 연습문제

1. `Book(title: String, author: String, pages: Int)` 케이스 클래스를 만들고, `copy`를 이용해 제목과 페이지 수만 바꾼 개정판 인스턴스를 생성해 원본과 `==` 및 `eq`로 비교해 보세요.
2. `Weekday`라는 이름의 단순 `enum`(월~일)을 만들고, 주말인지 판별하는 `isWeekend: Boolean` 메서드를 추가한 뒤 `Weekday.values`를 순회하며 출력해 보세요.
3. 도형의 넓이를 계산하는 `Shape` `enum`(`Circle(radius)`, `Rectangle(width, height)`, `Triangle(base, height)`)을 정의하고, `area: Double` 메서드를 패턴 매칭으로 구현해 보세요.
4. 본문의 `Expr` enum에 나눗셈(`Div`)과 뺄셈(`Sub`) 케이스를 추가하고, 0으로 나누는 경우를 고려해 `eval`이 `Option[Double]`을 반환하도록 확장해 보세요.
5. 1부터 100 사이의 값만 허용하는 `Percentage` 케이스 클래스와 `Percentage.of(value: Int): Either[String, Percentage]` 스마트 생성자를 작성하고, 정상 값과 범위 밖 값으로 테스트해 보세요.

---

📖 [◀ 이전: 9장. 트레이트(trait)와 믹스인](ch09-트레이트와믹스인.md) | [목차](00-목차.md) | [다음: 11장. 패턴 매칭 완전 정복 ▶](ch11-패턴매칭완전정복.md)
