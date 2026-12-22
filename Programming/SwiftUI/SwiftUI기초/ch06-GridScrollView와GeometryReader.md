# 6장. Grid, ScrollView와 GeometryReader

📖 [◀ 이전: 5장. 스택 레이아웃(VStack, HStack, ZStack)](ch05-스택레이아웃.md) | [목차](00-목차.md) | [다음: 7장. @State와 @Binding 기초 ▶](ch07-State와Binding.md)

---

`VStack`과 `HStack`은 1차원 배치에 최적화되어 있지만, 실제 앱 화면에는 행과 열을 동시에 맞추는 표(Table) 형태의 레이아웃이나 사진첩 같은 격자(Grid), 그리고 화면 크기를 넘어서는 콘텐츠를 부드럽게 탐색하는 스크롤 영역이 자주 등장합니다. 또한 어떤 경우에는 부모 컨테이너가 할당한 실제 크기를 읽어 동적으로 레이아웃을 조정해야 합니다.

이번 장에서는 SwiftUI의 2차원 격자 컨테이너(`Grid`, `LazyVGrid`, `LazyHGrid`), 한층 강력해진 현대적 `ScrollView` 기능, 그리고 `GeometryReader`와 그 대안인 `onGeometryChange`·`containerRelativeFrame`을 깊이 있게 살펴봅니다.

---

## 6.1 Grid: 정적 2차원 표 레이아웃

iOS 16부터 도입된 `Grid`는 `VStack`과 `HStack`을 중첩하지 않고도 **행과 열의 정렬을 자동으로 맞춰주는** 2차원 컨테이너입니다. 설정 요약표, 대시보드 지표 카드, 폼의 라벨-값 정렬 등에 매우 적합합니다.

```swift
import SwiftUI

struct AppSpecGridView: View {
    var body: some View {
        Grid(alignment: .leading, horizontalSpacing: 16, verticalSpacing: 12) {
            GridRow {
                Text("항목")
                    .font(.caption.bold())
                    .foregroundStyle(.secondary)
                Text("정보")
                    .font(.caption.bold())
                    .foregroundStyle(.secondary)
            }

            Divider()
                .gridCellUnsizedAxes(.horizontal)

            GridRow {
                Text("앱 이름")
                    .fontWeight(.medium)
                Text("하늘 노트")
            }

            GridRow {
                Text("버전")
                    .fontWeight(.medium)
                Text("2.4.0 (Build 108)")
            }

            GridRow {
                Text("최소 지원 OS")
                    .fontWeight(.medium)
                Text("iOS 17.0 / macOS 14.0")
            }

            GridRow {
                Text("동기화 방식")
                    .fontWeight(.medium)
                Text("iCloud 실시간 동기화 및 오프라인 캐시 지원")
                    .gridCellColumns(1)
            }
        }
        .padding()
        .background(.background.secondary, in: .rect(cornerRadius: 12))
    }
}
```

### Grid 핵심 수정자

- `gridCellColumns(_ count:)`: HTML의 `colspan`처럼 하나의 셀이 여러 열을 가로질러 차지하도록 합니다.
- `gridCellAnchor(_:)`: 특정 셀만 기본 정렬 대신 별도의 위치(`.center`, `.trailing` 등)에 배치합니다.
- `gridCellUnsizedAxes(_:)`: `Divider`나 `Color`처럼 적극적(Greedy)인 뷰가 `Grid` 전체의 열 너비를 필요 이상으로 넓히지 않도록 제한합니다.
- `gridColumnAlignment(_:)`: 특정 열 전체에 고유한 수평 정렬을 부여합니다.

> **참고**: `GridRow` 없이 `Grid` 바로 아래에 둔 뷰(예: `Divider()`)는 자동으로 **모든 열을 가로지르는 한 행**을 차지합니다.

---

## 6.2 LazyVGrid와 LazyHGrid: 동적 격자 레이아웃

수백 장의 사진이나 상품 카드를 격자 형태로 배치할 때는 `Grid` 대신 **지연 로딩(Lazy)** 을 지원하는 `LazyVGrid` 또는 `LazyHGrid`를 `ScrollView`와 함께 사용합니다.

### GridItem의 3가지 크기 전략

격자의 열(`columns`)이나 행(`rows`) 정의는 `GridItem` 배열로 전달합니다. `GridItem.Size`에는 3가지 옵션이 있습니다.

| 전략 | 설명 | 대표 활용 |
| :--- | :--- | :--- |
| `.fixed(CGFloat)` | 고정된 포인트 크기를 유지합니다. | 아이콘 툴바, 고정 폭 사이드 컬럼 |
| `.flexible(minimum:maximum:)` | 남은 공간을 균등하게 나눠 가집니다. | 2열·3열 상품 카드, 피드 격자 |
| `.adaptive(minimum:maximum:)` | 최소 너비 조건 안에서 들어갈 수 있는 최대 개수의 열을 자동 배치합니다. | iPhone/iPad/macOS 반응형 사진 갤러리 |

```swift
import SwiftUI

struct PhotoGalleryGridView: View {
    private let columns = [
        GridItem(.adaptive(minimum: 110, maximum: 180), spacing: 10)
    ]

    private let colors: [Color] = [
        .blue, .indigo, .purple, .pink, .orange, .teal, .mint, .cyan, .green
    ]

    var body: some View {
        ScrollView {
            LazyVGrid(columns: columns, spacing: 10) {
                ForEach(0..<30, id: \.self) { index in
                    RoundedRectangle(cornerRadius: 10)
                        .fill(colors[index % colors.count].gradient)
                        .aspectRatio(1, contentMode: .fit)
                        .overlay {
                            Text("#\(index + 1)")
                                .font(.headline)
                                .foregroundStyle(.white)
                        }
                }
            }
            .padding()
        }
    }
}
```

`.adaptive(minimum: 110)`을 사용하면 iPhone 세로 화면에서는 보통 3열, 가로 화면이나 iPad에서는 5~7열로 **별도의 분기 코드 없이 자동으로 반응형 레이아웃**이 완성됩니다.

### LazyHGrid로 수평 격자 구성

`LazyHGrid`는 가로 스크롤되는 여러 줄의 카드(예: App Store의 추천 앱 3줄 캐러셀)를 만들 때 유용합니다. `columns` 대신 `rows` 매개변수에 `[GridItem]`을 전달하고, 바깥쪽 `ScrollView`의 축을 `.horizontal`로 지정합니다.

```swift
import SwiftUI

struct HorizontalAppCarousel: View {
    private let rows = [
        GridItem(.fixed(64), spacing: 12),
        GridItem(.fixed(64), spacing: 12)
    ]

    var body: some View {
        ScrollView(.horizontal, showsIndicators: false) {
            LazyHGrid(rows: rows, spacing: 16) {
                ForEach(1...12, id: \.self) { number in
                    HStack(spacing: 12) {
                        RoundedRectangle(cornerRadius: 12)
                            .fill(.blue.gradient)
                            .frame(width: 56, height: 56)

                        VStack(alignment: .leading) {
                            Text("추천 앱 \(number)")
                                .font(.subheadline.bold())
                            Text("생산성 도구")
                                .font(.caption)
                                .foregroundStyle(.secondary)
                        }
                        Spacer()
                    }
                    .frame(width: 210)
                }
            }
            .padding(.horizontal)
        }
    }
}
```

---

## 6.3 현대적인 ScrollView 활용

iOS 17 이상에서 `ScrollView`는 단순한 스크롤 컨테이너를 넘어 캐러셀, 페이징, 스크롤 위치 추적, 전환 애니메이션까지 선언적으로 지원하는 강력한 도구가 되었습니다.

### 기본 스크롤 설정과 페이징(Paging)

`scrollTargetLayout()`과 `scrollTargetBehavior(_:)`를 조합하면 카드 단위 스냅이나 전체 화면 페이징을 단 몇 줄로 구현할 수 있습니다.

```swift
import SwiftUI

struct CardCarouselView: View {
    private let titles = ["디자인 시스템", "레이아웃 엔진", "상태 관리", "성능 최적화"]

    var body: some View {
        ScrollView(.horizontal) {
            HStack(spacing: 16) {
                ForEach(titles, id: \.self) { title in
                    RoundedRectangle(cornerRadius: 20)
                        .fill(.indigo.gradient)
                        .frame(height: 180)
                        .containerRelativeFrame(.horizontal, count: 1, span: 1, spacing: 32)
                        .overlay {
                            Text(title)
                                .font(.title2.bold())
                                .foregroundStyle(.white)
                        }
                        .scrollTransition(.animated.threshold(.visible(0.7))) { content, phase in
                            content
                                .opacity(phase.isIdentity ? 1.0 : 0.75)
                                .scaleEffect(phase.isIdentity ? 1.0 : 0.94)
                        }
                }
            }
            .scrollTargetLayout()
        }
        .contentMargins(.horizontal, 20, for: .scrollContent)
        .scrollTargetBehavior(.viewAligned)
        .scrollIndicators(.hidden)
    }
}
```

위 예제에서 쓰인 현대적 수정자들의 역할은 다음과 같습니다.

- `contentMargins(_:for:)`: 스크롤 영역을 자르지 않으면서 콘텐츠 시작·끝 여백을 안전하게 확보합니다.
- `scrollTargetLayout()`: `HStack`의 각 자식을 스냅 대상으로 등록합니다.
- `scrollTargetBehavior(.viewAligned)`: 스크롤을 멈췄을 때 가장 가까운 카드에 맞춰 부드럽게 정렬됩니다. (`.paging`을 쓰면 화면 페이지 단위로 멈춥니다.)
- `scrollTransition`: 카드가 뷰포트 중앙(`isIdentity`)에 있는지 벗어났는지에 따라 투명도와 크기를 자연스럽게 보간합니다.

### ScrollViewReader로 특정 위치로 이동

채팅 화면의 최신 메시지 이동이나 긴 문서의 목차 점프에는 `ScrollViewReader`를 사용합니다.

```swift
import SwiftUI

struct ScrollJumpView: View {
    var body: some View {
        ScrollViewReader { proxy in
            VStack(spacing: 0) {
                HStack {
                    Button("맨 위로") {
                        withAnimation {
                            proxy.scrollTo(0, anchor: .top)
                        }
                    }
                    Spacer()
                    Button("50번으로 이동") {
                        withAnimation {
                            proxy.scrollTo(50, anchor: .center)
                        }
                    }
                }
                .padding()
                .background(.bar)

                ScrollView {
                    LazyVStack(spacing: 8) {
                        ForEach(0..<100, id: \.self) { index in
                            Text("행 번호 \(index)")
                                .frame(maxWidth: .infinity, alignment: .leading)
                                .padding()
                                .background(.background.secondary, in: .rect(cornerRadius: 8))
                                .id(index)
                        }
                    }
                    .padding()
                }
            }
        }
    }
}
```

`proxy.scrollTo(_:anchor:)`가 정상 작동하려면 반드시 대상 뷰에 `.id(_:)` 수정자로 고유 식별자를 부여해야 합니다.

> **참고**: iOS 17부터는 `scrollPosition(id:)` 바인딩을 사용해 `ScrollViewReader` 없이도 현재 보이는 항목의 ID를 읽고 바꿀 수 있습니다. 양방향 스크롤 위치 동기화가 필요하다면 `scrollPosition(id:)`를 우선 고려해 보세요.

---

## 6.4 containerRelativeFrame: 비율 기반 크기 지정

예전에는 "부모 화면 너비의 절반", "가로 화면에 카드 2.5장 표시" 같은 비율 기반 크기를 만들려고 무조건 `GeometryReader`를 꺼내 들었습니다. 하지만 최신 SwiftUI에서는 `containerRelativeFrame`을 사용하는 것이 훨씬 간결하고 레이아웃 부작용도 없습니다.

```swift
import SwiftUI

struct ProportionalCardsView: View {
    var body: some View {
        ScrollView(.horizontal, showsIndicators: false) {
            HStack(spacing: 12) {
                ForEach(1...6, id: \.self) { index in
                    RoundedRectangle(cornerRadius: 16)
                        .fill(.teal.gradient)
                        .frame(height: 140)
                        .containerRelativeFrame(
                            .horizontal,
                            count: 5,
                            span: 2,
                            spacing: 12
                        )
                        .overlay {
                            Text("카드 \(index)")
                                .font(.headline)
                                .foregroundStyle(.white)
                        }
                }
            }
            .padding(.horizontal)
        }
    }
}
```

`count: 5, span: 2`는 "가장 가까운 컨테이너(여기서는 `ScrollView`)의 너비를 5등분한 뒤, 그중 2칸만큼의 너비를 차지하라"는 의미입니다. 즉 한 화면에 정확히 **2.5장**이 보이도록 자동 계산됩니다.

---

## 6.5 GeometryReader의 원리와 올바른 사용법

`GeometryReader`는 부모 뷰가 자신에게 제안한 **크기와 좌표계 정보(`GeometryProxy`)** 를 자식 뷰 클로저로 전달해 주는 컨테이너입니다.

### GeometryProxy가 제공하는 주요 정보

- `proxy.size`: 부모로부터 할당받은 `CGSize(width, height)`
- `proxy.safeAreaInsets`: 상·하·좌·우 안전 영역 여백
- `proxy.frame(in:)`: `.local`(자기 자신 기준), `.global`(전체 화면 기준), 또는 `.named("...")`(커스텀 좌표 공간 기준)에서의 위치와 크기

```swift
import SwiftUI

struct ResponsiveProgressBar: View {
    let progress: Double // 0.0 ... 1.0

    var body: some View {
        GeometryReader { proxy in
            ZStack(alignment: .leading) {
                Capsule()
                    .fill(.quaternary)

                Capsule()
                    .fill(.blue.gradient)
                    .frame(width: max(0, min(proxy.size.width * progress, proxy.size.width)))
            }
        }
        .frame(height: 12)
    }
}
```

### GeometryReader 사용 시 반드시 주의할 점

`GeometryReader`는 매우 **적극적(Greedy)인 뷰**입니다. 부모가 제안하는 모든 가로·세로 공간을 전부 삼켜버리려는 성질이 있으며, 내부 자식 뷰를 기본적으로 **좌상단(`.topLeading`)** 에 배치합니다.

따라서 `GeometryReader`를 아무 제한 없이 `VStack` 안에 넣으면 다른 뷰들을 밀어내며 화면 대부분을 차지해 버립니다. 이를 방지하려면 다음 원칙을 지키세요.

1. 위 진행 막대 예제처럼 `.frame(height: 12)`로 불필요한 축의 크기를 제한합니다.
2. 단순히 크기 값만 state로 읽어오고 싶을 때는 `GeometryReader`로 전체 뷰를 감싸지 말고, `.background` 안에 숨기거나 iOS 18의 `.onGeometryChange`를 사용합니다.
3. 비율로 크기를 나누는 목적이라면 `containerRelativeFrame`을 먼저 검토합니다.

### onGeometryChange로 부작용 없이 크기 관찰하기

```swift
import SwiftUI

struct MeasuredHeaderView: View {
    @State private var headerHeight: CGFloat = 0

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("실시간으로 측정된 높이: \(Int(headerHeight))pt")
                .font(.caption)
                .foregroundStyle(.secondary)

            Text("화면 너비나 Dynamic Type 크기가 바뀌어도 높이가 자동으로 다시 계산됩니다.")
                .font(.title3.bold())
                .padding()
                .frame(maxWidth: .infinity, alignment: .leading)
                .background(.blue.opacity(0.1), in: .rect(cornerRadius: 12))
                .onGeometryChange(for: CGFloat.self) { proxy in
                    proxy.size.height
                } action: { newHeight in
                    headerHeight = newHeight
                }
        }
        .padding()
    }
}
```

`onGeometryChange`는 기존 레이아웃 크기에 전혀 영향을 주지 않으면서, 지정한 기하 값(`CGFloat`, `CGSize`, `CGRect` 등 `Equatable` 타입)이 실제로 변할 때만 `action` 클로저를 호출하므로 성능과 안정성이 매우 뛰어납니다.

---

## 6.6 어떤 레이아웃 도구를 선택할까?

| 요구사항 | 권장 컨테이너 / 수정자 |
| :--- | :--- |
| 10~20개 이하의 정렬된 표·설정 정보 | `Grid` + `GridRow` |
| 수십~수천 개의 동적 사진·카드 격자 | `ScrollView` + `LazyVGrid` / `LazyHGrid` |
| 화면 폭에 맞춘 스냅 캐러셀·페이징 | `ScrollView` + `scrollTargetLayout` + `scrollTargetBehavior` |
| 컨테이너 너비/높이 대비 비율 크기 | `containerRelativeFrame` |
| 다른 뷰의 크기에 영향 없이 치수만 읽기 | `onGeometryChange` |
| 자식 뷰의 렌더링 자체가 `proxy.size`에 직접 의존 | `GeometryReader` (크기 제한 필수) |

---

## 요약

- `Grid`와 `GridRow`는 중첩 스택 없이 행과 열 정렬이 맞는 정적 2차원 레이아웃을 구성합니다.
- 대량의 격자 항목에는 `LazyVGrid`·`LazyHGrid`를 사용하고, `GridItem`의 `.fixed`, `.flexible`, `.adaptive` 전략으로 반응형 열/행 구조를 설계합니다.
- 현대적 `ScrollView`는 `scrollTargetLayout()`, `scrollTargetBehavior(.viewAligned)`, `scrollTransition`, `contentMargins`를 조합해 부드러운 캐러셀과 페이징을 손쉽게 구현합니다.
- `ScrollViewReader`의 `scrollTo(_:anchor:)`는 `.id(_:)`로 식별된 뷰로 프로그래밍 방식의 스크롤 이동을 지원합니다.
- `GeometryReader`는 제안된 모든 공간을 차지하므로 남용을 피하고, 비율 크기는 `containerRelativeFrame`, 단순 치수 관찰은 `onGeometryChange`를 우선 사용합니다.

---

## 연습문제

1. `Grid`와 `GridRow`를 사용해 주간 학습 시간표(요일, 과목, 시간)를 구현하고, 제목 행 아래에 `gridCellUnsizedAxes(.horizontal)`이 적용된 `Divider`를 배치해 보세요.
2. `LazyVGrid`와 `GridItem(.adaptive(minimum: 100))`을 사용해 색상 타일 40개를 표시하고, 시뮬레이터를 세로/가로로 회전했을 때 열 개수가 자동으로 변하는지 확인해 보세요.
3. `ScrollView(.horizontal)`과 `scrollTargetBehavior(.viewAligned)`, `scrollTransition`을 조합해 현재 중앙에 있는 카드만 크기가 `1.0`, 양옆 카드는 `0.9`로 축소되는 캐러셀을 만들어 보세요.
4. `ScrollViewReader`를 이용해 1부터 100까지의 항목 리스트를 만들고, 화면 상단의 검색 입력 숫자나 버튼 탭에 따라 해당 번호의 항목이 화면 중앙에 오도록 스크롤해 보세요.
5. `GeometryReader`로 만든 막대그래프 뷰와 `containerRelativeFrame`으로 만든 카드 뷰의 레이아웃 동작 차이를 직접 비교하고, 어떤 상황에서 각각이 유리한지 정리해 보세요.

---

📖 [◀ 이전: 5장. 스택 레이아웃(VStack, HStack, ZStack)](ch05-스택레이아웃.md) | [목차](00-목차.md) | [다음: 7장. @State와 @Binding 기초 ▶](ch07-State와Binding.md)
