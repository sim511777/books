# 13장. 파일 시스템 구조와 VFS, inode

[◀ 이전: 12장. 메모리 할당기와 mmap, Copy-on-Write](ch12-메모리할당기와mmap_CopyOnWrite.md) | [📖 목차](00-목차.md) | [다음: 14장. 저수준 파일 I/O와 페이지 캐시 ▶](ch14-저수준파일IO와페이지캐시.md)

---

리눅스에서는 디스크에 저장된 일반 파일뿐 아니라 USB의 FAT32, 네트워크의 NFS, 커널 상태를 노출하는 `/proc`, 메모리 기반의 `tmpfs`까지 모두 똑같은 `open()`, `read()`, `write()`, `close()` 시스템 콜로 다룬다. 이것이 가능한 이유는 커널 내부의 **VFS(Virtual File System)** 추상화 계층 덕분이다.

이 장에서는 VFS의 4대 핵심 객체(`superblock`, `inode`, `dentry`, `file`), 디스크 위에서 파일 데이터가 배치되는 방식, 그리고 하드 링크(hard link)와 심볼릭 링크(symbolic link)의 본질적인 차이를 정리한다.

---

## 13.1 VFS(Virtual File System) 아키텍처

VFS는 서로 다른 파일 시스템 구현체들 위에 얹혀 있는 **공통 인터페이스 계층**이다. 시스템 콜이 들어오면 VFS는 파일 시스템 종류를 판별해 해당 드라이버가 등록한 함수 포인터 테이블(`*_operations`)을 호출한다.

```mermaid
flowchart TD
    App["유저 프로세스 (open / read / write / stat)"]
    Syscall["시스템 콜 인터페이스"]
    VFS["VFS (Virtual File System)"]
    EXT4["ext4"]
    XFS["XFS"]
    PROC["procfs / sysfs"]
    NFS["NFS"]
    BLK["블록 디바이스 계층 / 네트워크 계층"]

    App --> Syscall --> VFS
    VFS --> EXT4
    VFS --> XFS
    VFS --> PROC
    VFS --> NFS
    EXT4 --> BLK
    XFS --> BLK
    NFS --> BLK
```

### VFS의 4대 핵심 객체

| 객체 | 역할 | 주요 정보 |
| --- | --- | --- |
| **Superblock** (`struct super_block`) | 마운트된 파일 시스템 전체의 메타데이터 | 블록 크기, 전체/빈 inode 수, 파일 시스템 타입, `s_op` |
| **inode** (`struct inode`) | 파일 하나에 대한 메타데이터(**이름은 없음**) | 파일 타입/권한, 소유자, 크기, 타임스탬프, 하드 링크 수, 데이터 블록 포인터 |
| **dentry** (`struct dentry`) | 디렉터리 엔트리(이름 ↔ inode 매핑 캐시) | 파일명, 부모/자식 dentry, 연결된 `inode` 포인터 (경로 탐색 가속용 `dcache`) |
| **file** (`struct file`) | 프로세스가 **열어 둔** 파일 인스턴스 | 현재 파일 오프셋(`f_pos`), 열기 플래그(`O_RDONLY` 등), `f_op`, `dentry` 포인터 |

> **핵심 직관**: 같은 파일을 두 프로세스가 열면 `inode`와 `dentry`는 하나를 공유하지만, `file` 구조체는 프로세스마다 따로 생긴다. 그래서 두 프로세스가 서로 다른 읽기 위치(`f_pos`)를 유지할 수 있다. 반대로 `fork()` 직후 부모와 자식은 같은 `struct file`을 공유하므로 오프셋도 공유된다.

---

## 13.2 디스크 위의 파일 시스템 레이아웃 (ext4 개념)

전통적인 유닉스/리눅스 파일 시스템(ext2/ext3/ext4 계열)은 디스크 파티션을 여러 **블록 그룹(block group)**으로 나누어 데이터와 메타데이터를 가까이 배치한다(탐색 거리 단축).

```text
+---------------+---------------+---------------+---------------+
| Boot / Super  | Block Group 0 | Block Group 1 | Block Group N |
+---------------+---------------+---------------+---------------+

Block Group 내부:
+-----------+-----------+--------------+--------------+-------------+---------------+
| Superblock| Group     | Data Block   | inode        | inode Table | Data Blocks   |
| (백업본)   | Descr.    | Bitmap       | Bitmap       | (inode 배열) | (실제 내용)    |
+-----------+-----------+--------------+--------------+-------------+---------------+
```

- **Data Block Bitmap / inode Bitmap**: 어느 블록과 어느 inode가 사용 중인지 비트맵으로 빠르게 탐색한다.
- **inode Table**: 고정 크기 inode 레코드들의 배열이다. 파일 시스템을 포맷(`mkfs`)할 때 inode 총량이 정해지므로, 작은 파일이 수백만 개 쌓이면 **디스크 용량이 남아도 inode가 고갈(`No space left on device`)**될 수 있다.
- **Extent 트리 (ext4)**: 과거 ext2/ext3의 직접/간접 블록 포인터 방식 대신 ext4는 **extent**(시작 블록 + 연속 길이)를 사용해 대용량 파일의 메타데이터 오버헤드와 단편화를 크게 줄인다.

### 파일 경로 탐색(Path Resolution) 과정

`/var/log/app.log`를 `open()`할 때 커널은 대략 다음 순서를 거친다.

1. 루트 디렉터리(`/`)의 dentry/inode에서 시작한다.
2. 디렉터리 데이터 블록에서 `"var"` 엔트리를 찾아 inode 번호를 얻고 `var`의 inode를 읽는다.
3. `"log"` → `"app.log"` 순서로 같은 과정을 반복한다.
4. 중간 경로는 **dentry 캐시(dcache)**와 **inode 캐시(icache)**에 저장되므로, 다음번 접근 시 디스크 I/O 없이 메모리에서 바로 찾는다.

---

## 13.3 inode, 디렉터리, 하드 링크 vs 심볼릭 링크

리눅스에서 **디렉터리는 단순히 `(파일 이름, inode 번호)` 쌍의 목록을 담은 특수 파일**이다. 파일의 실제 이름과 소유 정보는 완전히 분리되어 있다.

```text
[디렉터리 엔트리]          [inode Table]           [Data Blocks]
"a.txt"  ---> inode #42 ---> links=2, size=1024 ---> "hello world..."
"b.txt"  ---> inode #42  (하드 링크: 같은 inode)
"s.txt"  ---> inode #99 ---> links=1, type=symlink -> "a.txt" (경로 문자열)
```

### 하드 링크(Hard Link) vs 심볼릭 링크(Symbolic Link)

| 비교 항목 | 하드 링크 (`ln src dst`) | 심볼릭 링크 (`ln -s src dst`) |
| --- | --- | --- |
| inode 번호 | 원본과 **동일** | **별도**의 새 inode |
| 저장 내용 | 디렉터리 엔트리가 같은 inode를 가리킴 | 대상의 **경로 문자열**을 저장 |
| 원본 삭제 시 | 다른 링크가 남아 있으면 데이터 **유지** | 깨진 링크(dangling symlink)가 됨 |
| 다른 파일 시스템 간 링크 | **불가능** (inode 번호는 FS 내부에서만 유효) | **가능** |
| 디렉터리 링크 | 원칙적으로 **금지** (순환 그래프 방지) | **가능** |

파일이 디스크에서 실제로 삭제되어 블록이 회수되는 시점은 두 조건을 **모두** 만족할 때다.

1. inode의 하드 링크 수(`st_nlink`)가 `0`이 됨
2. 해당 파일을 열어 둔 프로세스(열린 파일 디스크립터 수)가 `0`이 됨

> **실무 팁**: 거대한 로그 파일을 `rm app.log`로 지웠는데 `df -h`의 디스크 사용량이 줄지 않는다면, 어떤 프로세스가 아직 그 파일을 열어 두고 있을 가능성이 높다. `lsof +L1`로 링크 수가 0인데도 열려 있는 파일을 찾을 수 있다.

---

## 13.4 실습: `stat()`으로 inode와 링크 정보 확인하기

다음 C 프로그램은 파일의 inode 번호, 링크 수, 파일 타입, 크기, 블록 수를 조회한다. `lstat()`을 사용하면 심볼릭 링크 자체가 아닌 대상 파일로 따라가지 않고 링크 자체의 메타데이터를 확인할 수 있다.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>

static const char *file_type(mode_t mode) {
    if (S_ISREG(mode))  return "regular file";
    if (S_ISDIR(mode))  return "directory";
    if (S_ISLNK(mode))  return "symbolic link";
    if (S_ISFIFO(mode)) return "FIFO/pipe";
    if (S_ISSOCK(mode)) return "socket";
    if (S_ISCHR(mode))  return "char device";
    if (S_ISBLK(mode))  return "block device";
    return "unknown";
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <path>...\n", argv[0]);
        return 1;
    }

    for (int i = 1; i < argc; i++) {
        struct stat st;
        if (lstat(argv[i], &st) == -1) {
            perror(argv[i]);
            continue;
        }
        printf("path   : %s\n", argv[i]);
        printf("  type : %s\n", file_type(st.st_mode));
        printf("  inode: %lu\n", (unsigned long)st.st_ino);
        printf("  links: %lu\n", (unsigned long)st.st_nlink);
        printf("  size : %ld bytes (blocks=%ld)\n",
               (long)st.st_size, (long)st.st_blocks);
    }
    return 0;
}
```

테스트 실행 예시:

```bash
gcc -Wall -O2 -o show_inode show_inode.c
echo "hello VFS" > orig.txt
ln orig.txt hard.txt
ln -s orig.txt soft.txt
./show_inode orig.txt hard.txt soft.txt
```

```text
path   : orig.txt
  type : regular file
  inode: 1348215
  links: 2
  size : 10 bytes (blocks=8)
path   : hard.txt
  type : regular file
  inode: 1348215
  links: 2
  size : 10 bytes (blocks=8)
path   : soft.txt
  type : symbolic link
  inode: 1348216
  links: 1
  size : 8 bytes (blocks=0)
```

`orig.txt`와 `hard.txt`는 동일한 inode(`1348215`)와 링크 수(`2`)를 가지며, `soft.txt`는 별도의 inode(`1348216`)에 `"orig.txt"`라는 8바이트 경로 문자열을 저장한다(ext4는 짧은 심볼릭 링크를 inode 내부에 직접 인라인 저장하므로 `blocks=0`으로 나타날 수 있다).

### 디렉터리 순회 (`opendir` / `readdir`)

```c
#define _POSIX_C_SOURCE 200809L
#include <dirent.h>
#include <stdio.h>

int main(int argc, char *argv[]) {
    const char *path = (argc > 1) ? argv[1] : ".";
    DIR *dir = opendir(path);
    if (!dir) {
        perror("opendir");
        return 1;
    }

    struct dirent *ent;
    while ((ent = readdir(dir)) != NULL) {
        printf("%-12lu %s\n", (unsigned long)ent->d_ino, ent->d_name);
    }
    closedir(dir);
    return 0;
}
```

---

## 13.5 마운트(Mount)와 파일 시스템 네임스페이스

리눅스는 드라이브 문자(`C:`, `D:`)를 쓰지 않고 단일 트리(`/`) 아래에 여러 파일 시스템을 **마운트 포인트(mount point)**로 연결한다.

- `mount /dev/sdb1 /mnt/data`: `/mnt/data` dentry에 새 파일 시스템의 루트 dentry를 덮어씌운다(vfsmount).
- `df -h`: 용량 기준 사용량 확인.
- `df -i`: **inode** 기준 사용량 확인(소형 파일 대량 적재 장애 진단에 필수).

### 자주 쓰이는 실무 진단 명령어

| 명령어 | 확인 내용 | 활용 상황 |
| --- | --- | --- |
| `df -hi` | 블록 용량 + inode 사용량 동시 확인 | "디스크는 남았는데 쓰기 실패(`ENOSPC`)" 진단 |
| `stat <file>` | inode, 링크 수, 접근/수정/변경 시간(`atime`/`mtime`/`ctime`) | 링크 구조 및 메타데이터 변경 추적 |
| `lsof +L1` | 링크 수가 0인데도 프로세스가 열어 둔 삭제된 파일 목록 | `rm` 후에도 `df` 용량이 줄지 않을 때 |
| `findmnt` | 현재 마운트 트리와 파일 시스템 타입, 옵션 확인 | 마운트 옵션(`noatime`, `ro` 등) 점검 |

> **참고**: `atime`(마지막 접근 시간)을 매 읽기마다 디스크에 기록하면 읽기 워크로드가 쓰기를 유발한다. 현대 리눅스 배포판은 대부분 `relatime`(또는 서버 튜닝 시 `noatime`)을 기본으로 사용해 불필요한 메타데이터 쓰기를 줄인다.

> **함정(Pitfall)**: `rename(old, new)` 시스템 콜은 **같은 파일 시스템 안에서는 원자적(atomic)**으로 디렉터리 엔트리만 교체한다. 하지만 다른 마운트 포인트(다른 파일 시스템) 간에는 `EXDEV` 에러로 실패하므로 복사 후 삭제해야 한다.

---

## 요약

- **VFS**는 `superblock`, `inode`, `dentry`, `file` 4가지 객체로 다양한 파일 시스템을 단일 POSIX 인터페이스로 통합한다.
- **inode**에는 파일 이름이 없고 메타데이터와 데이터 블록 위치만 들어 있으며, 디렉터리는 `(이름, inode 번호)` 매핑 목록이다.
- **하드 링크**는 같은 inode를 공유해 링크 수가 0이고 열린 FD도 0일 때 실제 공간이 회수된다. **심볼릭 링크**는 경로 문자열을 담은 별도 inode다.
- 파일 시스템은 용량뿐 아니라 **inode 수**도 유한하므로 `df -h`와 `df -i`를 함께 점검해야 한다.

---

## 연습문제

1. `orig.txt`를 `hard.txt`로 하드 링크하고 `soft.txt`로 심볼릭 링크한 뒤 `orig.txt`를 삭제(`rm`)하고 `hard.txt`, `soft.txt`의 읽기 결과와 `./show_inode` 출력을 비교해 보자.
2. 한 프로세스가 파일을 `open()`한 상태로 유지하는 동안 다른 터미널에서 그 파일을 `rm`했을 때, 읽기/쓰기가 계속 가능한 이유와 `lsof +L1`로 확인하는 방법을 실습해 보자.
3. `stat()`과 `lstat()`의 차이를 설명하고, 재귀 디렉터리 탐색기를 만들 때 `stat()`만 사용하면 어떤 위험(예: 무한 루프)이 생기는지 서술해 보자.
4. `tmpfs`와 `ext4` 사이의 파일 이동에 `rename()`을 호출했을 때 어떤 `errno`가 반환되는지 확인하고, 안전한 파일 교체 패턴(임시 파일 쓰기 + `rename`)이 같은 디렉터리에서 이뤄져야 하는 이유를 설명해 보자.

---

[◀ 이전: 12장. 메모리 할당기와 mmap, Copy-on-Write](ch12-메모리할당기와mmap_CopyOnWrite.md) | [📖 목차](00-목차.md) | [다음: 14장. 저수준 파일 I/O와 페이지 캐시 ▶](ch14-저수준파일IO와페이지캐시.md)
