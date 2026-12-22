# 15장. ARC와 메모리 관리

📖 [◀ 이전: 14장. 에러 처리(throws와 Result)](ch14-에러처리.md) | [목차](00-목차.md) | [다음: 16장. 동시성 프로그래밍(async/await와 Actor) ▶](ch16-동시성프로그래밍.md)

---

Swift는 **ARC(Automatic Reference Counting, 자동 참조 카운팅)**를 사용하여 앱의 메모리 사용량을 추적하고 관리합니다. 개발자가 직접 `malloc`/`free`를 호출할 필요가 없으며, 런타임에 불규칙하게 멈추는 가비지 컬렉터(Garbage Collector)도 쓰지 않습니다. 대신 컴파일러가 **클래스(참조 타입)** 인스턴스에 대한 참조 횟수를 세는 코드를 적절한 위치에 자동으로 삽입하여, 더 이상 아무도 사용하지 않는 인스턴스를 즉시 메모리에서 해제합니다.

> **참고**: ARC는 오직 **참조 타입(`class`)**과 클로저에만 적용됩니다. 구조체(`struct`)와 열거형(`enum`) 같은 값 타입은 복사되어 전달되므로 참조 카운트로 관리하지 않습니다.

이 장에서는 ARC의 동작 원리를 이해하고, 메모리 누수의 가장 흔한 원인인 **강한 참조 순환(Strong Reference Cycle)**을 `weak`, `unowned`, 그리고 클로저 캡처 리스트(`[weak self]`)로 해결하는 방법을 배웁니다.

---

## 15.1 ARC(Automatic Reference Counting)란?

클래스 인스턴스를 새로 생성하면 ARC는 그 인스턴스를 위한 메모리를 힙(Heap) 영역에 할당합니다. 그리고 이 인스턴스를 가리키는 상수, 변수, 프로퍼티가 하나 생길 때마다 **참조 카운트(Reference Count, RC)**를 1씩 증가시킵니다. 반대로 참조가 끊어지거나 스코프를 벗어나면 RC를 1씩 감소시키다가, **RC가 `0`이 되는 순간 `deinit`을 호출하고 메모리를 해제**합니다.

```swift
final class Person {
    let name: String

    init(name: String) {
        self.name = name
        print("\(name) 초기화 완료")
    }

    deinit {
        print("\(name) 메모리 해제 완료")
    }
}

var ref1: Person?
var ref2: Person?
var ref3: Person?

ref1 = Person(name: "김민수")   // RC = 1
ref2 = ref1                    // RC = 2
ref3 = ref1                    // RC = 3

ref1 = nil                     // RC = 2
ref2 = nil                     // RC = 1
print("아직 ref3가 살아 있습니다.")
ref3 = nil                     // RC = 0 -> deinit 호출!
```

실행 결과:

```text
김민수 초기화 완료
아직 ref3가 살아 있습니다.
김민수 메모리 해제 완료
```

`ref1`과 `ref2`를 `nil`로 만들어도 `ref3`가 여전히 **강한 참조(Strong Reference)**를 유지하고 있으므로 인스턴스는 해제되지 않습니다. 마지막 참조인 `ref3`까지 `nil`이 되어 RC가 `0`이 되자마자 `deinit`이 실행됩니다.

### ARC vs 가비지 컬렉션(GC)

| 비교 항목 | Swift ARC | 가비지 컬렉션(GC, Java·Go 등) |
| :--- | :--- | :--- |
| 결정 시점 | 컴파일 타임에 retain/release 삽입 | 런타임에 주기적으로 메모리 스캔 |
| 해제 타이밍 | RC가 `0`이 되는 즉시 결정론적 해제 | GC 실행 주기에 따라 비결정론적 해제 |
| 순환 참조 처리 | 개발자가 `weak`/`unowned`로 끊어야 함 | 도달 가능성(Reachability) 검사로 자동 수거 |
| 런타임 지연 | 예측 가능하고 STW(Stop-the-World) 없음 | 대량 회수 시 미세한 일시 정지 가능 |

---

## 15.2 강한 참조 순환(Strong Reference Cycle)

ARC는 매우 똑똑하지만, **두 인스턴스가 서로를 강한 참조로 가리키고 있으면** 문제가 발생합니다. 외부 변수에서 두 인스턴스를 모두 `nil`로 바꾸더라도 서로가 서로의 RC를 `1`로 붙들고 있기 때문에 RC가 영원히 `0`이 되지 않습니다. 이것이 **강한 참조 순환(Strong Reference Cycle)**이며, 결국 메모리 누수(Memory Leak)로 이어집니다.

```swift
final class Resident {
    let name: String
    var apartment: LeakyApartment?

    init(name: String) {
        self.name = name
    }

    deinit {
        print("\(name) 해제")
    }
}

final class LeakyApartment {
    let unit: String
    var tenant: Resident?

    init(unit: String) {
        self.unit = unit
    }

    deinit {
        print("아파트 \(unit) 해제")
    }
}

var minsu: Resident? = Resident(name: "김민수")
var unit4A: LeakyApartment? = LeakyApartment(unit: "4A")

minsu?.apartment = unit4A     // Resident -> Apartment (강한 참조)
unit4A?.tenant = minsu        // Apartment -> Resident (강한 참조)

minsu = nil                   // Resident RC는 여전히 1 (Apartment가 잡고 있음)
unit4A = nil                  // Apartment RC는 여전히 1 (Resident가 잡고 있음)
print("두 변수를 nil로 만들었지만 deinit이 호출되지 않았습니다.")
```

실행 결과:

```text
두 변수를 nil로 만들었지만 deinit이 호출되지 않았습니다.
```

두 인스턴스에 접근할 수 있는 외부 변수는 이제 하나도 없지만, 메모리에서는 영원히 사라지지 않습니다. 이 구조를 그림으로 비교하면 다음과 같습니다.

![ARC 순환 참조와 weak 참조](images/ch15-arc-retain-cycle.svg)

---

## 15.3 약한 참조(`weak`)로 순환 끊기

**약한 참조(`weak`)**는 대상 인스턴스를 가리키지만 **참조 카운트를 증가시키지 않습니다**. 따라서 참조하던 인스턴스가 메모리에서 해제되면 ARC가 해당 `weak` 변수를 자동으로 **`nil`**로 바꿔 줍니다.

자동으로 `nil`이 되어야 하므로 `weak` 참조에는 두 가지 문법 규칙이 있습니다.

1. 반드시 **옵셔널 타입(`?`)**이어야 합니다.
2. 상수(`let`)가 아닌 **변수(`var`)**로 선언해야 합니다.

앞선 `LeakyApartment`의 `tenant` 프로퍼티를 `weak var`로 바꾸기만 하면 순환 참조가 깔끔하게 끊어집니다.

```swift
final class Person {
    let name: String
    var apartment: Apartment?

    init(name: String) {
        self.name = name
    }

    deinit {
        print("\(name) 메모리 해제 완료")
    }
}

final class Apartment {
    let unit: String
    weak var tenant: Person?  // 약한 참조: RC를 증가시키지 않음

    init(unit: String) {
        self.unit = unit
    }

    deinit {
        print("아파트 \(unit) 메모리 해제 완료")
    }
}

var john: Person? = Person(name: "홍길동")
var unit101: Apartment? = Apartment(unit: "101호")

john?.apartment = unit101
unit101?.tenant = john

john = nil      // Person의 RC가 0이 되어 즉시 해제 -> unit101?.tenant는 자동 nil
unit101 = nil   // Apartment의 RC도 0이 되어 즉시 해제
```

실행 결과:

```text
홍길동 메모리 해제 완료
아파트 101호 메모리 해제 완료
```

---

## 15.4 미소유 참조(`unowned`)의 개념과 선택 기준

**미소유 참조(`unowned`)** 역시 `weak`와 마찬가지로 참조 카운트를 증가시키지 않습니다. 다만 `weak`와 달리 **참조 대상이 항상 존재한다(수명이 같거나 더 길다)**고 가정하므로, 기본적으로 옵셔널이 아닌 상수(`let`)로 선언할 수 있습니다.

예를 들어 **신용카드(`CreditCard`)**는 항상 **고객(`Customer`)**이 있어야만 존재할 수 있고, 고객은 카드를 없을 수도 있습니다. 이 경우 `CreditCard` 쪽에서 `unowned let customer: Customer`를 사용합니다.

```swift
final class Customer {
    let name: String
    var card: CreditCard?

    init(name: String) {
        self.name = name
    }

    deinit {
        print("고객 \(name) 해제")
    }
}

final class CreditCard {
    let number: UInt64
    unowned let customer: Customer  // 고객 없이 카드는 존재할 수 없음

    init(number: UInt64, customer: Customer) {
        self.number = number
        self.customer = customer
    }

    deinit {
        print("카드 #\(number) 해제")
    }
}

var customer: Customer? = Customer(name: "이영희")
customer?.card = CreditCard(number: 1234_5678_9012_3456, customer: customer!)

customer = nil
```

실행 결과:

```text
고객 이영희 해제
카드 #1234567890123456 해제
```

> **주의**: 이미 해제된 인스턴스를 가리키는 `unowned` 참조에 접근하면 **런타임 크래시**가 발생합니다. 수명 관계를 100% 보장하기 어렵다면 안전하게 `weak`를 선택하세요.

### `strong` vs `weak` vs `unowned` 비교

| 참조 종류 | RC 증가 여부 | 옵셔널 필수 여부 | 대상 해제 시 동작 | 대표 사용 사례 |
| :--- | :--- | :--- | :--- | :--- |
| `strong` (기본) | 증가함 (+1) | 아니오 | 대상이 해제되지 않도록 유지 | 부모가 자식을 소유할 때 |
| `weak` | 증가 안 함 | 예 (`var` + `?`) | 자동으로 `nil` 설정 | Delegate, 두 객체가 독립적 수명 |
| `unowned` | 증가 안 함 | 아니오 (`let` 가능) | 접근 시 런타임 크래시 | 자식이 부모보다 오래 살 수 없을 때 |

---

## 15.5 클로저에서의 강한 참조 순환과 캡처 리스트

실무에서 가장 자주 마주치는 메모리 누수는 클래스 간 참조보다 **클로저가 `self`를 강하게 캡처하는 경우**입니다. 클래스 인스턴스가 클로저를 프로퍼티로 저장하고 있고, 그 클로저 내부에서 `self`의 프로퍼티나 메서드에 접근하면 순환 참조가 만들어집니다.

```swift
final class HTMLElement {
    let name: String
    let text: String?

    lazy var asHTML: () -> String = { [weak self] in
        guard let self else { return "" }
        if let text = self.text {
            return "<\(self.name)>\(text)</\(self.name)>"
        } else {
            return "<\(self.name) />"
        }
    }

    init(name: String, text: String? = nil) {
        self.name = name
        self.text = text
    }

    deinit {
        print("\(name) 요소 메모리 해제 완료")
    }
}

var heading: HTMLElement? = HTMLElement(name: "h1", text: "안녕하세요")
print(heading?.asHTML() ?? "")
heading = nil
```

실행 결과:

```text
<h1>안녕하세요</h1>
h1 요소 메모리 해제 완료
```

위 코드에서 주목할 부분은 **캡처 리스트(`[weak self]`)**입니다.

- `[weak self]`는 클로저가 `self`를 약한 참조로 붙잡도록 지정합니다.
- 클로저가 실행되는 시점에는 `self`가 이미 해제되어 `nil`일 수 있으므로, Swift 5.7 이후 표준 축약 문법인 **`guard let self else { return "" }`**로 안전하게 언래핑합니다.
- 만약 `[weak self]`를 빼고 작성했다면 `heading = nil`을 실행해도 `h1 요소 메모리 해제 완료`가 출력되지 않고 메모리가 누수됩니다.

> **참고**: 클로저가 `self`의 수명을 절대 넘어서지 않는다면 `[unowned self]`를 쓸 수도 있지만, 비동기 작업이나 콜백처럼 실행 시점이 늦어질 수 있는 클로저에서는 항상 `[weak self]`가 안전합니다.

---

## 15.6 메모리 누수 탐지와 실무 습관

ARC로 인한 메모리 누수를 예방하고 찾는 실무 원칙은 다음과 같습니다.

1. **Delegate 패턴에는 항상 `weak`를 사용하세요.** 프로토콜을 `protocol MyDelegate: AnyObject`로 선언해 클래스 전용으로 제한한 뒤, `weak var delegate: MyDelegate?`로 선언합니다.
2. **이스케이핑(`@escaping`) 클로저에서 `self`를 캡처할 때는 습관적으로 캡처 리스트를 점검하세요.** 특히 타이머, 알림(`NotificationCenter`), 네트워크 콜백이 흔한 원인입니다.
3. **`deinit` 로그를 적극 활용하세요.** 화면(ViewController 등)이나 주요 서비스 객체가 닫힐 때 `deinit`이 실제로 불리는지 확인하는 것만으로도 대부분의 누수를 초기에 발견할 수 있습니다.
4. **도구를 활용하세요.** Xcode의 **Debug Memory Graph** 버튼이나 Instruments의 **Leaks** 템플릿을 사용하면 어떤 객체가 강한 참조를 붙잡고 있는지 시각적으로 추적할 수 있습니다.

```swift
protocol DownloadDelegate: AnyObject {
    func downloadDidFinish(fileName: String)
}

final class Downloader {
    weak var delegate: DownloadDelegate?

    func start(fileName: String) {
        print("\(fileName) 다운로드 완료")
        delegate?.downloadDidFinish(fileName: fileName)
    }
}
```

---

## 요약

- **ARC(Automatic Reference Counting)**는 클래스 인스턴스의 참조 카운트(RC)를 컴파일 타임에 관리하여 RC가 `0`이 되는 즉시 `deinit`을 호출하고 메모리를 해제합니다.
- 두 인스턴스(또는 인스턴스와 클로저)가 서로를 강한 참조로 가리키면 RC가 `0`이 되지 않아 **강한 참조 순환(메모리 누수)**이 발생합니다.
- **`weak`** 참조는 RC를 증가시키지 않으며 대상이 해제되면 자동으로 `nil`이 되므로 항상 옵셔널 변수(`var`)로 선언합니다.
- **`unowned`** 참조는 RC를 증가시키지 않지만 옵셔널이 아니며, 대상이 해제된 뒤 접근하면 런타임 크래시가 발생합니다.
- 클로저가 `self`를 참조해 순환을 만들 때는 캡처 리스트 **`[weak self]`**와 `guard let self else { return }` 패턴으로 안전하게 해결합니다.

---

## 연습문제

1. 본문의 `Person`과 `Apartment` 예제에서 `weak var tenant`를 일반 `var tenant`로 바꾼 뒤 실행해 보고, `deinit` 출력이 어떻게 달라지는지 확인해 보세요.
2. `weak` 참조를 `let`이나 논옵셔널(`Person`)로 선언했을 때 어떤 컴파일 오류가 발생하는지 확인하고 이유를 설명해 보세요.
3. `BlogPost`와 `Author` 클래스를 설계하세요. 작가는 여러 개의 글을 가질 수 있고(`posts: [BlogPost]`), 각 글은 작성자(`author`)를 참조합니다. 순환 참조가 생기지 않도록 적절한 키워드(`weak` 또는 `unowned`)를 선택해 구현하고 `deinit`이 모두 호출되는지 확인하세요.
4. `TimerService` 클래스가 `var onTick: (() -> Void)?` 클로저 프로퍼티를 갖고 있으며, `configure()` 메서드에서 `onTick` 클로저가 `self.tickCount`를 출력하도록 구현하세요. `[weak self]` 없이 작성했을 때와 넣었을 때의 `deinit` 결과를 비교해 보세요.
5. Delegate 패턴에서 `weak var delegate`를 선언하려면 왜 프로토콜에 `: AnyObject` 제약이 필요한지 한 문장으로 설명해 보세요.

---

📖 [◀ 이전: 14장. 에러 처리(throws와 Result)](ch14-에러처리.md) | [목차](00-목차.md) | [다음: 16장. 동시성 프로그래밍(async/await와 Actor) ▶](ch16-동시성프로그래밍.md)
