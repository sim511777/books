# 17장. Java 상호운용, sbt 프로젝트와 테스트

📖 [◀ 이전: 16장. Future와 비동기 동시성 프로그래밍](ch16-Future와동시성.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 함수형 데이터 파이프라인 CLI ▶](ch18-실전프로젝트데이터파이프라인.md)

---

Scala의 가장 큰 실무적 강점 중 하나는 JVM 생태계와의 매끄러운 상호운용성입니다. 수십 년간 축적된 Java 표준 라이브러리와 오픈소스(Jackson, SLF4J, JDBC, Netty, Apache Spark 등)를 그대로 가져다 쓸 수 있으며, 반대로 Scala로 작성한 라이브러리를 Java 프로젝트에서 호출할 수도 있습니다.

이 장에서는 Scala 3에서 Java API를 안전하고 자연스럽게 사용하는 방법, 실무 표준 빌드 도구인 **sbt** 프로젝트의 구조와 핵심 설정, 그리고 **MUnit**과 **ScalaTest**를 활용한 단위 테스트 작성법을 차례대로 살펴봅니다.

## 17.1 Scala에서 Java 라이브러리 사용하기

Scala는 Java 바이트코드로 컴파일되므로 Java 클래스나 정적 메서드를 별도의 어댑터 없이 바로 임포트해 호출할 수 있습니다.

```scala
import java.time.{LocalDate, ZoneId}
import java.nio.file.{Files, Path}
import java.util.UUID

@main def javaStdlibDemo(): Unit =
  val today = LocalDate.now(ZoneId.of("Asia/Seoul"))
  val id = UUID.randomUUID()
  val tempPath = Path.of("sample.txt")

  println(s"오늘 날짜: $today")
  println(s"생성된 UUID: $id")
  println(s"파일 존재 여부: ${Files.exists(tempPath)}")
```

Scala는 `new` 키워드 없이도 Java 클래스의 인스턴스를 만들 수 있습니다(Scala 3의 Creator Applications 기능). 예를 들어 `val list = java.util.ArrayList[String]()`처럼 작성할 수 있습니다.

### null 안전성: Option으로 감싸기

Java 메서드는 값이 없을 때 `null`을 반환하는 경우가 많습니다. Scala 코드 내부로 `null`이 흘러 들어오면 `NullPointerException` 위험이 커지므로, 경계에서 즉시 `Option(...)`으로 감싸는 습관이 중요합니다.

```scala
import java.util.HashMap

@main def nullSafetyDemo(): Unit =
  val javaMap = HashMap[String, String]()
  javaMap.put("host", "localhost")

  val host: Option[String] = Option(javaMap.get("host"))
  val port: Option[String] = Option(javaMap.get("port"))

  println(s"host = ${host.getOrElse("미지정")}") // host = localhost
  println(s"port = ${port.getOrElse("8080")}")   // port = 8080
```

`Option(value)`는 `value`가 `null`이면 `None`을, 아니면 `Some(value)`를 반환합니다. (`Some(null)`은 `null`을 그대로 담으므로 절대 쓰지 마세요.)

### 컬렉션 상호 변환: CollectionConverters

Java의 `java.util.List`, `java.util.Map`과 Scala의 불변/가변 컬렉션은 서로 다른 타입 계층을 가집니다. `scala.jdk.CollectionConverters.*`를 임포트하면 `.asScala`와 `.asJava` 확장 메서드로 손쉽게 변환할 수 있습니다.

```scala
import scala.jdk.CollectionConverters.*
import java.util.{ArrayList as JArrayList, List as JList}

def normalizeTags(raw: JList[String]): List[String] =
  raw.asScala
    .toList
    .map(_.trim.toLowerCase)
    .filter(_.nonEmpty)
    .distinct

@main def collectionConverterDemo(): Unit =
  val jList: JList[String] = JArrayList[String]()
  jList.add("Scala ")
  jList.add("JVM")
  jList.add("scala")
  jList.add("  ")

  val scalaTags: List[String] = normalizeTags(jList)
  println(scalaTags) // List(scala, jvm)

  val backToJava: JList[String] = scalaTags.asJava
  println(backToJava.size()) // 2
```

> **참고**: Scala 3에서는 `import scala.jdk.CollectionConverters.*`를 사용합니다. 구버전 Scala 2의 `scala.collection.JavaConverters._`는 더 이상 권장되지 않습니다.

### Optional과 Future 상호 변환

Java 8의 `java.util.Optional`과 `java.util.concurrent.CompletableFuture`도 `scala.jdk` 패키지로 깔끔하게 변환됩니다.

```scala
import java.util.Optional
import java.util.concurrent.CompletableFuture
import scala.concurrent.Future
import scala.jdk.OptionConverters.*
import scala.jdk.FutureConverters.*

val jOpt: Optional[String] = Optional.of("hello")
val sOpt: Option[String] = jOpt.toScala
val backOpt: Optional[String] = sOpt.toJava

val jFuture: CompletableFuture[Int] = CompletableFuture.completedFuture(42)
val sFuture: Future[Int] = jFuture.asScala
```

### checked exception 처리

Java에는 컴파일 타임에 `try-catch`를 강제하는 체크 예외(`IOException` 등)가 있지만, Scala에는 체크 예외가 없습니다. 따라서 Java 메서드가 던지는 예외는 별도 `throws` 선언 없이도 호출할 수 있습니다. 다만 안전하게 다루려면 `Try`나 `Either`로 감싸 실패 가능성을 타입으로 드러내는 편이 좋습니다.

```scala
import java.nio.file.{Files, Path}
import scala.util.Try

def readTextSafe(path: Path): Either[String, String] =
  Try(Files.readString(path)).toEither.left.map(ex => s"파일 읽기 실패: ${ex.getMessage}")
```

## 17.2 Java에서 Scala 코드 호출하기

반대로 Java 코드에서 Scala 클래스를 호출해야 할 때도 있습니다. 이때 알아두면 유용한 몇 가지 어노테이션과 규칙이 있습니다.

| Scala 기능 | Java에서의 모습 | 유용한 어노테이션 |
| --- | --- | --- |
| `object` 메서드 | `MyObj$.MODULE$.hello()` | 정적 메서드처럼 노출하려면 `object`의 멤버는 기본 정적 포워더 생성 |
| `case class` 필드 | `user.name()` | JavaBeans `getName()`이 필요하면 `@BeanProperty` |
| 기본 파라미터 | Java에서는 기본값 문법 미지원 | 필요 시 오버로드 메서드를 직접 제공 |
| 체크 예외 연동 | Java에서 `catch (IOException e)` 불가 | `@throws[IOException]` 명시 |
| 가변 인자(`String*`) | `Seq<String>`으로 보임 | `@varargs` 추가 시 `String...` 오버로드 생성 |

```scala
import java.io.IOException
import scala.annotation.varargs
import scala.beans.BeanProperty

class Greeter(@BeanProperty val prefix: String):
  @varargs
  def greetAll(names: String*): String =
    names.map(n => s"$prefix, $n").mkString(" / ")

  @throws[IOException]
  def validate(name: String): Unit =
    if name.isBlank then throw new IOException("이름이 비어 있습니다")
```

## 17.3 sbt 프로젝트 구조와 build.sbt

단일 파일 실험에는 `scala-cli`가 빠르고 편리하지만, 여러 모듈과 의존성, 테스트 스위트, 배포 패키징이 있는 실무 프로젝트는 주로 **sbt(Scala Build Tool)** 로 관리합니다.

표준 sbt 프로젝트 디렉터리 구조는 다음과 같습니다.

```text
my-scala-app/
├── build.sbt                  # 프로젝트 설정 및 의존성
├── project/
│   ├── build.properties       # sbt 버전 고정
│   └── plugins.sbt            # 플러그인 (예: sbt-assembly, sbt-scalafmt)
└── src/
    ├── main/
    │   ├── scala/             # 프로덕션 소스 코드
    │   └── resources/         # 설정 파일, 리소스
    └── test/
        ├── scala/             # 단위·통합 테스트 코드
        └── resources/         # 테스트용 픽스처
```

### 실용적인 build.sbt 예제

```scala
ThisBuild / version      := "0.1.0"
ThisBuild / scalaVersion := "3.3.4"

lazy val root = (project in file("."))
  .settings(
    name := "my-scala-app",
    scalacOptions ++= Seq(
      "-deprecation",
      "-feature",
      "-unchecked",
      "-Xfatal-warnings"
    ),
    libraryDependencies ++= Seq(
      "org.scalameta" %% "munit" % "1.0.0" % Test
    )
  )
```

여기서 `%%` 연산자에 주목하세요. `"org.scalameta" %% "munit"`은 현재 `scalaVersion`에 맞는 아티팩트(예: `munit_3`)를 자동으로 선택합니다. 반면 Java 라이브러리를 추가할 때는 `%` 하나만 사용합니다(예: `"org.slf4j" % "slf4j-api" % "2.0.16"`).

`project/build.properties`에는 팀원 모두가 같은 sbt 버전을 쓰도록 버전을 명시합니다.

```properties
sbt.version=1.10.4
```

### 자주 쓰는 sbt 명령어

터미널에서 `sbt`를 실행해 대화형 셸에 들어가면 매번 JVM을 새로 띄우지 않아 훨씬 빠릅니다.

| 명령어 | 설명 |
| --- | --- |
| `compile` | `src/main/scala` 컴파일 |
| `test` | 모든 테스트 실행 |
| `testOnly *PriceSpec` | 특정 테스트 클래스만 실행 |
| `~test` | 파일 저장 시마다 자동으로 변경분 컴파일 및 테스트 |
| `run` | `@main` 진입점 실행 |
| `console` | 프로젝트 클래스패스가 로드된 Scala REPL 실행 |
| `clean` | 빌드 산출물(`target/`) 삭제 |
| `reload` | `build.sbt` 변경 후 설정 다시 읽기 |

## 17.4 단위 테스트 작성하기: MUnit과 ScalaTest

Scala 3 생태계에서 가장 인기 있는 테스트 프레임워크는 간결하고 빠른 **MUnit**과, 다양한 테스트 스타일을 지원하는 **ScalaTest**입니다.

### MUnit 예제

MUnit은 `FunSuite`를 상속해 `test("이름") { ... }` 블록 안에 단언문(`assertEquals`, `assert`, `intercept`)을 작성합니다. 실패했을 때 기대값과 실제값의 차이를 보기 좋게 출력해 줍니다.

먼저 테스트 대상 코드(`src/main/scala/pricing/Discount.scala`)를 작성합니다.

```scala
package pricing

object Discount:
  def finalPrice(price: Int, rate: Double): Either[String, Int] =
    if price < 0 then Left("가격은 0 이상이어야 합니다")
    else if rate < 0.0 || rate > 1.0 then Left("할인율은 0.0~1.0 사이여야 합니다")
    else Right((price * (1.0 - rate)).toInt)
```

이제 테스트 코드(`src/test/scala/pricing/DiscountSuite.scala`)를 작성합니다.

```scala
package pricing

class DiscountSuite extends munit.FunSuite:
  test("정상 할인율 적용"):
    val result = Discount.finalPrice(10_000, 0.2)
    assertEquals(result, Right(8_000))

  test("할인율 0%이면 원래 가격 유지"):
    assertEquals(Discount.finalPrice(5_000, 0.0), Right(5_000))

  test("음수 가격은 Left 반환"):
    val result = Discount.finalPrice(-100, 0.1)
    assert(result.isLeft)

  test("범위를 벗어난 할인율은 Left 반환"):
    assertEquals(
      Discount.finalPrice(10_000, 1.5),
      Left("할인율은 0.0~1.0 사이여야 합니다")
    )
```

MUnit에서 `Future`를 테스트할 때는 블록이 `Future[Any]`를 반환하기만 하면 자동으로 완료를 기다려 줍니다. 별도의 `Await.result`가 필요 없어 깔끔합니다.

```scala
import scala.concurrent.{ExecutionContext, Future}

class AsyncSuite extends munit.FunSuite:
  given ExecutionContext = ExecutionContext.global

  test("비동기 계산 검증"):
    val f: Future[Int] = Future(21 * 2)
    f.map(result => assertEquals(result, 42))
```

### ScalaTest(AnyFunSuite) 간략 비교

ScalaTest는 `AnyFunSuite`, `AnyFlatSpec`, `AnyWordSpec` 등 여러 문체를 제공합니다. 의존성을 `"org.scalatest" %% "scalatest" % "3.2.19" % Test`로 추가한 뒤 아래와 같이 쓸 수 있습니다.

```scala
import org.scalatest.funsuite.AnyFunSuite
import pricing.Discount

class DiscountSpec extends AnyFunSuite:
  test("20% 할인이 올바르게 계산된다"):
    assert(Discount.finalPrice(10_000, 0.2) == Right(8_000))
```

## 17.5 코드 품질 도구: scalafmt와 실행 가능 JAR

팀 프로젝트에서는 코드 스타일을 자동으로 맞추기 위해 **scalafmt**를 자주 사용합니다. 프로젝트 루트에 `.scalafmt.conf` 파일을 두고 Scala 3 버전을 지정하면 됩니다.

```hocon
version = "3.8.3"
runner.dialect = scala3
maxColumn = 100
```

그리고 `project/plugins.sbt`에 `addSbtPlugin("org.scalameta" % "sbt-scalafmt" % "2.5.2")`를 추가하면 `sbt scalafmtAll`로 전체 코드의 들여쓰기와 줄바꿈을 일관되게 정리할 수 있습니다.

배포 시점에 모든 의존성을 하나의 JAR 파일로 묶고 싶다면 `sbt-assembly` 플러그인을 추가해 `sbt assembly` 명령으로 fat JAR을 생성합니다. 생성된 JAR은 JVM만 설치된 환경 어디에서나 `java -jar my-scala-app.jar`로 실행할 수 있습니다.

## 요약

- Scala에서는 Java 클래스를 직접 호출할 수 있으며, `null`을 반환할 수 있는 Java API는 경계에서 `Option(...)`으로 감싸 안전하게 다룹니다.
- 컬렉션 변환은 `import scala.jdk.CollectionConverters.*`의 `.asScala`/`.asJava`를 사용합니다.
- Java에서 호출될 Scala 코드는 필요에 따라 `@BeanProperty`, `@varargs`, `@throws` 어노테이션을 활용합니다.
- sbt 프로젝트는 `build.sbt`와 표준 디렉터리 구조(`src/main/scala`, `src/test/scala`)를 따르며, Scala 라이브러리는 `%%`, Java 라이브러리는 `%`로 의존성을 선언합니다.
- MUnit과 ScalaTest로 단위 테스트와 비동기 `Future` 테스트를 간결하게 작성할 수 있으며, `sbt ~test`로 빠른 피드백 루프를 만들 수 있습니다.

## 연습문제

1. **Java 컬렉션 정규화**: `java.util.List[String]`을 받아 앞뒤 공백을 제거하고, 중복을 없앤 뒤, 알파벳순으로 정렬된 `java.util.List[String]`을 반환하는 함수를 작성하세요. `CollectionConverters`를 활용하세요.
2. **안전한 환경 변수 읽기**: `System.getenv(key)`는 키가 없으면 `null`을 반환합니다. 이를 이용해 `getEnvInt(key: String): Either[String, Int]` 함수를 작성하세요. 키가 없을 때와 정수로 파싱되지 않을 때 각각 명확한 오류 메시지를 `Left`로 반환해야 합니다.
3. **sbt 프로젝트 구성**: `build.sbt`에 Scala 3 버전, 컴파일 경고 옵션(`-deprecation`, `-feature`), MUnit 테스트 의존성을 설정하고, `sbt test`로 간단한 산술 모듈을 검증하는 프로젝트를 만들어 보세요.
4. **MUnit 테스트 확장**: 본문의 `Discount.finalPrice`에 "최대 할인 금액 상한(예: 5,000원)" 규칙을 추가하고, 경계값 테스트를 포함한 MUnit 테스트 3개를 추가로 작성하세요.
5. **Java 호환 API 설계**: Java 코드에서 `Person`의 `getName()`, 가변 인자 `addTags("a", "b")`, 그리고 `IOException`을 잡는 `save()` 메서드를 자연스럽게 호출할 수 있도록 Scala 클래스를 설계해 보세요.

---

📖 [◀ 이전: 16장. Future와 비동기 동시성 프로그래밍](ch16-Future와동시성.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 함수형 데이터 파이프라인 CLI ▶](ch18-실전프로젝트데이터파이프라인.md)
