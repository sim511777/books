# 1장. GTK 4와 gtkmm-4.0이란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

Linux 데스크톱 환경에서 네이티브 GUI 애플리케이션을 C++로 개발하려 할 때 가장 먼저 마주치는 선택지 중 하나가 **GTK(GIMP Toolkit)** 입니다. 이 책에서는 GTK의 최신 메이저 버전인 **GTK 4**와 그 공식 C++ 바인딩인 **gtkmm-4.0**을 **C++20** 표준과 함께 학습합니다.

이 장에서는 본격적인 개발 환경 구축과 코딩에 들어가기 앞서 GTK와 gtkmm의 역사, 라이선스 특징, 내부 아키텍처, GTK 3에서 GTK 4로 넘어오며 달라진 핵심 설계 변화, 그리고 Qt·Dear ImGui 같은 다른 C++ GUI 툴킷과의 차이점을 차분히 정리해 봅니다.

---

## 1.1 GTK의 역사와 라이선스

GTK는 1996년 오픈소스 이미지 편집기 **GIMP(GNU Image Manipulation Program)** 를 개발하기 위해 만들어졌습니다. 초기에는 상용 Motif 툴킷을 대체하는 목적의 라이브러리였지만, 곧 GNOME 데스크톱 환경의 기반 툴킷으로 채택되면서 Xfce, Cinnamon, MATE 등 수많은 Linux 데스크톱 애플리케이션의 표준이 되었습니다.

### 주요 버전의 흐름

| 버전 | 출시 시기 | 핵심 특징 |
| --- | --- | --- |
| GTK 1.x | 1998년 | GIMP와 초기 GNOME의 기반 마련, X11 중심 |
| GTK 2.x | 2002년 | Pango(텍스트), ATK(접근성), UTF-8 지원 도입 |
| GTK 3.x | 2011년 | CSS 스타일링, Cairo 기반 드로잉, Wayland 초기 지원 |
| GTK 4.x | 2020년 | GPU 가속 렌더링(GSK), 이벤트 컨트롤러 일원화, `ListView`/`ColumnView` 가상화, 비동기 API 강화 |

### C 기반 객체 시스템: GObject

GTK의 가장 독특한 점은 **C 언어**로 작성되었음에도 철저한 객체지향 설계를 따른다는 것입니다. 이를 가능하게 하는 핵심 기반 라이브러리가 **GObject**입니다. GObject는 C 언어 위에 클래스 상속, 인터페이스, 참조 카운팅, 프로퍼티, 시그널(이벤트 알림) 시스템을 구현합니다.

덕분에 GTK는 C뿐만 아니라 다양한 언어로 공식·비공식 바인딩을 제공할 수 있습니다.

- **C++**: `gtkmm-4.0`
- **Python**: `PyGObject` (`gi.repository.Gtk`)
- **Rust**: `gtk4-rs`
- **JavaScript**: `GJS`
- **Vala**: 네이티브 수준 통합

### 라이선스: LGPL v2.1+

GTK 4와 `gtkmm-4.0`은 **GNU LGPL(Lesser General Public License) v2.1 이상**으로 배포됩니다. 상용·비공개 소프트웨어 개발 관점에서 LGPL은 실용적인 장점을 가집니다.

- GTK/gtkmm 라이브러리를 **동적 링크**(공유 라이브러리 `.so`, `.dll`, `.dylib`)로 사용하면, 여러분이 작성한 애플리케이션의 소스 코드를 공개하지 않고도 상용 배포할 수 있습니다.
- 단, GTK/gtkmm 자체를 수정하여 배포하는 경우에는 수정한 라이브러리 부분의 소스 코드를 LGPL 조건에 따라 공개해야 합니다.
- 사용자가 동적 라이브러리를 교체할 수 있는 여지를 유지하고, 저작권 고지 및 LGPL 라이선스 사본을 동봉하는 것이 일반적인 준수 사항입니다.

> **참고**: 정적 링크를 사용하는 경우에도 LGPL의 재링크 요건을 충족해야 하므로, 실무에서는 동적 링크(Linux 패키지, Windows MSYS2 DLL, Flatpak 런타임 등)를 기본으로 선택합니다.

---

## 1.2 gtkmm-4.0과 C++20의 결합

GTK 4의 C API를 C++ 프로젝트에서 직접 호출할 수도 있지만, 수동 메모리 관리(`g_object_ref` / `g_object_unref`), `G_CALLBACK` 매크로, `gpointer` 캐스팅, 런타임 타입 검사 등이 번거롭고 실수하기 쉽습니다. **gtkmm-4.0**은 GTK 4의 공식 C++ 래퍼 라이브러리로, C++ 개발자가 익숙한 관용구(idiom)로 GTK를 다룰 수 있게 해줍니다.

### gtkmm-4.0이 제공하는 핵심 장점

1. **타입 안전성(Type Safety)**: C의 `void*` 사용자 데이터와 매크로 캐스팅 대신 템플릿, 참조, `Glib::RefPtr<T>`를 사용합니다.
2. **RAII 기반 수명 관리**: 위젯과 리소스의 생성·해제를 C++ 생성자와 소멸자, 스마트 포인터에 자연스럽게 연결합니다.
3. **`libsigc++-3.0` 시그널 시스템**: 별도의 메타 오브젝트 컴파일러(Qt의 `moc` 같은 전처리 도구) 없이 순수 표준 C++20 람다와 멤버 함수 포인터를 시그널에 직접 연결합니다.
4. **C++ 표준 컨테이너 및 `Glib::ustring` 통합**: UTF-8 문자열을 안전하게 다루는 `Glib::ustring`과 함께 `std::string`, `std::vector`, 스마트 포인터 등을 자연스럽게 조합할 수 있습니다.
5. **완벽한 표준 빌드 호환성**: CMake, Meson 등 표준 C++ 빌드 시스템만으로 컴파일이 끝납니다.

아래 두 코드는 동일한 버튼을 만드는 **순수 C API(GTK 4)** 와 **C++ API(gtkmm-4.0)** 스타일의 차이를 보여줍니다. (전체 실행 가능한 첫 앱은 2장에서 직접 빌드합니다.)

```c
/* GTK 4 순수 C API 스타일: 매크로 캐스팅과 gpointer 사용자 데이터 */
static void on_button_clicked(GtkButton *button, gpointer user_data) {
    (void)user_data;
    gtk_button_set_label(button, "안녕하세요, GTK 4!");
}

GtkWidget *create_greeting_button(void) {
    GtkWidget *button = gtk_button_new_with_label("인사하기");
    g_signal_connect(button, "clicked", G_CALLBACK(on_button_clicked), NULL);
    return button;
}
```

```cpp
// gtkmm-4.0 스타일: C++20 람다와 타입 안전한 위젯 메서드
#include <gtkmm.h>

class GreetingButton : public Gtk::Button {
public:
    GreetingButton() {
        set_label("인사하기");
        signal_clicked().connect([this]() {
            set_label("안녕하세요, GTK 4!");
        });
    }
};
```

C 코드에서는 `GtkWidget*`와 `GtkButton*` 사이의 캐스팅, `G_CALLBACK` 매크로, `gpointer` 기반 사용자 데이터 전달을 개발자가 직접 챙겨야 합니다. 반면 `gtkmm-4.0`에서는 별도의 코드 생성기나 매크로 없이도 간결하고 타입 안전한 현대적 C++ 코드로 UI 동작을 정의할 수 있습니다.

### gtkmm-4.0을 구성하는 C++ 바인딩 패밀리

`gtkmm-4.0`은 혼자 동작하지 않고, 아래의 C++ 래퍼 라이브러리 패밀리와 함께 설치·동작합니다. 패키지 이름에 붙은 숫자는 API/ABI 버전입니다.

| C++ 바인딩 라이브러리 | 감싸는 C 라이브러리 | 주요 역할 |
| --- | --- | --- |
| `gtkmm-4.0` | GTK 4 | 위젯, 윈도우, 레이아웃, CSS, `ListView`/`ColumnView` |
| `glibmm-2.68` | GLib / GObject | `Glib::ustring`, `Glib::RefPtr`, `Glib::Dispatcher`, 이벤트 루프 |
| `giomm-2.68` | GIO | `Gio::Application`, `Gio::Action`, `Gio::ListStore`, 비동기 파일 I/O |
| `pangomm-2.48` | Pango | 다국어 텍스트 레이아웃, 폰트 속성, 말줄임표 처리 |
| `cairomm-1.16` | Cairo | `Gtk::DrawingArea` 커스텀 2D 벡터 그래픽 드로잉 |
| `libsigc++-3.0` | (순수 C++) | 타입 안전한 시그널-슬롯 연결 (`connect`, `mem_fun`, `connection`) |

### gtkmm-4.0의 세 가지 객체 수명 관리 모델

C++ 개발자가 GTK 4를 처음 접할 때 가장 궁금해하는 부분이 메모리 관리입니다. `gtkmm-4.0`은 용도에 따라 다음 세 가지 모델을 명확히 구분해 사용합니다.

| 모델 | 대표 예시 | 수명 관리 주체 |
| --- | --- | --- |
| **값 멤버 변수 / 스택 객체** | `Gtk::Box m_box;`, `Gtk::Button m_btn;` | C++ 스코프 / 소유 클래스의 소멸자 |
| **관리형 위젯 (`Gtk::make_managed<T>`)** | `auto* btn = Gtk::make_managed<Gtk::Button>("확인");` | 부모 컨테이너 위젯이 파괴될 때 함께 해제 |
| **참조 카운팅 (`Glib::RefPtr<T>`)** | `Gtk::Application`, `Gtk::StringList`, `Gio::File` | 참조 횟수가 `0`이 될 때 자동 해제 (`std::shared_ptr`와 유사) |

이 책에서는 기본적으로 가장 안전하고 간결한 **값 멤버 변수** 방식을 우선 사용하고, 동적으로 위젯을 생성할 때는 `Gtk::make_managed<T>()`, 모델·애플리케이션·파일 객체에는 `Glib::RefPtr<T>`를 일관되게 사용합니다.

> **참고**: `gtkmm-4.0`은 내부적으로 `GObject`의 참조 카운팅을 `Glib::RefPtr<T>`로 감싸므로, 일반적인 애플리케이션 코드에서는 `g_object_ref()`나 `delete`를 직접 호출할 일이 거의 없습니다.

---

## 1.3 GTK 4 / gtkmm-4.0 아키텍처

GTK 4는 단일 모놀리식 라이브러리가 아니라, 역할이 뚜렷하게 분리된 여러 계층의 라이브러리가 협력하는 스택 구조를 이룹니다.

![GTK 4 / gtkmm-4.0 스택 구조](images/ch01-gtk4-architecture.svg)

각 계층의 역할을 위에서 아래로 살펴보면 다음과 같습니다.

### 1) 애플리케이션 및 gtkmm-4.0 계층

우리가 직접 코드를 작성하는 영역입니다. `Gtk::Application`, `Gtk::Window`, `Gtk::Button` 등 gtkmm-4.0 클래스는 내부 C 객체를 감싸며, `libsigc++`를 통한 시그널 연결과 C++ RAII 수명 관리를 담당합니다.

### 2) GTK 4 (C / GObject) 계층

버튼, 입력창, 목록 뷰 같은 UI 위젯과 CSS 스타일 엔진, 대량 데이터를 가상화하여 표시하는 `ListView`/`ColumnView`, 그리고 씬 그래프 기반 렌더링 엔진인 **GSK(GTK Scene Kit)** 가 위치합니다. GTK 4는 화면의 변경된 부분을 GPU 명령으로 변환해 부드러운 애니메이션과 고해상도(HiDPI) 출력을 처리합니다.

### 3) GDK 4 / Pango / Cairo 계층

- **GDK 4**: 플랫폼의 창(Surface), 모니터 정보, 입력 장치(키보드, 마우스, 터치)를 추상화합니다.
- **Pango**: 다국어(한글, 일본어, 아랍어 등) 텍스트 레이아웃과 폰트 렌더링을 담당합니다.
- **Cairo**: 2D 벡터 그래픽 라이브러리로, `Gtk::DrawingArea`에서 차트나 커스텀 도형을 그릴 때 사용합니다.

### 4) GLib / GIO 계층

- **GLib**: 이벤트 루프(`GMainLoop`), 타이머, 스레드 보조 도구, 문자열/자료구조 유틸리티를 제공합니다.
- **GIO**: 비동기 파일 I/O, 네트워크, 설정(`GSettings`), 액션(`GAction`), 모델 인터페이스(`GListModel`)를 제공합니다.

### 5) 플랫폼 백엔드 계층

최하단에서는 운영체제와 그래픽 드라이버에 맞춰 **Wayland**, **X11**, **Windows(Win32)**, **macOS(Quartz)** 백엔드와 **OpenGL / Vulkan** 렌더러가 실제 창 표시와 드로잉을 수행합니다.

이처럼 계층이 잘 나뉘어 있기 때문에, 애플리케이션 코드를 한 번 작성하면 Linux 데스크톱뿐 아니라 Windows와 macOS로도 비교적 적은 수정만으로 포팅할 수 있습니다.

---

## 1.4 GTK 3에서 GTK 4로의 핵심 변화

인터넷에서 GTK 예제를 검색하다 보면 여전히 GTK 3(`gtkmm-3.0`) 기준 코드가 많이 나옵니다. GTK 4(`gtkmm-4.0`)는 단순한 기능 추가가 아니라 **설계 철학이 대폭 정리된 메이저 업데이트**이므로, 초기부터 차이점을 정확히 알아두는 것이 중요합니다.

| 영역 | GTK 3 (`gtkmm-3.0`) | GTK 4 (`gtkmm-4.0`) |
| --- | --- | --- |
| 기본 가시성 | 위젯 생성 후 `show_all()` / `show_all_children()` 호출 필요 | 위젯이 기본적으로 **표시 상태** (`show_all()` 제거) |
| 단일 자식 추가 | `window.add(child)` | `window.set_child(child)` |
| `Gtk::Box` 배치 | `pack_start()` / `pack_end()` | `append()` / `prepend()` (`hexpand`/`vexpand`와 조합) |
| 이벤트 처리 | 위젯별 `signal_key_press_event()`, `signal_button_press_event()` | **이벤트 컨트롤러** (`EventControllerKey`, `GestureClick` 등) |
| 목록/테이블 | `Gtk::TreeView` + `Gtk::ListStore` | `GListModel` + `Gtk::ListView` / `Gtk::ColumnView` |
| 대화상자 | 동기식 `run()` 메서드 | **비동기 콜백** (`Gtk::AlertDialog`, `Gtk::FileDialog`) |
| 라디오 버튼 | 별도 `Gtk::RadioButton` 클래스 | `Gtk::CheckButton`의 `set_group()`으로 통합 |
| 렌더링 파이프라인 | Cairo CPU 렌더링 중심 | **GSK** 기반 GPU 가속 렌더링(OpenGL/Vulkan) |
| 위젯 스타일링 | `Gtk::StyleContext` + 테마 API 혼용 | CSS 클래스(`add_css_class()`) 중심으로 단순화 |

### 왜 이런 변화가 필요했을까요?

1. **더 단순한 레이아웃과 메모리 모델**: GTK 3의 `pack_start`와 `show_all`은 자주 누락되거나 의도치 않은 공간 배분을 만들었습니다. GTK 4는 모든 위젯이 기본적으로 보이고, 확장 여부를 `hexpand`/`vexpand`와 `halign`/`valign`으로 명확히 지정합니다.
2. **Wayland 및 현대 입력 장치 대응**: 터치스크린, 제스처, 펜 입력이 보편화되면서 위젯에 묶인 구형 이벤트 시그널로는 한계가 있었습니다. 이벤트 컨트롤러 모델은 마우스·키보드·터치·드래그 앤 드롭을 일관되게 다룹니다.
3. **수만~수십만 행의 고성능 표시**: `TreeView`는 대량 데이터에서 성능과 커스터마이징에 제약이 컸습니다. GTK 4의 `ListView`와 `ColumnView`는 화면에 보이는 행만 위젯으로 재활용(가상화)합니다.
4. **블로킹 없는 UX**: 대화상자의 `dialog.run()`처럼 메인 루프를 중첩시키는 패턴은 Wayland와 비동기 I/O 환경에서 문제를 일으키기 쉬웠습니다. GTK 4는 비동기 콜백을 표준으로 삼습니다.

> **주의**: 앞으로 예제 코드나 문서를 찾을 때 `add()`, `pack_start()`, `show_all()`, `signal_key_press_event()`, `Gtk::RadioButton`이 보이면 GTK 3 코드입니다. 이 책의 모든 예제는 순수 `gtkmm-4.0` 기준으로 작성됩니다.

---

## 1.5 다른 C++ GUI 툴킷과의 비교

C++로 GUI를 만들 수 있는 도구는 여러 가지가 있습니다. 프로젝트의 성격에 맞는 선택을 할 수 있도록 대표적인 두 도구(**Qt**, **Dear ImGui**)와 비교해 보겠습니다.

| 비교 항목 | GTK 4 (`gtkmm-4.0`) | Qt 6 (Widgets / QML) | Dear ImGui |
| --- | --- | --- | --- |
| 패러다임 | Retained Mode (객체 트리) | Retained Mode (객체 트리 / 선언형) | Immediate Mode (매 프레임 재생성) |
| 라이선스 | LGPL v2.1+ | LGPL v3 / 상용 이중 라이선스 | MIT |
| 추가 빌드 도구 | 불필요 (순수 C++20) | `moc`(메타 오브젝트 컴파일러) 필요 | 불필요 (소스 포함) |
| 데스크톱 통합 | Linux/GNOME 네이티브 최상 | Windows/macOS/Linux 균형 우수 | OS 네이티브 UI가 아님 |
| 스타일링 | 웹과 유사한 CSS | QSS(Widgets) / QML | 코드로 직접 커스터마이징 |
| 주요 활용처 | Linux 데스크톱 앱, 오픈소스 도구, 시스템 유틸리티 | 대규모 크로스플랫폼 상용 앱, 임베디드 UI | 게임 엔진 에디터, 디버그 오버레이, 프로파일러 |

### 언제 GTK 4 (`gtkmm-4.0`)를 선택하면 좋을까요?

- Ubuntu, Fedora 등 **Linux 데스크톱 환경**을 주 대상으로 네이티브 룩앤필을 원할 때
- Qt의 `moc` 전처리 단계나 상용 라이선스 정책 없이 **순수 C++20 + LGPL**로 개발하고 싶을 때
- 웹 개발 경험이 있어 **CSS 기반 UI 스타일링**이 익숙할 때
- 대량의 로그·목록 데이터를 가볍고 빠르게 가상화해 보여줄 데스크톱 도구가 필요할 때
- 이후 **libadwaita**를 연동해 최신 GNOME HIG(Human Interface Guidelines) 앱을 만들고 싶을 때

반면, Windows와 macOS에서 각 OS의 고유 UI 경험을 최우선으로 하며 예산과 대규모 팀이 갖추어진 상용 제품이라면 Qt가 유리할 수 있고, 매 프레임 실시간 렌더링되는 게임 내부 도구나 3D 뷰어 위 오버레이라면 Dear ImGui가 더 적합합니다.

---

## 1.6 GTK 4 생태계와 `libadwaita`

현대 Linux 데스크톱에서 GTK 4를 이야기할 때 빼놓을 수 없는 라이브러리가 **`libadwaita`** 입니다.

- **GTK 4**는 범용 데스크톱 UI 툴킷으로, Ubuntu, Fedora, Debian, Xfce 등 특정 데스크톱 환경에 종속되지 않고 Windows와 macOS에서도 사용할 수 있습니다.
- **`libadwaita`** 는 GTK 4 **위에서 동작하는 확장 위젯·스타일 라이브러리**로, 최신 GNOME HIG(Human Interface Guidelines)에 맞춘 적응형(Responsive) 모바일/데스크톱 UI, 다크 모드 전환, 토스트 알림(`AdwToast`), 설정 행(`AdwActionRow`) 등을 제공합니다.

이 책의 1~15장과 18장 프로젝트는 크로스플랫폼 호환성이 뛰어난 순수 **`gtkmm-4.0`** 을 기준으로 진행하며, 16장에서 `libadwaita` 연동 개요를 함께 소개합니다. GTK 4의 기본기(`GObject`, 시그널, 레이아웃, `Gio::Action`, `ListView`/`ColumnView`, CSS)를 탄탄히 익히면 `libadwaita`는 자연스럽게 확장 학습할 수 있습니다.

### GTK 4로 만들어진 대표적인 오픈소스 생태계

GTK 4는 실험적인 신기술이 아니라, 이미 매일 수백만 명이 사용하는 Linux 핵심 애플리케이션들의 기반입니다.

- **GNOME 기본 앱**: 파일 관리자(Nautilus), 터미널(Console/Ptyxis), 텍스트 편집기, 시스템 설정
- **오픈소스 유틸리티**: Inkscape(벡터 그래픽), Bottles, Fragments, Apostrophe, Showtime 등
- **임베디드·개발 도구**: 시스템 모니터, 네트워크/방화벽 설정 도구, 산업용 Linux 키오스크 UI

---

## 1.7 이 책의 예제 구성 원칙

앞으로 이 책의 모든 코드 예제는 다음 원칙을 따릅니다.

1. **표준 C++20 및 `gtkmm-4.0`**: 별도의 레거시 GTK 3 호환 매크로 없이 현대적인 `gtkmm-4.0` API만 사용합니다.
2. **CMake 기반 빌드**: 2장에서 설정하는 `CMakeLists.txt` 템플릿을 바탕으로 어떤 장의 예제든 동일하게 컴파일·실행할 수 있습니다.
3. **작고 명확한 단일 책임**: 각 장의 예제는 핵심 개념 하나에 집중하며, 마지막 18장에서는 배운 기술을 하나로 묶어 **실시간 시스템 로그 뷰어**를 완성합니다.

---

## 요약

- **GTK**는 1996년 GIMP 개발에서 출발한 오픈소스 GUI 툴킷으로, 현재 **LGPL v2.1+** 라이선스하에 동적 링크를 통한 상용·비공개 소프트웨어 개발을 폭넓게 허용합니다.
- **gtkmm-4.0**은 GTK 4의 공식 C++ 바인딩으로, 타입 안전성, RAII 수명 관리, `libsigc++-3.0` 시그널(람다·멤버 함수 연결)을 별도의 전처리 도구(`moc` 등) 없이 **순수 C++20**으로 제공합니다.
- GTK 4 스택은 `gtkmm-4.0` → `GTK 4 (GObject/GSK)` → `GDK 4 / Pango / Cairo` → `GLib / GIO` → 플랫폼 백엔드(Wayland, X11, Win32, Quartz) 계층으로 구성됩니다.
- GTK 3에서 GTK 4로 넘어오며 기본 가시성(`show_all()` 제거), `set_child()`/`append()`, 이벤트 컨트롤러, `GListModel` 기반 `ListView`/`ColumnView`, 비동기 대화상자, GPU 가속 GSK가 핵심 변화로 자리 잡았습니다.
- Linux 네이티브 앱, 순수 C++20 빌드, CSS 스타일링, LGPL 기반 오픈소스/상용 데스크톱 유틸리티 개발에 GTK 4와 `gtkmm-4.0`은 매우 강력한 선택지입니다.

## 연습문제

1. LGPL v2.1+ 라이선스가 적용된 `gtkmm-4.0`을 사용해 사내 비공개 상용 GUI 프로그램을 배포할 때, **동적 링크**를 선택해야 하는 이유와 반드시 지켜야 할 기본 의무 사항 두 가지를 정리해 보세요.
2. GTK 4 / gtkmm-4.0 스택 구조에서 **GSK**, **Pango**, **Cairo**, **GIO**가 각각 어떤 역할을 담당하는지 한 문장씩 설명해 보세요.
3. 다음 GTK 3(`gtkmm-3.0`) 코드의 구버전 패턴을 모두 찾아, GTK 4(`gtkmm-4.0`)에서는 어떤 방식으로 바뀌어야 하는지 적어 보세요.
   - `window.add(box);`
   - `box.pack_start(button);`
   - `window.show_all_children();`
   - `Gtk::RadioButton`
4. `gtkmm-4.0`이 Qt의 `moc` 같은 별도 코드 생성기 없이 시그널-슬롯 패턴을 구현할 수 있는 이유를 `libsigc++-3.0`과 C++20 문법(람다, 템플릿) 관점에서 설명해 보세요.
5. 자신이 만들고 싶은 데스크톱 프로젝트 하나를 떠올리고, **GTK 4 (`gtkmm-4.0`)**, **Qt 6**, **Dear ImGui** 중 어떤 툴킷이 가장 적합한지 근거를 세 가지 이상 들어 비교해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
