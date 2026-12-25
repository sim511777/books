# 12장. 자연어 처리와 Hugging Face 연동

[◀ 이전: 11장. 어텐션 메커니즘과 Transformer 직접 구현](ch11-어텐션메커니즘과Transformer직접구현.md) | [📖 목차](00-목차.md) | [다음: 13장. 생성 모델 입문: Autoencoder와 Diffusion ▶](ch13-생성모델입문_Autoencoder와Diffusion.md)

---

11장에서 우리는 멀티헤드 셀프 어텐션(Multi-Head Self-Attention)과 Transformer 블록을 PyTorch로 직접 구현해 보았다. 실제 프로젝트에서는 매번 수억 개 파라미터를 가진 언어 모델을 처음부터(from scratch) 학습하는 대신, **사전 학습된 Transformer 모델**을 가져와 자신의 도메인 데이터에 맞게 미세 조정(fine-tuning)한다. 이 생태계의 사실상 표준이 **Hugging Face**다.

이 장에서는 `transformers`, `datasets`, `evaluate` 라이브러리를 PyTorch 2.4+ 워크플로와 매끄럽게 통합하는 방법을 다룬다. 특히 추상화가 높은 `Trainer` API에만 의존하지 않고, **순수 PyTorch 학습 루프**로 텍스트 분류 모델을 파인튜닝하는 구조를 익혀 실무에서의 유연성을 확보한다.

---

## 12.1 Hugging Face 생태계 구성

Hugging Face는 단일 라이브러리가 아니라, 자연어 처리·비전·오디오·멀티모달 작업을 아우르는 모듈형 도구 모음이다.

| 라이브러리 | 핵심 역할 | 주요 API |
|---|---|---|
| `transformers` | 사전 학습 모델 아키텍처, 가중치 로드, 토크나이저, 추론 파이프라인 | `AutoTokenizer`, `AutoModelForSequenceClassification`, `pipeline` |
| `datasets` | Arrow 기반 고속 데이터셋 로드, 전처리, 캐싱, 스트리밍 | `load_dataset`, `Dataset.map`, `DatasetDict` |
| `tokenizers` | Rust 기반 초고속 서브워드 토크나이저(BPE, WordPiece, Unigram) | `AutoTokenizer` 내부 백엔드 |
| `evaluate` | 표준 평가 지표(Accuracy, F1, ROUGE, BLEU 등) 계산 | `evaluate.load` |
| `peft` | LoRA, QLoRA 등 파라미터 효율적 미세 조정(PEFT) | `LoraConfig`, `get_peft_model` |
| `accelerate` | 단일 GPU·멀티 GPU·혼합 정밀도 학습 추상화 | `Accelerator` |

```mermaid
flowchart LR
    A["원본 텍스트 / Hub 데이터셋"] --> B["datasets (Arrow 캐싱)"]
    B --> C["AutoTokenizer (서브워드 + 마스크)"]
    C --> D["DataCollatorWithPadding (동적 패딩)"]
    D --> E["DataLoader (PyTorch 배치)"]
    E --> F["AutoModel (사전 학습 Transformer)"]
    F --> G["PyTorch 학습 루프 / Trainer"]
    G --> H["evaluate (Accuracy / F1)"]
```

실습에 필요한 패키지는 다음과 같이 설치한다(Python 3.12, PyTorch 2.4+ 기준).

```bash
pip install -U torch transformers datasets evaluate scikit-learn accelerate
```

---

## 12.2 서브워드 토크나이징과 `AutoTokenizer`

신경망은 문자열이 아닌 정수 인덱스 시퀀스를 입력받는다. 단어 단위 토크나이징은 미등록 단어(OOV) 문제가 심각하고, 문자 단위는 시퀀스가 너무 길어져 어텐션 비용($O(n^2)$)이 폭증한다. 현대 언어 모델은 이를 절충한 **서브워드(Subword) 토크나이징**을 사용한다.

| 알고리즘 | 대표 모델 | 분할 기준 |
|---|---|---|
| **WordPiece** | BERT, RoBERTa(KLUE), ELECTRA | 우도(likelihood) 증가가 큰 문자 쌍 병합, 접두사 `##` 사용 |
| **BPE (Byte-Pair Encoding)** | GPT 계열, Llama, RoBERTa | 가장 빈도가 높은 바이트/문자 쌍을 반복 병합 |
| **SentencePiece / Unigram** | T5, XLM-RoBERTa, Gemma | 공백까지 기호(`▁`)로 취급해 언어 독립적 처리 |

### `AutoTokenizer`의 핵심 출력 확인

`AutoTokenizer.from_pretrained()`는 모델 설정 파일(`tokenizer_config.json`, `tokenizer.json`)을 읽어 알맞은 Rust 기반 Fast 토크나이저를 자동으로 생성한다.

```python
from transformers import AutoTokenizer

model_name = "klue/roberta-base"
tokenizer = AutoTokenizer.from_pretrained(model_name)

texts = [
    "이 영화는 정말 몰입감이 뛰어나서 시간 가는 줄 몰랐다.",
    "배송이 너무 늦고 포장도 엉망이었어요.",
]

encoded = tokenizer(
    texts,
    padding=True,          # 배치 내 최장 길이에 맞춰 패딩
    truncation=True,       # max_length 초과 시 절단
    max_length=64,
    return_tensors="pt",   # PyTorch 텐서 반환
)

for k, v in encoded.items():
    print(f"{k}: shape={tuple(v.shape)}, dtype={v.dtype}")

print("첫 번째 문장 토큰:", tokenizer.convert_ids_to_tokens(encoded["input_ids"][0]))
print("첫 번째 문장 마스크:", encoded["attention_mask"][0].tolist())
```

실행 결과 예시:

```text
input_ids: shape=(2, 18), dtype=torch.int64
attention_mask: shape=(2, 18), dtype=torch.int64
첫 번째 문장 토큰: ['[CLS]', '이', '영화', '##는', '정말', '몰입', '##감', '##이', '뛰어나', '##서', '시간', '가', '##는', '줄', '몰랐', '##다', '.', '[SEP]']
첫 번째 문장 마스크: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
```

> **주의 (토크나이저별 `token_type_ids` 유무)**
> BERT 계열은 문장 쌍 구분을 위해 `token_type_ids`를 반환하지만, RoBERTa/ELECTRA 일부 모델은 반환하지 않거나 무시한다. 또한 디코더 전용 모델(GPT-2, Llama 등)은 기본적으로 `pad_token`이 설정되어 있지 않은 경우가 많아 배치 패딩 전 `tokenizer.pad_token = tokenizer.eos_token` 설정이 필요하다.

---

## 12.3 `datasets`와 동적 패딩 파이프라인

전체 데이터셋을 미리 최대 길이(예: 512)로 고정 패딩하면 짧은 문장이 많은 배치에서 불필요한 연산이 급증한다. **`DataCollatorWithPadding`**을 사용하면 **배치 단위로 가장 긴 문장까지만 동적 패딩(Dynamic Padding)**을 적용하므로 학습 속도와 VRAM 효율이 크게 개선된다.

```python
from datasets import Dataset, DatasetDict
from transformers import AutoTokenizer, DataCollatorWithPadding
from torch.utils.data import DataLoader

# 예시 데이터셋 구성 (실무에서는 load_dataset("nsmc") 등 Hub/로컬 파일 사용)
train_samples = {
    "text": [
        "품질이 기대 이상으로 훌륭합니다. 재구매 의사 100%입니다.",
        "가성비 좋은 제품이에요. 일상용으로 딱 맞습니다.",
        "설명과 색상이 다르고 마감이 조악해서 실망했습니다.",
        "소음이 너무 심해서 하루 만에 반품 신청했어요.",
        "화면이 선명하고 배터리도 오래가서 만족스럽습니다.",
        "고객 응대가 불친절하고 배송도 지연되었습니다.",
    ],
    "label": [1, 1, 0, 0, 1, 0],
}
val_samples = {
    "text": [
        "전체적으로 완성도가 높고 추천할 만한 상품입니다.",
        "가격 대비 성능이 너무 떨어져 다시 사지 않을 것 같아요.",
    ],
    "label": [1, 0],
}

raw_datasets = DatasetDict(
    {
        "train": Dataset.from_dict(train_samples),
        "validation": Dataset.from_dict(val_samples),
    }
)

model_name = "klue/roberta-base"
tokenizer = AutoTokenizer.from_pretrained(model_name)


def tokenize_fn(batch: dict[str, list]) -> dict[str, list]:
    # 여기서는 패딩하지 않고 절단만 수행 (배치 단위 동적 패딩 활용)
    return tokenizer(batch["text"], truncation=True, max_length=128)


tokenized_datasets = raw_datasets.map(
    tokenize_fn,
    batched=True,
    remove_columns=["text"],  # 원문 컬럼 제거 → 텐서 변환 에러 방지
)
tokenized_datasets = tokenized_datasets.rename_column("label", "labels")

data_collator = DataCollatorWithPadding(tokenizer=tokenizer, return_tensors="pt")

train_loader = DataLoader(
    tokenized_datasets["train"],
    batch_size=4,
    shuffle=True,
    collate_fn=data_collator,
)
val_loader = DataLoader(
    tokenized_datasets["validation"],
    batch_size=4,
    shuffle=False,
    collate_fn=data_collator,
)

batch = next(iter(train_loader))
print({k: tuple(v.shape) for k, v in batch.items()})
```

출력 예시:

```text
{'labels': (4,), 'input_ids': (4, 19), 'attention_mask': (4, 19)}
```

> **팁 (`remove_columns`와 `labels` 컬럼명)**
> Hugging Face 모델의 `forward()`는 정답 텐서 인자 이름으로 `labels`를 기대한다. `DataCollatorWithPadding`은 문자열 컬럼이 남아 있으면 텐서로 변환하다 오류를 내므로, 토크나이징 후 반드시 원문 컬럼을 제거하고 `label`을 `labels`로 변경하자.

---

## 12.4 순수 PyTorch 학습 루프로 파인튜닝하기

`AutoModelForSequenceClassification`은 사전 학습된 백본 위에 분류 헤드(Linear + Dropout)를 자동으로 부착한다. `labels`를 함께 전달하면 내부에서 `CrossEntropyLoss`까지 계산해 `outputs.loss`와 `outputs.logits`를 반환한다.

```python
import math
import torch
from transformers import AutoModelForSequenceClassification, get_cosine_schedule_with_warmup
import evaluate

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

model = AutoModelForSequenceClassification.from_pretrained(
    model_name,
    num_labels=2,
    id2label={0: "negative", 1: "positive"},
    label2id={"negative": 0, "positive": 1},
).to(device)

# AdamW는 weight_decay를 bias / LayerNorm에 적용하지 않는 것이 정석
no_decay = ("bias", "LayerNorm.weight")
optimizer_grouped_parameters = [
    {
        "params": [
            p for n, p in model.named_parameters()
            if not any(nd in n for nd in no_decay)
        ],
        "weight_decay": 0.01,
    },
    {
        "params": [
            p for n, p in model.named_parameters()
            if any(nd in n for nd in no_decay)
        ],
        "weight_decay": 0.0,
    },
]

num_epochs = 3
optimizer = torch.optim.AdamW(optimizer_grouped_parameters, lr=2e-5)
total_steps = len(train_loader) * num_epochs
warmup_steps = math.ceil(total_steps * 0.1)
scheduler = get_cosine_schedule_with_warmup(
    optimizer,
    num_warmup_steps=warmup_steps,
    num_training_steps=total_steps,
)

accuracy_metric = evaluate.load("accuracy")
f1_metric = evaluate.load("f1")


@torch.no_grad()
def evaluate_model(model: torch.nn.Module, loader: DataLoader) -> dict[str, float]:
    model.eval()
    total_loss = 0.0
    for batch in loader:
        batch = {k: v.to(device) for k, v in batch.items()}
        outputs = model(**batch)
        total_loss += outputs.loss.item()
        preds = outputs.logits.argmax(dim=-1)
        accuracy_metric.add_batch(predictions=preds, references=batch["labels"])
        f1_metric.add_batch(predictions=preds, references=batch["labels"])

    acc = accuracy_metric.compute()["accuracy"]
    f1 = f1_metric.compute(average="macro")["f1"]
    return {"val_loss": total_loss / max(len(loader), 1), "accuracy": acc, "f1": f1}


for epoch in range(1, num_epochs + 1):
    model.train()
    running_loss = 0.0

    for batch in train_loader:
        batch = {k: v.to(device) for k, v in batch.items()}
        optimizer.zero_grad(set_to_none=True)

        outputs = model(**batch)
        loss = outputs.loss
        loss.backward()

        # 기울기 폭주 방지 (Transformer 파인튜닝 표준 관행)
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()
        scheduler.step()

        running_loss += loss.item()

    avg_train_loss = running_loss / len(train_loader)
    metrics = evaluate_model(model, val_loader)
    print(
        f"[Epoch {epoch}/{num_epochs}] "
        f"train_loss={avg_train_loss:.4f} | "
        f"val_loss={metrics['val_loss']:.4f} | "
        f"acc={metrics['accuracy']:.4f} | f1={metrics['f1']:.4f}"
    )
```

> **참고 (파인튜닝 학습률과 워밍업)**
> 사전 학습된 Transformer는 이미 정교한 표현 공간을 학습했기 때문에 `1e-3` 같은 큰 학습률을 쓰면 기존 지식이 붕괴한다(Catastrophic Forgetting). 일반적으로 **`1e-5` ~ `5e-5`** 범위의 작은 학습률과 **전체 스텝의 5~10% 워밍업**을 사용한다.

### 저장 및 추론 (`save_pretrained`와 `pipeline`)

학습이 끝난 모델과 토크나이저는 항상 **같은 디렉터리**에 함께 저장해야 재현 가능한 추론 파이프라인을 만들 수 있다.

```python
from transformers import pipeline

save_dir = "./checkpoints/klue-roberta-sentiment"
model.save_pretrained(save_dir)       # 기본적으로 model.safetensors 생성
tokenizer.save_pretrained(save_dir)

clf = pipeline(
    task="text-classification",
    model=save_dir,
    tokenizer=save_dir,
    device=0 if torch.cuda.is_available() else -1,
)

results = clf([
    "기대한 것보다 훨씬 튼튼하고 디자인도 깔끔해요!",
    "사용한 지 이틀 만에 고장 나서 정말 화가 납니다.",
])
print(results)
```

출력 예시:

```text
[{'label': 'positive', 'score': 0.9642}, {'label': 'negative', 'score': 0.9518}]
```

---

## 12.5 `Trainer` API와 순수 PyTorch 루프 비교

Hugging Face는 학습 루프를 캡슐화한 `Trainer` 클래스를 제공한다. 두 방식의 장단점을 이해하고 상황에 맞게 선택하자.

| 비교 항목 | 순수 PyTorch 학습 루프 | `Trainer` / `TrainingArguments` |
|---|---|---|
| **코드 제어력** | 매우 높음 (커스텀 손실, 멀티태스크, 복합 배치 등) | 제한적 (서브클래싱 필요) |
| **디버깅 편의성** | 직관적 (어디서든 브레이크포인트/로깅) | 내부 콜백·래퍼 추적이 필요 |
| **보일러플레이트** | 상대적으로 많음 | 매우 적음 (빠른 프로토타이핑) |
| **분산/혼합정밀도** | 직접 `AMP`/`DDP` 구성(14~15장) | 인자(`bf16=True` 등)로 즉시 활성화 |
| **추천 상황** | 연구, 커스텀 아키텍처, 프로덕션 표준화 | 표준 NLP 벤치마크, 빠른 검증 |

---

## 12.6 대형 모델을 위한 LoRA(PEFT) 맛보기

파라미터가 수억~수십억 개 이상인 모델을 전체 파인튜닝(Full Fine-tuning)하면 VRAM 부족에 부딪히기 쉽다. **LoRA(Low-Rank Adaptation)**는 원본 가중치 $W \in \mathbb{R}^{d \times k}$를 동결(freeze)하고, 작은 저랭크 행렬 $A \in \mathbb{R}^{r \times k}, B \in \mathbb{R}^{d \times r}$ ($r \ll \min(d,k)$)만 학습해 $W' = W + BA$로 근사한다.

```python
# pip install peft
from peft import LoraConfig, get_peft_model, TaskType

lora_config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    r=8,
    lora_alpha=16,
    lora_dropout=0.1,
    target_modules=["query", "value"],  # Transformer 어텐션 투영층에만 적용
)

peft_model = get_peft_model(model, lora_config)
peft_model.print_trainable_parameters()
```

출력 예시:

```text
trainable params: 296,450 || all params: 110,916,098 || trainable%: 0.2673
```

전체 파라미터의 약 **0.27%**만 학습하면서도 분류 성능은 전체 파인튜닝에 근접하는 경우가 많다.

---

## 12.7 실무 함정과 체크리스트

1. **토크나이저 불일치**: 학습 시 사용한 모델과 다른 토크나이저로 추론하면 어휘 ID가 완전히 어긋나 무작위 예측이 나온다. 모델·토크나이저를 항상 쌍으로 저장하자.
2. **`tokenizers` 병렬화 경고**: `DataLoader(num_workers > 0)`와 Fast 토크나이저가 동시에 포크되면 `TOKENIZERS_PARALLELISM` 경고가 발생할 수 있다. 필요 시 환경 변수 `TOKENIZERS_PARALLELISM=false`를 지정한다.
3. **긴 문서 절단 손실**: BERT/RoBERTa 계열은 최대 길이가 512 토큰이다. 긴 문서는 단순 절단 대신 슬라이딩 윈도우(chunking) 또는 롱컨텍스트 모델 사용을 검토하자.
4. **평가 시 `model.eval()` 누락**: 드롭아웃이 켜진 채 평가하면 매번 점수가 달라지고 성능이 과소평가된다.

---

## 요약

- Hugging Face의 `transformers`, `datasets`, `evaluate` 조합은 사전 학습 Transformer 기반 NLP 파이프라인의 표준이다.
- `DataCollatorWithPadding`을 활용한 **동적 패딩**은 고정 패딩 대비 연산량과 메모리를 크게 절약한다.
- 순수 PyTorch 학습 루프는 `AdamW`(bias/LayerNorm 제외 `weight_decay`), 코사인 워밍업 스케줄러, `clip_grad_norm_` 조합으로 안정적인 파인튜닝을 수행한다.
- `save_pretrained()`로 모델(`safetensors`)과 토크나이저를 함께 저장하면 `pipeline`으로 즉시 추론할 수 있다.
- 메모리 제약이 큰 환경에서는 LoRA(PEFT)로 학습 파라미터를 1% 미만으로 줄일 수 있다.

---

## 연습문제

1. `klue/roberta-base` 대신 `beomi/KcELECTRA-base-v2022` 또는 `distilbert-base-multilingual-cased`를 사용해 동일한 토크나이징 스크립트를 실행하고, 한국어 리뷰 문장에 대한 토큰 분할 결과와 시퀀스 길이를 비교해 보라.
2. 본문 예제에서 `DataCollatorWithPadding` 없이 `padding="max_length", max_length=128`로 고정 패딩했을 때와 배치 크기·학습 시간을 비교해 보라.
3. `load_dataset("klue", "ynat")` (뉴스 토픽 7클래스 분류) 데이터를 연결하고, `num_labels=7`로 확장해 Macro F1을 계산하는 학습 스크립트를 완성하라.
4. `model`에 LoRA(`r=8`, `r=16`)를 적용해 전체 파인튜닝 대비 학습 가능한 파라미터 수, VRAM 사용량, 검증 F1 차이를 표로 정리하라.

---

[◀ 이전: 11장. 어텐션 메커니즘과 Transformer 직접 구현](ch11-어텐션메커니즘과Transformer직접구현.md) | [📖 목차](00-목차.md) | [다음: 13장. 생성 모델 입문: Autoencoder와 Diffusion ▶](ch13-생성모델입문_Autoencoder와Diffusion.md)
