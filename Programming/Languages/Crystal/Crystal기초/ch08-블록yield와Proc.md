# 8장. 블록, yield와 Proc

📖 [◀ 이전: 7장. 메서드, 오버로딩과 기본 인자](ch07-메서드오버로딩과기본인자.md) | [목차](00-목차.md) | [다음: 9장. 클래스(class)와 참조 타입 ▶](ch09-클래스와참조타입.md)

---

Crystal의 우아하고 표현력 높은 문법 뒤에는 **블록(Block)**이 있습니다. `5.times { puts "안녕" }`, `users.select { |u| u.active? }`, `File.open("data.txt") { |file| ... }` 같은 코드는 모두 메서드에 실행 가능한 코드 조각(블록)을 넘겨 실행 흐름을 제어하는 패턴입니다.

놀라운 점은 Crystal의 **`yield` 블록이 컴파일 타임에 인라인(Inline)된다**는 것입니다. Ruby처럼 매번 클로저 객체를 힙에 할당하고 간접 호출을 거치지 않기 때문에, 추상화 비용이 0(Zero-Cost Abstraction)에 가깝습니다. 그리고 블록을 변수에 저장하거나 나중에 호출해야 할 때는 정적 타입 함수 객체인 **`Proc`**을 사용합니다. 이번 장에서는 `yield`, 블록 캡처(`&block`), `Proc`, 축약 블록 문법(`&.`)까지 완벽하게 정리해 봅니다.

## 8.1 블록의 기본 문법: `do ... end`와 `{ ... }`

메서드에 블록을 넘기는 방법은 두 가지입니다.

- 한 줄로 끝나는 짧은 블록은 중괄호 **`{ ... }`**를 주로 사용합니다.
- 여러 줄로 이루어진 블록은 **`do ... end`**를 주로 사용합니다.

```crystal
# 한 줄 블록: { ... }
[1, 2, 3].each { |n| puts n * 10 }

# 여러 줄 블록: do ... end
[1, 2, 3].each do |n|
  squared = n * n
  puts "#{n}의 제곱은 #{squared}입니다."
end
```

실행 결과:

```text
10
20
30
1의 제곱은 1입니다.
2의 제곱은 4입니다.
3의 제곱은 9입니다.
```

> **참고**: `{ ... }`는 `do ... end`보다 연산자 우선순위가 더 높습니다. 괄호 없이 메서드 인자를 쓸 때는 예상치 못한 결합을 피하기 위해 항상 메서드 인자에 괄호를 쓰거나 `do ... end`를 사용하는 습관이 안전합니다.

### 짧은 블록 문법(`&.method`)

블록이 단순히 매개변수 하나의 메서드를 호출하는 일만 할 때는 **`&.메서드명`** 형태로 아주 간결하게 줄여 쓸 수 있습니다.

```crystal
words = ["crystal", "ruby", "llvm"]

# 일반 블록
puts words.map { |w| w.upcase }.inspect

# 축약 블록 (&.)
puts words.map(&.upcase).inspect

# 인자가 있는 메서드도 가능
puts [1, 2, 3, 4].select(&.> 2).inspect   # => [3, 4]
puts [10, 20, 30].map(&.* 2).inspect      # => [20, 40, 60]
```

## 8.2 `yield`로 블록을 받는 메서드 만들기

메서드 본문에서 `yield` 키워드를 사용하면 호출자가 넘긴 블록을 그 자리에서 실행할 수 있습니다. Crystal의 `yield`는 컴파일 타임에 호출 지점의 블록 코드가 메서드 본문에 그대로 인라인 전개되어 매우 빠릅니다.

### 기본 `yield`

```crystal
def run_twice
  puts "시작"
  yield
  yield
  puts "종료"
end

run_twice do
  puts "  -> 작업 실행!"
end
```

실행 결과:

```text
시작
  -> 작업 실행!
  -> 작업 실행!
종료
```

### 블록에 인자 전달하기와 반환 값 받기

`yield` 뒤에 값을 나열하면 블록 매개변수(`|...|`)로 전달됩니다. 또한 `yield` 표현식 자체는 **블록이 마지막으로 평가한 값**이 됩니다.

```crystal
def transform(value : Int32)
  result = yield value
  puts "변환 전: #{value}, 변환 후: #{result}"
  result
end

final = transform(7) { |n| n * n }
puts "최종 값: #{final}"
```

실행 결과:

```text
변환 전: 7, 변환 후: 49
최종 값: 49
```

### 블록을 선택적으로 받기

메서드가 블록을 받을 수도 있고 안 받을 수도 있다면 `def foo`를 오버로딩해 처리하는 것이 Crystal의 관용적인 방식입니다.

```crystal
def measure(label : String)
  start = Time.monotonic
  result = yield
  elapsed = Time.monotonic - start
  puts "[#{label}] 소요 시간: #{elapsed.total_milliseconds.round(3)}ms"
  result
end

def measure(label : String) : Nil
  puts "[#{label}] 실행할 블록이 없습니다."
end

sum = measure("합계 계산") do
  (1..100_000).sum
end
puts "합계: #{sum}"

measure("빈 작업")
```

### 리소스 관리 패턴 (RAII 스타일)

파일 열기, 데이터베이스 연결, 잠금(Lock) 획득처럼 작업 전후에 반드시 정리(cleanup)가 필요한 코드는 `yield`와 `ensure`의 조합으로 완벽하게 캡슐화할 수 있습니다.

```crystal
def with_resource(name : String)
  puts "[열기] #{name}"
  begin
    yield name
  ensure
    puts "[닫기] #{name}"
  end
end

with_resource("db_connection") do |conn|
  puts "  #{conn}으로 쿼리 실행 중..."
end
```

실행 결과:

```text
[열기] db_connection
  db_connection으로 쿼리 실행 중...
[닫기] db_connection
```

블록 내부에서 예외가 발생하더라도 `ensure` 블록이 반드시 실행되므로 리소스 누수를 깔끔하게 막을 수 있습니다.

### 블록에 타입 힌트 주기 (`&`)

`yield`만으로도 충분히 동작하지만, 공개 메서드에서 블록의 매개변수 타입과 반환 타입을 문서화하거나 컴파일러에게 명확히 알리고 싶을 때는 매개변수 목록 끝에 **`& : (입력타입) -> 반환타입`**을 적을 수 있습니다.

```crystal
def apply_to_pair(a : Int32, b : Int32, & : Int32 -> Int32) : Tuple(Int32, Int32)
  {yield(a), yield(b)}
end

puts apply_to_pair(3, 4) { |x| x * x }.inspect # => {9, 16}
```

## 8.3 블록 안에서 `break`와 `next` 사용하기

`yield` 기반 반복 메서드 안에서 블록은 `next`로 현재 반복을 건너뛰거나, `break`로 반복을 일찍 종료할 수 있습니다.

```crystal
def each_number(limit : Int32)
  i = 1
  while i <= limit
    yield i
    i += 1
  end
end

each_number(10) do |n|
  next if n.even?   # 짝수는 건너뛰기
  break if n > 7    # 7을 초과하면 중단
  puts n
end
```

실행 결과:

```text
1
3
5
7
```

이처럼 `yield` 블록 내부에서 `return`을 호출하면 블록만 빠져나가는 것이 아니라 **블록을 감싸고 있는 바깥 메서드 자체에서 반환**됩니다. 반면 `next`는 블록의 현재 실행만 건너뛰고 메서드로 돌아갑니다.

## 8.4 클로저(Closure)와 변수 캡처

블록은 자신이 정의된 바깥 스코프의 지역 변수에 접근하고 수정할 수 있습니다. 이를 **클로저(Closure)**라고 합니다.

```crystal
counter = 0

3.times do
  counter += 1
end

puts "최종 카운트: #{counter}" # => 최종 카운트: 3
```

Crystal의 `yield` 블록이 인라인되는 덕분에 위 같은 지역 변수 수정도 별도의 힙 박싱(boxing) 없이 스택에서 빠르게 처리됩니다.

단, `Proc`으로 캡처된 클로저가 메서드를 벗어나 오래 살아남아야 할 때는 컴파일러가 해당 변수를 자동으로 힙 클로저 환경에 안전하게 옮겨 담아 줍니다.

## 8.5 Proc: 일급 객체로서의 함수

`yield` 블록은 빠르지만, **변수에 저장하거나**, **배열/해시에 담거나**, **다른 메서드로 나중에 넘기기 위해 보관**할 수는 없습니다. 이럴 때 사용하는 것이 **`Proc`**입니다.

### Proc 리터럴 `->` 문법

Crystal에서 `Proc`은 화살표 리터럴 **`->(매개변수 : 타입) { 본문 }`**으로 생성합니다.

```crystal
# 매개변수 타입을 명시한 Proc
add = ->(a : Int32, b : Int32) { a + b }
puts typeof(add)          # => Proc(Int32, Int32, Int32)
puts add.call(3, 7)       # => 10

# 매개변수가 없는 Proc
say_hello = -> { puts "안녕하세요, Proc!" }
puts typeof(say_hello)    # => Proc(Nil)
say_hello.call

# 축약 생성: Proc(입력타입, 출력타입).new
doubler = Proc(Int32, Int32).new { |x| x * 2 }
puts doubler.call(21)     # => 42
```

`Proc`의 타입 표기에서 마지막 타입은 **반환 타입**입니다.

- `Proc(Int32, String)`: `Int32`를 받아 `String`을 반환하는 함수
- `Proc(Int32, Int32, Int32)`: `Int32` 두 개를 받아 `Int32`를 반환하는 함수
- `Proc(Nil)`: 매개변수 없이 `Nil`을 반환하는 함수

### Proc을 컬렉션에 저장하기 (콜백 레지스트리)

```crystal
operations = {} of String => Proc(Int32, Int32, Int32)
operations["add"] = ->(a : Int32, b : Int32) { a + b }
operations["sub"] = ->(a : Int32, b : Int32) { a - b }
operations["mul"] = ->(a : Int32, b : Int32) { a * b }

operations.each do |name, op|
  puts "10 #{name} 4 = #{op.call(10, 4)}"
end
```

실행 결과:

```text
10 add 4 = 14
10 sub 4 = 6
10 mul 4 = 40
```

### 메서드 레퍼런스 캡처 (`->메서드명`)

기존에 정의된 메서드를 바로 `Proc`으로 감쌀 수도 있습니다. 이때 오버로딩이 있을 수 있으므로 인자 타입을 함께 적어 줍니다.

```crystal
def square(n : Int32) : Int32
  n * n
end

fn = ->square(Int32)
puts [1, 2, 3, 4].map(&fn).inspect # => [1, 4, 9, 16]
```

## 8.6 블록 캡처(`&block`) vs `yield`

메서드가 받은 블록을 나중에 실행하기 위해 저장해야 한다면 매개변수 끝에 **`&block : 입력타입 -> 반환타입`**을 적습니다. 이렇게 하면 블록이 자동으로 `Proc` 객체로 변환(캡처)됩니다.

```crystal
class Button
  @on_click : Proc(Nil)?

  def on_click(&block : -> Nil)
    @on_click = block
  end

  def click
    if callback = @on_click
      callback.call
    else
      puts "등록된 핸들러가 없습니다."
    end
  end
end

btn = Button.new
btn.on_click do
  puts "버튼이 클릭되었습니다!"
end

btn.click
```

실행 결과:

```text
버튼이 클릭되었습니다!
```

### `yield` vs `&block` (`Proc`) 선택 기준

| 기준 | `yield` (인라인 블록) | `&block` / `Proc` (캡처된 함수 객체) |
| --- | --- | --- |
| 실행 속도 | 매우 빠름 (컴파일 타임 인라인, 할당 없음) | 힙 클로저 할당 및 간접 호출 비용 발생 |
| 저장 가능 여부 | 불가능 (메서드 실행 중에만 호출 가능) | 가능 (인스턴스 변수, 배열, 해시에 저장) |
| `break` / `next` / `return` | 자연스럽게 동작 | `Proc` 내부 `return`은 허용되지 않음 |
| 대표 용도 | `each`, `map`, `select`, `File.open` 등 | 이벤트 핸들러, 콜백, 미들웨어 체인 |

> **팁**: 블록을 **즉시 한 번 이상 실행하고 버릴 뿐이라면 항상 `yield`를 사용**하세요. 블록을 **필드에 저장하거나 다른 곳으로 넘겨 나중에 실행해야 할 때만 `&block`이나 `Proc`**을 선택하는 것이 Crystal의 정석입니다.

### `Proc`을 `yield` 블록으로 전달하기 (`&proc`)

이미 가지고 있는 `Proc`을 `yield` 기반 메서드에 넘길 때는 앞에 `&`를 붙여 언팩합니다.

```crystal
is_big = ->(n : Int32) { n >= 10 }
numbers = [3, 12, 7, 15, 2, 20]

puts numbers.select(&is_big).inspect # => [12, 15, 20]
```

### 부분 적용(`partial`)

`Proc#partial` 메서드를 사용하면 일부 인자를 미리 고정한 새로운 `Proc`을 손쉽게 만들 수 있습니다.

```crystal
multiply = ->(a : Int32, b : Int32) { a * b }
double = multiply.partial(2)
triple = multiply.partial(3)

puts double.call(5) # => 10
puts triple.call(5) # => 15
```

## 8.7 실전 예제: 간단한 이벤트 버스(EventBus) 만들기

`Proc`과 유니온/`nil` 안전성, 컬렉션을 조합해 실무에서 자주 쓰이는 가벼운 이벤트 버스를 만들어 봅시다.

```crystal
class EventBus
  def initialize
    @listeners = Hash(String, Array(Proc(String, Nil))).new { |h, k| h[k] = [] of Proc(String, Nil) }
  end

  def subscribe(event : String, &handler : String -> Nil) : Nil
    @listeners[event] << handler
  end

  def publish(event : String, payload : String) : Nil
    if handlers = @listeners[event]?
      handlers.each { |h| h.call(payload) }
    end
  end
end

bus = EventBus.new
bus.subscribe("user.created") { |data| puts "[메일 발송] #{data}" }
bus.subscribe("user.created") { |data| puts "[감사 로그] #{data}" }

bus.publish("user.created", "신규 회원: kim@example.com")
bus.publish("order.paid", "이 이벤트는 구독자가 없습니다.")
```

실행 결과:

```text
[메일 발송] 신규 회원: kim@example.com
[감사 로그] 신규 회원: kim@example.com
```

이처럼 Crystal의 블록과 `Proc`은 정적 타입의 안전성과 Ruby 스타일의 우아한 DSL 표현력을 완벽하게 조화시켜 줍니다.

## 요약

- 블록은 `{ ... }` 또는 `do ... end`로 작성하며, 단일 메서드 호출은 `&.method`로 간결하게 축약할 수 있습니다.
- `yield`로 받는 블록은 컴파일 타임에 인라인되므로 추가 메모리 할당 없이 매우 빠르게 실행됩니다.
- `yield`와 `ensure`를 결합하면 파일·연결·잠금 같은 리소스를 안전하게 자동 정리할 수 있습니다.
- `Proc`은 `->(a : Int32) { ... }` 문법으로 만드는 일급 함수 객체이며, 마지막 타입 인자가 반환 타입을 뜻합니다.
- 블록을 즉시 실행만 한다면 `yield`, 변수나 컬렉션에 저장해 나중에 실행해야 한다면 `&block` 캡처와 `Proc`을 선택하세요.

## 연습문제

1. 작업 실행 전후에 `"=== 시작 ==="`과 `"=== 완료 ==="`를 출력하고, 중간에 블록의 실행 결과까지 함께 출력하는 `with_banner` 메서드를 `yield`로 작성해 보세요.
2. 배열 `["apple", "banana", "cherry"]`를 `&.upcase`와 `&.size`를 사용해 변환하는 코드를 각각 작성해 보세요.
3. 두 정수를 받아 연산 결과를 반환하는 `Proc(Int32, Int32, Int32)` 세 개(덧셈, 뺄셈, 최댓값)를 `Hash`에 저장하고, 입력값 `(12, 7)`에 대해 모두 호출해 출력해 보세요.
4. `Timer` 클래스를 만들고 `on_tick(&block : Int32 -> Nil)` 메서드로 콜백을 등록한 뒤, `start(count : Int32)` 호출 시 `1`부터 `count`까지 콜백을 실행하도록 구현해 보세요.
5. `yield` 블록과 `&block`으로 캡처된 `Proc`의 성능·기능 차이를 3가지 이상 비교해 설명해 보세요.

---

📖 [◀ 이전: 7장. 메서드, 오버로딩과 기본 인자](ch07-메서드오버로딩과기본인자.md) | [목차](00-목차.md) | [다음: 9장. 클래스(class)와 참조 타입 ▶](ch09-클래스와참조타입.md)
