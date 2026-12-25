# 13장. 데이터 결합: merge·join·concat

[◀ 이전: 12장. GroupBy와 집계·변환·필터링](ch12-GroupBy와집계_변환_필터링.md) | [📖 목차](00-목차.md) | [다음: 14장. 재구조화: pivot·melt·stack ▶](ch14-재구조화_pivot_melt_stack.md)

---

현실의 데이터는 단 하나의 완벽한 테이블로 존재하지 않습니다. 커머스 서비스만 해도 주문 내역 테이블, 고객 마스터 테이블, 상품 정보 테이블, 월별 로그 파일이 서로 다른 위치에 흩어져 있습니다. 이 장에서는 Pandas에서 여러 `Series`/`DataFrame`을 안전하고 정확하게 결합하는 핵심 도구인 **`concat()`, `merge()`, `join()`, `merge_asof()`, `merge_ordered()`**를 정리합니다.

---

## 13.1 결합 방식 비교 개요

| 메서드 | 주된 기준 | 대표 사용 상황 | 기본 결합 방식 |
| :--- | :--- | :--- | :--- |
| `pd.concat()` | 축(`axis=0/1`)과 인덱스 | 월별 CSV 이어 붙이기, 동일 행의 파생 컬럼 병합 | `join='outer'` |
| `pd.merge()` | 하나 이상의 키 컬럼(또는 인덱스) | SQL `JOIN`처럼 주문 + 고객 + 상품 결합 | `how='inner'` |
| `df.join()` | 호출자 인덱스(또는 키) + 대상 인덱스 | 인덱스가 정렬된 여러 지표 테이블 결합 | `how='left'` |
| `pd.merge_asof()` | 정렬된 시간/수치 키의 근사 일치 | 체결가와 직전 호가 결합, 센서 로그 매칭 | `direction='backward'` |
| `pd.merge_ordered()` | 정렬된 키 + 결측치 채움 옵션 | 시계열 기준 축 정렬 및 `ffill` 결합 | `how='outer'` |

---

## 13.2 `pd.concat()`으로 수직·수평 연결

`pd.concat()`은 같은 스키마를 가진 데이터를 **아래로 쌓거나(`axis=0`)**, 같은 행 순서의 데이터를 **옆으로 붙일 때(`axis=1`)** 사용합니다.

```python
import pandas as pd

jan = pd.DataFrame({"order_id": [1, 2], "user_id": ["U1", "U2"], "amount": [50000, 30000]})
feb = pd.DataFrame({"order_id": [3, 4], "user_id": ["U3", "U1"], "amount": [70000, 20000]})

# 수직 연결(행 추가): ignore_index=True로 새 0..N-1 인덱스 부여
q1_simple = pd.concat([jan, feb], axis=0, ignore_index=True)
print("[단순 수직 연결]")
print(q1_simple)

# keys 인자로 출처(월)를 MultiIndex로 기록
q1_keyed = pd.concat([jan, feb], keys=["2026-01", "2026-02"], names=["month", "row"])
print("\n[출처 키 포함 수직 연결]")
print(q1_keyed)
```

출력:

```text
[단순 수직 연결]
   order_id user_id  amount
0         1      U1   50000
1         2      U2   30000
2         3      U3   70000
3         4      U1   20000

[출처 키 포함 수직 연결]
             order_id user_id  amount
month   row                          
2026-01 0           1      U1   50000
        1           2      U2   30000
2026-02 0           3      U3   70000
        1           4      U1   20000
```

### 컬럼 구성이 다를 때 `join='inner'` vs `'outer'`

두 데이터프레임의 컬럼이 완전히 일치하지 않으면 기본값 `join='outer'`는 모든 컬럼을 유지하고 없는 값은 `NaN`으로 채웁니다. 공통 컬럼만 남기려면 `join='inner'`를 지정합니다.

```python
mar = pd.DataFrame({"order_id": [5], "user_id": ["U4"], "amount": [45000], "coupon": ["WELCOME"]})
print("[outer]")
print(pd.concat([jan, mar], ignore_index=True, join="outer"))
print("\n[inner]")
print(pd.concat([jan, mar], ignore_index=True, join="inner"))
```

출력:

```text
[outer]
   order_id user_id  amount   coupon
0         1      U1   50000      NaN
1         2      U2   30000      NaN
2         5      U4   45000  WELCOME

[inner]
   order_id user_id  amount
0         1      U1   50000
1         2      U2   30000
2         5      U4   45000
```

> [!TIP]
> 반복문 안에서 `df = pd.concat([df, chunk])`를 매번 호출하면 데이터가 커질수록 O(N²) 복사 비용이 발생합니다. 반드시 리스트에 `chunks.append(chunk)`로 모은 뒤 마지막에 **`pd.concat(chunks, ignore_index=True)`를 한 번만 호출**하세요.

---

## 13.3 `pd.merge()`와 관계형 조인

`pd.merge()`는 SQL의 `JOIN`과 동일한 관계형 결합을 수행합니다. 실무에서는 다음과 같은 주문·고객 테이블을 예로 들어보겠습니다.

```python
orders = pd.DataFrame(
    {
        "order_id": [101, 102, 103, 104],
        "user_id": ["U1", "U2", "U1", "U9"],  # U9는 고객 마스터에 없는 비회원/탈퇴 계정
        "amount": [50000, 30000, 70000, 15000],
    }
)

users = pd.DataFrame(
    {
        "id": ["U1", "U2", "U3"],  # U3는 주문 이력이 없는 신규 가입자
        "name": ["김민수", "이서연", "박지훈"],
        "tier": ["VIP", "일반", "일반"],
    }
)

# 양쪽 컬럼명이 다를 때: left_on / right_on
left_joined = pd.merge(
    orders,
    users,
    left_on="user_id",
    right_on="id",
    how="left",
)
print(left_joined)
```

출력:

```text
   order_id user_id  amount   id name tier
0       101      U1   50000   U1  김민수  VIP
1       102      U2   30000   U2  이서연   일반
2       103      U1   70000   U1  김민수  VIP
3       104      U9   15000  NaN  NaN  NaN
```

### `how` 옵션 비교

| `how` | 보존되는 행 | SQL 대응 | 대표 사례 |
| :--- | :--- | :--- | :--- |
| `'inner'` | 양쪽 모두 키가 일치하는 행 | `INNER JOIN` | 정상 매칭된 주문 분석 |
| `'left'` | 왼쪽 전체 + 오른쪽 일치 행 | `LEFT JOIN` | 전체 주문을 기준으로 고객 정보 붙이기 |
| `'right'` | 오른쪽 전체 + 왼쪽 일치 행 | `RIGHT JOIN` | 전체 고객을 기준으로 주문 정보 붙이기 |
| `'outer'` | 양쪽 모든 행 | `FULL OUTER JOIN` | 누락·불일치 계정 전수 대조 |
| `'cross'` | 모든 행의 데카르트 곱 | `CROSS JOIN` | (날짜 × 지점) 전체 조합 스켈레톤 생성 |

양쪽 테이블에 키 외에 같은 이름의 컬럼(예: `updated_at`, `name`)이 있으면 `suffixes=("_order", "_user")`처럼 의미 있는 접미사를 지정해 기본값(`_x`, `_y`)보다 읽기 쉽게 만들 수 있습니다.

---

## 13.4 조인 무결성 검증: `validate`와 `indicator`

실무 데이터 분석에서 가장 치명적인 버그 중 하나는 **의도치 않은 중복 키로 인해 조인 후 행 수가 뻥튀기(Cardinality Explosion)되어 매출 합계가 두 배로 집계되는 사고**입니다. Pandas `merge()`는 이를 원천 차단하는 `validate`와 `indicator` 옵션을 제공합니다.

```python
# orders(여러 건)와 users(고객당 1건)는 many-to-one 관계여야 함
checked = pd.merge(
    orders,
    users.rename(columns={"id": "user_id"}),
    on="user_id",
    how="outer",
    validate="many_to_one",  # '1:1', '1:m', 'm:1', 'm:m' 축약형도 가능
    indicator=True,          # '_merge' 컬럼에 출처 표시
)
print(checked)
print("\n[매칭 상태 요약]")
print(checked["_merge"].value_counts())
```

출력:

```text
   order_id user_id   amount name tier      _merge
0     101.0      U1  50000.0  김민수  VIP        both
1     103.0      U1  70000.0  김민수  VIP        both
2     102.0      U2  30000.0  이서연   일반        both
3     104.0      U9  15000.0  NaN  NaN   left_only
4       NaN      U3      NaN  박지훈   일반  right_only

[매칭 상태 요약]
_merge
both          3
left_only     1
right_only    1
Name: count, dtype: int64
```

- `users`에 `user_id="U1"`이 중복으로 들어있다면 `validate="many_to_one"`이 즉시 `MergeError`를 발생시켜 조용한 합계 왜곡을 막아줍니다.
- `indicator=True`로 생성된 `_merge` 컬럼을 보면 `left_only`(비회원/탈퇴 주문)와 `right_only`(미구매 가입자)를 한눈에 추출해 데이터 정합성을 점검할 수 있습니다.

> [!IMPORTANT]
> 프로덕션 파이프라인이나 정산 리포트 코드에서는 **`merge()`를 호출할 때 항상 `validate`를 명시**하고, 조인 전후 `len(result)`와 핵심 금액 컬럼의 `.sum()`을 검증(assert)하는 습관을 들이세요.

---

## 13.5 인덱스 기반 결합: `DataFrame.join()`

이미 두 테이블이 동일한 의미의 인덱스(예: `user_id`, `date`)를 가지고 있다면 `df.join()`이 `pd.merge()`보다 간결합니다. 특히 **3개 이상의 DataFrame을 인덱스로 한 번에 붙일 때** 매우 유용합니다.

```python
sales_by_user = pd.DataFrame({"sales": [120000, 30000]}, index=pd.Index(["U1", "U2"], name="user_id"))
visits_by_user = pd.DataFrame({"visits": [15, 4, 2]}, index=pd.Index(["U1", "U2", "U3"], name="user_id"))
refunds_by_user = pd.DataFrame({"refunds": [10000]}, index=pd.Index(["U1"], name="user_id"))

user_profile = visits_by_user.join([sales_by_user, refunds_by_user], how="left").fillna(0)
print(user_profile)
```

출력:

```text
         visits     sales  refunds
user_id                           
U1           15  120000.0  10000.0
U2            4   30000.0      0.0
U3            2       0.0      0.0
```

`join()`은 기본값이 `how="left"`인 반면 `merge()`는 `how="inner"`라는 점을 항상 기억하세요.

---

## 13.6 시계열·정렬 데이터 근사 결합: `merge_asof()`와 `merge_ordered()`

금융 체결가와 호가, 앱 이벤트 로그와 직전 광고 노출, 센서 측정값 결합처럼 **타임스탬프가 정확히 일치하지 않고 "직전 값(as-of)"을 찾아야 하는 경우**에는 `pd.merge_asof()`를 사용합니다.

```python
trades = pd.DataFrame(
    {
        "ts": pd.to_datetime(["2026-03-01 09:00:05", "2026-03-01 09:00:12", "2026-03-01 09:00:25"]),
        "ticker": ["A", "A", "A"],
        "trade_price": [10100, 10150, 10200],
    }
)

quotes = pd.DataFrame(
    {
        "ts": pd.to_datetime(["2026-03-01 09:00:01", "2026-03-01 09:00:10", "2026-03-01 09:00:18"]),
        "ticker": ["A", "A", "A"],
        "bid": [10050, 10100, 10180],
    }
)

# 양쪽 모두 기준 키(ts) 기준 오름차순 정렬 필수
matched = pd.merge_asof(
    trades.sort_values("ts"),
    quotes.sort_values("ts"),
    on="ts",
    by="ticker",                           # 종목코드가 정확히 일치하는 그룹 내에서 탐색
    direction="backward",                  # 직전(<=) 값 매칭 ('forward', 'nearest'도 가능)
    tolerance=pd.Timedelta("10s"),         # 10초 초과 차이는 매칭하지 않음
)
print(matched)
```

출력:

```text
                   ts ticker  trade_price    bid
0 2026-03-01 09:00:05      A        10100  10050
1 2026-03-01 09:00:12      A        10150  10100
2 2026-03-01 09:00:25      A        10200  10180
```

- `direction="backward"`는 각 거래 시점보다 같거나 이전인 가장 가까운 호가를 찾습니다. 미래 데이터 참조(Data Leakage)를 막기 위해 백테스트·피처 엔지니어링에서 가장 안전합니다.
- `tolerance`를 지정하면 너무 오래된 과거 데이터가 잘못 붙는 일을 방지할 수 있습니다.

`pd.merge_ordered()`는 두 정렬된 시계열을 `outer` 결합한 뒤 `fill_method="ffill"`로 빈 시점을 직전 값으로 채워줄 때 편리합니다.

```python
ordered = pd.merge_ordered(trades[["ts", "trade_price"]], quotes[["ts", "bid"]], on="ts", fill_method="ffill")
print(ordered)
```

---

## 13.7 실전 팁과 흔한 실수

1. **조인 키의 dtype 불일치**  
   한쪽은 `int64`(`101`)이고 다른 쪽은 `object`/`str`(`"101"`)이면 `ValueError: You are trying to merge on object and int64 columns`가 발생합니다. 조인 전에 `.astype("string")`이나 `pd.to_numeric()`으로 키 타입을 통일하세요.
2. **앞뒤 공백과 대소문자 차이**  
   `"U1"`과 `"U1 "`은 서로 다른 키입니다. 문자열 키는 조인 전 `.str.strip().str.upper()`로 정규화하세요.
3. **`merge_asof()` 정렬 누락**  
   `on` 키가 오름차순 정렬되어 있지 않으면 `ValueError: left keys must be sorted` 오류가 발생합니다. `by` 그룹 내에서도 전체 DataFrame이 `on` 기준으로 정렬되어 있어야 합니다.
4. **의도치 않은 `NaN` 키 매칭**  
   Pandas의 `merge()`는 SQL과 달리 **`NaN`과 `NaN`을 서로 같은 키로 취급하여 매칭**합니다! 조인 키에 결측치가 많다면 거대한 카테시안 곱이 발생해 메모리가 폭주할 수 있으므로, 조인 전 키 컬럼의 결측치를 먼저 제거하거나 분리 처리하세요.

---

## 요약

- 동일 스키마 결합은 `pd.concat()`, 관계형 키 결합은 `pd.merge()`, 다중 인덱스 결합은 `df.join()`, 정렬된 시계열 근사 결합은 `pd.merge_asof()`를 사용합니다.
- `merge()`의 **`validate`** 옵션으로 중복 키에 의한 행 폭발을 예방하고, **`indicator=True`**로 매칭 누락(`left_only`/`right_only`)을 점검하세요.
- 반복문 내 `concat()` 호출을 피하고 리스트에 모은 뒤 한 번만 결합하세요.
- Pandas `merge()`는 `NaN` 키끼리도 매칭되므로 조인 전 키 컬럼의 결측치와 dtype, 공백을 반드시 점검해야 합니다.

## 연습문제

1. 본문의 `orders`와 `users` 데이터를 `inner`, `left`, `outer` 방식으로 각각 결합하고, 각 결과의 행 수와 `amount` 총합이 어떻게 달라지는지 비교하세요.
2. `users`에 `id="U1"` 행을 하나 더 추가한 뒤 `pd.merge(..., validate="many_to_one")`를 실행하여 `MergeError`가 발생하는 것을 확인하고, 중복 제거(`drop_duplicates`) 후 정상 실행되도록 수정하세요.
3. 주문 시각(`order_ts`)과 환율 고시 시각(`rate_ts`) 두 DataFrame을 만들어, 각 주문 시점의 직전 환율을 `pd.merge_asof()`(`direction="backward"`)로 결합하세요.
4. `pd.concat()`에 `keys`와 `names`를 활용해 3개의 월별 DataFrame을 합치고, `reset_index(level="month")`로 `month` 컬럼이 일반 컬럼으로 내려오도록 변환하세요.

---

[◀ 이전: 12장. GroupBy와 집계·변환·필터링](ch12-GroupBy와집계_변환_필터링.md) | [📖 목차](00-목차.md) | [다음: 14장. 재구조화: pivot·melt·stack ▶](ch14-재구조화_pivot_melt_stack.md)
