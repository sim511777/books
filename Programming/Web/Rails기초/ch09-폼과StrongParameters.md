# 9장. 폼과 Strong Parameters

[◀ 이전: 8장. Hotwire: Turbo와 Stimulus](ch08-Hotwire_Turbo와Stimulus.md) | [📖 목차](00-목차.md) | [다음: 10장. 인증과 인가: Rails 8 Auth와 Pundit ▶](ch10-인증과인가_Rails8Auth와Pundit.md)

웹 애플리케이션에서 사용자 입력을 가장 많이 받는 통로는 **폼(Form)**입니다. Rails는 모델의 상태(신규 생성 vs 수정), 라우팅 경로, HTTP 메서드, CSRF 토큰, 유효성 검증 오류를 하나의 일관된 인터페이스로 묶는 `form_with` 헬퍼를 제공합니다. 그리고 Rails 8에서는 기존의 `params.require(...).permit(...)`를 더 엄격하고 간결하게 개선한 **`params.expect`**가 표준으로 도입되었습니다.

이 장에서는 `form_with` 기반 폼 설계, 오류 메시지 표시, Rails 8 `params.expect`와 Strong Parameters의 내부 원리, 중첩 폼(`accepts_nested_attributes_for`), 그리고 복잡한 비즈니스 입력을 분리하는 **Form Object** 패턴을 다룹니다.

---

## 9.1 `form_with` 완벽 이해하기

Rails 5.1 이후 도입된 `form_with`는 예전의 `form_for`와 `form_tag`를 하나로 통합한 표준 폼 헬퍼입니다. Rails 8에서는 기본적으로 Turbo Drive와 함께 비동기 제출을 수행합니다.

### 모델 기반 폼 vs URL 기반 폼

```erb
<%# 1. 모델 기반 폼 (생성: POST /issues, 수정: PATCH /issues/:id 자동 결정) %>
<%= form_with model: @issue do |form| %>
  <div>
    <%= form.label :title, "제목" %>
    <%= form.text_field :title, required: true, autofocus: true %>
  </div>

  <div>
    <%= form.label :description, "상세 설명" %>
    <%= form.text_area :description, rows: 5 %>
  </div>

  <div>
    <%= form.label :status, "상태" %>
    <%= form.select :status, Issue.statuses.keys.map { |s| [s.humanize, s] } %>
  </div>

  <div>
    <%= form.label :due_date, "마감일" %>
    <%= form.date_field :due_date %>
  </div>

  <%= form.submit %>
<% end %>

<%# 2. 검색 등 모델이 없는 URL 기반 폼 %>
<%= form_with url: search_issues_path, method: :get do |form| %>
  <%= form.search_field :q, value: params[:q], placeholder: "검색어 입력" %>
  <%= form.submit "검색" %>
<% end %>
```

`model: @issue`를 넘겼을 때 Rails는 `@issue.persisted?`를 확인해 다음과 같이 HTML을 생성합니다.

- `@issue`가 새 레코드(`Issue.new`): `action="/issues"`, `method="post"`, 버튼 텍스트 `"Create Issue"`
- `@issue`가 기존 레코드(`Issue.find(42)`): `action="/issues/42"`, 숨겨진 `_method=patch` 필드 포함, 버튼 텍스트 `"Update Issue"`

### 자주 사용하는 폼 헬퍼

| 헬퍼 | 생성 HTML | 주요 용도 |
| --- | --- | --- |
| `form.text_field :name` | `<input type="text">` | 한 줄 텍스트 |
| `form.password_field :password` | `<input type="password">` | 비밀번호 |
| `form.email_field :email` | `<input type="email">` | 이메일 주소 |
| `form.number_field :budget, step: 1000` | `<input type="number">` | 숫자 입력 |
| `form.checkbox :published` | `<input type="checkbox">` + hidden `0` | 불리언 체크박스 |
| `form.collection_select :assignee_id, @users, :id, :name, include_blank: true` | `<select>` | 연관 모델 선택 |
| `form.collection_check_boxes :label_ids, @labels, :id, :name` | 다중 체크박스 | 다대다(has_many :through) 선택 |
| `form.file_field :attachments, multiple: true` | `<input type="file">` | 파일 업로드 (`enctype="multipart/form-data"` 자동 적용) |

> [!NOTE]
> Rails 7.2/8.0부터는 `form.checkbox`(밑줄 없는 별칭)가 추가되어 `form.check_box`와 동일하게 사용할 수 있습니다. 체크박스 헬퍼는 체크하지 않았을 때도 `0`을 서버로 보내도록 `hidden` 필드를 함께 생성하므로, 수정 시 기존 `true` 값을 `false`로 안정적으로 되돌릴 수 있습니다.

---

## 9.2 유효성 검증 오류 표시와 사용자 경험

컨트롤러에서 저장에 실패하면 `status: :unprocessable_entity`와 함께 폼을 다시 렌더링합니다.

```ruby
# app/controllers/issues_controller.rb
def create
  @issue = Issue.new(issue_params)

  if @issue.save
    redirect_to @issue, notice: "이슈가 생성되었습니다."
  else
    render :new, status: :unprocessable_entity
  end
end
```

폼 상단에는 공통 오류 파셜을 두고, 각 입력 필드 옆에도 인라인 오류를 보여주면 사용자가 무엇을 고쳐야 하는지 즉시 알 수 있습니다.

```erb
<%# app/views/shared/_form_errors.html.erb %>
<% if object.errors.any? %>
  <div class="alert alert-danger" role="alert">
    <h3><%= object.errors.count %>개의 오류가 발생했습니다:</h3>
    <ul>
      <% object.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
    </ul>
  </div>
<% end %>
```

```erb
<%# app/views/issues/_form.html.erb %>
<%= form_with model: issue do |form| %>
  <%= render "shared/form_errors", object: issue %>

  <div class="field">
    <%= form.label :title, "제목" %>
    <%= form.text_field :title,
          aria: { invalid: issue.errors[:title].any? } %>
    <% issue.errors.full_messages_for(:title).each do |msg| %>
      <p class="field-error"><%= msg %></p>
    <% end %>
  </div>

  <%= form.submit data: { turbo_submits_with: "저장 중..." } %>
<% end %>
```

`data: { turbo_submits_with: "저장 중..." }` 속성을 붙이면 폼 제출 중 버튼을 자동으로 비활성화하고 문구를 바꿔 **중복 제출(Double Submit)**을 손쉽게 예방합니다.

---

## 9.3 Strong Parameters와 Rails 8 `params.expect`

사용자가 보낸 HTTP 파라미터를 검증 없이 `Issue.create(params[:issue])`처럼 모델에 직접 넘기면 **대량 할당(Mass Assignment)** 취약점이 발생합니다. 공격자가 요청 본문에 `role=admin`이나 `project_id=999`를 몰래 끼워 넣어 권한을 상승시키거나 다른 사용자의 리소스를 수정할 수 있기 때문입니다.

### 기존 방식 vs Rails 8 `params.expect`

Rails 8은 기존 `params.require(...).permit(...)`의 미묘한 타입 혼동 버그(예: 해시를 기대했는데 문자열이나 배열이 들어와 `NoMethodError` 500 에러가 발생하는 문제)를 막기 위해 **`params.expect`**를 기본 권장 API로 도입했습니다.

```ruby
# 기존 방식 (Rails 4~7)
def issue_params
  params.require(:issue).permit(:title, :description, :status, label_ids: [])
end

# Rails 8 권장 방식
def issue_params
  params.expect(issue: [ :title, :description, :status, label_ids: [] ])
end
```

두 방식의 차이는 **비정상적인 입력이 들어왔을 때의 동작**에서 명확하게 드러납니다.

| 요청 파라미터 | `params.require(:issue).permit(:title)` | `params.expect(issue: [ :title ])` |
| --- | --- | --- |
| `{ issue: { title: "버그" } }` | `{ "title" => "버그" }` (허용) | `{ "title" => "버그" }` (허용) |
| `{ issue: { title: "버그", admin: true } }` | `{ "title" => "버그" }` (`admin` 제거) | `{ "title" => "버그" }` (`admin` 제거) |
| `{ issue: "문자열" }` | `NoMethodError` (**500**) | `ActionController::ParameterMissing` (**400**) |
| `{ issue: [{ title: "x" }] }` | `NoMethodError` (**500**) | `ActionController::ParameterMissing` (**400**) |
| `{}` (`issue` 키 누락) | `ParameterMissing` (400) | `ParameterMissing` (400) |

또한 배열 파라미터나 단일 스칼라 파라미터도 더 안전하게 받을 수 있습니다.

```ruby
# 단일 ID 추출 (숫자/문자열 스칼라만 허용)
issue_id = params.expect(:id)

# 해시 배열을 기대할 때 (이중 대괄호 [[ ... ]] 사용)
params.expect(issue: [ :title, tags_attributes: [[ :id, :name, :_destroy ]] ])
```

> [!TIP]
> 중첩 해시와 배열을 허용할 때는 `params.expect`가 **기대한 구조(shape)** 자체를 강제하므로, API 서버나 공개 폼에 들어오는 기형적인 JSON 페이로드로부터 500 에러를 원천 차단할 수 있습니다.

---

## 9.4 중첩 폼: `accepts_nested_attributes_for`

이슈를 생성하거나 수정할 때 체크리스트 항목(`ChecklistItem`)도 한 화면에서 함께 입력·삭제해야 하는 경우가 많습니다.

### 모델 설정

```ruby
# app/models/issue.rb
class Issue < ApplicationRecord
  has_many :checklist_items, dependent: :destroy

  accepts_nested_attributes_for :checklist_items,
    allow_destroy: true,
    reject_if: :all_blank
end
```

### 컨트롤러 설정

```ruby
# app/controllers/issues_controller.rb
def new
  @issue = Issue.new
  3.times { @issue.checklist_items.build }
end

private

def issue_params
  params.expect(
    issue: [
      :title,
      :description,
      checklist_items_attributes: [[ :id, :content, :completed, :_destroy ]]
    ]
  )
end
```

### 뷰에서 `fields_for` 사용

```erb
<%= form_with model: @issue do |form| %>
  <%# 이슈 기본 필드 ... %>

  <fieldset>
    <legend>체크리스트</legend>
    <%= form.fields_for :checklist_items do |item_form| %>
      <div class="nested-row">
        <%= item_form.text_field :content, placeholder: "할 일 입력" %>
        <%= item_form.checkbox :completed %>
        <%= item_form.label :completed, "완료" %>

        <% if item_form.object.persisted? %>
          <%= item_form.checkbox :_destroy %>
          <%= item_form.label :_destroy, "삭제" %>
        <% end %>
      </div>
    <% end %>
  </fieldset>

  <%= form.submit %>
<% end %>
```

> [!WARNING]
> 기존 자식 레코드를 수정·삭제할 때는 반드시 `checklist_items_attributes`에 `:id`와 `:_destroy`를 허용해야 합니다. `:id`가 빠지면 기존 항목을 수정하지 않고 새 레코드를 중복 생성하게 됩니다.

---

## 9.5 Form Object 패턴: 복잡한 입력 분리하기

하나의 폼이 여러 모델을 동시에 다루거나(예: 회원가입 시 `Workspace` + `User` + `Invitation` 동시 생성), DB 테이블과 1:1로 매핑되지 않는 입력(예: 대량 이메일 초대, 결제 요청)을 처리해야 한다면 모델에 가상 속성과 콜백을 덕지덕지 붙이지 말고 **Form Object**로 분리하세요.

Rails의 `ActiveModel::Model`과 `ActiveModel::Attributes`를 섞으면 `form_with`와 100% 호환되는 가벼운 객체를 만들 수 있습니다.

```ruby
# app/forms/workspace_signup_form.rb
class WorkspaceSignupForm
  include ActiveModel::Model
  include ActiveModel::Attributes

  attribute :workspace_name, :string
  attribute :owner_name, :string
  attribute :email, :string
  attribute :password, :string
  attribute :terms_accepted, :boolean, default: false

  validates :workspace_name, presence: true, length: { maximum: 50 }
  validates :owner_name, presence: true
  validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :password, presence: true, length: { minimum: 8 }
  validates :terms_accepted, acceptance: true

  attr_reader :workspace, :user

  def save
    return false unless valid?

    ActiveRecord::Base.transaction do
      @workspace = Workspace.create!(name: workspace_name)
      @user = @workspace.users.create!(
        name: owner_name,
        email_address: email,
        password: password,
        role: :owner
      )
    end

    true
  rescue ActiveRecord::RecordInvalid => e
    errors.add(:base, e.message)
    false
  end
end
```

컨트롤러가 한결 단순해집니다.

```ruby
# app/controllers/workspace_signups_controller.rb
class WorkspaceSignupsController < ApplicationController
  def new
    @form = WorkspaceSignupForm.new
  end

  def create
    @form = WorkspaceSignupForm.new(signup_params)

    if @form.save
      redirect_to root_path, notice: "워크스페이스가 생성되었습니다."
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def signup_params
    params.expect(
      workspace_signup_form: [
        :workspace_name, :owner_name, :email, :password, :terms_accepted
      ]
    )
  end
end
```

뷰에서도 모델과 똑같이 `form_with model: @form, url: workspace_signup_path`로 바로 사용할 수 있습니다.

---

## 9.6 CSRF 보호와 보안 주의사항

Rails는 모든 `POST`, `PATCH`, `PUT`, `DELETE` 요청에 대해 **CSRF(Cross-Site Request Forgery)** 토큰을 자동으로 검증합니다.

- `application.html.erb`의 `<%= csrf_meta_tags %>`가 메타 태그를 출력합니다.
- `form_with`는 `<input type="hidden" name="authenticity_token" value="...">`를 자동 삽입합니다.
- Turbo Drive의 `fetch` 요청은 메타 태그의 토큰을 `X-CSRF-Token` 헤더에 실어 보냅니다.

> [!CAUTION]
> CSRF 오류가 난다고 해서 컨트롤러에 `skip_before_action :verify_authenticity_token`을 습관적으로 추가하지 마세요. 외부 웹훅(Webhook) 엔드포인트처럼 서명 검증(HMAC)으로 대체하는 경우를 제외하면 보안 구멍이 됩니다.

또한 **화이트리스트에 권한 필드를 넣지 마세요.** 예를 들어 일반 사용자가 프로필을 수정하는 폼의 `params.expect`에 `:role`이나 `:admin`이 포함되는 순간, 브라우저 개발자 도구로 조작한 요청만으로 관리자 권한을 탈취할 수 있습니다.

---

## 요약

- `form_with`는 모델 상태에 따라 URL과 HTTP 메서드를 자동 결정하고 CSRF 토큰과 Turbo 연동을 처리합니다.
- 유효성 검증 실패 시에는 `status: :unprocessable_entity`(422)로 폼을 재렌더링하고, `data: { turbo_submits_with: ... }`로 중복 제출을 방지합니다.
- Rails 8의 **`params.expect`**는 허용 키뿐 아니라 파라미터의 타입과 구조까지 강제해 기형적 요청으로 인한 500 에러와 대량 할당 취약점을 동시에 차단합니다.
- 1:N 동시 편집은 `accepts_nested_attributes_for` + `fields_for`로, 여러 모델에 걸친 복잡한 입력은 `ActiveModel::Model` 기반의 **Form Object**로 분리하세요.

## 연습문제

1. `IssuesController`의 기존 `params.require(:issue).permit(...)` 코드를 Rails 8의 `params.expect` 문법으로 변환하고, `curl`로 `{"issue": "invalid"}`를 전송해 HTTP 400 응답이 반환되는지 확인하세요.
2. `Issue`와 `ChecklistItem`의 중첩 폼에 Stimulus 컨트롤러를 연동해 "항목 추가" 버튼을 누를 때마다 동적으로 입력 행이 추가되도록 구현해 보세요.
3. 사용자가 비밀번호를 변경할 때 현재 비밀번호 확인, 새 비밀번호, 새 비밀번호 확인을 검증하는 `PasswordChangeForm` Form Object를 작성하고 컨트롤러와 연결하세요.

[◀ 이전: 8장. Hotwire: Turbo와 Stimulus](ch08-Hotwire_Turbo와Stimulus.md) | [📖 목차](00-목차.md) | [다음: 10장. 인증과 인가: Rails 8 Auth와 Pundit ▶](ch10-인증과인가_Rails8Auth와Pundit.md)
