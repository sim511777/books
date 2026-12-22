# 9장. 케이스 오브젝트(Variant Object)와 distinct 타입

📖 [◀ 이전: 8장. object, 튜플과 열거형(enum)](ch08-object튜플과enum.md) | [목차](00-목차.md) | [다음: 10장. 참조(ref), 포인터(ptr)와 ORC 메모리 관리 ▶](ch10-참조포인터와ORC.md)

---

8장에서 `object`, 튜플, 열거형(`enum`)을 이용해 관련 데이터를 묶고 의미 있는 이름을 붙이는 방법을 배웠습니다. 그러나 실제 프로그램에서는 "하나의 값이 상황에 따라 서로 다른 구조를 가진다"거나 "똑같은 `int`이지만 서로 섞여서는 안 되는 도메인 개념이다"와 같은 요구가 자주 나타납니다.

예를 들어 네트워크 응답은 성공했을 때의 본문 문자열이 필요하고, 실패했을 때의 상태 코드와 에러 메시지가 필요합니다. 반대로 물리 계산에서는 미터(`m`)와 피트(`ft`)가 모두 `float`로 표현되지만, 두 값을 그대로 더하는 순간 치명적인 버그가 발생합니다. 이 장에서는 Nim의 타입 시스템이 이러한 문제를 컴파일 타임과 런타임에서 우아하게 막아 주는 두 가지 도구, **케이스 오브젝트(Variant Object)**와 **`distinct` 타입**을 다룹니다.

## 9.1 케이스 오브젝트(Variant Object)란?

케이스 오브젝트는 열거형(`enum`)이나 정수·문자 같은 순서형(ordinal) **판별자(discriminator)** 필드의 값에 따라 `object` 내부의 필드 구성이 달라지는 타입입니다. 함수형 언어의 **합 타입(Sum Type)**, Rust의 `enum`, C의 태그드 유니온(tagged union)에 해당합니다.

일반 `object`로 "성공 또는 실패"를 표현하면 사용하지 않는 필드까지 항상 메모리에 채워 두고 관례에 의존해 읽어야 합니다. 반면 케이스 오브젝트를 사용하면 **현재 어떤 상태인지(태그)**와 **그 상태에 유효한 필드**를 타입 수준에서 하나로 묶을 수 있습니다.

### 기본 문법

`object` 정의 안에 `case 판별자명: 타입` 블록을 작성하고, `of` 절로 각 상태에 속하는 필드를 나열합니다.

```nim
type
  ShapeKind = enum
    skCircle
    skRectangle
    skTriangle

  Shape = object
    color: string
    case kind: ShapeKind
    of skCircle:
      radius: float
    of skRectangle:
      width, height: float
    of skTriangle:
      base, triHeight: float
```

위 코드에서 주목할 점이 세 가지 있습니다.

1. **공통 필드와 가변 필드의 공존**: `color: string`처럼 모든 변형(variant)에 공통으로 필요한 필드는 `case` 블록 위에 둡니다.
2. **판별자 필드**: `kind: ShapeKind`는 반드시 순서형(`enum`, `bool`, `char`, `int` 등)이어야 합니다.
3. **고유한 필드 이름**: 하나의 케이스 오브젝트 안에서는 서로 다른 `of` 분기라도 필드 이름이 중복될 수 없습니다. `skRectangle`과 `skTriangle`에서 모두 `height`를 쓰면 컴파일 에러가 나므로, 위처럼 `height`와 `triHeight`로 구분합니다.

### 생성과 패턴 매칭

케이스 오브젝트를 생성할 때는 반드시 판별자 필드(`kind`)를 지정해야 합니다. 이후 값을 사용할 때는 `case` 문으로 `kind`를 검사해 각 분기에 맞는 필드에 안전하게 접근합니다.

```nim
import std/math

proc area(s: Shape): float =
  case s.kind
  of skCircle:
    result = PI * s.radius * s.radius
  of skRectangle:
    result = s.width * s.height
  of skTriangle:
    result = 0.5 * s.base * s.triHeight

let shapes = [
  Shape(color: "red", kind: skCircle, radius: 3.0),
  Shape(color: "blue", kind: skRectangle, width: 4.0, height: 5.0),
  Shape(color: "green", kind: skTriangle, base: 6.0, triHeight: 4.0)
]

for s in shapes:
  echo s.color, " ", s.kind, " -> 넓이: ", area(s)
```

실행 결과는 다음과 같습니다.

```text
red skCircle -> 넓이: 28.274333882308138
blue skRectangle -> 넓이: 20.0
green skTriangle -> 넓이: 12.0
```

> **참고**: `enum` 판별자에 대한 `case` 문은 모든 분기를 빠짐없이 처리해야 합니다. 새로운 열거형 값(예: `skPolygon`)을 추가한 뒤 `area` 프로시저를 수정하지 않으면 컴파일러가 즉시 오류를 알려 주므로 누락 버그를 원천적으로 방지할 수 있습니다.

## 9.2 케이스 오브젝트의 심화 활용과 안전 규칙

### 다중 분기와 빈 분기(`discard`)

여러 판별자 값이 동일한 필드를 공유하거나, 아무 필드도 갖지 않는 변형이 필요할 때는 쉼표로 값을 묶거나 `discard`를 사용합니다.

```nim
type
  TokenKind = enum
    tkEof
    tkNewline
    tkInt
    tkFloat
    tkIdent
    tkString

  Token = object
    line, col: int
    case kind: TokenKind
    of tkEof, tkNewline:
      discard
    of tkInt:
      intVal: int
    of tkFloat:
      floatVal: float
    of tkIdent, tkString:
      text: string

let eofTok = Token(line: 10, col: 1, kind: tkEof)
let idTok = Token(line: 2, col: 5, kind: tkIdent, text: "username")
echo eofTok.kind, " at ", eofTok.line
echo idTok.kind, ": ", idTok.text
```

`of tkEof, tkNewline: discard`처럼 명시적으로 비워 두면 해당 상태에는 추가 데이터가 없다는 의도가 코드에 분명하게 드러납니다.

### 중첩 케이스 오브젝트와 `ref object`

파서나 인터프리터에서 흔히 쓰는 **추상 구문 트리(AST)**는 케이스 오브젝트가 빛을 발하는 대표적인 사례입니다. 자기 자신을 직접 값 필드로 포함하면 크기가 무한해지므로, 재귀 구조에서는 `ref object`를 사용합니다. (참조 타입과 메모리 관리는 10장에서 자세히 다룹니다.)

```nim
type
  ExprKind = enum
    ekNumber
    ekAdd
    ekMul
    ekNeg

  Expr = ref object
    case kind: ExprKind
    of ekNumber:
      value: float
    of ekAdd, ekMul:
      left, right: Expr
    of ekNeg:
      operand: Expr

proc num(v: float): Expr = Expr(kind: ekNumber, value: v)
proc add(a, b: Expr): Expr = Expr(kind: ekAdd, left: a, right: b)
proc mul(a, b: Expr): Expr = Expr(kind: ekMul, left: a, right: b)
proc neg(a: Expr): Expr = Expr(kind: ekNeg, operand: a)

proc eval(e: Expr): float =
  case e.kind
  of ekNumber: e.value
  of ekAdd: eval(e.left) + eval(e.right)
  of ekMul: eval(e.left) * eval(e.right)
  of ekNeg: -eval(e.operand)

# (3 + 4) * (-2) = -14.0
let tree = mul(add(num(3), num(4)), neg(num(2)))
echo "평가 결과: ", eval(tree)
```

실행 결과는 `평가 결과: -14.0`입니다.

### 런타임 검사와 컴파일 타임 안전성

잘못된 분기의 필드에 접근하면 Nim은 `FieldDefect` 예외를 발생시켜 메모리 손상을 막습니다.

```nim
let s = Shape(color: "red", kind: skCircle, radius: 2.0)
try:
  echo s.width  # skCircle에는 width 필드가 없음!
except FieldDefect as e:
  echo "런타임 오류 감지: ", e.msg
```

또한 **판별자(`kind`)가 가리키는 분기가 바뀔 때는 객체 전체를 새로 대입**하는 것이 안전합니다.

```nim
var s = Shape(color: "red", kind: skCircle, radius: 2.0)
# s.kind = skRectangle  # 컴파일 타임/런타임에서 안전하지 않을 수 있음
s = Shape(color: "red", kind: skRectangle, width: 3.0, height: 4.0)
echo s.kind, " -> ", area(s)
```

Nim 컴파일러는 `--experimental:strictCaseObjects` 옵션을 통해 `case` 분기 안에서만 해당 필드에 접근할 수 있도록 **컴파일 타임에 정적 검증**을 강화할 수도 있습니다. 또한 일반 `object`를 만들 때 `else:` 절을 케이스 오브젝트 정의에 둘 수도 있지만, `enum` 판별자라면 새 항목 추가를 컴파일러가 잡아낼 수 있도록 모든 `of` 분기를 명시하는 편이 훨씬 좋습니다.

### 다른 언어의 유사 기능 비교

| 언어 | 대응 기능 | 타입 안전성 | 특징 |
|------|-----------|-------------|------|
| **Nim** | 케이스 오브젝트 (`object` + `case`) | 판별자 검사 (`FieldDefect` / 정적 분석) | 공통 필드와 가변 필드를 자유롭게 혼합 가능 |
| **Rust** | `enum` (대수적 데이터 타입) | 컴파일 타임 완전 보장 | 패턴 매칭 없이는 내부 필드에 접근 불가 |
| **C** | `struct` + `enum` + `union` | 없음 (수동 관리) | 잘못된 멤버를 읽어도 미정의 동작(UB) 발생 |
| **TypeScript** | 판별 유니온 (Discriminated Union) | 컴파일 타임(구조적 타입) | 리터럴 태그 프로퍼티로 타입 좁히기 |

### 케이스 오브젝트 설계 팁

1. **생성 헬퍼 프로시저 제공**: `initCircle(radius)`처럼 생성자를 감싸 두면 호출 코드가 간결해지고 초기값 검증을 한곳에 모을 수 있습니다.
2. **외부 노출 시 불변 판별자 유지**: 모듈 밖에서는 판별자 필드를 임의로 바꾸지 못하게 하고, 상태 전환은 새 객체를 반환하는 프로시저로 유도하세요.
3. **`else` 대신 모든 `of` 나열**: `case s.kind` 문에서 `else:`를 쓰면 나중에 새로운 변형을 추가했을 때 컴파일러가 누락된 분기를 경고하지 못합니다.

## 9.3 `distinct` 타입으로 도메인 오류 원천 차단하기

프로그램의 버그 중 상당수는 문법적으로는 전혀 문제가 없지만 **의미적으로 다른 값**을 섞어 쓰는 데서 발생합니다.

```nim
proc transfer(fromId: int, toId: int, amount: int) =
  echo "계좌 ", fromId, " -> ", toId, " : ", amount, "원 이체"

let userId = 1001
let accountId = 5002
let price = 30000

# 인자 순서를 실수로 바꿨지만 컴파일러는 아무 경고도 하지 않음!
transfer(price, userId, accountId)
```

위 코드는 `fromId`, `toId`, `amount`가 모두 `int`이기 때문에 아무 에러 없이 컴파일됩니다. 이런 실수를 막기 위해 Nim은 **`distinct` 타입**을 제공합니다.

### `distinct` 타입의 기본 정의

`type 새이름 = distinct 기존타입` 형태로 선언하면, 기존 타입과 **메모리 표현은 완전히 동일**하지만 컴파일러가 **전혀 다른 명목적 타입(nominal type)**으로 취급하는 타입이 만들어집니다.

```nim
type
  Meters = distinct float
  Feet = distinct float

proc toFeet(m: Meters): Feet =
  Feet(m.float * 3.28084)

proc toMeters(f: Feet): Meters =
  Meters(f.float / 3.28084)

let distance = Meters(10.0)
let height = Feet(6.0)

# let wrong = distance + height  # 컴파일 에러! Meters와 Feet는 다른 타입
# let alsoWrong = distance + 5.0 # 컴파일 에러! Meters와 float도 다른 타입
echo "10m = ", toFeet(distance).float, "ft"
```

런타임에는 단순한 `float`와 동일한 크기·속도로 동작하므로 **성능 오버헤드가 전혀 없습니다(zero-cost abstraction)**. 단지 컴파일 타임에 타입 안전성만 추가됩니다.

### 연산자가 자동으로 상속되지 않는 이유

`distinct` 타입은 기존 타입의 프로시저나 연산자(`+`, `-`, `==`, `$` 등)를 자동으로 상속하지 않습니다. 이는 의도된 설계입니다. 예를 들어 두 개의 `UserId`를 더하는 것(`userId1 + userId2`)은 의미가 없으며, 두 개의 `Celsius` 온도를 더하는 것도 대부분 버그입니다.

따라서 필요한 연산만 명시적으로 열어 두어야 합니다.

## 9.4 `borrow` 프래그마와 커스텀 연산자

매번 모든 연산자를 수동으로 래핑하기 번거로울 때는 **`{.borrow.}`** 프래그마를 사용합니다. 컴파일러가 기반 타입에 정의된 동일 시그니처의 프로시저를 `distinct` 타입으로 그대로 빌려옵니다.

```nim
type
  Krw = distinct int
  Usd = distinct int

proc `+`(a, b: Krw): Krw {.borrow.}
proc `-`(a, b: Krw): Krw {.borrow.}
proc `==`(a, b: Krw): bool {.borrow.}
proc `<`(a, b: Krw): bool {.borrow.}

proc `$`(x: Krw): string =
  $x.int & "원"

proc `$`(x: Usd): string =
  "$" & $x.int

let a = Krw(15000)
let b = Krw(8000)
echo "합계: ", a + b
echo "차액: ", a - b
echo "비교(a > b): ", b < a

# let bad = a + Usd(10)  # 컴파일 에러! Krw와 Usd는 섞을 수 없음
```

실행 결과는 다음과 같습니다.

```text
합계: 23000원
차액: 7000원
비교(a > b): true
```

`$`(문자열 변환)처럼 도메인에 맞는 출력 형식을 원할 때는 직접 구현하고, `+`, `-`, `==`, `<`처럼 의미가 명확한 연산만 `{.borrow.}`로 빌려오는 패턴이 매우 깔끔합니다.

### 실전 예제: 안전한 식별자(ID) 타입 설계

데이터베이스 모델이나 백엔드 서비스에서는 `UserId`, `OrderId`, `ProductId`를 `distinct int64`로 분리하면 인자 순서 바뀜 버그를 컴파일 타임에 100% 차단할 수 있습니다.

```nim
import std/[hashes, tables]

type
  UserId = distinct int64
  OrderId = distinct int64

proc `==`(a, b: UserId): bool {.borrow.}
proc `==`(a, b: OrderId): bool {.borrow.}
proc hash(id: UserId): Hash {.borrow.}
proc hash(id: OrderId): Hash {.borrow.}
proc `$`(id: UserId): string = "U#" & $id.int64
proc `$`(id: OrderId): string = "O#" & $id.int64

var orders = initTable[UserId, seq[OrderId]]()
let alice = UserId(101)
let bob = UserId(102)

orders[alice] = @[OrderId(9001), OrderId(9002)]
orders[bob] = @[OrderId(9003)]

# echo orders[OrderId(9001)]  # 컴파일 에러! Table의 키 타입은 UserId
for uid, oids in orders:
  echo uid, " -> ", oids
```

여기서 눈여겨볼 부분은 `hash`까지 `{.borrow.}`한 점입니다. `std/tables`의 `Table`은 키 타입에 대해 `==`와 `hash`를 요구하므로, 두 개만 빌려오면 `distinct` 타입을 딕셔너리 키로 즉시 사용할 수 있습니다.

### 스칼라 곱셈 같은 혼합 연산 정의

단위 타입에서는 "거리 + 거리 = 거리"뿐 아니라 "거리 * 스칼라 = 거리" 같은 혼합 연산도 직접 정의할 수 있습니다.

```nim
type
  Meters = distinct float
  Seconds = distinct float
  Speed = distinct float  # m/s

proc `+`(a, b: Meters): Meters {.borrow.}
proc `-`(a, b: Meters): Meters {.borrow.}
proc `*`(m: Meters, factor: float): Meters = Meters(m.float * factor)
proc `/`(d: Meters, t: Seconds): Speed = Speed(d.float / t.float)
proc `$`(s: Speed): string = $s.float & " m/s"

let dist = Meters(100.0)
let elapsed = Seconds(10.0)
let velocity = dist / elapsed
echo "평균 속도: ", velocity
echo "두 배 거리: ", (dist * 2.0).float, " m"
```

이렇게 `Meters / Seconds -> Speed` 관계를 타입 시그니처에 녹여 두면, 물리 공식이 잘못 작성되었을 때 실행하기 전에 컴파일러가 바로 잡아 줍니다.

### `{.borrow.}`와 타입 별칭(`type A = B`)의 차이

초보자가 자주 헷갈리는 부분이 일반 타입 별칭과 `distinct` 타입의 차이입니다.

| 구분 | 타입 별칭 (`type Id = int`) | `distinct` 타입 (`type Id = distinct int`) |
|------|-----------------------------|-------------------------------------------|
| 컴파일 타임 호환성 | `int`와 완전히 동일 (상호 대입 가능) | 서로 다른 타입 (명시적 변환 필요) |
| 연산자/프로시저 상속 | 자동으로 모두 사용 가능 | 기본 상속 없음 (`{.borrow.}` 또는 직접 정의) |
| 런타임 오버헤드 | 없음 | 없음 |
| 주요 용도 | 긴 타입명 축약, 가독성 개선 | 단위 혼동·ID 혼용 방지, API 안전성 강화 |

> **참고**: `converter`를 사용하면 `int`에서 `distinct` 타입으로의 **암묵적 변환**을 만들 수 있지만, 남발하면 애써 만든 `distinct` 타입의 안전성이 무너지고 코드의 흐름을 추적하기 어려워집니다. 가능하면 `Meters(10.0)`처럼 명시적 변환과 생성 프로시저를 사용하는 것이 권장됩니다.

## 9.5 케이스 오브젝트와 `distinct`의 조합

두 기능을 함께 쓰면 매우 표현력이 높고 안전한 도메인 모델을 만들 수 있습니다. 예를 들어 HTTP 요청 결과를 표현하는 타입을 설계해 보겠습니다.

```nim
type
  StatusCode = distinct int
  ResponseKind = enum
    rkOk
    rkClientError
    rkNetworkError

  ApiResponse = object
    case kind: ResponseKind
    of rkOk:
      body: string
    of rkClientError:
      status: StatusCode
      errorMsg: string
    of rkNetworkError:
      reason: string

proc `==`(a, b: StatusCode): bool {.borrow.}
proc `$`(s: StatusCode): string = "HTTP " & $s.int

proc summarize(res: ApiResponse): string =
  case res.kind
  of rkOk:
    "성공 (본문 길이: " & $res.body.len & ")"
  of rkClientError:
    "클라이언트 오류 [" & $res.status & "]: " & res.errorMsg
  of rkNetworkError:
    "네트워크 오류: " & res.reason

let responses = [
  ApiResponse(kind: rkOk, body: "{\"ok\": true}"),
  ApiResponse(kind: rkClientError, status: StatusCode(404), errorMsg: "Not Found"),
  ApiResponse(kind: rkNetworkError, reason: "timeout")
]

for r in responses:
  echo summarize(r)
```

실행 결과는 다음과 같습니다.

```text
성공 (본문 길이: 12)
클라이언트 오류 [HTTP 404]: Not Found
네트워크 오류: timeout
```

이처럼 **불가능한 상태는 표현할 수 없게 만드는 것(make illegal states unrepresentable)**이 케이스 오브젝트와 `distinct` 타입을 함께 쓰는 핵심 목표입니다.

## 요약

- **케이스 오브젝트(Variant Object)**는 `case 판별자: 타입` 블록을 통해 판별자 값에 따라 내부 필드가 달라지는 타입으로, 합 타입(Tagged Union)을 안전하게 표현합니다.
- 모든 `of` 분기에서 필드 이름은 고유해야 하며, `case` 문으로 분기할 때는 `else:` 대신 모든 `enum` 값을 나열해야 컴파일 타임 누락 검사의 혜택을 받습니다.
- 잘못된 분기의 필드에 접근하면 `FieldDefect` 예외가 발생하며, 상태가 바뀔 때는 판별자만 수정하기보다 객체 전체를 새로 생성해 대입하는 것이 안전합니다.
- **`distinct` 타입**은 런타임 비용 없이 컴파일 타임에 기존 타입과 완전히 구별되는 새 타입을 만들어 단위 혼동이나 ID 혼용 같은 버그를 원천 차단합니다.
- `{.borrow.}` 프래그마로 필요한 연산자만 선택적으로 빌려오고, `$` 같은 출력 함수나 혼합 연산(`Meters / Seconds -> Speed`)은 직접 정의합니다.

## 연습문제

1. `PaymentMethod` 케이스 오브젝트를 설계하세요. 판별자는 `pmCash`, `pmCard`, `pmBank`이며, 현금은 추가 필드가 없고, 카드는 `cardLast4: string`과 `installment: int`, 계좌이체는 `bankName: string`과 `accountNumber: string`을 갖습니다. 결제 수단별 안내 문자열을 반환하는 `describe(p: PaymentMethod): string` 프로시저도 작성하세요.
2. 9.2절의 `Expr` AST 예제에 나눗셈(`ekDiv`) 변형을 추가하고, 분모가 `0.0`일 때 `ValueError` 예외를 발생시키도록 `eval`을 확장하세요.
3. 섭씨(`Celsius`)와 화씨(`Fahrenheit`)를 각각 `distinct float`로 정의하고, 상호 변환 프로시저 `toFahrenheit`, `toCelsius`, 그리고 같은 단위끼리의 `+`, `-`, `<`, `==` 연산(`{.borrow.}`) 및 단위 기호가 포함된 `$` 프로시저를 구현하세요.
4. `Email = distinct string` 타입을 만들고, 문자열 안에 `'@'`와 `'.'`가 포함되어 있는지 검사하는 생성자 `initEmail(s: string): Email`(검증 실패 시 `ValueError` 발생)을 작성하세요.
5. `type UserId = int`와 `type UserId = distinct int`의 차이를 컴파일 타임 안전성, 연산자 상속, 런타임 성능 세 가지 관점에서 비교 설명하세요.

---

📖 [◀ 이전: 8장. object, 튜플과 열거형(enum)](ch08-object튜플과enum.md) | [목차](00-목차.md) | [다음: 10장. 참조(ref), 포인터(ptr)와 ORC 메모리 관리 ▶](ch10-참조포인터와ORC.md)
