# 16장. 복제, Sentinel, Cluster

[◀ 이전: 15장. 메모리 관리와 Eviction](ch15-메모리관리와Eviction.md) | [📖 목차](00-목차.md) | [다음: 17장. 보안, 모니터링, 운영 ▶](ch17-보안_모니터링_운영.md)

---

단일 Redis 노드는 수만~수십만 TPS를 처리할 만큼 빠르지만, 프로세스가 다운되거나 서버 장애가 발생하면 서비스 전체가 멈추는 **단일 장애점(SPOF, Single Point of Failure)**이 됩니다. 또한 단일 머신의 메모리 한계를 넘어서는 대규모 데이터셋을 저장하거나 쓰기 부하를 분산하려면 수평 확장(Scale-out) 전략이 필요합니다.

이 장에서는 Redis의 고가용성(HA)과 확장성을 책임지는 세 가지 핵심 아키텍처인 **Master-Replica 복제**, **Redis Sentinel**, **Redis Cluster**의 내부 동작 원리와 실무 구성 방법을 단계별로 살펴봅니다.

---

## 16.1 Master-Replica 비동기 복제

Redis 복제(Replication)는 하나의 **Master(Primary)** 노드에 기록된 변경 사항을 하나 이상의 **Replica(Secondary)** 노드로 복사하는 구조입니다. 기본적으로 **비동기(Asynchronous)** 방식으로 동작하며, Master는 쓰기 명령을 자신의 메모리에 반영한 뒤 Replica의 수신 완료를 기다리지 않고 즉시 클라이언트에 응답합니다.

```mermaid
flowchart LR
    C1[쓰기/읽기 클라이언트] --> M["Master (6379)"]
    C2[읽기 클라이언트] --> R1["Replica 1 (6380)"]
    C3[읽기 클라이언트] --> R2["Replica 2 (6381)"]
    M -- "비동기 복제 스트림" --> R1
    M -- "비동기 복제 스트림" --> R2
    R1 -- "REPLCONF ACK (offset)" --> M
    R2 -- "REPLCONF ACK (offset)" --> M
```

### 복제의 주요 목적

- **읽기 확장(Read Scaling)**: 쓰기는 Master에 집중하고, 조회(`GET`, `HGETALL`, `ZRANGE` 등) 트래픽을 여러 Replica로 분산합니다.
- **고가용성 기반**: Master 장애 시 최신 데이터를 가진 Replica를 새 Master로 승격(Failover)할 수 있습니다.
- **백업 오프로딩**: RDB 스냅샷(`BGSAVE`)이나 AOF 재작성을 Replica에서 수행해 Master의 `fork()` 및 디스크 I/O 부담을 줄입니다.

### 전체 동기화(Full Resync)와 부분 동기화(Partial Resync)

Redis는 `PSYNC <replicationid> <offset>` 명령으로 복제를 협상합니다.

1. **초기 연결 또는 부분 복구 불가 → Full Resynchronization**
   - Replica가 처음 연결되거나, Replication ID가 다르거나, 요청한 `offset`이 Master의 복제 백로그(`repl-backlog-size`)에서 이미 밀려난 경우 발생합니다.
   - Master는 백그라운드에서 `BGSAVE`로 RDB 스냅샷을 생성(또는 디스크리스 복제 `repl-diskless-sync yes` 시 소켓으로 직접 전송)합니다.
   - RDB 생성 및 전송 중 들어오는 새 쓰기 명령은 Master의 **Client Output Buffer(Replica용)**에 쌓아두었다가 전송 완료 후 순차 반영합니다.
2. **일시적 네트워크 단절 복구 → Partial Resynchronization**
   - Replica가 재연결될 때 보내는 `replicationid`가 Master와 일치하고, `offset`이 Master의 원형 버퍼인 **Replication Backlog Buffer** 안에 남아 있다면 전체 RDB를 다시 보내지 않고 누락된 명령만 전송합니다.
   - 이 덕분에 짧은 네트워크 순단으로 인한 CPU·네트워크 스파이크를 크게 줄일 수 있습니다.

> [!TIP]
> 트래픽이 많은 환경에서는 기본 `repl-backlog-size`(1MB)가 순식간에 덮어써져 잦은 Full Resync를 유발할 수 있습니다. 초당 쓰기량과 예상 단절 시간을 고려해 `repl-backlog-size 64mb`~`256mb` 수준으로 넉넉히 설정하세요.

### 복제 구성 실습 (Docker Compose / CLI)

로컬에서 Master 1대와 Replica 1대를 빠르게 띄워 복제 동작을 확인해 봅니다.

```bash
# Master 실행 (6379)
docker run -d --name redis-master -p 6379:6379 redis:7.2 \
  redis-server --appendonly yes --repl-backlog-size 64mb

# Replica 실행 (6380) - Master의 6379를 복제
docker run -d --name redis-replica -p 6380:6379 --link redis-master:master redis:7.2 \
  redis-server --replicaof master 6379 --replica-read-only yes
```

동작 중인 기존 Redis 노드에 런타임으로 복제를 설정하거나 해제할 수도 있습니다.

```bash
# Replica 설정 및 해제
redis-cli -p 6380 REPLICAOF 127.0.0.1 6379
redis-cli -p 6380 REPLICAOF NO ONE

# 복제 상태 확인
redis-cli -p 6379 INFO replication
```

출력 예시:

```text
# Replication
role:master
connected_slaves:1
slave0:ip=172.17.0.3,port=6379,state=online,offset=1542,lag=0
master_failover_state:no-failover
master_replid:8f2e9c1b4a7d6e5f0a1b2c3d4e5f6a7b8c9d0e1f
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:1542
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:67108864
repl_backlog_first_byte_offset:1
repl_backlog_histlen:1542
```

데이터 동기화 확인:

```bash
redis-cli -p 6379 SET user:100 "kim"
redis-cli -p 6380 GET user:100
# "kim"

redis-cli -p 6380 SET user:101 "lee"
# (error) READONLY You can't write against a read only replica.
```

### 비동기 복제의 한계와 `WAIT` 명령

비동기 복제는 성능이 뛰어나지만, **Master가 쓰기를 응답한 직후 Replica에 전송하기 전에 다운되면 해당 데이터가 유실**될 수 있습니다.

데이터 유실 위험을 줄이려면 쓰기 직후 `WAIT` 명령으로 최소 N개의 Replica가 복제 오프셋을 ACK할 때까지 대기할 수 있습니다.

```bash
# 최소 1개의 Replica가 복제를 완료할 때까지 최대 500ms 대기
redis-cli -p 6379 SET order:999 "paid"
redis-cli -p 6379 WAIT 1 500
# (integer) 1
```

> [!WARNING]
> `WAIT`은 복제 전파를 기다릴 뿐, Redis를 완전한 강일관성(CP) 시스템으로 바꾸지는 않습니다. 네트워크 파티션 상황에서 `min-replicas-to-write 1`과 `min-replicas-max-lag 10` 옵션을 함께 설정하면 고립된(Isolated) 구 Master가 쓰기를 계속 수락하는 **Split-Brain** 피해를 줄일 수 있습니다.

---

## 16.2 Redis Sentinel: 고가용성(HA)과 자동 장애 조치

Master-Replica 복제만으로는 Master 장애 시 운영자가 직접 Replica를 승격하고 애플리케이션 접속 주소를 바꿔야 합니다. **Redis Sentinel**은 Master와 Replica를 지속 감시하다가 장애가 감지되면 **자동으로 Failover를 수행하고 클라이언트에 새 Master 주소를 알려주는** 분산 감시 프로세스입니다.

```mermaid
flowchart TB
    subgraph Sentinels["Sentinel 쿼럼 (최소 3대, quorum=2)"]
        S1["Sentinel 1 (26379)"]
        S2["Sentinel 2 (26379)"]
        S3["Sentinel 3 (26379)"]
    end

    subgraph DataNodes["Redis 데이터 노드"]
        M["Master (6379)"]
        R1["Replica 1 (6380)"]
        R2["Replica 2 (6381)"]
    end

    S1 & S2 & S3 -. "PING / INFO / Pub/Sub" .-> M
    S1 & S2 & S3 -. "PING / INFO" .-> R1 & R2
    M -- "복제" --> R1 & R2
```

### Sentinel의 4가지 핵심 역할

1. **모니터링(Monitoring)**: 주기적으로 `PING`과 `INFO`를 보내 Master/Replica의 정상 여부를 확인합니다.
2. **알림(Notification)**: 장애나 승격 이벤트 발생 시 Pub/Sub 채널 및 스크립트로 외부에 알립니다.
3. **자동 장애 조치(Automatic Failover)**: Master 장애 시 Replica 중 하나를 새 Master로 선출·승격하고 나머지 Replica가 새 Master를 복제하도록 재구성합니다.
4. **설정 제공자(Configuration Provider)**: Sentinel 지원 클라이언트가 현재 활성 Master의 IP/포트를 질의하는 진입점 역할을 합니다.

### SDOWN vs ODOWN 그리고 쿼럼(Quorum)

Sentinel은 단일 노드의 일시적 네트워크 지연으로 인한 오탐(False Positive)을 막기 위해 두 단계로 장애를 판정합니다.

- **SDOWN(Subjectively Down, 주관적 다운)**: 개별 Sentinel 인스턴스가 `down-after-milliseconds` 동안 Master로부터 유효한 `PING` 응답을 받지 못했을 때 스스로 내리는 판정입니다.
- **ODOWN(Objectively Down, 객관적 다운)**: `quorum` 수 이상의 Sentinel이 해당 Master를 SDOWN으로 동의했을 때 확정되는 장애 상태입니다. ODOWN은 **Master에만 적용**됩니다.

실무에서는 반드시 **홀수(최소 3대 이상)**의 Sentinel을 서로 다른 물리 서버/가용영역(AZ)에 배치하고, `quorum`은 과반수(3대 중 2)로 설정합니다.

### Failover 진행 과정

1. Master가 ODOWN 상태가 되면 Sentinel들끼리 Raft와 유사한 투표를 통해 **리더 Sentinel**을 선출합니다. (과반수 동의 필요)
2. 리더 Sentinel은 다음 우선순위로 최적의 Replica를 선택합니다.
   - `replica-priority` 값이 낮을수록 우선 (0이면 승격 대상에서 제외)
   - `master_repl_offset`이 가장 큰(데이터가 가장 최신인) Replica
   - 위 조건이 같으면 `runid`가 사전순으로 작은 Replica
3. 선택된 Replica에 `REPLICAOF NO ONE`을 전송해 새 Master로 승격합니다.
4. 나머지 Replica들에 `REPLICAOF <new-master> <port>`를 전송해 복제 대상을 전환합니다.
5. 기존 Master가 복구되면 자동으로 새 Master의 Replica로 편입시킵니다.

### Sentinel 설정 파일 예시 (`sentinel.conf`)

```conf
port 26379
dir /tmp

# mymaster라는 논리 이름으로 10.0.1.10:6379 감시, quorum=2
sentinel monitor mymaster 10.0.1.10 6379 2

# 5초 동안 응답 없으면 SDOWN 판정
sentinel down-after-milliseconds mymaster 5000

# Failover 중 동시에 새 Master를 복제할 Replica 수
sentinel parallel-syncs mymaster 1

# Failover 전체 제한 시간 (3분)
sentinel failover-timeout mymaster 180000

# Redis 노드에 비밀번호가 설정된 경우
sentinel auth-pass mymaster StrongRedisPass!

# 도커/NAT 환경 등에서 호스트명 기반 주소 해석이 필요할 때
sentinel resolve-hostnames yes
sentinel announce-hostnames yes
```

### Sentinel 상태 확인 및 수동 Failover

```bash
# 모니터링 중인 Master 정보 확인
redis-cli -p 26379 SENTINEL master mymaster

# 현재 Master 주소만 간단히 조회
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
# 1) "10.0.1.10"
# 2) "6379"

# 점검 등을 위한 계획된 수동 Failover
redis-cli -p 26379 SENTINEL failover mymaster
```

Python `redis-py`에서 Sentinel을 통해 자동 페일오버 클라이언트를 생성하는 예시입니다.

```python
from redis.sentinel import Sentinel

sentinel = Sentinel(
    [("10.0.1.11", 26379), ("10.0.1.12", 26379), ("10.0.1.13", 26379)],
    socket_timeout=0.5,
)

# 쓰기용 Master 연결 (장애 시 자동으로 새 Master 탐색)
master = sentinel.master_for("mymaster", socket_timeout=0.5, decode_responses=True)
# 읽기용 Replica 연결
replica = sentinel.slave_for("mymaster", socket_timeout=0.5, decode_responses=True)

master.set("session:u1", "active", ex=3600)
print(replica.get("session:u1"))
```

> [!NOTE]
> Sentinel은 **고가용성(HA)**을 제공할 뿐 **데이터 샤딩(수평 확장)**은 제공하지 않습니다. 단일 Master의 메모리 한계를 초과하거나 쓰기 TPS를 여러 서버로 분산해야 한다면 Redis Cluster를 사용해야 합니다.

---

## 16.3 Redis Cluster: 자동 샤딩과 분산 아키텍처

**Redis Cluster**는 별도의 프록시 없이 **데이터를 여러 Master 노드에 자동 분산(Sharding)**하고, 각 Master에 Replica를 붙여 **고가용성(HA)**까지 내장한 분산 모드입니다.

### 16,384개의 해시 슬롯(Hash Slot)

Redis Cluster는 전체 키 공간을 **16,384개(`0` ~ `16383`)의 해시 슬롯**으로 나누고, 각 Master 노드가 일정 범위의 슬롯을 담당합니다.

키가 어느 슬롯에 저장될지는 다음 공식으로 결정됩니다.

```text
HASH_SLOT = CRC16(key) mod 16384
```

```mermaid
flowchart LR
    Key["키: order:1001"] --> CRC["CRC16(key) % 16384"]
    CRC --> Slot["슬롯 번호 (예: 7241)"]
    Slot --> M1["Master A (0 ~ 5460)"]
    Slot --> M2["Master B (5461 ~ 10922)"]
    Slot --> M3["Master C (10923 ~ 16383)"]
    M1 -. 복제 .-> R1["Replica A1"]
    M2 -. 복제 .-> R2["Replica B1"]
    M3 -. 복제 .-> R3["Replica C1"]
```

- 왜 하필 `16384`개일까? Redis Cluster 노드들은 주기적으로 **Gossip 프로토콜(클러스터 버스 포트 = 데이터 포트 + 10000)**로 슬롯 소유권 비트맵을 주고받습니다. 16,384비트는 정확히 **2KB**에 불과해 65,536개(8KB) 대비 하트비트 패킷 오버헤드를 크게 줄이면서도, 실무 최대 권장 규모(약 1,000노드 이하)를 충분히 분할할 수 있기 때문입니다.
- **클라이언트 리다이렉션(`MOVED` / `ASK`)**:
  - 클라이언트가 잘못된 노드에 키를 요청하면 노드는 `MOVED <slot> <ip>:<port>` 에러를 반환합니다. 클러스터 지원 클라이언트는 이를 받아 내부 슬롯-노드 캐시 테이블을 갱신하고 올바른 노드로 재요청합니다.
  - 리샤딩(슬롯 마이그레이션) 중인 키에 접근하면 `ASK <slot> <ip>:<port>`를 반환하며, 클라이언트는 해당 노드에 `ASKING`을 먼저 보낸 뒤 명령을 재시도합니다.

### 해시 태그(Hash Tag): `{user:1}`

Redis Cluster에서는 `MGET`, `RENAME`, `SUNION`, 트랜잭션(`MULTI/EXEC`), Lua 스크립트 등 **여러 키를 동시에 다루는 명령**을 실행할 때 모든 키가 **반드시 같은 해시 슬롯(같은 노드)**에 있어야 합니다. 그렇지 않으면 다음 오류가 발생합니다.

```text
(error) CROSSSLOT Keys in request don't hash to the same slot
```

이 문제를 해결하는 기능이 **해시 태그(Hash Tag)**입니다. 키 이름 안에 `{...}` 중괄호가 있으면 Redis는 **첫 번째 `{`와 그다음 `}` 사이의 문자열만** `CRC16` 계산에 사용합니다.

```bash
# 서로 다른 슬롯에 저장될 수 있음 (CROSSSLOT 위험)
MGET user:1:profile user:1:cart

# {user:1} 부분만 해싱하므로 항상 동일한 슬롯에 배치됨
MGET {user:1}:profile {user:1}:cart
```

```bash
# 실제 슬롯 번호 확인
redis-cli -c -p 7001 CLUSTER KEYSLOT "{user:1}:profile"
# (integer) 10778
redis-cli -c -p 7001 CLUSTER KEYSLOT "{user:1}:cart"
# (integer) 10778
```

> [!WARNING]
> 해시 태그를 너무 넓은 범위(예: `{all}:order:1`, `{KR}:user:123`)로 지정하면 특정 노드 하나에만 데이터가 몰리는 **핫스팟(Hot Spot) / 슬롯 편중** 현상이 발생해 클러스터 분산 효과가 사라집니다. 사용자·주문 단위처럼 충분히 세분화된 식별자만 태그로 사용하세요.

### 로컬 Redis Cluster 구성 실습 (3 Master + 3 Replica)

최소 권장 구성은 **Master 3대 + 각 Replica 1대(총 6노드)**입니다. 각 노드의 `redis.conf` 핵심 설정은 다음과 같습니다.

```conf
port 7001
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
appendonly yes
```

6개의 노드가 기동된 후 `redis-cli --cluster create`로 클러스터를 초기화합니다.

```bash
redis-cli --cluster create \
  127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 \
  127.0.0.1:7004 127.0.0.1:7005 127.0.0.1:7006 \
  --cluster-replicas 1
```

출력 예시 (요약):

```text
>>> Performing hash slots allocation on 6 nodes...
Master[0] -> Slots 0 - 5460
Master[1] -> Slots 5461 - 10922
Master[2] -> Slots 10923 - 16383
Adding replica 127.0.0.1:7005 to 127.0.0.1:7001
Adding replica 127.0.0.1:7006 to 127.0.0.1:7002
Adding replica 127.0.0.1:7004 to 127.0.0.1:7003
[OK] All nodes agree about slots configuration.
[OK] All 16384 slots covered.
```

클러스터 CLI 접속 시에는 `-c` 옵션을 붙여야 `MOVED` 리다이렉션을 자동 추적합니다.

```bash
redis-cli -c -p 7001
127.0.0.1:7001> SET user:42 "park"
-> Redirected to slot [6323] located at 127.0.0.1:7002
OK
127.0.0.1:7002> CLUSTER INFO
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_known_nodes:6
cluster_size:3
```

---

## 16.4 아키텍처 선택 기준 비교

| 구분 | 단일 노드 | Master-Replica | Sentinel | Cluster |
| :--- | :---: | :---: | :---: | :---: |
| **읽기 확장** | 불가 | 가능 | 가능 | 가능 |
| **쓰기 확장 (샤딩)** | 불가 | 불가 | 불가 | **가능** |
| **자동 장애 조치(HA)** | 불가 | 불가 | **가능** | **가능** |
| **다중 키 명령 / Lua** | 제한 없음 | 제한 없음 | 제한 없음 | 같은 슬롯(해시 태그)만 |
| **데이터베이스 번호(`SELECT`)** | 0~15 | 0~15 | 0~15 | **DB 0만 지원** |
| **운영 복잡도** | 매우 낮음 | 낮음 | 중간 | 높음 |
| **적합한 상황** | 개발·테스트 | 비중요 캐시, 백업 분리 | 중소규모 HA 서비스 | 대용량 메모리·고쓰기 트래픽 |

### 실무 모범 사례와 흔한 함정

1. **방화벽에서 클러스터 버스 포트 열기**: Cluster 모드에서는 데이터 포트(`6379`) 외에 `+10000` 포트(`16379`)가 노드 간 통신에 필수입니다. 보안 그룹에서 이를 누락하면 노드들이 서로를 `fail`로 판정합니다.
2. **가용영역(AZ) 분산 배치**: Master와 그 Replica를 같은 물리 호스트나 같은 랙에 두면 전원/네트워크 장애 시 동시에 다운됩니다.
3. **`cluster-require-full-coverage no` 검토**: 기본값 `yes`에서는 슬롯 하나라도 다운되면 클러스터 전체가 쓰기/읽기를 거부합니다. 부분 가용성이 중요하다면 `no`로 설정해 정상 슬롯이라도 계속 서비스할지 비즈니스 요건에 맞게 결정합니다.
4. **복제 지연(Replication Lag) 모니터링**: `INFO replication`의 `lag`와 오프셋 차이를 지속 관찰하세요. 대용량 키 삭제나 `BGSAVE` I/O 병목 시 Replica가 수 초 이상 뒤처질 수 있습니다.

---

## 요약

- Redis 복제는 기본적으로 **비동기**이며, `PSYNC`와 **Replication Backlog**를 통해 전체/부분 동기화를 수행합니다.
- **Sentinel**은 최소 3대의 홀수 쿼럼을 구성해 SDOWN → ODOWN 판정 후 리더를 선출하여 자동 Failover를 수행합니다.
- **Redis Cluster**는 키를 `CRC16(key) mod 16384` 슬롯에 자동 분산하고, 다중 키 연산이 필요하면 `{hash_tag}` 해시 태그로 같은 슬롯에 묶습니다.
- 데이터의 크기와 쓰기 부하가 단일 노드로 감당 가능하면 **Sentinel**, 이를 넘어서면 **Cluster**를 선택하는 것이 실무 정석입니다.

## 연습문제

1. Replication Backlog 크기가 너무 작을 때 발생하는 운영 장애 시나리오를 설명하고, 적절한 크기 산정 기준을 제시해 보세요.
2. 3대의 Sentinel 환경에서 `quorum`을 `1`로 설정할 때와 `2`로 설정할 때 어떤 차이가 있는지 장애 시나리오를 들어 비교하세요.
3. Redis Cluster에서 `MULTI/EXEC`로 장바구니(`cart:u1`)와 포인트(`point:u1`)를 함께 수정하려 할 때 발생하는 에러의 원인과 해결 방법을 키 네이밍 예시와 함께 작성하세요.
4. `WAIT 2 1000`을 사용하더라도 Redis에서 데이터 유실 가능성이 0%가 아닌 이유를 설명하세요.

---

[◀ 이전: 15장. 메모리 관리와 Eviction](ch15-메모리관리와Eviction.md) | [📖 목차](00-목차.md) | [다음: 17장. 보안, 모니터링, 운영 ▶](ch17-보안_모니터링_운영.md)
