# 14장. DRF 인증, 권한, 페이지네이션, 문서화

[◀ 이전: 13장. Django REST Framework 기초](ch13-DjangoRESTFramework기초.md) | [📖 목차](00-목차.md) | [다음: 15장. 캐싱, 비동기 뷰, Celery ▶](ch15-캐싱_비동기뷰_Celery.md)

---

기본 CRUD API를 만들었다면, 다음 단계는 실제 운영 서비스에 필수적인 **보안·제어·사용성** 계층을 갖추는 것입니다. 누가 API를 호출할 수 있는지(인증·권한), 과도한 호출을 어떻게 막을지(Throttling), 대량 데이터를 어떻게 안전하게 나눌지(필터링·페이지네이션), 그리고 프론트엔드나 파트너 팀과 어떻게 정확하게 협업할지(OpenAPI 문서화)가 서비스의 완성도를 좌우합니다. 이 장에서는 Django 5.1+ / DRF 3.15+ / `djangorestframework-simplejwt` / `django-filter` / `drf-spectacular` 조합으로 현대적인 API 기반을 완성합니다.

### 이 장의 학습 목표

- 세션, 토큰, JWT 인증 방식을 비교하고 `SimpleJWT`로 안전한 인증 흐름을 구축할 수 있다.
- 객체 수준 권한(`BasePermission`)과 액션별 권한 분기, Throttling을 적용할 수 있다.
- `django-filter`, 검색, 정렬, 그리고 `PageNumberPagination`/`CursorPagination`을 상황에 맞게 선택할 수 있다.
- `drf-spectacular`로 OpenAPI 3.0 스키마와 Swagger UI / ReDoc 문서를 자동 생성할 수 있다.

---

## 14.1 DRF 인증 전략 비교

인증(Authentication)은 요청을 보낸 사용자가 **누구인지** 확인해 `request.user`와 `request.auth`에 바인딩하는 단계입니다.

| 방식 | 저장 위치 / 전송 수단 | 장점 | 주의사항 / 적합한 환경 |
| --- | --- | --- | --- |
| `SessionAuthentication` | 서버 세션(DB/Redis) + HttpOnly 쿠키 | 즉시 로그아웃/세션 폐기 가능, Django 기본 내장 | CSRF 토큰 처리 필수, 같은 도메인 웹 SPA에 최적 |
| `TokenAuthentication` | DB `authtoken_token` + `Authorization: Token` | 구현이 단순, 서버에서 즉시 토큰 폐기 가능 | 만료·리프레시 개념이 기본 없음, 단순 내부 API용 |
| **JWT (`SimpleJWT`)** | `Authorization: Bearer <access>` | 무상태(Stateless) 확장성, 모바일·멀티 클라이언트 친화적 | 탈취 대비 짧은 만료 시간 + Refresh 로테이션/블랙리스트 필수 |

---

## 14.2 SimpleJWT 실전 설정

```bash
pip install "djangorestframework-simplejwt>=5.3,<6.0"
```

```python
# config/settings.py
from datetime import timedelta

INSTALLED_APPS = [
    # ...
    "rest_framework",
    "rest_framework_simplejwt.token_blacklist",  # 로그아웃/토큰 폐기용
]

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        # 개발 중 Browsable API 또는 Admin 연동이 필요하면 SessionAuthentication 병행
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticatedOrReadOnly",
    ],
}

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
    "UPDATE_LAST_LOGIN": True,
    "AUTH_HEADER_TYPES": ("Bearer",),
    "USER_ID_FIELD": "id",
    "USER_ID_CLAIM": "user_id",
}
```

> **주의**: `token_blacklist` 앱을 `INSTALLED_APPS`에 추가한 뒤에는 반드시 `python manage.py migrate`를 실행해야 블랙리스트 테이블이 생성됩니다.

```python
# config/urls.py
from django.urls import path
from rest_framework_simplejwt.views import (
    TokenBlacklistView,
    TokenObtainPairView,
    TokenRefreshView,
)

urlpatterns = [
    # ...
    path("api/v1/auth/token/", TokenObtainPairView.as_view(), name="token-obtain-pair"),
    path("api/v1/auth/token/refresh/", TokenRefreshView.as_view(), name="token-refresh"),
    path("api/v1/auth/logout/", TokenBlacklistView.as_view(), name="token-blacklist"),
]
```

토큰 발급 요청과 응답 예시입니다.

```bash
curl -X POST http://127.0.0.1:8000/api/v1/auth/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "strong-password"}'
```

```json
{
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

> **보안 팁**: 웹 브라우저 환경에서는 Refresh 토큰을 `localStorage` 대신 **`HttpOnly; Secure; SameSite=Lax` 쿠키**에 저장하면 XSS 공격으로 인한 토큰 탈취 위험을 크게 낮출 수 있습니다. Access 토큰은 메모리에만 짧은 수명(10~15분)으로 유지하세요.

---

## 14.3 권한(Permissions)과 객체 수준 인가

인증이 끝난 뒤 권한(Permission)은 해당 사용자가 **이 요청을 수행해도 되는지** 검사합니다.

```python
# articles/permissions.py
from rest_framework import permissions


class IsAuthorOrReadOnly(permissions.BasePermission):
    """조회는 누구나 허용하되, 수정/삭제는 작성자 본인 또는 스태프만 허용."""

    message = "작성자 본인만 수정하거나 삭제할 수 있습니다."

    def has_permission(self, request, view):
        if request.method in permissions.SAFE_METHODS:
            return True
        return bool(request.user and request.user.is_authenticated)

    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True
        return bool(request.user.is_staff or obj.author_id == request.user.id)
```

ViewSet에서 권한을 적용합니다.

```python
# articles/views.py (발췌)
from rest_framework import permissions, viewsets
from .permissions import IsAuthorOrReadOnly


class ArticleViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthorOrReadOnly]

    def get_permissions(self):
        # 액션별로 세밀하게 권한 클래스를 교체 가능
        if self.action == "destroy":
            return [permissions.IsAuthenticated(), IsAuthorOrReadOnly()]
        return super().get_permissions()
```

> **자주 하는 실수**: `has_object_permission()`은 DRF의 `get_object()` 내부 `self.check_object_permissions(request, obj)`가 호출될 때만 실행됩니다.
> - `list` 액션에서는 호출되지 않으므로, 비공개 데이터를 목록에서 숨기려면 반드시 **`get_queryset()`에서 필터링**해야 합니다.
> - 커스텀 `APIView`에서 모델을 직접 `Article.objects.get(pk=pk)`로 조회했다면, `self.check_object_permissions(request, article)`를 직접 호출해야 합니다.

---

## 14.4 요청 횟수 제한(Throttling)

악의적인 크롤링, 브루트포스 로그인 시도, 실수로 인한 무한 루프 요청으로부터 서버를 보호하려면 Throttling을 설정합니다.

```python
# config/settings.py
REST_FRAMEWORK = {
    # ...
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "30/minute",
        "user": "120/minute",
        "auth_login": "5/minute",
    },
}
```

로그인이나 비밀번호 재설정 같은 민감 엔드포인트에는 `ScopedRateThrottle`로 더 엄격한 제한을 걸 수 있습니다.

```python
# accounts/views.py
from rest_framework.throttling import ScopedRateThrottle
from rest_framework_simplejwt.views import TokenObtainPairView


class ThrottledTokenObtainPairView(TokenObtainPairView):
    throttle_classes = [ScopedRateThrottle]
    throttle_scope = "auth_login"
```

> **실무 팁**: DRF 기본 Throttle 카운터는 Django의 기본 캐시(`CACHES["default"]`)를 사용합니다. 멀티 워커/멀티 컨테이너 운영 환경에서는 로컬 메모리(`LocMemCache`) 대신 반드시 **Redis 캐시**(15장 참고)를 연결해야 모든 서버 인스턴스가 동일한 호출 횟수를 공유합니다.

---

## 14.5 필터링, 검색, 정렬

```bash
pip install "django-filter>=24.3"
```

```python
# config/settings.py
INSTALLED_APPS = [
    # ...
    "django_filters",
]

REST_FRAMEWORK = {
    # ...
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
        "rest_framework.filters.SearchFilter",
        "rest_framework.filters.OrderingFilter",
    ],
}
```

커스텀 `FilterSet`을 정의하면 범위 필터, 날짜 필터 등 유연한 쿼리 파라미터를 안전하게 제공할 수 있습니다.

```python
# articles/filters.py
import django_filters

from .models import Article


class ArticleFilter(django_filters.FilterSet):
    min_views = django_filters.NumberFilter(field_name="view_count", lookup_expr="gte")
    created_after = django_filters.DateFilter(field_name="created_at", lookup_expr="date__gte")
    category_slug = django_filters.CharFilter(field_name="category__slug", lookup_expr="iexact")

    class Meta:
        model = Article
        fields = ["status", "category_slug", "min_views", "created_after"]
```

```python
# articles/views.py (발췌)
from .filters import ArticleFilter


class ArticleViewSet(viewsets.ModelViewSet):
    # ...
    filterset_class = ArticleFilter
    search_fields = ["title", "content", "author__username"]
    ordering_fields = ["created_at", "view_count"]
    ordering = ["-created_at"]
```

클라이언트는 아래와 같이 조합해 호출할 수 있습니다.

```text
GET /api/v1/articles/?category_slug=django&min_views=50&search=성능&ordering=-view_count
```

> **성능 주의**: `ordering_fields`와 `filterset_class`에 노출하는 컬럼에는 DB 인덱스를 고려해야 하며, `search_fields`를 `content` 같은 대형 텍스트 컬럼에 `icontains`로 걸면 풀 테이블 스캔이 일어날 수 있습니다. 대규모 검색은 PostgreSQL Full-Text Search나 전용 검색 엔진(Elasticsearch/OpenSearch)으로 이관하는 것이 좋습니다.

---

## 14.6 페이지네이션(Pagination) 설계

페이지네이션 없이 `Model.objects.all()`을 반환하면 데이터가 늘어난 순간 서버 메모리와 네트워크가 동시에 마비됩니다.

| 방식 | 장점 | 단점 | 적합한 화면 |
| --- | --- | --- | --- |
| `PageNumberPagination` | 페이지 번호 이동(`?page=3`) 직관적, 전체 건수 제공 | 깊은 페이지(`OFFSET 100000`)에서 DB 성능 급락 | 관리자 테이블, 일반 게시판 |
| `CursorPagination` | `OFFSET` 없이 인덱스 탐색으로 항상 일정한 속도, 중복/누락 방지 | 임의의 페이지 번호 점프 불가 | 무한 스크롤 피드, 모바일 타임라인, 대용량 로그 |

```python
# config/pagination.py
from rest_framework.pagination import CursorPagination, PageNumberPagination


class StandardPagePagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = "page_size"
    max_page_size = 100


class ArticleCursorPagination(CursorPagination):
    page_size = 20
    ordering = "-created_at"
    cursor_query_param = "cursor"
```

```python
# config/settings.py
REST_FRAMEWORK = {
    # ...
    "DEFAULT_PAGINATION_CLASS": "config.pagination.StandardPagePagination",
    "PAGE_SIZE": 20,
}
```

`StandardPagePagination` 응답 예시입니다.

```json
{
  "count": 142,
  "next": "http://127.0.0.1:8000/api/v1/articles/?page=2",
  "previous": null,
  "results": [
    {
      "id": 142,
      "title": "Django 5.1 비동기 뷰 실전 가이드",
      "status": "PUBLISHED"
    }
  ]
}
```

> **실무 팁**: `CursorPagination`의 `ordering` 필드(예: `-created_at`)에 동률이 많으면 반드시 `ordering = ("-created_at", "-id")`처럼 고유 키를 보조 정렬 기준으로 지정하거나, 유니크 타임스탬프를 사용해야 페이지 경계에서 항목이 누락되지 않습니다.

---

## 14.7 OpenAPI 3.0 문서화: `drf-spectacular`

코드와 문서가 따로 놀면 API 협업 비용이 급증합니다. `drf-spectacular`는 DRF Serializer·ViewSet·FilterSet을 분석해 최신 **OpenAPI 3.0/3.1** 스키마와 대화형 문서 UI를 자동 생성합니다.

```bash
pip install "drf-spectacular>=0.27,<1.0"
```

```python
# config/settings.py
INSTALLED_APPS = [
    # ...
    "drf_spectacular",
]

REST_FRAMEWORK = {
    # ...
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}

SPECTACULAR_SETTINGS = {
    "TITLE": "커뮤니티 플랫폼 API",
    "DESCRIPTION": "Django 5.1 + DRF 3.15 기반 백엔드 API 명세",
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
    "COMPONENT_SPLIT_REQUEST": True,  # 읽기/쓰기 스키마를 명확히 분리
}
```

```python
# config/urls.py
from django.urls import path
from drf_spectacular.views import (
    SpectacularAPIView,
    SpectacularRedocView,
    SpectacularSwaggerView,
)

urlpatterns = [
    # ...
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/swagger/", SpectacularSwaggerView.as_view(url_name="schema"), name="swagger-ui"),
    path("api/docs/redoc/", SpectacularRedocView.as_view(url_name="schema"), name="redoc"),
]
```

자동 추론만으로 부족한 커스텀 액션이나 응답 예시는 `@extend_schema` 데코레이터로 보강합니다.

```python
from drf_spectacular.utils import OpenApiParameter, extend_schema, extend_schema_view

@extend_schema_view(
    list=extend_schema(summary="게시글 목록 조회", tags=["Articles"]),
    create=extend_schema(summary="게시글 작성", tags=["Articles"]),
    retrieve=extend_schema(summary="게시글 상세 조회", tags=["Articles"]),
)
class ArticleViewSet(viewsets.ModelViewSet):
    # ...

    @extend_schema(
        summary="게시글 공개 전환",
        request=None,
        responses={200: ArticleDetailSerializer},
        tags=["Articles"],
    )
    @action(detail=True, methods=["post"])
    def publish(self, request, pk=None):
        # ...
        pass
```

CI 파이프라인에서 스키마 파일 생성과 경고 검증을 자동화하면 문서 깨짐을 사전에 잡을 수 있습니다.

```bash
python manage.py spectacular --file schema.yaml --validate --fail-on-warn
```

---

## 요약

- API 인증은 서비스 특성에 맞게 세션/토큰/JWT를 선택하며, `SimpleJWT` 사용 시 **짧은 Access 수명 + Refresh 로테이션 + 블랙리스트**를 함께 적용한다.
- 객체 수준 인가는 `BasePermission`의 `has_object_permission()`으로 구현하되, **목록 필터링은 반드시 `get_queryset()`**에서 처리한다.
- `ScopedRateThrottle`로 민감 엔드포인트를 보호하고, `django-filter`·`SearchFilter`·`OrderingFilter`·`CursorPagination`으로 대량 데이터 조회 성능을 안정화한다.
- `drf-spectacular`로 OpenAPI 스키마, Swagger UI, ReDoc을 자동화하고 CI에서 `--validate`로 명세 무결성을 검증한다.

---

## 연습문제

1. `IsAuthorOrReadOnly` 권한 클래스를 수정하여, `status == "PUBLISHED"`인 글만 비로그인 사용자에게 조회를 허용하고 `DRAFT` 글은 작성자 본인에게만 보이도록 `get_queryset()`과 함께 구현해 보세요.
2. `TokenRefreshView` 응답의 `refresh` 토큰을 응답 본문 대신 `HttpOnly`, `Secure`, `SameSite="Lax"` 쿠키에 담아 내려주는 래퍼 뷰를 설계해 보세요.
3. `ArticleViewSet`에 `ArticleCursorPagination`을 개별 적용(`pagination_class = ArticleCursorPagination`)하고, `PageNumberPagination`과 응답 JSON 구조의 차이를 정리해 보세요.
4. `python manage.py spectacular --file schema.yaml --validate`를 실행했을 때 발생할 수 있는 대표적인 경고 원인과 `@extend_schema`로 해결하는 방법을 1가지 이상 적어 보세요.

---

[◀ 이전: 13장. Django REST Framework 기초](ch13-DjangoRESTFramework기초.md) | [📖 목차](00-목차.md) | [다음: 15장. 캐싱, 비동기 뷰, Celery ▶](ch15-캐싱_비동기뷰_Celery.md)
