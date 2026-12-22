# 17장. macOS/iPadOS 적응형 UI와 테스트

📖 [◀ 이전: 16장. 다크 모드, 다국어와 접근성(VoiceOver)](ch16-테마다국어와접근성.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: SwiftData 할 일 관리 앱 ▶](ch18-실전프로젝트할일앱.md)

---

SwiftUI의 가장 큰 강점 중 하나는 **"한 번 익힌 선언적 사고방식으로 iPhone, iPad, Mac 앱을 모두 설계할 수 있다"**는 점입니다. 하지만 iPhone 화면을 그대로 iPad나 macOS 창에 늘려 놓으면 여백만 휑하게 남거나 내비게이션이 어색해집니다. 좋은 멀티플랫폼 앱은 화면의 여유 공간과 입력 장치(터치 vs 마우스·키보드)에 맞춰 **자연스럽게 구조를 바꿉니다.**

그리고 앱이 커지고 여러 플랫폼을 지원할수록, 코드를 수정할 때마다 모든 화면을 손으로 눌러 확인하기는 불가능합니다. 이 장에서는 Size Class와 `NavigationSplitView`로 iPadOS·macOS 적응형 UI를 구축하는 방법, 플랫폼별 분기 및 키보드 단축키 활용법, 그리고 최신 **Swift Testing**과 **XCUITest**로 앱을 안전하게 검증하는 방법을 살펴봅니다.

---

## 17.1 Size Class와 반응형 레이아웃

### iOS·iPadOS의 핵심 개념: Size Class

화면 크기를 `if screenWidth > 768`처럼 픽셀 단위로 분기하면 iPad의 Split View(화면 분할)나 Stage Manager 환경에서 레이아웃이 깨집니다. SwiftUI는 대신 **추상적인 공간 여유도**인 `UserInterfaceSizeClass`(`.compact` 또는 `.regular`)를 환경 값으로 제공합니다.

| 기기 / 상황 | `horizontalSizeClass` | `verticalSizeClass` |
| --- | --- | --- |
| iPhone 세로 | `.compact` | `.regular` |
| iPhone 가로(일반) | `.compact` | `.compact` |
| iPhone 가로(Pro Max / Plus) | `.regular` | `.compact` |
| iPad 전체 화면 / 넓은 분할 | `.regular` | `.regular` |
| iPad 좁은 Slide Over / 1/3 분할 | `.compact` | `.regular` |

> **참고**: macOS에는 전통적인 Size Class 개념 대신 창 크기가 자유롭게 바뀝니다. macOS에서 `horizontalSizeClass`를 읽지 않고도 동작하도록 `ViewThatFits`, `NavigationSplitView`, `GeometryReader` 같은 컨테이너 중심의 적응형 도구를 함께 사용하는 것이 좋습니다.

### `horizontalSizeClass`로 레이아웃 전환하기

공간이 좁을 때(`.compact`)는 세로로 쌓고, 넓을 때(`.regular`)는 가로로 배치하는 전형적인 패턴입니다. `AnyLayout`을 쓰면 상태가 초기화되지 않고 부드럽게 전환됩니다.

```swift
import SwiftUI

struct AdaptiveDashboardHeader: View {
    @Environment(\.horizontalSizeClass) private var horizontalSizeClass

    let completedCount: Int
    let pendingCount: Int

    var body: some View {
        let layout = horizontalSizeClass == .regular
            ? AnyLayout(HStackLayout(spacing: 16))
            : AnyLayout(VStackLayout(spacing: 12))

        layout {
            StatTile(title: "완료", value: "\(completedCount)", tint: .green)
            StatTile(title: "남음", value: "\(pendingCount)", tint: .orange)
        }
        .padding()
    }
}

struct StatTile: View {
    let title: String
    let value: String
    let tint: Color

    var body: some View {
        HStack {
            Text(title)
                .foregroundStyle(.secondary)
            Spacer()
            Text(value)
                .font(.title2.bold())
                .foregroundStyle(tint)
        }
        .padding()
        .background(.regularMaterial, in: RoundedRectangle(cornerRadius: 14))
    }
}
```

### `ViewThatFits`로 조건문 없이 공간에 맞추기

Size Class만으로 해결되지 않는 미세한 너비 변화(특히 macOS 창 리사이징)에는 `ViewThatFits`가 매우 유용합니다. `ViewThatFits`는 나열한 후보 뷰 중에서 **현재 공간에 잘리지 않고 들어가는 첫 번째 뷰**를 자동으로 선택해 그립니다.

```swift
struct ResponsiveToolbarActions: View {
    let onAdd: () -> Void
    let onFilter: () -> Void
    let onExport: () -> Void

    var body: some View {
        ViewThatFits(in: .horizontal) {
            // 1순위: 아이콘 + 텍스트 버튼이 모두 들어가는 넓은 창
            HStack(spacing: 12) {
                Button("추가", systemImage: "plus", action: onAdd)
                Button("필터", systemImage: "line.3.horizontal.decrease", action: onFilter)
                Button("내보내기", systemImage: "square.and.arrow.up", action: onExport)
            }

            // 2순위: 좁은 창에서는 아이콘만 표시
            HStack(spacing: 16) {
                Button("추가", systemImage: "plus", action: onAdd)
                    .labelStyle(.iconOnly)
                Button("필터", systemImage: "line.3.horizontal.decrease", action: onFilter)
                    .labelStyle(.iconOnly)
                Button("내보내기", systemImage: "square.and.arrow.up", action: onExport)
                    .labelStyle(.iconOnly)
            }
        }
    }
}
```

---

## 17.2 `NavigationSplitView`로 마스터-디테일 UI 만들기

iPhone에서는 `NavigationStack`으로 목록 → 상세 화면을 차례대로 밀어 넣는(push) 방식이 자연스럽지만, iPadOS와 macOS에서는 **왼쪽 사이드바 + 오른쪽 상세 화면**을 나란히 보여 주는 `NavigationSplitView`가 표준입니다. 놀라운 점은 `NavigationSplitView`를 iPhone에서 실행하면 SwiftUI가 자동으로 단일 스택처럼 접어서(collapse) 동작한다는 사실입니다.

```swift
import SwiftUI

struct NoteItem: Identifiable, Hashable {
    let id = UUID()
    let title: String
    let body: String
    let folder: String
}

struct NotesSplitView: View {
    let notes: [NoteItem] = [
        NoteItem(title: "장보기 목록", body: "우유, 계란, 사과, 커피 원두", folder: "개인"),
        NoteItem(title: "스프린트 회의", body: "다음 주 API 배포 일정 확인", folder: "업무"),
        NoteItem(title: "SwiftUI 학습", body: "NavigationSplitView 실습하기", folder: "공부")
    ]

    @State private var selectedNote: NoteItem?
    @State private var columnVisibility: NavigationSplitViewVisibility = .all

    var body: some View {
        NavigationSplitView(columnVisibility: $columnVisibility) {
            List(notes, selection: $selectedNote) { note in
                NavigationLink(value: note) {
                    VStack(alignment: .leading, spacing: 4) {
                        Text(note.title)
                            .font(.headline)
                        Text(note.folder)
                            .font(.caption)
                            .foregroundStyle(.secondary)
                    }
                }
            }
            .navigationTitle("메모")
            .navigationSplitViewColumnWidth(min: 220, ideal: 260, max: 340)
        } detail: {
            if let note = selectedNote {
                ScrollView {
                    VStack(alignment: .leading, spacing: 16) {
                        Text(note.title)
                            .font(.largeTitle.bold())
                        Text(note.folder)
                            .font(.subheadline)
                            .foregroundStyle(.secondary)
                        Divider()
                        Text(note.body)
                            .font(.body)
                    }
                    .frame(maxWidth: .infinity, alignment: .leading)
                    .padding()
                }
            } else {
                ContentUnavailableView(
                    "선택된 메모 없음",
                    systemImage: "note.text",
                    description: Text("왼쪽 목록에서 메모를 선택해 내용을 확인하세요.")
                )
            }
        }
    }
}
```

### 넓은 화면을 위한 `Table` 컨트롤

iPadOS와 macOS에서 여러 속성을 가진 데이터를 보여 줄 때는 `List` 대신 표 형태의 `Table`이 훨씬 높은 정보 밀도를 제공합니다. `TableColumn`을 사용하면 정렬 기능까지 손쉽게 붙일 수 있습니다.

```swift
import SwiftUI

struct Expense: Identifiable {
    let id = UUID()
    let title: String
    let category: String
    let amount: Int
}

struct ExpenseTableView: View {
    @State private var expenses = [
        Expense(title: "클라우드 서버", category: "인프라", amount: 45_000),
        Expense(title: "디자인 툴 구독", category: "소프트웨어", amount: 18_000),
        Expense(title: "팀 점심", category: "식비", amount: 64_000)
    ]

    var body: some View {
        Table(expenses) {
            TableColumn("항목", value: \.title)
            TableColumn("분류", value: \.category)
            TableColumn("금액") { expense in
                Text(expense.amount, format: .currency(code: "KRW"))
                    .monospacedDigit()
            }
        }
    }
}
```

> **참고**: iPhone(Compact 너비)에서 `Table`을 렌더링하면 자동으로 **첫 번째 열(title)만 표시하는 리스트**로 축소됩니다. 따라서 모바일 화면에서도 중요한 정보가 보이도록 하려면 첫 번째 `TableColumn`에 가장 핵심적인 제목이나 복합 뷰를 배치하세요.

---

## 17.3 플랫폼별 분기와 macOS 전용 경험

대부분의 UI 코드는 플랫폼 간 공유할 수 있지만, macOS는 상단 메뉴 바, 환경 설정 창(`Cmd + ,`), 키보드 단축키, 창 기본 크기 같은 고유한 관습이 있습니다.

### 컴파일러 조건문 `#if os(...)`

플랫폼 전용 API는 Swift 컴파일러 지시어로 안전하게 감쌉니다. 단, 뷰 본문 전체를 복제하기보다 **차이가 나는 작은 수정자나 헬퍼 메서드만 분리**하는 편이 유지보수에 유리합니다.

```swift
import SwiftUI

@main
struct MultiplatformNotesApp: App {
    var body: some Scene {
        WindowGroup {
            NotesSplitView()
        }
        #if os(macOS)
        .defaultSize(width: 960, height: 640)
        #endif
        .commands {
            CommandGroup(replacing: .newItem) {
                Button("새 메모 만들기") {
                    NotificationCenter.default.post(name: .createNewNote, object: nil)
                }
                .keyboardShortcut("n", modifiers: [.command])
            }
        }

        #if os(macOS)
        Settings {
            MacSettingsView()
                .frame(width: 420, height: 260)
        }
        #endif
    }
}

extension Notification.Name {
    static let createNewNote = Notification.Name("createNewNote")
}

struct MacSettingsView: View {
    @AppStorage("autoSyncEnabled") private var autoSyncEnabled = true

    var body: some View {
        Form {
            Toggle("자동 동기화 사용", isOn: $autoSyncEnabled)
        }
        .padding()
    }
}
```

위 코드에서 `.commands`와 `.keyboardShortcut("n", modifiers: [.command])`는 macOS 상단 메뉴 바뿐만 아니라 iPad에 외장 키보드를 연결했을 때도 그대로 동작합니다!

### 플랫폼별 수정자 래핑 팁

iOS 전용 API인 `.navigationBarTitleDisplayMode(.inline)` 같은 수정자를 멀티플랫폼 코드에 바로 쓰면 macOS 빌드 시 컴파일 에러가 발생합니다. 아래와 같이 작은 `View` 확장 메서드를 만들어 두면 코드가 훨씬 깔끔해집니다.

```swift
extension View {
    @ViewBuilder
    func inlineNavigationTitle() -> some View {
        #if os(iOS)
        self.navigationBarTitleDisplayMode(.inline)
        #else
        self
        #endif
    }
}
```

---

## 17.4 단위 테스트: Swift Testing과 XCTest

앱의 안정성을 지키려면 UI 코드와 **순수 비즈니스 로직/뷰 모델**을 분리하고, 로직이 기대대로 동작하는지 자동화된 테스트로 검증해야 합니다. Xcode 16부터는 기존의 `XCTest` 외에 간결하고 현대적인 **Swift Testing** 프레임워크(`import Testing`)가 기본으로 제공됩니다.

### 테스트하기 좋은 `@Observable` 뷰 모델 예시

```swift
import Foundation
import Observation

@Observable
final class CartViewModel {
    struct LineItem: Identifiable, Equatable {
        let id = UUID()
        let name: String
        let price: Int
        var quantity: Int
    }

    private(set) var items: [LineItem] = []

    var totalPrice: Int {
        items.reduce(0) { $0 + ($1.price * $1.quantity) }
    }

    var totalCount: Int {
        items.reduce(0) { $0 + $1.quantity }
    }

    func add(name: String, price: Int) {
        if let index = items.firstIndex(where: { $0.name == name }) {
            items[index].quantity += 1
        } else {
            items.append(LineItem(name: name, price: price, quantity: 1))
        }
    }

    func remove(at id: UUID) {
        items.removeAll { $0.id == id }
    }
}
```

### Swift Testing으로 검증하기

Swift Testing은 `@Test` 매크로, `#expect(...)` 표현식, 그리고 매개변수화된 테스트(`arguments:`)를 지원해 테스트 코드가 매우 읽기 쉽습니다.

```swift
import Testing
@testable import MyApp

struct CartViewModelTests {
    @Test("상품을 추가하면 총액과 개수가 정확히 계산된다")
    func addItemsUpdatesTotals() {
        let viewModel = CartViewModel()

        viewModel.add(name: "아메리카노", price: 4_500)
        viewModel.add(name: "아메리카노", price: 4_500)
        viewModel.add(name: "치즈케이크", price: 6_000)

        #expect(viewModel.totalCount == 3)
        #expect(viewModel.totalPrice == 15_000)
        #expect(viewModel.items.count == 2)
    }

    @Test("상품을 제거하면 목록에서 사라지고 총액이 감소한다")
    func removeItemUpdatesTotals() throws {
        let viewModel = CartViewModel()
        viewModel.add(name: "에스프레소", price: 4_000)

        let itemID = try #require(viewModel.items.first?.id)
        viewModel.remove(at: itemID)

        #expect(viewModel.items.isEmpty)
        #expect(viewModel.totalPrice == 0)
    }

    @Test("단가와 수량 조합별 총액 검증", arguments: [
        (price: 1_000, count: 1, expected: 1_000),
        (price: 2_500, count: 4, expected: 10_000),
        (price: 0, count: 3, expected: 0)
    ])
    func totalPriceCombinations(price: Int, count: Int, expected: Int) {
        let viewModel = CartViewModel()
        for _ in 0..<count {
            viewModel.add(name: "테스트 상품", price: price)
        }
        #expect(viewModel.totalPrice == expected)
    }
}
```

### Swift Testing vs XCTest 핵심 비교

| 항목 | Swift Testing (`import Testing`) | XCTest (`import XCTest`) |
| --- | --- | --- |
| 테스트 타입 | `struct` / `class` 모두 가능 | `XCTestCase` 서브클래스 필수 |
| 테스트 함수 표시 | `@Test("설명")` | `func test...()` 네이밍 규칙 |
| 단언문(Assertion) | `#expect(...)`, `try #require(...)` | `XCTAssertEqual(...)`, `XCTUnwrap(...)` |
| 매개변수화 테스트 | 기본 지원 (`arguments:`) | 직접 반복문 작성 |
| UI 테스트 / 성능 측정 | 미지원 (XCTest 사용) | **지원 (`XCUITest`, `measure`)** |

---

## 17.5 UI 테스트(`XCUITest`)와 접근성 식별자

단위 테스트가 "로직이 맞는가?"를 확인한다면, UI 테스트는 "실제 사용자가 앱을 켜서 버튼을 누르고 입력했을 때 화면이 제대로 바뀌는가?"를 끝에서 끝(End-to-End)까지 검증합니다.

UI 테스트에서는 버튼의 **표시 텍스트**로 요소를 찾으면 다국어 번역이나 문구 수정 한 번에 테스트가 깨집니다. 대신 화면에는 보이지 않고 테스트 코드에서만 사용하는 **고정 식별자 `.accessibilityIdentifier(_:)`**를 붙여 주는 것이 실무 표준입니다.

```swift
import SwiftUI

struct LoginView: View {
    @State private var email = ""
    @State private var isSignedIn = false

    var body: some View {
        VStack(spacing: 16) {
            TextField("이메일", text: $email)
                .textFieldStyle(.roundedBorder)
                .accessibilityIdentifier("login.emailField")

            Button("로그인") {
                if email.contains("@") {
                    isSignedIn = true
                }
            }
            .buttonStyle(.borderedProminent)
            .accessibilityIdentifier("login.submitButton")

            if isSignedIn {
                Text("환영합니다!")
                    .accessibilityIdentifier("login.welcomeLabel")
            }
        }
        .padding()
    }
}
```

이제 UI Test 타깃(`MyAppUITests`)에서 실제 앱을 실행해 입력과 탭을 시뮬레이션합니다.

```swift
import XCTest

final class LoginUITests: XCTestCase {
    func testValidEmailShowsWelcomeMessage() {
        let app = XCUIApplication()
        app.launch()

        let emailField = app.textFields["login.emailField"]
        XCTAssertTrue(emailField.waitForExistence(timeout: 3))
        emailField.tap()
        emailField.typeText("user@example.com")

        let submitButton = app.buttons["login.submitButton"]
        submitButton.tap()

        let welcomeLabel = app.staticTexts["login.welcomeLabel"]
        XCTAssertTrue(welcomeLabel.waitForExistence(timeout: 3))
        XCTAssertEqual(welcomeLabel.label, "환영합니다!")
    }
}
```

> **참고**: UI 테스트는 단위 테스트보다 실행 속도가 훨씬 느리므로 모든 세부 케이스를 UI 테스트로 작성하지 않습니다. **핵심 사용자 흐름(로그인, 항목 추가/삭제, 결제 완료 등)** 몇 가지만 UI 테스트로 유지하고, 나머지 경우의 수는 빠르고 안정적인 Swift Testing 단위 테스트로 커버하는 피라미드 전략을 권장합니다.

---

## 요약

- 픽셀 수치로 화면을 분기하는 대신 `horizontalSizeClass`, `AnyLayout`, `ViewThatFits`를 사용하면 iPad Split View와 macOS 창 크기 변화에 부드럽게 대응할 수 있습니다.
- `NavigationSplitView`는 iPadOS/macOS에서는 사이드바-디테일 구조를, iPhone에서는 자동으로 단일 스택 구조를 제공하며, `Table`은 넓은 화면에서 정렬 가능한 표 UI를 간결하게 만들어 줍니다.
- `#if os(macOS)` 컴파일러 조건문과 `.commands`, `.keyboardShortcut`, `Settings` 씬을 활용하면 멀티플랫폼 앱에 자연스러운 데스크톱 경험을 더할 수 있습니다.
- 순수 로직과 `@Observable` 뷰 모델은 **Swift Testing**(`@Test`, `#expect`, `#require`)으로 빠르고 읽기 쉽게 검증합니다.
- 핵심 사용자 시나리오는 `.accessibilityIdentifier`를 부여한 뒤 **XCUITest**로 끝에서 끝까지 자동 검증합니다.

---

## 연습문제

1. **반응형 그리드**: `horizontalSizeClass`에 따라 `.compact`일 때는 1열(`VStack`), `.regular`일 때는 2열(`LazyVGrid`)로 카드 목록을 전환하는 적응형 갤러리 뷰를 만들어 보세요.
2. **2단 스플릿 뷰**: 3개 이상의 카테고리(예: 전체, 즐겨찾기, 완료)를 사이드바에 두고 선택에 따라 상세 목록이 바뀌는 `NavigationSplitView` 화면을 구현하세요.
3. **키보드 단축키**: macOS 타깃에서 `Cmd + K`를 누르면 검색 필드에 포커스(`@FocusState`)가 이동하도록 `.commands`와 `.keyboardShortcut`을 연결해 보세요.
4. **Swift Testing 단위 테스트**: 할 일 목록을 필터링(전체/미완료/완료)하고 검색어로 걸러 내는 헬퍼 함수 또는 뷰 모델을 작성하고, `@Test`와 `arguments:`를 사용해 최소 3가지 이상의 케이스를 검증하세요.
5. **XCUITest 핵심 흐름**: 항목을 추가하면 목록에 나타나는 간단한 화면에 `.accessibilityIdentifier`를 붙이고, 항목 입력 → 추가 버튼 탭 → 목록 존재 확인까지의 UI 테스트를 작성해 보세요.

---

📖 [◀ 이전: 16장. 다크 모드, 다국어와 접근성(VoiceOver)](ch16-테마다국어와접근성.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: SwiftData 할 일 관리 앱 ▶](ch18-실전프로젝트할일앱.md)
