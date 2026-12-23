# 18장. 실전 커뮤니티 API 서비스 프로젝트

[◀ 이전: 17장. 보안 하드닝과 Docker 프로덕션 배포](ch17-보안하드닝과Docker프로덕션배포.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 학습한 모델 설계, ORM 최적화, 인증·인가, Django REST Framework, 비동기 태스크, 테스트 전략, Docker 배포를 하나의 **실전 개발자 커뮤니티 API 서비스(`devboard`)**로 통합합니다. 이 프로젝트는 단순 CRUD 예제를 넘어, 실제 서비스에서 요구되는 커스텀 사용자 모델, JWT 인증, 작성자 권한 제어, 게시글 좋아요 토글, 댓글 계층 구조, 검색·필터·커서 페이지네이션, N+1 방지, 비동기 알림 발송, OpenAPI 문서화까지 일관된 아키텍처로 구현합니다.

## 18.1 요구사항 및 아키텍처 설계

핵심 기능 요구사항을 정리합니다.

1. **회원/인증 (`accounts`)**: 이메일 기반 로그인, 회원가입, JWT 액세스/리프레시 토큰 발급 및 갱신, 프로필 조회
2. **게시글 (`posts`)**: 생성·수정·삭제·목록·상세, 태그(M2M), 좋아요 토글, 작성자 본인만 수정/삭제, 제목·본문 검색 및 태그 필터
3. **댓글 (`posts`)**: 게시글별 댓글 목록 및 작성·삭제, 작성자 알림(Celery 비동기)
4. **운영 품질**: OpenAPI 3.0 문서(`/api/docs/`), N+1 쿼리 제거, `pytest-django` 통합 테스트

```text
devboard/
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── local.py
│   │   ├── test.py
│   │   └── prod.py
│   ├── celery.py
│   ├── urls.py
│   └── asgi.py
├── accounts/
│   ├── models.py          # 이메일 로그인 커스텀 User
│   ├── serializers.py
│   └── views.py
├── posts/
│   ├── models.py          # Tag, Post, Comment, PostLike
│   ├── permissions.py     # IsAuthorOrReadOnly
│   ├── serializers.py
│   ├── filters.py
│   ├── tasks.py           # 댓글 알림 비동기 태스크
│   ├── views.py           # PostViewSet, CommentViewSet
│   ├── factories.py
│   └── tests/
│       └── test_community_api.py
├── manage.py
└── pyproject.toml
```

데이터 모델 관계는 다음과 같습니다.

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER ||--o{ COMMENT : writes
    USER ||--o{ POST_LIKE : toggles
    POST ||--o{ COMMENT : has
    POST ||--o{ POST_LIKE : receives
    POST }o--o{ TAG : tagged_with
```

## 18.2 커스텀 사용자 모델과 JWT 인증 (`accounts`)

프로젝트 시작 시점에 `AUTH_USER_MODEL = "accounts.User"`로 이메일 기반 커스텀 사용자를 선언합니다.

```python
# accounts/models.py
from django.contrib.auth.models import AbstractUser, BaseUserManager
from django.db import models


class UserManager(BaseUserManager):
    def create_user(self, email: str, password: str | None = None, **extra_fields):
        if not email:
            raise ValueError("이메일 주소는 필수입니다.")
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user

    def create_superuser(self, email: str, password: str | None = None, **extra_fields):
        extra_fields.setdefault("is_staff", True)
        extra_fields.setdefault("is_superuser", True)
        if extra_fields.get("is_staff") is not True:
            raise ValueError("슈퍼유저는 is_staff=True여야 합니다.")
        if extra_fields.get("is_superuser") is not True:
            raise ValueError("슈퍼유저는 is_superuser=True여야 합니다.")
        return self.create_user(email, password, **extra_fields)


class User(AbstractUser):
    username = None
    email = models.EmailField("이메일", unique=True)
    nickname = models.CharField("닉네임", max_length=30, unique=True)
    bio = models.CharField("한 줄 소개", max_length=200, blank=True)

    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["nickname"]

    objects = UserManager()

    def __str__(self) -> str:
        return self.nickname
```

회원가입 시리얼라이저와 뷰는 `generics.CreateAPIView`로 간결하게 구성합니다.

```python
# accounts/serializers.py
from django.contrib.auth import get_user_model
from django.contrib.auth.password_validation import validate_password
from rest_framework import serializers

User = get_user_model()


class SignUpSerializer(serializers.ModelSerializer):
    password = serializers.CharField(
        write_only=True,
        validators=[validate_password],
        style={"input_type": "password"},
    )

    class Meta:
        model = User
        fields = ("id", "email", "nickname", "password", "bio")
        read_only_fields = ("id",)

    def create(self, validated_data):
        return User.objects.create_user(**validated_data)


class AuthorSummarySerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ("id", "nickname")
```

```python
# accounts/views.py
from rest_framework import generics, permissions

from .serializers import SignUpSerializer


class SignUpView(generics.CreateAPIView):
    serializer_class = SignUpSerializer
    permission_classes = [permissions.AllowAny]
```

## 18.3 커뮤니티 도메인 모델 설계 (`posts`)

게시글 좋아요 중복을 DB 레벨에서 원천 차단하기 위해 `models.UniqueConstraint`를 사용합니다.

```python
# posts/models.py
from django.conf import settings
from django.db import models


class Tag(models.Model):
    name = models.CharField("태그명", max_length=30, unique=True)
    slug = models.SlugField("슬러그", max_length=40, unique=True)

    class Meta:
        ordering = ["name"]

    def __str__(self) -> str:
        return self.name


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "임시저장"
        PUBLISHED = "published", "공개"

    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="posts",
    )
    title = models.CharField("제목", max_length=200)
    content = models.TextField("본문")
    status = models.CharField(
        "상태",
        max_length=12,
        choices=Status.choices,
        default=Status.PUBLISHED,
    )
    tags = models.ManyToManyField(Tag, related_name="posts", blank=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at", "-id"]
        indexes = [
            models.Index(fields=["status", "-created_at"], name="idx_post_status_created"),
        ]

    def __str__(self) -> str:
        return self.title


class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name="comments")
    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="comments",
    )
    body = models.TextField("댓글 내용", max_length=1000)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["created_at", "id"]


class PostLike(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name="likes")
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="post_likes",
    )
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["post", "user"],
                name="unique_post_like_per_user",
            )
        ]
```

> [!TIP]
> `created_at`과 `status`의 복합 인덱스(`idx_post_status_created`)를 걸어 두면 공개 게시글 최신순 목록 조회가 테이블 풀 스캔 없이 인덱스 스캔으로 빠르게 처리됩니다.

## 18.4 권한, 시리얼라이저, ViewSet 및 비동기 알림

### 작성자 전용 권한 클래스

```python
# posts/permissions.py
from rest_framework import permissions


class IsAuthorOrReadOnly(permissions.BasePermission):
    def has_object_permission(self, request, view, obj) -> bool:
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.author_id == request.user.id
```

### 비동기 댓글 알림 태스크

댓글 작성 API가 알림 발송(이메일/푸시)을 기다리지 않도록 Celery 태스크로 위임합니다.

```python
# posts/tasks.py
import logging
from celery import shared_task

logger = logging.getLogger(__name__)


@shared_task(bind=True, max_retries=3, default_retry_delay=10)
def notify_post_author_of_comment(self, post_id: int, comment_id: int) -> None:
    from posts.models import Comment

    comment = (
        Comment.objects.select_related("post__author", "author")
        .filter(pk=comment_id, post_id=post_id)
        .first()
    )
    if comment is None or comment.post.author_id == comment.author_id:
        return

    logger.info(
        "댓글 알림 발송: 수신=%s, 게시글=%s, 작성자=%s",
        comment.post.author.email,
        comment.post.title,
        comment.author.nickname,
    )
```

### 시리얼라이저

읽기용/쓰기용 필드를 분리하고, `annotate()`로 계산된 `like_count`·`comment_count`를 그대로 직렬화해 N+1 쿼리를 차단합니다.

```python
# posts/serializers.py
from rest_framework import serializers

from accounts.serializers import AuthorSummarySerializer
from .models import Comment, Post, Tag


class TagSerializer(serializers.ModelSerializer):
    class Meta:
        model = Tag
        fields = ("id", "name", "slug")


class PostSerializer(serializers.ModelSerializer):
    author = AuthorSummarySerializer(read_only=True)
    tags = TagSerializer(many=True, read_only=True)
    tag_ids = serializers.PrimaryKeyRelatedField(
        queryset=Tag.objects.all(),
        many=True,
        write_only=True,
        required=False,
        source="tags",
    )
    like_count = serializers.IntegerField(read_only=True, default=0)
    comment_count = serializers.IntegerField(read_only=True, default=0)

    class Meta:
        model = Post
        fields = (
            "id",
            "title",
            "content",
            "status",
            "author",
            "tags",
            "tag_ids",
            "like_count",
            "comment_count",
            "created_at",
            "updated_at",
        )
        read_only_fields = ("id", "author", "created_at", "updated_at")


class CommentSerializer(serializers.ModelSerializer):
    author = AuthorSummarySerializer(read_only=True)

    class Meta:
        model = Comment
        fields = ("id", "post", "author", "body", "created_at")
        read_only_fields = ("id", "post", "author", "created_at")
```

### 필터 및 ViewSet

```python
# posts/filters.py
import django_filters

from .models import Post


class PostFilter(django_filters.FilterSet):
    tag = django_filters.CharFilter(field_name="tags__slug", lookup_expr="exact")

    class Meta:
        model = Post
        fields = ["status", "tag", "author"]
```

```python
# posts/views.py
from django.db import transaction
from django.db.models import Count
from django.shortcuts import get_object_or_404
from rest_framework import permissions, status, viewsets
from rest_framework.decorators import action
from rest_framework.filters import OrderingFilter, SearchFilter
from rest_framework.response import Response

from .filters import PostFilter
from .models import Comment, Post, PostLike
from .permissions import IsAuthorOrReadOnly
from .serializers import CommentSerializer, PostSerializer
from .tasks import notify_post_author_of_comment


class PostViewSet(viewsets.ModelViewSet):
    serializer_class = PostSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsAuthorOrReadOnly]
    filterset_class = PostFilter
    filter_backends = [SearchFilter, OrderingFilter, *viewsets.ModelViewSet.filter_backends]
    search_fields = ["title", "content"]
    ordering_fields = ["created_at", "like_count"]
    ordering = ["-created_at"]

    def get_queryset(self):
        return (
            Post.objects.select_related("author")
            .prefetch_related("tags")
            .annotate(
                like_count=Count("likes", distinct=True),
                comment_count=Count("comments", distinct=True),
            )
            .filter(status=Post.Status.PUBLISHED)
        )

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)

    @action(
        detail=True,
        methods=["post"],
        permission_classes=[permissions.IsAuthenticated],
    )
    def toggle_like(self, request, pk=None):
        post = self.get_object()
        with transaction.atomic():
            like, created = PostLike.objects.get_or_create(post=post, user=request.user)
            if not created:
                like.delete()
            like_count = PostLike.objects.filter(post=post).count()

        return Response(
            {"liked": created, "like_count": like_count},
            status=status.HTTP_200_OK,
        )


class CommentViewSet(viewsets.ModelViewSet):
    serializer_class = CommentSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsAuthorOrReadOnly]
    http_method_names = ["get", "post", "patch", "delete", "head", "options"]

    def get_post(self) -> Post:
        return get_object_or_404(Post, pk=self.kwargs["post_pk"])

    def get_queryset(self):
        return (
            Comment.objects.select_related("author")
            .filter(post_id=self.kwargs["post_pk"])
        )

    def perform_create(self, serializer):
        post = self.get_post()
        comment = serializer.save(author=self.request.user, post=post)
        transaction.on_commit(
            lambda: notify_post_author_of_comment.delay(post.pk, comment.pk)
        )
```

> [!IMPORTANT]
> `notify_post_author_of_comment.delay(...)`를 `transaction.on_commit()` 내부에서 호출해야 합니다. 그렇지 않으면 DB 트랜잭션이 커밋되기 전에 워커가 태스크를 받아 `Comment` 행을 찾지 못하는 경합 버그가 발생합니다.

## 18.5 URL 라우팅 및 OpenAPI 문서화

DRF 라우터, SimpleJWT 토큰 엔드포인트, `drf-spectacular` 스키마/Swagger UI를 한곳에서 연결합니다.

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from rest_framework.routers import DefaultRouter
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

from accounts.views import SignUpView
from posts.views import CommentViewSet, PostViewSet

router = DefaultRouter()
router.register("posts", PostViewSet, basename="post")

comment_list = CommentViewSet.as_view({"get": "list", "post": "create"})
comment_detail = CommentViewSet.as_view(
    {"get": "retrieve", "patch": "partial_update", "delete": "destroy"}
)

urlpatterns = [
    path("admin/", admin.site.urls),
    # Auth
    path("api/v1/auth/signup/", SignUpView.as_view(), name="auth-signup"),
    path("api/v1/auth/token/", TokenObtainPairView.as_view(), name="token-obtain"),
    path("api/v1/auth/token/refresh/", TokenRefreshView.as_view(), name="token-refresh"),
    # Community API
    path("api/v1/", include(router.urls)),
    path("api/v1/posts/<int:post_pk>/comments/", comment_list, name="post-comment-list"),
    path(
        "api/v1/posts/<int:post_pk>/comments/<int:pk>/",
        comment_detail,
        name="post-comment-detail",
    ),
    # OpenAPI Docs
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="swagger-ui"),
]
```

API 주요 엔드포인트 요약입니다.

| 메서드 | 경로 | 권한 | 설명 |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/signup/` | AllowAny | 이메일 기반 회원가입 |
| `POST` | `/api/v1/auth/token/` | AllowAny | JWT Access/Refresh 발급 |
| `GET` | `/api/v1/posts/?tag=django&search=ORM` | AllowAny | 게시글 목록, 태그 필터, 검색 |
| `POST` | `/api/v1/posts/` | Authenticated | 게시글 작성 |
| `POST` | `/api/v1/posts/{id}/toggle_like/` | Authenticated | 좋아요 토글 |
| `GET/POST` | `/api/v1/posts/{post_id}/comments/` | ReadOnly / Auth | 댓글 목록 및 작성(비동기 알림) |

## 18.6 엔드투엔드 API 통합 테스트

회원가입 → 로그인 → 게시글 작성 → 좋아요 토글 → 댓글 작성(Celery 태스크 호출 검증) 시나리오를 `pytest-django`로 검증합니다.

```python
# posts/tests/test_community_api.py
from unittest.mock import patch

import pytest
from django.urls import reverse
from rest_framework import status

pytestmark = pytest.mark.django_db(transaction=True)


def test_full_community_flow(api_client):
    # 1. 회원가입
    signup_res = api_client.post(
        reverse("auth-signup"),
        {
            "email": "alice@devboard.io",
            "nickname": "alice",
            "password": "ComplexPassword2026!",
        },
        format="json",
    )
    assert signup_res.status_code == status.HTTP_201_CREATED

    # 2. JWT 발급 및 헤더 설정
    token_res = api_client.post(
        reverse("token-obtain"),
        {"email": "alice@devboard.io", "password": "ComplexPassword2026!"},
        format="json",
    )
    assert token_res.status_code == status.HTTP_200_OK
    access_token = token_res.data["access"]
    api_client.credentials(HTTP_AUTHORIZATION=f"Bearer {access_token}")

    # 3. 게시글 작성
    post_res = api_client.post(
        reverse("post-list"),
        {"title": "첫 번째 실전 글", "content": "Django 5.1 + DRF 통합"},
        format="json",
    )
    assert post_res.status_code == status.HTTP_201_CREATED
    post_id = post_res.data["id"]

    # 4. 좋아요 토글 (추가 → 취소)
    like_url = reverse("post-toggle-like", kwargs={"pk": post_id})
    like_on = api_client.post(like_url)
    assert like_on.data == {"liked": True, "like_count": 1}

    like_off = api_client.post(like_url)
    assert like_off.data == {"liked": False, "like_count": 0}

    # 5. 댓글 작성 시 on_commit 이후 Celery 태스크 호출 검증
    with patch("posts.tasks.notify_post_author_of_comment.delay") as mock_delay:
        comment_res = api_client.post(
            reverse("post-comment-list", kwargs={"post_pk": post_id}),
            {"body": "자문자답 댓글입니다."},
            format="json",
        )
    assert comment_res.status_code == status.HTTP_201_CREATED
    mock_delay.assert_called_once()
```

> [!NOTE]
> `transaction.on_commit()` 콜백을 테스트하려면 `@pytest.mark.django_db(transaction=True)` 또는 Django 4.2+/5.x의 `django_capture_on_commit_callbacks` 픽스처를 사용해야 커밋 후 콜백이 실제 실행됩니다.

## 요약

- 이메일 기반 커스텀 `User`, `UniqueConstraint` 기반 `PostLike`, 복합 인덱스가 적용된 `Post`로 탄탄한 스키마를 구성했다.
- `select_related`, `prefetch_related`, `annotate(Count(..., distinct=True))`로 목록 조회의 N+1 쿼리와 중복 집계 버그를 동시에 방지했다.
- `IsAuthorOrReadOnly` 권한 클래스와 `transaction.on_commit()` 기반 Celery 태스크로 보안과 데이터 일관성을 확보했다.
- OpenAPI 문서(`drf-spectacular`)와 `pytest-django` 통합 시나리오 테스트로 실무 배포 준비를 마쳤다.

## 연습문제

1. `PostViewSet.get_queryset()`에서 임시저장(`DRAFT`) 글도 **작성자 본인**에게는 `/api/v1/posts/mine/` 커스텀 액션으로 조회되도록 추가 구현하세요.
2. 댓글에 대댓글(1단계 답글)을 지원하기 위해 `Comment` 모델에 자기 참조 `parent = ForeignKey("self", ...)`를 추가하고 마이그레이션 및 API 응답을 확장하세요.
3. `PostLike` 토글 API를 두 명의 사용자가 동시에 호출하는 상황을 가정하고, `IntegrityError`를 안전하게 처리하는 테스트를 작성하세요.
4. 17장의 `compose.prod.yaml`에 `devboard` 프로젝트를 연결해 `/api/docs/`와 `/api/v1/posts/`가 Nginx를 통해 정상 응답하는지 확인하세요.

---

[◀ 이전: 17장. 보안 하드닝과 Docker 프로덕션 배포](ch17-보안하드닝과Docker프로덕션배포.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
