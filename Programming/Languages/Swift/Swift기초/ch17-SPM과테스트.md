# 17장. Swift Package Manager와 테스트

📖 [◀ 이전: 16장. 동시성 프로그래밍(async/await와 Actor)](ch16-동시성프로그래밍.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 커맨드라인 메모 관리 앱 ▶](ch18-실전프로젝트메모관리앱.md)

---

단일 파일 스크립트로 문법을 연습하는 단계를 넘어서면, 코드를 모듈로 나누고, 외부 라이브러리를 안전하게 가져오고, 자동으로 검증하는 테스트를 작성하는 능력이 필요합니다. Swift 생태계에서는 이를 위한 공식 도구로 **Swift Package Manager(SPM)**를 제공합니다. 또한 Swift 6부터는 기존의 `XCTest`와 더불어 훨씬 현대적이고 표현력이 뛰어난 **Swift Testing** 프레임워크가 툴체인에 기본 포함되었습니다.

이 장에서는 SPM으로 패키지를 생성하고 빌드하는 방법, `Package.swift` 매니페스트의 구조, 외부 의존성 관리, 그리고 Swift Testing으로 단위 테스트와 비동기 테스트를 작성하는 방법을 차례대로 익힙니다.

---

## 17.1 Swift Package Manager(SPM) 소개

SPM은 Swift 컴파일러와 함께 설치되는 공식 빌드 시스템이자 패키지 매니저입니다. macOS의 Xcode는 물론 Linux와 Windows에서도 동일한 명령어로 동작합니다.

| 작업 | 명령어 | 설명 |
| --- | --- | --- |
| 패키지 초기화 | `swift package init --type executable` | 실행 가능한 CLI 프로젝트 생성 |
| 라이브러리 초기화 | `swift package init --type library` | 재사용 가능한 라이브러리 생성 |
| 빌드 | `swift build` | 소스 컴파일(디버그 모드) |
| 릴리스 빌드 | `swift build -c release` | 최적화 빌드 |
| 실행 | `swift run` | 실행 타깃 빌드 및 실행 |
| 테스트 | `swift test` | 모든 테스트 타깃 실행 |
| 의존성 갱신 | `swift package update` | `Package.resolved` 최신화 |

### 새 패키지 생성하기

터미널에서 작업 디렉터리를 만들고 실행형 패키지를 초기화해 봅시다.

```text
$ mkdir NoteCoreDemo
$ cd NoteCoreDemo
$ swift package init --type executable
```

생성되는 기본 디렉터리 구조는 다음과 같습니다.

```text
NoteCoreDemo/
├── Package.swift
├── Sources/
│   └── NoteCoreDemo.swift
└── Tests/
    └── NoteCoreDemoTests/
        └── NoteCoreDemoTests.swift
```

라이브러리 코드와 실행 코드를 분리하면 **테스트하기 쉬운 구조**가 됩니다. `Sources/` 아래에 모듈별 폴더를 두는 것이 실무에서 가장 널리 쓰이는 구성입니다.

```text
NoteApp/
├── Package.swift
├── Sources/
│   ├── NoteCore/         # 비즈니스 로직(라이브러리 타깃)
│   │   └── Note.swift
│   └── NoteCLI/          # 입출력 및 진입점(실행 타깃)
│       └── main.swift
└── Tests/
    └── NoteCoreTests/    # NoteCore 검증 테스트
        └── NoteTests.swift
```

---

## 17.2 `Package.swift` 매니페스트 이해하기

`Package.swift`는 Swift 코드 자체로 작성하는 패키지 설정 파일입니다. 첫 줄의 주석(`// swift-tools-version: 6.0`)은 단순한 설명이 아니라 이 패키지가 사용할 SPM 버전과 기본 Swift 언어 모드를 지정하는 중요한 선언입니다.

```swift
// swift-tools-version: 6.0

import PackageDescription

let package = Package(
    name: "NoteApp",
    platforms: [
        .macOS(.v14)
    ],
    products: [
        .library(name: "NoteCore", targets: ["NoteCore"]),
        .executable(name: "note-cli", targets: ["NoteCLI"]),
    ],
    dependencies: [
        .package(
            url: "https://github.com/apple/swift-argument-parser",
            from: "1.5.0"
        )
    ],
    targets: [
        .target(
            name: "NoteCore",
            dependencies: []
        ),
        .executableTarget(
            name: "NoteCLI",
            dependencies: [
                "NoteCore",
                .product(name: "ArgumentParser", package: "swift-argument-parser"),
            ]
        ),
        .testTarget(
            name: "NoteCoreTests",
            dependencies: ["NoteCore"]
        ),
    ]
)
```

주요 항목의 역할은 다음과 같습니다.

- **`name`**: 패키지의 이름입니다.
- **`platforms`**: Apple 플랫폼의 최소 배포 버전을 지정합니다. Linux/Windows에서는 무시됩니다.
- **`products`**: 외부에 공개할 산출물입니다. `.library`는 다른 패키지가 import할 수 있고, `.executable`은 실행 바이너리를 만듭니다.
- **`dependencies`**: 이 패키지가 의존하는 외부 Git 저장소 목록입니다.
- **`targets`**: 컴파일되는 실제 모듈 단위입니다. 일반 모듈은 `.target`, 실행 파일은 `.executableTarget`, 테스트는 `.testTarget`으로 정의합니다.

> **참고**: `// swift-tools-version: 6.0`을 사용하면 Swift 6 언어 모드(엄격한 동시성 검사 포함)가 기본 적용됩니다. 기존 Swift 5 패키지를 단계적으로 옮길 때는 `swiftLanguageModes: [.v5]`를 지정할 수 있습니다.

---

## 17.3 의존성 관리와 버전 규칙

SPM은 **시맨틱 버저닝(Semantic Versioning, `MAJOR.MINOR.PATCH`)**을 기준으로 외부 패키지 버전을 해석합니다.

| 선언 방식 | 의미 | 허용 버전 예시 (`1.5.0` 기준) |
| --- | --- | --- |
| `from: "1.5.0"` | 다음 메이저 전까지 | `1.5.0` 이상 `2.0.0` 미만 |
| `.upToNextMinor(from: "1.5.0")` | 다음 마이너 전까지 | `1.5.0` 이상 `1.6.0` 미만 |
| `exact: "1.5.2"` | 정확히 해당 버전만 | `1.5.2` |
| `branch: "main"` | 특정 브랜치 추적 | 개발 중일 때만 권장 |

`swift build` 또는 `swift resolve`를 실행하면 해석된 정확한 커밋 해시와 버전이 **`Package.resolved`** 파일에 기록됩니다. 애플리케이션(실행 패키지)을 만들 때는 팀원 모두가 같은 버전으로 빌드하도록 `Package.resolved`를 Git 저장소에 함께 커밋하는 것이 일반적입니다.

### 로컬 패키지 참조하기

외부 Git 저장소 대신 내 컴퓨터의 다른 폴더에 있는 패키지를 바로 연결할 수도 있습니다.

```swift
dependencies: [
    .package(path: "../MySharedKit")
]
```

여러 CLI 도구나 앱이 공통 라이브러리를 공유할 때 유용합니다.

---

## 17.4 접근 제어와 모듈 경계

타깃이 분리되면 **접근 제어(access control)**가 본격적으로 작동합니다. Swift의 기본 접근 수준은 `internal`이므로, `NoteCore`의 타입을 `NoteCLI`나 `NoteCoreTests`에서 사용하려면 적절한 수준을 지정해야 합니다.

| 접근 수준 | 접근 가능 범위 |
| --- | --- |
| `open` | 다른 모듈에서도 접근·상속·오버라이드 가능(`class` 전용) |
| `public` | 다른 모듈에서 접근 가능(상속·오버라이드 불가) |
| `package` | 같은 패키지 내의 다른 타깃에서만 접근 가능 |
| `internal` | 같은 모듈(타깃) 내부에서만 접근 가능(기본값) |
| `fileprivate` | 같은 소스 파일 내부에서만 접근 가능 |
| `private` | 선언된 타입/스코프 내부에서만 접근 가능 |

`NoteCore`를 설계할 때 외부에 공개할 API는 `public`으로, 같은 패키지 내의 다른 타깃과만 공유할 도우미는 `package`로 선언하면 캡슐화가 깔끔해집니다.

```swift
// Sources/NoteCore/Calculator.swift
public struct DiscountCalculator: Sendable {
    public init() {}

    public func apply(rate: Double, to price: Int) -> Int {
        guard rate >= 0, rate <= 1, price >= 0 else {
            return price
        }
        return Int((Double(price) * (1.0 - rate)).rounded())
    }
}
```

테스트 타깃에서는 `import NoteCore`로 공개 API만 검증하거나, 내부 구현까지 테스트하고 싶을 때 `@testable import NoteCore`를 사용합니다.

---

## 17.5 Swift Testing으로 현대적인 테스트 작성하기

Swift 6 툴체인에 내장된 **Swift Testing**(`import Testing`)은 매크로 기반의 간결한 테스트 문법을 제공합니다. `XCTest`처럼 클래스를 상속하거나 메서드 이름을 `test`로 시작할 필요가 없습니다.

### 첫 번째 테스트 작성

```swift
// Tests/NoteCoreTests/DiscountCalculatorTests.swift
import Testing
@testable import NoteCore

@Suite("할인 계산기 테스트")
struct DiscountCalculatorTests {
    let calculator = DiscountCalculator()

    @Test("정상적인 20% 할인이 적용된다")
    func applyTwentyPercentDiscount() {
        let result = calculator.apply(rate: 0.2, to: 10_000)
        #expect(result == 8_000)
    }

    @Test("잘못된 할인율은 원래 가격을 그대로 반환한다")
    func invalidRateReturnsOriginalPrice() {
        #expect(calculator.apply(rate: -0.1, to: 10_000) == 10_000)
        #expect(calculator.apply(rate: 1.5, to: 10_000) == 10_000)
    }
}
```

터미널에서 `swift test`를 실행하면 다음과 같이 읽기 쉬운 결과가 출력됩니다.

```text
Test Suite 'All tests' started
◇ Suite "할인 계산기 테스트" started.
◇ Test "정상적인 20% 할인이 적용된다" started.
◇ Test "잘못된 할인율은 원래 가격을 그대로 반환한다" started.
✔ Test "정상적인 20% 할인이 적용된다" passed after 0.001 seconds.
✔ Test "잘못된 할인율은 원래 가격을 그대로 반환한다" passed after 0.001 seconds.
✔ Suite "할인 계산기 테스트" passed after 0.001 seconds.
✔ Test run with 2 tests passed after 0.002 seconds.
```

### `#expect` vs `#require`

- **`#expect(조건)`**: 실패하더라도 테스트를 계속 진행하며, 해당 테스트 안의 나머지 검증 결과도 함께 보고합니다.
- **`#require(조건)`** / **`try #require(옵셔널)`**: 실패하는 즉시 해당 테스트를 중단합니다. 옵셔널 값을 안전하게 언래핑해 다음 줄에서 사용하고 싶을 때 특히 유용합니다.

```swift
@Test("첫 번째 메모의 제목을 검증한다")
func firstNoteTitle() throws {
    let notes = ["장보기", "Swift 공부"]
    let first = try #require(notes.first)
    #expect(first == "장보기")
}
```

### 매개변수화 테스트(Parameterized Tests)

비슷한 입력값으로 여러 번 테스트해야 할 때는 코드를 복사하는 대신 `arguments:`를 사용합니다.

```swift
@Test("다양한 할인율 계산", arguments: [
    (0.0, 10_000, 10_000),
    (0.1, 10_000, 9_000),
    (0.25, 20_000, 15_000),
    (0.5, 1_000, 500),
])
func parameterizedDiscount(rate: Double, price: Int, expected: Int) {
    let result = calculator.apply(rate: rate, to: price)
    #expect(result == expected)
}
```

각 튜플은 독립적인 테스트 케이스로 실행되며, 실패한 입력값이 정확히 어떤 것인지 로그에 표시됩니다.

### 에러와 비동기 테스트

에러가 발생해야 정상인 경우는 `#expect(throws:)`를 사용합니다.

```swift
enum ParseError: Error, Equatable {
    case emptyInput
}

func parsePositiveInt(_ text: String) throws -> Int {
    guard !text.isEmpty else { throw ParseError.emptyInput }
    guard let value = Int(text), value > 0 else {
        throw ParseError.emptyInput
    }
    return value
}

@Test("빈 문자열은 에러를 던진다")
func emptyStringThrows() {
    #expect(throws: ParseError.emptyInput) {
        try parsePositiveInt("")
    }
}

@Test("비동기 작업 결과 검증")
func asyncCalculation() async throws {
    let result = await Task {
        try? await Task.sleep(for: .milliseconds(10))
        return 42
    }.value
    #expect(result == 42)
}
```

### Swift Testing과 XCTest 비교

| 항목 | Swift Testing (`import Testing`) | XCTest (`import XCTest`) |
| --- | --- | --- |
| 테스트 컨테이너 | `struct`(권장) 또는 `class` | `XCTestCase` 상속 `class` |
| 테스트 선언 | `@Test` 매크로 | `func test...()` 명명 규칙 |
| 검증 매크로 | `#expect`, `#require` | `XCTAssertEqual`, `XCTUnwrap` 등 |
| 매개변수화 | 기본 지원(`arguments:`) | 반복문 직접 작성 필요 |
| 병렬 실행 | 기본 활성화 | 설정에 따라 동작 |
| UI/성능 테스트 | 미지원 | 지원(`XCUIApplication`, `measure`) |

> **참고**: 한 테스트 타깃 안에 Swift Testing 테스트와 `XCTestCase` 테스트를 함께 둘 수 있습니다. 일반 단위 테스트는 Swift Testing으로 작성하고, 성능 측정이나 UI 테스트가 필요할 때 `XCTest`를 병행하는 것이 권장됩니다.

---

## 17.6 테스트하기 좋은 코드 작성 팁

1. **부수 효과 분리**: 파일 입출력, 네트워크 호출, 현재 시각(`Date()`) 같은 외부 의존성은 프로토콜 뒤에 숨겨 테스트에서 가짜 구현(Mock/Stub)으로 교체할 수 있게 만드세요.
2. **구조체 기반 테스트**: Swift Testing은 각 테스트마다 `struct` 인스턴스를 새로 생성하므로, 테스트 간 상태가 섞이지 않습니다.
3. **AAA 패턴**: 하나의 테스트 함수를 **Arrange(준비) → Act(실행) → Assert(검증)** 세 단계로 간결하게 구성하세요.
4. **CI 자동화**: GitHub Actions 등에서 `swift test`를 실행해 PR마다 모든 테스트와 Swift 6 동시성 검사를 자동으로 통과시키세요.

---

## 요약

- **SPM**은 Swift 공식 빌드·패키지 관리 도구로, `swift build`, `swift run`, `swift test` 명령어로 모든 플랫폼에서 일관되게 프로젝트를 다룹니다.
- **`Package.swift`**는 `products`, `dependencies`, `targets`로 패키지 구조를 Swift 코드로 선언하며, 첫 줄의 `swift-tools-version: 6.0`으로 도구 버전과 언어 모드를 정합니다.
- **의존성 버전**은 시맨틱 버저닝(`from:`, `.upToNextMinor`, `exact:`)으로 관리하고, 해석 결과는 `Package.resolved`에 고정됩니다.
- **접근 제어**(`public`, `package`, `internal`, `fileprivate`, `private`)를 적절히 사용하면 모듈 경계가 명확해집니다.
- **Swift Testing**은 `@Suite`, `@Test`, `#expect`, `#require`, 매개변수화 테스트를 제공해 간결하고 안전한 단위·비동기 테스트 작성을 가능하게 합니다.

---

## 연습문제

1. `swift package init --type library` 명령으로 `StringTools` 라이브러리를 만들고, 문자열 앞뒤 공백을 제거한 뒤 단어 개수를 세는 `public func wordCount(in text: String) -> Int` 함수를 구현해 보세요.
2. `Package.swift`에 `swift-tools-version: 6.0`을 명시하고, `StringTools`를 의존하는 `executableTarget`인 `WordCountCLI`를 추가해 보세요.
3. `StringToolsTests` 타깃에 Swift Testing(`import Testing`)을 사용해 일반 문장, 빈 문자열, 연속 공백이 포함된 문장을 검증하는 테스트를 작성해 보세요.
4. 연습문제 3의 테스트를 `arguments:`를 이용한 매개변수화 테스트로 리팩터링해 보세요.
5. `#expect`와 `#require`의 차이를 설명하고, 옵셔널 값을 안전하게 언래핑해 후속 검증을 수행하는 테스트 코드를 작성해 보세요.

---

📖 [◀ 이전: 16장. 동시성 프로그래밍(async/await와 Actor)](ch16-동시성프로그래밍.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 커맨드라인 메모 관리 앱 ▶](ch18-실전프로젝트메모관리앱.md)
