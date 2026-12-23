# 4장. 뷰, ERB, 헬퍼와 레이아웃

[◀ 이전: 3장. 라우팅과 컨트롤러 기초](ch03-라우팅과컨트롤러기초.md) | [📖 목차](00-목차.md) | [다음: 5장. Active Record 모델과 마이그레이션 ▶](ch05-ActiveRecord모델과마이그레이션.md)

---

컨트롤러가 요청을 해석하고 모델에서 데이터를 가져왔다면, 이제 사용자 브라우저에 전달할 HTML을 조립할 차례다. Rails의 뷰 계층(Action View)은 **ERB(Embedded Ruby)** 템플릿, **레이아웃(Layout)**, **파셜(Partial)**, **헬퍼(Helper)**, 그리고 Rails 8부터 기본 에셋 파이프라인이 된 **Propshaft**가 유기적으로 맞물려 동작한다.

이 장에서는 Rails 8.0과 Ruby 3.3 환경에서 깔끔하고 안전하며 유지보수하기 쉬운 뷰를 작성하는 핵심 패턴을 익힌다.

---

## 4.1 Action View 렌더링 파이프라인

컨트롤러 액션이 끝나면 Rails는 명시적인 `render`나 `redirect_to` 호출이 없는 경우 관례에 따라 `app/views/<컨트롤러>/<액션>.html.erb` 템플릿을 찾아 렌더링한다. 렌더링 과정은 안쪽에서 바깥쪽으로 진행된다.

```mermaid
flowchart LR
    A["컨트롤러 액션<br/>@issues, @project"] --> B["액션 템플릿<br/>index.html.erb"]
    B --> C["파셜 템플릿<br/>_issue.html.erb"]
    C --> D["content_for 버퍼 수집<br/>:title, :head"]
    D --> E["레이아웃 템플릿<br/>application.html.erb"]
    E --> F["최종 HTML 응답"]
```

렌더링 우선순위와 규칙은 다음과 같다.

| 요소 | 파일 경로 관례 | 설명 |
|---|---|---|
| 액션 템플릿 | `app/views/issues/index.html.erb` | 액션별 본문 HTML |
| 파셜 템플릿 | `app/views/issues/_issue.html.erb` | 밑줄(`_`)로 시작하는 재사용 조각 |
| 레이아웃 | `app/views/layouts/application.html.erb` | 공통 `<html>`, `<head>`, 내비게이션, 푸터 |
| 컨트롤러 전용 레이아웃 | `app/views/layouts/issues.html.erb` | `IssuesController`에 자동 적용 |
| 뷰 헬퍼 | `app/helpers/issues_helper.rb` | 뷰 전용 포맷팅·UI 생성 메서드 |

---

## 4.2 ERB 문법과 자동 XSS 이스케이프

ERB는 HTML 문서 안에 Ruby 코드를 삽입하는 템플릿 언어다. 가장 자주 쓰는 태그는 세 가지다.

| 태그 | 동작 | HTML 이스케이프 |
|---|---|---|
| `<%= expr %>` | 표현식을 평가하여 결과 출력 | **자동 이스케이프 (안전)** |
| `<% stmt %>` | 제어문·변수 대입 실행 (출력 안 함) | 해당 없음 |
| `<%# comment %>` | 템플릿 주석 (HTML 소스에 노출 안 됨) | 해당 없음 |
| `<%- stmt -%>` | 앞뒤 공백·개행 제거 | 해당 없음 |

### 안전한 출력과 `sanitize`

Rails의 ERB는 `<%= %>`로 출력하는 모든 문자열을 기본적으로 HTML 이스케이프한다. 사용자가 입력한 제목에 `<script>alert(1)</script>`가 포함되어 있어도 브라우저에는 그대로 텍스트로 표시된다.

```erb
<%# app/views/issues/show.html.erb %>
<article class="issue-detail">
  <header>
    <h1><%= @issue.title %></h1>
    <p class="meta">
      작성자: <%= @issue.author.name %> ·
      등록일: <%= l(@issue.created_at, format: :short) %>
    </p>
  </header>

  <%# 허용된 태그만 남기고 안전하게 렌더링 %>
  <div class="description">
    <%= sanitize(@issue.description_html, tags: %w[p br strong em ul ol li code pre a], attributes: %w[href]) %>
  </div>

  <%# 여러 줄 텍스트는 simple_format으로 줄바꿈과 문단 처리 %>
  <% if @issue.notes.present? %>
    <section class="notes">
      <h2>메모</h2>
      <%= simple_format(@issue.notes) %>
    </section>
  <% end %>
</article>
```

> [!CAUTION]
> 사용자 입력에 `raw(@user_input)`이나 `@user_input.html_safe`를 절대 호출하지 말라. 이는 XSS(Cross-Site Scripting) 취약점을 그대로 열어두는 행위다. HTML 일부를 허용해야 한다면 반드시 `sanitize`를 사용하거나 Action Text / 마크다운 렌더러를 거쳐 화이트리스트 필터링을 적용해야 한다.

### 조건문과 반복문

뷰에서는 복잡한 비즈니스 로직을 피하고 표시를 위한 최소한의 제어문만 사용한다.

```erb
<% if @issues.any? %>
  <ul class="issue-list">
    <% @issues.each do |issue| %>
      <li id="<%= dom_id(issue) %>" class="issue-item">
        <%= link_to issue.title, project_issue_path(@project, issue) %>
        <span class="badge badge-<%= issue.status %>"><%= issue.status %></span>
      </li>
    <% end %>
  </ul>
<% else %>
  <p class="empty-state">등록된 이슈가 없습니다.</p>
<% end %>
```

`dom_id(issue)`는 객체가 저장된 레코드이면 `"issue_42"`, 새 레코드이면 `"new_issue"`를 반환한다. CSS 선택자, 테스트 셀렉터, 그리고 8장에서 다룰 Hotwire Turbo Streams 타깃 ID로 널리 쓰인다.

---

## 4.3 레이아웃과 `content_for` / `yield`

모든 페이지에 반복되는 HTML 골격(`<!DOCTYPE html>`, `<head>`, 헤더, 플래시 메시지, 푸터)은 `app/views/layouts/application.html.erb`에 둔다.

```erb
<%# app/views/layouts/application.html.erb %>
<!DOCTYPE html>
<html lang="ko">
  <head>
    <title><%= content_for(:title) || "이슈 트래커" %></title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

    <%= yield :head %>

    <%# Propshaft + Importmap (Rails 8 기본) %>
    <%= stylesheet_link_tag :app, "data-turbo-track": "reload" %>
    <%= javascript_importmap_tags %>
  </head>

  <body>
    <%= render "shared/navbar" %>

    <main class="container">
      <%= render "shared/flash" %>
      <%= yield %>
    </main>

    <%= render "shared/footer" %>
  </body>
</html>
```

각 개별 뷰에서는 `content_for`를 사용해 `<title>`이나 `<head>` 영역에 페이지 전용 콘텐츠를 주입할 수 있다.

```erb
<%# app/views/issues/show.html.erb %>
<% content_for :title, "#{@issue.title} | 이슈 트래커" %>
<% content_for :head do %>
  <meta name="description" content="<%= truncate(@issue.description, length: 120) %>">
<% end %>

<h1><%= @issue.title %></h1>
```

> [!TIP]
> `content_for(:title)`의 결과는 공백이나 줄바꿈이 없는 한 줄 문자열로 전달하는 것이 깔끔하다. 블록 형태(`<% content_for :title do %>...<% end %>`)를 쓰면 앞뒤 개행이 HTML `<title>` 태그 안에 포함될 수 있으므로 짧은 텍스트는 두 번째 인자로 전달하자.

### 레이아웃 선택 전략

컨트롤러 단위로 다른 레이아웃을 쓰고 싶다면 `layout` 매크로를 사용한다.

```ruby
class Admin::DashboardController < ApplicationController
  layout "admin"

  def index
    @stats = DashboardStats.call
  end
end
```

특정 액션에서만 레이아웃을 끄거나 조건부로 바꿀 수도 있다.

```ruby
class ReportsController < ApplicationController
  def show
    @report = Report.find(params.expect(:id))
    render layout: "print" if params[:print].present?
  end
end
```

---

## 4.4 파셜(Partial)과 컬렉션 렌더링

파셜은 반복되는 UI 조각을 분리해 재사용하는 기본 단위다. 파일명은 항상 밑줄(`_`)로 시작하지만 `render` 호출 시에는 밑줄과 확장자를 생략한다.

### 기본 파셜과 `locals`

파셜은 인스턴스 변수(`@issue`)에 직접 의존하지 않고 **명시적 지역 변수(`locals`)**를 받는 것이 좋다. 의존성이 눈에 드러나 다른 뷰에서도 재사용하기 쉬워지기 때문이다.

```erb
<%# app/views/shared/_flash.html.erb %>
<% flash.each do |type, message| %>
  <% next if message.blank? %>
  <div class="flash flash-<%= type %>" role="alert">
    <%= message %>
  </div>
<% end %>
```

Rails 7.1+ / 8.0에서는 파셜 상단에 **Strict Locals** 주석(`<%# locals: (...) %>`)을 선언하여 필수 인자와 기본값을 명시하고 잘못된 인자 전달을 조기에 잡을 수 있다.

```erb
<%# app/views/issues/_badge.html.erb %>
<%# locals: (label:, tone: :neutral) %>
<span class="badge badge-<%= tone %>"><%= label %></span>
```

호출부에서는 다음과 같이 렌더링한다.

```erb
<%= render "issues/badge", label: "긴급", tone: :danger %>
<%= render "issues/badge", label: "일반" %>
```

필수 인자 `label:`을 빼먹으면 Rails가 즉시 `ActionView::Template::Error (missing local: :label)` 예외를 발생시켜 버그를 빠르게 발견할 수 있다.

### 컬렉션 렌더링

루프를 직접 도는 대신 컬렉션을 `render`에 그대로 넘기면 코드가 간결해질 뿐 아니라 Rails 내부적으로 템플릿 조회 비용을 줄여 **훨씬 빠르게** 렌더링된다.

```erb
<%# app/views/issues/index.html.erb %>
<ul class="issue-list">
  <%= render partial: "issues/issue", collection: @issues, as: :issue %>
</ul>
```

관례에 맞게 파일명을 `app/views/issues/_issue.html.erb`로 두고 `IssuesController` 뷰에서 호출하면 단 한 줄로 줄어든다.

```erb
<%= render @issues %>
```

컬렉션 파셜 안에서는 `issue_counter`(0부터 시작하는 인덱스), `issue_iteration.first?`, `issue_iteration.last?` 같은 자동 지역 변수를 사용할 수 있다.

```erb
<%# app/views/issues/_issue.html.erb %>
<li id="<%= dom_id(issue) %>" class="issue-row <%= 'is-first' if issue_iteration.first? %>">
  <span class="issue-index">#<%= issue_counter + 1 %></span>
  <%= link_to issue.title, issue, class: "issue-title" %>
  <%= render "issues/badge", label: issue.status.humanize, tone: status_tone(issue.status) %>
</li>
```

> [!NOTE]
> `render @issues`는 `@issues`가 비어 있을 때 `nil`을 반환한다. 빈 상태(empty state) UI가 필요하다면 `<%= render(@issues) || render("empty") %>`처럼 작성할 수 있다.

---

## 4.5 빌트인 헬퍼와 커스텀 헬퍼

헬퍼 메서드는 뷰 템플릿에서 반복되는 문자열 포맷팅, 조건부 CSS 클래스, 링크 생성 로직을 깔끔하게 추상화한다.

### 자주 쓰는 Rails 빌트인 헬퍼

| 카테고리 | 헬퍼 | 사용 예 |
|---|---|---|
| 링크 | `link_to` | `<%= link_to "상세", issue_path(issue), class: "btn" %>` |
| 버튼 (비-GET) | `button_to` | `<%= button_to "삭제", issue, method: :delete, form: { data: { turbo_confirm: "삭제할까요?" } } %>` |
| 날짜/숫자 | `time_ago_in_words`, `number_to_currency`, `l` | `<%= number_to_currency(15000, unit: "₩", precision: 0) %>` |
| 텍스트 | `truncate`, `pluralize`, `simple_format` | `<%= truncate(issue.description, length: 80) %>` |
| CSS 클래스 | `class_names` / `token_list` | `<%= tag.div class: class_names("card", "is-urgent": issue.urgent?) %>` |
| DOM 식별자 | `dom_id`, `dom_class` | `<li id="<%= dom_id(issue) %>">` |
| 이미지/에셋 | `image_tag`, `asset_path` | `<%= image_tag "logo.svg", alt: "서비스 로고", width: 32 %>` |

### 커스텀 헬퍼 작성

`app/helpers/` 아래의 모듈은 기본적으로 **모든 뷰에 자동으로 include**된다. 이름 충돌을 피하려면 메서드를 명확하게 명명한다.

```ruby
# app/helpers/issues_helper.rb
module IssuesHelper
  STATUS_TONES = {
    "open" => :info,
    "in_progress" => :warning,
    "closed" => :success
  }.freeze

  def status_tone(status)
    STATUS_TONES.fetch(status.to_s, :neutral)
  end

  def issue_status_badge(issue)
    tag.span(
      I18n.t("issues.status.#{issue.status}", default: issue.status.humanize),
      class: class_names("badge", "badge-#{status_tone(issue.status)}")
    )
  end

  def relative_timestamp(time)
    return "—" if time.blank?

    tag.time(
      "#{time_ago_in_words(time)} 전",
      datetime: time.iso8601,
      title: l(time, format: :long)
    )
  end
end
```

`tag.span`이나 `tag.time` 같은 Tag Builder를 사용하면 문자열 보간 없이도 속성과 본문이 **자동 이스케이프**되어 안전하고 가독성 높은 HTML을 만들 수 있다.

> [!IMPORTANT]
> 헬퍼는 순수한 **표시(Presentation) 로직**에만 사용하자. 헬퍼 안에서 Active Record 쿼리를 실행하거나(`User.find(...)`) 모델 상태를 변경하는 코드는 테스트와 디버깅을 어렵게 만든다. 데이터 조회는 컨트롤러나 서비스 객체에서 끝내고 뷰에는 준비된 데이터만 넘긴다.

---

## 4.6 Propshaft와 에셋 관리 (Rails 8 기본)

Rails 8.0은 Sprockets 대신 **Propshaft**를 기본 에셋 파이프라인으로 채택했다. Propshaft는 복잡한 번들링이나 트랜스파일 과정을 제거하고, 파일에 **콘텐츠 해시(digest)**를 붙여 HTTP 캐싱을 극대화하는 가벼운 도구다.

### Propshaft의 동작 흐름

1. `app/assets/stylesheets/`, `app/assets/images/`, `app/assets/fonts/` 아래의 파일을 인식한다.
2. 프로덕션 빌드(`rails assets:precompile`) 시 파일명에 해시를 붙여 `public/assets/`에 복사한다.
   - 예: `app/assets/stylesheets/application.css` → `/assets/application-8a3f9c2d.css`
3. 레이아웃의 `stylesheet_link_tag :app`이 `app/assets/stylesheets/`의 모든 CSS 파일을 자동으로 로드한다.

```erb
<%# app/views/layouts/application.html.erb %>
<%= stylesheet_link_tag :app, "data-turbo-track": "reload" %>
<%= javascript_importmap_tags %>
```

이미지 에셋도 `image_tag` 헬퍼를 사용하면 개발 환경과 프로덕션 환경 모두에서 올바른 경로와 digest가 적용된다.

```erb
<%= image_tag "empty-issues.svg", alt: "이슈 없음", class: "empty-illustration", loading: "lazy" %>
```

CSS에서 배경 이미지를 참조할 때는 Propshaft가 경로를 자동 변환할 수 있도록 상대 경로를 사용한다.

```css
/* app/assets/stylesheets/application.css */
.hero-banner {
  background-image: url("/assets/hero-bg.png"); /* X: digest 누락 위험 */
  background-image: url("hero-bg.png");         /* O: Propshaft가 digest 경로로 치환 */
}
```

### I18n과 뷰 국제화

하드코딩된 한국어 UI 문구를 `config/locales/ko.yml`로 분리하면 다국어 확장과 용어 통일이 쉬워진다.

```yaml
# config/locales/ko.yml
ko:
  issues:
    status:
      open: "열림"
      in_progress: "진행 중"
      closed: "완료"
    index:
      title: "이슈 목록"
      new_button: "새 이슈 작성"
```

뷰에서는 **지연 조회(Lazy Lookup)**로 간결하게 참조할 수 있다. `app/views/issues/index.html.erb` 안에서 `t(".title")`을 호출하면 자동으로 `issues.index.title`을 찾는다.

```erb
<h1><%= t(".title") %></h1>
<%= link_to t(".new_button"), new_issue_path, class: "btn btn-primary" %>
```

---

## 4.7 흔한 실수와 모범 사례

| 흔한 실수 | 문제점 | 권장 해결책 |
|---|---|---|
| 뷰에서 `issue.comments.count` 반복 호출 | N+1 쿼리 발생 (7장 참고) | 컨트롤러에서 `includes` 또는 카운터 캐시 사용 |
| 파셜에서 `@current_project` 직접 참조 | 재사용 불가, 암묵적 결합 | `locals:`와 Strict Locals(`<%# locals: (...) %>`) 사용 |
| 삭제 링크에 `link_to ..., method: :delete`만 의존 | GET 폴백·접근성 문제 | `button_to`와 `turbo_confirm` 조합 사용 |
| 사용자 입력에 `.html_safe` / `raw` 사용 | XSS 취약점 발생 | 기본 `<%= %>` 이스케이프 또는 `sanitize` 화이트리스트 |
| 거대한 뷰 파일(300줄 이상) | 수정·테스트 난이도 상승 | 의미 단위 파셜과 헬퍼(또는 ViewComponent)로 분리 |

---

## 요약

- Rails의 Action View는 **액션 템플릿 → 파셜 → 레이아웃** 순으로 조립되며 `content_for` / `yield`로 영역별 콘텐츠를 주입한다.
- ERB의 `<%= %>`는 기본적으로 HTML 이스케이프를 수행하므로 XSS를 방어한다. `raw`나 `html_safe`는 피하고 필요 시 `sanitize`를 사용한다.
- 파셜은 **Strict Locals**(`<%# locals: (...) %>`)로 인터페이스를 명시하고, 목록 출력은 `render @collection`으로 최적화한다.
- 표시 전용 로직은 `app/helpers/`의 헬퍼와 `tag.*` 빌더로 깔끔하게 분리하며, 헬퍼 안에 DB 쿼리를 넣지 않는다.
- Rails 8 기본 **Propshaft**는 파일명에 digest를 붙여 에셋 캐싱을 단순화한다. CSS에서는 상대 경로, 뷰에서는 `stylesheet_link_tag :app`과 `image_tag`를 사용한다.

---

## 연습문제

1. `app/views/layouts/application.html.erb`에 `<%= content_for(:title) %>` 영역을 추가하고, `issues/index.html.erb`와 `issues/show.html.erb`가 각각 다른 브라우저 탭 제목을 갖도록 수정하시오.
2. Strict Locals를 사용하는 `app/views/shared/_empty_state.html.erb` 파셜(필수 `message:`, 선택 `action_label: nil, action_path: nil`)을 작성하고, 이슈 목록이 비어 있을 때 표시되도록 연결하시오.
3. `IssuesHelper`에 우선순위(`low`, `medium`, `high`, `urgent`)를 받아 적절한 색상 배지 `<span>`을 `tag.span`과 `class_names`로 반환하는 `issue_priority_badge(issue)` 메서드를 구현하시오.
4. 다음 ERB 코드의 보안 문제점을 찾고 안전하게 고치시오.
   ```erb
   <p><%= raw(issue.title) %></p>
   <div class="body"><%= issue.description.html_safe %></div>
   ```

---

[◀ 이전: 3장. 라우팅과 컨트롤러 기초](ch03-라우팅과컨트롤러기초.md) | [📖 목차](00-목차.md) | [다음: 5장. Active Record 모델과 마이그레이션 ▶](ch05-ActiveRecord모델과마이그레이션.md)
