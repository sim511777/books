# 12장. 에러 처리와 Let It Crash 철학

📖 [◀ 이전: 11장. 문자열, 바이너리와 시길(Sigil)](ch11-문자열바이너리와시길.md) | [목차](00-목차.md) | [다음: 13장. BEAM 경량 프로세스와 메시지 전달 ▶](ch13-경량프로세스와메시지전달.md)

---

Java나 Python에 익숙한 개발자는 Elixir 코드를 처음 볼 때 `try / catch` 블록이 거의 없다는 사실에 놀라곤 합니다. 이는 Elixir가 에러를 무시해서가 아니라, 에러를 **예상 가능한 실패**와 **예상하지 못한 버그/장애**로 명확히 구분해 서로 다른 전략으로 다루기 때문입니다.

이번 장에서는 Elixir의 표준 에러 처리 관례(`{:ok, value}` / `{:error, reason}` 튜플과 `!` 함수), 예외 구문(`try / rescue / catch / after`), 사용자 정의 예외(`defexception`), 그리고 Erlang/Elixir 생태계를 지탱하는 **"Let It Crash(그냥 죽게 두라)"** 철학을 배웁니다.

## 1. 예상 가능한 실패 vs 예외적 오류

Elixir에서는 모든 오류를 크게 두 부류로 나누어 접근합니다.

| 구분 | 예시 | 권장 처리 방식 |
| --- | --- | --- |
| **예상 가능한 실패** | 파일 없음, 잘못된 사용자 입력, 네트워크 타임아웃, 중복 이메일 | `{:ok, result}` / `{:error, reason}` 튜플 반환 + `case` / `with` 처리 |
| **예상치 못한 버그·불가능한 상태** | `nil`에 대한 잘못된 연산, 깨진 내부 불변식, 필수 설정 파일 누락 | 예외를 잡지 않고 **크래시**시키고 Supervisor가 프로세스를 깨끗하게 재시작 |

### 튜플 반환과 `!` (bang) 함수의 쌍

Elixir 표준 라이브러리는 같은 기능에 대해 두 가지 버전을 함께 제공하는 관례가 있습니다.

- **일반 함수 (`File.read/1`)**: 성공 시 `{:ok, content}`, 실패 시 `{:error, reason}` 반환
- **느낌표(`!`) 함수 (`File.read!/1`)**: 성공 시 `content` 직접 반환, 실패 시 **예외 발생**

```elixir
# 예상 가능한 실패: 튜플로 안전하게 분기
case File.read("hello.txt") do
  {:ok, body} ->
    IO.puts(body)

  {:error, :enoent} ->
    IO.puts("파일이 존재하지 않습니다.")

  {:error, reason} ->
    IO.puts("읽기 실패: #{reason}")
end

# 반드시 있어야 하는 파일(예: 앱 부팅 시 설정): 실패하면 즉시 중단
content = File.read!("hello.txt")
```

직접 라이브러리를 만들 때도 `fetch_user/1` (튜플 반환)과 `fetch_user!/1` (값 반환 또는 예외)을 쌍으로 제공하면 호출자가 상황에 맞게 선택할 수 있어 관용적입니다.

```elixir
defmodule UserRepo do
  @users %{1 => %{id: 1, name: "민수"}}

  def fetch(id) do
    case Map.fetch(@users, id) do
      {:ok, user} -> {:ok, user}
      :error -> {:error, :not_found}
    end
  end

  def fetch!(id) do
    case fetch(id) do
      {:ok, user} -> user
      {:error, :not_found} -> raise KeyError, key: id, term: @users
    end
  end
end

UserRepo.fetch(1)   # => {:ok, %{id: 1, name: "민수"}}
UserRepo.fetch(99)  # => {:error, :not_found}
UserRepo.fetch!(1)  # => %{id: 1, name: "민수"}
# UserRepo.fetch!(99) => ** (KeyError) key 99 not found in: ...
```

## 2. 예외 발생과 `try / rescue`

Elixir에서 예외(error)를 발생시킬 때는 `raise/1` 또는 `raise/2`를 사용합니다.

```elixir
raise "문제가 발생했습니다."
# ** (RuntimeError) 문제가 발생했습니다.

raise ArgumentError, message: "양수가 필요합니다."
# ** (ArgumentError) 양수가 필요합니다.
```

예외를 잡아서 처리해야 할 때는 `try / rescue`를 사용합니다.

```elixir
result =
  try do
    File.read!("missing.txt")
  rescue
    e in File.Error ->
      {:error, Exception.message(e)}

    e in ArgumentError ->
      {:error, "잘못된 인자: #{e.message}"}
  end

IO.inspect(result)
# => {:error, "could not read file \"missing.txt\": no such file or directory"}
```

`rescue` 절 안에서 `e in SomeError` 문법을 쓰면 예외 구조체 전체를 `e`에 바인딩해 필드나 `Exception.message/1`에 접근할 수 있습니다. 예외 정보가 필요 없다면 `File.Error -> ...`처럼 모듈 이름만 적을 수도 있습니다.

> **참고**: 모든 예외를 무조건 잡는 `rescue _ ->` 패턴은 진짜 버그까지 숨겨 디버깅을 어렵게 만듭니다. 꼭 필요한 최상위 경계(예: HTTP 요청 핸들러, 외부 연동 래퍼)에서만 **처리 가능한 특정 예외**를 지정해 잡으세요.

### `try / else`와 `after`

`try` 블록에 `else`와 `after` 절을 붙일 수 있습니다.

- **`after`**: 예외 발생 여부와 관계없이 **항상** 실행됩니다(파일 핸들 정리, 임시 파일 삭제 등). 단, `after`의 반환값은 전체 `try` 표현식의 반환값을 바꾸지 않습니다.
- **`else`**: `try` 블록에서 아무 예외도 발생하지 않았을 때, 그 반환값을 패턴 매칭합니다.

```elixir
defmodule SafeMath do
  def inverse(x) do
    try do
      1 / x
    rescue
      ArithmeticError -> {:error, :division_by_zero}
    else
      value -> {:ok, value}
    after
      IO.puts("계산 시도 완료: #{inspect(x)}")
    end
  end
end

SafeMath.inverse(4)
# 계산 시도 완료: 4
# => {:ok, 0.25}

SafeMath.inverse(0)
# 계산 시도 완료: 0
# => {:error, :division_by_zero}
```

## 3. 사용자 정의 예외(`defexception`)

도메인에 맞는 명확한 예외 타입을 정의하고 싶을 때는 `defexception`을 사용합니다. 내부적으로는 구조체이며 `Exception` 비헤이비어를 구현합니다.

```elixir
defmodule InsufficientBalanceError do
  defexception [:account_id, :balance, :requested]

  @impl true
  def message(%__MODULE__{account_id: id, balance: balance, requested: requested}) do
    "계좌 #{id}의 잔액이 부족합니다. (잔액: #{balance}, 요청: #{requested})"
  end
end

defmodule Bank do
  def withdraw!(%{id: id, balance: balance}, amount) when amount > balance do
    raise InsufficientBalanceError,
      account_id: id,
      balance: balance,
      requested: amount
  end

  def withdraw!(%{balance: balance} = account, amount) do
    %{account | balance: balance - amount}
  end
end

try do
  Bank.withdraw!(%{id: "A-100", balance: 10_000}, 25_000)
rescue
  e in InsufficientBalanceError ->
    IO.puts(Exception.message(e))
end
```

```text
계좌 A-100의 잔액이 부족합니다. (잔액: 10000, 요청: 25000)
```

가장 간단한 형태의 사용자 정의 예외는 `defexception message: "기본 메시지"` 한 줄로도 정의할 수 있습니다.

## 4. `error`, `throw`, `exit`의 세 가지 종료 메커니즘

BEAM(Erlang VM)에는 비정상 흐름을 전파하는 세 가지 메커니즘이 있습니다.

| 메커니즘 | 발생 함수 | 잡는 절 | 주요 용도 |
| --- | --- | --- | --- |
| **Error (예외)** | `raise/1`, `raise/2` | `rescue` | 런타임 오류, 도메인 예외 (가장 자주 사용) |
| **Throw** | `throw/1` | `catch value` | 깊은 중첩에서 값을 즉시 탈출시킬 때 (드물게 사용) |
| **Exit** | `exit/1` | `catch :exit, reason` | 프로세스 종료 신호 전달 (OTP/동시성에서 중요) |

### `throw`와 `catch`

`throw`는 예외라기보다 깊은 재귀나 중첩 루프에서 값을 즉시 바깥으로 던지는 제어 흐름 도구입니다. 하지만 대부분은 `Enum.find/2`나 `Enum.reduce_while/3`으로 더 깔끔하게 해결할 수 있으므로 실무에서는 거의 쓰지 않습니다.

```elixir
try do
  Enum.each(1..100, fn n ->
    if rem(n, 17) == 0, do: throw({:found, n})
  end)

  :not_found
catch
  {:found, value} -> value
end
# => 17
```

### `exit`

`exit/1`은 현재 프로세스를 특정 이유(reason)와 함께 종료합니다. 프로세스가 종료될 때 연결된(linked) 다른 프로세스나 Supervisor에게 종료 신호가 전달되며, 이는 13장과 16장에서 본격적으로 다룹니다.

```elixir
try do
  exit(:shutdown)
catch
  :exit, reason -> "종료 신호 포착: #{inspect(reason)}"
end
# => "종료 신호 포착: :shutdown"
```

## 5. 함수 본문의 암묵적 `try`

Elixir에서는 함수 정의(`def`) 전체를 `try`로 감쌀 때 별도의 `try do ... end` 블록을 생략할 수 있습니다.

```elixir
defmodule FileHelper do
  def read_or_empty(path) do
    File.read!(path)
  rescue
    File.Error -> ""
  end
end

FileHelper.read_or_empty("no_such_file.txt")
# => ""
```

코드 들여쓰기가 한 단계 줄어들어 훨씬 깔끔해집니다.

## 6. "Let It Crash" 철학 이해하기

Elixir와 Erlang의 가장 유명한 설계 원칙은 **"Let It Crash(그냥 죽게 두라)"**입니다. 이 말은 "에러 처리를 대충 하라"거나 "버그를 방치하라"는 뜻이 **아닙니다**. 정확한 의미는 다음과 같습니다.

1. **방어적 코드로 버그를 숨기지 마세요.** 예상하지 못한 상태에 빠졌을 때 억지로 `nil`을 반환하거나 빈 `rescue`로 덮어 두면, 시스템이 오염된 상태로 계속 돌아가 더 큰 장애를 일으킵니다.
2. **예상 가능한 에러는 정상적으로 처리하세요.** 사용자 입력 오류, 파일 미존재, 외부 API의 4xx 응답 같은 문제는 `{:ok, _}` / `{:error, _}` 튜플과 `with`/`case`로 명시적으로 다룹니다.
3. **프로세스 격리와 복구에 의존하세요.** BEAM에서는 수만 개의 프로세스가 각자 독립된 메모리를 가집니다. 하나의 작업 프로세스가 크래시해도 다른 사용자의 요청을 처리하는 프로세스는 전혀 영향을 받지 않습니다.
4. **Supervisor가 알려진 정상 상태로 재시작합니다.** 크래시한 프로세스는 Supervisor(16장)에 의해 자동으로 초기의 깨끗한 상태로 재시작됩니다.

```elixir
# 방어적이지만 위험한 코드 (나쁜 예)
def process_order(order) do
  try do
    # 내부 어딘가의 버그로 KeyError나 MatchError가 발생해도 조용히 묻힘
    charge_and_ship(order)
  rescue
    _ -> :ok
  end
end

# Elixir다운 코드 (좋은 예)
def process_order(order) do
  with {:ok, validated} <- validate(order),
       {:ok, receipt} <- charge(validated) do
    ship(receipt)
  end
end
```

좋은 예의 `validate/1`, `charge/1`, `ship/1`은 예상 가능한 비즈니스 실패를 `{:error, reason}`으로 돌려줍니다. 반대로 절대 일어나면 안 되는 내부 버그가 생기면 프로세스가 크래시하고, 로그에 정확한 스택트레이스가 남으며, Supervisor가 새 프로세스로 복구해 줍니다.

## 7. `with`와 에러 처리의 결합: 실전 패턴

앞에서 배운 `with`와 `rescue`, 그리고 튜플 관례를 합치면 실제 서비스 코드가 어떻게 생겼는지 한눈에 볼 수 있습니다.

```elixir
defmodule ReportExporter do
  def export(path, rows) do
    with :ok <- ensure_rows(rows),
         csv = encode_csv(rows),
         :ok <- write_file(path, csv) do
      {:ok, path}
    end
  end

  defp ensure_rows([]), do: {:error, :empty_rows}
  defp ensure_rows(_rows), do: :ok

  defp encode_csv(rows) do
    Enum.map_join(rows, "\n", fn row -> Enum.join(row, ",") end)
  end

  defp write_file(path, content) do
    case File.write(path, content) do
      :ok -> :ok
      {:error, reason} -> {:error, {:write_failed, reason}}
    end
  end
end

ReportExporter.export("/tmp/report.csv", [])
# => {:error, :empty_rows}
```

이처럼 핵심 로직은 예외가 아니라 명확한 `{:ok, _}` / `{:error, _}` 흐름으로 표현하고, `try / rescue`는 외부 경계나 진짜 예외 상황에 아껴 두는 것이 건강한 Elixir 코드의 비결입니다.

## 요약

- Elixir는 **예상 가능한 실패**를 `{:ok, value}` / `{:error, reason}` 튜플과 `case`/`with`로 다루고, **예상치 못한 오류**는 예외를 발생시켜 빠르게 드러냅니다.
- 표준 라이브러리는 튜플을 반환하는 일반 함수(`File.read/1`)와 예외를 발생시키는 `!` 함수(`File.read!/1`)를 쌍으로 제공합니다.
- `try / rescue / else / after`로 예외를 처리할 수 있으며, `defexception`으로 도메인에 맞는 사용자 정의 예외를 만듭니다.
- BEAM의 세 가지 비정상 흐름 메커니즘은 `error`(`raise`/`rescue`), `throw`(`throw`/`catch`), `exit`(`exit`/`catch :exit, reason`)입니다.
- **"Let It Crash"**는 버그를 억지로 숨기지 말고 독립된 프로세스가 깨끗하게 실패한 뒤 Supervisor가 정상 상태로 재시작하도록 설계하라는 OTP의 핵심 철학입니다.

## 연습문제

1. 문자열을 정수로 파싱해 양수인지 검증하는 `PositiveInt.parse/1` (`{:ok, n}` 또는 `{:error, reason}` 반환)과 `PositiveInt.parse!/1` (정수 반환 또는 `ArgumentError` 발생)을 쌍으로 구현하세요.
2. `try / rescue`에서 `rescue _ -> :ok`처럼 모든 예외를 무작정 잡는 안티패턴이 왜 위험한지 "Let It Crash" 철학과 연결해 설명하세요.
3. `InvalidEmailError` 사용자 정의 예외를 `defexception`으로 정의하고, 이메일에 `"@"`가 없으면 이 예외를 발생시키는 `Email.validate!/1` 함수를 작성하세요.
4. `error`(`raise`), `throw`, `exit`의 차이점과 각각 어떤 상황에서 쓰이는지 표로 정리하세요.
5. 아래 코드를 `try / rescue` 없이 `with`와 `{:ok, _}` / `{:error, _}` 튜플을 사용하는 관용적인 Elixir 코드로 리팩터링하세요.
   ```elixir
   def load_user_name(path) do
     try do
       content = File.read!(path)
       String.trim(content)
     rescue
       File.Error -> "알 수 없음"
     end
   end
   ```

---

📖 [◀ 이전: 11장. 문자열, 바이너리와 시길(Sigil)](ch11-문자열바이너리와시길.md) | [목차](00-목차.md) | [다음: 13장. BEAM 경량 프로세스와 메시지 전달 ▶](ch13-경량프로세스와메시지전달.md)
