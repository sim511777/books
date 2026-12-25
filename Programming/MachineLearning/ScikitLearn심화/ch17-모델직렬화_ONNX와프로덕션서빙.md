# 17장. 모델 직렬화, ONNX와 프로덕션 서빙

[◀ 이전: 16장. 커스텀 Estimator와 Transformer 작성](ch16-커스텀Estimator와Transformer작성.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 고객 이탈 예측 엔드투엔드 프로젝트 ▶](ch18-실전고객이탈예측엔드투엔드프로젝트.md)

---

잘 훈련된 모델이라도 노트북 메모리에만 머물러 있으면 비즈니스 가치를 만들지 못한다. 모델을 프로덕션 환경에 안전하게 배포하려면 **재현 가능한 직렬화(serialization)**, **언어·버전 독립적인 추론 포맷(ONNX)**, **검증 가능한 API 서빙 계층(FastAPI)**, 그리고 **추론 모니터링**까지 하나의 흐름으로 설계해야 한다.

이 장에서는 scikit-learn 파이프라인의 직렬화 전략을 비교하고, `joblib`과 `skl2onnx` + `onnxruntime` 기반 추론 최적화, 그리고 FastAPI를 활용한 프로덕션 서빙 패턴을 단계별로 구축한다.

## 17.1 직렬화 포맷 비교: pickle, joblib, skops, ONNX

실무에서 scikit-learn 모델을 저장할 때 자주 고려하는 네 가지 방식의 특성은 다음과 같다.

| 포맷 | 장점 | 단점 / 주의점 | 적합한 상황 |
|---|---|---|---|
| `pickle` | Python 표준 라이브러리, 추가 의존성 없음 | 대용량 NumPy 배열에 비효율, 임의 코드 실행(RCE) 보안 위험 | 빠른 임시 저장 |
| `joblib` | 대용량 NumPy 배열 고속·압축 저장, scikit-learn 사실상 표준 | Python/scikit-learn 버전에 종속, 신뢰할 수 없는 파일 로드 금지 | 동일 Python 환경 서빙 |
| `skops.io` | 신뢰할 수 있는 타입 목록 검사로 보안성 강화 | 일부 커스텀 클래스는 명시적 허용 필요 | 조직 내 모델 공유·레지스트리 |
| `ONNX` | 언어 독립적(C++, Java, Go, Rust 등), 고속 추론, 버전 안정성 | 일부 커스텀 변환기/복잡한 전처리 변환 제약 | 저지연 API, 다중 언어 서비스 |

> **경고:** `pickle`과 `joblib` 파일은 역직렬화 과정에서 임의의 파이썬 코드를 실행할 수 있다. 외부에서 내려받거나 검증되지 않은 `.pkl`/`.joblib` 파일은 절대 로드하지 말고, 신뢰 가능한 내부 아티팩트 저장소(체크섬 검증 포함)에서 관리하거나 `skops.io` / `ONNX`를 사용하라.

## 17.2 joblib 저장과 버전 메타데이터 관리

프로덕션에서 가장 흔한 장애 중 하나는 학습 환경의 `scikit-learn 1.5.2`와 서빙 환경의 `scikit-learn 1.6.x` 버전 차이로 인해 발생하는 경고 및 예측 불일치다. 모델 파일만 달랑 저장하지 말고, **파이프라인 + 메타데이터(버전, 특성 목록, 임계값, 학습 시각, 검증 점수)** 를 함께 패키징하는 습관을 들여라.

```python
from __future__ import annotations

import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

import joblib
import numpy as np
import sklearn
from sklearn.datasets import load_breast_cancer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

ARTIFACT_DIR = Path("artifacts")
ARTIFACT_DIR.mkdir(exist_ok=True)

data = load_breast_cancer(as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(
    data.data, data.target, test_size=0.2, stratify=data.target, random_state=42
)

pipe = Pipeline(
    [
        ("scaler", StandardScaler()),
        ("clf", LogisticRegression(max_iter=1000, random_state=42)),
    ]
)
pipe.fit(X_train, y_train)

model_path = ARTIFACT_DIR / "model_v1.joblib"
joblib.dump(pipe, model_path, compress=3)

sha256 = hashlib.sha256(model_path.read_bytes()).hexdigest()
metadata = {
    "model_version": "1.0.0",
    "created_at": datetime.now(timezone.utc).isoformat(),
    "sklearn_version": sklearn.__version__,
    "feature_names": list(X_train.columns),
    "n_features": int(X_train.shape[1]),
    "threshold": 0.5,
    "sha256": sha256,
}
(ARTIFACT_DIR / "metadata_v1.json").write_text(
    json.dumps(metadata, indent=2, ensure_ascii=False), encoding="utf-8"
)
print(f"저장 완료: {model_path} (sha256={sha256[:12]}...)")
```

모델을 로드할 때는 `metadata_v1.json`의 `sklearn_version`과 `sha256`을 먼저 검사하고, 불일치 시 경고를 로깅하거나 기동을 중단(fail-fast)하도록 구성한다.

### 안전한 대안: `skops.io`

외부 팀과 모델을 주고받아야 한다면 `skops`를 사용하면 허용되지 않은 타입의 역직렬화를 차단할 수 있다.

```python
import skops.io as sio

sio.dump(pipe, ARTIFACT_DIR / "model_v1.skops")

unknown_types = sio.get_untrusted_types(file=ARTIFACT_DIR / "model_v1.skops")
print("검토가 필요한 타입:", unknown_types)

# 신뢰 가능한 타입만 허용하여 로드
loaded_pipe = sio.load(ARTIFACT_DIR / "model_v1.skops", trusted=unknown_types)
```

## 17.3 ONNX 변환과 onnxruntime 추론 검증

트래픽이 높은 서비스이거나 Python 외의 백엔드(Java/Spring, Go, C# 등)에서 추론해야 할 때는 `skl2onnx`로 파이프라인을 ONNX 그래프로 변환하고 `onnxruntime`으로 실행한다.

```python
import numpy as np
import onnxruntime as ort
from skl2onnx import convert_sklearn
from skl2onnx.common.data_types import FloatTensorType

# 1. 입력 시그니처 정의 (배치 크기는 None으로 가변 처리)
initial_type = [("float_input", FloatTensorType([None, X_train.shape[1]]))]

# 2. zipmap=False: 확률을 dict 리스트가 아닌 표준 NumPy 2D 배열로 반환
onx = convert_sklearn(
    pipe,
    initial_types=initial_type,
    options={id(pipe.named_steps["clf"]): {"zipmap": False}},
    target_opset=17,
)

onnx_path = ARTIFACT_DIR / "model_v1.onnx"
onnx_path.write_bytes(onx.SerializeToString())

# 3. onnxruntime 추론 및 정합성(parity) 검증
session = ort.InferenceSession(str(onnx_path), providers=["CPUExecutionProvider"])
input_name = session.get_inputs()[0].name
X_sample = X_test.to_numpy(dtype=np.float32)

ort_labels, ort_probs = session.run(None, {input_name: X_sample})
sk_labels = pipe.predict(X_test)
sk_probs = pipe.predict_proba(X_test)

max_diff = float(np.max(np.abs(ort_probs - sk_probs)))
print(f"라벨 일치 여부: {np.array_equal(ort_labels, sk_labels)}")
print(f"확률 최대 오차: {max_diff:.2e}")
```

출력 예시:

```text
라벨 일치 여부: True
확률 최대 오차: 2.38e-07
```

> **팁:** `skl2onnx`로 변환한 뒤에는 반드시 `float32` 정밀도 차이 때문에 발생하는 최대 오차(`max_diff`)를 측정하라. 일반적으로 `1e-5` 미만이면 정상이며, 임계값 경계 샘플이 있는지 별도로 테스트해야 한다.

### ONNX 변환 시 자주 만나는 제약과 대안

- **커스텀 Python Transformer**: `skl2onnx`는 임의의 Python 코드를 해석할 수 없다. 커스텀 변환기가 있다면 ONNX 연산자(`onnxconverter_common`)로 별도 컨버터를 등록하거나, 전처리는 표준 API 레이어에서 수행하고 모델 코어만 ONNX로 변환하라.
- **DataFrame 입력**: ONNX는 텐서 기반이므로 컬럼 순서가 매우 중요하다. `metadata.json`에 저장된 `feature_names` 순서를 기준으로 배열을 생성해야 한다.
- **XGBoost / LightGBM**: `onnxmltools`를 `skl2onnx`와 함께 사용해 컨버터를 연동할 수 있다.

## 17.4 FastAPI로 프로덕션 추론 API 구축

실무 API 서버는 단순히 `predict()`를 감싸는 수준을 넘어 다음 요소를 갖춰야 한다.

1. **Lifespan 기반 모델 로딩**: 요청마다 디스크에서 모델을 읽지 않고 서버 기동 시 메모리에 1회 로드한다.
2. **Pydantic 입력 검증**: 타입, 범위, 누락 필드를 API 진입점에서 즉시 차단한다.
3. **배치 추론 지원**: 대량 요청 시 단일 루프 대신 벡터화된 추론을 수행한다.
4. **헬스체크와 버전 노출**: 쿠버네티스 `readinessProbe`와 롤아웃 추적을 위한 `/health` 엔드포인트를 제공한다.

```python
from __future__ import annotations

import json
import time
from contextlib import asynccontextmanager
from pathlib import Path

import numpy as np
import onnxruntime as ort
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

ARTIFACT_DIR = Path("artifacts")
state: dict = {}


@asynccontextmanager
async def lifespan(app: FastAPI):
    metadata = json.loads((ARTIFACT_DIR / "metadata_v1.json").read_text(encoding="utf-8"))
    session = ort.InferenceSession(
        str(ARTIFACT_DIR / "model_v1.onnx"),
        providers=["CPUExecutionProvider"],
    )
    state["metadata"] = metadata
    state["session"] = session
    state["input_name"] = session.get_inputs()[0].name
    yield
    state.clear()


app = FastAPI(title="Scikit-Learn ONNX Serving API", version="1.0.0", lifespan=lifespan)


class PredictRequest(BaseModel):
    features: list[float] = Field(..., description="학습 시와 동일한 순서의 수치 특성 벡터")


class BatchPredictRequest(BaseModel):
    records: list[list[float]] = Field(..., min_length=1, max_length=1000)


class PredictResponse(BaseModel):
    prediction: int
    probability: float
    model_version: str
    latency_ms: float


@app.get("/health")
def health():
    return {
        "status": "ok",
        "model_version": state["metadata"]["model_version"],
        "sklearn_version": state["metadata"]["sklearn_version"],
    }


@app.post("/predict", response_model=PredictResponse)
def predict(req: PredictRequest):
    expected = state["metadata"]["n_features"]
    if len(req.features) != expected:
        raise HTTPException(
            status_code=422,
            detail=f"입력 특성 수 불일치: expected={expected}, got={len(req.features)}",
        )

    start = time.perf_counter()
    x = np.asarray([req.features], dtype=np.float32)
    _, probs = state["session"].run(None, {state["input_name"]: x})
    prob_pos = float(probs[0, 1])
    threshold = state["metadata"]["threshold"]
    pred = int(prob_pos >= threshold)
    latency_ms = (time.perf_counter() - start) * 1000

    return PredictResponse(
        prediction=pred,
        probability=round(prob_pos, 6),
        model_version=state["metadata"]["model_version"],
        latency_ms=round(latency_ms, 3),
    )


@app.post("/predict/batch")
def predict_batch(req: BatchPredictRequest):
    expected = state["metadata"]["n_features"]
    if any(len(row) != expected for row in req.records):
        raise HTTPException(status_code=422, detail=f"모든 레코드의 길이는 {expected}여야 합니다.")

    x = np.asarray(req.records, dtype=np.float32)
    _, probs = state["session"].run(None, {state["input_name"]: x})
    threshold = state["metadata"]["threshold"]
    prob_pos = probs[:, 1]
    preds = (prob_pos >= threshold).astype(int)

    return {
        "model_version": state["metadata"]["model_version"],
        "count": len(preds),
        "predictions": preds.tolist(),
        "probabilities": np.round(prob_pos, 6).tolist(),
    }
```

서버 실행 명령어:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --workers 2
```

## 17.5 배포 후 체크리스트: 재현성과 모니터링

| 점검 영역 | 구체적 실천 항목 |
|---|---|
| **환경 고정** | `pyproject.toml` + `uv.lock` 또는 `requirements.txt`에 정확한 패키지 버전 고정 |
| **패리티 테스트** | CI에서 `joblib` 결과와 `ONNX` 결과의 오차가 허용 범위(`1e-5`) 이내인지 검증 |
| **추론 지연(Latency)** | 단일 vs 배치 p50 / p95 / p99 지연 시간 측정 (`OMP_NUM_THREADS=1` 튜닝 고려) |
| **입력 드리프트** | 서빙 중 입력 특성의 결측률, 평균/분산, 예측 확률 분포 변화를 주기적으로 로깅 |
| **롤백 전략** | `model_version` 메타데이터를 응답에 포함하고, 문제 발생 시 이전 버전 아티팩트로 즉시 전환 |

> **팁:** Docker 멀티 워커(`uvicorn --workers N`) 환경에서 scikit-learn이나 ONNX Runtime을 띄울 때는 스레드 과경쟁(oversubscription)을 막기 위해 `OMP_NUM_THREADS=1`, `OPENBLAS_NUM_THREADS=1`을 설정하는 경우가 많다. 실제 부하 테스트로 최적 워커 수와 스레드 수 조합을 찾아라.

## 요약

- `joblib`은 동일 Python 환경의 사실상 표준이며, 보안이 중요할 때는 `skops.io`, 언어 독립적 저지연 서빙이 필요할 때는 `ONNX`를 선택한다.
- 모델 파일 저장 시 반드시 버전, 특성 순서, 임계값, SHA-256 체크섬을 담은 `metadata.json`을 함께 관리한다.
- `skl2onnx` 변환 시 `zipmap=False`로 표준 NumPy 확률 배열을 출력하게 하고, 반드시 원본 모델과 확률 최대 오차(parity)를 검증한다.
- FastAPI `lifespan` 로딩, Pydantic 스키마 검증, 배치 엔드포인트, `/health` 체크를 조합해 프로덕션 수준의 추론 API를 완성할 수 있다.

## 연습문제

1. **joblib vs ONNX 벤치마크**: `RandomForestClassifier(n_estimators=200)` 파이프라인을 학습한 뒤, 1건 / 100건 / 10,000건 배치에 대해 `joblib` 추론과 `onnxruntime` 추론의 평균 지연 시간을 비교해 보자.
2. **체크섬 검증 추가**: 17.4절의 `lifespan` 함수에 `metadata_v1.json`의 `sha256` 값과 실제 `model_v1.onnx` 파일의 해시를 비교하여 불일치 시 서버 기동을 중단하는 로직을 추가하라.
3. **이름 기반 입력 스키마**: 리스트(`list[float]`) 대신 딕셔너리(`dict[str, float]`)로 특성을 입력받고, `metadata["feature_names"]` 순서로 자동 정렬하여 추론하는 엔드포인트를 구현하라.
4. **skops 보안 실험**: 임의의 커스텀 클래스를 포함한 파이프라인을 `skops.io`로 저장하고, `get_untrusted_types()`가 어떤 타입을 경고하는지 확인해 보자.

---

[◀ 이전: 16장. 커스텀 Estimator와 Transformer 작성](ch16-커스텀Estimator와Transformer작성.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 고객 이탈 예측 엔드투엔드 프로젝트 ▶](ch18-실전고객이탈예측엔드투엔드프로젝트.md)
