# 11장. 고급 RAG: 하이브리드 검색과 리랭킹

[◀ 이전: 10장. RAG 기본 파이프라인 구축](ch10-RAG기본파이프라인구축.md) | [📖 목차](00-목차.md) | [다음: 12장. 쿼리 변환과 컨텍스트 압축 ▶](ch12-쿼리변환과컨텍스트압축.md)

10장에서 만든 기본(Naive) RAG 파이프라인은 일반 개념 질문에는 꽤 잘 동작한다. 하지만 실제 사내 문서나 기술 문서를 넣고 운영해 보면 금세 한계에 부딪힌다.

- 에러 코드 **`ERR_AUTH_403`**, 제품 모델명 **`XR-900`**, API 이름 **`create_order_v2`** 같은 정확한 문자열을 검색하면 밀집(Dense) 임베딩은 비슷한 의미의 다른 문서를 끌어오기 쉽다.
- 반대로 "로그인이 안 되는 권한 오류"처럼 자연어로 표현하면 키워드(Lexical) 검색은 문서에 적힌 **`403 Forbidden`**을 놓친다.
- 벡터 DB가 상위 5개를 가져올 때, 정작 정답이 12위에 숨어 있어 LLM 컨텍스트에 들어가지 못하는 일이 빈번하다.

이 장에서는 실무 RAG 성능을 가장 확실하게 끌어올리는 두 가지 핵심 무기인 **BM25 + Dense 하이브리드 검색(RRF 결합)**과 **Cross-Encoder 리랭킹(Reranking)**을 원리부터 Python 3.12+ 구현까지 다룬다.

---

## 11.1 왜 하이브리드 검색 + 리랭킹인가?

현대 프로덕션 RAG 검색 아키텍처는 대부분 **2단계(Two-Stage Retrieval)** 구조를 채택한다.

```mermaid
flowchart LR
    Q["사용자 질문"] --> D["Dense 벡터 검색 (Top-30)"]
    Q --> S["BM25 키워드 검색 (Top-30)"]
    D --> RRF["RRF 융합 (상위 20~30개 후보)"]
    S --> RRF
    RRF --> CE["Cross-Encoder 리랭커 (정밀 재정렬)"]
    CE --> TOP["최종 Top-5 청크 → LLM"]
```

- **1단계 (리콜 극대화)**: 빠르지만 다소 거친 Dense 검색과 BM25 검색을 병렬 실행해 **정답이 후보군 안에 들어올 확률(Recall@30)**을 최대한 높인다.
- **2단계 (정밀도 극대화)**: 무겁지만 훨씬 정확한 Cross-Encoder 모델로 상위 20~30개 후보만 질문과 쌍으로 비교해 **최종 Top-5의 순위(NDCG / MRR)**를 끌어올린다.

---

## 11.2 BM25 키워드 검색과 한국어 토크나이징

BM25(Best Matching 25)는 TF-IDF를 개선한 고전적이면서도 강력한 확률적 랭킹 알고리즘이다.

- **단어 빈도 포화($k_1$)**: 같은 단어가 5번 나온 문서는 1번 나온 문서보다 중요하지만, 100번 나왔다고 20배 더 중요하지는 않도록 포화시킨다.
- **문서 길이 정규화($b$)**: 긴 문서가 단순히 단어가 많아 유리해지는 편향을 보정한다.

한국어 BM25에서 가장 중요한 포인트는 **토크나이저**다. 단순 공백 분리(`split()`)를 쓰면 `"권한이"`, `"권한을"`, `"권한은"`이 모두 다른 토큰으로 취급돼 재현율이 떨어진다.

| 토크나이징 방식 | 특징 | 적합한 상황 |
|---|---|---|
| **공백/정규식 + n-gram** | 외부 의존성 없음, 에러 코드·식별자(`ERR_403`) 보존 우수 | 경량 서비스, 기술 문서 중심 |
| **형태소 분석기 (`kiwipiepy`)** | 한국어 조사·어미 분리 우수, 속도 준수 | 일반 한국어 문서 검색 |
| **혼합 (형태소 + 원본 영문/코드)** | 의미 단어와 고유 코드 모두 정확히 매칭 | **실무 한국어 기술/사내 RAG 추천** |

```bash
pip install rank-bm25
```

```python
from __future__ import annotations

import re
from rank_bm25 import BM25Okapi


_TOKEN_RE = re.compile(r"[A-Za-z0-9_.-]+|[가-힣]+")


def tokenize_mixed(text: str) -> list[str]:
    """영문/에러 코드/숫자는 원형 유지, 한국어는 기본 토큰 + 2-gram으로 재현율 보완."""
    raw_tokens = _TOKEN_RE.findall(text.lower())
    tokens: list[str] = []
    for tok in raw_tokens:
        tokens.append(tok)
        # 한국어 조사 부착을 완화하기 위한 간단한 2-gram (프로덕션은 kiwipiepy 권장)
        if re.fullmatch(r"[가-힣]{3,}", tok):
            for i in range(len(tok) - 1):
                tokens.append(tok[i : i + 2])
    return tokens


class BM25Retriever:
    def __init__(self, documents: list[dict]) -> None:
        self.documents = documents
        self.corpus_tokens = [tokenize_mixed(d["text"]) for d in documents]
        self.bm25 = BM25Okapi(self.corpus_tokens, k1=1.5, b=0.75)

    def search(self, query: str, top_k: int = 20) -> list[dict]:
        q_tokens = tokenize_mixed(query)
        scores = self.bm25.get_scores(q_tokens)
        ranked_indices = sorted(
            range(len(scores)), key=lambda i: scores[i], reverse=True
        )[:top_k]
        return [
            {
                "id": self.documents[i]["id"],
                "text": self.documents[i]["text"],
                "bm25_score": float(scores[i]),
            }
            for i in ranked_indices
            if scores[i] > 0
        ]
```

> [!TIP]
> 문서가 수십만 건 이상이라면 파이썬 메모리 내 `rank_bm25` 대신 **Elasticsearch/OpenSearch**, **Qdrant Sparse Vectors(BM25/SPLADE)**, **PostgreSQL `pg_search` 또는 `tsvector`**를 사용해 검색 엔진 레벨에서 처리하는 것이 바람직하다.

---

## 11.3 점수 스케일 문제와 RRF(Reciprocal Rank Fusion)

BM25 점수는 `0 ~ 35+`처럼 상한이 없는 반면, 코사인 유사도는 `-1 ~ 1`(보통 `0.2 ~ 0.9`) 범위를 가진다. 두 점수를 그대로 더하면 BM25가 결과를 완전히 지배해 버린다.

이를 가장 우아하고 안정적으로 해결하는 방법이 **RRF(Reciprocal Rank Fusion)**다. RRF는 점수 절대값 대신 **순위(Rank)**만 사용해 두 검색 결과를 결합한다.

$$\text{RRF}(d) = \sum_{r \in R} \frac{w_r}{k + \text{rank}_r(d)}$$

여기서 $k$는 보통 **60**을 사용하며, 상위권 문서가 압도적으로 쏠리는 것을 완화하고 여러 검색기에서 고르게 상위권에 오른 문서를 우대한다.

```python
from __future__ import annotations

from collections import defaultdict


def reciprocal_rank_fusion(
    ranked_lists: list[list[dict]],
    weights: list[float] | None = None,
    k: int = 60,
    top_n: int = 20,
) -> list[dict]:
    """여러 검색기의 순위 리스트를 RRF 점수로 결합."""
    if weights is None:
        weights = [1.0] * len(ranked_lists)
    if len(weights) != len(ranked_lists):
        raise ValueError("weights length must match ranked_lists length")

    rrf_scores: dict[str, float] = defaultdict(float)
    doc_store: dict[str, dict] = {}

    for weight, results in zip(weights, ranked_lists):
        for rank, item in enumerate(results, start=1):
            doc_id = item["id"]
            rrf_scores[doc_id] += weight / (k + rank)
            if doc_id not in doc_store:
                doc_store[doc_id] = dict(item)

    sorted_ids = sorted(rrf_scores, key=lambda d_id: rrf_scores[d_id], reverse=True)
    fused: list[dict] = []
    for doc_id in sorted_ids[:top_n]:
        entry = dict(doc_store[doc_id])
        entry["rrf_score"] = round(rrf_scores[doc_id], 6)
        fused.append(entry)
    return fused
```

> [!NOTE]
> 실무에서는 **Dense 가중치 `0.6` + BM25 가중치 `0.4`** 정도로 시작해 평가셋을 보며 조정한다. 에러 코드나 법령 조항 번호 검색 비중이 높다면 BM25 가중치를 `0.5~0.6`으로 높이는 것이 유리하다.

---

## 11.4 Cross-Encoder 리랭킹 원리와 구현

왜 처음부터 Cross-Encoder로 검색하지 않을까?

- **Bi-Encoder (임베딩 모델)**: 질문과 문서를 **각각 독립적으로** 벡터화해 미리 저장해 둘 수 있다. 수백만 건에서도 밀리초 단위로 검색된다. 하지만 질문 토큰과 문서 토큰이 서로 직접 Attention을 주고받지 못한다.
- **Cross-Encoder (리랭커)**: `[질문] + [문서]`를 **하나의 입력**으로 묶어 트랜스포머에 통과시킨다. 모든 토큰이 상호 Attention으로 정밀하게 관련성을 계산하므로 정확도가 훨씬 높지만, 문서 수만큼 추론을 돌려야 해서 1단계 전체 검색에는 쓸 수 없다.

따라서 **하이브리드 검색으로 20~30개만 추린 뒤 Cross-Encoder로 재정렬**하는 것이 속도와 정확도의 최적점이다.

### 대표 다국어·한국어 리랭커 모델

| 구분 | 모델 / API | 특징 |
|---|---|---|
| **오픈소스 로컬** | `BAAI/bge-reranker-v2-m3` | 한국어 포함 다국어 성능 우수, 실무 가장 대중적 |
| **오픈소스 경량** | `jinaai/jina-reranker-v2-base-multilingual` | 빠른 추론 속도, 다국어 지원 |
| **상용 API** | Cohere Rerank (`rerank-v3.5`), Jina Reranker API | GPU 운영 부담 없이 높은 품질과 낮은 지연 |

### 로컬 Cross-Encoder 리랭킹 코드

```bash
pip install sentence-transformers
```

```python
from __future__ import annotations

from sentence_transformers import CrossEncoder


class CrossEncoderReranker:
    def __init__(
        self,
        model_name: str = "BAAI/bge-reranker-v2-m3",
        device: str | None = None,
        max_length: int = 512,
    ) -> None:
        self.model = CrossEncoder(
            model_name,
            device=device,
            max_length=max_length,
        )

    def rerank(
        self,
        query: str,
        candidates: list[dict],
        top_k: int = 5,
        batch_size: int = 16,
    ) -> list[dict]:
        if not candidates:
            return []

        pairs = [(query, doc["text"]) for doc in candidates]
        scores = self.model.predict(pairs, batch_size=batch_size, show_progress_bar=False)

        scored: list[dict] = []
        for doc, score in zip(candidates, scores):
            item = dict(doc)
            item["rerank_score"] = round(float(score), 4)
            scored.append(item)

        scored.sort(key=lambda x: x["rerank_score"], reverse=True)
        return scored[:top_k]
```

### 하이브리드 + 리랭킹 통합 검색기

```python
class HybridRerankRetriever:
    def __init__(
        self,
        dense_retriever,
        bm25_retriever: BM25Retriever,
        reranker: CrossEncoderReranker,
        dense_weight: float = 0.6,
        bm25_weight: float = 0.4,
    ) -> None:
        self.dense = dense_retriever
        self.bm25 = bm25_retriever
        self.reranker = reranker
        self.dense_weight = dense_weight
        self.bm25_weight = bm25_weight

    def search(self, query: str, candidate_k: int = 25, final_k: int = 5) -> list[dict]:
        dense_hits = self.dense.search(query, top_k=candidate_k)
        bm25_hits = self.bm25.search(query, top_k=candidate_k)

        fused = reciprocal_rank_fusion(
            ranked_lists=[dense_hits, bm25_hits],
            weights=[self.dense_weight, self.bm25_weight],
            k=60,
            top_n=candidate_k,
        )
        return self.reranker.rerank(query=query, candidates=fused, top_k=final_k)
```

---

## 11.5 성능·지연 시간 비교 예시

동일한 사내 기술 문서 15,000청크, 평가 질의 200건(일반 자연어 + 에러 코드/API 이름 혼합) 기준의 전형적인 개선 폭은 다음과 같다.

| 검색 파이프라인 | Recall@5 | MRR@5 | 평균 지연 시간 |
|---|---|---|---|
| Dense 벡터 단독 | 0.68 | 0.54 | 18 ms |
| BM25 키워드 단독 | 0.61 | 0.49 | 12 ms |
| **Hybrid (Dense + BM25, RRF)** | **0.81** | **0.67** | 29 ms |
| **Hybrid + Cross-Encoder Rerank (Top-25 → 5)** | **0.89** | **0.79** | 115 ms (GPU 기준) |

> [!WARNING]
> CPU 환경에서 큰 Cross-Encoder에 후보 50~100개를 한 번에 넣으면 수 초의 지연이 발생할 수 있다. CPU만 사용할 때는 **후보 수를 15~20개로 제한**하거나, **ONNX/양자화 모델** 또는 **Cohere 같은 관리형 리랭크 API**를 검토하라.

---

## 요약

- 밀집 벡터(Dense)는 의미 유사성에, BM25는 에러 코드·고유명사 등 정확한 어휘 매칭에 강하다.
- 한국어 BM25에서는 공백 분리만 쓰지 말고 형태소 분석기(`kiwipiepy`)나 영문 원형 보존 + n-gram 혼합 토크나이징을 적용하라.
- 서로 다른 점수 스케일을 안정적으로 합치려면 **RRF(Reciprocal Rank Fusion)**가 가장 실용적이다.
- 하이브리드 검색으로 후보 20~30개를 확보한 뒤 **Cross-Encoder 리랭커**로 상위 5개를 재정렬하면 RAG 정확도가 크게 향상된다.

## 연습문제

1. **RRF 가중치 실험**: `ERR_AUTH_403` 같은 코드 포함 질문과 자연어 질문 각각 5개를 준비해, Dense 단독 / BM25 단독 / RRF(`0.6:0.4`) / RRF(`0.3:0.7`)의 상위 3개 결과를 비교하라.
2. **한국어 형태소 토크나이저 교체**: `tokenize_mixed`를 `kiwipiepy` 기반 명사·동사 어간 추출 토크나이저로 교체하고 조사가 붙은 검색어에서 재현율이 어떻게 달라지는지 확인하라.
3. **리랭커 폴백(Fallback) 처리**: 외부 리랭크 API 호출이 타임아웃되거나 장애가 날 경우, RRF 상위 결과를 그대로 반환해 서비스 중단을 막는 서킷 브레이커 로직을 `HybridRerankRetriever`에 추가하라.
4. **후보 수 vs 지연 시간 측정**: `candidate_k`를 `10, 20, 40`으로 변화시키며 리랭킹 소요 시간과 상위 5개 결과의 순위 변동폭을 측정하라.

[◀ 이전: 10장. RAG 기본 파이프라인 구축](ch10-RAG기본파이프라인구축.md) | [📖 목차](00-목차.md) | [다음: 12장. 쿼리 변환과 컨텍스트 압축 ▶](ch12-쿼리변환과컨텍스트압축.md)
