# 14장. ggplot2로 데이터 시각화하기

📖 [◀ 이전: 13장. stringr, forcats와 실전 전처리](ch13-stringr과forcats.md) | [목차](00-목차.md) | [다음: 15장. 기초 통계와 가설 검정 ▶](ch15-기초통계와가설검정.md)

---

숫자 요약표만 들여다보면 데이터의 평균과 표준편차는 알 수 있지만, 숨어 있는 군집, 이상치, 비선형 패턴, 집단 간 분포 차이는 놓치기 쉽습니다. 잘 설계된 그래프 한 장은 수백 줄의 표보다 빠르게 데이터의 이야기를 전달합니다.

`ggplot2`는 R 생태계에서 가장 널리 쓰이는 시각화 패키지로, 통계학자 릴랜드 윌킨슨(Leland Wilkinson)이 정립한 **그래픽 문법(Grammar of Graphics)**을 코드로 구현한 도구입니다. 산점도, 막대그래프, 박스플롯마다 전혀 다른 함수를 외우는 대신, 몇 가지 공통 계층을 블록처럼 쌓아 올리며 원하는 어떤 그래프든 조합할 수 있다는 점이 가장 큰 장점입니다.

---

## 14.1 그래픽 문법(Grammar of Graphics)의 핵심 계층

`ggplot2`에서 그래프는 아래 계층(Layer)들이 순서대로 겹쳐져 완성됩니다. 모든 그래프에 7개 계층을 전부 명시할 필요는 없으며, **데이터(Data), 심미적 매핑(Aesthetics), 기하 객체(Geometries)** 세 가지 핵심 계층만 있어도 기본 그래프가 그려지고, 나머지는 기본값이 자동으로 적용됩니다.

![ggplot2 그래픽 문법 계층 구조](images/ch14-ggplot-layers.svg)

| 계층 | 역할 | 대표 함수 |
| :--- | :--- | :--- |
| **Data** | 시각화할 데이터 프레임(티블) | `ggplot(data = ...)` |
| **Aesthetics** | 변수를 x/y 좌표, 색상, 크기, 모양에 연결 | `aes(x, y, color, fill, size, shape)` |
| **Geometries** | 데이터를 점, 선, 막대, 박스 등으로 그림 | `geom_point()`, `geom_line()`, `geom_col()` |
| **Scales** | 축 범위, 눈금, 색상 팔레트, 범례 조정 | `scale_y_continuous()`, `scale_color_brewer()` |
| **Facets** | 범주 변수 기준으로 여러 작은 그래프로 분할 | `facet_wrap()`, `facet_grid()` |
| **Coordinates** | 좌표계 변환 및 확대/축소 | `coord_flip()`, `coord_cartesian()` |
| **Themes** | 배경, 격자선, 글꼴, 범례 위치 등 비데이터 요소 | `theme_minimal()`, `theme()` |

가장 기본이 되는 `ggplot2` 코드 구조를 `mpg` 내장 데이터셋(차량 연비 데이터)으로 확인해 보겠습니다.

```r
library(tidyverse)

# 1. 데이터와 좌표 매핑만 지정 (빈 캔버스 생성)
ggplot(data = mpg, mapping = aes(x = displ, y = hwy))

# 2. '+' 연산자로 기하 객체(점)를 추가하여 산점도 완성
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point()
```

### 주의: `aes()` 내부 매핑 vs 외부 고정 속성

`ggplot2` 입문자가 가장 자주 겪는 실수는 색상을 `aes()` 안에 넣어야 할지, 밖에 넣어야 할지 헷갈리는 것입니다. 규칙은 아주 단순합니다.

- **데이터 열(변수)에 따라 값이 달라져야 하면** `aes(...)` **안**에 씁니다.
- **모든 도형에 똑같은 고정값(예: 파란색, 투명도 0.6)을 줄 때는** `aes(...)` **밖**에 씁니다.

```r
# 올바른 예 1: 구동 방식(drv) 변수에 따라 점 색상을 다르게 매핑
ggplot(mpg, aes(x = displ, y = hwy, color = drv)) +
  geom_point(alpha = 0.7, size = 2.5)

# 올바른 예 2: 모든 점을 파란색으로 고정
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(color = "steelblue", alpha = 0.7)

# 잘못된 예: 문자열 "steelblue"를 데이터 변수처럼 취급하여 이상한 범례가 생김
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(aes(color = "steelblue"))
```

### 파이프(`|>`)와 레이어 연산자(`+`)의 구분

데이터 전처리 단계에서는 `|>`로 데이터를 넘기다가, `ggplot()`이 시작된 뒤부터는 **`+`**로 계층을 더해야 합니다. 또한 `+` 기호는 반드시 **줄의 끝**에 두어야 R이 다음 줄까지 같은 그래프로 인식합니다.

```r
# 올바른 작성법: 전처리는 |>, ggplot 계층 연결은 + (줄 끝에 위치)
mpg |>
  filter(year == 2008) |>
  ggplot(aes(x = displ, y = hwy)) +
  geom_point(color = "tomato", alpha = 0.7) +
  geom_smooth(method = "lm", se = TRUE)
```

---

## 14.2 분석 목적별 핵심 기하 객체(Geom)

어떤 그래프를 그려야 할지는 **비교하려는 변수의 자료형(연속형 vs 범주형)**과 **전달하고 싶은 메시지**에 따라 결정됩니다.

| 분석 목적 | 추천 Geom | 예시 |
| :--- | :--- | :--- |
| 두 연속형 변수의 관계 | `geom_point()`, `geom_smooth()` | 배기량과 연비의 상관관계 |
| 단일 연속형 변수의 분포 | `geom_histogram()`, `geom_density()` | 시험 점수 분포, 소득 분포 |
| 그룹별 분포 비교 | `geom_boxplot()`, `geom_violin()` | 반별 점수 분포와 이상치 확인 |
| 범주별 빈도 또는 합계 | `geom_bar()`, `geom_col()` | 지역별 주문 건수, 매출액 |
| 시간 흐름에 따른 추세 | `geom_line()` | 월별 매출 추이, 기온 변화 |

### 산점도와 추세선

겹치는 점이 많을 때는 투명도(`alpha`)를 낮추거나, 점의 위치를 미세하게 흔드는 `geom_jitter()`를 사용하면 밀집 구간이 잘 드러납니다.

```r
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(aes(color = class), alpha = 0.7, size = 2.5) +
  geom_smooth(method = "lm", se = TRUE, color = "gray25", linewidth = 0.9)
```

여기서 `aes(color = class)`를 `ggplot()`이 아니라 `geom_point()` 안에 넣었다는 점에 주목하세요. 만약 `ggplot()` 안에 넣으면 `geom_smooth()`도 차종(`class`)마다 회귀선을 따로 그립니다. **전체 데이터에 대한 추세선 하나만** 그리고 싶을 때는 색상 매핑을 `geom_point()`에 국한시키면 됩니다.

### 분포 시각화: 히스토그램, 밀도 곡선, 박스플롯

연속형 변수 하나가 어떻게 퍼져 있는지 살펴볼 때는 히스토그램과 밀도 곡선을, 여러 집단의 분포와 이상치를 나란히 비교할 때는 박스플롯을 사용합니다.

```r
# 히스토그램: bins 또는 binwidth를 반드시 직접 조정해 보세요.
ggplot(mpg, aes(x = hwy)) +
  geom_histogram(binwidth = 3, fill = "#2b6cb0", color = "white", alpha = 0.85)

# 그룹별 분포 비교: 13장에서 배운 fct_reorder()로 중앙값 순 정렬!
mpg |>
  mutate(class = fct_reorder(class, hwy, .fun = median)) |>
  ggplot(aes(x = class, y = hwy, fill = class)) +
  geom_boxplot(alpha = 0.75, show.legend = FALSE) +
  geom_jitter(width = 0.15, alpha = 0.35, size = 1.2)
```

`geom_boxplot()`은 중앙값, 사분위수, 이상치를 깔끔하게 보여 주지만 내부의 관측치 개수가 적거나 이봉 분포(봉우리가 두 개인 분포)인지는 숨겨 버립니다. 반투명 `geom_jitter()`나 `geom_violin()`을 함께 겹치면 훨씬 정직한 시각화가 됩니다.

### 막대그래프: `geom_bar()` vs `geom_col()`

입문자가 자주 헷갈리는 두 함수의 차이는 **높이를 직접 계산할 것인가, 이미 계산된 값을 쓸 것인가**입니다.

- **`geom_bar()`**: x축 범주만 넘기면 `ggplot2`가 **개수(빈도)**를 자동으로 세어 막대 높이를 정합니다.
- **`geom_col()`**: 이미 요약된 **y축 값(매출액, 평균 등)**이 데이터에 있을 때 사용합니다.

```r
# 1. 원본 데이터에서 차종별 개수를 자동으로 세기 (geom_bar)
ggplot(mpg, aes(x = fct_infreq(class), fill = drv)) +
  geom_bar(position = "dodge") # dodge: 나란히, stack: 누적(기본), fill: 100% 비율

# 2. 이미 요약된 평균 연비 그리기 (geom_col)
mpg |>
  group_by(class) |>
  summarise(mean_hwy = mean(hwy), .groups = "drop") |>
  mutate(class = fct_reorder(class, mean_hwy)) |>
  ggplot(aes(x = class, y = mean_hwy)) +
  geom_col(fill = "#319795", width = 0.7)
```

> **참고**: `geom_bar()`에 `y` 매핑을 주면 기본 통계 변환(`stat = "count"`)과 충돌하여 오류가 납니다. y 값이 있는 요약표를 그릴 때는 항상 `geom_col()`을 사용하세요.

### 시계열 선 그래프

시간 순서에 따른 변화를 그릴 때는 `geom_line()`을 사용합니다. 여러 집단의 선을 한 그래프에 함께 그리려면 `color`나 `group`에 범주 변수를 매핑해야 합니다.

```r
# economics_long 내장 시계열 데이터 활용
economics_long |>
  filter(variable %in% c("psavert", "uempmed")) |>
  ggplot(aes(x = date, y = value, color = variable)) +
  geom_line(linewidth = 0.9)
```

---

## 14.3 스케일, 면 분할(Facet), 좌표계 조정

기본 그래프의 뼈대를 잡았다면, 이제 데이터를 더 정확하고 보기 좋게 읽을 수 있도록 스케일과 분할, 좌표계를 다듬을 차례입니다.

### 스케일과 색상 팔레트

`scale_<속성>_<유형>()` 함수는 축의 눈금, 라벨 형식, 색상 팔레트를 제어합니다. 금액에 쉼표를 붙이거나 비율을 `%`로 바꿀 때는 `scales` 패키지 함수를 함께 쓰면 편리합니다.

```r
library(scales)

mpg |>
  group_by(class) |>
  summarise(mean_hwy = mean(hwy), .groups = "drop") |>
  mutate(class = fct_reorder(class, mean_hwy)) |>
  ggplot(aes(x = class, y = mean_hwy, fill = mean_hwy)) +
  geom_col(width = 0.7) +
  scale_y_continuous(
    limits = c(0, 35),
    breaks = seq(0, 35, by = 5),
    labels = label_number(suffix = " mpg")
  ) +
  scale_fill_viridis_c(option = "plasma", guide = "none")
```

`viridis` 팔레트(`scale_color_viridis_d`, `scale_fill_viridis_c`)와 `ColorBrewer` 팔레트(`scale_color_brewer(palette = "Set2")`)는 색각 이상 독자에게도 구분이 잘 되도록 설계되어 있어 보고서와 논문에 적극 권장됩니다. 직접 색상을 지정하고 싶다면 `scale_color_manual(values = c("4" = "#1f77b4", "f" = "#ff7f0e", "r" = "#2ca02c"))`처럼 이름 있는 벡터를 넘기면 범주와 색상이 엉킬 걱정이 없습니다.

### 면 분할(Facet): 작은 멀티플 만들기

한 그래프에 6~7개 이상의 색상을 겹치면 오히려 읽기 어려워집니다. 이때는 `facet_wrap()`(변수 1개)이나 `facet_grid()`(행×열 변수 2개)로 작은 그래프 여러 개를 나란히 배치하면 패턴이 훨씬 선명해집니다.

```r
# 변수 1개 기준으로 격자 분할
ggplot(mpg, aes(x = displ, y = hwy, color = drv)) +
  geom_point(alpha = 0.7) +
  facet_wrap(~ class, ncol = 4)

# 행(drv) x 열(year) 2개 변수 조합으로 분할
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(alpha = 0.6, color = "steelblue") +
  facet_grid(drv ~ year)
```

### 좌표계: `coord_flip()`과 안전한 확대

범주 이름이 길어 x축 라벨이 서로 겹친다면 `coord_flip()`으로 x축과 y축을 맞바꾸거나, `aes(y = class, x = mean_hwy)`처럼 가로 막대로 매핑하면 가독성이 크게 좋아집니다.

축 범위를 좁혀 특정 구간을 확대하고 싶을 때는 `ylim()` 대신 **`coord_cartesian()`**을 사용하는 것이 안전합니다.

```r
# 권장: 데이터는 유지한 채 화면만 확대 (추세선·박스플롯 통계량이 왜곡되지 않음)
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm") +
  coord_cartesian(xlim = c(2, 5), ylim = c(15, 35))

# 주의: xlim()/ylim()은 범위 밖의 데이터를 아예 NA로 제거한 뒤 계산합니다!
```

---

## 14.4 출판 수준으로 다듬기와 파일 저장

분석 탐색용 그래프와 보고서·발표용 그래프는 완성도가 다릅니다. 제목과 부제목으로 **핵심 결론**을 적고, 불필요한 장식을 덜어내고, 고해상도로 저장하는 마지막 손질까지 익혀 봅시다.

### `labs()`와 테마 조정

```r
p <- mpg |>
  mutate(
    drv_label = fct_recode(
      drv,
      "전륜구동" = "f",
      "후륜구동" = "r",
      "사륜구동" = "4"
    )
  ) |>
  ggplot(aes(x = displ, y = hwy, color = drv_label)) +
  geom_point(alpha = 0.75, size = 2.6) +
  geom_smooth(method = "lm", se = FALSE, linewidth = 0.9) +
  scale_color_brewer(palette = "Set1") +
  labs(
    title = "배기량이 클수록 고속도로 연비는 감소하는 경향을 보입니다",
    subtitle = "구동 방식별 배기량(L)과 고속도로 연비(mpg) 비교",
    x = "배기량 (L)",
    y = "고속도로 연비 (mpg)",
    color = "구동 방식",
    caption = "출처: ggplot2::mpg 내장 데이터셋"
  ) +
  theme_minimal(base_size = 12) +
  theme(
    plot.title = element_text(face = "bold", size = 14),
    plot.subtitle = element_text(color = "gray35", margin = margin(b = 10)),
    legend.position = "top",
    panel.grid.minor = element_blank()
  )

p
```

> **참고 (한국어 글꼴 깨짐 방지)**: Windows나 macOS에서 그래프를 그릴 때 한글이 네모(□)로 깨진다면 `theme_minimal(base_family = "Malgun Gothic")` (Windows) 또는 `base_family = "AppleGothic"` (macOS)처럼 시스템에 설치된 한글 글꼴을 지정하세요. Linux 환경에서는 `NanumGothic` 등을 설치한 뒤 지정하거나 `showtext` 패키지를 활용할 수 있습니다.

`ggplot2`는 `theme_minimal()` 외에도 `theme_classic()`, `theme_bw()`, `theme_light()` 등 다양한 기본 테마를 제공합니다. 모든 그래프에 같은 테마를 일괄 적용하고 싶다면 스크립트 상단에 `theme_set(theme_minimal(base_size = 12))`를 한 번만 실행하면 됩니다.

### `ggsave()`로 저장하기

완성된 그래프 객체 `p`는 `ggsave()`로 PNG, PDF, SVG 등 원하는 형식으로 저장합니다. 웹 문서나 슬라이드에는 300 dpi의 PNG 또는 확대해도 깨지지 않는 벡터 형식(SVG, PDF)을 권장합니다.

```r
# PNG (인쇄/보고서용 고해상도)
ggsave(
  filename = "mpg_displacement_vs_hwy.png",
  plot = p,
  width = 8,
  height = 5,
  dpi = 300,
  bg = "white"
)

# SVG (웹 문서용 벡터 이미지)
ggsave("mpg_displacement_vs_hwy.svg", plot = p, width = 8, height = 5)
```

`plot` 인자를 생략하면 가장 최근에 화면에 그린 그래프가 자동 저장되지만, 스크립트 재현성을 위해 그래프를 변수(`p`)에 담아 명시적으로 전달하는 습관이 좋습니다.

---

## 요약

- **`ggplot2`**는 그래픽 문법에 따라 Data → Aesthetics → Geometries → Scales → Facets → Coordinates → Themes 계층을 `+` 연산자로 쌓아 올려 그래프를 완성합니다.
- 변수에 따라 달라지는 속성은 `aes()` **안**에, 모든 도형에 고정으로 적용할 속성은 `aes()` **밖**에 지정해야 합니다.
- 데이터 전처리 파이프라인(`|>`)과 `ggplot2` 계층 연결(`+`)을 혼동하지 말고, `+`는 항상 줄 끝에 배치합니다.
- 빈도를 직접 세는 막대그래프는 `geom_bar()`, 이미 계산된 y 값을 그릴 때는 `geom_col()`을 사용하며, 확대할 때는 데이터를 자르지 않는 `coord_cartesian()`을 사용합니다.
- `fct_reorder()`, `facet_wrap()`, `viridis`/`ColorBrewer` 팔레트, `labs()`, `theme_minimal()`을 조합하고 `ggsave()`로 저장하면 출판 수준의 시각화를 손쉽게 재현할 수 있습니다.

---

## 연습문제

1. `ggplot2::diamonds` 데이터셋에서 `carat`과 `price`의 산점도를 그리되, 점이 5만 개 이상으로 매우 많으므로 겹침을 완화하는 방법을 적용하고(예: `alpha`, `size`), `cut` 등급에 따라 `facet_wrap()`으로 분할해 보세요.

2. 아래 코드에서 의도치 않게 모든 점이 **빨간색이 아니라 분홍색에 가까운 다른 색으로 칠해지고 범례가 생기는 이유**를 설명하고, 올바르게 수정해 보세요.
   ```r
   ggplot(mpg, aes(x = cty, y = hwy)) +
     geom_point(aes(color = "blue"), size = 2)
   ```

3. `mpg` 데이터에서 제조사(`manufacturer`)별 평균 고속도로 연비(`hwy`)를 계산한 뒤, 연비가 높은 순서대로 정렬된 **가로 막대그래프**를 작성하고 막대 끝에 평균값 라벨(`geom_text()`)을 표시해 보세요.

4. `xlim()`/`ylim()`으로 축 범위를 줄였을 때와 `coord_cartesian()`으로 확대했을 때 `geom_smooth(method = "lm")` 추세선이 어떻게 달라지는지 `mpg` 데이터로 직접 비교해 보고, 왜 그런 차이가 생기는지 정리해 보세요.

5. 본문에서 만든 `mpg` 산점도 코드에 `labs()`와 `theme()`을 추가해(제목, 부제목, 축 이름, 출처, 범례 하단 배치, 보조 격자선 제거) `width = 7, height = 4.5, dpi = 300`으로 PNG 파일에 저장하는 스크립트를 완성해 보세요.

---

📖 [◀ 이전: 13장. stringr, forcats와 실전 전처리](ch13-stringr과forcats.md) | [목차](00-목차.md) | [다음: 15장. 기초 통계와 가설 검정 ▶](ch15-기초통계와가설검정.md)
