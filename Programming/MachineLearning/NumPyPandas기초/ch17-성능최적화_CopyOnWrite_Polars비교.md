# 17장. 성능 최적화, Copy-on-Write, Polars 비교

[◀ 이전: 16장. 시각화 연동과 탐색적 데이터 분석(EDA)](ch16-시각화연동과탐색적데이터분석_EDA.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 커머스 매출 데이터 분석 프로젝트 ▶](ch18-실전커머스매출데이터분석프로젝트.md)

---

수만 행 수준의 데이터에서는 어떤 방식으로 코드를 작성해도 1초 이내에 끝납니다. 그러나 수백만~수천만 행으로 규모가 커지면 비효율적인 파이썬 루프, 과도한 메모리 사용, 불필요한 데이터 복사가 곧바로 **OOM(Out of Memory)**과 수십 분의 대기 시간으로 이어집니다.

이 장에서는 Pandas 2.2+ 환경에서 즉시 체감할 수 있는 **메모리 다운캐스팅**, **PyArrow 백엔드**, **Copy-on-Write(CoW)**, **벡터화 및 `eval`/`query` 최적화** 기법을 다루고, 최근 고속 데이터프레임 엔진으로 주목받는 **Polars**와의 설계 차이 및 선택 기준을 정리합니다.

---

## 17.1 메모리 사용량 정밀 진단과 다운캐스팅

`df.info()`는 기본적으로 `object` 컬럼의 실제 문자열 메모리 크기를 계산하지 않고 포인터 크기만 보여줍니다. 정확한 메모리 사용량을 보려면 `memory_usage="deep"` 옵션을 사용해야 합니다.

```python
import numpy as np
import pandas as pd

rng = np.random.default_rng(7)
n = 500_000

df_raw = pd.DataFrame({
    "user_id": rng.integers(1, 100_000, size=n, dtype=np.int64),
    "quantity": rng.integers(1, 10, size=n, dtype=np.int64),
    "price": np.round(rng.uniform(1000, 50000, size=n), 2),  # float64
    "category": rng.choice(["전자", "패션", "식품", "생활", "도서"], size=n),
    "channel": rng.choice(["app", "web", "store"], size=n),
    "is_coupon": rng.choice([0, 1], size=n).astype(np.int64),
})

print("최적화 전(deep):")
print(df_raw.memory_usage(deep=True) / (1024 ** 2))
print(f"총합: {df_raw.memory_usage(deep=True).sum() / (1024 ** 2):.2f} MB")
```

출력 예시:

```text
최적화 전(deep):
Index         0.000126
user_id       3.814697
quantity      3.814697
price         3.814697
category     29.563904
channel      28.800964
is_coupon     3.814697
dtype: float64
총합: 73.62 MB
```

전체 73.62 MB 중 무려 58 MB(약 79%)가 고유값이 3~5개뿐인 `object` 문자열 컬럼 두 개에 쓰이고 있습니다. 이를 안전한 범위로 **다운캐스팅(downcasting)**하고 `category` 타입으로 변환해 봅시다.

```python
def optimize_dtypes(data: pd.DataFrame, cat_threshold: float = 0.05) -> pd.DataFrame:
    """정수/실수 다운캐스팅과 저카디널리티 문자열의 category 변환을 수행합니다."""
    out = data.copy()
    for col in out.columns:
        s = out[col]
        if pd.api.types.is_integer_dtype(s):
            out[col] = pd.to_numeric(s, downcast="unsigned" if s.min() >= 0 else "integer")
        elif pd.api.types.is_float_dtype(s):
            out[col] = pd.to_numeric(s, downcast="float")
        elif s.dtype == "object":
            unique_ratio = s.nunique(dropna=False) / max(len(s), 1)
            if unique_ratio < cat_threshold:
                out[col] = s.astype("category")
    return out

df_opt = optimize_dtypes(df_raw)
print(df_opt.dtypes)
print(f"최적화 후 총합: {df_opt.memory_usage(deep=True).sum() / (1024 ** 2):.2f} MB")
```

출력 예시:

```text
user_id        uint32
quantity        uint8
price         float32
category     category
channel      category
is_coupon       uint8
dtype: object
최적화 후 총합: 5.72 MB
```

**73.62 MB → 5.72 MB**로 약 **92%의 메모리 절감** 효과를 얻었습니다.

> **주의**: `float32`는 유효 숫자가 약 7자리뿐이므로, 금액의 정확한 합계나 소수점 정밀도가 중요한 금융 계산에는 `float64` 또는 정수(원 단위 `int64`)를 유지하세요.

---

## 17.2 루프 제거: 벡터화, NumPy, `np.select`

Pandas 성능 저하의 1순위는 `iterrows()`와 `apply(axis=1)`입니다. 두 방식은 파이썬 레벨에서 행마다 함수를 호출하므로 수십만 행에서 수십~수백 배 느려집니다.

| 접근 방식 | 실행 레벨 | 50만 행 상대 속도 (대략) | 권장 여부 |
|---|---|---|---|
| `df.iterrows()` | Python 루프 + Series 생성 | 매우 느림 (기준 1x) | 금지 |
| `df.apply(func, axis=1)` | Python 루프 | 느림 (2~5x) | 불가피한 경우만 |
| `np.where` / `np.select` | C (NumPy 벡터화) | 매우 빠름 (100~300x) | **권장** |
| Pandas 산술/문자열 벡터 연산 | C / Arrow | 빠름 (50~200x) | **권장** |

```python
import time

# 예시: 구매 금액과 쿠폰 여부에 따른 등급 산정
t0 = time.perf_counter()
conditions = [
    (df_opt["price"] >= 35000) & (df_opt["is_coupon"] == 0),
    (df_opt["price"] >= 20000),
]
choices = ["VIP", "GOLD"]
df_opt["tier"] = np.select(conditions, choices, default="SILVER")
t1 = time.perf_counter()

print(f"np.select 소요 시간: {(t1 - t0) * 1000:.1f} ms")
print(df_opt["tier"].value_counts())
```

출력 예시:

```text
np.select 소요 시간: 18.4 ms
tier
SILVER    193884
GOLD      231072
VIP        75044
Name: count, dtype: int64
```

### `eval()`과 `query()`로 중간 배열 줄이기

복잡한 수식 `(a + b) * (c - d)`를 일반 파이썬 식으로 계산하면 단계마다 임시 배열이 생성됩니다. `pd.eval()` / `df.eval()`은 내부적으로 `numexpr` 엔진이 설치되어 있을 때 메모리 대역폭을 아끼고 연산을 융합할 수 있습니다.

```python
# numexpr 설치 시 대규모 수치 연산에서 중간 메모리 생성 감소
df_opt["discounted_total"] = df_opt.eval("price * quantity * (1 - is_coupon * 0.1)")
high_value = df_opt.query("channel == 'app' and discounted_total > 100000")
print(f"필터 결과 행 수: {len(high_value):,}")
```

---

## 17.3 PyArrow 백엔드 활용

Pandas 2.x의 가장 큰 변화 중 하나는 NumPy 대신 **Apache Arrow** 메모리 포맷을 백엔드로 선택할 수 있다는 점입니다.

- **결측치 친화적**: 정수·불리언 컬럼에 `NaN`이 들어가도 `float64`로 강제 변환되지 않습니다(`int64[pyarrow]`, `bool[pyarrow]`).
- **효율적인 문자열**: 파이썬 객체 포인터 배열 대신 연속된 바이트 버퍼(`string[pyarrow]`)로 저장해 메모리와 속도를 크게 개선합니다.
- **제로카피 입출력**: Parquet·Feather 파일과 상호 변환할 때 복사 비용이 거의 없습니다.

```python
# PyArrow 백엔드로 직접 변환 (pyarrow 설치 필요)
df_arrow = df_raw.convert_dtypes(dtype_backend="pyarrow")
print(df_arrow.dtypes)
print(f"PyArrow string 기반 메모리: {df_arrow.memory_usage(deep=True).sum() / (1024 ** 2):.2f} MB")

# CSV 읽을 때부터 Arrow 엔진 + Arrow dtype 사용
# df = pd.read_csv("orders.csv", engine="pyarrow", dtype_backend="pyarrow")
```

출력 예시:

```text
user_id       int64[pyarrow]
quantity      int64[pyarrow]
price        double[pyarrow]
category     string[pyarrow]
channel      string[pyarrow]
is_coupon     int64[pyarrow]
dtype: object
PyArrow string 기반 메모리: 22.85 MB
```

`category` 변환을 하지 않은 원본 문자열 상태에서도 `object` 대비 **73.62 MB → 22.85 MB**로 약 69% 줄어든 것을 확인할 수 있습니다.

---

## 17.4 Copy-on-Write (CoW) 이해하기

Pandas 1.x에서 수많은 버그와 혼란을 일으켰던 `SettingWithCopyWarning`과 연쇄 인덱싱(`df[cond]["col"] = val`) 문제를 근본적으로 해결하기 위해 Pandas 2.x에서는 **Copy-on-Write(CoW)** 모드가 도입되었습니다. Pandas 3.0에서는 기본값으로 완전히 전환됩니다.

### CoW의 핵심 원칙
1. 모든 인덱싱·슬라이싱 결과는 **논리적으로 항상 복사본처럼 동작**합니다.
2. 실제로는 값을 **수정하기 전까지는 메모리를 공유(지연 복사, lazy copy)**하다가, 수정이 발생하는 순간에만 필요한 블록을 복사합니다.
3. 따라서 연쇄 대입(`df[df["a"] > 0]["b"] = 10`)은 원본 `df`를 절대 변경하지 않으며 `ChainedAssignmentError` 경고를 발생시킵니다.

```python
# Pandas 2.2+에서 Copy-on-Write 활성화
pd.options.mode.copy_on_write = True

subset = df_opt[df_opt["channel"] == "app"]
subset["price"] = subset["price"] * 1.1  # 원본 df_opt에는 영향 없음, 경고도 발생하지 않음

# 원본을 수정하려면 반드시 .loc 사용
df_opt.loc[df_opt["channel"] == "app", "price"] *= 1.1
```

> **중요**: CoW를 켜면 불필요한 `.copy()` 호출을 제거해도 안전하므로 메모리 사용량과 코드 가독성이 모두 좋아집니다. 새 프로젝트라면 시작 단계에서 `pd.options.mode.copy_on_write = True`를 켜 두고 Pandas 3.0 동작에 미리 적응하는 것을 권장합니다.

---

## 17.5 Pandas vs Polars 비교

단일 머신에서 수백만~수천만 행의 정형 데이터를 처리할 때 **Polars**는 Rust 기반으로 작성되어 멀티스레딩과 쿼리 최적화(Lazy execution)를 기본 제공합니다. 두 도구의 차이를 이해하면 적재적소에 선택할 수 있습니다.

| 비교 항목 | Pandas 2.2+ | Polars |
|---|---|---|
| 구현 언어 | Python + Cython + C + (선택적 PyArrow) | Rust + Apache Arrow |
| 실행 모델 | Eager (즉시 실행) | Eager & **Lazy(지연 실행 + 쿼리 최적화)** |
| 멀티스레딩 | 대부분 단일 스레드 | 기본 자동 병렬 처리 |
| 인덱스 개념 | `Index` 존재 (시계열·정렬 편리) | **인덱스 없음** (SQL과 유사한 명확한 연산) |
| 생태계 호환성 | Scikit-learn, Matplotlib, Seaborn 완벽 통합 | `.to_pandas()` 변환 필요 (점차 직접 지원 확대) |
| 메모리 효율 | `object` 주의, `pyarrow` 사용 시 우수 | 기본 Arrow 기반, 매우 우수 |

### 동일한 집계 로직 비교

```python
# 1) Pandas 방식
res_pd = (
    df_opt.query("is_coupon == 0")
    .groupby("category", observed=True)["price"]
    .agg(order_count="count", avg_price="mean")
    .sort_values("avg_price", ascending=False)
)

# 2) Polars Lazy 방식 (polars 설치 시)
# import polars as pl
# res_pl = (
#     pl.scan_parquet("orders.parquet")  # 필요한 컬럼·행만 디스크에서 읽음 (Pushdown)
#     .filter(pl.col("is_coupon") == 0)
#     .group_by("category")
#     .agg([
#         pl.len().alias("order_count"),
#         pl.col("price").mean().alias("avg_price"),
#     ])
#     .sort("avg_price", descending=True)
#     .collect()
# )
```

### 실무 선택 가이드
- **Pandas를 유지할 때**: 수백만 행 이하, 탐색적 분석(EDA), 시계열 리샘플링, Scikit-learn/Seaborn 등 Python ML 생태계와의 즉시 연동이 중요한 경우.
- **Polars를 도입할 때**: 1,000만 행 이상의 대용량 CSV/Parquet ETL, 반복 배치 파이프라인의 실행 시간과 메모리 비용을 줄여야 하는 경우.

---

## 요약

- 성능 최적화의 첫걸음은 `df.memory_usage(deep=True)`로 병목을 정확히 측정하는 것입니다.
- `category` 변환과 정수/실수 다운캐스팅만으로도 메모리 사용량을 70~90% 가까이 줄일 수 있습니다.
- `iterrows()`와 `apply(axis=1)` 대신 `np.where`, `np.select`, Pandas 벡터 연산을 사용하세요.
- Pandas 2.2+에서는 `dtype_backend="pyarrow"`와 `pd.options.mode.copy_on_write = True`가 현대적 표준입니다.
- 대용량 배치 ETL에는 Polars의 Lazy 실행(`scan_parquet` → `collect`)을 병행해 최고의 생산성과 속도를 얻을 수 있습니다.

---

## 연습문제

1. `optimize_dtypes()` 함수를 확장하여, **문자열 중 날짜 형식(`YYYY-MM-DD`)을 가진 컬럼**이 있다면 자동으로 `datetime64[ns]`로 변환하는 로직을 추가해 보세요.
2. 10만 행 DataFrame에서 `apply(axis=1)`로 등급을 계산하는 코드와 `np.select()`로 계산하는 코드를 작성하고 `time.perf_counter()`로 실행 속도 차이를 측정해 보세요.
3. `pd.options.mode.copy_on_write = True` 상태에서 `subset = df.iloc[:100]`을 만든 뒤 `subset["price"] = 0`을 실행했을 때 원본 `df`가 변경되지 않는지 검증하세요.
4. Parquet 파일로 저장된 데이터를 Polars(`pl.scan_parquet`)와 Pandas(`pd.read_parquet`)로 각각 필터링+집계하는 코드를 작성하고, 코드 가독성과 실행 방식을 비교해 보세요.

---

[◀ 이전: 16장. 시각화 연동과 탐색적 데이터 분석(EDA)](ch16-시각화연동과탐색적데이터분석_EDA.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 커머스 매출 데이터 분석 프로젝트 ▶](ch18-실전커머스매출데이터분석프로젝트.md)
