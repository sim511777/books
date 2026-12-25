# 9장. 프로세스 간 통신(IPC)

[◀ 이전: 8장. 교착상태와 기아, 우선순위 역전](ch08-교착상태와기아_우선순위역전.md) | [📖 목차](00-목차.md) | [다음: 10장. 메모리 관리와 가상 메모리 개요 ▶](ch10-메모리관리와가상메모리개요.md)

---

운영체제는 보안을 위해 각 프로세스에 독립된 가상 주소 공간을 부여한다. 그 덕분에 한 프로세스의 버그가 다른 프로세스의 메모리를 망가뜨리지 못하지만, 프로세스들이 협력하려면 커널이 중재하는 **프로세스 간 통신(IPC, Inter-Process Communication)** 수단이 반드시 필요하다. 이 장에서는 Linux/POSIX의 핵심 IPC인 익명 파이프, FIFO, POSIX 공유 메모리, 메시지 큐, 유닉스 도메인 소켓(UDS)의 내부 원리와 실전 예제를 비교·정리한다.

## 9.1 IPC 방식 한눈에 비교하기

IPC는 크게 **메시지 전달(Message Passing)** 모델과 **공유 메모리(Shared Memory)** 모델로 나뉜다. 메시지 전달은 커널 버퍼를 경유하므로 안전하고 동기화가 단순하지만 데이터 복사 비용이 있고, 공유 메모리는 복사 없이 최고 속도를 내지만 별도의 동기화가 필수다.

| IPC 방식 | 관계 요구 | 양방향성 | 데이터 단위 | 복사 횟수 | 주요 용도 |
|---|---|---|---|---|---|
| **익명 파이프 (`pipe`)** | 부모-자식(공통 조상) | 단방향 | 바이트 스트림 | 2회(유저→커널→유저) | 셸 파이프라인 `ls \| grep` |
| **이름 있는 파이프 (`FIFO`)** | 무관한 프로세스 가능 | 단방향 | 바이트 스트림 | 2회 | 로컬 명령어·데몬 간 단순 스트림 |
| **POSIX 공유 메모리 (`shm_open`)** | 무관한 프로세스 가능 | 양방향 | 원시 메모리 | **0회**(매핑 후 직접 접근) | 대용량 프레임, 고빈도 거래, DB 버퍼 |
| **POSIX 메시지 큐 (`mq_open`)** | 무관한 프로세스 가능 | 단방향/양방향 | 메시지(우선순위) | 2회 | 우선순위가 있는 비동기 작업 큐 |
| **유닉스 도메인 소켓 (`AF_UNIX`)** | 무관한 프로세스 가능 | **전이중(Full-duplex)** | 스트림 또는 데이터그램 | 2회 | Docker/DB/systemd 로컬 RPC, FD 전달 |

## 9.2 익명 파이프(`pipe`)와 이름 있는 파이프(`FIFO`)

익명 파이프는 커널 메모리에 생성되는 링 버퍼(Linux 기본 용량 64KB)이며 두 개의 파일 디스크립터 `fd[0]`(읽기), `fd[1]`(쓰기)로 노출된다. `fork()`로 생성된 자식 프로세스가 이 FD를 상속받아 통신한다.

```mermaid
flowchart LR
    P["부모 프로세스"] -- "write(fd[1])" --> KB["커널 파이프 버퍼 (64KB)"]
    KB -- "read(fd[0])" --> C["자식 프로세스"]
```

### 익명 파이프 실전 예제

```c
// pipe_demo.c
// 컴파일: gcc -O2 -Wall pipe_demo.c -o pipe_demo
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) {
        perror("pipe");
        return EXIT_FAILURE;
    }

    pid_t pid = fork();
    if (pid == -1) {
        perror("fork");
        return EXIT_FAILURE;
    }

    if (pid == 0) {
        // 자식: 쓰기 끝을 닫고 읽기만 수행
        close(fd[1]);
        char buf[128];
        ssize_t n = read(fd[0], buf, sizeof(buf) - 1);
        if (n > 0) {
            buf[n] = '\0';
            printf("[자식] 수신: %s\n", buf);
        }
        close(fd[0]);
        _exit(EXIT_SUCCESS);
    } else {
        // 부모: 읽기 끝을 닫고 쓰기만 수행
        close(fd[0]);
        const char *msg = "안녕, 파이프로 보낸 메시지!";
        write(fd[1], msg, strlen(msg));
        close(fd[1]); // EOF 전달을 위해 반드시 닫는다
        waitpid(pid, NULL, 0);
    }
    return EXIT_SUCCESS;
}
```

실행 결과:

```text
[자식] 수신: 안녕, 파이프로 보낸 메시지!
```

> [!WARNING]
> 파이프를 사용할 때 쓰지 않는 쪽 FD를 닫지 않으면 **읽기 프로세스가 EOF를 받지 못하고 영원히 블록**된다. 반대로 읽기 프로세스가 모두 닫은 파이프에 쓰면 커널은 `SIGPIPE` 시그널을 보내고(무시 시 `EPIPE` 반환) 프로세스를 종료시킨다.

### 이름 있는 파이프(FIFO)

`mkfifo("/tmp/myfifo", 0666)`로 파일 시스템에 경로를 만들어 두면 혈연관계가 없는 프로세스도 `open()`으로 연결할 수 있다. 일반 파일처럼 보이지만 디스크에는 데이터가 기록되지 않고 커널 메모리 버퍼로만 흐른다.

```bash
# 터미널 1 (리더)
mkfifo /tmp/demo_fifo
cat /tmp/demo_fifo

# 터미널 2 (라이터)
echo "Hello FIFO" > /tmp/demo_fifo
```

`O_RDONLY`로 연 FIFO는 쓰기 프로세스가 열 때까지, `O_WRONLY`는 읽기 프로세스가 열 때까지 `open()` 자체가 블록된다. 또한 POSIX는 `PIPE_BUF`(Linux에서 4096바이트) 이하의 `write()`만 원자적(Atomic)으로 인터리빙되지 않도록 보장한다.

## 9.3 POSIX 공유 메모리(`shm_open` + `mmap`)

공유 메모리는 두 프로세스가 **같은 물리 메모리 페이지 프레임**을 각자의 가상 주소 공간에 매핑해 직접 읽고 쓰는 방식이다. 커널-유저 간 데이터 복사가 전혀 발생하지 않아 가장 빠르다.

```mermaid
flowchart TB
    subgraph PA["프로세스 A 가상 주소"]
        VA["ptr_a (0x7f10...)"]
    end
    subgraph PB["프로세스 B 가상 주소"]
        VB["ptr_b (0x7f99...)"]
    end
    PF["동일한 물리 페이지 프레임 (/dev/shm/demo_shm)"]
    VA --> PF
    VB --> PF
```

Linux에서 POSIX 공유 메모리 객체는 `/dev/shm/<이름>`(tmpfs)에 생성된다. 아래 예제는 생산자가 공유 메모리를 만들고 데이터를 기록한 뒤, 소비자가 같은 메모리 영역을 매핑해 읽어오는 최소 구현이다.

```c
// shm_writer.c
// 컴파일: gcc -O2 -Wall shm_writer.c -lrt -pthread -o shm_writer
#include <fcntl.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>

#define SHM_NAME "/os_book_shm"
#define SEM_NAME "/os_book_sem"

typedef struct {
    int seq;
    char payload[256];
} shared_msg_t;

int main(void) {
    int fd = shm_open(SHM_NAME, O_CREAT | O_RDWR, 0666);
    if (fd == -1) { perror("shm_open"); return EXIT_FAILURE; }

    if (ftruncate(fd, sizeof(shared_msg_t)) == -1) {
        perror("ftruncate");
        return EXIT_FAILURE;
    }

    shared_msg_t *msg = mmap(NULL, sizeof(shared_msg_t),
                             PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    close(fd); // 매핑 이후에는 FD를 닫아도 매핑이 유지된다
    if (msg == MAP_FAILED) { perror("mmap"); return EXIT_FAILURE; }

    sem_t *sem = sem_open(SEM_NAME, O_CREAT, 0666, 0);
    if (sem == SEM_FAILED) { perror("sem_open"); return EXIT_FAILURE; }

    msg->seq = 42;
    snprintf(msg->payload, sizeof(msg->payload), "Zero-copy shared memory!");
    sem_post(sem); // 소비자에게 준비 완료 알림

    printf("[Writer] 전송 완료: seq=%d\n", msg->seq);
    munmap(msg, sizeof(shared_msg_t));
    sem_close(sem);
    return EXIT_SUCCESS;
}
```

```c
// shm_reader.c
// 컴파일: gcc -O2 -Wall shm_reader.c -lrt -pthread -o shm_reader
#include <fcntl.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <unistd.h>

#define SHM_NAME "/os_book_shm"
#define SEM_NAME "/os_book_sem"

typedef struct {
    int seq;
    char payload[256];
} shared_msg_t;

int main(void) {
    int fd = shm_open(SHM_NAME, O_RDONLY, 0666);
    if (fd == -1) { perror("shm_open"); return EXIT_FAILURE; }

    shared_msg_t *msg = mmap(NULL, sizeof(shared_msg_t),
                             PROT_READ, MAP_SHARED, fd, 0);
    close(fd);
    if (msg == MAP_FAILED) { perror("mmap"); return EXIT_FAILURE; }

    sem_t *sem = sem_open(SEM_NAME, 0);
    if (sem == SEM_FAILED) { perror("sem_open"); return EXIT_FAILURE; }

    sem_wait(sem); // 데이터 준비될 때까지 대기
    printf("[Reader] 수신: seq=%d, payload=\"%s\"\n", msg->seq, msg->payload);

    munmap(msg, sizeof(shared_msg_t));
    sem_close(sem);
    shm_unlink(SHM_NAME); // 커널 네임스페이스에서 정리
    sem_unlink(SEM_NAME);
    return EXIT_SUCCESS;
}
```

> [!IMPORTANT]
> `shm_open`으로 생성한 공유 메모리와 이름 있는 세마포어는 **프로세스가 종료되어도 커널에 남아 있다**(Kernel Persistence). 반드시 `shm_unlink()`/`sem_unlink()`로 정리하거나 `/dev/shm`을 확인해야 메모리 누수를 막을 수 있다.

## 9.4 POSIX 메시지 큐(`mq_open`)

파이프가 경계 없는 바이트 스트림인 반면 POSIX 메시지 큐는 **메시지 단위 경계**와 **우선순위(0~31)**를 유지한다. `mq_receive()`는 가장 오래된 메시지가 아니라 **가장 높은 우선순위의 메시지**를 먼저 꺼낸다.

```c
// mq_demo.c (단일 프로세스 송수신 시연)
// 컴파일: gcc -O2 -Wall mq_demo.c -lrt -o mq_demo
#include <fcntl.h>
#include <mqueue.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MQ_NAME "/os_book_mq"

int main(void) {
    struct mq_attr attr = { .mq_maxmsg = 10, .mq_msgsize = 128 };
    mqd_t mq = mq_open(MQ_NAME, O_CREAT | O_RDWR, 0666, &attr);
    if (mq == (mqd_t)-1) { perror("mq_open"); return EXIT_FAILURE; }

    mq_send(mq, "낮은 우선순위 로그", 28, 1);
    mq_send(mq, "긴급 장애 알림", 20, 10);

    char buf[128];
    unsigned int prio = 0;
    for (int i = 0; i < 2; i++) {
        ssize_t n = mq_receive(mq, buf, sizeof(buf), &prio);
        if (n >= 0) {
            buf[n] = '\0';
            printf("수신(prio=%u): %s\n", prio, buf);
        }
    }

    mq_close(mq);
    mq_unlink(MQ_NAME);
    return EXIT_SUCCESS;
}
```

출력 결과에서 우선순위 10인 메시지가 먼저 나온다.

```text
수신(prio=10): 긴급 장애 알림
수신(prio=1): 낮은 우선순위 로그
```

## 9.5 유닉스 도메인 소켓(Unix Domain Socket, `AF_UNIX`)

**유닉스 도메인 소켓(UDS)**은 네트워크 스택(TCP/IP 헤더, 체크섬, 라우팅)을 완전히 건너뛰고 커널 내부 버퍼로 직접 통신하는 소켓이다. `socket(AF_UNIX, SOCK_STREAM, 0)`으로 생성하며 다음과 같은 강력한 장점을 갖는다.

- **전이중(Full-duplex) 통신**: 하나의 연결로 양방향 송수신이 동시에 가능하다.
- **소켓 API 호환성**: `epoll`, `poll`, `send`/`recv`, 비블로킹 I/O를 그대로 활용한다.
- **파일 디스크립터 전달(`SCM_RIGHTS`)**: 다른 프로세스가 연 소켓이나 파일의 FD를 권한 그대로 넘겨줄 수 있다.
- **자격 증명 확인(`SO_PEERCRED`)**: 연결한 상대 프로세스의 PID/UID/GID를 커널이 보증한다.

```c
// uds_server.c
// 컴파일: gcc -O2 -Wall uds_server.c -o uds_server
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>

#define SOCK_PATH "/tmp/os_book.sock"

int main(void) {
    unlink(SOCK_PATH); // 이전 잔여 소켓 파일 제거

    int srv = socket(AF_UNIX, SOCK_STREAM, 0);
    if (srv == -1) { perror("socket"); return EXIT_FAILURE; }

    struct sockaddr_un addr = {0};
    addr.sun_family = AF_UNIX;
    strncpy(addr.sun_path, SOCK_PATH, sizeof(addr.sun_path) - 1);

    if (bind(srv, (struct sockaddr *)&addr, sizeof(addr)) == -1) {
        perror("bind");
        return EXIT_FAILURE;
    }
    if (listen(srv, 5) == -1) {
        perror("listen");
        return EXIT_FAILURE;
    }

    printf("[UDS 서버] %s 에서 대기 중...\n", SOCK_PATH);
    int cli = accept(srv, NULL, NULL);
    if (cli != -1) {
        char buf[128];
        ssize_t n = read(cli, buf, sizeof(buf) - 1);
        if (n > 0) {
            buf[n] = '\0';
            printf("[UDS 서버] 수신: %s\n", buf);
            write(cli, "ACK", 3);
        }
        close(cli);
    }

    close(srv);
    unlink(SOCK_PATH);
    return EXIT_SUCCESS;
}
```

## 요약

- IPC는 **메시지 전달(파이프, FIFO, 메시지 큐, UDS)**과 **공유 메모리** 모델로 구분된다.
- **익명 파이프**는 부모-자식 간 단순 스트림, **FIFO**는 무관한 프로세스 간 단방향 스트림에 적합하며 항상 불필요한 쪽 FD를 닫아 EOF와 `SIGPIPE`를 정확히 제어해야 한다.
- **POSIX 공유 메모리**는 복사가 없는(Zero-copy) 최고 성능을 제공하지만, 세마포어·뮤텍스 같은 별도 동기화와 `shm_unlink()` 정리가 필수다.
- **유닉스 도메인 소켓(`AF_UNIX`)**은 네트워크 오버헤드 없는 전이중 통신, `epoll` 호환성, FD 전달(`SCM_RIGHTS`) 덕분에 현대 Linux 데몬(Docker, Nginx, PostgreSQL 등)의 표준 로컬 IPC로 자리 잡았다.

## 연습문제

1. 익명 파이프 **두 개**를 사용해 부모와 자식이 서로 메시지를 주고받는 양방향 핑퐁(Ping-Pong) 프로그램을 작성하라.
2. `uds_server.c`에 대응하는 `uds_client.c`를 작성하고, 서버 측에서 `getsockopt(cli, SOL_SOCKET, SO_PEERCRED, ...)`로 클라이언트의 PID와 UID를 출력해 보라.
3. 100MB 데이터를 `pipe`와 `shm_open`+`mmap`으로 각각 전송하는 벤치마크를 작성하고 소요 시간 차이를 측정하라.
4. `ipcs` 명령어와 `/dev/shm`, `/dev/mqueue` 디렉터리를 조회하여 현재 시스템에 남아 있는 IPC 객체를 확인하는 방법을 정리하라.

---

[◀ 이전: 8장. 교착상태와 기아, 우선순위 역전](ch08-교착상태와기아_우선순위역전.md) | [📖 목차](00-목차.md) | [다음: 10장. 메모리 관리와 가상 메모리 개요 ▶](ch10-메모리관리와가상메모리개요.md)
