# 16장. 실험 추적, TensorBoard와 디버깅

[◀ 이전: 15장. 분산학습(DDP)과 체크포인트 관리](ch15-분산학습_DDP와체크포인트관리.md) | [📖 목차](00-목차.md) | [다음: 17장. ONNX, TorchExport와 추론 최적화 ▶](ch17-ONNX_TorchExport와추론최적화.md)

---

딥러닝 모델을 학습시키다 보면 “어제 돌린 실험이 오늘보다 성능이 0.8% 높았는데, 그때 학습률이 얼마였고 어떤 데이터 증강을 썼더라?”라는 상황을 반드시 마주하게 됩니다. 또한 학습 도중 손실(Loss)이 갑자기 `nan`으로 폭발하거나, GPU 사용률이 20%에 머무는 병목이 발생해도 어디서부터 손을 대야 할지 막막해지곤 합니다.

이 장에서는 **실험을 체계적으로 기록·비교하는 방법**(TensorBoard, Weights & Biases), **NaN/기울기 폭주·소실을 추적하는 디버깅 기법**, 그리고 **PyTorch Profiler를 활용한 GPU/CPU 병목 분석**까지 실전 모델 개발의 관찰 가능성(Observability)을 높이는 도구를 익힙니다.

---

## 16.1 실험 추적의 원칙과 디렉터리 설계

실험 추적은 단순히 손실 곡선을 그리는 일이 아닙니다. 특정 시점의 모델 성능을 **완벽히 재현(Reproducibility)**할 수 있도록 다음 네 가지 요소를 함께 묶어 관리하는 습관입니다.

| 추적 대상 | 포함 항목 | 목적 |
| :--- | :--- | :--- |
| **하이퍼파라미터** | `lr`, `batch_size`, `weight_decay`, 옵티마이저, 스케줄러 | 성능 차이를 만든 원인 식별 |
| **코드 및 환경** | Git commit hash, PyTorch/CUDA 버전, 시드(`seed`) | 동일 실험 재현 |
| **메트릭 및 아티팩트** | 학습/검증 Loss, Accuracy, F1, 혼동 행렬, 예측 샘플 이미지 | 과적합·편향 조기 발견 |
| **시스템 자원** | GPU 메모리 사용량, 스텝당 처리 시간, GPU Utilization | 인프라 병목 및 OOM 방지 |

실무에서는 실험 디렉터리를 `runs/<실험명>_<타임스탬프>` 형태로 분리하고, 설정 파일(`config.json`)을 함께 저장하면 어떤 도구로 보더라도 추적이 쉬워집니다.

```mermaid
flowchart LR
    A["학습 스크립트<br/>(train.py)"] --> B["메트릭/이미지/그래프"]
    A --> C["하이퍼파라미터<br/>(config.json)"]
    B --> D["TensorBoard<br/>(SummaryWriter)"]
    B --> E["W&B<br/>(wandb.log)"]
    C --> D
    C --> E
    D --> F["로컬 대시보드 비교"]
    E --> G["팀 협업 클라우드 UI"]
```

---

## 16.2 TensorBoard 실전 연동

PyTorch는 `torch.utils.tensorboard.SummaryWriter`를 기본으로 제공합니다. 별도 서버 없이 로컬 이벤트 파일(`.tfevents.*`)을 기록하고 웹 브라우저로 확인할 수 있어 가장 가볍게 시작하기 좋습니다.

```bash
pip install tensorboard
```

### 스칼라, 학습률, 이미지, 가중치 히스토그램 기록

```python
# tb_demo.py
from __future__ import annotations

import math
from datetime import datetime
from pathlib import Path

import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset
from torch.utils.tensorboard import SummaryWriter


def build_writer(exp_name: str, hparams: dict[str, object]) -> SummaryWriter:
    stamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    log_dir = Path("runs") / f"{exp_name}_{stamp}"
    writer = SummaryWriter(log_dir=str(log_dir))
    writer.add_text("hyperparameters", f"```json\n{hparams}\n```", global_step=0)
    return writer


class SimpleMLP(nn.Module):
    def __init__(self, in_features: int = 32, num_classes: int = 4) -> None:
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_features, 64),
            nn.ReLU(),
            nn.Linear(64, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)


def train() -> None:
    torch.manual_seed(42)
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

    hparams = {"lr": 3e-3, "batch_size": 32, "epochs": 5, "weight_decay": 1e-2}
    writer = build_writer("mlp_baseline", hparams)

    x_train = torch.randn(320, 32)
    y_train = torch.randint(0, 4, (320,))
    loader = DataLoader(TensorDataset(x_train, y_train), batch_size=32, shuffle=True)

    model = SimpleMLP().to(device)
    criterion = nn.CrossEntropyLoss()
    optimizer = torch.optim.AdamW(
        model.parameters(), lr=float(hparams["lr"]), weight_decay=float(hparams["weight_decay"])
    )

    # 모델 연산 그래프 기록 (예시 입력 1배치)
    writer.add_graph(model, torch.randn(2, 32, device=device))

    global_step = 0
    for epoch in range(1, int(hparams["epochs"]) + 1):
        model.train()
        running_loss = 0.0
        correct = 0
        total = 0

        for inputs, targets in loader:
            inputs, targets = inputs.to(device), targets.to(device)
            optimizer.zero_grad(set_to_none=True)
            logits = model(inputs)
            loss = criterion(logits, targets)
            loss.backward()
            optimizer.step()

            running_loss += loss.item() * inputs.size(0)
            correct += (logits.argmax(dim=1) == targets).sum().item()
            total += inputs.size(0)

            writer.add_scalar("train/step_loss", loss.item(), global_step)
            global_step += 1

        epoch_loss = running_loss / total
        epoch_acc = correct / total
        current_lr = optimizer.param_groups[0]["lr"]

        # epoch 단위 메트릭 기록
        writer.add_scalar("train/epoch_loss", epoch_loss, epoch)
        writer.add_scalar("train/epoch_acc", epoch_acc, epoch)
        writer.add_scalar("train/lr", current_lr, epoch)

        # 가중치 및 기울기 분포 확인 (에포크 끝에만 기록해 오버헤드 최소화)
        for name, param in model.named_parameters():
            writer.add_histogram(f"weights/{name}", param.detach().cpu(), epoch)
            if param.grad is not None:
                writer.add_histogram(f"grads/{name}", param.grad.detach().cpu(), epoch)

        print(f"[Epoch {epoch}] loss={epoch_loss:.4f} acc={epoch_acc:.4f} lr={current_lr:.2e}")

    # HParams 탭에서 여러 실험을 표로 비교
    writer.add_hparams(
        hparam_dict=hparams,
        metric_dict={"hparam/final_loss": epoch_loss, "hparam/final_acc": epoch_acc},
    )
    writer.close()


if __name__ == "__main__":
    train()
```

터미널에서 실행하고 대시보드를 엽니다.

```bash
python tb_demo.py
tensorboard --logdir runs --port 6006
```

예상 출력:

```text
[Epoch 1] loss=1.3912 acc=0.2594 lr=3.00e-03
[Epoch 2] loss=1.3125 acc=0.3969 lr=3.00e-03
[Epoch 3] loss=1.2408 acc=0.4781 lr=3.00e-03
[Epoch 4] loss=1.1690 acc=0.5438 lr=3.00e-03
[Epoch 5] loss=1.0974 acc=0.6188 lr=3.00e-03
TensorBoard 2.18.0 at http://localhost:6006/ (Press CTRL+C to quit)
```

> [!TIP]
> **DDP 분산 학습 환경**에서는 반드시 `rank == 0` 프로세스에서만 `SummaryWriter`를 생성하고 로그를 기록하세요. 모든 랭크가 같은 디렉터리에 쓰면 이벤트 파일이 뒤섞이고 디스크 I/O가 낭비됩니다.

### 혼동 행렬 및 예측 이미지 로깅 팁

이미지 분류 모델이라면 `writer.add_image("val/samples", grid_tensor, epoch)` 또는 `writer.add_figure("val/confusion_matrix", fig, epoch)`를 사용해 숫자로 보이지 않는 오분류 패턴(예: 특정 조명이나 잘린 이미지에 취약함)을 바로 파악할 수 있습니다. 이때 `add_histogram`이나 이미지 로그는 매 스텝이 아니라 **에포크 단위 혹은 N스텝마다** 기록해야 학습 속도가 저하되지 않습니다.

---

## 16.3 Weights & Biases(W&B) 협업 추적 패턴

팀 단위 프로젝트나 클라우드 GPU를 여러 대 운용할 때는 **Weights & Biases(W&B)**가 강력합니다. 로컬에서 로그를 모으면서 웹 UI로 실시간 비교, 하이퍼파라미터 스윕(Sweep), 모델 아티팩트 버전 관리를 제공합니다.

```python
import os
import wandb


def init_wandb_if_enabled(config: dict[str, object]) -> bool:
    if os.getenv("USE_WANDB", "0") != "1":
        return False
    wandb.init(
        project="pytorch-practical-book",
        name=str(config.get("exp_name", "exp")),
        config=config,
        # 오프라인 환경에서는 mode="offline"으로 저장 후 나중에 `wandb sync`
        mode=os.getenv("WANDB_MODE", "online"),
    )
    return True


# 학습 루프 내부 사용 예시
# if use_wandb:
#     wandb.log({"train/loss": loss, "val/f1": val_f1, "epoch": epoch})
# 학습 종료 시
# if use_wandb:
#     wandb.finish()
```

> [!NOTE]
> TensorBoard와 W&B 중 하나를 선택할 때 고민이 된다면 **개인 실험·폐쇄망 환경은 TensorBoard**, **팀 협업·장기 프로젝트·클라우드 다중 실행 비교는 W&B**가 적합합니다. 또한 W&B는 `sync_tensorboard=True` 옵션으로 기존 TensorBoard 로그를 그대로 동기화할 수 있습니다.

---

## 16.4 NaN / Inf 및 기울기 폭주·소실 디버깅

딥러닝 학습에서 가장 흔하면서도 치명적인 버그는 `loss = nan`입니다. `nan`이 한 번이라도 가중치에 전파되면 이후 모든 출력이 망가집니다.

### `detect_anomaly`로 정확한 발원지 찾기

PyTorch의 `torch.autograd.detect_anomaly()`는 역전파 중 `NaN`이나 `Inf`를 처음 만들어낸 연산의 **순전파 스택 트레이스**를 출력합니다.

```python
import torch

x = torch.tensor([1.0, 0.0, 2.0], requires_grad=True)

with torch.autograd.detect_anomaly(check_nan=True):
    # 0의 로그는 -inf, 역전파 기울기는 1/0 = inf -> nan 유발
    y = torch.log(x).sum()
    y.backward()
```

출력 핵심 부분:

```text
RuntimeError: Function 'LogBackward0' returned nan values in its 0th output.
Traceback of forward call that caused the error:
  File "nan_debug.py", line 7, in <module>
    y = torch.log(x).sum()
```

> [!WARNING]
> `detect_anomaly`는 모든 역전파 연산을 감시하므로 속도가 크게 느려집니다. **프로덕션 학습 루프에 켜 두지 말고**, `NaN`이 재현되는 작은 배치·디버그 실행에서만 일시적으로 활성화하세요.

### 체크포인트 기반 안전 가드와 기울기 노름 모니터링

실전 학습 루프에서는 매 스텝 `torch.isfinite(loss)`를 검사하고, 기울기 클리핑과 함께 기울기 L2 노름(`grad_norm`)을 로그에 남기는 습관이 큰 도움이 됩니다.

```python
def backward_with_guard(
    model: torch.nn.Module,
    loss: torch.Tensor,
    max_norm: float = 1.0,
) -> float:
    if not torch.isfinite(loss):
        raise FloatingPointError(f"Non-finite loss detected: {loss.item()}")

    loss.backward()

    # clip_grad_norm_은 클리핑 전의 전체 기울기 L2 노름을 반환
    grad_norm = torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=max_norm)
    if not torch.isfinite(grad_norm):
        raise FloatingPointError(f"Non-finite gradient norm detected: {grad_norm.item()}")

    return float(grad_norm.item())
```

### Forward / Backward Hook으로 레이어별 활성화·기울기 진단

특정 레이어에서 값이 0으로 죽거나(Dead ReLU) 폭발하는지 보려면 Hook을 등록합니다.

```python
def attach_stat_hooks(model: torch.nn.Module) -> list[torch.utils.hooks.RemovableHandle]:
    handles: list[torch.utils.hooks.RemovableHandle] = []

    def make_hook(name: str):
        def _hook(_module: torch.nn.Module, _inp: tuple, out: torch.Tensor) -> None:
            if not isinstance(out, torch.Tensor):
                return
            if not torch.isfinite(out).all():
                print(f"[ALERT] Non-finite activation in {name}")
            else:
                print(
                    f"[ACT] {name:20s} mean={out.mean().item():+.4f} "
                    f"std={out.std().item():.4f} max={out.abs().max().item():.4f}"
                )
        return _hook

    for name, module in model.named_modules():
        if isinstance(module, (torch.nn.Linear, torch.nn.Conv2d, torch.nn.LayerNorm)):
            handles.append(module.register_forward_hook(make_hook(name)))
    return handles

# 진단 후 반드시 handle.remove() 호출
```

| 증상 | 주요 원인 | 해결 체크리스트 |
| :--- | :--- | :--- |
| 첫 몇 스텝 내 `loss = nan` | `log(0)`, `sqrt(음수)`, 분모 0, 너무 큰 `lr` | `eps=1e-6` 추가, `lr` 10배 감소, 입력 정규화 확인 |
| FP16 AMP에서만 `nan` | FP16 표현 범위 초과(`> 65504`) | `bfloat16` 사용(Ampere 이상), `GradScaler` 활성화 |
| `loss`가 전혀 줄지 않음 | 기울기 소실, 라벨 인덱스 오류, `eval()` 고정 | `grad_norm` 확인, 미니배치 1개 과적합 테스트 |
| 특정 에포크 이후 급격히 발산 | 기울기 폭주, 이상치 샘플 유입 | `clip_grad_norm_(1.0)`, 문제 배치 저장 후 시각화 |

---

## 16.5 PyTorch Profiler로 GPU/CPU 병목 분석

학습이 느릴 때 무작정 배치 크기를 늘리거나 `num_workers`를 조정하기보다, **`torch.profiler`**로 정확한 시간 분포를 먼저 측정해야 합니다.

```python
# profile_train.py
from __future__ import annotations

import torch
import torch.nn as nn
from torch.profiler import ProfilerActivity, profile, schedule, tensorboard_trace_handler


def run_profile() -> None:
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    activities = [ProfilerActivity.CPU]
    if device.type == "cuda":
        activities.append(ProfilerActivity.CUDA)

    model = nn.Sequential(
        nn.Linear(1024, 2048),
        nn.GELU(),
        nn.Linear(2048, 1024),
    ).to(device)
    optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3)
    criterion = nn.MSELoss()

    # wait 1스텝 -> warmup 1스텝 -> active 3스텝만 정밀 수집
    prof_schedule = schedule(wait=1, warmup=1, active=3, repeat=1)

    with profile(
        activities=activities,
        schedule=prof_schedule,
        on_trace_ready=tensorboard_trace_handler("runs/profiler_demo"),
        record_shapes=True,
        profile_memory=True,
        with_stack=False,
    ) as prof:
        for step in range(5):
            x = torch.randn(128, 1024, device=device)
            y = torch.randn(128, 1024, device=device)

            with torch.profiler.record_function("train_step"):
                optimizer.zero_grad(set_to_none=True)
                out = model(x)
                loss = criterion(out, y)
                loss.backward()
                optimizer.step()

            prof.step()

    sort_key = "cuda_time_total" if device.type == "cuda" else "cpu_time_total"
    print(prof.key_averages().table(sort_by=sort_key, row_limit=10))


if __name__ == "__main__":
    run_profile()
```

### 결과 해석 포인트

- **`DataLoader` 대기 시간이 길다면**: `num_workers` 증가, `pin_memory=True`, `persistent_workers=True`, 이미지 디코딩 병목(SSD 캐싱/웹데이터셋) 점검.
- **CPU 커널 런치 오버헤드가 크다면**: 작은 연산이 과도하게 쪼개진 상태입니다. `torch.compile`, 연산 퓨전, 배치 크기 확대를 고려합니다.
- **CUDA 메모리 할당/해제가 잦다면**: 입력 시퀀스 길이가 매 배치 달라지는 경우가 많습니다. 버킷팅(bucketing)이나 정적 패딩 단위를 적용합니다.
- **TensorBoard 확인**: `tensorboard --logdir runs/profiler_demo` 접속 후 **PyTorch Profiler** 탭에서 Overview(GPU Utilization), Kernel View, Memory Timeline을 시각적으로 점검합니다.

> [!TIP]
> 디버깅의 황금 규칙은 **“단일 배치 과적합 테스트(Overfit One Batch)”**입니다. 새로운 모델이나 손실 함수를 작성했다면 전체 데이터셋을 돌리기 전에 단 1개의 미니배치(예: 8~16샘플)로 100스텝 학습해 Loss가 0에 가깝게 떨어지는지 먼저 확인하세요. 여기서 수렴하지 않으면 데이터 양이나 하이퍼파라미터 문제가 아니라 **코드 버그**입니다.

---

## 요약

1. 실험 추적은 하이퍼파라미터, 시드, 코드 버전, 메트릭, 시스템 지표를 한 번에 기록하여 재현성을 보장하는 과정입니다.
2. `SummaryWriter`는 로컬에서 손실·학습률·가중치 히스토그램·HParams 표를 손쉽게 시각화하며, DDP에서는 `rank == 0`에서만 기록합니다.
3. `NaN`/`Inf` 문제는 `torch.autograd.detect_anomaly()`로 발원지를 찾고, 실전 루프에서는 `torch.isfinite(loss)` 가드와 `clip_grad_norm_`으로 방어합니다.
4. `torch.profiler`의 `wait/warmup/active` 스케줄을 활용하면 불필요한 오버헤드 없이 정확한 CPU·CUDA 병목과 메모리 타임라인을 측정할 수 있습니다.

---

## 연습문제

1. **TensorBoard 확장**: 본문의 `tb_demo.py`에 검증 데이터셋 루프를 추가하고 `val/epoch_loss`, `val/epoch_acc`를 기록하세요. 또한 학습률(`lr`) 3가지 값(`1e-2`, `3e-3`, `1e-3`)으로 실험해 HParams 탭에서 비교해 보세요.
2. **NaN 원인 재현 및 수정**: `nn.CrossEntropyLoss()` 대신 직접 `-(y * torch.log(softmax(logits))).sum()`을 구현하여 `NaN`이 발생하도록 유도하고, `detect_anomaly()`로 스택 트레이스를 확인한 뒤 `log_softmax` 또는 `eps` 클램핑으로 해결하세요.
3. **Hook 진단기 작성**: 4층 MLP 모델에 Forward Hook과 Backward Hook을 모두 붙여 레이어별 출력 표준편차와 기울기 표준편차를 출력하는 유틸리티 함수를 작성하고, 진단 후 모든 핸들을 깔끔하게 해제(`handle.remove()`)하세요.
4. **Profiler 병목 실험**: `profile_train.py`에서 `schedule(wait=1, warmup=1, active=3)`를 사용해 연산 시간을 측정하고, `torch.randn`을 CPU에서 생성한 뒤 `.to(device)`로 옮길 때와 GPU에서 직접 생성할 때의 `key_averages()` 차이를 비교해 보세요.

---

[◀ 이전: 15장. 분산학습(DDP)과 체크포인트 관리](ch15-분산학습_DDP와체크포인트관리.md) | [📖 목차](00-목차.md) | [다음: 17장. ONNX, TorchExport와 추론 최적화 ▶](ch17-ONNX_TorchExport와추론최적화.md)
