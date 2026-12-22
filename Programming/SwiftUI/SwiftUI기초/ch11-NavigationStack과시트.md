# 11장. NavigationStack, TabView와 시트

📖 [◀ 이전: 10장. List, ForEach와 Identifiable](ch10-List와ForEach.md) | [목차](00-목차.md) | [다음: 12장. Form, 입력 컨트롤과 유효성 검사 ▶](ch12-Form과입력컨트롤.md)

---

사용자가 목록의 항목을 눌러 상세 화면으로 이동하거나, 하단 탭을 전환해 다른 기능으로 넘어가고, 새 항목을 추가하기 위해 모달 시트를 띄우는 흐름은 앱 사용성(UX)의 뼈대입니다. SwiftUI는 과거 `NavigationView`의 한계를 극복한 **`NavigationStack`**, 여러 주요 화면을 전환하는 **`TabView`**, 그리고 임시 작업을 위한 **`.sheet` · `.fullScreenCover` · `.alert` · `.confirmationDialog`**를 제공합니다.

이 장에서는 값 기반(Value-based) 내비게이션과 `NavigationPath`를 활용한 프로그래밍 방식 화면 전환, 타입 안전한 라우팅 열거형 설계, `TabView` 구성, 그리고 시트 크기 제어(`.presentationDetents`)까지 현대적인 SwiftUI 내비게이션 아키텍처를 체계적으로 다룹니다.

---

## 11.1 `NavigationStack`과 값 기반 내비게이션

iOS 16부터 도입된 `NavigationStack`은 데이터와 목적지 화면을 분리합니다. 과거에는 `NavigationLink(destination:)`처럼 링크마다 목적지 뷰 인스턴스를 미리 만들어 두는 방식을 썼지만, 최신 SwiftUI에서는 **값(`Hashable`)을 전달하는 `NavigationLink(value:)`**와 **`.navigationDestination(for:)`**의 조합을 권장합니다.

```swift
import SwiftUI

struct Book: Identifiable, Hashable {
    let id: UUID
    let title: String
    let author: String
    let summary: String

    init(id: UUID = UUID(), title: String, author: String, summary: String) {
        self.id = id
        self.title = title
        self.author = author
        self.summary = summary
    }
}

struct BookShelfView: View {
    let books = [
        Book(title: "Swift 기초", author: "김민수", summary: "Swift 언어의 핵심 문법과 프로토콜을 다룹니다."),
        Book(title: "SwiftUI 입문", author: "이지은", summary: "선언적 UI와 상태 관리로 Apple 앱을 만듭니다."),
        Book(title: "SwiftData 실전", author: "박서준", summary: "로컬 영구 저장과 쿼리 최적화를 익힙니다.")
    ]

    var body: some View {
        NavigationStack {
            List(books) { book in
                NavigationLink(value: book) {
                    VStack(alignment: .leading, spacing: 4) {
                        Text(book.title).font(.headline)
                        Text(book.author)
                            .font(.subheadline)
                            .foregroundStyle(.secondary)
                    }
                }
            }
            .navigationTitle("내 서재")
            .navigationDestination(for: Book.self) { book in
                BookDetailView(book: book)
            }
        }
    }
}

struct BookDetailView: View {
    let book: Book

    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 12) {
                Text(book.title)
                    .font(.largeTitle.bold())
                Text("저자: \(book.author)")
                    .font(.title3)
                    .foregroundStyle(.secondary)
                Divider()
                Text(book.summary)
                    .font(.body)
            }
            .padding()
        }
        .navigationTitle("도서 상세")
        .navigationBarTitleDisplayMode(.inline)
    }
}

#Preview {
    BookShelfView()
}
```

값 기반 내비게이션의 장점은 명확합니다.

1. **지연 생성**: 사용자가 링크를 탭하기 전까지 목적지 뷰를 생성하지 않아 메모리와 성능에 유리합니다.
2. **타입 기반 라우팅**: 같은 `Book` 타입의 링크가 여러 곳에 있어도 `.navigationDestination(for: Book.self)` 한 곳에서 목적지를 관리할 수 있습니다.
3. **프로그래밍 방식 제어**: `path` 배열이나 `NavigationPath`를 통해 코드로 화면을 푸시(Push)·팝(Pop)할 수 있습니다.

---

## 11.2 `NavigationPath`로 푸시/팝 제어하기

`NavigationStack(path: $path)`처럼 경로 상태를 바인딩으로 연결하면, 스택의 현재 상태를 직접 읽고 수정할 수 있습니다. `path`에 값을 추가하면 새 화면이 스택 위에 **푸시(Push)**되고, 마지막 값을 제거하면 이전 화면으로 **팝(Pop)**됩니다. 경로를 비우면 한 번에 루트 화면으로 되돌아갑니다(Pop to Root).

![NavigationStack Path 푸시/팝 구조](images/ch11-navigation-stack.svg)

### 타입 안전한 라우트 열거형(`enum`) 패턴

여러 종류의 화면을 오갈 때는 `Hashable`을 준수하는 열거형으로 경로를 정의하고 `NavigationPath` 또는 `[AppRoute]` 배열을 관리합니다.

```swift
import SwiftUI

enum AppRoute: Hashable {
    case bookDetail(Book)
    case authorProfile(String)
    case readingStats
}

struct RouterExampleView: View {
    @State private var path = NavigationPath()

    private let sampleBook = Book(
        title: "SwiftUI 입문",
        author: "이지은",
        summary: "상태 관리부터 내비게이션까지 한 번에 배웁니다."
    )

    var body: some View {
        NavigationStack(path: $path) {
            List {
                Section("탐색") {
                    Button("추천 도서 바로 열기") {
                        path.append(AppRoute.bookDetail(sampleBook))
                    }
                    Button("독서 통계 보기") {
                        path.append(AppRoute.readingStats)
                    }
                }
            }
            .navigationTitle("홈")
            .navigationDestination(for: AppRoute.self) { route in
                switch route {
                case .bookDetail(let book):
                    VStack(spacing: 16) {
                        Text(book.title).font(.title.bold())
                        Text(book.summary).multilineTextAlignment(.center)

                        Button("저자(\(book.author)) 프로필 보기") {
                            path.append(AppRoute.authorProfile(book.author))
                        }
                        .buttonStyle(.borderedProminent)
                    }
                    .padding()
                    .navigationTitle("도서 상세")

                case .authorProfile(let author):
                    VStack(spacing: 16) {
                        Image(systemName: "person.circle.fill")
                            .font(.system(size: 64))
                            .foregroundStyle(.indigo)
                        Text(author).font(.title2.bold())
                        Button("홈(루트)으로 한 번에 돌아가기") {
                            path = NavigationPath()
                        }
                        .buttonStyle(.bordered)
                    }
                    .navigationTitle("저자 프로필")

                case .readingStats:
                    VStack(spacing: 12) {
                        Text("이번 달 완독: 4권").font(.title2.bold())
                        Button("뒤로 가기") {
                            if !path.isEmpty {
                                path.removeLast()
                            }
                        }
                    }
                    .navigationTitle("독서 통계")
                }
            }
        }
    }
}

#Preview {
    RouterExampleView()
}
```

### `.toolbar`로 내비게이션 바 버튼 배치하기

내비게이션 바의 좌우 버튼이나 하단 도구 모음은 `.toolbar` 수정자와 `ToolbarItem`으로 구성합니다.

| `ToolbarItemPlacement` | 위치(iOS 기준) | 주로 쓰는 용도 |
| :--- | :--- | :--- |
| `.topBarLeading` | 상단 왼쪽 | 프로필, 필터, 메뉴 버튼 |
| `.topBarTrailing` | 상단 오른쪽 | 추가(`+`), 편집, 설정 버튼 |
| `.cancellationAction` | 시트 상단 왼쪽 | 취소, 닫기 |
| `.confirmationAction` | 시트 상단 오른쪽 | 저장, 완료 |
| `.bottomBar` | 하단 툴바 | 일괄 작업, 정렬, 메모 개수 표시 |

> **참고**: `.navigationTitle`과 `.toolbar`는 `NavigationStack` 바깥이 아니라 **`NavigationStack` 안쪽의 자식 뷰**에 붙여야 정상적으로 표시됩니다.

---

## 11.3 `TabView`로 주요 화면 전환하기

앱의 최상위 레벨에서 서로 독립적인 핵심 기능(예: 홈, 검색, 설정)을 전환할 때는 `TabView`를 사용합니다. iOS 18 / Xcode 16부터는 타입 안전한 **`Tab`** 구조체를 사용하는 문법이 새로 추가되어 가독성과 멀티플랫폼 지원이 좋아졌습니다.

```swift
import SwiftUI

enum MainTab: Hashable {
    case home
    case search
    case settings
}

struct MainTabView: View {
    @State private var selectedTab: MainTab = .home
    @State private var unreadCount = 3

    var body: some View {
        TabView(selection: $selectedTab) {
            Tab("홈", systemImage: "house.fill", value: .home) {
                NavigationStack {
                    VStack(spacing: 16) {
                        Text("홈 화면").font(.title.bold())
                        Button("검색 탭으로 이동") {
                            selectedTab = .search
                        }
                        .buttonStyle(.borderedProminent)
                    }
                    .navigationTitle("홈")
                }
            }
            .badge(unreadCount)

            Tab("검색", systemImage: "magnifyingglass", value: .search) {
                NavigationStack {
                    Text("검색 화면")
                        .navigationTitle("검색")
                }
            }

            Tab("설정", systemImage: "gearshape.fill", value: .settings) {
                NavigationStack {
                    Text("설정 화면")
                        .navigationTitle("설정")
                }
            }
        }
    }
}

#Preview {
    MainTabView()
}
```

> **참고**: iOS 17 이하를 지원해야 하는 프로젝트에서는 각 탭 뷰에 `.tabItem { Label("홈", systemImage: "house.fill") }`와 `.tag(MainTab.home)`를 붙이는 기존 방식을 사용합니다. 또한 탭 안에 내비게이션이 필요하다면 **`TabView` 안에 탭마다 개별 `NavigationStack`**을 두는 것이 표준 구조입니다. 그래야 탭을 전환해도 각 탭의 내비게이션 히스토리가 독립적으로 유지됩니다.

---

## 11.4 모달 화면: `.sheet`와 `.fullScreenCover`

현재 작업 맥락에서 잠깐 벗어나 새 항목을 생성하거나 상세 옵션을 설정할 때는 **시트(Sheet)**를 띄웁니다.

### Bool 기반 vs Item 기반 시트

- **`.sheet(isPresented: $isShowing)`**: 단순한 "추가" 화면이나 설정 팝업처럼 전달할 데이터가 없을 때 적합합니다.
- **`.sheet(item: $selectedBook)`**: 선택된 `Identifiable` 객체를 시트에 안전하게 넘겨야 할 때 적합합니다. 옵셔널 바인딩으로 데이터가 비어 있지 않을 때만 시트가 열리므로 상태 불일치 버그를 예방합니다.

### 시트 높이 제어: `.presentationDetents`

iOS의 바텀 시트는 `.presentationDetents`로 원하는 높이 단계(`.medium`, `.large`, `.fraction(0.4)`, `.height(320)`)를 지정할 수 있습니다.

```swift
import SwiftUI

struct SheetDemoView: View {
    @State private var showAddSheet = false
    @State private var showOnboarding = false
    @State private var selectedBook: Book?

    let sampleBook = Book(
        title: "SwiftUI 입문",
        author: "이지은",
        summary: "실습 예제로 배우는 최신 SwiftUI."
    )

    var body: some View {
        NavigationStack {
            List {
                Button("새 항목 추가 시트 열기") {
                    showAddSheet = true
                }
                Button("도서 미리보기 시트(절반 높이)") {
                    selectedBook = sampleBook
                }
                Button("전체 화면 모달 열기") {
                    showOnboarding = true
                }
            }
            .navigationTitle("모달 예제")
            .sheet(isPresented: $showAddSheet) {
                AddItemSheet()
            }
            .sheet(item: $selectedBook) { book in
                BookDetailView(book: book)
                    .presentationDetents([.medium, .large])
                    .presentationDragIndicator(.visible)
            }
            .fullScreenCover(isPresented: $showOnboarding) {
                OnboardingCoverView()
            }
        }
    }
}

struct AddItemSheet: View {
    @Environment(\.dismiss) private var dismiss
    @State private var title = ""

    var body: some View {
        NavigationStack {
            Form {
                TextField("제목 입력", text: $title)
            }
            .navigationTitle("새 항목")
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("취소") { dismiss() }
                }
                ToolbarItem(placement: .confirmationAction) {
                    Button("저장") { dismiss() }
                        .disabled(title.trimmingCharacters(in: .whitespaces).isEmpty)
                }
            }
        }
    }
}

struct OnboardingCoverView: View {
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        VStack(spacing: 24) {
            Image(systemName: "sparkles")
                .font(.system(size: 64))
                .foregroundStyle(.indigo)
            Text("앱 시작하기").font(.largeTitle.bold())
            Button("시작하기") {
                dismiss()
            }
            .buttonStyle(.borderedProminent)
        }
    }
}

#Preview {
    SheetDemoView()
}
```

시트나 전체 화면 커버를 닫을 때는 내부 뷰에서 `@Environment(\.dismiss) private var dismiss`를 선언해 `dismiss()`를 호출하면 됩니다.

---

## 11.5 경고창(`.alert`)과 확인 대화상자(`.confirmationDialog`)

사용자의 중요한 결정(삭제, 로그아웃, 초기화 등)을 되물을 때는 `.alert`나 `.confirmationDialog`를 사용합니다.

```swift
struct DialogDemoView: View {
    @State private var showDeleteAlert = false
    @State private var showOptionsDialog = false
    @State private var statusMessage = "대기 중"

    var body: some View {
        VStack(spacing: 20) {
            Text("상태: \(statusMessage)")
                .font(.headline)

            Button("항목 삭제", role: .destructive) {
                showDeleteAlert = true
            }
            .buttonStyle(.bordered)

            Button("정렬 옵션 열기") {
                showOptionsDialog = true
            }
            .buttonStyle(.borderedProminent)
        }
        .alert("정말 삭제하시겠습니까?", isPresented: $showDeleteAlert) {
            Button("삭제", role: .destructive) {
                statusMessage = "항목이 삭제되었습니다."
            }
            Button("취소", role: .cancel) {}
        } message: {
            Text("삭제한 데이터는 되돌릴 수 없습니다.")
        }
        .confirmationDialog("정렬 기준 선택", isPresented: $showOptionsDialog, titleVisibility: .visible) {
            Button("최신순") { statusMessage = "최신순 정렬" }
            Button("이름순") { statusMessage = "이름순 정렬" }
            Button("취소", role: .cancel) {}
        }
    }
}
```

| 모달 종류 | 닫기 제스처 | 적합한 상황 |
| :--- | :--- | :--- |
| `.sheet` | 아래로 스와이프 | 편집, 생성, 필터, 간단한 상세 보기 |
| `.fullScreenCover` | 명시적 버튼 필수 | 온보딩, 로그인, 미디어 뷰어, 카메라 |
| `.alert` | 버튼 선택 필수 | 오류 안내, 되돌릴 수 없는 삭제 최종 확인 |
| `.confirmationDialog` | 바깥 영역 탭/취소 | 여러 선택지 중 하나를 고르는 액션 시트 |

---

## 요약

- 최신 SwiftUI는 `NavigationStack`, `NavigationLink(value:)`, `.navigationDestination(for:)`를 조합한 값 기반 내비게이션을 사용합니다.
- `NavigationPath`와 `Hashable` 라우트 열거형을 결합하면 코드로 푸시, 팝, 루트 복귀를 자유롭게 제어할 수 있습니다.
- `TabView`의 각 탭은 개별 `NavigationStack`을 품는 구조가 표준이며, `selection` 바인딩으로 탭을 프로그래밍 방식으로 전환할 수 있습니다.
- 데이터 전달이 필요한 시트는 `.sheet(item:)`을 사용하면 안전하며, `.presentationDetents`로 시트 높이를 조절할 수 있습니다.
- 파괴적 작업의 확인에는 `.alert`, 여러 옵션 선택에는 `.confirmationDialog`를 사용합니다.

## 연습문제

1. `enum SettingRoute: Hashable`을 정의해 `.account`, `.notifications`, `.privacy` 세 화면을 `NavigationStack(path:)`로 이동하고, 각 화면에서 루트로 한 번에 돌아가는 버튼을 추가하세요.
2. `TabView`를 사용해 "오늘", "보관함", "설정" 세 개의 탭을 구성하고, "보관함" 탭에 `.badge(5)`를 표시해 보세요.
3. 항목 목록에서 각 행을 탭하면 `.sheet(item:)`으로 절반 높이(`.medium`)의 상세 미리보기 시트가 열리도록 구현하세요.
4. 시트 내부에 `TextField`와 "저장"/"취소" 툴바 버튼을 배치하고, 저장 시 부모 뷰의 목록에 새 항목이 추가된 뒤 `dismiss()`로 시트가 닫히도록 만드세요.
5. "모든 기록 초기화" 버튼을 만들고, 탭했을 때 `.alert`로 최종 확인을 거친 뒤에만 상태 배열이 비워지도록 구현하세요.

---

📖 [◀ 이전: 10장. List, ForEach와 Identifiable](ch10-List와ForEach.md) | [목차](00-목차.md) | [다음: 12장. Form, 입력 컨트롤과 유효성 검사 ▶](ch12-Form과입력컨트롤.md)
