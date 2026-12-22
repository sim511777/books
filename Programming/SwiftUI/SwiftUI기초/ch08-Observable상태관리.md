# 8장. Observation 프레임워크(@Observable)

📖 [◀ 이전: 7장. @State와 @Binding 기초](ch07-State와Binding.md) | [목차](00-목차.md) | [다음: 9장. @Environment와 의존성 주입 ▶](ch09-Environment와의존성주입.md)

---

간단한 카운터나 토글 화면은 `@State`와 `@Binding`만으로도 충분히 깔끔하게 만들 수 있습니다. 하지만 앱의 규모가 커져 여러 화면이 같은 사용자 정보, 장바구니, 네트워크 상태, 필터 옵션을 공유해야 하는 순간이 오면 값 타입 기반의 `@State`와 `@Binding`을 끝없이 내려보내는 방식(Prop Drilling)은 금세 한계에 부딪힙니다.

iOS 17과 Swift 5.9에서 도입된 **Observation 프레임워크(`@Observable` 매크로)** 는 이러한 문제를 해결하기 위해 등장한 현대적 SwiftUI 상태 관리 표준입니다. 이번 장에서는 `@Observable`의 동작 원리, 기존 `ObservableObject`와의 차이점, `@Bindable`의 역할, 그리고 실전 아키텍처 패턴을 차근차근 살펴봅니다.

---

## 8.1 왜 @Observable이 등장했을까?

이전 세대 SwiftUI에서는 참조 타입 모델을 만들기 위해 `ObservableObject` 프로토콜을 채택하고, 변경을 알릴 모든 프로퍼티 앞에 `@Published`를 일일이 붙여야 했습니다. 또한 뷰에서는 `@StateObject`, `@ObservedObject`, `@EnvironmentObject` 중 무엇을 써야 할지 헷갈리기 쉬웠습니다.

더 큰 문제는 **성능**이었습니다. `ObservableObject`는 객체 안의 `@Published` 프로퍼티 중 **어느 하나라도** 바뀌면 `objectWillChange` 이벤트를 발생시켜 그 객체를 구독하는 **모든 뷰**의 `body`를 다시 평가했습니다.

`@Observable`은 Swift 매크로(Macro)를 활용해 이 단점을 근본적으로 해결합니다.

| 항목 | 구형 `ObservableObject` | 현대적 `@Observable` |
| :--- | :--- | :--- |
| **필요한 프로토콜/매크로** | `: ObservableObject` + `@Published` | `@Observable` 매크로 한 줄 |
| **뷰 소유권 래퍼** | `@StateObject` | `@State` |
| **뷰 외부 참조 래퍼** | `@ObservedObject` | 일반 프로퍼티(`var model: ...`) |
| **바인딩 생성 래퍼** | `$model.prop` (자동 제공) | `@Bindable var model: ...` |
| **환경 주입** | `.environmentObject()` / `@EnvironmentObject` | `.environment()` / `@Environment(Type.self)` |
| **뷰 갱신 단위** | **객체 단위** (쓰지 않는 프로퍼티 변경에도 재렌더링) | **프로퍼티 단위** (`body`에서 실제 읽은 프로퍼티만 추적) |
| **계산 프로퍼티 추적** | 자동 추적 불가 | 의존하는 저장 프로퍼티 변경 시 자동 추적 |

> **참고**: 신규 프로젝트가 iOS 17 / macOS 14 이상을 타깃으로 한다면, 기존 `ObservableObject` 대신 **`@Observable`을 기본 선택지**로 사용하는 것이 Apple의 공식 권장 사항입니다.

---

## 8.2 @Observable 모델 정의하기

`Observation` 모듈을 임포트한 뒤 클래스 선언 위에 `@Observable`만 붙이면 됩니다. 저장 프로퍼티 앞에 `@Published`를 붙일 필요가 없습니다.

```swift
import Foundation
import Observation

@Observable
final class CartStore {
    var items: [CartItem] = []
    var couponCode: String = ""
    var isCheckingOut: Bool = false

    // 계산 프로퍼티도 내부 저장 프로퍼티를 통해 자동으로 추적됩니다.
    var totalCount: Int {
        items.reduce(0) { $0 + $1.quantity }
    }

    var totalPrice: Int {
        items.reduce(0) { $0 + ($1.unitPrice * $1.quantity) }
    }

    // 관찰 대상에서 제외하고 싶은 내부 상태에는 @ObservationIgnored 사용
    @ObservationIgnored
    private var lastSyncDate: Date?

    func addItem(name: String, price: Int) {
        if let index = items.firstIndex(where: { $0.name == name }) {
            items[index].quantity += 1
        } else {
            items.append(CartItem(name: name, unitPrice: price, quantity: 1))
        }
        lastSyncDate = .now
    }

    func removeItem(at offsets: IndexSet) {
        items.remove(atOffsets: offsets)
    }
}

struct CartItem: Identifiable {
    let id = UUID()
    let name: String
    let unitPrice: Int
    var quantity: Int
}
```

### `@ObservationIgnored`는 언제 쓰나요?

`@Observable`은 클래스 안의 **모든 저장 프로퍼티**를 기본적으로 추적 대상으로 만듭니다. 로그 카운터, 내부 캐시, `Task` 핸들, `Date` 기록처럼 UI 렌더링과 전혀 무관한 프로퍼티에는 `@ObservationIgnored`를 붙여 불필요한 추적 오버헤드를 줄입니다.

---

## 8.3 뷰에서 @Observable 사용하기

`@Observable` 모델을 뷰에서 사용하는 규칙은 기존보다 훨씬 단순합니다.

1. **모델을 직접 생성하고 소유하는 루트 뷰**: `@State private var store = CartStore()`를 사용합니다.
2. **부모로부터 모델을 전달받아 읽기/메서드 호출만 하는 뷰**: 아무 프로퍼티 래퍼 없이 일반 `let` 또는 `var`로 받습니다.
3. **전달받은 모델의 프로퍼티에 `$` 바인딩을 연결해야 하는 뷰**: `@Bindable var store: CartStore`를 사용합니다.

```swift
import SwiftUI

struct StorefrontView: View {
    // 1. 이 뷰가 CartStore의 생명주기를 소유합니다.
    @State private var cart = CartStore()

    var body: some View {
        NavigationStack {
            List {
                Section("상품") {
                    ProductRow(name: "기계식 키보드", price: 149_000, cart: cart)
                    ProductRow(name: "무선 마우스", price: 89_000, cart: cart)
                    ProductRow(name: "USB-C 허브", price: 54_000, cart: cart)
                }

                Section("장바구니") {
                    CartSummarySection(cart: cart)
                }
            }
            .navigationTitle("스토어")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    CartBadgeView(cart: cart)
                }
            }
        }
    }
}

// 2. 읽기/메서드 호출만 필요하므로 일반 프로퍼티로 받습니다.
struct ProductRow: View {
    let name: String
    let price: Int
    let cart: CartStore

    var body: some View {
        HStack {
            VStack(alignment: .leading) {
                Text(name).font(.headline)
                Text("₩\(price.formatted())")
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
            }
            Spacer()
            Button("담기") {
                cart.addItem(name: name, price: price)
            }
            .buttonStyle(.borderedProminent)
            .controlSize(.small)
        }
    }
}

// 이 뷰는 오직 cart.totalCount만 읽으므로 couponCode가 바뀌어도 다시 그려지지 않습니다!
struct CartBadgeView: View {
    let cart: CartStore

    var body: some View {
        Label("\(cart.totalCount)", systemImage: "cart")
            .font(.subheadline.bold())
    }
}

// 3. $cart.couponCode 바인딩이 필요하므로 @Bindable을 붙입니다.
struct CartSummarySection: View {
    @Bindable var cart: CartStore

    var body: some View {
        TextField("쿠폰 코드 입력", text: $cart.couponCode)

        ForEach(cart.items) { item in
            HStack {
                Text("\(item.name) × \(item.quantity)")
                Spacer()
                Text("₩\((item.unitPrice * item.quantity).formatted())")
                    .foregroundStyle(.secondary)
            }
        }
        .onDelete(perform: cart.removeItem)

        HStack {
            Text("합계")
                .fontWeight(.bold)
            Spacer()
            Text("₩\(cart.totalPrice.formatted())")
                .fontWeight(.bold)
                .foregroundStyle(.blue)
        }
    }
}
```

### 프로퍼티 단위 추적이 주는 놀라운 효과

위 예제에서 사용자가 `TextField`에 쿠폰 코드를 타이핑하면 `cart.couponCode`가 매 글자마다 바뀝니다.

- 구형 `ObservableObject`였다면 `ProductRow`와 `CartBadgeView`까지 모두 불필요하게 다시 그려졌습니다.
- 현대적 `@Observable`에서는 `body` 실행 시 실제로 읽은 프로퍼티만 기록합니다. 따라서 `CartBadgeView`는 `totalCount`만 의존하므로 **쿠폰 입력 중에는 전혀 재렌더링되지 않습니다.**

---

## 8.4 @Bindable 상세 이해

`@Bindable`은 새로운 소유권을 만들지 않습니다. 이미 어딘가에서 관리 중인 `@Observable` 객체의 프로퍼티에 **`$` 바인딩을 뽑아낼 수 있게 해주는 가벼운 래퍼**일 뿐입니다.

세 가지 위치에서 `@Bindable`을 사용할 수 있습니다.

1. **뷰의 프로퍼티로 선언**: `@Bindable var cart: CartStore`
2. **`body` 안의 지역 변수로 선언**: `@Environment`로 꺼낸 모델에 바인딩이 필요할 때 매우 유용합니다.
3. **`@State`와 함께 소유하는 뷰**: `@State`가 이미 `Binding` 투영을 제공하므로 `@Bindable`을 중복으로 붙일 필요는 없습니다.

```swift
struct CouponEditorView: View {
    @Environment(CartStore.self) private var cart

    var body: some View {
        // @Environment로 꺼낸 @Observable 객체에서 $ 바인딩을 생성하는 정석 패턴
        @Bindable var cart = cart

        Form {
            TextField("쿠폰 코드", text: $cart.couponCode)
            Toggle("결제 진행 중", isOn: $cart.isCheckingOut)
        }
    }
}
```

이 패턴은 9장에서 배울 `@Environment`와 조합될 때 빛을 발합니다.

---

## 8.5 중첩된 @Observable 객체와 컬렉션

구형 `ObservableObject`에서는 객체 안에 또 다른 `ObservableObject`를 넣으면 내부 객체의 변경이 부모 뷰로 전파되지 않아 수동으로 `objectWillChange.send()`를 연결해야 하는 악명 높은 불편함이 있었습니다.

`@Observable`은 **중첩된 객체와 배열도 자동으로 추적**합니다.

```swift
import Foundation
import Observation

@Observable
final class TaskItem: Identifiable {
    let id = UUID()
    var title: String
    var isDone: Bool

    init(title: String, isDone: Bool = false) {
        self.title = title
        self.isDone = isDone
    }
}

@Observable
final class ProjectBoard {
    var name: String
    var tasks: [TaskItem]

    init(name: String, tasks: [TaskItem]) {
        self.name = name
        self.tasks = tasks
    }

    var completedCount: Int {
        tasks.filter(\.isDone).count
    }
}
```

`ProjectBoard`의 `tasks` 배열 안에 들어 있는 개별 `TaskItem`의 `isDone`을 바꾸면, `board.completedCount`를 표시하는 뷰가 **별도의 연결 코드 없이 즉시 자동 갱신**됩니다.

---

## 8.6 비동기 작업과 @MainActor

네트워크 요청이나 데이터베이스 작업처럼 비동기(`async`/`await`)로 상태를 갱신하는 `@Observable` 모델은 UI 스레드 안전성을 보장하기 위해 `@MainActor`를 클래스에 명시하는 것이 좋습니다.

```swift
import Foundation
import Observation

@MainActor
@Observable
final class WeatherViewModel {
    var cityName: String = "서울"
    var temperatureText: String = "--°C"
    var isLoading: Bool = false
    var errorMessage: String?

    func refresh() async {
        isLoading = true
        errorMessage = nil
        defer { isLoading = false }

        do {
            try await Task.sleep(for: .milliseconds(700)) // 네트워크 호출 시뮬레이션
            temperatureText = "18°C"
        } catch is CancellationError {
            // 화면 이탈 등으로 작업이 취소된 경우 조용히 무시
        } catch {
            errorMessage = "날씨 정보를 불러오지 못했습니다."
        }
    }
}
```

뷰에서는 `.task` 수정자를 사용해 화면이 나타날 때 자동으로 `await viewModel.refresh()`를 실행하고, 화면이 사라지면 진행 중인 작업을 자동 취소할 수 있습니다.

---

## 8.7 @State vs @Observable 선택 기준

| 상황 | 권장 방식 |
| :--- | :--- |
| 한 뷰 내부에서만 쓰는 단순한 UI 플래그(시트 열림, 검색어, 탭 인덱스) | `@State private var` |
| 1~2단계 깊이의 자식 뷰와 단순 값 공유 | `@Binding` |
| 여러 속성과 비즈니스 로직을 가진 화면 단위 상태 모델 | `@Observable` 클래스 + `@State` 소유 |
| 여러 화면/탭이 함께 참조하는 앱 전역 상태(사용자 세션, 장바구니, 설정) | `@Observable` 클래스 + `@Environment` 주입 (9장) |

> **주의**: `@Observable`을 `@State`로 소유하는 뷰에서는 `init` 안에서 초기값을 주입해야 할 때 주의가 필요합니다. `@State`는 뷰가 화면에 처음 나타날 때 한 번만 초기 저장소를 만들므로, 부모가 매번 새로운 인스턴스를 만들어 전달해도 첫 번째 인스턴스가 유지됩니다.

---

## 요약

- `@Observable` 매크로는 기존 `ObservableObject` + `@Published`의 보일러플레이트를 없애고, **프로퍼티 단위 자동 추적**으로 불필요한 뷰 재렌더링을 획기적으로 줄입니다.
- 뷰가 `@Observable` 모델의 생명주기를 소유할 때는 `@State`, 읽기/호출만 할 때는 일반 프로퍼티(`let`/`var`), `$` 바인딩이 필요할 때는 `@Bindable`을 사용합니다.
- UI 렌더링과 무관한 내부 저장 프로퍼티는 `@ObservationIgnored`로 제외할 수 있습니다.
- 계산 프로퍼티와 중첩된 `@Observable` 객체도 별도의 연결 코드 없이 자동으로 변경이 전파됩니다.
- 비동기 로직을 포함하는 뷰 모델에는 `@MainActor`를 붙여 메인 스레드 안전성을 확보하는 것이 현대적 SwiftUI의 정석입니다.

---

## 연습문제

1. 이름, 이메일, 알림 설정(`Bool`), 소개글을 담는 `@Observable final class ProfileDraft`를 만들고, `@State`로 소유한 부모 뷰와 `@Bindable`로 편집하는 자식 폼 뷰로 나누어 구현해 보세요.
2. `@Observable` 모델에 `counterA`와 `counterB`를 두고, `counterA`만 표시하는 뷰와 `counterB`만 표시하는 뷰에 각각 `Self._printChanges()`를 호출해 한쪽을 바꿀 때 다른 뷰가 재평가되지 않음을 확인해 보세요.
3. 중첩된 `@Observable` 구조(`Playlist` 안에 `[Track]`)를 설계하고, 개별 곡의 좋아요(`isLiked`)를 토글할 때 상단의 "좋아요한 곡 수" 계산 프로퍼티가 자동 갱신되는지 확인해 보세요.
4. `@MainActor @Observable` 기반의 `SearchViewModel`을 만들고, 검색어 입력 후 `.task(id:)`로 가짜 비동기 검색 결과를 표시하며 로딩 중에는 `ProgressView`가 보이도록 구현해 보세요.
5. 기존 `ObservableObject` + `@Published` + `@StateObject`로 작성된 작은 카운터 코드를 `@Observable` + `@State` + `@Bindable` 버전으로 리팩토링하고, 달라진 점을 3가지 이상 정리해 보세요.

---

📖 [◀ 이전: 7장. @State와 @Binding 기초](ch07-State와Binding.md) | [목차](00-목차.md) | [다음: 9장. @Environment와 의존성 주입 ▶](ch09-Environment와의존성주입.md)
