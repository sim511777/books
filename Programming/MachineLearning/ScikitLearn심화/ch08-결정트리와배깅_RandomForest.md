# 8장. 결정 트리와 배깅: Random Forest와 Extra Trees

[◀ 이전: 7장. 분류 모델 심화 — 로지스틱 회귀와 SVM](ch07-분류모델심화_로지스틱회귀와SVM.md) | [📖 목차](00-목차.md) | [다음: 9장. 그래디언트 부스팅 — HistGB, XGBoost, LightGBM ▶](ch09-그래디언트부스팅_HistGB_XGBoost_LightGBM.md)

---

선형 모델과 SVM이 결정 경계를 매끄러운 초평면이나 커널 공간으로 표현한다면, **결정 트리(Decision Tree)**는 특성 공간을 축에 평행한 직사각형 영역으로 반복 분할하여 예측하는 비모수(non-parametric) 모델입니다. 실무에서 단일 결정 트리는 과적합(overfitting)에 취약하지만, 이를 **배깅(Bagging)**으로 결합한 **Random Forest**와 **Extra Trees**는 튜닝 부담이 적고 안정적인 성능을 내는 가장 신뢰받는 기준 모델(baseline) 중 하나입니다.

이 장에서는 불순도 지표와 분할 알고리즘, 비용-복잡도 가지치기(Cost-Complexity Pruning), 배깅의 분산 감소 원리, OOB(Out-of-Bag) 평가, 특성 중요도의 편향 함정까지 scikit-learn 1.5+ 기준으로 심도 있게 다룹니다.

---

## 8.1 결정 트리의 내부 동작과 분할 기준

scikit-learn의 `DecisionTreeClassifier`와 `DecisionTreeRegressor`는 **CART(Classification and Regression Trees)** 알고리즘의 최적화 버전을 구현합니다. 매 노드에서 모든 특성과 가능한 임계값을 탐색하여 불순도 감소량(Information Gain)이 최대가 되는 **이진 분할(binary split)**을 선택합니다.

### 분류의 불순도 지표: Gini, Entropy, Log Loss

| 기준 (`criterion`) | 수식 | 특징 및 실무 선택 |
|---|---|---|
| `gini` (기본값) | $1 - \sum_{k=1}^{K} p_k^2$ | 로그 계산이 없어 빠름. 대부분 `entropy`와 유사한 트리 생성 |
| `entropy` | $-\sum_{k=1}^{K} p_k \log_2 p_k$ | 정보 이론 기반. 균형 잡힌 분할을 약간 더 선호 |
| `log_loss` | $-\sum_{k=1}^{K} p_k \ln p_k$ | 자연로그 기반 교차 엔트로피. 확률 추정 정교화에 유리 |

### 회귀의 분할 기준

- `squared_error` (기본값): 평균 제곱 오차(MSE) 감소량 최대화. 이상치에 민감하지만 최적화 속도가 빠름.
- `friedman_mse`: Friedman 개선 점수. 그래디언트 부스팅 내부 트리에 특화.
- `absolute_error`: 평균 절대 오차(MAE) 최소화. 이상치에 강건하나 $O(n^2)$ 수준으로 느릴 수 있음.
- `poisson`: 음이 아닌 카운트 데이터(방문 수, 사고 건수 등)에 적합.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, export_text

data = load_breast_cancer(as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(
    data.data, data.target, test_size=0.25, stratify=data.target, random_state=42
)

dt = DecisionTreeClassifier(criterion="gini", max_depth=3, random_state=42)
dt.fit(X_train, y_train)

print(f"Train Acc: {dt.score(X_train, y_train):.4f} | Test Acc: {dt.score(X_test, y_test):.4f}")
print("\n[학습된 트리 규칙]")
print(export_text(dt, feature_names=list(data.feature_names), decimals=3))
```

실행 결과 예시:

```text
Train Acc: 0.9765 | Test Acc: 0.9231

[학습된 트리 규칙]
|--- worst radius <= 16.795
|   |--- worst concave points <= 0.136
|   |   |--- area error <= 91.555
|   |   |   |--- class: 1
|   |   |--- area error >  91.555
|   |   |   |--- class: 0
|   |--- worst concave points >  0.136
|   |   |--- worst texture <= 25.620
|   |   |   |--- class: 1
|   |   |--- worst texture >  25.620
|   |   |   |--- class: 0
|--- worst radius >  16.795
|   |--- texture error <= 0.473
|   |   |--- class: 1
|   |--- texture error >  0.473
|   |   |--- class: 0
```

> [!NOTE]
> 결정 트리는 단조 변환(monotonic transformation)에 불변(invariant)입니다. 따라서 `StandardScaler`나 `MinMaxScaler` 같은 특성 스케일링이 필요하지 않습니다. 다만 결측치 처리나 범주형 인코딩은 여전히 신경 써야 합니다. (scikit-learn 1.4+부터 `DecisionTreeClassifier`/`Regressor`는 `criterion`이 `gini`/`entropy`/`log_loss` 등일 때 제한적인 네이티브 결측치 분할을 지원하지만, `RandomForest`로 확장할 때에도 버전 및 설정을 명시적으로 확인하는 것이 안전합니다.)

---

## 8.2 과적합 제어와 비용-복잡도 가지치기 (CCP)

깊이를 제한하지 않은 결정 트리는 학습 데이터의 모든 샘플을 완벽히 외울 때까지 분할을 계속합니다. 이를 제어하는 방법은 **사전 가지치기(pre-pruning)**와 **사후 가지치기(post-pruning)**로 나뉩니다.

### 사전 가지치기 주요 하이퍼파라미터

- `max_depth`: 트리의 최대 깊이. 가장 직관적이며 계산 비용도 줄어듦.
- `min_samples_split`: 노드를 분할하기 위한 최소 샘플 수(정수 또는 비율).
- `min_samples_leaf`: 리프 노드에 반드시 남아 있어야 하는 최소 샘플 수. 회귀·불균형 데이터에서 과적합을 효과적으로 완화.
- `max_leaf_nodes`: 전체 리프 노드 수 상한. 비대칭적으로 중요한 영역에만 깊이를 허용하고 싶을 때 유용.
- `min_impurity_decrease`: 분할을 수행하기 위한 최소 불순도 감소량.

### 사후 가지치기: Minimal Cost-Complexity Pruning

비용-복잡도 가지치기는 다음 목적 함수를 최소화하는 서브트리 $T$를 찾습니다.

$$R_\alpha(T) = R(T) + \alpha |T|$$

여기서 $R(T)$는 트리의 총 불순도, $|T|$는 리프 노드 수, $\alpha \ge 0$ (`ccp_alpha`)는 복잡도 패널티입니다. `cost_complexity_pruning_path()` 메서드를 사용하면 유효한 $\alpha$ 후보 경로를 한 번에 얻을 수 있습니다.

```python
from sklearn.model_selection import cross_val_score

dt_full = DecisionTreeClassifier(random_state=42)
path = dt_full.cost_complexity_pruning_path(X_train, y_train)
ccp_alphas = path.ccp_alphas[:-1]  # 마지막 값은 루트 노드만 남으므로 제외

# 중복/극미소 구간을 줄여 효율적으로 검증
sample_alphas = np.unique(np.round(ccp_alphas, 5))
results = []
for alpha in sample_alphas:
    clf = DecisionTreeClassifier(ccp_alpha=alpha, random_state=42)
    cv_score = cross_val_score(clf, X_train, y_train, cv=5, scoring="roc_auc").mean()
    results.append((alpha, cv_score))

best_alpha, best_auc = max(results, key=lambda x: x[1])
print(f"최적 ccp_alpha: {best_alpha:.5f}, 5-Fold CV ROC-AUC: {best_auc:.4f}")

dt_pruned = DecisionTreeClassifier(ccp_alpha=best_alpha, random_state=42).fit(X_train, y_train)
print(
    f"가지치기 전 - 깊이: {dt_full.fit(X_train, y_train).get_depth()}, "
    f"리프 수: {dt_full.get_n_leaves()}, Test Acc: {dt_full.score(X_test, y_test):.4f}"
)
print(
    f"가지치기 후 - 깊이: {dt_pruned.get_depth()}, "
    f"리프 수: {dt_pruned.get_n_leaves()}, Test Acc: {dt_pruned.score(X_test, y_test):.4f}"
)
```

실행 결과 예시:

```text
최적 ccp_alpha: 0.00852, 5-Fold CV ROC-AUC: 0.9412
가지치기 전 - 깊이: 7, 리프 수: 16, Test Acc: 0.9161
가지치기 후 - 깊이: 4, 리프 수: 6, Test Acc: 0.9441
```

> [!TIP]
> 실무에서 `ccp_alpha`는 데이터의 크기와 노이즈 수준에 매우 민감하므로, 반드시 `X_train` 내부 교차 검증으로 선택해야 합니다. 또한 `RandomForest`에서 모든 트리에 `ccp_alpha`를 크게 주면 개별 트리의 다양성이 떨어져 오히려 앙상블 성능이 낮아질 수 있으므로 주의하세요.

---

## 8.3 배깅(Bagging)과 분산 감소의 원리

단일 결정 트리는 **편향(bias)은 낮지만 분산(variance)이 매우 높습니다.** 학습 데이터 몇 개만 바뀌어도 루트 노드의 분할이 달라져 전혀 다른 트리가 만들어집니다.

**배깅(Bootstrap Aggregating)**은 원본 학습 데이터 $N$개에서 **복원 추출(bootstrap)**로 $B$개의 서로 다른 데이터셋을 만들고, 각 데이터셋에 독립적으로 모델을 학습한 뒤 평균(회귀) 또는 다수결/확률 평균(분류)으로 결합합니다.

$B$개의 독립적인 추정량(분산 $\sigma^2$)을 평균하면 분산은 $\sigma^2 / B$로 줄어듭니다. 하지만 트리를 같은 데이터에서 복원 추출하면 서로 **양의 상관관계 $\rho$**를 가지므로 실제 분산은 다음과 같습니다.

$$\text{Var}\left(\frac{1}{B}\sum_{b=1}^{B} \hat{f}_b(x)\right) = \rho \sigma^2 + \frac{1 - \rho}{B} \sigma^2$$

트리 수 $B$를 아무리 늘려도 두 번째 항만 0에 가까워질 뿐 첫 번째 항 $\rho \sigma^2$는 남습니다. 바로 이 **상관관계 $\rho$를 낮추기 위해** 등장한 아이디어가 **Random Forest**와 **Extra Trees**입니다.

```python
from sklearn.ensemble import BaggingClassifier

bag_clf = BaggingClassifier(
    estimator=DecisionTreeClassifier(random_state=42),
    n_estimators=200,
    max_samples=0.8,
    max_features=0.8,
    bootstrap=True,
    oob_score=True,
    n_jobs=-1,
    random_state=42,
)
bag_clf.fit(X_train, y_train)
print(f"Bagging OOB Acc: {bag_clf.oob_score_:.4f} | Test Acc: {bag_clf.score(X_test, y_test):.4f}")
```

`BaggingClassifier`는 결정 트리뿐 아니라 `SVC`, `KNeighborsClassifier`, `LogisticRegression` 등 어떤 estimator라도 감싸 배깅 앙상블로 만들 수 있다는 점에서 범용성이 높습니다.

---

## 8.4 Random Forest와 Extra Trees 심화

### Random Forest vs. Extra Trees 비교

Random Forest는 각 노드를 분할할 때마다 전체 특성 $p$개 중 무작위로 뽑은 `max_features`개만 후보로 탐색하여 트리 간 상관관계 $\rho$를 낮춥니다. **Extra Trees(Extremely Randomized Trees)**는 한 걸음 더 나아가, 후보 특성의 **분할 임계값(threshold)조차 무작위로 선택**한 뒤 그중 가장 좋은 분할을 채택합니다.

| 항목 | `RandomForest` | `ExtraTrees` |
|---|---|---|
| 부트스트랩 샘플링 (`bootstrap`) | 기본값 `True` | 기본값 `False` (전체 데이터 사용) |
| 분할 임계값 탐색 | 후보 특성 내 최적 임계값 계산 | 후보 특성별 무작위 임계값 중 최적 선택 |
| 편향 / 분산 트레이드오프 | 상대적으로 편향 낮음 | 분산이 더 낮고 편향이 소폭 상승 가능 |
| 학습 속도 | 보통 | 더 빠름 (임계값 정렬·전수 탐색 생략) |
| 노이즈가 많은 데이터 | 양호 | 임계값 무작위화로 과적합에 강건한 경우가 많음 |

### 핵심 하이퍼파라미터와 실무 팁

- `n_estimators`: 트리 개수. 배깅 계열은 트리를 늘린다고 과적합되지 않습니다. 기본값 `100`보다 실무에서는 `300~500` 이상을 권장합니다.
- `max_features`: 노드 분할 시 고려할 특성 수.
  - 분류 기본값: `"sqrt"` ($\sqrt{p}$)
  - 회귀 기본값: `1.0` (모든 특성 사용 — 주의: scikit-learn 1.1 이전 `"auto"`가 deprecated/제거됨). 회귀에서도 특성이 많으면 `0.3~0.7` 또는 `"sqrt"`로 줄여 다양성을 높이는 편이 유리합니다.
- `min_samples_leaf`: 기본값 `1`. 노이즈가 있거나 확률 추정이 필요한 경우 `2~10`으로 올리면 모델 크기가 줄고 일반화가 좋아집니다.
- `class_weight`: 불균형 분류 시 `"balanced"` 또는 `"balanced_subsample"` 사용. `"balanced_subsample"`은 각 트리의 부트스트랩 샘플 기준으로 가중치를 다시 계산합니다.
- `max_samples`: `bootstrap=True`일 때 각 트리가 사용할 샘플 비율(예: `0.7`). 대규모 데이터에서 학습 속도를 높이고 트리 다양성을 확보할 때 효과적입니다.

### OOB (Out-of-Bag) 점수 활용

복원 추출로 크기 $N$인 부트스트랩 샘플을 만들 때, 어떤 샘플이 한 번도 뽑히지 않을 확률은 다음과 같습니다.

$$\lim_{N \to \infty} \left(1 - \frac{1}{N}\right)^N = e^{-1} \approx 0.368$$

즉, 각 트리는 약 36.8%의 데이터를 학습에 사용하지 않습니다. 이 **Out-of-Bag** 샘플을 이용해 별도의 검증 세트 없이도 일반화 성능을 추정할 수 있습니다.

```python
from sklearn.ensemble import ExtraTreesClassifier, RandomForestClassifier
from sklearn.metrics import roc_auc_score

rf = RandomForestClassifier(
    n_estimators=400,
    max_features="sqrt",
    min_samples_leaf=2,
    oob_score=True,
    n_jobs=-1,
    random_state=42,
)
et = ExtraTreesClassifier(
    n_estimators=400,
    max_features="sqrt",
    min_samples_leaf=2,
    bootstrap=True,       # ExtraTrees에서 oob_score를 쓰려면 bootstrap=True 필수
    oob_score=True,
    n_jobs=-1,
    random_state=42,
)

for name, model in [("RandomForest", rf), ("ExtraTrees", et)]:
    model.fit(X_train, y_train)
    test_proba = model.predict_proba(X_test)[:, 1]
    print(
        f"{name:12s} | OOB Acc: {model.oob_score_:.4f} | "
        f"Test Acc: {model.score(X_test, y_test):.4f} | "
        f"Test ROC-AUC: {roc_auc_score(y_test, test_proba):.4f}"
    )
```

실행 결과 예시:

```text
RandomForest | OOB Acc: 0.9601 | Test Acc: 0.9580 | Test ROC-AUC: 0.9937
ExtraTrees   | OOB Acc: 0.9648 | Test Acc: 0.9650 | Test ROC-AUC: 0.9951
```

> [!WARNING]
> OOB 점수는 빠른 탐색과 모델 건전성 체크에는 매우 유용하지만, **그룹 데이터(GroupKFold 필요)**나 **시계열 데이터(TimeSeriesSplit 필요)**에서는 심각한 데이터 누수(data leakage)로 낙관적 편향을 일으킵니다. 또한 전처리 파이프라인 전체의 성능이 아니라 트리 자체의 분할 성능만 반영하므로, 최종 평가에는 반드시 교차 검증(`cross_validate`)을 사용하세요.

---

## 8.5 특성 중요도의 함정: MDI vs. Permutation Importance

`RandomForest` 학습 후 가장 먼저 확인하는 `feature_importances_`는 **MDI(Mean Decrease in Impurity)**로 계산됩니다. 모든 트리에서 특정 특성이 분할에 사용될 때 감소한 가중 불순도의 평균입니다.

하지만 MDI에는 두 가지 치명적인 한계가 있습니다.

1. **고유값(cardinality) 편향**: 연속형 특성이나 고유값이 매우 많은 범주형 특성(예: 우편번호, 랜덤 ID)은 무작위로도 좋은 분할점을 찾기 쉬워 중요도가 과대평가됩니다.
2. **학습 데이터 기반 계산**: 테스트 데이터에 대한 일반화 기여도가 아니라 학습 데이터 분할 기록만 반영합니다.

아래 코드는 실제 타깃과 전혀 무관한 **순수 난수 특성**을 추가했을 때 MDI와 Permutation Importance가 어떻게 다른지 보여줍니다.

```python
from sklearn.inspection import permutation_importance

rng = np.random.default_rng(42)
X_train_noisy = X_train.copy()
X_test_noisy = X_test.copy()

# 타깃과 무관한 고카디널리티 난수 특성 추가
X_train_noisy["random_noise"] = rng.normal(size=len(X_train))
X_test_noisy["random_noise"] = rng.normal(size=len(X_test))

rf_noisy = RandomForestClassifier(
    n_estimators=400, min_samples_leaf=1, random_state=42, n_jobs=-1
).fit(X_train_noisy, y_train)

# 1) MDI (feature_importances_)
mdi = pd.Series(rf_noisy.feature_importances_, index=X_train_noisy.columns)

# 2) Test 세트 기반 Permutation Importance
perm = permutation_importance(
    rf_noisy, X_test_noisy, y_test, n_repeats=15, scoring="roc_auc", random_state=42, n_jobs=-1
)
pi = pd.Series(perm.importances_mean, index=X_test_noisy.columns)

comparison = pd.DataFrame({"MDI": mdi, "Permutation": pi}).sort_values("MDI", ascending=False)
print(comparison.head(5).round(4))
print("\n[random_noise 순위 비교]")
print(f"MDI 순위: {list(mdi.sort_values(ascending=False).index).index('random_noise') + 1}위 / {len(mdi)}")
print(f"MDI 값: {mdi['random_noise']:.4f} | Permutation 값: {pi['random_noise']:.4f}")
```

실행 결과 예시:

```text
                      MDI  Permutation
worst area         0.1321       0.0112
worst concave pts  0.1189       0.0085
worst radius       0.1054       0.0054
mean concave pts   0.0982       0.0061
worst perimeter    0.0927       0.0049

[random_noise 순위 비교]
MDI 순위: 18위 / 31
MDI 값: 0.0094 | Permutation 값: -0.0003
```

`random_noise`는 아무 예측 정보가 없는데도 MDI에서는 31개 중 중상위권에 올라가지만, 테스트 세트 기반 `permutation_importance`에서는 0 근처(또는 음수)로 정확히 드러납니다. (해석 가능성 기법과 SHAP의 심화 내용은 15장에서 다룹니다.)

---

## 8.6 실무 파이프라인 구성과 외삽 한계

### 결정 트리 계열의 외삽(Extrapolation) 불가

트리 모델은 학습 데이터 범위 내 리프 노드의 평균값(회귀)을 예측할 뿐 추세를 연장하지 못합니다. 예를 들어 매출이나 주택 가격이 시간에 따라 상승하는 데이터에서 학습 범위보다 미래의 값을 예측하면, 마지막 리프의 상수값으로 수평선이 그려집니다. 이런 경우 **선형/추세 모델과 결합하거나 차분(differencing)·잔차 학습**을 고려해야 합니다.

### 파이프라인 적용 예시

```python
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestRegressor
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OrdinalEncoder

def build_rf_pipeline(num_cols: list[str], cat_cols: list[str]) -> Pipeline:
    preprocessor = ColumnTransformer(
        transformers=[
            ("num", SimpleImputer(strategy="median"), num_cols),
            (
                "cat",
                Pipeline([
                    ("imputer", SimpleImputer(strategy="constant", fill_value="MISSING")),
                    ("encoder", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1)),
                ]),
                cat_cols,
            ),
        ],
        remainder="drop",
    )
    return Pipeline([
        ("prep", preprocessor),
        ("model", RandomForestRegressor(
            n_estimators=300,
            max_features=0.5,
            min_samples_leaf=3,
            n_jobs=-1,
            random_state=42,
        )),
    ])
```

> [!IMPORTANT]
> 트리 모델에서 범주형 변수를 `OrdinalEncoder`로 인코딩하면 메모리와 분할 속도가 크게 개선되지만, 고유값이 많은 범주형 변수를 임의의 순서 숫자로 다루게 되어 깊은 트리가 필요해질 수 있습니다. 고유값이 적다면(예: 10개 이하) `OneHotEncoder`, 많다면 9장의 `HistGradientBoosting` 네이티브 범주형 지원이나 타깃 인코딩(`TargetEncoder`)을 함께 비교하세요.

---

## 요약

- 단일 **결정 트리**는 스케일링에 불변하고 해석이 쉽지만, 과적합과 높은 분산이 문제입니다. `max_depth`, `min_samples_leaf` 같은 사전 가지치기와 `ccp_alpha` 기반 사후 가지치기로 제어할 수 있습니다.
- **배깅(Bagging)**은 부트스트랩 샘플링과 평균/투표로 분산을 줄이지만 트리 간 상관관계($\rho$)만큼의 분산 하한이 남습니다.
- **Random Forest**는 분할마다 특성 부분집합(`max_features`)을 무작위로 선택해 트리 간 상관관계를 낮추고, **Extra Trees**는 임계값까지 무작위로 뽑아 속도와 분산 감소 효과를 높입니다.
- **OOB 점수**는 빠른 성능 추정에 유용하지만 그룹·시계열 데이터에는 사용할 수 없습니다.
- **`feature_importances_`(MDI)**는 고카디널리티 특성에 편향되어 있으므로, 실무 특성 평가에는 검증 세트 기반 `permutation_importance`를 우선 사용하세요.

---

## 연습문제

1. **가지치기 곡선 비교**: `load_wine` 데이터셋에서 `ccp_alpha`를 변화시키며 학습 정확도와 5-Fold 교차 검증 정확도를 비교하고, 과소적합·과적합이 일어나는 구간을 찾아보세요.
2. **상관관계와 분산**: `RandomForestClassifier`에서 `max_features`를 `1.0`, `0.5`, `"sqrt"`, `1`로 바꾸어가며 OOB 정확도와 학습 시간을 비교하고, 왜 `max_features`가 작을수록 개별 트리는 약해져도 앙상블 성능이 유지·향상될 수 있는지 설명하세요.
3. **고카디널리티 난수 실험**: 본문의 난수 실험에 `categorical_id` (0~199 사이 균일 정수) 특성을 추가한 뒤, `MDI`와 `permutation_importance` 순위 변화를 측정해 보세요.
4. **회귀 외삽 테스트**: $y = 2x + \epsilon$ ($x \in [0, 10]$) 데이터를 생성해 `RandomForestRegressor`와 `Ridge`를 각각 학습하고, $x \in [10, 15]$ 구간에서 두 모델의 예측 오차(RMSE) 차이를 확인해 보세요.

---

[◀ 이전: 7장. 분류 모델 심화 — 로지스틱 회귀와 SVM](ch07-분류모델심화_로지스틱회귀와SVM.md) | [📖 목차](00-목차.md) | [다음: 9장. 그래디언트 부스팅 — HistGB, XGBoost, LightGBM ▶](ch09-그래디언트부스팅_HistGB_XGBoost_LightGBM.md)
