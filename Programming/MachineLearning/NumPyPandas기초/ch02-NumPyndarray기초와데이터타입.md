# 2장. NumPy ndarray 기초와 데이터 타입

[◀ 이전: 1장. 데이터 분석 생태계와 환경 구축](ch01-데이터분석생태계와환경구축.md) | [📖 목차](00-목차.md) | [다음: 3장. 인덱싱, 슬라이싱과 팬시 인덱싱 ▶](ch03-인덱싱_슬라이싱과팬시인덱싱.md)

---

## 2.1 `ndarray`의 내부 구조

NumPy의 핵심 자료구조는 **`ndarray`(N-dimensional array)**입니다. 이름 그대로 같은 데이터 타입(`dtype`)의 원소를 N차원으로 배치한 다차원 배열 객체입니다.

`ndarray`는 개념적으로 크게 두 부분으로 이루어져 있습니다.

1. **데이터 버퍼(Data Buffer)**: 실제 값이 연속적으로 저장된 원시 바이트(raw bytes) 메모리 블록.
2. **메타데이터 헤더(Metadata Header)**: 이 바이트 덩어리를 어떻게 해석할지 알려주는 정보.
   - `dtype`: 각 원소의 자료형과 바이트 크기 (예: `float64` = 8바이트)
   - `shape`: 각 축(axis)의 길이 튜플 (예: `(3, 4)`)
   - `strides`: 각 축에서 다음 원소로 이동하기 위해 건너뛰어야 할 **바이트 수**

```python
import numpy as np

arr = np.array([[10, 20, 30], [40, 50, 60]], dtype=np.int32)

print("ndim     :", arr.ndim)       # 차원 수 (축 개수)
print("shape    :", arr.shape)      # 각 차원의 크기
print("size     :", arr.size)       # 전체 원소 개수
print("dtype    :", arr.dtype)      # 원소 데이터 타입
print("itemsize :", arr.itemsize)   # 원소 1개의 바이트 크기
print("nbytes   :", arr.nbytes)     # 전체 데이터 버퍼 바이트 크기 (size * itemsize)
print("strides  :", arr.strides)    # (행 이동 바이트, 열 이동 바이트)
```

출력:

```text
ndim     : 2
shape    : (2, 3)
size     : 6
dtype    : int32
itemsize : 4
nbytes   : 24
strides  : (12, 4)
```

`strides`가 `(12, 4)`인 이유는 다음과 같습니다.
- `int32` 원소 1개가 **4바이트**이므로 같은 행에서 다음 열로 가려면 **4바이트**를 이동합니다.
- 한 행에 원소 3개가 있으므로 다음 행으로 가려면 `3 * 4 = 12`바이트를 이동합니다.

> [!NOTE]
> `shape`이나 `transpose`(전치) 같은 연산이 메모리 복사 없이 순식간에 끝나는 이유도 바로 **데이터 버퍼는 그대로 두고 `shape`과 `strides` 메타데이터만 바꾸기 때문**입니다. 이 주제는 6장에서 자세히 다룹니다.

---

## 2.2 배열 생성 함수 총정리

NumPy는 상황에 맞는 다양한 배열 생성 함수를 제공합니다.

### 기존 시퀀스에서 생성: `np.array` / `np.asarray`

```python
# 1차원 벡터
v = np.array([1, 2, 3, 4])

# 2차원 행렬
m = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.float64)

# asarray는 입력이 이미 같은 dtype의 ndarray면 복사하지 않음
same = np.asarray(m)
print("m is same:", m is same)  # True
```

### 값 채우기: `zeros`, `ones`, `full`, `empty`

```python
zeros = np.zeros((2, 3), dtype=np.int64)      # 모두 0
ones = np.ones((2, 3))                        # 모두 1.0 (기본 float64)
full = np.full((2, 3), fill_value=7)          # 모두 7
empty = np.empty((2, 3))                      # 초기화하지 않음 (쓰레기 값 주의!)

# 기존 배열과 같은 shape/dtype으로 생성하는 *_like 계열
zeros_like = np.zeros_like(full)
```

> [!WARNING]
> `np.empty()`는 메모리를 0으로 초기화하지 않고 기존에 남아 있던 임의의 비트 값을 그대로 보여줍니다. 반드시 직후에 모든 원소를 덮어쓸 때만 사용하세요.

### 연속 구간 생성: `arange`, `linspace`, `logspace`

```python
# arange(start, stop, step): stop 미포함 (정수 간격 권장)
a = np.arange(0, 10, 2)           # array([0, 2, 4, 6, 8])

# linspace(start, stop, num): stop 포함, 정확히 num개 균등 분할
b = np.linspace(0.0, 1.0, 5)      # array([0.  , 0.25, 0.5 , 0.75, 1.  ])

# logspace(start, stop, num): 10**start ~ 10**stop 로그 스케일 균등 분할
c = np.logspace(0, 3, 4)          # array([   1.,   10.,  100., 1000.])
```

실수 간격으로 수열을 만들 때는 부동소수점 오차로 개수가 어긋날 수 있는 `np.arange(0, 1, 0.1)` 대신 **`np.linspace()`**를 사용하는 것이 안전합니다.

### 단위·대각 행렬: `eye`, `identity`, `diag`

```python
I = np.eye(3)                     # 3x3 단위 행렬
D = np.diag([10, 20, 30])         # 대각 원소가 10, 20, 30인 3x3 행렬
d_extract = np.diag(D)            # 행렬에서 대각 원소 추출 → array([10, 20, 30])
```

### 배열 생성 함수 요약

| 함수 | 용도 | 기본 `dtype` | 비고 |
| --- | --- | --- | --- |
| `np.array(obj)` | 리스트/튜플에서 생성 | 자동 추론 | 항상 복사(기본) |
| `np.asarray(obj)` | 필요 시에만 변환 | 입력 유지 | 이미 배열이면 무복사 |
| `np.zeros(shape)` | 0으로 채운 배열 | `float64` | 누산기 초기화용 |
| `np.ones(shape)` | 1로 채운 배열 | `float64` | 가중치/마스크 기본값 |
| `np.full(shape, val)` | 특정 값으로 채움 | `val` 기준 추론 | 상수 행렬 생성 |
| `np.arange(s, e, step)` | 일정 간격 수열 | 입력 타입 | `stop` 미포함 |
| `np.linspace(s, e, n)` | 균등 분할 `n`개 | `float64` | `stop` 포함 |
| `np.eye(n)` | `n×n` 단위 행렬 | `float64` | `k`로 대각 위치 이동 가능 |

---

## 2.3 데이터 타입(`dtype`)과 메모리 크기

데이터 분석에서 `dtype` 선택은 **정확도와 메모리 사용량 사이의 균형**입니다. 특히 수천만 건 데이터를 다룰 때는 `float64` 대신 `float32`, `int64` 대신 `int32`/`int16`을 쓰는 것만으로 메모리를 절반 이하로 줄일 수 있습니다.

### 주요 NumPy 데이터 타입

| 분류 | 대표 `dtype` | 크기 | 표현 범위 / 특징 |
| --- | --- | --- | --- |
| 부호 있는 정수 | `int8`, `int16`, `int32`, `int64` | 1, 2, 4, 8 B | `int8`: -128 ~ 127, `int32`: 약 ±21억 |
| 부호 없는 정수 | `uint8`, `uint16`, `uint32`, `uint64` | 1, 2, 4, 8 B | `uint8`: 0 ~ 255 (이미지 픽셀 표준) |
| 부동소수점 | `float16`, `float32`, `float64` | 2, 4, 8 B | `float64`가 기본(약 15~17자리 유효숫자) |
| 복소수 | `complex64`, `complex128` | 8, 16 B | 실수부/허수부 각각 float32/float64 |
| 불리언 | `bool` | 1 B | `True` / `False` (마스킹용) |
| 문자열 | `str_` (`<U10`), `bytes_` (`\|S10`) | 고정 길이 | Pandas/PyArrow는 가변 문자열에 더 적합 |

```python
# 메모리 사용량 비교: 원소 100만 개 기준
size = 1_000_000
a_f64 = np.zeros(size, dtype=np.float64)
a_f32 = np.zeros(size, dtype=np.float32)
a_i16 = np.zeros(size, dtype=np.int16)
a_bool = np.zeros(size, dtype=bool)

for name, arr in [("float64", a_f64), ("float32", a_f32), ("int16", a_i16), ("bool", a_bool)]:
    print(f"{name:8s}: {arr.nbytes / 1024 / 1024:.2f} MB")
```

출력:

```text
float64 : 7.63 MB
float32 : 3.81 MB
int16   : 1.91 MB
bool    : 0.95 MB
```

### 명시적 형변환: `astype()`

`astype()`은 **항상 새로운 복사본(배열)**을 반환합니다. 원본 배열의 `dtype`은 바뀌지 않습니다.

```python
prices = np.array([1290.9, 3500.2, 8900.7], dtype=np.float64)
prices_int = prices.astype(np.int32)   # 소수점 이하 버림(truncation), 반올림 아님!

print("원본 dtype:", prices.dtype, prices)
print("변환 dtype:", prices_int.dtype, prices_int)
```

출력:

```text
원본 dtype: float64 [1290.9 3500.2 8900.7]
변환 dtype: int32 [1290 3500 8900]
```

> [!TIP]
> 반올림 후 정수로 바꾸려면 `np.rint(prices).astype(np.int32)` 또는 `np.round(prices).astype(np.int32)`처럼 먼저 반올림 함수를 적용하세요.

---

## 2.4 NumPy 2.x에서 달라진 핵심 규칙

NumPy 2.0(2024년 릴리스)은 18년 만의 메이저 업그레이드로, 데이터 타입 승격과 기본 정수 타입에 중요한 변화가 있었습니다.

### 1. 값 기반 승격 제거 → 타입 기반 승격 (NEP 50)

NumPy 1.x에서는 Python 스칼라의 **값**을 보고 결과 타입을 결정해 예측이 어려웠습니다. NumPy 2.x에서는 **배열의 dtype**을 존중합니다.

```python
a = np.array([1, 2, 3], dtype=np.uint8)
b = np.array([1.0, 2.0, 3.0], dtype=np.float32)

print("uint8 + 1    ->", (a + 1).dtype)      # uint8 (NumPy 1.x에서는 int64/uint8 혼재)
print("float32 + 1.5 ->", (b + 1.5).dtype)   # float32 (불필요하게 float64로 커지지 않음!)
```

출력:

```text
uint8 + 1    -> uint8
float32 + 1.5 -> float32
```

### 2. 오버플로우 주의

타입을 작게 유지하는 만큼, 범위를 넘는 연산을 하면 값이 감싸지거나(wrap-around) 오류가 날 수 있습니다.

```python
x = np.array([200, 250], dtype=np.uint8)
print("uint8 오버플로우:", x + np.uint8(10))   # [210, 4] (256으로 나눈 나머지!)
print("안전한 확장     :", x.astype(np.int32) + 10)  # [210, 260]
```

### 3. Windows 기본 정수 크기 `int64` 통일 및 별칭 정리

- NumPy 2.x에서는 Windows 64비트 환경에서도 `np.array([1, 2, 3]).dtype` 기본값이 `int32`가 아닌 **`int64`**로 통일되어 Linux/macOS와 동일하게 동작합니다.
- `np.float_`, `np.complex_`, `np.NaN`, `np.Inf` 등 제거된 레거시 별칭 대신 **`np.float64`**, **`np.complex128`**, **`np.nan`**, **`np.inf`**를 사용하세요.
- `np.array(arr, copy=False)`는 복사가 꼭 필요하면 `ValueError`를 발생시킵니다. 복사를 원치 않을 때 의도를 명확히 드러내며, 무복사 변환이 필요할 때는 `np.asarray(arr)`를 쓰는 것이 관례입니다.

---

## 2.5 특수 값: `np.nan`, `np.inf`, 그리고 안전한 비교

실수형 배열(`float32`, `float64`)에서는 결측치나 정의되지 않은 연산 결과를 표현할 때 IEEE 754 특수 값을 사용합니다.

```python
data = np.array([1.0, np.nan, np.inf, -np.inf, 0.0])

# 주의: np.nan == np.nan 은 항상 False!
print("data == np.nan :", data == np.nan)
print("np.isnan(data) :", np.isnan(data))
print("np.isinf(data) :", np.isinf(data))
print("np.isfinite    :", np.isfinite(data))

# 정수 배열에는 np.nan을 직접 넣을 수 없음 (float64로 변환 필요)
# NaN 무시 집계: np.nansum, np.nanmean
scores = np.array([80.0, 90.0, np.nan, 100.0])
print("mean    :", np.mean(scores))      # nan
print("nanmean :", np.nanmean(scores))   # 90.0
```

출력:

```text
data == np.nan : [False False False False False]
np.isnan(data) : [False  True False False False]
np.isinf(data) : [False False  True  True False]
np.isfinite    : [ True False False False  True]
mean    : nan
nanmean : 90.0
```

> [!IMPORTANT]
> 부동소수점 두 배열의 값이 같은지 비교할 때는 `==` 대신 허용 오차를 두는 **`np.allclose(a, b)`** 또는 **`np.isclose(a, b)`**를 사용하세요. 예를 들어 `0.1 + 0.2 == 0.3`은 `False`지만 `np.isclose(0.1 + 0.2, 0.3)`은 `True`입니다.

---

## 2.6 실전 팁: 메모리와 정확도를 지키는 `dtype` 체크리스트

1. **기본은 `float64` / `int64`**, 메모리 병목이 확인되면 `float32` / `int32`로 다운캐스팅합니다.
2. **`dtype` 혼합 리스트 금지**: `[1, "2", 3.0]` 같은 리스트를 `np.array()`에 넘기면 전체가 문자열 배열(`'<U32'`)로 변환되어 수치 연산이 불가능해집니다.
3. **고정 소수 금액 계산 주의**: 금융 원장처럼 1원/0.01달러 오차도 허용되지 않는 계산은 `float` 대신 정수(최소 통화 단위) 또는 Python `decimal.Decimal`을 사용하세요.
4. **외부 데이터 적재 후 즉시 `shape`와 `dtype` 확인**: 버그의 절반은 예상치 못한 `object` dtype이나 1차원/2차원 shape 불일치에서 시작됩니다.

---

## 요약

- `ndarray`는 **연속 메모리 버퍼**와 **메타데이터(`shape`, `dtype`, `strides`)**로 구성되며, 이 덕분에 빠른 연산과 무복사 뷰가 가능합니다.
- `zeros`, `ones`, `full`, `arange`, `linspace`, `eye` 등 목적에 맞는 생성 함수를 활용하고, 실수 구간 분할에는 `linspace`를 선호합니다.
- `dtype`은 메모리 크기와 표현 범위를 결정하며, NumPy 2.x에서는 배열의 `dtype`을 보존하는 **NEP 50 승격 규칙**이 적용됩니다.
- `np.nan`은 `==`로 비교할 수 없으므로 `np.isnan()`을, 부동소수점 비교에는 `np.isclose()`/`np.allclose()`를 사용합니다.

---

## 연습문제

1. `0`부터 `1`까지 구간을 **정확히 11개**의 균등한 점으로 나눈 1차원 배열 `t`를 `np.linspace`로 만들고, `dtype`, `shape`, `nbytes`를 출력하세요.
2. 크기가 `(4, 5)`이고 모든 원소가 `3.5`인 `float32` 배열을 생성한 뒤, `strides` 값을 직접 계산해 실제 출력 결과와 일치하는지 확인하세요.
3. `np.array([120, 150, 200], dtype=np.uint8)`에 `100`을 더했을 때 어떤 값이 나오는지 확인하고, 오버플로우 없이 정확한 합(`[220, 250, 300]`)을 얻는 코드를 작성하세요.
4. `scores = np.array([72.5, np.nan, 88.0, 91.5, np.nan, 64.0])`에서 `np.nan`이 아닌 유효한 원소의 **개수**와 **평균**을 구하세요. (`np.isnan`과 `np.nanmean`을 각각 활용해 보세요.)

---

[◀ 이전: 1장. 데이터 분석 생태계와 환경 구축](ch01-데이터분석생태계와환경구축.md) | [📖 목차](00-목차.md) | [다음: 3장. 인덱싱, 슬라이싱과 팬시 인덱싱 ▶](ch03-인덱싱_슬라이싱과팬시인덱싱.md)
