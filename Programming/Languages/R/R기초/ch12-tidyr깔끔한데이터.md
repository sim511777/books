# 12장. tidyr로 깔끔한 데이터(Tidy Data) 만들기

📖 [◀ 이전: 11장. dplyr로 데이터 변환하기](ch11-dplyr데이터변환.md) | [목차](00-목차.md) | [다음: 13장. stringr, forcats와 실전 전처리 ▶](ch13-stringr과forcats.md)

---

보고서용으로 만들어진 Excel 표는 사람이 눈으로 읽기에는 편하지만 R의 `dplyr`이나 `ggplot2`에 그대로 넣으면 다루기 매우 까다롭습니다. 예를 들어 월별 매출이 `2026_01`, `2026_02`, `2026_03`처럼 옆으로 쭉 펼쳐져 있다면 연도별·월별 그룹 집계를 하거나 시계열 그래프를 그리기가 번거롭습니다.

이 장에서는 해들리 위컴(Hadley Wickham)이 제안한 **깔끔한 데이터(Tidy Data)** 원칙을 이해하고, **`tidyr`** 패키지로 데이터의 형태를 자유자재로 바꾸고 결측치와 복합 문자열 열을 정돈하는 방법을 배웁니다.

---

## 1. Tidy Data의 3가지 원칙

데이터셋이 "깔끔하다(tidy)"고 말하려면 다음 세 가지 원칙을 동시에 만족해야 합니다.

1. **각 변수(variable)는 하나의 열(column)을 이룹니다.**
2. **각 관측치(observation)는 하나의 행(row)을 이룹니다.**
3. **각 값(value)은 하나의 셀(cell)을 이룹니다.**

이 원칙만 지켜져도 `dplyr`의 모든 동사와 `ggplot2`의 시각화가 별도의 우회 없이 곧바로 동작합니다.

| 지저분한 데이터의 흔한 유형 | 해결 함수 (`tidyr`) |
|-----------------------------|---------------------|
| 열 이름에 실제 값(연도, 월, 제품명)이 들어 있음 | `pivot_longer()` |
| 하나의 관측치가 여러 행에 흩어져 있음 | `pivot_wider()` |
| 한 셀에 `"서울-강남"`처럼 두 가지 정보가 합쳐져 있음 | `separate_wider_delim()` |
| 여러 열의 값을 한 열로 묶어야 함 | `unite()` |
| 암묵적/명시적 결측치가 섞여 있음 | `drop_na()`, `fill()`, `replace_na()`, `complete()` |

---

## 2. 피벗 변환: `pivot_longer()`와 `pivot_wider()`

가장 자주 마주치는 형태 변환은 넓은 표(Wide)를 긴 표(Long)로 바꾸거나 그 반대로 되돌리는 **피벗(pivot)** 작업입니다.

![Wide와 Long 형식 Tidy Data 변환](images/ch12-tidy-data.svg)

### Wide → Long: `pivot_longer()`

옆으로 펼쳐진 열 이름들이 사실 하나의 변수(예: `month` 또는 `year`) 값이라면 `pivot_longer()`로 길게 쌓아 줍니다.

```r
library(tidyr)
library(dplyr)

sales_wide <- tibble(
  branch    = c("서울", "부산", "대구"),
  `2026_01` = c(120, 85, 60),
  `2026_02` = c(135, 92, 70),
  `2026_03` = c(150, 100, 68)
)

sales_long <- sales_wide |>
  pivot_longer(
    cols      = starts_with("2026_"),
    names_to  = "month",
    values_to = "revenue"
  )

sales_long
# # A tibble: 9 × 3
#   branch month   revenue
#   <chr>  <chr>     <dbl>
# 1 서울   2026_01     120
# 2 서울   2026_02     135
# 3 서울   2026_03     150
# 4 부산   2026_01      85
# 5 부산   2026_02      92
# 6 부산   2026_03     100
# 7 대구   2026_01      60
# 8 대구   2026_02      70
# 9 대구   2026_03      68
```

### 열 이름에서 여러 변수 동시에 분리하기

`names_to`에 여러 이름을 벡터로 주고 `names_sep`를 지정하면 피벗과 동시에 열 이름 분리까지 끝낼 수 있습니다.

```r
sales_wide |>
  pivot_longer(
    cols      = starts_with("2026_"),
    names_to  = c("year", "month"),
    names_sep = "_",
    names_transform = list(year = as.integer, month = as.integer),
    values_to = "revenue"
  )
```

### Long → Wide: `pivot_wider()`

최종 보고서 표를 만들거나 상관계수 행렬처럼 가로 비교가 필요한 표로 되돌릴 때는 `pivot_wider()`를 사용합니다.

```r
sales_long |>
  pivot_wider(
    names_from  = month,
    values_from = revenue,
    values_fill = 0    # 해당 조합에 값이 없을 때 0으로 채움
  )
# # A tibble: 3 × 4
#   branch `2026_01` `2026_02` `2026_03`
#   <chr>      <dbl>     <dbl>     <dbl>
# 1 서울         120       135       150
# 2 부산          85        92       100
# 3 대구          60        70        68
```

> **참고**: `pivot_wider()` 실행 시 동일한 `(식별자, names_from)` 조합에 값이 여러 개 존재하면 각 셀이 리스트 열(list-column)로 만들어지는 경고가 뜹니다. 이때는 `values_fn = sum`처럼 집계 함수를 지정해 해결할 수 있습니다.

---

## 3. 열 분리와 결합: `separate_wider_*()`와 `unite()`

`tidyr 1.3+`부터는 기존의 `separate()` 대신 의도가 더 명확한 **`separate_wider_delim()`** 계열 함수를 권장합니다.

### 구분자로 열 나누기: `separate_wider_delim()`

```r
locations <- tibble(
  id   = 1:3,
  info = c("서울-강남구-06236", "부산-해운대구-48094", "대구-수성구-42111")
)

locations |>
  separate_wider_delim(
    cols  = info,
    delim = "-",
    names = c("city", "district", "zipcode")
  )
# # A tibble: 3 × 4
#      id city  district zipcode
#   <int> <chr> <chr>    <chr>
# 1     1 서울  강남구   06236
# 2     2 부산  해운대구 48094
# 3     3 대구  수성구   42111
```

조각의 개수가 행마다 다를 수 있다면 `too_few = "align_start"` 또는 `too_many = "merge"` 옵션으로 안전하게 제어할 수 있습니다.

### 고정 길이로 열 나누기: `separate_wider_position()`

코드 체계가 항상 일정한 자릿수로 되어 있다면 위치 기준으로 나눕니다.

```r
codes <- tibble(prod_code = c("EL2026A", "FN2025B"))

codes |>
  separate_wider_position(
    cols   = prod_code,
    widths = c(category = 2, year = 4, grade = 1)
  )
# # A tibble: 2 × 3
#   category year  grade
#   <chr>    <chr> <chr>
# 1 EL       2026  A
# 2 FN       2025  B
```

### 여러 열을 하나로 합치기: `unite()`

```r
date_parts <- tibble(year = 2026, month = 3, day = 15)

date_parts |>
  unite(col = "date_str", year, month, day, sep = "-", remove = FALSE)
# # A tibble: 1 × 4
#   date_str   year month   day
#   <chr>     <dbl> <dbl> <dbl>
# 1 2026-3-15  2026     3    15
```

### 구분자로 행 여러 개로 펼치기: `separate_longer_delim()`

한 셀에 `"R, Python, SQL"`처럼 쉼표로 태그가 묶여 있을 때 태그별 빈도를 세려면 행 방향으로 펼칩니다.

```r
skills <- tibble(
  user = c("민수", "지연"),
  tags = c("R,SQL", "R,Python,SQL")
)

skills |>
  separate_longer_delim(tags, delim = ",")
# # A tibble: 5 × 2
#   user  tags
#   <chr> <chr>
# 1 민수  R
# 2 민수  SQL
# 3 지연  R
# 4 지연  Python
# 5 지연  SQL
```

---

## 4. 결측치 다루기

데이터의 결측치는 두 가지 형태로 존재합니다.

- **명시적 결측치(explicit missing)**: 표 안에 `NA`로 눈에 띄게 기록되어 있는 값
- **암묵적 결측치(implicit missing)**: 아예 행 자체가 빠져 있어 보이지 않는 값

```r
stock <- tibble(
  store = c("A", "A", "B", "B", "B"),
  day   = c(1, 2, 1, 3, 4),
  qty   = c(10, NA, 5, 8, NA)
)
```

위 데이터에서 `B` 지점의 `day = 2`는 **암묵적 결측치**, `A` 지점의 `day = 2`와 `B` 지점의 `day = 4`는 **명시적 결측치**입니다.

### 결측치 처리 핵심 함수 4종

```r
# 1. complete(): 모든 조합을 만들어 암묵적 결측치를 명시적으로 드러냄
stock |>
  complete(store, day = 1:4, fill = list(qty = 0))

# 2. drop_na(): 결측치가 있는 행 제거 (특정 열 지정 가능)
stock |>
  drop_na(qty)

# 3. replace_na(): 결측치를 지정한 값으로 대체
stock |>
  replace_na(list(qty = 0))

# 4. fill(): 위/아래 값으로 채우기 (Excel 병합 셀 해제 후 필수!)
merged_df <- tibble(
  region = c("서울", NA, NA, "부산", NA),
  sales  = c(100, 120, 90, 80, 110)
)

merged_df |>
  fill(region, .direction = "down")
```

Excel에서 병합된 셀을 그대로 CSV로 내보내면 첫 행에만 값이 남고 아래는 빈칸(`NA`)이 됩니다. 이때 `fill(region, .direction = "down")` 한 줄이면 완벽하게 복원됩니다.

---

## 5. 중첩 데이터프레임: `nest()`와 `unnest()`

`tidyr`의 `nest()`는 그룹별 데이터를 **리스트 열(list-column)** 안에 작은 데이터프레임으로 묶어 저장합니다. 그룹별로 회귀 모델을 적합하거나 별도의 복잡한 계산을 수행할 때 유용합니다.

```r
nested <- sales_long |>
  nest(.by = branch)

nested
# # A tibble: 3 × 2
#   branch data
#   <chr>  <list>
# 1 서울   <tibble [3 × 2]>
# 2 부산   <tibble [3 × 2]>
# 3 대구   <tibble [3 × 2]>

# 다시 원래대로 펼치기
nested |>
  unnest(data)
```

---

## 6. 실전 예제: 지저분한 월별 매출 표 정제

실무에서 흔히 받는 형태의 지저분한 표(병합 셀 빈칸, 복합 열 이름, 결측 매출)를 `tidyr`와 `dplyr` 파이프라인으로 한 번에 깔끔하게 정제해 봅니다.

```r
messy <- tibble(
  region   = c("서울", NA, "부산", NA),
  channel  = c("온라인", "오프라인", "온라인", "오프라인"),
  `2026_1월` = c(500, 320, 210, NA),
  `2026_2월` = c(540, 310, 230, 180)
)

tidy_sales <- messy |>
  fill(region, .direction = "down") |>
  pivot_longer(
    cols      = starts_with("2026_"),
    names_to  = c("year", "month"),
    names_sep = "_",
    values_to = "sales"
  ) |>
  replace_na(list(sales = 0)) |>
  mutate(year = as.integer(year))

tidy_sales
# # A tibble: 8 × 5
#   region channel   year month sales
#   <chr>  <chr>    <int> <chr> <dbl>
# 1 서울   온라인    2026 1월     500
# 2 서울   온라인    2026 2월     540
# 3 서울   오프라인  2026 1월     320
# 4 서울   오프라인  2026 2월     310
# 5 부산   온라인    2026 1월     210
# 6 부산   온라인    2026 2월     230
# 7 부산   오프라인  2026 1월       0
# 8 부산   오프라인  2026 2월     180
```

이제 `tidy_sales`는 `dplyr`로 지역·월별 통계를 내거나 `ggplot2`로 추이 그래프를 그리기에 완벽한 Tidy Data가 되었습니다.

---

## 요약

- Tidy Data의 3원칙은 **변수마다 하나의 열, 관측치마다 하나의 행, 값마다 하나의 셀**입니다.
- `pivot_longer()`는 넓은 표(Wide)를 긴 표(Long)로 변환하고, `pivot_wider()`는 긴 표를 넓은 표로 되돌립니다.
- 복합 문자열 열은 `separate_wider_delim()`, `separate_wider_position()`으로 나누고, 여러 행으로 펼칠 때는 `separate_longer_delim()`, 합칠 때는 `unite()`를 사용합니다.
- 결측치는 `complete()`로 암묵적 누락을 드러내고, `fill()`로 병합 셀 빈칸을 채우며, `replace_na()`·`drop_na()`로 정리합니다.
- `nest()`/`unnest()`를 활용하면 그룹별 데이터를 리스트 열로 묶어 구조적으로 관리할 수 있습니다.

## 연습문제

1. 다음 Wide 형식의 시험 점수 데이터를 `student`, `subject`, `score` 세 열로 구성된 Tidy Data로 변환하세요.
   ```r
   scores_wide <- tibble(
     student = c("김민수", "이지연", "박현우"),
     kor     = c(90, 85, 78),
     eng     = c(88, 92, 81),
     math    = c(95, 79, 86)
   )
   ```
2. 연습문제 1에서 만든 Long 데이터를 다시 `pivot_wider()`로 되돌리되, `student`가 행이고 `subject`가 열이 되도록 작성하세요.
3. `date_text = c("2026/01/15", "2026/02/28")` 열이 담긴 티블에서 `separate_wider_delim()`을 사용해 `year`, `month`, `day` 세 열로 분리하세요.
4. Excel 병합 셀 때문에 생긴 `dept = c("개발팀", NA, NA, "영업팀", NA)` 열을 아래 방향으로 채우는 코드를 작성하고, `fill()`의 `.direction` 인자에는 어떤 값들을 쓸 수 있는지 정리하세요.
5. `orders` 데이터에서 `tags = c("전자,할인", "가전", "전자,인기,할인")` 열이 있을 때, 각 태그가 몇 번씩 등장했는지 세는 파이프라인을 `separate_longer_delim()`과 `count()`를 결합해 작성하세요.

---

📖 [◀ 이전: 11장. dplyr로 데이터 변환하기](ch11-dplyr데이터변환.md) | [목차](00-목차.md) | [다음: 13장. stringr, forcats와 실전 전처리 ▶](ch13-stringr과forcats.md)
