# 13장. 생성 모델 입문: Autoencoder와 Diffusion

[◀ 이전: 12장. 자연어 처리와 Hugging Face 연동](ch12-자연어처리와HuggingFace연동.md) | [📖 목차](00-목차.md) | [다음: 14장. 혼합 정밀도(AMP)와 torch.compile 최적화 ▶](ch14-혼합정밀도_AMP와torch_compile최적화.md)

---

지금까지 우리가 다룬 모델은 대부분 입력 $x$에서 레이블 $y$를 예측하는 **판별 모델(Discriminative Model)**, 즉 조건부 분포 $p(y|x)$를 학습하는 모델이었다. 반면 **생성 모델(Generative Model)**은 데이터 자체의 분포 $p(x)$를 학습해 그럴듯한 새로운 샘플을 만들어낸다.

이 장에서는 현대 생성형 AI의 두 가지 핵심 축인 **변이형 오토인코더(VAE: Variational Autoencoder)**와 **확산 모델(DDPM: Denoising Diffusion Probabilistic Model)**을 수식의 핵심 직관과 함께 PyTorch 코드로 직접 구현한다.

---

## 13.1 생성 모델 계열 한눈에 보기

| 계열 | 핵심 아이디어 | 학습 안정성 | 샘플 품질 | 추론 속도 |
|---|---|---|---|---|
| **VAE** | 잠재 공간 정규분포 근사 (ELBO 최대화) | 매우 높음 | 다소 흐릿함(blurry) | 매우 빠름(1회) |
| **GAN** | 생성자-판별자 적대적 게임 | 낮음 (모드 붕괴 주의) | 선명함 | 매우 빠름(1회) |
| **Diffusion (DDPM)** | 점진적 노이즈 제거 역과정 학습 | 매우 높음 | 매우 뛰어남 | 느림 (다수 스텝) |

---

## 13.2 오토인코더에서 VAE로

일반 **오토인코더(Autoencoder)**는 입력 이미지를 저차원 벡터 $z$(병목)로 압축했다가 다시 복원한다. 그러나 잠재 공간(Latent Space)에 어떤 분포 제약도 없기 때문에, 임의의 벡터 $z$를 뽑아 디코더에 넣으면 의미 없는 노이즈가 생성되기 쉽다.

**VAE**는 인코더가 단일 점 $z$ 대신 **정규분포의 평균 $\mu$와 로그 분산 $\log \sigma^2$**를 출력하도록 설계하고, 이 분포가 표준 정규분포 $\mathcal{N}(0, I)$에 가까워지도록 강제한다.

### 재매개변수화 트릭 (Reparameterization Trick)

확률적 샘플링 $z \sim \mathcal{N}(\mu, \sigma^2)$ 연산 자체는 미분할 수 없어 역전파가 끊긴다. 이를 해결하기 위해 표준 정규 노이즈 $\epsilon \sim \mathcal{N}(0, I)$를 외부에서 주입하고 다음과 같이 계산한다.

$$z = \mu + \sigma \odot \epsilon, \quad \sigma = \exp\left(\frac{1}{2} \log \sigma^2\right)$$

이제 $\mu$와 $\log \sigma^2$에 대해 일반적인 덧셈·곱셈 연산만 남으므로 Autograd가 정상적으로 기울기를 전달한다.

### ELBO 손실 함수

VAE의 목적 함수(음의 ELBO)는 두 항의 합이다.

$$\mathcal{L}_{\text{VAE}} = \underbrace{\text{Recon}(x, \hat{x})}_{\text{복원 오차 (BCE/MSE)}} + \beta \cdot \underbrace{D_{\text{KL}}\big(\mathcal{N}(\mu, \sigma^2) \,\|\, \mathcal{N}(0, I)\big)}_{\text{KL 발산 정규화}}$$

닫힌 해(closed form)로 KL 발산은 다음과 같이 계산된다.

$$D_{\text{KL}} = -\frac{1}{2} \sum_{j=1}^{d} \left(1 + \log \sigma_j^2 - \mu_j^2 - \sigma_j^2\right)$$

```mermaid
flowchart LR
    X["입력 x (1×28×28)"] --> E["Encoder CNN"]
    E --> MU["μ (평균)"]
    E --> LV["log σ² (로그 분산)"]
    EPS["ε ~ N(0, I)"] --> Z["z = μ + σ ⊙ ε"]
    MU --> Z
    LV --> Z
    Z --> D["Decoder ConvTranspose2d"]
    D --> XHAT["복원 x̂ (1×28×28)"]
```

---

## 13.3 PyTorch로 Conv VAE 직접 구현하기

28×28 흑백 이미지(MNIST / Fashion-MNIST)를 생성할 수 있는 경량 합성곱 VAE를 구현해 보자.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import DataLoader
from torchvision import datasets, transforms


class ConvVAE(nn.Module):
    def __init__(self, latent_dim: int = 16) -> None:
        super().__init__()
        self.latent_dim = latent_dim

        # Encoder: (B, 1, 28, 28) -> (B, 64, 7, 7)
        self.encoder = nn.Sequential(
            nn.Conv2d(1, 32, kernel_size=3, stride=2, padding=1),
            nn.SiLU(),
            nn.Conv2d(32, 64, kernel_size=3, stride=2, padding=1),
            nn.SiLU(),
            nn.Flatten(),
        )
        self.fc_mu = nn.Linear(64 * 7 * 7, latent_dim)
        self.fc_logvar = nn.Linear(64 * 7 * 7, latent_dim)

        # Decoder: latent_dim -> (B, 64, 7, 7) -> (B, 1, 28, 28)
        self.fc_dec = nn.Linear(latent_dim, 64 * 7 * 7)
        self.decoder = nn.Sequential(
            nn.ConvTranspose2d(64, 32, kernel_size=4, stride=2, padding=1),
            nn.SiLU(),
            nn.ConvTranspose2d(32, 1, kernel_size=4, stride=2, padding=1),
        )

    def encode(self, x: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor]:
        h = self.encoder(x)
        return self.fc_mu(h), self.fc_logvar(h)

    def reparameterize(self, mu: torch.Tensor, logvar: torch.Tensor) -> torch.Tensor:
        std = torch.exp(0.5 * logvar)
        eps = torch.randn_like(std)
        return mu + eps * std

    def decode(self, z: torch.Tensor) -> torch.Tensor:
        h = self.fc_dec(z).view(-1, 64, 7, 7)
        return self.decoder(h)  # logits 반환 (BCEWithLogitsLoss 호환)

    def forward(
        self, x: torch.Tensor
    ) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
        mu, logvar = self.encode(x)
        z = self.reparameterize(mu, logvar)
        logits = self.decode(z)
        return logits, mu, logvar


def vae_loss(
    logits: torch.Tensor,
    x: torch.Tensor,
    mu: torch.Tensor,
    logvar: torch.Tensor,
    beta: float = 1.0,
) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    # 픽셀별 합을 배치 평균으로 정규화
    recon = F.binary_cross_entropy_with_logits(logits, x, reduction="sum") / x.size(0)
    kl = -0.5 * torch.sum(1 + logvar - mu.pow(2) - logvar.exp()) / x.size(0)
    return recon + beta * kl, recon, kl


def train_vae(epochs: int = 10, batch_size: int = 128, lr: float = 1e-3) -> ConvVAE:
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    transform = transforms.ToTensor()  # [0, 1] 범위 유지 (BCE 손실과 일치)
    train_ds = datasets.FashionMNIST("./data", train=True, download=True, transform=transform)
    loader = DataLoader(train_ds, batch_size=batch_size, shuffle=True, num_workers=2)

    model = ConvVAE(latent_dim=16).to(device)
    optimizer = torch.optim.AdamW(model.parameters(), lr=lr)

    for epoch in range(1, epochs + 1):
        model.train()
        total_recon = total_kl = 0.0
        for x, _ in loader:
            x = x.to(device)
            optimizer.zero_grad(set_to_none=True)
            logits, mu, logvar = model(x)
            loss, recon, kl = vae_loss(logits, x, mu, logvar, beta=1.0)
            loss.backward()
            optimizer.step()
            total_recon += recon.item()
            total_kl += kl.item()

        n = len(loader)
        print(
            f"[Epoch {epoch:02d}/{epochs}] "
            f"recon={total_recon/n:.2f} | kl={total_kl/n:.2f} | total={(total_recon+total_kl)/n:.2f}"
        )

    return model
```

학습 완료 후 새로운 이미지를 생성하는 것은 표준 정규분포에서 $z$를 뽑아 디코더를 한 번 통과시키면 끝이다.

```python
@torch.no_grad()
def sample_vae(model: ConvVAE, n_samples: int = 16) -> torch.Tensor:
    model.eval()
    device = next(model.parameters()).device
    z = torch.randn(n_samples, model.latent_dim, device=device)
    return torch.sigmoid(model.decode(z))  # shape: (n_samples, 1, 28, 28), [0, 1]
```

> **주의 (후방 붕괴: Posterior Collapse)**
> 디코더가 너무 강력하거나 초기 KL 가중치 $\beta$가 지나치게 크면, 모델이 잠재 변수 $z$를 무시해 버리고 $\text{KL} \approx 0$으로 붕괴할 수 있다. 이 경우 초기 몇 에포크 동안 $\beta$를 0에서 1까지 서서히 올리는 **KL Annealing**이 효과적이다.

---

## 13.4 확산 모델(DDPM)의 직관

VAE가 잠재 공간에서 한 번에 이미지를 만들어낸다면, **DDPM(Denoising Diffusion Probabilistic Model)**은 두 과정으로 나눈다.

1. **순방향 과정(Forward Process, 학습 데이터 준비)**: 원본 이미지 $x_0$에 가우시안 노이즈를 $T$ 스텝(예: 1,000)에 걸쳐 점진적으로 더해 순수 노이즈 $x_T \sim \mathcal{N}(0, I)$로 만든다. 닫힌 식 덕분에 임의의 시점 $t$의 노이즈 이미지를 한 번에 샘플링할 수 있다.
   $$x_t = \sqrt{\bar{\alpha}_t}\, x_0 + \sqrt{1 - \bar{\alpha}_t}\, \epsilon, \qquad \epsilon \sim \mathcal{N}(0, I)$$
2. **역방향 과정(Reverse Process, 생성)**: 신경망 $\epsilon_\theta(x_t, t)$가 노이즈가 섞인 $x_t$와 시점 정보 $t$를 받아 **얼마나 많은 노이즈 $\epsilon$이 추가되었는지 예측**한다.

학습 손실은 놀라울 정도로 단순한 MSE다.

$$\mathcal{L}_{\text{simple}} = \mathbb{E}_{t, x_0, \epsilon} \left[ \left\| \epsilon - \epsilon_\theta\!\left(\sqrt{\bar{\alpha}_t}\, x_0 + \sqrt{1 - \bar{\alpha}_t}\, \epsilon,\; t\right) \right\|^2 \right]$$

```mermaid
flowchart LR
    X0["x₀ (원본 이미지)"] -- "점진적 노이즈 추가 (q)" --> XT["xₜ (노이즈 섞임)"]
    XT -- "T까지 반복" --> XEND["x_T ~ N(0, I)"]
    XEND -- "εθ(xₜ, t) 예측으로 제거" --> X0GEN["x̂₀ (생성 이미지)"]
```

---

## 13.5 최소 기능 DDPM(Minimal DDPM) 구현

핵심 원리를 명확히 보기 위해 28×28 이미지용 경량 DDPM(노이즈 스케줄 + 시간 임베딩 + 미니 UNet + 샘플링)을 작성해 보자.

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F


class DiffusionSchedule:
    """선형 베타 스케줄과 사전 계산된 알파 계수 관리"""

    def __init__(
        self,
        timesteps: int = 200,
        beta_start: float = 1e-4,
        beta_end: float = 0.02,
        device: str | torch.device = "cpu",
    ) -> None:
        self.timesteps = timesteps
        self.betas = torch.linspace(beta_start, beta_end, timesteps, device=device)
        self.alphas = 1.0 - self.betas
        self.alpha_bars = torch.cumprod(self.alphas, dim=0)
        self.sqrt_alpha_bars = torch.sqrt(self.alpha_bars)
        self.sqrt_one_minus_alpha_bars = torch.sqrt(1.0 - self.alpha_bars)

    def q_sample(
        self, x0: torch.Tensor, t: torch.Tensor, noise: torch.Tensor
    ) -> torch.Tensor:
        # shape: (B,) -> (B, 1, 1, 1) 브로드캐스팅
        a = self.sqrt_alpha_bars[t].view(-1, 1, 1, 1)
        b = self.sqrt_one_minus_alpha_bars[t].view(-1, 1, 1, 1)
        return a * x0 + b * noise


class SinusoidalTimeEmbedding(nn.Module):
    def __init__(self, dim: int) -> None:
        super().__init__()
        self.dim = dim

    def forward(self, t: torch.Tensor) -> torch.Tensor:
        half = self.dim // 2
        freqs = torch.exp(
            -math.log(10000) * torch.arange(half, device=t.device) / (half - 1)
        )
        args = t.float().unsqueeze(1) * freqs.unsqueeze(0)
        return torch.cat([torch.sin(args), torch.cos(args)], dim=-1)


class ResBlock(nn.Module):
    def __init__(self, in_ch: int, out_ch: int, time_dim: int) -> None:
        super().__init__()
        self.conv1 = nn.Conv2d(in_ch, out_ch, 3, padding=1)
        self.conv2 = nn.Conv2d(out_ch, out_ch, 3, padding=1)
        self.norm1 = nn.GroupNorm(8, out_ch)
        self.norm2 = nn.GroupNorm(8, out_ch)
        self.time_proj = nn.Linear(time_dim, out_ch)
        self.skip = nn.Conv2d(in_ch, out_ch, 1) if in_ch != out_ch else nn.Identity()

    def forward(self, x: torch.Tensor, t_emb: torch.Tensor) -> torch.Tensor:
        h = F.silu(self.norm1(self.conv1(x)))
        h = h + self.time_proj(F.silu(t_emb)).unsqueeze(-1).unsqueeze(-1)
        h = F.silu(self.norm2(self.conv2(h)))
        return h + self.skip(x)


class TinyUNet(nn.Module):
    """28x28 흑백 이미지용 경량 노이즈 예측 UNet"""

    def __init__(self, base_ch: int = 32, time_dim: int = 128) -> None:
        super().__init__()
        self.time_mlp = nn.Sequential(
            SinusoidalTimeEmbedding(time_dim),
            nn.Linear(time_dim, time_dim),
            nn.SiLU(),
        )
        self.down1 = ResBlock(1, base_ch, time_dim)
        self.pool = nn.MaxPool2d(2)
        self.down2 = ResBlock(base_ch, base_ch * 2, time_dim)
        self.mid = ResBlock(base_ch * 2, base_ch * 2, time_dim)
        self.up = nn.Upsample(scale_factor=2, mode="nearest")
        self.up1 = ResBlock(base_ch * 2 + base_ch, base_ch, time_dim)
        self.out_conv = nn.Conv2d(base_ch, 1, 1)

    def forward(self, x: torch.Tensor, t: torch.Tensor) -> torch.Tensor:
        t_emb = self.time_mlp(t)
        h1 = self.down1(x, t_emb)                 # (B, 32, 28, 28)
        h2 = self.down2(self.pool(h1), t_emb)     # (B, 64, 14, 14)
        hm = self.mid(h2, t_emb)                  # (B, 64, 14, 14)
        hu = torch.cat([self.up(hm), h1], dim=1)  # 스킵 연결 (B, 96, 28, 28)
        return self.out_conv(self.up1(hu, t_emb)) # 예측 노이즈 ε̂
```

### 학습 스텝과 역방향 샘플링 루프

DDPM 학습 시에는 입력 이미지를 **[-1, 1]** 범위로 정규화한다(표준 정규 노이즈와 스케일을 맞추기 위함).

```python
def ddpm_train_step(
    model: nn.Module,
    schedule: DiffusionSchedule,
    x0: torch.Tensor,
    optimizer: torch.optim.Optimizer,
) -> float:
    model.train()
    B = x0.size(0)
    t = torch.randint(0, schedule.timesteps, (B,), device=x0.device)
    noise = torch.randn_like(x0)
    x_t = schedule.q_sample(x0, t, noise)

    pred_noise = model(x_t, t)
    loss = F.mse_loss(pred_noise, noise)

    optimizer.zero_grad(set_to_none=True)
    loss.backward()
    optimizer.step()
    return loss.item()


@torch.no_grad()
def ddpm_sample(
    model: nn.Module,
    schedule: DiffusionSchedule,
    n_samples: int = 16,
    device: str | torch.device = "cpu",
) -> torch.Tensor:
    model.eval()
    x = torch.randn(n_samples, 1, 28, 28, device=device)

    for step in reversed(range(schedule.timesteps)):
        t = torch.full((n_samples,), step, device=device, dtype=torch.long)
        pred_noise = model(x, t)

        beta_t = schedule.betas[step]
        alpha_t = schedule.alphas[step]
        alpha_bar_t = schedule.alpha_bars[step]

        # 평균 복원: (x_t - (beta_t / sqrt(1 - alpha_bar_t)) * pred_noise) / sqrt(alpha_t)
        coef = beta_t / torch.sqrt(1.0 - alpha_bar_t)
        mean = (x - coef * pred_noise) / torch.sqrt(alpha_t)

        if step > 0:
            x = mean + torch.sqrt(beta_t) * torch.randn_like(x)
        else:
            x = mean

    # [-1, 1] -> [0, 1] 변환 및 안전 클리핑
    return x.clamp(-1.0, 1.0).mul(0.5).add(0.5)
```

실행 확인용 스모크 테스트:

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
sched = DiffusionSchedule(timesteps=200, device=device)
unet = TinyUNet().to(device)
opt = torch.optim.AdamW(unet.parameters(), lr=2e-4)

fake_batch = torch.randn(8, 1, 28, 28, device=device).clamp(-1, 1)
loss_val = ddpm_train_step(unet, sched, fake_batch, opt)
samples = ddpm_sample(unet, sched, n_samples=4, device=device)
print(f"step_loss={loss_val:.4f}, samples_shape={tuple(samples.shape)}")
```

출력 예시:

```text
step_loss=1.0842, samples_shape=(4, 1, 28, 28)
```

---

## 13.6 실무 팁과 체크리스트

- **잠재 확산(Latent Diffusion)**: 실제 Stable Diffusion 같은 대형 모델은 픽셀 공간(예: 512×512×3)이 아니라 **사전 학습된 VAE 인코더의 압축된 잠재 공간(예: 64×64×4)**에서 Diffusion을 수행한다. 이 장에서 배운 VAE와 DDPM이 그대로 결합된 구조다.
- **데이터 정규화 일치**: VAE(BCE)는 `[0, 1]`, DDPM(MSE 노이즈 예측)은 `[-1, 1]` 범위를 사용한다. 출력 활성화와 손실 범위를 어긋나게 두면 학습이 실패한다.
- **추론 가속**: 순수 DDPM은 200~1,000 스텝이 필요해 느리다. 실무에서는 **DDIM**, **DPM-Solver** 등 고속 샘플러를 써서 20~50 스텝으로 품질을 유지한다.
- **EMA(지수이동평균)**: Diffusion 모델의 가중치에 EMA를 적용하면 생성 이미지의 안정성과 선명도가 눈에 띄게 향상된다.

---

## 요약

- VAE는 **재매개변수화 트릭**($z = \mu + \sigma \odot \epsilon$)으로 미분 가능성을 확보하고, **복원 손실 + KL 발산**으로 정규화된 잠재 공간을 학습한다.
- DDPM은 임의 시점 $t$의 노이즈를 한 번에 주입하는 순방향 식과 **단순 MSE 노이즈 예측 손실**만으로 안정적인 고품질 생성을 달성한다.
- UNet의 스킵 연결과 `SinusoidalTimeEmbedding`은 시점 정보와 공간 해상도를 동시에 보존한다.
- 최신 생성 모델(Latent Diffusion)은 **VAE의 공간 압축 + Diffusion의 반복 정제**라는 두 기술의 결합이다.

---

## 연습문제

1. `ConvVAE`의 `latent_dim=2`로 설정해 학습한 뒤, 2차원 격자(`[-2, 2] x [-2, 2]`)의 점들을 디코더에 입력해 잠재 공간 매니폴드(시각화 그리드)를 그려보라.
2. `vae_loss`에서 `beta`를 `0.1`, `1.0`, `4.0`으로 바꾸어 학습하고, 복원 선명도와 무작위 샘플의 다양성이 어떻게 달라지는지 비교하라.
3. 본문의 `DiffusionSchedule`에 **코사인 노이즈 스케줄(Cosine Schedule)**을 추가해 선형 스케줄과 `alpha_bars` 곡선 차이를 비교하라.
4. `TinyUNet`의 학습을 Fashion-MNIST로 15 에포크 수행하고, `ddpm_sample()`로 생성된 16장 이미지를 저장해 VAE 결과와 시각적으로 비교하라.

---

[◀ 이전: 12장. 자연어 처리와 Hugging Face 연동](ch12-자연어처리와HuggingFace연동.md) | [📖 목차](00-목차.md) | [다음: 14장. 혼합 정밀도(AMP)와 torch.compile 최적화 ▶](ch14-혼합정밀도_AMP와torch_compile최적화.md)
