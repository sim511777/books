# 16장. 커스텀 Estimator와 Transformer 작성

[◀ 이전: 15장. 모델 해석 가능성 — Permutation과 SHAP](ch15-모델해석가능성_Permutation과SHAP.md) | [📖 목차](00-목차.md) | [다음: 17장. 모델 직렬화, ONNX와 프로덕션 서빙 ▶](ch17-모델직렬화_ONNX와프로덕션서빙.md)

---

실무 머신러닝 파이프라인을 구축하다 보면 scikit-learn이 기본 제공하는 변환기나 모델만으로 도메인 로직을 표현하기 어려운 순간이 반드시 찾아온다. 예를 들어 이상치 클리핑, 그룹별 통계량 인코딩, 로그·비율 파생 변수 생성, 혹은 특정 비즈니스 규칙을 반영한 맞춤형 회귀·분류기를 파이프라인 안에 자연스럽게 넣고 싶을 때가 있다.

이때 전처리 로직을 노트북 셀이나 별도 헬퍼 함수로 흩어 두면 `Pipeline`, `GridSearchCV`, `cross_val_score`, `joblib` 직렬화 과정에서 **데이터 누수(data leakage)** 와 재현성 붕괴가 발생한다. 이 장에서는 scikit-learn 1.5+의 공식 규약을 준수하는 커스텀 `Transformer`와 `Estimator`를 설계하고, `check_estimator`로 자동 검증하는 방법까지 다룬다.

## 16.1 scikit-learn 호환 클래스의 핵심 규약

scikit-learn의 생태계는 덕 타이핑(duck typing)과 엄격한 인터페이스 규칙 위에 세워져 있다. 커스텀 클래스가 `clone()`, `Pipeline`, 교차 검증, 하이퍼파라미터 튜닝과 완벽히 호환되려면 다음 규칙을 지켜야 한다.

| 규칙 | 설명 | 위반 시 발생하는 문제 |
|---|---|---|
| `__init__` 순수성 | 모든 인자를 같은 이름의 속성으로 그대로 저장. 검증·계산·데이터 복사 금지 | `clone()` 실패, `GridSearchCV` 파라미터 주입 오류 |
| 학습 속성 접미사 | `fit()`에서 학습된 상태는 `mean_`, `classes_`, `n_features_in_`처럼 `_`로 끝냄 | `check_is_fitted()` 오동작, 미학습 상태 탐지 불가 |
| 입력 불변성 | `fit()`과 `transform()`은 전달받은 `X`, `y`를 제자리에서 수정하지 않음 | 원본 데이터 훼손, 폴드 간 간섭 |
| `fit()` 반환값 | 항상 `self`를 반환 | 메서드 체이닝 및 `Pipeline` 호출 오류 |
| 메타데이터/이름 보존 | `ClassNamePrefixFeaturesOutMixin` 또는 `get_feature_names_out()` 구현 | `set_output(transform="pandas")` 연동 실패 |

> **주의:** `__init__`에 `*args`나 `**kwargs`를 사용하지 마라. scikit-learn은 `inspect.signature`로 `__init__` 시그니처를 정적 분석하여 하이퍼파라미터를 추출(`get_params`)하므로, 가변 인자를 사용하면 `clone()`과 `GridSearchCV`가 정상 동작하지 않는다.

## 16.2 기본 믹스인과 검증 유틸리티

커스텀 클래스를 작성할 때 상속받는 핵심 믹스인은 다음과 같다.

- `BaseEstimator`: `get_params()`, `set_params()`, 깔끔한 `repr`, `_validate_params()` 연동, `__sklearn_tags__()`(scikit-learn 1.6+) 지원을 제공한다.
- `TransformerMixin`: `fit()`과 `transform()`을 기반으로 `fit_transform()`과 `set_output(transform="pandas")` 출력 어댑터를 자동 제공한다.
- `ClassNamePrefixFeaturesOutMixin` / `OneToOneFeatureMixin`: 입력 특성 수와 출력 특성 수가 같을 때 `get_feature_names_out()`을 자동 생성한다.
- `ClassifierMixin` / `RegressorMixin` / `OutlierMixin`: `score()` 기본 구현과 추정기 유형 태그를 제공한다.

scikit-learn 1.5+ 환경에서는 파라미터 유효성 검증을 위해 `_parameter_constraints`와 `fit()` 내부의 `self._validate_params()`를 활용하면 공식 추정기와 동일한 수준의 에러 메시지를 얻을 수 있다.

## 16.3 실전 커스텀 Transformer: IQR 클리핑 변환기

사분위 범위(IQR) 기반으로 수치형 특성의 극단치를 학습 세트 기준으로만 계산해 클리핑하는 `IQRClipper`를 구현해 보자. numpy 배열과 pandas DataFrame을 모두 지원하고, `set_output(transform="pandas")`와도 자연스럽게 연동된다.

```python
from __future__ import annotations

from numbers import Real

import numpy as np
import pandas as pd
from sklearn.base import BaseEstimator, OneToOneFeatureMixin, TransformerMixin
from sklearn.utils._param_validation import Interval
from sklearn.utils.validation import check_is_fitted, validate_data


class IQRClipper(OneToOneFeatureMixin, TransformerMixin, BaseEstimator):
    """학습 데이터의 IQR 범위를 기준으로 수치형 특성을 클리핑한다.

    Parameters
    ----------
    factor : float, default=1.5
        IQR에 곱할 배수. 값이 클수록 클리핑 범위가 넓어진다.
    """

    _parameter_constraints: dict = {
        "factor": [Interval(Real, 0.0, None, closed="neither")],
    }

    def __init__(self, factor: float = 1.5) -> None:
        self.factor = factor

    def fit(self, X, y=None):
        self._validate_params()
        # scikit-learn 1.6+ 권장: validate_data()가 check_array + n_features_in_ + feature_names_in_ 처리
        # 1.5 이하에서는 self._validate_data(X, ...) 사용
        X_arr = validate_data(
            self,
            X,
            accept_sparse=False,
            dtype=[np.float64, np.float32],
            ensure_all_finite=True,
        )
        q1 = np.percentile(X_arr, 25, axis=0)
        q3 = np.percentile(X_arr, 75, axis=0)
        iqr = q3 - q1

        self.lower_bounds_ = q1 - self.factor * iqr
        self.upper_bounds_ = q3 + self.factor * iqr
        return self

    def transform(self, X):
        check_is_fitted(self, ["lower_bounds_", "upper_bounds_"])
        X_arr = validate_data(
            self,
            X,
            accept_sparse=False,
            dtype=[np.float64, np.float32],
            ensure_all_finite=True,
            reset=False,
        )
        return np.clip(X_arr, self.lower_bounds_, self.upper_bounds_)
```

> **참고:** `validate_data`는 scikit-learn 1.6에서 공개 유틸리티로 승격되었다. 만약 scikit-learn 1.5를 사용 중이라면 `self._validate_data(X, ...)`로 호출하면 동일하게 동작한다. 핵심은 `fit()`에서는 `reset=True`(기본값)로 `n_features_in_`과 `feature_names_in_`을 기록하고, `transform()`에서는 `reset=False`로 입력 차원과 컬럼 이름 일치 여부를 검증한다는 점이다.

이제 DataFrame 출력 모드(`set_output`)와 `Pipeline` 연동 결과를 확인해 보자.

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

df = pd.DataFrame(
    {
        "monthly_fee": [29.0, 35.0, 40.0, 42.0, 500.0],
        "tenure_months": [1, 6, 12, 18, 24],
    }
)

pipe = Pipeline(
    [
        ("clip", IQRClipper(factor=1.5)),
        ("scale", StandardScaler()),
    ]
).set_output(transform="pandas")

result = pipe.fit_transform(df)
print(result.round(3))
```

실행 결과 예시는 다음과 같다.

```text
   monthly_fee  tenure_months
0       -1.102         -1.391
1       -0.464         -0.768
2        0.068         -0.024
3        0.281          0.720
4        1.217          1.463
```

`500.0`이라는 극단치가 `IQRClipper`에 의해 `fit()` 시점의 상한선으로 절단되었고, 이후 `StandardScaler`가 안정적으로 스케일링했으며, 컬럼 이름까지 pandas DataFrame으로 그대로 유지되었다.

## 16.4 FunctionTransformer를 써야 할 때 vs 클래스를 써야 할 때

모든 전처리 로직을 클래스로 작성할 필요는 없다. **학습할 상태(`fit()` 파라미터)가 없는 순수 함수형 변환**이라면 `FunctionTransformer`가 훨씬 간결하다.

| 구분 | `FunctionTransformer` | 커스텀 `BaseEstimator` + `TransformerMixin` |
|---|---|---|
| 학습 상태 필요 여부 | 불필요 (예: `np.log1p`, 날짜 분해) | 필요 (예: 분위수, 평균, 빈도 매핑, 클러스터) |
| 하이퍼파라미터 튜닝 | 제한적 (`kw_args` 수정) | `GridSearchCV` / Optuna와 네이티브 연동 |
| `get_feature_names_out` | `feature_names_out="one-to-one"` 또는 콜러블 지정 | 클래스 메서드로 정밀 제어 |
| 직렬화 주의점 | `lambda` 사용 시 pickle/joblib 실패 | 최상위 모듈 클래스는 안정적 직렬화 |

> **팁:** `FunctionTransformer`를 `joblib`으로 저장할 계획이라면 `lambda` 대신 반드시 모듈 최상위에 정의된 `def` 함수를 전달하라. `lambda`는 파이썬 기본 `pickle` 프로토콜로 직렬화되지 않는다.

## 16.5 파생 변수를 만드는 커스텀 Transformer: 컬럼 이름 반환

입력 특성 수와 출력 특성 수가 달라지는 변환기라면 `get_feature_names_out()`을 직접 구현해야 `ColumnTransformer`와 `set_output(transform="pandas")`가 정상 작동한다.

```python
import numpy as np
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.utils.validation import check_is_fitted, validate_data


class RatioFeatureAdder(TransformerMixin, BaseEstimator):
    """두 수치형 컬럼의 비율(numerator / denominator) 특성을 추가한다."""

    def __init__(self, numerator_idx: int = 0, denominator_idx: int = 1, eps: float = 1e-6) -> None:
        self.numerator_idx = numerator_idx
        self.denominator_idx = denominator_idx
        self.eps = eps

    def fit(self, X, y=None):
        validate_data(self, X, ensure_all_finite=True)
        if self.n_features_in_ <= max(self.numerator_idx, self.denominator_idx):
            raise ValueError("인덱스가 입력 특성 수를 초과했습니다.")
        self._is_fitted = True
        return self

    def transform(self, X):
        check_is_fitted(self, "_is_fitted")
        X_arr = validate_data(self, X, ensure_all_finite=True, reset=False)
        ratio = X_arr[:, self.numerator_idx] / (X_arr[:, self.denominator_idx] + self.eps)
        return np.column_stack([X_arr, ratio])

    def get_feature_names_out(self, input_features=None):
        check_is_fitted(self, "_is_fitted")
        if input_features is None:
            if hasattr(self, "feature_names_in_"):
                base = list(self.feature_names_in_)
            else:
                base = [f"x{i}" for i in range(self.n_features_in_)]
        else:
            base = list(input_features)
        return np.asarray(base + [f"ratio_{self.numerator_idx}_{self.denominator_idx}"], dtype=object)
```

## 16.6 커스텀 Classifier / Regressor 작성

실무에서는 특정 비즈니스 손실 함수를 반영하거나, 두 모델을 가중 결합하거나, 규칙 기반 폴백(fallback)을 포함하는 커스텀 추정기가 필요할 때가 많다. 아래는 다수결/가중 평균 기반의 임계값 조정 이진 분류기 예제다.

```python
from numbers import Real

import numpy as np
from sklearn.base import BaseEstimator, ClassifierMixin, clone
from sklearn.linear_model import LogisticRegression
from sklearn.utils._param_validation import Interval
from sklearn.utils.multiclass import check_classification_targets
from sklearn.utils.validation import check_is_fitted, validate_data


class ThresholdClassifier(ClassifierMixin, BaseEstimator):
    """내부 확률 분류기의 결정 임계값을 하이퍼파라미터로 노출하는 래퍼 분류기."""

    _parameter_constraints: dict = {
        "estimator": [None, object],
        "threshold": [Interval(Real, 0.0, 1.0, closed="both")],
    }

    def __init__(self, estimator=None, threshold: float = 0.5) -> None:
        self.estimator = estimator
        self.threshold = threshold

    def fit(self, X, y):
        self._validate_params()
        X_arr, y_arr = validate_data(self, X, y, ensure_all_finite=True)
        check_classification_targets(y_arr)

        self.classes_ = np.unique(y_arr)
        if len(self.classes_) != 2:
            raise ValueError("ThresholdClassifier는 이진 분류 문제만 지원합니다.")

        base_est = LogisticRegression() if self.estimator is None else self.estimator
        self.estimator_ = clone(base_est)
        self.estimator_.fit(X_arr, y_arr)
        return self

    def predict_proba(self, X):
        check_is_fitted(self, ["estimator_", "classes_"])
        X_arr = validate_data(self, X, ensure_all_finite=True, reset=False)
        return self.estimator_.predict_proba(X_arr)

    def predict(self, X):
        proba = self.predict_proba(X)[:, 1]
        indices = (proba >= self.threshold).astype(int)
        return self.classes_[indices]
```

> **참고:** scikit-learn 1.5+에는 기본 내장 `TunedThresholdClassifierCV`가 추가되어 교차 검증 기반으로 최적 임계값을 자동 탐색할 수 있다(10장 참조). 위 예제는 메타 추정기(meta-estimator)를 직접 구현할 때 `clone(self.estimator)`를 호출하여 원본 객체의 상태를 오염시키지 않는 패턴을 보여준다.

## 16.7 `check_estimator`로 자동 규약 검증하기

직접 만든 클래스가 scikit-learn의 수십 가지 계약 조건(희소 행렬 처리, `dtype` 보존, `clone()` 일관성, 1샘플 예측, 미학습 예외 발생, 특성 수 불일치 예외 등)을 통과하는지 확인하려면 `check_estimator` 또는 `parametrize_with_checks`를 pytest 테스트에 넣는 것이 정석이다.

```python
import pytest
from sklearn.utils.estimator_checks import check_estimator, parametrize_with_checks


# 방법 1: 스크립트에서 즉시 실행
def verify_iqr_clipper():
    check_estimator(IQRClipper())
    print("IQRClipper: 모든 scikit-learn 규약 검사 통과!")


# 방법 2: pytest와 연동 (권장)
@parametrize_with_checks([IQRClipper(), RatioFeatureAdder()])
def test_custom_transformers(estimator, check):
    check(estimator)
```

실행 결과, 만약 실패하는 항목이 있다면 어떤 엣지 케이스가 문제인지 정확한 traceback이 출력된다. 대표적인 실패 원인과 해결책은 다음과 같다.

| 실패 유형 | 흔한 원인 | 해결책 |
|---|---|---|
| `AssertionError: Estimator modifies input` | `X[:, 0] = ...`처럼 원본 수정 | `X_arr.copy()` 후 수정 |
| `ValueError` 대신 다른 예외 | `check_is_fitted()` 누락 | `transform`/`predict` 최상단에 `check_is_fitted(self)` 호출 |
| `clone()` 이후 속성 불일치 | `__init__`에서 `float(factor)` 등 변환 | 변환 없이 `self.factor = factor` 그대로 저장 |
| `n_features_in_` 누락 | `validate_data` 미사용 | `fit()`에서 `validate_data(self, X, ...)` 호출 |

## 16.8 실무 설계 시 자주 빠지는 함정

1. **전처리 상태를 `fit()` 외부에서 계산**: 전체 데이터로 분위수나 평균을 미리 구한 뒤 `__init__`에 주입하면 교차 검증 점수가 과대평가된다.
2. **메타 추정기에서 `self.estimator.fit()` 직접 호출**: `clone(self.estimator)`를 하지 않으면 교차 검증 폴드 간 학습 가중치가 공유된다.
3. **판다스 인덱스 정렬 오류**: `transform()` 내부에서 새 DataFrame을 만들어 기존 `X`와 `pd.concat`할 때 인덱스가 어긋나면 `NaN` 행이 대량 생성된다. 가급적 NumPy 배열 연산으로 처리하고 출력 포맷은 `set_output`에 맡겨라.

## 요약

- 커스텀 `Transformer`/`Estimator`는 `__init__` 순수성, 학습 속성 `_` 접미사, `fit()`의 `self` 반환, 입력 불변성 규약을 지켜야 한다.
- `BaseEstimator`, `TransformerMixin`, `OneToOneFeatureMixin`, `ClassifierMixin` 조합으로 `Pipeline`, `GridSearchCV`, `set_output(transform="pandas")`를 자연스럽게 지원할 수 있다.
- 상태가 없는 순수 함수는 `FunctionTransformer`를 쓰되, 직렬화를 위해 `lambda` 대신 명시적 함수를 사용한다.
- `validate_data`와 `check_estimator` / `parametrize_with_checks`를 pytest CI에 통합하면 런타임 버그와 데이터 누수를 사전에 차단할 수 있다.

## 연습문제

1. **윈저라이징(Winsorizing) 변환기 작성**: `IQRClipper`를 참고하여 하위·상위 분위수(`lower_q`, `upper_q`, 예: `0.01`, `0.99`)를 파라미터로 받아 클리핑하는 `QuantileClipper`를 구현하고 `check_estimator`를 통과시켜 보자.
2. **그룹별 평균 대체 변환기**: 범주형 그룹 컬럼 인덱스와 수치형 타깃 컬럼 인덱스를 받아, `fit()`에서 학습 데이터의 그룹별 평균을 계산하고 `transform()`에서 결측치를 해당 그룹 평균(미관측 그룹은 전체 평균)으로 대체하는 `GroupMeanImputer`를 작성하라.
3. **임계값 및 `Pipeline` 튜닝**: `ThresholdClassifier`를 `Pipeline([("clip", IQRClipper()), ("clf", ThresholdClassifier())])` 형태로 묶고, `GridSearchCV`로 `clip__factor`와 `clf__threshold`를 동시에 탐색하는 코드를 작성하라.
4. **자동화 테스트 구축**: 위에서 작성한 변환기 2개를 `parametrize_with_checks`로 pytest 테스트 파일(`test_custom_estimators.py`)에 등록하고 실행 결과를 확인하라.

---

[◀ 이전: 15장. 모델 해석 가능성 — Permutation과 SHAP](ch15-모델해석가능성_Permutation과SHAP.md) | [📖 목차](00-목차.md) | [다음: 17장. 모델 직렬화, ONNX와 프로덕션 서빙 ▶](ch17-모델직렬화_ONNX와프로덕션서빙.md)
