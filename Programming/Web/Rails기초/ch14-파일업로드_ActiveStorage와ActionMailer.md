# 14장. 파일 업로드: Active Storage와 Action Mailer

[◀ 이전: 13장. 캐싱: Solid Cache와 프래그먼트 캐시](ch13-캐싱_SolidCache와프래그먼트캐시.md) | [📖 목차](00-목차.md) | [다음: 15장. 실시간 통신: Action Cable과 Solid Cable ▶](ch15-실시간통신_ActionCable과SolidCable.md)

실무 웹 애플리케이션은 텍스트 데이터만 다루지 않는다. 이슈 트래커만 해도 버그 재현 스크린샷, 로그 첨부파일, 사용자 프로필 아바타를 저장하고 보여 줘야 하며, 상태 변경 알림이나 초대 링크를 이메일로 발송해야 한다.

이 장에서는 Rails 내장 표준인 **Active Storage**로 파일 업로드·이미지 변형·클라우드 스토리지 연동을 구현하고, **Action Mailer**와 Solid Queue를 결합해 비동기 이메일을 안정적으로 발송하는 방법을 다룬다.

---

## 14.1 Active Storage 설치와 아키텍처

Active Storage는 로컬 디스크, AWS S3, Cloudflare R2, Google Cloud Storage 같은 다양한 스토리지 서비스를 동일한 모델 API로 다룰 수 있게 해 준다.

```bash
# Active Storage 마이그레이션 생성 및 적용
bin/rails active_storage:install
bin/rails db:migrate
```

설치하면 다음 세 개의 테이블이 생성된다.

| 테이블 | 역할 |
|---|---|
| `active_storage_blobs` | 업로드된 원본 파일의 메타데이터(`key`, `filename`, `content_type`, `byte_size`, `checksum`, `service_name`) |
| `active_storage_attachments` | 모델 레코드와 Blob을 다형성(Polymorphic)으로 연결(`record_type`, `record_id`, `name`, `blob_id`) |
| `active_storage_variant_records` | 리사이즈·포맷 변환된 이미지 변형(Variant) 캐시 정보 |

### 스토리지 서비스 설정 (`config/storage.yml`)

```yaml
# config/storage.yml
local:
  service: Disk
  root: <%= Rails.root.join("storage") %>

test:
  service: Disk
  root: <%= Rails.root.join("tmp/storage") %>

cloudflare_r2:
  service: S3
  endpoint: <%= Rails.application.credentials.dig(:r2, :endpoint) %>
  access_key_id: <%= Rails.application.credentials.dig(:r2, :access_key_id) %>
  secret_access_key: <%= Rails.application.credentials.dig(:r2, :secret_access_key) %>
  region: auto
  bucket: <%= Rails.application.credentials.dig(:r2, :bucket) %>
  force_path_style: false
```

```ruby
# config/environments/production.rb
config.active_storage.service = :cloudflare_r2
```

---

## 14.2 모델 연동, 유효성 검증, 이미지 변형

`has_one_attached`와 `has_many_attached`로 모델에 첨부파일을 선언한다. 이미지 리사이징을 사용하려면 `Gemfile`의 `image_processing` 젬 주석을 해제하고 시스템에 `libvips`를 설치해 두어야 한다.

```ruby
# app/models/user.rb
class User < ApplicationRecord
  has_one_attached :avatar do |attachable|
    attachable.variant :thumb, resize_to_fill: [96, 96], preprocessed: true
    attachable.variant :medium, resize_to_fill: [256, 256]
  end

  validate :acceptable_avatar

  private

  def acceptable_avatar
    return unless avatar.attached?

    unless avatar.blob.byte_size <= 5.megabytes
      errors.add(:avatar, "파일 크기는 5MB 이하여야 합니다.")
    end

    acceptable_types = %w[image/jpeg image/png image/webp]
    unless acceptable_types.include?(avatar.blob.content_type)
      errors.add(:avatar, "JPEG, PNG, WebP 이미지 형식만 허용됩니다.")
    end
  end
end
```

```ruby
# app/models/issue.rb
class Issue < ApplicationRecord
  has_many_attached :attachments
end
```

컨트롤러에서는 Strong Parameters로 첨부파일을 허용한다.

```ruby
# app/controllers/issues_controller.rb
def issue_params
  params.expect(issue: [:title, :description, :status, attachments: []])
end
```

뷰에서는 `url_for` 또는 변형(`variant`) 헬퍼로 이미지와 다운로드 링크를 출력한다.

```erb
<%# 아바타 표시 %>
<% if current_user.avatar.attached? %>
  <%= image_tag current_user.avatar.variant(:thumb),
                alt: current_user.name,
                class: "rounded-full w-10 h-10 object-cover" %>
<% end %>

<%# 첨부파일 목록 및 안전한 다운로드 링크 %>
<ul class="space-y-1">
  <% @issue.attachments.each do |file| %>
    <li>
      <%= link_to file.filename,
                  rails_blob_path(file, disposition: "attachment"),
                  class: "underline text-blue-600" %>
      <span class="text-sm text-gray-500">
        (<%= number_to_human_size(file.byte_size) %>)
      </span>
    </li>
  <% end %>
</ul>
```

> [!IMPORTANT]
> **파일 제공 시 보안 원칙**
> 사용자가 업로드한 임의의 파일(특히 HTML, SVG 등)을 브라우저에서 인라인(`inline`)으로 열면 예상치 못한 스크립트가 같은 도메인 컨텍스트에서 실행될 수 있다. 신뢰할 수 없는 첨부파일은 `disposition: "attachment"`로 내려받게 하고, 이미지 허용 목록에 `image/svg+xml`을 무분별하게 포함하지 마라.

---

## 14.3 직접 업로드(Direct Uploads)

대용량 파일이 Rails 애플리케이션 서버(Puma)를 거쳐 S3/R2로 올라가면 웹 스레드가 오랫동안 점유되고 대역폭 비용이 두 배로 든다. Active Storage의 **Direct Uploads**를 켜면 브라우저가 Rails에서 서명된 URL만 발급받은 뒤 클라우드 스토리지로 파일을 직접 전송한다.

```erb
<%# app/views/issues/_form.html.erb %>
<%= form_with model: @issue do |form| %>
  <%= form.label :attachments, "첨부파일" %>
  <%= form.file_field :attachments,
                      multiple: true,
                      direct_upload: true,
                      accept: "image/png,image/jpeg,image/webp,application/pdf" %>
  <%= form.submit "저장" %>
<% end %>
```

클라우드 스토리지(S3/R2) 버킷의 CORS 설정에서 애플리케이션 도메인의 `PUT` 요청과 `Content-Type`, `Content-MD5` 헤더를 허용해야 정상 동작한다.

---

## 14.4 N+1 방지와 첨부파일 조회 최적화

이슈 목록 페이지에서 각 이슈의 첨부파일을 순회할 때 `with_attached_attachments` 스코프를 사용하면 N+1 쿼리를 깔끔하게 제거할 수 있다.

```ruby
# 나쁜 예: 이슈 50개당 attachments + blobs 쿼리가 반복 발생
@issues = @project.issues.limit(50)

# 좋은 예: 첨부파일과 블롭 메타데이터를 미리 eager load
@issues = @project.issues.with_attached_attachments.limit(50)
```

---

## 14.5 Action Mailer로 이메일 발송하기

Action Mailer는 컨트롤러와 매우 비슷한 구조(클래스 = 컨트롤러, 메서드 = 액션, ERB = 뷰)로 이메일을 작성한다.

```bash
# 메일러 생성
bin/rails generate mailer IssueMailer assigned status_changed daily_digest
```

```ruby
# app/mailers/application_mailer.rb
class ApplicationMailer < ActionMailer::Base
  default from: email_address_with_name("noreply@example.com", "IssueFlow 알림")
  layout "mailer"
end
```

```ruby
# app/mailers/issue_mailer.rb
class IssueMailer < ApplicationMailer
  def assigned(issue, assignee)
    @issue = issue
    @assignee = assignee
    @url = issue_url(@issue)

    mail(
      to: @assignee.email_address,
      subject: "[#{@issue.project.key}] 새 이슈가 할당되었습니다: #{@issue.title}"
    )
  end

  def status_changed(issue)
    @issue = issue
    @url = issue_url(@issue)

    # 첨부파일을 이메일에도 함께 첨부할 경우 예시
    if @issue.attachments.attached?
      first_file = @issue.attachments.first
      attachments[first_file.filename.to_s] = first_file.download
    end

    mail(
      to: @issue.reporter.email_address,
      subject: "[#{@issue.project.key}] 이슈 상태 변경 (#{@issue.status})"
    )
  end
end
```

### HTML / 텍스트 멀티파트 템플릿

스팸 필터 통과율과 접근성을 높이려면 HTML 뷰와 평문 텍스트 뷰를 함께 제공한다.

```erb
<%# app/views/issue_mailer/assigned.html.erb %>
<h2>새 이슈가 할당되었습니다</h2>
<p>안녕하세요, <strong><%= @assignee.name %></strong>님.</p>
<p>
  <strong><%= @issue.title %></strong> 이슈의 담당자로 지정되었습니다.
</p>
<p>
  <%= link_to "이슈 상세 보기", @url %>
</p>
```

```erb
<%# app/views/issue_mailer/assigned.text.erb %>
안녕하세요, <%= @assignee.name %>님.

"<%= @issue.title %>" 이슈의 담당자로 지정되었습니다.
아래 링크에서 내용을 확인하세요:
<%= @url %>
```

---

## 14.6 비동기 발송, 프리뷰, 운영 SMTP 설정

이메일 발송은 외부 SMTP 서버와의 네트워크 통신이 포함되므로 항상 Active Job(Solid Queue)을 통해 비동기로 발송한다.

```ruby
# 권장: Solid Queue 백그라운드 워커에서 발송
IssueMailer.assigned(@issue, @assignee).deliver_later

# 지양: 현재 HTTP 요청 스레드를 블로킹
# IssueMailer.assigned(@issue, @assignee).deliver_now
```

개발 환경에서는 메일러 프리뷰 기능으로 실제 메일을 보내지 않고 브라우저에서 레이아웃을 즉시 점검할 수 있다.

```ruby
# test/mailers/previews/issue_mailer_preview.rb
class IssueMailerPreview < ActionMailer::Preview
  def assigned
    issue = Issue.first || Issue.new(id: 1, title: "로그인 버튼 정렬 오류")
    user = User.first || User.new(name: "김개발", email_address: "dev@example.com")
    IssueMailer.assigned(issue, user)
  end
end
```

브라우저에서 `http://localhost:3000/rails/mailers/issue_mailer/assigned`에 접속하면 HTML과 텍스트 버전을 전환하며 확인할 수 있다.

운영 환경에서는 SMTP(Resend, Postmark, Amazon SES 등)와 링크 생성용 호스트를 반드시 지정한다.

```ruby
# config/environments/production.rb
config.action_mailer.default_url_options = { host: "app.example.com", protocol: "https" }
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address: Rails.application.credentials.dig(:smtp, :address),
  port: 587,
  user_name: Rails.application.credentials.dig(:smtp, :user_name),
  password: Rails.application.credentials.dig(:smtp, :password),
  authentication: :plain,
  enable_starttls_auto: true
}
```

---

## 요약

- **Active Storage**는 `blobs`, `attachments`, `variant_records` 3개 테이블로 파일 메타데이터와 다형성 연결을 관리한다.
- 이미지 리사이징은 `variant`와 `preprocessed: true`를 활용하고, 업로드 파일은 크기·MIME 타입을 엄격히 검증한다.
- 클라우드 환경에서는 `direct_upload: true`로 Rails 서버 부하를 줄이고, 목록 조회 시 `with_attached_*`로 N+1을 방지한다.
- **Action Mailer**는 HTML/텍스트 멀티파트 템플릿을 작성하고 `deliver_later`로 Solid Queue에서 비동기 발송한다.

## 연습문제

1. `Issue` 모델에 `attachments` 첨부파일 개수(최대 5개)와 개별 파일 크기(최대 10MB)를 제한하는 커스텀 유효성 검증 메서드를 추가하라.
2. `User#avatar`에 `:small`(48x48) 변형을 추가하고, `app/views/shared/_navbar.html.erb`에서 아바타가 없는 사용자에게는 기본 이니셜 배지를 표시하도록 구현하라.
3. `IssueMailer#comment_added` 메일러 액션과 HTML/텍스트 템플릿, 그리고 메일러 프리뷰를 작성하고 브라우저에서 확인하라.
4. `test/mailers/issue_mailer_test.rb`에서 `assert_emails 1`을 사용해 `deliver_now` 호출 시 수신자, 제목, 본문 링크가 올바르게 생성되는지 검증하라.

[◀ 이전: 13장. 캐싱: Solid Cache와 프래그먼트 캐시](ch13-캐싱_SolidCache와프래그먼트캐시.md) | [📖 목차](00-목차.md) | [다음: 15장. 실시간 통신: Action Cable과 Solid Cable ▶](ch15-실시간통신_ActionCable과SolidCable.md)
