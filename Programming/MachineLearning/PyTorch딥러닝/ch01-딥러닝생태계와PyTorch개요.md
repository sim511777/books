# 1장. 딥러닝 생태계와 PyTorch 개요

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장 텐서 연산과 GPU 가속 기초 ▶](ch02-텐서연산과GPU가속기초.md)

---

## 학습 목표

이 장을 마치고 나면 다음을 설명하고 직접 수행할 수 있습니다.

- 딥러닝 프레임워크가 발전해 온 흐름과 PyTorch가 연구·산업 현장의 사실상 표준이 된 이유를 설명할 수 있다.
- 즉시 실행(Eager Mode)과 그래프 실행(Graph Mode)의 차이를 이해하고, PyTorch 2.x의 `torch.compile`이 두 장점을 어떻게 결합하는지 파악한다.
- PyTorch 2.4+와 Python 3.12 기반의 재현 가능한 개발 환경을 구축하고 CUDA / MPS / CPU 가속 장치를 점검할 수 있다.
- PyTorch 표준 학습 루프와 주요 생태계 라이브러리의 역할을 한눈에 조망한다.

---

## 1.1 왜 지금 PyTorch인가?

현대 딥러닝은 수백만에서 수천억 개의 파라미터를 가진 모델을 대규모 데이터로 학습합니다. 이런 연산을 순수 Python이나 NumPy만으로 구현하면 크게 두 가지 한계에 부딪힙니다.

1. **자동 미분(Automatic Differentiation)의 부재**: 복잡한 신경망의 손실 함수 기울기를 손으로 유도하고 수정할 때마다 다시 계산하는 것은 현실적으로 불가능합니다.
2. **하드웨어 가속 활용의 어려움**: GPU, NPU 같은 병렬 연산 장치의 메모리 전송·커널 실행·혼합 정밀도(FP16/BF16)를 직접 제어하려면 C++/CUDA 수준의 저수준 개발이 필요합니다.

딥러닝 프레임워크는 이 두 문제를 추상화해 개발자가 **모델 구조, 데이터, 실험 가설**에 집중하도록 돕습니다. 그중 **PyTorch**는 다음 강점 덕분에 학계 논문 구현과 프로덕션 서비스 양쪽에서 폭넓게 채택되었습니다.

| 특징 | PyTorch가 제공하는 가치 |
| :--- | :--- |
| **Pythonic 인터페이스** | 일반 Python 제어문(`if`, `for`, `while`)과 표준 디버거(`pdb`, IDE 중단점)를 그대로 사용 |
| **Define-by-Run(동적 그래프)** | 순전파가 실행될 때마다 연산 그래프가 생성되므로 가변 길이 입력과 동적 분기 구현이 직관적 |
| **강력한 2.x 컴파일 스택** | `torch.compile`, TorchDynamo, TorchInductor로 코드 수정 없이 추론·학습 커널을 자동 최적화 |
| **풍부한 생태계** | `torchvision`, `torchaudio`, `timm`, Hugging Face `transformers`, `diffusers` 등과 매끄럽게 연동 |
| **배포 및 상호운용성** | `torch.export`, ONNX, ExecuTorch, TensorRT 연동을 통해 서버부터 엣지 기기까지 확장 |

### Eager Mode vs Graph Mode, 그리고 PyTorch 2.x

초기 딥러닝 프레임워크는 크게 두 패러다임으로 나뉘었습니다.

- **정적 그래프(Define-and-Run)**: 계산 그래프를 먼저 선언·컴파일한 뒤 데이터를 흘려보내는 방식입니다. 최적화와 배포에는 유리하지만, 모델 구조가 복잡해질수록 디버깅이 까다롭습니다.
- **동적 그래프(Define-by-Run, Eager Mode)**: Python 코드가 한 줄씩 실행되는 즉시 연산을 수행하고 미분 정보를 기록하는 방식입니다. PyTorch는 이 방식을 기본으로 채택해 개발 생산성을 크게 높였습니다.

PyTorch 2.0 이후에는 **Eager Mode의 직관성을 유지하면서 컴파일 최적화를 더하는 하이브리드 접근**이 도입되었습니다.

```text
[PyTorch 2.x 실행 계층 요약]

사용자 Python 코드 (nn.Module / Tensor 연산)
   │
   ├─ (기본) Eager Mode ───────────► ATen C++ 디스패처 ─► CUDA / MPS / CPU 커널
   │
   └─ (선택) torch.compile(model) ─► TorchDynamo (Python 바이트코드 캡처)
                                       └─► AOTAutograd (역전파 그래프 추출)
                                             └─► TorchInductor (Triton / C++ 커널 융합)
```

즉, 개발과 디버깅 단계에서는 Eager Mode로 빠르게 검증하고, 성능이 필요한 학습·서빙 단계에서는 `torch.compile`을 적용해 커널 실행 오버헤드와 메모리 대역폭 병목을 줄일 수 있습니다.

---

## 1.2 PyTorch 2.x 핵심 아키텍처와 표준 워크플로우

PyTorch 내부는 크게 네 개의 계층으로 나뉩니다.

1. **Python 프론트엔드 (`torch`, `torch.nn`, `torch.optim`, `torch.utils.data`)**: 사용자가 직접 작성하는 모델 정의, 손실 함수, 옵티마이저, 데이터 로딩 API입니다.
2. **Autograd 엔진**: 순전파 중 수행된 연산을 방향성 비순환 그래프(DAG)로 추적하고, `backward()` 호출 시 연쇄법칙(Chain Rule)을 역방향으로 적용합니다.
3. **ATen(A Tensor Library) 및 디스패처**: 1,000개 이상의 텐서 연산을 통합 인터페이스로 제공하며, 입력 텐서의 `device`, `dtype`, `layout`에 맞는 백엔드 커널로 분기합니다.
4. **하드웨어 백엔드**: NVIDIA CUDA/cuDNN, Apple Silicon MPS(Metal Performance Shaders), CPU(oneDNN/OpenMP), 그리고 확장 하드웨어용 `PrivateUse1` 백엔드를 지원합니다.

이 책 전반에서 반복해서 다룰 **PyTorch 표준 학습 루프**의 전체 흐름은 다음과 같습니다.

![PyTorch 표준 학습 루프](images/pytorch-training-loop.svg)

그림에서 볼 수 있듯, 학습 한 에폭(Epoch)은 **데이터 로딩 → 순전파 → 손실 계산 → 기울기 초기화 → 역전파 → 파라미터 갱신**의 미니배치 반복과, **검증(`eval()` + `inference_mode()`) 및 체크포인트 저장**으로 완성됩니다.

또한 이 책의 후반부(11장~12장)에서는 현대 딥러닝의 핵심인 Transformer 아키텍처를 밑바닥부터 구현합니다. 미리 전체 구조를 눈에 익혀 두면 이후 장의 개념들이 하나의 지도로 연결됩니다.

![Transformer 기본 아키텍처](images/transformer-architecture.svg)

---

## 1.3 PyTorch 생태계 지도

PyTorch 본체 외에도 도메인별 핵심 라이브러리를 함께 활용하는 것이 실무의 기본입니다.

| 영역 | 대표 패키지 | 주요 용도 |
| :--- | :--- | :--- |
| **컴퓨터 비전** | `torchvision`, `timm`, `albumentations` | 표준 데이터셋, 이미지 증강(`transforms.v2`), 사전 학습 CNN/ViT 모델 |
| **자연어·멀티모달** | `transformers`, `tokenizers`, `datasets` | BERT/GPT/Llama/CLIP 등 사전 학습 모델, 고속 토크나이저 |
| **생성 모델** | `diffusers`, `accelerate` | Diffusion 파이프라인, 다중 GPU/혼합 정밀도 학습 추상화 |
| **오디오** | `torchaudio` | 스펙트로그램 변환, 음성 인식/합성 전처리 |
| **실험 추적·시각화** | `tensorboard`, `mlflow`, `wandb` | 손실·정확도 곡선, 학습률, 프로파일링 결과 추적 |
| **추론·배포** | `onnx`, `onnxruntime`, `torch.export` | 프레임워크 독립적 모델 변환 및 경량 추론 엔진 실행 |

---

## 1.4 Python 3.12 + PyTorch 2.4+ 개발 환경 구축

프로젝트 간 의존성 충돌을 막기 위해 가상환경을 먼저 생성합니다. 여기서는 표준 `venv`와 최근 빠른 패키징 도구로 널리 쓰이는 `uv` 두 가지 방식을 모두 소개합니다.

### 가상환경 생성

```bash
# 방법 1: Python 표준 venv 사용
python3.12 -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\Activate.ps1     # Windows PowerShell

# 방법 2: uv 사용 (설치되어 있는 경우)
uv venv --python 3.12 .venv
source .venv/bin/activate
```

### PyTorch 설치 (하드웨어별 선택)

```bash
# CUDA 12.4 GPU 환경 (Linux / Windows)
pip install --upgrade pip
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124

# CPU 전용 환경 또는 Apple Silicon (macOS MPS 자동 지원)
pip install torch torchvision torchaudio
```

> [!NOTE]
> PyTorch 공식 사이트의 설치 매트릭스에서는 OS, CUDA 버전, 패키지 관리자(`pip`, `conda`)에 따른 정확한 명령을 제공합니다. NVIDIA 드라이버 버전과 CUDA 휠 버전이 호환되는지 `nvidia-smi`로 먼저 확인하세요.

### 부가 실습 패키지(선택)

책의 중·후반부 실습까지 한 번에 준비하려면 아래 패키지도 설치해 둘 수 있습니다.

```bash
pip install numpy matplotlib scikit-learn tensorboard timm transformers onnx onnxruntime
```

---

## 1.5 첫 실행: 환경 점검과 장치 추상화 유틸리티

이 책의 모든 예제는 코드 수정 없이 CUDA, Apple Silicon(MPS), CPU에서 실행될 수 있도록 아래의 `get_device()` 패턴을 사용합니다.

```python
# ch01_env_check.py
from __future__ import annotations

import platform
import torch


def get_device() -> torch.device:
    """현재 환경에서 사용 가능한 최적의 PyTorch 연산 장치를 반환합니다."""
    if torch.cuda.is_available():
        return torch.device("cuda")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
        return torch.device("mps")
    return torch.device("cpu")


def print_environment_summary() -> None:
    device = get_device()
    print(f"Python 버전      : {platform.python_version()}")
    print(f"운영체제         : {platform.system()} {platform.release()}")
    print(f"PyTorch 버전     : {torch.__version__}")
    print(f"선택된 기본 장치 : {device}")
    print(f"CUDA 사용 가능   : {torch.cuda.is_available()}")

    if torch.cuda.is_available():
        idx = torch.cuda.current_device()
        props = torch.cuda.get_device_properties(idx)
        print(f"CUDA 버전(빌드)  : {torch.version.cuda}")
        print(f"GPU 이름         : {props.name}")
        print(f"GPU VRAM         : {props.total_memory / (1024**3):.2f} GiB")
        print(f"BF16 지원 여부   : {torch.cuda.is_bf16_supported()}")
    elif device.type == "mps":
        print("Apple Silicon MPS 가속 백엔드가 활성화되었습니다.")
    else:
        print(f"CPU 스레드 수    : {torch.get_num_threads()}")


if __name__ == "__main__":
    print_environment_summary()
```

CUDA GPU가 있는 Linux 환경에서의 출력 예시는 다음과 같습니다.

```text
Python 버전      : 3.12.7
운영체제         : Linux 6.8.0-45-generic
PyTorch 버전     : 2.4.1+cu124
선택된 기본 장치 : cuda
CUDA 사용 가능   : True
CUDA 버전(빌드)  : 12.4
GPU 이름         : NVIDIA GeForce RTX 4070
GPU VRAM         : 11.99 GiB
BF16 지원 여부   : True
```

### 첫 텐서 연산과 자동 미분 맛보기

환경이 정상인지 확인하는 동시에, PyTorch의 두 핵심 축인 **텐서 연산**과 **자동 미분**을 10줄짜리 코드로 미리 경험해 봅시다.

```python
# ch01_first_tensor.py
import torch

device = (
    torch.device("cuda")
    if torch.cuda.is_available()
    else torch.device("mps")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available()
    else torch.device("cpu")
)

# y = 3x^2 + 2x + 1 에서 x = 2.0 일 때 dy/dx = 6x + 2 = 14.0
x = torch.tensor(2.0, device=device, requires_grad=True)
y = 3.0 * x**2 + 2.0 * x + 1.0
y.backward()

print(f"device = {x.device}")
print(f"y      = {y.item():.1f}")
print(f"dy/dx  = {x.grad.item():.1f}")
```

실행 결과:

```text
device = cuda:0
y      = 17.0
dy/dx  = 14.0
```

`requires_grad=True` 한 줄만으로 PyTorch가 연산을 추적하고, `y.backward()` 호출 한 번으로 미분값 `dy/dx = 14.0`을 정확히 계산했습니다. 이 원리는 3장에서 깊이 있게 다룹니다.

---

## 1.6 자주 겪는 초기 설정 함정

> [!WARNING]
> **CPU 전용 PyTorch가 설치되는 문제**: `pip install torch`만 실행했는데 Windows/Linux에서 `torch.cuda.is_available()`가 `False`로 나오는 경우가 있습니다. PyPI 기본 인덱스 대신 `--index-url https://download.pytorch.org/whl/cu124`처럼 CUDA 버전이 명시된 인덱스를 지정했는지 확인하세요.

- **전역 변수로 `device = "cuda"`를 하드코딩하는 습관**: GPU가 없는 CI 환경이나 노트북(MPS/CPU)에서 코드가 즉시 실패합니다. 항상 `get_device()` 또는 설정 인자(`--device`)를 통해 장치를 주입하세요.
- **시스템 Python에 패키지를 바로 설치하는 습관**: 프로젝트마다 요구하는 `torch`, `numpy`, `transformers` 버전이 다릅니다. 프로젝트별 가상환경을 분리해 두어야 재현성이 보장됩니다.
- **드라이버와 CUDA 런타임 혼동**: PyTorch 휠에 포함된 CUDA 런타임(`torch.version.cuda`)은 시스템에 설치된 `nvcc` 버전과 달라도 동작할 수 있습니다. 중요한 것은 **NVIDIA 그래픽 드라이버**가 해당 CUDA 런타임 이상을 지원하는지 여부입니다.

---

## 요약

1. PyTorch는 **Pythonic API**, **동적 연산 그래프(Eager Mode)**, **강력한 생태계**, 그리고 **2.x 컴파일 스택(`torch.compile`)**을 결합해 연구와 실무 양쪽의 표준이 되었습니다.
2. 표준 학습 루프는 **데이터 로딩 → 순전파 → 손실 계산 → `zero_grad()` → `backward()` → `step()` → 검증/체크포인트**의 명확한 사이클로 구성됩니다.
3. 모든 실습 코드는 `cuda`/`mps`/`cpu`를 자동 감지하는 장치 추상화 패턴을 사용해 어떤 환경에서도 일관되게 실행할 수 있습니다.

---

## 연습문제

1. **환경 진단 확장**: `print_environment_summary()` 함수에 `torch.__config__.show()` 결과 중 일부(또는 `torch.backends.cudnn.version()`)와 현재 작업 디렉터리의 `torchvision` 버전을 추가로 출력하도록 수정해 보세요.
2. **가상환경 점검**: 현재 활성화된 Python 실행 파일 경로(`sys.executable`)가 가상환경 내부를 가리키는지 확인하는 한 줄 명령을 작성하고, `torch.cuda.is_available()` / `mps.is_available()` 결과를 검증하세요.
3. **수동 미분 비교**: $f(x, w, b) = (w \cdot x + b - y_{\text{true}})^2$에서 $x=1.5, w=2.0, b=-0.5, y_{\text{true}}=4.0$일 때, `backward()`로 구한 `w.grad`와 `b.grad`를 손으로 미분한 값과 비교해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장 텐서 연산과 GPU 가속 기초 ▶](ch02-텐서연산과GPU가속기초.md)
