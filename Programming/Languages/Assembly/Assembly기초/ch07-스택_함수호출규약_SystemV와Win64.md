# 7장. 스택, 함수 호출 규약 (System V와 Win64)

[◀ 이전: 6장. 분기, 조건 점프와 반복문 구현](ch06-분기_조건점프와반복문구현.md) | [📖 목차](00-목차.md) | [다음: 8장. 주소 지정 모드, 배열과 구조체 ▶](ch08-주소지정모드_배열과구조체.md)

---

현실의 프로그램은 하나의 거대한 `_start` 블록이 아니라 수많은 **함수(Function / Procedure)**의 호출과 반환으로 구성됩니다. 어셈블리에서 함수를 호출하고 C 라이브러리(`libc`, Win32 API 등)와 안전하게 상호운용하려면 **스택(Stack)의 동작 원리**와 운영체제별 **함수 호출 규약(Calling Convention / ABI)**을 정확히 이해해야 합니다.

![x86-64 스택 프레임 구조](images/asm-x86-64-stack-frame.svg)

---

## 7.1 스택과 핵심 명령어: `push`, `pop`, `call`, `ret`

x86-64의 스택은 **높은 주소에서 낮은 주소로 자라는(grows downward) LIFO(Last-In, First-Out)** 메모리 영역입니다. `rsp` 레지스터는 항상 **가장 마지막에 삽입된(가장 낮은 주소의) 유효 데이터**를 가리킵니다.

| 명령어 | 정확한 내부 동작 (64비트 모드) | 비고 |
| --- | --- | --- |
| `push src` | `rsp -= 8`<br>`[rsp] = src` | `src`는 64비트 레지스터/메모리 또는 부호 확장되는 `imm8`/`imm32` |
| `pop dst` | `dst = [rsp]`<br>`rsp += 8` | `dst`는 64비트 레지스터/메모리 |
| `call target` | `push rip` (다음 명령어 복귀 주소 저장)<br>`jmp target` | `rsp`가 **8바이트 감소** |
| `ret` | `pop rip` (복귀 주소 꺼내 점프) | `rsp`가 **8바이트 증가** |

### 함수 프롤로그와 에필로그

지역 변수가 많거나 디버거의 콜스택 추적(frame pointer)이 필요할 때, 함수 시작과 끝에서 `rbp`를 기준점으로 삼는 프롤로그/에필로그 패턴을 사용합니다.

```nasm
my_func:
    ; --- 프롤로그 (Prologue) ---
    push rbp                 ; 이전 함수의 프레임 포인터 보존 (rsp -= 8)
    mov  rbp, rsp            ; 현재 함수의 프레임 기준점 설정
    sub  rsp, 32             ; 지역 변수 32바이트 공간 확보

    ; ... 함수 본문 ...
    ; 지역 변수 접근: [rbp - 8], [rbp - 16], ...

    ; --- 에필로그 (Epilogue) ---
    mov  rsp, rbp            ; (또는 leave 명령어 한 줄로 대체 가능!)
    pop  rbp                 ; 이전 프레임 포인터 복원
    ret                      ; 복귀 주소로 점프
```

`leave` 명령어는 정확히 `mov rsp, rbp` + `pop rbp`와 같습니다. 최적화(`-O2`)가 켜지면 컴파일러는 `rbp`를 일반 레지스터로 재활용하기 위해 프레임 포인터를 생략(`-fomit-frame-pointer`)하고 모든 지역 변수를 `rsp` 기준으로만 접근하기도 합니다.

---

## 7.2 16바이트 스택 정렬 규칙 (Stack Alignment)

x86-64 ABI(System V, Win64 공통)에서 가장 자주 실수하는 규칙이 바로 **16바이트 스택 정렬**입니다.

> [!IMPORTANT]
> **`call` 명령어를 실행하기 직전에 `rsp`는 반드시 16의 배수(`rsp % 16 == 0`)여야 합니다.**

`call` 명령어가 복귀 주소(8바이트)를 스택에 push하므로, **피호출 함수(callee)의 첫 명령어에 진입하는 순간에는 항상 `rsp % 16 == 8`** 상태가 됩니다.

```text
호출 전 (Caller):           rsp = 0x7fffffffe000  (16의 배수 ✅)
call func 실행 직후 (Callee): rsp = 0x7fffffffdff8  (16의 배수 + 8, 복귀 주소 8바이트 저장)
push rbp 실행 직후:          rsp = 0x7fffffffdff0  (다시 16의 배수 ✅)
```

만약 함수가 `push rbp` 없이 바로 다른 함수를 `call`해야 한다면, 진입 시 `rsp % 16 == 8`이므로 **`sub rsp, 8`**을 해서 다시 16의 배수로 맞춰야 합니다. 정렬을 지키지 않으면 `printf`, `malloc` 같은 라이브러리 함수 내부의 SSE/AVX 명령어(`movaps`)가 **즉시 세그멘테이션 폴트(`SIGSEGV`)**를 일으킵니다.

---

## 7.3 Caller-saved vs Callee-saved 레지스터

함수 호출을 가로질러 어떤 레지스터 값이 보존되어야 하는지는 **호출 규약(ABI)**으로 엄격히 약속되어 있습니다.

- **Caller-saved (휘발성, Volatile)**: 피호출 함수가 마음대로 덮어써도 됩니다. 호출하는 쪽(Caller)이 그 값을 계속 쓰고 싶다면 `call` 전에 직접 스택에 저장해야 합니다.
- **Callee-saved (비휘발성, Non-volatile)**: 피호출 함수가 이 레지스터를 사용하려면 **진입 시 스택에 `push`했다가 반환 전 `pop`으로 원래 값을 복원**해야 합니다.

---

## 7.4 System V AMD64 ABI vs Microsoft x64 ABI (Win64)

Linux/macOS/BSD가 사용하는 **System V AMD64 ABI**와 Windows가 사용하는 **Microsoft x64 ABI**는 비슷하면서도 결정적인 차이가 있습니다.

| 항목 | System V AMD64 ABI (Linux, macOS) | Microsoft x64 ABI (Windows) |
| --- | --- | --- |
| 정수/포인터 인자 1~6 | **`rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`** | **`rcx`, `rdx`, `r8`, `r9`** (4개뿐) |
| 부동소수점 인자 | `xmm0` ~ `xmm7` (8개) | `xmm0` ~ `xmm3` (4개, 정수 슬롯과 공유!) |
| 초과 인자 전달 | 스택 (오른쪽 → 왼쪽 순 push) | 스택 (Shadow Space 위에 배치) |
| 반환값 | 정수: `rax` (`rdx:rax`), 실수: `xmm0` | 정수: `rax`, 실수: `xmm0` |
| **Callee-saved (정수)** | `rbx`, `rbp`, `rsp`, `r12`~`r15` | `rbx`, `rbp`, `rsp`, **`rdi`, `rsi`**, `r12`~`r15` |
| **Caller-saved (정수)** | `rax`, `rcx`, `rdx`, `rdi`, `rsi`, `r8`~`r11` | `rax`, `rcx`, `rdx`, `r8`~`r11` |
| **Shadow Space (Home Space)** | 없음 | **필수! 호출자가 항상 스택에 32바이트 확보** |
| **Red Zone** | **`rsp` 아래 128바이트 보호** (시그널 안전) | 없음 |
| 가변 인자(`printf` 등) | `al`에 사용된 `xmm` 레지스터 개수 전달 | 일반 인자와 동일 (실수를 대응 정수 레지스터에도 복사) |

### Shadow Space (Win64)

Windows x64에서 함수를 호출할 때는 인자가 0개이든 4개이든 상관없이, **호출자(Caller)가 `call` 전에 반드시 `rsp` 아래에 32바이트(`4 × 8`)의 빈 공간**을 확보해야 합니다. 피호출 함수가 레지스터 인자 4개(`rcx`, `rdx`, `r8`, `r9`)를 디버깅이나 가변 인자 처리를 위해 자유롭게 백업(spill)할 수 있도록 보장하는 영역입니다.

```nasm
; Win64에서 printf("Sum = %d\n", 42) 호출 예시
    sub  rsp, 40             ; 32(Shadow Space) + 8(진입 시 8바이트 오프셋 보정) = 40!
    lea  rcx, [fmt]          ; 1번째 인자
    mov  edx, 42             ; 2번째 인자
    call printf
    add  rsp, 40
```

> [!WARNING]
> Win64에서 `sub rsp, 32`만 하면 `call` 직전 `rsp % 16 == 8`이 되어 정렬이 깨집니다! 함수 진입 시 `rsp % 16 == 8` 상태였다면 `32 + 8 = 40`바이트를 빼야 `rsp % 16 == 0`과 32바이트 Shadow Space를 동시에 만족합니다.

### Red Zone과 리프 함수 (Leaf Function)

- **리프 함수(Leaf Function)**: 내부에서 **다른 함수를 전혀 호출하지 않는 함수**입니다.
- **Red Zone (System V 전용)**: `rsp`보다 **낮은 주소 방향 128바이트**는 운영체제 시그널 핸들러나 인터럽트가 절대 덮어쓰지 않는다고 보장하는 영역입니다.

따라서 System V 리프 함수는 `sub rsp, N` / `add rsp, N`조차 생략하고 `[rsp - 8]`, `[rsp - 16]` 등을 지역 변수로 바로 쓸 수 있습니다. (단, 리눅스 커널 코드에서는 인터럽트 스택을 보호하기 위해 `-mno-red-zone`으로 비활성화합니다.)

```nasm
; System V 리프 함수 예시: Red Zone 활용
leaf_swap_sum:
    mov [rsp - 8], rdi       ; sub rsp 없이 안전하게 Red Zone 사용
    mov [rsp - 16], rsi
    mov rax, [rsp - 8]
    add rax, [rsp - 16]
    ret
```

---

## 7.5 실습 예제: 재귀 함수 `factorial` 구현 및 C 호출 호환

System V AMD64 ABI를 완벽히 지켜 재귀적으로 팩토리얼(`n!`)을 계산하고, `printf`를 호출해 결과를 출력하는 예제입니다.

```nasm
; ch07_fact.asm — Linux x86-64 (System V AMD64 ABI, gcc 링크용)
default rel
global main
extern printf

section .rodata
    fmt db "10! = %ld", 10, 0

section .text
; unsigned long fact(unsigned long n)
; 입력: rdi = n, 출력: rax = n!
fact:
    cmp rdi, 1
    ja  .recurse             ; n > 1 이면 재귀 호출
    mov eax, 1               ; 기본 사례: n <= 1 -> return 1
    ret

.recurse:
    push rbx                 ; Callee-saved 레지스터 보존 (rsp: 8 -> 0, 16바이트 정렬 완료!)
    mov  rbx, rdi            ; n 값을 호출 간에 안전한 rbx에 백업

    sub  rdi, 1              ; 인자: n - 1
    call fact                ; rax = fact(n - 1)

    imul rax, rbx            ; rax = n * fact(n - 1)
    pop  rbx                 ; rbx 복원
    ret

main:
    push rbp                 ; rsp: 8 -> 0 (16바이트 정렬 완료!)
    mov  rbp, rsp

    mov  edi, 10             ; 1번째 인자: n = 10
    call fact                ; rax = 3628800

    lea  rdi, [fmt]          ; 1번째 인자: 포맷 문자열
    mov  rsi, rax            ; 2번째 인자: 계산 결과
    xor  eax, eax            ; 가변 인자 함수: 사용된 xmm 레지스터 개수 = 0!
    call printf

    xor  eax, eax            ; main 반환값 0
    pop  rbp
    ret
```

`fact` 함수에서 `push rbx` 하나가 두 가지 역할을 동시에 수행한 점에 주목하세요.
1. Callee-saved 레지스터 `rbx`의 원래 값을 보존
2. 함수 진입 시 8바이트 어긋나 있던 `rsp`를 `call fact` 직전에 **정확히 16바이트 정렬**

빌드 및 실행 결과입니다. (`-no-pie` 없이도 `default rel` 덕분에 PIE로 깔끔하게 빌드됩니다.)

```bash
nasm -f elf64 ch07_fact.asm -o ch07_fact.o
gcc ch07_fact.o -o ch07_fact
./ch07_fact
```

```text
10! = 3628800
```

---

## 7.6 자주 하는 실수와 모범 사례

| 흔한 실수 | 증상 | 해결 방법 |
| --- | --- | --- |
| `call printf` 전 16바이트 정렬 누락 | `printf` 내부 `movaps`에서 `SIGSEGV` | `push` 개수가 짝수/홀수인지 확인 (`call` 직전 `rsp % 16 == 0`) |
| `printf` 호출 시 `xor eax, eax` 누락 (SysV) | 가변 인자 오류 또는 알 수 없는 동작 | 사용한 `xmm` 인자 개수(없으면 `0`)를 `eax`에 설정 |
| Callee-saved(`rbx`, `r12`~`r15`) 미복원 | 호출자 함수의 변수가 망가지는 기이한 버그 | 사용 전 `push`, `ret` 전 역순으로 `pop` |
| Win64에서 Shadow Space(32바이트) 누락 | 피호출 함수가 스택의 복귀 주소/지역 변수 파괴 | 항상 최소 32바이트(정렬 포함 40바이트) 확보 |
| 리눅스 코드를 Windows로 옮기며 `rdi`/`rsi` 사용 | 인자가 엉뚱한 값으로 전달됨 | Win64는 `rcx`, `rdx`, `r8`, `r9` 순서 |

---

## 요약

1. x86-64 스택은 낮은 주소로 자라며, `call`은 복귀 주소를 push(8바이트)하고 점프하며 `ret`은 이를 pop하여 복귀한다.
2. **`call` 직전 `rsp`는 항상 16의 배수**여야 한다(진입 시 `rsp % 16 == 8`).
3. System V는 `rdi, rsi, rdx, rcx, r8, r9`로 6개 인자를 넘기고 128바이트 Red Zone을 제공하며, Win64는 `rcx, rdx, r8, r9`로 4개 인자를 넘기고 32바이트 Shadow Space가 필수다.
4. Callee-saved 레지스터는 반드시 보존·복원하고, Caller-saved 레지스터는 `call` 이후 값이 바뀔 수 있다고 가정해야 한다.
5. `printf` 같은 가변 인자 함수를 System V에서 호출할 때는 `al`에 사용한 `xmm` 레지스터 개수를 담아야 한다.

---

## 연습문제

1. 어떤 System V 함수가 진입 직후 `push rbx`, `push r12`, `push r13` 세 줄을 실행했습니다. 이 상태에서 다른 함수를 `call`하기 위해 `sub rsp, N`을 실행해야 할 때, 가능한 가장 작은 `N`의 값은 얼마입니까? (이유도 설명하세요.)
2. `ch07_fact.asm`의 `fact` 함수를 반복문(비재귀)으로 바꾸어 스택을 전혀 사용하지 않는 리프 함수로 다시 작성하고, `n = 12`의 결과(`479001600`)를 출력해 보세요.
3. 두 개의 인자 `(rdi, rsi)`를 받아 `a + b`를 반환하는 대신, **7개의 정수 인자**를 모두 더해 반환하는 `sum7(a, b, c, d, e, f, g)` 함수를 System V AMD64 ABI로 작성하세요. (힌트: 7번째 인자 `g`는 함수 진입 시 `[rsp + 8]`에 있습니다.)
4. Win64 ABI로 `ch07_fact.asm`을 포팅한다면 `main`과 `fact`에서 어떤 레지스터와 스택 할당 크기를 바꿔야 하는지 코드로 작성해 비교해 보세요.

---

[◀ 이전: 6장. 분기, 조건 점프와 반복문 구현](ch06-분기_조건점프와반복문구현.md) | [📖 목차](00-목차.md) | [다음: 8장. 주소 지정 모드, 배열과 구조체 ▶](ch08-주소지정모드_배열과구조체.md)
