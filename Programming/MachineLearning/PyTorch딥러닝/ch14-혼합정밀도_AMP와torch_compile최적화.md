# 14장. 혼합 정밀도(AMP)와 torch.compile 최적화

[◀ 이전: 13장. 생성 모델 입문: Autoencoder와 Diffusion](ch13-생성모델입문_Autoencoder와Diffusion.md) | [📖 목차](00-목차.md) | [다음: 15장. 분산 학습(DDP)과 체크포인트 관리 ▶](ch15-분산학습_DDP와체크포인트관리.md)

---

모델이 커지고 데이터가 늘어날수록 **“정확도는 그대로 유지하면서 얼마나 더 빠르게, 더 적은 VRAM으로 학습할 수 있는가”**가 핵심 경쟁력이 된다. PyTorch 2.x는 코드 몇 줄만으로 GPU 성능을 극대화할 수 있는 두 가지 강력한 무기를 기본 제공한다.

1. **자동 혼합 정밀도(AMP: Automatic Mixed Precision)**: 연산별로 FP32와 FP16/BF16을 자동 선택해 Tensor Core 가속과 메모리 절약을 동시에 달성한다.
2. **`torch.compile`**: 파이썬 모델 코드를 분석해 커널을 융합(fusion)하고 최적화된 Triton/C++ 코드를 생성한다.

이 장에서는 PyTorch 2.4+ 최신 API를 기준으로 두 기술의 동작 원리, 안전한 적용 패턴, 벤치마크 방법을 다룬다.

---

## 14.1 부동소수점 포맷 비교: FP32, TF32, FP16, BF16

최신 NVIDIA GPU(Ampere 이상)의 Tensor Core는 낮은 정밀도의 행렬 곱셈에서 FP32 대비 **2~8배 이상 높은 처리량**을 제공한다.

| 포맷 | 비트 수 | 지수부(범위) | 가수부(정밀도) | 특징 및 권장 용도 |
|---|---|---|---|---|
| **FP32** | 32 | 8 bit | 23 bit | 기본 정밀도, 가중치 마스터 사본·손실·정규화에 안전 |
| **TF32** | 19 | 8 bit | 10 bit | Ampere+에서 FP32 matmul을 자동 가속 (동적 범위 동일) |
| **FP16** | 16 | 5 bit | 10 bit | 동적 범위가 좁아 언더플로/오버플로 주의 (`GradScaler` 필수) |
| **BF16** | 16 | 8 bit | 7 bit | **FP32와 동일한 동적 범위**, `GradScaler` 불필요 (현대 표준) |

> **팁 (TF32 한 줄 활성화)**
> Ampere 이상 GPU에서는 학습 스크립트 상단에 다음 한 줄을 넣는 것만으로 FP32 행렬 곱셈이 TF32로 가속된다.
> ```python
> torch.set_float32_matmul_precision("high")
> ```

---

## 14.2 자동 혼합 정밀도(AMP) 실전 패턴

PyTorch 2.4부터는 `torch.cuda.amp.autocast` 대신 장치 일반화 API인 **`torch.amp.autocast("cuda", ...)`**와 **`torch.amp.GradScaler("cuda", ...)`**를 사용하는 것이 표준이다.

### `autocast`의 동작 원리

`autocast` 컨텍스트 안에서는 연산 특성에 따라 정밀도가 자동 전환된다.

- **FP16/BF16으로 강등(속도·메모리 이득)**: `Linear`, `Conv2d`, `bmm`, `matmul`, Attention 등
- **FP32 유지(수치 안정성 중요)**: `CrossEntropyLoss`, `MSELoss`, `Softmax`, `LayerNorm`, `BatchNorm`, `exp`, `log` 등

### FP16 vs BF16 표준 학습 루프

```python
import torch
import torch.nn as nn

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# GPU가 BF16을 지원하면 BF16 우선 사용 (Ampere/RTX 30xx 이상 권장)
use_cuda = device.type == "cuda"
amp_dtype = (
    torch.bfloat16
    if (use_cuda and torch.cuda.is_bf16_supported())
    else torch.float16
)
# GradScaler는 FP16일 때만 활성화 (BF16은 FP32와 동적 범위가 같아 불필요)
scaler = torch.amp.GradScaler("cuda", enabled=(use_cuda and amp_dtype == torch.float16))


def train_one_epoch(
    model: nn.Module,
    loader: torch.utils.data.DataLoader,
    optimizer: torch.optim.Optimizer,
    criterion: nn.Module,
) -> float:
    model.train()
    total_loss = 0.0

    for inputs, targets in loader:
        inputs = inputs.to(device, non_blocking=True)
        targets = targets.to(device, non_blocking=True)

        optimizer.zero_grad(set_to_none=True)

        with torch.amp.autocast(device_type=device.type, dtype=amp_dtype, enabled=use_cuda):
            outputs = model(inputs)
            loss = criterion(outputs, targets)

        scaler.scale(loss).backward()

        # 기울기 클리핑을 할 때는 반드시 unscale_ 먼저 호출!
        scaler.unscale_(optimizer)
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

        scaler.step(optimizer)
        scaler.update()

        total_loss += loss.item()

    return total_loss / len(loader)
```

> **주의 (`scaler.unscale_` 순서)**
> `GradScaler`는 FP16 언더플로를 막기 위해 손실에 큰 스케일 팩터(예: 65,536)를 곱해 역전파한다. `scaler.unscale_(optimizer)`를 호출하기 전에 `clip_grad_norm_`을 실행하면 **스케일된 거대한 기울기**를 기준으로 클리핑되어 학습이 심각하게 왜곡된다.

### 왜 `loss.backward()`는 `autocast` 바깥에 두는가?

순전파를 `autocast` 내부에서 실행하면 역전파 시 PyTorch가 각 연산의 Forward 정밀도에 맞춰 자동으로 Backward 정밀도를 결정한다. 공식 권장 패턴대로 순전파와 손실 계산만 `autocast` 블록에 넣고 `backward()`는 블록 밖에서 호출하자.

---

## 14.3 `torch.compile` 내부 구조와 사용법

Eager 모드(기본 실행)는 파이썬 인터프리터가 연산을 하나씩 GPU 커널로 실행하므로, **커널 런치 오버헤드**와 **중간 텐서의 HBM(VRAM) 읽기/쓰기 비용**이 크다. `torch.compile`은 이 문제를 컴파일 타임 최적화로 해결한다.

```mermaid
flowchart LR
    A["PyTorch 모델 (Python)"] --> B["TorchDynamo\n(바이트코드 → FX 그래프)"]
    B --> C["AOTAutograd\n(Forward + Backward 그래프)"]
    C --> D["TorchInductor\n(커널 퓨전 → Triton/C++)"]
    D --> E["최적화된 실행 코드"]
```

- **TorchDynamo**: 파이썬 바이트코드 수준에서 텐서 연산을 안전하게 추출해 FX 그래프로 변환한다. 컴파일할 수 없는 파이썬 코드는 **Graph Break**로 분리해 Eager로 실행한다.
- **AOTAutograd**: 순전파와 역전파 그래프를 사전에 함께 캡처한다.
- **TorchInductor**: 연속된 요소별 연산(예: `Linear → Bias → GELU → Dropout`)을 하나의 **융합 커널(Fused Triton Kernel)**로 합쳐 메모리 왕복을 획기적으로 줄인다.

### 주요 컴파일 모드 비교

```python
compiled_model = torch.compile(model, mode="default")
```

| `mode` 옵션 | 특징 | 컴파일 시간 | 추천 상황 |
|---|---|---|---|
| `"default"` | 균형 잡힌 최적화, 추가 메모리 부담 없음 | 짧음 | 일반적인 학습 시작점 |
| `"reduce-overhead"` | CUDA Graphs 적극 활용(작은 배치/오버헤드 큰 모델에 유리) | 중간 | 추론·고정 shape 소형 배치 |
| `"max-autotune"` | Triton/cuBLAS 커널 조합 벤치마크 탐색 | 매우 김 | 장시간 학습, 프로덕션 추론 |

추가로 `dynamic=True` 옵션을 주면 시퀀스 길이나 배치 크기가 매 스텝 달라지는 NLP 모델에서 잦은 재컴파일(recompilation)을 줄일 수 있다.

---

## 14.4 실전 벤치마크: FP32 vs AMP vs AMP + `torch.compile`

간단한 Transformer/MLP 블록으로 실제 처리량 차이를 측정해 보자. 측정 시에는 반드시 **워밍업(컴파일 포함)과 `torch.cuda.synchronize()`**를 수행해야 정확한 시간을 얻을 수 있다.

```python
import time
import torch
import torch.nn as nn


class BenchmarkNet(nn.Module):
    def __init__(self, dim: int = 1024, depth: int = 8) -> None:
        super().__init__()
        self.layers = nn.ModuleList(
            [
                nn.Sequential(
                    nn.LayerNorm(dim),
                    nn.Linear(dim, dim * 4),
                    nn.GELU(),
                    nn.Linear(dim * 4, dim),
                )
                for _ in range(depth)
            ]
        )
        self.head = nn.Linear(dim, 10)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        for block in self.layers:
            x = x + block(x)
        return self.head(x)


def measure(
    model: nn.Module,
    use_amp: bool,
    dtype: torch.dtype,
    steps: int = 30,
    warmup: int = 5,
) -> tuple[float, float]:
    device = torch.device("cuda")
    opt = torch.optim.AdamW(model.parameters(), lr=1e-3, fused=True)
    x = torch.randn(128, 1024, device=device)
    y = torch.randint(0, 10, (128,), device=device)
    criterion = nn.CrossEntropyLoss()

    def step() -> None:
        opt.zero_grad(set_to_none=True)
        with torch.amp.autocast("cuda", dtype=dtype, enabled=use_amp):
            loss = criterion(model(x), y)
        loss.backward()
        opt.step()

    for _ in range(warmup):
        step()
    torch.cuda.synchronize()
    torch.cuda.reset_peak_memory_stats()

    t0 = time.perf_counter()
    for _ in range(steps):
        step()
    torch.cuda.synchronize()

    avg_ms = (time.perf_counter() - t0) * 1000 / steps
    peak_mb = torch.cuda.max_memory_allocated() / (1024**2)
    return avg_ms, peak_mb


if torch.cuda.is_available():
    torch.set_float32_matmul_precision("high")
    dtype = torch.bfloat16 if torch.cuda.is_bf16_supported() else torch.float16

    m_fp32 = BenchmarkNet().cuda()
    ms1, mem1 = measure(m_fp32, use_amp=False, dtype=dtype)
    print(f"FP32(TF32)        : {ms1:6.2f} ms/step | peak VRAM {mem1:7.1f} MB")

    m_amp = BenchmarkNet().cuda()
    ms2, mem2 = measure(m_amp, use_amp=True, dtype=dtype)
    print(f"AMP ({dtype})     : {ms2:6.2f} ms/step | peak VRAM {mem2:7.1f} MB")

    m_comp = torch.compile(BenchmarkNet().cuda(), mode="default")
    ms3, mem3 = measure(m_comp, use_amp=True, dtype=dtype)
    print(f"AMP + compile     : {ms3:6.2f} ms/step | peak VRAM {mem3:7.1f} MB")
```

Ampere/Ada GPU 환경에서의 전형적인 결과 예시:

```text
FP32(TF32)        :  28.40 ms/step | peak VRAM  2410.5 MB
AMP (torch.bfloat16): 14.12 ms/step | peak VRAM  1428.2 MB
AMP + compile     :   9.35 ms/step | peak VRAM  1190.4 MB
```

(실제 수치는 GPU 모델, 드라이버, 배치 크기, 연산 구조에 따라 달라진다.)

---

## 14.5 추가 미세 최적화 팁

1. **`AdamW(..., fused=True)`**: 여러 파라미터 텐서 업데이트를 단일 CUDA 커널로 묶어 옵티마이저 스텝 시간을 줄인다.
2. **`zero_grad(set_to_none=True)`**: 기울기 텐서를 0으로 채우는 대신 `None`으로 해제해 메모리 쓰기를 줄인다(PyTorch 2.x 기본값).
3. **CNN의 `channels_last`**: `model.to(memory_format=torch.channels_last)`와 입력 변환을 함께 적용하면 NHWC 레이아웃에서 Tensor Core 효율이 좋아진다.
4. **Graph Break 점검**: 기대만큼 빨라지지 않는다면 `torch._dynamo.explain(model)(sample_input)`으로 그래프가 끊기는 지점을 확인하자. `print()` 호출, `.item()` 변환, NumPy 상호운용 등이 대표적인 원인이다.

---

## 14.6 실무 함정과 체크리스트

> **경고 (`state_dict`의 `_orig_mod.` 접두사)**
> `compiled_model = torch.compile(model)`로 감싼 객체의 `state_dict()`를 그대로 저장하면 모든 키 앞에 `_orig_mod.` 접두사가 붙는다. 추후 일반 모델에 `load_state_dict()`할 때 키 불일치가 발생하므로, **항상 원본 모듈 `compiled_model._orig_mod.state_dict()`를 저장하거나** 컴파일하기 전에 체크포인트를 로드/저장하자.

- **첫 실행 지연**: `torch.compile`은 첫 몇 스텝 동안 커널을 컴파일하느라 수십 초 이상 소요될 수 있다. 짧은 단위 테스트나 1에포크 디버깅 시에는 컴파일을 끄는 것이 효율적이다.
- **FP16 수치 폭주**: 로그·지수 연산이나 아주 작은 분산이 필요한 커스텀 손실은 `with torch.amp.autocast("cuda", enabled=False):`로 FP32 계산을 강제하자.
- **CUDA Graphs 오류**: `mode="reduce-overhead"`는 입력 텐서 주소나 shape가 변하면 오류가 날 수 있다. 동적 길이 입력에는 `"default"` 또는 `dynamic=True`를 우선 사용한다.

---

## 요약

- 최신 GPU에서는 **BF16 AMP**(지원 시)와 `torch.set_float32_matmul_precision("high")`가 기본 최적화 조합이다.
- FP16 AMP를 쓸 때는 `GradScaler`가 필수이며, `clip_grad_norm_` 전에는 반드시 `scaler.unscale_(optimizer)`를 호출한다.
- `torch.compile`은 **TorchDynamo → AOTAutograd → TorchInductor** 파이프라인으로 커널을 융합해 메모리 대역폭 병목을 해소한다.
- 컴파일 모델의 가중치 저장 시에는 `_orig_mod`를 통해 원본 `state_dict()`를 저장해야 호환성 문제가 생기지 않는다.

---

## 연습문제

1. 12장 또는 8장의 모델 학습 루프에 `torch.amp.autocast`와 `GradScaler`(FP16 환경 가정)를 적용하고, FP32 대비 에포크 시간 및 `torch.cuda.max_memory_allocated()` 변화를 표로 기록하라.
2. `BenchmarkNet`에 `torch.compile`의 `mode`를 `"default"`, `"reduce-overhead"`, `"max-autotune"`으로 변경해 컴파일(워밍업) 시간과 정상 상태 스텝 시간을 비교하라.
3. 일부러 `forward()` 안에 `if x.mean().item() > 0:` 같은 코드를 넣어 `torch._dynamo.explain()`이 Graph Break를 어떻게 보고하는지 확인하고, 이를 제거해 단일 그래프로 복구하라.
4. `compiled_model.state_dict()`와 `compiled_model._orig_mod.state_dict()`의 키 차이를 출력해 확인하고, 어떤 환경에서도 안전하게 로드되는 헬퍼 함수를 작성하라.

---

[◀ 이전: 13장. 생성 모델 입문: Autoencoder와 Diffusion](ch13-생성모델입문_Autoencoder와Diffusion.md) | [📖 목차](00-목차.md) | [다음: 15장. 분산 학습(DDP)과 체크포인트 관리 ▶](ch15-분산학습_DDP와체크포인트관리.md)
