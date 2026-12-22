# 1장. SwiftUI란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정(Xcode)과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Apple 플랫폼 앱 개발을 시작하려는 개발자라면 가장 먼저 마주치는 질문이 있습니다. 바로 **"UIKit(AppKit)으로 배워야 할까, SwiftUI로 배워야 할까?"**입니다. 2019년 WWDC에서 SwiftUI가 처음 공개된 이후, Apple은 매년 꾸준히 기능을 확장해 iOS 17과 macOS 14(Sonoma) 시점에는 신규 앱과 대부분의 기능 개발에서 SwiftUI를 기본 선택지로 자리매김시켰습니다.

이 장에서는 SwiftUI가 탄생한 배경과 핵심 철학인 **선언형 UI(Declarative UI)**가 기존의 **명령형 UI(Imperative UI)**와 어떻게 다른지 살펴봅니다. 또한 Apple의 모든 플랫폼을 아우르는 멀티플랫폼 전략과 iOS 17+/macOS 14+ 환경에서 달라진 최신 SwiftUI의 특징을 정리합니다.

---

## 1.1 SwiftUI의 탄생 배경

Apple은 오랫동안 플랫폼별로 서로 다른 UI 프레임워크를 제공해 왔습니다.

| 플랫폼 | 기존 UI 프레임워크 | 등장 시기 | 주요 특징 |
|---|---|---|---|
| macOS | AppKit (`NSView`) | 1988년 (NeXTSTEP) | 데스크톱 창·메뉴 중심 설계 |
| iOS / iPadOS / tvOS | UIKit (`UIView`) | 2007년 | 터치 이벤트 중심 설계 |
| watchOS | WatchKit | 2014년 | 초소형 화면, 제한된 인터페이스 |
| visionOS | SwiftUI + RealityKit | 2023년 | 공간 컴퓨팅(처음부터 SwiftUI 기반) |

플랫폼이 늘어날수록 개발자는 같은 기능을 구현하더라도 각 프레임워크의 클래스 이름, 생명주기, 레이아웃 규칙을 따로 익혀야 했습니다. 예를 들어 텍스트를 화면에 표시하려면 AppKit에서는 `NSTextField`, UIKit에서는 `UILabel`, WatchKit에서는 `WKInterfaceLabel`을 사용했습니다.

또한 Objective-C 시대에 설계된 UIKit/AppKit은 **Swift 언어의 강점**(값 타입, 제네릭, 프로토콜 지향 프로그래밍, 타입 추론)을 온전히 활용하기 어려웠습니다. SwiftUI는 이 문제를 근본적으로 해결하기 위해 **처음부터 Swift로, Swift를 위해** 설계된 차세대 UI 프레임워크입니다.

> **참고**: visionOS는 별도의 레거시 UI 프레임워크 없이 처음부터 SwiftUI를 기본 UI 계층으로 채택했습니다. 이는 Apple 생태계 전반에서 SwiftUI가 장기적인 표준이라는 점을 분명하게 보여 줍니다.

---

## 1.2 선언형 UI vs 명령형 UI

SwiftUI를 이해하는 가장 중요한 열쇠는 **명령형(Imperative)**과 **선언형(Declarative)** 사고방식의 차이입니다.

### 명령형 UI: "어떻게(How)" 바꿀지 지시하기

UIKit이나 AppKit 같은 명령형 프레임워크에서는 화면 구성 요소를 직접 생성하고, 참조(변수)를 보관한 뒤, 상태가 바뀔 때마다 어떤 속성을 어떻게 변경해야 하는지 단계별로 명령합니다.

```swift
// UIKit 스타일의 명령형 코드 예시
import UIKit

final class CounterViewController: UIViewController {
    private var count = 0
    private let countLabel = UILabel()
    private let incrementButton = UIButton(type: .system)

    override func viewDidLoad() {
        super.viewDidLoad()

        countLabel.text = "현재 카운트: 0"
        countLabel.font = .preferredFont(forTextStyle: .title2)
        countLabel.translatesAutoresizingMaskIntoConstraints = false

        incrementButton.setTitle("증가", for: .normal)
        incrementButton.translatesAutoresizingMaskIntoConstraints = false
        incrementButton.addTarget(
            self,
            action: #selector(didTapIncrement),
            for: .touchUpInside
        )

        view.addSubview(countLabel)
        view.addSubview(incrementButton)

        NSLayoutConstraint.activate([
            countLabel.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            countLabel.centerYAnchor.constraint(equalTo: view.centerYAnchor),
            incrementButton.topAnchor.constraint(
                equalTo: countLabel.bottomAnchor,
                constant: 16
            ),
            incrementButton.centerXAnchor.constraint(equalTo: view.centerXAnchor)
        ])
    }

    @objc private func didTapIncrement() {
        count += 1
        // 상태 변경 후 UI를 수동으로 동기화해야 합니다.
        countLabel.text = "현재 카운트: \(count)"
    }
}
```

이 방식에서는 `count` 값이 바뀌는 곳이 5군데라면 5군데 모두에서 `countLabel.text`를 갱신해 주어야 합니다. 만약 한 곳이라도 빠뜨리면 **데이터(`count`)와 화면(`countLabel`)이 서로 어긋나는 버그**가 발생합니다. 화면이 복잡해질수록 이 동기화 비용은 기하급수적으로 커집니다.

### 선언형 UI: "무엇을(What)" 보여 줄지 선언하기

SwiftUI는 **UI를 상태의 함수**로 정의합니다. 개발자는 "카운트 값이 `count`일 때 화면은 이러해야 한다"라고 결과만 선언합니다.

```swift
import SwiftUI

struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack(spacing: 16) {
            Text("현재 카운트: \(count)")
                .font(.title2)

            Button("증가") {
                count += 1
            }
            .buttonStyle(.borderedProminent)
        }
    }
}
```

버튼을 눌러 `count`가 1 증가하면 SwiftUI는 다음 과정을 자동으로 처리합니다.

1. `@State`로 감싼 `count`의 변경을 감지합니다.
2. `CounterView`의 `body`를 다시 계산해 새로운 뷰 트리를 얻습니다.
3. 이전 뷰 트리와 새 뷰 트리를 비교(Diffing)해 실제로 바뀐 `Text` 영역만 효율적으로 다시 그립니다.

개발자는 더 이상 `countLabel.text = ...` 같은 수동 갱신 코드를 작성할 필요가 없습니다. **단일 진실 공급원(Single Source of Truth)**인 상태(`count`)만 정확하게 관리하면 화면은 항상 상태와 일치합니다.

### 명령형과 선언형 비교

| 비교 항목 | 명령형 UI (UIKit / AppKit) | 선언형 UI (SwiftUI) |
|---|---|---|
| 사고방식 | UI를 어떻게 변경할지 절차 지시 | 상태에 따라 UI가 무엇인지 선언 |
| 상태-UI 동기화 | 개발자가 직접 갱신 코드 작성 | 상태 변경 시 프레임워크가 자동 갱신 |
| 기본 타입 | 참조 타입(`class`, `UIView`) | 값 타입(`struct`, `View`) |
| 레이아웃 | Auto Layout 제약 조건 / Frame | Stack, Grid, Spacer, Alignment |
| 미리보기 | 시뮬레이터/기기 실행 중심 | Xcode Previews로 실시간 확인 |
| 코드량 | 비교적 많음(보일러플레이트 존재) | 간결하고 가독성이 높음 |

---

## 1.3 "한 번 배우고 어디서나 쓰기" (Learn Once, Apply Anywhere)

SwiftUI의 슬로건은 흔히 말하는 "Write Once, Run Anywhere"가 아니라 **"Learn Once, Apply Anywhere"**입니다. 이 표현에는 중요한 철학이 담겨 있습니다.

### 왜 "Write Once"가 아닐까?

iPhone의 세로형 한 손 화면, iPad의 넓은 멀티윈도우 화면, Mac의 마우스·키보드·메뉴바 중심 화면, Apple Watch의 둥근 크라운 화면은 **사용자 경험(UX)이 근본적으로 다릅니다.** 똑같은 화면을 크기만 줄이거나 늘려서 올리면 어떤 기기에서도 만족스럽지 못한 앱이 됩니다.

SwiftUI는 다음과 같은 방식으로 균형을 잡습니다.

- **공통 문법과 개념**: `View`, `@State`, `List`, `Button`, `NavigationStack` 등 핵심 개념과 코드는 모든 Apple 플랫폼에서 동일합니다.
- **플랫폼 자동 적응**: 같은 `Toggle`이라도 iOS에서는 초록색 스위치로, macOS에서는 체크박스나 스위치 스타일로, watchOS에서는 손목에 최적화된 형태로 자동 렌더링됩니다.
- **플랫폼별 최적화 가능**: 필요하다면 `#if os(macOS)` 조건부 컴파일이나 플랫폼 전용 수정자(Modifier)를 사용해 각 기기에 가장 어울리는 경험을 다듬을 수 있습니다.

```swift
import SwiftUI

struct WelcomeView: View {
    var body: some View {
        VStack(spacing: 12) {
            Image(systemName: "swift")
                .font(.largeTitle)
                .foregroundStyle(.orange)

            Text("안녕하세요, SwiftUI!")
                .font(.headline)

            Toggle("알림 받기", isOn: .constant(true))
                .frame(maxWidth: 260)
        }
        .padding()
    }
}
```

위 코드는 수정 없이 iOS, iPadOS, macOS, watchOS, tvOS, visionOS 프로젝트에서 모두 동작하며, 각 플랫폼의 기본 글꼴·여백·컨트롤 외형을 자동으로 따릅니다.

---

## 1.4 SwiftUI를 지탱하는 핵심 특징

현대의 SwiftUI(iOS 17+, macOS 14+)를 이해하기 위해 꼭 짚고 넘어가야 할 기술적 특징들이 있습니다.

### 1. 값 타입 기반의 가벼운 뷰

UIKit의 `UIView`는 수십 개의 프로퍼티와 메서드를 가진 무거운 클래스입니다. 반면 SwiftUI의 `View`는 대부분 **값 타입(`struct`)**으로 정의합니다. 구조체는 스택 메모리에 할당되므로 생성하고 버리는 비용이 매우 낮습니다. 덕분에 SwiftUI는 상태가 바뀔 때마다 `body`를 자주 다시 평가해도 빠른 성능을 유지합니다.

### 2. 기본 제공되는 접근성과 다크 모드

SwiftUI는 **다크 모드(Dark Mode)**, **다이나믹 타입(Dynamic Type)**, **VoiceOver**, **오른쪽에서 왼쪽(RTL) 레이아웃**을 별도의 복잡한 설정 없이 기본 지원합니다. 고정 RGB 색상 대신 `.primary`, `.secondary` 같은 시맨틱 색상을 사용하고, 고정 픽셀 크기 대신 `.title`, `.body` 같은 시맨틱 폰트를 사용하면 앱이 사용자 설정에 자연스럽게 적응합니다.

### 3. 실시간 피드백을 주는 Xcode Previews

iOS 17 / macOS 14와 함께 도입된 `#Preview` 매크로는 기존의 `PreviewProvider` 프로토콜보다 훨씬 간결해졌습니다.

```swift
#Preview {
    WelcomeView()
}
```

코드를 수정하면 시뮬레이터를 매번 빌드해 실행하지 않아도 캔버스(Canvas)에서 즉시 결과를 확인할 수 있습니다. 라이트 모드/다크 모드, 큰 글씨, 다양한 기기 크기를 한 번에 비교하는 것도 쉽습니다.

### 4. Observation 프레임워크와 간결한 상태 관리

iOS 17 / macOS 14에서는 Swift 매크로 기반의 `@Observable`이 도입되었습니다. 과거에 `@Published`, `ObservableObject`, `@StateObject`, `@ObservedObject`로 복잡하게 나뉘어 있던 데이터 모델 연결이 크게 단순화되었습니다.

```swift
import Observation
import SwiftUI

@Observable
final class UserProfile {
    var name: String = "지민"
    var isSubscribed: Bool = false
}

struct ProfileSummaryView: View {
    var profile: UserProfile

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text("\(profile.name)님")
                .font(.title3.bold())
            Text(profile.isSubscribed ? "구독 중" : "무료 플랜")
                .foregroundStyle(.secondary)
        }
        .padding()
    }
}
```

이 방식의 큰 장점은 **정밀한 갱신 추적**입니다. 만약 `UserProfile`에 10개의 프로퍼티가 있더라도 `ProfileSummaryView`의 `body`가 읽지 않은 프로퍼티가 바뀔 때는 불필요하게 화면을 다시 그리지 않습니다. 이 책에서는 iOS 17+ / macOS 14+를 기본 기준으로 삼아 `@Observable`과 `#Preview` 같은 최신 SwiftUI 문법을 적극 활용합니다.

### SwiftUI 버전별 주요 변화 한눈에 보기

| 버전 | 주요 추가 기능 |
|---|---|
| iOS 13 / macOS 10.15 | SwiftUI 최초 공개 (`View`, `@State`, `List`, `VStack`/`HStack`) |
| iOS 14 / macOS 11 | `App`/`Scene` 생명주기, `@StateObject`, `LazyVGrid`, `ProgressView` |
| iOS 15 / macOS 12 | `async`/`await`용 `.task`, `.searchable`, 마크다운 `Text`, `Material` |
| iOS 16 / macOS 13 | `NavigationStack`, `Charts`, `Grid`, `ViewThatFits` |
| iOS 17 / macOS 14 | `@Observable`, `#Preview` 매크로, `.symbolEffect`, `SwiftData`, `ContentUnavailableView` |

이 표를 보면 SwiftUI가 매년 얼마나 빠르게 성숙해 왔는지 알 수 있습니다. 예전 블로그 글이나 강의를 볼 때 `NavigationView`나 `ObservableObject`가 등장한다면, 각각 현대적인 `NavigationStack`과 `@Observable`에 대응하는 구버전 API라는 점을 기억해 두세요.

---

## 1.5 SwiftUI가 적합한 경우와 UIKit/AppKit이 필요한 경우

SwiftUI는 이미 실무에서 충분히 강력하지만, 모든 상황에 만능은 아닙니다. 현실적인 판단 기준을 알아 두면 프로젝트를 설계할 때 큰 도움이 됩니다.

- **SwiftUI가 특히 유리한 경우**:
  - 신규 iOS/macOS/iPadOS/watchOS/visionOS 앱
  - 설정 화면, 폼(Form), 대시보드, 리스트, 상세 화면 등 대부분의 일반 UI
  - 여러 Apple 플랫폼을 동시에 지원하는 멀티플랫폼 앱
  - 빠른 프로토타이핑과 위젯(WidgetKit), 라이브 액티비티(ActivityKit) 개발
- **UIKit/AppKit과의 혼합이 필요한 경우**:
  - 수만 개 이상의 항목과 복잡한 커스텀 레이아웃을 가진 초고성능 컬렉션 뷰
  - 기존 대규모 UIKit/AppKit 코드베이스를 점진적으로 전환하는 경우
  - 아직 SwiftUI로 직접 노출되지 않은 저수준 API(특수 텍스트 엔진, 세부 스크롤 제어 등)가 필요한 경우

다행히 SwiftUI는 UIKit/AppKit과 **양방향 상호운용성**을 제공합니다. SwiftUI 안에 UIKit 뷰를 넣을 때는 `UIViewRepresentable`, 반대로 UIKit 화면 안에 SwiftUI 뷰를 넣을 때는 `UIHostingController`를 사용합니다. 즉, SwiftUI를 선택한다고 해서 UIKit/AppKit의 강력한 기능을 포기하는 것은 아닙니다.

> **참고**: WidgetKit과 Live Activities는 오직 SwiftUI로만 작성할 수 있습니다. 기존 UIKit 앱이라도 최신 iOS 기능을 제공하려면 SwiftUI 학습이 사실상 필수입니다.

---

## 1.6 이 책의 학습 로드맵

이 책은 초급부터 중급 개발자까지 현대적인 SwiftUI 앱 개발 역량을 단계별로 쌓을 수 있도록 구성했습니다.

1. **기초 UI 구성**: Xcode 환경 설정, `View`와 수정자(Modifier), 텍스트·이미지·SF Symbols
2. **레이아웃과 컨트롤**: `VStack`/`HStack`/`ZStack`, 그리드, 입력 폼, 버튼, 내비게이션
3. **상태와 데이터 흐름**: `@State`, `@Binding`, `@Observable`, `@Environment`
4. **리스트와 동적 화면**: `List`, `ForEach`, `Identifiable`, 시트와 알림, 애니메이션
5. **실전 앱 완성**: 네트워킹, SwiftData 저장, 멀티플랫폼 대응, 배포 준비

Swift 문법의 기초(변수, 구조체, 클로저, 프로토콜, 옵셔널)가 익숙하지 않다면 잠시 Swift 기초를 복습하고 돌아와도 좋습니다. 특히 SwiftUI의 간결한 문법은 **후행 클로저(Trailing Closure)**, **프로퍼티 래퍼(Property Wrapper)**, **불투명 반환 타입(`some View`)**에 크게 의존합니다.

---

## 요약

- **SwiftUI**는 2019년 공개된 Apple의 차세대 선언형 UI 프레임워크로, Swift 언어의 장점을 최대한 활용하도록 설계되었습니다.
- **선언형 UI**는 화면을 상태의 함수로 정의하므로, 상태가 바뀌면 프레임워크가 변경된 부분만 자동으로 갱신해 동기화 버그를 크게 줄여 줍니다.
- **"Learn Once, Apply Anywhere"** 철학에 따라 핵심 문법은 모든 Apple 플랫폼에서 공유하되, 렌더링과 UX는 각 플랫폼에 맞게 최적화됩니다.
- **값 타입(`struct`) 기반 `View`**, **기본 접근성·다크 모드 지원**, **`#Preview` 매크로**, **`@Observable` 매크로**가 현대 SwiftUI(iOS 17+/macOS 14+)의 핵심 기둥입니다.
- SwiftUI는 UIKit/AppKit과 양방향으로 결합할 수 있어 기존 앱에 점진적으로 도입하거나 저수준 기능을 보완할 수 있습니다.

---

## 연습문제

1. **개념 비교**: 명령형 UI와 선언형 UI의 가장 큰 차이를 "데이터(상태)와 화면의 동기화" 관점에서 3~4문장으로 설명해 보세요.
2. **코드 읽기**: 본문의 `CounterView`에서 `Button("증가")`를 눌렀을 때 SwiftUI 내부에서 일어나는 갱신 과정을 순서대로 정리해 보세요.
3. **플랫폼 철학**: Apple이 SwiftUI를 "Write Once, Run Anywhere" 대신 "Learn Once, Apply Anywhere"라고 부르는 이유를 iPhone과 Mac의 사용자 경험 차이로 설명해 보세요.
4. **실전 판단**: 다음 중 SwiftUI 단독으로 개발하기 가장 적합한 항목과 UIKit/AppKit 혼합을 고려해 볼 항목을 구분하고 이유를 적어 보세요.
   - 홈 화면 위젯(Widget)
   - 신규 할 일 관리 앱(iOS + macOS 동시 지원)
   - 10년 된 대규모 UIKit 쇼핑 앱의 마이페이지 개편
5. **문법 탐색**: `CounterView`에서 사용된 `@State`와 `some View`가 각각 Swift 언어의 어떤 기능(키워드/개념)에 해당하는지 조사해 간단히 메모해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정(Xcode)과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
