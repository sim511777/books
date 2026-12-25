# 15장. 분산 학습(DDP)과 체크포인트 관리

[◀ 이전: 14장. 혼합 정밀도(AMP)와 torch.compile 최적화](ch14-혼합정밀도_AMP와torch_compile최적화.md) | [📖 목차](00-목차.md) | [다음: 16장. 실험 추적(TensorBoard)과 디버깅 ▶](ch16-실험추적_TensorBoard와디버깅.md)

---

혼합 정밀도(AMP)와 `torch.compile`로 단일 GPU 효율을 극대화해도, 대규모 데이터셋과 모델 앞에서는 결국 **멀티 GPU 분산 학습**이 필요해진다. 동시에 수 시간에서 수일간 이어지는 학습에서는 장애에 대비하고 배포 환경과 안전하게 연결할 수 있는 **견고한 체크포인트 관리 전략**이 필수다.

이 장에서는 PyTorch의 표준 데이터 병렬 학습 도구인 **`DistributedDataParallel(DDP)`**과 **`torchrun`** 실행 워크플로, 그리고 **`safetensors`** 기반의 안전한 체크포인트 저장·복원 패턴을 다룬다.

---

## 15.1 분산 학습 방식 비교

| 방식 | 프로세스 구조 | 통신/오버헤드 | 권장 여부 |
|---|---|---|---|
| **`DataParallel` (DP)** | 단일 프로세스, 멀티 스레드 | GIL 병목, GPU 0 메모리 쏠림 심각 | **비권장** (레거시) |
| **`DistributedDataParallel` (DDP)** | GPU당 독립 프로세스 1개 | Ring All-Reduce, 연산-통신 중첩(overlap) | **표준 권장** (모델이 단일 GPU에 들어갈 때) |
| **`FSDP` (Fully Sharded DP)** | 파라미터·기울기·옵티마이저 샤딩 | 모델 크기에 맞춰 메모리 선형 분산 | 초대형 모델(LLM 등) |

```mermaid
flowchart TB
    subgraph N["단일 노드 / 멀티 노드"]
        R0["Process Rank 0 (GPU 0)\n모델 사본 + 데이터 샤드 0"]
        R1["Process Rank 1 (GPU 1)\n모델 사본 + 데이터 샤드 1"]
        R2["Process Rank 2 (GPU 2)\n모델 사본 + 데이터 샤드 2"]
        R3["Process Rank 3 (GPU 3)\n모델 사본 + 데이터 샤드 3"]
    end
    R0 <-->|"NCCL All-Reduce (기울기 평균)"| R1
    R1 <-->|"NCCL All-Reduce (기울기 평균)"| R2
    R2 <-->|"NCCL All-Reduce (기울기 평균)"| R3
    R3 <-->|"NCCL All-Reduce (기울기 평균)"| R0
```

DDP의 핵심 용어는 `torchrun`이 자동으로 주입하는 환경 변수 세 가지다.

- **`WORLD_SIZE`**: 전체 참여 프로세스(GPU) 총개수
- **`RANK`**: 전체 클러스터 기준 현재 프로세스의 고유 번호 (`0` ~ `WORLD_SIZE - 1`)
- **`LOCAL_RANK`**: 현재 머신(노드) 내부에서의 GPU 번호 (`0` ~ `GPU 수 - 1`)

---

## 15.2 `torchrun` 기반 DDP 표준 학습 스크립트

DDP에서는 코드 내부에서 `mp.spawn()`을 직접 호출하기보다, PyTorch 공식 런처인 **`torchrun`**을 사용하는 것이 깔끔하고 장애 복구에도 유리하다.

아래 `train_ddp.py`는 CUDA 환경(NCCL)과 CPU 테스트 환경(Gloo) 모두에서 동작하며, 체크포인트 저장·복원 및 `safetensors` 내보내기를 모두 포함한 실전 템플릿이다.

```python
# train_ddp.py
import os
from pathlib import Path

import torch
import torch.distributed as dist
import torch.nn as nn
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data import DataLoader, TensorDataset
from torch.utils.data.distributed import DistributedSampler


def setup_ddp() -> tuple[int, int, int, torch.device]:
    """torchrun 환경 변수로부터 분산 프로세스 그룹을 초기화한다."""
    world_size = int(os.environ.get("WORLD_SIZE", "1"))
    rank = int(os.environ.get("RANK", "0"))
    local_rank = int(os.environ.get("LOCAL_RANK", "0"))

    if torch.cuda.is_available():
        torch.cuda.set_device(local_rank)
        backend = "nccl"
        device = torch.device(f"cuda:{local_rank}")
    else:
        backend = "gloo"
        device = torch.device("cpu")

    if world_size > 1:
        dist.init_process_group(backend=backend, init_method="env://")

    return rank, local_rank, world_size, device


def cleanup_ddp() -> None:
    if dist.is_available() and dist.is_initialized():
        dist.destroy_process_group()


def is_main_process(rank: int) -> bool:
    return rank == 0


class SimpleClassifier(nn.Module):
    def __init__(self, in_features: int = 32, num_classes: int = 4) -> None:
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_features, 128),
            nn.LayerNorm(128),
            nn.GELU(),
            nn.Linear(128, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)


def save_atomic_checkpoint(state: dict, path: Path) -> None:
    """임시 파일에 먼저 기록 후 os.replace로 원자적 교체 (손상 방지)"""
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp_path = path.with_suffix(".tmp")
    torch.save(state, tmp_path)
    os.replace(tmp_path, path)


def main() -> None:
    rank, local_rank, world_size, device = setup_ddp()
    torch.manual_seed(42)

    # 예시 데이터셋 (실무에서는 이미지/텍스트 Dataset 연결)
    x = torch.randn(512, 32)
    y = torch.randint(0, 4, (512,))
    dataset = TensorDataset(x, y)

    sampler = (
        DistributedSampler(dataset, num_replicas=world_size, rank=rank, shuffle=True)
        if world_size > 1
        else None
    )
    loader = DataLoader(
        dataset,
        batch_size=32,
        shuffle=(sampler is None),
        sampler=sampler,
        pin_memory=(device.type == "cuda"),
    )

    model = SimpleClassifier().to(device)
    if world_size > 1:
        device_ids = [local_rank] if device.type == "cuda" else None
        model = DDP(model, device_ids=device_ids)

    optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3)
    criterion = nn.CrossEntropyLoss()
    ckpt_path = Path("./checkpoints/ddp_latest.pt")

    start_epoch = 1
    total_epochs = 5

    # 체크포인트 재개 (모든 rank가 동일 파일 로드)
    if ckpt_path.exists():
        ckpt = torch.load(ckpt_path, map_location=device, weights_only=True)
        raw_model = model.module if isinstance(model, DDP) else model
        raw_model.load_state_dict(ckpt["model_state_dict"])
        optimizer.load_state_dict(ckpt["optimizer_state_dict"])
        start_epoch = ckpt["epoch"] + 1
        if is_main_process(rank):
            print(f"[Resume] epoch {start_epoch}부터 학습을 재개합니다.")

    for epoch in range(start_epoch, total_epochs + 1):
        # 매 에포크 셔플 시드가 달라지도록 반드시 호출!
        if sampler is not None:
            sampler.set_epoch(epoch)

        model.train()
        loss_sum = torch.tensor(0.0, device=device)
        steps = 0

        for bx, by in loader:
            bx = bx.to(device, non_blocking=True)
            by = by.to(device, non_blocking=True)

            optimizer.zero_grad(set_to_none=True)
            logits = model(bx)
            loss = criterion(logits, by)
            loss.backward()
            optimizer.step()

            loss_sum += loss.detach()
            steps += 1

        # 전체 GPU 손실 평균 집계
        if world_size > 1:
            dist.all_reduce(loss_sum, op=dist.ReduceOp.SUM)
            avg_loss = (loss_sum / (steps * world_size)).item()
        else:
            avg_loss = (loss_sum / steps).item()

        if is_main_process(rank):
            print(f"[Epoch {epoch}/{total_epochs}] world_size={world_size} avg_loss={avg_loss:.4f}")
            raw_model = model.module if isinstance(model, DDP) else model
            save_atomic_checkpoint(
                {
                    "epoch": epoch,
                    "model_state_dict": raw_model.state_dict(),
                    "optimizer_state_dict": optimizer.state_dict(),
                },
                ckpt_path,
            )

        # 저장 완료 전 다른 rank가 다음 단계로 넘어가지 않도록 동기화
        if world_size > 1:
            dist.barrier()

    cleanup_ddp()


if __name__ == "__main__":
    main()
```

### `torchrun` 실행 명령

```bash
# 단일 머신, GPU 4장 사용
torchrun --standalone --nproc_per_node=4 train_ddp.py

# 특정 GPU만 지정해서 2장 사용
CUDA_VISIBLE_DEVICES=0,1 torchrun --standalone --nproc_per_node=2 train_ddp.py
```

실행 출력 예시:

```text
[Epoch 1/5] world_size=4 avg_loss=1.4128
[Epoch 2/5] world_size=4 avg_loss=1.3405
[Epoch 3/5] world_size=4 avg_loss=1.2781
[Epoch 4/5] world_size=4 avg_loss=1.2194
[Epoch 5/5] world_size=4 avg_loss=1.1632
```

> **주의 (`sampler.set_epoch(epoch)` 누락)**
> `DistributedSampler`는 기본적으로 `epoch=0` 시드를 기준으로 데이터를 셔플한다. 매 에포크 `sampler.set_epoch(epoch)`를 호출하지 않으면 모든 에포크에 똑같은 배치 순서가 반복되어 일반화 성능이 크게 떨어진다.

---

## 15.3 기울기 누적(Gradient Accumulation)과 `no_sync()`

메모리 제약으로 GPU당 큰 배치를 올리지 못할 때는 여러 마이크로 배치의 기울기를 누적해 유효 배치 크기(Global Effective Batch Size)를 키운다. DDP에서 매 마이크로 배치마다 All-Reduce 통신이 일어나면 낭비이므로, **마지막 스텝 전까지 `model.no_sync()`로 통신을 억제**한다.

```python
from contextlib import nullcontext

accum_steps = 4
optimizer.zero_grad(set_to_none=True)

for step, (bx, by) in enumerate(loader, start=1):
    is_update_step = (step % accum_steps == 0) or (step == len(loader))
    # 마지막 누적 스텝에서만 기울기 동기화(All-Reduce) 수행
    sync_ctx = nullcontext() if (not isinstance(model, DDP) or is_update_step) else model.no_sync()

    with sync_ctx:
        loss = criterion(model(bx.to(device)), by.to(device)) / accum_steps
        loss.backward()

    if is_update_step:
        optimizer.step()
        optimizer.zero_grad(set_to_none=True)
```

유효 배치 크기는 `per_gpu_batch_size * accum_steps * world_size`가 된다.

---

## 15.4 안전한 가중치 저장: `safetensors` 활용

전통적인 `torch.save()`(`.pt`/`.pth`)는 Python의 `pickle` 포맷을 사용하므로, 신뢰할 수 없는 외부 가중치 파일을 로드할 때 **임의 코드 실행(Arbitrary Code Execution)** 보안 위험이 있다.

반면 **`safetensors`**는 순수 텐서 메타데이터와 바이트 버퍼만 저장하므로 **완전히 안전하고, 메모리 매핑(zero-copy)으로 로드 속도가 훨씬 빠르다.**

```bash
pip install -U safetensors
```

```python
from safetensors.torch import load_file, save_file

# 추론/배포용 순수 가중치 저장 (rank 0에서만 호출)
raw_model = model.module if isinstance(model, DDP) else model
save_file(raw_model.state_dict(), "./checkpoints/model.safetensors")

# 추론 시 안전한 로드
restored_state = load_file("./checkpoints/model.safetensors", device="cpu")
eval_model = SimpleClassifier()
eval_model.load_state_dict(restored_state)
eval_model.eval()
```

### 학습 재개용 vs 배포용 체크포인트 전략

| 목적 | 권장 포맷 | 포함 항목 |
|---|---|---|
| **학습 재개 (Training Resume)** | `.pt` (`weights_only=True` 로드) | `model`, `optimizer`, `scheduler`, `scaler`, `epoch`, `best_metric` |
| **모델 공유 / 추론 배포** | **`.safetensors`** | 순수 `model.state_dict()` (+ 별도 `config.json`) |

---

## 15.5 실무 함정과 체크리스트

1. **데드락(Deadlock)**: `if rank == 0:` 블록 안에 `dist.barrier()`나 `dist.all_reduce()` 같은 집합 통신을 넣으면 다른 rank가 호출하지 않아 영구 대기 상태에 빠진다.
2. **`module.` 접두사**: DDP 모델의 `state_dict()`를 그대로 저장하면 모든 키에 `module.` 접두사가 붙는다. 항상 `model.module.state_dict()`로 벗겨서 저장하자.
3. **BatchNorm 동기화**: GPU당 배치가 매우 작다면 `nn.SyncBatchNorm.convert_sync_batchnorm(model)`을 적용해 전체 GPU의 배치 통계를 공유할 수 있다(약간의 통신 비용 발생).
4. **불필요한 중복 로그/저장**: 모든 rank가 동시에 같은 파일에 쓰거나 로그를 출력하면 파일이 손상된다. 반드시 `rank == 0` 가드를 두자.
5. **PyTorch `torch.load` 보안**: PyTorch 2.4+에서는 학습 재개용 체크포인트를 불러올 때도 가급적 `weights_only=True` 옵션을 명시하는 습관을 들이자.

---

## 요약

- 단일 노드/멀티 노드 멀티 GPU 학습의 표준은 **`torchrun` + `DistributedDataParallel(DDP)`**다.
- DDP에서는 `DistributedSampler`와 매 에포크 `sampler.set_epoch(epoch)` 호출이 필수이며, 기울기 누적 시 `model.no_sync()`로 불필요한 통신을 제거할 수 있다.
- 체크포인트는 **rank 0에서만 원자적으로(`tmp → os.replace`)** 저장하고, 저장 전 `model.module.state_dict()`로 `module.` 접두사를 제거한다.
- 추론·배포·공유 목적의 가중치는 보안성과 로드 속도가 우수한 **`safetensors`** 포맷을 사용한다.

---

## 연습문제

1. 본문의 `train_ddp.py`에 `torch.amp.autocast`(14장)와 `get_cosine_schedule_with_warmup`(12장)을 결합하고, 체크포인트에 `scheduler_state_dict`와 `scaler_state_dict`까지 포함해 중간 에포크 재개(Resume)를 테스트하라.
2. 학습 중 `sampler.set_epoch(epoch)`를 제거했을 때와 유지했을 때 각 에포크의 첫 번째 배치 인덱스 목록을 출력해 차이를 확인하라.
3. `accum_steps=4`와 `model.no_sync()`를 적용한 루프를 작성해, 일반 누적 대비 스텝당 통신 횟수가 어떻게 줄어드는지 설명하고 시간을 측정하라.
4. `train_ddp.py`가 학습 종료 시점에 `model.safetensors`와 메타데이터 `config.json`을 함께 저장하도록 수정하고, 별도의 추론 스크립트에서 로드해 예측 결과를 검증하라.

---

[◀ 이전: 14장. 혼합 정밀도(AMP)와 torch.compile 최적화](ch14-혼합정밀도_AMP와torch_compile최적화.md) | [📖 목차](00-목차.md) | [다음: 16장. 실험 추적(TensorBoard)과 디버깅 ▶](ch16-실험추적_TensorBoard와디버깅.md)
