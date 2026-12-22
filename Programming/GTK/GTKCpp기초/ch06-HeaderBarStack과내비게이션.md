# 6장. HeaderBar, Stack과 내비게이션

📖 [◀ 이전: 5장. 레이아웃 컨테이너와 크기 배분](ch05-레이아웃컨테이너와크기배분.md) | [목차](00-목차.md) | [다음: 7장. 액션(Gio::Action), 메뉴와 단축키 ▶](ch07-액션메뉴와단축키.md)

---

현대의 GNOME·GTK 4 애플리케이션은 전통적인 제목 표시줄과 메뉴바·툴바를 분리해 공간을 낭비하는 대신, **클라이언트 측 장식(CSD, Client-Side Decoration)**을 활용한 `Gtk::HeaderBar`에 창 제어 버튼, 제목, 핵심 액션 버튼, 뷰 전환기를 간결하게 통합합니다. 또한 여러 화면을 전환하는 내비게이션에는 `Gtk::Stack`과 `Gtk::StackSwitcher`/`Gtk::StackSidebar`, 전통적인 탭 인터페이스에는 `Gtk::Notebook`, 접었다 펼치는 보조 영역에는 `Gtk::Revealer`, 콘텐츠 위에 플로팅 UI를 겹칠 때는 `Gtk::Overlay`를 사용합니다.

이 장에서는 이러한 내비게이션 및 구조화 위젯들을 조합하여 세련된 GTK 4 애플리케이션의 뼈대를 만드는 방법을 익힙니다.

## 1. `Gtk::HeaderBar`: 현대적인 통합 제목 표시줄

`Gtk::HeaderBar`는 창의 제목 표시줄 역할을 하면서 내부에 일반 위젯(버튼, 검색 토글, 뷰 전환기, 메뉴 버튼 등)을 배치할 수 있는 컨테이너입니다. 창에 연결할 때는 `set_child()`가 아니라 `Gtk::Window::set_titlebar()`를 호출합니다.

### 1.1 주요 메서드

| 메서드 | 설명 |
| :--- | :--- |
| `set_titlebar(header)` | `Gtk::Window`의 제목 표시줄로 `HeaderBar` 지정 |
| `pack_start(widget)` | 헤더바 왼쪽(시작 영역)에 위젯 추가 |
| `pack_end(widget)` | 헤더바 오른쪽(끝 영역)에 위젯 추가 |
| `set_title_widget(widget)` | 중앙 제목 영역을 커스텀 위젯(`StackSwitcher`, 두 줄 제목 등)으로 교체 |
| `set_show_title_buttons(bool)` | 닫기/최소화/최대화 창 제어 버튼 표시 여부 |
| `set_decoration_layout(str)` | 버튼 배치 순서 강제 지정 (예: `":minimize,maximize,close"`) |

> **참고**: `gtkmm-4.0`에서 `Gtk::HeaderBar`에는 GTK 3의 `set_title()`/`set_subtitle()` 메서드가 없습니다. 기본 상태에서는 연결된 `Gtk::Window`의 `set_title()` 문자열을 자동으로 표시하며, 제목과 부제목을 함께 보여주고 싶다면 수직 `Gtk::Box`에 두 개의 `Gtk::Label`을 담아 `set_title_widget()`으로 설정하면 됩니다.

### 1.2 두 줄 제목과 아이콘 버튼 예제

```cpp
#include <gtkmm.h>

class HeaderBarWindow : public Gtk::Window {
public:
    HeaderBarWindow() {
        set_default_size(640, 420);

        // 커스텀 제목/부제목 위젯
        auto* title_box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 0);
        auto* title_lbl = Gtk::make_managed<Gtk::Label>("프로젝트 노트");
        title_lbl->add_css_class("title");
        auto* sub_lbl = Gtk::make_managed<Gtk::Label>("저장되지 않은 변경사항");
        sub_lbl->add_css_class("subtitle");
        title_box->append(*title_lbl);
        title_box->append(*sub_lbl);

        header_.set_title_widget(*title_box);
        header_.set_show_title_buttons(true);

        // 왼쪽: 새 문서 버튼
        auto* new_btn = Gtk::make_managed<Gtk::Button>();
        new_btn->set_icon_name("document-new-symbolic");
        new_btn->set_tooltip_text("새 문서 만들기");
        header_.pack_start(*new_btn);

        // 오른쪽: 저장 버튼 + 메뉴 버튼
        auto* save_btn = Gtk::make_managed<Gtk::Button>("저장");
        save_btn->add_css_class("suggested-action");

        auto* menu_btn = Gtk::make_managed<Gtk::MenuButton>();
        menu_btn->set_icon_name("open-menu-symbolic");
        menu_btn->set_tooltip_text("주 메뉴");

        header_.pack_end(*menu_btn); // pack_end는 오른쪽부터 안쪽으로 쌓임
        header_.pack_end(*save_btn);

        set_titlebar(header_);

        auto* body = Gtk::make_managed<Gtk::Label>("HeaderBar를 적용한 본문 영역입니다.");
        body->set_expand(true);
        set_child(*body);
    }

private:
    Gtk::HeaderBar header_;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.headerbar");
    return app->make_window_and_run<HeaderBarWindow>(argc, argv);
}
```

`pack_end()`는 오른쪽 끝에서부터 왼쪽(안쪽)으로 차례대로 배치된다는 점을 기억하세요. 위 예제처럼 `menu_btn`을 먼저 `pack_end()`하고 `save_btn`을 나중에 `pack_end()`하면 화면에는 `[저장] [≡]` 순서로 나타납니다.

## 2. `Gtk::Stack`, `Gtk::StackSwitcher`, `Gtk::StackSidebar`

`Gtk::Stack`은 여러 개의 자식 위젯(페이지)을 겹쳐 놓고 **한 번에 하나의 페이지만 표시**하는 컨테이너입니다. 전환 시 슬라이드(`SLIDE_LEFT_RIGHT`), 크로스페이드(`CROSSFADE`) 같은 부드러운 애니메이션을 기본으로 제공합니다.

### 2.1 `Gtk::Stack`의 장점

- 각 페이지에 고유한 이름(`name`)과 사용자에게 보여줄 제목(`title`)을 부여해 관리합니다.
- `Gtk::StackSwitcher`를 `HeaderBar` 중앙에 두고 `switcher.set_stack(stack)`만 호출하면 자동으로 탭 모양의 뷰 전환 버튼이 생성됩니다.
- 설정 창처럼 항목이 많은 경우에는 `Gtk::StackSidebar`를 왼쪽에 배치해 수직 목록으로 전환할 수 있습니다.
- `add(child, name, title)`는 `Glib::RefPtr<Gtk::StackPage>`를 반환하며, 이를 통해 `set_icon_name()`, `set_needs_attention()`, `set_visible()` 같은 페이지별 메타데이터를 제어할 수 있습니다.

### 2.2 실전 예제: `HeaderBar` + `StackSwitcher` + `Stack`

```cpp
#include <gtkmm.h>

class StackDemoWindow : public Gtk::Window {
public:
    StackDemoWindow() {
        set_title("Stack 내비게이션 예제");
        set_default_size(680, 440);

        // Stack 설정
        stack_.set_transition_type(Gtk::StackTransitionType::SLIDE_LEFT_RIGHT);
        stack_.set_transition_duration(250);

        // 페이지 1: 개요
        auto* overview_box = make_page("개요 화면", "시스템 상태와 최근 활동을 요약해 보여줍니다.");
        auto page1 = stack_.add(*overview_box, "overview", "개요");
        page1->set_icon_name("view-grid-symbolic");

        // 페이지 2: 로그
        auto* logs_box = make_page("로그 화면", "실시간 애플리케이션 로그가 여기에 출력됩니다.");
        auto page2 = stack_.add(*logs_box, "logs", "로그");
        page2->set_icon_name("utilities-terminal-symbolic");
        page2->set_needs_attention(true); // 알림 점(dot) 표시

        // 페이지 3: 설정
        auto* settings_box = make_page("설정 화면", "언어, 테마, 단축키를 변경할 수 있습니다.");
        auto page3 = stack_.add(*settings_box, "settings", "설정");
        page3->set_icon_name("preferences-system-symbolic");

        // HeaderBar 중앙에 StackSwitcher 배치
        switcher_.set_stack(stack_);
        header_.set_title_widget(switcher_);
        set_titlebar(header_);

        // 페이지 변경 시그널 감지
        stack_.property_visible_child_name().signal_changed().connect([this]() {
            auto current = stack_.get_visible_child_name();
            if (current == "logs") {
                if (auto page = stack_.get_page(*stack_.get_child_by_name("logs"))) {
                    page->set_needs_attention(false);
                }
            }
        });

        set_child(stack_);
    }

private:
    Gtk::Box* make_page(const Glib::ustring& heading, const Glib::ustring& desc) {
        auto* box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 10);
        box->set_valign(Gtk::Align::CENTER);
        box->set_halign(Gtk::Align::CENTER);
        box->set_margin(24);

        auto* h_lbl = Gtk::make_managed<Gtk::Label>(heading);
        h_lbl->add_css_class("title-1");
        auto* d_lbl = Gtk::make_managed<Gtk::Label>(desc);
        d_lbl->add_css_class("dim-label");

        box->append(*h_lbl);
        box->append(*d_lbl);
        return box;
    }

    Gtk::HeaderBar header_;
    Gtk::StackSwitcher switcher_;
    Gtk::Stack stack_;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.stackdemo");
    return app->make_window_and_run<StackDemoWindow>(argc, argv);
}
```

이 패턴은 오늘날 GNOME 애플리케이션에서 가장 널리 쓰이는 내비게이션 구조입니다. 만약 페이지가 5개 이상으로 늘어난다면 `StackSwitcher` 대신 `Gtk::StackSidebar`를 만들고 수평 `Gtk::Box`의 왼쪽에 둔 뒤 `sidebar.set_stack(stack_)`으로 연결하기만 하면 즉시 사이드바형 설정 창으로 바뀝니다.

## 3. `Gtk::Notebook`: 동적 탭 기반 인터페이스

`Gtk::Stack`이 **고정된 소수의 뷰**를 전환하는 데 적합하다면, 텍스트 에디터나 터미널처럼 **사용자가 탭을 동적으로 추가·닫기·드래그로 재배치**해야 하는 경우에는 `Gtk::Notebook`을 사용합니다.

| 비교 항목 | `Gtk::Stack` (+ Switcher/Sidebar) | `Gtk::Notebook` |
| :--- | :--- | :--- |
| 주 용도 | 앱의 주요 섹션, 설정 카테고리 | 여러 문서/터미널 탭 |
| 동적 추가·삭제 | 가능하지만 보통 정적 구성 | 매우 자연스러움 |
| 탭 드래그 재배치 | 미지원 | `set_tab_reorderable()` 지원 |
| 전환 애니메이션 | 지원 (Slide, Crossfade 등) | 미지원 |
| 탭 스크롤 | 미지원 | `set_scrollable(true)` 지원 |

### 3.1 닫기 버튼이 있는 동적 탭 추가 예제

```cpp
#include <gtkmm.h>

class NotebookWindow : public Gtk::Window {
public:
    NotebookWindow() {
        set_title("Gtk::Notebook 동적 탭 예제");
        set_default_size(640, 400);

        auto* add_btn = Gtk::make_managed<Gtk::Button>();
        add_btn->set_icon_name("tab-new-symbolic");
        add_btn->set_tooltip_text("새 탭 추가");
        add_btn->signal_clicked().connect([this]() { add_document_tab(); });
        header_.pack_start(*add_btn);
        set_titlebar(header_);

        notebook_.set_scrollable(true);
        set_child(notebook_);

        // 초기 탭 2개 생성
        add_document_tab();
        add_document_tab();
    }

private:
    void add_document_tab() {
        ++tab_counter_;
        auto* scroll = Gtk::make_managed<Gtk::ScrolledWindow>();
        auto* view = Gtk::make_managed<Gtk::TextView>();
        view->get_buffer()->set_text("문서 #" + std::to_string(tab_counter_) + " 내용");
        view->set_margin(12);
        scroll->set_child(*view);

        // 커스텀 탭 헤더 (레이블 + 닫기 버튼)
        auto* tab_box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::HORIZONTAL, 6);
        auto* tab_lbl = Gtk::make_managed<Gtk::Label>("문서 " + std::to_string(tab_counter_));
        auto* close_btn = Gtk::make_managed<Gtk::Button>();
        close_btn->set_icon_name("window-close-symbolic");
        close_btn->add_css_class("flat");
        close_btn->set_has_frame(false);

        tab_box->append(*tab_lbl);
        tab_box->append(*close_btn);

        int page_idx = notebook_.append_page(*scroll, *tab_box);
        notebook_.set_tab_reorderable(*scroll, true);
        notebook_.set_current_page(page_idx);

        close_btn->signal_clicked().connect([this, scroll]() {
            int idx = notebook_.page_num(*scroll);
            if (idx != -1) {
                notebook_.remove_page(idx);
            }
        });
    }

    int tab_counter_ = 0;
    Gtk::HeaderBar header_;
    Gtk::Notebook notebook_;
};
```

> **참고**: 닫기 버튼 콜백에서는 탭 생성 시점의 `page_idx`를 캡처하면 안 됩니다. 앞쪽 탭이 닫히거나 사용자가 탭 순서를 드래그로 바꾸면 인덱스가 달라지기 때문입니다. 항상 위 예제처럼 `notebook_.page_num(*scroll)`로 **현재 시점의 페이지 인덱스**를 다시 조회해 삭제해야 안전합니다.

## 4. `Gtk::Revealer`: 부드럽게 접고 펼치는 보조 영역

검색 바(`Ctrl+F`), 인라인 경고 배너, 고급 옵션 패널처럼 평소에는 숨겨 두었다가 필요할 때 슬라이드 또는 페이드 애니메이션으로 등장하는 UI에는 `Gtk::Revealer`를 사용합니다. 단순히 `set_visible(false/true)`를 호출하면 화면이 뚝 끊기며 점프하지만, `Gtk::Revealer`는 부드러운 전환을 제공합니다.

```cpp
#include <gtkmm.h>

class RevealerDemoWindow : public Gtk::Window {
public:
    RevealerDemoWindow() {
        set_title("Gtk::Revealer 검색 바 예제");
        set_default_size(520, 320);

        search_toggle_.set_icon_name("system-search-symbolic");
        search_toggle_.set_tooltip_text("검색 바 열기/닫기");
        search_toggle_.signal_toggled().connect([this]() {
            bool active = search_toggle_.get_active();
            revealer_.set_reveal_child(active);
            if (active) {
                search_entry_.grab_focus();
            }
        });
        header_.pack_end(search_toggle_);
        set_titlebar(header_);

        root_.set_orientation(Gtk::Orientation::VERTICAL);
        set_child(root_);

        // Revealer 안에 SearchBar 스타일의 Box 구성
        auto* bar_box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::HORIZONTAL, 8);
        bar_box->set_margin(8);
        search_entry_.set_hexpand(true);
        search_entry_.set_placeholder_text("본문에서 찾기...");
        auto* close_btn = Gtk::make_managed<Gtk::Button>("닫기");
        close_btn->signal_clicked().connect([this]() {
            search_toggle_.set_active(false);
        });
        bar_box->append(search_entry_);
        bar_box->append(*close_btn);

        revealer_.set_transition_type(Gtk::RevealerTransitionType::SLIDE_DOWN);
        revealer_.set_transition_duration(200);
        revealer_.set_reveal_child(false);
        revealer_.set_child(*bar_box);

        auto* content = Gtk::make_managed<Gtk::Label>("오른쪽 상단 돋보기 버튼을 눌러 보세요.");
        content->set_vexpand(true);

        root_.append(revealer_);
        root_.append(*content);
    }

private:
    Gtk::HeaderBar header_;
    Gtk::ToggleButton search_toggle_;
    Gtk::Box root_;
    Gtk::Revealer revealer_;
    Gtk::SearchEntry search_entry_;
};
```

`Revealer`는 기본적으로 `SLIDE_DOWN`, `SLIDE_UP`, `SLIDE_LEFT`, `SLIDE_RIGHT`, `CROSSFADE`, `NONE` 전환 타입을 지원합니다.

## 5. `Gtk::Overlay`: 콘텐츠 위에 위젯 겹치기

이미지 위에 반투명 확대/축소 컨트롤을 띄우거나, 목록 우측 하단에 플로팅 액션 버튼(FAB)을 놓거나, 화면 상단 중앙에 잠시 나타났다 사라지는 **인앱 알림(Toast)**을 띄울 때는 `Gtk::Overlay`를 사용합니다.

`Gtk::Overlay`는 기준이 되는 **메인 자식**(`set_child()`) 하나와, 그 위에 겹쳐지는 **오버레이 위젯**(`add_overlay()`) 여러 개를 가집니다. 각 오버레이 위젯의 위치는 5장에서 배운 `set_halign()`, `set_valign()`, `set_margin()`으로 결정합니다.

```cpp
#include <gtkmm.h>

class OverlayDemoWindow : public Gtk::Window {
public:
    OverlayDemoWindow() {
        set_title("Gtk::Overlay 예제");
        set_default_size(560, 360);

        // 메인 콘텐츠
        auto* main_box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 12);
        main_box->set_valign(Gtk::Align::CENTER);
        main_box->set_halign(Gtk::Align::CENTER);

        auto* info = Gtk::make_managed<Gtk::Label>("오른쪽 아래 버튼이나 토스트 알림을 확인하세요.");
        auto* notify_btn = Gtk::make_managed<Gtk::Button>("알림 표시");
        notify_btn->signal_clicked().connect([this]() { show_toast("작업이 저장되었습니다!"); });

        main_box->append(*info);
        main_box->append(*notify_btn);
        overlay_.set_child(*main_box);

        // 오버레이 1: 상단 중앙 Toast (Revealer와 조합)
        toast_label_.set_margin(10);
        toast_label_.add_css_class("card");
        toast_revealer_.set_child(toast_label_);
        toast_revealer_.set_transition_type(Gtk::RevealerTransitionType::SLIDE_DOWN);
        toast_revealer_.set_halign(Gtk::Align::CENTER);
        toast_revealer_.set_valign(Gtk::Align::START);
        toast_revealer_.set_margin_top(16);
        toast_revealer_.set_can_target(false); // 클릭 이벤트가 아래 콘텐츠로 통과하도록
        overlay_.add_overlay(toast_revealer_);

        // 오버레이 2: 우측 하단 플로팅 버튼
        auto* fab = Gtk::make_managed<Gtk::Button>();
        fab->set_icon_name("list-add-symbolic");
        fab->add_css_class("suggested-action");
        fab->add_css_class("circular");
        fab->set_halign(Gtk::Align::END);
        fab->set_valign(Gtk::Align::END);
        fab->set_margin(20);
        fab->signal_clicked().connect([this]() { show_toast("새 항목 추가 버튼 클릭!"); });
        overlay_.add_overlay(*fab);

        set_child(overlay_);
    }

private:
    void show_toast(const Glib::ustring& msg) {
        toast_label_.set_text(msg);
        toast_revealer_.set_reveal_child(true);

        if (toast_timer_.connected()) {
            toast_timer_.disconnect();
        }
        toast_timer_ = Glib::signal_timeout().connect_once([this]() {
            toast_revealer_.set_reveal_child(false);
        }, 2000);
    }

    Gtk::Overlay overlay_;
    Gtk::Revealer toast_revealer_;
    Gtk::Label toast_label_;
    sigc::connection toast_timer_;
};
```

여기서 `toast_revealer_.set_can_target(false)`는 매우 중요한 기법입니다. 오버레이가 화면에 떠 있을 때 마우스 클릭이 토스트에 가로막히지 않고 아래쪽 콘텐츠로 자연스럽게 통과하도록 해 줍니다.

## 6. 자주 하는 실수와 주의점

1. **`HeaderBar`에 `set_child()` 대신 `set_titlebar()`**: `HeaderBar`를 일반 `Box` 안에 넣으면 창 드래그·최대화 같은 창 관리자 통합 기능이 정상 작동하지 않을 수 있습니다. 항상 `window.set_titlebar(header)`를 사용하세요.
2. **`Stack` 페이지 전환 시 이름 오타**: `set_visible_child("setings")`처럼 존재하지 않는 이름을 넘기면 아무 일도 일어나지 않습니다. 페이지 이름은 `constexpr` 상수로 한 곳에 모아 두는 것이 좋습니다.
3. **`Notebook` 탭 닫기 시 인덱스 캡처**: 탭 순서가 바뀌면 이전 인덱스가 잘못된 탭을 닫습니다. `notebook.page_num(child)`로 매번 조회하세요.
4. **`Overlay` 크기가 커지지 않음**: `Overlay` 자체의 크기는 메인 자식(`set_child()`)이 결정합니다. 오버레이 위젯만으로는 `Overlay`가 확장되지 않으므로 메인 자식에게 적절한 크기나 확장을 부여하세요.

## 요약

- `Gtk::HeaderBar`는 `set_titlebar()`로 창에 연결하며 `pack_start()`, `pack_end()`, `set_title_widget()`으로 통합 제목 표시줄을 구성합니다.
- `Gtk::Stack`은 `StackSwitcher` 또는 `StackSidebar`와 함께 사용해 여러 뷰를 애니메이션과 함께 전환합니다.
- `Gtk::Notebook`은 동적 탭 추가·닫기·순서 변경이 필요한 문서/터미널형 인터페이스에 적합합니다.
- `Gtk::Revealer`는 검색 바나 배너 같은 보조 영역을 부드러운 전환 효과로 숨기거나 보여줍니다.
- `Gtk::Overlay`는 메인 콘텐츠 위에 토스트 알림이나 플로팅 버튼을 겹칠 때 사용합니다.

## 연습문제

1. **사이드바 설정 창**: `Gtk::StackSidebar`와 `Gtk::Stack`을 수평 `Gtk::Box`에 배치하고, `일반`, `모양`, `네트워크`, `정보` 4개 페이지를 가진 설정 창을 만들어 보세요.
2. **동적 제목 업데이트**: `Notebook` 예제에서 `signal_switch_page()`를 연결해, 현재 선택된 탭의 제목이 `HeaderBar` 제목에 자동으로 표시되도록 수정해 보세요.
3. **고급 옵션 접기/펼치기**: `Gtk::ToggleButton`("고급 옵션")과 `Gtk::Revealer`를 이용해 버튼 상태에 따라 추가 입력 폼(`Gtk::Grid`)이 `SLIDE_DOWN`으로 나타나고 사라지도록 구현해 보세요.
4. **이미지 워터마크 오버레이**: `Gtk::Overlay` 위에 `Gtk::Picture`(또는 색상 박스)를 메인 자식으로 두고, 왼쪽 하단에 반투명 파일명 배지와 오른쪽 상단에 닫기 버튼을 배치해 보세요.
5. **토스트 중복 방지 개선**: 5절의 `OverlayDemoWindow`에서 알림 버튼을 빠르게 여러 번 눌렀을 때 이전 타이머가 새 알림을 일찍 닫지 않는지 확인하고, 남은 시간을 초기화하는 로직을 검증해 보세요.

---

📖 [◀ 이전: 5장. 레이아웃 컨테이너와 크기 배분](ch05-레이아웃컨테이너와크기배분.md) | [목차](00-목차.md) | [다음: 7장. 액션(Gio::Action), 메뉴와 단축키 ▶](ch07-액션메뉴와단축키.md)
