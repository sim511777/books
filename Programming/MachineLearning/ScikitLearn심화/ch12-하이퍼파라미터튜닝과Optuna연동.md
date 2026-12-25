# 12장. 하이퍼파라미터 튜닝과 Optuna 연동

[◀ 이전: 11장. 모델 평가지표와 확률 보정](ch11-모델평가지표와확률보정.md) | [📖 목차](00-목차.md) | [다음: 13장. 비지도 학습: 군집화와 이상 탐지 ▶](ch13-비지도학습_군집화와이상탐지.md)

---

## 학습 목표

- 모델 파라미터와 하이퍼파라미터의 차이를 이해하고, 알고리즘 특성에 맞는 탐색 공간을 설계할 수 있다.
- `GridSearchCV`, `RandomizedSearchCV`를 `Pipeline`과 결합해 데이터 누수 없이 다중 지표 평가를 수행할 수 있다.
- `HalvingGridSearchCV`, `HalvingRandomSearchCV`로 제한된 연산 예산에서 빠르게 유망한 후보를 압축할 수 있다.
- Optuna의 베이지안 최적화(TPE)와 프루닝(Pruning)을 scikit-learn 교차검증 루프에 연동할 수 있다.
- 중첩 교차검증(Nested CV)으로 하이퍼파라미터 튜닝 과정의 과최적화를 진단하고 방지할 수 있다.

---

## 12.1 탐색 전략의 이해와 탐색 공간 설계

머신러닝 모델에서 **파라미터(Parameter)**는 학습 데이터로부터 최적화 알고리즘이 자동으로 학습하는 값(예: 선형 회귀의 가중치 $w$, 결정 트리의 분기 임계값)이다. 반면 **하이퍼파라미터(Hyperparameter)**는 학습을 시작하기 전에 개발자가 지정해야 하는 설정값(예: `C`, `max_depth`, `learning_rate`, `n_estimators`)으로, 모델의 용량(capacity)과 정규화 강도를 제어한다.

실무에서 하이퍼파라미터 튜닝이 실패하는 가장 흔한 원인은 탐색 알고리즘이 나빠서가 아니라 **탐색 공간(Search Space) 설계가 부실하기 때문**이다.

| 탐색 방법 | 핵심 원리 | 장점 | 단점 | 적합한 상황 |
|---|---|---|---|---|
| `GridSearchCV` | 지정한 격자(Grid)의 모든 조합을 전수 평가 | 재현성과 이해가 직관적, 작은 공간에서 확실함 | 차원의 저주로 조합 수가 폭발적으로 증가 | 후보 파라미터 2~3개, 작은 탐색 범위 |
| `RandomizedSearchCV` | 확률 분포에서 무작위 샘플링하여 `n_iter`회 평가 | 연속 분포 지원, 중요 파라미터에 더 많은 표본 배분 | 이전 시도 결과를 다음 시도에 반영하지 못함 | 탐색 공간이 넓고 첫 베이스라인 튜닝 시 |
| `HalvingRandomSearchCV` | 적은 자원으로 다수 후보를 평가 후 상위만 생존 | 탐색 시간 대폭 절감(Successive Halving) | 초기 자원에서 늦게 성능이 오르는 모델 탈락 가능 | 대용량 데이터, 트리 앙상블의 빠른 스크리닝 |
| Optuna (TPE) | 이전 평가 이력으로 확률 모델을 갱신해 유망 영역 집중 탐색 | 조건부 탐색 공간, 프루닝, 분산 저장소 지원 | 병렬화·재현성 관리가 상대적으로 복잡 | 고비용 학습, 복잡한 파이프라인, 다목적 최적화 |

> [!TIP]
> 학습률(`learning_rate`)이나 규제 강도(`C`, `alpha`)처럼 자릿수(order of magnitude)가 중요한 파라미터는 반드시 **로그 스케일(log-uniform)** 분포로 탐색해야 한다. 예를 들어 `[0.001, 10]`을 선형 균등 분포로 샘플링하면 표본의 90%가 `[1, 10]` 구간에 몰려 정작 중요한 `[0.001, 0.1]` 구간을 거의 탐색하지 못한다.

---

## 12.2 `GridSearchCV`와 `RandomizedSearchCV` 실무 패턴

scikit-learn에서 전처리와 모델을 `Pipeline`으로 묶고 탐색 객체에 넘길 때는 `단계이름__파라미터이름` 규칙(이중 밑줄 `__`)을 사용한다. 특히 `RandomizedSearchCV`에서는 `scipy.stats`의 연속/이산 분포를 조합하면 훨씬 정밀한 탐색 공간을 구성할 수 있다.

```python
import numpy as np
from scipy.stats import loguniform, randint, uniform
from sklearn.compose import ColumnTransformer
from sklearn.datasets import make_classification
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.impute import SimpleImputer
from sklearn.model_selection import (
    RandomizedSearchCV,
    StratifiedKFold,
    train_test_split,
)
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# 재현 가능한 실습 데이터 생성
X, y = make_classification(
    n_samples=3000,
    n_features=20,
    n_informative=10,
    n_redundant=4,
    weights=[0.85, 0.15],
    random_state=42,
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

# 전처리 + 모델 파이프라인
pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
    ("clf", HistGradientBoostingClassifier(random_state=42)),
])

# 로그/균등/정수 분포를 결합한 탐색 공간
param_distributions = {
    "imputer__strategy": ["median", "mean"],
    "clf__learning_rate": loguniform(1e-3, 3e-1),
    "clf__max_iter": randint(100, 500),
    "clf__max_leaf_nodes": randint(15, 64),
    "clf__min_samples_leaf": randint(10, 100),
    "clf__l2_regularization": loguniform(1e-4, 10.0),
    "clf__max_features": uniform(0.5, 0.5),  # [0.5, 1.0]
}

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

search = RandomizedSearchCV(
    estimator=pipe,
    param_distributions=param_distributions,
    n_iter=40,
    scoring={
        "roc_auc": "roc_auc",
        "pr_auc": "average_precision",
        "f1": "f1",
    },
    refit="pr_auc",          # 불균형 데이터이므로 PR-AUC 기준 최종 모델 재학습
    cv=cv,
    n_jobs=-1,
    return_train_score=True, # 과적합 진단용 학습 점수 기록
    random_state=42,
    verbose=1,
)

search.fit(X_train, y_train)

print(f"최적 CV PR-AUC: {search.best_score_:.4f}")
print(f"최적 하이퍼파라미터: {search.best_params_}")
print(f"테스트 ROC-AUC: {search.score(X_test, y_test):.4f}")  # refit 지표(pr_auc) 반환 주의
```

```text
Fitting 5 folds for each of 40 candidates, totalling 200 fits
최적 CV PR-AUC: 0.8942
최적 하이퍼파라미터: {'clf__l2_regularization': 0.0312, 'clf__learning_rate': 0.0487, 'clf__max_features': 0.7812, 'clf__max_iter': 342, 'clf__max_leaf_nodes': 31, 'clf__min_samples_leaf': 24, 'imputer__strategy': 'median'}
```

> [!WARNING]
> `scoring`을 딕셔너리로 넘기고 `refit="pr_auc"`로 설정하면 `search.score(X_test, y_test)`는 지정된 `refit` 지표인 **PR-AUC**를 반환한다. 출력 메시지나 로그에 지표 이름을 명확히 기록하지 않으면 ROC-AUC와 혼동하기 쉽다.

### `cv_results_`로 과적합 및 상위 후보 분석하기

최적 1위 조합만 확인하는 것보다 상위 5~10개 조합의 `mean_train_score`와 `mean_test_score`, 그리고 폴드 간 표준편차(`std_test_score`)를 함께 보는 것이 실무적으로 훨씬 안전하다.

```python
import pandas as pd

results = pd.DataFrame(search.cv_results_)
cols = [
    "rank_test_pr_auc",
    "mean_test_pr_auc",
    "std_test_pr_auc",
    "mean_train_pr_auc",
    "mean_test_roc_auc",
    "param_clf__learning_rate",
    "param_clf__max_leaf_nodes",
]
print(results[cols].sort_values("rank_test_pr_auc").head(5).to_string(index=False))
```

만약 1위 조합이 2위 조합보다 `mean_test_pr_auc`는 0.001 높지만 `std_test_pr_auc`가 3배 크고 `mean_train_pr_auc - mean_test_pr_auc` 격차도 크다면, 더 단순하고 분산이 낮은 2위 조합을 선택하는 편이 운영 환경에서 안정적이다.

---

## 12.3 연속 절반법: `HalvingRandomSearchCV`

데이터가 수만~수십만 행 이상이면 40개 후보 × 5폴드 = 200번 전체 학습만으로도 상당한 시간이 소요된다. scikit-learn의 실험적 API인 **연속 절반법(Successive Halving)**은 처음에는 적은 데이터(`min_resources`)나 적은 트리 개수로 많은 후보를 빠르게 평가하고, 라운드마다 하위 후보를 탈락시키며(`factor`) 살아남은 후보에게 더 많은 자원을 배분한다.

```mermaid
flowchart LR
    R1["라운드 1: 후보 27개\n샘플 10%"] --> R2["라운드 2: 후보 9개\n샘플 30%"]
    R2 --> R3["라운드 3: 후보 3개\n샘플 90%"]
    R3 --> R4["최종: 후보 1개\n전체 데이터 재학습"]
```

scikit-learn 1.5+에서도 `HalvingGridSearchCV`와 `HalvingRandomSearchCV`는 `enable_halving_search_cv`를 먼저 import해야 사용할 수 있다.

```python
from sklearn.experimental import enable_halving_search_cv  # noqa: F401
from sklearn.model_selection import HalvingRandomSearchCV
from sklearn.ensemble import RandomForestClassifier

rf_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("clf", RandomForestClassifier(random_state=42, n_jobs=-1)),
])

rf_params = {
    "clf__max_depth": [5, 10, 15, 25, None],
    "clf__min_samples_split": randint(2, 30),
    "clf__min_samples_leaf": randint(1, 20),
    "clf__max_features": ["sqrt", "log2", 0.3, 0.5],
}

halving_search = HalvingRandomSearchCV(
    estimator=rf_pipe,
    param_distributions=rf_params,
    n_candidates=27,
    factor=3,                  # 라운드마다 후보 1/3 생존, 자원 3배 증가
    resource="clf__n_estimators",  # 샘플 수 대신 트리 수를 자원으로 사용 가능
    min_resources=30,
    max_resources=270,
    scoring="average_precision",
    cv=5,
    random_state=42,
    n_jobs=-1,
)
halving_search.fit(X_train, y_train)

print(f"최적 파라미터: {halving_search.best_params_}")
print(f"최적 PR-AUC: {halving_search.best_score_:.4f}")
print(f"라운드별 후보 수: {halving_search.n_candidates_}")
print(f"라운드별 자원량: {halving_search.n_resources_}")
```

`resource="n_samples"`가 기본값이지만, `RandomForestClassifier`나 `HistGradientBoostingClassifier`(`max_iter`)처럼 **반복 횟수가 있는 앙상블 모델**은 `resource="clf__n_estimators"`처럼 모델 하이퍼파라미터를 자원으로 지정할 수도 있다. 단, `resource`로 지정한 파라미터는 `param_distributions`에 중복 포함하면 오류가 발생하므로 주의한다.

---

## 12.4 베이지안 최적화와 Optuna 연동

**Optuna**는 Define-by-Run(실행 시점 동적 정의) API를 제공하는 현대적인 하이퍼파라미터 최적화 프레임워크다. 기본 샘플러인 **TPE(Tree-structured Parzen Estimator)**는 지금까지의 trial 결과를 상위 그룹($l(x)$)과 하위 그룹($g(x)$)으로 나누어, 성능이 좋을 확률이 높은 영역에서 다음 파라미터를 샘플링한다.

### 조건부 탐색 공간과 Pruning을 결합한 실전 예제

scikit-learn `Pipeline` 내부에서 분류기 자체를 바꾸거나(`LogisticRegression` vs `HistGradientBoostingClassifier`), 특정 모델에서만 의미 있는 파라미터를 조건부로 탐색하는 작업은 `GridSearchCV`보다 Optuna에서 훨씬 간결하게 표현할 수 있다.

```python
import optuna
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import average_precision_score
from sklearn.model_selection import StratifiedKFold

# Optuna 로그 최소화 (필요 시 INFO로 변경)
optuna.logging.set_verbosity(optuna.logging.WARNING)

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)


def objective(trial: optuna.Trial) -> float:
    model_type = trial.suggest_categorical("model_type", ["hgb", "logreg"])

    if model_type == "hgb":
        clf = HistGradientBoostingClassifier(
            learning_rate=trial.suggest_float("hgb_lr", 1e-3, 0.3, log=True),
            max_iter=trial.suggest_int("hgb_max_iter", 100, 600, step=50),
            max_leaf_nodes=trial.suggest_int("hgb_max_leaf_nodes", 15, 63),
            min_samples_leaf=trial.suggest_int("hgb_min_samples_leaf", 10, 100),
            l2_regularization=trial.suggest_float("hgb_l2", 1e-4, 10.0, log=True),
            random_state=42,
        )
        pipe = Pipeline([
            ("imputer", SimpleImputer(strategy="median")),
            ("clf", clf),
        ])
    else:
        clf = LogisticRegression(
            C=trial.suggest_float("lr_C", 1e-4, 100.0, log=True),
            penalty="l2",
            max_iter=1000,
            random_state=42,
        )
        pipe = Pipeline([
            ("imputer", SimpleImputer(strategy="median")),
            ("scaler", StandardScaler()),
            ("clf", clf),
        ])

    fold_scores = []
    for step, (train_idx, valid_idx) in enumerate(cv.split(X_train, y_train)):
        X_tr, X_va = X_train[train_idx], X_train[valid_idx]
        y_tr, y_va = y_train[train_idx], y_train[valid_idx]

        pipe.fit(X_tr, y_tr)
        y_prob = pipe.predict_proba(X_va)[:, 1]
        score = average_precision_score(y_va, y_prob)
        fold_scores.append(score)

        # 누적 평균으로 중간 보고 → 가망 없는 trial 조기 중단(Pruning)
        trial.report(float(np.mean(fold_scores)), step=step)
        if trial.should_prune():
            raise optuna.TrialPruned()

    return float(np.mean(fold_scores))


sampler = optuna.samplers.TPESampler(seed=42)
pruner = optuna.pruners.MedianPruner(n_startup_trials=10, n_warmup_steps=1)

study = optuna.create_study(
    direction="maximize",
    sampler=sampler,
    pruner=pruner,
    study_name="credit_churn_tuning",
)
study.optimize(objective, n_trials=50, timeout=300, show_progress_bar=False)

print(f"완료/프루닝된 Trial 수: {len(study.trials)}")
print(f"최적 CV PR-AUC: {study.best_value:.4f}")
print(f"최적 파라미터: {study.best_params}")
```

> [!NOTE]
> `study.optimize`에 `storage="sqlite:///optuna_study.db"`와 `load_if_exists=True`를 지정하면 실행 도중 중단되더라도 이전 trial 결과를 유지한 채 이어서 탐색할 수 있으며, `optuna-dashboard`로 탐색 이력을 웹에서 시각화할 수 있다.

### Optuna 결과를 최종 파이프라인으로 재학습하기

Optuna는 `best_estimator_`를 자동 생성하지 않으므로, 최적 파라미터를 바탕으로 학습 데이터 전체(`X_train`, `y_train`)에 최종 파이프라인을 직접 `fit`해야 한다.

```python
best = study.best_params
if best["model_type"] == "hgb":
    final_pipe = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("clf", HistGradientBoostingClassifier(
            learning_rate=best["hgb_lr"],
            max_iter=best["hgb_max_iter"],
            max_leaf_nodes=best["hgb_max_leaf_nodes"],
            min_samples_leaf=best["hgb_min_samples_leaf"],
            l2_regularization=best["hgb_l2"],
            random_state=42,
        )),
    ])
else:
    final_pipe = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
        ("clf", LogisticRegression(
            C=best["lr_C"], penalty="l2", max_iter=1000, random_state=42
        )),
    ])

final_pipe.fit(X_train, y_train)
test_pr_auc = average_precision_score(y_test, final_pipe.predict_proba(X_test)[:, 1])
print(f"최종 홀드아웃 테스트 PR-AUC: {test_pr_auc:.4f}")
```

---

## 12.5 중첩 교차검증(Nested CV)으로 튜닝 편향 검증하기

하이퍼파라미터 튜닝을 같은 5-fold CV로 수백 번 반복하면, **하이퍼파라미터 자체가 검증 폴드의 노이즈에 과최적화**되는 현상(Selection Bias)이 발생한다. 이때 `search.best_score_`를 모델의 실제 일반화 성능으로 보고하면 실제 운영 성능보다 낙관적으로 부풀려진다.

이를 정확히 측정하는 표준 기법이 **중첩 교차검증(Nested CV)**이다.

```mermaid
flowchart TB
    Data["전체 데이터"] --> Outer["외부 CV (Outer Loop, 5-fold)\n일반화 성능 평가 전용"]
    Outer --> OuterTr["외부 학습 세트 (4/5)"]
    Outer --> OuterVa["외부 검증 세트 (1/5)\n튜닝에 절대 미사용"]
    OuterTr --> Inner["내부 CV (Inner Loop, 3-fold)\nRandomizedSearchCV / Optuna"]
    Inner --> BestModel["최적 하이퍼파라미터 모델"]
    BestModel --> Eval["외부 검증 세트 점수 기록"]
    OuterVa --> Eval
```

```python
from sklearn.model_selection import cross_val_score

inner_cv = StratifiedKFold(n_splits=3, shuffle=True, random_state=42)
outer_cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

inner_search = RandomizedSearchCV(
    estimator=pipe,
    param_distributions=param_distributions,
    n_iter=20,
    scoring="average_precision",
    cv=inner_cv,
    n_jobs=-1,
    random_state=42,
)

nested_scores = cross_val_score(
    inner_search,
    X_train,
    y_train,
    cv=outer_cv,
    scoring="average_precision",
    n_jobs=1,  # 내부 search가 이미 병렬이므로 외부는 1로 설정해 오버서브스크립션 방지
)

print(f"Nested CV PR-AUC: {nested_scores.mean():.4f} ± {nested_scores.std():.4f}")
```

`nested_scores`의 평균이 `inner_search.best_score_`보다 눈에 띄게 낮다면, 탐색 횟수가 너무 많거나 탐색 공간이 과도하게 넓어 검증 폴드에 과최적화되고 있다는 신호다.

---

## 12.6 실무 모범 사례와 흔한 실수

| 흔한 실수 | 문제점 | 권장 해결책 |
|---|---|---|
| 전처리 후 `GridSearchCV` 실행 | 스케일러·임퓨터에 검증 폴드 통계가 새어 나감(누수) | 모든 전처리를 `Pipeline` 안에 넣어 CV 내부에서 `fit` |
| 외부/내부 CV 모두 `n_jobs=-1` | 프로세스 중첩 생성으로 메모리 폭발 및 속도 저하 | 안쪽 또는 바깥쪽 중 한 곳에만 `n_jobs=-1` 지정 |
| `search.best_score_`를 최종 보고 지표로 사용 | 선택 편향으로 인한 과대평가 | 홀드아웃 테스트 세트 또는 Nested CV 점수를 보고 |
| 연속 파라미터를 좁은 정수 리스트로만 탐색 | 최적 구간을 건너뜀 | `loguniform`, `uniform`, `trial.suggest_float(..., log=True)` 사용 |
| Optuna 프루닝 시 `step` 기준 불일치 | 폴드 셔플·순서에 따라 좋은 trial이 잘못 탈락 | `n_warmup_steps=1` 이상 두고, `StratifiedKFold` 시드 고정 |

---

## 요약

- `GridSearchCV`는 작은 격자 탐색에, `RandomizedSearchCV`는 연속 분포가 포함된 넓은 탐색 공간에 적합하다.
- `HalvingRandomSearchCV`는 적은 자원으로 후보를 빠르게 압축해 대규모 데이터에서 튜닝 시간을 크게 줄인다.
- Optuna는 TPE 기반 베이지안 탐색, 조건부 모델 선택, `MedianPruner` 조기 종료를 지원해 복잡한 파이프라인 최적화에 강력하다.
- 튜닝 결과의 실제 일반화 성능은 반드시 별도 홀드아웃 테스트 세트나 중첩 교차검증(Nested CV)으로 검증해야 한다.

---

## 연습문제

1. 본문의 `RandomizedSearchCV` 예제에서 `imputer__strategy` 외에 `scaler` 자체를 생략하는 경우(`"scaler": ["passthrough", StandardScaler()]`)를 탐색 공간에 추가하고, `HistGradientBoostingClassifier` 성능에 영향이 있는지 비교해 보자.
2. `HalvingRandomSearchCV`의 `factor` 값을 `2`와 `3`으로 각각 설정했을 때 총 학습 시간과 최종 PR-AUC를 비교하고, 어떤 상황에서 `factor=2`가 유리한지 정리해 보자.
3. Optuna의 `objective` 함수에 `RandomForestClassifier`를 세 번째 `model_type` 후보로 추가하고, `study.trials_dataframe()`을 이용해 상위 10개 trial이 어떤 모델과 파라미터에 집중되었는지 확인해 보자.
4. 본문의 Nested CV 코드에서 `n_iter`를 `5`, `20`, `50`으로 늘려 가며 내부 최적 점수와 외부 Nested CV 점수 간의 격차(선택 편향)가 어떻게 변하는지 측정해 보자.

---

[◀ 이전: 11장. 모델 평가지표와 확률 보정](ch11-모델평가지표와확률보정.md) | [📖 목차](00-목차.md) | [다음: 13장. 비지도 학습: 군집화와 이상 탐지 ▶](ch13-비지도학습_군집화와이상탐지.md)
