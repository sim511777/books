# 17장. Mix 프로젝트, 의존성과 ExUnit 테스트

📖 [◀ 이전: 16장. Supervisor와 내결함성 OTP 앱](ch16-Supervisor와OTP.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: OTP 기반 작업 큐와 캐시 서버 ▶](ch18-실전프로젝트OTP작업큐.md)

---

지금까지 학습한 문법과 OTP 개념을 실제 서비스로 발전시키려면 일관된 프로젝트 구조, 외부 라이브러리(의존성) 관리, 환경별 설정, 코드 품질 점검, 그리고 신뢰할 수 있는 자동화 테스트가 필수입니다. Elixir는 이 모든 기능을 별도의 서드파티 도구 없이 기본 빌드 도구인 **Mix**와 내장 테스트 프레임워크인 **ExUnit**으로 제공합니다.

이 장에서는 `mix new`로 프로젝트를 생성하고 구조를 이해하는 것부터 `mix.exs`의 핵심 설정, Hex 패키지 관리, `config/` 환경 분리, `ExUnit` 단위 테스트와 비동기 테스트(`async: true`), `GenServer` 테스트 전략, 그리고 `Doctest`와 커스텀 Mix 태스크 작성까지 실무에 필요한 내용을 체계적으로 살펴봅니다.

## 17.1 Mix 프로젝트 생성과 디렉터리 구조

Elixir에서 새 프로젝트를 생성할 때는 `mix new` 명령을 사용합니다. 슈퍼비전 트리를 포함한 OTP 앱을 만들려면 `--sup` 옵션을 붙입니다.

```bash
mix new task_hub --sup
cd task_hub
```

생성된 디렉터리 구조는 다음과 같습니다.

```text
task_hub/
├── _build/              # 컴파일된 BEAM 파일과 빌드 산출물 (Git 제외)
├── config/              # (선택) 환경별 설정 파일 (config.exs, dev.exs, test.exs, prod.exs)
├── deps/                # 다운로드한 외부 의존성 소스 (Git 제외)
├── lib/
│   ├── task_hub.ex
│   └── task_hub/
│       └── application.ex
├── test/
│   ├── task_hub_test.exs
│   └── test_helper.exs
├── .formatter.exs       # mix format 규칙 설정
├── .gitignore
├── mix.exs              # 프로젝트 메타데이터, 의존성, OTP 앱 설정
└── README.md
```

자주 사용하는 Mix CLI 명령을 표로 정리하면 다음과 같습니다.

| 명령 | 설명 |
| --- | --- |
| `mix deps.get` | `mix.exs`에 선언된 외부 의존성을 다운로드합니다. |
| `mix compile` | 프로젝트 소스를 컴파일합니다. |
| `mix test` | `test/` 아래의 모든 ExUnit 테스트를 실행합니다. |
| `mix format` | `.formatter.exs` 기준에 따라 코드 서식을 자동 정렬합니다. |
| `iex -S mix` | 현재 프로젝트를 컴파일하고 애플리케이션을 띄운 채 IEx를 실행합니다. |
| `mix release` | 독립 실행 가능한 프로덕션 릴리스를 빌드합니다. |

## 17.2 `mix.exs`와 의존성 관리

`mix.exs`는 프로젝트의 설계도 역할을 합니다. 대표적으로 `project/0`, `application/0`, `deps/0` 세 함수를 정의합니다.

```elixir
defmodule TaskHub.MixProject do
  use Mix.Project

  def project do
    [
      app: :task_hub,
      version: "0.1.0",
      elixir: "~> 1.17",
      start_permanent: Mix.env() == :prod,
      deps: deps(),
      aliases: aliases()
    ]
  end

  def application do
    [
      extra_applications: [:logger],
      mod: {TaskHub.Application, []}
    ]
  end

  defp deps do
    [
      {:jason, "~> 1.4"},
      {:req, "~> 0.5"},
      {:credo, "~> 1.7", only: [:dev, :test], runtime: false},
      {:ex_doc, "~> 0.34", only: :dev, runtime: false}
    ]
  end

  defp aliases do
    [
      check: ["format --check-formatted", "credo --strict", "test"]
    ]
  end
end
```

### 의존성 버전 제약과 옵션

Elixir의 패키지 저장소는 **Hex(hex.pm)** 입니다. 의존성 버전은 시맨틱 버저닝(SemVer)의 비관적 연산자 `~>`를 주로 사용합니다.

- `"~> 1.4"`: `>= 1.4.0 and < 2.0.0` (마이너·패치 업데이트 허용)
- `"~> 1.4.2"`: `>= 1.4.2 and < 1.5.0` (패치 업데이트만 허용)
- `only: [:dev, :test]`: 개발 및 테스트 환경에서만 컴파일합니다.
- `runtime: false`: 프로덕션 릴리스 실행 시 애플리케이션으로 자동 기동하지 않습니다(정적 분석기, 문서 생성 도구 등).

의존성을 추가하거나 수정한 뒤에는 반드시 `mix deps.get`을 실행하세요. 내려받은 정확한 버전은 **`mix.lock`** 파일에 고정되므로, 팀 전체가 동일한 빌드를 재현할 수 있도록 `mix.lock`을 Git 저장소에 커밋해야 합니다.

`aliases/0`에 정의한 `check` 별칭 덕분에 이제 `mix check` 한 번으로 포맷 검사, 정적 분석, 테스트를 한꺼번에 실행할 수 있습니다.

## 17.3 환경별 설정 (`Config`)

Mix는 기본적으로 `:dev`, `:test`, `:prod` 세 가지 환경(`Mix.env()`)을 제공합니다. `config/config.exs` 파일을 만들고 환경별 파일을 불러오는 구조가 표준입니다.

```elixir
# config/config.exs
import Config

config :task_hub,
  max_retries: 3,
  cache_ttl_ms: :timer.minutes(5)

config :logger, level: :info

import_config "#{config_env()}.exs"
```

```elixir
# config/test.exs
import Config

config :task_hub,
  max_retries: 1,
  cache_ttl_ms: 100

config :logger, level: :warning
```

코드에서는 `Application.get_env/3` 또는 `Application.fetch_env!/2`로 설정 값을 읽습니다.

```elixir
ttl = Application.get_env(:task_hub, :cache_ttl_ms, :timer.minutes(5))
```

운영 환경의 비밀키(API 키, DB URL 등)처럼 **빌드 시점이 아니라 실행 시점**에 환경 변수에서 읽어야 하는 값은 `config/runtime.exs`에 작성합니다.

```elixir
# config/runtime.exs
import Config

if config_env() == :prod do
  api_key =
    System.get_env("TASK_HUB_API_KEY") ||
      raise "환경 변수 TASK_HUB_API_KEY가 설정되지 않았습니다."

  config :task_hub, api_key: api_key
end
```

> **참고**: `config.exs`는 **컴파일 시점**에 평가되므로 `System.get_env/1`을 프로덕션 비밀키 읽기에 사용하면 Docker 빌드 시점의 값이 박혀 버릴 수 있습니다. 비밀키와 배포별 설정은 반드시 `config/runtime.exs`에 두세요.

## 17.4 ExUnit으로 단위 테스트 작성하기

Elixir의 표준 테스트 프레임워크인 **ExUnit**은 빠르고 간결하며 동시 실행을 기본으로 지원합니다. `test/test_helper.exs`에는 보통 `ExUnit.start()` 한 줄이 들어 있으며, 테스트 파일 이름은 반드시 `*_test.exs`로 끝나야 합니다.

간단한 순수 모듈과 테스트를 작성해 보겠습니다.

```elixir
# lib/task_hub/slug.ex
defmodule TaskHub.Slug do
  @doc """
  문자열을 URL에 안전한 소문자 슬러그로 변환합니다.

  ## 예제

      iex> TaskHub.Slug.generate("Hello Elixir World!")
      "hello-elixir-world"

      iex> TaskHub.Slug.generate("  OTP   27  ")
      "otp-27"
  """
  def generate(text) when is_binary(text) do
    text
    |> String.trim()
    |> String.downcase()
    |> String.replace(~r/[^a-z0-9가-힣\s-]/u, "")
    |> String.replace(~r/[\s-]+/, "-")
  end
end
```

```elixir
# test/task_hub/slug_test.exs
defmodule TaskHub.SlugTest do
  use ExUnit.Case, async: true
  doctest TaskHub.Slug

  alias TaskHub.Slug

  describe "generate/1" do
    test "공백과 특수문자를 정규화한다" do
      assert Slug.generate("Hello, Elixir 1.17!") == "hello-elixir-117"
    end

    test "한글 제목도 슬러그로 변환한다" do
      assert Slug.generate("Elixir 기초 강좌") == "elixir-기초-강좌"
    end

    test "빈 문자열은 빈 문자열을 반환한다" do
      assert Slug.generate("   ") == ""
    end
  end
end
```

### 주요 단언(Assertion) 매크로

ExUnit은 패턴 매칭을 자연스럽게 활용할 수 있는 간결한 단언을 제공합니다.

```elixir
assert 1 + 1 == 2
refute is_nil("elixir")

# 패턴 매칭 검증과 값 바인딩
assert {:ok, user} = {:ok, %{name: "지민"}}
assert user.name == "지민"

# 예외 발생 검증
assert_raise FunctionClauseError, fn ->
  Slug.generate(123)
end

# 프로세스 메시지 수신 검증
send(self(), {:done, 42})
assert_receive {:done, 42}, 100
```

`doctest TaskHub.Slug`를 선언하면 `@doc` 내부의 `iex>` 예제들이 자동으로 테스트 케이스로 실행됩니다. 문서와 구현이 어긋나는 것을 원천적으로 막아 주는 Elixir의 강력한 기능입니다.

## 17.5 `setup`과 `start_supervised!`로 OTP 프로세스 테스트하기

순수 함수가 아니라 `GenServer`나 `Supervisor`를 테스트할 때는 각 테스트가 서로의 상태에 영향을 주지 않도록 **격리(isolation)** 해야 합니다. 이때 ExUnit의 **`start_supervised!/1`** 이 핵심 역할을 합니다.

```elixir
# test/task_hub/counter_test.exs
defmodule TaskHub.CounterTest do
  use ExUnit.Case, async: true

  setup do
    # 테스트가 끝날 때 자동으로 종료되는 격리된 GenServer 시작
    pid = start_supervised!({MyApp.Counter, 0})
    %{counter: pid}
  end

  test "증가와 조회가 정상 동작한다", %{counter: pid} do
    GenServer.cast(pid, :inc)
    GenServer.cast(pid, :inc)
    assert GenServer.call(pid, :get) == 2
  end

  test "테스트 간 상태가 공유되지 않는다", %{counter: pid} do
    assert GenServer.call(pid, :get) == 0
  end
end
```

### `async: true`를 사용할 때의 주의점

- **전역 이름 충돌 피하기**: `name: __MODULE__`처럼 고정된 이름으로 등록하는 서버는 `async: true`로 동시에 테스트하면 이름 충돌로 실패합니다. 테스트 시에는 `name` 옵션을 비우거나 `name: :"counter_#{System.unique_integer()}"`처럼 고유 이름을 부여하세요.
- **전역 환경 변수 변경 주의**: `Application.put_env/3`나 `Logger` 레벨 변경처럼 전역 상태를 건드리는 테스트는 반드시 `async: false`(기본값)로 두어야 합니다.

`mix test`를 실행할 때 유용한 옵션은 다음과 같습니다.

```bash
mix test test/task_hub/slug_test.exs        # 특정 파일만 실행
mix test test/task_hub/slug_test.exs:12     # 특정 줄의 테스트만 실행
mix test --failed                           # 직전에 실패한 테스트만 재실행
mix test --stale                            # 변경된 파일과 관련된 테스트만 실행
mix test --cover                            # 코드 커버리지 측정
```

## 17.6 코드 품질과 커스텀 Mix 태스크

### 코드 포맷터(`.formatter.exs`)

Elixir는 공식 포맷터를 내장합니다. `mix format`을 실행하면 팀 전체가 논쟁 없이 일관된 코드 스타일을 유지할 수 있습니다. CI 파이프라인에서는 `mix format --check-formatted`로 포맷 누락을 검사합니다.

### 커스텀 Mix 태스크 만들기

반복되는 관리 작업은 `lib/mix/tasks/` 아래에 모듈을 만들어 손쉽게 `mix <이름>` 명령으로 확장할 수 있습니다.

```elixir
# lib/mix/tasks/greet.ex
defmodule Mix.Tasks.Greet do
  @shortdoc "지정한 이름에 인사 메시지를 출력합니다."
  use Mix.Task

  @impl Mix.Task
  def run(args) do
    name = List.first(args) || "Elixir"
    Mix.shell().info("안녕하세요, #{name}님!")
  end
end
```

터미널에서 바로 실행할 수 있습니다.

```bash
mix greet 지민
# 안녕하세요, 지민님!
```

`Mix.Task`를 실행할 때 OTP 애플리케이션과 의존성을 모두 시작해야 한다면 `run/1` 첫 줄에 `Mix.Task.run("app.start")`를 호출하면 됩니다.

---

## 요약

- **Mix**는 프로젝트 생성(`mix new`), 컴파일, 의존성 관리, 포맷팅, 테스트, 릴리스까지 하나로 통합한 Elixir 표준 빌드 도구입니다.
- **`mix.exs`** 에서 앱 메타데이터, `application/0` 콜백, Hex 의존성(`deps/0`), 작업 별칭(`aliases/0`)을 선언하며 **`mix.lock`** 으로 버전을 고정합니다.
- 컴파일 시점 설정은 `config/config.exs`와 환경별 파일에, **실행 시점 비밀키**는 `config/runtime.exs`에 분리합니다.
- **ExUnit**은 패턴 매칭 기반의 간결한 단언(`assert`, `assert_raise`, `assert_receive`)과 문서 검증을 자동화하는 **`doctest`** 를 제공합니다.
- `GenServer` 테스트에서는 **`start_supervised!/1`** 로 테스트별 격리된 프로세스를 띄우고, 전역 이름을 쓰지 않아야 `async: true`를 안전하게 활용할 수 있습니다.
- `lib/mix/tasks/` 아래에 `use Mix.Task` 모듈을 작성하면 프로젝트 전용 CLI 명령을 손쉽게 추가할 수 있습니다.

## 연습문제

1. `mix new memo_app --sup` 명령으로 새 프로젝트를 생성하고, `mix.exs`의 `aliases/0`에 포맷 검사와 테스트를 한 번에 실행하는 `ci` 별칭을 추가해 보세요.
2. `config/config.exs`, `config/test.exs`, `config/runtime.exs`의 평가 시점 차이를 정리하고, DB 비밀번호를 `config/prod.exs`에 두면 안 되는 이유를 설명해 보세요.
3. 입력 문자열 리스트에서 중복을 제거하고 오름차순으로 정렬하는 `TaskHub.Tags.normalize/1` 함수를 작성하고, `@doc`의 `iex>` 예제와 `doctest`로 테스트를 통과시켜 보세요.
4. `start_supervised!/1`을 사용해 16장의 `MyApp.Counter`가 비정상 종료된 뒤에도 슈퍼바이저에 의해 복구되는 동작을 ExUnit 테스트(`Process.exit(pid, :kill)` 활용)로 검증해 보세요.
5. `lib/mix/tasks/stats.ex`에 현재 프로젝트의 `lib/` 디렉터리 내 `.ex` 파일 개수를 출력하는 `mix stats` 커스텀 태스크를 구현해 보세요.

---

📖 [◀ 이전: 16장. Supervisor와 내결함성 OTP 앱](ch16-Supervisor와OTP.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: OTP 기반 작업 큐와 캐시 서버 ▶](ch18-실전프로젝트OTP작업큐.md)
