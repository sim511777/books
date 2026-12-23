# 6장. QuerySet 심화와 성능 최적화

[◀ 이전: 5장. 모델 설계와 ORM 기초](ch05-모델설계와ORM기초.md) | [📖 목차](00-목차.md) | [다음: 7장. 마이그레이션과 데이터베이스 실무 ▶](ch07-마이그레이션과데이터베이스실무.md)

---

Django ORM은 개발 속도를 극적으로 높여주지만, 내부적으로 어떤 SQL이 몇 번 실행되는지 이해하지 못하면 트래픽이 늘어나는 순간 심각한 성능 병목에 직면하게 됩니다. 이 장에서는 **QuerySet의 지연 평가(Lazy Evaluation)와 캐싱**, **N+1 문제의 진단과 해결(`select_related` / `prefetch_related` / `Prefetch`)**, **`Q`·`F`·`Subquery`·집계 함수**, 그리고 **대량 데이터 처리 전략**을 실무 코드와 실제 SQL 예시로 정리합니다.

## 6.1 지연 평가(Lazy Evaluation)와 캐싱

`QuerySet`은 생성하는 순간 데이터베이스에 접속하지 않습니다. **실제로 데이터가 필요해지는 시점**에만 SQL을 생성해 실행합니다.

```python
from blog.models import Post

# 이 세 줄은 SQL을 단 한 번도 실행하지 않습니다.
qs = Post.objects.filter(status=Post.Status.PUBLISHED)
qs = qs.filter(view_count__gte=100)
qs = qs.order_by("-published_at")

# 아래 중 하나를 수행하는 순간 SQL이 실행(평가)됩니다.
posts = list(qs)          # 전체 평가 + 내부 캐시에 저장
for post in qs:           # 위에서 이미 캐시되어 재쿼리 없음
    print(post.title)
```

QuerySet이 평가(evaluation)되는 대표적인 시점은 다음과 같습니다.

- 반복문(`for`), `list(qs)`, `bool(qs)`, `len(qs)`
- 슬라이싱 시 step이 지정된 경우(`qs[::2]`)
- `repr(qs)` (셸에서 변수만 출력할 때)
- `qs.exists()`, `qs.count()`, `qs.first()`, `qs.last()`, `qs.aggregate()`

### 흔한 안티패턴: 존재 확인과 개수 세기

```python
# 나쁜 예: 전체 행을 메모리에 올린 뒤 파이썬에서 검사
if len(qs) > 0:
    ...
if qs:
    ...

# 좋은 예: SELECT 1 ... LIMIT 1 또는 SELECT COUNT(*) 사용
if qs.exists():
    ...
total = qs.count()
```

단, 이후 코드에서 곧바로 `for post in qs:`로 전체 결과를 순회할 계획이라면 오히려 `if qs:`로 한 번에 캐싱하고 재사용하는 편이 쿼리를 한 번 줄여줍니다(`exists()`와 `count()`는 QuerySet 캐시를 채우지 않습니다).

## 6.2 N+1 문제와 `select_related` / `prefetch_related`

Django 성능 장애의 1순위 원인은 단연 **N+1 쿼리 문제**입니다.

```python
# N+1 문제가 발생하는 코드
posts = Post.objects.filter(status=Post.Status.PUBLISHED)[:20]
for post in posts:
    # 매 반복마다 author 테이블에 별도의 SELECT 쿼리가 실행됨!
    print(post.title, post.author.username)
```

게시글 20건을 조회하는 쿼리 **1번** + 각 게시글의 작성자를 조회하는 쿼리 **20번** = 총 **21번**의 SQL이 실행됩니다.

```mermaid
flowchart LR
    subgraph Bad["N+1 문제 (21 Queries)"]
        Q1["SELECT * FROM blog_post LIMIT 20"]
        Q2["SELECT * FROM auth_user WHERE id=1"]
        Q3["SELECT * FROM auth_user WHERE id=2"]
        Q4["... 18번 더 실행"]
        Q1 --> Q2 --> Q3 --> Q4
    end

    subgraph Good["select_related (1 Query)"]
        S1["SELECT ... FROM blog_post<br/>INNER JOIN auth_user ON ... LIMIT 20"]
    end
```

### 언제 무엇을 쓸까?

| 메서드 | SQL 동작 | 적합한 관계 |
|---|---|---|
| `select_related("author", "category")` | `INNER JOIN` / `LEFT OUTER JOIN` (단일 쿼리) | `ForeignKey`, `OneToOneField` (정방향 1:1 / N:1) |
| `prefetch_related("tags", "comments")` | 별도 `SELECT ... WHERE id IN (...)` 후 파이썬에서 매핑 | `ManyToManyField`, 역참조 `ForeignKey` (1:N / M:N) |

```python
from django.db.models import Prefetch
from blog.models import Comment, Post

# 1. 정방향 FK는 select_related, M2M과 역참조는 prefetch_related
approved_comments = (
    Comment.objects.filter(is_approved=True)
    .select_related("author")
    .order_by("created_at")
)

posts = (
    Post.objects.published()
    .select_related("author", "author__profile")
    .prefetch_related(
        "tags",
        Prefetch("comments", queryset=approved_comments, to_attr="approved_comments"),
    )
)

for post in posts:
    print(post.author.username, [t.name for t in post.tags.all()])
    for comment in post.approved_comments:
        print("  -", comment.author.username, comment.body)
```

> [!WARNING]
> **`prefetch_related("comments")`를 해놓고 루프 안에서 `post.comments.filter(is_approved=True)`를 호출하면 캐시가 깨집니다.**
> `.filter()`, `.order_by()`, `.count()` 같은 새 QuerySet 메서드를 호출하면 미리 가져온 데이터를 무시하고 DB에 새 쿼리를 날립니다. 필터링된 역참조 결과가 필요하다면 위처럼 `Prefetch(..., to_attr="approved_comments")`를 사용해 파이썬 리스트로 접근하세요.

## 6.3 `Q`, `F`, `annotate`, `aggregate`, 그리고 `Subquery`

### 복잡한 조건 결합: `Q` 객체

기본 `filter()`는 인자를 `AND`로 묶습니다. `OR`, `NOT` 조건은 `Q` 객체로 조합합니다.

```python
from django.db.models import Q

qs = Post.objects.filter(
    Q(status=Post.Status.PUBLISHED)
    & (Q(title__icontains="django") | Q(body__icontains="django"))
    & ~Q(author__username="banned_user")
)
```

### 경쟁 상태(Race Condition) 없는 원자적 업데이트: `F` 표현식

조회수를 증가시킬 때 파이썬 메모리에서 `+ 1`을 해서 `save()`하면 동시 요청 시 누락이 발생합니다.

```python
from django.db.models import F

# 나쁜 예: Race Condition 발생 가능
post = Post.objects.get(pk=post_id)
post.view_count += 1
post.save(update_fields=["view_count"])

# 좋은 예: DB 레벨에서 원자적으로 증가
# SQL: UPDATE blog_post SET view_count = view_count + 1 WHERE id = 1
Post.objects.filter(pk=post_id).update(view_count=F("view_count") + 1)
```

> [!TIP]
> `F()` 표현식을 사용해 `save()`한 인스턴스의 필드 값은 DB 표현식 객체로 남아 있으므로, 같은 객체에서 최신 숫자가 필요하다면 `post.refresh_from_db(fields=["view_count"])`를 호출하세요.

### 집계(`aggregate`)와 행별 주석(`annotate`)

```python
from django.db.models import Avg, Count, Q, Sum

# 전체 통계 (딕셔너리 반환)
stats = Post.objects.published().aggregate(
    total_posts=Count("id"),
    total_views=Sum("view_count"),
    avg_views=Avg("view_count"),
)
# {'total_posts': 128, 'total_views': 45210, 'avg_views': 353.2}

# 게시글별 승인된 댓글 수와 좋아요 수를 함께 조회 (distinct=True 주의!)
posts_with_counts = Post.objects.published().annotate(
    comment_count=Count("comments", filter=Q(comments__is_approved=True), distinct=True),
    tag_count=Count("tags", distinct=True),
)
```

여러 개의 역참조 테이블을 동시에 `annotate(Count(...))`하면 SQL 조인 곱(Cartesian Product)으로 개수가 뻥튀기됩니다. 위처럼 반드시 `distinct=True`를 붙이거나 `Subquery`를 사용하세요.

### 상관 서브쿼리: `Subquery`와 `OuterRef`

각 게시글의 "가장 최근 댓글 내용" 하나만 목록 쿼리에서 함께 가져오고 싶을 때 유용합니다.

```python
from django.db.models import OuterRef, Subquery
from blog.models import Comment, Post

latest_comment_qs = Comment.objects.filter(
    post=OuterRef("pk"),
    is_approved=True,
).order_by("-created_at")

posts = Post.objects.published().annotate(
    latest_comment_body=Subquery(latest_comment_qs.values("body")[:1]),
    latest_comment_at=Subquery(latest_comment_qs.values("created_at")[:1]),
)
```

## 6.4 메모리와 네트워크 비용 줄이기

### `only()`, `defer()`, `values()`, `values_list()`

본문(`body`)이 수십 KB인 게시글 목록 페이지에서 제목과 작성일만 필요하다면 불필요한 대용량 컬럼을 전송하지 않는 것이 유리합니다.

```python
# 모델 인스턴스 유지 + 필요한 컬럼만 SELECT
posts = Post.objects.published().only("id", "title", "slug", "published_at")

# 딕셔너리/튜플로 경량 조회 (API 직렬화, CSV 내보내기 등)
rows = Post.objects.published().values_list("id", "title")
ids = list(Post.objects.published().values_list("id", flat=True))
```

주의할 점은 `only()`로 제외된 필드(예: `post.body`)에 루프 안에서 접근하면 매 행마다 추가 `SELECT`가 발생한다는 것입니다. 정말 사용하지 않을 컬럼만 제외하세요.

### 대량 데이터 처리: `bulk_create`, `bulk_update`, `iterator`

수천~수만 건의 데이터를 처리할 때는 단건 `save()` 루프를 피합니다.

```python
from blog.models import Post, Tag

# 1. 대량 생성 (batch_size로 쿼리 크기 제어)
tags = [Tag(name=f"tag-{i}", slug=f"tag-{i}") for i in range(1000)]
Tag.objects.bulk_create(tags, batch_size=500, ignore_conflicts=True)

# 2. 대량 수정
posts = list(Post.objects.filter(status=Post.Status.DRAFT))
for post in posts:
    post.status = Post.Status.ARCHIVED
Post.objects.bulk_update(posts, fields=["status"], batch_size=500)

# 3. 대량 순회 시 메모리 폭주 방지 (서버 측 커서/청크 스트리밍)
for post in Post.objects.all().iterator(chunk_size=1000):
    process(post)
```

> [!NOTE]
> `bulk_create()`와 `bulk_update()`는 모델의 `save()` 메서드와 `pre_save`/`post_save` 시그널을 호출하지 않습니다. `auto_now=True` 필드도 자동으로 갱신되지 않으므로 필요시 `fields`에 포함해 직접 값을 넣어주어야 합니다.

## 6.5 SQL 확인과 쿼리 회귀 테스트

실행되는 SQL을 눈으로 확인하는 가장 간단한 방법은 `qs.query`와 `connection.queries`입니다.

```python
from django.db import connection, reset_queries
from blog.models import Post

# DEBUG=True 환경에서 실행 SQL 수와 내용 확인
reset_queries()
posts = list(Post.objects.published().select_related("author")[:10])
print(f"실행된 쿼리 수: {len(connection.queries)}")
for q in connection.queries:
    print(q["time"], q["sql"])
```

자동화 테스트에서는 `assertNumQueries`로 N+1 회귀를 사전에 차단할 수 있습니다.

```python
def test_post_list_no_n_plus_one(client, django_assert_num_queries):
    with django_assert_num_queries(2):
        response = client.get("/blog/")
    assert response.status_code == 200
```

더 정밀한 병목 분석이 필요할 때는 PostgreSQL의 `qs.explain(analyze=True)`로 실제 실행 계획(Seq Scan vs Index Scan)과 소요 시간을 확인하세요.

## 요약

- `QuerySet`은 지연 평가되며, 실제 소비 시점에만 SQL을 실행해 결과를 캐싱합니다.
- 정방향 `ForeignKey`/`OneToOneField`는 `select_related`, 역참조와 `ManyToManyField`는 `prefetch_related`(필터링 필요 시 `Prefetch(..., to_attr=...)`)로 N+1 문제를 해결합니다.
- `Q` 객체로 복합 조건을, `F` 표현식으로 원자적 업데이트를, `Subquery`/`OuterRef`와 `distinct=True`로 안전한 집계를 구현합니다.
- 대량 작업에는 `bulk_create`/`bulk_update`/`iterator`를 활용하고, `assertNumQueries`와 `explain(analyze=True)`로 성능을 지속 검증합니다.

## 연습문제

1. `Post` 목록 뷰에서 의도적으로 `select_related("author")`를 뺀 상태와 넣은 상태의 SQL 쿼리 개수를 `connection.queries` 또는 `django-debug-toolbar`로 비교해 보세요.
2. `Prefetch`와 `to_attr`를 사용해 발행된 게시글 목록을 조회하면서 각 게시글의 승인된 댓글(`is_approved=True`)과 댓글 작성자 정보까지 총 3개 이하의 쿼리로 조회하는 코드를 작성해 보세요.
3. 동시 요청 시 조회수 누락을 방지하도록 `F("view_count") + 1` 기반의 조회수 증가 로직을 작성하고, `refresh_from_db()`로 결과를 검증해 보세요.
4. `Subquery`와 `OuterRef`를 사용해 각 카테고리별로 가장 최근에 발행된 게시글의 제목을 `annotate`로 함께 조회해 보세요.

---

[◀ 이전: 5장. 모델 설계와 ORM 기초](ch05-모델설계와ORM기초.md) | [📖 목차](00-목차.md) | [다음: 7장. 마이그레이션과 데이터베이스 실무 ▶](ch07-마이그레이션과데이터베이스실무.md)
