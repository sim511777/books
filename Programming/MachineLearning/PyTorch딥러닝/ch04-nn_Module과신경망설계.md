# 4장. nn.Module과 신경망 설계

[◀ 이전: 3장. 자동미분(Autograd)과 연산 그래프](ch03-자동미분_Autograd와연산그래프.md) | [📖 목차](00-목차.md) | [다음: 5장. Dataset과 DataLoader 파이프라인 ▶](ch05-Dataset과DataLoader파이프라인.md)

---

3장에서 Autograd가 연산 그래프를 따라 기울기를 자동 계산하는 원리를 살펴보았습니다. 하지만 실제 딥러닝 모델을 텐서와 `requires_grad=True`만으로 직접 조립하면 계층이 수십 개로 늘어나는 순간 파라미터 관리, 디바이스 이동, 저장·복원, 학습/평가 모드 전환이 걷잡을 수 없이 복잡해집니다.

PyTorch의 `torch.nn.Module`은 이러한 모든 책임을 하나의 일관된 추상화로 묶어 주는 핵심 기반 클래스입니다. 이 장에서는 `nn.Module`의 내부 동작 원리부터 재사용 가능한 블록 설계, 파라미터 초기화, 컨테이너 계층, Hook 활용, `state_dict` 기반 모델 저장·복원까지 실무에 바로 쓸 수 있는 신경망 설계 기법을 다룹니다.

## 4.1 nn.Module의 내부 구조와 생명주기

모든 PyTorch 신경망 계층과 모델은 `nn.Module`을 상속합니다. `nn.Module` 내부에는 크게 세 가지 딕셔너리(`OrderedDict`)가 유지됩니다.

| 내부 저장소 | 등록 방식 | `requires_grad` | `state_dict()` 포함 여부 | `model.to(device)` 이동 |
| --- | --- | --- | --- | --- |
| `_parameters` | `nn.Parameter` 또는 하위 `nn.Module` 할당 | 기본 `True` | 포함 | 자동 이동 |
| `_buffers` | `self.register_buffer("name", tensor)` | 기본 `False` | `persistent=True`일 때 포함 | 자동 이동 |
| `_modules` | 하위 `nn.Module` 인스턴스 할당 | 하위 모듈에 따름 | 키 접두사와 함께 포함 | 재귀적으로 이동 |

```mermaid
flowchart TD
    M["nn.Module 인스턴스"] --> P["_parameters (가중치, 편향)"]
    M --> B["_buffers (running_mean 등 비학습 상태)"]
    M --> S["_modules (하위 nn.Module 트리)"]
    P --> SD["state_dict() / to(device)"]
    B --> SD
    S --> SD
```

> **주의**: 일반 Python `list`나 `dict`에 하위 모듈을 넣으면 `_modules`에 등록되지 않습니다. 그러면 `model.parameters()`에서 누락되어 옵티마이저가 해당 계층을 학습하지 못하고, `model.to("cuda")`를 호출해도 CPU에 남아 디바이스 불일치 에러가 발생합니다. 동적 컬렉션이 필요할 때는 반드시 `nn.ModuleList`나 `nn.ModuleDict`를 사용해야 합니다.

### `forward()` 대신 인스턴스 직접 호출하기

`nn.Module`의 서브클래스를 만들 때 `forward()` 메서드를 구현하지만, 추론 시에는 `model.forward(x)`가 아니라 `model(x)`로 호출해야 합니다. `nn.Module.__call__()`이 내부적으로 다음 작업을 처리한 뒤 `forward()`를 호출하기 때문입니다.

1. 등록된 forward pre-hook 실행
2. `forward()` 연산 수행
3. 등록된 forward hook 실행
4. backward hook 연결 및 정리

```python
import torch
import torch.nn as nn


class AffineLayer(nn.Module):
    def __init__(self, in_features: int, out_features: int) -> None:
        super().__init__()
        self.weight = nn.Parameter(torch.empty(out_features, in_features))
        self.bias = nn.Parameter(torch.zeros(out_features))
        # 학습하지 않지만 디바이스 이동·저장 시 함께 따라가야 하는 통계량
        self.register_buffer("call_count", torch.tensor(0, dtype=torch.long))
        nn.init.kaiming_uniform_(self.weight, nonlinearity="relu")

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        if self.training:
            self.call_count += 1
        return x @ self.weight.t() + self.bias


layer = AffineLayer(4, 2)
x = torch.randn(3, 4)
y = layer(x)

print("출력 shape:", y.shape)
print("파라미터 이름:", [name for name, _ in layer.named_parameters()])
print("버퍼 이름:", [name for name, _ in layer.named_buffers()])
print("호출 횟수:", layer.call_count.item())
```

실행 결과 예시는 다음과 같습니다.

```text
출력 shape: torch.Size([3, 2])
파라미터 이름: ['weight', 'bias']
버퍼 이름: ['call_count']
호출 횟수: 1
```

## 4.2 핵심 내장 계층과 활성화 함수

PyTorch는 신경망 설계에 자주 쓰이는 계층을 `torch.nn`에, 상태가 없는 함수형 연산을 `torch.nn.functional`(관례적으로 `F`)에 제공합니다.

| 범주 | `nn.Module` 클래스 | 주로 사용하는 상황 |
| --- | --- | --- |
| 선형 계층 | `nn.Linear`, `nn.Bilinear` | MLP, 분류 헤드, 투영 계층 |
| 합성곱 | `nn.Conv1d`, `nn.Conv2d`, `nn.Conv3d` | 시계열, 이미지, 영상 처리 |
| 정규화 | `nn.BatchNorm2d`, `nn.LayerNorm`, `nn.RMSNorm` | 학습 안정화 및 수렴 속도 향상 |
| 활성화 | `nn.ReLU`, `nn.GELU`, `nn.SiLU`, `nn.Softmax` | 비선형성 부여 |
| 규제 | `nn.Dropout`, `nn.Dropout2d` | 과적합 억제 |
| 임베딩 | `nn.Embedding` | 정수 토큰 ID를 밀집 벡터로 변환 |

> **팁**: `PyTorch 2.4+`부터는 최신 LLM에서 널리 쓰이는 `nn.RMSNorm`이 공식 내장되었습니다. 평균을 빼는 연산을 생략하고 제곱평균제곱근(RMS)만으로 정규화해 `LayerNorm`보다 연산 비용이 적고 안정적입니다.

### `nn.*` vs `torch.nn.functional`

- **학습 가능한 파라미터나 상태가 있는 연산**(`Linear`, `Conv2d`, `BatchNorm2d`, `Dropout` 등): 반드시 `nn.Module`로 `__init__`에 등록합니다. 그래야 `model.eval()` 시 `Dropout`이 자동으로 비활성화되고 `BatchNorm`이 이동 통계를 사용합니다.
- **상태가 없는 순수 함수**(`F.relu`, `F.gelu`, `F.softmax`, `F.pad`, `F.interpolate`): `forward()` 내부에서 `F.*`로 간결하게 호출할 수 있습니다. 다만 ONNX 내보내기나 Hook 부착이 필요하다면 활성화 함수도 `nn.ReLU()`처럼 모듈로 두는 편이 명확합니다.

## 4.3 컨테이너 계층으로 구조화하기

복잡한 신경망을 깔끔하게 조립할 때 네 가지 컨테이너 클래스를 적재적소에 선택합니다.

| 컨테이너 | 특징 | 적합한 용도 |
| --- | --- | --- |
| `nn.Sequential` | 등록 순서대로 단일 텐서를 통과 | 단순 직렬 블록(Conv-BN-ReLU 등) |
| `nn.ModuleList` | Python 리스트처럼 인덱싱·반복 가능 (`forward` 미정의) | 층 수에 따라 동적으로 반복하는 잔차 블록 |
| `nn.ModuleDict` | 문자열 키로 모듈 접근 | 멀티태스크 헤드, 분기형 아키텍처 |
| `nn.ParameterList` / `ParameterDict` | 텐서 파라미터를 동적으로 관리 | 커스텀 어텐션 스케일·학습 가능 마스크 |

```python
import torch
import torch.nn as nn


class ResidualMLPBlock(nn.Module):
    def __init__(self, dim: int, hidden_dim: int, dropout: float = 0.1) -> None:
        super().__init__()
        self.net = nn.Sequential(
            nn.LayerNorm(dim),
            nn.Linear(dim, hidden_dim),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(hidden_dim, dim),
            nn.Dropout(dropout),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return x + self.net(x)


class TabularBackbone(nn.Module):
    def __init__(
        self,
        in_features: int,
        dim: int = 128,
        num_blocks: int = 3,
        task_outputs: dict[str, int] | None = None,
    ) -> None:
        super().__init__()
        task_outputs = task_outputs or {"cls": 2, "reg": 1}

        self.input_proj = nn.Linear(in_features, dim)
        self.blocks = nn.ModuleList(
            [ResidualMLPBlock(dim, dim * 2, dropout=0.1) for _ in range(num_blocks)]
        )
        self.norm = nn.LayerNorm(dim)
        self.heads = nn.ModuleDict(
            {name: nn.Linear(dim, out_dim) for name, out_dim in task_outputs.items()}
        )

    def forward(self, x: torch.Tensor) -> dict[str, torch.Tensor]:
        h = self.input_proj(x)
        for block in self.blocks:
            h = block(h)
        h = self.norm(h)
        return {name: head(h) for name, head in self.heads.items()}


model = TabularBackbone(in_features=16, dim=64, num_blocks=2, task_outputs={"grade": 5, "score": 1})
sample = torch.randn(8, 16)
outputs = model(sample)
print({k: tuple(v.shape) for k, v in outputs.items()})
```

출력 결과:

```text
{'grade': (8, 5), 'score': (8, 1)}
```

이처럼 잔차 연결(`x + self.net(x)`), Pre-Norm 구조(`LayerNorm`을 선형 계층 앞에 배치), 멀티태스크 헤드(`ModuleDict`)를 조합하면 이후 Transformer나 멀티모달 모델까지 자연스럽게 확장되는 설계 패턴이 됩니다.

## 4.4 가중치 초기화 전략

신경망이 깊어질수록 잘못된 초기값은 기울기 소실(vanishing) 또는 폭발(exploding)로 직결됩니다. `model.apply(fn)`을 사용하면 모델 트리의 모든 하위 모듈에 초기화 함수를 재귀적으로 적용할 수 있습니다.

| 초기화 기법 | 함수 | 권장 활성화 함수 |
| --- | --- | --- |
| Xavier (Glorot) | `nn.init.xavier_uniform_` / `xavier_normal_` | `Tanh`, `Sigmoid`, 선형 계층 |
| Kaiming (He) | `nn.init.kaiming_uniform_` / `kaiming_normal_` | `ReLU`, `LeakyReLU` |
| Truncated Normal | `nn.init.trunc_normal_(std=0.02)` | `GELU`, `Transformer` / `ViT` |
| Orthogonal | `nn.init.orthogonal_` | `RNN`, `GRU`, `LSTM` 순환 가중치 |

```python
def init_weights(module: nn.Module) -> None:
    if isinstance(module, nn.Linear):
        nn.init.kaiming_uniform_(module.weight, nonlinearity="relu")
        if module.bias is not None:
            nn.init.zeros_(module.bias)
    elif isinstance(module, nn.LayerNorm):
        nn.init.ones_(module.weight)
        nn.init.zeros_(module.bias)
    elif isinstance(module, nn.Embedding):
        nn.init.normal_(module.weight, mean=0.0, std=0.02)


model.apply(init_weights)
```

> **참고**: `nn.Linear`와 `nn.Conv2d`는 기본적으로 이미 Kaiming 균등 분포로 초기화됩니다. 다만 커스텀 아키텍처나 특정 분포(`trunc_normal_`, `std=0.02` 등)를 맞춰야 할 때는 위처럼 `apply()`로 명시적으로 초기화하는 것이 재현성에 유리합니다.

## 4.5 파라미터 조회, 동결, 그리고 요약 유틸리티

모델 크기를 파악하거나 사전학습 모델의 백본을 동결(freeze)할 때는 `parameters()`와 `named_parameters()`를 자주 사용합니다.

```python
def count_parameters(model: nn.Module) -> tuple[int, int]:
    total = sum(p.numel() for p in model.parameters())
    trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
    return total, trainable


# 백본 동결: heads만 학습
for name, param in model.named_parameters():
    if not name.startswith("heads."):
        param.requires_grad = False

total, trainable = count_parameters(model)
print(f"전체 파라미터: {total:,} / 학습 가능 파라미터: {trainable:,}")
```

출력 예시:

```text
전체 파라미터: 35,398 / 학습 가능 파라미터: 390
```

주의할 점은 `param.requires_grad = False`로 동결하더라도, `BatchNorm`이나 `Dropout`은 여전히 `model.train()`의 영향을 받는다는 것입니다. 동결된 백본을 완전히 고정하려면 `backbone.eval()`을 별도로 호출하거나 `train(mode)` 메서드를 오버라이드해야 합니다.

## 4.6 Hook으로 중간 텐서와 기울기 관찰하기

모델 코드를 수정하지 않고 특정 계층의 입력·출력 활성화값이나 기울기를 확인하고 싶을 때 Hook을 사용합니다.

- `register_forward_hook(fn)`: 해당 모듈의 `forward()` 직후에 호출됩니다. 특징 맵 추출, 활성화값 분포 확인에 유용합니다.
- `register_full_backward_hook(fn)`: 역전파 시 해당 모듈의 입력·출력 기울기를 관찰할 때 사용합니다.
- 반환되는 `handle`은 작업이 끝나면 반드시 `handle.remove()`로 해제해야 메모리 누수를 막을 수 있습니다.

```python
activations: dict[str, tuple[int, ...]] = {}


def make_hook(name: str):
    def hook(module: nn.Module, inputs: tuple[torch.Tensor, ...], output: torch.Tensor) -> None:
        activations[name] = tuple(output.shape)
    return hook


handles = [
    model.input_proj.register_forward_hook(make_hook("input_proj")),
    model.blocks[0].register_forward_hook(make_hook("block_0")),
]

_ = model(torch.randn(4, 16))
print("추출된 활성화 shape:", activations)

for h in handles:
    h.remove()
```

출력:

```text
추출된 활성화 shape: {'input_proj': (4, 64), 'block_0': (4, 64)}
```

## 4.7 모델 저장과 복원: `state_dict` 권장 패턴

모델을 저장할 때 `torch.save(model, path)`처럼 파이썬 객체 전체를 직렬화하면 클래스 정의 위치나 패키지 구조가 조금만 바뀌어도 복원에 실패합니다. 실무에서는 항상 가중치와 버퍼만 담은 `state_dict`를 저장합니다.

```python
from pathlib import Path

ckpt_path = Path("tabular_backbone.pt")

# 저장
torch.save(model.state_dict(), ckpt_path)

# 복원 (weights_only=True로 보안 위험 차단)
reloaded = TabularBackbone(in_features=16, dim=64, num_blocks=2, task_outputs={"grade": 5, "score": 1})
state = torch.load(ckpt_path, map_location="cpu", weights_only=True)
reloaded.load_state_dict(state, strict=True)
reloaded.eval()
```

> **중요**: PyTorch 2.4부터는 보안상 `torch.load(..., weights_only=True)`가 강력히 권장됩니다(향후 기본값). 임의의 pickle 코드 실행을 방지하려면 체크포인트에는 텐서·숫자·문자열·기본 컬렉션만 저장하고 항상 `weights_only=True`로 로드하세요.

### 자주 발생하는 실수와 점검 목록

1. **shape 불일치(`RuntimeError: mat1 and mat2 shapes cannot be multiplied`)**: `forward()` 중간에 텐서 shape을 주석으로 기록하거나, 더미 입력 1배치로 단위 테스트를 먼저 실행하세요.
2. **제자리(in-place) 연산으로 인한 Autograd 오류**: `Residual` 연결 직후 `x += y`처럼 값을 덮어쓰면 역전파에 필요한 텐서가 훼손됩니다. 항상 `x = x + y`를 사용합니다.
3. **`eval()` 누락**: 추론 시 `model.eval()`과 `torch.inference_mode()`를 함께 사용하지 않으면 `Dropout`과 `BatchNorm`이 매번 다른 예측을 내놓고 메모리도 불필요하게 사용됩니다.
4. **일반 리스트에 모듈 저장**: `self.layers = [nn.Linear(8, 8) for _ in range(3)]` 대신 `nn.ModuleList`를 써야 파라미터 추적과 GPU 이동이 정상 동작합니다.

## 요약

- `nn.Module`은 `_parameters`, `_buffers`, `_modules` 세 저장소를 통해 파라미터, 비학습 상태, 하위 계층을 재귀적으로 관리합니다.
- `nn.Sequential`, `nn.ModuleList`, `nn.ModuleDict`를 상황에 맞게 조합하면 깔끔하고 확장 가능한 아키텍처를 설계할 수 있습니다.
- `model.apply()`로 계층별 가중치 초기화를 표준화하고, `requires_grad = False`와 `eval()`로 부분 동결을 안전하게 처리합니다.
- Hook은 모델 코드를 건드리지 않고 중간 활성화나 기울기를 디버깅·추출할 때 강력한 도구입니다.
- 저장·복원은 항상 `state_dict()`와 `torch.load(..., weights_only=True)`를 사용합니다.

## 연습문제

1. 입력 차원 `in_dim`, 은닉 차원 목록 `hidden_dims: list[int]`, 출력 차원 `out_dim`, 활성화 함수 이름(`"relu"` 또는 `"gelu"`)을 받아 동적으로 MLP를 구성하는 `DynamicMLP(nn.Module)` 클래스를 작성하세요.
2. 4.3절의 `ResidualMLPBlock`에서 `LayerNorm` 대신 `nn.RMSNorm`을 사용하도록 수정하고, `count_parameters()`로 전체 파라미터 수가 얼마나 줄어드는지 비교하세요.
3. `register_forward_hook`을 이용해 모델의 모든 `nn.Linear` 계층 출력 텐서의 평균(mean)과 표준편차(std)를 한 번의 순전파로 출력하는 진단 유틸리티 함수를 구현하세요.
4. `model.state_dict()`에서 `"heads."`로 시작하는 키만 제외한 뒤, 새 모델에 `load_state_dict(..., strict=False)`로 로드하고 반환되는 `missing_keys`와 `unexpected_keys`의 의미를 확인하세요.

---

[◀ 이전: 3장. 자동미분(Autograd)과 연산 그래프](ch03-자동미분_Autograd와연산그래프.md) | [📖 목차](00-목차.md) | [다음: 5장. Dataset과 DataLoader 파이프라인 ▶](ch05-Dataset과DataLoader파이프라인.md)
