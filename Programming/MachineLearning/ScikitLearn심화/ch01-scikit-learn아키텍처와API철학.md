# 1장. scikit-learn 아키텍처와 API 철학

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 데이터 분할과 교차 검증 심화 ▶](ch02-데이터분할과교차검증심화.md)

---

수많은 머신러닝 라이브러리가 등장하고 사라졌지만, 정형(Tabular) 데이터 분석과 전통적 머신러닝 생태계의 공통 언어는 여전히 **scikit-learn**입니다. XGBoost, LightGBM, CatBoost, Optuna, imbalanced-learn 같은 외부 라이브러리조차 scikit-learn의 API 규약(`fit`, `transform`, `predict`, `get_params`, `set_params`)을 따릅니다.

이 장에서는 단순히 메서드를 호출하는 수준을 넘어, **scikit-learn이 내부적으로 어떤 설계 철학과 객체 계층으로 움직이는지**, 그리고 `set_output(transform="pandas")`나 `Metadata Routing` 같은 최신(1.5+) 기능이 실무 파이프라인 설계에 어떤 차이를 만드는지 깊이 살펴봅니다.

---

## 1.1 왜 scikit-learn의 설계 철학을 이해해야 하는가?

실무에서 머신러닝 코드가 망가지는 가장 흔한 이유는 알고리즘을 몰라서가 아닙니다. **전처리 객체, 특성 선택기, 모델, 교차 검증기가 서로 다른 인터페이스로 흩어져 있어 상태(state)를 제어하지 못하기 때문**입니다.

scikit-learn은 2013년 Buitinck 등이 발표한 논문 *API design for machine learning software: experiences from the scikit-learn project*에서 정립한 **5대 설계 원칙**을 지금까지 일관되게 지켜 왔습니다.

| 설계 원칙 | 핵심 의미 | 실무에서의 장점 |
|---|---|---|
| **일관성 (Consistency)** | 모든 객체가 `fit`, `transform`, `predict` 등 제한된 메서드 집합을 공유 | 모델 교체 비용이 극도로 낮아짐 (`LogisticRegression` ↔ `HistGradientBoostingClassifier`) |
| **검사 가능성 (Inspection)** | 생성자 하이퍼파라미터와 학습 결과(끝에 `_`가 붙는 속성)가 모두 공개 속성으로 노출 | 디버깅·로깅·재현성 확보, `coef_`, `n_features_in_` 직접 조회 가능 |
| **비증식 (Non-proliferation of classes)** | 알고리즘만 클래스로 표현하고, 데이터는 표준 NumPy/SciPy/pandas 객체 그대로 사용 | 별도의 전용 데이터 컨테이너 학습 부담 없음 |
| **합성 (Composition)** | 기존 추정기를 조합해 새로운 추정기(`Pipeline`, `ColumnTransformer`, `StackingClassifier`) 생성 | 전처리와 모델을 하나의 원자적 단위로 캡슐화해 데이터 누수 차단 |
| **합리적 기본값 (Sensible defaults)** | 대부분의 파라미터에 바로 실행 가능한 기본값 제공 | 빠른 베이스라인 구축 후 필요한 하이퍼파라미터만 점진적 튜닝 |

![scikit-learn 파이프라인 아키텍처](images/sklearn-pipeline-architecture.svg)

위 다이어그램처럼 원본 DataFrame이 `ColumnTransformer` → `특성 선택` → `추정기`를 거쳐 교차 검증과 예측으로 흘러갈 수 있는 이유는, 각 단계가 **동일한 Estimator 계약(Contract)**을 구현하기 때문입니다.

---

## 1.2 핵심 인터페이스 계층: Estimator, Transformer, Predictor

scikit-learn의 모든 모델과 전처리기는 크게 네 가지 역할(인터페이스)로 구분됩니다. 공식적으로 엄격한 추상 베이스 클래스(ABC) 대신 **덕 타이핑(Duck Typing) + Mixin + BaseEstimator** 조합을 사용합니다.

### 역할별 핵심 메서드

1. **Estimator (`BaseEstimator`)**
   - 데이터로부터 파라미터를 학습하는 모든 객체의 기본 단위입니다.
   - `fit(X, y=None)` 메서드를 구현하고, 학습된 자기 자신(`self`)을 반환합니다.
   - `get_params(deep=True)`와 `set_params(**params)`를 상속받아 하이퍼파라미터 탐색(`GridSearchCV` 등)에 바로 투입될 수 있습니다.

2. **Transformer (`TransformerMixin`)**
   - 입력 데이터 `X`를 변환하는 객체입니다. (`StandardScaler`, `SimpleImputer`, `OneHotEncoder`, `PCA` 등)
   - `transform(X)`를 구현하며, `TransformerMixin`이 `fit(X, y).transform(X)`를 호출하는 `fit_transform(X, y=None)` 기본 구현을 제공합니다. (단, 일부 변환기는 성능·정확도를 위해 `fit_transform`을 직접 오버라이드합니다. 예: `TargetEncoder`!)

3. **Predictor (`ClassifierMixin`, `RegressorMixin`, `ClusterMixin`)**
   - 학습된 상태를 바탕으로 새로운 데이터의 타깃을 예측합니다.
   - `predict(X)`는 필수이며, 분류기는 `predict_proba(X)` 또는 `decision_function(X)`를 추가로 제공합니다.
   - 각 Mixin은 기본 `score(X, y)` 메서드(분류는 정확도, 회귀는 $R^2$)를 제공합니다.

4. **Model (Meta-Estimator)**
   - 내부에 다른 Estimator를 품고 있는 상위 객체입니다. (`Pipeline`, `ColumnTransformer`, `GridSearchCV`, `CalibratedClassifierCV`, `BaggingClassifier` 등)
   - `step_name__param_name` 형태의 이중 밑줄(`__`) 표기법으로 내부 파라미터를 재귀적으로 탐색·수정합니다.

### BaseEstimator의 핵심 규칙: `__init__`와 후행 밑줄(`_`)

```python
import numpy as np
from sklearn.base import BaseEstimator
from sklearn.linear_model import Ridge

# 생성자 인자는 모두 키워드 인자로 그대로 self.<name>에 저장된다
model = Ridge(alpha=2.5, solver="auto")

print("get_params():", model.get_params())
print("학습 전 hasattr(coef_):", hasattr(model, "coef_"))

X = np.array([[1.0, 2.0], [2.0, 1.0], [3.0, 4.0], [4.0, 3.0]])
y = np.array([3.0, 3.0, 7.0, 7.0])

returned = model.fit(X, y)
print("fit 반환값 is self:", returned is model)
print("학습 후 coef_:", np.round(model.coef_, 4))
print("학습된 입력 특성 수 n_features_in_:", model.n_features_in_)
```

실행 결과 예시:

```text
get_params(): {'alpha': 2.5, 'copy_X': True, 'fit_intercept': True, 'max_iter': None, 'positive': False, 'random_state': None, 'solver': 'auto', 'tol': 0.0001}
학습 전 hasattr(coef_): False
fit 반환값 is self: True
학습 후 coef_: [0.7692 0.7692]
학습된 입력 특성 수 n_features_in_: 2
```

> [!IMPORTANT]
> scikit-learn에서 **속성 이름 끝에 밑줄(`_`)이 붙어 있으면** "반드시 `fit()` 호출 이후에만 생성되는 학습된 상태(fitted attribute)"라는 규약입니다. 반대로 `alpha`, `max_depth`처럼 사용자가 생성자에 넘기는 하이퍼파라미터는 절대 밑줄로 끝나지 않으며, `fit()` 내부에서도 원본 하이퍼파라미터 속성을 덮어쓰지 않습니다.

---

## 1.3 `clone()`, `get_params()`, `set_params()`의 내부 동작

교차 검증(`cross_validate`)이나 튜닝(`GridSearchCV`)을 실행할 때 scikit-learn은 사용자가 넘긴 모델 객체를 **그대로 재사용하지 않습니다**. 먼저 `sklearn.base.clone()`으로 **하이퍼파라미터만 복사한 미학습(unfitted) 복제본**을 폴드 개수만큼 만듭니다.

```python
from sklearn.base import clone
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
import numpy as np

pipe = make_pipeline(
    StandardScaler(),
    LogisticRegression(C=0.5, max_iter=500, random_state=42),
)

X = np.array([[0.1, 1.0], [1.2, 0.4], [2.1, 1.8], [3.0, 2.5]])
y = np.array([0, 0, 1, 1])

# 원본 파이프라인 학습
pipe.fit(X, y)

# clone()은 학습된 상태(coef_, mean_ 등)를 버리고 파라미터만 복제한다
fresh_pipe = clone(pipe)

print("원본 학습 여부:", hasattr(pipe.named_steps["logisticregression"], "coef_"))
print("복제본 학습 여부:", hasattr(fresh_pipe.named_steps["logisticregression"], "coef_"))
print("중첩 파라미터 조회:", list(fresh_pipe.get_params(deep=True).keys()))

# 이중 밑줄(__) 문법으로 내부 스텝 파라미터 변경
fresh_pipe.set_params(logisticregression__C=2.0, standardscaler__with_std=False)
print("변경된 C:", fresh_pipe.get_params()["logisticregression__C"])
print("변경된 with_std:", fresh_pipe.get_params()["standardscaler__with_std"])
```

실행 결과 예시:

```text
원본 학습 여부: True
복제본 학습 여부: False
중첩 파라미터 조회: ['memory', 'steps', 'verbose', 'standardscaler', 'logisticregression', 'standardscaler__copy', 'standardscaler__with_mean', 'standardscaler__with_std', 'logisticregression__C', ...]
변경된 C: 2.0
변경된 with_std: False
```

`clone()`이 제대로 동작하려면 `BaseEstimator`를 상속하는 모든 클래스의 `__init__`이 다음 규칙을 지켜야 합니다.

- `*args`, `**kwargs` 가변 인자를 사용하지 않고 모든 파라미터를 명시적 이름으로 선언할 것
- `__init__` 내부에서 파라미터 값을 가공·변형하거나 데이터를 검증하지 말 것 (검증과 변환은 반드시 `fit()`에서 수행)
- 전달받은 인자를 같은 이름의 인스턴스 속성(`self.param = param`)으로 그대로 저장할 것

이 규칙은 16장에서 직접 커스텀 Transformer/Estimator를 작성할 때도 그대로 적용됩니다.

---

## 1.4 전역 설정과 Pandas 출력 보존: `set_output(transform="pandas")`

전통적으로 scikit-learn의 변환기는 출력으로 NumPy `ndarray`를 반환했습니다. 이 때문에 `StandardScaler`나 `ColumnTransformer`를 한 번만 통과해도 컬럼 이름과 DataFrame 인덱스가 모두 사라져, 이후 단계에서 어떤 특성이 무엇인지 추적하기 어려웠습니다.

scikit-learn 1.2에서 도입되고 1.4~1.5에서 안정화된 **Output Container API (`set_output`)**를 사용하면 파이프라인 전반에서 `pandas.DataFrame`(또는 `polars.DataFrame`)을 그대로 유지할 수 있습니다.

```python
import pandas as pd
import sklearn
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# 1) 전역 설정: 프로세스 내 모든 변환기가 pandas DataFrame 반환
# sklearn.set_config(transform_output="pandas")

# 2) 권장 방식: 특정 파이프라인 객체에만 명시적으로 적용
df = pd.DataFrame(
    {
        "age": [25.0, 34.0, None, 48.0],
        "income": [4200.0, 5800.0, 5100.0, 7300.0],
        "plan": ["basic", "pro", "basic", "enterprise"],
    },
    index=["u1", "u2", "u3", "u4"],
)

preprocessor = ColumnTransformer(
    transformers=[
        (
            "num",
            Pipeline(
                [
                    ("imputer", SimpleImputer(strategy="median")),
                    ("scaler", StandardScaler()),
                ]
            ),
            ["age", "income"],
        ),
        (
            "cat",
            OneHotEncoder(sparse_output=False, handle_unknown="ignore"),
            ["plan"],
        ),
    ],
    verbose_feature_names_out=True,
)
preprocessor.set_output(transform="pandas")

transformed = preprocessor.fit_transform(df)
print(type(transformed))
print(transformed.round(3))
```

실행 결과 예시:

```text
<class 'pandas.core.frame.DataFrame'>
    num__age  num__income  cat__plan_basic  cat__plan_enterprise  cat__plan_pro
u1    -1.265       -1.258              1.0                   0.0            0.0
u2    -0.165        0.180              0.0                   0.0            1.0
u3    -0.055       -0.449              1.0                   0.0            0.0
u4     1.485        1.528              0.0                   1.0            0.0
```

> [!TIP]
> `OneHotEncoder`를 `set_output(transform="pandas")`와 함께 사용할 때는 반드시 `sparse_output=False`를 지정하세요. pandas DataFrame은 기본적으로 SciPy 희소 행렬(CSR) 출력을 그대로 담지 못하므로 `sparse_output=True` 상태에서는 오류가 발생합니다. 고카디널리티(범주 수 수천 개 이상)로 메모리 절약이 중요할 때는 `set_output`을 끄고 희소 행렬을 유지하는 것이 유리합니다.

### `sklearn.config_context`로 안전하게 설정 범위 제한하기

전역 `sklearn.set_config()`는 노트북 셀이나 테스트 코드 사이에서 부작용을 남길 수 있습니다. 일시적으로 설정을 바꿀 때는 컨텍스트 매니저를 사용하세요.

```python
import sklearn

with sklearn.config_context(transform_output="pandas", display="diagram"):
    out = preprocessor.fit_transform(df)
    print(list(out.columns))
```

- `display="diagram"`: Jupyter 환경에서 파이프라인을 클릭 가능한 인터랙티브 HTML 다이어그램으로 렌더링합니다.
- `assume_finite=True`: NaN/Inf 검사를 생략해 대규모 추론 속도를 소폭 높이지만, **결측치나 무한대가 들어와도 조용히 망가질 수 있으므로** 검증된 환경에서만 제한적으로 사용합니다.

---

## 1.5 검증 유틸리티와 sklearn 1.5+의 `Metadata Routing`

### `check_is_fitted`와 입력 검증

scikit-learn의 모든 내장 추정기는 내부적으로 `sklearn.utils.validation`의 도구로 안전성을 보장합니다.

- `check_is_fitted(estimator)`: 학습 전 `predict()`나 `transform()`을 호출하면 즉시 `NotFittedError`를 발생시킵니다.
- `validate_data` / `check_X_y` / `check_array`: 입력 차원(2D 여부), dtype, 유한성(NaN/Inf), 특성 이름(`feature_names_in_`)과 특성 개수(`n_features_in_`) 불일치를 검사합니다.

```python
from sklearn.exceptions import NotFittedError
from sklearn.linear_model import LogisticRegression
from sklearn.utils.validation import check_is_fitted

clf = LogisticRegression()
try:
    check_is_fitted(clf)
except NotFittedError as e:
    print("예외 발생:", e)
```

```text
예외 발생: This LogisticRegression instance is not fitted yet. Call 'fit' with appropriate arguments before using this estimator.
```

### Metadata Routing: `sample_weight`, `groups`의 명시적 라우팅

예전에는 `Pipeline` 안에서 `sample_weight`를 특정 스텝(예: 마지막 분류기)에만 전달하려면 `pipe.fit(X, y, clf__sample_weight=w)`처럼 번거로운 접두어 우회를 써야 했고, `GridSearchCV` + `GroupKFold` + `sample_weight`를 동시에 쓰면 메타데이터가 어디로 가는지 모호했습니다.

scikit-learn 1.3부터 도입되고 1.5+에서 폭넓게 지원되는 **Metadata Routing**은 메타데이터(`sample_weight`, `groups` 등)가 어떤 하위 Estimator의 어떤 메서드(`fit`, `score`, `split`)로 흘러갈지 명시적으로 선언할 수 있게 해 줍니다.

```python
import numpy as np
import sklearn
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

rng = np.random.default_rng(42)
X = rng.normal(size=(100, 4))
y = (X[:, 0] + X[:, 1] > 0).astype(int)
sample_weight = rng.uniform(0.5, 3.0, size=100)

with sklearn.config_context(enable_metadata_routing=True):
    pipe = Pipeline(
        [
            ("scaler", StandardScaler()),
            (
                "clf",
                LogisticRegression().set_fit_request(sample_weight=True),
            ),
        ]
    )
    # scaler는 sample_weight를 요청하지 않았으므로 자동으로 clf에만 전달된다
    scores = cross_val_score(
        pipe,
        X,
        y,
        cv=5,
        scoring="roc_auc",
        params={"sample_weight": sample_weight},
    )

print("폴드별 ROC-AUC:", np.round(scores, 4))
print("평균 ROC-AUC:", round(scores.mean(), 4))
```

실행 결과 예시:

```text
폴드별 ROC-AUC: [1.     1.     1.     1.     0.99]
평균 ROC-AUC: 0.998
```

> [!WARNING]
> `enable_metadata_routing=True`를 켜면, 어떤 하위 추정기가 메타데이터를 **받을지(`True`) 무시할지(`False`)** 명시하지 않았을 때 `UnsetMetadataPassedError`가 발생합니다. 실무에서는 파이프라인의 모든 스텝에서 의도를 명확히 드러내어 “가중치가 조용히 무시되는 버그”를 방지하는 용도로 활용하세요.

---

## 1.6 실무 모범 사례와 흔한 안티패턴

### 모범 사례
- **항상 `sklearn.utils.check_random_state` 또는 정수 `random_state`를 고정**하여 실험 재현성을 확보합니다.
- **학습된 속성(`coef_`, `classes_`, `feature_names_in_`, `n_features_in_`)을 로깅**하여 모델 레지스트리에 저장된 아티팩트와 입력 스키마를 대조합니다.
- 파이프라인 단위로 `set_output(transform="pandas")`를 설정해 전역 상태 오염을 피하고 컬럼명 가독성을 높입니다.

### 흔한 안티패턴
- **잘못된 `fit_transform` 호출**: 테스트 데이터나 신규 운영 데이터에 `scaler.fit_transform(X_test)`를 호출하면 학습 분포가 덮어씌워집니다. 반드시 학습 데이터에만 `fit_transform`, 검증·테스트·운영 데이터에는 `transform`만 호출합니다.
- **원본 DataFrame 컬럼 순서 가정**: 추론 시 컬럼 순서가 바뀌거나 누락되면 NumPy 기반 모델이 조용히 엉뚱한 특성을 곱할 수 있습니다. scikit-learn 1.0+은 `feature_names_in_`으로 이를 경고/검증하므로 **항상 학습 시와 동일한 DataFrame 컬럼명으로 입력**하세요.
- **동일 Estimator 인스턴스를 루프에서 재사용**: `clone()` 없이 같은 객체를 여러 폴드에서 학습하면 이전 폴드의 상태가 남거나 메타데이터가 섞일 수 있습니다.

---

## 요약

- scikit-learn은 **일관성, 검사 가능성, 비증식, 합성, 합리적 기본값**의 5대 설계 원칙으로 유지됩니다.
- 모든 객체는 `BaseEstimator` + Mixin 조합으로 `fit`/`transform`/`predict`/`score` 인터페이스를 공유하며, 학습된 속성은 이름 끝에 `_`가 붙습니다.
- `clone()`, `get_params()`, `set_params()`는 `GridSearchCV`와 `cross_validate`가 모델 상태를 격리하고 중첩 하이퍼파라미터(`step__param`)를 제어하는 핵심 메커니즘입니다.
- `set_output(transform="pandas")`와 `Metadata Routing`을 활용하면 컬럼명 보존과 메타데이터(`sample_weight`, `groups`) 전달이 훨씬 안전하고 명시적이 됩니다.

---

## 연습문제

1. **API 계약 검증**: `StandardScaler`, `LogisticRegression`, `Pipeline` 객체 각각에 대해 `fit()` 전후로 달라지는 공개 속성(`dir(obj)`에서 `_`로 끝나는 속성)을 비교하는 파이썬 스크립트를 작성하세요.
2. **`clone()` 동작 확인**: `StandardScaler` + `Ridge` 파이프라인을 학습시킨 뒤 `clone()`으로 복제했을 때, 어떤 속성이 유지되고 어떤 속성이 제거되는지 확인하고, `set_params()`로 `ridge__alpha` 값을 변경해 재학습하세요.
3. **`set_output` 실험**: 수치형 컬럼 3개와 범주형 컬럼 2개(결측치 포함)를 가진 DataFrame을 만들고, `ColumnTransformer` + `set_output(transform="pandas")`로 변환해 원본 인덱스(`index`)와 생성된 컬럼명(`get_feature_names_out()`)이 보존되는지 검증하세요.
4. **Metadata Routing 실습**: `enable_metadata_routing=True` 환경에서 `sample_weight`를 `LogisticRegression.fit()`과 `accuracy_score`(또는 `roc_auc`) 모두에 전달할 때 `UnsetMetadataPassedError` 없이 동작하도록 `set_fit_request`를 설정하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 데이터 분할과 교차 검증 심화 ▶](ch02-데이터분할과교차검증심화.md)
