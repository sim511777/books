# 7장. Active Record 쿼리 심화와 성능 최적화

[◀ 이전: 6장. 연관관계와 유효성 검증, 콜백](ch06-연관관계와유효성검증_콜백.md) | [📖 목차](00-목차.md) | [다음: 8장. Hotwire (Turbo와 Stimulus) ▶](ch08-Hotwire_Turbo와Stimulus.md)

---

Active Record는 쿼리 작성을 매우 쉽게 만들어 주지만, SQL 실행 시점을 이해하지 못하면 데이터가 수천 건만 늘어나도 화면 하나를 그리는 데 수백 번의 쿼리가 나가는 **N+1 문제**나 메모리 폭증을 겪게 된다.

이 장에서는 **지연 로딩(Lazy Evaluation)**, **스코프(Scope)**, **SQL 인젝션 방어**, **`includes` / `preload` / `eager_load` 차이**, **`strict_loading`**, **대용량 배치 처리**, **실행 계획(`EXPLAIN`) 분석**까지 실무 성능 최적화의 핵심 기법을 다룬다.

---

## 7.1 쿼리 인터페이스와 지연 실행(Lazy Loading)

Active Record의 `where`, `order`, `limit`, `select`, `joins` 같은 메서드는 즉시 SQL을 실행하지 않고 **`ActiveRecord::Relation`** 객체를 반환한다. 덕분에 조건을 체이닝해 하나의 최적화된 SQL로 조립할 수 있다.

```ruby
# 아직 SQL 실행 안 됨 (Relation 객체 조립 단계)
query = Issue.where(project_id: @project.id)
query = query.where(status: params[:status]) if params[:status].present?
query = query.where(priority: params[:priority]) if params[:priority].present?
query = query.order(due_on: :asc, created_at: :desc)

# 뷰에서 순회하거나 to_a, first, count 등을 호출하는 시점에 SQL 1번 실행
@issues = query.limit(25)
```

### 스코프(Scope)로 재사용 가능한 쿼리 정의

반복되는 조건은 모델의 `scope`로 이름을 붙여두면 가독성과 재사용성이 크게 좋아진다.

```ruby
# app/models/issue.rb
class Issue < ApplicationRecord
  scope :recent, -> { order(created_at: :desc) }
  scope :overdue, -> { where(status: [:open, :in_progress]).where("due_on < ?", Date.current) }
  scope :assigned_to, ->(user) { where(assignee: user) if user.present? }
  scope :search_title, ->(keyword) {
    where("LOWER(title) LIKE ?", "%#{sanitize_sql_like(keyword.downcase)}%") if keyword.present?
  }
end
```

스코프는 항상 `Relation`을 반환하므로 조건이 `nil`을 반환하더라도 체이닝이 깨지지 않는다.

```ruby
@issues = @project.issues
                  .overdue
                  .assigned_to(current_user)
                  .search_title(params[:q])
                  .recent
```

### SQL 인젝션 방어

```ruby
# 위험: 사용자 입력이 SQL 문자열에 직접 삽입됨 (절대 금지!)
Issue.where("title = '#{params[:title]}'")

# 안전 1: 해시 조건
Issue.where(title: params[:title])

# 안전 2: 자리 표시자(?) 또는 이름 지정 바인딩(:keyword)
Issue.where("title = ?", params[:title])
Issue.where("due_on >= :start AND due_on <= :end", start: from_date, end: to_date)
```

`LIKE` 검색 시에는 `%`나 `_` 와일드카드 문자까지 이스케이프하도록 `sanitize_sql_like`를 함께 사용한다.

---

## 7.2 N+1 문제와 Eager Loading

N+1 문제는 목록(1번 쿼리)을 가져온 뒤, 각 행의 연관 데이터를 루프 안에서 개별 조회(N번 쿼리)할 때 발생한다.

### 문제 상황

```ruby
# 컨트롤러
@issues = @project.issues.limit(30) # SQL 1번

# 뷰
# <% @issues.each do |issue| %>
#   <%= issue.author.name %>          # 이슈마다 SELECT * FROM users ... (30번 추가!)
# <% end %>
# 총 1 + 30 = 31번 쿼리!
```

### 해결 전략: `preload`, `eager_load`, `includes` 비교

| 메서드 | 생성되는 SQL | 연관 테이블로 `where`/`order` 가능? | 권장 상황 |
|---|---|---|---|
| `preload` | 테이블별 **분리된 `SELECT ... WHERE id IN (...)`** | 불가 | 대량 데이터, 단순 출력용 연관 로딩 (가장 예측 가능) |
| `eager_load` | **`LEFT OUTER JOIN`** 단일 쿼리 | 가능 | 연관 테이블 컬럼으로 필터링/정렬할 때 |
| `includes` | 기본은 `preload`, 연관 테이블 조건이 붙으면 `eager_load`로 자동 전환 | `references`와 함께 가능 | 대부분의 일반적인 상황 |

```ruby
# 1. 단순 출력용: 2번의 깔끔한 쿼리로 해결 (issues 1번 + users 1번)
@issues = @project.issues.preload(:author, :assignee, :labels).limit(30)

# 2. 담당자 이름으로 필터링하면서 연관 객체도 메모리에 적재: LEFT OUTER JOIN 1번
@issues = @project.issues
                  .eager_load(:assignee)
                  .where(users: { name: "김개발" })
                  .limit(30)

# 3. includes 사용 (Rails가 상황에 맞게 자동 선택)
@issues = @project.issues
                  .includes(:author, comments: :author)
                  .limit(30)
```

> [!TIP]
> **`joins`와 `includes`를 헷갈리지 말라.** `joins(:author)`는 SQL `INNER JOIN`으로 **필터링**할 때만 쓰이며, `author` 객체를 메모리에 미리 로드하지 않는다. 따라서 루프에서 `issue.author.name`을 호출하면 여전히 N+1 쿼리가 발생한다.

### `strict_loading`으로 N+1을 개발 중 즉시 차단

Rails는 지연 로딩이 발생하면 예외(`ActiveRecord::StrictLoadingViolationError`)를 던지는 `strict_loading`을 기본 제공한다.

```ruby
# 특정 쿼리에서 강제
@issues = @project.issues.strict_loading.includes(:author, :labels).limit(30)

# 모델 단위로 강제 (또는 config/environments/development.rb에서 전역 활성화)
class Issue < ApplicationRecord
  strict_loading_by_default = false # 필요 시 true로 전환
end
```

개발 환경이나 테스트에서 `strict_loading`을 켜두면 N+1 쿼리가 프로덕션에 배포되기 전에 확실히 잡아낼 수 있다.

---

## 7.3 메모리와 전송량을 줄이는 조회 기법

### `select` / `pluck` / `pick`

필요한 컬럼만 가져오면 메모리 사용량과 GC 부담을 크게 줄일 수 있다.

| 메서드 | 반환 타입 | 특징 |
|---|---|---|
| `Issue.where(status: :open)` | `Relation<Issue>` | 전체 모델 인스턴스 생성 |
| `Issue.select(:id, :title)` | `Relation<Issue>` | 지정 컬럼만 채운 경량 모델 객체 (미조회 컬럼 접근 시 예외) |
| `Issue.pluck(:id, :title)` | `Array<Array>` | 모델 인스턴스를 만들지 않는 가장 빠른 값 추출 |
| `Issue.pick(:title)` | 단일 값 또는 `nil` | 첫 번째 행의 값 하나만 빠르게 반환 (`LIMIT 1`) |

```ruby
# 나쁜 예: 제목만 필요한데 전체 객체 10,000개를 메모리에 생성
titles = Issue.where(status: :open).map(&:title)

# 좋은 예: SQL에서 title 컬럼만 바로 배열로 추출
titles = Issue.where(status: :open).pluck(:title)
```

### 존재 여부 확인: `exists?` vs `any?` vs `present?`

| 메서드 | 아직 로드 안 됐을 때 SQL | 권장 상황 |
|---|---|---|
| `issues.exists?` | `SELECT 1 FROM issues ... LIMIT 1` | 존재 여부만 확인할 때 (가장 빠름) |
| `issues.any?` | `SELECT 1 ... LIMIT 1` | 로드 전/후 모두 무난 |
| `issues.present?` | **전체 레코드를 메모리에 로드!** | 이미 `to_a`로 로드된 배열일 때만 |

---

## 7.4 대용량 데이터 배치 처리

수만~수백만 건의 레코드를 `Issue.all.each`로 순회하면 모든 레코드가 한꺼번에 메모리에 올라가 OOM(Out of Memory)으로 프로세스가 죽는다. 배치 메서드를 사용하면 일정 크기(`batch_size`, 기본 1,000건)씩 나누어 처리한다.

```ruby
# 레코드 단위 배치 순회 (메모리 일정 유지)
Issue.where(status: :open).find_each(batch_size: 500) do |issue|
  ArchiveReminderJob.perform_later(issue.id)
end

# 배치 배열 단위 순회 (벌크 연산에 유리)
Issue.where(status: :closed).in_batches(of: 1000) do |batch|
  batch.update_all(archived: true)
end
```

### 벌크 삽입·수정 (`insert_all`, `upsert_all`)

수천 건을 루프로 `create!`하면 왕복 쿼리가 수천 번 발생한다. 유효성 검증과 콜백이 필요 없는 대량 적재라면 `upsert_all`이 압도적으로 빠르다.

```ruby
rows = external_issues.map do |item|
  {
    project_id: project.id,
    slug: item[:slug],
    title: item[:title],
    status: Issue.statuses[:open],
    priority: Issue.priorities[:medium]
  }
end

Issue.upsert_all(rows, unique_by: [:project_id, :slug])
```

> [!WARNING]
> `update_all`, `delete_all`, `insert_all`, `upsert_all`은 Active Record **유효성 검증과 콜백을 실행하지 않는다.** 외부 데이터를 적재할 때는 반드시 사전에 값 검증을 거치고 `null: false`, 유니크 인덱스 같은 DB 제약조건으로 보호하자.

---

## 7.5 SQL 실행 계획(`EXPLAIN`)과 집계 쿼리

느린 쿼리를 최적화할 때 가장 먼저 할 일은 추측이 아니라 `explain`으로 실제 DB 실행 계획을 확인하는 것이다.

```ruby
puts Issue.where(project_id: 1, status: :open).order(due_on: :asc).explain
```

```text
EXPLAIN for: SELECT "issues".* FROM "issues" WHERE "issues"."project_id" = 1 AND "issues"."status" = 0 ORDER BY "issues"."due_on" ASC
QUERY PLAN
|--SEARCH issues USING INDEX index_issues_on_project_id_and_status (project_id=? AND status=?)
`--USE TEMP B-TREE FOR ORDER BY
```

위 결과처럼 `SEARCH ... USING INDEX`가 보이면 인덱스를 정상적으로 탄 것이다. 반면 `SCAN issues` (SQLite)나 `Seq Scan on issues` (PostgreSQL)가 보이면 테이블 전체를 읽고 있다는 신호이므로 적절한 인덱스를 검토한다.

### DB 수준 집계 (`group`, `count`, `sum`)

Ruby의 `group_by`로 전체 데이터를 가져와 세지 말고 DB에 집계를 위임한다.

```ruby
# 상태별 이슈 개수: { "open" => 14, "in_progress" => 6, "closed" => 42 }
status_counts = @project.issues.group(:status).count

# 프로젝트별 완료되지 않은 이슈 개수
open_counts = Issue.where(status: [:open, :in_progress]).group(:project_id).count
```

---

## 7.6 실무 체크리스트

| 점검 항목 | 권장 방법 |
|---|---|
| 목록 화면에서 연관 객체 출력 | `includes` / `preload` + `strict_loading` 테스트 |
| 연관 컬럼 기반 필터·정렬 | `joins` 또는 `eager_load` |
| 특정 컬럼 목록만 필요 | `pluck` / `pick` |
| 존재 여부만 확인 | `exists?` |
| 10,000건 이상 순회·마이그레이션 | `find_each` / `in_batches` |
| 느린 쿼리 원인 파악 | `explain`으로 `Seq Scan` / `SCAN` 여부 확인 |

---

## 요약

- Active Record 쿼리는 `Relation` 객체로 지연 실행되며, `scope`로 깔끔하게 재사용할 수 있다. 사용자 입력은 절대 SQL 문자열에 직접 보간하지 않는다.
- N+1 문제는 `preload`(분리 쿼리), `eager_load`(LEFT OUTER JOIN), `includes`(자동 전환)로 해결하고 `strict_loading`으로 조기에 탐지한다.
- 값만 필요할 때는 `pluck`/`pick`, 존재 확인에는 `exists?`, 대량 순회에는 `find_each`/`in_batches`를 사용한다.
- 집계는 Ruby가 아닌 DB(`group`, `count`)에 맡기고, 느린 쿼리는 `explain`으로 실행 계획을 확인해 인덱스를 설계한다.

---

## 연습문제

1. `IssuesController#index`에서 각 이슈의 작성자, 담당자, 라벨 이름을 모두 출력할 때 발생하는 쿼리 수를 로그에서 확인하고, `preload`를 적용해 쿼리 수가 어떻게 줄어드는지 비교하시오.
2. `Issue` 모델에 최근 7일 안에 생성되었고 아직 완료되지 않은 이슈만 반환하는 `recent_open` 스코프를 작성하고, 콘솔에서 `.to_sql`로 생성된 SQL을 확인하시오.
3. 다음 코드의 문제점을 설명하고 성능이 개선된 코드로 리팩토링하시오.
   ```ruby
   if Issue.where(project_id: project.id, status: :urgent).present?
     names = Issue.where(project_id: project.id).all.map(&:title)
   end
   ```
4. 콘솔에서 `Issue.where(project_id: 1, status: :open).explain`을 실행해 인덱스를 사용하는지 확인하시오.

---

[◀ 이전: 6장. 연관관계와 유효성 검증, 콜백](ch06-연관관계와유효성검증_콜백.md) | [📖 목차](00-목차.md) | [다음: 8장. Hotwire (Turbo와 Stimulus) ▶](ch08-Hotwire_Turbo와Stimulus.md)
