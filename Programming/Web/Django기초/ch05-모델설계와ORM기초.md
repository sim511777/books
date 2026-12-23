# 5장. 모델 설계와 ORM 기초

[◀ 이전: 4장. 템플릿 시스템과 정적 파일](ch04-템플릿시스템과정적파일.md) | [📖 목차](00-목차.md) | [다음: 6장. QuerySet 심화와 성능 최적화 ▶](ch06-QuerySet심화와성능최적화.md)

---

Django의 가장 강력한 생산성 원천 중 하나는 **ORM(Object-Relational Mapper)**입니다. SQL을 일일이 손으로 작성하지 않고도 파이썬 클래스로 데이터베이스 스키마를 선언하고, 객체 지향 API로 안전하고 일관되게 데이터를 다룰 수 있습니다.

이 장에서는 Django 5.1+ / Python 3.12+ 기준으로 실무에 바로 적용할 수 있는 모델 설계 원칙, 필드 선택 기준, 관계(`ForeignKey`, `ManyToManyField`, `OneToOneField`) 모델링, 제약 조건과 인덱스, 그리고 Django 5.0에서 도입된 `GeneratedField`와 `db_default`까지 폭넓게 다룹니다.

## 5.1 모델 클래스와 기본 필드 설계

모든 Django 모델은 `django.db.models.Model`을 상속받으며, 각 클래스 속성은 데이터베이스 테이블의 컬럼에 매핑됩니다. 실무에서는 여러 모델에 반복되는 생성·수정 시각을 추상 기반 클래스(Abstract Base Model)로 분리하는 패턴이 널리 쓰입니다.

```python
# core/models.py
from django.db import models


class TimeStampedModel(models.Model):
    """생성 시각과 수정 시각을 자동으로 기록하는 추상 기반 모델."""

    created_at = models.DateTimeField(auto_now_add=True, verbose_name="생성일시")
    updated_at = models.DateTimeField(auto_now=True, verbose_name="수정일시")

    class Meta:
        abstract = True
```

`abstract = True`를 지정하면 `TimeStampedModel` 자체는 DB 테이블을 생성하지 않고, 이를 상속받은 자식 모델의 테이블에 `created_at`, `updated_at` 컬럼만 포함됩니다.

### 자주 쓰는 필드 타입과 옵션

| 필드 타입 | 매핑 DB 타입 (PostgreSQL 기준) | 용도 및 실무 팁 |
|---|---|---|
| `CharField(max_length=N)` | `varchar(N)` | 제목, 이름, 코드 등 길이가 제한된 짧은 문자열 |
| `TextField()` | `text` | 게시글 본문, 설명 등 길이가 가변적인 긴 텍스트 |
| `IntegerField` / `BigIntegerField` | `integer` / `bigint` | 조회수, 순서, 수량 (누적치가 크면 `BigIntegerField`) |
| `DecimalField(max_digits, decimal_places)` | `numeric` | 금액, 정산 데이터 (**`FloatField`는 부동소수점 오차로 금지**) |
| `BooleanField(default=False)` | `boolean` | 활성 여부, 공개 여부, 삭제 플래그 |
| `DateTimeField` | `timestamptz` | `USE_TZ=True` 환경에서 UTC 기준으로 저장 |
| `SlugField(unique=True)` | `varchar` + index | SEO 친화적 URL 식별자 |
| `JSONField(default=dict)` | `jsonb` | 확장 메타데이터, 비정형 설정 값 |
| `UUIDField(default=uuid.uuid4)` | `uuid` | 외부 노출용 고유 식별자 |
| `EmailField(max_length=254)` | `varchar(254)` | RFC 기준 이메일 최대 길이 자동 반영 |

### `null=True` vs `blank=True`

초보자가 가장 자주 혼동하는 옵션입니다.

- **`null=True`**: **데이터베이스 레벨**에서 `NULL` 저장을 허용합니다.
- **`blank=True`**: **폼/유효성 검증 레벨**(Admin, `ModelForm`, DRF 등)에서 빈 값을 허용합니다.

> [!IMPORTANT]
> **문자열 필드(`CharField`, `TextField`)에는 특별한 이유가 없는 한 `null=True`를 쓰지 마세요.**
> `null=True`를 주면 "값이 없음"이 `NULL`과 `""`(빈 문자열) 두 가지로 표현되어 조건문이 복잡해집니다. 선택적 문자열 필드는 `blank=True, default=""`를 사용하는 것이 Django의 공식 권장 사항입니다. 단, `unique=True`와 함께 비어 있는 값을 여러 개 허용해야 하는 경우(예: 선택적 사번, 선택적 슬러그)에는 예외적으로 `null=True, blank=True`가 필요합니다.

### 열거형 선택지: `TextChoices`와 `IntegerChoices`

매직 스트링이나 매직 넘버를 피하고 타입 안전성을 확보하려면 `models.TextChoices` / `models.IntegerChoices`를 사용합니다.

```python
# blog/models.py
from django.conf import settings
from django.db import models
from django.db.models import F, Q
from django.db.models.functions import Lower

from core.models import TimeStampedModel


class Post(TimeStampedModel):
    class Status(models.TextChoices):
        DRAFT = "draft", "임시저장"
        PUBLISHED = "published", "발행됨"
        ARCHIVED = "archived", "보관됨"

    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="posts",
        verbose_name="작성자",
    )
    title = models.CharField(max_length=200, verbose_name="제목")
    slug = models.SlugField(max_length=220, unique=True, allow_unicode=True)
    body = models.TextField(verbose_name="본문")
    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.DRAFT,
        db_default=Status.DRAFT,
        verbose_name="상태",
    )
    view_count = models.PositiveIntegerField(default=0, db_default=0)
    published_at = models.DateTimeField(null=True, blank=True)

    class Meta:
        ordering = ["-published_at", "-created_at"]
        indexes = [
            models.Index(fields=["status", "-published_at"], name="idx_post_status_pub"),
            models.Index(Lower("title"), name="idx_post_title_lower"),
        ]
        constraints = [
            models.CheckConstraint(
                condition=Q(status="published", published_at__isnull=False)
                | ~Q(status="published"),
                name="chk_published_requires_timestamp",
            ),
        ]

    def __str__(self) -> str:
        return f"[{self.get_status_display()}] {self.title}"
```

### Django 5.0+ 신기능: `db_default`와 `GeneratedField`

Django 5.0부터 데이터베이스 레벨의 기본값과 계산 컬럼을 ORM으로 직접 선언할 수 있습니다.

1. **`db_default`**: 파이썬 코드가 아니라 **DB DDL의 `DEFAULT` 절**로 기본값을 설정합니다. Raw SQL로 INSERT할 때나 무중단 마이그레이션 중 구버전 앱 서버가 해당 컬럼을 모른 채 INSERT할 때 매우 안전합니다.
2. **`GeneratedField`**: 다른 컬럼의 값을 기반으로 DB가 자동으로 계산하는 컬럼입니다(`db_persist=True`는 저장형, `False`는 가상형).

```python
# shop/models.py
from decimal import Decimal
from django.db import models
from django.db.models import F, DecimalField


class OrderItem(models.Model):
    product_name = models.CharField(max_length=150)
    unit_price = models.DecimalField(max_digits=12, decimal_places=2)
    quantity = models.PositiveIntegerField(default=1, db_default=1)
    line_total = models.GeneratedField(
        expression=F("unit_price") * F("quantity"),
        output_field=DecimalField(max_digits=14, decimal_places=2),
        db_persist=True,
    )

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=models.Q(unit_price__gte=Decimal("0.00")),
                name="chk_orderitem_price_non_negative",
            ),
        ]
```

> [!NOTE]
> **Django 5.1의 `CheckConstraint(condition=...)`**
> Django 5.1부터 `CheckConstraint(check=...)` 파라미터는 `condition=...`으로 이름이 변경되었습니다(`check`는 deprecated). 새 프로젝트에서는 `condition`을 사용하세요.

## 5.2 관계(Relation) 모델링

관계형 데이터베이스의 핵심은 테이블 간 관계를 올바르게 표현하는 것입니다.

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER ||--|| PROFILE : has
    POST ||--o{ COMMENT : receives
    POST }o--o{ TAG : tagged_with
    POST ||--o{ POST_TAG : through
    TAG ||--o{ POST_TAG : through
```

### 1:N 관계 (`ForeignKey`)

`ForeignKey`는 항상 "N" 쪽 모델에 선언합니다. `on_delete` 옵션은 필수이며, 비즈니스 요구사항에 맞게 신중히 결정해야 합니다.

| `on_delete` 옵션 | 동작 | 대표 사례 |
|---|---|---|
| `models.CASCADE` | 부모 삭제 시 자식도 함께 삭제 | 게시글 삭제 시 댓글 삭제 |
| `models.PROTECT` | 자식이 존재하면 부모 삭제 차단 (`ProtectedError`) | 주문이 있는 상품 삭제 방지 |
| `models.SET_NULL` | 부모 삭제 시 FK를 `NULL`로 변경 (`null=True` 필수) | 작성자 탈퇴 후에도 게시글 보존 |
| `models.SET_DEFAULT` | 부모 삭제 시 FK를 기본값으로 변경 | 카테고리 삭제 시 '미분류'로 이동 |
| `models.RESTRICT` | CASCADE 경로상 다른 객체에 의해 삭제될 때만 제한 | 정밀한 참조 무결성 제어 |

`related_name`은 역참조 속성의 이름입니다. 기본값인 `post_set` 대신 `user.posts.all()`처럼 자연스럽게 읽히는 복수형 이름을 명시하는 것이 좋습니다.

### M:N 관계 (`ManyToManyField`와 `through` 모델)

단순한 연결만 필요하다면 `ManyToManyField("Tag")`로 충분하지만, 실무에서는 연결 자체에 속성(추가 일시, 연결한 사람, 정렬 순서 등)이 붙는 경우가 매우 많습니다. 이때는 **명시적 중간 모델(`through`)**을 설계하세요.

```python
# blog/models.py
class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(max_length=60, unique=True)

    def __str__(self) -> str:
        return self.name


class PostTag(models.Model):
    post = models.ForeignKey("Post", on_delete=models.CASCADE, related_name="post_tags")
    tag = models.ForeignKey("Tag", on_delete=models.CASCADE, related_name="post_tags")
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["post", "tag"],
                name="uq_post_tag",
            ),
        ]
```

그리고 `Post` 모델에는 `tags = models.ManyToManyField(Tag, through=PostTag, related_name="posts", blank=True)`를 추가합니다. 나중에 메타데이터를 추가하고 싶어질 때 기존 M2M 테이블을 마이그레이션하는 비용이 크기 때문에, 핵심 도메인의 M2M 관계는 처음부터 `through` 모델을 두는 것도 좋은 전략입니다.

### 1:1 관계 (`OneToOneField`)

사용자 확장 프로필(`Profile`)이나 민감 정보 분리 테이블처럼 한 행이 다른 테이블의 정확히 한 행과 대응할 때 사용합니다. 내부적으로는 `unique=True`가 붙은 `ForeignKey`와 동일합니다.

```python
# accounts/models.py
class Profile(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="profile",
    )
    bio = models.TextField(blank=True, default="")
    website = models.URLField(blank=True, default="")
```

## 5.3 기본 CRUD 연산과 ORM 셸 실습

`python manage.py shell`에서 기본적인 CRUD 작업을 실행해 보겠습니다.

```bash
python manage.py shell
```

```python
>>> from django.contrib.auth import get_user_model
>>> from django.utils import timezone
>>> from blog.models import Post
>>>
>>> User = get_user_model()
>>> author = User.objects.get(username="kim")
>>>
>>> # Create
>>> post = Post.objects.create(
...     author=author,
...     title="Django ORM 첫걸음",
...     slug="django-orm-first-step",
...     body="모델을 설계하고 데이터를 조회해 봅니다.",
...     status=Post.Status.PUBLISHED,
...     published_at=timezone.now(),
... )
>>> post.id
1
>>>
>>> # Read
>>> Post.objects.filter(status=Post.Status.PUBLISHED)
<QuerySet [<Post: [발행됨] Django ORM 첫걸음>]>
>>> Post.objects.get(slug="django-orm-first-step")
<Post: [발행됨] Django ORM 첫걸음>
>>>
>>> # Update
>>> post.title = "Django 5.1 ORM 첫걸음"
>>> post.save(update_fields=["title", "updated_at"])
>>>
>>> # Delete
>>> deleted_count, details = Post.objects.filter(id=999).delete()
>>> deleted_count
0
```

> [!TIP]
> **부분 업데이트에는 `update_fields`를 명시하세요.**
> `post.save()`를 인자 없이 호출하면 모든 컬럼을 `UPDATE`합니다. 동시 요청이 다른 컬럼을 수정하는 상황에서 값을 덮어쓰는 **Lost Update**를 줄이려면 `post.save(update_fields=["title", "updated_at"])`처럼 변경된 필드만 지정하세요. 단, `auto_now=True` 필드는 `update_fields`에 직접 포함해야 함께 갱신됩니다.

### `get()` 사용 시 예외 처리

`get()`은 결과가 0건이면 `Model.DoesNotExist`, 2건 이상이면 `Model.MultipleObjectsReturned` 예외를 발생시킵니다. 뷰에서는 보통 `get_object_or_404(Post, slug=slug)` 헬퍼를 사용해 `DoesNotExist`를 자동으로 HTTP 404 응답으로 변환합니다.

## 5.4 모델 메서드, `@property`, 그리고 커스텀 Manager

비즈니스 로직을 뷰에 흩어놓지 말고 모델과 커스텀 `QuerySet`/`Manager`에 응집시키면(Fat Models, Thin Views) 코드가 훨씬 읽기 쉬워집니다.

```python
# blog/models.py
from django.db import models
from django.urls import reverse
from django.utils import timezone


class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(
            status=Post.Status.PUBLISHED,
            published_at__lte=timezone.now(),
        )

    def by_author(self, user):
        return self.filter(author=user)


class Post(TimeStampedModel):
    # ... 필드 정의 생략 ...
    objects = PostQuerySet.as_manager()

    def get_absolute_url(self) -> str:
        return reverse("blog:post_detail", kwargs={"slug": self.slug})

    @property
    def is_published(self) -> bool:
        return (
            self.status == self.Status.PUBLISHED
            and self.published_at is not None
            and self.published_at <= timezone.now()
        )
```

이제 어디서든 `Post.objects.published().by_author(user)`처럼 체이닝 가능한 도메인 친화적 쿼리를 작성할 수 있습니다. `get_absolute_url()`을 정의해 두면 템플릿에서 `{{ post.get_absolute_url }}`로 링크를 만들 수 있고, Django Admin에도 "사이트에서 보기" 버튼이 자동으로 표시됩니다.

## 5.5 인덱스와 제약 조건 실무 원칙

애플리케이션 레벨 검증(`clean()`, 폼 검증)은 동시성 경쟁 상태(Race Condition)를 완벽하게 막지 못합니다. 데이터 무결성의 최후 방어선은 항상 데이터베이스 제약 조건입니다.

- **`UniqueConstraint`**: 복합 유니크, 조건부 유니크(`condition=Q(is_active=True)`)를 선언해 중복 데이터를 원천 차단합니다.
- **`CheckConstraint`**: "발행 상태면 `published_at`이 필수", "할인가는 정가 이하" 같은 비즈니스 불변식을 DB에 강제합니다.
- **`Index`**: `WHERE`, `ORDER BY`, `JOIN`에 자주 등장하는 컬럼 조합에 복합 인덱스를 추가하되, 쓰기 성능 저하를 고려해 실제 쿼리 패턴에 맞춰 최소화합니다.

```python
class Meta:
    constraints = [
        # 삭제되지 않은 게시글에 한해서만 슬러그 유일성 보장 (부분 유니크 인덱스)
        models.UniqueConstraint(
            fields=["slug"],
            condition=Q(is_deleted=False),
            name="uq_active_post_slug",
        ),
    ]
```

## 요약

- 반복되는 공통 필드는 `abstract = True` 추상 기반 모델로 분리하고, 선택지 필드는 `TextChoices`/`IntegerChoices`로 관리합니다.
- 문자열 필드는 `null=True` 대신 `blank=True, default=""`를 사용하고, 금액은 반드시 `DecimalField`를 사용합니다.
- Django 5.0+의 `db_default`와 `GeneratedField`, 5.1+의 `CheckConstraint(condition=...)`를 활용해 DB 레벨의 안전성과 정확성을 높일 수 있습니다.
- `ForeignKey`, `OneToOneField`, `ManyToManyField(through=...)`에 명확한 `on_delete`와 `related_name`을 지정하고, 도메인 쿼리는 커스텀 `QuerySet.as_manager()`로 캡슐화합니다.

## 연습문제

1. `TimeStampedModel`을 상속받는 `Category`, `Post`, `Comment` 모델을 설계하고, `Comment`에는 자기 참조 `parent = ForeignKey("self", ...)`를 추가해 대댓글 구조를 표현해 보세요.
2. `Post` 모델에 `status="published"`일 때 `published_at`이 반드시 존재해야 한다는 `CheckConstraint`를 추가하고, `shell`에서 조건을 위반하는 `create()`를 실행해 `IntegrityError`가 발생하는지 확인해 보세요.
3. `OrderItem` 모델에 `unit_price`, `quantity`, 그리고 두 값을 곱한 `GeneratedField(db_persist=True)`를 추가해 저장 직후 DB가 계산한 값이 조회되는지 테스트해 보세요.
4. `PostQuerySet`에 `published()`와 `recent(days=7)` 메서드를 구현하고 `as_manager()`로 연결해 `Post.objects.published().recent(days=3)`이 정상 동작하는지 확인해 보세요.

---

[◀ 이전: 4장. 템플릿 시스템과 정적 파일](ch04-템플릿시스템과정적파일.md) | [📖 목차](00-목차.md) | [다음: 6장. QuerySet 심화와 성능 최적화 ▶](ch06-QuerySet심화와성능최적화.md)
