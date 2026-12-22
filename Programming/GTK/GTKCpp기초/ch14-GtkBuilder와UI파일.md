# 14장. Gtk::Builder와 UI XML 파일

📖 [◀ 이전: 13장. Cairo/DrawingArea 커스텀 드로잉](ch13-Cairo와DrawingArea커스텀드로잉.md) | [목차](00-목차.md) | [다음: 15장. 멀티스레딩과 Glib::Dispatcher ▶](ch15-멀티스레딩과GlibDispatcher.md)

---

애플리케이션 규모가 커질수록 C++ 생성자 안에 `Gtk::Box`, `Gtk::Label`, `Gtk::Button`, `set_margin()`, `append()` 호출이 수백 줄씩 쌓이기 시작합니다. UI 계층 구조가 코드 속에 묻혀 있으면 레이아웃을 살짝 고칠 때마다 전체 소스를 다시 컴파일해야 하고, 비즈니스 로직과 화면 배치를 분리하기도 어렵습니다.

GTK 4는 선언적 XML 파일(`.ui`)로 위젯 트리를 정의하고 런타임에 `Gtk::Builder`로 읽어 들이는 표준 메커니즘을 제공합니다. 이 장에서는 GTK 4 `.ui` XML 문법, `Gtk::Builder`로 위젯과 파생 윈도우를 로드하는 방법, `GResource`로 실행 파일 안에 UI·CSS·아이콘을 번들링하는 CMake 워크플로우, 그리고 현대적인 시각적 UI 디자이너 도구인 Cambalache를 살펴봅니다.

---

## 14.1 GTK 4 `.ui` XML 기본 구조

`.ui` 파일은 `<interface>`를 루트 요소로 가지며, 그 안에 `<object class="..." id="...">` 태그로 위젯과 비시각 객체(`Gio::MenuModel`, `Gtk::Adjustment` 등)를 선언합니다.

### GTK 3에서 GTK 4로 바뀐 `.ui` 핵심 차이점

기존 Glade 시절의 GTK 3 예제와 혼동하면 `Gtk::BuilderError`가 발생하므로 주요 변경점을 먼저 확인해 두어야 합니다.

| 항목 | GTK 3 `.ui` | GTK 4 `.ui` |
| --- | --- | --- |
| 버전 선언 | `<requires lib="gtk+" version="3.24"/>` | `<requires lib="gtk" version="4.0"/>` |
| 기본 가시성 | 숨김 (`visible="True"` 필요) | **표시됨** (`visible` 속성 생략 가능) |
| 단일 자식 컨테이너 | `<child><object .../></child>` | `<property name="child"><object .../></property>` (윈도우·프레임 등) |
| `GtkBox` 배치 옵션 | `<packing><property name="expand">True</property></packing>` | **삭제됨** (`hexpand`/`vexpand`를 자식 속성으로 지정) |
| `GtkGrid` 좌표 | `<packing><property name="left-attach">0</property></packing>` | `<layout><property name="column">0</property></layout>` |
| 창 제목 표시줄 | `<child type="titlebar">` | `<child type="titlebar">` (유지) |

> **참고**: `GtkBox`는 여러 자식을 가지므로 여전히 `<child>` 태그를 사용합니다. 반면 `GtkApplicationWindow`, `GtkFrame`, `GtkScrolledWindow`처럼 자식이 하나뿐인 위젯은 `<property name="child">`를 사용하는 것이 GTK 4 표준입니다.

### 예제 UI 파일: `main_window.ui`

간단한 메모 입력 창을 `.ui` XML로 작성해 보겠습니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<interface>
  <requires lib="gtk" version="4.0"/>

  <object class="GtkApplicationWindow" id="main_window">
    <property name="title">Gtk::Builder 메모장</property>
    <property name="default-width">520</property>
    <property name="default-height">340</property>

    <child type="titlebar">
      <object class="GtkHeaderBar" id="header_bar">
        <child type="end">
          <object class="GtkButton" id="btn_save">
            <property name="label">저장</property>
            <style>
              <class name="suggested-action"/>
            </style>
          </object>
        </child>
      </object>
    </child>

    <property name="child">
      <object class="GtkBox" id="root_box">
        <property name="orientation">vertical</property>
        <property name="spacing">10</property>
        <property name="margin-top">12</property>
        <property name="margin-bottom">12</property>
        <property name="margin-start">12</property>
        <property name="margin-end">12</property>

        <child>
          <object class="GtkGrid" id="form_grid">
            <property name="row-spacing">8</property>
            <property name="column-spacing">10</property>

            <child>
              <object class="GtkLabel" id="lbl_title">
                <property name="label">제목</property>
                <property name="halign">end</property>
                <layout>
                  <property name="column">0</property>
                  <property name="row">0</property>
                </layout>
              </object>
            </child>

            <child>
              <object class="GtkEntry" id="entry_title">
                <property name="hexpand">true</property>
                <property name="placeholder-text">메모 제목을 입력하세요</property>
                <layout>
                  <property name="column">1</property>
                  <property name="row">0</property>
                </layout>
              </object>
            </child>
          </object>
        </child>

        <child>
          <object class="GtkScrolledWindow" id="scroll_body">
            <property name="vexpand">true</property>
            <property name="has-frame">true</property>
            <property name="child">
              <object class="GtkTextView" id="text_body">
                <property name="wrap-mode">word-char</property>
                <property name="top-margin">8</property>
                <property name="bottom-margin">8</property>
                <property name="left-margin">8</property>
                <property name="right-margin">8</property>
              </object>
            </property>
          </object>
        </child>

        <child>
          <object class="GtkLabel" id="lbl_status">
            <property name="label">준비됨</property>
            <property name="halign">start</property>
            <style>
              <class name="dim-label"/>
            </style>
          </object>
        </child>
      </object>
    </property>
  </object>
</interface>
```

`<style><class name="suggested-action"/></style>`처럼 CSS 클래스도 XML 안에서 직접 선언할 수 있으므로, 8장에서 배운 스타일링과 깔끔하게 연동됩니다.

---

## 14.2 Gtk::Builder로 위젯 로드하기

`Gtk::Builder`는 세 가지 팩토리 메서드를 제공합니다.

- `Gtk::Builder::create_from_file("path/to/file.ui")`: 실행 시 디스크의 파일에서 읽습니다. 개발 중 빠른 프로토타이핑에 유용하지만 실행 경로가 바뀌면 파일을 못 찾을 수 있습니다.
- `Gtk::Builder::create_from_string(xml_str)`: C++ 문자열 리터럴(R"(...)")에서 직접 읽습니다. 단위 테스트나 아주 작은 UI 조각에 적합합니다.
- `Gtk::Builder::create_from_resource("/org/example/app/ui/main_window.ui")`: **GResource**로 실행 파일에 내장된 리소스에서 읽습니다. 배포 시 외부 파일 누락 걱정이 없어 실무 표준으로 권장됩니다.

### 위젯 포인터 가져오기: `get_widget<T>()` vs `get_object<T>()`

gtkmm-4.0에서 `builder->get_widget<T>("id")`는 **위젯을 소유하지 않는 원시 포인터(`T*`)**를 반환합니다. 위젯의 생명주기는 부모 컨테이너나 빌더가 관리하므로 `delete`를 호출하면 안 됩니다. 반면 `Gio::MenuModel`, `Gtk::Adjustment`처럼 `Glib::Object` 계열(위젯이 아닌 객체)은 `builder->get_object<T>("id")`를 사용해 `Glib::RefPtr<T>`로 받아야 합니다.

```cpp
// main_builder_basic.cpp
#include <gtkmm.h>

#include <iostream>

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.builder.basic");

    app->signal_activate().connect([&app]() {
        Glib::RefPtr<Gtk::Builder> builder;
        try {
            builder = Gtk::Builder::create_from_file("main_window.ui");
        } catch (const Glib::FileError& ex) {
            std::cerr << "파일 오류: " << ex.what() << '\n';
            return;
        } catch (const Gtk::BuilderError& ex) {
            std::cerr << "빌더 오류: " << ex.what() << '\n';
            return;
        }

        auto window = builder->get_widget<Gtk::ApplicationWindow>("main_window");
        auto btn_save = builder->get_widget<Gtk::Button>("btn_save");
        auto entry_title = builder->get_widget<Gtk::Entry>("entry_title");
        auto lbl_status = builder->get_widget<Gtk::Label>("lbl_status");

        if (!window || !btn_save || !entry_title || !lbl_status) {
            std::cerr << "필수 위젯 ID를 찾지 못했습니다.\n";
            return;
        }

        btn_save->signal_clicked().connect([entry_title, lbl_status]() {
            const auto title = entry_title->get_text();
            lbl_status->set_text(
                title.empty() ? "제목을 입력해 주세요." : "저장됨: " + title
            );
        });

        app->add_window(*window);
        window->present();
    });

    return app->run(argc, argv);
}
```

### 파생 윈도우 패턴: `get_widget_derived<T>()`

실무에서는 `signal_activate()` 람다 안에 모든 시그널 연결을 몰아넣기보다, `Gtk::ApplicationWindow`를 상속한 커스텀 클래스에 위젯 포인터와 이벤트 핸들러를 캡슐화하는 것이 훨씬 깔끔합니다. 이때 사용하는 메서드가 `Gtk::Builder::get_widget_derived<MyWindow>(builder, "main_window")`입니다.

`get_widget_derived`를 사용하려면 파생 클래스가 **반드시** 아래 시그니처의 생성자를 제공해야 합니다.

```cpp
MyWindow(BaseObjectType* cobject, const Glib::RefPtr<Gtk::Builder>& builder);
```

완전한 예제를 살펴보겠습니다.

```cpp
// main_derived.cpp
#include <gtkmm.h>

#include <iostream>
#include <stdexcept>

class MemoWindow : public Gtk::ApplicationWindow {
public:
    MemoWindow(BaseObjectType* cobject,
               const Glib::RefPtr<Gtk::Builder>& builder)
        : Gtk::ApplicationWindow(cobject),
          builder_(builder) {
        btn_save_ = require_widget<Gtk::Button>("btn_save");
        entry_title_ = require_widget<Gtk::Entry>("entry_title");
        text_body_ = require_widget<Gtk::TextView>("text_body");
        lbl_status_ = require_widget<Gtk::Label>("lbl_status");

        btn_save_->signal_clicked().connect(
            sigc::mem_fun(*this, &MemoWindow::on_save_clicked));
    }

private:
    template <typename T>
    T* require_widget(const Glib::ustring& id) {
        auto widget = builder_->get_widget<T>(id);
        if (!widget) {
            throw std::runtime_error("UI 위젯을 찾을 수 없습니다: " + id.raw());
        }
        return widget;
    }

    void on_save_clicked() {
        const auto title = entry_title_->get_text();
        const auto body = text_body_->get_buffer()->get_text();
        if (title.empty()) {
            lbl_status_->set_text("오류: 제목을 입력하세요.");
            entry_title_->grab_focus();
            return;
        }
        lbl_status_->set_text(
            "저장 완료 — 제목: " + title +
            " (" + std::to_string(body.bytes()) + " 바이트)");
    }

    Glib::RefPtr<Gtk::Builder> builder_;
    Gtk::Button* btn_save_ = nullptr;
    Gtk::Entry* entry_title_ = nullptr;
    Gtk::TextView* text_body_ = nullptr;
    Gtk::Label* lbl_status_ = nullptr;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.builder.derived");

    MemoWindow* main_win = nullptr;
    app->signal_activate().connect([&]() {
        try {
            auto builder = Gtk::Builder::create_from_resource(
                "/org/example/memo/ui/main_window.ui");
            main_win = Gtk::Builder::get_widget_derived<MemoWindow>(
                builder, "main_window");
            app->add_window(*main_win);
            main_win->present();
        } catch (const std::exception& ex) {
            std::cerr << "초기화 실패: " << ex.what() << '\n';
        }
    });

    const int status = app->run(argc, argv);
    delete main_win;  // get_widget_derived로 생성된 최상위 윈도우 정리
    return status;
}
```

> **주의**: `Gtk::Builder::get_widget_derived()`는 C++ `new`로 파생 윈도우 인스턴스를 생성해 반환합니다. 위 예제처럼 최상위 윈도우의 생명주기를 직접 관리해 `delete`하거나, `signal_hide()` 시점에 `delete main_win;`을 호출해 메모리 누수를 방지하세요. (gtkmm-4.0에서는 `window->set_hide_on_close(false)` 기본 상태에서 창을 닫으면 숨겨진 뒤 `app->run()`이 반환됩니다.)

---

## 14.3 GResource로 UI와 리소스 번들링하기

개발 중에는 상대 경로(`"ui/main_window.ui"`)로 파일이 잘 열리지만, 사용자가 다른 작업 디렉터리에서 실행하거나 바이너리만 배포하면 즉시 파일을 찾을 수 없게 됩니다. `GResource`는 `.ui` XML, `.css` 스타일시트, SVG 아이콘 등을 `glib-compile-resources` 도구로 C 소스 파일로 컴파일해 **실행 바이너리 안에 직접 포함**시킵니다.

### 권장 프로젝트 디렉터리 구조

```text
memo-app/
├── CMakeLists.txt
├── resources/
│   ├── app.gresource.xml
│   ├── ui/
│   │   └── main_window.ui
│   └── css/
│       └── style.css
└── src/
    └── main.cpp
```

### `resources/app.gresource.xml` 작성

```xml
<?xml version="1.0" encoding="UTF-8"?>
<gresources>
  <gresource prefix="/org/example/memo">
    <file preprocess="xml-stripblanks">ui/main_window.ui</file>
    <file>css/style.css</file>
  </gresource>
</gresources>
```

`preprocess="xml-stripblanks"` 옵션을 주면 XML의 불필요한 공백과 줄바꿈을 컴파일 시점에 제거해 바이너리 크기와 파싱 시간을 줄여 줍니다. 코드에서는 `prefix`와 `<file>` 경로를 합친 `"/org/example/memo/ui/main_window.ui"`로 접근합니다.

### CMake에서 `glib-compile-resources` 자동 실행

```cmake
cmake_minimum_required(VERSION 3.20)
project(memo_app LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GTKMM REQUIRED IMPORTED_TARGET gtkmm-4.0)

find_program(GLIB_COMPILE_RESOURCES glib-compile-resources REQUIRED)

set(GRESOURCE_XML "${CMAKE_CURRENT_SOURCE_DIR}/resources/app.gresource.xml")
set(GRESOURCE_C   "${CMAKE_CURRENT_BINARY_DIR}/app_resources.c")

add_custom_command(
    OUTPUT "${GRESOURCE_C}"
    COMMAND "${GLIB_COMPILE_RESOURCES}"
            --target="${GRESOURCE_C}"
            --sourcedir="${CMAKE_CURRENT_SOURCE_DIR}/resources"
            --generate-source
            "${GRESOURCE_XML}"
    DEPENDS
        "${GRESOURCE_XML}"
        "${CMAKE_CURRENT_SOURCE_DIR}/resources/ui/main_window.ui"
        "${CMAKE_CURRENT_SOURCE_DIR}/resources/css/style.css"
    COMMENT "GResource 번들 컴파일 중..."
)

add_executable(memo_app
    src/main.cpp
    "${GRESOURCE_C}"
)

target_link_libraries(memo_app PRIVATE PkgConfig::GTKMM)
```

여기서 핵심은 `project(memo_app LANGUAGES C CXX)`처럼 **C 언어도 함께 활성화**하는 것입니다. `glib-compile-resources --generate-source`가 생성하는 `app_resources.c`는 C 소스 파일이며, 프로그램이 시작될 때 생성자 섹션(`__attribute__((constructor))`)을 통해 리소스를 자동으로 등록하므로 별도 초기화 함수를 호출하지 않아도 `create_from_resource()`가 즉시 동작합니다.

CSS 리소스 역시 동일한 방식으로 불러올 수 있습니다.

```cpp
auto css = Gtk::CssProvider::create();
css->load_from_resource("/org/example/memo/css/style.css");
Gtk::StyleContext::add_provider_for_display(
    Gdk::Display::get_default(), css, GTK_STYLE_PROVIDER_PRIORITY_APPLICATION);
```

---

## 14.4 메뉴와 액션도 XML로 정의하기

7장에서 코드로 작성했던 `Gio::Menu` 역시 `.ui` 파일 안에 선언할 수 있습니다. `<menu id="app_menu">` 태그로 메뉴 구조를 정의한 뒤 `builder->get_object<Gio::MenuModel>("app_menu")`로 가져와 `Gtk::MenuButton::set_menu_model()`에 연결하면 됩니다.

```xml
<menu id="app_menu">
  <section>
    <item>
      <attribute name="label">새 메모</attribute>
      <attribute name="action">win.new</attribute>
    </item>
    <item>
      <attribute name="label">내보내기…</attribute>
      <attribute name="action">win.export</attribute>
    </item>
  </section>
  <section>
    <item>
      <attribute name="label">정보</attribute>
      <attribute name="action">app.about</attribute>
    </item>
    <item>
      <attribute name="label">종료</attribute>
      <attribute name="action">app.quit</attribute>
    </item>
  </section>
</menu>
```

---

## 14.5 UI 디자인 도구: Cambalache와 Blueprint

손으로 XML을 작성하는 것도 충분히 빠르고 버전 관리(Git diff)에 유리하지만, 화면이 복잡해지면 전용 도구를 함께 활용하는 것이 생산적입니다.

### Cambalache

GTK 3 시대의 Glade는 GTK 4를 지원하지 않습니다. 그 자리를 잇는 공식 차세대 UI 디자이너가 **Cambalache**입니다. Cambalache는 GTK 3, GTK 4, `libadwaita`를 모두 지원하며, 프로젝트를 저장·내보내기하면 표준 `.ui` XML 파일을 생성합니다. Flatpak(`flathub`의 `ar.xjuan.Cambalache`)으로 손쉽게 설치할 수 있습니다.

### Blueprint (`blueprint-compiler`)

최근 GNOME 생태계에서는 장황한 XML 대신 간결한 선언형 DSL인 **Blueprint**(`.blp`)를 작성하고 빌드 시점에 `.ui` XML로 변환하는 방식도 인기를 얻고 있습니다. 예를 들어 위 창의 일부는 Blueprint로 다음처럼 짧게 표현됩니다.

```text
using Gtk 4.0;

ApplicationWindow main_window {
  title: "Gtk::Builder 메모장";
  default-width: 520;
  default-height: 340;

  [titlebar]
  HeaderBar {
    [end]
    Button btn_save {
      label: "저장";
      styles ["suggested-action"]
    }
  }
}
```

C++ 코드 측에서는 변환된 `.ui` 파일을 그대로 `Gtk::Builder`와 `GResource`로 읽으면 되므로 추가 런타임 의존성이 전혀 없습니다.

---

## 14.6 자주 겪는 실수와 체크리스트

- **오류 메시지 `Invalid object type 'GtkApplicationWindow'`**: `gtkmm` 위젯이 아직 등록되지 않았거나 `<requires lib="gtk" version="4.0"/>`가 누락된 경우입니다. `Gtk::Application::create()` 이후에 빌더를 호출해야 타입 등록이 보장됩니다.
- **`get_widget<T>()`가 `nullptr` 반환**: `.ui` 파일의 `id` 철자가 틀렸거나, 요청한 템플릿 타입 `T`가 실제 XML `class`와 호환되지 않는 경우입니다.
- **리소스 경로 `does not exist`**: `app.gresource.xml`의 `prefix`와 `<file>` 상대 경로 조합을 다시 확인하고, `DEPENDS` 목록에 수정한 `.ui` 파일이 빠져 다시 빌드되지 않은 것은 아닌지 점검하세요.
- **GTK 3 태그 혼입**: `<packing>`이나 `visible="True"` 습관이 남아 있으면 파싱 오류가 납니다. `GtkBox`의 확장은 `hexpand`/`vexpand`, `GtkGrid` 위치는 `<layout>` 태그를 사용하세요.

---

## 요약

- `Gtk::Builder`는 UI 레이아웃을 C++ 코드에서 `.ui` XML 파일로 분리해 컴파일 시간과 유지보수 비용을 줄여 줍니다.
- GTK 4 `.ui` XML은 기본 가시성이 표시(`true`)이며 `<packing>`이 삭제되었고, 단일 자식 컨테이너는 `<property name="child">`, `GtkGrid` 배치는 `<layout>`을 사용합니다.
- 일반 위젯은 `get_widget<T>()`로 비소유 포인터를, 비위젯 객체(`Gio::MenuModel` 등)는 `get_object<T>()`로 `Glib::RefPtr`를 가져옵니다. 파생 윈도우에는 `get_widget_derived<T>()` 패턴을 사용합니다.
- 실무 배포 시에는 `glib-compile-resources`와 CMake `add_custom_command()`로 `.ui`와 `.css`를 **GResource**에 번들링해 `create_from_resource()`로 로드합니다.
- 시각적 편집이 필요할 때는 Glade 대신 GTK 4를 지원하는 **Cambalache**를, 간결한 텍스트 정의가 필요할 때는 **Blueprint**를 활용할 수 있습니다.

---

## 연습문제

1. **로그인 대화상자 UI 분리**: 사용자 이름 `Gtk::Entry`, 비밀번호 `Gtk::PasswordEntry`, "자동 로그인" `Gtk::CheckButton`, "로그인"/"취소" 버튼이 포함된 창을 `login.ui`로 작성하고 `Gtk::Builder::create_from_file()`로 띄워 보세요.
2. **`get_widget_derived` 리팩터링**: 1번에서 만든 창을 `LoginWindow` 파생 클래스로 리팩터링하고, 비밀번호가 4자 미만이면 상태 라벨에 경고 메시지와 함께 `error` CSS 클래스를 적용해 보세요.
3. **GResource 번들링 적용**: `CMakeLists.txt`에 `glib-compile-resources` 명령을 추가해 `login.ui`와 `style.css`를 바이너리에 내장하고, 다른 작업 디렉터리(`/tmp` 등)에서 실행 파일만 호출해도 정상 동작하는지 확인해 보세요.
4. **XML 메뉴 연동**: `<menu id="header_menu">`를 `.ui` 파일에 추가하고 `Gtk::MenuButton`에 `set_menu_model()`로 연결한 뒤, `win.clear`와 `app.quit` 액션을 동작시켜 보세요.
5. **실행 오류 진단**: `.ui` 파일에 일부러 `<packing>` 태그를 넣거나 잘못된 `id`를 조회해 보면서, `Gtk::BuilderError` 예외 메시지와 `nullptr` 방어 코드가 어떻게 동작하는지 실험해 보세요.

---

📖 [◀ 이전: 13장. Cairo/DrawingArea 커스텀 드로잉](ch13-Cairo와DrawingArea커스텀드로잉.md) | [목차](00-목차.md) | [다음: 15장. 멀티스레딩과 Glib::Dispatcher ▶](ch15-멀티스레딩과GlibDispatcher.md)
