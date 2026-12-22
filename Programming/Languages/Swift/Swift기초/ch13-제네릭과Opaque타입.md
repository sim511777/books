# 13장. 제네릭(Generics)과 Opaque 타입

📖 [◀ 이전: 12장. 프로토콜과 익스텐션](ch12-프로토콜과익스텐션.md) | [목차](00-목차.md) | [다음: 14장. 에러 처리(throws와 Result) ▶](ch14-에러처리.md)

---

지금까지 우리는 배열(`Array<Element>`), 딕셔너리(`Dictionary<Key, Value>`), 옵셔널(`Optional<Wrapped>`) 같은 타입을 자연스럽게 사용해 왔습니다. 이들은 모두 **제네릭(Generics)**을 기반으로 만들어져 있습니다. 제네릭은 Swift의 가장 강력한 기능 중 하나로, 특정 타입에 얽매이지 않고 **유연하면서도 컴파일 타임 타입 안전성을 완벽하게 보장하는** 코드를 작성할 수 있게 해 줍니다.

이 장에서는 제네릭 함수와 제네릭 타입을 직접 설계하는 방법부터 타입 제약(`where` 절), 프로토콜의 연관 타입(`associatedtype`), 그리고 현대 Swift(Swift 5.7~Swift 6)에서 필수적인 **Opaque 타입(`some`)**과 **Boxed 프로토콜 타입(`any`)**의 차이점과 선택 기준까지 깊이 있게 살펴봅니다.

---

## 13.1 제네릭이 필요한 이유

두 변수의 값을 서로 바꾸는 함수를 작성한다고 가정해 봅시다. 제네릭을 사용하지 않으면 타입마다 거의 똑같은 함수를 반복해서 만들어야 합니다.

```swift
func swapTwoInts(_ a: inout Int, _ b: inout Int) {
    let temp = a
    a = b
    b = temp
}

func swapTwoStrings(_ a: inout String, _ b: inout String) {
    let temp = a
    a = b
    b = temp
}

func swapTwoDoubles(_ a: inout Double, _ b: inout Double) {
    let temp = a
    a = b
    b = temp
}
```

함수 본문은 완전히 같고 매개변수 타입만 다릅니다. 그렇다고 매개변수 타입을 `Any`로 바꾸면 어떻게 될까요? `Any`를 쓰면 서로 다른 타입인 `Int`와 `String`을 실수로 바꿔 치기 하더라도 컴파일러가 오류를 잡지 못합니다. 즉, **타입 안전성(Type Safety)**을 잃게 됩니다.

제네릭을 사용하면 중복을 제거하면서도 `a`와 `b`가 반드시 **같은 타입**임을 컴파일러가 강제할 수 있습니다.

```swift
func swapTwoValues<T>(_ a: inout T, _ b: inout T) {
    let temp = a
    a = b
    b = temp
}

var firstInt = 3
var secondInt = 107
swapTwoValues(&firstInt, &secondInt)
print("정수 교환:", firstInt, secondInt)

var firstString = "안녕"
var secondString = "Swift"
swapTwoValues(&firstString, &secondString)
print("문자열 교환:", firstString, secondString)
```

실행 결과:

```text
정수 교환: 107 3
문자열 교환: Swift 안녕
```

함수 이름 뒤의 `<T>`는 **타입 매개변수(Type Parameter)**입니다. 함수를 호출할 때 `T`는 실제 타입(`Int`, `String` 등)으로 대체됩니다. 만약 `swapTwoValues(&firstInt, &firstString)`처럼 서로 다른 타입을 넘기면 컴파일 오류가 발생하므로 런타임 버그를 사전에 차단할 수 있습니다.

---

## 13.2 제네릭 함수와 타입 매개변수 명명 규칙

제네릭 함수는 여러 개의 타입 매개변수를 쉼표로 구분하여 선언할 수 있습니다.

```swift
func makePair<First, Second>(
    first: First,
    second: Second
) -> (First, Second) {
    (first, second)
}

let userRecord = makePair(first: 42, second: "김철수")
print("ID: \(userRecord.0), 이름: \(userRecord.1)")
```

실행 결과:

```text
ID: 42, 이름: 김철수
```

Swift에서는 타입 매개변수 이름을 지을 때 다음과 같은 관례를 따릅니다.

| 관례 이름 | 주로 쓰이는 맥락 | 예시 |
| :--- | :--- | :--- |
| `T`, `U`, `V` | 타입 간 특별한 의미 관계가 없을 때 | `swapTwoValues<T>`, `zip<T, U>` |
| `Element` | 컬렉션이나 컨테이너가 담는 원소 | `Array<Element>`, `Stack<Element>` |
| `Key`, `Value` | 키-값 쌍을 다루는 자료구조 | `Dictionary<Key, Value>` |
| `Wrapped` | 내부에 값을 감싸는 타입 | `Optional<Wrapped>` |
| `Success`, `Failure` | 성공/실패 결과를 표현하는 타입 | `Result<Success, Failure>` |

가능하면 `T`, `U`보다 역할이 드러나는 UpperCamelCase 이름(`Key`, `Element`, `Payload` 등)을 사용하는 것이 가독성에 유리합니다.

---

## 13.3 제네릭 타입: 구조체, 클래스, 열거형

함수뿐 아니라 구조체, 클래스, 열거형도 제네릭으로 정의할 수 있습니다. 가장 대표적인 예가 후입선출(LIFO) 자료구조인 **스택(Stack)**입니다.

```swift
struct Stack<Element> {
    private var items: [Element] = []

    var isEmpty: Bool {
        items.isEmpty
    }

    var count: Int {
        items.count
    }

    mutating func push(_ item: Element) {
        items.append(item)
    }

    mutating func pop() -> Element? {
        items.popLast()
    }

    func peek() -> Element? {
        items.last
    }
}

var history = Stack<String>()
history.push("홈")
history.push("상품 목록")
history.push("장바구니")

print("현재 화면:", history.peek() ?? "없음")
print("뒤로 가기:", history.pop() ?? "없음")
print("남은 개수:", history.count)
```

실행 결과:

```text
현재 화면: 장바구니
뒤로 가기: 장바구니
남은 개수: 2
```

### 제네릭 타입 확장하기(`extension`)

제네릭 타입을 `extension`으로 확장할 때는 타입 매개변수 목록(`<Element>`)을 다시 쓰지 않아도 됩니다. 원래 타입 정의에 있는 `Element`를 그대로 사용할 수 있습니다.

```swift
extension Stack {
    var topItem: Element? {
        items.isEmpty ? nil : items[items.count - 1]
    }
}

print("최상단 항목:", history.topItem ?? "없음")
```

> **참고**: Swift 표준 라이브러리의 `Optional<Wrapped>`와 `Result<Success, Failure>` 역시 제네릭 열거형입니다. 특히 `Result`는 14장의 에러 처리에서 자세히 다룹니다.

```swift
// 표준 라이브러리 Optional과 유사한 제네릭 열거형 예시
enum Box<Value> {
    case empty
    case filled(Value)

    func map<NewValue>(_ transform: (Value) -> NewValue) -> Box<NewValue> {
        switch self {
        case .empty:
            return .empty
        case .filled(let value):
            return .filled(transform(value))
        }
    }
}

let numberBox: Box<Int> = .filled(10)
let textBox = numberBox.map { "값은 \($0)입니다" }
print(textBox)
```

실행 결과:

```text
filled("값은 10입니다")
```

---

## 13.4 타입 제약(Type Constraints)과 `where` 절

제네릭 타입 `T`는 아무 타입이나 될 수 있기 때문에, 함수 내부에서 `T`에 대해 비교 연산(`==`, `<`)이나 특정 메서드를 호출하려면 컴파일러에게 **이 타입이 특정 프로토콜을 준수한다**는 보장을 주어야 합니다. 이것이 **타입 제약(Type Constraint)**입니다.

### 기본 타입 제약

배열에서 특정 값의 인덱스를 찾는 함수를 작성해 봅시다. `==` 연산자를 사용하려면 `T`가 `Equatable` 프로토콜을 준수해야 합니다.

```swift
func findIndex<T: Equatable>(of target: T, in array: [T]) -> Int? {
    for (index, value) in array.enumerated() where value == target {
        return index
    }
    return nil
}

let scores = [70, 85, 92, 100]
if let idx = findIndex(of: 92, in: scores) {
    print("92점의 인덱스: \(idx)")
}
```

실행 결과:

```text
92점의 인덱스: 2
```

만약 두 개 이상의 프로토콜을 동시에 요구하려면 `&`로 조합(Protocol Composition)합니다.

```swift
func printSortedUnique<T: Comparable & Hashable>(_ items: [T]) {
    let uniqueSorted = Set(items).sorted()
    print(uniqueSorted)
}

printSortedUnique([3, 1, 2, 3, 2, 4])
```

실행 결과:

```text
[1, 2, 3, 4]
```

### 제네릭 `where` 절과 문맥적 제약

제약 조건이 복잡해지거나 두 타입 사이의 관계를 표현해야 할 때는 **`where` 절**을 사용합니다.

```swift
func allItemsMatch<C1: Collection, C2: Collection>(
    _ first: C1,
    _ second: C2
) -> Bool where C1.Element == C2.Element, C1.Element: Equatable {
    guard first.count == second.count else { return false }
    return zip(first, second).allSatisfy { $0 == $1 }
}

print(allItemsMatch([1, 2, 3], [1, 2, 3]))
print(allItemsMatch(Array("abc"), ["a", "b", "c"])) // Character vs String은 컴파일 오류!
```

> **주의**: 위 마지막 줄의 `Array("abc")` 원소 타입은 `Character`이고 `["a", "b", "c"]`의 원소 타입은 `String`입니다. `where C1.Element == C2.Element` 조건 덕분에 런타임이 아닌 컴파일 단계에서 불일치를 즉시 잡아냅니다.

특정 조건을 만족할 때만 확장 메서드를 제공하는 **조건부 확장**도 매우 자주 쓰이는 패턴입니다.

```swift
extension Stack where Element: Equatable {
    func contains(_ item: Element) -> Bool {
        for element in items where element == item {
            return true
        }
        return false
    }
}

var numbers = Stack<Int>()
numbers.push(10)
numbers.push(20)
print("20 포함 여부:", numbers.contains(20))
```

실행 결과:

```text
20 포함 여부: true
```

---

## 13.5 프로토콜의 연관 타입(`associatedtype`)

제네릭 함수나 구조체는 `<T>`로 타입 매개변수를 받지만, **프로토콜**은 제네릭 매개변수 문법 대신 **`associatedtype`(연관 타입)**을 사용하여 채택하는 쪽이 실제 타입을 결정하도록 설계합니다.

```swift
protocol Container {
    associatedtype Item
    var count: Int { get }
    mutating func append(_ item: Item)
    subscript(i: Int) -> Item { get }
}
```

이제 `Stack`이 `Container`를 채택하도록 확장해 봅시다. Swift 컴파일러는 `Stack`의 메서드 시그니처를 보고 `Item`이 `Element`임을 자동으로 추론하므로 `typealias Item = Element`를 생략할 수 있습니다.

```swift
extension Stack: Container {
    mutating func append(_ item: Element) {
        push(item)
    }

    subscript(i: Int) -> Element {
        items[i]
    }
}
```

연관 타입에도 타입 제약을 걸 수 있으며, Swift 5.7 이후(Swift 6 포함)에는 **주 연관 타입(Primary Associated Type)**을 프로토콜 이름 뒤의 꺾쇠괄호에 선언할 수 있습니다.

```swift
protocol Repository<Model> {
    associatedtype Model: Identifiable
    func find(id: Model.ID) -> Model?
    func save(_ model: Model)
}
```

주 연관 타입을 선언해 두면 호출부에서 `some Repository<User>`나 `any Repository<User>`처럼 훨씬 간결하게 표현할 수 있어 API 가독성이 크게 향상됩니다.

---

## 13.6 Opaque 타입(`some`)과 Boxed 프로토콜 타입(`any`)

프로토콜을 함수의 반환 타입이나 변수 타입으로 사용할 때, 특히 연관 타입(`associatedtype`)이나 `Self` 요구 사항이 있는 프로토콜을 다룰 때는 `some`과 `any`의 차이를 정확히 이해해야 합니다.

### Opaque 타입: `some` (구체 타입은 숨기되, 컴파일러는 안다)

**Opaque 타입(`some Protocol`)**은 함수가 특정 프로토콜을 준수하는 **단 하나의 구체 타입**을 반환한다는 사실을 약속합니다. 호출자는 실제 구체 타입이 무엇인지 알 수 없지만, 컴파일러는 정확한 구체 타입을 알고 있어 성능 손실이 없고 `Equatable` 같은 타입 동일성 검사도 가능합니다.

```swift
protocol Shape {
    func draw() -> String
}

struct Circle: Shape {
    var radius: Double
    func draw() -> String { "원(반지름: \(radius))" }
}

struct Rectangle: Shape {
    var width: Double
    var height: Double
    func draw() -> String { "사각형(\(width)x\(height))" }
}

func makeDefaultShape() -> some Shape {
    Circle(radius: 10)
}

let shape = makeDefaultShape()
print(shape.draw())
```

실행 결과:

```text
원(반지름: 10.0)
```

SwiftUI의 `var body: some View`가 바로 Opaque 반환 타입의 가장 유명한 활용 사례입니다. 뷰 계층의 복잡한 중첩 타입을 개발자에게 일일이 적게 하지 않으면서도 컴파일러는 정확한 타입 트리를 유지하여 빠르게 렌더링합니다.

매개변수 위치에 쓴 `some`은 제네릭의 간결한 축약 문법입니다. 아래 두 함수는 완전히 동일한 의미를 갖습니다.

```swift
func renderGeneric<S: Shape>(_ shape: S) {
    print("렌더링:", shape.draw())
}

func renderOpaque(_ shape: some Shape) {
    print("렌더링:", shape.draw())
}
```

### Boxed 프로토콜 타입: `any` (서로 다른 구체 타입을 한데 담다)

`some Shape`는 반드시 **단 하나의 구체 타입**만 반환해야 하므로, 조건문에 따라 `Circle`과 `Rectangle`을 번갈아 반환하면 컴파일 오류가 발생합니다. 또한 배열 안에 `Circle`과 `Rectangle`을 섞어 담을 수도 없습니다.

이처럼 **서로 다른 구체 타입을 런타임에 유연하게 다루어야 할 때**는 **`any` 키워드(Boxed 프로토콜 타입, Existential 타입)**를 사용합니다.

```swift
func makeShape(isRound: Bool) -> any Shape {
    if isRound {
        return Circle(radius: 5)
    } else {
        return Rectangle(width: 4, height: 6)
    }
}

let canvas: [any Shape] = [
    Circle(radius: 3),
    Rectangle(width: 10, height: 2),
    makeShape(isRound: true)
]

for item in canvas {
    print(item.draw())
}
```

실행 결과:

```text
원(반지름: 3.0)
사각형(10.0x2.0)
원(반지름: 5.0)
```

### 제네릭(`<T: P>`) vs Opaque(`some P`) vs Boxed(`any P`) 비교

| 구분 | 제네릭 (`<T: P>`) | Opaque (`some P`) | Boxed (`any P`) |
| :--- | :--- | :--- | :--- |
| 구체 타입 결정 주체 | 호출자(Caller) | 구현부(Callee) — 반환 위치 기준 | 런타임에 변경 가능 |
| 혼합 컬렉션 가능 여부 | 불가 | 불가 (단일 구체 타입) | 가능 (`[any P]`) |
| 컴파일 타임 타입 정보 | 보존됨 | 보존됨 | 지워짐(타입 소거, Existential Box) |
| 런타임 성능 | 정적 디스패치 / 특수화 유리 | 정적 디스패치 / 특수화 유리 | 동적 디스패치 / 박싱 오버헤드 가능 |
| 권장 사용 상황 | 재사용 알고리즘, 데이터 구조 | 반환 타입 은닉, SwiftUI `body` | 서로 다른 구현체를 배열에 저장, 플러그인 |

> **팁**: Swift 6에서는 가능한 한 `some`과 제네릭을 먼저 선택하고, 서로 다른 구체 타입을 하나의 컬렉션에 담거나 런타임에 타입이 바뀌어야 하는 경우에만 `any`를 사용하는 것이 권장 관례입니다.

---

## 13.7 실전 제네릭 패턴: 타입 안전한 API 응답 래퍼

실무 네트워크 계층에서는 모든 서버 응답이 공통 메타데이터(`statusCode`, `message`)와 가변적인 데이터(`payload`)를 갖는 경우가 많습니다. 제네릭과 타입 제약을 조합하면 깔끔하고 타입 안전한 모델을 만들 수 있습니다.

```swift
struct User: Equatable {
    let id: Int
    let name: String
}

struct APIResponse<Payload> {
    let statusCode: Int
    let message: String
    let payload: Payload?

    var isSuccess: Bool {
        (200..<300).contains(statusCode)
    }

    func map<NewPayload>(_ transform: (Payload) -> NewPayload) -> APIResponse<NewPayload> {
        APIResponse<NewPayload>(
            statusCode: statusCode,
            message: message,
            payload: payload.map(transform)
        )
    }
}

let userResponse = APIResponse(
    statusCode: 200,
    message: "OK",
    payload: User(id: 1, name: "이영희")
)

let greetingResponse = userResponse.map { "\($0.name)님 환영합니다." }
print(greetingResponse.isSuccess, greetingResponse.payload ?? "")
```

실행 결과:

```text
true 이영희님 환영합니다.
```

이처럼 `map` 같은 변환 메서드를 제네릭으로 설계하면 `APIResponse`의 구조를 유지한 채 내부 데이터 타입만 안전하게 바꿀 수 있습니다. 또한 컴파일러는 제네릭 코드에 대해 **특수화(Specialization)** 최적화를 수행하여, 실제 사용되는 타입(`User`, `String` 등)마다 최적화된 기계어를 생성해 런타임 성능을 높입니다.

---

## 요약

- **제네릭(Generics)**은 코드 중복을 없애면서 컴파일 타임 타입 안전성을 유지하는 Swift의 핵심 기능입니다.
- 함수뿐 아니라 구조체, 클래스, 열거형, `extension`에서도 제네릭을 활용할 수 있으며, `Element`, `Key`, `Value`처럼 역할이 드러나는 타입 매개변수 이름을 권장합니다.
- **타입 제약(`T: Equatable`)**과 **`where` 절**을 사용하면 특정 프로토콜을 준수하거나 연관 타입 조건을 만족하는 타입만 허용할 수 있습니다.
- 프로토콜에서는 `<T>` 대신 **`associatedtype`**으로 연관 타입을 선언하며, 주 연관 타입(`protocol Repository<Model>`)을 사용하면 API 표현력이 높아집니다.
- **`some`(Opaque 타입)**은 구체 타입을 호출자에게 숨기면서도 컴파일러에게 타입 동일성을 유지시키고, **`any`(Boxed 프로토콜 타입)**은 서로 다른 구체 타입을 한 컬렉션이나 변수에 담아 런타임에 유연하게 다룰 때 사용합니다.

---

## 연습문제

1. 두 개의 값을 받아 배열로 묶어 반환하는 제네릭 함수 `pairToArray<T>(_ first: T, _ second: T) -> [T]`를 작성하고, `Int`와 `String`으로 각각 호출해 보세요.
2. 본문의 `Stack<Element>`에 모든 요소를 역순으로 뒤집어 새 `Stack<Element>`를 반환하는 `reversed() -> Stack<Element>` 메서드를 추가해 보세요.
3. `Collection`을 확장하여 `Element`가 `Comparable`을 준수할 때 최솟값과 최댓값을 튜플 `(min: Element, max: Element)?`로 반환하는 `minMax()` 메서드를 작성해 보세요.
4. `associatedtype Output`을 갖는 `Transformer` 프로토콜을 정의하고, 문자열을 정수로 바꾸는 `StringToIntTransformer`와 정수를 두 배로 만드는 `DoubleTransformer`를 구현해 보세요.
5. `Shape` 프로토콜 예제를 활용하여 `Circle`과 `Rectangle`을 함께 담는 `[any Shape]` 배열에서 모든 도형의 이름을 출력하는 함수를 작성하고, `some Shape`를 반환하는 함수와 어떤 차이가 있는지 한 문장으로 설명해 보세요.

---

📖 [◀ 이전: 12장. 프로토콜과 익스텐션](ch12-프로토콜과익스텐션.md) | [목차](00-목차.md) | [다음: 14장. 에러 처리(throws와 Result) ▶](ch14-에러처리.md)
