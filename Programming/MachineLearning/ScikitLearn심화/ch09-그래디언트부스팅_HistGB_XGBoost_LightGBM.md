# 9장. 그래디언트 부스팅: HistGB, XGBoost, LightGBM

[◀ 이전: 8장. 결정 트리와 배깅 — Random Forest와 Extra Trees](ch08-결정트리와배깅_RandomForest.md) | [📖 목차](00-목차.md) | [다음: 10장. 불균형 데이터 처리와 임계값 최적화 ▶](ch10-불균형데이터처리와임계값최적화.md)

---

정형(tabular) 데이터 실무에서 가장 높은 예측 성능을 일관되게 기록하는 모델군은 **그래디언트 부스팅 결정 트리(GBDT: Gradient Boosted Decision Trees)**입니다. 배깅이 독립적인 트리를 병렬로 학습해 **분산(variance)**을 줄인다면, 부스팅은 이전 모델이 만든 오차(잔차)를 다음 트리가 순차적으로 보완하며 **편향(bias)**을 줄여 나갑니다.

이 장에서는 그래디언트 부스팅의 수학적 직관, scikit-learn 내장 고속 구현체인 **`HistGradientBoostingClassifier/Regressor`**, 그리고 생태계의 양대 축인 **XGBoost**와 **LightGBM**을 scikit-learn 파이프라인 안에서 일관되게 비교·활용하는 방법을 다룹니다.

---

## 9.1 배깅에서 부스팅으로: 그래디언트 부스팅의 원리

그래디언트 부스팅은 함수 공간에서 경사 하강법(gradient descent)을 수행하는 가법 모델(additive model)입니다. $m$번째 단계의 예측값은 다음과 같이 갱신됩니다.

$$F_m(x) = F_{m-1}(x) + \eta \cdot h_m(x)$$

여기서:
- $F_{m-1}(x)$는 이전까지의 앙상블 예측값
- $h_m(x)$는 현재 손실 함수 $L(y, F(x))$의 **음의 그래디언트(pseudo-residual)**를 맞추도록 학습된 약한 회귀 트리(weak learner)
- $\eta$ (`learning_rate`)는 각 트리의 기여도를 줄이는 **축소(shrinkage) 계수**

회귀에서 제곱 오차 손실 $L(y, F) = \frac{1}{2}(y - F)^2$을 사용하면 음의 그래디언트는 단순히 잔차 $y - F_{m-1}(x)$가 됩니다. 이진 분류에서 로그 손실(Log Loss)을 사용하면 음의 그래디언트는 $y - p_{m-1}(x)$ (실제 레이블 - 예측 확률)가 됩니다.

```text
[초기 예측 F_0] -> 잔차 계산 r_1 = -∂L/∂F -> [트리 h_1 학습]
     -> F_1 = F_0 + η * h_1 -> 잔차 계산 r_2 -> [트리 h_2 학습]
     -> ... -> [트리 h_M 학습] -> 최종 예측 F_M
```

> [!NOTE]
> 그래디언트 부스팅은 `n_estimators`를 무한정 늘리면 학습 데이터에 과적합됩니다. 따라서 실무에서는 **작은 `learning_rate` (0.01~0.05) + 충분한 `max_iter`/`n_estimators` + 조기 종료(Early Stopping)** 조합을 기본 전략으로 사용합니다.

---

## 9.2 HistGradientBoosting: scikit-learn 내장 고속 GBDT

전통적인 `GradientBoostingClassifier`는 매 분할마다 연속형 특성을 정렬하여 탐색하므로 샘플 수가 수만 건만 넘어도 느립니다. 반면 **`HistGradientBoostingClassifier`**와 **`HistGradientBoostingRegressor`**는 LightGBM의 아이디어를 도입해 연속형 특성을 최대 255개 구간(bin)의 **히스토그램**으로 양자화하여 학습 속도를 수십 배 끌어올렸습니다.

### HistGradientBoosting의 실무 강점

1. **압도적인 속도**: OpenMP 병렬화를 기본 지원하며 `n_samples >= 10_000`에서 특히 유리합니다.
2. **결측치 네이티브 지원**: `SimpleImputer` 없이도 `NaN`을 학습 중 최적의 방향(왼쪽/오른쪽 자식 노드)으로 자동 분기합니다.
3. **범주형 특성 네이티브 지원**: `categorical_features="from_dtype"` 또는 컬럼 인덱스 지정으로 `OneHotEncoder` 없이 Fisher 최적 범주 분할을 수행합니다.
4. **단조 제약(`monotonic_cst`)**: 도메인 지식상 "소득이 높을수록 신용 점수가 감소하지 않는다" 같은 제약을 모델에 직접 부여할 수 있습니다.
5. **외부 의존성 제로**: 추가 패키지 설치 없이 scikit-learn만으로 프로덕션 배포가 가능합니다.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import fetch_openml
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split

# Titanic 데이터로 결측치 + 범주형 네이티브 지원 시연
titanic = fetch_openml("titanic", version=1, as_frame=True, parser="auto")
cols = ["pclass", "sex", "age", "sibsp", "parch", "fare", "embarked"]
X = titanic.data[cols].copy()
y = titanic.target.astype(int)

# 범주형 컬럼을 category dtype으로 명시
for c in ["pclass", "sex", "embarked"]:
    X[c] = X[c].astype("category")

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

hgb = HistGradientBoostingClassifier(
    learning_rate=0.05,
    max_iter=500,
    max_leaf_nodes=31,
    min_samples_leaf=20,
    l2_regularization=1.0,
    categorical_features="from_dtype",  # sklearn 1.4+ 지원
    early_stopping=True,
    validation_fraction=0.15,
    n_iter_no_change=20,
    random_state=42,
)
hgb.fit(X_train, y_train)

proba = hgb.predict_proba(X_test)[:, 1]
print(f"실제 학습된 트리 수(n_iter_): {hgb.n_iter_}")
print(f"Test ROC-AUC: {roc_auc_score(y_test, proba):.4f}")
```

실행 결과 예시:

```text
실제 학습된 트리 수(n_iter_): 84
Test ROC-AUC: 0.8694
```

> [!TIP]
> `HistGradientBoosting`에서 `early_stopping="auto"`(기본값)는 학습 샘플 수가 **10,000건 이상일 때만** 조기 종료를 켭니다. 중소규모 데이터에서도 조기 종료를 원하면 `early_stopping=True`를 명시해야 합니다. 단, 최종 모델의 변동성을 줄이려면 내부 `validation_fraction`에 의존하기보다 교차 검증으로 최적 `max_iter`를 찾은 뒤 `early_stopping=False`로 전체 학습 데이터에 재학습하는 전략도 많이 쓰입니다.

### 단조 제약(Monotonic Constraints)과 상호작용 제약

금융·보험·의료 분야에서는 모델 성능만큼 **예측의 일관성(합리성)**이 중요합니다. 예를 들어 대출 부도 예측에서 `연체 횟수`가 늘어났는데 부도 확률이 오히려 줄어든다면 규제 심사를 통과하기 어렵습니다.

```python
from sklearn.ensemble import HistGradientBoostingRegressor

# 예: 특성 순서가 [평수, 역까지_거리, 연식]일 때
# 평수: 증가(+1), 역까지_거리: 감소(-1), 연식: 감소(-1)
hgb_mono = HistGradientBoostingRegressor(
    max_iter=300,
    learning_rate=0.05,
    monotonic_cst=[1, -1, -1],
    random_state=42,
)
```

`monotonic_cst`에 `1`(단조 증가), `-1`(단조 감소), `0`(제약 없음)을 전달하면, 트리가 제약을 위반하는 분할을 하지 않습니다. 또한 `interaction_cst`로 특정 특성 쌍만 같은 트리에서 상호작용하도록 제한해 과적합과 해석 난이도를 낮출 수 있습니다.

---

## 9.3 HistGB vs. XGBoost vs. LightGBM 비교

실무에서는 세 라이브러리를 상황에 맞게 선택합니다. 핵심 차이를 표로 정리합니다.

| 항목 | `HistGradientBoosting` | **XGBoost** (`XGBClassifier`) | **LightGBM** (`LGBMClassifier`) |
|---|---|---|---|
| 트리 성장 방식 | Leaf-wise (리프 중심) | 기본 Depth-wise (`grow_policy="lossguide"` 시 Leaf-wise) | Leaf-wise (리프 중심) |
| 결측치 처리 | 네이티브 지원 | 네이티브 지원 | 네이티브 지원 |
| 범주형 지원 | 네이티브 (최대 255개 카테고리/특성) | 네이티브 (`enable_categorical=True`) | 네이티브 (강력, Fisher 최적 분할) |
| GPU 가속 | 미지원 (CPU 전용) | 지원 (`device="cuda"`) | 지원 (환경에 따라 빌드 필요) |
| 규제 옵션 | `l2_regularization` | `reg_alpha`(L1), `reg_lambda`(L2), `gamma` | `reg_alpha`(L1), `reg_lambda`(L2), `min_split_gain` |
| sklearn API 호환성 | 네이티브 (100%) | 높음 (일부 `early_stopping_rounds` 위치 주의) | 높음 (컬럼명 경고/dtype 주의) |
| 배포 편의성 | 매우 높음 (추가 패키지 없음) | 높음 | 높음 (일부 OS에서 `libgomp` 필요) |

### 동일한 검증 세트에서 3종 모델 벤치마크

```python
import time
from sklearn.metrics import log_loss, roc_auc_score
from xgboost import XGBClassifier
from lightgbm import LGBMClassifier

models = {
    "HistGB": HistGradientBoostingClassifier(
        learning_rate=0.05,
        max_iter=300,
        max_leaf_nodes=31,
        l2_regularization=1.0,
        categorical_features="from_dtype",
        random_state=42,
    ),
    "XGBoost": XGBClassifier(
        n_estimators=300,
        learning_rate=0.05,
        max_depth=5,
        subsample=0.8,
        colsample_bytree=0.8,
        reg_lambda=1.0,
        tree_method="hist",
        enable_categorical=True,
        eval_metric="logloss",
        random_state=42,
        n_jobs=-1,
    ),
    "LightGBM": LGBMClassifier(
        n_estimators=300,
        learning_rate=0.05,
        num_leaves=31,
        subsample=0.8,
        subsample_freq=1,
        colsample_bytree=0.8,
        reg_lambda=1.0,
        random_state=42,
        n_jobs=-1,
        verbose=-1,
    ),
}

for name, clf in models.items():
    t0 = time.perf_counter()
    clf.fit(X_train, y_train)
    elapsed = time.perf_counter() - t0
    proba = clf.predict_proba(X_test)[:, 1]
    print(
        f"{name:9s} | AUC: {roc_auc_score(y_test, proba):.4f} | "
        f"LogLoss: {log_loss(y_test, proba):.4f} | Fit Time: {elapsed:.3f}s"
    )
```

실행 결과 예시:

```text
HistGB    | AUC: 0.8712 | LogLoss: 0.4310 | Fit Time: 0.214s
XGBoost   | AUC: 0.8748 | LogLoss: 0.4225 | Fit Time: 0.168s
LightGBM  | AUC: 0.8731 | LogLoss: 0.4268 | Fit Time: 0.095s
```

> [!WARNING]
> XGBoost 2.0+에서는 `early_stopping_rounds`를 `fit()`이 아니라 **생성자(`XGBClassifier(..., early_stopping_rounds=30)`)**에 전달해야 합니다. 또한 `Pipeline`이나 `cross_val_score` 내부에서 조기 종료를 사용할 때는 `eval_set`을 자동으로 분할해 주지 않으므로, 직접 만든 검증 분할 루프 안에서 처리하거나 `early_stopping_rounds`를 비활성화하고 `n_estimators`를 튜닝하는 것이 안전합니다.

---

## 9.4 부스팅 모델의 핵심 하이퍼파라미터 튜닝 전략

GBDT는 하이퍼파라미터가 많지만, 실무에서는 다음 3단계 순서로 접근하는 것이 효율적입니다.

1. **학습률과 트리 수 고정**: `learning_rate=0.05` 정도로 두고 조기 종료 또는 교차 검증으로 적정 트리 수(`n_estimators` / `max_iter`)를 파악합니다.
2. **트리 구조 제어 (가장 큰 영향)**:
   - Depth-wise (XGBoost): `max_depth` (`3~8`), `min_child_weight` (`1~20`)
   - Leaf-wise (HistGB, LightGBM): `max_leaf_nodes`/`num_leaves` (`15~63`), `min_samples_leaf`/`min_child_samples` (`10~50`)
   - **주의**: Leaf-wise에서 `max_depth`와 `num_leaves`를 동시에 크게 두면 깊이 불균형 과적합이 빠르게 옵니다. 일반적으로 `num_leaves < 2**max_depth`를 유지하세요.
3. **무작위성 및 규제 추가**:
   - 행 서브샘플링: `subsample` (`0.7~0.9`, LightGBM은 `subsample_freq=1`을 함께 설정해야 동작!)
   - 열 서브샘플링: `colsample_bytree` (`0.6~0.9`, HistGB는 `max_features` — scikit-learn 1.4+ 지원)
   - L1/L2 규제: `reg_alpha`, `reg_lambda` (`l2_regularization`)

### sklearn 파이프라인 연동 시 주의점

`ColumnTransformer`의 출력은 기본적으로 NumPy 배열이기 때문에 `category` dtype과 컬럼명이 사라집니다. 이를 해결하려면 scikit-learn의 **`set_output(transform="pandas")`**를 활성화하세요.

```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import FunctionTransformer

# pandas DataFrame 출력을 유지하면 HistGB/LightGBM/XGBoost가 범주형 dtype을 그대로 인식
prep = ColumnTransformer(
    transformers=[
        ("pass", "passthrough", ["pclass", "sex", "age", "sibsp", "parch", "fare", "embarked"]),
    ],
    verbose_feature_names_out=False,
).set_output(transform="pandas")

pipe = Pipeline([
    ("prep", prep),
    ("model", HistGradientBoostingClassifier(
        categorical_features="from_dtype",
        learning_rate=0.05,
        max_iter=200,
        random_state=42,
    )),
])

pipe.fit(X_train, y_train)
print(f"Pipeline Test AUC: {roc_auc_score(y_test, pipe.predict_proba(X_test)[:, 1]):.4f}")
```

---

## 9.5 실무에서 자주 겪는 함정

1. **카테고리 불일치 에러**: XGBoost/LightGBM에 `category` dtype을 넘길 때, 학습 세트에 없던 범주가 테스트 세트에 나타나면 에러가 나거나 다른 코드로 매핑될 수 있습니다. 학습 전 전체 허용 범주(`pd.CategoricalDtype`)를 고정하거나 파이프라인 전처리기에서 미지 범주를 별도 카테고리로 처리하세요.
2. **LightGBM `subsample` 무동작**: LightGBM에서 `subsample=0.8`만 설정하고 `subsample_freq`를 기본값 `0`으로 두면 배깅(행 샘플링)이 전혀 적용되지 않습니다.
3. **데이터 누수를 동반한 Early Stopping**: 테스트 세트를 `eval_set`으로 넘겨 `early_stopping_rounds`를 돌리면 테스트 성능이 과대평가됩니다. 반드시 학습 세트에서 별도로 분리한 검증 세트만 사용하세요.
4. **불필요한 스케일링**: GBDT는 특성 스케일에 불변이므로 `StandardScaler`를 붙일 필요가 없습니다. (단, 앙상블이나 스태킹에서 선형 모델과 함께 쓸 때는 각 모델의 파이프라인을 분리하세요.)

---

## 요약

- **그래디언트 부스팅(GBDT)**은 이전 단계의 손실 그래디언트(잔차)를 순차적으로 학습하며 편향을 줄이는 강력한 가법 모델입니다.
- **`HistGradientBoosting`**은 히스토그램 기반 양자화, 결측치·범주형 네이티브 지원, 단조 제약(`monotonic_cst`)을 갖춘 scikit-learn 내장 고속 GBDT입니다.
- **XGBoost**는 안정적인 depth-wise 성장과 GPU·세밀한 규제 옵션, **LightGBM**은 매우 빠른 leaf-wise 성장과 대용량·다범주 처리에서 강점을 보입니다.
- `ColumnTransformer.set_output(transform="pandas")`를 사용하면 파이프라인 안에서 범주형 `dtype`과 컬럼명을 잃지 않고 GBDT에 그대로 전달할 수 있습니다.

---

## 연습문제

1. **조기 종료 비교**: `HistGradientBoostingClassifier`에서 `early_stopping=False`로 `max_iter`를 `[50, 100, 300, 800]`으로 늘려가며 Train/Test Log Loss 변화를 측정하고 과적합 지점을 찾아보세요.
2. **단조 제약 실험**: `fetch_california_housing` 데이터셋에서 `MedInc`(중위 소득)에 단조 증가 제약(`+1`)을 부여한 `HistGradientBoostingRegressor`와 제약 없는 모델을 학습하고, 테스트 R²와 예측 곡선 변화를 비교하세요.
3. **서브샘플링 효과**: `LightGBM`에서 `subsample=0.7`만 설정했을 때와 `subsample=0.7, subsample_freq=1`을 함께 설정했을 때의 교차 검증 결과 차이를 확인하세요.
4. **3종 앙상블(Soft Voting)**: `HistGB`, `XGBoost`, `LightGBM` 세 모델을 `VotingClassifier(voting="soft")`로 결합해 단일 모델 대비 ROC-AUC와 Log Loss가 개선되는지 검증하세요.

---

[◀ 이전: 8장. 결정 트리와 배깅 — Random Forest와 Extra Trees](ch08-결정트리와배깅_RandomForest.md) | [📖 목차](00-목차.md) | [다음: 10장. 불균형 데이터 처리와 임계값 최적화 ▶](ch10-불균형데이터처리와임계값최적화.md)
