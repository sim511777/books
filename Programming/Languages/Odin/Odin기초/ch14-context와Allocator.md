# 14장. 암묵적 context와 Allocator / Arena 패턴

📖 [◀ 이전: 13장. defer, or_else와 or_return 에러 처리](ch13-defer와에러처리.md) | [목차](00-목차.md) | [다음: 15장. 패키지 구조, 파일 입출력과 테스트 ▶](ch15-패키지파일입출력과테스트.md)

---

C나 Zig에서 커스텀 메모리 할당자를 사용하려면 보통 모든 함수의 매개변수 목록에 `allocator`를 직접 넘겨야 합니다. 반면 Odin은 모든 프로시저 호출 시 **`context`**라는 구조체를 **암묵적(implicit)**으로 함께 전달합니다. 덕분에 전역 변수에 의존하지 않으면서도, 호출자가 원하는 스코프에서 할당자·임시 할당자·로거 등을 자유롭게 교체할 수 있습니다.

이 장에서는 Odin을 다른 시스템 언어와 뚜렷하게 구분 짓는 핵심 기능인 암묵적 `context`의 원리와, 실무에서 가장 강력한 메모리 관리 전략인 `temp_allocator`, **Arena 패턴**, 그리고 **`Tracking_Allocator` 기반 누수 탐지**를 살펴봅니다.

![암묵적 context와 Allocator 흐름](images/ch14-context-allocator.svg)

---

## 14.1 암묵적 context의 구조와 스코프 규칙

Odin의 기본 호출 규약(`"odin"`)을 사용하는 모든 프로시저 안에서는 별도로 선언하지 않아도 `context` 변수를 바로 읽고 쓸 수 있습니다. `context`는 `base:runtime`(또는 기본 런타임)의 `Context` 구조체이며, 주요 필드는 다음과 같습니다.

| 필드 | 역할 |
|------|------|
| `allocator` | `new`, `make`, `append`, `delete` 등이 사용하는 기본 메모리 할당자 |
| `temp_allocator` | 짧은 수명의 임시 메모리 할당을 위한 할당자 (`free_all`로 일괄 해제) |
| `logger` | `core:log` 패키지가 사용하는 로거 |
| `assertion_failure_proc` | `assert`, `panic`, `ensure` 실패 시 호출될 처리 프로시저 |
| `random_generator` | `core:math/rand`가 사용하는 기본 난수 생성기 |
| `user_ptr`, `user_index` | 라이브러리/프레임워크가 임의의 컨텍스트 데이터를 전달할 수 있는 사용자 슬롯 |

### 스코프 기반 재정의(Scoped Override)

`context`는 전역 변수가 아니라 **각 호출 스택 프레임에 복사되어 전달되는 값**입니다. 따라서 어떤 블록 안에서 `context.allocator`를 변경하면 **그 블록과 그 안에서 호출되는 하위 프로시저에만** 영향을 미치고, 블록을 벗어나는 순간 원래의 `context`로 자동 복원됩니다.

```odin
package main

import "core:fmt"
import "core:mem"

allocate_greeting :: proc(name: string) -> string {
	// 호출자가 어떤 allocator를 지정했는지 몰라도 자동으로 사용합니다.
	return fmt.aprintf("안녕하세요, %s님!", name)
}

main :: proc() {
	backing: [1024]byte
	arena: mem.Arena
	mem.arena_init(&arena, backing[:])
	arena_alloc := mem.arena_allocator(&arena)

	{
		// 이 블록 안에서는 arena_alloc이 기본 할당자가 됩니다.
		context.allocator = arena_alloc
		msg := allocate_greeting("Odin")
		fmt.println(msg)
		fmt.printfln("아레나 사용량: %d / %d 바이트", arena.offset, len(backing))
		// 개별 delete(msg) 없이도 블록 끝에서 한 번에 비울 수 있습니다.
	}

	// 블록을 벗어나면 context.allocator는 자동으로 원래 힙 할당자로 돌아갑니다.
	mem.arena_free_all(&arena)
	fmt.printfln("해제 후 아레나 사용량: %d 바이트", arena.offset)
}
```

### 주의: `"c"` 호출 규약과 `context`

C 라이브러리 콜백처럼 `"c"` 호출 규약으로 선언된 프로시저에는 `context`가 자동으로 전달되지 않습니다. 따라서 `"c"` 프로시저 안에서 Odin의 `fmt.println`, `make`, `log.info` 등을 호출하려면 먼저 다음과 같이 기본 컨텍스트를 복구해야 합니다.

```odin
import "base:runtime"
import "core:fmt"

my_c_callback :: proc "c" () {
	context = runtime.default_context()
	fmt.println("C 콜백 안에서도 안전하게 동작합니다!")
}
```

---

## 14.2 context.allocator와 명시적 할당자 전달

Odin의 내장 메모리 연산은 별도의 할당자를 넘기지 않으면 기본적으로 `context.allocator`를 사용합니다.

- `new(T)` / `new_clone(val)` / `free(ptr)`
- `make([]T, len)` / `make([dynamic]T)` / `make(map[K]V)`
- `append(&arr, ...)` / `reserve(&arr, cap)` / `resize(&arr, len)`
- `delete(slice)` / `delete(dyn_arr)` / `delete(m)` / `delete(str)`

동적 배열(`[dynamic]T`)과 맵(`map[K]V`)은 **생성 당시의 `allocator`를 내부 필드에 함께 저장**합니다. 따라서 나중에 다른 스코프에서 `context.allocator`가 바뀌어 있더라도, `append`나 `delete`는 처음 생성된 올바른 할당자를 사용해 메모리를 늘리거나 해제합니다.

한편, 특정 할당 하나만 다른 할당자를 쓰고 싶다면 스코프의 `context.allocator`를 바꾸는 대신 **마지막 인자로 할당자를 명시적으로 전달**할 수도 있습니다.

```odin
package main

import "core:fmt"

main :: proc() {
	// context.allocator 대신 temp_allocator만 콕 집어 사용
	nums := make([dynamic]int, 0, 8, allocator = context.temp_allocator)
	append(&nums, 10, 20, 30)
	fmt.printfln("임시 배열: %v", nums)

	// temp_allocator는 free_all로 일괄 해제합니다.
	free_all(context.temp_allocator)
}
```

---

## 14.3 context.temp_allocator: 임시 메모리 관리

프로그래밍을 하다 보면 "잠깐 문자열을 조합해 화면에 출력하거나, 이번 프레임에만 필요한 목록을 만들고 바로 버리고 싶은" 상황이 수없이 많습니다. 매번 `make`/`defer delete`를 반복하고 OS 힙 할당자를 호출하는 대신, Odin은 **`context.temp_allocator`**를 기본으로 제공합니다.

```odin
package main

import "core:fmt"
import "core:strings"

format_item :: proc(index: int, name: string) -> string {
	// fmt.tprintf는 내부적으로 context.temp_allocator를 사용합니다.
	return fmt.tprintf("[%02d] %s", index, strings.to_upper(name, context.temp_allocator))
}

main :: proc() {
	items := []string{"apple", "banana", "cherry"}

	for item, i in items {
		// 반복이 끝날 때마다 임시 메모리를 한 번에 비웁니다.
		defer free_all(context.temp_allocator)

		label := format_item(i + 1, item)
		fmt.println(label)
	}
}
```

실행 결과:

```text
[01] APPLE
[02] BANANA
[03] CHERRY
```

게임 루프나 웹 서버 요청 처리 루프에서는 각 프레임(또는 각 요청)의 끝에 `free_all(context.temp_allocator)`를 한 줄만 호출하면 그 프레임에서 만든 수많은 임시 문자열과 버퍼가 **O(1)에 가까운 비용**으로 정리됩니다.

> **주의**: `temp_allocator`로 할당한 포인터나 슬라이스를 **오래 살아남는 구조체나 전역 변수에 저장하지 마세요.** 다음 `free_all(context.temp_allocator)`가 호출되는 순간 그 메모리가 덮어씌워져 댕글링 포인터(dangling pointer) 버그가 발생합니다. 오래 보관해야 한다면 `strings.clone(s)`처럼 기본 힙 할당자로 복사해 두어야 합니다.

---

## 14.4 Arena 패턴과 core:mem/virtual

**아레나(Arena, 선형 할당자)**는 수명을 공유하는 객체들을 하나의 큰 메모리 덩어리에 순서대로(bump pointer 방식) 쌓아 두고, 작업이 끝났을 때 **한 번에 `free_all`**로 정리하는 패턴입니다. 개별 `free`를 수천 번 호출할 필요가 없어 속도도 빠르고 메모리 단편화도 사라집니다.

### 1) 고정 버퍼 아레나: `core:mem`의 `mem.Arena`

스택 배열이나 미리 할당해 둔 슬라이스를 backing buffer로 삼을 때는 `mem.Arena`를 사용합니다. 크기를 미리 예측할 수 있는 작은 작업에 이상적입니다.

```odin
package main

import "core:fmt"
import "core:mem"

main :: proc() {
	buf: [4096]byte
	arena: mem.Arena
	mem.arena_init(&arena, buf[:])
	alloc := mem.arena_allocator(&arena)

	// 임시 체크포인트 저장/복원도 지원합니다.
	tmp := mem.arena_temp_begin(&arena)
	scratch := make([]int, 16, alloc)
	scratch[0] = 42
	fmt.printfln("체크포인트 중 사용량: %d", arena.offset)
	mem.arena_temp_end(tmp)
	fmt.printfln("복원 후 사용량: %d", arena.offset)

	// 전체 비우기
	mem.arena_free_all(&arena)
}
```

### 2) 자동 확장 가상 메모리 아레나: `core:mem/virtual`

실제 애플리케이션에서는 얼마나 많은 메모리가 필요할지 미리 정확히 알기 어렵습니다. 이때는 `core:mem/virtual`의 `vmem.Arena`를 사용합니다. OS 가상 메모리를 필요할 때마다 블록 단위로 자동 확장(growing)해 주므로 크기 제한을 걱정하지 않고 쓸 수 있습니다.

```odin
package main

import "core:fmt"
import vmem "core:mem/virtual"

Node :: struct {
	id:   int,
	name: string,
}

build_nodes :: proc(count: int) -> []Node {
	nodes := make([]Node, count)
	for i in 0..<count {
		nodes[i] = Node{
			id   = i,
			name = fmt.aprintf("node_%d", i),
		}
	}
	return nodes
}

main :: proc() {
	arena: vmem.Arena
	err := vmem.arena_init_growing(&arena)
	if err != nil {
		panic("아레나 초기화 실패")
	}
	defer vmem.arena_destroy(&arena) // OS에 가상 메모리 반납

	context.allocator = vmem.arena_allocator(&arena)

	nodes := build_nodes(5)
	for n in nodes {
		fmt.printfln("%d -> %s", n.id, n.name)
	}
	// 각 node.name과 nodes 슬라이스를 개별 해제하지 않아도
	// defer vmem.arena_destroy(&arena)가 한 번에 모두 정리합니다.
}
```

### 할당자 전략 비교

| 할당자 | 해제 방식 | 크기 확장 | 적합한 용도 |
|--------|-----------|-----------|-------------|
| `runtime.default_allocator()` | 개별 `free`/`delete` | 무제한(OS 힙) | 수명이 서로 다른 장기 객체 |
| `context.temp_allocator` | `free_all` | 자동(링/아레나) | 프레임/요청 단위 임시 문자열, 스크래치 버퍼 |
| `mem.Arena` | `arena_free_all` / 체크포인트 | 고정 버퍼 | 임베디드, 스택 기반 고정 작업 |
| `vmem.Arena` | `arena_free_all` / `arena_destroy` | 자동(가상 메모리) | 파서, 레벨/씬 단위, 배치 처리 전체 |

---

## 14.5 Tracking_Allocator로 메모리 누수 잡기

Odin 표준 라이브러리의 `mem.Tracking_Allocator`를 `main()` 시작 부분에 걸어 두면, 프로그램이 종료될 때 **해제되지 않은 메모리(누수)**와 **잘못된 `free`(double free 등)**를 정확한 파일명·줄 번호와 함께 리포트해 줍니다. 보통 `when ODIN_DEBUG` 블록으로 감싸 디버그 빌드에서만 활성화합니다.

```odin
package main

import "core:fmt"
import "core:mem"

leaky_func :: proc() {
	_ = make([]int, 10) // 일부러 delete를 빠뜨립니다.
}

main :: proc() {
	when ODIN_DEBUG {
		track: mem.Tracking_Allocator
		mem.tracking_allocator_init(&track, context.allocator)
		context.allocator = mem.tracking_allocator(&track)

		defer {
			if len(track.allocation_map) > 0 {
				fmt.eprintfln("=== 메모리 누수 %d건 발견 ===", len(track.allocation_map))
				for _, entry in track.allocation_map {
					fmt.eprintfln(" - %v바이트 @ %v", entry.size, entry.location)
				}
			}
			if len(track.bad_free_array) > 0 {
				fmt.eprintfln("=== 잘못된 해제 %d건 발견 ===", len(track.bad_free_array))
				for entry in track.bad_free_array {
					fmt.eprintfln(" - %p @ %v", entry.memory, entry.location)
				}
			}
			mem.tracking_allocator_destroy(&track)
		}
	}

	ok_buf := make([]int, 4)
	defer delete(ok_buf)

	leaky_func()
}
```

`odin run . -debug`로 실행하면 다음과 비슷한 리포트가 표준 에러로 출력됩니다.

```text
=== 메모리 누수 1건 발견 ===
 - 80바이트 @ .../main.odin(7:6)
```

이 패턴은 모든 Odin 프로젝트의 `main()`에 기본 템플릿처럼 넣어 둘 만큼 실용적입니다.

---

## 14.6 context.logger와 사용자 정의 컨텍스트

`context`는 메모리 할당자뿐만 아니라 로깅과 사용자 정의 상태 전달에도 똑같이 활용됩니다.

```odin
package main

import "core:log"

process_job :: proc(id: int) {
	log.infof("작업 %d 시작", id)
	if id < 0 {
		log.warnf("잘못된 작업 ID: %d", id)
		return
	}
	log.debugf("작업 %d 처리 중...", id)
}

main :: proc() {
	context.logger = log.create_console_logger()
	defer log.destroy_console_logger(context.logger)

	process_job(1)
	process_job(-3)
}
```

`process_job`은 로거를 매개변수로 받지 않았지만, `main()`이 설정한 콘솔 로거로 로그가 출력됩니다. 테스트 환경에서는 로거를 끄거나 메모리 버퍼 로거로 바꾸기만 하면 코드 수정 없이 출력 방식을 바꿀 수 있습니다.

또한 `context.user_ptr`과 `context.user_index`를 활용하면 깊은 호출 트리를 따라 특정 앱 상태 포인터나 요청 ID를 암묵적으로 전달할 수도 있습니다.

---

## 요약

- Odin의 모든 `"odin"` 호출 규약 프로시저는 암묵적으로 `context` 구조체를 전달받으며, `allocator`, `temp_allocator`, `logger` 등을 담고 있습니다.
- `context` 수정은 현재 블록 스코프와 하위 호출에만 영향을 미치고, 블록을 벗어나면 자동으로 원래 값으로 복원됩니다.
- `"c"` 호출 규약 콜백 안에서 Odin 기능을 쓰려면 `context = runtime.default_context()`를 먼저 실행해야 합니다.
- 짧은 수명의 임시 메모리는 `context.temp_allocator`와 `free_all(context.temp_allocator)`로, 작업/레벨 단위의 묶음 메모리는 `mem.Arena` 또는 `vmem.Arena`로 관리합니다.
- 디버그 빌드에서는 `mem.Tracking_Allocator`를 `context.allocator`에 감싸 메모리 누수와 잘못된 해제를 즉시 탐지할 수 있습니다.

---

## 연습문제

1. `main()`에서 `mem.Tracking_Allocator`를 설정하고, 정상 해제되는 슬라이스 1개와 일부러 누수시킨 동적 배열 1개를 만든 뒤 `odin run . -debug`로 누수 위치가 정확히 출력되는지 확인해 보세요.
2. `for` 루프 1000회 동안 `fmt.tprintf`로 문자열을 생성하고 매 반복 끝에서 `free_all(context.temp_allocator)`를 호출하는 프로그램과, 호출하지 않는 프로그램의 차이를 관찰해 보세요.
3. `vmem.Arena`를 이용해 100개의 구조체(각각 동적으로 만든 `name: string` 포함)를 생성하고 출력한 뒤, 개별 `delete` 없이 `vmem.arena_destroy`만으로 누수 없이 정리되는지 확인해 보세요.
4. `mem.arena_temp_begin`과 `mem.arena_temp_end`를 사용해 아레나의 앞부분 데이터는 유지하면서 뒷부분 임시 데이터만 되돌리는 예제를 작성해 보세요.
5. `context.logger`를 `log.create_console_logger(lowest = .Warning)`으로 설정해 `Info` 로그는 숨겨지고 `Warning`/`Error` 로그만 출력되는지 테스트해 보세요.

---

📖 [◀ 이전: 13장. defer, or_else와 or_return 에러 처리](ch13-defer와에러처리.md) | [목차](00-목차.md) | [다음: 15장. 패키지 구조, 파일 입출력과 테스트 ▶](ch15-패키지파일입출력과테스트.md)
