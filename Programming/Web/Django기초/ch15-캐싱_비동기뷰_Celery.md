# 15장. 캐싱, 비동기 뷰, Celery

[◀ 이전: 14장. DRF 인증, 권한, 페이지네이션, 문서화](ch14-DRF인증_권한_페이지네이션_문서화.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트 전략: pytest-django ▶](ch16-테스트전략_pytest_django.md)

---

쿼리를 최적화(`select_related`, 인덱스)한 뒤에도 트래픽이 계속 늘어나면, 매 요청마다 똑같은 데이터를 DB에서 다시 계산하거나 이메일 발송·이미지 리사이징·외부 결제 API 호출이 끝날 때까지 HTTP 응답을 붙잡고 있는 병목에 부딪힙니다. 이 장에서는 Django 5.1+의 성능을 다음 단계로 끌어올리는 세 가지 무기인 **Redis 캐싱**, **비동기 뷰(Async Views)**, 그리고 **Celery 백그라운드 작업 큐**를 실전 코드와 함께 익힙니다.

### 이 장의 학습 목표

- Django 내장 `RedisCache` 백엔드를 설정하고 저수준 캐시·버전 무효화 패턴을 구현할 수 있다.
- ASGI 환경에서 Django 5.1+ 비동기 뷰와 비동기 ORM(`aget`/`aiterator`)을 올바르게 사용할 수 있다.
- Celery + Redis 브로커를 연동하여 재시도·지수 백오프·`transaction.on_commit()`을 갖춘 안정적인 백그라운드 태스크와 Beat 스케줄을 작성할 수 있다.

---

## 15.1 Redis 캐시 연동

Django 4.0부터 공식 내장된 `RedisCache` 백엔드를 사용하면 별도의 서드파티 백엔드 없이도 안정적으로 Redis를 연결할 수 있습니다.

```bash
pip install "redis>=5.0"
```

```python
# config/settings.py
import os

CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": os.getenv("REDIS_URL", "redis://127.0.0.1:6379/1"),
        "KEY_PREFIX": "community",
        "TIMEOUT": 300,  # 기본 TTL: 5분
    }
}
```

> **실무 팁**:
> - 캐시, 세션, Celery 브로커는 Redis DB 번호를 나누거나(예: 캐시 `/1`, 브로커 `/2`) 별도의 Redis 인스턴스로 분리하세요. 캐시 메모리가 가득 차 `maxmemory-policy`가 작동할 때 대기 중인 Celery 작업이 삭제되는 사고를 막을 수 있습니다.
> - 개발 환경에서는 `docker run -d -p 6379:6379 redis:7-alpine` 한 줄로 Redis를 빠르게 띄울 수 있습니다.

---

## 15.2 실전 캐싱 패턴과 무효화 전략

### 1) Cache-Aside(Look-Aside) 패턴

가장 널리 쓰이는 패턴으로, 먼저 캐시를 조회하고 없으면(Cache Miss) DB에서 계산해 캐시에 채워 넣습니다.

```python
# articles/services.py
from django.core.cache import cache
from django.db.models import Count, Q

from .models import Article, Category

CATEGORY_STATS_KEY = "articles:category_stats:v1"


def get_category_stats() -> list[dict]:
    """카테고리별 공개 게시글 수 통계를 10분간 캐싱."""
    data = cache.get(CATEGORY_STATS_KEY)
    if data is not None:
        return data

    stats = list(
        Category.objects.annotate(
            published_count=Count(
                "articles",
                filter=Q(articles__status=Article.Status.PUBLISHED),
            )
        )
        .values("id", "name", "slug", "published_count")
        .order_by("-published_count", "name")
    )
    cache.set(CATEGORY_STATS_KEY, stats, timeout=600)
    return stats


def invalidate_category_stats() -> None:
    cache.delete(CATEGORY_STATS_KEY)
```

### 2) `get_or_set()`과 뷰 레벨 `@cache_page`

간단한 값은 `cache.get_or_set("key", callable, timeout=300)`으로 한 줄에 처리할 수 있습니다. 또한 변경이 거의 없는 공개 엔드포인트는 `@cache_page`로 응답 전체를 캐싱합니다.

```python
from django.views.decorators.cache import cache_page
from django.views.decorators.vary import vary_on_headers

@cache_page(60 * 5)
@vary_on_headers("Accept-Language")
def public_notice_list(request):
    ...
```

> **주의**: 로그인 사용자마다 다른 데이터가 내려가는 응답에 `@cache_page`를 잘못 걸면 **A 사용자의 개인정보가 B 사용자에게 노출**되는 심각한 보안 사고가 발생합니다. 사용자별 데이터는 절대 공용 `@cache_page`로 캐싱하지 말고, 사용자 ID가 포함된 캐시 키(`f"dashboard:user:{user_id}"`)로 저수준 캐싱하세요.

### 3) 실무 캐싱 함정: 캐시 스탬피드(Cache Stampede)

인기 있는 캐시 키가 만료되는 순간, 수백 개의 동시 요청이 모두 DB로 몰려 부하가 폭증하는 현상입니다. 완화 방법으로는 다음을 사용합니다.

- TTL에 약간의 무작위 지터(예: `300 + random.randint(0, 60)`)를 더해 키들이 동시에 만료되지 않게 분산합니다.
- 매우 비싼 집계 데이터는 만료 시점에 요청자가 갱신하지 않고, **Celery Beat가 주기적으로 백그라운드에서 캐시를 미리 갱신(Cache Warming)**합니다.

---

## 15.3 Django 5.1+ 비동기 뷰(Async Views)

비동기 뷰는 CPU 계산을 빠르게 만들지 않지만, **외부 HTTP API 호출처럼 대기 시간(I/O)이 긴 작업**에서 워커 스레드를 점유하지 않고 높은 동시성을 처리할 수 있게 해줍니다.

### 1) 외부 API 병렬 호출 예제 (`httpx`)

```bash
pip install "httpx>=0.27" "uvicorn[standard]>=0.30"
```

```python
# integrations/views.py
import asyncio
import httpx
from django.http import JsonResponse


async def aggregated_dashboard_view(request):
    """두 외부 API를 동시에 호출하여 전체 대기 시간을 단축하는 비동기 뷰."""
    async with httpx.AsyncClient(timeout=3.0) as client:
        weather_task = client.get("https://api.example.com/weather")
        notice_task = client.get("https://api.example.com/notices")
        weather_res, notice_res = await asyncio.gather(
            weather_task,
            notice_task,
            return_exceptions=True,
        )

    return JsonResponse(
        {
            "weather_ok": not isinstance(weather_res, Exception) and weather_res.status_code == 200,
            "notice_ok": not isinstance(notice_res, Exception) and notice_res.status_code == 200,
        }
    )
```

### 2) Django 5.1+ 비동기 ORM

Django는 `aget()`, `acreate()`, `aupdate()`, `acount()`, `afirst()`, `aiterator()` 등 비동기 ORM 메서드를 제공합니다.

```python
from articles.models import Article

async def latest_article_titles_view(request):
    titles = [
        article.title
        async for article in Article.objects.filter(status="PUBLISHED")
        .order_by("-created_at")[:10]
        .aiterator()
    ]
    return JsonResponse({"titles": titles})
```

> **주의**:
> - `async def` 뷰 안에서 동기 ORM 호출(`Article.objects.all()`을 직접 평가)이나 `time.sleep()`을 실행하면 `SynchronousOnlyOperation` 예외가 발생하거나 이벤트 루프 전체가 멈춥니다. 동기 라이브러리 함수를 꼭 호출해야 한다면 `asgiref.sync.sync_to_async`로 감싸세요.
> - 비동기 뷰의 이점을 제대로 누리려면 Gunicorn(WSGI)이 아니라 **Uvicorn / Hypercorn 등 ASGI 서버**로 실행해야 합니다.
>   ```bash
>   uvicorn config.asgi:application --host 0.0.0.0 --port 8000 --workers 4
>   ```

---

## 15.4 Celery 아키텍처와 Django 연동

HTTP 요청/응답 생명주기 안에서 기다릴 필요가 없는 작업(이메일 발송, 알림 푸시, PDF/CSV 리포트 생성, 대량 데이터 집계, 이미지 변환)은 **Celery** 워커로 넘겨 즉시 응답합니다.

```mermaid
flowchart LR
    Django["Django 웹 서버 (Producer)"] -->|"태스크 메시지 발행"| Broker["Redis 브로커"]
    Beat["Celery Beat (스케줄러)"] -->|"주기 태스크 발행"| Broker
    Broker -->|"작업 수신"| Worker["Celery Worker"]
    Worker --> DB["PostgreSQL / 외부 API"]
    Worker -.->|"선택: 실행 결과 저장"| Result["Result Backend (Redis/DB)"]
```

### 1) 설치 및 프로젝트 설정

```bash
pip install "celery[redis]>=5.4,<6.0"
```

```python
# config/celery.py
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")

app = Celery("config")
# settings.py에서 CELERY_ 로 시작하는 설정을 자동으로 로드
app.config_from_object("django.conf:settings", namespace="CELERY")
# INSTALLED_APPS 내 모든 앱의 tasks.py를 자동 탐색
app.autodiscover_tasks()
```

```python
# config/__init__.py
from .celery import app as celery_app

__all__ = ("celery_app",)
```

```python
# config/settings.py
CELERY_BROKER_URL = os.getenv("CELERY_BROKER_URL", "redis://127.0.0.1:6379/2")
CELERY_RESULT_BACKEND = os.getenv("CELERY_RESULT_BACKEND", "redis://127.0.0.1:6379/3")
CELERY_ACCEPT_CONTENT = ["json"]
CELERY_TASK_SERIALIZER = "json"
CELERY_RESULT_SERIALIZER = "json"
CELERY_TIMEZONE = "Asia/Seoul"
CELERY_TASK_ACKS_LATE = True              # 워커 비정상 종료 시 작업 유실 방지
CELERY_TASK_REJECT_ON_WORKER_LOST = True
CELERY_BROKER_CONNECTION_RETRY_ON_STARTUP = True
```

> **중요**: `CELERY_TASK_SERIALIZER`는 반드시 `"json"`으로 고정하세요. 레거시 `pickle` 직렬화는 원격 코드 실행 보안 취약점을 유발합니다. 또한 태스크 인자로는 모델 인스턴스 자체 대신 **PK(정수/문자열)**만 넘기고, 워커 내부에서 최신 DB 상태를 다시 조회해야 합니다.

---

## 15.5 실전 태스크 작성과 안정성 설계

```python
# articles/tasks.py
import logging
from celery import shared_task
from django.core.mail import send_mail

from .models import Article
from .services import get_category_stats, invalidate_category_stats

logger = logging.getLogger(__name__)


@shared_task(
    bind=True,
    autoretry_for=(ConnectionError, TimeoutError),
    retry_backoff=True,      # 1s, 2s, 4s... 지수 백오프
    retry_jitter=True,       # 동시 재시도 충돌 방지
    retry_kwargs={"max_retries": 3},
)
def send_article_published_email(self, article_id: int) -> str:
    """게시글 공개 알림 이메일을 비동기로 발송."""
    article = (
        Article.objects.select_related("author")
        .filter(pk=article_id, status=Article.Status.PUBLISHED)
        .first()
    )
    if article is None:
        logger.info("발송 생략: 대상 게시글 없음 (id=%s)", article_id)
        return "skipped"

    send_mail(
        subject=f"[커뮤니티] 게시글이 공개되었습니다: {article.title}",
        message=f"{article.author.username}님, 작성하신 글이 공개되었습니다.",
        from_email="noreply@example.com",
        recipient_list=[article.author.email],
        fail_silently=False,
    )
    return "sent"


@shared_task
def refresh_category_stats_cache() -> int:
    """카테고리 통계 캐시를 백그라운드에서 미리 갱신."""
    invalidate_category_stats()
    stats = get_category_stats()
    return len(stats)
```

뷰나 서비스 레이어에서는 반드시 **`transaction.on_commit()`** 안에서 태스크를 발행해야 합니다.

```python
# articles/services.py
from django.db import transaction
from .models import Article
from .tasks import send_article_published_email


def publish_article(article: Article) -> Article:
    with transaction.atomic():
        article.status = Article.Status.PUBLISHED
        article.save(update_fields=["status", "updated_at"])
        # 커밋 완료 후에만 워커가 실행되도록 보장
        transaction.on_commit(
            lambda: send_article_published_email.delay(article.pk)
        )
    return article
```

> **왜 `on_commit()`이 필수인가요?** `transaction.atomic()` 블록 안에서 바로 `.delay(article.pk)`를 호출하면, DB 트랜잭션이 커밋되기도 전에 초고속 Celery 워커가 먼저 실행되어 `Article.DoesNotExist`로 실패하거나, 롤백된 데이터의 알림을 잘못 발송하게 됩니다.

---

## 15.6 Celery Beat 정기 스케줄링 및 실행

```python
# config/settings.py
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    "refresh-category-stats-every-5-min": {
        "task": "articles.tasks.refresh_category_stats_cache",
        "schedule": 300.0,  # 5분마다
    },
    "daily-cleanup-at-3am": {
        "task": "articles.tasks.cleanup_old_drafts",
        "schedule": crontab(hour=3, minute=0),
    },
}
```

로컬 개발 환경에서는 웹 서버와 별도로 워커와 비트를 실행합니다.

```bash
# 1) Celery Worker 실행 (Windows 환경에서는 --pool=solo 권장)
celery -A config worker --loglevel=info

# 2) Celery Beat 스케줄러 실행 (운영 환경에서는 반드시 1개 인스턴스만!)
celery -A config beat --loglevel=info
```

운영 모니터링이 필요할 때는 **Flower**(`celery -A config flower`)를 붙여 실시간 큐 길이, 성공/실패율, 태스크 처리 시간을 시각화할 수 있습니다.

---

## 15.7 캐싱 vs 비동기 뷰 vs Celery 선택 가이드

| 상황 | 권장 기술 | 이유 |
| --- | --- | --- |
| 자주 조회되지만 거의 변하지 않는 통계/목록 | **Redis 캐싱** | DB 부하 제거, 수 ms 응답 |
| 응답에 반드시 필요하지만 느린 외부 API 2~3개를 동시 호출 | **비동기 뷰 (`async def`)** | `asyncio.gather`로 총 대기 시간 단축, 스레드 절약 |
| 사용자가 결과를 즉시 기다릴 필요 없는 이메일·리포트·이미지 처리 | **Celery 태스크** | 즉시 HTTP 응답 반환, 자동 재시도와 장애 격리 |
| 정해진 시각마다 실행하는 정기 배치 | **Celery Beat** | 중앙 스케줄링, 재시도·모니터링 용이 |

---

## 요약

- **Redis 캐싱**은 Cache-Aside 패턴과 명확한 TTL·무효화 규칙을 결합해 DB 부하를 획기적으로 줄인다. 사용자별 데이터에 `@cache_page`를 잘못 적용하지 않도록 주의한다.
- **비동기 뷰**는 ASGI 환경에서 외부 I/O 병렬화에 강력하며, 동기 ORM 직접 호출을 피하고 Django의 비동기 메서드(`aget`, `aiterator`)를 사용한다.
- **Celery**는 브로커(Redis)와 워커로 무거운 작업을 HTTP 생명주기에서 분리한다. 인자는 PK만 JSON으로 넘기고, **`transaction.on_commit()`**·**`autoretry_for`+지수 백오프**·**멱등성**을 기본 원칙으로 삼는다.

---

## 연습문제

1. `articles/services.py`의 `get_category_stats()`에 `random.randint(0, 60)` 지터를 추가해 캐시 스탬피드 가능성을 줄이고, `Article` 생성/삭제/상태 변경 시 캐시를 무효화하는 흐름을 설계해 보세요.
2. 두 개의 외부 API 중 하나가 2초 이상 지연될 때 타임아웃을 처리하고 정상 응답한 결과만 부분 반환하도록 `aggregated_dashboard_view`를 개선해 보세요.
3. 대량 게시글을 CSV로 생성해 저장하는 `export_articles_csv_task(user_id)` Celery 태스크를 작성하고, 왜 모델 인스턴스 대신 `user_id`를 전달해야 하는지 설명해 보세요.
4. `CELERY_TASK_ACKS_LATE = True`를 켰을 때 태스크에 **멱등성(Idempotency)**이 반드시 필요한 이유를 예를 들어 설명해 보세요.

---

[◀ 이전: 14장. DRF 인증, 권한, 페이지네이션, 문서화](ch14-DRF인증_권한_페이지네이션_문서화.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트 전략: pytest-django ▶](ch16-테스트전략_pytest_django.md)
