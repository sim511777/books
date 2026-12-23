# 1장. PostgreSQL 소개와 아키텍처

[📖 목차](00-목차.md) | [다음: 2장. 설치와 psql 기초 ▶](ch02-설치와psql기초.md)

---

PostgreSQL은 "세계에서 가장 발전된 오픈소스 관계형 데이터베이스"라는 슬로건처럼, ANSI/ISO SQL 표준 준수율과 확장성, 트랜잭션 안정성 면에서 오랫동안 업계 표준으로 자리 잡아 왔습니다. 이 장에서는 PostgreSQL이 MySQL 등 다른 RDBMS와 구조적으로 어떻게 다른지 살펴보고, 쿼리 하나가 클라이언트를 떠나 디스크에 영구 기록되기까지의 전체 아키텍처를 이해합니다.

## 1.1 왜 PostgreSQL인가?

PostgreSQL은 단순한 CRUD 저장소를 넘어 복합적인 실무 요구사항을 하나의 엔진 안에서 깔끔하게 해결할 수 있게 해줍니다.

- **객체-관계형(ORDBMS) 확장성**: 사용자 정의 데이터 타입, 연산자, 함수, 인덱스 접근 방식(GIN, GiST, BRIN 등)을 확장(Extension) 형태로 추가할 수 있습니다. `PostGIS`(공간 데이터), `pgvector`(AI 벡터 검색), `pg_trgm`(유사 문자열 검색), `TimescaleDB`(시계열 데이터)가 대표적입니다.
- **엄격한 표준 준수와 데이터 무결성**: 트랜잭션 안에서 `CREATE TABLE`, `ALTER TABLE` 같은 DDL도 롤백할 수 있습니다. `CHECK`, `EXCLUSION`, 부분 고유 인덱스(Partial Unique Index) 등 정교한 제약조건으로 애플리케이션 버그가 잘못된 데이터를 남기는 것을 원천 차단합니다.
- **관계형 + 비정형 데이터 하이브리드**: `JSONB` 타입과 GIN 인덱스를 조합하면 정형 스키마의 안정성과 문서형 DB의 유연성을 동시에 얻을 수 있습니다.
- **성숙한 MVCC와 동시성**: 읽기가 쓰기를 막지 않고 쓰기도 읽기를 막지 않는 MVCC(Multi-Version Concurrency Control) 모델을 기본으로 채택하여 높은 동시 처리량을 제공합니다.

### MySQL(InnoDB)과 PostgreSQL의 주요 차이

| 구분 | PostgreSQL 16/17 | MySQL 8.x (InnoDB) |
| :--- | :--- | :--- |
| 동시성 실행 모델 | **프로세스 기반** (연결당 OS 프로세스 1개 `fork`) | 스레드 기반 (연결당 스레드 1개) |
| 기본 테이블 저장 구조 | **Heap 테이블** (삽입 순서, PK는 별도 B-Tree) | 클러스터드 인덱스 (PK 순서로 물리 저장) |
| MVCC 구현 | 동일 Heap 페이지에 행 버전(Tuple) 추가, `VACUUM` 회수 | 별도 Undo Log에 이전 버전 저장 |
| DDL 트랜잭션 | 지원 (`BEGIN; ALTER ...; ROLLBACK;` 가능) | 대부분 암묵적 커밋 발생 |
| 대소문자/문자열 비교 | 기본 **대소문자 구분**(collation 기반) | 기본 콜레이션이 대소문자 미구분(`_ci`)인 경우 많음 |
| 커넥션 비용 | 프로세스 생성 비용이 커서 **PgBouncer** 권장 | 상대적으로 가벼우나 고부하 시 풀링 권장 |

## 1.2 PostgreSQL 전체 아키텍처

![PostgreSQL 아키텍처](images/ch01-pg-architecture.svg)

PostgreSQL 인스턴스는 크게 **프로세스 영역**, **공유 메모리 영역**, **로컬 메모리 영역**, **디스크 저장소(`PGDATA`)** 네 부분으로 나뉩니다.

### 1. 프로세스 계층

1. **Postmaster (메인 서버 프로세스)**
   - PostgreSQL이 시작될 때 가장 먼저 뜨는 부모 프로세스입니다.
   - 기본 포트 `5432`에서 TCP/IP 또는 Unix 도메인 소켓 연결을 기다리며, 클라이언트 접속이 들어오면 인증을 거친 뒤 전용 **Backend Process**를 `fork()`합니다.
   - 자식 프로세스 장애 시 전체 인스턴스를 보호하고 복구(Crash Recovery) 절차를 조율합니다.

2. **Backend Process (클라이언트 세션 프로세스)**
   - 연결된 클라이언트 1개당 1개의 Backend 프로세스가 배정되어 파싱 → 재작성(Rewrite) → 플래닝(Optimize) → 실행(Execute)을 전담합니다.
   - **실무 주의점**: 동시 연결 수가 1,000개를 넘어가면 OS 프로세스 컨텍스트 스위칭과 메모리 사용량이 급증합니다. 따라서 웹 서버 앞단에 **PgBouncer** 같은 커넥션 풀러를 두는 것이 정석입니다.

3. **백그라운드 유틸리티 프로세스**
   - **Checkpointer**: 일정 주기 또는 WAL 누적량에 따라 Shared Buffers의 변경된(Dirty) 페이지를 데이터 파일로 일괄 플러시하고 체크포인트 레코드를 남깁니다.
   - **Background Writer (BgWriter)**: 체크포인트 시점의 I/O 스파이크를 완화하기 위해 평소에도 Dirty 페이지를 조금씩 디스크에 내려 씁니다.
   - **WAL Writer**: `WAL Buffers`에 쌓인 변경 로그를 `pg_wal/` 디스크 파일로 주기적으로 플러시합니다.
   - **Autovacuum Launcher / Worker**: `UPDATE`/`DELETE`로 남겨진 죽은 행(Dead Tuple)을 정리하고, 옵티마이저 통계(`ANALYZE`)를 갱신하며, 트랜잭션 ID(XID) 랩어라운드를 방지합니다.
   - **Archiver / Replication Sender·Receiver**: WAL 아카이브 복사(PITR) 및 스트리밍 복제를 담당합니다.

### 2. 메모리 계층

- **Shared Memory (모든 프로세스가 공유)**
  - `shared_buffers`: 디스크의 8KB 데이터·인덱스 페이지를 캐시하는 핵심 영역입니다. 일반적으로 전체 RAM의 25% 수준으로 시작합니다. PostgreSQL은 OS 페이지 캐시도 함께 활용(이중 버퍼링)합니다.
  - `wal_buffers`: WAL 레코드를 디스크에 순차 쓰기 전에 잠시 모아두는 버퍼입니다.
  - `Lock Space` / `CLOG (pg_xact)` / `Catalog Cache`: 테이블·행 락 정보, 트랜잭션 커밋/롤백 상태, 시스템 카탈로그 메타데이터를 공유합니다.
- **Local Memory (Backend 프로세스별 독립 할당)**
  - `work_mem`: `ORDER BY`, `DISTINCT`, `Hash Join` 같은 연산이 디스크 임시 파일을 쓰지 않고 메모리에서 수행되도록 하는 **연산 단위** 메모리입니다. 한 쿼리에 여러 정렬/해시 노드가 있으면 배수로 사용될 수 있으므로 보수적으로 설정해야 합니다.
  - `maintenance_work_mem`: `VACUUM`, `CREATE INDEX`, `ALTER TABLE ... ADD FOREIGN KEY` 같은 유지보수 작업용 메모리입니다.

### 3. 디스크 저장소 (`PGDATA`)와 WAL 원칙

- **`base/`**: 데이터베이스별 디렉터리 아래에 실제 테이블(Heap), 인덱스, TOAST 파일이 저장됩니다. 모든 파일은 **8KB 페이지(블록)** 단위이며, 단일 파일이 1GB를 넘으면 `.1`, `.2` 같은 세그먼트로 자동 분할됩니다.
- **`pg_wal/`**: 데이터베이스 변경 내역이 기록되는 WAL(Write-Ahead Log) 세그먼트(기본 16MB)입니다.
- **WAL 핵심 원칙**: PostgreSQL은 `COMMIT` 시 데이터 파일(`base/`)에 랜덤 I/O로 즉시 덮어쓰지 않습니다. 대신 **변경 로그(WAL)만 순차 I/O로 디스크에 먼저 기록(`fsync`)**하면 커밋을 완료된 것으로 간주합니다. 덕분에 장애가 나더라도 마지막 체크포인트 이후의 WAL을 재실행(REDO)하여 데이터를 손실 없이 복구할 수 있습니다.

## 1.3 SQL 쿼리 실행 파이프라인

클라이언트가 보낸 SQL 문자열 하나는 Backend 프로세스 내부에서 다음 5단계를 거칩니다.

1. **Parser**: SQL 문법을 검사하고 파스 트리(Parse Tree)를 생성합니다.
2. **Analyzer / Rewrite**: 시스템 카탈로그를 조회해 테이블·컬럼 존재 여부와 타입을 검증하고, 뷰(View)나 룰(Rule)을 확장합니다.
3. **Planner / Optimizer**: 통계 정보(`pg_statistic`)를 바탕으로 비용(Cost)이 가장 낮은 실행 계획(Seq Scan, Index Scan, Hash Join 등)을 선택합니다.
4. **Executor**: 실행 계획 트리를 따라 Shared Buffers 또는 디스크에서 페이지를 읽고 필터링·집계·정렬·수정을 수행합니다.
5. **WAL & Return**: 변경 작업이면 WAL 버퍼에 기록하고 `COMMIT` 시 `fsync`한 뒤 결과를 클라이언트에 반환합니다.

## 1.4 실습: 아키텍처 내부 상태 확인하기

실제 실행 중인 PostgreSQL 인스턴스(2장에서 설치 예정)에서 프로세스, 버전, 주요 메모리 설정, `PGDATA` 경로를 바로 조회해 볼 수 있습니다.

```sql
-- PostgreSQL 버전 확인
SELECT version();

-- 현재 실행 중인 백엔드 및 유틸리티 프로세스 확인
SELECT pid, backend_type, state, application_name
FROM pg_stat_activity
ORDER BY backend_type, pid;

-- 주요 메모리 및 저장소 경로 확인
SELECT name, setting, unit, context
FROM pg_settings
WHERE name IN (
    'shared_buffers',
    'wal_buffers',
    'work_mem',
    'maintenance_work_mem',
    'max_connections',
    'data_directory'
)
ORDER BY name;
```

**예상 출력:**

```text
         name         |         setting          | unit |  context
----------------------+--------------------------+------+------------
 data_directory       | /var/lib/postgresql/data |      | postmaster
 maintenance_work_mem | 65536                    | kB   | user
 max_connections      | 100                      |      | postmaster
 shared_buffers       | 16384                    | 8kB  | postmaster
 wal_buffers          | 512                      | 8kB  | postmaster
 work_mem             | 4096                     | kB   | user
(6 rows)
```

위 출력에서 `shared_buffers = 16384`이고 단위가 `8kB`이므로 `16384 × 8KB = 128MB`(기본값)임을 알 수 있습니다. `context` 컬럼이 `postmaster`인 항목은 설정 변경 후 **서버 재시작**이 필요하며, `user`인 항목은 현재 세션에서 `SET work_mem = '32MB';`처럼 즉시 바꿀 수 있습니다.

## 1.5 PostgreSQL 16 / 17에서 주목할 개선 사항

- **논리 복제 및 운영 편의**: Standby 서버에서의 논리 복제 지원(16), 논리 복제 슬롯 장애 조치(Failover) 지원(17)
- **VACUUM 메모리 효율화**: TidStore 도입으로 `VACUUM` 메모리 사용량 대폭 절감 및 성능 향상(17)
- **SQL 표준 기능 강화**: `MERGE ... RETURNING` 및 `JSON_TABLE()` 지원(17), `pg_stat_io` 뷰를 통한 세밀한 I/O 모니터링(16)
- **증분 백업(Incremental Backup)**: `pg_basebackup --incremental`과 `pg_combinebackup` 공식 지원(17)

## 요약

- PostgreSQL은 연결당 OS 프로세스를 생성하는 **프로세스 기반 아키텍처**이므로 고부하 환경에서는 커넥션 풀러(PgBouncer)가 필수입니다.
- **Shared Buffers**(8KB 페이지 캐시)와 **WAL**(순차 쓰기 선행 로그) 덕분에 높은 내구성과 성능을 동시에 달성합니다.
- 모든 `UPDATE`/`DELETE`는 MVCC를 위해 기존 행을 보존하고 새 버전을 추가하며, 정리는 `Autovacuum`이 담당합니다.
- `pg_stat_activity`와 `pg_settings`로 서버 내부 프로세스와 메모리 구성을 실시간으로 확인할 수 있습니다.

## 연습문제

1. PostgreSQL이 MySQL과 달리 커넥션 수가 많을 때 상대적으로 더 큰 오버헤드를 겪는 이유를 프로세스 모델 관점에서 설명해 보세요.
2. `COMMIT` 시 변경된 8KB 데이터 페이지를 즉시 `base/`에 쓰지 않고 `pg_wal/`에 먼저 기록하는 이유를 I/O 특성과 장애 복구 측면에서 정리해 보세요.
3. `work_mem`을 무턱대고 `512MB`처럼 크게 설정했을 때 `max_connections = 200`인 서버에서 발생할 수 있는 위험을 설명해 보세요.
4. `pg_settings`의 `context` 값이 `postmaster`인 설정과 `user`인 설정의 차이점을 말하고, 각각을 하나씩 골라 보세요.

---

[📖 목차](00-목차.md) | [다음: 2장. 설치와 psql 기초 ▶](ch02-설치와psql기초.md)
