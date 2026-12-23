# 15장. 실시간 통신: Action Cable과 Solid Cable

[◀ 이전: 14장. 파일 업로드: Active Storage와 Action Mailer](ch14-파일업로드_ActiveStorage와ActionMailer.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트: Minitest와 RSpec 실전 ▶](ch16-테스트_Minitest와RSpec실전.md)

팀 협업 이슈 트래커에서 다른 팀원이 방금 댓글을 달았는데 내가 새로고침(F5)을 눌러야 보인다면 답답할 것이다. 실시간 댓글 반영, 상태 변경 알림, 공동 작업 중 "입력 중..." 표시 같은 기능은 **WebSocket** 기반의 양방향 통신이 필요하다.

Rails는 오래전부터 **Action Cable**로 WebSocket을 내장 지원해 왔으며, Rails 8.0에서는 **Solid Cable**을 기본 운영 어댑터로 채택해 Redis 없이도 여러 웹 프로세스/서버 간에 실시간 메시지를 브로드캐스팅할 수 있게 했다.

---

## 15.1 실시간 통신 방식 비교

| 방식 | 통신 방향 | 장점 | 적합한 사례 |
|---|---|---|---|
| **HTTP Polling** | 단방향(주기 요청) | 구현 단순, 모든 프록시 호환 | 지연이 수 초~수 분이어도 되는 배치 상태 조회 |
| **SSE (Server-Sent Events)** | 서버 → 클라이언트 | HTTP 표준, 자동 재연결, 가벼움 | 단방향 알림 피드, 진행률 스트림 |
| **WebSocket (Action Cable)** | **양방향 지속 연결** | 저지연, 클라이언트→서버 즉시 전송 | 실시간 댓글, 채팅, 타이핑 인디케이터, 공동 편집 |

---

## 15.2 Action Cable 핵심 아키텍처와 Solid Cable

Action Cable은 네 가지 핵심 개념으로 구성된다.

- **Connection**: WebSocket TCP 연결 1개. 여기서 사용자 인증(`identified_by :current_user`)을 수행한다.
- **Channel**: 논리적인 구독 단위(예: `IssueChannel`, `ProjectChannel`). 컨트롤러와 유사하다.
- **Stream**: 특정 모델이나 문자열 키 단위의 브로드캐스트 통로(`stream_for @issue`).
- **Pub/Sub Adapter**: 서버 프로세스 간에 메시지를 전파하는 계층. Rails 8 운영 기본값은 **Solid Cable**이다.

```mermaid
flowchart LR
    A["사용자 A 브라우저"] <-->|"WebSocket"| P1["Puma 프로세스 1"]
    B["사용자 B 브라우저"] <-->|"WebSocket"| P2["Puma 프로세스 2"]
    P1 -->|"INSERT broadcast"| SC[("Solid Cable DB<br/>solid_cable_messages")]
    SC -->|"0.1s polling"| P1
    SC -->|"0.1s polling"| P2
```

### Solid Cable 설정

```bash
bundle add solid_cable
bin/rails solid_cable:install
```

`config/database.yml`에 전용 `cable` 데이터베이스를 지정한다.

```yaml
# config/database.yml (운영 환경 예시)
production:
  primary:
    <<: *default
    database: storage/production.sqlite3
  cable:
    <<: *default
    database: storage/production_cable.sqlite3
    migrations_paths: db/cable_migrate
```

`config/cable.yml`에서 어댑터와 폴링 간격, 메시지 보존 시간을 설정한다.

```yaml
# config/cable.yml
development:
  adapter: async

test:
  adapter: test

production:
  adapter: solid_cable
  connects_to:
    database:
      writing: cable
  polling_interval: 0.1.seconds
  message_retention: 1.day
```

- `polling_interval`: 각 Puma 프로세스가 새 브로드캐스트 메시지를 확인하는 간격(기본 `0.1.seconds` = 100ms).
- `message_retention`: 전달 완료된 임시 메시지를 DB에 보관하는 기간(기본 `1.day`). 자동으로 정리되므로 테이블이 무한정 커지지 않는다.

---

## 15.3 WebSocket 연결 인증 (`ApplicationCable::Connection`)

일반 HTTP 컨트롤러와 달리 Action Cable 연결은 `before_action :authenticate_user!`가 자동으로 실행되지 않는다. `ApplicationCable::Connection`에서 Rails 8 인증 세션 쿠키를 직접 검증해야 한다.

```ruby
# app/channels/application_cable/connection.rb
module ApplicationCable
  class Connection < ActionCable::Connection::Base
    identified_by :current_user

    def connect
      set_current_user || reject_unauthorized_connection
    end

    private

    def set_current_user
      if (session = Session.find_by(id: cookies.signed[:session_id]))
        self.current_user = session.user
      end
    end
  end
end
```

인증되지 않은 클라이언트가 WebSocket 연결을 시도하면 `reject_unauthorized_connection`이 즉시 핸드셰이크를 거부한다.

---

## 15.4 채널 구현과 권한 검증

특정 이슈를 보고 있는 팀원들에게 실시간 상태 변경과 "입력 중..." 이벤트를 전달하는 `IssueChannel`을 작성해 보자.

```bash
bin/rails generate channel Issue
```

```ruby
# app/channels/issue_channel.rb
class IssueChannel < ApplicationCable::Channel
  def subscribed
    issue = Issue.find_by(id: params[:issue_id])

    if issue && current_user.member_of?(issue.project)
      @issue = issue
      stream_for @issue
    else
      reject
    end
  end

  def unsubscribed
    stop_all_streams
  end

  # 클라이언트에서 perform("typing", { typing: true }) 호출 시 실행
  def typing(data)
    return unless @issue

    IssueChannel.broadcast_to(
      @issue,
      {
        type: "typing",
        user_id: current_user.id,
        user_name: current_user.name,
        typing: ActiveModel::Type::Boolean.new.cast(data["typing"])
      }
    )
  end
end
```

서버의 모델이나 잡에서 브로드캐스트할 때는 `broadcast_to`를 호출한다.

```ruby
# app/models/comment.rb
class Comment < ApplicationRecord
  belongs_to :issue
  belongs_to :author, class_name: "User"

  after_create_commit :broadcast_created

  private

  def broadcast_created
    IssueChannel.broadcast_to(
      issue,
      {
        type: "comment_created",
        comment_id: id,
        author_name: author.name,
        body: body,
        created_at: created_at.iso8601
      }
    )
  end
end
```

> [!WARNING]
> **채널 인가(Authorization) 누락 주의**
> `subscribed`에서 `Issue.find(params[:issue_id])`만 하고 멤버십 검증 없이 `stream_for`를 열어 주면, 다른 팀의 비공개 이슈 ID를 추측한 사용자가 실시간 메시지를 구독할 수 있다. 반드시 `current_user.member_of?(issue.project)` 같은 권한 확인 후 통과하지 못하면 `reject`하라.

---

## 15.5 Stimulus와 Action Cable 클라이언트 연동

프런트엔드에서는 `@rails/actioncable`의 `createConsumer()`를 Stimulus 컨트롤러 안에서 구독하고, 컨트롤러가 DOM에서 제거될 때(`disconnect()`) 반드시 구독을 해제해 메모리 누수를 막는다.

```javascript
// app/javascript/controllers/issue_presence_controller.js
import { Controller } from "@hotwired/stimulus"
import { createConsumer } from "@rails/actioncable"

export default class extends Controller {
  static values = { issueId: Number, currentUserId: Number }
  static targets = ["typingIndicator"]

  connect() {
    this.consumer = createConsumer()
    this.subscription = this.consumer.subscriptions.create(
      { channel: "IssueChannel", issue_id: this.issueIdValue },
      {
        received: (data) => this.handleMessage(data)
      }
    )
  }

  disconnect() {
    if (this.subscription) {
      this.subscription.unsubscribe()
    }
    if (this.consumer) {
      this.consumer.disconnect()
    }
  }

  notifyTyping() {
    clearTimeout(this.typingTimeout)
    this.subscription.perform("typing", { typing: true })

    this.typingTimeout = setTimeout(() => {
      this.subscription.perform("typing", { typing: false })
    }, 1500)
  }

  handleMessage(data) {
    if (data.type !== "typing" || data.user_id === this.currentUserIdValue) return

    if (data.typing) {
      this.typingIndicatorTarget.textContent = `${data.user_name}님이 입력 중...`
      this.typingIndicatorTarget.classList.remove("hidden")
    } else {
      this.typingIndicatorTarget.classList.add("hidden")
    }
  }
}
```

```erb
<%# app/views/issues/show.html.erb %>
<div data-controller="issue-presence"
     data-issue-presence-issue-id-value="<%= @issue.id %>"
     data-issue-presence-current-user-id-value="<%= Current.user.id %>">
  <p data-issue-presence-target="typingIndicator"
     class="text-sm text-gray-500 hidden"></p>

  <%= form_with model: [@issue, Comment.new] do |f| %>
    <%= f.text_area :body,
                    data: { action: "input->issue-presence#notifyTyping" },
                    placeholder: "댓글을 입력하세요..." %>
    <%= f.submit "등록" %>
  <% end %>
</div>
```

---

## 15.6 Turbo Streams vs 직접 작성한 Action Cable 채널

Rails 8에서는 많은 실시간 UI 갱신을 **Hotwire Turbo Streams**(`broadcast_append_to`)만으로 훨씬 간단하게 구현할 수 있다(8장 참고). 둘의 선택 기준은 명확하다.

- **Turbo Streams 사용 권장**: 새 댓글 HTML 추가, 이슈 상태 배지 교체, 알림 목록 카운트 갱신처럼 **서버가 렌더링한 HTML을 DOM에 그대로 반영**하는 경우.
- **Action Cable 직접 구현 권장**: 타이핑 인디케이터, 실시간 마우스 커서, 온라인 접속 상태(Presence), JSON 이벤트 기반 커스텀 캔버스·차트 업데이트처럼 **DB에 저장하지 않는 휘발성 신호나 가벼운 JSON 양방향 메시지**를 주고받는 경우.

---

## 15.7 운영 배포 시 체크리스트

1. **Origin 검증**: 운영 환경에서는 `config.action_cable.allowed_request_origins`를 명시해 신뢰할 수 없는 외부 도메인의 WebSocket 연결을 차단한다.
   ```ruby
   # config/environments/production.rb
   config.action_cable.allowed_request_origins = ["https://app.example.com"]
   ```
2. **프록시 WebSocket 헤더**: Kamal 2의 기본 프록시(`kamal-proxy`)와 `Thruster`는 WebSocket 업그레이드를 기본 지원한다. 별도의 Nginx를 앞에 둔다면 `proxy_set_header Upgrade $http_upgrade;`와 `proxy_set_header Connection "upgrade";`를 설정한다.
3. **커넥션 및 스레드 관리**: 장시간 유지되는 WebSocket 연결은 이벤트 루프로 다뤄지지만, 채널 액션 내부에서 무거운 DB 쿼리를 실행하면 워커 스레드를 점유하므로 무거운 작업은 Solid Queue(`perform_later`)로 넘긴다.

---

## 요약

- **Action Cable**은 Connection(인증), Channel(인가·액션), Stream(브로드캐스트 통로) 구조로 WebSocket을 추상화한다.
- **Solid Cable**은 DB 폴링(`polling_interval: 0.1.seconds`)으로 Redis 없이도 멀티 프로세스 환경에서 실시간 메시지를 전파한다.
- `ApplicationCable::Connection`에서 세션 쿠키를 검증하고, 각 채널의 `subscribed`에서 반드시 접근 권한을 확인한다.
- HTML 조각 갱신은 Turbo Streams로, 가벼운 휘발성 JSON 이벤트(타이핑 표시 등)는 Action Cable + Stimulus로 역할에 맞게 분리한다.

## 연습문제

1. `ProjectChannel`을 생성하여 해당 프로젝트 멤버만 구독할 수 있도록 인가 로직을 작성하고, 프로젝트 내 이슈 상태가 바뀔 때마다 JSON 메시지를 브로드캐스트하라.
2. `issue_presence_controller.js`를 확장하여 여러 사용자가 동시에 입력 중일 때 `Set`으로 사용자 목록을 관리해 `"김개발님 외 1명이 입력 중..."`처럼 표시하도록 개선하라.
3. `test/channels/issue_channel_test.rb`에서 프로젝트 멤버는 구독에 성공(`assert subscription.confirmed?`)하고, 비멤버는 거부(`assert subscription.rejected?`)되는 테스트를 작성하라.
4. Rails 8 Solid Trifecta(Solid Queue, Solid Cache, Solid Cable)를 한 프로젝트에서 함께 운영할 때 `config/database.yml`의 4개 DB(`primary`, `queue`, `cache`, `cable`)가 각각 어떤 책임을 가지는지 표로 정리해 보라.

[◀ 이전: 14장. 파일 업로드: Active Storage와 Action Mailer](ch14-파일업로드_ActiveStorage와ActionMailer.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트: Minitest와 RSpec 실전 ▶](ch16-테스트_Minitest와RSpec실전.md)
