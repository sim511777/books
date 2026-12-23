# 9장. 클래스 기반 뷰(CBV)

[◀ 이전: 8장. 폼과 ModelForm, 유효성 검증](ch08-폼과ModelForm_유효성검증.md) | [📖 목차](00-목차.md) | [다음: 10장. Django Admin 커스터마이징 ▶](ch10-DjangoAdmin커스터마이징.md)

함수 기반 뷰(FBV)는 단순하고 직관적이지만, CRUD 화면이 수십 개로 늘어나면 목록 조회, 페이지네이션, 상세 조회, 404 처리, 폼 바인딩, 리다이렉트, 권한 체크 코드가 끝없이 반복됩니다. Django의 **클래스 기반 뷰(CBV, Class-Based Views)**는 HTTP 메서드 분기와 공통 패턴을 객체지향 상속 및 믹스인(Mixin)으로 재사용할 수 있게 설계된 표준 도구입니다.

이 장에서는 `View`의 내부 요청 처리 흐름, 제네릭 뷰 5종(`ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`), 커스텀 믹스인 설계, 그리고 실무에서 FBV와 CBV를 현명하게 선택하는 기준을 살펴봅니다.

---

## 9.1 CBV의 핵심 원리와 요청 흐름

CBV는 클래스이지만 URL 라우터에는 여전히 **호출 가능한 함수(callable)**가 등록되어야 합니다. 이를 연결해 주는 메서드가 `as_view()`입니다.

```python
# boards/urls.py
from django.urls import path
from .views import PostListView

urlpatterns = [
    path("posts/", PostListView.as_view(), name="post_list"),
]
```

요청이 들어왔을 때 `View.as_view()`가 실행되는 내부 순서는 다음과 같습니다.

```mermaid
flowchart TD
    A["HTTP 요청 도착"] --> B["as_view()가 반환한 view() 호출"]
    B --> C["cls(**initkwargs)로 요청마다 새 인스턴스 생성"]
    C --> D["setup(request, *args, **kwargs)"]
    D --> E["dispatch(request, *args, **kwargs)"]
    E --> F{"HTTP 메서드 확인"}
    F -- "GET" --> G["get() 실행"]
    F -- "POST" --> H["post() 실행"]
    F -- "미지원 메서드" --> I["http_method_not_allowed() (405)"]
    G --> J["HttpResponse 반환"]
    H --> J
```

> [!IMPORTANT]
> CBV는 매 요청마다 **새로운 인스턴스**를 생성합니다. 따라서 요청 간 공유되는 클래스 속성(예: `context = {}` 같은 가변 객체)을 직접 수정하면 동시 요청에서 데이터가 섞이는 버그가 발생합니다. 요청별 상태는 항상 메서드 내부나 `self.object` 같은 인스턴스 속성에 저장하세요.

### 가장 기본적인 `View`와 `TemplateView`

```python
# boards/views.py
from django.http import JsonResponse
from django.views import View
from django.views.generic import TemplateView


class HealthCheckView(View):
    def get(self, request, *args, **kwargs):
        return JsonResponse({"status": "ok", "service": "boards"})


class AboutView(TemplateView):
    template_name = "boards/about.html"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["version"] = "2.4.0"
        return context
```

---

## 9.2 제네릭 디스플레이 뷰: ListView와 DetailView

제네릭 뷰를 활용하면 목록, 검색, 필터링, 페이지네이션, 상세 조회를 매우 간결하고 일관되게 구현할 수 있습니다.

```python
# boards/views.py
from django.db.models import Q
from django.views.generic import DetailView, ListView
from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "boards/post_list.html"
    context_object_name = "posts"
    paginate_by = 10

    def get_queryset(self):
        queryset = (
            Post.objects.filter(is_published=True)
            .select_related("author")
            .order_by("-created_at")
        )
        query = self.request.GET.get("q", "").strip()
        if query:
            queryset = queryset.filter(
                Q(title__icontains=query) | Q(content__icontains=query)
            )
        return queryset

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["query"] = self.request.GET.get("q", "").strip()
        return context


class PostDetailView(DetailView):
    model = Post
    template_name = "boards/post_detail.html"
    context_object_name = "post"

    def get_queryset(self):
        return Post.objects.select_related("author").prefetch_related("images")
```

### ListView가 템플릿에 자동으로 전달하는 컨텍스트

| 변수명 | 설명 |
| --- | --- |
| `object_list` | 현재 페이지의 객체 리스트 (`context_object_name` 지정 시 별칭도 추가) |
| `page_obj` | `paginate_by` 설정 시 현재 `Page` 객체 (`has_next`, `previous_page_number` 등) |
| `paginator` | `Paginator` 객체 (`count`, `num_pages` 등) |
| `is_paginated` | 페이지가 2개 이상이면 `True` |

검색 쿼리가 포함된 목록에서 페이지 링크를 누를 때 검색어가 사라지지 않게 하려면 템플릿에서 `q` 파라미터를 함께 유지합니다.

```html
<!-- templates/boards/post_list.html -->
{% if is_paginated %}
<nav aria-label="페이지 이동">
  <ul class="pagination">
    {% if page_obj.has_previous %}
      <li class="page-item">
        <a class="page-link" href="?page={{ page_obj.previous_page_number }}&q={{ query|urlencode }}">이전</a>
      </li>
    {% endif %}
    <li class="page-item active">
      <span class="page-link">{{ page_obj.number }} / {{ page_obj.paginator.num_pages }}</span>
    </li>
    {% if page_obj.has_next %}
      <li class="page-item">
        <a class="page-link" href="?page={{ page_obj.next_page_number }}&q={{ query|urlencode }}">다음</a>
      </li>
    {% endif %}
  </ul>
</nav>
{% endif %}
```

---

## 9.3 제네릭 에디팅 뷰: CreateView, UpdateView, DeleteView

데이터 생성/수정/삭제는 `ModelForm`과 결합된 제네릭 에디팅 뷰로 처리합니다. 이때 인증(`LoginRequiredMixin`)과 작성자 권한 검사(`UserPassesTestMixin`)를 함께 조합하는 것이 표준 패턴입니다.

```python
# boards/views.py
from django.contrib import messages
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.contrib.messages.views import SuccessMessageMixin
from django.urls import reverse, reverse_lazy
from django.views.generic import CreateView, DeleteView, UpdateView
from .forms import PostForm
from .models import Post


class AuthorRequiredMixin(UserPassesTestMixin):
    """작성자 본인 또는 스태프만 수정/삭제할 수 있도록 제한합니다."""

    def test_func(self):
        obj = self.get_object()
        return obj.author == self.request.user or self.request.user.is_staff


class PostCreateView(LoginRequiredMixin, SuccessMessageMixin, CreateView):
    model = Post
    form_class = PostForm
    template_name = "boards/post_form.html"
    success_message = "게시글 '%(title)s'이(가) 작성되었습니다."

    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs["user"] = self.request.user
        return kwargs

    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)

    def get_success_url(self):
        return reverse("boards:post_detail", kwargs={"pk": self.object.pk})


class PostUpdateView(LoginRequiredMixin, AuthorRequiredMixin, SuccessMessageMixin, UpdateView):
    model = Post
    form_class = PostForm
    template_name = "boards/post_form.html"
    success_message = "게시글이 수정되었습니다."

    def get_success_url(self):
        return reverse("boards:post_detail", kwargs={"pk": self.object.pk})


class PostDeleteView(LoginRequiredMixin, AuthorRequiredMixin, DeleteView):
    model = Post
    template_name = "boards/post_confirm_delete.html"
    success_url = reverse_lazy("boards:post_list")

    def form_valid(self, form):
        messages.success(self.request, f"'{self.object.title}' 게시글이 삭제되었습니다.")
        return super().form_valid(form)
```

> [!WARNING]
> **클래스 속성에서는 `reverse()` 대신 `reverse_lazy()`를 사용하세요.** 모듈을 임포트하는 시점에는 URLConf가 아직 완전히 로드되지 않아 `ImproperlyConfigured` 예외가 발생합니다. 반면 `get_success_url()` 메서드 내부는 요청 시점에 실행되므로 일반 `reverse()`를 사용해도 안전합니다.

### MRO(메서드 결정 순서) 주의사항

Python의 다중 상속에서는 왼쪽에 위치한 믹스인이 먼저 실행됩니다.

- 올바른 순서: `class PostUpdateView(LoginRequiredMixin, AuthorRequiredMixin, UpdateView):`
- 잘못된 순서: `class PostUpdateView(UpdateView, LoginRequiredMixin):` → `UpdateView.dispatch()`가 먼저 실행되어 로그인 검사가 무시될 수 있습니다.

> [!TIP]
> `AuthorRequiredMixin`에서 `self.get_object()`를 호출하고 이후 `UpdateView`가 다시 `self.get_object()`를 호출하면 같은 SELECT 쿼리가 두 번 발생할 수 있습니다. `get_object()` 결과를 인스턴스 변수에 캐싱하거나 `dispatch()`에서 한 번만 조회해 재사용하면 쿼리를 절약할 수 있습니다.

---

## 9.4 커스텀 FormView와 복합 워크플로

특정 모델 하나와 1:1로 매칭되지 않는 검색/필터/문의/비밀번호 변경 같은 기능에는 `FormView`가 적합합니다.

```python
# boards/views.py
from django.core.mail import send_mail
from django.urls import reverse_lazy
from django.views.generic import FormView
from .forms import ContactForm


class ContactFormView(FormView):
    template_name = "boards/contact.html"
    form_class = ContactForm
    success_url = reverse_lazy("boards:contact_done")

    def form_valid(self, form):
        send_mail(
            subject=f"[문의:{form.cleaned_data['category']}] {form.cleaned_data['name']}",
            message=form.cleaned_data["message"],
            from_email="noreply@example.com",
            recipient_list=["support@example.com"],
        )
        return super().form_valid(form)
```

### 재사용 가능한 실무 믹스인 예시

여러 뷰에서 반복되는 쿼리스트링 처리나 JSON 응답 패턴은 작은 믹스인으로 분리해 두면 유지보수가 쉬워집니다.

```python
# core/mixins.py
from django.http import JsonResponse


class PageTitleMixin:
    page_title = ""

    def get_page_title(self):
        return self.page_title

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["page_title"] = self.get_page_title()
        return context


class AjaxResponseMixin:
    """HX-Request 또는 Accept: application/json 요청에 JSON을 반환할 때 활용합니다."""

    def render_json(self, data, status=200):
        return JsonResponse(data, status=status)
```

---

## 9.5 CBV vs FBV: 무엇을 선택해야 할까?

| 기준 | 클래스 기반 뷰(CBV) | 함수 기반 뷰(FBV) |
| --- | --- | --- |
| 표준 CRUD 화면 | 매우 유리 (코드량 최소화) | 보일러플레이트 반복 증가 |
| 복잡한 분기 / 다중 폼 처리 | 믹스인 충돌로 복잡해질 수 있음 | 위에서 아래로 흐름이 명확함 |
| 데코레이터 적용 | `method_decorator` 필요 | 직관적 (`@login_required`) |
| 팀 가독성 | MRO와 내부 메서드 숙지 필요 | Python 기초만으로 즉시 이해 |
| 확장성 | 믹스인 조합으로 재사용 용이 | 헬퍼 함수로 조합 |

> [!TIP]
> 실무에서는 **표준 CRUD는 제네릭 CBV**로 빠르게 구현하고, **결제 웹훅·복잡한 대시보드·다단계 승인 처리처럼 흐름이 특수한 뷰는 FBV**로 작성하는 하이브리드 전략이 가장 생산적입니다.

---

## 9.6 자주 하는 실수와 디버깅 팁

1. **Django 4.0+/5.x의 `DeleteView` 변화**: 과거에는 GET 요청만으로도 삭제하는 실수를 막기 위해 `DeleteView`가 `post()`를 호출했지만, 현재는 `FormMixin`을 상속해 `form_valid()`를 통해 삭제를 수행합니다. 삭제 전 부가 작업(예: 로그 기록, 플래시 메시지)은 `delete()`가 아닌 `form_valid()`에서 처리하세요.
2. **믹스인에 `urls.py` 연결 누락**: `as_view()`를 빼먹고 `path("posts/", PostListView)`처럼 작성하면 `TypeError`가 발생합니다.
3. **N+1 쿼리 방치**: `ListView`에 `model = Post`만 선언하고 템플릿에서 `{{ post.author.username }}`을 출력하면 페이지 크기만큼 추가 쿼리가 발생합니다. 반드시 `get_queryset()`에서 `select_related()` / `prefetch_related()`를 지정하세요.
4. **CBV 내부 호출 추적**: 어떤 메서드를 오버라이드해야 할지 헷갈릴 때는 [CCBV(Classy Class-Based Views)](https://ccbv.co.uk/) 사이트에서 각 제네릭 뷰의 상속 계층과 MRO를 확인하면 큰 도움이 됩니다.

---

## 요약

- CBV는 `as_view()` → `setup()` → `dispatch()` 흐름으로 HTTP 메서드를 분배하며, 매 요청마다 새 인스턴스를 생성합니다.
- `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`로 표준 CRUD를 간결하게 구현할 수 있습니다.
- `LoginRequiredMixin`, `UserPassesTestMixin` 등 접근 제어 믹스인은 반드시 상속 목록의 **가장 왼쪽**에 배치하세요.
- 클래스 속성에는 `reverse_lazy()`, 메서드 내부에는 `reverse()`를 사용합니다.
- 단순 CRUD는 CBV, 복잡한 도메인 흐름은 FBV라는 실용적 기준으로 일관성을 유지하세요.

---

## 연습문제

1. **카테고리별 게시글 목록**: URL 패턴 `/posts/category/<slug:category_slug>/`를 받는 `CategoryPostListView(ListView)`를 구현하고, 존재하지 않는 카테고리 슬러그가 들어오면 404를 반환하도록 `get_queryset()`과 `get_context_data()`를 작성하세요.
2. **임시저장(Draft) 보호**: `PostDetailView`에서 `is_published=False`인 게시글은 작성자 본인이나 스태프만 볼 수 있고, 그 외 사용자가 접근하면 404가 반환되도록 수정해 보세요.
3. **단일 쿼리 작성자 믹스인**: `AuthorRequiredMixin`이 `get_object()`를 두 번 호출하지 않도록 개선하고, `django-debug-toolbar` 또는 `assertNumQueries`로 쿼리 수가 감소했는지 확인하세요.
4. **URLConf 정리**: 기존 프로젝트의 FBV 목록/상세/생성/수정/삭제 뷰 1세트를 제네릭 CBV로 리팩터링하고, 검색어 유지가 되는 페이지네이션 템플릿을 연결하세요.

---

[◀ 이전: 8장. 폼과 ModelForm, 유효성 검증](ch08-폼과ModelForm_유효성검증.md) | [📖 목차](00-목차.md) | [다음: 10장. Django Admin 커스터마이징 ▶](ch10-DjangoAdmin커스터마이징.md)
