# 8장. CNN과 이미지 분류 실전

[◀ 이전: 7장. 학습 루프 표준화와 정규화 기법](ch07-학습루프표준화와정규화기법.md) | [📖 목차](00-목차.md) | [다음: 9장. 전이 학습과 timm Vision Transformer ▶](ch09-전이학습과timm_VisionTransformer.md)

---

이미지 데이터는 격자(grid) 형태의 공간적 구조를 지닙니다. 일반 다층 퍼셉트론(MLP)에 $224 \times 224 \times 3$ 이미지를 그대로 펼쳐서 넣으면 입력 차원만 $150,528$이 되어 파라미터 수가 폭발하고, 인접 픽셀 간의 지역적 상관관계(spatial locality)와 위치 불변성(translation equivariance)을 활용하지 못합니다. **합성곱 신경망(Convolutional Neural Network, CNN)**은 공유된 작은 커널(필터)로 입력을 훑으며 계층적 시각 특징(엣지 → 질감 → 부분 → 객체)을 효율적으로 추출합니다.

이 장에서는 합성곱 계층의 출력 크기 수식과 내부 동작 원리를 정리하고, **ResNet** 잔차 블록을 PyTorch로 직접 구현합니다. 이어서 `torchvision.transforms.v2` 기반 데이터 증강 파이프라인과 CIFAR-10 실전 이미지 분류 학습 루프를 완성한 뒤, 흔히 저지르는 차원·정규화 실수를 점검합니다.

---

## 8.1 합성곱 계층과 출력 크기 계산

2D 합성곱 계층(`nn.Conv2d`)은 입력 텐서 $(N, C_{\text{in}}, H_{\text{in}}, W_{\text{in}})$에 대해 학습 가능한 커널을 슬라이딩하며 내적을 수행합니다. 출력 공간 크기 $(H_{\text{out}}, W_{\text{out}})$는 다음 공식으로 결정됩니다.

$$
H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2p - d(k - 1) - 1}{s} + 1 \right\rfloor
$$

| 하이퍼파라미터 | PyTorch 인자 | 역할 | 실무 기본값/팁 |
| --- | --- | --- | --- |
| 커널 크기 ($k$) | `kernel_size` | 한 번에 바라보는 수용 영역(receptive field) | 현대 CNN은 `3`을 겹쳐 쌓아 파라미터 절약 |
| 스트라이드 ($s$) | `stride` | 커널 이동 보폭 | 공간 축소(다운샘플링) 시 `2`, 유지 시 `1` |
| 패딩 ($p$) | `padding` | 가장자리 정보 손실 방지 | $k=3, s=1, d=1$일 때 `padding=1`이면 크기 유지 |
| 팽창률 ($d$) | `dilation` | 커널 원소 사이 간격 | 분할(segmentation) 등에서 수용 영역 확장 시 사용 |
| 그룹 수 ($g$) | `groups` | 채널을 묶어 독립 합성곱 수행 | `groups=in_channels`이면 Depthwise Conv |

> [!TIP]
> **BatchNorm 바로 앞의 `Conv2d`에서는 `bias=False`가 표준입니다.** 합성곱 출력에 상수 편향(bias)을 더해도 직후에 오는 `BatchNorm2d`의 평균 차감 과정에서 상쇄되어 불필요한 파라미터와 연산만 남기 때문입니다.

다음 코드는 `Conv2d`, `BatchNorm2d`, `MaxPool2d`, `AdaptiveAvgPool2d`를 거치며 텐서 형상과 파라미터 수가 어떻게 변하는지 확인합니다.

```python
import torch
import torch.nn as nn

x = torch.randn(4, 3, 32, 32)  # (N, C, H, W)

conv = nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3, stride=1, padding=1, bias=False)
bn = nn.BatchNorm2d(64)
pool = nn.MaxPool2d(kernel_size=2, stride=2)
gap = nn.AdaptiveAvgPool2d((1, 1))

out = conv(x)
print("Conv2d 출력:", out.shape)
out = pool(torch.relu(bn(out)))
print("BN+ReLU+MaxPool 출력:", out.shape)
out = gap(out).flatten(1)
print("AdaptiveAvgPool+Flatten 출력:", out.shape)
print("Conv 파라미터 수:", sum(p.numel() for p in conv.parameters()))
```

출력 예시는 다음과 같습니다.

```text
Conv2d 출력: torch.Size([4, 64, 32, 32])
BN+ReLU+MaxPool 출력: torch.Size([4, 64, 16, 16])
AdaptiveAvgPool+Flatten 출력: torch.Size([4, 64])
Conv 파라미터 수: 1728
```

`Conv2d`의 파라미터 수는 $C_{\text{out}} \times (C_{\text{in}} \times k_h \times k_w) = 64 \times 3 \times 3 \times 3 = 1,728$입니다. 또한 `AdaptiveAvgPool2d((1, 1))`을 사용하면 입력 해상도가 `32x32`이든 `224x224`이든 분류기(`nn.Linear`)에 들어가기 직전의 특징 벡터 크기를 `(N, C)`로 고정할 수 있습니다.

### 수용 영역(Receptive Field)과 3×3 스택

$5 \times 5$ 커널 1개와 $3 \times 3$ 커널 2개를 연속으로 쌓은 경우 수용 영역은 동일하게 $5 \times 5$입니다. 그러나 채널 수를 $C$로 동일하게 두면 파라미터 수는 $25C^2$ 대 $2 \times 9C^2 = 18C^2$로 줄어들고, 비선형 활성화 함수(`ReLU` 또는 `SiLU`)가 두 번 적용되어 표현력이 더 높아집니다.

---

## 8.2 잔차 연결(Residual Connection)과 ResNet 아키텍처

네트워크를 무조건 깊게 쌓으면 기울기 소실·폭주나 최적화 난항으로 인해 훈련 오차조차 커지는 **성능 저하(degradation)** 문제가 발생합니다. **ResNet(He et al., 2015)**은 입력 $\mathbf{x}$를 계층을 건너뛰어 출력에 더하는 **잔차 연결(skip connection)**을 도입했습니다.

$$
\mathbf{y} = \mathcal{F}(\mathbf{x}; \{W_i\}) + \mathbf{x}
$$

역전파 시 손실 $L$의 기울기는 다음과 같이 분해됩니다.

$$
\frac{\partial L}{\partial \mathbf{x}} = \frac{\partial L}{\partial \mathbf{y}} \left( \frac{\partial \mathcal{F}}{\partial \mathbf{x}} + \mathbf{I} \right)
$$

항등 행렬 $\mathbf{I}$ 항 덕분에 $\partial \mathcal{F}/\partial \mathbf{x}$가 매우 작아지더라도 기울기가 깊은 계층에서 얕은 계층까지 직접 흐를 수 있습니다.

```mermaid
flowchart LR
    X["입력 x (N, C_in, H, W)"] --> C1["Conv 3x3, s=stride + BN + ReLU"]
    C1 --> C2["Conv 3x3, s=1 + BN"]
    X --> S{"채널 또는 크기 변경?"}
    S -- "아니오" --> ID["Identity"]
    S -- "예" --> DS["Conv 1x1, s=stride + BN"]
    C2 --> ADD(("+"))
    ID --> ADD
    DS --> ADD
    ADD --> R["ReLU"]
    R --> Y["출력 y (N, C_out, H', W')"]
```

### PyTorch로 ResNet-18 직접 구현하기 (CIFAR-10 대응)

`torchvision.models.resnet18`은 ImageNet($224 \times 224$) 기준으로 설계되어 첫 계층이 `7x7 Conv(stride=2)`와 `3x3 MaxPool(stride=2)`로 이루어져 있습니다. $32 \times 32$ 크기의 CIFAR-10 이미지에 그대로 넣으면 첫 두 계층만으로 공간 크기가 $8 \times 8$까지 축소되어 정보가 크게 소실됩니다. 작은 이미지에서는 stem을 `3x3 Conv(stride=1, padding=1)`으로 교체하고 초기 MaxPool을 제거하는 것이 표준입니다.

```python
import torch
import torch.nn as nn


class BasicBlock(nn.Module):
    expansion = 1

    def __init__(self, in_channels: int, out_channels: int, stride: int = 1) -> None:
        super().__init__()
        self.conv1 = nn.Conv2d(
            in_channels, out_channels, kernel_size=3, stride=stride, padding=1, bias=False
        )
        self.bn1 = nn.BatchNorm2d(out_channels)
        self.relu = nn.ReLU(inplace=True)
        self.conv2 = nn.Conv2d(
            out_channels, out_channels, kernel_size=3, stride=1, padding=1, bias=False
        )
        self.bn2 = nn.BatchNorm2d(out_channels)

        self.shortcut: nn.Module = nn.Identity()
        if stride != 1 or in_channels != out_channels * self.expansion:
            self.shortcut = nn.Sequential(
                nn.Conv2d(
                    in_channels,
                    out_channels * self.expansion,
                    kernel_size=1,
                    stride=stride,
                    bias=False,
                ),
                nn.BatchNorm2d(out_channels * self.expansion),
            )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        out = self.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        out = out + self.shortcut(x)
        return self.relu(out)


class SmallResNet(nn.Module):
    def __init__(self, num_classes: int = 10, layers: tuple[int, ...] = (2, 2, 2, 2)) -> None:
        super().__init__()
        self.in_channels = 64

        # CIFAR-10(32x32) 등 저해상도용 stem
        self.stem = nn.Sequential(
            nn.Conv2d(3, 64, kernel_size=3, stride=1, padding=1, bias=False),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
        )
        self.layer1 = self._make_layer(64, layers[0], stride=1)
        self.layer2 = self._make_layer(128, layers[1], stride=2)
        self.layer3 = self._make_layer(256, layers[2], stride=2)
        self.layer4 = self._make_layer(512, layers[3], stride=2)
        self.pool = nn.AdaptiveAvgPool2d((1, 1))
        self.fc = nn.Linear(512 * BasicBlock.expansion, num_classes)

        self._init_weights()

    def _make_layer(self, out_channels: int, num_blocks: int, stride: int) -> nn.Sequential:
        strides = [stride] + [1] * (num_blocks - 1)
        blocks = []
        for s in strides:
            blocks.append(BasicBlock(self.in_channels, out_channels, stride=s))
            self.in_channels = out_channels * BasicBlock.expansion
        return nn.Sequential(*blocks)

    def _init_weights(self) -> None:
        for m in self.modules():
            if isinstance(m, nn.Conv2d):
                nn.init.kaiming_normal_(m.weight, mode="fan_out", nonlinearity="relu")
            elif isinstance(m, nn.BatchNorm2d):
                nn.init.ones_(m.weight)
                nn.init.zeros_(m.bias)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.stem(x)     # (N, 64, 32, 32)
        x = self.layer1(x)   # (N, 64, 32, 32)
        x = self.layer2(x)   # (N, 128, 16, 16)
        x = self.layer3(x)   # (N, 256, 8, 8)
        x = self.layer4(x)   # (N, 512, 4, 4)
        x = self.pool(x).flatten(1)
        return self.fc(x)


if __name__ == "__main__":
    model = SmallResNet(num_classes=10)
    sample = torch.randn(2, 3, 32, 32)
    logits = model(sample)
    total_params = sum(p.numel() for p in model.parameters())
    print(f"출력 형상: {logits.shape}")
    print(f"총 파라미터 수: {total_params:,}")
```

실행 결과:

```text
출력 형상: torch.Size([2, 10])
총 파라미터 수: 11,173,962
```

> [!NOTE]
> `nn.init.kaiming_normal_`을 사용할 때 `ReLU` 계층의 역전파 분산을 맞추기 위해 `mode="fan_out", nonlinearity="relu"`를 지정하는 것이 `torchvision` ResNet의 공식 초기화 방식입니다.

---

## 8.3 `torchvision.transforms.v2` 기반 데이터 증강 파이프라인

PyTorch 2.x의 `torchvision.transforms.v2`는 기존 `v1`보다 빠르고, 이미지뿐만 아니라 바운딩 박스·마스크·키포인트까지 일관되게 변환합니다. 특히 `v2.ToImage()` → `v2.ToDtype(torch.float32, scale=True)` 조합은 deprecated 예정인 `ToTensor()`를 대체합니다.

```python
import torch
from torchvision.transforms import v2

CIFAR10_MEAN = (0.4914, 0.4822, 0.4465)
CIFAR10_STD = (0.2470, 0.2435, 0.2616)

train_tf = v2.Compose([
    v2.RandomCrop(32, padding=4),
    v2.RandomHorizontalFlip(p=0.5),
    v2.TrivialAugmentWide(),
    v2.ToImage(),
    v2.ToDtype(torch.float32, scale=True),
    v2.Normalize(mean=CIFAR10_MEAN, std=CIFAR10_STD),
    v2.RandomErasing(p=0.25, scale=(0.02, 0.15)),
])

val_tf = v2.Compose([
    v2.ToImage(),
    v2.ToDtype(torch.float32, scale=True),
    v2.Normalize(mean=CIFAR10_MEAN, std=CIFAR10_STD),
])
```

| 변환 | 적용 시점 | 효과 |
| --- | --- | --- |
| `RandomCrop(32, padding=4)` | 학습 | 객체의 미세한 위치 이동에 대한 불변성 강화 |
| `RandomHorizontalFlip(p=0.5)` | 학습 | 좌우 대칭 객체의 데이터 다양성 확보 (단, 숫자 MNIST나 좌우가 의미 있는 클래스에는 주의) |
| `TrivialAugmentWide()` | 학습 | 별도 튜닝 없이 랜덤 단일 증강을 적용해 일반화 성능 향상 |
| `RandomErasing` | 학습(텐서 변환 후) | 일부 영역을 가려 객체 전체가 아닌 부분 특징에도 견고하게 만듦 |
| `Normalize(mean, std)` | 학습·검증 동일 | 채널별 평균 0, 표준편차 1로 맞춰 최적화 수렴 속도 개선 |

> [!WARNING]
> **검증/테스트 파이프라인에는 절대 무작위 증강을 넣지 마세요.** 검증 점수가 에폭마다 흔들려 조기 종료(early stopping)와 최적 체크포인트 선택이 왜곡됩니다. 다만 `Normalize`의 `mean`, `std`는 **반드시 학습 데이터에서 계산한 동일한 값**을 검증에도 적용해야 합니다.

### 배치 수준 증강: MixUp과 CutMix

`transforms.v2`는 `MixUp`과 `CutMix`를 기본 제공합니다. 이 두 변환은 개별 이미지가 아니라 **배치 단위(collate 이후 또는 학습 루프 내부)**에서 적용하며, 타깃 레이블이 one-hot 확률 분포(소프트 레이블)로 바뀝니다. `nn.CrossEntropyLoss`는 PyTorch 1.10+부터 소프트 레이블을 직접 지원합니다.

```python
from torchvision.transforms import v2

cutmix = v2.CutMix(num_classes=10, alpha=1.0)
mixup = v2.MixUp(num_classes=10, alpha=0.4)
cutmix_or_mixup = v2.RandomChoice([cutmix, mixup])

# 학습 루프 내부 예시
# images, targets = cutmix_or_mixup(images, targets)
```

---

## 8.4 CIFAR-10 이미지 분류 실전 학습 루프

앞에서 만든 `SmallResNet`과 `transforms.v2` 파이프라인을 결합해 CIFAR-10 분류기를 처음부터 끝까지 학습합니다. 최신 PyTorch 2.4+ 기준 `torch.amp.autocast("cuda")`를 사용하고, `AdamW` 대신 CNN 표준에 가까운 `SGD(momentum=0.9, nesterov=True)`와 `CosineAnnealingLR`을 조합합니다.

```python
from pathlib import Path
import torch
import torch.nn as nn
from torch.utils.data import DataLoader
from torchvision import datasets
from torchvision.transforms import v2

# 앞 절에서 정의한 SmallResNet을 import 하거나 동일 파일에 둔다고 가정
# from model import SmallResNet


def get_dataloaders(data_dir: str = "./data", batch_size: int = 128, num_workers: int = 4):
    mean = (0.4914, 0.4822, 0.4465)
    std = (0.2470, 0.2435, 0.2616)

    train_tf = v2.Compose([
        v2.RandomCrop(32, padding=4),
        v2.RandomHorizontalFlip(),
        v2.ToImage(),
        v2.ToDtype(torch.float32, scale=True),
        v2.Normalize(mean, std),
    ])
    val_tf = v2.Compose([
        v2.ToImage(),
        v2.ToDtype(torch.float32, scale=True),
        v2.Normalize(mean, std),
    ])

    train_ds = datasets.CIFAR10(root=data_dir, train=True, download=True, transform=train_tf)
    val_ds = datasets.CIFAR10(root=data_dir, train=False, download=True, transform=val_tf)

    pin = torch.cuda.is_available()
    train_loader = DataLoader(
        train_ds, batch_size=batch_size, shuffle=True,
        num_workers=num_workers, pin_memory=pin, persistent_workers=num_workers > 0, drop_last=True,
    )
    val_loader = DataLoader(
        val_ds, batch_size=batch_size * 2, shuffle=False,
        num_workers=num_workers, pin_memory=pin, persistent_workers=num_workers > 0,
    )
    return train_loader, val_loader


@torch.inference_mode()
def evaluate(model: nn.Module, loader: DataLoader, criterion: nn.Module, device: torch.device):
    model.eval()
    total_loss, correct, total = 0.0, 0, 0
    for images, targets in loader:
        images = images.to(device, non_blocking=True)
        targets = targets.to(device, non_blocking=True)
        logits = model(images)
        loss = criterion(logits, targets)
        total_loss += loss.item() * targets.size(0)
        correct += (logits.argmax(dim=1) == targets).sum().item()
        total += targets.size(0)
    return total_loss / total, correct / total


def train_cifar10(epochs: int = 30, lr: float = 0.1) -> None:
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    use_amp = device.type == "cuda"

    train_loader, val_loader = get_dataloaders()
    model = SmallResNet(num_classes=10).to(device)
    criterion = nn.CrossEntropyLoss(label_smoothing=0.1)
    optimizer = torch.optim.SGD(model.parameters(), lr=lr, momentum=0.9, weight_decay=5e-4, nesterov=True)
    scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=epochs)
    scaler = torch.amp.GradScaler("cuda", enabled=use_amp)

    best_acc = 0.0
    ckpt_path = Path("checkpoints/small_resnet_cifar10.pt")
    ckpt_path.parent.mkdir(parents=True, exist_ok=True)

    for epoch in range(1, epochs + 1):
        model.train()
        running_loss, seen = 0.0, 0

        for images, targets in train_loader:
            images = images.to(device, non_blocking=True)
            targets = targets.to(device, non_blocking=True)

            optimizer.zero_grad(set_to_none=True)
            with torch.amp.autocast(device_type=device.type, enabled=use_amp):
                logits = model(images)
                loss = criterion(logits, targets)

            scaler.scale(loss).backward()
            scaler.step(optimizer)
            scaler.update()

            running_loss += loss.item() * targets.size(0)
            seen += targets.size(0)

        scheduler.step()
        val_loss, val_acc = evaluate(model, val_loader, nn.CrossEntropyLoss(), device)
        cur_lr = scheduler.get_last_lr()[0]
        print(
            f"[Epoch {epoch:02d}/{epochs}] "
            f"lr={cur_lr:.4f} train_loss={running_loss / seen:.4f} "
            f"val_loss={val_loss:.4f} val_acc={val_acc * 100:.2f}%"
        )

        if val_acc > best_acc:
            best_acc = val_acc
            torch.save({"epoch": epoch, "model": model.state_dict(), "val_acc": val_acc}, ckpt_path)

    print(f"학습 완료! 최고 검증 정확도: {best_acc * 100:.2f}% ({ckpt_path})")
```

> [!IMPORTANT]
> 학습 손실에는 `label_smoothing=0.1`을 적용했더라도 검증 손실(`val_loss`)은 일반 `nn.CrossEntropyLoss()`로 계산해야 모델 간 비교와 보정(calibration) 해석이 명확합니다.

단일 GPU 환경에서 30에폭 학습 시 출력 흐름은 대략 다음과 같습니다(시드와 하드웨어에 따라 소폭 차이 발생).

```text
[Epoch 01/30] lr=0.0997 train_loss=1.7842 val_loss=1.3415 val_acc=53.80%
[Epoch 05/30] lr=0.0933 train_loss=1.0891 val_loss=0.8124 val_acc=75.14%
[Epoch 15/30] lr=0.0500 train_loss=0.7312 val_loss=0.4530 val_acc=86.92%
[Epoch 30/30] lr=0.0000 train_loss=0.5318 val_loss=0.3121 val_acc=91.48%
학습 완료! 최고 검증 정확도: 91.48% (checkpoints/small_resnet_cifar10.pt)
```

---

## 8.5 오분류 분석과 혼동 행렬(Confusion Matrix)

전체 정확도(`val_acc`)만으로는 어떤 클래스 쌍을 혼동하는지 알 수 없습니다. CIFAR-10에서는 흔히 `cat`과 `dog`, `automobile`과 `truck`을 헷갈립니다. 다음 함수로 전체 검증 세트에 대한 예측을 수집하고 클래스별 정확도를 빠르게 점검할 수 있습니다.

```python
@torch.inference_mode()
def per_class_accuracy(model: nn.Module, loader: DataLoader, class_names: list[str], device: torch.device):
    model.eval()
    num_classes = len(class_names)
    cm = torch.zeros(num_classes, num_classes, dtype=torch.int64)

    for images, targets in loader:
        preds = model(images.to(device)).argmax(dim=1).cpu()
        for t, p in zip(targets.view(-1), preds.view(-1)):
            cm[t.long(), p.long()] += 1

    print("클래스별 정확도:")
    for i, name in enumerate(class_names):
        total = cm[i].sum().item()
        acc = cm[i, i].item() / max(total, 1)
        print(f"  {name:<12}: {acc * 100:5.2f}% ({cm[i, i].item()}/{total})")
    return cm
```

---

## 8.6 자주 하는 실수와 모범 사례

| 실수 | 증상 | 해결책 |
| --- | --- | --- |
| `Conv2d` 직후 `BatchNorm`이 있는데 `bias=True` 유지 | 불필요한 파라미터 증가 | `bias=False` 명시 |
| `eval()` 호출 누락 | 검증 정확도가 불안정하거나 낮음 | 평가 함수 최상단에 `model.eval()` 고정 |
| 고해상도용 stem(`7x7, s=2` + `MaxPool`)을 32×32 이미지에 그대로 적용 | 초기에 공간 특징이 지나치게 소실됨 | `3x3, s=1, padding=1` stem으로 교체 |
| `CrossEntropyLoss` 입력 전에 `Softmax` 적용 | 학습이 극도로 느리거나 수렴 실패 | raw `logits`를 그대로 전달 |
| 배치 크기 1로 학습 시 `BatchNorm2d` 사용 | 분산 계산 오류 또는 학습 불안정 | `drop_last=True` 적용 또는 `GroupNorm` 고려 |

> [!TIP]
> 현대적인 CNN 아키텍처를 탐색하고 싶다면 `ResNet` 이후의 **ConvNeXt**(7×7 Depthwise Conv, `LayerNorm`, `GELU`, Inverted Bottleneck)와 **EfficientNet**(MBConv + Squeeze-and-Excitation + Compound Scaling)을 9장의 `timm`과 함께 비교해 보세요.

---

## 요약

- `nn.Conv2d`는 지역적 특징 추출과 파라미터 공유로 이미지의 공간 구조를 효율적으로 학습하며, 출력 크기는 입력 크기·커널·스트라이드·패딩·팽창률로 결정됩니다.
- ResNet의 잔차 연결($\mathcal{F}(x) + x$)은 역전파 시 항등 경로를 제공해 깊은 신경망의 기울기 소실과 성능 저하 문제를 해결합니다.
- `torchvision.transforms.v2`는 `ToImage`/`ToDtype`과 `TrivialAugmentWide`, `MixUp`, `CutMix` 등 최신 증강을 통합 제공하며, 검증 세트에는 반드시 정규화만 적용해야 합니다.
- `AdaptiveAvgPool2d`로 입력 해상도 의존성을 제거하고, 클래스별 혼동 행렬로 오분류 패턴을 진단하는 습관이 실전 성능을 끌어올립니다.

## 연습문제

1. `SmallResNet`의 `BasicBlock`에 채널 어텐션 모듈인 **Squeeze-and-Excitation(SE) 블록**(`AdaptiveAvgPool2d(1)` → `Conv1x1` 축소 → `ReLU` → `Conv1x1` 복원 → `Sigmoid`)을 추가하고, 기존 모델 대비 파라미터 수와 CIFAR-10 검증 정확도를 비교해 보세요.
2. 학습 루프에 `v2.CutMix(num_classes=10, alpha=1.0)`를 추가하고, 30에폭 학습 시 과적합(훈련-검증 손실 격차)이 어떻게 변하는지 관찰해 보세요.
3. `Conv2d`에서 `kernel_size=3, dilation=2, padding=2`로 설정했을 때의 출력 크기와 유효 수용 영역을 수식으로 계산하고, PyTorch 코드로 검증해 보세요.
4. `per_class_accuracy`가 반환한 혼동 행렬 `cm`에서 가장 오분류가 많은 상위 3개 `(실제 클래스, 예측 클래스)` 쌍을 출력하는 코드를 작성해 보세요.

---

[◀ 이전: 7장. 학습 루프 표준화와 정규화 기법](ch07-학습루프표준화와정규화기법.md) | [📖 목차](00-목차.md) | [다음: 9장. 전이 학습과 timm Vision Transformer ▶](ch09-전이학습과timm_VisionTransformer.md)
