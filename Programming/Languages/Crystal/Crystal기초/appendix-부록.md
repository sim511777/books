# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 고속 JSON API 서버 구축](ch18-실전프로젝트JSONAPI서버.md) | [목차](00-목차.md)

---

이 부록은 Crystal로 코드를 작성하거나 기존 Ruby 코드를 옮길 때 빠르게 찾아볼 수 있는 참고 자료 모음입니다. 핵심 문법 치트시트, Ruby와 Crystal의 주요 차이점, 표준 라이브러리 요약, CLI 명령어, 공식 학습 자료를 한눈에 정리했습니다.

---

## A.1 Crystal 문법 치트시트

### 변수, 상수, 기본 타입

```crystal
# 타입 추론 변수
name = "Crystal"
count = 42
ratio = 3.14
active = true

# 명시적 타입 지정 / 유니온 타입
age : Int32 = 28
maybe_name : String? = nil        # String | Nil 과 동일
value : Int32 | String = "hello"

# 상수 (대문자로 시작)
MAX_RETRIES = 3

# 문자(Char) vs 문자열(String)
ch = 'A'                          # Char (작은따옴표)
str = "안녕하세요 #{name}"         # String (큰따옴표, 보간 가능)
sym = :ok                         # Symbol
```

### 컬렉션

```crystal
arr = [1, 2, 3]                   # Array(Int32)
empty_arr = [] of String          # 빈 배열은 타입 명시 필수
arr << 4

hash = {"a" => 1, "b" => 2}       # Hash(String, Int32)
empty_hash = {} of Symbol => Int32
hash["c"]?                        # 키 없으면 nil (안전한 조회)

tuple = {1, "two", true}          # Tuple(Int32, String, Bool)
named = {id: 1, name: "Kim"}      # NamedTuple(id: Int32, name: String)
```

### 제어문과 `nil` 안전성

```crystal
if n = maybe_name
  # 이 블록 안에서는 n의 타입이 String으로 좁혀집니다.
  puts n.upcase
end

case value
when Int32  then puts "정수: #{value + 1}"
when String then puts "문자열 길이: #{value.size}"
end

unless active
  puts "비활성 상태"
end

result = maybe_name.try(&.size) || 0
```

### 메서드, 오버로딩, 블록, `Proc`

```crystal
def greet(name : String, greeting : String = "안녕") : String
  "#{greeting}, #{name}!"
end

def add(a : Int32, b : Int32) : Int32
  a + b
end

def add(a : Float64, b : Float64) : Float64
  a + b
end

# 블록과 yield
def with_timer(&)
  start = Time.monotonic
  result = yield
  puts "소요: #{(Time.monotonic - start).total_milliseconds}ms"
  result
end

# Proc (일급 함수)
double = ->(x : Int32) { x * 2 }
double.call(5) # => 10
```

### `class`, `struct`, `enum`, `module`, 제네릭

```crystal
enum Role
  Admin
  Member
  Guest
end

module Timestamped
  getter created_at : Time = Time.utc
end

class User
  include Timestamped
  property name : String
  getter role : Role

  def initialize(@name : String, @role : Role = Role::Member)
  end
end

struct Point
  getter x : Float64
  getter y : Float64

  def initialize(@x : Float64, @y : Float64)
  end
end

class Box(T)
  getter value : T

  def initialize(@value : T)
  end
end
```

### 예외 처리, 동시성, C 바인딩

```crystal
# 예외 처리
begin
  risky_call
rescue ex : IO::Error
  puts "I/O 오류: #{ex.message}"
ensure
  cleanup
end

# Fiber & Channel
ch = Channel(Int32).new
spawn do
  ch.send(42)
end
puts ch.receive # => 42

# C 바인딩
@[Link("m")]
lib LibM
  fun sqrt(x : Float64) : Float64
end
puts LibM.sqrt(9.0) # => 3.0
```

---

## A.2 Ruby ↔ Crystal 주요 차이점

Crystal은 Ruby에서 많은 영감을 받았지만, 정적 타입 컴파일 언어로서의 특성을 지키기 위해 의도적으로 다른 선택을 한 부분이 있습니다.

| 항목 | Ruby | Crystal |
| --- | --- | --- |
| 실행 방식 | 인터프리터 / JIT (YJIT 등) | LLVM 기반 정적 네이티브 컴파일 |
| 타입 시스템 | 동적 타이핑 | 정적 타이핑 + 타입 추론 + 유니온 타입 |
| `nil` 안전성 | 런타임 `NoMethodError` 발생 가능 | 컴파일 타임에 `Nil` 가능성 검사 |
| 문자와 문자열 | `'a'`도 길이 1인 `String` | `'a'`는 `Char`, `"a"`만 `String` (큰따옴표만 문자열) |
| 빈 컬렉션 | `[]`, `{}`만으로 생성 가능 | 타입 추론이 안 되면 `[] of T`, `{} of K => V` 필수 |
| 해시 키 접근 | `h[:missing]` → `nil` | `h[:missing]` → 예외, `h[:missing]?` → `nil` |
| 값 타입 | 모두 객체(참조 타입) | `class`(참조 타입)와 `struct`(값 타입) 구분 |
| 메서드 오버로딩 | 미지원 (나중 정의가 덮어씀) | 인자 타입/개수 기반 정적 오버로딩 지원 |
| 메타프로그래밍 | `method_missing`, `define_method`, `eval` (런타임) | `macro` (컴파일 타임 코드 생성) |
| 동시성 | `Thread`, `Fiber`, `Ractor` (GVL 존재) | 경량 `Fiber` + `Channel` (CSP 스타일) |
| C 확장 | C API 확장 모듈 작성 (`extconf.rb`) | 언어 내장 `lib` / `fun` / `@[Link]` 직접 바인딩 |
| 패키지 관리자 | `Bundler` / `Gemfile` / RubyGems | `shards` / `shard.yml` / Git 저장소 기반 |
| 테스트 프레임워크 | `Minitest`, `RSpec` (외부/표준) | 내장 `spec` (`crystal spec`) |
| 포매터 / 문서 도구 | `RuboCop`, `YARD` (외부) | 내장 `crystal tool format`, `crystal docs` |

---

## A.3 표준 라이브러리 요약

Crystal은 외부 패키지 없이도 실무에 필요한 다양한 표준 라이브러리를 제공합니다.

| `require` 경로 | 주요 클래스/모듈 | 용도 |
| --- | --- | --- |
| (기본 내장) | `Object`, `String`, `Array`, `Hash`, `Tuple`, `NamedTuple`, `Channel`, `Fiber`, `Time` | 핵심 언어 타입과 기본 동시성 |
| `json` | `JSON`, `JSON::Serializable`, `JSON::Builder` | 고속 JSON 파싱·직렬화·스트리밍 |
| `yaml` | `YAML`, `YAML::Serializable` | YAML 설정 파일 파싱·직렬화 |
| `csv` | `CSV`, `CSV::Builder` | CSV 데이터 읽기·쓰기 |
| `http/server` | `HTTP::Server`, `HTTP::Handler`, `HTTP::Server::Context` | 웹 서버 및 미들웨어 구축 |
| `http/client` | `HTTP::Client` | HTTP/HTTPS 요청 클라이언트 |
| `uri` | `URI`, `URI::Params` | URL 파싱과 쿼리 파라미터 인코딩/디코딩 |
| `socket` | `TCPSocket`, `TCPServer`, `UDPSocket`, `UNIXSocket` | 저수준 네트워크 소켓 프로그래밍 |
| `file_utils` | `FileUtils` | 디렉터리 생성, 파일 복사·이동·삭제 |
| `option_parser` | `OptionParser` | CLI 옵션 및 플래그 파싱 |
| `process` | `Process` | 외부 프로세스 실행, 파이프, 종료 제어 |
| `log` | `Log` | 구조화된 비동기 로깅 |
| `spec` | `describe`, `it`, `should`, `expect_raises` | BDD 스타일 테스트 프레임워크 |
| `sync/mutex` (또는 `mutex`) | `Mutex` | Fiber/스레드 간 임계 영역 동기화 |
| `digest` / `crypto/subtle` | `Digest::SHA256`, `Crypto::Subtle` | 해시 계산 및 상수 시간 문자열 비교 |
| `compress/gzip` | `Compress::Gzip::Reader`, `Writer` | gzip 압축·해제 스트림 |
| `openssl` | `OpenSSL::SSL` | TLS/SSL 암호화 통신 |

---

## A.4 유용한 CLI 명령어 모음

| 명령어 | 설명 |
| --- | --- |
| `crystal run src/app.cr` | 컴파일 후 즉시 실행 (개발용) |
| `crystal build src/app.cr` | 현재 디렉터리에 실행 파일 생성 |
| `crystal build --release --no-debug src/app.cr -o bin/app` | 운영 배포용 최적화 빌드 |
| `crystal build --release --static src/app.cr` | 정적 링크 단일 바이너리 생성 (Alpine Linux 권장) |
| `crystal eval 'puts 1 + 2'` | 한 줄 코드를 파일 없이 즉시 실행 |
| `crystal init app my_app` | 새 애플리케이션 프로젝트 스캐폴드 생성 |
| `crystal init lib my_lib` | 새 라이브러리(shard) 프로젝트 스캐폴드 생성 |
| `crystal spec` | `spec/` 디렉터리의 테스트 실행 |
| `crystal tool format` | 프로젝트 코드 자동 포매팅 |
| `crystal tool format --check` | 포매팅 규칙 준수 여부 검사 (CI용) |
| `crystal docs` | 코드 주석 기반 HTML API 문서 생성 |
| `crystal --version` | 설치된 Crystal 및 LLVM 버전 확인 |
| `shards install` | `shard.yml` 의존성 설치 |
| `shards update` | 의존성 업데이트 및 `shard.lock` 갱신 |
| `shards build --production --release` | 개발 의존성을 제외하고 릴리스 타깃 빌드 |

---

## A.5 공식 문서와 참고 자료

- **Crystal 공식 홈페이지**: `https://crystal-lang.org/` — 언어 소개, 설치 가이드, 릴리스 노트
- **Crystal 공식 API 문서**: `https://crystal-lang.org/api/` — 모든 표준 라이브러리 클래스·메서드 레퍼런스
- **Crystal Language Reference**: `https://crystal-lang.org/reference/` — 문법, 타입 시스템, 매크로, C 바인딩 공식 명세
- **Crystal 공식 포럼**: `https://forum.crystal-lang.org/` — 질문·답변 및 커뮤니티 토론
- **Awesome Crystal**: `https://github.com/veelenga/awesome-crystal` — 분야별 우수 shard 큐레이션 목록
- **Ameba** (`crystal-ameba/ameba`): Crystal 정적 코드 분석 및 린터 도구
- **Kemal** (`kemalcr/kemal`): Sinatra 스타일의 경량 Crystal 웹 프레임워크
- **Lucky** (`luckyframework/lucky`): 타입 안전성을 극대화한 풀스택 Crystal 웹 프레임워크
- **Athena** (`athena-framework/athena`): 애노테이션 기반의 모듈형 Crystal 웹 프레임워크

---

📖 [◀ 이전: 18장. 실전 프로젝트: 고속 JSON API 서버 구축](ch18-실전프로젝트JSONAPI서버.md) | [목차](00-목차.md)
