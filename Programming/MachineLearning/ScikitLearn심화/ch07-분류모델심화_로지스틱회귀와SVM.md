# 7장. 분류 모델 심화: 로지스틱 회귀와 SVM

[◀ 이전: 6장. 선형 회귀와 규제 모델](ch06-선형회귀와규제모델_Ridge_Lasso_ElasticNet.md) | [📖 목차](00-목차.md) | [다음: 8장. 결정 트리와 배깅: Random Forest ▶](ch08-결정트리와배깅_RandomForest.md)

분류 문제에서 **로지스틱 회귀(Logistic Regression)**와 **서포트 벡터 머신(SVM)**은 각각 확률적 관점과 마진(margin) 최대화 관점을 대표하는 고전적이면서도 강력한 알고리즘입니다. 로지스틱 회귀는 잘 보정된 확률 출력과 빠른 추론 덕분에 신용 평가·광고 클릭률(CTR)·의료 위험 예측에서 여전히 표준 베이스라인으로 활용되며, SVM은 커널 트릭(kernel trick)을 통해 중소규모의 복잡한 비선형 경계와 고차원 희소 텍스트 분류에서 뛰어난 성능을 발휘합니다.

이 장에서는 `LogisticRegression`의 규제·솔버(solver)·다중 클래스 전략과, `LinearSVC`·`SVC(kernel="rbf")`의 마진 파라미터(`C`, `gamma`), 확률 출력 비용 및 대규모 데이터 대안(`Nystroem` + `LinearSVC`)까지 실무 기준으로 깊이 다룹니다.

---

## 7.1 로지스틱 회귀 심화: 규제, C 파라미터, 솔버 선택

로지스틱 회귀는 선형 결합 $z = \mathbf{w}^T \mathbf{x} + b$를 시그모이드 함수 $\sigma(z) = \frac{1}{1 + e^{-z}}$에 통과시켜 클래스 확률 $P(y=1|\mathbf{x})$를 추정합니다.

`scikit-learn`에서 주의할 핵심 포인트는 회귀 모델(`Ridge`, `Lasso`)과 **규제 강도 파라미터의 방향이 반대**라는 점입니다.

- 회귀의 `alpha`: 클수록 규제가 **강해짐**
- 로지스틱 회귀와 SVM의 **`C = 1 / lambda`**: 작을수록 규제가 **강해짐** (큰 `C`는 훈련 데이터에 더 밀착 → 과적합 위험)

### 솔버(solver)와 지원 규제 조합

| 솔버 | 지원 `penalty` | 다중 클래스 | 특징 및 권장 상황 |
| --- | --- | --- | --- |
| `lbfgs` (기본값) | `'l2'`, `None` | Multinomial | 안정적이고 빠름. 중소규모 데이터 기본 선택 |
| `liblinear` | `'l1'`, `'l2'` | OvR (One-vs-Rest) | 소규모 데이터, L1 규제가 필요할 때 적합 |
| `saga` | `'l1'`, `'l2'`, `'elasticnet'`, `None` | Multinomial | 대규모 샘플, ElasticNet 규제 지원 |
| `newton-cholesky` | `'l2'`, `None` | Multinomial | 샘플 수 $n \gg p$ 인 이진/저차원 문제에서 매우 빠름 |

> [!NOTE]
> `scikit-learn` 1.5+부터 `LogisticRegression`의 `multi_class` 파라미터는 deprecated되었으며, 다중 클래스 문제는 지원되는 솔버에서 기본적으로 **Multinomial(교차 엔트로피 손실)**로 학습됩니다. OvR 전략이 명시적으로 필요하다면 `OneVsRestClassifier(LogisticRegression())` 래퍼를 사용하세요.

### 실전 예제: ElasticNet 로지스틱 회귀와 오즈비(Odds Ratio) 해석

로지스틱 회귀 계수 $w_j$를 지수 변환($e^{w_j}$)하면 다른 조건이 일정할 때 해당 특성이 1표준편차 증가할 때의 **오즈비(Odds Ratio)**가 됩니다.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_breast_cancer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

data = load_breast_cancer(as_frame=True)
X, y = data.data, data.target

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("clf", LogisticRegression(
        penalty="elasticnet",
        solver="saga",
        l1_ratio=0.5,
        C=0.5,
        max_iter=5000,
        random_state=42,
    )),
])

pipe.fit(X_train, y_train)
y_pred = pipe.predict(X_test)
y_proba = pipe.predict_proba(X_test)[:, 1]

print(f"테스트 ROC-AUC: {roc_auc_score(y_test, y_proba):.4f}")
print(classification_report(y_test, y_pred, target_names=data.target_names))

# 영향력이 큰 상위 특성 5개 오즈비 확인 (0=malignant, 1=benign)
coef = pipe.named_steps["clf"].coef_[0]
summary = pd.DataFrame({
    "feature": X.columns,
    "coef": coef,
    "odds_ratio": np.exp(coef),
}).reindex(np.abs(coef).argsort()[::-1])

print("영향력 상위 5개 특성:")
print(summary.head(5).round(3).to_string(index=False))
```

**실행 출력 (예시):**

```text
테스트 ROC-AUC: 0.9960
              precision    recall  f1-score   support

   malignant       0.98      0.95      0.96        42
      benign       0.97      0.99      0.98        72

    accuracy                           0.97       114
   macro avg       0.97      0.97      0.97       114
weighted avg       0.97      0.97      0.97       114

영향력 상위 5개 특성:
             feature   coef  odds_ratio
       worst texture -1.042       0.353
        worst radius -0.964       0.381
worst concave points -0.892       0.410
        worst area   -0.841       0.431
    worst smoothness -0.715       0.489
```

`worst texture`가 1표준편차 증가하면 양성(`benign`)일 오즈가 약 0.353배로(즉, 악성 가능성이 크게) 변한다는 직관적 해석이 가능합니다.

---

## 7.2 서포트 벡터 머신(SVM): 마진 최대화와 커널 트릭

SVM은 두 클래스를 분리하는 초평면 중 양쪽에서 가장 가까운 샘플(**서포트 벡터**)과의 거리인 **마진(margin)**을 최대화합니다.

```mermaid
flowchart LR
    A["선형 분리 가능 / 고차원 희소"] --> B["LinearSVC<br/>(liblinear 기반, 매우 빠름)"]
    C["비선형 결정 경계 / 중소규모"] --> D["SVC(kernel='rbf')<br/>(libsvm 기반, 커널 트릭)"]
    E["비선형 + 대규모 샘플 (n > 50k)"] --> F["Nystroem / RBFSampler<br/>+ LinearSVC / SGDClassifier"]
```

### RBF 커널의 핵심 하이퍼파라미터: `C`와 `gamma`

$$K(\mathbf{x}, \mathbf{x}') = \exp\bigl(-\gamma \|\mathbf{x} - \mathbf{x}'\|_2^2\bigr)$$

| 파라미터 | 값이 작을 때 | 값이 클 때 |
| --- | --- | --- |
| **`C`** (오분류 허용 페널티) | 넓은 마진, 오분류 일부 허용 (과소적합 경향) | 좁은 마진, 훈련 샘플 완벽 분류 시도 (과적합 경향) |
| **`gamma`** (가우시안 커널 폭 역수) | 멀리 있는 샘플까지 영향 → 매끄러운 경계 | 가까운 샘플만 영향 → 복잡한 섬 모양 경계 (과적합 경향) |

`SVC`의 기본값은 `gamma="scale"`이며, $\gamma = \frac{1}{p \cdot \text{Var}(X)}$로 특성 수와 분산을 자동 보정해 안정적인 출발점을 제공합니다.

### SVC vs LinearSVC 비교

| 항목 | `LinearSVC` | `SVC(kernel="linear" / "rbf")` |
| --- | --- | --- |
| 내부 라이브러리 | `liblinear` | `libsvm` |
| 계산 복잡도 (샘플 $n$) | 대체로 $O(n)$ 수준 | 대략 $O(n^2) \sim O(n^3)$ |
| `predict_proba()` 기본 제공 | 아니오 (`CalibratedClassifierCV` 필요) | `probability=True` 시 Platt Scaling 수행 (학습 시간 5배↑) |
| 실무 권장 샘플 수 | 수만~수백만 | 수백~수만 초반 |

> [!WARNING]
> **SVM은 스케일에 극도로 민감합니다.** 커널 함수가 유클리드 거리 $\|\mathbf{x} - \mathbf{x}'\|_2^2$를 계산하므로 스케일링을 빼먹으면 값이 큰 특성 하나가 모든 거리와 결정 경계를 지배합니다. 항상 `StandardScaler` 또는 `RobustScaler`를 `Pipeline`에 포함하세요.

---

## 7.3 SVM 하이퍼파라미터 튜닝과 의사결정 함수

`GridSearchCV`로 `C`와 `gamma`를 탐색할 때는 **로그 스케일(지수 간격)**로 넓게 훑은 뒤, 유망한 구간 주변을 좁혀 재탐색하는 것이 정석입니다.

```python
import numpy as np
from sklearn.datasets import make_moons
from sklearn.metrics import accuracy_score
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC

X, y = make_moons(n_samples=600, noise=0.25, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, stratify=y, random_state=42
)

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("svc", SVC(kernel="rbf", random_state=42)),
])

param_grid = {
    "svc__C": np.logspace(-1, 3, 5),      # [0.1, 1, 10, 100, 1000]
    "svc__gamma": np.logspace(-2, 2, 5),  # [0.01, 0.1, 1, 10, 100]
}

grid = GridSearchCV(pipe, param_grid, cv=5, scoring="accuracy", n_jobs=-1)
grid.fit(X_train, y_train)

print("최적 파라미터:", grid.best_params_)
print(f"5-Fold 평균 정확도: {grid.best_score_:.4f}")
print(f"테스트 정확도: {accuracy_score(y_test, grid.predict(X_test)):.4f}")
```

**실행 출력 (예시):**

```text
최적 파라미터: {'svc__C': 1.0, 'svc__gamma': 1.0}
5-Fold 평균 정확도: 0.9467
테스트 정확도: 0.9333
```

---

## 7.4 대규모 데이터에서 비선형 SVM 활용: Nystroem 근사

샘플 수가 5만~10만을 넘어가면 `SVC(kernel="rbf")`는 학습 시간이 기하급수적으로 늘어납니다. 이때 `Nystroem` 커널 근사 변환기로 데이터를 저차원 비선형 특징 공간으로 투영한 뒤 `LinearSVC`나 `LogisticRegression`을 붙이면, 정확도는 RBF SVM에 근접하면서도 학습·추론 속도를 수십 배 이상 단축할 수 있습니다.

```python
import time
from sklearn.datasets import make_classification
from sklearn.kernel_approximation import Nystroem
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import LinearSVC

X, y = make_classification(
    n_samples=20000, n_features=20, n_informative=12,
    n_redundant=4, random_state=42,
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

approx_pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("feature_map", Nystroem(kernel="rbf", n_components=200, random_state=42)),
    ("clf", LinearSVC(C=1.0, dual="auto", max_iter=5000, random_state=42)),
])

start = time.perf_counter()
approx_pipe.fit(X_train, y_train)
elapsed = time.perf_counter() - start

scores = approx_pipe.decision_function(X_test)
print(f"Nystroem + LinearSVC 학습 시간: {elapsed:.2f}s")
print(f"테스트 ROC-AUC: {roc_auc_score(y_test, scores):.4f}")
```

> [!TIP]
> `decision_function()`은 초평면으로부터의 부호 있는 거리(마진 점수)를 반환하므로, ROC-AUC나 PR-AUC 계산에는 굳이 비싼 `SVC(probability=True)`를 쓰지 않고 `decision_function()`을 바로 넘겨도 됩니다. 실제 확률값이 필요할 때만 `CalibratedClassifierCV`를 결합하세요(11장에서 자세히 다룹니다).

---

## 7.5 실무 모델 선택 가이드

| 상황 | 권장 모델 |
| --- | --- |
| 해석 가능한 확률 출력, 빠른 베이스라인 필요 | `LogisticRegression(solver="lbfgs", C=...)` |
| 고차원 특성 중 자동 선택 필요 | `LogisticRegression(penalty="l1" / "elasticnet", solver="saga")` |
| 텍스트(TF-IDF) 같은 고차원 희소 데이터 | `LinearSVC` 또는 `LogisticRegression` |
| 수백~수만 건의 중소규모 비선형 경계 | `Pipeline([StandardScaler(), SVC(kernel="rbf")])` |
| 수만 건 이상의 대규모 비선형 근사 | `Pipeline([StandardScaler(), Nystroem(), LinearSVC()])` |

---

## 요약

- 로지스틱 회귀와 SVM의 `C`는 규제 강도의 **역수**이므로, `C`가 작을수록 규제가 강해지고 `C`가 클수록 과적합 위험이 커집니다.
- `LogisticRegression`의 계수를 지수 변환($e^{w_j}$)하면 오즈비로 직관적인 해석이 가능하며, L1/ElasticNet 규제가 필요할 때는 `saga` 솔버를 사용합니다.
- `SVC(kernel="rbf")`는 `C`와 `gamma`의 조합으로 비선형 결정 경계의 복잡도를 제어하며, 거리 기반이므로 반드시 `Pipeline` 안에서 스케일링을 선행해야 합니다.
- 대규모 데이터에서는 `SVC` 대신 `LinearSVC` 또는 `Nystroem` + `LinearSVC` 조합으로 속도와 메모리 효율을 확보할 수 있습니다.

---

## 연습문제

1. **로지스틱 회귀 규제 강도 실험**: `load_breast_cancer` 데이터에서 `C`를 `[0.001, 0.01, 0.1, 1, 10, 100]`으로 바꾸며 훈련/테스트 ROC-AUC와 L1 규제(`solver="liblinear"`) 적용 시 비영(non-zero) 계수 개수의 변화를 표로 정리하세요.
2. **SVM 스케일링의 효과**: `load_wine` 데이터에서 `SVC(kernel="rbf")`를 스케일링 없이 학습한 경우와 `StandardScaler`를 `Pipeline`으로 연결한 경우의 5-Fold 정확도를 비교하세요.
3. **LinearSVC 확률 보정**: `LinearSVC`에 `CalibratedClassifierCV(method="sigmoid", cv=5)`를 감싸 `predict_proba`를 활성화하고, `LogisticRegression`의 ROC-AUC 및 Brier score와 비교하세요.

[◀ 이전: 6장. 선형 회귀와 규제 모델](ch06-선형회귀와규제모델_Ridge_Lasso_ElasticNet.md) | [📖 목차](00-목차.md) | [다음: 8장. 결정 트리와 배깅: Random Forest ▶](ch08-결정트리와배깅_RandomForest.md)
