# 2장. 텐서 연산과 GPU 가속 기초

[◀ 이전: 1장 딥러닝 생태계와 PyTorch 개요](ch01-딥러닝생태계와PyTorch개요.md) | [📖 목차](00-목차.md) | [다음: 3장 자동 미분(Autograd)과 연산 그래프 ▶](ch03-자동미분_Autograd와연산그래프.md)

---

## 학습 목표

이 장을 마치고 나면 다음을 수행할 수 있습니다.

- `torch.Tensor`의 핵심 속성(`shape`, `dtype`, `device`, `stride`, `requires_grad`)을 자유롭게 제어할 수 있다.
- 메모리 연속성(`contiguous`), `view()`와 `reshape()`의 차이, 브로드캐스팅 규칙을 이해해 형태(shape) 버그와 불필요한 복사를 예방할 수 있다.
- 행렬 곱(`@`, `bmm`, `einsum`), 축소 연산, 인덱싱/마스킹을 활용해 신경망 핵심 연산을 벡터화할 수 있다.
- 비동기 GPU 실행 특성을 고려해 CUDA/MPS/CPU 환경에서 정확한 연산 속도 벤치마크를 측정할 수 있다.

---

## 2.1 텐서란 무엇인가?

**텐서(Tensor)**는 PyTorch의 모든 데이터와 모델 파라미터를 표현하는 다차원 배열입니다. NumPy의 `ndarray`와 유사하지만, 크게 두 가지 핵심 능력이 추가되어 있습니다.

1. **가속기 지원**: 동일한 API로 CPU뿐 아니라 NVIDIA GPU(CUDA), Apple Silicon(MPS) 메모리 위에서 병렬 연산을 수행합니다.
2. **자동 미분 추적**: `requires_grad=True`가 설정된 텐서는 모든 연산 기록을 남겨 역전파 기울기를 자동으로 계산합니다.

### 텐서 생성과 기본 속성 확인

```python
# ch02_tensor_basics.py
import torch

# 1) 파이썬 리스트에서 직접 생성 (기본 정수/실수 타입 추론)
a = torch.tensor([[1, 2, 3], [4, 5, 6]], dtype=torch.float32)

# 2) 초기화 팩토리 함수
zeros = torch.zeros(2, 3)
ones = torch.ones_like(a)
rand_u = torch.rand(2, 3)         # [0, 1) 균등 분포
rand_n = torch.randn(2, 3)        # 표준정규 분포 N(0, 1)
seq = torch.arange(0, 10, step=2) # [0, 2, 4, 6, 8]
lin = torch.linspace(0.0, 1.0, 5) # [0.0, 0.25, 0.5, 0.75, 1.0]

print(f"shape   : {a.shape}")
print(f"ndim    : {a.ndim}")
print(f"numel   : {a.numel()}")
print(f"dtype   : {a.dtype}")
print(f"device  : {a.device}")
print(f"layout  : {a.layout}")
print(f"grad?   : {a.requires_grad}")
```

출력 예시:

```text
shape   : torch.Size([2, 3])
ndim    : 2
numel   : 6
dtype   : torch.float32
device  : cpu
layout  : torch.strided
grad?   : False
```

### 실무에서 자주 쓰는 자료형(`dtype`)

| dtype | 비트 수 | 주 용도 | 특징 및 주의사항 |
| :--- | :--- | :--- | :--- |
| `torch.float32` (`fp32`) | 32 | 기본 학습·가중치 저장 | 가장 안정적인 표준 정밀도 |
| `torch.float16` (`fp16`) | 16 | GPU 혼합 정밀도 학습·추론 | 동적 범위가 좁아 overflow/underflow 가능 (`GradScaler` 필요) |
| `torch.bfloat16` (`bf16`) | 16 | 최신 GPU/TPU LLM 학습 | FP32와 동일한 지수부 범위로 매우 안정적 |
| `torch.int64` (`long`) | 64 | 분류 라벨, 토큰 ID, 인덱스 | `CrossEntropyLoss`, `Embedding` 입력의 기본 요구 타입 |
| `torch.bool` | 8 | 어텐션 마스크, 조건부 필터링 | 메모리 절약 및 논리 연산(`&`, `|`, `~`) |

> [!TIP]
> PyTorch에서 **기존 텐서와 같은 `dtype`/`device`로 새 텐서를 만들 때**는 `torch.zeros(x.shape)` 대신 `torch.zeros_like(x)` 또는 `x.new_zeros(size)`를 사용하세요. GPU 텐서에서 `torch.zeros(...)`만 호출하면 실수로 CPU 텐서가 만들어져 장치 불일치 에러가 발생합니다.

---

## 2.2 내부 메모리 구조: Storage, Stride, Contiguous

텐서의 성능을 제대로 다루려면 **메타데이터(view)**와 **실제 1차원 메모리 버퍼(`UntypedStorage`)**의 분리를 이해해야 합니다.

```text
논리적 텐서 (shape = (2, 3))          실제 연속 메모리 (1D Storage)
┌────┬────┬────┐                      ┌───┬───┬───┬───┬───┬───┐
│ 10 │ 20 │ 30 │   stride = (3, 1)    │10 │20 │30 │40 │50 │60 │
├────┼────┼────┤  ─────────────────►  └───┴───┴───┴───┴───┴───┘
│ 40 │ 50 │ 60 │                      인덱스 [i, j] → offset + i*3 + j*1
└────┴────┴────┘

전치된 텐서 t = x.T (shape = (3, 2))
┌────┬────┐                           메모리 복사는 일어나지 않음!
│ 10 │ 40 │   stride = (1, 3)         같은 Storage를 공유하되
├────┼────┤  ─────────────────►       stride만 (3, 1) → (1, 3)으로 변경
│ 20 │ 50 │                           is_contiguous() == False
├────┼────┤
│ 30 │ 60 │
└────┴────┘
```

이 구조를 코드로 직접 확인해 봅시다.

```python
# ch02_stride_contiguous.py
import torch

x = torch.arange(1, 7).reshape(2, 3)
t = x.T  # transpose(0, 1)

print("x stride:", x.stride(), "contiguous:", x.is_contiguous())
print("t stride:", t.stride(), "contiguous:", t.is_contiguous())
print("같은 메모리 버퍼 공유?", x.data_ptr() == t.data_ptr())

# view()는 연속 메모리(contiguous)일 때만 동작
try:
    t.view(6)
except RuntimeError as err:
    print("view() 에러:", err)

# 해결 방법 1: contiguous() 호출 후 view()
t_flat_view = t.contiguous().view(6)
# 해결 방법 2: reshape()는 가능하면 view, 불가능하면 자동으로 복사 수행
t_flat_reshape = t.reshape(6)

print("t_flat_view   :", t_flat_view)
print("t_flat_reshape:", t_flat_reshape)
```

출력 예시:

```text
x stride: (3, 1) contiguous: True
t stride: (1, 3) contiguous: False
같은 메모리 버퍼 공유? True
view() 에러: view size is not compatible with input tensor's size and stride (at least one dimension spans across two contiguous subspaces). Use .reshape(...) instead.
t_flat_view   : tensor([1, 4, 2, 5, 3, 6])
t_flat_reshape: tensor([1, 4, 2, 5, 3, 6])
```

- **`view()`**: 절대 메모리를 복사하지 않습니다. 비연속 텐서에는 실패하므로 "여기서는 반드시 zero-copy여야 한다"는 의도를 드러낼 때 유용합니다.
- **`reshape()`**: 연속이면 view를 반환하고, 비연속이면 내부적으로 복사합니다. 일반적인 코드에서는 안전하고 간결합니다.
- **`transpose()` / `permute()`**: 메타데이터만 바꾸므로 매우 빠르지만, 뒤이어 `view()`나 일부 커널을 호출하면 `.contiguous()`가 필요할 수 있습니다.

---

## 2.3 인덱싱, 슬라이싱, 마스킹과 차원 조작

딥러닝 코드에서 버그가 가장 많이 발생하는 영역은 텐서 차원(shape) 조작입니다.

```python
# ch02_shape_ops.py
import torch

x = torch.arange(24, dtype=torch.float32).reshape(2, 3, 4)  # (B=2, T=3, D=4)

# 차원 추가 / 제거
unsqueezed = x.unsqueeze(1)   # (2, 1, 3, 4)
squeezed = unsqueezed.squeeze(1)  # (2, 3, 4)

# 축 순서 변경 (예: (B, T, D) -> (B, D, T) Conv1d 입력용)
permuted = x.permute(0, 2, 1)  # (2, 4, 3)

# 병합과 쌓기
a = torch.ones(2, 3)
b = torch.zeros(2, 3)
cat_dim0 = torch.cat([a, b], dim=0)     # (4, 3) - 기존 축을 따라 이어 붙임
cat_dim1 = torch.cat([a, b], dim=1)     # (2, 6)
stacked = torch.stack([a, b], dim=0)    # (2, 2, 3) - 새 축을 생성해 쌓음

# 조건부 마스킹 & where (어텐션 마스크, 손실 마스킹에 필수)
scores = torch.tensor([[1.0, 2.0, -1.0], [0.5, -3.0, 4.0]])
mask = scores > 0
masked = scores.masked_fill(~mask, float("-inf"))
selected = torch.where(mask, scores, torch.zeros_like(scores))

print("permuted shape:", permuted.shape)
print("cat_dim0 shape:", cat_dim0.shape, "| stacked shape:", stacked.shape)
print("masked:\n", masked)
print("selected:\n", selected)
```

> [!IMPORTANT]
> **`squeeze()` 인자 없는 호출 주의**: 배치 크기가 우연히 `1`인 데이터(예: 검증 마지막 배치 또는 단일 추론)에서 `tensor.squeeze()`를 인자 없이 호출하면 **배치 축까지 사라져** 이후 계층에서 shape 에러가 발생합니다. 항상 `squeeze(dim=1)`처럼 제거할 축을 명시하세요.

---

## 2.4 브로드캐스팅(Broadcasting) 규칙

브로드캐스팅은 서로 다른 shape의 텐서를 복사 없이 산술 연산할 수 있게 해주는 핵심 규칙입니다. PyTorch는 **마지막 차원(오른쪽)부터 왼쪽으로** 비교하며, 모든 차원이 다음 둘 중 하나를 만족하면 호환됩니다.

1. 두 차원의 크기가 **같다**.
2. 둘 중 하나의 차원 크기가 **`1`**이다(또는 해당 차원이 존재하지 않는다).

| 텐서 A shape | 텐서 B shape | 결과 shape | 설명 |
| :--- | :--- | :--- | :--- |
| `(32, 128)` | `(128,)` | `(32, 128)` | 배치 전체에 편향(bias) 더하기 |
| `(32, 10, 64)` | `(32, 1, 64)` | `(32, 10, 64)` | 시퀀스 축으로 특성 브로드캐스트 |
| `(32, 1)` | `(1, 10)` | `(32, 10)` | 외적(outer) 형태의 쌍별 연산 |
| `(32, 10)` | `(32,)` | **오류** | 오른쪽 끝 `10 != 32` |

> [!WARNING]
> **침묵하는 브로드캐스팅 버그**: `preds`의 shape가 `(32, 1)`이고 `targets`의 shape가 `(32,)`일 때 `preds - targets`를 계산하면 오류가 나지 않고 **`(32, 32)` 행렬**이 만들어집니다! 손실 함수에 넣기 전 항상 `assert preds.shape == targets.shape` 또는 `view_as()`로 크기를 검증하는 습관을 들이세요.

---

## 2.5 행렬 연산, 축소 연산, `einsum`

신경망 연산의 대부분은 선형대수 연산과 축소(reduction) 연산의 조합입니다.

```python
# ch02_linalg_ops.py
import torch

# 1) 배치 행렬 곱 (B, M, K) @ (B, K, N) -> (B, M, N)
batch_a = torch.randn(8, 4, 16)
batch_b = torch.randn(8, 16, 6)
out_matmul = batch_a @ batch_b
out_bmm = torch.bmm(batch_a, batch_b)
print("matmul == bmm:", torch.allclose(out_matmul, out_bmm))

# 2) einsum: Multi-Head Attention의 QK^T 점수 계산을 선언적으로 표현
B, H, T, D = 4, 8, 12, 16
q = torch.randn(B, H, T, D)
k = torch.randn(B, H, T, D)
attn_scores = torch.einsum("bhtd,bhsd->bhts", q, k) * (D ** -0.5)
print("attn_scores shape:", attn_scores.shape)

# 3) 축소 연산 (keepdim=True로 브로드캐스팅 안정성 유지)
logits = torch.randn(4, 10)
row_max = logits.max(dim=-1, keepdim=True).values
shifted = logits - row_max  # 수치적으로 안정적인 softmax 준비
probs = shifted.exp() / shifted.exp().sum(dim=-1, keepdim=True)
print("확률 합 (모든 행 1.0):", probs.sum(dim=-1))
```

### NumPy와의 상호운용성

CPU 텐서와 NumPy 배열은 `torch.from_numpy()` 및 `.numpy()`로 **메모리를 복사하지 않고(zero-copy)** 공유할 수 있습니다.

```python
import numpy as np
import torch

np_arr = np.array([1.0, 2.0, 3.0], dtype=np.float32)
pt_tensor = torch.from_numpy(np_arr)

pt_tensor[0] = 99.0
print("np_arr도 함께 변경됨:", np_arr)  # [99.  2.  3.]

# GPU 텐서나 requires_grad=True 텐서는 detach().cpu().numpy() 필요
# safe_np = gpu_tensor.detach().cpu().numpy()
```

---

## 2.6 장치 추상화와 GPU 가속 벤치마크

CPU와 GPU는 **비동기(asynchronous)** 방식으로 협업합니다. Python이 `c = a @ b`를 호출하면 GPU에 작업 커널을 **큐에 등록(launch)한 뒤 즉시 다음 줄로 넘어갑니다**. 따라서 CUDA/MPS 동기화 없이 `time.perf_counter()`로 시간을 재면 실제 연산 시간이 아니라 **커널 호출 오버헤드만** 측정하는 실수를 하게 됩니다.

아래 벤치마크 스크립트는 워밍업(warmup)과 장치별 동기화(`torch.cuda.synchronize()`, `torch.mps.synchronize()`)를 포함해 정확한 행렬 곱 성능을 비교합니다.

```python
# ch02_device_benchmark.py
from __future__ import annotations

import time
import torch


def get_device() -> torch.device:
    if torch.cuda.is_available():
        return torch.device("cuda")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
        return torch.device("mps")
    return torch.device("cpu")


def sync_device(device: torch.device) -> None:
    if device.type == "cuda":
        torch.cuda.synchronize()
    elif device.type == "mps":
        torch.mps.synchronize()


def benchmark_matmul(
    device: torch.device,
    size: int = 4096,
    warmup: int = 5,
    iters: int = 20,
) -> float:
    a = torch.randn(size, size, device=device, dtype=torch.float32)
    b = torch.randn(size, size, device=device, dtype=torch.float32)

    # 워밍업: 캐시 할당 및 커널 컴파일/초기화 제외
    for _ in range(warmup):
        _ = a @ b
    sync_device(device)

    start = time.perf_counter()
    for _ in range(iters):
        _ = a @ b
    sync_device(device)
    elapsed_ms = (time.perf_counter() - start) * 1000.0 / iters
    return elapsed_ms


def main() -> None:
    cpu = torch.device("cpu")
    accel = get_device()
    size = 2048 if accel.type == "cpu" else 4096

    cpu_ms = benchmark_matmul(cpu, size=size, warmup=2, iters=5)
    print(f"[CPU]        {size}x{size} matmul 평균: {cpu_ms:8.2f} ms")

    if accel.type != "cpu":
        gpu_ms = benchmark_matmul(accel, size=size, warmup=5, iters=20)
        print(f"[{accel.type.upper():<10}] {size}x{size} matmul 평균: {gpu_ms:8.2f} ms")
        print(f"가속 배율: {cpu_ms / gpu_ms:.1f}x")


if __name__ == "__main__":
    main()
```

CUDA GPU 환경에서의 출력 예시:

```text
[CPU]        4096x4096 matmul 평균:   412.60 ms
[CUDA      ] 4096x4096 matmul 평균:     4.85 ms
가속 배율: 85.1x
```

> [!TIP]
> **CPU↔GPU 데이터 전송 최소화**: 매 스텝마다 `.item()`이나 `.cpu()`를 루프 안에서 호출하면 GPU 파이프라인이 멈추고 PCIe 전송 병목이 발생합니다. 손실값 로깅은 일정 간격(예: 50스텝마다)으로 모아서 처리하고, 텐서 생성도 가능하면 처음부터 목표 장치(`device=device`)에 생성하세요.

---

## 2.7 성능과 안전성을 위한 베스트 프랙티스

- **in-place 연산(`add_`, `mul_`, `relu_`) 남용 금지**: 메모리 절약 효과보다 3장에서 배울 Autograd 그래프 충돌 위험이 더 큽니다. 꼭 필요한 경우가 아니면 새 텐서를 반환하는 일반 연산을 사용하세요.
- **shape 주석 달기**: 복잡한 텐서 파이프라인에서는 `# (B, T, D) -> (B, H, T, D_h)`처럼 각 줄에 기대 차원을 주석으로 남기면 리뷰와 디버깅 속도가 크게 올라갑니다.
- **고정 행렬 연산은 `torch.float32` vs `TF32` 인지**: Ampere 이후 NVIDIA GPU에서는 `torch.set_float32_matmul_precision("high")`를 설정하면 TensorFloat-32(TF32)를 활용해 정밀도 손실을 최소화하면서 FP32 행렬 곱을 가속할 수 있습니다.

---

## 요약

1. 텐서는 `Storage`(1차원 메모리)와 `shape`/`stride`(논리적 뷰)로 분리되어 있어, `transpose()`나 `view()`가 메모리 복사 없이 빠르게 동작합니다.
2. `view()`는 연속 메모리(`contiguous`)를 요구하지만, `reshape()`는 필요시 자동으로 복사합니다.
3. 브로드캐스팅은 오른쪽 축부터 정렬하며, `(B, 1)`과 `(B,)` 연산처럼 의도치 않게 `(B, B)`가 만들어지는 버그를 주의해야 합니다.
4. GPU 연산은 비동기이므로 정확한 시간 측정에는 워밍업과 `torch.cuda.synchronize()` / `torch.mps.synchronize()`가 필수입니다.

---

## 연습문제

1. **Stride 실험**: `torch.arange(24).reshape(2, 3, 4)` 텐서를 만든 뒤 `permute(2, 0, 1)`을 적용해 보세요. 변경 전후의 `shape`, `stride`, `is_contiguous()`를 출력하고 왜 비연속 텐서가 되었는지 설명해 보세요.
2. **안정적인 Softmax 구현**: `torch.nn.functional.softmax`를 사용하지 않고 `max(dim=-1, keepdim=True)`와 `exp`, `sum`만으로 수치 안정적인 softmax 함수를 구현하고, 입력 `torch.tensor([1000.0, 1001.0, 1002.0])`에서 `NaN`이 발생하지 않음을 확인하세요.
3. **브로드캐스팅 거리 행렬**: 두 점 집합 `A (N, D)`와 `B (M, D)` 사이의 유클리드 거리 행렬 `(N, M)`을 Python `for` 루프 없이 브로드캐스팅(또는 `torch.cdist`)만으로 계산해 두 방식의 결과가 `torch.allclose`를 통과하는지 확인하세요.
4. **동기화 없는 측정 비교**: 2.6절 벤치마크에서 `sync_device()`를 제거했을 때 측정 시간이 얼마나 왜곡되는지 CUDA 또는 MPS 환경에서 실험하고 원인을 기록해 보세요.

---

[◀ 이전: 1장 딥러닝 생태계와 PyTorch 개요](ch01-딥러닝생태계와PyTorch개요.md) | [📖 목차](00-목차.md) | [다음: 3장 자동 미분(Autograd)과 연산 그래프 ▶](ch03-자동미분_Autograd와연산그래프.md)
