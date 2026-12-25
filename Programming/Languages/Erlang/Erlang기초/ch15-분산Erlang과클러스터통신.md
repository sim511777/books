# 15장. 분산 Erlang과 클러스터 통신

[◀ 이전: 14장. ETS, DETS와 Mnesia 저장소](ch14-ETS_DETS와Mnesia저장소.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트 — EUnit, Common Test, Dialyzer ▶](ch16-테스트_EUnit과CommonTest_Dialyzer.md)

---

Erlang의 가장 유명한 강점 중 하나는 **위치 투명성(Location Transparency)**이다. 같은 노드 안의 프로세스에 메시지를 보내는 코드(`Pid ! Msg`)와, 다른 서버에서 실행 중인 노드의 프로세스에 메시지를 보내는 코드가 사실상 동일하다. 이번 장에서는 분산 노드를 띄우고 연결하는 기초부터 보안 쿠키, 원격 호출(`erpc`), 현대적인 프로세스 그룹(`pg`), 그리고 네트워크 분단(split-brain) 대응까지 다룬다.

---

## 15.1 노드 이름, EPMD, 쿠키(Cookie)

분산 Erlang 노드를 시작하려면 반드시 **노드 이름**과 **인증 쿠키**를 이해해야 한다.

### 1) 긴 이름(`-name`) vs 짧은 이름(`-sname`)

- **`-sname node1`**: 같은 호스트나 로컬 DNS 환경에서 짧은 이름을 쓴다(예: `node1@myhost`).
- **`-name node1@10.0.1.11`**: IP 주소 또는 FQDN을 포함한 긴 이름을 쓴다. 서로 다른 네트워크 대역이나 컨테이너/쿠버네티스 환경에서는 `-name`이 표준이다.

> [!WARNING]
> `-sname`으로 시작한 노드와 `-name`으로 시작한 노드는 **서로 연결할 수 없다**. 클러스터의 모든 노드는 같은 이름 형식을 사용해야 한다.

### 2) EPMD (Erlang Port Mapper Daemon)

각 머신에는 보통 **4369번 포트**로 `epmd` 데몬이 떠 있다. 노드가 시작되면 자신의 노드 이름과 임의로 할당받은 분산 TCP 포트를 `epmd`에 등록한다. 다른 노드는 먼저 대상 서버의 `epmd`(4369)에 질의해 실제 통신 포트를 알아낸 뒤 직접 TCP 연결을 맺는다.

방화벽 환경에서는 임의 포트 대신 `kernel` 앱 설정으로 분산 포트 범위를 고정한다.

```erlang
%% sys.config
[
    {kernel, [
        {inet_dist_listen_min, 9100},
        {inet_dist_listen_max, 9110}
    ]}
].
```

### 3) 보안 쿠키 (Magic Cookie)

분산 Erlang 노드 간 연결은 동일한 **쿠키(atom)**를 공유해야만 성립된다.

- 실행 옵션으로 지정: `erl -sname node1 -setcookie my_cluster_cookie`
- 기본 저장 위치: `~/.erlang.cookie` (파일 권한을 반드시 소유자 전용 `0400` 또는 `0600`으로 제한)
- 런타임 확인: `erlang:get_cookie().`

> [!CAUTION]
> Erlang 분산 프로토콜(기본 TCP)은 **암호화되지 않는다**. 신뢰할 수 없는 네트워크에서 쿠키만 믿고 분산 포트를 노출하면 임의 코드 실행(RCE) 위험이 있다. 운영 환경에서는 반드시 **사설 VPC/VPN 내부에서만 통신**하고, 가능하면 `-proto_dist inet_tls`로 TLS 분산 통신을 적용하자.

---

## 15.2 로컬에서 2노드 클러스터 띄우고 연결하기

터미널 두 개를 열어 직접 연결해 보자.

### 터미널 1 (`node1`)

```bash
erl -sname node1 -setcookie secret_cookie
```

```erlang
(node1@myhost)1> node().
node1@myhost
(node1@myhost)2> nodes().
[]
```

### 터미널 2 (`node2`)

```bash
erl -sname node2 -setcookie secret_cookie
```

```erlang
(node2@myhost)1> net_adm:ping('node1@myhost').
pong
(node2@myhost)2> nodes().
[node1@myhost]
```

터미널 1에서도 `nodes().`를 쳐 보면 자동으로 양방향 풀 메시(full mesh) 연결이 맺어진 것을 볼 수 있다.

```erlang
(node1@myhost)3> nodes().
[node2@myhost]
```

만약 `pang`이 반환된다면 보통 아래 세 가지 중 하나다.

1. 노드 이름 오타 또는 호스트명 해석 실패(`-sname` vs `-name` 불일치 포함)
2. 두 노드의 쿠키 불일치
3. 방화벽이 `epmd`(4369) 또는 분산 포트 범위를 차단

---

## 15.3 원격 메시지 패싱과 `erpc`

### 1) 등록된 이름 기반 원격 메시지 전송

`node1`에서 간단한 에코 워커를 등록한다.

```erlang
(node1@myhost)4> register(echo, spawn(fun Loop() ->
    receive
        {From, Msg} ->
            io:format("수신(~p): ~p~n", [node(From), Msg]),
            From ! {echo_reply, node(), Msg},
            Loop()
    end
end)).
true
```

`node2`에서 `{RegisteredName, Node} ! Message` 문법으로 메시지를 보낸다.

```erlang
(node2@myhost)3> {echo, 'node1@myhost'} ! {self(), <<"hello cluster">>}.
{<0.91.0>,<<"hello cluster">>}
(node2@myhost)4> flush().
Shell got {echo_reply,node1@myhost,<<"hello cluster">>}
ok
```

### 2) 원격 함수 호출: `rpc` 대신 `erpc` (OTP 23+)

원격 노드에서 함수를 실행하고 반환값을 받을 때는 기존 `rpc:call/4`보다 예외 처리와 타임아웃이 훨씬 깔끔한 **`erpc:call/5`**를 권장한다.

```erlang
(node2@myhost)5> erpc:call('node1@myhost', erlang, system_info, [otp_release], 3000).
"27"
(node2@myhost)6> erpc:multicall(nodes() ++ [node()], os, timestamp, [], 3000).
[{ok,{1798,231641,123456}},{ok,{1798,231641,123500}}]
```

| 구분 | `rpc:call/4` | `erpc:call/5` |
| --- | --- | --- |
| 예외 처리 | `{badrpc, Reason}` 반환 (정상 반환값과 혼동 가능) | 실제로 `error`/`exit`/`throw` 예외를 발생시킴 |
| 성능 | 별도 서버 프로세스 경유 병목 가능 | 경량 프로토콜로 더 빠르고 확장성이 높음 |
| 멀티콜 | `rpc:multicall` | `erpc:multicall` (결과별 `{ok, Val}` / `{Class, Reason, Stack}`) |

---

## 15.4 프로세스 그룹(`pg`)으로 분산 Pub/Sub 만들기

OTP 23부터는 더 이상 권장되지 않는 `pg2` 대신 **`pg` (Process Groups)** 모듈이 표준이다. `pg`는 별도 중앙 락 없이 **최종 일관성(eventual consistency)**으로 동작하므로 클러스터 규모가 커져도 안정적이며, 특정 프로세스가 죽거나 노드가 끊기면 자동으로 그룹 멤버에서 제거한다.

```mermaid
flowchart LR
    subgraph N1["node1"]
        P1["worker A"]
        P2["worker B"]
        PG1["pg scope (chat_pg)"]
    end
    subgraph N2["node2"]
        P3["worker C"]
        PG2["pg scope (chat_pg)"]
    end
    P1 --- PG1
    P2 --- PG1
    P3 --- PG2
    PG1 <-->|"멤버십 동기화"| PG2
```

### 실전 예제: 분산 이벤트 브로드캐스트 모듈

```erlang
-module(cluster_bus).
-export([start_link/0, subscribe/1, unsubscribe/1, publish/2, subscribers/1]).

-define(SCOPE, chat_pg).

start_link() ->
    %% 감독 트리 안에 worker로 넣을 수 있다
    pg:start_link(?SCOPE).

subscribe(Topic) ->
    pg:join(?SCOPE, Topic, self()).

unsubscribe(Topic) ->
    pg:leave(?SCOPE, Topic, self()).

publish(Topic, Event) ->
    Members = pg:get_members(?SCOPE, Topic),
    lists:foreach(
        fun(Pid) -> Pid ! {cluster_event, Topic, Event} end,
        Members
    ),
    length(Members).

subscribers(Topic) ->
    pg:get_members(?SCOPE, Topic).
```

두 노드에서 `cluster_bus`를 실행하면 `node1`에서 `subscribe(orders)`한 프로세스와 `node2`에서 `subscribe(orders)`한 프로세스 모두 `publish(orders, #{id => 1})` 메시지를 동시에 수신한다. 현재 노드에 속한 멤버만 조회하고 싶다면 `pg:get_local_members(?SCOPE, Topic)`을 사용하면 된다.

### `pg` vs `global` 언제 무엇을 쓸까?

| 모듈 | 목적 | 일관성/특성 |
| --- | --- | --- |
| `pg` | 동일 토픽/역할의 **여러 프로세스 그룹** 관리 | 최종 일관성, 중앙 병목 없음, 권장 표준 |
| `global` | 클러스터 전체에서 **유일한 이름** 등록 및 분산 락 | 강한 일관성 목표, 네트워크 분단 시 충돌 해결 필요 |

---

## 15.5 노드 모니터링과 네트워크 분단(Split-Brain)

분산 시스템에서는 언제든 특정 노드가 네트워크 장애로 연결이 끊길 수 있다. `net_kernel:monitor_nodes/1`을 사용하면 노드 연결/해제 이벤트를 실시간으로 받을 수 있다.

```erlang
-module(node_watcher).
-behaviour(gen_server).

-export([start_link/0]).
-export([init/1, handle_call/3, handle_cast/2, handle_info/2]).

start_link() ->
    gen_server:start_link({local, ?MODULE}, ?MODULE, [], []).

init([]) ->
    ok = net_kernel:monitor_nodes(true),
    {ok, #{nodes => nodes()}}.

handle_call(_Req, _From, State) ->
    {reply, ok, State}.

handle_cast(_Msg, State) ->
    {noreply, State}.

handle_info({nodeup, Node}, #{nodes := Nodes} = State) ->
    logger:info("노드 연결됨: ~p", [Node]),
    {noreply, State#{nodes := lists:usort([Node | Nodes])}};
handle_info({nodedown, Node}, #{nodes := Nodes} = State) ->
    logger:warning("노드 연결 끊김: ~p", [Node]),
    {noreply, State#{nodes := lists:delete(Node, Nodes)}};
handle_info(_Info, State) ->
    {noreply, State}.
```

### 하트비트(`net_ticktime`)와 풀 메시 한계

- Erlang 노드는 주기적으로 tick 메시지를 주고받아 상대 생존 여부를 확인한다. 기본 `net_ticktime`은 **60초**다(`net_kernel:get_net_ticktime()`). 즉, 장애 발생 후 기본 설정으로 `nodedown`을 감지하기까지 최대 약 45~75초가 걸릴 수 있다.
- 분산 Erlang은 기본적으로 **풀 메시(모든 노드가 모든 노드와 직접 연결)** 구조다. 보통 수십 노드 규모까지는 매끄럽게 동작하지만, 수백~수천 노드로 커지면 tick 트래픽과 연결 수가 O(N²)로 증가하므로 샤딩된 클러스터나 외부 브로커(NATS, Kafka 등)를 함께 고려한다.

### 네트워크 분단(Split-Brain) 대응 원칙

A·B·C 3노드 클러스터에서 네트워크가 `{A, B}`와 `{C}`로 쪼개졌을 때 양쪽 모두 "상대가 죽었다"고 판단하면 데이터가 갈라질 수 있다.

1. **과반수(Quorum) 유지**: 쓰기 연산이나 리더 선출은 전체의 절반 초과가 연결된 파티션에서만 허용한다.
2. **외부 조율자/DB 활용**: 엄격한 단일 리더나 강력한 영속 상태가 필요하면 PostgreSQL Advisory Lock, etcd, Raft 구현체(`ra` 등)를 사용한다.
3. **자동 클러스터링 도구**: Kubernetes나 AWS 환경에서는 `epmd` 수동 연결 대신 `libcluster`(Elixir 생태계) 또는 Erlang의 `partisan`/`syn` 같은 도구를 검토할 수 있다.

---

## 15.6 자주 하는 실수와 모범 사례

1. **프로덕션에서 `-sname`과 `-name` 혼용**: 배포 스크립트나 컨테이너 환경 변수로 노드 이름 형식을 항상 통일한다.
2. **분산 Erlang을 인터넷에 직접 노출**: 4369번과 분산 포트는 반드시 내부망으로 제한하고, 보안이 엄격한 환경에서는 TLS 분산(`inet_tls`)을 구성한다.
3. **원격 호출에 무한 타임아웃(`infinity`) 사용**: 상대 노드가 멈추면 호출자 프로세스도 영구히 멈춘다. `erpc:call/5`에 항상 현실적인 타임아웃(예: 1000~5000ms)을 지정하자.
4. **모든 메시지를 중앙 단일 `global` 프로세스로 집중**: 클러스터 전체가 단일 프로세스의 처리량에 묶인다. 가능하면 `pg`로 지역 분산하거나 데이터 키 기반 샤딩을 적용하자.

---

## 요약

- 분산 Erlang 노드는 `-sname` 또는 `-name`으로 이름을 지정하고, 동일한 쿠키를 공유하며 `epmd`(기본 4369)를 통해 연결된다.
- `{RegName, Node} ! Msg`로 위치 투명한 원격 메시지를 보내고, 원격 함수 호출에는 `rpc` 대신 예외/성능이 개선된 `erpc`를 사용한다.
- `pg`(OTP 23+)는 최종 일관성 기반의 현대적 분산 프로세스 그룹으로 Pub/Sub과 워커 탐색에 적합하다.
- `net_kernel:monitor_nodes/1`으로 `nodeup`/`nodedown` 이벤트를 감지하고, `net_ticktime`으로 장애 감지 민감도를 조절한다.
- 네트워크 분단(split-brain)과 O(N²) 풀 메시 특성을 고려해 클러스터 규모와 일관성 전략을 설계한다.

## 연습문제

1. 같은 머신에 `n1`, `n2` 두 노드를 같은 쿠키로 띄운 뒤, `net_adm:ping/1`으로 연결하고 `erpc:call/5`로 상대 노드의 `erlang:statistics(process_count)`를 조회하라.
2. `n1`, `n2`에 `cluster_bus`를 띄우고 양쪽 셸에서 같은 토픽을 구독한 뒤 한쪽에서 `publish/2`를 호출해 양쪽 모두 메시지를 받는지 확인하라.
3. `node_watcher`를 `n1`에서 실행해 둔 상태로 `n2`를 종료(`q().`)하고 재기동하면서 `nodedown`/`nodeup` 로그가 출력되는지 관찰하라.
4. 의도적으로 다른 쿠키를 가진 `n3` 노드를 띄워 `n1`에 `ping`을 보내고, 어떤 결과와 경고 로그가 나오는지 확인하라.

---

[◀ 이전: 14장. ETS, DETS와 Mnesia 저장소](ch14-ETS_DETS와Mnesia저장소.md) | [📖 목차](00-목차.md) | [다음: 16장. 테스트 — EUnit, Common Test, Dialyzer ▶](ch16-테스트_EUnit과CommonTest_Dialyzer.md)
