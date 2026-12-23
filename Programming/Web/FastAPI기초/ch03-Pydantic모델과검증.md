# 3장. Pydantic v2 모델과 검증

[◀ 이전: 2장. 라우팅과 경로·쿼리 매개변수](ch02-라우팅과경로쿼리매개변수.md) | [📖 목차](00-목차.md) | [다음: 4장. 응답 모델과 에러 처리 ▶](ch04-응답모델과에러처리.md)

---

## 3.1 Pydantic v2가 FastAPI의 심장인 이유

FastAPI가 요청 본문(JSON)을 안전하고 빠르게 처리할 수 있는 비결은 **Pydantic v2**에 있습니다. Pydantic v2는 핵심 검증·직렬화 엔진(`pydantic-core`)이 **Rust**로 재작성되어 v1 대비 일반적으로 5~20배 빠르며, JSON Schema(OpenAPI 3.1) 생성과 엄격한 타입 강제(Strict Mode)를 기본 지원합니다.

| 구분 | Pydantic v1 (레거시) | Pydantic v2 (현재 표준) |
| :--- | :--- | :--- |
| **핵심 엔진** | 순수 Python | **Rust (`pydantic-core`)** |
| **설정 클래스** | `class Config:` | **`model_config = ConfigDict(...)`** |
| **단일 필드 검증기** | `@validator("field")` | **`@field_validator("field")`** |
| **모델 전체 검증기** | `@root_validator` | **`@model_validator(mode="after")`** |
| **딕셔너리 변환** | `.dict()` | **`.model_dump()`** |
| **JSON 문자열 변환** | `.json()` | **`.model_dump_json()`** |
| **ORM 객체 변환** | `orm_mode = True` / `.from_orm()` | **`from_attributes=True` / `.model_validate()`** |

---

## 3.2 `BaseModel`과 `Field`로 요청 본문 설계하기

`BaseModel`을 상속한 클래스를 엔드포인트 매개변수로 선언하면 FastAPI는 해당 요청의 JSON 본문을 자동으로 파싱·검증합니다.

```python
from datetime import datetime
from decimal import Decimal
from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict, EmailStr, Field

app = FastAPI()


class ShippingAddress(BaseModel):
    recipient: str = Field(min_length=1, max_length=50)
    postal_code: str = Field(pattern=r"^\d{5}$", examples=["06236"])
    city: str = Field(min_length=1, max_length=50)
    detail: str = Field(min_length=1, max_length=200)


class OrderItemCreate(BaseModel):
    sku: str = Field(min_length=3, max_length=32)
    quantity: int = Field(ge=1, le=99)
    unit_price: Decimal = Field(gt=0, max_digits=12, decimal_places=2)


class OrderCreate(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,  # 모든 문자열 앞뒤 공백 자동 제거
        extra="forbid",             # 정의되지 않은 필드가 오면 422 차단
    )

    customer_email: EmailStr
    items: list[OrderItemCreate] = Field(min_length=1)
    shipping: ShippingAddress
    memo: str | None = Field(default=None, max_length=300)
    requested_at: datetime | None = None


@app.post("/orders", status_code=201)
async def create_order(payload: OrderCreate) -> dict[str, object]:
    total = sum(item.unit_price * item.quantity for item in payload.items)
    return {
        "customer_email": payload.customer_email,
        "item_count": len(payload.items),
        "total_amount": str(total),
        "shipping_city": payload.shipping.city,
    }
```

> **참고:** `EmailStr` 타입을 사용하려면 `email-validator` 패키지가 필요합니다. `uv add "pydantic[email]"`으로 설치할 수 있습니다. (1장의 `fastapi[standard]`를 설치했다면 이미 포함되어 있습니다.)

`extra="forbid"`는 오타 난 필드명(예: `shiping`처럼 잘못 보낸 키)을 조용히 무시하지 않고 즉시 에러로 알려주므로, API 계약 위반을 빠르게 발견하는 데 매우 유용합니다.

---

## 3.3 커스텀 검증: `field_validator`와 `model_validator`

단순 범위·길이 검증을 넘어 도메인 규칙을 적용해야 할 때는 검증기 데코레이터를 사용합니다.

### 3.3.1 단일 필드 검증 (`@field_validator`)

```python
from pydantic import BaseModel, field_validator


class UserSignup(BaseModel):
    username: str
    password: str
    password_confirm: str

    @field_validator("username")
    @classmethod
    def validate_username(cls, v: str) -> str:
        normalized = v.strip().lower()
        if not normalized.isalnum():
            raise ValueError("사용자 이름은 영문자와 숫자만 사용할 수 있습니다.")
        if normalized in {"admin", "root", "system"}:
            raise ValueError("예약된 사용자 이름은 사용할 수 없습니다.")
        return normalized

    @field_validator("password")
    @classmethod
    def validate_password_strength(cls, v: str) -> str:
        if len(v) < 8:
            raise ValueError("비밀번호는 최소 8자 이상이어야 합니다.")
        if v.isdigit() or v.isalpha():
            raise ValueError("비밀번호는 영문과 숫자를 모두 포함해야 합니다.")
        return v
```

### 3.3.2 필드 간 교차 검증 (`@model_validator`)

두 개 이상의 필드를 함께 비교해야 할 때(예: 비밀번호 확인 일치, 시작일 ≤ 종료일)는 `@model_validator(mode="after")`를 사용합니다.

```python
from datetime import date
from typing import Self
from pydantic import BaseModel, model_validator


class EventCreate(BaseModel):
    title: str
    start_date: date
    end_date: date
    min_participants: int = 1
    max_participants: int = 100

    @model_validator(mode="after")
    def validate_event_rules(self) -> Self:
        if self.end_date < self.start_date:
            raise ValueError("종료일은 시작일보다 빠를 수 없습니다.")
        if self.max_participants < self.min_participants:
            raise ValueError("최대 인원은 최소 인원보다 크거나 같아야 합니다.")
        return self
```

`mode="after"`는 모든 개별 필드 타입 파싱과 `field_validator`가 끝난 뒤 실행되므로, `self.start_date`가 이미 검증된 `date` 객체임이 보장됩니다.

---

## 3.4 직렬화, 부분 업데이트, 그리고 계산 필드

Pydantic v2는 입력 검증뿐만 아니라 출력 제어에도 강력합니다.

### 3.4.1 `PATCH` 부분 업데이트와 `exclude_unset=True`

`PATCH` 요청에서는 클라이언트가 **명시적으로 보낸 필드만** 덮어써야 합니다. `.model_dump(exclude_unset=True)`를 쓰면 생략된 필드를 `None`으로 잘못 덮어쓰는 실수를 방지할 수 있습니다.

```python
from pydantic import BaseModel


class BookUpdate(BaseModel):
    title: str | None = None
    price: int | None = None
    description: str | None = None


payload = BookUpdate(price=25000)
print(payload.model_dump(exclude_unset=True))
# 출력: {'price': 25000}
```

### 3.4.2 `@computed_field`로 파생 값 포함하기

응답 모델에 계산된 속성을 포함해 JSON과 OpenAPI 스키마에 노출하려면 `@computed_field`를 사용합니다.

```python
from pydantic import BaseModel, computed_field


class LineItem(BaseModel):
    name: str
    quantity: int
    unit_price: int

    @computed_field
    @property
    def subtotal(self) -> int:
        return self.quantity * self.unit_price


item = LineItem(name="키보드", quantity=2, unit_price=89000)
print(item.model_dump())
# 출력: {'name': '키보드', 'quantity': 2, 'unit_price': 89000, 'subtotal': 178000}
```

---

## 3.5 `pydantic-settings`로 환경 설정 안전하게 관리하기

운영 환경에서 DB 접속 주소, JWT 시크릿 키, API 키를 코드에 하드코딩하는 것은 치명적인 보안 실수입니다. **`pydantic-settings`**를 사용하면 환경 변수와 `.env` 파일을 Pydantic 모델로 검증해 앱 시작 시점에 설정 누락을 즉시 잡아낼 수 있습니다.

```bash
uv add pydantic-settings
```

### `.env` 예시 (절대 Git에 커밋하지 마세요!)

```bash
APP_NAME="Bookstore API"
ENVIRONMENT="dev"
DEBUG=true
SECRET_KEY="change-this-to-a-long-random-secret"
DATABASE_URL="postgresql+asyncpg://user:pass@localhost:5432/bookstore"
ALLOWED_ORIGINS='["http://localhost:3000","http://127.0.0.1:3000"]'
```

### `app/core/config.py`

```python
from functools import lru_cache
from typing import Literal
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore",
    )

    app_name: str = "FastAPI Service"
    environment: Literal["dev", "staging", "prod"] = "dev"
    debug: bool = False
    secret_key: str = Field(min_length=16)
    database_url: str
    allowed_origins: list[str] = ["http://localhost:3000"]

    @property
    def is_prod(self) -> bool:
        return self.environment == "prod"


@lru_cache
def get_settings() -> Settings:
    """설정 객체를 한 번만 로드해 재사용한다."""
    return Settings()
```

### FastAPI 앱에서 활용하기

```python
from fastapi import FastAPI
from app.core.config import get_settings

settings = get_settings()

app = FastAPI(
    title=settings.app_name,
    debug=settings.debug,
    docs_url=None if settings.is_prod else "/docs",
    redoc_url=None if settings.is_prod else "/redoc",
    openapi_url=None if settings.is_prod else "/openapi.json",
)
```

필수 환경 변수(`DATABASE_URL`이나 `SECRET_KEY`)가 빠져 있으면 서버가 기동되는 즉시 명확한 `ValidationError`가 발생하므로, 배포 후 런타임에야 장애를 발견하는 최악의 상황을 예방할 수 있습니다.

---

## 3.6 자주 하는 실수와 모범 사례

- **피해야 할 실수 1: 입력 모델과 출력 모델 혼용**
  - 하나의 `User` 모델에 `password_hash`까지 넣어두면 응답에 민감 정보가 유출될 수 있습니다. `UserCreate`, `UserUpdate`, `UserResponse`처럼 **용도별로 스키마를 분리**하세요.
- **피해야 할 실수 2: Pydantic v1 문법 습관**
  - `.dict()`, `@validator`, `class Config:` 같은 v1 문법은 경고가 발생하거나 동작이 달라집니다. 처음부터 v2 문법(`model_dump`, `field_validator`, `ConfigDict`)만 사용하세요.
- **피해야 할 실수 3: `.env` 파일 커밋**
  - `.gitignore`에 `.env`를 추가하고, 대신 팀 공유용으로 실제 비밀 값이 빠진 `.env.example`을 커밋하세요.

---

## 요약

1. **Pydantic v2**는 Rust 기반 `pydantic-core` 엔진을 사용하며, `ConfigDict`, `field_validator`, `model_validator`, `model_dump()`가 핵심 표준 API입니다.
2. `Field`와 중첩 `BaseModel`, `extra="forbid"`를 조합하면 잘못된 요청 데이터를 엔드포인트 진입 전에 정확하게 차단할 수 있습니다.
3. 교차 필드 검증에는 `@model_validator(mode="after")`를, 부분 수정(`PATCH`)에는 `.model_dump(exclude_unset=True)`를 활용합니다.
4. **`pydantic-settings`**와 `@lru_cache`를 조합하면 환경 변수·`.env` 기반 설정을 타입 안전하게 검증·재사용할 수 있습니다.

---

## 연습문제

1. `ProductCreate` 모델을 정의하세요. 필드: `name`(2~80자), `price`(0 초과 정수), `discount_price`(선택, 0 이상 정수), `tags`(최대 5개 문자열 리스트). `@model_validator`로 `discount_price`가 `price`보다 크거나 같으면 `ValueError`를 발생시키세요.
2. `POST /products` 엔드포인트에 `extra="forbid"`를 적용하고, 정의되지 않은 필드(`"unknown": 123`)를 보내 HTTP `422` 에러 응답 구조를 확인하세요.
3. `ProductUpdate` 모델을 만들고 `model_dump(exclude_unset=True)`를 사용해 `price`만 수정하는 `PATCH /products/{product_id}` 동작을 확인하세요.
4. `pydantic-settings`로 `APP_ENV`, `REDIS_URL`, `API_TIMEOUT_SECONDS`를 관리하는 `Settings` 클래스를 작성하고, `API_TIMEOUT_SECONDS`가 `0` 이하일 때 기동이 실패하도록 검증하세요.

---

[◀ 이전: 2장. 라우팅과 경로·쿼리 매개변수](ch02-라우팅과경로쿼리매개변수.md) | [📖 목차](00-목차.md) | [다음: 4장. 응답 모델과 에러 처리 ▶](ch04-응답모델과에러처리.md)
