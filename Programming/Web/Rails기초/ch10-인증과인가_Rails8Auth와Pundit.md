# 10장. 인증과 인가: Rails 8 Auth와 Pundit

[◀ 이전: 9장. 폼과 Strong Parameters](ch09-폼과StrongParameters.md) | [📖 목차](00-목차.md) | [다음: 11장. Rails API 모드와 직렬화 ▶](ch11-RailsAPI모드와직렬화.md)

웹 애플리케이션 보안의 두 기둥은 **인증(Authentication)**과 **인가(Authorization)**입니다.

- **인증(AuthN)**: "당신은 누구인가?" — 로그인, 세션 유지, 로그아웃, 비밀번호 재설정
- **인가(AuthZ)**: "당신에게 이 작업을 수행할 권한이 있는가?" — 특정 이슈를 수정·삭제할 수 있는지, 다른 팀의 데이터를 볼 수 있는지 검증

Rails 8은 그동안 Devise 같은 외부 젬에 의존하던 영역을 정면으로 해결하기 위해 **내장 인증 생성기(`rails generate authentication`)**를 기본으로 제공합니다. 이 장에서는 Rails 8의 투명하고 가벼운 세션 기반 인증 코드를 해부하고, 인가 라이브러리인 **Pundit**으로 역할·소유권 기반 접근 제어를 깔끔하게 결합하는 실무 아키텍처를 익힙니다.

---

## 10.1 Rails 8 내장 인증 생성기 실행하기

Rails 8 프로젝트에서 다음 명령을 실행하면 `bcrypt` 젬을 활성화하고(필요 시 `Gemfile` 주석 해제 후 `bundle install`), 데이터베이스 기반 세션 인증 골격을 자동으로 생성합니다.

```bash
bin/rails generate authentication
bin/rails db:migrate
```

생성되는 주요 파일은 다음과 같습니다.

```text
app/
├── controllers/
│   ├── concerns/authentication.rb
│   ├── passwords_controller.rb
│   └── sessions_controller.rb
├── mailers/
│   └── passwords_mailer.rb
├── models/
│   ├── current.rb
│   ├── session.rb
│   └── user.rb
└── views/
    ├── passwords/
    ├── passwords_mailer/
    └── sessions/
```

마법처럼 숨겨진 엔진 내부를 뒤질 필요 없이, **모든 인증 코드가 내 앱의 `app/` 디렉터리에 평범한 Ruby 코드로 존재**합니다. 요구사항이 바뀌면 곧바로 파일을 열어 수정할 수 있는 것이 Rails 8 방식의 가장 큰 장점입니다.

### 생성되는 핵심 모델 해부

```ruby
# app/models/user.rb
class User < ApplicationRecord
  has_secure_password
  has_many :sessions, dependent: :destroy

  normalizes :email_address, with: ->(e) { e.strip.downcase }
end

# app/models/session.rb
class Session < ApplicationRecord
  belongs_to :user
end

# app/models/current.rb
class Current < ActiveSupport::CurrentAttributes
  attribute :session
  delegate :user, to: :session, allow_nil: true
end
```

주목할 포인트는 세 가지입니다.
1. **`has_secure_password`**: `bcrypt`로 비밀번호를 해싱해 `password_digest` 컬럼에 저장하고, `User.authenticate_by(email_address:, password:)` 같은 타이밍 공격 방어 메서드를 제공합니다.
2. **`normalizes`**: 이메일 앞뒤 공백을 제거하고 소문자로 정규화해 로그인 실패와 중복 가입을 방지합니다.
3. **`Current` (`ActiveSupport::CurrentAttributes`)**: 현재 요청(스레드/파이버) 동안만 유효한 전역 컨텍스트입니다. 모델·컨트롤러·뷰 어디서든 `Current.user`로 로그인한 사용자를 참조할 수 있으며 요청이 끝나면 자동으로 초기화됩니다.

---

## 10.2 `Authentication` Concern과 세션 동작 원리

`ApplicationController`는 생성된 `Authentication` 모듈을 기본으로 `include`합니다. 즉, **모든 컨트롤러는 기본적으로 로그인 필수(Deny by default)** 상태가 됩니다.

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Authentication
  allow_browser versions: :modern
end
```

핵심 메서드의 동작 흐름을 살펴봅니다.

```mermaid
sequenceDiagram
    participant C as 브라우저
    participant AC as Authentication Concern
    participant DB as sessions 테이블

    C->>AC: GET /issues (Cookie: session_id=서명된_ID)
    AC->>AC: cookies.signed[:session_id] 복호화·검증
    AC->>DB: Session.find_by(id: ...)
    alt 세션 존재
        DB-->>AC: Session 레코드 반환
        AC->>AC: Current.session = session
        AC-->>C: 200 OK (요청 처리)
    else 세션 없음
        AC->>AC: session[:return_to_after_authenticating] = request.url
        AC-->>C: 302 Redirect -> /session/new
    end
```

`SessionsController`에서는 Rails 8의 내장 **`rate_limit`**으로 무차별 대입(Brute-force) 공격까지 한 줄로 방어합니다.

```ruby
# app/controllers/sessions_controller.rb
class SessionsController < ApplicationController
  allow_unauthenticated_access only: %i[ new create ]
  rate_limit to: 10, within: 3.minutes, only: :create,
             with: -> { redirect_to new_session_url, alert: "잠시 후 다시 시도해 주세요." }

  def new
  end

  def create
    if user = User.authenticate_by(params.permit(:email_address, :password))
      start_new_session_for user
      redirect_to after_authentication_url
    else
      redirect_to new_session_path, alert: "이메일 또는 비밀번호를 확인해 주세요."
    end
  end

  def destroy
    terminate_session
    redirect_to new_session_path
  end
end
```

로그인에 성공하면 `start_new_session_for`가 `sessions` 테이블에 IP 주소와 User-Agent를 기록한 레코드를 만들고, `httponly: true, same_site: :lax` 옵션이 붙은 **서명된 영구 쿠키(`cookies.signed.permanent[:session_id]`)**를 발급합니다. DB에 세션이 저장되므로 관리자가 특정 기기를 즉시 강제 로그아웃(`user.sessions.destroy_all`)시킬 수도 있습니다.

> [!NOTE]
> 공개 페이지(홈 화면, 소개 페이지, 회원가입 등)에서는 컨트롤러 상단에 `allow_unauthenticated_access only: %i[ index show ]`를 선언해 인증을 예외 처리하세요.

### 비밀번호 재설정 토큰 (`generates_token_for`)

별도 컬럼이나 토큰 테이블 없이도 Rails의 `generates_token_for`로 만료 시간이 있는 서명된 토큰을 만들 수 있습니다.

```ruby
# app/models/user.rb (Rails 내장 has_secure_password가 기본 제공)
user.password_reset_token # 기본 15분 만료, 비밀번호 변경 시 자동 무효화
User.find_by_password_reset_token!(params[:token])
```

### 회원가입(Registration) 추가하기

Rails 8 인증 생성기는 의도적으로 로그인·로그아웃·비밀번호 재설정만 생성합니다(사내 툴처럼 초대 기반 앱도 많기 때문입니다). 공개 회원가입이 필요하면 `RegistrationsController`를 직접 추가합니다.

```ruby
# app/controllers/registrations_controller.rb
class RegistrationsController < ApplicationController
  allow_unauthenticated_access only: %i[ new create ]

  def new
    @user = User.new
  end

  def create
    @user = User.new(registration_params)

    if @user.save
      start_new_session_for @user
      redirect_to root_path, notice: "환영합니다! 계정이 생성되었습니다."
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def registration_params
    params.expect(user: [ :name, :email_address, :password, :password_confirmation ])
  end
end
```

---

## 10.3 인증 방식 비교: Rails 8 Auth vs Devise vs JWT

| 기준 | Rails 8 내장 Auth | Devise | JWT (Stateless) |
| --- | --- | --- | --- |
| 코드 투명성 | 매우 높음 (앱 내 평범한 코드) | 낮음 (엔진 내부 추상화) | 구현에 따라 다름 |
| 즉시 로그아웃/세션 폐기 | 가능 (DB `sessions` 삭제) | 추가 설정 필요 | 어려움 (블랙리스트 별도 필요) |
| 소셜 로그인(OAuth) 등 | `omniauth` 직접 연동 | 생태계 풍부 | 직접 연동 |
| 적합한 환경 | 대부분의 풀스택 웹 앱 | 빠른 표준 기능 조합 | 순수 모바일/마이크로서비스 API |

---

## 10.4 Pundit으로 깔끔한 인가(Authorization) 설계하기

인증으로 `Current.user`를 확인했다면, 이제 **"이 사용자가 이 이슈를 수정·삭제해도 되는가?"**를 검사할 차례입니다. **Pundit**은 일반 Ruby 클래스(Policy) 하나에 모델별 권한 규칙을 모아두는 가장 인기 있는 Rails 인가 젬입니다.

### 설치 및 기본 설정

```bash
bundle add pundit
bin/rails generate pundit:install
```

`ApplicationController`에 `Pundit::Authorization`을 포함하고, Pundit이 `current_user` 대신 Rails 8의 `Current.user`를 쓰도록 `pundit_user`를 오버라이드합니다.

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Authentication
  include Pundit::Authorization

  rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized

  private

  def pundit_user
    Current.user
  end

  def user_not_authorized
    flash[:alert] = "이 작업을 수행할 권한이 없습니다."
    redirect_back_or_to root_path
  end
end
```

### Policy 작성: `IssuePolicy`

예를 들어 다음 규칙을 코드로 옮겨 봅시다.
- 모든 로그인 사용자는 같은 워크스페이스(팀)의 이슈 목록을 볼 수 있다.
- 이슈 수정·삭제는 **작성자 본인**이거나 **관리자(`admin?`)**만 가능하다.

```ruby
# app/policies/issue_policy.rb
class IssuePolicy < ApplicationPolicy
  def index?
    true
  end

  def show?
    same_workspace?
  end

  def create?
    same_workspace?
  end

  def update?
    owner_or_admin? && same_workspace?
  end

  def destroy?
    owner_or_admin? && same_workspace?
  end

  class Scope < ApplicationPolicy::Scope
    def resolve
      if user.admin?
        scope.where(workspace_id: user.workspace_id)
      else
        scope.where(workspace_id: user.workspace_id, archived: false)
      end
    end
  end

  private

  def same_workspace?
    record.workspace_id == user.workspace_id
  end

  def owner_or_admin?
    record.author_id == user.id || user.admin?
  end
end
```

### 컨트롤러와 뷰에서 적용하기

```ruby
# app/controllers/issues_controller.rb
class IssuesController < ApplicationController
  after_action :verify_authorized, except: :index
  after_action :verify_policy_scoped, only: :index

  def index
    @issues = policy_scope(Issue).order(created_at: :desc)
  end

  def show
    @issue = Issue.find(params.expect(:id))
    authorize @issue
  end

  def update
    @issue = Issue.find(params.expect(:id))
    authorize @issue

    if @issue.update(issue_params)
      redirect_to @issue, notice: "이슈가 수정되었습니다."
    else
      render :edit, status: :unprocessable_entity
    end
  end

  def destroy
    @issue = Issue.find(params.expect(:id))
    authorize @issue
    @issue.destroy!
    redirect_to issues_path, notice: "이슈가 삭제되었습니다."
  end
end
```

> [!IMPORTANT]
> `after_action :verify_authorized`와 `verify_policy_scoped`를 켜두면 개발자가 새 액션에서 실수로 `authorize`나 `policy_scope` 호출을 빠뜨렸을 때 즉시 예외를 발생시켜 **권한 누락 버그를 배포 전에 잡아낼 수 있습니다.**

뷰에서는 `policy(@issue).update?`로 버튼 노출 여부를 제어합니다.

```erb
<% if policy(@issue).update? %>
  <%= link_to "수정", edit_issue_path(@issue) %>
<% end %>

<% if policy(@issue).destroy? %>
  <%= button_to "삭제", issue_path(@issue), method: :delete %>
<% end %>
```

> [!CAUTION]
> 뷰에서 버튼을 숨기는 것은 **UX 개선**일 뿐 보안이 아닙니다. 공격자는 언제든 `PATCH /issues/42` 요청을 직접 보낼 수 있으므로, 반드시 컨트롤러 액션에서도 `authorize @issue`를 호출해야 합니다.

---

## 요약

- Rails 8 내장 인증 생성기(`bin/rails generate authentication`)는 `User`, `Session`, `Current`, `Authentication` concern을 투명한 Ruby 코드로 생성하며, 기본적으로 **모든 액션에 로그인을 요구**합니다.
- 서명된 `httponly` 쿠키와 DB `sessions` 테이블의 조합으로 안전한 세션 유지와 즉각적인 원격 로그아웃이 가능하며, `rate_limit`으로 로그인 무차별 대입 공격을 손쉽게 제한합니다.
- **Pundit**은 모델별 `Policy`와 `Scope` 클래스로 인가 규칙을 분리하고, `pundit_user`를 `Current.user`에 연결해 Rails 8 인증과 자연스럽게 결합됩니다.
- `verify_authorized` / `verify_policy_scoped` 안전망을 통해 권한 검사 누락을 사전에 방지하세요.

## 연습문제

1. 새 Rails 8 앱에서 `bin/rails generate authentication`을 실행하고, 마이그레이션 후 `RegistrationsController`를 추가해 회원가입 → 자동 로그인 → 로그아웃 흐름을 완성하세요.
2. 로그인한 사용자가 "내 활성 세션 목록" 페이지에서 접속한 IP·브라우저(User-Agent) 목록을 보고, 특정 기기의 세션을 개별 로그아웃시킬 수 있는 기능을 구현하세요.
3. `CommentPolicy`를 작성해 댓글 수정은 작성자 본인만, 댓글 삭제는 작성자 본인 또는 이슈 작성자(또는 관리자)만 가능하도록 규칙을 구현하세요.

[◀ 이전: 9장. 폼과 Strong Parameters](ch09-폼과StrongParameters.md) | [📖 목차](00-목차.md) | [다음: 11장. Rails API 모드와 직렬화 ▶](ch11-RailsAPI모드와직렬화.md)
