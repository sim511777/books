# 1장. Scala란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 프로그램(scala-cli / sbt) ▶](ch02-개발환경설정과첫프로그램.md)

---

소프트웨어의 규모가 커지고 동시성 요구가 높아질수록, 코드를 안전하면서도 간결하게 표현할 수 있는 언어에 대한 필요가 커집니다. **Scala(스칼라)**는 바로 이러한 고민에서 탄생한 언어입니다. 이름은 *Scalable Language(확장 가능한 언어)*의 줄임말로, 작은 스크립트부터 수십만 줄 규모의 분산 시스템까지 일관된 사고방식으로 설계할 수 있도록 만들어졌습니다.

이 장에서는 Scala가 어떤 배경에서 등장했고, 객체지향과 함수형 패러다임을 어떻게 하나의 언어로 융합했는지 살펴봅니다. 또한 JVM 위에서 Scala 3 코드가 실행되는 구조를 이해하고, Java와 Scala의 차이를 실제 코드로 비교해 보겠습니다.

---

## 1.1 Scala의 탄생과 철학

Scala는 2004년 스위스 로잔 연방공과대학교(EPFL)의 마틴 오더스키(Martin Odersky) 교수 팀에 의해 처음 공개되었습니다. 마틴 오더스키는 Java 컴파일러(`javac`)와 Java 제네릭(Generics)을 설계한 핵심 인물이기도 합니다. 그는 Java의 강력한 생태계와 JVM의 안정성을 그대로 활용하면서도, 더 높은 표현력과 타입 안전성을 제공하는 언어를 만들고자 했습니다.

Scala의 핵심 설계 철학은 다음 세 가지로 요약할 수 있습니다.

1. **객체지향과 함수형의 통합**: Scala에서 모든 값은 객체이며, 모든 함수 또한 일급 값(first-class value)입니다. 두 패러다임 중 하나를 포기하지 않고 문제의 성격에 맞게 자연스럽게 조합합니다.
2. **확장 가능한 언어(Scalable Language)**: 언어 자체의 핵심 문법은 작고 규칙적으로 유지하면서, 사용자 정의 추상화(트레이트, 제네릭, 확장 메서드, 컨텍스트 추상화 등)를 통해 마치 내장 기능처럼 보이는 API와 DSL을 만들 수 있습니다.
3. **강력한 정적 타입 시스템과 간결성**: 컴파일 시점에 대부분의 오류를 잡아내면서도 타입 추론(type inference) 덕분에 불필요한 타입 선언을 크게 줄일 수 있습니다.

> **참고**: 이 책은 현대 표준인 **Scala 3**(특히 LTS 계열인 3.3 이상)의 **들여쓰기 기반 문법(indentation syntax)**을 기준으로 설명합니다. 중괄호(`{}`) 대신 깔끔한 들여쓰기를 사용하므로 코드의 가독성이 Python처럼 높으면서도 JVM의 성능과 강력한 정적 타입 안전성을 그대로 누릴 수 있습니다.

---

## 1.2 객체지향 + 함수형: 하이브리드 패러다임

많은 개발자가 Scala를 처음 접할 때 "객체지향 언어인가요, 함수형 언어인가요?"라고 묻습니다. 정답은 **둘 다**입니다.

### 객체지향 관점에서의 Scala

Java와 달리 Scala에는 `int`, `boolean` 같은 원시 타입(primitive type)과 객체 타입의 개념적 분리가 없습니다. 코드 수준에서 숫자 `1`도 객체이고, 메서드 `+`를 호출할 수 있습니다.

```scala
val sum = 1.+(2)      // 연산자 +는 사실 메서드 호출입니다
val greeting = "Scala".toUpperCase
val length = greeting.length
```

이처럼 모든 값이 일관된 객체 모델을 따르기 때문에, 클래스 계층 구조와 다형성을 깔끔하게 설계할 수 있습니다.

### 함수형 관점에서의 Scala

Scala는 불변성(immutability), 순수 함수(pure function), 고차 함수(higher-order function), 대수적 데이터 타입(ADT), 패턴 매칭을 언어 차원에서 강력하게 지원합니다.

```scala
val numbers = List(1, 2, 3, 4, 5, 6)

// 원본 리스트를 변경하지 않고, 짝수만 골라 제곱한 뒤 합계를 구합니다
val result = numbers
  .filter(_ % 2 == 0)
  .map(n => n * n)
  .sum

println(result) // 56 (4 + 16 + 36)
```

위 코드에서 `numbers` 리스트는 전혀 수정되지 않습니다. "어떻게 반복할 것인가(how)"보다 "무엇을 변환할 것인가(what)"를 선언적으로 기술하는 것이 함수형 스타일의 핵심입니다.

| 구분 | 객체지향(OOP)의 강점 | 함수형(FP)의 강점 | Scala에서의 활용 |
| --- | --- | --- | --- |
| 모듈화 단위 | 클래스, 트레이트, 객체 | 순수 함수, 모듈, 타입 클래스 | 트레이트로 인터페이스 설계, 함수로 동작 조합 |
| 상태 관리 | 캡슐화된 상태와 메서드 | 불변 값과 데이터 변환 파이프라인 | 기본적으로 `val`과 불변 컬렉션 사용 |
| 데이터 모델링 | 상속 계층 구조 | 대수적 데이터 타입(`enum`, `case class`) | 도메인 모델을 `case class`와 `enum`으로 정의 |
| 오류 처리 | 예외(`try`/`catch`) | `Option`, `Either`, `Try` 타입 | 비즈니스 오류는 타입으로, 치명적 오류는 예외로 |

---

## 1.3 JVM 기반 실행 구조와 다중 타깃

Scala가 실무에서 오랫동안 사랑받는 가장 큰 이유 중 하나는 **JVM(Java Virtual Machine)** 위에서 실행된다는 점입니다. Scala 소스 코드(`.scala`)는 Scala 3 컴파일러(`scalac`)에 의해 **JVM 바이트코드(`.class`)**로 컴파일되며, 이후에는 Java 프로그램과 완전히 동일한 방식으로 JVM에서 실행됩니다.

![Scala 3 JVM 실행 구조](images/ch01-scala-jvm.svg)

이 구조 덕분에 Scala 개발자는 다음과 같은 이점을 얻습니다.

- **Java 생태계 100% 호환**: Spring, Jackson, Kafka 클라이언트, JDBC 드라이버 등 방대한 Java 라이브러리를 별도의 래퍼 없이 그대로 `import`하여 사용할 수 있습니다.
- **성숙한 런타임 성능**: JVM의 JIT(Just-In-Time) 컴파일러, 고성능 가비지 컬렉터(G1GC, ZGC), 프로파일링 도구를 그대로 활용합니다.
- **Scala 3의 TASTy 포맷**: Scala 3 컴파일러는 `.class` 파일과 함께 **TASTy(Typed Abstract Syntax Trees)**라는 고수준 타입 메타데이터를 생성합니다. 덕분에 바이너리 호환성을 유지하면서도 정교한 타입 검사, 매크로, 인라인 최적화, 버전 간 마이그레이션 도구가 동작합니다.

### JVM 너머의 실행 타깃

Scala는 JVM이 주 무대이지만, 동일한 언어로 다른 플랫폼을 겨냥할 수도 있습니다.

| 실행 플랫폼 | 설명 | 주요 활용 분야 |
| --- | --- | --- |
| **Scala on JVM** | 기본 타깃. `.class` 바이트코드 생성 | 백엔드 서버, 데이터 파이프라인, 분산 시스템 |
| **Scala.js** | JavaScript로 컴파일 | 웹 프런트엔드(Laminar, Tyrian 등), 브라우저 공유 모델 |
| **Scala Native** | LLVM을 거쳐 네이티브 기계어로 컴파일 | 빠른 시작이 필요한 CLI 도구, 저수준 시스템 |

---

## 1.4 Scala 2에서 Scala 3로의 진화

인터넷에서 Scala 자료를 찾다 보면 중괄호가 많은 코드와 들여쓰기 기반 코드가 섞여 있어 혼란스러울 수 있습니다. 2021년 정식 출시된 **Scala 3**(개발 코드명 Dotty)는 Scala 2의 장점을 유지하면서 지난 15년 이상의 경험을 바탕으로 언어를 더 단순하고 안전하게 다듬은 메이저 버전입니다.

Scala 3에서 달라진 핵심 변화는 다음과 같습니다.

| 항목 | Scala 2 | Scala 3 |
| --- | --- | --- |
| 블록 문법 | 중괄호 `{ ... }` 중심 | 들여쓰기 기반 문법 지원(중괄호도 계속 가능) |
| 진입점 정의 | `object Main extends App` 또는 `def main(args: Array[String]): Unit` | `@main def run(): Unit = ...` |
| 열거형(ADT) | `sealed trait` + 여러 `case class`/`case object` | 간결한 `enum` 키워드 |
| 암시적 기능 | `implicit` 키워드 하나에 여러 역할 집중 | `given`, `using`, `extension`으로 역할 분리 |
| 타입 시스템 | 일반 제네릭 및 복합 타입 | 유니온 타입(`A | B`), 인터섹션 타입(`A & B`), 불투명 타입(`opaque type`) |
| `new` 키워드 | 인스턴스 생성 시 `new` 필수(케이스 클래스 제외) | 보편적 `apply` 지원으로 대부분의 클래스에서 `new` 생략 가능 |

간단한 열거형 정의를 비교해 보겠습니다.

```scala
// Scala 3 방식: 간결하고 의도가 명확합니다
enum Color:
  case Red, Green, Blue

enum HttpStatus(val code: Int):
  case Ok extends HttpStatus(200)
  case NotFound extends HttpStatus(404)
  case ServerError extends HttpStatus(500)
```

이 책에서는 처음부터 Scala 3의 현대적인 관용구로 코드를 작성하는 습관을 들이겠습니다. 다만 실무에서는 여전히 Scala 2 라이브러리와 함께 동작해야 할 때가 있는데, Scala 3는 **Scala 2.13 라이브러리와 양방향 호환성**을 제공하므로 걱정하지 않아도 됩니다.

### 들여쓰기 기반 문법과 `end` 마커 미리 보기

이 책의 모든 예제는 Scala 3의 **들여쓰기 기반 문법(indentation syntax)**을 사용합니다. Java의 중괄호(`{ ... }`) 대신 콜론(`:`), `=`, `then`, `do` 뒤에 일관된 들여쓰기(보통 공백 2칸)로 블록을 표현합니다.

```scala
class Greeter(prefix: String):
  def greet(name: String): Unit =
    if name.nonEmpty then
      println(s"$prefix, ${name}님!")
    else
      println(s"$prefix!")
  end greet
end Greeter

@main def welcome(): Unit =
  val greeter = Greeter("반갑습니다")
  greeter.greet("민수")
  greeter.greet("")
```

실행 결과:

```text
반갑습니다, 민수님!
반갑습니다!
```

블록이 길어져 어디서 끝나는지 한눈에 표시하고 싶다면 선택적으로 **`end <이름>`** 마커를 붙일 수 있습니다.

- `end if`, `end for`, `end match`
- `end greet`, `end Greeter`

들여쓰기 규칙만 지키면 코드의 잡음이 크게 줄어들고, 구조가 훨씬 선명하게 눈에 들어옵니다.

---

## 1.5 Java와 Scala 코드 비교

Scala의 간결함이 실제로 어떤 차이를 만드는지 간단한 도메인 모델을 예로 들어 비교해 보겠습니다.

### 불변 사용자 모델 정의

Java 17 이전의 전통적인 방식이라면 필드, 생성자, getter, `equals`, `hashCode`, `toString`을 모두 작성해야 했을 것입니다. Java 17의 `record`가 이를 크게 줄였지만, Scala의 `case class`는 기본값, 이름 지정 인자, 패턴 매칭, `copy` 메서드까지 기본으로 제공합니다.

**Java 코드:**

```java
import java.util.List;

public record User(String name, int age, boolean active) {}

public class Main {
    public static void main(String[] args) {
        List<User> users = List.of(
            new User("Kim", 28, true),
            new User("Lee", 19, false),
            new User("Park", 34, true)
        );

        List<String> adultNames = users.stream()
            .filter(u -> u.active() && u.age() >= 20)
            .map(User::name)
            .toList();

        System.out.println(adultNames);
    }
}
```

**Scala 3 코드:**

```scala
case class User(name: String, age: Int, active: Boolean = true)

@main def run(): Unit =
  val users = List(
    User("Kim", 28),
    User("Lee", 19, active = false),
    User("Park", 34)
  )

  val adultNames = users
    .filter(u => u.active && u.age >= 20)
    .map(_.name)

  println(adultNames)
```

실행 결과는 다음과 같습니다.

```text
List(Kim, Park)
```

몇 가지 눈에 띄는 차이가 있습니다.

1. `active: Boolean = true`처럼 기본 매개변수 값을 지정할 수 있고, `active = false`처럼 이름으로 인자를 전달할 수 있습니다.
2. `new` 키워드 없이 `User("Kim", 28)`처럼 바로 생성합니다.
3. `.stream()`이나 `.toList()` 같은 변환 호출 없이 불변 `List`에 바로 `filter`와 `map`을 연결합니다.
4. `_.name` 같은 간결한 자리 표시자(placeholder) 문법으로 람다를 줄여 쓸 수 있습니다.
5. `println`과 `List` 등 자주 쓰는 요소는 `Predef`를 통해 자동 임포트되므로 별도의 `import`나 `System.out.`이 필요 없습니다.

---

## 1.6 Scala는 어디에 주로 쓰이는가?

Scala는 특히 **높은 동시성, 복잡한 도메인 로직, 대용량 데이터 처리**가 요구되는 영역에서 강한 입지를 가지고 있습니다.

### 1. 데이터 엔지니어링과 분산 처리
- **Apache Spark**: 분산 데이터 처리 엔진의 사실상 표준이며, 핵심 코드가 Scala로 작성되었습니다.
- **Apache Kafka**: 초고속 분산 메시지 브로커로, 오랜 기간 핵심 서버가 Scala 기반으로 발전해 왔습니다.
- **Apache Flink**: 실시간 스트림 처리 프레임워크로 Scala API를 지원합니다.

### 2. 고성능·안정성 백엔드 서비스
- **Play Framework**: 생산성 높은 리액티브 웹 프레임워크입니다.
- **http4s / ZIO HTTP / Tapir**: 타입 안전성과 함수형 이펙트 시스템을 결합한 현대적 HTTP 라이브러리 생태계입니다.
- **Akka / Pekko**: 액터(Actor) 모델 기반의 분산·동시성 시스템 툴킷입니다.

### 3. 함수형 프로그래밍 생태계
- **Cats / Cats Effect**: 순수 함수형 추상화와 안전한 비동기·동시성 처리를 제공합니다.
- **ZIO**: 타입 안전한 오류 처리, 의존성 주입, 동시성을 통합한 차세대 이펙트 시스템입니다.

> **참고**: 처음부터 Spark나 ZIO 같은 대규모 라이브러리를 다룰 필요는 없습니다. 이 책에서는 Scala 언어 자체의 핵심 원리와 관용구를 탄탄히 익힌 뒤, 점진적으로 컬렉션, 패턴 매칭, 타입 시스템, 동시성까지 확장해 나갑니다.

---

## 1.7 흔한 오해와 주의할 점

Scala를 처음 배우는 분들이 자주 갖는 오해 몇 가지를 미리 짚고 넘어가겠습니다.

1. **"Scala는 너무 어려워서 쓰지 말아야 한다"**: 과거 일부 코드베이스에서 과도한 연산자 오버로딩과 복잡한 `implicit`을 남용한 사례가 있었습니다. 하지만 현대 Scala 3는 명확한 문법과 가이드라인을 제공하므로, **단순하고 읽기 쉬운 코드**를 기본 원칙으로 삼으면 Java나 TypeScript를 아는 개발자도 빠르게 적응할 수 있습니다.
2. **"모든 코드를 순수 함수형으로만 작성해야 한다"**: Scala는 실용적인 하이브리드 언어입니다. 성능이 중요한 내부 루프에서는 지역 변이(`var`)를 쓰거나, 기존 Java 라이브러리를 자연스럽게 호출해도 됩니다.
3. **"들여쓰기 문법을 쓰면 중괄호를 못 쓴다"**: 두 방식은 모두 유효하며, 한 프로젝트나 파일 내에서도 일관성만 지킨다면 문제없습니다. 팀 규칙에 따라 선택하되, 최근 Scala 3 학습 자료와 신규 프로젝트는 들여쓰기 문법이 대세입니다.

---

## 1.8 이 책을 따라가는 학습 팁

Scala를 가장 효과적으로 익히는 방법은 눈으로만 읽지 않고 **직접 컴파일하고 타입을 확인해 보는 것**입니다.

- **2장에서 바로 `scala-cli`와 REPL을 설치**한 뒤, 각 장의 예제를 하나씩 실행해 보세요.
- 코드가 예상과 다를 때는 REPL의 `:type` 명령이나 VS Code + Metals의 추론 타입 힌트(Inlay Hints)를 활용해 컴파일러가 추론한 타입을 확인해 보세요.
- 이 책은 **값과 표현식 → 함수와 컬렉션 → 객체지향과 대수적 데이터 타입(ADT) → 패턴 매칭 → 오류 처리와 타입 시스템 → 동시성** 순서로 자연스럽게 확장됩니다.
- 모든 기능을 한 번에 외우려 하지 말고, 각 장 끝의 연습문제를 직접 손으로 풀어 보며 Scala다운 사고방식에 익숙해지시기 바랍니다.

---

## 요약

- **Scala**는 *Scalable Language*를 뜻하며, 2004년 마틴 오더스키 교수 팀이 JVM 위에서 **객체지향과 함수형 프로그래밍을 통합**하기 위해 만든 언어입니다.
- Scala의 핵심 강점은 **모든 값이 객체이면서 모든 함수가 일급 값**이라는 일관성, 강력한 정적 타입 시스템과 타입 추론, 그리고 간결한 표현력입니다.
- Scala 3 소스는 `.class` 바이트코드와 타입 메타데이터(**TASTy**)로 컴파일되어 JVM에서 실행되므로, 방대한 **Java 생태계와 100% 호환**됩니다.
- **Scala 3**는 들여쓰기 기반 문법, `@main`, `enum`, `given`/`using`/`extension`, 유니온/인터섹션 타입 등을 도입해 Scala 2보다 훨씬 단순하고 안전해졌습니다.
- 실무에서는 **Apache Spark, Kafka** 같은 대용량 데이터·분산 처리 분야와 타입 안전한 **함수형 백엔드 서비스** 분야에서 특히 강점을 발휘합니다.

---

## 연습문제

1. Scala가 "확장 가능한 언어(Scalable Language)"라고 불리는 이유를 언어 설계 철학 측면에서 설명해 보세요.
2. 객체지향 프로그래밍과 함수형 프로그래밍이 Scala 안에서 어떻게 결합되는지, `numbers.filter(_ % 2 == 0).map(n => n * n).sum` 예제를 참고하여 서술해 보세요.
3. Scala 3 컴파일러가 생성하는 `.class` 파일 외에 **TASTy** 파일이 어떤 역할을 하는지 정리해 보세요.
4. 본문의 Java 코드와 Scala 3 `User` 예제를 비교하여, Scala가 보일러플레이트 코드를 줄이기 위해 제공하는 문법 요소 3가지 이상을 찾아 적어 보세요.
5. 자신이 현재 관심 있는 분야(백엔드 웹 개발, 데이터 엔지니어링, CLI 도구, 웹 프런트엔드 등)에서 Scala의 어떤 특징이나 생태계가 가장 도움이 될지 생각해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 프로그램(scala-cli / sbt) ▶](ch02-개발환경설정과첫프로그램.md)
