# 4장. 텍스트, 이미지와 SF Symbols

📖 [◀ 이전: 3장. View 프로토콜과 수정자(Modifier)](ch03-View와Modifier.md) | [목차](00-목차.md) | [다음: 5장. 스택 레이아웃(VStack, HStack, ZStack) ▶](ch05-스택레이아웃.md)

---

대부분의 앱 화면은 결국 **정보를 읽게 해 주는 텍스트**, **시선을 끌고 맥락을 전달하는 이미지**, 그리고 **기능을 직관적으로 표현하는 아이콘**으로 이루어집니다. SwiftUI는 이 세 가지 기본 요소를 매우 우아하게 다루며, 특히 Apple이 직접 디자인해 수천 개의 벡터 아이콘을 기본 제공하는 **SF Symbols**는 SwiftUI 개발의 생산성을 크게 끌어올려 줍니다.

이 장에서는 `Text`로 글꼴·색상·다이나믹 타입·마크다운을 다루는 법, `Image`로 에셋 이미지를 비율 깨짐 없이 배치하는 법, 그리고 SF Symbols의 렌더링 모드·심볼 효과(iOS 17+/macOS 14+)와 `Label` 조합을 실전 예제와 함께 살펴봅니다.

---

## 4.1 `Text`: 텍스트 표시와 타이포그래피

가장 기본이 되는 뷰는 문자열을 화면에 표시하는 `Text`입니다.

### 시맨틱 폰트와 다이나믹 타입

실무에서는 `.font(.system(size: 16))`처럼 고정 크기를 쓰기보다 **시맨틱(Semantic) 폰트 스타일**을 우선 사용해야 합니다.

```swift
VStack(alignment: .leading, spacing: 6) {
    Text("대제목 (largeTitle)").font(.largeTitle)
    Text("제목 (title)").font(.title)
    Text("제목 2 (title2)").font(.title2)
    Text("제목 3 (title3)").font(.title3)
    Text("헤드라인 (headline)").font(.headline)
    Text("본문 (body)").font(.body)
    Text("서브헤드라인 (subheadline)").font(.subheadline)
    Text("각주 (footnote)").font(.footnote)
    Text("캡션 (caption)").font(.caption)
}
```

시맨틱 폰트를 사용하면 사용자가 기기 설정에서 글자 크기를 키우거나 줄일 때(**Dynamic Type**) 앱 전체의 글자 크기가 비율에 맞춰 자연스럽게 조절됩니다.

### 굵기, 기울임, 자간, 줄 간격 꾸미기

SwiftUI에서는 스타일 수정자를 체이닝해 세밀한 타이포그래피를 표현할 수 있습니다.

```swift
VStack(alignment: .leading, spacing: 12) {
    Text("굵고 둥근 디자인의 제목")
        .font(.title2.bold())
        .fontDesign(.rounded)

    Text("이 문장은 최대 두 줄까지만 표시되며, 넘치는 뒷부분은 말줄임표로 자연스럽게 처리됩니다. SwiftUI의 Text 수정자를 조합해 가독성을 높여 보세요.")
        .font(.body)
        .lineLimit(2)
        .lineSpacing(6)
        .multilineTextAlignment(.leading)

    Text("TRACKING EXAMPLE")
        .font(.caption.weight(.semibold))
        .tracking(2.0)
        .foregroundStyle(.secondary)
}
.padding()
```

자주 쓰이는 `Text` 전용 수정자는 다음과 같습니다.

| 수정자 | 역할 |
|---|---|
| `.font(_:)` | 글꼴 스타일·크기 지정 |
| `.fontWeight(_:)` / `.bold()` | 글자 굵기 지정 |
| `.fontDesign(_:)` | `.default`, `.rounded`, `.serif`, `.monospaced` |
| `.foregroundStyle(_:)` | 글자 색상 또는 그라디언트 지정 |
| `.lineLimit(_:)` | 최대 줄 수 제한(`nil`은 무제한) |
| `.multilineTextAlignment(_:)` | 여러 줄 정렬(`.leading`, `.center`, `.trailing`) |
| `.lineSpacing(_:)` | 줄과 줄 사이의 추가 간격 |
| `.truncationMode(_:)` | 잘릴 위치(`.head`, `.middle`, `.tail`) |
| `.minimumScaleFactor(_:)` | 공간이 부족할 때 글자를 자동으로 축소하는 최소 비율 |
| `.monospacedDigit()` | 숫자의 폭을 동일하게 맞춰 타이머·가격 표시 시 흔들림 방지 |

### 마크다운과 `Text` 조합

`Text`는 문자열 리터럴 안의 **기본 마크다운 문법**(`**굵게**`, `*기울임*`, `` `코드` ``, `[링크](url)`)을 별도 파서 없이 즉시 해석합니다.

```swift
VStack(alignment: .leading, spacing: 8) {
    Text("SwiftUI는 **선언형** UI 프레임워크입니다.")
    Text("*간단한* 문법으로 `struct` 기반 뷰를 작성합니다.")
    Text("자세한 내용은 [Apple 문서](https://developer.apple.com)를 참고하세요.")
}
.padding()
```

> **참고**: 마크다운은 문자열 리터럴(`LocalizedStringKey`)로 전달할 때 자동 파싱됩니다. 일반 `String` 변수에 들어 있는 마크다운을 해석하려면 `Text(LocalizedStringKey(myString))` 또는 `try AttributedString(markdown: myString)`을 사용하세요.

### 숫자, 날짜, 서식 자동 표시

SwiftUI의 `Text`는 `Date`나 숫자를 지역화(Locale)에 맞춰 자동으로 포맷팅하는 생성자를 제공합니다.

```swift
VStack(alignment: .leading, spacing: 8) {
    Text(Date.now, format: .dateTime.year().month().day())
    Text(Date.now, style: .relative) // 예: "2 min. ago" / "2분 전"
    Text(12500, format: .currency(code: "KRW"))
    Text(0.75, format: .percent)
}
.font(.body.monospacedDigit())
.padding()
```

특히 타이머나 가격처럼 값이 자주 바뀌는 숫자에는 **`.monospacedDigit()`**를 붙여 두면 숫자 `1`과 `8`의 폭 차이로 레이아웃이 좌우로 덜컥거리는 현상을 깔끔하게 막을 수 있습니다.

---

## 4.2 `Image`: 사진과 에셋 이미지 다루기

이미지 파일을 화면에 표시하려면 먼저 프로젝트의 **`Assets.xcassets`** 에셋 카탈로그에 이미지를 추가해야 합니다.

### 에셋 카탈로그에 이미지 추가하기

1. Xcode 왼쪽 내비게이터에서 `Assets.xcassets`를 클릭합니다.
2. 이미지 파일(PNG, JPG, PDF, SVG 등)을 가운데 목록 영역으로 드래그 앤 드롭합니다.
3. 고해상도 디스플레이를 위해 래스터 이미지(PNG/JPG)는 `@1x`, `@2x`, `@3x` 해상도 세트를 준비하고, 벡터 이미지(PDF/SVG)는 우측 인스펙터에서 **Resizing → Preserve Vector Data**를 체크하면 깨지지 않고 확대·축소됩니다.

### 반드시 기억해야 할 조합: `.resizable()`과 비율 유지

초보자가 `Image("sample")`을 화면에 넣었을 때 가장 먼저 당황하는 점은 **`.frame(width: 200, height: 150)`을 붙여도 이미지 크기가 전혀 줄어들지 않는다**는 것입니다.

SwiftUI의 `Image`는 기본적으로 원본 픽셀 크기를 그대로 유지하려 합니다. 크기를 조절하려면 반드시 **`.resizable()`** 수정자를 먼저 호출해야 합니다.

```swift
import SwiftUI

struct ImageExampleView: View {
    var body: some View {
        VStack(spacing: 20) {
            // 1. 원본 비율을 유지하며 프레임 안에 맞춤 (여백 생길 수 있음)
            Image("landscape")
                .resizable()
                .scaledToFit()
                .frame(width: 240, height: 140)
                .border(.gray)

            // 2. 원본 비율을 유지하며 프레임을 꽉 채움 (넘치는 부분은 잘라냄)
            Image("landscape")
                .resizable()
                .scaledToFill()
                .frame(width: 240, height: 140)
                .clipped()
                .clipShape(.rect(cornerRadius: 12))
        }
        .padding()
    }
}
```

두 비율 유지 수정자의 차이는 다음과 같습니다.

| 수정자 | 동일 표현 | 동작 |
|---|---|---|
| `.scaledToFit()` | `.aspectRatio(contentMode: .fit)` | 이미지 전체가 보이도록 프레임 안에 맞춤(빈 여백 발생 가능) |
| `.scaledToFill()` | `.aspectRatio(contentMode: .fill)` | 빈틈없이 프레임을 채움(프레임 밖으로 넘친 부분은 `.clipped()` 또는 `.clipShape(...)`로 잘라내야 함) |

> **주의**: `.scaledToFill()`만 쓰고 `.clipped()`나 `.clipShape(...)`를 빠뜨리면 이미지가 지정한 `.frame` 바깥으로 삐져나와 옆 뷰나 버튼을 가릴 수 있습니다. 또한 `.resizable()`은 **반드시 `.frame`보다 먼저** 호출해야 합니다.

### 원형 프로필 아바타 만들기

실무에서 정말 자주 쓰이는 원형 프로필 이미지 패턴입니다.

```swift
Image("profile")
    .resizable()
    .scaledToFill()
    .frame(width: 88, height: 88)
    .clipShape(.circle)
    .overlay {
        Circle()
            .stroke(.white, lineWidth: 3)
    }
    .shadow(radius: 4)
```

---

## 4.3 SF Symbols: Apple 기본 벡터 아이콘

**SF Symbols**는 Apple이 iOS, macOS, watchOS, visionOS 전반에서 일관된 디자인을 위해 제공하는 **5,000개 이상의 벡터 아이콘 라이브러리**입니다. 별도 이미지 파일을 프로젝트에 넣지 않고도 `Image(systemName:)` 한 줄로 선명한 아이콘을 즉시 사용할 수 있습니다.

> **팁**: Apple 공식 **SF Symbols 앱**(developer.apple.com에서 무료 다운로드)을 Mac에 설치해 두면 원하는 아이콘을 키워드로 검색하고, 이름 복사, 렌더링 모드 미리보기, 애니메이션 테스트까지 한 번에 할 수 있습니다.

### 텍스트처럼 크기와 굵기 조절하기

SF Symbols는 단순한 그림이 아니라 **폰트와 통합된 벡터 기호**입니다. 따라서 `.resizable()` 대신 `.font(_:)`와 `.imageScale(_:)`로 크기를 조절하면 주변 텍스트와 베이스라인(Baseline)이 완벽하게 맞습니다.

```swift
HStack(spacing: 20) {
    Image(systemName: "heart.fill")
        .font(.caption)
        .foregroundStyle(.red)

    Image(systemName: "heart.fill")
        .font(.title)
        .foregroundStyle(.red)

    Image(systemName: "heart.fill")
        .font(.system(size: 40, weight: .light))
        .foregroundStyle(.pink)
}
```

### 렌더링 모드 (Rendering Mode)

SF Symbols는 하나의 아이콘 안에 여러 레이어를 담고 있어 4가지 렌더링 모드를 지원합니다.

| 렌더링 모드 | 특징 |
|---|---|
| `.monochrome` | 전체 아이콘을 단색으로 표시(기본값) |
| `.hierarchical` | 단일 색상을 기준으로 레이어별 투명도(계층) 부여 |
| `.palette` | 개발자가 지정한 2~3개의 색상을 레이어별로 적용 |
| `.multicolor` | Apple이 미리 지정한 고유 다색(예: 날씨·배터리·알림) 사용 |

```swift
HStack(spacing: 28) {
    // 1. 단색
    Image(systemName: "cloud.sun.rain.fill")
        .symbolRenderingMode(.monochrome)
        .foregroundStyle(.blue)

    // 2. 계층형 (단일 색의 명암/투명도 변화)
    Image(systemName: "cloud.sun.rain.fill")
        .symbolRenderingMode(.hierarchical)
        .foregroundStyle(.blue)

    // 3. 팔레트 (레이어별 색상 직접 지정)
    Image(systemName: "cloud.sun.rain.fill")
        .symbolRenderingMode(.palette)
        .foregroundStyle(.gray, .orange, .blue)

    // 4. 멀티컬러 (기본 고유 색상)
    Image(systemName: "cloud.sun.rain.fill")
        .symbolRenderingMode(.multicolor)
}
.font(.system(size: 36))
.padding()
```

### 가변 값(Variable Value)과 심볼 효과(iOS 17+/macOS 14+)

와이파이 세기, 볼륨, 배터리처럼 단계가 있는 아이콘은 `variableValue` 매개변수로 `0.0`~`1.0` 사이의 값을 넘겨 채워지는 정도를 동적으로 표현할 수 있습니다. 또한 iOS 17 / macOS 14에서 추가된 **`.symbolEffect`**를 사용하면 단 한 줄로 생동감 있는 아이콘 애니메이션을 붙일 수 있습니다.

```swift
import SwiftUI

struct SymbolAnimationView: View {
    @State private var isLiked = false
    @State private var signalStrength = 0.7

    var body: some View {
        VStack(spacing: 24) {
            // 가변 심볼 예시
            Image(systemName: "wifi", variableValue: signalStrength)
                .font(.system(size: 48))
                .foregroundStyle(.blue)

            Slider(value: $signalStrength, in: 0...1)
                .frame(width: 200)

            // 상태 변화에 반응하는 바운스 효과
            Button {
                isLiked.toggle()
            } label: {
                Image(systemName: isLiked ? "heart.fill" : "heart")
                    .font(.system(size: 44))
                    .foregroundStyle(isLiked ? .red : .secondary)
                    .symbolEffect(.bounce, value: isLiked)
            }
            .buttonStyle(.plain)
        }
        .padding()
    }
}

#Preview {
    SymbolAnimationView()
}
```

---

## 4.4 `Label`: 아이콘과 텍스트를 함께 배치하기

메뉴 항목, 버튼, 리스트 행에서 아이콘과 텍스트를 나란히 보여 줄 때는 `HStack`을 직접 짜기보다 **`Label`**을 사용하는 것이 훨씬 좋습니다.

```swift
VStack(alignment: .leading, spacing: 12) {
    Label("즐겨찾기", systemImage: "star.fill")
        .foregroundStyle(.yellow)

    Label("다운로드", systemImage: "arrow.down.circle.fill")
        .labelStyle(.titleAndIcon)

    Label("설정", systemImage: "gearshape")
        .labelStyle(.iconOnly) // 접근성 레이블("설정")은 자동으로 유지!
}
.font(.headline)
.padding()
```

`Label`을 사용하면 다음과 같은 장점이 있습니다.

- `List`, `Toolbar`, `Menu`, `Button` 같은 컨테이너 안에서 플랫폼에 가장 알맞은 간격과 정렬로 자동 배치됩니다.
- `.labelStyle(.iconOnly)`로 아이콘만 보이게 해도 VoiceOver는 여전히 `"설정"`이라는 텍스트를 읽어 주므로 **접근성**이 유지됩니다.
- `.labelStyle(.titleOnly)`나 `.labelStyle(.titleAndIcon)`으로 언제든 표현 방식을 바꿀 수 있습니다.

---

## 4.5 실전 예제: 아티클 카드 구성하기

지금까지 배운 `Text`, `Image`, SF Symbols, `Label`을 모두 조합해 깔끔한 뉴스/블로그 카드 뷰를 만들어 봅시다.

```swift
import SwiftUI

struct ArticleCardView: View {
    let title: String
    let summary: String
    let author: String
    let readMinutes: Int
    @State private var isBookmarked = false

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            // 상단 썸네일 영역 (예제용 SF Symbols 기반 배너)
            ZStack {
                LinearGradient(
                    colors: [.blue, .indigo],
                    startPoint: .topLeading,
                    endPoint: .bottomTrailing
                )
                Image(systemName: "swift")
                    .font(.system(size: 56))
                    .foregroundStyle(.white.opacity(0.9))
            }
            .frame(height: 150)
            .clipShape(.rect(cornerRadius: 12))

            // 제목과 요약
            VStack(alignment: .leading, spacing: 6) {
                Text("TUTORIAL")
                    .font(.caption.bold())
                    .tracking(1.2)
                    .foregroundStyle(.blue)

                Text(title)
                    .font(.title3.bold())
                    .lineLimit(2)

                Text(summary)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
                    .lineLimit(2)
            }

            // 하단 메타 정보와 북마크 버튼
            HStack {
                Label(author, systemImage: "person.circle.fill")
                    .font(.caption)
                    .foregroundStyle(.secondary)

                Text("·")
                    .foregroundStyle(.secondary)

                Text("\(readMinutes)분 읽기")
                    .font(.caption.monospacedDigit())
                    .foregroundStyle(.secondary)

                Spacer()

                Button {
                    isBookmarked.toggle()
                } label: {
                    Image(systemName: isBookmarked ? "bookmark.fill" : "bookmark")
                        .font(.title3)
                        .foregroundStyle(isBookmarked ? .blue : .secondary)
                        .symbolEffect(.bounce, value: isBookmarked)
                }
                .buttonStyle(.plain)
                .accessibilityLabel(isBookmarked ? "북마크 해제" : "북마크 추가")
            }
        }
        .padding()
        .background(.background, in: .rect(cornerRadius: 18))
        .shadow(color: .black.opacity(0.08), radius: 12, y: 4)
        .padding()
    }
}

#Preview {
    ArticleCardView(
        title: "SwiftUI로 배우는 현대적인 Apple 앱 디자인",
        summary: "Text, Image, SF Symbols만으로도 깔끔하고 접근성 좋은 카드를 만들 수 있습니다.",
        author: "김지민",
        readMinutes: 5
    )
    .background(Color(.systemGroupedBackground))
}
```

---

## 요약

- **`Text`**는 고정 크기 대신 **시맨틱 폰트(`.title`, `.body` 등)**를 사용해 다이나믹 타입을 지원하고, 숫자 표시에는 `.monospacedDigit()`을 적용해 레이아웃 흔들림을 방지합니다.
- `Text`는 기본 **마크다운 문법**과 날짜·통화·백분율 **지역화 포맷터**를 내장하고 있습니다.
- **`Image`**의 크기를 바꾸려면 반드시 **`.resizable()`**을 먼저 호출하고, `.scaledToFit()` 또는 `.scaledToFill()`(+ `.clipped()` / `.clipShape(...)`)으로 비율을 유지합니다.
- **SF Symbols**는 `Image(systemName:)`로 불러오는 벡터 아이콘으로, `.font(_:)`로 크기를 조절하며 4가지 렌더링 모드(`.monochrome`, `.hierarchical`, `.palette`, `.multicolor`), `variableValue`, **`.symbolEffect`**(iOS 17+/macOS 14+)를 지원합니다.
- 아이콘과 텍스트를 함께 배치할 때는 플랫폼 최적화와 접근성을 모두 챙길 수 있는 **`Label`**을 우선 사용합니다.

---

## 연습문제

1. **타이포그래피**: 제목(`title2.bold()`), 본문(`body`, 최대 3줄 제한, 줄 간격 5pt), 작성일(`Date.now` 자동 포맷, `caption`)로 구성된 간단한 공지사항 뷰를 작성해 보세요.
2. **이미지 비율**: `Assets.xcassets`에 임의의 가로 사진을 추가하고, 같은 `200 × 200` 프레임 안에서 `.scaledToFit()`과 `.scaledToFill().clipped()`의 결과를 나란히 비교해 보세요.
3. **SF Symbols 렌더링**: `"sun.max.trianglebadge.exclamationmark.fill"` 또는 `"cloud.sun.rain.fill"` 심볼을 4가지 렌더링 모드로 각각 표시해 차이를 관찰해 보세요.
4. **인터랙티브 심볼**: 버튼을 누를 때마다 `bell` ↔ `bell.slash.fill`로 전환되면서 `.symbolEffect(.bounce, value:)` 애니메이션이 재생되는 알림 토글 버튼을 만들어 보세요.
5. **접근성 `Label`**: `Label("공유하기", systemImage: "square.and.arrow.up")`을 `.labelStyle(.iconOnly)`로 표시해 보고, 왜 `Image`만 따로 쓰는 것보다 나은지 설명해 보세요.

---

📖 [◀ 이전: 3장. View 프로토콜과 수정자(Modifier)](ch03-View와Modifier.md) | [목차](00-목차.md) | [다음: 5장. 스택 레이아웃(VStack, HStack, ZStack) ▶](ch05-스택레이아웃.md)
