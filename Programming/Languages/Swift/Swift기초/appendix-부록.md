# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 커맨드라인 메모 관리 앱](ch18-실전프로젝트메모관리앱.md) | [목차](00-목차.md)

---

이 부록에서는 Swift 6 핵심 문법을 빠르게 찾아볼 수 있는 치트시트, 값 타입과 참조 타입의 비교표, 자주 쓰는 표준 라이브러리 프로토콜 정리, 그리고 학습을 이어갈 수 있는 공식 참고 자료를 모았습니다.

---

## A.1 Swift 6 문법 치트시트

### 변수, 상수, 기본 타입

```swift
let constantValue: Int = 42          // 불변 상수(변경 불가)
var mutableValue = "안녕하세요"       // 가변 변수(타입 추론: String)
let pi: Double = 3.14159
let isActive: Bool = true
let message = "값은 \(constantValue)입니다." // 문자열 보간
```

### 컬렉션

```swift
var numbers: [Int] = [1, 2, 3]
numbers.append(4)

var uniqueTags: Set<String> = ["swift", "cli"]
uniqueTags.insert("ios")

var scores: [String: Int] = ["민수": 95, "지연": 88]
scores["서준"] = 91
```

### 제어문과 패턴 매칭

```swift
if let value = Int("123") {
    print(value)
}

guard let first = numbers.first else {
    fatalError("빈 배열")
}

switch first {
case 1:
    print("하나")
case 2...10:
    print("둘 이상 열 이하")
default:
    print("기타")
}

for item in numbers where item % 2 == 0 {
    print(item)
}
```

### 옵셔널(Optional) 처리

```swift
var nickname: String? = nil
let display = nickname ?? "익명"       // Nil-Coalescing
let upper = nickname?.uppercased()    // Optional Chaining

if let nickname {                     // 축약 옵셔널 바인딩(Swift 5.7+)
    print(nickname)
}
```

### 함수와 클로저

```swift
func greet(to name: String, from sender: String = "시스템") -> String {
    "\(sender): \(name)님, 반갑습니다."
}

let doubled = [1, 2, 3].map { $0 * 2 }
let evens = [1, 2, 3, 4].filter { $0.isMultiple(of: 2) }
let total = [1, 2, 3, 4].reduce(0, +)
```

### 열거형, 구조체, 클래스

```swift
enum LoadState<Value> {
    case idle
    case loading
    case success(Value)
    case failure(Error)
}

struct Point {
    var x: Double
    var y: Double
    mutating func moveBy(dx: Double, dy: Double) {
        x += dx
        y += dy
    }
}

final class Session {
    let id: String
    weak var delegate: AnyObject?
    init(id: String) { self.id = id }
}
```

### 에러 처리와 동시성

```swift
enum AppError: Error {
    case invalidInput
}

func parse(_ text: String) throws -> Int {
    guard let value = Int(text) else { throw AppError.invalidInput }
    return value
}

func fetchData() async throws -> String {
    try await Task.sleep(for: .milliseconds(100))
    return "완료"
}

actor Counter {
    private var count = 0
    func increment() { count += 1 }
    func value() -> Int { count }
}
```

### SPM 자주 쓰는 명령어

| 명령어 | 설명 |
| --- | --- |
| `swift package init --type executable` | 실행형 패키지 생성 |
| `swift package init --type library` | 라이브러리 패키지 생성 |
| `swift build` | 디버그 빌드 |
| `swift build -c release` | 릴리스 최적화 빌드 |
| `swift run` | 실행 타깃 빌드 및 실행 |
| `swift test` | 전체 테스트 실행(Swift Testing / XCTest) |
| `swift package update` | 의존성 패키지 업데이트 |

---

## A.2 값 타입 vs 참조 타입 요약

Swift 타입을 설계할 때 가장 먼저 결정해야 할 기준은 "복사할 것인가, 공유할 것인가"입니다.

| 비교 항목 | 값 타입 (`struct`, `enum`, 튜플) | 참조 타입 (`class`, `actor`) |
| --- | --- | --- |
| 대입·전달 방식 | 값 복사(Copy-on-Write 적용) | 참조(포인터) 공유 |
| 주요 저장 위치 | 주로 스택(또는 인라인) | 힙(Heap) |
| 메모리 관리 | 스코프 종료 시 자동 해제 | ARC 참조 카운팅(`class`, `actor`) |
| 상속 | 불가(프로토콜 채택으로 대체) | `class`만 가능(`actor`는 불가) |
| 디이니셜라이저(`deinit`) | 없음 | 있음 |
| 메서드에서 프로퍼티 수정 | `mutating` 키워드 필요 | 키워드 불필요 |
| 기본 이니셜라이저 | Memberwise `init` 자동 생성(`struct`) | 직접 작성(기본값 없을 때) |
| `===` 항등 연산자 | 사용 불가 | 사용 가능(`class` 등) |
| `Sendable` 안전성 | 내부가 `Sendable`이면 기본 안전 | 가변 `class`는 위험, `actor`는 안전 |
| 권장 용도 | 데이터 모델, DTO, 좌표, 설정 값 | 정체성(Identity) 공유, UI 뷰모델, 수명 관리 |

> **팁**: Swift에서는 **기본 선택지를 `struct`로 두고**, 상속·참조 공유·`deinit`·Objective-C 상호운용성이 꼭 필요할 때만 `class`를, 여러 비동기 작업이 공유하는 가변 상태를 보호해야 할 때는 `actor`를 선택하는 것이 가장 안전합니다.

---

## A.3 자주 쓰는 표준 프로토콜 정리

| 프로토콜 | 목적 | 자동 합성(Synthesis) 조건 |
| --- | --- | --- |
| `Equatable` | 동등성 비교(`==`, `!=`) | 모든 저장 프로퍼티/연관 값이 `Equatable`일 때 |
| `Hashable` | 해시값 생성(`Set`, `Dictionary` 키) | 모든 저장 프로퍼티/연관 값이 `Hashable`일 때 |
| `Comparable` | 크기 비교(`<`, `<=`, `>`, `>=`, 정렬) | 원시값 없는 `enum`만 자동, `struct`는 `<` 구현 |
| `Identifiable` | 고유 식별자(`var id: ID { get }`) 제공 | `id` 프로퍼티 선언 시 충족 |
| `Codable` | `Encodable & Decodable`(JSON 등 직렬화) | 모든 저장 프로퍼티가 `Codable`일 때 |
| `CaseIterable` | `enum`의 모든 케이스를 `allCases`로 열거 | 연관 값이 없는 `enum`일 때 |
| `CustomStringConvertible` | `String(describing:)`·`print` 출력 형식 지정 | `var description: String` 직접 구현 |
| `Error` | `throw` / `catch`에 사용할 에러 타입 표시 | 별도 요구 메서드 없음 |
| `Sendable` | 동시성 격리 경계를 안전하게 넘을 수 있음을 보장 | 값 타입·`actor`는 조건 충족 시 자동 준수 |
| `Sequence` / `Collection` | `for-in` 순회 및 인덱스 접근 | `IteratorProtocol` 또는 인덱스·서브스크립트 구현 |
| `AsyncSequence` | `for await` 비동기 순회 | `AsyncIteratorProtocol` 구현 |

### `Codable` 커스텀 키 매핑 예시

JSON 키가 스네이크 케이스(`user_name`)이고 Swift 프로퍼티가 카멜 케이스(`userName`)일 때는 `CodingKeys`를 정의하거나 `JSONDecoder.keyDecodingStrategy = .convertFromSnakeCase`를 사용합니다.

```swift
struct Account: Codable {
    let id: Int
    let userName: String

    enum CodingKeys: String, CodingKey {
        case id
        case userName = "user_name"
    }
}
```

---

## A.4 참고 자료

### 공식 문서 및 언어 가이드

- **The Swift Programming Language (TSPL)**: <https://docs.swift.org/swift-book/documentation/the-swift-programming-language/> — Swift 공식 언어 레퍼런스(최신 Swift 6 반영).
- **Swift.org**: <https://www.swift.org/> — Linux/Windows 툴체인 다운로드, 뉴스, 공식 블로그.
- **Swift Evolution**: <https://www.swift.org/swift-evolution/> — Swift의 언어 변경 제안서(SE) 모음.
- **Swift Concurrency Migration Guide**: <https://www.swift.org/migration/documentation/migrationguide/> — Swift 5에서 Swift 6 엄격한 동시성으로 옮길 때의 공식 가이드.
- **Swift Testing Documentation**: <https://swiftpackageindex.com/apple/swift-testing/main/documentation/testing> — 17장에서 다룬 Swift Testing 공식 문서.

### 주요 오픈소스 패키지 및 커뮤니티

- **Swift Package Index**: <https://swiftpackageindex.com/> — Swift 패키지 검색 및 호환성(Swift 버전, 플랫폼) 확인.
- **swift-argument-parser**: <https://github.com/apple/swift-argument-parser> — Apple 공식 CLI 인수 파서.
- **Swift Forums**: <https://forums.swift.org/> — 언어 설계 논의 및 질문/답변 커뮤니티.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 커맨드라인 메모 관리 앱](ch18-실전프로젝트메모관리앱.md) | [목차](00-목차.md)
