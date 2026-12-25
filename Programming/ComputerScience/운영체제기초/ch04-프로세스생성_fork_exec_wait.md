# 4장. 프로세스 생성: fork, exec, wait

[◀ 이전: 3장. 프로세스와 PCB, 문맥 교환](ch03-프로세스와PCB_문맥교환.md) | [📖 목차](00-목차.md) | [다음: 5장. CPU 스케줄링 알고리즘 ▶](ch05-CPU스케줄링알고리즘.md)

---

운영체제가 새로운 프로그램을 실행하는 방식은 플랫폼마다 다릅니다. Windows는 `CreateProcess()`라는 단일 API로 새 프로세스 생성과 프로그램 로드를 한 번에 처리하지만, UNIX/Linux는 이 작업을 **`fork()`(복제)**와 **`exec()`(프로그램 교체)**라는 두 개의 직교적인(orthogonal) 시스템 콜로 분리했습니다. 여기에 자식 프로세스의 종료를 회수하는 **`wait()`/`waitpid()`**가 결합되어, 셸이 파이프라인과 리다이렉션을 자유자재로 조립할 수 있는 강력한 기반이 만들어집니다.

이번 장에서는 `fork()`의 복제 메커니즘과 Copy-on-Write(CoW), `exec` 계열 함수의 동작, `waitpid()`와 좀비·고아 프로세스 처리, 그리고 실제 셸이 명령어를 실행하는 전체 흐름까지 C 예제와 함께 깊이 살펴봅니다.

---

## 4.1 왜 UNIX는 `fork()`와 `exec()`를 분리했을까?

단일 호출로 프로세스를 생성하면 간단해 보이지만, 부모 프로세스가 자식에게 전달할 환경(열린 파일 디스크립터, 작업 디렉터리, 시그널 마스크, 환경 변수, 권한 등)을 수정하려면 수많은 인자와 플래그가 필요해집니다. UNIX는 이를 두 단계로 나누어 해결했습니다.

1. `fork()`로 현재 프로세스를 거의 그대로 복제하여 자식 프로세스를 만든다.
2. 자식이 새 프로그램을 실행(`exec`)하기 전까지의 짧은 틈(window)을 이용해, 자식 내부에서 표준 입출력 리다이렉션(`dup2`), 작업 디렉터리 변경(`chdir`), 환경 변수 수정 등을 수행한다.
3. 마지막으로 `exec()`를 호출해 자식의 주소 공간만 새 프로그램으로 교체한다.

```mermaid
flowchart LR
    P["부모 프로세스 (Shell)"] -- "fork()" --> C["자식 프로세스 (Shell 복제본)"]
    C -- "1. dup2 / chdir / setenv" --> C2["실행 환경 조정"]
    C2 -- "2. execvp('ls', ...)" --> E["자식 프로세스 (ls 프로그램)"]
    E -- "3. exit(0)" --> Z["종료 상태 보관 (Zombie)"]
    Z -- "4. waitpid()" --> P
```

> [!NOTE]
> 이 구조 덕분에 `exec` 전후로 열려 있는 파일 디스크립터(FD_CLOEXEC가 설정되지 않은 경우)가 자연스럽게 유지됩니다. 파이프(`|`)나 리다이렉션(`>`, `<`)을 셸이 간결하게 구현할 수 있는 핵심 이유입니다.

---

## 4.2 `fork()`의 동작 원리와 Copy-on-Write

### 한 번 호출하고 두 번 반환하는 함수

`fork()`는 호출 시점에 프로세스를 복제하므로, 성공하면 **부모와 자식 양쪽에서 모두 반환**됩니다. 반환값으로 자신이 누구인지 구분합니다.

| 반환값 | 실행 주체 | 의미 |
|---|---|---|
| `> 0` (자식의 PID) | 부모 프로세스 | 자식 생성 성공 |
| `0` | 자식 프로세스 | 자신이 새로 복제된 자식임 |
| `-1` | 부모 프로세스 | 생성 실패 (`errno`에 `EAGAIN`, `ENOMEM` 등 설정) |

```c
// fork_basic.c
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>

int main(void) {
    int local_var = 100;
    printf("[시작] PID=%d, local_var=%d\n", getpid(), local_var);

    pid_t pid = fork();
    if (pid < 0) {
        perror("fork failed");
        return EXIT_FAILURE;
    }

    if (pid == 0) {
        // 자식 프로세스 영역
        local_var += 50;
        printf("[자식] PID=%d, PPID=%d, local_var=%d\n",
               getpid(), getppid(), local_var);
        _exit(0);
    } else {
        // 부모 프로세스 영역
        sleep(1); // 출력 순서를 보기 위한 임시 대기
        printf("[부모] PID=%d, child_PID=%d, local_var=%d\n",
               getpid(), pid, local_var);
    }
    return EXIT_SUCCESS;
}
```

컴파일 및 실행 결과는 다음과 같습니다.

```bash
gcc -Wall -Wextra -std=c11 fork_basic.c -o fork_basic
./fork_basic
```

```text
[시작] PID=18420, local_var=100
[자식] PID=18421, PPID=18420, local_var=150
[부모] PID=18420, child_PID=18421, local_var=100
```

자식이 `local_var`를 `150`으로 변경해도 부모의 `local_var`는 여전히 `100`입니다. 두 프로세스는 서로 독립된 가상 주소 공간을 갖기 때문입니다.

### 복제되는 것과 복제되지 않는 것

| 구분 | 항목 |
|---|---|
| 자식에게 복제(상속)되는 것 | 가상 메모리 내용(CoW), 열린 파일 디스크립터 테이블(파일 오프셋 공유), 작업 디렉터리, 환경 변수, 시그널 핸들러, UID/GID, `umask` |
| 자식에게 고유하게 새로 부여되는 것 | PID, PPID, 메모리 락(`mlock`), 대기 중인 시그널(pending signals), 파일 락(`fcntl`), CPU 사용 시간 통계, 스레드(호출한 스레드 1개만 복제) |

### Copy-on-Write(CoW)로 성능 최적화하기

초기 UNIX는 `fork()` 시 부모의 모든 물리 메모리 페이지를 그대로 복사했습니다. 하지만 대다수의 `fork()` 직후에는 곧바로 `exec()`가 호출되므로, 수백 MB짜리 메모리를 복사했다가 바로 버리는 것은 엄청난 낭비입니다.

현대 Linux 커널은 `fork()` 내부에서 `clone()` 시스템 콜 경로를 타며 **Copy-on-Write(쓰기 시 복사)**를 사용합니다.

1. `fork()` 시점에는 부모의 페이지 테이블만 복사하고, 물리 메모리 페이지는 부모와 자식이 **읽기 전용(Read-Only)**으로 공유합니다.
2. 어느 한쪽이 공유 페이지에 쓰기(Write)를 시도하면 CPU가 **페이지 폴트(Page Fault)**를 발생시킵니다.
3. 커널은 해당 페이지가 CoW 공유 상태임을 확인하고, 그때서야 새 물리 프레임 1개를 할당해 내용을 복사한 뒤 쓰기 권한을 부여합니다.

> [!TIP]
> Linux에서는 `vfork()`나 `posix_spawn()`도 제공됩니다. 특히 멀티스레드 프로세스이거나 메모리가 매우 큰 프로세스에서 외부 명령어를 실행할 때는, 락(mutex) 데드락 위험과 페이지 테이블 복제 비용을 줄이기 위해 `posix_spawn()`을 사용하는 것이 권장됩니다.

### 주의: `stdio` 버퍼가 두 번 출력되는 함정

표준 출력(`stdout`)은 터미널에 연결될 때는 줄 버퍼링(line-buffered)이지만, 파일이나 파이프에 리다이렉션되면 완전 버퍼링(fully buffered)으로 동작합니다.

```c
printf("Hello"); // 개행('\n')이 없어 버퍼에 남아 있음
fork();          // 버퍼 내용까지 자식에게 복제됨!
```

이 코드를 파일로 리다이렉션(`./a.out > out.txt`)하면 부모와 자식이 각자 버퍼를 비우면서 `Hello`가 **두 번** 출력됩니다. 이를 방지하려면:

- `fork()` 호출 직전에 `fflush(stdout);`을 호출합니다.
- 자식 프로세스에서 `exec()` 실패 등으로 바로 종료할 때는 `exit()` 대신 **`_exit()`**를 호출해 부모로부터 복제된 `stdio` 버퍼가 중복 플러시되거나 `atexit()` 핸들러가 두 번 실행되지 않도록 합니다.

---

## 4.3 `exec` 계열 함수와 프로그램 교체

`exec` 계열 함수는 새로운 프로세스를 **만들지 않습니다.** 현재 프로세스의 코드, 데이터, 힙, 스택을 지정한 실행 파일(ELF 등)의 내용으로 완전히 덮어씁니다. 따라서 **성공하면 반환하지 않습니다.** 반환했다는 것은 실패했다는 뜻이며, `-1`과 함께 `errno`가 설정됩니다.

### `exec` 계열 함수 이름 규칙

POSIX 표준은 `exec` 뒤에 붙는 접미사로 동작을 구분합니다.

| 접미사 | 의미 | 예시 |
|---|---|---|
| `l` (list) | 인자를 가변 인자 리스트로 나열 (`NULL`로 종료) | `execl`, `execlp`, `execle` |
| `v` (vector) | 인자를 문자열 포인터 배열(`argv`)로 전달 (`NULL`로 종료) | `execv`, `execvp`, `execve` |
| `p` (path) | `PATH` 환경 변수에서 실행 파일을 검색 | `execlp`, `execvp` |
| `e` (envp) | 새 환경 변수 배열(`envp`)을 직접 전달 | `execle`, `execve` |

> [!IMPORTANT]
> 리눅스 커널이 실제로 제공하는 시스템 콜은 **`execve(const char *pathname, char *const argv[], char *const envp[])`** 하나뿐입니다. 나머지 `execl`, `execvp` 등은 모두 `glibc`가 구현한 래퍼 함수이며, 최종적으로 `execve()`를 호출합니다.

### `fork()` + `execvp()` 실행 예제

```c
// fork_exec.c
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return EXIT_FAILURE;
    }

    if (pid == 0) {
        char *args[] = {"ls", "-la", "/tmp", NULL};
        // PATH에서 "ls"를 찾아 실행
        execvp(args[0], args);

        // 여기까지 도달했다면 execvp가 실패한 것
        perror("execvp failed");
        _exit(127); // 셸 관례상 명령어 실행 불가/미발견 시 127
    }

    int status = 0;
    if (waitpid(pid, &status, 0) < 0) {
        perror("waitpid");
        return EXIT_FAILURE;
    }

    if (WIFEXITED(status)) {
        printf("자식(%d) 정상 종료, 종료 코드=%d\n", pid, WEXITSTATUS(status));
    } else if (WIFSIGNALED(status)) {
        printf("자식(%d) 시그널로 종료, 시그널=%d\n", pid, WTERMSIG(status));
    }
    return EXIT_SUCCESS;
}
```

### `exec` 후에도 유지되는 것들

새 프로그램으로 교체되어도 **PID, PPID, 현재 작업 디렉터리, 그리고 `FD_CLOEXEC` 플래그가 꺼져 있는 열린 파일 디스크립터**는 유지됩니다. 보안상 자식 프로그램에 노출되면 안 되는 파일이나 소켓을 열 때는 항상 `open(..., O_CLOEXEC)` 또는 `fcntl(fd, F_SETFD, FD_CLOEXEC)`를 설정해야 합니다.

---

## 4.4 `wait()`, `waitpid()`와 종료 상태 해석

자식 프로세스가 종료하면 커널은 즉시 PCB(`task_struct`)를 삭제하지 않고 **종료 코드(exit status)와 자원 사용량 정보**를 남겨 둡니다. 부모가 `wait()` 또는 `waitpid()`를 호출해 이 정보를 읽어 가야 비로소 커널이 PCB와 PID를 완전히 회수합니다.

### `waitpid()`의 주요 옵션

```c
pid_t waitpid(pid_t pid, int *wstatus, int options);
```

- `pid > 0`: 지정한 PID의 자식만 대기
- `pid == -1`: 임의의 자식 프로세스 대기 (`wait(&status)`와 동일)
- `pid == 0`: 호출자와 같은 프로세스 그룹의 자식 대기
- `options`:
  - `0`: 블로킹 대기
  - `WNOHANG`: 종료된 자식이 없어도 블로킹하지 않고 즉시 `0`을 반환 (폴링/이벤트 루프용)
  - `WUNTRACED`: 시그널로 일시 중지(stopped)된 자식 상태도 보고

### 종료 상태 매크로

`wstatus` 정수는 비트 필드로 인코딩되어 있으므로 반드시 표준 매크로로 해석해야 합니다.

| 매크로 | 의미 |
|---|---|
| `WIFEXITED(status)` | 정상적으로 종료(`exit`, `_exit`, `main` 반환)했으면 참 |
| `WEXITSTATUS(status)` | 정상 종료 시 하위 8비트 종료 코드 반환 (`0`~`255`) |
| `WIFSIGNALED(status)` | 처리되지 않은 시그널로 강제 종료되었으면 참 |
| `WTERMSIG(status)` | 종료를 유발한 시그널 번호 반환 |
| `WIFSTOPPED(status)` | `SIGSTOP` 등으로 일시 중지 상태면 참 |

---

## 4.5 좀비 프로세스와 고아 프로세스

### 좀비 프로세스 (Zombie, `<defunct>`)

자식 프로세스가 이미 종료했지만 **부모가 아직 `wait()`/`waitpid()`로 회수하지 않은 상태**입니다. 메모리와 열린 파일은 모두 해제되었지만, 커널 프로세스 테이블에 엔트리(PID, 종료 코드)가 남아 있습니다.

- `ps` 출력에서 상태(`STAT`)가 `Z` 또는 `<defunct>`로 표시됩니다.
- 이미 죽은 프로세스이므로 `kill -9 <zombie_pid>`를 보내도 사라지지 않습니다.
- 해결책은 부모가 `waitpid()`를 호출하거나(보통 `SIGCHLD` 핸들러와 `WNOHANG` 루프 조합), 부모 프로세스를 종료시켜 `init`(PID 1)이 입양해 회수하도록 만드는 것입니다.

### 고아 프로세스 (Orphan)

**부모 프로세스가 자식보다 먼저 종료**되어 부모를 잃은 실행 중인 자식 프로세스입니다.

- Linux 커널은 고아 프로세스를 즉시 `init`/`systemd`(PID 1) 또는 가장 가까운 subreaper 프로세스에 재입양(reparenting)합니다.
- 고아 프로세스는 계속 정상 실행되며, 나중에 종료될 때 PID 1이 자동으로 `wait()`를 호출해 회수하므로 좀비로 남지 않습니다.

### `SIGCHLD`와 `WNOHANG`을 이용한 좀비 방지 패턴

```c
// reap_children.c
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

static volatile sig_atomic_t reaped_count = 0;

static void sigchld_handler(int sig) {
    (void)sig;
    int saved_errno = errno; // 핸들러 내에서 errno 보존 필수
    while (waitpid(-1, NULL, WNOHANG) > 0) {
        reaped_count++;
    }
    errno = saved_errno;
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = sigchld_handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART | SA_NOCLDSTOP;
    sigaction(SIGCHLD, &sa, NULL);

    for (int i = 0; i < 3; i++) {
        pid_t pid = fork();
        if (pid == 0) {
            usleep(100000 * (i + 1));
            _exit(i);
        }
    }

    while (reaped_count < 3) {
        pause();
    }
    printf("모든 자식 회수 완료: %d개\n", (int)reaped_count);
    return EXIT_SUCCESS;
}
```

> [!WARNING]
> `SIGCHLD`는 여러 자식이 동시에 종료해도 **한 번만 병합(coalescing)되어 전달**될 수 있습니다. 핸들러 안에서 `waitpid()`를 딱 한 번만 호출하면 일부 자식이 좀비로 남습니다. 반드시 `while (waitpid(-1, NULL, WNOHANG) > 0)` 루프로 종료된 자식을 모두 회수해야 합니다.

---

## 4.6 실전 패턴: 출력 리다이렉션 구현

`fork()`와 `exec()` 사이의 짧은 틈을 이용해 `ls -l > out.txt`와 같은 리다이렉션을 구현해 봅시다.

```c
// redirect_example.c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return EXIT_FAILURE;
    }

    if (pid == 0) {
        int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
        if (fd < 0) {
            perror("open");
            _exit(1);
        }
        // 표준 출력(1)이 out.txt를 가리키도록 복제
        if (dup2(fd, STDOUT_FILENO) < 0) {
            perror("dup2");
            _exit(1);
        }
        close(fd); // 원본 fd는 닫아도 STDOUT_FILENO는 유지됨

        char *args[] = {"ls", "-l", NULL};
        execvp(args[0], args);
        perror("execvp");
        _exit(127);
    }

    waitpid(pid, NULL, 0);
    printf("ls -l 결과가 out.txt에 저장되었습니다.\n");
    return EXIT_SUCCESS;
}
```

실행하면 터미널에는 안내 메시지만 보이고, `ls -l` 출력은 `out.txt`에 저장됩니다. 이것이 바로 Bash와 Zsh 같은 셸이 `>` 연산자를 처리하는 정확한 원리입니다.

---

## 4.7 흔한 실수와 모범 사례

1. **`fork()` 실패 미검사**: 프로세스 수 제한(`ulimit -u` 또는 `RLIMIT_NPROC`)에 걸리면 `fork()`가 `-1`을 반환합니다. 검사하지 않으면 부모 프로세스가 `-1`을 대상으로 `kill()`/`waitpid()`를 호출하는 치명적 버그가 생깁니다.
2. **`exec()` 실패 후 `_exit()` 미호출**: 자식이 `exec()`에 실패한 뒤 `return`이나 `exit()`를 호출하면, 부모와 똑같은 코드를 이어서 실행하거나 `stdio` 버퍼를 중복 출력합니다. 반드시 `_exit()`로 끝내야 합니다.
3. **종료 코드와 시그널 혼동**: `waitpid()`가 채운 `status`를 그대로 `printf("%d", status)`로 출력하면 `256` 같은 값이 나옵니다. 항상 `WIFEXITED` / `WEXITSTATUS` 매크로를 사용하세요.
4. **멀티스레드 환경에서의 `fork()`**: `fork()`는 호출한 스레드 하나만 복제합니다. 다른 스레드가 뮤텍스(`malloc` 내부 락 등)를 쥔 채 복제되면 자식에서 영원히 풀리지 않는 데드락에 빠집니다. `fork()` 직후에는 async-signal-safe 함수만 호출하고 즉시 `exec()`로 넘어가세요.

---

## 요약

- UNIX는 프로세스 생성(`fork`)과 프로그램 교체(`exec`)를 분리해 리다이렉션, 파이프, 환경 설정을 유연하게 조합할 수 있도록 설계되었습니다.
- 현대 Linux의 `fork()`는 **Copy-on-Write(CoW)**로 물리 메모리를 읽기 전용 공유하다가 쓰기가 발생할 때만 복사합니다.
- `exec` 계열 함수는 현재 프로세스의 주소 공간을 덮어쓰며 성공 시 반환하지 않습니다. 실제 커널 시스템 콜은 `execve()`입니다.
- 부모가 `wait()`/`waitpid()`로 종료 상태를 회수하지 않으면 **좀비 프로세스**가 남고, 부모가 먼저 종료하면 자식은 **고아 프로세스**가 되어 PID 1에 재입양됩니다.
- `SIGCHLD` 핸들러에서는 시그널 병합을 고려해 `while (waitpid(-1, &status, WNOHANG) > 0)` 패턴과 `errno` 보존을 사용해야 합니다.

---

## 연습문제

1. `fork()` 호출 직전에 `printf("A")`를 실행하고(개행 없음), 자식과 부모가 각각 `printf("B\n")`를 실행하는 프로그램을 작성하세요. 터미널에서 직접 실행할 때와 파일로 리다이렉션(`./a.out > out.txt`)할 때의 출력 차이를 확인하고, 그 이유를 설명하세요.
2. 자식 프로세스 5개를 동시에 `fork()`한 뒤 각기 다른 종료 코드(0~4)로 종료시키고, 부모가 `waitpid()`로 모든 자식의 PID와 종료 코드를 정확히 수집해 출력하는 프로그램을 작성하세요.
3. `execvp()`를 사용해 사용자가 인자로 넘긴 임의의 명령어와 옵션을 실행하고(예: `./myrun echo hello world`), 실행에 걸린 시간(밀리초)과 종료 코드를 출력하는 프로그램을 작성하세요.
4. 의도적으로 좀비 프로세스를 1개 만드는 프로그램을 실행한 뒤, 다른 터미널에서 `ps -el | grep Z`로 확인하고 `kill -9 <zombie_pid>`가 왜 동작하지 않는지 직접 검증해 보세요.

---

[◀ 이전: 3장. 프로세스와 PCB, 문맥 교환](ch03-프로세스와PCB_문맥교환.md) | [📖 목차](00-목차.md) | [다음: 5장. CPU 스케줄링 알고리즘 ▶](ch05-CPU스케줄링알고리즘.md)
