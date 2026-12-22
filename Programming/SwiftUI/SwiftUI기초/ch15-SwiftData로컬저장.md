# 15장. SwiftData로 로컬 데이터 저장하기

📖 [◀ 이전: 14장. 비동기 작업(.task)과 URLSession 네트워킹](ch14-비동기작업과네트워킹.md) | [목차](00-목차.md) | [다음: 16장. 다크 모드, 다국어와 접근성(VoiceOver) ▶](ch16-테마다국어와접근성.md)

---

앱을 종료했다가 다시 열었을 때 사용자가 작성한 메모, 할 일, 북마크가 그대로 남아 있다면 그것은 로컬 영구 저장소(persistent storage) 덕분입니다. 과거에는 Core Data라는 강력한 프레임워크가 있었지만, `.xcdatamodeld` 스키마 파일 편집과 장황한 `NSManagedObject` 코드 때문에 입문자에게 진입 장벽이 높았습니다.

iOS 17과 macOS 14에서 도입된 **SwiftData**는 Core Data의 검증된 엔진 위에서 Swift 매크로(`@Model`)와 SwiftUI 통합(`@Query`, `.modelContainer`)을 결합한 최신 영구 저장 프레임워크입니다. 별도의 시각적 모델 편집기 없이 순수 Swift 클래스만으로 스키마, 관계, 고유성 제약, 정렬·필터링을 선언적으로 작성할 수 있습니다.

이 장에서는 `@Model` 정의, `ModelContainer`와 `ModelContext`의 역할, `@Query`를 활용한 반응형 목록 조회와 동적 필터링(`#Predicate`), 생성·수정·삭제(CRUD), 모델 간 관계(`@Relationship`), 그리고 `#Preview`에서 인메모리 저장소를 사용하는 실무 팁까지 살펴봅니다.

---

## 15.1 SwiftData의 핵심 구성 요소

SwiftData는 크게 네 가지 개념으로 움직입니다.

| 구성 요소 | 역할 |
|---|---|
| `@Model` | 일반 Swift 클래스를 저장 가능한 데이터 모델로 변환하는 매크로 |
| `ModelContainer` | 실제 데이터베이스(SQLite 등)와 스키마를 관리하는 저장소 컨테이너 |
| `ModelContext` | 데이터의 삽입(`insert`), 삭제(`delete`), 조회, 저장(`save`)을 추적하는 작업 공간 |
| `@Query` | SwiftUI 뷰에서 데이터를 자동으로 조회하고 변경 사항을 실시간 반영하는 속성 래퍼 |

### 다른 로컬 저장 방식과 비교하기

| 방식 | 적합한 데이터 | 특징 |
|---|---|---|
| `@AppStorage` / `UserDefaults` | 다크 모드, 정렬 옵션 등 작은 설정값 | 단순 키-값, 대량·관계형 데이터에 부적합 |
| 파일(`FileManager` + `Codable`) | 캐시 JSON, 단일 문서 파일 | 단순하지만 검색·필터·부분 수정이 번거로움 |
| **SwiftData** | 할 일, 메모, 가계부, 관계형 구조 데이터 | 정렬·필터(`#Predicate`), 관계, CloudKit 연동 지원 |

---

## 15.2 @Model로 데이터 모델 정의하기

SwiftData 모델은 `struct`가 아닌 **`final class`**로 정의하며, 상단에 `@Model` 매크로를 붙입니다. SwiftData가 변경 추적(Observation 통합)과 영구 저장을 위해 내부 코드를 자동으로 생성해 줍니다.

```swift
import Foundation
import SwiftData

@Model
final class MemoItem {
    var title: String
    var content: String
    var isPinned: Bool
    var createdAt: Date

    init(
        title: String,
        content: String = "",
        isPinned: Bool = false,
        createdAt: Date = .now
    ) {
        self.title = title
        self.content = content
        self.isPinned = isPinned
        self.createdAt = createdAt
    }
}
```

### 유용한 @Attribute 옵션

속성에 `@Attribute` 매크로를 추가하면 저장 방식을 세밀하게 제어할 수 있습니다.

- `@Attribute(.unique)`: 중복 값을 허용하지 않습니다(예: 사용자 이메일, 외부 API의 고유 `id`). 같은 값으로 `insert`하면 기존 레코드를 갱신(upsert)합니다.
- `@Attribute(.externalStorage)`: 대용량 이미지 `Data` 등을 SQLite 행 내부가 아닌 별도 외부 파일로 분리 저장하여 조회 성능을 지킵니다.
- `@Transient`: 데이터베이스에 저장하지 않고 런타임 메모리에만 유지할 임시 속성입니다(반드시 기본값 필요).

> **참고**: `@Model` 클래스의 프로퍼티가 `String`, `Int`, `Double`, `Bool`, `Date`, `Data`, `URL`, `UUID`, `Codable` 구조체, 그리고 이들을 담은 배열/딕셔너리라면 별도 설정 없이 바로 저장됩니다.

---

## 15.3 ModelContainer 등록하기

앱 진입점(`@main`)의 `WindowGroup`에 `.modelContainer(for:)` 수정자를 붙이면 SwiftData 저장소가 초기화되고, 하위 모든 뷰의 `@Environment(\.modelContext)`에 작업 컨텍스트가 주입됩니다.

```swift
import SwiftUI
import SwiftData

@main
struct MemoBookApp: App {
    var body: some Scene {
        WindowGroup {
            MemoListView()
        }
        .modelContainer(for: MemoItem.self)
    }
}
```

모델이 여러 개라면 배열로 전달합니다. 예를 들어 `.modelContainer(for: [MemoItem.self, Tag.self])`처럼 등록할 수 있습니다. (하나의 모델이 `@Relationship`으로 연결된 다른 모델을 참조한다면, 연결된 모델은 자동으로 스키마에 포함됩니다.)

---

## 15.4 @Query와 CRUD 구현하기

뷰에서는 `@Environment(\.modelContext)`로 쓰기 작업을 수행하고, `@Query`로 데이터를 읽어 옵니다. `@Query`는 데이터베이스에 변경이 생길 때마다 뷰를 자동으로 다시 그립니다.

```swift
import SwiftUI
import SwiftData

struct MemoListView: View {
    @Environment(\.modelContext) private var modelContext
    @Query(
        sort: [
            SortDescriptor(\MemoItem.isPinned, order: .reverse),
            SortDescriptor(\MemoItem.createdAt, order: .reverse)
        ]
    ) private var memos: [MemoItem]

    @State private var showAddSheet = false
    @State private var selectedMemo: MemoItem?

    var body: some View {
        NavigationStack {
            Group {
                if memos.isEmpty {
                    ContentUnavailableView(
                        "저장된 메모가 없습니다",
                        systemImage: "note.text",
                        description: Text("오른쪽 위 + 버튼을 눌러 첫 메모를 작성해 보세요.")
                    )
                } else {
                    List {
                        ForEach(memos) { memo in
                            Button {
                                selectedMemo = memo
                            } label: {
                                MemoRowView(memo: memo)
                            }
                            .buttonStyle(.plain)
                            .swipeActions(edge: .leading) {
                                Button {
                                    memo.isPinned.toggle()
                                } label: {
                                    Label(
                                        memo.isPinned ? "고정 해제" : "고정",
                                        systemImage: memo.isPinned ? "pin.slash" : "pin"
                                    )
                                }
                                .tint(.orange)
                            }
                        }
                        .onDelete(perform: deleteMemos)
                    }
                }
            }
            .navigationTitle("메모")
            .toolbar {
                ToolbarItem(placement: .primaryAction) {
                    Button {
                        showAddSheet = true
                    } label: {
                        Label("메모 추가", systemImage: "plus")
                    }
                }
            }
            .sheet(isPresented: $showAddSheet) {
                AddMemoSheet()
            }
            .sheet(item: $selectedMemo) { memo in
                EditMemoSheet(memo: memo)
            }
        }
    }

    private func deleteMemos(at offsets: IndexSet) {
        for index in offsets {
            modelContext.delete(memos[index])
        }
    }
}

struct MemoRowView: View {
    let memo: MemoItem

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            HStack {
                if memo.isPinned {
                    Image(systemName: "pin.fill")
                        .font(.caption)
                        .foregroundStyle(.orange)
                }
                Text(memo.title)
                    .font(.headline)
            }
            if !memo.content.isEmpty {
                Text(memo.content)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
                    .lineLimit(2)
            }
            Text(memo.createdAt, style: .date)
                .font(.caption2)
                .foregroundStyle(.tertiary)
        }
        .padding(.vertical, 4)
    }
}
```

### 추가(Create)와 수정(Update) 시트

SwiftData 모델은 참조 타입(`class`)이며 내부적으로 `@Observable`과 같은 변경 추적 기능이 결합되어 있습니다. 따라서 수정 시트에서는 **`@Bindable`**을 붙여 `TextField`나 `Toggle`에 직접 양방향 바인딩할 수 있습니다.

```swift
struct AddMemoSheet: View {
    @Environment(\.modelContext) private var modelContext
    @Environment(\.dismiss) private var dismiss

    @State private var title = ""
    @State private var content = ""

    var body: some View {
        NavigationStack {
            Form {
                TextField("제목", text: $title)
                TextField("내용", text: $content, axis: .vertical)
                    .lineLimit(5...10)
            }
            .navigationTitle("새 메모")
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("취소") { dismiss() }
                }
                ToolbarItem(placement: .confirmationAction) {
                    Button("저장") {
                        let newMemo = MemoItem(
                            title: title.trimmingCharacters(in: .whitespaces),
                            content: content
                        )
                        modelContext.insert(newMemo)
                        dismiss()
                    }
                    .disabled(title.trimmingCharacters(in: .whitespaces).isEmpty)
                }
            }
        }
    }
}

struct EditMemoSheet: View {
    @Environment(\.dismiss) private var dismiss
    @Bindable var memo: MemoItem

    var body: some View {
        NavigationStack {
            Form {
                TextField("제목", text: $memo.title)
                Toggle("상단에 고정", isOn: $memo.isPinned)
                TextField("내용", text: $memo.content, axis: .vertical)
                    .lineLimit(5...10)
            }
            .navigationTitle("메모 편집")
            .toolbar {
                ToolbarItem(placement: .confirmationAction) {
                    Button("완료") { dismiss() }
                }
            }
        }
    }
}
```

> **참고**: SwiftData는 기본적으로 **자동 저장(autosave)**이 켜져 있어 `insert`, `delete`, 프로퍼티 수정 내용이 다음 런루프나 앱 백그라운드 전환 시 자동으로 디스크에 반영됩니다. 즉시 디스크에 기록해야 하는 중요한 순간(예: 결제 완료 기록 직후)이라면 `try? modelContext.save()`를 명시적으로 호출할 수도 있습니다.

---

## 15.5 동적 필터링과 #Predicate

검색어나 필터 탭에 따라 `@Query`의 결과를 동적으로 바꾸고 싶다면, **자식 뷰의 `init`**에서 `_items = Query(filter:sort:)` 형태로 쿼리를 초기화하는 것이 정석 패턴입니다.

```swift
import SwiftUI
import SwiftData

struct FilteredMemoList: View {
    @Query private var memos: [MemoItem]

    init(searchText: String, onlyPinned: Bool) {
        let predicate = #Predicate<MemoItem> { memo in
            (searchText.isEmpty || memo.title.localizedStandardContains(searchText))
            && (!onlyPinned || memo.isPinned)
        }
        _memos = Query(
            filter: predicate,
            sort: \MemoItem.createdAt,
            order: .reverse
        )
    }

    var body: some View {
        List(memos) { memo in
            MemoRowView(memo: memo)
        }
    }
}
```

> **주의**: `#Predicate` 클로저 내부는 일반 Swift 코드가 아니라 데이터베이스 쿼리로 변환(번역)되는 표현식입니다. 따라서 외부의 임의 함수나 복잡한 계산 프로퍼티는 호출할 수 없으며, `localizedStandardContains`, 비교 연산자, 논리 연산자(`&&`, `||`, `!`) 등 지원되는 표준 표현식만 사용해야 합니다.

---

## 15.6 모델 간 관계(@Relationship)

현실의 데이터는 서로 연결되어 있습니다. 예를 들어 하나의 `Folder`가 여러 개의 `MemoItem`을 포함하는 **1:N 관계**는 `@Relationship`으로 정의합니다.

```swift
import Foundation
import SwiftData

@Model
final class Folder {
    var name: String

    // 폴더를 삭제하면 포함된 메모도 함께 삭제(.cascade)
    @Relationship(deleteRule: .cascade, inverse: \MemoItem.folder)
    var memos: [MemoItem] = []

    init(name: String) {
        self.name = name
    }
}
```

`deleteRule`의 주요 옵션은 다음과 같습니다.

- `.nullify` (기본값): 부모를 삭제해도 자식 레코드는 남기고 참조만 `nil`로 바꿉니다.
- `.cascade`: 부모를 삭제하면 연결된 자식 레코드도 함께 삭제합니다.
- `.deny`: 자식이 하나라도 남아 있으면 부모 삭제를 거부합니다.

---

## 15.7 #Preview에서 인메모리 저장소 사용하기

Xcode Canvas 미리보기에서 실제 디스크 저장소를 쓰면 테스트 데이터가 계속 쌓이거나 이전 상태에 의존해 깨질 수 있습니다. `ModelConfiguration(isStoredInMemoryOnly: true)`로 인메모리 컨테이너를 만들어 샘플 데이터를 넣어 주면 깔끔한 미리보기를 유지할 수 있습니다.

```swift
#Preview {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try! ModelContainer(for: MemoItem.self, configurations: config)

    let samples = [
        MemoItem(title: "장보기 목록", content: "우유, 계란, 식빵", isPinned: true),
        MemoItem(title: "SwiftData 정리", content: "@Model, @Query, #Predicate 복습하기")
    ]
    samples.forEach { container.mainContext.insert($0) }

    return MemoListView()
        .modelContainer(container)
}
```

---

## 요약

- **SwiftData**는 `@Model` 매크로가 붙은 `final class`로 영구 저장 스키마를 순수 Swift 코드로 정의합니다.
- 앱 루트에 `.modelContainer(for:)`를 부착해 저장소와 `@Environment(\.modelContext)`를 하위 뷰에 주입합니다.
- `@Query`는 정렬·필터 결과를 실시간으로 뷰에 반영하며, 동적 검색은 자식 뷰의 `init`에서 `#Predicate`와 함께 `_items = Query(...)`로 구성합니다.
- 모델 수정 화면에서는 `@Bindable`을 사용해 속성을 SwiftUI 입력 컨트롤과 직접 양방향 바인딩할 수 있습니다.
- `@Relationship(deleteRule:inverse:)`로 1:N, N:M 관계와 삭제 규칙(`.cascade`, `.nullify` 등)을 명확히 표현합니다.
- `#Preview`에서는 `isStoredInMemoryOnly: true` 인메모리 컨테이너를 사용해 깨끗하고 재현 가능한 미리보기를 구성합니다.

---

## 연습문제

1. **카테고리 필터 추가**: `MemoItem`에 `category: String` 프로퍼티를 추가하고, `Picker`로 선택한 카테고리만 `#Predicate`로 필터링하는 `FilteredMemoList`를 완성해 보세요.
2. **즐겨찾기 토글과 카운트**: 각 메모 행에 즐겨찾기(`isPinned`) 버튼과 상단에 고정된 메모 개수를 보여 주는 요약 섹션을 추가해 보세요.
3. **폴더별 메모 앱 확장**: 15.6절의 `Folder` 모델을 앱에 실제로 연결하고, 폴더 목록 → 해당 폴더의 메모 목록 → 메모 편집으로 이어지는 3단계 `NavigationStack`을 만들어 보세요.
4. **고유성 제약 테스트**: `@Attribute(.unique)`를 가진 `Tag` 모델을 만들고, 같은 이름의 태그를 두 번 `insert`했을 때 중복이 생기지 않고 기존 객체가 갱신되는지 확인해 보세요.
5. **인메모리 미리보기 팩토리**: `#Preview` 코드를 재사용할 수 있도록 `MemoItem.previewContainer` 정적 프로퍼티를 확장(`extension`)으로 분리해 보세요.

---

📖 [◀ 이전: 14장. 비동기 작업(.task)과 URLSession 네트워킹](ch14-비동기작업과네트워킹.md) | [목차](00-목차.md) | [다음: 16장. 다크 모드, 다국어와 접근성(VoiceOver) ▶](ch16-테마다국어와접근성.md)
