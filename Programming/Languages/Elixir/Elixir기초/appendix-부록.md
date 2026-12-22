# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: OTP 기반 작업 큐와 캐시 서버](ch18-실전프로젝트OTP작업큐.md) | [목차](00-목차.md)

---

이 부록은 Elixir 코드를 작성하거나 디버깅할 때 빠르게 찾아볼 수 있는 핵심 치트시트입니다. 문법 요약, `Enum`/`Stream` 주요 함수 표, OTP 콜백 요약, 그리고 앞으로 학습을 이어 갈 때 도움이 되는 공식 자료와 생태계 도구를 정리했습니다.

## A. Elixir 문법 치트시트

### 기본 자료형과 컬렉션

| 자료형 | 리터럴 예제 | 특징 |
| --- | --- | --- |
| 정수 / 실수 | `42`, `1_000`, `0xFF`, `3.14` | 정수는 임의 정밀도(오버플로 없음) |
| 아톰 | `:ok`, `:error`, `true`, `nil` | 이름이 곧 값인 상수 (`GC` 되지 않음) |
| 문자열 | `"안녕하세요"`, `"""여러 줄"""` | UTF-8 인코딩 바이너리 |
| 리스트 | `[1, 2, 3]`, `[head | tail]` | 연결 리스트(앞쪽 추가 `O(1)`) |
| 튜플 | `{:ok, value}` | 연속 메모리(크기 고정, 인덱스 조회 `O(1)`) |
| 맵 | `%{name: "지민", age: 28}` | 키-값 해시 맵(패턴 매칭 지원) |
| 키워드 리스트 | `[name: "지민", timeout: 5000]` | 순서 유지, 중복 키 허용(옵션 전달용) |
| 구조체 | `%User{name: "지민"}` | 이름이 지정된 맵(컴파일 시 필드 검증) |
| 범위 | `1..10`, `1..10//2` | 메모리 효율적인 지연 범위 |
| 익명 함수 | `fn x -> x * 2 end`, `&(&1 * 2)` | 호출 시 점(`.`) 사용: `f.(3)` |

### 패턴 매칭, 핀 연산자, 파이프

```elixir
# 매치 연산자(=)와 구조 분해
{:ok, %{name: name}} = {:ok, %{name: "지민", role: :admin}}
[first | rest] = [1, 2, 3]

# 핀 연산자(^): 재바인딩하지 않고 기존 값과 비교
expected = :ok
{^expected, value} = {:ok, 42}

# 파이프 연산자(|>): 앞 표현식의 결과를 다음 함수의 첫 번째 인자로 전달
result =
  "  hello elixir  "
  |> String.trim()
  |> String.upcase()
  |> String.split()
# ["HELLO", "ELIXIR"]
```

### 함수 정의, 가드, 다중 절

```elixir
defmodule Math do
  def divide(_a, 0), do: {:error, :zero_division}
  def divide(a, b) when is_number(a) and is_number(b), do: {:ok, a / b}
end
```

### 제어 흐름 요약

```elixir
# case: 하나의 값을 여러 패턴으로 분기
case fetch_user(id) do
  {:ok, user} when user.active -> {:ok, user}
  {:ok, _user} -> {:error, :inactive}
  :error -> {:error, :not_found}
end

# cond: 여러 불린 조건을 순차 평가
cond do
  score >= 90 -> "A"
  score >= 80 -> "B"
  true -> "C"
end

# with: {:ok, _} 체이닝과 조기 실패 처리
with {:ok, raw} <- read_file(path),
     {:ok, data} <- decode(raw) do
  {:ok, data}
else
  {:error, reason} -> {:error, reason}
end
```

### 유용한 IEx 명령어

| 명령어 | 설명 |
| --- | --- |
| `h Enum.map/2` | 함수 문서(`@doc`) 출력 |
| `i value` | 값의 자료형, 프로토콜, 내부 정보 확인 |
| `r MyModule` | 변경된 모듈 다시 컴파일·로드 |
| `recompile()` | Mix 프로젝트 전체 변경분 재컴파일 |
| `v()` / `v(3)` | 직전 결과 / N번째 평가 결과 재사용 |
| `:observer.start()` | BEAM GUI 모니터링 도구 실행 |

## B. `Enum` / `Stream` 주요 함수 표

`Enum`은 즉시 평가(eager)로 결과를 반환하며, `Stream`은 지연 평가(lazy)로 파이프라인을 조합한 뒤 최종 단계(`Enum.to_list/1`, `Enum.take/2` 등)에서 실행합니다.

| 함수 | 용도 | 예제 | 결과 |
| --- | --- | --- | --- |
| `Enum.map/2` | 각 원소 변환 | `Enum.map([1, 2, 3], &(&1 * 2))` | `[2, 4, 6]` |
| `Enum.filter/2` | 조건을 만족하는 원소만 선택 | `Enum.filter(1..5, &(rem(&1, 2) == 0))` | `[2, 4]` |
| `Enum.reject/2` | 조건을 만족하는 원소 제외 | `Enum.reject(1..5, &(&1 > 3))` | `[1, 2, 3]` |
| `Enum.reduce/3` | 누적값으로 축약 | `Enum.reduce([1, 2, 3], 0, &+/2)` | `6` |
| `Enum.find/2` | 첫 일치 원소 반환 | `Enum.find([1, 2, 3], &(&1 > 1))` | `2` |
| `Enum.any?/2` | 하나라도 참인지 검사 | `Enum.any?([1, 2, 3], &(&1 == 2))` | `true` |
| `Enum.all?/2` | 모두 참인지 검사 | `Enum.all?([2, 4, 6], &(rem(&1, 2) == 0))` | `true` |
| `Enum.count/2` | 조건 일치 개수 | `Enum.count(1..10, &(&1 <= 3))` | `3` |
| `Enum.sum/1` | 숫자 합계 | `Enum.sum(1..5)` | `15` |
| `Enum.sort/2` | 정렬 | `Enum.sort([3, 1, 2], :desc)` | `[3, 2, 1]` |
| `Enum.uniq/1` | 중복 제거 | `Enum.uniq([1, 2, 1, 3])` | `[1, 2, 3]` |
| `Enum.group_by/2` | 키 기준 그룹화 | `Enum.group_by(["a", "bb", "c"], &String.length/1)` | `%{1 => ["a", "c"], 2 => ["bb"]}` |
| `Enum.chunk_every/2` | 지정 크기로 묶기 | `Enum.chunk_every([1, 2, 3, 4], 2)` | `[[1, 2], [3, 4]]` |
| `Enum.flat_map/2` | 변환 후 한 단계 평탄화 | `Enum.flat_map([1, 2], &[&1, &1 * 10])` | `[1, 10, 2, 20]` |
| `Enum.zip/2` | 두 컬렉션을 튜플로 묶기 | `Enum.zip([:a, :b], [1, 2])` | `[a: 1, b: 2]` |
| `Stream.iterate/2` | 무한 수열 생성 | `Stream.iterate(1, &(&1 * 2)) \|> Enum.take(4)` | `[1, 2, 4, 8]` |
| `Stream.map/2` | 지연 변환 | `1..1_000_000 \|> Stream.map(&(&1 * 2)) \|> Enum.take(3)` | `[2, 4, 6]` |
| `File.stream!/1` | 대용량 파일 줄 단위 지연 읽기 | `File.stream!("log.txt") \|> Stream.take(5) \|> Enum.to_list()` | 상위 5줄 |

## C. OTP 콜백 요약

### `GenServer` 주요 콜백

| 콜백 | 호출 계기 | 대표적인 반환값 |
| --- | --- | --- |
| `init(init_arg)` | `start_link/3` 직후 서버 초기화 | `{:ok, state}`, `{:ok, state, {:continue, term}}`, `{:stop, reason}` |
| `handle_call(msg, from, state)` | `GenServer.call/3` (동기) | `{:reply, reply, new_state}`, `{:noreply, new_state}` |
| `handle_cast(msg, state)` | `GenServer.cast/2` (비동기) | `{:noreply, new_state}`, `{:stop, reason, new_state}` |
| `handle_info(msg, state)` | `send/2`, `Process.send_after/3`, `:DOWN` 등 일반 메시지 | `{:noreply, new_state}`, `{:stop, reason, new_state}` |
| `handle_continue(term, state)` | `init/1` 또는 핸들러 반환 직후 비차단 후속 작업 | `{:noreply, new_state}` |
| `terminate(reason, state)` | 정상/종료 신호 시 정리 작업 | 반환값 무시 |

### `Supervisor` / `DynamicSupervisor` 핵심 옵션

| 항목 | 주요 값 | 설명 |
| --- | --- | --- |
| `:strategy` | `:one_for_one`, `:one_for_all`, `:rest_for_one` | 자식 종료 시 재시작 범위 (`DynamicSupervisor`는 `:one_for_one`만 지원) |
| `:restart` | `:permanent`, `:transient`, `:temporary` | 개별 자식의 재시작 조건 |
| `:shutdown` | `5000`(ms), `:infinity`, `:brutal_kill` | 종료 시 대기 시간 |
| `:max_restarts` | 기본 `3` | `max_seconds` 내 허용되는 최대 재시작 횟수 |
| `:max_seconds` | 기본 `5` | 재시작 빈도 측정 시간 창(초) |

### `Application` 콜백

| 콜백 | 설명 |
| --- | --- |
| `start(type, args)` | 애플리케이션 시작 시 호출. 루트 슈퍼바이저의 `{:ok, pid}`를 반환해야 합니다. |
| `stop(state)` | 애플리케이션이 모두 종료된 뒤 최종 정리 작업이 필요할 때 구현합니다. |

## D. 참고 자료 및 생태계 도구

### 공식 문서와 가이드

- **Elixir 공식 홈페이지 및 가이드**: <https://elixir-lang.org/getting-started/introduction.html>
- **Elixir 표준 라이브러리 문서(HexDocs)**: <https://hexdocs.pm/elixir/>
- **Hex 패키지 저장소**: <https://hex.pm/>
- **Erlang/OTP 공식 문서**: <https://www.erlang.org/doc/>
- **Elixir School (한국어 번역 지원)**: <https://elixirschool.com/ko>

### 다음 단계로 배워 볼 대표 라이브러리

| 분야 | 라이브러리 / 프레임워크 | 설명 |
| --- | --- | --- |
| 웹 프레임워크 | **Phoenix** / **Phoenix LiveView** | 고성능 실시간 웹 앱과 서버 사이드 인터랙티브 UI |
| 데이터베이스 | **Ecto** | 스키마, 변경셋(Changeset), 컴포저블 쿼리 도구 |
| 백그라운드 작업 | **Oban** | PostgreSQL 기반의 내구성 있는 실전 작업 큐 |
| HTTP 클라이언트 | **Req** / **Finch** | 현대적이고 간결한 Elixir HTTP 클라이언트 |
| JSON 처리 | **Jason** (Elixir 1.18+ 내장 `JSON` 모듈도 도입) | 고속 JSON 인코딩·디코딩 |
| 정적 분석 / 문서 | **Credo** / **ExDoc** / **Dialyxir** | 코드 스타일 점검, HTML API 문서 생성, 타입 분석 |
| 데이터 파이프라인 | **Broadway** | Kafka, SQS, RabbitMQ용 동시성 데이터 처리 파이프라인 |
| 대화형 노트북 | **Livebook** | Elixir 코드 실행, 시각화, ML(Nx/Bumblebee) 실험 환경 |

---

📖 [◀ 이전: 18장. 실전 프로젝트: OTP 기반 작업 큐와 캐시 서버](ch18-실전프로젝트OTP작업큐.md) | [목차](00-목차.md)
