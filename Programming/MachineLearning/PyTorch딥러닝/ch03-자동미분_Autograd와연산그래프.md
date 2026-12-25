# 3장. 자동 미분(Autograd)과 연산 그래프

[◀ 이전: 2장 텐서 연산과 GPU 가속 기초](ch02-텐서연산과GPU가속기초.md) | [📖 목차](00-목차.md) | [다음: 4장 nn.Module과 신경망 설계 ▶](ch04-nn_Module과신경망설계.md)

---

## 학습 목표

이 장을 마치고 나면 다음을 설명하고 직접 구현할 수 있습니다.

- PyTorch Autograd가 동적 연산 그래프(DAG)를 구성하고 역방향 자동 미분(Reverse-Mode AD)으로 기울기를 계산하는 내부 원리를 이해한다.
- `requires_grad`, `grad_fn`, `is_leaf`, `grad`, `detach()`, `retain_grad()`의 역할을 정확히 구분한다.
- `torch.no_grad()`와 `torch.inference_mode()`의 차이를 알고 추론·검증·파라미터 갱신에 적절히 사용한다.
- `nn.Module` 없이 순수 텐서와 Autograd만으로 선형 회귀 학습 루프를 작성하고, 기울기 누적·인플레이스 수정·메모리 누수 같은 대표 함정을 예방할 수 있다.

---

## 3.1 동적 연산 그래프(DAG)의 원리

PyTorch의 핵심 엔진인 **Autograd**는 순전파(forward pass)가 실행될 때마다 텐서 연산을 기록해 **방향성 비순환 그래프(DAG, Directed Acyclic Graph)**를 즉석에서 만듭니다.

```text
x (leaf, requires_grad=True) ──┐
                               ├──[*]── u = w*x  (grad_fn=<MulBackward0>)
w (leaf, requires_grad=True) ──┘          │
                                          ├──[+]── y_hat = u + b  (grad_fn=<AddBackward0>)
b (leaf, requires_grad=True) ─────────────┘           │
                                                      ├──[-]── err = y_hat - y  (grad_fn=<SubBackward0>)
y (requires_grad=False) ──────────────────────────────┘           │
                                                                  ├──[pow]── loss = err² (grad_fn=<PowBackward0>)
```

이 그래프에서 기억해야 할 세 가지 규칙이 있습니다.

1. **리프 텐서(Leaf Tensor)**: 사용자가 직접 생성했고 `requires_grad=True`인 텐서(`w`, `b`, 모델 파라미터)입니다. `loss.backward()`가 끝나면 기울기가 **리프 텐서의 `.grad` 속성에만 누적**됩니다.
2. **중간 텐서(Non-leaf Tensor)**: 연산 결과로 만들어진 텐서(`u`, `y_hat`, `err`)는 역전파 계산에 쓰인 뒤 메모리를 아끼기 위해 기본적으로 `.grad`가 버려집니다(확인하려면 `.retain_grad()` 호출).
3. **일회용 그래프**: `backward()` 호출이 끝나면 PyTorch는 중간 활성화 메모리와 연산 그래프를 **즉시 해제**합니다. 다음 순전파에서는 새 그래프가 다시 생성됩니다(이 덕분에 매 스텝마다 조건문으로 다른 네트워크 경로를 타는 동적 모델이 자연스럽게 동작합니다).

![PyTorch 표준 학습 루프](images/pytorch-training-loop.svg)

위 학습 루프에서 **2. Forward**가 동적 그래프를 만들고, **4. `zero_grad()`**가 이전 스텝의 기울기를 비우며, **5. `loss.backward()`**가 연쇄법칙을 역방향으로 적용해 `.grad`를 채우는 핵심 구간입니다.

---

## 3.2 `requires_grad`, `grad_fn`, `is_leaf`, `grad` 직접 탐색하기

간단한 수식 $L = (w \cdot x + b - y)^2$를 실행하며 그래프 메타데이터와 **손으로 미분한 해석적 기울기**를 비교해 봅시다.

```python
# ch03_autograd_graph.py
import torch

x = torch.tensor(2.0)                     # 입력 데이터: 미분 불필요
y = torch.tensor(7.0)                     # 정답 라벨: 미분 불필요
w = torch.tensor(1.5, requires_grad=True) # 학습 파라미터 (leaf)
b = torch.tensor(0.5, requires_grad=True) # 학습 파라미터 (leaf)

# 순전파 (Forward)
u = w * x
y_hat = u + b
err = y_hat - y
loss = err ** 2

# 중간 텐서 기울기를 확인하고 싶다면 backward 전에 retain_grad() 호출
y_hat.retain_grad()

print(f"w.is_leaf={w.is_leaf}, w.grad_fn={w.grad_fn}")
print(f"y_hat.is_leaf={y_hat.is_leaf}, y_hat.grad_fn={y_hat.grad_fn}")
print(f"loss.grad_fn={loss.grad_fn}")

# 역전파 (Backward)
loss.backward()

# 수동 미분 검증:
# dL/dy_hat = 2 * (w*x + b - y)
# dL/dw = dL/dy_hat * x
# dL/db = dL/dy_hat * 1
manual_dy_hat = 2.0 * (w.item() * x.item() + b.item() - y.item())
manual_dw = manual_dy_hat * x.item()
manual_db = manual_dy_hat

print(f"\nloss       = {loss.item():.4f}")
print(f"y_hat.grad = {y_hat.grad.item():.4f} (수동: {manual_dy_hat:.4f})")
print(f"w.grad     = {w.grad.item():.4f} (수동: {manual_dw:.4f})")
print(f"b.grad     = {b.grad.item():.4f} (수동: {manual_db:.4f})")
print(f"u.grad     = {u.grad}  # retain_grad()를 호출하지 않아 None")
```

출력 예시:

```text
w.is_leaf=True, w.grad_fn=None
y_hat.is_leaf=False, y_hat.grad_fn=<AddBackward0 object at 0x...>
loss.grad_fn=<PowBackward0 object at 0x...>

loss       = 12.2500
y_hat.grad = -7.0000 (수동: -7.0000)
w.grad     = -14.0000 (수동: -14.0000)
b.grad     = -7.0000 (수동: -7.0000)
u.grad     = None  # retain_grad()를 호출하지 않아 None
```

---

## 3.3 `backward()`의 수학적 의미: VJP와 스칼라가 아닌 출력

딥러닝 손실 함수는 대부분 스칼라(`shape = ()`)입니다. 스칼라가 아닌 텐서 $y \in \mathbb{R}^m$에 대해 `y.backward()`를 그대로 호출하면 오류가 발생합니다.

```python
RuntimeError: grad can be implicitly created only for scalar outputs
```

그 이유는 PyTorch가 **벡터-야코비안 곱(VJP, Vector-Jacobian Product)** $v^T J$를 계산하도록 설계되었기 때문입니다. 큰 모델에서 전체 야코비안 행렬 $J$를 저장하는 것은 메모리 낭비이므로, 외부에서 전달한 기울기 벡터 $v$(`gradient=...`)와 야코비안의 곱만 계산합니다.

- 스칼라 손실 $L$에 `L.backward()`를 호출하는 것은 사실 `L.backward(torch.tensor(1.0))`을 호출한 것과 같습니다.
- 여러 출력에 대해 특정 방향의 미분을 직접 얻고 싶거나 기울기를 `.grad`에 누적하지 않고 **반환값으로 받고 싶을 때**는 `torch.autograd.grad()`를 사용합니다.

```python
# ch03_autograd_grad.py
import torch

x = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)
y = x ** 3  # dy/dx = 3x^2 = [3, 12, 27]

# VJP: v^T @ J, 여기서 v = [1, 1, 1]
v = torch.ones_like(y)
(grad_x,) = torch.autograd.grad(outputs=y, inputs=x, grad_outputs=v)
print("grad_x:", grad_x)      # tensor([ 3., 12., 27.])
print("x.grad:", x.grad)      # None (.grad에 누적하지 않음)
```

---

## 3.4 `no_grad()`, `inference_mode()`, `detach()`의 차이

연산 그래프 추적을 중단해야 하는 상황은 크게 세 가지입니다: **① 검증/테스트 평가**, **② 프로덕션 추론**, **③ 기울기를 전파하지 않을 텐서 분리(예: GAN, 타깃 네트워크, 로깅)**.

| 도구 | 그래프 생성 중단 | 버전 카운터 추적 중단 | 주의사항 / 권장 용도 |
| :--- | :---: | :---: | :--- |
| **`detach()`** | O (반환 텐서만) | X | 동일 storage를 공유하며 그래프에서 분리. 특정 텐서만 타깃으로 고정할 때 사용 |
| **`torch.no_grad()`** | O | X | 컨텍스트 내부의 모든 연산 추적 중지. **수동 가중치 갱신**, 일반 평가 루프 |
| **`torch.inference_mode()`** | O | O | `no_grad()`보다 더 빠르고 메모리 효율적. **검증 및 추론 전용** (내부 텐서는 이후 Autograd 연산에 재투입 불가) |

```python
# ch03_no_grad_vs_inference.py
import torch

x = torch.randn(1024, 1024, requires_grad=True)

with torch.no_grad():
    y_no_grad = x @ x
    print("no_grad requires_grad   :", y_no_grad.requires_grad)

with torch.inference_mode():
    y_inf = x @ x
    print("inference requires_grad :", y_inf.requires_grad)
    print("is_inference?           :", y_inf.is_inference())
```

출력:

```text
no_grad requires_grad   : False
inference requires_grad : False
is_inference?           : True
```

> [!TIP]
> 추론 전용 코드(예: REST API 서빙, 검증 루프)에서는 `with torch.no_grad():` 대신 **`with torch.inference_mode():`**를 기본으로 사용하세요. 단, `inference_mode()` 안에서 생성한 텐서를 나중에 학습 그래프에 넣어 미분하려고 하면 오류가 발생하므로, 순수 추론·평가 구간에만 적용합니다.

---

## 3.5 순수 Autograd로 구현하는 선형 회귀 학습

`torch.nn`과 `torch.optim`을 쓰기 전에, **텐서와 Autograd만으로** 노이즈가 섞인 데이터에서 $y = 3.5x - 1.2$를 복원해 봅시다. 이 40줄짜리 예제를 완전히 이해하면 4장~7장의 모든 추상화가 투명하게 보입니다.

```python
# ch03_linear_regression_autograd.py
import torch


def get_device() -> torch.device:
    if torch.cuda.is_available():
        return torch.device("cuda")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
        return torch.device("mps")
    return torch.device("cpu")


def main() -> None:
    torch.manual_seed(42)
    device = get_device()

    # 합성 데이터 생성: y = 3.5 * x - 1.2 + noise
    n_samples = 200
    x = torch.randn(n_samples, 1, device=device)
    y_true = 3.5 * x - 1.2 + 0.1 * torch.randn(n_samples, 1, device=device)

    # 학습 파라미터 (leaf tensors)
    w = torch.randn(1, 1, device=device, requires_grad=True)
    b = torch.zeros(1, device=device, requires_grad=True)

    lr = 0.1
    epochs = 40

    for epoch in range(1, epochs + 1):
        # 1. 순전파
        y_pred = x @ w + b

        # 2. MSE 손실 계산
        loss = ((y_pred - y_true) ** 2).mean()

        # 3. 역전파
        loss.backward()

        # 4. 기울기 추적 없이 파라미터 갱신 (수동 SGD)
        with torch.no_grad():
            w -= lr * w.grad
            b -= lr * b.grad

            # 5. 다음 스텝을 위해 기울기 초기화 (zero_grad)
            w.grad.zero_()
            b.grad.zero_()

        if epoch == 1 or epoch % 10 == 0:
            print(
                f"Epoch {epoch:2d}/{epochs} | "
                f"loss={loss.item():.5f} | w={w.item():.3f} | b={b.item():.3f}"
            )


if __name__ == "__main__":
    main()
```

실행 결과:

```text
Epoch  1/40 | loss=13.52481 | w=0.923 | b=-0.270
Epoch 10/40 | loss=0.22419 | w=3.164 | b=-1.069
Epoch 20/40 | loss=0.01362 | w=3.457 | b=-1.184
Epoch 30/40 | loss=0.00994 | w=3.495 | b=-1.199
Epoch 40/40 | loss=0.00988 | w=3.500 | b=-1.201
```

---

## 3.6 Autograd 5대 실전 함정과 해결책

### 함정 1. 기울기 초기화(`zero_grad()`) 누락

PyTorch는 `backward()` 호출 시 `.grad`를 **덮어쓰지 않고 더합니다(`+=`)**. 이 설계 덕분에 미니배치를 쪼개 합산하는 **Gradient Accumulation**이 가능하지만, 일반 학습 루프에서 `zero_grad()`를 빼먹으면 이전 스텝의 기울기가 끝없이 누적되어 학습이 발산합니다.

```python
# 나쁜 예: w.grad가 2, 4, 6, ... 으로 누적됨
for step in range(3):
    y = (2.0 * w).sum()
    y.backward()

# 좋은 예: optimizer 사용 시 매 스텝 set_to_none=True(PyTorch 2.x 기본값)로 초기화
# optimizer.zero_grad(set_to_none=True)
```

### 함정 2. 인플레이스(in-place) 연산으로 저장된 텐서 덮어쓰기

순전파에서 역전파에 필요한 값이 저장되었는데, 이를 `x += 1`이나 `relu_(x)` 같은 인플레이스 연산으로 바꾸면 PyTorch 버전 카운터가 불일치를 감지해 에러를 던집니다.

```python
x = torch.randn(3, requires_grad=True)
y = x.relu()
# y.add_(1.0)  # RuntimeError: a leaf Variable... 또는 modified by an inplace operation
y = y + 1.0    # 안전한 out-of-place 연산
y.sum().backward()
```

### 함정 3. 손실 로깅 시 계산 그래프 메모리 누수

```python
# 위험: loss 텐서 자체가 그래프를 붙잡고 있어 OOM(메모리 부족) 유발!
running_loss = 0.0
for x, y in loader:
    loss = compute_loss(x, y)
    running_loss += loss          # ❌ 그래프가 매 배치 메모리에 쌓임!

# 안전: Python float 스칼라로 변환해 그래프에서 완전히 분리
running_loss = 0.0
for x, y in loader:
    loss = compute_loss(x, y)
    running_loss += loss.item()   # ✅ 또는 loss.detach()
```

### 함정 4. 해제된 그래프에 `backward()` 두 번 호출

`backward()`는 기본적으로 그래프를 해제하므로, 한 손실로 두 번 역전파하면 오류가 발생합니다.

- 멀티태스크 손실은 가중 합산(`total_loss = loss1 + 0.5 * loss2`) 후 `total_loss.backward()`를 **한 번만** 호출하는 것이 원칙입니다.
- 정말 두 번 이상 호출해야 하는 특수한 경우(예: 물리 정보 신경망, 고차 미분)에만 `retain_graph=True` 또는 `create_graph=True`를 사용하세요.

### 함정 5. `with torch.no_grad():` 밖에서 가중치를 직접 수정

`w = w - lr * w.grad`처럼 새 텐서를 대입하면 `w`가 **더 이상 리프 텐서가 아니게 되며** `w.grad`가 `None`이 됩니다. 반드시 `with torch.no_grad():` 안에서 제자리 갱신(`w -= ...` 또는 `optimizer.step()`)을 수행하세요.

---

## 요약

1. Autograd는 순전파 실행 시 **동적 DAG**를 만들고, `loss.backward()` 호출 시 **역방향 자동 미분**으로 리프 텐서의 `.grad`에 기울기를 **누적**합니다.
2. 기울기가 `.grad`에 누적되는 특성 때문에 매 스텝 `zero_grad()`가 필요하며, 이는 **Gradient Accumulation**의 기반이기도 합니다.
3. 검증·추론에는 `torch.inference_mode()`를, 그래프에서 특정 텐서를 떼어낼 때는 `detach()`를, 손실 합산 로깅에는 반드시 `loss.item()`을 사용하세요.
4. `in-place` 연산, 그래프 누수, 중복 `backward()`는 Autograd에서 가장 흔한 오류 원인이므로 습관적으로 점검해야 합니다.

---

## 연습문제

1. **기울기 누적 실험**: `w = torch.tensor(3.0, requires_grad=True)`에 대해 루프 4회 동안 `loss = (w ** 2)`, `loss.backward()`를 `zero_grad()` 없이 실행해 `w.grad`가 어떻게 변하는지 확인하고, `zero_grad()`를 추가한 결과와 비교해 보세요.
2. **Gradient Accumulation 모사**: 3.5절의 선형 회귀 코드에서 전체 배치 대신 배치를 4등분하여 각 미니배치마다 `(loss / 4).backward()`를 호출한 뒤, 4개 미니배치가 끝날 때마다 가중치를 한 번만 갱신하도록 수정해 보세요.
3. **고차 미분(2계 도함수)**: $f(x) = x^4 - 3x^2 + 2$의 $x = 2.0$에서 1계 도함수 $f'(x)$와 2계 도함수 $f''(x)$를 `torch.autograd.grad(..., create_graph=True)`를 사용해 계산하고 수동 미분값($f'(2)=20$, $f''(2)=42$)과 비교하세요.
4. **수치 기울기 검증(Gradient Check)**: 임의의 스칼라 함수 $f(x)$에 대해 유한 차분법 $\frac{f(x+\epsilon) - f(x-\epsilon)}{2\epsilon}$($\epsilon=10^{-4}$)으로 구한 기울기와 `backward()` 결과를 비교하는 함수를 작성해 보세요.

---

[◀ 이전: 2장 텐서 연산과 GPU 가속 기초](ch02-텐서연산과GPU가속기초.md) | [📖 목차](00-목차.md) | [다음: 4장 nn.Module과 신경망 설계 ▶](ch04-nn_Module과신경망설계.md)
