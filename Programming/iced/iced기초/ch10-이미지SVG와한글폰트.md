# 10장. 이미지, SVG와 한글 폰트

📖 [◀ 이전: 9장. 테마(Theme), 팔레트와 커스텀 스타일](ch09-테마와커스텀스타일.md) | [목차](00-목차.md) | [다음: 11장. 대규모 앱을 위한 화면/컴포넌트 분리 ▶](ch11-컴포넌트분리.md)

---

실전 GUI 앱은 텍스트와 버튼만으로 이루어지지 않습니다. 프로필 사진이나 썸네일 같은 래스터 이미지(PNG, JPEG, WebP), 해상도에 관계없이 선명한 SVG 아이콘, 그리고 깨지지 않고 미려하게 렌더링되는 **한글 폰트**가 필수적입니다.

iced는 컴파일 속도와 바이너리 크기를 줄이기 위해 이미지와 SVG 기능을 **선택적 Cargo 피처(feature)**로 분리해 두었습니다. 또한 시스템에 한글 폰트가 없더라도 항상 동일한 모양을 보장할 수 있도록 폰트 내장 및 동적 로딩 API를 제공합니다. 이 장에서는 이미지, SVG, 한글 폰트를 다루는 표준 패턴을 익힙니다.

---

## 1. Cargo 피처 활성화하기

먼저 `Cargo.toml`에서 `image`와 `svg` 피처를 켭니다. 필요에 따라 `tokio`나 다른 피처와 함께 나열할 수 있습니다.

```toml
[dependencies]
iced = { version = "0.13", features = ["image", "svg"] }
```

> **참고**: `image` 피처는 내부적으로 Rust `image` 크레이트를 사용해 PNG, JPEG, GIF, WebP 등의 디코딩을 지원합니다. 특정 포맷만 쓰고 싶거나 디코딩 최적화가 필요하다면 의존성을 확인하세요. `svg` 피처는 `resvg` 기반 벡터 렌더링을 활성화합니다.

---

## 2. 래스터 이미지(`image`) 위젯

`iced::widget::image` 위젯은 `image::Handle`을 통해 이미지 데이터를 받습니다. 핸들은 내부적으로 참조 카운팅(`Arc`)을 사용하므로 `view()`가 자주 호출되어도 이미지 버퍼를 매번 복사하지 않습니다.

### 2.1 `image::Handle` 생성 방법 세 가지

| 메서드 | 입력 | 활용 상황 |
| :--- | :--- | :--- |
| `Handle::from_path(path)` | 파일 경로 (`PathBuf` / `&str`) | 사용자가 연 파일, 디스크에 저장된 리소스 |
| `Handle::from_bytes(bytes)` | 인코딩된 바이트 (`Vec<u8>`, `&'static [u8]`) | `include_bytes!` 내장 리소스, HTTP 응답 바이트 |
| `Handle::from_rgba(w, h, pixels)` | 디코딩된 RGBA8 픽셀 버퍼 | 절차적 이미지 생성, 카메라/캔버스 출력 |

```rust
use iced::widget::{column, container, image, text};
use iced::{ContentFit, Element, Length};

struct GalleryApp {
    embedded_photo: image::Handle,
    generated_icon: image::Handle,
}

impl Default for GalleryApp {
    fn default() -> Self {
        // 1) 바이너리에 포함된 PNG/JPEG 바이트 사용 (파일이 존재한다고 가정)
        // let embedded_photo = image::Handle::from_bytes(
        //     include_bytes!("../assets/sample.png").as_slice()
        // );

        // 2) 디스크 경로에서 로드
        let embedded_photo = image::Handle::from_path("assets/sample.png");

        // 3) 코드로 직접 RGBA8 픽셀 생성 (64x64 그라데이션)
        let size = 64u32;
        let mut pixels = Vec::with_capacity((size * size * 4) as usize);
        for y in 0..size {
            for x in 0..size {
                pixels.push((x * 4) as u8);       // R
                pixels.push((y * 4) as u8);       // G
                pixels.push(180);                  // B
                pixels.push(255);                  // A
            }
        }
        let generated_icon = image::Handle::from_rgba(size, size, pixels);

        Self {
            embedded_photo,
            generated_icon,
        }
    }
}

impl GalleryApp {
    fn view<Message>(&self) -> Element<'_, Message> {
        let hero = image(&self.embedded_photo)
            .width(Length::Fixed(320.0))
            .height(Length::Fixed(200.0))
            .content_fit(ContentFit::Cover);

        let badge = image(&self.generated_icon)
            .width(Length::Fixed(64.0))
            .height(Length::Fixed(64.0));

        container(
            column![
                text("이미지 위젯 데모").size(22),
                hero,
                badge,
            ]
            .spacing(16),
        )
        .padding(20)
        .into()
    }
}
```

> **주의**: `image::Handle::from_bytes(...)`나 `from_path(...)`는 `view()` 함수 안에서 매 프레임 새로 호출하기보다, 앱 상태(`struct`)에 한 번 만들어 보관해 두고 `&self.handle`로 참조해 넘기세요. 그래야 불필요한 파일 I/O와 캐시 미스를 피할 수 있습니다.

### 2.2 `ContentFit`으로 비율과 잘림 제어하기

이미지 원본 비율과 위젯 크기가 다를 때 `.content_fit(...)`으로 동작을 지정합니다.

| `ContentFit` 값 | 동작 설명 |
| :--- | :--- |
| `ContentFit::Contain` (기본값) | 비율을 유지하면서 위젯 안에 전체가 보이도록 축소/확대(여백 발생 가능) |
| `ContentFit::Cover` | 비율을 유지하면서 위젯을 빈틈없이 채움(넘치는 영역은 잘림) |
| `ContentFit::Fill` | 비율을 무시하고 위젯 크기에 맞춰 늘림 |
| `ContentFit::ScaleDown` | 원본보다 클 때만 축소하고, 작으면 원본 크기 유지 |
| `ContentFit::None` | 크기 조절 없이 원본 픽셀 크기 그대로 표시 |

---

## 3. SVG 아이콘과 테마 색상 연동

아이콘이나 로고는 래스터 이미지보다 **SVG**가 훨씬 유리합니다. HiDPI(레티나) 디스플레이에서도 깨지지 않고, 단색 아이콘이라면 iced 테마 색상에 맞춰 동적으로 색을 바꿀 수 있습니다.

### 3.1 `svg::Handle`과 `svg::Style`

`svg` 위젯의 `.style(...)` 클로저는 `svg::Style { color: Option<Color> }`를 반환합니다. `color`에 `Some(색상)`을 지정하면 SVG 내부 도형이 해당 색으로 단색 틴트(tint)됩니다.

```rust
use iced::widget::{button, row, svg, text};
use iced::{Alignment, Element, Length, Theme};

const CHECK_ICON: &[u8] = br#"
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
  <polyline points="20 6 9 17 4 12"/>
</svg>
"#;

struct IconApp {
    check_handle: svg::Handle,
}

impl Default for IconApp {
    fn default() -> Self {
        Self {
            check_handle: svg::Handle::from_memory(CHECK_ICON),
        }
    }
}

#[derive(Debug, Clone)]
enum Message {
    Confirm,
}

impl IconApp {
    fn view(&self) -> Element<'_, Message> {
        let icon = svg(&self.check_handle)
            .width(Length::Fixed(18.0))
            .height(Length::Fixed(18.0))
            .style(|theme: &Theme, _status| svg::Style {
                color: Some(theme.extended_palette().primary.base.text),
            });

        button(
            row![icon, text("확인")]
                .spacing(8)
                .align_y(Alignment::Center),
        )
        .padding([8, 16])
        .on_press(Message::Confirm)
        .style(button::primary)
        .into()
    }
}
```

### 3.2 실전 SVG 아이콘 관리 팁

- **파일로 관리하기**: 아이콘이 많아지면 `assets/icons/` 디렉터리에 `.svg` 파일을 두고 `include_bytes!("../assets/icons/check.svg")`로 바이너리에 포함하면 배포 시 별도 리소스 폴더를 챙기지 않아도 됩니다.
- **상태별 색상 변경**: `svg::Status::Hovered`를 검사해 마우스를 올렸을 때만 아이콘 색상을 `primary.base.color`로 강조할 수 있습니다.
- **복잡한 일러스트 SVG**: 여러 색상이 섞인 일러스트 SVG에 `color: Some(...)`을 지정하면 모든 색이 단색으로 덮어씌워지므로, 다색 SVG에는 `color: None`을 유지하세요.

---

## 4. 한글 폰트 설정과 렌더링

영문 앱과 달리 한글 GUI 앱에서 가장 먼저 부딪히는 문제는 **네모(두부, `□□□`) 깨짐**과 플랫폼별 폰트 차이입니다. iced는 시스템 폰트를 탐색하지만, 리눅스 컨테이너나 미니멀 환경에서는 한글 폰트가 설치되어 있지 않을 수 있습니다. 가장 안전한 방법은 **`Noto Sans KR`** 또는 **`Pretendard`** 같은 오픈소스 한글 폰트를 앱에 내장(embed)하는 것입니다.

### 4.1 애플리케이션 시작 시 기본 한글 폰트 내장하기

`iced::application` 빌더의 `.font(...)`으로 폰트 바이트를 등록하고, `.default_font(...)`으로 기본 폰트를 지정합니다.

```rust
use iced::Font;

// fonts/Pretendard-Regular.ttf 파일이 프로젝트에 있다고 가정
const PRETENDARD_REGULAR: &[u8] = include_bytes!("../fonts/Pretendard-Regular.ttf");
const PRETENDARD_BOLD: &[u8] = include_bytes!("../fonts/Pretendard-Bold.ttf");

const APP_FONT: Font = Font::with_name("Pretendard");

pub fn main() -> iced::Result {
    iced::application("한글 폰트 데모", App::update, App::view)
        .font(PRETENDARD_REGULAR)
        .font(PRETENDARD_BOLD)
        .default_font(APP_FONT)
        .run()
}
```

> **참고**: `Font::with_name("Pretendard")`의 문자열은 파일 이름이 아니라 **폰트 내부 메타데이터의 패밀리 이름(Family Name)**과 정확히 일치해야 합니다. Windows에서는 폰트 파일을 더블 클릭해 표시되는 이름과 대소문자를 확인하세요.

### 4.2 굵기(`Weight`)와 스타일(`Style`) 지정하기

같은 패밀리 이름으로 Regular, Bold, Medium 등의 `.ttf` / `.otf` 파일을 모두 `.font(...)`으로 등록하면, `Font` 구조체의 `weight`와 `style` 필드로 굵기를 선택할 수 있습니다.

```rust
use iced::font::{Family, Stretch, Style, Weight};
use iced::widget::{column, text};
use iced::{Element, Font};

const BOLD_FONT: Font = Font {
    family: Family::Name("Pretendard"),
    weight: Weight::Bold,
    stretch: Stretch::Normal,
    style: Style::Normal,
};

fn typography_view<'a, Message: 'a>() -> Element<'a, Message> {
    column![
        text("굵은 제목 텍스트입니다").size(28).font(BOLD_FONT),
        text("기본 본문 텍스트입니다. 가독성을 위해 줄 간격을 조정할 수 있습니다.")
            .size(16)
            .line_height(1.5),
    ]
    .spacing(12)
    .into()
}
```

### 4.3 `Shaping::Advanced`로 한글·이모지·혼합 문자 깔끔하게 그리기

iced의 `text` 위젯은 성능을 위해 기본값으로 `Shaping::Basic`을 사용합니다. 대부분의 영문과 간단한 한글은 기본 셰이핑으로 그려지지만, **이모지, 특수 기호, 복잡한 다국어 조합(한글+일본어+아랍어 등)**이 섞여 있다면 `Shaping::Advanced`를 지정해야 글자가 깨지거나 폰트 폴백이 실패하지 않습니다.

```rust
use iced::widget::text;
use iced::Element;

fn rich_text<'a, Message: 'a>() -> Element<'a, Message> {
    text("안녕하세요! Rust + iced 🚀 한글과 이모지가 함께 표시됩니다.")
        .size(18)
        .shaping(text::Shaping::Advanced)
        .into()
}
```

> **팁**: `text_input`이나 `text_editor`도 기본 폰트가 한글을 지원하면 입력 중인 한글(IME 조합 포함)을 정상적으로 표시합니다. 단, 일부 리눅스 환경에서는 `winit`의 IME 설정에 주의가 필요할 수 있습니다.

### 4.4 런타임에 폰트 동적 로드하기 (`font::load`)

폰트 파일이 커서 시작 시 모두 `include_bytes!`로 포함하기 부담스럽다면, 12장에서 배울 `Task`와 `iced::font::load`를 조합해 필요한 시점에 비동기로 로드할 수 있습니다.

```rust
use iced::{font, Task};

#[derive(Debug, Clone)]
enum Message {
    FontLoaded(Result<(), font::Error>),
}

fn load_extra_font(bytes: Vec<u8>) -> Task<Message> {
    font::load(bytes).map(Message::FontLoaded)
}
```

---

## 5. 텍스트 줄바꿈(`Wrapping`)과 줄 간격

좁은 카드나 반응형 창에서 긴 한글 문장이 잘리지 않도록 하려면 `Wrapping`과 `line_height`를 적절히 설정해야 합니다.

| `text::Wrapping` | 동작 |
| :--- | :--- |
| `Wrapping::Word` (기본값) | 공백(단어) 단위로 줄바꿈 |
| `Wrapping::Glyph` | 글자 단위로 줄바꿈(긴 URL이나 띄어쓰기 없는 한글에 유용) |
| `Wrapping::WordOrGlyph` | 단어 단위를 우선하고, 한 단어가 줄보다 길면 글자 단위로 줄바꿈 |
| `Wrapping::None` | 줄바꿈하지 않음 |

```rust
use iced::widget::text;
use iced::{Element, Length};

fn wrapped_notice<'a, Message: 'a>(content: &'a str) -> Element<'a, Message> {
    text(content)
        .width(Length::Fill)
        .size(15)
        .line_height(1.6)
        .wrapping(text::Wrapping::WordOrGlyph)
        .into()
}
```

---

## 6. 종합 예제: 아이콘 + 생성 이미지 + 타이포그래피 카드

별도 에셋 파일 없이 바로 복사해서 실행해 볼 수 있는 예제입니다. 인라인 SVG 아이콘과 코드로 생성한 RGBA 배너 이미지를 사용합니다.

```rust
use iced::widget::{button, column, container, image, row, svg, text};
use iced::{border, Alignment, ContentFit, Element, Length, Theme};

pub fn main() -> iced::Result {
    iced::application("이미지·SVG·폰트 데모", MediaApp::update, MediaApp::view)
        .theme(|_| Theme::CatppuccinMocha)
        .window_size((540.0, 420.0))
        .run()
}

const STAR_SVG: &[u8] = br#"
<svg viewBox="0 0 24 24" fill="currentColor">
  <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
</svg>
"#;

struct MediaApp {
    banner: image::Handle,
    star_icon: svg::Handle,
    liked: bool,
}

impl Default for MediaApp {
    fn default() -> Self {
        Self {
            banner: build_gradient_banner(480, 160),
            star_icon: svg::Handle::from_memory(STAR_SVG),
            liked: false,
        }
    }
}

#[derive(Debug, Clone)]
enum Message {
    ToggleLike,
}

impl MediaApp {
    fn update(&mut self, message: Message) {
        match message {
            Message::ToggleLike => self.liked = !self.liked,
        }
    }

    fn view(&self) -> Element<'_, Message> {
        let star = svg(&self.star_icon)
            .width(Length::Fixed(18.0))
            .height(Length::Fixed(18.0))
            .style({
                let liked = self.liked;
                move |theme: &Theme, _status| {
                    let p = theme.extended_palette();
                    svg::Style {
                        color: Some(if liked {
                            p.success.base.color
                        } else {
                            p.background.base.text
                        }),
                    }
                }
            });

        let card = container(
            column![
                image(&self.banner)
                    .width(Length::Fill)
                    .height(Length::Fixed(160.0))
                    .content_fit(ContentFit::Cover),
                column![
                    text("iced 미디어 카드")
                        .size(22)
                        .shaping(text::Shaping::Advanced),
                    text("래스터 이미지(RGBA), 벡터 SVG 아이콘, 한글 텍스트 셰이핑을 한 화면에 조합한 예제입니다.")
                        .size(14)
                        .line_height(1.5)
                        .wrapping(text::Wrapping::WordOrGlyph),
                    button(
                        row![
                            star,
                            text(if self.liked { "즐겨찾기됨" } else { "즐겨찾기" }),
                        ]
                        .spacing(8)
                        .align_y(Alignment::Center),
                    )
                    .on_press(Message::ToggleLike)
                    .style(if self.liked {
                        button::success
                    } else {
                        button::secondary
                    }),
                ]
                .spacing(12)
                .padding(16),
            ],
        )
        .width(Length::Fixed(460.0))
        .style(|theme: &Theme| {
            let p = theme.extended_palette();
            container::Style {
                background: Some(p.background.weak.color.into()),
                border: border::rounded(12)
                    .width(1)
                    .color(p.background.strong.color),
                ..container::Style::default()
            }
        });

        container(card)
            .width(Length::Fill)
            .height(Length::Fill)
            .center_x(Length::Fill)
            .center_y(Length::Fill)
            .into()
    }
}

fn build_gradient_banner(width: u32, height: u32) -> image::Handle {
    let mut pixels = Vec::with_capacity((width * height * 4) as usize);
    for y in 0..height {
        let v = y as f32 / height as f32;
        for x in 0..width {
            let u = x as f32 / width as f32;
            let r = (30.0 + u * 110.0) as u8;
            let g = (60.0 + v * 120.0) as u8;
            let b = (140.0 + (1.0 - u) * 90.0) as u8;
            pixels.extend_from_slice(&[r, g, b, 255]);
        }
    }
    image::Handle::from_rgba(width, height, pixels)
}
```

### 자주 하는 실수

- **Cargo.toml 피처 누락**: `image`나 `svg` 모듈이 없다는 컴파일 에러가 나면 `features = ["image", "svg"]`를 추가했는지 먼저 확인하세요.
- **폰트 패밀리 이름 불일치**: `.font(include_bytes!(...))`로 폰트를 등록해도 `Font::with_name("...")`의 이름이 실제 폰트 패밀리 이름과 다르면 조용히 기본 폰트로 폴백됩니다.
- **바이너리 용량 급증**: 한글 폰트는 파일당 수 MB에 달할 수 있으므로, 꼭 필요한 굵기(예: Regular, Bold)만 포함하거나 서브셋 폰트를 사용하세요.

---

## 요약

- `Cargo.toml`에 `features = ["image", "svg"]`를 활성화해야 래스터 이미지와 SVG 위젯을 사용할 수 있습니다.
- `image::Handle`은 `from_path`, `from_bytes`, `from_rgba`로 생성하며, 상태에 보관해 재사용하는 것이 성능상 유리합니다.
- `svg` 위젯은 `svg::Style { color: Some(...) }`로 단색 아이콘의 색상을 테마와 연동할 수 있습니다.
- 한글 폰트 깨짐을 막으려면 `.font(bytes)`와 `.default_font(Font::with_name("..."))`로 오픈소스 한글 폰트를 내장하고, 이모지·다국어가 섞인 경우 `Shaping::Advanced`를 지정합니다.

## 연습문제

1. `ContentFit::Contain`, `Cover`, `Fill`, `ScaleDown` 네 가지 모드를 버튼으로 전환하며 같은 이미지가 어떻게 달라지는지 비교하는 미니 뷰어를 만들어 보세요.
2. 프로젝트에 `assets/icons/` 폴더를 만들고, 홈·검색·설정 SVG 아이콘 3개를 `include_bytes!`로 로드해 사이드바 네비게이션 버튼을 구현해 보세요.
3. `Noto Sans KR` 또는 `Pretendard`의 Regular와 Bold 폰트를 등록하고, 제목·부제목·본문·캡션의 타이포그래피 계층을 구성해 보세요.
4. `build_gradient_banner` 함수를 수정해 체스판(checkerboard) 무늬의 RGBA 이미지를 생성하고 `image` 위젯으로 표시해 보세요.
5. `text` 위젯에 긴 한글 문단과 URL을 함께 넣고, `Wrapping::Word`, `Wrapping::Glyph`, `Wrapping::WordOrGlyph`의 줄바꿈 차이를 창 크기를 조절하며 확인해 보세요.

---

📖 [◀ 이전: 9장. 테마(Theme), 팔레트와 커스텀 스타일](ch09-테마와커스텀스타일.md) | [목차](00-목차.md) | [다음: 11장. 대규모 앱을 위한 화면/컴포넌트 분리 ▶](ch11-컴포넌트분리.md)
