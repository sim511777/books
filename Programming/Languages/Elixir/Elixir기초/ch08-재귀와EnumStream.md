# 8장. 재귀와 Enum/Stream 지연 평가

📖 [◀ 이전: 7장. 파이프 연산자(|>)와 모듈](ch07-파이프연산자와모듈.md) | [목차](00-목차.md) | [다음: 9장. 제어 흐름(case, cond, with) ▶](ch09-제어흐름.md)

---

명령형 언어에서는 `for (int i = 0; i < n; i++)`처럼 카운터 변수를 계속 수정하며 반복문을 돌립니다. 하지만 Elixir의 데이터는 **불변(Immutable)**이기 때문에 변수를 제자리에서 바꿀 수 없습니다. 대신 Elixir에서는 **재귀(Recursion)**로 반복을 표현하며, 일상적인 컬렉션 처리에서는 이를 추상화한 **`Enum`**(즉시 평가)과 **`Stream`**(지연 평가) 모듈을 사용합니다.

이 장에서는 재귀와 꼬리 재귀 최적화(TCO)의 원리를 이해하고, `Enum`과 `Stream`을 적재적소에 선택해 깔끔하고 메모리 효율적인 데이터 파이프라인을 만드는 방법을 익혀 봅니다.

---

## 8.1 재귀(Recursion) — 불변 세계의 반복문

Elixir에서 재귀 함수는 보통 두 가지 절로 구성됩니다.

1. **기저 조건(Base Case)**: 재귀를 멈추고 값을 바로 반환하는 절 (예: 빈 리스트 `[]`)
2. **재귀 단계(Recursive Step)**: 문제를 더 작은 크기로 쪼개어 자기 자신을 다시 호출하는 절 (예: `[head | tail]`)

```elixir
defmodule MyList do
  # 기저 조건: 빈 리스트의 합은 0
  def sum([]), do: 0

  # 재귀 단계: 첫 원소 + 나머지 리스트의 합
  def sum([head | tail]), do: head + sum(tail)

  # 모든 원소를 두 배로 변환
  def double_all([]), do: []
  def double_all([head | tail]), do: [head * 2 | double_all(tail)]
end
```

```elixir
iex> MyList.sum([1, 2, 3, 4])
10

iex> MyList.double_all([1, 2, 3])
[2, 4, 6]
```

`MyList.sum([1, 2, 3])`의 실행 과정을 펼쳐 보면 다음과 같습니다.

```text
sum([1, 2, 3])
= 1 + sum([2, 3])
= 1 + (2 + sum([3]))
= 1 + (2 + (3 + sum([])))
= 1 + (2 + (3 + 0))
= 6
```

### 꼬리 재귀 최적화(Tail Call Optimization)와 누산기

위 `sum/1`의 마지막 연산은 `sum(tail)` 호출이 아니라 **덧셈(`head + ...`)**입니다. 따라서 BEAM은 재귀 호출이 끝날 때까지 각 단계의 `head` 값을 **호출 스택(Call Stack)**에 계속 쌓아 두어야 합니다. 리스트가 수백만 개로 커지면 메모리 사용량이 급증합니다.

함수의 **가장 마지막 동작**이 자기 자신을 호출하는 것이라면, BEAM은 스택 프레임을 새로 쌓지 않고 기존 프레임을 재사용합니다. 이를 **꼬리 재귀 최적화(Tail Call Optimization, TCO)**라고 하며, 보통 중간 결과를 들고 다니는 **누산기(Accumulator)** 인자를 비공개 함수에 추가해 구현합니다.

```elixir
defmodule TailList do
  def sum(list), do: do_sum(list, 0)

  defp do_sum([], acc), do: acc
  defp do_sum([head | tail], acc), do: do_sum(tail, acc + head)

  # 리스트 뒤집기 (O(n))
  def reverse(list), do: do_reverse(list, [])

  defp do_reverse([], acc), do: acc
  defp do_reverse([head | tail], acc), do: do_reverse(tail, [head | acc])
end
```

```elixir
iex> TailList.sum([1, 2, 3, 4])
10

iex> TailList.reverse([1, 2, 3, 4])
[4, 3, 2, 1]
```

`do_sum([1, 2, 3], 0)`은 스택을 쌓지 않고 일정한 메모리(`O(1)`)로 다음과 같이 진행됩니다.

```text
do_sum([1, 2, 3], 0)
-> do_sum([2, 3], 1)
-> do_sum([3], 3)
-> do_sum([], 6)
-> 6
```

| 방식 | 마지막 연산 | 스택 공간 | 장점 |
| :--- | :--- | :--- | :--- |
| 일반 재귀(Body Recursion) | `head + sum(tail)` 등 | `O(n)` | 코드가 직관적, 리스트 순서가 자연스럽게 유지됨 |
| 꼬리 재귀(Tail Recursion) | `do_sum(tail, acc)` | `O(1)` | 스택 오버플로 없이 아주 큰 반복·무한 루프(서버) 가능 |

> **참고**: 리스트를 변환해 새 리스트를 만들 때는 누산기에 `[new_item | acc]`로 쌓은 뒤 기저 조건에서 `Enum.reverse(acc)`를 호출하면 꼬리 재귀와 `O(n)` 성능을 모두 얻을 수 있습니다.

---

## 8.2 `Enum` 모듈 — 즉시 평가(Eager Evaluation) 컬렉션 도구

실무에서는 직접 재귀를 짜기보다 Elixir 표준 라이브러리의 **`Enum`** 모듈을 사용합니다. `Enum`은 리스트, 맵, 범위(`1..10`), `MapSet` 등 `Enumerable` 프로토콜을 구현한 모든 컬렉션에 공통으로 동작합니다.

### 핵심 고차 함수

```elixir
iex> nums = [1, 2, 3, 4, 5, 6]

# 변환: map
iex> Enum.map(nums, &(&1 * 10))
[10, 20, 30, 40, 50, 60]

# 조건 필터링: filter / reject
iex> Enum.filter(nums, &(rem(&1, 2) == 0))
[2, 4, 6]

iex> Enum.reject(nums, &(rem(&1, 2) == 0))
[1, 3, 5]

# 축약(집계): reduce
iex> Enum.reduce(nums, 0, fn x, acc -> acc + x end)
21

# 조건 검사: any? / all? / find
iex> Enum.any?(nums, &(&1 > 5))
true

iex> Enum.all?(nums, &(&1 > 0))
true

iex> Enum.find(nums, &(&1 > 3))
4
```

### 실무에서 자주 쓰는 `Enum` 함수들

```elixir
iex> words = ["apple", "banana", "apricot", "berry", "apple"]

# 빈도수 계산 (Elixir 1.10+)
iex> Enum.frequencies(words)
%{"apple" => 2, "apricot" => 1, "banana" => 1, "berry" => 1}

# 기준별 그룹화
iex> Enum.group_by(words, &String.first/1)
%{"a" => ["apple", "apricot", "apple"], "b" => ["banana", "berry"]}

# 평탄화하며 변환: flat_map
iex> Enum.flat_map([1, 2, 3], fn x -> [x, x * 10] end)
[1, 10, 2, 20, 3, 30]

# 기준별 정렬
iex> Enum.sort_by(["elixir", "go", "rust"], &String.length/1)
["go", "rust", "elixir"]

# 묶음 나누기
iex> Enum.chunk_every([1, 2, 3, 4, 5], 2)
[[1, 2], [3, 4], [5]]
```

### `Enum.reduce/3`로 맵 집계하기

`Enum.reduce/3`는 단순한 숫자 합계뿐 아니라, 리스트를 순회하며 맵이나 튜플 같은 새로운 자료구조를 한 번의 순회로 만들어 낼 때 매우 강력합니다.

```elixir
iex> orders = [
...>   %{category: :book, price: 15_000},
...>   %{category: :food, price: 8_000},
...>   %{category: :book, price: 22_000},
...>   %{category: :food, price: 12_000}
...> ]

iex> Enum.reduce(orders, %{}, fn %{category: cat, price: price}, acc ->
...>   Map.update(acc, cat, price, &(&1 + price))
...> end)
%{book: 37000, food: 20000}
```

### `Enum`은 즉시 평가(Eager)됩니다

`Enum`의 각 함수는 호출되는 즉시 전체 컬렉션을 순회해 **새로운 중간 리스트**를 메모리에 만들어 반환합니다.

```elixir
1..1_000_000
|> Enum.map(&(&1 * 3))      # 100만 개짜리 중간 리스트 1 생성
|> Enum.filter(&(rem(&1, 2) == 0))  # 50만 개짜리 중간 리스트 2 생성
|> Enum.take(5)             # 결국 필요한 건 앞의 5개뿐!
```

작은 데이터에서는 문제없지만, 데이터가 매우 크거나 앞의 몇 개만 필요할 때는 낭비가 커집니다.

---

## 8.3 `Stream` 모듈 — 지연 평가(Lazy Evaluation) 파이프라인

**`Stream`** 모듈은 `Enum`과 매우 비슷한 API를 제공하지만, **지연 평가(Lazy Evaluation)**로 동작합니다. `Stream.map/2`나 `Stream.filter/2`를 호출할 때는 실제 연산을 실행하지 않고 **실행할 작업 계획(레시피)**만 조립합니다.

연산은 최종적으로 `Enum.to_list/1`, `Enum.take/2`, `Enum.sum/1`, `Stream.run/1` 같은 **종단(소비) 함수**가 호출될 때 비로소 시작되며, 각 원소가 파이프라인 전체를 한 번에 통과합니다.

```elixir
iex> stream =
...>   1..1_000_000
...>   |> Stream.map(&(&1 * 3))
...>   |> Stream.filter(&(rem(&1, 2) == 0))

# 아직 연산이 실행되지 않은 Stream 구조체입니다.
#Stream<[enum: 1..1000000, funs: [...]]>

# 실제로 필요한 5개를 꺼내는 순간, 단 몇 개의 원소만 처리하고 즉시 멈춥니다!
iex> Enum.take(stream, 5)
[6, 12, 18, 24, 30]
```

### 무한 스트림 만들기

지연 평가 덕분에 `Enum`으로는 불가능한 **무한 시퀀스**도 안전하게 다룰 수 있습니다.

```elixir
# 1, 2, 4, 8, ... 무한 등비수열에서 처음 6개 꺼내기
iex> Stream.iterate(1, &(&1 * 2)) |> Enum.take(6)
[1, 2, 4, 8, 16, 32]

# 패턴을 무한히 반복하기
iex> Stream.cycle([:red, :yellow, :green]) |> Enum.take(5)
[:red, :yellow, :green, :red, :yellow]

# 이전 상태를 기반으로 다음 값 생성 (피보나치 수열)
iex> Stream.unfold({0, 1}, fn {a, b} -> {a, {b, a + b}} end)
...> |> Enum.take(8)
[0, 1, 1, 2, 3, 5, 8, 13]
```

### 실전 예제: 대용량 파일 스트리밍 처리

수 기가바이트짜리 로그 파일을 `File.read!/1`로 한꺼번에 읽으면 메모리가 부족해질 수 있습니다. `File.stream!/1`과 `Stream`을 조합하면 한 번에 한 줄씩만 메모리에 올려 일정한 메모리로 안전하게 처리할 수 있습니다.

```elixir
defmodule LogAnalyzer do
  def first_errors(file_path, limit \\ 10) do
    file_path
    |> File.stream!()
    |> Stream.map(&String.trim/1)
    |> Stream.filter(&String.contains?(&1, "ERROR"))
    |> Enum.take(limit)
  end
end
```

앞부분에서 `ERROR` 로그를 10건만 찾으면 파일 끝까지 읽지 않고 스트림을 닫고 즉시 결과를 반환합니다.

### `Enum` vs `Stream` 선택 기준

| 기준 | `Enum` (즉시 평가) | `Stream` (지연 평가) |
| :--- | :--- | :--- |
| 실행 시점 | 함수 호출 즉시 전체 순회 | 종단 함수(`Enum.*`) 호출 시 |
| 중간 컬렉션 | 매 단계마다 새 리스트 생성 | 생성하지 않음 (원소별 통과) |
| 무한 시퀀스 | 처리 불가 (무한 루프) | 처리 가능 (`Stream.iterate`, `cycle`) |
| 작은 데이터 속도 | 오버헤드 없이 더 빠름 | 약간의 파이프라인 구성 오버헤드 |
| 권장 사용 시점 | 일반적인 크기(수천~수만 건 이하)의 데이터 | 대용량 파일, 다단계 파이프라인, 조기 종료(`take`) |

> **실무 팁**: 대부분의 경우 먼저 `Enum`으로 간결하게 작성하세요. 실제로 큰 데이터셋이나 파일 스트림, 무한 시퀀스를 다루거나 중간 리스트 할당이 병목으로 측정될 때 `Stream`으로 바꾸는 것이 가장 현명한 접근입니다.

---

## 8.4 컴프리헨션(`for`) 한눈에 보기

Elixir는 리스트·맵·바이너리를 간결하게 변환하고 필터링할 수 있는 **`for` 컴프리헨션** 문법도 제공합니다. 명령형 언어의 루프가 아니라, 항상 **새 컬렉션을 반환하는 표현식**입니다.

```elixir
# 기본 매핑 + 필터 조건
iex> for x <- 1..10, rem(x, 2) == 0, do: x * x
[4, 16, 36, 64, 100]

# 다중 제너레이터 (곱집합)
iex> for x <- [1, 2], y <- [:a, :b], do: {x, y}
[{1, :a}, {1, :b}, {2, :a}, {2, :b}]

# into: 옵션으로 결과를 Map에 담기
iex> for {k, v} <- [a: 1, b: 2, c: 3], into: %{}, do: {k, v * 10}
%{a: 10, b: 20, c: 30}
```

단순한 변환과 필터링이 한 번에 겹칠 때 `Enum.filter` + `Enum.map`보다 간결하게 표현할 수 있습니다.

---

## 요약

- Elixir는 불변 데이터 구조 때문에 가변 루프 대신 **재귀(Recursion)**로 반복을 표현하며, 기저 조건과 재귀 단계로 구성됩니다.
- 함수의 마지막 동작이 재귀 호출인 **꼬리 재귀(Tail Recursion)**는 BEAM의 최적화(TCO) 덕분에 스택 공간 `O(1)`로 실행됩니다.
- **`Enum`**은 즉시 평가(Eager) 모듈로, `map`, `filter`, `reduce`, `group_by`, `frequencies` 등 일상적인 컬렉션 처리의 기본 도구입니다.
- **`Stream`**은 지연 평가(Lazy) 모듈로, 중간 리스트를 만들지 않고 원소 단위로 파이프라인을 통과시키므로 대용량 파일(`File.stream!/1`)과 무한 시퀀스에 적합합니다.
- **`for` 컴프리헨션**은 컬렉션을 필터링하고 새 리스트나 맵(`into:`)으로 변환할 때 간결하게 쓸 수 있습니다.

---

## 연습문제

1. 리스트의 원소 개수를 구하는 `MyList.count/1` 함수를 **꼬리 재귀(누산기 사용)** 방식으로 직접 구현해 보세요(`length/1`은 사용하지 마세요).
2. `Enum` 함수와 파이프 연산자(`|>`)를 사용해 `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`에서 짝수만 골라 제곱한 뒤, 모두 더한 결과를 구하세요.
3. 문장 `"elixir is fun and elixir is fast"`를 공백으로 나눈 뒤, `Enum.frequencies/1`을 사용해 각 단어가 몇 번 등장하는지 맵으로 만들어 보세요.
4. `Stream.iterate/2`와 `Stream.filter/2`를 사용해 `1`부터 시작하는 홀수 중 `7`의 배수인 처음 `5`개의 숫자를 리스트로 꺼내 보세요.
5. 다음 `Enum` 코드가 `Stream`으로 바꾸었을 때 메모리와 연산 횟수 측면에서 어떤 이점을 얻는지 설명해 보세요.
   ```elixir
   1..10_000_000
   |> Enum.map(&(&1 + 1))
   |> Enum.filter(&(rem(&1, 100) == 0))
   |> Enum.take(3)
   ```

---

📖 [◀ 이전: 7장. 파이프 연산자(|>)와 모듈](ch07-파이프연산자와모듈.md) | [목차](00-목차.md) | [다음: 9장. 제어 흐름(case, cond, with) ▶](ch09-제어흐름.md)
