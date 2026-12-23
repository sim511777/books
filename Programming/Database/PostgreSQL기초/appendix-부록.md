# 부록. PostgreSQL 실무 빠른 참조 가이드

[◀ 이전: 18장. 실전 성능 튜닝과 운영](ch18-실전성능튜닝과운영.md) | [📖 목차](00-목차.md)

---

실무에서 바로 찾아 쓸 수 있는 `psql` 메타 명령어 치트 시트, PostgreSQL 주요 데이터 타입과 연산자 빠른 참조, 자주 마주치는 오류 해결 가이드, 그리고 공식 참고 자료를 정리했습니다.

---

## A. `psql` 메타 명령어 치트 시트

`psql` 내부에서 백슬래시(`\`)로 시작하는 메타 명령어는 스키마 탐색과 디버깅 속도를 크게 높여 줍니다. 끝에 `+`를 붙이면 크기·설명 등 추가 정보를 보여 줍니다.

### A.1 연결 · 데이터베이스 · 스키마 탐색

| 명령어 | 설명 |
| --- | --- |
| `\l` / `\l+` | 데이터베이스 목록 및 크기/인코딩 조회 |
| `\c dbname [user]` | 다른 데이터베이스(또는 사용자)로 재접속 |
| `\dn` / `\dn+` | 스키마 목록 및 소유자/권한 조회 |
| `\dt` / `\dt+` | 현재 스키마(또는 `\dt *.*`) 테이블 목록 |
| `\d table_name` / `\d+` | 테이블 컬럼, 타입, 인덱스, 제약조건, RLS 정책 상세 |
| `\di` / `\di+` | 인덱스 목록 및 크기 |
| `\dv` / `\dm` | 뷰(`\dv`) 및 구체화된 뷰(`\dm`) 목록 |
| `\df` / `\df+` | 함수 및 프로시저 목록 |
| `\du` / `\du+` | 롤(Role) 목록 및 속성/멤버십 |
| `\dp table_name` | 테이블 권한(ACL) 조회 |
| `\dx` | 설치된 확장(Extension) 목록 |

### A.2 실행 · 출력 · 파일 · 생산성

| 명령어 | 설명 |
| --- | --- |
| `\timing` | 모든 쿼리의 실행 시간(ms) 표시 토글 |
| `\x` / `\x auto` | 확장 출력 모드(세로 보기) 토글 / 자동 전환 |
| `\e` | 외부 에디터(`$EDITOR`)로 직전 쿼리 편집 후 실행 |
| `\i file.sql` | 로컬 SQL 파일 실행 |
| `\o output.txt` | 쿼리 결과를 파일로 저장 (`\o`만 입력하면 해제) |
| `\copy tbl FROM 'a.csv' CSV HEADER` | 클라이언트 측 CSV 가져오기 (서버 권한 불필요) |
| `\watch 2` | 직전 쿼리를 2초마다 반복 실행 (실시간 모니터링용) |
| `\sf func_name` | 함수 정의 소스 코드 출력 |
| `\gexec` | 이전 쿼리 결과의 각 행을 SQL 문장으로 실행 |
| `\!` *cmd* | `psql`을 나가지 않고 OS 셸 명령 실행 |
| `\q` | `psql` 종료 |

```bash
# 자주 쓰는 psql 원라이너 팁
# 1) CSV 파일로 바로 내보내기
psql -U app_service -d app_db -c "\copy (SELECT * FROM orders LIMIT 100) TO 'orders.csv' CSV HEADER"

# 2) 환경 변수 없이 안전하게 연결 URI 사용
psql "postgresql://app_service@db.internal:5432/app_db?sslmode=verify-full"

# 3) 스크립트 실행 시 오류 발생하면 즉시 중단 + 단일 트랜잭션 실행
psql -v ON_ERROR_STOP=1 --single-transaction -f migration.sql -d app_db
```

---

## B. 주요 데이터 타입 및 연산자 빠른 참조

### B.1 자주 쓰는 PostgreSQL 데이터 타입

| 분류 | 타입 | 저장 크기 / 특징 | 실무 권장 팁 |
| --- | --- | --- | --- |
| **정수** | `SMALLINT` / `INTEGER` / `BIGINT` | 2 / 4 / 8 byte | PK는 확장성을 고려해 `BIGINT` 권장 |
| **자동 증가** | `BIGINT GENERATED ALWAYS AS IDENTITY` | SQL 표준 방식 | 신규 테이블에서는 `SERIAL`보다 `IDENTITY` 권장 |
| **고정 소수점** | `NUMERIC(p, s)` | 가변 정밀도 | 금액·정산·환율은 `FLOAT` 대신 반드시 `NUMERIC` |
| **문자열** | `TEXT`, `VARCHAR(n)` | 가변 길이 | 성능 차이 없음. 길이 제약이 꼭 필요할 때만 `VARCHAR(n)` |
| **불리언** | `BOOLEAN` | 1 byte | `true`/`false`/`null` |
| **날짜/시각** | `DATE`, `TIMESTAMPTZ` | 4 / 8 byte | 서버 타임존 혼선을 막기 위해 **`TIMESTAMPTZ`** 표준 권장 |
| **기간** | `INTERVAL` | 16 byte | `now() - interval '7 days'` |
| **UUID** | `UUID` | 16 byte | 기본 함수 `gen_random_uuid()` (PG 13+) 내장 |
| **JSON** | `JSONB` | 이진 저장, GIN 인덱스 지원 | 대부분의 경우 `JSON`보다 **`JSONB`** 사용 |
| **배열** | `TEXT[]`, `INTEGER[]` | 가변 배열 | 태그/권한 코드 등 소규모 목록에 유용 (GIN 인덱스 가능) |
| **네트워크** | `INET`, `CIDR` | IP/서브넷 전용 | `<<`, `>>=` 연산자로 서브넷 포함 여부 검사 |

### B.2 핵심 연산자 빠른 참조

```sql
-- 1) 타입 캐스팅 (PostgreSQL 단축 문법 ::)
SELECT '2026-12-23'::DATE, '123.45'::NUMERIC(10, 2);

-- 2) JSONB 주요 연산자
SELECT
    '{"user":{"name":"kim","roles":["admin","dev"]}}'::JSONB -> 'user' AS obj,         -- JSON 객체 반환
    '{"user":{"name":"kim"}}'::JSONB -> 'user' ->> 'name' AS name_text,                 -- TEXT 반환
    '{"a":1,"b":2}'::JSONB @> '{"a":1}'::JSONB AS contains,                             -- 포함 여부 (GIN 인덱스 활용)
    '{"a":1,"b":2}'::JSONB ? 'a' AS has_key,                                            -- 키 존재 여부
    '{"a":1,"b":2}'::JSONB || '{"c":3}'::JSONB AS merged,                               -- 병합
    '{"a":1,"b":2}'::JSONB - 'b' AS removed;                                            -- 키 삭제

-- 3) 배열(Array) 주요 연산자
SELECT
    ARRAY['pg','sql'] @> ARRAY['pg'] AS arr_contains,   -- 포함 여부
    ARRAY['pg','sql'] && ARRAY['sql','go'] AS overlaps, -- 교집합 존재 여부
    'pg' = ANY(ARRAY['pg','sql']) AS has_elem;          -- 원소 포함 검사

-- 4) 패턴 매칭 및 NULL 안전 비교
SELECT
    'PostgreSQL' ILIKE 'post%' AS ci_like,   -- 대소문자 무시 LIKE
    'abc123' ~ '^[a-z]+[0-9]+$' AS regex_ok, -- 정규식 매칭 (~* 대소문자 무시)
    NULL IS DISTINCT FROM 1 AS null_safe;    -- NULL 안전 비교 (true)
```

---

## C. 자주 마주치는 오류 및 트러블슈팅 가이드

| 오류 메시지 (요약) | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `FATAL: no pg_hba.conf entry for host ...` | 접속 IP, DB, 사용자, SSL 여부가 `pg_hba.conf` 규칙과 불일치 | `pg_hba.conf`에 규칙 추가 후 `SELECT pg_reload_conf();` 실행 및 `pg_hba_file_rules` 확인 |
| `FATAL: password authentication failed for user ...` | 비밀번호 오타 또는 `scram-sha-256`/`md5` 암호화 불일치 | `ALTER ROLE u WITH PASSWORD '...';` 재설정 및 `SHOW password_encryption;` 확인 |
| `FATAL: sorry, too many clients already` | `max_connections` 한도 초과 | `pg_stat_activity`에서 장기/`idle in transaction` 세션 정리, PgBouncer 도입 |
| `ERROR: permission denied for schema public` | PG 15+에서 기본 `public` 스키마 `CREATE` 권한 제거됨 | 마이그레이션/관리 계정에 `GRANT CREATE ON SCHEMA public TO role_admin;` 부여 |
| `ERROR: new row violates row-level security policy` | RLS가 활성화된 테이블에 `WITH CHECK` 조건을 만족하지 않는 행 삽입/수정 | `current_setting('app.current_tenant_id', true)` 설정 여부 확인 |
| `ERROR: deadlock detected` | 두 트랜잭션이 서로 다른 순서로 같은 행의 잠금 획득 시도 | 애플리케이션에서 잠금/갱신 순서를 PK 오름차순 등으로 일관되게 통일 후 재시도 로직 추가 |
| `ERROR: invalid input syntax for type ...` | 빈 문자열 `""`을 정수/날짜 타입으로 캐스팅하거나 형식 오류 | `NULLIF(val, '')::INTEGER` 패턴 사용 및 입력값 검증 |
| `PANIC: could not locate a valid checkpoint record` 또는 디스크 풀 | `pg_wal` 디렉터리 디스크 100% 사용 (`archive_command` 실패 또는 미사용 복제 슬롯) | 아카이브 오류 해결, 미사용 복제 슬롯 삭제(`pg_drop_replication_slot`), 디스크 확장 |

### 빠른 장애 진단 명령어

```bash
# 서비스 상태 및 최근 로그 확인 (Linux systemd 기준)
sudo systemctl status postgresql
sudo journalctl -u postgresql -n 50 --no-pager

# pg_hba.conf 문법 검증
psql -U postgres -c "SELECT * FROM pg_hba_file_rules WHERE error IS NOT NULL;"

# 현재 DB 및 테이블별 디스크 사용량 상위 10개
psql -U postgres -d app_db -c "
SELECT schemaname || '.' || relname AS table_name,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;"
```

---

## D. 참고 자료

### 공식 문서 및 도구
- **PostgreSQL 공식 매뉴얼**: [https://www.postgresql.org/docs/current/](https://www.postgresql.org/docs/current/) — 가장 정확하고 방대한 1차 레퍼런스
- **PostgreSQL 릴리스 노트**: [https://www.postgresql.org/docs/release/](https://www.postgresql.org/docs/release/) — 버전 업그레이드 전 호환성 변경 확인
- **PgBouncer 공식 문서**: [https://www.pgbouncer.org/config.html](https://www.pgbouncer.org/config.html) — 커넥션 풀러 파라미터 상세
- **pgBackRest 공식 문서**: [https://pgbackrest.org/](https://pgbackrest.org/) — 엔터프라이즈 백업·PITR 도구

### 성능 튜닝 및 학습 리소스
- **PGTune**: [https://pgtune.leopard.in.ua/](https://pgtune.leopard.in.ua/) — 서버 사양별 `postgresql.conf` 초기값 계산기
- **explain.depesz.com / Dalibo Explain**: `EXPLAIN (ANALYZE, BUFFERS)` 실행 계획 시각화 도구
- **PostgreSQL Wiki (Tuning Your PostgreSQL Server)**: [https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server](https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server)

---

[◀ 이전: 18장. 실전 성능 튜닝과 운영](ch18-실전성능튜닝과운영.md) | [📖 목차](00-목차.md)
