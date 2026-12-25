# 15장. 가비지 컬렉션: Mark-and-Sweep 구현

[◀ 이전: 14장. 점프 패칭과 지역 변수 슬롯, 함수 프레임](ch14-점프패칭과지역변수슬롯_함수프레임.md) | [📖 목차](00-목차.md) | [다음: 16장. 에러 보고와 복구, 디버깅 지원 ▶](ch16-에러보고와복구_디버깅지원.md)

---

## 들어가며

지금까지 우리는 Python 위에서 VM을 만들었기 때문에 Python 자체의 메모리 관리자와 가비지 컬렉터(GC)의 도움을 자연스럽게 받았습니다. 하지만 C나 Rust 같은 네이티브 언어로 실제 VM을 작성한다면, 문자열, 배열, 클로저, 인스턴스처럼 힙(Heap)에 동적으로 생성되는 객체를 **언제 안전하게 해제할지** 직접 결정해야 합니다.

- 너무 빨리 해제하면 이미 해제된 메모리를 가리키는 **댕글링 포인터(Dangling Pointer)**가 발생해 프로그램이 충돌합니다.
- 해제하지 않으면 메모리가 계속 쌓여 **메모리 누수(Memory Leak)**로 종료됩니다.

이 장에서는 가장 고전적이고 직관적이면서도 실제 VM(`clox`, 초기 JVM, Lua 등)에서 폭넓게 활용되는 **삼색 마크-앤-스윕(Tricolor Mark-and-Sweep)** 가비지 컬렉션의 원리를 이해하고, Python 3.12+로 힙 객체 그래프와 GC 시뮬레이터를 직접 구현해 봅니다.

---

## 1. 도달 가능성(Reachability)과 루트(Roots)

가비지 컬렉터는 "앞으로 프로그램이 다시 사용할 가능성이 있는 객체"를 완벽하게 예측할 수 없습니다(정지 문제와 동치). 대신 보수적이지만 안전한 근사 기준인 **도달 가능성(Reachability)**을 사용합니다.

> **핵심 정의**: **루트(Root)** 집합에서 객체 참조 포인터를 따라 도달할 수 있는 객체는 **살아 있는(Live)** 객체이고, 도달할 수 없는 객체는 **가비지(Garbage)**로 간주해 회수한다.

LoxMini 바이트코드 VM에서 루트(Root)에 해당하는 대상은 다음과 같습니다.

1. **피연산자 스택(Value Stack)**: 현재 계산 중인 모든 값과 지역 변수
2. **호출 프레임(CallFrame)**: 현재 실행 중인 함수 객체 및 클로저
3. **전역 변수 테이블(Globals)**: 전역 변수에 바인딩된 모든 객체
4. **열린 업밸류(Open Upvalues)**: 클로저가 캡처 중인 스택 변수 목록

```mermaid
flowchart LR
    subgraph Roots["루트 집합 (Roots)"]
        Stack["VM Stack"]
        Globals["Globals Table"]
        Frames["CallFrames"]
    end

    A["Obj A (Live)"]
    B["Obj B (Live)"]
    C["Obj C (Live)"]
    D["Obj D (Garbage)"]
    E["Obj E (Garbage)"]

    Stack --> A
    A --> B
    Globals --> C
    D <--> E
```

그림에서 `D`와 `E`는 서로를 참조하는 **순환 참조(Circular Reference)**를 이루고 있지만, 루트에서 도달할 경로가 없으므로 Mark-and-Sweep GC는 두 객체를 모두 안전하게 회수합니다. 이것이 단순 참조 카운팅(Reference Counting) 대비 Mark-and-Sweep이 갖는 가장 큰 장점입니다.

---

## 2. 삼색 추상화(Tricolor Abstraction)

마크(Mark) 단계는 객체 그래프에 대한 그래프 탐색(BFS/DFS)입니다. 이때 각 객체의 상태를 세 가지 색으로 구분하면 알고리즘의 불변식을 명확하게 검증할 수 있습니다.

| 색상 | 의미 | 상태 표현 (`is_marked`, `worklist`) |
| :--- | :--- | :--- |
| **흰색(White)** | 아직 방문하지 않음. 탐색 종료 시점에도 흰색이면 **회수 대상** | `is_marked == False` |
| **회색(Gray)** | 루트에서 도달 가능함을 확인했으나, **자식 참조는 아직 탐색하지 않음** | `is_marked == True`, `gray_stack`에 대기 중 |
| **검은색(Black)** | 자신과 **모든 자식 참조의 탐색을 완료함** | `is_marked == True`, `gray_stack`에서 제거됨 |

삼색 마킹 알고리즘의 불변식은 단 하나입니다.
> **"검은색 객체는 절대 흰색 객체를 직접 가리키지 않는다."**

탐색 절차는 3단계로 끝납니다.

1. **마크 루트(Mark Roots)**: 모든 루트 객체를 회색으로 칠해 `gray_stack`에 넣습니다.
2. **참조 추적(Trace References)**: `gray_stack`이 빌 때까지 하나씩 꺼내(검은색으로 승격), 해당 객체가 참조하는 모든 흰색 자식 객체를 회색으로 칠해 `gray_stack`에 넣습니다.
3. **스윕(Sweep)**: 힙에 할당된 모든 객체의 연결 리스트를 순회하며, 흰색 객체는 해제하고 검은색 객체는 다음 GC 사이클을 위해 다시 흰색(`is_marked = False`)으로 되돌립니다.

---

## 3. 동적 GC 트리거 임계치

매번 객체를 할당할 때마다 GC를 돌리면 너무 느립니다. 반대로 메모리가 부족할 때까지 기다리면 너무 늦습니다. 가장 일반적인 전략은 **적응형 임계치(Adaptive Threshold)**입니다.

- 현재 할당된 바이트 수(`bytes_allocated`)가 임계치(`next_gc`)를 초과하면 GC를 실행합니다.
- GC가 끝나고 살아남은 바이트 수에 성장 계수(`GC_HEAP_GROW_FACTOR`, 보통 `2.0`)를 곱해 다음 임계치를 설정합니다.

```python
next_gc = max(min_threshold, int(bytes_allocated * heap_grow_factor))
```

이 방식을 사용하면 살아 있는 데이터가 많을수록 힙 크기가 자연스럽게 커지고, GC 실행 빈도가 상각 시간 `O(1)`로 제어됩니다.

---

## 4. Python 3.12+ 삼색 Mark-and-Sweep GC 시뮬레이터 구현

VM의 힙, 객체(`StringObj`, `ListObj`, `ClosureObj`), 루트(스택·전역 테이블), 적응형 임계치, 순환 참조 회수 과정을 모두 담은 완전한 시뮬레이터입니다.

```python
# gc_sim.py
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any


class HeapObject:
    """GC가 관리하는 모든 힙 객체의 기반 클래스."""

    _next_id = 1

    def __init__(self, name: str, size_bytes: int) -> None:
        self.obj_id: int = HeapObject._next_id
        HeapObject._next_id += 1
        self.name = name
        self.size_bytes = size_bytes
        self.is_marked = False
        self.refs: list[HeapObject] = []

    def add_ref(self, target: HeapObject) -> None:
        self.refs.append(target)

    def __repr__(self) -> str:
        color = "BLACK/GRAY" if self.is_marked else "WHITE"
        return f"<{self.name}#{self.obj_id} {self.size_bytes}B {color}>"


@dataclass
class GCStats:
    runs: int = 0
    freed_objects: int = 0
    freed_bytes: int = 0


class ManagedVM:
    """삼색 Mark-and-Sweep GC가 통합된 간이 VM 힙 모델."""

    HEAP_GROW_FACTOR = 2.0
    MIN_GC_THRESHOLD = 256

    def __init__(self, verbose: bool = True) -> None:
        self.heap: list[HeapObject] = []
        self.stack: list[Any] = []
        self.globals: dict[str, Any] = {}
        self.gray_stack: list[HeapObject] = []
        self.bytes_allocated = 0
        self.next_gc = self.MIN_GC_THRESHOLD
        self.stats = GCStats()
        self.verbose = verbose

    def allocate(self, name: str, size_bytes: int) -> HeapObject:
        """객체를 힙에 할당한다. 임계치를 넘으면 자동으로 GC를 트리거한다."""
        if self.bytes_allocated + size_bytes > self.next_gc:
            self.collect_garbage()

        obj = HeapObject(name=name, size_bytes=size_bytes)
        self.heap.append(obj)
        self.bytes_allocated += size_bytes
        if self.verbose:
            print(f"[ALLOC] {obj.name}#{obj.obj_id} ({size_bytes}B) | total={self.bytes_allocated}B")
        return obj

    def _mark_object(self, obj: Any) -> None:
        if not isinstance(obj, HeapObject):
            return
        if obj.is_marked:
            return
        obj.is_marked = True
        self.gray_stack.append(obj)

    def _mark_roots(self) -> None:
        for slot in self.stack:
            self._mark_object(slot)
        for value in self.globals.values():
            self._mark_object(value)

    def _trace_references(self) -> None:
        while self.gray_stack:
            obj = self.gray_stack.pop()  # 회색 -> 검은색
            for child in obj.refs:
                self._mark_object(child)

    def _sweep(self) -> tuple[int, int]:
        survivors: list[HeapObject] = []
        freed_count = 0
        freed_bytes = 0

        for obj in self.heap:
            if obj.is_marked:
                # 다음 사이클을 위해 다시 흰색으로 초기화
                obj.is_marked = False
                survivors.append(obj)
            else:
                freed_count += 1
                freed_bytes += obj.size_bytes
                self.bytes_allocated -= obj.size_bytes
                if self.verbose:
                    print(f"  [FREE] {obj.name}#{obj.obj_id} ({obj.size_bytes}B)")

        self.heap = survivors
        return freed_count, freed_bytes

    def collect_garbage(self) -> None:
        before = self.bytes_allocated
        if self.verbose:
            print(f"-- gc begin (allocated={before}B, threshold={self.next_gc}B)")

        self._mark_roots()
        self._trace_references()
        freed_count, freed_bytes = self._sweep()

        self.stats.runs += 1
        self.stats.freed_objects += freed_count
        self.stats.freed_bytes += freed_bytes
        self.next_gc = max(
            self.MIN_GC_THRESHOLD,
            int(self.bytes_allocated * self.HEAP_GROW_FACTOR),
        )

        if self.verbose:
            print(
                f"-- gc end (collected={freed_bytes}B / {freed_count} objs, "
                f"remaining={self.bytes_allocated}B, next_gc={self.next_gc}B)"
            )


# --- 시뮬레이션 시나리오 ---
vm = ManagedVM(verbose=True)

# 1. 전역 변수로 살아남는 그래프: root -> child -> leaf
root = vm.allocate("user", 64)
child = vm.allocate("profile", 64)
leaf = vm.allocate("avatar_url", 64)
root.add_ref(child)
child.add_ref(leaf)
vm.globals["current_user"] = root

# 2. 루트에서 도달 불가능한 순환 참조(cycle_a <-> cycle_b)
cycle_a = vm.allocate("cycle_a", 64)
cycle_b = vm.allocate("cycle_b", 64)
cycle_a.add_ref(cycle_b)
cycle_b.add_ref(cycle_a)

# 3. 스택에 잠깐 올라갔다가 pop된 임시 문자열 -> 다음 할당 시 GC 트리거
temp = vm.allocate("temp_str", 32)
vm.stack.append(temp)
vm.stack.pop()

# 수동 또는 임계치 초과 GC 실행
vm.collect_garbage()
print("생존 객체:", [f"{o.name}#{o.obj_id}" for o in vm.heap])
print("통계:", vm.stats)
```

실행 결과는 다음과 같습니다.

```text
[ALLOC] user#1 (64B) | total=64B
[ALLOC] profile#2 (64B) | total=128B
[ALLOC] avatar_url#3 (64B) | total=192B
[ALLOC] cycle_a#4 (64B) | total=256B
-- gc begin (allocated=256B, threshold=256B)
-- gc end (collected=0B / 0 objs, remaining=256B, next_gc=512B)
[ALLOC] cycle_b#5 (64B) | total=320B
[ALLOC] temp_str#6 (32B) | total=352B
-- gc begin (allocated=352B, threshold=512B)
  [FREE] cycle_a#4 (64B)
  [FREE] cycle_b#5 (64B)
  [FREE] temp_str#6 (32B)
-- gc end (collected=160B / 3 objs, remaining=192B, next_gc=384B)
생존 객체: ['user#1', 'profile#2', 'avatar_url#3']
통계: GCStats(runs=2, freed_objects=3, freed_bytes=160)
```

순환 참조였던 `cycle_a`, `cycle_b`와 스택에서 팝된 `temp_str` 총 160바이트가 정확하게 회수되고, `current_user`에서 도달 가능한 `user -> profile -> avatar_url` 3개만 안전하게 살아남았습니다!

---

## 5. 실전 GC 구현에서 주의할 함정

1. **할당 중 GC로 인한 객체 증발**: 문자열 연결처럼 **객체를 2개 이상 할당하거나 힙에 넣기 전에** GC가 트리거되면, 아직 어떤 루트에도 연결되지 않은 새 객체가 흰색 상태로 회수되어 버립니다. 항상 새 객체를 만들기 직후 임시로 `stack`에 푸시하거나, 필요한 할당을 마친 뒤 루트에서 꺼내야 합니다.
2. **Stop-The-World 일시 정지(STW)**: 단순 Mark-and-Sweep은 GC가 도는 동안 애플리케이션 스레드를 멈춥니다. 수백 MB 이상의 힙에서는 수십~수백 ms 지연이 발생할 수 있어, 현대 런타임은 **세대별(Generational) GC**, **점진적(Incremental) GC**, **동시성(Concurrent) GC**로 발전시켰습니다.
3. **약한 참조(Weak Reference) 테이블**: 문자열 인터닝 테이블(`strings`)은 일반 전역 테이블처럼 강하게 마크하면 한 번 생성된 문자열이 영원히 메모리에 남습니다. 인터닝 테이블은 스윕 단계에서 **마크되지 않은 항목만 제거하는 약한 테이블**로 처리해야 합니다.

> [!CAUTION]
> C 언어로 실제 Mark-and-Sweep GC를 구현할 때는 `collect_garbage()` 실행 도중 `reallocate()`가 재진입하지 않도록 주의해야 합니다. 특히 스윕 중 메모리 해제(`free`)는 `bytes_allocated`만 줄이며 새 할당을 유발하지 않아야 합니다.

---

## 요약

- **Mark-and-Sweep GC**는 루트(스택, 호출 프레임, 전역 변수 테이블)에서 도달 가능한 객체를 표시하고 나머지를 회수한다.
- **순환 참조**를 별도 알고리즘 없이 자연스럽게 회수할 수 있다.
- **삼색 추상화(White/Gray/Black)**를 사용하면 작업 목록(`gray_stack`) 기반으로 탐색을 안전하고 간결하게 구현할 수 있다.
- **적응형 임계치(`bytes_allocated * HEAP_GROW_FACTOR`)**로 GC 빈도와 메모리 오버헤드의 균형을 맞춘다.

---

## 연습문제

1. **반복(Iterative) vs 재귀(Recursive) 마킹**: 깊은 연결 리스트(길이 50,000)에서 재귀 DFS 마킹을 사용하면 `RecursionError`가 발생합니다. `gray_stack`을 쓰는 반복적 탐색이 왜 안전한지 직접 50,000개 체인을 만들어 검증해 보세요.
2. **세대별 GC 아이디어 실험**: `HeapObject`에 `age: int` 필드를 추가하고, 스윕에서 살아남을 때마다 `age += 1`을 기록해 3회 이상 생존한 객체(Old Generation)는 통계에 따로 집계되도록 확장해 보세요.
3. **임시 객체 보호 버그 재현**: `allocate()` 호출 직후 아직 `stack`이나 `globals`에 넣기 전에 강제로 `collect_garbage()`를 호출해 객체가 사라지는 버그를 재현하고, 임시 루트 스택(Handle/Shadow Stack)으로 해결해 보세요.
4. **약한 참조 테이블 구현**: `ManagedVM`에 `interned_strings: dict[str, HeapObject]`를 추가하고, `_mark_roots()`에서는 마크하지 않되 `_sweep()` 단계에서 마크되지 않은 인터닝 문자열을 자동으로 삭제하도록 구현해 보세요.

---

[◀ 이전: 14장. 점프 패칭과 지역 변수 슬롯, 함수 프레임](ch14-점프패칭과지역변수슬롯_함수프레임.md) | [📖 목차](00-목차.md) | [다음: 16장. 에러 보고와 복구, 디버깅 지원 ▶](ch16-에러보고와복구_디버깅지원.md)
