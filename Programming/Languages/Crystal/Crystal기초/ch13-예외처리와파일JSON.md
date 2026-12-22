# 13장. 예외 처리와 안전한 파일/JSON 입출력

📖 [◀ 이전: 12장. 제네릭(Generics)과 타입 제한](ch12-제네릭과타입제한.md) | [목차](00-목차.md) | [다음: 14장. Fiber와 Channel 동시성 프로그래밍 ▶](ch14-Fiber와Channel동시성.md)

---

실무 프로그램은 언제든 예상치 못한 상황을 만납니다. 설정 파일이 지워졌을 수도 있고, 네트워크로 받은 JSON 형식이 깨졌을 수도 있으며, 사용자가 숫자 자리에 문자열을 입력할 수도 있습니다. Crystal은 `nil` 안전성(5장)과 컴파일 타임 타입 검사로 많은 버그를 실행 전에 차단하지만, **런타임에 외부 세계와 상호작용할 때 발생하는 실패**는 예외(Exception) 처리와 안전한 입출력 패턴으로 다루어야 합니다.

이 장에서는 Crystal의 예외 계층 구조와 `begin`/`rescue`/`ensure` 문법, 사용자 정의 예외 설계 방법, 그리고 실무에서 가장 자주 쓰이는 **파일 입출력(`File`, `Dir`, `Path`)과 JSON 직렬화/역직렬화(`JSON::Any`, `JSON::Serializable`)**를 안전하고 관용적으로 작성하는 방법을 살펴봅니다.

## 13.1 Crystal의 예외 철학과 계층 구조

Crystal은 예외를 **복구하기 어려운 오류나 정상 흐름을 벗어난 상황**에 사용하도록 권장합니다. 반대로 "해시에서 키를 못 찾음", "문자열을 정수로 바꿀 수 없음"처럼 흔히 일어나는 실패에는 예외를 던지는 대신 `Nil`을 반환하는 `?` 접미사 메서드를 제공합니다.

| 상황 | 예외를 던지는 메서드 | `Nil`을 반환하는 안전한 메서드 |
| --- | --- | --- |
| 문자열 → 정수 변환 | `"abc".to_i` (`ArgumentError`) | `"abc".to_i?` (`nil`) |
| 배열/해시 인덱스 조회 | `hash["missing"]` (`KeyError`) | `hash["missing"]?` (`nil`) |
| 배열 첫/마지막 요소 | `arr.first` (`Enumerable::EmptyError`) | `arr.first?` (`nil`) |
| 정규식 매칭 | `"a"[/\d+/]` (`IndexError`) | `"a"[/\d+/]?` (`nil`) |

> **참고**: Crystal에는 Ruby와 같은 `throw`/`catch`가 없으며, 예외 기반 제어 흐름은 성능과 가독성 모두에 불리합니다. "정상적으로 발생할 수 있는 없음(absence)"은 유니온 타입(`T | Nil`)과 `?` 메서드로, "계약 위반이나 외부 자원 실패"는 예외로 구분하는 것이 Crystal의 핵심 관용구입니다.

Crystal의 모든 예외는 `Exception` 클래스를 상속합니다. 주요 내장 예외 계층은 다음과 같습니다.

- `Exception`
  - `RuntimeError` — `raise "메시지"`처럼 클래스를 지정하지 않고 발생시킬 때 생성되는 기본 예외
  - `ArgumentError` — 잘못된 인자 값이 전달된 경우
  - `KeyError` — 해시나 딕셔너리에 키가 없는 경우
  - `IndexError` — 배열/문자열 범위 초과
  - `DivisionByZeroError` — 0으로 나누기
  - `IO::Error` — 입출력 전반의 오류
    - `File::Error` → `File::NotFoundError`, `File::AccessDeniedError`, `File::AlreadyExistsError` 등
  - `JSON::ParseException` — JSON 문법이 잘못된 경우
  - `JSON::SerializableError` — JSON 타입/필드가 `JSON::Serializable` 구조와 맞지 않는 경우

## 13.2 `begin` / `rescue` / `else` / `ensure`

예외를 포착하고 정리 작업을 수행하는 기본 구조는 `begin ... rescue ... else ... ensure ... end`입니다.

```crystal
def parse_ratio(raw : String) : Float64?
  begin
    parts = raw.split("/")
    raise ArgumentError.new("형식은 '분자/분모'여야 합니다: #{raw}") unless parts.size == 2

    numerator = parts[0].strip.to_i
    denominator = parts[1].strip.to_i
    raise DivisionByZeroError.new("분모는 0일 수 없습니다") if denominator == 0

    numerator.to_f / denominator
  rescue ex : ArgumentError
    puts "[인자 오류] #{ex.message}"
    nil
  rescue ex : DivisionByZeroError
    puts "[계산 오류] #{ex.message}"
    nil
  rescue ex
    puts "[알 수 없는 오류] #{ex.class}: #{ex.message}"
    nil
  else
    # 예외가 발생하지 않았을 때만 실행할 후처리가 있다면 여기에 작성
    # (주의: else 블록의 마지막 표현식이 전체 begin 블록의 반환값이 됨!)
  ensure
    puts "parse_ratio 호출 완료: #{raw}"
  end
end

puts parse_ratio("3 / 4").inspect
puts parse_ratio("10 / 0").inspect
puts parse_ratio("abc").inspect
```

예외 절에서 중요한 포인트가 몇 가지 있습니다.

1. **타입 지정 `rescue`**: `rescue ex : ArgumentError`처럼 예외 타입을 명시하면 해당 타입(및 하위 클래스)만 잡습니다. Crystal에서는 `rescue`만 쓰고 타입을 생략하면 `Exception`의 하위 클래스 중 `StandardError`가 따로 없이 **대부분의 `Exception`을 포착**하므로, 가능하면 구체적인 타입을 지정하는 것이 안전합니다.
2. **여러 예외를 한 번에 처리**: `rescue ex : ArgumentError | KeyError`처럼 유니온 타입 문법을 그대로 사용할 수 있습니다.
3. **`else` 블록의 반환값**: 위 예제에서 `else` 블록이 비어 있으면 `nil`이 반환되어 버립니다! `else`는 예외가 없을 때만 실행되며, `else`가 존재하면 `begin` 본문의 값 대신 `else` 블록의 마지막 값이 전체 결과가 됩니다. 단순 반환이 목적이라면 `else`를 생략하세요.
4. **`ensure` 블록**: 예외 발생 여부나 `return` 여부와 무관하게 **반드시 실행**됩니다. 파일 닫기, 잠금 해제, 임시 파일 삭제 같은 정리 작업에 사용합니다.

위 예제의 `else`를 제거한 뒤 실행하면 정상적으로 `0.75`, `nil`, `nil`이 반환됩니다.

### 메서드 수준 `rescue`와 인라인 `rescue`

메서드 전체가 예외 처리 대상이라면 `begin`과 `end`를 생략하고 `def` 본문에 곧바로 `rescue`와 `ensure`를 쓸 수 있습니다.

```crystal
def fetch_port(env : Hash(String, String)) : Int32
  env["PORT"].to_i
rescue KeyError
  8080
rescue ex : ArgumentError
  STDERR.puts "잘못된 PORT 값(#{env["PORT"]?}): #{ex.message}"
  8080
end

puts fetch_port({"PORT" => "3000"}) # => 3000
puts fetch_port({} of String => String) # => 8080
puts fetch_port({"PORT" => "abc"})  # => 8080 (STDERR에 경고 출력)
```

짧은 표현식에는 후위(inline) `rescue`도 가능하지만, **어떤 예외인지 구분하지 않고 삼켜 버리기 때문에** 꼭 필요한 곳에만 제한적으로 사용하는 것이 좋습니다.

```crystal
# 간단한 기본값 대체 (권장: 가능하면 to_i? 사용)
port = ENV["PORT"]?.try(&.to_i?) || 8080
```

## 13.3 예외 발생(`raise`), 재발생, 사용자 정의 예외

### `raise`와 예외 재발생

`raise`에는 문자열이나 예외 인스턴스를 전달할 수 있습니다. `rescue` 블록 안에서 인자 없이 `raise`를 호출하면 방금 잡은 예외를 백트레이스(backtrace)를 보존한 채 그대로 상위로 다시 던집니다.

```crystal
def process_order(order_id : String)
  # 작업 수행 중 오류 발생 가정
  raise "결제 서버 응답 없음 (order=#{order_id})"
rescue ex
  STDERR.puts "[로그] 주문 처리 실패: #{ex.message}"
  raise # 원래 예외와 백트레이스를 유지한 채 상위로 전파
end
```

### 사용자 정의 예외 계층 설계

애플리케이션이나 라이브러리가 커지면 도메인별 예외 클래스를 정의하는 것이 좋습니다. 공통 부모 예외를 두고 세부 예외를 파생시키면 호출자가 원하는 수준(전체 도메인 오류 또는 특정 오류)으로 잡아낼 수 있습니다.

```crystal
class ConfigError < Exception
end

class MissingKeyError < ConfigError
  getter key : String

  def initialize(@key : String)
    super("필수 설정 키가 없습니다: #{@key}")
  end
end

class InvalidValueError < ConfigError
  getter key : String
  getter value : String

  def initialize(@key : String, @value : String, reason : String)
    super("설정 '#{@key}'의 값 '#{@value}'이(가) 올바르지 않습니다: #{reason}")
  end
end

def require_positive_int(config : Hash(String, String), key : String) : Int32
  raw = config[key]?
  raise MissingKeyError.new(key) unless raw

  value = raw.to_i?
  raise InvalidValueError.new(key, raw, "정수여야 합니다") unless value
  raise InvalidValueError.new(key, raw, "양수여야 합니다") if value <= 0

  value
end

cfg = {"timeout" => "-5"}

begin
  timeout = require_positive_int(cfg, "timeout")
  puts "timeout = #{timeout}"
rescue ex : MissingKeyError
  puts "누락된 키: #{ex.key}"
rescue ex : InvalidValueError
  puts "잘못된 값: #{ex.key}=#{ex.value} (#{ex.message})"
rescue ex : ConfigError
  puts "기타 설정 오류: #{ex.message}"
end
```

실행 결과:

```text
잘못된 값: timeout=-5 (설정 'timeout'의 값 '-5'이(가) 올바르지 않습니다: 양수여야 합니다)
```

커스텀 예외에 `getter` 필드를 추가하면 호출자가 메시지를 문자열로 파싱하지 않고도 오류 메타데이터를 타입 안전하게 활용할 수 있습니다.

## 13.4 안전한 파일 입출력 (`File`, `Dir`, `Path`)

Crystal의 표준 라이브러리는 파일과 디렉터리 작업을 위한 풍부하고 안전한 API를 제공합니다.

### `Path`로 OS 독립적 경로 다루기

문자열을 `"/"`로 이어 붙이는 대신 `Path` 구조체를 사용하면 경로 정규화, 확장자 추출, 부모 디렉터리 계산이 깔끔해집니다.

```crystal
log_dir = Path["var", "log", "myapp"]
log_file = log_dir / "server.log"

puts log_file            # => var/log/myapp/server.log
puts log_file.basename   # => server.log
puts log_file.stem       # => server
puts log_file.extension  # => .log
puts log_file.dirname    # => var/log/myapp
puts log_file.expand     # => /현재/작업/경로/var/log/myapp/server.log
```

### 블록 형식 `File.open`으로 자원 누수 방지

파일을 열고 직접 `close`를 호출하면 중간에 예외가 발생했을 때 파일 디스크립터가 닫히지 않을 수 있습니다. Crystal의 `File.open`에 **블록을 전달하면 블록이 끝나는 순간(예외 발생 포함) 자동으로 파일을 닫아 줍니다**.

```crystal
# 전체 읽기/쓰기 간편 메서드
File.write("greeting.txt", "안녕하세요, Crystal!\n두 번째 줄입니다.\n")
content = File.read("greeting.txt")
puts content

# 대용량 파일은 한 줄씩 스트리밍 처리 (메모리 절약)
File.open("greeting.txt", "r") do |file|
  file.each_line.with_index(1) do |line, no|
    puts "#{no}: #{line}"
  end
end

# File.each_line 단축형도 동일하게 안전하게 파일을 닫음
lines = [] of String
File.each_line("greeting.txt") do |line|
  lines << line.strip
end
puts "총 #{lines.size}줄"
```

### TOCTOU 함정 피하기: `exists?` 검사 대신 예외 처리

초보자가 자주 작성하는 패턴 중 하나가 아래와 같습니다.

```crystal
# 주의: exists? 확인과 read 사이에 다른 프로세스가 파일을 삭제할 수 있음(TOCTOU)
if File.exists?("config.txt")
  data = File.read("config.txt")
end
```

`File.exists?`로 확인한 직후에 파일을 읽으면 그 찰나에 파일이 삭제되거나 권한이 바뀔 수 있습니다(Time-Of-Check to Time-Of-Use 경쟁 상태). 가장 안전한 방법은 **곧바로 읽기/열기를 시도하고 `File::NotFoundError` 등을 `rescue`로 처리**하는 것입니다.

```crystal
def read_optional_file(path : Path | String) : String?
  File.read(path)
rescue File::NotFoundError
  nil
rescue ex : File::AccessDeniedError
  STDERR.puts "권한 부족: #{path} (#{ex.message})"
  nil
end

if text = read_optional_file("maybe_missing.txt")
  puts "읽은 길이: #{text.size}"
else
  puts "파일을 읽을 수 없으므로 기본값을 사용합니다."
end
```

### 디렉터리 생성과 안전한 쓰기(원자적 교체)

설정 파일이나 상태 파일을 덮어쓸 때 도중에 프로그램이 종료되면 파일이 반쯤 쓰인 채 손상될 수 있습니다. 임시 파일에 먼저 쓴 뒤 `File.rename`으로 교체하면 같은 파일 시스템 안에서 원자적으로(atomically) 파일을 갱신할 수 있습니다.

```crystal
def atomic_write(path : Path, content : String)
  Dir.mkdir_p(path.dirname)
  tmp_path = Path["#{path}.tmp.#{Process.pid}"]

  File.open(tmp_path, "w") do |file|
    file.print(content)
    file.flush
  end

  File.rename(tmp_path, path)
rescue ex
  File.delete?(tmp_path) if tmp_path
  raise ex
end

atomic_write(Path["data", "state.txt"], "status=ok\n")
puts File.read("data/state.txt")
```

> **참고**: `File.delete?`는 파일이 존재하지 않아도 예외를 던지지 않는 안전한 메서드입니다.

## 13.5 JSON 입출력: `JSON::Any`와 `JSON::Serializable`

Crystal 표준 라이브러리(`require "json"`)는 별도 외부 패키지 없이도 매우 빠른 JSON 파서와 직렬화기를 제공합니다. 상황에 따라 두 가지 접근 방식을 선택할 수 있습니다.

| 접근 방식 | 적합한 경우 | 장점 |
| --- | --- | --- |
| `JSON.parse` (`JSON::Any`) | 스키마가 유동적이거나 일부 필드만 빠르게 꺼낼 때 | 별도 타입 정의 없이 즉시 탐색 가능 |
| `JSON::Serializable` | 구조가 정해진 API 요청/응답, 설정 파일 | 컴파일 타임 타입 안전, 자동 변환 및 검증 |
| `JSON.build` | 대용량 JSON을 스트리밍으로 생성할 때 | 중간 객체 할당 없이 메모리 효율적 |

### 1) `JSON.parse`와 `JSON::Any`

`JSON.parse`는 동적 JSON 값을 감싼 `JSON::Any`를 반환합니다. 정적 타입 언어인 Crystal에서 안전하게 값을 꺼내려면 `as_s`, `as_i`, `as_h`, `as_a` 또는 `Nil`을 반환하는 `?` 버전을 사용합니다.

```crystal
require "json"

raw = <<-JSON
{
  "app": "crystal-demo",
  "port": 8080,
  "debug": false,
  "tags": ["fast", "typed"]
}
JSON

begin
  data = JSON.parse(raw)
  app = data["app"].as_s
  port = data["port"].as_i
  host = data["host"]?.try(&.as_s?) || "127.0.0.1"
  tags = data["tags"].as_a.map(&.as_s)

  puts "#{app} -> #{host}:#{port}, tags=#{tags}"
rescue ex : JSON::ParseException
  STDERR.puts "JSON 파싱 실패(#{ex.line_number}:#{ex.column_number}): #{ex.message}"
end
```

실행 결과:

```text
crystal-demo -> 127.0.0.1:8080, tags=["fast", "typed"]
```

`data["host"]`처럼 없는 키를 `?` 없이 접근하면 `KeyError`가 발생하므로, 선택적 필드에는 반드시 `data["host"]?.try(&.as_s?)` 패턴을 사용하세요.

### 2) `JSON::Serializable`로 타입 안전 매핑

실무에서는 `class` 또는 `struct`에 `JSON::Serializable` 모듈을 `include`하는 방식이 훨씬 안전하고 깔끔합니다. 인스턴스 변수의 타입 선언을 읽어 컴파일 타임에 파싱/직렬화 코드를 자동 생성하기 때문에 리플렉션 비용이 전혀 없습니다.

```crystal
require "json"

struct ServerConfig
  include JSON::Serializable

  @[JSON::Field(key: "app_name")]
  getter app_name : String

  getter host : String = "127.0.0.1"
  getter port : Int32 = 8080

  @[JSON::Field(key: "allowed_origins")]
  getter allowed_origins : Array(String) = [] of String

  @[JSON::Field(ignore: true)]
  property loaded_at : Time = Time.utc

  def validate!
    raise ArgumentError.new("app_name은 비어 있을 수 없습니다") if app_name.blank?
    raise ArgumentError.new("port 범위는 1..65535여야 합니다") unless (1..65535).includes?(port)
  end
end

json_text = <<-JSON
{
  "app_name": "orders-api",
  "port": 9000,
  "allowed_origins": ["https://example.com"]
}
JSON

config = ServerConfig.from_json(json_text)
config.validate!
puts "#{config.app_name} 실행 주소: #{config.host}:#{config.port}"
puts config.to_pretty_json
```

`@[JSON::Field]` 애노테이션으로 자주 쓰는 옵션은 다음과 같습니다.

- `key: "snake_case"` — JSON 키 이름과 Crystal 필드 이름을 다르게 매핑
- `ignore: true` — 직렬화/역직렬화 모두에서 제외 (`ignore_serialize`, `ignore_deserialize`로 개별 제어 가능)
- `emit_null: true` — 값이 `nil`일 때도 JSON 출력에 `"field": null`로 포함
- `converter: Time::EpochConverter` — 유닉스 타임스탬프 같은 특수 포맷 변환

### 3) 실전 예제: 안전한 JSON 설정 파일 로더

앞에서 배운 예외 처리, `File.open`, `JSON::Serializable`을 하나로 결합해 봅시다.

```crystal
require "json"

struct UserProfile
  include JSON::Serializable

  getter id : Int64
  getter name : String
  getter email : String?
end

def load_profile(path : Path) : UserProfile
  File.open(path, "r") do |file|
    UserProfile.from_json(file)
  end
rescue File::NotFoundError
  raise ConfigError.new("프로필 파일을 찾을 수 없습니다: #{path}")
rescue ex : JSON::ParseException | JSON::SerializableError
  raise ConfigError.new("프로필 JSON 형식이 올바르지 않습니다 (#{path}): #{ex.message}")
end
```

`UserProfile.from_json(file)`처럼 문자열 대신 `IO`(`File`)를 그대로 넘기면 파일 전체를 `String`으로 한 번에 메모리에 올리지 않고 스트리밍으로 바로 파싱하므로 메모리 효율까지 좋아집니다.

### 4) `JSON.build`로 유연한 JSON 생성

응답 구조를 동적으로 조립해야 할 때는 `JSON.build`가 간결하고 빠릅니다.

```crystal
require "json"

output = JSON.build(indent: "  ") do |json|
  json.object do
    json.field "status", "ok"
    json.field "count", 2
    json.field "items" do
      json.array do
        json.string "apple"
        json.string "banana"
      end
    end
  end
end

puts output
```

---

## 요약

- Crystal에서는 흔한 부재/변환 실패에는 `Nil`을 반환하는 `?` 메서드(`to_i?`, `[]?`, `first?`)를 쓰고, 계약 위반이나 외부 자원 실패에는 예외를 사용합니다.
- `begin`/`rescue`/`else`/`ensure`에서 `rescue ex : SpecificError`로 예외 타입을 구체화하면 의도치 않은 오류 은폐를 막을 수 있습니다. `else` 블록을 쓰면 그 결과가 전체 반환값이 되므로 주의해야 합니다.
- `File.open(path, mode) { |file| ... }` 블록 형태를 사용하면 예외가 발생해도 파일이 자동으로 닫힙니다. `File.exists?` 선검사 대신 곧바로 읽고 `File::NotFoundError`를 잡는 것이 TOCTOU 경쟁 상태를 피하는 안전한 패턴입니다.
- 파일 덮어쓰기 시 임시 파일 작성 후 `File.rename`으로 교체하면 부분 쓰기로 인한 파일 손상을 방지할 수 있습니다.
- JSON 처리에는 유연한 탐색용 `JSON::Any`와 컴파일 타임 타입 안전한 `JSON::Serializable`, 스트리밍 생성용 `JSON.build`를 상황에 맞게 선택합니다.

## 연습문제

1. 문자열 배열 `["10", "abc", "25", "-3", "0"]`을 받아 양의 정수만 `Array(Int32)`로 반환하는 메서드 `extract_positive_ints`를 두 가지 방식으로 작성해 보세요: (a) `to_i`와 `rescue ArgumentError`를 사용한 방식, (b) `to_i?`를 사용한 방식. 두 방식의 가독성과 성능 차이를 비교해 보세요.
2. `InsufficientBalanceError < Exception` 사용자 정의 예외 클래스를 만들고, `required : Int32`와 `available : Int32` 게터를 포함시키세요. `BankAccount#withdraw(amount)` 메서드가 잔액 부족 시 이 예외를 던지도록 구현하고, 호출부에서 부족 금액을 출력해 보세요.
3. 텍스트 파일 경로를 받아 빈 줄과 `#`으로 시작하는 주석 줄을 제외한 유효 줄 수와 전체 문자 수를 `NamedTuple(lines: Int32, chars: Int32)`로 반환하는 메서드를 작성하세요. 파일이 없을 때는 예외 대신 `nil`을 반환하도록 처리하세요.
4. `struct Task`에 `id : Int32`, `title : String`, `done : Bool = false`, `due_date : String?` 필드를 두고 `JSON::Serializable`을 적용해 보세요. JSON의 `"is_done"` 키가 `done` 필드로 매핑되도록 `@[JSON::Field]`를 설정하고, 배열 JSON 파일을 읽은 뒤 미완료 작업만 필터링해 예쁜 JSON으로 저장하세요.
5. `File.write`를 그대로 덮어쓸 때 발생할 수 있는 문제점을 설명하고, `atomic_write`를 활용해 JSON 배열에 새 항목을 추가한 뒤 안전하게 저장하는 CLI 메모 프로그램을 작성해 보세요.

---

📖 [◀ 이전: 12장. 제네릭(Generics)과 타입 제한](ch12-제네릭과타입제한.md) | [목차](00-목차.md) | [다음: 14장. Fiber와 Channel 동시성 프로그래밍 ▶](ch14-Fiber와Channel동시성.md)
