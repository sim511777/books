# 부록. 실무 치트시트와 점검 가이드

[◀ 이전: 18장. 실전 고객 이탈 예측 엔드투엔드 프로젝트](ch18-실전고객이탈예측엔드투엔드프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 scikit-learn 프로젝트를 설계·검토·배포할 때 빠르게 꺼내 볼 수 있는 **Estimator 선택 가이드**, **평가지표 치트시트**, **데이터 누수 체크리스트**, 그리고 **자주 발생하는 오류 트러블슈팅**을 정리한 참고 자료다.

## A.1 Estimator 선택 가이드

### 지도 학습 — 분류(Classification)

| 상황 / 데이터 특성 | 1순위 추천 모델 | 대안 모델 | 핵심 유의점 |
|---|---|---|---|
| 빠른 베이스라인, 해석 중요, 선형 경계 | `LogisticRegression` | `RidgeClassifier` | 수치 스케일링 필수, `C`로 규제 강도 조절 |
| 고차원 희소 텍스트(TF-IDF) | `LogisticRegression` / `LinearSVC` | `MultinomialNB` | `LinearSVC`는 확률 미제공(`CalibratedClassifierCV` 결합) |
| 중소규모 정형 데이터 (< 1만 행), 비선형 | `RandomForestClassifier` | `SVC(kernel="rbf")` | `RandomForest`는 스케일링 불필요, `SVC`는 스케일링 필수 |
| 중대규모 정형 데이터 (> 1만 행), 최고 성능 | `HistGradientBoostingClassifier` | LightGBM / XGBoost | 결측치·범주형 네이티브 지원, `early_stopping` 활용 |
| 확률 값 자체의 정확도가 중요 | `LogisticRegression` + 보정 | `CalibratedClassifierCV(HistGB)` | `Brier Score`와 보정 곡선 필수 점검 |

### 지도 학습 — 회귀(Regression)

| 상황 / 데이터 특성 | 1순위 추천 모델 | 대안 모델 | 핵심 유의점 |
|---|---|---|---|
| 베이스라인, 다중공선성 존재 | `Ridge` | `ElasticNet` | 스케일링 필수 |
| 희소 특성 선택이 동시에 필요 | `Lasso` / `ElasticNet` | `Ridge` | 상관된 변수 중 하나만 남기는 `Lasso` 특성 주의 |
| 이상치가 많은 타깃 변수 | `HuberRegressor` | `HistGradientBoostingRegressor(loss="absolute_error")` | MSE 기반 모델은 극단치에 민감 |
| 비선형 정형 데이터, 대용량 | `HistGradientBoostingRegressor` | `RandomForestRegressor` | `min_samples_leaf`, `l2_regularization` 튜닝 |
| 예측 구간(분위수) 필요 | `HistGradientBoostingRegressor(loss="quantile")` | `QuantileRegressor` | 상위/하위 분위수(예: 0.1, 0.9) 개별 학습 |

### 비지도 학습 — 군집화 & 이상 탐지

| 목적 | 추천 알고리즘 | 특징 |
|---|---|---|
| 구형 클러스터, 클러스터 수 $K$ 알고 있음 | `KMeans` (`MiniBatchKMeans`) | 스케일링 필수, 빠름 |
| 밀도 기반·임의 형태 클러스터, 노이즈 분리 | `DBSCAN` / `HDBSCAN` | 클러스터 수 자동 결정 (scikit-learn 1.3+ `HDBSCAN` 내장) |
| 고차원 이상 탐지 (전역/국소) | `IsolationForest` | 빠르고 스케일링 둔감, `contamination` 신중 설정 |
| 밀도 기반 국소 이상 탐지 | `LocalOutlierFactor` | 신규 데이터 추론 시 `novelty=True` 필수 |

## A.2 평가지표 치트시트

### 분류 지표

| 지표 | scikit-learn `scoring` 문자열 | 수식/의미 | 언제 쓰는가 |
|---|---|---|---|
| Accuracy | `"accuracy"` | 전체 중 정답 비율 | 클래스가 균형일 때만 사용 |
| Balanced Accuracy | `"balanced_accuracy"` | 클래스별 Recall의 평균 | 불균형 데이터 기본 점검 |
| Precision | `"precision"` | 예측 양성 중 실제 양성 비율 | 오탐(FP) 비용이 클 때 (스팸 차단 등) |
| Recall | `"recall"` | 실제 양성 중 탐지 비율 | 미탐(FN) 비용이 클 때 (질병, 사기 등) |
| F1 / F$\beta$ | `"f1"` / `make_scorer(fbeta_score, beta=2)` | Precision과 Recall 조화평균 | 단일 임계값 요약 필요 시 |
| ROC-AUC | `"roc_auc"` | TPR vs FPR 곡선 아래 면적 | 클래스 순위 분별력 (심한 불균형엔 낙관적) |
| PR-AUC | `"average_precision"` | Precision vs Recall 곡선 아래 면적 | **불균형 이진 분류 최우선 지표** |
| Log Loss | `"neg_log_loss"` | 음의 로그 우도 | 확률 품질 평가 (극단적 오답에 큰 패널티) |
| Brier Score | `"neg_brier_score"` | 예측 확률과 정답의 MSE | 확률 보정 상태 정량 점검 |

### 회귀 지표

| 지표 | scikit-learn `scoring` 문자열 | 특징 |
|---|---|---|
| MAE | `"neg_mean_absolute_error"` | 해석 쉬움, 이상치에 강함 |
| RMSE | `"neg_root_mean_squared_error"` | 큰 오차에 강한 패널티, 타깃과 단위 동일 |
| MAPE | `"neg_mean_absolute_percentage_error"` | 비율 오차, **타깃이 0에 가까우면 폭발 주의** |
| $R^2$ | `"r2"` | 평균 예측 대비 설명력, 음수 가능 |

> **참고:** scikit-learn의 손실 지표(`scoring="neg_*"`)는 항상 "클수록 좋다"는 규칙을 따르기 위해 부호를 반전해 반환한다. 리포트 시 `-score`로 부호를 되돌려 해석하라.

## A.3 데이터 누수(Data Leakage) 체크리스트

모델의 검증 점수가 비정상적으로 높거나 배포 후 성능이 급락했다면 아래 항목을 순서대로 점검하라.

- [ ] **분할 전 전처리 금지**: `StandardScaler`, `SimpleImputer`, `OneHotEncoder`, `SelectKBest`, `PCA`를 `train_test_split` 이전에 호출하지 않았는가?
- [ ] **Pipeline 캡슐화**: 모든 전처리와 특성 선택, 리샘플링(`imblearn.pipeline.Pipeline`)이 교차 검증 루프 내부의 `Pipeline` 안에 들어가 있는가?
- [ ] **시간 순서 준수**: 시계열·로그 데이터에 무작위 `KFold` 대신 `TimeSeriesSplit`을 사용했는가?
- [ ] **그룹 누수 차단**: 동일 고객/환자/세션의 여러 행이 훈련과 검증 세트에 동시에 들어가지 않도록 `GroupKFold` / `StratifiedGroupKFold`를 썼는가?
- [ ] **미래 정보(Look-ahead) 제거**: 타깃 발생 시점 이후에만 알 수 있는 컬럼(예: 해지 사유 코드, 최종 정산 금액)을 입력 특성에서 제외했는가?
- [ ] **임계값/하이퍼파라미터 격리**: 결정 임계값과 하이퍼파라미터 탐색을 테스트 세트가 아닌 훈련 세트의 교차 검증(OOF)으로만 수행했는가?
- [ ] **커스텀 Transformer 순수성**: `transform()` 내부에서 입력 배치의 평균/중앙값/분위수를 새로 계산하지 않고 `fit()`에서 학습한 속성(`*_`)만 참조하는가?

## A.4 자주 발생하는 오류 트러블슈팅

| 오류 / 경고 메시지 | 원인 | 해결책 |
|---|---|---|
| `ConvergenceWarning: lbfgs failed to converge` | 스케일 미조정 또는 `max_iter` 부족 | `StandardScaler()` 추가 및 `max_iter=1000` 이상 설정 |
| `ValueError: Found unknown categories` | 테스트/서빙 시 학습에 없던 범주 유입 | `OneHotEncoder(handle_unknown="ignore")` 설정 |
| `NotFittedError` | `fit()` 호출 전에 `transform`/`predict` 호출 | `Pipeline` 사용 또는 `fit()` 선행 확인 |
| `PicklingError: Can't pickle <function <lambda>>` | `FunctionTransformer`에 `lambda` 전달 | 모듈 최상위 `def` 함수로 교체 |
| `InconsistentVersionWarning` | 학습·서빙 `scikit-learn` 버전 불일치 | 환경 버전 고정 또는 `ONNX` 변환 고려 |
| `UserWarning: X does not have valid feature names` | DataFrame으로 학습 후 NumPy 배열로 예측 | `Pipeline` 전체에 동일 타입으로 입력 전달 |

## A.5 추천 공식 문서 및 학습 리소스

- scikit-learn 공식 User Guide: [https://scikit-learn.org/stable/user_guide.html](https://scikit-learn.org/stable/user_guide.html)
- scikit-learn Common Pitfalls (데이터 누수·전처리 주의사항): [https://scikit-learn.org/stable/common_pitfalls.html](https://scikit-learn.org/stable/common_pitfalls.html)
- scikit-learn Developing Estimators 가이드: [https://scikit-learn.org/stable/developers/develop.html](https://scikit-learn.org/stable/developers/develop.html)
- `skl2onnx` 공식 문서: [https://onnx.ai/sklearn-onnx/](https://onnx.ai/sklearn-onnx/)
- `skops` 공식 문서 (안전한 모델 공유): [https://skops.readthedocs.io/](https://skops.readthedocs.io/)

---

[◀ 이전: 18장. 실전 고객 이탈 예측 엔드투엔드 프로젝트](ch18-실전고객이탈예측엔드투엔드프로젝트.md) | [📖 목차](00-목차.md)
