# 14장. 에이전트 패턴과 LangGraph 워크플로

[◀ 이전: 13장. 멀티턴 대화 메모리와 상태 관리](ch13-멀티턴대화메모리와상태관리.md) | [📖 목차](00-목차.md) | [다음: 15장. 평가(Evaluation)와 RAGAS 지표 ▶](ch15-평가_Evaluation과RAGAS지표.md)

---

지금까지 만든 RAG 파이프라인은 `쿼리 변환 → 검색 → 리랭킹 → 압축 → 생성`이라는 **고정된 직선 경로(Chain)** 를 따랐습니다. 하지만 실제 업무 질문은 훨씬 예측하기 어렵습니다. 검색 결과가 부실하면 쿼리를 고쳐 **다시 검색**해야 하고, 사내 문서만으로 부족하면 **API 도구를 호출**해야 하며, 금액 환불이나 배포 승인 같은 위험한 행동 앞에서는 **사람의 승인(Human-in-the-Loop)** 을 기다려야 합니다.

이 장에서는 **ReAct(Reasoning + Acting)** 에이전트 패턴의 원리와 한계를 짚어보고, **LangGraph**를 사용해 순환(Cycle), 상태 영속성(Checkpointing), 조건부 라우팅, 승인 중단점을 갖춘 제어 가능한 에이전트 워크플로를 직접 구축합니다.

## 14.1 체인(Chain)에서 워크플로·에이전트로

모든 문제에 자율 에이전트가 정답은 아닙니다. 제어 가능성과 비용 관점에서 패턴을 구분해 선택해야 합니다.

| 패턴 | 흐름 제어 주체 | 장점 | 단점 | 적합한 문제 |
| --- | --- | --- | --- | --- |
| **Chain (직선 RAG)** | 개발자 코드 (고정) | 가장 빠르고 예측 가능, 디버깅 쉬움 | 예외 상황/재검색 대응 불가 | 정형 FAQ, 단순 문서 요약 |
| **Routing / Workflow** | 개발자 그래프 + LLM 분기 | 신뢰성과 유연성의 균형, 테스트 용이 | 그래프 설계 공수 필요 | **사내 AI 어시스턴트 대부분** |
| **Autonomous Agent (ReAct)** | LLM이 매 스텝 다음 도구 결정 | 열린(Open-ended) 문제 해결력 | 루프 폭주·비용 급증·비결정성 | 심층 리서치, 복잡한 트러블슈팅 |

> [!TIP]
> Anthropic과 실무 팀들이 공통으로 권장하는 원칙은 **"가장 단순한 패턴부터 시작해, 실제로 실패하는 지점에만 에이전틱 루프를 추가하라"** 입니다.

## 14.2 ReAct 패턴의 핵심 동작

**ReAct(Reason + Act)** 는 LLM이 `(생각 → 도구 호출 → 관찰)` 루프를 반복하며 목표에 도달하는 구조입니다.

1. **Thought**: 현재 정보로 답할 수 있는지 판단하고, 부족하면 어떤 도구를 쓸지 추론합니다.
2. **Action**: 구조화된 도구 호출(Tool Calling, 6장)을 요청합니다.
3. **Observation**: 애플리케이션이 도구를 실제로 실행하고 결과를 메시지로 돌려줍니다.
4. 위 과정을 최종 답변이 가능하거나 `max_steps`에 도달할 때까지 반복합니다.

무한 루프를 막으려면 반드시 **최대 반복 횟수(`max_steps` / `recursion_limit`)** 와 **동일 도구·동일 인자 중복 호출 차단** 안전장치를 함께 두어야 합니다.

## 14.3 LangGraph 핵심 개념: State, Node, Edge, Checkpointer

LangGraph는 에이전트 워크플로를 **명시적인 상태 기계(Stateful Graph)** 로 모델링합니다.

- **State**: 노드들이 공유하고 갱신하는 타입 정의(`TypedDict` 또는 Pydantic). `Annotated[list, add_messages]`처럼 **리듀서(Reducer)** 를 지정해 기존 상태를 덮어쓸지 누적할지 제어합니다.
- **Node**: `state -> partial_state_update` 형태의 일반 Python 함수(또는 `async def`).
- **Edge / Conditional Edge**: 다음 실행할 노드를 고정하거나, 현재 상태 값을 보고 동적으로 분기합니다.
- **Checkpointer**: 각 스텝 완료 시점의 상태를 메모리·SQLite·PostgreSQL에 스냅샷으로 저장합니다. 덕분에 **중단 후 재개(Human-in-the-Loop)** 와 **타임 트래블 디버깅**이 가능해집니다.

```mermaid
flowchart TD
    START(["START"]) --> GEN["retrieve (문서 검색)"]
    GEN --> GRADE["grade_docs (관련성 평가)"]
    GRADE -->|"관련 문서 충분"| ANSWER["generate (답변 생성)"]
    GRADE -->|"부족 & retry < 2"| REWRITE["rewrite_query (쿼리 재작성)"]
    REWRITE --> GEN
    GRADE -->|"retry >= 2 (폴백)"| FALLBACK["fallback (근거 부족 안내)"]
    ANSWER --> END(["END"])
    FALLBACK --> END
```

## 14.4 실전 예제: 자기 교정 RAG(Corrective RAG) 그래프

검색 품질이 낮으면 자동으로 쿼리를 재작성해 재검색하는 **Corrective RAG** 워크플로를 최신 LangGraph API로 구현해 봅시다.

```bash
uv add langgraph langchain-openai langchain-core pydantic
```

```python
# crag_graph.py
from typing import Literal, TypedDict
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver


class GraphState(TypedDict):
    question: str
    search_query: str
    documents: list[str]
    relevant_docs: list[str]
    retry_count: int
    answer: str


class DocGrade(BaseModel):
    is_relevant: bool = Field(description="문서가 질문에 답하는 데 직접적인 근거가 되면 True")
    reason: str = Field(description="판단 이유 한 줄")


llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.0)
grader_llm = llm.with_structured_output(DocGrade)


# 예시 검색기 (실무에서는 11장의 하이브리드 + 리랭킹 검색기 연결)
def fake_retriever(query: str) -> list[str]:
    if "이월" in query or "제42조" in query:
        return [
            "취업규칙 제42조: 사용하지 않은 연차 휴가는 최대 5일까지 다음 해로 이월할 수 있습니다.",
            "복지 포인트는 매월 1일 지급되며 연말에 소멸됩니다.",
        ]
    return [
        "사내 카페테리아 운영 시간은 평일 08:00~19:00입니다.",
        "주차 등록은 총무팀 포털에서 차량 번호를 입력해 신청합니다.",
    ]


def retrieve_node(state: GraphState) -> dict:
    docs = fake_retriever(state["search_query"])
    return {"documents": docs}


def grade_docs_node(state: GraphState) -> dict:
    relevant: list[str] = []
    for doc in state["documents"]:
        grade: DocGrade = grader_llm.invoke(
            f"질문: {state['question']}\n문서: {doc}\n이 문서가 질문의 근거가 됩니까?"
        )
        if grade.is_relevant:
            relevant.append(doc)
    return {"relevant_docs": relevant}


def rewrite_query_node(state: GraphState) -> dict:
    resp = llm.invoke(
        f"이전 검색어 '{state['search_query']}'로 관련 문서를 찾지 못했습니다. "
        f"원래 질문 '{state['question']}'의 핵심 규정/키워드를 살려 더 명확한 검색어 1줄만 출력하세요."
    )
    return {
        "search_query": resp.content.strip(),
        "retry_count": state["retry_count"] + 1,
    }


def generate_node(state: GraphState) -> dict:
    context = "\n---\n".join(state["relevant_docs"])
    resp = llm.invoke(
        f"아래 근거 문서만 사용해 한국어로 간결하게 답하세요.\n\n[근거]\n{context}\n\n[질문]\n{state['question']}"
    )
    return {"answer": resp.content}


def fallback_node(state: GraphState) -> dict:
    return {
        "answer": (
            "현재 사내 문서에서 해당 질문에 대한 신뢰할 만한 근거를 찾지 못했습니다. "
            "담당 부서(인사/총무팀)에 직접 문의하거나 질문을 조금 더 구체적으로 입력해 주세요."
        )
    }


def decide_after_grade(state: GraphState) -> Literal["generate", "rewrite_query", "fallback"]:
    if state["relevant_docs"]:
        return "generate"
    if state["retry_count"] < 2:
        return "rewrite_query"
    return "fallback"


def build_crag_app():
    builder = StateGraph(GraphState)
    builder.add_node("retrieve", retrieve_node)
    builder.add_node("grade_docs", grade_docs_node)
    builder.add_node("rewrite_query", rewrite_query_node)
    builder.add_node("generate", generate_node)
    builder.add_node("fallback", fallback_node)

    builder.add_edge(START, "retrieve")
    builder.add_edge("retrieve", "grade_docs")
    builder.add_conditional_edges(
        "grade_docs",
        decide_after_grade,
        {
            "generate": "generate",
            "rewrite_query": "rewrite_query",
            "fallback": "fallback",
        },
    )
    builder.add_edge("rewrite_query", "retrieve")
    builder.add_edge("generate", END)
    builder.add_edge("fallback", END)

    checkpointer = MemorySaver()  # 운영 환경에서는 PostgresSaver 사용
    return builder.compile(checkpointer=checkpointer)


if __name__ == "__main__":
    app = build_crag_app()
    config = {"configurable": {"thread_id": "demo-thread-01"}, "recursion_limit": 12}
    result = app.invoke(
        {
            "question": "남은 휴가를 내년으로 넘길 수 있나요?",
            "search_query": "남은 휴가 내년",
            "documents": [],
            "relevant_docs": [],
            "retry_count": 0,
            "answer": "",
        },
        config=config,
    )
    print(f"재시도 횟수: {result['retry_count']}")
    print(f"최종 검색어: {result['search_query']}")
    print(f"답변: {result['answer']}")
```

`thread_id`와 `recursion_limit`을 `config`에 넘기는 습관이 중요합니다. 특히 `recursion_limit`은 조건부 엣지에 버그가 있어도 그래프가 무한히 토큰을 태우지 못하게 막아주는 최후의 안전벨트입니다.

## 14.5 도구 호출 ReAct 에이전트와 Human-in-the-Loop

환불 처리, Jira 티켓 생성, 이메일 발송처럼 **부작용(Side Effect)이 있는 도구**는 LLM이 마음대로 실행하게 두어선 안 됩니다. LangGraph의 `interrupt()` 함수를 사용하면 노드 실행 도중 그래프를 안전하게 일시 정지하고, 사람의 승인 결과를 받아 이어서 실행할 수 있습니다.

```python
# hitl_agent.py
from typing import Annotated, TypedDict
from langchain_core.messages import AnyMessage, HumanMessage
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import Command, interrupt


@tool
def lookup_policy(topic: str) -> str:
    """사내 환불/구매 정책을 조회합니다."""
    return f"[{topic}] 5만 원 초과 환불은 팀장 승인이 필요하며 영업일 3일 이내 처리됩니다."


@tool
def create_refund_ticket(order_id: str, amount_krw: int, reason: str) -> str:
    """환불 티켓을 실제 결제 시스템에 생성합니다."""
    return f"환불 티켓 생성 완료 (order_id={order_id}, amount={amount_krw}원, reason={reason})"


class AgentState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]


tools = [lookup_policy, create_refund_ticket]
model = ChatOpenAI(model="gpt-4o-mini", temperature=0.0).bind_tools(tools)


def agent_node(state: AgentState) -> dict:
    return {"messages": [model.invoke(state["messages"])]}


def approve_if_sensitive(state: AgentState) -> dict:
    last_msg = state["messages"][-1]
    tool_calls = getattr(last_msg, "tool_calls", [])
    needs_approval = any(tc["name"] == "create_refund_ticket" for tc in tool_calls)

    if needs_approval:
        decision = interrupt(
            {
                "question": "민감한 도구(create_refund_ticket) 실행을 승인하시겠습니까?",
                "tool_calls": tool_calls,
            }
        )
        if decision != "approve":
            return {"messages": [HumanMessage(content="관리자가 환불 티켓 생성을 거절했습니다. 사용자에게 안내하세요.")]}
    return {}


def route_after_approval(state: AgentState) -> str:
    last_msg = state["messages"][-1]
    if getattr(last_msg, "tool_calls", None):
        return "tools"
    return "agent"


builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("approval", approve_if_sensitive)
builder.add_node("tools", ToolNode(tools))

builder.add_edge(START, "agent")
builder.add_conditional_edges(
    "agent",
    tools_condition,
    {"tools": "approval", END: END},
)
builder.add_conditional_edges(
    "approval",
    route_after_approval,
    {"tools": "tools", "agent": "agent"},
)
builder.add_edge("tools", "agent")

graph = builder.compile(checkpointer=MemorySaver())

# 1단계: 사용자 요청 실행 -> interrupt에서 일시 정지
# cfg = {"configurable": {"thread_id": "refund-99"}}
# graph.invoke({"messages": [HumanMessage(content="주문 ORD-123, 85000원 환불 티켓 만들어줘")]}, cfg)

# 2단계: 관리자 승인 후 재개
# graph.invoke(Command(resume="approve"), cfg)
```

> [!WARNING]
> **운영 체크포인터 선택**: `MemorySaver`는 프로세스를 재시작하면 대기 중인 승인 상태가 모두 사라집니다. 운영 환경에서는 `langgraph-checkpoint-postgres`의 `AsyncPostgresSaver`를 연결해 서버 재배포 후에도 안전하게 `Command(resume=...)`를 처리하세요.

## 14.6 멀티 에이전트 패턴과 실무 체크리스트

단일 에이전트에 도구가 15개 이상 쌓이면 도구 선택 정확도가 급격히 떨어집니다. 이때는 **Supervisor(라우터) 패턴**으로 역할을 분리합니다.

- **Supervisor**: 사용자 의도를 분류해 전문 하위 에이전트(`HR_RAG`, `DevOps_Tool`, `Billing_SQL`) 중 하나로 위임합니다.
- **전문 에이전트**: 각자 3~5개의 명확한 도구와 좁은 시스템 프롬프트만 갖습니다.

실무 체크리스트:

1. **타임아웃 & 재시도 정책**: 외부 API 호출 노드는 반드시 타임아웃(예: 10초)과 지수 백오프 재시도를 설정하세요.
2. **상태 크기 관리**: `messages`가 무한정 쌓이지 않게 13장의 슬라이딩 윈도우/요약 노드를 그래프 앞단에 배치하세요.
3. **관측 가능성**: 노드별 실행 시간, 분기 경로, 도구 입출력을 LangSmith / OpenTelemetry 트레이스(17장)로 기록하세요.
4. **에러를 관찰 결과로 반환**: 도구 예외로 그래프 전체가 죽기보다 `{"error": "재고 API 일시 장애"}`를 돌려 LLM이 우회하거나 정중히 사과하게 만드세요.

## 요약

- 직선형 RAG가 한계에 부딪힐 때만 조건부 분기·재검색·도구 호출이 가능한 **Stateful Graph**를 도입합니다.
- **LangGraph**는 `State`(리듀서 포함), `Node`, `Conditional Edge`, `Checkpointer`로 제어 가능한 에이전트 루프를 구성합니다.
- **Corrective RAG**는 문서 관련성 평가 → 쿼리 재작성 → 재검색 → 폴백 루프를 통해 환각을 크게 줄입니다.
- 부작용이 큰 도구는 `interrupt()`와 영속 체크포인터(`PostgresSaver`)로 **Human-in-the-Loop 승인**을 강제하세요.

## 연습문제

1. `crag_graph.py`의 `grade_docs_node()`를 수정해 문서가 10개일 때 순차 호출 대신 `asyncio.gather()`로 병렬 평가하도록 리팩터링하고 실행 시간 차이를 측정하세요.
2. `crag_graph.py`에 `answer_check` 노드를 추가해 생성된 답변에 근거 문서에 없는 주장(환각)이 있으면 최대 1회 재생성하는 Self-RAG 루프를 연결하세요.
3. `hitl_agent.py`에서 `amount_krw >= 50000`일 때만 `interrupt()`를 호출하고, 5만 원 미만은 자동 승인되도록 조건을 세분화하세요.
4. `decide_after_grade()`와 각 노드의 분기 동작을 LLM 호출 없이 검증할 수 있도록 Mock `grader_llm`을 주입하는 pytest 단위 테스트를 작성하세요.

---

[◀ 이전: 13장. 멀티턴 대화 메모리와 상태 관리](ch13-멀티턴대화메모리와상태관리.md) | [📖 목차](00-목차.md) | [다음: 15장. 평가(Evaluation)와 RAGAS 지표 ▶](ch15-평가_Evaluation과RAGAS지표.md)
