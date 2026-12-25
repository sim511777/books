# 7장. Pandas Series와 DataFrame 기초

[◀ 이전: 6장. 배열 변형, 결합, 입출력과 메모리 레이아웃](ch06-배열변형_결합_입출력과메모리레이아웃.md) | [📖 목차](00-목차.md) | [다음: 8장. 데이터 입출력: CSV, Parquet, SQL, Excel ▶](ch08-데이터입출력_CSV_Parquet_SQL_Excel.md)

---

지금까지 배운 NumPy `ndarray`는 **모든 원소가 같은 타입**인 순수 수치 행렬에 최적화되어 있습니다. 하지만 실무의 테이블 데이터는 고객 ID(정수), 이름(문자열), 가입일(날짜), 결제 금액(실수), 유료 여부(불리언)처럼 **서로 다른 타입의 열**과 **의미 있는 행·열 이름(라벨)** 을 가집니다. **Pandas**는 NumPy 위에서 바로 이 표 형태(Tabular) 데이터를 다루기 위해 만들어진 라이브러리입니다.

## 7.1 NumPy 배열에서 Pandas로

```mermaid
flowchart LR
    subgraph NP["NumPy ndarray"]
        N["동일 dtype<br/>정수 위치 인덱스만 지원<br/>(0, 1, 2...)"]
    end
    subgraph PD["Pandas DataFrame"]
        D["열별 서로 다른 dtype<br/>라벨 기반 Index & Columns<br/>자동 인덱스 정렬 + 결측치 관리"]
    end
    NP -->|"라벨 & 이기종 열 확장"| PD
```

Pandas의 핵심 자료구조는 두 가지입니다.
- **`Series`**: 이름 있는 인덱스가 붙은 **1차원** 배열
- **`DataFrame`**: 같은 행 인덱스를 공유하는 여러 `Series`가 열로 묶인 **2차원** 테이블

---

## 7.2 `Series`: 라벨이 붙은 1차원 배열

`Series`는 리스트, NumPy 배열, 딕셔너리 등으로 만들 수 있습니다.

```python
import numpy as np
import pandas as pd

# 1. 리스트 + 사용자 지정 인덱스
s = pd.Series([1500, 2300, 1800, 3200],
              index=["월", "화", "수", "목"],
              name="일매출")
print(s)
print("dtype:", s.dtype, "| index:", s.index.tolist())

# 2. 딕셔너리로 생성 (키가 인덱스가 됨)
stock = pd.Series({"사과": 40, "바나나": 25, "포도": 15})
print("\n재고:\n", stock)
```

출력:

```text
월    1500
화    2300
수    1800
목    3200
Name: 일매출, dtype: int64
dtype: int64 | index: ['월', '화', '수', '목']

재고:
 사과     40
바나나    25
포도     15
dtype: int64
```

### Pandas의 핵심 특징: 자동 인덱스 정렬(Index Alignment)

NumPy는 위치가 같은 원소끼리 연산하지만, Pandas는 **라벨(인덱스)이 같은 원소끼리 자동으로 짝지어 연산**합니다. 한쪽에만 존재하는 라벨은 결과에서 결측치(`NaN`)가 됩니다.

```python
store_a = pd.Series({"아메리카노": 120, "라떼": 85, "모카": 40})
store_b = pd.Series({"라떼": 90, "아메리카노": 110, "에스프레소": 30})

# 위치가 달라도 메뉴 이름 기준으로 정확히 합산
total = store_a + store_b
print("단순 덧셈 (NaN 발생):\n", total)

# 누락된 라벨을 0으로 간주하려면 add(..., fill_value=0)
total_clean = store_a.add(store_b, fill_value=0).astype("int64")
print("\nfill_value=0 적용:\n", total_clean)
```

출력:

```text
단순 덧셈 (NaN 발생):
 라떼       175.0
모카         NaN
아메리카노    230.0
에스프레소      NaN
dtype: float64

fill_value=0 적용:
 라떼       175
모카        40
아메리카노    230
에스프레소     30
dtype: int64
```

---

## 7.3 `DataFrame`: 2차원 테이블 자료구조

실무에서 가장 많이 쓰이는 `DataFrame` 생성 방식 세 가지를 알아두면 충분합니다.

```python
# 1. 열 이름 -> 값 리스트 딕셔너리 (가장 흔함)
df = pd.DataFrame({
    "order_id": [1001, 1002, 1003, 1004],
    "customer": ["김민수", "이서연", "박지훈", "최유진"],
    "amount": [35000, 128000, 52000, 89000],
    "is_vip": [False, True, False, True],
})
print(df)

# 2. 행 단위 딕셔너리 리스트 (JSON API 응답과 동일한 구조)
records = [
    {"city": "서울", "temp": 18.5, "rain": False},
    {"city": "부산", "temp": 21.0, "rain": True},
]
df_weather = pd.DataFrame(records)

# 3. 2D NumPy 배열 + 행/열 라벨 지정
matrix = np.arange(1, 7).reshape(2, 3)
df_mat = pd.DataFrame(matrix, index=["R1", "R2"], columns=["A", "B", "C"])
```

### 데이터 탐색의 첫걸음: 필수 속성 및 메서드

새 데이터를 열자마자 항상 다음 5가지로 구조를 먼저 점검하는 습관을 들이세요.

```python
print("shape  :", df.shape)
print("columns:", df.columns.tolist())
print("\n--- dtypes ---")
print(df.dtypes)
print("\n--- info ---")
df.info()
print("\n--- describe ---")
print(df.describe())
```

출력 요약:

```text
shape  : (4, 4)
columns: ['order_id', 'customer', 'amount', 'is_vip']

--- dtypes ---
order_id     int64
customer    object
amount       int64
is_vip        bool
dtype: object

--- info ---
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 4 entries, 0 to 3
Data columns (total 4 columns):
 #   Column    Non-Null Count  Dtype
---  ------    --------------  -----
 0   order_id  4 non-null      int64
 1   customer  4 non-null      object
 2   amount    4 non-null      int64
 3   is_vip    4 non-null      bool
dtypes: bool(1), int64(2), object(1)
memory usage: 232.0+ bytes
```

`df.head(n)`, `df.tail(n)`, `df.sample(n)`은 대규모 데이터에서 일부 행만 빠르게 눈으로 확인할 때 유용합니다.

---

## 7.4 Pandas 2.2+의 데이터 타입(`dtype`) 진화

오래된 Pandas는 정수 열에 결측치(`None`이나 `NaN`)가 하나만 들어가도 열 전체를 **`float64`** 로 강제 변환하고, 문자열 열을 느린 Python 객체(`object`)로 저장하는 한계가 있었습니다. Pandas 2.x에서는 **Nullable 확장 타입**과 **PyArrow 백엔드**로 이 문제를 깔끔하게 해결할 수 있습니다.

| 범주 | 기존 NumPy 백엔드 | Nullable 확장 타입 | PyArrow 백엔드 (권장 추세) |
| :--- | :---: | :---: | :---: |
| 정수 | `int64` (결측 불가) | `Int64` (대문자 I) | `int64[pyarrow]` |
| 실수 | `float64` | `Float64` | `double[pyarrow]` |
| 불리언 | `bool` (결측 불가) | `boolean` | `bool[pyarrow]` |
| 문자열 | `object` | `string` | `string[pyarrow]` |
| 결측 표현 | `np.nan` | **`pd.NA`** | **`pd.NA`** |

```python
# 기존 방식: 결측치 때문에 float64로 승격됨
s_old = pd.Series([1, 2, None, 4])
print("기존 dtype:", s_old.dtype)     # float64

# Nullable 확장 타입: 정수 타입과 결측치(pd.NA) 동시 지원
s_null = pd.Series([1, 2, pd.NA, 4], dtype="Int64")
print("Nullable  :", s_null.dtype)    # Int64
print(s_null)

# 문자열 전용 string 타입
s_str = pd.Series(["서울", "부산", None], dtype="string")
print("String    :", s_str.dtype)     # string
```

출력:

```text
기존 dtype: float64
Nullable  : Int64
0       1
1       2
2    <NA>
3       4
dtype: Int64
String    : string
```

> [!TIP]
> `pyarrow` 패키지가 설치되어 있다면 `pd.Series([1, 2, None], dtype="int64[pyarrow]")`처럼 Apache Arrow 메모리 포맷을 직접 쓸 수 있습니다. 문자열 메모리 사용량이 크게 줄고, 입출력(Parquet) 및 집계 성능이 개선됩니다.

---

## 7.5 `Index` 객체와 열/행 조작

Pandas의 `Index`(행 인덱스 및 `columns`)는 **불변(Immutable)** 객체입니다. 원소를 직접 `df.index[0] = "x"`처럼 바꿀 수 없고, 전용 메서드로 새 인덱스를 지정해야 합니다.

```python
df = pd.DataFrame({
    "name": ["노트북", "키보드", "마우스"],
    "price": [1500000, 120000, 45000],
    "qty": [2, 10, 15],
})

# 새 열 추가 및 계산: assign()은 원본을 바꾸지 않고 메서드 체이닝에 적합
df2 = (
    df.assign(total=lambda d: d["price"] * d["qty"])
      .rename(columns={"qty": "quantity"})
      .sort_values(by="total", ascending=False)
      .set_index("name")
)
print(df2)

# 인덱스를 다시 일반 열로 복귀
print("\nreset_index:\n", df2.reset_index())

# 불필요한 열/행 제거
print("\ndrop column:\n", df2.drop(columns=["quantity"]))
```

출력:

```text
         price  quantity    total
name                             
노트북    1500000         2  3000000
키보드     120000        10  1200000
마우스      45000        15   675000

reset_index:
   name    price  quantity    total
0  노트북  1500000         2  3000000
1  키보드   120000        10  1200000
2  마우스    45000        15   675000

drop column:
          price    total
name                    
노트북    1500000  3000000
키보드     120000  1200000
마우스      45000   675000
```

### NumPy와의 매끄러운 변환

```python
# DataFrame/Series -> NumPy 배열
arr = df[["price", "qty"]].to_numpy()
print("to_numpy shape:", arr.shape, "dtype:", arr.dtype)
```

> [!NOTE]
> Pandas 2.2+에서는 **`df.values` 대신 `df.to_numpy()`** 사용이 권장됩니다. `to_numpy()`는 필요 시 `dtype=`과 `copy=` 인자를 명시적으로 지정할 수 있습니다.

---

## 7.6 Copy-on-Write (CoW) 미리 보기

예전 Pandas에서 가장 악명 높은 경고는 `SettingWithCopyWarning`이었습니다. 슬라이싱한 결과가 뷰인지 복사본인지 예측하기 어려웠기 때문입니다. Pandas 2.2+에서는 아래 옵션으로 **Copy-on-Write(쓰기 시 복사)** 모드를 켤 수 있으며(Pandas 3.0에서 기본값), 불필요한 방어 복사를 줄이면서도 "다른 변수로 만든 파생 DataFrame을 수정해도 원본이 절대 바뀌지 않는다"는 일관된 동작을 보장합니다.

```python
pd.options.mode.copy_on_write = True
```

Copy-on-Write의 성능 이점과 내부 동작은 17장(성능 최적화와 Polars 비교)에서 자세히 다룹니다.

---

## 요약

- **`Series`** 는 라벨이 붙은 1차원 배열, **`DataFrame`** 은 같은 행 인덱스를 공유하는 2차원 테이블입니다.
- Pandas의 산술 연산은 위치가 아니라 **인덱스 라벨 기준 자동 정렬**을 수행하며, 짝이 없으면 `NaN`이 됩니다.
- `shape`, `dtypes`, `info()`, `describe()`, `head()`로 데이터를 빠르게 진단합니다.
- Pandas 2.2+에서는 `Int64`, `boolean`, `string` 같은 **Nullable 확장 타입**과 `pyarrow` 백엔드를 활용해 결측치와 문자열을 효율적으로 관리할 수 있습니다.
- `assign()`, `rename()`, `sort_values()`, `set_index()`, `reset_index()`, `drop()`은 메서드 체이닝과 잘 어울리는 핵심 조작 함수입니다.

## 연습문제

1. 서울·부산·대구의 1월 평균 기온 `Series`와 7월 평균 기온 `Series`(일부 도시는 다르게 구성)를 만든 뒤, 두 `Series`의 차이를 단순 `-` 연산과 `sub(..., fill_value=0)`으로 각각 계산해 결과를 비교하세요.
2. 학생 5명의 `학번`, `이름`, `국어`, `영어`, `수학` 데이터를 담은 `DataFrame`을 생성하고, `assign()`으로 `총점`과 `평균` 열을 추가한 뒤 평균 내림차순으로 정렬하세요.
3. 결측치가 포함된 정수 열 `[10, None, 30, 40]`을 기본 `Series`와 `dtype="Int64"` `Series`로 각각 만들어 `dtype`과 결측치 표현(`NaN` vs `<NA>`)의 차이를 확인하세요.
4. 위 2번의 `DataFrame`에서 점수 열 3개만 선택해 `to_numpy()`로 변환하고, NumPy `mean(axis=1)`으로 구한 평균이 Pandas로 구한 평균과 동일한지 `np.allclose`로 검증하세요.

---

[◀ 이전: 6장. 배열 변형, 결합, 입출력과 메모리 레이아웃](ch06-배열변형_결합_입출력과메모리레이아웃.md) | [📖 목차](00-목차.md) | [다음: 8장. 데이터 입출력: CSV, Parquet, SQL, Excel ▶](ch08-데이터입출력_CSV_Parquet_SQL_Excel.md)
