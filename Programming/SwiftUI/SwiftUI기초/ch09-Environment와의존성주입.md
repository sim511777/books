# 9장. @Environment와 의존성 주입

📖 [◀ 이전: 8장. Observation 프레임워크(@Observable)](ch08-Observable상태관리.md) | [목차](00-목차.md) | [다음: 10장. List, ForEach와 Identifiable ▶](ch10-List와ForEach.md)

---

앱이 커지면 뷰 계층 구조가 깊어집니다. 최상위 `App` 또는 `ContentView`가 가지고 있는 테마 설정, 사용자 세션, API 클라이언트, 로컬 저장소 객체를 다섯 단계 아래의 자식 뷰에 전달하기 위해 중간 뷰들이 쓰지도 않는 매개변수를 줄줄이 넘겨받는 현상을 흔히 **프롭 드릴링(Prop Drilling)**이라고 부릅니다. SwiftUI는 이 문제를 해결하기 위해 **`@Environment`**와 환경 값(Environment Values) 시스템을 제공합니다.

이 장에서는 SwiftUI가 기본으로 제공하는 시스템 환경 값을 읽는 방법, `@Observable` 객체를 뷰 계층 전체에 주입하는 방법, iOS 18부터 더욱 간결해진 **`@Entry` 매크로**로 커스텀 `EnvironmentValues`를 정의하는 방법, 그리고 프로토콜 기반 의존성 주입으로 `#Preview`와 단위 테스트를 쉽게 작성하는 실무 패턴까지 살펴봅니다.

---

## 9.1 환경(Environment)이란 무엇인가

SwiftUI의 환경(Environment)은 뷰 트리 위쪽에서 아래쪽으로 흘러내리는 **공유 설정과 의존성 컨테이너**입니다. 어떤 뷰에 `.environment(...)` 수정자를 붙이면, 그 뷰와 모든 하위 자식 뷰는 중간 뷰의 도움 없이 `@Environment` 속성 래퍼로 해당 값에 직접 접근할 수 있습니다.

환경이 동작하는 핵심 규칙은 다음과 같습니다.

1. **하향 전파(Top-Down Propagation)**: 부모 뷰에서 설정한 환경 값은 자식, 손자, 증손자 뷰까지 내려갑니다. 반대로 자식 뷰에서 환경 값을 바꿔도 부모 뷰나 형제 뷰에는 영향을 주지 않습니다.
2. **가장 가까운 조상 우선(Nearest Ancestor Wins)**: 같은 키에 대해 여러 조상이 값을 덮어쓰면, 현재 뷰에서 가장 가까운 상위 뷰가 설정한 값이 적용됩니다.
3. **자동 재렌더링**: 뷰가 읽고 있는 환경 값이 변경되면 SwiftUI가 해당 뷰의 `body`를 자동으로 다시 평가합니다.

### @State, @Binding, @Environment 비교

7~9장에서 배운 상태 관리 도구의 역할을 한눈에 비교해 봅시다.

| 속성 래퍼 | 소유권 | 데이터 흐름 | 주요 용도 |
| :--- | :--- | :--- | :--- |
| `@State` | 현재 뷰가 소유 | 뷰 내부(또는 자식에 바인딩 전달) | 토글 상태, 입력 문자열 등 로컬 값 타입 상태 |
| `@Binding` | 부모 뷰가 소유 | 부모 ↔ 자식 양방향 | 자식 뷰가 부모의 상태를 직접 수정할 때 |
| `@Bindable` | 상위/외부 소유(`@Observable`) | 참조 객체에 바인딩 생성 | `@Observable` 객체의 프로퍼티를 `$` 바인딩으로 연결할 때 |
| `@Environment` | 상위 뷰/시스템이 주입 | 뷰 트리 전체 하향 전파 | 다크 모드, `dismiss`, 앱 전역 스토어, 서비스 객체 |

---

## 9.2 시스템 환경 값(@Environment) 활용하기

SwiftUI는 운영체제와 앱의 현재 상태를 나타내는 수십 가지 시스템 환경 값을 `EnvironmentValues`의 키 경로(KeyPath)로 미리 정의해 두었습니다.

| 키 경로 | 타입 | 설명 |
| :--- | :--- | :--- |
| `\.colorScheme` | `ColorScheme` | 현재 화면 모드(`.light` 또는 `.dark`) |
| `\.dismiss` | `DismissAction` | 현재 시트, 팝오버, 푸시된 화면을 닫는 액션 |
| `\.openURL` | `OpenURLAction` | 외부 웹 링크나 URL 스킴을 여는 액션 |
| `\.locale` | `Locale` | 현재 지역 및 언어 설정 |
| `\.calendar` | `Calendar` | 사용자의 기본 달력 체계 |
| `\.dynamicTypeSize` | `DynamicTypeSize` | 사용자가 설정한 글자 크기 단계 |
| `\.horizontalSizeClass` | `UserInterfaceSizeClass?` | 가로 공간 크기 클래스(`.compact` / `.regular`) |
| `\.scenePhase` | `ScenePhase` | 앱 생명주기 상태(`.active`, `.inactive`, `.background`) |
| `\.isEnabled` | `Bool` | 컨트롤의 활성화 여부 |

### 자주 쓰는 시스템 환경 값 예제

다음 예제는 화면 모드, 동적 글자 크기, 그리고 URL 열기 액션을 환경에서 읽어오는 뷰입니다.

```swift
import SwiftUI

struct SystemInfoView: View {
    @Environment(\.colorScheme) private var colorScheme
    @Environment(\.dynamicTypeSize) private var dynamicTypeSize
    @Environment(\.openURL) private var openURL

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Label(
                colorScheme == .dark ? "다크 모드" : "라이트 모드",
                systemImage: colorScheme == .dark ? "moon.fill" : "sun.max.fill"
            )
            .font(.headline)

            Text("현재 글자 크기 단계: \(String(describing: dynamicTypeSize))")
                .font(.subheadline)
                .foregroundStyle(.secondary)

            Button("Apple 개발자 문서 열기") {
                if let url = URL(string: "https://developer.apple.com/documentation/swiftui") {
                    openURL(url)
                }
            }
            .buttonStyle(.borderedProminent)
        }
        .padding()
        .background(.background, in: RoundedRectangle(cornerRadius: 16))
        .shadow(radius: 2)
    }
}

#Preview("라이트 모드") {
    SystemInfoView()
        .padding()
        .environment(\.colorScheme, .light)
}

#Preview("다크 모드") {
    SystemInfoView()
        .padding()
        .environment(\.colorScheme, .dark)
        .preferredColorScheme(.dark)
}
```

### 환경으로 화면 닫기: `\.dismiss`

모달 시트나 `NavigationStack`의 상세 화면에서 자기 자신을 닫을 때는 `\.dismiss` 액션을 사용합니다.

```swift
import SwiftUI

struct ProfileSheetView: View {
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        NavigationStack {
            Form {
                Text("프로필 편집 영역")
            }
            .navigationTitle("프로필 편집")
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("닫기") {
                        dismiss()
                    }
                }
            }
        }
    }
}
```

> **참고**: `dismiss()`는 호출하는 위치가 시트라면 시트를 닫고, 내비게이션 스택에 푸시된 화면이라면 이전 화면으로 되돌아갑니다(팝). UIKit의 `dismiss(animated:)`와 `popViewController(animated:)`를 상황에 맞게 하나로 통합한 추상화입니다.

### 앱 상태 감지: `\.scenePhase`

앱이 백그라운드로 이동할 때 임시 데이터를 저장하거나, 다시 활성화될 때 새 데이터를 불러오려면 `\.scenePhase`를 관찰합니다.

```swift
import SwiftUI

@main
struct MyNoteApp: App {
    @Environment(\.scenePhase) private var scenePhase

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .onChange(of: scenePhase) { oldPhase, newPhase in
            switch newPhase {
            case .active:
                print("앱 활성화됨 (이전: \(oldPhase))")
            case .inactive:
                print("일시 중단 (알림 센터, 앱 전환기 등)")
            case .background:
                print("백그라운드 진입: 변경 사항 저장")
            @unknown default:
                break
            }
        }
    }
}
```

---

## 9.3 `@Observable` 객체를 환경으로 주입하기

8장에서 배운 `@Observable` 클래스는 `.environment(_:)` 수정자를 통해 타입만으로 간편하게 환경에 주입할 수 있습니다. (과거 `ObservableObject` 시절의 `.environmentObject(_:)`와 `@EnvironmentObject` 패턴을 대체하는 최신 방식입니다.)

### 스토어 정의와 앱 루트 주입

```swift
import SwiftUI
import Observation

@Observable
final class AuthStore {
    var userName: String?
    var isSignedIn: Bool { userName != nil }

    func signIn(as name: String) {
        userName = name
    }

    func signOut() {
        userName = nil
    }
}

@main
struct ShopApp: App {
    @State private var authStore = AuthStore()

    var body: some Scene {
        WindowGroup {
            RootView()
                .environment(authStore)
        }
    }
}
```

이제 `RootView` 아래의 어떤 깊이에 있는 뷰라도 타입 기반 `@Environment(AuthStore.self)`로 스토어에 접근할 수 있습니다.

```swift
struct RootView: View {
    @Environment(AuthStore.self) private var authStore

    var body: some View {
        if authStore.isSignedIn {
            HomeView()
        } else {
            LoginView()
        }
    }
}

struct HomeView: View {
    @Environment(AuthStore.self) private var authStore

    var body: some View {
        VStack(spacing: 16) {
            Text("\(authStore.userName ?? "손님")님, 환영합니다!")
                .font(.title2.bold())
            Button("로그아웃", role: .destructive) {
                authStore.signOut()
            }
        }
    }
}
```

### 환경 객체에 양방향 바인딩 연결하기 (`@Bindable`)

`@Environment`로 받아온 `@Observable` 객체의 프로퍼티를 `TextField`나 `Toggle`에 `$`로 바인딩하려면, **`body` 안에서** `@Bindable` 지역 변수를 생성합니다.

```swift
@Observable
final class SettingsStore {
    var nickname: String = "지민"
    var notificationsEnabled: Bool = true
}

struct SettingsView: View {
    @Environment(SettingsStore.self) private var settings

    var body: some View {
        @Bindable var settings = settings

        Form {
            TextField("닉네임", text: $settings.nickname)
            Toggle("푸시 알림 받기", isOn: $settings.notificationsEnabled)
        }
    }
}
```

### 주입 누락 방지를 위한 옵셔널 접근

`.environment(authStore)`로 주입하지 않은 상태에서 `@Environment(AuthStore.self)`를 읽는 뷰가 렌더링되면 **런타임 크래시**가 발생합니다. 특히 `#Preview`를 작성할 때 자주 실수하는 부분입니다.

필수가 아닌 의존성이라면 옵셔널 타입으로 선언해 크래시를 방지할 수 있습니다.

```swift
struct DebugBanner: View {
    @Environment(AuthStore.self) private var authStore: AuthStore?

    var body: some View {
        if let authStore, let name = authStore.userName {
            Text("로그인 계정: \(name)")
                .font(.caption)
                .padding(.horizontal, 8)
                .padding(.vertical, 4)
                .background(.ultraThinMaterial, in: Capsule())
        }
    }
}
```

> **주의**: `@Environment(AuthStore.self)`를 사용하는 모든 `#Preview`에는 `.environment(AuthStore())`를 반드시 붙여 주세요. 누락하면 Xcode Preview 캔버스가 즉시 충돌합니다.

---

## 9.4 커스텀 `EnvironmentValues` 정의하기

앱 고유의 디자인 토큰(브랜드 강조 색상, 카드 모서리 반경 등)이나 설정값을 시스템 환경 값처럼 키 경로(`\.cardCornerRadius`)로 전달하고 싶다면 `EnvironmentValues`를 확장합니다.

### 최신 방식: `@Entry` 매크로 (Xcode 16 / iOS 18+)

과거에는 `EnvironmentKey` 프로토콜을 준수하는 구조체를 만들고 다시 `EnvironmentValues`를 확장해야 했지만, `@Entry` 매크로를 쓰면 단 두 줄로 끝납니다.

```swift
import SwiftUI

extension EnvironmentValues {
    @Entry var cardCornerRadius: CGFloat = 16
    @Entry var brandAccentColor: Color = .indigo
}

// 사용 편의성을 위한 View 확장(관례)
extension View {
    func cardCornerRadius(_ radius: CGFloat) -> some View {
        environment(\.cardCornerRadius, radius)
    }

    func brandAccentColor(_ color: Color) -> some View {
        environment(\.brandAccentColor, color)
    }
}
```

> **참고**: iOS 17 이하를 지원해야 하는 프로젝트에서는 기존처럼 `EnvironmentKey` 프로토콜을 직접 구현해야 합니다. `@Entry` 매크로는 컴파일 타임에 내부적으로 `EnvironmentKey`를 자동 생성해 주는 문법 설탕입니다. (참고로 `@Entry`는 iOS 13 이상 배포 타깃에서도 하위 호환으로 사용할 수 있습니다.)

### 기존 방식: `EnvironmentKey` 직접 구현

레거시 코드를 읽거나 팀 컨벤션상 명시적 키를 쓰는 경우를 위해 기존 형태도 알아둡시다.

```swift
private struct CardCornerRadiusKey: EnvironmentKey {
    static let defaultValue: CGFloat = 16
}

extension EnvironmentValues {
    var cardCornerRadius: CGFloat {
        get { self[CardCornerRadiusKey.self] }
        set { self[CardCornerRadiusKey.self] = newValue }
    }
}
```

### 커스텀 환경 값 활용 예제

```swift
struct InfoCard: View {
    let title: String
    let message: String

    @Environment(\.cardCornerRadius) private var cornerRadius
    @Environment(\.brandAccentColor) private var accentColor

    var body: some View {
        VStack(alignment: .leading, spacing: 6) {
            Text(title)
                .font(.headline)
                .foregroundStyle(accentColor)
            Text(message)
                .font(.subheadline)
                .foregroundStyle(.secondary)
        }
        .frame(maxWidth: .infinity, alignment: .leading)
        .padding()
        .background(accentColor.opacity(0.08))
        .clipShape(RoundedRectangle(cornerRadius: cornerRadius))
        .overlay(
            RoundedRectangle(cornerRadius: cornerRadius)
                .stroke(accentColor.opacity(0.25), lineWidth: 1)
        )
    }
}

#Preview {
    VStack(spacing: 16) {
        InfoCard(title: "기본 스타일", message: "기본 환경 값이 적용됩니다.")
        InfoCard(title: "커스텀 스타일", message: "모서리와 색상이 덮어써집니다.")
            .cardCornerRadius(28)
            .brandAccentColor(.teal)
    }
    .padding()
}
```

---

## 9.5 의존성 주입(Dependency Injection) 패턴과 테스트

의존성 주입(DI)이란 객체가 자신이 사용할 협력 객체(네트워크 클라이언트, 저장소, 시간 제공자 등)를 직접 생성하지 않고 **외부에서 전달받는 설계 기법**입니다. SwiftUI에서는 다음 두 가지 주입 방식을 상황에 맞게 선택합니다.

| 방식 | 적합한 대상 | 장점 | 주의할 점 |
| :--- | :--- | :--- | :--- |
| **생성자 주입(Initializer Injection)** | 화면 전용 뷰모델, 작은 컴포넌트 | 컴파일 타임에 누락을 잡아냄 | 계층이 깊어지면 프롭 드릴링 발생 |
| **환경 주입(`@Environment`)** | 앱 전역 스토어, 디자인 토큰, 공통 서비스 | 중간 뷰를 건너뛰어 깔끔함 | 런타임 누락 가능성(단, 기본값 제공 시 안전) |

### 프로토콜 기반 서비스 주입 예제

실제 API 서버를 호출하는 `LiveWeatherService`와 미리보기·테스트용 `MockWeatherService`를 프로토콜로 추상화해 환경으로 주입해 봅시다.

```swift
import SwiftUI

struct Weather: Equatable {
    let city: String
    let temperature: Int
    let condition: String
}

protocol WeatherServiceProtocol: Sendable {
    func fetchWeather(for city: String) async throws -> Weather
}

struct LiveWeatherService: WeatherServiceProtocol {
    func fetchWeather(for city: String) async throws -> Weather {
        // 실제 앱에서는 URLSession으로 서버 요청 수행
        try await Task.sleep(for: .milliseconds(300))
        return Weather(city: city, temperature: 21, condition: "맑음")
    }
}

struct MockWeatherService: WeatherServiceProtocol {
    var result: Weather

    func fetchWeather(for city: String) async throws -> Weather {
        result
    }
}

extension EnvironmentValues {
    @Entry var weatherService: any WeatherServiceProtocol = LiveWeatherService()
}
```

이제 `WeatherView`는 실제 구현체를 전혀 알지 못한 채 환경에서 `weatherService`를 꺼내 사용합니다.

```swift
struct WeatherView: View {
    let city: String
    @Environment(\.weatherService) private var weatherService
    @State private var weather: Weather?
    @State private var errorMessage: String?

    var body: some View {
        VStack(spacing: 12) {
            if let weather {
                Text(weather.city).font(.title.bold())
                Text("\(weather.temperature)°C · \(weather.condition)")
                    .font(.title3)
            } else if let errorMessage {
                Text(errorMessage).foregroundStyle(.red)
            } else {
                ProgressView("날씨 불러오는 중...")
            }
        }
        .padding()
        .task(id: city) {
            do {
                weather = try await weatherService.fetchWeather(for: city)
            } catch {
                errorMessage = error.localizedDescription
            }
        }
    }
}

#Preview("Mock 데이터") {
    WeatherView(city: "서울")
        .environment(
            \.weatherService,
            MockWeatherService(result: Weather(city: "서울", temperature: 18, condition: "흐림"))
        )
}
```

이 구조 덕분에 네트워크가 없는 오프라인 환경이나 유닛 테스트에서도 원하는 시나리오(정상 응답, 빈 데이터, 오류 발생)를 즉각 재현할 수 있습니다.

---

## 요약

- `@Environment`는 부모 뷰에서 하위 뷰 전체로 데이터를 하향 전파해 프롭 드릴링을 제거합니다.
- `\.colorScheme`, `\.dismiss`, `\.openURL`, `\.scenePhase` 등 시스템 환경 값으로 운영체제 상태와 액션에 손쉽게 접근할 수 있습니다.
- `@Observable` 객체는 `.environment(store)`로 주입하고 `@Environment(Store.self)`로 꺼내 쓰며, 양방향 바인딩이 필요할 때는 `body` 내부에서 `@Bindable var store = store`를 선언합니다.
- 커스텀 환경 값은 `@Entry` 매크로로 `EnvironmentValues`를 확장해 간결하게 정의합니다.
- 프로토콜과 `@Environment`를 결합하면 실제 서비스와 Mock 서비스를 자유롭게 교체할 수 있어 `#Preview`와 테스트가 쉬워집니다.

## 연습문제

1. `@Environment(\.colorScheme)`과 `@Environment(\.dynamicTypeSize)`를 읽어 현재 화면 테마와 글자 크기가 접근성 큰 글자(`.accessibility1` 이상)인지 여부를 카드 형태로 표시하는 `AccessibilityStatusCard` 뷰를 작성하세요.
2. `@Observable`로 `CartStore`(상품 목록 배열, 추가/삭제 메서드, 총 개수 계산 프로퍼티)를 만들고, 최상위 뷰에서 `.environment(cartStore)`로 주입한 뒤 서로 다른 두 하위 뷰(상품 목록, 장바구니 배지)가 같은 상태를 공유하도록 구현하세요.
3. `@Entry` 매크로를 사용해 `spacingScale: CGFloat` 커스텀 환경 값(기본값 `1.0`)을 정의하고, 이를 읽어서 패딩과 스택 간격을 조절하는 재사용 가능한 `ScaledCard` 뷰를 만드세요.
4. `ThemeStore`라는 `@Observable` 객체에 `isDarkMode: Bool` 프로퍼티를 두고, `SettingsView`에서 `@Environment`로 받아온 뒤 `@Bindable`을 이용해 `Toggle`과 연결해 보세요.
5. `GreetingServiceProtocol`을 정의해 `KoreanGreetingService`와 `EnglishGreetingService` 구현체를 만들고, `#Preview` 두 개에서 각각 다른 구현체를 환경에 주입해 결과가 달라지는 것을 확인하세요.

---

📖 [◀ 이전: 8장. Observation 프레임워크(@Observable)](ch08-Observable상태관리.md) | [목차](00-목차.md) | [다음: 10장. List, ForEach와 Identifiable ▶](ch10-List와ForEach.md)
