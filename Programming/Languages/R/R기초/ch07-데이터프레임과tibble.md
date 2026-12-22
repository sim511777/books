# 7장. 데이터 프레임과 tibble

📖 [◀ 이전: 6장. 팩터(factor)와 날짜·시간](ch06-팩터와날짜시간.md) | [목차](00-목차.md) | [다음: 8장. 조건문, 반복문과 apply 계열 함수 ▶](ch08-조건문반복문과apply.md)

---

지금까지 원자 벡터, 행렬, 배열, 리스트, 팩터, 날짜·시간을 배웠습니다. 이제 R 데이터 분석의 진정한 주인공인 **데이터 프레임(data frame)**과 이를 현대적으로 개선한 **tibble**을 만날 차례입니다.

데이터 프레임은 엑셀 시트나 SQL 테이블처럼 행(관측치)과 열(변수)로 구성된 2차원 표입니다. 하지만 행렬과 달리 **각 열이 서로 다른 자료형**을 가질 수 있습니다. 내부적으로는 "길이가 모두 같은 벡터들을 원소로 담은 리스트"로 구현되어 있기 때문에, 4장의 벡터 연산 지식과 5장의 리스트 인덱싱 지식이 그대로 적용됩니다.

## 7.1 데이터 프레임 생성과 구조 탐색

`data.frame()` 함수에 열 이름과 벡터를 넘겨 데이터 프레임을 생성합니다.

```r
employees <- data.frame(
  id     = 101:105,
  name   = c("김민수", "이지연", "박준호", "최서윤", "정다은"),
  dept   = factor(c("개발", "마케팅", "개발", "인사", "마케팅")),
  salary = c(5200, 4800, 6100, 4500, 5000),
  remote = c(TRUE, FALSE, TRUE, FALSE, TRUE)
)
employees
```

실행 결과:

```text
   id   name   dept salary remote
1 101 김민수   개발   5200   TRUE
2 102 이지연 마케팅   4800  FALSE
3 103 박준호   개발   6100   TRUE
4 104 최서윤   인사   4500  FALSE
5 105 정다은 마케팅   5000   TRUE
```

> **참고**: R 4.0.0부터 `data.frame()`의 `stringsAsFactors` 기본값은 `FALSE`입니다. 따라서 `name` 열은 문자열(`chr`)로 유지되고, 명시적으로 `factor()`로 감싼 `dept` 열만 팩터(`Factor`)가 됩니다.

### 데이터 프레임 내부 구조와 요약 함수

데이터를 처음 받아 들면 가장 먼저 크기, 열 이름, 자료형, 결측치, 기초 통계량을 점검합니다.

```r
dim(employees)      # 행과 열 개수
nrow(employees)     # 행 개수 (관측치 수)
ncol(employees)     # 열 개수 (변수 수)
names(employees)    # 열 이름
str(employees)      # 각 열의 자료형과 미리보기
summary(employees)  # 열별 기초 통계량 요약
```

실행 결과:

```text
[1] 5 5
[1] 5
[1] 5
[1] "id"     "name"   "dept"   "salary" "remote"
'data.frame':	5 obs. of  5 variables:
 $ id    : int  101 102 103 104 105
 $ name  : chr  "김민수" "이지연" "박준호" "최서윤" ...
 $ dept  : Factor w/ 3 levels "개발","마케팅",..: 1 2 1 3 2
 $ salary: num  5200 4800 6100 4500 5000
 $ remote: logi  TRUE FALSE TRUE FALSE ...
       id          name               dept       salary       remote
 Min.   :101   Length:5           개발  :2   Min.   :4500   Mode :logical
 1st Qu.:102   Class :character   마케팅:2   1st Qu.:4800   FALSE:2
 Median :103   Mode  :character   인사  :1   Median :5000   TRUE :3
 Mean   :103                                 Mean   :5120
 3rd Qu.:104                                 3rd Qu.:5200
 Max.   :105                                 Max.   :6100
```

행이 수천~수만 건인 큰 데이터는 콘솔에 전체를 출력하는 대신 `head(df, 10)`(앞 10행), `tail(df, 5)`(뒤 5행)로 일부만 확인합니다. RStudio나 Positron에서는 `View(employees)`로 스프레드시트 형태의 뷰어를 열 수 있습니다.

## 7.2 행·열 선택, 필터링과 수정

데이터 프레임은 리스트이자 2차원 표이므로 **리스트 스타일 인덱싱**과 **행렬 스타일 인덱싱**을 모두 지원합니다.

### 열 선택: `$`, `[[ ]]`, `[ , ]`

```r
# 벡터로 추출
employees$salary
employees[["salary"]]
employees[, "salary"]

# 단일 열이어도 데이터 프레임 구조 유지
employees["salary"]
employees[, "salary", drop = FALSE]
```

실행 결과:

```text
[1] 5200 4800 6100 4500 5000
[1] 5200 4800 6100 4500 5000
[1] 5200 4800 6100 4500 5000
  salary
1   5200
2   4800
3   6100
4   4500
5   5000
  salary
1   5200
2   4800
3   6100
4   4500
5   5000
```

5장에서 본 `drop = TRUE` 함정은 `data.frame`에서도 똑같이 발생합니다. `employees[, "salary"]`는 벡터가 되지만, `employees[, c("name", "salary")]`는 데이터 프레임이 됩니다.

### 조건으로 행 필터링하기

논리 벡터를 행 자리에 넣으면 `TRUE`인 행만 남습니다. 이때 조건식 뒤에 쉼표(`,`)를 빠뜨리면 열을 선택하려고 시도해 오류가 나므로 주의해야 합니다.

```r
# 개발팀이면서 연봉이 5500 이상인 직원
employees[employees$dept == "개발" & employees$salary >= 5500, ]

# 원격 근무 직원의 이름과 부서만 선택
employees[employees$remote, c("name", "dept")]

# subset() 함수 사용 (대화형 탐색에 편리)
subset(employees, dept == "마케팅" & salary >= 4900, select = c(name, salary))
```

실행 결과:

```text
   id   name dept salary remote
3 103 박준호 개발   6100   TRUE
    name   dept
1 김민수   개발
3 박준호   개발
5 정다은 마케팅
    name salary
5 정다은   5000
```

### 열 추가, 수정, 삭제

```r
# 새 열 추가 (벡터화 연산)
employees$bonus <- employees$salary * 0.1
employees$high_earner <- employees$salary >= 5000

# 기존 값 수정
employees$salary[employees$name == "최서윤"] <- 4700

# 열 삭제 (NULL 대입)
employees$bonus <- NULL
employees
```

실행 결과:

```text
   id   name   dept salary remote high_earner
1 101 김민수   개발   5200   TRUE        TRUE
2 102 이지연 마케팅   4800  FALSE       FALSE
3 103 박준호   개발   6100   TRUE        TRUE
4 104 최서윤   인사   4700  FALSE       FALSE
5 105 정다은 마케팅   5000   TRUE        TRUE
```

## 7.3 정렬과 결합

### 행 정렬: `order()`

`sort()`는 단일 벡터의 값을 정렬해 반환하지만, 데이터 프레임의 행 전체를 특정 열 기준으로 정렬할 때는 정렬된 **인덱스 순서**를 돌려주는 `order()`를 사용합니다.

```r
# 연봉 내림차순 정렬
employees[order(-employees$salary), c("name", "dept", "salary")]

# 부서 오름차순, 같은 부서 내에서는 연봉 내림차순
employees[order(employees$dept, -employees$salary), c("name", "dept", "salary")]
```

실행 결과:

```text
    name   dept salary
3 박준호   개발   6100
1 김민수   개발   5200
5 정다은 마케팅   5000
2 이지연 마케팅   4800
4 최서윤   인사   4700
    name   dept salary
3 박준호   개발   6100
1 김민수   개발   5200
5 정다은 마케팅   5000
2 이지연 마케팅   4800
4 최서윤   인사   4700
```

### 데이터 프레임 결합: `rbind()`, `cbind()`, `merge()`

열 이름과 구조가 같다면 `rbind()`로 행을 아래로 이어 붙이고, 행의 순서와 길이가 같다면 `cbind()`로 열을 옆으로 붙입니다. 공통 키(key) 열을 기준으로 두 테이블을 조인할 때는 `merge()`를 사용합니다.

```r
dept_info <- data.frame(
  dept     = c("개발", "마케팅", "인사"),
  location = c("판교", "강남", "여의도")
)

merged <- merge(employees[, c("name", "dept", "salary")], dept_info, by = "dept")
merged
```

실행 결과:

```text
    dept   name salary location
1   개발 김민수   5200     판교
2   개발 박준호   6100     판교
3 마케팅 이지연   4800     강남
4 마케팅 정다은   5000     강남
5   인사 최서윤   4700   여의도
```

`merge()`는 기본적으로 양쪽 테이블에 모두 존재하는 키만 남기는 내부 조인(inner join)입니다. `all.x = TRUE`(왼쪽 조인), `all.y = TRUE`(오른쪽 조인), `all = TRUE`(전체 외부 조인) 옵션으로 동작을 바꿀 수 있습니다. (11장에서는 훨씬 직관적인 `dplyr::left_join()` 계열 함수를 배웁니다.)

## 7.4 tibble: 현대적인 데이터 프레임

Base R의 `data.frame`은 1990년대에 설계되어 오늘날의 대규모 데이터 분석 워크플로우에서는 몇 가지 불편한 동작을 가지고 있습니다. `tidyverse`의 핵심 패키지인 **`tibble`**은 `data.frame`과 호환되면서 이러한 단점을 제거한 현대적 데이터 프레임입니다.

### `tibble` 생성하기

`tibble()`은 열 단위로, `tribble()`(transposed tibble)은 표 모양 그대로 행 단위로 읽기 쉽게 작성할 때 유용합니다.

```r
library(tibble)

tb1 <- tibble(
  id     = 1:4,
  name   = c("민수", "지연", "준호", "서윤"),
  score  = c(88, 92, 75, 95),
  passed = score >= 80   # 앞선 열을 즉시 참조 가능!
)
tb1

tb2 <- tribble(
  ~item,    ~price, ~qty,
  "아메리카노", 4500,  2,
  "카페라떼",   5000,  1,
  "베이글",     3800,  3
)
tb2
```

실행 결과:

```text
# A tibble: 4 × 4
     id name  score passed
  <int> <chr> <dbl> <lgl>
1     1 민수     88 TRUE
2     2 지연     92 TRUE
3     3 준호     75 FALSE
4     4 서윤     95 TRUE
# A tibble: 3 × 3
  item       price   qty
  <chr>      <dbl> <dbl>
1 아메리카노  4500     2
2 카페라떼    5000     1
3 베이글      3800     3
```

기존 `data.frame`을 tibble로 바꾸려면 `as_tibble(df)`를 호출합니다. 데이터 구조 파악에는 `str()`보다 훨씬 깔끔하게 출력되는 `glimpse()`를 자주 사용합니다.

```r
glimpse(employees)
```

실행 결과:

```text
Rows: 5
Columns: 6
$ id          <int> 101, 102, 103, 104, 105
$ name        <chr> "김민수", "이지연", "박준호", "최서윤", "정다은"
$ dept        <fct> 개발, 마케팅, 개발, 인사, 마케팅
$ salary      <dbl> 5200, 4800, 6100, 4700, 5000
$ remote      <lgl> TRUE, FALSE, TRUE, FALSE, TRUE
$ high_earner <lgl> TRUE, FALSE, TRUE, FALSE, TRUE
```

### `data.frame` vs `tibble` 핵심 차이 비교

| 비교 항목 | `data.frame` (Base R) | `tibble` (`tidyverse`) |
| --- | --- | --- |
| 콘솔 출력 | 행이 많아도 전체 출력 시도 (화면 도배) | 기본 10행, 화면 폭에 맞는 열만 출력 + 자료형 표시 |
| 단일 열 인덱싱 `[ , "col"]` | 벡터로 자동 축소 (`drop = TRUE`) | 항상 **tibble 유지** (`drop = FALSE` 불필요) |
| `$` 부분 일치(partial matching) | 허용 (오타가 버그로 숨을 수 있음) | 금지 (경고와 함께 `NULL` 반환) |
| 열 생성 시 앞 열 참조 | 불가 | 가능 (`passed = score >= 80`) |
| 벡터 재활용(recycling) | 배수 길이면 자동 재활용 | 길이 1인 값만 재활용 (나머지는 오류로 조기 감지) |
| 열 이름 공백/특수문자 | 자동 치환 (`check.names = TRUE`) | 백틱(`` ` ``)으로 원형 보존 |

특히 단일 열 선택과 `$` 부분 일치의 차이는 코드 안정성에 큰 영향을 줍니다.

```r
# tibble에서 부분 일치 시도
tb1$sc
# Warning message: Unknown or uninitialised column: `sc`.
# NULL

# tibble에서 [ , "score"]는 여전히 tibble 반환
class(tb1[, "score"])

# 벡터가 필요할 때는 [[ ]] 또는 $ 사용
class(tb1[["score"]])
```

실행 결과:

```text
[1] "tbl_df"     "tbl"        "data.frame"
[1] "numeric"
```

> **참고**: 아주 오래된 일부 통계 패키지 함수는 `tibble`의 `[ , "col"]` 동작을 예상하지 못하고 순수 `data.frame`을 요구하는 경우가 있습니다. 그럴 때는 `as.data.frame(tb)`로 간단히 변환해 넘기면 됩니다.

---

## 요약

- **데이터 프레임(`data.frame`)**은 동일한 길이의 서로 다른 자료형 벡터들을 열로 묶은 2차원 표 구조입니다.
- `dim()`, `str()`, `summary()`, `head()`, `glimpse()`로 데이터의 크기와 자료형을 먼저 확인하는 습관이 중요합니다.
- 열을 벡터로 꺼낼 때는 `$` 또는 `[[ ]]`, 행·열 조건으로 표를 걸러낼 때는 `[행조건, 열선택]`을 사용합니다.
- 정렬은 `order()`, 키 기준 결합은 `merge()`(또는 11장의 `dplyr::*_join()`)를 사용합니다.
- **`tibble`**은 깔끔한 출력, 자료형 헤더 표시, 일관된 서브세팅(`[`가 항상 tibble 반환), 부분 일치 금지, 엄격한 재활용 규칙으로 실수를 줄여 주는 현대적 데이터 프레임입니다.

---

## 연습문제

1. `name`, `age`, `score`, `major` 열을 가진 5행짜리 데이터 프레임 `students`를 직접 만들고, `str()`과 `summary()`로 구조를 확인하세요.
2. `students`에서 `score`가 80 이상인 행의 `name`과 `score` 열만 선택해 출력하세요.
3. `students`를 `score` 내림차순으로 정렬한 결과를 `students_sorted`에 저장하세요.
4. `tibble::tribble()`을 사용해 과일 3종의 `fruit`, `price`, `stock` 열을 가진 tibble `inventory`를 만들고, `total_value = price * stock` 열을 추가하세요.
5. `inventory[, "price"]`와 `inventory[["price"]]` 각각의 `class()`를 확인하고, Base R의 `as.data.frame(inventory)[, "price"]`와 어떤 차이가 있는지 설명하세요.

---

📖 [◀ 이전: 6장. 팩터(factor)와 날짜·시간](ch06-팩터와날짜시간.md) | [목차](00-목차.md) | [다음: 8장. 조건문, 반복문과 apply 계열 함수 ▶](ch08-조건문반복문과apply.md)
