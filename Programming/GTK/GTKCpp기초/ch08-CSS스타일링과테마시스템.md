# 8장. CSS 스타일링과 테마 시스템

📖 [◀ 이전: 7장. 액션(Gio::Action), 메뉴와 단축키](ch07-액션메뉴와단축키.md) | [목차](00-목차.md) | [다음: 9장. GTK 4 이벤트 컨트롤러 모델 ▶](ch09-GTK4이벤트컨트롤러모델.md)

---

레이아웃 컨테이너와 `HeaderBar`로 구조가 탄탄한 앱을 만들었다면, 이제 색상·여백·테두리·모서리 둥글기·강조 효과 같은 시각적 완성도를 높일 차례입니다. GTK 4의 스타일링 엔진은 웹 표준 **CSS(Cascading Style Sheets)**의 핵심 문법을 그대로 채택하고 있습니다. 과거의 `override_color()`나 `modify_bg()` 같은 C++ API는 모두 제거되었고, 대신 `Gtk::CssProvider`와 CSS 클래스로 모든 위젯의 외형을 선언적으로 제어합니다.

이 장에서는 `Gtk::CssProvider`로 커스텀 CSS를 로드하는 방법, GTK 4 내장 스타일 클래스와 선택자, 동적 클래스 전환을 통한 상태 시각화, 라이트/다크 모드 대응, 그리고 아이콘 테마(`Gtk::IconTheme`) 활용법을 다룹니다.

## 1. GTK CSS의 기본 구조와 선택자

웹 CSS와 마찬가지로 GTK CSS도 **선택자(selector)**와 **속성 블록(declaration block)**으로 이루어집니다. 다만 HTML 태그(`div`, `button`) 대신 GTK 위젯의 **CSS 노드 이름(element name)**을 사용합니다.

| GTK 위젯 | CSS 노드 이름 | 비고 |
| :--- | :--- | :--- |
| `Gtk::Window` | `window` | 최상위 창 |
| `Gtk::Box` | `box` | 수평/수직 박스 |
| `Gtk::Button` | `button` | 버튼 (`:hover`, `:active`, `:disabled` 지원) |
| `Gtk::Label` | `label` | 텍스트 레이블 |
| `Gtk::Entry` | `entry` | 한 줄 입력란 (`:focus` 지원) |
| `Gtk::HeaderBar` | `headerbar` | 헤더바 |
| `Gtk::ListBox` / 행 | `list` / `row` | 리스트 박스 |

대표적인 선택자는 다음과 같습니다.

```css
/* 노드 이름 선택자 */
button {
    border-radius: 8px;
}

/* 클래스 선택자 (add_css_class("primary-card")) */
.primary-card {
    background-color: alpha(@accent_bg_color, 0.12);
    border: 1px solid @accent_bg_color;
    border-radius: 12px;
    padding: 16px;
}

/* ID 선택자 (widget.set_name("hero-title")) */
#hero-title {
    font-size: 22px;
    font-weight: 700;
}

/* 의사 클래스(pseudo-class) */
button.danger:hover {
    background-color: #c01c28;
    color: white;
}

/* 결합 선택자 */
box.toolbar > button {
    margin: 2px;
}
```

> **참고**: GTK CSS는 웹 CSS의 **모든 속성**을 지원하지는 않습니다(예: `display: flex`, `position: absolute`, `grid-template-columns` 같은 레이아웃 속성은 GTK 컨테이너의 역할이므로 지원하지 않습니다). GTK CSS는 주로 **색상, 폰트, 테두리, 그림자, 배경, `padding`, `margin`, `min-width`, `min-height`, `transition`, `animation`** 같은 시각적 속성을 담당합니다.

## 2. `Gtk::CssProvider`로 스타일 적용하기

애플리케이션에 커스텀 CSS를 등록하는 절차는 세 단계입니다.

1. `Gtk::CssProvider::create()`로 프로바이더를 생성합니다.
2. `load_from_data()`(GTK 4.12 이상에서는 `load_from_string()` 권장) 또는 `load_from_path()`로 CSS를 읽어들입니다.
3. `Gtk::StyleContext::add_provider_for_display()`로 현재 디스플레이 전역에 우선순위와 함께 등록합니다.

### 2.1 스타일 우선순위(Priority)

| 상수 | 값 | 용도 |
| :--- | :--- | :--- |
| `GTK_STYLE_PROVIDER_PRIORITY_FALLBACK` | 1 | 기본 폴백 스타일 |
| `GTK_STYLE_PROVIDER_PRIORITY_THEME` | 200 | 시스템 GTK 테마 |
| `GTK_STYLE_PROVIDER_PRIORITY_SETTINGS` | 400 | 시스템 설정 기반 스타일 |
| `GTK_STYLE_PROVIDER_PRIORITY_APPLICATION` | 600 | 애플리케이션 커스텀 CSS (일반적 선택) |
| `GTK_STYLE_PROVIDER_PRIORITY_USER` | 800 | 사용자가 직접 작성한 `~/.config/gtk-4.0/gtk.css` |

일반 앱 개발에서는 **`GTK_STYLE_PROVIDER_PRIORITY_APPLICATION`**을 사용하는 것이 원칙입니다. `USER` 우선순위를 남용하면 시각 장애인 등 고대비 테마를 사용하는 사용자의 접근성 설정을 덮어쓰게 되므로 피해야 합니다.

### 2.2 실전 예제: 커스텀 카드와 동적 상태 클래스

```cpp
#include <gtkmm.h>

class CssDemoWindow : public Gtk::Window {
public:
    CssDemoWindow() {
        set_title("GTK 4 CSS 스타일링 예제");
        set_default_size(480, 320);

        load_css();

        auto* root = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 16);
        root->set_margin(24);
        root->set_valign(Gtk::Align::CENTER);

        // 카드 컨테이너
        card_.set_orientation(Gtk::Orientation::VERTICAL);
        card_.set_spacing(10);
        card_.add_css_class("status-card");
        card_.add_css_class("is-ok");

        status_title_.set_text("시스템 상태: 정상");
        status_title_.set_name("status-title");
        status_title_.set_halign(Gtk::Align::START);

        status_desc_.set_text("모든 서비스가 안정적으로 동작하고 있습니다.");
        status_desc_.set_halign(Gtk::Align::START);
        status_desc_.set_wrap(true);

        card_.append(status_title_);
        card_.append(status_desc_);

        // 상태 전환 버튼 줄
        auto* btn_row = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::HORIZONTAL, 8);
        btn_row->set_halign(Gtk::Align::END);

        auto* ok_btn = Gtk::make_managed<Gtk::Button>("정상");
        ok_btn->signal_clicked().connect([this]() { set_status("ok"); });

        auto* warn_btn = Gtk::make_managed<Gtk::Button>("주의");
        warn_btn->signal_clicked().connect([this]() { set_status("warn"); });

        auto* err_btn = Gtk::make_managed<Gtk::Button>("오류");
        err_btn->add_css_class("destructive-action");
        err_btn->signal_clicked().connect([this]() { set_status("error"); });

        btn_row->append(*ok_btn);
        btn_row->append(*warn_btn);
        btn_row->append(*err_btn);

        root->append(card_);
        root->append(*btn_row);
        set_child(*root);
    }

private:
    void load_css() {
        auto provider = Gtk::CssProvider::create();
        const Glib::ustring css = R"(
            .status-card {
                border-radius: 12px;
                padding: 20px;
                border: 2px solid transparent;
                transition: background-color 200ms ease, border-color 200ms ease;
            }
            .status-card.is-ok {
                background-color: alpha(#2ec27e, 0.14);
                border-color: #2ec27e;
            }
            .status-card.is-warn {
                background-color: alpha(#e5a50a, 0.16);
                border-color: #e5a50a;
            }
            .status-card.is-error {
                background-color: alpha(#e01b24, 0.14);
                border-color: #e01b24;
            }
            #status-title {
                font-size: 18px;
                font-weight: bold;
            }
        )";

        // gtkmm 4.12+ 에서는 load_from_string(css) 권장
        provider->load_from_data(css);

        Gtk::StyleContext::add_provider_for_display(
            Gdk::Display::get_default(),
            provider,
            GTK_STYLE_PROVIDER_PRIORITY_APPLICATION);
    }

    void set_status(const std::string& state) {
        card_.remove_css_class("is-ok");
        card_.remove_css_class("is-warn");
        card_.remove_css_class("is-error");

        if (state == "ok") {
            card_.add_css_class("is-ok");
            status_title_.set_text("시스템 상태: 정상");
            status_desc_.set_text("모든 서비스가 안정적으로 동작하고 있습니다.");
        } else if (state == "warn") {
            card_.add_css_class("is-warn");
            status_title_.set_text("시스템 상태: 주의");
            status_desc_.set_text("메모리 사용량이 80%를 초과했습니다.");
        } else {
            card_.add_css_class("is-error");
            status_title_.set_text("시스템 상태: 오류");
            status_desc_.set_text("데이터베이스 연결이 끊어졌습니다.");
        }
    }

    Gtk::Box card_;
    Gtk::Label status_title_;
    Gtk::Label status_desc_;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.cssdemo");
    return app->make_window_and_run<CssDemoWindow>(argc, argv);
}
```

이 패턴처럼 **C++ 코드에는 색상을 직접 쓰지 않고 CSS 클래스(`is-ok`, `is-warn`, `is-error`)만 교체**하면, `transition` 애니메이션까지 자동으로 적용되며 디자인 변경 시 CSS만 수정하면 됩니다.

> **참고**: `gtkmm-4.0`에서 `widget.get_style_context()->add_class(...)`는 deprecated 되었으며, 위 예제처럼 `widget.add_css_class()`, `widget.remove_css_class()`, `widget.has_css_class()`를 직접 호출하는 것이 표준입니다. 또한 `GTK 4.12` 이상 환경에서 `load_from_data()`에 deprecated 경고가 뜨면 `load_from_string()`으로 교체하세요.

## 3. GTK 4 기본 테마가 제공하는 유용한 스타일 클래스

커스텀 CSS를 한 줄도 작성하지 않고도, 기본 Adwaita 테마가 제공하는 표준 CSS 클래스를 붙이는 것만으로 네이티브와 완전히 조화로운 UI를 만들 수 있습니다.

| 스타일 클래스 | 대상 위젯 | 시각 효과 |
| :--- | :--- | :--- |
| `suggested-action` | `Button` | 기본 강조 색상(보통 파란색)으로 주요 액션 강조 |
| `destructive-action` | `Button` | 삭제·초기화 등 위험한 작업을 빨간색으로 강조 |
| `flat` | `Button` | 평소에는 테두리와 배경이 투명하고 호버 시에만 표시 |
| `circular` | `Button` | 정원형 버튼 (아이콘 버튼이나 FAB에 적합) |
| `pill` | `Button` | 양 끝이 둥근 알약 모양 버튼 |
| `title-1` ~ `title-4` | `Label` | 제목 계층에 맞는 크기와 굵기 적용 |
| `heading` / `caption` | `Label` | 섹션 헤더 / 보조 설명 텍스트 스타일 |
| `dim-label` | `Label` | 약간 흐리게 표시되는 부가 정보 텍스트 |
| `monospace` | `Label`, `TextView` | 고정폭(등폭) 글꼴 적용 (코드, 로그에 유용) |
| `card` | `Box`, `Frame` 등 | 둥근 모서리와 얕은 그림자가 있는 카드 컨테이너 |

## 4. 라이트 모드와 다크 모드 대응

오늘날 데스크톱 앱은 사용자가 라이트 모드와 다크 모드 중 어느 것을 선택해도 읽기 좋아야 합니다.

### 4.1 하드코딩 색상 피하기

배경에 `#ffffff`, 글자에 `#000000`을 고정해 버리면 다크 모드에서 눈부신 흰 박스가 생기거나 글자가 아예 보이지 않게 됩니다. 대신 GTK 테마가 정의한 **명명된 색상(named color)**을 사용하거나, `alpha(@theme_fg_color, 0.08)`처럼 현재 테마 전경/배경색에 기반해 투명도를 조절하는 것이 안전합니다.

자주 쓰는 명명된 색상 변수는 다음과 같습니다.

- `@theme_bg_color`, `@theme_fg_color`: 기본 배경·전경 텍스트 색
- `@theme_base_color`, `@theme_text_color`: 입력란·뷰 배경·텍스트 색
- `@accent_bg_color`, `@accent_fg_color`: 강조 버튼 배경·텍스트 색
- `@error_color`, `@warning_color`, `@success_color`: 의미론적 상태 색

### 4.2 앱 내에서 다크 모드 토글하기

`Gtk::Settings::get_default()`를 사용하면 애플리케이션 수준에서 다크 테마 선호 여부를 즉시 전환할 수 있습니다.

```cpp
void set_dark_mode(bool enabled) {
    if (auto settings = Gtk::Settings::get_default()) {
        settings->property_gtk_application_prefer_dark_theme() = enabled;
    }
}
```

이 속성은 `Gio::Action`(7장)의 불리언 토글 액션과 결합하면 메뉴나 `HeaderBar` 스위치로 실시간 테마 전환 기능을 손쉽게 완성할 수 있습니다.

> **참고**: GNOME 42+ 환경에서 시스템의 글로벌 다크 모드 설정을 자동으로 따르면서 더 완성도 높은 모던 스타일링을 원한다면, 16장에서 소개할 `libadwaita`(`Adw::StyleManager`)를 사용하는 것이 표준입니다.

## 5. 아이콘 테마(`Gtk::IconTheme`) 활용하기

GTK 4 앱에서 아이콘은 PNG 파일 경로를 직접 지정하기보다 **아이콘 이름(icon name)**으로 참조합니다. 이렇게 하면 시스템 아이콘 테마와 라이트/다크 모드에 맞춰 색상과 해상도(SVG)가 자동으로 최적화됩니다.

### 5.1 Symbolic 아이콘과 Full-color 아이콘

- **Symbolic 아이콘** (`-symbolic` 접미사): 단색 SVG 아이콘으로, 버튼·헤더바·메뉴에 넣으면 라이트/다크 모드에 따라 글자색과 똑같은 색으로 자동 칠해집니다. 예: `document-open-symbolic`, `document-save-symbolic`, `edit-find-symbolic`, `window-close-symbolic`, `system-search-symbolic`.
- **Full-color 아이콘**: 컬러풀한 앱 아이콘, 파일 형식 아이콘 등. 예: `folder`, `text-x-generic`, `dialog-information`.

### 5.2 커스텀 아이콘 검색 경로 등록과 존재 확인

앱 전용 SVG 아이콘을 별도 디렉터리에 두었다면 `Gtk::IconTheme`에 검색 경로를 추가합니다.

```cpp
auto display = Gdk::Display::get_default();
auto icon_theme = Gtk::IconTheme::get_for_display(display);

// 앱 전용 아이콘 디렉터리 추가 (icons/hicolor/scalable/actions/... 구조 권장)
icon_theme->add_search_path("./assets/icons");

// 아이콘 존재 여부 확인 후 사용
if (icon_theme->has_icon("document-save-symbolic")) {
    save_btn->set_icon_name("document-save-symbolic");
} else {
    save_btn->set_label("저장");
}
```

## 6. 실시간 CSS 디버깅 팁: GTK 인스펙터

CSS 선택자가 의도대로 먹히지 않거나 어떤 노드 이름을 써야 할지 헷갈릴 때는 환경 변수 `GTK_DEBUG=interactive`로 앱을 실행해 보세요.

```bash
GTK_DEBUG=interactive ./my_gtk_app
```

실행하면 앱과 함께 **GTK Inspector** 창이 열리며, 여기에서:

1. 좌측 상단 과녁 아이콘으로 화면의 위젯을 클릭해 **정확한 CSS 노드 계층과 클래스**를 확인할 수 있습니다.
2. **CSS 탭**에 CSS 코드를 실시간으로 입력해 프로그램을 재컴파일하지 않고도 결과를 바로 볼 수 있습니다.
3. **Visual 탭**에서 라이트/다크 테마 전환, 텍스트 배율, HiDPI 스케일을 즉시 테스트할 수 있습니다.

## 7. 자주 하는 실수와 주의점

1. **CSS 문법 오류 무시**: CSS 문자열에 세미콜론(`;`)이나 괄호가 빠져도 앱은 죽지 않고 터미널에 `Gtk-WARNING`만 출력한 채 해당 규칙을 무시합니다. `parsing_error` 시그널(`provider->signal_parsing_error()`)을 연결해 두면 오류 위치를 바로 잡을 수 있습니다.
2. **일반 색상 하드코딩**: 다크 모드에서 글자가 안 보이는 가장 흔한 원인입니다. `alpha()`와 `@theme_*` 명명된 색상을 활용하세요.
3. **레이아웃 속성을 CSS에 작성**: `padding`, `margin`은 가능하지만 `flex`나 `position`은 GTK CSS에 없습니다. 위치와 크기 배분은 5장의 컨테이너 속성으로 해결하세요.

## 요약

- GTK 4는 `Gtk::CssProvider`와 `Gtk::StyleContext::add_provider_for_display()`를 통해 CSS 기반으로 위젯 외형을 제어합니다.
- C++ 코드에서는 `add_css_class()` / `remove_css_class()`로 상태 클래스만 전환하고 실제 색·테두리·전환 효과는 CSS에 분리합니다.
- `suggested-action`, `destructive-action`, `flat`, `dim-label`, `monospace`, `card` 등 기본 제공 클래스를 적극 활용하면 일관된 네이티브 디자인을 얻을 수 있습니다.
- 다크 모드 대응을 위해 하드코딩 색상을 피하고 `@theme_*` 명명된 색상과 `alpha()` 함수를 사용합니다.
- `Gtk::IconTheme`과 `-symbolic` 아이콘을 사용하면 테마·해상도에 맞춰 아이콘이 자동으로 적응합니다.

## 연습문제

1. **CSS 파싱 오류 감지**: `CssProvider::signal_parsing_error()`에 람다를 연결해, 일부러 잘못된 CSS를 넣었을 때 오류 줄 번호와 메시지가 콘솔에 출력되도록 만들어 보세요.
2. **실시간 다크 모드 토글**: 7장의 `add_action_bool("dark-mode", ...)`와 `Gtk::Settings::get_default()->property_gtk_application_prefer_dark_theme()`를 결합해, `HeaderBar` 스위치로 앱의 라이트/다크 모드를 즉시 전환해 보세요.
3. **외부 CSS 파일 로드**: 2.2절의 `CssDemoWindow`에서 인라인 문자열 대신 별도의 `style.css` 파일을 만들고 `provider->load_from_path("style.css")`로 불러오도록 수정해 보세요.
4. **표준 스타일 클래스 조합**: 하나의 `HeaderBar` 안에 `suggested-action`, `destructive-action`, `flat`, `circular` 클래스를 적용한 버튼들을 배치하고 시각적 차이를 비교해 보세요.
5. **GTK 인스펙터 실습**: `GTK_DEBUG=interactive`로 2.2절의 앱을 실행한 뒤, 인스펙터의 CSS 탭에서 `.status-card`의 `border-radius`와 `padding`을 실시간으로 변경해 보세요.

---

📖 [◀ 이전: 7장. 액션(Gio::Action), 메뉴와 단축키](ch07-액션메뉴와단축키.md) | [목차](00-목차.md) | [다음: 9장. GTK 4 이벤트 컨트롤러 모델 ▶](ch09-GTK4이벤트컨트롤러모델.md)
