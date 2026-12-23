# 16장. 보안, 권한 관리, 행 수준 보안(RLS)

[◀ 이전: 15장. 함수, 트리거, 뷰](ch15-함수_트리거_뷰.md) | [📖 목차](00-목차.md) | [다음: 17장. 백업, 복구, 복제 ▶](ch17-백업_복구_복제.md)

---

데이터베이스 보안은 단순히 비밀번호를 복잡하게 설정하는 수준을 넘어, **인증(Authentication) → 권한 인가(Authorization) → 네트워크/전송 계층 암호화 → 데이터 행 단위 격리(RLS) → 애플리케이션 쿼리 보안**까지 여러 계층으로 방어선을 구축하는 **심층 방어(Defense in Depth)** 전략이 필요합니다.

이 장에서는 PostgreSQL의 롤(Role)과 권한 체계를 실무 관점에서 정리하고, `pg_hba.conf`와 SSL/TLS 설정, 멀티테넌트 SaaS 환경의 핵심 기능인 행 수준 보안(Row-Level Security, RLS), 그리고 SQL 인젝션 방어 기법까지 다룹니다.

---

## 16.1 롤(Role)과 권한(Privilege) 체계

PostgreSQL 8.1 이후에는 전통적인 `USER`와 `GROUP` 개념이 **롤(Role)** 하나로 통합되었습니다. 기술적으로 `CREATE USER`는 `LOGIN` 속성을 자동으로 부여하는 `CREATE ROLE`의 별칭일 뿐입니다.

### 16.1.1 롤의 주요 속성과 생성

실무에서는 슈퍼유저(`postgres`) 계정을 애플리케이션에서 절대 사용하지 않고, 목적별로 최소 권한을 가진 롤을 분리합니다.

```sql
-- 로그인 불가능한 권한 그룹 롤 (역할 정의용)
CREATE ROLE role_readonly NOLOGIN;
CREATE ROLE role_readwrite NOLOGIN;
CREATE ROLE role_admin NOLOGIN;

-- 로그인 가능한 실제 계정 롤
CREATE ROLE app_service WITH
    LOGIN
    PASSWORD 'Strong!RandomPassword#2026'
    CONNECTION LIMIT 50
    NOSUPERUSER
    NOCREATEDB
    NOCREATEROLE
    NOINHERIT;

-- 기존 계정 유효기간 및 속성 변경
ALTER ROLE app_service VALID UNTIL '2027-12-31';

-- 그룹 롤 멤버십 부여 (INHERIT 속성에 따라 SET ROLE 필요 여부 결정)
GRANT role_readwrite TO app_service;
```

> [!NOTE]
> `NOINHERIT`로 생성된 롤은 그룹 롤을 부여받더라도 자동으로 권한이 상속되지 않으며, 작업 시 명시적으로 `SET ROLE role_readwrite;`를 실행해야 합니다. 반면 일반적인 애플리케이션 서비스 계정은 편의를 위해 기본값인 `INHERIT`를 사용하는 경우가 많습니다.

PostgreSQL 14 이상에서는 자주 쓰이는 기본 제공 롤(Predefined Roles)을 활용하면 관리가 훨씬 간결해집니다.

| 기본 제공 롤 | 설명 |
| --- | --- |
| `pg_read_all_data` | 모든 테이블, 뷰, 시퀀스에 대한 `SELECT` 및 스키마 `USAGE` 권한 |
| `pg_write_all_data` | 모든 테이블에 대한 `INSERT`, `UPDATE`, `DELETE` 및 시퀀스 `USAGE` 권한 |
| `pg_monitor` | `pg_stat_*` 등 모니터링 뷰 및 설정 읽기 권한 묶음 |
| `pg_signal_backend` | 슈퍼유저가 아닌 세션의 쿼리 취소/종료 권한 |

### 16.1.2 데이터베이스 · 스키마 · 테이블 권한 부여

PostgreSQL 15부터는 보안 강화를 위해 기본 `public` 스키마에 대한 일반 사용자의 `CREATE` 권한이 기본적으로 제거되었습니다. 실무에서는 데이터베이스와 스키마 수준에서부터 명시적으로 권한을 제어하는 **최소 권한 원칙(Principle of Least Privilege)**을 지켜야 합니다.

```sql
-- 1) 데이터베이스 접속 권한 통제
REVOKE ALL ON DATABASE app_db FROM PUBLIC;
GRANT CONNECT ON DATABASE app_db TO role_readonly, role_readwrite, app_service;

-- 2) 스키마 권한 통제
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
GRANT USAGE ON SCHEMA public TO role_readonly, role_readwrite;
GRANT CREATE ON SCHEMA public TO role_admin;

-- 3) 기존 테이블 및 시퀀스 권한 부여
GRANT SELECT ON ALL TABLES IN SCHEMA public TO role_readonly;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO role_readwrite;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO role_readwrite;

-- 4) 향후 새로 생성될 객체에 대한 기본 권한(Default Privileges) 지정
--    주의: 테이블을 생성하는 소유자(여기서는 role_admin) 기준으로 설정해야 함
ALTER DEFAULT PRIVILEGES FOR ROLE role_admin IN SCHEMA public
    GRANT SELECT ON TABLES TO role_readonly;

ALTER DEFAULT PRIVILEGES FOR ROLE role_admin IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO role_readwrite;

ALTER DEFAULT PRIVILEGES FOR ROLE role_admin IN SCHEMA public
    GRANT USAGE, SELECT ON SEQUENCES TO role_readwrite;
```

### 16.1.3 권한 조회와 회수

현재 데이터베이스의 롤과 권한 상태는 `psql` 메타 명령어나 시스템 카탈로그로 즉시 점검할 수 있습니다.

```bash
psql -U postgres -d app_db -c "\du+"
psql -U postgres -d app_db -c "\dp public.*"
```

```text
                                   List of roles
   Role name    |                         Attributes                         | Member of
----------------+------------------------------------------------------------+------------------
 app_service    | No inheritance, 50 connections, Password valid until 2027- | {role_readwrite}
 postgres       | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 role_admin     | Cannot login                                               | {}
 role_readonly  | Cannot login                                               | {}
 role_readwrite | Cannot login                                               | {}
```

특정 테이블이나 컬럼 단위로 권한을 부여하거나 회수할 수도 있습니다.

```sql
-- 민감 컬럼(salary, ssn)을 제외한 컬럼 단위 SELECT 권한 부여
GRANT SELECT (id, name, department, hired_at) ON employees TO role_readonly;

-- 더 이상 사용하지 않는 권한 회수
REVOKE DELETE ON audit_logs FROM role_readwrite;
```

> [!WARNING]
> **실무 주의사항 — `ALTER DEFAULT PRIVILEGES` 함정**: `ALTER DEFAULT PRIVILEGES`는 해당 명령을 실행한 사용자(또는 `FOR ROLE`로 지정한 사용자)가 앞으로 생성하는 객체에만 적용됩니다. 마이그레이션 도구(Flyway, Liquibase 등)가 실행되는 계정과 다른 계정으로 `ALTER DEFAULT PRIVILEGES`를 실행하면 새로 만든 테이블에 권한이 자동으로 부여되지 않습니다.

---

## 16.2 클라이언트 인증 제어: `pg_hba.conf`

`pg_hba.conf`(**H**ost-**B**ased **A**uthentication)는 누가, 어느 호스트(IP/서브넷)에서, 어떤 데이터베이스로, 어떤 인증 방식을 통해 접속할 수 있는지 결정하는 방화벽 역할의 설정 파일입니다.

### 16.2.1 파일 위치와 규칙 평가 순서

파일 위치는 PostgreSQL 내부에서 바로 확인할 수 있습니다.

```sql
SHOW hba_file;
```

```text
              hba_file
-------------------------------------
 /etc/postgresql/16/main/pg_hba.conf
```

`pg_hba.conf`의 각 줄은 **위에서 아래로 순서대로 평가**되며, **처음 일치(Match)하는 규칙 하나만 적용**됩니다. 일치하는 규칙이 없거나 인증에 실패하면 더 아래 규칙을 확인하지 않고 즉시 접속을 거부합니다.

### 16.2.2 실무 권장 `pg_hba.conf` 예시

```ini
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# 1. 로컬 Unix 도메인 소켓: 슈퍼유저는 OS 계정(postgres)과 일치할 때만 허용
local   all             postgres                                peer
local   all             all                                     scram-sha-256

# 2. 모니터링 및 백업 계정: 내부 관리망에서만 제한 허용
hostssl postgres        monitor_user    10.0.10.0/24            scram-sha-256
hostssl replication     replicator      10.0.20.11/32           scram-sha-256

# 3. 애플리케이션 서버 대역: 반드시 SSL/TLS 암호화 연결 + SCRAM-SHA-256 인증
hostssl app_db          app_service     10.0.1.0/24             scram-sha-256

# 4. 개발/로컬 루프백 접속
host    app_db          all             127.0.0.1/32            scram-sha-256
host    app_db          all             ::1/128                 scram-sha-256

# 5. 평문(non-SSL) 원격 접속 명시적 차단
hostnossl all           all             0.0.0.0/0               reject
hostnossl all           all             ::/0                    reject
```

주요 인증 메서드(`METHOD`) 비교:

| 메서드 | 보안 수준 | 설명 및 권장 용도 |
| --- | --- | --- |
| `scram-sha-256` | 높음 | **현재 표준 권장**. Challenge-Response 기반 해시 인증으로 재전송 공격 방어 |
| `md5` | 낮음 (레거시) | 구버전 호환용. 신규 환경에서는 `scram-sha-256`으로 대체 권장 |
| `peer` | 높음 (로컬 전용) | OS 사용자명과 DB 롤명이 일치할 때 허용 (Unix 소켓 전용) |
| `cert` | 매우 높음 | 클라이언트 SSL 인증서의 CN(Common Name)으로 인증 (상호 TLS) |
| `trust` | 매우 위험 | 비밀번호 없이 통과. 로컬 격리 테스트 외에는 절대 사용 금지 |
| `reject` | 차단 | 일치하는 접속을 즉시 거부 |

`postgresql.conf`의 비밀번호 암호화 설정도 `scram-sha-256`으로 맞춰야 합니다.

```sql
SHOW password_encryption;
```

`pg_hba.conf`를 수정한 뒤에는 서버를 재시작하지 않고 설정만 리로드하면 됩니다.

```bash
# 방법 1: SQL로 리로드 (문법 오류가 있어도 확인 가능)
psql -U postgres -c "SELECT pg_reload_conf();"

# 방법 2: OS 명령어로 리로드
sudo systemctl reload postgresql

# 적용된 규칙과 문법 오류 여부 즉시 확인
psql -U postgres -c "SELECT line_number, type, database, user_name, address, auth_method, error FROM pg_hba_file_rules;"
```

---

## 16.3 SSL/TLS 전송 계층 암호화

`pg_hba.conf`에서 `hostssl`을 사용하더라도 서버에 SSL/TLS 인증서가 설정되어 있지 않으면 클라이언트가 암호화 연결을 맺을 수 없습니다.

### 16.3.1 인증서 준비와 `postgresql.conf` 설정

운영 환경에서는 사내 CA 또는 공인 인증 기관에서 발급한 인증서를 사용하고, 개발/검증 환경에서는 OpenSSL로 자체 서명(Self-signed) 인증서를 생성할 수 있습니다.

```bash
# 개발/테스트용 자체 서명 인증서 생성 (운영에서는 CA 서명 인증서 사용)
sudo openssl req -new -x509 -days 365 -nodes -text \
    -out /etc/postgresql/16/main/server.crt \
    -keyout /etc/postgresql/16/main/server.key \
    -subj "/CN=pg-prod-01.internal"

# 개인키 소유권 및 권한 엄격 제한 (PostgreSQL은 권한이 0600보다 넓으면 시작 거부)
sudo chown postgres:postgres /etc/postgresql/16/main/server.key /etc/postgresql/16/main/server.crt
sudo chmod 0600 /etc/postgresql/16/main/server.key
sudo chmod 0644 /etc/postgresql/16/main/server.crt
```

`postgresql.conf`에 SSL 관련 옵션을 추가하고 재시작(또는 일부 항목은 리로드)합니다.

```ini
# postgresql.conf
ssl = on
ssl_cert_file = '/etc/postgresql/16/main/server.crt'
ssl_key_file  = '/etc/postgresql/16/main/server.key'
ssl_min_protocol_version = 'TLSv1.2'
ssl_ciphers = 'HIGH:!aNULL:!MD5:!RC4'
# 상호 TLS(mTLS)를 사용할 경우 CA 인증서 지정
# ssl_ca_file = '/etc/postgresql/16/main/root.crt'
```

### 16.3.2 클라이언트 연결 검증

클라이언트는 `sslmode` 파라미터로 서버 검증 수준을 지정합니다.

| `sslmode` | 암호화 | 서버 인증서 검증 | 호스트명 일치 검증 | 권장 환경 |
| --- | --- | --- | --- | --- |
| `disable` | 안 함 | 안 함 | 안 함 | 로컬 격리 환경 |
| `require` | 함 | 안 함 | 안 함 | 최소 암호화 (MITM 방어 불완전) |
| `verify-ca` | 함 | 함 (CA 신뢰 여부) | 안 함 | 사내 프라이빗 IP 환경 |
| `verify-full` | 함 | 함 | 함 | **운영 환경 최종 권장** |

```bash
# verify-full 모드로 접속 및 현재 세션의 SSL 상태 확인
psql "host=pg-prod-01.internal port=5432 dbname=app_db user=app_service sslmode=verify-full sslrootcert=/etc/ssl/certs/internal-ca.crt" \
     -c "SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();"
```

```text
 ssl | version |         cipher
-----+---------+------------------------
 t   | TLSv1.3 | TLS_AES_256_GCM_SHA384
(1 row)
```

---

## 16.4 행 수준 보안(Row-Level Security, RLS)

**행 수준 보안(RLS)**은 같은 테이블에 접근하는 사용자라도 **조건(Policy)에 맞는 행만 조회하거나 변경**할 수 있도록 데이터베이스 엔진 수준에서 강제하는 기능입니다. 애플리케이션 코드에서 `WHERE tenant_id = ?` 조건을 실수로 누락하더라도 타 고객사 데이터가 유출되지 않도록 막아주는 멀티테넌트 SaaS 아키텍처의 핵심 안전장치입니다.

```mermaid
flowchart LR
    A["애플리케이션 요청<br/>(tenant_id = 101)"] --> B["SET LOCAL app.current_tenant_id = '101'"]
    B --> C["SELECT * FROM orders"]
    C --> D["PostgreSQL RLS 정책 평가<br/>USING (tenant_id = current_setting(...))"]
    D --> E["tenant_id = 101인 행만 반환"]
```

### 16.4.1 멀티테넌트 테이블 설계와 RLS 활성화

```sql
-- 테넌트별 주문 테이블
CREATE TABLE tenant_orders (
    order_id    BIGSERIAL PRIMARY KEY,
    tenant_id   INTEGER NOT NULL,
    customer_nm VARCHAR(100) NOT NULL,
    amount      NUMERIC(12, 2) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tenant_orders_tenant ON tenant_orders (tenant_id);

-- 샘플 데이터 입력 (슈퍼유저로 입력)
INSERT INTO tenant_orders (tenant_id, customer_nm, amount) VALUES
    (101, '김민수', 45000),
    (101, '이서연', 120000),
    (202, '박지훈', 88000),
    (202, '최유진', 32000);

-- 일반 애플리케이션 역할에 기본 테이블 권한 부여
GRANT SELECT, INSERT, UPDATE, DELETE ON tenant_orders TO app_service;
GRANT USAGE, SELECT ON SEQUENCE tenant_orders_order_id_seq TO app_service;

-- RLS 활성화 (활성화 직후 정책이 없으면 기본값은 "모든 행 접근 거부")
ALTER TABLE tenant_orders ENABLE ROW LEVEL SECURITY;

-- 테이블 소유자(Owner)에게도 RLS를 강제 적용하려면 FORCE 추가
ALTER TABLE tenant_orders FORCE ROW LEVEL SECURITY;
```

### 16.4.2 정책(Policy) 작성: `USING`과 `WITH CHECK`

RLS 정책의 두 핵심 절은 역할이 다릅니다.

- `USING (조건)`: 기존 행을 **조회(`SELECT`), 수정 대상 선정(`UPDATE`), 삭제(`DELETE`)**할 때 필터로 적용됩니다.
- `WITH CHECK (조건)`: 새로 **삽입(`INSERT`)하거나 수정된 결과(`UPDATE`)**가 해당 조건을 만족하는지 검증합니다.

```sql
-- SELECT / UPDATE / DELETE / INSERT 모두에 적용되는 테넌트 격리 정책
CREATE POLICY tenant_isolation_policy ON tenant_orders
    AS PERMISSIVE
    FOR ALL
    TO app_service
    USING (
        tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::INTEGER
    )
    WITH CHECK (
        tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::INTEGER
    );
```

`current_setting('app.current_tenant_id', true)`의 두 번째 인자 `true`는 세션 변수가 설정되지 않았을 때 예외를 던지는 대신 `NULL`을 반환하도록 합니다. `NULLIF(..., '')`와 함께 쓰면 세션 변수가 비어 있을 때 `tenant_id = NULL`이 되어 **어떠한 행도 노출되지 않는 안전한 기본값(Fail-Closed)**으로 동작합니다.

### 16.4.3 멀티테넌트 동작 검증

```sql
-- app_service 역할로 전환하여 테스트
SET ROLE app_service;

-- 1) 세션 변수를 설정하지 않은 상태 -> 0건 조회 (Fail-Closed)
SELECT * FROM tenant_orders;
```

```text
 order_id | tenant_id | customer_nm | amount | created_at
----------+-----------+-------------+--------+------------
(0 rows)
```

```sql
-- 2) 트랜잭션 내에서 테넌트 101 컨텍스트 지정 (PgBouncer 환경에서 안전한 SET LOCAL 사용)
BEGIN;
SELECT set_config('app.current_tenant_id', '101', true);

SELECT order_id, tenant_id, customer_nm, amount FROM tenant_orders;
```

```text
 order_id | tenant_id | customer_nm |  amount
----------+-----------+-------------+-----------
        1 |       101 | 김민수      |  45000.00
        2 |       101 | 이서연      | 120000.00
(2 rows)
```

```sql
-- 3) 타 테넌트(202) 데이터 삽입 시도 -> WITH CHECK 위반으로 차단됨
INSERT INTO tenant_orders (tenant_id, customer_nm, amount)
VALUES (202, '악의적사용자', 999999);
```

```text
ERROR:  new row violates row-level security policy for table "tenant_orders"
```

```sql
ROLLBACK;
RESET ROLE;
```

### 16.4.4 RLS 실무 운영 팁과 주의점

1. **커넥션 풀(PgBouncer)과 `SET LOCAL`**: 트랜잭션 풀링 모드에서는 `SET` 대신 반드시 `SET LOCAL` 또는 `set_config(..., is_local => true)`를 사용해야 트랜잭션 종료 시 테넌트 ID가 다음 요청으로 새어나가지 않습니다.
2. **슈퍼유저와 `BYPASSRLS`**: `SUPERUSER` 또는 `BYPASSRLS` 속성을 가진 롤은 RLS 정책을 무조건 우회합니다. 애플리케이션 계정은 절대 이 속성을 가지면 안 됩니다.
3. **인덱스 설계**: RLS 조건은 모든 쿼리에 자동으로 `AND`로 결합됩니다. 따라서 멀티테넌트 테이블의 복합 인덱스는 대부분 `(tenant_id, ...)` 순서로 선두 컬럼에 `tenant_id`를 두어야 성능이 유지됩니다.
4. **뷰(View)와 RLS**: PostgreSQL 15 이상에서는 뷰를 생성할 때 `WITH (security_invoker = true)` 옵션을 지정해야 뷰 소유자가 아닌 **호출자 권한 및 RLS 정책**이 정상 적용됩니다.

---

## 16.5 SQL 인젝션(SQL Injection) 방어

SQL 인젝션은 사용자 입력값이 SQL 문법 구조로 해석되어 의도하지 않은 쿼리가 실행되는 취약점입니다.

### 16.5.1 취약한 패턴 vs 안전한 파라미터 바인딩

문자열 연결로 동적 SQL을 조립하면 공격자가 입력값으로 `admin' OR '1'='1' --`를 전달했을 때 인증을 우회할 수 있습니다.

```sql
-- [취약한 예] PL/pgSQL 함수 내부의 단순 문자열 결합
CREATE OR REPLACE FUNCTION get_user_bad(p_username TEXT)
RETURNS TABLE(id INT, username TEXT) AS $$
BEGIN
    RETURN QUERY EXECUTE
        'SELECT id, username FROM users WHERE username = ''' || p_username || '''';
END;
$$ LANGUAGE plpgsql;

-- [안전한 예 1] EXECUTE ... USING 파라미터 바인딩 사용 (값 전달)
CREATE OR REPLACE FUNCTION get_user_safe(p_username TEXT)
RETURNS TABLE(id INT, username TEXT) AS $$
BEGIN
    RETURN QUERY EXECUTE
        'SELECT id, username FROM users WHERE username = $1'
    USING p_username;
END;
$$ LANGUAGE plpgsql;

-- [안전한 예 2] 테이블명/컬럼명 등 식별자는 format()의 %I 지정자로 안전하게 이스케이프
CREATE OR REPLACE FUNCTION count_rows_safe(p_table_name TEXT, p_status TEXT)
RETURNS BIGINT AS $$
DECLARE
    v_count BIGINT;
BEGIN
    EXECUTE format('SELECT count(*) FROM %I WHERE status = %L', p_table_name, p_status)
       INTO v_count;
    RETURN v_count;
END;
$$ LANGUAGE plpgsql;
```

> [!TIP]
> `format()` 함수의 핵심 포맷 지정자:
> - `%I`: **식별자(Identifier)** — 테이블명, 컬럼명 등을 안전하게 큰따옴표로 감싸고 내부 따옴표를 이스케이프합니다.
> - `%L`: **리터럴(Literal)** — 문자열 값 등을 안전하게 작은따옴표로 감싸고 `NULL`을 정확히 처리합니다.
> - `%s`: 단순 문자열 치환이므로 **사용자 입력에 절대 사용하면 안 됩니다**.

### 16.5.2 동적 정렬 컬럼 화이트리스트 검증

정렬 방향(`ASC`/`DESC`)이나 컬럼명은 파라미터 바인딩(`$1`)으로 대체할 수 없으므로 반드시 화이트리스트(`CASE` 또는 허용 목록 검사)를 거쳐야 합니다.

```sql
-- 허용된 컬럼만 허용하는 안전한 정렬 패턴
CREATE OR REPLACE FUNCTION list_orders_safe(
    p_sort_col TEXT,
    p_sort_dir TEXT
)
RETURNS TABLE(order_id BIGINT, amount NUMERIC, created_at TIMESTAMPTZ) AS $$
DECLARE
    v_col TEXT;
    v_dir TEXT;
BEGIN
    v_col := CASE p_sort_col
        WHEN 'order_id'   THEN 'order_id'
        WHEN 'amount'     THEN 'amount'
        WHEN 'created_at' THEN 'created_at'
        ELSE 'created_at'
    END;

    v_dir := CASE upper(p_sort_dir)
        WHEN 'ASC'  THEN 'ASC'
        WHEN 'DESC' THEN 'DESC'
        ELSE 'DESC'
    END;

    RETURN QUERY EXECUTE format(
        'SELECT order_id, amount, created_at FROM tenant_orders ORDER BY %I %s',
        v_col, v_dir
    );
END;
$$ LANGUAGE plpgsql;
```

---

## 16.6 요약

- PostgreSQL의 권한 관리는 통합된 **롤(Role)** 모델을 사용하며, 그룹 롤(`NOLOGIN`)과 로그인 롤을 분리해 최소 권한 원칙을 적용합니다.
- `pg_hba.conf`는 위에서 아래로 첫 일치 규칙만 적용되며, 운영 환경에서는 `hostssl` + `scram-sha-256` 조합과 `hostnossl ... reject` 차단이 표준입니다.
- SSL/TLS는 서버 인증서 설정(`ssl = on`, `TLSv1.2` 이상)과 클라이언트의 `sslmode=verify-full` 설정이 모두 갖춰져야 중간자 공격(MITM)을 완전히 방어할 수 있습니다.
- 행 수준 보안(RLS)은 멀티테넌트 SaaS에서 데이터 격리를 DB 엔진 수준으로 강제하며, `USING`(조회/대상 선정)과 `WITH CHECK`(삽입/수정 검증)를 함께 정의해야 합니다.
- SQL 인젝션을 막기 위해 값은 항상 파라미터 바인딩(`$1`, `USING`) 또는 `%L`을 사용하고, 동적 식별자는 `%I`와 화이트리스트 검증으로 제한해야 합니다.

---

## 16.7 연습문제

1. **역할 분리 실습**: `analytics_ro` 그룹 롤(`NOLOGIN`)과 `bi_user` 로그인 롤(`LOGIN`)을 생성하고, `public` 스키마의 모든 기존 테이블 및 앞으로 `postgres` 계정이 생성할 테이블에 대해 `SELECT` 권한만 갖도록 설정해 보세요. `bi_user`로 접속해 `INSERT`가 거부되는지 확인합니다.
2. **`pg_hba.conf` 규칙 점검**: 특정 애플리케이션 서버 IP(`10.0.5.20/32`)에서만 `app_db`로 `app_service` 계정이 SSL + SCRAM-SHA-256으로 접속 가능하고, 그 외 비암호화 원격 접속은 차단되도록 `pg_hba.conf` 규칙을 작성해 보세요. `pg_hba_file_rules` 뷰로 오류가 없는지 검증합니다.
3. **RLS 멀티테넌트 정책 확장**: 본문의 `tenant_orders` 테이블에 대해 "일반 테넌트 사용자는 자신의 데이터만 조회·수정할 수 있고, `tenant_role = 'auditor'` 세션 변수가 설정된 감사 계정은 모든 테넌트 데이터를 **읽기 전용**으로 조회할 수 있는" RLS 정책을 설계해 보세요.
4. **안전한 동적 SQL 작성**: `p_table`, `p_column`, `p_value` 세 인자를 받아 특정 컬럼 값이 `p_value`와 일치하는 행 개수를 반환하는 PL/pgSQL 함수를 `format()`과 화이트리스트 검증을 적용해 작성하고, `' OR 1=1 --` 입력값으로도 안전하게 동작하는지 테스트해 보세요.

---

[◀ 이전: 15장. 함수, 트리거, 뷰](ch15-함수_트리거_뷰.md) | [📖 목차](00-목차.md) | [다음: 17장. 백업, 복구, 복제 ▶](ch17-백업_복구_복제.md)
