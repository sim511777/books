# 18장. 실전 프로젝트: 탐색적 데이터 분석(EDA) 리포트

📖 [◀ 이전: 17장. Quarto 리포트, 패키지 구조와 testthat](ch17-Quarto패키지와테스트.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 R의 기본 문법과 자료구조부터 `dplyr`, `tidyr`, `ggplot2`, 가설 검정, 선형 회귀, Quarto 리포트까지 데이터 분석의 모든 핵심 요소를 배웠습니다. 마지막 장에서는 배운 내용을 하나로 묶어 **처음부터 끝까지 완성되는 탐색적 데이터 분석(EDA, Exploratory Data Analysis) 프로젝트**를 직접 수행합니다.

분석 대상은 현대 R 교육과 실무에서 가장 널리 쓰이는 **`palmerpenguins`** 데이터셋입니다. 남극 팔머 군도 3개 섬에서 관찰된 3종의 펭귄(`Adelie`, `Chinstrap`, `Gentoo`)에 대한 부리 길이·깊이, 날개 길이, 체중, 성별, 관찰 연도 정보를 담고 있어 결측치 점검, 그룹별 비교, 상관관계, 시각화, 회귀 모델링까지 종합적으로 실습하기에 적합합니다.

## 18.1 프로젝트 설계와 분석 질문 정의

좋은 EDA는 코드를 치기 전에 **"어떤 질문에 답할 것인가?"**를 명확히 적는 것에서 시작합니다. 먼저 권장 프로젝트 디렉터리 구조를 설계해 보겠습니다.

```text
penguin-eda/
├── penguin-eda.Rproj
├── report.qmd          # 최종 Quarto EDA 리포트
├── R/
│   └── clean_data.R    # 재사용 가능한 정제 함수
├── output/             # 생성된 그림 또는 요약 CSV
└── renv.lock           # 패키지 버전 고정 파일
```

이번 프로젝트에서 답할 핵심 분석 질문은 네 가지입니다.

1. 종(species), 섬(island), 성별(sex) 구성과 결측치 분포는 어떠한가?
2. 펭귄 종에 따라 체중(`body_mass_g`)과 날개 길이(`flipper_length_mm`)에 유의한 차이가 있는가?
3. 부리 길이(`bill_length_mm`)와 부리 깊이(`bill_depth_mm`)의 관계는 종 전체로 볼 때와 종별로 나눌 때 어떻게 다른가?
4. 날개 길이, 부리 크기, 종, 성별을 활용해 체중을 어느 정도까지 예측할 수 있는가?

## 18.2 데이터 로드와 구조·결측치 파악

필요한 패키지를 로드하고 데이터의 크기, 변수 타입, 요약 통계, 결측치 현황을 차례로 확인합니다.

```r
# 미설치 시 1회 실행:
# install.packages(c("tidyverse", "palmerpenguins", "broom", "knitr"))

library(tidyverse)
library(palmerpenguins)
library(broom)

# 데이터 구조 확인
glimpse(penguins)
```

예상 출력:

```text
Rows: 344
Columns: 8
$ species           <fct> Adelie, Adelie, Adelie, Adelie, Adelie, ...
$ island            <fct> Torgersen, Torgersen, Torgersen, ...
$ bill_length_mm    <dbl> 39.1, 39.5, 40.3, NA, 36.7, ...
$ bill_depth_mm     <dbl> 18.7, 17.4, 18.0, NA, 19.3, ...
$ flipper_length_mm <int> 181, 186, 195, NA, 193, ...
$ body_mass_g       <int> 3750, 3800, 3250, NA, 3450, ...
$ sex               <fct> male, female, female, NA, female, ...
$ year              <int> 2007, 2007, 2007, 2007, 2007, ...
```

열별 결측치 개수와 비율을 한눈에 볼 수 있는 요약표를 만들어 봅니다.

```r
missing_summary <- penguins |>
  summarise(across(everything(), ~ sum(is.na(.x)))) |>
  pivot_longer(
    cols = everything(),
    names_to = "column",
    values_to = "na_count"
  ) |>
  mutate(na_pct = round(na_count / nrow(penguins) * 100, 1)) |>
  arrange(desc(na_count))

missing_summary
```

예상 출력:

```text
# A tibble: 8 × 3
  column            na_count na_pct
  <chr>                <int>  <dbl>
1 sex                     11    3.2
2 bill_length_mm           2    0.6
3 bill_depth_mm            2    0.6
4 flipper_length_mm        2    0.6
5 body_mass_g              2    0.6
6 species                  0    0
7 island                   0    0
8 year                     0    0
```

신체 측정값 4개에서 각각 2건, 성별(`sex`)에서 11건(3.2%)의 결측치가 있습니다. 실제 어떤 행들이 결측인지 직접 눈으로 확인해 두는 것이 안전합니다.

```r
penguins |>
  filter(if_any(everything(), is.na)) |>
  select(species, island, bill_length_mm, body_mass_g, sex, year)
```

신체 측정치가 모두 `NA`인 2마리는 분석에 쓸 수 없으므로 제거하고, 성별(`sex`)만 결측인 9마리는 종·섬 분포 분석에서는 유지하되 성별 비교 및 회귀 분석에서는 명시적으로 제외(`drop_na()`)하는 전략을 택합니다.

## 18.3 데이터 정제와 파생 변수 생성

정제 과정을 `R/clean_data.R` 같은 독립된 스크립트나 함수로 분리하면 Quarto 리포트가 훨씬 읽기 쉬워집니다. 여기서는 부리 형태를 나타내는 **부리 비율(`bill_ratio`)**과 체중의 **kg 단위 열(`body_mass_kg`)**을 파생 변수로 추가합니다.

```r
clean_penguins <- function(df) {
  df |>
    filter(!is.na(body_mass_g)) |>
    mutate(
      body_mass_kg = body_mass_g / 1000,
      bill_ratio = bill_length_mm / bill_depth_mm,
      species = fct_relevel(species, "Adelie", "Chinstrap", "Gentoo"),
      year = factor(year)
    )
}

peng <- clean_penguins(penguins)
peng_complete <- peng |> drop_na(sex)

cat("원본:", nrow(penguins), "행\n")
cat("신체 측정 결측 제거:", nrow(peng), "행\n")
cat("성별 결측까지 제거:", nrow(peng_complete), "행\n")
```

예상 출력:

```text
원본: 344 행
신체 측정 결측 제거: 342 행
성별 결측까지 제거: 333 행
```

> **참고**: 원본 데이터프레임 `penguins`는 그대로 두고 정제본 `peng`과 완전 케이스 데이터 `peng_complete`를 분리해 두면, 언제든 전처리 전·후의 수치와 표본 크기를 투명하게 비교할 수 있습니다.

## 18.4 탐색적 요약 통계와 시각화

### 1) 종별·섬별 교차 분포

먼저 어떤 종이 어느 섬에 서식하는지 확인합니다.

```r
peng |>
  count(species, island) |>
  pivot_wider(names_from = island, values_from = n, values_fill = 0)
```

예상 출력:

```text
# A tibble: 3 × 4
  species   Biscoe Dream Torgersen
  <fct>      <int> <int>     <int>
1 Adelie        44    56        51
2 Chinstrap      0    68         0
3 Gentoo       123     0         0
```

흥미로운 사실이 드러납니다. `Adelie`는 세 섬 모두에 분포하지만, `Chinstrap`은 `Dream` 섬에만, `Gentoo`는 `Biscoe` 섬에만 서식합니다. 따라서 분석에서 **종 효과와 섬 효과가 강하게 얽혀 있음(교란 가능성)**을 항상 염두에 두어야 합니다.

### 2) 종별 주요 신체 지표 요약표

```r
species_summary <- peng |>
  group_by(species) |>
  summarise(
    n = n(),
    mass_mean = round(mean(body_mass_g), 0),
    mass_sd = round(sd(body_mass_g), 0),
    flipper_mean = round(mean(flipper_length_mm), 1),
    bill_len_mean = round(mean(bill_length_mm), 1),
    bill_dep_mean = round(mean(bill_depth_mm), 1),
    .groups = "drop"
  )

species_summary
```

예상 출력:

```text
# A tibble: 3 × 7
  species       n mass_mean mass_sd flipper_mean bill_len_mean bill_dep_mean
  <fct>     <int>     <dbl>   <dbl>        <dbl>         <dbl>         <dbl>
1 Adelie      151      3701     459         190.          38.8          18.3
2 Chinstrap    68      3733     384         196.          48.8          18.4
3 Gentoo      123      5076     504         217.          47.5          15.0
```

`Gentoo`는 평균 체중이 5,076g으로 다른 두 종보다 약 1.3kg 이상 무겁고 날개도 훨씬 깁니다. 반면 `Adelie`와 `Chinstrap`의 평균 체중(3,701g vs 3,733g)은 매우 비슷합니다.

### 3) 핵심 시각화 3종

색맹 친화 팔레트(`scale_color_brewer` 또는 수동 지정)를 일관되게 사용하면 보고서의 완성도가 크게 높아집니다.

```r
species_colors <- c(
  Adelie = "#E69F00",
  Chinstrap = "#9B59B6",
  Gentoo = "#009E73"
)

# 그림 1: 종·성별 체중 분포 (박스플롯 + 지터)
p_mass <- peng_complete |>
  ggplot(aes(x = species, y = body_mass_kg, fill = sex)) +
  geom_boxplot(alpha = 0.7, outlier.shape = NA) +
  geom_point(
    position = position_jitterdodge(jitter.width = 0.15, dodge.width = 0.75),
    alpha = 0.4,
    size = 1.5
  ) +
  scale_fill_manual(values = c(female = "#56B4E9", male = "#0072B2")) +
  labs(
    title = "펭귄 종 및 성별에 따른 체중 분포",
    x = "종 (Species)",
    y = "체중 (kg)",
    fill = "성별"
  ) +
  theme_minimal(base_size = 12)

p_mass
```

```r
# 그림 2: 부리 길이 vs 부리 깊이 (심슨의 역설 확인!)
p_bill <- peng |>
  ggplot(aes(x = bill_length_mm, y = bill_depth_mm)) +
  geom_point(aes(color = species, shape = species), size = 2.3, alpha = 0.8) +
  geom_smooth(aes(color = species), method = "lm", se = FALSE, linewidth = 0.9) +
  geom_smooth(method = "lm", se = FALSE, color = "gray25", linetype = "dashed") +
  scale_color_manual(values = species_colors) +
  labs(
    title = "부리 길이와 깊이의 관계: 심슨의 역설 사례",
    subtitle = "점선(전체 추세)은 음의 상관, 실선(종별 추세)은 모두 양의 상관",
    x = "부리 길이 (mm)",
    y = "부리 깊이 (mm)",
    color = "종",
    shape = "종"
  ) +
  theme_minimal(base_size = 12)

p_bill
```

`p_bill` 그래프는 EDA에서 **왜 그룹을 나누어 시각화해야 하는지**를 보여 주는 교과서적인 장면입니다. 전체 데이터를 한데 묶어 회귀선을 그리면 부리가 길수록 깊이가 얕아지는 **음의 관계**처럼 보이지만(주로 `Gentoo`가 길고 얕은 부리를 가지기 때문), 종별로 나누어 보면 세 종 모두 부리가 길수록 깊이도 함께 증가하는 **양의 관계**를 보입니다. 이를 통계학에서 **심슨의 역설(Simpson's Paradox)**이라고 합니다.

```r
# 그림 3: 날개 길이 vs 체중 (성별 패싯)
p_flipper <- peng_complete |>
  ggplot(aes(x = flipper_length_mm, y = body_mass_kg, color = species)) +
  geom_point(alpha = 0.75, size = 2) +
  geom_smooth(method = "lm", se = TRUE, alpha = 0.15) +
  facet_wrap(~ sex) +
  scale_color_manual(values = species_colors) +
  labs(
    title = "날개 길이와 체중의 관계 (성별 패싯)",
    x = "날개 길이 (mm)",
    y = "체중 (kg)",
    color = "종"
  ) +
  theme_minimal(base_size = 12)

p_flipper
```

## 18.5 통계 검정과 회귀 모델링으로 가설 검증하기

시각화에서 발견한 패턴이 우연이 아닌지 통계적으로 확인해 보겠습니다.

### 1) 종별 체중 차이: 일원분산분석(ANOVA)과 사후검정

```r
aov_mass <- aov(body_mass_g ~ species, data = peng)
summary(aov_mass)

# 어느 종 쌍 사이에 차이가 있는지 Tukey HSD 사후검정
TukeyHSD(aov_mass)
```

예상 출력(핵심 요약):

- F-통계량이 매우 크고 p-값이 `< 2e-16`으로 나타나, 세 종의 평균 체중이 모두 같다는 귀무가설이 강하게 기각됩니다.
- Tukey 사후검정에서 `Gentoo - Adelie`, `Gentoo - Chinstrap`은 매우 유의한 차이(`p adj < 0.001`)를 보이지만, `Chinstrap - Adelie`는 유의한 차이가 없습니다(`p adj ≈ 0.89`).

### 2) 다중 선형 회귀로 체중 설명하기

날개 길이, 부리 크기, 종, 성별을 사용해 체중(`body_mass_g`)을 예측하는 회귀 모델을 적합하고 `broom`으로 정리합니다.

```r
fit_mass <- lm(
  body_mass_g ~ flipper_length_mm + bill_length_mm + bill_depth_mm + species + sex,
  data = peng_complete
)

tidy(fit_mass, conf.int = TRUE) |>
  mutate(across(where(is.numeric), ~ round(.x, 2)))

glance(fit_mass) |>
  select(r.squared, adj.r.squared, sigma, AIC, BIC, p.value)
```

예상 출력(핵심 결과):

- **수정 결정계수(`adj.r.squared`)가 약 0.873**으로, 선택한 5개 변수가 펭귄 체중 변동의 약 87.3%를 설명합니다.
- **잔차 표준오차(`sigma`)는 약 288g**입니다.
- 다른 조건이 같을 때, 수컷(`sexmale`)이 암컷보다 평균 약 387g 더 무겁고, 날개 길이가 1mm 길어질 때마다 체중은 평균 약 16.2g 증가합니다.

## 18.6 Quarto 리포트로 통합하기

앞선 단계의 코드를 하나의 `report.qmd` 파일로 정리하면, 데이터가 추가되더라도 버튼 한 번(또는 `quarto render report.qmd`)으로 최신 HTML/PDF 리포트를 재생성할 수 있습니다.

````markdown
---
title: "남극 팔머 펭귄 탐색적 데이터 분석(EDA) 리포트"
author: "데이터 분석팀"
date: today
format:
  html:
    toc: true
    toc-depth: 2
    code-fold: true
    theme: flatly
execute:
  warning: false
  message: false
---

## 요약 (Executive Summary)

- 총 344마리 중 신체 측정치가 유효한 342마리를 분석했습니다.
- **Gentoo** 펭귄은 평균 5.08kg으로 다른 두 종(약 3.7kg)보다 유의하게 무겁습니다.
- 부리 길이와 깊이는 전체로 보면 음의 상관처럼 보이지만, 종별로는 모두 양의 상관을 보이는 **심슨의 역설**이 나타납니다.
- 날개 길이, 부리 크기, 종, 성별 기반 회귀 모델은 체중 변동의 약 **87%**를 설명합니다.

```{r}
#| label: setup
#| include: false
library(tidyverse)
library(palmerpenguins)
library(broom)
source("R/clean_data.R")

peng <- clean_penguins(penguins)
peng_complete <- peng |> drop_na(sex)
```

## 1. 데이터 정제 및 분포

```{r}
#| label: tbl-species
#| tbl-cap: "펭귄 종별 신체 지표 요약"
peng |>
  group_by(species) |>
  summarise(
    관측수 = n(),
    평균체중_g = round(mean(body_mass_g), 0),
    평균날개_mm = round(mean(flipper_length_mm), 1),
    .groups = "drop"
  ) |>
  knitr::kable()
```

## 2. 부리 형태와 심슨의 역설

(18.4절의 `p_bill` 코드 청크 삽입)

## 3. 체중 예측 회귀 모델

(18.5절의 `fit_mass` 및 `tidy()` 표 출력 코드 청크 삽입)
````

## 18.7 실무 EDA 체크리스트와 다음 단계

어떤 새로운 데이터셋을 받더라도 다음 순서로 점검하면 핵심 인사이트를 놓치지 않습니다.

- [ ] **분석 질문 먼저 쓰기**: 무엇을 결정하거나 확인하려는지 3~4줄로 정의했는가?
- [ ] **구조와 결측치 확인**: `glimpse()`, 행/열 수, 결측치 비율, 이상한 값(음수 나이, 미래 날짜 등)을 확인했는가?
- [ ] **교란 변수 의심하기**: 전체 추세와 그룹별 추세가 다른지(심슨의 역설) 확인했는가?
- [ ] **정제 코드 분리하기**: 전처리 과정을 재현 가능한 함수나 스크립트로 분리했는가?
- [ ] **시각화 + 통계 결합**: 눈으로 본 패턴을 적절한 검정(`t.test`, `aov`, `lm`)으로 뒷받침했는가?
- [ ] **재현성 확보**: Quarto 리포트와 `renv.lock`으로 다른 환경에서도 동일하게 렌더링되는가?

이제 R의 기초부터 실무 분석 리포트 작성까지 전체 여정을 완주했습니다. 다음 단계로는 머신러닝 모델링 생태계인 **`tidymodels`**, 대용량 데이터를 초고속으로 처리하는 **`data.table`**과 **`arrow`/`duckdb`**, 그리고 인터랙티브 웹 대시보드를 만드는 **`Shiny`**를 차례로 탐구해 보시기 바랍니다.

## 요약

- 실전 EDA 프로젝트는 **질문 정의 → 구조·결측치 점검 → 재현 가능한 정제 → 그룹별 요약·시각화 → 통계 검정·회귀 모델링 → Quarto 리포트 통합** 순서로 진행합니다.
- `palmerpenguins` 데이터셋에서 `Gentoo`와 나머지 두 종의 체중 차이는 통계적으로 매우 유의하지만, `Adelie`와 `Chinstrap`의 체중 차이는 유의하지 않았습니다.
- 전체 추세와 그룹별 추세의 부호가 뒤바뀌는 **심슨의 역설**은 반드시 그룹별 시각화와 다중 회귀 모델로 확인해야 합니다.
- 정제 함수를 `R/clean_data.R`로 분리하고 Quarto `.qmd` 리포트와 결합하면, 유지보수성과 재현성이 모두 뛰어난 분석 결과물을 얻을 수 있습니다.

## 연습문제

1. `peng_complete` 데이터셋에서 종별로 부리 길이(`bill_length_mm`)와 부리 깊이(`bill_depth_mm`)의 피어슨 상관계수를 각각 계산하고, 전체 데이터 상관계수와 비교해 보세요.
2. `fit_mass` 모델의 진단 그래프 4종(`plot(fit_mass)`)과 `car::vif(fit_mass)`를 확인해 가정 위반이나 다중공선성 문제가 없는지 점검해 보세요.
3. 관찰 연도(`year`)에 따라 펭귄의 평균 체중이 변했는지 종별로 확인하는 `ggplot2` 시각화(선 그래프 또는 박스플롯)를 추가해 보세요.
4. `R/clean_data.R`의 `clean_penguins()` 함수에 대한 `testthat` 테스트를 작성하여 (a) `body_mass_g`의 `NA`가 제거되는지, (b) `body_mass_kg`와 `bill_ratio` 열이 올바르게 계산되는지 검증해 보세요.
5. `report.qmd`를 작성해 `params: target_species: "Adelie"` 매개변수를 추가하고, 특정 종에 대한 미니 프로필 리포트를 HTML로 렌더링해 보세요.

---

📖 [◀ 이전: 17장. Quarto 리포트, 패키지 구조와 testthat](ch17-Quarto패키지와테스트.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
