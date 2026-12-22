# 13장. Cairo/DrawingArea 커스텀 드로잉

📖 [◀ 이전: 12장. Gtk::ColumnView와 정렬·필터](ch12-ColumnView와정렬필터.md) | [목차](00-목차.md) | [다음: 14장. Gtk::Builder와 UI XML 파일 ▶](ch14-GtkBuilder와UI파일.md)

---

지금까지는 `Gtk::Label`, `Gtk::Button`, `Gtk::ColumnView`처럼 GTK가 기본으로 제공하는 위젯을 조합해 사용자 인터페이스를 구성했습니다. 그러나 실무 애플리케이션을 만들다 보면 기본 위젯만으로는 표현하기 어려운 화면이 반드시 등장합니다. CPU 사용률 그래프, 오디오 파형, 지도 오버레이, 다이어그램 편집기, 사용자 정의 게이지나 진행률 링 같은 요소가 대표적입니다.

GTK 4에서는 이런 자유로운 2D 벡터 그래픽을 그릴 때 `Gtk::DrawingArea` 위젯과 **Cairo** 라이브러리를 조합합니다. 이 장에서는 `Gtk::DrawingArea`의 드로잉 콜백 구조, Cairo의 경로·색상·그라디언트·변환 행렬 API, Pango를 활용한 한글·유니코드 텍스트 렌더링, 그리고 `Glib::signal_timeout()`과 연동해 부드럽게 갱신되는 실시간 그래프 예제를 단계별로 살펴봅니다.

---

## 13.1 Gtk::DrawingArea와 드로잉 모델

### GTK 3에서 GTK 4로 달라진 점

GTK 3에서는 `signal_draw()` 시그널을 오버라이드하거나 연결해 그림을 그렸지만, GTK 4에서는 `Gtk::DrawingArea::set_draw_func()` 메서드로 드로잉 콜백을 등록합니다. GTK 4는 내부적으로 GSK(GTK Scene Kit)와 GPU 가속 렌더러(Vulkan, OpenGL)를 사용하며, `Gtk::DrawingArea`는 필요할 때마다 Cairo 컨텍스트를 생성해 콜백에 넘겨주고 그 결과를 텍스처 노드로 합성합니다.

이 구조에서 지켜야 할 핵심 원칙은 **상태와 렌더링의 분리**입니다. `on_draw()` 콜백 내부에서 데이터를 계산하거나 파일을 읽거나 네트워크를 기다려서는 안 됩니다. 렌더링에 필요한 데이터는 클래스 멤버 변수에 보관하고, 데이터가 바뀔 때 `queue_draw()`를 호출해 "다음 프레임에 다시 그려 달라"고 GTK에 요청합니다.

### 최소 예제: 기본 DrawingArea 구성

`Gtk::DrawingArea`의 크기를 지정할 때는 `set_content_width()`와 `set_content_height()`를 사용합니다. 이 메서드는 위젯이 자연스럽게 요구하는 최소 콘텐츠 크기를 설정하며, 레이아웃 컨테이너가 공간을 더 넓게 배분하면 콜백의 `width`, `height` 매개변수로 실제 할당된 크기가 전달됩니다.

```cpp
// main_basic_draw.cpp
#include <gtkmm.h>

class SimpleCanvas : public Gtk::DrawingArea {
public:
    SimpleCanvas() {
        set_content_width(400);
        set_content_height(260);
        set_draw_func(sigc::mem_fun(*this, &SimpleCanvas::on_draw));
    }

private:
    void on_draw(const Cairo::RefPtr<Cairo::Context>& cr,
                 int width, int height) {
        // 배경 채우기 (연한 슬레이트 회색)
        cr->set_source_rgb(0.95, 0.96, 0.98);
        cr->paint();

        // 중앙에 원 그리기
        const double cx = width / 2.0;
        const double cy = height / 2.0;
        const double radius = std::min(width, height) * 0.35;

        cr->arc(cx, cy, radius, 0.0, 2.0 * M_PI);
        cr->set_source_rgba(0.18, 0.50, 0.90, 0.85);
        cr->fill_preserve();  // 경로를 유지한 채 내부 채우기

        cr->set_source_rgb(0.08, 0.25, 0.55);
        cr->set_line_width(4.0);
        cr->stroke();         // 유지된 경로로 테두리 그리기
    }
};

class MainWindow : public Gtk::ApplicationWindow {
public:
    MainWindow() {
        set_title("Cairo 기본 드로잉");
        set_default_size(460, 320);

        canvas_.set_margin(16);
        canvas_.set_expand(true);
        set_child(canvas_);
    }

private:
    SimpleCanvas canvas_;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.cairo.basic");
    return app->make_window_and_run<MainWindow>(argc, argv);
}
```

위 코드에서 주목할 부분은 `fill_preserve()`와 `stroke()`의 조합입니다. 일반 `fill()`을 호출하면 현재 경로(path)가 소비되어 사라지므로, 같은 도형의 내부와 테두리를 모두 그리려면 `fill_preserve()`(또는 `stroke_preserve()`)를 사용해야 합니다.

> **참고**: GTK 4는 HiDPI(배율 2x 등) 디스플레이에서 Cairo 컨텍스트의 스케일을 자동으로 보정합니다. 따라서 콜백에 전달되는 `width`와 `height`는 물리 픽셀이 아니라 **논리 픽셀(logical pixel)** 기준이며, 일반 좌표로 그려도 고해상도 화면에서 선명하게 출력됩니다.

> **주의**: Windows(MSVC/MinGW) 환경에서 `M_PI`가 정의되어 있지 않다면 `<numbers>` 헤더의 `std::numbers::pi`(C++20)를 사용하는 것이 이식성 면에서 훨씬 안전합니다. 이 장의 이후 예제에서는 `std::numbers::pi`를 사용하겠습니다.

---

## 13.2 Cairo 좌표계, 경로, 스타일

Cairo는 상태 기계(state machine)처럼 동작합니다. 현재 색상, 선 두께, 변환 행렬, 경로 등이 컨텍스트 내부에 누적되므로, 그리기 순서를 잘못 관리하면 의도하지 않은 도형에 이전 스타일이 적용됩니다.

### 주요 Cairo 드로잉 연산 요약

| 범주 | 메서드 | 설명 |
| --- | --- | --- |
| 경로 시작/이동 | `begin_new_path()`, `move_to(x, y)` | 새 경로를 시작하거나 펜을 `(x, y)`로 이동 |
| 도형 경로 | `line_to`, `rectangle`, `arc`, `curve_to` | 직선, 사각형, 원호, 3차 베지어 곡선 추가 |
| 경로 닫기 | `close_path()` | 현재 점과 경로 시작점을 직선으로 연결 |
| 렌더링 | `stroke()`, `fill()`, `paint()`, `clip()` | 외곽선, 채우기, 전체 칠하기, 클리핑 영역 지정 |
| 경로 유지 렌더링 | `stroke_preserve()`, `fill_preserve()` | 경로를 지우지 않고 렌더링 |
| 스타일 | `set_source_rgba`, `set_line_width`, `set_dash` | 색상·투명도, 선 굵기, 점선 패턴 지정 |
| 상태 저장/복원 | `save()`, `restore()` | 현재 스타일·변환·클리핑을 스택에 저장/복원 |
| 좌표 변환 | `translate`, `scale`, `rotate` | 원점 이동, 확대/축소, 회전(라디안) |

### 선 끝 모양과 점선 패턴

선(line)의 미감은 끝 모양(`LineCap`)과 꺾임 모양(`LineJoin`), 그리고 점선(`set_dash`) 설정에서 결정됩니다.

```cpp
cr->set_line_cap(Cairo::Context::LineCap::ROUND);
cr->set_line_join(Cairo::Context::LineJoin::ROUND);
cr->set_line_width(3.0);

// 6px 선, 4px 간격의 점선 (오프셋 0.0)
std::vector<double> dashes = {6.0, 4.0};
cr->set_dash(dashes, 0.0);

cr->move_to(20.0, 80.0);
cr->line_to(width - 20.0, 80.0);
cr->stroke();

// 점선 해제: 빈 벡터 전달
cr->set_dash(std::vector<double>{}, 0.0);
```

### `save()` / `restore()`로 상태 격리하기

`translate()`, `rotate()`, `clip()` 등을 적용한 뒤 복원하지 않으면 뒤이어 그리는 모든 요소가 영향을 받습니다. 특정 도형을 변형해 그릴 때는 반드시 `save()`와 `restore()`로 감싸는 습관을 들이세요.

```cpp
void draw_rotated_rect(const Cairo::RefPtr<Cairo::Context>& cr,
                       double cx, double cy,
                       double w, double h,
                       double angle_rad) {
    cr->save();                  // 현재 상태 저장
    cr->translate(cx, cy);       // 회전 중심을 원점으로 이동
    cr->rotate(angle_rad);       // 라디안 단위 회전
    cr->rectangle(-w / 2.0, -h / 2.0, w, h);
    cr->set_source_rgba(0.92, 0.36, 0.28, 0.85);
    cr->fill();
    cr->restore();               // 변환과 색상 상태 복원
}
```

### 둥근 사각형 헬퍼 함수

Cairo에는 기본 `rounded_rectangle` 함수가 없으므로 네 모서리를 `arc()`로 이어 붙이는 작은 헬퍼 함수를 하나 두면 카드, 툴팁, 게이지 배경 등을 깔끔하게 그릴 수 있습니다.

```cpp
#include <numbers>

void add_rounded_rect_path(const Cairo::RefPtr<Cairo::Context>& cr,
                           double x, double y,
                           double w, double h,
                           double r) {
    const double radius = std::min({r, w / 2.0, h / 2.0});
    constexpr double pi = std::numbers::pi;

    cr->begin_new_sub_path();
    cr->arc(x + w - radius, y + radius, radius, -pi / 2.0, 0.0);
    cr->arc(x + w - radius, y + h - radius, radius, 0.0, pi / 2.0);
    cr->arc(x + radius, y + h - radius, radius, pi / 2.0, pi);
    cr->arc(x + radius, y + radius, radius, pi, 3.0 * pi / 2.0);
    cr->close_path();
}
```

---

## 13.3 그라디언트와 반투명 레이어

단색 채우기만으로도 기능적인 UI는 가능하지만, 선형·방사형 그라디언트(`Cairo::LinearGradient`, `Cairo::RadialGradient`)를 사용하면 그래프 아래쪽 영역이나 원형 게이지에 입체감과 가독성을 더할 수 있습니다.

```cpp
// 위에서 아래로 투명해지는 파란색 선형 그라디언트
auto gradient = Cairo::LinearGradient::create(0.0, padding_top, 0.0, height - padding_bottom);
gradient->add_color_stop_rgba(0.0, 0.16, 0.52, 0.96, 0.38);
gradient->add_color_stop_rgba(1.0, 0.16, 0.52, 0.96, 0.02);

cr->set_source(gradient);
cr->fill();
```

방사형 그라디언트는 두 개의 원(시작 원, 끝 원) 사이에서 색상을 보간합니다. 버튼 하이라이트나 상태 표시 LED 효과를 만들 때 유용합니다.

```cpp
auto radial = Cairo::RadialGradient::create(
    cx - r * 0.25, cy - r * 0.25, r * 0.1,  // 빛이 시작되는 안쪽 원
    cx,            cy,            r          // 바깥쪽 경계 원
);
radial->add_color_stop_rgba(0.0, 0.55, 0.92, 0.65, 1.0);
radial->add_color_stop_rgba(1.0, 0.12, 0.58, 0.32, 1.0);

cr->arc(cx, cy, r, 0.0, 2.0 * std::numbers::pi);
cr->set_source(radial);
cr->fill();
```

---

## 13.4 Pango로 한글·유니코드 텍스트 렌더링하기

Cairo 자체에도 `select_font_face()`와 `show_text()` 같은 텍스트 API가 있지만, 문서에서는 이를 "toy text API"라고 부릅니다. 한글, 이모지, 오른쪽에서 왼쪽으로 쓰는 언어(RTL), 글꼴 대체(fallback), 자동 줄바꿈 등을 제대로 처리하지 못하기 때문입니다.

GTK/gtkmm 환경에서 그래프 축 라벨이나 제목을 그릴 때는 반드시 **Pango**(`Pango::Layout`)를 사용해야 합니다. `Gtk::Widget::create_pango_layout()`을 사용하면 현재 위젯의 글꼴 컨텍스트와 DPI를 그대로 상속받습니다.

```cpp
void draw_text(const Cairo::RefPtr<Cairo::Context>& cr,
               Gtk::Widget& widget,
               const Glib::ustring& text,
               double x, double y,
               int font_size_pt = 10,
               bool right_align = false) {
    auto layout = widget.create_pango_layout(text);

    Pango::FontDescription font;
    font.set_family("Sans");
    font.set_weight(Pango::Weight::NORMAL);
    font.set_size(font_size_pt * PANGO_SCALE);
    layout->set_font_description(font);

    int text_w = 0;
    int text_h = 0;
    layout->get_pixel_size(text_w, text_h);

    const double draw_x = right_align ? (x - text_w) : x;
    const double draw_y = y - text_h / 2.0;

    cr->move_to(draw_x, draw_y);
    layout->show_in_cairo_context(cr);
}
```

주의할 점은 `font.set_size()`에 전달하는 단위가 포인트(pt)가 아니라 `PANGO_SCALE`(1024)을 곱한 값이라는 것입니다. 반대로 `get_pixel_size()`는 논리 픽셀 크기를 반환하므로, 이를 활용해 우측 정렬이나 중앙 정렬 좌표를 정확히 계산할 수 있습니다.

---

## 13.5 실전 예제: 실시간 메트릭 그래프

이제 지금까지 배운 내용을 모두 묶어 **실시간 CPU/메모리 스타일 시계열 그래프**를 만들어 보겠습니다. 핵심 구성은 다음과 같습니다.

1. `std::deque<double>`에 최근 60개의 샘플 값(0.0 ~ 100.0)을 보관합니다.
2. `Glib::signal_timeout().connect()`로 250ms마다 새 샘플을 추가하고 `queue_draw()`를 호출합니다.
3. `on_draw()`에서 배경, 수평 그리드 선, Pango Y축 라벨, 그라디언트 영역, 꺾은선, 최신 값 점을 순서대로 그립니다.
4. 창이 닫히거나 위젯이 소멸할 때 타이머 연결(`sigc::connection`)을 안전하게 해제합니다.

```cpp
// main_realtime_chart.cpp
#include <gtkmm.h>

#include <algorithm>
#include <cmath>
#include <deque>
#include <format>
#include <numbers>
#include <random>
#include <vector>

class LiveChart : public Gtk::DrawingArea {
public:
    LiveChart() {
        set_content_width(640);
        set_content_height(300);
        set_draw_func(sigc::mem_fun(*this, &LiveChart::on_draw));

        // 초기 샘플 60개를 0 근처 값으로 채움
        samples_.assign(kMaxSamples, 20.0);
    }

    void push_sample(double value) {
        const double clamped = std::clamp(value, 0.0, 100.0);
        if (samples_.size() >= kMaxSamples) {
            samples_.pop_front();
        }
        samples_.push_back(clamped);
        queue_draw();
    }

    void clear_samples() {
        samples_.assign(kMaxSamples, 0.0);
        queue_draw();
    }

private:
    static constexpr std::size_t kMaxSamples = 60;
    std::deque<double> samples_;

    void draw_label(const Cairo::RefPtr<Cairo::Context>& cr,
                    const Glib::ustring& text,
                    double x, double y,
                    bool right_align,
                    int size_pt = 9) {
        auto layout = create_pango_layout(text);
        Pango::FontDescription desc;
        desc.set_family("Sans");
        desc.set_size(size_pt * PANGO_SCALE);
        layout->set_font_description(desc);

        int tw = 0;
        int th = 0;
        layout->get_pixel_size(tw, th);
        cr->move_to(right_align ? x - tw : x, y - th / 2.0);
        layout->show_in_cairo_context(cr);
    }

    void on_draw(const Cairo::RefPtr<Cairo::Context>& cr,
                 int width, int height) {
        constexpr double pad_left = 48.0;
        constexpr double pad_right = 18.0;
        constexpr double pad_top = 34.0;
        constexpr double pad_bottom = 26.0;

        const double plot_w = std::max(1.0, width - pad_left - pad_right);
        const double plot_h = std::max(1.0, height - pad_top - pad_bottom);

        // 1) 다크 카드 배경
        cr->set_source_rgb(0.11, 0.13, 0.17);
        cr->paint();

        // 2) 제목 및 현재 값 표시
        const double latest = samples_.empty() ? 0.0 : samples_.back();
        cr->set_source_rgb(0.92, 0.94, 0.97);
        draw_label(cr, "시스템 부하 (실시간)", pad_left, 17.0, false, 11);

        cr->set_source_rgb(0.36, 0.72, 1.0);
        draw_label(cr, std::format("현재: {:.1f}%", latest),
                   width - pad_right, 17.0, true, 10);

        // 3) 수평 그리드 & Y축 라벨 (0, 25, 50, 75, 100)
        cr->set_line_width(1.0);
        const std::vector<double> dashes = {3.0, 4.0};
        for (int pct = 0; pct <= 100; pct += 25) {
            const double y = pad_top + plot_h * (1.0 - pct / 100.0);

            cr->set_source_rgba(0.65, 0.72, 0.82, 0.25);
            cr->set_dash(dashes, 0.0);
            cr->move_to(pad_left, y);
            cr->line_to(pad_left + plot_w, y);
            cr->stroke();

            cr->set_dash(std::vector<double>{}, 0.0);
            cr->set_source_rgba(0.76, 0.81, 0.88, 0.9);
            draw_label(cr, std::format("{}%", pct), pad_left - 8.0, y, true, 9);
        }

        if (samples_.size() < 2) {
            return;
        }

        const double step_x = plot_w / static_cast<double>(kMaxSamples - 1);
        auto point_for = [&](std::size_t i) -> std::pair<double, double> {
            const double x = pad_left + static_cast<double>(i) * step_x;
            const double y = pad_top + plot_h * (1.0 - samples_[i] / 100.0);
            return {x, y};
        };

        // 4) 영역 그라디언트 채우기
        auto grad = Cairo::LinearGradient::create(0.0, pad_top, 0.0, pad_top + plot_h);
        grad->add_color_stop_rgba(0.0, 0.22, 0.64, 1.0, 0.42);
        grad->add_color_stop_rgba(1.0, 0.22, 0.64, 1.0, 0.02);

        cr->begin_new_path();
        cr->move_to(pad_left, pad_top + plot_h);
        for (std::size_t i = 0; i < samples_.size(); ++i) {
            auto [x, y] = point_for(i);
            cr->line_to(x, y);
        }
        auto [last_x, last_y] = point_for(samples_.size() - 1);
        cr->line_to(last_x, pad_top + plot_h);
        cr->close_path();
        cr->set_source(grad);
        cr->fill();

        // 5) 꺾은선 스트로크
        cr->set_line_cap(Cairo::Context::LineCap::ROUND);
        cr->set_line_join(Cairo::Context::LineJoin::ROUND);
        cr->set_line_width(2.5);
        cr->set_source_rgb(0.32, 0.72, 1.0);

        auto [first_x, first_y] = point_for(0);
        cr->move_to(first_x, first_y);
        for (std::size_t i = 1; i < samples_.size(); ++i) {
            auto [x, y] = point_for(i);
            cr->line_to(x, y);
        }
        cr->stroke();

        // 6) 최신 데이터 포인트 강조 원
        cr->arc(last_x, last_y, 4.5, 0.0, 2.0 * std::numbers::pi);
        cr->set_source_rgb(1.0, 1.0, 1.0);
        cr->fill_preserve();
        cr->set_source_rgb(0.18, 0.56, 0.96);
        cr->set_line_width(2.0);
        cr->stroke();
    }
};

class ChartWindow : public Gtk::ApplicationWindow {
public:
    ChartWindow() {
        set_title("실시간 Cairo 그래프");
        set_default_size(720, 400);

        auto root = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 10);
        root->set_margin(12);

        chart_.set_expand(true);
        root->append(chart_);

        auto controls = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::HORIZONTAL, 8);
        controls->set_halign(Gtk::Align::END);

        toggle_btn_.set_label("일시정지");
        toggle_btn_.signal_clicked().connect([this]() {
            running_ = !running_;
            toggle_btn_.set_label(running_ ? "일시정지" : "재개");
        });

        auto clear_btn = Gtk::make_managed<Gtk::Button>("초기화");
        clear_btn->signal_clicked().connect([this]() {
            chart_.clear_samples();
        });

        controls->append(toggle_btn_);
        controls->append(*clear_btn);
        root->append(*controls);

        set_child(*root);

        // 250ms마다 가상의 메트릭 샘플 생성
        timer_conn_ = Glib::signal_timeout().connect(
            [this]() -> bool {
                if (running_) {
                    phase_ += 0.35;
                    std::normal_distribution<double> noise(0.0, 5.0);
                    const double wave = 50.0 + 25.0 * std::sin(phase_) + noise(rng_);
                    chart_.push_sample(wave);
                }
                return true;  // true 반환 시 타이머 계속 실행
            },
            250
        );
    }

    ~ChartWindow() override {
        timer_conn_.disconnect();
    }

private:
    LiveChart chart_;
    Gtk::Button toggle_btn_;
    sigc::connection timer_conn_;
    bool running_ = true;
    double phase_ = 0.0;
    std::mt19937 rng_{std::random_device{}()};
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.cairo.chart");
    return app->make_window_and_run<ChartWindow>(argc, argv);
}
```

### 성능과 확장성 팁

- **부분 갱신은 불가능, 프레임 전체 재드로잉이 기본**: GTK 4의 `queue_draw()`는 위젯 전체를 다시 그립니다. 수천 개의 정적 배경 요소를 매 프레임 계산해야 한다면 `Cairo::ImageSurface`에 미리 캐싱한 뒤 `cr->set_source(surface, 0, 0); cr->paint();`로 복사하는 기법이 효과적입니다.
- **고성능 GPU 렌더링이 필요할 때**: 60fps 이상의 복잡한 애니메이션이나 셰이더 효과가 필요하다면 `Gtk::GLArea` 또는 `Gtk::Widget::snapshot_vfunc()`와 `Gsk` 렌더 노드를 검토하는 것이 좋습니다.
- **상호작용 추가**: `Gtk::DrawingArea`는 `Gtk::GestureClick`이나 `Gtk::EventControllerMotion`을 `add_controller()`로 붙이기만 하면 마우스 호버 툴팁이나 클릭 선택을 쉽게 구현할 수 있습니다.

---

## 요약

- GTK 4의 커스텀 드로잉은 `Gtk::DrawingArea`와 `set_draw_func()` 콜백을 중심으로 동작하며, 상태 갱신 후 `queue_draw()`를 호출해 다시 그리기를 요청합니다.
- Cairo는 경로 기반 상태 기계입니다. 테두리와 채우기를 함께 그리려면 `fill_preserve()`/`stroke_preserve()`를, 좌표 변환과 스타일을 격리하려면 `save()`/`restore()`를 사용합니다.
- `Cairo::LinearGradient`와 `Cairo::RadialGradient`를 이용하면 입체감 있는 영역과 강조 효과를 손쉽게 표현할 수 있습니다.
- 한글과 다국어 텍스트는 Cairo의 기본 텍스트 함수 대신 `create_pango_layout()`과 `show_in_cairo_context()`를 사용해 렌더링해야 합니다.
- `Glib::signal_timeout()`과 `std::deque`를 조합하면 실시간 시계열 그래프를 안정적으로 구현할 수 있으며, 소멸자에서 `sigc::connection::disconnect()`를 호출하는 것이 안전합니다.

---

## 연습문제

1. **원형 게이지(Gauge) 위젯 만들기**: `0.0`~`100.0` 사이의 값을 받아 배경 트랙 원호(회색)와 진행률 원호(값에 따라 초록/주황/빨강으로 변화), 그리고 중앙의 퍼센트 텍스트(Pango)를 그리는 `CircularGauge` 클래스를 작성해 보세요.
2. **마우스 호버 값 표시**: 13.5절의 `LiveChart`에 `Gtk::EventControllerMotion`을 연결해, 마우스 커서가 그래프 위를 움직일 때 가장 가까운 샘플의 세로 기준선과 해당 값의 툴팁 박스를 함께 그려 보세요.
3. **둥근 모서리와 클리핑**: `add_rounded_rect_path()`로 경로를 만든 뒤 `cr->clip()`을 적용하고, 그 안에 대각선 스트라이프 패턴과 그라디언트를 채워 둥근 카드 배너를 만들어 보세요.
4. **이중 계열 그래프 확장**: `LiveChart`가 CPU 사용률과 메모리 사용률 두 개의 `std::deque<double>`을 동시에 보관해 서로 다른 색상(예: 파랑, 초록)과 범례(legend)로 함께 그리도록 확장해 보세요.
5. **캐싱 성능 실험**: 배경 그리드와 축 라벨을 `Cairo::ImageSurface::create(Cairo::Surface::Format::ARGB32, width, height)`에 미리 그려 두고, 크기가 바뀔 때만(`on_resize` 또는 이전 `width`/`height` 비교) 캐시를 재생성하도록 `LiveChart`를 최적화해 보세요.

---

📖 [◀ 이전: 12장. Gtk::ColumnView와 정렬·필터](ch12-ColumnView와정렬필터.md) | [목차](00-목차.md) | [다음: 14장. Gtk::Builder와 UI XML 파일 ▶](ch14-GtkBuilder와UI파일.md)
