# 14장. 저수준 파일 I/O와 페이지 캐시

[◀ 이전: 13장. 파일 시스템 구조와 VFS, inode](ch13-파일시스템구조와VFS_inode.md) | [📖 목차](00-목차.md) | [다음: 15장. 저장 장치 I/O 스케줄링과 fsync, 저널링 ▶](ch15-저장장치IO스케줄링과fsync_저널링.md)

---

`read()`와 `write()`가 호출될 때마다 SSD나 HDD까지 직접 다녀온다면 컴퓨터는 믿을 수 없을 만큼 느려질 것이다. 리눅스 커널은 RAM의 유휴 공간을 **페이지 캐시(Page Cache)**로 활용해 파일 데이터를 캐싱한다.

이 장에서는 POSIX 저수준 파일 I/O(`open`, `read`, `write`, `lseek`, `pread`/`pwrite`)와 C 표준 라이브러리 버퍼드 I/O(`stdio`)의 계층 차이, 커널 페이지 캐시와 write-back 메커니즘, 그리고 데이터베이스 엔진이 페이지 캐시를 우회하기 위해 사용하는 **`O_DIRECT`** 및 **`sendfile()`**을 살펴본다.

---

## 14.1 POSIX 저수준 I/O vs `stdio` 버퍼드 I/O

애플리케이션에서 파일을 읽고 쓰는 경로에는 크게 두 계층이 있다.

```text
+-----------------------------------+
| 애플리케이션                       |
+-----------------------------------+
| C 표준 라이브러리 (stdio: FILE *)  |  <-- 유저 공간 버퍼 (기본 4KB/8KB)
| fopen / fread / fwrite / fprintf  |      시스템 콜 횟수 감소
+-----------------------------------+
| POSIX 시스템 콜 (fd: int)          |  <-- 유저 ↔ 커널 모드 전환 경계
| open / read / write / lseek       |
+-----------------------------------+
| 커널 VFS + Page Cache (RAM)       |  <-- 커널 공간 캐시 (4KB 페이지 단위)
+-----------------------------------+
| 파일 시스템 / 블록 디바이스 / SSD  |
+-----------------------------------+
```

| 비교 | `stdio` (`fopen`, `fread`, `fwrite`) | POSIX 저수준 (`open`, `read`, `write`) |
| --- | --- | --- |
| 핸들 | `FILE *` 구조체(유저 버퍼 포함) | 정수 파일 디스크립터(`fd`) |
| 버퍼링 | 유저 공간에서 자동 버퍼링 | 없음(바로 커널로 진입) |
| 시스템 콜 빈도 | 작게 여러 번 호출해도 모아 보냄 | 호출마다 1회 시스템 콜 |
| 세밀한 제어 | `O_DIRECT`, `O_SYNC`, `epoll` 등과 결합 불편 | 모든 커널 플래그 직접 제어 가능 |

---

## 14.2 `open`, `read`, `write`의 올바른 사용 패턴

저수준 시스템 콜을 다룰 때 초보자가 가장 자주 겪는 실수는 **`read()`/`write()`가 요청한 바이트 수만큼 한 번에 처리된다고 가정하는 것**이다. 파이프, 소켓, 시그널 인터럽트(`EINTR`), 또는 파일 끝 근처에서는 **부분 읽기/쓰기(short read / short write)**가 정상적으로 발생한다.

### 안전한 전체 쓰기(`write_all`) 패턴

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

static ssize_t write_all(int fd, const void *buf, size_t count) {
    const unsigned char *p = buf;
    size_t written = 0;

    while (written < count) {
        ssize_t n = write(fd, p + written, count - written);
        if (n == -1) {
            if (errno == EINTR) continue; // 시그널에 의한 중단 -> 재시도
            return -1;
        }
        written += (size_t)n;
    }
    return (ssize_t)written;
}

int main(void) {
    int fd = open("sample.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        perror("open");
        return 1;
    }

    const char *msg = "hello page cache!\n";
    if (write_all(fd, msg, strlen(msg)) == -1) {
        perror("write_all");
        close(fd);
        return 1;
    }

    close(fd);
    return 0;
}
```

### 멀티스레드 환경에서 `lseek` + `read` 대신 `pread`/`pwrite`

두 스레드가 같은 `fd`에 대해 `lseek()` 후 `read()`를 호출하면, 두 호출 사이에 다른 스레드가 파일 오프셋(`f_pos`)을 바꿔 버리는 **경쟁 조건(race condition)**이 발생한다. **`pread()`와 `pwrite()`**는 오프셋을 인자로 직접 받아 파일 오프셋을 변경하지 않으면서 원자적으로 읽고 쓴다.

```c
ssize_t n = pread(fd, buf, 4096, 8192); // 오프셋 8192에서 4KB 읽기 (f_pos 불변)
```

---

## 14.3 커널 페이지 캐시(Page Cache)의 동작

일반적인 `open()`(즉 `O_DIRECT` 없는 buffered I/O)에서는 모든 읽기와 쓰기가 커널의 **페이지 캐시**를 거친다.

1. **읽기(Read Hit / Miss)**:
   - 원하는 파일 페이지가 캐시에 있으면 디스크를 건드리지 않고 메모리에서 유저 버퍼로 복사한다(캐시 히트).
   - 없으면 디스크에서 읽어와 캐시에 올린 뒤 복사한다(캐시 미스). 순차 읽기 패턴을 감지하면 커널이 **read-ahead(선읽기)**로 뒤쪽 페이지를 미리 가져온다.
2. **쓰기(Write-Back)**:
   - `write()`는 데이터를 페이지 캐시에 복사하고 해당 페이지를 **dirty**로 표시한 뒤 **즉시 반환**한다.
   - 실제 디스크 기록은 커널의 백그라운드 스레드(`flush`/writeback)가 주기적으로 또는 dirty 비율이 임계치를 넘었을 때 비동기로 수행한다.

### Linux writeback 튜닝 파라미터 (`/proc/sys/vm/`)

| 파라미터 | 의미 |
| --- | --- |
| `dirty_background_ratio` | 전체 가용 메모리의 몇 %가 dirty일 때 백그라운드 flush를 시작할지 |
| `dirty_ratio` | 이 비율을 넘으면 `write()`를 호출한 프로세스 자체가 **블록(throttle)**되며 직접 flush 수행 |
| `dirty_expire_centisecs` | dirty 페이지가 이 시간(기본 30초, 단위 1/100초)을 넘기면 flush 대상이 됨 |

> **실무 장애 포인트**: `dirty_ratio`가 너무 크면 평소에는 `write()`가 빠르지만, 임계치에 닿는 순간 수 GB의 dirty 페이지가 한꺼번에 SSD로 쏟아지며 애플리케이션의 p99 지연이 수 초 이상 튀는 *writeback stall*이 발생할 수 있다.

---

## 14.4 `O_DIRECT`, `O_SYNC`, `posix_fadvise`

### `O_DIRECT`: 페이지 캐시 우회

PostgreSQL(일부 모드), MySQL InnoDB, RocksDB 같은 데이터베이스는 자체 버퍼 풀을 관리한다. 여기에 OS 페이지 캐시까지 겹치면 같은 데이터가 메모리에 두 번 올라가는 **이중 캐싱(double buffering)**이 발생한다. `O_DIRECT` 플래그로 파일을 열면 페이지 캐시를 우회하고 유저 버퍼와 블록 디바이스 사이에서 직접 DMA 전송을 수행한다.

단, `O_DIRECT`에는 엄격한 **정렬(alignment) 제약**이 따른다.

- 유저 버퍼의 시작 주소
- 파일 오프셋
- 읽기/쓰기 길이

위 세 값이 보통 파일 시스템/디바이스의 논리 섹터 크기(512바이트 또는 4096바이트)의 배수여야 한다. 지키지 않으면 `EINVAL` 에러로 실패한다.

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

int main(void) {
    const size_t align = 4096;
    const size_t size = 4096;
    void *buf = NULL;

    // 4096바이트 경계로 정렬된 버퍼 할당
    if (posix_memalign(&buf, align, size) != 0) {
        perror("posix_memalign");
        return 1;
    }
    memset(buf, 'D', size);

    int fd = open("direct.dat", O_WRONLY | O_CREAT | O_TRUNC | O_DIRECT, 0644);
    if (fd == -1) {
        perror("open(O_DIRECT)");
        free(buf);
        return 1;
    }

    ssize_t n = write(fd, buf, size);
    if (n == -1) {
        perror("write(O_DIRECT)");
    } else {
        printf("O_DIRECT wrote %zd bytes\n", n);
    }

    close(fd);
    free(buf);
    return 0;
}
```

> **주의**: `tmpfs`처럼 디스크가 없는 메모리 파일 시스템에서는 `O_DIRECT`가 `EINVAL`로 실패할 수 있다.

### `O_SYNC` vs `O_DSYNC`

- **`O_SYNC`**: 모든 `write()`가 데이터와 **모든 메타데이터**를 디스크에 기록할 때까지 반환하지 않는다.
- **`O_DSYNC`**: 데이터와 **데이터를 읽는 데 필수적인 메타데이터**(예: 파일 크기)만 보장해 `O_SYNC`보다 약간 빠르다.

### `posix_fadvise`: 커널에 접근 패턴 힌트 주기

- `POSIX_FADV_SEQUENTIAL`: 순차 읽기를 적극 선읽기(read-ahead)하라.
- `POSIX_FADV_RANDOM`: 선읽기를 끄라(랜덤 I/O 낭비 방지).
- `POSIX_FADV_DONTNEED`: 이미 다 읽은 로그/백업 파일 페이지를 페이지 캐시에서 비워 다른 워크로드의 캐시가 밀려나지 않게 하라.

---

## 14.5 Zero-Copy I/O: `sendfile()`

웹 서버가 정적 파일을 클라이언트에 보낼 때 `read()` + `write()`를 사용하면 데이터가 다음 4단계를 거친다.

```text
[일반 read + write: 4회 복사, 4회 컨텍스트 스위치]
디스크 --(DMA)--> 커널 페이지 캐시 --(CPU)--> 유저 버퍼 --(CPU)--> 소켓 버퍼 --(DMA)--> NIC

[sendfile: CPU 복사 제거]
디스크 --(DMA)--> 커널 페이지 캐시 --(SG-DMA / 커널 내 참조)--> NIC
```

`sendfile(out_fd, in_fd, &offset, count)`를 사용하면 유저 공간 버퍼로 복사하지 않고 커널 내부에서 바로 전송하므로 CPU 사용량과 메모리 대역폭을 크게 아낄 수 있다.

### `sendfile()` 최소 예제

```c
#include <fcntl.h>
#include <stdio.h>
#include <sys/sendfile.h>
#include <sys/stat.h>
#include <unistd.h>

int copy_with_sendfile(const char *src, const char *dst) {
    int in_fd = open(src, O_RDONLY);
    if (in_fd == -1) return -1;

    struct stat st;
    if (fstat(in_fd, &st) == -1) {
        close(in_fd);
        return -1;
    }

    int out_fd = open(dst, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (out_fd == -1) {
        close(in_fd);
        return -1;
    }

    off_t offset = 0;
    while (offset < st.st_size) {
        ssize_t n = sendfile(out_fd, in_fd, &offset,
                             (size_t)(st.st_size - offset));
        if (n <= 0) {
            close(in_fd);
            close(out_fd);
            return -1;
        }
    }

    close(in_fd);
    close(out_fd);
    return 0;
}
```

> **참고**: 리눅스에서는 `sendfile()`이 일반 파일 → 소켓 전송뿐 아니라 파일 → 파일 복사에도 동작한다(일부 다른 유닉스에서는 소켓 대상만 지원). 파일 → 파일 복사 시에는 `copy_file_range()`도 활용할 수 있다.

---

## 14.6 실무 베스트 프랙티스와 흔한 함정

1. **캐시 워밍/오염 주의**: 대용량 배치 백업이 페이지 캐시를 휩쓸면 운영 DB의 캐시 히트율이 급락한다. `POSIX_FADV_DONTNEED`나 cgroup v2 메모리 격리를 고려한다.
2. **성능 측정 시 캐시 구분**: 디스크 성능을 측정할 때 첫 번째 실행(cold cache)과 두 번째 실행(warm cache)의 결과가 수십~수백 배 다를 수 있다. 테스트 전후로 캐시 상태를 통제한다.
3. **`close()` 반환값도 확인**: write-back 오류는 `write()`가 아니라 뒤이은 `fsync()`나 `close()`에서 보고될 수 있다.

---

## 요약

- 애플리케이션 파일 I/O는 `stdio` 유저 버퍼 → POSIX 시스템 콜 → 커널 **페이지 캐시** → 파일 시스템/디바이스 계층으로 흐른다.
- 저수준 `read()`/`write()`는 부분 처리와 `EINTR`을 고려해야 하며, 멀티스레드에서는 `pread()`/`pwrite()`를 사용한다.
- 페이지 캐시는 **write-back**으로 쓰기를 빠르게 처리하지만, 지속성 보장을 위해서는 다음 장의 `fsync()`가 필수다.
- `O_DIRECT`는 자체 버퍼 풀을 쓰는 DB 등에서 이중 캐싱을 피할 때 사용하며, 버퍼·오프셋·크기의 정렬 제약을 반드시 지켜야 한다.

---

## 연습문제

1. 100MB 파일을 `read()` 버퍼 크기 `1B`, `4KB`, `64KB`, `1MB`로 각각 읽어 소요 시간을 측정하고, 버퍼 크기가 시스템 콜 횟수와 성능에 미치는 영향을 정리해 보자.
2. 같은 파일에 대해 여러 스레드가 `lseek()+read()`를 수행할 때와 `pread()`를 수행할 때 데이터가 섞이는지 여부를 실험해 보자.
3. `O_DIRECT` 테스트 코드에서 `malloc()`으로 할당한 비정렬 버퍼나 `size = 500`을 넘겼을 때 반환되는 `errno`를 확인해 보자.
4. `free -h`의 `buff/cache` 항목이 파일 대량 읽기 전후로 어떻게 변하는지 관찰하고, 리눅스에서 "여유 메모리(`free`)가 적은데도 정상"인 이유를 설명해 보자.

---

[◀ 이전: 13장. 파일 시스템 구조와 VFS, inode](ch13-파일시스템구조와VFS_inode.md) | [📖 목차](00-목차.md) | [다음: 15장. 저장 장치 I/O 스케줄링과 fsync, 저널링 ▶](ch15-저장장치IO스케줄링과fsync_저널링.md)
