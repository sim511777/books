# 부록

📖 [◀ 이전: 18장. 그리디 알고리즘과 동적 프로그래밍 기초](ch18-그리디알고리즘과동적프로그래밍기초.md) | [목차](00-목차.md)

---

이 부록은 본문 1~18장에서 다룬 핵심 내용을 한눈에 찾아볼 수 있도록 정리한 참고 자료입니다. 주요 자료구조와 정렬 알고리즘의 복잡도, 직접 구현한 개념과 **C++20 STL**의 대응 관계, 코딩 테스트 실전 팁, 그리고 심화 학습을 위한 참고 자료를 담았습니다.

---

## A. 자료구조 및 알고리즘 복잡도 총정리

### A.1 주요 자료구조 복잡도

| 자료구조 | 접근(Access) | 탐색(Search) | 삽입(Insert) | 삭제(Delete) | 공간 |
| --- | --- | --- | --- | --- | --- |
| 정적 배열 (`std::array`) | `O(1)` | `O(N)` | - | - | `O(N)` |
| 동적 배열 (`std::vector`) | `O(1)` | `O(N)` | 끝 평균 `O(1)`, 중간 `O(N)` | 끝 `O(1)`, 중간 `O(N)` | `O(N)` |
| 이중 연결 리스트 (`std::list`) | `O(N)` | `O(N)` | 위치 알면 `O(1)` | 위치 알면 `O(1)` | `O(N)` |
| 스택 (`std::stack`) | 맨 위 `O(1)` | `O(N)` | 맨 위 `O(1)` | 맨 위 `O(1)` | `O(N)` |
| 큐 (`std::queue`) | 앞/뒤 `O(1)` | `O(N)` | 뒤 `O(1)` | 앞 `O(1)` | `O(N)` |
| 덱 (`std::deque`) | `O(1)` | `O(N)` | 앞/뒤 `O(1)` | 앞/뒤 `O(1)` | `O(N)` |
| 이진 힙 (`std::priority_queue`) | 최대/최소 `O(1)` | `O(N)` | `O(log N)` | `O(log N)` | `O(N)` |
| 단순 BST (불균형 최악) | - | `O(N)` | `O(N)` | `O(N)` | `O(N)` |
| 균형 BST (`std::set`, `std::map`) | - | `O(log N)` | `O(log N)` | `O(log N)` | `O(N)` |
| 해시 테이블 (`std::unordered_map`) | - | 평균 `O(1)` / 최악 `O(N)` | 평균 `O(1)` / 최악 `O(N)` | 평균 `O(1)` / 최악 `O(N)` | `O(N)` |

### A.2 정렬 알고리즘 비교

| 알고리즘 | 최선 | 평균 | 최악 | 추가 공간 | 안정 정렬 | 비고 |
| --- | --- | --- | --- | --- | --- | --- |
| 버블 정렬 | `O(N)` | `O(N^2)` | `O(N^2)` | `O(1)` | 예 | 학습용 |
| 선택 정렬 | `O(N^2)` | `O(N^2)` | `O(N^2)` | `O(1)` | 아니오 | 교환 횟수 최소화(`O(N)`) |
| 삽입 정렬 | `O(N)` | `O(N^2)` | `O(N^2)` | `O(1)` | 예 | 거의 정렬된 작은 배열에서 매우 빠름 |
| 병합 정렬 | `O(N log N)` | `O(N log N)` | `O(N log N)` | `O(N)` | 예 | 최악에도 일정한 성능, 연결 리스트에 유리 |
| 퀵 정렬 | `O(N log N)` | `O(N log N)` | `O(N^2)` | 평균 `O(log N)` | 아니오 | 캐시 친화적, 피벗 선택 중요 |
| 힙 정렬 | `O(N log N)` | `O(N log N)` | `O(N log N)` | `O(1)` | 아니오 | 제자리 정렬, 최악 `O(N log N)` 보장 |
| 계수 정렬 | `O(N + K)` | `O(N + K)` | `O(N + K)` | `O(K)` | 예 | 정수 범위 `K`가 작을 때만 유리 |
| `std::sort` | `O(N log N)` | `O(N log N)` | `O(N log N)` | `O(log N)` | 아니오 | 보통 Introsort (퀵+힙+삽입) |
| `std::stable_sort` | `O(N log N)` | `O(N log N)` | `O(N log^2 N)` 또는 `O(N log N)` | `O(N)`(부족 시 `O(1)`) | 예 | 보통 병합 정렬 기반 |

### A.3 탐색 및 그래프 알고리즘 복잡도

| 알고리즘 | 시간 복잡도 | 공간 복잡도 | 전제/특징 |
| --- | --- | --- | --- |
| 선형 탐색 (`std::find`) | `O(N)` | `O(1)` | 정렬 불필요 |
| 이진 탐색 (`std::lower_bound`) | `O(log N)` | `O(1)` | 정렬된 임의 접근 구간 필수 |
| BFS (인접 리스트) | `O(V + E)` | `O(V)` | 가중치 없는 그래프 최단 거리 |
| DFS (인접 리스트) | `O(V + E)` | `O(V)` | 연결 요소, 사이클 판별, 위상 정렬 |
| BFS/DFS (인접 행렬) | `O(V^2)` | `O(V^2)` | 밀집 그래프에 유리 |

### A.4 입력 크기 `N`으로 가늠하는 허용 시간 복잡도 (1초 기준, 약 `10^8` 연산)

| 입력 크기 `N` | 일반적으로 통과 가능한 최대 복잡도 | 대표 알고리즘 |
| --- | --- | --- |
| `N <= 10 ~ 12` | `O(N!)` | 순열 완전 탐색 |
| `N <= 20 ~ 25` | `O(2^N)` | 부분 집합, 비트마스크 DP |
| `N <= 100` | `O(N^3)` | 플로이드-워셜, 3중 반복문 |
| `N <= 5,000` | `O(N^2)` | 이중 반복문, 2차원 DP |
| `N <= 200,000` | `O(N log N)` | 정렬, 이진 탐색, 우선순위 큐, 분할 정복 |
| `N <= 1,000,000` | `O(N)` | 투 포인터, 해시 테이블, 선형 DP |
| `N <= 10^9` 이상 | `O(log N)` 또는 `O(1)` | 매개변수 탐색, 수학/분할 정복 거듭제곱 |

---

## B. C++ STL 대응표

### B.1 자료구조 → STL 컨테이너

| 본문 개념 | 권장 STL 컨테이너 | 헤더 | 핵심 멤버 함수 |
| --- | --- | --- | --- |
| 동적 배열 (3장) | `std::vector<T>` | `<vector>` | `push_back`, `emplace_back`, `reserve`, `operator[]` |
| 정적 배열 (3장) | `std::array<T, N>` | `<array>` | `size`, `at`, `data`, `fill` |
| 이중 연결 리스트 (4장) | `std::list<T>` | `<list>` | `push_front`, `push_back`, `splice`, `erase` |
| 단일 연결 리스트 (4장) | `std::forward_list<T>` | `<forward_list>` | `push_front`, `insert_after`, `erase_after` |
| 스택 (5장) | `std::stack<T>` | `<stack>` | `push`, `pop`, `top`, `empty` |
| 큐 (6장) | `std::queue<T>` | `<queue>` | `push`, `pop`, `front`, `back` |
| 양방향 큐 / 덱 (6장) | `std::deque<T>` | `<deque>` | `push_front`, `push_back`, `pop_front`, `pop_back` |
| 균형 이진 탐색 트리 (8~9장) | `std::set<T>`, `std::map<K, V>` | `<set>`, `<map>` | `insert`, `find`, `lower_bound`, `upper_bound` |
| 중복 허용 균형 트리 (8~9장) | `std::multiset<T>`, `std::multimap<K, V>` | `<set>`, `<map>` | `insert`, `equal_range`, `erase` |
| 힙 / 우선순위 큐 (10장) | `std::priority_queue<T>` | `<queue>` | `push`, `pop`, `top` (기본은 최대 힙) |
| 해시 집합 / 맵 (11장) | `std::unordered_set<T>`, `std::unordered_map<K, V>` | `<unordered_set>`, `<unordered_map>` | `insert`, `find`, `contains`(C++20) |

> **참고 (최소 힙 선언)**: `std::priority_queue`는 기본적으로 **최대 힙**입니다. 최소 힙이 필요하면 다음과 같이 선언합니다.
>
> `std::priority_queue<int, std::vector<int>, std::greater<>> min_pq;`

### B.2 알고리즘 → STL 함수 (`<algorithm>`, `<numeric>`)

| 목적 | 표준 함수 | C++20 Ranges 버전 | 비고 |
| --- | --- | --- | --- |
| 일반 정렬 | `std::sort` | `std::ranges::sort` | 불안정, `O(N log N)` |
| 안정 정렬 | `std::stable_sort` | `std::ranges::stable_sort` | 동률 순서 보존 |
| 부분 정렬 | `std::partial_sort` | `std::ranges::partial_sort` | 상위 `K`개만 정렬 |
| K번째 원소 | `std::nth_element` | `std::ranges::nth_element` | 평균 `O(N)` |
| 선형 탐색 | `std::find`, `std::find_if` | `std::ranges::find`, `find_if` | `O(N)` |
| 이진 탐색(존재 여부) | `std::binary_search` | `std::ranges::binary_search` | `bool` 반환 |
| 하한/상한 탐색 | `std::lower_bound`, `std::upper_bound` | `std::ranges::lower_bound`, `upper_bound` | 반복자 반환 |
| 중복 제거 | `std::unique` + `erase` | `std::ranges::unique` + `erase` | 사전 정렬 필수 |
| 합계 | `std::accumulate` | `std::accumulate` (`<numeric>`) | 초기값 타입 주의(`0LL`) |
| 최대/최소 원소 | `std::max_element`, `std::min_element` | `std::ranges::max_element` | 반복자 반환 |
| 오버플로우 없는 중간값 | `std::midpoint` (`<numeric>`) | - | C++20 추가 |
| 최대공약수/최소공배수 | `std::gcd`, `std::lcm` (`<numeric>`) | - | C++17 추가 |
| 다음 순열 | `std::next_permutation` | `std::ranges::next_permutation` | 사전 순 다음 순열 |

---

## C. 코딩 테스트 실전 팁 (C++20)

### C.1 빠른 입출력 기본 템플릿

표준 입출력(`std::cin`, `std::cout`)은 기본적으로 C 표준 입출력(`scanf`, `printf`)과 동기화되어 있어 대량 입력에서 느려질 수 있습니다. `main()` 시작 부분에 아래 두 줄을 추가하고, 줄바꿈은 `std::endl` 대신 `'\n'`을 사용하세요.

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <queue>
#include <string>
#include <vector>

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    // 문제 풀이 코드 작성
    // 출력 시 std::endl 대신 '\n' 사용
    return 0;
}
```

### C.2 자주 발생하는 실수 체크리스트

1. **정수 오버플로우**:
   - `int`의 최댓값은 약 `2.1 * 10^9`입니다. 합계, 곱셈, 거리 누적, 역순 쌍 개수는 **`long long`**(약 `9.2 * 10^18`)을 사용하세요.
   - `std::accumulate(v.begin(), v.end(), 0)`은 초기값이 `int`이므로 결과가 `int`로 잘립니다. 반드시 **`0LL`**을 넘기세요.
2. **부호 없는 정수(`size_t`)와 뺄셈**:
   - `v.size()`는 `std::size_t`입니다. 빈 벡터에서 `v.size() - 1`을 하면 매우 큰 양수가 됩니다. 비교 전에 `v.empty()`를 확인하거나 `std::ssize(v)`(C++20)를 사용하세요.
3. **비교 함수의 엄격한 약한 순서(Strict Weak Ordering)**:
   - `std::sort`의 비교자에서 `<=`나 `>=`를 쓰면 **정의되지 않은 동작(UB)**이 발생해 런타임 에러가 납니다. 반드시 **`<` 또는 `>`**만 사용하세요.
4. **연관 컨테이너의 탐색 함수**:
   - `std::set`/`std::map`에서는 `std::lower_bound(s.begin(), s.end(), x)` 대신 멤버 함수 `s.lower_bound(x)`를 호출하세요.
5. **테스트 케이스 초기화 누락**:
   - 여러 테스트 케이스를 도는 문제에서는 전역 변수, 방문 배열, DP 테이블을 매 케이스 시작 시 반드시 초기화하세요.
6. **배열 크기 및 재귀 깊이**:
   - 큰 배열(`10^6` 이상)은 스택 오버플로우를 피하기 위해 지역 변수 대신 `std::vector`로 힙에 할당하세요.

### C.3 권장 문제 풀이 루틴

1. **제약 조건 확인**: `N`의 크기, 값의 범위(음수 포함 여부, `long long` 필요 여부), 시간/메모리 제한을 먼저 읽습니다.
2. **경계 사례(Edge Case) 구상**: `N = 0`, `N = 1`, 모든 원소가 같을 때, 이미 정렬되었을 때, 역순일 때를 떠올립니다.
3. **알고리즘 선택 및 복잡도 검증**: A.4절 표를 기준으로 구현 전에 시간 복잡도가 제한 안에 드는지 확인합니다.
4. **모듈화된 작성과 검증**: 입력 처리와 핵심 로직을 함수로 분리하면 디버깅이 훨씬 수월합니다.

---

## D. 참고 자료

### 도서

- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein, *Introduction to Algorithms (CLRS)* — 자료구조와 알고리즘의 표준 이론서.
- Robert Sedgewick, Kevin Wayne, *Algorithms* — 직관적인 설명과 시각화가 뛰어난 고전 교재.
- Antti Laaksonen, *Competitive Programmer's Handbook* — 코딩 테스트와 알고리즘 문제 해결을 위한 무료 PDF 입문서.
- Bjarne Stroustrup, *A Tour of C++ (3rd Edition)* — 현대 C++20의 핵심 기능과 STL을 빠르게 익히기 좋은 책.

### 온라인 레퍼런스

- **cppreference.com** (`https://en.cppreference.com`) — C++20 표준 라이브러리 컨테이너, 알고리즘, 복잡도 보장의 가장 정확한 문서.
- **CP-Algorithms** (`https://cp-algorithms.com`) — 그래프, DP, 자료구조, 수학 알고리즘의 상세한 해설과 C++ 구현 모음.
- **VisuAlgo** (`https://visualgo.net`) — 정렬, 힙, 트리, 그래프 탐색 등을 단계별 애니메이션으로 시각화해 볼 수 있는 사이트.

### 문제 풀이 연습 플랫폼

- **백준 온라인 저지 (BOJ)** (`https://www.acmicpc.net`) — 국내 최대 규모의 알고리즘 문제 아카이브 및 단계별 학습 지원.
- **프로그래머스** (`https://programmers.co.kr`) — 실무형·기업 코딩 테스트 대비 문제와 깔끔한 웹 IDE.
- **LeetCode** (`https://leetcode.com`) — 해외/글로벌 IT 기업 기술 면접 대비에 적합한 유형별 문제 모음.

### 이 저장소의 연계 도서

- [C++ 기초부터 응용까지](../../Languages/Cpp/Cpp기초/00-목차.md) — 현대 C++ 문법, 스마트 포인터, 템플릿 복습용.

---

📖 [◀ 이전: 18장. 그리디 알고리즘과 동적 프로그래밍 기초](ch18-그리디알고리즘과동적프로그래밍기초.md) | [목차](00-목차.md)
