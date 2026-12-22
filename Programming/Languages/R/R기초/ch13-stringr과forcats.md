# 13장. stringr, forcats와 실전 전처리

📖 [◀ 이전: 12장. tidyr로 깔끔한 데이터(Tidy Data) 만들기](ch12-tidyr깔끔한데이터.md) | [목차](00-목차.md) | [다음: 14장. ggplot2로 데이터 시각화하기 ▶](ch14-ggplot2시각화.md)

---

실무에서 마주치는 원본 데이터는 교과서처럼 깔끔한 숫자 열만으로 구성되어 있지 않습니다. 앞뒤에 불필요한 공백이 붙은 고객 이름, 하이픈과 괄호가 제각각 섞인 전화번호, 같은 의미인데 표기가 다른 카테고리(`"서울"`, `"서울시"`, `"Seoul"`), 그래프에 그렸더니 가나다순으로 뒤엉켜 버린 만족도 응답까지 온갖 비정형 문제가 숨어 있습니다.

앞 장에서 `dplyr`와 `tidyr`로 행과 열의 구조를 정리했다면, 이번 장에서는 **문자열 데이터**를 다루는 `stringr` 패키지와 **범주형 데이터(factor)**를 다루는 `forcats` 패키지를 익힙니다. 두 패키지는 모두 `tidyverse`의 핵심 구성원으로, 일관된 함수 이름과 파이프(`|>`) 친화적인 인터페이스를 제공하여 실전 전처리 파이프라인을 간결하고 읽기 쉽게 만들어 줍니다.

---

## 13.1 stringr 패키지 기초

R 기본 함수(`grep()`, `gsub()`, `paste()`, `substr()`)로도 문자열을 처리할 수 있지만, 함수마다 인자 순서가 제각각이라 외우기 어렵고 결측값(`NA`)을 일관되게 다루지 못할 때가 있습니다. `stringr` 패키지는 다음 세 가지 원칙으로 이 문제를 해결합니다.

1. **통일된 접두사**: 모든 주요 함수가 `str_`로 시작하므로 IDE 자동완성으로 쉽게 찾을 수 있습니다.
2. **일관된 인자 순서**: 첫 번째 인자는 항상 처리할 문자열 벡터(`string`)이므로 네이티브 파이프(`|>`)와 자연스럽게 연결됩니다.
3. **안전한 `NA` 및 벡터화 처리**: 입력에 `NA`가 있으면 오류를 내거나 `"NA"`라는 글자로 바꾸지 않고 `NA`를 그대로 유지합니다.

```r
library(tidyverse) # stringr, forcats, dplyr 등이 함께 로드됩니다.

# 개별 로드할 수도 있습니다.
# library(stringr)
# library(forcats)
```

### 길이 확인, 결합, 부분 추출

가장 자주 쓰는 기본 문자열 연산 함수들을 살펴보겠습니다.

```r
fruits <- c("사과", "바나나", "블루베리", NA)

# 1. 문자열 길이(글자 수) 확인
str_length(fruits)
# [1]  2  3  4 NA

# 2. 문자열 결합 (str_c)
str_c("과일: ", fruits)
# [1] "과일: 사과"     "과일: 바나나"   "과일: 블루베리" NA

# NA를 특정 문자로 대체하고 싶을 때는 str_replace_na()와 함께 사용합니다.
str_c("과일: ", str_replace_na(fruits, "미상"))
# [1] "과일: 사과"     "과일: 바나나"   "과일: 블루베리" "과일: 미상"

# 벡터 원소들을 하나의 문자열로 합치기 (collapse)
str_c(c("HTML", "CSS", "R"), collapse = ", ")
# [1] "HTML, CSS, R"

# 3. 부분 문자열 추출 (str_sub): 음수 인덱스는 뒤에서부터 셉니다.
codes <- c("KR-2026-001", "US-2025-042", "JP-2026-108")
str_sub(codes, start = 1, end = 2)   # 국가 코드
# [1] "KR" "US" "JP"

str_sub(codes, start = -3, end = -1) # 일련번호
# [1] "001" "042" "108"
```

문자열 사이에 변수나 계산식을 삽입해야 할 때는 `str_c()`보다 `str_glue()`가 훨씬 읽기 좋습니다. 중괄호 `{}` 안에 R 표현식을 바로 적으면 됩니다.

```r
user_name <- "민수"
score <- 92.456
str_glue("{user_name}님의 최종 점수는 {round(score, 1)}점입니다.")
# 민수님의 최종 점수는 92.5점입니다.
```

> **참고**: `str_c()`는 `paste0()`와 비슷하지만 `NA`를 `"NA"` 문자열로 강제 변환하지 않습니다. 보고서 문구나 로그에 `"고객명: NA"`가 찍히는 실수를 막아 주는 중요한 차이입니다.

### 공백 정리와 대소문자 통일

외부 CSV나 설문 데이터를 불러오면 보이지 않는 공백, 탭, 줄바꿈, 대소문자 불일치가 중복 그룹을 만들어 냅니다. 집계하기 전에 먼저 정규화하는 습관을 들이세요.

```r
raw_cities <- c("  Seoul ", "seoul", "  SEOUL\t", "New   York ")

# 양끝 공백 제거: str_trim()
str_trim(raw_cities)
# [1] "Seoul"       "seoul"       "SEOUL"       "New   York"

# 양끝 공백 제거 + 내부 연속 공백을 한 칸으로 축소: str_squish()
clean_cities <- raw_cities |>
  str_squish() |>
  str_to_title()

clean_cities
# [1] "Seoul"    "Seoul"    "Seoul"    "New York"

# 대문자 / 소문자 변환
str_to_upper(clean_cities)
# [1] "SEOUL"    "SEOUL"    "SEOUL"    "NEW YORK"

str_to_lower(clean_cities)
# [1] "seoul"    "seoul"    "seoul"    "new york"
```

`str_trim()`은 양끝만 다듬지만, `str_squish()`는 문자열 중간에 잘못 들어간 이중 공백이나 탭 문자(`\t`), 줄바꿈(`\n`)까지 모두 단일 공백으로 정리해 주므로 실무에서 더 자주 사용합니다.

---

## 13.2 정규표현식과 패턴 매칭

단순히 고정된 단어 하나를 찾는 것을 넘어, "숫자 3자리로 시작하는 코드", "이메일 형식에 맞는 문자열", "하이픈이 있거나 없는 전화번호"처럼 **문자열의 구조적 규칙**을 기술할 때 정규표현식(Regular Expression, Regex)을 사용합니다.

### R에서 정규표현식을 작성할 때의 이스케이프 규칙

R의 일반 문자열에서는 백슬래시(`\`) 자체가 이스케이프 문자입니다. 따라서 정규표현식 엔진에 `\d`(숫자)를 전달하려면 백슬래시를 두 번 써서 `"\\d"`라고 입력해야 합니다. R 4.0 이상에서는 **원시 문자열(Raw String)** `r"(...)"` 문법을 지원하므로 백슬래시를 한 번만 써서 훨씬 직관적으로 표현할 수 있습니다.

```r
# 일반 문자열과 원시 문자열은 동일한 정규표현식 패턴입니다.
pattern_old <- "\\d{2,3}-\\d{3,4}-\\d{4}"
pattern_raw <- r"(\d{2,3}-\d{3,4}-\d{4})"

identical(pattern_old, pattern_raw)
# [1] TRUE
```

| 패턴 | 의미 | 매칭 예시 |
| :--- | :--- | :--- |
| `\d` / `\D` | 숫자 / 숫자가 아닌 문자 | `0`~`9` / `a`, `가`, `-` |
| `\s` / `\S` | 공백 문자 / 공백이 아닌 문자 | 띄어쓰기, 탭, 줄바꿈 |
| `\w` / `\W` | 영문·숫자·밑줄 / 그 외 문자 | `user_1` |
| `.` | 줄바꿈을 제외한 임의의 한 문자 | 모든 문자 1개 |
| `^` / `$` | 문자열의 시작 / 끝 (앵커) | `^KR` (KR로 시작) |
| `[A-Z]` | 대괄호 안의 문자 중 하나 | `A`, `B`, ..., `Z` |
| `[^0-9]` | 대괄호 안의 문자를 제외한 하나 | 숫자가 아닌 문자 |
| `?`, `*`, `+` | 0 또는 1회 / 0회 이상 / 1회 이상 | `a?`, `a*`, `a+` |
| `{n}`, `{n,m}` | 정확히 n회 / n회 이상 m회 이하 | `\d{4}` (연도 4자리) |
| `( ... )` | 그룹화 및 캡처 (`\1`, `\2`로 참조) | `(\d{4})-(\d{2})` |
| `a\|b` | a 또는 b | `서울\|부산` |

### 탐지, 추출, 치환, 분리

`stringr`의 핵심 패턴 함수들은 역할에 따라 이름이 명확히 나뉩니다.

```r
logs <- c(
  "[2026-03-01] INFO: 주문 완료 (ID=ORD-1024, 금액=45,000원)",
  "[2026-03-02] ERROR: 결제 실패 (ID=ORD-1025, 사유=한도초과)",
  "[2026-03-02] WARN: 재고 부족 (SKU=PRD-09, 수량=3)"
)

# 1. 패턴 포함 여부 탐지: str_detect() -> 논리형 벡터 반환
str_detect(logs, "ERROR|WARN")
# [1] FALSE  TRUE  TRUE

# 2. 패턴 개수 세기: str_count()
str_count(logs, r"(\d+)")
# [1] 6 4 5

# 3. 첫 번째 일치 텍스트 추출: str_extract()
str_extract(logs, r"(\d{4}-\d{2}-\d{2})")
# [1] "2026-03-01" "2026-03-02" "2026-03-02"

# 주문 ID만 추출 (일치하지 않으면 NA)
str_extract(logs, r"(ORD-\d+)")
# [1] "ORD-1024" "ORD-1025" NA

# 4. 모든 일치 텍스트 추출: str_extract_all() -> 리스트 반환
str_extract_all(logs[1], r"(\d+)")
# [[1]]
# [1] "2026" "03"   "01"   "1024" "45"   "000"

# 5. 치환 및 삭제: str_replace(), str_replace_all(), str_remove_all()
prices <- c("45,000원", "12,500원", "1,200,000원")
prices |>
  str_remove_all(r"([,원])") |>
  as.numeric()
# [1]   45000   12500 1200000
```

> **주의**: `str_replace()`와 `str_remove()`는 문자열에서 **가장 먼저 발견된 일치 항목 하나만** 바꿉니다. 가격 문자열에서 쉼표가 두 번 들어간 `"1,200,000원"`에 `str_remove(",")`를 쓰면 `"1200,000원"`이 남아 숫자로 변환할 때 `NA`가 됩니다. 모든 항목을 지울 때는 반드시 `_all`이 붙은 함수를 사용하세요.

### 캡처 그룹으로 형식 표준화하기

정규표현식의 강력한 기능 중 하나는 괄호 `()`로 잡아 둔 부분 문자열을 `\1`, `\2`, `\3`으로 다시 조립하는 것입니다. 전화번호 표기를 하나로 통일하거나 날짜 형식을 바꿀 때 매우 유용합니다.

```r
phones <- c("01012345678", "010-9876-5432", "010.5555.6666", "(010) 1111 2222")

phones_clean <- phones |>
  str_remove_all(r"(\D)") |> # 숫자가 아닌 모든 문자 제거
  str_replace(r"(^(\d{3})(\d{4})(\d{4})$)", r"(\1-\2-\3)")

phones_clean
# [1] "010-1234-5678" "010-9876-5432" "010-5555-6666" "010-1111-2222"
```

또한 `str_match()`를 사용하면 전체 일치 문자열과 각 캡처 그룹을 행렬 형태로 추출할 수 있습니다. 문자열 컬럼을 아예 여러 열로 분리하고 싶다면 12장에서 배운 `tidyr::separate_wider_regex()`와 조합하는 것도 좋은 방법입니다.

```r
items <- c("노트북_16GB", "모니터_27인치", "키보드_적축")
str_split(items, "_", simplify = TRUE)
#      [,1]     [,2]    
# [1,] "노트북" "16GB"  
# [2,] "모니터" "27인치"
# [3,] "키보드" "적축"
```

`str_split()`은 기본적으로 길이가 다를 수 있기 때문에 리스트를 반환하지만, 모든 행이 동일한 개수로 나뉜다는 확신이 있을 때 `simplify = TRUE`를 주면 행렬로 깔끔하게 받을 수 있습니다.

---

## 13.3 forcats로 범주형 데이터(Factor) 다루기

문자열 벡터(`character`)로도 지역이나 등급을 저장할 수 있지만, R에서 **정해진 범주 집합과 순서**를 표현할 때는 `factor` 자료형을 사용합니다. 예를 들어 설문 만족도 `"매우 불만족" ~ "매우 만족"`이나 요일 `"월" ~ "일"`은 알파벳순이나 가나다순으로 정렬하면 의미가 깨집니다. `factor`는 내부적으로 정수 코드와 `levels`(수준) 속성을 함께 저장하므로 다음 상황에서 핵심 역할을 합니다.

- `ggplot2`에서 막대그래프, 범례, 패싯의 **표시 순서**를 논리적으로 고정할 때
- `lm()`, `glm()` 같은 통계 모델에서 **기준 범주(reference level)**를 지정할 때
- 실제 데이터에 관측되지 않은 범주(예: 응답자 0명인 등급)를 집계 결과에 유지하고 싶을 때

`forcats` 패키지의 모든 주요 함수는 `fct_` 접두사로 시작합니다.

### 수준(Level) 순서 바꾸기

```r
survey <- tibble(
  satisfaction = factor(
    c("보통", "매우 만족", "불만족", "만족", "만족", "매우 불만족", "만족"),
    levels = c("매우 불만족", "불만족", "보통", "만족", "매우 만족")
  ),
  score = c(55, 95, 40, 82, 78, 20, 88)
)

# levels 확인
levels(survey$satisfaction)
# [1] "매우 불만족" "불만족"      "보통"        "만족"        "매우 만족"

# 1. 수동 순서 지정 및 특정 수준을 앞으로 이동: fct_relevel()
# 지정한 수준을 맨 앞으로 옮기고 나머지는 기존 순서를 유지합니다.
survey$satisfaction |>
  fct_relevel("보통") |>
  levels()
# [1] "보통"        "매우 불만족" "불만족"      "만족"        "매우 만족"

# 2. 빈도순 정렬: fct_infreq() (가장 많이 나온 범주가 앞으로)
survey$satisfaction |>
  fct_infreq() |>
  levels()
# [1] "만족"        "매우 불만족" "불만족"      "보통"        "매우 만족"

# 3. 순서 뒤집기: fct_rev() (가로 막대그래프에서 큰 값을 위로 올릴 때 유용)
survey$satisfaction |>
  fct_infreq() |>
  fct_rev() |>
  levels()
# [1] "매우 만족"   "보통"        "불만족"      "매우 불만족" "만족"
```

실무에서 가장 많이 쓰이는 함수는 **다른 연속형 변수의 통계량(평균, 중앙값, 합계 등) 기준으로 범주 순서를 정렬**하는 `fct_reorder()`입니다.

```r
sales_region <- tibble(
  region = c("서울", "경기", "부산", "대구", "제주", "서울", "부산", "경기"),
  revenue = c(120, 95, 60, 45, 30, 140, 80, 110)
)

sales_region |>
  mutate(region = fct_reorder(region, revenue, .fun = mean, .desc = TRUE)) |>
  count(region, wt = revenue, name = "total_revenue")
# # A tibble: 5 × 2
#   region total_revenue
#   <fct>          <dbl>
# 1 서울             260
# 2 경기             205
# 3 부산             140
# 4 대구              45
# 5 제주              30
```

이처럼 `mutate()` 안에서 `fct_reorder()`를 적용한 뒤 `ggplot()`에 넘기면, 막대나 점의 순서가 크기순으로 자동 정렬되어 한눈에 읽히는 그래프가 만들어집니다.

### 수준 이름 변경, 통합, 소수 범주 묶기

범주가 너무 많거나 유사한 표기를 하나로 합쳐야 할 때는 `fct_recode()`, `fct_collapse()`, `fct_lump_*()` 계열 함수를 사용합니다.

```r
channels <- factor(c(
  "네이버", "NAVER", "구글", "인스타그램", "인스타",
  "유튜브", "구글", "네이버", "블로그", "카카오", "네이버", "지인추천"
))

# 1. 개별 수준 이름 바꾸기: fct_recode("새이름" = "옛이름")
channels_1 <- fct_recode(
  channels,
  "네이버" = "NAVER",
  "인스타그램" = "인스타"
)
levels(channels_1)
# [1] "구글"       "네이버"     "블로그"     "유튜브"     "인스타그램" "지인추천"   "카카오"

# 2. 여러 수준을 하나의 그룹으로 통합: fct_collapse()
channels_2 <- fct_collapse(
  channels_1,
  "검색엔진" = c("네이버", "구글"),
  "SNS"      = c("인스타그램", "유튜브", "블로그")
)
table(channels_2)
# channels_2
# 검색엔진      SNS 지인추천   카카오 
#        6        4        1        1

# 3. 상위 N개 범주만 남기고 나머지는 "기타"로 묶기: fct_lump_n()
channels_1 |>
  fct_lump_n(n = 2, other_level = "기타") |>
  table()
# 네이버   구글   기타 
#      4      2      6
```

`fct_lump_n()` 외에도 비중(%) 기준인 `fct_lump_prop(prop = 0.05)`, 최소 빈도 기준인 `fct_lump_min(min = 10)`이 있어 보고서나 대시보드에서 자잘한 범주를 `"기타"`로 정리할 때 매우 편리합니다.

### 결측 수준(`NA`)을 명시적 범주로 다루기

`factor` 벡터 안에 `NA`가 포함되어 있으면 `table()`이나 일부 그래프에서 누락되거나 범례에 회색으로 따로 표시됩니다. 분석에서 무응답이나 미상을 하나의 독립 범주로 다루고 싶다면 `fct_na_value_to_level()`을 사용합니다.

```r
responses <- factor(c("찬성", "반대", NA, "찬성", NA))

responses |>
  fct_na_value_to_level(level = "무응답") |>
  table()
# 찬성   반대 무응답 
#    2      1      2
```

> **참고**: `forcats` 1.0.0 이상에서는 과거의 `fct_explicit_na()`가 `fct_na_value_to_level()`로 대체되었습니다. 새 코드를 작성할 때는 `fct_na_value_to_level()`을 사용하는 것이 권장됩니다.

---

## 13.4 실전 데이터 전처리 파이프라인

이제 지금까지 배운 `dplyr`, `stringr`, `forcats`를 모두 결합해 현실적인 지저분한 주문 데이터를 분석 가능한 형태로 정제해 보겠습니다. 다음 티블에는 공백, 대소문자 혼재, 문자와 숫자가 섞인 금액, 비표준 전화번호, 결측 카테고리, 유사 카테고리 표기가 모두 들어 있습니다.

```r
raw_orders <- tibble(
  order_id = c("ORD-001", "ord-002 ", "ORD-003", "ORD-004", "ORD-005", "ORD-006"),
  customer = c("  김민수", "이영희\t", "박지훈", "최수진  ", "정우성", "한지민"),
  phone    = c("01012345678", "010-2345-6789", "010.3456.7890", NA, "010 4567 8901", "010-5678-9012"),
  channel  = c("NAVER", "네이버", "  인스타 ", "인스타그램", "쿠팡", NA),
  amount   = c("45,000원", "120,000원", "32,500 원", "89,000원", "15,000원", "64,000원"),
  product  = c("[특가] 무선마우스", "기계식 키보드", "[품절임박] USB 허브", "[특가] 노트북 거치대", "마우스패드", "웹캠 HD")
)

clean_orders <- raw_orders |>
  mutate(
    # 1. 주문 ID·고객명 정리
    order_id = order_id |> str_squish() |> str_to_upper(),
    customer = str_squish(customer),

    # 2. 전화번호 표준화 (결측값 NA는 안전하게 유지)
    phone = phone |>
      str_remove_all(r"(\D)") |>
      str_replace(r"(^(\d{3})(\d{4})(\d{4})$)", r"(\1-\2-\3)"),

    # 3. 금액을 숫자형으로 변환
    amount = amount |>
      str_remove_all(r"([,원\s])") |>
      as.numeric(),

    # 4. 상품명에서 [태그] 분리 후 깔끔한 상품명 생성
    is_special = str_detect(product, r"(^\[특가\])"),
    product_name = product |>
      str_remove(r"(^\[.*?\]\s*)") |>
      str_squish(),

    # 5. 채널 표기 통일 + 결측 범주 처리 + factor 변환
    channel = channel |>
      str_squish() |>
      str_to_upper() |>
      as_factor() |>
      fct_collapse(
        "네이버"     = c("NAVER", "네이버"),
        "인스타그램" = c("인스타", "인스타그램"),
        "쿠팡"       = "쿠팡"
      ) |>
      fct_na_value_to_level(level = "알 수 없음")
  ) |>
  select(order_id, customer, phone, channel, product_name, is_special, amount)

clean_orders
```

이제 정제된 데이터에서 채널별 매출 합계를 구하고, 매출이 큰 순서대로 범주 수준을 정렬하여 마무리합니다.

```r
channel_summary <- clean_orders |>
  group_by(channel) |>
  summarise(
    orders = n(),
    total_amount = sum(amount, na.rm = TRUE),
    avg_amount = mean(amount, na.rm = TRUE),
    .groups = "drop"
  ) |>
  mutate(channel = fct_reorder(channel, total_amount, .desc = TRUE)) |>
  arrange(channel)

channel_summary
# # A tibble: 4 × 4
#   channel    orders total_amount avg_amount
#   <fct>       <int>        <dbl>      <dbl>
# 1 네이버          2       165000      82500
# 2 인스타그램      2       121500      60750
# 3 알 수 없음      1        64000      64000
# 4 쿠팡            1        15000      15000
```

이처럼 전처리 단계에서 `stringr`로 문자열을 정밀하게 다듬고 `forcats`로 범주의 의미와 순서를 확정해 두면, 다음 장에서 배울 `ggplot2` 시각화나 이후의 통계 모델링 코드가 놀라울 정도로 단순해집니다.

> **참고**: `str_remove(r"(^\[.*?\]\s*)")`에서 `.*?`는 **게으른(lazy) 수량자**입니다. 만약 탐욕적(greedy) 수량자인 `.*`를 쓰면 문자열 안에 대괄호가 두 번 나올 때 첫 `[`부터 마지막 `]`까지 통째로 지워 버리는 버그가 발생합니다.

---

## 요약

- **`stringr`**는 `str_` 접두사, 첫 번째 인자 `string`, `NA` 보존 원칙을 통해 일관되고 파이프 친화적인 문자열 처리를 제공합니다.
- 공백과 대소문자 불일치는 `str_squish()`, `str_to_lower()`, `str_to_upper()`, `str_to_title()`로 집계 전에 미리 통일하는 것이 좋습니다.
- **정규표현식**은 R 4.0+의 원시 문자열(`r"(...)"`)과 함께 작성하면 백슬래시 이스케이프 실수를 줄일 수 있으며, `str_detect()`, `str_extract()`, `str_replace_all()`, `str_remove_all()`, `str_split()`이 핵심입니다.
- **`forcats`**는 `fct_` 함수군으로 범주형 변수(`factor`)의 수준 순서를 논리적으로 정렬(`fct_relevel`, `fct_infreq`, `fct_reorder`)하고, 통합·축소(`fct_recode`, `fct_collapse`, `fct_lump_n`) 및 결측 범주화(`fct_na_value_to_level`)를 수행합니다.
- 실전 전처리 파이프라인에서는 `dplyr::mutate()` 안에서 `stringr`로 텍스트를 정규화한 뒤 `forcats`로 범주를 정돈하면, 후속 시각화와 분석이 훨씬 안정적으로 이어집니다.

---

## 연습문제

1. 다음 벡터에서 양끝 공백과 내부 연속 공백을 제거하고, 모든 단어를 첫 글자만 대문자로 바꾼 뒤, `"@"` 뒤에 오는 도메인 이름만 추출하는 파이프라인을 작성해 보세요.
   ```r
   emails <- c("  User1@GMAIL.COM ", "admin@  company.co.kr", "  info@naver.com\t")
   ```
   *(힌트: `str_remove_all(r"(\s)")`와 `str_extract()`를 조합해 보세요.)*

2. 아래 문자열 벡터에서 **연도(`YYYY`), 월(`MM`), 일(`DD`)**의 구분자가 `/`, `.`, `-`로 제각각 섞여 있습니다. 정규표현식 캡처 그룹을 사용해 모든 날짜를 `"YYYY-MM-DD"` 형식으로 표준화해 보세요.
   ```r
   dates <- c("2026/03/05", "2026.11.20", "2026-01-09")
   ```

3. `forcats::gss_cat` 내장 데이터셋의 `marital` 컬럼에서 응답자 수가 가장 많은 상위 3개 범주만 남기고 나머지는 `"기타"`로 묶은 뒤, 빈도가 높은 순서대로 정렬된 빈도표를 출력해 보세요.

4. `stringr`의 `str_replace()`와 `str_replace_all()`의 차이를 설명하고, `"1,000,000원"`이라는 문자열을 숫자 `1000000`으로 변환할 때 `str_replace()`를 사용하면 어떤 문제가 생기는지 코드로 확인해 보세요.

5. 다음 데이터셋에서 `grade` 열을 `"D" < "C" < "B" < "A"`의 올바른 순서가 있는 `factor`로 변환하고, `NA`는 `"미응시"` 수준으로 바꾼 뒤 등급별 평균 점수를 계산해 보세요.
   ```r
   scores <- tibble(
     grade = c("A", "C", "B", NA, "A", "D", "B", NA),
     score = c(95, 72, 84, 0, 91, 58, 86, 0)
   )
   ```

---

📖 [◀ 이전: 12장. tidyr로 깔끔한 데이터(Tidy Data) 만들기](ch12-tidyr깔끔한데이터.md) | [목차](00-목차.md) | [다음: 14장. ggplot2로 데이터 시각화하기 ▶](ch14-ggplot2시각화.md)
