# 16장. 테스트: Minitest와 RSpec 실전

[◀ 이전: 15장. 실시간 통신: Action Cable과 Solid Cable](ch15-실시간통신_ActionCable과SolidCable.md) | [📖 목차](00-목차.md) | [다음: 17장. 보안 하드닝과 Kamal 2 배포 ▶](ch17-보안하드닝과Kamal2배포.md)

Rails는 "테스트는 선택이 아니라 개발의 일부"라는 철학을 초기 버전부터 강조해 왔습니다. `rails new` 명령으로 프로젝트를 생성하는 순간부터 `test/` 디렉터리와 Minitest 기반의 테스트 환경이 기본으로 준비됩니다. 한편 실무 팀에서는 표현력이 풍부한 DSL을 제공하는 RSpec과 FactoryBot 조합도 매우 널리 사용됩니다.

이 장에서는 Rails 8.0과 Ruby 3.3+ 환경에서 **Minitest**(기본 내장)와 **RSpec**(실무 인기 대안) 두 진영의 핵심 패턴을 모두 익힙니다. 모델·요청(통합)·시스템(E2E)·비동기 작업·메일러·채널 테스트는 물론, 병렬 실행과 GitHub Actions CI 자동화까지 실전에 바로 투입할 수 있는 수준으로 정리합니다.

---

## 1. 테스트 피라미드와 Rails 8 테스트 전략

테스트를 무작정 많이 작성하면 실행 시간이 느려지고 유지보수 비용이 급증합니다. 신뢰도와 속도 사이의 균형을 잡기 위해 **테스트 피라미드** 관점에서 계층별 비중을 설계하는 것이 중요합니다.

```mermaid
flowchart TD
    E2E["시스템 테스트 (System Tests)\n브라우저 + Hotwire + 자극(Stimulus) 흐름\n비중: 5~10%"]
    INT["통합 / 요청 테스트 (Integration / Request Tests)\nHTTP 요청·응답·인증·인가·Turbo Stream\n비중: 20~30%"]
    UNIT["단위 테스트 (Model / Service / Job / Mailer)\n유효성 검증·스코프·비즈니스 로직\n비중: 60~70%"]

    UNIT --> INT --> E2E
```

| 테스트 계층 | Minitest 위치 | RSpec 위치 | 속도 | 검증 대상 |
| :--- | :--- | :--- | :--- | :--- |
| 모델(단위) | `test/models/` | `spec/models/` | 매우 빠름 | 유효성 검증, 연관관계, 스코프, 도메인 메서드 |
| 서비스/폼 객체 | `test/services/` | `spec/services/` | 매우 빠름 | 순수 비즈니스 로직, 외부 API 래퍼(모킹) |
| 작업(Job) | `test/jobs/` | `spec/jobs/` | 빠름 | Solid Queue 큐잉, 재시도, 실행 결과 |
| 메일러 | `test/mailers/` | `spec/mailers/` | 빠름 | 수신자, 제목, 본문, 첨부파일, 프리뷰 |
| 채널 | `test/channels/` | `spec/channels/` | 빠름 | 구독 성공/거절, 브로드캐스트 |
| 요청(통합) | `test/controllers/` | `spec/requests/` | 보통 | 라우팅, 인증/인가, HTTP 상태코드, JSON/Turbo 응답 |
| 시스템(E2E) | `test/system/` | `spec/system/` | 느림 | 실제 브라우저(Chromium) 기반 핵심 사용자 시나리오 |

> [!TIP]
> Rails 5 이후 `ActionController::TestCase` 대신 HTTP 스택 전체를 통과하는 **`ActionDispatch::IntegrationTest`**(통합/요청 테스트)가 권장됩니다. `bin/rails generate controller`나 `scaffold`가 생성하는 기본 테스트도 이미 `IntegrationTest`를 상속합니다.

---

## 2. Minitest 실전: Rails 8 기본 테스트 마스터하기

### 2.1 `test_helper.rb`와 병렬 테스트

Rails 8의 `test/test_helper.rb`는 멀티코어 CPU를 활용하는 **병렬 테스트**와 Fixture 전체 로딩을 기본 활성화합니다.

```ruby
# test/test_helper.rb
ENV["RAILS_ENV"] ||= "test"
require_relative "../config/environment"
require "rails/test_help"

module ActiveSupport
  class TestCase
    # CPU 코어 수만큼 워커 프로세스를 띄워 병렬 실행
    parallelize(workers: :number_of_processors)

    # test/fixtures/*.yml의 모든 픽스처를 알파벳 순으로 로드
    fixtures :all

    # 공통 헬퍼 메서드: Rails 8 내장 인증 세션 로그인 헬퍼
    def sign_in_as(user, password: "password123!")
      post session_url, params: { email_address: user.email_address, password: password }
      assert_response :redirect
    end
  end
end
```

> [!NOTE]
> 병렬 실행 중 특정 테스트에서만 데이터베이스 데드락이나 외부 리소스 충돌이 발생하면 `PARALLEL_WORKERS=1 bin/rails test`로 단일 프로세스 디버깅을 수행할 수 있습니다.

### 2.2 픽스처(Fixtures) 설계

YAML 기반 픽스처는 데이터베이스에 빠르게 레코드를 적재하며, 연관관계를 이름으로 참조할 수 있습니다.

```yaml
# test/fixtures/users.yml
admin:
  email_address: admin@issueflow.example
  password_digest: <%= BCrypt::Password.create("password123!") %>
  name: 관리자
  role: admin

member:
  email_address: member@issueflow.example
  password_digest: <%= BCrypt::Password.create("password123!") %>
  name: 김개발
  role: member
```

```yaml
# test/fixtures/issues.yml
open_bug:
  title: 로그인 버튼 클릭 시 무반응
  status: open
  priority: high
  project: main_app
  author: member
  assignee: admin

closed_feature:
  title: 다크 모드 토글 추가
  status: closed
  priority: low
  project: main_app
  author: admin
```

### 2.3 모델 테스트

모델 테스트는 경계값, 유효성 검증 실패 케이스, 스코프 결과, 상태 전이 로직에 집중합니다.

```ruby
# test/models/issue_test.rb
require "test_helper"

class IssueTest < ActiveSupport::TestCase
  test "유효한 속성이면 저장에 성공한다" do
    issue = Issue.new(
      title: "결제 웹훅 타임아웃",
      status: :open,
      priority: :high,
      project: projects(:main_app),
      author: users(:member)
    )
    assert issue.valid?, issue.errors.full_messages.to_sentence
  end

  test "제목이 비어 있으면 유효하지 않다" do
    issue = issues(:open_bug)
    issue.title = "   "

    assert_not issue.valid?
    assert_includes issue.errors[:title], "can't be blank"
  end

  test "open_only 스코프는 열린 이슈만 반환한다" do
    results = Issue.open_only

    assert_includes results, issues(:open_bug)
    assert_not_includes results, issues(:closed_feature)
  end

  test "이슈를 종료하면 closed_at 타임스탬프가 기록된다" do
    issue = issues(:open_bug)
    assert_nil issue.closed_at

    freeze_time do
      issue.close!
      assert issue.closed?
      assert_equal Time.current, issue.closed_at
    end
  end
end
```

`freeze_time`과 `travel_to`는 `ActiveSupport::Testing::TimeHelpers`가 기본 제공하므로 시간 의존 로직을 결정적(deterministic)으로 검증할 수 있습니다.

### 2.4 통합(컨트롤러/요청) 테스트

HTML 응답뿐만 아니라 **Turbo Stream** 응답, JSON API 응답, 리다이렉트, 권한 거부(`403`/`404`)까지 통합 테스트로 검증합니다.

```ruby
# test/controllers/issues_controller_test.rb
require "test_helper"

class IssuesControllerTest < ActionDispatch::IntegrationTest
  setup do
    @member = users(:member)
    @issue = issues(:open_bug)
  end

  test "비로그인 사용자는 이슈 목록 접근 시 로그인 페이지로 리다이렉트된다" do
    get issues_url
    assert_redirected_to new_session_url
  end

  test "로그인 사용자는 이슈 목록을 조회할 수 있다" do
    sign_in_as(@member)
    get issues_url

    assert_response :success
    assert_select "h1", text: /이슈/
  end

  test "유효한 파라미터로 Turbo Stream 이슈를 생성한다" do
    sign_in_as(@member)

    assert_difference("Issue.count", 1) do
      post issues_url,
        params: { issue: { title: "실시간 알림 테스트", priority: "medium", project_id: projects(:main_app).id } },
        as: :turbo_stream
    end

    assert_response :success
    assert_equal "text/vnd.turbo-stream.html", response.media_type
    assert_match "turbo-stream", response.body
  end

  test "유효하지 않은 파라미터는 422 Unprocessable Entity를 반환한다" do
    sign_in_as(@member)

    assert_no_difference("Issue.count") do
      post issues_url, params: { issue: { title: "" } }
    end

    assert_response :unprocessable_entity
  end
end
```

### 2.5 Active Job, Action Mailer, Action Cable 테스트

Rails는 비동기 계층을 테스트하기 위한 전용 Assertion 헬퍼를 내장하고 있습니다.

```ruby
# test/jobs/issue_digest_job_test.rb
require "test_helper"

class IssueDigestJobTest < ActiveJob::TestCase
  test "요약 이메일 작업을 기본 큐에 등록한다" do
    assert_enqueued_with(job: IssueDigestJob, queue: "default", args: [users(:admin).id]) do
      IssueDigestJob.perform_later(users(:admin).id)
    end
  end

  test "실행 시 다이제스트 메일을 발송한다" do
    assert_emails 1 do
      IssueDigestJob.perform_now(users(:admin).id)
    end
  end
end
```

```ruby
# test/mailers/issue_mailer_test.rb
require "test_helper"

class IssueMailerTest < ActionMailer::TestCase
  test "assigned 메일은 담당자와 이슈 제목을 포함한다" do
    issue = issues(:open_bug)
    email = IssueMailer.assigned(issue)

    assert_emails 1 do
      email.deliver_now
    end

    assert_equal [issue.assignee.email_address], email.to
    assert_match issue.title, email.subject
    assert_match issue.title, email.html_part.body.to_s
  end
end
```

```ruby
# test/channels/project_channel_test.rb
require "test_helper"

class ProjectChannelTest < ActionCable::Channel::TestCase
  test "소속 프로젝트 채널을 정상 구독한다" do
    stub_connection current_user: users(:member)
    subscribe project_id: projects(:main_app).id

    assert subscription.confirmed?
    assert_has_stream_for projects(:main_app)
  end
end
```

### 2.6 시스템 테스트 (Capybara + Headless Chrome)

Hotwire(Turbo Frame, Turbo Stream, Stimulus) 기반 UI는 실제 브라우저 환경에서 검증해야 신뢰도가 높습니다.

```ruby
# test/application_system_test_case.rb
require "test_helper"

class ApplicationSystemTestCase < ActionDispatch::SystemTestCase
  driven_by :selenium, using: :headless_chrome, screen_size: [1400, 1400]
end
```

```ruby
# test/system/issues_test.rb
require "application_system_test_case"

class IssuesTest < ApplicationSystemTestCase
  test "이슈를 생성하고 댓글을 실시간으로 추가한다" do
    visit new_session_url
    fill_in "이메일", with: users(:member).email_address
    fill_in "비밀번호", with: "password123!"
    click_on "로그인"

    visit issues_url
    click_on "새 이슈"

    fill_in "제목", with: "시스템 테스트 이슈"
    select "높음", from: "우선순위"
    click_on "등록"

    assert_text "시스템 테스트 이슈"

    fill_in "댓글 내용", with: "확인했습니다."
    click_on "댓글 작성"

    assert_text "확인했습니다."
  end
end
```

자주 쓰는 Minitest 실행 명령은 다음과 같습니다.

```bash
# 전체 테스트(시스템 테스트 제외)
bin/rails test

# 특정 파일 또는 라인 번호 지정 실행
bin/rails test test/models/issue_test.rb
bin/rails test test/controllers/issues_controller_test.rb:24

# 시스템 테스트만 실행
bin/rails test:system

# 병렬 실행 및 시드 고정 재현
bin/rails test TESTOPTS="--seed=42105"
```

---

## 3. RSpec 실전: FactoryBot과 BDD 스타일 테스트

### 3.1 설치 및 초기 설정

RSpec은 행동 주도 개발(BDD) 스타일의 가독성과 풍부한 Matcher 생태계를 제공합니다.

```ruby
# Gemfile
group :development, :test do
  gem "rspec-rails", "~> 7.1"
  gem "factory_bot_rails"
  gem "faker"
end

group :test do
  gem "shoulda-matchers", "~> 6.0"
  gem "webmock"
  gem "simplecov", require: false
end
```

```bash
bundle install
bin/rails generate rspec:install
```

`spec/rails_helper.rb`에 FactoryBot 문법과 Shoulda Matchers, SimpleCov를 연결합니다.

```ruby
# spec/rails_helper.rb (핵심 발췌)
require "simplecov"
SimpleCov.start "rails" do
  add_filter "/spec/"
  add_filter "/config/"
end

RSpec.configure do |config|
  config.include FactoryBot::Syntax::Methods
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!
end

Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :rspec
    with.library :rails
  end
end
```

### 3.2 FactoryBot 팩토리와 Trait 설계

Fixtures가 정적 데이터라면, **FactoryBot**은 테스트마다 필요한 최소한의 속성과 변형(`trait`)을 동적으로 조합합니다.

```ruby
# spec/factories/users.rb
FactoryBot.define do
  factory :user do
    sequence(:email_address) { |n| "user#{n}@issueflow.example" }
    name { Faker::Name.name }
    password { "password123!" }
    role { :member }

    trait :admin do
      role { :admin }
    end
  end
end
```

```ruby
# spec/factories/issues.rb
FactoryBot.define do
  factory :issue do
    title { Faker::Lorem.sentence(word_count: 4) }
    description { Faker::Lorem.paragraph }
    status { :open }
    priority { :medium }
    association :project
    association :author, factory: :user

    trait :urgent do
      priority { :high }
    end

    trait :closed do
      status { :closed }
      closed_at { Time.current }
    end
  end
end
```

> [!WARNING]
> 불필요하게 `create`를 남발하면 DB INSERT가 누적되어 테스트가 느려집니다. DB 저장이 필요 없는 순수 유효성 검증이나 단위 테스트에서는 `build` 또는 `build_stubbed`를 적극 사용하세요.

### 3.3 RSpec Request Spec과 Model Spec 예제

```ruby
# spec/models/issue_spec.rb
require "rails_helper"

RSpec.describe Issue, type: :model do
  describe "연관관계" do
    it { is_expected.to belong_to(:project) }
    it { is_expected.to belong_to(:author).class_name("User") }
    it { is_expected.to have_many(:comments).dependent(:destroy) }
  end

  describe "유효성 검증" do
    it { is_expected.to validate_presence_of(:title) }
    it { is_expected.to validate_length_of(:title).is_at_most(120) }
  end

  describe "#close!" do
    it "상태를 closed로 바꾸고 종료 시각을 기록한다" do
      issue = create(:issue)
      issue.close!

      expect(issue.reload).to be_closed
      expect(issue.closed_at).to be_present
    end
  end
end
```

```ruby
# spec/requests/api/v1/issues_spec.rb
require "rails_helper"

RSpec.describe "API::V1::Issues", type: :request do
  let(:user) { create(:user) }
  let(:project) { create(:project) }
  let(:headers) { { "Authorization" => "Bearer #{user.api_token}" } }

  describe "GET /api/v1/issues" do
    it "JSON 목록과 200 OK를 반환한다" do
      create_list(:issue, 2, project: project, author: user)

      get "/api/v1/issues", headers: headers

      expect(response).to have_http_status(:ok)
      body = response.parsed_body
      expect(body.size).to eq(2)
    end
  end

  describe "POST /api/v1/issues" do
    it "필수 파라미터 누락 시 422를 반환한다" do
      post "/api/v1/issues", params: { issue: { title: "" } }, headers: headers

      expect(response).to have_http_status(:unprocessable_entity)
      expect(response.parsed_body["errors"]).to be_present
    end
  end
end
```

---

## 4. 외부 API 모킹(WebMock)과 테스트 데이터 관리

실제 결제 API, Slack 웹훅, 이메일 서버에 테스트 요청을 보내면 느리고 불안정하며 과금이 발생할 수 있습니다. `WebMock`으로 외부 HTTP 호출을 차단하고 스텁 응답을 반환합니다.

```ruby
# test/test_helper.rb 또는 spec/spec_helper.rb
require "webmock/minitest" # RSpec이면 require "webmock/rspec"
WebMock.disable_net_connect!(allow_localhost: true)
```

```ruby
# WebMock 스텁 예제 (RSpec)
it "Slack 웹훅 알림을 전송한다" do
  stub = stub_request(:post, "https://hooks.slack.com/services/TEST")
    .with(body: hash_including(text: "긴급 이슈 발생"))
    .to_return(status: 200, body: "ok")

  SlackNotifier.notify("긴급 이슈 발생")

  expect(stub).to have_been_requested.once
end
```

---

## 5. GitHub Actions CI 파이프라인 구축

로컬에서 통과하더라도 팀원 머지 전에 자동 검증이 돌아야 품질이 유지됩니다. Rails 8 `rails new`는 기본 `.github/workflows/ci.yml`을 생성해 주며, 아래와 같이 보안 스캔·린트·테스트를 묶어 운영합니다.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [ main ]

jobs:
  scan_ruby:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
      - name: Brakeman 정적 보안 분석
        run: bin/brakeman --no-pager
      - name: RuboCop 코드 스타일 검사
        run: bin/rubocop -f github

  test:
    runs-on: ubuntu-latest
    env:
      RAILS_ENV: test
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
      - name: 테스트 실행
        run: bin/rails db:test:prepare test
```

> [!TIP]
> CI에서 시스템 테스트(`test:system`)까지 실행할 때는 실패 스크린샷(`tmp/screenshots/`)을 `actions/upload-artifact`로 업로드해 두면 헤드리스 브라우저 실패 원인을 훨씬 빠르게 파악할 수 있습니다.

---

## 6. 흔한 실수와 모범 사례

1. **구현 세부 사항을 과하게 테스트하지 마세요.** 프라이빗 메서드를 `send`로 호출하기보다 공개 인터페이스와 결과 상태(DB 변화, HTTP 응답, 브로드캐스트)를 검증하세요.
2. **비결정적(Flaky) 테스트를 방치하지 마세요.** `sleep` 대신 Capybara의 자동 대기 Assertion(`assert_text`, `expect(page).to have_content`)과 `freeze_time`을 사용하세요.
3. **Minitest vs RSpec 선택 기준**: 소규모·빠른 Rails 관례 중심 팀이라면 설정 부담이 없는 Minitest가 유리하고, 복잡한 도메인·풍부한 문서화 스타일과 API 스펙을 중시한다면 RSpec + FactoryBot이 강점을 발휘합니다.
4. **커버리지 숫자보다 핵심 경로 우선**: 100% 커버리지를 쫓기보다 인증/인가, 결제/정산, 상태 전이, 데이터 무결성 경로를 먼저 탄탄하게 지키세요.

---

## 요약

- 테스트 피라미드에 따라 단위(모델/서비스) → 통합(요청) → 시스템(E2E) 순으로 균형 있게 테스트를 배치합니다.
- Rails 8 기본 **Minitest**는 병렬 실행, YAML 픽스처, `IntegrationTest`, `ActiveJob::TestCase`, `ActionMailer::TestCase`, `ActionCable::Channel::TestCase`, Capybara 시스템 테스트를 모두 내장합니다.
- **RSpec**은 `factory_bot_rails`, `shoulda-matchers`, `simplecov`와 결합해 가독성 높은 BDD 스타일 스펙을 작성할 수 있습니다.
- `WebMock`으로 외부 HTTP 의존성을 격리하고, GitHub Actions CI에서 `brakeman`, `rubocop`, `bin/rails test`를 자동 실행합니다.

---

## 연습문제

1. `Issue` 모델에 `priority`가 `high`일 때 `due_date`가 필수라는 유효성 검증을 추가하고, Minitest 또는 RSpec으로 경계값 테스트를 작성하세요.
2. `IssuesController#update` 액션에 대해 **작성자 본인만 수정 가능하고 타인은 `403 Forbidden`을 받는** 통합(Request) 테스트를 작성하세요.
3. `IssueDigestJob`이 실패 시 재시도 설정(`retry_on`)을 갖도록 구현하고, `perform_enqueued_jobs`를 활용해 메일 발송 여부를 검증하세요.
4. `.github/workflows/ci.yml`에 `bundle exec rspec`(또는 `bin/rails test:system`) 단계와 실패 스크린샷 아티팩트 업로드 단계를 추가해 보세요.

[◀ 이전: 15장. 실시간 통신: Action Cable과 Solid Cable](ch15-실시간통신_ActionCable과SolidCable.md) | [📖 목차](00-목차.md) | [다음: 17장. 보안 하드닝과 Kamal 2 배포 ▶](ch17-보안하드닝과Kamal2배포.md)
