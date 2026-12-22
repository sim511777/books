# 6장. 기본 위젯과 상호작용 응답(Response)

📖 [◀ 이전: 5장. 수평·수직·그리드 레이아웃](ch05-레이아웃과그리드.md) | [목차](00-목차.md) | [다음: 7장. 텍스트 입력, 폼과 유효성 검사 ▶](ch07-텍스트입력과폼.md)

---

레이아웃이 화면의 뼈대라면, **위젯(Widget)**은 사용자와 직접 정보를 주고받는 근육과 감각 기관입니다. `egui`에서 모든 위젯은 별도의 콜백 클로저나 이벤트 리스너를 등록하지 않고, **호출 즉시 자신의 상태를 갱신하며 `egui::Response` 값을 반환**합니다.

즉시 모드 GUI에서 `Response`는 매우 강력한 개념입니다. "이 버튼이 이번 프레임에 클릭되었는가?", "슬라이더 값이 방금 바뀌었는가?", "마우스가 이 위젯 위에 올라와 있는가?" 같은 질문에 모두 `if response.clicked()`, `if response.changed()`, `if response.hovered()`처럼 평범한 Rust 조건문으로 답할 수 있기 때문입니다.

이 장에서는 `Label`, `Button`, `Checkbox`, `RadioButton`, `SelectableLabel`, `Slider`, `DragValue`, `ComboBox`, `ProgressBar` 같은 핵심 위젯 사용법을 익히고, `Response`의 다양한 상태 메서드와 툴팁·컨텍스트 메뉴·`Sense` 확장, 그리고 `add_enabled`와 `add_sized`로 위젯 동작을 제어하는 패턴을 살펴봅니다.

---

## 6.1 `egui::Widget` 트레이트와 위젯 호출 패턴

`egui`의 위젯을 `Ui`에 추가하는 방법은 크게 두 가지입니다.

1. **편의 메서드 사용**: `ui.label("...")`, `ui.button("...")`, `ui.checkbox(&mut flag, "...")`
2. **`ui.add(...)`에 위젯 빌더 전달**: 추가 옵션(색상, 범위, 단위, 최소 크기 등)이 필요할 때 사용

```rust
// 1. 편의 메서드
if ui.button("저장").clicked() {
    // ...
}

// 2. 빌더 스타일 + ui.add
let save_btn = egui::Button::new("저장")
    .fill(egui::Color32::from_rgb(38, 120, 210))
    .min_size(egui::vec2(120.0, 32.0));

if ui.add(save_btn).clicked() {
    // ...
}
```

내부적으로 편의 메서드들은 모두 `ui.add(...)`를 감싼 얇은 래퍼이며, `ui.add`는 `Widget` 트레이트를 구현한 어떤 타입이든 받아 그 `ui` 메서드(`fn ui(self, ui: &mut Ui) -> Response`)를 실행합니다. 따라서 나중에 직접 커스텀 위젯을 만들 때도 `Widget` 트레이트만 구현하면 기존 위젯과 똑같이 사용할 수 있습니다.

---

## 6.2 핵심 표시·선택 위젯

### 텍스트 표시: `label`, `heading`, `strong`, `small`, `RichText`

단순한 텍스트 외에도 `egui::RichText`를 사용하면 굵기, 크기, 색상, 배경색, 밑줄, 취소선 등을 개별 문자열에 지정할 수 있습니다.

```rust
fn show_text_widgets(ui: &mut egui::Ui) {
    ui.heading("문서 제목");
    ui.label("일반 본문 텍스트입니다.");
    ui.strong("강조된 굵은 텍스트");
    ui.weak("보조 설명(흐린 색상)");
    ui.small("작은 주석 텍스트");

    ui.label(
        egui::RichText::new("주의: 저장되지 않은 변경 사항이 있습니다.")
            .color(egui::Color32::from_rgb(235, 160, 40))
            .strong()
            .size(15.0),
    );

    // 하이퍼링크
    ui.hyperlink_to("egui 공식 문서", "https://docs.rs/egui");
}
```

### 버튼과 토글: `Button`, `Checkbox`, `RadioButton`, `SelectableLabel`

```rust
#[derive(PartialEq, Eq, Clone, Copy)]
enum ThemeChoice {
    System,
    Light,
    Dark,
}

struct SelectionState {
    click_count: u32,
    notifications: bool,
    theme: ThemeChoice,
    active_filter: usize,
}

fn show_selection_widgets(ui: &mut egui::Ui, state: &mut SelectionState) {
    // 기본 버튼
    if ui.button(format!("클릭 횟수: {}", state.click_count)).clicked() {
        state.click_count += 1;
    }

    // 체크박스 (bool 값을 직접 가변 참조로 전달)
    ui.checkbox(&mut state.notifications, "데스크톱 알림 받기");

    // 라디오 버튼 (열거형과 radio_value 조합)
    ui.horizontal(|ui| {
        ui.label("테마:");
        ui.radio_value(&mut state.theme, ThemeChoice::System, "시스템");
        ui.radio_value(&mut state.theme, ThemeChoice::Light, "라이트");
        ui.radio_value(&mut state.theme, ThemeChoice::Dark, "다크");
    });

    // 탭·필터에 자주 쓰이는 선택 가능 레이블
    ui.horizontal(|ui| {
        for (idx, name) in ["전체", "진행 중", "완료"].iter().enumerate() {
            ui.selectable_value(&mut state.active_filter, idx, *name);
        }
    });
}
```

> **참고**: `ui.checkbox`나 `ui.radio_value`는 위젯이 내부 상태를 따로 복사해 두지 않습니다. 개발자가 소유한 Rust 구조체 필드를 `&mut`로 직접 넘기기 때문에, "UI 상태와 앱 상태가 어긋나는 동기화 버그"가 원천적으로 사라집니다.

---

## 6.3 수치 입력·선택 위젯: `Slider`, `DragValue`, `ComboBox`, `ProgressBar`

수치와 목록 선택을 다루는 위젯들은 빌더 메서드가 매우 풍부합니다.

```rust
struct ControlsState {
    volume: f32,
    sample_rate: u32,
    log_level: String,
    progress: f32,
}

fn show_value_widgets(ui: &mut egui::Ui, s: &mut ControlsState) {
    // 1. 슬라이더: 직관적인 범위 조절
    let slider_resp = ui.add(
        egui::Slider::new(&mut s.volume, 0.0..=100.0)
            .text("음량")
            .suffix(" %")
            .step_by(1.0),
    );
    if slider_resp.changed() {
        // 음량이 바뀐 프레임에만 실행됩니다.
    }

    // 2. 드래그 값: 좁은 공간에서 정밀하게 숫자 조정
    ui.horizontal(|ui| {
        ui.label("샘플링 레이트:");
        ui.add(
            egui::DragValue::new(&mut s.sample_rate)
                .range(8_000..=96_000)
                .speed(100)
                .suffix(" Hz"),
        );
    });

    // 3. 콤보박스(드롭다운)
    egui::ComboBox::from_label("로그 수준")
        .selected_text(&s.log_level)
        .show_ui(ui, |ui| {
            for level in ["ERROR", "WARN", "INFO", "DEBUG", "TRACE"] {
                ui.selectable_value(&mut s.log_level, level.to_owned(), level);
            }
        });

    // 4. 진행률 표시줄
    ui.add(
        egui::ProgressBar::new(s.progress)
            .show_percentage()
            .animate(s.progress < 1.0),
    );
}
```

| 위젯 | 장점 | 적합한 상황 |
| --- | --- | --- |
| `Slider` | 최소~최대 범위가 한눈에 보임 | 음량, 투명도, 확대율 |
| `DragValue` | 차지하는 공간이 작고 직접 입력도 가능 | 좌표, 포트 번호, 픽셀 크기 |
| `ComboBox` | 많은 선택지를 접어 둘 수 있음 | 언어, 장치, 프리셋 선택 |
| `ProgressBar` | 작업 완료율을 시각적으로 전달 | 파일 다운로드, 빌드 진행률 |

---

## 6.4 `Response` 완벽 이해하기

모든 위젯 호출이 반환하는 `egui::Response`에는 상호작용을 판별하는 풍부한 메서드가 들어 있습니다. 자주 쓰이는 메서드를 범주별로 정리하면 다음과 같습니다.

| 범주 | 메서드 | 의미 |
| --- | --- | --- |
| 클릭 | `clicked()` | 기본(왼쪽) 버튼으로 클릭 완료 |
| 클릭 | `secondary_clicked()` | 오른쪽 버튼으로 클릭 완료 |
| 클릭 | `double_clicked()` | 더블 클릭 완료 |
| 값 변경 | `changed()` | 위젯을 통해 연결된 값이 이번 프레임에 변경됨 |
| 호버/포커스 | `hovered()` | 마우스 커서가 위젯 위에 있음 |
| 호버/포커스 | `has_focus()` | 키보드 포커스를 갖고 있음 |
| 포커스 전환 | `gained_focus()` / `lost_focus()` | 이번 프레임에 포커스를 얻음 / 잃음 |
| 드래그 | `dragged()` / `drag_started()` / `drag_stopped()` | 드래그 진행 중 / 시작 / 종료 |
| 위치 정보 | `rect` | 위젯이 화면에 차지한 최종 사각형(`egui::Rect`) |

### `clicked()` vs `changed()` vs `drag_stopped()` 구분하기

슬라이더나 텍스트 입력창으로 비싼 작업(예: 디스크 저장, API 호출, 이미지 재필터링)을 실행할 때는 어떤 이벤트를 기준으로 삼느냐가 성능을 크게 좌우합니다.

- `changed()`: 드래그 중이거나 한 글자 입력할 때마다 매 프레임 `true`가 됩니다. 실시간 미리보기에 적합합니다.
- `drag_stopped()`: 슬라이더나 `DragValue`에서 마우스를 놓는 순간 한 번만 `true`가 됩니다. 무거운 연산이나 파일 저장에 적합합니다.
- `lost_focus()`: 텍스트 입력창에서 포커스가 벗어날 때 한 번만 `true`가 됩니다.

```rust
let resp = ui.add(egui::Slider::new(&mut blur_radius, 0.0..=20.0).text("흐림 강도"));

if resp.changed() {
    // 가벼운 미리보기 갱신
    preview_dirty = true;
}
if resp.drag_stopped() {
    // 최종 확정 시에만 원본 이미지 저장 또는 로그 기록
    save_history(blur_radius);
}
```

### 툴팁과 컨텍스트 메뉴 연결하기

`Response`는 체이닝 방식으로 툴팁(`on_hover_text`)과 우클릭 메뉴(`context_menu`)를 손쉽게 붙일 수 있습니다.

```rust
let resp = ui.button("캐시 비우기")
    .on_hover_text("임시 썸네일과 다운로드 캐시를 삭제합니다.")
    .on_disabled_hover_text("현재 작업이 진행 중이라 비울 수 없습니다.");

resp.context_menu(|ui| {
    if ui.button("썸네일만 비우기").clicked() {
        // 썸네일 캐시 삭제
        ui.close_menu();
    }
    if ui.button("전체 캐시 비우기").clicked() {
        // 전체 캐시 삭제
        ui.close_menu();
    }
});
```

---

## 6.5 `add_enabled`, `add_sized`, 그리고 `Sense`

### 조건부 비활성화와 고정 크기

특정 조건을 만족하기 전까지 버튼을 비활성화하려면 `ui.add_enabled(enabled, widget)`을 사용합니다. 비활성화된 위젯은 자동으로 흐릿하게 그려지며 클릭을 무시합니다. 여러 위젯을 한꺼번에 비활성화하려면 `ui.add_enabled_ui(enabled, |ui| { ... })`가 훨씬 깔끔합니다.

```rust
fn show_action_bar(ui: &mut egui::Ui, is_dirty: bool, is_busy: bool) {
    let can_save = is_dirty && !is_busy;

    ui.horizontal(|ui| {
        let save = ui.add_enabled(can_save, egui::Button::new("저장"))
            .on_disabled_hover_text("저장할 변경 사항이 없습니다.");

        if save.clicked() {
            // 저장 실행
        }

        // 고정 크기 버튼
        if ui.add_sized([100.0, 28.0], egui::Button::new("취소")).clicked() {
            // 취소 실행
        }
    });
}
```

### 일반 레이블에 클릭·드래그 반응 부여하기: `Sense`

기본적으로 `ui.label(...)`은 클릭을 감지하지 않습니다. 하지만 `egui::Label::new("...").sense(egui::Sense::click())`처럼 `Sense`를 지정하면 텍스트 자체도 클릭·더블클릭·호버에 반응하게 만들 수 있습니다.

```rust
let label_resp = ui.add(
    egui::Label::new("여기를 클릭하거나 더블클릭해 보세요")
        .sense(egui::Sense::click()),
);

if label_resp.clicked() {
    self.status = "레이블이 클릭되었습니다.".to_owned();
}
if label_resp.double_clicked() {
    self.status = "레이블이 더블클릭되었습니다!".to_owned();
}
```

> **참고**: `Response::on_hover_cursor(egui::CursorIcon::PointingHand)`를 함께 호출하면 클릭 가능한 요소 위에 마우스를 올렸을 때 손가락 모양 커서로 바뀌어 사용성이 크게 좋아집니다.

---

## 6.6 실전 예제: 인터랙티브 위젯 플레이그라운드

지금까지 다룬 위젯과 `Response` 처리를 하나로 묶어 이벤트 로그까지 표시하는 작은 데모 앱을 작성해 봅시다.

```rust
use eframe::egui;

#[derive(PartialEq, Eq)]
enum Quality {
    Low,
    Medium,
    High,
}

struct WidgetPlaygroundApp {
    enabled: bool,
    volume: f32,
    bitrate: u32,
    quality: Quality,
    preset: String,
    progress: f32,
    last_event: String,
}

impl Default for WidgetPlaygroundApp {
    fn default() -> Self {
        Self {
            enabled: true,
            volume: 65.0,
            bitrate: 192,
            quality: Quality::High,
            preset: "균형".to_owned(),
            progress: 0.42,
            last_event: "대기 중".to_owned(),
        }
    }
}

impl eframe::App for WidgetPlaygroundApp {
    fn update(&mut self, ctx: &egui::Context, _frame: &mut eframe::Frame) {
        egui::CentralPanel::default().show(ctx, |ui| {
            ui.heading("오디오 인코더 설정");
            ui.checkbox(&mut self.enabled, "인코더 활성화");
            ui.separator();

            ui.add_enabled_ui(self.enabled, |ui| {
                let vol = ui.add(
                    egui::Slider::new(&mut self.volume, 0.0..=100.0)
                        .text("마스터 음량")
                        .suffix(" %"),
                );
                if vol.changed() {
                    self.last_event = format!("음량 변경: {:.0}%", self.volume);
                }

                ui.horizontal(|ui| {
                    ui.label("비트레이트:");
                    let br = ui.add(
                        egui::DragValue::new(&mut self.bitrate)
                            .range(64..=320)
                            .speed(8)
                            .suffix(" kbps"),
                    );
                    if br.drag_stopped() {
                        self.last_event = format!("비트레이트 확정: {} kbps", self.bitrate);
                    }
                });

                ui.horizontal(|ui| {
                    ui.label("품질:");
                    if ui.radio_value(&mut self.quality, Quality::Low, "낮음").clicked()
                        || ui.radio_value(&mut self.quality, Quality::Medium, "보통").clicked()
                        || ui.radio_value(&mut self.quality, Quality::High, "높음").clicked()
                    {
                        self.last_event = "품질 프리셋 변경".to_owned();
                    }
                });

                egui::ComboBox::from_label("프로필")
                    .selected_text(&self.preset)
                    .show_ui(ui, |ui| {
                        for item in ["음성 최적화", "균형", "스튜디오"] {
                            if ui.selectable_value(&mut self.preset, item.to_owned(), item).clicked()
                            {
                                self.last_event = format!("프로필 선택: {item}");
                            }
                        }
                    });
            });

            ui.add_space(12.0);
            ui.add(egui::ProgressBar::new(self.progress).show_percentage());

            ui.add_space(8.0);
            if ui.button("변환 시작").on_hover_text("현재 설정으로 변환합니다.").clicked() {
                self.progress = (self.progress + 0.1).min(1.0);
                self.last_event = format!("변환 진행률 {:.0}%", self.progress * 100.0);
            }

            ui.separator();
            ui.weak(format!("최근 이벤트: {}", self.last_event));
        });
    }
}
```

---

## 요약

- `egui` 위젯은 콜백 대신 **호출 시점에 상태를 즉시 갱신하고 `Response`를 반환**합니다.
- `checkbox`, `radio_value`, `Slider`, `DragValue`, `ComboBox`는 모두 앱 구조체 필드를 `&mut`로 직접 받아 UI와 데이터의 단일 진실 공급원(Single Source of Truth)을 유지합니다.
- `Response`의 `clicked()`, `changed()`, `drag_stopped()`, `hovered()`, `lost_focus()` 등을 목적에 맞게 구분하면 불필요한 중복 연산을 막을 수 있습니다.
- `on_hover_text`, `on_disabled_hover_text`, `context_menu`를 체이닝하면 툴팁과 우클릭 메뉴를 손쉽게 추가할 수 있습니다.
- `add_enabled` / `add_enabled_ui`로 조건부 비활성화를 처리하고, `Sense::click()`으로 일반 레이블에도 클릭 반응을 부여할 수 있습니다.

---

## 연습문제

1. `Slider`에서 `changed()`를 쓸 때와 `drag_stopped()`를 쓸 때의 차이를 설명하고, 각각 어떤 실제 기능에 적합한지 2가지씩 적어 보세요.
2. `egui::Button`의 빌더 메서드를 사용해 빨간색 배경의 `"데이터 삭제"` 버튼을 만들고, 우클릭 `context_menu`에 `"휴지통으로 이동"`과 `"영구 삭제"` 메뉴를 연결해 보세요.
3. 체크박스 하나(`agree_terms`)와 `"회원가입 계속"` 버튼을 배치하되, 체크박스가 해제되어 있으면 버튼이 비활성화되고 마우스를 올렸을 때 `"약관에 먼저 동의해 주세요."` 툴팁이 보이게 구현하세요.
4. `DragValue`와 `Slider`를 같은 `f32` 변수에 동시에 연결해, 한쪽을 움직이면 다른 쪽도 즉시 같은 값으로 바뀌는 동기화 위젯을 만들어 보세요.
5. `Sense::click()`과 `on_hover_cursor(CursorIcon::PointingHand)`를 적용한 클릭 가능한 상태 배지(배경색이 있는 `RichText` 또는 `Label`)를 작성하고, 클릭할 때마다 `"대기" → "실행 중" → "완료"` 순으로 상태가 바뀌도록 구현하세요.

---

📖 [◀ 이전: 5장. 수평·수직·그리드 레이아웃](ch05-레이아웃과그리드.md) | [목차](00-목차.md) | [다음: 7장. 텍스트 입력, 폼과 유효성 검사 ▶](ch07-텍스트입력과폼.md)
