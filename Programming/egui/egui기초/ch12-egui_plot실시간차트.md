# 12장. egui_plot으로 실시간 차트 그리기

📖 [◀ 이전: 11장. Painter를 이용한 커스텀 2D 드로잉](ch11-Painter커스텀드로잉.md) | [목차](00-목차.md) | [다음: 13장. 모달, 팝업, 드래그 앤 드롭과 단축키 ▶](ch13-모달드래그앤드롭단축키.md)

---

11장에서 배운 `Painter`로도 간단한 그래프를 직접 그릴 수 있지만, 마우스 휠 확대·축소, 드래그 이동(패닝), 자동 눈금 간격 계산, 범례 토글, 좌표 툴팁까지 직접 구현하려면 코드가 금세 방대해집니다.

이런 데이터 시각화 요구를 해결해 주는 공식 생태계 크레이트가 **`egui_plot`** 입니다. `egui_plot`은 즉시 모드 철학을 그대로 유지하면서도 선 그래프, 막대 차트, 산점도, 영역 채우기, 다중 차트 축 연동까지 깔끔하게 지원합니다. 이번 장에서는 `egui_plot`의 기본 API부터 `VecDeque` 링 버퍼를 활용한 실시간 시계열 모니터링 차트 구현까지 살펴봅니다.

---

## 12.1 egui_plot 설치와 첫 번째 선 그래프

`Cargo.toml`에 `eframe`과 버전을 맞춘 `egui_plot`을 추가합니다.

```toml
[dependencies]
eframe = "0.31"
egui_plot = "0.31"
```

> **참고**: `egui_plot`은 `egui`와 주(minor) 버전을 일치시켜야 타입 충돌이 발생하지 않습니다. `egui_plot 0.32` 이상에서는 `Line::new("이름", points)`처럼 이름을 첫 번째 인자로 넘기는 시그니처로 변경되었으니 사용 중인 버전의 문서를 함께 확인하세요.

가장 기본적인 선 그래프는 `Plot::new(id).show(ui, |plot_ui| { ... })` 클로저 안에서 `plot_ui.line(...)`을 호출해 그립니다.

```rust
use eframe::egui;
use egui_plot::{Legend, Line, Plot, PlotPoints};

fn show_sine_plot(ui: &mut egui::Ui) {
    // 1. [-5.0, 5.0] 구간에서 400개 샘플링한 사인파 데이터 생성
    let sine_points: PlotPoints = (0..=400)
        .map(|i| {
            let x = -5.0 + 10.0 * (i as f64 / 400.0);
            [x, x.sin()]
        })
        .collect();

    let sine_line = Line::new(sine_points)
        .name("sin(x)")
        .width(2.0);

    // 2. Plot 위젯 표시 (드래그 이동, 휠 확대/축소, 더블클릭 리셋 기본 지원)
    Plot::new("sine_wave_plot")
        .height(260.0)
        .legend(Legend::default())
        .x_axis_label("x")
        .y_axis_label("y")
        .show(ui, |plot_ui| {
            plot_ui.line(sine_line);
        });
}
```

이 몇 줄만으로 마우스 드래그 패닝, 휠 줌, `Ctrl`+드래그 박스 줌, 더블클릭 초기화, 범례 클릭으로 시리즈 숨기기/보이기 기능까지 모두 자동으로 활성화됩니다.

---

## 12.2 다양한 차트 요소 살펴보기

`plot_ui`는 선 그래프 외에도 실전에서 자주 쓰이는 다양한 시각화 요소를 제공합니다.

| 타입 | 설명 | 주요 설정 메서드 |
| --- | --- | --- |
| `Line` | 꺾은선 및 영역 그래프 | `.name()`, `.color()`, `.width()`, `.style()`, `.fill(y)` |
| `BarChart` / `Bar` | 세로/가로 막대 차트 | `.width()`, `.horizontal()`, `.fill()`, `.stroke()` |
| `Points` | 산점도(마커) | `.radius()`, `.shape(MarkerShape)`, `.color()` |
| `HLine` / `VLine` | 수평·수직 기준선(임계치) | `.color()`, `.style(LineStyle::Dashed { length })` |
| `Polygon` | 채워진 임의 다각형 | `.fill_color()`, `.stroke()` |

예를 들어 막대 차트와 임계치 수평선을 한 플롯에 함께 그리는 코드는 다음과 같습니다.

```rust
use eframe::egui::{self, Color32};
use egui_plot::{Bar, BarChart, HLine, Legend, LineStyle, Plot};

fn show_core_bar_chart(ui: &mut egui::Ui, core_loads: &[f64]) {
    let bars: Vec<Bar> = core_loads
        .iter()
        .enumerate()
        .map(|(i, &load)| {
            let color = if load >= 80.0 {
                Color32::from_rgb(239, 68, 68)
            } else {
                Color32::from_rgb(56, 189, 248)
            };
            Bar::new(i as f64, load)
                .width(0.65)
                .name(format!("코어 {i}"))
                .fill(color)
        })
        .collect();

    let chart = BarChart::new(bars).name("코어별 부하 (%)");
    let threshold = HLine::new(80.0)
        .name("경고 임계치 (80%)")
        .color(Color32::from_rgb(248, 113, 113))
        .style(LineStyle::dashed_dense());

    Plot::new("core_load_bars")
        .height(220.0)
        .include_y(0.0)
        .include_y(100.0)
        .legend(Legend::default())
        .y_axis_label("부하 (%)")
        .allow_zoom(false)
        .allow_drag(false)
        .show(ui, |plot_ui| {
            plot_ui.bar_chart(chart);
            plot_ui.hline(threshold);
        });
}
```

---

## 12.3 범례, 축 범위와 상호작용 제어

실시간 대시보드에서는 사용자가 실수로 차트를 화면 밖으로 드래그해 버리지 않도록 축 범위와 조작 옵션을 제어하는 경우가 많습니다.

- `include_y(0.0)` / `include_y(100.0)`: 데이터 값이 20~30 사이에 머물더라도 Y축이 최소 0~100 범위를 포함하도록 유지합니다.
- `allow_zoom(false)`, `allow_drag(false)`, `allow_scroll(false)`: 고정형 모니터링 위젯에서 의도치 않은 카메라 이동을 막습니다.
- `legend(Legend::default().position(Corner::LeftTop))`: 범례 위치를 좌상단·우상단·좌하단·우하단 중 원하는 곳으로 고정합니다.
- `link_axis(link_group_id, true, false)`: 두 개 이상의 `Plot`에 같은 `Id`를 지정하면 한 차트를 드래그·줌할 때 다른 차트의 X축도 함께 움직입니다.
- `link_cursor(link_group_id, true, false)`: 마우스 십자선(cursor)을 여러 시계열 차트 간에 동기화합니다.

또한 `Plot::show`가 반환하는 `PlotResponse`와 클로저 안의 `plot_ui.pointer_coordinate()`를 활용하면 현재 마우스가 가리키는 정확한 데이터 좌표를 읽어 상태바에 띄울 수 있습니다.

---

## 12.4 실시간 스트리밍 차트 설계 패턴

실시간 센서 데이터나 시스템 메트릭을 그릴 때 흔히 하는 실수는 일반 `Vec`에 데이터를 계속 `push`만 하는 것입니다. 몇 시간이 지나면 메모리와 렌더링 시간이 끝없이 증가합니다.

이를 방지하려면 **`std::collections::VecDeque`** 로 고정 크기 슬라이딩 윈도우(링 버퍼)를 구성하고, 샘플링 주기에 맞춰 `ctx.request_repaint_after(...)`를 호출해야 합니다.

1. **고정 윈도우 유지**: 새 샘플을 `push_back([time, value])`로 추가한 뒤, `len() > max_points`이거나 `front`가 시간 창(`window_secs`)보다 오래되었으면 `pop_front()`로 제거합니다.
2. **적절한 리페인트 주기**: `ctx.request_repaint()`를 무조건 호출하면 60~144FPS로 계속 CPU를 사용합니다. 모니터링 앱처럼 초당 10~20회 갱신이면 충분할 때는 `ctx.request_repaint_after(Duration::from_millis(50))`을 사용해 CPU 사용량을 크게 낮춥니다.
3. **일시 정지(Pause) 지원**: 사용자가 급등 구간을 자세히 살펴보고 싶을 때 스트리밍만 멈추고 줌·패닝은 그대로 허용하면 사용성이 크게 올라갑니다.

---

## 12.5 실습: 실시간 시스템 메트릭 모니터 대시보드

별도의 외부 시스템 크레이트 없이도 바로 실행해 볼 수 있도록 모의 CPU·메모리 데이터를 실시간으로 생성해 시계열 선 그래프(영역 채우기 포함)와 코어별 막대 차트로 동시에 표시하는 예제입니다.

```rust
use eframe::egui::{self, Color32};
use egui_plot::{
    Bar, BarChart, Corner, HLine, Legend, Line, LineStyle, Plot, PlotPoints,
};
use std::collections::VecDeque;
use std::time::Duration;

fn main() -> eframe::Result {
    let options = eframe::NativeOptions {
        viewport: egui::ViewportBuilder::default().with_inner_size([920.0, 620.0]),
        ..Default::default()
    };
    eframe::run_native(
        "egui_plot 실시간 모니터",
        options,
        Box::new(|_cc| Ok(Box::new(MonitorApp::default()))),
    )
}

struct MonitorApp {
    elapsed: f64,
    cpu_history: VecDeque<[f64; 2]>,
    mem_history: VecDeque<[f64; 2]>,
    core_loads: Vec<f64>,
    window_secs: f64,
    paused: bool,
    show_area_fill: bool,
    hover_readout: String,
}

impl Default for MonitorApp {
    fn default() -> Self {
        Self {
            elapsed: 0.0,
            cpu_history: VecDeque::with_capacity(600),
            mem_history: VecDeque::with_capacity(600),
            core_loads: vec![20.0; 8],
            window_secs: 20.0,
            paused: false,
            show_area_fill: true,
            hover_readout: "차트 위에 마우스를 올려보세요.".to_owned(),
        }
    }
}

impl MonitorApp {
    fn push_sample(&mut self, dt: f64) {
        self.elapsed += dt;
        let t = self.elapsed;

        // 모의 CPU/메모리 시계열 계산 (실전에서는 sysinfo 또는 채널 수신 값 사용)
        let cpu = (45.0 + 25.0 * (t * 0.9).sin() + 12.0 * (t * 2.7).cos()).clamp(5.0, 98.0);
        let mem = (58.0 + 8.0 * (t * 0.35).sin() + 4.0 * (t * 1.1).cos()).clamp(20.0, 95.0);

        self.cpu_history.push_back([t, cpu]);
        self.mem_history.push_back([t, mem]);

        // 오래된 샘플 제거 (고정 시간 윈도우 유지)
        let cutoff = t - 60.0;
        while self.cpu_history.front().is_some_and(|p| p[0] < cutoff) {
            self.cpu_history.pop_front();
        }
        while self.mem_history.front().is_some_and(|p| p[0] < cutoff) {
            self.mem_history.pop_front();
        }

        // 코어별 부하 스냅샷 갱신
        for (i, load) in self.core_loads.iter_mut().enumerate() {
            let phase = i as f64 * 0.7;
            *load = (cpu + 18.0 * (t * 1.8 + phase).sin()).clamp(3.0, 99.0);
        }
    }
}

impl eframe::App for MonitorApp {
    fn update(&mut self, ctx: &egui::Context, _frame: &mut eframe::Frame) {
        if !self.paused {
            self.push_sample(0.05);
            // 초당 약 20회만 다시 그려 CPU 점유율을 아낍니다.
            ctx.request_repaint_after(Duration::from_millis(50));
        }

        egui::TopBottomPanel::top("controls").show(ctx, |ui| {
            ui.horizontal(|ui| {
                ui.heading("실시간 메트릭 대시보드");
                ui.separator();
                let pause_label = if self.paused { "▶ 재개" } else { "⏸ 일시 정지" };
                if ui.button(pause_label).clicked() {
                    self.paused = !self.paused;
                }
                if ui.button("초기화").clicked() {
                    self.cpu_history.clear();
                    self.mem_history.clear();
                    self.elapsed = 0.0;
                }
                ui.separator();
                ui.checkbox(&mut self.show_area_fill, "영역 채우기");
                ui.add(
                    egui::Slider::new(&mut self.window_secs, 5.0..=60.0)
                        .suffix("초")
                        .text("표시 구간"),
                );
            });
        });

        egui::TopBottomPanel::bottom("status").show(ctx, |ui| {
            ui.horizontal(|ui| {
                ui.label(&self.hover_readout);
                ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                    ui.label(format!("저장된 샘플: {}개", self.cpu_history.len()));
                });
            });
        });

        egui::CentralPanel::default().show(ctx, |ui| {
            let cpu_points: PlotPoints = self
                .cpu_history
                .iter()
                .copied()
                .filter(|p| p[0] >= self.elapsed - self.window_secs)
                .collect();
            let mem_points: PlotPoints = self
                .mem_history
                .iter()
                .copied()
                .filter(|p| p[0] >= self.elapsed - self.window_secs)
                .collect();

            let mut cpu_line = Line::new(cpu_points)
                .name("CPU (%)")
                .color(Color32::from_rgb(56, 189, 248))
                .width(2.0);
            let mut mem_line = Line::new(mem_points)
                .name("메모리 (%)")
                .color(Color32::from_rgb(168, 85, 247))
                .width(2.0);

            if self.show_area_fill {
                cpu_line = cpu_line.fill(0.0);
                mem_line = mem_line.fill(0.0);
            }

            let alert_line = HLine::new(80.0)
                .name("경고선 (80%)")
                .color(Color32::from_rgb(239, 68, 68))
                .style(LineStyle::dashed_dense());

            ui.label("CPU 및 메모리 추이");
            let plot_response = Plot::new("realtime_metrics")
                .height(280.0)
                .include_y(0.0)
                .include_y(100.0)
                .x_axis_label("경과 시간 (초)")
                .y_axis_label("사용률 (%)")
                .legend(Legend::default().position(Corner::LeftTop))
                .allow_drag(self.paused)
                .allow_zoom(self.paused)
                .show(ui, |plot_ui| {
                    plot_ui.line(cpu_line);
                    plot_ui.line(mem_line);
                    plot_ui.hline(alert_line);
                    plot_ui.pointer_coordinate()
                });

            if let Some(coord) = plot_response.inner {
                self.hover_readout = format!("시간: {:.2}초 | 값: {:.1}%", coord.x, coord.y);
            }

            ui.add_space(16.0);
            ui.label("코어별 현재 부하 스냅샷");

            let bars: Vec<Bar> = self
                .core_loads
                .iter()
                .enumerate()
                .map(|(i, &val)| {
                    let color = if val >= 80.0 {
                        Color32::from_rgb(239, 68, 68)
                    } else {
                        Color32::from_rgb(34, 197, 94)
                    };
                    Bar::new(i as f64, val)
                        .width(0.6)
                        .name(format!("C{i}"))
                        .fill(color)
                })
                .collect();

            Plot::new("core_bars")
                .height(180.0)
                .include_y(0.0)
                .include_y(100.0)
                .allow_drag(false)
                .allow_zoom(false)
                .show(ui, |plot_ui| {
                    plot_ui.bar_chart(BarChart::new(bars));
                    plot_ui.hline(
                        HLine::new(80.0)
                            .color(Color32::from_rgb(239, 68, 68))
                            .style(LineStyle::dashed_dense()),
                    );
                });
        });
    }
}
```

이 예제는 실시간 실행 중에는 패닝·줌을 잠가 그래프가 안정적으로 흐르게 하고, **일시 정지** 버튼을 누르는 순간 패닝·줌을 풀어 과거 구간을 자세히 조사할 수 있게 설계했습니다.

---

## 12.6 성능 최적화 팁

- **대량 데이터 다운샘플링**: 한 화면에 10만 개의 포인트를 그대로 넘기면 정점 수가 급증합니다. 화면 가로 픽셀 수의 2배 수준(약 1,500~3,000개)을 넘는 데이터는 버킷 단위로 최솟값·최댓값만 남기는 다운샘플링을 적용하세요.
- **고유한 `Plot` ID**: 한 화면에 여러 차트를 배치할 때 `Plot::new("chart")`처럼 같은 ID를 중복 사용하면 카메라 상태와 줌 레벨이 충돌합니다. 반드시 차트마다 고유한 문자열이나 ID를 부여하세요.
- **적절한 리페인트 간격**: `request_repaint_after(Duration::from_millis(50))`처럼 데이터 수신 주기에 맞춰 리페인트를 요청하면 데스크톱 배터리 소모와 CPU 점유율을 모두 줄일 수 있습니다.

---

## 요약

- `egui_plot`은 확대·축소, 패닝, 범례, 축 라벨, 좌표 툴팁을 기본 지원하는 즉시 모드 차트 라이브러리입니다.
- `Line`, `BarChart`, `Points`, `HLine`, `VLine`을 조합해 대부분의 모니터링·분석 차트를 손쉽게 표현할 수 있습니다.
- 실시간 스트리밍 차트는 `VecDeque` 기반 고정 시간 윈도우와 `ctx.request_repaint_after(...)`로 메모리와 CPU 사용량을 제한해야 합니다.
- `link_axis`와 `link_cursor`를 사용하면 여러 시계열 차트의 X축과 마우스 커서를 동기화할 수 있습니다.
- `paused` 상태에서만 줌·패닝을 허용하는 패턴은 실시간 모니터링 앱의 사용성을 크게 높여 줍니다.

## 연습문제

1. 12.5절의 모니터 앱에 **네트워크 수신/송신(Mbps)** 시계열 차트를 추가하고, `link_axis`와 `link_cursor`를 사용해 CPU/메모리 차트와 X축 및 마우스 커서가 동기화되도록 확장해 보세요.
2. `Points`를 사용해 `y = sin(x) + 노이즈` 데이터 200개를 산점도로 그리고, 그 위에 `Line`으로 원본 `sin(x)` 곡선을 겹쳐 표시해 보세요.
3. 12.5절의 `push_sample`에서 `dt`를 고정값 `0.05` 대신 `ctx.input(|i| i.stable_dt as f64)`로 교체해 실제 경과 시간과 X축이 정확히 일치하도록 개선해 보세요.
4. `BarChart`에 `.horizontal()` 메서드를 적용해 가로 방향 막대 차트로 바꾸고, 가장 부하가 높은 코어 1개만 노란색으로 강조 표시해 보세요.
5. `Plot::new(...)`에 `custom_x_axes` 또는 `x_axis_formatter`를 적용해 X축 눈금이 `12.5` 대신 `"12.5s"` 형식으로 표시되도록 커스터마이징해 보세요.

---

📖 [◀ 이전: 11장. Painter를 이용한 커스텀 2D 드로잉](ch11-Painter커스텀드로잉.md) | [목차](00-목차.md) | [다음: 13장. 모달, 팝업, 드래그 앤 드롭과 단축키 ▶](ch13-모달드래그앤드롭단축키.md)
