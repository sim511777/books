# 10장. 파일 입출력과 데이터 가져오기(readr)

📖 [◀ 이전: 9장. 함수 작성, 스코프와 파이프(|>)](ch09-함수스코프와파이프.md) | [목차](00-목차.md) | [다음: 11장. dplyr로 데이터 변환하기 ▶](ch11-dplyr데이터변환.md)

---

실제 데이터 분석은 코드 안에서 벡터나 데이터프레임을 직접 타이핑하는 대신 CSV, TSV, Excel, RDS 같은 외부 파일을 읽어 들이는 것에서 시작합니다. 파일을 제대로 읽지 못해 한글이 깨지거나, 숫자 열이 문자로 둔갑하거나, 앞자리의 `0`이 사라지는 문제는 초보자와 현업 분석가 모두가 자주 겪는 함정입니다.

이 장에서는 `tidyverse`의 핵심 패키지인 **`readr`** 를 중심으로 다양한 텍스트·외부 파일을 안정적이고 빠르게 읽고 저장하는 방법을 다룹니다.

---

## 1. 작업 디렉터리와 안전한 파일 경로

파일을 읽고 쓰기 전에는 현재 R 세션이 어느 폴더를 기준으로 동작하는지 알아야 합니다.

```r
# 현재 작업 디렉터리 확인
getwd()

# 작업 디렉터리 변경 (가급적 스크립트 내 하드코딩 지양)
# setwd("C:/Users/username/projects/analysis")
```

스크립트에 `setwd("C:/Users/...")` 같은 절대 경로를 적어 두면 다른 컴퓨터나 협업 환경에서 코드가 바로 오류를 냅니다. **RStudio 프로젝트(`.Rproj`)** 를 사용하거나 **`here`** 패키지를 활용해 프로젝트 루트 기준의 상대 경로를 구성하는 것이 가장 안전합니다.

```r
library(here)

# 프로젝트 루트 기준 data/sales.csv 경로 생성
data_path <- here("data", "sales.csv")
data_path
```

> **참고**: Windows에서도 R 내부에서는 백슬래시(`\`) 대신 슬래시(`/`)를 사용하는 것이 안전합니다. 백슬래시는 이스케이프 문자로 해석되므로 `\\`처럼 두 번 써야 합니다.

---

## 2. Base R vs readr 비교

R 기본 함수인 `read.csv()`도 여전히 작동하지만, 현대 R 분석 환경에서는 `readr` 패키지의 `read_csv()`를 표준으로 사용합니다.

| 구분 | Base R (`read.csv`) | `readr` (`read_csv`) |
|------|---------------------|----------------------|
| 반환 객체 | 일반 `data.frame` | `tibble` (`tbl_df`) |
| 읽기 속도 | 상대적으로 느림 | C++ 기반으로 훨씬 빠름 |
| 열 이름 처리 | 공백·한글·특수문자를 `.`으로 변경 | 원래 열 이름 보존 |
| 진행 표시 | 없음 | 대용량 파일 시 진행 막대 표시 |
| 재현성 | 운영체제 로케일 영향 받기 쉬움 | UTF-8 기본, 일관된 파싱 규칙 |
| 파싱 보고 | 별도 정보 없음 | 열 타입 추론 결과 및 문제 요약 출력 |

```r
library(readr)
# 또는 library(tidyverse)로 한 번에 로드
```

---

## 3. CSV와 텍스트 파일 읽기

`readr`는 구분자(delimiter)에 따라 여러 함수를 제공합니다.

| 함수 | 구분자 | 대표 파일 |
|------|--------|-----------|
| `read_csv()` | 쉼표(`,`) | 일반 CSV |
| `read_csv2()` | 세미콜론(`;`) | 유럽권 CSV (소수점이 `,`) |
| `read_tsv()` | 탭(`\t`) | TSV, 로그 파일 |
| `read_delim()` | 사용자 지정 | 파이프(`|`) 등 특수 구분자 |

### 문자열로 바로 테스트하기

`readr`는 파일 경로 대신 문자열 자체를 입력해도 데이터를 읽어 들입니다. 예제나 단위 테스트를 작성할 때 매우 편리합니다.

```r
library(readr)

csv_text <- "id,name,score,joined_at
001,김민수,92.5,2026-01-15
002,이지연,N/A,2026-02-01
003,박현우,88.0,2026-03-10"

df <- read_csv(csv_text, na = c("", "NA", "N/A"))
df
# # A tibble: 3 × 4
#      id name   score joined_at
#   <dbl> <chr>  <dbl> <date>
# 1     1 김민수  92.5 2026-01-15
# 2     2 이지연  NA   2026-02-01
# 3     3 박현우  88   2026-03-10
```

위 결과를 보면 `id` 열이 자동으로 숫자형(`<dbl>`)으로 변환되면서 앞자리의 `00`이 사라졌습니다. 우편번호, 학번, 사번처럼 앞자리 `0`이 의미 있는 코드는 반드시 문자형으로 읽어야 합니다.

### 자주 사용하는 주요 옵션

```r
sales <- read_csv(
  file = "data/sales.csv",
  col_names = TRUE,          # 첫 행을 열 이름으로 사용
  col_types = cols(
    id = col_character()     # id 열만 문자형으로 고정, 나머지는 자동 추론
  ),
  na = c("", "NA", "NULL", "-"),
  skip = 0,                  # 파일 앞부분에서 건너뛸 행 수
  n_max = Inf,               # 최대 읽을 행 수 (미리보기 시 n_max = 100 등)
  show_col_types = FALSE     # 콘솔 열 타입 메시지 숨김
)
```

### 한글 인코딩 문제 해결 (`locale`)

공공데이터포털이나 Windows Excel에서 저장한 CSV는 UTF-8이 아니라 **CP949(EUC-KR)** 로 저장된 경우가 많습니다. 이때 그냥 `read_csv()`를 실행하면 한글이 깨지거나 오류가 납니다. `locale` 인자로 인코딩을 지정해 줍니다.

```r
# Windows Excel / 공공데이터 CSV (CP949 / EUC-KR)
public_df <- read_csv(
  "data/seoul_population.csv",
  locale = locale(encoding = "CP949")
)

# 파일 인코딩이 불확실할 때 추측하기
guess_encoding("data/seoul_population.csv")
# # A tibble: 2 × 2
#   encoding   confidence
#   <chr>           <dbl>
# 1 EUC-KR           0.95
# 2 UTF-8            0.12
```

> **참고**: `read_csv()`로 읽은 뒤 한글이 깨진 것처럼 보인다면 무작정 파일을 수정하지 말고 `guess_encoding()`으로 먼저 인코딩을 확인해 보세요.

---

## 4. 파싱 문제 진단과 열 타입 제어

`readr`는 파일의 앞부분(기본 1,000행)을 살펴 열의 데이터 타입을 자동으로 추론합니다. 만약 1,000행까지는 숫자만 있다가 1,500행에서 `"미정"` 같은 문자가 나타나면 파싱 경고가 발생합니다.

### `problems()`로 오류 위치 확인

```r
bad_csv <- "item,price
사과,1500
배,2000
수박,품절"

items <- read_csv(bad_csv, col_types = cols(price = col_double()))
# Warning: One or more parsing issues, call `problems()` on your data frame

problems(items)
# # A tibble: 1 × 5
#     row   col expected actual file
#   <int> <int> <chr>    <chr>  <chr>
# 1     4     2 a double 품절   ""
```

`problems()`는 문제가 발생한 **행 번호, 열 번호, 기대한 타입, 실제 값**을 표 형태로 정확히 보여줍니다.

### 명시적 열 타입 지정 함수

| 파서 함수 | 대상 타입 | 비고 |
|-----------|-----------|------|
| `col_character()` | 문자형 (`chr`) | 코드, ID, 우편번호에 필수 |
| `col_integer()` | 정수형 (`int`) | 메모리 절약 |
| `col_double()` | 실수형 (`dbl`) | 일반 수치 |
| `col_logical()` | 논리형 (`lgl`) | `TRUE`/`FALSE`, `T`/`F` |
| `col_date()` | 날짜 (`Date`) | `format = "%Y-%m-%d"` 등 |
| `col_datetime()` | 날짜시간 (`POSIXct`) | 타임존 지정 가능 |
| `col_number()` | 기호 제거 수치 | `"1,200원"`, `"$35.5"` 등 |
| `col_skip()` | 열 건너뛰기 | 불필요한 대용량 열 제외 |

### 단일 벡터 파싱 (`parse_*`)

이미 문자형으로 읽어들인 열을 나중에 정제할 때는 `parse_number()`, `parse_date()` 같은 벡터 단위 파싱 함수를 사용합니다.

```r
parse_number(c("1,250원", "$3,400.50", "할인율 15%"))
# [1] 1250.0 3400.5   15.0

parse_date(c("2026년 03월 15일", "2026년 04월 01일"), format = "%Y년 %m월 %d일")
# [1] "2026-03-15" "2026-04-01"
```

---

## 5. 파일 저장하기와 R 전용 형식

전처리한 데이터를 저장할 때는 누가 열어 볼 것인지(사람/Excel vs R 세션)에 따라 형식을 선택해야 합니다.

### CSV 저장: `write_csv()`와 `write_excel_csv()`

```r
# 표준 UTF-8 CSV 저장 (다른 프로그래밍 언어·DB 연동용)
write_csv(df, "output/cleaned_sales.csv")

# Excel에서 바로 열어도 한글이 깨지지 않는 UTF-8 BOM CSV 저장
write_excel_csv(df, "output/cleaned_sales_excel.csv")
```

> **참고**: 한국어 Windows의 Excel은 BOM(Byte Order Mark)이 없는 UTF-8 CSV를 CP949로 잘못 해석해 한글이 깨져 보입니다. Excel 사용자에게 파일을 전달할 때는 **`write_excel_csv()`** 를 사용하세요.

### R 전용 바이너리 저장: `write_rds()` / `read_rds()`

CSV는 날짜 타입, 요인(factor)의 레벨 순서, 리스트 열 같은 R 고유의 메타데이터를 잃어버립니다. R 분석 파이프라인의 중간 결과물을 저장할 때는 **RDS 형식**이 훨씬 빠르고 정확합니다.

```r
# 단일 객체를 그대로 저장 (압축 옵션: "none", "gz", "xz")
write_rds(df, "output/cleaned_sales.rds", compress = "gz")

# 다시 읽을 때 원하는 변수명에 자유롭게 할당
sales_loaded <- read_rds("output/cleaned_sales.rds")
```

| 방식 | 저장 대상 | 불러올 때 변수명 | 권장 여부 |
|------|-----------|------------------|-----------|
| `write_rds()` / `read_rds()` | 단일 객체 | 사용자가 직접 지정 | **강력 권장** |
| `save()` / `load()` | 여러 객체 | 저장 당시 이름 강제 덮어쓰기 | 지양 (충돌 위험) |

---

## 6. Excel 및 기타 외부 파일 읽기

실무에서는 CSV보다 `.xlsx` 파일이나 JSON 파일을 다루는 경우도 많습니다.

### Excel 파일 (`readxl` / `writexl`)

`readxl`은 Java나 Excel 설치 없이도 `.xls`, `.xlsx` 파일을 깔끔하게 읽어 들입니다.

```r
library(readxl)
library(writexl)

# 시트 목록 확인
excel_sheets("data/report.xlsx")

# 특정 시트와 셀 범위 읽기
q1_sales <- read_excel(
  path = "data/report.xlsx",
  sheet = "2026_Q1",
  range = "A1:F200",
  na = c("", "-")
)

# 데이터프레임을 Excel로 저장 (리스트로 넘기면 시트별 저장)
write_xlsx(
  list(요약 = df, 원본 = q1_sales),
  path = "output/final_report.xlsx"
)
```

### JSON 파일 (`jsonlite`)

웹 API 응답이나 설정 파일은 주로 JSON 형식입니다.

```r
library(jsonlite)

json_text <- '[
  {"id": 1, "city": "서울", "temp": 18.5},
  {"id": 2, "city": "부산", "temp": 21.0}
]'

weather <- fromJSON(json_text)
weather
#   id city temp
# 1  1 서울 18.5
# 2  2 부산 21.0

# 다시 JSON 문자열로 직렬화
toJSON(weather, pretty = TRUE, auto_unbox = TRUE)
```

---

## 7. 실전 예제: 한글 CSV 정제 및 저장 파이프라인

앞에서 배운 `readr`의 기능을 묶어 인코딩, ID 열 보호, 숫자 파싱, 결과 저장까지 한 번에 처리하는 예제입니다.

```r
library(readr)

raw_csv <- "store_id,store_name,revenue,open_date
0012,강남점,\"12,500,000원\",2024-03-01
0045,홍대점,\"9,800,000원\",2024-07-15
0103,부산점,휴점,2025-01-10"

stores <- read_csv(
  raw_csv,
  col_types = cols(
    store_id   = col_character(),
    store_name = col_character(),
    revenue    = col_character(),
    open_date  = col_date(format = "%Y-%m-%d")
  ),
  na = c("", "NA", "휴점"),
  show_col_types = FALSE
)

stores$revenue_num <- parse_number(stores$revenue)
stores
# # A tibble: 3 × 5
#   store_id store_name revenue      open_date  revenue_num
#   <chr>    <chr>      <chr>        <date>           <dbl>
# 1 0012     강남점     12,500,000원 2024-03-01    12500000
# 2 0045     홍대점     9,800,000원  2024-07-15     9800000
# 3 0103     부산점     NA           2025-01-10          NA

# 중간 분석용(RDS)과 보고서용(Excel CSV)으로 저장
# write_rds(stores, "output/stores.rds")
# write_excel_csv(stores, "output/stores_excel.csv")
```

문자열로 안전하게 먼저 읽은 뒤 `parse_number()`로 통화 기호와 쉼표를 제거했기 때문에 파싱 손실이나 예기치 않은 경고 없이 깔끔하게 정제되었습니다.

---

## 요약

- `setwd()` 절대 경로 대신 RStudio 프로젝트(`.Rproj`)와 `here` 패키지로 재현 가능한 상대 경로를 구성하세요.
- `readr::read_csv()`는 `read.csv()`보다 빠르고 열 이름을 보존하며 `tibble`을 반환합니다.
- 우편번호·사번처럼 앞자리 `0`이 중요한 열은 반드시 `col_character()`로 지정하고, 한글 인코딩 문제는 `guess_encoding()`과 `locale(encoding = "CP949")`로 해결합니다.
- 파싱 경고가 발생하면 `problems()`로 문제 행·열을 즉시 진단하고, 통화·퍼센트 문자열은 `parse_number()`로 깔끔하게 수치화하세요.
- Excel 전달용 CSV는 `write_excel_csv()`, R 내부 메타데이터를 보존하는 중간 저장은 `write_rds()`/`read_rds()`를 사용합니다.

## 연습문제

1. 다음 문자열을 `read_csv()`로 읽어 들일 때, `emp_id`가 `"00101"`처럼 앞자리 `0`을 유지하고 `"없음"`이 `NA`로 처리되도록 코드를 작성하세요.
   ```r
   text <- "emp_id,name,salary
   00101,김철수,4500000
   00102,이영희,없음
   00103,박민지,5200000"
   ```
2. `parse_number()`를 사용해 `c("₩15,000", "23,400원", "미기재", "8.5%")` 벡터를 숫자형으로 변환해 보세요.
3. 공공데이터포털에서 내려받은 `data.csv` 파일의 한글이 깨져서 보입니다. 어떤 함수로 인코딩을 먼저 진단하고, `read_csv()`의 어떤 인자를 수정해야 하는지 코드로 작성하세요.
4. `save()`/`load()` 대신 `write_rds()`/`read_rds()`를 권장하는 이유를 두 가지 이상 설명하세요.
5. `readxl::read_excel()`로 `sales.xlsx` 파일의 시트 목록을 확인한 뒤, 두 번째 시트의 `B2:E100` 범위만 읽어 오는 코드를 작성하세요.

---

📖 [◀ 이전: 9장. 함수 작성, 스코프와 파이프(|>)](ch09-함수스코프와파이프.md) | [목차](00-목차.md) | [다음: 11장. dplyr로 데이터 변환하기 ▶](ch11-dplyr데이터변환.md)
