# 부록

📖 [◀ 이전: 18장. 그리디 알고리즘과 동적 프로그래밍 기초](ch18-그리디알고리즘과동적프로그래밍기초.md) | [목차](00-목차.md)

---

이 부록은 1장부터 18장까지 학습한 핵심 내용을 한눈에 찾아볼 수 있도록 정리한 **레퍼런스 가이드**입니다. 자료구조·정렬·탐색의 시간 및 공간 복잡도 총정리, Python 표준 라이브러리 대응표, 실전 코딩 테스트 팁, 그리고 더 깊이 공부하기 위한 참고 자료를 담았습니다.

---

## A.1 자료구조 복잡도 총정리

다음 표는 주요 자료구조의 평균(Avg) 및 최악(Worst) 시간 복잡도와 공간 복잡도를 요약한 것입니다.

| 자료구조 | 접근(Access) | 탐색(Search) | 삽입(Insert) | 삭제(Delete) | 공간 |
| --- | --- | --- | --- | --- | --- |
| 동적 배열 (`list`) | `O(1)` | `O(n)` | 끝: 평균 `O(1)` / 중간·앞: `O(n)` | 끝: `O(1)` / 중간·앞: `O(n)` | `O(n)` |
| 단일 연결 리스트 | `O(n)` | `O(n)` | 앞: `O(1)` / 위치 알 때: `O(1)` | 앞: `O(1)` / 값 탐색 후: `O(n)` | `O(n)` |
| 이중 연결 리스트 (`deque`) | 양끝: `O(1)` / 중간: `O(n)` | `O(n)` | 양끝: `O(1)` | 양끝: `O(1)` | `O(n)` |
| 스택 (Stack) | top: `O(1)` | `O(n)` | push: `O(1)` | pop: `O(1)` | `O(n)` |
| 큐 (Queue) | front: `O(1)` | `O(n)` | enqueue: `O(1)` | dequeue: `O(1)` | `O(n)` |
| 이진 탐색 트리(BST, 평균) | - | `O(log n)` | `O(log n)` | `O(log n)` | `O(n)` |
| 이진 탐색 트리(BST, 편향) | - | `O(n)` | `O(n)` | `O(n)` | `O(n)` |
| 균형 BST (AVL / Red-Black) | - | `O(log n)` | `O(log n)` | `O(log n)` | `O(n)` |
| 이진 힙 (`heapq`) | 최솟값: `O(1)` | `O(n)` | `O(log n)` | 최솟값 추출: `O(log n)` | `O(n)` |
| 해시 테이블 (`dict`, `set`) | - | 평균 `O(1)` / 최악 `O(n)` | 평균 `O(1)` / 최악 `O(n)` | 평균 `O(1)` / 최악 `O(n)` | `O(n)` |

> **참고**: Python의 `list.append()`는 분할 상환(amortized) 기준 `O(1)`이며, `dict`와 `set`은 해시 충돌이 극단적으로 일어나지 않는 한 사실상 `O(1)`에 동작합니다.

---

## A.2 정렬·탐색 알고리즘 복잡도 총정리

### 정렬 알고리즘

| 알고리즘 | 최선 | 평균 | 최악 | 추가 공간 | 안정(Stable) |
| --- | --- | --- | --- | --- | --- |
| 버블 정렬 (Bubble Sort) | `O(n)` (조기 종료 시) | `O(n^2)` | `O(n^2)` | `O(1)` | 예 |
| 선택 정렬 (Selection Sort) | `O(n^2)` | `O(n^2)` | `O(n^2)` | `O(1)` | 아니오 |
| 삽입 정렬 (Insertion Sort) | `O(n)` | `O(n^2)` | `O(n^2)` | `O(1)` | 예 |
| 병합 정렬 (Merge Sort) | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | 예 |
| 퀵 정렬 (Quick Sort) | `O(n log n)` | `O(n log n)` | `O(n^2)` | `O(log n)` | 아니오 |
| 힙 정렬 (Heap Sort) | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | 아니오 |
| 팀소트 (`sorted`, `list.sort`) | `O(n)` | `O(n log n)` | `O(n log n)` | `O(n)` | 예 |

### 탐색 및 그래프 탐색 알고리즘

| 알고리즘 | 전제 조건 | 시간 복잡도 | 공간 복잡도 |
| --- | --- | --- | --- |
| 선형 탐색 | 없음 | `O(n)` | `O(1)` |
| 이진 탐색 (반복) | 정렬된 시퀀스 | `O(log n)` | `O(1)` |
| Lower/Upper Bound (`bisect`) | 정렬된 시퀀스 | `O(log n)` | `O(1)` |
| 그래프 DFS (인접 리스트) | 정점 `V`, 간선 `E` | `O(V + E)` | `O(V)` |
| 그래프 BFS (인접 리스트) | 정점 `V`, 간선 `E` | `O(V + E)` | `O(V)` |
| 그래프 BFS/DFS (인접 행렬) | 정점 `V` | `O(V^2)` | `O(V^2)` |

---

## A.3 Python 내장 타입 및 표준 라이브러리 대응표

직접 구현으로 원리를 익힌 뒤에는 실무와 코딩 테스트에서 검증된 C 기반 표준 라이브러리를 적극 활용하세요.

| 개념 / 자료구조 | Python 대응 도구 | 핵심 메서드 및 참고 사항 |
| --- | --- | --- |
| 동적 배열 / 스택 | `list` | `append()`, `pop()` (끝 연산 `O(1)`), `pop(0)`은 `O(n)`이므로 지양 |
| 큐 / 덱(Deque) | `collections.deque` | `append()`, `appendleft()`, `pop()`, `popleft()` (모두 `O(1)`) |
| 최소 힙 / 우선순위 큐 | `heapq` | `heappush()`, `heappop()`, `heapify()` (`O(n)`). 최대 힙은 음수 부호 활용 |
| 해시 맵 / 해시 셋 | `dict`, `set` | Python 3.7+ `dict`는 삽입 순서 유지 |
| 기본값이 있는 딕셔너리 | `collections.defaultdict` | `defaultdict(list)`로 인접 리스트 그래프 구성 시 유용 |
| 빈도수 카운팅 | `collections.Counter` | `Counter(items).most_common(k)` |
| 정렬 | `sorted()`, `list.sort()` | Timsort 기반, 안정 정렬, `key=` 함수 및 `reverse=` 지원 |
| 이진 탐색 (경계) | `bisect` | `bisect_left()`, `bisect_right()`, `insort_left()`, Python 3.10+ `key=` |
| 메모이제이션 (Top-Down DP) | `functools.cache`, `lru_cache` | 인자는 해시 가능해야 함 (`tuple` 등) |
| 순열·조합·곱집합 | `itertools` | `permutations()`, `combinations()`, `product()`, `accumulate()` |
| 수학 유틸리티 | `math` | `gcd()`, `lcm()`, `isqrt()`, `comb()`, `perm()`, `inf` |
| 빠른 거듭제곱 | 내장 `pow(a, b, mod)` | `O(log b)` 모듈러 거듭제곱 지원 |
| 재귀 깊이 제한 | `sys.setrecursionlimit()` | 기본값 보통 `1000` |

---

## A.4 코딩 테스트 실전 팁

### 1. 입력 속도 최적화 (`sys.stdin.readline`)

입력 줄 수가 10만 줄을 넘는 문제에서는 기본 `input()`이 병목이 될 수 있습니다. `sys.stdin.readline`으로 교체하면 입출력 속도가 크게 향상됩니다.

```python
import sys

# 한 줄씩 빠르게 읽기 (개행 문자 제거 필수)
input_line = sys.stdin.readline

# 예시:
# n = int(input_line())
# arr = list(map(int, input_line().split()))
# text = input_line().rstrip("\n")  # 문자열은 반드시 rstrip()으로 개행 제거
```

대량의 데이터를 한 번에 읽어 토큰 단위로 처리하고 싶다면 `sys.stdin.read().split()` 패턴도 매우 편리합니다.

```python
import sys


def read_all_ints() -> list[int]:
    """표준 입력의 모든 정수를 한 번에 리스트로 읽습니다."""
    return list(map(int, sys.stdin.read().split()))
```

> **참고**: `sys.stdin.readline()`을 문자열 입력에 쓸 때는 끝에 `\n`이 포함됩니다. 반드시 `.strip()` 또는 `.rstrip("\n")`을 호출해 개행 문자를 제거하세요.

### 2. 출력 속도 최적화

반복문 안에서 `print()`를 수만 번 호출하면 느려질 수 있습니다. 결과를 리스트에 모았다가 마지막에 한 번에 출력하세요.

```python
results: list[str] = []
for i in range(1, 6):
    results.append(str(i * 10))

print("\n".join(results))
```

### 3. 입력 크기 `n`으로 허용 가능한 시간 복잡도 추정

일반적으로 Python 기준 1초에 약 `10^7` ~ `5 * 10^7`번의 단순 연산을 수행할 수 있다고 어림잡습니다. (PyPy3는 반복문이 많을 때 훨씬 빠릅니다.)

| 입력 크기 `n` | 권장 최대 시간 복잡도 | 주로 쓰이는 알고리즘 / 기법 |
| --- | --- | --- |
| `n <= 10 ~ 12` | `O(n!)` | 순열 완전 탐색, 백트래킹 |
| `n <= 20` | `O(2^n)` | 부분 집합 완전 탐색, 비트마스크 DP |
| `n <= 500` | `O(n^3)` | 플로이드-워셜, 3중 반복문 |
| `n <= 3,000 ~ 5,000` | `O(n^2)` | 이중 반복문, 2차원 DP |
| `n <= 100,000 ~ 200,000` | `O(n log n)` | 정렬, 이진 탐색, 힙, 분할 정복, 세그먼트 트리 |
| `n <= 1,000,000` | `O(n)` 또는 `O(log n)` | 해시, 투 포인터, 그리디, 1차원 DP, BFS/DFS |
| `n >= 10^9` | `O(log n)` 또는 `O(1)` | 이진 탐색, 매개변수 탐색, 수학 공식, 빠른 거듭제곱 |

### 4. 자주 쓰는 Python 코딩 테스트 관용 패턴

```python
import heapq
from collections import deque, defaultdict

# 1) 최대 힙 만들기: 값을 음수로 넣었다가 꺼낼 때 부호를 되돌림
max_heap: list[int] = []
for value in [3, 1, 7, 4]:
    heapq.heappush(max_heap, -value)
largest = -heapq.heappop(max_heap)  # 7

# 2) 그래프 인접 리스트 구성
edges = [(1, 2), (1, 3), (2, 4)]
graph: dict[int, list[int]] = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)

# 3) deque를 이용한 BFS 기본 뼈대
def bfs_order(start: int) -> list[int]:
    visited = {start}
    queue = deque([start])
    order: list[int] = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order

print(largest)     # 7
print(bfs_order(1))  # [1, 2, 3, 4]
```

### 5. 실수를 줄이는 제출 전 체크리스트

- **재귀 제한**: DFS나 Top-Down DP를 작성했다면 `sys.setrecursionlimit(200_000)` 등 적절한 깊이를 설정했는가? (가능하면 반복문 BFS/DFS 사용)
- **캐시 초기화**: `@cache`를 전역 함수에 붙였을 때 테스트 케이스 간 결과가 섞이지 않는가?
- **경계값 테스트**: `n = 0`, `n = 1`, 빈 리스트, 모든 원소가 같은 경우, 모두 음수인 경우를 직접 확인했는가?
- **리스트 복사 주의**: 2차원 배열을 만들 때 `[[0] * m] * n` 대신 반드시 `[[0] * m for _ in range(n)]`을 사용했는가?
- **모듈러 연산**: 큰 수의 나머지를 요구할 때 마지막에만 `% MOD`를 하지 않고 중간 연산에도 `% MOD`를 적용해 속도와 메모리를 지켰는가?

---

## A.5 참고 자료

### 공식 문서 (가장 신뢰할 수 있는 자료)

- [Python 3 공식 문서 — TimeComplexity Wiki](https://wiki.python.org/moin/TimeComplexity): `list`, `deque`, `dict`, `set`의 공식 연산 시간 복잡도 정리
- [Python 3 공식 문서 — `collections` 모듈](https://docs.python.org/3/library/collections.html): `deque`, `defaultdict`, `Counter`
- [Python 3 공식 문서 — `heapq` 모듈](https://docs.python.org/3/library/heapq.html): 힙 큐 알고리즘
- [Python 3 공식 문서 — `bisect` 모듈](https://docs.python.org/3/library/bisect.html): 배열 이진 분할 알고리즘
- [Python 3 공식 문서 — `functools` 모듈](https://docs.python.org/3/library/functools.html): `cache`, `lru_cache`, `cmp_to_key`

### 추천 도서 및 학습 리소스

- Thomas H. Cormen 외, *Introduction to Algorithms (CLRS)* — 알고리즘의 엄밀한 증명과 분석을 다루는 고전 교과서
- Brad Miller & David Ranum, *Problem Solving with Algorithms and Data Structures using Python* — Python으로 자료구조와 알고리즘을 설명하는 오픈 교과서
- 나동빈, *이것이 취업을 위한 코딩 테스트다 with 파이썬* — Python 기반 코딩 테스트 유형별 입문서
- Steven S. Skiena, *The Algorithm Design Manual* — 실제 문제 해결 관점의 알고리즘 설계 지침서

### 이 저장소의 연관 도서

- [Python 기초부터 응용까지](../../Languages/Python/Python기초/00-목차.md) — 문법, 타입 힌트, 데이터 클래스, 표준 라이브러리 복습

---

## 요약

- 자료구조와 알고리즘의 **시간·공간 복잡도**를 비교할 줄 알면 문제의 제약 조건에 맞는 도구를 빠르게 고를 수 있습니다.
- Python에서는 직접 구현으로 원리를 익힌 뒤 **`deque`, `heapq`, `dict`, `set`, `bisect`, `functools.cache`** 같은 C 기반 표준 라이브러리를 적극 활용하세요.
- 코딩 테스트에서는 **`sys.stdin.readline`**, **출력 버퍼링(`"\n".join(...)`)**, **입력 크기별 복잡도 추정**, **2차원 리스트 초기화 주의** 같은 기본 습관이 합격률을 크게 높입니다.

---

## 연습문제

1. 입력 크기 `n = 200,000`인 정수 리스트에서 중복된 값이 존재하는지 판별해야 합니다. 이중 반복문(`O(n^2)`) 대신 어떤 자료구조와 표준 라이브러리 패턴을 사용해야 하는지 설명하고 코드로 작성해 보세요.
2. `heapq`는 최소 힙만 제공합니다. `(우선순위, 작업이름)` 튜플에서 **우선순위 숫자가 클수록 먼저** 꺼내지는 최대 우선순위 큐 함수를 작성해 보세요.
3. 2차원 리스트를 `grid = [[0] * 3] * 3`으로 만들었을 때 `grid[0][0] = 1`을 실행하면 어떤 일이 벌어지는지 확인하고, 올바른 초기화 방식으로 고쳐 보세요.
4. `sys.stdin.readline()`을 사용해 첫 줄의 `n`과 둘째 줄의 `n`개 공백 구분 정수를 읽어 정렬한 뒤 한 줄에 하나씩 빠르게 출력하는 템플릿 함수를 작성해 보세요.
5. `collections.Counter`를 활용해 문자열 리스트에서 가장 많이 등장한 상위 3개 단어와 그 빈도수를 출력하는 코드를 작성해 보세요.

---

📖 [◀ 이전: 18장. 그리디 알고리즘과 동적 프로그래밍 기초](ch18-그리디알고리즘과동적프로그래밍기초.md) | [목차](00-목차.md)
