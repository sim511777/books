# 17장. Quarto 리포트, 패키지 구조와 testthat

📖 [◀ 이전: 16장. 선형 회귀와 모델 진단](ch16-선형회귀와모델진단.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 탐색적 데이터 분석(EDA) 리포트 ▶](ch18-실전프로젝트EDA리포트.md)

---

분석 결과를 콘솔에 출력하고 그래프를 수동으로 캡처해 문서에 붙여 넣는 방식은 데이터가 조금만 바뀌어도 처음부터 다시 작업해야 하는 큰 부담을 줍니다. R 생태계가 오랫동안 사랑받아 온 핵심 이유 중 하나는 **분석 코드, 실행 결과, 설명 문장을 하나의 문서로 결합하는 재현 가능한 리포팅(Reproducible Reporting)**과 **코드를 재사용·검증할 수 있는 패키지 및 자동 테스트 체계**가 매우 잘 정비되어 있기 때문입니다.

이 장에서는 R Markdown의 차세대 표준인 **Quarto**로 자동화된 리포트를 작성하는 방법, 여러 프로젝트에서 함수를 깔끔하게 공유하기 위한 **R 패키지 구조**, 그리고 `testthat`으로 함수의 동작을 검증하는 **단위 테스트**와 `renv` 의존성 관리까지 실무 엔지니어링의 핵심을 다룹니다.

## 17.1 Quarto로 재현 가능한 리포트 만들기

**Quarto**는 Posit(구 RStudio)이 개발한 오픈소스 과학·기술 출판 시스템입니다. R뿐 아니라 Python, Julia, Observable JS까지 지원하며, 하나의 `.qmd` 소스 파일에서 HTML, PDF, Word, RevealJS 슬라이드, 웹사이트, 전자책까지 다양한 형식으로 렌더링할 수 있습니다.

### `.qmd` 파일의 기본 구조

Quarto 문서(`.qmd`)는 크게 세 부분으로 구성됩니다.

1. **YAML 헤더**: 문서 상단 `---` 사이에 제목, 작성자, 출력 형식, 목차 옵션 등을 지정합니다.
2. **마크다운 본문**: 일반 텍스트, 제목, 목록, 표, 링크 등을 작성합니다.
3. **실행 코드 청크**: ```` ```{r} ```` 블록 안에 R 코드를 작성하고, `#|`(해시-파이프) 주석으로 청크 옵션을 지정합니다.

````markdown
---
title: "자동차 연비 분석 리포트"
author: "김데이터"
date: today
format:
  html:
    toc: true
    code-fold: true
    theme: cosmo
execute:
  echo: true
  warning: false
  message: false
---

## 데이터 개요

`mtcars` 데이터셋에는 총 `r nrow(mtcars)`개 차량 모델의 정보가 들어 있습니다.

```{r}
#| label: tbl-summary
#| tbl-cap: "변속기 유형별 평균 연비와 마력"
library(dplyr)

mtcars |>
  mutate(am = if_else(am == 0, "자동", "수동")) |>
  group_by(am) |>
  summarise(
    차량수 = n(),
    평균연비 = round(mean(mpg), 1),
    평균마력 = round(mean(hp), 1)
  ) |>
  knitr::kable()
```

```{r}
#| label: fig-wt-mpg
#| fig-cap: "차량 무게와 연비의 관계"
#| fig-width: 7
#| fig-height: 4.5
library(ggplot2)

ggplot(mtcars, aes(x = wt, y = mpg)) +
  geom_point(color = "steelblue", size = 2.5) +
  geom_smooth(method = "lm", se = TRUE, color = "firebrick") +
  theme_minimal()
```
````

### 자주 쓰는 코드 청크 옵션 (`#|`)

Quarto는 R Markdown의 `{r echo=FALSE}` 문법 대신 `#|` 주석 문법을 권장합니다. 줄바꿈이 깔끔하고 자동완성과 가독성이 뛰어나기 때문입니다.

| 옵션 | 설명 | 예시 |
| --- | --- | --- |
| `#| label` | 청크 고유 이름 (`fig-`, `tbl-` 접두사 시 교차참조 가능) | `#| label: fig-sales` |
| `#| echo` | 보고서에 코드 표시 여부 | `#| echo: false` |
| `#| eval` | 코드 실행 여부 | `#| eval: false` |
| `#| include` | 코드와 출력 결과를 모두 숨김(설정 청크에 유용) | `#| include: false` |
| `#| warning` / `#| message` | 경고/메시지 출력 여부 | `#| message: false` |
| `#| fig-cap` / `#| tbl-cap` | 그림/표 캡션 | `#| fig-cap: "월별 매출"` |
| `#| cache` | 시간이 오래 걸리는 청크 결과 캐시 | `#| cache: true` |

> **참고**: Quarto에서는 본문에서 `@fig-wt-mpg` 또는 `@tbl-summary`처럼 참조하면 자동으로 "그림 1", "표 1" 번호가 매겨지고 하이퍼링크가 생성됩니다.

### 매개변수화된 리포트(`params`)와 렌더링

같은 템플릿으로 부서별·연도별 리포트를 수십 개 만들어야 한다면 YAML에 `params`를 선언합니다.

```yaml
---
title: "지역별 실적 리포트"
format: html
params:
  region: "Seoul"
  year: 2026
---
```

본문 R 코드 안에서는 `params$region`, `params$year`로 값에 접근합니다. 터미널이나 R 콘솔에서 다음처럼 다른 매개변수를 넘겨 렌더링할 수 있습니다.

```bash
# 터미널에서 렌더링
quarto render report.qmd
quarto render report.qmd -P region:Busan -P year:2026
quarto render report.qmd --to pdf
```

```r
# R 콘솔에서 렌더링 (quarto 패키지 사용)
quarto::quarto_render(
  input = "report.qmd",
  execute_params = list(region = "Busan", year = 2026)
)
```

## 17.2 R 패키지 구조 이해하기

분석 스크립트가 늘어나면서 같은 전처리·시각화 함수를 여러 프로젝트에 복사해 붙여 넣기 시작하면 수정이 불가능한 상태가 됩니다. 이때 함수를 **R 패키지**로 묶어 두면 버전 관리, 문서화, 자동 테스트, 팀 내 배포가 모두 표준화됩니다.

`usethis::create_package("mytools")`를 실행하면 다음과 같은 표준 디렉터리 구조가 생성됩니다.

```text
mytools/
├── DESCRIPTION        # 패키지 메타데이터(이름, 버전, 작성자, 의존성)
├── NAMESPACE          # 외부 공개 함수(export) 및 가져온 함수(import) 목록
├── R/                 # R 함수 소스 파일들 (.R)
│   └── stats_utils.R
├── man/               # roxygen2가 자동 생성하는 도움말 문서 (.Rd)
│   └── z_score.Rd
├── tests/             # 자동화 테스트 디렉터리
│   ├── testthat.R
│   └── testthat/
│       └── test-stats_utils.R
├── data/              # 패키지에 포함할 데이터 (.rda)
└── mytools.Rproj      # RStudio 프로젝트 설정 파일
```

각 파일과 폴더의 역할은 매우 명확합니다.

- **`DESCRIPTION`**: 패키지의 신분증입니다. `Imports:`에는 패키지 코드가 사용하는 외부 패키지를, `Suggests:`에는 `testthat`이나 예제·비네트에만 쓰이는 패키지를 적습니다.
- **`NAMESPACE`**: 직접 손으로 편집하지 않고 `roxygen2`가 자동 생성합니다. 어떤 함수를 사용자에게 공개할지 결정합니다.
- **`R/`**: 순수 함수 정의만 담습니다. 최상위 수준에서 `library()`나 `setwd()`를 호출하지 않고, 외부 함수는 `dplyr::filter()`처럼 네임스페이스를 명시하는 것이 원칙입니다.
- **`man/`**: `?함수이름`으로 조회되는 도움말 파일입니다. 역시 `roxygen2`가 자동 생성합니다.

> **참고**: 패키지 내부 코드에서는 `library(dplyr)`를 절대 쓰지 마세요. 대신 `usethis::use_package("dplyr")`로 `DESCRIPTION`의 `Imports`에 등록한 뒤, 코드에서 `dplyr::filter()`처럼 호출하거나 `#' @importFrom dplyr filter`를 사용합니다.

## 17.3 `usethis`, `devtools`, `roxygen2` 워크플로우

현대 R 패키지 개발은 `usethis`(구조 생성 자동화), `roxygen2`(주석으로 문서·NAMESPACE 생성), `devtools`(개발 루프 통합) 세 패키지가 사실상 표준입니다.

```r
# 최초 1회 설치
install.packages(c("devtools", "usethis", "roxygen2", "testthat"))

# 1. 새 패키지 생성
usethis::create_package("c:/work/mytools")

# 2. 의존 패키지 등록 (예: stats 사용)
usethis::use_package("stats")

# 3. R 소스 파일 생성 (R/stats_utils.R)
usethis::use_r("stats_utils")
```

`R/stats_utils.R` 파일에 `roxygen2` 주석(`#'`)과 함께 함수를 작성해 보겠습니다.

```r
#' Z-점수(표준화 값) 계산
#'
#' 숫자 벡터를 평균 0, 표준편차 1인 값으로 표준화합니다.
#'
#' @param x 표준화할 숫자 벡터.
#' @param na_rm 논리값. `TRUE`이면 계산 전에 결측치(`NA`)를 무시합니다.
#'
#' @return 입력 벡터와 길이가 같은 표준화된 숫자 벡터.
#' @export
#'
#' @examples
#' z_score(c(10, 20, 30, 40, 50))
#' z_score(c(10, NA, 30, 40), na_rm = TRUE)
z_score <- function(x, na_rm = FALSE) {
  if (!is.numeric(x)) {
    stop("`x`는 숫자 벡터여야 합니다.", call. = FALSE)
  }

  mu <- mean(x, na.rm = na_rm)
  sigma <- stats::sd(x, na.rm = na_rm)

  if (is.na(sigma) || sigma == 0) {
    stop("표준편차가 0이거나 계산할 수 없습니다.", call. = FALSE)
  }

  (x - mu) / sigma
}
```

코드를 작성한 뒤에는 `devtools`의 핵심 함수 4단계로 개발 사이클을 반복합니다.

```r
devtools::document()   # roxygen2 주석으로 man/*.Rd 및 NAMESPACE 자동 생성
devtools::load_all()   # 패키지 설치 없이 현재 메모리에 즉시 로드
devtools::test()       # tests/testthat/ 내 모든 단위 테스트 실행
devtools::check()      # CRAN 수준의 종합 검사(문서, 의존성, 테스트, 문법)
```

| `devtools` 함수 | 단축키 (RStudio) | 역할 |
| --- | --- | --- |
| `load_all()` | `Ctrl+Shift+L` | 변경한 함수를 즉시 시험 |
| `document()` | `Ctrl+Shift+D` | 도움말 및 `NAMESPACE` 갱신 |
| `test()` | `Ctrl+Shift+T` | 전체 단위 테스트 실행 |
| `check()` | `Ctrl+Shift+E` | 배포 전 종합 품질 검사 |

## 17.4 `testthat`으로 단위 테스트 작성하기

함수가 "방금 콘솔에서 한 번 돌려보니 잘 동작했다"는 확인만으로는 충분하지 않습니다. 나중에 코드를 리팩터링하거나 엣지 케이스(결측치, 길이 0 벡터, 잘못된 자료형 등)가 들어왔을 때 망가지지 않았음을 **자동으로 검증**하려면 **단위 테스트(unit test)**가 필요합니다.

`usethis::use_test("stats_utils")`를 실행하면 `tests/testthat/test-stats_utils.R` 파일이 만들어집니다.

```r
test_that("z_score가 정상 숫자 벡터를 올바르게 표준화한다", {
  result <- z_score(c(10, 20, 30, 40, 50))

  expect_length(result, 5)
  expect_equal(mean(result), 0)
  expect_equal(stats::sd(result), 1)
})

test_that("na_rm 옵션이 결측치를 올바르게 처리한다", {
  x <- c(10, NA, 30, 50)

  expect_true(all(is.na(z_score(x, na_rm = FALSE))))

  res_clean <- z_score(x, na_rm = TRUE)
  expect_true(is.na(res_clean[2]))
  expect_equal(mean(res_clean, na.rm = TRUE), 0)
})

test_that("잘못된 입력이나 상수 벡터에서 오류를 발생시킨다", {
  expect_error(z_score("문자열"), "숫자 벡터")
  expect_error(z_score(c(5, 5, 5)), "표준편차가 0")
})
```

`devtools::test()`를 실행하면 다음과 같이 각 테스트 파일의 통과/실패 현황이 출력됩니다.

```text
ℹ Testing mytools
✔ | F W S OK | Context
✔ |        8 | stats_utils

══ Results ════════════════════════════════════════════════
[ FAIL 0 | WARN 0 | SKIP 0 | PASS 8 ]
```

### 자주 쓰는 `testthat` expectation 함수

| 함수 | 검증 내용 |
| --- | --- |
| `expect_equal(x, y)` | 부동소수점 오차를 허용하며 값이 같은지 검사 |
| `expect_identical(x, y)` | 자료형·속성까지 완전히 동일한지 검사 |
| `expect_true(x)` / `expect_false(x)` | 논리 결과가 `TRUE`/`FALSE`인지 검사 |
| `expect_length(x, n)` | 길이가 `n`인지 검사 |
| `expect_error(expr, regexp)` | 오류가 발생하고 메시지가 패턴과 일치하는지 검사 |
| `expect_warning(expr, regexp)` | 경고가 발생하는지 검사 |
| `expect_s3_class(x, class)` | 객체의 S3 클래스가 일치하는지 검사 |

> **팁**: `expect_equal()`은 `0.1 + 0.2`와 `0.3` 같은 미세한 부동소수점 차이를 허용하므로 수치 계산 검증에 적합하고, `expect_identical()`은 자료형(`integer` vs `double`)까지 엄격하게 비교할 때 사용합니다.

## 17.5 `renv`로 패키지 환경 재현성 확보하기

Quarto 리포트와 테스트 코드를 완벽하게 작성했더라도, 6개월 뒤 `dplyr`이나 `ggplot2`가 메이저 업데이트되면서 다른 PC에서 코드가 깨질 수 있습니다. `renv` 패키지는 **프로젝트별로 독립된 패키지 라이브러리**를 만들고 정확한 버전 정보를 `renv.lock` 파일에 기록해 줍니다.

```r
# 1. 프로젝트에 renv 초기화 (최초 1회)
renv::init()

# 2. 평소처럼 패키지를 설치·사용한 뒤 현재 상태를 lockfile에 기록
renv::snapshot()

# 3. 다른 PC나 동료가 저장소를 복제한 뒤 동일한 버전으로 복원
renv::restore()

# 4. 현재 프로젝트의 패키지 버전과 lockfile 일치 여부 확인
renv::status()
```

| 파일/명령 | 역할 | Git 커밋 여부 |
| --- | --- | --- |
| `renv.lock` | 정확한 R 버전 및 모든 패키지 버전/출처 기록 | 반드시 커밋 |
| `.Rprofile` | 프로젝트 시작 시 `renv` 자동 활성화 | 반드시 커밋 |
| `renv/library/` | 실제 설치된 패키지 바이너리 | `.gitignore`에 자동 제외 |

Quarto(`.qmd`) + 패키지 구조(`R/`, `roxygen2`) + `testthat` + `renv` 네 가지를 조합하면, 혼자서도 편하고 팀과 협업할 때는 더욱 강력한 **재현 가능한 R 프로젝트**를 완성할 수 있습니다.

## 요약

- **Quarto(`.qmd`)**는 YAML 헤더, 마크다운 본문, `#|` 옵션 기반 코드 청크를 결합해 HTML/PDF/Word 등 다양한 형식의 재현 가능한 리포트를 생성합니다.
- `params`를 활용하면 동일한 `.qmd` 템플릿으로 지역·기간별 리포트를 자동화해 렌더링할 수 있습니다.
- 표준 R 패키지는 `DESCRIPTION`, `NAMESPACE`, `R/`, `man/`, `tests/testthat/` 구조로 이루어지며, `usethis`·`roxygen2`·`devtools`(`document()`, `load_all()`, `test()`, `check()`)로 개발합니다.
- `testthat`의 `test_that()`과 `expect_*()` 함수로 정상 케이스뿐 아니라 결측치, 잘못된 자료형 같은 엣지 케이스까지 자동 검증합니다.
- **`renv`**는 `renv.lock` 파일로 프로젝트별 패키지 버전을 고정해 시간이 지나도, 다른 환경에서도 동일한 실행 결과를 보장합니다.

## 연습문제

1. `mtcars` 데이터셋의 요약 통계표(`knitr::kable()`)와 무게-연비 산점도(`ggplot2`)를 포함한 간단한 `analysis.qmd` 문서를 작성하고, `code-fold: true` 옵션으로 HTML로 렌더링해 보세요.
2. 1번 문서에 `params: cyl_filter: 4`를 추가해 특정 실린더 수(`cyl`)에 해당하는 차량만 필터링하여 리포트가 출력되도록 수정해 보세요.
3. 입력 숫자 벡터를 최솟값 0, 최댓값 1 사이로 변환하는 `min_max_scale(x, na_rm = FALSE)` 함수를 `roxygen2` 주석(`@param`, `@return`, `@export`, `@examples`)과 함께 작성해 보세요.
4. 3번 함수에 대해 (a) 정상 벡터, (b) `NA` 포함 벡터, (c) 모든 값이 같은 상수 벡터, (d) 문자형 벡터 입력을 검증하는 `testthat` 테스트를 작성해 보세요.
5. `expect_equal()`과 `expect_identical()`의 차이를 `c(1, 2, 3)`과 `1:3`, 그리고 `0.1 + 0.2`와 `0.3`의 비교 사례를 들어 설명해 보세요.

---

📖 [◀ 이전: 16장. 선형 회귀와 모델 진단](ch16-선형회귀와모델진단.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 탐색적 데이터 분석(EDA) 리포트 ▶](ch18-실전프로젝트EDA리포트.md)
