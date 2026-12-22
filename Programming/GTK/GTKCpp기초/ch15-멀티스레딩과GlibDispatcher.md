# 15장. 멀티스레딩과 Glib::Dispatcher

📖 [◀ 이전: 14장. Gtk::Builder와 UI XML 파일](ch14-GtkBuilder와UI파일.md) | [목차](00-목차.md) | [다음: 16장. 설정 저장, 파일 I/O와 libadwaita 개요 ▶](ch16-설정저장파일IO와libadwaita개요.md)

---

버튼 클릭 시그널 핸들러 안에서 수 초가 걸리는 파일 해시 계산, 대량 로그 파싱, 네트워크 요청 등을 직접 실행하면 어떤 일이 벌어질까요? GTK의 메인 이벤트 루프가 그 함수가 끝날 때까지 멈추기 때문에 화면이 다시 그려지지 않고, 마우스 클릭이 무시되며, 데스크톱 환경은 "응답 없음" 경고를 띄웁니다.

GUI 프로그래밍에서 응답성을 지키는 해법은 무거운 작업을 **워커 스레드(worker thread)**로 넘기고, 작업이 진행되거나 끝났을 때 **메인(UI) 스레드**로 안전하게 알리는 것입니다. 이 장에서는 GTK 4의 절대 원칙인 "UI 스레드 규칙"을 이해하고, C++20의 `std::jthread`와 `std::stop_token`, `gtkmm`의 핵심 스레드 간 통신 도구인 `Glib::Dispatcher`, 그리고 가벼운 메인 루프 작업용 `Glib::signal_idle()`과 `Glib::signal_timeout()`을 실전 예제와 함께 다룹니다.

---

## 15.1 UI 스레드 원칙: GTK는 스레드 안전하지 않다

GTK와 `gtkmm`은 **스레드 안전(thread-safe)하지 않습니다.** 따라서 지켜야 할 가장 중요한 규칙은 단순합니다.

> **핵심 원칙**: 모든 위젯(`Gtk::Label`, `Gtk::ProgressBar`, `Gtk::TextBuffer`, `Gtk::DrawingArea` 등)의 생성, 조회, 수정, 소멸은 반드시 **메인(UI) 스레드**에서만 수행해야 합니다.

워커 스레드에서 `label.set_text(...)`나 `progress_bar.set_fraction(...)`을 직접 호출하면 운 좋게 동작하는 것처럼 보이다가도, 경쟁 상태(race condition)로 인해 힙 손상, 무작위 크래시(Segmentation fault), 화면 깨짐 같은 추적하기 매우 어려운 버그가 발생합니다.

안전한 멀티스레드 GUI 아키텍처는 항상 다음 흐름을 따릅니다.

1. **메인 스레드**: 사용자 입력을 받아 공유 상태를 초기화하고 `std::jthread`로 워커 스레드를 시작합니다.
2. **워커 스레드**: CPU/I/O 작업을 수행하며, 결과를 `std::mutex`로 보호된 공유 큐(또는 `std::atomic` 변수)에 기록합니다.
3. **워커 스레드 → 메인 스레드 알림**: `Glib::Dispatcher::emit()`을 호출해 메인 이벤트 루프를 깨웁니다.
4. **메인 스레드**: `dispatcher.connect()`로 연결된 콜백이 메인 스레드에서 실행되며, 공유 큐의 데이터를 꺼내 위젯을 갱신합니다.

---

## 15.2 `Glib::Dispatcher`의 원리와 사용법

`Glib::Dispatcher`는 GLib 메인 루프와 통합된 경량 스레드 간 알림 도구입니다. 내부적으로 Linux의 `pipe`/`eventfd` 같은 OS 신호 메커니즘을 사용해, 워커 스레드에서 `emit()`을 호출하면 메인 스레드의 이벤트 루프가 다음 반복에서 연결된 슬롯을 **메인 스레드 컨텍스트에서** 실행하도록 보장합니다.

### 핵심 특징

- `Glib::Dispatcher` 객체는 **반드시 메인 스레드에서 생성하고 `connect()`**해야 합니다.
- `emit()`은 스레드 안전하므로 워커 스레드에서 마음껏 호출할 수 있습니다.
- `emit()` 자체는 **데이터 인자를 전달하지 않습니다.** 따라서 전달할 데이터는 `std::mutex`로 보호된 구조체/큐나 `std::atomic` 변수에 먼저 저장한 뒤 `emit()`을 호출해야 합니다.
- 워커 스레드가 짧은 시간에 `emit()`을 여러 번 호출하면 메인 스레드가 이를 묶어 한 번의 콜백만 실행할 수 있습니다. 따라서 콜백에서는 큐에서 **한 개가 아니라 `while (!queue.empty())`로 모든 항목을 꺼내 처리**하는 패턴이 안전합니다.

### 최소 구조 스케치

```cpp
struct WorkerEvent {
    double progress = 0.0;
    Glib::ustring message;
    bool finished = false;
};

// 멤버 변수
Glib::Dispatcher dispatcher_;
std::mutex mutex_;
std::queue<WorkerEvent> events_;

// 메인 스레드 (생성자)
dispatcher_.connect(sigc::mem_fun(*this, &MyWindow::on_worker_event));

// 워커 스레드
{
    std::lock_guard<std::mutex> lock(mutex_);
    events_.push({0.5, "50% 처리 중…", false});
}
dispatcher_.emit();  // 반드시 락을 해제한 뒤 호출해도 안전함

// 메인 스레드 (콜백)
void on_worker_event() {
    std::queue<WorkerEvent> local;
    {
        std::lock_guard<std::mutex> lock(mutex_);
        local.swap(events_);  // 락 보유 시간을 최소화
    }
    while (!local.empty()) {
        const auto& ev = local.front();
        progress_bar_.set_fraction(ev.progress);
        status_label_.set_text(ev.message);
        local.pop();
    }
}
```

`local.swap(events_)`로 큐 내용을 지역 변수로 통째로 옮긴 뒤 곧바로 뮤텍스 락을 풀면, UI 위젯을 갱신하는 동안 워커 스레드가 뮤텍스를 기다리며 멈추는(lock contention) 문제를 완전히 피할 수 있습니다.

---

## 15.3 C++20 `std::jthread`와 협조적 취소(`std::stop_token`)

과거 C++11/17의 `std::thread`는 소멸 시점에 `join()`이나 `detach()`를 호출하지 않으면 `std::terminate()`로 프로그램이 강제 종료되는 위험이 있었습니다. 또한 작업을 중간에 취소하려면 별도의 `std::atomic<bool> cancel_flag`를 직접 만들어야 했습니다.

C++20의 `std::jthread`는 두 가지 큰 장점을 제공합니다.

1. **자동 조인(RAII)**: 객체가 소멸하거나 새 스레드를 대입할 때 자동으로 `request_stop()`과 `join()`을 호출합니다.
2. **표준 취소 토큰**: 작업 함수의 첫 번째 매개변수로 `std::stop_token`을 받으면, 외부에서 `worker_.request_stop()`을 호출했을 때 워커가 `st.stop_requested()`로 안전하게 중단할 수 있습니다.

> **주의**: `std::jthread` 멤버 변수는 **반드시 `Glib::Dispatcher`, `std::mutex`, `events_` 멤버보다 아래(나중에) 선언**해야 합니다. C++ 클래스 멤버는 선언의 **역순**으로 소멸되므로, `worker_`가 먼저 `request_stop()` + `join()`으로 완전히 종료된 뒤에 `dispatcher_`와 `mutex_`가 파괴되어야 use-after-free 크래시를 막을 수 있습니다.

```cpp
private:
    // 1. 먼저 생성되고 나중에 파괴되어야 하는 동기화 자원 및 위젯
    Glib::Dispatcher dispatcher_;
    std::mutex mutex_;
    std::queue<WorkerEvent> events_;

    // 2. 가장 나중에 선언 -> 소멸 시 가장 먼저 request_stop() + join() 실행!
    std::jthread worker_;
```

이 한 줄의 멤버 선언 순서만 지켜도 멀티스레드 GUI 앱에서 가장 흔한 종료 시점 크래시를 구조적으로 예방할 수 있습니다.

---

## 15.4 실전 예제: 백그라운드 작업 진행기

이제 `std::jthread` + `std::stop_token` + `Glib::Dispatcher` + `std::mutex` 큐를 조합해, 무거운 작업을 백그라운드에서 실행하면서 진행률 표시줄, 상태 메시지, 작업 로그를 실시간으로 갱신하고 언제든 안전하게 취소할 수 있는 완전한 앱을 만들어 보겠습니다.

```cpp
// main_worker_dispatcher.cpp
#include <gtkmm.h>

#include <chrono>
#include <format>
#include <mutex>
#include <queue>
#include <stop_token>
#include <thread>

struct TaskUpdate {
    double fraction = 0.0;
    Glib::ustring status;
    Glib::ustring log_line;
    bool done = false;
    bool cancelled = false;
};

class WorkerWindow : public Gtk::ApplicationWindow {
public:
    WorkerWindow() {
        set_title("멀티스레딩과 Glib::Dispatcher");
        set_default_size(560, 380);

        auto root = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::VERTICAL, 10);
        root->set_margin(16);

        status_label_.set_text("대기 중 — 시작 버튼을 눌러 백그라운드 작업을 실행하세요.");
        status_label_.set_halign(Gtk::Align::START);
        root->append(status_label_);

        progress_bar_.set_show_text(true);
        progress_bar_.set_fraction(0.0);
        root->append(progress_bar_);

        auto btn_box = Gtk::make_managed<Gtk::Box>(Gtk::Orientation::HORIZONTAL, 8);
        start_btn_.set_label("작업 시작");
        start_btn_.add_css_class("suggested-action");
        cancel_btn_.set_label("취소");
        cancel_btn_.set_sensitive(false);

        start_btn_.signal_clicked().connect(
            sigc::mem_fun(*this, &WorkerWindow::on_start_clicked));
        cancel_btn_.signal_clicked().connect(
            sigc::mem_fun(*this, &WorkerWindow::on_cancel_clicked));

        btn_box->append(start_btn_);
        btn_box->append(cancel_btn_);
        root->append(*btn_box);

        auto scroll = Gtk::make_managed<Gtk::ScrolledWindow>();
        scroll->set_vexpand(true);
        scroll->set_has_frame(true);
        log_view_.set_editable(false);
        log_view_.set_cursor_visible(false);
        log_view_.set_monospace(true);
        scroll->set_child(log_view_);
        root->append(*scroll);

        set_child(*root);

        // 메인 스레드에서 Dispatcher 연결
        dispatcher_.connect(sigc::mem_fun(*this, &WorkerWindow::on_worker_update));

        // 창을 닫을 때 워커 스레드 취소 요청
        signal_close_request().connect(
            [this]() -> bool {
                if (worker_.joinable()) {
                    worker_.request_stop();
                    worker_.join();
                }
                return false;  // 창 닫기 계속 진행
            },
            false
        );
    }

private:
    void on_start_clicked() {
        // 이전 스레드가 남아 있다면 정리
        if (worker_.joinable()) {
            worker_.request_stop();
            worker_.join();
        }

        {
            std::lock_guard<std::mutex> lock(mutex_);
            std::queue<TaskUpdate> empty;
            queue_.swap(empty);
        }

        log_view_.get_buffer()->set_text("");
        progress_bar_.set_fraction(0.0);
        start_btn_.set_sensitive(false);
        cancel_btn_.set_sensitive(true);
        status_label_.set_text("작업 시작 중…");

        constexpr int total_steps = 40;
        worker_ = std::jthread([this, total_steps](std::stop_token st) {
            run_background_work(st, total_steps);
        });
    }

    void on_cancel_clicked() {
        if (worker_.joinable()) {
            cancel_btn_.set_sensitive(false);
            status_label_.set_text("취소 요청됨… 현재 단계가 끝나면 중단됩니다.");
            worker_.request_stop();
        }
    }

    void push_update(TaskUpdate update) {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            queue_.push(std::move(update));
        }
        dispatcher_.emit();
    }

    void run_background_work(std::stop_token st, int total_steps) {
        for (int i = 1; i <= total_steps; ++i) {
            if (st.stop_requested()) {
                push_update({
                    static_cast<double>(i - 1) / total_steps,
                    "사용자에 의해 작업이 취소되었습니다.",
                    std::format("[중단] {}단계에서 취소됨\n", i - 1),
                    true,
                    true
                });
                return;
            }

            // 무거운 연산 시뮬레이션 (120ms)
            std::this_thread::sleep_for(std::chrono::milliseconds(120));

            const double frac = static_cast<double>(i) / total_steps;
            push_update({
                frac,
                std::format("처리 중… ({}/{})", i, total_steps),
                std::format("[완료] 청크 #{:02d} 검증 완료\n", i),
                false,
                false
            });
        }

        push_update({
            1.0,
            "모든 작업이 성공적으로 완료되었습니다!",
            "[성공] 전체 40개 청크 처리 완료\n",
            true,
            false
        });
    }

    void on_worker_update() {
        std::queue<TaskUpdate> local;
        {
            std::lock_guard<std::mutex> lock(mutex_);
            local.swap(queue_);
        }

        auto buffer = log_view_.get_buffer();
        while (!local.empty()) {
            const auto& u = local.front();
            progress_bar_.set_fraction(u.fraction);
            status_label_.set_text(u.status);

            if (!u.log_line.empty()) {
                auto end_iter = buffer->end();
                buffer->insert(end_iter, u.log_line);
            }

            if (u.done) {
                start_btn_.set_sensitive(true);
                cancel_btn_.set_sensitive(false);
            }
            local.pop();
        }

        // 로그 뷰 자동 스크롤
        auto end_iter = buffer->end();
        log_view_.scroll_to(end_iter);
    }

    // 위젯 및 동기화 객체 (worker_보다 먼저 선언)
    Gtk::Label status_label_;
    Gtk::ProgressBar progress_bar_;
    Gtk::Button start_btn_;
    Gtk::Button cancel_btn_;
    Gtk::TextView log_view_;

    Glib::Dispatcher dispatcher_;
    std::mutex mutex_;
    std::queue<TaskUpdate> queue_;

    // 반드시 마지막 멤버로 선언해 파괴 시 먼저 join되도록 보장
    std::jthread worker_;
};

int main(int argc, char* argv[]) {
    auto app = Gtk::Application::create("org.example.threading.dispatcher");
    return app->make_window_and_run<WorkerWindow>(argc, argv);
}
```

> **참고**: 만약 `run_background_work()`에서 `std::jthread::join()`을 **메인 스레드가** 호출할 때 워커 스레드가 종료 직전이라면, `dispatcher_.emit()`은 메인 루프에 알림만 넣고 논블로킹으로 즉시 반환하므로 교착 상태(deadlock)가 발생하지 않습니다. 하지만 워커 스레드가 메인 스레드에 동기적으로 응답을 기다리는 구조라면 절대 메인 스레드에서 `join()`을 호출해서는 안 됩니다.

---

## 15.5 `Glib::signal_idle()`과 `Glib::signal_timeout()`

모든 비동기 작업에 스레드가 필요한 것은 아닙니다. 수백 개 항목의 아주 작은 작업을 조금씩 나눠 처리하거나, 주기적으로 시계·상태를 갱신할 때는 별도 스레드 없이 메인 이벤트 루프의 콜백만으로 충분히 부드러운 UI를 만들 수 있습니다.

### 도구 비교

| 도구 | 실행 스레드 | 적합한 용도 |
| --- | --- | --- |
| `Glib::signal_timeout()` | 메인 스레드 | 일정 주기(예: 250ms, 1초)마다 실행되는 폴링, 타이머, 실시간 그래프 |
| `Glib::signal_idle()` | 메인 스레드 | UI 이벤트가 없는 유휴 시간에 작은 작업을 한 단계씩 처리 |
| `std::jthread` + `Glib::Dispatcher` | 워커 → 메인 알림 | 블로킹 I/O, 무거운 CPU 연산, 대용량 파일 처리 |
| GIO 비동기 API (`*_async`) | 내부 스레드 풀 | 파일 읽기/쓰기, `Gtk::FileDialog`, 네트워크 스트림 |

### `Glib::signal_idle()` 예제

`signal_idle().connect()` 콜백은 `true`를 반환하면 다음 유휴 시점에 다시 호출되고, `false`를 반환하면 자동으로 연결이 해제됩니다.

```cpp
// 수천 건의 항목을 한 번에 추가하지 않고 유휴 시간에 100건씩 분할 처리
idle_conn_ = Glib::signal_idle().connect([this]() -> bool {
    constexpr std::size_t kBatchSize = 100;
    std::size_t processed = 0;

    while (next_index_ < items_.size() && processed < kBatchSize) {
        add_item_to_ui(items_[next_index_++]);
        ++processed;
    }

    if (next_index_ >= items_.size()) {
        status_label_.set_text("목록 로딩 완료");
        return false;  // 작업 완료 → idle 콜백 자동 해제
    }
    return true;       // 남은 항목이 있으면 다음 유휴 시점에 계속
});
```

### `Glib::signal_timeout()` 주의사항

- `Glib::signal_timeout().connect(slot, interval_ms)`는 정확히 `interval_ms`마다 실행되는 실시간(hard real-time) 타이머가 아니라, "최소 `interval_ms` 이후 이벤트 루프가 한가할 때" 호출됩니다.
- 위젯이 소멸한 뒤에도 콜백이 호출되지 않도록 소멸자에서 `timeout_conn_.disconnect()` 및 `idle_conn_.disconnect()`를 호출해야 합니다.

---

## 15.6 자주 발생하는 실수와 디버깅 팁

1. **워커 스레드에서 위젯 직접 접근**: 크래시가 가끔만 발생해 놓치기 쉽습니다. `std::this_thread::get_id()`를 메인 스레드 ID와 비교하는 `assert`를 디버그 빌드에 넣어 두면 즉시 잡아낼 수 있습니다.
2. **UI 갱신 빈도 과다**: 워커가 루프 1,000,000번을 돌면서 매번 `push_update()`와 `dispatcher_.emit()`을 호출하면 메인 스레드가 갱신 작업에 압도당해 버벅입니다. 최소 16ms~100ms 간격이나 1% 단위로 **쓰로틀링(throttling)**해서 알림을 보내세요.
3. **종료 시 댕글링 포인터**: 창을 닫았는데 워커 스레드가 아직 실행 중이면 `this` 포인터가 무효화됩니다. `signal_close_request()` 또는 소멸자에서 `request_stop()`과 `join()`을 확실히 수행하고, `std::jthread`를 클래스의 마지막 멤버로 선언하세요.

---

## 요약

- GTK 4의 모든 위젯은 **메인(UI) 스레드**에서만 접근해야 합니다. 워커 스레드에서 위젯을 직접 조작하면 정의되지 않은 동작과 크래시가 발생합니다.
- `Glib::Dispatcher`는 워커 스레드가 `emit()`으로 메인 이벤트 루프를 안전하게 깨우는 메커니즘이며, 실제 데이터는 `std::mutex`로 보호된 큐나 `std::atomic` 변수로 주고받습니다.
- C++20의 `std::jthread`와 `std::stop_token`을 사용하면 협조적 작업 취소와 안전한 RAII `join()`을 구현할 수 있습니다. `worker_`는 동기화 자원보다 **마지막 멤버**로 선언하세요.
- `local.swap(queue_)` 패턴으로 뮤텍스 점유 시간을 줄이고, 고빈도 진행률 갱신은 적절히 쓰로틀링하는 것이 실무 베스트 프랙티스입니다.
- 가벼운 주기 작업이나 분할 로딩은 별도 스레드 없이 `Glib::signal_timeout()`과 `Glib::signal_idle()`로 처리할 수 있습니다.

---

## 연습문제

1. **파일 해시 계산기 만들기**: `Gtk::FileDialog`(10장)로 선택한 대용량 파일을 워커 스레드에서 청크 단위로 읽으며 진행률과 단순 체크섬(또는 SHA-256)을 계산하고 `Glib::Dispatcher`로 UI에 표시해 보세요.
2. **일시정지/재개 기능 추가**: 15.4절 예제에 `std::atomic<bool> paused_`와 `std::condition_variable_any`를 추가해, "일시정지" 버튼을 누르면 CPU를 낭비하지 않고 워커 스레드가 대기했다가 "재개" 시 계속 진행하도록 구현해 보세요.
3. **알림 쓰로틀링 실험**: `total_steps`를 `10000`으로 늘리고 `sleep_for`를 제거한 뒤, 매 반복마다 `emit()`할 때와 `std::chrono::steady_clock` 기준으로 50ms마다 한 번만 `emit()`할 때 UI 반응 속도가 어떻게 달라지는지 비교해 보세요.
4. **`Glib::signal_idle()` 분할 로딩**: 10,000개의 문자열 항목을 한 번에 `Gio::ListStore`에 넣는 대신 `Glib::signal_idle()` 콜백에서 200개씩 나눠 추가하면서 진행 상태를 `Gtk::ProgressBar`로 표시해 보세요.
5. **메인 스레드 검증 헬퍼**: 앱 시작 시 `main_thread_id`를 저장하고, UI 갱신 함수 맨 앞에 `assert_ui_thread()`를 호출해 실수로 워커 스레드에서 UI를 건드리면 즉시 감지하는 디버그 유틸리티를 작성해 보세요.

---

📖 [◀ 이전: 14장. Gtk::Builder와 UI XML 파일](ch14-GtkBuilder와UI파일.md) | [목차](00-목차.md) | [다음: 16장. 설정 저장, 파일 I/O와 libadwaita 개요 ▶](ch16-설정저장파일IO와libadwaita개요.md)
