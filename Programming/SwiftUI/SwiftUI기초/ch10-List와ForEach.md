# 10장. List, ForEach와 Identifiable

📖 [◀ 이전: 9장. @Environment와 의존성 주입](ch09-Environment와의존성주입.md) | [목차](00-목차.md) | [다음: 11장. NavigationStack, TabView와 시트 ▶](ch11-NavigationStack과시트.md)

---

거의 모든 실전 앱은 연락처, 메시지, 할 일, 뉴스 기사, 설정 항목처럼 **데이터 컬렉션을 스크롤 가능한 목록으로 보여주는 화면**을 포함합니다. SwiftUI에서 목록을 만드는 핵심 도구는 `List`, `ForEach`, 그리고 각 항목의 고유한 정체성을 보장하는 **`Identifiable` 프로토콜**입니다.

이 장에서는 SwiftUI가 목록 항목의 변화를 효율적으로 추적하고 애니메이션을 적용하는 원리를 이해하고, `List` 스타일과 섹션 구성, 스와이프 액션, 항목 삭제/이동, 검색(`.searchable`), 새로고침(`.refreshable`), 그리고 빈 상태 표시(`ContentUnavailableView`)까지 실무에 바로 쓸 수 있는 목록 구현 기법을 익힙니다.

---

## 10.1 `Identifiable`과 `ForEach`의 핵심 원리

`ForEach`는 데이터 컬렉션을 순회하며 각 원소에 대응하는 뷰를 생성하는 구조체입니다. 이때 SwiftUI는 데이터가 추가·삭제·정렬되었을 때 **어떤 행이 같은 항목인지**를 구분할 수 있어야 합니다. 그래야 불필요한 뷰 재생성을 피하고, 부드러운 삽입/삭제 애니메이션을 적용할 수 있습니다.

### `Identifiable` 프로토콜 준수하기

가장 권장되는 방법은 모델 타입이 `Identifiable` 프로토콜을 준수하도록 하는 것입니다. `id` 프로퍼티는 각 인스턴스를 유일하게 식별할 수 있어야 하며, 보통 `UUID`나 데이터베이스의 기본 키(Primary Key)를 사용합니다.

```swift
import SwiftUI

struct TodoItem: Identifiable, Hashable {
    let id: UUID
    var title: String
    var category: String
    var isCompleted: Bool

    init(
        id: UUID = UUID(),
        title: String,
        category: String = "일반",
        isCompleted: Bool = false
    ) {
        self.id = id
        self.title = title
        self.category = category
        self.isCompleted = isCompleted
    }
}
```

모델이 `Identifiable`을 준수하면 `ForEach`에서 별도의 `id:` 매개변수를 생략할 수 있습니다.

```swift
ForEach(todos) { todo in
    Text(todo.title)
}
```

### `ForEach` 사용 시 흔한 실수

1. **중복 가능한 값에 `id: \.self` 사용**: 문자열 배열 `["사과", "바나나", "사과"]`처럼 중복 값이 있을 때 `ForEach(fruits, id: \.self)`를 사용하면 SwiftUI가 두 `"사과"`를 동일한 뷰로 취급해 렌더링 버그나 애니메이션 깨짐이 발생합니다.
2. **인덱스 범위(`0..<items.count`)로 동적 배열 순회**: `ForEach(todos.indices, id: \.self)`를 쓰고 항목을 삭제하면 배열 인덱스가 어긋나 런타임 **Index out of range** 크래시로 이어질 수 있습니다. `indices`는 절대 변경되지 않는 상수 배열에만 사용하세요.
3. **`body` 안에서 매번 `UUID()` 생성**: 계산 프로퍼티에서 모델에 `UUID()`를 새로 부여하면 뷰가 다시 그려질 때마다 모든 행이 "완전히 새로운 항목"으로 인식되어 상태와 스크롤 위치가 초기화됩니다. `id`는 모델 생성 시점에 한 번만 고정하세요.

> **참고**: `List`는 내부적으로 `ForEach`와 동일한 생성자(`List(todos) { todo in ... }`)를 제공합니다. 단일 컬렉션만 단순하게 나열할 때는 `List(todos)`로 바로 작성할 수 있고, 여러 섹션이나 정적 행을 섞고 싶을 때는 `List { ForEach(todos) { ... } }` 형태로 작성합니다.

---

## 10.2 `List` 기본 구성과 스타일

`List`는 플랫폼 관례에 맞는 스크롤, 행 구분선, 지연 로딩(Lazy Loading), 선택 하이라이트, 스와이프 제스처 등을 기본으로 제공합니다.

### `Section`으로 그룹화하기

`Section`을 사용하면 관련 항목들을 묶고 머리글(Header)과 바닥글(Footer)을 붙일 수 있습니다.

```swift
import SwiftUI

struct GroupedTodoListView: View {
    @State private var todos: [TodoItem] = [
        TodoItem(title: "SwiftUI 공식 문서 읽기", category: "학습"),
        TodoItem(title: "운동 30분 하기", category: "건강"),
        TodoItem(title: "장보기 메모 정리", category: "생활"),
        TodoItem(title: "Observation 복습", category: "학습", isCompleted: true)
    ]

    private var activeTodos: [TodoItem] {
        todos.filter { !$0.isCompleted }
    }

    private var completedTodos: [TodoItem] {
        todos.filter { $0.isCompleted }
    }

    var body: some View {
        List {
            Section {
                ForEach(activeTodos) { todo in
                    TodoRow(todo: todo)
                }
            } header: {
                Text("진행 중 (\(activeTodos.count))")
            } footer: {
                Text("완료된 항목을 탭하거나 스와이프해 상태를 변경할 수 있습니다.")
            }

            Section("완료됨 (\(completedTodos.count))") {
                ForEach(completedTodos) { todo in
                    TodoRow(todo: todo)
                }
            }
        }
        .listStyle(.insetGrouped)
    }
}

struct TodoRow: View {
    let todo: TodoItem

    var body: some View {
        HStack(spacing: 12) {
            Image(systemName: todo.isCompleted ? "checkmark.circle.fill" : "circle")
                .foregroundStyle(todo.isCompleted ? .green : .secondary)
                .font(.title3)

            VStack(alignment: .leading, spacing: 2) {
                Text(todo.title)
                    .strikethrough(todo.isCompleted)
                    .foregroundStyle(todo.isCompleted ? .secondary : .primary)
                Text(todo.category)
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
        }
        .padding(.vertical, 2)
    }
}

#Preview {
    GroupedTodoListView()
}
```

### 주요 `ListStyle` 비교

| 스타일 | 특징 | 적합한 화면 |
| :--- | :--- | :--- |
| `.automatic` | 플랫폼 기본 스타일(iOS에서는 `.insetGrouped`) | 대부분의 기본 목록 |
| `.insetGrouped` | 둥근 모서리와 여백이 있는 그룹 카드 형태 | iOS 설정, 대시보드형 목록 |
| `.grouped` | 화면 좌우를 채우는 그룹 섹션 | 클래식한 섹션 구분 화면 |
| `.plain` | 여백 없는 평면 행과 고정 섹션 헤더 | 연락처, 이메일, 피드 |
| `.inset` | 좌우 여백이 약간 있는 평면 목록 | 깔끔한 단순 리스트 |
| `.sidebar` | 접을 수 있는 사이드바 스타일 | iPadOS·macOS 내비게이션 사이드바 |

행의 구분선이나 여백을 세밀하게 조정하려면 `.listRowSeparator(.hidden)`, `.listRowInsets(...)`, `.listRowBackground(...)` 수정자를 `ForEach` 내부의 행 뷰에 적용합니다.

---

## 10.3 항목 추가, 삭제, 이동(편집 모드)

`ForEach`에 `.onDelete(perform:)`와 `.onMove(perform:)` 수정자를 붙이고, 툴바에 `EditButton()`을 배치하면 iOS 기본 앱과 동일한 편집 경험을 단 몇 줄로 구현할 수 있습니다.

```swift
import SwiftUI

struct EditableTodoListView: View {
    @State private var todos: [TodoItem] = [
        TodoItem(title: "1단계: 요구사항 정리"),
        TodoItem(title: "2단계: 데이터 모델 설계"),
        TodoItem(title: "3단계: 화면 프로토타입 작성")
    ]
    @State private var newTitle = ""

    var body: some View {
        NavigationStack {
            List {
                Section("새 항목 추가") {
                    HStack {
                        TextField("할 일 입력...", text: $newTitle)
                        Button("추가") {
                            addTodo()
                        }
                        .disabled(newTitle.trimmingCharacters(in: .whitespaces).isEmpty)
                    }
                }

                Section("목록") {
                    ForEach($todos) { $todo in
                        Toggle(isOn: $todo.isCompleted) {
                            Text(todo.title)
                                .strikethrough(todo.isCompleted)
                        }
                        .toggleStyle(.switch)
                    }
                    .onDelete(perform: deleteTodos)
                    .onMove(perform: moveTodos)
                }
            }
            .navigationTitle("할 일 관리")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    EditButton()
                }
            }
        }
    }

    private func addTodo() {
        let trimmed = newTitle.trimmingCharacters(in: .whitespaces)
        guard !trimmed.isEmpty else { return }
        withAnimation {
            todos.append(TodoItem(title: trimmed))
        }
        newTitle = ""
    }

    private func deleteTodos(at offsets: IndexSet) {
        todos.remove(atOffsets: offsets)
    }

    private func moveTodos(from source: IndexSet, to destination: Int) {
        todos.move(fromOffsets: source, toOffset: destination)
    }
}

#Preview {
    EditableTodoListView()
}
```

위 코드에서 주목할 점은 `ForEach($todos) { $todo in ... }` 구문입니다. `@State` 배열 앞에 `$`를 붙이면 각 원소를 **`Binding<TodoItem>`**으로 바로 꺼낼 수 있어, 행 내부의 `Toggle`이 원본 배열의 `isCompleted` 값을 직접 수정합니다.

> **주의**: `.onDelete`와 `.onMove`는 반드시 `List`가 아니라 **`ForEach`**에 붙여야 합니다. 또한 `EditButton()`은 iOS·iPadOS 등 편집 모드를 지원하는 플랫폼에서 동작합니다.

---

## 10.4 스와이프 액션(`.swipeActions`)

`.onDelete`는 오른쪽에서 왼쪽으로 밀 때 기본 삭제 버튼만 제공하지만, `.swipeActions`를 사용하면 **왼쪽/오른쪽 양방향**에 여러 개의 커스텀 버튼을 배치할 수 있습니다.

```swift
struct SwipeableTodoListView: View {
    @State private var todos: [TodoItem] = [
        TodoItem(title: "이메일 회신하기", category: "업무"),
        TodoItem(title: "회의 자료 업로드", category: "업무"),
        TodoItem(title: "부모님께 안부 전화", category: "가족")
    ]

    var body: some View {
        List {
            ForEach(todos) { todo in
                TodoRow(todo: todo)
                    .swipeActions(edge: .trailing, allowsFullSwipe: true) {
                        Button(role: .destructive) {
                            delete(todo)
                        } label: {
                            Label("삭제", systemImage: "trash")
                        }
                    }
                    .swipeActions(edge: .leading, allowsFullSwipe: true) {
                        Button {
                            toggleComplete(todo)
                        } label: {
                            Label(
                                todo.isCompleted ? "되돌리기" : "완료",
                                systemImage: todo.isCompleted ? "arrow.uturn.backward" : "checkmark"
                            )
                        }
                        .tint(todo.isCompleted ? .orange : .green)
                    }
            }
        }
    }

    private func delete(_ target: TodoItem) {
        todos.removeAll { $0.id == target.id }
    }

    private func toggleComplete(_ target: TodoItem) {
        if let index = todos.firstIndex(where: { $0.id == target.id }) {
            todos[index].isCompleted.toggle()
        }
    }
}
```

`allowsFullSwipe: true`를 설정하면 끝까지 길게 스와이프했을 때 첫 번째 액션이 즉시 실행됩니다. 실수로 데이터를 지우면 곤란한 삭제 버튼에는 `allowsFullSwipe: false`를 지정하는 것도 좋은 UX 선택입니다.

---

## 10.5 검색(`.searchable`), 새로고침(`.refreshable`)과 빈 상태 뷰

실무 목록 화면에는 거의 항상 검색창, 당겨서 새로고침, 그리고 검색 결과가 없을 때 보여줄 안내 화면이 함께 들어갑니다. iOS 17부터 추가된 **`ContentUnavailableView`**를 활용하면 빈 상태 UI를 매우 깔끔하게 표현할 수 있습니다.

```swift
import SwiftUI

struct SearchableBookListView: View {
    @State private var searchText = ""
    @State private var books = [
        "Swift 프로그래밍 입문",
        "SwiftUI로 배우는 Apple 앱 개발",
        "Combine과 비동기 프로그래밍",
        "동시성(async/await) 완벽 가이드",
        "SwiftData 로컬 저장소 실전"
    ]

    private var filteredBooks: [String] {
        if searchText.isEmpty {
            return books
        }
        return books.filter {
            $0.localizedCaseInsensitiveContains(searchText)
        }
    }

    var body: some View {
        NavigationStack {
            List(filteredBooks, id: \.self) { book in
                Label(book, systemImage: "book.closed")
            }
            .navigationTitle("도서 목록")
            .searchable(text: $searchText, prompt: "도서 제목 검색")
            .refreshable {
                await reloadBooks()
            }
            .overlay {
                if filteredBooks.isEmpty {
                    ContentUnavailableView.search(text: searchText)
                }
            }
        }
    }

    private func reloadBooks() async {
        try? await Task.sleep(for: .milliseconds(800))
        // 실제 앱에서는 네트워크에서 최신 데이터를 다시 받아옵니다.
    }
}

#Preview {
    SearchableBookListView()
}
```

> **참고**: `.searchable`은 `NavigationStack` 또는 `NavigationSplitView` 내부의 뷰에 적용해야 검색바가 내비게이션 영역에 올바르게 표시됩니다. `overlay`의 `ContentUnavailableView.search(text:)`는 검색어가 있을 때 표준 "검색 결과 없음" 화면을 자동으로 렌더링해 줍니다.

---

## 10.6 `List` vs `ScrollView` + `LazyVStack` 선택 기준

모든 스크롤 목록을 반드시 `List`로 만들어야 하는 것은 아닙니다. 디자인 요구사항에 따라 `ScrollView`와 `LazyVStack`의 조합이 더 적합할 때도 많습니다.

| 비교 항목 | `List` | `ScrollView` + `LazyVStack` |
| :--- | :--- | :--- |
| 기본 디자인 | 플랫폼 표준 행·구분선·여백 | 완전 자유 커스텀 레이아웃 |
| 성능(지연 로딩) | 화면에 보이는 행만 자동 생성 | 화면에 보이는 뷰만 지연 생성 |
| 스와이프 액션(`.swipeActions`) | 기본 지원 | 직접 구현 필요 |
| 편집 모드(`.onDelete`, `.onMove`) | 기본 지원 | 직접 구현 필요 |
| 다중 열 그리드, 가로 스크롤 | 제한적 | `LazyVGrid`, 가로 `ScrollView` 조합 자유 |
| 추천 용도 | 설정, 메일, 할 일, 데이터 목록 | SNS 피드, 쇼핑몰 카드 목록, 커스텀 갤러리 |

---

## 요약

- `ForEach`와 `List`는 안정적인 항목 식별을 위해 `Identifiable` 프로토콜을 준수하는 모델을 사용하는 것이 가장 안전합니다.
- 중복 가능성이 있는 값의 `id: \.self`, 동적 배열의 `indices`, 렌더링 시마다 새로 만드는 `UUID()`는 반드시 피해야 합니다.
- `List`는 `Section`으로 항목을 그룹화하고, `.listStyle(...)`로 플랫폼과 목적에 맞는 스타일을 지정할 수 있습니다.
- `ForEach`에 `.onDelete`, `.onMove`를 붙이고 `EditButton()`을 제공하면 삭제와 순서 변경을 손쉽게 지원합니다.
- `.swipeActions`, `.searchable`, `.refreshable`, `ContentUnavailableView`를 조합하면 완성도 높은 실무 목록 화면을 만들 수 있습니다.

## 연습문제

1. `Contact` 구조체(`id: UUID`, `name: String`, `phoneNumber: String`, `isFavorite: Bool`)를 `Identifiable`로 정의하고, "즐겨찾기"와 "전체 연락처" 두 개의 `Section`으로 나누어 표시하는 `ContactListView`를 작성하세요.
2. 위 `ContactListView`에 `.swipeActions`를 추가해 왼쪽 스와이프로 즐겨찾기 토글, 오른쪽 스와이프로 삭제가 되도록 구현하세요.
3. `.searchable`로 이름 또는 전화번호를 실시간 검색할 수 있게 만들고, 검색 결과가 없을 때 `ContentUnavailableView.search(text:)`가 표시되도록 개선하세요.
4. `ForEach($items)` 바인딩 문법을 사용해, 리스트의 각 행에 있는 `Toggle`을 켜고 끌 때마다 해당 항목의 완료 상태가 바뀌고 상단 요약 문구("완료 2 / 전체 5")가 실시간 갱신되는 화면을 작성하세요.
5. `List` 대신 `ScrollView` + `LazyVStack`을 사용해 100개의 카드 아이템을 스크롤할 수 있는 화면을 구현하고, `List`와 디자인 자유도·기능 차이를 비교해 보세요.

---

📖 [◀ 이전: 9장. @Environment와 의존성 주입](ch09-Environment와의존성주입.md) | [목차](00-목차.md) | [다음: 11장. NavigationStack, TabView와 시트 ▶](ch11-NavigationStack과시트.md)
