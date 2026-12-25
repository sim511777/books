# 15장. 평가(Evaluation)와 RAGAS 지표

[◀ 이전: 14장. 에이전트 패턴과 LangGraph 워크플로](ch14-에이전트패턴과LangGraph워크플로.md) | [📖 목차](00-목차.md) | [다음: 16장. 가드레일, 보안과 프롬프트 인젝션 방어 ▶](ch16-가드레일_보안과프롬프트인젝션방어.md)

---

"청크 크기를 800에서 500으로 줄였더니 느낌상 더 잘 답하는 것 같아요."

RAG 프로젝트에서 가장 위험한 문장입니다. 청킹 전략, 임베딩 모델, 리랭커, 프롬프트, LLM 버전을 바꿀 때마다 5~10개 질문만 눈으로 훑어보는 **Vibe Check**는 한 곳을 고치다 다른 세 곳을 망가뜨리는 회귀(Regression)를 놓치게 만듭니다. 이 장에서는 **검색 계층 지표(Recall@K, MRR, NDCG)** 와 **생성 계층 지표(Faithfulness, Answer Relevancy)**, **RAGAS** 프레임워크, **LLM-as-a-Judge**의 편향 제어 기법까지 체계적인 평가 파이프라인을 구축합니다.

## 15.1 RAG 평가의 3각 구도 (RAG Triad)

RAG 시스템은 크게 **검색기(Retriever)** 와 **생성기(Generator)** 의 결합이므로, 문제가 생겼을 때 어느 계층이 원인인지 분리해 측정해야 합니다.

```mermaid
flowchart TD
    Q["질문 (Question)"] -->|"Context Precision / Recall"| C["검색 컨텍스트 (Contexts)"]
    C -->|"Faithfulness (충실도)"| A["생성 답변 (Answer)"]
    Q -->|"Answer Relevancy (답변 관련성)"| A
```

| 단계 | 핵심 질문 | 대표 지표 | 정답(Ground Truth) 필요 여부 |
| --- | --- | --- | --- |
| **검색 품질** | 정답 문서가 Top-K 안에 들어왔는가? | `Recall@K`, `Hit Rate@K`, `MRR`, `NDCG@K` | 필요 (`relevant_doc_ids`) |
| **검색 정밀도** | 관련 문서가 상위에 몰려 있는가? | `Context Precision`, `Context Recall` | 권장 (Precision은 선택) |
| **생성 충실도** | 답변이 검색된 문서에만 근거했는가? | `Faithfulness` (환각 탐지) | 불필요 |
| **답변 관련성** | 답변이 질문에 군더더기 없이 답했는가? | `Answer Relevancy` | 불필요 |
| **최종 정확도** | 기준 정답과 의미적으로 일치하는가? | `Answer Correctness` / Judge 점수 | 필요 (`ground_truth`) |

## 15.2 골든 데이터셋(Golden Dataset) 설계

좋은 평가의 80%는 데이터셋에서 결정됩니다. 처음부터 1,000개를 만들 필요는 없습니다. **50~100개의 고품질 골든 셋**만 있어도 주요 아키텍처 의사결정을 데이터로 내릴 수 있습니다.

필수 필드 예시 (`eval_dataset.jsonl`):

```json
{
  "id": "hr-001",
  "question": "입사 2년 차 직원의 연차 휴가 최대 이월 일수는 며칠인가요?",
  "ground_truth": "취업규칙 제42조에 따라 사용하지 않은 연차 휴가는 최대 5일까지 다음 해로 이월할 수 있습니다.",
  "relevant_doc_ids": ["policy-hr-v2025-p12"],
  "category": "policy_fact",
  "difficulty": "easy"
}
```

데이터셋 구성 시 반드시 포함해야 할 4가지 유형:

1. **단순 사실 조회 (40%)**: 규정, 수치, 날짜, API 파라미터
2. **복합/다중 홉 질문 (25%)**: 두 개 이상의 문서를 종합해야 답할 수 있는 질문
3. **모호·구어체 질문 (20%)**: 실제 사용자 로그에서 추출한 표현
4. **답변 불가 질문 (15%)**: 사내 문서에 없는 내용 ("거절/모름" 능력을 검증)

## 15.3 검색 계층 정량 지표 직접 구현 (Recall@K, MRR, NDCG@K)

검색 지표는 LLM 호출 없이 빠르고 100% 결정론적으로 계산할 수 있어 CI(지속적 통합)마다 돌리기 최적입니다.

```python
# retrieval_metrics.py
import math
from dataclasses import dataclass


@dataclass
class RetrievalSample:
    query_id: str
    retrieved_ids: list[str]
    relevant_ids: set[str]


def hit_rate_at_k(sample: RetrievalSample, k: int) -> float:
    return 1.0 if any(d in sample.relevant_ids for d in sample.retrieved_ids[:k]) else 0.0


def recall_at_k(sample: RetrievalSample, k: int) -> float:
    if not sample.relevant_ids:
        return 0.0
    hits = sum(1 for d in sample.retrieved_ids[:k] if d in sample.relevant_ids)
    return hits / len(sample.relevant_ids)


def mrr_at_k(sample: RetrievalSample, k: int) -> float:
    for rank, doc_id in enumerate(sample.retrieved_ids[:k], start=1):
        if doc_id in sample.relevant_ids:
            return 1.0 / rank
    return 0.0


def ndcg_at_k(sample: RetrievalSample, k: int) -> float:
    dcg = 0.0
    for rank, doc_id in enumerate(sample.retrieved_ids[:k], start=1):
        if doc_id in sample.relevant_ids:
            dcg += 1.0 / math.log2(rank + 1)

    ideal_hits = min(len(sample.relevant_ids), k)
    idcg = sum(1.0 / math.log2(rank + 1) for rank in range(1, ideal_hits + 1))
    return dcg / idcg if idcg > 0 else 0.0


def evaluate_retrieval(samples: list[RetrievalSample], k: int = 5) -> dict[str, float]:
    n = len(samples)
    if n == 0:
        return {}
    return {
        f"hit_rate@{k}": round(sum(hit_rate_at_k(s, k) for s in samples) / n, 4),
        f"recall@{k}": round(sum(recall_at_k(s, k) for s in samples) / n, 4),
        f"mrr@{k}": round(sum(mrr_at_k(s, k) for s in samples) / n, 4),
        f"ndcg@{k}": round(sum(ndcg_at_k(s, k) for s in samples) / n, 4),
    }


if __name__ == "__main__":
    samples = [
        RetrievalSample("q1", ["d3", "d1", "d4", "d5", "d2"], {"d1", "d2"}),
        RetrievalSample("q2", ["d9", "d8", "d7", "d6", "d5"], {"d9"}),
        RetrievalSample("q3", ["d1", "d2", "d3", "d4", "d5"], {"d99"}),
    ]
    print(evaluate_retrieval(samples, k=5))
```

실행 결과:

```python
{'hit_rate@5': 0.6667, 'recall@5': 0.6667, 'mrr@5': 0.5, 'ndcg@5': 0.5453}
```

해석 팁: `Recall@5`는 높은데 `MRR@5`가 낮다면 "정답 문서를 찾긴 했지만 순위가 4~5위로 밀렸다"는 뜻이므로 **리랭커(11장)** 도입이 가장 큰 효과를 냅니다. 반대로 `Recall@10` 자체가 낮다면 **청킹(9장), 임베딩 모델(7장), 쿼리 변환(12장)** 부터 개선해야 합니다.

## 15.4 LLM-as-a-Judge: Faithfulness와 Answer Relevancy 직접 구현

**Faithfulness(충실도)** 는 답변을 개별 사실 주장(Claims)으로 분해한 뒤, 각 주장이 검색된 컨텍스트로 뒷받침되는 비율(`뒷받침된 주장 수 / 전체 주장 수`)을 계산합니다.

```python
# llm_judge.py
from pydantic import BaseModel, Field
from openai import OpenAI

client = OpenAI()


class ClaimList(BaseModel):
    claims: list[str] = Field(description="답변에서 추출한 검증 가능한 원자적 사실 주장 목록")


class ClaimVerdict(BaseModel):
    claim: str
    supported: bool = Field(description="주어진 컨텍스트만으로 명확히 참이라고 입증되면 True")
    evidence: str = Field(description="근거 문장 또는 부족한 이유 한 줄")


class FaithfulnessReport(BaseModel):
    verdicts: list[ClaimVerdict]


def score_faithfulness(answer: str, contexts: list[str], judge_model: str = "gpt-4o-mini") -> dict:
    # 1단계: 답변을 원자적 주장(Atomic Claims)으로 분해
    claims_resp = client.beta.chat.completions.parse(
        model=judge_model,
        temperature=0.0,
        messages=[
            {
                "role": "system",
                "content": "답변 문장에서 독립적으로 참/거짓을 검증할 수 있는 짧은 사실 주장만 추출하세요.",
            },
            {"role": "user", "content": answer},
        ],
        response_format=ClaimList,
    )
    claims = claims_resp.choices[0].message.parsed.claims if claims_resp.choices[0].message.parsed else []
    if not claims:
        return {"score": 1.0, "total_claims": 0, "unsupported": []}

    # 2단계: 컨텍스트 기반 사실 검증
    context_block = "\n\n".join(f"[문서 {i+1}]\n{c}" for i, c in enumerate(contexts))
    claims_block = "\n".join(f"- {c}" for c in claims)

    verdict_resp = client.beta.chat.completions.parse(
        model=judge_model,
        temperature=0.0,
        messages=[
            {
                "role": "system",
                "content": (
                    "당신은 엄격한 사실 검증가입니다. 오직 제공된 [컨텍스트]에 명시된 정보만으로 "
                    "각 주장이 뒷받침되는지 판정하세요. 외부 상식이나 추측을 사용하지 마세요."
                ),
            },
            {
                "role": "user",
                "content": f"[컨텍스트]\n{context_block}\n\n[검증할 주장]\n{claims_block}",
            },
        ],
        response_format=FaithfulnessReport,
    )
    verdicts = verdict_resp.choices[0].message.parsed.verdicts
    supported_count = sum(1 for v in verdicts if v.supported)
    unsupported = [v.model_dump() for v in verdicts if not v.supported]

    return {
        "score": round(supported_count / len(verdicts), 4),
        "total_claims": len(verdicts),
        "unsupported": unsupported,
    }
```

### LLM-as-a-Judge의 대표적인 3가지 편향과 완화법

1. **위치 편향(Position Bias)**: A/B 비교 시 첫 번째로 제시된 답변에 더 높은 점수를 주는 경향 → **순서를 뒤집어 두 번 평가(Swap Test)** 하고 결과가 다르면 무승부 처리합니다.
2. **길이 편향(Verbosity Bias)**: 짧고 정확한 답변보다 길고 미사여구가 많은 답변을 선호 → 루브릭에 "불필요한 중복은 감점"을 명시합니다.
3. **자기 선호 편향(Self-Enhancement Bias)**: 생성 모델과 같은 모델이 평가할 때 점수가 후해짐 → 가능하면 **생성 모델과 다른 계열/상위 모델**을 Judge로 사용하고, 20~30건은 사람 평가와 일치도(Cohen's Kappa 등)를 확인합니다.

## 15.5 RAGAS로 일괄 평가 실행하기

직접 구현한 Judge를 매번 유지보수하는 대신, 오픈소스 표준 라이브러리인 **RAGAS**를 사용하면 검증된 프롬프트와 메트릭을 곧바로 활용할 수 있습니다.

```bash
uv add ragas langchain-openai datasets
```

```python
# run_ragas.py
from ragas import EvaluationDataset, SingleTurnSample, evaluate
from ragas.metrics import (
    LLMContextRecall,
    LLMContextPrecisionWithReference,
    Faithfulness,
    ResponseRelevancy,
)
from ragas.llms import LangchainLLMWrapper
from ragas.embeddings import LangchainEmbeddingsWrapper
from langchain_openai import ChatOpenAI, OpenAIEmbeddings

samples = [
    SingleTurnSample(
        user_input="연차 휴가 이월 한도는 며칠인가요?",
        response="취업규칙 제42조에 따라 최대 5일까지 이월할 수 있습니다.",
        retrieved_contexts=[
            "취업규칙 제42조(연차 휴가 이월): 미사용 연차 휴가는 최대 5일까지 익년도로 이월 가능하다.",
            "사내 헬스장 이용 시간은 오전 6시부터 밤 10시까지입니다.",
        ],
        reference="미사용 연차 휴가는 최대 5일까지 다음 해로 이월할 수 있습니다.",
    ),
]

dataset = EvaluationDataset(samples=samples)
evaluator_llm = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o-mini", temperature=0.0))
evaluator_emb = LangchainEmbeddingsWrapper(OpenAIEmbeddings(model="text-embedding-3-small"))

result = evaluate(
    dataset=dataset,
    metrics=[
        LLMContextPrecisionWithReference(),
        LLMContextRecall(),
        Faithfulness(),
        ResponseRelevancy(),
    ],
    llm=evaluator_llm,
    embeddings=evaluator_emb,
)

print(result)
# pandas DataFrame으로 샘플별 실패 원인 분석
df = result.to_pandas()
print(df[["user_input", "faithfulness", "answer_relevancy", "context_recall"]].to_string(index=False))
```

> [!NOTE]
> **운영 지표 해석 가이드**:
> - `faithfulness < 0.85`: 환각이 심각합니다. 시스템 프롬프트의 근거 제한 지시 강화, `temperature=0.0`, 14장의 Self-RAG 검증을 검토하세요.
> - `context_recall < 0.80`: 검색기가 정답을 놓치고 있습니다. 청킹, 임베딩, 하이브리드 검색(11장), 쿼리 변환(12장)을 손보세요.
> - `context_precision < 0.70`: 정답이 있지만 노이즈가 상위권을 차지합니다. 리랭커(11장)와 컨텍스트 압축(12장)이 효과적입니다.

## 15.6 CI/CD 회귀 게이트 연동

평가 스크립트는 노트북에서 한 번 돌리고 끝나면 의미가 없습니다. 주요 프롬프트나 검색 설정 PR(Pull Request)마다 회귀 게이트를 걸어 배포 품질을 지킵니다.

```yaml
# .github/workflows/rag-eval.yml (발췌)
name: RAG Evaluation Gate
on:
  pull_request:
    paths:
      - "app/prompts/**"
      - "app/retrieval/**"
      - "eval/**"

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --frozen
      - name: Run retrieval & faithfulness gate
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: uv run python eval/gate.py --min-recall 0.82 --min-faithfulness 0.88
```

비용 절감을 위해 PR마다 실행하는 **Smoke Gate**는 30~50개 핵심 문항과 결정론적 검색 지표 위주로 빠르게 돌리고, 주간 야간 배치(Nightly)에서 전체 300개 문항 + RAGAS 전체 지표를 실행하는 2단계 전략을 권장합니다.

## 요약

- 느낌(Vibe Check) 대신 **검색 지표(`Recall@K`, `MRR`, `NDCG@K`)** 와 **생성 지표(`Faithfulness`, `Answer Relevancy`)** 로 계층별 문제를 분리 진단합니다.
- 50~100개의 균형 잡힌 **골든 데이터셋**(단순/복합/모호/답변 불가)이 모든 최적화의 기준선입니다.
- **LLM-as-a-Judge**는 위치·길이·자기 선호 편향을 항상 고려하고, 소량 샘플은 사람 평가와 교차 검증해야 합니다.
- **RAGAS**와 **CI/CD 회귀 게이트**를 연결해 프롬프트·청킹·모델 변경 시 품질 하락을 자동으로 차단하세요.

## 연습문제

1. `retrieval_metrics.py`에 `precision_at_k()` 함수를 추가하고, `relevant_ids`가 1개인 경우와 5개인 경우 `Recall@5`와 `Precision@5`가 어떻게 달라지는지 비교하세요.
2. `score_faithfulness()`를 확장해 **답변 불가 질문**에서 모델이 "문서에서 근거를 찾을 수 없습니다"라고 정직하게 거절했을 때 높은 점수를 주는 거절 정확도(Refusal Accuracy) 검증 로직을 추가하세요.
3. A/B 두 RAG 파이프라인의 답변을 비교할 때 **위치 편향(Position Bias)** 을 제거하는 Swap Evaluation 함수를 작성하고, 두 번의 판정이 엇갈리면 `"tie"`를 반환하도록 구현하세요.
4. `eval_dataset.jsonl`의 20개 문항을 준비해 청크 크기 `400` vs `800`으로 각각 인덱싱한 뒤 `Recall@5`, `MRR@5`, `Faithfulness` 비교 표를 만들어 보세요.

---

[◀ 이전: 14장. 에이전트 패턴과 LangGraph 워크플로](ch14-에이전트패턴과LangGraph워크플로.md) | [📖 목차](00-목차.md) | [다음: 16장. 가드레일, 보안과 프롬프트 인젝션 방어 ▶](ch16-가드레일_보안과프롬프트인젝션방어.md)
