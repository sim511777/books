# 17장. ONNX, TorchExport와 추론 최적화

[◀ 이전: 16장. 실험 추적, TensorBoard와 디버깅](ch16-실험추적_TensorBoard와디버깅.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 멀티모달 분류 엔드투엔드 프로젝트 ▶](ch18-실전멀티모달분류엔드투엔드프로젝트.md)

---

학습이 끝난 `.pt` 체크포인트는 연구실 노트북에서는 잘 동작하지만, 실제 서비스 환경에서는 요구 조건이 완전히 다릅니다. **낮은 지연 시간(Latency)**, **높은 처리량(Throughput)**, **적은 메모리 점유**, 그리고 **Python 런타임에 의존하지 않는 이식성**이 필요합니다.

이 장에서는 PyTorch 2.x의 표준 그래프 캡처 도구인 **`torch.export`**, 범용 교환 포맷 **ONNX와 ONNX Runtime**, 그리고 모델 크기와 지연 시간을 극적으로 줄이는 **양자화(Quantization)**와 **추론 최적화 전략**을 단계별로 실습합니다.

---

## 17.1 추론 배포 경로 한눈에 보기

모델을 서비스에 올리는 대표 경로는 타깃 하드웨어와 운영 환경에 따라 달라집니다.

```mermaid
flowchart TD
    A["학습된 PyTorch 모델<br/>(model.eval())"] --> B{"배포 환경"}
    B -->|"PyTorch 기반 서버 /<br/>커스텀 백엔드"| C["torch.export<br/>(ExportedProgram .pt2)"]
    B -->|"다중 언어 / CPU /<br/>TensorRT / 엣지"| D["ONNX Export<br/>(.onnx)"]
    C --> E["AOTInductor /<br/>ExecuTorch (모바일·임베디드)"]
    D --> F["ONNX Runtime<br/>(CPU / CUDA / TensorRT EP)"]
    F --> G["동적·정적 양자화<br/>(INT8 / FP16)"]
```

| 방식 | 장점 | 주의점 | 추천 환경 |
| :--- | :--- | :--- | :--- |
| **PyTorch Eager + `inference_mode`** | 구현 가장 간단, 모든 Python 문법 지원 | 런타임 오버헤드 및 Python 의존 | 프로토타입, 배치 추론 |
| **`torch.export` (.pt2)** | 엄격한 그래프 검증, 동적 shape 명시, ExecuTorch 연계 | 그래프 브레이크·임의 Python 분기 비허용 | PyTorch 네이티브 고성능 배포 |
| **ONNX + ONNX Runtime** | C++/C#/JS/모바일 등 다중 언어 지원, 강력한 그래프 퓨전 | 일부 최신 커스텀 연산 미지원 가능 | 범용 프로덕션 API, CPU/엣지 서버 |

---

## 17.2 추론 전 필수 체크리스트

내보내기(Export)나 벤치마크 전에 반드시 지켜야 할 기본 규칙입니다.

1. **`model.eval()` 호출**: Dropout 비활성화, BatchNorm의 running mean/var 고정.
2. **`torch.inference_mode()` 사용**: `no_grad()`보다 더 공격적으로 버전 카운터 추적까지 생략하여 약간의 CPU 오버헤드를 줄입니다.
3. **워밍업(Warmup) 후 측정**: 첫 5~10회 실행은 CUDA 커널 컴파일과 메모리 캐싱이 포함되므로 벤치마크에서 제외합니다.
4. **GPU 시간 측정 시 동기화**: CUDA 연산은 비동기이므로 `torch.cuda.synchronize()` 없이 `time.perf_counter()`만 쓰면 실제보다 터무니없이 짧은 시간이 나옵니다.

---

## 17.3 `torch.export`로 안전한 정적/동적 그래프 캡처

PyTorch 2.x에서 레거시 TorchScript(`torch.jit.trace`/`script`)를 대체하는 공식 경로가 **`torch.export.export`**입니다. 동적 배치 크기 같은 제약 조건을 `Dim`으로 명확하게 선언하므로 배포 후 예상치 못한 shape 오류가 크게 줄어듭니다.

```python
# export_pt2_demo.py
from __future__ import annotations

import torch
import torch.nn as nn
from torch.export import Dim, export


class ImageHead(nn.Module):
    def __init__(self, in_dim: int = 128, num_classes: int = 10) -> None:
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_dim, 64),
            nn.LayerNorm(64),
            nn.GELU(),
            nn.Linear(64, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)


def main() -> None:
    model = ImageHead().eval()
    example_input = (torch.randn(2, 128),)

    # 배치 차원(0)만 1~64 범위에서 가변 허용
    batch = Dim("batch", min=1, max=64)
    dynamic_shapes = {"x": {0: batch}}

    exported = export(model, example_input, dynamic_shapes=dynamic_shapes)
    print(exported.graph_module.code)

    # 파일로 저장 및 로드
    save_path = "image_head.pt2"
    torch.export.save(exported, save_path)
    loaded = torch.export.load(save_path)

    # 다른 배치 크기로 수치 일치 검증
    test_x = torch.randn(7, 128)
    with torch.inference_mode():
        ref = model(test_x)
        out = loaded.module()(test_x)
    max_diff = (ref - out).abs().max().item()
    print(f"Saved {save_path} | max_diff={max_diff:.2e}")


if __name__ == "__main__":
    main()
```

예상 출력:

```text
Saved image_head.pt2 | max_diff=0.00e+00
```

> [!WARNING]
> `torch.export`는 데이터 값에 따라 분기하는 Python `if x.sum() > 0:` 같은 코드를 기본적으로 허용하지 않습니다. 이런 경우 `torch.where` 같은 텐서 연산으로 바꾸면 깔끔한 단일 그래프로 캡처됩니다.

---

## 17.4 ONNX 내보내기와 ONNX Runtime 추론 검증

ONNX는 프레임워크 독립적인 연산 그래프 포맷입니다. 먼저 필요한 패키지를 설치합니다.

```bash
pip install onnx onnxruntime
# GPU 추론 시: pip install onnxruntime-gpu
```

### ONNX 내보내기 및 수치 정합성 확인

PyTorch 2.4+에서는 기존 `torch.onnx.export`와 함께 `dynamo=True`(또는 최신 `torch.onnx.export(..., dynamo=True)`) 기반 내보내기도 점차 표준화되고 있습니다. 아래 예제는 실무 호환성이 가장 높은 `opset_version=17` 기준으로 동적 배치 축을 지정하고, `onnx.checker`와 `onnxruntime`으로 결과를 교차 검증합니다.

```python
# onnx_export_verify.py
from __future__ import annotations

import numpy as np
import onnx
import onnxruntime as ort
import torch
import torch.nn as nn


class TextClassifier(nn.Module):
    def __init__(self, vocab_size: int = 1000, embed_dim: int = 64, num_classes: int = 3) -> None:
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.fc = nn.Linear(embed_dim, num_classes)

    def forward(self, input_ids: torch.Tensor) -> torch.Tensor:
        emb = self.embedding(input_ids)       # [B, L, D]
        pooled = emb.mean(dim=1)              # [B, D]
        return self.fc(pooled)                # [B, C]


def export_and_verify() -> None:
    torch.manual_seed(0)
    model = TextClassifier().eval()
    dummy_ids = torch.randint(0, 1000, (2, 16), dtype=torch.long)
    onnx_path = "text_classifier.onnx"

    torch.onnx.export(
        model,
        (dummy_ids,),
        onnx_path,
        input_names=["input_ids"],
        output_names=["logits"],
        dynamic_axes={
            "input_ids": {0: "batch_size", 1: "seq_len"},
            "logits": {0: "batch_size"},
        },
        opset_version=17,
        do_constant_folding=True,
    )

    # 1. 그래프 구조 유효성 검사
    onnx_model = onnx.load(onnx_path)
    onnx.checker.check_model(onnx_model)

    # 2. ONNX Runtime 세션 생성 (그래프 최적화 최대화)
    sess_opts = ort.SessionOptions()
    sess_opts.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL
    session = ort.InferenceSession(
        onnx_path,
        sess_options=sess_opts,
        providers=["CUDAExecutionProvider", "CPUExecutionProvider"],
    )

    # 3. 다른 배치·길이로 수치 정합성 검증
    test_ids = torch.randint(0, 1000, (5, 24), dtype=torch.long)
    with torch.inference_mode():
        pt_out = model(test_ids).numpy()

    ort_out = session.run(["logits"], {"input_ids": test_ids.numpy()})[0]
    max_diff = float(np.max(np.abs(pt_out - ort_out)))
    print(f"ONNX providers: {session.get_providers()}")
    print(f"Output shape: {ort_out.shape} | max_diff: {max_diff:.2e}")
    assert np.allclose(pt_out, ort_out, atol=1e-5), "수치 불일치 발생!"


if __name__ == "__main__":
    export_and_verify()
```

예상 출력:

```text
ONNX providers: ['CPUExecutionProvider']
Output shape: (5, 3) | max_diff: 2.38e-07
```

---

## 17.5 양자화(Quantization)로 모델 경량화 및 가속

FP32 가중치(4바이트)를 FP16(2바이트)이나 INT8(1바이트)로 줄이면 모델 파일 크기와 메모리 대역폭 병목이 크게 완화됩니다.

| 양자화 방식 | 적용 시점 | 대표 대상 모델 | 정확도 손실 위험 |
| :--- | :--- | :--- | :--- |
| **FP16 / BF16 캐스팅** | 추론 시 바로 변환 | GPU 추론 대부분의 모델 | 매우 낮음 |
| **동적 양자화 (Dynamic INT8)** | 학습 후 보정 데이터 없이 변환 | Linear 비중이 큰 NLP/Transformer | 낮음~중간 |
| **정적 양자화 (Static INT8 / PTQ)** | 대표 보정 데이터(Calibration) 필요 | CNN, 엣지 디바이스 배포 | 중간 (보정 데이터 중요) |
| **QAT (Quantization-Aware Training)** | 학습 단계에서 양자화 오차 시뮬레이션 | 극한의 경량화/모바일 배포 | 가장 낮음 |

### ONNX Runtime 동적 INT8 양자화 예제

CPU 서버에서 `Linear`/`MatMul` 연산이 지배적인 모델은 ONNX Runtime의 동적 양자화만으로도 모델 크기를 절반~1/4 수준으로 줄일 수 있습니다.

```python
from pathlib import Path
from onnxruntime.quantization import QuantType, quantize_dynamic

src = Path("text_classifier.onnx")
dst = Path("text_classifier_int8.onnx")

quantize_dynamic(
    model_input=str(src),
    model_output=str(dst),
    weight_type=QuantType.QInt8,
)

print(f"FP32 size: {src.stat().st_size / 1024:.1f} KB")
print(f"INT8 size: {dst.stat().st_size / 1024:.1f} KB")
```

> [!TIP]
> 양자화 후에는 **속도만 측정하지 말고 반드시 검증 셋의 정확도/F1 변화도 함께 측정**하세요. 특히 회귀 모델의 출력층이나 민감한 Attention/LayerNorm 계층은 FP32/FP16으로 남기는 혼합 전략(Selective Quantization)이 안전합니다.

---

## 17.6 실전 추론 지연 시간 벤치마크 함수

정확한 성능 비교를 위해 워밍업, 동기화, 중앙값(p50)·꼬리 지연 시간(p95)을 모두 출력하는 벤치마크 유틸리티를 갖추면 좋습니다.

```python
import time
import numpy as np


def benchmark_fn(fn, warmup: int = 10, runs: int = 100, sync_cuda=None) -> dict[str, float]:
    for _ in range(warmup):
        fn()
    if sync_cuda is not None:
        sync_cuda()

    latencies_ms: list[float] = []
    for _ in range(runs):
        t0 = time.perf_counter()
        fn()
        if sync_cuda is not None:
            sync_cuda()
        latencies_ms.append((time.perf_counter() - t0) * 1000.0)

    arr = np.array(latencies_ms)
    return {
        "mean_ms": float(arr.mean()),
        "p50_ms": float(np.percentile(arr, 50)),
        "p95_ms": float(np.percentile(arr, 95)),
    }
```

### 추론 최적화 체크리스트

- **연산자 퓨전(Fusion)**: `ORT_ENABLE_ALL`, `torch.compile(mode="reduce-overhead")`, TensorRT Execution Provider 활용.
- **동적 배칭(Dynamic Batching)**: 단건 요청을 5~20ms 윈도우로 모아 배치 추론하면 GPU 처리량이 수 배 향상됩니다.
- **불필요한 후처리 이동**: `softmax`나 `topk`가 작은 경우 괜찮지만, 대량 텍스트 토크나이징이나 이미지 리사이징은 C++/전용 전처리 워커로 분리해 병목을 제거합니다.
- **메모리 고정**: 고정 shape 추론이 가능하다면 정적 그래프와 메모리 풀링 효과가 극대화됩니다.

---

## 요약

1. 추론 배포 전에는 `model.eval()`과 `torch.inference_mode()`를 적용하고, CUDA 동기화와 워밍업을 포함한 지연 시간 측정을 수행해야 합니다.
2. `torch.export`는 PyTorch 2.x의 공식 그래프 캡처 경로로, `Dim`을 통해 동적 차원 제약을 명시적으로 검증할 수 있습니다.
3. ONNX와 ONNX Runtime은 플랫폼·언어 독립적 배포와 그래프 퓨전을 제공하며, 변환 후 반드시 `onnx.checker`와 수치 정합성(`np.allclose`) 검증을 거쳐야 합니다.
4. 양자화(FP16/INT8)는 모델 크기와 지연 시간을 줄이지만 정확도 하락 위험이 있으므로, 검증 셋 성능과 지연 시간(p50/p95)을 함께 비교해 결정합니다.

---

## 연습문제

1. **동적 축 검증**: 본문의 `onnx_export_verify.py`에서 `dynamic_axes`를 제거한 뒤 다른 배치 크기로 `session.run()`을 호출해 어떤 오류가 발생하는지 확인하고, 왜 동적 축 설정이 필수인지 정리하세요.
2. **PyTorch vs ONNX 지연 시간 비교**: `benchmark_fn()`을 사용해 `TextClassifier`의 PyTorch Eager(`inference_mode`), ONNX Runtime FP32, ONNX Runtime INT8 모델의 `p50_ms`와 `p95_ms`를 배치 크기 `1`, `16`, `64`에서 각각 측정해 표로 정리하세요.
3. **`torch.export` 제약 체험**: `forward()` 내부에 데이터 의존적 `if x.mean() > 0:` 분기를 넣어 `torch.export.export()`가 실패하는 메시지를 확인하고, 이를 `torch.where()`로 수정해 성공적으로 `.pt2` 파일을 저장해 보세요.
4. **ONNX 연산 그래프 확인**: `onnx.load("text_classifier.onnx")`의 `graph.node` 목록을 순회하며 생성된 ONNX 연산자 이름(`op_type`)을 출력하고, PyTorch의 `mean(dim=1)`이 어떤 연산자로 매핑되었는지 확인하세요.

---

[◀ 이전: 16장. 실험 추적, TensorBoard와 디버깅](ch16-실험추적_TensorBoard와디버깅.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 멀티모달 분류 엔드투엔드 프로젝트 ▶](ch18-실전멀티모달분류엔드투엔드프로젝트.md)
