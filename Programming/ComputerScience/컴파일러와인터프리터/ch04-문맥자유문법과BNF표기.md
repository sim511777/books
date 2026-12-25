# 4장. 문맥 자유 문법과 BNF 표기

[◀ 이전: 3장. 어휘 분석과 렉서 구현](ch03-어휘분석과렉서구현.md) | [📖 목차](00-목차.md) | [다음: 5장. 재귀 하강 파서와 연산자 우선순위 ▶](ch05-재귀하강파서와연산자우선순위.md)

---

어휘 분석기(렉서)가 소스 코드의 문자 스트림을 의미 있는 토큰(Token) 열로 변환했다면, 이제 이 토큰들이 **언어의 문법에 맞게 배열되었는지** 검증하고 구조화할 차례입니다. 이 과정을 **구문 분석(Syntax Analysis, Parsing)**이라고 합니다.

구문 분석기를 작성하기 전에 반드시 선행되어야 하는 작업이 있습니다. 바로 **"우리 언어가 허용하는 모든 올바른 프로그램의 형태"**를 모호함 없이 수학적으로 기술하는 것입니다. 정규 표현식(Regular Expression)만으로는 중첩된 괄호나 재귀적인 표현식을 표현할 수 없기 때문에, 프로그래밍 언어 설계에서는 **문맥 자유 문법(Context-Free Grammar, CFG)**과 **BNF/EBNF 표기법**을 사용합니다.

이 장에서는 촘스키 위계 속에서 문맥 자유 문법이 차지하는 위치를 이해하고, BNF·EBNF 표기법, 모호성(Ambiguity) 해결, 좌재귀(Left Recursion) 제거, 그리고 **LoxMini 언어의 공식 EBNF 문법 명세**를 완성해 봅니다.

---

## 4.1 정규 언어의 한계와 문맥 자유 문법

3장에서 다룬 렉서는 식별자, 숫자 리터럴, 키워드 같은 **어휘 규칙**을 처리했습니다. 이런 규칙은 유한 오토마타(Finite Automaton)나 정규 표현식으로 완벽하게 표현할 수 있습니다. 하지만 프로그래밍 언어의 **구문 규칙**은 다릅니다.

### 중첩 구조는 정규 표현식으로 표현할 수 없다

다음 수식을 생각해 봅시다.

```text
((((1 + 2) * 3) - 4) / 5)
```

여는 괄호 `(`가 나타난 횟수만큼 정확히 닫는 괄호 `)`가 짝을 이루어야 올바른 수식입니다. 유한 오토마타는 상태(State)의 개수가 유한하기 때문에 "임의의 깊이 `n`만큼 열린 괄호의 개수"를 기억할 수 없습니다. 이러한 언어 $L = \{ (^n )^n \mid n \ge 1 \}$은 정규 언어가 아니며, 스택(Stack) 메모리가 결합된 **푸시다운 오토마타(Pushdown Automaton)**가 필요합니다.

### 촘스키 위계(Chomsky Hierarchy)에서의 위치

| 유형 | 언어 계층 | 문법 제약 | 인식 기계 | 컴파일러 단계 |
| :--- | :--- | :--- | :--- | :--- |
| Type 3 | 정규 언어 (Regular) | `A → aB` 또는 `A → a` | 유한 오토마타 (DFA/NFA) | 어휘 분석 (렉서) |
| **Type 2** | **문맥 자유 언어 (Context-Free)** | **`A → α` (좌변이 단일 비단말 기호)** | **푸시다운 오토마타 (PDA)** | **구문 분석 (파서)** |
| Type 1 | 문맥 의존 언어 (Context-Sensitive) | `αAβ → αγβ` | 선형 유계 오토마타 (LBA) | 의미 분석 (타입 검사 등) |
| Type 0 | 재귀 열거 가능 언어 | 제약 없음 | 튜링 기계 | 일반 계산 모델 |

> [!NOTE]
> 프로그래밍 언어의 전체 규칙이 순수한 문맥 자유 문법만으로 표현되는 것은 아닙니다. "변수를 사용하기 전에 먼저 선언해야 한다"거나 "정수형 변수에 문자열을 대입할 수 없다" 같은 규칙은 주변 문맥에 의존합니다. 따라서 컴파일러는 구문 분석 단계에서 CFG로 프로그램의 **형태**를 검증하고, 이후 의미 분석 단계(10장)에서 문맥 의존 규칙을 검증합니다.

### 문맥 자유 문법의 4요소

수학적으로 문맥 자유 문법 $G$는 4튜플 $G = (N, \Sigma, P, S)$로 정의됩니다.

- **$N$ (Non-terminals, 비단말 기호)**: 문법 규칙으로 더 확장될 수 있는 추상적인 구문 범주입니다. 예: `expression`, `statement`, `term`
- **$\Sigma$ (Terminals, 단말 기호)**: 더 이상 분해할 수 없는 실제 토큰입니다. 예: `NUMBER`, `PLUS`, `"if"`, `";"`
- **$P$ (Productions, 생성 규칙)**: 하나의 비단말 기호를 단말·비단말 기호의 열로 치환하는 규칙입니다. 형태는 항상 `A → α`입니다.
- **$S$ (Start Symbol, 시작 기호)**: 전체 프로그램을 대표하는 최상위 비단말 기호입니다($S \in N$). LoxMini에서는 `program`입니다.

---

## 4.2 BNF와 EBNF 표기법

문맥 자유 문법을 사람이 읽기 쉽고 문서화하기 좋은 형태로 적은 것이 **BNF(Backus-Naur Form)**입니다. 그리고 BNF에 정규 표현식 스타일의 편리한 기호를 더한 확장판이 **EBNF(Extended BNF)**입니다.

### BNF 기본 문법

전통적인 BNF에서는 비단말 기호를 꺾쇠괄호 `<...>`로 감싸고, 생성 화살표 대신 `::=`를 사용하며, 대안(선택)은 `|`로 구분합니다.

```bnf
<expr>   ::= <expr> "+" <term>
           | <expr> "-" <term>
           | <term>

<term>   ::= <term> "*" <factor>
           | <term> "/" <factor>
           | <factor>

<factor> ::= NUMBER
           | "(" <expr> ")"
```

BNF는 단순하지만 반복을 표현할 때마다 재귀 규칙을 작성해야 하고, 선택적 요소(예: `if` 문의 `else` 절)를 표현할 때 빈 문자열($\varepsilon$)을 명시해야 해서 규칙이 길어지는 단점이 있습니다.

### EBNF 확장 기호

실무 컴파일러 명세와 Python 공식 문서, 그리고 이 책에서는 훨씬 간결한 **EBNF** 표기법을 사용합니다.

| 기호 | 의미 | 예시 | BNF 등가 표현 |
| :--- | :--- | :--- | :--- |
| `=` | 생성 규칙 정의 | `expr = term ;` | `<expr> ::= <term>` |
| `\|` | 선택 (Alternation) | `op = "+" \| "-" ;` | `<op> ::= "+" \| "-"` |
| `"..."` | 단말 기호 리터럴 | `"if"`, `"("`, `";"` | `"if"`, `"("`, `";"` |
| `UPPER` | 렉서가 생성한 토큰 종류 | `NUMBER`, `IDENTIFIER` | `NUMBER`, `IDENTIFIER` |
| `(...)` | 그룹화 (Grouping) | `("+" \| "-") term` | 별도 비단말 기호 분리 |
| `?` | 0회 또는 1회 (선택적) | `("else" statement)?` | `<opt> ::= "else" <stmt> \| ε` |
| `*` | 0회 이상 반복 | `statement*` | `<stmts> ::= <stmt> <stmts> \| ε` |
| `+` | 1회 이상 반복 | `digit+` | `<digits> ::= <digit> <digits> \| <digit>` |

EBNF를 사용하면 앞서 본 산술 수식 문법이 훨씬 직관적이고, 재귀 하강 파서의 `while` 루프와 1:1로 대응됩니다.

```ebnf
expr   = term ( ( "+" | "-" ) term )* ;
term   = factor ( ( "*" | "/" ) factor )* ;
factor = NUMBER | "(" expr ")" ;
```

---

## 4.3 유도(Derivation)와 파스 트리(Parse Tree)

문법 규칙을 출발점 `expr`에서 시작하여 단말 기호만 남을 때까지 치환해 나가는 과정을 **유도(Derivation)**라고 합니다.

### 좌측 유도 vs 우측 유도

수식 `1 + 2 * 3`을 다음 문법으로 유도해 봅시다.

```ebnf
expr   = term ( "+" term )* ;
term   = factor ( "*" factor )* ;
factor = NUMBER ;
```

- **좌측 유도(Leftmost Derivation)**: 매 단계마다 가장 **왼쪽**에 있는 비단말 기호를 먼저 치환합니다. 재귀 하강 파서(LL 파서)가 따르는 방식입니다.
  ```text
  expr
  => term + term
  => factor + term
  => 1 + term
  => 1 + factor * factor
  => 1 + 2 * factor
  => 1 + 2 * 3
  ```
- **우측 유도(Rightmost Derivation)**: 매 단계마다 가장 **오른쪽**에 있는 비단말 기호를 먼저 치환합니다. LR 파서(Yacc, Bison 등)가 역순으로 추적하는 방식입니다.

### 파스 트리 시각화

유도 과정을 트리 형태로 그리면 **파스 트리(Parse Tree, 구체 구문 트리 / CST)**가 됩니다.

```mermaid
flowchart TD
    E["expr"] --> T1["term"]
    E --> PLUS["'+'"]
    E --> T2["term"]
    T1 --> F1["factor"]
    F1 --> N1["1"]
    T2 --> F2["factor"]
    T2 --> MUL["'*'"]
    T2 --> F3["factor"]
    F2 --> N2["2"]
    F3 --> N3["3"]
```

파스 트리를 보면 `2 * 3`이 `term` 아래에 먼저 묶여 있고, 그 결과가 `1`과 더해짐을 구조적으로 알 수 있습니다.

> [!TIP]
> 파스 트리(CST)에는 괄호, 세미콜론, 중간 비단말 노드(`term`, `factor`)가 모두 그대로 남아 있습니다. 6장에서는 이 불필요한 문법적 장식을 제거하고 의미 구조만 남긴 **추상 구문 트리(AST)**를 설계하게 됩니다.

---

## 4.4 문법의 모호성(Ambiguity)과 해결 방법

하나의 올바른 입력 문자열에 대해 **서로 다른 두 개 이상의 파스 트리**가 존재한다면 그 문법은 **모호하다(Ambiguous)**고 말합니다. 모호한 문법은 컴파일러가 어떤 의미로 코드를 실행해야 할지 결정할 수 없게 만듭니다.

### 사례 1: 연산자 우선순위와 결합 법칙의 모호성

다음과 같이 단순하게 작성한 수식 문법을 봅시다.

```ebnf
expr = expr "+" expr
     | expr "*" expr
     | NUMBER ;
```

이 문법으로 `1 + 2 * 3`을 유도하면 두 가지 파스 트리가 만들어집니다.

1. `(1 + 2) * 3` → 결과 `9` (틀림)
2. `1 + (2 * 3)` → 결과 `7` (올바름)

같은 원리로 `10 - 3 - 2`도 `((10 - 3) - 2) = 5`인지 `(10 - (3 - 2)) = 9`인지 결정할 수 없습니다.

**해결 방법: 계층화(Stratification)**
우선순위가 낮은 연산자를 상위 규칙에, 우선순위가 높은 연산자를 하위 규칙에 배치합니다. 그리고 결합 방향에 따라 재귀의 위치를 정합니다.

- **좌결합(Left-associative)** 연산자(`+`, `-`, `*`, `/`): 왼쪽 피연산자가 더 깊게 묶여야 하므로 좌재귀(또는 EBNF 반복)를 사용합니다.
- **우결합(Right-associative)** 연산자(`=`, 거듭제곱 `**`): 오른쪽 피연산자가 더 깊게 묶여야 하므로 우재귀를 사용합니다.

```ebnf
assignment = IDENTIFIER "=" assignment | addition ;   (* 우결합: a = b = 1 *)
addition   = addition ( "+" | "-" ) multiplication | multiplication ;  (* 좌결합 *)
multiplication = multiplication ( "*" | "/" ) primary | primary ;
```

### 사례 2: 매달린 else (Dangling Else) 문제

C, Java, Lox 계열 언어에서 가장 유명한 모호성 사례입니다.

```text
if (a)
    if (b)
        print 1;
    else
        print 2;
```

위 코드에서 `else print 2;`는 바깥쪽 `if (a)`에 속할까요, 안쪽 `if (b)`에 속할까요? 단순한 `if_stmt = "if" "(" expr ")" stmt ("else" stmt)? ;` 규칙만으로는 두 해석이 모두 가능합니다.

**해결 방법**: 현대 프로그래밍 언어와 파서는 관례적으로 **"`else`는 가장 가까운 안쪽의 `if`에 결합한다"**는 규칙을 채택합니다. 재귀 하강 파서에서는 안쪽 `if` 문을 파싱하는 함수가 반환되기 전에 `else` 토큰이 있으면 즉시 소비(greedy matching)하는 방식으로 이 문제를 자연스럽게 해결합니다.

---

## 4.5 좌재귀(Left Recursion) 제거

재귀 하강 파서(Top-Down LL 파서)는 각 비단말 기호를 Python 함수 하나로 구현합니다. 만약 문법에 **좌재귀(Left Recursion)**가 남아 있으면 치명적인 문제가 발생합니다.

```ebnf
expr = expr "+" term | term ;
```

이 규칙을 그대로 함수로 옮기면 다음과 같습니다.

```python
# 나쁜 예: 즉시 RecursionError(무한 재귀) 발생!
def expr(self):
    left = self.expr()  # 토큰을 하나도 소비하지 않고 자기 자신을 다시 호출
    if self.match(TokenType.PLUS):
        right = self.term()
        return Binary(left, "+", right)
    return left
```

토큰을 하나도 읽지 않고 자기 자신을 무한히 호출하므로 Python은 곧바로 `RecursionError: maximum recursion depth exceeded`를 발생시킵니다.

### 직접 좌재귀 제거 공식

일반적인 직접 좌재귀 규칙은 다음과 같은 형태입니다.

```text
A → A α | β
```

이 규칙이 생성하는 문자열 집합은 `β α*`, 즉 "`β`로 시작해서 `α`가 0번 이상 뒤따르는 문자열"입니다. 따라서 다음과 같이 **우재귀**로 바꾸거나 **EBNF 반복**으로 변환하면 생성하는 언어는 100% 동일하면서 좌재귀가 사라집니다.

**우재귀 변환 (순수 BNF):**
```text
A  → β A'
A' → α A' | ε
```

**EBNF 반복 변환 (재귀 하강 파서에 권장):**
```ebnf
A = β ( α )* ;
```

> [!WARNING]
> **우재귀 BNF 변환 시 결합 법칙 주의**
> `expr = term ("+" expr)?` 형태로 단순 변환하면 `1 - 2 - 3`이 `1 - (2 - 3) = 2`처럼 우결합으로 계산되는 버그가 생깁니다. 반드시 EBNF 반복(`while` 루프)을 사용하고, 루프 내부에서 `expr = Binary(expr, op, right)` 형태로 **왼쪽으로 접어(fold left)** 트리를 구성해야 합니다.

### 간접 좌재귀(Indirect Left Recursion)

두 개 이상의 규칙이 서로를 순환 호출하는 경우도 주의해야 합니다.

```ebnf
A = B "x" | "a" ;
B = A "y" | "b" ;
```

`A`가 `B`를 호출하고, `B`가 다시 토큰 소비 없이 `A`를 호출합니다. LoxMini 같은 언어에서는 대입문과 표현식 규칙을 신중히 설계하면 간접 좌재귀를 원천적으로 피할 수 있습니다.

---

## 4.6 FIRST 집합과 FOLLOW 집합 맛보기

LL(1) 파서(1개의 토큰만 미리 보고 어떤 규칙을 선택할지 결정하는 하향식 파서)를 수학적으로 검증할 때 두 가지 집합을 사용합니다.

- **$\text{FIRST}(\alpha)$**: 기호 열 $\alpha$에서 유도될 수 있는 문자열의 **첫 번째 단말 기호(토큰)**들의 집합입니다.
- **$\text{FOLLOW}(A)$**: 시작 기호로부터 유도된 문장에서 비단말 기호 $A$ 바로 뒤에 올 수 있는 **단말 기호**들의 집합입니다. (선택적 규칙이나 $\varepsilon$ 규칙이 끝났을 때 확인합니다.)

예를 들어 LoxMini의 `statement` 규칙을 살펴보면:

```ebnf
statement = exprStmt | ifStmt | printStmt | returnStmt | whileStmt | forStmt | block ;
```

각 선택지의 `FIRST` 집합은 다음과 같습니다.

| 규칙 | FIRST 집합 |
| :--- | :--- |
| `ifStmt` | `{ "if" }` |
| `printStmt` | `{ "print" }` |
| `returnStmt` | `{ "return" }` |
| `whileStmt` | `{ "while" }` |
| `forStmt` | `{ "for" }` |
| `block` | `{ "{" }` |
| `exprStmt` | `{ NUMBER, STRING, IDENTIFIER, "true", "false", "nil", "(", "!", "-" }` |

모든 선택지의 `FIRST` 집합이 서로 겹치지 않으므로(서로소, Disjoint), 파서는 **다음 토큰 딱 1개만 미리 보기(lookahead 1)** 해도 어떤 규칙을 호출할지 100% 결정할 수 있습니다. 이것이 LL(1) 문법의 힘입니다.

---

## 4.7 LoxMini 공식 EBNF 문법 명세

이제 2장에서 설계한 **LoxMini** 언어의 전체 구문을 EBNF로 완성해 봅시다. 이 명세는 5장의 재귀 하강 파서와 6장의 AST 노드를 만드는 직접적인 설계도가 됩니다.

### 프로그램 및 선언(Declaration)

```ebnf
program     = declaration* EOF ;

declaration = funDecl
            | varDecl
            | statement ;

funDecl     = "fun" function ;
function    = IDENTIFIER "(" parameters? ")" block ;
parameters  = IDENTIFIER ( "," IDENTIFIER )* ;

varDecl     = "var" IDENTIFIER ( "=" expression )? ";" ;
```

### 문장(Statement)

```ebnf
statement   = exprStmt
            | forStmt
            | ifStmt
            | printStmt
            | returnStmt
            | whileStmt
            | block ;

exprStmt    = expression ";" ;
forStmt     = "for" "(" ( varDecl | exprStmt | ";" )
                        expression? ";"
                        expression? ")" statement ;
ifStmt      = "if" "(" expression ")" statement ( "else" statement )? ;
printStmt   = "print" expression ";" ;
returnStmt  = "return" expression? ";" ;
whileStmt   = "while" "(" expression ")" statement ;
block       = "{" declaration* "}" ;
```

### 표현식(Expression) — 낮은 우선순위에서 높은 우선순위로

| 우선순위 | 연산자 | 결합 법칙 | 설명 |
| :---: | :--- | :---: | :--- |
| 1 (최저) | `=` | 우결합 | 변수 대입 |
| 2 | `or` | 좌결합 | 논리합 (단락 평가) |
| 3 | `and` | 좌결합 | 논리곱 (단락 평가) |
| 4 | `==` `!=` | 좌결합 | 동등 비교 |
| 5 | `<` `<=` `>` `>=` | 좌결합 | 대소 비교 |
| 6 | `+` `-` | 좌결합 | 덧셈, 뺄셈, 문자열 연결 |
| 7 | `*` `/` `%` | 좌결합 | 곱셈, 나눗셈, 나머지 |
| 8 | `!` `-` (단항) | 우결합 | 논리 부정, 부호 반전 |
| 9 | `(...)` (호출) | 좌결합 | 함수 호출 |
| 10 (최고) | 리터럴, 식별자, `(expr)` | - | 기본 요소 |

```ebnf
expression  = assignment ;
assignment  = IDENTIFIER "=" assignment
            | logic_or ;
logic_or    = logic_and ( "or" logic_and )* ;
logic_and   = equality ( "and" equality )* ;
equality    = comparison ( ( "!=" | "==" ) comparison )* ;
comparison  = term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term        = factor ( ( "-" | "+" ) factor )* ;
factor      = unary ( ( "/" | "*" | "%" ) unary )* ;
unary       = ( "!" | "-" ) unary
            | call ;
call        = primary ( "(" arguments? ")" )* ;
arguments   = expression ( "," expression )* ;
primary     = "true" | "false" | "nil"
            | NUMBER | STRING
            | IDENTIFIER
            | "(" expression ")" ;
```

> [!IMPORTANT]
> **문법 작성 시 주의할 점**
> 위 `assignment` 규칙에서 `IDENTIFIER "=" assignment`는 사실 LL(1)이 아니라 LL(2)처럼 보입니다(`IDENTIFIER` 다음에 `=`가 오는지 확인해야 함). 5장에서 구현할 때는 `logic_or()`로 먼저 왼쪽 표현식을 파싱한 뒤, 다음 토큰이 `=`라면 왼쪽 피연산자가 유효한 대입 대상(l-value, 즉 `Variable` 노드)인지 검사하는 깔끔한 기법을 사용합니다.

---

## 4.8 Python으로 간단한 문법 검증 도구 작성하기

문법 문서가 작성되면 각 규칙의 재귀 여부나 기본 구조를 눈으로만 확인하기보다, 간단한 Python 스크립트로 문법 메타데이터를 파싱하고 **직접 좌재귀**나 **정의되지 않은 비단말 기호**가 있는지 자동 검사할 수 있습니다.

```python
# grammar_checker.py
from __future__ import annotations
import re
from dataclasses import dataclass


@dataclass(frozen=True)
class Rule:
    name: str
    alternatives: tuple[tuple[str, ...], ...]


def parse_bnf(spec: str) -> dict[str, Rule]:
    """간단한 BNF 텍스트(A = B C | D ;)를 파싱합니다."""
    rules: dict[str, Rule] = {}
    for raw_rule in spec.split(";"):
        raw_rule = raw_rule.strip()
        if not raw_rule or raw_rule.startswith("#"):
            continue
        lhs, rhs = raw_rule.split("=", maxsplit=1)
        name = lhs.strip()
        alts = tuple(
            tuple(tok for tok in alt.strip().split() if tok)
            for alt in rhs.split("|")
        )
        rules[name] = Rule(name=name, alternatives=alts)
    return rules


def find_direct_left_recursion(rules: dict[str, Rule]) -> list[str]:
    """직접 좌재귀가 존재하는 규칙 이름을 반환합니다."""
    found: list[str] = []
    for name, rule in rules.items():
        if any(alt and alt[0] == name for alt in rule.alternatives):
            found.append(name)
    return found


def find_undefined_symbols(rules: dict[str, Rule]) -> list[tuple[str, str]]:
    """단말 기호(따옴표 또는 대문자 토큰)가 아닌데 정의되지 않은 심볼을 찾습니다."""
    missing: list[tuple[str, str]] = []
    for name, rule in rules.items():
        for alt in rule.alternatives:
            for sym in alt:
                is_literal = sym.startswith('"') and sym.endswith('"')
                is_token = bool(re.fullmatch(r"[A-Z_]+", sym))
                if not is_literal and not is_token and sym not in rules:
                    missing.append((name, sym))
    return missing


if __name__ == "__main__":
    sample_bnf = """
    expr = expr "+" term | term ;
    term = factor "*" term | factor ;
    factor = NUMBER | "(" unknown ")" ;
    """
    parsed = parse_bnf(sample_bnf)
    print("직접 좌재귀:", find_direct_left_recursion(parsed))
    print("미정의 심볼:", find_undefined_symbols(parsed))
```

실행 결과:

```text
직접 좌재귀: ['expr']
미정의 심볼: [('factor', 'unknown')]
```

이처럼 작은 도구를 만들어 두면 언어에 새로운 구문을 추가할 때마다 실수로 좌재귀나 오타를 섞어 넣는 일을 사전에 막을 수 있습니다.

---

## 요약

- 정규 표현식은 중첩된 괄호 같은 재귀 구조를 표현할 수 없으므로, 구문 분석 단계에는 **문맥 자유 문법(CFG)**이 필요합니다.
- **BNF/EBNF**는 문법을 문서화하는 표준 표기법이며, EBNF의 `?`, `*`, `+` 기호는 파서의 분기·반복 코드와 직관적으로 대응됩니다.
- **모호한 문법**은 연산자 계층화(우선순위 분리), 결합 법칙 명시, `else`의 최근접 `if` 결합 규칙으로 해결합니다.
- 하향식 재귀 하강 파서는 **좌재귀(Left Recursion)**를 처리할 수 없으므로, `A = A α | β` 형태를 EBNF 반복 `A = β α*`로 변환해야 합니다.
- LoxMini의 공식 EBNF 문법은 `program → declaration → statement → expression` 계층으로 설계되어 5장 파서 구현의 직접적인 청사진이 됩니다.

---

## 연습문제

1. **거듭제곱 연산자 추가**: LoxMini EBNF 문법에 우결합 거듭제곱 연산자 `**`(우선순위는 단항 연산자 `-`보다 높고 `call`보다 낮음)를 추가하는 규칙 `power`를 작성하세요. `2 ** 3 ** 2`가 `2 ** (3 ** 2) = 512`로 유도됨을 좌측 유도로 보이세요.
2. **좌재귀 제거**: 다음 BNF 규칙에서 직접 좌재귀를 제거하고 EBNF 반복 형태로 바꾼 뒤, `a.b.c`의 파스 트리를 그리세요.
   ```bnf
   <postfix> ::= <postfix> "." IDENTIFIER | IDENTIFIER
   ```
3. **삼항 조건 연산자**: C/JavaScript 스타일의 삼항 연산자 `cond ? thenExpr : elseExpr`를 LoxMini의 `expression` 계층 중 어느 위치에 배치해야 하는지 결정하고(우결합), EBNF 규칙을 작성하세요.
4. **간접 좌재귀 탐지 확장**: 본문의 `grammar_checker.py`를 확장하여, 깊이 우선 탐색(DFS)으로 `A → B ...`, `B → A ...` 같은 **간접 좌재귀**까지 탐지하는 함수 `find_indirect_left_recursion()`을 구현하세요.

---

[◀ 이전: 3장. 어휘 분석과 렉서 구현](ch03-어휘분석과렉서구현.md) | [📖 목차](00-목차.md) | [다음: 5장. 재귀 하강 파서와 연산자 우선순위 ▶](ch05-재귀하강파서와연산자우선순위.md)
