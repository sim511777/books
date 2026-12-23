# 부록. FastAPI & Pydantic v2 치트시트 및 운영 가이드

[◀ 이전: 18장. 실전 프로젝트: AI 서빙 API](ch18-실전프로젝트_AI서빙API.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 FastAPI 프로젝트를 개발·운영할 때 빠르게 참조할 수 있도록 핵심 패턴, HTTP 상태 코드, 권장 프로젝트 구조, 트러블슈팅 가이드, 참고 자료를 정리한 것입니다.

---

## A.1 FastAPI 핵심 치트시트

### 라우팅 및 파라미터

```python
from typing import Annotated
from fastapi import APIRouter, Depends, Header, Path, Query, status

router = APIRouter(prefix="/api/v1/items", tags=["Items"])

@router.get(
    "/{item_id}",
    status_code=status.HTTP_200_OK,
    summary="아이템 단건 조회",
)
async def read_item(
    item_id: Annotated[int, Path(ge=1)],
    q: Annotated[str | None, Query(max_length=50)] = None,
    x_trace_id: Annotated[str | None, Header()] = None,
    user = Depends(get_current_user),
):
    return {"item_id": item_id, "q": q, "trace_id": x_trace_id, "user": user.email}
```

### 자주 쓰는 응답 및 예외 패턴

| 목적 | 코드 패턴 |
| :--- | :--- |
| 빠른 JSON 응답 | `FastAPI(default_response_class=ORJSONResponse)` |
| 스트리밍/SSE 응답 | `StreamingResponse(async_gen(), media_type="text/event-stream")` |
| 파일 다운로드 | `FileResponse(path, filename="report.pdf")` |
| 백그라운드 작업 | `background_tasks.add_task(send_email, to=email)` |
| 명시적 HTTP 에러 | `raise HTTPException(status_code=404, detail="Not found")` |
| 전역 예외 핸들러 | `@app.exception_handler(DomainError)` |
| 수명 주기 관리 | `@asynccontextmanager async def lifespan(app: FastAPI): yield` |

---

## A.2 Pydantic v2 치트시트

```python
from datetime import datetime
from typing import Self
from pydantic import BaseModel, ConfigDict, Field, field_validator, model_validator


class UserCreate(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,  # 문자열 앞뒤 공백 자동 제거
        extra="forbid",             # 정의되지 않은 필드 거부
    )

    email: str = Field(min_length=5, max_length=255)
    password: str = Field(min_length=8)
    password_confirm: str

    @field_validator("email")
    @classmethod
    def normalize_email(cls, v: str) -> str:
        return v.lower()

    @model_validator(mode="after")
    def check_passwords_match(self) -> Self:
        if self.password != self.password_confirm:
            raise ValueError("비밀번호가 일치하지 않습니다.")
        return self


class UserRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)  # ORM 객체 변환 허용

    id: int
    email: str
    created_at: datetime
```

### v1 → v2 핵심 변경 대응표

| Pydantic v1 (구버전) | Pydantic v2 (권장) |
| :--- | :--- |
| `class Config: orm_mode = True` | `model_config = ConfigDict(from_attributes=True)` |
| `model.dict()` | `model.model_dump()` |
| `model.json()` | `model.model_dump_json()` |
| `Model.parse_obj(data)` | `Model.model_validate(data)` |
| `Model.from_orm(obj)` | `Model.model_validate(obj)` |
| `Model.parse_raw(text)` | `Model.model_validate_json(text)` |
| `@validator("field")` | `@field_validator("field") @classmethod` |
| `@root_validator` | `@model_validator(mode="after")` |
| `BaseSettings` (`pydantic`) | `BaseSettings` (`pydantic-settings` 패키지) |

---

## A.3 HTTP 상태 코드 빠른 참조

| 코드 | 상수 (`fastapi.status`) | 언제 사용하는가? |
| :--- | :--- | :--- |
| `200` | `HTTP_200_OK` | 일반 조회/수정 성공 |
| `201` | `HTTP_201_CREATED` | 리소스 생성 성공 (`POST`) |
| `202` | `HTTP_202_ACCEPTED` | 비동기 작업 접수 완료 (아직 처리 중) |
| `204` | `HTTP_204_NO_CONTENT` | 삭제 성공 등 응답 본문 없음 (`DELETE`) |
| `400` | `HTTP_400_BAD_REQUEST` | 비즈니스 규칙상 잘못된 요청 |
| `401` | `HTTP_401_UNAUTHORIZED` | 미인증 (토큰 없음/만료/위조) |
| `403` | `HTTP_403_FORBIDDEN` | 인증은 되었으나 권한 부족 |
| `404` | `HTTP_404_NOT_FOUND` | 대상 리소스 없음 |
| `409` | `HTTP_409_CONFLICT` | 중복 이메일, 상태 충돌 등 |
| `422` | `HTTP_422_UNPROCESSABLE_CONTENT` | Pydantic 요청 스키마 검증 실패 (자동 반환) |
| `429` | `HTTP_429_TOO_MANY_REQUESTS` | Rate Limit 초과 (`Retry-After` 헤더 권장) |
| `500` | `HTTP_500_INTERNAL_SERVER_ERROR` | 처리되지 않은 서버 내부 오류 |
| `503` | `HTTP_503_SERVICE_UNAVAILABLE` | 의존성 장애, 종료 중(`/ready` 실패) |

---

## A.4 권장 프로젝트 구조 (중규모 이상)

```text
my-fastapi-service/
├── pyproject.toml           # 의존성, ruff, mypy, pytest 설정
├── uv.lock                  # 재현 가능한 잠금 파일
├── Dockerfile               # 멀티 스테이지 프로덕션 이미지
├── docker-compose.yml       # 로컬 개발 스택
├── alembic.ini              # DB 마이그레이션 설정
├── alembic/                 # 마이그레이션 스크립트
├── app/
│   ├── main.py              # FastAPI 앱 팩토리, lifespan, 라우터 등록
│   ├── core/                # config, logging, security, metrics, tracing
│   ├── db/                  # session, base, models
│   ├── schemas/             # Pydantic 요청/응답 DTO
│   ├── repositories/        # DB 쿼리 계층 (선택)
│   ├── services/            # 비즈니스 로직 및 외부 연동
│   ├── middleware/          # ASGI 미들웨어
│   └── api/                 # 라우터 및 의존성 (v1/, deps.py, health.py)
└── tests/
    ├── conftest.py
    ├── unit/
    └── integration/
```

---

## A.5 자주 겪는 트러블슈팅 가이드

| 증상 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `MissingGreenlet: greenlet_spawn has not been called` | 비동기 SQLAlchemy에서 지연 로딩(Lazy Loading) 관계 속성에 접근 | 쿼리 시 `selectinload()` / `joinedload()`로 Eager Loading하거나 `expire_on_commit=False` 설정 |
| `Event loop is closed` (pytest) | 테스트 간 비동기 DB 엔진/Redis 커넥션 풀이 재사용됨 | 테스트마다 엔진을 새로 만들거나 `NullPool` 사용, `pytest-asyncio` 스코프 일치 확인 |
| SSE 스트리밍이 한 번에 몰려서 도착 | 리버스 프록시(Nginx) 버퍼링 또는 `BaseHTTPMiddleware` 사용 | 응답 헤더에 `X-Accel-Buffering: no`, `Cache-Control: no-cache` 추가 및 순수 ASGI 미들웨어 사용 |
| CORS 오류 (`Access-Control-Allow-Origin`) | `CORSMiddleware` 미설정 또는 `allow_origins=["*"]` + `allow_credentials=True` 동시 사용 | 허용 도메인을 명시적으로 나열하고 프리플라이트(`OPTIONS`) 차단 여부 확인 |
| 컨테이너 빌드 시 `uv sync` 실패 | `uv.lock`과 `pyproject.toml` 불일치 | 로컬에서 `uv lock` 실행 후 커밋하고 `--frozen` 옵션 유지 |
| Gunicorn 배포 후 DB 연결 오류 | `preload_app = True`로 인해 포크 전 생성된 소켓 공유 | `preload_app = False`로 변경하고 `lifespan`에서 DB 엔진 생성 |
| `422` 에러가 본문 검증에서 발생 | `dict` vs 모델 필드 타입 불일치 또는 `Content-Type` 누락 | 클라이언트 헤더 `Content-Type: application/json` 확인 및 응답 `detail[].loc` 확인 |
| 배포 중 간헐적 `502 Bad Gateway` | `SIGTERM` 직후 파드가 바로 종료되거나 로드밸런서 반영 전 포트 닫힘 | `/ready`가 `503`을 반환하도록 처리하고 Kubernetes `preStop: sleep 5` 및 `graceful_timeout` 설정 |

---

## A.6 추천 참고 자료

### 공식 문서
- FastAPI 공식 문서: <https://fastapi.tiangolo.com/>
- Pydantic v2 공식 문서: <https://docs.pydantic.dev/latest/>
- SQLAlchemy 2.0 비동기 가이드: <https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html>
- uv 공식 문서: <https://docs.astral.sh/uv/>
- Starlette 공식 문서: <https://www.starlette.io/>

### 관측 가능성·배포·테스트
- `structlog` 문서: <https://www.structlog.org/>
- OpenTelemetry Python 문서: <https://opentelemetry.io/docs/languages/python/>
- Prometheus Python 클라이언트: <https://prometheus.github.io/client_python/>
- `httpx` 비동기 테스트 가이드: <https://www.python-httpx.org/async/>
- `pytest-asyncio` 문서: <https://pytest-asyncio.readthedocs.io/>

---

[◀ 이전: 18장. 실전 프로젝트: AI 서빙 API](ch18-실전프로젝트_AI서빙API.md) | [📖 목차](00-목차.md)
