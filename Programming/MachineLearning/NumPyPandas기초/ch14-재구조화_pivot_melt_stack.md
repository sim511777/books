# 14장. 재구조화: pivot·melt·stack

[◀ 이전: 13장. 데이터 결합: merge·join·concat](ch13-데이터결합_merge_join_concat.md) | [📖 목차](00-목차.md) | [다음: 15장. 시계열 분석과 리샘플링·윈도우 함수 ▶](ch15-시계열분석과리샘플링_윈도우함수.md)

---

보고서를 만들 때는 행에 지역, 열에 월이 놓인 **넓은(Wide) 표**가 한눈에 들어오지만, 시각화 라이브러리(Seaborn, Plotly)나 머신러닝 파이프라인, `groupby()` 연산에는 모든 관측치가 한 행씩 기록된 **긴(Long) 표**가 훨씬 유리합니다. 이 장에서는 데이터를 자유자재로 접고 펼치는 핵심 도구인 **`pivot()`, `pivot_table()`, `crosstab()`, `melt()`, `stack()`, `unstack()`, `explode()`**를 살펴봅니다.

---

## 14.1 Wide 포맷과 Long 포맷(Tidy Data)

```mermaid
flowchart LR
    W["Wide 포맷\n(보고서·엑셀 친화적)\n월별 컬럼이 가로로 확장"] -- "melt() / stack()" --> L["Long 포맷 (Tidy Data)\n(분석·시각화 친화적)\n변수명·값 컬럼으로 세로 확장"]
    L -- "pivot() / pivot_table() / unstack()" --> W
```

| 구분 | Wide 포맷 | Long 포맷 (Tidy Data) |
| :--- | :--- | :--- |
| 구조 | 하나의 개체(지역·상품)가 1행, 시점/항목이 여러 열 | 각 행이 하나의 관측치(`지역, 월, 매출`) |
| 장점 | 사람이 읽고 비교하기 쉬움, 엑셀 보고서용 | `groupby()`, 필터링, Seaborn 시각화, DB 적재 용이 |
| 변환 도구 | `pivot()`, `pivot_table()`, `unstack()`, `crosstab()` | `melt()`, `stack()`, `wide_to_long()` |

---

## 14.2 `pivot()` vs `pivot_table()`

먼저 이 장에서 사용할 커머스 월별 매출 데이터를 준비합니다.

```python
import pandas as pd

sales = pd.DataFrame(
    {
        "region": ["서울", "서울", "서울", "부산", "부산", "대구"],
        "month": ["2026-01", "2026-02", "2026-01", "2026-01", "2026-02", "2026-01"],
        "category": ["전자", "전자", "패션", "전자", "전자", "패션"],
        "amount": [120, 150, 80, 90, 110, 60],
        "qty": [1, 2, 3, 1, 1, 2],
    }
)
```

### `pivot()`: 중복 키가 없을 때의 단순 재배치

`(index, columns)` 조합이 **유일(unique)**하다면 집계 없이 값만 그대로 배치하는 `pivot()`을 사용합니다.

```python
# (region, month, category)는 중복이 없으므로 pivot 가능
pivoted = sales.pivot(index=["region", "category"], columns="month", values="amount")
print(pivoted)
```

출력:

```text
month            2026-01  2026-02
region category                  
대구     패션           60.0      NaN
부산     전자           90.0    110.0
서울     전자          120.0    150.0
       패션           80.0      NaN
```

반면 `index="region", columns="month"`처럼 `("서울", "2026-01")`이 두 행 이상 존재하는 상태로 `pivot()`을 호출하면 `ValueError: Index contains duplicate entries, cannot reshape` 오류가 발생합니다.

### `pivot_table()`: 집계와 합계 행/열까지 지원하는 실전 도구

중복 키가 있을 때는 집계 함수(`aggfunc`)를 함께 지정하는 `pivot_table()`을 사용합니다.

```python
pt = pd.pivot_table(
    sales,
    index="region",
    columns="month",
    values="amount",
    aggfunc="sum",
    fill_value=0,
    margins=True,          # 전체 합계 행/열 추가
    margins_name="합계",
    observed=True,         # Categorical 컬럼 포함 시 Pandas 2.2+ 권장
)
print(pt)
```

출력:

```text
month   2026-01  2026-02   합계
region                       
대구           60        0   60
부산           90      110  200
서울          200      150  350
합계          350      260  610
```

여러 집계 함수를 동시에 걸 수도 있습니다. 이때 `columns`에 `MultiIndex`가 생성되며, `pt.columns = [f"{a}_{b}" for a, b in pt.columns]`처럼 평탄화하면 다루기 편합니다.

---

## 14.3 `pd.crosstab()`으로 교차표와 비율 계산

범주형 변수 간의 빈도수나 비율을 빠르게 확인할 때는 `pd.crosstab()`이 `pivot_table()`보다 훨씬 간결합니다.

```python
# 빈도수 교차표
print("[지역 × 카테고리 건수]")
print(pd.crosstab(sales["region"], sales["category"], margins=True, margins_name="합계"))

# 행 기준 비율(normalize='index') 계산
print("\n[지역 내 카테고리 비중(%)]")
ct_pct = pd.crosstab(sales["region"], sales["category"], normalize="index").mul(100).round(1)
print(ct_pct)
```

출력:

```text
[지역 × 카테고리 건수]
category  전자  패션  합계
region              
대구         0   1   1
부산         2   0   2
서울         2   1   3
합계         4   2   6

[지역 내 카테고리 비중(%)]
category     전자     패션
region                
대구          0.0  100.0
부산        100.0    0.0
서울         66.7   33.3
```

`normalize` 옵션은 `"all"`(전체 대비), `"index"`(행 대비), `"columns"`(열 대비) 세 가지를 지원합니다.

---

## 14.4 `melt()`로 Wide에서 Long으로 변환

외부에서 받은 월별 매출 엑셀 시트처럼 열 이름이 값(월)인 Wide 데이터를 분석 가능한 Long 포맷으로 펼칠 때 `melt()`를 사용합니다.

```python
wide_df = pd.DataFrame(
    {
        "region": ["서울", "부산", "대구"],
        "2026-01": [200, 90, 60],
        "2026-02": [150, 110, 0],
        "2026-03": [180, 130, 75],
    }
)

long_df = wide_df.melt(
    id_vars=["region"],                           # 고정할 식별자 컬럼
    value_vars=["2026-01", "2026-02", "2026-03"], # 세로로 녹일 컬럼(생략 시 나머지 전부)
    var_name="month",                             # 기존 컬럼명이 들어갈 이름
    value_name="amount",                          # 값이 들어갈 이름
)
print(long_df.sort_values(["region", "month"]).reset_index(drop=True))
```

출력:

```text
  region    month  amount
0     대구  2026-01      60
1     대구  2026-02       0
2     대구  2026-03      75
3     부산  2026-01      90
4     부산  2026-02     110
5     부산  2026-03     130
6     서울  2026-01     200
7     서울  2026-02     150
8     서울  2026-03     180
```

---

## 14.5 `stack()`과 `unstack()`

`stack()`과 `unstack()`은 **`MultiIndex`를 기준으로 열을 행으로(stack), 행을 열로(unstack) 회전**시킵니다.

```python
summary = sales.groupby(["region", "category"])[["amount", "qty"]].sum()
print("[원본 MultiIndex 요약]")
print(summary)

# unstack: 인덱스 레벨('category')을 컬럼으로 올림
unstacked = summary.unstack(level="category", fill_value=0)
print("\n[unstack(level='category')]")
print(unstacked)

# stack: 컬럼 레벨을 인덱스로 내림
# Pandas 2.2+에서는 향후 기본 동작인 future_stack=True 사용 권장
stacked = unstacked.stack(level="category", future_stack=True)
print("\n[stack(level='category', future_stack=True)]")
print(stacked)
```

출력:

```text
[원본 MultiIndex 요약]
                 amount  qty
region category             
대구     패션            60    2
부산     전자           200    2
서울     전자           270    3
       패션            80    3

[unstack(level='category')]
         amount     qty   
category     전자  패션  전자 패션
region                    
대구            0  60   0  2
부산          200   0   2  0
서울          270  80   3  3

[stack(level='category', future_stack=True)]
                 amount  qty
region category             
대구     전자             0    0
       패션            60    2
부산     전자           200    2
       패션             0    0
서울     전자           270    3
       패션            80    3
```

> [!NOTE]
> **Pandas 2.2+ `future_stack=True`**  
> Pandas 2.1부터 기존 `stack()`의 결측치 자동 제거(`dropna=True`) 동작이 deprecated 예정이며, Pandas 3.0에서는 `future_stack=True`의 동작(정렬/결측치 유지)이 기본값이 됩니다. 새 코드에서는 `future_stack=True`를 명시해 경고 없이 안정적으로 동작하게 작성하세요.

---

## 14.6 리스트·딕셔너리 컬럼 풀기: `explode()`와 `json_normalize()`

API 응답이나 로그 데이터에는 한 셀 안에 태그 리스트나 중첩 JSON이 들어있는 경우가 많습니다.

```python
# 1) explode(): 리스트 컬럼을 행 단위로 펼침
tagged = pd.DataFrame(
    {
        "order_id": [1, 2, 3],
        "tags": [["무료배송", "특가"], ["신상품"], []],
    }
)
print("[explode 결과]")
print(tagged.explode("tags", ignore_index=True))

# 2) json_normalize(): 중첩 딕셔너리 리스트를 평평한 DataFrame으로 변환
payload = [
    {"order_id": 1, "customer": {"name": "김민수", "tier": "VIP"}, "items": [{"sku": "A1", "price": 10000}]},
    {"order_id": 2, "customer": {"name": "이서연", "tier": "일반"}, "items": [{"sku": "B2", "price": 20000}]},
]
flat = pd.json_normalize(
    payload,
    record_path="items",
    meta=["order_id", ["customer", "name"], ["customer", "tier"]],
    sep="_",
)
print("\n[json_normalize 결과]")
print(flat)
```

출력:

```text
[explode 결과]
   order_id  tags
0         1  무료배송
1         1    특가
2         2   신상품
3         3   NaN

[json_normalize 결과]
  sku  price order_id customer_name customer_tier
0  A1  10000        1           김민수           VIP
1  B2  20000        2           이서연            일반
```

---

## 14.7 실전 팁과 흔한 실수

1. **`pivot()` 중복 키 `ValueError`**  
   중복이 발생할 수 있는 운영 데이터에서는 `pivot()` 대신 `pivot_table(..., aggfunc="sum")`을 쓰거나 사전에 `groupby().sum()`으로 유일성을 보장하세요.
2. **`MultiIndex` 컬럼 처리**  
   `pivot_table`에 여러 `values`나 여러 `aggfunc`를 넘기면 컬럼이 2단 `MultiIndex`가 됩니다. 이후 `merge()`나 파일 저장이 번거로워지므로 필요 시 다음과 같이 평탄화하세요.
   ```python
   pt.columns = ["_".join(map(str, col)).strip("_") for col in pt.columns.to_flat_index()]
   ```
3. **`melt()` 전 불필요한 컬럼 포함 주의**  
   `value_vars`를 생략하면 `id_vars`를 제외한 **모든** 컬럼(합계 컬럼, 메모 컬럼 포함)이 함께 녹아 버립니다. 실무에서는 `value_vars`를 명시하거나 대상 컬럼만 먼저 슬라이싱하세요.
4. **`explode()` 후 빈 리스트 행**  
   `[]`가 포함된 행은 `NaN`으로 남습니다. 태그별 집계 시 `.dropna(subset=["tags"])` 또는 `value_counts()`의 기본 `dropna=True` 동작을 고려하세요.

---

## 요약

- 분석·시각화에는 **Long 포맷(Tidy Data)**, 보고서에는 **Wide 포맷**이 적합합니다.
- 중복 없는 재배치는 `pivot()`, 집계·합계 행/열(`margins=True`)이 필요하면 `pivot_table()`, 범주형 빈도/비율은 `pd.crosstab()`을 사용합니다.
- Wide → Long 변환은 `melt()`, `MultiIndex` 축 회전은 `stack(future_stack=True)` / `unstack()`이 표준입니다.
- 리스트형 셀은 `explode()`, 중첩 JSON 응답은 `pd.json_normalize()`로 손쉽게 테이블화할 수 있습니다.

## 연습문제

1. 본문의 `sales` 데이터에서 `region` × `category` 기준으로 `amount`의 합계(`sum`)와 `qty`의 합계(`sum`)를 동시에 보여주는 `pivot_table()`을 만들고, `MultiIndex` 컬럼을 단일 문자열 컬럼으로 평탄화하세요.
2. `wide_df`를 `melt()`로 변환한 뒤, 각 `region`별 1~3월 평균 매출과 최댓값 월을 `groupby()`로 구하세요.
3. `pd.crosstab()`으로 `sales`의 `region` × `month` 매출액 가중 교차표(`values=sales["amount"], aggfunc="sum"`)를 만들고, 열 기준 비중(`normalize="columns"`)을 계산하세요.
4. 본문의 `tagged` DataFrame을 `explode()`한 뒤, 태그별 등장 횟수를 집계하세요. (단, 빈 리스트 `[]`로 인해 생긴 `NaN`은 제외하세요.)

---

[◀ 이전: 13장. 데이터 결합: merge·join·concat](ch13-데이터결합_merge_join_concat.md) | [📖 목차](00-목차.md) | [다음: 15장. 시계열 분석과 리샘플링·윈도우 함수 ▶](ch15-시계열분석과리샘플링_윈도우함수.md)
