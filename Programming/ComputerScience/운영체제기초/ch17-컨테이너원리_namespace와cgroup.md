# 17장. 컨테이너 원리: namespace와 cgroup

[◀ 이전: 16장. 시그널과 비동기 이벤트 처리](ch16-시그널과비동기이벤트처리.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 미니 셸과 메모리 할당기 프로젝트 ▶](ch18-실전미니셸과메모리할당기프로젝트.md)

---

Docker, containerd, Kubernetes가 현대 클라우드 인프라의 표준이 되면서 "컨테이너는 가벼운 가상머신(VM)"이라는 비유가 널리 퍼졌다. 하지만 커널 관점에서 **컨테이너는 존재하지 않는다.** 컨테이너란 리눅스 커널이 제공하는 여러 격리·제한 기능—**namespace(네임스페이스)**, **cgroup(컨트롤 그룹)**, **pivot_root/overlayfs**, **capabilities/seccomp**—을 조합해 만든 **일반 리눅스 프로세스**일 뿐이다.

이 장에서는 가상머신과 컨테이너의 구조적 차이를 짚어보고, C 코드와 셸 명령으로 직접 미니 컨테이너 격리 환경을 만들어 보며 커널 내부 메커니즘을 체득한다.

---

## 17.1 가상머신(VM) vs 컨테이너

가상머신은 하이퍼바이저가 하드웨어(CPU, 메모리, 디스크, NIC)를 가상화하고 그 위에 **게스트 OS 커널**을 별도로 부팅한다. 반면 컨테이너는 **호스트 OS 커널을 공유**하면서 프로세스가 볼 수 있는 시스템 자원의 시야(View)와 사용량만 제한한다.

| 비교 항목 | 가상머신 (VM) | 컨테이너 (Linux Container) |
| :--- | :--- | :--- |
| **격리 계층** | 하드웨어(하이퍼바이저) | 커널 프로세스/자원 추상화 |
| **커널** | VM마다 독립 커널 실행 | 호스트 커널 공유 |
| **부팅 시간** | 수 초 ~ 수십 초 | 수십 밀리초 |
| **메모리 오버헤드** | 수백 MB 이상 (게스트 OS) | 수 MB 이하 (애플리케이션 자체) |
| **보안 경계** | 높음 (커널 취약점 격리) | 상대적으로 낮음 (커널 공유) |

---

## 17.2 Linux Namespaces: 프로세스가 "무엇을 볼 수 있는가"

**Namespace**는 전역 시스템 자원을 감싸 각 네임스페이스에 속한 프로세스가 자신만의 독립된 인스턴스를 가진 것처럼 보이게 한다. 리눅스 커널(6.x 기준)은 8가지 주요 네임스페이스를 제공한다.

| 네임스페이스 | `clone()` 플래그 | `/proc/<pid>/ns/` | 격리 대상 |
| :--- | :--- | :--- | :--- |
| **Mount** | `CLONE_NEWNS` | `mnt` | 파일시스템 마운트 지점 |
| **UTS** | `CLONE_NEWUTS` | `uts` | 호스트명(`hostname`)과 NIS 도메인명 |
| **IPC** | `CLONE_NEWIPC` | `ipc` | System V IPC, POSIX 메시지 큐 |
| **PID** | `CLONE_NEWPID` | `pid` | 프로세스 ID 트리 (내부에서 PID 1 시작) |
| **Network** | `CLONE_NEWNET` | `net` | 네트워크 인터페이스, IP, 라우팅 테이블, 포트 |
| **User** | `CLONE_NEWUSER` | `user` | UID/GID 매핑 (컨테이너 내부 root ↔ 호스트 일반 사용자) |
| **Cgroup** | `CLONE_NEWCGROUP` | `cgroup` | `/proc/self/cgroup` 뷰와 cgroup 루트 디렉터리 |
| **Time** | `CLONE_NEWTIME` | `time` | 단조/부팅 시계 오프셋 |

### 네임스페이스 제어 시스템 콜 3종

1. **`clone(fn, stack, flags | CLONE_NEW*, arg)`**: 새 자식 프로세스를 생성하면서 동시에 새 네임스페이스에 배치한다.
2. **`unshare(flags)`**: 현재 프로세스를 기존 네임스페이스에서 분리해 새 네임스페이스로 이동시킨다. (`CLONE_NEWPID`의 경우 현재 프로세스가 아니라 **이후 생성되는 자식**부터 새 PID 네임스페이스에 들어간다.)
3. **`setns(fd, nstype)`**: `/proc/<pid>/ns/<type>`을 열어 얻은 FD를 통해 **이미 존재하는 다른 네임스페이스**에 합류한다(`docker exec`의 원리).

```mermaid
flowchart LR
    subgraph Host["호스트 루트 네임스페이스"]
        H1["systemd (PID 1)"]
        H2["containerd-shim (PID 4120)"]
        H3["컨테이너 앱 (호스트 PID 4125)"]
    end
    subgraph NS["새 PID + UTS + Mount 네임스페이스"]
        C1["컨테이너 앱 (컨테이너 PID 1)"]
        C2["호스트명: mini-box"]
    end
    H3 -. "동일한 task_struct" .- C1
```

### 실전 예제: `clone()`으로 UTS·PID·Mount 네임스페이스 격리하기

아래 코드는 새 UTS, PID, Mount 네임스페이스에서 자식을 실행하고, 호스트명을 `mini-container`로 바꾼 뒤 `/proc`을 새로 마운트한다.

```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mount.h>
#include <sys/wait.h>
#include <unistd.h>

#define STACK_SIZE (1024 * 1024)

static int child_main(void *arg) {
    (void)arg;

    /* 1. UTS 네임스페이스 호스트명 변경 (호스트에 영향 없음) */
    const char *hostname = "mini-container";
    if (sethostname(hostname, strlen(hostname)) == -1) {
        perror("sethostname");
        return 1;
    }

    /* 2. 마운트 전파 차단 (private) 후 새 /proc 마운트 */
    if (mount(NULL, "/", NULL, MS_REC | MS_PRIVATE, NULL) == -1) {
        perror("mount private");
        return 1;
    }
    if (mount("proc", "/proc", "proc", 0, NULL) == -1) {
        perror("mount proc");
        return 1;
    }

    printf("[컨테이너 내부] PID=%d, PPID=%d\n", getpid(), getppid());

    char *const cmd[] = { "/bin/sh", "-c", "hostname; ps -ef", NULL };
    execv(cmd[0], cmd);
    perror("execv");
    return 1;
}

int main(void) {
    char *stack = malloc(STACK_SIZE);
    if (!stack) {
        perror("malloc");
        return EXIT_FAILURE;
    }

    int flags = CLONE_NEWUTS | CLONE_NEWPID | CLONE_NEWNS | SIGCHLD;
    pid_t pid = clone(child_main, stack + STACK_SIZE, flags, NULL);
    if (pid == -1) {
        perror("clone");
        free(stack);
        return EXIT_FAILURE;
    }

    printf("[호스트] 생성된 자식 PID=%d\n", pid);
    waitpid(pid, NULL, 0);
    free(stack);
    return EXIT_SUCCESS;
}
```

> [!NOTE]
> x86_64/ARM64 리눅스에서 스택은 높은 주소에서 낮은 주소로 자라므로 `clone()`에 넘기는 스택 포인터는 반드시 **`stack + STACK_SIZE`**여야 한다. 또한 `sudo`로 실행하거나 `CLONE_NEWUSER`를 추가해 UID 매핑을 설정해야 권한 오류(`EPERM`)가 나지 않는다.

### `chroot`보다 안전한 `pivot_root`

컨테이너 루트 파일시스템을 바꿀 때는 전통적인 `chroot()` 대신 **`pivot_root(new_root, put_old)`**를 사용한다. `chroot()`는 프로세스의 루트 디렉터리 경로 해석만 바꾸지만 탈출 기법이 알려져 있는 반면, `pivot_root()`는 현재 마운트 네임스페이스의 실제 루트 마운트를 교체하고 기존 루트를 `umount2(..., MNT_DETACH)`로 완전히 분리할 수 있다.

---

## 17.3 cgroups v2: 프로세스가 "얼마나 쓸 수 있는가"

네임스페이스가 시야(Visibility)를 격리한다면, **cgroup(Control Groups)**은 CPU, 메모리, I/O, 프로세스 수 등의 **자원 사용량을 계측하고 제한**한다.

현대 리눅스 배포판(Ubuntu 22.04+, Debian 12+, Fedora 등)은 모두 **단일 계층(Unified Hierarchy)** 구조의 **cgroup v2**를 기본으로 사용한다.

```text
/sys/fs/cgroup/
├── cgroup.controllers       # 사용 가능한 컨트롤러 목록 (cpu memory io pids ...)
├── cgroup.subtree_control   # 하위 디렉터리에서 활성화할 컨트롤러
└── mybox/                   # 새로 만든 cgroup
    ├── cgroup.procs         # 이 cgroup에 속한 PID 목록
    ├── memory.max           # 최대 메모리 한도 (예: 64M)
    ├── memory.current       # 현재 사용량
    ├── cpu.max              # CPU 대역폭 제한 (quota period, 예: "50000 100000" = 0.5코어)
    └── pids.max             # 최대 생성 가능 프로세스/스레드 수
```

### 실습: cgroup v2로 메모리·CPU·PID 제한 걸기

```bash
# 1. cgroup 디렉터리 생성 및 컨트롤러 확인
sudo mkdir -p /sys/fs/cgroup/mybox
cat /sys/fs/cgroup/cgroup.controllers

# 2. 루트에서 자식에게 cpu, memory, pids 컨트롤러 위임 (이미 켜져 있을 수 있음)
echo "+cpu +memory +pids" | sudo tee /sys/fs/cgroup/cgroup.subtree_control

# 3. 자원 한도 설정: 메모리 64MB, CPU 50%, 최대 프로세스 32개
echo "67108864" | sudo tee /sys/fs/cgroup/mybox/memory.max
echo "50000 100000" | sudo tee /sys/fs/cgroup/mybox/cpu.max
echo "32" | sudo tee /sys/fs/cgroup/mybox/pids.max

# 4. 현재 셸 PID를 cgroup에 편입 (또는 별도 프로세스 PID 지정)
echo $$ | sudo tee /sys/fs/cgroup/mybox/cgroup.procs
```

이후 해당 cgroup 안에서 64MB를 초과해 메모리를 할당하면 커널 **OOM Killer**가 해당 cgroup 내부 프로세스를 종료시키고, `pids.max`를 넘는 포크 폭탄(`:(){ :|:& };:`)을 실행해도 `EAGAIN`으로 차단되어 호스트 전체가 멈추지 않는다.

---

## 17.4 OverlayFS: 컨테이너 이미지 레이어의 원리

수백 개의 컨테이너가 같은 Ubuntu 베이스 이미지를 공유하면서도 각자 파일을 수정할 수 있는 이유는 **OverlayFS(유니온 파일시스템)** 덕분이다.

- **`lowerdir`**: 읽기 전용 이미지 레이어들 (예: OS 베이스, 런타임, 앱 패키지)
- **`upperdir`**: 컨테이너별 쓰기 가능 레이어 (Copy-on-Write)
- **`workdir`**: 커널이 원자적 파일 조작을 수행할 때 쓰는 빈 작업 디렉터리
- **`merged`**: 사용자에게 보이는 통합 뷰

```bash
mkdir -p lower upper work merged
echo "base file" > lower/hello.txt
echo "only lower" > lower/base.txt

sudo mount -t overlay overlay \
  -o lowerdir=lower,upperdir=upper,workdir=work \
  merged

# merged에서 파일 수정 → lower는 그대로이고 upper에 복사 후 수정됨 (Copy-on-Write)
echo "modified" >> merged/hello.txt
cat lower/hello.txt   # 출력: base file
cat upper/hello.txt   # 출력: base file \n modified
```

파일을 삭제할 때는 `lowerdir`을 건드릴 수 없으므로 `upperdir`에 **화이트아웃(Whiteout)** 파일(문자 장치 `0/0`)을 생성해 `merged`에서 보이지 않게 가린다.

---

## 17.5 보안을 위한 추가 격리 계층

네임스페이스와 cgroup만으로는 호스트 커널 공격 면(Attack Surface)을 줄이기 부족하다. 실전 컨테이너 런타임(`runc`)은 다음을 기본 적용한다.

- **Linux Capabilities**: `root` 권한을 `CAP_NET_BIND_SERVICE`, `CAP_CHOWN`, `CAP_SYS_ADMIN` 등 세분화된 권한 단위로 쪼개어, 컨테이너에는 꼭 필요한 최소한의 Capability만 남긴다.
- **seccomp-bpf**: BPF 필터를 통해 프로세스가 호출할 수 있는 **시스템 콜 자체를 화이트리스트로 제한**한다(예: `kexec_load`, `reboot`, `init_module` 차단).
- **AppArmor / SELinux**: 강제 접근 제어(MAC)로 파일·네트워크 접근 정책을 추가로 강제한다.

---

## 요약

- 컨테이너는 별도 VM이 아니라 **namespace + cgroup + pivot_root/OverlayFS + Capabilities/seccomp**으로 조합된 리눅스 프로세스다.
- **Namespace**는 프로세스가 보는 자원(PID, Mount, UTS, IPC, Net, User, Cgroup, Time)을 격리한다.
- **cgroup v2**는 단일 계층 파일시스템(`/sys/fs/cgroup`)을 통해 CPU(`cpu.max`), 메모리(`memory.max`), 프로세스 수(`pids.max`)를 제한한다.
- **OverlayFS**는 읽기 전용 `lowerdir` 위에 쓰기 가능한 `upperdir`을 덮어 Copy-on-Write 기반의 가벼운 이미지 레이어를 구현한다.

---

## 연습문제

1. **`unshare` 명령 실험**: `sudo unshare --pid --fork --mount-proc --uts sh`를 실행한 뒤 컨테이너 내부에서 `ps -ef`와 `hostname testbox`를 실행하고, 호스트의 `hostname`이 변하지 않았음을 확인하라.
2. **cgroup v2 OOM 테스트**: `memory.max`를 `16777216`(16MB)으로 설정한 cgroup 안에서 32MB를 `malloc()` 후 `memset()`으로 터치하는 C 프로그램을 실행하고, 종료 코드(`$?`)와 `memory.events`의 `oom_kill` 카운터 변화를 기록하라.
3. **OverlayFS 화이트아웃 관찰**: `merged/base.txt`를 `rm`으로 삭제한 뒤 `ls -l lower/ upper/` 결과를 확인해 화이트아웃 파일이 어떻게 표현되는지 설명하라.
4. **PID 1의 역할**: 17.2절의 `mini-container`에서 자식이 `execv` 대신 바로 시그널을 무시하는 간단한 루프일 때, 호스트에서 `SIGTERM`을 보내면 어떤 일이 일어나는지 설명하라. (힌트: PID 1의 특별한 시그널 규칙)

---

[◀ 이전: 16장. 시그널과 비동기 이벤트 처리](ch16-시그널과비동기이벤트처리.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 미니 셸과 메모리 할당기 프로젝트 ▶](ch18-실전미니셸과메모리할당기프로젝트.md)
