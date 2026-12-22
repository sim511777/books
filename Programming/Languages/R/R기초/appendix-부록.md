# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 탐색적 데이터 분석(EDA) 리포트](ch18-실전프로젝트EDA리포트.md) | [목차](00-목차.md)

---

이 부록은 실무에서 R 코드를 작성할 때 빠르게 찾아볼 수 있는 핵심 레퍼런스 모음입니다. **Base R과 tidyverse 문법 대응표**, **주요 `ggplot2` 지오메트리(Geom) 정리**, **Python(Pandas)과 R(tidyverse) 비교**, 그리고 **추천 참고 자료**를 한곳에 정리했습니다.

## 부록 A. Base R vs tidyverse 치트시트

Base R은 추가 패키지 없이 어디서나 동작하며 간결한 벡터 연산과 패키지 개발에 강점이 있습니다. 반면 `tidyverse`(`dplyr`, `tidyr`, `readr`, `stringr` 등)는 일관된 함수 이름과 파이프(`|>`) 친화적인 구조로 가독성이 뛰어납니다. 상황에 맞게 두 스타일을 자유롭게 오가는 것이 이상적입니다.

### 1. 데이터 조작 핵심 대응표

데이터프레임 `df`가 있다고 가정합니다.

| 작업 | Base R | tidyverse (`dplyr` / `tidyr` / `readr`) |
| --- | --- | --- |
| CSV 읽기 | `read.csv("file.csv")` | `readr::read_csv("file.csv")` |
| CSV 저장 | `write.csv(df, "out.csv", row.names = FALSE)` | `readr::write_csv(df, "out.csv")` |
| 구조 확인 | `str(df)` | `dplyr::glimpse(df)` |
| 행 필터링 | `df[df$x > 10 & !is.na(df$x), ]` 또는 `subset(df, x > 10)` | `df |> filter(x > 10)` |
| 열 선택 | `df[, c("a", "b")]` | `df |> select(a, b)` |
| 열 제외 | `df[, !(names(df) %in% "a")]` | `df |> select(-a)` |
| 정렬 (오름/내림) | `df[order(df$a, -df$b), ]` | `df |> arrange(a, desc(b))` |
| 열 추가/수정 | `df$c <- df$a + df$b` | `df |> mutate(c = a + b)` |
| 열 이름 변경 | `names(df)[names(df) == "a"] <- "alpha"` | `df |> rename(alpha = a)` |
| 중복 제거 | `df[!duplicated(df$id), ]` | `df |> distinct(id, .keep_all = TRUE)` |
| 그룹 요약 | `aggregate(y ~ g, data = df, FUN = mean, na.rm = TRUE)` | `df |> summarise(m = mean(y, na.rm = TRUE), .by = g)` |
| 빈도 집계 | `table(df$g)` | `df |> count(g, sort = TRUE)` |
| 왼쪽 조인 | `merge(df1, df2, by = "id", all.x = TRUE)` | `left_join(df1, df2, by = "id")` |
| 행 결합 | `rbind(df1, df2)` | `bind_rows(df1, df2)` |
| 결측치 행 제거 | `na.omit(df)` | `tidyr::drop_na(df)` |
| 결측치 채우기 | `df$x[is.na(df$x)] <- 0` | `tidyr::replace_na(df, list(x = 0))` |
| 넓은 → 긴 변환 | `reshape(..., direction = "long")` | `tidyr::pivot_longer(...)` |
| 긴 → 넓은 변환 | `reshape(..., direction = "wide")` | `tidyr::pivot_wider(...)` |
| 행 번호 슬라이싱 | `df[1:5, ]` | `df |> slice(1:5)` |

### 2. 빠른 코드 비교 예제

같은 전처리 작업을 Base R과 tidyverse로 나란히 작성해 보면 두 스타일의 차이가 선명합니다.

```r
# Base R 스타일
sub <- mtcars[mtcars$cyl %in% c(4, 6), ]
sub$kpl <- sub$mpg * 0.425
agg <- aggregate(kpl ~ cyl, data = sub, FUN = mean)
agg[order(-agg$kpl), ]
```

```r
# tidyverse 스타일
library(dplyr)

mtcars |>
  filter(cyl %in% c(4, 6)) |>
  mutate(kpl = mpg * 0.425) |>
  summarise(mean_kpl = mean(kpl), .by = cyl) |>
  arrange(desc(mean_kpl))
```

> **참고**: R 4.1부터 도입된 내장 파이프 `|>`는 별도 패키지 로드 없이 사용할 수 있으며, `dplyr` 1.1+의 `.by` 인수를 사용하면 `group_by()`와 `ungroup()` 없이도 한 줄로 그룹 집계를 마칠 수 있습니다.

## 부록 B. 주요 `ggplot2` 지오메트리(Geom) 레퍼런스

데이터의 변수 개수와 자료형(연속형/범주형)에 맞춰 알맞은 `geom_*()`을 선택하는 것이 효과적인 시각화의 출발점입니다.

### 1. 변수 유형별 지오메트리 빠른 찾기

| 목적 | 변수 유형 | 대표 Geom | 주요 미학 매핑(`aes`) |
| --- | --- | --- | --- |
| 단변량 분포 | 연속형 1개 | `geom_histogram()` | `x` (`bins`, `binwidth`) |
| 부드러운 분포 | 연속형 1개 | `geom_density()` | `x`, `fill` |
| 범주 빈도 | 범주형 1개 | `geom_bar()` | `x` (`y`는 자동 집계) |
| 범주별 값 비교 | 범주형 + 연속형 | `geom_col()` | `x`, `y` |
| 분포 요약 비교 | 범주형 + 연속형 | `geom_boxplot()` | `x`, `y`, `fill` |
| 밀도 + 분포 비교 | 범주형 + 연속형 | `geom_violin()` | `x`, `y`, `fill` |
| 두 연속 변수 관계 | 연속형 + 연속형 | `geom_point()` | `x`, `y`, `color`, `size` |
| 겹침 완화 산점도 | 범주형/이산형 | `geom_jitter()` | `x`, `y` (`width`, `height`) |
| 추세선 / 회귀선 | 연속형 + 연속형 | `geom_smooth()` | `x`, `y` (`method = "lm"`) |
| 시계열 / 변화 | 순서/시간 + 연속형 | `geom_line()` | `x`, `y`, `color`, `group` |
| 누적 영역 추세 | 순서/시간 + 연속형 | `geom_area()` | `x`, `y`, `fill` |
| 오차막대 | 범주형 + 연속형 | `geom_errorbar()` | `x`, `ymin`, `ymax` |
| 텍스트 라벨 | 좌표 + 문자 | `geom_text()` / `geom_label()` | `x`, `y`, `label` |
| 2차원 밀도/히트맵 | 이산/연속 2개 | `geom_tile()` | `x`, `y`, `fill` |
| 기준선 추가 | 수평/수직/사선 | `geom_hline()`, `geom_vline()`, `geom_abline()` | `yintercept`, `xintercept` |

### 2. 자주 함께 쓰는 스케일·테마·저장 팁

```r
library(ggplot2)

p <- ggplot(mtcars, aes(x = wt, y = mpg, color = factor(cyl))) +
  geom_point(size = 2.5, alpha = 0.85) +
  geom_smooth(method = "lm", se = FALSE) +
  scale_color_brewer(palette = "Dark2") +      # 색맹 친화 팔레트
  scale_x_continuous(labels = scales::comma) + # 천 단위 콤마
  labs(
    title = "차량 무게와 연비의 관계",
    x = "무게 (1,000 lb)",
    y = "연비 (mpg)",
    color = "실린더"
  ) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "top")

# 고해상도 이미지 저장 (논문·보고서용)
ggsave("output/wt_mpg.png", plot = p, width = 7, height = 4.5, dpi = 300)
```

> **팁**: `geom_bar()`는 **개수를 자동 계산**하므로 `y`를 넘기지 않고, 이미 계산된 요약값을 막대로 그릴 때는 **`geom_col()`**을 사용합니다.

## 부록 C. Python(Pandas) ↔ R(tidyverse) 비교

Python과 R을 함께 다루는 개발자를 위해 두 언어의 대표적인 데이터 분석 문법을 나란히 비교했습니다.

### 1. 핵심 문법 1:1 대응표

| 작업 | R (tidyverse) | Python (Pandas) |
| --- | --- | --- |
| 라이브러리 로드 | `library(tidyverse)` | `import pandas as pd` |
| CSV 읽기 | `read_csv("data.csv")` | `pd.read_csv("data.csv")` |
| 처음 5행 보기 | `head(df, 5)` | `df.head(5)` |
| 구조 및 타입 | `glimpse(df)` | `df.info()` |
| 기술 통계 | `summary(df)` | `df.describe()` |
| 행 필터링 | `df \|> filter(age >= 20)` | `df.query("age >= 20")` 또는 `df[df["age"] >= 20]` |
| 열 선택 | `df \|> select(name, age)` | `df[["name", "age"]]` |
| 파생 열 추가 | `df \|> mutate(bmi = w / (h^2))` | `df.assign(bmi=lambda d: d["w"] / (d["h"]**2))` |
| 정렬 | `df \|> arrange(desc(score))` | `df.sort_values("score", ascending=False)` |
| 그룹 집계 | `df \|> summarise(m = mean(x), .by = g)` | `df.groupby("g", as_index=False)["x"].mean()` |
| 병합 (Left Join) | `left_join(a, b, by = "id")` | `a.merge(b, on="id", how="left")` |
| 결측치 표현 | `NA` | `np.nan` / `pd.NA` / `None` |
| 결측치 확인 | `is.na(x)` | `pd.isna(x)` |
| 결측치 제거 | `drop_na(df)` | `df.dropna()` |
| 피벗 (Wide → Long) | `pivot_longer(...)` | `df.melt(...)` |
| 피벗 (Long → Wide) | `pivot_wider(...)` | `df.pivot(...)` / `df.pivot_table(...)` |
| 문자열 포함 | `str_detect(s, "pat")` | `s.str.contains("pat")` |
| 인덱스 시작 | **1부터 시작** | **0부터 시작** |
| 할당 연산자 | `<-` (관례) | `=` |
| 불변성(기본) | Copy-on-modify (원본 보존) | 일부 연산은 뷰/참조 주의 |

### 2. 철학적인 차이 요약

- **인덱싱**: R은 통계·수학 표기법에 맞춰 **1-based indexing**을 쓰고, `df[1:3, ]`처럼 끝 인덱스를 **포함**합니다. Python은 0-based이며 슬라이스 끝을 포함하지 않습니다.
- **시각화**: R은 `ggplot2`라는 단일 표준 문법이 강력하게 자리 잡고 있고, Python은 `matplotlib`, `seaborn`, `plotly`, `plotnine` 등 여러 선택지가 공존합니다.
- **통계 모델링**: R은 `lm()`, `glm()`, `aov()`, `t.test()` 등 통계 검정과 포뮬러 문법(`y ~ x1 + x2`)이 언어 코어에 기본 내장되어 있어 탐색·추론 통계에서 매우 간결합니다.
- **확장성**: 일반 백엔드 서비스·딥러닝 파이프라인에는 Python이, 재현 가능한 통계 리포트(Quarto)·생물통계·학술 연구에는 R이 특히 강점을 발휘합니다.

## 부록 D. 추천 참고 자료 및 학습 로드맵

R 생태계는 수준 높은 무료 온라인 도서와 공식 문서가 매우 풍부합니다.

### 1. 필수 무료 온라인 도서

- **R for Data Science (2nd edition)** — Hadley Wickham, Mine Çetinkaya-Rundel, Garrett Grolemund (`r4ds.hadley.nz`): 현대 tidyverse 워크플로우의 바이블입니다.
- **Advanced R (2nd edition)** — Hadley Wickham (`adv-r.hadley.nz`): 함수형 프로그래밍, 스코프, 메타프로그래밍, S3/R6 객체지향 등 R의 내부 원리를 깊이 다룹니다.
- **R Packages (2nd edition)** — Hadley Wickham, Jennifer Bryan (`r-pkgs.org`): 패키지 개발, `roxygen2`, `testthat`, CRAN 배포까지 실전 가이드를 제공합니다.
- **ggplot2: Elegant Graphics for Data Analysis** (`ggplot2-book.org`): 그래픽 문법의 원리와 고급 커스터마이징을 배울 수 있습니다.
- **Tidy Modeling with R** (`tmwr.org`): `tidymodels` 기반의 체계적인 머신러닝 워크플로우를 다룹니다.

### 2. 공식 문서 및 치트시트

- **Posit Cheatsheets** (`posit.co/resources/cheatsheets`): `dplyr`, `tidyr`, `ggplot2`, `stringr`, `lubridate`, `purrr`, `Quarto` 등 주요 패키지의 2쪽 요약 치트시트(PDF).
- **Quarto 공식 가이드** (`quarto.org/docs/guide`): 리포트, 프레젠테이션, 웹사이트, 전자책 제작 문서.
- **CRAN Task Views** (`cran.r-project.org/web/views`): 시계열, 공간 데이터, 베이지안 통계, 생물정보학 등 분야별 핵심 패키지 큐레이션.

### 3. 분야별 다음 학습 추천

| 관심 분야 | 추천 핵심 패키지 |
| --- | --- |
| 머신러닝 / 예측 모델링 | `tidymodels` (`recipes`, `parsnip`, `rsample`, `yardstick`, `tune`) |
| 대용량 데이터 고속 처리 | `data.table`, `arrow`, `duckdb`, `dtplyr` |
| 인터랙티브 웹 대시보드 | `shiny`, `bslib`, `plotly`, `DT` |
| 시계열 분석·예측 | `tsibble`, `fable`, `feasts` |
| 공간 데이터 / 지도 | `sf`, `terra`, `tmap` |
| 표 디자인(출판급) | `gt`, `flextable`, `reactable` |

---

## 요약

- 부록 A는 **Base R vs tidyverse**의 핵심 데이터 조작 함수를 1:1로 비교해 두 스타일을 자유롭게 오갈 수 있도록 정리했습니다.
- 부록 B는 변수 유형별 대표 **`ggplot2` 지오메트리**와 `ggsave()` 저장 패턴을 제공합니다.
- 부록 C는 **Python(Pandas) ↔ R(tidyverse)** 문법 대응과 두 언어의 철학적 차이를 요약합니다.
- 부록 D는 이후 심화 학습을 위한 무료 온라인 도서, 치트시트, 분야별 핵심 패키지를 안내합니다.

## 연습문제

1. 부록 A의 표를 참고하여, `iris` 데이터셋에서 `Petal.Length > 4`인 행만 추린 뒤 `Species`별 평균 `Sepal.Width`를 구하는 코드를 **Base R**과 **tidyverse** 두 가지 방식으로 각각 작성해 보세요.
2. 부록 B를 보고 "월별 매출 추이", "부서별 평균 연봉 비교", "두 연속형 변수의 관계"에 가장 알맞은 `ggplot2` 지오메트리를 각각 고르고 이유를 적어 보세요.
3. 부록 C를 참고하여, 아래 Pandas 코드를 R tidyverse 코드로 변환해 보세요.
   `df.query("score >= 80").groupby("team", as_index=False)["score"].mean().sort_values("score", ascending=False)`
4. `geom_bar()`와 `geom_col()`의 차이를 예시 데이터와 함께 설명해 보세요.
5. 부록 D의 추천 패키지 중 본인의 업무나 관심사에 가장 가까운 분야 하나를 골라, 공식 문서나 치트시트를 확인하고 다음 학습 계획을 3줄로 정리해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 탐색적 데이터 분석(EDA) 리포트](ch18-실전프로젝트EDA리포트.md) | [목차](00-목차.md)
