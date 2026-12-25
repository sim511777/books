# 6장. 함수 호출(Tool Calling)과 외부 연동

[◀ 이전: 5장. 구조화 출력과 Pydantic 검증](ch05-구조화출력과Pydantic검증.md) | [📖 목차](00-목차.md) | [다음: 7장. 임베딩과 시맨틱 검색 기초 ▶](ch07-임베딩과시맨틱검색기초.md)

LLM은 학습 시점 이후의 실시간 데이터나 사내 DB, 결제 API, 일정 시스템에 직접 접근할 수 없습니다. **함수 호출(Tool Calling / Function Calling)**은 모델이 외부 시스템을 직접 실행하는 것이 아니라, **“어떤 도구를 어떤 인자로 실행해야 하는지”를 구조화된 JSON으로 제안**하고, 실제 실행은 애플리케이션 코드가 안전하게 통제하는 프로토콜입니다.

이 장에서는 Tool Calling의 실행 루프를 정확히 이해하고, Pydantic 기반 스키마 정의, 안전한 디스패처(Dispatcher) 설계, 병렬 호출과 오류 처리 패턴을 구현합니다.

---

## 6.1 Tool Calling의 동작 흐름

Tool Calling은 모델이 함수를 실행하는 것이 아닙니다. 제어권은 항상 **우리 애플리케이션(Host)**에 있습니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 애플리케이션 (Dispatcher)
    participant L as LLM
    participant T as 외부 API / DB

    U->>A: "주문번호 ORD-1042 배송 상태 알려줘"
    A->>L: messages + tools 스키마
    L-->>A: tool_calls: get_order_status(order_id="ORD-1042")
    A->>A: 인자 검증(Pydantic) & 권한 체크
    A->>T: 실제 API/DB 조회
    T-->>A: {"status": "배송중", "eta": "2026-12-27"}
    A->>L: messages + tool 결과 메시지(tool_call_id 매칭)
    L-->>A: "주문 ORD-1042는 현재 배송 중이며..."
    A-->>U: 최종 자연어 응답
```

이 구조 덕분에 우리는 다음을 완벽히 통제할 수 있습니다.

- **보안 경계**: DB 접속 정보나 API 키를 모델에 노출하지 않음
- **권한·승인 게이트**: 결제 취소, 메일 발송 같은 고위험 작업은 실행 전 사용자 확인(Human-in-the-Loop) 삽입
- **관측성과 감사 로그**: 어떤 입력으로 어떤 도구가 몇 번 호출됐는지 추적 가능

---

## 6.2 명확한 도구 스키마 설계

LLM이 도구를 정확히 선택할지는 **함수 이름, `description`, 파라미터 설명**에 달려 있습니다. API 문서처럼 모호하게 적으면 잘못된 도구를 부르거나 필수 인자를 생략합니다.

### 좋은 도구 정의 vs 나쁜 도구 정의

| 항목 | 나쁜 예 | 좋은 예 |
| --- | --- | --- |
| **이름** | `search`, `query_db` | `get_order_status`, `search_help_articles` |
| **설명** | “주문 정보를 가져옵니다.” | “주문번호(ORD-XXXX 형식)로 현재 배송 상태와 예상 도착일을 조회합니다. 환불이나 취소는 처리하지 않습니다.” |
| **파라미터** | `id: str` | `order_id: str` (패턴 `^ORD-\d{4,}$`, 예시 포함) |

Pydantic 모델에서 도구 스키마를 자동 생성하면 **정의와 런타임 검증이 한 곳(Single Source of Truth)**으로 유지됩니다.

```python
from typing import Any, Callable
from pydantic import BaseModel, Field


class OrderStatusArgs(BaseModel):
    order_id: str = Field(
        pattern=r"^ORD-\d{4,}$",
        description="조회할 주문번호. 예: ORD-1042",
    )


class RefundEstimateArgs(BaseModel):
    order_id: str = Field(
        pattern=r"^ORD-\d{4,}$",
        description="환불 가능 금액을 계산할 주문번호. 예: ORD-1042",
    )
    reason: str = Field(
        min_length=2,
        max_length=100,
        description="환불 사유 요약 (예: 단순변심, 상품파손)",
    )


def build_tool_spec(
    name: str,
    description: str,
    args_model: type[BaseModel],
) -> dict[str, Any]:
    return {
        "type": "function",
        "function": {
            "name": name,
            "description": description,
            "parameters": args_model.model_json_schema(),
        },
    }
```

---

## 6.3 안전한 도구 레지스트리와 디스패처 루프

실무에서 `eval()`이나 무분별한 `getattr()`로 함수를 동적 실행하는 것은 절대 금지입니다. **명시적 화이트리스트 레지스트리 + Pydantic 인자 검증 + 예외를 결과 JSON으로 변환**하는 디스패처를 작성합니다.

```python
import json
from dataclasses import dataclass
from typing import Any, Callable
from openai import OpenAI
from pydantic import BaseModel, ValidationError


@dataclass(frozen=True)
class RegisteredTool:
    name: str
    description: str
    args_model: type[BaseModel]
    handler: Callable[[BaseModel], dict[str, Any]]

    def to_openai_spec(self) -> dict[str, Any]:
        return build_tool_spec(self.name, self.description, self.args_model)


# 예시: 실제 환경에서는 DB/HTTP 클라이언트를 호출
FAKE_ORDERS: dict[str, dict[str, Any]] = {
    "ORD-1042": {
        "status": "배송중",
        "carrier": "CJ대한통운",
        "eta": "2026-12-27",
        "amount": 54000,
        "opened": False,
    },
    "ORD-2088": {
        "status": "배송완료",
        "carrier": "우체국택배",
        "eta": "2026-12-20",
        "amount": 32000,
        "opened": True,
    },
}


def get_order_status(args: OrderStatusArgs) -> dict[str, Any]:
    order = FAKE_ORDERS.get(args.order_id)
    if not order:
        return {"error": f"주문번호 {args.order_id}를 찾을 수 없습니다."}
    return {"order_id": args.order_id, **order}


def estimate_refund(args: RefundEstimateArgs) -> dict[str, Any]:
    order = FAKE_ORDERS.get(args.order_id)
    if not order:
        return {"error": f"주문번호 {args.order_id}를 찾을 수 없습니다."}
    shipping_fee = 0 if "파손" in args.reason else 3000
    refundable = max(order["amount"] - shipping_fee, 0)
    return {
        "order_id": args.order_id,
        "original_amount": order["amount"],
        "deducted_shipping_fee": shipping_fee,
        "refundable_amount": refundable,
        "reason": args.reason,
    }


TOOLS: dict[str, RegisteredTool] = {
    "get_order_status": RegisteredTool(
        name="get_order_status",
        description="주문번호로 현재 배송 상태, 택배사, 예상 도착일을 조회합니다.",
        args_model=OrderStatusArgs,
        handler=get_order_status,  # type: ignore[arg-type]
    ),
    "estimate_refund": RegisteredTool(
        name="estimate_refund",
        description="주문번호와 환불 사유로 예상 환불 가능 금액을 계산합니다.",
        args_model=RefundEstimateArgs,
        handler=estimate_refund,  # type: ignore[arg-type]
    ),
}


def dispatch_tool_call(name: str, raw_arguments: str) -> str:
    """도구 호출을 안전하게 검증·실행하고 JSON 문자열로 반환합니다."""
    tool = TOOLS.get(name)
    if tool is None:
        return json.dumps(
            {"error": f"허용되지 않거나 존재하지 않는 도구입니다: {name}"},
            ensure_ascii=False,
        )

    try:
        parsed_args = tool.args_model.model_validate_json(raw_arguments)
    except ValidationError as exc:
        return json.dumps(
            {
                "error": "도구 인자 검증에 실패했습니다.",
                "details": exc.errors(),
            },
            ensure_ascii=False,
        )

    try:
        result = tool.handler(parsed_args)
    except Exception as exc:
        # 실제 운영에서는 내부 스택 트레이스를 숨기고 error_id만 반환
        return json.dumps(
            {"error": f"도구 실행 중 오류 발생: {type(exc).__name__}"},
            ensure_ascii=False,
        )

    return json.dumps(result, ensure_ascii=False)


def run_tool_loop(
    client: OpenAI,
    user_query: str,
    *,
    model: str = "gpt-4.1-mini",
    max_steps: int = 5,
) -> str:
    messages: list[dict[str, Any]] = [
        {
            "role": "system",
            "content": (
                "당신은 이커머스 고객 지원 어시스턴트입니다. "
                "주문 상태나 환불 금액은 반드시 도구를 호출해 확인한 뒤 답하세요."
            ),
        },
        {"role": "user", "content": user_query},
    ]
    tool_specs = [tool.to_openai_spec() for tool in TOOLS.values()]

    for step in range(1, max_steps + 1):
        response = client.chat.completions.create(
            model=model,
            messages=messages,
            tools=tool_specs,
            tool_choice="auto",
            temperature=0.0,
        )
        msg = response.choices[0].message

        if not msg.tool_calls:
            return msg.content or ""

        # assistant의 tool_calls 메시지를 그대로 이력에 추가해야 ID 매칭이 유지됨
        messages.append(msg.model_dump(exclude_none=True))

        # 모델이 여러 도구를 병렬로 요청하면 모두 실행 후 각각 tool 메시지로 응답
        for tc in msg.tool_calls:
            tool_output = dispatch_tool_call(
                tc.function.name,
                tc.function.arguments,
            )
            messages.append(
                {
                    "role": "tool",
                    "tool_call_id": tc.id,
                    "content": tool_output,
                }
            )

    raise RuntimeError(f"도구 호출 루프가 최대 단계({max_steps})를 초과했습니다.")


if __name__ == "__main__":
    client = OpenAI()
    answer = run_tool_loop(
        client,
        "주문 ORD-1042 배송 상태랑, 단순변심으로 환불하면 얼마 받을 수 있는지 알려줘.",
    )
    print(answer)
```

실행 출력 예시:

```text
주문번호 ORD-1042 조회 결과입니다.
- 배송 상태: 배송중 (CJ대한통운, 예상 도착일: 2026-12-27)
- 단순변심 환불 예상 금액: 51,000원 (결제 금액 54,000원 중 반품 배송비 3,000원 차감)
```

---

## 6.4 병렬 호출(Parallel Tool Calls)과 `tool_choice` 제어

위 질문처럼 사용자가 배송 상태와 환불 금액을 한 번에 물으면 최신 모델은 한 턴에 두 개의 `tool_calls`를 동시에 반환합니다.

### 반드시 지켜야 할 메시지 규약

- `msg.tool_calls`에 2개의 호출이 있었다면, 다음 API 요청 전에 **두 개의 `tool_call_id` 모두에 대한 `role: "tool"` 메시지**가 들어가야 합니다. 하나라도 빠지면 API가 400 오류를 반환합니다.
- I/O 바운드 외부 API가 여러 개라면 `asyncio.gather()`로 병렬 실행해 전체 응답 지연을 크게 줄일 수 있습니다.

### `tool_choice` 옵션 활용

| 값 | 동작 | 사용 시점 |
| --- | --- | --- |
| `"auto"` | 모델이 도구 호출 여부를 스스로 결정 | 일반 대화형 어시스턴트 (기본값) |
| `"required"` | 최소 1개 이상의 도구 호출 강제 | 반드시 외부 근거로 답해야 하는 조회 흐름 |
| `{"type": "function", "function": {"name": "..."}}` | 특정 도구 호출 강제 | 워크플로 상 특정 단계에 진입했을 때 |
| `"none"` | 도구 호출 금지 | 최종 요약 단계 또는 쓰기 권한 차단 시 |

---

## 6.5 실무 보안·신뢰성 체크리스트

> [!CAUTION]
> LLM에게 **쓰기/삭제/결제/외부 발송** 도구를 바로 연결하는 것은 높은 위험을 동반합니다. 프롬프트 인젝션이나 파라미터 오인으로 치명적인 사고가 날 수 있습니다.

1. **최소 권한 원칙**: 조회용과 변경용 도구를 분리하고, 변경용 도구는 `dry_run=True` 확인 단계나 사용자 명시 승인 후에만 실행합니다.
2. **컨텍스트 기반 식별자 고정**: `user_id` 같은 보안 주체는 모델 파라미터로 받지 말고, 서버 세션/JWT에서 꺼내 핸들러에 직접 주입합니다. 모델이 다른 사용자의 `user_id`를 넘겨 조회하는 IDOR 취약점을 원천 차단할 수 있습니다.
3. **오류 메시지는 모델이 회복 가능하게 설계**: 스택 트레이스 대신 `{"error": "주문번호 형식이 올바르지 않습니다. ORD-숫자 형태로 입력하세요."}`처럼 짧고 행동 가능한 힌트를 돌려줍니다.
4. **타임아웃과 출력 크기 제한**: 외부 API가 50,000자짜리 JSON을 반환하면 컨텍스트 윈도우와 비용이 폭발합니다. 필요한 필드만 슬라이싱해서 모델에 돌려줍니다.
5. **반복 루프 상한(`max_steps`)**: 모델이 같은 도구를 같은 인자로 계속 부르는 무한 루프를 방지합니다.

---

## 요약

- Tool Calling은 모델이 외부 함수를 실행하는 것이 아니라 **호출 의도를 JSON으로 제안**하고 호스트 코드가 검증·실행하는 안전한 패턴입니다.
- Pydantic 모델을 스키마의 단일 소스로 삼고, 화이트리스트 레지스트리와 `ValidationError` → JSON 피드백을 갖춘 디스패처를 구현합니다.
- 병렬 `tool_calls`는 모든 `tool_call_id`에 빠짐없이 응답해야 하며, `max_steps`로 루프 폭주를 막습니다.
- `user_id` 같은 권한 식별자는 모델에 맡기지 말고 서버 세션에서 직접 주입해야 합니다.

## 연습문제

1. 위 예제에 `cancel_order(order_id, reason)` 도구를 추가하되, 실제 취소 대신 `{"status": "approval_required", ...}`를 반환해 사용자 확인을 거치는 Human-in-the-Loop 흐름으로 설계하세요.
2. `run_tool_loop()`를 `AsyncOpenAI` + `asyncio.gather()`로 리팩터링해 병렬 `tool_calls`를 동시에 실행하도록 개선하세요.
3. 동일 `(tool_name, arguments)` 조합이 루프 내에서 2번 이상 호출되면 “이미 조회한 결과입니다” 메시지를 돌려주어 중복 호출을 차단하는 가드를 추가하세요.
4. 외부 HTTP API 응답이 너무 클 때 핵심 키만 추리고 최대 문자 수를 자르는 `truncate_tool_output()` 유틸리티를 작성하세요.

[◀ 이전: 5장. 구조화 출력과 Pydantic 검증](ch05-구조화출력과Pydantic검증.md) | [📖 목차](00-목차.md) | [다음: 7장. 임베딩과 시맨틱 검색 기초 ▶](ch07-임베딩과시맨틱검색기초.md)
