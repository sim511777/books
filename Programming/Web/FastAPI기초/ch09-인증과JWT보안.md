# 9장. 인증과 JWT 보안

[◀ 이전: 8장. Alembic 마이그레이션](ch08-Alembic마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 10장. 권한 인가와 OAuth2 ▶](ch10-권한인가와OAuth2.md)

웹 API에서 **인증(Authentication)** 은 "요청을 보낸 주체가 정말 그 사용자인가?"를 확인하는 과정입니다. FastAPI 공식 문서도 권장하듯 현대 Python API에서는 `pwdlib`(Argon2id)로 비밀번호를 안전하게 해싱하고, `PyJWT`로 서명된 액세스/리프레시 토큰을 발급·검증하는 방식이 표준입니다. 이 장에서는 안전한 비밀번호 해싱, JWT 토큰 수명주기 관리, `OAuth2PasswordBearer` 연동, 그리고 HttpOnly 쿠키 vs Bearer 헤더 전략을 실전 코드로 구현합니다.

---

## 9.1 비밀번호 해싱: `pwdlib`와 Argon2id

과거에 널리 쓰이던 `passlib`은 유지보수가 사실상 중단되어 최신 Python(3.12+) 및 `bcrypt` 4.x와 호환성 문제가 잦습니다. 현재 FastAPI 생태계에서는 **`pwdlib`** 와 OWASP가 1순위로 권장하는 **Argon2id** 해시 알고리즘 조합을 사용합니다.

```bash
pip install "pwdlib[argon2]" PyJWT python-multipart
```

> [!NOTE]
> bcrypt를 써야 하는 레거시 환경이라면 `pip install "pwdlib[bcrypt]"`로 설치한 뒤 `PasswordHash.recommended()` 대신 `BcryptHasher`를 사용할 수 있습니다. `pwdlib`는 여러 해셔를 리스트로 등록해 기존 bcrypt 해시를 검증하고 로그인 시 Argon2로 점진적 마이그레이션(`verify_and_update`)하는 기능도 지원합니다.

### 설정 및 보안 유틸리티

```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    DATABASE_URL: str = "sqlite+aiosqlite:///./app.db"
    JWT_SECRET_KEY: str = "change-this-to-a-long-random-secret-key-at-least-32-bytes"
    JWT_ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 15
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7
    COOKIE_SECURE: bool = False  # 프로덕션(HTTPS)에서는 반드시 True


settings = Settings()
```

시크릿 키는 다음 명령으로 32바이트 이상 난수를 생성해 `.env`나 비밀 관리 도구에 보관합니다.

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

---

## 9.2 PyJWT 기반 액세스/리프레시 토큰 설계

JWT(JSON Web Token)는 `Header.Payload.Signature` 세 부분으로 구성됩니다. 서명으로 **무결성**은 보장되지만 Payload는 단순히 Base64URL 인코딩되어 누구나 디코딩할 수 있으므로, **비밀번호·주민번호 같은 민감 정보는 절대 넣지 않습니다.**

### 왜 액세스 토큰과 리프레시 토큰을 분리하는가?

- **Access Token (단기, 예: 15분)**: 모든 API 요청에 포함되어 전송됩니다. 탈취되더라도 짧은 시간 안에 만료되도록 설계합니다.
- **Refresh Token (장기, 예: 7일)**: 새 Access Token을 재발급받을 때만 사용합니다. 서버 DB(또는 Redis)에 **해시값으로 저장**해 로그아웃·탈취 시 즉시 폐기(revoke)하고, 재발급 시마다 새 토큰으로 교체하는 **Rotation** 전략을 적용합니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant A as FastAPI 서버
    participant D as DB (refresh_tokens)

    C->>A: POST /api/v1/auth/login (email, password)
    A->>D: 사용자 조회 & Argon2 검증
    A->>D: Refresh Token 해시 저장 (jti, expires_at)
    A-->>C: Access Token (15분) + Refresh Token (7일)
    C->>A: GET /api/v1/posts (Authorization: Bearer <access>)
    A-->>C: 200 OK
    Note over C,A: Access Token 만료 후
    C->>A: POST /api/v1/auth/refresh (Refresh Token)
    A->>D: 해시 검증 & 기존 토큰 폐기 (Rotation)
    A->>D: 새 Refresh Token 해시 저장
    A-->>C: 새 Access Token + 새 Refresh Token
```

### `app/core/security.py` 구현

```python
# app/core/security.py
import hashlib
import uuid
from datetime import UTC, datetime, timedelta
from typing import Any

import jwt
from pwdlib import PasswordHash

from app.core.config import settings

# Argon2id를 기본 해셔로 사용하는 PasswordHash 인스턴스
password_hash = PasswordHash.recommended()


def hash_password(plain_password: str) -> str:
    return password_hash.hash(plain_password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)


def hash_token(raw_token: str) -> str:
    """Refresh Token을 DB에 안전하게 저장하기 위한 SHA-256 해시."""
    return hashlib.sha256(raw_token.encode("utf-8")).hexdigest()


def create_access_token(
    subject: str | int,
    scopes: list[str] | None = None,
    expires_delta: timedelta | None = None,
) -> str:
    now = datetime.now(UTC)
    expire = now + (expires_delta or timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES))
    payload: dict[str, Any] = {
        "sub": str(subject),
        "type": "access",
        "scopes": scopes or [],
        "jti": str(uuid.uuid4()),
        "iat": now,
        "exp": expire,
    }
    return jwt.encode(payload, settings.JWT_SECRET_KEY, algorithm=settings.JWT_ALGORITHM)


def create_refresh_token(
    subject: str | int,
    expires_delta: timedelta | None = None,
) -> tuple[str, str, datetime]:
    """(raw_token, jti, expires_at) 튜플을 반환."""
    now = datetime.now(UTC)
    expire = now + (expires_delta or timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS))
    jti = str(uuid.uuid4())
    payload: dict[str, Any] = {
        "sub": str(subject),
        "type": "refresh",
        "jti": jti,
        "iat": now,
        "exp": expire,
    }
    token = jwt.encode(payload, settings.JWT_SECRET_KEY, algorithm=settings.JWT_ALGORITHM)
    return token, jti, expire


def decode_token(token: str, expected_type: str = "access") -> dict[str, Any]:
    """토큰 서명, 만료 시간, 토큰 종류(access/refresh)를 검증."""
    payload = jwt.decode(
        token,
        settings.JWT_SECRET_KEY,
        algorithms=[settings.JWT_ALGORITHM],
        options={"require": ["exp", "sub", "type", "jti"]},
    )
    if payload.get("type") != expected_type:
        raise jwt.InvalidTokenError("Invalid token type")
    return payload
```

> [!IMPORTANT]
> `jwt.decode()` 호출 시 반드시 `algorithms=[settings.JWT_ALGORITHM]`처럼 허용 알고리즘을 명시적으로 고정해야 합니다. 또한 `type` 클레임을 검사해 Refresh Token을 Access Token 자리에 넣는 **토큰 혼동 공격(token confusion)** 을 차단합니다.

---

## 9.3 Refresh Token 모델과 스키마

```python
# app/models/user.py (RefreshToken 일부 발췌)
from datetime import datetime

from sqlalchemy import Boolean, DateTime, ForeignKey, String, func
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class RefreshToken(Base):
    __tablename__ = "refresh_tokens"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    jti: Mapped[str] = mapped_column(String(64), unique=True, index=True)
    token_hash: Mapped[str] = mapped_column(String(64), unique=True)
    expires_at: Mapped[datetime] = mapped_column(DateTime(timezone=True))
    is_revoked: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
```

응답/요청 스키마는 다음과 같이 정의합니다.

```python
# app/schemas/auth.py
from pydantic import BaseModel, EmailStr, Field


class RegisterRequest(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=128)


class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str | None = None
    token_type: str = "bearer"


class RefreshRequest(BaseModel):
    refresh_token: str
```

---

## 9.4 `OAuth2PasswordBearer`와 현재 사용자 의존성

FastAPI의 `OAuth2PasswordBearer`는 요청의 `Authorization: Bearer <token>` 헤더에서 토큰을 추출하고, Swagger UI(`/docs`)에 **Authorize** 버튼을 자동으로 활성화합니다.

```python
# app/api/deps.py
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.security import decode_token
from app.db.session import get_db
from app.models.user import User

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")


async def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    db: Annotated[AsyncSession, Depends(get_db)],
) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="유효하지 않은 인증 정보입니다.",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = decode_token(token, expected_type="access")
        user_id = int(payload["sub"])
    except (jwt.PyJWTError, ValueError, KeyError):
        raise credentials_exception

    stmt = select(User).where(User.id == user_id)
    user = (await db.execute(stmt)).scalar_one_or_none()
    if user is None:
        raise credentials_exception
    return user


async def get_current_active_user(
    current_user: Annotated[User, Depends(get_current_user)],
) -> User:
    if not current_user.is_active:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="비활성화된 계정입니다.",
        )
    return current_user
```

---

## 9.5 회원가입·로그인·토큰 재발급·로그아웃 라우터

`OAuth2PasswordRequestForm`은 `application/x-www-form-urlencoded` 형식으로 `username`, `password` 필드를 받기 때문에 Swagger UI의 Authorize 모달과 바로 연동됩니다.

```python
# app/api/v1/auth.py
from datetime import UTC, datetime
from typing import Annotated

import jwt
from fastapi import APIRouter, Depends, HTTPException, Response, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.config import settings
from app.core.security import (
    create_access_token,
    create_refresh_token,
    decode_token,
    hash_password,
    hash_token,
    verify_password,
)
from app.db.session import get_db
from app.models.user import RefreshToken, User
from app.schemas.auth import RefreshRequest, RegisterRequest, TokenResponse

router = APIRouter(prefix="/api/v1/auth", tags=["auth"])


@router.post("/register", status_code=status.HTTP_201_CREATED)
async def register(
    body: RegisterRequest,
    db: Annotated[AsyncSession, Depends(get_db)],
):
    exists = (await db.execute(select(User).where(User.email == body.email))).scalar_one_or_none()
    if exists is not None:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="이미 등록된 이메일입니다.",
        )

    user = User(email=body.email, hashed_password=hash_password(body.password), is_active=True)
    db.add(user)
    await db.commit()
    await db.refresh(user)
    return {"id": user.id, "email": user.email}


@router.post("/login", response_model=TokenResponse)
async def login(
    form_data: Annotated[OAuth2PasswordRequestForm, Depends()],
    db: Annotated[AsyncSession, Depends(get_db)],
):
    stmt = select(User).where(User.email == form_data.username)
    user = (await db.execute(stmt)).scalar_one_or_none()

    # 이메일 존재 여부를 노출하지 않도록 동일한 에러 메시지 반환
    if user is None or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="이메일 또는 비밀번호가 올바르지 않습니다.",
            headers={"WWW-Authenticate": "Bearer"},
        )

    access_token = create_access_token(subject=user.id, scopes=form_data.scopes)
    refresh_token, jti, expires_at = create_refresh_token(subject=user.id)

    db.add(
        RefreshToken(
            user_id=user.id,
            jti=jti,
            token_hash=hash_token(refresh_token),
            expires_at=expires_at,
        )
    )
    await db.commit()

    return TokenResponse(access_token=access_token, refresh_token=refresh_token)


@router.post("/refresh", response_model=TokenResponse)
async def refresh_tokens(
    body: RefreshRequest,
    db: Annotated[AsyncSession, Depends(get_db)],
):
    try:
        payload = decode_token(body.refresh_token, expected_type="refresh")
        user_id = int(payload["sub"])
        jti = payload["jti"]
    except (jwt.PyJWTError, ValueError, KeyError):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="유효하지 않은 리프레시 토큰입니다.",
        )

    stmt = select(RefreshToken).where(
        RefreshToken.jti == jti,
        RefreshToken.token_hash == hash_token(body.refresh_token),
    )
    stored = (await db.execute(stmt)).scalar_one_or_none()
    if stored is None or stored.is_revoked or stored.expires_at < datetime.now(UTC):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="폐기되었거나 만료된 리프레시 토큰입니다.",
        )

    # Rotation: 기존 토큰을 폐기하고 새 토큰 쌍을 발급
    stored.is_revoked = True
    new_access = create_access_token(subject=user_id)
    new_refresh, new_jti, new_expires = create_refresh_token(subject=user_id)
    db.add(
        RefreshToken(
            user_id=user_id,
            jti=new_jti,
            token_hash=hash_token(new_refresh),
            expires_at=new_expires,
        )
    )
    await db.commit()

    return TokenResponse(access_token=new_access, refresh_token=new_refresh)


@router.post("/logout", status_code=status.HTTP_204_NO_CONTENT)
async def logout(
    body: RefreshRequest,
    db: Annotated[AsyncSession, Depends(get_db)],
):
    stmt = select(RefreshToken).where(RefreshToken.token_hash == hash_token(body.refresh_token))
    stored = (await db.execute(stmt)).scalar_one_or_none()
    if stored is not None:
        stored.is_revoked = True
        await db.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

---

## 9.6 HttpOnly 쿠키 vs Bearer 헤더 전략

토큰을 클라이언트에 저장하고 전송하는 방식은 아키텍처에 따라 장단점이 뚜렷합니다.

| 비교 항목 | `Authorization: Bearer` 헤더 | `HttpOnly` + `Secure` 쿠키 |
|---|---|---|
| 주 사용 대상 | 모바일 앱, 외부 API, 마이크로서비스 | 동일 도메인/서브도메인 웹 SPA |
| XSS 위험 | JS(`localStorage`) 저장 시 탈취 위험 높음 | `HttpOnly` 설정으로 JS 접근 차단 |
| CSRF 위험 | 자동 전송되지 않아 CSRF에 안전 | 자동 전송되므로 `SameSite` + CSRF 토큰 필요 |
| 구현 단순성 | 매우 간단 (`OAuth2PasswordBearer` 기본) | 쿠키 설정, CORS `allow_credentials=True` 필요 |

### 하이브리드 권장 패턴 (웹 SPA)

실무에서는 **Access Token은 메모리(또는 Bearer 헤더)** 로 보내고, **Refresh Token만 `HttpOnly`, `Secure`, `SameSite=lax` 쿠키**에 담는 방식이 XSS와 CSRF를 모두 효과적으로 완화합니다.

```python
from fastapi import Response

response.set_cookie(
    key="refresh_token",
    value=refresh_token,
    httponly=True,
    secure=settings.COOKIE_SECURE,  # HTTPS 환경에서 True
    samesite="lax",
    path="/api/v1/auth",  # refresh/logout 경로에만 쿠키 전송
    max_age=settings.REFRESH_TOKEN_EXPIRE_DAYS * 24 * 60 * 60,
)
```

`path="/api/v1/auth"`를 지정하면 일반 API 요청에는 리프레시 쿠키가 아예 전송되지 않아 노출 면적을 최소화할 수 있습니다.

---

## 9.7 흔한 함정과 보안 체크리스트

- **약한 시크릿 키**: `"secret"`, `"1234"` 같은 짧은 문자열은 오프라인 브루트포스로 수 초 안에 뚫립니다. 최소 32바이트 이상 난수를 환경 변수로 관리하세요.
- **계정 열거(user enumeration)**: 로그인 실패 시 "존재하지 않는 이메일"과 "틀린 비밀번호"를 구분해 응답하면 공격자가 가입 여부를 스캔할 수 있습니다.
- **평문 Refresh Token DB 저장**: DB 백업이 유출되었을 때 유효한 세션이 그대로 탈취됩니다. 반드시 SHA-256 해시로 저장하세요.
- **만료 시간 미설정**: `exp` 클레임이 없는 JWT는 영구 유효한 마스터 키가 됩니다. `decode_token()`의 `options={"require": ["exp", ...]}`로 강제 검증하세요.

---

## 요약

1. 비밀번호는 `pwdlib` + **Argon2id**로 해싱하고, `verify_password()`로 안전하게 검증합니다.
2. JWT는 단기 Access Token과 장기 Refresh Token으로 분리하고, Refresh Token은 DB에 해시로 저장해 폐기 및 Rotation을 지원합니다.
3. `OAuth2PasswordBearer`와 `Depends(get_current_active_user)`로 인증 로직을 선언적으로 재사용합니다.
4. `Bearer` 헤더와 `HttpOnly` 쿠키는 각각 XSS/CSRF 트레이드오프가 있으므로, 웹 앱에서는 하이브리드 전략을 고려합니다.

---

## 연습문제

1. `app/core/security.py`에 `verify_and_update`를 활용해 로그인 시 레거시 bcrypt 해시를 Argon2id로 자동 업그레이드하는 로직을 추가해 보세요.
2. 이미 폐기된 Refresh Token(`is_revoked=True`)이 다시 `/refresh`로 들어온 경우(재사용 탐지), 해당 사용자의 **모든** 활성 Refresh Token을 일괄 폐기하는 방어 코드를 구현하세요.
3. `/api/v1/auth/me` 엔드포인트를 만들어 현재 로그인한 사용자의 `id`, `email`, `is_active`를 반환하도록 하고, 만료된 토큰으로 호출했을 때 `401 Unauthorized`가 떨어지는지 `curl` 또는 pytest로 확인하세요.
4. 웹 SPA 환경을 가정해 `/login`과 `/refresh`가 `refresh_token`을 `HttpOnly` 쿠키로 내려주고 `/refresh`가 `Cookie` 의존성으로 값을 읽도록 수정해 보세요.

[◀ 이전: 8장. Alembic 마이그레이션](ch08-Alembic마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 10장. 권한 인가와 OAuth2 ▶](ch10-권한인가와OAuth2.md)
