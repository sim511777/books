# 1장. LLM 애플리케이션 생태계와 아키텍처

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 토큰, 컨텍스트 윈도우, 모델 파라미터 ▶](ch02-토큰_컨텍스트윈도우_모델파라미터.md)

---

LLM(Large Language Model) API를 처음 호출해 보면 몇 줄의 Python 코드만으로 놀라울 만큼 자연스러운 답변이 돌아옵니다. 하지만 실제 서비스로 옮기는 순간 전혀 다른 현실과 마주합니다. 답변이 어제는 맞았는데 오늘은 틀리고, 사내 규정에 없는 조항을 자신 있게 지어내며(환각, Hallucination), 질문이 몰리면 지연 시간이 10초를 넘기고, 특정 벤더의 모델 가격이 오르거나 장애가 나면 서비스 전체가 멈춥니다.

이 장에서는 LLM을 **확률적 추론 컴포넌트**로 바라보고, 이를 안정적인 소프트웨어 시스템에 통합하기 위한 생태계 지도와 레퍼런스 아키텍처를 살펴봅니다. 단순 프롬프트 호출부터 RAG, 에이전트 워크플로까지 **언제 어떤 패턴을 선택해야 하는지** 기준을 세우고, 앞으로 이 책 전체에서 사용할 벤더 독립적(Provider-Agnostic) 프로젝트 구조를 설계합니다.

---

## 1.1 LLM은 기존 소프트웨어 컴포넌트와 무엇이 다른가

전통적인 백엔드 함수는 결정론적(Deterministic)입니다. 같은 입력을 주면 항상 같은 출력을 반환하고, 스키마 위반이나 예외가 명확하게 발생합니다. 반면 LLM 기반 컴포넌트는 **확률적(Probabilistic)** 이며 자연어라는 비정형 인터페이스를 사용합니다.

| 특성 | 전통적 소프트웨어 컴포넌트 | LLM 기반 컴포넌트 |
| --- | --- | --- |
| 출력 결정성 | 동일 입력 → 항상 동일 출력 | 동일 입력에도 실행마다 달라질 수 있음 |
| 오류 형태 | 예외(Exception), 5xx, 명확한 크래시 | 그럴듯하지만 틀린 답변(조용한 실패, Silent Failure) |
| 인터페이스 | 엄격한 타입/스키마(REST, SQL, gRPC) | 자연어 프롬프트 및 구조화 출력(JSON Schema) |
| 성능 특성 | 밀리초(ms) 단위, 예측 가능 | 수백 ms~수십 초, 출력 토큰 수에 비례 |
| 비용 모델 | 서버/인프라 고정비 중심 | 입출력 **토큰 수** 기반 변동비 중심 |
| 테스트 방식 | 단위 테스트(Exact Match 단언) | 골든 데이터셋 기반 통계적 평가(Evaluation) |

> **핵심 관점:** LLM 애플리케이션 엔지니어링의 본질은 **비결정적인 모델을 결정론적인 소프트웨어 경계(타입 검증, 검색, 재시도, 가드레일, 평가) 안에 가두어 예측 가능한 품질을 끌어내는 일**입니다.

---

## 1.2 LLM 애플리케이션의 4가지 패턴과 선택 기준

모든 문제를 거대한 에이전트로 풀 필요는 없습니다. 오히려 단순한 패턴으로 해결할 수 있는 문제에 에이전트를 도입하면 비용, 지연 시간, 디버깅 난이도가 급격히 올라갑니다. 아래 4단계 스펙트럼에서 **가장 단순하면서 요구사항을 만족하는 패턴**부터 시작하는 것이 원칙입니다.

### 패턴 1: 단일 LLM 호출 (Prompt + Model)

요약, 번역, 분류, 초안 작성처럼 **모델이 이미 가진 언어 능력만으로 해결 가능한 작업**에 적합합니다. 외부 데이터 조회나 다단계 추론이 필요 없습니다.

### 패턴 2: 구조화 출력 & 체인 (Deterministic Workflow)

정해진 순서대로 LLM 호출과 일반 코드를 연결합니다. 예를 들어 `문서 분류 → 요약 생성 → JSON 스키마 검증 → DB 저장` 흐름은 제어 흐름(Control Flow)이 Python 코드에 고정되어 있으므로 디버깅과 비용 예측이 쉽습니다.

### 패턴 3: RAG (Retrieval-Augmented Generation)

모델의 학습 시점 이후 정보, 사내 위키·정책 문서, 출처 인용(Citation)이 필요한 작업에 적합합니다. 모델 가중치를 미세조정(Fine-tuning)하지 않고도 검색 단계에서 최신 근거를 주입해 환각을 크게 줄이고 문서 삭제·갱신(권한 반영)에 즉시 대응할 수 있습니다.

![RAG 전체 파이프라인 아키텍처](images/rag-pipeline-architecture.svg)

위 그림처럼 RAG는 크게 두 개의 파이프라인으로 분리됩니다.

1. **수집 파이프라인(Ingestion, 오프라인):** 원본 문서를 로드하고 문맥 단위로 청킹한 뒤, Dense 임베딩과 BM25 키워드 역색인을 생성해 벡터 DB에 저장합니다.
2. **질의 파이프라인(Query, 온라인):** 사용자 질문으로 하이브리드 검색을 수행하고 리랭커로 상위 근거를 추린 뒤, 출처 ID와 함께 프롬프트에 조립하여 LLM이 근거 기반 답변을 생성하도록 합니다.

### 패턴 4: 에이전트 워크플로 (Agent Tool-Calling Loop)

질문 하나를 해결하기 위해 어떤 도구를 몇 번 호출해야 할지 **미리 고정할 수 없는 복합 작업**에 사용합니다. 예를 들어 "지난 분기 A 고객사의 계약 조건을 사내 위키에서 찾고, DB에서 실제 청구 내역을 조회해 차이를 계산하라" 같은 요청이 이에 해당합니다.

![에이전트 도구 호출 루프](images/agent-tool-loop.svg)

에이전트 루프에서는 LLM이 플래너/라우터가 되어 도구 선택 → 실행 → 관찰(Observation)을 반복합니다. 이때 **최대 스텝(`max_steps`), 토큰 예산, 도구 허용 목록, 타임아웃, 쓰기 작업의 사람 승인(Human-in-the-Loop)** 같은 가드레일이 없으면 무한 루프나 과금 사고로 이어집니다.

### 패턴 선택 비교표

| 기준 | 단일 호출 / 체인 | RAG | 에이전트 루프 |
| --- | --- | --- | --- |
| 제어 흐름 결정 주체 | 개발자(코드) | 개발자(파이프라인) | LLM(동적 라우팅) |
| 최신/비공개 지식 활용 | 제한적 | 매우 우수 | 우수(RAG를 도구로 사용) |
| 출처 인용 및 감사 | 어려움 | 설계상 기본 지원 | 도구 설계에 따라 가능 |
| 평균 지연 시간 | 낮음(0.5~2s) | 중간(1.5~4s) | 높음(3~30s+) |
| 실패 디버깅 난이도 | 낮음 | 중간(검색/생성 분리) | 높음(경로 추적 필수) |
| 권장 시작점 | 분류·추출·변환 | 사내 Q&A·검색·지원봇 | 다단계 조사·자동화 |

> **실무 원칙 — RAG vs Fine-tuning:**
> "새로운 사실(지식)을 주입하고 출처를 밝혀야 한다"면 **RAG**를 선택하세요.
> "특정 문체, 도메인 전문 용어 패턴, 출력 포맷을 일관되게 따르게 하거나 더 작은 모델로 비용을 낮추고 싶다"면 **Fine-tuning**(또는 먼저 프롬프트 + Few-shot)을 검토합니다. 두 기법은 상호 배타적이지 않으며, 고도화된 시스템에서는 함께 사용하기도 합니다.

---

## 1.3 LLM 애플리케이션 생태계 지도

LLM 생태계는 변화 속도가 매우 빠르지만, **역할별 계층**으로 나누어 보면 구조가 명확합니다. 특정 프레임워크 이름을 외우기보다 각 계층이 어떤 책임을 지는지 이해해야 합니다.

| 계층 | 주요 책임 | 대표 도구 / 기술 예시 |
| --- | --- | --- |
| **1. 모델/추론 계층** | 텍스트/임베딩 생성, 리랭킹, 토큰화 | OpenAI, Anthropic, Google Gemini, vLLM, Ollama, Cohere, BGE |
| **2. 클라이언트/통합 계층** | API 호출, 스트리밍, 재시도, 폴백, 스키마 강제 | `openai` SDK(호환 표준), `httpx`, `tenacity`, `pydantic`, LiteLLM |
| **3. 데이터/검색 계층** | 문서 파싱, 청킹, 벡터·키워드 색인, 필터링 | PyMuPDF, Docling, Qdrant, pgvector, Chroma, Elasticsearch, `rank-bm25` |
| **4. 오케스트레이션 계층** | 파이프라인 조립, 상태 그래프, 메모리, 에이전트 제어 | 순수 Python(`asyncio`), LangGraph, LlamaIndex, PydanticAI |
| **5. 가드레일/보안 계층** | 인젝션 탐지, PII 마스킹, 권한(RBAC), 출력 정책 | NeMo Guardrails, Presidio, 커스텀 정책 미들웨어 |
| **6. 평가/관측 계층** | 트레이싱, 비용·지연 메트릭, 오프라인/온라인 평가 | OpenTelemetry, Langfuse, Phoenix, RAGAS, DeepEval |
| **7. 서빙/UI 계층** | API 게이트웨이, SSE 스트리밍, 캐싱, 피드백 수집 | FastAPI, Redis, Celery/ARQ, Next.js/Streamlit |

### 프레임워크는 언제 쓰고, 언제 순수 Python을 쓸까?

초기에는 모든 로직을 무거운 올인원 프레임워크의 추상화 뒤에 숨기기 쉽습니다. 그러나 장애가 발생했을 때 프롬프트에 정확히 어떤 문자열이 들어갔는지, 재시도가 몇 번 일어났는지 파악하지 못하면 디버깅에 큰 비용을 치릅니다.

- **순수 Python + 얇은 SDK 래퍼가 유리한 경우:** 기본 RAG 파이프라인, 구조화 추출, 명확한 API 연동, 높은 성능/디버깅 투명성이 요구되는 프로덕션 백엔드
- **오케스트레이션 프레임워크(예: LangGraph)가 유리한 경우:** 조건부 분기와 루프, 중간 상태 체크포인팅(체크포인트 저장·재개), Human-in-the-Loop 인터럽트 등 복잡한 상태 머신을 관리할 때

이 책은 **1~12장까지는 순수 Python + 최소 라이브러리로 원리를 투명하게 구현**하고, **14장에서 상태 그래프와 체크포인팅이 필요한 시점에 LangGraph를 도입**하는 접근을 취합니다.

---

## 1.4 프로덕션 LLM 앱의 주요 실패 모드 6가지

개발 초반에 실패 모드를 알고 설계하면 수개월 치 재작업을 줄일 수 있습니다.

1. **검색 실패(Retrieval Miss):** 정답이 포함된 문서가 Top-K에 들어오지 못하면 아무리 좋은 LLM도 맞출 수 없습니다. (→ 7~12장)
2. **근거 무시와 환각(Unfaithful Generation):** 검색된 문서가 있음에도 모델의 사전학습 지식을 섞거나 없는 수치를 만들어 냅니다. (→ 4장, 10장, 15장)
3. **스키마 파싱 실패(Malformed Output):** JSON을 요청했는데 마크다운 펜스(` ```json `)나 설명 문구를 붙여 후속 코드가 깨집니다. (→ 5장)
4. **지연 시간/비용 폭주(Latency & Cost Spike):** 컨텍스트에 불필요한 청크를 과도하게 넣거나 에이전트가 무한 루프에 빠져 과금과 타임아웃이 동시에 발생합니다. (→ 2장, 12장, 17장)
5. **보안·권한 누출(Injection & ACL Leak):** 문서 내부에 숨겨진 악성 지시문(간접 프롬프트 인젝션)이나 사용자 권한 밖의 부서 문서가 검색 결과에 섞여 노출됩니다. (→ 8장, 16장)
6. **회귀(Silent Regression):** 프롬프트 한 줄을 고쳤더니 특정 질문은 좋아졌는데 다른 20개 질문의 품질이 조용히 망가집니다. (→ 15장)

---

## 1.5 실습: 벤더 독립적 프로젝트 골격 설계

앞으로의 모든 장에서 재사용할 수 있도록, 모델 제공자에 종속되지 않는 최소한의 아키텍처 인터페이스를 Python 3.12+로 작성해 봅시다.

### 권장 디렉터리 구조

```text
llm-rag-app/
├── pyproject.toml
├── .env.example
├── src/
│   └── llm_app/
│       ├── config.py          # 환경 변수 및 설정 (pydantic-settings)
│       ├── domain/
│       │   └── models.py      # Document, Chunk, Citation, Answer 등 도메인 모델
│       ├── ports/
│       │   ├── llm.py         # LLMClient Protocol (벤더 독립 인터페이스)
│       │   └── retriever.py   # Retriever Protocol
│       ├── adapters/
│       │   └── openai_llm.py  # OpenAI 호환 어댑터 (Anthropic/Gemini/vLLM 확장 가능)
│       ├── pipelines/
│       │   ├── ingest.py      # 오프라인 수집 파이프라인
│       │   └── rag.py         # 온라인 질의 파이프라인
│       └── eval/
│           └── runner.py      # 골든셋 평가 실행기
└── tests/
    └── eval_dataset.jsonl
```

핵심은 **`domain/`과 `pipelines/`가 특정 SDK(`openai`, `anthropic`, `qdrant_client`)를 직접 import하지 않도록 `ports/`(Protocol 인터페이스)로 경계를 나누는 것**입니다.

### `domain/models.py`와 `ports/llm.py` 구현

```python
# src/llm_app/domain/models.py
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any


@dataclass(frozen=True, slots=True)
class Message:
    role: str  # "system" | "user" | "assistant" | "tool"
    content: str


@dataclass(frozen=True, slots=True)
class LLMUsage:
    input_tokens: int = 0
    output_tokens: int = 0

    @property
    def total_tokens(self) -> int:
        return self.input_tokens + self.output_tokens


@dataclass(frozen=True, slots=True)
class LLMResponse:
    content: str
    model: str
    usage: LLMUsage = field(default_factory=LLMUsage)
    finish_reason: str | None = None
    raw_metadata: dict[str, Any] = field(default_factory=dict)


@dataclass(frozen=True, slots=True)
class SourceChunk:
    chunk_id: str
    doc_id: str
    title: str
    content: str
    score: float
    metadata: dict[str, Any] = field(default_factory=dict)
```

```python
# src/llm_app/ports/llm.py
from __future__ import annotations

from collections.abc import AsyncIterator, Sequence
from typing import Protocol

from llm_app.domain.models import LLMResponse, Message


class LLMClient(Protocol):
    """모든 LLM 제공자 어댑터가 구현해야 하는 최소 인터페이스."""

    async def generate(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> LLMResponse: ...

    def stream(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> AsyncIterator[str]: ...
```

### 단위 테스트와 로컬 개발을 위한 Fake 어댑터

이런 인터페이스의 즉각적인 장점은 **API 키 없이, 비용 0원으로 파이프라인 로직을 테스트**할 수 있다는 점입니다.

```python
# tests/fake_llm.py
from __future__ import annotations

from collections.abc import AsyncIterator, Sequence

from llm_app.domain.models import LLMResponse, LLMUsage, Message


class FakeLLMClient:
    """API 비용 없이 RAG/에이전트 제어 흐름을 검증하기 위한 테스트용 어댑터."""

    def __init__(self, reply: str, model: str = "fake-model-v1") -> None:
        self._reply = reply
        self._model = model
        self.recorded_messages: list[list[Message]] = []

    async def generate(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> LLMResponse:
        self.recorded_messages.append(list(messages))
        return LLMResponse(
            content=self._reply,
            model=self._model,
            usage=LLMUsage(input_tokens=42, output_tokens=18),
            finish_reason="stop",
        )

    async def stream(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> AsyncIterator[str]:
        self.recorded_messages.append(list(messages))
        for token in self._reply.split(" "):
            yield token + " "
```

실행해 보면 다음과 같이 의존성 주입만으로 동작을 검증할 수 있습니다.

```python
# demo_ch01.py
import asyncio
from llm_app.domain.models import Message
from tests.fake_llm import FakeLLMClient


async def main() -> None:
    client = FakeLLMClient(reply="연차는 입사일 기준 매월 1일 발생합니다. [doc-01]")
    messages = [
        Message(role="system", content="제공된 근거 문서만 사용해 답변하세요."),
        Message(role="user", content="신규 입사자 연차 규정을 알려주세요."),
    ]
    res = await client.generate(messages)
    print(f"model={res.model} tokens={res.usage.total_tokens}")
    print(f"answer={res.content}")


if __name__ == "__main__":
    asyncio.run(main())
```

출력 예시:

```text
model=fake-model-v1 tokens=60
answer=연차는 입사일 기준 매월 1일 발생합니다. [doc-01]
```

### 가상 환경과 패키지 초기화 (`uv` 기준)

```bash
uv init llm-rag-app --python 3.12
cd llm-rag-app
uv add openai pydantic pydantic-settings tiktoken httpx tenacity python-dotenv
uv add --dev pytest pytest-asyncio ruff
```

> **Tip:** `pyproject.toml`과 `uv.lock`을 저장소에 함께 커밋해 두면 팀원이나 CI 환경에서도 동일한 의존성 트리를 재현할 수 있습니다.

---

## 1.6 자주 빠지는 함정과 모범 사례

- **함정 1: 첫날부터 가장 복잡한 에이전트 프레임워크를 도입한다.**
  - *권장:* 단순 체인 → RAG → 에이전트 순서로 복잡도를 점진적으로 올립니다.
- **함정 2: 데모 질문 3~5개가 잘 나오면 "완성"이라고 판단한다.**
  - *권장:* 최소 30~50개의 실패 케이스·경계 케이스가 포함된 골든셋을 초기에 만들어 변경 때마다 비교합니다.
- **함정 3: 비즈니스 로직 곳곳에서 `openai.OpenAI()`를 직접 호출한다.**
  - *권장:* `LLMClient` 같은 얇은 어댑터 계층 뒤에 SDK를 격리해 모델 교체·모킹·로깅·비용 집계를 한 곳에서 통제합니다.
- **함정 4: 검색 결과에 대한 접근 권한(ACL)을 나중에 붙이려 한다.**
  - *권장:* `SourceChunk.metadata`에 `tenant_id`, `department`, `visibility` 같은 권한 필드를 처음부터 포함합니다.

---

## 요약

- LLM 애플리케이션은 **비결정적인 모델**을 **결정론적인 소프트웨어 경계**(검증, 검색, 재시도, 가드레일, 평가)로 감싸는 엔지니어링입니다.
- 작업 특성에 따라 **단일 호출 → 결정론적 체인 → RAG → 에이전트 루프** 순으로 가장 단순한 패턴부터 선택합니다.
- RAG는 오프라인 수집(Ingestion)과 온라인 질의(Query)의 분리 구조이며, 에이전트는 최대 스텝과 가드레일로 폭주를 제어해야 합니다.
- `ports/`(Protocol)와 `adapters/`를 분리해 벤더 독립성, 테스트 용이성, 관측 가능성을 확보합니다.

---

## 연습문제

1. **패턴 분류:** 다음 4가지 요구사항에 대해 각각 *단일 호출 / 체인 / RAG / 에이전트* 중 가장 적합한 패턴을 고르고, 그 이유를 지연 시간·정확도·비용 관점에서 설명하세요.
   - (a) 고객 리뷰 10만 건의 감성(긍정/중립/부정) 분류
   - (b) 매주 갱신되는 사내 보안 정책 PDF를 근거로 출처를 포함해 질의응답
   - (c) 장애 티켓이 열리면 로그 조회, 최근 배포 이력 확인, 유사 장애 검색을 반복해 원인 후보 보고서 작성
   - (d) 영문 기술 블로그 글을 요약하고 핵심 키워드 5개를 JSON으로 추출
2. **인터페이스 확장:** 본문의 `LLMClient` 프로토콜에 `model_name: str` 속성과 `count_tokens(messages: Sequence[Message]) -> int` 메서드를 추가하고, `FakeLLMClient`가 이를 구현하도록 수정하세요.
3. **실패 모드 분석:** 현재 소속 조직(또는 관심 도메인)에서 만들 수 있는 LLM 서비스를 하나 선정하고, 1.4절의 6가지 실패 모드 중 가장 치명적인 2가지와 이를 예방할 설계 장치를 정리하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 토큰, 컨텍스트 윈도우, 모델 파라미터 ▶](ch02-토큰_컨텍스트윈도우_모델파라미터.md)
