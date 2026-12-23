# 11장. Rails API 모드와 직렬화

[◀ 이전: 10장. 인증과 인가: Rails 8 Auth와 Pundit](ch10-인증과인가_Rails8Auth와Pundit.md) | [📖 목차](00-목차.md) | [다음: 12장. 비동기 작업: Active Job과 Solid Queue ▶](ch12-비동기작업_ActiveJob과SolidQueue.md)

모바일 앱(iOS/Android), 외부 파트너 연동, 혹은 별도 프론트엔드 클라이언트를 위한 백엔드가 필요할 때는 **Rails API 모드**가 강력한 선택지입니다. 또한 기존의 Hotwire 풀스택 웹 앱 안에 `/api/v1` 네임스페이스로 JSON API만 부분적으로 추가하는 **하이브리드 아키텍처**도 실무에서 매우 자주 쓰입니다.

이 장에서는 `ActionController::API`의 경량 구조, API 버전 관리, **Jbuilder**와 **Blueprinter** 기반 직렬화, 일관된 JSON 오류 응답, Bearer 토큰 인증, CORS 설정과 페이지네이션까지 실전 API 설계의 핵심을 다룹니다.

---

## 11.1 `ActionController::API`와 일반 모드의 차이

새 프로젝트를 API 전용으로 시작할 때는 `--api` 옵션을 붙입니다.

```bash
rails new issue_tracker_api --api -d postgresql
```

기존 풀스택 Rails 8 앱에 API를 함께 운영하려면 `Api::V1::BaseController`만 `ActionController::API`를 상속받도록 만들면 됩니다.

| 항목 | `ActionController::Base` (풀스택) | `ActionController::API` (API 모드) |
| --- | --- | --- |
| 기본 응답 | HTML 뷰, 레이아웃, ERB, Hotwire | JSON, XML 등 데이터 직렬화 |
| 미들웨어 | 세션, 쿠키, 플래시, CSRF, 애셋 포함 | 불필요한 브라우저 미들웨어 제거 (더 가볍고 빠름) |
| 헬퍼/뷰 | 기본 포함 | 최소한의 모듈만 포함 |
| CSRF 보호 | 기본 활성화 | 기본 비활성화 (토큰 인증 사용) |

---

## 11.2 API 버전 관리와 라우팅

외부 클라이언트가 사용하는 API는 하위 호환성이 생명입니다. 처음부터 URL 네임스페이스(`api/v1`)로 버전을 분리해 두면 향후 스펙이 크게 바뀔 때 `v2`를 안전하게 병행 운영할 수 있습니다.

```ruby
# config/routes.rb
Rails.application.routes.draw do
  namespace :api, defaults: { format: :json } do
    namespace :v1 do
      resources :issues, only: %i[ index show create update destroy ] do
        resources :comments, only: %i[ index create ]
      end
    end
  end
end
```

---

## 11.3 직렬화(Serialization): Jbuilder vs Blueprinter

모델 객체를 그대로 `render json: @issue`로 내보내면 내부 컬럼(`password_digest`, 민감한 내부 플래그 등)이 의도치 않게 노출되거나 응답 포맷이 DB 스키마에 강하게 결합됩니다. 반드시 **직렬화 계층**을 통해 외부에 노출할 필드와 구조를 명시적으로 제어하세요.

### 방법 1: Jbuilder (뷰 템플릿 스타일)

Rails의 전통적인 JSON 템플릿 엔진입니다. ERB처럼 `.json.jbuilder` 파일로 응답 구조를 조립합니다.

```ruby
# Gemfile
gem "jbuilder"
```

```ruby
# app/views/api/v1/issues/_issue.json.jbuilder
json.extract! issue, :id, :title, :status, :created_at, :updated_at
json.author do
  json.id issue.author.id
  json.name issue.author.name
end
json.url api_v1_issue_url(issue)
```

```ruby
# app/views/api/v1/issues/index.json.jbuilder
json.data @issues, partial: "api/v1/issues/issue", as: :issue
json.meta do
  json.total_count @total_count
  json.page @page
end
```

### 방법 2: Blueprinter (명시적 Ruby 클래스, 고속)

규모가 커지거나 성능이 중요한 API에서는 일반 Ruby 클래스로 직렬화 규칙을 선언하는 **Blueprinter**가 널리 쓰입니다. 뷰 렌더링 오버헤드가 없고, **View(normal/extended)** 기능으로 목록 응답과 상세 응답의 필드를 깔끔하게 나눌 수 있습니다.

```bash
bundle add blueprinter
```

```ruby
# app/blueprints/user_blueprint.rb
class UserBlueprint < Blueprinter::Base
  identifier :id
  fields :name
end

# app/blueprints/issue_blueprint.rb
class IssueBlueprint < Blueprinter::Base
  identifier :id
  fields :title, :status, :created_at

  association :author, blueprint: UserBlueprint

  field :comments_count do |issue|
    issue.comments.size
  end

  view :extended do
    fields :description, :due_date, :updated_at
    association :labels, blueprint: LabelBlueprint
  end
end
```

컨트롤러에서 사용하는 방식은 매우 간결합니다.

```ruby
# 목록 조회 (가벼운 기본 뷰)
render json: {
  data: IssueBlueprint.render_as_hash(@issues)
}

# 상세 조회 (상세 필드 포함한 extended 뷰)
render json: {
  data: IssueBlueprint.render_as_hash(@issue, view: :extended)
}
```

> [!TIP]
> 직렬화할 때는 반드시 컨트롤러에서 연관 데이터를 미리 로딩(`includes(:author, :labels)`)해야 N+1 쿼리를 막을 수 있습니다. 또한 `comments.count` 대신 `comments.size`나 `counter_cache` 컬럼을 사용하세요.

---

## 11.4 공통 베이스 컨트롤러: 인증과 일관된 오류 응답

모든 API 엔드포인트가 일관된 JSON 오류 형식과 토큰 인증을 공유하도록 `Api::V1::BaseController`를 설계합니다.

```ruby
# app/controllers/api/v1/base_controller.rb
module Api
  module V1
    class BaseController < ActionController::API
      include ActionController::HttpAuthentication::Token::ControllerMethods

      before_action :authenticate_api_token!

      rescue_from ActiveRecord::RecordNotFound do |e|
        render_error(code: "not_found", message: "리소스를 찾을 수 없습니다.", status: :not_found)
      end

      rescue_from ActionController::ParameterMissing do |e|
        render_error(code: "bad_request", message: e.message, status: :bad_request)
      end

      rescue_from ActiveRecord::RecordInvalid do |e|
        render_error(
          code: "validation_failed",
          message: "입력 값을 확인해 주세요.",
          details: e.record.errors.full_messages,
          status: :unprocessable_entity
        )
      end

      private

      def authenticate_api_token!
        authenticate_or_request_with_http_token do |token, _options|
          digest = Digest::SHA256.hexdigest(token)
          @current_api_user = User.find_by(api_token_digest: digest)
          @current_api_user.present?
        end
      end

      def current_api_user
        @current_api_user
      end

      def render_error(code:, message:, status:, details: nil)
        payload = { error: { code: code, message: message } }
        payload[:error][:details] = details if details.present?
        render json: payload, status: status
      end
    end
  end
end
```

> [!IMPORTANT]
> API 토큰 원본을 DB에 평문으로 저장하지 마세요. 비밀번호와 마찬가지로 SHA-256 해시(`api_token_digest`)로 저장하고 조회해야 DB 유출 시에도 토큰 남용을 막을 수 있습니다. 두 문자열을 직접 비교해야 할 때는 타이밍 공격 방지를 위해 `ActiveSupport::SecurityUtils.secure_compare`를 사용하세요.

---

## 11.5 CRUD 컨트롤러 구현과 페이지네이션

```ruby
# app/controllers/api/v1/issues_controller.rb
module Api
  module V1
    class IssuesController < BaseController
      before_action :set_issue, only: %i[ show update destroy ]

      def index
        page = [ params.fetch(:page, 1).to_i, 1 ].max
        per_page = params.fetch(:per_page, 20).to_i.clamp(1, 100)

        scope = current_api_user.workspace.issues.includes(:author).order(id: :desc)
        total = scope.count
        issues = scope.offset((page - 1) * per_page).limit(per_page)

        render json: {
          data: IssueBlueprint.render_as_hash(issues),
          meta: {
            page: page,
            per_page: per_page,
            total_count: total,
            total_pages: (total.to_f / per_page).ceil
          }
        }
      end

      def show
        render json: { data: IssueBlueprint.render_as_hash(@issue, view: :extended) }
      end

      def create
        issue = current_api_user.workspace.issues.new(issue_params.merge(author: current_api_user))
        issue.save!
        render json: { data: IssueBlueprint.render_as_hash(issue, view: :extended) },
               status: :created
      end

      def update
        @issue.update!(issue_params)
        render json: { data: IssueBlueprint.render_as_hash(@issue, view: :extended) }
      end

      def destroy
        @issue.destroy!
        head :no_content
      end

      private

      def set_issue
        @issue = current_api_user.workspace.issues.includes(:author, :labels).find(params.expect(:id))
      end

      def issue_params
        params.expect(issue: [ :title, :description, :status, :due_date ])
      end
    end
  end
end
```

### `curl`로 API 동작 확인하기

```bash
curl -s -X POST http://localhost:3000/api/v1/issues \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"issue":{"title":"로그인 버튼 정렬 오류","status":"open"}}'
```

응답 예시 (`HTTP 201 Created`):

```json
{
  "data": {
    "id": 108,
    "title": "로그인 버튼 정렬 오류",
    "status": "open",
    "description": null,
    "due_date": null,
    "author": {
      "id": 1,
      "name": "김민수"
    },
    "labels": [],
    "comments_count": 0,
    "created_at": "2026-12-23T12:15:04.123Z",
    "updated_at": "2026-12-23T12:15:04.123Z"
  }
}
```

검증 실패 시 응답 예시 (`HTTP 422 Unprocessable Entity`):

```json
{
  "error": {
    "code": "validation_failed",
    "message": "입력 값을 확인해 주세요.",
    "details": ["Title can't be blank"]
  }
}
```

---

## 11.6 CORS 설정 (`rack-cors`)

다른 도메인(예: `https://app.example.com`)의 브라우저 프론트엔드가 API를 호출하려면 CORS(Cross-Origin Resource Sharing) 헤더를 허용해야 합니다.

```ruby
# Gemfile
gem "rack-cors"
```

```ruby
# config/initializers/cors.rb
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins ENV.fetch("CORS_ALLOWED_ORIGINS", "http://localhost:5173").split(",")

    resource "/api/*",
      headers: :any,
      methods: %i[ get post put patch delete options head ],
      max_age: 600
  end
end
```

> [!WARNING]
> 운영 환경에서는 `origins "*"`를 피하고, 반드시 허용할 프론트엔드 도메인을 환경 변수로 명시하세요. 인증 쿠키나 자격 증명을 함께 주고받을 때 `origins "*"`와 `credentials: true` 조합은 브라우저에서 차단됩니다.

---

## 요약

- **`ActionController::API`**는 세션·쿠키·CSRF 등 브라우저 전용 미들웨어를 제거한 경량 컨트롤러로, API 전용 앱과 하이브리드 앱 모두에서 깔끔하게 사용할 수 있습니다.
- API는 `/api/v1`처럼 URL 네임스페이스로 버전을 분리해 하위 호환성을 지킵니다.
- **`render json: @model`** 대신 **Jbuilder**나 **Blueprinter**로 노출 필드를 명시적으로 정의하고, `includes`로 N+1 쿼리를 방지합니다.
- 공통 `BaseController`에서 Bearer 토큰 인증(해시 저장)과 `rescue_from` 기반의 통일된 JSON 오류 응답을 관리하고, `rack-cors`로 허용 도메인을 제한하세요.

## 연습문제

1. `User` 모델에 `regenerate_api_token!` 메서드를 추가해 `SecureRandom.hex(32)` 토큰을 발급하고, SHA-256 해시만 `api_token_digest` 컬럼에 저장한 뒤 원본 토큰을 한 번만 반환하도록 구현하세요.
2. `GET /api/v1/issues`에 `status` 필터링 파라미터(`?status=open`)와 `per_page` 최대값 제한(100)을 추가하고, `curl`로 응답 `meta` 필드를 확인하세요.
3. `Api::V1::CommentsController`를 만들어 `POST /api/v1/issues/:issue_id/comments` 요청으로 댓글을 생성하고, `CommentBlueprint`로 직렬화된 결과를 반환하세요.

[◀ 이전: 10장. 인증과 인가: Rails 8 Auth와 Pundit](ch10-인증과인가_Rails8Auth와Pundit.md) | [📖 목차](00-목차.md) | [다음: 12장. 비동기 작업: Active Job과 Solid Queue ▶](ch12-비동기작업_ActiveJob과SolidQueue.md)
