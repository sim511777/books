# 7장. @State와 @Binding 기초

📖 [◀ 이전: 6장. Grid, ScrollView와 GeometryReader](ch06-GridScrollView와GeometryReader.md) | [목차](00-목차.md) | [다음: 8장. Observation 프레임워크(@Observable) ▶](ch08-Observable상태관리.md)

---

지금까지 만든 뷰들은 화면에 정적인 모양을 그리는 데 집중했습니다. 하지만 진짜 앱은 사용자가 버튼을 누르고, 텍스트를 입력하고, 토글을 켜고 끌 때마다 화면이 살아 움직여야 합니다. SwiftUI에서는 이 모든 변화를 **"뷰는 상태의 함수이다(View = f(State))"** 라는 단 하나의 원칙으로 설명합니다.

명령형 UI 프레임워크처럼 "라벨의 텍스트를 직접 바꾸고, 버튼의 색을 다시 칠하라"고 지시하지 않습니다. 대신 **상태(State)** 값을 바꾸면 SwiftUI가 그 상태에 의존하는 뷰를 알아서 다시 계산하고 화면을 갱신합니다. 이번 장에서는 SwiftUI 상태 관리의 가장 기본이자 핵심인 `@State`와 `@Binding`의 동작 원리, 단방향 데이터 흐름, 그리고 실전에서 자주 하는 실수를 집중적으로 다룹니다.

---

## 7.1 단일 진실 공급원(Single Source of Truth)

UI 버그의 대부분은 **같은 데이터가 여러 곳에 복제되어 서로 다른 값을 갖게 되는 순간** 발생합니다. 예를 들어 프로필 화면과 설정 화면이 각각 별도의 `isDarkMode` 변수를 들고 있으면 한쪽을 바꿔도 다른 쪽이 갱신되지 않습니다.

SwiftUI는 이를 막기 위해 **단일 진실 공급원(Single Source of Truth)** 설계를 강하게 권장합니다.

- 어떤 데이터의 **소유자(Owner)** 는 뷰 계층 안에서 오직 한 곳에만 둡니다(`@State`).
- 다른 하위 뷰가 그 데이터를 읽거나 수정해야 할 때는 값을 복사해 넘기지 않고 **참조 연결(`@Binding`)** 을 빌려줍니다.

![State와 Binding 단방향 데이터 흐름](images/ch07-state-binding-flow.svg)

위 그림처럼 부모 뷰가 `@State`로 원본 데이터를 소유하고, 자식 뷰에는 `$` 접두어로 만든 `Binding`을 내려보냅니다. 자식 뷰에서 값을 변경하면 부모의 `@State` 원본이 즉시 바뀌고, SwiftUI는 바뀐 상태를 참조하는 부모와 자식 뷰를 자동으로 다시 렌더링합니다.

---

## 7.2 @State: 뷰가 소유하는 지역 상태

SwiftUI의 `View`는 값 타입(`struct`)입니다. 구조체는 기본적으로 불변(immutable)이며, SwiftUI는 상태가 바뀔 때마다 `View` 구조체 인스턴스를 새로 만들어 `body`를 다시 평가합니다. 따라서 일반 저장 프로퍼티(`var count = 0`)는 `body`나 버튼 클로저 안에서 수정할 수 없으며, 수정되더라도 다음 렌더링 때 초기화되어 버립니다.

`@State` 프로퍼티 래퍼를 붙이면 SwiftUI가 해당 값의 저장소를 **구조체 바깥의 관리 메모리(힙)** 에 보관합니다. 그래서 `View` 구조체가 수백 번 새로 생성되어도 값은 안전하게 유지되고, 값이 바뀔 때마다 SwiftUI가 이를 감지해 `body`를 다시 호출합니다.

```swift
import SwiftUI

struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack(spacing: 20) {
            Text("현재 카운트")
                .font(.headline)
                .foregroundStyle(.secondary)

            Text("\(count)")
                .font(.system(size: 56, weight: .bold, design: .rounded))
                .contentTransition(.numericText())

            HStack(spacing: 16) {
                Button {
                    withAnimation {
                        count -= 1
                    }
                } label: {
                    Image(systemName: "minus")
                        .frame(width: 44, height: 44)
                }
                .buttonStyle(.bordered)
                .disabled(count <= 0)

                Button {
                    withAnimation {
                        count += 1
                    }
                } label: {
                    Image(systemName: "plus")
                        .frame(width: 44, height: 44)
                }
                .buttonStyle(.borderedProminent)
            }
        }
        .padding()
    }
}
```

### @State는 항상 `private`으로 선언하세요

`@State`는 **해당 뷰가 직접 소유하고 생성하는 내부 상태**를 의미합니다. `private` 키워드를 붙이면 외부 뷰가 이 값을 생성자 매개변수로 잘못 주입하는 실수를 컴파일러가 미리 막아줍니다.

| 잘못된 패턴 | 권장 패턴 | 이유 |
| :--- | :--- | :--- |
| `@State var title: String` | `@State private var title: String = ""` | 외부에서 넘긴 초기값은 뷰 재생성 시 무시되므로 혼란을 유발합니다. |
| 부모의 값을 `@State`에 복사 | `@Binding var title: String` 또는 일반 `let` | 단일 진실 공급원이 깨져 데이터가 어긋납니다. |

> **참고**: `@State`는 원래 `Int`, `String`, `Bool`, `struct` 같은 **값 타입**을 위해 설계되었습니다. iOS 17 이상에서는 `@Observable` 매크로가 적용된 **참조 타입(`class`)** 도 `@State`로 소유할 수 있으며, 이 내용은 8장에서 자세히 다룹니다.

### `$` 접두어와 projectedValue

`@State private var isOn = false`를 선언하면 실제로는 세 가지 접근 방식이 생깁니다.

- `isOn`: 현재 저장된 실제 값(`Bool`)을 읽거나 씁니다.
- `$isOn`: `Binding<Bool>` 타입의 **양방향 연결 통로(`projectedValue`)** 를 꺼냅니다.
- `_isOn`: `State<Bool>` 래퍼 구조체 자체입니다.

표준 컨트롤(`Toggle`, `TextField`, `Slider`, `Picker`, `Stepper`)은 모두 `$`가 붙은 `Binding`을 매개변수로 받습니다.

```swift
import SwiftUI

struct QuickSettingsView: View {
    @State private var userName = ""
    @State private var notificationsEnabled = true
    @State private var volume = 0.7

    var body: some View {
        Form {
            Section("프로필") {
                TextField("이름을 입력하세요", text: $userName)
            }

            Section("환경 설정") {
                Toggle("알림 허용", isOn: $notificationsEnabled)

                VStack(alignment: .leading) {
                    Text("볼륨: \(Int(volume * 100))%")
                    Slider(value: $volume, in: 0...1)
                }
                .disabled(!notificationsEnabled)
            }

            Section("실시간 미리보기") {
                Text(userName.isEmpty ? "이름 미입력" : "안녕하세요, \(userName)님!")
                    .foregroundStyle(.secondary)
            }
        }
    }
}
```

---

## 7.3 @Binding: 자식 뷰에 상태 수정 권한 빌려주기

화면이 커지면 모든 UI를 한 파일에 넣을 수 없습니다. 예를 들어 부모 뷰가 좋아요 상태나 별점 점수를 `@State`로 관리하고, 별점을 누르는 컨트롤은 별도의 `RatingPickerView`로 분리한다고 가정해 봅시다.

자식 뷰가 부모의 상태를 **읽기만** 한다면 일반 상수(`let rating: Int`)면 충분합니다. 하지만 자식 뷰가 탭 이벤트를 받아 **부모의 상태를 직접 수정**해야 한다면 `@Binding`을 사용합니다.

```swift
import SwiftUI

struct BookDetailView: View {
    @State private var rating = 3
    @State private var isFavorite = false

    var body: some View {
        VStack(spacing: 24) {
            Text("SwiftUI 입문서")
                .font(.title2.bold())

            Text("현재 별점: \(rating) / 5")
                .foregroundStyle(.secondary)

            // $rating으로 Binding<Int> 전달
            RatingPickerView(rating: $rating)

            // $isFavorite으로 Binding<Bool> 전달
            FavoriteButton(isFavorite: $isFavorite)
        }
        .padding()
    }
}

struct RatingPickerView: View {
    @Binding var rating: Int

    var body: some View {
        HStack(spacing: 8) {
            ForEach(1...5, id: \.self) { star in
                Button {
                    rating = star
                } label: {
                    Image(systemName: star <= rating ? "star.fill" : "star")
                        .font(.title2)
                        .foregroundStyle(star <= rating ? .yellow : .gray)
                }
                .buttonStyle(.plain)
            }
        }
    }
}

struct FavoriteButton: View {
    @Binding var isFavorite: Bool

    var body: some View {
        Button {
            withAnimation(.spring(duration: 0.3)) {
                isFavorite.toggle()
            }
        } label: {
            Label(
                isFavorite ? "찜 완료" : "찜하기",
                systemImage: isFavorite ? "heart.fill" : "heart"
            )
        }
        .buttonStyle(.borderedProminent)
        .tint(isFavorite ? .pink : .gray)
    }
}
```

### Xcode Preview에서 `@Binding` 뷰 테스트하기

`@Binding`을 받는 자식 뷰를 단독으로 `#Preview`에서 렌더링할 때는 두 가지 편리한 방법이 있습니다.

1. **고정값 바인딩(`Binding.constant`)**: 값이 변하지 않아도 되는 단순 레이아웃 확인용입니다.
2. **`@Previewable @State`(Xcode 16 / Swift 6+)**: Preview 안에서 직접 인터랙션까지 테스트할 수 있습니다.

```swift
#Preview("정적 확인") {
    RatingPickerView(rating: .constant(4))
        .padding()
}

#Preview("인터랙티브 확인") {
    @Previewable @State var sampleRating = 2
    RatingPickerView(rating: $sampleRating)
        .padding()
}
```

> **팁**: `Binding.constant(4)`를 넘기면 화면에는 별 4개가 잘 보이지만, 사용자가 별을 눌러도 값이 바뀌지 않습니다. 탭 동작까지 미리보기에서 검증하고 싶다면 `@Previewable @State`를 적극 활용해 보세요.

---

## 7.4 컬렉션과 구조체 프로퍼티에 바인딩 연결하기

실무에서는 `Bool`이나 `Int` 하나가 아니라 **구조체 배열**을 `List`나 `ForEach`로 돌리며 각 항목의 완료 여부를 체크하는 경우가 매우 많습니다.

SwiftUI의 `ForEach`는 `$todos`처럼 바인딩된 배열을 넘겨주면 각 요소의 **바인딩(`$todo`)** 을 클로저 매개변수로 바로 내려줍니다.

```swift
import SwiftUI

struct TodoItem: Identifiable {
    let id = UUID()
    var title: String
    var isCompleted: Bool = false
}

struct TodoListView: View {
    @State private var todos: [TodoItem] = [
        TodoItem(title: "SwiftUI 레이아웃 복습하기"),
        TodoItem(title: "@State와 @Binding 예제 작성"),
        TodoItem(title: "미리보기 인터랙션 테스트")
    ]

    var body: some View {
        NavigationStack {
            List {
                ForEach($todos) { $todo in
                    TodoRowView(todo: $todo)
                }
            }
            .navigationTitle("오늘의 할 일")
            .toolbar {
                ToolbarItem(placement: .bottomBar) {
                    let completedCount = todos.filter(\.isCompleted).count
                    Text("완료: \(completedCount) / \(todos.count)")
                        .font(.footnote)
                        .foregroundStyle(.secondary)
                }
            }
        }
    }
}

struct TodoRowView: View {
    @Binding var todo: TodoItem

    var body: some View {
        Toggle(isOn: $todo.isCompleted) {
            Text(todo.title)
                .strikethrough(todo.isCompleted)
                .foregroundStyle(todo.isCompleted ? .secondary : .primary)
        }
    }
}
```

위 코드의 핵심은 `ForEach($todos) { $todo in ... }`입니다. `TodoItem`이 `Identifiable`을 채택하고 있고 `todos`가 `@State`이므로, SwiftUI가 각 행의 `todo.isCompleted` 변경을 원본 배열의 정확한 인덱스에 자동으로 반영합니다.

---

## 7.5 커스텀 Binding 만들기

때로는 상태 값을 읽거나 쓸 때 중간에 **변환, 검증, 혹은 부가 작업**을 끼워 넣고 싶을 때가 있습니다. 이때는 `Binding(get:set:)` 생성자를 사용합니다.

```swift
import SwiftUI

struct TemperatureInputView: View {
    @State private var celsius: Double = 20

    private var fahrenheitBinding: Binding<Double> {
        Binding(
            get: { (celsius * 9 / 5) + 32 },
            set: { newFahrenheit in
                celsius = (newFahrenheit - 32) * 5 / 9
            }
        )
    }

    var body: some View {
        Form {
            Section("섭씨 기준 (원본 @State)") {
                Stepper("\(celsius, specifier: "%.1f") °C", value: $celsius, in: -30...50)
            }

            Section("화씨 변환 (커스텀 Binding)") {
                Slider(value: fahrenheitBinding, in: -22...122)
                Text("화씨: \(fahrenheitBinding.wrappedValue, specifier: "%.1f") °F")
                    .foregroundStyle(.secondary)
            }
        }
    }
}
```

`fahrenheitBinding`은 별도의 화씨 `@State`를 중복 생성하지 않고도, 섭씨라는 단일 진실 공급원을 바탕으로 양방향 동기화를 완벽하게 수행합니다.

### 값이 변할 때 부수 효과 실행하기: `onChange`

상태 값이 바뀔 때마다 저장, 로그 출력, 유효성 검사 같은 부수 효과를 실행하고 싶다면 `onChange(of:)` 수정자를 사용합니다.

```swift
TextField("이메일", text: $email)
    .onChange(of: email) { oldValue, newValue in
        isValidEmail = newValue.contains("@") && newValue.contains(".")
    }
```

> **주의**: `onChange` 안에서 그 대상 상태 자체를 무조건 다시 수정하면 무한 루프가 발생할 수 있습니다. 반드시 조건문으로 변경 필요 여부를 확인하거나, 파생 값은 `@State` 대신 **계산 프로퍼티(Computed Property)** 로 표현하는 것이 가장 안전합니다.

---

## 7.6 자주 하는 실수와 올바른 해결책

| 흔한 실수 | 발생하는 문제 | 올바른 해결책 |
| :--- | :--- | :--- |
| **`body` 안에서 `@State` 값 변경** | "Modifying state during view update" 런타임 경고 및 무한 렌더링 | 버튼 액션, `.onAppear`, `.task`, `.onChange` 등 이벤트 콜백에서만 변경 |
| **부모 값을 자식 `@State`로 초기화** | 부모 상태가 바뀌어도 자식 화면이 갱신되지 않음 | 읽기 전용이면 `let`, 양방향 수정이 필요하면 `@Binding` 사용 |
| **파생 데이터를 `@State`로 중복 저장** | `fullName`을 `firstName`+`lastName`과 따로 관리하다 불일치 발생 | `var fullName: String { "\(firstName) \(lastName)" }` 계산 프로퍼티 사용 |
| **너무 많은 `@State`를 한 뷰에 방치** | 폼이나 화면이 복잡해져 유지보수가 어려워짐 | 관련 상태를 구조체로 묶거나 `@Observable` 모델(8장)로 분리 |

---

## 요약

- SwiftUI는 **뷰는 상태의 함수(`View = f(State)`)** 라는 선언적 원칙과 **단일 진실 공급원(Single Source of Truth)** 을 따릅니다.
- `@State`는 뷰가 직접 소유하는 지역 상태를 힙 메모리에 보관하며, 항상 `private`으로 선언하는 것이 안전합니다.
- `$` 접두어(`projectedValue`)는 `Binding<T>`를 생성해 `Toggle`, `TextField`, `Slider` 같은 컨트롤이나 자식 뷰에 양방향 수정 권한을 전달합니다.
- 자식 뷰는 `@Binding`을 통해 원본을 복제하지 않고 부모의 `@State`를 직접 읽고 수정합니다.
- `ForEach($items) { $item in ... }` 문법으로 배열 속 각 요소의 프로퍼티에 손쉽게 바인딩할 수 있습니다.
- `Binding(get:set:)`을 활용하면 상태를 중복 저장하지 않고도 단위 변환이나 입력 제한 로직을 구현할 수 있습니다.
- 파생 값은 `@State`로 복제하지 말고 계산 프로퍼티로 정의하세요.

---

## 연습문제

1. `+1`, `-1`, `초기화` 버튼이 있는 카운터 뷰를 만들고, 숫자가 0일 때는 `-1`과 `초기화` 버튼이 비활성화되도록 구현해 보세요.
2. 부모 뷰에 `@State private var selectedThemeColor: Color = .blue`를 두고, 색상 원형 버튼들이 나열된 자식 뷰 `ColorPickerStrip(selectedColor: $selectedThemeColor)`를 `@Binding`으로 연결해 보세요.
3. `#Preview` 안에서 `@Previewable @State`를 사용해 위 `ColorPickerStrip` 뷰를 단독으로 실행하고, 탭할 때마다 선택 표시가 이동하는지 확인해 보세요.
4. `TodoItem` 배열을 가진 할 일 목록 앱에 **새 할 일 추가 `TextField`**, **완료 토글**, **완료된 항목 개수 표시(계산 프로퍼티)** 기능을 구현해 보세요.
5. `Binding(get:set:)`을 활용해 입력 문자열의 앞뒤 공백을 자동으로 제거하고 최대 10자까지만 입력되는 커스텀 바인딩 `TextField`를 작성해 보세요.

---

📖 [◀ 이전: 6장. Grid, ScrollView와 GeometryReader](ch06-GridScrollView와GeometryReader.md) | [목차](00-목차.md) | [다음: 8장. Observation 프레임워크(@Observable) ▶](ch08-Observable상태관리.md)
