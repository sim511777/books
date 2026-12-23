# 12장. 비동기 작업: Active Job과 Solid Queue

[◀ 이전: 11장. Rails API 모드와 직렬화](ch11-RailsAPI모드와직렬화.md) | [📖 목차](00-목차.md) | [다음: 13장. 캐싱: Solid Cache와 프래그먼트 캐시 ▶](ch13-캐싱_SolidCache와프래그먼트캐시.md)

웹 애플리케이션이 처리해야 하는 모든 일을 HTTP 요청-응답 주기 안에서 끝내려 하면 사용자 경험은 금세 나빠진다. 이메일 발송, 외부 API 웹훅 호출, 대용량 CSV 리포트 생성, 이미지 후처리처럼 시간이 오래 걸리거나 일시적 실패가 잦은 작업은 백그라운드 워커로 넘겨야 한다.

Rails 8.0은 이 영역에서 큰 전환점을 만들었다. 과거에는 백그라운드 큐를 운영하려면 거의 필수적으로 Redis를 띄우고 Sidekiq이나 Resque를 붙여야 했지만, Rails 8.0의 **Solid Trifecta** 중 하나인 **Solid Queue**가 기본 백그라운드 어댑터로 탑재되면서 기존 관계형 데이터베이스(SQLite, PostgreSQL, MySQL)만으로 안정적인 비동기 작업 처리를 운영할 수 있게 되었다.

---

## 12.1 Active Job과 어댑터 추상화

**Active Job**은 다양한 큐 백엔드 위에서 동일한 인터페이스로 백그라운드 작업을 작성하게 해 주는 Rails의 추상화 계층이다.

- **일관된 API**: 개발자는 큐 엔진이 Solid Queue인지 Sidekiq인지 신경 쓰지 않고 `perform_later`, `wait`, `queue_as` 같은 동일한 메서드를 사용한다.
- **GlobalID 직렬화**: Active Record 객체 자체를 JSON으로 직렬화할 필요 없이, `gid://app/Issue/42` 형태의 GlobalID 문자열만 큐에 저장한다. 워커가 실행 시점에 DB에서 최신 레코드를 다시 조회한다.
- **Action Mailer / Active Storage 통합**: `deliver_later`, 이미지 변형 전처리(analyze/transform) 같은 Rails 내부 기능도 모두 Active Job 위에서 돌아간다.

```bash
# 새 잡 클래스 생성
bin/rails generate job IssueNotification
# 생성 파일:
#   app/jobs/issue_notification_job.rb
#   test/jobs/issue_notification_job_test.rb
```

---

## 12.2 Solid Queue 아키텍처와 동작 원리

Solid Queue는 별도의 인메모리 브로커 없이 데이터베이스 테이블과 `FOR UPDATE SKIP LOCKED` 잠금 메커니즘(PostgreSQL/MySQL) 또는 직렬화된 트랜잭션(SQLite)을 이용해 여러 워커가 같은 작업을 중복 실행하지 않도록 보장한다.

```mermaid
flowchart LR
    Web["웹 요청 (Puma)"] -->|"perform_later"| AJ["Active Job"]
    AJ -->|"INSERT"| DB[("Solid Queue DB<br/>solid_queue_jobs<br/>ready / scheduled / claimed")]
    DB --> Dispatch["Dispatcher<br/>(예약 작업 이동)"]
    DB --> Worker["Worker Pool<br/>(작업 실행)"]
    DB --> Sched["Scheduler<br/>(반복 작업 등록)"]
    Worker -->|"실패 시"| Failed["failed_executions<br/>(재시도/보관)"]
    Worker -->|"성공 시"| Done["완료 기록<br/>(finished_at)"]
```

Solid Queue의 핵심 프로세스 역할은 네 가지다.

| 구성 요소 | 역할 |
|---|---|
| **Supervisor** | 설정 파일(`config/queue.yml`)을 읽고 Worker, Dispatcher, Scheduler 프로세스를 감시·재시작한다. |
| **Worker** | `ready_executions` 테이블에서 실행 가능한 작업을 가져와(Claim) 실제 Ruby 코드를 실행한다. |
| **Dispatcher** | 미래 시점에 예약된 작업(`scheduled_executions`)의 시각이 도래하면 `ready_executions`로 이동시킨다. |
| **Scheduler** | `config/recurring.yml`에 정의된 크론 스케줄에 맞춰 반복 작업을 주기적으로 큐에 등록한다. |

> [!NOTE]
> **언제 Sidekiq 대신 Solid Queue를 선택할까?**
> 초당 수만 건 이상의 초고처리량 이벤트 스트림이나 Redis를 이미 다른 목적으로 깊게 운영 중인 환경이라면 Sidekiq이 여전히 유리하다. 반면 대부분의 SaaS 웹 앱, 스타트업 서비스, 중소규모 엔터프라이즈 환경에서는 Redis 인프라 비용과 장애 지점을 제거할 수 있는 Solid Queue가 운영 단순성 면에서 압도적이다.

---

## 12.3 설치 및 환경 설정

Rails 8.0으로 새 프로젝트를 생성하면 Solid Queue가 기본 포함되어 있다. 기존 앱에 수동으로 추가할 때는 다음 명령을 실행한다.

```bash
bundle add solid_queue
bin/rails solid_queue:install
```

설치가 끝나면 `config/database.yml`에 전용 `queue` 데이터베이스 구성을 분리해 두는 것이 모범 사례다. 주 애플리케이션 DB와 큐 폴링 트랜잭션을 분리하면 잠금 경합과 백업 부담을 줄일 수 있다.

```yaml
# config/database.yml (운영 환경 예시 - SQLite 기준)
production:
  primary:
    <<: *default
    database: storage/production.sqlite3
  queue:
    <<: *default
    database: storage/production_queue.sqlite3
    migrations_paths: db/queue_migrate
```

운영 환경에서 Solid Queue 어댑터를 활성화한다.

```ruby
# config/environments/production.rb
config.active_job.queue_adapter = :solid_queue
config.solid_queue.connects_to = { database: { writing: :queue } }
```

큐 워커의 스레드 수, 폴링 간격, 큐별 우선순위는 `config/queue.yml`에서 제어한다.

```yaml
# config/queue.yml
default: &default
  dispatchers:
    - polling_interval: 1
      batch_size: 500
  workers:
    - queues: "critical,mailers"
      threads: 3
      processes: <%= ENV.fetch("JOB_CONCURRENCY", 1) %>
      polling_interval: 0.1
    - queues: "*"
      threads: 5
      processes: <%= ENV.fetch("JOB_CONCURRENCY", 1) %>
      polling_interval: 0.5

development:
  <<: *default

production:
  <<: *default
```

### 단일 서버에서 Puma와 함께 실행하기

소규모 배포나 Kamal 2 단일 컨테이너 배포에서는 `config/puma.rb`에 플러그인을 한 줄 추가해 웹 서버 프로세스와 함께 Solid Queue Supervisor를 실행할 수 있다.

```ruby
# config/puma.rb
plugin :solid_queue if ENV["SOLID_QUEUE_IN_PUMA"]
```

반면 트래픽이 늘어나 워커를 웹 서버와 독립적으로 확장하고 싶다면 별도 컨테이너/프로세스로 실행한다.

```bash
# 독립 실행
bin/jobs
```

---

## 12.4 실전 Job 작성과 옵션 활용

이슈 트래커에서 이슈가 할당되었을 때 담당자에게 알림을 생성하고, 외부 웹훅(Slack 등)으로 메시지를 보내는 잡을 작성해 보자.

```ruby
# app/jobs/issue_notification_job.rb
class IssueNotificationJob < ApplicationJob
  queue_as :default

  # 네트워크 일시 오류는 지수 백오프로 최대 5회 재시도
  retry_on Net::OpenTimeout, Net::ReadTimeout, wait: :polynomially_longer, attempts: 5

  # 이미 삭제된 레코드는 재시도하지 않고 조용히 폐기
  discard_on ActiveJob::DeserializationError

  # 동일 이슈에 대한 중복 알림 동시 실행 제한 (Solid Queue 지원)
  limits_concurrency to: 1, key: ->(issue, event_type) { "#{issue.id}-#{event_type}" }

  def perform(issue, event_type)
    # 멱등성 확인: 이미 같은 이벤트 알림이 최근 발송되었다면 종료
    return if already_notified?(issue, event_type)

    issue.project.members.find_each do |member|
      next if member.id == issue.updated_by_id

      Notification.create!(
        user: member,
        issue: issue,
        event_type: event_type,
        message: "[#{issue.key}] #{issue.title}"
      )
    end

    IssueMailer.status_changed(issue).deliver_later if event_type == "status_changed"
  end

  private

  def already_notified?(issue, event_type)
    Notification.exists?(
      issue: issue,
      event_type: event_type,
      created_at: 10.seconds.ago..
    )
  end
end
```

### 잡 호출 방식

```ruby
# 즉시 큐에 등록
IssueNotificationJob.perform_later(@issue, "assigned")

# 지연 실행 (5분 뒤 실행)
IssueNotificationJob.set(wait: 5.minutes).perform_later(@issue, "reminder")

# 특정 큐와 우선순위로 오버라이드
IssueNotificationJob.set(queue: :critical, priority: 0).perform_later(@issue, "urgent")
```

> [!TIP]
> **트랜잭션 커밋 이후 안전하게 Enqueue하기**
> Rails 7.2/8.0에서는 `enqueue_after_transaction_commit` 옵션 덕분에 DB 트랜잭션 내부에서 `perform_later`를 호출해도 트랜잭션이 실제로 `COMMIT`된 뒤에야 큐에 기록된다. 덕분에 워커가 너무 빨리 실행되어 아직 커밋되지 않은 레코드를 `RecordNotFound`로 놓치는 classic 경쟁 조건(Race Condition)을 예방할 수 있다.

```ruby
# app/models/issue.rb
class Issue < ApplicationRecord
  after_create_commit :notify_created

  private

  def notify_created
    IssueNotificationJob.perform_later(self, "created")
  end
end
```

---

## 12.5 반복 작업(Recurring Jobs) 스케줄링

기존에는 리눅스 `cron`이나 `whenever`, `sidekiq-cron` 같은 외부 도구가 필요했지만, Solid Queue는 `config/recurring.yml` 파일 하나로 반복 작업을 내장 지원한다.

```yaml
# config/recurring.yml
production:
  clear_solid_queue_finished_jobs:
    command: "SolidQueue::Job.clear_finished_in_batches(sleep_between_batches: 0.3)"
    schedule: every hour at minute 12

  daily_issue_digest:
    class: DailyDigestJob
    queue: default
    args: ["morning"]
    schedule: every day at 9am

  stale_issue_cleanup:
    class: StaleIssueCleanupJob
    queue: low_priority
    schedule: every monday at 3am
```

```ruby
# app/jobs/daily_digest_job.rb
class DailyDigestJob < ApplicationJob
  queue_as :default

  def perform(slot = "morning")
    User.active.find_each do |user|
      overdue_issues = user.assigned_issues.overdue.to_a
      next if overdue_issues.empty?

      IssueMailer.daily_digest(user, overdue_issues, slot: slot).deliver_later
    end
  end
end
```

> [!IMPORTANT]
> **완료된 작업 정리(Cleanup) 필수**
> Solid Queue는 완료된 작업 레코드가 DB에 계속 쌓인다. `config/recurring.yml`의 `clear_solid_queue_finished_jobs` 작업을 절대 삭제하지 말아야 DB 디스크 공간이 고갈되는 일을 막을 수 있다.

---

## 12.6 실패 작업 모니터링과 재처리

운영 환경에서 실패한 작업은 `solid_queue_failed_executions` 테이블에 보관된다. Rails 콘솔에서 직접 확인하거나 재시도할 수 있다.

```bash
bin/rails runner 'puts SolidQueue::FailedExecution.count'
```

```ruby
# 최근 실패한 작업 확인
failed = SolidQueue::FailedExecution.order(created_at: :desc).first
failed.error
# => {"exception_class" => "Net::OpenTimeout", "message" => "execution expired", ...}

# 개별 재시도
failed.retry

# 모든 실패 작업 일괄 재시도
SolidQueue::FailedExecution.retry_all(SolidQueue::FailedExecution.all)

# 불필요한 실패 기록 삭제
failed.discard
```

웹 UI로 모니터링하고 싶다면 Rails 팀이 공식 제공하는 **Mission Control - Jobs** 젬을 마운트한다.

```ruby
# Gemfile
gem "mission_control-jobs"
```

```ruby
# config/routes.rb (관리자 인증 필수)
mount MissionControl::Jobs::Engine, at: "/admin/jobs"
```

---

## 12.7 흔한 함정과 모범 사례

| 함정 | 원인 | 해결책 |
|---|---|---|
| 직렬화 오류(`SerializationError`) | `perform_later`에 Hash의 심볼 키 외 복잡한 Ruby 객체(예: `File`, `Tempfile`, 대용량 Array) 전달 | Active Record 모델(GlobalID) 또는 단순 ID/문자열/JSON 직렬화 가능 타입만 전달 |
| 중복 실행으로 이메일 2회 발송 | 워커 재시도 또는 네트워크 타임아웃으로 부분 성공 후 재실행 | 모든 잡은 **멱등(Idempotent)**하게 설계하고 유니크 제약 또는 상태 컬럼으로 중복 체크 |
| 긴 트랜잭션 점유 | `perform` 전체를 `ActiveRecord::Base.transaction`으로 감싸고 외부 API 호출 | DB 읽기/쓰기만 짧은 트랜잭션으로 분리하고 HTTP 호출은 트랜잭션 밖에서 수행 |
| 메모리 누수 / DB 커넥션 부족 | `find_each` 없이 `Issue.all.each`로 수만 건 메모리에 적재 | 항상 배치(`find_each(batch_size: 200)`)로 순회 |

---

## 요약

- **Active Job**은 큐 백엔드에 독립적인 표준 인터페이스와 GlobalID 기반 직렬화를 제공한다.
- **Solid Queue**는 Rails 8.0의 기본 백그라운드 큐로, Redis 없이 관계형 DB만으로 Worker·Dispatcher·Scheduler를 운영할 수 있다.
- `retry_on`, `discard_on`, `limits_concurrency`, `enqueue_after_transaction_commit`을 조합해 안정적인 비동기 로직을 작성한다.
- 반복 작업은 `config/recurring.yml`에 정의하고, 완료된 작업 정리는 반드시 주기적으로 실행한다.

## 연습문제

1. `IssueExportJob`을 작성하여 특정 프로젝트의 모든 이슈를 CSV 파일로 생성한 뒤, 완료 시 요청한 사용자에게 알림을 남기도록 구현하라. 대량 데이터 처리를 위해 `find_each`를 사용해야 한다.
2. `retry_on`과 `discard_on`을 사용해 외부 웹훅(예: Slack URL) 전송 실패 시 3회까지 지수 백오프로 재시도하고, `404 Not Found` 응답을 반환하는 커스텀 예외는 즉시 폐기하도록 설정하라.
3. `config/recurring.yml`에 매일 자정(00:00)에 30일 이상 업데이트되지 않은 `open` 상태 이슈에 경고 코멘트를 남기는 `StaleIssueJob` 스케줄을 추가하라.
4. `test/jobs/issue_notification_job_test.rb`에서 `assert_enqueued_with`를 이용해 이슈 생성 시 `IssueNotificationJob`이 올바른 인자와 큐 이름으로 등록되는지 검증하는 테스트를 작성하라.

[◀ 이전: 11장. Rails API 모드와 직렬화](ch11-RailsAPI모드와직렬화.md) | [📖 목차](00-목차.md) | [다음: 13장. 캐싱: Solid Cache와 프래그먼트 캐시 ▶](ch13-캐싱_SolidCache와프래그먼트캐시.md)
