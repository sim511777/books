# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 함수형 데이터 파이프라인 CLI](ch18-실전프로젝트데이터파이프라인.md) | [목차](00-목차.md)

---

이 부록은 Scala 3 코드를 작성하거나 읽을 때 빠르게 찾아볼 수 있는 핵심 참고 모음입니다. **Scala 3 문법 치트시트**, **Scala 2에서 Scala 3로의 주요 변화**, **Java와 Scala의 비교**, 그리고 더 깊이 공부하기 위한 **공식 문서·책·생태계 자료**를 정리했습니다.

## A.1 Scala 3 문법 치트시트

### 변수, 상수, 타입, 문자열

```scala
val name: String = "Scala"      // 불변 값
var count: Int = 0              // 가변 변수 (최소화 권장)
lazy val expensive = 1 + 2      // 최초 접근 시 한 번만 계산

val msg = s"안녕, $name! 1+2=${1 + 2}"
val price = f"${12.345}%.2f"
val raw = raw"줄바꿈\n그대로 출력"
```

### 제어문과 반복문

```scala
// if 표현식
val sign =
  if x > 0 then "양수"
  else if x < 0 then "음수"
  else "영"

// while 루프
var i = 0
while i < 3 do
  println(i)
  i += 1

// for 루프와 for-comprehension
for n <- 1 to 5 if n % 2 == 0 do
  println(n)

val doubled: List[Int] =
  for n <- List(1, 2, 3)
  yield n * 2
```

### 함수, 고차 함수, 람다

```scala
def add(a: Int, b: Int): Int = a + b
def greet(name: String = "손님"): String = s"안녕하세요, $name"

// 커링 (다중 파라미터 목록)
def multiply(a: Int)(b: Int): Int = a * b
val double = multiply(2)

// 람다와 축약 표기
val squares = List(1, 2, 3).map(x => x * x)
val evens   = List(1, 2, 3, 4).filter(_ % 2 == 0)

// 진입점
@main def hello(name: String): Unit =
  println(s"Hello, $name!")
```

### 클래스, 트레이트, 케이스 클래스, enum, opaque 타입

```scala
trait Greeter:
  def greet(name: String): String

class SimpleGreeter(prefix: String) extends Greeter:
  def greet(name: String): String = s"$prefix, $name"

object SimpleGreeter:
  def default: SimpleGreeter = SimpleGreeter("안녕")

case class User(id: Int, name: String)

enum Color(val hex: String):
  case Red   extends Color("#FF0000")
  case Green extends Color("#00FF00")
  case Blue  extends Color("#0000FF")

opaque type UserId = Int
object UserId:
  def apply(id: Int): UserId = id
  extension (id: UserId) def value: Int = id
```

### 패턴 매칭

```scala
def describe(x: Any): String = x match
  case 0               => "영"
  case n: Int if n > 0 => s"양수: $n"
  case s: String       => s"문자열 길이 ${s.length}"
  case User(_, name)   => s"사용자: $name"
  case _               => "기타"
```

### 불변 컬렉션 핵심 메서드

| 메서드 | 설명 | 예시 |
| --- | --- | --- |
| `map` | 각 원소를 변환 | `List(1, 2).map(_ * 10)` → `List(10, 20)` |
| `flatMap` | 변환 후 평탄화 | `List(1, 2).flatMap(n => List(n, -n))` |
| `filter` | 조건을 만족하는 원소만 선택 | `List(1, 2, 3).filter(_ > 1)` → `List(2, 3)` |
| `collect` | 패턴 매칭으로 필터와 변환 동시 수행 | `list.collect { case n if n > 0 => n * 2 }` |
| `foldLeft` | 왼쪽부터 누적 계산 | `List(1, 2, 3).foldLeft(0)(_ + _)` → `6` |
| `groupBy` | 키 기준으로 `Map` 그룹화 | `words.groupBy(_.head)` |
| `groupMapReduce` | 한 번의 패스로 그룹화·변환·합산 | `orders.groupMapReduce(_.cat)(_.amt)(_ + _)` |
| `partitionMap` | `Either` 결과로 좌·우 리스트 분리 | `items.partitionMap(parse)` |
| `zip` / `zipWithIndex` | 두 컬렉션 결합 / 인덱스 부여 | `List("a", "b").zipWithIndex` |
| `find` | 첫 일치 원소를 `Option`으로 반환 | `list.find(_ > 5)` |

### 에러 처리와 컨텍스트 추상화

```scala
// Option / Either / Try
val opt: Option[Int] = "42".toIntOption
val res: Either[String, Int] = opt.toRight("숫자가 아님")
val safe = scala.util.Try("abc".toInt).toEither

// 확장 메서드
extension (s: String)
  def words: List[String] = s.trim.split("\\s+").toList

// 타입 클래스 (given / using)
trait Show[A]:
  extension (a: A) def show: String

given Show[Int] with
  extension (a: Int) def show: String = s"Int($a)"

def printValue[A](a: A)(using Show[A]): Unit =
  println(a.show)
```

### 임포트 문법

```scala
import scala.collection.mutable.*              // 와일드카드
import scala.collection.mutable.{Set, Map}     // 여러 멤버 선택
import java.util.{List as JList}               // 별칭 지정
import scala.jdk.CollectionConverters.{*, given} // given 인스턴스 포함 임포트
```

## A.2 Scala 2 → Scala 3 주요 변화

기존 Scala 2 코드나 블로그 글을 읽을 때 헷갈리기 쉬운 변경 사항을 한눈에 정리했습니다.

| 주제 | Scala 2 | Scala 3 |
| --- | --- | --- |
| 블록 구문 | 중괄호 `{ ... }` 필수 | 들여쓰기 기반 선택 구문(quiet syntax) 지원 |
| 제어문 | `if (cond) a else b` | `if cond then a else b` |
| `for` 루프 | `for (x <- xs) println(x)` | `for x <- xs do println(x)` |
| 진입점 | `object App extends App` | `@main def run(): Unit = ...` |
| 인스턴스 생성 | `new Person("Kim")` | `Person("Kim")` (Creator Applications) |
| 와일드카드 임포트 | `import pkg._` | `import pkg.*` |
| 임포트 별칭 | `import java.util.{List => JList}` | `import java.util.{List as JList}` |
| 암시적 값/클래스 | `implicit val`, `implicit class` | `given`, `extension` |
| 암시적 파라미터 | `(implicit ec: ExecutionContext)` | `(using ec: ExecutionContext)` |
| 암시적 변환 | `implicit def` | `given Conversion[A, B]` |
| 대수적 데이터 타입 | `sealed trait` + `case object`/`case class` | `enum` |
| 제로 비용 래퍼 | `AnyVal` value class | `opaque type` |
| 가변 인자 전개 | `fn(list: _*)` | `fn(list*)` |
| 유니온/인터섹션 타입 | 미지원(인코딩 필요) | `Int \| String`, `A & B` |

> **참고**: Scala 3는 기존 Scala 2.13 라이브러리와 높은 바이너리 호환성을 제공합니다. 다만 `implicit`과 `given`이 섞여 있는 레거시 프로젝트를 마이그레이션할 때는 컴파일러 옵션 `-source:3.0-migration -rewrite`를 활용해 점진적으로 전환하는 것이 안전합니다.

## A.3 Java ↔ Scala 비교

Java 개발자가 Scala로 넘어올 때 개념을 대응해 이해하면 학습 속도가 크게 빨라집니다.

| 개념 | Java (현대 버전 기준) | Scala 3 |
| --- | --- | --- |
| 불변 변수 | `final var x = 10;` | `val x = 10` |
| 가변 변수 | `var x = 10;` | `var x = 10` |
| 최상위 타입 | `Object` | `Any` (`AnyVal` + `AnyRef`) |
| 반환값 없음 | `void` | `Unit` |
| 값 없음 | `Optional<T>` / `null` | `Option[T]` (`Some`/`None`) |
| 데이터 클래스 | `record User(int id, String name) {}` | `case class User(id: Int, name: String)` |
| 정적 멤버 | `static` 메서드/필드 | 컴패니언 `object` |
| 인터페이스 | `interface` (`default` 메서드 포함) | `trait` (상태 필드와 믹스인 포함) |
| 닫힌 계층 | `sealed interface` + `record` | `enum` 또는 `sealed trait` |
| 패턴 매칭 | `switch` 패턴 매칭 | `match` 표현식(중첩·가드·추출자 지원) |
| 컬렉션 기본값 | 가변 (`ArrayList`, `HashMap`) | 불변 (`List`, `Vector`, `Map`, `Set`) |
| 스트림 변환 | `list.stream().map(...).toList()` | `list.map(...)` |
| 체크 예외 | `throws IOException` 필수 | 체크 예외 없음(`Try`/`Either` 권장) |
| 비동기 값 | `CompletableFuture<T>` | `Future[T]` |
| 문자열 보간 | `String.format` / `formatted` | `s"$name"`, `f"$x%.2f"` |
| 확장 메서드 | 유틸리티 클래스 정적 메서드 | `extension (s: String) def ...` |
| 빌드 도구 | Maven / Gradle | sbt / scala-cli / Mill |

### 같은 로직 비교: Java vs Scala 3

**Java:**

```java
import java.util.List;

public class Example {
    public record Item(String name, int price) {}

    public static int totalExpensive(List<Item> items) {
        return items.stream()
                .filter(i -> i.price() >= 10_000)
                .mapToInt(Item::price)
                .sum();
    }
}
```

**Scala 3:**

```scala
case class Item(name: String, price: Int)

def totalExpensive(items: List[Item]): Int =
  items.filter(_.price >= 10_000).map(_.price).sum
```

두 언어 모두 JVM 위에서 실행되고 상호 호출이 자유롭지만, Scala 3는 불변성, 표현식 중심 문법, 대수적 데이터 타입, 타입 클래스를 기본 문법으로 통합해 도메인 로직을 훨씬 간결하게 표현할 수 있습니다.

## A.4 참고 자료

### 공식 문서 및 도구

- **Scala 공식 문서 (Scala 3 Book)**: [https://docs.scala-lang.org/scala3/book/introduction.html](https://docs.scala-lang.org/scala3/book/introduction.html) — 언어 문법과 표준 기능 전반을 가장 정확하게 안내합니다.
- **Scala 3 언어 레퍼런스**: [https://docs.scala-lang.org/scala3/reference/index.html](https://docs.scala-lang.org/scala3/reference/index.html) — `given`/`using`, `opaque type`, 메타프로그래밍 등 세부 명세를 다룹니다.
- **Scala API 문서 (Scaladoc)**: [https://scala-lang.org/api/3.x/](https://scala-lang.org/api/3.x/) — 표준 라이브러리 클래스와 컬렉션 메서드 명세를 검색할 수 있습니다.
- **scala-cli 문서**: [https://scala-cli.virtuslab.org/](https://scala-cli.virtuslab.org/) — 빠른 스크립트 실행과 프로토타이핑을 위한 공식 CLI 도구입니다.
- **sbt 문서**: [https://www.scala-sbt.org/documentation.html](https://www.scala-sbt.org/documentation.html) — 멀티 모듈 빌드, 플러그인, 테스트 설정 가이드입니다.
- **Metals (VS Code / IntelliJ 외 LSP)**: [https://scalameta.org/metals/](https://scalameta.org/metals/) — VS Code 등에서 강력한 Scala 3 자동 완성·타입 힌트·리팩터링을 제공합니다.
- **Scalafmt**: [https://scalameta.org/scalafmt/](https://scalameta.org/scalafmt/) — Scala 코드 자동 포매터입니다.

### 추천 도서

- *Programming in Scala (5th Edition)* — Martin Odersky, Lex Spoon, Bill Venners, Frank Sommers: Scala 창시자가 집필한 가장 포괄적인 Scala 3 정석서입니다.
- *Functional Programming in Scala (2nd Edition)* — Michael Pilquist, Rúnar Bjarnason, Paul Chiusano: 순수 함수형 프로그래밍의 원리를 Scala 3로 체득할 수 있는 고전입니다.
- *Practical FP in Scala (2nd Edition)* — Gabriel Volpe: Cats Effect 등 실무 함수형 아키텍처로 넘어가고 싶을 때 훌륭한 다리 역할을 합니다.
- *Hands-on Scala Programming* — Haoyi Li: 스크립트, 웹, 병렬 처리 등 실용 예제를 빠르게 만들어 보기에 좋습니다.

### 다음 단계로 살펴볼 주요 라이브러리 생태계

| 분야 | 대표 라이브러리 |
| --- | --- |
| 테스트 | MUnit, ScalaTest, Weaver-test, ScalaCheck(속성 기반 테스트) |
| 함수형 이펙트 / 동시성 | Cats Effect, ZIO, Ox(JDK 21 가상 스레드) |
| HTTP 서버 / 클라이언트 | http4s, Tapir, sttp, Play Framework, Pekko HTTP |
| JSON 직렬화 | circe, uPickle(uJson), zio-json |
| 데이터베이스 | Doobie, Skunk, Quill, Slick |
| 설정 관리 | PureConfig, Ciris |
| 데이터 엔지니어링 | Apache Spark, Flink |

---

📖 [◀ 이전: 18장. 실전 프로젝트: 함수형 데이터 파이프라인 CLI](ch18-실전프로젝트데이터파이프라인.md) | [목차](00-목차.md)
