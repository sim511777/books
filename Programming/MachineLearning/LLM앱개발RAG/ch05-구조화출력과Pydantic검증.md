# 5장. 구조화 출력과 Pydantic 검증

[◀ 이전: 4장. 프롬프트 엔지니어링 실전](ch04-프롬프트엔지니어링실전.md) | [📖 목차](00-목차.md) | [다음: 6장. 함수 호출(Tool Calling)과 외부 연동 ▶](ch06-함수호출_ToolCalling과외부연동.md)

프롬프트로 “JSON으로 답해 주세요”라고 요청하는 것만으로는 프로덕션 시스템을 지탱하기 어렵습니다. 모델이 코드 블록 마크다운(```` ```json ... ``` ````)을 덧붙이거나, 숫자 필드를 문자열로 반환하거나, 허용되지 않은 enum 값을 만들어 내면 다운스트림 API와 DB 적재가 즉시 깨집니다.

이 장에서는 **Pydantic v2**를 중심으로 스키마 설계, JSON Mode와 Structured Outputs의 차이, 자동 검증 및 재시도(Retry with Feedback) 루프, 그리고 스트리밍·부분 파싱 패턴을 실전 코드로 구현합니다.

---

## 5.1 JSON Mode vs Structured Outputs

LLM API가 JSON을 보장하는 방식은 크게 두 단계로 나뉩니다.

| 방식 | 보장 수준 | 한계 | 적합한 용도 |
| --- | --- | --- | --- |
| **프롬프트 요청** | 없음 (권고 수준) | 마크다운 래핑, 설명 문구 혼입 빈번 | 빠른 프로토타입 |
| **JSON Mode** (`response_format={"type": "json_object"}`) | 유효한 JSON **문법**만 보장 | 키 누락, 타입 불일치, enum 이탈 가능 | 스키마가 매우 유연한 응답 |
| **Structured Outputs** (`json_schema` / `parse`) | 지정한 **JSON Schema 준수** 보장 (Constrained Decoding) | 일부 복잡한 정규식/검증 규칙은 지원 제한 | 프로덕션 파이프라인, DB 적재, UI 바인딩 |

> [!IMPORTANT]
> Structured Outputs를 사용하더라도 **비즈니스 규칙 검증(예: 시작일 <= 종료일, 합계 금액 일치, 허용 도메인 검사)**은 여전히 애플리케이션 코드의 Pydantic validator에서 수행해야 합니다. JSON Schema는 형식과 타입을 지켜 줄 뿐 의미적 정합성까지 자동으로 보장하지는 않습니다.

---

## 5.2 Pydantic v2로 견고한 출력 스키마 설계하기

LLM에게 전달되는 스키마는 단순한 데이터 컨테이너가 아니라 **“모델이 읽는 명세서”**입니다. `Field(description=...)`, `Literal`, `Enum`, `Annotated`를 적절히 활용하면 별도 프롬프트 설명을 길게 쓰지 않아도 추출 정확도가 크게 올라갑니다.

```python
from datetime import date
from enum import StrEnum
from pydantic import BaseModel, Field, field_validator, model_validator


class Priority(StrEnum):
    P1 = "P1"
    P2 = "P2"
    P3 = "P3"


class Category(StrEnum):
    NETWORK = "네트워크"
    ACCESS = "계정/권한"
    SOFTWARE = "소프트웨어"
    HARDWARE = "하드웨어"
    OTHER = "기타"


class ActionItem(BaseModel):
    owner: str = Field(description="담당자 이름 또는 팀명. 불명확하면 '미지정'")
    task: str = Field(min_length=2, max_length=200, description="수행할 구체적 조치")
    due_date: date | None = Field(default=None, description="YYYY-MM-DD 형식의 목표 기한")


class TicketAnalysis(BaseModel):
    summary: str = Field(min_length=5, max_length=120, description="핵심 이슈 1줄 요약")
    category: Category = Field(description="가장 적합한 장애/요청 카테고리")
    priority: Priority = Field(description="영향도 기반 우선순위")
    affected_users: int = Field(ge=0, description="추정 영향 사용자 수. 모르면 0")
    confidence: float = Field(ge=0.0, le=1.0, description="분류 확신도 (0.0~1.0)")
    needs_escalation: bool = Field(description="즉시 상위 담당자 호출이 필요한지 여부")
    action_items: list[ActionItem] = Field(
        default_factory=list,
        max_length=5,
        description="즉시 실행 가능한 후속 조치 목록",
    )

    @field_validator("summary")
    @classmethod
    def strip_summary(cls, value: str) -> str:
        return value.strip().rstrip(".")

    @model_validator(mode="after")
    def validate_escalation_rule(self) -> "TicketAnalysis":
        if self.priority == Priority.P1 and not self.needs_escalation:
            raise ValueError("P1 우선순위 티켓은 needs_escalation이 true여야 합니다.")
        return self
```

위 스키마가 모델에 전달되는 JSON Schema는 `TicketAnalysis.model_json_schema()`로 바로 확인할 수 있습니다.

```python
import json

print(json.dumps(TicketAnalysis.model_json_schema(), ensure_ascii=False, indent=2))
```

### 스키마 설계 팁

- **설명(`description`)은 짧고 판별 기준 중심으로**: `"우선순위"` 대신 `"P1: 다수 업무 중단, P2: 단일 업무 차단, P3: 단순 문의"`처럼 경계를 적습니다.
- **불명확한 값은 Optional(`| None`)로 허용**: 억지로 필수(required)로 두면 모델이 날짜나 담당자를 환각으로 채워 넣습니다.
- **리스트 상한선 명시**: `max_length=5`처럼 적당한 상한을 두면 모델이 장황하게 항목을 늘리는 현상을 억제할 수 있습니다.
- **필드 순서 고려**: LLM은 토큰을 앞에서부터 순차 생성합니다. 따라서 `reason`/`summary`처럼 근거를 먼저 배치하고 `category`/`priority` 같은 최종 판정을 뒤에 두면(일종의 경량 CoT) 정확도가 더 안정적입니다.

---

## 5.3 OpenAI SDK로 Structured Outputs 호출하기

OpenAI Python SDK는 `client.beta.chat.completions.parse()`(또는 Responses API의 `client.responses.parse()`)를 통해 Pydantic 모델을 직접 넘기고 검증된 인스턴스를 바로 받을 수 있습니다.

```python
from openai import OpenAI

client = OpenAI()


def analyze_ticket(ticket_text: str) -> TicketAnalysis:
    completion = client.beta.chat.completions.parse(
        model="gpt-4.1-mini",
        temperature=0.0,
        messages=[
            {
                "role": "system",
                "content": (
                    "당신은 IT 운영 센터의 티켓 분석기입니다. "
                    "제공된 티켓 내용만 근거로 분석하며, 없는 정보는 추정하지 마세요."
                ),
            },
            {"role": "user", "content": ticket_text},
        ],
        response_format=TicketAnalysis,
    )

    message = completion.choices[0].message
    if message.refusal:
        raise RuntimeError(f"모델이 응답을 거부했습니다: {message.refusal}")
    if message.parsed is None:
        raise ValueError("구조화 파싱 결과가 비어 있습니다.")
    return message.parsed


if __name__ == "__main__":
    sample = (
        "오전 9시 10분부터 본사 3층과 재택 근무자 약 120명이 사내 VPN에 접속할 수 없습니다. "
        "네트워크 팀에서 게이트웨이 상태를 즉시 점검해 주세요."
    )
    result = analyze_ticket(sample)
    print(result.model_dump_json(indent=2))
```

실행 출력 예시:

```json
{
  "summary": "본사 3층 및 재택 근무자 약 120명 사내 VPN 접속 불가",
  "category": "네트워크",
  "priority": "P1",
  "affected_users": 120,
  "confidence": 0.96,
  "needs_escalation": true,
  "action_items": [
    {
      "owner": "네트워크 팀",
      "task": "사내 VPN 게이트웨이 상태 즉시 점검",
      "due_date": null
    }
  ]
}
```

> [!TIP]
> `message.refusal` 확인은 필수입니다. 안전 정책에 걸려 모델이 거절할 때 JSON 스키마 대신 refusal 텍스트가 반환되므로, 이를 처리하지 않으면 `None` 참조 오류로 이어집니다.

---

## 5.4 검증 실패 시 피드백 기반 재시도 루프

Structured Outputs를 지원하지 않는 오픈소스/로컬 모델, 타사 API, 또는 Pydantic의 `@model_validator` 비즈니스 규칙 실패를 다루려면 **오류 메시지를 모델에게 되돌려 수정하게 하는 재시도 루프(Self-Correction Retry)**가 필수입니다.

```python
import json
import re
from typing import TypeVar
from openai import OpenAI
from pydantic import BaseModel, ValidationError

T = TypeVar("T", bound=BaseModel)

CODE_FENCE_RE = re.compile(r"^```(?:json)?\s*|\s*```$", re.IGNORECASE)


def extract_json_text(raw: str) -> str:
    """마크다운 코드 펜스를 제거하고 순수 JSON 문자열을 반환합니다."""
    cleaned = raw.strip()
    cleaned = CODE_FENCE_RE.sub("", cleaned).strip()
    # 앞뒤 설명 문구가 섞인 경우 첫 '{'와 마지막 '}' 사이를 추출
    start = cleaned.find("{")
    end = cleaned.rfind("}")
    if start != -1 and end != -1 and end > start:
        return cleaned[start : end + 1]
    return cleaned


def generate_validated_model(
    client: OpenAI,
    *,
    model: str,
    system_prompt: str,
    user_prompt: str,
    schema_cls: type[T],
    max_retries: int = 2,
) -> T:
    schema_json = json.dumps(schema_cls.model_json_schema(), ensure_ascii=False)
    messages: list[dict[str, str]] = [
        {
            "role": "system",
            "content": (
                f"{system_prompt}\n\n"
                "반드시 아래 JSON Schema를 만족하는 순수 JSON 객체 하나만 출력하세요.\n"
                f"<schema>\n{schema_json}\n</schema>"
            ),
        },
        {"role": "user", "content": user_prompt},
    ]

    last_error: Exception | None = None
    for attempt in range(1, max_retries + 2):
        response = client.chat.completions.create(
            model=model,
            messages=messages,
            temperature=0.0,
            response_format={"type": "json_object"},
        )
        raw_text = response.choices[0].message.content or ""
        json_text = extract_json_text(raw_text)

        try:
            return schema_cls.model_validate_json(json_text)
        except ValidationError as exc:
            last_error = exc
            if attempt > max_retries:
                break

            error_summary = [
                {
                    "field": ".".join(str(p) for p in err["loc"]),
                    "message": err["msg"],
                    "input": err.get("input"),
                }
                for err in exc.errors()
            ]
            messages.append({"role": "assistant", "content": raw_text})
            messages.append(
                {
                    "role": "user",
                    "content": (
                        "이전 출력이 검증에 실패했습니다. 아래 오류만 수정하여 "
                        "유효한 JSON 전체를 다시 출력하세요.\n"
                        f"{json.dumps(error_summary, ensure_ascii=False)}"
                    ),
                }
            )

    raise RuntimeError(
        f"최대 재시도({max_retries}회) 후에도 {schema_cls.__name__} 검증에 실패했습니다."
    ) from last_error
```

### 재시도 루프 운영 시 주의점

- **무한 재시도 금지**: `max_retries=2` 내외가 적당합니다. 3번 연속 같은 오류로 실패하면 프롬프트/스키마 자체의 모순일 가능성이 높습니다.
- **비용과 지연 시간 기록**: 재시도가 발생한 비율(`retry_rate`)을 메트릭으로 수집하세요. 이 수치가 5%를 넘기면 스키마 설명을 개선해야 한다는 신호입니다.
- **실패 폴백 전략**: 최종 실패 시 서비스가 크래시되지 않도록 “수동 검토 큐(dead-letter queue) 적재” 또는 “기본 응답 반환” 경로를 둡니다.

---

## 5.5 복합 문서 추출과 중첩 스키마 패턴

실무에서는 계약서, 이력서, 인보이스처럼 **단일 객체 안에 배열·중첩 객체·출처 인용**이 함께 들어가는 경우가 많습니다. 이때 각 추출 항목에 `evidence`(원문 근거) 필드를 추가하면 환각을 빠르게 검출할 수 있습니다.

```python
from pydantic import BaseModel, Field


class ExtractedClause(BaseModel):
    topic: str = Field(description="조항 주제 (예: 계약기간, 해지조건, 위약금)")
    summary: str = Field(description="조항 핵심 내용 요약")
    risk_level: str = Field(pattern="^(낮음|보통|높음)$", description="법무 검토 위험도")
    evidence: str = Field(description="원문에서 그대로 발췌한 근거 문장")


class ContractSummary(BaseModel):
    title: str = Field(description="계약서 제목")
    counterparty: str | None = Field(default=None, description="상대방 법인/기관명")
    clauses: list[ExtractedClause] = Field(default_factory=list)
```

> [!NOTE]
> `evidence` 필드를 코드에서 원문 텍스트(`evidence in source_text`)와 대조하면, LLM이 조항을 지어냈는지 여부를 추가 LLM 호출 없이 1ms 안에 필터링할 수 있습니다.

### `instructor` 같은 라이브러리 활용 여부

팀 규모가 커지면 위 재시도·검증 패턴을 추상화한 `instructor`나 프레임워크 내장 `with_structured_output()`을 도입할 수 있습니다. 다만 어떤 라이브러리를 쓰더라도 내부 원리는 **“JSON Schema 주입 → Constrained Decoding 또는 JSON Mode → Pydantic 검증 → 에러 피드백 재시도”**로 동일합니다.

---

## 요약

- 프로덕션 환경에서는 단순 프롬프트 요청 대신 **Structured Outputs(JSON Schema 기반)**와 **Pydantic v2**를 결합합니다.
- 스키마의 `Field(description=...)`, `Optional`, `Enum`, `model_validator`는 모델과 코드 양쪽의 계약서 역할을 합니다.
- `model_validator`와 같은 비즈니스 규칙 실패에 대비해 **오류 피드백 기반의 제한된 재시도 루프**와 `refusal` 분기를 반드시 구현합니다.
- `evidence` 원문 발췌 필드를 두면 구조화 추출 결과의 환각을 저렴하게 자동 검증할 수 있습니다.

## 연습문제

1. 뉴스 기사 본문에서 `제목`, `발행일(date | None)`, `핵심 인물 리스트`, `감성(긍정/중립/부정)`, `3줄 요약`을 추출하는 Pydantic v2 모델을 정의하세요.
2. 위 모델에 `@model_validator`를 추가해 “감성이 `부정`일 때는 반드시 `negative_reason` 필드가 비어 있지 않아야 한다”는 규칙을 검증하세요.
3. 5.4절의 `generate_validated_model()`을 확장해 재시도 횟수와 소요 시간(ms)을 함께 반환하도록 수정하세요.
4. `ContractSummary`의 각 `ExtractedClause.evidence`가 실제 원문에 존재하는지 검사하고, 존재하지 않으면 경고 플래그를 남기는 검증 함수를 작성하세요.

[◀ 이전: 4장. 프롬프트 엔지니어링 실전](ch04-프롬프트엔지니어링실전.md) | [📖 목차](00-목차.md) | [다음: 6장. 함수 호출(Tool Calling)과 외부 연동 ▶](ch06-함수호출_ToolCalling과외부연동.md)
