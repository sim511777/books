# 8장. Hotwire: Turbo와 Stimulus

[◀ 이전: 7장. Active Record 쿼리 심화와 성능 최적화](ch07-ActiveRecord쿼리심화와성능최적화.md) | [📖 목차](00-목차.md) | [다음: 9장. 폼과 Strong Parameters ▶](ch09-폼과StrongParameters.md)

Rails 8의 프론트엔드 기본 전략은 **Hotwire(HTML Over The Wire)**입니다. React나 Vue처럼 JSON API를 주고받으며 브라우저에서 상태를 이중으로 관리하는 대신, 서버가 렌더링한 HTML 조각을 가볍고 빠르게 교체해 SPA(Single Page Application) 수준의 반응성을 구현합니다. Hotwire는 크게 **Turbo**와 **Stimulus** 두 축으로 구성됩니다.

이 장에서는 Rails 8의 Propshaft + Importmap 환경에서 Turbo Drive, Turbo Frames, Turbo Streams, Turbo 8의 Morphing을 다루고, Stimulus로 최소한의 JavaScript 상호작용을 깔끔하게 붙이는 실무 패턴을 익힙니다.

---

## 8.1 Hotwire 아키텍처와 Rails 8 기본 스택

전통적인 MPA(Multi-Page Application)는 링크를 클릭할 때마다 전체 페이지를 새로 내려받고 CSS/JS를 다시 파싱했습니다. 반대로 무거운 SPA는 상태 관리, 클라이언트 라우팅, 중복 유효성 검증, 번들링 복잡도를 안고 갑니다. Hotwire는 이 사이의 균형점을 **서버 중심 HTML 스트리밍**에서 찾습니다.

```mermaid
flowchart LR
    B["브라우저<br/>(Turbo + Stimulus)"] -->|"일반 HTTP 요청<br/>(Accept: text/vnd.turbo-stream.html)"| R["Rails 8 컨트롤러"]
    R -->|"1. 전체 HTML (Turbo Drive)<br/>2. turbo-frame 조각 (Turbo Frames)<br/>3. turbo-stream 액션 (Turbo Streams)"| B
    B -->|"클라이언트 UI 상태<br/>(드롭다운, 모달, 복사 등)"| S["Stimulus 컨트롤러"]
```

Rails 8 새 프로젝트를 생성하면(`rails new`) 별도의 Node.js 빌드 단계 없이 다음 조합이 기본 설정됩니다.

| 구성 요소 | 역할 | 특징 |
| --- | --- | --- |
| **Propshaft** | 애셋 파이프라인 | Sprockets를 대체하는 단순·고속 정적 파일 서빙 |
| **Importmap** | JavaScript 모듈 로딩 | ES Modules를 브라우저가 직접 로드 (`config/importmap.rb`) |
| **turbo-rails** | Turbo 통합 젬 | Drive, Frames, Streams, Broadcast 헬퍼 제공 |
| **stimulus-rails** | Stimulus 통합 젬 | 컨트롤러 생성기 및 자동 등록 스크립트 제공 |

`app/views/layouts/application.html.erb`의 `<head>`를 확인하면 다음처럼 구성되어 있습니다.

```erb
<%= stylesheet_link_tag :app, "data-turbo-track": "reload" %>
<%= javascript_importmap_tags %>
```

`data-turbo-track="reload"` 속성은 배포 후 애셋 해시가 바뀌었을 때 Turbo가 페이지 이동 시 자동으로 전체 새로고침을 수행하도록 보장합니다.

---

## 8.2 Turbo Drive: 별도 코드 없는 SPA급 화면 전환

**Turbo Drive**는 앱 내 모든 `<a>` 링크 클릭과 `<form>` 제출을 가로채 `fetch` 요청으로 바꿉니다. 응답이 오면 `<head>`를 병합하고 `<body>`만 교체하므로 JavaScript 런타임과 CSS 파싱 비용이 사라집니다.

### 기본 동작과 진행 표시줄

Turbo Drive는 요청이 500ms 이상 걸리면 화면 상단에 얇은 진행 표시줄(`.turbo-progress-bar`)을 자동으로 띄웁니다. 스타일은 CSS로 쉽게 바꿀 수 있습니다.

```css
/* app/assets/stylesheets/application.css */
.turbo-progress-bar {
  height: 3px;
  background-color: #2563eb;
}
```

### Turbo Drive 제어 속성

특정 링크에서 Turbo를 끄거나, 확인 대화상자, HTTP 메서드를 지정할 수 있습니다.

```erb
<%# 외부 다운로드나 전체 리로드가 필요한 링크 %>
<%= link_to "리포트 다운로드", report_path(format: :pdf), data: { turbo: false } %>

<%# Rails 8 방식의 DELETE 링크 및 확인 창 %>
<%= link_to "삭제", issue_path(@issue),
            data: { turbo_method: :delete, turbo_confirm: "정말 삭제할까요?" } %>

<%# 폼 기반 DELETE (접근성·보안 측면에서 더 권장) %>
<%= button_to "삭제", issue_path(@issue),
              method: :delete,
              form: { data: { turbo_confirm: "정말 삭제할까요?" } },
              class: "btn btn-danger" %>
```

> [!TIP]
> Turbo Drive 환경에서는 `DOMContentLoaded`가 최초 진입 시에만 실행됩니다. 페이지가 전환될 때마다 초기화 로직이 필요하다면 `turbo:load` 이벤트를 사용해야 하며, 가능한 한 Stimulus의 `connect()` 라이프사이클 콜백을 사용하는 것이 더 안전합니다.

### Turbo 8 페이지 리프레시와 Morphing

Rails 8과 함께 보편화된 Turbo 8의 핵심 기능은 **Morphing(모핑)**과 스크롤 위치 유지입니다. 레이아웃이나 특정 페이지의 `<head>`에 메타 태그 헬퍼를 추가합니다.

```erb
<%# app/views/layouts/application.html.erb 또는 특정 뷰의 content_for :head %>
<% turbo_refreshes_with method: :morph, scroll: :preserve %>
```

`method: :morph`를 켜면 서버에서 다시 렌더링한 HTML로 전체 `<body>`를 덮어쓰는 대신, **변경된 DOM 노드만 최소한으로 갱신**합니다. 포커스 상태, 열린 `<details>` 토글, 입력 중인 필드, CSS 트랜지션이 자연스럽게 유지됩니다.

---

## 8.3 Turbo Frames: 화면 일부만 독립적으로 교체하기

**Turbo Frame**은 `<turbo-frame id="...">` 태그로 페이지의 구역을 나눕니다. 프레임 안에서 일어난 링크 클릭과 폼 제출은 같은 `id`를 가진 서버 응답의 프레임 내용만 잘라내 교체합니다.

### 인라인 편집(Inline Editing) 패턴

이슈 제목과 상태를 목록 화면에서 바로 수정하는 실전 예제입니다.

```erb
<%# app/views/issues/_issue.html.erb %>
<%= turbo_frame_tag dom_id(issue) do %>
  <article class="issue-card">
    <h3>
      <%= link_to issue.title, issue_path(issue), data: { turbo_frame: "_top" } %>
    </h3>
    <span class="badge"><%= issue.status %></span>
    <div class="actions">
      <%= link_to "수정", edit_issue_path(issue) %>
    </div>
  </article>
<% end %>
```

`edit.html.erb`에도 정확히 같은 `dom_id(@issue)` 프레임을 감싸 둡니다.

```erb
<%# app/views/issues/edit.html.erb %>
<%= turbo_frame_tag dom_id(@issue) do %>
  <%= render "form", issue: @issue %>
  <%= link_to "취소", issue_path(@issue) %>
<% end %>
```

동작 흐름은 다음과 같습니다.
1. 사용자가 "수정" 링크를 클릭합니다.
2. Turbo가 `GET /issues/42/edit` 요청에 `Turbo-Frame: issue_42` 헤더를 붙여 보냅니다.
3. 서버는 `edit.html.erb`를 렌더링합니다.
4. 브라우저는 응답 HTML에서 `<turbo-frame id="issue_42">`만 추출해 기존 카드를 폼으로 교체합니다.
5. "이슈 제목" 링크에는 `data-turbo-frame="_top"`을 지정했으므로 상세 페이지로 정상 이동합니다.

> [!WARNING]
> 응답 HTML에 요청한 `id`와 일치하는 `<turbo-frame>`이 없으면 브라우저는 **Content missing** 오류를 표시합니다. 컨트롤러의 `redirect_to` 대상 뷰에도 동일한 프레임 ID가 있는지 확인하세요.

### 지연 로딩(Lazy Loading) 프레임

대시보드의 무거운 통계 위젯처럼 초기 화면 렌더링 속도를 높이고 싶을 때 `src`와 `loading: :lazy`를 조합합니다.

```erb
<%# app/views/dashboards/show.html.erb %>
<section class="stats-panel">
  <%= turbo_frame_tag "weekly_stats",
                      src: stats_weekly_path,
                      loading: :lazy do %>
    <p class="skeleton">주간 통계를 불러오는 중...</p>
  <% end %>
</section>
```

사용자가 해당 영역까지 스크롤하면 자동으로 `GET /stats/weekly`를 호출해 스켈레톤 UI를 실제 통계 HTML로 교체합니다.

---

## 8.4 Turbo Streams: 여러 DOM 영역을 동시에 갱신하기

Turbo Frame은 한 번에 하나의 프레임만 바꿀 수 있습니다. 댓글을 등록하면 **댓글 목록 맨 끝에 새 댓글이 추가**되고, **댓글 수 배지가 1 증가**하고, **작성 폼이 초기화**되는 것처럼 여러 위치를 동시에 바꿔야 할 때는 **Turbo Streams**를 사용합니다.

Turbo Streams는 7~8개의 표준 DOM 액션을 제공합니다.

| 액션 | 설명 |
| --- | --- |
| `append` / `prepend` | 대상 컨테이너의 끝/앞에 HTML 삽입 |
| `replace` / `update` | 대상 요소 자체 교체 / 내부 HTML만 교체 |
| `remove` | 대상 요소 삭제 |
| `before` / `after` | 대상 요소 바로 앞/뒤에 삽입 |
| `refresh` | Turbo 8 페이지 리프레시 트리거 |

### 컨트롤러와 `.turbo_stream.erb` 뷰

```ruby
# app/controllers/comments_controller.rb
class CommentsController < ApplicationController
  before_action :set_issue

  def create
    @comment = @issue.comments.build(comment_params)

    respond_to do |format|
      if @comment.save
        format.turbo_stream
        format.html { redirect_to @issue, notice: "댓글이 등록되었습니다." }
      else
        format.html { render "issues/show", status: :unprocessable_entity }
      end
    end
  end

  private

  def set_issue
    @issue = Issue.find(params.expect(:issue_id))
  end

  def comment_params
    params.expect(comment: [ :body ])
  end
end
```

```erb
<%# app/views/comments/create.turbo_stream.erb %>
<%= turbo_stream.append "comments", @comment %>

<%= turbo_stream.update "comments_count" do %>
  <%= @issue.comments.count %>
<% end %>

<%= turbo_stream.replace "new_comment_form" do %>
  <%= render "comments/form", issue: @issue, comment: Comment.new %>
<% end %>

<%= turbo_stream.prepend "flash_messages", partial: "shared/flash",
                         locals: { notice: "댓글이 등록되었습니다." } %>
```

서버는 `Content-Type: text/vnd.turbo-stream.html; charset=utf-8` 헤더로 아래와 같은 순수 HTML 태그를 반환합니다.

```html
<turbo-stream action="append" target="comments">
  <template>
    <div id="comment_15">...</div>
  </template>
</turbo-stream>
<turbo-stream action="update" target="comments_count">
  <template>6</template>
</turbo-stream>
```

> [!IMPORTANT]
> Rails에서 폼 검증이 실패했을 때는 반드시 `status: :unprocessable_entity` (HTTP 422)를 반환해야 합니다. HTTP 200으로 에러 폼을 돌려주면 Turbo가 이를 리다이렉트 누락이나 정상 응답으로 간주해 화면을 갱신하지 않을 수 있습니다.

---

## 8.5 Stimulus: HTML에 가벼운 행동(Behavior) 붙이기

Turbo로 처리하기 어려운 **순수 클라이언트 상호작용**—클립보드 복사, 모달 열기/닫기, 문자 수 카운터, 디바운스 자동 검색, 드래그 앤 드롭—은 **Stimulus**로 구현합니다.

Stimulus는 HTML의 `data-*` 속성을 컨트롤러 클래스, DOM 타깃, 이벤트 액션, 상태 값(Values)에 선언적으로 연결합니다.

### 생성과 네이밍 규칙

```bash
bin/rails generate stimulus search
```

```text
      create  app/javascript/controllers/search_controller.js
```

Rails의 `importmap` 환경에서는 `app/javascript/controllers/*_controller.js` 파일이 자동으로 등록됩니다.

| 개념 | HTML 속성 예시 | JS 접근 방식 |
| --- | --- | --- |
| Controller | `data-controller="search"` | 파일명 `search_controller.js` |
| Target | `data-search-target="input"` | `this.inputTarget`, `this.hasInputTarget` |
| Action | `data-action="input->search#submit"` | `submit(event) { ... }` |
| Value | `data-search-delay-value="300"` | `this.delayValue` (타입 자동 변환) |
| Class | `data-search-loading-class="opacity-50"` | `this.loadingClass` |

### 실전 예제 1: 디바운스 실시간 검색 컨트롤러

검색어를 입력할 때마다 300ms 디바운스 후 폼을 Turbo Frame으로 제출하는 컨트롤러입니다.

```javascript
// app/javascript/controllers/search_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["input", "spinner"]
  static values = {
    delay: { type: Number, default: 300 }
  }

  connect() {
    this.timeout = null
  }

  disconnect() {
    clearTimeout(this.timeout)
  }

  submit() {
    clearTimeout(this.timeout)
    this.toggleSpinner(true)

    this.timeout = setTimeout(() => {
      this.element.requestSubmit()
    }, this.delayValue)
  }

  complete() {
    this.toggleSpinner(false)
  }

  toggleSpinner(visible) {
    if (!this.hasSpinnerTarget) return
    this.spinnerTarget.hidden = !visible
  }
}
```

뷰에서는 `data-controller="search"`를 폼에 연결하고, Turbo 이벤트인 `turbo:submit-end`를 액션으로 받아 스피너를 숨깁니다.

```erb
<%# app/views/issues/index.html.erb %>
<%= form_with url: issues_path, method: :get,
              data: {
                controller: "search",
                search_delay_value: 250,
                turbo_frame: "issues_list",
                turbo_action: "advance",
                action: "turbo:submit-end->search#complete"
              } do |form| %>
  <%= form.search_field :q,
        value: params[:q],
        placeholder: "이슈 제목 검색...",
        data: { search_target: "input", action: "input->search#submit" } %>
  <span data-search-target="spinner" hidden>검색 중...</span>
<% end %>

<%= turbo_frame_tag "issues_list" do %>
  <%= render @issues %>
<% end %>
```

`data-turbo-action="advance"`를 추가하면 프레임 검색 시 브라우저 주소창 URL도 `?q=키워드`로 갱신되어 새로고침과 뒤로 가기가 자연스럽게 동작합니다.

### 실전 예제 2: 클립보드 복사 컨트롤러

```javascript
// app/javascript/controllers/clipboard_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["source", "button"]
  static values = { copiedText: { type: String, default: "복사됨!" } }

  async copy() {
    const text = this.sourceTarget.value ?? this.sourceTarget.textContent.trim()
    await navigator.clipboard.writeText(text)

    const original = this.buttonTarget.textContent
    this.buttonTarget.textContent = this.copiedTextValue

    setTimeout(() => {
      this.buttonTarget.textContent = original
    }, 1500)
  }
}
```

```erb
<div data-controller="clipboard">
  <code data-clipboard-target="source">git clone https://example.com/repo.git</code>
  <button type="button"
          data-clipboard-target="button"
          data-action="click->clipboard#copy">
    복사
  </button>
</div>
```

---

## 8.6 자주 하는 실수와 베스트 프랙티스

1. **`disconnect()`에서 타이머·이벤트 리스너 정리**: Turbo Drive는 페이지를 캐싱하고 DOM을 교체합니다. `setTimeout`, `setInterval`, `window` 이벤트 리스너를 등록했다면 반드시 `disconnect()`에서 해제해야 메모리 누수를 막을 수 있습니다.
2. **HTML 상태를 `requestSubmit()`으로 서버에 맡기기**: `form.submit()`은 `submit` 이벤트를 발생시키지 않아 Turbo가 가로채지 못합니다. 항상 `this.element.requestSubmit()`을 사용하세요.
3. **큰 JS 로직을 한 컨트롤러에 몰아넣지 않기**: Stimulus 컨트롤러는 작고 재사용 가능한 단위(`clipboard`, `modal`, `dropdown`, `auto-submit`)로 설계해야 여러 뷰에서 조합하기 쉽습니다.
4. **응답 코드 규칙 지키기**: 유효성 검증 실패 시 `422 Unprocessable Entity`, 성공 후 리다이렉트 시 `303 See Other`(Rails `redirect_to` 기본 처리)를 유지하세요.
5. **점진적 향상(Progressive Enhancement) 고려**: Turbo Stream 요청이 실패하거나 일반 HTML 요청으로 들어와도 `format.html` 폴백이 동작하도록 작성합니다.

---

## 요약

- **Hotwire**는 JSON 대신 HTML을 전송해 SPA급 사용자 경험을 제공하는 Rails 8의 기본 프론트엔드 전략입니다.
- **Turbo Drive**는 링크·폼을 `fetch`로 가로채 `<body>`를 교체하며, Turbo 8의 `morph` 옵션으로 변경된 DOM만 부드럽게 갱신할 수 있습니다.
- **Turbo Frames**는 페이지 내 독립 영역(인라인 편집, 지연 로딩 위젯)을 같은 ID의 프레임으로 교체합니다.
- **Turbo Streams**는 `append`, `prepend`, `replace`, `update`, `remove` 액션으로 한 번의 응답에 여러 DOM 위치를 동시에 갱신합니다.
- **Stimulus**는 `targets`, `actions`, `values` 규약으로 HTML에 작고 선언적인 클라이언트 동작을 연결합니다.

## 연습문제

1. 이슈 목록 화면에서 각 이슈 카드의 "완료 처리" 버튼을 클릭했을 때 `PATCH /issues/:id` 요청이 발생하고, Turbo Stream으로 해당 카드의 상태 배지와 상단 "완료된 이슈 수" 카운터가 동시에 갱신되도록 구현하세요.
2. Stimulus를 사용해 댓글 입력창(`textarea`)의 현재 글자 수를 실시간으로 표시하고, 500자를 초과하면 등록 버튼을 비활성화하는 `character-count` 컨트롤러를 작성하세요.
3. `dashboards/show.html.erb`에 지연 로딩 Turbo Frame(`loading: :lazy`)을 배치해 "최근 활동 로그" 섹션을 비동기로 불러오게 만들고, 로딩 중 안내 문구를 표시하세요.
4. Stimulus의 `search` 컨트롤러에서 사용자가 `Escape` 키를 누르면 검색어를 지우고 전체 목록을 다시 불러오는 액션을 추가해 보세요.

[◀ 이전: 7장. Active Record 쿼리 심화와 성능 최적화](ch07-ActiveRecord쿼리심화와성능최적화.md) | [📖 목차](00-목차.md) | [다음: 9장. 폼과 Strong Parameters ▶](ch09-폼과StrongParameters.md)
