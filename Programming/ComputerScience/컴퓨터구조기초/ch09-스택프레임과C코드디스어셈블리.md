# 9장. 스택 프레임과 C 코드 디스어셈블리

[◀ 이전: 8장. 조건 분기, 반복문과 함수 호출 규약](ch08-조건분기_반복문과함수호출규약.md) | [📖 목차](00-목차.md) | [다음: 10장. CPU 파이프라인과 해저드 ▶](ch10-CPU파이프라인과해저드.md)

---

8장에서 함수 호출 규약을 통해 인자와 반환값이 오가는 규칙을 익혔다. 이번 장에서는 한 걸음 더 들어가, 함수가 실행되는 동안 자신의 지역 변수, 저장된 레지스터, 복귀 주소, 추가 인자를 메모리 어디에 배치하고 관리하는지 **스택 프레임(Stack Frame)** 구조를 해부한다.

이어서 실제 C 코드를 `gcc`로 컴파일(`-O0` vs `-O2`)하고 `objdump`와 `gdb`로 디스어셈블리 결과를 직접 읽어 보며, 고급 언어의 추상화가 기계어로 내려갈 때 어떤 변화가 일어나는지 확인한다.

---

## 9.1 스택 프레임(Stack Frame)의 구조

프로세스 메모리 공간에서 스택(Stack)은 **높은 주소에서 낮은 주소 방향으로 자란다.** 함수가 호출될 때마다 스택의 꼭대기(가장 낮은 주소)에 해당 함수만을 위한 작업 공간인 **스택 프레임**이 생성되고, 함수가 반환될 때 해제된다.

### x86-64 (System V AMD64) 스택 프레임

프레임 포인터(`rbp`)를 유지하는 전통적인 프레임(`-fno-omit-frame-pointer` 또는 `-O0`) 구조는 다음과 같다.

```text
  높은 주소
+---------------------------+
| 8번째 인자 (h)            |  [rbp + 24]
| 7번째 인자 (g)            |  [rbp + 16]
| 복귀 주소 (Return Addr)   |  [rbp + 8]    <-- call 명령이 push
+---------------------------+
| 이전 rbp (Saved RBP)      |  [rbp + 0]    <-- 현재 rbp가 가리킴
+---------------------------+
| 저장된 callee-saved 레지스터|  [rbp - 8]
| (예: rbx, r12)            |
+---------------------------+
| 지역 변수 / 지역 배열     |  [rbp - 16] ...
| (예: int a, char buf[16]) |
+---------------------------+
| 정렬 패딩 (16바이트 맞춤) |               <-- 현재 rsp가 가리킴
+---------------------------+
  낮은 주소 (스택 성장 방향 ↓)
```

- **프롤로그(Prologue)**: 이전 `rbp`를 저장하고 현재 `rsp`를 새 `rbp`로 삼은 뒤, 지역 변수 크기만큼 `rsp`를 내린다.
- **에필로그(Epilogue)**: `rsp`를 `rbp`로 되돌리고(`leave` 또는 `mov rsp, rbp; pop rbp`), `ret`으로 복귀 주소를 `rip`에 꺼내 온다.

```nasm
; 전형적인 x86-64 프롤로그
push  rbp
mov   rbp, rsp
sub   rsp, 32           ; 지역 변수 공간 32바이트 확보

; ... 함수 본문 ...

; 전형적인 x86-64 에필로그
leave                   ; mov rsp, rbp; pop rbp 와 동일
ret                     ; pop rip
```

> **참고:** 현대 컴파일러는 `-O2` 이상에서 성능을 높이고 `rbp`를 일반 목적 레지스터로 활용하기 위해 **프레임 포인터 생략(`-fomit-frame-pointer`)**을 기본값으로 사용한다. 이 경우 모든 지역 변수는 `rbp`가 아닌 `rsp` 기준 양수 오프셋으로 접근한다. 다만 프로파일러(`perf`)의 스택 트레이스 정확도를 위해 최근 배포판이나 Go/Node.js 런타임은 `-fno-omit-frame-pointer`를 다시 채택하는 추세다.

### ARM64 (AAPCS64) 스택 프레임

ARM64에서는 `x29`가 프레임 포인터(`FP`), `x30`이 링크 레지스터(`LR`) 역할을 한다. 복귀 주소를 스택에 자동 push하지 않으므로, 프롤로그에서 `stp` 명령어 하나로 `x29`와 `x30`을 한 쌍으로 저장하고 `sp`를 16바이트 단위로 이동한다.

```asm
// ARM64 프롤로그
stp   x29, x30, [sp, #-48]!   // sp -= 48 후 [sp]에 FP, [sp+8]에 LR 저장 (Pre-index)
mov   x29, sp                 // 새 프레임 포인터 설정

// ... 함수 본문 ([sp, #16] ~ [sp, #47]을 지역 변수/callee-saved 공간으로 사용) ...

// ARM64 에필로그
ldp   x29, x30, [sp], #48     // FP, LR 복원 후 sp += 48 (Post-index)
ret                           // x30(LR) 주소로 분기
```

```text
  높은 주소 (호출 전 sp)
+---------------------------+
| 지역 변수 / 패딩          |  [sp + 32] ~ [sp + 47]
| 저장된 x19, x20 등        |  [sp + 16] ~ [sp + 31]
| 저장된 LR (x30)           |  [sp + 8]
| 저장된 FP (x29)           |  [sp + 0]     <-- 현재 sp 및 x29(FP)
+---------------------------+
  낮은 주소
```

---

## 9.2 지역 변수, 구조체 정렬과 버퍼 오버플로의 원리

### 구조체 패딩(Padding)과 메모리 배치

CPU는 워드 경계에 정렬된 데이터를 가장 빠르게 읽으며, 일부 아키텍처는 비정렬 접근 시 예외를 발생시킨다. 따라서 컴파일러는 구조체 필드 사이에 패딩 바이트를 삽입한다.

```c
struct Packet {
    char  tag;    // 1 byte  (offset 0)
                  // 3 bytes padding (offset 1~3)
    int   id;     // 4 bytes (offset 4)
    char  flag;   // 1 byte  (offset 8)
                  // 7 bytes padding (offset 9~15)
    long  seq;    // 8 bytes (offset 16)
}; // 총 크기: 24 bytes (8의 배수)
```

필드를 크기 내림차순(`long` → `int` → `char` → `char`)으로 배치하면 전체 크기가 **16바이트**로 33% 줄어들어 캐시 효율까지 개선된다.

### 스택 버퍼 오버플로가 위험한 이유

스택에서 지역 배열은 **낮은 주소에서 높은 주소 방향**으로 쓰여진다. 만약 `char buf[16]`의 경계를 검사하지 않고 32바이트를 복사하면(예: 금지된 `gets()`나 길이 제한 없는 `strcpy()`), 높은 주소에 놓인 **이전 `rbp`와 복귀 주소(`Saved RIP`)**까지 덮어쓰게 된다.

```text
  buf[0]  ──▶  buf[15]  ──▶  Saved RBP  ──▶  Return Address (RIP)
  [낮은 주소]              [덮어쓰기 방향 ──▶]              [높은 주소]
```

현대 시스템은 이를 방어하기 위해 다음 세 가지 하드웨어/컴파일러 기법을 기본 활성화한다.

- **스택 카나리(Stack Canary / `-fstack-protector-strong`)**: 지역 버퍼와 복귀 주소 사이에 난수 값(x86-64 리눅스에서 `fs:0x28`)을 심어 두고, 함수 반환 직전 값이 바뀌었으면 `__stack_chk_fail`을 호출해 프로세스를 즉시 종료한다.
- **NX / DEP (No-Execute Bit)**: 스택 페이지의 실행 권한을 제거해 스택에 주입된 기계어가 실행되지 못하게 막는다.
- **ASLR (Address Space Layout Randomization)**: 실행할 때마다 스택, 힙, 공유 라이브러리 주소를 무작위로 배치한다.

---

## 9.3 실습: C 코드를 `-O0`과 `-O2`로 디스어셈블리하기

다음 `sample.c`를 작성해 컴파일 최적화 수준에 따라 어셈블리가 어떻게 달라지는지 `objdump`로 직접 비교해 보자.

```c
// sample.c
int dot_product(const int *a, const int *b, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += a[i] * b[i];
    }
    return sum;
}

int add_and_square(int x, int y) {
    int s = x + y;
    return s * s;
}

int call_helper(int p, int q) {
    return add_and_square(p, q) + 1;
}
```

### 컴파일 및 디스어셈블리 명령어

```bash
# 최적화 없음 (-O0) + 디버그 심볼(-g)
gcc -O0 -g -c sample.c -o sample_O0.o
objdump -d -M intel -S sample_O0.o

# 최적화 활성화 (-O2)
gcc -O2 -g -c sample.c -o sample_O2.o
objdump -d -M intel sample_O2.o

# ARM64 크로스 컴파일러가 설치되어 있다면:
aarch64-linux-gnu-gcc -O2 -c sample.c -o sample_arm64.o
aarch64-linux-gnu-objdump -d sample_arm64.o
```

### `-O0` 디스어셈블리 결과 (학습용·직관적)

```text
0000000000000000 <dot_product>:
   0: f3 0f 1e fa            endbr64
   4: 55                     push   rbp
   5: 48 89 e5               mov    rbp,rsp
   8: 48 89 7d e8            mov    QWORD PTR [rbp-0x18],rdi   ; a 저장
   c: 48 89 75 e0            mov    QWORD PTR [rbp-0x20],rsi   ; b 저장
  10: 89 55 dc               mov    DWORD PTR [rbp-0x24],edx   ; n 저장
  13: c7 45 f8 00 00 00 00   mov    DWORD PTR [rbp-0x8],0x0    ; sum = 0
  1a: c7 45 fc 00 00 00 00   mov    DWORD PTR [rbp-0x4],0x0    ; i = 0
  21: eb 36                  jmp    59 <dot_product+0x59>
  23: 8b 45 fc               mov    eax,DWORD PTR [rbp-0x4]    ; i 읽기
  26: 48 98                  cdqe                              ; int -> long 부호 확장
  28: 48 8d 14 85 00 00 00   lea    rdx,[rax*4+0x0]            ; i * 4
  30: 48 8b 45 e8            mov    rax,QWORD PTR [rbp-0x18]   ; a
  34: 48 01 d0               add    rax,rdx                    ; &a[i]
  37: 8b 10                  mov    edx,DWORD PTR [rax]        ; a[i]
  39: 8b 45 fc               mov    eax,DWORD PTR [rbp-0x4]    ; i
  3c: 48 98                  cdqe
  3e: 48 8d 0c 85 00 00 00   lea    rcx,[rax*4+0x0]            ; i * 4
  46: 48 8b 45 e0            mov    rax,QWORD PTR [rbp-0x20]   ; b
  4a: 48 01 c8               add    rax,rcx                    ; &b[i]
  4d: 8b 00                  mov    eax,DWORD PTR [rax]        ; b[i]
  4f: 0f af c2               imul   eax,edx                    ; a[i] * b[i]
  52: 01 45 f8               add    DWORD PTR [rbp-0x8],eax    ; sum += ...
  55: 83 45 fc 01            add    DWORD PTR [rbp-0x4],0x1    ; i++
  59: 8b 45 fc               mov    eax,DWORD PTR [rbp-0x4]
  5c: 3b 45 dc               cmp    eax,DWORD PTR [rbp-0x24]   ; i < n
  5f: 7c c2                  jl     23 <dot_product+0x23>
  61: 8b 45 f8               mov    eax,DWORD PTR [rbp-0x8]    ; return sum
  64: 5d                     pop    rbp
  65: c3                     ret
```

`-O0`에서는 모든 인자와 지역 변수를 스택(`[rbp-...]`)에 저장하고, 매 반복마다 메모리에서 읽고 쓴다. 디버거에서 변수 값을 언제든 수정·조회하기 좋지만 성능은 매우 낮다.

### `-O2` 디스어셈블리 결과 (실전·최적화)

```text
0000000000000000 <dot_product>:
   0: f3 0f 1e fa            endbr64
   4: 85 d2                  test   edx,edx                    ; n <= 0 검사
   6: 7e 22                  jle    2a <dot_product+0x2a>
   8: 83 ea 01               sub    edx,0x1
   b: 45 31 c0               xor    r8d,r8d                    ; sum = 0
   e: 31 c0                  xor    eax,eax                    ; i = 0
  10: 48 8d 4a 01            lea    rcx,[rdx+0x1]              ; loop limit = n
  14: 8b 14 86               mov    edx,DWORD PTR [rsi+rax*4]  ; b[i] (스케일 인덱스!)
  17: 0f af 14 87            imul   edx,DWORD PTR [rdi+rax*4]  ; b[i] * a[i] (메모리 피연산자)
  1b: 48 83 c0 01            add    rax,0x1                    ; i++
  1f: 41 01 d0               add    r8d,edx                    ; sum += prod
  22: 48 39 c8               cmp    rax,rcx                    ; i != n
  25: 75 ed                  jne    14 <dot_product+0x14>
  27: 44 89 c0               mov    eax,r8d                    ; return sum
  2a: c3                     ret

0000000000000040 <call_helper>:
  40: f3 0f 1e fa            endbr64
  44: 8d 04 37               lea    eax,[rdi+rsi*1]            ; s = p + q (인라인됨!)
  47: 0f af c0               imul   eax,eax                    ; s * s
  4a: 83 c0 01               add    eax,0x1                    ; + 1
  4d: c3                     ret
```

`-O0`과 `-O2` 사이에서 눈에 띄는 최적화 기법은 다음과 같다.

1. **프레임 포인터 및 스택 접근 제거**: `push rbp`가 사라지고 `sum`, `i`, `a`, `b`, `n`이 모두 레지스터에만 존재한다.
2. **복잡한 주소 지정 모드 활용**: `cdqe`, `lea`, `add` 4~5개 명령어가 `[rdi+rax*4]` 단일 피연산자로 축약되었다.
3. **루프 역전(Loop Inversion)**: 매 반복마다 2번 분기하던 루프가 1번의 `jne`로 줄었다.
4. **함수 인라이닝(Inlining)**: `call_helper`에서 `add_and_square`에 대한 `call` 명령어가 완전히 사라지고, 단 4개의 명령어로 펼쳐졌다.

---

## 9.4 꼬리 호출 최적화(Tail Call Optimization)

함수의 **가장 마지막 동작**이 다른 함수를 호출하고 그 반환값을 그대로 돌려주는 것이라면, 스택 프레임을 새로 쌓을 필요가 없다. 컴파일러는 `call` + `ret` 대신 자신의 프레임을 먼저 정리한 뒤 `jmp`(ARM64에서는 `b`)로 점프한다.

```c
int helper(int x);

int wrapper(int a, int b) {
    return helper(a + b);   // 반환값을 가공하지 않고 그대로 반환
}
```

```nasm
; gcc -O2 결과
wrapper:
    add  edi, esi
    jmp  helper             ; call이 아니라 jmp! helper의 ret이 곧바로 wrapper의 Caller로 복귀
```

꼬리 호출 최적화(TCO) 덕분에 깊은 재귀 함수도 꼬리 재귀(Tail Recursion) 형태로 작성하면 스택 오버플로 없이 반복문처럼 O(1) 스택 공간으로 실행된다.

---

## 9.5 `gdb`로 스택 프레임 실시간 검사하기

디스어셈블리와 함께 실제 실행 중인 스택을 들여다보면 이해가 훨씬 단단해진다.

```bash
gcc -O0 -g sample.c -x c - -o demo <<'EOF'
#include <stdio.h>
int dot_product(const int *a, const int *b, int n);
int main(void) {
    int a[3] = {1, 2, 3}, b[3] = {4, 5, 6};
    printf("%d\n", dot_product(a, b, 3));
    return 0;
}
EOF
gdb -q ./demo
```

주요 `gdb` 명령어와 출력 예시는 다음과 같다.

```text
(gdb) break dot_product
Breakpoint 1 at 0x1159: file sample.c, line 3.
(gdb) run
(gdb) info frame
Stack level 0, frame at 0x7fffffffdc00:
 rip = 0x555555555159 in dot_product (sample.c:3); saved rip = 0x5555555551d4
 called by frame at 0x7fffffffdc30
 source language c.
 Arglist at 0x7fffffffdbf0, args: a=0x7fffffffdc04, b=0x7fffffffdc10, n=3
 Locals at 0x7fffffffdbf0, Previous frame's sp is 0x7fffffffdc00
 Saved registers:
  rbp at 0x7fffffffdbf0, rip at 0x7fffffffdbf8
(gdb) bt                      # 콜 스택(Backtrace) 출력
(gdb) x/8gx $rbp-0x20         # rbp-0x20부터 8바이트(g) 단위 16진수(x)로 8개 덤프
(gdb) disassemble /m          # C 소스와 어셈블리 혼합 출력
```

---

## 요약

- 스택은 높은 주소에서 낮은 주소로 자라며, 각 함수 호출은 자신의 복귀 주소, 이전 프레임 포인터(`rbp`/`x29`), saved 레지스터, 지역 변수를 담은 스택 프레임을 생성한다.
- ARM64는 `stp x29, x30, [sp, #-N]!`과 `ldp x29, x30, [sp], #N`으로 프롤로그와 에필로그를 간결하게 처리한다.
- 구조체 필드를 크기 내림차순으로 정렬하면 패딩 바이트가 줄어들고, 스택 카나리·NX·ASLR은 스택 버퍼 오버플로 공격을 방어한다.
- `objdump -d -M intel`로 `-O0`과 `-O2`를 비교하면 프레임 포인터 생략, 레지스터 할당, 인라이닝, 꼬리 호출 최적화 등 컴파일러의 핵심 변환을 직접 눈으로 확인할 수 있다.

---

## 연습문제

1. 다음 구조체의 크기를 x86-64 리눅스 ABI 기준으로 계산하고, 필드 순서를 재배치해 크기를 최소화하시오.
   ```c
   struct Record {
       char  active;
       double score;
       short level;
       int   id;
   };
   ```
2. `objdump`로 `factorial(int n)`의 `-O0` 버전과 꼬리 재귀 `factorial_acc(int n, int acc)`의 `-O2` 버전을 비교하고, `call` 명령어가 어떻게 `jmp`(또는 루프)로 바뀌는지 확인하시오.
3. `-fno-stack-protector`와 `-fstack-protector-strong` 옵션으로 지역 배열 `char buf[32]`를 가진 함수를 각각 컴파일하고, 프롤로그와 에필로그에 추가되는 `fs:0x28` 관련 명령어의 역할을 설명하시오.
4. `gdb`에서 `info frame`의 `saved rip` 주소가 `disassemble main` 출력의 어떤 명령어 주소를 가리키는지(호출 명령어 `call`의 다음 명령어) 직접 확인하시오.

---

[◀ 이전: 8장. 조건 분기, 반복문과 함수 호출 규약](ch08-조건분기_반복문과함수호출규약.md) | [📖 목차](00-목차.md) | [다음: 10장. CPU 파이프라인과 해저드 ▶](ch10-CPU파이프라인과해저드.md)
