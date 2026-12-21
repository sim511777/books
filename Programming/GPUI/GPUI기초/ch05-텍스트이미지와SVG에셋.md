# 5장. 텍스트, 이미지와 SVG 에셋

📖 [◀ 이전: 4장. Flexbox와 Grid 레이아웃](ch04-Flexbox와Grid레이아웃.md) | [목차](00-목차.md) | [다음: 6장. Entity와 상태 관리 ▶](ch06-Entity와상태관리.md)

---

지금까지 우리는 사각형 컨테이너(`div`)를 스타일링하고 Flexbox와 Grid로 배치하는 방법을 익혔습니다. 하지만 진짜 데스크톱 애플리케이션이 생명력을 얻으려면 **읽기 쉬운 타이포그래피**, **선명한 벡터 아이콘(SVG)**, 그리고 **고해상도 비트맵 이미지**가 조화롭게 어우러져야 합니다.

특히 코드 에디터 Zed의 엔진으로 탄생한 GPUI는 텍스트 렌더링과 에셋 관리에 매우 진지한 설계 결정을 담고 있습니다. 매 프레임(초당 60~120회) UI 트리를 새로 구성할 때 문자열 복사 비용을 없애는 `SharedString`, 문단 일부만 정밀하게 강조하는 `StyledText`, 실행 파일 안에 SVG와 이미지를 안전하게 묶어 넣는 `AssetSource` 트레이트가 대표적입니다. 이 장에서는 텍스트와 시각 에셋을 다루는 GPUI의 모든 핵심 기법을 살펴보겠습니다.

---

## 5.1 `SharedString`: 왜 `String` 대신 쓰는가?

GPUI API 문서를 보다 보면 `&str`이나 `String` 대신 **`SharedString`**이라는 타입이 곳곳에 등장합니다. 버튼 라벨, 윈도우 제목, 에셋 경로, 폰트 이름까지 거의 모든 문자열 인터페이스가 `impl Into<SharedString>`을 받습니다.

`SharedString`의 내부 구조는 매우 명쾌합니다.

```rust
// 개념적 표현 (실제 gpui::SharedString의 핵심 설계)
pub enum SharedString {
    Static(&'static str),
    Owned(Arc<str>),
}
```

### 매 프레임 렌더링 시 힙 복사 방지

GPUI의 `Render::render` 메서드는 상태가 바뀔 때마다 호출되어 새로운 엘리먼트 트리를 생성합니다. 만약 컴포넌트가 보유한 제목이나 리스트 항목 수천 개가 일반 `String`이라면, `render()`에서 엘리먼트에 소유권을 넘길 때마다 `.clone()`으로 **매번 힙 메모리를 새로 할당하고 바이트를 복사**해야 합니다.

`SharedString`은 이 문제를 두 가지 경로로 원천 차단합니다.

1. **문자열 리터럴(`&'static str`)**: `SharedString::new_static("저장")` 또는 `"저장".into()`는 힙 할당이 전혀 없는 정적 참조로 저장됩니다. 복제(`.clone()`)는 포인터와 길이 복사뿐입니다.
2. **동적 문자열(`String` / `Arc<str>`)**: `SharedString::from(format!("항목 {i}"))`처럼 런타임에 생성된 문자열은 내부적으로 불변 `Arc<str>`로 감싸집니다. 이후 매 프레임마다 `.clone()`을 호출해도 실제 문자열 데이터는 복사되지 않고 **원자적 참조 카운트만 1 증가**합니다.

```rust
use gpui::{div, prelude::*, SharedString};

struct DocumentHeader {
    // String 대신 SharedString으로 보관하면 render()에서 clone()이 O(1) 비용!
    title: SharedString,
    subtitle: SharedString,
}

impl DocumentHeader {
    fn new(file_name: String) -> Self {
        Self {
            title: SharedString::from(file_name), // 1회만 Arc<str>로 변환
            subtitle: SharedString::new_static("수정됨"), // 힙 할당 0
        }
    }

    fn view(&self) -> impl IntoElement {
        div()
            .flex()
            .gap_2()
            .child(self.title.clone())     // O(1) 참조 카운트 증가
            .child(self.subtitle.clone())  // O(1) 정적 포인터 복사
    }
}
```

> **팁**: 엔티티나 컴포넌트 구조체에 UI에 표시할 문자열 필드를 저장할 때는 습관적으로 `String`보다 `SharedString`을 선택하세요. 잦은 리렌더링 상황에서도 메모리 할당 부담이 크게 줄어듭니다.

---

## 5.2 타이포그래피와 텍스트 스타일링

GPUI의 텍스트 스타일링 역시 `Styled` 트레이트 메서드로 일관되게 제공되며, 부모 엘리먼트에 설정한 텍스트 속성은 자식 엘리먼트로 자연스럽게 상속됩니다.

### 글꼴 크기와 줄 높이

| 메서드 | 글꼴 크기 (`rem`) | 기본 픽셀 (`16px` 기준) | 용도 |
| :--- | :--- | :--- | :--- |
| `.text_xs()` | `0.75rem` | `12px` | 상태바, 배지, 보조 캡션 |
| `.text_sm()` | `0.875rem` | `14px` | 일반 UI 라벨, 사이드바 항목 |
| `.text_base()` | `1.0rem` | `16px` | 표준 본문 |
| `.text_lg()` | `1.125rem` | `18px` | 카드 제목 |
| `.text_xl()` | `1.25rem` | `20px` | 섹션 헤더 |
| `.text_2xl()` | `1.5rem` | `24px` | 페이지 제목 |
| `.text_3xl()` | `1.875rem` | `30px` | 히어로 타이틀 |

직접 크기를 지정하고 싶다면 `.text_size(px(15.))`를, 줄 간격은 `.line_height(rems(1.5))` 또는 `.line_height(relative(1.6))`처럼 지정합니다.

### 굵기, 서체, 장식, 말줄임

```rust
use gpui::{div, prelude::*, px, relative, rgb, FontWeight};

fn typography_showcase() -> impl IntoElement {
    div()
        .w(px(360.))
        .flex()
        .flex_col()
        .gap_3()
        .child(
            div()
                .text_xl()
                .font_weight(FontWeight::BOLD)
                .font_family("Pretendard")
                .child("선명한 타이포그래피 계층"),
        )
        .child(
            div()
                .text_sm()
                .line_height(relative(1.6))
                .text_color(rgb(0xbac2de))
                .child("본문 텍스트는 충분한 줄 높이(1.5~1.6배)를 주면 한글 가독성이 크게 높아집니다."),
        )
        .child(
            div()
                .flex()
                .gap_3()
                .child(div().italic().child("기울임체 텍스트"))
                .child(div().underline().child("밑줄 강조 텍스트"))
                .child(div().line_through().text_color(rgb(0x6c7086)).child("취소선 텍스트")),
        )
        // 한 줄 말줄임(...) 처리: whitespace_nowrap + overflow_hidden + truncate
        .child(
            div()
                .w(px(240.))
                .overflow_hidden()
                .whitespace_nowrap()
                .truncate()
                .text_sm()
                .child("아주 긴 파일 이름이나 제목은 한 줄에서 깔끔하게 말줄임표로 처리됩니다."),
        )
}
```

### `StyledText`: 한 문단 안에서 부분 강조하기

검색 결과에서 일치하는 키워드만 노란색 배경으로 하이라이트하거나, 문장 중간의 특정 단어만 굵고 파란색으로 강조하고 싶을 때가 있습니다. `div`를 여러 개 가로로 붙이면 자동 줄바꿈이 부자연스러워지지만, **`StyledText`**를 사용하면 하나의 연속된 문단 안에서 바이트 범위별로 다른 스타일을 적용할 수 있습니다.

```rust
use gpui::{hsla, rgb, FontWeight, HighlightStyle, StyledText, UnderlineStyle};

fn highlighted_paragraph() -> StyledText {
    let text = "GPUI는 Rust로 작성된 고성능 GPU 가속 GUI 프레임워크입니다.";

    // 중요: 범위(Range<usize>)는 문자 개수가 아니라 UTF-8 바이트 인덱스입니다!
    let rust_start = text.find("Rust").unwrap();
    let rust_range = rust_start..(rust_start + "Rust".len());

    let gpu_start = text.find("GPU 가속").unwrap();
    let gpu_range = gpu_start..(gpu_start + "GPU 가속".len());

    StyledText::new(text).with_highlights([
        (
            rust_range,
            HighlightStyle {
                color: Some(rgb(0xfab387).into()),
                font_weight: Some(FontWeight::BOLD),
                ..Default::default()
            },
        ),
        (
            gpu_range,
            HighlightStyle {
                color: Some(rgb(0x89b4fa).into()),
                background_color: Some(hsla(217.0 / 360.0, 0.92, 0.76, 0.18)),
                underline: Some(UnderlineStyle {
                    thickness: gpui::px(1.),
                    color: Some(rgb(0x89b4fa).into()),
                    wavy: false,
                }),
                ..Default::default()
            },
        ),
    ])
}
```

> **주의**: `StyledText::with_highlights`에 전달하는 `Range<usize>`는 반드시 **UTF-8 바이트 경계**와 일치해야 하며, **시작 인덱스 기준으로 오름차순 정렬**되어 있어야 합니다. 한글 한 글자는 UTF-8에서 3바이트를 차지하므로 숫자 인덱스를 하드코딩하지 말고 위 예제처럼 `str::find()`나 `str::match_indices()`로 안전하게 바이트 범위를 구하세요.

---

## 5.3 한글 폰트, 시스템 폴백과 커스텀 폰트 로딩

데스크톱 앱을 한국어 사용자를 대상으로 배포할 때 가장 먼저 점검해야 할 것이 폰트입니다.

### OS별 시스템 폰트 폴백

GPUI는 플랫폼 네이티브 텍스트 시스템(macOS CoreText, Windows DirectWrite, Linux fontconfig/cosmic-text)을 활용합니다. 기본 지정된 영문 폰트에 한글 글리프(Glyph)가 없으면 OS의 **폰트 폴백(Font Fallback)** 체인이 동작해 macOS에서는 Apple SD Gothic Neo, Windows에서는 맑은 고딕(Malgun Gothic), Linux에서는 Noto Sans CJK 등으로 자동 대체됩니다.

하지만 OS마다 기본 폴백 폰트의 굵기나 기준선(baseline) 높이가 미묘하게 달라 플랫폼 간 UI 일관성이 깨질 수 있습니다. 브랜드 정체성과 모든 OS에서 동일한 한글 품질을 보장하려면 **커스텀 폰트(예: Pretendard, Noto Sans KR, JetBrains Mono)**를 직접 번들링해 로드하는 것이 가장 확실합니다.

### `cx.text_system().add_fonts(...)`로 커스텀 폰트 등록

애플리케이션 시작 시점(`Application::new().run(...)` 클로저 내부)에 `.ttf` 또는 `.otf` 폰트 바이트를 텍스트 시스템에 등록하면, 이후 어느 뷰에서나 `.font_family("...")`로 즉시 사용할 수 있습니다.

```rust
use std::borrow::Cow;
use gpui::{Application, App};

// 컴파일 타임에 폰트 바이너리를 실행 파일에 포함
const PRETENDARD_REGULAR: &[u8] = include_bytes!("../assets/fonts/Pretendard-Regular.ttf");
const PRETENDARD_BOLD: &[u8] = include_bytes!("../assets/fonts/Pretendard-Bold.ttf");

fn main() {
    Application::new().run(|cx: &mut App| {
        // 커스텀 폰트를 텍스트 시스템에 등록
        cx.text_system()
            .add_fonts(vec![
                Cow::Borrowed(PRETENDARD_REGULAR),
                Cow::Borrowed(PRETENDARD_BOLD),
            ])
            .expect("커스텀 폰트 등록 실패");

        // 이후 루트 div에 .font_family("Pretendard") 지정
    });
}
```

Regular, Medium, Bold처럼 여러 굵기의 폰트 파일을 함께 `add_fonts`에 넘기면 `.font_weight(FontWeight::BOLD)`를 호출했을 때 GPUI가 해당 패밀리 안에서 가장 알맞은 굵기의 폰트 파일을 자동으로 매칭합니다.

---

## 5.4 `AssetSource` 트레이트와 에셋 임베딩

아이콘 SVG나 앱 로고 이미지를 디스크의 상대 경로로 불러오면 실행 파일의 작업 디렉터리(Working Directory)가 바뀔 때마다 파일을 찾지 못해 앱이 깨집니다. GPUI는 에셋 로딩 방식을 추상화하는 **`AssetSource`** 트레이트를 제공하며, 보통 `rust-embed` 크레이트와 결합해 모든 에셋을 **단일 실행 바이너리 안에 안전하게 임베딩**합니다.

### 의존성 추가 (`Cargo.toml`)

```toml
[dependencies]
gpui = "0.2"
anyhow = "1"
rust-embed = "8"
```

### `AssetSource` 구현과 등록

프로젝트 루트에 `assets/` 폴더를 만들고 그 안에 `icons/search.svg`, `images/avatar.png` 등을 배치한 뒤, 다음과 같이 `Assets` 구조체를 정의합니다.

```rust
use std::borrow::Cow;
use gpui::{App, Application, AssetSource, Result, SharedString};
use rust_embed::RustEmbed;

#[derive(RustEmbed)]
#[folder = "assets"]
#[include = "icons/*.svg"]
#[include = "images/*"]
pub struct Assets;

impl AssetSource for Assets {
    fn load(&self, path: &str) -> Result<Option<Cow<'static, [u8]>>> {
        if path.is_empty() {
            return Ok(None);
        }
        Ok(Self::get(path).map(|file| file.data))
    }

    fn list(&self, path: &str) -> Result<Vec<SharedString>> {
        Ok(Self::iter()
            .filter_map(|p| {
                if p.starts_with(path) {
                    Some(SharedString::from(p.into_owned()))
                } else {
                    None
                }
            })
            .collect())
    }
}

fn main() {
    // with_assets(Assets)로 앱 전체에 에셋 소스 연결
    Application::new()
        .with_assets(Assets)
        .run(|cx: &mut App| {
            // 창 열기...
        });
}
```

> **참고**: `rust-embed`는 디버그 빌드에서는 디스크의 `assets/` 폴더에서 실시간으로 읽고, 릴리스 빌드(`cargo build --release`)에서는 바이너리 내부로 에셋을 완전히 내장합니다. 덕분에 개발 편의성과 단일 바이너리 배포의 장점을 모두 누릴 수 있습니다.

---

## 5.5 SVG 아이콘 렌더링

데스크톱 UI의 아이콘은 다양한 DPI(1x, 2x, 3x)와 크기에 대응해야 하므로 비트맵보다 **SVG 벡터 포맷**이 압도적으로 유리합니다. GPUI는 내장 SVG 래스터라이저를 통해 현재 화면 배율에 맞춰 선명한 텍스처를 GPU 아틀라스에 캐싱해 그려 줍니다.

### `svg()` 엘리먼트와 `text_color` 동적 채색 원리

GPUI에서 SVG를 렌더링할 때 가장 독특한 점은 **`.text_color(...)`로 아이콘의 색상을 동적으로 바꾼다**는 것입니다.

```rust
use gpui::{div, prelude::*, px, rgb, svg};

fn search_input_bar() -> impl IntoElement {
    div()
        .group("search-bar")
        .w(px(320.))
        .px_3()
        .py_2()
        .rounded_lg()
        .bg(rgb(0x181825))
        .border_1()
        .border_color(rgb(0x313244))
        .hover(|s| s.border_color(rgb(0x89b4fa)))
        .flex()
        .items_center()
        .gap_2()
        .child(
            svg()
                .path("icons/search.svg")          // AssetSource 기준 경로
                .size_4()                          // 16px x 16px (반드시 크기 지정!)
                .flex_shrink_0()
                .text_color(rgb(0x6c7086))         // 기본 아이콘 색상
                .group_hover("search-bar", |s| s.text_color(rgb(0x89b4fa))),
        )
        .child(
            div()
                .text_sm()
                .text_color(rgb(0xa6adc8))
                .child("파일 또는 명령 검색..."),
        )
}
```

어떻게 `.text_color(...)`가 SVG 색상을 바꿀 수 있을까요? GPUI는 기본적으로 단색(Monochrome) 아이콘 SVG를 **알파 마스크(Alpha Mask)**로 래스터화한 뒤, GPU 셰이더에서 해당 엘리먼트의 현재 `text_color`를 곱해 색상을 입힙니다. 이 설계 덕분에 다음과 같은 장점이 생깁니다.

- 하나의 `search.svg` 파일만으로 다크 모드, 라이트 모드, 호버 상태, 비활성 상태, 오류 강조 상태의 아이콘을 **모두 재사용**할 수 있습니다.
- 부모 `div`에 `.text_color(...)`를 지정하면 내부 텍스트와 SVG 아이콘이 **자동으로 같은 색상**을 상속받아 시각적 통일감이 유지됩니다.

> **주의**: `svg()` 엘리먼트는 반드시 `.size_4()`, `.w(px(20.)).h(px(20.))`처럼 **명시적인 크기**를 주어야 화면에 나타납니다. 또한 SVG 파일 원본 자체가 다색 일러스트라면 마스크 처리로 단색화될 수 있으므로, 다색 그래픽은 비트맵 이미지로 두거나 경로가 단순한 단색 아이콘 SVG(Lucide, Heroicons 등)를 사용하는 것이 좋습니다.

---

## 5.6 비트맵 이미지 렌더링

프로필 아바타, 앨범 커버, 문서 썸네일처럼 사진이나 다색 비트맵 이미지(PNG, JPEG, WebP, GIF 등)를 표시할 때는 **`img(...)`** 엘리먼트를 사용합니다.

### `ImageSource`의 다양한 입력 형태

`img(...)`는 `impl Into<ImageSource>`를 받으므로 상황에 따라 여러 출처에서 이미지를 로드할 수 있습니다.

1. **임베딩된 에셋 경로 (`&str` / `SharedString`)**: `AssetSource`를 통해 불러옵니다.
   ```rust
   img("images/banner.png")
   ```
2. **로컬 파일 시스템 경로 (`PathBuf` / `&Path`)**: 사용자가 선택한 디스크 이미지를 불러옵니다.
   ```rust
   img(std::path::PathBuf::from("C:/Users/demo/Pictures/photo.jpg"))
   ```
3. **메모리 내 바이트 (`Arc<gpui::Image>`)**: 네트워크에서 내려받았거나 동적으로 생성한 PNG/JPEG 바이트를 직접 넘깁니다.
   ```rust
   use std::sync::Arc;
   use gpui::{img, Image, ImageFormat};

   let bytes: Vec<u8> = load_png_bytes_from_memory();
   let image = Arc::new(Image::from_bytes(ImageFormat::Png, bytes));
   let element = img(image);
   ```

> **참고**: `img(...)`는 이미지 디코딩을 백그라운드에서 비동기로 처리한 뒤 GPU 텍스처로 업로드하고 캐싱합니다. 이미지가 아직 로드되지 않은 짧은 순간에는 빈 공간으로 남거나 `.with_fallback(...)`으로 지정한 대체 엘리먼트가 표시됩니다.

### `ObjectFit`으로 비율 유지하기

이미지의 원본 가로세로 비율이 컨테이너와 다를 때 어떻게 맞출지는 `.object_fit(...)`으로 결정합니다.

| `ObjectFit` 옵션 | 동작 방식 | 주로 쓰이는 곳 |
| :--- | :--- | :--- |
| `ObjectFit::Cover` | 비율을 유지하며 컨테이너를 빈틈없이 채움 (넘치는 가장자리는 잘림) | 원형 아바타, 카드 배너 썸네일 |
| `ObjectFit::Contain` | 비율을 유지하며 이미지 전체가 보이도록 맞춤 (여백이 생길 수 있음) | 제품 사진, 이미지 뷰어 |
| `ObjectFit::Fill` | 비율을 무시하고 컨테이너 크기에 강제로 늘림 | 배경 패턴 |
| `ObjectFit::ScaleDown` | 원본보다 커지지 않으면서 `Contain`처럼 축소만 수행 | 작은 아이콘 원본 표시 |

### 실전 예제: 둥근 아바타와 썸네일 카드

지금까지 배운 `SharedString`, 타이포그래피, `StyledText`, `svg()`, `img()`, `ObjectFit::Cover`를 한데 모아 세련된 미디어 썸네일 카드를 구성해 봅시다.

```rust
use gpui::{
    div, img, prelude::*, px, rgb, svg, FontWeight, HighlightStyle, ObjectFit, SharedString,
    StyledText,
};

struct ArticleCard {
    thumbnail_path: SharedString,
    avatar_path: SharedString,
    author: SharedString,
    title: SharedString,
    summary: SharedString,
    highlight_keyword: SharedString,
    likes: usize,
}

impl ArticleCard {
    fn render_card(&self) -> impl IntoElement {
        // 요약문에서 키워드 위치 찾아 하이라이트
        let summary_text = self.summary.clone();
        let highlights = summary_text
            .find(self.highlight_keyword.as_ref())
            .map(|start| {
                let end = start + self.highlight_keyword.len();
                vec![(
                    start..end,
                    HighlightStyle {
                        color: Some(rgb(0x89b4fa).into()),
                        font_weight: Some(FontWeight::SEMIBOLD),
                        ..Default::default()
                    },
                )]
            })
            .unwrap_or_default();

        div()
            .w(px(340.))
            .rounded_xl()
            .overflow_hidden() // 상단 썸네일이 카드의 둥근 모서리에 맞춰 깔끔히 잘림
            .bg(rgb(0x1e1e2e))
            .border_1()
            .border_color(rgb(0x313244))
            .flex()
            .flex_col()
            // 1. 상단 16:9 썸네일 이미지
            .child(
                img(self.thumbnail_path.clone())
                    .w_full()
                    .h(px(180.))
                    .object_fit(ObjectFit::Cover),
            )
            // 2. 하단 텍스트 및 작성자 정보 영역
            .child(
                div()
                    .p_4()
                    .flex()
                    .flex_col()
                    .gap_3()
                    .child(
                        div()
                            .text_base()
                            .font_weight(FontWeight::BOLD)
                            .text_color(rgb(0xcdd6f4))
                            .overflow_hidden()
                            .whitespace_nowrap()
                            .truncate()
                            .child(self.title.clone()),
                    )
                    .child(
                        div()
                            .text_sm()
                            .text_color(rgb(0xa6adc8))
                            .child(StyledText::new(summary_text).with_highlights(highlights)),
                    )
                    // 3. 작성자 원형 아바타 + 좋아요 SVG 아이콘
                    .child(
                        div()
                            .pt_2()
                            .border_t_1()
                            .border_color(rgb(0x313244))
                            .flex()
                            .items_center()
                            .justify_between()
                            .child(
                                div()
                                    .flex()
                                    .items_center()
                                    .gap_2()
                                    .child(
                                        // 둥근 아바타: 정사각형 + rounded_full + ObjectFit::Cover
                                        img(self.avatar_path.clone())
                                            .size_7()
                                            .rounded_full()
                                            .object_fit(ObjectFit::Cover),
                                    )
                                    .child(
                                        div()
                                            .text_xs()
                                            .text_color(rgb(0xbac2de))
                                            .child(self.author.clone()),
                                    ),
                            )
                            .child(
                                div()
                                    .flex()
                                    .items_center()
                                    .gap_1()
                                    .text_color(rgb(0xf38ba8))
                                    .child(
                                        svg()
                                            .path("icons/heart.svg")
                                            .size_4()
                                            .text_color(rgb(0xf38ba8)),
                                    )
                                    .child(div().text_xs().child(format!("{}", self.likes))),
                            ),
                    ),
            )
    }
}
```

위 코드에서 썸네일 이미지가 카드 상단 모서리를 깔끔하게 따르도록 부모 카드에 `.overflow_hidden()`을 걸었고, 작성자 아바타는 `.size_7().rounded_full().object_fit(ObjectFit::Cover)` 조합으로 어떤 비율의 프로필 사진이 들어와도 찌그러지지 않는 완벽한 원형으로 렌더링되도록 설계했습니다.

---

## 요약

- **`SharedString`**은 정적 `&'static str` 또는 참조 카운트 기반 `Arc<str>`을 감싼 타입으로, 매 프레임 렌더링 시 불필요한 힙 복사를 없애 줍니다.
- 타이포그래피는 `text_xs()`~`text_3xl()`, `font_weight()`, `font_family()`, `line_height()`, `truncate()` 등으로 세밀하게 제어하며, 한 문단 내 부분 강조에는 UTF-8 바이트 범위를 사용하는 **`StyledText`**를 활용합니다.
- 플랫폼 간 일관된 한글 렌더링이 필요할 때는 `cx.text_system().add_fonts(...)`로 커스텀 폰트를 등록합니다.
- **`AssetSource`** 트레이트를 `rust-embed`와 결합해 `Application::new().with_assets(Assets)`로 등록하면 SVG와 이미지를 단일 바이너리에 안전하게 내장할 수 있습니다.
- **`svg()`** 엘리먼트는 명시적인 크기를 지정해야 하며, GPUI가 알파 마스크로 래스터화하므로 `.text_color(...)`로 아이콘 색상을 동적으로 바꿀 수 있습니다.
- **`img()`** 엘리먼트는 에셋 경로, 로컬 파일 경로, 메모리 바이트(`Arc<Image>`)를 모두 지원하며, `ObjectFit::Cover`와 `rounded_full()`·`overflow_hidden()`을 조합해 아바타와 썸네일 카드를 손쉽게 구현할 수 있습니다.

---

## 연습문제

1. **성능 분석**: 1,000개의 항목을 가진 리스트 뷰에서 각 항목의 제목을 `String`으로 보관해 `render()`마다 `.clone()`하는 경우와 `SharedString`으로 보관하는 경우, 메모리 할당 측면에서 어떤 차이가 발생하는지 설명해 보세요.
2. **UTF-8 바이트 범위 실습**: 문자열 `"러스트와 GPUI로 만드는 빠른 GUI 앱"`에서 `"러스트"`와 `"GUI"` 두 단어에 서로 다른 배경색과 굵기를 입히는 `StyledText` 함수를 작성해 보세요. (하드코딩 숫자 대신 `find`를 사용하고, 두 하이라이트가 올바른 오름차순으로 전달되는지 확인하세요.)
3. **에셋 임베딩 구성**: `assets/icons/` 폴더에 임의의 SVG 아이콘 3개를 배치하고, `RustEmbed`와 `AssetSource`를 구현해 가로 아이콘 툴바를 렌더링해 보세요. 각 버튼에 호버할 때 아이콘 색상이 회색에서 파란색으로 바뀌도록 `group_hover`와 `.text_color()`를 연결합니다.
4. **이미지 맞춤 비교**: 가로로 긴 직사각형 사진(`800x400`) 하나를 `200x200` 정사각형 컨테이너 3개에 각각 `ObjectFit::Cover`, `ObjectFit::Contain`, `ObjectFit::Fill`로 나란히 렌더링하고 시각적 차이를 비교해 보세요.
5. **로딩 실패 대비 아바타 컴포넌트**: 에셋 이미지 경로(`Option<SharedString>`)와 사용자 이니셜(`SharedString`)을 받아, 이미지 경로가 `Some(path)`이면 원형 `img`를 표시하고 `None`이면 파스텔 배경 위에 이니셜 텍스트를 중앙 정렬해 보여 주는 `render_avatar` 헬퍼 함수를 작성해 보세요.

---

📖 [◀ 이전: 4장. Flexbox와 Grid 레이아웃](ch04-Flexbox와Grid레이아웃.md) | [목차](00-목차.md) | [다음: 6장. Entity와 상태 관리 ▶](ch06-Entity와상태관리.md)
