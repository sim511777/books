# 6장. 선형 회귀와 규제 모델 (Ridge, Lasso, ElasticNet)

[◀ 이전: 5장. 특성 공학과 특성 선택](ch05-특성공학과특성선택.md) | [📖 목차](00-목차.md) | [다음: 7장. 분류 모델 심화: 로지스틱 회귀와 SVM ▶](ch07-분류모델심화_로지스틱회귀와SVM.md)

선형 모델은 단순해 보이지만, 실무에서 가장 먼저 구축해야 할 강력한 베이스라인이자 고차원 희소 데이터(텍스트, 추천, 유전체)와 금융·의료처럼 해석 가능성이 중요한 영역에서 지금도 주력으로 쓰이는 모델입니다. 특히 특성 수가 많거나 변수 간 상관관계(다중공선성)가 강할 때 일반 최소제곱(OLS) 회귀는 계수가 폭발적으로 불안정해지므로 **규제(regularization)**가 필수입니다.

이 장에서는 `LinearRegression`의 한계에서 출발해 `Ridge`(L2), `Lasso`(L1), `ElasticNet`(L1+L2)의 수학적 직관과 최적화 특성, 내장 교차 검증(`*CV`) 모델, 이상치에 강한 `HuberRegressor`, 그리고 타깃 스케일 변환기 `TransformedTargetRegressor`까지 실무 회귀 모델링의 핵심을 정리합니다.

---

## 6.1 OLS 선형 회귀와 다중공선성의 한계

일반 선형 회귀(`LinearRegression`)는 잔차 제곱합을 최소화하는 가중치 $\mathbf{w}$를 찾습니다.

$$\min_{\mathbf{w}, b} \; \|\mathbf{y} - (X\mathbf{w} + b)\|_2^2$$

이 문제는 이론적으로 정규 방정식 $\hat{\mathbf{w}} = (X^T X)^{-1} X^T \mathbf{y}$라는 닫힌 해(closed-form solution)를 갖습니다. 그러나 다음 상황에서는 $(X^T X)$가 특이(singular) 행렬이 되거나 조건수(condition number)가 커져 추정된 가중치가 극단적으로 흔들립니다.

- **특성 수 $p$가 샘플 수 $n$보다 많거나 비슷할 때 ($p \ge n$)**
- **두 개 이상의 특성이 강하게 상관되어 있을 때 (다중공선성)**
- **훈련 데이터에 노이즈가 많을 때**

`scikit-learn`의 `LinearRegression`은 내부적으로 SVD(특잇값 분해) 기반 최소제곱을 사용하므로 역행렬이 존재하지 않아도 계산은 되지만, 과적합과 계수 불안정성 자체를 막아 주지는 못합니다.

---

## 6.2 Ridge, Lasso, ElasticNet 비교

규제는 손실 함수에 가중치 크기 패널티 항을 더해 모델 복잡도를 제어합니다. **중요한 전제 조건**은 모든 수치형 특성을 동일한 스케일(`StandardScaler` 등)로 맞추어야 패널티가 모든 특성에 공정하게 부과된다는 점입니다.

| 모델 | 목적 함수 패널티 | 계수 축소 특성 | 다중공선성 처리 | 적합한 상황 |
| --- | --- | --- | --- | --- |
| **Ridge (L2)** | $\alpha \|\mathbf{w}\|_2^2$ | 0에 가깝게 부드럽게 축소 (0이 되지 않음) | 상관된 특성의 가중치를 균등하게 배분 | 대부분 특성이 유효할 때, 안정적 예측 우선 |
| **Lasso (L1)** | $\alpha \|\mathbf{w}\|_1$ | 불필요한 계수를 정확히 `0`으로 만듦 (희소 해) | 상관 그룹 중 하나만 임의로 선택 | 소수 핵심 특성만 유효할 때, 자동 특성 선택 |
| **ElasticNet** | $\alpha \rho \|\mathbf{w}\|_1 + \frac{\alpha(1-\rho)}{2}\|\mathbf{w}\|_2^2$ | 희소성과 안정적 축소를 동시에 달성 | 상관된 특성 그룹을 함께 선택/제거 | 고차원($p \gg n$) + 다중공선성이 공존할 때 |

### 왜 Lasso는 계수를 0으로 만드는가?

기하학적으로 제약 영역 $\|\mathbf{w}\|_1 \le t$는 각 축 위에 뾰족한 꼭짓점을 가진 마름모(L1 볼) 형태입니다. 등고선 모양의 오차 타원이 확장되다가 처음 제약 영역과 만나는 지점이 축 위(특정 계수 $w_j = 0$)에 놓일 확률이 높습니다. 반면 Ridge의 제약 영역 $\|\mathbf{w}\|_2^2 \le t$는 매끄러운 원(구) 형태이므로 타원이 축에서 벗어난 지점에서 접하게 되어 모든 계수가 0이 아닌 작은 값을 유지합니다.

---

## 6.3 실전 비교: 계수 경로와 내장 `*CV` 모델

`scikit-learn`은 최적의 규제 강도 $\alpha$를 효율적으로 탐색하는 `RidgeCV`, `LassoCV`, `ElasticNetCV` 클래스를 제공합니다. 특히 `RidgeCV`는 기본적으로 **Leave-One-Out 교차 검증(GCV)**을 닫힌 해로 계산하므로 일반 `GridSearchCV`보다 압도적으로 빠릅니다.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import make_regression
from sklearn.linear_model import (
    ElasticNetCV,
    LassoCV,
    LinearRegression,
    RidgeCV,
)
from sklearn.metrics import root_mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

# 다중공선성이 존재하는 고차원 합성 회귀 데이터
X, y, true_coef = make_regression(
    n_samples=250,
    n_features=40,
    n_informative=8,
    noise=15.0,
    effective_rank=10,
    coef=True,
    random_state=42,
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42
)

alphas = np.logspace(-3, 3, 60)

models = {
    "OLS": LinearRegression(),
    "RidgeCV": RidgeCV(alphas=alphas),
    "LassoCV": LassoCV(alphas=alphas, cv=5, max_iter=10000, random_state=42),
    "ElasticNetCV": ElasticNetCV(
        l1_ratio=[0.1, 0.5, 0.7, 0.9, 0.95],
        alphas=alphas,
        cv=5,
        max_iter=10000,
        random_state=42,
    ),
}

rows = []
for name, estimator in models.items():
    pipe = Pipeline([("scaler", StandardScaler()), ("model", estimator)])
    pipe.fit(X_train, y_train)
    pred = pipe.predict(X_test)
    rmse = root_mean_squared_error(y_test, pred)
    coef = pipe.named_steps["model"].coef_
    nonzero = int(np.sum(np.abs(coef) > 1e-6))
    best_alpha = getattr(pipe.named_steps["model"], "alpha_", None)
    rows.append({
        "Model": name,
        "Test RMSE": round(rmse, 3),
        "Non-zero Coefs": f"{nonzero}/{X.shape[1]}",
        "Best Alpha": f"{best_alpha:.4f}" if best_alpha is not None else "-",
    })

print(pd.DataFrame(rows).to_string(index=False))
```

**실행 출력 (예시):**

```text
       Model  Test RMSE Non-zero Coefs Best Alpha
         OLS     16.924          40/40          -
     RidgeCV     15.482          40/40     3.6815
     LassoCV     14.871          11/40     0.5784
ElasticNetCV     14.953          14/40     0.6428
```

> [!TIP]
> `scikit-learn` 1.4+부터 RMSE 계산 함수로 `mean_squared_error(..., squared=False)`가 deprecated(1.6에서 제거)되고 **`root_mean_squared_error(y_true, y_pred)`**가 표준으로 도입되었습니다. 최신 코드에서는 항상 `root_mean_squared_error`를 사용하세요.

### ElasticNet의 `l1_ratio` 해석

- `l1_ratio = 1.0`: 순수 Lasso
- `l1_ratio = 0.0`: 순수 Ridge (단, 수치 안정성을 위해 이 경우 `Ridge` 사용 권장)
- `l1_ratio = 0.5`: L1과 L2 패널티를 균등 혼합
- 실무 팁: `[0.1, 0.5, 0.7, 0.9, 0.95, 0.99]`처럼 1.0에 가까운 값까지 포함해 탐색하면 좋은 균형점을 찾기 쉽습니다.

---

## 6.4 타깃 변환과 이상치에 강한 선형 회귀

### TransformedTargetRegressor: 타깃 로그 변환 자동화

부동산 가격, 매출액, 배송 시간처럼 타깃 분포가 오른쪽으로 크게 치우친 경우 $\log(1 + y)$로 변환해 학습하면 잔차의 등분산성과 정규성이 크게 개선됩니다. 하지만 수동으로 변환하면 예측할 때마다 `np.expm1` 역변환을 잊기 쉽습니다. `TransformedTargetRegressor`는 이를 파이프라인 안에 안전하게 캡슐화합니다.

```python
import numpy as np
from sklearn.compose import TransformedTargetRegressor
from sklearn.datasets import fetch_california_housing
from sklearn.linear_model import RidgeCV
from sklearn.metrics import root_mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

X, y = fetch_california_housing(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

base = Pipeline([("scaler", StandardScaler()), ("ridge", RidgeCV(alphas=np.logspace(-2, 3, 20)))])
base.fit(X_train, y_train)
print(f"원본 타깃 RMSE: {root_mean_squared_error(y_test, base.predict(X_test)):.4f}")

ttr = TransformedTargetRegressor(
    regressor=Pipeline([("scaler", StandardScaler()), ("ridge", RidgeCV(alphas=np.logspace(-2, 3, 20)))]),
    func=np.log1p,
    inverse_func=np.expm1,
)
ttr.fit(X_train, y_train)
print(f"로그 타깃 RMSE: {root_mean_squared_error(y_test, ttr.predict(X_test)):.4f}")
```

### 이상치(Outlier)에 강한 로버스트 회귀: HuberRegressor

MSE 손실은 잔차를 제곱하므로 소수의 극단적인 이상치가 회귀선을 크게 끌어당깁니다. `HuberRegressor`는 작은 오차($|r| \le \epsilon \sigma$)에는 제곱 손실(L2)을, 큰 오차에는 선형 손실(L1)을 적용해 매끄러운 미분 가능성과 이상치 저항성을 동시에 확보합니다.

```python
import numpy as np
from sklearn.linear_model import HuberRegressor, Ridge
from sklearn.metrics import root_mean_squared_error

rng = np.random.default_rng(42)
X = rng.normal(size=(200, 3))
y = X @ np.array([3.0, -2.0, 1.5]) + rng.normal(scale=0.5, size=200)

# 훈련 데이터 5%에 극단적 이상치 주입
y_train_noisy = y[:150].copy()
outlier_idx = rng.choice(150, size=8, replace=False)
y_train_noisy[outlier_idx] += 40.0

ridge = Ridge(alpha=1.0).fit(X[:150], y_train_noisy)
huber = HuberRegressor(epsilon=1.35, alpha=0.01).fit(X[:150], y_train_noisy)

print("실제 계수:    ", [3.0, -2.0, 1.5])
print("Ridge 계수:   ", ridge.coef_.round(2))
print("Huber 계수:   ", huber.coef_.round(2))
print(f"테스트 RMSE (Ridge): {root_mean_squared_error(y[150:], ridge.predict(X[150:])):.3f}")
print(f"테스트 RMSE (Huber): {root_mean_squared_error(y[150:], huber.predict(X[150:])):.3f}")
```

**실행 출력 (예시):**

```text
실제 계수:     [3.0, -2.0, 1.5]
Ridge 계수:    [2.31, -1.68, 2.09]
Huber 계수:    [3.04, -1.97, 1.49]
테스트 RMSE (Ridge): 2.714
테스트 RMSE (Huber): 0.491
```

> [!NOTE]
> `scikit-learn`의 다른 로버스트 회귀 옵션으로 **분위수 회귀**(`QuantileRegressor`, $q=0.5$일 때 중앙값 회귀 및 예측 구간 추정)와 극단 이상치가 20~40%에 달할 때 사용하는 `RANSACRegressor`도 있습니다.

---

## 6.5 대규모 데이터와 해석 시 주의점

### 솔버 선택 가이드 (`Ridge`, `Lasso`, `SGDRegressor`)

데이터 규모와 희소성(sparsity)에 따라 적절한 솔버를 선택하면 학습 시간을 크게 단축할 수 있습니다.

| 모델 / 솔버 | 특징 | 적합한 데이터 크기 및 형태 |
| --- | --- | --- |
| `Ridge(solver="auto")` | 상황에 따라 Cholesky/SVD/LSQR 자동 선택 | 일반적인 중소규모 밀집 데이터 |
| `Ridge(solver="sag" / "saga")` | 확률적 평균 경사 하강법, 스케일링 필수 | 샘플 수 $n$과 특성 수 $p$가 모두 큰 데이터 |
| `Ridge(solver="lsqr")` | 반복적 최소제곱, 희소 행렬 지원 | 고차원 희소 행렬 (예: TF-IDF) |
| `SGDRegressor(penalty="l2" / "elasticnet")` | 미니배치/온라인 학습 (`partial_fit`) 지원 | 메모리에 올리기 힘든 초대규모 데이터 |

```python
from sklearn.linear_model import SGDRegressor
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

sgd_pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("reg", SGDRegressor(
        loss="huber",
        penalty="elasticnet",
        l1_ratio=0.15,
        alpha=0.001,
        max_iter=2000,
        tol=1e-4,
        early_stopping=True,
        random_state=42,
    )),
])
```

### 실무 해석 및 디버깅 체크리스트

1. **스케일링 필수**: `StandardScaler` 없이 `Ridge`나 `Lasso`를 학습하면 단위가 큰 특성(예: 연봉 50,000,000)의 계수가 자연스럽게 작아져 패널티를 거의 받지 않고, 단위가 작은 특성(예: 이자율 0.03)만 과도하게 축소됩니다.
2. **수렴 경고 (`ConvergenceWarning`)**: `Lasso`나 `ElasticNet`은 좌표 하강법(coordinate descent)을 사용합니다. 수렴 경고가 뜨면 `StandardScaler` 적용 여부를 확인하고 `max_iter`를 늘리거나 `tol`을 점검하세요.
3. **절편(`intercept_`)에는 규제를 걸지 않음**: `scikit-learn`의 규제 선형 모델은 기본적으로 절편에 패널티를 적용하지 않습니다.
4. **계수 크기 ≠ 인과관계**: 다중공선성이 있는 상태에서 상관 계수가 음수/양수로 뒤집히거나 0이 될 수 있습니다. 비즈니스 의사결정 해석 전 반드시 VIF(분산 팽창 지수)나 상관 행렬을 확인하세요.
5. **잔차 진단**: 모델 성능이 기대보다 낮다면 예측값 대비 잔차 산점도를 그려 비선형 패턴이나 이분산성이 남아 있는지 점검하고, 필요시 5장의 `PolynomialFeatures` / `SplineTransformer`나 `TransformedTargetRegressor`를 추가하세요.

---

## 요약

- 일반 최소제곱(`LinearRegression`)은 다중공선성과 고차원 데이터에서 과적합과 계수 불안정성을 보입니다.
- **Ridge(L2)**는 모든 계수를 0 근처로 부드럽게 축소하며, **Lasso(L1)**는 불필요한 계수를 0으로 만들어 희소 모델을 만들고, **ElasticNet(L1+L2)**은 둘의 장점을 결합해 상관 그룹을 안정적으로 처리합니다.
- 규제 모델을 사용할 때는 **반드시 특성 스케일링(`StandardScaler`)을 `Pipeline` 내부에서 선행**해야 합니다.
- `RidgeCV`, `LassoCV`, `ElasticNetCV`로 규제 강도를 빠르게 교차 검증하고, 치우친 타깃은 `TransformedTargetRegressor`로, 이상치가 많은 데이터는 `HuberRegressor`로 대응할 수 있습니다.

---

## 연습문제

1. **규제 경로(Regularization Path) 시각화**: `make_regression`으로 만든 데이터에서 `alpha`를 `1e-3`부터 `1e3`까지 로그 스케일로 변화시키며 `Ridge`와 `Lasso`의 계수 크기 변화를 그래프로 비교하고, 두 모델의 축소 패턴 차이를 설명하세요.
2. **스케일링 누락의 영향 실험**: 일부 특성에 `1000`을 곱한 뒤 `StandardScaler` 없이 `LassoCV`를 학습한 결과와, `Pipeline([StandardScaler(), LassoCV()])`의 결과를 테스트 RMSE와 선택된 계수 개수 측면에서 비교하세요.
3. **예측 구간 추정**: `QuantileRegressor`를 이용해 `quantile=0.1`, `0.5`, `0.9` 세 모델을 학습하고, 테스트 데이터의 80% 예측 구간(prediction interval) 포함률(coverage)을 계산해 보세요.

[◀ 이전: 5장. 특성 공학과 특성 선택](ch05-특성공학과특성선택.md) | [📖 목차](00-목차.md) | [다음: 7장. 분류 모델 심화: 로지스틱 회귀와 SVM ▶](ch07-분류모델심화_로지스틱회귀와SVM.md)
