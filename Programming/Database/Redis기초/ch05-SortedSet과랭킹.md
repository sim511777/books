# 5장. Sorted Set과 랭킹

[◀ 이전: 4장. List, Set, Hash](ch04-List_Set_Hash.md) | [📖 목차](00-목차.md) | [다음: 6장. Bitmap, HyperLogLog, Geo ▶](ch06-Bitmap_HyperLogLog_Geo.md)

게임 리더보드, 실시간 인기 검색어, 최근 10분간 에러 발생 횟수 집계, 예약 작업 스케줄러의 공통점은 무엇일까요? 모두 **"중복 없는 항목을 특정 숫자 기준(점수 또는 타임스탬프)으로 항상 정렬된 상태로 유지하고 싶다"**는 요구사항을 가집니다.

관계형 데이터베이스에서 `ORDER BY score DESC LIMIT 10`을 초당 수만 번 실행하면 인덱스 부담이 커집니다. Redis의 **Sorted Set(`ZSET`)**은 이 문제를 $O(\log N)$으로 해결하는 강력한 자료구조입니다. 이번 장에서는 Sorted Set의 내부 구조인 **SkipList**의 원리와 실시간 랭킹 시스템, 슬라이딩 윈도우 타임스탬프 쿼리 패턴을 실습합니다.

---

## 5.1 Sorted Set의 내부 구조: SkipList와 Hash Table

Sorted Set은 Set처럼 **멤버(member)의 중복을 허용하지 않으면서**, 각 멤버에 64비트 부동소수점 **`score`**를 연결해 오름차순으로 정렬 상태를 유지합니다.

- 원소가 적고(`zset-max-listpack-entries`, 기본 128) 값이 작을 때(`zset-max-listpack-value`, 기본 64바이트)는 메모리를 아끼기 위해 **`listpack`**으로 저장합니다.
- 임계값을 넘으면 **`skiplist` + `hashtable(dict)` 이중 구조**로 자동 전환됩니다.

### 왜 이진 균형 트리(AVL/Red-Black)가 아니라 SkipList인가?

Redis가 `zset`에 B-Tree나 Red-Black Tree 대신 **SkipList(스킵 리스트)**를 선택한 이유는 실용적인 세 가지 장점 때문입니다.

1. **구현의 단순함**: 회전(Rotation) 및 재균형(Rebalancing) 로직이 없어 버그가 적고 코드가 읽기 쉽습니다.
2. **뛰어난 범위 탐색 성능**: 최하위 레벨이 정렬된 이중 연결 리스트로 이어져 있어, 시작점을 $O(\log N)$으로 찾은 뒤 `ZRANGE` / `ZREVRANGE` 범위 순회가 매우 빠릅니다.
3. **예측 가능한 성능**: 레벨을 확률적으로 배정($p = 0.25$)하여 평균 $O(\log N)$의 검색·삽입·삭제 성능을 제공합니다.

```text
Level 3:  [HEAD] ------------------------------------------> [score: 90] --> NIL
Level 2:  [HEAD] ------------------> [score: 50] ----------> [score: 90] --> NIL
Level 1:  [HEAD] --> [score: 20] --> [score: 50] --> [score: 70] --> [score: 90] --> NIL
           (각 노드에는 하위 레벨 포인터와 span(거리) 정보가 저장되어 ZRANK도 O(log N)!)
```

### 함께 유지되는 Hash Table의 역할

SkipList만 있으면 특정 멤버의 점수를 조회(`ZSCORE user:42`)할 때 $O(\log N)$이 걸립니다. Redis는 내부적으로 `member -> score` 매핑을 담은 **Hash Table**을 함께 유지하므로:

- `ZSCORE`: **$O(1)$**
- `ZADD`, `ZREM`, `ZINCRBY`, `ZRANK`, `ZREVRANK`: **$O(\log N)$**
- `ZRANGE`, `ZREVRANGE`: **$O(\log N + M)$** ($M$은 반환할 원소 수)

---

## 5.2 실시간 리더보드 구현 (`ZADD`, `ZREVRANGE`, `ZREVRANK`)

Sorted Set의 가장 대표적인 활용은 실시간 랭킹 보드입니다. 최신 Redis(6.2+)에서는 `ZREVRANGE`가 기능적으로 `ZRANGE ... REV`로 통합되었지만, 실무 코드와 기존 문서에서는 `ZREVRANGE`와 `ZREVRANK`도 여전히 널리 사용됩니다. 두 표기를 모두 익혀 두면 좋습니다.

### 핵심 명령어

```bash
# 점수 추가/갱신 (이미 있으면 score 갱신)
redis-cli ZADD rank:season1 1250 "player:kim" 980 "player:lee" 1540 "player:park" 1100 "player:choi"
(integer) 4

# 점수 증가 (연속 게임 점수 반영)
redis-cli ZINCRBY rank:season1 300 "player:kim"
"1550"

# 내림차순 TOP 3 조회 (점수 포함)
redis-cli ZREVRANGE rank:season1 0 2 WITHSCORES
1) "player:kim"
2) "1550"
3) "player:park"
4) "1540"
5) "player:choi"
6) "1100"

# Redis 6.2+ 권장 통합 문법 (동일한 결과)
redis-cli ZRANGE rank:season1 0 2 REV WITHSCORES
1) "player:kim"
2) "1550"
3) "player:park"
4) "1540"
5) "player:choi"
6) "1100"

# 특정 유저의 현재 등수 (0-based, 내림차순이므로 0이 1등!)
redis-cli ZREVRANK rank:season1 "player:park"
(integer) 1

# 특정 유저의 현재 점수 조회 O(1)
redis-cli ZSCORE rank:season1 "player:park"
"1540"

# 점수 구간으로 조회 (1000점 이상 1600점 이하)
redis-cli ZRANGEBYSCORE rank:season1 1000 1600 WITHSCORES
1) "player:choi"
2) "1100"
3) "player:park"
4) "1540"
5) "player:kim"
6) "1550"
```

### 동점자(Tie-Breaking) 처리 전략

Sorted Set에서 두 멤버의 **`score`가 완전히 같으면** Redis는 멤버 문자열의 **사전순(Lexicographical Order)**으로 정렬합니다.

- 문제: 먼저 `1500`점을 달성한 유저가 `"user:z"`이고 나중에 달성한 유저가 `"user:a"`라면, 사전순으로 `"user:a"`가 먼저 노출되어 불공정할 수 있습니다.
- 해결: 점수에 미세한 소수부 타임스탬프를 인코딩하는 방법입니다.
  $$\text{encoded\_score} = \text{game\_score} + \left(1 - \frac{\text{timestamp}}{\text{10}^{10}}\right)$$
  또는 `score`가 정수라면 `game_score`를 상위 비트로, `(MAX_TIMESTAMP - timestamp)`를 하위 비트로 합치는 방식을 씁니다.

> **주의 (부동소수점 정밀도)**: Redis의 `score`는 IEEE 754 `double`(53비트 가수부)이므로 정수 정밀도가 안전하게 보장되는 범위는 약 $2^{53} \approx 9 \times 10^{15}$까지입니다. 큰 숫자와 밀리초 타임스탬프를 무리하게 한 숫자에 합치면 정밀도 손실로 동점자 순서가 망가질 수 있습니다.

### 실전 예제: Python 실시간 리더보드 서비스

```python
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

class Leaderboard:
    def __init__(self, client: redis.Redis, board_name: str) -> None:
        self.r = client
        self.key = f"leaderboard:{board_name}"

    def add_score(self, user_id: str, delta: float) -> float:
        return self.r.zincrby(self.key, delta, user_id)

    def get_top_n(self, n: int = 10) -> list[dict]:
        rows = self.r.zrevrange(self.key, 0, n - 1, withscores=True)
        return [
            {"rank": idx + 1, "user_id": user_id, "score": int(score)}
            for idx, (user_id, score) in enumerate(rows)
        ]

    def get_user_rank_and_neighbors(self, user_id: str, window: int = 2) -> dict:
        rank = self.r.zrevrank(self.key, user_id)
        if rank is None:
            return {"found": False}

        score = self.r.zscore(self.key, user_id)
        start = max(0, rank - window)
        end = rank + window
        neighbors = self.r.zrevrange(self.key, start, end, withscores=True)

        return {
            "found": True,
            "rank": rank + 1,
            "score": int(score),
            "neighbors": [
                {"rank": start + i + 1, "user_id": uid, "score": int(sc)}
                for i, (uid, sc) in enumerate(neighbors)
            ],
        }

if __name__ == "__main__":
    lb = Leaderboard(r, "weekly")
    lb.add_score("user:a", 1200)
    lb.add_score("user:b", 1500)
    lb.add_score("user:c", 1100)
    lb.add_score("user:d", 1400)
    lb.add_score("user:e", 1300)

    print("TOP 3:", lb.get_top_n(3))
    print("user:e 주변 랭킹:", lb.get_user_rank_and_neighbors("user:e", window=1))
```

---

## 5.3 슬라이딩 윈도우와 타임스탬프 쿼리

Sorted Set의 `score`에 **Unix 타임스탬프(밀리초)**를 넣으면 시간순 이벤트 로그, **슬라이딩 윈도우 속도 제한(Rate Limiter)**, 지연 큐(Delayed Queue)를 아주 정확하게 구현할 수 있습니다.

### 원리

1. 현재 시각이 `now_ms`, 윈도우 크기가 `window_ms`(예: 60초 = 60,000ms)라고 가정합니다.
2. `ZREMRANGEBYSCORE key -inf (now_ms - window_ms)`로 윈도우 밖의 오래된 이벤트를 한 번에 지웁니다.
3. `ZCARD key`로 현재 윈도우 내 요청 수를 셉니다.
4. 허용 한도 미만이면 `ZADD key now_ms <고유요청ID>`로 현재 요청을 기록하고, 키 전체에 `EXPIRE`를 설정합니다.

> **중요**: `member`에 단순히 `now_ms`만 넣으면 같은 밀리초에 들어온 요청 2개가 중복으로 덮어씌워져 1개로 계산됩니다! 반드시 `f"{now_ms}-{uuid}"`처럼 **고유한 문자열**을 멤버로 넣어야 합니다.

### CLI 실습: 최근 60초 요청 집계

```bash
# 현재 시각 기준(ms) 이벤트 기록
redis-cli ZADD req:user:42 1700000010000 "1700000010000-a1"
redis-cli ZADD req:user:42 1700000045000 "1700000045000-b2"
redis-cli ZADD req:user:42 1700000080000 "1700000080000-c3"

# 현재 시각이 1700000085000 일 때, 최근 60초(1700000025000 이전) 데이터 삭제
redis-cli ZREMRANGEBYSCORE req:user:42 -inf 1700000025000
(integer) 1

# 최근 60초 내 남은 요청 수 확인
redis-cli ZCARD req:user:42
(integer) 2
```

### 실전 예제: Python 슬라이딩 윈도우 Rate Limiter (Pipeline)

실제 운영에서는 `ZREMRANGEBYSCORE` → `ZCARD` → `ZADD`가 여러 요청 사이에서 뒤섞이지 않도록 **Pipeline(또는 Lua 스크립트)**으로 묶어 실행합니다. 가장 완벽한 원자성(허용 여부를 검사한 뒤 초과 시 추가하지 않음)이 필요하다면 Lua 스크립트를 사용합니다.

```python
import time
import uuid
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

SLIDING_WINDOW_LUA = """
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local member = ARGV[4]

local clear_before = now - window
redis.call('ZREMRANGEBYSCORE', key, '-inf', clear_before)

local current_count = redis.call('ZCARD', key)
if current_count >= limit then
    return 0
end

redis.call('ZADD', key, now, member)
redis.call('PEXPIRE', key, window)
return 1
"""

rate_limit_script = r.register_script(SLIDING_WINDOW_LUA)

def is_allowed(user_id: str, limit: int = 5, window_ms: int = 60_000) -> bool:
    key = f"rl:sliding:{user_id}"
    now_ms = int(time.time() * 1000)
    member = f"{now_ms}-{uuid.uuid4().hex[:8]}"
    result = rate_limit_script(keys=[key], args=[now_ms, window_ms, limit, member])
    return result == 1

if __name__ == "__main__":
    for i in range(1, 8):
        allowed = is_allowed("user:42", limit=5, window_ms=10_000)
        print(f"요청 #{i}: {'허용' if allowed else '차단(429)'}")
```

### 다중 리더보드 합산 (`ZUNIONSTORE`)

일간(`rank:daily:20261221`, `20261222`, `20261223`) 리더보드가 있다면 별도의 배치 없이도 Redis 안에서 주간/월간 리더보드를 즉시 합산할 수 있습니다.

```bash
# 최근 3일 점수를 합산해 새 리더보드 생성
redis-cli ZUNIONSTORE rank:recent3d 3 rank:daily:20261221 rank:daily:20261222 rank:daily:20261223
(integer) 4

# 가중치 적용 합산 (최근 날짜에 더 높은 가중치 부여)
redis-cli ZUNIONSTORE rank:weighted 3 \
  rank:daily:20261221 rank:daily:20261222 rank:daily:20261223 \
  WEIGHTS 0.5 1.0 2.0
(integer) 4
```

---

## 요약

- **Sorted Set(`ZSET`)**은 중복 없는 멤버에 부동소수점 `score`를 매겨 항상 정렬 상태를 유지하는 자료구조로, 소규모일 때는 `listpack`, 커지면 `SkipList + Hash Table`로 동작합니다.
- `ZSCORE`는 $O(1)$, `ZADD`/`ZRANK`/`ZREVRANK`/`ZINCRBY`는 $O(\log N)$, `ZRANGE`/`ZREVRANGE`는 $O(\log N + M)$으로 실시간 랭킹 보드에 최적화되어 있습니다.
- `score`에 밀리초 타임스탬프를 저장하고 고유 멤버를 쓰면 **슬라이딩 윈도우 Rate Limiter**와 시간 구간 조회를 정밀하게 구현할 수 있습니다. 동시성 안전성을 위해서는 **Lua 스크립트**를 활용하세요.
- `ZUNIONSTORE`로 일간 랭킹을 합산하거나 가중치를 곱해 주간/월간 랭킹을 손쉽게 생성할 수 있습니다.

---

## 연습문제

1. **Top-N & 내 등수 조회**: `ZADD`로 5명의 유저 점수를 넣은 뒤, (a) 1등~3등의 이름과 점수를 내림차순으로 출력하고, (b) 특정 유저의 **1-based 등수**를 구하는 CLI 명령어 조합을 작성하세요.
2. **동점자 처리**: 같은 점수(`1000`)를 받은 두 유저가 있을 때, 나중에 도달한 유저가 밀려나도록 하는 score 인코딩 아이디어의 장점과 IEEE 754 `double` 정밀도 한계점을 설명하세요.
3. **슬라이딩 윈도우 멤버 설계**: Rate Limiter에서 `ZADD key now_ms now_ms`처럼 타임스탬프 자체를 멤버로 쓰면 어떤 버그가 발생하는지 설명하고, 이를 방지하는 멤버 포맷을 제시하세요.
4. **만료 정책**: 매일 새로 만드는 `rank:daily:YYYYMMDD` 리더보드가 무한정 쌓이지 않도록 30일 보관 후 자동 삭제하려면 어떤 전략을 추가해야 할까요?

[◀ 이전: 4장. List, Set, Hash](ch04-List_Set_Hash.md) | [📖 목차](00-목차.md) | [다음: 6장. Bitmap, HyperLogLog, Geo ▶](ch06-Bitmap_HyperLogLog_Geo.md)
