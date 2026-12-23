# 1장. Rails 철학과 MVC 아키텍처

[📖 목차](00-목차.md) | [다음: 2장. 개발 환경과 첫 프로젝트 ▶](ch02-개발환경과첫프로젝트.md)

---

웹 개발 프레임워크는 수없이 많지만, 2004년 탄생 이후 20년이 넘도록 "아이디어를 가장 빠르게 동작하는 제품으로 바꾼다"는 평가를 놓치지 않는 도구는 드뭅니다. **Ruby on Rails(이하 Rails)** 는 단순히 라이브러리를 묶어 둔 모음이 아니라, 소프트웨어 개발 생산성에 대한 명확한 철학을 코드로 구현한 풀스택 프레임워크입니다.

이 장에서는 Rails를 관통하는 핵심 설계 철학과 **Rails 8.0의 혁신적인 변화**, 모든 웹 요청이 흐르는 **MVC 아키텍처**, 그리고 SPA 없이도 빠른 사용자 경험을 제공하는 **Hotwire**의 큰 그림을 살펴봅니다.

---

## 1.1 왜 지금 다시 Ruby on Rails 8인가?

지난 10여 년간 웹 개발 생태계는 백엔드(JSON API)와 프론트엔드(React, Vue, Next.js 등 SPA)를 완전히 분리하고, 백그라운드 작업을 위해 Redis, 캐시를 위해 Memcached, 실시간 통신을 위해 별도 WebSocket 서버를 붙이는 **분산 복잡성 중심**으로 흘러갔습니다. 이 방식은 거대한 조직에는 유리할 수 있지만, 소규모 팀이나 1인 개발자에게는 비즈니스 로직보다 인프라와 보일러플레이트에 더 많은 시간을 빼앗기는 결과를 낳았습니다.

Rails 8은 이 흐름에 정면으로 **"No PaaS Required(PaaS 없이도 충분하다)"** 와 **"1인 프레임워크(The One-Person Framework)"** 라는 해답을 제시합니다.

### Rails 8.0의 핵심 변화 한눈에 보기

| 영역 | 이전 방식 (Rails 6/7 및 일반 스택) | Rails 8.0 기본값 | 기대 효과 |
| :--- | :--- | :--- | :--- |
| **백그라운드 작업** | Sidekiq + Redis | **Solid Queue** (DB 기반) | Redis 운영·비용 제거 |
| **애플리케이션 캐시** | Redis / Memcached | **Solid Cache** (DB/SSD 기반) | 대용량·저비용 캐시 저장소 |
| **실시간 WebSocket** | Action Cable + Redis | **Solid Cable** (DB 기반) | 인프라 단순화 |
| **인증(Auth)** | Devise 등 외부 젬 의존 | **`rails g authentication`** 내장 생성기 | 코드 소유권·투명성 확보 |
| **에셋 파이프라인** | Sprockets / Webpacker | **Propshaft** + Importmap | Node.js 빌드 단계 제거 |
| **HTTP 프록시** | Nginx 별도 구성 | **Thruster** (Go 기반 HTTP/2, 압축, X-Sendfile) | 컨테이너 단일 실행 최적화 |
| **배포 도구** | Capistrano / Heroku 의존 | **Kamal 2** 기본 포함 | VPS에 무중단 Docker 배포 |
| **파라미터 검증** | `params.require().permit()` | **`params.expect()`** 추가 | 타입·구조 기반 안전한 필터링 |
| **운영 DB** | PostgreSQL/MySQL 필수 인식 | **SQLite 3** 프로덕션 최적화 지원 | 소·중규모 서비스 즉시 운영 |

> **NOTE**: Solid Queue, Solid Cache, Solid Cable(통칭 **Solid 삼총사**)이 기본값이라고 해서 Redis나 PostgreSQL을 쓸 수 없는 것은 아닙니다. 규모가 커져 전용 인프라가 필요해지면 어댑터 설정 한 줄만으로 기존 Redis/Memcached/PostgreSQL 환경으로 자연스럽게 확장할 수 있습니다.

---

## 1.2 Rails의 3대 핵심 철학

Rails 문서를 읽거나 코드를 작성하다 보면 다음 세 가지 원칙을 끊임없이 마주치게 됩니다. 이 원칙을 이해하면 Rails의 디렉터리 구조와 메서드 이름이 왜 그렇게 생겼는지 단번에 납득됩니다.

### 1. 설정보다 관례 (CoC, Convention over Configuration)

대부분의 프레임워크는 "어떤 모델이 어떤 DB 테이블과 연결되는지", "어떤 URL이 어떤 클래스의 어떤 메서드를 호출하는지"를 XML, YAML, 어노테이션, 장황한 설정 파일에 일일이 적어 주어야 합니다.

Rails는 합리적인 **기본 관례**를 미리 정해 두고, 개발자가 그 관례를 따르면 설정 코드를 **0줄**로 줄여 줍니다.

| 요소 | 관례(Convention) 예시 | 자동 연결 결과 |
| :--- | :--- | :--- |
| 모델 클래스 | `app/models/article.rb` (`class Article`) | 단수형·UpperCamelCase |
| DB 테이블 | `articles` | 모델명의 **복수형**·snake_case |
| 컨트롤러 클래스 | `app/controllers/articles_controller.rb` (`ArticlesController`) | 복수형 + `Controller` |
| 뷰 템플릿 | `app/views/articles/index.html.erb` | `컨트롤러명/액션명.포맷.템플릿` |
| 기본키(PK) | `id` | 자동 증가 정수 컬럼 |
| 외래키(FK) | `user_id` | `belongs_to :user` 자동 추론 |

물론 기존 레거시 DB처럼 관례를 따를 수 없는 상황이라면 `self.table_name = "tb_board_post"`처럼 명시적으로 덮어쓸 수 있습니다. 즉, **“일반적인 90%는 관례로 생략하고, 예외적인 10%만 설정한다”** 는 전략입니다.

### 2. 반복하지 말라 (DRY, Don't Repeat Yourself)

DRY는 "시스템 안의 모든 지식은 단 하나의 명확하고 권위 있는 표현을 가져야 한다"는 원칙입니다.

예를 들어 `articles` 테이블에 `title` 컬럼을 추가하는 마이그레이션을 실행하면, Rails 모델 클래스에 `attr_accessor :title`이나 타입 선언을 따로 적지 않아도 Active Record가 스키마를 읽어 자동으로 `article.title`, `article.title=`, `article.title?` 메서드를 만들어 냅니다. 덕분에 DB 스키마와 애플리케이션 코드가 어긋나는 버그를 원천적으로 줄일 수 있습니다.

### 3. 오마카세(Omakase)와 아름다운 코드

Rails 창시자 DHH(David Heinemeier Hansson)는 Rails를 일식집의 **"오마카세(주방장 특선)"** 에 비유합니다. 개발 초기마다 "어떤 ORM을 쓸까? 어떤 테스트 도구를 쓸까? 어떤 폴더 구조를 만들까?"를 놓고 수일씩 토론하는 대신, Rails 팀이 검증한 최선의 기본 조합을 즉시 제공하고 비즈니스 문제 해결에 집중하게 합니다.

---

## 1.3 Rails의 MVC 아키텍처와 요청·응답 라이프사이클

Rails 애플리케이션은 **MVC(Model–View–Controller)** 패턴을 엄격하면서도 실용적으로 따릅니다. 아래 다이어그램은 브라우저의 HTTP 요청 하나가 Rails 8 내부를 거쳐 응답으로 돌아오는 전체 흐름을 보여 줍니다.

![Ruby on Rails 8 MVC 요청·응답 아키텍처](images/rails-mvc-architecture.svg)

각 계층의 책임을 표로 정리하면 다음과 같습니다.

| 계층 | Rails 모듈 | 주요 위치 | 핵심 책임 | 하지 말아야 할 일 |
| :--- | :--- | :--- | :--- | :--- |
| **Router** | Action Dispatch | `config/routes.rb` | HTTP 메서드+URL을 컨트롤러#액션에 매핑 | 비즈니스 로직 분기 |
| **Controller** | Action Controller | `app/controllers/` | 파라미터 검증, 인증/인가, 모델 호출, 응답 결정 | 복잡한 SQL·도메인 계산·HTML 조합 |
| **Model** | Active Record | `app/models/` | 도메인 로직, 유효성 검증, 연관관계, DB ORM | HTTP 요청(`params`, `session`) 참조 |
| **View** | Action View | `app/views/` | HTML(ERB), Turbo Stream, JSON 표현 렌더링 | DB 직접 조회(`Article.all` 등) |

### 요청 하나를 따라가 보기: `GET /articles/42`

사용자가 브라우저에서 `https://example.com/articles/42` 링크를 클릭했다고 가정해 봅시다.

1. **웹 서버 / 프록시 수신 (Thruster → Puma)**  
   앞단의 **Thruster**가 HTTP/2, 정적 자산 캐싱, Gzip/Brotli 압축을 처리한 뒤 동적 요청을 Ruby 애플리케이션 서버인 **Puma**로 전달합니다.
2. **Rack 미들웨어 체인 통과**  
   로깅, 보안 헤더, 세션 쿠키 복호화, CSRF 검증 준비 등 Rack 미들웨어가 순차적으로 실행됩니다.
3. **라우터 매칭 (`config/routes.rb`)**  
   `resources :articles` 규칙에 따라 `GET /articles/42` 요청이 `ArticlesController#show`로 매핑되고, `params[:id]`에 `"42"`가 채워집니다.
4. **컨트롤러 액션 실행 (`app/controllers/articles_controller.rb`)**  
   컨트롤러가 모델에게 `"42번 게시글을 가져와 달라"`고 요청합니다.
   ```ruby
   # app/controllers/articles_controller.rb
   class ArticlesController < ApplicationController
     def show
       @article = Article.find(params[:id])
     end
   end
   ```
5. **모델 & 데이터베이스 조회 (Active Record)**  
   `Article.find("42")`는 다음과 같은 파라미터화된 SQL을 생성해 DB에서 실행하고, 반환된 행을 `Article` Ruby 객체로 변환해 `@article`에 담습니다.
   ```sql
   SELECT "articles".* FROM "articles" WHERE "articles"."id" = ? LIMIT 1
   ```
6. **뷰 렌더링 (Action View / ERB)**  
   컨트롤러가 명시적인 `render`를 호출하지 않았으므로, 관례에 따라 `app/views/articles/show.html.erb`를 찾습니다. 이를 공통 레이아웃(`app/views/layouts/application.html.erb`)의 `<%= yield %>` 위치에 끼워 넣어 최종 HTML을 완성합니다.
7. **HTTP 응답 반환**  
   상태 코드 `200 OK`, `Content-Type: text/html; charset=utf-8` 헤더와 함께 완성된 HTML이 브라우저로 전송됩니다.

> **TIP**: Rack 미들웨어 스택이 실제로 어떻게 구성되어 있는지 궁금하다면 프로젝트 폴더에서 `bin/rails middleware`를 실행해 보세요. 요청이 컨트롤러에 닿기 전에 어떤 보안·세션 계층을 통과하는지 한눈에 볼 수 있습니다.

---

## 1.4 Hotwire 개요: SPA 없이 만드는 현대적 UI

기존 Rails 앱에서 "댓글을 작성했는데 페이지 전체가 깜빡이지 않고 바로 목록에 추가되게" 만들려면 별도의 JavaScript(React 등)와 JSON API를 작성해야 했습니다. Rails 8은 **Hotwire(HTML Over The Wire)** 를 기본 내장하여 이 문제를 완전히 다른 각도로 해결합니다.

핵심 아이디어는 단순합니다. **“브라우저로 JSON 데이터를 보내 클라이언트에서 HTML을 조립하는 대신, 서버가 이미 잘 만들던 HTML 조각을 네트워크로 보내 DOM의 필요한 부분만 교체하자.”**

![Hotwire 동작 흐름](images/rails-hotwire-flow.svg)

Hotwire는 네 가지 가벼운 도구로 구성됩니다.

| 구성 요소 | 역할 | 언제 사용하는가? |
| :--- | :--- | :--- |
| **Turbo Drive** | 링크 클릭·폼 제출을 가로채 `<body>`만 교체 | 별도 설정 없이 기본 활성화, 페이지 전환 속도 향상 |
| **Turbo Frames** | `<turbo-frame id="...">` 영역만 독립 갱신 | 인라인 편집, 탭 전환, 모달, 부분 페이지네이션 |
| **Turbo Streams** | `append`/`prepend`/`replace`/`remove` 명령으로 다중 영역 갱신 | 댓글 등록, 알림 배지 카운트 증가, 실시간 브로드캐스트 |
| **Stimulus** | HTML `data-*` 속성에 연결되는 최소한의 JS 컨트롤러 | 드롭다운 토글, 클립보드 복사, 디바운스 검색, 폼 UX |

```erb
<%# app/views/articles/show.html.erb (맛보기) %>
<%= turbo_frame_tag @article do %>
  <h1><%= @article.title %></h1>
  <p><%= @article.body %></p>
  <%= link_to "수정하기", edit_article_path(@article) %>
<% end %>
```

이 코드는 "수정하기" 링크를 클릭했을 때 페이지 전체를 새로고침하지 않고, 해당 `<turbo-frame>` 영역만 수정 폼으로 교체합니다. JavaScript를 **단 한 줄도 작성하지 않았는데도** SPA처럼 부드럽게 동작합니다. 자세한 활용법은 [8장. Hotwire: Turbo와 Stimulus](ch08-Hotwire_Turbo와Stimulus.md)에서 깊이 있게 다룹니다.

---

## 1.5 Rails가 사랑하는 Ruby 핵심 관용구 (입문자용)

Ruby가 처음인 독자를 위해 Rails 코드에서 하루에도 수십 번 보게 될 문법과 Active Support 확장 관용구를 정리했습니다.

```ruby
# 1. 심볼(Symbol): 불변 식별자. 해시 키·옵션 이름에 자주 사용
status = :published
user = { name: "지민", role: :admin }

# 2. 블록(Block): 메서드에 전달하는 코드 묶음 (do ... end / { ... })
[1, 2, 3].map { |n| n * 2 } # => [2, 4, 6]

# 3. 괄호 생략 & 키워드 인자: 자연어처럼 읽히는 DSL 스타일
validates :title, presence: true, length: { maximum: 100 }
redirect_to articles_path, notice: "게시글이 등록되었습니다."

# 4. 조건식 후치 문법 (Modifier if / unless)
return head :unauthorized unless current_user

# 5. 문자열 보간 (큰따옴표에서만 동작)
greeting = "안녕하세요, #{user[:name]}님!"

# 6. 프레디케이트(?)와 뱅(!) 메서드 관례
article.persisted?   # true/false 반환 관례
article.save!        # 실패 시 false 대신 예외(RecordInvalid) 발생

# 7. Active Support가 제공하는 직관적인 시간·문자열 확장
3.days.from_now      # 현재로부터 3일 뒤 Time 객체
"blog_post".pluralize # => "blog_posts"
"".blank?            # => true
"Rails".present?     # => true
```

> **WARNING**: Ruby에서 `false`와 `nil`을 제외한 **모든 값**(`0`, `""`, `[]`, `{}`)은 조건식에서 참(truthy)으로 평가됩니다. JavaScript나 Python 경험자가 가장 자주 실수하는 부분이므로, 빈 배열이나 빈 문자열을 검사할 때는 반드시 `.empty?` 또는 Rails 확장 메서드 `.blank?` / `.present?`를 사용하세요.

---

## 1.6 주요 웹 프레임워크와 Rails 8 비교

다른 생태계에서 넘어오는 독자라면 기존 경험과 Rails 8의 위치를 비교해 두는 것이 큰 도움이 됩니다.

| 비교 항목 | Rails 8 (Ruby) | Django (Python) | Spring Boot (Java) | Next.js (TS/Node) |
| :--- | :--- | :--- | :--- | :--- |
| **핵심 철학** | CoC · DRY · Omakase | Batteries Included | 엔터프라이즈 DI/명시성 | React 풀스택 컴포넌트 |
| **ORM** | Active Record 내장 | Django ORM 내장 | JPA / Hibernate | 별도 선택 (Prisma/Drizzle) |
| **기본 UI 전략** | Hotwire (HTML over Wire) | 템플릿 엔진 (SSR) | Thymeleaf 또는 API 분리 | React Server/Client |
| **큐·캐시·WS** | Solid 삼총사 내장 | Celery/Redis 별도 구성 | Redis/RabbitMQ 등 별도 | 외부 서비스 의존 |
| **배포 도구** | Kamal 2 기본 포함 | 별도 구성 | Docker/K8s 별도 | Vercel 등 PaaS 중심 |
| **생산성 특징** | MVP~중견 서비스 초고속 | 관리자·데이터 과학 강점 | 대규모 분산·타입 안정성 | JS/TS 단일 언어 팀 유리 |

---

## 1.7 베스트 프랙티스와 흔한 함정

### 베스트 프랙티스
- **Skinny Controller, Fat Model(또는 Service/Form Object)**: 컨트롤러는 HTTP 흐름 제어만 담당하고, 도메인 규칙은 모델이나 순수 Ruby 객체(PORO)로 분리합니다.
- **관례를 존중하라**: 특별한 이유가 없다면 파일명, 복수형 테이블명, RESTful 액션 이름을 Rails 관례대로 맞춥니다. 팀원 누구나 1초 만에 파일 위치를 찾을 수 있습니다.
- **Rails 8 기본 스택으로 시작하라**: 프로젝트 첫날부터 마이크로서비스, 별도 Redis 클러스터, 복잡한 SPA 번들러를 도입하지 말고, 실제로 병목이 생길 때 확장합니다.

### 흔한 함정
- **뷰에서 DB 쿼리 실행**: ERB 템플릿 안에서 `Comment.where(article_id: @article.id)`처럼 직접 쿼리를 날리면 유지보수가 어려워지고 N+1 성능 문제가 쉽게 발생합니다. 조회는 항상 컨트롤러에서 준비합니다.
- **프레임워크 마법에 의존한 채 원리를 모름**: `resources :articles`가 어떤 경로와 메서드를 만드는지 모른다면 디버깅이 막막합니다. 항상 `bin/rails routes`와 개발 서버 로그(`log/development.log`)를 확인하는 습관을 들이세요.

---

## 요약

1. **Rails 8.0**은 Solid Queue·Solid Cache·Solid Cable, 내장 인증 생성기, Propshaft, Thruster, Kamal 2를 기본으로 제공하여 "No PaaS Required" 풀스택 경험을 구현합니다.
2. **CoC(설정보다 관례)**, **DRY(반복 금지)**, **Omakase** 철학이 보일러플레이트를 줄이고 높은 개발 생산성을 가능하게 합니다.
3. HTTP 요청은 **Thruster/Puma → Rack → Router → Controller → Model(DB) → View → HTTP 응답**의 명확한 MVC 파이프라인을 따라 처리됩니다.
4. **Hotwire**(Turbo Drive, Frames, Streams, Stimulus)는 서버가 렌더링한 HTML을 전송해 최소한의 JavaScript로 SPA급 반응 속도를 구현합니다.

---

## 연습문제

1. **관례 추론 연습**: `ProjectTask`라는 모델을 만든다고 가정할 때, Rails 관례에 따른 다음 항목의 정확한 이름을 적어 보세요.
   - 모델 파일 경로
   - 데이터베이스 테이블명
   - 컨트롤러 파일 경로 및 클래스명
   - 목록 페이지 뷰 템플릿 경로
2. **MVC 책임 분류**: 다음 요구사항을 각각 Model, View, Controller 중 어느 계층에 두는 것이 가장 적절한지 설명해 보세요.
   - (a) 게시글 제목이 5자 이상인지 검사한다.
   - (b) 로그인하지 않은 사용자를 로그인 페이지로 리다이렉트한다.
   - (c) 작성일을 `"2026년 12월 24일"` 형식으로 화면에 표시한다.
3. **Ruby 평가 결과 예측**: 다음 표현식의 결과를 머릿속으로 예측해 보고, `irb` 터미널에서 직접 확인해 보세요.
   - `0 ? "참" : "거짓"`
   - `"".nil?` vs `"".empty?`
   - `[10, 20, 30].select { |n| n >= 20 }`
4. **아키텍처 비교**: JSON API + React SPA 방식과 Rails 8 + Hotwire 방식을 비교해, 어떤 프로젝트 유형에서 각각이 유리한지 3~4줄로 정리해 보세요.

---

[📖 목차](00-목차.md) | [다음: 2장. 개발 환경과 첫 프로젝트 ▶](ch02-개발환경과첫프로젝트.md)
