# 12장. Form, 입력 컨트롤과 유효성 검사

📖 [◀ 이전: 11장. NavigationStack, TabView와 시트](ch11-NavigationStack과시트.md) | [목차](00-목차.md) | [다음: 13장. 제스처와 애니메이션 ▶](ch13-제스처와애니메이션.md)

---

회원가입, 로그인, 일정 추가, 앱 설정 화면처럼 사용자로부터 다양한 데이터를 입력받는 화면은 모든 앱의 필수 요소입니다. SwiftUI의 **`Form`**은 플랫폼(iOS, iPadOS, macOS)의 관례에 맞춰 입력 컨트롤을 깔끔하게 정렬해 주는 전용 컨테이너입니다.

이 장에서는 `Form`과 `Section`으로 입력 화면을 구조화하는 방법, 텍스트·날짜·선택·수치 입력 컨트롤의 핵심 옵션, **`@FocusState`**를 이용한 키보드 포커스 이동과 닫기, 그리고 사용자 친화적인 **실시간 유효성 검사** 패턴을 실전 회원가입 폼 예제와 함께 익힙니다.

---

## 12.1 `Form` 컨테이너와 기본 구조

`Form`은 `List`와 문법적으로 거의 비슷하지만, 데이터 목록을 보여주는 대신 **설정 항목과 입력 컨트롤을 그룹화**하는 데 최적화되어 있습니다. iOS에서는 자동으로 둥근 그룹 카드 형태를 띠고, macOS에서는 레이블과 입력 필드가 수평으로 깔끔하게 정렬됩니다.

| 비교 항목 | `Form` | `List` |
| :--- | :--- | :--- |
| 주요 목적 | 설정, 데이터 입력, 옵션 편집 | 동적 데이터 컬렉션 탐색 |
| 내부 컨트롤 스타일 | `Toggle`, `Picker`, `TextField`가 폼 규격에 맞게 자동 조정 | 일반 행 중심 배치 |
| 다중 플랫폼 적응 | macOS에서 자동 2열(레이블-컨트롤) 정렬 | 플랫폼별 목록 스타일 적용 |

### 기본 `Form` 골격

```swift
import SwiftUI

struct AppSettingsFormView: View {
    @State private var username = "지민"
    @State private var notificationsEnabled = true
    @State private var fontSize: Double = 16

    var body: some View {
        NavigationStack {
            Form {
                Section("프로필") {
                    TextField("이름", text: $username)
                }

                Section {
                    Toggle("푸시 알림 허용", isOn: $notificationsEnabled)
                    Slider(value: $fontSize, in: 12...24, step: 1) {
                        Text("글자 크기")
                    }
                    Text("미리보기 글자 크기: \(Int(fontSize))pt")
                        .font(.system(size: fontSize))
                } header: {
                    Text("환경 설정")
                } footer: {
                    Text("설정은 기기에 자동으로 반영됩니다.")
                }
            }
            .navigationTitle("설정")
        }
    }
}

#Preview {
    AppSettingsFormView()
}
```

---

## 12.2 주요 입력 컨트롤 총정리

SwiftUI가 제공하는 핵심 입력 컨트롤과 실무에서 자주 쓰는 수정자를 정리해 봅시다.

### 텍스트 입력: `TextField`, `SecureField`, `TextEditor`

- **`TextField`**: 한 줄(또는 `axis: .vertical`로 자동 확장) 텍스트 입력
- **`SecureField`**: 비밀번호처럼 입력 문자를 가리는 필드
- **`TextEditor`**: 메모, 자기소개 같은 여러 줄 장문 입력

```swift
TextField("이메일 주소", text: $email)
    .keyboardType(.emailAddress)
    .textContentType(.emailAddress)
    .textInputAutocapitalization(.never)
    .autocorrectionDisabled()
    .submitLabel(.next)

SecureField("비밀번호 (8자 이상)", text: $password)
    .textContentType(.newPassword)
    .submitLabel(.done)

TextEditor(text: $bio)
    .frame(minHeight: 100)
```

> **참고**: iOS에서 이메일·아이디 입력란에는 `.textInputAutocapitalization(.never)`와 `.autocorrectionDisabled()`를 함께 붙여야 첫 글자가 대문자로 바뀌거나 영문 철자가 자동 수정되는 불편을 막을 수 있습니다.

### 선택 및 수치 컨트롤: `Toggle`, `Picker`, `DatePicker`, `Stepper`, `Slider`

| 컨트롤 | 바인딩 타입 | 특징 및 자주 쓰는 옵션 |
| :--- | :--- | :--- |
| `Toggle` | `Bool` | `.switch`(기본), `.button` 스타일 지원 |
| `Picker` | `Hashable` | `.menu`, `.segmented`, `.wheel`, `.inline`, `.navigationLink` 스타일 |
| `DatePicker` | `Date` | `displayedComponents: [.date]` 또는 `[.date, .hourAndMinute]`, 날짜 범위 `in:` |
| `Stepper` | `Int`/`Double` | `+`/`-` 버튼으로 정밀한 값 증감(`step:`) |
| `Slider` | `BinaryFloatingPoint` | 연속적인 범위 값 선택 |
| `ColorPicker` | `Color` | 시스템 색상 선택기 표시 |

다음 예제는 주요 컨트롤들을 한 화면에 조합한 일정 등록 폼입니다.

```swift
import SwiftUI

enum EventPriority: String, CaseIterable, Identifiable {
    case low = "낮음"
    case medium = "보통"
    case high = "높음"

    var id: Self { self }
}

struct EventFormView: View {
    @State private var title = ""
    @State private var isAllDay = false
    @State private var startDate = Date()
    @State private var priority: EventPriority = .medium
    @State private var reminderMinutes = 15
    @State private var accentColor: Color = .indigo
    @State private var memo = ""

    var body: some View {
        NavigationStack {
            Form {
                Section("기본 정보") {
                    TextField("일정 제목", text: $title)
                    Toggle("하루 종일", isOn: $isAllDay)
                    DatePicker(
                        "시작 시간",
                        selection: $startDate,
                        displayedComponents: isAllDay ? [.date] : [.date, .hourAndMinute]
                    )
                }

                Section("세부 옵션") {
                    Picker("중요도", selection: $priority) {
                        ForEach(EventPriority.allCases) { level in
                            Text(level.rawValue).tag(level)
                        }
                    }
                    .pickerStyle(.segmented)

                    Stepper("\(reminderMinutes)분 전 알림", value: $reminderMinutes, in: 0...120, step: 5)
                    ColorPicker("표시 색상", selection: $accentColor)
                }

                Section("메모") {
                    TextEditor(text: $memo)
                        .frame(minHeight: 80)
                }
            }
            .navigationTitle("새 일정")
        }
    }
}

#Preview {
    EventFormView()
}
```

---

## 12.3 `@FocusState`로 키보드 포커스 제어하기

입력 필드가 여러 개인 폼에서는 키보드의 "다음" 버튼을 눌렀을 때 커서가 자연스럽게 다음 필드로 이동하고, "완료"를 누르거나 툴바의 "닫기" 버튼을 눌렀을 때 키보드가 내려가야 합니다. SwiftUI는 이를 위해 **`@FocusState`** 속성 래퍼를 제공합니다.

```swift
import SwiftUI

struct FocusDemoView: View {
    enum Field: Hashable {
        case name
        case email
        case phone
    }

    @State private var name = ""
    @State private var email = ""
    @State private var phone = ""
    @FocusState private var focusedField: Field?

    var body: some View {
        NavigationStack {
            Form {
                TextField("이름", text: $name)
                    .focused($focusedField, equals: .name)
                    .submitLabel(.next)
                    .onSubmit { focusedField = .email }

                TextField("이메일", text: $email)
                    .focused($focusedField, equals: .email)
                    .keyboardType(.emailAddress)
                    .textInputAutocapitalization(.never)
                    .submitLabel(.next)
                    .onSubmit { focusedField = .phone }

                TextField("전화번호", text: $phone)
                    .focused($focusedField, equals: .phone)
                    .keyboardType(.phonePad)
            }
            .navigationTitle("연락처 입력")
            .toolbar {
                ToolbarItemGroup(placement: .keyboard) {
                    Spacer()
                    Button("키보드 닫기") {
                        focusedField = nil
                    }
                }
            }
            .onAppear {
                focusedField = .name
            }
        }
    }
}
```

`ToolbarItemGroup(placement: .keyboard)`를 추가하면 iOS 소프트웨어 키보드 상단 액세서리 바에 "키보드 닫기" 버튼이 나타납니다. 특히 숫자 키패드(`.phonePad`, `.numberPad`)는 자체 리턴 키가 없기 때문에 이 툴바 버튼이 매우 유용합니다.

---

## 12.4 실전 예제: 유효성 검사가 적용된 회원가입 폼

좋은 폼 UX의 핵심은 **불필요하게 사용자를 방해하지 않으면서도 명확한 피드백을 주는 것**입니다. 처음 화면에 들어왔을 때부터 모든 필드 아래에 빨간색 오류 메시지를 띄우기보다는, 사용자가 해당 필드를 한 번이라도 입력(수정)했거나 제출 버튼을 눌렀을 때 오류 메시지를 보여주는 방식이 자연스럽습니다.

```swift
import SwiftUI

struct SignUpFormView: View {
    enum Field: Hashable {
        case nickname
        case email
        case password
        case confirmPassword
    }

    @State private var nickname = ""
    @State private var email = ""
    @State private var password = ""
    @State private var confirmPassword = ""
    @State private var agreedToTerms = false

    @State private var showSuccessAlert = false
    @FocusState private var focusedField: Field?

    // 개별 유효성 검사 계산 프로퍼티
    private var isNicknameValid: Bool {
        nickname.trimmingCharacters(in: .whitespaces).count >= 2
    }

    private var isEmailValid: Bool {
        let pattern = #"^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$"#
        return email.range(of: pattern, options: [.regularExpression, .caseInsensitive]) != nil
    }

    private var isPasswordValid: Bool {
        password.count >= 8
    }

    private var doPasswordsMatch: Bool {
        !confirmPassword.isEmpty && password == confirmPassword
    }

    private var isFormValid: Bool {
        isNicknameValid && isEmailValid && isPasswordValid && doPasswordsMatch && agreedToTerms
    }

    var body: some View {
        NavigationStack {
            Form {
                Section("기본 정보") {
                    TextField("닉네임 (2자 이상)", text: $nickname)
                        .focused($focusedField, equals: .nickname)
                        .submitLabel(.next)
                        .onSubmit { focusedField = .email }

                    if !nickname.isEmpty && !isNicknameValid {
                        ValidationMessage(text: "닉네임은 2자 이상 입력해 주세요.")
                    }

                    TextField("이메일", text: $email)
                        .focused($focusedField, equals: .email)
                        .keyboardType(.emailAddress)
                        .textContentType(.emailAddress)
                        .textInputAutocapitalization(.never)
                        .autocorrectionDisabled()
                        .submitLabel(.next)
                        .onSubmit { focusedField = .password }

                    if !email.isEmpty && !isEmailValid {
                        ValidationMessage(text: "올바른 이메일 형식이 아닙니다.")
                    }
                }

                Section("보안") {
                    SecureField("비밀번호 (8자 이상)", text: $password)
                        .focused($focusedField, equals: .password)
                        .textContentType(.newPassword)
                        .submitLabel(.next)
                        .onSubmit { focusedField = .confirmPassword }

                    if !password.isEmpty && !isPasswordValid {
                        ValidationMessage(text: "비밀번호는 최소 8자 이상이어야 합니다.")
                    }

                    SecureField("비밀번호 확인", text: $confirmPassword)
                        .focused($focusedField, equals: .confirmPassword)
                        .textContentType(.newPassword)
                        .submitLabel(.done)
                        .onSubmit { focusedField = nil }

                    if !confirmPassword.isEmpty && !doPasswordsMatch {
                        ValidationMessage(text: "비밀번호가 서로 일치하지 않습니다.")
                    }
                }

                Section {
                    Toggle("이용약관 및 개인정보 처리방침 동의", isOn: $agreedToTerms)
                }

                Section {
                    Button("회원가입 완료") {
                        focusedField = nil
                        showSuccessAlert = true
                    }
                    .frame(maxWidth: .infinity)
                    .disabled(!isFormValid)
                }
            }
            .navigationTitle("회원가입")
            .toolbar {
                ToolbarItemGroup(placement: .keyboard) {
                    Spacer()
                    Button("완료") { focusedField = nil }
                }
            }
            .alert("가입 완료", isPresented: $showSuccessAlert) {
                Button("확인", role: .cancel) {}
            } message: {
                Text("\(nickname)님, 환영합니다!")
            }
        }
    }
}

struct ValidationMessage: View {
    let text: String

    var body: some View {
        Label(text, systemImage: "exclamationmark.circle.fill")
            .font(.caption)
            .foregroundStyle(.red)
    }
}

#Preview {
    SignUpFormView()
}
```

### 유효성 검사 설계 팁

1. **계산 프로퍼티로 파생 상태 유지**: `isFormValid`를 별도 `@State var isFormValid = false`로 저장하지 않고 계산 프로퍼티로 정의하면, 입력값이 바뀔 때마다 자동으로 최신 상태가 유지되어 동기화 버그가 사라집니다.
2. **시각적 피드백 + 버튼 비활성화**: `.disabled(!isFormValid)`만 두면 사용자가 "왜 버튼이 안 눌리지?"라고 혼란을 느낄 수 있으므로, 각 입력 필드 아래에 인라인 `ValidationMessage`를 함께 보여 주는 것이 좋습니다.
3. **서버 검증과의 분리**: 클라이언트 유효성 검사는 빠른 피드백을 위한 것이며, 이메일 중복 여부나 보안 검증은 반드시 서버 API 응답으로 한 번 더 확인해야 합니다.

---

## 요약

- `Form`은 설정과 데이터 입력 화면을 플랫폼 표준 규격에 맞게 배치해 주는 컨테이너입니다.
- `TextField`, `SecureField`, `TextEditor`에는 `.keyboardType`, `.textContentType`, `.textInputAutocapitalization`, `.autocorrectionDisabled`를 적절히 지정해 입력 경험을 높입니다.
- `Toggle`, `Picker`, `DatePicker`, `Stepper`, `Slider`, `ColorPicker`는 모두 `@State` 바인딩(`$`)과 연결해 선언적으로 값을 주고받습니다.
- `@FocusState`와 `.onSubmit`, `ToolbarItemGroup(placement: .keyboard)`를 조합하면 키보드 포커스 이동과 닫기를 매끄럽게 제어할 수 있습니다.
- 유효성 검사 결과는 계산 프로퍼티로 도출하고, 인라인 오류 안내와 `.disabled(!isFormValid)`를 함께 적용합니다.

## 연습문제

1. `ProfileEditFormView`를 만들어 이름(`TextField`), 생년월일(`DatePicker`, 미래 날짜 선택 불가), 관심 분야(`Picker`, `.menu` 스타일), 자기소개(`TextEditor`)를 `Form`으로 구성하세요.
2. 위 폼에 `@FocusState`를 적용해 "이름" 입력 후 키보드 "다음" 버튼을 누르면 자기소개 영역으로 포커스가 이동하고, 키보드 상단 툴바에 "닫기" 버튼을 추가하세요.
3. 배송비 계산기 폼을 작성해 상품 금액(`TextField`, 숫자 키패드), 수량(`Stepper`, 1~99), 빠른 배송 여부(`Toggle`)에 따라 총 결제 금액이 하단 `Section`에 실시간으로 표시되도록 구현하세요.
4. 회원가입 폼의 비밀번호 검사 조건을 강화해 "8자 이상 + 숫자 1개 이상 포함" 조건을 검사하고, 만족 여부를 체크 아이콘(`checkmark.circle.fill` / `circle`)으로 시각화해 보세요.
5. `Section` 하단에 "초기화" 버튼을 추가하고, 탭하면 모든 입력 상태와 포커스가 초기값으로 되돌아가도록 구현하세요.

---

📖 [◀ 이전: 11장. NavigationStack, TabView와 시트](ch11-NavigationStack과시트.md) | [목차](00-목차.md) | [다음: 13장. 제스처와 애니메이션 ▶](ch13-제스처와애니메이션.md)
