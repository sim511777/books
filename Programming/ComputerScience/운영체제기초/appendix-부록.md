# 부록. POSIX 시스템 콜 · `errno` · `/proc` 레퍼런스

[◀ 이전: 18장. 실전 미니 셸과 메모리 할당기 프로젝트](ch18-실전미니셸과메모리할당기프로젝트.md) | [📖 목차](00-목차.md)

---

시스템 프로그래밍과 운영체제 디버깅 과정에서 가장 자주 참조하는 **핵심 POSIX/Linux 시스템 콜 치트 시트**, **주요 `errno` 코드표**, **`/proc` 파일시스템 레퍼런스**, 그리고 **트러블슈팅 도구 가이드**를 정리한다.

---

## A.1 POSIX / Linux 핵심 시스템 콜 치트 시트

### 프로세스 제어

| 시스템 콜 | 헤더 | 역할 |
| :--- | :--- | :--- |
| `fork()` | `<unistd.h>` | 현재 프로세스를 복제해 자식 생성 |
| `execve(path, argv, envp)` | `<unistd.h>` | 현재 프로세스 이미지를 새 프로그램으로 교체 |
| `waitpid(pid, &status, opts)` | `<sys/wait.h>` | 자식 프로세스 상태 변화 대기 및 좀비 수거 |
| `_exit(status)` | `<unistd.h>` | 버퍼 플러시·`atexit` 없이 즉시 종료 (자식/핸들러용) |
| `getpid()` / `getppid()` | `<unistd.h>` | 자신/부모 PID 조회 |
| `clone(fn, stack, flags, arg)` | `<sched.h>` | 스레드 또는 새 네임스페이스 기반 프로세스 생성 |
| `unshare(flags)` | `<sched.h>` | 현재 프로세스를 지정한 네임스페이스에서 분리 |

### 파일 및 I/O

| 시스템 콜 | 헤더 | 역할 |
| :--- | :--- | :--- |
| `open(path, flags, mode)` | `<fcntl.h>` | 파일 열기/생성 후 FD 반환 |
| `read(fd, buf, count)` | `<unistd.h>` | FD에서 최대 `count`바이트 읽기 |
| `write(fd, buf, count)` | `<unistd.h>` | FD에 최대 `count`바이트 쓰기 |
| `close(fd)` | `<unistd.h>` | FD 닫기 |
| `lseek(fd, offset, whence)` | `<unistd.h>` | 파일 오프셋 이동 |
| `dup2(oldfd, newfd)` | `<unistd.h>` | `newfd`가 `oldfd`와 같은 파일 설명을 가리키도록 복제 |
| `pipe(pipefd)` / `pipe2(fds, flags)` | `<unistd.h>` | 단방향 익명 파이프 생성 |
| `fsync(fd)` / `fdatasync(fd)` | `<unistd.h>` | 페이지 캐시 더티 데이터 디스크 동기화 |
| `stat(path, &st)` / `fstat(fd, &st)` | `<sys/stat.h>` | 파일 메타데이터(inode, 크기, 권한) 조회 |
| `fcntl(fd, cmd, ...)` | `<fcntl.h>` | FD 플래그(`O_NONBLOCK`, `FD_CLOEXEC`), 파일 락 제어 |
| `epoll_create1` / `epoll_ctl` / `epoll_wait` | `<sys/epoll.h>` | Linux 고성능 I/O 다중화 |

### 메모리 관리

| 시스템 콜 | 헤더 | 역할 |
| :--- | :--- | :--- |
| `mmap(addr, len, prot, flags, fd, off)` | `<sys/mman.h>` | 파일 또는 익명 메모리를 가상 주소 공간에 매핑 |
| `munmap(addr, len)` | `<sys/mman.h>` | 매핑 해제 |
| `mprotect(addr, len, prot)` | `<sys/mman.h>` | 페이지 접근 권한(`PROT_READ/WRITE/EXEC`) 변경 |
| `madvise(addr, len, advice)` | `<sys/mman.h>` | 커널에 페이지 사용 패턴 힌트 제공 (`MADV_DONTNEED` 등) |
| `brk` / `sbrk` | `<unistd.h>` | 전통적 데이터 세그먼트 끝(program break) 이동 |

### 시그널

| 시스템 콜 | 헤더 | 역할 |
| :--- | :--- | :--- |
| `sigaction(sig, act, oldact)` | `<signal.h>` | 시그널 핸들러 및 플래그 등록 |
| `sigprocmask(how, set, oldset)` | `<signal.h>` | 현재 스레드의 시그널 마스크 변경 |
| `sigsuspend(mask)` | `<signal.h>` | 마스크 임시 교체 + 시그널 대기(원자적) |
| `kill(pid, sig)` | `<signal.h>` | 대상 프로세스/그룹에 시그널 전송 |
| `signalfd(fd, mask, flags)` | `<sys/signalfd.h>` | 블록된 시그널을 FD 이벤트로 수신 (Linux) |

---

## A.2 주요 `errno` 코드표

시스템 콜 실패 시 반환값은 보통 `-1`이며, 오류 원인은 스레드 지역 변수 `errno`(`<errno.h>`)에 저장된다.

| 이름 | 번호 (Linux) | 의미 | 자주 만나는 상황 |
| :--- | :---: | :--- | :--- |
| `EPERM` | 1 | Operation not permitted | root/Capability가 필요한 작업 시도 (`clone` 등) |
| `ENOENT` | 2 | No such file or directory | 존재하지 않는 경로 `open`/`execve` |
| `ESRCH` | 3 | No such process | 존재하지 않는 PID에 `kill` |
| `EINTR` | 4 | Interrupted system call | 시그널 도착으로 블로킹 시스템 콜 중단 |
| `EIO` | 5 | Input/output error | 물리 디스크/장치 읽기·쓰기 오류 |
| `EBADF` | 9 | Bad file descriptor | 닫혔거나 유효하지 않은 FD 사용 |
| `ECHILD` | 10 | No child processes | 대기할 자식이 없는데 `waitpid` 호출 |
| `EAGAIN` / `EWOULDBLOCK` | 11 | Resource temporarily unavailable | 비차단 FD에 데이터 없음, `fork` 한도(`pids.max`) 도달 |
| `ENOMEM` | 12 | Cannot allocate memory | 가상 메모리 또는 커널 메모리 부족 |
| `EACCES` | 13 | Permission denied | 파일 읽기/쓰기/실행 권한 부족 |
| `EFAULT` | 14 | Bad address | 커널에 잘못된 사용자 포인터 전달 |
| `EEXIST` | 17 | File exists | `O_CREAT \| O_EXCL` 사용 시 이미 존재하는 파일 |
| `EINVAL` | 22 | Invalid argument | 잘못된 플래그/크기/정렬 값 전달 |
| `EMFILE` | 24 | Too many open files | 프로세스별 FD 한도(`ulimit -n`) 초과 |
| `ENOSPC` | 28 | No space left on device | 디스크 공간 또는 inode 고갈 |
| `EPIPE` | 32 | Broken pipe | 읽기 끝이 닫힌 파이프/소켓에 `write` |

> [!TIP]
> 셸에서 빠르게 번호↔이름을 확인하려면 `errno 11` 또는 `errno -l` 명령(`moreutils` 패키지)을 사용한다.

---

## A.3 `/proc` 가상 파일시스템 레퍼런스

`/proc`은 커널 내부 상태를 텍스트 파일 형태로 노출하는 가상 파일시스템(procfs)이다.

### 시스템 전역 정보

| 경로 | 내용 |
| :--- | :--- |
| `/proc/cpuinfo` | CPU 코어 수, 모델명, 캐시 크기, 지원 명령어 플래그 |
| `/proc/meminfo` | 물리 메모리, `Buffers`, `Cached`, `Dirty`, `Swap` 상세 현황 |
| `/proc/loadavg` | 1/5/15분 로드 애버리지, 실행 가능 태스크 수 |
| `/proc/stat` | CPU 시간(user/sys/idle/iowait), 문맥 교환(`ctxt`), 인터럽트 수 |
| `/proc/vmstat` | 페이지 폴트, 스왑 인/아웃, OOM 통계 |
| `/proc/mounts` | 현재 마운트된 파일시스템 목록 |
| `/proc/sys/` | 런타임 커널 파라미터 (`sysctl`로 조회·수정) |

### 프로세스별 정보 (`/proc/<pid>/`, 현재 프로세스는 `/proc/self/`)

| 경로 | 내용 |
| :--- | :--- |
| `/proc/<pid>/cmdline` | 실행 인자 (`\0` 구분) |
| `/proc/<pid>/status` | 상태(`R/S/D/Z/T`), `VmRSS`, `VmSize`, `Threads`, `SigBlk`/`SigPnd` |
| `/proc/<pid>/maps` | 가상 메모리 매핑(코드, 힙, 스택, 공유 라이브러리, `mmap`) |
| `/proc/<pid>/smaps_rollup` | RSS, PSS(비례 집합 크기), USS 요약 |
| `/proc/<pid>/fd/` | 열려 있는 파일 디스크립터 심볼릭 링크 목록 |
| `/proc/<pid>/io` | 프로세스 누적 읽기/쓰기 바이트 및 시스템 콜 수 |
| `/proc/<pid>/cgroup` | 소속 cgroup v2 경로 |
| `/proc/<pid>/ns/` | 소속 네임스페이스 핸들 (`mnt`, `pid`, `net`, `uts`, `ipc`, `user`, `cgroup`) |

---

## A.4 실전 트러블슈팅 도구 치트 시트

| 증상 | 추천 명령어 | 확인 포인트 |
| :--- | :--- | :--- |
| 프로세스가 어떤 시스템 콜에서 멈췄는지 확인 | `strace -f -tt -T -p <pid>` | 블로킹된 syscall, `EINTR`/`EACCES` |
| CPU 사용률·문맥 교환 급증 | `vmstat 1`, `pidstat -w 1` | `cs`(context switch), `us`/`sy`/`wa` 비율 |
| 메모리 누수·OOM 원인 추적 | `ps -eo pid,rss,vsz,comm --sort=-rss \| head`, `dmesg -T \| grep -i oom` | RSS 증가 추이, cgroup `memory.events` |
| FD 누수 확인 | `lsof -p <pid>` 또는 `ls /proc/<pid>/fd \| wc -l` | `ulimit -n` 대비 증가 여부 |
| 공유 라이브러리·심볼 확인 | `ldd ./app`, `nm -C ./app`, `readelf -h ./app` | 동적 링크 오류, 미해결 심볼 |
| C 메모리 오류·UB 탐지 | `gcc -fsanitize=address,undefined -g ...` | Use-After-Free, Buffer Overflow, 누수 |

---

## A.5 추천 학습 자료

- **도서**:
  - Michael Kerrisk, *The Linux Programming Interface* — POSIX/Linux 시스템 콜의 사실상 표준 바이블.
  - Remzi H. Arpaci-Dusseau & Andrea C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces (OSTEP)* — 무료 공개 온라인 교재, 직관적인 설명과 실습.
  - Randal E. Bryant & David R. O'Hallaron, *Computer Systems: A Programmer's Perspective (CS:APP)* — 하드웨어·가상 메모리·링킹·동시성을 아우르는 명저.
  - Robert Love, *Linux Kernel Development* — 리눅스 커널 내부 자료구조와 스케줄러 입문.
- **매뉴얼 페이지 (`man`)**:
  - `man 2 <syscall>` (시스템 콜), `man 3 <libfunc>` (C 표준 라이브러리)
  - `man 5 proc` (`/proc` 구조), `man 7 signal` / `man 7 signal-safety`
  - `man 7 namespaces`, `man 7 cgroups`, `man 7 capabilities`

---

[◀ 이전: 18장. 실전 미니 셸과 메모리 할당기 프로젝트](ch18-실전미니셸과메모리할당기프로젝트.md) | [📖 목차](00-목차.md)
