# 16장. 테스트 전략과 pytest-django

[◀ 이전: 15장. 캐싱, 비동기 뷰, Celery](ch15-캐싱_비동기뷰_Celery.md) | [📖 목차](00-목차.md) | [다음: 17장. 보안 하드닝과 Docker 프로덕션 배포 ▶](ch17-보안하드닝과Docker프로덕션배포.md)

---

애플리케이션이 커질수록 수동으로 브라우저를 열고 API를 호출하며 기능을 검증하는 방식은 빠르게 한계에 부딪힙니다. 모델 필드 하나를 수정했을 때 예상치 못한 시리얼라이저, 권한 로직, 템플릿이 깨지는 회귀 버그(Regression Bug)를 막으려면 자동화된 테스트 스위트가 필수입니다. 이 장에서는 Django 기본 `TestCase`와 현대적인 `pytest-django` 생태계를 비교하고, `factory_boy` 기반 테스트 데이터 생성, DRF API 테스트, 쿼리 수 검증, 외부 연동 모킹, 커버리지 측정 및 GitHub Actions CI 자동화까지 실무 테스트 전략을 체계적으로 다룹니다.

## 16.1 Django 테스트 피라미드와 도구 선택

실무에서 테스트는 속도와 범위의 균형을 맞추는 피라미드 구조로 설계합니다.

```mermaid
flowchart TD
    E2E["E2E / 브라우저 테스트 (소수: Playwright 등)"] --> INT["통합 / API 테스트 (중간: APIClient, DB 트랜잭션)"]
    INT --> UNIT["단위 테스트 (다수: 모델 메서드, 폼 검증, 서비스 함수)"]
```

| 테스트 계층 | 검증 대상 | DB 사용 여부 | 권장 비율 | 실행 속도 |
| :--- | :--- | :--- | :--- | :--- |
| 단위 테스트 | 유틸리티 함수, 비즈니스 규칙, 폼/시리얼라이저 검증 | 가능하면 미사용 | 60~70% | 매우 빠름 (ms) |
| 통합·API 테스트 | 뷰/ViewSet, 권한, ORM 쿼리, 시그널, 미들웨어 | 테스트 DB 사용 | 25~35% | 보통 |
| E2E 테스트 | 회원가입→작성→댓글 등 핵심 사용자 흐름 | 전체 스택 | 5~10% | 느림 |

Django는 기본으로 Python 표준 `unittest` 기반의 `django.test.TestCase`를 제공합니다. 그러나 실무에서는 다음과 같은 이유로 **`pytest` + `pytest-django`** 조합이 사실상 표준처럼 쓰입니다.

- `assert` 문 하나로 직관적인 단언(Assertion)과 상세한 실패 diff 제공
- `@pytest.fixture`를 통한 유연한 의존성 주입과 스코프 제어(`function`, `class`, `module`, `session`)
- `@pytest.mark.parametrize`로 경계값 테스트를 간결하게 작성
- `pytest-xdist`로 멀티코어 병렬 실행, `pytest-cov`로 커버리지 리포트 자동 생성

## 16.2 pytest-django 설치 및 환경 설정

필요한 테스트 패키지를 설치합니다.

```bash
pip install pytest pytest-django pytest-cov factory-boy
```

프로젝트 루트의 `pyproject.toml`에 `pytest` 설정을 선언하면 매번 커맨드라인 옵션을 길게 입력할 필요가 없습니다.

```toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings.test"
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = "-ra --strict-markers --tb=short --reuse-db"
markers = [
    "slow: 실행 시간이 긴 테스트",
    "integration: 외부 연동 또는 다중 계층 통합 테스트",
]
```

> [!TIP]
> `--reuse-db` 옵션을 사용하면 테스트 실행마다 테스트 DB를 새로 만들고 마이그레이션을 다시 돌리는 비용을 크게 줄일 수 있습니다. 마이그레이션을 변경한 뒤에만 `pytest --create-db`를 실행해 DB 스키마를 재생성하세요.

테스트 전용 설정 파일 `config/settings/test.py`는 속도와 격리를 최우선으로 구성합니다.

```python
# config/settings/test.py
from .base import *  # noqa: F403

DEBUG = False
SECRET_KEY = "test-only-insecure-secret-key"

# 테스트에서 비밀번호 해싱 비용을 낮춰 회원가입/로그인 테스트 속도를 대폭 개선
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.MD5PasswordHasher",
]

# 외부 SMTP 대신 메모리 백엔드 사용
EMAIL_BACKEND = "django.core.mail.backends.locmem.EmailBackend"

# 외부 Redis 의존 없이 로컬 메모리 캐시 사용
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
    }
}

# Celery 태스크를 브로커 없이 동기 실행
CELERY_TASK_ALWAYS_EAGER = True
CELERY_TASK_EAGER_PROPAGATES = True
```

`MD5PasswordHasher`는 운영 환경에서 절대 쓰면 안 되지만, 테스트에서는 Argon2/PBKDF2 해싱 시간을 밀리초 이하로 줄여 수백 개의 인증 테스트 속도를 몇 배 이상 빠르게 만들어 줍니다.

## 16.3 핵심 픽스처와 DB 접근 제어

`pytest-django`는 안전을 위해 기본적으로 **테스트에서 DB 접근을 차단**합니다. DB가 필요한 테스트에는 `@pytest.mark.django_db` 마커를 명시해야 합니다.

```python
# tests/conftest.py
import pytest
from rest_framework.test import APIClient


@pytest.fixture
def api_client() -> APIClient:
    return APIClient()


@pytest.fixture
def user(django_user_model):
    return django_user_model.objects.create_user(
        username="kim_dev",
        email="kim@example.com",
        password="strong-password-123!",
    )


@pytest.fixture
def auth_client(api_client: APIClient, user) -> APIClient:
    api_client.force_authenticate(user=user)
    return api_client
```

`pytest-django`가 기본으로 제공하는 주요 내장 픽스처는 다음과 같습니다.

| 픽스처 | 역할 |
| :--- | :--- |
| `client` | Django 기본 테스트 클라이언트 (`django.test.Client`) |
| `django_user_model` | `AUTH_USER_MODEL`로 설정된 활성 사용자 모델 클래스 |
| `settings` | 테스트 범위 안에서 Django 설정을 안전하게 덮어쓰는 객체 |
| `mailoutbox` | `locmem` 이메일 백엔드로 발송된 메일 목록 |
| `django_assert_num_queries` | 블록 내부에서 실행된 SQL 쿼리 개수를 정확히 검증 |
| `django_assert_max_num_queries` | SQL 쿼리 개수의 상한선을 검증 |

```python
# tests/test_settings_and_mail.py
import pytest
from django.core.mail import send_mail


def test_welcome_email_sent(mailoutbox, settings):
    settings.DEFAULT_FROM_EMAIL = "noreply@example.com"
    send_mail(
        subject="가입을 환영합니다",
        message="계정이 활성화되었습니다.",
        from_email=None,
        recipient_list=["new@example.com"],
    )

    assert len(mailoutbox) == 1
    assert mailoutbox[0].subject == "가입을 환영합니다"
    assert mailoutbox[0].from_email == "noreply@example.com"
```

## 16.4 factory_boy로 유지보수 가능한 테스트 데이터 만들기

픽스처 파일(JSON)을 수동으로 관리하면 모델 필드가 하나 추가될 때마다 수십 개의 픽스처를 고쳐야 합니다. `factory_boy`는 필요한 속성만 오버라이드해 객체를 생성하는 팩토리 패턴을 제공합니다.

```python
# posts/factories.py
import factory
from django.contrib.auth import get_user_model

from .models import Comment, Post, Tag

User = get_user_model()


class UserFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = User
        skip_postgeneration_save = True

    username = factory.Sequence(lambda n: f"user_{n}")
    email = factory.LazyAttribute(lambda obj: f"{obj.username}@example.com")
    is_active = True

    @factory.post_generation
    def password(self, create, extracted, **kwargs):
        raw_password = extracted or "test-pass-1234!"
        self.set_password(raw_password)
        if create:
            self.save(update_fields=["password"])


class TagFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Tag

    name = factory.Sequence(lambda n: f"tag-{n}")
    slug = factory.LazyAttribute(lambda obj: obj.name.lower())


class PostFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Post
        skip_postgeneration_save = True

    author = factory.SubFactory(UserFactory)
    title = factory.Sequence(lambda n: f"테스트 게시글 {n}")
    content = "실무 Django 테스트를 위한 본문입니다."
    status = Post.Status.PUBLISHED

    @factory.post_generation
    def tags(self, create, extracted, **kwargs):
        if not create or not extracted:
            return
        self.tags.add(*extracted)


class CommentFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Comment

    post = factory.SubFactory(PostFactory)
    author = factory.SubFactory(UserFactory)
    body = "유익한 글 감사합니다."
```

> [!IMPORTANT]
> `build()`는 DB에 저장하지 않고 메모리 객체만 생성하며, `create()`는 실제 DB에 `INSERT`합니다. 순수 모델 메서드나 문자열 포맷팅을 검증할 때는 `build()`를 써서 불필요한 DB I/O를 피하세요.

## 16.5 모델, 폼, DRF API 테스트 실전

### 모델과 파라미터화 테스트

`@pytest.mark.parametrize`를 사용하면 경계값과 예외 케이스를 중복 없이 검증할 수 있습니다.

```python
# posts/tests/test_models.py
import pytest
from django.core.exceptions import ValidationError

from posts.factories import PostFactory
from posts.models import Post

pytestmark = pytest.mark.django_db


def test_post_str_returns_title():
    post = PostFactory.build(title="Django 5.1 출시 정리")
    assert str(post) == "Django 5.1 출시 정리"


@pytest.mark.parametrize(
    ("title", "expected_valid"),
    [
        ("정상 제목", True),
        ("", False),
        ("가" * 201, False),
    ],
)
def test_post_title_validation(title, expected_valid):
    post = PostFactory.build(title=title)
    if expected_valid:
        post.full_clean(exclude=["author"])
    else:
        with pytest.raises(ValidationError) as exc_info:
            post.full_clean(exclude=["author"])
        assert "title" in exc_info.value.message_dict
```

### DRF API 권한 및 상태 코드 테스트

게시글 수정·삭제 API는 **인증 여부**와 **작성자 권한(Object-level Permission)**을 모두 검증해야 합니다.

```python
# posts/tests/test_api.py
import pytest
from django.urls import reverse
from rest_framework import status

from posts.factories import PostFactory, UserFactory
from posts.models import Post

pytestmark = pytest.mark.django_db


def test_create_post_requires_authentication(api_client):
    url = reverse("post-list")
    response = api_client.post(url, {"title": "익명 글", "content": "본문"}, format="json")
    assert response.status_code == status.HTTP_401_UNAUTHORIZED


def test_authenticated_user_can_create_post(auth_client, user):
    url = reverse("post-list")
    payload = {"title": "새 게시글", "content": "pytest로 검증하는 API"}
    response = auth_client.post(url, payload, format="json")

    assert response.status_code == status.HTTP_201_CREATED
    assert response.data["title"] == "새 게시글"
    assert Post.objects.filter(author=user, title="새 게시글").exists()


def test_other_user_cannot_delete_post(api_client):
    author = UserFactory()
    intruder = UserFactory()
    post = PostFactory(author=author)

    api_client.force_authenticate(user=intruder)
    url = reverse("post-detail", kwargs={"pk": post.pk})
    response = api_client.delete(url)

    assert response.status_code == status.HTTP_403_FORBIDDEN
    assert Post.objects.filter(pk=post.pk).exists()
```

## 16.6 N+1 쿼리 회귀 방지와 외부 의존성 모킹

### 쿼리 수 단언으로 성능 보호

기능 테스트만 통과하고 `select_related()`/`prefetch_related()`가 실수로 빠지면 운영 환경에서 심각한 N+1 병목이 생깁니다. `django_assert_num_queries`로 쿼리 수를 고정하면 이런 성능 회귀를 CI에서 즉시 잡아낼 수 있습니다.

```python
def test_post_list_avoids_n_plus_one(api_client, django_assert_num_queries):
    PostFactory.create_batch(10)
    url = reverse("post-list")

    # COUNT 쿼리 1회 + 목록 조회(select_related author) 1회 + 태그 prefetch 1회
    with django_assert_num_queries(3):
        response = api_client.get(url)

    assert response.status_code == status.HTTP_200_OK
    assert response.data["count"] == 10
```

데이터를 10건이 아닌 30건으로 늘려도 쿼리 수가 여전히 `3`인지 확인하면 완벽한 O(1) 쿼리 검증이 됩니다.

### 외부 API·시간·스토리지 모킹

결제 게이트웨이, 슬랙 웹훅, 외부 AI API처럼 네트워크를 타는 코드는 `unittest.mock.patch` 또는 `pytest-mock`의 `mocker` 픽스처로 격리합니다.

```python
from unittest.mock import patch


def test_publish_notifies_webhook(auth_client, user):
    post = PostFactory(author=user, status=Post.Status.DRAFT)
    url = reverse("post-publish", kwargs={"pk": post.pk})

    with patch("posts.services.send_slack_notification") as mock_notify:
        response = auth_client.post(url)

    assert response.status_code == status.HTTP_200_OK
    mock_notify.assert_called_once_with(post_id=post.pk, title=post.title)
```

> [!WARNING]
> 모킹 경로는 함수가 **정의된 모듈**이 아니라 **실제로 import되어 호출되는 모듈** 기준이어야 합니다. `posts/services.py`에서 `from common.slack import send_slack_notification`으로 가져왔다면 `posts.services.send_slack_notification`을 패치해야 합니다.

## 16.7 커버리지 측정과 GitHub Actions CI 자동화

로컬에서 브랜치 커버리지를 측정하고 누락된 줄을 확인합니다.

```bash
pytest --cov=posts --cov=accounts --cov-branch --cov-report=term-missing
```

출력 예시:

```text
========================= test session starts =========================
platform linux -- Python 3.12.7, pytest-8.3.3, pluggy-1.5.0
django: version: 5.1.3, settings: config.settings.test (from ini)
collected 24 items

posts/tests/test_models.py ....                                  [ 16%]
posts/tests/test_api.py ....................                     [100%]

---------- coverage: platform linux, python 3.12.7 -----------
Name                  Stmts   Miss Branch BrPart  Cover   Missing
-----------------------------------------------------------------
posts/models.py          48      2     10      1    95%   42-43
posts/serializers.py     56      0     14      0   100%
posts/views.py           64      3     16      2    94%   88-90
-----------------------------------------------------------------
TOTAL                   168      5     40      3    96%
========================= 24 passed in 1.42s ==========================
```

GitHub Actions에서 PostgreSQL 서비스 컨테이너와 함께 매 PR마다 테스트를 자동 실행할 수 있습니다.

```yaml
# .github/workflows/ci.yml
name: Django CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    env:
      DJANGO_SETTINGS_MODULE: config.settings.test
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/test_db

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"
      - name: Install dependencies
        run: pip install -r requirements/dev.txt
      - name: Check missing migrations
        run: python manage.py makemigrations --check --dry-run
      - name: Run pytest with coverage
        run: pytest --cov --cov-fail-under=85
```

`makemigrations --check --dry-run` 단계를 넣어 두면 모델만 수정하고 마이그레이션 파일을 커밋하지 않은 실수를 머지 전에 바로 차단할 수 있습니다.

## 16.8 자주 하는 실수와 모범 사례

- **테스트 간 상태 공유 금지**: 전역 리스트나 클래스 변수에 테스트 데이터를 누적하면 실행 순서에 따라 통과 여부가 달라집니다. 항상 픽스처와 DB 트랜잭션 격리에 의존하세요.
- **SQLite 통과 ≠ PostgreSQL 통과**: JSONField 쿼리, `distinct("field")`, 대소문자 구분 등은 SQLite와 PostgreSQL의 동작이 다릅니다. CI에서는 반드시 운영과 같은 DB 엔진으로 테스트하세요.
- **구현 세부사항이 아닌 계약(Contract) 검증**: 뷰 내부의 private 메서드 호출 횟수보다 HTTP 상태 코드, 응답 JSON 스키마, DB 최종 상태를 검증하는 테스트가 리팩터링에 강합니다.

## 요약

- 테스트 피라미드(단위 > 통합·API > E2E)로 속도와 신뢰성의 균형을 맞춘다.
- `pytest-django`와 `pyproject.toml` 설정, 테스트 전용 `settings/test.py`(`MD5PasswordHasher`, `locmem`)로 실행 속도를 높인다.
- `factory_boy`로 모델 변경에 강한 테스트 데이터를 생성하고, `django_assert_num_queries`로 N+1 성능 회귀를 자동 차단한다.
- 외부 연동은 `patch`로 격리하고, GitHub Actions CI에서 마이그레이션 누락 체크와 커버리지 검증을 자동화한다.

## 연습문제

1. `CommentFactory`를 활용해 특정 게시글에 달린 댓글 목록 조회 API의 응답 개수와 `django_assert_num_queries` 쿼리 수를 검증하는 테스트를 작성하세요.
2. `@pytest.mark.parametrize`를 사용해 비밀번호 변경 API에서 (a) 기존 비밀번호 불일치, (b) 새 비밀번호 너무 짧음, (c) 정상 변경 세 가지 케이스를 하나의 테스트 함수로 작성하세요.
3. `patch`를 사용해 게시글 삭제 시 외부 이미지 스토리지 삭제 함수(`delete_media_file`)가 정확히 한 번 호출되는지 검증하는 단위 테스트를 구현하세요.
4. `pyproject.toml`에 `slow` 마커를 등록하고, `-m "not slow"` 옵션으로 빠른 테스트만 선택 실행해 보세요.

---

[◀ 이전: 15장. 캐싱, 비동기 뷰, Celery](ch15-캐싱_비동기뷰_Celery.md) | [📖 목차](00-목차.md) | [다음: 17장. 보안 하드닝과 Docker 프로덕션 배포 ▶](ch17-보안하드닝과Docker프로덕션배포.md)
