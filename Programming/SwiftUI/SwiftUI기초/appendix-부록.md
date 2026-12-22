# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: SwiftData 할 일 관리 앱](ch18-실전프로젝트할일앱.md) | [목차](00-목차.md)

---

이 부록은 SwiftUI 프로젝트를 개발할 때 옆에 펼쳐 두고 빠르게 찾아볼 수 있는 **핵심 레퍼런스**입니다. 속성 래퍼(Property Wrapper) 총정리, 자주 쓰는 Modifier 치트시트, UIKit과 SwiftUI의 대응 관계 및 상호 운용 코드, 그리고 공식 참고 자료를 한곳에 모았습니다.

---

## A.1 SwiftUI 속성 래퍼 및 매크로 총정리

현대적인 SwiftUI(iOS 17+ / macOS 14+)에서는 `@Observable`과 `SwiftData`의 도입으로 상태 관리 도구가 한층 단순해졌습니다.

| 속성 래퍼 / 매크로 | 소유권 | 용도 및 특징 | 대표 사용 예 |
| --- | --- | --- | --- |
| `@State` | 현재 뷰가 소유 | 뷰 내부의 단순 값 타입 상태(또는 `@Observable` 인스턴스 소유) | `@State private var count = 0` |
| `@Binding` | 부모 뷰가 소유 | 부모의 상태를 자식 뷰가 읽고 수정할 수 있는 양방향 참조 | `@Binding var isPresented: Bool` |
| `@Bindable` | 외부(`@Environment`/상위)에서 주입 | `@Observable` 객체의 프로퍼티에서 `$` 바인딩을 생성 | `@Bindable var item: TodoItem` |
| `@Observable` | 매크로 (참조 타입) | 클래스 프로퍼티 변경을 추적해 필요한 뷰만 갱신(Observation) | `@Observable final class CartStore` |
| `@Environment` | 시스템 또는 조상 뷰 | 다크 모드, 로케일, `dismiss`, `modelContext`, 커스텀 `@Observable` 주입 | `@Environment(\.dismiss) private var dismiss` |
| `@AppStorage` | `UserDefaults` | 앱 재실행 후에도 유지되는 가벼운 사용자 설정 값 | `@AppStorage("fontScale") var scale = 1.0` |
| `@SceneStorage` | 씬(Scene) 상태 | 앱이 백그라운드에서 종료된 뒤 복원할 화면별 임시 상태 | `@SceneStorage("selectedTab") var tab = 0` |
| `@FocusState` | 현재 뷰가 소유 | 텍스트 필드 등 입력 컨트롤의 키보드 포커스 제어 | `@FocusState private var isFocused: Bool` |
| `@Namespace` | 현재 뷰가 소유 | `matchedGeometryEffect` 등 뷰 간 매끄러운 전환 애니메이션 ID | `@Namespace private var heroNS` |
| `@ScaledMetric` | 현재 뷰가 소유 | Dynamic Type 글자 크기에 비례해 자동 조절되는 수치 | `@ScaledMetric var iconSize = 24.0` |
| `@Query` | `SwiftData` | 영구 저장소에서 모델 데이터를 조회하고 변경 시 자동 갱신 | `@Query(sort: \.createdAt) var items: [TodoItem]` |
| `@Model` | 매크로 (`SwiftData`) | 클래스를 `SwiftData` 영속 엔티티로 선언 | `@Model final class TodoItem` |

### 레거시 `ObservableObject` 패턴과의 대응

iOS 16 이하 프로젝트를 유지보수할 때 만나는 기존 패턴과 최신 패턴의 대응 관계는 다음과 같습니다.

| 기존 방식 (iOS 13~16) | 최신 권장 방식 (iOS 17+) |
| --- | --- |
| `class VM: ObservableObject` + `@Published` | `@Observable final class VM` |
| `@StateObject private var vm = VM()` | `@State private var vm = VM()` |
| `@ObservedObject var vm: VM` | `var vm: VM` (또는 바인딩 필요 시 `@Bindable var vm: VM`) |
| `.environmentObject(vm)` | `.environment(vm)` |
| `@EnvironmentObject var vm: VM` | `@Environment(VM.self) private var vm` |

---

## A.2 주요 Modifier 치트시트

SwiftUI의 수정자(Modifier)는 **호출 순서가 결과에 직접 영향을 줍니다.** 대표적으로 `.padding()`을 먼저 주고 `.background()`를 주면 배경이 여백까지 감싸지만, 반대로 하면 글자 주변에만 배경이 칠해집니다.

### 1. 레이아웃과 크기

| 수정자 | 설명 |
| --- | --- |
| `.frame(width:height:alignment:)` | 고정 크기 지정 |
| `.frame(maxWidth: .infinity, alignment: .leading)` | 가로 전체를 채우며 왼쪽 정렬 |
| `.padding(_:_:)` | 상하좌우 또는 특정 방향 여백 추가 |
| `.offset(x:y:)` | 레이아웃 영역은 유지한 채 시각적 위치만 이동 |
| `.ignoresSafeArea()` | 노치/홈 인디케이터 영역까지 배경 확장 |
| `.layoutPriority(_:)` | 공간이 부족할 때 어떤 뷰를 우선 보존할지 지정 |
| `.containerRelativeFrame(.horizontal)` | 부모 컨테이너 크기 기준으로 비율 배치 |

### 2. 색상, 폰트, 외형

| 수정자 | 설명 |
| --- | --- |
| `.font(.headline)` | Dynamic Type을 지원하는 시맨틱 폰트 지정 |
| `.foregroundStyle(.primary)` | 텍스트·심볼의 전경색 또는 그라데이션 지정 |
| `.background(_:in:)` | 배경색/머티리얼과 도형(`RoundedRectangle`, `Capsule`) 동시 적용 |
| `.overlay(alignment:content:)` | 뷰 위쪽에 배지·테두리 등 겹쳐 그리기 |
| `.clipShape(_:)` | 지정한 도형 모양으로 뷰를 잘라내기 |
| `.shadow(color:radius:x:y:)` | 그림자 효과 |
| `.opacity(_:)` | 투명도 조절 (`0.0` ~ `1.0`) |
| `.tint(_:)` | 버튼, 토글, 링크 등 컨트롤의 강조색 지정 |

### 3. 상호작용, 내비게이션, 모달

| 수정자 | 설명 |
| --- | --- |
| `.onTapGesture { ... }` | 탭 제스처 처리 |
| `.contentShape(Rectangle())` | 투명한 여백까지 포함해 터치 영역 확장 |
| `.disabled(_:)` | 컨트롤 비활성화 |
| `.navigationTitle(_:)` | `NavigationStack` 상단 제목 |
| `.toolbar { ... }` | 내비게이션 바/하단 바 액션 배치 |
| `.searchable(text:prompt:)` | 내비게이션 검색 바 연동 |
| `.sheet(isPresented:content:)` | 모달 시트 표시 |
| `.fullScreenCover(isPresented:content:)` | 전체 화면 모달 표시 (iOS) |
| `.alert(_:isPresented:actions:message:)` | 경고 대화상자 |
| `.confirmationDialog(_:isPresented:actions:)` | 하단 액션 시트 |
| `.swipeActions(edge:allowsFullSwipe:content:)` | `List` 행 스와이프 버튼 |

### 4. 생명주기와 접근성

| 수정자 | 설명 |
| --- | --- |
| `.task { await ... }` | 뷰 표시 시 비동기 작업 시작, 사라질 때 자동 취소 |
| `.task(id: value) { await ... }` | 특정 값이 바뀔 때마다 이전 작업 취소 후 재실행 |
| `.onAppear { ... }` / `.onDisappear { ... }` | 동기식 화면 진입/이탈 훅 |
| `.onChange(of: value) { old, new in ... }` | 값 변경 감지 |
| `.accessibilityLabel(_:)` | VoiceOver가 읽을 요소 이름 |
| `.accessibilityHint(_:)` | 탭 시 일어날 동작 안내 |
| `.accessibilityIdentifier(_:)` | XCUITest용 고유 식별자 |
| `.accessibilityHidden(_:)` | 장식 요소를 VoiceOver 탐색에서 제외 |

---

## A.3 UIKit ↔ SwiftUI 비교

기존 UIKit 경험이 있거나 실무에서 두 프레임워크를 섞어 써야 할 때 참고할 대응표입니다.

| 영역 | UIKit | SwiftUI |
| --- | --- | --- |
| 아키텍처 패러다임 | 명령형(Imperative), Delegate/DataSource | 선언형(Declarative), 상태 기반 자동 갱신 |
| 기본 화면 단위 | `UIViewController` / `UIView` | `struct ... : View` |
| 텍스트 표시 | `UILabel` | `Text` |
| 이미지 표시 | `UIImageView` | `Image` |
| 버튼 | `UIButton` | `Button` |
| 텍스트 입력 | `UITextField` / `UITextView` | `TextField` / `SecureField` / `TextEditor` |
| 스위치 / 슬라이더 | `UISwitch` / `UISlider` | `Toggle` / `Slider` |
| 목록 / 그리드 | `UITableView` / `UICollectionView` | `List` / `LazyVGrid` / `LazyHGrid` |
| 스택 배치 | `UIStackView` | `VStack` / `HStack` / `ZStack` |
| 스크롤 | `UIScrollView` | `ScrollView` |
| 내비게이션 | `UINavigationController` | `NavigationStack` / `NavigationSplitView` |
| 탭 바 | `UITabBarController` | `TabView` |
| 생명주기 | `viewDidLoad`, `viewWillAppear` | `.task`, `.onAppear`, `.onDisappear` |
| 오토레이아웃 | `NSLayoutConstraint` / SnapKit | 선언형 `frame`, `Spacer`, `padding`, `Layout` |

### UIKit과 SwiftUI 상호 운용하기

SwiftUI 앱 안에 아직 SwiftUI로 대체되지 않은 UIKit 컴포넌트(예: 특수 `MKMapView`, `UIActivityViewController` 등)를 넣으려면 `UIViewRepresentable`을, 반대로 UIKit 앱 안에 SwiftUI 화면을 넣으려면 `UIHostingController`를 사용합니다.

```swift
import SwiftUI
#if canImport(UIKit)
import UIKit

// 1. UIKit 뷰를 SwiftUI에서 감싸 사용하기
struct ActivityIndicatorView: UIViewRepresentable {
    var isAnimating: Bool

    func makeUIView(context: Context) -> UIActivityIndicatorView {
        UIActivityIndicatorView(style: .medium)
    }

    func updateUIView(_ uiView: UIActivityIndicatorView, context: Context) {
        isAnimating ? uiView.startAnimating() : uiView.stopAnimating()
    }
}

// 2. SwiftUI 뷰를 UIKit에서 띄우기
func makeProfileViewController() -> UIViewController {
    UIHostingController(rootView: Text("UIKit에서 열린 SwiftUI 화면"))
}
#endif
```

---

## A.4 공식 참고 자료

최신 SwiftUI와 Apple 플랫폼 생태계는 매년 WWDC에서 빠르게 발전합니다. 아래 공식 문서를 북마크해 두고 꾸준히 확인해 보세요.

- **Apple Developer — SwiftUI 공식 문서**: [https://developer.apple.com/documentation/swiftui](https://developer.apple.com/documentation/swiftui)
- **Apple SwiftUI 튜토리얼 (Landmarks 등)**: [https://developer.apple.com/tutorials/swiftui](https://developer.apple.com/tutorials/swiftui)
- **Apple Developer — SwiftData 문서**: [https://developer.apple.com/documentation/swiftdata](https://developer.apple.com/documentation/swiftdata)
- **Apple Developer — Observation 프레임워크**: [https://developer.apple.com/documentation/observation](https://developer.apple.com/documentation/observation)
- **Apple Developer — Swift Testing 문서**: [https://developer.apple.com/documentation/testing](https://developer.apple.com/documentation/testing)
- **Human Interface Guidelines (HIG)**: [https://developer.apple.com/design/human-interface-guidelines](https://developer.apple.com/design/human-interface-guidelines)
- **WWDC 비디오 아카이브**: [https://developer.apple.com/videos](https://developer.apple.com/videos)
- **SF Symbols 앱 다운로드**: [https://developer.apple.com/sf-symbols](https://developer.apple.com/sf-symbols)

---

## 요약

- 현대적 SwiftUI 상태 관리는 `@State`, `@Binding`, `@Observable`, `@Bindable`, `@Environment` 다섯 가지를 중심으로 이루어집니다.
- Modifier는 **호출 순서가 레이아웃과 시각 효과를 결정**하므로, 여백(`.padding`)과 배경(`.background`), 클리핑(`.clipShape`)의 순서를 항상 의식해야 합니다.
- UIKit과의 전환 과정에서도 `UIViewRepresentable`과 `UIHostingController`를 이용하면 기존 코드를 버리지 않고 점진적으로 SwiftUI를 도입할 수 있습니다.

---

## 연습문제

1. **속성 래퍼 점검**: `@StateObject`, `@ObservedObject`, `@EnvironmentObject`를 사용하는 레거시 예제 코드 하나를 골라 `@Observable`, `@State`, `@Bindable`, `@Environment` 조합으로 마이그레이션해 보세요.
2. **Modifier 순서 실험**: 같은 `Text("Hello")` 뷰에 `.padding()` → `.background(.yellow)` → `.cornerRadius(12)` 순서와 `.background(.yellow)` → `.padding()` 순서로 적용해 차이를 비교해 보세요.
3. **UIKit 브리지 실습**: `UIViewRepresentable`을 사용해 `UISearchBar` 또는 `UIPageControl`을 SwiftUI에서 쓸 수 있는 래퍼 뷰로 감싸 보세요.
4. **치트시트 보완**: 18장의 `TaskFlow` 프로젝트에서 실제로 사용한 수정자들을 위 A.2 표의 카테고리에 따라 직접 분류해 보세요.
5. **HIG 읽기**: Human Interface Guidelines에서 *Accessibility* 또는 *Dark Mode* 페이지를 읽고, 현재 학습 중인 프로젝트에 바로 적용할 개선 사항 3가지를 정리해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: SwiftData 할 일 관리 앱](ch18-실전프로젝트할일앱.md) | [목차](00-목차.md)
