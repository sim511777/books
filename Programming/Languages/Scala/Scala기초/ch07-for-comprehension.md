# 7장. for-comprehension과 함수형 변환

📖 [◀ 이전: 6장. 불변 컬렉션(List, Vector, Set, Map)](ch06-불변컬렉션.md) | [목차](00-목차.md) | [다음: 8장. 클래스, 객체(object)와 컴패니언 ▶](ch08-클래스객체와컴패니언.md)

---

5장에서 고차 함수를, 6장에서 불변 컬렉션을 배웠습니다. 이제 이 둘을 결합해 명령형 `while`이나 가변 임시 변수 없이도 읽기 쉽고 안전한 **함수형 데이터 변환 파이프라인**을 작성할 차례입니다.

Scala의 컬렉션 API는 `map`, `flatMap`, `filter`, `foldLeft`, `groupBy` 같은 풍부한 고차 메서드를 제공하며, 중첩된 변환을 마치 자연어처럼 읽기 쉽게 표현해 주는 **`for`-comprehension** 문법까지 갖추고 있습니다. 이 장에서는 핵심 변환 메서드들을 익히고, `for`-comprehension이 내부적으로 어떻게 `map`/`flatMap`/`withFilter`로 변환되는지까지 완벽히 이해해 봅니다.

---

## 7.1 변환의 기본 3대장: `map`, `filter`, `flatMap`

### `map`: 각 원소를 1:1로 변환

`map`은 컬렉션의 모든 원소에 함수를 적용해 **같은 길이의 새 컬렉션**을 반환합니다.

```scala
val nums = List(1, 2, 3, 4, 5)
val squared = nums.map(n => n * n)
val labels = nums.map(n => s"#$n")

@main def runMap(): Unit =
  println(squared)
  println(labels)
```

실행 결과:

```text
List(1, 4, 9, 16, 25)
List(#1, #2, #3, #4, #5)
```

### `filter`와 `filterNot`: 조건에 맞는 원소만 선별

```scala
val scores = List(45, 78, 92, 61, 88, 53)
val passed = scores.filter(_ >= 70)
val failed = scores.filterNot(_ >= 70)

@main def runFilter(): Unit =
  println(s"합격: $passed")
  println(s"불합격: $failed")
```

실행 결과:

```text
합격: List(78, 92, 88)
불합격: List(45, 61, 53)
```

### `flatten`과 `flatMap`: 변환 후 한 단계 펼치기

함수의 반환값이 컬렉션(또는 `Option`)일 때 `map`만 쓰면 `List[List[A]]`처럼 중첩 구조가 만들어집니다. `flatMap`은 `map`을 수행한 뒤 즉시 `flatten`으로 한 단계를 펼쳐 줍니다.

```scala
val sentences = List("hello scala", "functional programming", "jvm")
val nested: List[List[String]] = sentences.map(_.split(" ").toList)
val words: List[String] = sentences.flatMap(_.split(" "))

// Option이 섞인 컬렉션에서 값만 안전하게 추출
val maybeNums: List[Option[Int]] = List(Some(1), None, Some(3), None, Some(5))
val validNums: List[Int] = maybeNums.flatten

@main def runFlatMap(): Unit =
  println(s"nested: $nested")
  println(s"words: $words")
  println(s"validNums: $validNums")
```

실행 결과:

```text
nested: List(List(hello, scala), List(functional, programming), List(jvm))
words: List(hello, scala, functional, programming, jvm)
validNums: List(1, 3, 5)
```

### `collect`: 필터링과 변환을 패턴 매칭으로 한 번에

`collect`는 부분 함수(partial function)를 받아 패턴에 일치하는 원소만 골라 변환합니다.

```scala
val mixed: List[Any] = List(1, "scala", 2.5, "fp", 42, true)
val upperStrings = mixed.collect {
  case s: String => s.toUpperCase
}

@main def runCollect(): Unit =
  println(upperStrings)
```

실행 결과:

```text
List(SCALA, FP)
```

---

## 7.2 검색, 조건 판별, 정렬

데이터를 변환하는 것만큼 자주 하는 작업이 특정 원소 찾기, 전체 조건 검증, 정렬입니다.

```scala
val temps = List(18, 22, 15, 29, 24, 15)

@main def runQueryAndSort(): Unit =
  println(s"find > 25: ${temps.find(_ > 25)}")
  println(s"exists < 0: ${temps.exists(_ < 0)}")
  println(s"forall > 10: ${temps.forall(_ > 10)}")
  println(s"count >= 20: ${temps.count(_ >= 20)}")

  println(s"distinct: ${temps.distinct}")
  println(s"sorted: ${temps.sorted}")
  println(s"descending: ${temps.sortBy(t => -t)}")

  val words = List("scala", "go", "kotlin", "c", "rust")
  println(s"sortBy length: ${words.sortBy(_.length)}")
  println(s"distinctBy length: ${words.distinctBy(_.length)}")
```

실행 결과:

```text
find > 25: Some(29)
exists < 0: false
forall > 10: true
count >= 20: 3
distinct: List(18, 22, 15, 29, 24)
sorted: List(15, 15, 18, 22, 24, 29)
descending: List(29, 24, 22, 18, 15, 15)
sortBy length: List(c, go, rust, scala, kotlin)
distinctBy length: List(scala, go, kotlin, c, rust)
```

---

## 7.3 집계와 축약: `foldLeft`, `foldRight`, `reduce`

컬렉션의 모든 원소를 하나의 값(합계, 최댓값, 문자열, 새로운 `Map` 등)으로 줄일 때는 **폴드(fold)** 계열 메서드를 사용합니다.

- `foldLeft(초기값)((누적값, 원소) => 새 누적값)`: 왼쪽에서 오른쪽으로 순회합니다. 꼬리 재귀 기반으로 **스택 안전**하므로 실무에서는 거의 항상 `foldLeft`를 사용합니다.
- `foldRight(초기값)((원소, 누적값) => 새 누적값)`: 오른쪽에서 왼쪽으로 순회합니다.
- `reduce` / `reduceOption`: 초기값 없이 첫 원소를 누적값으로 시작합니다. 빈 컬렉션에서 `reduce`는 예외를 던지므로 `reduceOption`이 안전합니다.

```scala
val prices = List(12000, 8500, 4000, 15500)

@main def runFold(): Unit =
  val total = prices.foldLeft(0)((acc, p) => acc + p)
  val totalShort = prices.foldLeft(0)(_ + _)

  // 누적값의 타입이 원소 타입과 달라도 됨
  val receipt = prices.foldLeft("영수증:") { (acc, p) =>
    s"$acc ${p}원"
  }

  val empty = List.empty[Int]
  println(s"total: $total (short: $totalShort)")
  println(receipt)
  println(s"sum: ${prices.sum}, maxOption: ${prices.maxOption}")
  println(s"empty.reduceOption: ${empty.reduceOption(_ + _)}")
```

실행 결과:

```text
total: 40000 (short: 40000)
영수증: 12000원 8500원 4000원 15500원
sum: 40000, maxOption: Some(15500)
empty.reduceOption: None
```

---

## 7.4 그룹화와 분할: `groupBy`, `groupMapReduce`, `partition`

데이터 분석이나 API 응답 가공에서 가장 빛나는 메서드들입니다.

```scala
case class Order(user: String, category: String, amount: Int)

val orders = List(
  Order("지민", "도서", 18000),
  Order("민수", "전자", 120000),
  Order("지민", "전자", 45000),
  Order("서연", "도서", 22000),
  Order("지민", "도서", 15000)
)

@main def runGrouping(): Unit =
  // 1. category별 주문 리스트
  val byCategory: Map[String, List[Order]] = orders.groupBy(_.category)
  println(s"byCategory keys: ${byCategory.keys}")

  // 2. user별 총 구매 금액 (groupMapReduce: 한 번의 순회로 그룹핑+변환+집계)
  val totalByUser: Map[String, Int] =
    orders.groupMapReduce(_.user)(_.amount)(_ + _)
  println(s"totalByUser: $totalByUser")

  // 3. 조건에 따라 두 그룹으로 분할
  val (bigOrders, smallOrders) = orders.partition(_.amount >= 40000)
  println(s"고액 주문: ${bigOrders.size}건, 일반 주문: ${smallOrders.size}건")
```

실행 결과:

```text
byCategory keys: Set(도서, 전자)
totalByUser: Map(지민 -> 78000, 민수 -> 120000, 서연 -> 22000)
고액 주문: 2건, 일반 주문: 3건
```

`groupMapReduce`는 `groupBy` 후 각 그룹에 `map`과 `reduce`를 따로 수행하는 대신 **단 한 번의 순회**로 같은 작업을 처리하므로 간결할 뿐 아니라 성능도 우수합니다.

---

## 7.5 `for`-comprehension 완전 정복

여러 개의 `flatMap`, `map`, `filter`가 중첩되면 람다 들여쓰기가 깊어져 읽기 어려워집니다. Scala의 `for`-comprehension(`for ... yield`)은 이런 변환을 직관적이고 선언적인 문법으로 표현해 줍니다.

Scala 3에서는 들여쓰기 기반의 깔끔한 `for ... yield` 문법을 권장합니다.

```scala
@main def runForComp(): Unit =
  val pairs =
    for
      x <- 1 to 3
      y <- 1 to 3
      if x != y
      sum = x + y
    yield s"($x, $y) => $sum"

  println(pairs)
```

실행 결과:

```text
Vector((1, 2) => 3, (1, 3) => 4, (2, 1) => 3, (2, 3) => 5, (3, 1) => 4, (3, 2) => 5)
```

`for`-comprehension의 구성 요소는 네 가지입니다.

1. **생성자(generator)**: `x <- 1 to 3`처럼 컬렉션에서 원소를 하나씩 꺼냅니다.
2. **가드(guard)**: `if x != y`처럼 조건을 만족하는 조합만 남깁니다.
3. **값 정의(definition)**: `sum = x + y`처럼 중간 계산 결과를 지역 `val`로 묶습니다(`val` 키워드는 쓰지 않습니다).
4. **`yield` 표현식**: 살아남은 각 조합을 어떤 값으로 변환해 결과 컬렉션에 담을지 결정합니다.

### 중괄호 없이 `for ... do`와 차이

`yield`가 없는 `for ... do`는 값을 반환하지 않는 `Unit` 부수 효과 루프(`foreach`)입니다. 반면 `for ... yield`는 항상 **원본 첫 번째 생성자와 같은 종류의 새 컬렉션**을 반환합니다.

---

## 7.6 `for`-comprehension의 비밀: 탈설탕(Desugaring)

`for`-comprehension은 특별한 런타임 기능이 아니라 컴파일러가 아래 규칙에 따라 `map`, `flatMap`, `withFilter`, `foreach` 메서드 호출로 기계적으로 변환해 주는 **문법 설탕(syntactic sugar)**입니다.

| `for`-comprehension | 컴파일러 변환 결과 |
|---|---|
| `for x <- xs yield f(x)` | `xs.map(x => f(x))` |
| `for x <- xs if p(x) yield f(x)` | `xs.withFilter(x => p(x)).map(x => f(x))` |
| `for x <- xs; y <- ys yield f(x, y)` | `xs.flatMap(x => ys.map(y => f(x, y)))` |
| `for x <- xs do sideEffect(x)` | `xs.foreach(x => sideEffect(x))` |

> **참고**: `filter` 대신 `withFilter`를 사용하는 이유는 중간 임시 리스트를 생성하지 않고 **지연(lazy) 필터링**을 수행해 메모리 낭비를 줄이기 때문입니다.

따라서 앞의 `pairs` 예제는 컴파일러 내부에서 아래와 같은 코드로 바뀝니다.

```scala
val desugared =
  (1 to 3).flatMap { x =>
    (1 to 3)
      .withFilter(y => x != y)
      .map { y =>
        val sum = x + y
        s"($x, $y) => $sum"
      }
  }
```

### 컬렉션 밖에서도 동작하는 `for`-comprehension

`for`-comprehension은 컬렉션 전용 문법이 아닙니다. `map`, `flatMap`, `withFilter` 메서드만 구현되어 있다면 어떤 타입이든 `for`-comprehension으로 다룰 수 있습니다!

대표적인 예가 값이 있거나 없음을 표현하는 **`Option`**입니다. (12장에서 `Either`, `Try`와 함께 자세히 다룹니다.)

```scala
def parseInt(raw: String): Option[Int] =
  raw.trim.toIntOption

def addStrings(a: String, b: String): Option[Int] =
  for
    x <- parseInt(a)
    y <- parseInt(b)
    if x >= 0 && y >= 0
  yield x + y

@main def runOptionFor(): Unit =
  println(addStrings("10", "20"))
  println(addStrings("10", "abc"))
  println(addStrings("-5", "20"))
```

실행 결과:

```text
Some(30)
None
None
```

중간에 `None`이 하나라도 나오면 `if`나 `null` 체크 코드를 길게 쓰지 않아도 전체 결과가 자동으로 `None`이 됩니다. 이것이 바로 Scala가 `for`-comprehension을 언어 핵심 기능으로 채택한 이유입니다.

---

## 7.7 실전 미니 파이프라인: 로그 분석

지금까지 배운 변환을 조합해 텍스트 로그에서 ERROR 레벨의 서비스별 발생 횟수를 집계해 봅시다.

```scala
val rawLogs = List(
  "INFO  | auth    | login ok",
  "ERROR | payment | timeout",
  "WARN  | auth    | slow query",
  "ERROR | auth    | invalid token",
  "ERROR | payment | gateway 502",
  "ERROR | payment | card declined"
)

@main def runLogPipeline(): Unit =
  val errorCounts: List[(String, Int)] =
    rawLogs
      .map(_.split("\\|").map(_.trim).toList)
      .collect {
        case "ERROR" :: service :: _ => service
      }
      .groupMapReduce(identity)(_ => 1)(_ + _)
      .toList
      .sortBy((_, count) => -count)

  for (service, count) <- errorCounts do
    println(s"$service: ${count}건")
```

실행 결과:

```text
payment: 3건
auth: 1건
```

가변 변수, 중첩 `for` 루프, 임시 `Map` 없이도 데이터가 왼쪽에서 오른쪽(위에서 아래)으로 흐르는 듯한 명확한 파이프라인이 완성되었습니다.

---

## 요약

- `map`은 1:1 변환, `filter`/`filterNot`은 조건 선별, `flatMap`은 변환 후 한 단계 펼치기를 수행합니다.
- `collect`는 부분 함수를 이용해 필터링과 변환을 패턴 매칭으로 한 번에 처리합니다.
- `foldLeft`는 스택 안전하게 컬렉션을 단일 값으로 축약하며, `reduceOption`은 빈 컬렉션에서도 안전합니다.
- `groupBy`, `groupMapReduce`, `partition`을 활용하면 데이터를 손쉽게 그룹핑·집계·분할할 수 있습니다.
- `for`-comprehension(`for ... yield`)은 컴파일 시점에 `map`, `flatMap`, `withFilter` 호출로 탈설탕되는 선언적 문법입니다.
- `Option`, `Either`, `Try`, `Future` 등 `map`/`flatMap`을 갖춘 모든 타입에 동일한 `for`-comprehension 문법을 사용할 수 있습니다.

---

## 연습문제

1. **기본 변환 조합**: `List("  scala ", "jvm", " functional ", "fp", "")`에서 앞뒤 공백을 제거하고, 빈 문자열을 제외하며, 길이가 3 이상인 문자열만 대문자로 바꾼 리스트를 만드세요.
2. **구구단/조합 (`for`-comprehension)**: `for`-comprehension을 사용해 두 주사위(`1 to 6`)의 눈의 합이 8이 되는 모든 `(d1, d2)` 튜플 리스트를 구하세요.
3. **`foldLeft` 구현**: `List[String]`을 받아 가장 긴 문자열을 `Option[String]`으로 반환하는 메서드를 `foldLeft`를 사용해 작성하세요. (빈 리스트면 `None`을 반환해야 합니다.)
4. **`groupMapReduce` 집계**: `List("apple", "apricot", "banana", "blueberry", "avocado")`를 첫 글자(`Char`)별로 묶어 각 첫 글자에 해당하는 단어 개수를 담은 `Map[Char, Int]`를 만드세요.
5. **`Option` 체이닝**: 사용자 ID로 이메일을 찾는 `findEmail(id: Int): Option[String]`과 이메일에서 도메인을 추출하는 `extractDomain(email: String): Option[String]`(`@` 뒤 문자열)을 만들고, `for`-comprehension으로 두 함수를 연결해 도메인을 구해 보세요.

---

📖 [◀ 이전: 6장. 불변 컬렉션(List, Vector, Set, Map)](ch06-불변컬렉션.md) | [목차](00-목차.md) | [다음: 8장. 클래스, 객체(object)와 컴패니언 ▶](ch08-클래스객체와컴패니언.md)
