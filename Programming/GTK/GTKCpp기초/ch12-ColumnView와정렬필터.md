# 12장. Gtk::ColumnView와 정렬·필터

📖 [◀ 이전: 11장. Gio::ListStore와 Gtk::ListView](ch11-GioListStore와GtkListView.md) | [목차](00-목차.md) | [다음: 13장. Cairo/DrawingArea 커스텀 드로잉 ▶](ch13-Cairo와DrawingArea커스텀드로잉.md)

---

11장에서 살펴본 `Gtk::ListView`는 단일 열 목록에 최적화되어 있습니다. 하지만 시스템 로그, 프로세스 목록, 파일 관리자처럼 **여러 열(Column)을 가진 표 형태의 데이터**를 보여 주고, 열 헤더를 클릭해 오름차순·내림차순으로 정렬하고 싶다면 `Gtk::ColumnView`가 정답입니다.

`Gtk::ColumnView`는 `Gtk::ListView`와 똑같은 `Gio::ListModel` + `Gtk::SignalListItemFactory` + `Gtk::SelectionModel` 기반 위에 **열 정의(`Gtk::ColumnViewColumn`)**와 **정렬 모델(`Gtk::SortListModel`)**을 결합한 위젯입니다. 이 장에서는 필터·정렬·선택이 모두 통합된 테이블 뷰를 만들고, 수만 건의 데이터를 쾌적하게 다루는 최적화 기법을 익힙니다.

## 12.1 필터 + 정렬 + 선택 모델 체이닝

GTK 4 모델/뷰의 가장 큰 장점은 레고 블록처럼 모델을 감쌀 수 있다는 점입니다. 테이블 뷰에서 검색 필터와 열 정렬을 동시에 지원하려면 다음 순서로 모델을 연결합니다.

```text
Gio::ListStore<LogEntry>          (원본 데이터)
    └─▶ Gtk::FilterListModel      (검색어/레벨 필터링)
            └─▶ Gtk::SortListModel    (열 헤더 클릭 정렬)
                    └─▶ Gtk::SingleSelection (선택 상태 관리)
                            └─▶ Gtk::ColumnView (테이블 렌더링)
```

> **참고**: `FilterListModel`을 **`SortListModel` 안쪽**에 배치하는 것이 중요합니다. 먼저 필터로 개수를 줄인 뒤 정렬해야 정렬 연산량이 크게 줄어듭니다.

이때 `Gtk::SortListModel`에 전달할 `Sorter`는 직접 만들지 않고, **`column_view->get_sorter()`**를 그대로 넘겨주면 됩니다. 사용자가 어떤 열 헤더를 클릭하든 `Gtk::ColumnView`가 내부적으로 해당 열의 `Sorter`로 자동 전환해 줍니다.

## 12.2 `Gtk::ColumnViewColumn`과 정렬기(`Sorter`) 구성

각 열은 `Gtk::ColumnViewColumn::create("헤더 제목", factory)`로 생성합니다. 주요 메서드는 다음과 같습니다.

- `set_fixed_width(int width)`: 열 너비를 고정 픽셀로 지정합니다.
- `set_expand(bool expand)`: 남는 가로 공간을 이 열이 채우도록 합니다. (보통 메시지·설명 열에 지정)
- `set_resizable(bool resizable)`: 사용자가 마우스로 열 경계를 끌어 너비를 조절할 수 있게 합니다.
- `set_sorter(const Glib::RefPtr<Gtk::Sorter>& sorter)`: 이 열 헤더를 클릭했을 때 사용할 정렬 기준을 연결합니다.

정렬 기준은 `Gtk::CustomSorter::create()`로 정의하는 것이 C++20에서 가장 유연하고 명확합니다. 비교 함수는 다음 세 값 중 하나를 `Gtk::Ordering`으로 반환합니다.

- `Gtk::Ordering::SMALLER`: 첫 번째 항목이 앞설 때
- `Gtk::Ordering::EQUAL`: 두 항목의 순서가 같을 때
- `Gtk::Ordering::LARGER`: 첫 번째 항목이 뒤설 때

```cpp
#include <gtkmm.h>

template <typename T, typename Getter>
Glib::RefPtr<Gtk::CustomSorter> make_sorter(Getter getter) {
    return Gtk::CustomSorter::create(
        [getter](const Glib::RefPtr<const Glib::ObjectBase>& lhs,
                 const Glib::RefPtr<const Glib::ObjectBase>& rhs) -> Gtk::Ordering {
            auto a = std::dynamic_pointer_cast<const T>(lhs);
            auto b = std::dynamic_pointer_cast<const T>(rhs);
            if (!a || !b) {
                return Gtk::Ordering::EQUAL;
            }
            const auto va = getter(*a);
            const auto vb = getter(*b);
            if (va < vb) return Gtk::Ordering::SMALLER;
            if (va > vb) return Gtk::Ordering::LARGER;
            return Gtk::Ordering::EQUAL;
        });
}
```

이 작은 헬퍼 템플릿 하나만 있으면 문자열, 정수, 타임스탬프 등 어떤 필드에 대해서도 간결하게 열 정렬기를 만들 수 있습니다.

> **주의**: `Gtk::CustomSorter`의 비교 함수 시그니처는 `const Glib::RefPtr<const Glib::ObjectBase>&`입니다. `gtkmm-4.0` 버전에 따라 `std::dynamic_pointer_cast`에 `const`를 정확히 맞춰야 컴파일 오류가 나지 않습니다. (구버전 gtkmm 4.0~4.6에서는 `Glib::RefPtr<Glib::ObjectBase>` 대신 원시 포인터 `gconstpointer` 기반일 수 있으므로, 설치된 `gtkmm-4.0` 헤더의 `CustomSorter::SlotCompare` 정의를 참고하세요.)

## 12.3 실전 예제: 정렬·검색 가능한 로그 테이블 뷰

아래 예제는 시각(`timestamp`), 레벨(`level`), 모듈(`module`), 메시지(`message`) 4개 열을 가진 `Gtk::ColumnView`에 **레벨 드롭다운 필터**, **실시간 텍스트 검색**, **열 헤더 클릭 정렬**, 그리고 **대량 행 가상화(10,000건)**를 모두 통합한 완전한 애플리케이션입니다.

```cpp
#include <gtkmm.h>
#include <chrono>
#include <format>
#include <vector>

class LogEntry : public Glib::Object {
public:
    static Glib::RefPtr<LogEntry> create(int id,
                                         Glib::ustring timestamp,
                                         Glib::ustring level,
                                         Glib::ustring module,
                                         Glib::ustring message) {
        return Glib::make_refptr_for_instance<LogEntry>(
            new LogEntry(id, std::move(timestamp), std::move(level),
                         std::move(module), std::move(message)));
    }

    int id() const { return m_id; }
    const Glib::ustring& timestamp() const { return m_timestamp; }
    const Glib::ustring& level() const { return m_level; }
    const Glib::ustring& module() const { return m_module; }
    const Glib::ustring& message() const { return m_message; }

protected:
    LogEntry(int id, Glib::ustring ts, Glib::ustring lvl,
             Glib::ustring mod, Glib::ustring msg)
        : m_id(id),
          m_timestamp(std::move(ts)),
          m_level(std::move(lvl)),
          m_module(std::move(mod)),
          m_message(std::move(msg)) {}

private:
    int m_id;
    Glib::ustring m_timestamp;
    Glib::ustring m_level;
    Glib::ustring m_module;
    Glib::ustring m_message;
};

class LogViewerWindow : public Gtk::Window {
public:
    LogViewerWindow() {
        set_title("Gtk::ColumnView 로그 뷰어");
        set_default_size(860, 520);

        auto root = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 8);
        root->set_margin(12);
        set_child(*root);

        // 상단 필터 바: 검색창 + 레벨 선택 드롭다운
        auto toolbar = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::HORIZONTAL, 8);
        m_search.set_placeholder_text("모듈 또는 메시지 검색...");
        m_search.set_hexpand(true);
        toolbar->append(m_search);

        auto levels = Gtk::StringList::create({"ALL", "INFO", "WARN", "ERROR"});
        m_level_dropdown.set_model(levels);
        m_level_dropdown.set_selected(0);
        toolbar->append(m_level_dropdown);
        root->append(*toolbar);

        // 1) 원본 데이터 모델 (10,000건 일괄 삽입)
        m_store = Gio::ListStore<LogEntry>::create();
        populate_sample_logs(10000);

        // 2) 필터 모델 구성
        m_filter = Gtk::CustomFilter::create(
            sigc::mem_fun(*this, &LogViewerWindow::matches_filter));
        m_filter_model = Gtk::FilterListModel::create(m_store, m_filter);

        // 3) ColumnView 및 열 생성
        auto* view = Gtk::make_managed<Gtk::ColumnView>();
        view->set_show_row_separators(true);
        view->set_show_column_separators(true);
        view->set_reorderable(true);

        append_text_column(*view, "시각", 160, false,
                           [](const LogEntry& e) { return e.timestamp(); });
        append_level_column(*view);
        append_text_column(*view, "모듈", 120, false,
                           [](const LogEntry& e) { return e.module(); });
        append_text_column(*view, "메시지", -1, true,
                           [](const LogEntry& e) { return e.message(); });

        // 4) SortListModel + SingleSelection 체이닝
        m_sort_model = Gtk::SortListModel::create(m_filter_model, view->get_sorter());
        m_selection = Gtk::SingleSelection::create(m_sort_model);
        view->set_model(m_selection);

        auto scrolled = Gtk::make_managed<Gtk::ScrolledWindow>();
        scrolled->set_vexpand(true);
        scrolled->set_child(*view);
        root->append(*scrolled);

        // 하단 상태 표시줄
        m_status.set_xalign(0.0f);
        m_status.add_css_class("dim-label");
        root->append(m_status);
        update_status();

        // 시그널 연결
        m_search.signal_search_changed().connect([this]() {
            m_query = m_search.get_text().lowercase();
            m_filter->changed(Gtk::Filter::Change::DIFFERENT);
            update_status();
        });

        m_level_dropdown.property_selected().signal_changed().connect([this]() {
            m_filter->changed(Gtk::Filter::Change::DIFFERENT);
            update_status();
        });

        m_selection->signal_selection_changed().connect([this](guint, guint) {
            update_status();
        });
    }

private:
    void populate_sample_logs(int count) {
        static const char* kLevels[] = {"INFO", "INFO", "INFO", "WARN", "ERROR"};
        static const char* kModules[] = {"network", "storage", "ui", "auth", "worker"};

        std::vector<Glib::RefPtr<LogEntry>> batch;
        batch.reserve(static_cast<size_t>(count));

        for (int i = 0; i < count; ++i) {
            const int sec = i % 60;
            const int min = (i / 60) % 60;
            const int hour = (i / 3600) % 24;
            Glib::ustring ts = std::format("2026-12-22 {:02d}:{:02d}:{:02d}",
                                           hour, min, sec);
            Glib::ustring lvl = kLevels[i % 5];
            Glib::ustring mod = kModules[(i * 3) % 5];
            Glib::ustring msg = std::format("이벤트 처리 완료 (seq={}, status=ok)", i + 1);
            batch.push_back(LogEntry::create(i + 1, std::move(ts),
                                             std::move(lvl), std::move(mod),
                                             std::move(msg)));
        }

        // append()를 10,000번 호출하는 대신 splice()로 한 번에 삽입해 시그널 오버헤드 최소화
        m_store->splice(0, 0, batch);
    }

    bool matches_filter(const Glib::RefPtr<Glib::ObjectBase>& obj) {
        auto entry = std::dynamic_pointer_cast<LogEntry>(obj);
        if (!entry) return false;

        const guint selected = m_level_dropdown.get_selected();
        if (selected > 0) {
            static const char* kWanted[] = {"ALL", "INFO", "WARN", "ERROR"};
            if (entry->level() != kWanted[selected]) {
                return false;
            }
        }

        if (!m_query.empty()) {
            const bool hit_mod = entry->module().lowercase().find(m_query) != Glib::ustring::npos;
            const bool hit_msg = entry->message().lowercase().find(m_query) != Glib::ustring::npos;
            if (!hit_mod && !hit_msg) return false;
        }
        return true;
    }

    template <typename Getter>
    void append_text_column(Gtk::ColumnView& view, const Glib::ustring& title,
                            int fixed_width, bool expand, Getter getter) {
        auto factory = Gtk::SignalListItemFactory::create();
        factory->signal_setup().connect([](const Glib::RefPtr<Gtk::ListItem>& item) {
            auto* label = Gtk::make_managed<Gtk::Label>();
            label->set_xalign(0.0f);
            label->set_ellipsize(Pango::EllipsizeMode::END);
            label->set_margin_start(6);
            label->set_margin_end(6);
            item->set_child(*label);
        });
        factory->signal_bind().connect([getter](const Glib::RefPtr<Gtk::ListItem>& item) {
            auto entry = std::dynamic_pointer_cast<LogEntry>(item->get_item());
            auto* label = dynamic_cast<Gtk::Label*>(item->get_child());
            if (entry && label) {
                label->set_text(getter(*entry));
            }
        });

        auto col = Gtk::ColumnViewColumn::create(title, factory);
        col->set_resizable(true);
        col->set_expand(expand);
        if (fixed_width > 0) {
            col->set_fixed_width(fixed_width);
        }
        col->set_sorter(make_sorter<LogEntry>(getter));
        view.append_column(col);
    }

    void append_level_column(Gtk::ColumnView& view) {
        auto factory = Gtk::SignalListItemFactory::create();
        factory->signal_setup().connect([](const Glib::RefPtr<Gtk::ListItem>& item) {
            auto* label = Gtk::make_managed<Gtk::Label>();
            label->set_xalign(0.5f);
            label->add_css_class("caption");
            item->set_child(*label);
        });
        factory->signal_bind().connect([](const Glib::RefPtr<Gtk::ListItem>& item) {
            auto entry = std::dynamic_pointer_cast<LogEntry>(item->get_item());
            auto* label = dynamic_cast<Gtk::Label*>(item->get_child());
            if (!entry || !label) return;

            label->set_text(entry->level());
            // 재사용 위젯이므로 이전 CSS 클래스를 반드시 초기화
            label->remove_css_class("error");
            label->remove_css_class("warning");
            label->remove_css_class("dim-label");

            if (entry->level() == "ERROR") {
                label->add_css_class("error");
            } else if (entry->level() == "WARN") {
                label->add_css_class("warning");
            } else {
                label->add_css_class("dim-label");
            }
        });

        auto col = Gtk::ColumnViewColumn::create("레벨", factory);
        col->set_fixed_width(80);
        col->set_sorter(make_sorter<LogEntry>(
            [](const LogEntry& e) { return e.level(); }));
        view.append_column(col);
    }

    void update_status() {
        const auto total = m_store->get_n_items();
        const auto shown = m_filter_model->get_n_items();
        auto selected = std::dynamic_pointer_cast<LogEntry>(
            m_selection->get_selected_item());

        if (selected) {
            m_status.set_text(std::format(
                "표시: {} / {}건 | 선택 ID: {}",
                shown, total, selected->id()));
        } else {
            m_status.set_text(std::format("표시: {} / {}건", shown, total));
        }
    }

    Gtk::SearchEntry m_search;
    Gtk::DropDown m_level_dropdown;
    Glib::RefPtr<Gio::ListStore<LogEntry>> m_store;
    Glib::RefPtr<Gtk::CustomFilter> m_filter;
    Glib::RefPtr<Gtk::FilterListModel> m_filter_model;
    Glib::RefPtr<Gtk::SortListModel> m_sort_model;
    Glib::RefPtr<Gtk::SingleSelection> m_selection;
    Gtk::Label m_status;
    Glib::ustring m_query;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.logviewer");
    return app->make_window_and_run<LogViewerWindow>(argc, argv);
}
```

이 예제는 18장에서 만들 실전 프로젝트(시스템 로그 뷰어)의 핵심 뼈대이기도 합니다.

## 12.4 대량 행 가상화 성능 최적화 팁

수만~수십만 행을 다룰 때 `Gtk::ColumnView`가 끊김 없이 동작하도록 하려면 다음 네 가지 원칙을 지켜야 합니다.

1. **`splice()`로 일괄 삽입**: `append()`를 루프 안에서 10,000번 호출하면 `signal_items_changed()`와 필터/정렬 재평가가 10,000번 발생합니다. `std::vector`에 모은 뒤 `m_store->splice(pos, 0, batch)`를 한 번 호출하세요.
2. **열 너비 고정과 말줄임(`ellipsize`)**: 모든 셀에 `set_ellipsize(Pango::EllipsizeMode::END)`와 `set_fixed_width()`를 적절히 지정하면 GTK가 전체 텍스트의 폭을 계산하느라 레이아웃이 느려지는 일을 막을 수 있습니다.
3. **비교 함수 내부의 불필요한 할당 제거**: `CustomSorter`의 비교 함수는 `O(N log N)`번 호출됩니다. 콜백 안에서 문자열을 복사하거나 `lowercase()`로 새 문자열을 계속 만들지 말고, `const&` 참조나 사전 계산된 정렬 키(예: 정수 타임스탬프·레벨 enum)를 비교하세요.
4. **재사용 셀의 상태 초기화**: `append_level_column()`에서 보듯, `bind`에서 조건부 CSS 클래스를 추가하기 전에 이전 상태를 모두 `remove_css_class()`로 초기화해야 스크롤 후에도 색상이 뒤섞이지 않습니다.

## 12.5 `Gtk::ColumnView`에서 자주 쓰는 편의 옵션

| 메서드 | 설명 |
| --- | --- |
| `set_show_row_separators(true)` | 행 사이에 얇은 가로 구분선을 표시합니다. |
| `set_show_column_separators(true)` | 열 사이에 얇은 세로 구분선을 표시합니다. |
| `set_reorderable(true)` | 사용자가 열 헤더를 드래그해 순서를 바꿀 수 있게 합니다. |
| `sort_by_column(col, Gtk::SortType::DESCENDING)` | 코드에서 초기 정렬 열과 방향을 지정합니다. |
| `set_single_click_activate(true)` | 단일 클릭만으로 `signal_activate()`를 발생시킵니다. |

또한 정렬 시 열을 여러 개 조합하고 싶을 때는 `Gtk::ColumnView::get_sorter()`가 이미 `Gtk::MultiSorter` 기반으로 동작하므로, 사용자가 `Ctrl` 키를 누른 채 다른 열 헤더를 클릭하면 **다중 열 정렬**도 별도 코드 없이 자동으로 지원됩니다.

## 요약

- `Gtk::ColumnView`는 `Gio::ListModel`, `Gtk::SignalListItemFactory`, `Gtk::SelectionModel`을 그대로 사용해 여러 열을 가진 테이블형 데이터를 고성능으로 표시합니다.
- 필터와 정렬을 함께 쓸 때는 `ListStore → FilterListModel → SortListModel → SingleSelection → ColumnView` 순서로 감싸야 성능이 좋습니다.
- `Gtk::SortListModel`에 `view->get_sorter()`를 연결하면 열 헤더 클릭 정렬과 다중 열 정렬이 자동으로 작동합니다.
- 대량 데이터를 넣을 때는 `splice()` 일괄 삽입을 사용하고, 셀 레이블에는 `ellipsize`와 상태 초기화를 적용하며, 정렬 비교 함수에서는 불필요한 메모리 할당을 피합니다.

## 연습문제

1. 12.3절의 `LogEntry`에 `int severity` 필드(`INFO=0`, `WARN=1`, `ERROR=2`)를 추가하고, `"레벨"` 열을 알파벳순이 아닌 심각도 순으로 정렬하도록 수정해 보세요.
2. `"시각"` 열을 `Gtk::SortType::DESCENDING`으로 초기 정렬해 앱을 켜자마자 최신 로그가 맨 위에 오도록 `sort_by_column()`을 호출해 보세요.
3. 행을 더블클릭(`signal_activate`)하면 해당 로그의 전체 내용을 `Gtk::AlertDialog`로 보여 주는 기능을 추가해 보세요.
4. `populate_sample_logs()`에 `100,000`건을 넣어 스크롤과 검색 반응 속도를 체감해 보고, `append()` 루프와 `splice()` 일괄 삽입의 소요 시간을 `std::chrono::steady_clock`으로 비교해 보세요.
5. `Gtk::SingleSelection` 대신 `Gtk::MultiSelection`을 적용해 `Shift`/`Ctrl` 클릭으로 여러 행을 선택하고, 상태 표시줄에 선택된 행 개수를 출력해 보세요.

---

📖 [◀ 이전: 11장. Gio::ListStore와 Gtk::ListView](ch11-GioListStore와GtkListView.md) | [목차](00-목차.md) | [다음: 13장. Cairo/DrawingArea 커스텀 드로잉 ▶](ch13-Cairo와DrawingArea커스텀드로잉.md)
