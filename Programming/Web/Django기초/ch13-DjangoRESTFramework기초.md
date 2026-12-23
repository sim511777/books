# 13장. Django REST Framework 기초

[◀ 이전: 12장. 미들웨어, 시그널, 커스텀 관리 커맨드](ch12-미들웨어_시그널_커스텀커맨드.md) | [📖 목차](00-목차.md) | [다음: 14장. DRF 인증, 권한, 페이지네이션, 문서화 ▶](ch14-DRF인증_권한_페이지네이션_문서화.md)

---

현대 웹 서비스는 서버 렌더링 HTML뿐 아니라 React/Vue/Next.js SPA, 모바일 앱, 외부 파트너 시스템과 JSON API로 통신합니다. **Django REST Framework(DRF)**는 Django의 ORM·인증·유효성 검증 생태계 위에 RESTful API를 생산성 높고 일관되게 구축할 수 있는 사실상의 표준 라이브러리입니다. 이 장에서는 Django 5.1+ / DRF 3.15+ 기준으로 Serializer, View 계층, Router, 예외 처리, 그리고 API에서의 ORM 성능 최적화까지 실전 핵심을 다룹니다.

### 이 장의 학습 목표

- DRF의 설치와 `REST_FRAMEWORK` 기본 설정을 구성할 수 있다.
- `ModelSerializer`와 커스텀 유효성 검증, 읽기/쓰기 전용 분리 패턴을 설계할 수 있다.
- `APIView`, Generic View, `ModelViewSet`의 차이를 이해하고 상황에 맞게 선택할 수 있다.
- 일관된 예외 응답 포맷과 `select_related`/`prefetch_related` 기반 API 성능 최적화를 적용할 수 있다.

---

## 13.1 DRF 설치와 기본 설정

```bash
pip install "djangorestframework>=3.15,<4.0"
```

`settings.py`의 `INSTALLED_APPS`에 `"rest_framework"`를 추가하고, 전역 동작을 `REST_FRAMEWORK` 딕셔너리로 선언합니다.

```python
# config/settings.py
INSTALLED_APPS = [
    # ...
    "rest_framework",
    "articles",
]

REST_FRAMEWORK = {
    "DEFAULT_RENDERER_CLASSES": [
        "rest_framework.renderers.JSONRenderer",
        # 운영 환경에서는 BrowsableAPIRenderer를 비활성화하는 경우가 많음
        "rest_framework.renderers.BrowsableAPIRenderer",
    ],
    "DEFAULT_PARSER_CLASSES": [
        "rest_framework.parsers.JSONParser",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticatedOrReadOnly",
    ],
    "EXCEPTION_HANDLER": "config.exceptions.custom_exception_handler",
    "DATETIME_FORMAT": "%Y-%m-%dT%H:%M:%S%z",
}
```

> **실무 팁**: `settings.py`에서 `DEBUG`가 `False`일 때는 `DEFAULT_RENDERER_CLASSES`에서 `BrowsableAPIRenderer`를 제외하세요. 응답 속도가 빨라지고, 내부 API 탐색 UI가 불필요하게 외부에 노출되는 것을 막을 수 있습니다.

---

## 13.2 Serializer와 ModelSerializer

Serializer는 Django 모델 인스턴스·QuerySet을 JSON으로 **직렬화(Serialize)**하고, 클라이언트가 보낸 JSON 데이터를 검증하여 Python 객체나 DB 레코드로 **역직렬화(Deserialize)**합니다.

예제로 사용할 `articles` 앱 모델을 가정해 보겠습니다.

```python
# articles/models.py
from django.conf import settings
from django.db import models


class Category(models.Model):
    name = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(unique=True)

    def __str__(self):
        return self.name


class Article(models.Model):
    class Status(models.TextChoices):
        DRAFT = "DRAFT", "임시저장"
        PUBLISHED = "PUBLISHED", "공개"
        ARCHIVED = "ARCHIVED", "아카이브"

    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="articles",
    )
    category = models.ForeignKey(
        Category,
        on_delete=models.PROTECT,
        related_name="articles",
    )
    title = models.CharField(max_length=150)
    content = models.TextField()
    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.DRAFT,
    )
    view_count = models.PositiveIntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

### 읽기/쓰기 역할을 분리한 실전 Serializer

하나의 `ModelSerializer`에 모든 것을 우겨 넣으면 생성(`POST`), 수정(`PATCH`), 목록(`GET`), 상세(`GET /{id}`)의 요구사항이 충돌하기 쉽습니다. 실무에서는 **읽기용(Output)**과 **쓰기용(Input)** 또는 **목록용/상세용** Serializer를 명확히 나누는 것이 깔끔합니다.

```python
# articles/serializers.py
from rest_framework import serializers

from .models import Article, Category


class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ["id", "name", "slug"]


class ArticleListSerializer(serializers.ModelSerializer):
    """목록 조회용 경량 Serializer (본문 content 제외)."""

    author_username = serializers.CharField(source="author.username", read_only=True)
    category = CategorySerializer(read_only=True)
    comment_count = serializers.IntegerField(read_only=True, default=0)

    class Meta:
        model = Article
        fields = [
            "id",
            "title",
            "status",
            "author_username",
            "category",
            "comment_count",
            "view_count",
            "created_at",
        ]


class ArticleDetailSerializer(serializers.ModelSerializer):
    """상세 조회용 Serializer."""

    author_username = serializers.CharField(source="author.username", read_only=True)
    category = CategorySerializer(read_only=True)
    is_popular = serializers.SerializerMethodField()

    class Meta:
        model = Article
        fields = [
            "id",
            "title",
            "content",
            "status",
            "author_username",
            "category",
            "view_count",
            "is_popular",
            "created_at",
            "updated_at",
        ]

    def get_is_popular(self, obj: Article) -> bool:
        return obj.view_count >= 100


class ArticleWriteSerializer(serializers.ModelSerializer):
    """생성/수정용 Serializer. category는 PK로만 입력받음."""

    category_id = serializers.PrimaryKeyRelatedField(
        queryset=Category.objects.all(),
        source="category",
    )

    class Meta:
        model = Article
        fields = ["id", "title", "content", "status", "category_id"]
        read_only_fields = ["id"]

    def validate_title(self, value: str) -> str:
        """필드 단위 유효성 검증."""
        cleaned = value.strip()
        if len(cleaned) < 4:
            raise serializers.ValidationError("제목은 4자 이상이어야 합니다.")
        if any(word in cleaned for word in ("스팸", "광고")):
            raise serializers.ValidationError("허용되지 않는 금칙어가 포함되어 있습니다.")
        return cleaned

    def validate(self, attrs: dict) -> dict:
        """여러 필드를 조합한 객체 단위 유효성 검증."""
        status = attrs.get("status", getattr(self.instance, "status", Article.Status.DRAFT))
        content = attrs.get("content", getattr(self.instance, "content", ""))
        if status == Article.Status.PUBLISHED and len(content.strip()) < 20:
            raise serializers.ValidationError(
                {"content": "공개 상태의 게시글 본문은 최소 20자 이상 작성해야 합니다."}
            )
        return attrs
```

### 검증 실행 순서 요약

`serializer.is_valid(raise_exception=True)`를 호출하면 DRF는 아래 순서로 데이터를 검증합니다.

1. 각 필드의 내장 타입/제약 조건 검사 (`to_internal_value`, `validators`)
2. `validate_<field_name>(self, value)` 호출
3. `validate(self, attrs)` 호출 (모든 필드의 교차 검증)

검증을 통과하면 `serializer.validated_data`에 정제된 Python 딕셔너리가 채워집니다.

---

## 13.3 APIView vs Generic View vs ViewSet

DRF는 추상화 수준이 다른 세 가지 뷰 계층을 제공합니다.

| 계층 | 대표 클래스 | 적합한 상황 | 장점 |
| --- | --- | --- | --- |
| 저수준 | `APIView` | 헬스체크, 로그인/토큰 발급, 외부 API 프록시, 복잡한 비표준 워크플로 | HTTP 메서드별 로직이 한눈에 보이고 자유도가 높음 |
| 중수준 | `ListCreateAPIView`, `RetrieveUpdateDestroyAPIView` | 단순 CRUD지만 URL 구조를 직접 세밀하게 제어하고 싶을 때 | 보일러플레이트가 적고 명시적 |
| 고수준 | `ModelViewSet`, `ReadOnlyModelViewSet` | 표준 REST 리소스 CRUD 전반 | `Router`와 결합해 최소 코드로 일관된 엔드포인트 생성 |

### 1) `APIView` 예제 (비표준 엔드포인트)

```python
# articles/views.py
from rest_framework import status
from rest_framework.permissions import AllowAny
from rest_framework.response import Response
from rest_framework.views import APIView

from .models import Article


class ArticleStatsAPIView(APIView):
    """전체 게시글 통계처럼 특정 모델 CRUD가 아닌 엔드포인트에 적합."""

    permission_classes = [AllowAny]

    def get(self, request):
        published_count = Article.objects.filter(status=Article.Status.PUBLISHED).count()
        return Response(
            {
                "published_articles": published_count,
            },
            status=status.HTTP_200_OK,
        )
```

### 2) `ModelViewSet` + `@action` + 액션별 Serializer 전환

```python
# articles/views.py
from django.db.models import Count, F
from rest_framework import permissions, status, viewsets
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import Article
from .serializers import (
    ArticleDetailSerializer,
    ArticleListSerializer,
    ArticleWriteSerializer,
)


class ArticleViewSet(viewsets.ModelViewSet):
    """게시글 CRUD 및 커스텀 액션을 제공하는 ViewSet."""

    permission_classes = [permissions.IsAuthenticatedOrReadOnly]

    def get_queryset(self):
        qs = (
            Article.objects.select_related("author", "category")
            .annotate(comment_count=Count("comments"))
            .order_by("-created_at")
        )
        # 비로그인 사용자나 목록 조회에서는 공개 글만 노출 (예시)
        if self.action == "list" and not self.request.user.is_staff:
            qs = qs.filter(status=Article.Status.PUBLISHED)
        return qs

    def get_serializer_class(self):
        if self.action == "list":
            return ArticleListSerializer
        if self.action in ("create", "update", "partial_update"):
            return ArticleWriteSerializer
        return ArticleDetailSerializer

    def perform_create(self, serializer):
        # 클라이언트가 author를 조작하지 못하도록 서버에서 인증 사용자를 주입
        serializer.save(author=self.request.user)

    def retrieve(self, request, *args, **kwargs):
        instance = self.get_object()
        # F() 표현식으로 동시성 경쟁 조건 없이 조회수 증가
        Article.objects.filter(pk=instance.pk).update(view_count=F("view_count") + 1)
        instance.refresh_from_db(fields=["view_count"])
        serializer = self.get_serializer(instance)
        return Response(serializer.data)

    @action(
        detail=True,
        methods=["post"],
        permission_classes=[permissions.IsAuthenticated],
        url_path="publish",
    )
    def publish(self, request, pk=None):
        """임시저장 게시글을 공개 상태로 전환하는 커스텀 액션."""
        article = self.get_object()
        if article.author_id != request.user.id and not request.user.is_staff:
            return Response(
                {"detail": "본인이 작성한 게시글만 공개할 수 있습니다."},
                status=status.HTTP_403_FORBIDDEN,
            )
        article.status = Article.Status.PUBLISHED
        article.save(update_fields=["status", "updated_at"])
        return Response(ArticleDetailSerializer(article).data, status=status.HTTP_200_OK)
```

> **주의**: `perform_create()`에서 `author=self.request.user`를 주입할 때, WriteSerializer에 `author` 필드가 쓰기 가능으로 열려 있으면 안 됩니다. 위 예제처럼 `fields`에서 제외하거나 `read_only_fields`에 명시해야 권한 상승 취약점을 예방할 수 있습니다.

---

## 13.4 라우터(Router)와 API 버저닝 URL 설계

`DefaultRouter`는 `ViewSet`의 메서드를 분석해 표준 URL 패턴과 API 루트 뷰를 자동 생성합니다.

```python
# articles/urls.py
from django.urls import include, path
from rest_framework.routers import DefaultRouter

from .views import ArticleStatsAPIView, ArticleViewSet

router = DefaultRouter()
router.register(r"articles", ArticleViewSet, basename="article")

urlpatterns = [
    path("stats/articles/", ArticleStatsAPIView.as_view(), name="article-stats"),
    path("", include(router.urls)),
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/v1/", include(("articles.urls", "articles"), namespace="v1")),
]
```

자동 생성되는 주요 엔드포인트는 다음과 같습니다.

| HTTP 메서드 | URL 경로 | ViewSet 액션 | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/articles/` | `list` | 목록 조회 |
| `POST` | `/api/v1/articles/` | `create` | 생성 (`201 Created`) |
| `GET` | `/api/v1/articles/{id}/` | `retrieve` | 상세 조회 |
| `PUT` / `PATCH` | `/api/v1/articles/{id}/` | `update` / `partial_update` | 전체 / 부분 수정 |
| `DELETE` | `/api/v1/articles/{id}/` | `destroy` | 삭제 (`204 No Content`) |
| `POST` | `/api/v1/articles/{id}/publish/` | `publish` | 커스텀 액션 |

URL 경로에 `/api/v1/`을 포함하면 향후 하위 호환성을 깨는 API 변경이 필요할 때 `/api/v2/`를 병행 운영할 수 있어 실무에서 가장 널리 쓰입니다.

---

## 13.5 일관된 예외 처리와 응답 포맷

DRF 기본 예외 응답은 상황에 따라 `{"detail": "..."}` 형태이거나 `{"title": ["..."]}` 형태라 프론트엔드에서 일괄 파싱하기 까다롭습니다. 커스텀 `exception_handler`를 등록하면 모든 오류를 일관된 JSON 스키마로 통일할 수 있습니다.

```python
# config/exceptions.py
from rest_framework.views import exception_handler


def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    if response is None:
        return None

    request = context.get("request")
    request_id = getattr(request, "request_id", None)

    if isinstance(response.data, dict) and "detail" in response.data:
        message = str(response.data["detail"])
        errors = None
    else:
        message = "요청 데이터를 확인해 주세요."
        errors = response.data

    response.data = {
        "success": False,
        "code": getattr(exc, "default_code", "error"),
        "message": message,
        "errors": errors,
        "request_id": request_id,
    }
    return response
```

유효성 검증 실패(`400 Bad Request`) 시 응답 예시는 다음과 같습니다.

```json
{
  "success": false,
  "code": "invalid",
  "message": "요청 데이터를 확인해 주세요.",
  "errors": {
    "title": ["제목은 4자 이상이어야 합니다."]
  },
  "request_id": "9f2a4c1d8b7e4a52931f6c0e8b12d34a"
}
```

### 실무에서 자주 사용하는 HTTP 상태 코드

| 상태 코드 | 의미 | DRF 상수 |
| --- | --- | --- |
| `200 OK` | 조회/수정/액션 성공 | `status.HTTP_200_OK` |
| `201 Created` | 리소스 생성 성공 | `status.HTTP_201_CREATED` |
| `204 No Content` | 삭제 성공 (응답 본문 없음) | `status.HTTP_204_NO_CONTENT` |
| `400 Bad Request` | 유효성 검증 실패, 잘못된 요청 | `status.HTTP_400_BAD_REQUEST` |
| `401 Unauthorized` | 인증되지 않음 (토큰 누락/만료) | `status.HTTP_401_UNAUTHORIZED` |
| `403 Forbidden` | 인증되었으나 권한 없음 | `status.HTTP_403_FORBIDDEN` |
| `404 Not Found` | 리소스 없음 | `status.HTTP_404_NOT_FOUND` |
| `429 Too Many Requests` | 요청 횟수 제한(Throttling) 초과 | `status.HTTP_429_TOO_MANY_REQUESTS` |

---

## 13.6 DRF에서의 N+1 문제 예방

`ArticleListSerializer`에서 `source="author.username"`과 중첩 `CategorySerializer`를 선언했을 때, `get_queryset()`에 `select_related()`가 빠져 있으면 게시글 20개를 조회할 때 최대 **41개의 SQL 쿼리**가 발생합니다.

```python
# 나쁜 예: 게시글 N건당 author, category 쿼리가 추가로 발생 (N+1)
queryset = Article.objects.all()

# 좋은 예: JOIN과 집계로 단 1번의 쿼리로 해결
queryset = (
    Article.objects.select_related("author", "category")
    .prefetch_related("tags")  # ManyToManyField가 있을 경우
    .annotate(comment_count=Count("comments"))
)
```

> **실무 팁**: 목록 Serializer에서 `SerializerMethodField` 내부에서 `obj.comments.count()` 같은 쿼리를 실행하면 `prefetch_related`를 걸어두어도 캐시를 무시하고 매번 DB를 조회합니다. 집계 값은 반드시 뷰의 `get_queryset()`에서 `annotate()`로 계산해 Serializer는 읽기만 담당하게 하세요.

---

## 요약

- DRF는 Django 모델·ORM 위에 **Serializer → View → Router** 구조로 REST API를 일관되게 구축한다.
- 실무에서는 **목록/상세/쓰기 Serializer를 분리**하여 응답 페이로드를 가볍게 유지하고 필드 노출 및 권한 상승 버그를 방지한다.
- 표준 CRUD는 `ModelViewSet` + `DefaultRouter`, 비표준 워크플로는 `APIView`가 적합하다.
- `custom_exception_handler`로 오류 응답 포맷을 통일하고, `get_queryset()`에서 `select_related`/`prefetch_related`/`annotate`를 적용해 N+1 문제를 사전에 차단한다.

---

## 연습문제

1. `Comment` 모델(`article` FK, `author` FK, `body`, `created_at`)에 대한 `CommentSerializer`와 `CommentViewSet`을 작성해 보세요. 단, `author`는 `perform_create`에서 서버가 주입해야 합니다.
2. `ArticleWriteSerializer`의 `validate()`를 확장해, `status`가 `ARCHIVED`인 게시글은 제목이나 본문을 수정할 수 없도록 차단해 보세요.
3. `ArticleViewSet`에 `@action(detail=False, methods=["get"])`으로 `popular` 엔드포인트(`/api/v1/articles/popular/`)를 추가하여 `view_count >= 100`인 공개 글 상위 10개를 반환하도록 구현해 보세요.
4. `ArticleListSerializer`를 `select_related` 없이 실행했을 때와 적용 후 실행했을 때의 SQL 쿼리 수를 비교하는 방법을 설명해 보세요(힌트: `django.db.connection.queries`).

---

[◀ 이전: 12장. 미들웨어, 시그널, 커스텀 관리 커맨드](ch12-미들웨어_시그널_커스텀커맨드.md) | [📖 목차](00-목차.md) | [다음: 14장. DRF 인증, 권한, 페이지네이션, 문서화 ▶](ch14-DRF인증_권한_페이지네이션_문서화.md)
