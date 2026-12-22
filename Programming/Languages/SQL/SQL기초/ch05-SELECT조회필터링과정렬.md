# 5장. SELECT 조회, 필터링과 정렬

📖 [◀ 이전: 4장. 데이터 삽입, 수정과 삭제(DML)](ch04-데이터삽입수정과삭제.md) | [목차](00-목차.md) | [다음: 6장. NULL 처리와 내장 함수 ▶](ch06-NULL처리와내장함수.md)

---

데이터베이스를 다루는 업무의 대부분은 데이터를 **조회**하는 작업에서 시작합니다. 원하는 컬럼만 골라내고, 조건에 맞는 행만 걸러내고, 보기 좋게 정렬하고, 필요한 만큼만 잘라 가져오는 `SELECT` 문은 SQL의 심장이라고 할 수 있습니다.

이 장에서는 `SELECT`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT`/`OFFSET`, `DISTINCT`의 동작 방식을 체계적으로 익히고, SQL을 처음 배울 때 가장 자주 헷갈리는 **SQL 논리적 실행 순서**를 함께 정리합니다.

## 5.1 실습 테이블 준비

5장부터 8장까지의 예제에서 공통으로 사용할 `departments`(부서)와 `employees`(직원) 테이블을 아래와 같이 준비해 두겠습니다. SQLite와 PostgreSQL 모두에서 그대로 실행할 수 있는 표준 SQL입니다.

```sql
CREATE TABLE departments (
    dept_id   INTEGER PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    location  VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
    emp_id     INTEGER PRIMARY KEY,
    name       VARCHAR(50) NOT NULL,
    dept_id    INTEGER REFERENCES departments(dept_id),
    manager_id INTEGER REFERENCES employees(emp_id),
    job_title  VARCHAR(50) NOT NULL,
    salary     INTEGER NOT NULL,
    bonus      INTEGER,
    hire_date  DATE NOT NULL,
    email      VARCHAR(100)
);

INSERT INTO departments (dept_id, dept_name, location) VALUES
    (10, '개발팀', '서울'),
    (20, '기획팀', '서울'),
    (30, '영업팀', '부산'),
    (40, '디자인팀', '대전');

INSERT INTO employees (emp_id, name, dept_id, manager_id, job_title, salary, bonus, hire_date, email) VALUES
    (1, '김서연', 10, NULL, 'CTO',        9500, 1500, '2019-03-02', 'seoyeon@company.kr'),
    (2, '이민준', 10, 1,    '백엔드 개발자', 6200,  600, '2020-07-15', 'minjun@company.kr'),
    (3, '박지우', 10, 1,    '프론트엔드 개발자', 5800, NULL, '2021-11-01', 'jiwoo@company.kr'),
    (4, '최도윤', 20, NULL, '기획 팀장',   7400,  800, '2018-05-10', 'doyoon@company.kr'),
    (5, '정하은', 20, 4,    '서비스 기획자', 5100,  300, '2022-02-14', NULL),
    (6, '강현우', 30, NULL, '영업 팀장',   7100, 1200, '2019-09-20', 'hyunwoo@company.kr'),
    (7, '윤서아', 30, 6,    '영업 매니저', 4800,  900, '2023-01-09', 'seoa@company.kr'),
    (8, '한지훈', NULL, 1,  '신입 인턴',   3200, NULL, '2024-03-04', NULL);
```

## 5.2 기본 SELECT와 컬럼 선택

가장 단순한 `SELECT` 문은 조회할 컬럼 목록과 대상 테이블을 지정합니다.

```sql
SELECT *
FROM employees;
```

`*`(애스터리스크)는 테이블의 모든 컬럼을 가져옵니다. 구조를 빠르게 확인할 때는 편리하지만, 실무 쿼리에서는 필요한 컬럼만 명시하는 것이 훨씬 좋습니다.

- **네트워크·메모리 비용 절감**: 불필요한 대용량 텍스트/JSON 컬럼을 전송하지 않아도 됩니다.
- **스키마 변경에 안전**: 테이블에 컬럼이 추가되거나 순서가 바뀌어도 애플리케이션 코드가 깨지지 않습니다.
- **가독성과 최적화**: 인덱스만으로 결과를 돌려주는 커버링 인덱스(Covering Index) 활용 가능성이 높아집니다.

필요한 컬럼만 선택해 조회해 봅시다.

```sql
SELECT emp_id, name, job_title, salary
FROM employees;
```

| emp_id | name | job_title | salary |
| ---: | :--- | :--- | ---: |
| 1 | 김서연 | CTO | 9500 |
| 2 | 이민준 | 백엔드 개발자 | 6200 |
| 3 | 박지우 | 프론트엔드 개발자 | 5800 |
| 4 | 최도윤 | 기획 팀장 | 7400 |
| 5 | 정하은 | 서비스 기획자 | 5100 |
| 6 | 강현우 | 영업 팀장 | 7100 |
| 7 | 윤서아 | 영업 매니저 | 4800 |
| 8 | 한지훈 | 신입 인턴 | 3200 |

### 계산식과 별칭(Alias)

`SELECT` 절에서는 단순 컬럼뿐 아니라 산술 표현식을 작성할 수 있으며, `AS` 키워드로 결과 컬럼의 이름(별칭)을 지정할 수 있습니다.

```sql
SELECT
    name,
    salary AS annual_salary,
    salary / 12 AS monthly_salary
FROM employees;
```

> **참고**: `salary`가 정수형(`INTEGER`)이면 SQLite와 PostgreSQL 모두 정수 나눗셈을 수행해 소수점 이하를 버립니다(예: `9500 / 12 = 791`). 소수점 결과가 필요하면 `salary / 12.0`처럼 실수 리터럴로 나누어야 합니다.

별칭에 공백이나 특수문자, 대소문자를 그대로 쓰고 싶을 때는 큰따옴표(`"..."`)로 감쌉니다. 다만 이후 절에서 다시 참조하기 번거로우므로 실무에서는 스네이크 케이스(`annual_salary`)를 권장합니다.

## 5.3 중복 제거: DISTINCT

테이블에 어떤 부서 ID나 근무지가 존재하는지 **고유한 값 목록**만 확인하고 싶다면 `DISTINCT`를 사용합니다.

```sql
SELECT DISTINCT location
FROM departments;
```

| location |
| :--- |
| 서울 |
| 부산 |
| 대전 |

여러 컬럼을 함께 지정하면 **모든 지정 컬럼의 조합이 동일한 행**만 중복으로 판단해 제거합니다.

```sql
SELECT DISTINCT dept_id, job_title
FROM employees;
```

`DISTINCT`는 결과 행 전체를 정렬하거나 해시 테이블로 중복 비교해야 하므로, 큰 테이블에서는 비용이 발생합니다. 정말 중복을 없애야 할 때만 사용하세요.

## 5.4 WHERE 절로 행 필터링하기

`WHERE` 절은 조건식이 참(`TRUE`)인 행만 남기고 나머지는 제외합니다.

### 비교 연산자

| 연산자 | 의미 | 예시 |
| :--- | :--- | :--- |
| `=` | 같다 | `dept_id = 10` |
| `<>` 또는 `!=` | 같지 않다 | `dept_id <> 30` |
| `<`, `<=`, `>`, `>=` | 크기 비교 | `salary >= 6000` |

> **참고**: 표준 SQL은 "같지 않다"로 `<>`를 정의합니다. 대부분의 DBMS가 `!=`도 지원하지만, 이식성을 높이고 싶다면 `<>`를 사용하는 습관이 좋습니다.

```sql
SELECT name, job_title, salary
FROM employees
WHERE salary >= 6000;
```

| name | job_title | salary |
| :--- | :--- | ---: |
| 김서연 | CTO | 9500 |
| 이민준 | 백엔드 개발자 | 6200 |
| 최도윤 | 기획 팀장 | 7400 |
| 강현우 | 영업 팀장 | 7100 |

### 논리 연산자와 우선순위: AND, OR, NOT

여러 조건을 결합할 때는 `AND`, `OR`, `NOT`을 사용합니다. 연산자 우선순위는 **`NOT` → `AND` → `OR`** 순서입니다.

아래 두 쿼리는 전혀 다른 결과를 반환합니다.

```sql
-- 의도: 10번 또는 20번 부서이면서 연봉이 7000 이상인 직원
-- 잘못된 작성: AND가 먼저 묶여 10번 부서는 연봉과 무관하게 모두 조회됨!
SELECT name, dept_id, salary
FROM employees
WHERE dept_id = 10 OR dept_id = 20 AND salary >= 7000;

-- 올바른 작성: 괄호로 우선순위를 명확히 표현
SELECT name, dept_id, salary
FROM employees
WHERE (dept_id = 10 OR dept_id = 20)
  AND salary >= 7000;
```

| name | dept_id | salary |
| :--- | ---: | ---: |
| 김서연 | 10 | 9500 |
| 최도윤 | 20 | 7400 |

`AND`와 `OR`를 섞어 쓸 때는 **항상 괄호로 의도를 명시**하세요. 버그를 예방하고 코드를 읽는 동료의 수고를 덜어 줍니다.

### 범위 검색: BETWEEN

특정 구간의 값을 찾을 때는 `BETWEEN low AND high`를 사용합니다. 양 끝 값(`low`, `high`)을 **모두 포함**하는 닫힌 구간(`>= low AND <= high`)입니다.

```sql
SELECT name, salary
FROM employees
WHERE salary BETWEEN 5000 AND 7000;
```

| name | salary |
| :--- | ---: |
| 이민준 | 6200 |
| 박지우 | 5800 |
| 정하은 | 5100 |

날짜에도 `BETWEEN`을 쓸 수 있지만, 시각(`TIMESTAMP`)이 포함된 컬럼에서는 `BETWEEN '2024-01-01' AND '2024-01-31'`이 1월 31일 `00:00:00` 이후 데이터를 누락시킵니다. 타임스탬프 컬럼에서는 `>= '2024-01-01' AND < '2024-02-01'`처럼 반열린 구간을 쓰는 것이 안전합니다.

### 목록 포함 여부: IN / NOT IN

여러 값 중 하나와 일치하는지 검사할 때는 `OR`를 반복하는 대신 `IN`을 씁니다.

```sql
SELECT name, dept_id
FROM employees
WHERE dept_id IN (10, 30);
```

| name | dept_id |
| :--- | ---: |
| 김서연 | 10 |
| 이민준 | 10 |
| 박지우 | 10 |
| 강현우 | 30 |
| 윤서아 | 30 |

> **주의**: `NOT IN (10, NULL)`처럼 목록 안에 `NULL`이 하나라도 섞여 있으면 SQL의 3값 논리 때문에 **단 한 행도 반환되지 않는 함정**에 빠집니다. 이에 대한 자세한 원리는 6장에서 다룹니다.

### 패턴 매칭: LIKE

문자열의 일부 패턴으로 검색할 때는 `LIKE`와 와일드카드를 사용합니다.

- `%`: **0개 이상**의 임의 문자와 일치
- `_`: **정확히 1개**의 임의 문자와 일치

```sql
-- 성이 '김' 또는 직책에 '개발자'가 포함된 직원
SELECT name, job_title
FROM employees
WHERE name LIKE '김%'
   OR job_title LIKE '%개발자%';
```

| name | job_title |
| :--- | :--- |
| 김서연 | CTO |
| 이민준 | 백엔드 개발자 |
| 박지우 | 프론트엔드 개발자 |

```sql
-- 이름이 정확히 3글자이면서 가운데 글자가 '서'인 직원
SELECT name
FROM employees
WHERE name LIKE '_서_';
```

| name |
| :--- |
| 김서연 |
| 윤서아 |

> **참고**: PostgreSQL의 `LIKE`는 기본적으로 **대소문자를 구분**하며, 구분하지 않으려면 `ILIKE`를 사용합니다. SQLite의 `LIKE`는 기본적으로 ASCII 영문자에 한해 대소문자를 구분하지 않습니다.

또한 문자 `%`나 `_` 자체를 검색하고 싶다면 `ESCAPE` 절로 이스케이프 문자를 지정합니다.

```sql
SELECT title
FROM documents
WHERE title LIKE '%10\%%' ESCAPE '\';
```

## 5.5 ORDER BY로 결과 정렬하기

SQL 테이블에는 본질적으로 "정해진 행 순서"가 없습니다. `ORDER BY` 절 없이 조회한 결과 순서는 DBMS가 임의로 반환하며, 인덱스 변경이나 데이터 갱신 이후 언제든 달라질 수 있습니다. **순서가 중요하다면 반드시 `ORDER BY`를 명시**하세요.

- `ASC`: 오름차순(기본값, 생략 가능)
- `DESC`: 내림차순

```sql
SELECT name, dept_id, salary
FROM employees
ORDER BY dept_id ASC, salary DESC;
```

다중 정렬 조건은 앞쪽 컬럼부터 정렬한 뒤, 값이 같은 행들끼리 다음 컬럼으로 정렬합니다.

### NULL 정렬 위치

DBMS마다 `ORDER BY` 시 `NULL`을 맨 앞에 둘지 맨 뒤에 둘지 기본 동작이 다릅니다.

| DBMS | `ORDER BY col ASC` 기본값 | `ORDER BY col DESC` 기본값 |
| :--- | :--- | :--- |
| PostgreSQL | `NULL`이 맨 뒤 (`NULLS LAST`) | `NULL`이 맨 앞 (`NULLS FIRST`) |
| SQLite | `NULL`이 맨 앞 (`NULLS FIRST`) | `NULL`이 맨 뒤 (`NULLS LAST`) |
| MySQL | `NULL`이 맨 앞 | `NULL`이 맨 뒤 |

PostgreSQL과 최신 SQLite(3.30+)에서는 `NULLS FIRST` / `NULLS LAST`를 명시해 결과를 일관되게 제어할 수 있습니다.

```sql
SELECT name, bonus
FROM employees
ORDER BY bonus DESC NULLS LAST;
```

## 5.6 결과 개수 제한: LIMIT / OFFSET

상위 몇 건만 보거나 웹 화면의 **페이지네이션(Pagination)**을 구현할 때는 `LIMIT`과 `OFFSET`을 사용합니다.

```sql
-- 연봉이 높은 상위 3명
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

| name | salary |
| :--- | ---: |
| 김서연 | 9500 |
| 최도윤 | 7400 |
| 강현우 | 7100 |

```sql
-- 2페이지(4번째~6번째 행) 조회
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 3;
```

| name | salary |
| :--- | ---: |
| 이민준 | 6200 |
| 박지우 | 5800 |
| 정하은 | 5100 |

> **참고**: 표준 SQL 문법은 `OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY`입니다. PostgreSQL은 표준 문법과 `LIMIT/OFFSET`을 모두 지원하며, SQLite와 MySQL은 `LIMIT/OFFSET`을 주로 사용합니다.

### OFFSET 페이지네이션의 한계

`OFFSET 100000 LIMIT 20` 같은 쿼리는 DBMS가 앞의 100,000행을 모두 읽고 버린 뒤에야 20행을 돌려주므로 뒤쪽 페이지로 갈수록 느려집니다. 실무의 대용량 목록 조회에서는 마지막으로 본 키 값보다 큰(또는 작은) 행을 조회하는 **키셋 페이지네이션(Keyset Pagination)**을 고려하세요.

```sql
-- 예: 이전 페이지 마지막 emp_id가 200이었을 때
SELECT emp_id, name
FROM employees
WHERE emp_id > 200
ORDER BY emp_id ASC
LIMIT 20;
```

## 5.7 SQL 논리적 실행 순서 (핵심!)

우리는 쿼리를 `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT` 순서로 **작성**하지만, DBMS는 완전히 다른 순서로 **논리적 평가**를 수행합니다.

![SQL 논리적 실행 순서](images/ch05-sql-execution-order.svg)

각 단계가 수행하는 일은 다음과 같습니다.

1. **`FROM` / `JOIN`**: 대상 테이블을 불러오고 조인으로 행을 결합합니다.
2. **`WHERE`**: 개별 행에 대해 조건을 평가해 참인 행만 남깁니다.
3. **`GROUP BY`**: 남은 행들을 그룹 키 기준으로 묶습니다. (7장에서 학습)
4. **`HAVING`**: 각 그룹에 대해 조건을 평가해 필터링합니다. (7장에서 학습)
5. **`SELECT`**: 최종 출력할 컬럼과 계산식을 계산하고 별칭(Alias)을 부여합니다.
6. **`ORDER BY`**: 결과 행을 정렬합니다. (`SELECT`에서 만든 별칭을 사용할 수 있습니다.)
7. **`LIMIT` / `OFFSET`**: 최종적으로 반환할 행 수와 시작 위치를 잘라냅니다.

### 실행 순서를 모르면 자주 만나는 오류

가장 대표적인 실수는 `SELECT` 절에서 정의한 별칭을 `WHERE` 절에서 참조하는 것입니다.

```sql
-- 오류 발생! WHERE가 SELECT보다 먼저 실행되므로 monthly_salary를 알지 못함
SELECT name, salary / 12.0 AS monthly_salary
FROM employees
WHERE monthly_salary >= 500;
```

이 쿼리를 해결하려면 `WHERE` 절에 원래 표현식을 그대로 적거나(서브쿼리/CTE를 사용하는 방법은 10~11장에서 배웁니다), 다음과 같이 수정합니다.

```sql
SELECT name, salary / 12.0 AS monthly_salary
FROM employees
WHERE salary / 12.0 >= 500
ORDER BY monthly_salary DESC;  -- ORDER BY는 SELECT 이후이므로 별칭 사용 가능!
```

| name | monthly_salary |
| :--- | ---: |
| 김서연 | 791.67 |
| 최도윤 | 616.67 |
| 강현우 | 591.67 |
| 이민준 | 516.67 |

논리적 실행 순서를 머릿속에 그려 두면 `WHERE`와 `HAVING`의 차이, 별칭 사용 가능 위치, 조인 조건(`ON`)과 필터 조건(`WHERE`)의 차이를 자연스럽게 이해할 수 있습니다.

## 5.8 자주 하는 실수와 팁

1. **선행 와일드카드(`LIKE '%검색어'`)**: 앞에 `%`가 붙으면 일반 B-Tree 인덱스를 효율적으로 타기 어려워 테이블 전체 스캔이 발생하기 쉽습니다.
2. **동점 행이 있는 `ORDER BY ... LIMIT`**: 정렬 기준 컬럼에 중복 값이 있으면 페이지 이동 시 행이 중복되거나 누락될 수 있습니다. `ORDER BY salary DESC, emp_id ASC`처럼 고유한 타이브레이커(Tie-breaker) 컬럼을 함께 넣으세요.
3. **문자열 비교와 공백**: `'서울'`과 `'서울 '`은 일부 환경에서 다르게 취급될 수 있으므로 입력 데이터를 정리(`TRIM`)하거나 제약 조건으로 관리합니다.

## 요약

- `SELECT`는 필요한 컬럼만 명시하고 계산식에는 `AS`로 읽기 좋은 별칭을 붙이는 것이 좋습니다.
- `DISTINCT`는 지정한 컬럼 조합의 중복 행을 제거합니다.
- `WHERE` 절에서 비교 연산자, 논리 연산자(`NOT` → `AND` → `OR`), `BETWEEN`, `IN`, `LIKE`로 원하는 행만 걸러냅니다.
- `ORDER BY`가 없으면 결과 순서는 보장되지 않으며, `NULL`의 정렬 위치는 DBMS마다 다르므로 `NULLS FIRST`/`NULLS LAST`를 활용합니다.
- `LIMIT`/`OFFSET`은 상위 N건 조회와 페이지네이션에 유용하지만, 큰 `OFFSET`은 성능이 떨어질 수 있습니다.
- SQL의 논리적 실행 순서는 **`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`**이며, 이 때문에 `WHERE`에서는 `SELECT` 별칭을 사용할 수 없습니다.

## 연습문제

1. `employees` 테이블에서 `dept_id`가 `10` 또는 `20`이면서 연봉(`salary`)이 `5500` 이상인 직원의 이름, 부서 ID, 연봉을 연봉 내림차순으로 조회하는 쿼리를 작성하세요.
2. 직책(`job_title`)에 `'팀장'`이 포함되지 않고, 이메일(`email`)이 존재하지 않는 직원의 이름을 조회하려면 어떤 조건이 필요할까요? (힌트: 6장에서 다룰 `IS NULL`도 미리 생각해 보세요.)
3. `employees` 테이블에서 서로 다른 `job_title`의 목록을 가나다순으로 조회하세요.
4. 다음 쿼리가 오류를 일으키는 이유를 **SQL 논리적 실행 순서**로 설명하고, 올바르게 수정하세요.
   ```sql
   SELECT name, salary * 1.1 AS raised_salary
   FROM employees
   WHERE raised_salary >= 7000;
   ```
5. 연봉이 높은 순으로 정렬하되, 동점일 경우 `emp_id`가 작은 직원이 먼저 나오도록 하여 2번째부터 4번째까지의 직원(총 3명)을 조회하는 쿼리를 작성하세요.

---

📖 [◀ 이전: 4장. 데이터 삽입, 수정과 삭제(DML)](ch04-데이터삽입수정과삭제.md) | [목차](00-목차.md) | [다음: 6장. NULL 처리와 내장 함수 ▶](ch06-NULL처리와내장함수.md)
