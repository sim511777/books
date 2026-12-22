# 9장. GTK 4 이벤트 컨트롤러 모델

📖 [◀ 이전: 8장. CSS 스타일링과 테마 시스템](ch08-CSS스타일링과테마시스템.md) | [목차](00-목차.md) | [다음: 10장. 대화상자와 파일 선택기 ▶](ch10-대화상자와파일선택기.md)

---

GTK 3까지는 키보드나 마우스 입력을 처리하기 위해 `signal_key_press_event()`나 `signal_button_press_event()`처럼 위젯 자체에 내장된 이벤트 시그널에 콜백을 연결하거나 가상 함수를 재정의했습니다. 하지만 GTK 4에서는 이러한 방식이 전면 폐지되고, **이벤트 컨트롤러(Event Controller)**라는 독립 객체 모델로 완전히 재설계되었습니다.

이 장에서는 GTK 4 이벤트 전파의 핵심 원리인 캡처·타깃·버블 단계를 이해하고, `Gtk::EventControllerKey`, `Gtk::GestureClick`, `Gtk::EventControllerMotion`, `Gtk::DropTarget`을 `gtkmm-4.0`과 C++20으로 실전 활용하는 방법을 살펴봅니다.

## 9.1 왜 이벤트 컨트롤러 모델로 바뀌었을까

기존 GTK 3의 이벤트 시그널 모델은 입력 장치가 단순하던 시절에 설계되어 다음과 같은 한계가 있었습니다.

- **터치·멀티터치·제스처 대응의 어려움**: 클릭, 길게 누르기, 스와이프, 핀치 줌을 모두 저수준 `button_press`/`motion_notify` 좌표 계산으로 직접 구현해야 했습니다.
- **책임의 과도한 집중**: 위젯 클래스를 상속해 가상 함수를 재정의하지 않으면 세부 입력을 가로채기 어려워 상속 트리가 불필요하게 깊어졌습니다.
- **전파 단계 제어의 복잡성**: 부모 위젯이 자식의 이벤트를 먼저 가로채야 하는지, 자식이 처리한 뒤 받아야 하는지를 일관된 규칙으로 다루기 까다로웠습니다.

GTK 4에서는 입력 처리를 **조합(Composition)** 패턴으로 분리했습니다. 어떤 위젯에든 필요한 `Gtk::EventController` 파생 객체를 `add_controller()`로 붙이면 됩니다.

| 구분 | GTK 3 (레거시) | GTK 4 (`gtkmm-4.0`) |
| --- | --- | --- |
| 키보드 입력 | `signal_key_press_event()` | `Gtk::EventControllerKey` |
| 마우스 클릭/탭 | `signal_button_press_event()` | `Gtk::GestureClick` |
| 마우스 이동/호버 | `signal_motion_notify_event()` | `Gtk::EventControllerMotion` |
| 스크롤 휠 | `signal_scroll_event()` | `Gtk::EventControllerScroll` |
| 포커스 진입/이탈 | `signal_focus_in_event()` | `Gtk::EventControllerFocus` |
| 드래그 앤 드롭(수신) | `drag_dest_set()` | `Gtk::DropTarget` |
| 드래그 앤 드롭(송신) | `drag_source_set()` | `Gtk::DragSource` |

> **참고**: `Gtk::EventController`는 `GObject` 기반이므로 반드시 `create()` 팩토리 메서드로 `Glib::RefPtr<T>`를 생성해 `widget.add_controller(controller)`로 위젯에 소유권을 넘깁니다. 위젯이 파괴되면 연결된 컨트롤러도 함께 정리됩니다.

## 9.2 이벤트 전파 단계(Propagation Phase)

GTK 4에서 이벤트가 발생하면 위젯 트리를 따라 세 단계로 전파됩니다. `controller->set_propagation_phase()`로 컨트롤러가 어느 단계에서 동작할지 지정할 수 있습니다.

1. **캡처(Capture) 단계 (`Gtk::PropagationPhase::CAPTURE`)**: 최상위 창(`Gtk::Window`)에서 시작해 실제 이벤트가 일어난 타깃 위젯 방향으로 내려가며 이벤트를 전달합니다. 부모가 자식의 입력을 먼저 가로채야 할 때 사용합니다.
2. **타깃(Target) 단계 (`Gtk::PropagationPhase::TARGET`)**: 실제 입력이 발생한 대상 위젯의 컨트롤러에만 전달됩니다.
3. **버블(Bubble) 단계 (`Gtk::PropagationPhase::BUBBLE`)**: 기본값입니다. 타깃 위젯에서 시작해 최상위 창 방향으로 거슬러 올라가며 이벤트를 전달합니다.

```cpp
#include <gtkmm.h>

// 캡처 단계에서 자식의 클릭보다 먼저 로그를 남기는 컨트롤러 설정 예시
void attach_capture_logger(Gtk::Widget& container) {
    auto click = Gtk::GestureClick::create();
    click->set_propagation_phase(Gtk::PropagationPhase::CAPTURE);
    click->signal_pressed().connect([](int n_press, double x, double y) {
        g_print("[CAPTURE] 클릭 %d회 (%.1f, %.1f)\n", n_press, x, y);
    });
    container.add_controller(click);
}
```

> **주의**: 컨트롤러 시그널 핸들러가 `bool`을 반환하는 경우(예: `signal_key_pressed()`), `true`를 반환하면 "이 이벤트를 소비했으므로 더 이상 상위/하위로 전파하지 않는다"는 뜻이고, `false`를 반환하면 계속 전파합니다.

또한 키보드 입력이나 포커스를 받지 못하는 일반 위젯(`Gtk::Box`, `Gtk::DrawingArea` 등)은 `set_focusable(true)`를 호출해야 `EventControllerKey`가 정상적으로 이벤트를 수신합니다.

## 9.3 키보드 입력: Gtk::EventControllerKey

`Gtk::EventControllerKey`는 키 누름(`signal_key_pressed`), 키 뗌(`signal_key_released`), 보조키 상태 변경(`signal_modifiers`)을 처리합니다. 단순 단축키라면 7장에서 다룬 `Gtk::ShortcutController`와 `Gio::Action`을 우선 사용하는 것이 좋지만, 게임 조작·커스텀 에디터·캔버스 이동처럼 세밀한 키 상태가 필요할 때는 `EventControllerKey`를 직접 사용합니다.

콜백 시그니처는 다음과 같습니다.

```cpp
bool on_key_pressed(guint keyval, guint keycode, Gdk::ModifierType state);
```

- `keyval`: 레이아웃이 반영된 논리적 키 값 (`GDK_KEY_Escape`, `GDK_KEY_Return`, `GDK_KEY_a` 등)
- `keycode`: 하드웨어 물리 스캔 코드 (플랫폼/키보드에 따라 다름)
- `state`: `Shift`, `Ctrl`, `Alt` 등 보조키 비트 플래그

`state`를 검사할 때는 `Gdk::ModifierType::SHIFT_MASK`처럼 직접 비트 연산을 수행하기보다, `CapsLock`이나 `NumLock` 같은 무관한 비트를 걸러내도록 비트 마스크를 적용해 비교하는 것이 안전합니다.

```cpp
#include <gtkmm.h>
#include <format>
#include <string>

class KeyDemoWindow : public Gtk::Window {
public:
    KeyDemoWindow() {
        set_title("EventControllerKey 예제");
        set_default_size(460, 260);

        auto box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 12);
        box->set_margin(16);
        box->set_valign(Gtk::Align::CENTER);
        set_child(*box);

        m_label.set_text("아무 키나 눌러 보세요 (Ctrl+R: 초기화, Esc: 종료)");
        m_label.set_wrap(true);
        box->append(m_label);

        m_detail.add_css_class("dim-label");
        box->append(m_detail);

        // 창 레벨 캡처 단계에서 키 입력을 감지하면 내부 위젯 상태와 무관하게 받을 수 있음
        auto key_ctrl = Gtk::EventControllerKey::create();
        key_ctrl->set_propagation_phase(Gtk::PropagationPhase::CAPTURE);
        key_ctrl->signal_key_pressed().connect(
            sigc::mem_fun(*this, &KeyDemoWindow::on_key_pressed), false);
        add_controller(key_ctrl);
    }

private:
    bool on_key_pressed(guint keyval, guint keycode, Gdk::ModifierType state) {
        using Mod = Gdk::ModifierType;
        const bool ctrl = (state & Mod::CONTROL_MASK) == Mod::CONTROL_MASK;
        const bool shift = (state & Mod::SHIFT_MASK) == Mod::SHIFT_MASK;
        const bool alt = (state & Mod::ALT_MASK) == Mod::ALT_MASK;

        if (keyval == GDK_KEY_Escape) {
            close();
            return true;
        }

        if (ctrl && (keyval == GDK_KEY_r || keyval == GDK_KEY_R)) {
            m_label.set_text("초기화되었습니다.");
            m_detail.set_text("");
            return true;
        }

        const char* name = gdk_keyval_name(keyval);
        m_label.set_text(std::format("눌린 키: {}", name ? name : "unknown"));
        m_detail.set_text(std::format(
            "keyval=0x{:04x}, keycode={}, Ctrl={}, Shift={}, Alt={}",
            keyval, keycode, ctrl, shift, alt));
        return false;
    }

    Gtk::Label m_label;
    Gtk::Label m_detail;
};
```

> **참고**: `gtkmm-4.0`에서 `signal_key_pressed().connect(slot, false)`의 두 번째 인자 `after`를 `false`로 두면 기본 핸들러보다 먼저 실행됩니다. `EventControllerKey`처럼 반환값(`bool`)으로 이벤트 전파를 중단하고 싶을 때는 보통 `after = false`를 지정합니다.

## 9.4 마우스 클릭과 더블클릭: Gtk::GestureClick

`Gtk::GestureClick`은 단일 클릭, 더블클릭, 트리플클릭, 그리고 왼쪽/가운데/오른쪽 버튼 클릭을 모두 통합해 다룹니다.

주요 설정과 시그널은 다음과 같습니다.

- `set_button(guint button)`: `1`(왼쪽), `2`(가운데), `3`(오른쪽), 또는 `0`(모든 버튼).
- `signal_pressed(int n_press, double x, double y)`: 버튼을 누르는 순간 발생. `n_press`가 `1`이면 단일, `2`면 더블클릭, `3`이면 트리플클릭입니다.
- `signal_released(int n_press, double x, double y)`: 버튼을 떼는 순간 발생.

```cpp
#include <gtkmm.h>
#include <format>

void setup_click_gestures(Gtk::Widget& target, Gtk::Label& status) {
    // 1) 왼쪽 버튼: 단일/더블/트리플 클릭 구분
    auto left_click = Gtk::GestureClick::create();
    left_click->set_button(GDK_BUTTON_PRIMARY);
    left_click->signal_pressed().connect(
        [&status](int n_press, double x, double y) {
            const char* kind = (n_press == 1) ? "단일 클릭"
                             : (n_press == 2) ? "더블 클릭"
                             : "연속 클릭";
            status.set_text(std::format("왼쪽 {} ({:.0f}, {:.0f})", kind, x, y));
        });
    target.add_controller(left_click);

    // 2) 오른쪽 버튼: 컨텍스트 메뉴 트리거 등에 활용
    auto right_click = Gtk::GestureClick::create();
    right_click->set_button(GDK_BUTTON_SECONDARY);
    right_click->signal_pressed().connect(
        [&status](int /*n_press*/, double x, double y) {
            status.set_text(std::format("오른쪽 클릭 ({:.0f}, {:.0f}) — 팝오버 표시 위치", x, y));
        });
    target.add_controller(right_click);
}
```

> **팁**: `Gtk::PopoverMenu`를 오른쪽 클릭 위치에 띄우고 싶다면 `popover.set_pointing_to(Gdk::Rectangle(static_cast<int>(x), static_cast<int>(y), 1, 1))` 호출 후 `popover.popup()`을 실행하면 됩니다.

## 9.5 포인터 이동과 호버 상태: Gtk::EventControllerMotion

마우스 커서가 위젯 영역에 들어오고(`signal_enter`), 움직이고(`signal_motion`), 빠져나가는(`signal_leave`) 순간은 `Gtk::EventControllerMotion`으로 감지합니다. 캔버스의 실시간 좌표 표시, 호버 미리보기, 커스텀 버튼 하이라이트 등에 자주 쓰입니다.

```cpp
#include <gtkmm.h>
#include <format>

void attach_motion_tracker(Gtk::Widget& area, Gtk::Label& coord_label) {
    auto motion = Gtk::EventControllerMotion::create();

    motion->signal_enter().connect([&area, &coord_label](double x, double y) {
        area.add_css_class("hovered");
        coord_label.set_text(std::format("진입: ({:.0f}, {:.0f})", x, y));
    });

    motion->signal_motion().connect([&coord_label](double x, double y) {
        coord_label.set_text(std::format("이동: ({:.0f}, {:.0f})", x, y));
    });

    motion->signal_leave().connect([&area, &coord_label]() {
        area.remove_css_class("hovered");
        coord_label.set_text("포인터가 영역 밖으로 나갔습니다.");
    });

    area.add_controller(motion);
}
```

`signal_motion`의 좌표 `(x, y)`는 항상 **컨트롤러가 부착된 위젯의 좌상단을 `(0, 0)`으로 하는 로컬 좌표**입니다. 위젯이 창 내부에서 이동하거나 크기가 바뀌어도 별도로 창 오프셋을 빼 줄 필요가 없습니다.

## 9.6 드래그 앤 드롭 수신: Gtk::DropTarget

파일 탐색기에서 파일을 끌어다 놓거나, 앱 내부에서 텍스트·객체를 옮기는 기능은 `Gtk::DropTarget`으로 간결하게 구현할 수 있습니다. `GType`을 지정해 원하는 타입만 수용하도록 선언하면, GTK가 호환되지 않는 드래그 데이터는 자동으로 거부해 줍니다.

가장 자주 쓰이는 타입은 다음 두 가지입니다.

- `G_TYPE_STRING`: 일반 텍스트 드롭
- `GDK_TYPE_FILE_LIST`: 파일 탐색기에서 끌어온 여러 파일 목록(`Gdk::FileList` / `Gio::File` 벡터)

아래 예제는 텍스트와 파일 목록을 모두 받아들여 화면에 표시하는 완전한 실행 예제입니다.

```cpp
#include <gtkmm.h>
#include <format>
#include <string>

class DropWindow : public Gtk::Window {
public:
    DropWindow() {
        set_title("DropTarget 예제");
        set_default_size(520, 320);

        auto root = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 12);
        root->set_margin(20);
        set_child(*root);

        m_drop_zone.set_text("여기에 파일이나 텍스트를 끌어다 놓으세요");
        m_drop_zone.set_expand(true);
        m_drop_zone.set_valign(Gtk::Align::FILL);
        m_drop_zone.set_halign(Gtk::Align::FILL);
        m_drop_zone.add_css_class("card");
        root->append(m_drop_zone);

        m_log.set_wrap(true);
        m_log.set_xalign(0.0f);
        root->append(m_log);

        // 파일 목록 수신용 DropTarget (복사 동작만 허용)
        auto file_target = Gtk::DropTarget::create(
            GDK_TYPE_FILE_LIST, Gdk::DragAction::COPY);
        file_target->signal_enter().connect(
            [this](double /*x*/, double /*y*/) -> Gdk::DragAction {
                m_drop_zone.add_css_class("suggested-action");
                return Gdk::DragAction::COPY;
            });
        file_target->signal_leave().connect([this]() {
            m_drop_zone.remove_css_class("suggested-action");
        });
        file_target->signal_drop().connect(
            sigc::mem_fun(*this, &DropWindow::on_file_drop), false);
        m_drop_zone.add_controller(file_target);

        // 텍스트 수신용 DropTarget
        auto text_target = Gtk::DropTarget::create(
            G_TYPE_STRING, Gdk::DragAction::COPY);
        text_target->signal_drop().connect(
            [this](const Glib::ValueBase& value, double /*x*/, double /*y*/) -> bool {
                if (G_VALUE_HOLDS_STRING(value.gobj())) {
                    const char* text = g_value_get_string(value.gobj());
                    m_log.set_text(std::format("텍스트 수신: {}", text ? text : ""));
                    return true;
                }
                return false;
            }, false);
        m_drop_zone.add_controller(text_target);
    }

private:
    bool on_file_drop(const Glib::ValueBase& value, double /*x*/, double /*y*/) {
        m_drop_zone.remove_css_class("suggested-action");

        if (!G_VALUE_HOLDS(value.gobj(), GDK_TYPE_FILE_LIST)) {
            return false;
        }

        auto* file_list = static_cast<GdkFileList*>(g_value_get_boxed(value.gobj()));
        GSList* files = gdk_file_list_get_files(file_list);

        std::string result = "수신한 파일:\n";
        int count = 0;
        for (GSList* node = files; node != nullptr; node = node->next) {
            auto* gfile = G_FILE(node->data);
            g_autofree char* path = g_file_get_path(gfile);
            g_autofree char* uri = g_file_get_uri(gfile);
            result += std::format("- {}\n", path ? path : (uri ? uri : "(알 수 없음)"));
            ++count;
        }
        g_slist_free(files);

        m_log.set_text(result);
        return count > 0;
    }

    Gtk::Label m_drop_zone;
    Gtk::Label m_log;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.dropdemo");
    return app->make_window_and_run<DropWindow>(argc, argv);
}
```

위 코드에서 `gdk_file_list_get_files()`가 반환하는 `GSList` 컨테이너 자체는 `g_slist_free()`로 해제해야 하지만, 리스트 내부의 각 `GFile*`는 `GdkFileList`가 소유하고 있으므로 개별 `g_object_unref()`를 호출하지 않습니다. `g_autofree`는 GLib/GTK C 헬퍼에서 반환된 문자열(`char*`)을 스코프 종료 시 안전하게 `g_free()`해 줍니다.

> **참고**: `Glib::Value<Glib::ustring>`으로 래핑해 꺼낼 수도 있습니다. C API를 직접 섞어 쓸 때는 반드시 소유권 규칙(`transfer none` vs `transfer full`)을 확인하는 습관이 중요합니다.

## 9.7 여러 컨트롤러를 함께 사용할 때의 주의점

실제 위젯에는 클릭·모션·드롭·키보드 컨트롤러가 동시에 부착되는 경우가 많습니다. 다음 원칙을 기억해 두면 미묘한 버그를 피할 수 있습니다.

1. **드롭 하이라이트 정리**: `signal_enter()`에서 CSS 클래스를 추가했다면, `signal_leave()`뿐 아니라 `signal_drop()`에서도 반드시 제거하세요. 드롭 성공 직후 일부 환경에서는 `signal_leave()`가 기대와 다른 타이밍에 호출될 수 있습니다.
2. **캡처와 버블의 의도적 구분**: 자식 위젯(`Gtk::Entry`, `Gtk::Button`)의 기본 입력을 막지 않으면서 로깅이나 글로벌 단축키만 처리하려면 `CAPTURE`에서 `false`를 반환하세요.
3. **수명 주기 관리**: 람다 내부에서 위젯 포인터나 `this`를 캡처할 때, 해당 위젯이 부모 창보다 먼저 소멸될 가능성이 있다면 `sigc::track_obj`를 활용하거나 창 멤버 위젯의 참조만 캡처해 안전성을 확보합니다.
4. **고수준 액션 우선**: 단순 키보드 단축키는 `EventControllerKey` 대신 7장의 `ShortcutController`와 `Gio::Action`으로 연결하면 메뉴와 단축키 표시가 자동으로 동기화됩니다.

## 요약

- GTK 4는 기존 위젯 내장 이벤트 시그널(`signal_key_press_event` 등)을 폐지하고, 위젯에 조합해 붙이는 **이벤트 컨트롤러(`Gtk::EventController`)** 모델로 전환되었습니다.
- 이벤트는 **CAPTURE → TARGET → BUBBLE** 순서로 전파되며, `set_propagation_phase()`로 수신 단계를 제어합니다.
- 키보드 입력은 `Gtk::EventControllerKey`, 클릭과 더블클릭·우클릭은 `Gtk::GestureClick`, 포인터 이동과 호버는 `Gtk::EventControllerMotion`으로 처리합니다.
- 드래그 앤 드롭 수신은 `Gtk::DropTarget`에 허용할 `GType`(`G_TYPE_STRING`, `GDK_TYPE_FILE_LIST` 등)과 `Gdk::DragAction`을 지정해 간결하게 구현합니다.
- 컨트롤러가 `true`를 반환하면 이벤트가 소비되어 더 이상 전파되지 않으며, `false`를 반환하면 다음 단계로 계속 전달됩니다.

## 연습문제

1. `Gtk::EventControllerKey`를 사용해 방향키(`Up`, `Down`, `Left`, `Right`)를 누를 때마다 화면의 `Gtk::Label`에 표시된 `(x, y)` 좌표가 10씩 이동하는 간단한 창을 작성해 보세요.
2. `Gtk::GestureClick`을 이용해 어떤 박스 위젯을 왼쪽 더블클릭하면 배경색 CSS 클래스가 토글되고, 오른쪽 클릭하면 클릭 좌표에 `Gtk::PopoverMenu`가 열리는 예제를 구현해 보세요.
3. `Gtk::EventControllerMotion`의 `signal_enter`, `signal_motion`, `signal_leave`를 활용해 마우스가 위젯 위에 올라가 있을 때만 현재 좌표를 `Gtk::Label`에 굵게 표시하고, 벗어나면 `"대기 중"`으로 되돌리는 코드를 작성해 보세요.
4. 9.6절의 `DropWindow`를 확장해, `.txt` 또는 `.md` 확장자 파일이 드롭되었을 때만 수락하고 그 외 확장자는 `false`를 반환하도록 수정해 보세요.
5. 부모 `Gtk::Box`에 `CAPTURE` 단계의 `GestureClick`을, 내부 `Gtk::Button`에 `BUBBLE` 단계의 `GestureClick`을 연결해 출력 순서를 확인하고, 부모가 `set_state(Gtk::EventSequenceState::CLAIMED)`를 호출했을 때 어떤 일이 일어나는지 실험해 보세요.

---

📖 [◀ 이전: 8장. CSS 스타일링과 테마 시스템](ch08-CSS스타일링과테마시스템.md) | [목차](00-목차.md) | [다음: 10장. 대화상자와 파일 선택기 ▶](ch10-대화상자와파일선택기.md)
