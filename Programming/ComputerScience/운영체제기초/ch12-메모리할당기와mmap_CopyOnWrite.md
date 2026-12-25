# 12장. 메모리 할당기와 mmap, Copy-on-Write

[◀ 이전: 11장. 페이징, TLB와 페이지 교체 알고리즘](ch11-페이징_TLB와페이지교체알고리즘.md) | [📖 목차](00-목차.md) | [다음: 13장. 파일 시스템 구조와 VFS, inode ▶](ch13-파일시스템구조와VFS_inode.md)

---

애플리케이션이 `malloc(64)`를 호출할 때마다 커널에 시스템 콜을 요청한다면 성능은 급격히 떨어질 것이다. 반대로 수백 MB짜리 이미지 버퍼를 `sbrk()`로 힙(heap)에 할당했다가 해제하면, 힙의 끝부분(program break)이 낮아지지 않는 한 그 메모리는 OS에 반환되지 못한다. 현대 운영체제와 C 표준 라이브러리(glibc `ptmalloc2` 등)는 **커널의 가상 메모리 매핑(`brk`/`mmap`)**과 **유저 공간 메모리 할당기(allocator)**를 2계층으로 결합해 이 문제를 해결한다.

이 장에서는 프로세스 주소 공간에서 메모리를 확보하는 `brk`/`sbrk`와 `mmap` 시스템 콜, 유저 공간 할당기의 내부 구조와 단편화, `fork()`를 가볍게 만드는 **Copy-on-Write(COW)**, 그리고 메모리가 바닥났을 때 커널이 개입하는 **OOM(Out-Of-Memory) Killer**까지 한 흐름으로 살펴본다.

---

## 12.1 `brk`/`sbrk`와 `mmap`: 커널에서 메모리 받기

프로세스의 가상 주소 공간에서 동적 메모리를 커널에 요청하는 대표적인 경로는 두 가지다.

1. **`brk()` / `sbrk()`**: 힙 영역의 끝 주소인 *program break*를 위아래로 이동시킨다.
2. **`mmap()`**: 주소 공간의 매핑 영역(`mmap` segment)에 새로운 가상 메모리 영역(`vm_area_struct`, VMA)을 생성한다.

```text
높은 주소 (64비트 유저 공간)
+----------------------------------+
| Stack (아래로 성장)               |
+----------------------------------+
|                ↓                 |
|  Memory Mapping Segment (mmap)   |  <-- 공유 라이브러리, 익명 매핑, 파일 매핑
|                ↑                 |
+----------------------------------+
| Heap (brk / sbrk로 위로 성장)     |  <-- program break
+----------------------------------+
| BSS / Data / Text                |
+----------------------------------+
낮은 주소
```

### 두 방식의 차이

| 항목 | `brk` / `sbrk` | `mmap` (`MAP_ANONYMOUS`) |
| --- | --- | --- |
| 할당 위치 | 연속된 힙 영역의 끝 | 임의의 빈 가상 주소 영역(VMA) |
| 반환 유연성 | 끝부분(`program break`)이 비어야 반환 가능 | `munmap()`으로 중간 영역도 즉시 OS 반환 가능 |
| 0 초기화 보장 | 커널이 새로 늘린 페이지는 0으로 초기화 | 커널이 할당 시점에 0으로 초기화(보안상 필수) |
| 시스템 콜/TLB 비용 | 상대적으로 작음(기존 매핑 확장) | 페이지 단위 VMA 생성/삭제 및 TLB shootdown 비용 |
| 주 사용처 | 작은 크기의 빈번한 할당 | 큰 버퍼(glibc 기본 임계값 128KB 이상), 파일 매핑 |

> **참고**: `sbrk(0)`는 glibc에서 현재 힙의 끝 주소를 확인하는 데 쓰이지만, 멀티스레드 환경에서 애플리케이션이 직접 `sbrk()`를 호출해 `malloc()`과 섞어 쓰면 힙 관리가 깨질 수 있다. 실무에서는 할당기 내부가 아니라면 `malloc()` 또는 `mmap()`을 사용해야 한다.

### 실습 1: `sbrk()`와 `mmap()` 익명 매핑 비교

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>

int main(void) {
    // 1. sbrk로 program break 이동 확인
    void *brk_before = sbrk(0);
    if (sbrk(4096) == (void *)-1) {
        perror("sbrk");
        return 1;
    }
    void *brk_after = sbrk(0);
    printf("[sbrk] before=%p, after=%p (delta=%ld bytes)\n",
           brk_before, brk_after, (char *)brk_after - (char *)brk_before);

    // 2. mmap으로 익명(anonymous) 메모리 1MB 매핑
    size_t len = 1024 * 1024;
    char *region = mmap(NULL, len, PROT_READ | PROT_WRITE,
                        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (region == MAP_FAILED) {
        perror("mmap");
        return 1;
    }
    // 실제 쓰기를 수행해야 물리 페이지가 할당됨 (Demand Paging)
    memset(region, 'A', 4096);
    printf("[mmap] mapped at=%p, first byte=%c\n", (void *)region, region[0]);

    if (munmap(region, len) == -1) {
        perror("munmap");
        return 1;
    }
    return 0;
}
```

컴파일 및 실행 결과 예시는 다음과 같다.

```bash
gcc -Wall -O2 -o brk_mmap brk_mmap.c
./brk_mmap
```

```text
[sbrk] before=0x55b8a4200000, after=0x55b8a4201000 (delta=4096 bytes)
[mmap] mapped at=0x7f3c1e800000, first byte=A
```

핵심은 `mmap()` 호출 직후에는 커널이 VMA 메타데이터만 만들고 물리 프레임은 할당하지 않는다는 점이다. `memset()`으로 해당 페이지에 처음 접근할 때 **마이너 페이지 폴트(minor page fault)**가 발생하며 실제 물리 페이지가 연결된다(지연 할당, demand paging).

---

## 12.2 유저 공간 메모리 할당기(Allocator)의 원리

`malloc()`/`free()`를 구현하는 유저 공간 할당기는 커널로부터 큰 메모리 덩어리를 받아와, 이를 잘게 쪼개고 합치며(coalescing) 애플리케이션에 빌려준다.

### 핵심 설계 요소

1. **청크 헤더(Chunk Header)**: 할당된 블록 바로 앞에 크기, 사용 여부 플래그 등의 메타데이터를 둔다.
2. **가용 리스트(Free List)**:
   - *Implicit Free List*: 모든 블록을 순회하며 빈 블록을 찾음(단순하지만 느림).
   - *Explicit Free List*: 빈 블록들끼리 이중 연결 리스트로 연결해 탐색 시간을 단축.
   - *Segregated Free List*: 크기 구간(bin)별로 리스트를 분리해 `O(1)`에 가깝게 할당(glibc `ptmalloc2`, `jemalloc`, `tcmalloc`의 기반).
3. **병합(Coalescing)과 분할(Splitting)**: `free()` 시 인접한 빈 블록을 합쳐 외부 단편화를 줄이고, 큰 빈 블록을 요청 크기에 맞게 분할해 내부 단편화를 줄인다.
4. **스레드 확장성**: 단일 전역 힙 락은 멀티코어에서 병목이 된다. `ptmalloc2`는 여러 개의 **arena**와 **tcache(thread-local cache)**를 두어 락 경합을 줄인다.

### 내부 단편화 vs 외부 단편화

| 구분 | 원인 | 예시 | 완화 전략 |
| --- | --- | --- | --- |
| 내부 단편화(Internal) | 정렬(8/16바이트) 또는 고정 크기 슬랩/버디 때문에 요청보다 크게 할당 | 17바이트 요청에 32바이트 블록 제공 | 세밀한 크기 클래스, 슬랩 할당기 |
| 외부 단편화(External) | 총 빈 공간은 충분하지만 연속된 공간이 부족 | `[사용][빈 16B][사용][빈 16B]`에서 32B 요청 실패 | 인접 블록 병합, `mmap` 분리, 세그리게이트 빈 |

> **주의**: `free(ptr)`을 호출해도 할당기가 즉시 `munmap()`이나 `sbrk(-n)`을 호출하지는 않는 경우가 많다. 재사용을 위해 힙/tcache에 캐싱하므로, 프로세스의 RSS(Resident Set Size)가 곧바로 줄지 않더라도 반드시 메모리 누수인 것은 아니다.

### glibc `malloc()` 동작 규칙(요약)

- **작은 할당(보통 < 128KB)**: 현재 스레드의 `tcache` → `fastbin` → `smallbin`/`unsorted bin`/`largebin` → `top chunk(brk)` 순으로 처리한다.
- **큰 할당(기본 임계값 128KB, 동적 튜닝 가능)**: `mmap(MAP_ANONYMOUS)`로 별도 VMA를 할당하고, `free()` 시 `munmap()`으로 즉시 OS에 반환한다.
- `M_MMAP_THRESHOLD`를 초과한 할당을 해제하면 glibc는 이후 임계값을 동적으로 높여 반복적인 `mmap`/`munmap` 비용을 피한다.

---

## 12.3 파일 기반 `mmap()`과 공유 메모리

`mmap()`의 또 다른 강력한 용도는 파일을 가상 주소 공간에 직접 매핑하는 것이다. `read()`/`write()`가 커널 페이지 캐시와 유저 버퍼 사이에서 데이터를 복사(copy)하는 반면, `mmap()`은 프로세스의 페이지 테이블을 페이지 캐시에 직접 연결해 불필요한 복사를 줄인다.

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <file>\n", argv[0]);
        return 1;
    }

    int fd = open(argv[1], O_RDONLY);
    if (fd == -1) {
        perror("open");
        return 1;
    }

    struct stat st;
    if (fstat(fd, &st) == -1) {
        perror("fstat");
        close(fd);
        return 1;
    }
    if (st.st_size == 0) {
        fprintf(stderr, "empty file\n");
        close(fd);
        return 0;
    }

    char *data = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
    close(fd); // 매핑 이후에는 fd를 닫아도 매핑은 유지됨
    if (data == MAP_FAILED) {
        perror("mmap");
        return 1;
    }

    // 예: 파일의 줄 수 계산
    size_t lines = 0;
    for (off_t i = 0; i < st.st_size; i++) {
        if (data[i] == '\n') lines++;
    }
    printf("size=%ld bytes, lines=%zu\n", (long)st.st_size, lines);

    munmap(data, st.st_size);
    return 0;
}
```

### `MAP_SHARED` vs `MAP_PRIVATE`

- **`MAP_SHARED`**: 매핑에 쓴 내용이 다른 프로세스에도 보이며, 파일 매핑인 경우 수정 사항이 페이지 캐시를 거쳐 디스크 파일에 반영된다(`msync()`로 강제 동기화 가능).
- **`MAP_PRIVATE`**: 쓰기 시 **Copy-on-Write**로 사적 복사본이 생성되어 원본 파일이나 다른 프로세스에 영향을 주지 않는다. 실행 파일의 코드/데이터 세그먼트가 이 방식으로 매핑된다.

> **함정(Pitfall)**: 매핑된 파일이 다른 프로세스에 의해 잘려(`ftruncate`) 크기가 줄어든 뒤, 줄어든 영역을 포인터로 읽으면 `SIGBUS` 시그널로 프로세스가 종료된다. 크기가 자주 변하는 파일에 `mmap()`을 쓸 때는 동기화 프로토콜이 필요하다.

---

## 12.4 Copy-on-Write(COW)의 동작 원리

`fork()`는 부모 프로세스의 주소 공간을 자식에게 복제해야 하지만, 만약 4GB 메모리를 쓰는 프로세스가 `fork()` 직후 `exec()`를 호출한다면 4GB를 모두 복사하는 것은 엄청난 낭비다. 리눅스를 포함한 현대 OS는 **Copy-on-Write(쓰기 시 복사)**로 이 문제를 해결한다.

```mermaid
sequenceDiagram
    participant Parent as 부모 프로세스
    participant Kernel as 커널 (페이지 테이블/MM)
    participant Child as 자식 프로세스

    Parent->>Kernel: fork() 호출
    Kernel-->>Child: 동일 물리 페이지 공유 (PTE를 Read-Only로 표시, refcount=2)
    Note over Parent,Child: 읽기만 하는 동안 복사 없음 (0 bytes copied)
    Child->>Kernel: 공유 페이지에 쓰기 시도 -> Protection Page Fault!
    Kernel->>Kernel: 새 물리 페이지 할당 및 내용 복사
    Kernel-->>Child: 자식 PTE만 새 페이지 + Read/Write로 갱신 (refcount 감소)
    Child->>Child: 쓰기 명령 재실행 (성공)
```

### COW가 실패하거나 비용이 커지는 경우

- **Redis `BGSAVE` 스냅샷**: 부모가 RDB 스냅샷을 뜨기 위해 `fork()`한 뒤, 대량의 쓰기 트래픽이 몰리면 수정되는 페이지마다 페이지 폴트 + 4KB 복사가 일어나 메모리 사용량이 최대 2배 가까이 늘어날 수 있다.
- **Transparent Huge Pages(THP)**: 2MB 대형 페이지에서 단 1바이트만 수정해도 2MB 전체를 복사해야 하므로 COW 지연이 급증한다. 데이터베이스 워크로드에서 THP 비활성화(`never`)를 권장하는 주된 이유다.

### 실습 2: `fork()` 직후 COW 확인 (`minflt` 측정)

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/resource.h>
#include <sys/wait.h>
#include <unistd.h>

static void print_minflt(const char *tag) {
    struct rusage ru;
    getrusage(RUSAGE_SELF, &ru);
    printf("[%s] minor page faults = %ld\n", tag, ru.ru_minflt);
}

int main(void) {
    const size_t size = 16 * 1024 * 1024; // 16MB
    char *buf = malloc(size);
    if (!buf) {
        perror("malloc");
        return 1;
    }
    memset(buf, 1, size); // 부모에서 모든 페이지 할당 (demand paging 완료)
    print_minflt("parent after touch");

    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        print_minflt("child before write");
        // 읽기만 수행
        volatile unsigned char sum = 0;
        for (size_t i = 0; i < size; i += 4096) sum += buf[i];
        print_minflt("child after read-only");
        // 모든 페이지에 쓰기 -> COW 발생!
        for (size_t i = 0; i < size; i += 4096) buf[i] = 2;
        print_minflt("child after write (COW)");
        free(buf);
        _exit(0);
    }

    waitpid(pid, NULL, 0);
    free(buf);
    return 0;
}
```

실행 결과 예시(4KB 페이지 기준 16MB = 4,096페이지):

```text
[parent after touch] minor page faults = 4215
[child before write] minor page faults = 2
[child after read-only] minor page faults = 2
[child after write (COW)] minor page faults = 4100
```

자식 프로세스가 읽기만 할 때는 마이너 페이지 폴트가 거의 늘지 않다가, 각 페이지에 1바이트씩 쓰는 순간 정확히 약 4,096번의 COW 페이지 폴트가 발생함을 확인할 수 있다.

---

## 12.5 메모리 오버커밋과 OOM Killer

리눅스는 기본적으로 **메모리 오버커밋(overcommit)**을 허용한다. `malloc()`으로 2GB를 요청해도 당장 쓰지 않으면 커널은 "일단 가상 주소만 주고 성공을 반환"한다. 이는 `fork()`나 성긴(sparse) 배열에는 매우 효율적이지만, 모든 프로세스가 실제로 할당된 메모리를 쓰기 시작하면 물리 메모리 + 스왑이 고갈될 수 있다.

### `/proc/sys/vm/overcommit_memory` 모드

| 값 | 모드 | 동작 |
| --- | --- | --- |
| `0` | Heuristic (기본값) | 커널이 경험적 규칙으로 과도한 요청만 거부하고 대부분 허용 |
| `1` | Always | 물리 메모리 크기를 무시하고 거의 모든 할당 요청 허용(Redis 등 권장 시 주의) |
| `2` | Never | `swap + RAM * overcommit_ratio/100`을 넘으면 `malloc`/`mmap`이 즉시 `ENOMEM` 반환 |

### OOM Killer의 희생자 선정 기준

물리 메모리와 스왑이 모두 부족해 페이지 할당이 실패하면 커널의 **OOM Killer**가 깨어나 희생자(victim) 프로세스를 하나 골라 `SIGKILL`을 보낸다.

- 각 프로세스의 점수(`oom_score`, `/proc/<pid>/oom_score`)는 메모리 사용량 비율과 **`oom_score_adj`**(`/proc/<pid>/oom_score_adj`, 범위 `-1000` ~ `1000`)를 조합해 계산된다.
- `-1000`을 설정하면 OOM Killer의 대상에서 사실상 제외된다(예: `sshd` 같은 핵심 데몬).
- 컨테이너 환경(cgroup v2 `memory.max`)에서는 호스트 전체가 아니라 해당 cgroup 내부에서 메모리를 가장 많이 쓰는 프로세스가 종료된다.

```bash
# 특정 프로세스의 OOM 점수와 조정값 확인
cat /proc/$$/oom_score
cat /proc/$$/oom_score_adj

# 커널 로그에서 OOM 발생 이력 확인
dmesg -T | grep -i "killed process"
```

---

## 12.6 실무 베스트 프랙티스와 흔한 함정

1. **대량 작은 객체 할당은 풀링/아레나로**: 초당 수백만 번 `malloc`/`free`가 일어나면 단편화와 캐시 미스가 커진다. 고정 크기 슬랩/풀이나 아레나 할당기를 검토한다.
2. **메모리 매핑 크기 변화 주의**: 파일 `mmap`은 매핑 후 `fd`를 닫아도 유효하지만, 파일 크기가 줄어든 뒤 접근하면 `SIGBUS`가 발생한다.
3. **COW 환경의 THP/포크 점검**: 메모리 사용량이 큰 프로세스가 자주 `fork()`한다면 `smaps_rollup`과 `minflt`로 COW 비용을 계측한다.
4. **`MAP_POPULATE`와 지연 할당**: 실시간 지연이 중요한 서버는 기동 시 `MAP_POPULATE` 또는 `mlock()`으로 페이지 폴트 지연을 초기화 단계로 당겨올 수 있다.

---

## 요약

- **`brk`/`sbrk`**는 연속된 힙 끝을 이동시키고, **`mmap`**은 임의의 가상 주소 공간에 익명 메모리 또는 파일을 매핑한다.
- 유저 공간 메모리 할당기(`malloc`)는 커널 매핑을 받아 청크 헤더, 가용 리스트, 병합/분할, 스레드 로컬 캐시로 단편화와 락 경합을 줄인다.
- **Copy-on-Write(COW)**는 `fork()` 직후 부모/자식이 물리 페이지를 읽기 전용으로 공유하다가 쓰기 폴트가 날 때만 복사해 성능을 극대화한다.
- 리눅스의 **오버커밋** 정책 아래 물리 메모리가 고갈되면 **OOM Killer**가 `oom_score`와 `oom_score_adj`를 기준으로 프로세스를 종료한다.

---

## 연습문제

1. `brk_mmap.c`를 수정해 `mmap()`으로 64MB를 매핑한 뒤, 쓰기 전후로 `getrusage()`의 `ru_minflt`와 `/proc/self/status`의 `VmSize`, `VmRSS`가 어떻게 달라지는지 비교해 보자.
2. `mmap(MAP_SHARED)`로 4KB 파일을 매핑하고 한 프로세스가 문자열을 수정할 때, 다른 프로세스가 `MAP_SHARED`와 `MAP_PRIVATE`로 각각 읽었을 때의 차이를 실험해 보자.
3. 2개 이상의 워커가 동시에 큰 메모리를 `fork()` 후 수정하는 프로그램을 작성하고, `minflt` 증가량으로 COW 페이지 복사가 언제 발생하는지 확인해 보자.
4. `/proc/sys/vm/overcommit_memory`를 `0`과 `2`로 설정했을 때, 시스템 메모리를 초과하는 `malloc()` 호출의 반환값이 어떻게 달라지는지 개념적으로 설명하고(실제 운영 서버에서는 변경하지 말 것), `oom_score_adj`를 `-1000`으로 설정해야 하는 서비스 예시를 2가지 들어 보자.

---

[◀ 이전: 11장. 페이징, TLB와 페이지 교체 알고리즘](ch11-페이징_TLB와페이지교체알고리즘.md) | [📖 목차](00-목차.md) | [다음: 13장. 파일 시스템 구조와 VFS, inode ▶](ch13-파일시스템구조와VFS_inode.md)
