# 부록. GTK 4 (gtkmm-4.0) 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 시스템 로그 뷰어](ch18-실전프로젝트시스템로그뷰어.md) | [목차](00-목차.md)

---

이 부록은 실무에서 `gtkmm-4.0`과 C++20으로 GUI 애플리케이션을 개발할 때 자주 찾아보는 핵심 위젯·컨테이너 표, 바로 복사해 사용할 수 있는 `CMakeLists.txt` 템플릿, 그리고 GTK 3에서 GTK 4로 넘어오면서 달라진 주요 변경점을 한눈에 정리한 빠른 참조 문서입니다.

---

## A.1 핵심 위젯 및 컨테이너 빠른 참조

### 표시·입력 위젯

| 클래스 | 헤더 | 주요 용도 | 자주 쓰는 메서드 / 시그널 |
| --- | --- | --- | --- |
| `Gtk::Label` | `<gtkmm/label.h>` | 텍스트/마크업 표시 | `set_text()`, `set_markup()`, `set_selectable()` |
| `Gtk::Button` | `<gtkmm/button.h>` | 클릭 액션 버튼 | `set_label()`, `set_icon_name()`, `signal_clicked()` |
| `Gtk::ToggleButton` | `<gtkmm/togglebutton.h>` | 켜짐/꺼짐 토글 버튼 | `get_active()`, `set_active()`, `signal_toggled()` |
| `Gtk::CheckButton` | `<gtkmm/checkbutton.h>` | 체크박스 및 라디오 그룹 | `set_group()`, `get_active()`, `signal_toggled()` |
| `Gtk::Switch` | `<gtkmm/switch.h>` | 설정용 ON/OFF 스위치 | `property_active()`, `signal_state_set()` |
| `Gtk::Entry` | `<gtkmm/entry.h>` | 한 줄 텍스트 입력 | `get_text()`, `set_placeholder_text()`, `signal_activate()` |
| `Gtk::SearchEntry` | `<gtkmm/searchentry.h>` | 검색 입력창(디바운스 내장) | `signal_search_changed()`, `signal_stop_search()` |
| `Gtk::TextView` | `<gtkmm/textview.h>` | 여러 줄 텍스트 편집기 | `get_buffer()`, `set_editable()`, `set_wrap_mode()` |
| `Gtk::SpinButton` | `<gtkmm/spinbutton.h>` | 숫자 증감 입력 | `set_range()`, `get_value()`, `signal_value_changed()` |
| `Gtk::DropDown` | `<gtkmm/dropdown.h>` | 선택 목록 드롭다운 | `set_model()`, `get_selected()`, `property_selected()` |
| `Gtk::ProgressBar` | `<gtkmm/progressbar.h>` | 진행률 표시 | `set_fraction()`, `pulse()`, `set_show_text()` |
| `Gtk::Picture` | `<gtkmm/picture.h>` | 이미지 비율 유지 표시 | `set_filename()`, `set_content_fit()` |
| `Gtk::DrawingArea` | `<gtkmm/drawingarea.h>` | Cairo 커스텀 2D 드로잉 | `set_draw_func()`, `queue_draw()` |

### 레이아웃·컨테이너·뷰 위젯

| 클래스 | 헤더 | 주요 용도 | 핵심 특징 |
| --- | --- | --- | --- |
| `Gtk::ApplicationWindow` | `<gtkmm/applicationwindow.h>` | 메인 앱 창 | `Gio::ActionMap` 지원, `set_child()`로 단일 루트 배치 |
| `Gtk::HeaderBar` | `<gtkmm/headerbar.h>` | 현대적 제목 표시줄 | `pack_start()`, `pack_end()`, `set_titlebar()` |
| `Gtk::Box` | `<gtkmm/box.h>` | 수평/수직 일렬 배치 | `append()`, `prepend()`, `remove()`, `set_spacing()` |
| `Gtk::Grid` | `<gtkmm/grid.h>` | 행/열 격자 배치 | `attach(widget, col, row, w, h)` |
| `Gtk::CenterBox` | `<gtkmm/centerbox.h>` | 좌/중앙/우 3영역 배치 | `set_start_widget()`, `set_center_widget()`, `set_end_widget()` |
| `Gtk::Paned` | `<gtkmm/paned.h>` | 크기 조절 가능한 2분할 | `set_start_child()`, `set_end_child()`, `set_position()` |
| `Gtk::ScrolledWindow` | `<gtkmm/scrolledwindow.h>` | 스크롤 뷰포트 | `set_child()`, `set_policy()`, `get_vadjustment()` |
| `Gtk::Stack` | `<gtkmm/stack.h>` | 전환 가능한 다중 페이지 | `add(child, name, title)`, `set_visible_child()` |
| `Gtk::Notebook` | `<gtkmm/notebook.h>` | 탭 기반 페이지 전환 | `append_page()`, `signal_switch_page()` |
| `Gtk::Revealer` | `<gtkmm/revealer.h>` | 애니메이션 접기/펼치기 | `set_child()`, `set_reveal_child()` |
| `Gtk::Overlay` | `<gtkmm/overlay.h>` | 위젯 위에 겹쳐 배치 | `set_child()`, `add_overlay()` |
| `Gtk::ListView` | `<gtkmm/listview.h>` | 대량 행 가상화 리스트 | `Gio::ListStore` + `SignalListItemFactory` |
| `Gtk::ColumnView` | `<gtkmm/columnview.h>` | 대량 행 가상화 테이블 | `ColumnViewColumn`, 정렬·필터 모델 파이프라인 |

### 이벤트·비동기·대화상자 핵심 클래스

| 클래스 | 역할 | 비고 |
| --- | --- | --- |
| `Gtk::EventControllerKey` | 키보드 입력 감지 | `add_controller()`로 부착 |
| `Gtk::GestureClick` | 마우스 클릭·더블클릭 감지 | `signal_pressed()`, `signal_released()` |
| `Gtk::EventControllerMotion` | 마우스 이동·진입/이탈 | `signal_motion()`, `signal_enter()` |
| `Gtk::DropTarget` | 드래그 앤 드롭 수신 | `signal_drop()` |
| `Gtk::AlertDialog` | 비동기 알림/확인 대화상자 | GTK 4.10+, `choose()` / `show()` |
| `Gtk::FileDialog` | 비동기 파일/폴더 선택기 | GTK 4.10+, `open()` / `save()` |
| `Glib::Dispatcher` | 워커 → UI 스레드 안전 신호 | `emit()`은 UI 스레드 외부에서 호출 가능 |

---

## A.2 기본 `CMakeLists.txt` 템플릿

새 `gtkmm-4.0` + C++20 프로젝트를 시작할 때 그대로 복사해 사용할 수 있는 최소 템플릿입니다.

```cmake
cmake_minimum_required(VERSION 3.20)
project(my_gtk4_app LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GTKMM REQUIRED IMPORTED_TARGET gtkmm-4.0)
find_package(Threads REQUIRED)

add_executable(${PROJECT_NAME}
    src/main.cpp
    src/main_window.cpp
)

target_include_directories(${PROJECT_NAME} PRIVATE src)
target_link_libraries(${PROJECT_NAME} PRIVATE
    PkgConfig::GTKMM
    Threads::Threads
)

# 경고 및 선택적 ASan/UBSan 옵션
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(${PROJECT_NAME} PRIVATE -Wall -Wextra -Wpedantic)
endif()

option(ENABLE_SANITIZERS "Enable ASan and UBSan" OFF)
if(ENABLE_SANITIZERS AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(${PROJECT_NAME} PRIVATE -fsanitize=address,undefined -fno-omit-frame-pointer)
    target_link_options(${PROJECT_NAME} PRIVATE -fsanitize=address,undefined)
endif()

# 설치 규칙 (Linux 패키징 대응)
include(GNUInstallDirs)
install(TARGETS ${PROJECT_NAME} RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
```

빌드 및 실행 명령:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
./build/my_gtk4_app
```

---

## A.3 GTK 3 → GTK 4 (`gtkmm-3.0` → `gtkmm-4.0`) 주요 변경점 요약

기존 GTK 3 예제 코드나 문서를 참고할 때 가장 자주 마주치는 차이점을 정리했습니다.

| 영역 | GTK 3 (`gtkmm-3.0`) | GTK 4 (`gtkmm-4.0`) |
| --- | --- | --- |
| 컨테이너 자식 추가 | `container.add(w)` | 단일 자식: `set_child(w)`, `Box`: `append(w)` / `prepend(w)` |
| 위젯 표시 기본값 | 생성 직후 숨김 → `show_all()` 필요 | **기본 표시(visible)**, `show_all()` 제거됨 |
| `Box` 여백·채우기 | `pack_start(w, expand, fill, pad)` | `append(w)` + `set_hexpand()` / `set_vexpand()` / `set_margin()` |
| 시그널 기반 입력 이벤트 | `signal_button_press_event()`, `signal_key_press_event()` | `Gtk::GestureClick`, `Gtk::EventControllerKey` 등 컨트롤러 |
| 커스텀 드로잉 | `signal_draw()` | `Gtk::DrawingArea::set_draw_func()` |
| 목록 / 테이블 뷰 | `Gtk::TreeView` + `Gtk::ListStore` | `Gtk::ListView` / `Gtk::ColumnView` + `Gio::ListStore` |
| 콤보 박스 | `Gtk::ComboBoxText` | `Gtk::DropDown` + `Gtk::StringList` |
| 대화상자 실행 | 동기 블로킹 `dialog.run()` | **비동기 콜백** (`Gtk::AlertDialog`, `Gtk::FileDialog`) |
| CSS 적용 | `widget.get_style_context()->add_class(...)` | `widget.add_css_class(...)` / `remove_css_class(...)` |
| 라디오 버튼 | `Gtk::RadioButton` | `Gtk::CheckButton::set_group()` |
| 앱 실행 도우미 | `app->run(window, argc, argv)` | `app->make_window_and_run<MainWindow>(argc, argv)` |
| 창 크기 조회 | `get_allocation()` / `get_size()` | `get_default_size()` / `get_width()` / `get_height()` |
| 클립보드 | `Gtk::Clipboard` | `Gdk::Display::get_default()->get_clipboard()` |

> **참고**: `gtkmm-4.0`에서 `Gtk::make_managed<T>(args...)`는 C++ `std::unique_ptr`처럼 소유권을 명시적으로 부모 컨테이너에 위임하는 안전하고 간결한 패턴입니다. 새 위젯을 컨테이너에 붙일 때는 가능한 한 항상 `Gtk::make_managed`를 사용하세요.

---

## A.4 자주 쓰는 진단 명령어 모음

```bash
# 설치된 gtkmm-4.0 버전 및 컴파일/링크 플래그 확인
pkg-config --modversion gtkmm-4.0
pkg-config --cflags --libs gtkmm-4.0

# 실행 중 GTK Inspector 열기
GTK_DEBUG=interactive ./build/my_gtk4_app

# Critical 경고를 즉시 중단시켜 gdb로 스택 추적
G_DEBUG=fatal-criticals gdb ./build/my_gtk4_app

# 소프트웨어 렌더러(Cairo) 강제 지정
GSK_RENDERER=cairo ./build/my_gtk4_app

# GSchema XML 컴파일
glib-compile-schemas data/

# .desktop 파일 문법 검증
desktop-file-validate data/com.example.MyApp.desktop
```

---

## A.5 자주 겪는 오류 체크리스트

| 증상 / 메시지 | 대표 원인 | 해결 방법 |
| --- | --- | --- |
| `Package gtkmm-4.0 was not found` | 개발 패키지 미설치 또는 `PKG_CONFIG_PATH` 누락 | `libgtkmm-4.0-dev`(Ubuntu) / `gtkmm4.0-devel`(Fedora) 설치 |
| `show_all() is not a member of Gtk::Window` | GTK 3 예제 코드를 그대로 복사 | GTK 4에서는 기본 표시되므로 해당 호출 제거 |
| `GSettings schema '...' is not installed` | GSchema XML 미컴파일 또는 경로 미지정 | `glib-compile-schemas` 후 `GSETTINGS_SCHEMA_DIR` 지정 |
| `Gtk-CRITICAL` 발생 후 UI 멈춤 | 워커 스레드에서 UI 위젯 직접 수정 | `Glib::Dispatcher` + `std::mutex`로 UI 스레드에 위임 |
| 창을 닫아도 앱 종료 시 크래시 | `std::jthread` 종료 전 UI 객체 파괴 | 소멸자에서 `request_stop()`과 `join()` 먼저 수행 |
| CSS가 적용되지 않음 | 선택자 오타 또는 우선순위 낮음 | `GTK_DEBUG=interactive`의 CSS 탭에서 실제 적용 규칙 확인 |

---

## A.6 공식 문서 및 참고 자료

- **gtkmm 공식 튜토리얼 (Programming with gtkmm 4)**: `https://gnome.pages.gitlab.gnome.org/gtkmm-documentation/`
- **GTK 4 공식 API 레퍼런스**: `https://docs.gtk.org/gtk4/`
- **GLib / GIO 공식 문서**: `https://docs.gtk.org/gio/`
- **GNOME Human Interface Guidelines (HIG)**: `https://developer.gnome.org/hig/`
- **libadwaita 공식 문서**: `https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/`

---

📖 [◀ 이전: 18장. 실전 프로젝트: 시스템 로그 뷰어](ch18-실전프로젝트시스템로그뷰어.md) | [목차](00-목차.md)
