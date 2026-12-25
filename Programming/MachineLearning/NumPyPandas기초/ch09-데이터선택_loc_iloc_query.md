# 9장. 데이터 선택: loc, iloc, query

[◀ 이전: 8장. 데이터 입출력: CSV, Parquet, SQL, Excel](ch08-데이터입출력_CSV_Parquet_SQL_Excel.md) | [📖 목차](00-목차.md) | [다음: 10장. 결측치와 중복, 데이터 타입 정제 ▶](ch10-결측치와중복_데이터타입정제.md)

DataFrame에서 원하는 행과 열을 정확하고 안전하게 꺼내는 능력은 Pandas 코드의 가독성과 버그 방지 수준을 결정합니다. Pandas는 대괄호 `[]`, 레이블 기반 `.loc`, 위치 기반 `.iloc`, 표현식 기반 `.query()`, 단일 스칼라 전용 `.at`/`.iat` 등 여러 인덱싱 도구를 제공합니다. 각 도구의 규칙이 미묘하게 다르기 때문에 **언제 무엇을 써야 하는지** 명확히 정리해 두어야 합니다.

이 장에서는 실무에서 가장 자주 발생하는 슬라이싱 혼동, 불리언 필터링, 다중 조건식, 그리고 `SettingWithCopyWarning`과 Copy-on-Write(CoW)까지 한 번에 정리합니다.

---

## 9.1 실습용 DataFrame 준비

```python
import pandas as pd

orders = pd.DataFrame(
    {
        "customer": ["김민수", "이서연", "박지훈", "최유진", "정현우", "한지민"],
        "region": ["서울", "부산", "서울", "대구", "부산", "서울"],
        "category": ["전자", "도서", "식품", "전자", "도서", "전자"],
        "amount": [320000, 45000, 68000, 185000, 92000, 540000],
        "status": ["완료", "완료", "취소", "완료", "배송중", "완료"],
    },
    index=["O101", "O102", "O103", "O104", "O105", "O106"],
)

print(orders)
```

실행 결과:

```text
     customer region category  amount status
O101      김민수     서울       전자  320000     완료
O102      이서연     부산       도서   45000     완료
O103      박지훈     서울       식품   68000     취소
O104      최유진     대구       전자  185000     완료
O105      정현우     부산       도서   92000    배송중
O106      한지민     서울       전자  540000     완료
```

---

## 9.2 기본 `[]` 인덱싱의 한계와 역할

대괄호 `[]`는 **편의용 단축 문법**입니다. 동작 방식이 입력 타입에 따라 달라집니다.

- **문자열 1개**: 해당 열을 `Series`로 반환 → `orders["amount"]`
- **문자열 리스트**: 여러 열을 `DataFrame`으로 반환 → `orders[["customer", "amount"]]`
- **슬라이스 / 불리언 배열**: **행** 기준으로 선택 → `orders[orders["amount"] >= 100_000]`

이처럼 열과 행을 모두 받기 때문에 코드가 길어지면 혼란스럽고, 행과 열을 동시에 선택할 수 없습니다. 따라서 **실무 코드에서는 열 선택이나 단순 불리언 필터링을 제외하면 `.loc`와 `.iloc`를 명시적으로 사용하는 것이 원칙**입니다.

---

## 9.3 `.loc` (레이블 기반) vs `.iloc` (정수 위치 기반)

| 구분 | `.loc[행, 열]` | `.iloc[행, 열]` |
| :--- | :--- | :--- |
| 기준 | 인덱스·컬럼 **레이블(이름)** | 0부터 시작하는 **정수 위치** |
| 슬라이싱 끝값 | **포함 (Inclusive)** | **미포함 (Exclusive)** |
| 불리언 배열 | 지원 (인덱스 정렬 주의) | NumPy 배열/리스트만 안정적 |
| 주요 용도 | 조건 필터링, 명시적 컬럼/행 선택 및 대입 | 상위 N행, 하위 N행, 위치 기반 샘플링 |

### `.loc` 사용 예제

```python
# 단일 행 (Series 반환)
print(orders.loc["O102"])

# 슬라이싱: 끝 레이블 "O104" 포함!
print("\n[.loc 슬라이싱]")
print(orders.loc["O102":"O104", ["customer", "amount"]])

# 불리언 조건 + 열 선택 동시 수행 (가장 권장되는 패턴)
print("\n[.loc 조건 필터 + 열 선택]")
print(orders.loc[orders["status"] == "완료", ["customer", "category", "amount"]])
```

실행 결과:

```text
customer    이서연
region       부산
category     도서
amount      45000
status       완료
Name: O102, dtype: object

[.loc 슬라이싱]
     customer  amount
O102      이서연   45000
O103      박지훈   68000
O104      최유진  185000

[.loc 조건 필터 + 열 선택]
     customer category  amount
O101      김민수       전자  320000
O102      이서연       도서   45000
O104      최유진       전자  185000
O106      한지민       전자  540000
```

### `.iloc` 사용 예제

```python
# 첫 3행, 앞 3열 (끝 인덱스 3 미포함)
print(orders.iloc[0:3, 0:3])

# 마지막 2행, 특정 열 위치(0번, 3번)
print("\n[마지막 2행]")
print(orders.iloc[-2:, [0, 3]])
```

실행 결과:

```text
     customer region category
O101      김민수     서울       전자
O102      이서연     부산       도서
O103      박지훈     서울       식품

[마지막 2행]
     customer  amount
O105      정현우   92000
O106      한지민  540000
```

> [!WARNING]
> **정수 인덱스 DataFrame에서의 주의점**: 인덱스가 `0, 1, 2...`가 아니라 `10, 20, 30` 같은 정수일 때, `df.loc[10]`은 레이블 `10`(첫 번째 행)을 찾고 `df.iloc[10]`은 11번째 행을 찾다 `IndexError`가 발생합니다. 또한 Pandas 2.2+에서는 `s[0]` 같은 모호한 정수 인덱싱을 지양하고 `.iloc[0]` 또는 `.loc[0]`을 명시하도록 권장합니다.

---

## 9.4 복합 불리언 필터링과 헬퍼 메서드

조건이 여러 개일 때는 파이썬 예약어 `and`, `or`, `not`이 아니라 **비트 연산자 `&`, `|`, `~`**를 사용해야 하며, 연산자 우선순위 때문에 **각 조건을 반드시 소괄호 `()`로 감싸야** 합니다.

```python
cond_region = orders["region"].isin(["서울", "대구"])
cond_amount = orders["amount"].between(100_000, 400_000)  # 양 끝 포함
cond_not_cancel = orders["status"] != "취소"

filtered = orders.loc[
    cond_region & cond_amount & cond_not_cancel,
    ["customer", "region", "amount", "status"],
]
print(filtered)
```

실행 결과:

```text
     customer region  amount status
O101      김민수     서울  320000     완료
O104      최유진     대구  185000     완료
```

유용한 필터링 헬퍼 메서드를 함께 기억해 두면 조건식이 훨씬 깔끔해집니다.

- **`s.isin([...])`**: 여러 값 중 하나에 속하는지 검사 (`== "A" | == "B"` 대체)
- **`s.between(low, high, inclusive="both")`**: 범위 조건 검사 (`"both"`, `"left"`, `"right"`, `"neither"`)
- **`s.isna()` / `s.notna()`**: 결측치 여부 검사
- **`df.nlargest(n, "col")` / `df.nsmallest(n, "col")`**: 전체 정렬 없이 상위/하위 N행 빠르게 추출

```python
# 매출 상위 3건 추출
print(orders.nlargest(3, "amount")[["customer", "amount"]])
```

---

## 9.5 `.query()`로 가독성 높은 필터링 작성하기

조건이 길어지거나 메서드 체이닝(`.pipe`, `.assign`, `.groupby`) 중간에 필터링을 넣을 때는 `.query()`가 매우 읽기 좋습니다.

```python
min_amt = 100_000
target_regions = ["서울", "대구"]

# 외부 변수는 @ 접두사로 참조
result = orders.query(
    "region in @target_regions and amount >= @min_amt and status == '완료'"
)
print(result)
```

실행 결과:

```text
     customer region category  amount status
O101      김민수     서울       전자  320000     완료
O104      최유진     대구       전자  185000     완료
```

공백이나 특수문자가 포함된 컬럼명(예: `주문 금액`)은 백틱(`` ` ``)으로 감쌉니다.

```python
# df.query("`주문 금액` >= 100000")
```

> [!TIP]
> **`.query()` 성능과 주의사항**: `.query()`는 내부적으로 `numexpr` 엔진을 활용해 수십만 행 이상의 수치 비교에서 메모리 할당을 줄이고 빨라질 수 있습니다. 다만 소규모 데이터에서는 파싱 오버헤드가 조금 있으므로, **가독성과 체이닝 편의성**을 주된 선택 기준으로 삼으세요.

---

## 9.6 단일 스칼라 접근: `.at`과 `.iat`

반복문이나 특정 셀 1개만 빠르게 읽고 쓸 때는 오버헤드가 적은 `.at`(레이블)과 `.iat`(위치)을 사용합니다.

```python
# 단일 값 읽기
val = orders.at["O101", "amount"]      # 320000
val2 = orders.iat[0, 3]                # 320000

# 단일 값 수정
orders_copy = orders.copy()
orders_copy.at["O103", "status"] = "환불완료"
print(orders_copy.loc["O103", ["customer", "status"]])
```

---

## 9.7 연쇄 인덱싱 함정과 Copy-on-Write (CoW)

Pandas 초중급자가 가장 많이 겪는 버그가 **연쇄 인덱싱(Chained Indexing)**입니다.

```python
# ❌ 나쁜 예: 연쇄 인덱싱 (원본 수정 실패 또는 SettingWithCopyWarning 유발)
# orders[orders["status"] == "배송중"]["amount"] = 99000

# ✅ 좋은 예: 단일 .loc 호출로 조건 필터와 대입을 한 번에 수행
orders_fixed = orders.copy()
orders_fixed.loc[orders_fixed["status"] == "배송중", "amount"] = 99000
print(orders_fixed.loc["O105", ["customer", "amount", "status"]])
```

실행 결과:

```text
customer    정현우
amount      99000
status        배송중
Name: O105, dtype: object
```

> [!IMPORTANT]
> **Pandas 2.x의 Copy-on-Write(CoW)와 3.0 예고**: Pandas 2.2에서는 `pd.options.mode.copy_on_write = True`로 CoW를 활성화할 수 있습니다(Pandas 3.0부터 기본값). CoW가 켜지면 연쇄 인덱싱 `df[cond]["col"] = val`은 조용히 실패하지 않고 예외/경고로 차단되며, 슬라이싱으로 만든 변수 `sub = df.loc[...]`를 수정해도 원본 `df`에 영향을 주지 않는 일관된 동작이 보장됩니다. 어떤 버전에서든 **항상 `df.loc[행조건, 열이름] = 값`** 패턴을 습관화하세요.

---

## 9.8 컬럼 선택 도우미: `.filter()`와 `.select_dtypes()`

컬럼이 수십~수백 개일 때는 이름으로 일일이 나열하기보다 패턴이나 타입으로 선택하는 편이 훨씬 안전합니다.

```python
# 수치형 컬럼만 선택
num_df = orders.select_dtypes(include="number")
print(num_df.columns.tolist())  # ['amount']

# 특정 접두사/정규식 패턴의 컬럼 선택
sub_cols = orders.filter(regex="^(cust|amt|amount)")
print(sub_cols.columns.tolist())  # ['customer', 'amount']
```

---

## 요약

- `[]`는 단순 열 선택과 간단한 행 불리언 필터링에만 사용하고, 행·열 동시 선택이나 값 수정에는 **`.loc` / `.iloc`**를 명시합니다.
- `.loc`는 레이블 기반이며 슬라이싱의 **끝값을 포함**합니다. `.iloc`는 0 기반 정수 위치이며 **끝값을 제외**합니다.
- 복합 불리언 조건에서는 `&`, `|`, `~`와 소괄호 `()`를 사용하고, `.isin()`, `.between()`으로 식을 간결하게 만듭니다.
- `.query()`는 `@변수` 참조와 SQL 비슷한 문법으로 긴 조건식과 메서드 체이닝의 가독성을 크게 높여줍니다.
- 연쇄 인덱싱(`df[cond]["col"] = val`)은 절대 사용하지 말고 항상 **`df.loc[cond, "col"] = val`** 형태로 값을 수정하세요.

---

## 연습문제

1. **조건부 할인 적용**: `orders` DataFrame의 복사본에서 `category`가 `"전자"`이고 `status`가 `"완료"`인 주문에 대해 `amount`를 10% 할인된 값으로 `.loc`를 사용해 한 번에 업데이트하세요.
2. **`.query()` 리팩토링**: 다음 불리언 필터링 코드를 `.query()`로 간결하게 바꾸세요.
   `orders[(orders["region"] != "부산") & (orders["amount"] >= 50000) & (orders["category"].isin(["전자", "식품"]))]`
3. **`.loc` vs `.iloc` 슬라이싱 검증**: 임의의 10행짜리 DataFrame에 정수 인덱스 `[10, 20, 30, ..., 100]`을 부여한 뒤, `.loc[20:40]`과 `.iloc[1:4]`의 결과가 왜 같은 행을 반환하는지 설명하고 코드로 확인하세요.
4. **상위/하위 추출**: `region`이 `"서울"`인 주문 중 금액이 가장 큰 2건의 `customer`와 `amount`만 출력하세요.

[◀ 이전: 8장. 데이터 입출력: CSV, Parquet, SQL, Excel](ch08-데이터입출력_CSV_Parquet_SQL_Excel.md) | [📖 목차](00-목차.md) | [다음: 10장. 결측치와 중복, 데이터 타입 정제 ▶](ch10-결측치와중복_데이터타입정제.md)
