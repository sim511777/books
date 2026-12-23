# 1장. Django 철학과 MVT 아키텍처

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 개발 환경과 첫 프로젝트 ▶](ch02-개발환경과첫프로젝트.md)

---

## 1.1 Django란 무엇인가?

Django는 **"마감이 있는 완벽주의자를 위한 웹 프레임워크(The web framework for perfectionists with deadlines)"**라는 슬로건으로 알려진 Python 대표 풀스택 웹 프레임워크입니다. 2003년 미국 캔자스주 지역 신문사 로런스 저널-월드(Lawrence Journal-World)의 뉴스룸에서 반복적인 웹 개발을 빠르게 처리하기 위해 만들어졌으며, 2005년 오픈소스로 공개되었습니다.

Django가 20년 가까이 사랑받는 이유는 **검증된 아키텍처, 강력한 보안 기본값, 풍부한 내장 기능, 그리고 명확한 관례**에 있습니다.

### 배터리 포함(Batteries Included) 철학

웹 서비스를 실제로 운영하려면 단순히 HTTP 요청을 받아 문자열을 반환하는 기능만으로는 부족합니다. 데이터베이스 연동, 스키마 변경 이력 관리, 사용자 인증·권한, 세션, CSRF 방어, 관리자 페이지, 폼 검증, 국제화(i18n), 이메일 발송 등 수많은 공통 기능이 필요합니다.

Django는 이들을 외부 서드파티 조합에 맡기지 않고 프레임워크 코어에 일관된 API로 기본 포함합니다.

| 영역 | Django 내장 기능 | 비고 |
| --- | --- | --- |
| 데이터 계층 | ORM, QuerySet, Migrations | PostgreSQL, MySQL, SQLite, Oracle 지원 |
| 화면/API | DTL(Django Template Language), 정적 파일 | DRF를 추가하면 강력한 REST API 구축 |
| 보안 | CSRF, XSS 자동 이스케이프, Clickjacking, SQL 인젝션 방어 | 기본적으로 활성화되어 실수를 예방 |
| 운영 도구 | `django.contrib.admin`, `manage.py` CLI | 데이터 모델 정의만으로 백오피스 자동 생성 |
| 인증/권한 | `django.contrib.auth`, Session, Groups/Permissions | 커스텀 유저 모델 확장 지원 |
| 유틸리티 | Forms, Pagination, Caching, Messages, i18n/l10n | 실무 공통 요구사항을 표준 방식으로 해결 |

### Django의 핵심 설계 원칙

Django 공식 문서가 강조하는 설계 원칙 중 실무에서 가장 체감되는 네 가지는 다음과 같습니다.

1. **DRY(Don't Repeat Yourself)**: 같은 개념이나 규칙은 한 곳에만 정의합니다. 예를 들어 모델에 `max_length=100`을 선언하면 DB 컬럼 제약, 폼 유효성 검증, Admin 입력 폼이 모두 이 정의를 재사용합니다.
2. **느슨한 결합(Loose Coupling)**: ORM, 템플릿 엔진, URL 라우터, 미들웨어가 서로 강하게 묶여 있지 않아 필요에 따라 SQLAlchemy를 쓰거나 템플릿 대신 React/Vue/DRF를 결합할 수 있습니다.
3. **명시적임이 암시적임보다 낫다(Explicit is better than implicit)**: Python의 Zen과 동일하게 마법 같은 자동 추론보다 `settings.py`, `urls.py`, `models.py`에 의도를 명확히 드러내는 방식을 선호합니다.
4. **적은 코드와 빠른 개발**: 보일러플레이트를 줄이고, 프로젝트가 커져도 일관된 디렉터리 구조로 유지보수성을 확보합니다.

---

## 1.2 Django vs FastAPI vs Flask 비교

Python 웹 생태계에서는 목적에 따라 Django, FastAPI, Flask를 선택합니다. 어느 하나가 절대적으로 우월한 것이 아니라, 서비스의 성격과 팀 규모에 따라 적합한 도구가 다릅니다.

| 비교 항목 | Django 5.1+ | FastAPI | Flask |
| --- | --- | --- | --- |
| 철학 | 배터리 포함(풀스택) | 타입 힌트 기반 고성능 API | 마이크로 프레임워크 |
| 기본 ORM | 내장 (Django ORM) | 없음 (SQLAlchemy 등 조합) | 없음 (Flask-SQLAlchemy 등 조합) |
| 관리자 페이지 | 기본 내장 (`admin`) | 없음 (직접 구현/서드파티) | 없음 (Flask-Admin 등) |
| 인증/세션/CSRF | 기본 내장 | 직접 구성 (OAuth2 유틸 제공) | 확장 패키지 의존 |
| 비동기(ASGI) | 지원 (`async def` 뷰·ORM 일부) | 네이티브 우선 설계 | 제한적 지원 |
| API 문서화 | DRF + `drf-spectacular` | OpenAPI / Swagger 기본 내장 | 확장 패키지 의존 |
| 적합한 서비스 | 콘텐츠/커뮤니티, SaaS, ERP/어드민, 풀스택 웹, 복잡한 도메인 API | 마이크로서비스, ML 모델 서빙, 초고성능 비동기 JSON API | 소규모 프로토타입, 자유도가 높은 커스텀 아키텍처 |

> [!TIP]
> 데이터베이스 테이블이 10개를 넘어가고, 회원·권한·관리자 화면·결제·알림 같은 비즈니스 기능이 중심이라면 Django의 생산성과 안정성이 압도적으로 유리합니다. 반대로 얇은 프록시 서버나 추론 API만 필요하다면 FastAPI가 더 가벼울 수 있습니다.

---

## 1.3 Django MVT 아키텍처 이해하기

전통적인 웹 프레임워크는 **MVC(Model–View–Controller)** 패턴을 많이 이야기합니다. Django는 이를 약간 다른 용어인 **MVT(Model–View–Template)** 패턴으로 설명합니다. 개념이 완전히 다른 것은 아니며, 프레임워크가 **Controller의 핵심 역할(URL 매칭 및 라우팅)**을 직접 담당한다는 점에서 이름만 다릅니다.

| 전통적 MVC | Django MVT | 핵심 역할 |
| --- | --- | --- |
| Model | **Model** (`models.py`) | 데이터 구조 정의, 비즈니스 규칙, DB 조회·저장 (ORM) |
| Controller | **View** (`views.py`) + **URLconf** (`urls.py`) | HTTP 요청을 받아 모델을 조회/변경하고 응답을 결정 |
| View | **Template** (`*.html`) | 사용자에게 보여줄 HTML/텍스트 표현 계층 |

![Django MVT 아키텍처와 데이터 흐름](images/django-mvt-architecture.svg)

위 다이어그램을 따라 데이터가 흐르는 과정을 단계별로 살펴봅시다.

1. **클라이언트 요청**: 브라우저나 모바일 앱이 `GET /articles/42/` 같은 HTTP 요청을 보냅니다.
2. **URLconf 라우팅 (`urls.py`)**: Django는 `ROOT_URLCONF`에 등록된 URL 패턴을 위에서 아래로 탐색해 일치하는 뷰 함수를 찾습니다. 이때 경로 파라미터(`42`)를 추출해 뷰에 인자로 전달합니다.
3. **View 처리 (`views.py`)**: 뷰는 요청 객체(`HttpRequest`)를 받아 권한 검사, 입력 검증 등 비즈니스 로직을 수행하고, 필요하면 모델에 데이터를 요청합니다.
4. **Model & ORM (`models.py`)**: 모델은 Python 객체 메서드를 SQL 쿼리로 변환해 데이터베이스(PostgreSQL, SQLite 등)에서 레코드를 읽거나 씁니다.
5. **Template 렌더링 (`*.html`)**: 뷰는 조회한 데이터를 딕셔너리(컨텍스트)에 담아 템플릿 엔진에 넘깁니다. 템플릿은 HTML 구조를 조립하고 XSS 방지를 위해 기본 이스케이프를 적용합니다.
6. **HTTP 응답 반환**: 완성된 HTML(또는 JSON, 리다이렉트)이 `HttpResponse` 객체에 담겨 클라이언트로 반환됩니다.

> [!NOTE]
> **REST API를 만들 때는?** Django REST Framework(DRF)를 사용하면 5번 단계에서 `Template` 대신 **Serializer**가 모델 인스턴스를 JSON으로 직렬화해 `Response`로 반환합니다. 나머지 MVT의 뼈대(URLconf → View → Model)는 그대로 유지됩니다.

### 코드로 미리 보는 MVT 세 조각

아직 프로젝트를 만들지 않았지만, 각 계층이 실제로 어떤 모양인지 가볍게 감을 잡아 봅시다.

```python
# articles/models.py (Model 계층)
from django.db import models


class Article(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    published_at = models.DateTimeField(auto_now_add=True)

    def __str__(self) -> str:
        return self.title
```

```python
# articles/views.py (View 계층)
from django.http import HttpRequest, HttpResponse
from django.shortcuts import get_object_or_404, render

from .models import Article


def article_detail(request: HttpRequest, article_id: int) -> HttpResponse:
    article = get_object_or_404(Article, pk=article_id)
    return render(request, "articles/detail.html", {"article": article})
```

```html
<!-- articles/templates/articles/detail.html (Template 계층) -->
<article>
  <h1>{{ article.title }}</h1>
  <time>{{ article.published_at|date:"Y-m-d H:i" }}</time>
  <p>{{ article.content|linebreaksbr }}</p>
</article>
```

단 20여 줄의 코드로 데이터베이스 테이블, SQL 조회, 404 예외 처리, XSS에 안전한 HTML 렌더링까지 깔끔하게 분리되었습니다.

---

## 1.4 HTTP 요청·응답 생명주기(Request–Response Lifecycle)

MVT가 *코드 구조의 역할 분리*라면, 요청·응답 생명주기는 *런타임에서 실제로 실행되는 파이프라인*입니다. 실무에서 디버깅, 보안 이슈 분석, 미들웨어 작성, 성능 측정을 하려면 이 흐름을 정확히 알아야 합니다.

![Django HTTP 요청·응답 생명주기](images/django-request-lifecycle.svg)

각 단계에서 일어나는 일을 살펴보겠습니다.

### 1) WSGI / ASGI 서버 계층

Django 자체는 웹 서버가 아니라 Python 애플리케이션입니다. 개발 중에는 `runserver`가 가벼운 HTTP 서버 역할을 대신하지만, 프로덕션에서는 다음 게이트웨이 인터페이스를 통해 요청을 전달받습니다.

- **WSGI (Web Server Gateway Interface)**: 전통적인 동기(Synchronous) 요청 처리 표준. 주로 `Gunicorn`이나 `uWSGI`를 사용합니다.
- **ASGI (Asynchronous Server Gateway Interface)**: 비동기(Async), WebSocket, 서버 전송 이벤트(SSE)까지 지원하는 표준. 주로 `Uvicorn` 또는 `Gunicorn + UvicornWorker`를 사용합니다.

서버는 원시 HTTP 요청을 파싱해 Django의 `HttpRequest` 객체로 변환합니다.

### 2) 미들웨어 스택(요청 방향: 위 → 아래)

`settings.py`의 `MIDDLEWARE` 리스트에 선언된 순서대로 각 미들웨어가 요청을 가로챕니다.

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

미들웨어의 순서가 매우 중요합니다. 예를 들어 `AuthenticationMiddleware`는 `request.session`을 읽어 `request.user`를 채우므로 반드시 `SessionMiddleware`보다 **아래**에 위치해야 합니다.

또한 미들웨어는 뷰에 도달하기 전에 **조기 응답(Short-circuit)**을 반환할 수 있습니다. 대표적으로:
- `CsrfViewMiddleware`: 유효한 CSRF 토큰이 없는 `POST` 요청에 즉시 `403 Forbidden` 반환
- `SecurityMiddleware`: HTTP 요청을 HTTPS로 즉시 `301` 리다이렉트
- 캐시 미들웨어: 이미 캐시된 페이지가 있으면 뷰/DB를 실행하지 않고 즉시 응답 반환

### 3) URL Resolver

요청이 모든 요청 미들웨어를 통과하면, Django는 `ROOT_URLCONF`(보통 `config/urls.py`)를 기준으로 경로 매칭을 수행합니다. 일치하는 패턴이 없으면 `404 Not Found` 예외(`Http404`)가 발생합니다.

### 4) View 실행 및 예외 처리

매칭된 뷰(함수 기반 뷰 또는 클래스 기반 뷰)가 호출됩니다. 뷰 실행 중 `Http404`나 `PermissionDenied`, 예기치 않은 `500` 예외가 발생하면 Django의 예외 처리 핸들러가 동작해 적절한 오류 응답(`handler404`, `handler403`, `handler500`)을 생성합니다.

### 5) 미들웨어 스택(응답 방향: 아래 → 위 역순)

뷰가 반환한 `HttpResponse`는 요청 때와 **정반대 순서**로 미들웨어를 거치며 후처리됩니다.

- 세션 데이터가 수정되었다면 `SessionMiddleware`가 DB/캐시에 저장하고 `Set-Cookie` 헤더를 추가합니다.
- `XFrameOptionsMiddleware`가 `X-Frame-Options: DENY` 헤더를 붙여 클릭재킹을 방어합니다.
- `SecurityMiddleware`가 HSTS 헤더 등을 추가합니다.

이처럼 대칭적인 "양파 껍질(Onion)" 구조 덕분에 응답 시간 측정 로깅, CORS 헤더 삽입, 압축(GZip) 같은 횡단 관심사(Cross-cutting Concern)를 뷰 코드에서 깔끔하게 분리할 수 있습니다.

---

## 1.5 프로젝트(Project)와 앱(App)의 개념

Django 입문자가 가장 먼저 헷갈리는 개념이 **프로젝트(Project)**와 **앱(App)**의 차이입니다.

- **프로젝트(Project)**: 하나의 웹 서비스 전체를 감싸는 최상위 설정 및 진입점입니다. 보통 `config/` 디렉터리에 `settings.py`, `urls.py`, `wsgi.py`, `asgi.py`가 들어갑니다.
- **앱(App)**: 특정 도메인 기능을 담당하는 모듈입니다. 예를 들어 쇼핑몰이라면 `accounts`(회원), `products`(상품), `orders`(주문), `payments`(결제)처럼 기능 단위로 앱을 나눕니다.

| 구분 | 프로젝트 (`config/`) | 앱 (`accounts/`, `articles/` 등) |
| --- | --- | --- |
| 개수 | 저장소당 보통 1개 | 여러 개 (도메인별 분리) |
| 역할 | 전역 설정, DB 연결, 최상위 URL 라우팅 | 모델, 뷰, 폼, Admin, 테스트 등 실제 기능 |
| 재사용성 | 서비스 종속적 | 다른 프로젝트로 이식 가능하도록 응집도 있게 설계 |

> [!WARNING]
> **앱을 너무 잘게 쪼개지 마세요.** "테이블 하나당 앱 하나"처럼 지나치게 세분화하면 순환 참조(Circular Import)가 잦아지고 디렉터리 탐색만 피곤해집니다. **"함께 변경되는 도메인 개념을 하나의 앱으로 묶는다"**는 원칙을 지키세요.

---

## 1.6 자주 하는 실수와 모범 사례

- **피해야 할 실수 1: 뷰에 모든 비즈니스 로직을 몰아넣기**
  뷰는 HTTP 요청 해석과 응답 조립에만 집중해야 합니다. 복잡한 계산·외부 API 호출·상태 전이 로직은 `services.py`나 모델 메서드로 분리하세요.
- **피해야 할 실수 2: 미들웨어 순서 임의 변경**
  `SessionMiddleware` → `AuthenticationMiddleware` 의존성을 깨뜨리면 `AttributeError: 'WSGIRequest' object has no attribute 'user'` 오류가 발생합니다.
- **피해야 할 실수 3: Django 5.x에서 동기/비동기 혼동**
  ORM 쿼리의 상당수는 여전히 동기 블로킹 동작을 합니다. 비동기 뷰(`async def`)를 쓸 때는 15장에서 배울 `aget()`, `acreate()` 또는 `sync_to_async`를 올바르게 사용해야 합니다.
- **모범 사례**: 프로젝트 시작 시점부터 `config/` 이름의 설정 패키지를 사용하고, 앱은 `apps/` 디렉터리 또는 루트에 일관된 규칙으로 배치하세요.

---

## 요약

- Django는 **배터리 포함(Batteries Included)** 철학을 바탕으로 ORM, Admin, 인증, 보안, 폼 등을 기본 제공하는 Python 풀스택 프레임워크입니다.
- **MVT(Model–View–Template)**는 전통적 MVC와 대응하며, 프레임워크의 URLconf가 라우팅 역할을 맡고 View가 로직과 응답을 조율합니다.
- HTTP 요청은 **WSGI/ASGI → 미들웨어(정방향) → URL Resolver → View → 미들웨어(역방향) → 클라이언트** 순서의 생명주기를 거칩니다.
- **프로젝트**는 전역 설정과 진입점이며, **앱**은 도메인 단위로 응집도 있게 나눈 기능 모듈입니다.

---

## 연습문제

1. 전통적인 MVC 패턴과 Django의 MVT 패턴을 비교하여, MVC의 **Controller**와 **View**가 Django의 어떤 파일/계층에 각각 대응되는지 자신의 말로 설명해 보세요.
2. `settings.py`의 `MIDDLEWARE`에서 `AuthenticationMiddleware`를 `SessionMiddleware`보다 위에 배치하면 어떤 문제가 발생하는지, 요청·응답 생명주기 관점에서 추론해 보세요.
3. 여러분이 만들고 싶은 웹 서비스(예: 동네 모임 플랫폼, 독서 기록 서비스, 사내 자산 관리 시스템)를 하나 정하고, 이를 어떤 **앱(App)** 단위로 나누면 좋을지 3~5개의 앱 이름과 각 앱의 책임을 표로 설계해 보세요.
4. Django, FastAPI, Flask 중 다음 상황에 가장 적합한 프레임워크를 고르고 이유를 적어 보세요.
   - (a) 사내 주문/재고/정산 관리 시스템과 관리자 페이지가 동시에 필요한 경우
   - (b) 이미 학습된 PyTorch 모델을 GPU 서버에서 비동기 JSON API로 서빙하는 경우

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 개발 환경과 첫 프로젝트 ▶](ch02-개발환경과첫프로젝트.md)
