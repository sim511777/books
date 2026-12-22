# 10장. 참조(ref), 포인터(ptr)와 ORC 메모리 관리

📖 [◀ 이전: 9장. 케이스 오브젝트(Variant Object)와 distinct 타입](ch09-케이스오브젝트와distinct.md) | [목차](00-목차.md) | [다음: 11장. 제네릭(Generics), 이터레이터와 클로저 ▶](ch11-제네릭이터레이터와클로저.md)

---

지금까지 만든 대부분의 변수는 **값 타입(value type)**이었습니다. 값 타입 `object`는 주로 스택에 저장되며, 대입하거나 함수에 넘길 때 값이 복사됩니다. 이는 작고 단순한 데이터에는 매우 빠르고 안전하지만, 트리나 연결 리스트 같은 재귀 구조, 혹은 여러 곳에서 **동일한 객체 하나를 공유하고 수정**해야 하는 상황에서는 한계가 있습니다.

이 장에서는 힙에 할당되어 자동으로 관리되는 **추적 참조(`ref`)**, C 언어처럼 직접 메모리를 다루는 **비관리 포인터(`ptr`)**, 그리고 Nim 2의 핵심 강점인 **ORC 메모리 관리(참조 카운팅 + 사이클 수집기 + 이동 시맨틱)**를 체계적으로 살펴봅니다.

## 10.1 값 타입(`object`) vs 참조 타입(`ref object`)

먼저 두 타입의 동작 차이를 코드로 확인해 보겠습니다.

```nim
type
  ValuePoint = object
    x, y: int

  RefPoint = ref object
    x, y: int

var v1 = ValuePoint(x: 1, y: 2)
var v2 = v1      # 값 전체가 복사됨
v2.x = 99
echo "ValuePoint -> v1.x: ", v1.x, ", v2.x: ", v2.x

var r1 = RefPoint(x: 1, y: 2)
var r2 = r1      # 같은 힙 객체를 가리키는 참조만 복사됨
r2.x = 99
echo "RefPoint   -> r1.x: ", r1.x, ", r2.x: ", r2.x
```

실행 결과는 다음과 같습니다.

```text
ValuePoint -> v1.x: 1, v2.x: 99
RefPoint   -> r1.x: 99, r2.x: 99
```

`RefPoint`처럼 `ref object`로 선언하면 Nim은 자동으로 **참조 역참조(auto-dereference)**를 수행하므로, C/C++의 `->` 연산자 없이 일반 점(`.`) 표기법으로 필드에 접근할 수 있습니다.

| 특성 | `object` (값 타입) | `ref object` (추적 참조) | `ptr object` (비관리 포인터) |
|------|--------------------|--------------------------|------------------------------|
| 메모리 위치 | 주로 스택 (또는 부모 내부) | 힙 (자동 관리) | 힙 또는 스택 주소 (수동 관리) |
| 대입 동작 | 값 복사 (또는 이동) | 참조 복사 (동일 객체 공유) | 주소 복사 (동일 메모리 공유) |
| `nil` 가능 여부 | 불가 | 가능 (`isNil` 확인) | 가능 (`isNil` 확인) |
| 메모리 해제 | 스코프 종료 시 자동 | ORC가 자동 해제 | `dealloc` 등으로 수동 해제 |
| 주된 용도 | 작고 독립적인 데이터 | 재귀 자료구조, 공유 상태, 다형성 | C 연동, 커스텀 할당기, 저수준 제어 |

> **참고**: 성능과 단순성을 위해 Nim에서는 **기본적으로 값 타입(`object`)을 우선 사용**하고, 공유 소유권·재귀 구조·상속 기반 다형성이 꼭 필요할 때만 `ref object`를 선택하는 것이 관례입니다.

## 10.2 `ref` 타입 다루기: 생성, `nil` 검사, 재귀 구조

### `new`와 리터럴 생성, `isNil`

`ref object`는 리터럴 `RefPoint(x: 1, y: 2)`로 생성하면 바로 힙에 할당됩니다. 모든 필드가 기본값(0, `""`, `false`, `nil`)인 객체를 만들 때는 `new(r)`를 쓸 수도 있습니다.

```nim
type
  User = ref object
    name: string
    age: int

var u: User = nil   # 초기화하지 않으면 nil
echo "초기 상태 isNil: ", u.isNil

if u != nil:
  echo u.name
else:
  echo "사용자 정보가 없습니다."

u = User(name: "민수", age: 29)
echo "생성 후: ", u.name, " (", u.age, "세)"
```

`nil`인 참조의 필드에 접근하면 Nim은 `NilAccessDefect` 런타임 예외를 발생시킵니다. 외부에서 전달받은 `ref` 파라미터가 `nil`일 수 있다면 접근 전에 반드시 `if u.isNil:`로 확인하세요.

### 단일 연결 리스트와 트리

`ref object`가 가장 자연스럽게 쓰이는 예는 자기 자신을 가리키는 자료구조입니다.

```nim
type
  Node[T] = ref object
    value: T
    next: Node[T]

proc prepend[T](head: Node[T], val: T): Node[T] =
  Node[T](value: val, next: head)

proc printList[T](head: Node[T]) =
  var cur = head
  var parts: seq[string] = @[]
  while cur != nil:
    parts.add($cur.value)
    cur = cur.next
  echo parts.join(" -> ")

import std/strutils

var list: Node[int] = nil
list = list.prepend(30)
list = list.prepend(20)
list = list.prepend(10)
list.printList()
```

실행 결과는 `10 -> 20 -> 30`입니다. `list`가 스코프를 벗어나면 ORC가 체인 전체의 참조 카운트를 0으로 떨어뜨리며 순서대로 깔끔하게 해제합니다.

## 10.3 `ptr` 타입과 비관리 메모리

`ptr T`는 메모리 관리자가 추적하지 않는 원시 포인터입니다. C/C++ 라이브러리 연동(16장)이나 커스텀 메모리 풀처럼 저수준 제어가 필요할 때 사용합니다.

### `addr`, `[]` 역참조, `alloc`/`dealloc`

기존 변수의 주소를 얻을 때는 `addr`을 사용합니다(읽기 전용 `let` 변수의 주소 등 안전 검사를 우회해야 할 때는 `unsafeAddr`). 포인터가 가리키는 값 자체를 읽거나 쓸 때는 `p[]`로 역참조합니다.

```nim
var count = 10
let p: ptr int = addr count
p[] = 42
echo "count: ", count, ", p[]: ", p[]
```

힙에 비관리 메모리를 직접 할당할 때는 `create(T)`(0으로 초기화된 `ptr T` 할당)와 `dealloc`을 반드시 짝지어 호출해야 합니다.

```nim
type
  RawPair = object
    a, b: int

let raw = create(RawPair)
try:
  raw.a = 100
  raw.b = 200
  echo "RawPair: ", raw.a, ", ", raw.b
finally:
  dealloc(raw)  # 예외가 발생해도 반드시 해제!
```

`pointer`는 타입 정보가 없는 C의 `void*`에 해당합니다. `cast[ptr T](voidPtr)`로 타입을 복원할 수 있지만, 잘못된 캐스팅은 메모리 손상이나 세그멘테이션 폴트로 직결되므로 최소한의 범위에서만 사용해야 합니다.

> **주의**: 지역 변수의 `addr`을 함수 밖으로 반환하면 함수 종료와 함께 스택 프레임이 사라지므로 **댕글링 포인터(dangling pointer)**가 됩니다. `ptr`은 C 연동이나 수명(lifetime)이 명확히 보장되는 경우에만 사용하세요.

## 10.4 Nim 2 기본 메모리 관리: ORC

Nim 1.x 초반에는 전통적인 마크-앤-스위프(mark-and-sweep) 기반 가비지 컬렉터(`refc`)가 기본이었으나, **Nim 2.0부터는 ORC가 기본 메모리 관리자**입니다.

![Nim 2 ORC 메모리 관리](images/ch10-orc-memory.svg)

ORC(**O**wned **R**eference **C**ounting, 또는 ARC + Cycle Collector)는 다음 세 가지 축으로 동작합니다.

1. **참조 카운팅(ARC)**: 대부분의 객체는 참조 카운트가 0이 되는 즉시 결정론적(deterministic)으로 해제됩니다. **stop-the-world GC 멈춤(pause)이 없습니다.**
2. **이동 시맨틱(`=sink`)**: 더 이상 쓰이지 않는 값을 다른 변수나 함수로 넘길 때 복사 및 참조 카운트 증감을 생략하고 소유권만 이전합니다.
3. **사이클 수집기(Cycle Collector)**: 이중 연결 리스트나 그래프처럼 **서로가 서로를 참조하는 순환 구조**가 생겼을 때만 선별적으로 동작하여 순환 참조를 정리합니다. 순환 가능성이 없는 타입(예: `string`, `seq`, 비순환 `object`)은 사이클 수집기의 부담을 전혀 받지 않습니다.

### 메모리 관리 모드 비교

컴파일 시 `--mm:<모드>` 플래그로 메모리 관리자를 선택할 수 있습니다. (구버전 `--gc:` 플래그 대신 Nim 2에서는 `--mm:`을 사용합니다.)

| 모드 | 컴파일 옵션 | 특징 | 권장 상황 |
|------|-------------|------|-----------|
| **ORC** | `--mm:orc` (기본값) | ARC + 사이클 수집기 + 공유 힙 | 대부분의 애플리케이션·서버·게임 |
| **ARC** | `--mm:arc` | 순수 참조 카운팅 (사이클 수집 없음) | 임베디드, 순환 참조 없는 극저지연 코드 |
| **atomicArc** | `--mm:atomicArc` | 원자적 참조 카운팅 | 멀티스레드 간 복잡한 참조 공유 |
| **none** | `--mm:none` | 자동 메모리 관리 없음 | 베어메탈, 커널, OS 없는 환경 |

```bash
# Nim 2 기본값(ORC)으로 컴파일
nim c -r app.nim

# ARC 모드로 릴리스 빌드
nim c -d:release --mm:arc app.nim
```

### 생명주기 훅(Lifetime Hooks): `=destroy`, `=copy`, `=sink`

ORC와 ARC는 컴파일 타임에 코드의 변수 수명을 분석하고, 각 타입에 대한 특별한 훅 프로시저 호출을 자동으로 삽입합니다. Nim 2의 주요 생명주기 훅은 다음과 같습니다.

- **`=destroy(x: T)`**: 변수가 스코프를 벗어나거나 덮어씌워질 때 리소스를 해제합니다. (Nim 2에서는 `var T`가 아닌 `T`를 받도록 권장되며, 구버전 `var T`도 호환됩니다.)
- **`=copy(dest: var T, src: T)`**: 값을 다른 변수로 복사할 때 호출됩니다.
- **`=sink(dest: var T, src: T)`**: `src`가 이후 더 이상 사용되지 않을 때(마지막 사용 시점) 소유권을 옮깁니다.
- **`=dup(src: T): T`**: 복사본을 새로 만들어 반환합니다(내부 최적화용).
- **`=wasMoved(x: var T)`**: 이동된 뒤의 원본 변수를 안전한 빈 상태로 초기화해 이중 해제를 막습니다.

컴파일러가 이 훅들을 어떻게 삽입하는지 직접 눈으로 보고 싶다면 커스텀 타입에 훅을 정의해 실험해 볼 수 있습니다.

```nim
type
  Tracked = object
    name: string

proc `=destroy`(x: Tracked) =
  if x.name.len > 0:
    echo "  [destroy] ", x.name

proc `=copy`(dest: var Tracked, src: Tracked) =
  echo "  [copy] ", src.name
  dest.name = src.name

proc `=sink`(dest: var Tracked, src: Tracked) =
  echo "  [sink] ", src.name
  dest.name = src.name

proc demo() =
  echo "1) 생성"
  var a = Tracked(name: "alpha")
  echo "2) 복사 (a가 이후에도 사용됨)"
  var b = a
  echo "   a 사용: ", a.name
  echo "3) 이동 (b는 여기서 마지막으로 사용됨)"
  var c = b
  echo "   c 사용: ", c.name
  echo "4) 스코프 종료"

demo()
```

실행해 보면 `var b = a`에서는 `a`가 뒤에서 다시 쓰이므로 `[copy]`가 호출되지만, `var c = b`에서는 `b`가 더 이상 사용되지 않으므로 컴파일러가 알아서 `[sink]`(이동)를 선택하거나 불필요한 복사를 생략하는 것을 확인할 수 있습니다.

### `sink` 파라미터와 `move`

함수가 인자의 소유권을 가져가서 보관할 때는 파라미터에 `sink`를 붙입니다. 또한 호출하는 쪽에서 마지막 사용임을 명시하고 싶을 때는 `move(x)`를 사용할 수 있습니다.

```nim
type
  Packet = object
    payload: string

var inbox: seq[Packet] = @[]

proc enqueue(p: sink Packet) =
  inbox.add(move(p))

var pkt = Packet(payload: "hello-nim-2")
enqueue(move(pkt))
echo "큐 길이: ", inbox.len, ", 저장된 내용: ", inbox[0].payload
```

`sink`와 `move` 덕분에 큰 `string`이나 `seq`를 여러 계층의 함수로 전달할 때도 메모리 복사가 단 한 번도 일어나지 않을 수 있습니다.

## 10.5 순환 참조와 `{.cursor.}` / `{.acyclic.}`

참조 카운팅만으로는 A가 B를 가리키고 B가 다시 A를 가리키는 **순환 참조(reference cycle)**의 카운트를 0으로 만들 수 없습니다. Nim 2의 ORC는 사이클 수집기를 내장해 이런 순환을 자동으로 회수합니다.

```nim
type
  GraphNode = ref object
    name: string
    partner: GraphNode

proc makeCycle() =
  let a = GraphNode(name: "A")
  let b = GraphNode(name: "B")
  a.partner = b
  b.partner = a
  echo "순환 생성: ", a.name, " <-> ", b.name

makeCycle()
# ORC 사이클 수집기가 도달 불가능한 a, b를 안전하게 회수합니다.
```

다만 부모-자식 트리처럼 **부모가 자식을 소유**하고 **자식은 부모를 단순히 가리키기만 하는** 관계라면, 자식→부모 필드에 `{.cursor.}` 프래그마를 붙이거나 사이클이 전혀 없는 타입에 `{.acyclic.}`을 붙여 불필요한 참조 카운트와 사이클 검사 비용을 없앨 수 있습니다.

```nim
type
  TreeNode = ref object
    value: string
    children: seq[TreeNode]
    parent {.cursor.}: TreeNode  # 비소유(non-owning) 참조: RC 증감 없음
```

> **주의**: `{.cursor.}` 필드는 소유권을 갖지 않으므로, 가리키고 있던 객체(예: `parent`)가 먼저 해제된 뒤 접근하면 댕글링 참조가 될 수 있습니다. 반드시 대상 객체가 더 오래 산다는 것이 보장될 때만 사용하세요.

## 10.6 RAII 패턴: 커스텀 리소스 자동 정리

ORC의 결정론적 `=destroy`는 메모리뿐 아니라 **파일 핸들, 소켓, 뮤텍스 락** 같은 외부 리소스를 C++이나 Rust의 RAII(Resource Acquisition Is Initialization)처럼 안전하게 관리할 때도 매우 강력합니다.

아래는 복사를 금지(`{.error.}`)하고 이동과 자동 해제만 허용하는 버퍼 래퍼 예제입니다.

```nim
type
  OwnedBuffer = object
    data: pointer
    size: int

proc `=destroy`(b: OwnedBuffer) =
  if b.data != nil:
    echo "버퍼 해제: ", b.size, " bytes"
    dealloc(b.data)

# 복사로 인한 이중 해제를 컴파일 타임에 원천 차단
proc `=copy`(dest: var OwnedBuffer, src: OwnedBuffer) {.error.}

proc initOwnedBuffer(size: int): OwnedBuffer =
  result.data = alloc0(size)
  result.size = size
  echo "버퍼 할당: ", size, " bytes"

proc useBuffer() =
  var buf = initOwnedBuffer(1024)
  echo "사용 중인 버퍼 크기: ", buf.size
  # 함수가 정상 종료되든 예외가 발생하든 =destroy가 자동 호출됨

useBuffer()
echo "useBuffer 종료 완료"
```

실행 결과는 다음과 같습니다.

```text
버퍼 할당: 1024 bytes
사용 중인 버퍼 크기: 1024
버퍼 해제: 1024 bytes
useBuffer 종료 완료
```

`proc =copy(...) {.error.}` 한 줄 덕분에 실수로 `OwnedBuffer`를 복사하려 하면 런타임 이중 해제 버그 대신 **즉시 컴파일 에러**가 발생합니다. 이 패턴은 저수준 리소스를 안전하게 감싸는 Nim 2의 정석입니다.

## 요약

- **값 타입(`object`)**을 기본으로 사용하고, 공유 상태·재귀 구조·다형성이 필요할 때 **`ref object`**를 선택합니다.
- `ref object`는 자동 역참조를 지원하며 `nil`이 될 수 있으므로, 접근 전에 `isNil` 검사로 `NilAccessDefect`를 예방합니다.
- **`ptr T`**는 비관리 포인터로 `addr`, `[]`, `create`/`dealloc`과 함께 사용하며 주로 C 연동이나 저수준 제어에 국한해 써야 합니다.
- Nim 2의 기본 메모리 관리자는 **ORC**(`--mm:orc`)로, **참조 카운팅(ARC) + 이동 시맨틱(`=sink`) + 사이클 수집기**를 결합해 stop-the-world GC 멈춤 없이 예측 가능한 지연을 제공합니다.
- `=destroy`, `=copy`, `=sink` 생명주기 훅과 `sink`/`move`를 활용하면 불필요한 복사를 제거하고 RAII 스타일의 안전한 리소스 래퍼를 만들 수 있습니다.

## 연습문제

1. `ref object`를 이용해 이진 탐색 트리 노드(`BstNode`)를 정의하고, 값을 삽입하는 `insert`와 중위 순회하며 출력하는 `inorder` 프로시저를 작성하세요.
2. `value` 타입 `object`와 `ref object`를 각각 함수 인자로 전달해 필드를 수정하는 예제를 작성하고, 호출 전후의 출력 결과가 왜 다른지 설명하세요.
3. Nim 2의 `--mm:orc`, `--mm:arc`, `--mm:none` 세 가지 메모리 관리 모드의 차이점과 각각 적합한 사용 사례를 정리하세요.
4. `=destroy`와 `=copy`를 정의한 `ScopedTimer` 타입(생성 시 `std/monotimes`로 시작 시각 기록, 소멸 시 경과 시간 출력)을 구현해 RAII 동작을 확인하세요.
5. 이중 연결 리스트의 `Node`에서 `prev` 필드에 `{.cursor.}`를 붙일 때의 장점과 주의해야 할 수명(lifetime) 조건을 설명하세요.

---

📖 [◀ 이전: 9장. 케이스 오브젝트(Variant Object)와 distinct 타입](ch09-케이스오브젝트와distinct.md) | [목차](00-목차.md) | [다음: 11장. 제네릭(Generics), 이터레이터와 클로저 ▶](ch11-제네릭이터레이터와클로저.md)
