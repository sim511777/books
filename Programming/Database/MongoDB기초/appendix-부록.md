# 부록. 빠른 참조 치트시트 및 트러블슈팅 가이드

[◀ 이전: 18장. 실전 이커머스 데이터 플랫폼 프로젝트](ch18-실전이커머스데이터플랫폼프로젝트.md) | [📖 목차](00-목차.md)

이 부록은 실무에서 `mongosh` 작업, SQL → MongoDB 쿼리 변환, 장애 대응이 필요할 때 즉시 찾아볼 수 있는 빠른 참조 가이드입니다.

---

## A. `mongosh` 필수 명령어 치트시트

### 데이터베이스 / 컬렉션 탐색

```javascript
show dbs                          // 데이터베이스 목록 및 크기
use("ecommerce")                  // 데이터베이스 전환
show collections                  // 컬렉션 목록
db.getCollectionInfos()           // 컬렉션 메타데이터(Validator, Time Series 옵션 등)
db.orders.estimatedDocumentCount() // 메타데이터 기반 빠른 문서 수 추정
db.orders.countDocuments({ status: "PAID" }) // 조건에 맞는 정확한 문서 수
db.orders.stats()                 // 컬렉션 크기, 인덱스 크기, 평균 문서 크기
```

### 인덱스 관리

```javascript
db.orders.getIndexes()
db.orders.createIndex({ userId: 1, createdAt: -1 }, { name: "idx_user_created" })
db.orders.dropIndex("idx_user_created")
db.orders.find({ userId: u1 }).sort({ createdAt: -1 }).explain("executionStats")
```

### 클러스터 / 운영 상태 확인

```javascript
rs.status()                       // Replica Set 멤버 상태
rs.printReplicationInfo()         // Oplog 크기 및 보존 기간
rs.printSecondaryReplicationInfo() // Secondary 복제 지연
sh.status()                       // Sharded Cluster 샤드/청크 상태
db.serverStatus()                 // 엔진/연결/메모리 상세 통계
db.currentOp({ active: true })    // 현재 실행 중인 연산
db.killOp(12345)                  // 특정 연산 강제 종료
```

---

## B. 주요 쿼리 / 업데이트 / 집계 연산자 요약

| 분류 | 연산자 | 설명 및 예시 |
| --- | --- | --- |
| 비교 | `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin` | `{ price: { $gte: 10000, $lte: 50000 } }` |
| 논리 | `$and`, `$or`, `$nor`, `$not` | `{ $or: [{ status: "PAID" }, { vip: true }] }` |
| 요소 | `$exists`, `$type` | `{ deletedAt: { $exists: false } }` |
| 배열 조회 | `$all`, `$elemMatch`, `$size` | `{ attrs: { $elemMatch: { k: "color", v: "black" } } }` |
| 필드 수정 | `$set`, `$unset`, `$inc`, `$mul`, `$min`, `$max`, `$rename` | `{ $inc: { stock: -1 }, $set: { updatedAt: new Date() } }` |
| 배열 수정 | `$push`, `$addToSet`, `$pull`, `$pop`, `$each` | `{ $addToSet: { tags: "featured" } }` |
| 위치 연산자 | `$`, `$[]`, `$[<identifier>]` (`arrayFilters`) | `{ $set: { "items.$[elem].qty": 2 } }` |
| 집계 스테이지 | `$match`, `$project`, `$group`, `$sort`, `$limit`, `$unwind`, `$lookup`, `$facet`, `$bucket`, `$setWindowFields` | 파이프라인 단계별 데이터 변환 및 분석 |

---

## C. SQL → MongoDB 매핑 테이블

| SQL 문법 / 개념 | MongoDB 대응 |
| --- | --- |
| `TABLE` / `ROW` / `COLUMN` | `Collection` / `Document` / `Field` |
| `PRIMARY KEY` | `_id` (기본 고유 인덱스) |
| `CREATE TABLE users (...)` | `db.createCollection("users", { validator: { $jsonSchema: ... } })` |
| `INSERT INTO users (a, b) VALUES (1, 2)` | `db.users.insertOne({ a: 1, b: 2 })` |
| `SELECT a, b FROM users WHERE age >= 20 ORDER BY age DESC LIMIT 10` | `db.users.find({ age: { $gte: 20 } }, { a: 1, b: 1, _id: 0 }).sort({ age: -1 }).limit(10)` |
| `SELECT DISTINCT city FROM users` | `db.users.distinct("city")` |
| `SELECT COUNT(*) FROM orders WHERE status = 'PAID'` | `db.orders.countDocuments({ status: "PAID" })` |
| `UPDATE products SET stock = stock - 1 WHERE sku = 'A'` | `db.products.updateOne({ sku: "A" }, { $inc: { stock: -1 } })` |
| `DELETE FROM sessions WHERE expired = true` | `db.sessions.deleteMany({ expired: true })` |
| `GROUP BY category HAVING COUNT(*) > 5` | `aggregate([{ $group: { _id: "$category", cnt: { $sum: 1 } } }, { $match: { cnt: { $gt: 5 } } }])` |
| `LEFT OUTER JOIN` | `aggregate([{ $lookup: { from: "...", localField: "...", foreignField: "...", as: "..." } }])` |
| `CREATE INDEX idx ON t (a, b DESC)` | `db.t.createIndex({ a: 1, b: -1 })` |

---

## D. 실무 트러블슈팅 가이드

| 증상 / 에러 | 주요 원인 | 점검 및 해결 방법 |
| --- | --- | --- |
| **`E11000 duplicate key error`** | `unique` 인덱스 필드 중복 삽입/갱신 | 에러 메시지의 `keyPattern`, `keyValue` 확인. 멱등성 처리 또는 `upsert` 재검토 |
| **`MongoServerSelectionError` / 타임아웃** | 방화벽·보안그룹 차단, DNS/SRV 오류, Primary 선출 중 | 포트(`27017`), TLS 인증서, `replicaSet` 이름, `serverSelectionTimeoutMS` 점검 |
| **갑작스러운 CPU/I/O 100% 급등** | 인덱스 없는 쿼리(`COLLSCAN`) 또는 대량 정렬(`SORT` in memory) | `db.currentOp()`로 문제 쿼리 확인 → `explain()` 분석 후 ESR 인덱스 추가 |
| **`PlanExecutor error: Sort exceeded memory limit`** | 정렬 단계가 100MB 메모리 제한 초과 | 정렬 필드를 포함한 인덱스 추가(권장) 또는 파이프라인에 `{ allowDiskUse: true }` 적용 |
| **Secondary 복제 지연 지속 증가** | Oplog 쓰기량 과다, Secondary 디스크 IOPS 부족 | `rs.printSecondaryReplicationInfo()` 확인, 디스크 성능 증설 및 무거운 읽기 분리 |
| **WiredTiger `dirty` 캐시 급증 및 응답 지연** | 체크포인트 쓰기 병목, 디스크 처리량 한계 | `mongostat`으로 `dirty`/`flushes` 확인, SSD IOPS 증설 및 대량 배치 속도 조절 |
| **`ChangeStream` `invalidate` 또는 `ResumeToken not found`** | Oplog가 덮어씌워져 토큰 시점이 유실됨 | Oplog 보관 시간 확대, 워커 재시작 시 전체 재동기화(Full Resync) 절차 준비 |
| **트랜잭션 `WriteConflict`** | 동일 문서를 여러 트랜잭션이 동시에 수정 | `withTransaction()`으로 재시도, 트랜잭션 범위 축소 및 조건부 원자 연산으로 대체 |

---

## E. 추천 공식 학습 리소스

- **MongoDB 공식 문서**: <https://www.mongodb.com/docs/manual/>
- **MongoDB University (무료 실습 과정)**: <https://learn.mongodb.com/>
- **MongoDB Node.js / Python 드라이버 문서**: <https://www.mongodb.com/docs/drivers/>
- **MongoDB 릴리스 노트 (7.0 / 8.0)**: <https://www.mongodb.com/docs/manual/release-notes/>
- **Percona Monitoring and Management / `mongodb_exporter`**: <https://github.com/percona/mongodb_exporter>

[◀ 이전: 18장. 실전 이커머스 데이터 플랫폼 프로젝트](ch18-실전이커머스데이터플랫폼프로젝트.md) | [📖 목차](00-목차.md)
