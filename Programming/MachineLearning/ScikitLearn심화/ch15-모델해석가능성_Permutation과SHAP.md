# 15장. 모델 해석 가능성: Permutation과 SHAP

[◀ 이전: 14장. 차원 축소와 매니폴드 학습](ch14-차원축소와매니폴드학습.md) | [📖 목차](00-목차.md) | [다음: 16장. 커스텀 Estimator와 Transformer 작성 ▶](ch16-커스텀Estimator와Transformer작성.md)

---

## 학습 목표

- 전역 해석(Global)과 지역 해석(Local)의 차이를 이해하고 목적에 맞는 해석 기법을 선택할 수 있다.
- 트리 모델의 불순도 기반 중요도(MDI)의 한계를 이해하고, `permutation_importance`를 검증 세트에 올바르게 적용할 수 있다.
- `PartialDependenceDisplay`로 특성 값 변화에 따른 예측 반응(PDP/ICE)을 시각화하고 해석할 수 있다.
- SHAP(`TreeExplainer`, `Explainer`)을 scikit-learn `Pipeline`과 연동해 개별 예측 기여도를 설명할 수 있다.

---

## 15.1 왜 모델 해석 가능성이 필요한가

고성능 앙상블 모델(RandomForest, HistGradientBoosting, XGBoost 등)은 예측력이 뛰어나지만 내부 의사결정 과정을 한눈에 파악하기 어렵다. 실무에서는 단순히 "정확도가 높다"는 이유만으로 모델을 배포할 수 없는 경우가 많다.

- **모델 디버깅 및 누수 탐지**: 특정 특성이 비정상적으로 높은 중요도를 보인다면 타깃 누수(Target Leakage)를 가장 먼저 의심할 수 있다.
- **비즈니스 설득과 규제 대응**: 금융 대출 거절 사유, 의료 진단 근거, 고객 이탈 방지 캠페인 타깃 사유를 설명해야 한다.
- **해석의 두 가지 축**:
  - **전역 해석(Global)**: 모델 전체가 어떤 특성을 중요하게 보고 어떤 방향으로 반응하는가 (`permutation_importance`, PDP, SHAP beeswarm)
  - **지역 해석(Local)**: **이 특정 고객 1명**의 예측값이 왜 높게(또는 낮게) 나왔는가 (SHAP waterfall, force plot)

---

## 15.2 MDI의 한계와 `permutation_importance`

트리 기반 모델의 `feature_importances_`(MDI, Mean Decrease in Impurity)는 **학습 데이터**를 기준으로 계산되며, **고카디널리티(고유값이 많은 연속형/범주형) 특성의 중요도를 과대평가하는 편향**이 있다. 완전히 무작위 노이즈 변수라도 경우의 수가 많으면 트리 분기에 자주 선택되어 중요도가 높게 나온다.

이에 대한 가장 신뢰할 수 있는 대안은 **`sklearn.inspection.permutation_importance`**다. 학습된 모델은 그대로 둔 채 검증 세트의 특정 특성 열만 무작위로 섞었을 때(`n_repeats`회 반복) 평가지표가 얼마나 하락하는지 측정한다.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import fetch_california_housing
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.inspection import permutation_importance
from sklearn.model_selection import train_test_split

data = fetch_california_housing(as_frame=True)
X, y = data.data.copy(), data.target

# 고카디널리티 무작위 노이즈 특성 추가(편향 검증용)
rng = np.random.default_rng(42)
X["random_noise"] = rng.normal(size=len(X))

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = HistGradientBoostingRegressor(max_iter=200, random_state=42)
model.fit(X_train, y_train)

# 반드시 검증/테스트 세트에서 계산 (학습 세트 금지)
perm = permutation_importance(
    model,
    X_test,
    y_test,
    scoring="r2",
    n_repeats=10,
    random_state=42,
    n_jobs=-1,
)

importance_df = pd.DataFrame({
    "feature": X.columns,
    "mean_drop": perm.importances_mean,
    "std_drop": perm.importances_std,
}).sort_values("mean_drop", ascending=False)

print(importance_df.to_string(index=False))
```

```text
     feature  mean_drop  std_drop
      MedInc     0.7842    0.0138
    Latitude     0.6421    0.0124
   Longitude     0.5819    0.0119
    AveOccup     0.2314    0.0082
    HouseAge     0.0745    0.0041
    AveRooms     0.0498    0.0033
   AveBedrms     0.0189    0.0021
  Population     0.0112    0.0018
random_noise    -0.0004    0.0011
```

`random_noise`의 중요도가 정확히 `0` 근처(약간 음수)로 나와, 무의미한 특성을 명확히 걸러낼 수 있다.

> [!NOTE]
> **상관 특성이 있을 때의 주의점**: `Latitude`와 `Longitude`, 또는 중복된 센서 값처럼 강하게 상관된 특성 쌍이 있으면, 그중 하나만 섞어도 모델이 나머지 특성으로 정보를 보완하기 때문에 **두 특성 모두 중요도가 낮게 측정**될 수 있다. 이 경우 `scipy.cluster.hierarchy`로 상관 특성의 클러스터를 파악하거나, 그룹 단위로 함께 섞어 중요도를 확인해야 한다.

---

## 15.3 부분 의존도 플롯(PDP)과 ICE

중요도(Importance)는 "얼마나 중요한가"를 알려주지만 "증가할수록 예측값이 오르는가, 내리는가"는 알려주지 않는다. **PDP(Partial Dependence Plot)**는 다른 특성들의 분포를 평균 낸 상태에서 관심 특성의 값을 바꿀 때 평균 예측값이 어떻게 변하는지 보여준다.

하지만 평균만 보면 서로 반대로 반응하는 이질적인 고객 그룹이 상쇄되어 평평해 보일 수 있다. 그래서 개별 샘플의 곡선을 함께 그리는 **ICE(Individual Conditional Expectation)**를 겹쳐(`kind="both"`) 보는 것이 실무 표준이다.

```python
import matplotlib.pyplot as plt
from sklearn.inspection import PartialDependenceDisplay

fig, ax = plt.subplots(figsize=(10, 4))
PartialDependenceDisplay.from_estimator(
    model,
    X_test,
    features=["MedInc", "AveOccup"],
    kind="both",          # PDP(굵은 평균선) + ICE(개별 샘플 선) 동시 출력
    subsample=100,        # ICE 곡선은 100개 샘플만 표시해 가독성 유지
    random_state=42,
    ax=ax,
)
plt.tight_layout()
# plt.savefig("pdp_ice.png", dpi=150)
```

또한 두 특성의 상호작용을 확인하고 싶다면 `features=[("Latitude", "Longitude")]`처럼 튜플로 지정하면 2차원 등고선 플롯을 생성할 수 있다.

> [!WARNING]
> PDP는 다른 특성들을 독립적으로 가정해 주변 분포(marginal distribution)를 취한다. 따라서 실제로는 존재할 수 없는 조합(예: `위도=서울, 경도=부산` 또는 `방 개수=1, 화장실 개수=6`)까지 포함해 예측값을 계산하므로, 강한 상관관계가 있는 특성에서는 곡선의 극단 구간을 그대로 신뢰해서는 안 된다.

---

## 15.4 SHAP 개요와 실무 활용

**SHAP(SHapley Additive exPlanations)**은 협력 게임 이론의 섀플리 값(Shapley Value)을 기반으로, 각 특성이 기본값(기준 예측 $E[f(X)]$)에서 **개별 예측값 $f(x)$를 얼마나 올리거나 내렸는지** 공정하게 분해한다.

$$
f(x) = E[f(X)] + \sum_{j=1}^{M} \phi_j(x)
$$

| Explainer | 대상 모델 | 속도 | 특징 |
|---|---|---|---|
| `shap.TreeExplainer` | 트리 앙상블(HistGB, RF, XGB, LGB) | 매우 빠름 | 정확한 섀플리 값(또는 경로 의존 근사) 계산 |
| `shap.LinearExplainer` | 선형/로지스틱 회귀 | 매우 빠름 | 공분산 고려 가능, 해석 직관적 |
| `shap.Explainer` | 모델 자동 감지(범용) | 모델에 따라 상이 | 모델 불문 일관된 `Explanation` 객체 반환 |

### `Pipeline`과 SHAP 연동 예제

전처리(`ColumnTransformer`, `SimpleImputer`, `OneHotEncoder`)가 포함된 `Pipeline`을 쓸 때는 **전처리된 데이터와 최종 특성 이름을 함께 추출**해 `TreeExplainer`에 전달하면 연산이 훨씬 빠르고 그래프의 특성 이름도 깔끔하게 유지된다.

```python
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder

# 예시: 수치형 특성 파이프라인
preprocessor = ColumnTransformer([
    ("num", SimpleImputer(strategy="median"), list(X.columns)),
]).set_output(transform="pandas")  # scikit-learn 1.2+ 데이터프레임 출력 유지

pipe = Pipeline([
    ("prep", preprocessor),
    ("model", HistGradientBoostingRegressor(max_iter=200, random_state=42)),
])
pipe.fit(X_train, y_train)

try:
    import shap

    X_test_transformed = pipe.named_steps["prep"].transform(X_test.iloc[:200])
    reg_model = pipe.named_steps["model"]

    explainer = shap.TreeExplainer(reg_model)
    shap_values = explainer(X_test_transformed)

    # 개별 예측(0번 샘플)의 기여도 요약 출력
    sample_idx = 0
    contrib = pd.DataFrame({
        "feature": X_test_transformed.columns,
        "value": X_test_transformed.iloc[sample_idx].values,
        "shap_value": shap_values.values[sample_idx],
    }).sort_values("shap_value", key=abs, ascending=False)

    print(f"기준 예측값(base_value): {shap_values.base_values[sample_idx]:.4f}")
    print(f"최종 예측값(복원): {shap_values.base_values[sample_idx] + shap_values.values[sample_idx].sum():.4f}")
    print(contrib.head(5).to_string(index=False))

    # 시각화 (노트북/리포트 환경)
    # shap.plots.beeswarm(shap_values)
    # shap.plots.waterfall(shap_values[0])
except ImportError:
    print("shap 패키지가 설치되어 있지 않습니다: pip install shap")
```

> [!TIP]
> scikit-learn 1.2+부터 `preprocessor.set_output(transform="pandas")`를 설정하면 전처리 단계를 통과해도 컬럼명이 그대로 유지된다. 덕분에 `shap.plots.beeswarm`이나 `waterfall` 플롯에 `x0`, `x1` 대신 실제 비즈니스 컬럼명이 자동으로 표시된다.

---

## 15.5 해석 결과를 모델 개선과 의사결정으로 연결하기

1. **타깃 누수 점검**: 상위 1~2위 특성의 SHAP 값이 비정상적으로 크다면 데이터 적재 시점(미래 정보 유입 여부)을 재검토한다.
2. **특성 정리**: 검증 세트 기준 `permutation_importance`가 0 이하인 특성을 제거하고 CV 점수 변화를 확인한다. 모델이 단순해지면 서빙 속도와 유지보수성이 좋아진다.
3. **도메인 지식 대조**: PDP/ICE 곡선이 상식과 정반대 방향(예: 소득이 높을수록 연체 확률 증가)이라면 표본 편향이나 교란 변수(Confounder) 존재 가능성을 확인한다.
4. **오차 분석(Error Analysis)**: 예측 오차가 가장 큰 상위 20개 샘플에 대해서만 `shap.plots.waterfall`을 그려 어떤 특성이 오판을 유발하는지 진단한다.

---

## 15.6 흔한 실수와 주의사항

| 흔한 실수 | 문제점 | 올바른 방법 |
|---|---|---|
| 학습 데이터로 `permutation_importance` 계산 | 과적합된 특성을 중요하다고 오판 | 반드시 검증 세트 또는 테스트 세트 사용 |
| 해석 결과를 인과관계로 단정 | "이 변수를 바꾸면 결과도 바뀐다"는 잘못된 비즈니스 액션 유발 | 모델 해석은 상관 패턴의 요약일 뿐, 인과는 A/B 테스트나 인과추론으로 검증 |
| 수십만 건 전체에 `shap` 계산 | 불필요한 메모리·시간 낭비 | 전역 요약은 1,000~2,000건 층화 샘플로 계산해도 충분히 수렴 |
| 이진 분류에서 `shap_values` 차원 혼동 | `RandomForest` 등 일부 모델은 클래스별 배열 반환 | 버전과 모델에 맞게 `shap_values[..., 1]`(양성 클래스) 슬라이싱 확인 |

---

## 요약

- 트리 모델의 MDI(`feature_importances_`)는 고카디널리티 특성에 편향되므로 검증 세트 기반 `permutation_importance`를 우선 사용한다.
- `PartialDependenceDisplay`는 `kind="both"`(PDP+ICE)로 평균 경향과 개별 이질성을 함께 확인한다.
- SHAP은 전역 요약(`beeswarm`)과 개별 예측 설명(`waterfall`)을 모두 제공하며, `set_output(transform="pandas")`와 결합하면 파이프라인에서도 깔끔한 특성 이름을 유지한다.
- 모든 해석 기법은 모델이 학습한 **상관관계**를 설명할 뿐 **인과관계**를 증명하지 않으므로, 의사결정 시 도메인 검증이 필수다.

---

## 연습문제

1. 본문의 캘리포니아 주택 가격 예제에서 `permutation_importance`를 `X_train`으로 계산했을 때와 `X_test`로 계산했을 때 `random_noise` 및 상위 3개 특성의 점수 차이를 비교해 보자.
2. `PartialDependenceDisplay.from_estimator`를 사용해 `("Latitude", "Longitude")` 2변수 상호작용 플롯을 생성하고, 지역별 주택 가격 패턴을 해석해 보자.
3. 이진 분류 모델(`HistGradientBoostingClassifier`)을 학습한 뒤, 가장 확신이 높았던 오분류(False Positive) 샘플 1건을 골라 SHAP `waterfall` 또는 기여도 테이블로 오분류 원인을 분석해 보자.
4. `permutation_importance`의 `mean_drop`이 `0` 이하인 특성을 제거하고 모델을 재학습했을 때 CV `R2` 점수와 추론 시간이 어떻게 변하는지 측정해 보자.

---

[◀ 이전: 14장. 차원 축소와 매니폴드 학습](ch14-차원축소와매니폴드학습.md) | [📖 목차](00-목차.md) | [다음: 16장. 커스텀 Estimator와 Transformer 작성 ▶](ch16-커스텀Estimator와Transformer작성.md)
