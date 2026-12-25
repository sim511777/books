# 12장. GroupBy와 집계·변환·필터링

[◀ 이전: 11장. 문자열·범주형·날짜시간 처리](ch11-문자열_범주형_날짜시간처리.md) | [📖 목차](00-목차.md) | [다음: 13장. 데이터 결합: merge·join·concat ▶](ch13-데이터결합_merge_join_concat.md)

---

실무 데이터 분석에서 가장 빈번하게 마주치는 질문은 대부분 "특정 기준별로 묶어서 보면 어떠한가?"에서 출발합니다. 예를 들어 지역별 월 매출 합계, 상품 카테고리별 평균 단가, 고객 등급별 재구매율, 부서별 급여 상위 10% 인원 등을 구하는 작업이 모두 여기에 해당합니다. Pandas의 `groupby()`는 SQL의 `GROUP BY`와 유사한 개념을 제공하면서도, 단순 집계를 넘어 **그룹 내 변환(`transform`)**, **그룹 단위 필터링(`filter`)**, **임의의 사용자 정의 함수 적용(`apply`)**까지 하나의 일관된 인터페이스로 지원합니다.

이 장에서는 Python 3.12와 Pandas 2.2+ 환경을 기준으로 GroupBy의 내부 동작 원리와 실전 활용 패턴을 체계적으로 살펴봅니다.

---

## 12.1 Split-Apply-Combine 패러다임

Hadley Wickham이 정립한 **Split-Apply-Combine(분할-적용-결합)** 전략은 GroupBy 연산을 이해하는 핵심 모델입니다.

```mermaid
flowchart LR
    A["원본 DataFrame"] --> B1["Split: 그룹 A"]
    A --> B2["Split: 그룹 B"]
    A --> B3["Split: 그룹 C"]
    B1 --> C1["Apply: sum / mean / transform"]
    B2 --> C2["Apply: sum / mean / transform"]
    B3 --> C3["Apply: sum / mean / transform"]
    C1 --> D["Combine: 결과 DataFrame/Series"]
    C2 --> D
    C3 --> D
```

1. **Split(분할)**: 지정한 키(컬럼, 인덱스 레벨, 배열, 함수 등)의 값에 따라 데이터를 여러 그룹으로 나눕니다.
2. **Apply(적용)**: 각 그룹에 독립적으로 연산을 수행합니다. 연산은 크게 **집계(Aggregation)**, **변환(Transformation)**, **필터링(Filtration)** 세 가지 유형으로 나뉩니다.
3. **Combine(결합)**: 각 그룹에서 산출된 결과를 하나의 `DataFrame`이나 `Series`로 다시 합칩니다.

| 메서드 | 입력 → 출력 크기 | 주요 용도 | 대표 예시 |
| :--- | :--- | :--- | :--- |
| `agg()` / `aggregate()` | 그룹당 N행 → 그룹당 1행 | 요약 통계, 다중 지표 집계 | 카테고리별 매출 합계·평균·건수 |
| `transform()` | 그룹당 N행 → 원본과 동일한 N행 | 그룹 기준 정규화, 결측치 대체, 비중 계산 | 부서 평균 대비 개인 급여 차이 |
| `filter()` | 그룹 단위 참/거짓 판별 → 조건 만족 그룹의 원본 행 | 이상 그룹·표본 부족 그룹 제거 | 주문 건수가 5건 이상인 고객만 유지 |
| `apply()` | 그룹 DataFrame → 자유 형식(스칼라/Series/DataFrame) | 복합 로직(상위 N개, 가중 평균 등) | 카테고리별 매출 상위 2개 상품 추출 |

> [!TIP]
> Pandas의 `groupby()`는 **지연 평가(Lazy Evaluation)** 방식을 사용합니다. `df.groupby("category")`를 호출하는 시점에는 그룹 객체(`DataFrameGroupBy`)만 생성되며, 실제 분할과 연산은 `sum()`, `agg()`, `transform()` 같은 메서드를 호출할 때 수행됩니다.

---

## 12.2 `groupby()` 기본과 그룹 객체 탐색

먼저 이 장의 실습에서 공통으로 사용할 커머스 주문 데이터를 만들어 보겠습니다.

```python
import numpy as np
import pandas as pd

orders = pd.DataFrame(
    {
        "order_id": range(1001, 1013),
        "region": ["서울", "서울", "부산", "부산", "서울", "대구", "부산", "대구", "서울", "대구", "부산", None],
        "category": pd.Categorical(
            ["전자", "패션", "전자", "식품", "전자", "패션", "전자", "식품", "식품", "전자", "패션", "전자"],
            categories=["전자", "패션", "식품", "도서"],  # '도서'는 데이터에 없는 미관측 범주
        ),
        "channel": ["앱", "웹", "앱", "앱", "웹", "웹", "앱", "앱", "웹", "앱", "웹", "앱"],
        "qty": [1, 3, 2, 5, 1, 2, 4, 3, 2, 1, 2, 1],
        "amount": [120000, 85000, 240000, 45000, 150000, 90000, 480000, 30000, np.nan, 110000, 75000, 95000],
    }
)

print(orders.head())
```

### 기본 그룹 생성과 주요 옵션

`groupby()`에서 실무적으로 반드시 알아두어야 할 주요 매개변수는 다음과 같습니다.

```python
grouped = orders.groupby("region", dropna=False, sort=True)

# 생성된 그룹 키와 각 그룹의 인덱스 목록
print("그룹 수:", grouped.ngroups)
print("그룹 키 목록:", list(grouped.groups.keys()))

# 특정 그룹 DataFrame 꺼내기
seoul_df = grouped.get_group("서울")
print("\n[서울 그룹]")
print(seoul_df[["order_id", "category", "amount"]])
```

출력:

```text
그룹 수: 4
그룹 키 목록: ['대구', '부산', '서울', nan]

[서울 그룹]
   order_id category    amount
0      1001       전자  120000.0
1      1002       패션   85000.0
4      1005       전자  150000.0
8      1009       식품       NaN
```

- **`dropna=True`(기본값)**: 그룹 키가 `NaN` 또는 `None`인 행은 기본적으로 집계에서 제외됩니다. 누락된 지역 매출까지 보고 싶다면 반드시 `dropna=False`를 명시해야 합니다.
- **`as_index=True`(기본값)**: 그룹 키를 결과의 인덱스로 올립니다. SQL 결과처럼 평평한 테이블이 필요하면 `as_index=False`를 사용하거나 마지막에 `.reset_index()`를 호출합니다.
- **`observed=True` (Pandas 2.2+ 권장)**: `Categorical` 컬럼으로 그룹화할 때 기본값 `observed=False`는 데이터에 한 번도 등장하지 않은 범주(`'도서'`)까지 결과에 포함시키며, Pandas 2.2+에서는 `FutureWarning`을 발생시킵니다. 앞으로의 기본 동작에 맞추어 **`observed=True`를 명시하는 습관**을 들이는 것이 좋습니다.

```python
# Categorical 그룹화 시 observed=True 명시
cat_summary = orders.groupby("category", observed=True, as_index=False)["amount"].sum()
print(cat_summary)
```

출력:

```text
  category     amount
0       전자  1195000.0
1       패션   250000.0
2       식품    75000.0
```

### `size()` vs `count()` 차이

초보자가 가장 자주 혼동하는 두 메서드입니다.

```python
region_g = orders.groupby("region", dropna=False)
comparison = pd.DataFrame(
    {
        "size_행수": region_g.size(),
        "amount_count_결측제외": region_g["amount"].count(),
        "amount_sum": region_g["amount"].sum(),
    }
)
print(comparison)
```

출력:

```text
        size_행수  amount_count_결측제외  amount_sum
region                                          
대구              3                    3    230000.0
부산              4                    4    835000.0
서울              4                    3    355000.0
NaN             1                    1     95000.0
```

- **`size()`**: `NaN` 포함 여부와 무관하게 그룹의 **전체 행 수**를 `Series`로 반환합니다.
- **`count()`**: 각 컬럼에서 **결측치(`NaN`, `None`, `NaT`)를 제외한 값의 개수**를 반환합니다.

서울 그룹은 전체 행이 4건이지만 `amount`에 결측치가 1건 있어 `size()`는 4, `count()`는 3으로 다르게 나옵니다.

---

## 12.3 `agg()`와 Named Aggregation

단일 지표가 아니라 여러 컬럼에 대해 서로 다른 집계 함수를 동시에 적용할 때는 `agg()`와 **명명된 집계(Named Aggregation)** 문법을 사용합니다. Pandas 2.2+에서 가장 읽기 쉽고 유지보수하기 좋은 표준 패턴입니다.

```python
# 1) 명명된 집계(Named Aggregation): 출력 컬럼명 = (대상 컬럼, 집계 함수)
summary = (
    orders.groupby(["region", "category"], observed=True, dropna=False)
    .agg(
        order_cnt=("order_id", "count"),
        total_qty=("qty", "sum"),
        total_amount=("amount", "sum"),
        avg_amount=("amount", "mean"),
        max_amount=("amount", "max"),
    )
    .reset_index()
)
print(summary.head(6))
```

출력:

```text
  region category  order_cnt  total_qty  total_amount  avg_amount  max_amount
0     대구       식품          1          3       30000.0     30000.0     30000.0
1     대구       전자          1          1      110000.0    110000.0    110000.0
2     대구       패션          1          2       90000.0     90000.0     90000.0
3     부산       식품          1          5       45000.0     45000.0     45000.0
4     부산       전자          2          6      720000.0    360000.0    480000.0
5     부산       패션          1          2       75000.0     75000.0     75000.0
```

Named Aggregation의 장점은 결과 컬럼이 지저분한 `MultiIndex`로 생성되지 않고, 즉시 `total_amount`, `avg_amount`처럼 깔끔한 단일 레벨 컬럼명으로 반환된다는 점입니다.

### 사용자 정의 집계 함수 적용

내장 함수로 표현할 수 없는 지표는 함수를 직접 작성해 넘길 수 있습니다. 단, 집계 함수는 반드시 **Series를 입력받아 단일 스칼라 값을 반환**해야 합니다.

```python
def iqr(series: pd.Series) -> float:
    """결측치를 제외한 사분위 범위(IQR)를 계산합니다."""
    valid = series.dropna()
    if valid.empty:
        return np.nan
    return float(valid.quantile(0.75) - valid.quantile(0.25))

def high_value_ratio(series: pd.Series, threshold: float = 100000) -> float:
    valid = series.dropna()
    if valid.empty:
        return np.nan
    return float((valid >= threshold).mean())

custom_agg = orders.groupby("category", observed=True).agg(
    n_orders=("order_id", "count"),
    amount_median=("amount", "median"),
    amount_iqr=("amount", iqr),
    ratio_over_100k=("amount", lambda s: high_value_ratio(s, threshold=100000)),
)
print(custom_agg)
```

출력:

```text
          n_orders  amount_median  amount_iqr  ratio_over_100k
category                                                      
전자               6       135000.0    117500.0         0.833333
패션               3        85000.0      7500.0         0.000000
식품               2        37500.0      7500.0         0.000000
```

> [!NOTE]
> 문자열 이름(`"sum"`, `"mean"`, `"median"`, `"std"`, `"nunique"`)으로 넘길 수 있는 내장 집계는 Cython 최적화된 경로를 타므로, 동일한 동작의 `lambda` 함수(`lambda s: s.sum()`)보다 수십 배 빠릅니다.

---

## 12.4 `transform()`과 그룹 내 정규화·결측치 대체

`agg()`는 각 그룹을 1행으로 축소하지만, **`transform()`은 원본 DataFrame과 완전히 동일한 인덱스와 행 수를 유지**한 채 그룹별 계산 결과를 각 행에 브로드캐스팅합니다.

대표적인 실무 활용 사례는 다음 세 가지입니다.

1. **그룹 내 결측치 대체(Imputation)**: 전체 평균이 아니라 같은 카테고리·같은 지역의 중앙값으로 채우기
2. **그룹 대비 비중(Share of Group)**: 각 주문이 해당 지역 총매출에서 차지하는 비율
3. **그룹 내 표준화(Z-score Normalization)**: 지역별 가격 수준이 다른 경우 상대적 크기 비교

```python
df = orders.copy()

# 1) 카테고리별 중앙값으로 amount 결측치 대체
cat_median = df.groupby("category", observed=True)["amount"].transform("median")
df["amount_filled"] = df["amount"].fillna(cat_median)

# 2) 카테고리별 총매출 대비 각 주문의 비중(%)
cat_total = df.groupby("category", observed=True)["amount_filled"].transform("sum")
df["cat_share_pct"] = (df["amount_filled"] / cat_total * 100).round(1)

# 3) 카테고리별 Z-score 계산 (ddof=0 사용 시 표본 1건 그룹의 0 나누기 유의)
cat_mean = df.groupby("category", observed=True)["amount_filled"].transform("mean")
cat_std = df.groupby("category", observed=True)["amount_filled"].transform("std").replace(0, np.nan)
df["amount_zscore"] = ((df["amount_filled"] - cat_mean) / cat_std).round(2)

print(df[["order_id", "category", "amount", "amount_filled", "cat_share_pct", "amount_zscore"]].head(9))
```

출력:

```text
   order_id category    amount  amount_filled  cat_share_pct  amount_zscore
0      1001       전자  120000.0       120000.0           10.0          -0.52
1      1002       패션   85000.0        85000.0           34.0           0.22
2      1003       전자  240000.0       240000.0           20.1           0.27
3      1004       식품   45000.0        45000.0           40.0           1.00
4      1005       전자  150000.0       150000.0           12.6          -0.32
5      1006       패션   90000.0        90000.0           36.0           0.87
6      1007       전자  480000.0       480000.0           40.2           1.86
7      1008       식품   30000.0        30000.0           26.7          -1.00
8      1009       식품       NaN        37500.0           33.3           0.00
```

8번 행(`식품`, `amount=NaN`)이 식품 카테고리의 중앙값 `37500.0`으로 자연스럽게 대체되었고, 비중과 Z-score가 원본 행 수 그대로 붙었습니다.

---

## 12.5 `filter()`와 조건부 그룹 필터링

`filter()`는 각 그룹에 boolean을 반환하는 함수를 적용하여, **`True`를 반환한 그룹의 원본 행 전체를 남기고 `False`인 그룹은 제거**합니다.

```python
# 총 주문 금액이 20만원 이상인 카테고리만 유지
active_categories = df.groupby("category", observed=True).filter(
    lambda g: g["amount_filled"].sum() >= 200000
)
print("필터링 전 행 수:", len(df))
print("필터링 후 행 수:", len(active_categories))
print("남은 카테고리:", active_categories["category"].unique().tolist())

# 표본이 3건 이상이고 평균 주문액이 10만원 이상인 지역만 유지
major_regions = df.groupby("region", dropna=True).filter(
    lambda g: (len(g) >= 3) and (g["amount_filled"].mean() >= 100000)
)
print("남은 지역:", major_regions["region"].unique().tolist())
```

출력:

```text
필터링 전 행 수: 12
필터링 후 행 수: 9
남은 카테고리: ['전자', '패션']
남은 지역: ['서울', '부산']
```

> [!TIP]
> 데이터가 수백만 행 이상으로 커지면 `groupby().filter(lambda ...)`는 파이썬 콜백을 그룹마다 실행하므로 느릴 수 있습니다. 조건이 단순한 합계·개수라면 `transform("count") >= 3`으로 boolean 마스크를 만들어 `df[mask]`로 필터링하는 것이 훨씬 빠릅니다.

```python
# 벡터화된 빠른 대안
reg_cnt = df.groupby("region", dropna=False)["order_id"].transform("count")
reg_mean = df.groupby("region", dropna=False)["amount_filled"].transform("mean")
fast_filtered = df[(reg_cnt >= 3) & (reg_mean >= 100000)]
```

---

## 12.6 `apply()`의 동작 원리와 주의사항

`apply()`는 가장 유연한 메서드로, 각 그룹 `DataFrame`을 입력받아 스칼라, `Series`, 또는 새로운 `DataFrame`을 반환할 수 있습니다. 예를 들어 **카테고리별 매출 상위 2개 주문 추출**이나 **가중 평균 계산** 등에 적합합니다.

```python
# Pandas 2.2+에서는 그룹화 키 컬럼을 apply 함수에 포함시킬지 여부를
# include_groups=False로 명시해야 FutureWarning이 발생하지 않습니다.
def weighted_unit_price(g: pd.DataFrame) -> float:
    return float((g["amount_filled"] * g["qty"]).sum() / g["qty"].sum())

w_price = df.groupby("category", observed=True).apply(
    weighted_unit_price,
    include_groups=False,
)
print("[카테고리별 수량 가중 평균 주문액]")
print(w_price.round(1))
```

출력:

```text
[카테고리별 수량 가중 평균 주문액]
category
전자    291363.6
패션     83571.4
식품     37500.0
dtype: float64
```

> [!WARNING]
> **Pandas 2.2+ `include_groups` 경고**  
> Pandas 2.2부터 `groupby().apply(func)`에서 `include_groups`를 생략하면 `DeprecationWarning`이 발생합니다. 향후 Pandas 3.0에서는 `include_groups=False`가 기본값이 되므로, 그룹 키가 결과에 필요하지 않다면 항상 `include_groups=False`를 명시하고, 필요하면 `group_keys=True`와 함께 인덱스에서 참조하세요.

### 그룹별 상위 N개 행 추출 패턴

그룹별 상위 N개를 뽑을 때는 `apply()`보다 `sort_values()` + `groupby().head(n)` 조합이 훨씬 빠르고 깔끔합니다.

```python
# 권장 패턴: 정렬 후 head(2)
top2_per_cat = (
    df.sort_values("amount_filled", ascending=False)
    .groupby("category", observed=True, group_keys=False)
    .head(2)
    .sort_values(["category", "amount_filled"], ascending=[True, False])
)
print(top2_per_cat[["category", "order_id", "region", "amount_filled"]])
```

출력:

```text
   category  order_id region  amount_filled
6        전자      1007     부산       480000.0
2        전자      1003     부산       240000.0
5        패션      1006     대구        90000.0
1        패션      1002     서울        85000.0
3        식품      1004     부산        45000.0
8        식품      1009     서울        37500.0
```

---

## 12.7 실전 팁과 흔한 실수

1. **비수치형 컬럼 집계 오류 (`numeric_only=True`)**  
   `df.groupby("region").mean()`처럼 문자열 컬럼이 섞여 있는 상태에서 `mean()`이나 `sum()`을 호출하면 Pandas 2.0+에서는 `TypeError`가 발생합니다. 집계할 컬럼을 먼저 선택(`df.groupby("region")[["qty", "amount"]].mean()`)하거나 `numeric_only=True`를 명시하세요.
2. **그룹 키의 `NaN` 누락**  
   데이터 정제 단계에서 결측치를 확인하려면 반드시 `dropna=False` 옵션을 사용하세요. 기본값(`True`)을 그대로 쓰면 합계가 전체 `df["amount"].sum()`과 맞지 않는 원인을 찾기 어렵습니다.
3. **Categorical `observed` 옵션**  
   범주형 컬럼을 그룹 키로 쓸 때는 `observed=True`를 기본 습관으로 두세요. 미관측 범주가 불필요한 0/NaN 행을 만들고 메모리를 낭비하는 것을 막아줍니다.
4. **불필요한 `apply()` 남용**  
   내장 집계(`sum`, `mean`, `median`, `nunique`, `idxmax`)나 `transform()`, `sort_values() + head()`로 해결되는 문제를 `apply(lambda ...)`로 작성하면 성능이 수십 배 떨어집니다. `apply()`는 벡터화하기 어려운 복합 로직에만 마지막 수단으로 사용하세요.

---

## 요약

- `groupby()`는 **Split-Apply-Combine** 패러다임을 지연 평가로 구현한 핵심 분석 도구입니다.
- `size()`는 `NaN` 포함 전체 행 수, `count()`는 결측치를 제외한 값의 개수를 반환합니다.
- `agg()`의 **Named Aggregation**(`컬럼명=(원본, 함수)`)을 사용하면 MultiIndex 없는 깔끔한 요약표를 만들 수 있습니다.
- `transform()`은 원본 인덱스와 길이를 유지하므로 결측치 대체·그룹 비중·Z-score 계산에 최적입니다.
- Pandas 2.2+에서는 `Categorical` 그룹화에 `observed=True`, `apply()`에 `include_groups=False`를 명시하는 것이 안전합니다.

## 연습문제

1. 본문의 `orders` 데이터에서 `channel`별(`앱`, `웹`) 주문 건수(`order_cnt`), 총 수량(`total_qty`), 총 매출(`total_amount`), 평균 매출(`avg_amount`)을 Named Aggregation으로 계산하세요.
2. `orders` 데이터에서 `region`이 결측치인 행을 `'미상'`으로 채운 뒤, 각 `region`별 총 매출 대비 개별 주문의 매출 비중(`region_share_pct`) 컬럼을 `transform()`으로 추가하세요.
3. `region`별로 주문 건수가 4건 이상인 지역만 남기되, `groupby().filter()`를 사용한 방법과 `transform("count")`를 사용한 방법 두 가지로 구현하고 결과가 동일함을 확인하세요.
4. 각 `channel`에서 매출액(`amount`)이 가장 큰 주문의 `order_id`와 `category`, `amount`를 추출하세요. (`idxmax()` 또는 `sort_values() + head(1)` 활용)

---

[◀ 이전: 11장. 문자열·범주형·날짜시간 처리](ch11-문자열_범주형_날짜시간처리.md) | [📖 목차](00-목차.md) | [다음: 13장. 데이터 결합: merge·join·concat ▶](ch13-데이터결합_merge_join_concat.md)
