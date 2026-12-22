# 11장. Gio::ListStore와 Gtk::ListView

📖 [◀ 이전: 10장. 대화상자와 파일 선택기](ch10-대화상자와파일선택기.md) | [목차](00-목차.md) | [다음: 12장. Gtk::ColumnView와 정렬·필터 ▶](ch12-ColumnView와정렬필터.md)

---

수백~수십만 건의 항목을 화면에 나열할 때, `Gtk::Box`나 `Gtk::ListBox`에 모든 행 위젯을 미리 만들어 넣으면 메모리 사용량이 급증하고 스크롤이 급격히 느려집니다. GTK 3에서는 이 문제를 풀기 위해 `Gtk::TreeView`와 `Gtk::ListStore`를 사용했지만, 복잡한 셀 렌더러(`CellRenderer`) API와 경직된 구조 때문에 커스터마이징이 매우 까다로웠습니다.

GTK 4에서는 **가상화(Virtualization)와 위젯 재사용**을 핵심으로 하는 새로운 모델/뷰 아키텍처인 `Gio::ListModel` + `Gtk::ListItemFactory` + `Gtk::ListView`를 도입했습니다. 이 장에서는 전체 파이프라인의 동작 원리를 이해하고, `Gio::ListStore`, `Gtk::SignalListItemFactory`, `Gtk::SingleSelection`, `Gtk::FilterListModel`을 조합해 실시간 검색이 가능한 고성능 리스트 뷰를 완성해 봅니다.

## 11.1 GTK 4 모델/뷰 파이프라인 이해하기

GTK 4 리스트 뷰는 역할을 명확히 나눈 4계층 파이프라인으로 동작합니다.

![GTK 4 ListView 모델 · 팩토리 · 셀 재사용 흐름](images/ch11-listmodel-pipeline.svg)

1. **데이터 모델 (`Gio::ListModel` / `Gio::ListStore<T>`)**: 화면과 완전히 분리된 순수 데이터 객체 목록입니다. 여기에 `Gtk::FilterListModel`이나 `Gtk::SortListModel`을 겹쳐 감쌀 수 있습니다.
2. **선택 모델 (`Gtk::SelectionModel`)**: 현재 어떤 항목이 선택되었는지 상태를 관리합니다. 대표적으로 단일 선택용 `Gtk::SingleSelection`, 다중 선택용 `Gtk::MultiSelection`, 선택 불가용 `Gtk::NoSelection`이 있습니다.
3. **아이템 팩토리 (`Gtk::SignalListItemFactory`)**: 화면에 보일 행 위젯을 **생성(`setup`)**하고, 스크롤될 때마다 새 데이터를 **바인딩(`bind`)**하며, 벗어난 위젯의 데이터를 정리(`unbind`)합니다.
4. **뷰 (`Gtk::ListView` / `Gtk::GridView` / `Gtk::ColumnView`)**: 현재 뷰포트에 보이는 개수(+ 소량의 여유 버퍼)만큼만 위젯을 유지하며 스크롤 시 기존 위젯을 재사용합니다.

| 구분 | `Gtk::ListBox` | `Gtk::TreeView` (레거시) | `Gtk::ListView` (GTK 4) |
| --- | --- | --- | --- |
| 대량 데이터 성능 | 수천 행부터 저하 | 양호 | 수십만 행도 쾌적 (완전 가상화) |
| 행 위젯 구성 | 임의의 위젯 자유 배치 | `CellRenderer` 제한적 | 임의의 일반 GTK 위젯 자유 배치 |
| 필터/정렬 | 콜백 함수 직접 재평가 | `TreeModelFilter`/`Sort` | `FilterListModel`/`SortListModel` 체이닝 |
| 권장 용도 | 설정 목록 등 소규모(<100행) | 신규 개발 비권장 | 대량 목록·로그·파일 브라우저 |

## 11.2 데이터 모델 클래스 만들기 (`Glib::Object` 파생)

`Gio::ListStore<T>`는 `Glib::Object`를 상속한 타입 `T`만 저장할 수 있습니다. 따라서 각 항목을 표현하는 데이터 클래스를 만들 때는 `Glib::Object`를 상속하고 `create()` 정적 팩토리 메서드로 `Glib::RefPtr<T>`를 반환하는 관용구를 따릅니다.

```cpp
#include <gtkmm.h>
#include <string>

class TaskItem : public Glib::Object {
public:
    static Glib::RefPtr<TaskItem> create(Glib::ustring title,
                                         Glib::ustring category,
                                         bool done = false) {
        return Glib::make_refptr_for_instance<TaskItem>(
            new TaskItem(std::move(title), std::move(category), done));
    }

    const Glib::ustring& title() const { return m_title; }
    const Glib::ustring& category() const { return m_category; }
    bool done() const { return m_done; }
    void set_done(bool value) { m_done = value; }

protected:
    TaskItem(Glib::ustring title, Glib::ustring category, bool done)
        : m_title(std::move(title)),
          m_category(std::move(category)),
          m_done(done) {}

private:
    Glib::ustring m_title;
    Glib::ustring m_category;
    bool m_done;
};
```

> **참고**: `Glib::make_refptr_for_instance<T>(new T(...))`는 gtkmm-4.0에서 `Glib::Object` 파생 클래스를 안전하게 `Glib::RefPtr<T>`로 감싸는 표준 방법입니다. 생성자를 `protected`로 두면 실수로 스택이나 생 포인터로 생성하는 일을 막을 수 있습니다.

데이터가 준비되면 `Gio::ListStore<TaskItem>`에 추가합니다.

```cpp
auto store = Gio::ListStore<TaskItem>::create();
store->append(TaskItem::create("CMakeLists.txt 정리", "빌드", true));
store->append(TaskItem::create("이벤트 컨트롤러 리팩토링", "UI", false));
store->append(TaskItem::create("파일 열기 비동기 처리", "기능", false));
```

`Gio::ListStore`는 `append()`, `insert()`, `remove()`, `remove_all()`, `splice()` 메서드를 제공하며, 변경이 일어날 때마다 자동으로 `signal_items_changed()`를 방출해 연결된 모든 뷰가 최소 범위만 갱신하도록 만듭니다.

## 11.3 `Gtk::SignalListItemFactory`의 4단계 생명주기

`Gtk::SignalListItemFactory`를 제대로 이해하는 것이 GTK 4 모델/뷰의 핵심입니다. 팩토리는 각 `Gtk::ListItem` 객체에 대해 네 가지 시그널을 순서대로 호출합니다.

1. **`signal_setup(list_item)`**: 재사용 가능한 빈 위젯 트리를 **딱 한 번** 만들어 `list_item->set_child(*widget)`로 연결합니다. 여기에는 아직 데이터 객체(`get_item()`)가 없습니다.
2. **`signal_bind(list_item)`**: 실제 데이터 객체가 배정될 때 호출됩니다. `list_item->get_item()`에서 `TaskItem`을 꺼내 위젯의 텍스트, 아이콘, 상태 등을 채웁니다.
3. **`signal_unbind(list_item)`**: 행이 화면 밖으로 나가거나 다른 데이터로 교체되기 전에 호출됩니다. `bind`에서 연결한 데이터 전용 시그널이나 참조가 있다면 여기서 해제합니다.
4. **`signal_teardown(list_item)`**: 위젯 자체가 더 이상 필요 없어져 파괴되기 직전에 호출됩니다. 보통은 GTK가 자식 위젯을 자동 정리하므로 비워 두는 경우가 많습니다.

> **주의**: `setup`에서 만든 위젯은 스크롤할 때마다 **서로 다른 데이터 항목에 재사용**됩니다. 따라서 `bind`에서는 이전 데이터로 설정된 값(예: CSS 클래스, 체크 상태, 아이콘)을 반드시 덮어쓰거나 초기화해야 화면에 잔상 버그가 생기지 않습니다.

## 11.4 `Gtk::SingleSelection`과 `Gtk::ListView` 연결하기

선택 상태를 관리하기 위해 `store`를 `Gtk::SingleSelection`으로 감싸고, `Gtk::ListView`에 `selection`과 `factory`를 전달합니다.

```cpp
#include <gtkmm.h>

class SimpleListWindow : public Gtk::Window {
public:
    SimpleListWindow() {
        set_title("Gio::ListStore + Gtk::ListView");
        set_default_size(520, 420);

        auto root = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 8);
        root->set_margin(12);
        set_child(*root);

        // 1) 데이터 모델 생성 및 항목 추가
        m_store = Gio::ListStore<TaskItem>::create();
        for (int i = 1; i <= 500; ++i) {
            const Glib::ustring cat = (i % 3 == 0) ? "버그"
                                    : (i % 3 == 1) ? "기능"
                                    : "문서";
            m_store->append(TaskItem::create(
                Glib::ustring::compose("작업 항목 #%1", i),
                cat,
                i % 5 == 0));
        }

        // 2) 선택 모델 래핑
        m_selection = Gtk::SingleSelection::create(m_store);
        m_selection->set_autoselect(true);
        m_selection->signal_selection_changed().connect(
            [this](guint /*pos*/, guint /*n_items*/) {
                auto item = std::dynamic_pointer_cast<TaskItem>(
                    m_selection->get_selected_item());
                if (item) {
                    m_status.set_text(
                        Glib::ustring::compose("선택됨: [%1] %2",
                                               item->category(), item->title()));
                }
            });

        // 3) 팩토리 구성 (setup / bind)
        auto factory = Gtk::SignalListItemFactory::create();
        factory->signal_setup().connect(
            [](const Glib::RefPtr<Gtk::ListItem>& list_item) {
                auto row = Gtk::make_managed<Gtk::Box>(
                    Gtk::Orientation::HORIZONTAL, 10);
                row->set_margin_top(6);
                row->set_margin_bottom(6);
                row->set_margin_start(10);
                row->set_margin_end(10);

                auto badge = Gtk::make_managed<Gtk::Label>();
                badge->set_width_chars(6);
                badge->add_css_class("caption");
                badge->add_css_class("dim-label");

                auto title = Gtk::make_managed<Gtk::Label>();
                title->set_xalign(0.0f);
                title->set_hexpand(true);

                auto state = Gtk::make_managed<Gtk::Label>();

                row->append(*badge);
                row->append(*title);
                row->append(*state);
                list_item->set_child(*row);
            });

        factory->signal_bind().connect(
            [](const Glib::RefPtr<Gtk::ListItem>& list_item) {
                auto item = std::dynamic_pointer_cast<TaskItem>(
                    list_item->get_item());
                auto* row = dynamic_cast<Gtk::Box*>(list_item->get_child());
                if (!item || !row) return;

                auto* badge = dynamic_cast<Gtk::Label*>(row->get_first_child());
                auto* title = dynamic_cast<Gtk::Label*>(badge->get_next_sibling());
                auto* state = dynamic_cast<Gtk::Label*>(title->get_next_sibling());

                badge->set_text(item->category());
                title->set_text(item->title());
                state->set_text(item->done() ? "완료" : "진행 중");
            });

        // 4) ListView 생성 및 ScrolledWindow 배치
        auto list_view = Gtk::make_managed<Gtk::ListView>(m_selection, factory);
        list_view->set_single_click_activate(false);
        list_view->signal_activate().connect([this](guint position) {
            auto item = std::dynamic_pointer_cast<TaskItem>(
                m_selection->get_object(position));
            if (item) {
                item->set_done(!item->done());
                // 화면에 보이는 해당 위치의 갱신을 유도하기 위해 items_changed 알림 또는
                // 실제 앱에서는 Glib::Object 속성(Glib::Property) 바인딩 사용 권장
                m_status.set_text(
                    Glib::ustring::compose("토글: %1 → %2",
                                           item->title(),
                                           item->done() ? "완료" : "진행 중"));
            }
        });

        auto scrolled = Gtk::make_managed<Gtk::ScrolledWindow>();
        scrolled->set_vexpand(true);
        scrolled->set_child(*list_view);
        root->append(*scrolled);

        m_status.set_xalign(0.0f);
        m_status.add_css_class("dim-label");
        root->append(m_status);
    }

private:
    Glib::RefPtr<Gio::ListStore<TaskItem>> m_store;
    Glib::RefPtr<Gtk::SingleSelection> m_selection;
    Gtk::Label m_status;
};
```

500개가 아니라 50,000개를 넣더라도 `signal_setup()`은 화면 높이에 들어오는 약 15~25번만 호출됩니다. 이것이 가상화의 위력입니다.

> **팁**: `bind` 내부에서 `get_first_child()`/`get_next_sibling()` 순회가 번거롭다면, 행 위젯을 별도의 `class TaskRow : public Gtk::Box`로 정의해 `set_title()`, `set_category()`, `set_done()` 메서드를 두면 코드가 훨씬 읽기 좋고 안전해집니다.

## 11.5 실시간 필터링: `Gtk::FilterListModel`과 `Gtk::CustomFilter`

검색창(`Gtk::SearchEntry`)에 키워드를 입력할 때마다 원본 `m_store`를 건드리지 않고 화면에 보이는 항목만 걸러내려면 `Gtk::FilterListModel`을 중간에 끼워 넣으면 됩니다.

```cpp
// 필터 조건을 보관할 멤버 변수
Glib::ustring m_query;

// 검색 필터 모델 생성
auto filter = Gtk::CustomFilter::create(
    [this](const Glib::RefPtr<Glib::ObjectBase>& obj) -> bool {
        if (m_query.empty()) {
            return true;
        }
        auto item = std::dynamic_pointer_cast<TaskItem>(obj);
        if (!item) {
            return false;
        }
        const auto lower_query = m_query.lowercase();
        return item->title().lowercase().find(lower_query) != Glib::ustring::npos
            || item->category().lowercase().find(lower_query) != Glib::ustring::npos;
    });

auto filter_model = Gtk::FilterListModel::create(m_store, filter);
auto selection = Gtk::SingleSelection::create(filter_model);
```

검색창 텍스트가 바뀔 때는 `m_query`를 갱신하고 `filter->changed(Gtk::Filter::Change::DIFFERENT)`만 호출하면 됩니다.

```cpp
auto search = Gtk::make_managed<Gtk::SearchEntry>();
search->set_placeholder_text("제목 또는 카테고리 검색...");
search->signal_search_changed().connect([this, search, filter]() {
    m_query = search->get_text();
    filter->changed(Gtk::Filter::Change::DIFFERENT);
});
```

### `Gtk::Filter::Change` 힌트 최적화

필터 조건이 어떻게 바뀌었는지 알려 주면 GTK가 재검사 범위를 줄일 수 있습니다.

- `Gtk::Filter::Change::MORE_STRICT`: 검색어가 길어져 이전보다 **더 적은** 항목만 통과할 때. 이미 제외된 항목은 다시 검사하지 않아 매우 빠릅니다.
- `Gtk::Filter::Change::LESS_STRICT`: 검색어가 짧아져 이전보다 **더 많은** 항목이 통과할 때. 이미 통과한 항목은 다시 검사하지 않습니다.
- `Gtk::Filter::Change::DIFFERENT`: 조건이 완전히 달라져 전체 항목을 다시 평가해야 할 때.

## 11.6 `unbind`에서 시그널 누수 방지하기

행 위젯 안에 `Gtk::CheckButton`처럼 사용자와 상호작용하는 위젯을 넣었다면, `bind`에서 체크 토글 시그널을 연결한 뒤 `unbind`에서 반드시 연결을 끊어야 합니다. 그렇지 않으면 위젯이 재사용될 때마다 이전 데이터 항목의 시그널 핸들러가 중복 누적되어 엉뚱한 항목의 상태가 함께 바뀌어 버립니다.

```cpp
// signal_bind 안에서 연결하고 sigc::connection을 보관했다가 signal_unbind에서 disconnect()
std::unordered_map<Gtk::ListItem*, sigc::connection> connections;

factory->signal_bind().connect(
    [&connections](const Glib::RefPtr<Gtk::ListItem>& list_item) {
        auto item = std::dynamic_pointer_cast<TaskItem>(list_item->get_item());
        auto* check = dynamic_cast<Gtk::CheckButton*>(list_item->get_child());
        if (!item || !check) return;

        check->set_active(item->done());
        connections[list_item.get()] = check->signal_toggled().connect(
            [item, check]() {
                item->set_done(check->get_active());
            });
    });

factory->signal_unbind().connect(
    [&connections](const Glib::RefPtr<Gtk::ListItem>& list_item) {
        if (auto it = connections.find(list_item.get()); it != connections.end()) {
            it->second.disconnect();
            connections.erase(it);
        }
    });
```

> **참고**: `check->set_active(item->done())`을 호출한 **뒤에** `signal_toggled()`를 연결해야, 바인딩 과정에서 불필요하게 토글 콜백이 실행되는 것을 막을 수 있습니다.

## 요약

- GTK 4의 `Gtk::ListView`는 **데이터 모델 → 선택 모델 → 아이템 팩토리 → 뷰**의 4계층 파이프라인으로 동작하며, 보이는 행의 위젯만 생성·재사용하는 가상화를 기본 제공합니다.
- `Gio::ListStore<T>`에는 `Glib::Object`를 상속하고 `Glib::make_refptr_for_instance`로 생성한 데이터 객체를 담습니다.
- `Gtk::SignalListItemFactory`는 `setup`(위젯 1회 생성), `bind`(데이터 채우기), `unbind`(시그널/참조 정리), `teardown`(위젯 파괴) 4단계로 동작합니다.
- `Gtk::FilterListModel`과 `Gtk::CustomFilter`를 `SingleSelection` 앞에 끼워 넣으면 원본 데이터를 훼손하지 않고 실시간 검색·필터링을 구현할 수 있습니다.
- 재사용되는 위젯의 시그널은 `bind`에서 연결하고 `unbind`에서 반드시 `disconnect()`해야 중복 호출 버그를 방지할 수 있습니다.

## 연습문제

1. `TaskRow`라는 커스텀 위젯 클래스(`Gtk::Box` 상속)를 만들어 11.4절의 `get_first_child()`/`get_next_sibling()` 순회를 깔끔한 `set_item(const TaskItem&)` 호출로 리팩토링해 보세요.
2. `TaskItem`에 완료 체크박스를 넣고, 11.6절의 `unbind` 연결 해제 패턴을 적용해 체크를 토글한 뒤 위아래로 크게 스크롤해도 상태가 섞이지 않는지 검증해 보세요.
3. 검색어 길이가 늘어났는지 줄어들었는지를 비교해 `Gtk::Filter::Change::MORE_STRICT`와 `LESS_STRICT`, `DIFFERENT`를 적절히 구분해 호출하도록 필터 로직을 개선해 보세요.
4. `Gio::ListStore<TaskItem>`에 10,000개의 항목을 추가하고 `signal_setup()`과 `signal_bind()`가 각각 몇 번 호출되는지 카운터로 출력해 가상화 효과를 직접 확인해 보세요.
5. `Gtk::DropDown`과 연계해 카테고리(`"전체"`, `"버그"`, `"기능"`, `"문서"`) 선택과 텍스트 검색어를 동시에 만족하는 복합 필터를 만들어 보세요.

---

📖 [◀ 이전: 10장. 대화상자와 파일 선택기](ch10-대화상자와파일선택기.md) | [목차](00-목차.md) | [다음: 12장. Gtk::ColumnView와 정렬·필터 ▶](ch12-ColumnView와정렬필터.md)
