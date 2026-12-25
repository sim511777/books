# 9장. 전이 학습과 timm Vision Transformer

[◀ 이전: 8장. CNN과 이미지 분류 실전](ch08-CNN과이미지분류실전.md) | [📖 목차](00-목차.md) | [다음: 10장. 순환 신경망과 시계열 예측 ▶](ch10-순환신경망과시계열예측.md)

---

실무에서 수백만 장의 이미지와 수십 대의 GPU로 모델을 처음부터(from scratch) 학습하는 경우는 드뭅니다. 대규모 데이터셋(ImageNet-1K/21K 등)에서 사전 학습된 모델은 이미 엣지, 질감, 객체 형태 같은 범용 시각 표현을 갖추고 있습니다. **전이 학습(Transfer Learning)**은 이 가중치를 출발점으로 삼아, 훨씬 적은 데이터와 시간으로 목표 도메인에서 높은 정확도를 얻는 핵심 기법입니다.

이 장에서는 전이 학습의 세 가지 전략(특징 추출기, 단계적 미세조정, 전체 미세조정)을 정리하고, **`timm`(PyTorch Image Models)** 생태계로 **ConvNeXt**와 **Vision Transformer(ViT)**를 다루는 방법을 실습합니다. 또한 ViT의 패치 임베딩 구조를 이해하고, 차등 학습률과 모델별 정규화 설정을 실무 수준으로 적용합니다.

---

## 9.1 전이 학습의 3가지 전략

사전 학습 모델을 새 데이터셋에 적용할 때는 **데이터셋 크기**와 **사전 학습 도메인과의 유사도**를 기준으로 전략을 선택합니다.

| 전략 | 백본 가중치 | 적합한 상황 | 장점 / 주의점 |
| --- | --- | --- | --- |
| **Linear Probing (특징 추출기)** | 전체 동결(`requires_grad=False`), 분류 헤드만 학습 | 데이터가 매우 적음(수백 장 이하) 및 도메인 유사 | 과적합 최소화, 빠름 / 도메인 차이가 크면 한계 |
| **부분 미세조정 (Partial Fine-Tuning)** | 하위 계층 동결, 상위 블록 + 헤드 학습 | 중간 규모 데이터(수천~수만 장) | 저수준 특징 보존 + 고수준 의미 적응 |
| **전체 미세조정 (Full Fine-Tuning)** | 전체 학습 + **차등 학습률** 적용 | 충분한 데이터 또는 도메인 차이가 큼(의료·위성·산업 결함) | 최고 성능 가능 / 큰 학습률 사용 시 사전 학습 지식 망각(catastrophic forgetting) |

```mermaid
flowchart TB
    subgraph S1["1. Linear Probing"]
        B1["Backbone (Frozen)"] --> H1["New Head (Trainable)"]
    end
    subgraph S2["2. Partial Fine-Tuning"]
        B2L["Early Stages (Frozen)"] --> B2H["Late Stages (Trainable)"] --> H2["New Head (Trainable)"]
    end
    subgraph S3["3. Full Fine-Tuning (Differential LR)"]
        B3L["Early Stages (LR x 0.1)"] --> B3H["Late Stages (LR x 0.3)"] --> H3["New Head (LR x 1.0)"]
    end
```

---

## 9.2 Vision Transformer(ViT) 핵심 구조 이해

CNN이 지역 커널을 반복해서 쌓아 전역 정보를 모으는 반면, **Vision Transformer(ViT, Dosovitskiy et al., 2020)**는 이미지를 고정 크기 패치(patch) 시퀀스로 잘라 Transformer 인코더에 바로 입력합니다.

1. **Patch Embedding**: $(H, W, C)$ 이미지를 $P \times P$ 패치 $N = (H \cdot W) / P^2$개로 분할합니다. 구현상 스트라이드 $P$의 `nn.Conv2d(C, D, kernel_size=P, stride=P)` 한 번으로 패치 분할과 선형 투영을 동시에 수행합니다.
2. **`[CLS]` 토큰과 위치 임베딩**: 시퀀스 맨 앞에 학습 가능한 분류 토큰 `[CLS]`를 붙이고, 패치 위치 정보를 담은 `pos_embed`를 더합니다.
3. **Transformer Encoder Blocks**: Multi-Head Self-Attention(MHSA)과 MLP 블록을 Pre-Norm(`LayerNorm`) + 잔차 연결로 $L$회 반복합니다.
4. **Classification Head**: `[CLS]` 토큰 출력(또는 패치 평균 풀링)을 선형 계층에 통과시켜 클래스 로짓을 얻습니다.

```python
import torch
import torch.nn as nn


class PatchEmbed(nn.Module):
    """이미지를 겹치지 않는 패치 토큰 시퀀스로 변환합니다."""

    def __init__(self, img_size: int = 224, patch_size: int = 16, in_chans: int = 3, embed_dim: int = 768):
        super().__init__()
        self.num_patches = (img_size // patch_size) ** 2
        self.proj = nn.Conv2d(in_chans, embed_dim, kernel_size=patch_size, stride=patch_size)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # (B, C, H, W) -> (B, D, H/P, W/P) -> (B, N, D)
        x = self.proj(x)
        return x.flatten(2).transpose(1, 2)


patch_embed = PatchEmbed(img_size=224, patch_size=16, embed_dim=384)
dummy = torch.randn(2, 3, 224, 224)
tokens = patch_embed(dummy)
print("패치 개수:", patch_embed.num_patches)
print("토큰 텐서 형상:", tokens.shape)
```

출력:

```text
패치 개수: 196
토큰 텐서 형상: torch.Size([2, 196, 384])
```

$224 \times 224$ 이미지를 $16 \times 16$ 패치로 자르면 $14 \times 14 = 196$개의 토큰이 생성되며, 여기에 `[CLS]` 토큰 1개가 더해져 최종 시퀀스 길이는 $197$이 됩니다.

> [!NOTE]
> ViT는 CNN과 달리 평행이동 등변성(translation equivariance)과 지역성(locality) 같은 귀납적 편향(inductive bias)이 약합니다. 따라서 소규모 데이터셋에서 처음부터 학습하면 CNN보다 불리하지만, **대규모 사전 학습 가중치를 전이 학습**할 때는 매우 뛰어난 확장성을 보입니다.

---

## 9.3 `timm` 라이브러리 마스터하기

**`timm`(PyTorch Image Models)**은 ResNet, EfficientNet, ConvNeXt, ViT, Swin, EVA-02 등 수백 종의 최신 비전 백본과 검증된 사전 학습 가중치를 통합 인터페이스(`timm.create_model`)로 제공합니다.

```bash
pip install -U timm
```

### 모델 검색과 생성, 데이터 설정 자동 추출

`timm`의 가장 큰 장점 중 하나는 모델마다 다른 입력 크기, 평균/표준편차, 보간(interpolation) 방식을 `timm.data.resolve_model_data_config`로 자동 추출해 준다는 점입니다.

```python
import timm
from timm.data import create_transform, resolve_model_data_config

# 사용 가능한 사전 학습 모델 검색
vit_models = timm.list_models("vit_small_patch16_*", pretrained=True)
print("검색 결과(일부):", vit_models[:5])

# 사전 학습 ViT 로드 및 분류 헤드를 5개 클래스로 교체
model = timm.create_model(
    "vit_small_patch16_224.augreg_in21k_ft_in1k",
    pretrained=True,
    num_classes=5,
    drop_path_rate=0.1,  # Stochastic Depth 정규화
)

# 모델에 맞는 정확한 전처리 파이프라인 자동 생성
data_cfg = resolve_model_data_config(model)
print("데이터 설정:", data_cfg)

train_tf = create_transform(**data_cfg, is_training=True)
val_tf = create_transform(**data_cfg, is_training=False)

# 특징 벡터만 추출하고 싶을 때는 num_classes=0 또는 reset_classifier(0)
feat = model.forward_features(torch.randn(2, 3, 224, 224))
pooled = model.forward_head(feat, pre_logits=True)
print("forward_features 형상:", feat.shape)
print("pre_logits 특징 형상:", pooled.shape)
```

출력 예시:

```text
검색 결과(일부): ['vit_small_patch16_18x2_224', 'vit_small_patch16_224.augreg_in1k', 'vit_small_patch16_224.augreg_in21k', 'vit_small_patch16_224.augreg_in21k_ft_in1k', 'vit_small_patch16_36x1_224']
데이터 설정: {'input_size': (3, 224, 224), 'interpolation': 'bicubic', 'mean': (0.5, 0.5, 0.5), 'std': (0.5, 0.5, 0.5), 'crop_pct': 0.9, 'crop_mode': 'center'}
forward_features 형상: torch.Size([2, 197, 384])
pre_logits 특징 형상: torch.Size([2, 384])
```

> [!WARNING]
> ImageNet 기본 정규화 `(0.485, 0.456, 0.406)` / `(0.229, 0.224, 0.225)`를 모든 모델에 무조건 하드코딩하면 안 됩니다. 위 출력처럼 ViT `augreg` 계열은 `mean=(0.5, 0.5, 0.5), std=(0.5, 0.5, 0.5)`와 `bicubic` 보간을 사용합니다. 반드시 `resolve_model_data_config(model)`로 확인하세요.

### 대표 `timm` 백본 비교

| 계열 | 대표 모델명 (`timm`) | 구조 특징 | 추천 용도 |
| --- | --- | --- | --- |
| CNN (경량) | `convnext_nano.d1h_in1k` / `efficientnet_b0.ra_in1k` | 낮은 지연시간, 적은 VRAM | 엣지/실시간 추론 |
| CNN (현대) | `convnext_small.fb_in22k_ft_in1k` | 7×7 DWConv, LayerNorm, GELU | 범용 이미지 분류 고성능 기준선 |
| ViT | `vit_small_patch16_224.augreg_in21k_ft_in1k` | 전역 Self-Attention, 깔끔한 구조 | 전이 학습 및 표현 학습 |
| 계층형 ViT | `swin_small_patch4_window7_224.ms_in22k_ft_in1k` | Shifted Window 어텐션 | 고해상도 분류·탐지·분할 백본 |

---

## 9.4 실전 미세조정: 차등 학습률과 2단계 학습

ViT를 소규모 커스텀 이미지 폴더(`ImageFolder`)에 미세조정할 때 가장 안정적인 패턴은 **2단계(Warmup 헤드 → 전체 미세조정)** 또는 **차등 학습률(Differential Learning Rate)**입니다. 특히 `LayerNorm`, `bias`, `pos_embed`, `cls_token`에는 **weight decay를 0으로 설정**해야 성능 저하를 막을 수 있습니다.

```python
import math
from pathlib import Path
import timm
import torch
import torch.nn as nn
from timm.data import create_transform, resolve_model_data_config
from torch.utils.data import DataLoader
from torchvision.datasets import ImageFolder


def build_optimizer_with_diff_lr(
    model: nn.Module,
    head_lr: float = 5e-4,
    backbone_lr: float = 5e-5,
    weight_decay: float = 0.05,
) -> torch.optim.AdamW:
    """헤드/백본 차등 학습률 + LayerNorm·bias weight decay 제외."""
    no_decay_keywords = ("bias", "norm", "pos_embed", "cls_token", "gamma", "beta")
    head_params = set(model.get_classifier().parameters())

    groups = [
        {"params": [], "lr": backbone_lr, "weight_decay": weight_decay},
        {"params": [], "lr": backbone_lr, "weight_decay": 0.0},
        {"params": [], "lr": head_lr, "weight_decay": weight_decay},
        {"params": [], "lr": head_lr, "weight_decay": 0.0},
    ]

    for name, param in model.named_parameters():
        if not param.requires_grad:
            continue
        is_head = param in head_params
        is_no_decay = param.ndim <= 1 or any(k in name.lower() for k in no_decay_keywords)
        idx = (2 if is_head else 0) + (1 if is_no_decay else 0)
        groups[idx]["params"].append(param)

    return torch.optim.AdamW([g for g in groups if g["params"]])


def cosine_warmup_lambda(epoch: int, total_epochs: int, warmup_epochs: int = 2) -> float:
    if epoch < warmup_epochs:
        return (epoch + 1) / max(warmup_epochs, 1)
    progress = (epoch - warmup_epochs) / max(total_epochs - warmup_epochs, 1)
    return 0.5 * (1.0 + math.cos(math.pi * progress))


def finetune_vit(
    train_dir: str,
    val_dir: str,
    model_name: str = "vit_small_patch16_224.augreg_in21k_ft_in1k",
    epochs: int = 12,
    batch_size: int = 32,
) -> None:
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    use_amp = device.type == "cuda"
    amp_dtype = torch.bfloat16 if (use_amp and torch.cuda.is_bf16_supported()) else torch.float16

    # 1. 모델 생성 및 데이터 전처리 자동 구성
    tmp_ds = ImageFolder(train_dir)
    num_classes = len(tmp_ds.classes)

    model = timm.create_model(
        model_name, pretrained=True, num_classes=num_classes, drop_path_rate=0.1
    ).to(device)
    data_cfg = resolve_model_data_config(model)
    train_tf = create_transform(**data_cfg, is_training=True)
    val_tf = create_transform(**data_cfg, is_training=False)

    train_loader = DataLoader(
        ImageFolder(train_dir, transform=train_tf),
        batch_size=batch_size, shuffle=True, num_workers=4, pin_memory=use_amp,
    )
    val_loader = DataLoader(
        ImageFolder(val_dir, transform=val_tf),
        batch_size=batch_size * 2, shuffle=False, num_workers=4, pin_memory=use_amp,
    )

    # 2. 차등 학습률 옵티마이저 + Warmup Cosine 스케줄러
    optimizer = build_optimizer_with_diff_lr(model, head_lr=5e-4, backbone_lr=5e-5, weight_decay=0.05)
    scheduler = torch.optim.lr_scheduler.LambdaLR(
        optimizer, lr_lambda=lambda ep: cosine_warmup_lambda(ep, epochs, warmup_epochs=2)
    )
    criterion = nn.CrossEntropyLoss(label_smoothing=0.1)
    scaler = torch.amp.GradScaler("cuda", enabled=(use_amp and amp_dtype == torch.float16))

    best_acc = 0.0
    out_path = Path("checkpoints/vit_best.pt")
    out_path.parent.mkdir(parents=True, exist_ok=True)

    for epoch in range(1, epochs + 1):
        model.train()
        train_loss, seen = 0.0, 0
        for images, targets in train_loader:
            images = images.to(device, non_blocking=True)
            targets = targets.to(device, non_blocking=True)

            optimizer.zero_grad(set_to_none=True)
            with torch.amp.autocast(device_type=device.type, dtype=amp_dtype, enabled=use_amp):
                logits = model(images)
                loss = criterion(logits, targets)

            scaler.scale(loss).backward()
            scaler.unscale_(optimizer)
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            scaler.step(optimizer)
            scaler.update()

            train_loss += loss.item() * targets.size(0)
            seen += targets.size(0)

        scheduler.step()

        model.eval()
        correct, total = 0, 0
        with torch.inference_mode():
            for images, targets in val_loader:
                images = images.to(device, non_blocking=True)
                targets = targets.to(device, non_blocking=True)
                with torch.amp.autocast(device_type=device.type, dtype=amp_dtype, enabled=use_amp):
                    preds = model(images).argmax(dim=1)
                correct += (preds == targets).sum().item()
                total += targets.size(0)

        val_acc = correct / total
        print(f"[Epoch {epoch:02d}/{epochs}] train_loss={train_loss / seen:.4f} val_acc={val_acc * 100:.2f}%")
        if val_acc > best_acc:
            best_acc = val_acc
            torch.save({"model": model.state_dict(), "classes": tmp_ds.classes, "data_cfg": data_cfg}, out_path)

    print(f"최고 검증 정확도: {best_acc * 100:.2f}% -> {out_path}")
```

> [!TIP]
> 체크포인트에 `model.state_dict()`만 저장하지 말고 **`classes`(클래스 이름 순서)**와 **`data_cfg`(평균·표준편차·입력 크기)**를 함께 저장해 두면 추론 서버 배포 시 전처리 불일치 버그를 원천 차단할 수 있습니다.

---

## 9.5 백본 동결/해제와 자주 하는 실수

특정 시점까지 Linear Probing만 수행하고 이후 백본을 해제하려면 `model.get_classifier()`를 기준으로 파라미터를 제어합니다.

```python
# 백본 동결 (Linear Probing)
for p in model.parameters():
    p.requires_grad = False
for p in model.get_classifier().parameters():
    p.requires_grad = True
```

| 실수 | 원인 및 영향 | 해결 방법 |
| --- | --- | --- |
| 백본을 동결했는데 `BatchNorm` 통계가 계속 갱신됨 | `model.train()` 호출 시 BN의 `running_mean/var`가 바뀜 | 동결된 BN 모듈에 `.eval()`을 별도로 유지하거나 `LayerNorm` 계열 모델 사용 |
| `pos_embed`와 `bias`에 큰 `weight_decay` 적용 | 위치 임베딩과 편향이 0으로 수축하며 성능 저하 | 1차원 파라미터 및 `bias`/`norm`/`pos_embed`의 `weight_decay=0.0` 설정 |
| 사전 학습 모델에 너무 큰 LR(예: `1e-2`) 적용 | 초기 몇 스텝 만에 사전 학습 가중치가 파괴됨 | ViT 기준 `backbone_lr=1e-5 ~ 1e-4`, 헤드는 5~10배 높게 설정 |
| `bfloat16` 학습 시 `GradScaler` 활성화 | 불필요하거나 예상치 못한 동작 유발 | `enabled=(use_amp and amp_dtype == torch.float16)`로 fp16에만 활성화 |

---

## 요약

- 전이 학습은 데이터 규모와 도메인 유사도에 따라 **Linear Probing → 부분 미세조정 → 전체 미세조정(차등 학습률)** 중 하나를 선택합니다.
- Vision Transformer는 `PatchEmbed`(스트라이드 $P$의 `Conv2d`)로 이미지를 토큰 시퀀스로 바꾼 뒤 `[CLS]` 토큰과 위치 임베딩을 더해 Transformer 인코더로 처리합니다.
- `timm`은 최신 비전 모델과 `resolve_model_data_config` 기반의 정확한 전처리를 통합 제공하므로, 모델 교체 비용이 극도로 낮아집니다.
- 미세조정 시 `clip_grad_norm_`, `weight_decay` 예외 처리, `bfloat16`/`GradScaler` 구분, 체크포인트에 `classes`·`data_cfg` 동반 저장이 실전 안정성의 핵심입니다.

## 연습문제

1. `timm.create_model("convnext_tiny.fb_in22k_ft_in1k", pretrained=True)`와 `vit_small_patch16_224.augreg_in21k_ft_in1k`의 파라미터 수, `resolve_model_data_config` 결과, 그리고 배치 크기 16의 단일 순전파 추론 시간(GPU/CPU)을 비교해 보세요.
2. 위 `finetune_vit` 함수에 **초기 2에폭 동안 백본을 동결해 헤드만 워밍업한 뒤, 3에폭부터 전체 모델을 해제**하는 2단계 미세조정 로직을 추가해 보세요.
3. 입력 이미지 크기를 `224x224`에서 `384x384`로 변경해 `vit_small_patch16_224`에 넣을 때 `timm.create_model(..., img_size=384)` 옵션이 `pos_embed`를 어떻게 보간(interpolate)하는지 출력 형상으로 확인해 보세요.
4. `model.forward_features(x)`로 추출한 임베딩 벡터를 사용해 검증 이미지 1장과 가장 코사인 유사도가 높은 상위 3개 학습 이미지를 찾는 간단한 이미지 검색(image retrieval) 함수를 구현해 보세요.

---

[◀ 이전: 8장. CNN과 이미지 분류 실전](ch08-CNN과이미지분류실전.md) | [📖 목차](00-목차.md) | [다음: 10장. 순환 신경망과 시계열 예측 ▶](ch10-순환신경망과시계열예측.md)
