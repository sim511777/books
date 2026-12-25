# 3장. LLM API 연동과 스트리밍

[◀ 이전: 2장. 토큰, 컨텍스트 윈도우, 모델 파라미터](ch02-토큰_컨텍스트윈도우_모델파라미터.md) | [📖 목차](00-목차.md) | [다음: 4장. 프롬프트 엔지니어링 실전 ▶](ch04-프롬프트엔지니어링실전.md)

---

로컬 스크립트에서 LLM API를 한 번 호출하는 것과, 수백 명의 사용자가 동시에 접속하는 백엔드 서비스에서 안정적으로 호출하는 것은 전혀 다른 문제입니다. 네트워크 지연, 일시적인 `429 Rate Limit` 오류, `503 Overloaded` 응답, 멈춰 버린 스트림, 벤더 장애까지 모두 대비해야 합니다.

이 장에서는 1장에서 정의한 `LLMClient` 인터페이스를 **OpenAI 호환 비동기 SDK**로 구현하고, **스트리밍(SSE)과 TTFT/TPS 측정**, **지수 백오프 재시도**, **동시성 제어**, **폴백 모델 라우팅**까지 프로덕션급 API 연동 계층을 완성합니다.

---

## 3.1 OpenAI 호환 표준 인터페이스와 멀티 벤더 전략

최근 LLM 생태계에서는 대부분의 클라우드·로컬 서빙 엔진이 **OpenAI Chat Completions 호환 API**(`POST /chat/completions`)를 지원합니다. 따라서 `openai` 패키지의 `AsyncOpenAI` 클라이언트에 `base_url`과 `api_key`만 주입하면 코드 변경 없이 다양한 모델을 사용할 수 있습니다.

| 제공자 / 엔진 | OpenAI 호환 `base_url` 예시 | 비고 |
| --- | --- | --- |
| OpenAI | `https://api.openai.com/v1` (기본값) | 최신 기능(Structured Outputs, Prompt Caching 등) 우선 지원 |
| Anthropic Claude | `https://api.anthropic.com/v1/` 또는 `anthropic` 전용 SDK | 프롬프트 캐싱·Extended Thinking 등 고유 기능은 전용 SDK가 유리 |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai/` | 긴 컨텍스트·멀티모달 작업에 강점, 고유 기능은 `google-genai` SDK 권장 |
| Ollama (로컬) | `http://localhost:11434/v1` | 개발·테스트·완전 폐쇄망 프로토타이핑 |
| vLLM (자체 서빙) | `http://gpu-server:8000/v1` | 사내 GPU 환경에서 높은 처리량(Batching) 서빙 |

> **Anthropic / Gemini 전용 SDK 메모:**
> - **Anthropic (`anthropic`):** `system` 프롬프트를 `messages` 리스트가 아닌 최상위 `system=` 인자로 분리해 전달하며, `max_tokens`가 필수 파라미터입니다.
> - **Google Gemini (`google-genai`):** `client.aio.models.generate_content(...)` 패턴으로 비동기 호출을 지원합니다.
> - 실무에서는 **기본 인터페이스는 `LLMClient` Protocol로 통일**하고, 특정 벤더의 고유 기능(예: 세밀한 캐싱 마커, 네이티브 PDF 입력)이 필요할 때만 해당 벤더 전용 어댑터를 추가하는 전략이 가장 깔끔합니다.

---

## 3.2 환경 설정 관리 (`pydantic-settings`)

API 키를 코드에 하드코딩하거나 곳곳에서 `os.getenv()`로 읽으면 누락·오타를 런타임이 되어서야 발견합니다. `pydantic-settings`로 앱 시작 시점에 설정을 검증합니다.

```python
# src/llm_app/config.py
from __future__ import annotations

from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

    llm_api_key: SecretStr = Field(..., description="LLM API 인증 키")
    llm_base_url: str | None = Field(default=None, description="OpenAI 호환 엔드포인트 URL")
    llm_model: str = Field(default="gpt-4o-mini", description="기본 생성 모델명")
    llm_fallback_model: str | None = Field(default=None, description="장애 시 대체 모델명")
    llm_timeout_seconds: float = Field(default=30.0, ge=1.0, le=300.0)
    llm_max_concurrency: int = Field(default=10, ge=1, le=200)
```

`.env.example`:

```bash
LLM_API_KEY=sk-replace-me
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4o-mini
LLM_FALLBACK_MODEL=
LLM_TIMEOUT_SECONDS=30.0
LLM_MAX_CONCURRENCY=10
```

> **보안 팁:** `SecretStr` 타입을 사용하면 실수로 `print(settings)` 또는 예외 트레이스백이 로그에 남아도 실제 API 키가 `**********`로 마스킹됩니다.

---

## 3.3 비동기 어댑터 + 타임아웃 + 지수 백오프 재시도

프로덕션에서 API 오류는 크게 **재시도해야 할 오류**와 **즉시 실패시켜야 할 오류**로 나뉩니다.

| 오류 유형 | HTTP 상태 / 예외 | 재시도 여부 | 이유 |
| --- | --- | --- | --- |
| 요청 한도 초과 | `429 RateLimitError` | **재시도 (O)** | 잠시 기다리면 토큰 버킷이 회복됨 |
| 일시적 서버 장애 | `500 / 502 / 503 / 504` | **재시도 (O)** | 업스트림 일시 과부하 |
| 연결/타임아웃 | `APIConnectionError`, `APITimeoutError` | **재시도 (O)** | 일시적 네트워크 흔들림 |
| 인증/권한 오류 | `401 / 403` | **즉시 실패 (X)** | 키가 틀려 재시도해도 동일 |
| 잘못된 요청 | `400 BadRequestError` | **즉시 실패 (X)** | 프롬프트·파라미터 버그 |

`tenacity` 라이브러리를 사용해 **지터(Jitter)가 포함된 지수 백오프**를 적용하면, 장애 회복 직후 수많은 클라이언트가 동시에 몰리는 *Thundering Herd* 현상을 방지할 수 있습니다.

```python
# src/llm_app/adapters/openai_llm.py
from __future__ import annotations

import logging
from collections.abc import AsyncIterator, Sequence

import httpx
from openai import (
    APIConnectionError,
    APITimeoutError,
    AsyncOpenAI,
    InternalServerError,
    RateLimitError,
)
from tenacity import (
    retry,
    retry_if_exception_type,
    stop_after_attempt,
    wait_random_exponential,
)

from llm_app.domain.models import LLMResponse, LLMUsage, Message

logger = logging.getLogger(__name__)

RETRYABLE_ERRORS = (
    RateLimitError,
    APITimeoutError,
    APIConnectionError,
    InternalServerError,
)


class OpenAICompatibleLLM:
    """OpenAI 호환 엔드포인트용 비동기 어댑터."""

    def __init__(
        self,
        *,
        api_key: str,
        model: str,
        base_url: str | None = None,
        timeout_seconds: float = 30.0,
    ) -> None:
        self.model = model
        # SDK 내부 자동 재시도를 끄고(max_retries=0), tenacity로 재시도 정책을 일원화
        self._client = AsyncOpenAI(
            api_key=api_key,
            base_url=base_url,
            max_retries=0,
            timeout=httpx.Timeout(timeout_seconds, connect=5.0),
        )

    @staticmethod
    def _to_api_messages(messages: Sequence[Message]) -> list[dict[str, str]]:
        return [{"role": m.role, "content": m.content} for m in messages]

    @retry(
        retry=retry_if_exception_type(RETRYABLE_ERRORS),
        wait=wait_random_exponential(multiplier=0.5, max=8.0),
        stop=stop_after_attempt(3),
        reraise=True,
    )
    async def generate(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> LLMResponse:
        resp = await self._client.chat.completions.create(
            model=self.model,
            messages=self._to_api_messages(messages),  # type: ignore[arg-type]
            temperature=temperature,
            max_tokens=max_tokens,
        )
        choice = resp.choices[0]
        usage = LLMUsage(
            input_tokens=resp.usage.prompt_tokens if resp.usage else 0,
            output_tokens=resp.usage.completion_tokens if resp.usage else 0,
        )
        return LLMResponse(
            content=choice.message.content or "",
            model=resp.model,
            usage=usage,
            finish_reason=choice.finish_reason,
            raw_metadata={"response_id": resp.id},
        )

    async def stream(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> AsyncIterator[str]:
        """토큰 조각을 SSE로 수신해 즉시 방출합니다."""
        stream = await self._client.chat.completions.create(
            model=self.model,
            messages=self._to_api_messages(messages),  # type: ignore[arg-type]
            temperature=temperature,
            max_tokens=max_tokens,
            stream=True,
            stream_options={"include_usage": True},
        )
        async for chunk in stream:
            if not chunk.choices:
                # stream_options={"include_usage": True} 시 마지막 청크는 choices가 비어 있고 usage만 포함
                continue
            delta = chunk.choices[0].delta.content
            if delta:
                yield delta

    async def aclose(self) -> None:
        await self._client.close()
```

> **중요 디테일:** `stream=True`로 호출할 때 마지막 청크의 `usage` 정보를 받으려면 `stream_options={"include_usage": True}`를 켜고, `if not chunk.choices:` 분기로 빈 `choices` 청크를 안전하게 처리해야 `IndexError`를 피할 수 있습니다. (일부 구형 OpenAI 호환 로컬 서버는 `stream_options`를 지원하지 않을 수 있으므로 필요 시 옵션으로 제어합니다.)

---

## 3.4 스트리밍과 체감 지연 시간 지표(TTFT, TPS)

사용자는 전체 답변이 5초 걸리더라도 **첫 글자가 0.5초 안에 뜨기 시작하면 훨씬 빠르다고 느낍니다.** 따라서 LLM 서비스의 지연 시간은 단일 평균값이 아니라 아래 3가지 지표로 나누어 측정해야 합니다.

| 지표 | 의미 | 목표 감각(대화형 서비스) |
| --- | --- | --- |
| **TTFT** (Time To First Token) | 요청 전송부터 **첫 토큰 수신**까지 걸린 시간 | 1.0초 이하 (RAG는 검색 포함 1.5~2.0초) |
| **TPS** (Tokens Per Second) | 첫 토큰 이후 초당 생성되는 토큰 수 | 30+ tokens/sec (사람 읽기 속도 이상) |
| **E2E Latency** | 요청 전송부터 마지막 토큰 수신까지 총 시간 | 답변 길이에 비례 |

### 실습: 스트리밍 실행 및 TTFT / 총 소요 시간 측정

```python
# ch03_streaming_metrics.py
from __future__ import annotations

import asyncio
import time
from collections.abc import Sequence

from llm_app.adapters.openai_llm import OpenAICompatibleLLM
from llm_app.config import Settings
from llm_app.domain.models import Message


async def stream_with_metrics(
    client: OpenAICompatibleLLM,
    messages: Sequence[Message],
) -> str:
    start = time.perf_counter()
    first_token_at: float | None = None
    chunks: list[str] = []

    async for token in client.stream(messages, temperature=0.2, max_tokens=512):
        if first_token_at is None:
            first_token_at = time.perf_counter()
        chunks.append(token)
        print(token, end="", flush=True)

    end = time.perf_counter()
    print()

    ttft_ms = (first_token_at - start) * 1000 if first_token_at else 0.0
    total_ms = (end - start) * 1000
    print(f"\n[Metrics] TTFT={ttft_ms:.0f}ms | Total={total_ms:.0f}ms | Chunks={len(chunks)}")
    return "".join(chunks)


async def main() -> None:
    settings = Settings()  # .env에서 로드
    llm = OpenAICompatibleLLM(
        api_key=settings.llm_api_key.get_secret_value(),
        model=settings.llm_model,
        base_url=settings.llm_base_url,
        timeout_seconds=settings.llm_timeout_seconds,
    )
    try:
        messages = [
            Message(role="system", content="간결하고 명확한 한국어로 답변하세요."),
            Message(role="user", content="RAG에서 스트리밍 응답이 중요한 이유를 3가지로 요약해 주세요."),
        ]
        await stream_with_metrics(llm, messages)
    finally:
        await llm.aclose()


if __name__ == "__main__":
    asyncio.run(main())
```

출력 예시:

```text
1. 사용자가 첫 글자를 빠르게 보게 되어 체감 대기 시간이 크게 줄어듭니다.
2. 긴 답변 생성 도중 잘못된 방향이면 사용자가 즉시 중단하고 질문을 수정할 수 있습니다.
3. 서버가 전체 응답을 메모리에 버퍼링하지 않고 바로 전달해 연결 안정성이 높아집니다.

[Metrics] TTFT=482ms | Total=1690ms | Chunks=54
```

### FastAPI에서 SSE(Server-Sent Events)로 프런트엔드에 전달하기

웹 서비스에서는 `StreamingResponse`로 토큰을 그대로 흘려보낼 수 있습니다.

```python
import json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


@app.post("/chat/stream")
async def chat_stream(prompt: str):
    async def event_generator():
        messages = [Message(role="user", content=prompt)]
        async for delta in llm.stream(messages):
            payload = json.dumps({"delta": delta}, ensure_ascii=False)
            yield f"data: {payload}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

> **운영 팁:** Nginx나 API 게이트웨이를 앞에 두면 기본적으로 응답을 버퍼링해 스트리밍이 한꺼번에 쏟아질 수 있습니다. SSE 응답 헤더에 `X-Accel-Buffering: no` 및 `Cache-Control: no-cache`를 추가하세요.

---

## 3.5 배치 동시성 제어와 폴백 라우팅

### `asyncio.Semaphore`로 안전한 병렬 호출

문서 200건을 요약하거나 평가 데이터셋 100건을 돌릴 때 `asyncio.gather()`로 한꺼번에 호출하면 즉시 `429 Rate Limit` 폭탄을 맞습니다. `Semaphore`로 동시 실행 수를 제한합니다.

```python
import asyncio
from collections.abc import Awaitable, Callable, Sequence
from typing import TypeVar

T = TypeVar("T")
R = TypeVar("R")


async def map_with_concurrency(
    items: Sequence[T],
    worker: Callable[[T], Awaitable[R]],
    *,
    max_concurrency: int = 5,
) -> list[R]:
    sem = asyncio.Semaphore(max_concurrency)

    async def _run(item: T) -> R:
        async with sem:
            return await worker(item)

    return await asyncio.gather(*(_run(item) for item in items))
```

### 폴백 모델 라우팅 (Primary → Secondary)

주력 모델이 장애이거나 `RateLimitError`가 재시도 횟수를 초과했을 때 예비 모델(또는 다른 제공자)로 자동 전환하면 가용성이 크게 올라갑니다.

```python
from llm_app.domain.models import LLMResponse, Message
from llm_app.ports.llm import LLMClient


class FallbackLLMClient:
    def __init__(self, primary: LLMClient, fallback: LLMClient) -> None:
        self._primary = primary
        self._fallback = fallback

    async def generate(
        self,
        messages: Sequence[Message],
        *,
        temperature: float = 0.0,
        max_tokens: int = 1024,
    ) -> LLMResponse:
        try:
            return await self._primary.generate(
                messages, temperature=temperature, max_tokens=max_tokens
            )
        except Exception as exc:
            logger.warning("Primary LLM failed (%s). Falling back to secondary.", exc)
            return await self._fallback.generate(
                messages, temperature=temperature, max_tokens=max_tokens
            )
```

> **주의:** 스트리밍 응답 도중 절반쯤 출력된 상태에서 폴백 모델로 전환하면 문장이 앞뒤가 맞지 않게 이어집니다. 폴백은 **첫 토큰을 보내기 전(연결/초기 응답 실패 시)**에만 수행하는 것이 원칙입니다.

---

## 3.6 자주 빠지는 함정과 모범 사례

- **함정 1: SDK 기본 재시도(`max_retries=2`)와 `tenacity` 재시도(3회)가 곱해져 총 9번 호출된다.**
  - *권장:* `AsyncOpenAI(..., max_retries=0)`으로 끄고 재시도 정책을 한 계층에서만 관리합니다.
- **함정 2: FastAPI `async def` 엔드포인트 안에서 동기 `OpenAI()` 클라이언트를 호출해 이벤트 루프를 블로킹한다.**
  - *권장:* 비동기 웹 서버에서는 항상 `AsyncOpenAI`를 사용합니다.
- **함정 3: API 타임아웃을 설정하지 않아 멈춘 요청이 워커 풀을 고갈시킨다.**
  - *권장:* `connect=5.0`, `read/total=30.0`처럼 명시적인 타임아웃을 지정합니다.
- **함정 4: 스트리밍 응답에 `json.dumps` 대신 문자열 연결로 SSE를 조립해 줄바꿈 문자(`\n`)에서 프로토콜이 깨진다.**
  - *권장:* 항상 JSON으로 직렬화해 `data: {...}\n\n` 형식으로 전송합니다.

---

## 요약

- `AsyncOpenAI`에 `base_url`을 주입하는 패턴으로 클라우드·로컬 모델을 손쉽게 교체하고, 벤더 고유 기능이 필요할 때만 전용 어댑터를 추가합니다.
- `pydantic-settings`와 `SecretStr`로 설정과 API 키를 안전하게 관리합니다.
- `tenacity` 지수 백오프(지터 포함)로 재시도 가능한 오류(`429`, `5xx`, 네트워크/타임아웃)만 선택적으로 재시도하고, SDK 기본 재시도는 꺼둡니다.
- 대화형 UX에서는 **TTFT**와 **TPS**를 핵심 지연 지표로 삼아 SSE 스트리밍을 적용하고, 배치 작업은 `asyncio.Semaphore`로 동시성을 제한합니다.

---

## 연습문제

1. **TTFT + TPS 동시 측정:** 3.4절의 `stream_with_metrics()`에 `tiktoken` 토큰 카운터(또는 `include_usage` 마지막 청크의 `usage`)를 추가해 `TPS(Tokens Per Second)`까지 함께 출력하도록 확장하세요.
2. **스트리밍 중단 취소:** FastAPI SSE 엔드포인트에서 클라이언트가 연결을 끊었을 때(`await request.is_disconnected()`) LLM 스트림 소비를 즉시 중단해 불필요한 출력 토큰 비용을 아끼는 로직을 추가해 보세요.
3. **로컬 모델 연동 테스트:** Ollama(또는 LM Studio/vLLM)가 설치되어 있다면 `.env`의 `LLM_BASE_URL`과 `LLM_MODEL`만 변경해 `OpenAICompatibleLLM` 코드를 한 줄도 고치지 않고 동일한 스트리밍 예제를 실행해 보세요.

---

[◀ 이전: 2장. 토큰, 컨텍스트 윈도우, 모델 파라미터](ch02-토큰_컨텍스트윈도우_모델파라미터.md) | [📖 목차](00-목차.md) | [다음: 4장. 프롬프트 엔지니어링 실전 ▶](ch04-프롬프트엔지니어링실전.md)
