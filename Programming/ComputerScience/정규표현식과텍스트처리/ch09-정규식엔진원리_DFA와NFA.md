# 9장. 정규식 엔진 원리: DFA와 NFA

[◀ 이전: 8장. 치환, 분할과 실전 정규식 레시피](ch08-치환_분할과실전정규식레시피.md) | [📖 목차](00-목차.md) | [다음: 10장. 백트래킹 폭발, ReDoS와 성능 최적화 ▶](ch10-백트래킹폭발_ReDoS와성능최적화.md)

---

같은 정규 표현식이라도 Python의 `re` 모듈에서는 수 초 이상 걸리면서 Go의 `regexp`나 Rust의 `regex` 크레이트에서는 1밀리초도 걸리지 않는 일이 있습니다. 이 극적인 차이는 단순한 언어 속도 때문이 아니라 **정규식 엔진의 내부 알고리즘(유한 오토마타 모델)**이 근본적으로 다르기 때문입니다.

이번 장에서는 정규 표현식의 이론적 토대인 **유한 오토마타(Finite Automaton)**, **톰슨 구성법(Thompson Construction)**, 그리고 **NFA(비결정적 유한 오토마타)와 DFA(결정적 유한 오토마타)**의 차이를 이해하고, 직접 Python으로 미니 Thompson NFA 엔진을 구현해 봅니다.

---

## 9.1 정규 언어와 유한 오토마타

수학적으로 순수 정규 표현식은 **연결(concatenation)**, **선택(`|`, alternation)**, **클리니 스타(`*`, Kleene star)** 세 가지 연산으로 정의되는 **정규 언어(regular language)**를 기술합니다. 모든 순수 정규 표현식은 그와 정확히 같은 문자열 집합을 인식하는 **유한 오토마타(state machine)**로 변환할 수 있습니다.

유한 오토마타는 다음 다섯 가지 요소로 구성됩니다.

- **상태 집합($Q$)**: 엔진이 머무를 수 있는 유한한 상태들
- **입력 알파벳($\Sigma$)**: 처리할 문자 집합
- **전이 함수($\delta$)**: 현재 상태와 입력 문자로 다음 상태를 결정하는 규칙
- **시작 상태($q_0$)**: 매칭을 시작하는 상태
- **수락 상태 집합($F$)**: 매칭 성공으로 간주하는 상태들

### DFA와 NFA의 핵심 차이

| 구분 | DFA (Deterministic FA) | NFA (Non-deterministic FA) |
| :--- | :--- | :--- |
| 상태 전이 | (상태, 입력 문자)마다 **정확히 1개**의 다음 상태 | 여러 개의 다음 상태 가능, **ε(입실론) 전이** 허용 |
| 실행 시간 (문자열 길이 $n$, 패턴 길이 $m$) | 항상 **$O(n)$** (입력 문자를 한 번씩만 읽음) | 시뮬레이션 방식: **$O(n \times m)$** / 백트래킹 방식: 최악 **$O(2^n)$** |
| 메모리(상태 수) | 최악의 경우 $O(2^m)$ (상태 폭발 가능) | 항상 **$O(m)$** (패턴 길이에 비례) |
| 역참조(`\1`)·Lookaround | 순수 DFA로는 지원 불가 | 백트래킹 NFA에서 쉽게 지원 |
| 대표 엔진 | `awk`, `egrep`, `re2` (하이브리드), `Rust regex` | Python `re`, PCRE, Java, JS, .NET, Perl |

> [!NOTE]
> 실무에서 **RE2**, **Rust `regex`**, **ripgrep** 같은 현대적 엔진들은 보통 순수 DFA 하나만 쓰지 않습니다. 메모리를 아끼기 위해 기본은 NFA를 **온더플라이(lazy) DFA**로 캐싱하거나 **Thompson NFA 시뮬레이션**을 수행하는 하이브리드 전략을 취합니다.

---

## 9.2 톰슨 구성법(Thompson Construction)

켄 톰슨(Ken Thompson)이 1968년에 고안한 알고리즘으로, 어떤 정규 표현식이든 **패턴 길이에 비례하는 작은 NFA 조각(fragment)**으로 조립할 수 있습니다.

각 조각은 **하나의 시작 상태**와 **하나의 수락 상태**를 가지며, 세 가지 기본 규칙으로 조합합니다.

```mermaid
flowchart LR
    subgraph 리터럴 a
        A1((S)) -- a --> A2(((E)))
    end
    subgraph 연결 AB
        B1((S)) -- A --> B2((.)) -- B --> B3(((E)))
    end
    subgraph 선택 A|B
        C1((S)) -- ε --> C2((.)) -- A --> C3((.)) -- ε --> C6(((E)))
        C1 -- ε --> C4((.)) -- B --> C5((.)) -- ε --> C6
    end
```

그리고 반복(클리니 스타 `A*`)은 다음과 같이 루프와 우회 경로를 ε(문자 소비 없는 공전이)로 연결합니다.

```mermaid
flowchart LR
    S((S)) -- ε --> A_in((.))
    A_in -- A --> A_out((.))
    A_out -- ε --> A_in
    A_out -- ε --> E(((E)))
    S -- ε --> E
```

`A+`(1회 이상)는 `S → A_in` 우회선만 없으면 되고, `A?`(0 또는 1회)는 `A_out → A_in` 역방향 루프만 없으면 됩니다.

---

## 9.3 두 가지 NFA 실행 전략: 백트래킹 vs 병렬 시뮬레이션

같은 NFA 그래프를 가지고도 엔진은 두 가지 완전히 다른 방식으로 실행할 수 있습니다.

1. **백트래킹 NFA (Perl, Python `re`, JS, Java)**
   - 선택지가 여러 개일 때 **한 갈래를 먼저 끝까지** 탐색합니다(DFS).
   - 실패하면 직전 분기점으로 **되돌아가(backtrack)** 다른 갈래를 시도합니다.
   - 구현이 직관적이고 캡처 그룹·역참조(`\1`)·전후방탐색을 추가하기 쉽지만, 입력 문자열에 따라 **지수 시간($O(2^n)$)**이 걸릴 수 있습니다(10장 주제).
2. **Thompson NFA 시뮬레이션 (Go `regexp`, RE2, awk)**
   - 입력 문자 하나를 읽을 때마다 **현재 도달 가능한 모든 상태 집합을 동시에** 추적합니다(BFS 성격).
   - 어떤 상태 집합에서도 중복 상태는 제거하므로, 상태 수가 절대 $m$(패턴 길이)을 넘지 않습니다.
   - 따라서 최악의 입력이 들어와도 **항상 $O(n \times m)$** 선형 시간 내에 매칭이 끝납니다.

```mermaid
flowchart TD
    P[정규 표현식 입력] --> T[Thompson NFA 그래프 생성]
    T --> B["백트래킹 방식 (Python re, PCRE)"]
    T --> S["Thompson 시뮬레이션 (RE2, Go regexp)"]
    T --> D["부분집합 구성법 → DFA (lex, grep)"]
    B --> B1["장점: 역참조/Lookaround 지원\n단점: 최악 O(2^n) ReDoS 위험"]
    S --> S1["장점: 항상 O(n×m) 보장\n단점: 역참조 미지원"]
    D --> D1["장점: 항상 O(n) 초고속\n단점: 상태 폭발 메모리 위험"]
```

---

## 9.4 Python으로 직접 만드는 미니 Thompson NFA 엔진

이론을 손으로 확인해 보기 위해, 리터럴 문자, 연결(명시적 `.` 연산자), 선택(`|`), 클리니 스타(`*`), 괄호(`()`)를 지원하는 미니 **Thompson NFA 엔진**을 작성해 봅시다.

```python
from dataclasses import dataclass, field


@dataclass(eq=False)
class State:
    char: str | None = None          # None이면 ε 전이
    out: State | None = None
    out1: State | None = None
    last_list: int = 0               # 중복 상태 방지용 방문 스탬프


@dataclass
class Frag:
    start: State
    out: list[tuple[State, str]] = field(default_factory=list)


def patch(arrows: list[tuple[State, str]], target: State) -> None:
    for state, attr in arrows:
        setattr(state, attr, target)


def to_postfix(regex: str) -> str:
    """중위 표기 정규식(명시적 연결 '.' 사용)을 후위 표기법으로 변환."""
    prec = {"*": 3, ".": 2, "|": 1}
    output: list[str] = []
    stack: list[str] = []
    for ch in regex:
        if ch == "(":
            stack.append(ch)
        elif ch == ")":
            while stack and stack[-1] != "(":
                output.append(stack.pop())
            stack.pop()
        elif ch in prec:
            while stack and stack[-1] != "(" and prec[stack[-1]] >= prec[ch]:
                output.append(stack.pop())
            stack.append(ch)
        else:
            output.append(ch)
    while stack:
        output.append(stack.pop())
    return "".join(output)


def compile_nfa(regex: str) -> State:
    """후위 표기법으로부터 Thompson NFA 시작 상태를 생성."""
    postfix = to_postfix(regex)
    stack: list[Frag] = []
    for ch in postfix:
        if ch == ".":  # 연결
            e2, e1 = stack.pop(), stack.pop()
            patch(e1.out, e2.start)
            stack.append(Frag(e1.start, e2.out))
        elif ch == "|":  # 선택
            e2, e1 = stack.pop(), stack.pop()
            s = State(char=None, out=e1.start, out1=e2.start)
            stack.append(Frag(s, e1.out + e2.out))
        elif ch == "*":  # 클리니 스타
            e = stack.pop()
            s = State(char=None, out=e.start)
            patch(e.out, s)
            stack.append(Frag(s, [(s, "out1")]))
        else:  # 리터럴
            s = State(char=ch)
            stack.append(Frag(s, [(s, "out")]))
    final = stack.pop()
    accept = State(char="MATCH")
    patch(final.out, accept)
    return final.start


def add_state(state_list: list[State], s: State | None, list_id: int) -> None:
    if s is None or s.last_list == list_id:
        return
    s.last_list = list_id
    if s.char is None:  # ε 전이는 재귀적으로 따라감
        add_state(state_list, s.out, list_id)
        add_state(state_list, s.out1, list_id)
    else:
        state_list.append(s)


def match_nfa(start: State, text: str) -> bool:
    """Thompson NFA 병렬 시뮬레이션: 항상 O(n * m) 보장."""
    list_id = 1
    current: list[State] = []
    add_state(current, start, list_id)

    for ch in text:
        list_id += 1
        next_states: list[State] = []
        for s in current:
            if s.char == ch:
                add_state(next_states, s.out, list_id)
        current = next_states
        if not current:
            return False

    return any(s.char == "MATCH" for s in current)


if __name__ == "__main__":
    # 패턴: (a|b)*.a.b.b  ==  (a|b)*abb
    nfa = compile_nfa("(a|b)*.a.b.b")
    for sample in ["abb", "aabb", "bababb", "aba", "abbb"]:
        print(f"{sample!r:10s} -> {match_nfa(nfa, sample)}")

    # 백트래킹 엔진이 폭발하는 패턴 (a*)*b 도 즉시 처리!
    evil_nfa = compile_nfa("(a*)*.b")
    print(f"{'a'*30!r} -> {match_nfa(evil_nfa, 'a' * 30)}")
```

실행 결과:

```text
'abb'      -> True
'aabb'     -> True
'bababb'   -> True
'aba'      -> False
'abbb'     -> False
'aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa' -> False
```

`'a' * 30`이라는 문자열에 `(a*)*b` 패턴을 매칭해도 순식간에 `False`를 반환합니다. `last_list` 스탬프 덕분에 같은 ε 상태를 중복으로 따라가지 않기 때문입니다.

---

## 9.5 부분집합 구성법(Subset Construction): NFA를 DFA로 변환

모든 상태 집합 $\{q_1, q_2, \dots\}$을 하나의 **새로운 DFA 상태**로 묶으면 NFA를 DFA로 변환할 수 있습니다. 이것이 **부분집합 구성법(subset construction)**입니다.

예를 들어 `(a|b)*abb`의 NFA를 DFA로 변환하면 4개의 상태만으로 완벽히 동작합니다.

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q1: a
    q0 --> q0: b
    q1 --> q1: a
    q1 --> q2: b
    q2 --> q1: a
    q2 --> q3: b
    q3 --> q1: a
    q3 --> q0: b
    q3 --> [*]
```

DFA 실행 코드는 단순한 테이블 조회(또는 `while` 루프)입니다. 분기 탐색도, 스택도, 백트래킹도 없습니다. 다만 패턴에 `a.{20}b`처럼 긴 고정 거리가 포함되면 DFA 상태 수가 기하급수적으로 커질 수 있어, 실전 엔진에서는 **필요할 때만 상태를 만들고 캐시 크기를 제한하는 Lazy DFA** 방식을 채택합니다.

---

## 9.6 엔진 선택 실무 가이드

| 엔진 / 도구 | 내부 방식 | 선형 시간 보장 | 역참조(`\1`)·Lookaround | 추천 용도 |
| :--- | :--- | :---: | :---: | :--- |
| Python `re` | 백트래킹 NFA | ✗ | ✓ | 일반적인 텍스트 파싱, 복잡한 추출 |
| `google-re2` (Python 바인딩) | Thompson NFA / Lazy DFA | ✓ | ✗ | 사용자 입력 기반 정규식, 대규모 로그 필터 |
| Go `regexp` | RE2 계열 (Thompson NFA) | ✓ | ✗ | 서버·클라우드 환경에서 안전한 매칭 |
| Rust `regex` / `ripgrep` | 하이브리드 (Prefilter + DFA/NFA) | ✓ | ✗ | 초고속 대용량 파일·코드베이스 검색 |
| JavaScript `RegExp` | 백트래킹 NFA | ✗ | ✓ | 브라우저/Node.js UI 검증 (ReDoS 주의) |
| PCRE2 | 백트래킹 NFA + JIT + 원자적 그룹 | 조건부 | ✓ | 고성능이면서 고급 문법이 필요한 경우 |

> [!TIP]
> "이 엔진이 백트래킹인지 아닌지"는 **역참조 `\1`을 지원하는지** 확인하는 것만으로도 90% 이상 맞힐 수 있습니다. 순수 DFA/Thompson NFA는 역참조를 지원할 수 없기 때문입니다. (단, 2020년대 일부 엔진은 역참조가 *없는* 패턴에 한해 선형 엔진으로 자동 전환하기도 합니다.)

---

## 요약

- 순수 정규 표현식은 연결, 선택(`|`), 클리니 스타(`*`)의 조합으로 유한 오토마타(DFA/NFA)와 수학적으로 동치입니다.
- **DFA**는 항상 $O(n)$으로 가장 빠르지만 상태 폭발 위험이 있고, **백트래킹 NFA**는 표현력이 높지만 최악의 경우 $O(2^n)$ 지수 시간이 걸릴 수 있습니다.
- **Thompson NFA 시뮬레이션**은 중복 상태를 제거하며 병렬로 상태를 추적하므로 최악의 입력에서도 항상 $O(n \times m)$ 선형 시간을 보장합니다.
- 사용자가 직접 입력하는 패턴이나 신뢰할 수 없는 텍스트를 처리할 때는 엔진의 백트래킹 특성을 반드시 고려해야 합니다.

---

## 연습문제

1. **오토마타 추적**: 위 9.5절의 `(a|b)*abb` DFA 다이어그램에서 입력 문자열 `"aabababb"`를 한 글자씩 읽을 때 거치는 상태 순서(`q0 -> ...`)를 적어 보고 수락 여부를 판별하세요.
2. **엔진 확장**: 9.4절의 `compile_nfa` 함수에 **1회 이상 반복(`+`)** 연산자와 **선택적 존재(`?`)** 연산자를 추가하고 `(a+|b)?.c` 패턴으로 테스트해 보세요.
3. **역참조와 정규 언어**: 정규 표현식의 역참조(`\1`)가 왜 순수 DFA나 유한 오토마타로 구현될 수 없는지(상태가 유한해야 한다는 제약과 연결하여) 설명하세요.
4. **엔진 선택 판단**: 다음 두 요구사항에 각각 어떤 엔진 유형(백트래킹 NFA vs Thompson NFA/DFA)이 더 적합한지 이유와 함께 답하세요.
   - (a) 멀티 테넌트 SaaS에서 사용자가 직접 작성한 필터 정규식으로 수백만 건의 로그를 검색
   - (b) 내부 배치 스크립트에서 HTML의 여는 태그와 닫는 태그가 같은지(`\1`) 한 번만 점검

---

[◀ 이전: 8장. 치환, 분할과 실전 정규식 레시피](ch08-치환_분할과실전정규식레시피.md) | [📖 목차](00-목차.md) | [다음: 10장. 백트래킹 폭발, ReDoS와 성능 최적화 ▶](ch10-백트래킹폭발_ReDoS와성능최적화.md)
