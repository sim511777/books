# 1장. FastAPI 소개와 환경 설정

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 라우팅과 경로·쿼리 매개변수 ▶](ch02-라우팅과경로쿼리매개변수.md)

---

## 1.1 왜 FastAPI인가?

Python 웹 프레임워크 생태계는 오랫동안 **Django**(배터리 포함 풀스택 프레임워크)와 **Flask**(가벼운 마이크로 프레임워크)가 양분해 왔습니다. 하지만 현대 웹 서비스가 REST/JSON API, 마이크로서비스, 그리고 AI/LLM 서빙 중심으로 재편되면서 새로운 요구사항이 부각되었습니다.

1. **높은 I/O 동시성**: 외부 API, 데이터베이스, 벡터 DB, 모델 서버와 비동기(Non-blocking)로 통신해야 합니다.
2. **명확한 데이터 계약과 자동 검증**: 잘못된 타입이나 누락된 필드는 비즈니스 로직에 도달하기 전에 차단해야 합니다.
3. **자동화된 API 문서**: 프론트엔드·모바일·외부 파트너와 협업할 때 수동으로 작성한 문서는 코드와 금방 어긋납니다.
4. **에디터 자동완성과 정적 타입 검사**: 개발 속도와 유지보수성을 동시에 높여야 합니다.

**FastAPI**는 이 네 가지 문제를 Python 표준 타입 힌트(Type Hints)와 검증된 두 개의 핵심 라이브러리 결합으로 우아하게 해결합니다.

- **Starlette**: 비동기 ASGI 웹 툴킷 (라우팅, 미들웨어, WebSocket, CORS, 스트리밍 담당)
- **Pydantic v2**: Rust 기반 `pydantic-core` 엔진으로 동작하는 초고속 데이터 검증·직렬화 라이브러리

| 비교 항목 | Flask | Django / DRF | FastAPI (0.115+) |
| :--- | :--- | :--- | :--- |
| **표준 인터페이스** | WSGI (동기 중심) | WSGI 중심 (ASGI 지원) | **ASGI 네이티브 (비동기 우선)** |
| **데이터 검증** | 외부 확장 필요 (marshmallow 등) | Serializer 직접 작성 | **Pydantic v2 내장 (Rust 엔진)** |
| **API 문서화** | 외부 확장 필요 | drf-spectacular 등 필요 | **OpenAPI 3.1 / Swagger UI / ReDoc 자동 생성** |
| **의존성 주입** | 전역 객체/컨텍스트 패턴 | 뷰/미들웨어 패턴 | **선언적 `Depends()` 내장** |
| **학습 곡선** | 매우 낮음 | 높음 | 낮음 (Python 타입 힌트 기반) |
| **적합한 영역** | 소규모 웹/API | 어드민 포함 대형 웹 서비스 | **고성능 REST/SSE API, 마이크로서비스, AI 서빙** |

> **참고:** FastAPI가 "Node.js나 Go와 대등한 수준으로 빠르다"는 표현은 주로 **I/O 바운드 웹 API 처리량**과 **Pydantic v2의 Rust 기반 파싱 속도**를 의미합니다. CPU 집약적 연산 자체가 C/Go만큼 빨라지는 것은 아니므로, 6장과 12장에서 다룰 비동기 처리 및 작업 분리 전략을 함께 이해하는 것이 중요합니다.

---

## 1.2 FastAPI 요청 처리 흐름과 ASGI/Uvicorn

전통적인 Python 웹 프레임워크는 **WSGI(Web Server Gateway Interface)** 규격을 사용했습니다. WSGI는 요청 하나를 함수 호출 하나로 처리하는 **동기(Synchronous) 모델**이기 때문에, DB 쿼리나 외부 HTTP 호출을 기다리는 동안 워커 스레드가 블로킹됩니다.

반면 **ASGI(Asynchronous Server Gateway Interface)**는 `async`/`await` 코루틴과 WebSocket, Server-Sent Events(SSE), 수명주기(Lifespan) 이벤트를 표준으로 지원하는 **비동기 인터페이스**입니다. **Uvicorn**은 ASGI 표준을 구현한 고성능 서버로, Linux/macOS 환경에서는 C 기반 이벤트 루프인 `uvloop`와 고속 HTTP 파서 `httptools`를 함께 사용해 뛰어난 처리량을 냅니다.

![FastAPI 요청 처리 흐름](images/ch01-fastapi-lifecycle.svg)

위 다이어그램처럼 클라이언트 요청이 들어오면 FastAPI는 다음 단계를 거칩니다.

1. **Client → ASGI Server (Uvicorn)**: TCP 연결과 HTTP 파싱을 수행하고 ASGI `scope`/`receive`/`send` 인터페이스로 앱을 호출합니다.
2. **Middleware**: CORS 헤더 검사, 요청 로깅, 요청 ID 부여 등 공통 전처리를 수행합니다.
3. **Routing & DI**: 요청 URL·메서드에 맞는 `APIRouter` 엔드포인트를 찾고, `Depends()`로 선언된 의존성 그래프를 해소합니다.
4. **Pydantic v2 Validation**: 경로·쿼리 매개변수와 요청 본문(JSON)을 타입 힌트에 맞춰 파싱·검증합니다. 실패하면 엔드포인트를 실행하지 않고 즉시 **HTTP `422 Unprocessable Entity`**를 반환합니다.
5. **Endpoint 실행**: 비즈니스 로직을 수행합니다(`async def`는 이벤트 루프에서, 일반 `def`는 워커 스레드풀에서 실행).
6. **Response 직렬화**: `response_model` 기준으로 응답 데이터를 필터링·직렬화하고, 미들웨어 후처리를 거쳐 클라이언트로 전송합니다.

---

## 1.3 `uv`로 Python 3.12 개발 환경 구성하기

최근 Python 생태계에서는 `pip` + `venv` + `poetry`를 하나로 대체할 수 있는 Rust 기반 패키지·프로젝트 매니저 **`uv`**가 사실상의 표준으로 자리 잡고 있습니다. 패키지 해석과 설치 속도가 기존 도구 대비 수십 배 빠르며, `pyproject.toml`과 `uv.lock`을 통해 개발·운영 환경을 완벽하게 재현할 수 있습니다.

### 1.3.1 `uv` 설치 확인

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 버전 확인
uv --version
```

예상 출력:

```text
uv 0.5.x (xxxxxxxxx 2025-xx-xx)
```

### 1.3.2 프로젝트 초기화 및 의존성 설치

`fastapi[standard]`를 설치하면 FastAPI 본체뿐만 아니라 개발용 CLI(`fastapi dev`), 프로덕션 실행기(`fastapi run`), `uvicorn[standard]`, `httpx`, `python-multipart` 등 실무에 바로 필요한 기본 패키지가 함께 설치됩니다.

```bash
# 프로젝트 디렉터리 생성 및 초기화 (Python 3.12 고정)
mkdir fastapi-lab
cd fastapi-lab
uv init --python 3.12

# FastAPI(standard extra)와 Pydantic Settings 설치
uv add "fastapi[standard]"

# 개발 도구(pytest, ruff 등)는 dev 의존성 그룹으로 분리 설치
uv add --dev pytest httpx ruff
```

실행 후 생성되는 프로젝트 구조는 다음과 같습니다.

```text
fastapi-lab/
├── .python-version      # 3.12
├── .venv/               # uv가 자동 관리하는 격리 가상환경
├── main.py              # 기본 엔트리포인트
├── pyproject.toml       # 프로젝트 메타데이터 및 의존성 선언
├── README.md
└── uv.lock              # 정확한 패키지 버전 잠금 파일 (Git 커밋 권장)
```

`pyproject.toml` 핵심 내용은 다음과 같이 깔끔하게 유지됩니다.

```toml
[project]
name = "fastapi-lab"
version = "0.1.0"
description = "FastAPI 학습 프로젝트"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "fastapi[standard]>=0.115.0",
]

[dependency-groups]
dev = [
    "httpx>=0.28.0",
    "pytest>=8.3.0",
    "ruff>=0.8.0",
]
```

> **팁:** 가상환경을 일일이 `source .venv/bin/activate`로 활성화하지 않아도 `uv run <명령어>`를 사용하면 항상 프로젝트의 `.venv` 내부에서 명령이 실행됩니다.

---

## 1.4 첫 번째 FastAPI 애플리케이션 작성과 실행

`main.py`를 열고 다음 코드를 작성해 봅시다. `FastAPI` 인스턴스에 메타데이터(`title`, `version`, `summary`)를 지정하면 자동 문서의 품질이 크게 향상됩니다.

```python
from fastapi import FastAPI

app = FastAPI(
    title="FastAPI Lab API",
    summary="Python 3.12와 FastAPI 0.115+로 만드는 실습 API",
    version="0.1.0",
)


@app.get("/")
async def read_root() -> dict[str, str]:
    """서비스 상태를 확인하는 기본 엔드포인트."""
    return {"message": "Hello, FastAPI!", "status": "ok"}


@app.get("/health")
async def health_check() -> dict[str, str]:
    """로드밸런서 및 컨테이너 헬스체크용 엔드포인트."""
    return {"status": "healthy"}
```

### 1.4.1 개발 서버 실행: `fastapi dev` vs `uvicorn`

FastAPI 0.111+부터는 공식 `fastapi` CLI가 기본으로 제공됩니다.

```bash
# 방법 1: 공식 CLI (자동 리로드 활성화, 로컬 개발 전용)
uv run fastapi dev main.py

# 방법 2: Uvicorn 직접 실행 (호스트·포트 명시 가능)
uv run uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

터미널 출력 예시:

```text
   FastAPI   Starting development server 🚀

             Searching for package file structure from directories
             with __init__.py files
             Importing from C:\work\fastapi-lab

    module   🐍 main.py

      code   Importing the FastAPI app object from the module with the
             following code:

             from main import app

       app   Using import string: main:app

    server   Server started at http://127.0.0.1:8000
    server   Documentation at http://127.0.0.1:8000/docs

       tip   Run with --reload to watch files for changes (enabled)

INFO:     Will watch for changes in these directories: ['C:\\work\\fastapi-lab']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [14820] using WatchFiles
INFO:     Started server process [22916]
INFO:     Application startup complete.
```

### 1.4.2 요청 테스트

새 터미널에서 `curl`로 응답을 확인합니다.

```bash
curl -s http://127.0.0.1:8000/
```

출력:

```json
{"message":"Hello, FastAPI!","status":"ok"}
```

---

## 1.5 자동 생성되는 OpenAPI와 Swagger UI

FastAPI는 코드를 작성하는 것만으로 **OpenAPI 3.1** 스키마를 자동 생성하고, 이를 기반으로 두 종류의 대화형 API 문서를 즉시 제공합니다.

| URL | 설명 | 활용 용도 |
| :--- | :--- | :--- |
| `http://127.0.0.1:8000/docs` | **Swagger UI** | 브라우저에서 직접 파라미터를 입력해 `Try it out`으로 호출 테스트 |
| `http://127.0.0.1:8000/redoc` | **ReDoc** | 읽기 편한 3단 레이아웃의 공식 레퍼런스 문서 |
| `http://127.0.0.1:8000/openapi.json` | **OpenAPI 스키마 JSON** | TypeScript/Python 클라이언트 코드 생성(codegen), API 게이트웨이 연동 |

> **보안 주의:** 운영(Production) 환경에서 외부 사용자에게 내부 API 명세를 노출하고 싶지 않다면, 설정 값에 따라 `docs_url=None, redoc_url=None, openapi_url=None`으로 비활성화할 수 있습니다. (3장의 `pydantic-settings`와 함께 환경별 분기를 구성하는 것이 모범 사례입니다.)

---

## 1.6 실무 권장 디렉터리 구조 미리 보기

단일 파일(`main.py`)은 학습에는 좋지만 기능이 늘어나면 금방 비대해집니다. 이 책에서는 장이 진행될수록 아래와 같은 계층형(Feature + Layer 혼합) 구조를 점진적으로 구축합니다.

```text
app/
├── main.py              # FastAPI 앱 팩토리, 미들웨어, 라우터 등록
├── core/                # 설정(Settings), 보안, 로깅, 공통 예외
│   └── config.py
├── api/                 # 라우터(Controller) 계층
│   └── v1/
│       ├── router.py    # v1 통합 라우터
│       └── items.py     # 도메인별 APIRouter
├── schemas/             # Pydantic v2 입출력 스키마
├── models/              # SQLAlchemy 2.0 ORM 모델
├── services/            # 비즈니스 로직 계층
└── dependencies.py      # 공통 Depends() 의존성
```

---

## 1.7 자주 하는 실수와 모범 사례

- **피해야 할 실수 1: 운영 환경에서 `--reload` / `fastapi dev` 사용**
  - 파일 감시(WatchFiles) 오버헤드와 단일 워커 제약 때문에 성능이 떨어지고 메모리 누수 위험이 있습니다. 운영 환경에서는 `fastapi run main.py` 또는 Gunicorn/Uvicorn 멀티 워커 구성을 사용하세요.
- **피해야 할 실수 2: `uv.lock`을 `.gitignore`에 추가**
  - `uv.lock`은 팀원과 CI/CD 환경이 **정확히 동일한 패키지 버전**을 설치하도록 보장하는 핵심 파일입니다. 반드시 Git 저장소에 커밋하세요.
- **피해야 할 실수 3: 반환 타입 힌트 생략**
  - Python 3.12에서는 `dict[str, str]`, `list[int]`, `str | None`처럼 표준 내장 제네릭과 유니온 문법을 적극 활용하세요. 가독성과 OpenAPI 스키마 품질이 함께 올라갑니다.

---

## 요약

1. FastAPI는 **Starlette(ASGI)**와 **Pydantic v2(Rust 엔진)**의 조합으로 높은 I/O 동시성과 자동 데이터 검증, OpenAPI 문서화를 제공합니다.
2. **ASGI/Uvicorn**은 비동기 이벤트 루프 기반 서버로, 전통적 동기 WSGI 서버보다 다수의 동시 I/O 요청을 효율적으로 처리합니다.
3. **`uv`**를 사용하면 Python 3.12 프로젝트 초기화, 가상환경 관리, 의존성 잠금(`uv.lock`), 명령 실행(`uv run`)을 빠르고 일관되게 수행할 수 있습니다.
4. 서버를 실행하면 `/docs`(Swagger UI), `/redoc`(ReDoc), `/openapi.json`이 별도 설정 없이 즉시 제공됩니다.

---

## 연습문제

1. `uv`로 Python 3.12 기반 `bookstore-api` 프로젝트를 새로 만들고 `fastapi[standard]`와 개발 의존성(`pytest`, `httpx`)을 설치하세요. `pyproject.toml`과 `uv.lock`이 생성되었는지 확인하세요.
2. `main.py`에 `GET /info` 엔드포인트를 추가해 서비스 이름, 버전, 현재 Python 버전(`sys.version.split()[0]`)을 JSON으로 반환하도록 구현하고 `curl`로 확인하세요.
3. `http://127.0.0.1:8000/openapi.json`에 접속해 `/health`와 `/info` 엔드포인트가 OpenAPI 스키마의 `paths` 항목에 어떻게 정의되어 있는지 확인하세요.
4. `FastAPI(..., docs_url="/swagger", redoc_url=None)`으로 옵션을 변경해 Swagger UI 경로가 이동하고 ReDoc이 비활성화(`404 Not Found`)되는지 테스트하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 라우팅과 경로·쿼리 매개변수 ▶](ch02-라우팅과경로쿼리매개변수.md)
