# 부록. Rails 8 실무 레퍼런스

[◀ 이전: 18장. 실전 팀 협업 이슈 트래커 프로젝트](ch18-실전팀협업이슈트래커프로젝트.md) | [📖 목차](00-목차.md)

개발 중 자주 찾는 `bin/rails` CLI 명령어, Active Record 쿼리 치트 시트, HTTP/RESTful 라우팅 매핑, 실무 트러블슈팅 표, 그리고 공식 학습 리소스를 한곳에 모았습니다.

---

## A. `bin/rails` CLI 치트 시트

### A.1 프로젝트·서버·콘솔

| 명령어 | 설명 |
| :--- | :--- |
| `bin/dev` | Puma + Tailwind/CSS 감시 프로세스 동시 실행 (`Procfile.dev`) |
| `bin/rails server` (`s`) | 웹 서버 단독 실행 (`-p 3001`로 포트 변경) |
| `bin/rails console` (`c`) | Rails 콘솔 실행 (`--sandbox`로 종료 시 DB 변경 자동 롤백) |
| `bin/rails runner "코드"` | 콘솔 진입 없이 일회성 Ruby 스크립트 실행 |
| `bin/rails routes` | 전체 라우트 출력 (`-g issues`로 필터, `-c Issues`로 컨트롤러 필터) |
| `bin/rails about` | Ruby/Rails 버전, 어댑터, 환경 요약 출력 |
| `bin/rails stats` | 코드 라인 수, 클래스 수, 테스트 비율 통계 |
| `bin/rails credentials:edit` | `config/credentials.yml.enc` 암호화 파일 편집 |

### A.2 생성기(Generators)

| 명령어 | 설명 |
| :--- | :--- |
| `bin/rails g model Post title:string body:text` | 모델, 마이그레이션, 테스트 파일 생성 |
| `bin/rails g controller Posts index show` | 컨트롤러, 뷰, 라우트, 테스트 파일 생성 |
| `bin/rails g scaffold Post title:string` | CRUD 전체 스택 생성 |
| `bin/rails g migration AddSlugToPosts slug:string:uniq` | 스키마 변경 마이그레이션만 생성 |
| `bin/rails g authentication` | Rails 8 내장 세션 인증 스택 생성 |
| `bin/rails g job IssueNotification` | Active Job 클래스 생성 |
| `bin/rails g mailer IssueMailer assigned` | Action Mailer 클래스 및 템플릿 생성 |
| `bin/rails g channel Project` | Action Cable 채널 생성 |
| `bin/rails g stimulus autosubmit` | Stimulus 컨트롤러 생성 |

> [!TIP]
> 생성 결과를 미리 보고 싶으면 `--pretend`(`-p`) 옵션을 붙이고, 잘못 생성한 파일은 `bin/rails destroy`(`d`)로 깔끔하게 되돌릴 수 있습니다.

### A.3 데이터베이스·캐시·테스트·보안

| 명령어 | 설명 |
| :--- | :--- |
| `bin/rails db:prepare` | DB가 없으면 생성+로드, 있으면 대기 중인 마이그레이션 실행 |
| `bin/rails db:migrate` | 미적용 마이그레이션 실행 |
| `bin/rails db:rollback STEP=1` | 최근 마이그레이션 1개 롤백 |
| `bin/rails db:seed` | `db/seeds.rb` 실행 |
| `bin/rails db:reset` | DB 삭제 → 재생성 → 스키마 로드 → 시드 실행 |
| `bin/rails db:migrate:status` | 마이그레이션 적용 상태 확인 |
| `bin/rails test` | Minitest 전체 실행 (시스템 테스트 제외) |
| `bin/rails test:system` | Capybara 시스템 테스트 실행 |
| `bin/brakeman --no-pager` | 정적 보안 취약점 분석 |
| `bin/rubocop` | Omakase 코드 스타일 검사 |
| `bin/jobs` | Solid Queue 워커 프로세스 단독 실행 |

---

## B. Active Record 쿼리 치트 시트

### B.1 조회 및 조건 필터

```ruby
# 단건 조회
User.find(1)                       # 없으면 ActiveRecord::RecordNotFound
User.find_by(email_address: "a@b") # 없으면 nil
User.find_by!(role: :admin)        # 없으면 RecordNotFound
User.first / User.last             # PK 기준 첫/마지막 레코드

# 조건절 (항상 바인드 변수 또는 해시 사용)
Issue.where(status: :open, priority: :high)
Issue.where.not(assignee_id: nil)
Issue.where(created_at: 7.days.ago..Time.current)
Issue.where(id: [1, 2, 3])
Issue.where("title LIKE ?", "%#{Issue.sanitize_sql_like(q)}%")

# OR / 정렬 / 페이징 / 중복 제거
Issue.where(status: :open).or(Issue.where(priority: :high))
Issue.order(priority: :desc, created_at: :desc).limit(20).offset(40)
Issue.distinct.pluck(:assignee_id)
```

### B.2 조인과 N+1 방지

| 메서드 | SQL 동작 | 사용 시점 |
| :--- | :--- | :--- |
| `includes(:comments)` | 상황에 따라 `LEFT OUTER JOIN` 또는 `WHERE issue_id IN (...)` | 기본 eager loading (가장 널리 사용) |
| `preload(:comments)` | 항상 별도 `SELECT ... WHERE IN (...)` | 대량 조인으로 카테시안 곱을 피할 때 |
| `eager_load(:comments)` | 항상 단일 `LEFT OUTER JOIN` | 연관 테이블 컬럼으로 `where`/`order` 할 때 |
| `joins(:comments)` | `INNER JOIN` (레코드 적재 안 함) | 조건 필터링·집계(`group`/`count`)만 필요할 때 |
| `strict_loading` | 지연 로딩 시 예외 발생 | 개발·테스트 단계에서 N+1 원천 차단 |

### B.3 집계·배치·트랜잭션

```ruby
# 집계
Issue.count
Issue.group(:status).count
Issue.where(project: project).exists?
Issue.pick(:title)                 # 단건 단일 컬럼 즉시 반환

# 대량 데이터 메모리 절약 순회
Issue.where(status: :open).find_each(batch_size: 500) do |issue|
  issue.touch
end

# 트랜잭션 및 비관적 락
ActiveRecord::Base.transaction do
  account.lock!
  account.update!(balance: account.balance - 1000)
end

# 대량 쓰기 (콜백·유효성 검증 생략, 속도 최우선)
Issue.where(status: :closed).update_all(priority: :low)
Issue.insert_all(rows)
```

---

## C. RESTful 라우팅과 HTTP 상태 코드 요약

| HTTP 메서드 | 경로 | 컨트롤러#액션 | 권장 성공 상태 | 실패 상태 예시 |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/issues` | `issues#index` | `200 OK` | `401`, `403` |
| `GET` | `/issues/new` | `issues#new` | `200 OK` | `401`, `403` |
| `POST` | `/issues` | `issues#create` | `302` / `303` / `201` | `422 Unprocessable Entity` |
| `GET` | `/issues/:id` | `issues#show` | `200 OK` | `404 Not Found` |
| `GET` | `/issues/:id/edit` | `issues#edit` | `200 OK` | `403`, `404` |
| `PATCH/PUT` | `/issues/:id` | `issues#update` | `302` / `303` / `200` | `422 Unprocessable Entity` |
| `DELETE` | `/issues/:id` | `issues#destroy` | `303 See Other` / `204` | `403`, `404` |

---

## D. 실무 트러블슈팅 가이드

| 증상 / 에러 메시지 | 흔한 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Form responses must redirect to another location` | Turbo Drive 폼 실패 시 `200 OK`로 `render :new` | `render :new, status: :unprocessable_entity` 명시 |
| 삭제 후 브라우저가 `DELETE`로 리다이렉트 시도 | Turbo 환경에서 `redirect_to` 기본 `302` 사용 | `redirect_to path, status: :see_other` (`303`) 사용 |
| `NameError: uninitialized constant ...` | Zeitwerk 파일명-클래스명 불일치 | `bin/rails zeitwerk:check`로 규칙 위반 확인 |
| `ActiveRecord::PendingMigrationError` | 새 브랜치 pull 후 마이그레이션 미실행 | `bin/rails db:prepare` 또는 `db:migrate` 실행 |
| Active Storage 이미지 리사이징 오류 | 시스템에 `libvips` 미설치 | Docker/서버에 `libvips` 설치 확인 |
| `Can't verify CSRF token authenticity` | 외부 Webhook POST 또는 `X-CSRF-Token` 누락 | Webhook 전용 엔드포인트만 예외 처리하고 서명 검증 |
| Solid Queue 작업이 처리되지 않음 | 워커 미기동 또는 큐 이름 불일치 | `SOLID_QUEUE_IN_PUMA=true` 또는 `bin/jobs` 실행 확인 |
| 프로덕션 로그인 후 무한 리다이렉트 | 프록시 뒤에서 `assume_ssl` 누락 | `config.assume_ssl = true` 설정 및 `/up` 제외 확인 |
| 재배포 후 업로드 파일·SQLite 소실 | `config/deploy.yml`의 `volumes` 누락 | `volumes: ["app_storage:/rails/storage"]` 추가 |
| `PG::ConnectionBad` / SQLite `BusyException` | 동시 쓰기 경합 또는 풀 부족 | `database.yml`의 `pool`, `timeout` 값 상향 |

---

## E. 추천 공식 문서 및 학습 리소스

- **Ruby on Rails 공식 가이드**: [https://guides.rubyonrails.org](https://guides.rubyonrails.org)
- **Ruby on Rails API 문서**: [https://api.rubyonrails.org](https://api.rubyonrails.org)
- **Hotwire (Turbo & Stimulus) 문서**: [https://hotwired.dev](https://hotwired.dev)
- **Kamal 2 공식 문서**: [https://kamal-deploy.org](https://kamal-deploy.org)
- **Solid Queue / Solid Cache / Solid Cable**: [https://github.com/rails](https://github.com/rails)
- **Brakeman 보안 가이드**: [https://brakemanscanner.org/docs/](https://brakemanscanner.org/docs/)
- **Pundit 인가 라이브러리**: [https://github.com/varvet/pundit](https://github.com/varvet/pundit)
- **RSpec Rails 공식 문서**: [https://rspec.info](https://rspec.info)

[◀ 이전: 18장. 실전 팀 협업 이슈 트래커 프로젝트](ch18-실전팀협업이슈트래커프로젝트.md) | [📖 목차](00-목차.md)
