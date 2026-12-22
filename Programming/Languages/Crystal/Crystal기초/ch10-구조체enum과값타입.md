# 10장. 구조체(struct), enum과 값 타입

📖 [◀ 이전: 9장. 클래스(class)와 참조 타입](ch09-클래스와참조타입.md) | [목차](00-목차.md) | [다음: 11장. 모듈, 믹스인과 네임스페이스 ▶](ch11-모듈믹스인과네임스페이스.md)

---

Ruby에는 모든 사용자 정의 객체가 힙에 할당되는 `class`뿐이지만, Crystal에는 작고 가벼운 데이터를 성능 손실 없이 다룰 수 있는 **구조체(`struct`)**와 유한한 선택지를 타입으로 표현하는 **열거형(`enum`)**이 있습니다. 둘 다 `Value`를 상속하는 **값 타입(Value Type)**으로, 가비지 컬렉터(GC)의 부담을 줄이면서도 안전한 코드를 작성하게 해 줍니다.

이 장에서는 `class`와 `struct`의 메모리 배치와 복사 동작 차이, 불변 `struct` 설계, `record` 매크로, 연산자 오버로딩, 그리고 `enum`과 `@[Flags]` 비트 플래그 활용법까지 자세히 알아봅니다.

---

## 10.1 값 타입(`struct`)과 참조 타입(`class`)의 차이

Crystal에서 `struct`를 선언하면 `Reference` 대신 `Value`를 상속받습니다.

```crystal
struct Point
  getter x : Float64
  getter y : Float64

  def initialize(@x, @y)
  end
end

puts Point < Value     # => true
puts Point < Reference # => false
```

두 타입의 핵심 차이는 **메모리가 놓이는 위치**와 **대입/전달 시 동작**입니다.

![class 참조 타입 vs struct 값 타입](images/ch10-class-vs-struct.svg)

| 비교 항목 | `class` (참조 타입) | `struct` (값 타입) |
|---|---|---|
| 상위 타입 | `Reference` | `Value` |
| 메모리 할당 | 힙(Heap) — GC 관리 | 스택(Stack) 또는 인라인 저장 — GC 부담 없음 |
| 변수 대입 / 인자 전달 | 참조(포인터) 복사 (상태 공유) | 값 전체 복사 (독립적인 복사본) |
| 기본 `==` 동작 | 메모리 주소(동일성) 비교 | 모든 인스턴스 변수의 값 비교 |
| 상속 | 일반 클래스 상속 가능 | `abstract struct`를 제외한 구체 `struct`는 상속 불가 |
| 적합한 용도 | 가변 엔터티, 그래프/트리 노드, 리소스 핸들 | 좌표, 색상, 금액, 날짜/시간, 작은 불변 데이터 |

> **참고**: `struct`라도 크기가 매우 크면 복사 비용이 힙 할당보다 커질 수 있습니다. 또한 `struct`를 `class`의 인스턴스 변수나 `Array`에 담으면 그 컨테이너의 메모리 안에 인라인으로 배치되어 캐시 지역성이 매우 좋아집니다.

---

## 10.2 struct 정의와 값 복사 동작

### 값 복사의 실제 확인

`class`와 `struct`를 같은 코드로 비교해 보면 복사 동작의 차이가 분명히 드러납니다.

```crystal
class Node
  property value : Int32

  def initialize(@value)
  end
end

struct Counter
  property value : Int32

  def initialize(@value)
  end
end

n1 = Node.new(10)
n2 = n1
n2.value = 99
puts "Node: n1=#{n1.value}, n2=#{n2.value}" # 참조 공유

c1 = Counter.new(10)
c2 = c1
c2.value = 99
puts "Counter: c1=#{c1.value}, c2=#{c2.value}" # 값 복사 (독립적)
```

실행 결과:

```text
Node: n1=99, n2=99
Counter: c1=10, c2=99
```

`Counter`는 `c2 = c1` 시점에 값 전체가 복사되므로 `c2.value`를 변경해도 `c1.value`는 그대로 `10`입니다.

### 가변 struct의 대표적인 함정

값 타입은 복사되어 전달되므로, **컬렉션에서 꺼낸 가변 `struct`의 필드를 수정해도 원본 컬렉션에는 반영되지 않습니다.**

```crystal
struct Item
  property price : Int32

  def initialize(@price)
  end
end

items = [Item.new(1000), Item.new(2000)]

# 함정: item은 복사본이므로 items[0]은 바뀌지 않음!
item = items[0]
item.price = 1500
puts items[0].price # => 1000

# 올바른 방법: 수정한 복사본을 다시 대입
updated = items[0]
updated.price = 1500
items[0] = updated
puts items[0].price # => 1500
```

이 함정을 원천적으로 피하려면 `struct`를 가능하면 **불변(immutable)**으로 설계하는 것이 Crystal의 권장 관용구입니다.

---

## 10.3 불변 struct, 연산자 오버로딩과 `record`

### 불변 `struct`와 연산자 오버로딩

불변 `struct`는 `setter`를 두지 않고, 변경이 필요한 연산에서 새로운 `struct` 값을 반환합니다. `Point`, `Vec2`, `Color`, `Money` 같은 수학/도메인 값 객체에 특히 잘 어울립니다.

```crystal
struct Vec2
  getter x : Float64
  getter y : Float64

  def initialize(@x, @y)
  end

  def +(other : Vec2) : Vec2
    Vec2.new(@x + other.x, @y + other.y)
  end

  def -(other : Vec2) : Vec2
    Vec2.new(@x - other.x, @y - other.y)
  end

  def *(scalar : Number) : Vec2
    Vec2.new(@x * scalar, @y * scalar)
  end

  def length : Float64
    Math.hypot(@x, @y)
  end

  def normalize : Vec2
    len = length
    return Vec2.new(0.0, 0.0) if len == 0.0
    Vec2.new(@x / len, @y / len)
  end

  def to_s(io : IO) : Nil
    io << '(' << @x << ", " << @y << ')'
  end
end

a = Vec2.new(3.0, 4.0)
b = Vec2.new(1.0, -2.0)

puts "a + b = #{a + b}"
puts "a * 2 = #{a * 2}"
puts "|a| = #{a.length}"
puts "a == Vec2(3, 4): #{a == Vec2.new(3.0, 4.0)}"
```

실행 결과:

```text
a + b = (4.0, 2.0)
a * 2 = (6.0, 8.0)
|a| = 5.0
a == Vec2(3, 4): true
```

`struct`는 `==`와 `hash`를 자동으로 모든 필드 기준 값 비교로 구현해 주므로, 별도로 `def_equals_and_hash`를 적지 않아도 `a == Vec2.new(3.0, 4.0)`이 `true`가 되며 `Hash`의 키로도 바로 쓸 수 있습니다.

### `record` 매크로로 간결하게 선언하기

단순한 불변 값 객체를 만들 때 `struct`, `getter`, `initialize`를 매번 작성하는 대신 표준 라이브러리의 `record` 매크로를 사용할 수 있습니다.

```crystal
record Color, r : UInt8, g : UInt8, b : UInt8 do
  def to_hex : String
    sprintf("#%02X%02X%02X", r, g, b)
  end

  def with_red(new_r : UInt8) : Color
    copy_with(r: new_r)
  end
end

c = Color.new(255_u8, 128_u8, 0_u8)
puts c.to_hex                 # => #FF8000
puts c.with_red(0_u8).to_hex  # => #008000
puts c                        # => Color(@r=255, @g=128, @b=0)
```

`record`는 내부적으로 다음을 자동으로 생성합니다.

- `struct Color` 선언
- 각 필드의 `getter`와 `initialize`
- 일부 필드만 바꾼 새 복사본을 만드는 `copy_with(...)` 메서드
- `to_s(io : IO)` 구현

---

## 10.4 struct와 추상화

구체적인 `struct`는 다른 `struct`를 상속할 수 없지만, **`abstract struct`**를 부모로 삼거나 **모듈(`module`)**을 `include`해 공통 동작을 공유할 수 있습니다.

```crystal
abstract struct Discount
  abstract def apply(price : Int32) : Int32
end

struct PercentDiscount < Discount
  def initialize(@percent : Int32)
  end

  def apply(price : Int32) : Int32
    (price * (100 - @percent)) // 100
  end
end

struct FixedDiscount < Discount
  def initialize(@amount : Int32)
  end

  def apply(price : Int32) : Int32
    Math.max(0, price - @amount)
  end
end

discounts = [PercentDiscount.new(10), FixedDiscount.new(3000)] of Discount
discounts.each do |d|
  puts "#{d.class}: #{d.apply(20_000)}원"
end
```

실행 결과:

```text
PercentDiscount: 18000원
FixedDiscount: 17000원
```

> **참고**: `struct`도 `abstract struct`나 유니온 타입(`PercentDiscount | FixedDiscount`)의 원소로 다룰 수 있습니다. 이때 컴파일러는 값 타입을 안전하게 감싸는 내부 표현(tagged union)을 자동으로 생성해 GC 부담을 최소화합니다.

---

## 10.5 열거형(`enum`)

상태 코드, 요일, 방향, 주문 상태처럼 **정해진 집합의 값**을 표현할 때 문자열이나 정수 상수 대신 `enum`을 사용하면 오타를 컴파일 타임에 방지하고 코드의 의도를 명확하게 드러낼 수 있습니다.

### 기본 선언과 사용

```crystal
enum OrderStatus
  Pending
  Paid
  Shipped
  Delivered
  Cancelled
end

status = OrderStatus::Paid
puts status            # => Paid
puts status.value      # => 1 (기본값은 0부터 순차 증가)
puts status.paid?      # => true (자동 생성되는 질의 메서드!)
puts status.shipped?   # => false

# 메서드 호출 시 타입이 명확하면 접두사 생략(autocasting) 가능
def status_message(s : OrderStatus) : String
  case s
  when .pending?   then "결제 대기 중입니다."
  when .paid?      then "결제가 완료되었습니다."
  when .shipped?   then "상품이 배송 중입니다."
  when .delivered? then "배송이 완료되었습니다."
  when .cancelled? then "주문이 취소되었습니다."
  end
end

puts status_message(:shipped) # 심볼 리터럴이 OrderStatus::Shipped로 자동 캐스팅
```

실행 결과:

```text
Paid
1
true
false
상품이 배송 중입니다.
```

`enum`의 가장 강력한 기능 중 하나는 **자동 질의 메서드(`paid?`)**, **심볼 오토캐스팅(`:shipped`)**, 그리고 **`case` 문에서의 완전성 검사(exhaustiveness check)**입니다. 위 `status_message`에서 `when .cancelled?` 분기를 빼먹으면 컴파일러가 처리되지 않은 멤버가 있다고 알려 줍니다.

> **주의**: `case`의 완전성 검사를 받으려면 `when OrderStatus::Pending` 대신 `when .pending?` 또는 `when OrderStatus::Pending`으로 모든 멤버를 빠짐없이 나열하고 `else`를 쓰지 않아야 합니다. 나중에 `enum`에 새 상태를 추가하면 컴파일 에러가 발생해 수정해야 할 모든 분기를 컴파일러가 찾아 줍니다.

### 기저 타입과 명시적 값 지정

`enum`의 기본 기저 타입은 `Int32`이지만, 네트워크 프로토콜이나 메모리 절약을 위해 `UInt8`, `UInt16`, `Int64` 등을 지정할 수 있습니다.

```crystal
enum HttpStatus : UInt16
  OK                  = 200
  Created             = 201
  BadRequest          = 400
  Unauthorized        = 401
  NotFound            = 404
  InternalServerError = 500

  def success? : Bool
    (200..299).includes?(value)
  end

  def client_error? : Bool
    (400..499).includes?(value)
  end
end

code = HttpStatus::NotFound
puts "#{code} (#{code.value}) - client_error=#{code.client_error?}"

# 정수 값으로 enum 변환 (없으면 nil)
p HttpStatus.from_value?(200) # => HttpStatus::OK
p HttpStatus.from_value?(999) # => nil
```

실행 결과:

```text
NotFound (404) - client_error=true
HttpStatus::OK
nil
```

문자열에서 변환할 때는 `HttpStatus.parse("NotFound")` 또는 실패 시 `nil`을 돌려주는 `HttpStatus.parse?("unknown")`을 사용합니다.

---

## 10.6 `@[Flags]` 비트 플래그 enum

파일 권한(읽기/쓰기/실행)이나 옵션 조합처럼 **여러 값을 동시에 선택**해야 할 때는 `@[Flags]` 어노테이션을 붙입니다. 컴파일러가 자동으로 `1, 2, 4, 8, ...`의 2의 거듭제곱 값을 할당하고 `None`, `All` 멤버를 추가합니다.

```crystal
@[Flags]
enum Permission : UInt8
  Read    # 1 (0001)
  Write   # 2 (0010)
  Execute # 4 (0100)
end

# | 연산자로 여러 권한 조합
perms = Permission::Read | Permission::Write
puts perms              # => Read | Write
puts perms.value        # => 3
puts perms.read?        # => true
puts perms.write?       # => true
puts perms.execute?     # => false
puts perms.includes?(Permission::Read | Permission::Write) # => true

# & 연산자와 ~ 연산자로 권한 제거
readonly = perms & ~Permission::Write
puts readonly           # => Read
puts readonly.write?    # => false
```

실행 결과:

```text
Read | Write
3
true
true
false
true
Read
false
```

`@[Flags]` 열거형을 사용하면 정수로 비트 마스크를 직접 다루는 것보다 훨씬 읽기 쉽고 타입 안전한 코드를 작성할 수 있습니다.

---

## 요약

- `struct`는 `Value`를 상속하는 **값 타입**으로 스택 또는 인라인에 저장되어 GC 부담이 없고, 대입 시 값 전체가 복사됩니다.
- `class`는 `Reference`를 상속하는 **참조 타입**으로 힙에 저장되며 상태 공유가 필요한 엔터티·그래프 등에 적합합니다.
- 가변 `struct`를 컬렉션에서 꺼내 수정하면 복사본만 바뀌므로, `struct`는 가능한 한 **불변(immutable)**으로 설계하는 것이 좋습니다.
- `record` 매크로를 사용하면 불변 `struct`, `getter`, `initialize`, `copy_with`, `to_s`를 한 줄로 생성할 수 있습니다.
- `enum`은 정해진 집합의 값을 타입 안전하게 표현하며, 자동 질의 메서드(`.paid?`), 심볼 오토캐스팅(`:paid`), `case` 완전성 검사를 제공합니다.
- `@[Flags]` 어노테이션을 붙인 `enum`은 비트 마스크 조합(`|`, `&`, `~`)을 타입 안전하게 다룰 수 있습니다.

---

## 연습문제

1. `record Money, amount : Int64, currency : String`을 정의하고, 같은 통화일 때만 `+`, `-` 연산을 수행(통화가 다르면 예외 발생)하는 메서드를 추가해 보세요.
2. `class`와 `struct`로 각각 `Box` 타입을 만들어 `Array`에 넣고, 원소를 꺼내 필드를 바꾼 뒤 원본 배열의 값이 어떻게 달라지는지 확인해 보세요.
3. `enum Direction` (`Up`, `Down`, `Left`, `Right`)을 정의하고, `Vec2`에 `move(dir : Direction, step : Float64 = 1.0) : Vec2` 메서드를 `case` 문으로 구현하세요.
4. `enum HttpStatus : UInt16`에 `retryable?` 메서드를 추가해 `500` 이상이거나 `429`(TooManyRequests)일 때 `true`를 반환하도록 확장해 보세요.
5. `@[Flags]`를 사용해 `TextStyle`(`Bold`, `Italic`, `Underline`, `Strike`) 열거형을 만들고, 스타일 추가/제거/포함 여부를 테스트하는 코드를 작성해 보세요.

---

📖 [◀ 이전: 9장. 클래스(class)와 참조 타입](ch09-클래스와참조타입.md) | [목차](00-목차.md) | [다음: 11장. 모듈, 믹스인과 네임스페이스 ▶](ch11-모듈믹스인과네임스페이스.md)
