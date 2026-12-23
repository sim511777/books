# 10장. 권한 인가와 OAuth2

[◀ 이전: 9장. 인증과 JWT 보안](ch09-인증과JWT보안.md) | [📖 목차](00-목차.md) | [다음: 11장. 미들웨어, CORS, 예외 핸들러 ▶](ch11-미들웨어_CORS_예외핸들러.md)

9장에서 사용자가 누구인지 확인하는 **인증(Authentication)** 을 구현했다면, 이제 그 사용자가 특정 작업을 수행할 자격이 있는지 판단하는 **인가(Authorization)** 를 설계할 차례입니다. 이 장에서는 실무에서 가장 널리 쓰이는 **RBAC(역할 기반 접근 제어)**, FastAPI의 **`Security`와 OAuth2 Scopes**, **리소스 소유권 검증**, 그리고 Google·GitHub 같은 **소셜 OAuth2 연동 구조**를 다룹니다.

---

## 10.1 인증 vs 인가, 그리고 상태 코드

- **인증 실패 (`401 Unauthorized`)**: 토큰이 없거나, 만료되었거나, 서명이 잘못된 경우.
- **인가 실패 (`403 Forbidden`)**: 인증은 통과했지만 해당 역할/스코프가 없거나, 타인의 리소스를 수정·삭제하려 한 경우.

> [!TIP]
> 다른 사용자의 비공개 리소스에 접근했을 때 리소스 존재 여부 자체를 숨기고 싶다면 `403` 대신 `404 Not Found`를 반환하는 것도 좋은 보안 관행입니다.

```mermaid
flowchart TD
    A["요청 도착"] --> B{"JWT 유효?"}
    B -- 아니오 --> C["401 Unauthorized"]
    B -- 예 --> D{"활성 계정?"}
    D -- 아니오 --> E["403 Forbidden"]
    D -- 예 --> F{"역할 / 스코프 충족?"}
    F -- 아니오 --> E
    F -- 예 --> G{"리소스 소유자 또는 관리자?"}
    G -- 아니오 --> E
    G -- 예 --> H["200 OK / 비즈니스 로직 실행"]
```

---

## 10.2 RBAC(역할 기반 접근 제어) 구현

RBAC는 권한을 개별 사용자에게 직접 붙이지 않고 `admin`, `editor`, `user` 같은 **역할(Role)** 에 묶어서 관리하는 모델입니다.

### 다대다(`user_roles`) 모델

```python
# app/models/user.py (Role 및 연관 테이블)
from sqlalchemy import Column, ForeignKey, Integer, String, Table
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.db.base import Base

user_roles = Table(
    "user_roles",
    Base.metadata,
    Column("user_id", Integer, ForeignKey("users.id", ondelete="CASCADE"), primary_key=True),
    Column("role_id", Integer, ForeignKey("roles.id", ondelete="CASCADE"), primary_key=True),
)


class Role(Base):
    __tablename__ = "roles"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True, index=True)
    description: Mapped[str | None] = mapped_column(String(200))


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    hashed_password: Mapped[str] = mapped_column(String(255))
    is_active: Mapped[bool] = mapped_column(default=True, nullable=False)

    roles: Mapped[list[Role]] = relationship(secondary=user_roles, lazy="selectin")

    @property
    def role_names(self) -> set[str]:
        return {role.name for role in self.roles}
```

> [!NOTE]
> 비동기 SQLAlchemy에서는 암묵적 지연 로딩(lazy load)이 `MissingGreenlet` 오류를 일으킵니다. `lazy="selectin"`으로 지정하거나 쿼리에서 `options(selectinload(User.roles))`를 사용해 미리 로딩합니다.

### 재사용 가능한 역할 검사 의존성

```python
# app/api/deps.py
from collections.abc import Callable
from typing import Annotated

from fastapi import Depends, HTTPException, status

from app.models.user import User


def require_roles(*allowed_roles: str) -> Callable[..., User]:
    """지정된 역할 중 하나 이상을 가진 사용자만 통과시키는 의존성 팩토리."""

    async def checker(
        current_user: Annotated[User, Depends(get_current_active_user)],
    ) -> User:
        if not current_user.role_names.intersection(allowed_roles):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="이 작업을 수행할 권한이 없습니다.",
            )
        return current_user

    return checker
```

### 라우터에 적용

```python
# app/api/v1/admin.py
from typing import Annotated

from fastapi import APIRouter, Depends

from app.api.deps import require_roles
from app.models.user import User

router = APIRouter(prefix="/api/v1/admin", tags=["admin"])


@router.get("/dashboard")
async def admin_dashboard(
    admin: Annotated[User, Depends(require_roles("admin"))],
):
    return {"message": f"관리자({admin.email}) 대시보드"}


@router.get("/moderation")
async def moderation_queue(
    staff: Annotated[User, Depends(require_roles("admin", "editor"))],
):
    return {"reviewer": staff.email, "items": []}
```

---

## 10.3 `Security`와 OAuth2 Scopes

역할(Role)이 "당신은 누구인가(신분)"에 가깝다면, **스코프(Scope)** 는 "이 토큰으로 어떤 세분화된 행동을 허용하는가(권한 범위)"를 나타냅니다. 특히 외부 앱에 API 토큰을 발급하거나 OpenAPI 문서에 권한 요구사항을 명시할 때 유용합니다.

FastAPI의 `Security()`는 `Depends()`와 동일하게 동작하지만, `SecurityScopes` 객체를 통해 요구 스코프 목록을 의존성에 전달하고 Swagger UI에 체크박스로 노출합니다.

```python
# app/api/deps.py (Scopes 검증)
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException, Security, status
from fastapi.security import OAuth2PasswordBearer, SecurityScopes
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.security import decode_token
from app.db.session import get_db
from app.models.user import User

AVAILABLE_SCOPES = {
    "posts:read": "게시글 조회",
    "posts:write": "게시글 작성 및 수정",
    "users:read": "사용자 목록 조회",
    "admin:all": "모든 관리자 작업",
}

oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="/api/v1/auth/login",
    scopes=AVAILABLE_SCOPES,
)


async def get_current_user_with_scopes(
    security_scopes: SecurityScopes,
    token: Annotated[str, Depends(oauth2_scheme)],
    db: Annotated[AsyncSession, Depends(get_db)],
) -> User:
    if security_scopes.scopes:
        authenticate_value = f'Bearer scope="{security_scopes.scope_str}"'
    else:
        authenticate_value = "Bearer"

    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="인증 정보를 확인할 수 없습니다.",
        headers={"WWW-Authenticate": authenticate_value},
    )

    try:
        payload = decode_token(token, expected_type="access")
        user_id = int(payload["sub"])
        token_scopes: set[str] = set(payload.get("scopes", []))
    except (jwt.PyJWTError, ValueError, KeyError):
        raise credentials_exception

    user = (await db.execute(select(User).where(User.id == user_id))).scalar_one_or_none()
    if user is None or not user.is_active:
        raise credentials_exception

    # admin:all 스코프는 슈퍼셋으로 허용할 수도 있음
    if "admin:all" not in token_scopes:
        for required_scope in security_scopes.scopes:
            if required_scope not in token_scopes:
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail=f"필요한 스코프가 없습니다: {required_scope}",
                    headers={"WWW-Authenticate": authenticate_value},
                )
    return user
```

라우트에서 `Security`로 요구 스코프를 선언합니다.

```python
@router.post("/api/v1/posts")
async def create_post(
    current_user: Annotated[
        User,
        Security(get_current_user_with_scopes, scopes=["posts:write"]),
    ],
):
    return {"author_id": current_user.id, "status": "created"}
```

> [!WARNING]
> 로그인 시 클라이언트가 보낸 `form_data.scopes`를 그대로 JWT에 넣으면 **권한 상승(privilege escalation)** 취약점이 발생합니다. 반드시 DB에 저장된 사용자의 역할과 허용 가능한 스코프의 **교집합**만 발급하세요.

```python
ROLE_SCOPES: dict[str, set[str]] = {
    "user": {"posts:read", "posts:write"},
    "editor": {"posts:read", "posts:write", "users:read"},
    "admin": {"posts:read", "posts:write", "users:read", "admin:all"},
}


def resolve_granted_scopes(user: User, requested_scopes: list[str]) -> list[str]:
    allowed: set[str] = set()
    for role_name in user.role_names:
        allowed.update(ROLE_SCOPES.get(role_name, set()))
    if not requested_scopes:
        return sorted(allowed)
    return sorted(allowed.intersection(requested_scopes))
```

---

## 10.4 리소스 소유권 검증 (IDOR 방지)

RBAC나 스코프만으로는 "일반 사용자 A가 일반 사용자 B의 게시글을 삭제하는 공격"인 **IDOR(Insecure Direct Object Reference)** 을 막을 수 없습니다. 변경·삭제·비공개 조회 엔드포인트에서는 항상 리소스 소유권(또는 관리자 예외)을 검증해야 합니다.

```python
# app/api/v1/posts.py
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status
from pydantic import BaseModel
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.api.deps import get_current_active_user
from app.db.session import get_db
from app.models.post import Post
from app.models.user import User

router = APIRouter(prefix="/api/v1/posts", tags=["posts"])


class PostUpdate(BaseModel):
    title: str
    content: str


async def get_owned_post_or_403(
    post_id: int,
    db: Annotated[AsyncSession, Depends(get_db)],
    current_user: Annotated[User, Depends(get_current_active_user)],
) -> Post:
    post = (await db.execute(select(Post).where(Post.id == post_id))).scalar_one_or_none()
    if post is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="게시글을 찾을 수 없습니다.")

    is_admin = "admin" in current_user.role_names
    if post.author_id != current_user.id and not is_admin:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="작성자 또는 관리자만 이 작업을 수행할 수 있습니다.",
        )
    return post


@router.put("/{post_id}")
async def update_post(
    body: PostUpdate,
    post: Annotated[Post, Depends(get_owned_post_or_403)],
    db: Annotated[AsyncSession, Depends(get_db)],
):
    post.title = body.title
    post.content = body.content
    await db.commit()
    await db.refresh(post)
    return {"id": post.id, "title": post.title, "content": post.content}


@router.delete("/{post_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_post(
    post: Annotated[Post, Depends(get_owned_post_or_403)],
    db: Annotated[AsyncSession, Depends(get_db)],
):
    await db.delete(post)
    await db.commit()
```

이처럼 `get_owned_post_or_403` 의존성으로 추출해 두면 `PUT`, `PATCH`, `DELETE` 라우트마다 중복 검사 코드를 작성하지 않아도 됩니다.

---

## 10.5 소셜 OAuth2 연동 개요 (Authorization Code Flow + PKCE)

Google, GitHub, Kakao 등으로 로그인을 구현할 때는 비밀번호를 직접 받지 않고 **Authorization Code Flow**를 사용합니다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant F as FastAPI 백엔드
    participant P as OAuth2 제공자 (Google/GitHub)

    B->>F: GET /api/v1/oauth/github/login
    F-->>B: 302 Redirect (client_id, redirect_uri, state, code_challenge)
    B->>P: 사용자 로그인 및 동의
    P-->>B: 302 Redirect /callback?code=AUTH_CODE&state=STATE
    B->>F: GET /api/v1/oauth/github/callback?code=...&state=...
    F->>F: state 검증 (CSRF 방지)
    F->>P: POST /token (code, client_secret, code_verifier)
    P-->>F: provider access_token
    F->>P: GET /user (provider access_token)
    P-->>F: email, provider_id
    F->>F: 로컬 User 조회/생성 후 자체 JWT 발급
    F-->>B: 자체 Access/Refresh Token 반환
```

### 실무 핵심 체크포인트

1. **`state` 파라미터 검증**: 로그인 시작 시 난수 `state`를 서버 세션/Redis/서명된 HttpOnly 쿠키에 저장하고, 콜백에서 반드시 일치하는지 확인해 **CSRF** 공격을 막습니다.
2. **PKCE(`code_challenge`, `code_verifier`)**: 인증 코드 탈취 공격을 방지하는 현대 OAuth2 권장 표준입니다.
3. **비동기 HTTP 클라이언트**: 콜백 내부에서 토큰 교환과 사용자 정보 조회는 `httpx.AsyncClient`로 비동기 호출합니다.
4. **자체 계정 매핑**: 외부 제공자의 `provider` + `provider_user_id` 조합을 고유 키로 `social_accounts` 테이블에 연결하고, 이후 API 인증은 서비스 자체 JWT로 통일합니다.

### `httpx`를 사용한 최소 콜백 흐름 예시

```python
import secrets
from urllib.parse import urlencode

import httpx
from fastapi import APIRouter, HTTPException, Response, status

router = APIRouter(prefix="/api/v1/oauth/github", tags=["oauth"])


@router.get("/login")
async def github_login(response: Response):
    state = secrets.token_urlsafe(32)
    response.set_cookie("oauth_state", state, httponly=True, samesite="lax", max_age=300)
    params = urlencode(
        {
            "client_id": "YOUR_GITHUB_CLIENT_ID",
            "redirect_uri": "https://api.example.com/api/v1/oauth/github/callback",
            "scope": "read:user user:email",
            "state": state,
        }
    )
    return {"authorization_url": f"https://github.com/login/oauth/authorize?{params}"}


@router.get("/callback")
async def github_callback(code: str, state: str, expected_state: str):
    if not secrets.compare_digest(state, expected_state):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="유효하지 않은 OAuth state 값입니다.",
        )

    async with httpx.AsyncClient(timeout=10.0) as client:
        token_resp = await client.post(
            "https://github.com/login/oauth/access_token",
            data={
                "client_id": "YOUR_GITHUB_CLIENT_ID",
                "client_secret": "YOUR_GITHUB_CLIENT_SECRET",
                "code": code,
            },
            headers={"Accept": "application/json"},
        )
        token_resp.raise_for_status()
        provider_token = token_resp.json().get("access_token")

        user_resp = await client.get(
            "https://api.github.com/user",
            headers={"Authorization": f"Bearer {provider_token}"},
        )
        user_resp.raise_for_status()
        profile = user_resp.json()

    # profile["id"], profile["email"]로 로컬 User 조회/생성 후 자체 JWT 발급
    return {"provider": "github", "provider_user_id": profile["id"]}
```

> [!TIP]
> 프로덕션에서는 직접 OAuth2 세부 프로토콜을 구현하기보다 `Authlib` 같은 검증된 라이브러리를 사용하면 JWKS 검증, OIDC Discovery, PKCE 처리를 안전하게 위임할 수 있습니다.

---

## 10.6 흔한 함정과 모범 사례

- **프론트엔드 버튼 숨기기에만 의존**: UI에서 수정·삭제 버튼을 숨겨도 API는 직접 호출될 수 있습니다. 인가는 항상 **백엔드 엔드포인트**에서 강제합니다.
- **요청 스코프 무검증 발급**: 클라이언트가 요청한 `scopes`를 사용자 역할과 대조하지 않고 토큰에 넣지 마세요.
- **비동기 관계 로딩 누락**: `User.roles` 접근 시 `selectinload` 또는 `lazy="selectin"`을 쓰지 않으면 런타임 오류가 발생합니다.
- **최소 권한 원칙(Least Privilege)**: 기본 가입 계정은 항상 가장 낮은 권한(`user`)과 최소 스코프로 생성합니다.

---

## 요약

1. 인증 실패는 `401 Unauthorized`, 인가 실패는 `403 Forbidden`으로 명확히 구분합니다.
2. `require_roles()` 의존성 팩토리로 RBAC 검사를 선언적으로 재사용합니다.
3. FastAPI의 `Security()`와 `SecurityScopes`를 사용하면 세분화된 스코프 기반 인가와 OpenAPI 문서화가 동시에 해결됩니다.
4. 변경·삭제 API는 `get_owned_post_or_403` 같은 소유권 의존성으로 IDOR 취약점을 차단합니다.
5. 소셜 OAuth2 연동은 Authorization Code Flow + `state` 검증(+ PKCE)을 거쳐 서비스 자체 JWT로 통합합니다.

---

## 연습문제

1. `require_roles`를 확장해 모든 요구 역할을 만족해야 하는 `require_all_roles(*roles)` 의존성을 작성하세요.
2. 9장의 `/api/v1/auth/login` 엔드포인트에 `resolve_granted_scopes()`를 연동해, 일반 사용자가 `admin:all` 스코프를 요청해도 발급된 JWT에는 포함되지 않도록 수정하고 테스트하세요.
3. `Post`에 `is_published: bool` 필드를 추가한 뒤, 조회 엔드포인트 `GET /api/v1/posts/{post_id}`에서 비공개 글은 작성자와 관리자만 볼 수 있고 다른 사용자에게는 `404 Not Found`를 반환하도록 구현하세요.
4. `social_accounts` 테이블(`user_id`, `provider`, `provider_user_id`) SQLAlchemy 모델을 설계하고, Alembic 마이그레이션으로 추가하는 절차를 정리하세요.

[◀ 이전: 9장. 인증과 JWT 보안](ch09-인증과JWT보안.md) | [📖 목차](00-목차.md) | [다음: 11장. 미들웨어, CORS, 예외 핸들러 ▶](ch11-미들웨어_CORS_예외핸들러.md)
