# 13장. 캐싱: Solid Cache와 프래그먼트 캐시

[◀ 이전: 12장. 비동기 작업: Active Job과 Solid Queue](ch12-비동기작업_ActiveJob과SolidQueue.md) | [📖 목차](00-목차.md) | [다음: 14장. 파일 업로드: Active Storage와 Action Mailer ▶](ch14-파일업로드_ActiveStorage와ActionMailer.md)

데이터베이스 인덱스를 정리하고 N+1 쿼리를 모두 없앴는데도 페이지 응답이 여전히 수백 밀리초를 넘는 순간이 온다. 매 요청마다 동일한 HTML 조각을 렌더링하거나, 거의 변하지 않는 통계 수치를 반복 집계하고 있기 때문이다.

이때 필요한 것이 **캐싱(Caching)**이다. Rails 8.0은 메모리 기반 Redis/Memcached 대신 디스크(SSD/NVMe) 기반 관계형 DB를 사용하는 **Solid Cache**를 기본 캐시 스토어로 채택했다. 저렴하고 넉넉한 저장 공간을 활용해 훨씬 긴 보존 기간과 높은 캐시 적중률(Hit Rate)을 달성할 수 있다.

---

## 13.1 Solid Cache의 철학과 구조

전통적으로 캐시는 RAM(Redis/Memcached)에 올려야 빠르다고 여겨졌다. 하지만 현대 NVMe SSD와 데이터베이스의 조합은 네트워크 홉을 고려할 때 대부분의 웹 애플리케이션에서 충분히 빠른(수 밀리초 이내) 읽기 속도를 내면서도, GB당 비용은 RAM 대비 수십 분의 일 수준이다.

| 항목 | Redis / Memcached | Solid Cache (Rails 8 기본) |
|---|---|---|
| 저장 매체 | RAM (고비용, 용량 제한) | SSD/NVMe + DB (저비용, 대용량) |
| 인프라 복잡도 | 별도 클러스터/서비스 운영 | 기존 DB 또는 전용 DB 파일 |
| 데이터 보존 기간 | 보통 수 시간~수 일 (LRU 축출) | 수 주~수 개월 (크기 기반 FIFO 축출) |
| 보안 옵션 | 별도 TLS/ACL 설정 | 내장 암호화(`encrypt: true`) 지원 |

### 설정하기

```bash
bundle add solid_cache
bin/rails solid_cache:install
```

`config/database.yml`에 전용 `cache` DB를 분리한다.

```yaml
# config/database.yml (운영 환경 예시)
production:
  primary:
    <<: *default
    database: storage/production.sqlite3
  cache:
    <<: *default
    database: storage/production_cache.sqlite3
    migrations_paths: db/cache_migrate
```

`config/cache.yml`에서 캐시 최대 용량과 보존 기간을 지정한다.

```yaml
# config/cache.yml
default: &default
  store_options:
    max_age: <%= 1.week.to_i %>
    max_size: <%= 256.megabytes %>
    namespace: <%= Rails.env %>

development:
  <<: *default

production:
  database: cache
  <<: *default
```

```ruby
# config/environments/production.rb
config.cache_store = :solid_cache_store
```

### 개발 환경에서 캐싱 테스트하기

개발 환경은 기본적으로 캐시가 꺼져 있다(`:null_store`). 아래 명령으로 손쉽게 켜고 끌 수 있다.

```bash
bin/rails dev:cache
# 출력: Development mode is now being cached.
```

---

## 13.2 캐시 전략의 3가지 계층

Rails에서 캐싱은 목적에 따라 크게 세 계층으로 나뉜다.

1. **저수준 캐싱(Low-Level Caching)**: `Rails.cache.fetch`로 집계 결과나 외부 API 응답 같은 임의의 Ruby 데이터를 캐싱.
2. **프래그먼트 & 컬렉션 캐싱**: ERB 뷰의 HTML 조각을 캐싱해 렌더링 비용을 절감.
3. **HTTP 조건부 캐싱**: `ETag`와 `Last-Modified` 헤더를 활용해 브라우저가 변경 없는 페이지를 `304 Not Modified`로 재사용.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant R as Rails 컨트롤러/뷰
    participant C as Solid Cache (DB)
    participant D as Primary DB

    B->>R: GET /projects/1 (If-None-Match: "abc")
    R->>D: 프로젝트 updated_at 확인
    alt 변경 없음
        R-->>B: 304 Not Modified (본문 전송 없음)
    else 변경됨
        R->>C: cache_key_with_version 조회
        alt 캐시 HIT
            C-->>R: 캐시된 HTML 조각 반환
        else 캐시 MISS
            R->>D: 이슈/댓글 상세 조회
            R->>C: 렌더링된 HTML 저장
        end
        R-->>B: 200 OK + ETag 헤더
    end
```

---

## 13.3 저수준 캐싱과 캐시 스탬피드 방지

`Rails.cache.fetch`는 키가 있으면 저장된 값을 반환하고, 없으면 블록을 실행한 결과를 저장 후 반환한다.

```ruby
# app/models/project.rb
class Project < ApplicationRecord
  def dashboard_stats
    Rails.cache.fetch([self, "dashboard_stats"], expires_in: 15.minutes, race_condition_ttl: 10.seconds) do
      {
        total_issues: issues.count,
        open_issues: issues.where(status: "open").count,
        closed_this_week: issues.where(status: "closed", updated_at: 1.week.ago..).count,
        member_count: memberships.count
      }
    end
  end
end
```

- **캐시 키에 모델 인스턴스(`self`) 포함**: Rails는 내부적으로 `cache_key_with_version`(예: `projects/1-20261223101500000000`)을 호출하므로 프로젝트가 수정되면 자동으로 새 키가 생성된다.
- **`race_condition_ttl`**: 인기 페이지의 캐시가 만료되는 순간 수백 개의 요청이 동시에 DB를 두드리는 **캐시 스탬피드(Cache Stampede, Thundering Herd)**를 방지한다. 만료 직후 첫 번째 요청이 새 값을 계산하는 동안 나머지 요청은 잠깐 기존 만료 값을 반환한다.

> [!TIP]
> **직접 `delete`하기 전에 버전 기반 키를 고민하라**
> 캐시 무효화("Cache Invalidation")는 컴퓨터 과학에서 가장 어려운 문제 중 하나다. 가능하면 `Rails.cache.delete`를 여기저기 흩뿌리기보다 `cache_key_with_version`처럼 레코드의 `updated_at`을 키에 포함시켜 **자연스럽게 새 키로 교체**되도록 설계하라.

---

## 13.4 프래그먼트 캐싱과 러시안 돌 캐싱

뷰에서 시간이 오래 걸리는 HTML 영역을 `<% cache ... do %>` 블록으로 감싸면 Rails가 렌더링 결과를 캐시 스토어에 저장한다.

```erb
<%# app/views/projects/show.html.erb %>
<% cache @project do %>
  <header class="project-header">
    <h1><%= @project.name %></h1>
    <p><%= @project.description %></p>
  </header>

  <section class="issues-list">
    <% @project.issues.includes(:assignee).each do |issue| %>
      <% cache issue do %>
        <%= render "issues/card", issue: issue %>
      <% end %>
    <% end %>
  </section>
<% end %>
```

이처럼 바깥 캐시 안에 안쪽 캐시가 중첩된 패턴을 **러시안 돌 캐싱(Russian Doll Caching)**이라고 부른다. 이슈 1건만 수정되면 바깥 프로젝트 캐시가 무효화되지만, 수정되지 않은 나머지 99건의 이슈 카드 HTML은 캐시에서 그대로 꺼내 재사용한다.

러시안 돌 캐싱이 제대로 동작하려면 자식 모델이 수정될 때 부모 모델의 `updated_at`도 함께 갱신되도록 `touch: true`를 설정해야 한다.

```ruby
# app/models/issue.rb
class Issue < ApplicationRecord
  belongs_to :project, touch: true
  belongs_to :assignee, class_name: "User", optional: true
end

# app/models/comment.rb
class Comment < ApplicationRecord
  belongs_to :issue, touch: true
end
```

### 컬렉션 캐싱으로 더 빠르게

루프 안에서 `<% cache issue do %>`를 호출하면 이슈가 50개일 때 캐시 스토어에 50번의 `GET` 왕복이 발생한다. 대신 `render partial:`에 `cached: true` 옵션을 주면 Rails가 `read_multi`로 단 한 번의 배치 조회로 캐시를 가져온다.

```erb
<%# app/views/projects/show.html.erb %>
<section class="issues-list">
  <%= render partial: "issues/card", collection: @issues, as: :issue, cached: true %>
</section>
```

개발 환경 로그에서 다음과 같은 결과를 확인할 수 있다.

```text
  Rendered collection of issues/_card.html.erb [48 / 50 cache hits] (Duration: 4.2ms | GC: 0.3ms)
```

---

## 13.5 HTTP 조건부 GET 캐싱

서버 사이드 캐싱은 HTML 생성 비용을 줄여 주지만, HTTP 조건부 캐싱은 아예 네트워크 전송량과 직렬화 비용까지 `0`에 가깝게 만든다.

```ruby
# app/controllers/issues_controller.rb
class IssuesController < ApplicationController
  def show
    @issue = Issue.find(params[:id])

    if stale?(etag: [@issue, Current.user&.id], last_modified: @issue.updated_at)
      respond_to do |format|
        format.html
        format.json { render json: @issue }
      end
    end
  end
end
```

`stale?`는 요청의 `If-None-Match` / `If-Modified-Since` 헤더와 비교해 변경이 없으면 자동으로 `304 Not Modified` 응답을 돌려준다.

> [!WARNING]
> **민감한 데이터와 프록시 캐시**
> `fresh_when`이나 `stale?`에 `public: true`를 주면 CDN이나 공용 프록시가 응답을 공유 저장한다. 로그인 사용자마다 다른 메뉴나 개인 정보가 포함된 페이지에 절대 `public: true`를 사용하지 마라. 기본값(`private`)을 유지하고, 사용자별 화면이 다르면 `etag` 배열에 `Current.user&.id`를 포함하라.

---

## 13.6 흔한 함정과 모범 사례

1. **캐시 키에 사용자 권한/테마 누락**: 관리자 전용 "삭제" 버튼이 포함된 파셜을 `<% cache issue do %>`로 감싸면 일반 사용자 화면에도 삭제 버튼이 캐시되어 노출된다. 해결책은 권한에 따라 다른 키를 주거나, 관리자 버튼만 Stimulus/프레임으로 분리하는 것이다.
2. **과도한 `touch: true` 연쇄**: 대형 프로젝트에서 초당 수십 건의 댓글이 달리면 `project.updated_at`이 매번 갱신되어 상위 캐시 적중률이 급락하고 DB 행 잠금 경합이 발생한다. 고트래픽 환경에서는 일정 주기 집계나 `expires_in` 기반 캐싱을 병행한다.
3. **뷰 템플릿 변경 후 구 캐시 남음**: Rails는 기본적으로 템플릿 파일의 MD5 다이제스트를 캐시 키에 자동 포함하므로(Russian Doll Digest), 배포 시 ERB를 수정하면 알아서 새 캐시 키가 사용된다.

---

## 요약

- **Solid Cache**는 SSD 기반 DB를 캐시 스토어로 사용하여 낮은 비용으로 넉넉한 캐시 용량과 긴 보존 기간을 제공한다.
- 저수준 데이터는 `Rails.cache.fetch(..., race_condition_ttl: ...)`로 캐싱하고 캐시 스탬피드를 방지한다.
- 뷰는 **러시안 돌 캐싱**(`touch: true`)과 **컬렉션 캐싱**(`cached: true`)을 조합해 렌더링 및 다중 조회 비용을 최소화한다.
- `stale?` / `fresh_when`으로 HTTP `304 Not Modified` 응답을 활용하되, 개인화된 응답에는 `public: true`를 절대 사용하지 않는다.

## 연습문제

1. `Project#issue_counts_by_status` 메서드를 작성하여 상태별(`open`, `in_progress`, `closed`) 이슈 개수를 `Rails.cache.fetch`로 10분간 캐싱하고, `race_condition_ttl`을 설정하라.
2. `issues/_card.html.erb` 파셜을 `cached: true` 옵션으로 렌더링한 뒤, `bin/rails dev:cache`를 켠 상태에서 두 번째 요청 로그의 `cache hits` 수치를 확인하라.
3. 관리자 전용 편집 버튼이 있는 이슈 상세 뷰에서 일반 사용자에게 버튼이 노출되지 않도록 안전하게 프래그먼트 캐시 키를 설계하고 이유를 설명하라.
4. `IssuesController#index`에 프로젝트의 가장 최근 `updated_at`과 이슈 개수를 이용한 `fresh_when` 조건부 GET을 적용하라.

[◀ 이전: 12장. 비동기 작업: Active Job과 Solid Queue](ch12-비동기작업_ActiveJob과SolidQueue.md) | [📖 목차](00-목차.md) | [다음: 14장. 파일 업로드: Active Storage와 Action Mailer ▶](ch14-파일업로드_ActiveStorage와ActionMailer.md)
