# 7장. 집계 함수와 GROUP BY / HAVING

📖 [◀ 이전: 6장. NULL 처리와 내장 함수](ch06-NULL처리와내장함수.md) | [목차](00-목차.md) | [다음: 8장. 조인(INNER, LEFT, RIGHT, FULL, SELF) ▶](ch08-조인완전정복.md)

---

지금까지는 테이블의 개별 행을 조회하고 필터링했습니다. 하지만 실무에서는 개별 데이터보다 **"부서별 평균 연봉은 얼마인가?"**, **"월별 주문 건수와 매출 합계는?"**, **"직원이 2명 이상인 부서만 뽑아 달라"** 같은 **요약·통계 질문**이 훨씬 많습니다.

이 장에서는 여러 행을 하나의 값으로 요약하는 **집계 함수**, 데이터를 기준별로 묶는 **`GROUP BY`**, 그룹 자체를 필터링하는 **`HAVING`**, 그리고 실무 대시보드 쿼리의 꽃인 **조건부 집계**를 배웁니다.

## 7.1 집계 함수의 기초

집계 함수(Aggregate Function)는 여러 행의 값을 입력받아 **단일 결과 값**을 반환합니다.

| 함수 | 의미 | 주요 특징 |
| :--- | :--- | :--- |
| `COUNT(*)` | 행 개수 | `NULL` 여부와 무관하게 모든 행을 센다 |
| `COUNT(col)` | `col`이 `NULL`이 아닌 행 개수 | `NULL`을 제외하고 센다 |
| `SUM(col)` | 합계 | `NULL`을 제외하고 더한다 |
| `AVG(col)` | 평균 | `NULL`을 제외한 값의 합 ÷ `NULL`이 아닌 개수 |
| `MIN(col)` / `MAX(col)` | 최솟값 / 최댓값 | 숫자·문자열·날짜 모두 사용 가능, `NULL` 제외 |

전체 직원을 대상으로 주요 통계를 한 번에 구해 봅시다.

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(bonus) AS bonus_recipients,
    COUNT(email) AS email_count,
    SUM(salary) AS total_salary,
    ROUND(AVG(salary), 1) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary
FROM employees;
```

| total_rows | bonus_recipients | email_count | total_salary | avg_salary | min_salary | max_salary |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 8 | 6 | 6 | 49100 | 6137.5 | 3200 | 9500 |

### COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)

가장 자주 혼동하는 세 가지 `COUNT` 패턴을 비교해 봅시다.

```sql
SELECT
    COUNT(*) AS all_employees,
    COUNT(dept_id) AS assigned_employees,
    COUNT(DISTINCT dept_id) AS distinct_depts
FROM employees;
```

| all_employees | assigned_employees | distinct_depts |
| ---: | ---: | ---: |
| 8 | 7 | 3 |

- `COUNT(*)`는 부서가 `NULL`인 한지훈까지 포함해 `8`을 반환합니다.
- `COUNT(dept_id)`는 `NULL`인 한지훈을 제외해 `7`을 반환합니다.
- `COUNT(DISTINCT dept_id)`는 `NULL`을 제외하고 중복을 없앤 고유 부서 수 `3`(10, 20, 30)을 반환합니다.

### 집계 함수와 NULL의 함정: AVG

`AVG(bonus)`는 보너스가 `NULL`인 직원을 **분모에서 아예 제외**합니다. "보너스를 받은 사람들의 평균"과 "전체 직원의 평균 보너스(미지급은 0원)"는 전혀 다른 숫자입니다.

```sql
SELECT
    ROUND(AVG(bonus), 1) AS avg_among_recipients,
    ROUND(AVG(COALESCE(bonus, 0)), 1) AS avg_across_all
FROM employees;
```

| avg_among_recipients | avg_across_all |
| ---: | ---: |
| 883.3 | 662.5 |

`883.3`과 `662.5`는 무려 220 이상 차이 납니다. 분석 목적에 따라 `COALESCE(col, 0)`으로 `NULL`을 `0`으로 바꿀지, 아니면 제외할지 반드시 의식적으로 결정하세요.

> **참고**: 빈 집합(조건에 맞는 행이 0건)에 집계 함수를 적용하면 `COUNT(*)`는 **`0`**을 반환하지만, `SUM`, `AVG`, `MIN`, `MAX`는 **`NULL`**을 반환합니다.

## 7.2 GROUP BY로 그룹별 집계하기

`GROUP BY`는 지정한 컬럼의 값이 같은 행들을 하나의 그룹으로 묶은 뒤, 각 그룹마다 집계 함수를 계산합니다.

```sql
SELECT
    dept_id,
    COUNT(*) AS headcount,
    SUM(salary) AS total_salary,
    ROUND(AVG(salary), 1) AS avg_salary
FROM employees
GROUP BY dept_id
ORDER BY dept_id;
```

| dept_id | headcount | total_salary | avg_salary |
| ---: | ---: | ---: | ---: |
| 10 | 3 | 21500 | 7166.7 |
| 20 | 2 | 12500 | 6250.0 |
| 30 | 2 | 11900 | 5950.0 |
| NULL | 1 | 3200 | 3200.0 |

주목할 점이 있습니다. **`GROUP BY`는 모든 `NULL` 값을 하나의 그룹으로 취급**합니다. 그래서 `dept_id`가 `NULL`인 한지훈도 별도의 한 그룹으로 집계되었습니다.

### GROUP BY의 황금 규칙

`GROUP BY`를 쓸 때 `SELECT` 절에는 오직 다음 두 종류만 올 수 있습니다.

1. `GROUP BY` 절에 명시된 컬럼(또는 표현식)
2. 집계 함수로 감싼 표현식

아래 쿼리는 표준 SQL과 PostgreSQL에서 즉시 오류를 발생시킵니다.

```sql
-- 오류! name은 GROUP BY에 없고 집계 함수로도 감싸지 않았음
SELECT dept_id, name, AVG(salary)
FROM employees
GROUP BY dept_id;
```

10번 부서에는 김서연, 이민준, 박지우 3명이 있는데 `AVG(salary)`는 1행만 나오므로, `name` 칸에 누구의 이름을 표시해야 할지 결정할 수 없기 때문입니다.

> **주의**: MySQL의 구버전(`ONLY_FULL_GROUP_BY` 비활성화)이나 SQLite는 위 쿼리를 오류 없이 실행해 그룹 내 임의의 한 행의 `name`을 돌려줄 수 있습니다. 이는 심각한 논리 버그의 원인이 되므로 항상 황금 규칙을 지키세요.

### 다중 컬럼 그룹핑

여러 컬럼을 쉼표로 나열하면 컬럼 값의 **조합**별로 그룹이 만들어집니다.

```sql
SELECT
    dept_id,
    CASE WHEN bonus IS NOT NULL THEN '보너스 있음' ELSE '보너스 없음' END AS bonus_status,
    COUNT(*) AS cnt,
    ROUND(AVG(salary), 1) AS avg_salary
FROM employees
GROUP BY
    dept_id,
    CASE WHEN bonus IS NOT NULL THEN '보너스 있음' ELSE '보너스 없음' END
ORDER BY dept_id, bonus_status;
```

표현식으로 그룹핑할 수도 있습니다. PostgreSQL과 SQLite는 `GROUP BY 1, 2`처럼 컬럼 번호도 허용하지만, 나중에 컬럼 순서를 바꿨을 때 버그가 생기기 쉬우므로 명시적 이름이나 표현식을 쓰는 것이 안전합니다.

## 7.3 HAVING: 그룹 필터링하기

`WHERE`는 **그룹화하기 전 개별 행**을 걸러내고, `HAVING`은 **그룹화한 뒤 각 그룹**을 걸러냅니다.

5장에서 배운 논리적 실행 순서를 떠올려 보세요.

```text
FROM / JOIN  →  WHERE (행 필터)  →  GROUP BY  →  HAVING (그룹 필터)  →  SELECT  →  ORDER BY  →  LIMIT
```

그래서 **`WHERE` 절에는 집계 함수를 쓸 수 없습니다.** 아직 그룹이 만들어지지 않았기 때문입니다.

```sql
-- 오류! WHERE 절에서 COUNT(*) 사용 불가
SELECT dept_id, COUNT(*) AS headcount
FROM employees
WHERE COUNT(*) >= 2
GROUP BY dept_id;

-- 올바른 작성: 그룹 조건은 HAVING에 작성
SELECT dept_id, COUNT(*) AS headcount, ROUND(AVG(salary), 1) AS avg_salary
FROM employees
WHERE dept_id IS NOT NULL          -- 1. 먼저 미배정 직원 행을 제외
GROUP BY dept_id                   -- 2. 부서별로 그룹화
HAVING COUNT(*) >= 2               -- 3. 인원이 2명 이상인 부서만 유지
ORDER BY avg_salary DESC;
```

| dept_id | headcount | avg_salary |
| ---: | ---: | ---: |
| 10 | 3 | 7166.7 |
| 20 | 2 | 6250.0 |
| 30 | 2 | 5950.0 |

### WHERE와 HAVING을 함께 쓰는 원칙

**개별 행 수준에서 거를 수 있는 조건은 반드시 `WHERE`에 쓰세요.**

예를 들어 `dept_id IS NOT NULL` 조건은 `HAVING dept_id IS NOT NULL`로 써도 결과는 같지만, `WHERE`에 쓰면 불필요한 행을 그룹화 전에 미리 버려 메모리와 연산량을 크게 줄일 수 있습니다.

| 구분 | `WHERE` | `HAVING` |
| :--- | :--- | :--- |
| 실행 시점 | `GROUP BY` 이전 | `GROUP BY` 이후 |
| 필터 대상 | 개별 행(Row) | 그룹(Group) |
| 집계 함수 사용 | 불가능 | 가능 |
| 대표 예시 | `WHERE hire_date >= '2020-01-01'` | `HAVING SUM(salary) >= 12000` |

## 7.4 조건부 집계 (실무 필수 패턴)

리포트나 대시보드를 만들 때는 한 번의 테이블 스캔으로 여러 조건의 통계를 가로(컬럼)로 나열하고 싶을 때가 많습니다. 이때 집계 함수 안에 **`CASE WHEN`**을 넣는 패턴을 사용합니다.

```sql
SELECT
    dept_id,
    COUNT(*) AS total_cnt,
    SUM(CASE WHEN salary >= 6000 THEN 1 ELSE 0 END) AS high_earners,
    SUM(CASE WHEN bonus IS NOT NULL THEN 1 ELSE 0 END) AS bonus_cnt,
    SUM(CASE WHEN email IS NULL THEN 1 ELSE 0 END) AS missing_email_cnt
FROM employees
WHERE dept_id IS NOT NULL
GROUP BY dept_id
ORDER BY dept_id;
```

| dept_id | total_cnt | high_earners | bonus_cnt | missing_email_cnt |
| ---: | ---: | ---: | ---: | ---: |
| 10 | 3 | 2 | 2 | 0 |
| 20 | 2 | 1 | 2 | 1 |
| 30 | 2 | 1 | 2 | 0 |

`COUNT(CASE WHEN 조건 THEN 1 END)` 형태도 똑같이 동작합니다. `ELSE`를 생략하면 조건이 거짓일 때 `NULL`이 반환되고, `COUNT`는 `NULL`을 세지 않기 때문입니다.

### PostgreSQL / 최신 SQLite의 FILTER 절

PostgreSQL과 SQLite 3.30+에서는 표준 SQL 확장인 `FILTER (WHERE ...)` 문법으로 조건부 집계를 훨씬 깔끔하게 표현할 수 있습니다.

```sql
SELECT
    dept_id,
    COUNT(*) AS total_cnt,
    COUNT(*) FILTER (WHERE salary >= 6000) AS high_earners,
    COUNT(*) FILTER (WHERE bonus IS NOT NULL) AS bonus_cnt
FROM employees
WHERE dept_id IS NOT NULL
GROUP BY dept_id
ORDER BY dept_id;
```

가독성이 뛰어나고 의도가 한눈에 들어오므로 PostgreSQL이나 최신 SQLite 환경이라면 적극 활용해 보세요.

### 조건부 비율 계산

조건부 집계로 부서별 고연봉자 비율을 구할 때는 정수 나눗셈 함정을 피하기 위해 `100.0`을 곱합니다.

```sql
SELECT
    dept_id,
    ROUND(
        100.0 * SUM(CASE WHEN salary >= 6000 THEN 1 ELSE 0 END) / COUNT(*),
        1
    ) AS high_earner_pct
FROM employees
WHERE dept_id IS NOT NULL
GROUP BY dept_id
ORDER BY dept_id;
```

| dept_id | high_earner_pct |
| ---: | ---: |
| 10 | 66.7 |
| 20 | 50.0 |
| 30 | 50.0 |

## 7.5 소계와 총계: ROLLUP 맛보기

PostgreSQL과 MySQL 등에서는 `GROUP BY ROLLUP(col1, col2)`를 사용하면 그룹별 집계와 함께 **소계(Subtotal)와 전체 총계(Grand Total)** 행을 자동으로 추가할 수 있습니다.

```sql
-- PostgreSQL 기준 예제
SELECT
    dept_id,
    COUNT(*) AS headcount,
    SUM(salary) AS total_salary
FROM employees
WHERE dept_id IS NOT NULL
GROUP BY ROLLUP(dept_id)
ORDER BY dept_id;
```

| dept_id | headcount | total_salary |
| ---: | ---: | ---: |
| 10 | 3 | 21500 |
| 20 | 2 | 12500 |
| 30 | 2 | 11900 |
| NULL | 7 | 45900 |

맨 아래 `dept_id = NULL`인 행이 전체 총계입니다. 실제 데이터에도 `NULL`이 있을 수 있다면 `GROUPING(dept_id) = 1`로 진짜 총계 행인지 구분할 수 있습니다.

## 7.6 자주 하는 실수와 팁

1. **별칭을 `HAVING`에서 사용**: 표준 SQL과 PostgreSQL에서는 `SELECT`가 `HAVING`보다 나중에 실행되므로 `HAVING headcount >= 2`가 오류를 일으킵니다. `HAVING COUNT(*) >= 2`처럼 원래 집계 표현식을 적으세요.
2. **집계 전에 `JOIN`으로 행이 뻥튀기되는 문제**: 8장에서 다룰 1:N 조인 후에 `SUM`이나 `COUNT`를 하면 값이 중복 합산될 수 있습니다. 집계 전후의 행 수를 항상 확인하세요.
3. **고유 집계 성능**: `COUNT(DISTINCT col)`은 중복 제거용 정렬/해시 메모리가 필요하므로 일반 `COUNT(*)`보다 무겁습니다.

## 요약

- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`는 여러 행을 하나로 요약하며, `COUNT(*)`를 제외한 집계 함수는 `NULL`을 무시합니다.
- `AVG(col)`은 `NULL`을 분모에서 제외하므로, `NULL`을 0으로 간주해야 한다면 `AVG(COALESCE(col, 0))`을 사용합니다.
- `GROUP BY`의 황금 규칙에 따라 `SELECT`에는 그룹 키 또는 집계 함수만 올 수 있으며, `GROUP BY`에서 `NULL`은 하나의 그룹으로 묶입니다.
- `WHERE`는 그룹화 **전** 개별 행을, `HAVING`은 그룹화 **후** 그룹을 필터링합니다. 행 조건은 가급적 `WHERE`에 두어 연산량을 줄이세요.
- `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` 또는 `FILTER (WHERE ...)`로 한 번의 조회에서 여러 조건의 지표를 동시에 집계할 수 있습니다.

## 연습문제

1. `employees` 테이블에서 전체 직원의 보너스 지급 인원, 미지급 인원, 총 보너스 지급액을 한 번의 `SELECT` 문으로 구하세요.
2. 부서별(`dept_id`가 `NULL`인 직원 제외) 인원수, 최소 연봉, 최대 연봉, 평균 연봉(소수 첫째 자리 반올림)을 구하고 평균 연봉이 높은 순으로 정렬하세요.
3. 평균 연봉이 `6000` 이상인 부서만 출력하도록 2번 쿼리에 `HAVING` 절을 추가하세요.
4. 다음 쿼리가 실패하는 이유를 설명하고 수정하세요.
   ```sql
   SELECT dept_id, COUNT(*) AS cnt
   FROM employees
   WHERE cnt >= 2
   GROUP BY dept_id;
   ```
5. `CASE WHEN` 조건부 집계를 사용해 입사 연도별(또는 전체 기준)로 연봉 `7000` 이상, `5000~6999`, `5000` 미만 직원이 각각 몇 명인지 한 행에 출력하는 쿼리를 작성하세요.

---

📖 [◀ 이전: 6장. NULL 처리와 내장 함수](ch06-NULL처리와내장함수.md) | [목차](00-목차.md) | [다음: 8장. 조인(INNER, LEFT, RIGHT, FULL, SELF) ▶](ch08-조인완전정복.md)
