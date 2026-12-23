# 3장. URL 라우팅과 뷰 기초

[◀ 이전: 2장. 개발 환경과 첫 프로젝트](ch02-개발환경과첫프로젝트.md) | [📖 목차](00-목차.md) | [다음: 4장. 템플릿 시스템과 정적 파일 ▶](ch04-템플릿시스템과정적파일.md)

---

## 3.1 URLconf 동작 원리와 경로 매칭

Django의 **URLconf(URL Configuration)**는 클라이언트가 요청한 URL 경로와 이를 처리할 뷰(View)를 연결하는 매핑 테이블입니다. `config/settings.py`의 `ROOT_URLCONF = "config.urls"` 설정이 탐색의 출발점이 됩니다.

URL 요청이 들어오면 Django는 다음 규칙에 따라 `urlpatterns` 리스트를 탐색합니다.

1. 쿼리 스트링(`?page=2&q=django`)과 도메인(`https://example.com`)을 **제외한 경로 부분만** 비교합니다.
2. `urlpatterns`의 **위에서 아래 순서대로** 검사하며, **가장 먼저 일치하는 패턴** 하나만 실행하고 멈춥니다.
3. 매칭된 경로에서 추출한 변수(경로 파라미터)를 키워드 인자로 뷰 함수에 전달합니다.
4. 끝까지 일치하는 패턴이 없으면 `404 Not Found` 예외(`Resolver404`)를 발생시킵니다.

### 경로 변환기(Path Converters)

Django는 `path()` 함수에서 꺾쇠괄호(`<타입:변수명>`) 문법으로 동적 URL 세그먼트를 안전하게 추출합니다.

| 변환기 | 매칭 대상 | Python 전달 타입 | 예시 URL |
| --- | --- | --- | --- |
| `<str:name>` (기본값) | `/`를 제외한 비어 있지 않은 문자열 | `str` | `/users/kim/` |
| `<int:pk>` | 0 또는 양의 정수 | `int` | `/posts/42/` |
| `<slug:slug>` | 영문자, 숫자, 하이픈(`-`), 밑줄(`_`) | `str` | `/posts/django-5-guide/` |
| `<uuid:id>` | 표준 UUID 문자열 | `uuid.UUID` | `/orders/550e8400-e29b-.../` |
| `<path:subpath>` | `/`를 포함한 비어 있지 않은 문자열 | `str` | `/files/2026/12/report.pdf` |

```python
# articles/urls.py
from django.urls import path
from . import views

app_name = "articles"

urlpatterns = [
    path("", views.article_list, name="list"),
    path("<int:article_id>/", views.article_detail, name="detail"),
    path("archive/<int:year>/<int:month>/", views.article_archive, name="archive"),
    path("tag/<slug:tag_slug>/", views.articles_by_tag, name="by_tag"),
]
```

> [!WARNING]
> **패턴 순서에 주의하세요!** 만약 `path("<str:slug>/", ...)`를 `path("create/", ...)`보다 위에 두면, `/articles/create/` 요청이 `create/` 뷰가 아니라 `slug="create"`로 상세 뷰에 매칭되어 버립니다. **정적인 고정 경로를 항상 동적 패턴보다 위에 배치하세요.**

---

## 3.2 `include()`와 URL 네임스페이스

모든 앱의 URL을 `config/urls.py` 하나에 나열하면 금방 수백 줄로 비대해집니다. 실무에서는 **각 앱마다 `urls.py`를 두고**, 최상위 `config/urls.py`에서 `include()`로 위임합니다.

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("pages.urls")),
    path("articles/", include("articles.urls")),
]
```

이렇게 연결하면 `articles/urls.py`의 `""`는 `/articles/`로, `"<int:article_id>/"`는 `/articles/42/`로 자동 조합됩니다.

### URL 이름(`name`)과 네임스페이스(`app_name`)

URL 경로는 서비스 운영 중에 `/articles/`에서 `/posts/`로 바뀔 수 있습니다. 코드나 템플릿에 `/articles/42/`처럼 하드코딩하면 경로가 바뀔 때마다 모든 파일을 찾아 고쳐야 합니다.

`app_name = "articles"`와 `name="detail"`을 지정해 두면 **역해석(Reverse URL Resolution)**으로 URL을 동적으로 생성할 수 있습니다.

- **Python 코드(뷰, 모델, 테스트)에서:**
  ```python
  from django.urls import reverse

  url = reverse("articles:detail", kwargs={"article_id": 42})
  # 결과: "/articles/42/"
  ```
- **뷰에서 리다이렉트할 때:**
  ```python
  from django.shortcuts import redirect

  return redirect("articles:detail", article_id=42)
  ```
- **템플릿(HTML)에서:**
  ```html
  <a href="{% url 'articles:detail' article_id=article.id %}">상세 보기</a>
  ```

`app_name` 네임스페이스를 지정해 두면 `articles:detail`과 `products:detail`처럼 여러 앱이 똑같은 `detail` 이름을 써도 충돌하지 않습니다.

### 후행 슬래시(Trailing Slash) 관례

Django는 기본적으로 `CommonMiddleware`와 `APPEND_SLASH = True` 설정 덕분에 `/articles`로 요청이 와도 `/articles/`(슬래시 포함)로 `301` 리다이렉트합니다. 단, `POST` 요청에서 슬래시가 빠지면 리다이렉트 과정에서 본문이 유실되거나 에러가 날 수 있으므로 HTML 폼의 `action`이나 API 클라이언트 호출 시 URL 규칙을 일관되게 지켜야 합니다.

---

## 3.3 함수 기반 뷰(FBV)와 `HttpRequest` 객체

Django의 **함수 기반 뷰(Function-Based View, FBV)**는 아주 단순한 계약(Contract)을 따릅니다.

> **첫 번째 인자로 `HttpRequest`를 받고, 반드시 `HttpResponse` (또는 그 하위 클래스)를 반환하는 Python 함수**

### `HttpRequest` 주요 속성

| 속성/메서드 | 설명 | 예시 |
| --- | --- | --- |
| `request.method` | HTTP 메서드 (대문자 문자열) | `"GET"`, `"POST"`, `"DELETE"` |
| `request.GET` | URL 쿼리 파라미터 (`QueryDict`) | `request.GET.get("page", "1")` |
| `request.POST` | 폼 전송 데이터 (`QueryDict`) | `request.POST.get("title", "")` |
| `request.body` | 원시 요청 본문 (`bytes`) | JSON 파싱 시 `json.loads(request.body)` |
| `request.FILES` | 업로드된 파일 (`MultiValueDict`) | `request.FILES.get("avatar")` |
| `request.headers` | 대소문자를 구분하지 않는 HTTP 헤더 | `request.headers.get("User-Agent")` |
| `request.user` | 인증된 사용자 객체 (`AnonymousUser` 가능) | `request.user.is_authenticated` |
| `request.path` | 쿼리 스트링을 제외한 요청 경로 | `"/articles/42/"` |
| `request.GET.getlist("tag")` | 동일 키의 다중 값 리스트 반환 | `["python", "django"]` |

### 실전 예제: 검색 및 필터 쿼리 파라미터 처리

```python
# articles/views.py
from django.http import HttpRequest, HttpResponse, JsonResponse
from django.views.decorators.http import require_GET, require_http_methods

# 간단한 인메모리 샘플 데이터 (5장에서 DB 모델로 교체 예정)
SAMPLE_ARTICLES = [
    {"id": 1, "title": "Django 5.1 시작하기", "category": "django"},
    {"id": 2, "title": "Python 타입 힌트 실무", "category": "python"},
    {"id": 3, "title": "QuerySet N+1 문제 해결", "category": "django"},
]


@require_GET
def article_list(request: HttpRequest) -> HttpResponse:
    category = request.GET.get("category", "").strip().lower()
    keyword = request.GET.get("q", "").strip().lower()

    results = SAMPLE_ARTICLES
    if category:
        results = [a for a in results if a["category"] == category]
    if keyword:
        results = [a for a in results if keyword in a["title"].lower()]

    return JsonResponse({"count": len(results), "results": results}, json_dumps_params={"ensure_ascii": False})


@require_http_methods(["GET", "HEAD"])
def article_detail(request: HttpRequest, article_id: int) -> HttpResponse:
    for article in SAMPLE_ARTICLES:
        if article["id"] == article_id:
            return JsonResponse(article, json_dumps_params={"ensure_ascii": False})
    return JsonResponse({"error": "게시글을 찾을 수 없습니다."}, status=404, json_dumps_params={"ensure_ascii": False})
```

`curl`로 테스트해 보면 다음과 같은 응답을 확인할 수 있습니다.

```bash
curl "http://127.0.0.1:8000/articles/?category=django&q=5.1"
```

```json
{"count": 1, "results": [{"id": 1, "title": "Django 5.1 시작하기", "category": "django"}]}
```

```bash
curl -i -X POST "http://127.0.0.1:8000/articles/"
```

```text
HTTP/1.1 405 Method Not Allowed
Allow: GET
```

`@require_GET` 데코레이터 덕분에 허용되지 않은 HTTP 메서드(`POST`, `DELETE` 등)가 들어오면 자동으로 `405 Method Not Allowed`와 `Allow: GET` 헤더를 반환합니다.

---

## 3.4 다양한 `HttpResponse`와 단축 함수(Shortcuts)

뷰가 반환할 수 있는 응답 클래스는 매우 다양합니다.

| 응답 클래스 / 단축 함수 | 상태 코드 / Content-Type | 주 용도 |
| --- | --- | --- |
| `HttpResponse(content)` | `200`, `text/html` | 일반 HTML 또는 텍스트 응답 |
| `JsonResponse(data)` | `200`, `application/json` | 간단한 JSON 응답 (대규모 API는 DRF 권장) |
| `HttpResponseRedirect(url)` / `redirect()` | `302` (또는 `permanent=True` 시 `301`) | 다른 URL로 이동 (POST 후 PRG 패턴) |
| `HttpResponseNotFound` / `Http404` | `404` | 리소스를 찾을 수 없을 때 |
| `render(request, template, context)` | `200`, `text/html` | 템플릿과 컨텍스트를 렌더링해 반환 |
| `get_object_or_404(Model, ...)` | 없으면 `Http404` 예외 | DB 단일 객체 조회 보일러플레이트 축소 |

### PRG(Post–Redirect–Get) 패턴

`POST` 요청으로 데이터를 생성하거나 수정한 뒤 곧바로 HTML을 렌더링해 반환하면, 사용자가 브라우저에서 **새로고침(F5)**을 눌렀을 때 똑같은 `POST` 요청이 중복 전송됩니다. 이를 막기 위해 `POST` 처리 후에는 항상 `redirect()`를 반환해 `GET` 페이지로 이동시킵니다.

```python
from django.http import HttpRequest, HttpResponse
from django.shortcuts import redirect, render
from django.views.decorators.http import require_http_methods


@require_http_methods(["GET", "POST"])
def contact_view(request: HttpRequest) -> HttpResponse:
    if request.method == "POST":
        email = request.POST.get("email", "").strip()
        message = request.POST.get("message", "").strip()
        if not email or not message:
            return render(
                request,
                "pages/contact.html",
                {"error": "이메일과 내용을 모두 입력해 주세요."},
                status=400,
            )
        # TODO: DB 저장 또는 이메일 발송 로직
        return redirect("pages:contact_done")  # PRG: 302 Redirect

    return render(request, "pages/contact.html")
```

### JSON 응답 시 `safe=False` 주의사항

`JsonResponse`는 보안상 기본적으로 **최상위 타입이 `dict`**인 데이터만 허용합니다. 리스트를 직접 반환하려면 `safe=False`를 명시해야 하지만, 실무에서는 페이지네이션이나 메타데이터 확장을 고려해 `{"items": [...]}`처럼 **객체(`dict`)로 감싸 반환**하는 것이 훨씬 안전하고 확장성이 좋습니다.

---

## 3.5 커스텀 에러 핸들러 (`handler404`, `handler500`)

`settings.py`에서 `DEBUG = False`로 설정된 운영 환경에서는 Django가 기본 영문 오류 화면 대신 커스텀 에러 뷰를 호출하도록 지정할 수 있습니다. 최상위 `config/urls.py`에 아래 변수를 정의합니다.

```python
# config/urls.py
handler404 = "pages.views.custom_404"
handler500 = "pages.views.custom_500"
```

```python
# pages/views.py
from django.http import HttpRequest, HttpResponse
from django.shortcuts import render


def custom_404(request: HttpRequest, exception: Exception) -> HttpResponse:
    return render(request, "errors/404.html", status=404)


def custom_500(request: HttpRequest) -> HttpResponse:
    return render(request, "errors/500.html", status=500)
```

> [!NOTE]
> `custom_404`는 `(request, exception)` 두 개의 인자를 받지만, `custom_500`은 `(request)` 하나의 인자만 받습니다. 또한 `DEBUG = True`일 때는 개발자용 노란색 디버그 페이지가 우선 표시됩니다.

---

## 3.6 자주 하는 실수와 모범 사례

- **URL 하드코딩 금지**: 뷰나 템플릿에서 `"/articles/1/"` 대신 `reverse("articles:detail", args=[1])` 또는 `{% url 'articles:detail' 1 %}`을 사용하세요.
- **정적 경로를 동적 경로보다 위에 배치**: `<str:slug>/`가 `new/`보다 위에 있으면 `new/` 뷰는 영원히 호출되지 않습니다.
- **HTTP 메서드 제한 습관화**: 데이터 변경 뷰에는 `@require_POST` 또는 `@require_http_methods(["GET", "POST"])`를 붙여 의도하지 않은 메서드 접근을 차단하세요.
- **`POST` 후에는 반드시 `redirect()`**: 중복 제출을 막는 PRG 패턴은 웹 개발의 기본기입니다.
- **타입 힌트 적극 활용**: `request: HttpRequest`와 반환 타입 `-> HttpResponse`를 붙여 두면 IDE 자동완성과 `mypy`/`pyright` 정적 분석 효과가 크게 높아집니다.

---

## 요약

- Django의 **URLconf**는 `urlpatterns`를 위에서 아래로 탐색하여 첫 번째로 일치하는 패턴의 뷰에 요청과 경로 파라미터를 전달합니다.
- 앱별 `urls.py`를 만들고 `config/urls.py`에서 `include()`로 연결하며, `app_name`과 `name`으로 **역해석(`reverse()`, `{% url %}`)**을 사용합니다.
- 함수 기반 뷰(FBV)는 `HttpRequest`를 받아 `HttpResponse`(또는 `JsonResponse`, `HttpResponseRedirect`)를 반환합니다.
- 허용 메서드 제한(`@require_GET`, `@require_POST`)과 **PRG(Post–Redirect–Get)** 패턴으로 안전하고 깔끔한 요청 처리를 구현합니다.

---

## 연습문제

1. `pages` 앱에 `urls.py`를 만들고 `config/urls.py`에서 `include("pages.urls")`로 연결하세요. `app_name = "pages"`를 지정한 뒤 홈(`""`), 소개(`"about/"`), 인사(`"hello/<str:name>/"`) 세 개의 라우트를 구현해 보세요.
2. `hello/<str:name>/` 뷰에 쿼리 파라미터 `?lang=en` 또는 `?lang=ko`를 받아 언어별로 다른 인사말을 반환하는 기능을 추가해 보세요.
3. `articles/urls.py`에서 `path("<str:slug>/", ...)`와 `path("popular/", ...)`의 순서를 바꿔 가며 `/articles/popular/` 요청이 어떤 뷰로 라우팅되는지 직접 실험하고 원인을 기록해 보세요.
4. `health/` 엔드포인트를 만들어 `{"status": "ok"}` JSON을 반환하고, `POST` 요청이 오면 `405 Method Not Allowed`가 반환되도록 `@require_GET`을 적용해 `curl`로 검증해 보세요.

---

[◀ 이전: 2장. 개발 환경과 첫 프로젝트](ch02-개발환경과첫프로젝트.md) | [📖 목차](00-목차.md) | [다음: 4장. 템플릿 시스템과 정적 파일 ▶](ch04-템플릿시스템과정적파일.md)
