# 16장. 설정 저장, 파일 I/O와 libadwaita 개요

📖 [◀ 이전: 15장. 멀티스레딩과 Glib::Dispatcher](ch15-멀티스레딩과GlibDispatcher.md) | [목차](00-목차.md) | [다음: 17장. 디버깅, 테스트와 패키징 ▶](ch17-디버깅테스트와패키징.md)

---

데스크톱 애플리케이션이 사용자의 창 크기, 최근 열어 본 파일 목록, 테마 선호도, 자동 새로고침 주기 같은 상태를 기억하지 못한다면 매번 실행할 때마다 처음부터 다시 설정해야 하는 불편함이 생깁니다. 이번 장에서는 GTK 4와 `gtkmm-4.0` 생태계에서 설정을 저장하고 불러오는 세 가지 대표 방식(`Glib::KeyFile`, `Gio::Settings`, JSON 파일)과 `Gio::File` 기반의 파일 I/O 패턴, 그리고 현대적인 GNOME 앱 디자인 시스템인 `libadwaita` 연동 개요를 살펴봅니다.

---

## 16.1 설정 저장 방식 선택 기준

리눅스와 크로스플랫폼 데스크톱 앱에서는 목적과 배포 환경에 따라 설정 저장 메커니즘을 선택합니다. 다음 표는 세 가지 대표 방식의 특징을 비교한 것입니다.

| 방식 | 저장 형식 / 백엔드 | 스키마 필요 여부 | 크로스플랫폼 편의성 | 적합한 용도 |
| --- | --- | --- | --- | --- |
| `Glib::KeyFile` | INI 스타일 텍스트 파일 | 불필요 | 매우 높음 | 중소규모 앱, 설정 파일 직접 편집 필요 시 |
| `Gio::Settings` | dconf(Linux) / 레지스트리(Windows) 등 | GSchema XML 필수 | 보통(컴파일·설치 필요) | GNOME 표준 데스크톱 앱, 시스템 통합 설정 |
| JSON (`nlohmann/json` 등) | 구조화된 JSON 파일 | 불필요 | 매우 높음 | 중첩 구조, 목록, 직렬화가 많은 설정 |

어느 방식을 선택하든 설정 파일의 경로는 하드코딩하지 않고 XDG 기본 디렉터리 표준을 따르는 것이 원칙입니다. `glibmm`은 이를 위해 `Glib::get_user_config_dir()`(`~/.config`), `Glib::get_user_data_dir()`(`~/.local/share`), `Glib::get_user_cache_dir()`(`~/.cache`)를 제공합니다.

---

## 16.2 Glib::KeyFile로 INI 설정 관리하기

`Glib::KeyFile`은 별도의 외부 라이브러리나 스키마 컴파일 없이도 바로 사용할 수 있는 내장 설정 파서입니다. 그룹(`[window]`), 키(`width`), 값(`1024`) 구조의 단순하고 사람이 읽기 쉬운 파일을 다룰 때 가장 깔끔합니다.

```cpp
#include <glibmm/keyfile.h>
#include <glibmm/miscutils.h>
#include <glibmm/fileutils.h>

#include <filesystem>
#include <iostream>
#include <string>

namespace fs = std::filesystem;

struct AppConfig {
    int window_width = 1024;
    int window_height = 680;
    bool dark_mode = false;
    bool auto_scroll = true;
    std::string last_directory;
};

class ConfigStore {
public:
    explicit ConfigStore(const std::string& app_id)
        : config_path_(fs::path(Glib::get_user_config_dir()) / app_id / "settings.ini") {}

    AppConfig load() const {
        AppConfig cfg;
        if (!fs::exists(config_path_)) {
            return cfg;
        }

        Glib::KeyFile keyfile;
        try {
            keyfile.load_from_file(config_path_.string());

            if (keyfile.has_group("window")) {
                if (keyfile.has_key("window", "width")) {
                    cfg.window_width = keyfile.get_integer("window", "width");
                }
                if (keyfile.has_key("window", "height")) {
                    cfg.window_height = keyfile.get_integer("window", "height");
                }
                if (keyfile.has_key("window", "dark_mode")) {
                    cfg.dark_mode = keyfile.get_boolean("window", "dark_mode");
                }
            }
            if (keyfile.has_group("viewer")) {
                if (keyfile.has_key("viewer", "auto_scroll")) {
                    cfg.auto_scroll = keyfile.get_boolean("viewer", "auto_scroll");
                }
                if (keyfile.has_key("viewer", "last_directory")) {
                    cfg.last_directory = keyfile.get_string("viewer", "last_directory");
                }
            }
        } catch (const Glib::Error& ex) {
            std::cerr << "설정 파일 읽기 실패: " << ex.what() << '\n';
        }
        return cfg;
    }

    bool save(const AppConfig& cfg) const {
        Glib::KeyFile keyfile;
        keyfile.set_integer("window", "width", cfg.window_width);
        keyfile.set_integer("window", "height", cfg.window_height);
        keyfile.set_boolean("window", "dark_mode", cfg.dark_mode);
        keyfile.set_boolean("viewer", "auto_scroll", cfg.auto_scroll);
        keyfile.set_string("viewer", "last_directory", cfg.last_directory);

        try {
            fs::create_directories(config_path_.parent_path());
            keyfile.save_to_file(config_path_.string());
            return true;
        } catch (const std::exception& ex) {
            std::cerr << "설정 파일 저장 실패: " << ex.what() << '\n';
            return false;
        }
    }

    const fs::path& path() const noexcept { return config_path_; }

private:
    fs::path config_path_;
};
```

> **참고**: `Glib::KeyFile::save_to_file()`은 내부적으로 임시 파일에 쓴 뒤 원자적으로 교체하므로, 저장 도중 앱이 비정상 종료되어도 기존 설정 파일이 빈 파일로 깨질 위험을 줄여 줍니다. 다만 상위 디렉터리가 없으면 예외가 발생하므로 `std::filesystem::create_directories()`로 미리 생성해야 합니다.

GTK 창(`Gtk::Window`)을 닫을 때(`signal_close_request()`) 현재 창 크기를 저장하고, 생성자에서 이를 복원하는 흐름은 매우 흔한 패턴입니다.

```cpp
// 생성자 내부
cfg_ = config_store_.load();
set_default_size(cfg_.window_width, cfg_.window_height);

// 창 닫기 시그널 연결
signal_close_request().connect([this]() {
    int width = 0;
    int height = 0;
    get_default_size(width, height);
    if (width > 0 && height > 0) {
        cfg_.window_width = width;
        cfg_.window_height = height;
    }
    config_store_.save(cfg_);
    return false; // false를 반환해야 창이 정상적으로 닫힘
}, false);
```

---

## 16.3 Gio::Settings와 GSchema 활용

GNOME 데스크톱 표준을 따르는 앱에서는 `Gio::Settings`를 사용합니다. `Gio::Settings`는 타입 안전한 키 관리, 기본값 자동 복원, 변경 알림 시그널(`signal_changed()`), 그리고 위젯 속성과의 양방향 바인딩(`bind()`)까지 지원합니다.

### GSchema XML 정의

먼저 `data/com.example.LogViewer.gschema.xml` 같은 스키마 파일을 작성합니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schemalist>
  <schema id="com.example.LogViewer" path="/com/example/LogViewer/">
    <key name="window-width" type="i">
      <default>1024</default>
      <summary>기본 창 너비</summary>
    </key>
    <key name="window-height" type="i">
      <default>680</default>
      <summary>기본 창 높이</summary>
    </key>
    <key name="auto-scroll" type="b">
      <default>true</default>
      <summary>새 로그가 추가될 때 자동 스크롤</summary>
    </key>
    <key name="font-family" type="s">
      <default>'Monospace'</default>
      <summary>로그 표시용 고정폭 글꼴</summary>
    </key>
  </schema>
</schemalist>
```

개발 환경에서 이 스키마를 컴파일하려면 `glib-compile-schemas` 명령을 실행합니다.

```bash
glib-compile-schemas data/
GSETTINGS_SCHEMA_DIR=data/ ./build/log_viewer
```

`GSETTINGS_SCHEMA_DIR` 환경 변수를 지정하지 않으면 스키마를 찾지 못해 앱이 즉시 종료(abort)되므로, 개발 시 빌드 디렉터리에 스키마를 컴파일하거나 설치 경로(`$PREFIX/share/glib-2.0/schemas`)에 함께 설치해야 합니다.

### C++20에서 Gio::Settings 읽기·쓰기·바인딩

```cpp
#include <giomm/settings.h>
#include <gtkmm/checkbutton.h>

class PreferencesBridge {
public:
    explicit PreferencesBridge(Gtk::CheckButton& auto_scroll_check)
        : settings_(Gio::Settings::create("com.example.LogViewer")) {

        // 위젯의 active 속성과 설정 키를 양방향 바인딩
        settings_->bind("auto-scroll", auto_scroll_check.property_active());

        // 특정 키 변경 감지
        settings_->signal_changed("font-family").connect([this](const Glib::ustring& key) {
            auto font = settings_->get_string(key);
            apply_font(font);
        });
    }

    int window_width() const { return settings_->get_int("window-width"); }
    int window_height() const { return settings_->get_int("window-height"); }

    void set_window_size(int w, int h) {
        settings_->set_int("window-width", w);
        settings_->set_int("window-height", h);
    }

private:
    void apply_font(const Glib::ustring& font) {
        // CSS Provider 등을 통해 글꼴 갱신
        (void)font;
    }

    Glib::RefPtr<Gio::Settings> settings_;
};
```

> **주의**: `Gio::Settings::create("com.example.LogViewer")`는 해당 ID의 스키마가 시스템이나 `GSETTINGS_SCHEMA_DIR`에 존재하지 않으면 런타임에 치명적 오류(`GLib-GIO-ERROR`)를 발생시킵니다. 방어적으로 작성하려면 `Gio::SettingsSchemaSource::get_default()->lookup(schema_id, true)`로 스키마 존재 여부를 먼저 확인한 뒤 `create()`를 호출하는 것이 안전합니다.

---

## 16.4 JSON 파일 기반 설정 저장

중첩된 객체나 최근 파일 목록(`std::vector<RecentFile>`)처럼 계층적인 데이터를 저장할 때는 JSON 형식이 INI보다 훨씬 표현력이 뛰어납니다. C++20 프로젝트에서는 헤더 전용 라이브러리인 `nlohmann/json`을 가장 널리 사용합니다.

```cpp
#include <glibmm/miscutils.h>
#include <nlohmann/json.hpp>

#include <filesystem>
#include <fstream>
#include <string>
#include <vector>

namespace fs = std::filesystem;
using json = nlohmann::json;

struct FilterPreset {
    std::string name;
    std::string keyword;
    bool case_sensitive = false;
};

NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE_WITH_DEFAULT(
    FilterPreset, name, keyword, case_sensitive
)

struct WorkspaceState {
    std::vector<std::string> recent_files;
    std::vector<FilterPreset> presets;
};

NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE_WITH_DEFAULT(
    WorkspaceState, recent_files, presets
)

WorkspaceState load_workspace(const std::string& app_id) {
    fs::path path = fs::path(Glib::get_user_config_dir()) / app_id / "workspace.json";
    if (!fs::exists(path)) {
        return {};
    }
    try {
        std::ifstream ifs(path);
        json doc = json::parse(ifs);
        return doc.get<WorkspaceState>();
    } catch (const std::exception&) {
        // 손상된 설정 파일로 인해 앱 실행이 막히지 않도록 기본값 복귀
        return {};
    }
}

void save_workspace(const std::string& app_id, const WorkspaceState& state) {
    fs::path path = fs::path(Glib::get_user_config_dir()) / app_id / "workspace.json";
    fs::create_directories(path.parent_path());

    fs::path tmp = path;
    tmp += ".tmp";

    {
        std::ofstream ofs(tmp);
        json doc = state;
        ofs << doc.dump(2) << '\n';
    }
    fs::rename(tmp, path);
}
```

`NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE_WITH_DEFAULT` 매크로를 사용하면 새 필드를 추가해도 구버전 JSON 파일을 읽을 때 예외가 발생하지 않고 기본값으로 채워집니다. 또한 임시 파일(`.tmp`)에 기록한 뒤 `fs::rename()`으로 덮어쓰는 원자적 교체 패턴을 적용해 파일 손상을 예방할 수 있습니다.

---

## 16.5 Gio::File을 이용한 파일 I/O

C++ 표준 `<fstream>`만으로도 로컬 파일은 충분히 다룰 수 있지만, GTK 4의 `Gtk::FileDialog`가 반환하는 객체가 `Glib::RefPtr<Gio::File>`이기 때문에 `Gio::File`의 기본 API를 알아 두면 UI와 자연스럽게 연결됩니다. 특히 URI(`file://`, `sftp://`, GVfs 가상 파일시스템)를 그대로 다룰 수 있고, UI 스레드를 멈추지 않는 비동기 I/O를 제공한다는 점이 장점입니다.

### 비동기 파일 읽기 예제

```cpp
#include <giomm/file.h>
#include <iostream>
#include <string>

void load_text_file_async(
    const Glib::RefPtr<Gio::File>& file,
    std::function<void(std::string)> on_success,
    std::function<void(std::string)> on_error) {

    file->load_contents_async(
        [file, on_success = std::move(on_success), on_error = std::move(on_error)]
        (const Glib::RefPtr<Gio::AsyncResult>& result) {
            try {
                char* raw_contents = nullptr;
                gsize length = 0;
                std::string etag;

                if (file->load_contents_finish(result, raw_contents, length, etag)) {
                    std::string text(raw_contents, length);
                    g_free(raw_contents);
                    on_success(std::move(text));
                } else {
                    on_error("파일 내용을 읽지 못했습니다.");
                }
            } catch (const Glib::Error& ex) {
                on_error(ex.what());
            }
        });
}
```

### 비동기 파일 쓰기 예제

```cpp
#include <giomm/file.h>
#include <functional>
#include <string>

void save_text_file_async(
    const Glib::RefPtr<Gio::File>& file,
    std::string contents,
    std::function<void()> on_success,
    std::function<void(std::string)> on_error) {

    // contents 버퍼가 비동기 작업 완료까지 살아 있도록 shared_ptr로 캡처
    auto buffer = std::make_shared<std::string>(std::move(contents));

    file->replace_contents_async(
        *buffer,
        "",        // 기존 etag 검사 생략
        false,     // 백업 파일(~) 생성 여부
        Gio::File::CreateFlags::REPLACE_DESTINATION,
        [file, buffer, on_success = std::move(on_success), on_error = std::move(on_error)]
        (const Glib::RefPtr<Gio::AsyncResult>& result) {
            try {
                file->replace_contents_finish(result);
                on_success();
            } catch (const Glib::Error& ex) {
                on_error(ex.what());
            }
        });
}
```

`replace_contents_async()`는 완료 콜백이 호출될 때까지 입력 문자열 버퍼가 유효해야 하므로, `std::shared_ptr<std::string>`으로 람다에 캡처해 수명을 보장하는 것이 중요합니다. 또한 수십~수백 MB 이상의 대용량 로그 파일은 전체를 한 번에 메모리에 올리는 `load_contents_async()` 대신, 15장에서 다룬 `std::jthread` + `std::ifstream` 스트리밍 읽기 또는 `Gio::File::read_async()`를 사용해야 합니다.

---

## 16.6 libadwaita와 GNOME HIG 개요

순수 GTK 4만 사용해도 훌륭한 데스크톱 앱을 만들 수 있지만, 최신 GNOME 데스크톱의 일관된 디자인 언어(GNOME Human Interface Guidelines, HIG)를 그대로 따르고 싶다면 **libadwaita**를 함께 검토할 수 있습니다.

`libadwaita`는 GTK 4 위에 구축된 위젯 및 스타일 라이브러리로, 다음과 같은 기능을 제공합니다.

- **현대적인 적응형(Adaptive) 위젯**: 창 너비에 따라 사이드바를 자동으로 접거나 펼치는 `AdwOverlaySplitView`, `AdwNavigationSplitView`
- **통합 헤더/툴바 레이아웃**: `AdwToolbarView`, `AdwHeaderBar`
- **표준화된 설정 창**: `AdwPreferencesDialog`, `AdwPreferencesPage`, `AdwPreferencesGroup`, `AdwActionRow`, `AdwSwitchRow`
- **시스템 다크 모드·강조색 자동 연동**: `AdwStyleManager`가 데스크톱의 색 스킴 변경을 실시간으로 반영
- **토스트 알림**: `AdwToastOverlay`와 `AdwToast`로 비침습적 상태 알림 표시

### gtkmm-4.0 환경에서 libadwaita 사용 시 알아 둘 점

`libadwaita`는 기본적으로 C API(`libadwaita-1`)로 배포됩니다. 공식 C++ 래퍼인 `libadwaitamm`은 생태계가 아직 성숙하지 않아 배포판 패키지에서 쉽게 찾기 어려운 경우가 많습니다. 따라서 `gtkmm-4.0` 프로젝트에서는 보통 다음 두 가지 전략 중 하나를 선택합니다.

1. **순수 gtkmm-4.0 + 커스텀 CSS (권장 입문 경로)**: Windows/macOS 등 비-GNOME 환경까지 고려하거나 의존성을 단순하게 유지할 때 적합합니다.
2. **gtkmm-4.0 + C API 혼용 (`adwaita.h`)**: `Glib::wrap()`으로 C 위젯을 `gtkmm` 위젯처럼 다루거나, 초기화 시점에 `adw_init()`을 호출해 Adwaita 스타일만 적용합니다.

```cpp
// libadwaita 스타일 매니저만 C API로 호출하는 최소 예시
#include <adwaita.h>
#include <gtkmm/application.h>

int main(int argc, char* argv[]) {
    adw_init();

    // 시스템 색 스킴 선호도 반영 (기본값: ADW_COLOR_SCHEME_DEFAULT)
    AdwStyleManager* style_mgr = adw_style_manager_get_default();
    adw_style_manager_set_color_scheme(style_mgr, ADW_COLOR_SCHEME_PREFER_DARK);

    auto app = Gtk::Application::create("com.example.AdwHybrid");
    // 이후 gtkmm-4.0 위젯 생성 및 실행
    return app->run(argc, argv);
}
```

CMake에서는 `pkg_check_modules(ADWAITA REQUIRED libadwaita-1)`을 추가해 링크합니다. 다만 `adw_init()`을 사용하면 `AdwApplication`을 직접 상속할 때와 달리 일부 GNOME 포털 통합 기능은 수동으로 챙겨야 하므로, 완전한 libadwaita 앱을 목표로 한다면 Meson + C 또는 Vala/Rust(`relm4`, `gtk4-rs`)와 비교해 프로젝트 성격을 결정하는 것이 좋습니다.

---

## 요약

- 설정 저장은 단순 INI 파일(`Glib::KeyFile`), GNOME 표준 스키마(`Gio::Settings`), 계층적 구조(`nlohmann/json`) 중에서 앱의 규모와 배포 환경에 맞게 선택합니다.
- 설정 파일 경로는 `Glib::get_user_config_dir()` 같은 XDG 표준 경로 함수를 사용하고, 저장 시에는 임시 파일 작성 후 교체하는 원자적 쓰기를 권장합니다.
- `Gio::Settings`는 `GSchema` XML 컴파일과 `GSETTINGS_SCHEMA_DIR` 설정이 필요하며, `bind()`로 위젯 속성과 쉽게 양방향 연동됩니다.
- `Gio::File`의 `load_contents_async()` / `replace_contents_async()`는 UI 스레드를 블로킹하지 않는 비동기 파일 I/O를 제공하지만, 대용량 파일은 스트리밍으로 처리해야 합니다.
- `libadwaita`는 GNOME HIG 기반의 현대적 위젯과 다크 모드 통합을 제공하며, `gtkmm-4.0`에서는 순수 GTK 4 + CSS로 가볍게 구성하거나 C API를 부분 혼용하는 방식을 주로 사용합니다.

---

## 연습문제

1. `ConfigStore` 클래스를 확장하여 최근 열어 본 파일 목록(`recent_files`, 최대 5개)을 `Glib::KeyFile::set_string_list()`와 `get_string_list()`로 저장하고 복원하는 코드를 작성해 보세요.
2. `Gio::Settings`를 사용할 때 스키마가 설치되지 않은 환경에서 앱이 크래시하지 않도록 `Gio::SettingsSchemaSource`로 사전 점검한 뒤 `Glib::KeyFile`로 폴백(fallback)하는 어댑터를 설계해 보세요.
3. `load_text_file_async()` 함수에 `Gio::Cancellable`을 추가하여, 사용자가 파일 열기를 도중에 취소하거나 새 파일을 선택했을 때 이전 비동기 읽기를 중단하도록 개선해 보세요.
4. `WorkspaceState` JSON 파일이 수동 편집 실수로 문법 오류를 포함하게 된 경우, 기존 파일을 `.bak`으로 백업하고 사용자에게 알림(10장의 `Gtk::AlertDialog`)을 띄우는 흐름을 구현해 보세요.
5. `libadwaita`의 `AdwToastOverlay`와 `AdwPreferencesDialog`에 해당하는 UI를 순수 `gtkmm-4.0` 위젯(`Gtk::Overlay`, `Gtk::Revealer`, `Gtk::Window`, `Gtk::ListBox`)만으로 구성할 때 어떤 장단점이 있는지 정리해 보세요.

---

📖 [◀ 이전: 15장. 멀티스레딩과 Glib::Dispatcher](ch15-멀티스레딩과GlibDispatcher.md) | [목차](00-목차.md) | [다음: 17장. 디버깅, 테스트와 패키징 ▶](ch17-디버깅테스트와패키징.md)
