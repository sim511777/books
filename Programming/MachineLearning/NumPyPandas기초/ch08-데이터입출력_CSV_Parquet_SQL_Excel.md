# 8장. 데이터 입출력: CSV, Parquet, SQL, Excel

[◀ 이전: 7장. Pandas Series와 DataFrame 기초](ch07-PandasSeries와DataFrame기초.md) | [📖 목차](00-목차.md) | [다음: 9장. 데이터 선택: loc, iloc, query ▶](ch09-데이터선택_loc_iloc_query.md)

데이터 분석의 출발점은 외부에 저장된 원시 데이터를 메모리로 안전하고 빠르게 불러오는 것이고, 마무리 단계는 정제·집계한 결과를 다음 파이프라인이나 동료에게 전달할 수 있는 형식으로 저장하는 것입니다. 실무에서는 **CSV**, **Parquet**, **SQL 데이터베이스**, **Excel**, **JSON** 등 다양한 포맷이 혼용됩니다. 포맷마다 스키마 보존 여부, 압축률, 읽기/쓰기 속도, 호환성이 크게 다르므로 목적에 맞는 포맷과 옵션을 선택해야 합니다.

이 장에서는 Python 3.12와 Pandas 2.2+ 환경에서 PyArrow 백엔드를 적극 활용해 주요 파일 포맷과 데이터베이스를 다루는 실전 기법을 익힙니다.

---

## 8.1 파일 포맷 비교와 선택 기준

무조건 익숙한 CSV만 사용하면 용량이 커지고, 데이터 타입(특히 날짜, 범주형, 선행 0이 있는 코드값)이 매번 깨지며, 읽기 속도가 급격히 느려집니다. 주요 포맷의 특성을 먼저 비교해 봅시다.

| 포맷 | 저장 방식 | 스키마/타입 보존 | 압축 및 용량 | 읽기/쓰기 속도 | 주 용도 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CSV / TSV** | 텍스트 (행 지향) | 없음 (추론 필요) | 낮음 (`.gz` 압축 가능) | 느림 | 범용 교환, 사람이 직접 확인 |
| **Parquet** | 바이너리 (컬럼 지향) | 완벽 보존 | 매우 높음 (Snappy/Zstd) | 매우 빠름 | 분석 중간 결과, 데이터 레이크, ML 파이프라인 |
| **Feather (Arrow IPC)** | 바이너리 (컬럼 지향) | 완벽 보존 | 중간~높음 (LZ4/Zstd) | 최상 | 로컬 캐시, Python/R 간 빠른 교환 |
| **SQLite / PostgreSQL** | 관계형 DB | 테이블 스키마 보존 | DB 엔진 관리 | 쿼리·인덱스 의존 | 트랜잭션 데이터, 대용량 조건 조회 |
| **Excel (`.xlsx`)** | XML ZIP | 제한적 | 중간 | 매우 느림 | 비즈니스 리포트, 비개발자 공유 |
| **JSON / JSONL** | 텍스트 (반구조화) | 제한적 | 낮음 | 느림 | API 응답, 로그, 중첩 구조 |

> [!TIP]
> **실무 기본 전략**: 외부에서 CSV나 Excel로 데이터를 받았더라도, 최초 1회 검증·타입 정제를 거친 뒤 즉시 **Parquet**으로 변환해 두세요. 이후 반복되는 EDA와 모델링 단계에서 로딩 시간이 수십 배 빨라지고 데이터 타입 사고가 사라집니다.

---

## 8.2 CSV 입출력 마스터하기

CSV는 단순해 보이지만 인코딩, 구분자, 결측치 표기, 선행 0(우편번호·상품코드), 날짜 파싱 등 함정이 가장 많은 포맷입니다.

### 주요 옵션을 활용한 `read_csv()`

```python
import pandas as pd
from io import StringIO

raw_csv = """order_id,order_date,customer_code,zip_code,amount,memo
1001,2026-03-01,C001,06234,45000,일반배송
1002,2026-03-02,C002,04524,129000,N/A
1003,2026-03-03,C003,03142,32000,-
1004,2026-03-04,C001,06234,88500,재주문
"""

df = pd.read_csv(
    StringIO(raw_csv),
    dtype={
        "order_id": "Int64",
        "customer_code": "string[pyarrow]",
        "zip_code": "string[pyarrow]",   # 선행 0 보존
        "amount": "Int64",
        "memo": "string[pyarrow]",
    },
    parse_dates=["order_date"],
    na_values=["N/A", "-", ""],          # 커스텀 결측치 토큰 지정
    dtype_backend="pyarrow",
)

print(df)
print("\n[dtypes]")
print(df.dtypes)
```

실행 결과:

```text
   order_id order_date customer_code zip_code  amount  memo
0      1001 2026-03-01          C001    06234   45000  일반배송
1      1002 2026-03-02          C002    04524  129000  <NA>
2      1003 2026-03-03          C003    03142   32000  <NA>
3      1004 2026-03-04          C001    06234   88500   재주문

[dtypes]
order_id                  int64[pyarrow]
order_date       timestamp[ns][pyarrow]
customer_code           string[pyarrow]
zip_code                string[pyarrow]
amount                    int64[pyarrow]
memo                    string[pyarrow]
dtype: object
```

> [!WARNING]
> **우편번호·전화번호·사번 함정**: `zip_code`를 `dtype` 지정 없이 읽으면 Pandas가 정수로 추론해 `06234`가 `6234`로 바뀝니다. 또한 Pandas 2.2에서 `dtype_backend="pyarrow"`와 함께 `engine="pyarrow"`를 지정하면 멀티스레드 파싱으로 대용량 CSV 읽기 속도가 3~10배 빨라집니다. 단, `engine="pyarrow"`는 `chunksize`, `skipfooter`, `iterator` 등 일부 옵션을 지원하지 않습니다.

### 한글 인코딩과 `to_csv()` 실무 팁

한국 환경에서는 UTF-8 외에 Windows Excel이 생성한 `cp949`(또는 `euc-kr`) 파일과 UTF-8 BOM(`utf-8-sig`) 파일을 자주 마주칩니다.

```python
# 읽기: 인코딩 문제 발생 시 utf-8-sig → cp949 순으로 확인
df_kor = pd.read_csv("sales_kr.csv", encoding="cp949")

# 쓰기: Excel에서 한글이 깨지지 않게 하려면 utf-8-sig,
#       일반 파이프라인/리눅스 환경에서는 utf-8 사용
df.to_csv("orders_clean.csv", index=False, encoding="utf-8-sig")
```

### 대용량 CSV 청크 처리와 필요한 컬럼만 읽기

수 기가바이트 CSV를 통째로 메모리에 올리기 전에 `usecols`로 필요한 열만 읽거나 `chunksize`로 분할 처리하세요.

```python
# 필요한 컬럼만 읽어 메모리 절약
df_slim = pd.read_csv(
    "huge_orders.csv",
    usecols=["order_id", "order_date", "amount"],
    engine="pyarrow",
    dtype_backend="pyarrow",
)

# 청크 단위 스트리밍 집계 (메모리 사용량 일정)
total_amount = 0
for chunk in pd.read_csv(
    "huge_orders.csv",
    usecols=["amount"],
    chunksize=100_000,
):
    total_amount += chunk["amount"].sum()

print(f"총 매출액: {total_amount:,.0f}원")
```

---

## 8.3 Parquet과 PyArrow: 현대 데이터 분석의 표준

**Apache Parquet**은 컬럼 지향(Columnar) 바이너리 포맷입니다. 컬럼 단위로 압축하므로 같은 값이 반복되는 열(카테고리, 지역, 날짜)에서 압축률이 극대화되며, 쿼리 시 필요한 컬럼만 디스크에서 읽는 **컬럼 프루닝(Column Pruning)**과 메타데이터 통계로 불필요한 행 그룹을 건너뛰는 **조건 푸시다운(Predicate Pushdown)**을 지원합니다.

### Parquet 읽기와 쓰기 (압축 옵션 비교)

```python
import pandas as pd

# 저장: 기본 압축은 snappy (속도·압축률 균형)
# 장기 보관용이라면 zstd가 용량을 크게 줄여줌
df.to_parquet(
    "orders.parquet",
    engine="pyarrow",
    compression="snappy",   # "snappy", "zstd", "gzip", None
    index=False,
)

# 읽기: 필요한 컬럼 + 행 필터링(Predicate Pushdown) 동시 적용
df_filtered = pd.read_parquet(
    "orders.parquet",
    engine="pyarrow",
    columns=["order_id", "order_date", "amount"],
    filters=[("amount", ">=", 50_000)],
    dtype_backend="pyarrow",
)

print(df_filtered)
```

실행 결과:

```text
   order_id order_date  amount
0      1002 2026-03-02  129000
1      1004 2026-03-04   88500
```

### 파티셔닝(Partitioning) 저장 전략

연도·월별 또는 지역별로 데이터가 계속 쌓이는 환경에서는 `partition_cols`로 디렉터리 구조를 나누어 저장합니다.

```python
df_part = df.assign(
    year=df["order_date"].dt.year,
    month=df["order_date"].dt.month,
)

df_part.to_parquet(
    "orders_dataset/",
    engine="pyarrow",
    partition_cols=["year", "month"],
    existing_data_behavior="overwrite_or_ignore",
    index=False,
)
```

생성되는 디렉터리 구조는 Hive 파티션 규칙을 따릅니다.

```text
orders_dataset/
└── year=2026/
    └── month=3/
        └── part-0.parquet
```

이후 특정 월만 읽고 싶을 때 `pd.read_parquet("orders_dataset/year=2026/month=3")` 또는 `filters=[("year", "==", 2026), ("month", "==", 3)]`를 지정하면 다른 파티션 파일은 디스크에서 아예 열지도 않습니다.

> [!NOTE]
> **Feather 포맷은 언제 쓰나요?** `df.to_feather("cache.feather")`는 압축 오버헤드가 거의 없는 Arrow IPC 포맷입니다. 디스크 용량보다 **로컬 노트북에서의 초고속 재로딩**이 중요할 때 유용합니다. 다만 장기 아카이빙과 클라우드 데이터 레이크 표준은 Parquet입니다.

---

## 8.4 SQL 데이터베이스 연동

관계형 데이터베이스(SQLite, PostgreSQL, MySQL 등)와 Pandas를 연동할 때는 **SQLAlchemy** 엔진을 사용하는 것이 표준입니다. 특히 대용량 테이블은 전체를 Python으로 가져온 뒤 필터링하지 말고, SQL의 `WHERE`·`GROUP BY`로 데이터를 줄여 가져와야 합니다.

### SQLite + SQLAlchemy 실전 예제

```python
import pandas as pd
from sqlalchemy import create_engine, text

# 인메모리 SQLite 엔진 (실무에서는 postgresql+psycopg://... 등 사용)
engine = create_engine("sqlite:///:memory:")

orders = pd.DataFrame({
    "order_id": [1, 2, 3, 4],
    "customer": ["Kim", "Lee", "Park", "Kim"],
    "category": ["전자", "도서", "전자", "식품"],
    "amount": [150000, 28000, 95000, 42000],
})

# DataFrame -> SQL 테이블 저장
orders.to_sql(
    name="orders",
    con=engine,
    if_exists="replace",   # "fail", "replace", "append"
    index=False,
    method="multi",        # 다중 행 INSERT로 쓰기 속도 개선
    chunksize=1000,
)

# 파라미터 바인딩을 사용한 안전한 쿼리 조회 (SQL 인젝션 방지)
query = text("""
    SELECT customer,
           COUNT(*) AS order_cnt,
           SUM(amount) AS total_amount
    FROM orders
    WHERE amount >= :min_amount
    GROUP BY customer
    ORDER BY total_amount DESC
""")

with engine.connect() as conn:
    result = pd.read_sql_query(
        query,
        con=conn,
        params={"min_amount": 30000},
    )

print(result)
```

실행 결과:

```text
  customer  order_cnt  total_amount
0      Kim          2        192000
1     Park          1         95000
```

> [!CAUTION]
> **SQL 쿼리 문자열에 f-string을 직접 넣지 마세요.** 사용자 입력값이 포함된 경우 SQL 인젝션 보안 취약점이 발생합니다. 반드시 `sqlalchemy.text()`와 `params={...}` 파라미터 바인딩을 사용하세요.

---

## 8.5 Excel 입출력 (`openpyxl`)

비즈니스 현업에서는 Excel(`.xlsx`)로 리포트를 주고받는 일이 잦습니다. `read_excel()`과 `to_excel()`을 사용하려면 `openpyxl` 패키지가 필요합니다.

### 여러 시트 읽기와 병합

```python
import pandas as pd

# 모든 시트를 dict[str, DataFrame]으로 읽기
sheets = pd.read_excel(
    "monthly_report.xlsx",
    sheet_name=None,           # None이면 전체 시트 반환
    usecols="A:E",             # Excel 열 범위 지정 가능
    dtype={"상품코드": str},
    engine="openpyxl",
)

# 시트 이름을 컬럼으로 추가하며 하나로 결합
combined = pd.concat(
    [frame.assign(sheet=name) for name, frame in sheets.items()],
    ignore_index=True,
)
```

### 여러 DataFrame을 하나의 Excel 파일 다중 시트로 저장

```python
summary = orders.groupby("category", as_index=False)["amount"].sum()

with pd.ExcelWriter("sales_report.xlsx", engine="openpyxl") as writer:
    orders.to_excel(writer, sheet_name="원본주문", index=False)
    summary.to_excel(writer, sheet_name="카테고리요약", index=False)

    # 열 너비 자동 조정 예시
    for sheet_name, worksheet in writer.sheets.items():
        for col_cells in worksheet.columns:
            max_len = max(len(str(c.value or "")) for c in col_cells)
            col_letter = col_cells[0].column_letter
            worksheet.column_dimensions[col_letter].width = max_len + 4
```

> [!NOTE]
> Excel 파일(`.xlsx`)은 단일 시트 최대 행 수가 **1,048,576행**으로 제한되며, 수십만 행만 넘어도 열기와 저장에 수십 초가 걸립니다. 대용량 데이터는 CSV나 Parquet으로 관리하고, Excel에는 **집계·요약 결과**만 담는 것이 좋습니다.

---

## 8.6 JSON과 JSON Lines (JSONL)

웹 API 응답이나 애플리케이션 로그는 주로 JSON 형식으로 제공됩니다. 일반 JSON 배열보다 한 줄에 하나의 JSON 객체가 들어가는 **JSON Lines(`.jsonl`)**가 스트리밍과 대용량 처리에 훨씬 유리합니다.

```python
import pandas as pd
from io import StringIO

# JSON Lines 읽기
jsonl_data = """{"event": "click", "user": "u1", "meta": {"device": "mobile", "os": "iOS"}}
{"event": "purchase", "user": "u2", "meta": {"device": "desktop", "os": "Windows"}}
"""

df_events = pd.read_json(StringIO(jsonl_data), lines=True)
print("[기본 read_json]")
print(df_events)

# 중첩 딕셔너리 평탄화: json_normalize
import json
records = [json.loads(line) for line in jsonl_data.strip().splitlines()]
df_flat = pd.json_normalize(records, sep="_")
print("\n[json_normalize 평탄화]")
print(df_flat)
```

실행 결과:

```text
[기본 read_json]
      event user                                  meta
0     click   u1   {'device': 'mobile', 'os': 'iOS'}
1  purchase   u2  {'device': 'desktop', 'os': 'Windows'}

[json_normalize 평탄화]
      event user meta_device  meta_os
0     click   u1      mobile      iOS
1  purchase   u2     desktop  Windows
```

---

## 8.7 흔한 실수와 모범 사례

| 흔한 실수 | 문제점 | 권장 대안 |
| :--- | :--- | :--- |
| `to_csv("out.csv")` 기본값 사용 | 불필요한 `Unnamed: 0` 인덱스 컬럼 생성 | 항상 `index=False` 지정 (인덱스가 의미 있을 때만 예외) |
| 코드·우편번호를 타입 지정 없이 읽기 | `06234` → `6234`로 선행 0 손실 | `dtype={"zip_code": "string[pyarrow]"}` 명시 |
| 매번 대용량 CSV를 처음부터 다시 읽기 | 로딩 병목 및 타입 불일치 반복 | 1회 정제 후 Parquet 저장·재사용 |
| SQL에서 `SELECT *` 후 Pandas 필터링 | 네트워크·메모리 낭비 | SQL `WHERE` / `GROUP BY`로 서버 측 필터링 |
| 한글 CSV 인코딩 미지정 | `UnicodeDecodeError` 또는 깨진 문자 | `encoding="utf-8-sig"` 또는 `cp949` 확인 |

---

## 요약

- **CSV**는 범용 교환용으로 `dtype`, `parse_dates`, `na_values`, `encoding`, `engine="pyarrow"`를 조합해 안전하고 빠르게 읽습니다.
- **Parquet**은 컬럼 지향 바이너리 포맷으로 스키마 보존, 높은 압축률, 컬럼 프루닝, 조건 푸시다운, 파티셔닝을 지원해 현대 분석 파이프라인의 기본 저장 포맷으로 적합합니다.
- **SQL** 연동 시 `SQLAlchemy` 엔진과 `text()` + `params` 바인딩을 사용해 보안을 지키고, 필터링과 집계를 DB 측으로 위임합니다.
- **Excel**은 `openpyxl` 엔진과 `ExcelWriter` 컨텍스트 매니저로 다중 시트 리포트를 생성하되, 대용량 원본보다는 요약본 전달에 활용합니다.
- **JSONL**과 `pd.json_normalize()`를 활용하면 중첩된 API 응답·로그 데이터를 깔끔한 테이블 형태로 변환할 수 있습니다.

---

## 연습문제

1. **선행 0 보존과 결측치 처리**: 상품코드(`00123`, `00456`), 주문일, 금액(`""`, `"미정"` 포함)으로 구성된 가상 CSV 문자열을 만들고, `pd.read_csv()`로 읽어 `상품코드`는 문자열, `주문일`은 날짜, `금액`은 nullable 정수(`Int64`)가 되도록 구성하세요.
2. **CSV vs Parquet 성능·용량 비교**: 100만 행 규모의 임의 DataFrame을 생성한 뒤 CSV(비압축), Parquet(`snappy`), Parquet(`zstd`)로 각각 저장하고, 파일 크기(MB)와 `read_csv()` / `read_parquet()` 실행 시간을 `time.perf_counter()`로 비교하는 스크립트를 작성하세요.
3. **SQLite 조건 조회**: 연습문제 2의 DataFrame을 SQLite 파일 DB(`practice.db`)에 `sales` 테이블로 저장한 뒤, 특정 기간과 최소 금액 이상 조건을 파라미터 바인딩으로 조회하여 카테고리별 합계를 구하세요.
4. **중첩 JSON 평탄화**: 사용자 정보(`id`, `name`)와 주문 목록(`orders`: 리스트 안의 딕셔너리)을 포함하는 JSON 데이터를 `pd.json_normalize()`의 `record_path`와 `meta` 인자를 이용해 주문 단위 테이블로 펼치세요.

[◀ 이전: 7장. Pandas Series와 DataFrame 기초](ch07-PandasSeries와DataFrame기초.md) | [📖 목차](00-목차.md) | [다음: 9장. 데이터 선택: loc, iloc, query ▶](ch09-데이터선택_loc_iloc_query.md)
