# 부록

📖 [◀ 이전: 18장. 그리디 알고리즘과 동적 프로그래밍 기초](ch18-그리디알고리즘과동적프로그래밍기초.md) | [목차](00-목차.md)

---

이 부록은 1장부터 18장까지 학습한 자료구조와 알고리즘의 핵심 내용을 빠르게 찾아볼 수 있도록 정리한 치트시트입니다. 복잡도 총정리, Java Collections Framework(JCF) 대응표, 코딩 테스트 실전 입출력 팁(`BufferedReader` / `StringBuilder`), 그리고 다음 단계 학습을 위한 참고 자료를 담았습니다.

---

## A. 자료구조 시간·공간 복잡도 총정리

일반적인 구현 기준의 평균/최악 시간 복잡도와 공간 복잡도입니다.

| 자료구조 | 접근 | 탐색 | 삽입 | 삭제 | 공간 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 배열 (Array) | O(1) | O(n) | O(n) | O(n) | O(n) |
| 동적 배열 (`ArrayList`) | O(1) | O(n) | 끝: 분할상환 O(1) / 중간: O(n) | 끝: O(1) / 중간: O(n) | O(n) |
| 단일 연결 리스트 | O(n) | O(n) | 앞: O(1) / 중간: O(n) | 앞: O(1) / 중간: O(n) | O(n) |
| 이중 연결 리스트 (`LinkedList`) | O(n) | O(n) | 양 끝: O(1) / 중간: O(n) | 양 끝: O(1) / 중간: O(n) | O(n) |
| 스택 (`ArrayDeque`) | O(n) | O(n) | push: O(1) | pop: O(1) | O(n) |
| 큐 (`ArrayDeque`) | O(n) | O(n) | offer: O(1) | poll: O(1) | O(n) |
| 이진 탐색 트리 (BST, 평균) | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| 이진 탐색 트리 (BST, 편향 최악) | O(n) | O(n) | O(n) | O(n) | O(n) |
| 균형 트리 (`TreeMap` / `TreeSet`) | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| 힙 (`PriorityQueue`) | 최상단: O(1) | O(n) | offer: O(log n) | poll: O(log n) | O(n) |
| 해시 테이블 (`HashMap` / `HashSet`) | - | 평균 O(1) / 최악 O(n) | 평균 O(1) / 최악 O(n) | 평균 O(1) / 최악 O(n) | O(n) |

> **참고**: Java 8 이후 `HashMap`은 같은 버킷에 충돌하는 노드가 일정 개수(기본 8개) 이상 쌓이고 테이블 크기가 충분하면(기본 64) 연결 리스트를 레드-블랙 트리로 변환합니다. 덕분에 해시 충돌이 심한 최악의 경우에도 버킷 탐색이 O(log n)으로 완화됩니다.

---

## B. 정렬·탐색·그래프 알고리즘 복잡도 총정리

### 정렬 알고리즘

| 알고리즘 | 최선 | 평균 | 최악 | 공간 | 안정 정렬 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 버블 정렬 | O(n) | O(n^2) | O(n^2) | O(1) | 예 |
| 선택 정렬 | O(n^2) | O(n^2) | O(n^2) | O(1) | 아니오 |
| 삽입 정렬 | O(n) | O(n^2) | O(n^2) | O(1) | 예 |
| 병합 정렬 | O(n log n) | O(n log n) | O(n log n) | O(n) | 예 |
| 퀵 정렬 | O(n log n) | O(n log n) | O(n^2) | O(log n) | 아니오 |
| 힙 정렬 | O(n log n) | O(n log n) | O(n log n) | O(1) | 아니오 |
| 계수 정렬 | O(n + k) | O(n + k) | O(n + k) | O(k) | 예 |
| 기수 정렬 | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | 예 |
| TimSort (`Arrays.sort(Object[])`) | O(n) | O(n log n) | O(n log n) | O(n) | 예 |

### 탐색 및 그래프 알고리즘

| 알고리즘 | 전제 조건 | 시간 복잡도 | 공간 복잡도 |
| :--- | :--- | :--- | :--- |
| 선형 탐색 | 없음 | O(n) | O(1) |
| 이진 탐색 / Lower·Upper Bound | 정렬됨, 임의 접근 | O(log n) | O(1) |
| BFS (인접 리스트) | 가중치 없음(또는 동일) | O(V + E) | O(V) |
| DFS (인접 리스트) | 없음 | O(V + E) | O(V) |
| 다익스트라 (`PriorityQueue`) | 음수 가중치 없음 | O((V + E) log V) | O(V + E) |

---

## C. 자료구조·알고리즘 ↔ Java 표준 라이브러리(JCF) 대응표

직접 구현한 개념이 Java 표준 라이브러리에서 어떤 클래스와 메서드로 제공되는지 한눈에 정리했습니다.

| 개념 | 권장 JCF 클래스 / 메서드 | 비고 |
| :--- | :--- | :--- |
| 동적 배열 | `ArrayList<E>` | 기본 선택 리스트, 임의 접근 O(1) |
| 이중 연결 리스트 | `LinkedList<E>` | 노드 참조를 유지하지 않으면 삽입/삭제도 탐색 비용 발생 |
| 스택 (LIFO) | `Deque<E> s = new ArrayDeque<>()` | `Stack` 클래스는 레거시(동기화 오버헤드)이므로 지양 |
| 큐 (FIFO) | `Queue<E> q = new ArrayDeque<>()` | `LinkedList`보다 캐시 효율과 메모리 사용이 우수 |
| 덱 (양방향 큐) | `Deque<E> dq = new ArrayDeque<>()` | `addFirst`, `addLast`, `pollFirst`, `pollLast` |
| 최소 힙 / 우선순위 큐 | `PriorityQueue<E>` | 기본 최소 힙; 최대 힙은 `Comparator.reverseOrder()` |
| 해시 테이블 (Key-Value) | `HashMap<K, V>` | 순서 보장 필요 시 `LinkedHashMap` |
| 해시 집합 | `HashSet<E>` | 중복 제거 및 빠른 포함 여부 확인(`contains`) |
| 균형 이진 탐색 트리 (Map) | `TreeMap<K, V>` | 레드-블랙 트리, `floorKey`, `ceilingKey`, `subMap` 지원 |
| 균형 이진 탐색 트리 (Set) | `TreeSet<E>` | 정렬된 집합, `lower`, `higher`, `floor`, `ceiling` 지원 |
| 배열 정렬 | `Arrays.sort(...)` | 기본 타입: Dual-Pivot Quicksort, 객체: TimSort |
| 리스트 정렬 | `List.sort(Comparator)` / `Collections.sort` | 내부적으로 안정 정렬(TimSort) 수행 |
| 이진 탐색 | `Arrays.binarySearch` / `Collections.binarySearch` | 미발견 시 `-(삽입 위치) - 1` 반환 |
| 병렬 분할 정복 | `ForkJoinPool` / `RecursiveTask<V>` | Java 21에서 `AutoCloseable` 지원 |

---

## D. 코딩 테스트 실전 팁 (Java 21 기준)

Java는 JVM 언어 특성상 실행 속도와 메모리 사용량에서 입출력 병목이 자주 발생합니다. 시간 초과를 예방하기 위한 핵심 습관을 정리합니다.

### 1. 빠른 입출력: `BufferedReader` + `StringTokenizer` + `StringBuilder`

`Scanner`와 반복적인 `System.out.println` 호출은 입력이 10만 줄 이상만 되어도 시간 초과의 주범이 됩니다. 대신 다음 템플릿을 사용하세요.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.StringTokenizer;

public class FastIoTemplate {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringBuilder sb = new StringBuilder();

        String line = br.readLine();
        if (line == null || line.isBlank()) {
            return;
        }
        int n = Integer.parseInt(line.trim());

        StringTokenizer st = new StringTokenizer(br.readLine());
        long sum = 0;
        for (int i = 0; i < n; i++) {
            while (!st.hasMoreTokens()) {
                st = new StringTokenizer(br.readLine());
            }
            sum += Long.parseLong(st.nextToken());
        }

        sb.append(sum).append('\n');
        System.out.print(sb);
    }
}
```

### 2. 입력 크기별 목표 시간 복잡도 가이드

일반적으로 Java 기준 1초에 약 1억(10^8) 번 안팎의 단순 연산을 여유 있게 처리할 수 있다고 잡습니다.

| 입력 크기 (N) | 권장 시간 복잡도 | 주로 쓰이는 기법 |
| :--- | :--- | :--- |
| N <= 10 | O(N!) | 순열, 완전 탐색 |
| N <= 20 | O(2^N) | 백트래킹, 부분 집합, 비트마스크 |
| N <= 500 | O(N^3) | 플로이드-워셜, 3중 반복문 |
| N <= 3,000 | O(N^2) | 이중 반복문, 2차원 DP |
| N <= 100,000 | O(N log N) | 정렬, 이진 탐색, 우선순위 큐, 분할 정복 |
| N <= 1,000,000 | O(N) | 투 포인터, 슬라이딩 윈도우, 해시, 1차원 DP |
| N > 10^9 | O(log N) 또는 O(1) | 파라메트릭 서치, 수학 공식, 빠른 거듭제곱 |

### 3. 자주 발생하는 실수 체크리스트

- **오버플로**: 합계, 곱셈, 거리 누적값은 습관적으로 `long`을 사용하세요. `int`의 최댓값은 약 21억(`2.1 × 10^9`)입니다.
- **비교기 뺄셈**: `(a, b) -> a - b` 대신 항상 `Integer.compare(a, b)` 또는 `Long.compare(a, b)`를 사용하세요.
- **문자열 누적**: 반복문 안에서 `result += str`을 쓰면 매번 새 문자열을 복사해 O(n^2)이 됩니다. 반드시 `StringBuilder`를 사용하세요.
- **`ArrayDeque`와 `null`**: `ArrayDeque`는 `null` 원소 삽입을 허용하지 않습니다(`NullPointerException`).
- **재귀 깊이**: 정점이 10만 개 이상인 그래프 DFS나 깊은 재귀는 Java 기본 스택 크기에서 `StackOverflowError`가 발생할 수 있으므로 명시적 스택(`ArrayDeque`)을 고려하세요.
- **이진 탐색 정렬 확인**: `Arrays.binarySearch`를 호출하기 전에는 반드시 정렬 여부를 확인하세요.

### 4. 유용한 Java 21 문법 한 줄 요약

- **간결한 데이터 묶음**: `record Edge(int to, int weight) {}` — 보일러플레이트 없이 불변 노드를 정의합니다.
- **컬렉션 초기화**: `List.of(...)`, `Map.of(...)`, `Set.of(...)` — 불변 컬렉션을 간결하게 만듭니다.
- **배열·리스트 변환**: `Arrays.toString(arr)`, `Arrays.deepToString(matrix)` — 디버깅 출력을 한 줄로 끝낼 수 있습니다.
- **맵 빈도 카운팅**: `map.merge(key, 1, Integer::sum)` 또는 `map.getOrDefault(key, 0) + 1`
- **인접 리스트 초기화**: `List<List<Integer>> graph = new ArrayList<>();` 후 `n + 1`번 `graph.add(new ArrayList<>());`

---

## E. 참고 자료

### 도서

- Thomas H. Cormen 외, *Introduction to Algorithms (CLRS)* — 알고리즘의 이론적 기초와 증명을 다루는 표준 레퍼런스입니다.
- Robert Sedgewick, Kevin Wayne, *Algorithms (4th Edition)* — Java 구현 코드와 시각화가 뛰어난 자료구조·알고리즘 교과서입니다.
- Joshua Bloch, *Effective Java (3rd Edition)* — Java 컬렉션, 제네릭, `equals`/`hashCode`, `Comparable`을 올바르게 사용하는 실무 지침서입니다.
- 구종만, *알고리즘 문제 해결 전략* — 분할 정복, 그리디, DP, 그래프 사고법을 깊이 있게 다룹니다.

### 공식 문서 및 온라인 자료

- [Oracle Java 21 API Specification (`java.util`)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/package-summary.html) — `List`, `Map`, `Deque`, `PriorityQueue`, `Arrays`, `Collections`의 공식 명세와 계약 사항을 확인할 수 있습니다.
- [OpenJDK Source Code](https://github.com/openjdk/jdk) — `ArrayList`, `HashMap`, `TreeMap`, `TimSort`의 실제 구현을 직접 읽어볼 수 있습니다.
- 이 저장소의 [Java 기초부터 응용까지](../../Languages/Java/Java기초/00-목차.md) — 제네릭, 람다, 스트림, `record`, 컬렉션 문법을 복습하고 싶을 때 함께 참고하세요.

---

📖 [◀ 이전: 18장. 그리디 알고리즘과 동적 프로그래밍 기초](ch18-그리디알고리즘과동적프로그래밍기초.md) | [목차](00-목차.md)
