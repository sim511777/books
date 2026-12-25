# 부록. 치트 시트와 트러블슈팅

[◀ 이전: 18장. 실전 커머스 매출 데이터 분석 프로젝트](ch18-실전커머스매출데이터분석프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 NumPy와 Pandas를 사용할 때 자주 찾는 핵심 문법 치트 시트, SQL-Pandas 대응표, 그리고 자주 만나는 오류의 해결책을 빠르게 조회할 수 있도록 정리한 레퍼런스입니다.

---

## A. NumPy 핵심 치트 시트 (NumPy 2.x 기준)

### A.1 배열 생성과 속성

| 작업 | 코드 예시 |
|---|---|
| 리스트에서 생성 | `np.array([1, 2, 3], dtype=np.float64)` |
| 0 / 1 / 상수 배열 | `np.zeros((2, 3))`, `np.ones((2, 3))`, `np.full((2, 3), 7)` |
| 범위 / 균등 간격 | `np.arange(0, 10, 2)`, `np.linspace(0, 1, 5)` |
| 단위 행렬 | `np.eye(3)` |
| 난수 (권장 API) | `rng = np.random.default_rng(42)` → `rng.normal(0, 1, (3, 3))` |
| 형태·타입 확인 | `arr.shape`, `arr.ndim`, `arr.size`, `arr.dtype`, `arr.nbytes` |

### A.2 변형·결합·집계·조건

| 작업 | 코드 예시 |
|---|---|
| 차원 변형 | `arr.reshape(2, -1)`, `arr.ravel()`, `arr.T` |
| 축 추가/제거 | `arr[:, np.newaxis]`, `np.squeeze(arr)` |
| 결합 / 분할 | `np.concatenate([a, b], axis=0)`, `np.vstack`, `np.hstack`, `np.split` |
| 집계 | `arr.sum(axis=0)`, `arr.mean()`, `arr.std(ddof=1)`, `np.nanmean(arr)` |
| 조건 선택 | `np.where(cond, x, y)`, `np.select(conds, choices, default=...)` |
| 정렬 / 인덱스 | `np.sort(arr)`, `np.argsort(arr)`, `np.argmax(arr, axis=1)` |
| 선형대수 | `a @ b`, `np.linalg.inv(a)`, `np.linalg.solve(A, b)`, `np.linalg.norm(v)` |
| 파일 입출력 | `np.save("a.npy", arr)`, `np.load("a.npy")`, `np.savez_compressed("all.npz", a=a, b=b)` |

---

## B. Pandas 핵심 치트 시트 (Pandas 2.2+ 기준)

### B.1 입출력 및 탐색

```python
# 입출력
df = pd.read_csv("data.csv", dtype_backend="pyarrow")
df = pd.read_parquet("data.parquet")
df.to_parquet("out.parquet", index=False)
df.to_excel("out.xlsx", sheet_name="Summary", index=False)

# 빠른 점검
df.shape
df.info(memory_usage="deep")
df.describe(include="all")
df.isna().sum()
df.nunique()
df["col"].value_counts(dropna=False, normalize=True)
```

### B.2 선택·정제·변환

| 작업 | 코드 예시 |
|---|---|
| 라벨 / 위치 선택 | `df.loc[row_cond, ["a", "b"]]`, `df.iloc[:5, :3]` |
| 조건 필터링 | `df.query("age >= 20 and city == '서울'")` |
| 결측치 처리 | `df.dropna(subset=["id"])`, `df.fillna({"discount": 0.0})` |
| 중복 제거 | `df.drop_duplicates(subset=["order_id"], keep="last")` |
| 새 컬럼 추가 | `df.assign(total=lambda d: d["price"] * d["qty"])` |
| 타입 변환 | `df["date"] = pd.to_datetime(df["date"])`, `df["cat"] = df["cat"].astype("category")` |
| 문자열 처리 | `df["name"].str.strip().str.lower().str.contains("pro")` |
| 구간화 | `pd.cut(df["age"], bins=[0, 20, 40, 100])`, `pd.qcut(df["score"], q=5)` |

### B.3 집계·결합·재구조화·시계열

| 작업 | 코드 예시 |
|---|---|
| 그룹 집계 | `df.groupby("cat", observed=True).agg(cnt=("id", "count"), avg=("sales", "mean"))` |
| 그룹 변환 | `df["pct"] = df["sales"] / df.groupby("cat")["sales"].transform("sum")` |
| 병합 (JOIN) | `pd.merge(orders, customers, on="customer_id", how="left", validate="m:1")` |
| 세로/가로 결합 | `pd.concat([df1, df2], ignore_index=True)` |
| 피벗 / 언피벗 | `df.pivot_table(index="r", columns="c", values="v", aggfunc="sum")`, `df.melt(...)` |
| 리샘플링 | `df.set_index("dt")["sales"].resample("ME").sum()` |
| 이동 평균 | `df["sales"].rolling(window=7, min_periods=1).mean()` |
| 시차/증감률 | `df["sales"].shift(1)`, `df["sales"].pct_change()` |

---

## C. SQL → Pandas 대응표

| SQL 문법 | Pandas 표현 |
|---|---|
| `SELECT a, b FROM t` | `df[["a", "b"]]` |
| `SELECT DISTINCT a FROM t` | `df["a"].drop_duplicates()` |
| `WHERE a > 10 AND b = 'x'` | `df.query("a > 10 and b == 'x'")` 또는 `df[(df["a"] > 10) & (df["b"] == "x")]` |
| `ORDER BY a DESC LIMIT 10` | `df.sort_values("a", ascending=False).head(10)` |
| `GROUP BY a` + 집계 | `df.groupby("a", observed=True).agg(cnt=("id", "count"), total=("v", "sum"))` |
| `HAVING COUNT(*) > 5` | `df.groupby("a").filter(lambda g: len(g) > 5)` |
| `LEFT JOIN t2 ON t1.k = t2.k` | `pd.merge(t1, t2, on="k", how="left")` |
| `UNION ALL` | `pd.concat([t1, t2], ignore_index=True)` |
| `CASE WHEN ... THEN ... END` | `np.select([cond1, cond2], [val1, val2], default=other)` |
| `ROW_NUMBER() OVER (PARTITION BY a ORDER BY b DESC)` | `df.sort_values("b", ascending=False).groupby("a").cumcount() + 1` |
| `LAG(v, 1) OVER (PARTITION BY a ORDER BY dt)` | `df.sort_values("dt").groupby("a")["v"].shift(1)` |
| `AVG(v) OVER (ORDER BY dt ROWS 6 PRECEDING)` | `df.sort_values("dt")["v"].rolling(7, min_periods=1).mean()` |

---

## D. 자주 만나는 오류와 트러블슈팅

| 오류 / 경고 메시지 | 주요 원인 | 해결 방법 |
|---|---|---|
| `SettingWithCopyWarning` / `ChainedAssignmentError` | `df[cond]["col"] = val` 형태의 연쇄 대입 | `df.loc[cond, "col"] = val` 사용, 새 코드는 `pd.options.mode.copy_on_write = True` 활성화 |
| `ValueError: The truth value of a Series is ambiguous` | 불리언 조건에 `and`/`or`/`not` 사용 | 괄호로 감싸고 `&`, `\|`, `~` 비트 연산자 사용 |
| `KeyError: 'col_name'` | 컬럼명 오타, 앞뒤 공백, 혹은 `col_name`이 인덱스로 이동함 | `df.columns.tolist()` 확인, 공백 제거(`df.columns.str.strip()`), `reset_index()` |
| `TypeError: agg function failed` (Pandas 2.x) | 문자열/날짜 컬럼이 포함된 상태로 `mean()` 등 호출 | `numeric_only=True` 명시 또는 대상 수치형 컬럼만 선택 |
| `ValueError: Bin edges must be unique` | `pd.qcut()`에서 동일 값이 많아 분위수 경계가 겹침 | `s.rank(method="first")` 적용 또는 `duplicates="drop"` 옵션 사용 |
| `MemoryError` / OOM | 대용량 CSV를 `object`·`float64` 기본 타입으로 일괄 로드 | `usecols`, `chunksize`, `dtype_backend="pyarrow"`, `category` 다운캐스팅, 또는 Parquet·Polars 사용 |
| `MergeError: Merge keys are not unique` | `validate="m:1"` 검증에서 마스터 테이블에 중복 키 발견 | 조인 전 마스터 테이블의 `duplicated(subset=[key])` 확인 및 정제 |
| 한글 글꼴 깨짐 (네모 `□□□`) | Matplotlib 기본 폰트에 한글 글리프 미포함 | `plt.rcParams["font.family"]` 지정(Windows `Malgun Gothic`, macOS `AppleGothic`, Linux `NanumGothic`) 및 `axes.unicode_minus = False` |

---

## E. 추천 학습 자료

- **NumPy 공식 문서**: [https://numpy.org/doc/stable/](https://numpy.org/doc/stable/) — 특히 *NumPy 2.0 Migration Guide*와 브로드캐스팅 가이드는 필독입니다.
- **Pandas 공식 문서**: [https://pandas.pydata.org/docs/](https://pandas.pydata.org/docs/) — *Copy-on-Write*와 *User Guide*의 Windowing/Reshaping 섹션을 권장합니다.
- **Polars 공식 사용자 가이드**: [https://docs.pola.rs/](https://docs.pola.rs/) — 대용량 파이프라인 전환 시 참고하기 좋습니다.
- **Seaborn 갤러리**: [https://seaborn.pydata.org/examples/index.html](https://seaborn.pydata.org/examples/index.html) — EDA 시각화 아이디어를 빠르게 얻을 수 있습니다.
- **Apache Arrow 공식 문서**: [https://arrow.apache.org/docs/](https://arrow.apache.org/docs/) — 현대적 컬럼형 메모리 포맷과 Parquet 생태계의 원리를 다룹니다.

---

[◀ 이전: 18장. 실전 커머스 매출 데이터 분석 프로젝트](ch18-실전커머스매출데이터분석프로젝트.md) | [📖 목차](00-목차.md)
