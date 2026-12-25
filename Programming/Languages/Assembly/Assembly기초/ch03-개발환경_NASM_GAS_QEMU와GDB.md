# 3장. 개발 환경: NASM, GAS, QEMU와 GDB

[◀ 이전: 2장. 수 체계, 2의 보수, 엔디안과 메모리](ch02-수체계_2의보수_엔디안과메모리.md) | [📖 목차](00-목차.md) | [다음: 4장. x86-64 레지스터와 데이터 이동 ▶](ch04-x86_64레지스터와데이터이동.md)

---

## 3.1 실습 환경 선택 가이드

이 책의 예제는 **리눅스 ELF64 ABI**를 기준으로 작성되었습니다.

- **Windows 사용자**: **WSL2 (Ubuntu 22.04/24.04)** 설치를 강력히 권장합니다.
- **Linux(x86-64) 사용자**: 네이티브로 x86-64 코드를 실행하고, ARM64는 크로스 툴체인 + **QEMU**로 실행합니다.
- **macOS(Apple Silicon) 사용자**: Docker(리눅스 컨테이너)나 UTM 가상 머신을 사용하면 책의 리눅스 시스템 콜 번호와 ELF 도구를 그대로 실습할 수 있습니다.

---

## 3.2 필수 도구 설치 (Ubuntu / WSL2)

터미널을 열고 x86-64 어셈블리 도구와 ARM64 크로스 실행 도구를 한 번에 설치합니다.

```bash
sudo apt update
sudo apt install -y \
    nasm \
    build-essential \
    gcc \
    clang \
    binutils \
    gdb \
    gcc-aarch64-linux-gnu \
    binutils-aarch64-linux-gnu \
    qemu-user \
    gdb-multiarch
```

### 각 도구의 역할
| 도구 | 역할 |
| :--- | :--- |
| `nasm` | Intel 문법 기반 x86-64 어셈블러 (2~12장 실습용) |
| `as` (binutils) | GNU Assembler(GAS), AT&T 및 Intel(`.intel_syntax noprefix`) 지원 |
| `ld` | GNU 링커 (목적 파일 `.o`를 실행 파일로 결합) |
| `gcc` / `clang` | C 컴파일러, 어셈블리 생성(`-S`), C와 어셈블리 링크 |
| `objdump` / `readelf` | 디스어셈블리 및 ELF 헤더·섹션 분석 |
| `gdb` / `gdb-multiarch` | 레지스터·메모리·스택을 한 단계씩 추적하는 디버거 |
| `aarch64-linux-gnu-as/ld/gcc` | ARM64(AArch64) 크로스 어셈블러·링커·컴파일러 |
| `qemu-aarch64` | x86-64 리눅스에서 ARM64 리눅스 바이너리를 바로 실행 |

설치 확인:
```bash
nasm -v
as --version | head -n 1
aarch64-linux-gnu-as --version | head -n 1
qemu-aarch64 --version | head -n 1
gdb --version | head -n 1
```

예상 출력:
```text
NASM version 2.16.01
GNU assembler (GNU Binutils for Ubuntu) 2.42
GNU assembler (GNU Binutils for Ubuntu) 2.42
qemu-aarch64 version 8.2.2
GNU gdb (Ubuntu 15.0.50...) 15.0.50
```

---

## 3.3 첫 번째 x86-64 프로그램: Hello, World! (NASM)

C 라이브러리(`libc`)를 전혀 쓰지 않고 리눅스 시스템 콜(`write`, `exit`)만 호출하는 최소한의 x86-64 프로그램입니다.

```nasm
; hello_x64.asm (NASM, x86-64 Linux)
global _start

section .rodata
    msg     db "Hello, x86-64 Assembly!", 10   ; 10은 줄바꿈('\n')
    msg_len equ $ - msg                        ; 현재 위치($) - msg 시작 주소 = 길이

section .text
_start:
    ; write(fd=1, buf=msg, count=msg_len)
    mov     rax, 1          ; syscall 번호 1 = sys_write
    mov     rdi, 1          ; fd = 1 (stdout)
    lea     rsi, [rel msg]  ; RIP 상대 주소로 msg 주소 로드 (PIE 호환)
    mov     rdx, msg_len    ; 출력 바이트 수
    syscall

    ; exit(status=0)
    mov     rax, 60         ; syscall 번호 60 = sys_exit
    xor     rdi, rdi        ; rdi = 0 (종료 코드 0)
    syscall
```

### 어셈블, 링크, 실행

```bash
nasm -f elf64 -g -F dwarf hello_x64.asm -o hello_x64.o
ld hello_x64.o -o hello_x64
./hello_x64
echo "exit code: $?"
```

출력:
```text
Hello, x86-64 Assembly!
exit code: 0
```

### 옵션 설명
- `-f elf64`: 64비트 리눅스 ELF 목적 파일 형식으로 출력
- `-g -F dwarf`: GDB 디버깅용 DWARF 심볼 정보 포함
- `lea rsi, [rel msg]`: `mov rsi, msg`와 달리 **위치 독립 코드(PIE)** 환경에서도 안전하게 동작하는 RIP 상대 주소 지정 방식입니다.

---

## 3.4 같은 코드를 GNU Assembler(GAS)로 작성하기

GAS에서는 기본적으로 AT&T 문법을 쓰지만, 파일 맨 위에 `.intel_syntax noprefix`를 선언하면 Intel 문법을 사용할 수 있습니다.

```asm
# hello_x64_gas.s (GAS AT&T 문법)
.global _start

.section .rodata
msg:
    .ascii "Hello from GAS (AT&T)!\n"
.set msg_len, . - msg

.text
_start:
    movq    $1, %rax            # sys_write
    movq    $1, %rdi            # stdout
    leaq    msg(%rip), %rsi     # RIP 상대 주소
    movq    $msg_len, %rdx      # 길이
    syscall

    movq    $60, %rax           # sys_exit
    xorq    %rdi, %rdi          # status = 0
    syscall
```

빌드 및 실행:
```bash
as -g hello_x64_gas.s -o hello_x64_gas.o
ld hello_x64_gas.o -o hello_x64_gas
./hello_x64_gas
```

출력:
```text
Hello from GAS (AT&T)!
```

---

## 3.5 첫 번째 ARM64 프로그램: Hello, World! (QEMU 실행)

이번에는 동일한 프로그램을 **ARM64(AArch64)**로 작성해 x86-64 머신에서 크로스 어셈블하고 `qemu-aarch64`로 실행해 봅니다.

```armasm
// hello_arm64.s (ARM64 Linux, GAS)
.global _start

.section .rodata
msg:
    .ascii "Hello, ARM64 (AArch64) Assembly!\n"
.set msg_len, . - msg

.text
_start:
    // write(fd=1, buf=msg, count=msg_len)
    mov     x8, #64         // ARM64 Linux syscall 64 = sys_write
    mov     x0, #1          // fd = 1 (stdout)
    adr     x1, msg         // PC 상대 주소로 msg 로드
    mov     x2, #msg_len    // 출력 바이트 수
    svc     #0              // Supervisor Call (시스템 콜 진입)

    // exit(status=0)
    mov     x8, #93         // ARM64 Linux syscall 93 = sys_exit
    mov     x0, #0          // status = 0
    svc     #0
```

크로스 어셈블, 링크, 실행:
```bash
aarch64-linux-gnu-as -g hello_arm64.s -o hello_arm64.o
aarch64-linux-gnu-ld hello_arm64.o -o hello_arm64
file hello_arm64
qemu-aarch64 ./hello_arm64
```

출력:
```text
hello_arm64: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, with debug_info, not stripped
Hello, ARM64 (AArch64) Assembly!
```

> [!IMPORTANT]
> **x86-64 vs ARM64 리눅스 시스템 콜 번호는 다릅니다!**
> - `write`: x86-64는 `RAX=1`, ARM64는 `X8=64`
> - `exit`: x86-64는 `RAX=60`, ARM64는 `X8=93`
> - 진입 명령어: x86-64는 `syscall`, ARM64는 `svc #0`

---

## 3.6 `objdump`와 `readelf`로 바이너리 들여다보기

직접 만든 실행 파일의 기계어와 섹션을 즉시 확인하는 습관을 들이세요.

```bash
# x86-64 디스어셈블 (Intel 문법)
objdump -d -M intel hello_x64

# ARM64 디스어셈블
aarch64-linux-gnu-objdump -d hello_arm64

# ELF 섹션 헤더 확인
readelf -S hello_x64
```

`objdump -d -M intel hello_x64` 출력 예시:
```text
0000000000401000 <_start>:
  401000: b8 01 00 00 00        mov    eax,0x1
  401005: bf 01 00 00 00        mov    edi,0x1
  40100a: 48 8d 35 ef 0f 00 00  lea    rsi,[rip+0xfef]   # 402000 <msg>
  401011: ba 18 00 00 00        mov    edx,0x18
  401016: 0f 05                 syscall
  401018: b8 3c 00 00 00        mov    eax,0x3c
  40101d: 48 31 ff              xor    rdi,rdi
  401020: 0f 05                 syscall
```

> [!TIP]
> 위 출력에서 흥미로운 점을 발견하셨나요? 우리는 `mov rax, 1`이라고 적었지만 NASM은 자동으로 더 짧은 **`mov eax, 1`**(5바이트)로 최적화했습니다. 32비트 레지스터에 쓰면 상위 32비트가 자동으로 0으로 채워지기 때문입니다.

---

## 3.7 GDB 디버깅 필수 명령어

어셈블리 프로그램은 `printf`를 쓰기 번거롭기 때문에 **GDB**가 곧 눈입니다.

```bash
gdb ./hello_x64
```

GDB 내부에서 자주 쓰는 명령어:
```text
(gdb) set disassembly-flavor intel   # Intel 문법으로 보기
(gdb) break _start                   # _start에 중단점 설정
(gdb) run                            # 실행
(gdb) stepi                          # 기계어 명령어 1개 실행 (함수 내부 진입, 줄임말: si)
(gdb) nexti                          # 기계어 명령어 1개 실행 (함수 건너뛰기, 줄임말: ni)
(gdb) info registers rax rdi rsi rdx # 특정 레지스터 확인
(gdb) x/24cb $rsi                    # rsi가 가리키는 주소의 24바이트를 문자로 출력
(gdb) x/4gx $rsp                     # rsp 기준 64비트 16진수 4개 출력
(gdb) layout regs                    # TUI 모드: 레지스터와 디스어셈블리 동시 보기
(gdb) quit
```

### ARM64 바이너리를 GDB로 원격 디버깅하기
터미널 1 (QEMU 디버그 서버 실행):
```bash
qemu-aarch64 -g 1234 ./hello_arm64
```

터미널 2 (`gdb-multiarch` 접속):
```bash
gdb-multiarch ./hello_arm64
(gdb) target remote :1234
(gdb) break _start
(gdb) continue
(gdb) info registers x0 x1 x2 x8
(gdb) si
```

> [!NOTE]
> `si`로 한 단계씩 실행해 보며 레지스터 값이 실시간으로 변하는 것을 확인하는 경험이 어셈블리 학습 속도를 몇 배로 높여 줍니다.

---

## 3.8 흔한 실수와 주의사항

1. **`_start` 없이 `ld` 실행**: `ld: warning: cannot find entry symbol _start`가 발생합니다. `gcc`로 링크할 때는 `main`을 사용하고, `ld`로 직접 링크할 때는 `global _start`를 선언해야 합니다.
2. **종료 시스템 콜 누락**: `main`과 달리 `_start`에서 `exit` 시스템 콜 없이 실행을 끝내면 CPU가 코드 섹션 뒤의 쓰레기 메모리로 계속 달려 **Segmentation Fault**가 발생합니다.
3. **32비트 vs 64비트 출력 형식 혼동**: `nasm -f elf64` 대신 `-f elf`를 쓰면 32비트 목적 파일이 생성되어 64비트 `ld`에서 링크 에러가 납니다.
4. **GDB의 기본 문법**: `~/.gdbinit` 파일에 `set disassembly-flavor intel` 한 줄을 넣어 두면 매번 입력하지 않아도 됩니다.

---

## 요약

- Ubuntu/WSL2에서 `nasm`, `binutils`, `gdb`, `aarch64-linux-gnu-*`, `qemu-aarch64`, `gdb-multiarch`를 설치하면 x86-64와 ARM64 모두 실습할 수 있습니다.
- x86-64 리눅스에서는 `syscall`(write=1, exit=60), ARM64 리눅스에서는 `svc #0`(write=64, exit=93)을 사용합니다.
- `objdump -d -M intel`과 `readelf -S`로 생성된 기계어와 섹션을 수시로 검증하세요.
- GDB의 `si`, `ni`, `info registers`, `x/fmt addr`, `layout regs`가 핵심 디버깅 도구입니다.

---

## 연습문제

1. `hello_x64.asm`을 수정하여 종료 코드를 `42`로 반환하도록 만들고, 실행 후 `echo $?`로 확인하세요.
2. `hello_x64_gas.s`를 `.intel_syntax noprefix`를 사용하는 GAS Intel 문법으로 다시 작성해 빌드·실행하세요.
3. `hello_arm64.s`를 `qemu-aarch64 -g 1234`와 `gdb-multiarch`로 연결해 `svc #0` 실행 직전의 `x0`, `x1`, `x2`, `x8` 값을 확인하세요.
4. `objdump -d -M intel hello_x64` 출력에서 `lea rsi, [rip+0xfef]`의 기계어 바이트 길이와 오프셋이 어떻게 `msg` 주소(`0x402000`)를 계산하는지 직접 더해 보세요(RIP는 **다음 명령어 주소**를 가리킨다는 점에 유의).

---

[◀ 이전: 2장. 수 체계, 2의 보수, 엔디안과 메모리](ch02-수체계_2의보수_엔디안과메모리.md) | [📖 목차](00-목차.md) | [다음: 4장. x86-64 레지스터와 데이터 이동 ▶](ch04-x86_64레지스터와데이터이동.md)
