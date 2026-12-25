# 부록. LoxMini 레퍼런스와 트러블슈팅

[◀ 이전: 18장. 실전 완성 언어와 벤치마크 프로젝트](ch18-실전완성언어와벤치마크프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 본문 전체에서 설계·구현한 **LoxMini** 언어의 완전한 문법 명세, 바이트코드 명령어 표, 연산자 우선순위, 그리고 자주 만나는 버그 트러블슈팅 가이드를 한눈에 찾아볼 수 있도록 정리한 레퍼런스입니다.

---

## 부록 A. LoxMini 완전한 EBNF 문법 명세

아래 표기는 반복을 `*`(0회 이상), 선택을 `?`(0회 또는 1회), 그룹을 `( ... )`, 선택지를 `|`로 표현한 확장 BNF(EBNF)입니다.

### 프로그램과 선언(Declarations)

```text
program        -> declaration* EOF ;

declaration    -> varDecl
                | funDecl
                | statement ;

varDecl        -> "var" IDENTIFIER ( "=" expression )? ";" ;
funDecl        -> "fun" function ;
function       -> IDENTIFIER "(" parameters? ")" block ;
parameters     -> IDENTIFIER ( "," IDENTIFIER )* ;
```

### 문장(Statements)

```text
statement      -> exprStmt
                | ifStmt
                | printStmt
                | returnStmt
                | whileStmt
                | forStmt
                | block ;

exprStmt       -> expression ";" ;
ifStmt         -> "if" "(" expression ")" statement ( "else" statement )? ;
printStmt      -> "print" expression ";" ;
returnStmt     -> "return" expression? ";" ;
whileStmt      -> "while" "(" expression ")" statement ;
forStmt        -> "for" "(" ( varDecl | exprStmt | ";" )
                  expression? ";"
                  expression? ")" statement ;
block          -> "{" declaration* "}" ;
```

### 표현식(Expressions)

```text
expression     -> assignment ;
assignment     -> IDENTIFIER "=" assignment | logic_or ;
logic_or       -> logic_and ( "or" logic_and )* ;
logic_and      -> equality ( "and" equality )* ;
equality       -> comparison ( ( "!=" | "==" ) comparison )* ;
comparison     -> term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term           -> factor ( ( "-" | "+" ) factor )* ;
factor         -> unary ( ( "/" | "*" ) unary )* ;
unary          -> ( "!" | "-" ) unary | call ;
call           -> primary ( "(" arguments? ")" )* ;
arguments      -> expression ( "," expression )* ;
primary        -> "true" | "false" | "nil"
                | NUMBER | STRING | IDENTIFIER
                | "(" expression ")" ;
```

### 어휘 규칙(Lexical Grammar)

```text
NUMBER         -> DIGIT+ ( "." DIGIT+ )? ;
STRING         -> "\"" <" 제외한 모든 문자>* "\"" ;
IDENTIFIER     -> ALPHA ( ALPHA | DIGIT )* ;
ALPHA          -> "a"..."z" | "A"..."Z" | "_" ;
DIGIT          -> "0"..."9" ;
```

---

## 부록 B. 바이트코드 OpCode 레퍼런스 표

12~16장에서 다룬 표준 LoxMini 스택 기반 VM 명령어 요약입니다. 스택 효과 표기 `[a, b] -> [c]`는 명령어 실행 전 스택 상단(`b`가 top)이 실행 후 `c`로 바뀐다는 뜻입니다.

| OpCode | 코드(예시) | 피연산자 | 스택 효과 | 설명 |
| :--- | :---: | :--- | :--- | :--- |
| `OP_CONSTANT` | `0x01` | `u8 idx` | `[] -> [val]` | 상수 풀의 `idx`번째 값을 푸시 |
| `OP_NIL` | `0x02` | 없음 | `[] -> [nil]` | `nil` 리터럴 푸시 |
| `OP_TRUE` | `0x03` | 없음 | `[] -> [true]` | 불리언 `true` 푸시 |
| `OP_FALSE` | `0x04` | 없음 | `[] -> [false]` | 불리언 `false` 푸시 |
| `OP_POP` | `0x05` | 없음 | `[a] -> []` | 스택 최상단 값 1개 폐기 |
| `OP_GET_LOCAL` | `0x06` | `u8 slot` | `[] -> [val]` | 현재 프레임의 지역 슬롯 값을 푸시 |
| `OP_SET_LOCAL` | `0x07` | `u8 slot` | `[a] -> [a]` | 스택 상단 값을 지역 슬롯에 저장(팝하지 않음) |
| `OP_GET_GLOBAL` | `0x08` | `u8 name_idx` | `[] -> [val]` | 전역 환경 테이블에서 변수 조회 |
| `OP_DEFINE_GLOBAL` | `0x09` | `u8 name_idx` | `[a] -> []` | 전역 변수 정의 후 값 팝 |
| `OP_SET_GLOBAL` | `0x0A` | `u8 name_idx` | `[a] -> [a]` | 기존 전역 변수 갱신 |
| `OP_EQUAL` | `0x0B` | 없음 | `[a, b] -> [bool]` | `a == b` 결과 푸시 |
| `OP_GREATER` | `0x0C` | 없음 | `[a, b] -> [bool]` | `a > b` 결과 푸시 |
| `OP_LESS` | `0x0D` | 없음 | `[a, b] -> [bool]` | `a < b` 결과 푸시 |
| `OP_ADD` | `0x0E` | 없음 | `[a, b] -> [a+b]` | 숫자 덧셈 또는 문자열 연결 |
| `OP_SUBTRACT` | `0x0F` | 없음 | `[a, b] -> [a-b]` | 숫자 뺄셈 |
| `OP_MULTIPLY` | `0x10` | 없음 | `[a, b] -> [a*b]` | 숫자 곱셈 |
| `OP_DIVIDE` | `0x11` | 없음 | `[a, b] -> [a/b]` | 숫자 나눗셈 |
| `OP_NOT` | `0x12` | 없음 | `[a] -> [!a]` | 논리 부정 |
| `OP_NEGATE` | `0x13` | 없음 | `[a] -> [-a]` | 단항 마이너스 부호 반전 |
| `OP_JUMP` | `0x14` | `u16 offset` | `[] -> []` | `ip += offset` 무조건 앞으로 점프 |
| `OP_JUMP_IF_FALSE` | `0x15` | `u16 offset` | `[cond] -> [cond]` | 상단이 거짓이면 앞으로 점프 |
| `OP_LOOP` | `0x16` | `u16 offset` | `[] -> []` | `ip -= offset` 무조건 뒤로 점프 |
| `OP_CALL` | `0x17` | `u8 argc` | `[fn, arg1..N] -> [ret]` | 새 `CallFrame` 생성 및 함수 호출 |
| `OP_PRINT` | `0x18` | 없음 | `[a] -> []` | 스택 상단 값을 팝해 출력 |
| `OP_RETURN` | `0x19` | 없음 | `[ret] -> [ret]` | 현재 프레임 종료 및 반환값 전달 |

> [!TIP]
> 명령어 번호(`0x01`~`0x19`)는 구현체마다 다를 수 있으므로, 직렬화된 바이트코드 파일 헤더에는 항상 **매직 넘버**와 **버전 바이트**를 기록해 호환성 문제를 예방하세요.

---

## 부록 C. 연산자 우선순위와 결합법칙

우선순위가 **높은 것(먼저 결합)**부터 **낮은 것(나중에 결합)** 순서로 나열했습니다.

| 순위 | 연산자 | 설명 | 결합법칙 |
| :---: | :--- | :--- | :--- |
| 1 | `()` | 그룹화, 함수 호출 | 좌결합 |
| 2 | `!` `-` | 논리 부정, 단항 마이너스 | 우결합 |
| 3 | `*` `/` | 곱셈, 나눗셈 | 좌결합 |
| 4 | `+` `-` | 덧셈, 뺄셈 | 좌결합 |
| 5 | `<` `<=` `>` `>=` | 크기 비교 | 좌결합 |
| 6 | `==` `!=` | 동등 비교 | 좌결합 |
| 7 | `and` | 논리 곱(단락 평가) | 좌결합 |
| 8 | `or` | 논리 합(단락 평가) | 좌결합 |
| 9 | `=` | 대입 | 우결합 |

---

## 부록 D. 자주 만나는 버그와 트러블슈팅 가이드

| 증상 | 주요 원인 | 점검 및 해결 방법 |
| :--- | :--- | :--- |
| `1 - 2 - 3`이 `2`로 계산됨 | 우결합으로 파싱됨 | `term()`을 재귀 대신 `while` 루프로 변경해 좌결합 보장 |
| 키워드 `if`가 변수명으로 인식됨 | 식별자 분기에서 예약어 테이블 미조회 | 렉싱 완료 후 `KEYWORDS.get(lexeme, IDENT)` 확인 |
| 중첩 `if`의 `else`가 바깥 `if`에 붙음 | Dangling `else` 모호성 | 현재 구현처럼 `else`는 가장 가까운 열린 `if`에 즉시 결합 |
| 루프가 무한히 돌거나 명령어를 건너뜀 | 점프 오프셋 계산 착오 | `OP_JUMP` 대상이 오퍼랜드 바이트(2바이트)까지 포함한 `ip` 기준인지 역어셈블러로 확인 |
| 에러 줄 번호가 1줄 아래로 밀림 | `ip` 증가 후 라인 테이블 조회 | 스택 트레이스에서 `max(0, frame.ip - 1)` 사용 |
| 재귀 호출 시 지역 변수가 덮어씌워짐 | 전역 딕셔너리나 고정 슬롯 공유 | `CallFrame`마다 독립 `slot_base` 오프셋 할당 |
| Mark-and-Sweep GC 후 값이 `nil`로 변함 | 루트 세트(Root Set) 누락 | VM 스택, 활성 프레임, 전역 테이블, 클로저 업밸류를 모두 마킹 루트에 포함 |

---

## 부록 E. 추천 도서 및 학습 리소스

- **Robert Nystrom, *Crafting Interpreters*** — 트리 워크 인터프리터(`jlox`)와 C 바이트코드 VM(`clox`)을 처음부터 끝까지 구현하는 현대의 고전. 무료 웹 버전 제공.
- **Thorsten Ball, *Writing An Interpreter In Go* / *Writing A Compiler In Go*** — Go 언어로 깔끔하게 작성하는 실전 인터프리터·컴파일러 입문서.
- **Aho, Lam, Sethi, Ullman, *Compilers: Principles, Techniques, and Tools* (Dragon Book)** — 오토마타, LL/LR 파싱 이론, 최적화 이론의 표준 레퍼런스.
- **Cooper & Torczon, *Engineering a Compiler*** — SSA, 레지스터 할당, 코드 생성 등 현대 컴파일러 백엔드 실무에 강한 교과서.
- **LLVM Official Tutorial (*My First Language Frontend with LLVM / Kaleidoscope*)** — 실제 LLVM IR 생성, 최적화 패스, ORC JIT 연결 과정을 실습하는 공식 튜토리얼.

---

[◀ 이전: 18장. 실전 완성 언어와 벤치마크 프로젝트](ch18-실전완성언어와벤치마크프로젝트.md) | [📖 목차](00-목차.md)
