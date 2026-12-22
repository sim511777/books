# 11장. dplyr로 데이터 변환하기

📖 [◀ 이전: 10장. 파일 입출력과 데이터 가져오기(readr)](ch10-파일입출력과readr.md) | [목차](00-목차.md) | [다음: 12장. tidyr로 깔끔한 데이터(Tidy Data) 만들기 ▶](ch12-tidyr깔끔한데이터.md)

---

데이터를 불러왔다면 이제 가장 많은 시간을 쏟게 되는 **데이터 변환(data transformation)** 단계로 넘어갑니다. 원하는 행만 걸러내고, 필요한 열을 선택하고, 파생 변수를 만들고, 그룹별 통계를 구하며, 여러 테이블을 하나로 결합하는 작업이 모두 여기 해당합니다.

**`dplyr`** 은 이러한 작업을 일관된 "데이터 조작의 문법(grammar of data manipulation)"으로 표현할 수 있게 해 주는 `tidyverse`의 핵심 패키지입니다. 이 장에서는 현대적인 `dplyr 1.1+` 문법(`.by`, `join_by()`, `across()`)을 중심으로 데이터 변환 파이프라인을 작성하는 방법을 익힙니다.

---

## 1. dplyr의 핵심 동사와 설계 철학

`dplyr`의 모든 핵심 함수는 다음과 같은 공통 규칙을 따릅니다.

1. 첫 번째 인자는 항상 **데이터프레임(또는 티블)** 입니다.
2. 이후 인자는 따옴표 없이 열 이름을 직접 지정합니다.
3. 결과는 항상 **새로운 데이터프레임(티블)** 을 반환하며 원본은 바꾸지 않습니다.

덕분에 9장에서 배운 파이프 연산자 `|>`와 결합하면 SQL 쿼리보다도 읽기 쉬운 분석 흐름을 만들 수 있습니다.

| 동사 | 역할 | 대상 |
|------|------|------|
| `filter()` | 조건을 만족하는 행만 선택 | 행 |
| `arrange()` | 지정한 열 기준으로 행 정렬 | 행 |
| `slice()` | 위치나 순위 기준으로 행 선택 | 행 |
| `select()` | 원하는 열만 선택·제외·이름 변경 | 열 |
| `mutate()` | 기존 열을 이용해 새 열 생성·수정 | 열 |
| `relocate()` | 열의 순서 재배치 | 열 |
| `summarize()` | 데이터를 요약 통계로 축약 | 그룹 |
| `left_join()` 등 | 키 열 기준으로 테이블 결합 | 테이블 |

이 장의 예제에서는 다음 가상의 주문 데이터를 사용합니다.

```r
library(dplyr)

orders <- tibble(
  order_id = 101:108,
  customer = c("김민수", "이지연", "박현우", "김민수", "최서연", "이지연", "박현우", "김민수"),
  region   = c("서울", "부산", "서울", "서울", "대구", "부산", "서울", NA),
  category = c("노트북", "모니터", "키보드", "마우스", "노트북", "키보드", "모니터", "마우스"),
  price    = c(1500000, 350000, 120000, 45000, 1800000, 95000, 420000, 60000),
  qty      = c(1, 2, 1, 3, 1, 2, 1, 1)
)
```

---

## 2. 행 조작: `filter()`, `arrange()`, `slice()`

### 조건 필터링: `filter()`

쉼표(`,`)로 나열한 조건은 AND(`&`)로 결합되며, OR는 `|`를 사용합니다. 여러 값 중 하나에 속하는지 검사할 때는 `%in%` 연산자가 훨씬 깔끔합니다.

```r
# 서울 지역이면서 가격이 10만 원 이상인 주문
orders |>
  filter(region == "서울", price >= 100000)

# 여러 값 포함 여부 (%in%)
orders |>
  filter(category %in% c("노트북", "모니터"))

# 범위 필터링 (between) 및 결측치 필터링
orders |>
  filter(between(price, 50000, 500000), !is.na(region))
```

> **참고**: `region == NA`라고 쓰면 항상 `NA`를 반환하므로 결측치를 필터링할 때는 반드시 `is.na(region)` 또는 `!is.na(region)`을 사용해야 합니다.

### 정렬: `arrange()`

기본값은 오름차순이며 내림차순 정렬에는 `desc()`를 감쌉니다. `NA`는 오름차순·내림차순 모두 항상 맨 마지막에 배치됩니다.

```r
orders |>
  arrange(region, desc(price))
```

### 위치·순위 기반 추출: `slice_*()`

```r
# 가격이 가장 높은 상위 3건
orders |>
  slice_max(order_by = price, n = 3)

# 무작위 2건 추출
orders |>
  slice_sample(n = 2)
```

---

## 3. 열 조작: `select()`, `rename()`, `mutate()`, `relocate()`

### 열 선택과 도우미 함수: `select()`

`select()`는 열 이름뿐만 아니라 이름 패턴이나 데이터 타입으로 열을 고르는 헬퍼(tidyselect) 함수를 지원합니다.

```r
# 특정 열 선택 및 제외(-)
orders |>
  select(order_id, customer, price)

orders |>
  select(-qty)

# 범위 선택과 도우미 함수
orders |>
  select(order_id:region, where(is.numeric))

# 열 이름 바꾸기 (새이름 = 기존이름)
orders |>
  rename(unit_price = price, quantity = qty)

# 열 위치 이동
orders |>
  relocate(region, .after = order_id)
```

자주 쓰이는 tidyselect 헬퍼: `starts_with("...")`, `ends_with("...")`, `contains("...")`, `matches("정규식")`, `where(is.numeric)`.

### 파생 변수 생성: `mutate()`

`mutate()`에서는 앞에서 방금 만든 열을 같은 호출 안에서 곧바로 참조할 수 있습니다.

```r
orders_enriched <- orders |>
  mutate(
    amount = price * qty,
    vat    = amount * 0.1,
    total  = amount + vat,
    grade  = case_when(
      amount >= 1000000 ~ "대형",
      amount >= 300000  ~ "중형",
      .default = "소형"
    ),
    is_seoul = if_else(region == "서울", "수도권", "비수도권", missing = "미분류")
  )

orders_enriched |>
  select(order_id, region, amount, grade, is_seoul)
```

`if_else()`는 Base R의 `ifelse()`와 달리 타입을 엄격히 검사하고, `missing` 인자로 `NA`를 별도 처리할 수 있어 안전합니다. 다중 조건 분기에는 `case_when()`이 가독성 면에서 훨씬 뛰어납니다.

---

## 4. 그룹화와 요약: `group_by()`, `summarize()`, `.by`

분석의 핵심은 개별 행을 그룹 단위로 묶어 집계하는 것입니다.

### `group_by()` + `summarize()`

```r
orders |>
  mutate(amount = price * qty) |>
  group_by(region) |>
  summarize(
    order_cnt   = n(),
    unique_cust = n_distinct(customer),
    total_sales = sum(amount),
    avg_sales   = mean(amount),
    .groups     = "drop"
  )
```

`.groups = "drop"`을 지정하면 요약 후 남아 있는 그룹 속성을 깔끔하게 해제해 이후 연산에서 의도치 않은 그룹별 계산이 일어나는 실수를 막을 수 있습니다.

### 일회성 그룹화: `.by` 인자 (`dplyr 1.1+`)

단 한 번의 `summarize()`나 `mutate()`만 그룹별로 수행하고 싶다면 `group_by()`/`ungroup()`을 따로 부르는 대신 **`.by` 인자**를 쓰는 것이 훨씬 간결합니다.

```r
orders |>
  mutate(amount = price * qty) |>
  summarize(
    order_cnt   = n(),
    total_sales = sum(amount),
    .by = c(region, category)
  ) |>
  arrange(desc(total_sales))
```

`.by`로 수행한 그룹화는 해당 함수 호출이 끝나면 자동으로 해제됩니다.

### 빠른 빈도수 집계: `count()`

```r
orders |>
  count(region, sort = TRUE)
```

`count()`는 내부적으로 그룹화 + `n()` + (선택적) 정렬을 한 번에 처리해 주는 단축 함수입니다.

---

## 5. 여러 열 동시 변환: `across()`

수십 개의 열에 똑같은 함수를 반복 적용해야 할 때는 `across()`를 사용합니다.

```r
# 모든 숫자형 열의 평균과 중앙값을 한 번에 계산
orders |>
  summarize(
    across(
      .cols = c(price, qty),
      .fns  = list(mean = mean, max = max),
      .names = "{.col}_{.fn}"
    )
  )
# # A tibble: 1 × 4
#   price_mean price_max qty_mean qty_max
#        <dbl>     <dbl>    <dbl>   <dbl>
# 1     548750   1800000      1.5       3
```

`mutate()` 안에서 `across()`를 쓰면 여러 열을 일괄 반올림하거나 문자형으로 변환하는 작업도 한 줄로 끝낼 수 있습니다.

```r
orders |>
  mutate(
    across(where(is.character), \(x) tidyr::replace_na(x, "미지정"))
  )
```

---

## 6. 관계형 데이터 결합: Join과 Bind

실전 데이터는 주문 테이블, 고객 테이블, 상품 테이블처럼 여러 개로 나뉘어 있습니다. 공통 키(key) 열로 테이블을 합칠 때는 조인(join) 함수를 사용합니다.

| 함수 | 유지하는 행 | 설명 |
|------|-------------|------|
| `left_join(x, y)` | `x`의 모든 행 | 가장 많이 쓰이는 기본 조인 (`y`에 없으면 `NA`) |
| `inner_join(x, y)` | `x`와 `y` 모두에 있는 행 | 교집합만 유지 |
| `full_join(x, y)` | `x` 또는 `y`에 있는 모든 행 | 합집합 유지 |
| `semi_join(x, y)` | `y`에 존재하는 `x`의 행만 | 필터링용 (`y`의 열은 붙이지 않음) |
| `anti_join(x, y)` | `y`에 없는 `x`의 행만 | 누락 데이터·이탈 고객 탐지 |

```r
customers <- tibble(
  customer_name = c("김민수", "이지연", "박현우", "정우성"),
  tier          = c("VIP", "GOLD", "SILVER", "VIP")
)

# 열 이름이 서로 다를 때는 join_by() 사용 (dplyr 1.1+)
orders |>
  left_join(customers, by = join_by(customer == customer_name))

# 아직 주문 이력이 없는 고객 찾기
customers |>
  anti_join(orders, by = join_by(customer_name == customer))
# # A tibble: 1 × 2
#   customer_name tier
#   <chr>         <chr>
# 1 정우성        VIP
```

### 단순 이어 붙이기: `bind_rows()` / `bind_cols()`

키 매칭 없이 같은 구조의 여러 데이터프레임을 위아래로 쌓을 때는 `bind_rows()`를 사용합니다. 열 이름이 일치하는 것끼리 자동으로 정렬하며, 한쪽에만 있는 열은 `NA`로 채워 줍니다.

---

## 7. 실전 예제: 주문 데이터 분석 파이프라인

지금까지 배운 동사들을 모두 조합해 "VIP/GOLD 고객의 지역별 주문 실적"을 한 번에 계산하는 파이프라인을 작성해 봅니다.

```r
orders |>
  mutate(amount = price * qty) |>
  filter(!is.na(region)) |>
  left_join(customers, by = join_by(customer == customer_name)) |>
  filter(tier %in% c("VIP", "GOLD")) |>
  summarize(
    order_cnt   = n(),
    total_sales = sum(amount),
    avg_order   = round(mean(amount)),
    .by = c(tier, region)
  ) |>
  arrange(tier, desc(total_sales))
# # A tibble: 2 × 5
#   tier  region order_cnt total_sales avg_order
#   <chr> <chr>      <int>       <dbl>     <dbl>
# 1 GOLD  부산           2      890000    445000
# 2 VIP   서울           2     1635000    817500
```

중간 변수를 어지럽게 만들지 않고도 데이터 흐름이 위에서 아래로 자연스럽게 읽힙니다.

---

## 요약

- `dplyr`의 핵심 동사는 항상 데이터프레임을 첫 번째 인자로 받고 새 데이터프레임을 반환하므로 `|>` 파이프와 완벽히 어울립니다.
- 행 조작은 `filter()`, `arrange()`, `slice_max()`를, 열 조작은 `select()`, `rename()`, `mutate()`, `relocate()`를 사용합니다.
- `case_when()`과 `if_else()`는 타입 안전하고 읽기 쉬운 조건 분기 열을 만들어 줍니다.
- 그룹 집계는 `group_by()` + `summarize(..., .groups = "drop")` 또는 일회성 `.by` 인자를 사용하며, 여러 열의 동시 변환에는 `across()`를 활용합니다.
- 테이블 결합은 `left_join()`, `anti_join()`과 `join_by()`를 통해 안전하고 명시적으로 수행합니다.

## 연습문제

1. `orders` 데이터에서 `region`이 `"서울"`이거나 `"부산"`이고, `qty`가 2 이상인 주문만 추출해 `price` 내림차순으로 정렬하는 파이프라인을 작성하세요.
2. `mutate()`와 `case_when()`을 사용해 `orders`에 `price`가 100만 원 이상이면 `"고가"`, 20만 원 이상이면 `"중가"`, 그 외에는 `"저가"`로 분류하는 `price_band` 열을 추가하세요.
3. `.by` 인자를 사용해 `category`별 주문 건수(`n()`), 총 판매 수량(`sum(qty)`), 평균 단가(`mean(price)`)를 구하고 총 판매 수량 기준 내림차순으로 정렬하세요.
4. `across()`를 이용해 `orders`의 `price`와 `qty` 열에 대해 최솟값(`min`), 중앙값(`median`), 최댓값(`max`)을 한 번에 계산하는 코드를 작성하세요.
5. `orders`에는 있지만 `customers` 테이블에는 등록되지 않은 고객을 찾으려면 어떤 조인 함수를 써야 할지 코드로 작성하고, `left_join()`과 `inner_join()`의 차이를 설명하세요.

---

📖 [◀ 이전: 10장. 파일 입출력과 데이터 가져오기(readr)](ch10-파일입출력과readr.md) | [목차](00-목차.md) | [다음: 12장. tidyr로 깔끔한 데이터(Tidy Data) 만들기 ▶](ch12-tidyr깔끔한데이터.md)
