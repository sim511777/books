# 8장. 폼과 ModelForm, 유효성 검증

[◀ 이전: 7장. 마이그레이션과 데이터베이스 실무](ch07-마이그레이션과데이터베이스실무.md) | [📖 목차](00-목차.md) | [다음: 9장. 클래스 기반 뷰(CBV) ▶](ch09-클래스기반뷰_CBV.md)

웹 애플리케이션에서 사용자 입력을 처리하는 일은 생각보다 훨씬 까다롭습니다. HTML 폼을 직접 작성하면 입력값 바인딩, 타입 변환, 오류 메시지 유지, XSS 방어, CSRF 토큰 검증, 파일 업로드 처리까지 매번 반복해야 합니다. Django의 폼(Form) 시스템은 이 모든 과정을 하나의 선언적 파이프라인으로 추상화해 줍니다.

이 장에서는 Django 5.1+ 환경에서 일반 `Form`과 `ModelForm`의 내부 동작을 이해하고, 유효성 검증 파이프라인(`to_python` → `validate` → `run_validators` → `clean_<field>` → `clean`), 폼셋(Formset), 파일 업로드 처리, 그리고 실무에서 자주 마주치는 보안 및 UX 패턴을 다룹니다.

---

## 8.1 Django Form의 역할과 생명주기

Django `Form` 객체는 단순히 HTML `<form>` 태그를 생성하는 도구가 아니라 다음 세 가지 책임을 동시에 수행합니다.

1. **렌더링(Rendering)**: Python 필드 정의를 바탕으로 HTML 입력 요소와 레이블, 도움말, 에러 메시지를 생성합니다.
2. **변환 및 검증(Cleaning & Validation)**: HTTP 요청의 문자열 데이터를 Python 타입(`int`, `date`, `Decimal` 등)으로 변환하고, 비즈니스 규칙에 맞는지 검증합니다.
3. **바인딩(Binding)**: 사용자가 제출한 잘못된 입력값을 보존한 채 다시 폼에 채워 넣어 사용자 경험(UX)을 유지합니다.

### 바운드 폼과 언바운드 폼

`Form` 인스턴스는 데이터가 연결되었는지에 따라 **언바운드(unbound)** 상태와 **바운드(bound)** 상태로 나뉩니다.

- **언바운드 폼**: `ContactForm()`처럼 데이터 없이 생성된 폼입니다. `is_bound`는 `False`이며 `is_valid()`는 항상 `False`를 반환합니다. 주로 `GET` 요청에서 빈 폼을 보여줄 때 사용합니다.
- **바운드 폼**: `ContactForm(request.POST)`처럼 딕셔너리 데이터를 전달해 생성된 폼입니다. `is_bound`는 `True`이며, `is_valid()`를 호출하면 유효성 검증을 수행하고 결과를 `cleaned_data` 또는 `errors`에 저장합니다.

```mermaid
flowchart LR
    A["HTTP GET"] --> B["Unbound Form"]
    B --> C["HTML 렌더링"]
    D["HTTP POST"] --> E["Bound Form (request.POST, request.FILES)"]
    E --> F{"form.is_valid()"}
    F -- "True" --> G["cleaned_data 사용 / DB 저장"]
    G --> H["PRG 리다이렉트 (302)"]
    F -- "False" --> I["form.errors 포함 HTML 재렌더링"]
```

> [!TIP]
> POST 요청 처리 후 성공하면 반드시 `redirect()`로 GET 요청을 유도하는 **PRG(Post/Redirect/Get)** 패턴을 적용하세요. 사용자가 브라우저를 새로고침했을 때 동일한 폼이 중복 제출되는 사고를 방지할 수 있습니다.

---

## 8.2 기본 Form 클래스와 필드/위젯 설계

먼저 모델과 직접 연결되지 않는 검색, 문의하기, 비밀번호 재설정 같은 기능에 적합한 `forms.Form`을 작성해 보겠습니다.

```python
# boards/forms.py
from django import forms
from django.core.exceptions import ValidationError


class ContactForm(forms.Form):
    class Category(forms.TextChoices):
        GENERAL = "general", "일반 문의"
        BUG = "bug", "버그 제보"
        PARTNERSHIP = "partnership", "제휴 제안"

    name = forms.CharField(
        label="이름",
        max_length=50,
        widget=forms.TextInput(attrs={"placeholder": "홍길동", "autocomplete": "name"}),
    )
    email = forms.EmailField(
        label="이메일",
        help_text="답변을 받을 이메일 주소를 입력하세요.",
        widget=forms.EmailInput(attrs={"placeholder": "hong@example.com"}),
    )
    category = forms.ChoiceField(
        label="문의 유형",
        choices=Category.choices,
        initial=Category.GENERAL,
    )
    message = forms.CharField(
        label="문의 내용",
        min_length=10,
        widget=forms.Textarea(attrs={"rows": 5, "placeholder": "자세한 내용을 입력해 주세요."}),
    )
    agree_privacy = forms.BooleanField(
        label="개인정보 수집 및 이용에 동의합니다.",
        error_messages={"required": "문의 접수를 위해 개인정보 동의가 필요합니다."},
    )
```

> [!NOTE]
> `forms.TextChoices`를 사용하면 `forms.IntegerChoices`와 함께 `models`에서 정의한 선택지(enums)를 그대로 재사용하거나 일관된 방식으로 관리할 수 있습니다. Django 5.1에서는 `choice`가 딕셔너리나 콜러블을 직접 지원하는 등 더 유연해졌습니다.

### 자주 사용하는 필드와 위젯 매핑

| Django Form 필드 | 기본 위젯 | Python 변환 타입 (`cleaned_data`) |
| --- | --- | --- |
| `CharField` | `TextInput` | `str` |
| `IntegerField` | `NumberInput` | `int` |
| `DecimalField` | `NumberInput` | `Decimal` |
| `EmailField` | `EmailInput` | `str` |
| `BooleanField` | `CheckboxInput` | `bool` |
| `DateField` | `DateInput` | `datetime.date` |
| `DateTimeField` | `DateTimeInput` | `datetime.datetime` |
| `ChoiceField` | `Select` | `str` |
| `MultipleChoiceField` | `SelectMultiple` | `list[str]` |
| `FileField` / `ImageField` | `ClearableFileInput` | `UploadedFile` |

### 뷰에서 Form 처리하기

```python
# boards/views.py
from django.contrib import messages
from django.shortcuts import redirect, render
from .forms import ContactForm


def contact_view(request):
    if request.method == "POST":
        form = ContactForm(request.POST)
        if form.is_valid():
            # 검증이 통과한 정제된 데이터
            name = form.cleaned_data["name"]
            email = form.cleaned_data["email"]
            message = form.cleaned_data["message"]
            # 실무에서는 이메일 발송 또는 DB 저장 로직 호출
            messages.success(request, f"{name}님, 문의가 정상적으로 접수되었습니다.")
            return redirect("boards:contact_done")
    else:
        form = ContactForm()

    return render(request, "boards/contact.html", {"form": form})
```

---

## 8.3 유효성 검증 파이프라인 심화

`form.is_valid()`는 내부적으로 `form.full_clean()`을 호출합니다. 각 필드가 어떤 순서로 검증되는지 정확히 알아야 예측 가능한 에러 처리를 구현할 수 있습니다.

### 필드 검증 순서

1. `field.to_python(value)`: 원시 문자열을 Python 객체로 변환합니다. 실패하면 `ValidationError`를 발생시킵니다.
2. `field.validate(value)`: `required=True` 체크 등 필드 고유의 기본 규칙을 검사합니다.
3. `field.run_validators(value)`: `validators=[...]`에 등록된 검증기 함수/클래스를 순서대로 실행합니다.
4. `form.clean_<fieldname>()`: 개별 필드에 대한 커스텀 비즈니스 로직을 실행합니다. **반드시 정제된 값을 `return` 해야 합니다.**
5. `form.clean()`: 여러 필드를 조합해야 하는 교차 필드(cross-field) 검증을 실행합니다.

### 커스텀 Validator와 clean 메서드 예제

```python
# boards/validators.py
import re
from django.core.exceptions import ValidationError


def validate_no_profanity(value: str) -> None:
    forbidden_words = ["스팸", "도박", "불법광고"]
    for word in forbidden_words:
        if word in value:
            raise ValidationError(
                f"금지된 단어('{word}')가 포함되어 있습니다.",
                code="profanity_detected",
            )


def validate_slug_format(value: str) -> None:
    if not re.fullmatch(r"[a-z0-9-]+", value):
        raise ValidationError(
            "슬러그는 영문 소문자, 숫자, 하이픈(-)만 사용할 수 있습니다.",
            code="invalid_slug",
        )
```

이제 `clean_<field>()`와 `clean()`을 함께 사용해 보겠습니다.

```python
# boards/forms.py
from django import forms
from django.core.exceptions import ValidationError
from django.utils import timezone
from .validators import validate_no_profanity


class EventForm(forms.Form):
    title = forms.CharField(
        label="행사명",
        max_length=100,
        validators=[validate_no_profanity],
    )
    start_date = forms.DateField(
        label="시작일",
        widget=forms.DateInput(attrs={"type": "date"}),
    )
    end_date = forms.DateField(
        label="종료일",
        widget=forms.DateInput(attrs={"type": "date"}),
    )
    max_participants = forms.IntegerField(label="최대 인원", min_value=1, max_value=500)
    contact_email = forms.EmailField(label="담당자 이메일")

    def clean_title(self):
        title = self.cleaned_data["title"].strip()
        if len(title) < 3:
            raise ValidationError("행사명은 공백 제외 3자 이상이어야 합니다.")
        return title

    def clean_start_date(self):
        start_date = self.cleaned_data["start_date"]
        if start_date < timezone.localdate():
            raise ValidationError("시작일은 오늘 이후여야 합니다.")
        return start_date

    def clean(self):
        cleaned_data = super().clean()
        start_date = cleaned_data.get("start_date")
        end_date = cleaned_data.get("end_date")

        if start_date and end_date and end_date < start_date:
            # 특정 필드에 에러를 연결하면 UX가 더 좋아집니다.
            self.add_error("end_date", "종료일은 시작일보다 빠를 수 없습니다.")
            raise ValidationError("행사 기간 설정을 다시 확인해 주세요.")

        return cleaned_data
```

> [!WARNING]
> `clean()` 내부에서 `cleaned_data["start_date"]`처럼 대괄호로 직접 접근하면 앞선 필드 검증이 실패해 키가 누락된 경우 `KeyError`가 발생합니다. 항상 `.get()`으로 안전하게 조회하세요. 또한 `clean_<field>()`에서 값을 `return`하지 않으면 `cleaned_data[field]`가 `None`으로 덮어씌워지는 실수를 흔히 합니다.

---

## 8.4 ModelForm: 모델과 폼의 결합

데이터베이스 모델과 직접 연결되는 생성/수정 폼은 `forms.ModelForm`으로 작성하면 필드 정의 중복을 없앨 수 있습니다.

```python
# boards/models.py
from django.conf import settings
from django.db import models


class Post(models.Model):
    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="posts",
    )
    title = models.CharField("제목", max_length=200)
    content = models.TextField("본문")
    is_published = models.BooleanField("공개 여부", default=True)
    attachment = models.FileField("첨부파일", upload_to="posts/%Y/%m/", blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self) -> str:
        return self.title
```

```python
# boards/forms.py
from django import forms
from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "content", "attachment", "is_published"]
        widgets = {
            "title": forms.TextInput(attrs={"class": "form-control", "placeholder": "제목을 입력하세요"}),
            "content": forms.Textarea(attrs={"class": "form-control", "rows": 10}),
        }
        labels = {
            "is_published": "즉시 공개",
        }
        help_texts = {
            "attachment": "PDF, PNG, JPG 파일만 최대 10MB까지 업로드할 수 있습니다.",
        }

    def __init__(self, *args, user=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.user = user

    def clean_attachment(self):
        file = self.cleaned_data.get("attachment")
        if file and file.size > 10 * 1024 * 1024:
            raise forms.ValidationError("첨부파일 크기는 10MB를 초과할 수 없습니다.")
        if file:
            allowed_ext = (".pdf", ".png", ".jpg", ".jpeg")
            if not file.name.lower().endswith(allowed_ext):
                raise forms.ValidationError("허용되지 않는 파일 형식입니다. (PDF, PNG, JPG)")
        return file
```

> [!CAUTION]
> `ModelForm.Meta`에서 `fields = "__all__"`을 습관적으로 사용하는 것은 **매스 할당(Mass Assignment)** 취약점으로 이어질 수 있습니다. `author`, `is_staff`, `status`처럼 사용자가 조작해서는 안 되는 필드는 반드시 `fields` 목록에서 명시적으로 제외하세요.

### 생성과 수정 뷰에서의 `commit=False`

`author`처럼 요청 컨텍스트(`request.user`)에서 주입해야 하는 필드는 `save(commit=False)`로 처리합니다.

```python
# boards/views.py
from django.contrib.auth.decorators import login_required
from django.shortcuts import get_object_or_404, redirect, render
from .forms import PostForm
from .models import Post


@login_required
def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST, request.FILES, user=request.user)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            form.save_m2m()  # ManyToMany 필드가 있다면 반드시 호출
            return redirect("boards:post_detail", pk=post.pk)
    else:
        form = PostForm(user=request.user)

    return render(request, "boards/post_form.html", {"form": form})


@login_required
def post_update(request, pk: int):
    post = get_object_or_404(Post, pk=pk, author=request.user)
    if request.method == "POST":
        form = PostForm(request.POST, request.FILES, instance=post, user=request.user)
        if form.is_valid():
            form.save()
            return redirect("boards:post_detail", pk=post.pk)
    else:
        form = PostForm(instance=post, user=request.user)

    return render(request, "boards/post_form.html", {"form": form, "post": post})
```

### Django 5.1의 `as_div`와 템플릿 렌더링

Django 5.x에서는 구식 `as_table`, `as_p` 대신 시맨틱한 `<div>` 기반의 `form.as_div` 또는 `form.as_field_group` 렌더링을 권장합니다. 특히 파일 업로드 폼에는 **`enctype="multipart/form-data"`** 속성이 빠지면 `request.FILES`가 비어 있게 됩니다.

```html
<!-- templates/boards/post_form.html -->
<form method="post" enctype="multipart/form-data" novalidate>
  {% csrf_token %}

  {% if form.non_field_errors %}
    <div class="alert alert-danger" role="alert">
      {% for error in form.non_field_errors %}
        <p>{{ error }}</p>
      {% endfor %}
    </div>
  {% endif %}

  {% for field in form %}
    <div class="form-group mb-3">
      {{ field.label_tag }}
      {{ field }}
      {% if field.help_text %}
        <small class="form-text text-muted">{{ field.help_text }}</small>
      {% endif %}
      {% for error in field.errors %}
        <div class="invalid-feedback d-block">{{ error }}</div>
      {% endfor %}
    </div>
  {% endfor %}

  <button type="submit" class="btn btn-primary">저장하기</button>
</form>
```

> [!TIP]
> HTML5 기본 브라우저 검증과 Django 서버 검증 UI가 섞이지 않도록 개발 중에는 `<form novalidate>`를 부여해 서버 측 에러 메시지 스타일을 먼저 완성한 뒤, 필요에 따라 클라이언트 검증을 추가하는 것이 효율적입니다.

---

## 8.5 Formset과 InlineFormset으로 다중 레코드 편집하기

주문서 한 장에 여러 상품 라인을 추가하거나, 게시글 하나에 여러 태그/첨부 이미지를 동시에 편집해야 할 때는 `formset_factory` 또는 `inlineformset_factory`를 사용합니다.

```python
# boards/models.py
class PostImage(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name="images")
    image = models.ImageField(upload_to="posts/images/%Y/%m/")
    caption = models.CharField(max_length=100, blank=True)
```

```python
# boards/forms.py
from django.forms import inlineformset_factory
from .models import Post, PostImage

PostImageFormSet = inlineformset_factory(
    parent_model=Post,
    model=PostImage,
    fields=["image", "caption"],
    extra=2,
    can_delete=True,
    max_num=5,
    validate_max=True,
)
```

뷰에서 부모 폼과 인라인 폼셋을 원자적 트랜잭션으로 함께 저장합니다.

```python
from django.db import transaction

@login_required
def post_create_with_images(request):
    if request.method == "POST":
        form = PostForm(request.POST, request.FILES, user=request.user)
        formset = PostImageFormSet(request.POST, request.FILES)
        if form.is_valid() and formset.is_valid():
            with transaction.atomic():
                post = form.save(commit=False)
                post.author = request.user
                post.save()
                formset.instance = post
                formset.save()
            return redirect("boards:post_detail", pk=post.pk)
    else:
        form = PostForm(user=request.user)
        formset = PostImageFormSet()

    return render(
        request,
        "boards/post_form_with_images.html",
        {"form": form, "formset": formset},
    )
```

템플릿에서는 반드시 `{{ formset.management_form }}`을 포함해야 합니다. 누락되면 `ManagementForm data is missing` 에러가 발생합니다.

```html
{{ formset.management_form }}
{% for image_form in formset %}
  <div class="image-form-row">
    {{ image_form.as_div }}
  </div>
{% endfor %}
```

---

## 8.6 자주 하는 실수와 모범 사례

1. **`request.FILES` 누락**: 파일 업로드 시 뷰에서 `PostForm(request.POST)`만 호출하면 파일이 무시됩니다. 항상 `PostForm(request.POST, request.FILES)`로 전달하세요.
2. **에러 발생 시 새 언바운드 폼 반환**: `if form.is_valid():`가 실패했는데 `form = PostForm()`으로 덮어쓰면 사용자가 입력한 값과 에러 메시지가 모두 사라집니다.
3. **ManyToMany 저장 누락**: `save(commit=False)`를 사용한 경우 반드시 `post.save()` 이후 `form.save_m2m()`을 호출해야 합니다.
4. **프런트엔드 검증만 신뢰**: JavaScript 검증은 UX 향상을 위한 것일 뿐, 보안 경계는 항상 Django 폼과 모델 제약조건(`CheckConstraint`, `UniqueConstraint`)입니다.
5. **파일 확장자만 검사**: 실무 보안이 중요한 경우 확장자뿐 아니라 MIME 타입(`python-magic`)이나 이미지 검증(`Pillow`)을 병행하고, 파일명을 UUID로 변경해 저장하세요.

---

## 요약

- Django `Form`은 렌더링, 타입 변환, 유효성 검증, 에러 바인딩을 일관되게 처리합니다.
- 검증은 `to_python()` → `validate()` → `run_validators()` → `clean_<field>()` → `clean()` 순서로 실행됩니다.
- `ModelForm`은 모델과 폼의 중복을 제거하지만, `fields`를 명시해 매스 할당 취약점을 예방해야 합니다.
- `commit=False` 패턴과 `transaction.atomic()`으로 부모 모델과 `inlineformset_factory`를 안전하게 저장할 수 있습니다.
- 모든 POST 폼은 `{% csrf_token %}`, PRG 패턴, 파일 업로드 시 `enctype="multipart/form-data"`와 `request.FILES`를 잊지 마세요.

---

## 연습문제

1. **회원가입 폼 검증**: `username`(영문 소문자/숫자/밑줄 4~20자), `email`(중복 금지), `password`, `password_confirm` 필드를 갖는 `SignupForm`을 작성하고, `clean()`에서 두 비밀번호의 일치 여부를 검증해 `password_confirm` 필드에 에러를 연결해 보세요.
2. **기간 중복 방지**: 예약 모델 `Reservation(room, start_date, end_date)`에 대한 `ModelForm`을 작성하고, 같은 회의실(`room`)에 날짜가 겹치는 기존 예약이 존재하면 `ValidationError`를 발생시키도록 구현하세요. (단, 수정 모드일 때는 자기 자신(`self.instance.pk`)을 제외해야 합니다.)
3. **다중 파일 업로드**: `Post`와 `PostImage`를 `inlineformset_factory`로 연결해 한 번의 폼 제출로 게시글 본문과 최대 3장의 이미지를 업로드하고 삭제 체크박스로 기존 이미지를 지울 수 있게 완성해 보세요.
4. **보안 점검**: 기존 프로젝트의 모든 `ModelForm`을 점검해 `fields = "__all__"` 또는 `exclude`를 느슨하게 사용한 곳을 찾고, 명시적 `fields` 목록으로 리팩터링하세요.

---

[◀ 이전: 7장. 마이그레이션과 데이터베이스 실무](ch07-마이그레이션과데이터베이스실무.md) | [📖 목차](00-목차.md) | [다음: 9장. 클래스 기반 뷰(CBV) ▶](ch09-클래스기반뷰_CBV.md)
