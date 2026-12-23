# 1장. Linux 아키텍처와 부팅 과정

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 파일시스템과 권한 모델 ▶](ch02-파일시스템과권한모델.md)

---

서버 장애를 빠르고 정확하게 해결하려면 명령어를 외우는 것만으로는 부족합니다. **사용자 공간과 커널 공간이 어떻게 분리되어 있는지**, **애플리케이션이 하드웨어를 어떤 경로로 사용하는지**, 그리고 **전원이 켜진 순간부터 SSH 프롬프트가 뜨기까지 무슨 일이 일어나는지**를 머릿속에 하나의 지도로 그려 두어야 합니다.

이 장에서는 리눅스 운영체제의 계층 구조와 커널 핵심 서브시스템을 살펴보고, Ubuntu 24.04 LTS와 RHEL 9 환경에서 실제로 부팅 과정을 확인하고 병목·장애 지점을 진단하는 방법을 다룹니다.

---

## 1.1 Linux 계층 아키텍처

리눅스는 하드웨어 자원을 추상화하고 보호하기 위해 CPU의 특권 모드를 활용하여 **커널 공간(Kernel Space, Ring 0)**과 **사용자 공간(User Space, Ring 3)**을 엄격하게 분리합니다. 일반 애플리케이션은 메모리를 직접 건드리거나 디스크 섹터를 임의로 쓸 수 없으며, 반드시 **시스템 콜(System Call)**이라는 통제된 관문을 통해 커널에 작업을 요청해야 합니다.

![Linux 운영체제 계층 아키텍처](images/linux-architecture.svg)

### 사용자 공간 (User Space)

사용자 공간은 관리자·개발자가 실행하는 모든 일반 프로세스가 동작하는 영역입니다.

- **systemd (PID 1)**: 부팅 이후 가장 먼저 실행되는 초기화 시스템이자 서비스 관리자입니다.
- **셸과 CLI 도구**: `bash`, `ls`, `ip`, `ps`, `systemctl`처럼 사용자가 커널 정보를 읽고 조작하는 인터페이스입니다.
- **시스템 데몬**: `sshd`, `systemd-journald`, `cron`, `rsyslog` 등 백그라운드에서 상주하며 서버 기능을 제공합니다.
- **애플리케이션**: Nginx, PostgreSQL, Java/Python/Go 웹 서비스 등이 각자 독립된 가상 메모리 공간에서 실행됩니다.

한 프로세스가 충돌(Segmentation Fault 등)하더라도 해당 프로세스만 종료될 뿐 커널과 다른 서비스는 영향을 받지 않는 이유가 바로 이 격리 구조 덕분입니다.

### 시스템 콜 인터페이스 (System Call Interface)

애플리케이션이 파일을 열거나 네트워크 소켓을 만들 때, 대부분 C 표준 라이브러리(`glibc`)를 거쳐 시스템 콜을 호출합니다.

| 분류 | 대표 시스템 콜 | 실무에서 발생하는 상황 |
|---|---|---|
| 프로세스 제어 | `fork()`, `execve()`, `wait4()`, `exit()` | 셸에서 명령어 실행, 웹 워커 프로세스 생성 |
| 파일 조작 | `openat()`, `read()`, `write()`, `close()` | 설정 파일 로드, 로그 기록, 정적 파일 응답 |
| 메모리 관리 | `mmap()`, `brk()`, `munmap()` | 프로세스 힙 확장, 대용량 파일 메모리 매핑 |
| 네트워크 | `socket()`, `bind()`, `listen()`, `accept()` | HTTP 서버 포트 바인딩, DB 클라이언트 연결 |
| 이벤트 다중화 | `epoll_create1()`, `epoll_wait()` | Nginx, Node.js 등 고성능 비동기 I/O 처리 |

실제로 `ls /etc/hostname` 같은 단순 명령어도 내부에서는 수십 번의 시스템 콜을 호출합니다. `strace`로 직접 관찰해 보면 구조가 한눈에 들어옵니다.

```bash
# Ubuntu 24.04에서 설치 (필요 시)
sudo apt update && sudo apt install -y strace

# RHEL 9 계열에서 설치
# sudo dnf install -y strace

# 파일 열기(openat) 관련 시스템 콜만 필터링
strace -e trace=openat cat /etc/hostname
```

실행 결과 예시:

```text
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
openat(AT_FDCWD, "/etc/hostname", O_RDONLY) = 3
web-prod-01
+++ exited with 0 +++
```

> **팁**: 운영 서버에서 특정 프로세스가 "Permission denied"나 "No such file or directory" 오류만 뱉고 원인을 알려주지 않을 때 `strace -f -e trace=openat,connect -p <PID>`는 가장 확실한 원인 추적 도구가 됩니다. 단, `strace`는 실행 오버헤드가 있으므로 트래픽이 많은 프로세스에는 짧게만 붙이세요.

### 커널 공간 (Kernel Space) 핵심 서브시스템

리눅스 커널은 모놀리식(Monolithic) 커널 구조를 채택하고 있지만, 드라이버와 파일시스템을 **동적 적재 모듈(`.ko`)**로 분리하여 유연성을 확보했습니다.

1. **프로세스 관리**: CPU 스케줄러(최신 커널 6.6+에서는 EEVDF, 이전 버전에서는 CFS)가 멀티코어 환경에서 실행 시간을 분배하고, IPC·시그널·cgroups v2로 자원 격리를 수행합니다.
2. **메모리 관리**: 프로세스별 가상 주소 공간을 물리 RAM에 매핑(페이징)하고, 남는 메모리를 **페이지 캐시(Page Cache)**로 활용해 디스크 I/O를 가속합니다. 메모리가 완전히 고갈되면 OOM 킬러(Out-Of-Memory Killer)가 우선순위가 낮은 프로세스를 종료해 커널 전체가 멈추는 일을 막습니다.
3. **VFS(Virtual File System)**: ext4, XFS, tmpfs, NFS 등 서로 다른 파일시스템 위에 단일한 계층 구조(`/`)와 동일한 파일 API를 제공합니다. `/proc`, `/sys` 같은 가상 파일시스템도 VFS를 통해 커널 상태를 파일처럼 노출합니다.
4. **네트워크 스택**: L2~L4(TCP/IP, UDP, ICMP) 프로토콜, 소켓 버퍼, 라우팅 테이블, 그리고 패킷 필터링 프레임워크인 Netfilter(`nftables`)를 담당합니다.
5. **디바이스 드라이버**: NVMe, SSD, NIC(네트워크 카드), USB 등 하드웨어와 직접 통신합니다.

---

## 1.2 배포판 구조와 시스템 정보 확인

실무에서 말하는 "Linux"는 엄밀히 말해 **Linux 커널**과 **GNU 유틸리티, systemd, 패키지 관리자, 보안 정책**을 묶은 **배포판(Distribution)**입니다.

| 구분 | Ubuntu 24.04 LTS (Debian 계열) | RHEL 9 / Rocky / AlmaLinux 9 (RPM 계열) |
|---|---|---|
| 기본 커널 계열 | Linux 6.8 (HWE 업데이트 가능) | Linux 5.14 (Red Hat 백포트 적용) |
| 패키지 관리자 | `apt` / `dpkg` (`.deb`) | `dnf` / `rpm` (`.rpm`) |
| 네트워크 설정 | Netplan (`/etc/netplan/*.yaml`) | NetworkManager (`nmcli`) |
| 기본 방화벽 도구 | `ufw` (백엔드 `nftables`/`iptables`) | `firewalld` (백엔드 `nftables`) |
| 기본 MAC 보안 | AppArmor | SELinux (기본 Enforcing) |
| 지원 주기 | 표준 5년 (ESM 확장 시 최대 12년) | 풀 5년 + 유지보수 5년 (총 10년) |

새 서버에 처음 접속했을 때 가장 먼저 실행하는 환경 점검 명령은 다음과 같습니다.

```bash
# OS 배포판 및 버전 확인
cat /etc/os-release

# 커널 버전, 아키텍처, 호스트명 확인
uname -a

# CPU 코어, 소켓, 아키텍처 확인
lscpu | grep -E "Model name|CPU\(s\)|Architecture|Thread|Core"

# 현재 적재된 커널 모듈 목록 (상위 10개)
lsmod | head -n 11

# 특정 커널 모듈 상세 정보 확인 (예: NVMe 또는 ext4)
modinfo ext4 | head -n 10
```

실행 결과 예시:

```text
PRETTY_NAME="Ubuntu 24.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
ID=ubuntu
Linux web-prod-01 6.8.0-49-generic #49-Ubuntu SMP PREEMPT_DYNAMIC x86_64 GNU/Linux
Architecture:                         x86_64
CPU(s):                               4
Thread(s) per core:                   2
Core(s) per socket:                   2
Model name:                           Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz
```

> **참고**: `sysctl`을 사용하면 실행 중인 커널의 파라미터(네트워크 버퍼, IP 포워딩, 스왑 성향 등)를 재부팅 없이 조회하거나 변경할 수 있습니다. 영구 적용하려면 `/etc/sysctl.d/*.conf`에 기록한 뒤 `sudo sysctl --system`을 실행합니다.

---

## 1.3 Linux 부팅 시퀀스 완벽 해부

서버가 재부팅된 뒤 접속이 되지 않을 때, 부팅의 **어느 단계에서 멈추었는지**만 알면 복구 시간이 몇 시간에서 몇 분으로 줄어듭니다.

![Linux 부팅 시퀀스](images/linux-boot-sequence.svg)

### 1단계: UEFI / BIOS (펌웨어)

전원이 인가되면 메인보드 펌웨어(현대 서버는 대부분 **UEFI**, 레거시 환경은 **BIOS**)가 하드웨어 자가 진단(**POST**)을 수행합니다.

- **레거시 BIOS**: 디스크 첫 번째 섹터(MBR, 512바이트)의 부트 코드를 읽어 실행합니다. 2TB 초과 디스크 부팅이 어렵습니다.
- **UEFI**: FAT32 포맷의 **ESP(EFI System Partition, 보통 `/boot/efi`)**에서 `.efi` 부트로더 파일(예: `/boot/efi/EFI/ubuntu/shimx64.efi`)을 실행합니다. GPT 파티션과 **Secure Boot** 서명 검증을 지원합니다.

현재 서버가 UEFI 모드인지 BIOS 모드인지는 `/sys/firmware/efi` 디렉터리 존재 여부로 즉시 확인합니다.

```bash
# UEFI 부팅 여부 확인
test -d /sys/firmware/efi && echo "UEFI 모드" || echo "Legacy BIOS 모드"

# UEFI 부트 항목 확인 (efibootmgr 설치 시)
sudo efibootmgr -v
```

### 2단계: 부트로더 (GRUB2)

GRUB2는 디스크의 `/boot` 파티션에서 Linux 커널 이미지(`vmlinuz-*`)와 초기 램 디스크(`initrd.img-*` 또는 `initramfs-*.img`)를 메모리로 불러오는 역할을 합니다.

- 설정 원본: `/etc/default/grub` 및 `/etc/grub.d/*`
- 생성된 실제 설정: Ubuntu는 `/boot/grub/grub.cfg`, RHEL 9(UEFI)는 `/boot/grub2/grub.cfg`

```bash
# GRUB 기본 설정 확인
cat /etc/default/grub
```

```ini
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR=`( . /etc/os-release; echo ${NAME:-Ubuntu} ) 2>/dev/null || echo Ubuntu`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
```

> **주의**: `/boot/grub/grub.cfg`는 자동 생성 파일이므로 직접 편집하지 마세요. 커널 파라미터를 변경하려면 `/etc/default/grub`을 수정한 뒤 Ubuntu에서는 `sudo update-grub`, RHEL 9에서는 `sudo grub2-mkconfig -o /boot/grub2/grub.cfg`를 실행해야 합니다.

### 3단계: Linux 커널 초기화

GRUB2가 메모리에 올린 `vmlinuz`는 스스로 압축을 해제하고, CPU·인터럽트·메모리 관리·기본 장치 드라이버를 초기화합니다. 현재 부팅에 전달된 커널 파라미터는 `/proc/cmdline`에서 언제든 확인할 수 있습니다.

```bash
cat /proc/cmdline
# 예시: BOOT_IMAGE=/boot/vmlinuz-6.8.0-49-generic root=UUID=a1b2c3... ro console=ttyS0,115200
```

`root=UUID=...`는 커널이 최종적으로 마운트해야 할 실제 루트 파일시스템의 고유 식별자입니다. 디스크 장치명(`/dev/sda`, `/dev/nvme0n1`)은 부팅 순서나 컨트롤러 변경에 따라 바뀔 수 있으므로 실무에서는 반드시 **UUID**를 사용합니다.

### 4단계: initramfs (초기 RAM 파일시스템)

실제 루트 파티션이 **LVM**, **RAID**, **LUKS 암호화 디스크**, 혹은 **NVMe/클라우드 전용 스토리지** 위에 있다면, 커널 기본 바이너리만으로는 해당 디스크를 읽지 못할 수 있습니다. 이때 등장하는 것이 **initramfs**입니다.

1. 메모리에 압축 해제되는 최소한의 임시 루트 파일시스템입니다.
2. 필요한 스토리지·파일시스템 드라이버 모듈을 적재하고 LVM/LUKS 볼륨을 활성화합니다.
3. 실제 루트 파티션(`/`)을 마운트한 뒤 `switch_root`로 제어권을 넘기고, PID 1인 `systemd`를 실행합니다.

커널 업데이트나 스토리지 드라이버 변경 후 부팅이 실패하면 initramfs를 재생성합니다.

```bash
# Ubuntu 24.04에서 현재 커널 initramfs 재생성
sudo update-initramfs -u -k $(uname -r)

# RHEL 9에서 현재 커널 initramfs 재생성
# sudo dracut --force /boot/initramfs-$(uname -r).img $(uname -r)
```

### 5단계: systemd (PID 1)와 타깃(Target)

`systemd`는 모든 사용자 공간 프로세스의 최상위 부모(PID 1)로 실행됩니다.

1. `/etc/fstab`을 읽어 필수 파티션과 스왑을 마운트합니다.
2. 의존성 그래프에 따라 소켓·서비스 유닛을 **병렬**로 기동합니다.
3. 기본 타깃(`default.target`)에 도달합니다. 서버는 보통 GUI가 없는 `multi-user.target`, 데스크톱은 `graphical.target`을 사용합니다.

| 과거 SysVinit 런레벨 | 현대 systemd 타깃 | 의미 |
|---|---|---|
| `0` | `poweroff.target` | 시스템 종료 |
| `1` | `rescue.target` | 단일 사용자 복구 모드 |
| `3` | `multi-user.target` | 다중 사용자 CLI 모드 (서버 기본) |
| `5` | `graphical.target` | GUI 로그인 모드 |
| `6` | `reboot.target` | 시스템 재부팅 |

```bash
# 기본 부팅 타깃 확인
systemctl get-default

# 서버 용도일 경우 CLI 멀티유저 타깃으로 설정
sudo systemctl set-default multi-user.target

# PID 1이 systemd인지 확인
ps -p 1 -o pid,ppid,comm,args
```

### 6단계: 로그인 및 셸 세션

`multi-user.target`에 도달하면 로컬 콘솔용 `getty@tty1.service`와 원격 접속용 `sshd.service`가 준비됩니다. 사용자가 인증을 통과하면 로그인 셸(`/bin/bash` 등)이 시작되고, `/etc/profile`과 `~/.bashrc`를 로드한 뒤 프롬프트가 표시됩니다.

---

## 1.4 실전 부팅 시간 분석 및 장애 진단

### 부팅 속도 병목 분석 (`systemd-analyze`)

서버 재부팅이 비정상적으로 느리다면 `systemd-analyze`로 펌웨어, 커널, 사용자 공간 중 어디에서 시간이 소모되는지 즉시 측정할 수 있습니다.

```bash
# 전체 부팅 단계별 소요 시간 요약
systemd-analyze

# 오래 걸린 유닛 상위 10개 확인
systemd-analyze blame | head -n 10

# 임계 경로(Critical Chain) 확인: 어떤 의존성이 전체 부팅을 막았는지 표시
systemd-analyze critical-chain
```

실행 결과 예시:

```text
Startup finished in 1.842s (kernel) + 8.914s (userspace) = 10.756s
multi-user.target reached after 8.890s in userspace.
```

클라우드 VM에서 `systemd-networkd-wait-online.service`가 1~2분 동안 부팅을 잡아먹는 경우가 흔합니다. `critical-chain`에서 해당 유닛이 빨간색으로 표시되면 미사용 네트워크 인터페이스가 `optional: true`로 설정되어 있는지 확인해야 합니다.

### 부팅 로그와 커널 링 버퍼 확인

```bash
# 이번 부팅의 에러(err) 이상 로그만 확인
sudo journalctl -b -p err --no-pager

# 이전 부팅(-1)의 마지막 50줄 확인 (재부팅 직전 장애 원인 추적)
sudo journalctl -b -1 -n 50 --no-pager

# 커널 메시지(하드웨어, 디스크, OOM, NIC 링크 상태) 확인
sudo dmesg -T --level=err,warn | tail -n 20
```

> **실무 체크리스트: 서버가 부팅되지 않을 때**
> 1. 클라우드 콘솔/IPMI(iDRAC, iLO) 화면에서 멈춘 줄을 캡처합니다.
> 2. GRUB 메뉴에서 **이전 커널 버전**으로 부팅해 보고, 성공하면 새 커널과 initramfs를 점검합니다.
> 3. `Failed to mount ...` 오류가 뜨면 `emergency.target` 셸에서 `/etc/fstab`의 UUID 오타나 외장 디스크 누락을 확인합니다.

---

## 1.5 자주 하는 실수와 주의사항

- **커널 파라미터 영구 반영 누락**: `grub.cfg`를 직접 수정하면 다음 커널 업데이트 시 모든 변경 사항이 덮어써집니다. 반드시 `/etc/default/grub`을 수정한 뒤 재생성 도구를 실행하세요.
- **`/boot` 파티션 용량 고갈**: 오래된 커널 이미지가 계속 쌓이면 보안 업데이트 도중 디스크 부족으로 실패할 수 있습니다. Ubuntu에서는 `sudo apt autoremove --purge`로 미사용 커널을 주기적으로 정리합니다.
- **불필요한 `reboot` 습관**: 서비스 설정만 변경했다면 서버 전체를 재부팅하지 말고 `systemctl reload` 또는 `restart`를 사용하세요. 재부팅은 커널 업데이트나 `glibc` 등 핵심 라이브러리 교체 시에만 필요합니다(Ubuntu는 `/var/run/reboot-required` 파일로 필요 여부를 알려줍니다).

---

## 요약

1. 리눅스는 CPU 특권 모드를 이용해 **사용자 공간(Ring 3)**과 **커널 공간(Ring 0)**을 분리하며, 둘 사이의 모든 통신은 **시스템 콜**을 거칩니다.
2. 커널은 프로세스·메모리·VFS·네트워크·디바이스 드라이버 서브시스템으로 구성되며, 동적 모듈(`.ko`)로 유연하게 확장됩니다.
3. 부팅 과정은 **UEFI/BIOS → GRUB2 → 커널(`vmlinuz`) → initramfs → systemd(PID 1) → 타깃/서비스 → 로그인** 순으로 진행됩니다.
4. `uname`, `lscpu`, `strace`, `systemd-analyze`, `journalctl -b`, `dmesg -T`는 모든 서버 엔지니어가 가장 먼저 익혀야 할 시스템 진단 도구입니다.

## 연습문제

1. 실습 서버에서 `strace -e trace=openat hostname`을 실행하고, 이 명령어가 어떤 공유 라이브러리와 설정 파일을 읽는지 3개 이상 정리해 보세요.
2. `test -d /sys/firmware/efi`와 `cat /proc/cmdline`으로 현재 서버의 부팅 모드와 루트 파티션 지정 방식(UUID 또는 장치명)을 확인하세요.
3. `systemd-analyze`와 `systemd-analyze blame | head -n 10`을 실행해 가장 오래 걸린 서비스 3개를 찾고, 각각 어떤 역할을 하는지 조사해 보세요.
4. `sudo journalctl -b -p warning --no-pager` 결과에서 반복되는 경고 메시지가 있다면 원인을 분류해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 파일시스템과 권한 모델 ▶](ch02-파일시스템과권한모델.md)
