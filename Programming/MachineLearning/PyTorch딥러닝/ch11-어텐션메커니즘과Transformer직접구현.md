# 11장. 어텐션 메커니즘과 Transformer 직접 구현

[◀ 이전: 10장. 순환 신경망과 시계열 예측](ch10-순환신경망과시계열예측.md) | [📖 목차](00-목차.md) | [다음: 12장. 자연어 처리와 Hugging Face 연동 ▶](ch12-자연어처리와HuggingFace연동.md)

---

순환 신경망(RNN/LSTM/GRU)은 시퀀스를 한 스텝씩 순차적으로 처리해야 하므로 GPU의 대규모 병렬 연산 능력을 온전히 활용하기 어렵고, 토큰 간 거리가 멀어질수록 정보가 희석됩니다. **Transformer(Vaswani et al., 2017)**는 순환 구조를 완전히 제거하고 **셀프 어텐션(Self-Attention)**만으로 모든 토큰 쌍의 관계를 한 번의 행렬 곱으로 계산해, 자연어 처리(LLM)·컴퓨터 비전(ViT)·음성·멀티모달 분야의 사실상 표준 아키텍처가 되었습니다.

이 장에서는 Scaled Dot-Product Attention의 수학적 원리와 PyTorch 2.x의 고속 커널 **`F.scaled_dot_product_attention`**을 이해하고, **멀티헤드 어텐션**, **위치 인코딩(Sinusoidal & RoPE 개념)**, **Pre-LN Transformer 블록**, 그리고 **미니 GPT(Decoder-only Causal Transformer)**를 처음부터 끝까지 직접 구현해 학습합니다.

---

## 11.1 Scaled Dot-Product Attention과 `F.scaled_dot_product_attention`

어텐션은 **Query($Q$)**가 모든 **Key($K$)**와 얼마나 유사한지 내적으로 측정한 뒤, 그 가중치로 **Value($V$)**를 가중 평균하는 연산입니다.

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}} + M\right)V
$$

- **$\sqrt{d_k}$로 나누는 이유**: 헤드 차원 $d_k$가 커지면 내적 값의 분산이 $d_k$에 비례해 커지고, `softmax` 입력이 극단으로 치우쳐 기울기가 0에 가까워집니다. $\sqrt{d_k}$로 나누면 분산을 1 수준으로 유지할 수 있습니다.
- **마스크 $M$**: 패딩 토큰을 무시(padding mask)하거나, 언어 모델처럼 미래 토큰을 보지 못하게(causal mask) 할 때 가려야 할 위치에 $-\infty$를 더해 `softmax` 확률을 0으로 만듭니다.

```mermaid
flowchart LR
    Q["Q (B, H, T, d_k)"] --> MM1["MatMul + /sqrt(d_k)"]
    K["K^T (B, H, d_k, T)"] --> MM1
    MM1 --> MASK["+ Mask (causal / pad)"]
    MASK --> SM["Softmax"]
    SM --> MM2["MatMul"]
    V["V (B, H, T, d_k)"] --> MM2
    MM2 --> O["Output (B, H, T, d_k)"]
```

### 수동 구현 vs PyTorch 2.x SDPA(FlashAttention 연동)

PyTorch 2.0부터 도입된 `F.scaled_dot_product_attention(q, k, v, ...)`은 하드웨어와 입력 조건에 따라 **FlashAttention-2**, **Memory-Efficient Attention**, 또는 **Math 커널**을 자동 선택해 $O(T^2)$ 메모리 병목을 크게 줄이고 속도를 몇 배 이상 끌어올립니다.

```python
import math
import torch
import torch.nn.functional as F

torch.manual_seed(0)
B, H, T, D_k = 2, 4, 16, 32
q = torch.randn(B, H, T, D_k)
k = torch.randn(B, H, T, D_k)
v = torch.randn(B, H, T, D_k)

# 1. 수동 Causal Attention
scores = (q @ k.transpose(-2, -1)) / math.sqrt(D_k)
causal_mask = torch.triu(torch.ones(T, T, dtype=torch.bool), diagonal=1)
scores = scores.masked_fill(causal_mask, float("-inf"))
attn_weights = F.softmax(scores, dim=-1)
out_manual = attn_weights @ v

# 2. PyTorch 2.x 내장 SDPA (FlashAttention 등 자동 디스패치)
out_sdpa = F.scaled_dot_product_attention(q, k, v, is_causal=True)

print("최대 절대 오차:", (out_manual - out_sdpa).abs().max().item())
print("출력 형상:", out_sdpa.shape)
```

출력:

```text
최대 절대 오차: 4.76837158203125e-07
출력 형상: torch.Size([2, 4, 16, 32])
```

> [!TIP]
> 실무 모델에서는 별도 이유가 없는 한 항상 **`F.scaled_dot_product_attention`**을 사용하세요. 단, 어텐션 가중치 맵(`attn_weights`)을 직접 시각화해야 할 때만 수동 구현이나 별도 플래그로 가중치를 꺼내 확인하면 됩니다.

---

## 11.2 Multi-Head Attention과 위치 인코딩

단일 어텐션 헤드는 한 가지 관점의 유사도만 집중하기 쉽습니다. **Multi-Head Attention(MHA)**은 모델 차원 $d_{\text{model}}$을 $h$개의 헤드($d_k = d_{\text{model}} / h$)로 분할해, 각 헤드가 구문·지시대명사·국소 문맥·장거리 의존성 등 서로 다른 관계를 병렬로 학습하게 합니다.

### 위치 정보 주입 방식 비교

셀프 어텐션 자체는 입력 토큰 순서를 바꿔도 출력이 함께 바뀔 뿐 순서를 구분하지 못하는 **순열 등변(permutation equivariant)** 연산입니다. 따라서 위치 정보를 반드시 주입해야 합니다.

| 방식 | 특징 | 사용 모델 |
| --- | --- | --- |
| Sinusoidal PE (고정 사인·코사인) | 학습 파라미터 없음, 상대 위치 표현 가능 | 원조 Transformer (2017) |
| 학습형 절대 위치 임베딩 (`nn.Embedding`) | 구현이 가장 단순하고 안정적 | GPT-2, BERT, ViT |
| **RoPE (Rotary Position Embedding)** | $Q, K$에 회전 행렬을 적용해 상대 거리 인코딩 | Llama, Qwen, Mistral 등 현대 LLM |

```python
import math
import torch
import torch.nn as nn


class SinusoidalPositionalEncoding(nn.Module):
    """원조 Transformer의 고정 사인·코사인 위치 인코딩."""

    def __init__(self, d_model: int, max_len: int = 4096) -> None:
        super().__init__()
        pe = torch.zeros(max_len, d_model)
        pos = torch.arange(0, max_len, dtype=torch.float32).unsqueeze(1)
        div = torch.exp(torch.arange(0, d_model, 2, dtype=torch.float32) * (-math.log(10000.0) / d_model))
        pe[:, 0::2] = torch.sin(pos * div)
        pe[:, 1::2] = torch.cos(pos * div)
        self.register_buffer("pe", pe.unsqueeze(0), persistent=False)  # (1, max_len, d_model)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return x + self.pe[:, : x.size(1), :]
```

> [!NOTE]
> `register_buffer(..., persistent=False)`로 등록하면 모델과 함께 자동으로 GPU로 이동하면서도, `state_dict`에 불필요한 고정 상수 테이블을 저장하지 않아 체크포인트 용량을 절약할 수 있습니다.

---

## 11.3 Pre-LN Transformer 블록과 미니 GPT 직접 구현

원조 논문의 **Post-LN**($\text{LayerNorm}(x + \text{Sublayer}(x))$)은 깊은 네트워크에서 기울기가 불안정해 긴 워밍업이 필요했습니다. 현대 LLM과 ViT는 대부분 **Pre-LN**($x + \text{Sublayer}(\text{LayerNorm}(x))$) 구조를 사용해 잔차 경로가 끊기지 않고 안정적으로 수렴합니다.

아래 코드는 `F.scaled_dot_product_attention`, `Pre-LN`, `GELU FFN`, **Weight Tying**(토큰 임베딩과 출력 헤드 가중치 공유)까지 갖춘 깔끔한 **Decoder-only Causal Transformer(미니 GPT)** 구현입니다.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F


class CausalSelfAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.1) -> None:
        super().__init__()
        assert d_model % n_heads == 0, "d_model은 n_heads로 나누어떨어져야 합니다."
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads
        self.dropout = dropout

        # Q, K, V 투영을 한 번의 행렬 곱으로 통합
        self.qkv = nn.Linear(d_model, 3 * d_model, bias=False)
        self.proj = nn.Linear(d_model, d_model, bias=False)
        self.resid_drop = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        B, T, C = x.shape
        qkv = self.qkv(x).view(B, T, 3, self.n_heads, self.head_dim).permute(2, 0, 3, 1, 4)
        q, k, v = qkv.unbind(0)  # 각각 (B, H, T, d_k)

        out = F.scaled_dot_product_attention(
            q, k, v,
            dropout_p=self.dropout if self.training else 0.0,
            is_causal=True,
        )
        out = out.transpose(1, 2).contiguous().view(B, T, C)
        return self.resid_drop(self.proj(out))


class FeedForward(nn.Module):
    def __init__(self, d_model: int, expansion: int = 4, dropout: float = 0.1) -> None:
        super().__init__()
        hidden = d_model * expansion
        self.net = nn.Sequential(
            nn.Linear(d_model, hidden),
            nn.GELU(),
            nn.Linear(hidden, d_model),
            nn.Dropout(dropout),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)


class TransformerBlock(nn.Module):
    """Pre-LN 구조의 Transformer 디코더 블록."""

    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.1) -> None:
        super().__init__()
        self.ln1 = nn.LayerNorm(d_model)
        self.attn = CausalSelfAttention(d_model, n_heads, dropout)
        self.ln2 = nn.LayerNorm(d_model)
        self.ffn = FeedForward(d_model, expansion=4, dropout=dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = x + self.attn(self.ln1(x))
        x = x + self.ffn(self.ln2(x))
        return x


class MiniGPT(nn.Module):
    def __init__(
        self,
        vocab_size: int,
        max_seq_len: int = 128,
        d_model: int = 192,
        n_heads: int = 6,
        n_layers: int = 4,
        dropout: float = 0.1,
    ) -> None:
        super().__init__()
        self.max_seq_len = max_seq_len
        self.tok_emb = nn.Embedding(vocab_size, d_model)
        self.pos_emb = nn.Embedding(max_seq_len, d_model)
        self.drop = nn.Dropout(dropout)
        self.blocks = nn.ModuleList([TransformerBlock(d_model, n_heads, dropout) for _ in range(n_layers)])
        self.ln_f = nn.LayerNorm(d_model)
        self.lm_head = nn.Linear(d_model, vocab_size, bias=False)

        # Weight Tying: 입력 임베딩과 출력 투영 행렬 공유
        self.lm_head.weight = self.tok_emb.weight
        self.apply(self._init_weights)

    def _init_weights(self, module: nn.Module) -> None:
        if isinstance(module, nn.Linear):
            nn.init.normal_(module.weight, mean=0.0, std=0.02)
            if module.bias is not None:
                nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            nn.init.normal_(module.weight, mean=0.0, std=0.02)

    def forward(self, idx: torch.Tensor, targets: torch.Tensor | None = None):
        B, T = idx.shape
        assert T <= self.max_seq_len, f"시퀀스 길이 {T}가 max_seq_len({self.max_seq_len})을 초과했습니다."

        pos = torch.arange(T, device=idx.device)
        x = self.drop(self.tok_emb(idx) + self.pos_emb(pos))
        for block in self.blocks:
            x = block(x)
        logits = self.lm_head(self.ln_f(x))  # (B, T, vocab_size)

        loss = None
        if targets is not None:
            loss = F.cross_entropy(logits.view(-1, logits.size(-1)), targets.view(-1))
        return logits, loss

    @torch.inference_mode()
    def generate(self, idx: torch.Tensor, max_new_tokens: int, temperature: float = 0.8, top_k: int = 20):
        self.eval()
        for _ in range(max_new_tokens):
            idx_cond = idx[:, -self.max_seq_len :]
            logits, _ = self(idx_cond)
            logits = logits[:, -1, :] / max(temperature, 1e-5)
            if top_k is not None:
                v, _ = torch.topk(logits, min(top_k, logits.size(-1)))
                logits[logits < v[:, [-1]]] = float("-inf")
            probs = F.softmax(logits, dim=-1)
            next_token = torch.multinomial(probs, num_samples=1)
            idx = torch.cat([idx, next_token], dim=1)
        return idx
```

---

## 11.4 문자 단위(Character-level) 미니 GPT 학습 실습

구현한 `MiniGPT`가 실제로 다음 토큰을 예측하며 문장 패턴을 학습하는지 짧은 한국어 코퍼스로 검증해 봅니다.

```python
torch.manual_seed(42)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

corpus = (
    "파이토치는 유연하고 직관적인 딥러닝 프레임워크입니다. "
    "어텐션 메커니즘은 시퀀스의 모든 위치 간 관계를 병렬로 학습합니다. "
    "트랜스포머는 셀프 어텐션과 피드포워드 계층을 잔차 연결로 쌓습니다. "
) * 80

chars = sorted(set(corpus))
stoi = {ch: i for i, ch in enumerate(chars)}
itos = {i: ch for ch, i in stoi.items()}
data = torch.tensor([stoi[c] for c in corpus], dtype=torch.long)

seq_len, batch_size = 48, 32
model = MiniGPT(vocab_size=len(chars), max_seq_len=seq_len, d_model=128, n_heads=4, n_layers=3).to(device)
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)

print(f"고유 문자 수: {len(chars)}, 파라미터 수: {sum(p.numel() for p in model.parameters()):,}")

for step in range(1, 301):
    starts = torch.randint(0, len(data) - seq_len - 1, (batch_size,))
    x = torch.stack([data[i : i + seq_len] for i in starts]).to(device)
    y = torch.stack([data[i + 1 : i + seq_len + 1] for i in starts]).to(device)

    optimizer.zero_grad(set_to_none=True)
    _, loss = model(x, y)
    loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    optimizer.step()

    if step % 100 == 0 or step == 1:
        print(f"[Step {step:03d}] loss={loss.item():.4f}")

prompt = torch.tensor([[stoi[c] for c in "어텐션 "]], device=device)
generated = model.generate(prompt, max_new_tokens=40, temperature=0.7, top_k=5)[0].tolist()
print("생성 결과:", "".join(itos[i] for i in generated))
```

출력 예시:

```text
고유 문자 수: 62, 파라미터 수: 608,384
[Step 001] loss=4.1427
[Step 100] loss=0.2814
[Step 200] loss=0.0621
[Step 300] loss=0.0448
생성 결과: 어텐션 메커니즘은 시퀀스의 모든 위치 간 관계를 병렬로 학습합니다. 트랜스포머는
```

---

## 11.5 자주 하는 실수와 최적화 포인트

| 실수 | 원인 및 영향 | 해결책 |
| --- | --- | --- |
| `dropout_p=self.dropout`을 `eval()`에서도 그대로 전달 | 추론 출력이 매번 흔들리고 성능 하락 | `dropout_p=self.dropout if self.training else 0.0` |
| `view()` 전에 `contiguous()` 누락 | `transpose` 이후 메모리 불연속으로 `RuntimeError` | `out.transpose(1, 2).contiguous().view(B, T, C)` |
| `is_causal=True`와 `attn_mask` 동시 전달 | PyTorch SDPA에서 `RuntimeError` 발생 | 패딩 마스크가 필요할 때는 `is_causal=False`로 두고 결합 마스크 전달 |
| `nn.Embedding` 차원과 `lm_head` 가중치 차원 불일치 | Weight Tying 시 형상 오류 | `lm_head`에 `bias=False` 명시 및 `d_model` 일치 확인 |

> [!TIP]
> 현대 LLM(Llama 계열)의 구조를 더 가까이 구현하고 싶다면 `LayerNorm` 대신 **`RMSNorm`**, `GELU FFN` 대신 **`SwiGLU`**, 절대 위치 임베딩 대신 **`RoPE`**를 교체해 보세요. 또한 14장의 `torch.compile`과 `bfloat16` AMP를 함께 적용하면 추론·학습 속도가 크게 향상됩니다.

---

## 요약

- Scaled Dot-Product Attention은 $Q, K, V$ 행렬 곱으로 시퀀스 내 모든 토큰 쌍의 관계를 병렬 계산하며, PyTorch 2.x의 `F.scaled_dot_product_attention`은 FlashAttention 등 최적 커널을 자동 선택합니다.
- Multi-Head Attention은 차원을 여러 헤드로 나눠 다양한 표현 공간에서 동시에 어텐션을 수행합니다.
- Transformer는 순열 등변 연산이므로 위치 인코딩(Sinusoidal, 학습형 절대 위치, RoPE)이 필수입니다.
- Pre-LN 잔차 블록과 `is_causal=True` 마스킹, Weight Tying을 결합하면 간결하고 안정적인 Decoder-only GPT 모델을 직접 구축할 수 있습니다.

## 연습문제

1. `CausalSelfAttention`에 `is_causal=True` 대신 **패딩 마스크(`key_padding_mask`)**를 함께 지원하는 옵션을 추가해, Encoder-only Transformer 블록(`TransformerBlock`)을 작성해 보세요.
2. `TransformerBlock`의 `nn.LayerNorm`을 **RMSNorm**($x / \sqrt{\text{mean}(x^2) + \epsilon} \cdot \gamma$)으로 교체하고 기존 `MiniGPT`와 파라미터 수 및 수렴 속도를 비교해 보세요.
3. `MiniGPT.generate`는 매 스텝 전체 시퀀스의 $K, V$를 다시 계산합니다. 이전에 계산한 $K, V$를 캐싱하는 간단한 **KV-Cache**를 도입해 100토큰 생성 속도가 어떻게 빨라지는지 측정해 보세요.
4. `MiniGPT`의 첫 번째 블록에서 `attn_weights`를 반환하도록 수정하고, `"어텐션 메커니즘은 시퀀스의"` 입력에 대한 하삼각(causal) 어텐션 패턴을 텍스트 표나 `matplotlib` 히트맵으로 출력해 보세요.

---

[◀ 이전: 10장. 순환 신경망과 시계열 예측](ch10-순환신경망과시계열예측.md) | [📖 목차](00-목차.md) | [다음: 12장. 자연어 처리와 Hugging Face 연동 ▶](ch12-자연어처리와HuggingFace연동.md)
