# 3장. View 프로토콜과 수정자(Modifier)

📖 [◀ 이전: 2장. 개발 환경 설정(Xcode)과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 텍스트, 이미지와 SF Symbols ▶](ch04-텍스트이미지와SFSymbols.md)

---

SwiftUI에서 화면을 구성하는 모든 요소는 단 하나의 규칙을 따릅니다. 바로 **`View` 프로토콜을 준수하는 값**이라는 점입니다. 텍스트도 `View`, 버튼도 `View`, 여백을 주는 `Spacer`도 `View`, 심지어 여러분이 직접 만드는 전체 화면도 `View`입니다. 그리고 이러한 뷰의 모양, 크기, 여백, 동작을 다듬는 도구가 바로 **수정자(Modifier)**입니다.

이 장에서는 `View` 프로토콜과 불투명 반환 타입 `some View`의 원리, 수정자가 뷰를 **감싸는(Wrapping)** 방식으로 동작하는 이유, 그리고 초보자가 가장 자주 실수하는 **수정자 적용 순서**를 깊이 있게 다룹니다. 또한 커스텀 수정자(`ViewModifier`)와 뷰 분해 기법으로 깔끔하고 재사용 가능한 코드를 작성하는 방법을 익힙니다.

---

## 3.1 `View` 프로토콜의 구조

SwiftUI의 `View` 프로토콜은 놀라울 정도로 단순하게 정의되어 있습니다.

```swift
public protocol View {
    associatedtype Body: View
    @ViewBuilder var body: Self.Body { get }
}
```

단 하나의 요구 사항, **`body`라는 읽기 전용 계산 프로퍼티**만 구현하면 어떤 타입이든 SwiftUI 뷰가 될 수 있습니다.

- `associatedtype Body: View`: `body`가 반환하는 구체적인 타입은 뷰마다 달라도 되지만, 그 타입 역시 반드시 `View`를 준수해야 합니다.
- `@ViewBuilder`: `body` 안에서 `return` 키워드 없이 여러 개의 뷰를 나열하거나 `if`/`switch` 조건문을 사용할 수 있게 해 주는 **결과 빌더(Result Builder)**입니다.

### 왜 `struct`를 기본으로 사용할까?

SwiftUI에서 뷰는 거의 항상 클래스(`class`)가 아니라 **구조체(`struct`)**로 만듭니다.

1. **가벼운 비용**: 구조체는 값 타입이며 스택에 저장되므로 수백 번 생성하고 비교해도 부담이 적습니다.
2. **예측 가능한 상태**: 뷰 자체는 화면의 "설계도(스냅샷)"일 뿐이며, 참조가 여기저기 공유되면서 의도치 않게 변하는 문제가 없습니다.
3. **상속 불필요**: UIKit처럼 `UIView`를 상속해 수십 개의 메서드를 물려받을 필요 없이 `View` 프로토콜만 채택하면 깔끔합니다.

```swift
import SwiftUI

struct GreetingCard: View {
    let name: String

    var body: some View {
        VStack(alignment: .leading, spacing: 6) {
            Text("반갑습니다, \(name)님!")
                .font(.headline)
            Text("오늘도 즐거운 SwiftUI 코딩 되세요.")
                .font(.subheadline)
                .foregroundStyle(.secondary)
        }
        .padding()
    }
}
```

---

## 3.2 `some View` (불투명 반환 타입) 이해하기

SwiftUI 코드를 처음 보면 가장 낯선 문법이 `var body: some View`입니다.

`some View`는 Swift 5.1에서 도입된 **불투명 반환 타입(Opaque Return Type)**으로, 다음과 같은 의미를 가집니다.

> "`body`는 정확히 **하나의 구체적인 타입**을 반환하지만, 호출하는 쪽에 그 복잡한 실제 타입 이름까지 드러내지는 않겠다."

예를 들어 위 `GreetingCard`의 실제 반환 타입은 내부적으로 대략 다음과 같이 복잡합니다.

```swift
ModifiedContent<
    VStack<TupleView<(
        ModifiedContent<Text, _EnvironmentKeyWritingModifier<Font?>>,
        ModifiedContent<ModifiedContent<Text, _EnvironmentKeyWritingModifier<Font?>>, _ForegroundStyleModifier<HierarchicalShapeStyle>>
    )>>,
    _PaddingLayout
>
```

수정자를 하나 추가할 때마다 이 중첩된 제네릭 타입을 개발자가 직접 써야 한다면 SwiftUI는 사실상 사용할 수 없을 것입니다. `some View` 덕분에 컴파일러는 내부적으로 정확한 타입을 알고 있어 **성능 최적화와 타입 안정성**을 그대로 유지하면서도, 개발자는 간결하게 `some View`만 적을 수 있습니다.

### 주의할 점: `some View`는 항상 단일 타입이어야 한다

`some View`는 "아무 `View`나 반환해도 된다"(`any View`)는 뜻이 아닙니다. 다음 코드는 `if` 분기와 `else` 분기가 서로 다른 타입(`Text`와 `Image`)을 반환하므로 **일반 Swift 함수에서는 컴파일 오류**가 납니다.

```swift
// 일반 함수에서는 컴파일 오류 발생!
func makeBadge(isReady: Bool) -> some View {
    if isReady {
        return Text("준비 완료")
    } else {
        return Image(systemName: "clock")
    }
}
```

그런데 `View`의 `body` 안에서는 왜 `if`/`else`로 서로 다른 뷰를 반환할 수 있을까요? 앞서 본 **`@ViewBuilder`** 덕분입니다. `@ViewBuilder`는 서로 다른 분기의 뷰들을 하나의 `_ConditionalContent<Text, Image>` 타입으로 묶어 주기 때문입니다. 일반 헬퍼 함수나 계산 프로퍼티에서도 같은 방식을 쓰고 싶다면 `@ViewBuilder`를 붙이면 됩니다.

```swift
@ViewBuilder
func makeBadge(isReady: Bool) -> some View {
    if isReady {
        Text("준비 완료")
    } else {
        Image(systemName: "clock")
    }
}
```

---

## 3.3 수정자(Modifier)의 동작 원리

UIKit에서는 `label.textColor = .blue`처럼 **기존 객체의 속성을 직접 변경**했습니다. 하지만 SwiftUI의 수정자는 전혀 다르게 동작합니다.

> SwiftUI의 수정자는 기존 뷰를 변경하는 것이 아니라, **기존 뷰를 감싸는 새로운 뷰(`ModifiedContent`)를 반환**합니다.

메서드 체이닝으로 `.padding()`, `.background(.blue)`, `.clipShape(.rect(cornerRadius: 12))`를 차례로 호출하면, 실제로는 다음과 같은 **양파 껍질(중첩 래퍼)** 구조가 만들어집니다.

```swift
Text("SwiftUI")
    .font(.headline)                      // 1. 글꼴이 적용된 Text
    .foregroundStyle(.white)              // 2. 흰색 글자색으로 감쌈
    .padding()                            // 3. 안쪽 여백으로 감쌈
    .background(.blue)                    // 4. 여백까지 포함한 영역을 파란 배경으로 감쌈
    .clipShape(.rect(cornerRadius: 12))   // 5. 모서리를 둥글게 자름
```

이 "감싸기(Wrapping)" 원리 하나만 정확히 기억하면 SwiftUI 레이아웃의 80% 이상을 자연스럽게 이해할 수 있습니다.

---

## 3.4 핵심 원리: 수정자 적용 순서가 결과를 바꾼다

수정자가 뷰를 바깥쪽으로 한 겹씩 감싸기 때문에, **적용 순서에 따라 화면 결과가 완전히 달라집니다.**

![SwiftUI Modifier 적용 순서](images/ch03-modifier-order.svg)

가장 대표적인 예시로 `.padding()`과 `.background()`의 순서를 비교해 봅시다.

```swift
import SwiftUI

struct ModifierOrderView: View {
    var body: some View {
        VStack(spacing: 24) {
            // 케이스 A: padding 먼저, background 나중
            Text("여백 → 배경")
                .font(.headline)
                .foregroundStyle(.white)
                .padding(20)
                .background(.blue)

            // 케이스 B: background 먼저, padding 나중
            Text("배경 → 여백")
                .font(.headline)
                .foregroundStyle(.white)
                .background(.blue)
                .padding(20)
                .border(.gray.opacity(0.4), width: 1)
        }
        .padding()
    }
}

#Preview {
    ModifierOrderView()
}
```

- **케이스 A (`.padding()` → `.background(.blue)`)**: 먼저 텍스트 주변에 20pt 여백을 만든 뒤, 그 넓어진 전체 영역에 파란색 배경을 칠합니다. 버튼이나 배지 모양을 만들 때 원하는 형태가 바로 이것입니다.
- **케이스 B (`.background(.blue)` → `.padding()`)**: 텍스트에 딱 붙은 크기만큼만 파란색 배경을 칠한 뒤, 그 바깥에 20pt의 투명한 여백을 추가합니다. 바깥 테두리를 보면 여백이 파란색 밖에 생겼다는 점을 한눈에 확인할 수 있습니다.

### 순서가 특히 중요한 다른 조합들

| 조합 | 먼저 적용 → 나중 적용 | 결과 |
|---|---|---|
| `frame` + `background` | `.frame(width: 200)` → `.background(.yellow)` | 200pt 너비 전체가 노란색 |
| `background` + `frame` | `.background(.yellow)` → `.frame(width: 200)` | 글자 크기만큼만 노란색 |
| `padding` + `border` | `.padding()` → `.border(.red)` | 여백 바깥쪽에 빨간 테두리 |
| `border` + `padding` | `.border(.red)` → `.padding()` | 글자에 딱 붙은 빨간 테두리 + 바깥 여백 |
| `background` + `clipShape` | `.background(.blue)` → `.clipShape(.capsule)` | 배경이 캡슐 모양으로 잘림 |
| `opacity` + `background` | `.opacity(0.3)` → `.background(.blue)` | 글자만 반투명, 배경은 선명 |

> **팁**: 헷갈릴 때는 항상 **안쪽에서 바깥쪽으로** 읽어 보세요. "텍스트를 만들고 → 여백을 주고 → 배경을 칠하고 → 모서리를 둥글게 자르고 → 그림자를 넣는다"처럼 순서대로 감싸 나가는 상상을 하면 실수가 크게 줄어듭니다.

---

## 3.5 자주 쓰는 수정자 분류

SwiftUI에는 수백 개의 수정자가 있지만, 입문 단계에서는 역할별로 다음 네 그룹을 익혀 두면 충분합니다.

1. **콘텐츠·스타일 수정자**: `.font(_:)`, `.foregroundStyle(_:)`, `.bold()`, `.italic()`, `.lineLimit(_:)`
   - 주로 텍스트나 이미지 자체의 모양을 바꿉니다.
   - `.font(_:)`와 `.foregroundStyle(_:)`처럼 **환경(Environment)으로 전파되는 수정자**는 상위 컨테이너(`VStack` 등)에 한 번만 붙여도 내부 자식 뷰에 일괄 적용됩니다.
2. **레이아웃·여백 수정자**: `.padding(_:)`, `.frame(width:height:alignment:)`, `.offset(x:y:)`, `.fixedSize()`
   - 뷰의 크기와 배치 공간을 조정합니다.
3. **장식·배경 수정자**: `.background(_:)`, `.overlay(_:)`, `.clipShape(_:)`, `.cornerRadius` 대신 `.clipShape(.rect(cornerRadius:))`, `.shadow(radius:)`, `.border(_:width:)`
   - iOS 17+에서는 `cornerRadius(_:)`보다 명확한 도형 기반의 `.clipShape(.rect(cornerRadius: 12))`나 `.background(.blue, in: .rect(cornerRadius: 12))` 스타일을 권장합니다.
4. **상호작용·접근성 수정자**: `.onTapGesture`, `.disabled(_:)`, `.accessibilityLabel(_:)`, `.tint(_:)`

```swift
VStack(alignment: .leading, spacing: 8) {
    Text("상위 컨테이너 수정자 예시")
        .font(.headline)
    Text("자식 뷰는 부모의 foregroundStyle을 자동으로 상속합니다.")
        .font(.subheadline)
    Text("개별 지정하면 부모 값을 덮어씁니다.")
        .font(.subheadline)
        .foregroundStyle(.blue)
}
.foregroundStyle(.secondary)
.padding()
.background(.thinMaterial, in: .rect(cornerRadius: 16))
```

---

## 3.6 커스텀 `ViewModifier`로 스타일 재사용하기

앱을 만들다 보면 카드 스타일, 강조 배지, 기본 버튼 꾸미기 등 **똑같은 수정자 조합**을 여러 화면에서 반복하게 됩니다. 이때는 `ViewModifier` 프로토콜로 스타일을 추상화할 수 있습니다.

```swift
import SwiftUI

struct CardStyle: ViewModifier {
    var cornerRadius: CGFloat = 16

    func body(content: Content) -> some View {
        content
            .padding()
            .frame(maxWidth: .infinity, alignment: .leading)
            .background(.background, in: .rect(cornerRadius: cornerRadius))
            .shadow(color: .black.opacity(0.08), radius: 10, y: 4)
    }
}

extension View {
    func cardStyle(cornerRadius: CGFloat = 16) -> some View {
        modifier(CardStyle(cornerRadius: cornerRadius))
    }
}
```

이제 어떤 뷰에서든 `.cardStyle()` 한 줄만으로 일관된 카드 디자인을 적용할 수 있습니다.

```swift
struct DashboardView: View {
    var body: some View {
        VStack(spacing: 16) {
            VStack(alignment: .leading, spacing: 4) {
                Text("오늘의 학습")
                    .font(.headline)
                Text("3장 완료까지 10분 남았습니다.")
                    .foregroundStyle(.secondary)
            }
            .cardStyle()

            Text("간단한 안내 문구")
                .cardStyle(cornerRadius: 24)
        }
        .padding()
        .background(Color(.systemGroupedBackground))
    }
}
```

> **참고**: 단순한 스타일 조합이라면 `extension View` 메서드로 바로 감싸도 되지만, 내부에 `@State` 같은 자체 상태가 필요하거나 명확한 이름을 부여하고 싶을 때는 `ViewModifier` 구조체를 만드는 것이 훨씬 깔끔합니다.

---

## 3.7 뷰 분해(View Extraction)로 `body` 깔끔하게 유지하기

하나의 `body`가 80~100줄을 넘어가기 시작하면 읽기 어려울 뿐 아니라, Swift 컴파일러의 타입 추론 속도도 느려져 **"The compiler is unable to type-check this expression in reasonable time"** 같은 오류를 만나기 쉽습니다.

이때는 의미 단위로 뷰를 분리하는 습관을 들이세요.

1. **별도의 `struct` 뷰로 분리**: 재사용 가능성이 있거나 자체 `@State`를 가지는 경우 가장 권장됩니다. SwiftUI의 diffing 최적화에도 유리합니다.
2. **계산 프로퍼티(`private var header: some View`)로 분리**: 현재 뷰 내부의 상태에 밀접하게 의존하고 다른 곳에서 쓰지 않을 작은 조각에 적합합니다.

```swift
struct ProfileCardView: View {
    let name: String
    let role: String

    var body: some View {
        HStack(spacing: 14) {
            avatar
            userInfo
            Spacer()
        }
        .cardStyle()
    }

    private var avatar: some View {
        Image(systemName: "person.circle.fill")
            .font(.system(size: 48))
            .foregroundStyle(.tint)
    }

    private var userInfo: some View {
        VStack(alignment: .leading, spacing: 2) {
            Text(name)
                .font(.headline)
            Text(role)
                .font(.subheadline)
                .foregroundStyle(.secondary)
        }
    }
}
```

Xcode에서는 에디터에서 뷰 코드를 드래그한 뒤 **`Cmd + 클릭` → Extract Subview**를 선택하면 자동으로 별도 구조체로 분리해 줍니다.

---

## 요약

- **`View` 프로토콜**은 `var body: some View` 하나만 요구하며, SwiftUI의 모든 UI 요소는 값 타입(`struct`) 기반의 `View`입니다.
- **`some View`**는 구체적인 타입을 숨기면서도 컴파일러가 단일 타입임을 알게 해 주는 불투명 반환 타입입니다. `@ViewBuilder` 덕분에 `body` 안에서 조건문으로 다양한 뷰를 조합할 수 있습니다.
- 수정자(Modifier)는 뷰를 직접 고치는 것이 아니라 **기존 뷰를 감싸는 새로운 뷰를 반환**합니다.
- 따라서 **수정자의 적용 순서**에 따라 여백, 배경, 테두리, 클리핑 결과가 크게 달라지며, 항상 안쪽에서 바깥쪽으로 감싸 나가는 흐름으로 읽어야 합니다.
- 반복되는 수정자 조합은 **`ViewModifier` + `extension View`**로 재사용하고, 길어진 `body`는 **하위 구조체나 계산 프로퍼티**로 분해하면 가독성과 컴파일 성능이 함께 좋아집니다.

---

## 연습문제

1. **개념 이해**: `some View`를 사용하는 이유를 "타입 안정성"과 "가독성" 두 가지 측면에서 설명해 보세요.
2. **순서 예측**: 다음 두 코드의 화면 결과가 어떻게 다른지 실행 전에 예측해 보고, `#Preview`로 확인해 보세요.
   - `Text("Hi").padding(16).border(.blue, width: 2)`
   - `Text("Hi").border(.blue, width: 2).padding(16)`
3. **배지 만들기**: `Text("NEW")`에 `.font(.caption.bold())`, `.foregroundStyle(.white)`, `.padding(.horizontal, 10)`, `.padding(.vertical, 4)`, `.background(.red, in: .capsule)`을 적용해 캡슐형 배지를 만들어 보세요.
4. **커스텀 Modifier**: 위에서 만든 배지 스타일을 `BadgeModifier: ViewModifier`와 `extension View`의 `.badgeStyle(color:)` 메서드로 추출해 색상(`color`)을 바꿀 수 있게 만들어 보세요.
5. **뷰 분해**: 2장에서 만든 인사하기 카드의 `body`를 `iconView`, `titleSection`, `actionButton` 세 개의 계산 프로퍼티 또는 하위 뷰로 깔끔하게 리팩토링해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정(Xcode)과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 텍스트, 이미지와 SF Symbols ▶](ch04-텍스트이미지와SFSymbols.md)
