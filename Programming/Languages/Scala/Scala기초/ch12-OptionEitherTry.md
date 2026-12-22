# 12장. Option, Either와 Try로 안전한 에러 처리

📖 [◀ 이전: 11장. 패턴 매칭 완전 정복](ch11-패턴매칭완전정복.md) | [목차](00-목차.md) | [다음: 13장. 제네릭과 변성(+T, -T) ▶](ch13-제네릭과변성.md)

---

전통적인 JVM 언어에서 메서드의 반환 시그니처만 봐서는 "이 함수가 `null`을 돌려줄 수도 있는지", "런타임 예외를 던질 수도 있는지" 알 수 없는 경우가 많습니다. 문서가 오래되거나 개발자가 검사를 빠뜨리면, 프로그램은 프로덕션에서 `NullPointerException`이나 예상치 못한 예외로 조용히 무너집니다.

Scala는 **"값이 없을 수 있음"**과 **"실패할 수 있음"**을 **타입 시스템 안에 명시**하는 함수형 에러 처리 방식을 권장합니다. 이 장의 세 주인공인 `Option`, `Either`, `Try`를 익히면, 에러 경로가 컴파일러의 보호 아래 놓이며 `map`, `flatMap`, `for`-comprehension으로 놀라울 만큼 깔끔하게 조합할 수 있습니다.

## 1. 세 가지 타입 한눈에 비교하기

| 타입 | 표현하는 상황 | 케이스 | 주된 용도 |
|---|---|---|---|
| `Option[A]` | 값이 **있거나 없음** | `Some(value)` / `None` | 조회 실패(맵 키, 리스트 검색), 선택적 필드 |
| `Either[E, A]` | **도메인 에러 `E`** 또는 성공 `A` | `Left(error)` / `Right(value)` | 입력 검증, 비즈니스 규칙 오류, 에러 원인 전달 |
| `Try[A]` | **예외(`Throwable`)** 또는 성공 `A` | `Success(value)` / `Failure(ex)` | 예외를 던지는 Java/IO/파싱 라이브러리 감싸기 |

간단한 선택 기준은 이렇습니다.

- "왜 없는지" 설명이 필요 없다면 → **`Option[A]`**
- 호출자에게 **구체적인 에러 사유나 도메인 에러 ADT**를 알려 줘야 한다면 → **`Either[E, A]`**
- 제어하기 어려운 **Java API나 예외 던지는 함수**를 안전하게 감싸야 한다면 → **`Try[A]`**

## 2. `Option[A]`: `null` 없는 세상

`Option[A]`는 최대 1개의 원소를 가진 컨테이너라고 생각하면 이해하기 쉽습니다.

### 안전하게 생성하기

```scala
val present: Option[Int] = Some(42)
val absent: Option[Int] = None

// Java 등에서 온 nullable 값은 반드시 Option(...) 팩토리로 감싸기
val fromNull: Option[String] = Option(null)     // None
val fromText: Option[String] = Option("hello")  // Some("hello")

@main def runOptionCreate(): Unit =
  println(s"$present, $absent, $fromNull, $fromText")
```

실행 결과:

```text
Some(42), None, None, Some(hello)
```

> **주의**: `Some(null)`은 `None`이 아니라 **내부에 `null`이 들어 있는 `Some`**을 만듭니다. 외부(특히 Java)에서 넘어온 값은 항상 `Option(value)`로 감싸세요.

### `Option` 다루기: `.get` 대신 조합 메서드 쓰기

`opt.get`은 `None`일 때 `NoSuchElementException`을 던집니다. 실무에서는 `.get`을 쓰지 않고 다음 메서드나 패턴 매칭을 사용합니다.

```scala
def findUserEmail(id: Int): Option[String] =
  Map(1 -> "minsu@example.com", 2 -> "jimin@example.com").get(id)

@main def runOptionOps(): Unit =
  val email1 = findUserEmail(1)
  val email9 = findUserEmail(9)

  // map: Some일 때만 변환
  println(email1.map(_.toUpperCase)) // Some(MINSU@EXAMPLE.COM)
  println(email9.map(_.toUpperCase)) // None

  // getOrElse: None일 때 기본값 제공
  println(email9.getOrElse("noreply@example.com"))

  // orElse: 첫 Option이 None이면 대체 Option 사용
  println(email9.orElse(findUserEmail(2))) // Some(jimin@example.com)

  // fold: None과 Some 모두 처리해 하나의 결과 타입으로 수렴
  val message = email1.fold("이메일 없음")(addr => s"발송 대상: $addr")
  println(message)

  // filter: 조건을 만족할 때만 Some 유지
  println(email1.filter(_.endsWith("@example.com")))
```

실행 결과:

```text
Some(MINSU@EXAMPLE.COM)
None
noreply@example.com
Some(jimin@example.com)
발송 대상: minsu@example.com
Some(minsu@example.com)
```

### `for`-comprehension으로 여러 `Option` 연결하기

중첩된 `if (a != null && b != null && c != null)` 코드는 Scala에서 `for`-comprehension 한 블록으로 깔끔하게 정리됩니다. 중간에 하나라도 `None`이 나오면 즉시 단락(short-circuit)되어 전체 결과가 `None`이 됩니다.

```scala
case class User(id: Int, name: String, companyId: Option[Int])
case class Company(id: Int, name: String, website: Option[String])

val users = Map(
  1 -> User(1, "민수", Some(10)),
  2 -> User(2, "서준", None)
)
val companies = Map(
  10 -> Company(10, "스칼라랩", Some("https://scalalab.example"))
)

def findCompanyWebsite(userId: Int): Option[String] =
  for
    user    <- users.get(userId)
    compId  <- user.companyId
    company <- companies.get(compId)
    site    <- company.website
  yield site

@main def runOptionFor(): Unit =
  println(findCompanyWebsite(1)) // Some(https://scalalab.example)
  println(findCompanyWebsite(2)) // None
  println(findCompanyWebsite(9)) // None
```

실행 결과:

```text
Some(https://scalalab.example)
None
None
```

## 3. `Either[E, A]`: 에러 원인까지 타입으로 전달하기

`Option`은 편리하지만 `None`만으로는 **"왜 실패했는지"** 호출자가 알 수 없습니다. **`Either[E, A]`**는 관례적으로 **`Left`에 실패(에러)**, **`Right`에 성공(결과)**을 담습니다. (영어 단어 "right"가 "오른쪽"이자 "올바름"이라는 뜻임을 기억하면 쉽습니다.)

Scala 3의 `Either`는 **오른쪽 편향(right-biased)**이므로 `map`, `flatMap`, `for`-comprehension이 모두 `Right` 값을 기준으로 동작하고, `Left`를 만나면 변환을 건너뛴 채 그대로 전달합니다.

### 도메인 에러 ADT와 `Either` 결합

실무에서는 에러 타입 `E`에 단순 `String`보다 10장에서 배운 **`enum` ADT**를 사용하는 것이 훨씬 안전합니다.

```scala
enum RegistrationError:
  case EmptyName
  case InvalidEmail(raw: String)
  case UnderAge(age: Int)

case class ValidUser(name: String, email: String, age: Int)

def validateName(name: String): Either[RegistrationError, String] =
  val trimmed = name.trim
  if trimmed.nonEmpty then Right(trimmed)
  else Left(RegistrationError.EmptyName)

def validateEmail(email: String): Either[RegistrationError, String] =
  val trimmed = email.trim
  if trimmed.contains("@") && trimmed.contains(".") then Right(trimmed)
  else Left(RegistrationError.InvalidEmail(email))

def validateAge(age: Int): Either[RegistrationError, Int] =
  if age >= 14 then Right(age)
  else Left(RegistrationError.UnderAge(age))

def registerUser(name: String, email: String, age: Int): Either[RegistrationError, ValidUser] =
  for
    n <- validateName(name)
    e <- validateEmail(email)
    a <- validateAge(age)
  yield ValidUser(n, e, a)

@main def runEither(): Unit =
  val r1 = registerUser("지민", "jimin@example.com", 25)
  val r2 = registerUser("민수", "bad-email", 12)

  println(r1)
  println(r2)

  // 에러 타입이 enum이므로 완전성 검사와 함께 사용자 메시지 변환
  val msg = r2.fold(
    err => err match
      case RegistrationError.EmptyName       => "이름을 입력해 주세요."
      case RegistrationError.InvalidEmail(s) => s"잘못된 이메일입니다: $s"
      case RegistrationError.UnderAge(a)     => s"14세 이상만 가입할 수 있습니다 (현재: ${a}세)."
    ,
    user => s"가입 완료: ${user.name}"
  )
  println(msg)
```

실행 결과:

```text
Right(ValidUser(지민,jimin@example.com,25))
Left(InvalidEmail(bad-email))
잘못된 이메일입니다: bad-email
```

### `Either`는 첫 실패에서 멈춘다 (Fail-Fast)

위 `r2`의 결과를 보면 이메일 오류와 나이 오류가 둘 다 있었지만, `for`-comprehension은 `flatMap` 기반이므로 **첫 번째 `Left`(`InvalidEmail`)에서 즉시 중단**되었습니다. 회원가입 폼처럼 "모든 필드의 오류를 한꺼번에 모아서 보여 주고 싶을 때"는 직접 오류 리스트를 누적하거나 Cats 같은 라이브러리의 `Validated` 타입을 사용합니다.

## 4. `Try[A]`: 예외를 안전하게 값으로 감싸기

표준 라이브러리나 Java API는 여전히 예외를 던집니다(`"abc".toInt`, 파일 읽기, JSON 파싱 등). **`scala.util.Try`**는 이러한 코드를 실행해 예외가 발생하면 프로그램이 뻗는 대신 `Failure(exception)` 값으로 잡아 줍니다.

```scala
import scala.util.{Try, Success, Failure}

def parseInt(raw: String): Try[Int] =
  Try(raw.trim.toInt)

@main def runTry(): Unit =
  println(parseInt("123"))   // Success(123)
  println(parseInt("abc"))   // Failure(java.lang.NumberFormatException: ...)

  // recover: 특정 예외를 복구해 Success로 바꿈
  val safeNum = parseInt("oops").recover:
    case _: NumberFormatException => 0
  println(safeNum) // Success(0)

  // Option / Either로 손쉽게 변환
  println(parseInt("42").toOption)   // Some(42)
  println(parseInt("oops").toOption) // None
  println(parseInt("oops").toEither) // Left(java.lang.NumberFormatException: ...)
```

실행 결과:

```text
Success(123)
Failure(java.lang.NumberFormatException: For input string: "abc")
Success(0)
Some(42)
None
Left(java.lang.NumberFormatException: For input string: "oops")
```

> **참고**: `Try`는 `OutOfMemoryError` 같은 치명적 오류(`Fatal`)는 잡지 않고 그대로 전파하며, 복구 가능한 일반 예외(`NonFatal`)만 `Failure`로 감쌉니다.

### 리소스 관리와 `scala.util.Using`

파일이나 DB 커넥션처럼 사용 후 반드시 닫아야(`close()`) 하는 리소스는 Java의 `try-with-resources`에 해당하는 **`Using`**을 사용하면 안전하고 간결하게 `Try`로 감쌀 수 있습니다.

```scala
import scala.io.Source
import scala.util.Using

def readFirstLine(path: String): Try[String] =
  Using(Source.fromFile(path)): source =>
    source.getLines().nextOption().getOrElse("")
```

블록 실행 중 예외가 발생하더라도 `source.close()`가 반드시 호출되며, 반환값은 `Try[String]`입니다.

## 5. `Option` · `Try` · `Either` 변환 치트시트

실전 파이프라인에서는 이 세 타입을 서로 변환해 **하나의 일관된 타입(보통 `Either[AppError, A]`)**으로 맞춰 `for`-comprehension으로 연결합니다.

| 변환 | 코드 |
|---|---|
| `Option[A]` → `Either[E, A]` | `opt.toRight(error)` |
| `Either[E, A]` → `Option[A]` | `either.toOption` |
| `Try[A]` → `Option[A]` | `t.toOption` |
| `Try[A]` → `Either[Throwable, A]` | `t.toEither` |
| `Try[A]` → `Either[E, A]` | `t.toEither.left.map(ex => toAppError(ex))` |
| `Either[Throwable, A]` → `Try[A]` | `either.toTry` |

실전 예제로 환경 설정 맵에서 서버 포트를 읽고 검증하는 함수를 작성해 보겠습니다.

```scala
import scala.util.Try

enum ConfigError:
  case MissingKey(key: String)
  case NotANumber(key: String, raw: String)
  case InvalidPort(port: Int)

def readPort(config: Map[String, String], key: String): Either[ConfigError, Int] =
  for
    raw  <- config.get(key).toRight(ConfigError.MissingKey(key))
    num  <- Try(raw.trim.toInt).toEither.left.map(_ => ConfigError.NotANumber(key, raw))
    port <- Either.cond(num >= 1 && num <= 65535, num, ConfigError.InvalidPort(num))
  yield port

@main def runConfigPipeline(): Unit =
  println(readPort(Map("PORT" -> "8080"), "PORT"))
  println(readPort(Map(), "PORT"))
  println(readPort(Map("PORT" -> "abc"), "PORT"))
  println(readPort(Map("PORT" -> "99999"), "PORT"))
```

실행 결과:

```text
Right(8080)
Left(MissingKey(PORT))
Left(NotANumber(PORT,abc))
Left(InvalidPort(99999))
```

`Option`(`config.get`), `Try`(`toInt`), 조건 검증(`Either.cond`)이 모두 `Either[ConfigError, Int]`라는 하나의 타입으로 수렴하면서, 예외가 단 한 줄도 새어 나오지 않는 매우 선명한 파이프라인이 완성되었습니다.

## 6. 에러 처리 안티패턴 피하기

1. **`.get` 습관적으로 쓰지 않기**: `Option.get`, `Try.get`, `Either.toOption.get`은 안전장치를 스스로 부수는 행위입니다. `getOrElse`, `fold`, 패턴 매칭, `map`/`flatMap`을 쓰세요.
2. **예외 삼키지 않기**: `try ... catch { case _ => None }`처럼 모든 예외를 무작정 삼키면 버그의 원인을 영원히 찾기 어렵습니다. 필요한 예외만 좁게 잡거나 `Either`/`Try`로 원인을 보존하세요.
3. **도메인 로직 내부에서 `throw` 남발하지 않기**: 실패가 예상되는 정상 비즈니스 흐름(예: 잔액 부족, 잘못된 입력, 사용자 없음)에는 예외 대신 `Option`이나 `Either`를 반환하세요. 예외는 정말로 복구 불가능한 프로그래밍 버그나 시스템 장애에 남겨 두는 것이 좋습니다.
4. **`for`-comprehension에서 에러 타입 통일하기**: 서로 다른 `Either[ErrA, Int]`와 `Either[ErrB, String]`을 한 `for` 블록에 섞으면 공통 상위 타입으로 넓어져 타입 정보가 흐려집니다. `left.map`으로 하나의 도메인 에러 `enum`으로 맞춰 주세요.

## 요약

- Scala는 `null`과 숨겨진 예외 대신 `Option`, `Either`, `Try`로 부재와 실패를 타입 시스템에 명시합니다.
- `Option[A]`는 값이 있거나(`Some`) 없음을(`None`) 나타내며, `Option(nullable)`로 `null`을 안전하게 감쌀 수 있습니다.
- `Either[E, A]`는 오른쪽 편향(right-biased)이며, `Left`에 도메인 에러 ADT를 담아 실패 원인을 타입 안전하게 전달합니다.
- `Try[A]`는 예외를 던지는 Java/IO 코드를 `Success`/`Failure`로 감싸며, `Using`으로 리소스 해제까지 안전하게 처리할 수 있습니다.
- `toRight`, `toEither`, `left.map`, `Either.cond`로 서로 다른 타입을 하나의 `Either[AppError, A]` 파이프라인으로 깔끔하게 통합할 수 있습니다.

## 연습문제

1. `Map[String, String]`에서 `"host"`와 `"port"`를 조회해 `"http://host:port"` 문자열을 만드는 함수를 `Option`과 `for`-comprehension으로 작성해 보세요. (둘 중 하나라도 없으면 `None` 반환)
2. 두 `Int`를 받아 나눗셈 결과를 `Either[String, Int]`로 반환하는 `safeDivide(a: Int, b: Int)` 함수를 작성하고, 이를 이용해 `a / b / c`를 연속으로 계산하는 함수를 작성해 보세요.
3. `String`을 `Double`로 파싱해 0 이상인지 검사하고 제곱근(`math.sqrt`)을 구하는 `safeSqrt(raw: String): Either[String, Double]` 함수를 `Try`와 `Either` 조합으로 구현해 보세요.
4. `enum ParseError`를 직접 정의(`EmptyInput`, `InvalidFormat`, `OutOfRange`)하고, `"이름,나이"` CSV 한 줄을 파싱해 `Either[ParseError, Person]`을 반환하는 함수를 작성해 보세요.
5. `List[String]`(예: `List("10", "x", "20", "30", "bad")`)에서 정수로 변환 가능한 값만 골라 합계를 구하는 코드를 `Try`와 `flatMap`(또는 `collect`)으로 작성해 보세요.

---

📖 [◀ 이전: 11장. 패턴 매칭 완전 정복](ch11-패턴매칭완전정복.md) | [목차](00-목차.md) | [다음: 13장. 제네릭과 변성(+T, -T) ▶](ch13-제네릭과변성.md)
