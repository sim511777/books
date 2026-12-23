# 8장. JSONB와 비정형 데이터

[◀ 이전: 7장. 윈도우 함수와 집계](ch07-윈도우함수와집계.md) | [📖 목차](00-목차.md) | [다음: 9장. 인덱스 종류와 원리 ▶](ch09-인덱스종류와원리.md)

---

현대 애플리케이션은 주문, 회원, 결제처럼 정형화된 관계형 데이터와 함께 상품별 속성, 외부 API 응답 로그, 사용자 설정, 이벤트 페이로드처럼 구조가 자주 변하는 반정형(semi-structured)·비정형 데이터를 동시에 다룹니다. PostgreSQL은 별도의 NoSQL 데이터베이스를 추가하지 않고도 **`JSONB`**, **전문 검색(Full-Text Search)**, 그리고 **`pgvector` 확장**을 통해 이러한 요구사항을 단일 데이터베이스에서 안정적으로 처리할 수 있습니다.

이 장에서는 `JSON`과 `JSONB`의 내부 구조 차이부터 핵심 연산자와 GIN 인덱스, SQL/JSON Path 쿼리(`jsonb_path_query`), 전문 검색(`tsvector`/`tsquery`) 개요, 벡터 검색(`pgvector`)의 실무 활용까지 다룹니다.

---

## 1. `JSON` vs `JSONB`: 내부 구조와 선택 기준

PostgreSQL은 JSON 데이터를 저장하기 위해 `JSON`과 `JSONB`(JSON Binary) 두 가지 데이터 타입을 제공합니다. 겉보기에는 비슷해 보이지만 저장 방식과 성능 특성이 크게 다릅니다.

| 비교 항목 | `JSON` | `JSONB` |
| --- | --- | --- |
| 저장 방식 | 입력한 **텍스트 원문** 그대로 저장 | 파싱 후 **분해된 바이너리 형식**으로 저장 |
| 입력(INSERT) 속도 | 빠름 (단순 문법 검증만 수행) | 상대적으로 느림 (파싱 및 바이너리 변환) |
| 조회/연산 속도 | 느림 (실행할 때마다 텍스트 재파싱) | **빠름** (이미 파싱된 트리 구조 탐색) |
| 공백 및 키 순서 보존 | 보존됨 | 보존되지 않음 (키는 내부 정렬) |
| 중복 키 처리 | 모든 중복 키 유지 | **마지막 키의 값만 유지** |
| 인덱스 지원 | 제한적 (표현식 인덱스만 가능) | **GIN 인덱스**로 내부 키/값 직접 인덱싱 |
| 권장 용도 | 감사 로그 등 원문 텍스트 보존이 필수인 경우 | 조회·필터링·집계가 발생하는 **대부분의 실무** |

실무에서는 특별한 이유(예: 외부 웹훅 원문 서명 검증을 위해 공백과 키 순서를 그대로 보관해야 하는 경우)가 없다면 **`JSONB`를 기본 선택**으로 삼습니다.

### 실습 테이블 생성 및 데이터 삽입

상품 카탈로그(`products`)는 의류, 전자기기, 도서 등 카테고리마다 전혀 다른 속성(색상, 사이즈, 배터리 용량, 저자 등)을 가집니다. 이런 속성을 `JSONB` 컬럼에 저장해 보겠습니다.

```sql
CREATE TABLE products (
    product_id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name         TEXT NOT NULL,
    category     TEXT NOT NULL,
    price        INTEGER NOT NULL,
    attrs        JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO products (name, category, price, attrs) VALUES
(
    '에어포스 러닝화',
    'shoes',
    129000,
    '{
        "brand": "RunMax",
        "color": "black",
        "sizes": [250, 260, 270, 280],
        "waterproof": true,
        "specs": { "weight_g": 245, "material": "mesh" },
        "tags": ["running", "lightweight", "daily"]
    }'::jsonb
),
(
    '울트라북 14 프로',
    'laptop',
    1890000,
    '{
        "brand": "TechCore",
        "color": "silver",
        "memory_gb": 32,
        "storage_gb": 1024,
        "specs": { "weight_g": 1240, "cpu": "M-Series", "battery_h": 18 },
        "tags": ["work", "portable", "creator"]
    }'::jsonb
),
(
    '기계식 키보드 87키',
    'peripheral',
    159000,
    '{
        "brand": "KeyCraft",
        "color": "white",
        "switch": "brown",
        "wireless": true,
        "specs": { "weight_g": 890, "battery_h": 120 },
        "tags": ["office", "gaming", "wireless"]
    }'::jsonb
);
```

`JSONB`는 입력 시 키를 내부적으로 정렬하고 불필요한 공백을 제거합니다. 삽입된 데이터를 확인하면 다음과 같습니다.

```sql
SELECT product_id, name, attrs
FROM products
WHERE product_id = 1;
```

```text
 product_id |     name      |                                                                                   attrs
------------+---------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
          1 | 에어포스 러닝화 | {"brand": "RunMax", "color": "black", "sizes": [250, 260, 270, 280], "specs": {"weight_g": 245, "material": "mesh"}, "tags": ["running", "lightweight", "daily"], "waterproof": true}
(1 row)
```

> **주의:** 관계형 모델에서 자주 `JOIN`, `GROUP BY`, `SUM`, `CHECK` 제약이 필요한 핵심 컬럼(가격, 카테고리, 상품명, 재고 등)까지 `JSONB` 안에 넣지 마세요. 정형 컬럼은 일반 컬럼으로 두고, 가변 속성만 `JSONB`로 분리하는 **하이브리드 모델**이 가장 유지보수하기 좋습니다.

---

## 2. 핵심 JSONB 연산자와 함수

### 추출 연산자: `->`, `->>`, `#>`, `#>>`

JSONB에서 값을 꺼낼 때는 **반환 타입**을 정확히 구분해야 합니다.

| 연산자 | 우측 피연산자 | 반환 타입 | 설명 |
| --- | --- | --- | --- |
| `->` | `text` / `int` | `jsonb` | 키 또는 배열 인덱스로 하위 JSONB 반환 |
| `->>` | `text` / `int` | `text` | 키 또는 배열 인덱스로 **텍스트 값** 반환 |
| `#>` | `text[]` | `jsonb` | 중첩 경로를 따라 하위 JSONB 반환 |
| `#>>` | `text[]` | `text` | 중첩 경로를 따라 **텍스트 값** 반환 |

```sql
SELECT
    name,
    attrs -> 'brand'                    AS brand_jsonb,
    attrs ->> 'brand'                   AS brand_text,
    attrs -> 'sizes' -> 1               AS second_size_jsonb,
    (attrs #>> '{specs,weight_g}')::int AS weight_g
FROM products;
```

```text
       name       | brand_jsonb | brand_text | second_size_jsonb | weight_g
------------------+-------------+------------+-------------------+----------
 에어포스 러닝화    | "RunMax"    | RunMax     | 260               |      245
 울트라북 14 프로   | "TechCore"  | TechCore   |                   |     1240
 기계식 키보드 87키 | "KeyCraft"  | KeyCraft   |                   |      890
(3 rows)
```

`->`는 결과에 큰따옴표(`"RunMax"`)가 포함된 `jsonb`를 반환하므로, 일반 문자열 비교(`= 'RunMax'`)나 숫자 캐스팅(`::int`)에는 반드시 `->>`나 `#>>`를 사용해야 합니다.

### 포함 및 존재 연산자: `@>`, `<@`, `?`, `?|`, `?&`

실무에서 **GIN 인덱스**를 제대로 활용하려면 `->>` 비교보다 `@>`, `?` 계열 연산자를 우선 사용해야 합니다.

| 연산자 | 의미 | 예시 |
| --- | --- | --- |
| `@>` | 좌측 JSONB가 우측 JSONB를 **포함**하는가? | `attrs @> '{"color": "black"}'` |
| `<@` | 좌측 JSONB가 우측 JSONB에 **포함**되는가? | `'{"a":1}'::jsonb <@ attrs` |
| `?` | 최상위 **키** 또는 배열 **문자열 원소**가 존재하는가? | `attrs ? 'wireless'` |
| `?|` | 지정한 키/원소 중 **하나라도** 존재하는가? | `attrs -> 'tags' ?| array['gaming', 'daily']` |
| `?&` | 지정한 키/원소가 **모두** 존재하는가? | `attrs -> 'tags' ?& array['running', 'daily']` |

```sql
-- 1) 중첩 객체를 포함한 조건 검색 (@>)
SELECT name, price
FROM products
WHERE attrs @> '{"color": "black", "specs": {"material": "mesh"}}'::jsonb;

-- 2) 배열에 특정 값이 포함된 행 검색 (@>)
SELECT name
FROM products
WHERE attrs @> '{"tags": ["wireless"]}'::jsonb;

-- 3) 최상위 키 존재 여부 확인 (?)
SELECT name
FROM products
WHERE attrs ? 'wireless';
```

```text
     name       | price
----------------+--------
 에어포스 러닝화 | 129000
(1 row)

       name
------------------
 기계식 키보드 87키
(1 row)

       name
------------------
 기계식 키보드 87키
(1 row)
```

### 수정 및 병합: `||`, `jsonb_set`, `-`

`JSONB`는 불변(immutable) 값처럼 동작하므로 `UPDATE` 시 새로운 `JSONB`를 만들어 덮어씁니다.

```sql
-- 최상위 키 병합/덮어쓰기 (||)
UPDATE products
SET attrs = attrs || '{"origin": "KR", "color": "midnight-black"}'::jsonb
WHERE product_id = 1;

-- 중첩 경로의 특정 값만 변경 (jsonb_set)
UPDATE products
SET attrs = jsonb_set(attrs, '{specs,weight_g}', '238'::jsonb, true)
WHERE product_id = 1;

-- 최상위 키 제거 (-)
UPDATE products
SET attrs = attrs - 'origin'
WHERE product_id = 1;

-- 중첩 키 제거 (#-)
UPDATE products
SET attrs = attrs #- '{specs,material}'
WHERE product_id = 1;
```

> **참고:** PostgreSQL의 `jsonb_set`은 대상 경로가 `NULL`을 반환하는 경우(예: 4번째 인자 `create_if_missing`을 쓰더라도 중간 경로 자체가 없거나 컬럼 값이 SQL `NULL`인 경우) 전체 결과가 `NULL`이 될 수 있으므로 `COALESCE`나 중간 객체 존재 여부를 확인하는 것이 안전합니다.

---

## 3. JSONB와 GIN 인덱스

`JSONB` 컬럼의 데이터량이 수십만 건 이상으로 늘어나면, 인덱스 없는 `WHERE attrs @> ...` 쿼리는 전체 테이블 스캔(Seq Scan)을 유발합니다. 이때 **GIN(Generalized Inverted Index)** 인덱스를 생성하면 JSON 내부의 키와 값을 역색인으로 관리해 매우 빠르게 조회할 수 있습니다.

### 기본 `jsonb_ops` vs `jsonb_path_ops`

PostgreSQL의 `JSONB` GIN 인덱스는 두 가지 연산자 클래스(operator class)를 제공합니다.

| 연산자 클래스 | 지원 연산자 | 인덱스 크기 | 특징 |
| --- | --- | --- | --- |
| `jsonb_ops` (기본값) | `@>`, `?`, `?|`, `?&`, `@@`, `@?` | 큼 | 모든 키와 값을 개별 엔트리로 저장 |
| `jsonb_path_ops` | `@>`, `@@`, `@?` | **작음 (보통 30~50% 수준)** | 키 경로+값 해시만 저장하여 `@>` 검색이 더 빠름 |

```sql
-- 범용 GIN 인덱스 (jsonb_ops: ?, ?|, ?&, @> 모두 지원)
CREATE INDEX idx_products_attrs_gin
ON products USING gin (attrs);

-- 포함 연산(@>)과 jsonpath(@@, @?) 전용 경량 GIN 인덱스
CREATE INDEX idx_products_attrs_path_gin
ON products USING gin (attrs jsonb_path_ops);
```

반면 `WHERE attrs ->> 'brand' = 'RunMax'`와 같이 **특정 키를 자주 단일 비교**한다면 거대한 GIN 인덱스 대신 **B-Tree 표현식 인덱스**가 훨씬 작고 빠릅니다.

```sql
CREATE INDEX idx_products_brand_btree
ON products ((attrs ->> 'brand'));
```

### 실무 팁: 숫자 범위 검색은 생성 컬럼(Generated Column) 또는 표현식 인덱스

GIN 인덱스는 `@>` 같은 일치·포함 검사에는 탁월하지만, `WHERE (attrs #>> '{specs,weight_g}')::int < 500` 같은 **범위 비교(`<`, `>`, `BETWEEN`)에는 사용되지 않습니다.** 이런 조건은 표현식 B-Tree 인덱스를 걸거나 PostgreSQL 12+의 **저장 생성 컬럼(Stored Generated Column)**으로 끌어올려 관리합니다.

```sql
ALTER TABLE products
ADD COLUMN weight_g INTEGER
GENERATED ALWAYS AS ((attrs #>> '{specs,weight_g}')::integer) STORED;

CREATE INDEX idx_products_weight_g ON products (weight_g);
```

---

## 4. SQL/JSON Path 쿼리: `jsonb_path_query`

PostgreSQL 12부터 표준 SQL/JSON Path 언어가 도입되어, 복잡한 중첩 배열 필터링이나 숫자 비교를 훨씬 읽기 쉽게 작성할 수 있습니다.

- `jsonb_path_query(target, path)`: 조건에 맞는 모든 값을 **집합(set of rows)**으로 반환
- `jsonb_path_query_array(target, path)`: 결과를 JSONB 배열로 반환
- `jsonb_path_exists(target, path)` / `@?`: 경로가 일치하는지 boolean 반환
- `jsonb_path_match(target, path)` / `@@`: 조건식(predicate)의 참/거짓 반환

```sql
-- 무게가 1000g 미만이고 배터리 시간이 10시간 이상인 상품 필터링
SELECT name, price
FROM products
WHERE attrs @@ '$.specs.weight_g < 1000 && $.specs.battery_h >= 10';
```

```text
       name       | price
------------------+--------
 기계식 키보드 87키 | 159000
(1 row)
```

배열 내부 원소 중 조건에 맞는 것만 추출할 수도 있습니다.

```sql
-- 러닝화 사이즈 중 265 이상인 사이즈만 추출
SELECT
    name,
    jsonb_path_query_array(attrs, '$.sizes[*] ? (@ >= 265)') AS large_sizes
FROM products
WHERE category = 'shoes';
```

```text
     name       | large_sizes
----------------+-------------
 에어포스 러닝화 | [270, 280]
(1 row)
```

변수 바인딩(`vars`)을 사용하면 SQL 인젝션 없이 동적 필터 조건을 안전하게 전달할 수 있습니다.

```sql
SELECT name, price
FROM products
WHERE jsonb_path_match(
    attrs,
    '$.specs.weight_g <= $max_w',
    jsonb_build_object('max_w', 900)
);
```

```text
       name       | price
------------------+--------
 에어포스 러닝화    | 129000
 기계식 키보드 87키 | 159000
(2 rows)
```

---

## 5. 전문 검색(Full-Text Search) 개요: `tsvector`와 `tsquery`

`LIKE '%키보드%'`는 앞쪽 와일드카드(`%`) 때문에 일반 B-Tree 인덱스를 사용하지 못하고 테이블 전체를 읽습니다. PostgreSQL은 내장 **전문 검색(FTS)** 엔진을 제공해 문서 내 단어를 토큰화·정규화한 뒤 GIN 인덱스로 고속 검색할 수 있습니다.

- **`tsvector`**: 문서를 정규화된 단어(lexeme)와 위치 정보 목록으로 변환한 타입
- **`tsquery`**: 검색할 단어와 불리언 연산자(`&` AND, `|` OR, `!` NOT, `<->` 인접 구문)를 표현한 타입
- **`@@`**: `tsvector`가 `tsquery`와 일치하는지 검사하는 연산자

```sql
SELECT to_tsvector('english', 'Running shoes are lightweight and great for daily running');
```

```text
                           to_tsvector
------------------------------------------------------------------
 'daili':8 'great':6 'lightweight':4 'run':1,9 'shoe':2
```

불용어(`are`, `and`, `for`)가 제거되고 `Running`→`run`, `shoes`→`shoe`처럼 어간 추출(stemming)되어 위치 정보와 함께 저장됩니다.

### 검색 컬럼과 GIN 인덱스 구성

실무에서는 조회할 때마다 `to_tsvector()`를 계산하는 대신 생성 컬럼과 GIN 인덱스를 함께 둡니다.

```sql
CREATE TABLE articles (
    article_id  BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title       TEXT NOT NULL,
    body        TEXT NOT NULL,
    search_vec  TSVECTOR GENERATED ALWAYS AS (
        setweight(to_tsvector('simple', coalesce(title, '')), 'A') ||
        setweight(to_tsvector('simple', coalesce(body, '')), 'B')
    ) STORED
);

CREATE INDEX idx_articles_search_gin ON articles USING gin (search_vec);

INSERT INTO articles (title, body) VALUES
('PostgreSQL JSONB 실무 가이드', 'GIN 인덱스와 jsonb_path_query로 비정형 데이터를 빠르게 검색합니다.'),
('실행 계획 분석 입문', 'EXPLAIN ANALYZE와 BUFFERS 옵션으로 느린 쿼리를 튜닝합니다.');

SELECT
    article_id,
    title,
    ts_rank(search_vec, to_tsquery('simple', 'JSONB & 인덱스')) AS rank
FROM articles
WHERE search_vec @@ to_tsquery('simple', 'JSONB & 인덱스')
ORDER BY rank DESC;
```

```text
 article_id |          title          |   rank
------------+-------------------------+-----------
          1 | PostgreSQL JSONB 실무 가이드 | 0.0607927
(1 row)
```

> **참고:** 한국어는 영어와 달리 조사와 어미 변화가 복잡해 기본 `'simple'` 설정(공백·구두점 기준 분리)이나 `'english'` 설정만으로는 형태소 단위 검색에 한계가 있습니다. 본격적인 한국어 전문 검색이 필요하면 `pg_trgm`(트라이그램 기반 부분 문자열 유사도 검색)이나 형태소 분석기 확장, 또는 전용 검색 엔진(OpenSearch/Elasticsearch) 연동을 검토합니다.

---

## 6. 벡터 검색과 `pgvector` 확장

LLM과 RAG(Retrieval-Augmented Generation) 아키텍처가 보편화되면서, 의미 기반(semantic) 검색을 위해 임베딩 벡터를 저장하고 유사도 검색을 수행하는 요구가 빠르게 늘고 있습니다. PostgreSQL은 오픈소스 확장 **`pgvector`**를 통해 기존 관계형 데이터와 벡터 데이터를 한 트랜잭션 안에서 관리할 수 있습니다.

```sql
-- pgvector 확장 설치 (환경에 확장 패키지가 설치되어 있어야 함)
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    doc_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title     TEXT NOT NULL,
    metadata  JSONB NOT NULL DEFAULT '{}'::jsonb,
    embedding vector(1536)  -- 예: 임베딩 모델 차원 수
);

-- 코사인 거리(<=>) 기반 근사 최근접 이웃(ANN) HNSW 인덱스
CREATE INDEX idx_documents_embedding_hnsw
ON documents USING hnsw (embedding vector_cosine_ops);

-- 메타데이터(JSONB) 필터와 벡터 유사도 검색의 결합
SELECT doc_id, title, 1 - (embedding <=> '[0.012, -0.044, ...]'::vector) AS similarity
FROM documents
WHERE metadata @> '{"status": "published"}'::jsonb
ORDER BY embedding <=> '[0.012, -0.044, ...]'::vector
LIMIT 5;
```

`pgvector`의 강점은 **"정형 WHERE 조건 + JSONB 필터 + 벡터 유사도 검색"을 단일 SQL 쿼리와 단일 ACID 트랜잭션으로 처리**할 수 있다는 점입니다. 수천만 건 이하의 벡터 데이터라면 별도의 벡터 전용 DB를 도입하기 전에 PostgreSQL + `pgvector`만으로 충분히 높은 성능과 운영 단순성을 얻을 수 있습니다.

---

## 7. 흔한 실수와 베스트 프랙티스

1. **`JSONB`에 모든 컬럼을 몰아넣기**: 스키마가 유연하다는 이유로 외래 키나 집계 대상 컬럼까지 `JSONB`에 넣으면 데이터 무결성(`NOT NULL`, `CHECK`, `FOREIGN KEY`)을 잃고 조인·집계 성능이 저하됩니다.
2. **GIN 인덱스가 있는데 `->>`로 조건 걸기**: `CREATE INDEX ... USING gin (attrs)`는 `attrs ->> 'color' = 'black'`에 사용되지 않습니다. GIN을 타려면 `attrs @> '{"color": "black"}'::jsonb`를 쓰거나, 단일 키 비교용 B-Tree 표현식 인덱스를 별도로 만들어야 합니다.
3. **큰 JSONB 문서의 잦은 부분 수정**: `JSONB` 컬럼의 작은 키 하나만 `UPDATE`해도 PostgreSQL MVCC 특성상 **행 전체(및 큰 경우 TOAST 청크)**가 새로 기록됩니다. 자주 갱신되는 카운터(조회수, 좋아요 수 등)는 별도의 일반 컬럼이나 테이블로 분리하세요.
4. **불필요한 중복 인덱스**: `jsonb_ops`와 `jsonb_path_ops`를 같은 컬럼에 동시에 걸면 쓰기 비용과 디스크 사용량이 크게 늘어납니다. 쿼리 패턴에 맞는 하나만 선택합니다.

---

## 요약

- 실무에서는 파싱 비용과 GIN 인덱스 지원 측면에서 `JSON` 대신 **`JSONB`**를 기본으로 사용합니다.
- 값 추출은 타입을 구분해 `->`(jsonb) / `->>`(text) / `#>>`(중첩 text)를 쓰고, 인덱스 기반 필터링에는 `@>`, `?`, `?|`, `?&` 연산자를 사용합니다.
- **`jsonb_ops`**는 키 존재 연산(`?`)까지 지원하고, **`jsonb_path_ops`**는 `@>`와 jsonpath 조건에 특화되어 인덱스 크기가 작습니다.
- 범위 검색(`<`, `>`)이나 자주 조회하는 단일 키는 **표현식 B-Tree 인덱스** 또는 **저장 생성 컬럼**으로 처리합니다.
- SQL/JSON Path(`@@`, `jsonb_path_query`)는 중첩 배열과 숫자 조건을 깔끔하게 표현합니다.
- PostgreSQL은 **`tsvector`/`tsquery` 전문 검색**과 **`pgvector` 벡터 검색**을 통합해 단일 DB로 정형·반정형·비정형 데이터를 모두 다룰 수 있습니다.

---

## 연습문제

1. `products` 테이블에서 `attrs`에 `"tags"` 배열로 `"portable"`을 포함하고 가격이 200만 원 이하인 상품을 조회하는 쿼리를 `@>` 연산자를 사용해 작성하세요.
2. `products` 테이블의 `attrs` 내부 `specs.weight_g` 값으로 범위 검색(`weight_g <= 500`)이 자주 발생합니다. 이 쿼리가 인덱스를 탈 수 있도록 표현식 인덱스 또는 생성 컬럼을 설계하고 `CREATE INDEX` 문을 작성하세요.
3. `jsonb_path_query_array`를 사용해 `products` 테이블의 `shoes` 카테고리 상품에서 `260` 이상 `275` 이하의 사이즈만 배열로 추출하는 SQL을 작성하세요.
4. `JSON` 타입 대신 `JSONB`를 선택해야 하는 이유 2가지와, 반대로 `JSON`을 선택할 만한 예외 상황 1가지를 설명하세요.

---

[◀ 이전: 7장. 윈도우 함수와 집계](ch07-윈도우함수와집계.md) | [📖 목차](00-목차.md) | [다음: 9장. 인덱스 종류와 원리 ▶](ch09-인덱스종류와원리.md)
