# 13장. Application과 Release, rebar3

[◀ 이전: 12장. Supervisor와 감독트리설계](ch12-Supervisor와감독트리설계.md) | [📖 목차](00-목차.md) | [다음: 14장. ETS, DETS와 Mnesia 저장소 ▶](ch14-ETS_DETS와Mnesia저장소.md)

---

12장까지 완성한 감독 트리는 `erl` 셸에서 수동으로 `start_link/0`를 호출해 띄울 수 있지만, 실제 서비스는 이런 식으로 배포하지 않는다. OTP에서는 하나의 독립적인 소프트웨어 단위를 **Application**으로 패키징하고, 여러 Application과 설정, 그리고 필요하면 Erlang 런타임(ERTS) 자체까지 하나로 묶어 **Release**로 배포한다. 이 전체 빌드·의존성·릴리즈 과정을 현대적으로 자동화해 주는 표준 도구가 바로 **`rebar3`**다.

---

## 13.1 OTP Application의 개념과 종류

Erlang/OTP에서 Application은 단순한 "실행 파일"이 아니라, **시작하고 중지할 수 있으며 다른 Application이 의존할 수 있는 모듈 묶음**이다.

- **Active Application(실행형)**: `mod` 콜백이 있어 시작 시 최상위 Supervisor를 띄우고 자체 프로세스 트리를 유지한다(예: 웹 서버, 작업 큐, 우리가 만드는 대부분의 서비스).
- **Library Application(라이브러리형)**: `mod` 콜백이 없고 유틸리티 함수·데이터 구조만 제공한다(예: `stdlib`, JSON 파서 라이브러리).

### `application` 비헤이비어 콜백

Active Application은 `-behaviour(application).`을 선언하고 `start/2`와 `stop/1`을 구현한다.

```erlang
-module(taskq_app).
-behaviour(application).

-export([start/2, prep_stop/1, stop/1]).

-spec start(application:start_type(), term()) ->
    {ok, pid()} | {ok, pid(), term()} | {error, term()}.
start(_StartType, _StartArgs) ->
    taskq_sup:start_link().

-spec prep_stop(term()) -> term().
prep_stop(State) ->
    %% 감독 트리가 종료되기 직전에 실행된다 (예: 로드밸런서 연결 드레인)
    logger:info("taskq 종료 준비 중..."),
    State.

-spec stop(term()) -> ok.
stop(_State) ->
    logger:info("taskq 종료 완료"),
    ok.
```

- `start/2`: 보통 최상위 Supervisor의 `start_link()`를 호출해 `{ok, SupPid}`를 반환한다.
- `prep_stop/1` (선택): 자식 프로세스들이 **아직 살아 있는 상태**에서 호출되므로, 신규 트래픽 차단이나 정상 종료 준비에 적합하다.
- `stop/1`: 감독 트리가 모두 정리된 **직후**에 호출된다.

### Application 시작 유형(Start Type)

Release 부팅 시 각 Application을 어떤 중요도로 취급할지 지정할 수 있다.

| 유형 | Application이 종료될 때의 동작 |
| --- | --- |
| `permanent` | 이유를 불문하고 **전체 Erlang 노드(시스템)가 종료**된다. |
| `transient` | 정상 종료(`normal`)는 허용하고, **비정상 종료 시 전체 노드를 종료**한다. |
| `temporary` | 어떻게 종료되든 해당 Application만 멈추고 **다른 Application은 계속 실행**된다. |

---

## 13.2 `.app.src` 리소스 파일과 환경 변수

OTP는 각 Application의 메타데이터를 `ebin/<app>.app` 파일에서 읽는다. `rebar3` 프로젝트에서는 소스 트리의 `src/<app>.app.src`를 작성하면 빌드 시 `modules` 목록과 `vsn` 등을 자동으로 채워 `ebin/<app>.app`을 생성한다.

```erlang
{application, taskq, [
    {description, "Fault-tolerant task queue OTP application"},
    {vsn, "0.1.0"},
    {registered, [taskq_sup, taskq_worker_sup]},
    {mod, {taskq_app, []}},
    {applications, [
        kernel,
        stdlib
    ]},
    {env, [
        {max_workers, 8},
        {queue_timeout_ms, 5000}
    ]},
    {modules, []},
    {licenses, ["Apache-2.0"]},
    {links, []}
]}.
```

| 키 | 설명 |
| --- | --- |
| `description` | 애플리케이션 설명 문자열 |
| `vsn` | 버전 문자열(시맨틱 버저닝 권장) |
| `registered` | 이 애플리케이션이 로컬 등록하는 프로세스 이름 목록(이름 충돌 검사용) |
| `mod` | `{AppCallbackMod, StartArgs}` — Active Application의 진입점 |
| `applications` | 먼저 시작되어야 하는 의존 애플리케이션 목록(`kernel`, `stdlib`은 필수) |
| `env` | 기본 환경 변수 키-값 리스트 |

### 환경 변수 읽기

코드에서 하드코딩 대신 `application:get_env/3`를 사용하면, 배포 시점에 `sys.config`만으로 동작을 바꿀 수 있다.

```erlang
MaxWorkers = application:get_env(taskq, max_workers, 4),
TimeoutMs  = application:get_env(taskq, queue_timeout_ms, 5000).
```

셸에서 빠르게 모든 의존 Application을 한 번에 기동하려면 `application:ensure_all_started/1`을 사용한다.

```erlang
1> application:ensure_all_started(taskq).
{ok, [taskq]}
2> application:get_env(taskq, max_workers).
{ok, 8}
3> application:set_env(taskq, max_workers, 16).
ok
```

---

## 13.3 `rebar3`로 프로젝트 생성하기

`rebar3`는 Erlang 생태계의 사실상 표준 빌드 도구다. 의존성 관리(Hex.pm), 컴파일, 테스트, 셸 실행, Dialyzer 검사, 릴리즈 생성을 모두 단일 CLI로 수행한다.

```bash
# 설치 확인
rebar3 version

# 새 OTP 릴리즈 프로젝트 생성 (권장)
rebar3 new release taskq
cd taskq
```

생성된 디렉터리 구조는 다음과 같다.

```text
taskq/
├── rebar.config              # 빌드, 의존성, relx 릴리즈, 프로파일 설정
├── apps/
│   └── taskq/
│       └── src/
│           ├── taskq.app.src
│           ├── taskq_app.erl
│           └── taskq_sup.erl
└── config/
    ├── sys.config            # 애플리케이션 환경 변수 오버라이드
    └── vm.args               # BEAM VM 플래그 (노드명, 쿠키, 스케줄러 등)
```

> [!NOTE]
> 단일 라이브러리나 소규모 앱은 `rebar3 new app mylib`으로 만들고, 운영 환경에 배포할 독립 실행형 서비스는 처음부터 `rebar3 new release <name>` (umbrella 구조)으로 시작하면 나중에 여러 앱을 추가하기 쉽다.

### 주요 `rebar3` 명령어 한눈에 보기

| 명령어 | 역할 |
| --- | --- |
| `rebar3 compile` | 의존성을 내려받고 모든 소스를 컴파일 |
| `rebar3 shell` | 프로젝트와 설정(`sys.config`, `vm.args`)이 로드된 `erl` 셸 실행 |
| `rebar3 deps` | 현재 의존성 목록 확인 |
| `rebar3 tree` | 의존성 트리 시각화 |
| `rebar3 eunit` / `rebar3 ct` | EUnit / Common Test 실행 (16장에서 상세히 다룸) |
| `rebar3 release` | 개발용 릴리즈 빌드 |
| `rebar3 as prod release` | `prod` 프로파일로 배포용 릴리즈 빌드 |
| `rebar3 as prod tar` | 릴리즈를 `.tar.gz` 아카이브로 패키징 |

---

## 13.4 `rebar.config`, `sys.config`, `vm.args` 실전 설정

### `rebar.config`

`rebar.config`는 Erlang 텀으로 작성하며, 컴파일 옵션·외부 패키지·`relx` 릴리즈 정의·프로파일을 한 곳에서 관리한다.

```erlang
{erl_opts, [
    debug_info,
    warnings_as_errors,
    warn_unused_vars,
    warn_shadow_vars
]}.

{deps, [
    %% Hex.pm 패키지 예시
    %% {jsx, "3.1.0"}
]}.

{relx, [
    {release, {taskq, "0.1.0"}, [
        taskq,
        sasl
    ]},
    {mode, dev},
    {sys_config, "./config/sys.config"},
    {vm_args, "./config/vm.args"},
    {extended_start_script, true}
]}.

{profiles, [
    {prod, [
        {relx, [
            {mode, prod},
            {include_erts, true},
            {debug_info, strip}
        ]}
    ]}
]}.
```

- `{mode, dev}`는 빠른 로컬 개발을 위해 소스 대신 심볼릭 링크를 사용하고, `{mode, prod}`는 독립 실행 가능한 실제 파일을 복사하고 `erts`를 포함(`include_erts => true`)해 대상 서버에 Erlang이 설치되어 있지 않아도 실행되도록 만든다.
- `{extended_start_script, true}`를 켜면 `console`, `daemon`, `stop`, `ping`, `remote_console`, `eval` 같은 운영 친화적 명령어가 포함된 시작 스크립트가 생성된다.

### `config/sys.config`

앱별 환경 변수와 `kernel` 로거 설정 등을 선언한다. `.app.src`의 기본값을 덮어쓴다.

```erlang
[
    {taskq, [
        {max_workers, 16},
        {queue_timeout_ms, 3000}
    ]},
    {kernel, [
        {logger_level, info}
    ]}
].
```

### `config/vm.args`

BEAM 가상 머신 구동 옵션을 지정한다. 노드 이름과 분산 쿠키는 이후 15장에서 본격적으로 사용한다.

```text
-sname taskq
-setcookie taskq_secret_cookie
+K true
+A 30
```

- `-sname taskq`: 짧은 노드 이름 설정
- `-setcookie ...`: 분산 노드 간 인증 쿠키
- `+K true`: 커널 폴(epoll/kqueue 등) 활성화
- `+A 30`: 비동기 I/O 스레드 풀 크기 지정

---

## 13.5 릴리즈 빌드와 운영 명령어

실제로 프로덕션 릴리즈를 빌드하고 실행해 보자.

```bash
rebar3 as prod release
```

빌드가 끝나면 `_build/prod/rel/taskq/` 아래에 완전한 독립 배포 디렉터리가 생성된다.

```text
_build/prod/rel/taskq/
├── bin/
│   └── taskq                 # 통합 제어 스크립트
├── erts-15.x.x/              # 내장 Erlang 런타임
├── lib/
│   ├── kernel-.../
│   ├── stdlib-.../
│   ├── sasl-.../
│   └── taskq-0.1.0/
└── releases/
    ├── 0.1.0/
    │   ├── sys.config
    │   ├── vm.args
    │   └── taskq.boot
    └── start_erl.data
```

제어 스크립트 사용 예:

```bash
# 포그라운드 대화형 콘솔로 실행 (Ctrl+G 또는 Ctrl+C 두 번으로 종료)
_build/prod/rel/taskq/bin/taskq console

# 백그라운드 데몬으로 실행
_build/prod/rel/taskq/bin/taskq daemon

# 생존 확인 (정상 응답 시 pong)
_build/prod/rel/taskq/bin/taskq ping

# 실행 중인 데몬에 원격 셸 접속
_build/prod/rel/taskq/bin/taskq remote_console

# 실행 중인 노드에서 임의 Erlang 표현식 평가
_build/prod/rel/taskq/bin/taskq eval "application:which_applications()."

# 정상 종료
_build/prod/rel/taskq/bin/taskq stop
```

> [!TIP]
> 배포 아카이브(`rebar3 as prod tar`)로 만든 `.tar.gz` 파일은 **같은 OS·아키텍처**의 서버에서 압축만 풀면 바로 실행할 수 있다. 반대로 개발 노트북(Windows/macOS)에서 빌드한 ERTS를 Linux 컨테이너에 복사하면 실행되지 않으므로, CI나 Docker 멀티스테이지 빌드로 대상 환경에서 릴리즈를 생성하자.

---

## 13.6 자주 하는 실수와 모범 사례

1. **`.app.src`의 `applications` 누락**: 코드에서 `crypto`나 `ssl`, 외부 라이브러리를 호출하면서도 `applications`에 등록하지 않으면, `rebar3 shell`에서는 우연히 동작하다가 프로덕션 릴리즈 부팅 시 `undef` 에러가 발생한다.
2. **`sys.config`에 비밀키 하드코딩**: 프로덕션 DB 비밀번호나 API 키는 Git에 커밋하지 말고, `sys.config.src`(환경 변수 치환 지원)를 활용하거나 런타임에 `os:getenv/1`로 주입하자.
3. **`dev` 릴리즈를 그대로 서버에 복사**: `mode => dev`는 로컬 경로에 대한 심볼릭 링크를 포함하므로 다른 머신으로 옮기면 실행되지 않는다. 항상 `rebar3 as prod release` 또는 `tar`를 사용하자.
4. **불필요한 `eval` 남용**: `remote_console`이나 `eval`은 강력한 운영 도구지만, 프로덕션 노드에 무거운 쿼리나 무한 루프를 실행하면 서비스에 영향을 줄 수 있다.

---

## 요약

- OTP Application은 `application` 비헤이비어(`start/2`, `prep_stop/1`, `stop/1`)와 `.app.src` 메타데이터로 정의되는 독립적인 실행/의존 단위다.
- 환경 변수는 `.app.src`의 `env`에 기본값을 두고, 배포 시 `sys.config`로 덮어쓰며, 코드에서는 `application:get_env/3`로 읽는다.
- `rebar3`는 프로젝트 생성(`new release`), 의존성 관리, 컴파일, 셸(`shell`), 테스트, 프로덕션 릴리즈(`as prod release` / `tar`)를 통합 제공한다.
- `relx`의 `prod` 프로파일과 `include_erts => true`를 사용하면 ERTS까지 포함된 독립 배포 패키지를 만들 수 있다.
- `extended_start_script`를 활성화해 `console`, `daemon`, `ping`, `remote_console`, `stop`으로 안정적인 운영이 가능하다.

## 연습문제

1. `rebar3 new release hello_otp`로 프로젝트를 생성하고, `hello_otp_sup` 아래에 12장의 `job_worker_sup`을 추가해 `rebar3 shell`에서 시작되는지 확인하라.
2. `hello_otp.app.src`의 `env`에 `{greeting, <<"Hello">>}`를 추가하고, `config/sys.config`에서 `{greeting, <<"안녕하세요">>}`로 덮어쓴 뒤 `application:get_env(hello_otp, greeting)` 결과를 확인하라.
3. `rebar3 as prod release`로 릴리즈를 생성한 다음 `daemon`으로 띄우고 `ping`, `eval`, `stop` 명령어를 차례로 실행해 보라.
4. `hello_otp_app`에 `prep_stop/1`을 구현하고, `stop` 명령 시 `prep_stop/1`과 `stop/1`의 출력 순서가 어떻게 되는지 확인하라.

---

[◀ 이전: 12장. Supervisor와 감독트리설계](ch12-Supervisor와감독트리설계.md) | [📖 목차](00-목차.md) | [다음: 14장. ETS, DETS와 Mnesia 저장소 ▶](ch14-ETS_DETS와Mnesia저장소.md)
