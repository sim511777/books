# 17장. 보안 하드닝과 Kamal 2 배포

[◀ 이전: 16장. 테스트: Minitest와 RSpec실전](ch16-테스트_Minitest와RSpec실전.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 팀 협업 이슈 트래커 프로젝트 ▶](ch18-실전팀협업이슈트래커프로젝트.md)

완벽한 기능을 구현해도 보안 설정이 느슨하거나 배포 파이프라인이 불안정하면 프로덕션 사고로 이어집니다. Rails 8은 "안전한 기본값(Secure by Default)"과 "클라우드 벤더 종속 없는 단순한 배포(No-PaaS)"를 전면으로 내세우며 **Thruster**와 **Kamal 2**를 기본 스택에 통합했습니다.

이 장에서는 실무에서 반드시 점검해야 할 Rails 보안 하드닝 기법, 정적 보안 분석(`Brakeman`, `bundler-audit`), 그리고 **Docker + Thruster + Kamal 2**를 이용해 무중단 HTTPS 배포를 완성하는 전 과정을 다룹니다.

---

## 1. Rails 8 핵심 보안 하드닝

Rails는 기본적으로 SQL 인젝션, CSRF, XSS 방어 장치를 내장하고 있지만, 개발자가 설정을 무력화하거나 잘못된 메서드를 쓰면 취약점이 생깁니다.

### 1.1 주요 웹 취약점과 Rails 방어 패턴

| 취약점 | 위험한 패턴 (금지) | 안전한 Rails 패턴 (권장) |
| :--- | :--- | :--- |
| SQL 인젝션 | `User.where("email = '#{params[:email]}'")` | `User.where(email: params[:email])` 또는 플레이스홀더 `?` |
| XSS | `<%= raw comment.body %>` / `<%== user_input %>` | `<%= comment.body %>` (자동 이스케이프), `sanitize(html, tags: ...)` |
| CSRF | `skip_before_action :verify_authenticity_token` 남용 | 기본 `csrf_meta_tags` + Turbo/Fetch `X-CSRF-Token` 유지 |
| Mass Assignment | `params.require(:user).permit!` | Rails 8 `params.expect(user: [:name, :email])` |
| 오픈 리다이렉트 | `redirect_to params[:next]` | `redirect_to url_from(params[:next]) \|\| root_path` |
| 안전하지 않은 동적 실행 | `params[:class].constantize.find(id)` | 화이트리스트 매핑(`ALLOWED_TYPES.fetch(params[:type])`) |

> [!CAUTION]
> `params.permit!`은 모든 파라미터를 허용하므로 `role: "admin"` 같은 권한 상승 공격에 취약합니다. Rails 8에서는 구조적 검증까지 수행하는 **`params.expect`** 사용을 표준으로 삼으세요.

### 1.2 Content Security Policy(CSP) 활성화

XSS 피해를 최소화하는 마지막 방어선이 **CSP**입니다. `config/initializers/content_security_policy.rb`의 주석을 해제하고 앱의 리소스 출처에 맞게 조정합니다.

```ruby
# config/initializers/content_security_policy.rb
Rails.application.configure do
  config.content_security_policy do |policy|
    policy.default_src :self, :https
    policy.font_src    :self, :https, :data
    policy.img_src     :self, :https, :data, :blob
    policy.object_src  :none
    policy.script_src  :self, :https
    policy.style_src   :self, :https
    # Action Cable WebSocket 연결 허용
    policy.connect_src :self, :https, "wss:"
  end

  # 인라인 스크립트를 허용하기 위한 요청별 nonce 생성
  config.content_security_policy_nonce_generator = ->(request) { request.session.id.to_s }
  config.content_security_policy_nonce_directives = %w[script-src]

  # 초기 도입 시에는 report_only로 위반 로그를 먼저 확인하세요
  # config.content_security_policy_report_only = true
end
```

### 1.3 Rails 8 내장 Rate Limiting

별도의 Redis나 Rack::Attack 설정 없이도 컨트롤러에 **`rate_limit`** 한 줄만으로 무차별 대입(Brute-force) 공격을 차단할 수 있습니다. (내부적으로 Solid Cache를 저장소로 활용합니다.)

```ruby
# app/controllers/sessions_controller.rb
class SessionsController < ApplicationController
  allow_unauthenticated_access only: %i[new create]

  # 3분 내 10회 초과 로그인 시도 시 요청 차단
  rate_limit to: 10, within: 3.minutes, only: :create, with: -> {
    redirect_to new_session_url, alert: "로그인 시도가 너무 많습니다. 잠시 후 다시 시도하세요."
  }

  def create
    if user = User.authenticate_by(params.permit(:email_address, :password))
      start_new_session_for user
      redirect_to after_authentication_url
    else
      redirect_to new_session_path, alert: "이메일 또는 비밀번호가 올바르지 않습니다."
    end
  end
end
```

### 1.4 쿠키·세션·HTTPS 보안 설정

`config/environments/production.rb`에서 프로덕션 전송 계층 보안을 반드시 확인합니다.

```ruby
# config/environments/production.rb
config.assume_ssl = true # kamal-proxy 등 리버스 프록시 뒤에서 HTTPS로 간주
config.force_ssl = true  # HTTP -> HTTPS 리다이렉트 및 HSTS, Secure 쿠키 강제

# 헬스체크(/up)는 내부 HTTP 요청이므로 SSL 리다이렉트 제외
config.ssl_options = { redirect: { exclude: ->(request) { request.path == "/up" } } }
```

### 1.5 정적 보안 분석: Brakeman과 bundler-audit

배포 전과 CI에서 자동으로 취약점을 스캔합니다.

```bash
# Rails 8 기본 포함: Brakeman 정적 분석
bin/brakeman --no-pager

# Gem CVE 취약점 점검
gem install bundler-audit
bundle-audit check --update

# 코드 스타일/보안 린트
bin/rubocop
```

```text
== Overview ==
Models: 8
Controllers: 12
Templates: 34
Errors: 0
Security Warnings: 0
```

> [!TIP]
> Secrets(`SECRET_KEY_BASE`, SMTP 비밀번호, API 키)는 절대 Git에 커밋하지 마세요. `bin/rails credentials:edit` 또는 Kamal의 `.kamal/secrets`로 암호화/분리 관리합니다.

---

## 2. Rails 8 프로덕션 아키텍처: Kamal 2 + Thruster

Kamal 2는 Docker 이미지 빌드부터 리버스 프록시(`kamal-proxy`), Let's Encrypt 자동 HTTPS 인증서 발급, 무중단 롤링 배포까지 단일 명령으로 처리합니다. Rails 8 컨테이너 내부에서는 **Thruster**가 Puma 앞단에서 HTTP/2, 정적 자산 캐싱, Gzip/Brotli 압축, `X-Sendfile`을 담당합니다.

```mermaid
flowchart LR
    U["사용자 브라우저\nHTTPS (443)"] --> KP["kamal-proxy\n자동 TLS(ACME) + 무중단 라우팅"]
    KP --> T1["컨테이너 v2 (신규)\nThruster -> Puma :80"]
    KP -.->|"헬스체크(/up) 통과 후 드레인"| T0["컨테이너 v1 (기존)\n종료 예정"]
    T1 --> DB["DB / SQLite 볼륨 또는 PostgreSQL"]
    T1 --> SQ["Solid Queue / Solid Cache / Solid Cable"]
```

---

## 3. 프로덕션 Dockerfile 이해하기

Rails 8이 생성하는 멀티스테이지 `Dockerfile`은 빌드 도구와 런타임 이미지를 분리해 이미지 크기를 크게 줄이고, 비루트(`rails`) 사용자로 안전하게 실행합니다.

```dockerfile
# Dockerfile (Rails 8 핵심 구조 발췌)
ARG RUBY_VERSION=3.3.6
FROM docker.io/library/ruby:$RUBY_VERSION-slim AS base

WORKDIR /rails

RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y curl libjemalloc2 libvips sqlite3 && \
    rm -rf /var/lib/apt/lists /var/cache/apt/archives

ENV RAILS_ENV="production" \
    BUNDLE_DEPLOYMENT="1" \
    BUNDLE_PATH="/usr/local/bundle" \
    BUNDLE_WITHOUT="development"

FROM base AS build

RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y build-essential git pkg-config && \
    rm -rf /var/lib/apt/lists /var/cache/apt/archives

COPY Gemfile Gemfile.lock ./
RUN bundle install && \
    rm -rf ~/.bundle/ "${BUNDLE_PATH}"/ruby/*/cache

COPY . .
RUN SECRET_KEY_BASE_DUMMY=1 ./bin/rails assets:precompile

FROM base
COPY --from=build "${BUNDLE_PATH}" "${BUNDLE_PATH}"
COPY --from=build /rails /rails

RUN groupadd --system --gid 1000 rails && \
    useradd rails --uid 1000 --gid 1000 --create-home --shell /bin/bash && \
    chown -R rails:rails db log storage tmp
USER 1000:1000

ENTRYPOINT ["/rails/bin/docker-entrypoint"]

EXPOSE 80
CMD ["./bin/thrust", "./bin/rails", "server"]
```

> [!IMPORTANT]
> `libjemalloc2`는 Ruby 메모리 단편화를 줄여 프로덕션 메모리 사용량을 안정화하고, `libvips`는 Active Storage 이미지 리사이징에 필수입니다.

---

## 4. Kamal 2 설정과 무중단 배포 실습

### 4.1 `config/deploy.yml` 작성

`rails new`로 생성한 `config/deploy.yml`을 실제 서버·도메인·레지스트리 정보에 맞게 수정합니다.

```yaml
# config/deploy.yml
service: issueflow
image: myorg/issueflow

servers:
  web:
    - 203.0.113.10
  # 규모가 커지면 별도 job 서버를 분리할 수 있습니다.
  # job:
  #   hosts:
  #     - 203.0.113.11
  #   cmd: bin/jobs

proxy:
  ssl: true
  host: issueflow.example.com
  healthcheck:
    path: /up
    interval: 2
    timeout: 5

registry:
  username: myorg
  password:
    - KAMAL_REGISTRY_PASSWORD

env:
  secret:
    - RAILS_MASTER_KEY
    - DATABASE_URL
  clear:
    # 단일 서버 소규모 배포 시 Puma 프로세스 내부에서 Solid Queue 실행
    SOLID_QUEUE_IN_PUMA: true
    WEB_CONCURRENCY: 2
    RAILS_LOG_LEVEL: info

volumes:
  - "issueflow_storage:/rails/storage"

asset_path: /rails/public/assets

builder:
  arch: amd64

aliases:
  console: app exec --interactive --reuse "bin/rails console"
  shell: app exec --interactive --reuse "bash"
  logs: app logs -f
  dbc: app exec --interactive --reuse "bin/rails dbconsole"
```

### 4.2 `.kamal/secrets` 관리

민감 정보는 환경 변수나 비밀번호 관리자(1Password, Doppler 등)에서 읽어오도록 설정합니다.

```bash
# .kamal/secrets
KAMAL_REGISTRY_PASSWORD=$KAMAL_REGISTRY_PASSWORD
RAILS_MASTER_KEY=$(cat config/master.key)
DATABASE_URL=$DATABASE_URL
```

### 4.3 액세서리(Accessories)로 PostgreSQL 운영하기

SQLite 대신 PostgreSQL을 단일 서버에 함께 띄우고 싶다면 `accessories` 블록을 활용합니다.

```yaml
# config/deploy.yml (추가)
accessories:
  db:
    image: postgres:16-alpine
    host: 203.0.113.10
    port: "127.0.0.1:5432:5432"
    env:
      clear:
        POSTGRES_USER: issueflow
        POSTGRES_DB: issueflow_production
      secret:
        - POSTGRES_PASSWORD
    directories:
      - data:/var/lib/postgresql/data
```

### 4.4 배포 실행과 운영 명령어

```bash
# 1) 최초 1회: 서버 Docker 설치, 프록시 기동, 액세서리 기동, 첫 배포
kamal setup

# 2) 이후 코드 변경 시: 이미지 빌드 -> 푸시 -> 헬스체크(/up) -> 무중단 교체
kamal deploy

# 3) 운영 중 자주 쓰는 별칭(aliases) 명령
kamal logs
kamal console
kamal dbc

# 4) 이전 배포 버전으로 즉시 롤백
kamal app details
kamal rollback <이전_이미지_태그>
```

---

## 5. 배포 체크리스트와 흔한 실수

| 항목 | 점검 내용 |
| :--- | :--- |
| 헬스체크 | `/up` 엔드포인트가 인증 없이 `200 OK`를 반환하는지 확인 |
| 영속 볼륨 | SQLite/Active Storage 로컬 파일 사용 시 `volumes` 마운트 누락 금지 |
| 자산 핑거프린트 | `asset_path` 설정으로 구버전 컨테이너에서 요청 중인 JS/CSS 404 방지 |
| DB 마이그레이션 | 파괴적 컬럼 삭제는 "코드 배포 → 다음 배포에서 컬럼 삭제" 2단계로 진행 |
| 보안 헤더 | `force_ssl`, `assume_ssl`, CSP, Rate Limiting 적용 여부 점검 |

> [!WARNING]
> **볼륨 누락 사고**: `issueflow_storage:/rails/storage`를 지정하지 않으면 재배포 때마다 SQLite DB 파일과 업로드된 첨부파일이 컨테이너와 함께 사라집니다.

---

## 요약

- Rails 8 보안의 핵심은 `params.expect`, 자동 이스케이프, CSP, `rate_limit`, `force_ssl`/`assume_ssl`, 그리고 `bin/brakeman` + `bundle-audit` 정적 점검입니다.
- **Thruster**는 Puma 앞단에서 HTTP/2, 압축, 정적 파일 서빙을 처리하며 멀티스테이지 `Dockerfile`은 비루트 사용자로 안전하게 실행됩니다.
- **Kamal 2**는 `config/deploy.yml`과 `.kamal/secrets`만으로 자동 HTTPS(`kamal-proxy`)와 무중단 롤링 배포, 롤백, 로그/콘솔 접속을 제공합니다.

---

## 연습문제

1. 자신의 앱에서 `bin/brakeman --no-pager`를 실행해 보고, 경고가 발생하면 원인과 해결 방법을 정리하세요.
2. 비밀번호 재설정 요청(`PasswordsController#create`)에 5분당 5회 제한의 `rate_limit`을 추가하세요.
3. 로컬에 `config/deploy.yml`을 작성하고, `kamal config` 명령으로 최종 병합된 배포 설정과 시크릿 누락 여부를 검증하세요.
4. 무중단 배포 중 사용자가 기존 컬럼을 참조할 때 오류가 나지 않도록 `remove_column` 마이그레이션을 2단계로 안전하게 수행하는 절차를 문서로 작성하세요.

[◀ 이전: 16장. 테스트: Minitest와 RSpec실전](ch16-테스트_Minitest와RSpec실전.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 팀 협업 이슈 트래커 프로젝트 ▶](ch18-실전팀협업이슈트래커프로젝트.md)
