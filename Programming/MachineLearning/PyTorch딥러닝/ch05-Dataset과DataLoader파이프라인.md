# 5장. Dataset과 DataLoader 파이프라인

[◀ 이전: 4장. nn.Module과 신경망 설계](ch04-nn_Module과신경망설계.md) | [📖 목차](00-목차.md) | [다음: 6장. 손실 함수, 옵티마이저, 학습률 스케줄러 ▶](ch06-손실함수_옵티마이저_학습률스케줄러.md)

---

모델 아키텍처가 아무리 훌륭해도 GPU가 데이터를 기다리느라 놀고 있다면(I/O 병목) 학습 시간은 몇 배씩 늘어납니다. 실무 딥러닝 프로젝트에서 GPU 사용률(utilization)을 떨어뜨리는 가장 흔한 원인 역시 모델이 아니라 비효율적인 데이터 파이프라인입니다.

PyTorch는 데이터 표현을 담당하는 `torch.utils.data.Dataset`과 미니배치 생성·셔플링·병렬 로딩을 담당하는 `DataLoader`를 분리해 설계했습니다. 이 장에서는 커스텀 `Dataset` 작성법부터 가변 길이 배치를 위한 `collate_fn`, 클래스 불균형 대응 `Sampler`, 그리고 멀티프로세스 로딩 성능 최적화까지 실전 파이프라인을 완성합니다.

## 5.1 Dataset과 DataLoader의 역할 분리

```mermaid
flowchart LR
    D["Dataset (__getitem__ / __len__)"] --> S["Sampler (인덱스 순서 결정)"]
    S --> W["Worker Pool (num_workers > 0)"]
    W --> C["collate_fn (샘플 → 배치 텐서)"]
    C --> DL["DataLoader (pin_memory / prefetch)"]
    DL --> GPU["GPU 학습 루프 (non_blocking=True)"]
```

| 구성 요소 | 핵심 책임 | 언제 커스터마이징하는가 |
| --- | --- | --- |
| `Dataset` | 단일 샘플 1개 조회 및 전처리 | 이미지·텍스트·표·시계열 등 원본 포맷이 제각각일 때 |
| `IterableDataset` | 순차 스트리밍 읽기 | 전체 크기를 모르거나 대용량 샤딩 파일/네트워크 스트림 |
| `Sampler` | 에폭마다 샘플을 뽑는 순서·가중치 결정 | 클래스 불균형 보정, 분산 학습 샤딩, 길이 버킷팅 |
| `collate_fn` | 리스트 형태의 샘플 여러 개를 1개의 배치로 병합 | 문장·음성 등 길이가 다른 시퀀스 패딩, 딕셔너리 배치 |

## 5.2 맵 스타일(Map-style) Dataset과 스트리밍 IterableDataset

가장 많이 쓰는 형태는 인덱스로 임의 접근할 수 있는 맵 스타일 `Dataset`입니다. `__len__`과 `__getitem__` 두 메서드만 구현하면 됩니다.

```python
from collections.abc import Callable
from typing import Any
import torch
from torch.utils.data import Dataset


class TabularDataset(Dataset[tuple[torch.Tensor, torch.Tensor]]):
    def __init__(
        self,
        features: torch.Tensor,
        targets: torch.Tensor,
        transform: Callable[[torch.Tensor], torch.Tensor] | None = None,
    ) -> None:
        if len(features) != len(targets):
            raise ValueError(f"샘플 수 불일치: {len(features)} != {len(targets)}")
        self.features = features.float()
        self.targets = targets.long()
        self.transform = transform

    def __len__(self) -> int:
        return len(self.features)

    def __getitem__(self, idx: int) -> tuple[torch.Tensor, torch.Tensor]:
        x = self.features[idx]
        if self.transform is not None:
            x = self.transform(x)
        return x, self.targets[idx]
```

> **주의**: 이미지나 대용량 오디오 데이터셋을 다룰 때는 `__init__`에서 모든 파일을 메모리에 올려두지 말고 **파일 경로와 라벨 목록만 저장**한 뒤, `__getitem__`에서 그때그때 읽어 디코딩하세요. 그래야 메모리 폭발을 피하고 멀티 워커 병렬성이 살아납니다.

### 스트리밍용 `IterableDataset`

로그 스트림이나 수백 GB짜리 JSONL/WebDataset 샤드처럼 인덱싱이 비효율적인 데이터에는 `IterableDataset`을 사용합니다. 주의할 점은 `num_workers > 1`일 때 각 워커가 동일한 데이터를 중복으로 읽지 않도록 `get_worker_info()`로 데이터를 분할해야 한다는 것입니다.

```python
from torch.utils.data import IterableDataset, get_worker_info


class RangeStreamDataset(IterableDataset[int]):
    def __init__(self, start: int, end: int) -> None:
        super().__init__()
        self.start = start
        self.end = end

    def __iter__(self):
        worker_info = get_worker_info()
        if worker_info is None:
            iter_start, iter_end = self.start, self.end
        else:
            per_worker = (self.end - self.start + worker_info.num_workers - 1) // worker_info.num_workers
            iter_start = self.start + worker_info.id * per_worker
            iter_end = min(iter_start + per_worker, self.end)
        return iter(range(iter_start, iter_end))
```

## 5.3 데이터 분할과 데이터 누수(Data Leakage) 방지

학습/검증/테스트 분할은 반드시 전처리 통계량(평균, 표준편차, 스케일러, TF-IDF 등)을 계산하기 **전에** 수행해야 합니다. `random_split`을 사용할 때는 재현성을 위해 `torch.Generator`를 명시합니다.

```python
from torch.utils.data import DataLoader, random_split

raw_x = torch.randn(1000, 12)
raw_y = torch.randint(0, 3, (1000,))
full_ds = TabularDataset(raw_x, raw_y)

generator = torch.Generator().manual_seed(42)
train_ds, val_ds, test_ds = random_split(full_ds, [0.7, 0.15, 0.15], generator=generator)

print(f"분할 크기: train={len(train_ds)}, val={len(val_ds)}, test={len(test_ds)}")
```

> **경고**: `full_ds`에 학습용 데이터 증강(transform)을 먼저 걸고 `random_split`으로 나누면 검증 세트에도 랜덤 증강이 적용되어 평가 지표가 흔들립니다. 실전에서는 원본 경로/인덱스 리스트를 먼저 나눈 뒤 `train_ds`와 `val_ds`에 서로 다른 `transform`을 주입하는 것이 정석입니다.

## 5.4 가변 길이 배치를 위한 커스텀 `collate_fn`

기본 `collate_fn`은 배치 내 모든 샘플의 shape이 완전히 같다고 가정합니다. 자연어 토큰 시퀀스나 음성 프레임처럼 길이가 제각각인 데이터를 묶으면 `RuntimeError: stack expects each tensor to be equal size`가 발생합니다. 이때 `pad_sequence`를 사용한 커스텀 `collate_fn`을 작성합니다.

```python
from torch.nn.utils.rnn import pad_sequence
from torch.utils.data import DataLoader, Dataset


class VariableLengthDataset(Dataset[dict[str, Any]]):
    def __init__(self, samples: list[tuple[list[int], int]]) -> None:
        self.samples = samples

    def __len__(self) -> int:
        return len(self.samples)

    def __getitem__(self, idx: int) -> dict[str, Any]:
        tokens, label = self.samples[idx]
        return {
            "input_ids": torch.tensor(tokens, dtype=torch.long),
            "label": torch.tensor(label, dtype=torch.long),
        }


def pad_collate_fn(batch: list[dict[str, Any]], pad_id: int = 0) -> dict[str, torch.Tensor]:
    input_ids_list = [item["input_ids"] for item in batch]
    lengths = torch.tensor([len(seq) for seq in input_ids_list], dtype=torch.long)

    padded_ids = pad_sequence(input_ids_list, batch_first=True, padding_value=pad_id)
    attention_mask = (padded_ids != pad_id).long()
    labels = torch.stack([item["label"] for item in batch])

    return {
        "input_ids": padded_ids,
        "attention_mask": attention_mask,
        "lengths": lengths,
        "labels": labels,
    }


samples = [
    ([11, 24, 5], 0),
    ([7, 8, 9, 10, 11], 1),
    ([3, 4], 0),
    ([15, 22, 31, 44], 1),
]
ds = VariableLengthDataset(samples)
loader = DataLoader(ds, batch_size=2, shuffle=False, collate_fn=pad_collate_fn)

for batch in loader:
    print("input_ids:\n", batch["input_ids"])
    print("attention_mask:\n", batch["attention_mask"])
    print("labels:", batch["labels"])
    break
```

출력 결과:

```text
input_ids:
 tensor([[11, 24,  5,  0,  0],
        [ 7,  8,  9, 10, 11]])
attention_mask:
 tensor([[1, 1, 1, 0, 0],
        [1, 1, 1, 1, 1]])
labels: tensor([0, 1])
```

이 패턴은 11장의 Transformer와 12장의 Hugging Face 토크나이저 파이프라인에서 그대로 사용됩니다.

## 5.5 클래스 불균형 대응: `WeightedRandomSampler`

사기 탐지, 의료 영상 진단, 이상 탐지처럼 소수 클래스 비율이 1~5% 수준인 데이터에서는 일반 셔플링만 사용하면 한 배치에 양성 샘플이 하나도 들어가지 않을 수 있습니다. 이때 `WeightedRandomSampler`로 샘플링 확률을 조정합니다.

```python
import torch
from torch.utils.data import DataLoader, WeightedRandomSampler

# 예: 클래스 0이 900개, 클래스 1이 100개인 불균형 데이터
labels = torch.tensor([0] * 900 + [1] * 100)
class_counts = torch.bincount(labels)
class_weights = 1.0 / class_counts.float()
sample_weights = class_weights[labels]

sampler = WeightedRandomSampler(
    weights=sample_weights,
    num_samples=len(sample_weights),
    replacement=True,
)

# sampler를 지정하면 shuffle=True를 함께 줄 수 없습니다.
balanced_loader = DataLoader(
    TabularDataset(torch.randn(1000, 8), labels),
    batch_size=32,
    sampler=sampler,
)

_, y_batch = next(iter(balanced_loader))
print("샘플링된 배치 클래스 분포:", torch.bincount(y_batch, minlength=2).tolist())
```

출력 예시:

```text
샘플링된 배치 클래스 분포: [15, 17]
```

> **팁**: `WeightedRandomSampler`는 학습 세트에만 적용해야 합니다. 검증·테스트 세트까지 오버샘플링하면 실제 데이터 분포에서의 성능(특히 Precision/Recall)을 왜곡하게 됩니다.

## 5.6 DataLoader 성능 최적화와 워커 재현성

`DataLoader`의 주요 인자를 GPU 환경에 맞게 조정하면 에폭 시간을 크게 단축할 수 있습니다.

| 인자 | 권장 설정 | 효과 및 주의점 |
| --- | --- | --- |
| `num_workers` | Linux: CPU 코어 수 기준 2~8, Windows: 0~4 테스트 | 너무 크면 프로세스 오버헤드·RAM 부족 유발 |
| `pin_memory` | GPU 학습 시 `True` | Page-locked 메모리로 CPU→GPU 전송 가속 |
| `persistent_workers` | `num_workers > 0`일 때 `True` | 에폭마다 워커 프로세스를 재생성하는 비용 제거 |
| `prefetch_factor` | 기본값 `2` (필요 시 `4`) | 워커당 미리 준비할 배치 수 |
| `drop_last` | 학습 시 `True` (배치 정규화 안정화), 평가 시 `False` | 마지막 잔여 배치가 크기 1이어서 생기는 에러 방지 |

```python
import random
import numpy as np
import torch


def seed_worker(worker_id: int) -> None:
    worker_seed = torch.initial_seed() % 2**32
    np.random.seed(worker_seed)
    random.seed(worker_seed)


def build_loader(dataset: Dataset, batch_size: int, is_train: bool, num_workers: int = 2) -> DataLoader:
    g = torch.Generator()
    g.manual_seed(42)

    use_cuda = torch.cuda.is_available()
    return DataLoader(
        dataset,
        batch_size=batch_size,
        shuffle=is_train,
        num_workers=num_workers,
        pin_memory=use_cuda,
        persistent_workers=(num_workers > 0),
        drop_last=is_train,
        worker_init_fn=seed_worker,
        generator=g,
    )
```

GPU로 텐서를 올릴 때는 `pin_memory=True`와 짝지어 `non_blocking=True`를 전달합니다.

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
# 학습 루프 내부
# x = x.to(device, non_blocking=True)
# y = y.to(device, non_blocking=True)
```

### Windows 환경에서의 주의사항

Windows는 프로세스를 생성할 때 Linux의 `fork` 대신 `spawn`을 사용합니다.

1. `num_workers > 0`으로 `DataLoader`를 실행하는 스크립트는 반드시 `if __name__ == "__main__":` 블록으로 감싸야 무한 재귀 프로세스 생성 에러가 나지 않습니다.
2. `collate_fn`이나 `transform`에 **lambda 함수**나 지역 함수를 넘기면 pickle 직렬화에 실패합니다. 최상위(top-level) `def` 함수나 호출 가능한 클래스(`__call__`)를 사용하세요.

## 요약

- `Dataset`은 단일 샘플 접근을, `DataLoader`는 배치화·셔플링·병렬 로딩을 담당합니다.
- 대용량 데이터는 `__init__`에 메타데이터(경로/라벨)만 두고 `__getitem__`에서 지연 로딩합니다.
- 가변 길이 시퀀스는 `pad_sequence`를 활용한 커스텀 `collate_fn`으로 패딩 텐서와 `attention_mask`를 함께 반환합니다.
- 클래스 불균형은 `WeightedRandomSampler`로 학습 배치 분포를 보정하되, 검증 세트에는 절대 적용하지 않습니다.
- `pin_memory=True`, `non_blocking=True`, `persistent_workers=True` 조합으로 데이터 로딩 병목을 줄이고, `worker_init_fn`으로 재현성을 확보합니다.

## 연습문제

1. CSV 파일 경로를 받아 수치형 특성 열을 표준화(평균 0, 표준편차 1)해 반환하는 `CsvTabularDataset`을 작성하세요. 단, `mean`과 `std`는 외부에서 인자로 주입할 수 있게 설계해 학습 세트의 통계량을 검증 세트에 그대로 적용하도록 하세요.
2. 5.4절의 `pad_collate_fn`을 확장하여 배치를 시퀀스 길이 내림차순으로 정렬한 뒤 패딩된 텐서를 반환하도록 수정하세요.
3. `WeightedRandomSampler`와 일반 `shuffle=True`를 각각 적용해 10개 배치를 순회하고, 배치별 소수 클래스(라벨 `1`)의 평균 개수를 비교하는 실험 스크립트를 작성하세요.
4. `num_workers=0`, `2`, `4`에 대해 1에폭 순회 시간을 측정하고(`time.perf_counter()`), 자신의 실행 환경(OS, CPU 코어 수)에서 최적의 값을 찾아보세요.

---

[◀ 이전: 4장. nn.Module과 신경망 설계](ch04-nn_Module과신경망설계.md) | [📖 목차](00-목차.md) | [다음: 6장. 손실 함수, 옵티마이저, 학습률 스케줄러 ▶](ch06-손실함수_옵티마이저_학습률스케줄러.md)
