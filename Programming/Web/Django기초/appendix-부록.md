# 부록. 실무 치트시트, 체크리스트 및 트러블슈팅

[◀ 이전: 18장. 실전 커뮤니티 API 서비스 프로젝트](ch18-실전커뮤니티_API서비스프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 Django 5.1+ 개발 및 운영 과정에서 자주 참조하는 `manage.py` 명령어, QuerySet 핵심 패턴, 프로덕션 설정 체크리스트, 대표 오류 해결 표, 그리고 공식 학습 자료를 한눈에 볼 수 있게 정리한 레퍼런스입니다.

## A. `manage.py` 핵심 명령어 치트시트

| 분류 | 명령어 | 설명 |
| :--- | :--- | :--- |
| 프로젝트/앱 | `django-admin startproject config .` | 현재 디렉터리에 프로젝트 생성 |
| 프로젝트/앱 | `python manage.py startapp posts` | 새 앱 디렉터리 생성 |
| 서버/셸 | `python manage.py runserver 0.0.0.0:8000` | 개발 서버 기동 (외부 바인딩 포함) |
| 서버/셸 | `python manage.py shell` | 프로젝트 설정이 로드된 대화형 Python 셸 |
| 마이그레이션 | `python manage.py makemigrations --check --dry-run` | 누락된 마이그레이션 존재 여부 확인 (CI용) |
| 마이그레이션 | `python manage.py showmigrations` | 앱별 마이그레이션 적용 상태 조회 |
| 마이그레이션 | `python manage.py migrate` | 미적용 마이그레이션 DB 반영 |
| 마이그레이션 | `python manage.py sqlmigrate posts 0001` | 특정 마이그레이션의 실제 SQL 출력 |
| 계정/정적 | `python manage.py createsuperuser` | 관리자 계정 생성 |
| 계정/정적 | `python manage.py collectstatic --noinput` | 정적 파일을 `STATIC_ROOT`로 수집 |
| 점검/테스트 | `python manage.py check --deploy` | 운영 보안 설정 자동 점검 |
| 점검/테스트 | `python manage.py dumpdata posts --indent 2 > posts.json` | 모델 데이터를 JSON 픽스처로 백업 |
| 점검/테스트 | `python manage.py loaddata posts.json` | JSON 픽스처를 DB에 로드 |

## B. QuerySet 핵심 치트시트

### 조회 · 필터 · 정렬

```python
from django.db.models import Count, F, Q, Value
from django.db.models.functions import Coalesce

# 기본 필터링 및 제외
Post.objects.filter(status="published", author__is_active=True).exclude(title="")

# OR / NOT 조건 (Q 객체)
Post.objects.filter(Q(title__icontains="django") | Q(tags__slug="python")).distinct()

# 존재 여부 및 단건 조회
has_any = Post.objects.filter(author=user).exists()
latest = Post.objects.order_by("-created_at").first()
```

### 성능 최적화 (N+1 방지 & 집계)

```python
# 정방향 ForeignKey / OneToOne JOIN
Post.objects.select_related("author", "author__profile")

# 역방향 ForeignKey / ManyToMany 별도 IN 쿼리 프리페치
Post.objects.prefetch_related("tags", "comments__author")

# 다중 조인 시 distinct=True로 중복 카운트 방지
Post.objects.annotate(
    like_count=Count("likes", distinct=True),
    comment_count=Count("comments", distinct=True),
)

# DB 레벨 원자적 필드 갱신 (경쟁 상태 방지)
Post.objects.filter(pk=post_id).update(view_count=F("view_count") + 1)

# 대량 생성/수정 (반복문 save() 대신 사용)
Post.objects.bulk_create(post_instances, batch_size=500)
Post.objects.bulk_update(post_instances, fields=["status"], batch_size=500)

# 필요한 컬럼만 추출
Post.objects.values_list("id", "title")
Post.objects.only("id", "title", "created_at")
```

## C. 프로덕션 배포 설정 체크리스트

배포 전 아래 항목이 모두 충족되었는지 점검합니다.

- [ ] `DEBUG = False` 설정 완료
- [ ] `SECRET_KEY`를 환경 변수 또는 시크릿 매니저에서 주입 (저장소 커밋 금지)
- [ ] `ALLOWED_HOSTS`에 실제 서비스 도메인만 명시 (`"*"` 금지)
- [ ] `CSRF_TRUSTED_ORIGINS`에 HTTPS 스키마 포함 도메인(`https://...`) 등록
- [ ] `SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")` (리버스 프록시 사용 시)
- [ ] `SECURE_SSL_REDIRECT = True`, `SECURE_HSTS_SECONDS` 단계적 상향
- [ ] `SESSION_COOKIE_SECURE = True`, `SESSION_COOKIE_HTTPONLY = True`
- [ ] `CSRF_COOKIE_SECURE = True`, `X_FRAME_OPTIONS = "DENY"`
- [ ] `python manage.py check --deploy` 경고 0건
- [ ] `makemigrations --check --dry-run` 통과 및 단일 릴리스 잡에서 `migrate` 실행
- [ ] `collectstatic --noinput` 및 Nginx `/static/`, `/media/` 경로 확인
- [ ] 로그 `stdout` 출력 및 헬스 체크(`/healthz/`) 등록 완료
- [ ] 의존성 취약점 점검(`pip-audit`) 완료

## D. 자주 만나는 오류와 트러블슈팅

| 증상 / 오류 메시지 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `DisallowedHost at /` | 요청의 `Host` 헤더가 `ALLOWED_HOSTS`에 없음 | 도메인/컨테이너 서비스명을 `ALLOWED_HOSTS`에 추가 (Nginx `proxy_set_header Host $host;` 확인) |
| `CSRF verification failed (403)` | HTTPS 프록시 환경에서 `CSRF_TRUSTED_ORIGINS` 누락 | `CSRF_TRUSTED_ORIGINS = ["https://도메인"]` 및 `SECURE_PROXY_SSL_HEADER` 설정 |
| `FieldError: Cannot resolve keyword` | 존재하지 않는 필드명 또는 `related_name` 오타 | 모델의 필드명과 역참조 `related_name` 확인 |
| `OperationalError: no such table` | 마이그레이션 미적용 또는 테스트 DB 미생성 | `python manage.py migrate` 실행 (`pytest`는 `--create-db`) |
| `ImproperlyConfigured: Set the ... environment variable` | `.env` 미로드 또는 필수 환경 변수 누락 | 컨테이너 `env_file` 및 셸 환경 변수 이름 오타 확인 |
| `Static files return 404` (`DEBUG=False`) | 개발 서버 외 환경에서 `collectstatic` 미실행 또는 Nginx `alias` 불일치 | `collectstatic` 실행 후 Nginx `alias` 경로 끝 슬래시(`/`)와 볼륨 마운트 확인 |
| `RuntimeError: Database access not allowed` | `pytest-django` 테스트에 DB 마커 누락 | 테스트 함수나 모듈에 `@pytest.mark.django_db` 추가 |
| `django.db.utils.IntegrityError: duplicate key` | `UniqueConstraint` 위반 또는 동시성 삽입 경합 | `transaction.atomic()`과 `get_or_create()` 또는 명시적 `409 Conflict` 예외 처리 적용 |
| `SynchronousOnlyOperation` | `async def` 뷰 안에서 동기 ORM 직접 호출 | `await sync_to_async(...)` 또는 `aget`/`acount`/`acreate` 등 비동기 ORM 메서드 사용 |

## E. 권장 학습 및 공식 리소스

- **Django 공식 문서 (5.1+)**: https://docs.djangoproject.com/en/5.1/
- **Django 보안 가이드**: https://docs.djangoproject.com/en/5.1/topics/security/
- **Django REST Framework 공식 문서**: https://www.django-rest-framework.org/
- **drf-spectacular (OpenAPI 3.0)**: https://drf-spectacular.readthedocs.io/
- **pytest-django 문서**: https://pytest-django.readthedocs.io/
- **factory_boy 문서**: https://factoryboy.readthedocs.io/
- **Celery 공식 문서**: https://docs.celeryq.dev/
- **Gunicorn 배포 가이드**: https://docs.gunicorn.org/

---

[◀ 이전: 18장. 실전 커뮤니티 API 서비스 프로젝트](ch18-실전커뮤니티_API서비스프로젝트.md) | [📖 목차](00-목차.md)
