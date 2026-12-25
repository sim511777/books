# 15장. 저장 장치 I/O 스케줄링과 fsync, 저널링

[◀ 이전: 14장. 저수준 파일 I/O와 페이지 캐시](ch14-저수준파일IO와페이지캐시.md) | [📖 목차](00-목차.md) | [다음: 16장. 시그널과 비동기 이벤트 처리 ▶](ch16-시그널과비동기이벤트처리.md)

---

`write()`가 성공했다고 해서 데이터가 디스크에 안전하게 저장된 것은 아니다. 14장에서 본 것처럼 `write()`는 커널 페이지 캐시에 복사만 하고 반환할 수 있으며, 설령 디스크에 보냈더라도 SSD 내부 DRAM 캐시에 머물다가 정전으로 날아갈 수 있다.

이 장에서는 HDD에서 NVMe SSD로 진화하며 바뀐 **리눅스 블록 I/O 스케줄링(`blk-mq`)**, 데이터의 내구성(durability)을 보장하는 **`fsync()`/`fdatasync()`**, 정전 후에도 파일 시스템을 일관되게 복구하는 **저널링(ext4 journaling)**, 그리고 현대 고성능 비동기 I/O 인터페이스인 **`io_uring`**의 개요를 다룬다.

---

## 15.1 HDD vs SSD/NVMe와 블록 I/O 스케줄러

과거 HDD는 기계식 헤더가 트랙을 이동하는 탐색 시간(seek time)이 성능의 대부분을 차지했다. 따라서 커널 I/O 스케줄러는 요청을 정렬하고 병합해 헤더 이동 거리를 줄이는 데 집중했다.

반면 NVMe SSD는 기계적 탐색 비용이 없고 수만 개의 병렬 큐를 지원한다. 리눅스 커널은 이를 위해 멀티큐 블록 계층인 **`blk-mq`(Multi-Queue Block I/O Queuing Mechanism)**를 도입했다.

```mermaid
flowchart LR
    CPU0["CPU 0 (Software Queue)"] --> HQ0["Hardware Queue 0"]
    CPU1["CPU 1 (Software Queue)"] --> HQ1["Hardware Queue 1"]
    CPU2["CPU 2 (Software Queue)"] --> HQ2["Hardware Queue 2"]
    HQ0 --> NVME["NVMe SSD (병렬 플래시 채널)"]
    HQ1 --> NVME
    HQ2 --> NVME
```

### 주요 리눅스 I/O 스케줄러

| 스케줄러 | 특징 | 적합한 장치 |
| --- | --- | --- |
| **`none`** | 소프트웨어 정렬/지연 없이 바로 드라이버로 전달 | 고성능 NVMe SSD, 가상화(virtio) |
| **`mq-deadline`** | 읽기/쓰기 별 만료 시간(deadline)을 두어 기아(starvation) 방지 | SATA SSD, 범용 서버, DB |
| **`bfq`** (Budget Fair Queuing) | 프로세스별 대역폭/응답성 공정 분배 | 데스크톱, 인터랙티브 워크로드 |
| **`kyber`** | 읽기/쓰기 지연 목표치에 맞춰 큐 깊이를 동적 조절 | 빠른 SSD/NVMe (지연 민감 환경) |

현재 디바이스의 스케줄러 확인:

```bash
cat /sys/block/nvme0n1/queue/scheduler
# 예: [none] mq-deadline kyber bfq
```

---

## 15.2 `fsync()` vs `fdatasync()`와 내구성 보장

정전이나 커널 패닉에도 사라지지 않는 **내구성(durability)**이 필요하다면 반드시 동기화 시스템 콜을 호출해야 한다.

- **`fsync(fd)`**: 파일의 수정된 **데이터** + **모든 메타데이터**(크기, 수정 시간 mtime/atime, 블록 매핑 등)를 저장 장치의 비휘발성 영역까지 flush한다.
- **`fdatasync(fd)`**: 데이터 + **데이터를 다시 읽는 데 꼭 필요한 메타데이터**(파일 크기 변경 등)만 flush한다. mtime 같은 부가 메타데이터를 건너뛰어 메타데이터 쓰기가 잦은 WAL(Write-Ahead Log)이나 DB에서 `fsync()`보다 빠르다.
- **`sync()`**: 시스템 전체의 모든 dirty 버퍼를 flush하도록 스케줄링한다(일반 애플리케이션에서는 거의 사용하지 않음).

### 안전한 원자적 파일 교체(Atomic Write) 패턴

설정 파일이나 메타데이터 파일을 덮어쓸 때 중간에 정전이 나면 파일이 깨질 수 있다. 실무에서는 다음 4단계 순서를 반드시 지켜야 한다.

1. 같은 디렉터리에 임시 파일(`config.json.tmp`)을 생성해 내용을 모두 쓴다.
2. 임시 파일에 `fsync(tmp_fd)`를 호출해 데이터와 메타데이터를 디스크에 확정한다.
3. `rename("config.json.tmp", "config.json")`으로 원자적으로 교체한다.
4. **디렉터리 FD**를 열어 `fsync(dir_fd)`를 호출해 디렉터리 엔트리 변경까지 디스크에 확정한다!

> **흔한 함정**: 4단계(디렉터리 `fsync`)를 생략하면, 정전 후 재부팅했을 때 `config.json`의 내용이 아니라 **파일 이름 변경 자체가 사라질 수 있다.**

```c
#define _POSIX_C_SOURCE 200809L
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

static int write_file_durable(const char *dir_path,
                              const char *tmp_name,
                              const char *final_name,
                              const char *data) {
    int dir_fd = open(dir_path, O_RDONLY | O_DIRECTORY);
    if (dir_fd == -1) return -1;

    int fd = openat(dir_fd, tmp_name, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        close(dir_fd);
        return -1;
    }

    size_t len = strlen(data);
    size_t written = 0;
    while (written < len) {
        ssize_t n = write(fd, data + written, len - written);
        if (n <= 0) {
            close(fd);
            close(dir_fd);
            return -1;
        }
        written += (size_t)n;
    }

    if (fsync(fd) == -1) {
        close(fd);
        close(dir_fd);
        return -1;
    }
    close(fd);

    if (renameat(dir_fd, tmp_name, dir_fd, final_name) == -1) {
        close(dir_fd);
        return -1;
    }

    // 디렉터리 엔트리 변경 사항까지 내구성 보장
    if (fsync(dir_fd) == -1) {
        close(dir_fd);
        return -1;
    }
    close(dir_fd);
    return 0;
}

int main(void) {
    if (write_file_durable(".", "app.conf.tmp", "app.conf", "port=8080\n") == -1) {
        perror("write_file_durable");
        return 1;
    }
    printf("durable atomic update completed\n");
    return 0;
}
```

---

## 15.3 파일 시스템 저널링 (ext4 Journaling)

디스크에 데이터를 기록하는 작업(예: 파일 확장)은 보통 여러 블록을 수정해야 한다(비트맵 갱신, inode 갱신, 디렉터리 엔트리 갱신, 데이터 블록 쓰기). 이 도중 전원이 꺼지면 파일 시스템 구조가 망가져 과거에는 긴 `fsck` 검사가 필요했다.

**저널링(Journaling)**은 변경 사항을 실제 위치에 반영하기 전에 먼저 **저널(로그)** 영역에 순차적으로 기록해 두고, 완료 표시(commit)가 찍힌 뒤에 본 영역에 적용(checkpoint)한다. 부팅 시 crash가 감지되면 커밋된 트랜잭션만 재실행(replay)하면 되므로 수 초 내에 일관성을 회복한다.

### ext4의 3가지 저널링 모드

| 모드 | 저널에 기록하는 대상 | 특징 |
| --- | --- | --- |
| **`ordered`** (기본값) | 메타데이터만 저널링 (단, 본 데이터 블록을 먼저 쓴 뒤 메타데이터 커밋) | 안전성과 성능의 균형이 가장 좋음 |
| **`journal`** | 메타데이터 + **데이터 모두** 저널링 | 안전성이 가장 높지만 쓰기 증폭으로 느림(이중 쓰기) |
| **`writeback`** | 메타데이터만 저널링 (데이터 쓰기 순서 보장 안 함) | 가장 빠르지만 정전 시 파일에 과거의 쓰레기 데이터가 섞일 수 있음 |

---

## 15.4 차세대 비동기 I/O: `io_uring` 개요

전통적인 `epoll`은 소켓 같은 논블로킹 I/O에는 강력하지만 **일반 파일 I/O**에는 항상 준비됨으로 보고하므로 비동기 파일 I/O에 쓸 수 없다. 리눅스 5.1에 도입된 **`io_uring`**은 유저 공간과 커널 공간이 **공유 메모리 링 버퍼 2개**를 사용해 시스템 콜과 복사 비용을 획기적으로 줄인 통합 비동기 I/O 인터페이스다.

```mermaid
flowchart LR
    App["유저 프로세스"]
    SQ["Submission Queue (SQ): I/O 요청 적재"]
    CQ["Completion Queue (CQ): 완료 결과 수거"]
    Kernel["리눅스 커널 (DMA / Worker Thread)"]

    App -->|"요청 추가"| SQ
    SQ -->|"배치 제출 (io_uring_enter)"| Kernel
    Kernel -->|"완료 이벤트 기록"| CQ
    CQ -->|"결과 읽기 (시스템 콜 불필요)"| App
```

### `io_uring`의 핵심 장점

- **통합 인터페이스**: 파일 읽기/쓰기(`IORING_OP_READ`), `fsync`, 소켓 `accept`/`send`/`recv` 등을 모두 같은 링 버퍼로 처리한다.
- **시스템 콜 최소화**: 여러 I/O 요청을 SQ에 쌓은 뒤 한 번의 `io_uring_enter()`로 제출하고, CQ에서 결과를 읽을 때는 시스템 콜 없이 메모리만 읽는다.
- **고급 모드**: `SQPOLL`(커널 스레드가 SQ를 폴링해 제출 시에도 시스템 콜 제거), 고정 버퍼 등록(`IORING_REGISTER_BUFFERS`).

> **보안 참고**: `io_uring`은 매우 빠른 만큼 커널 공격 표면으로도 자주 언급되어, 일부 클라우드/컨테이너 환경(seccomp 프로파일)에서는 기본 차단하거나 제한적으로 허용한다.

### `io_uring` vs 기존 I/O 모델 비교

| 항목 | 동기 `read`/`write` | `epoll` | POSIX `aio` | `io_uring` |
| --- | --- | --- | --- | --- |
| 일반 디스크 파일 지원 | O (블로킹) | X (항상 준비됨) | 제한적(`O_DIRECT` 등) | **O (완전 비동기)** |
| 소켓/네트워크 지원 | O (블로킹) | **O** | X | **O** |
| 시스템 콜 오버헤드 | 요청당 1회 | 준비 확인 + I/O | 높음 | **배치 제출로 최소화** |
| 공유 링 버퍼 | 없음 | 없음 | 없음 | **SQ / CQ 제공** |

### 저장 장치 I/O 성능 진단 명령어

실무에서 I/O 병목을 확인할 때는 다음 명령어를 조합한다.

```bash
# 1. 블록 장치별 IOPS, 대역폭, 평균 대기 시간(await), 사용률(%util) 확인
iostat -xz 1

# 2. 프로세스별 실제 읽기/쓰기 대역폭 확인
pidstat -d 1

# 3. 간단한 랜덤 읽기 지연/IOPS 벤치마크 (테스트 전용 파일 사용)
fio --name=randread --filename=./fio_test.bin --size=256M \
    --bs=4k --rw=randread --ioengine=libaio --iodepth=32 \
    --direct=1 --runtime=10 --time_based
```

`iostat -xz 1`에서 `%util`이 높지 않더라도 NVMe SSD는 내부 병렬 채널이 매우 많아 **큐 깊이(`avgqu-sz`)와 `await`(특히 쓰기/fsync 꼬리 지연)**를 함께 살펴보는 것이 정확하다.

---

## 15.5 실무 베스트 프랙티스와 흔한 함정

1. **그룹 커밋(Group Commit)**: 트랜잭션마다 `fsync()`를 1회씩 호출하면 NVMe에서도 IOPS가 크게 제한된다. 여러 스레드의 로그를 묶어 한 번의 `fsync()`로 확정하면 처리량이 수 배~수십 배 늘어난다.
2. **디스크 쓰기 캐시 확인**: 일부 저가형 SSD는 정전 보호 커패시터 없이 내부 volatile 캐시를 사용한다. DB 서버에서는 엔터프라이즈급 PLP(Power-Loss Protection) SSD를 사용하는 것이 중요하다.
3. **오래된 HDD 스케줄러 설정 복사 금지**: NVMe 장치에 구형 튜닝 가이드를 따라 무리한 스케줄러/큐 설정을 적용하지 말고 기본값(`none` 또는 `mq-deadline`)과 실제 벤치마크(`fio`)를 기준으로 판단한다.

---

## 요약

- NVMe 시대의 리눅스 블록 계층 **`blk-mq`**는 CPU별 소프트웨어 큐와 하드웨어 병렬 큐를 매핑하며, `none`, `mq-deadline`, `bfq`, `kyber` 스케줄러를 제공한다.
- **`fsync()`**는 데이터와 모든 메타데이터를, **`fdatasync()`**는 데이터와 필수 메타데이터만 디스크에 확정한다. 원자적 파일 교체는 `임시 파일 쓰기 → fsync → rename → 디렉터리 fsync` 순서를 따른다.
- **ext4 저널링**은 기본 `ordered` 모드로 메타데이터 일관성을 유지하며 정전 시 빠른 복구를 보장한다.
- **`io_uring`**은 SQ/CQ 공유 링 버퍼로 파일과 네트워크를 아우르는 고성능 비동기 I/O를 제공한다.

---

## 연습문제

1. `cat /sys/block/*/queue/scheduler`로 현재 시스템의 블록 장치별 I/O 스케줄러를 확인하고, SSD/NVMe와 HDD에서 기본값이 다른 이유를 설명해 보자.
2. 1000회 4KB 쓰기 루프에서 (a) `fsync()` 없음, (b) 매번 `fsync()`, (c) 매번 `fdatasync()`, (d) 100회마다 `fdatasync()`의 실행 시간을 측정해 비교해 보자.
3. `write_file_durable()`에서 4단계(`fsync(dir_fd)`)를 생략했을 때 발생할 수 있는 크래시 시나리오를 서술해 보자.
4. `epoll`이 일반 디스크 파일 I/O에 부적합한 이유와 `io_uring`이 이를 어떻게 해결하는지 SQ/CQ 구조 중심으로 정리해 보자.

---

[◀ 이전: 14장. 저수준 파일 I/O와 페이지 캐시](ch14-저수준파일IO와페이지캐시.md) | [📖 목차](00-목차.md) | [다음: 16장. 시그널과 비동기 이벤트 처리 ▶](ch16-시그널과비동기이벤트처리.md)
