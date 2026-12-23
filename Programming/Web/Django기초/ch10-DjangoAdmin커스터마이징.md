# 10장. Django Admin 커스터마이징

[◀ 이전: 9장. 클래스 기반 뷰(CBV)](ch09-클래스기반뷰_CBV.md) | [📖 목차](00-목차.md) | [다음: 11장. 인증, 인가, 권한 시스템 ▶](ch11-인증_인가_권한시스템.md)

Django를 처음 접한 개발자가 가장 감탄하는 기능은 단연 **Django Admin**입니다. 모델만 등록하면 몇 분 만에 실무에서 즉시 쓸 수 있는 백오피스(관리자 페이지)가 완성됩니다. 하지만 기본 설정 그대로 운영 환경에 투입하면 대량 데이터에서 느려지거나, 실수로 중요 데이터를 삭제하거나, 복잡한 비즈니스 워크플로를 처리하기 어려워집니다.

이 장에서는 실무형 `ModelAdmin` 설계, 인라인 편집, 커스텀 액션, 검색/필터/정렬 최적화(N+1 방지), 읽기 전용 및 권한 제어, 그리고 Admin 보안 하드닝까지 다룹니다.

---

## 10.1 Admin 등록과 기본 구성

모델을 Admin에 등록할 때는 `@admin.register` 데코레이터를 사용하는 것이 깔끔합니다.

```python
# boards/admin.py
from django.contrib import admin
from .models import Category, Post, PostImage


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ("id", "name", "slug", "post_count")
    search_fields = ("name", "slug")
    prepopulated_fields = {"slug": ("name",)}
    ordering = ("name",)

    @admin.display(description="게시글 수")
    def post_count(self, obj: Category) -> int:
        return obj.posts.count()
```

### Django 5.1의 `@admin.display` 데코레이터

과거에는 `short_description`, `boolean`, `admin_order_field` 속성을 함수에 일일이 붙였지만, 최신 Django에서는 `@admin.display` 데코레이터로 훨씬 선언적으로 작성할 수 있습니다.

```python
@admin.display(description="공개 상태", boolean=True, ordering="is_published")
def published_badge(self, obj: Post) -> bool:
    return obj.is_published
```

### 사이트 브랜딩 커스터마이징

프로젝트의 메인 `urls.py` 또는 `config/admin.py`에서 Admin 상단 제목과 헤더를 서비스 이름에 맞게 변경할 수 있습니다.

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

admin.site.site_header = "DevCommunity 운영 관리"
admin.site.site_title = "DevCommunity Admin"
admin.site.index_title = "백오피스 대시보드"

urlpatterns = [
    path("ops-console/", admin.site.urls),  # 기본 /admin/ 대신 예측하기 어려운 경로 권장
    path("", include("boards.urls")),
]
```

> [!TIP]
> 프로덕션에서는 Admin URL을 기본 `/admin/` 대신 `/ops-console/`이나 별도 내부 도메인/VPN 뒤에 두는 것이 자동화 스캔 공격을 줄이는 좋은 습관입니다.

---

## 10.2 실무형 `PostAdmin`: 목록, 검색, 필터, 폼 레이아웃

운영자가 매일 수천 건의 게시글을 다루는 상황을 가정해 `PostAdmin`을 체계적으로 구성해 보겠습니다.

```python
# boards/admin.py
from django.contrib import admin, messages
from django.db.models import Count
from django.utils.html import format_html
from .models import Post, PostImage


class PostImageInline(admin.TabularInline):
    model = PostImage
    extra = 1
    fields = ("thumbnail", "image", "caption")
    readonly_fields = ("thumbnail",)

    @admin.display(description="미리보기")
    def thumbnail(self, obj: PostImage):
        if obj.image:
            return format_html(
                '<img src="{}" style="height: 48px; border-radius: 4px;" />',
                obj.image.url,
            )
        return "이미지 없음"


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = (
        "id",
        "title",
        "author_link",
        "category",
        "is_published",
        "image_count",
        "created_at",
    )
    list_display_links = ("id", "title")
    list_editable = ("is_published",)
    list_filter = ("is_published", "category", "created_at")
    search_fields = ("title", "content", "author__username", "author__email")
    date_hierarchy = "created_at"
    ordering = ("-created_at",)
    list_per_page = 30
    save_on_top = True
    autocomplete_fields = ("author", "category")
    readonly_fields = ("created_at", "updated_at")
    inlines = [PostImageInline]

    fieldsets = (
        ("기본 정보", {
            "fields": ("title", "category", "author"),
        }),
        ("본문", {
            "fields": ("content", "attachment"),
        }),
        ("공개 및 메타 정보", {
            "fields": ("is_published", "created_at", "updated_at"),
            "classes": ("collapse",),
        }),
    )

    def get_queryset(self, request):
        queryset = super().get_queryset(request)
        return (
            queryset.select_related("author", "category")
            .annotate(_image_count=Count("images"))
        )

    @admin.display(description="작성자", ordering="author__username")
    def author_link(self, obj: Post):
        return obj.author.username

    @admin.display(description="이미지 수", ordering="_image_count")
    def image_count(self, obj: Post) -> int:
        return obj._image_count
```

### 주요 옵션 요약

| 옵션 | 용도 | 실무 팁 |
| --- | --- | --- |
| `autocomplete_fields` | FK/M2M 드롭다운을 AJAX 검색창으로 변경 | 레코드가 100개 이상인 `User` 등에 필수 (대상 Admin에 `search_fields` 필요) |
| `raw_id_fields` | ID 입력 + 팝업 검색으로 대체 | 매우 단순한 초고속 조회가 필요할 때 사용 |
| `list_select_related` | 목록 쿼리에 JOIN 자동 적용 | 커스텀 `get_queryset()`으로 `select_related` + `annotate` 조합이 가장 유연 |
| `show_facets` | Django 5.0+ 필터 옆 건수 표시 | 기본값 `ALLOW`, 대용량 테이블에서는 `NEVER`로 성능 저하 방지 |
| `list_editable` | 목록에서 즉시 수정 | 남용 시 실수 가능, 공개 여부 토글처럼 단순한 필드에만 제한 |

> [!CAUTION]
> `format_html()`을 사용할 때 HTML 문자열에 사용자 입력을 f-string으로 먼저 끼워 넣지 마세요. 반드시 `format_html('<a href="{}">{}</a>', url, text)`처럼 인자로 전달해야 Django가 자동으로 XSS 이스케이프를 수행합니다. `mark_safe()`에 사용자 데이터를 직접 넘기는 것도 금지합니다.

---

## 10.3 커스텀 Admin 필터(`SimpleListFilter`)

기본 `list_filter`로 표현하기 어려운 조건(예: 이미지가 있는 게시글만 보기, 최근 7일 작성글 등)은 `admin.SimpleListFilter`로 구현합니다.

```python
# boards/admin.py
from datetime import timedelta
from django.contrib import admin
from django.utils import timezone


class HasImageFilter(admin.SimpleListFilter):
    title = "이미지 첨부 여부"
    parameter_name = "has_image"

    def lookups(self, request, model_admin):
        return [
            ("yes", "이미지 있음"),
            ("no", "이미지 없음"),
        ]

    def queryset(self, request, queryset):
        if self.value() == "yes":
            return queryset.filter(images__isnull=False).distinct()
        if self.value() == "no":
            return queryset.filter(images__isnull=True)
        return queryset


class RecentPostFilter(admin.SimpleListFilter):
    title = "작성 기간"
    parameter_name = "recent"

    def lookups(self, request, model_admin):
        return [
            ("24h", "최근 24시간"),
            ("7d", "최근 7일"),
            ("30d", "최근 30일"),
        ]

    def queryset(self, request, queryset):
        now = timezone.now()
        mapping = {
            "24h": now - timedelta(hours=24),
            "7d": now - timedelta(days=7),
            "30d": now - timedelta(days=30),
        }
        since = mapping.get(self.value())
        if since:
            return queryset.filter(created_at__gte=since)
        return queryset
```

이제 `PostAdmin.list_filter`에 `HasImageFilter`와 `RecentPostFilter`를 추가하면 우측 필터 사이드바에 바로 나타납니다.

---

## 10.4 커스텀 액션과 CSV 내보내기

운영자가 여러 행을 체크박스로 선택해 일괄 처리하는 기능은 Admin 액션으로 작성합니다.

```python
# boards/admin.py
import csv
from django.contrib import admin, messages
from django.http import HttpResponse
from .models import Post


@admin.action(description="선택한 게시글 일괄 공개")
def make_published(modeladmin, request, queryset):
    updated = queryset.update(is_published=True)
    modeladmin.message_user(
        request,
        f"{updated}건의 게시글이 공개 처리되었습니다.",
        level=messages.SUCCESS,
    )


@admin.action(description="선택한 게시글 일괄 비공개")
def make_unpublished(modeladmin, request, queryset):
    updated = queryset.update(is_published=False)
    modeladmin.message_user(
        request,
        f"{updated}건의 게시글이 비공개 처리되었습니다.",
        level=messages.WARNING,
    )


@admin.action(description="선택한 게시글 CSV 다운로드")
def export_as_csv(modeladmin, request, queryset):
    response = HttpResponse(content_type="text/csv; charset=utf-8-sig")
    response["Content-Disposition"] = 'attachment; filename="posts_export.csv"'
    writer = csv.writer(response)
    writer.writerow(["ID", "제목", "작성자", "공개 여부", "작성일"])

    for post in queryset.select_related("author"):
        writer.writerow([
            post.id,
            post.title,
            post.author.username,
            "공개" if post.is_published else "비공개",
            post.created_at.strftime("%Y-%m-%d %H:%M"),
        ])
    return response
```

> [!NOTE]
> `content_type="text/csv; charset=utf-8-sig"`로 BOM을 포함하면 Windows Excel에서 한글 CSV를 바로 열었을 때 글자가 깨지지 않습니다.

`PostAdmin`에 `actions = [make_published, make_unpublished, export_as_csv]`를 추가하면 드롭다운 메뉴에서 즉시 실행할 수 있습니다.

---

## 10.5 Admin 권한 제어와 감사 로그 보호

모든 스태프 계정에 삭제 권한을 열어두는 것은 위험합니다. `ModelAdmin`의 권한 메서드를 오버라이드해 **역할별 최소 권한 원칙**을 적용하세요.

```python
class AuditSafePostAdmin(PostAdmin):
    def has_delete_permission(self, request, obj=None):
        # 슈퍼유저만 영구 삭제 허용
        return request.user.is_superuser

    def get_readonly_fields(self, request, obj=None):
        readonly = list(super().get_readonly_fields(request, obj))
        if obj and not request.user.is_superuser:
            # 일반 스태프는 기존 게시글의 작성자를 변경할 수 없음
            readonly.append("author")
        return readonly

    def save_model(self, request, obj, form, change):
        if not change and not obj.author_id:
            obj.author = request.user
        super().save_model(request, obj, form, change)
```

---

## 10.6 성능 최적화와 자주 하는 실수

1. **목록 페이지 N+1 쿼리**: `list_display`에 외래키나 집계 메서드를 추가해 두고 `get_queryset()`에서 `select_related()` / `annotate()`를 누락하면 페이지당 수십~수백 개의 쿼리가 발생합니다.
2. **대량 `User` 드롭다운 지연**: `PostAdmin`에 `autocomplete_fields = ("author",)` 없이 일반 `<select>`로 렌더링하면 회원이 10만 명일 때 Admin 추가 페이지가 아예 열리지 않을 수 있습니다.
3. **Django 5.0+ `show_facets` 부하**: 수백만 행 테이블에서는 필터 패싯 COUNT 쿼리가 느려질 수 있으므로 `show_facets = admin.ShowFacets.NEVER`로 비활성화하세요.
4. **Admin에서 `queryset.update()`의 한계**: `update()`는 빠르지만 모델의 `save()` 메서드와 `post_save`/`pre_save` 시그널을 호출하지 않습니다. 부가 작업(캐시 무효화, 검색 색인 갱신 등)이 필요하다면 별도로 처리해야 합니다.

---

## 요약

- `@admin.register`와 `@admin.display` 데코레이터로 읽기 쉽고 선언적인 `ModelAdmin`을 작성합니다.
- `autocomplete_fields`, `get_queryset()`의 `select_related()` + `annotate()`, 그리고 `show_facets` 제어로 대용량 환경의 Admin 성능을 지킬 수 있습니다.
- `TabularInline` / `StackedInline`으로 연관 모델을 한 화면에서 편집하고, `SimpleListFilter`와 커스텀 액션으로 운영 생산성을 높입니다.
- `has_delete_permission()`, `get_readonly_fields()`, 그리고 커스텀 Admin URL로 백오피스를 안전하게 운영하세요.

---

## 연습문제

1. **댓글 인라인 추가**: `Comment` 모델에 대한 `CommentInline(admin.TabularInline)`을 만들어 `PostAdmin` 화면에서 최근 댓글을 조회/비공개 처리할 수 있게 구성하세요.
2. **커스텀 액션 안전장치**: `make_published` 액션 실행 전 이미 공개된 게시글을 제외하고 실제로 상태가 변경된 건수만 정확히 메시지로 안내하도록 개선하세요.
3. **권한 분리**: 일반 스태프 계정은 자신이 작성한 게시글만 조회·수정할 수 있고, 슈퍼유저는 모든 게시글을 조회·삭제할 수 있도록 `get_queryset()`과 `has_change_permission()`을 오버라이드하세요.
4. **Admin 성능 점검**: `django-debug-toolbar`로 `PostAdmin` 목록 페이지의 SQL 쿼리 개수를 측정하고, `select_related` 적용 전후 차이를 기록해 보세요.

---

[◀ 이전: 9장. 클래스 기반 뷰(CBV)](ch09-클래스기반뷰_CBV.md) | [📖 목차](00-목차.md) | [다음: 11장. 인증, 인가, 권한 시스템 ▶](ch11-인증_인가_권한시스템.md)
