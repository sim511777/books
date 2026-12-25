# 16장. 시각화 연동과 탐색적 데이터 분석(EDA)

[◀ 이전: 15장. 시계열 분석과 리샘플링, 윈도우 함수](ch15-시계열분석과리샘플링_윈도우함수.md) | [📖 목차](00-목차.md) | [다음: 17장. 성능 최적화, Copy-on-Write, Polars 비교 ▶](ch17-성능최적화_CopyOnWrite_Polars비교.md)

---

데이터를 정제하고 집계하는 기술을 익혔다면, 이제 숫자와 표 뒤에 숨어 있는 패턴·이상치·관계를 눈으로 확인하는 **탐색적 데이터 분석(EDA, Exploratory Data Analysis)** 단계로 나아갈 차례입니다. Pandas는 Matplotlib을 기본 백엔드로 내장하고 있으며, Seaborn과 함께 사용하면 단 몇 줄의 코드만으로 분포·관계·범주별 비교 그래프를 빠르게 그려 가설을 검증할 수 있습니다.

이 장에서는 실무 EDA에서 반드시 거치는 시각화 연동 패턴과 체계적인 분석 체크리스트를 Python 3.12, NumPy 2.x, Pandas 2.2+ 환경 기준으로 정리합니다.

---

## 16.1 EDA 기본 환경 설정과 한글 폰트 처리

Matplotlib과 Seaborn은 기본 설정에서 한글 글꼴과 음수 기호(`-`)가 깨지기 쉽습니다. 분석 노트북이나 스크립트 최상단에 공통 설정을 한 번만 정의해 두면 시각화 과정에서 불필요한 마찰을 줄일 수 있습니다.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# 재현 가능한 가상 커머스 데이터셋 생성
rng = np.random.default_rng(42)
n = 1200

categories = ["전자기기", "패션", "생활용품", "식품", "도서"]
channels = ["모바일앱", "웹", "오프라인"]

df = pd.DataFrame({
    "order_id": np.arange(1, n + 1),
    "order_date": pd.to_datetime("2025-01-01") + pd.to_timedelta(rng.integers(0, 180, size=n), unit="D"),
    "category": rng.choice(categories, size=n, p=[0.28, 0.24, 0.20, 0.18, 0.10]),
    "channel": rng.choice(channels, size=n, p=[0.55, 0.30, 0.15]),
    "unit_price": np.round(rng.lognormal(mean=10.3, sigma=0.75, size=n), -2),
    "quantity": rng.integers(1, 5, size=n),
    "discount_rate": np.round(rng.choice([0.0, 0.05, 0.1, 0.15, 0.2], size=n, p=[0.4, 0.2, 0.2, 0.12, 0.08]), 2),
    "rating": np.clip(np.round(rng.normal(4.2, 0.65, size=n), 1), 1.0, 5.0),
})
df["sales"] = (df["unit_price"] * df["quantity"] * (1 - df["discount_rate"])).round(0)
df.loc[rng.choice(df.index, size=35, replace=False), "rating"] = np.nan

# Seaborn 스타일 및 음수 기호 깨짐 방지
sns.set_theme(style="whitegrid", context="notebook")
plt.rcParams["axes.unicode_minus"] = False

# OS별 대표 한글 폰트 설정 (설치된 폰트에 맞게 선택)
# Windows: "Malgun Gothic", macOS: "AppleGothic", Linux: "NanumGothic"
plt.rcParams["font.family"] = "Malgun Gothic"
```

> **팁**: Linux 서버나 Docker 컨테이너에서 `NanumGothic`이 없다면 `matplotlib.font_manager.fontManager.ttflist`로 사용 가능한 폰트 목록을 먼저 확인하거나, `fonts-nanum` 패키지를 설치한 뒤 캐시를 재생성(`fc-cache -fv`)해야 합니다.

---

## 16.2 체계적인 EDA 5단계 워크플로

시각화를 무작정 그리기 시작하면 중요한 결함을 놓치기 쉽습니다. 실무에서는 다음 5단계를 순서대로 수행하는 것이 가장 효율적입니다.

| 단계 | 핵심 질문 | 주요 Pandas / 시각화 도구 |
|---|---|---|
| 1. 구조 파악 | 행·열 크기, 데이터 타입, 결측률, 중복 여부는? | `shape`, `info()`, `isna().mean()`, `duplicated()` |
| 2. 단변량 분석 | 각 변수의 중심, 퍼짐, 왜도, 이상치는? | `describe()`, `hist`, `kde`, `boxplot`, `value_counts()` |
| 3. 이변량·다변량 분석 | 변수 간 상관관계와 범주별 차이는? | `corr()`, `heatmap`, `scatter`, `violinplot`, `pairplot` |
| 4. 시간·코호트 탐색 | 추세, 계절성, 급격한 변곡점이 있는가? | `resample()`, 선 그래프, 이동 평균 |
| 5. 가설 도출 및 기록 | 다음 단계(전처리·모델링·비즈니스 액션)는? | Markdown 리포트, 세그먼트별 요약 표 |

```python
def eda_summary(data: pd.DataFrame) -> pd.DataFrame:
    """컬럼별 타입, 결측치, 고유값 수, 기본 통계를 한눈에 반환합니다."""
    summary = pd.DataFrame({
        "dtype": data.dtypes.astype(str),
        "null_count": data.isna().sum(),
        "null_pct": (data.isna().mean() * 100).round(2),
        "nunique": data.nunique(dropna=True),
        "sample": data.iloc[0],
    })
    return summary

print(eda_summary(df))
```

출력 예시는 다음과 같습니다.

```text
                        dtype  null_count  null_pct  nunique               sample
order_id                int64           0      0.00     1200                    1
order_date     datetime64[ns]           0      0.00      180  2025-01-16 00:00:00
category               object           0      0.00        5                 식품
channel                object           0      0.00        3                 웹
unit_price            float64           0      0.00      684              26400.0
quantity                int64           0      0.00        4                  3
discount_rate         float64           0      0.00        5                  0.1
rating                float64          35      2.92       38                  4.5
sales                 float64           0      0.00      943              71280.0
```

이 표 한 장만으로도 `rating`에 약 2.92%의 결측치가 존재하고, `category`와 `channel`은 고유값이 각각 5개와 3개인 범주형 성격임을 즉시 알 수 있습니다.

---

## 16.3 Pandas 내장 `plot()` API 활용

Series와 DataFrame의 `.plot` 접근자는 Matplotlib의 `Axes` 객체를 반환하므로, 빠른 탐색 단계에서는 Pandas 메서드만으로 충분한 경우가 많습니다.

```python
fig, axes = plt.subplots(2, 2, figsize=(13, 9))

# 1) 히스토그램: 매출 분포 (오른쪽 꼬리가 긴 비대칭 분포 확인)
df["sales"].plot(
    kind="hist",
    bins=40,
    ax=axes[0, 0],
    color="#3b82f6",
    edgecolor="white",
    title="주문 매출 분포 (원본)",
)
axes[0, 0].set_xlabel("매출액")

# 2) 로그 변환 매출 분포 (정규성 근사 확인)
np.log1p(df["sales"]).plot(
    kind="kde",
    ax=axes[0, 1],
    color="#10b981",
    linewidth=2,
    title="로그 변환 매출 밀도 추정 (KDE)",
)
axes[0, 1].set_xlabel("log1p(sales)")

# 3) 수평 막대 그래프: 카테고리별 총매출
cat_sales = df.groupby("category")["sales"].sum().sort_values()
(cat_sales / 1e6).plot(
    kind="barh",
    ax=axes[1, 0],
    color="#6366f1",
    title="카테고리별 총매출 (백만 원)",
)
axes[1, 0].set_xlabel("총매출 (백만 원)")

# 4) 시계열 선 그래프: 주별 매출 추세 + 4주 이동평균
weekly_sales = df.set_index("order_date")["sales"].resample("W").sum() / 1e6
weekly_sales.plot(ax=axes[1, 1], alpha=0.45, label="주별 매출", title="주별 매출 추세")
weekly_sales.rolling(4).mean().plot(
    ax=axes[1, 1],
    color="#ef4444",
    linewidth=2.2,
    label="4주 이동평균",
)
axes[1, 1].set_ylabel("매출 (백만 원)")
axes[1, 1].legend()

plt.tight_layout()
plt.savefig("eda_overview.png", dpi=150, bbox_inches="tight")
plt.close()
```

### Pandas `plot(kind=...)` 주요 옵션 요약

| `kind` | 용도 | 주의사항 |
|---|---|---|
| `"line"` | 시계열·연속 인덱스 추세 | 인덱스 정렬 여부를 먼저 확인 |
| `"bar"` / `"barh"` | 범주별 크기 비교 | 범주가 많거나 라벨이 길면 `barh` 권장 |
| `"hist"` | 연속형 변수 분포 | `bins` 수에 따라 모양이 크게 달라짐 |
| `"kde"` | 부드러운 밀도 곡선 | 데이터가 적으면 과적합된 곡선이 그려질 수 있음 |
| `"box"` | 중앙값·사분위수·이상치 | 다봉분포(bimodal) 여부는 파악하기 어려움 |
| `"scatter"` | 두 수치형 변수 관계 | `alpha`를 낮춰 점 겹침(overplotting) 완화 |
| `"hexbin"` | 대용량 산점도 밀도 | 수만 행 이상일 때 `scatter`보다 훨씬 빠르고 명확 |

---

## 16.4 Seaborn으로 다변량 관계 깊게 보기

Seaborn은 DataFrame의 **Tidy(긴) 형식**을 직접 받아 `hue`, `col`, `row` 인자만으로 다차원 조건부 시각화를 손쉽게 생성합니다.

### 16.4.1 분포 비교와 이상치 확인

```python
fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# 바이올린 플롯 + 사분위수 표시
sns.violinplot(
    data=df,
    x="category",
    y="sales",
    hue="category",
    legend=False,
    inner="quartile",
    cut=0,
    ax=axes[0],
)
axes[0].set_yscale("log")
axes[0].set_title("카테고리별 매출 분포 (로그 스케일)")

# 채널 × 카테고리 평균 평점 히트맵
pivot_rating = df.pivot_table(
    index="category",
    columns="channel",
    values="rating",
    aggfunc="mean",
)
sns.heatmap(
    pivot_rating,
    annot=True,
    fmt=".2f",
    cmap="YlGnBu",
    vmin=3.8,
    vmax=4.6,
    ax=axes[1],
)
axes[1].set_title("카테고리 × 채널 평균 평점")

plt.tight_layout()
plt.close()
```

### 16.4.2 상관관계 히트맵과 산점도

상관계수를 계산할 때는 `numeric_only=True` 옵션을 명시하는 것이 Pandas 2.x의 안전한 습관입니다.

```python
num_cols = ["unit_price", "quantity", "discount_rate", "rating", "sales"]
corr = df[num_cols].corr(method="spearman")  # 비선형·극단값에 강건한 스피어만 상관

mask = np.triu(np.ones_like(corr, dtype=bool))  # 상삼각 행렬 마스킹

fig, ax = plt.subplots(figsize=(7, 6))
sns.heatmap(
    corr,
    mask=mask,
    annot=True,
    fmt=".2f",
    cmap="RdBu_r",
    center=0,
    vmin=-1,
    vmax=1,
    square=True,
    ax=ax,
)
ax.set_title("수치형 변수 스피어만 상관계수")
plt.tight_layout()
plt.close()
```

> **주의**: 피어슨(`pearson`) 상관계수는 **선형 관계**만 측정하며 극단값에 매우 민감합니다. 가격·매출처럼 꼬리가 긴 데이터에서는 스피어만(`spearman`) 순위 상관계수를 함께 확인하는 것이 바람직합니다.

---

## 16.5 이상치 탐지와 IQR 기반 점검

시각화로 이상치 의심 구간을 발견했다면, 정량적인 기준(예: IQR 방법)으로 실제 행을 꺼내 도메인 관점에서 **입력 오류인지, 실제 고액 거래(VIP)인지** 구분해야 합니다.

```python
def detect_outliers_iqr(series: pd.Series, k: float = 1.5) -> tuple[pd.Series, float, float]:
    """IQR 기준으로 이상치 불리언 마스크와 하한/상한을 반환합니다."""
    q1 = series.quantile(0.25)
    q3 = series.quantile(0.75)
    iqr = q3 - q1
    lower = q1 - k * iqr
    upper = q3 + k * iqr
    mask = (series < lower) | (series > upper)
    return mask, lower, upper

outlier_mask, low, high = detect_outliers_iqr(df["sales"])
print(f"IQR 기준 범위: {low:,.0f}원 ~ {high:,.0f}원")
print(f"이상치 건수: {outlier_mask.sum()}건 ({outlier_mask.mean() * 100:.2f}%)")
print(df.loc[outlier_mask, ["order_id", "category", "unit_price", "quantity", "sales"]].head())
```

출력 예시:

```text
IQR 기준 범위: -66,800원 ~ 201,600원
이상치 건수: 78건 (6.50%)
     order_id category  unit_price  quantity     sales
12         13     전자기기    148200.0         3  400140.0
44         45       패션     95600.0         3  272460.0
81         82     전자기기    215400.0         2  430800.0
97         98     생활용품     78900.0         4  299820.0
115       116     전자기기    112300.0         3  336900.0
```

이처럼 하한이 음수가 나왔다는 사실 자체도 중요합니다. 원래 로그정규분포처럼 오른쪽으로 치우친 매출 데이터에는 원본 값보다 **로그 변환(`np.log1p`) 이후 IQR**을 적용하거나 백분위수(예: 상위 1%)를 확인하는 편이 훨씬 현실적입니다.

---

## 16.6 대용량 데이터 EDA 팁과 자주 하는 실수

### 16.6.1 실무 팁
1. **샘플링 먼저, 전체 검증 나중**: 수백만 행의 `pairplot`이나 `scatter`는 브라우저와 메모리를 멈추게 합니다. `df.sample(n=5000, random_state=42)`로 구조를 먼저 파악한 뒤 `hexbin`이나 집계 뷰로 전체를 검증하세요.
2. **축 스케일과 기준선 확인**: 로그 축을 사용할 때는 제목이나 라벨에 `(로그 스케일)`을 명확히 적어 오해를 방지합니다.
3. **색맹 친화 팔레트 사용**: `viridis`, `cividis`, `colorblind` 팔레트를 기본으로 사용하면 보고서의 가독성과 접근성이 높아집니다.

### 16.6.2 흔한 실수
- **결측치를 시각화 전에 무작정 0으로 채움**: 평균과 분포 모양이 왜곡되므로, 먼저 결측치 자체의 패턴(`df.isna().sum()`, 시간대별 결측률)을 확인해야 합니다.
- **이중 축(dual-axis) 그래프 남용**: 서로 다른 단위의 두 지표를 한 그래프에 겹치면 임의의 스케일링 때문에 가짜 상관처럼 보일 수 있습니다. `subplots`로 위아래 배치하는 편이 훨씬 정직합니다.
- **상관관계를 인과관계로 해석**: 할인율이 높을 때 매출이 낮다면 할인이 매출을 떨어뜨린 것이 아니라, 안 팔리는 상품에 할인을 적용했기 때문일 수 있습니다.

---

## 요약

- EDA는 **구조 파악 → 단변량 → 다변량 → 시간·코호트 → 가설 도출** 순서로 진행해야 핵심 이슈를 빠뜨리지 않습니다.
- Pandas 내장 `.plot()`은 빠른 탐색에, Seaborn은 `hue`/`heatmap`/`violinplot` 등 조건부 다변량 비교에 적합합니다.
- 매출·가격처럼 왜도가 큰 변수는 원본 분포와 로그 변환 분포를 함께 확인하고, 상관계수는 `pearson`과 `spearman`을 병행하세요.
- IQR로 탐지된 이상치는 무조건 제거하지 말고 도메인 맥락에서 오류인지 실제 극단 거래인지 판단해야 합니다.

---

## 연습문제

1. 위 가상 데이터셋 `df`에서 **채널별(`channel`) 월간 매출 추세**를 다중 선 그래프로 시각화하고, 어떤 채널이 가장 큰 비중을 차지하는지 확인하세요.
2. `np.log1p(df["sales"])`에 `detect_outliers_iqr()` 함수를 적용하고, 원본 매출에 적용했을 때와 이상치 건수가 어떻게 달라지는지 비교해 보세요.
3. `rating` 컬럼이 결측(`NaN`)인 주문과 결측이 아닌 주문의 **평균 매출(`sales`)과 할인율(`discount_rate`)**을 비교하는 막대 그래프 또는 박스플롯을 그려 결측이 무작위(MCAR)인지 점검해 보세요.
4. `order_date`에서 요일(`dt.day_name()`)을 추출한 뒤, **요일 × 카테고리별 주문 건수 히트맵**을 작성하고 주문이 집중되는 조합을 찾아보세요.

---

[◀ 이전: 15장. 시계열 분석과 리샘플링, 윈도우 함수](ch15-시계열분석과리샘플링_윈도우함수.md) | [📖 목차](00-목차.md) | [다음: 17장. 성능 최적화, Copy-on-Write, Polars 비교 ▶](ch17-성능최적화_CopyOnWrite_Polars비교.md)
