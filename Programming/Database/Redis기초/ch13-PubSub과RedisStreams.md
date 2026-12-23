# 13장. Pub/Sub과 Redis Streams

[◀ 이전: 12장. 트랜잭션과 Lua 스크립트](ch12-트랜잭션과Lua스크립트.md) | [📖 목차](00-목차.md) | [다음: 14장. 영속성: RDB와 AOF ▶](ch14-영속성_RDB와AOF.md)

---

## 13.1 실시간 메시징의 두 가지 얼굴

Redis는 데이터베이스이자 캐시일 뿐만 아니라, 가볍고 빠른 메시징 브로커로도 널리 사용됩니다. Redis에서 발행/구독(Pub/Sub) 기반의 실시간 통신을 구현하는 방법은 크게 두 가지입니다.

1. **Pub/Sub**: 초저지연의 **Fire-and-Forget(쏘고 잊기)** 브로드캐스트. 메시지를 저장하지 않습니다.
2. **Redis Streams (Redis 5.0+)**: **Append-only 로그** 기반의 영속적 스트림. 소비자 그룹(Consumer Group), ACK, 재처리(PEL)를 지원합니다.

두 기능은 겉보기에 비슷해 보이지만 **메시지 유실 허용 여부**에서 완전히 다른 선택입니다.

---

## 13.2 Redis Pub/Sub: Fire-and-Forget

Pub/Sub은 발행자(Publisher)가 특정 채널(Channel)에 메시지를 보내면, **그 순간 해당 채널을 구독하고 있는 모든 구독자(Subscriber)**에게 즉시 메시지를 전달하는 구조입니다.

```mermaid
flowchart LR
    P["Publisher"] -->|"PUBLISH chat:room1 msg"| C["Channel: chat:room1"]
    C --> S1["Subscriber A (수신 O)"]
    C --> S2["Subscriber B (수신 O)"]
    S3["Subscriber C (오프라인 -> 수신 X)"]
```

### 기본 명령어 실습

터미널 두 개를 열어 동작을 확인해 봅니다.

```bash
# [구독자 터미널]
127.0.0.1:6379> SUBSCRIBE chat:room1
Reading messages... (press Ctrl-C to quit)
1) "subscribe"
2) "chat:room1"
3) (integer) 1
```

```bash
# [발행자 터미널]
127.0.0.1:6379> PUBLISH chat:room1 "안녕하세요!"
(integer) 1
```

구독자 터미널에 즉시 메시지가 도착합니다.

```text
1) "message"
2) "chat:room1"
3) "안녕하세요!"
```

### 패턴 구독(`PSUBSCRIBE`)과 샤딩된 Pub/Sub(`SSUBSCRIBE`)

- **`PSUBSCRIBE`**: 글로브 패턴으로 여러 채널을 한 번에 구독합니다.
  ```bash
  127.0.0.1:6379> PSUBSCRIBE orders:*
  ```
- **Sharded Pub/Sub (Redis 7.0+)**: 기존 Pub/Sub은 Redis Cluster에서 **모든 노드로 메시지를 브로드캐스트**하기 때문에 클러스터 규모가 커지면 네트워크 부하가 커집니다. Redis 7.0의 `SPUBLISH`/`SSUBSCRIBE`는 채널을 해시 슬롯에 매핑하여 해당 샤드 안에서만 전파합니다.

### Pub/Sub의 치명적 한계

- **메시지가 저장되지 않는다**: 구독자가 네트워크 순단으로 1초만 끊겨도 그 사이의 메시지는 영구 유실됩니다.
- **ACK와 재처리가 없다**: 구독자가 메시지를 받고 처리 중 죽어도 브로커는 이를 알지 못합니다.
- **소비자 느림(Slow Consumer)**: 구독자가 메시지를 제때 읽지 못하면 Redis 출력 버퍼가 쌓이다가 `client-output-buffer-limit pubsub` 임계치를 넘는 순간 강제 연결 종료됩니다.

따라서 Pub/Sub은 **캐시 무효화 브로드캐스트, 실시간 타이핑 표시, 대시보드 라이브 알림**처럼 유실되어도 괜찮거나 곧 다음 상태로 덮어씌워지는 이벤트에 적합합니다.

---

## 13.3 Redis Streams: 영속적 이벤트 로그

주문 생성, 결제 완료, 이메일 발송처럼 **단 한 건도 유실되면 안 되는 비동기 작업**에는 Redis Streams를 사용합니다. Streams는 Kafka의 토픽/파티션 개념에서 영감을 받아 설계된 메모리 기반 Append-only 로그 자료구조입니다.

### 핵심 개념

- **엔트리(Entry)**: `ID` + `필드-값 쌍`으로 구성된 레코드
- **엔트리 ID**: `<밀리초 타임스탬프>-<시퀀스 번호>` 형식 (예: `1734982758123-0`). `*`를 지정하면 Redis가 자동 생성하며, 시간순으로 단조 증가합니다.
- **Consumer Group**: 여러 워커(컨슈머)가 하나의 스트림을 나눠 소비(Load Balancing)하고, 각자 읽은 위치를 추적하며, 처리 완료를 `XACK`로 확인합니다.
- **PEL(Pending Entries List)**: 컨슈머가 읽어갔지만 아직 `XACK`하지 않은 메시지 목록. 장애 복구와 재처리의 핵심입니다.

### 스트림 쓰기(`XADD`)와 단순 읽기(`XRANGE`, `XREAD`)

```bash
# 스트림에 이벤트 추가 (MAXLEN ~ 1000으로 근사 상한 관리)
127.0.0.1:6379> XADD orders:stream MAXLEN ~ 1000 * order_id ORD-1001 user_id U42 amount 25000
"1734982758123-0"

127.0.0.1:6379> XADD orders:stream MAXLEN ~ 1000 * order_id ORD-1002 user_id U17 amount 49000
"1734982759456-0"

# 길이 확인
127.0.0.1:6379> XLEN orders:stream
(integer) 2

# 범위 조회
127.0.0.1:6379> XRANGE orders:stream - +
1) 1) "1734982758123-0"
   2) 1) "order_id"
      2) "ORD-1001"
      3) "user_id"
      4) "U42"
      5) "amount"
      6) "25000"
2) 1) "1734982759456-0"
   2) 1) "order_id"
      2) "ORD-1002"
      3) "user_id"
      4) "U17"
      5) "amount"
      6) "49000"
```

> [!TIP]
> `MAXLEN ~ 1000`에서 물결표(`~`)는 **근사 트리밍(Approximate Trimming)**입니다. 내부 Radix Tree(listpack) 노드 단위로 정리하기 때문에 정확한 개수(`MAXLEN 1000`)보다 성능이 훨씬 좋습니다. 스트림을 무제한으로 쌓아두면 OOM 장애로 직결되므로 반드시 `MAXLEN ~` 또는 `MINID ~` 정책을 함께 설정하세요.

실시간 대기 읽기는 `XREAD`의 `BLOCK` 옵션을 사용합니다.

```bash
# 새 메시지가 올 때까지 최대 5000ms 대기
127.0.0.1:6379> XREAD COUNT 10 BLOCK 5000 STREAMS orders:stream $
```

---

## 13.4 Consumer Group, `XREADGROUP`, `XACK`, PEL

실무에서 여러 워커 서버가 메시지를 중복 없이 나눠 처리하려면 Consumer Group을 사용합니다.

```mermaid
flowchart LR
    P["Producer (XADD)"] --> S["Stream: orders:stream"]
    S --> G["Consumer Group: billing-group"]
    G --> W1["worker-1 (XREADGROUP)"]
    G --> W2["worker-2 (XREADGROUP)"]
    W1 -->|"처리 중 목록"| PEL["PEL (Pending Entries List)"]
    W2 -->|"처리 중 목록"| PEL
    W1 -.->|"XACK"| DONE["처리 완료 및 PEL 제거"]
    PEL -.->|"장애/타임아웃 시 XAUTOCLAIM"| W2
```

### Consumer Group 생성 및 소비 실습

```bash
# 그룹 생성: 0은 처음부터, $는 생성 이후 새 메시지부터. MKSTREAM은 스트림이 없으면 자동 생성
127.0.0.1:6379> XGROUP CREATE orders:stream billing-group 0 MKSTREAM
OK

# worker-1이 아직 아무에게도 전달되지 않은 새 메시지(>) 1건 읽기
127.0.0.1:6379> XREADGROUP GROUP billing-group worker-1 COUNT 1 BLOCK 2000 STREAMS orders:stream >
1) 1) "orders:stream"
   2) 1) 1) "1734982758123-0"
         2) 1) "order_id"
            2) "ORD-1001"
            3) "user_id"
            4) "U42"
            5) "amount"
            6) "25000"

# PEL 상태 확인 (아직 XACK 전이므로 1건 대기 중)
127.0.0.1:6379> XPENDING orders:stream billing-group
1) (integer) 1
2) "1734982758123-0"
3) "1734982758123-0"
4) 1) 1) "worker-1"
      2) "1"

# 정상 처리 완료 후 ACK
127.0.0.1:6379> XACK orders:stream billing-group 1734982758123-0
(integer) 1
```

### 장애 복구(`XAUTOCLAIM`)와 Dead Letter Stream 패턴

워커가 메시지를 읽어간 뒤 처리 도중 비정상 종료되면, 해당 메시지는 PEL에 남아 계속 대기합니다. 다른 워커가 주기적으로 `XAUTOCLAIM`을 호출해 일정 시간(`min-idle-time`) 이상 방치된 메시지를 회수해 재처리합니다.

만약 특정 메시지 자체가 손상되었거나 외부 API 오류로 계속 실패한다면 무한 재처리를 막기 위해 **전달 횟수(`times_delivered`)를 확인한 뒤 Dead Letter Stream(DLS)으로 격리**합니다.

```python
import time
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

STREAM = "orders:stream"
GROUP = "billing-group"
DLQ_STREAM = "orders:dlq"
MAX_RETRIES = 3

def ensure_group():
    try:
        r.xgroup_create(STREAM, GROUP, id="0", mkstream=True)
    except redis.exceptions.ResponseError as e:
        if "BUSYGROUP" not in str(e):
            raise

def process_order(fields: dict) -> None:
    if fields.get("amount") == "BAD":
        raise ValueError("잘못된 결제 금액")
    print(f"[처리 완료] 주문={fields.get('order_id')}, 금액={fields.get('amount')}")

def reclaim_stuck_messages(consumer: str, min_idle_ms: int = 30_000):
    # 오래 방치된 Pending 메시지를 현재 컨슈머로 인계
    next_id, entries, _ = r.xautoclaim(
        STREAM, GROUP, consumer, min_idle_time=min_idle_ms, start_id="0-0", count=10
    )
    for msg_id, fields in entries:
        pending_info = r.xpending_range(STREAM, GROUP, min=msg_id, max=msg_id, count=1)
        retries = pending_info[0]["times_delivered"] if pending_info else 1

        if retries > MAX_RETRIES:
            # Dead Letter Stream으로 격리 후 원본 ACK
            r.xadd(DLQ_STREAM, {**fields, "orig_id": msg_id, "reason": "max_retries_exceeded"})
            r.xack(STREAM, GROUP, msg_id)
            print(f"[DLQ 이동] id={msg_id}, retries={retries}")
            continue

        try:
            process_order(fields)
            r.xack(STREAM, GROUP, msg_id)
        except Exception as err:
            print(f"[재처리 실패] id={msg_id}, retries={retries}, err={err}")

def run_worker(consumer: str):
    ensure_group()
    while True:
        reclaim_stuck_messages(consumer)
        resp = r.xreadgroup(GROUP, consumer, {STREAM: ">"}, count=5, block=2000)
        if not resp:
            continue
        for _, entries in resp:
            for msg_id, fields in entries:
                try:
                    process_order(fields)
                    r.xack(STREAM, GROUP, msg_id)
                except Exception as err:
                    # ACK하지 않아 PEL에 남김 -> 추후 재처리 또는 DLQ 이동
                    print(f"[처리 오류] id={msg_id}, err={err}")
        time.sleep(0.01)
```

> [!NOTE]
> `XREADGROUP`은 최소 한 번 전달(**At-Least-Once**)을 보장합니다. 워커가 DB 저장은 끝냈지만 `XACK` 직전에 죽으면 메시지가 다시 전달될 수 있으므로, **컨슈머 로직은 반드시 멱등성(Idempotent)을 갖추도록 설계**해야 합니다.

---

## 13.5 Redis Streams vs Kafka vs RabbitMQ 비교

실무 아키텍처 설계 시 "Redis Streams로 충분한가, 아니면 Kafka나 RabbitMQ를 도입해야 하는가?"를 자주 고민합니다.

| 비교 항목 | Redis Streams | Apache Kafka | RabbitMQ |
| :--- | :--- | :--- | :--- |
| 저장소 기반 | 메모리 중심 (+ RDB/AOF) | 디스크 기반 (OS 페이지 캐시 활용) | 메모리 + 디스크 |
| 처리량 / 지연 | 매우 낮음(서브 밀리초), 수십만 msg/s | 초대규모(수백만 msg/s), 밀리초 단위 | 중소~대규모, 밀리초 단위 |
| 장기 보관(Retention) | 메모리 한계로 단기 보관에 적합 | 수일~수년 대용량 보관 용이 | 소비 후 즉시 삭제 (일반 큐) |
| 라우팅 유연성 | 단순(스트림 키 기준) | 토픽/파티션 기준 | 매우 유연(Exchange, Binding, Topic) |
| 운영 복잡도 | **매우 낮음** (기존 Redis 활용) | 높음 (KRaft/파티션/리밸런싱) | 중간 (Erlang 클러스터/미러링) |
| 적합한 유스케이스 | 중소규모 이벤트 스트림, 경량 작업 큐, 실시간 알림 | 전사 이벤트 소싱, CDC, 대용량 로그 파이프라인 | 복잡한 라우팅, 전통적 RPC/워크플로 큐 |

**실무 선택 가이드**:
- 이미 Redis를 운영 중이고, 일일 이벤트 규모가 메모리에 무리 없이 들어오며(예: 수백만 건 이하, 단기 보관), 별도의 브로커 운영 부담을 지고 싶지 않다면 **Redis Streams**가 탁월한 선택입니다.
- 수 TB 단위의 이벤트 리플레이, 다수의 독립 분석 팀 연동, 장기 감사가 필요하다면 **Kafka**를 도입하세요.

---

## 요약

- **Pub/Sub**은 초저지연 Fire-and-Forget 방식이며 메시지 저장·ACK·재처리가 없으므로 유실을 허용하는 실시간 브로드캐스트에만 사용합니다.
- **Redis Streams**는 Append-only 로그로 `XADD`, `XREADGROUP`, `XACK`를 통해 영속적 메시징과 부하 분산을 제공합니다.
- 워커 장애 시 방치된 메시지는 **PEL**과 `XAUTOCLAIM`으로 회수하고, 반복 실패 메시지는 **Dead Letter Stream**으로 격리합니다.
- 스트림은 메모리 보호를 위해 반드시 `MAXLEN ~` 또는 `MINID ~`로 상한을 관리하며, 컨슈머는 멱등하게 구현합니다.

---

## 연습문제

1. `redis-cli`로 `alerts:system` 채널을 구독하고, Python 스크립트에서 1초마다 JSON 형식의 알림을 발행하는 예제를 작성해 보세요. 구독자를 껐다 켰을 때 놓친 메시지가 복구되지 않음을 확인하세요.
2. `jobs:email` 스트림과 `mailer` Consumer Group을 만들고, 두 개의 컨슈머(`w1`, `w2`)를 동시에 실행해 20개의 메시지가 중복 없이 분산 소비되는지 확인하세요.
3. 컨슈머 중 하나가 특정 메시지에 대해 `XACK`를 호출하지 않도록 수정한 뒤, `XPENDING`으로 상태를 조회하고 `XAUTOCLAIM`으로 다른 컨슈머가 해당 메시지를 인계받아 처리하도록 구현해 보세요.
4. `XADD`에서 `MAXLEN ~ 500`을 사용했을 때와 사용하지 않았을 때의 메모리 사용량 변화를 `MEMORY USAGE` 명령어로 비교해 보세요.

---

[◀ 이전: 12장. 트랜잭션과 Lua 스크립트](ch12-트랜잭션과Lua스크립트.md) | [📖 목차](00-목차.md) | [다음: 14장. 영속성: RDB와 AOF ▶](ch14-영속성_RDB와AOF.md)
