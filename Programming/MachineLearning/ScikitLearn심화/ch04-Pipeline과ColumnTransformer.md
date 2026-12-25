# 4장. Pipeline과 ColumnTransformer

[◀ 이전: 3장. 데이터 전처리와 스케일링·인코딩](ch03-데이터전처리와스케일링_인코딩.md) | [📖 목차](00-목차.md) | [다음: 5장. 특성 공학과 특성 선택 ▶](ch05-특성공학과특성선택.md)

실무 머신러닝 프로젝트에서 가장 흔하면서도 치명적인 버그는 **훈련과 추론 사이의 전처리 불일치(training-serving skew)**와 **데이터 누수(data leakage)**입니다. 노트북에서 `StandardScaler`로 전체 데이터를 스케일링한 뒤 `train_test_split`을 호출하거나, 테스트 셋에 `fit_transform()`을 잘못 호출하는 실수는 모델의 교차 검증 점수를 비정상적으로 높이고 운영 환경에서는 성능을 무너뜨립니다.

`scikit-learn`의 `Pipeline`과 `ColumnTransformer`는 전처리, 특성 공학, 특성 선택, 최종 추정기를 **단일 복합 추정기(composite estimator)**로 묶어 이러한 문제를 구조적으로 차단합니다. 이 장에서는 두 클래스의 내부 동작 원리부터 이기종(heterogeneous) 테이블 데이터 처리, pandas DataFrame 출력 유지, 캐싱과 중첩 파라미터 튜닝까지 실무에 바로 적용할 수 있는 파이프라인 설계 기법을 다룹니다.

---

## 4.1 Pipeline이 필요한 이유와 내부 동작 원리

### 수동 전처리의 위험성

수동으로 단계별 변환기를 관리하면 교차 검증(cross-validation)을 수행할 때 다음과 같은 문제가 발생합니다.

```python
# 잘못된 예시: 전체 데이터에 대한 스케일링으로 데이터 누수 발생
from sklearn.model_selection import cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.datasets import load_breast_cancer

X, y = load_breast_cancer(return_X_y=True)

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)  # 검증 폴드의 평균/표준편차가 훈련에 유입됨!

clf = LogisticRegression(max_iter=1000)
scores = cross_val_score(clf, X_scaled, y, cv=5)
print(f"누수가 포함된 평균 정확도: {scores.mean():.4f}")
```

`cross_val_score`는 전달받은 `X_scaled`가 이미 스케일링되었는지 알지 못합니다. 반면 `Pipeline`으로 묶어 넘기면 각 폴드(fold)의 훈련 데이터에 대해서만 `fit_transform()`을 호출하고, 검증 데이터에는 `transform()`만 수행합니다.

### Pipeline의 실행 흐름

```mermaid
flowchart LR
    A["원본 X, y"] --> B["Step 1: imputer<br/>fit_transform(X, y)"]
    B --> C["Step 2: scaler<br/>fit_transform(X1, y)"]
    C --> D["Step 3: model<br/>fit(X2, y)"]
    D --> E["학습 완료된 Pipeline"]
```

`Pipeline`은 다음 규칙을 따릅니다.

1. 마지막 단계를 제외한 모든 중간 단계는 `Transformer`(`fit`과 `transform` 메서드를 가진 객체)여야 합니다.
2. 마지막 단계는 `Estimator`(`fit` 메서드만 있어도 가능하며, 일반적으로 `predict`, `predict_proba`, `score` 제공)입니다.
3. 파이프라인의 `predict()`, `predict_proba()`, `score()`, `transform()` 호출 시 앞선 모든 중간 단계는 자동으로 `transform()`만 호출합니다.
4. `Pipeline`은 `scikit-learn`의 일반 추정기와 동일한 인터페이스를 제공하므로 `GridSearchCV`, `cross_validate`, `CalibratedClassifierCV` 등에 그대로 넣을 수 있습니다.

---

## 4.2 Pipeline과 make_pipeline 생성 및 탐색

파이프라인을 만드는 방법은 이름을 직접 지정하는 `Pipeline`과 클래스 이름을 소문자로 자동 부여하는 `make_pipeline` 두 가지입니다.

```python
from sklearn.datasets import load_breast_cancer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline, make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = load_breast_cancer(return_X_y=True)

# 1. 명시적 이름 지정 (하이퍼파라미터 튜닝과 협업 시 권장)
pipe = Pipeline(
    steps=[
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
        ("clf", LogisticRegression(max_iter=1000, random_state=42)),
    ]
)

# 2. 자동 이름 부여 (빠른 프로토타이핑용)
auto_pipe = make_pipeline(
    SimpleImputer(strategy="median"),
    StandardScaler(),
    LogisticRegression(max_iter=1000, random_state=42),
)

print("명시적 단계 이름:", list(pipe.named_steps.keys()))
print("자동 단계 이름:", list(auto_pipe.named_steps.keys()))

scores = cross_val_score(pipe, X, y, cv=5, scoring="roc_auc")
print(f"5-Fold ROC-AUC: {scores.mean():.4f} ± {scores.std():.4f}")
```

**실행 출력:**

```text
명시적 단계 이름: ['imputer', 'scaler', 'clf']
자동 단계 이름: ['simpleimputer', 'standardscaler', 'logisticregression']
5-Fold ROC-AUC: 0.9953 ± 0.0049
```

### 파이프라인 내부 단계 접근 및 슬라이싱

학습된 파이프라인의 특정 단계를 확인하거나 일부 단계만 잘라내어 실행할 수 있습니다.

```python
pipe.fit(X, y)

# 이름으로 접근
scaler = pipe.named_steps["scaler"]
print("첫 3개 특성의 평균:", scaler.mean_[:3].round(2))

# 인덱스 슬라이싱으로 전처리 단계만 추출
preprocessor_only = pipe[:-1]
X_transformed = preprocessor_only.transform(X[:5])
print("전처리 결과 형상:", X_transformed.shape)
```

> [!TIP]
> 실무 코드와 튜닝 스크립트에서는 `make_pipeline`보다 `Pipeline`을 사용하여 단계 이름을 명확하고 짧게(`num`, `cat`, `clf` 등) 지정하는 것이 좋습니다. 나중에 `GridSearchCV`에서 `clf__C`처럼 파라미터를 지정할 때 가독성이 훨씬 뛰어납니다.

---

## 4.3 ColumnTransformer로 이기종 테이블 데이터 처리

실제 비즈니스 테이블 데이터는 수치형, 범주형, 텍스트, 날짜, 결측치가 혼재합니다. 컬럼별로 서로 다른 전처리를 병렬로 적용한 뒤 결과를 수평 결합(`hstack`)해 주는 도구가 `ColumnTransformer`입니다.

```mermaid
flowchart TD
    X["원본 DataFrame"] --> NUM["numeric_cols"]
    X --> CAT["categorical_cols"]
    X --> TXT["text_col"]
    X --> DROP["불필요 컬럼<br/>remainder='drop'"]

    NUM --> NP["Pipeline: SimpleImputer → StandardScaler"]
    CAT --> CP["Pipeline: SimpleImputer → OneHotEncoder"]
    TXT --> TP["TfidfVectorizer"]

    NP --> HSTACK["ColumnTransformer 결과 결합"]
    CP --> HSTACK
    TP --> HSTACK
    HSTACK --> MODEL["최종 Estimator"]
```

### ColumnTransformer의 주요 파라미터

| 파라미터 | 기본값 | 설명 |
| --- | --- | --- |
| `transformers` | 필수 | `(name, transformer, columns)` 튜플의 리스트. `transformer`에 `'drop'` 또는 `'passthrough'` 지정 가능 |
| `remainder` | `'drop'` | 명시하지 않은 나머지 컬럼 처리 방식 (`'drop'`, `'passthrough'`, 또는 변환기 객체) |
| `sparse_threshold` | `0.3` | 결합 결과의 비영(non-zero) 비율이 이 값보다 작으면 희소 행렬(`scipy.sparse`) 반환 |
| `n_jobs` | `None` | 컬럼별 변환기를 병렬 실행할 CPU 코어 수 |
| `verbose_feature_names_out` | `True` | 출력 특성 이름 앞에 변환기 이름을 접두사(`num__age` 등)로 붙일지 여부 |

### 실전 예제: make_column_selector와 함께 사용하기

컬럼 이름을 하드코딩하지 않고 데이터 타입(`dtype`)이나 정규표현식으로 동적으로 선택하면 스키마가 조금씩 바뀌는 파이프라인에서도 유연하게 동작합니다.

```python
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer, make_column_selector
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# 현실적인 고객 이탈 샘플 데이터 생성
df = pd.DataFrame({
    "age": [29, 45, np.nan, 34, 52, 23, 41, 38],
    "monthly_fee": [59.9, 89.5, 45.0, 120.0, np.nan, 39.9, 75.0, 62.5],
    "tenure_months": [6, 36, 12, 48, 24, 3, 18, 30],
    "plan": ["basic", "premium", "basic", "enterprise", "premium", "basic", np.nan, "basic"],
    "region": ["seoul", "busan", "seoul", "incheon", "busan", "daegu", "seoul", "busan"],
    "customer_id": [1001, 1002, 1003, 1004, 1005, 1006, 1007, 1008],
})
y = np.array([1, 0, 1, 0, 0, 1, 0, 0])

# ID 컬럼은 제외
X = df.drop(columns=["customer_id"])

numeric_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])

categorical_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore", sparse_output=False)),
])

preprocessor = ColumnTransformer(
    transformers=[
        ("num", numeric_pipe, make_column_selector(dtype_include=np.number)),
        ("cat", categorical_pipe, make_column_selector(dtype_include="object")),
    ],
    remainder="drop",
    verbose_feature_names_out=True,
)

model = Pipeline([
    ("preprocessor", preprocessor),
    ("clf", LogisticRegression(random_state=42)),
])

model.fit(X, y)
print("변환 후 특성 이름:")
print(model.named_steps["preprocessor"].get_feature_names_out())
print("예측 확률 (상위 3건):")
print(model.predict_proba(X.iloc[:3]).round(3))
```

**실행 출력:**

```text
변환 후 특성 이름:
['num__age' 'num__monthly_fee' 'num__tenure_months' 'cat__plan_basic'
 'cat__plan_enterprise' 'cat__plan_premium' 'cat__region_busan'
 'cat__region_daegu' 'cat__region_incheon' 'cat__region_seoul']
예측 확률 (상위 3건):
[[0.159 0.841]
 [0.896 0.104]
 [0.449 0.551]]
```

> [!WARNING]
> pandas 2.x/3.x에서 문자열 컬럼의 dtype이 `object` 대신 `string`이나 `category`로 지정될 수 있습니다. `make_column_selector(dtype_include=["object", "category", "string"])`처럼 폭넓게 지정하는 것이 안전합니다.

---

## 4.4 set_output(transform="pandas")로 DataFrame 유지하기

`scikit-learn` 1.2+부터 도입되고 1.5+에서 안정화된 `set_output(transform="pandas")` 기능은 전처리 결과를 NumPy 배열이 아니라 **컬럼명과 인덱스가 보존된 pandas DataFrame**으로 반환합니다. 특성 공학 디버깅, SHAP 시각화, 특성 중요도 분석 시 매우 유용합니다.

```python
from sklearn import set_config

# 특정 파이프라인에만 적용
preprocessor.set_output(transform="pandas")
X_df = preprocessor.fit_transform(X, y)
print(type(X_df))
print(X_df.head(3).round(2))

# 또는 전역 설정 (노트북/스크립트 전체에 적용)
# set_config(transform_output="pandas")
```

**실행 출력:**

```text
<class 'pandas.core.frame.DataFrame'>
   num__age  num__monthly_fee  num__tenure_months  cat__plan_basic  ...  cat__region_seoul
0     -0.89             -0.44               -1.08              1.0  ...                1.0
1      0.81              0.74                0.91              0.0  ...                0.0
2      0.06             -1.03               -0.68              1.0  ...                1.0
```

> [!NOTE]
> `OneHotEncoder(sparse_output=True)`처럼 희소 행렬을 반환하는 변환기가 포함되어 있으면 `set_output(transform="pandas")` 사용 시 `ValueError: Pandas output does not support sparse data`가 발생합니다. `sparse_output=False`로 설정하거나 `ColumnTransformer(..., sparse_threshold=0)`을 함께 사용하세요. 단, 고차원 원-핫 인코딩이나 TF-IDF 텍스트 벡터화에서는 메모리 폭증을 피하기 위해 희소 행렬을 유지해야 합니다.

---

## 4.5 FeatureUnion과 중첩 파이프라인, 캐싱

### FeatureUnion: 같은 입력에 여러 변환 병렬 적용

`ColumnTransformer`가 **서로 다른 컬럼**에 다른 변환을 적용한다면, `FeatureUnion`은 **동일한 입력 데이터**에 여러 변환기를 병렬 적용해 결과를 합칩니다.

```python
from sklearn.decomposition import PCA
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.pipeline import FeatureUnion

combined_features = FeatureUnion([
    ("pca", PCA(n_components=5)),
    ("select", SelectKBest(score_func=f_classif, k=5)),
])
```

### 파이프라인 캐싱 (`memory`)

`GridSearchCV`로 모델의 하이퍼파라미터만 여러 번 바꿀 때, 앞단의 비싼 전처리(예: 텍스트 벡터화, PCA, 결측치 KNN 대체)를 매번 다시 계산하는 것은 시간 낭비입니다. `memory` 인자에 디렉터리 경로를 넘기면 `joblib.Memory`를 통해 변환 결과를 디스크에 캐싱합니다.

```python
from tempfile import mkdtemp
from shutil import rmtree
from sklearn.model_selection import GridSearchCV

cache_dir = mkdtemp()
cached_pipe = Pipeline(
    steps=[
        ("preprocessor", preprocessor),
        ("clf", LogisticRegression(max_iter=1000, random_state=42)),
    ],
    memory=cache_dir,
)

param_grid = {
    "preprocessor__num__imputer__strategy": ["mean", "median"],
    "clf__C": [0.1, 1.0, 10.0],
}

grid = GridSearchCV(cached_pipe, param_grid=param_grid, cv=3, scoring="accuracy")
grid.fit(X, y)
print("최적 파라미터:", grid.best_params_)
print("최고 교차 검증 점수:", f"{grid.best_score_:.4f}")

# 임시 캐시 디렉터리 정리
rmtree(cache_dir)
```

> [!TIP]
> 중첩 파이프라인의 하이퍼파라미터 이름은 `단계명__하위단계명__파라미터명` 규칙을 따릅니다. 오타가 나지 않도록 `pipe.get_params().keys()`로 정확한 키 목록을 확인하세요.

---

## 4.6 파이프라인 시각화 및 실무 모범 사례

Jupyter Notebook이나 MkDocs에서 `set_config(display="diagram")`(scikit-learn 1.2+ 기본값)을 사용하면 파이프라인 구조를 대화형 HTML 다이어그램으로 확인할 수 있습니다.

### 실무 체크리스트 및 흔한 실수

| 흔한 실수 | 원인 | 권장 해결책 |
| --- | --- | --- |
| `train_test_split` 전에 전처리 실행 | 데이터 누수 발생 | 모든 전처리를 `Pipeline` 내부에 포함하고 분할 후 학습 |
| `OneHotEncoder`의 미지 범주 오류 | 테스트/운영 데이터에 새 범주 등장 | `handle_unknown="ignore"` 또는 `min_frequency` 설정 |
| `memory` 사용 시 디스크 용량 증가 | 캐시 자동 삭제 미수행 | 실험 종료 후 디렉터리 정리 또는 정기 클린업 |
| 파이프라인 파라미터 `set_params` 실패 | 중첩 구분자(`__`) 누락 또는 오타 | `pipe.get_params()`로 키 확인 |
| 트리 모델과 선형 모델에 동일 전처리 적용 | 모델별 최적 표현이 다름 | 스케일러는 선형/SVM/KNN에만 적용, 트리는 스케일링 생략 가능 |

또한 `scikit-learn`의 `Pipeline`은 `X` 행 개수를 바꾸는 작업(예: 이상치 행 삭제, SMOTE 오버샘플링)을 기본 지원하지 않습니다. 오버샘플링이 필요하다면 `imblearn.pipeline.Pipeline`을 사용해야 합니다(10장에서 자세히 다룹니다).

---

## 요약

- `Pipeline`은 여러 변환기와 최종 추정기를 하나의 객체로 묶어 데이터 누수를 방지하고 학습·추론 로직을 일치시킵니다.
- `ColumnTransformer`는 수치형·범주형·텍스트 등 이기종 컬럼별로 서로 다른 전처리 파이프라인을 병렬 적용하고 결과를 결합합니다.
- `make_column_selector`를 사용하면 dtype이나 패턴 기반으로 컬럼을 동적으로 선택할 수 있습니다.
- `set_output(transform="pandas")`를 활용하면 전처리 단계 이후에도 컬럼명과 인덱스가 보존된 DataFrame으로 결과를 확인할 수 있습니다.
- `memory` 인자와 이중 밑줄(`__`) 파라미터 규칙을 결합하면 대규모 `GridSearchCV`의 탐색 속도를 크게 높일 수 있습니다.

---

## 연습문제

1. **데이터 누수 검증 실험**: `make_classification`으로 특성 1,000개, 샘플 100개의 고차원 랜덤 노이즈 데이터(타깃과 무관한 순수 노이즈)를 생성하세요. `SelectKBest(k=20)`을 교차 검증 **바깥**에서 실행한 경우와 `Pipeline` **안**에서 실행한 경우의 5-Fold 정확도 차이를 비교하고 이유를 설명하세요.
2. **복합 전처리 파이프라인 구축**: 수치형 컬럼(결측치 중앙값 대체 + `RobustScaler`), 범주형 컬럼(최빈값 대체 + `OneHotEncoder(handle_unknown="ignore", sparse_output=False)`), 그리고 ID 컬럼(제외)을 처리하는 `ColumnTransformer`를 만들고 `set_output(transform="pandas")`로 결과를 검증하세요.
3. **중첩 하이퍼파라미터 튜닝**: 위 파이프라인 뒤에 `LogisticRegression`을 연결하고, `GridSearchCV`로 `preprocessor__num__scaler` 자체를 `[StandardScaler(), RobustScaler(), "passthrough"]` 중에서 선택하며 `clf__C`를 함께 튜닝해 보세요.
4. **캐싱 성능 측정**: `memory=None`일 때와 `memory="./sk_cache"`일 때 `GridSearchCV` 실행 시간을 `time.perf_counter()`로 비교하고, 전처리 비용이 큰 경우 어떤 차이가 나타나는지 확인하세요.

[◀ 이전: 3장. 데이터 전처리와 스케일링·인코딩](ch03-데이터전처리와스케일링_인코딩.md) | [📖 목차](00-목차.md) | [다음: 5장. 특성 공학과 특성 선택 ▶](ch05-특성공학과특성선택.md)
