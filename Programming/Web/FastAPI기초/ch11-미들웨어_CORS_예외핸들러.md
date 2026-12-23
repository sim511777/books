# 11장. 미들웨어, CORS, 예외 핸들러

[◀ 이전: 10장. 권한 인가와 OAuth2](ch10-권한인가와OAuth2.md) | [📖 목차](00-목차.md) | [다음: 12장. 파일 업로드와 백그라운드 작업 ▶](ch12-파일업로드와백그라운드작업.md)

비즈니스 로직과 별개로 모든 요청·응답에 공통으로 적용해야 하는 **횡단 관심사(cross-cutting concerns)** — 로깅, 요청 ID 추적, 응답 시간 측정, CORS 헤더, 일관된 에러 응답 — 는 FastAPI의 **미들웨어(Middleware)** 와 **전역 예외 핸들러(Exception Handler)** 로 처리합니다. 이 장에서는 성능 함정이 없는 순수 ASGI 미들웨어 작성법, 안전한 `CORSMiddleware` 설정, `contextvars` 기반 Request ID 추적, 그리고 일관된 에러 응답 규격을 구현합니다.

---

## 11.1 미들웨어 실행 순서와 양파(Onion) 모델

FastAPI에서 미들웨어는 Starlette 위에 쌓인 **양파 모델**로 동작합니다. 가장 나중에 등록된(`add_middleware`) 미들웨어가 가장 바깥쪽에서 요청을 먼저 받고, 응답을 가장 나중에 내보냅니다.

```mermaid
flowchart LR
    C["클라이언트"] --> M2["CORSMiddleware (나중 등록)"]
    M2 --> M1["RequestID + Timing (먼저 등록)"]
    M1 --> R["FastAPI 라우터 & 예외 핸들러"]
    R --> M1
    M1 --> M2
    M2 --> C
```

```python
app.add_middleware(RequestContextMiddleware)  # 안쪽 (라우터에 가까움)
app.add_middleware(CORSMiddleware, ...)       # 바깥쪽 (가장 먼저 실행)
```

> [!IMPORTANT]
> `CORSMiddleware`를 가장 바깥쪽에 두어야 내부 미들웨어나 예외 핸들러가 에러 응답을 반환할 때도 CORS 헤더가 누락되지 않습니다.

---

## 11.2 순수 ASGI 미들웨어 vs `BaseHTTPMiddleware`

FastAPI에서 커스텀 미들웨어를 작성하는 방법은 크게 두 가지입니다.

| 비교 항목 | `BaseHTTPMiddleware` (`@app.middleware("http")`) | 순수 ASGI 미들웨어 (`__call__(scope, receive, send)`) |
|---|---|---|
| 구현 난이도 | 매우 쉬움 | 약간 높음 (보일러플레이트 존재) |
| 성능 오버헤드 | 내부 태스크 그룹 및 스트림 래핑으로 상대적 오버헤드 큼 | 오버헤드 최소 |
| 스트리밍 / SSE / WebSocket | 스트리밍 응답 버퍼링·지연 문제 발생 가능 | 완벽 지원 |
| `contextvars` / 예외 처리 | 예외 전파 및 컨텍스트 격리 이슈가 종종 발생 | 예측 가능하고 명확함 |

프로덕션에서 모든 요청마다 거치는 로깅·트레이싱·보안 헤더 미들웨어는 **순수 ASGI 미들웨어**로 작성하는 것이 권장됩니다.

---

## 11.3 Request ID 추적과 응답 시간 로깅 (순수 ASGI)

`contextvars.ContextVar`를 사용하면 비동기 코루틴이 수백 개 동시에 실행되어도 각 요청의 `request_id`가 서로 섞이지 않고 로그와 응답 헤더에 정확히 기록됩니다.

```python
# app/core/middleware.py
import logging
import time
import uuid
from contextvars import ContextVar

from starlette.types import ASGIApp, Message, Receive, Scope, Send

logger = logging.getLogger("app.access")

request_id_ctx: ContextVar[str] = ContextVar("request_id", default="-")


def get_request_id() -> str:
    return request_id_ctx.get()


class RequestContextMiddleware:
    """요청별 X-Request-ID 부여, 처리 시간 측정 및 접근 로그를 남기는 순수 ASGI 미들웨어."""

    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        # HTTP 요청만 처리하고 WebSocket/lifespan은 그대로 통과
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        headers = dict(scope.get("headers", []))
        raw_req_id = headers.get(b"x-request-id")
        req_id = raw_req_id.decode("latin-1") if raw_req_id else str(uuid.uuid4())

        # state에 저장해 라우트나 예외 핸들러에서도 request.state.request_id로 접근 가능
        scope.setdefault("state", {})["request_id"] = req_id
        token = request_id_ctx.set(req_id)

        start = time.perf_counter()
        status_code = 500

        async def send_wrapper(message: Message) -> None:
            nonlocal status_code
            if message["type"] == "http.response.start":
                status_code = message["status"]
                elapsed_ms = (time.perf_counter() - start) * 1000
                resp_headers = list(message.get("headers", []))
                resp_headers.append((b"x-request-id", req_id.encode("latin-1")))
                resp_headers.append((b"x-process-time-ms", f"{elapsed_ms:.2f}".encode("latin-1")))
                message["headers"] = resp_headers
            await send(message)

        try:
            await self.app(scope, receive, send_wrapper)
        finally:
            elapsed_ms = (time.perf_counter() - start) * 1000
            logger.info(
                "%s %s -> %d (%.2fms) request_id=%s",
                scope.get("method"),
                scope.get("path"),
                status_code,
                elapsed_ms,
                req_id,
            )
            request_id_ctx.reset(token)
```

요청 처리 후 응답 헤더 예시:

```text
HTTP/1.1 200 OK
content-type: application/json
x-request-id: 9b2f4e12-8b91-4d76-a0d4-6e3f0f1a2c33
x-process-time-ms: 14.82
```

> [!TIP]
> API 게이트웨이나 프록시(Nginx, ALB)가 이미 `X-Request-ID`를 붙여 보낸다면 위 코드처럼 기존 값을 이어받아 분산 추적(distributed tracing)을 연결합니다.

---

## 11.4 `CORSMiddleware` 안전한 설정

브라우저는 다른 출처(scheme + host + port)로 API를 호출할 때 동일 출처 정책(SOP)에 따라 요청을 차단하거나 사전 요청(preflight `OPTIONS`)을 보냅니다.

```python
# app/core/config.py (CORS 항목 추가)
class Settings(BaseSettings):
    CORS_ORIGINS: list[str] = ["http://localhost:3000", "http://localhost:5173"]
```

```python
# app/main.py (CORS 등록)
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "X-Request-ID"],
    expose_headers=["X-Request-ID", "X-Process-Time-Ms"],
    max_age=600,
)
```

핵심 주의사항:

- **`allow_origins=["*"]`와 `allow_credentials=True`는 함께 쓸 수 없습니다.** 브라우저가 보안상 응답을 차단합니다. 프로덕션에서는 반드시 허용 도메인을 명시적으로 나열하세요.
- **`expose_headers`**: 프론트엔드 JavaScript가 커스텀 응답 헤더(`X-Request-ID` 등)를 `response.headers.get()`으로 읽을 수 있도록 허용합니다.
- **`max_age=600`**: 브라우저가 preflight `OPTIONS` 결과를 10분간 캐싱해 불필요한 왕복 요청을 줄입니다.

---

## 11.5 전역 예외 핸들러와 일관된 에러 응답

기본 FastAPI는 예외 종류에 따라 응답 형식이 제각각입니다(`HTTPException`은 `{"detail": "..."}`, `RequestValidationError`는 `{"detail": [...]}`). 클라이언트와 운영팀 모두 쉽게 처리할 수 있도록 **통일된 에러 스키마**를 정의합니다.

### 표준 에러 응답 포맷

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "게시글을 찾을 수 없습니다.",
    "request_id": "9b2f4e12-8b91-4d76-a0d4-6e3f0f1a2c33",
    "details": null
  }
}
```

### 도메인 예외 계층과 핸들러 등록

```python
# app/core/exceptions.py
import logging
from typing import Any

from fastapi import FastAPI, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

from app.core.middleware import get_request_id

logger = logging.getLogger("app.errors")


class AppException(Exception):
    """비즈니스 로직에서 발생시키는 공통 도메인 예외."""

    def __init__(
        self,
        code: str,
        message: str,
        status_code: int = status.HTTP_400_BAD_REQUEST,
        details: Any = None,
    ) -> None:
        self.code = code
        self.message = message
        self.status_code = status_code
        self.details = details
        super().__init__(message)


class ResourceNotFoundError(AppException):
    def __init__(self, resource: str = "리소스") -> None:
        super().__init__(
            code="RESOURCE_NOT_FOUND",
            message=f"{resource}을(를) 찾을 수 없습니다.",
            status_code=status.HTTP_404_NOT_FOUND,
        )


def _error_response(
    status_code: int,
    code: str,
    message: str,
    request: Request,
    details: Any = None,
    headers: dict[str, str] | None = None,
) -> JSONResponse:
    req_id = getattr(request.state, "request_id", None) or get_request_id()
    return JSONResponse(
        status_code=status_code,
        content={
            "error": {
                "code": code,
                "message": message,
                "request_id": req_id,
                "details": details,
            }
        },
        headers=headers,
    )


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppException)
    async def app_exception_handler(request: Request, exc: AppException) -> JSONResponse:
        return _error_response(
            status_code=exc.status_code,
            code=exc.code,
            message=exc.message,
            request=request,
            details=exc.details,
        )

    @app.exception_handler(StarletteHTTPException)
    async def http_exception_handler(
        request: Request, exc: StarletteHTTPException
    ) -> JSONResponse:
        return _error_response(
            status_code=exc.status_code,
            code=f"HTTP_{exc.status_code}",
            message=str(exc.detail),
            request=request,
            headers=getattr(exc, "headers", None),
        )

    @app.exception_handler(RequestValidationError)
    async def validation_exception_handler(
        request: Request, exc: RequestValidationError
    ) -> JSONResponse:
        simplified = [
            {
                "field": ".".join(str(loc) for loc in err["loc"]),
                "message": err["msg"],
                "type": err["type"],
            }
            for err in exc.errors()
        ]
        return _error_response(
            status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
            code="VALIDATION_ERROR",
            message="요청 입력값 검증에 실패했습니다.",
            request=request,
            details=simplified,
        )

    @app.exception_handler(Exception)
    async def unhandled_exception_handler(request: Request, exc: Exception) -> JSONResponse:
        req_id = getattr(request.state, "request_id", None) or get_request_id()
        logger.exception("Unhandled error request_id=%s path=%s", req_id, request.url.path)
        return _error_response(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            code="INTERNAL_SERVER_ERROR",
            message="서버 내부 오류가 발생했습니다.",
            request=request,
        )
```

> [!CAUTION]
> `unhandled_exception_handler`에서 파이썬 스택 트레이스나 SQL 오류 메시지를 응답 본문에 그대로 내려주면 내부 구조가 노출됩니다. 상세 정보는 `logger.exception()`으로 서버 로그에만 기록하고, 클라이언트에는 `request_id`와 일반 메시지만 반환합니다.

---

## 11.6 `app/main.py` 통합 구성

지금까지 만든 미들웨어, CORS, 예외 핸들러, 라우터를 하나로 조립합니다.

```python
# app/main.py
import logging

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.api.v1 import admin, auth, posts
from app.core.config import settings
from app.core.exceptions import ResourceNotFoundError, register_exception_handlers
from app.core.middleware import RequestContextMiddleware

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)


def create_app() -> FastAPI:
    app = FastAPI(title="FastAPI High Performance API", version="1.0.0")

    # 1. 전역 예외 핸들러 등록
    register_exception_handlers(app)

    # 2. 미들웨어 등록 (나중 등록이 가장 바깥쪽!)
    app.add_middleware(RequestContextMiddleware)
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.CORS_ORIGINS,
        allow_credentials=True,
        allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
        allow_headers=["Authorization", "Content-Type", "X-Request-ID"],
        expose_headers=["X-Request-ID", "X-Process-Time-Ms"],
        max_age=600,
    )

    # 3. 라우터 등록
    app.include_router(auth.router)
    app.include_router(posts.router)
    app.include_router(admin.router)

    @app.get("/health")
    async def health_check():
        return {"status": "ok"}

    @app.get("/demo-not-found")
    async def demo_not_found():
        raise ResourceNotFoundError("게시글")

    return app


app = create_app()
```

### 주의: `500` 예외와 `CORSMiddleware`

Starlette의 `ServerErrorMiddleware`는 가장 바깥쪽에 위치합니다. `@app.exception_handler(Exception)`으로 잡히지 않는 치명적 예외가 발생하면 `CORSMiddleware` 바깥으로 빠져나가 브라우저에서 CORS 오류처럼 보일 수 있습니다. 따라서 반드시 `Exception` 핸들러를 등록해 JSON 응답을 반환하도록 합니다.

---

## 11.7 흔한 함정과 모범 사례

- **`@app.middleware("http")`로 SSE/스트리밍 감싸기**: 스트리밍 응답이 버퍼링되거나 지연될 수 있습니다. 순수 ASGI 미들웨어를 사용하세요.
- **미들웨어 등록 순서 착각**: `CORSMiddleware`를 먼저 등록하면 안쪽에서 막히는 요청이나 커스텀 응답에 CORS 헤더가 붙지 않습니다.
- **`RequestValidationError` 응답에 원문 바디 노출**: 비밀번호가 포함된 요청 검증 실패 시 원문 `input`이 로그나 응답으로 새어 나가지 않도록 필요한 필드(`field`, `message`, `type`)만 추려 반환합니다.
- **로깅 포맷에 `request_id` 누락**: `logging.Filter`를 추가해 모든 서비스 로그 레코드에 `request_id_ctx.get()`을 자동으로 주입하면 장애 추적이 훨씬 빨라집니다.

---

## 요약

1. 미들웨어는 나중 등록된 것이 가장 바깥쪽에서 실행되므로 `CORSMiddleware`를 커스텀 미들웨어보다 뒤에 추가합니다.
2. 프로덕션 공통 미들웨어는 오버헤드가 적고 스트리밍에 안전한 **순수 ASGI 미들웨어**로 작성합니다.
3. `contextvars.ContextVar`와 `X-Request-ID` 헤더를 결합하면 비동기 환경에서도 요청 단위로 안전하게 로그를 추적할 수 있습니다.
4. `AppException`, `StarletteHTTPException`, `RequestValidationError`, `Exception` 핸들러를 등록해 모든 에러 응답을 일관된 JSON 포맷으로 통일하고 내부 오류 상세를 숨깁니다.

---

## 연습문제

1. `RequestContextMiddleware`에 기본 보안 응답 헤더(`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`)를 추가하는 `SecurityHeadersMiddleware`를 순수 ASGI 미들웨어로 작성해 보세요.
2. `logging.Filter`를 구현해 애플리케이션 전역 `logger.info()` 호출 시 자동으로 `[request_id=...]`가 로그에 출력되도록 연결하세요.
3. `pytest`와 `httpx.AsyncClient`로 다음을 검증하는 테스트를 작성하세요.
   - `X-Request-ID` 헤더를 보내지 않았을 때 UUID가 자동 생성되어 응답 헤더에 반환되는지
   - `X-Request-ID: my-trace-123`을 보냈을 때 동일한 값이 응답 헤더와 에러 JSON의 `request_id`에 모두 포함되는지
4. 허용되지 않은 Origin(`https://evil.example.com`)으로 `OPTIONS` preflight 요청을 보내 `Access-Control-Allow-Origin` 헤더가 반환되지 않는지 확인하세요.

[◀ 이전: 10장. 권한 인가와 OAuth2](ch10-권한인가와OAuth2.md) | [📖 목차](00-목차.md) | [다음: 12장. 파일 업로드와 백그라운드 작업 ▶](ch12-파일업로드와백그라운드작업.md)
