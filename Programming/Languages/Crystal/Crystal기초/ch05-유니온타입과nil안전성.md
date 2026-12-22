# 5장. 유니온 타입과 nil 안전성

📖 [◀ 이전: 4장. 연산자와 제어문](ch04-연산자와제어문.md) | [목차](00-목차.md) | [다음: 6장. 컬렉션(Array, Hash, Tuple, NamedTuple) ▶](ch06-컬렉션.md)

---

프로그래밍 언어에서 가장 악명 높은 런타임 오류 중 하나는 흔히 "10억 달러짜리 실수"로 불리는 널 참조 오류(`NullPointerException`, `NoMethodError: undefined method ... for nil:NilClass`)입니다. Ruby나 Python 같은 동적 타입 언어에서는 변수가 예상치 못하게 `nil`이 되었을 때 프로그램이 실제 서비스 도중에 충돌하기 전까지는 문제를 알아차리기 어렵습니다.

Crystal은 이 문제를 **유니온 타입(Union Type)**과 **컴파일 타임 `nil` 안전성(Nil Safety)**이라는 우아한 조합으로 해결합니다. 별도의 복잡한 래퍼 타입(`Option<T>`, `Optional<T>`)을 매번 감싸고 풀 필요 없이, 평소처럼 자연스럽게 `if` 조건문을 작성하기만 하면 컴파일러가 코드의 제어 흐름을 분석해 `nil` 가능성을 자동으로 좁혀 줍니다. 이번 장에서는 Crystal의 타입 시스템을 진정으로 강력하게 만드는 유니온 타입과 `nil` 안전성의 모든 원리를 살펴봅니다.

## 5.1 유니온 타입(Union Type)이란 무엇인가요?

유니온 타입은 하나의 변수나 표현식이 **둘 이상의 지정된 타입 중 하나**의 값을 가질 수 있음을 나타내는 타입입니다. Crystal에서는 파이프 기호(`|`)를 사용해 유니온 타입을 표기합니다.

```crystal
value : Int32 | String = 42
puts typeof(value) # => (Int32 | String)

value = "안녕하세요"
puts value.size # => 5
```

위 예제에서 `value`는 `Int32 | String` 타입을 가집니다. Crystal은 정적 타입 언어이지만 유니온 타입 덕분에 조건에 따라 다른 타입을 반환하거나 담는 유연한 코드를 자연스럽게 표현할 수 있습니다.

### 타입 추론으로 자동으로 만들어지는 유니온 타입

개발자가 직접 `|`를 적지 않아도, 조건문이나 컬렉션 초기화 과정에서 컴파일러가 자동으로 유니온 타입을 추론합니다.

```crystal
flag = rand < 0.5

result = if flag
           100
         else
           "실패"
         end

puts typeof(result) # => (Int32 | String)
puts result
```

또한 서로 다른 타입의 요소를 배열 리터럴에 넣으면 요소 타입이 자동으로 유니온 타입으로 추론됩니다.

```crystal
mixed = [1, "two", 3.0]
puts typeof(mixed) # => Array(Float64 | Int32 | String)
```

이처럼 Crystal의 유니온 타입은 동적 언어의 편리함과 정적 언어의 안전성을 동시에 제공합니다. 컴파일러는 `result`가 `Int32` 또는 `String`이라는 정확한 집합을 알고 있기 때문에, 이 두 타입이 **공통으로 지원하지 않는 메서드**를 안전장치 없이 호출하면 컴파일을 거부합니다.

### 유니온 타입의 핵심 규칙: 공통 메서드만 직접 호출 가능

유니온 타입 변수에 대해 메서드를 직접 호출하려면, 유니온을 구성하는 **모든 타입이 해당 메서드를 가지고 있어야** 합니다.

```crystal
def print_info(x : Int32 | String)
  # to_s는 Int32와 String 모두 가지고 있으므로 안전합니다.
  puts x.to_s

  # size는 String에는 있지만 Int32에는 없으므로 컴파일 에러가 발생합니다!
  # puts x.size
  # Error: undefined method 'size' for Int32
end
```

만약 `x`가 `Int32`인지 `String`인지 구분해 서로 다른 메서드를 호출하고 싶다면, 다음 절에서 배울 타입 가드(`is_a?`, `case/when`)를 사용해 타입을 좁혀 주어야 합니다.

### `Int32 | String`과 순서, 중복 제거

유니온 타입은 수학의 집합과 유사하게 동작합니다. 타입의 순서는 중요하지 않으며, 중복된 타입은 자동으로 하나로 합쳐집니다.

- `Int32 | String`과 `String | Int32`는 완전히 동일한 타입입니다.
- `Int32 | Int32 | String`은 `Int32 | String`으로 정규화됩니다.
- `String | Nil`은 줄여서 **`String?`**(Nilable 타입)으로 쓸 수 있습니다.

## 5.2 Nilable 타입(`T?`)과 컴파일 타임 nil 안전성

Crystal에서 `nil`은 특별한 마법 값이 아니라 **`Nil` 타입의 유일한 인스턴스**입니다. 즉, 어떤 변수가 문자열을 가지거나 값이 없을 수 있다면 그 변수의 타입은 `String | Nil`이며, 이를 짧게 **`String?`**라고 표기합니다.

```crystal
user : String? = nil
puts typeof(user) # => (String | Nil)

if rand < 0.5
  user = "김크리스탈"
end

# 아래 코드는 컴파일되지 않습니다!
# puts user.size
# Error: undefined method 'size' for Nil (compile-time type is (String | Nil))
```

컴파일러는 `user`가 `String | Nil` 타입이고 `Nil`에는 `size` 메서드가 없다는 사실을 정확히 알고 있기 때문에, 런타임에 프로그램이 터지기 전에 컴파일 단계에서 오류를 잡아냅니다.

![유니온 타입과 nil 안전성 검사](images/ch05-union-nil-safety.svg)

위 다이어그램처럼 `if user` 분기 안으로 들어가면 Crystal 컴파일러는 `user`가 더 이상 `Nil`일 수 없다고 판단해 타입을 엄격한 **`String`**으로 좁힙니다(Type Narrowing). 반대로 `else` 분기 안에서는 `user`가 반드시 **`Nil`** 타입으로 확정됩니다.

```crystal
def greet_user(user : String?)
  if user
    # 이 블록 안에서 user의 타입은 String입니다.
    puts "안녕하세요, #{user}님! 이름 길이: #{user.size}"
  else
    # 이 블록 안에서 user의 타입은 Nil입니다.
    puts "로그인한 사용자가 없습니다."
  end
end

greet_user("이도현")
greet_user(nil)
```

실행 결과:

```text
안녕하세요, 이도현님! 이름 길이: 3
로그인한 사용자가 없습니다.
```

> **참고**: `Bool | Nil` 타입인 변수에는 주의해야 합니다. `if flag`는 `flag`가 `false`일 때도 `else` 분기로 들어가므로, `else` 안에서 `flag`의 타입은 `Nil`이 아니라 `Bool | Nil`로 남을 수 있습니다. 이때 `nil` 여부만 정확히 검사하려면 `flag.nil?` 또는 `!flag.nil?`을 사용하세요.

## 5.3 타입을 좁히는 다양한 방법 (Flow Typing)

Crystal은 제어 흐름 분석(Control-Flow-Sensitive Typing)을 매우 정교하게 수행합니다. 실무에서 자주 사용하는 타입 좁히기 패턴을 정리해 봅시다.

### 1. `if`와 `unless` 조건문

가장 기본적이고 관용적인 방법입니다. `if x`로 참/거짓을 확인하거나 `unless x`로 `nil`인 경우를 먼저 처리할 수 있습니다.

```crystal
def uppercase_length(text : String?) : Int32
  unless text
    return 0
  end

  # 조기 반환(early return) 이후에는 text가 반드시 String으로 확정됩니다.
  text.upcase.size
end

puts uppercase_length("crystal") # => 7
puts uppercase_length(nil)       # => 0
```

이처럼 함수 초반에 `if !text`나 `unless text`로 조기 반환(Guard Clause)을 사용하면 들여쓰기가 깊어지지 않으면서도 이후 코드 전체에서 `text`를 안전하게 `String`으로 다룰 수 있습니다.

### 2. `is_a?` 메서드

`nil`뿐 아니라 일반적인 유니온 타입이나 상속 계층을 구분할 때는 `is_a?`를 사용합니다.

```crystal
def describe(value : Int32 | String | Bool)
  if value.is_a?(Int32)
    puts "정수입니다: #{value + 1}"
  elsif value.is_a?(String)
    puts "문자열입니다(길이 #{value.size}): #{value}"
  else
    # Int32와 String을 모두 걸러냈으므로 value는 Bool로 추론됩니다.
    puts "불리언입니다: #{value ? "참" : "거짓"}"
  end
end

describe(10)
describe("Crystal")
describe(true)
```

실행 결과:

```text
정수입니다: 11
문자열입니다(길이 7): Crystal
불리언입니다: 참
```

### 3. `case / when`과 타입 매칭

여러 타입이 섞인 유니온을 다룰 때는 `case / when` 문이 `if / elsif`보다 훨씬 읽기 좋습니다.

```crystal
def format_value(value : Int32 | Float64 | String | Nil) : String
  case value
  when Int32
    "정수(#{value})"
  when Float64
    "실수(#{value.round(2)})"
  when String
    "문자열(\"#{value}\")"
  when Nil
    "값 없음"
  end
end

puts format_value(42)
puts format_value(3.14159)
puts format_value("hello")
puts format_value(nil)
```

실행 결과:

```text
정수(42)
실수(3.14)
문자열("hello")
값 없음
```

### 4. `responds_to?`

특정 타입 이름이 아니라 "이 메서드를 호출할 수 있는가"를 기준으로 분기할 때는 `responds_to?(:메서드명)`을 사용합니다.

```crystal
def print_size(obj : Int32 | String | Array(Int32))
  if obj.responds_to?(:size)
    puts "크기: #{obj.size}"
  else
    puts "size 메서드를 지원하지 않는 값: #{obj}"
  end
end

print_size("abc")
print_size([1, 2, 3, 4])
print_size(99)
```

실행 결과:

```text
크기: 3
크기: 4
size 메서드를 지원하지 않는 값: 99
```

### 5. `nil?`과 `try`

`nil` 여부를 명시적으로 검사할 때는 `nil?`을, `nil`이 아닐 때만 짧은 연산을 수행하고 싶을 때는 `try` 메서드를 사용합니다.

```crystal
name : String? = "park"
puts name.try(&.upcase) # => "PARK"

empty_name : String? = nil
puts empty_name.try(&.upcase) # => nil

# nil일 때 기본값 제공 (|| 연산자)
display_name = empty_name || "익명"
puts display_name # => "익명"
```

### `||` 연산자와 `||=` 할당 연산자

Nilable 값에 기본값을 채워 넣을 때 가장 간결한 관용구는 `||`와 `||=`입니다.

```crystal
raw_port : String? = ENV["PORT"]?
port = raw_port || "8080"
puts "서버 포트: #{port}"

cache : String? = nil
cache ||= "초기 데이터"
puts cache # => "초기 데이터"
```

> **주의**: `raw_port || "8080"` 패턴에서 `raw_port`가 `Bool?` 타입이고 값이 `false`라면, `||`는 `false`도 거짓으로 간주해 우변을 반환합니다. `Bool?` 타입에서 `nil`일 때만 기본값을 쓰고 싶다면 `raw_flag.nil? ? default : raw_flag` 형태로 작성하는 것이 안전합니다.

## 5.4 `not_nil!`과 `as` / `as?`: 주의해서 다룰 탈출구

컴파일러의 정적 분석만으로는 표현하기 어려운 상황이 아주 드물게 있습니다. Crystal은 이를 위해 몇 가지 탈출구(Escape Hatch)를 제공하지만, 남용하면 컴파일 타임 안전성을 잃게 됩니다.

| 표현식 | 동작 | 실패 시 결과 | 권장 여부 |
| --- | --- | --- | --- |
| `if x` / `is_a?` | 제어 흐름 기반 타입 좁히기 | 컴파일 타임 검증 | **최우선 권장** |
| `x.try(&.method)` | `nil`이 아닐 때만 호출, `nil`이면 `nil` 반환 | 예외 없음 | 권장 |
| `x.as?(T)` | `T` 타입이면 `T`, 아니면 `nil` 반환 | 예외 없음 (`Nil` 반환) | 권장 |
| `x.not_nil!` | `Nil`을 제거하고 내부 타입 반환 | 런타임 `NilAssertionError` | 신중히 사용 |
| `x.as(T)` | 강제로 `T` 타입으로 단언 | 런타임 `TypeCastError` | 신중히 사용 |

```crystal
maybe_num : Int32 | String = "123"

# 안전한 캐스팅: as?
if str = maybe_num.as?(String)
  puts "문자열 변환 성공: #{str.size}"
end

# 확실한 상황에서만 not_nil! 사용
value : Int32? = 42
puts value.not_nil! + 8 # => 50

# 만약 nil에 not_nil!을 호출하면 런타임 예외가 발생합니다.
# nothing : Int32? = nil
# nothing.not_nil! # => NilAssertionError: Nil assertion failed
```

> **팁**: 실무 코드에서 `.not_nil!`이나 `.as(...)`를 작성하기 전에, 먼저 `if value = ...` 패턴이나 `try`, `as?`, 또는 메서드 반환 타입 설계를 개선해 컴파일러가 스스로 안전성을 증명할 수 있는지 고민해 보세요.

## 5.5 인스턴스 변수와 `nil` 안전성 함정

Crystal 초보자가 가장 자주 만나는 컴파일 에러 중 하나는 **지역 변수와 달리 인스턴스 변수는 타입 좁히기가 유지되지 않는다**는 점입니다.

```crystal
class Profile
  property nickname : String?

  def initialize(@nickname = nil)
  end

  def print_length_wrong
    if @nickname
      # 아래 코드는 컴파일 에러가 발생할 수 있습니다!
      # 메서드 호출이 사이에 끼어들거나 다른 Fiber가 @nickname을 nil로 바꿀 수 있기 때문입니다.
      puts @nickname.size
    end
  end

  def print_length_safe
    if nick = @nickname
      # 지역 변수 nick에 복사했으므로 이 블록 안에서는 항상 String입니다.
      puts nick.size
    else
      puts "닉네임이 없습니다."
    end
  end
end

profile = Profile.new("crystal_dev")
profile.print_length_safe
```

위 코드에서 `if nick = @nickname`은 Crystal에서 매우 중요한 관용구입니다. 인스턴스 변수의 현재 값을 지역 변수 `nick`에 담아 두면, 다른 메서드 호출이나 동시성 환경에서도 `nick`의 값이 바뀌지 않음이 보장되므로 컴파일러가 안심하고 타입을 `String`으로 좁혀 줍니다.

## 5.6 실전 패턴: 안전한 값 조회와 `?` 메서드 관용구

Crystal 표준 라이브러리는 실패하거나 값이 없을 수 있는 조회 메서드에 두 가지 버전을 제공하는 아름다운 관용구를 따릅니다.

- 일반 메서드(예: `array[0]`, `hash["key"]`, `ENV["HOST"]`): 값이 없으면 **예외**를 발생시킵니다.
- 물음표 메서드(예: `array[0]?`, `hash["key"]?`, `ENV["HOST"]?`): 값이 없으면 **`nil`**을 반환합니다(반환 타입이 `T?`).

```crystal
config = {"host" => "localhost", "port" => "3000"}

# 안전한 조회: 키가 없으면 nil 반환
if timeout = config["timeout"]?
  puts "타임아웃: #{timeout}초"
else
  puts "타임아웃 설정 없음 (기본값 30초 사용)"
end

# 문자열을 정수로 안전하게 파싱 (to_i?는 실패 시 nil 반환)
raw_input = "42a"
if parsed = raw_input.to_i?
  puts "파싱 성공: #{parsed * 2}"
else
  puts "'#{raw_input}'은(는) 올바른 정수가 아닙니다."
end
```

실행 결과:

```text
타임아웃 설정 없음 (기본값 30초 사용)
'42a'은(는) 올바른 정수가 아닙니다.
```

이 관용구를 익히면 예외 처리(`begin / rescue`)를 남발하지 않고도 깔끔하고 빠른 오류 처리를 작성할 수 있습니다.

## 5.7 타입 별칭(alias)으로 복잡한 유니온 정리하기

유니온 타입이 길어지거나 여러 곳에서 반복된다면 `alias` 키워드로 의미 있는 이름을 붙여 가독성을 높일 수 있습니다.

```crystal
alias SimpleJson = Nil | Bool | Int64 | Float64 | String
alias ResponseValue = SimpleJson | Array(SimpleJson)

def render(value : SimpleJson) : String
  case value
  when Nil    then "null"
  when Bool   then value ? "true" : "false"
  when Int64  then value.to_s
  when Float64 then value.to_s
  when String then "\"#{value}\""
  end
end

puts render(nil)
puts render(true)
puts render(123_i64)
puts render("Crystal")
```

이처럼 `alias`를 활용하면 JSON 데이터 구조나 API 응답 타입처럼 여러 타입이 결합된 도메인 모델을 간결하고 안전하게 표현할 수 있습니다.

## 요약

- 유니온 타입(`A | B`)은 하나의 변수가 여러 타입 중 하나를 가질 수 있음을 나타내며, 조건문과 컬렉션 리터럴에서 자동으로 추론됩니다.
- 유니온 타입에 대해 직접 호출할 수 있는 메서드는 **모든 구성 타입이 공통으로 지원하는 메서드**뿐입니다.
- `String?`는 `String | Nil`의 축약 표기이며, Crystal 컴파일러는 `nil` 가능성이 남아 있는 값의 위험한 메서드 호출을 컴파일 단계에서 차단합니다.
- `if x`, `unless x`, `is_a?`, `case/when`, `responds_to?`, `try`, `as?`를 사용하면 제어 흐름에 따라 타입이 안전하게 좁혀집니다.
- 인스턴스 변수는 `if local = @ivar`처럼 지역 변수에 담아 검사해야 안전하고 안정적으로 타입 좁히기가 유지됩니다.
- 표준 라이브러리의 `?` 메서드(`[]?`, `to_i?`, `ENV[]?`)는 예외 대신 `nil`을 반환해 유니온 안전성과 자연스럽게 결합됩니다.

## 연습문제

1. `Int32 | String | Nil` 타입의 매개변수를 받아 정수면 제곱값을, 문자열이면 글자 수를, `nil`이면 `0`을 반환하는 메서드 `score_of`를 `case / when`을 사용해 작성해 보세요.
2. 배열 `["10", "abc", "25", "-5", "3.14"]`에서 정수로 변환 가능한 값들만 골라 합계를 구하세요. (`to_i?`와 `if`를 활용하세요.)
3. `Bool?` 타입 변수 `enabled`가 `false`일 때 `enabled || true`와 `enabled.nil? ? true : enabled`의 결과가 어떻게 다른지 직접 코드를 작성해 확인해 보세요.
4. `not_nil!`과 `as(T)` 대신 `if x = ...` 또는 `as?(T)`를 사용해야 하는 이유를 컴파일 타임 안전성 관점에서 설명해 보세요.
5. `User` 클래스를 만들고 `email : String?` 인스턴스 변수를 둔 뒤, 이메일이 있으면 도메인 부분(`@` 뒤 문자열)을 반환하고 없으면 `"미등록"`을 반환하는 `email_domain` 메서드를 작성해 보세요.

---

📖 [◀ 이전: 4장. 연산자와 제어문](ch04-연산자와제어문.md) | [목차](00-목차.md) | [다음: 6장. 컬렉션(Array, Hash, Tuple, NamedTuple) ▶](ch06-컬렉션.md)
