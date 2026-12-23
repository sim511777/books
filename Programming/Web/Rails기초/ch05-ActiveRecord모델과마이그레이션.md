# 5장. Active Record 모델과 마이그레이션

[◀ 이전: 4장. 뷰, ERB, 헬퍼와 레이아웃](ch04-뷰_ERB_헬퍼와레이아웃.md) | [📖 목차](00-목차.md) | [다음: 6장. 연관관계와 유효성 검증, 콜백 ▶](ch06-연관관계와유효성검증_콜백.md)

---

Active Record는 Rails의 ORM(Object-Relational Mapping) 계층이다. 데이터베이스 테이블을 Ruby 클래스로, 행(row)을 객체 인스턴스로, 열(column)을 속성으로 매핑하여 SQL을 직접 작성하지 않고도 도메인 모델을 직관적으로 다룰 수 있게 한다.

이 장에서는 Rails 8.0의 데이터베이스 설정(SQLite3 / PostgreSQL), 안전한 **마이그레이션 작성법**, **인덱스와 제약조건 설계**, **Active Record CRUD**, 그리고 시드 데이터 관리까지 실무 중심으로 다룬다.

---

## 5.1 Active Record와 관례 매핑

Rails는 **설정보다 관례(Convention over Configuration)** 원칙에 따라 모델 클래스 이름과 테이블 이름을 자동으로 연결한다.

| 모델 클래스 (단수, PascalCase) | 테이블 이름 (복수, snake_case) | 파일 경로 |
|---|---|---|
| `Issue` | `issues` | `app/models/issue.rb` |
| `Project` | `projects` | `app/models/project.rb` |
| `IssueComment` | `issue_comments` | `app/models/issue_comment.rb` |
| `Category` | `categories` | `app/models/category.rb` |

모든 모델은 `app/models/application_record.rb`를 상속받는다.

```ruby
# app/models/application_record.rb
class ApplicationRecord < ActiveRecord::Base
  primary_abstract_class
end
```

```ruby
# app/models/issue.rb
class Issue < ApplicationRecord
  enum :status, { open: 0, in_progress: 1, closed: 2 }, default: :open, validate: true
  enum :priority, { low: 0, medium: 1, high: 2, urgent: 3 }, default: :medium, validate: true
end
```

> [!NOTE]
> Rails 8에서는 `enum` 선언 시 첫 번째 인자를 심볼로, 매핑 해시를 두 번째 인자로 전달하는 문법(`enum :status, { ... }`)이 표준이다. 예전 `enum status: { ... }` 문법은 제거되었으므로 반드시 새 문법을 사용해야 한다.

---

## 5.2 모델 생성과 마이그레이션

마이그레이션(Migration)은 데이터베이스 스키마 변경 이력을 코드로 관리하는 버전 관리 도구다. `bin/rails generate model` 명령으로 모델, 마이그레이션, 테스트 파일을 한 번에 생성할 수 있다.

```bash
bin/rails generate model Project name:string slug:string:uniq description:text archived:boolean
bin/rails generate model Issue project:references title:string description:text status:integer priority:integer due_on:date
```

생성된 `issues` 마이그레이션을 열어 **NULL 허용 여부, 기본값, 인덱스**를 꼼꼼하게 보강한다.

```ruby
# db/migrate/20260115090000_create_issues.rb
class CreateIssues < ActiveRecord::Migration[8.0]
  def change
    create_table :issues do |t|
      t.references :project, null: false, foreign_key: true
      t.string :title, null: false, limit: 200
      t.text :description
      t.integer :status, null: false, default: 0
      t.integer :priority, null: false, default: 1
      t.date :due_on
      t.integer :comments_count, null: false, default: 0

      t.timestamps
    end

    add_index :issues, [:project_id, :status]
    add_index :issues, :due_on
  end
end
```

> [!IMPORTANT]
> **데이터 무결성의 최후 방어선은 데이터베이스다.** 모델의 유효성 검증(`validates`)은 동시성 경쟁 상태나 `update_columns`, 직접 SQL 실행 등으로 우회될 수 있다. 필수 컬럼에는 반드시 `null: false`, 고유해야 하는 값에는 `add_index ..., unique: true`, 참조 컬럼에는 `foreign_key: true`를 설정하자.

### 주요 마이그레이션 명령어

| 명령어 | 설명 |
|---|---|
| `bin/rails db:migrate` | 아직 실행되지 않은 모든 마이그레이션 적용 |
| `bin/rails db:rollback` | 가장 최근 마이그레이션 1개 되돌리기 |
| `bin/rails db:rollback STEP=3` | 최근 마이그레이션 3개 되돌리기 |
| `bin/rails db:migrate:status` | 각 마이그레이션의 `up` / `down` 상태 확인 |
| `bin/rails db:prepare` | DB가 없으면 생성+로드, 있으면 보류 중인 마이그레이션 실행 |
| `bin/rails db:seed` | `db/seeds.rb` 실행 |

실행 후에는 `db/schema.rb`가 현재 데이터베이스 스키마의 정확한 스냅샷으로 자동 갱신된다. `db/schema.rb`는 반드시 Git에 커밋해야 한다.

```text
$ bin/rails db:migrate
== 20260115090000 CreateIssues: migrating =====================================
-- create_table(:issues)
   -> 0.0042s
-- add_index(:issues, [:project_id, :status])
   -> 0.0011s
-- add_index(:issues, :due_on)
   -> 0.0009s
== 20260115090000 CreateIssues: migrated (0.0063s) ============================
```

---

## 5.3 컬럼 타입과 인덱스 설계 전략

### 자주 쓰는 컬럼 타입

| Rails 타입 | SQLite3 / PostgreSQL 매핑 | 적합한 용도 |
|---|---|---|
| `string` | `VARCHAR` | 제목, 이메일, 짧은 코드 (`limit` 권장) |
| `text` | `TEXT` | 본문, 설명, 메모 |
| `integer` / `bigint` | `INTEGER` / `BIGINT` | 카운트, enum 코드, 외래 키 |
| `decimal` | `DECIMAL(precision, scale)` | 금액, 정밀 수치 (`float` 금지) |
| `boolean` | `BOOLEAN` | 상태 플래그 (`default:`와 `null: false` 필수) |
| `date` / `datetime` | `DATE` / `TIMESTAMP` | 마감일 / 이벤트 시각 (UTC 저장) |
| `json` / `jsonb` | `JSON` / `JSONB` (PG) | 유연한 메타데이터 |

### 인덱스 설계 원칙

1. **외래 키(`project_id`)**: `t.references`는 기본적으로 인덱스를 자동 생성한다.
2. **복합 인덱스 순서**: `add_index :issues, [:project_id, :status]`는 `project_id` 단독 검색과 `(project_id, status)` 동시 검색 모두에 유리하다(가장 왼쪽 접두사 원칙).
3. **부분 인덱스(Partial Index)**: 특정 조건의 레코드만 자주 조회한다면 인덱스를 작게 유지할 수 있다.

```ruby
add_index :issues, :due_on,
          where: "status != 2",
          name: "index_issues_on_due_on_incomplete"
```

4. **무중단 마이그레이션(PostgreSQL 운영 환경)**: 대용량 테이블에 인덱스를 추가할 때는 테이블 잠금을 피하기 위해 `algorithm: :concurrently`와 `disable_ddl_transaction!`을 사용한다.

```ruby
class AddIndexToIssuesCreatedAt < ActiveRecord::Migration[8.0]
  disable_ddl_transaction!

  def change
    add_index :issues, :created_at, algorithm: :concurrently
  end
end
```

### 되돌릴 수 있는 마이그레이션과 안전한 컬럼 변경

`change` 메서드는 대부분의 작업(`create_table`, `add_column`, `add_index`)을 자동으로 역실행한다. 하지만 `change_column`이나 `remove_column`처럼 되돌릴 때 정보가 유실되는 작업은 주의해야 한다.

```ruby
class RemoveLegacyNoteFromIssues < ActiveRecord::Migration[8.0]
  def change
    # 타입을 함께 지정해야 rollback 시 복원 가능
    remove_column :issues, :legacy_note, :text
  end
end
```

임의의 SQL이나 데이터 이관이 필요한 경우에는 `up`과 `down`을 명시적으로 분리한다.

```ruby
class BackfillIssueSlugs < ActiveRecord::Migration[8.0]
  def up
    Issue.reset_column_information
    Issue.where(slug: nil).find_each do |issue|
      issue.update_columns(slug: "#{issue.id}-#{issue.title.parameterize}")
    end
  end

  def down
    # 롤백 시 되돌릴 작업이 없으면 빈 메서드로 두거나 명시적 복구 로직 작성
  end
end
```

> [!WARNING]
> **배포 중인 테이블에서 컬럼을 한 번에 삭제(`remove_column`)하지 말라.** 구버전 앱 프로세스가 아직 해당 컬럼을 참조하고 있다면 롤링 배포 도중 `ActiveModel::UnknownAttributeError`나 SQL 오류가 발생한다. Rails에서는 모델에 `self.ignored_columns += ["legacy_note"]`를 먼저 배포한 뒤, 다음 릴리스에서 컬럼을 삭제하는 2단계 방식을 사용한다.

---

## 5.4 Active Record CRUD 핵심

Rails 콘솔(`bin/rails console`)에서 바로 실행해 보며 익힐 수 있다.

### Create (생성)

```ruby
# 1. 인스턴스 생성 후 저장 (실패 시 false)
issue = Issue.new(project: project, title: "로그인 버튼 정렬 오류", priority: :high)
if issue.save
  puts "저장 완료: ##{issue.id}"
else
  puts issue.errors.full_messages
end

# 2. 생성 + 즉시 저장 (실패 시 ActiveRecord::RecordInvalid 예외 발생)
issue = Issue.create!(project: project, title: "다크 모드 대비 개선", priority: :medium)
```

### Read (조회)

```ruby
# 기본 키 조회 (없으면 ActiveRecord::RecordNotFound 예외)
issue = Issue.find(1)

# 없으면 nil 반환
issue = Issue.find_by(id: 999)

# 조건 조회 (Relation 반환, 지연 실행)
urgent_open = Issue.where(status: :open, priority: :urgent).order(due_on: :asc)
urgent_open.to_a # 이 시점에 실제 SQL 실행
```

### Update (수정)

```ruby
# 1. 속성 수정 + 유효성 검증 + 콜백 실행 (실패 시 false)
issue.update(status: :in_progress, due_on: Date.current + 3.days)

# 2. 실패 시 예외 발생
issue.update!(status: :closed)

# 3. 검증/콜백을 건너뛰는 빠른 단일 컬럼 업데이트 (주의해서 사용)
issue.update_column(:comments_count, 5)
```

### Delete (삭제)

```ruby
# 콜백과 dependent: 옵션을 모두 실행하며 삭제
issue.destroy!

# 콜백을 건너뛰고 SQL DELETE만 즉시 실행
issue.delete
```

### `create_with` / `find_or_create_by!`

중복 없이 안전하게 레코드를 확보할 때 유용하다.

```ruby
project = Project.create_with(description: "기본 팀 프로젝트")
                 .find_or_create_by!(slug: "core-platform")
```

---

## 5.5 멱등성 있는 시드 데이터 (`db/seeds.rb`)

Rails 8에서는 `db/seeds.rb`가 **여러 번 실행해도 중복 오류가 나지 않도록(멱등성, idempotent)** 작성하는 것을 기본 원칙으로 한다.

```ruby
# db/seeds.rb
projects = [
  { name: "핵심 플랫폼", slug: "core-platform", description: "백엔드 API 및 인증 서비스" },
  { name: "웹 프론트엔드", slug: "web-frontend", description: "사용자 대시보드 UI" }
]

projects.each do |attrs|
  Project.find_or_create_by!(slug: attrs[:slug]) do |project|
    project.name = attrs[:name]
    project.description = attrs[:description]
  end
end

core = Project.find_by!(slug: "core-platform")

[
  { title: "Kamal 배포 헬스체크 타임아웃 점검", status: :open, priority: :high },
  { title: "Solid Queue 워커 동시성 튜닝", status: :in_progress, priority: :medium },
  { title: "SQLite WAL 모드 체크포인트 주기 확인", status: :closed, priority: :low }
].each do |attrs|
  core.issues.find_or_create_by!(title: attrs[:title]) do |issue|
    issue.status = attrs[:status]
    issue.priority = attrs[:priority]
    issue.due_on = Date.current + 7.days
  end
end

puts "시드 완료: Project #{Project.count}건, Issue #{Issue.count}건"
```

---

## 5.6 Rails 8의 `normalizes`와 `attributes`

Rails 7.1+ / 8.0에서는 저장 및 조회 시점에 자동으로 값을 정규화하는 `normalizes`를 기본 제공한다. 이메일 공백 제거나 소문자 통일처럼 모든 모델에서 반복되던 `before_validation` 콜백을 대체할 수 있다.

```ruby
class User < ApplicationRecord
  normalizes :email, with: ->(email) { email.strip.downcase }
  normalizes :phone, with: ->(phone) { phone.gsub(/\D/, "") }
end
```

```ruby
user = User.create!(email: "  Alice@Example.COM ")
user.email # => "alice@example.com"

# 조회할 때도 동일한 정규화가 자동 적용된다!
User.find_by(email: "ALICE@example.com") # => #<User id: 1, email: "alice@example.com">
```

---

## 요약

- Active Record는 단수 PascalCase 모델 클래스를 복수 snake_case 테이블에 자동 매핑한다.
- 마이그레이션은 **DB 제약조건(`null: false`, `foreign_key: true`, `unique: true`)과 적절한 인덱스**를 포함해 작성해야 데이터 무결성을 지킬 수 있다.
- 운영 중인 테이블의 컬럼 삭제는 `ignored_columns`를 거치는 2단계 배포로 안전하게 수행한다.
- `save`/`update`/`create`는 실패 시 `false`를 반환하고, `!` 버전은 예외를 발생시킨다. `update_column`과 `delete`는 검증과 콜백을 건너뛰므로 주의해서 사용한다.
- `db/seeds.rb`는 `find_or_create_by!` 등을 사용해 여러 번 실행해도 안전한 멱등성을 유지한다.

---

## 연습문제

1. `labels` 테이블(`name` 필수·고유, `color` 기본값 `"#6b7280"` 필수)을 생성하는 마이그레이션과 `Label` 모델을 작성하고 `bin/rails db:migrate`와 `bin/rails db:rollback`을 차례로 실행해 보시오.
2. `Issue` 모델에 `status` enum(`open`, `in_progress`, `closed`)과 `priority` enum(`low`, `medium`, `high`, `urgent`)을 정의하고, 콘솔에서 `Issue.open`, `issue.urgent?`, `issue.closed!`가 어떻게 동작하는지 확인하시오.
3. `issues` 테이블에서 `(project_id, status, created_at)` 복합 인덱스가 필요한 쿼리 패턴을 2가지 이상 설명하고 마이그레이션을 작성하시오.
4. `Project` 모델의 `slug` 컬럼에 `normalizes`를 적용해 앞뒤 공백을 제거하고 소문자 하이픈 형식으로 정규화되도록 구현하시오.

---

[◀ 이전: 4장. 뷰, ERB, 헬퍼와 레이아웃](ch04-뷰_ERB_헬퍼와레이아웃.md) | [📖 목차](00-목차.md) | [다음: 6장. 연관관계와 유효성 검증, 콜백 ▶](ch06-연관관계와유효성검증_콜백.md)
