# 6장. NULL 처리와 내장 함수

📖 [◀ 이전: 5장. SELECT 조회, 필터링과 정렬](ch05-SELECT조회필터링과정렬.md) | [목차](00-목차.md) | [다음: 7장. 집계 함수와 GROUP BY / HAVING ▶](ch07-집계함수와GROUPBY.md)

---

실무 데이터는 언제나 완벽하게 채워져 있지 않습니다. 아직 정해지지 않은 보너스, 입력하지 않은 이메일, 아직 부서가 배정되지 않은 신입 직원처럼 **값이 존재하지 않거나 알 수 없는 상태**를 SQL에서는 `NULL`로 표현합니다. `NULL`을 제대로 이해하지 못하면 조건문이 조용히 잘못된 결과를 돌려주거나 계산식이 통째로 사라지는 버그를 겪게 됩니다.

이 장에서는 SQL의 `NULL`과 **3값 논리**, 조건 분기식 `CASE`, 그리고 실무에서 가장 자주 사용하는 문자열·숫자·날짜·형 변환 내장 함수를 익힙니다.

## 6.1 NULL이란 무엇인가

`NULL`은 숫자 `0`도 아니고, 빈 문자열 `''`도 아니며, 공백 `' '`도 아닙니다. **"알 수 없음(Unknown)" 또는 "값이 없음(Missing)"**을 나타내는 특별한 표식입니다.

```sql
-- 5장의 employees 테이블에서 보너스나 이메일이 없는 직원 확인
SELECT name, salary, bonus, email
FROM employees
WHERE bonus IS NULL
   OR email IS NULL;
```

| name | salary | bonus | email |
| :--- | ---: | ---: | :--- |
| 박지우 | 5800 | NULL | jiwoo@company.kr |
| 정하은 | 5100 | 300 | NULL |
| 한지훈 | 3200 | NULL | NULL |

### NULL 전파(Propagation)

`NULL`이 포함된 대부분의 산술 연산과 문자열 연결의 결과는 `NULL`입니다. "알 수 없는 값 + 5000"의 결과 역시 알 수 없기 때문입니다.

```sql
SELECT name, salary, bonus, salary + bonus AS total_comp
FROM employees;
```

| name | salary | bonus | total_comp |
| :--- | ---: | ---: | ---: |
| 김서연 | 9500 | 1500 | 11000 |
| 이민준 | 6200 | 600 | 6800 |
| 박지우 | 5800 | NULL | **NULL** |
| 한지훈 | 3200 | NULL | **NULL** |

박지우와 한지훈의 연봉이 엄연히 `5800`, `3200`인데도 `bonus`가 `NULL`이라는 이유로 `total_comp`가 `NULL`이 되어 버렸습니다. 이런 상황을 막아 주는 함수가 곧 배울 `COALESCE`입니다.

## 6.2 3값 논리(Three-Valued Logic)

일반 프로그래밍 언어의 불리언(Boolean) 논리는 `TRUE`와 `FALSE` 두 가지만 있지만, SQL은 **`TRUE`, `FALSE`, `UNKNOWN`** 세 가지 진리값을 가집니다.

`NULL`을 `=`, `<>`, `<`, `>`로 비교하면 결과는 `TRUE`도 `FALSE`도 아닌 **`UNKNOWN`**이 됩니다. 그리고 `WHERE` 절은 결과가 오직 **`TRUE`**인 행만 반환합니다.

```sql
-- 잘못된 쿼리: 결과가 항상 0행!
SELECT name, bonus
FROM employees
WHERE bonus = NULL;

-- 올바른 쿼리: IS NULL / IS NOT NULL 사용
SELECT name, bonus
FROM employees
WHERE bonus IS NULL;
```

3값 논리의 진리표를 한눈에 정리해 두면 복잡한 `WHERE` 조건을 디버깅할 때 큰 도움이 됩니다.

| 표현식 | `A = TRUE` | `A = FALSE` | `A = UNKNOWN` |
| :--- | :--- | :--- | :--- |
| `NOT A` | `FALSE` | `TRUE` | `UNKNOWN` |
| `A AND TRUE` | `TRUE` | `FALSE` | `UNKNOWN` |
| `A AND FALSE` | `FALSE` | `FALSE` | `FALSE` |
| `A OR TRUE` | `TRUE` | `TRUE` | `TRUE` |
| `A OR FALSE` | `TRUE` | `FALSE` | `UNKNOWN` |

### 악명 높은 NOT IN + NULL 함정

`WHERE dept_id NOT IN (10, NULL)`은 내부적으로 다음과 같이 풀립니다.

```sql
WHERE dept_id <> 10 AND dept_id <> NULL
```

어떤 `dept_id`에 대해서도 `dept_id <> NULL`은 `UNKNOWN`입니다. `TRUE AND UNKNOWN`은 `UNKNOWN`, `FALSE AND UNKNOWN`은 `FALSE`이므로 **단 한 행도 `TRUE`가 되지 않아 결과가 항상 0행**이 됩니다.

이 함정은 10장 서브쿼리에서 `WHERE emp_id NOT IN (SELECT manager_id FROM employees)`를 쓸 때 특히 자주 터집니다. `employees.manager_id`에 `NULL`이 하나라도 있으면 결과가 텅 비어 버립니다. 실무에서는 다음 중 하나로 해결합니다.

- 서브쿼리에 `WHERE manager_id IS NOT NULL`을 추가한다.
- **`NOT EXISTS`**를 사용한다(10장에서 자세히 학습).

## 6.3 NULL 처리 핵심 함수

### COALESCE: 첫 번째 NULL이 아닌 값 반환

표준 SQL 함수인 `COALESCE(a, b, c, ...)`는 인자를 왼쪽부터 순서대로 검사해 **처음으로 `NULL`이 아닌 값**을 반환합니다. 모든 인자가 `NULL`이면 `NULL`을 반환합니다.

```sql
SELECT
    name,
    salary,
    COALESCE(bonus, 0) AS bonus_or_zero,
    salary + COALESCE(bonus, 0) AS total_comp,
    COALESCE(email, '미등록') AS email_display
FROM employees;
```

| name | salary | bonus_or_zero | total_comp | email_display |
| :--- | ---: | ---: | ---: | :--- |
| 김서연 | 9500 | 1500 | 11000 | seoyeon@company.kr |
| 박지우 | 5800 | 0 | 5800 | jiwoo@company.kr |
| 정하은 | 5100 | 300 | 5400 | 미등록 |
| 한지훈 | 3200 | 0 | 3200 | 미등록 |

> **참고**: SQLite와 MySQL은 `IFNULL(a, b)`를, Oracle은 `NVL(a, b)`를, SQL Server는 `ISNULL(a, b)`를 지원하지만 **표준 SQL인 `COALESCE`**를 쓰면 모든 DBMS에서 동일하게 동작하고 인자도 3개 이상 넘길 수 있습니다.

### NULLIF: 두 값이 같으면 NULL 반환

`NULLIF(a, b)`는 `a = b`이면 `NULL`을, 다르면 `a`를 반환합니다. **0으로 나누기(Division by Zero) 오류**를 안전하게 피하거나 빈 문자열 `''`을 `NULL`로 정규화할 때 매우 유용합니다.

```sql
-- bonus가 0일 때 0으로 나누기 오류 방지
SELECT
    name,
    salary / NULLIF(bonus, 0) AS salary_to_bonus_ratio
FROM employees;
```

```sql
-- 빈 문자열을 NULL로 치환한 뒤 기본값 적용
SELECT COALESCE(NULLIF(TRIM(email), ''), '미등록') AS clean_email
FROM employees;
```

### NULL 안전 비교: IS [NOT] DISTINCT FROM

`NULL`을 "값처럼" 비교해 `NULL`과 `NULL`을 같다고 취급하고 싶다면 PostgreSQL과 최신 SQLite(3.39+)에서 `IS NOT DISTINCT FROM`을 사용합니다(MySQL은 `<=>`).

```sql
-- bonus가 NULL인 행도 포함해서 비교할 때
SELECT name, bonus
FROM employees
WHERE bonus IS DISTINCT FROM 1500;
```

## 6.4 조건 분기: CASE 표현식

SQL에서 `if / else`에 해당하는 표현식이 `CASE`입니다. **검색형(Searched) CASE**는 각 `WHEN` 절에 자유로운 조건식을 쓸 수 있어 가장 많이 활용됩니다.

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 7000 THEN '고연봉'
        WHEN salary >= 5000 THEN '중연봉'
        ELSE '초급'
    END AS salary_band
FROM employees
ORDER BY salary DESC;
```

| name | salary | salary_band |
| :--- | ---: | :--- |
| 김서연 | 9500 | 고연봉 |
| 최도윤 | 7400 | 고연봉 |
| 강현우 | 7100 | 고연봉 |
| 이민준 | 6200 | 중연봉 |
| 박지우 | 5800 | 중연봉 |
| 정하은 | 5100 | 중연봉 |
| 윤서아 | 4800 | 초급 |
| 한지훈 | 3200 | 초급 |

특정 컬럼 값을 여러 상수와 단순 비교할 때는 **단순형(Simple) CASE**를 쓸 수 있습니다.

```sql
SELECT
    name,
    CASE dept_id
        WHEN 10 THEN '기술본부'
        WHEN 20 THEN '전략본부'
        WHEN 30 THEN '사업본부'
        ELSE '미배정'
    END AS division
FROM employees;
```

> **주의**: 단순형 `CASE dept_id WHEN NULL THEN ...`은 `dept_id = NULL`로 평가되므로 절대 일치하지 않습니다. `NULL`을 분기하려면 반드시 `CASE WHEN dept_id IS NULL THEN ...` 형태의 검색형 `CASE`를 사용해야 합니다.

`ELSE` 절을 생략하고 어떤 `WHEN` 조건에도 맞지 않으면 `CASE` 표현식은 `NULL`을 반환합니다. 의도치 않은 `NULL`을 막으려면 항상 `ELSE`를 명시하세요.

## 6.5 문자열 함수

실무에서 데이터를 정제하거나 화면 표시용 문자열을 만들 때 자주 쓰는 함수들입니다.

| 기능 | 표준 / PostgreSQL | SQLite | 예시 |
| :--- | :--- | :--- | :--- |
| 문자열 연결 | `a \|\| b`, `CONCAT(a, b)` | `a \|\| b` | `'김' \|\| '서연'` → `'김서연'` |
| 길이(문자 수) | `CHAR_LENGTH(s)` / `LENGTH(s)` | `LENGTH(s)` | `LENGTH('SQL기초')` → `5` |
| 대·소문자 변환 | `UPPER(s)`, `LOWER(s)` | `UPPER(s)`, `LOWER(s)` | `LOWER('AbC')` → `'abc'` |
| 양쪽 공백 제거 | `TRIM(s)` | `TRIM(s)` | `TRIM('  hi  ')` → `'hi'` |
| 부분 문자열 | `SUBSTRING(s FROM 1 FOR 3)` | `SUBSTR(s, 1, 3)` | `'abcdef'` → `'abc'` |
| 문자열 치환 | `REPLACE(s, old, new)` | `REPLACE(s, old, new)` | `REPLACE('a-b', '-', '_')` |
| 부분 문자열 위치 | `POSITION('@' IN s)` | `INSTR(s, '@')` | `'a@b.kr'` → `2` |

> **참고**: SQL의 문자열 인덱스는 대부분 프로그래밍 언어와 달리 **`0`이 아니라 `1`부터 시작**합니다.

이메일에서 도메인 부분만 추출하거나 직원의 표시 라벨을 만들어 봅시다.

```sql
-- PostgreSQL 기준 예제
SELECT
    name,
    name || ' (' || job_title || ')' AS display_label,
    UPPER(COALESCE(email, '')) AS upper_email,
    REPLACE(job_title, '개발자', '엔지니어') AS updated_title
FROM employees;
```

```sql
-- SQLite: INSTR와 SUBSTR로 이메일 도메인 추출
SELECT
    name,
    email,
    SUBSTR(email, INSTR(email, '@') + 1) AS domain
FROM employees
WHERE email IS NOT NULL;
```

| name | email | domain |
| :--- | :--- | :--- |
| 김서연 | seoyeon@company.kr | company.kr |
| 이민준 | minjun@company.kr | company.kr |

PostgreSQL에서는 `SPLIT_PART(email, '@', 2)`를 쓰면 훨씬 간결합니다.

## 6.6 숫자 함수

| 함수 | 설명 | 예시 |
| :--- | :--- | :--- |
| `ABS(x)` | 절댓값 | `ABS(-15)` → `15` |
| `ROUND(x, d)` | 소수점 `d`자리까지 반올림 | `ROUND(12.345, 2)` → `12.35` |
| `CEIL(x)` / `CEILING(x)` | 올림 | `CEIL(12.1)` → `13` |
| `FLOOR(x)` | 내림 | `FLOOR(12.9)` → `12` |
| `MOD(a, b)` 또는 `a % b` | 나머지 | `MOD(10, 3)` → `1` |

```sql
SELECT
    name,
    salary,
    ROUND(salary / 12.0, 1) AS monthly_salary,
    ROUND(salary * 1.075, 0) AS next_year_salary
FROM employees
LIMIT 4;
```

| name | salary | monthly_salary | next_year_salary |
| :--- | ---: | ---: | ---: |
| 김서연 | 9500 | 791.7 | 10213 |
| 이민준 | 6200 | 516.7 | 6665 |
| 박지우 | 5800 | 483.3 | 6235 |
| 최도윤 | 7400 | 616.7 | 7955 |

> **참고**: `ROUND`의 반올림 규칙은 DBMS나 자료형(부동소수점 `FLOAT` vs 고정소수점 `NUMERIC`)에 따라 0.5 경계에서 은행가 반올림(Round half to even)을 쓸 수 있습니다. 금액 계산에는 반드시 **`NUMERIC` / `DECIMAL`** 같은 정확한 숫자 타입을 사용하세요.

## 6.7 날짜·시간 함수

날짜·시간 함수는 **DBMS별 문법 차이가 가장 큰 영역**입니다. 자주 쓰는 연산을 PostgreSQL과 SQLite 기준으로 비교해 두겠습니다.

| 작업 | PostgreSQL | SQLite |
| :--- | :--- | :--- |
| 현재 날짜 | `CURRENT_DATE` | `DATE('now')` |
| 현재 날짜+시각 | `CURRENT_TIMESTAMP` / `NOW()` | `DATETIME('now')` |
| 연·월·일 추출 | `EXTRACT(YEAR FROM hire_date)` | `STRFTIME('%Y', hire_date)` |
| 날짜 더하기 | `hire_date + INTERVAL '1 year'` | `DATE(hire_date, '+1 year')` |
| 월 초(절사) | `DATE_TRUNC('month', hire_date)` | `DATE(hire_date, 'start of month')` |
| 두 날짜 차이(일) | `CURRENT_DATE - hire_date` | `JULIANDAY('now') - JULIANDAY(hire_date)` |

```sql
-- PostgreSQL: 입사 연도와 근속 일수 계산
SELECT
    name,
    hire_date,
    EXTRACT(YEAR FROM hire_date) AS hire_year,
    DATE_TRUNC('month', hire_date) AS hire_month,
    CURRENT_DATE - hire_date AS tenure_days
FROM employees
ORDER BY hire_date ASC;
```

```sql
-- SQLite: 동일한 작업을 SQLite 문법으로 작성
SELECT
    name,
    hire_date,
    CAST(STRFTIME('%Y', hire_date) AS INTEGER) AS hire_year,
    DATE(hire_date, 'start of month') AS hire_month,
    CAST(JULIANDAY('now') - JULIANDAY(hire_date) AS INTEGER) AS tenure_days
FROM employees
ORDER BY hire_date ASC;
```

> **팁**: `WHERE` 절에서 `WHERE EXTRACT(YEAR FROM hire_date) = 2023`처럼 컬럼을 함수로 감싸면 일반 인덱스를 활용하지 못합니다. 대신 **`WHERE hire_date >= '2023-01-01' AND hire_date < '2024-01-01'`**처럼 범위 조건으로 작성하면 훨씬 빠릅니다.

## 6.8 자료형 변환: CAST

정수를 실수로 바꾸거나, 문자열을 날짜/숫자로 변환할 때는 표준 SQL의 `CAST(값 AS 목표타입)`을 사용합니다.

```sql
SELECT
    CAST('2025' AS INTEGER) + 1 AS next_year,
    CAST(9500 AS REAL) / 12 AS monthly_float,
    CAST(hire_date AS TEXT) AS hire_date_str
FROM employees
LIMIT 1;
```

PostgreSQL에서는 `CAST(x AS INTEGER)` 대신 축약형 `x::INTEGER`를 자주 사용합니다. 표준 호환성을 신경 쓴다면 `CAST`를 권장합니다.

## 요약

- `NULL`은 `0`이나 `''`가 아니라 **값이 없거나 알 수 없는 상태**이며, 산술 연산에 포함되면 결과도 `NULL`이 됩니다.
- SQL의 **3값 논리**(`TRUE`, `FALSE`, `UNKNOWN`) 때문에 `= NULL`, `<> NULL` 대신 `IS NULL` / `IS NOT NULL`을 써야 하며, `NOT IN` 목록에 `NULL`이 포함되면 항상 0행이 반환됩니다.
- `COALESCE`로 `NULL`을 기본값으로 대체하고, `NULLIF`로 0 나누기 오류나 빈 문자열을 안전하게 처리합니다.
- `CASE WHEN ... THEN ... ELSE ... END`로 조건 분기 로직을 작성하며, `NULL` 검사는 반드시 검색형 `CASE`를 사용합니다.
- 문자열·숫자·날짜 함수와 `CAST`를 활용하면 조회 결과를 깔끔하게 가공할 수 있지만, `WHERE` 절에서 인덱스 컬럼을 함수로 감싸는 것은 피해야 합니다.

## 연습문제

1. `employees` 테이블에서 `bonus`가 `NULL`인 경우 `0`으로 처리하여 총 보상(`salary + bonus`)을 계산하고, 총 보상이 높은 순으로 이름과 총 보상을 조회하세요.
2. `SELECT * FROM employees WHERE dept_id NOT IN (10, NULL);`의 결과가 0행인 이유를 3값 논리로 설명하세요.
3. 검색형 `CASE` 표현식을 사용해 `bonus`가 `NULL`이면 `'미지급'`, `1000` 이상이면 `'우수'`, 그 외에는 `'일반'`으로 분류하는 `bonus_grade` 컬럼을 출력하세요.
4. `email` 컬럼이 `NULL`이 아닌 직원의 이름과 이메일 아이디(`@` 앞부분)만 추출하는 쿼리를 자신이 쓰는 DBMS(PostgreSQL 또는 SQLite) 문법으로 작성하세요.
5. `WHERE EXTRACT(YEAR FROM hire_date) = 2021` 대신 권장되는 범위 조건을 작성하고, 왜 그 방식이 성능 면에서 더 유리한지 설명하세요.

---

📖 [◀ 이전: 5장. SELECT 조회, 필터링과 정렬](ch05-SELECT조회필터링과정렬.md) | [목차](00-목차.md) | [다음: 7장. 집계 함수와 GROUP BY / HAVING ▶](ch07-집계함수와GROUPBY.md)
