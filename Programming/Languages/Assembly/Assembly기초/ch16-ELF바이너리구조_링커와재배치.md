# 16장. ELF 바이너리 구조, 링커와 재배치

[◀ 이전: 15장. ARM64 시스템 콜, C 연동과 NEON 기초](ch15-ARM64시스템콜_C연동과NEON기초.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, 리버스 엔지니어링 기초와 성능 튜닝 ▶](ch17-디버깅_리버스엔지니어링기초와성능튜닝.md)

---

어셈블러(NASM, GAS)로 생성한 `.o` 파일이 어떻게 리눅스 커널이 실행할 수 있는 최종 바이너리로 변신할까요? 이 장에서는 리눅스와 대부분의 유닉스 계열 OS가 표준으로 사용하는 **ELF(Executable and Linkable Format)** 파일 구조를 해부하고, 링커(Linker)가 심볼을 해결하고 재배치(Relocation)를 수행하는 과정을 단계별로 살펴봅니다. 또한 `readelf`, `nm`, `objdump`, `ldd` 같은 필수 바이너리 분석 도구의 실전 사용법과 PIE, ASLR, RELRO 같은 현대적 바이너리 보안 메커니즘의 원리를 정리합니다.

## 16.1 빌드 파이프라인: 전처리부터 링크까지

C 소스 파일이 실행 파일이 되기까지는 크게 네 단계를 거칩니다.

```text
  hello.c
     │  (1) 전처리기: cpp / gcc -E
     ▼
  hello.i   (매크로 확장, #include 병합)
     │  (2) 컴파일러: cc1 / gcc -S
     ▼
  hello.s   (어셈블리어 소스 코드)
     │  (3) 어셈블러: as / nasm
     ▼
  hello.o   (재배치 가능 ELF 오브젝트 파일, ET_REL)
     │  (4) 링커: ld / lld (crt*.o, libc와 결합)
     ▼
  hello     (실행 가능 ELF 바이너리, ET_EXEC 또는 ET_DYN)
```

직접 각 단계의 산출물을 생성해 확인해 볼 수 있습니다.

```bash
gcc -E hello.c -o hello.i          # 전처리
gcc -S -masm=intel hello.i -o hello.s  # 컴파일 (Intel 문법)
as hello.s -o hello.o              # 어셈블 (또는 nasm -f elf64 asm.s -o asm.o)
gcc hello.o -o hello               # 링크 (내부적으로 ld 호출 + CRT/libc 자동 연결)
```

`gcc`를 링커 드라이버로 사용하면 `crt1.o`, `crti.o`, `crtn.o` 같은 C 런타임 시작 파일과 `libc.so`를 자동으로 넘겨줍니다. 순수 어셈블리로 `_start`를 직접 작성한 경우에는 `ld`를 직접 호출하면 C 런타임 없이 매우 작은 실행 파일을 만들 수 있습니다.

```bash
nasm -f elf64 bare.asm -o bare.o
ld bare.o -o bare
```

## 16.2 ELF 파일 구조: 링크 뷰 vs 실행 뷰

ELF 파일은 목적에 따라 두 가지 관점(View)으로 해석됩니다.

- **링킹 뷰(Linking View)**: 링커가 `.o` 파일을 결합할 때 사용하는 구조로, **섹션 헤더 테이블(Section Header Table)**이 중심입니다.
- **실행 뷰(Execution View)**: OS 커널 로더(`execve`)가 프로그램을 메모리에 올릴 때 사용하는 구조로, **프로그램 헤더 테이블(Program Header Table, 세그먼트)**이 중심입니다.

```text
+----------------------------------+
| ELF Header (64 bytes, 64-bit)    |  <- 매직 넘버(\x7fELF), 아키텍처, 엔트리 포인트
+----------------------------------+
| Program Header Table             |  <- 실행 뷰: PT_LOAD, PT_DYNAMIC, PT_INTERP 등
+----------------------------------+
| .text (실행 코드)                |  \
| .rodata (읽기 전용 상수/문자열)  |   |
| .data (초기화된 전역/정적 변수)  |   | 섹션 데이터
| .bss (미초기화 전역 변수 - 메타) |   | (파일 내 .bss는 크기를 차지하지 않음)
| .symtab / .strtab / .rela.text   |  /
+----------------------------------+
| Section Header Table             |  <- 링킹 뷰: 각 섹션의 오프셋, 크기, 플래그
+----------------------------------+
```

### ELF 헤더 확인 (`readelf -h`)

`readelf -h` 명령으로 바이너리의 아키텍처, 타입, 엔트리 포인트 주소를 확인할 수 있습니다.

```bash
readelf -h hello
```

```text
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x1060
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13976 (bytes into file)
  Number of program headers:         13
  Number of section headers:         31
```

`Type`이 `DYN`으로 표시되는 이유는 현대 리눅스 배포판의 GCC가 기본적으로 PIE(Position-Independent Executable)를 생성하기 때문입니다. ARM64(AArch64) 바이너리라면 `Machine` 필드가 `AArch64`로 표시됩니다.

### 주요 섹션과 프로그램 헤더(세그먼트)

| 섹션 | 역할 | 메모리 권한 | 비고 |
| --- | --- | --- | --- |
| `.text` | 실행 가능한 기계어 코드 | `R-X` | 공유 가능 |
| `.rodata` | 문자열 리터럴, `const` 상수, 점프 테이블 | `R--` | 쓰기 시 SIGSEGV |
| `.data` | 초기화된 전역/정적 변수 | `RW-` | 파일에 값 저장 |
| `.bss` | 0으로 초기화되는 전역/정적 변수 | `RW-` | `NOBITS` 타입(파일 크기 0) |
| `.plt` / `.got` | 동적 심볼 호출 스텁 및 주소 테이블 | `R-X` / `RW-` | 지연 바인딩에 사용 |
| `.symtab` / `.dynsym` | 전체 심볼 테이블 / 동적 심볼 테이블 | 비적재 | `strip` 시 `.symtab` 제거 |
| `.rela.text` | `.text` 섹션용 재배치 엔트리 | 비적재 | `.o` 파일에 주로 존재 |

OS 로더는 수많은 섹션을 일일이 매핑하지 않고, 권한이 같은 섹션들을 묶은 **`PT_LOAD` 세그먼트** 단위로 `mmap()`을 수행합니다. 예를 들어 `.text`와 `.init`, `.plt`는 `R-E` 권한의 세그먼트로, `.data`와 `.bss`는 `RW-` 권한의 세그먼트로 묶여 적재됩니다. `readelf -l hello` 명령으로 세그먼트와 섹션의 매핑(`Section to Segment mapping`)을 한눈에 볼 수 있습니다.

## 16.3 심볼 테이블과 재배치(Relocation)

여러 오브젝트 파일을 하나로 묶기 위해 링커는 두 가지 핵심 작업을 수행합니다.

1. **심볼 해석(Symbol Resolution)**: 각 `.o` 파일이 참조하는 외부 심볼(예: `printf`, `helper_fn`)의 실제 정의 위치를 다른 `.o` 파일이나 라이브러리에서 찾습니다.
2. **재배치(Relocation)**: 각 섹션에 최종 가상 주소를 할당한 뒤, 어셈블러가 임시로 `0`으로 비워 둔 주소 필드를 실제 주소나 상대 오프셋으로 패치합니다.

### 실습: 재배치 전후 비교하기

다음 x86-64 NASM 코드를 작성합니다.

```nasm
; reloc_demo.asm
default rel

extern puts
global main

section .rodata
msg: db "Hello from ELF!", 0

section .text
main:
    sub rsp, 8              ; 16바이트 스택 정렬 (call 시 rsp % 16 == 0)
    lea rdi, [rel msg]      ; RIP 상대 주소 지정
    call puts wrt ..plt     ; PLT를 통한 외부 함수 호출
    xor eax, eax
    add rsp, 8
    ret
```

어셈블 후 오브젝트 파일(`reloc_demo.o`)의 재배치 테이블과 디스어셈블리를 살펴봅니다.

```bash
nasm -f elf64 reloc_demo.asm -o reloc_demo.o
readelf -r reloc_demo.o
objdump -d -M intel -r reloc_demo.o
```

```text
Relocation section '.rela.text' at offset 0x208 contains 2 entries:
  Offset          Info           Type           Sym. Value    Sym. Name + Addend
000000000007  000200000002 R_X86_64_PC32     0000000000000000 .rodata - 4
00000000000c  000500000004 R_X86_64_PLT32    0000000000000000 puts - 4

0000000000000000 <main>:
   0: 48 83 ec 08             sub    rsp,0x8
   4: 48 8d 3d 00 00 00 00    lea    rdi,[rip+0x0]        # b <main+0xb>
                        7: R_X86_64_PC32 .rodata-0x4
   b: e8 00 00 00 00          call   10 <main+0x10>
                        c: R_X86_64_PLT32 puts-0x4
  10: 31 c0                   xor    eax,eax
  12: 48 83 c4 08             add    rsp,0x8
  14: c3                      ret
```

여기서 `-4` 애던드(Addend)가 붙는 이유는 x86-64의 RIP 상대 오프셋과 `call rel32`가 **현재 명령어가 아닌 다음 명령어의 시작 주소(PC)**를 기준으로 계산되기 때문입니다. 링커는 `S + A - P` 공식을 적용합니다.

- `S`: 대상 심볼의 최종 가상 주소
- `A`: Addend (`-4`)
- `P`: 패치할 위치의 가상 주소(오프셋 7 또는 12)

### ARM64(AArch64)에서의 재배치

ARM64는 모든 명령어가 32비트 고정 길이라 64비트 주소를 명령어 하나에 담을 수 없습니다. 따라서 `adrp`(4KB 페이지 상위 주소)와 `add` / `ldr`(하위 12비트 오프셋) 쌍으로 주소를 계산하며, 링커가 각각 다른 재배치 타입으로 패치합니다.

```nasm
// reloc_demo_arm64.s (GAS)
.section .rodata
msg:
    .asciz "Hello from ARM64 ELF!"

.section .text
.global main
main:
    stp x29, x30, [sp, #-16]!
    mov x29, sp
    adrp x0, msg            // R_AARCH64_ADR_PREL_PG_HI21
    add  x0, x0, :lo12:msg  // R_AARCH64_ADD_ABS_LO12_NC
    bl   puts               // R_AARCH64_CALL26
    mov  w0, #0
    ldp  x29, x30, [sp], #16
    ret
```

## 16.4 정적 링킹 vs 동적 링킹 (PLT/GOT)

| 구분 | 정적 링킹 (`-static`) | 동적 링킹 (기본값) |
| --- | --- | --- |
| 라이브러리 포함 방식 | 필요한 `.o` 코드를 실행 파일에 복사 | 실행 시 동적 로더(`ld-linux.so`)가 `.so` 매핑 |
| 바이너리 크기 | 큼 (수백 KB ~ 수 MB) | 작음 (수 KB ~ 수십 KB) |
| 메모리 효율 | 프로세스마다 중복 적재 | 여러 프로세스가 `.so` 코드 페이지 공유 |
| 보안 패치/업데이트 | 전체 재컴파일 필요 | `.so` 파일만 교체하면 반영 |
| 배포 편의성 | 외부 의존성 없음 | 대상 시스템의 라이브러리 버전 의존 |

### 동적 링킹과 지연 바인딩(Lazy Binding)

동적 라이브러리의 함수(`puts`, `printf`)는 프로그램이 시작될 때 모든 주소를 찾지 않고, 처음 호출되는 시점에 주소를 해석할 수 있습니다. 이를 위해 **PLT(Procedure Linkage Table)**와 **GOT(Global Offset Table)**가 협력합니다.

```text
호출 코드: call puts@plt
   │
   ▼
[puts@plt]
   jmp [puts@got]  ──(최초 호출)──▶ _dl_runtime_resolve 실행
                                     1. 동적 심볼 테이블에서 puts 주소 탐색
                                     2. puts@got 슬롯을 실제 puts 주소로 덮어씀
                                     3. 실제 puts로 점프
   jmp [puts@got]  ──(두 번째부터)─▶ 곧바로 libc의 실제 puts로 점프
```

`GOT`는 런타임에 링커가 주소를 써야 하므로 기본적으로 쓰기 가능(`RW-`) 영역에 놓입니다. 바로 이 특성 때문에 공격자가 GOT 엔트리를 덮어쓰는 공격(GOT Overwrite)이 등장했고, 이를 막기 위해 뒤에 설명할 **RELRO**가 도입되었습니다.

## 16.5 필수 ELF 분석 도구 워크스루

실무에서 바이너리를 점검할 때 가장 자주 쓰는 4가지 도구입니다.

```bash
# 1. 심볼 목록 확인 (T: text 정의, U: 미정의 외부 심볼, D: data, B: bss)
nm -n reloc_demo.o
# 0000000000000000 T main
#                  U puts

# 2. 의존 공유 라이브러리 확인
ldd ./reloc_demo
# linux-vdso.so.1 (0x00007fff...)
# libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f...)
# /lib64/ld-linux-x86-64.so.2 (0x00007f...)

# 3. 섹션 헤더 및 세그먼트 확인
readelf -S ./reloc_demo   # 섹션 크기와 오프셋
readelf -d ./reloc_demo   # 동적 섹션(NEEDED, RPATH, RUNPATH 등)

# 4. 특정 섹션 디스어셈블리 및 문자열/데이터 덤프
objdump -d -M intel -j .text ./reloc_demo
objdump -s -j .rodata ./reloc_demo
```

> [!TIP]
> `ldd`는 내부적으로 동적 로더를 실행해 의존성을 검사하므로, 신뢰할 수 없는 외부 바이너리에 `ldd`를 실행하는 것은 위험합니다. 이때는 정적 분석만 수행하는 `readelf -d binary | grep NEEDED`를 사용하세요.

## 16.6 현대적 바이너리 보안: PIE, ASLR, RELRO

현대 리눅스 툴체인은 익스플로잇 난이도를 높이기 위해 다음과 같은 방어 기법을 기본 활성화합니다.

- **ASLR(Address Space Layout Randomization)**: OS 커널이 실행할 때마다 스택, 힙, 공유 라이브러리의 베이스 주소를 무작위화합니다.
- **PIE(Position-Independent Executable)**: 코드 영역(`.text`)까지 상대 주소 기반으로 생성해, ASLR이 실행 파일 자체의 베이스 주소도 무작위화할 수 있게 합니다. x86-64 NASM에서 `default rel`과 `[rel sym]`을 습관화해야 PIE 링크 오류가 나지 않습니다.
- **NX(No-eXecute) / `PT_GNU_STACK`**: 스택과 힙에 실행 권한을 주지 않아 셸코드 직접 실행을 차단합니다.
- **RELRO(Relocation Read-Only)**:
  - *Partial RELRO* (`-Wl,-z,relro`): `.init_array`, `.fini_array`, `.got` 일부를 초기화 후 읽기 전용으로 전환합니다.
  - *Full RELRO* (`-Wl,-z,relro,-z,now`): 지연 바인딩을 끄고 프로그램 시작 시 모든 심볼 주소를 해석한 뒤 `.got.plt` 전체를 읽기 전용(`R--`)으로 잠급니다.

```bash
# 보안 기법 적용 여부 빠른 확인 (readelf만으로 확인 가능)
readelf -h ./reloc_demo | grep Type          # DYN이면 PIE
readelf -l ./reloc_demo | grep -E "GNU_STACK|GNU_RELRO"
readelf -d ./reloc_demo | grep BIND_NOW      # 존재하면 Full RELRO
```

## 16.7 흔한 실수와 주의점

1. **NASM에서 절대 주소 참조로 인한 PIE 링크 실패**: `-pie`(기본값)로 링크할 때 `mov rdi, msg`처럼 절대 주소를 쓰면 `R_X86_64_32S ... can not be used when making a PIE object` 오류가 발생합니다. `default rel`과 `lea rdi, [rel msg]`를 사용하세요.
2. **외부 함수 호출 시 `wrt ..plt` 누락**: 일부 링커 환경에서는 PIE 모드에서 `call puts`만 쓰면 재배치 에러가 납니다. `call puts wrt ..plt`로 명시하면 이식성이 높아집니다.
3. **ARM64에서 `adr` 범위 초과**: `adr` 명령어는 현재 PC 기준 ±1MB 범위만 참조할 수 있습니다. 섹션이 멀어지면 반드시 `adrp` + `:lo12:` 조합을 사용하세요.

## 요약

- 빌드 과정은 전처리 → 컴파일 → 어셈블(`.o`, `ET_REL`) → 링크(실행 파일, `ET_EXEC`/`ET_DYN`)의 4단계로 진행됩니다.
- ELF는 링커를 위한 **섹션 헤더 테이블**과 OS 로더를 위한 **프로그램 헤더 테이블(`PT_LOAD`)**의 두 관점을 동시에 제공합니다.
- 링커는 심볼을 해석한 뒤 `R_X86_64_PC32`, `R_X86_64_PLT32`, `R_AARCH64_ADR_PREL_PG_HI21` 같은 재배치 엔트리에 따라 주소 오프셋을 패치합니다.
- 동적 링킹은 PLT/GOT로 지연 바인딩을 구현하며, `readelf`/`nm`/`objdump`/`ldd`로 바이너리 내부를 투명하게 검증할 수 있습니다.
- PIE, ASLR, NX, Full RELRO는 현대 리눅스 바이너리의 기본 보안 계층입니다.

## 연습문제

1. 간단한 C 파일(`hello.c`)을 작성해 `gcc -c`, `gcc -o`, `gcc -static -o` 세 가지로 빌드한 뒤, `ls -lh`와 `readelf -S`로 `.text` 및 전체 파일 크기가 얼마나 차이 나는지 비교하세요.
2. `reloc_demo.asm`에서 `lea rdi, [rel msg]`를 `mov rdi, msg`로 바꾼 뒤 기본 `gcc` 링크와 `gcc -no-pie` 링크를 각각 시도하고, 에러 메시지와 `readelf -r` 재배치 타입의 차이를 정리하세요.
3. `objdump -d -M intel -j .plt`와 `readelf -r`을 이용해 `puts@plt`가 참조하는 GOT 슬롯 주소를 찾고, `GNU_RELRO` 세그먼트 범위에 포함되는지 확인하세요.
4. ARM64 환경(또는 크로스 컴파일러 `aarch64-linux-gnu-gcc`)에서 `reloc_demo_arm64.s`를 어셈블하고, `readelf -r` 출력에서 `adrp`, `add`, `bl`에 할당된 세 가지 재배치 타입을 확인하세요.

---

[◀ 이전: 15장. ARM64 시스템 콜, C 연동과 NEON 기초](ch15-ARM64시스템콜_C연동과NEON기초.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, 리버스 엔지니어링 기초와 성능 튜닝 ▶](ch17-디버깅_리버스엔지니어링기초와성능튜닝.md)
