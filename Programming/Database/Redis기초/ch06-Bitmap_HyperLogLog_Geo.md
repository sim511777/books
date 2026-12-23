# 6장. Bitmap, HyperLogLog, Geo

[◀ 이전: 5장. Sorted Set과 랭킹](ch05-SortedSet과랭킹.md) | [📖 목차](00-목차.md) | [다음: 7장. 캐싱 패턴과 전략 ▶](ch07-캐싱패턴과전략.md)

수천만 명의 일일 활성 사용자(DAU)를 추적하거나, 하루에 수억 번 들어오는 방문 요청 중 중복 없는 순수 방문자 수(UV)를 계산하거나, "내 주변 2km 이내 카페"를 찾아야 한다고 가정해 봅시다. 이걸 일반 Set이나 관계형 DB로만 처리하면 메모리와 디스크 비용이 감당하기 어려울 정도로 커집니다.

Redis는 이런 특수 목적을 위해 **Bitmap**, **HyperLogLog**, **Geo**라는 고효율 자료구조(실제로는 String과 Sorted Set 위의 비트/확률/지리공간 인코딩)를 기본 제공합니다. 이번 장에서 세 가지의 원리와 실전 활용법을 익혀 보겠습니다.

---

## 6.1 Bitmap: 초절약 DAU 추적과 비트 연산

Redis의 **Bitmap**은 별도의 새 자료구조가 아니라 **String의 각 비트(bit)를 배열처럼 다루는 명령어 집합**입니다. 하나의 비트로 `0` 또는 `1`(참/거짓)을 표현하므로 **1,000만 명의 일일 출석(DAU) 여부**를 저장하는 데 필요한 메모리는 고작:

$$10{,}000{,}000\text{ bits} \div 8 \approx 1.25\text{ MB}$$

에 불과합니다! 같은 데이터를 Set(`user:12345678`)으로 저장하면 수백 MB가 필요합니다.

### 핵심 명령어 (`SETBIT`, `GETBIT`, `BITCOUNT`, `BITOP`)

```bash
# 2026-12-23 DAU 기록: offset으로 정수 user_id 사용
redis-cli SETBIT dau:20261223 101 1
(integer) 0   # 이전 비트값 반환

redis-cli SETBIT dau:20261223 205 1
redis-cli SETBIT dau:20261223 10042 1

# 특정 유저가 오늘 방문했는지 확인 O(1)
redis-cli GETBIT dau:20261223 205
(integer) 1

redis-cli GETBIT dau:20261223 999
(integer) 0

# 오늘 총 DAU 계산
redis-cli BITCOUNT dau:20261223
(integer) 3

# 전날과 연속 방문(AND) / 이틀 중 한 번이라도 방문(OR) 집계
redis-cli SETBIT dau:20261222 101 1
redis-cli SETBIT dau:20261222 300 1

redis-cli BITOP AND dau:both dau:20261222 dau:20261223
(integer) 1256   # 결과 바이트 길이

redis-cli BITCOUNT dau:both
(integer) 1      # user 101만 양일 모두 방문

redis-cli BITOP OR dau:either dau:20261222 dau:20261223
redis-cli BITCOUNT dau:either
(integer) 4
```

### 주의할 함정: 희소(Sparse) Offset 문제

Bitmap의 메모리 크기는 **"설정된 비트 개수"가 아니라 "가장 큰 offset 값"**에 비례합니다.

- 만약 `user_id`가 `1, 2, 3`처럼 순차적이면 몇 바이트만 씁니다.
- 하지만 UUID를 해시한 값이나 `202612230001` 같은 **거대한 정수 ID**를 offset으로 그대로 넣으면 단 1명의 데이터를 넣어도 수백 MB가 할당되거나 Redis String 최대 크기(512MB, 약 $2^{32}$ 비트)를 초과해 에러가 납니다!
- **해결책**: Bitmap에는 반드시 `0`부터 순차 증가하는 작은 정수 ID(또는 매핑된 시퀀스)를 사용하세요. 사용자 ID가 희소하다면 6.2절의 **HyperLogLog**나 별도 버킷 샤딩을 고려해야 합니다.

### 실전 예제: Python 연속 출석(Streak) 체크

```python
from datetime import date, timedelta
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def record_visit(user_id: int, visit_date: date) -> None:
    key = f"dau:{visit_date.strftime('%Y%m%d')}"
    r.setbit(key, user_id, 1)
    # 90일 보관
    r.expire(key, 60 * 60 * 24 * 90)

def get_dau(visit_date: date) -> int:
    key = f"dau:{visit_date.strftime('%Y%m%d')}"
    return r.bitcount(key)

def get_consecutive_days_users(days: list[date]) -> int:
    keys = [f"dau:{d.strftime('%Y%m%d')}" for d in days]
    dest = "tmp:dau:and"
    r.bitop("AND", dest, *keys)
    count = r.bitcount(dest)
    r.delete(dest)
    return count

if __name__ == "__main__":
    today = date(2026, 12, 23)
    yesterday = today - timedelta(days=1)

    record_visit(1, yesterday)
    record_visit(2, yesterday)
    record_visit(1, today)
    record_visit(3, today)

    print("오늘 DAU:", get_dau(today))  # 2
    print("이틀 연속 방문자 수:", get_consecutive_days_users([yesterday, today]))  # 1
```

---

## 6.2 HyperLogLog: 12KB로 추정하는 초대형 UV

정확한 중복 제거가 필요 없고 **"대략 몇 명의 순수 방문자(UV)가 왔는가?"**만 알면 되는 통계 지표(웹 페이지 조회 UV, 검색 키워드 카디널리티, 광고 노출 고유 유저 수)에는 **HyperLogLog(HLL)**가 압도적인 선택입니다.

### 핵심 원리와 스펙

HyperLogLog는 모든 원소를 저장하는 대신, 각 원소를 해시해 **이진수 앞부분에 연속으로 나타나는 `0`의 개수**를 통계적으로 기록해 전체 고유 원소 수(Cardinality)를 추정합니다.

- **최대 메모리**: 키 1개당 **단 12KB** (원소가 1,000개든 10억 개든 최대 12KB 고정!)
- **표준 오차**: 약 **0.81%**
- **트레이드오프**: 개별 원소가 들어 있는지 확인(`SISMEMBER` 같은 기능)할 수 없으며, 정확한 수가 아닌 근사치만 반환합니다.

### 핵심 명령어 (`PFADD`, `PFCOUNT`, `PFMERGE`)

명령어 접두어 `PF`는 이 알고리즘을 고안한 **Philippe Flajolet**의 이름에서 따왔습니다.

```bash
# 방문자 ID(문자열, UUID, IP 등 무엇이든 가능) 추가
redis-cli PFADD uv:20261223 "user:1" "user:2" "user:3" "user:1"
(integer) 1

# 추정 UV 조회
redis-cli PFCOUNT uv:20261223
(integer) 3

# 여러 키의 합집합 UV 조회 (메모리 병합 없이 즉시 추정)
redis-cli PFADD uv:20261222 "user:2" "user:4" "user:5"
redis-cli PFCOUNT uv:20261222 uv:20261223
(integer) 5

# 일간 UV들을 병합해 주간/월간 UV 키 생성
redis-cli PFMERGE uv:weekly uv:20261222 uv:20261223
OK
redis-cli PFCOUNT uv:weekly
(integer) 5
```

### Bitmap vs Set vs HyperLogLog 비교

| 항목 | Set | Bitmap | HyperLogLog |
| :--- | :--- | :--- | :--- |
| **정확도** | 100% 정확 | 100% 정확 | 약 0.81% 오차 (근사) |
| **메모리 (1천만 유저)** | 수백 MB | 약 1.25 MB (순차 정수 시) | **12 KB 고정** |
| **개별 존재 확인** | 가능 (`SISMEMBER`) | 가능 (`GETBIT`) | **불가** |
| **임의 문자열/UUID** | 가능 | 불가 (작은 정수 offset 필요) | **가능** |
| **적합한 용도** | 정확한 멤버 목록/태그 | 순차 ID 기반 DAU, 출석체크 | 초대형 UV, 광고 고유 노출 수 |

---

## 6.3 Geo: 반경 검색과 주변 매장 찾기

배달 앱의 "내 주변 3km 음식점", 공유 킥보드 앱의 "가까운 기기 찾기" 같은 **위치 기반 서비스(LBS)**에는 Redis의 **Geo** 명령어를 사용합니다.

### 내부 구조: Sorted Set + Geohash

Redis Geo는 내부적으로 **Sorted Set(`ZSET`)** 위에 위도/경도 좌표를 **52비트 Geohash 정수**로 변환해 `score`로 저장합니다. 덕분에 `OBJECT ENCODING`을 확인해 보면 `listpack` 또는 `skiplist`로 표시되며, 삭제 시에도 별도 명령어 없이 `ZREM`을 그대로 사용할 수 있습니다!

### 핵심 명령어 (`GEOADD`, `GEOSEARCH`, `GEODIST`)

Redis 6.2부터는 기존 `GEORADIUS`를 대체하는 통합 명령어 **`GEOSEARCH`**와 **`GEOSEARCHSTORE`** 사용이 권장됩니다.

```bash
# 위치 추가: GEOADD key longitude(경도) latitude(위도) member
# 주의: 위도/경도 순서가 아니라 (경도, 위도) 순서!
redis-cli GEOADD cafes:seoul 126.9780 37.5665 "cafe:cityhall"
redis-cli GEOADD cafes:seoul 126.9850 37.5636 "cafe:myeongdong"
redis-cli GEOADD cafes:seoul 127.0276 37.4979 "cafe:gangnam"

# 두 지점 사이 거리 계산 (단위: m, km, mi, ft)
redis-cli GEODIST cafes:seoul "cafe:cityhall" "cafe:myeongdong" km
"0.6967"

# 특정 좌표 기준 반경 2km 이내 매장 검색 (거리순 오름차순, 거리 포함)
redis-cli GEOSEARCH cafes:seoul \
  FROMLONLAT 126.9780 37.5665 \
  BYRADIUS 2 km \
  ASC WITHDIST WITHCOORD
1) 1) "cafe:cityhall"
   2) "0.0000"
   3) 1) "126.97799950838088989"
      2) "37.56650085684735015"
2) 1) "cafe:myeongdong"
   2) "0.6967"
   3) 1) "126.98499888181686401"
      2) "37.56359985081808233"

# 직사각형 박스 영역 검색 + 최대 5개 제한
redis-cli GEOSEARCH cafes:seoul \
  FROMMEMBER "cafe:cityhall" \
  BYBOX 4 4 km \
  ASC COUNT 5 WITHDIST

# 매장 삭제 (내부가 Sorted Set이므로 ZREM 사용)
redis-cli ZREM cafes:seoul "cafe:gangnam"
(integer) 1
```

> **주의 (경도/위도 순서와 좌표 범위)**: `GEOADD`는 **경도(longitude, -180~180)**가 먼저고 **위도(latitude, -85.05112878~85.05112878)**가 나중입니다. 한국 좌표는 경도가 약 `127`, 위도가 약 `37`이므로 두 값을 뒤바꿔 넣으면 에러가 나거나 엉뚱한 바다 위치로 저장됩니다.

### 실전 예제: Python 주변 매장 검색 API

```python
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

class NearbyStoreService:
    def __init__(self, client: redis.Redis, key: str = "cafes:seoul") -> None:
        self.r = client
        self.key = key

    def register_store(self, store_id: str, lon: float, lat: float) -> None:
        self.r.geoadd(self.key, (lon, lat, store_id))

    def find_nearby(
        self,
        lon: float,
        lat: float,
        radius_km: float = 2.0,
        limit: int = 10,
    ) -> list[dict]:
        results = self.r.geosearch(
            name=self.key,
            longitude=lon,
            latitude=lat,
            radius=radius_km,
            unit="km",
            sort="ASC",
            count=limit,
            withdist=True,
            withcoord=True,
        )
        return [
            {
                "store_id": member,
                "distance_km": round(dist, 3),
                "lon": round(coord[0], 6),
                "lat": round(coord[1], 6),
            }
            for member, dist, coord in results
        ]

if __name__ == "__main__":
    svc = NearbyStoreService(r)
    svc.register_store("cafe:cityhall", 126.9780, 37.5665)
    svc.register_store("cafe:myeongdong", 126.9850, 37.5636)
    svc.register_store("cafe:gangnam", 127.0276, 37.4979)

    print("시청 반경 2km 이내:", svc.find_nearby(126.9780, 37.5665, radius_km=2.0))
```

---

## 요약

- **Bitmap**은 String의 비트 단위 조작(`SETBIT`/`GETBIT`/`BITCOUNT`/`BITOP`)으로, 순차적인 정수 ID 기반 DAU 및 연속 방문 집계에 엄청난 메모리 효율을 제공합니다. 큰 희소 정수를 offset으로 넣으면 메모리가 폭발하므로 주의하세요.
- **HyperLogLog**는 단 **12KB 고정 메모리**와 약 **0.81% 표준 오차**로 초대형 UV를 추정(`PFADD`/`PFCOUNT`/`PFMERGE`)합니다. 개별 존재 여부는 확인할 수 없습니다.
- **Geo**는 내부적으로 **Sorted Set + 52비트 Geohash**를 사용해 반경·박스 검색(`GEOSEARCH`)을 고속으로 처리합니다. `GEOADD` 인자 순서는 항상 **`경도(lon) 위도(lat)`**이며, 원소 삭제는 `ZREM`으로 합니다.

---

## 연습문제

1. **Bitmap 메모리 계산**: `0`부터 `50,000,000`까지의 순차 정수 사용자 ID를 가진 서비스가 하루치 DAU를 Bitmap에 기록하면 대략 몇 MB의 메모리를 사용할까요? 같은 Bitmap에 `offset = 900,000,000`을 넣으면 어떤 문제가 생기나요?
2. **HyperLogLog 선택 기준**: "이벤트 당첨 중복 참여 방지"와 "뉴스 기사 일일 순수 조회수(UV) 배지 표시" 중 각각 Set과 HyperLogLog 중 어느 것이 적합한지 이유와 함께 설명하세요.
3. **Geo 명령어 작성**: 현재 위치 `(경도 127.0276, 위도 37.4979)`를 기준으로 `stores:seoul` 키에서 반경 `1.5km` 이내 매장을 거리순으로 최대 `3`개까지 거리와 함께 반환하는 `GEOSEARCH` 명령어를 작성하세요.
4. **주간 통합 통계**: `uv:20261217` ~ `uv:20261223` 7개 HyperLogLog 키로부터 일주일간 중복 없는 총 UV를 구하는 두 가지 방법(`PFCOUNT` 다중 인자 vs `PFMERGE`)의 차이를 설명하세요.

[◀ 이전: 5장. Sorted Set과 랭킹](ch05-SortedSet과랭킹.md) | [📖 목차](00-목차.md) | [다음: 7장. 캐싱 패턴과 전략 ▶](ch07-캐싱패턴과전략.md)
