# 7장. 디스크 파티션, LVM, 마운트

[◀ 이전: 6장. 사용자, 그룹, sudo 보안](ch06-사용자_그룹_sudo보안.md) | [📖 목차](00-목차.md) | [다음: 8장. 네트워크 설정과 진단 도구 ▶](ch08-네트워크설정과진단도구.md)

---

운영 중인 서버에서 가장 자주 마주치는 인프라 작업 중 하나가 **디스크 증설, 파티션 분할, 파일시스템 생성, 그리고 안전한 마운트**입니다. 클라우드 환경(AWS EBS, GCP Persistent Disk 등)이나 가상 머신에서 볼륨을 추가한 뒤 서비스 중단 없이 용량을 확장하려면 **LVM(Logical Volume Manager)**과 **UUID 기반 `/etc/fstab` 관리**를 정확히 이해하고 있어야 합니다.

이 장에서는 블록 디바이스 구조 확인(`lsblk`, `blkid`, `df`, `du`), GPT 파티션 생성, LVM 3계층(PV → VG → LV) 구축 및 온라인 확장, `ext4`/`xfs` 파일시스템 선택 기준, `/etc/fstab` 안전 설정, 그리고 스왑(Swap) 공간 관리까지 실무 절차를 단계별로 다룹니다.

---

## 7.1 블록 디바이스와 용량 상태 점검

새 디스크를 연결했을 때 가장 먼저 현재 디스크 구조와 마운트 상태를 정확히 파악합니다.

```bash
# 블록 디바이스 트리, 크기, 파일시스템, UUID, 마운트 포인트 한눈에 확인
lsblk -f

# 상세 모델명/전송 방식/섹터 크기 포함 확인
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINT,MODEL

# 파티션 테이블 및 UUID 확인
sudo blkid

# 마운트된 파일시스템별 디스크 사용량 (용량 및 inode 확인)
df -hT
df -i

# 특정 디렉터리의 실제 용량 점유 분석 (깊이 1단계)
sudo du -h --max-depth=1 /var | sort -hr
```

`lsblk -f` 출력 예시:

```text
NAME                      FSTYPE      FSVER    LABEL UUID                                   FSAVAIL FSUSE% MOUNTPOINTS
sda
├─sda1                    vfat        FAT32          A1B2-C3D4                               504.1M     2% /boot/efi
├─sda2                    ext4        1.0            9f8e7d6c-5b4a-3210-fedc-ba9876543210      1.4G    21% /boot
└─sda3                    LVM2_member LVM2 001       Xk9LmN-1234-5678-abcd-EfGhIjKlMnOp
  └─vg_sys-lv_root        ext4        1.0            11223344-5566-7788-99aa-bbccddeeff00     32.1G    34% /
sdb
```

위 예시에서 `sdb`는 아직 파티션이나 파일시스템, 마운트 포인트가 없는 새로 추가된 빈 디스크입니다.

> [!TIP]
> **`df`는 공간이 남았는데 `No space left on device`가 발생한다면?** `df -i`로 **inode 사용률(100%)**을 확인하세요. 수백만 개의 작은 세션·캐시 파일이 쌓이면 바이트 용량이 남아 있어도 새 파일을 생성할 수 없습니다.

---

## 7.2 파티션 테이블: MBR vs GPT

현대 리눅스 서버(특히 2TB 이상 디스크와 UEFI 부팅 환경)에서는 **GPT(GUID Partition Table)**를 표준으로 사용합니다.

| 구분 | MBR (Legacy) | GPT (현대 표준) |
|------|--------------|-----------------|
| 최대 디스크 크기 | 2TB (512B 섹터 기준) | 최대 9.4ZB (이론상) |
| 최대 파티션 수 | 주 파티션 4개 (확장 파티션 우회 필요) | 기본 128개 |
| 테이블 이중화 | 없음 (선두 섹터 손상 시 치명적) | 디스크 선두 + 말미에 백업 헤더 보관 |
| 데이터 무결성 | 체크섬 없음 | CRC32 체크섬 검증 |
| 대표 CLI 도구 | `fdisk` | `parted`, `gdisk`, 최신 `fdisk` |

### 7.2.1 `parted`로 스크립트 친화적인 GPT 파티션 생성

`/dev/sdb` 전체에 1개의 GPT 파티션을 만들고 LVM 플래그를 지정하는 예시입니다.

```bash
# 주의: /dev/sdb가 빈 디스크인지 lsblk로 반드시 재확인!
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s -a optimal /dev/sdb mkpart primary 0% 100%
sudo parted -s /dev/sdb set 1 lvm on

# 커널에 파티션 테이블 변경 알림 및 결과 확인
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

---

## 7.3 LVM(Logical Volume Manager) 구조와 실무

LVM은 물리 디스크 위에 추상화 계층을 두어 **여러 디스크를 하나로 묶거나, 서비스 중단 없이 논리 볼륨 크기를 유연하게 늘리고 줄일 수 있게 해 주는** 볼륨 관리자입니다.

```mermaid
flowchart LR
    PV1["PV: /dev/sdb1 (100G)"] --> VG["VG: vg_data (총 200G)"]
    PV2["PV: /dev/sdc1 (100G)"] --> VG
    VG --> LV1["LV: lv_app (80G) -> /srv/app"]
    VG --> LV2["LV: lv_db (100G) -> /var/lib/postgresql"]
    VG --> FREE["Free PE (여유 공간 20G)"]
```

- **PV (Physical Volume)**: 물리 디스크 또는 파티션 (`/dev/sdb1`, `/dev/sdc1`)
- **VG (Volume Group)**: 하나 이상의 PV를 묶은 스토리지 풀 (`vg_data`)
- **LV (Logical Volume)**: VG에서 잘라내어 파일시스템을 만들고 마운트하는 논리 디스크 (`/dev/vg_data/lv_app`)

### 7.3.1 PV → VG → LV 생성 절차

```bash
# 1. 물리 볼륨(PV) 초기화
sudo pvcreate /dev/sdb1

# 2. 볼륨 그룹(VG) 생성
sudo vgcreate vg_data /dev/sdb1

# 3. 논리 볼륨(LV) 생성 (예: 80GB 할당, 남은 공간은 확장·스냅샷 여유로 유지)
sudo lvcreate -L 80G -n lv_app vg_data

# 전체 남은 공간을 쓰고 싶을 때:
# sudo lvcreate -l 100%FREE -n lv_app vg_data

# 상태 확인 명령 3종 세트 (요약/상세)
sudo pvs
sudo vgs
sudo lvs
```

### 7.3.2 파일시스템 생성: `ext4` vs `xfs`

| 특성 | `ext4` | `xfs` |
|------|--------|-------|
| 기본 채택 배포판 | Ubuntu / Debian 기본 | RHEL 9 / Rocky Linux 9 기본 |
| 온라인 확장(증설) | 지원 (`resize2fs`) | 지원 (`xfs_growfs`, 매우 빠름) |
| **축소(Shrink)** | **오프라인 축소 지원** | **축소 불가** (백업 후 재생성 필요) |
| 대용량 파일/병렬 I/O | 우수 | 매우 우수 (데이터베이스·고부하 스토리지에 강점) |

```bash
# ext4 생성 예시
sudo mkfs.ext4 -L appdata /dev/vg_data/lv_app

# 또는 RHEL 9 기본 xfs 생성 예시
# sudo mkfs.xfs -L appdata /dev/vg_data/lv_app
```

### 7.3.3 무중단(온라인) 볼륨 확장

운영 중 `/srv/app`의 용량이 부족해졌다면 새 디스크(`/dev/sdc`)를 추가하거나 기존 클라우드 디스크를 키운 뒤 아래 순서로 무중단 확장합니다.

```bash
# [시나리오 A] 새 디스크 /dev/sdc를 VG에 추가
sudo parted -s /dev/sdc mklabel gpt mkpart primary 0% 100% set 1 lvm on
sudo pvcreate /dev/sdc1
sudo vgextend vg_data /dev/sdc1

# [시나리오 B] 기존 디스크 자체 용량을 클라우드 콘솔에서 키운 경우
# sudo pvresize /dev/sdb1

# LV와 파일시스템을 동시에 온라인 확장 (-r 옵션이 ext4/xfs 자동 판별!)
sudo lvextend -r -L +50G /dev/vg_data/lv_app

# 또는 VG의 남은 여유 공간 전체로 확장
# sudo lvextend -r -l +100%FREE /dev/vg_data/lv_app

# 확장 결과 확인
df -h /srv/app
sudo lvs
```

> [!TIP]
> **`lvextend -r` 옵션을 습관화하세요.** `-r`(`--resizefs`) 없이 `lvextend`만 실행하면 논리 볼륨 크기만 커지고 `df -h`에 보이는 파일시스템 크기는 그대로 남습니다. 나중에 `resize2fs`나 `xfs_growfs`를 별도로 돌려야 하는 번거로움과 실수를 줄여 줍니다.

---

## 7.4 마운트와 `/etc/fstab` 안전 관리

`mount` 명령으로 수동 마운트한 볼륨은 **재부팅 시 사라집니다**. 영구 마운트를 위해서는 `/etc/fstab`에 **UUID**로 등록해야 합니다. `/dev/sdb1` 같은 장치명은 재부팅이나 컨트롤러 변경 시 순서가 바뀔 수 있기 때문입니다.

### 7.4.1 UUID 확인 및 `/etc/fstab` 등록

```bash
# 마운트 포인트 생성
sudo mkdir -p /srv/app

# UUID 확인
sudo blkid /dev/vg_data/lv_app
# 출력: /dev/vg_data/lv_app: LABEL="appdata" UUID="3a4b5c6d-1234-4abc-8def-0123456789ab" TYPE="ext4"
```

`/etc/fstab`에 한 줄 추가합니다.

```text
# <장치(UUID)>                                 <마운트 지점> <타입> <옵션>                 <dump> <pass>
UUID=3a4b5c6d-1234-4abc-8def-0123456789ab      /srv/app      ext4   defaults,noatime,nofail  0      2
```

핵심 마운트 옵션:

- `defaults`: `rw, suid, dev, exec, auto, nouser, async`
- `noatime`: 파일 읽기 시마다 접근 시간(atime)을 디스크에 쓰지 않아 I/O 성능 향상
- `nofail`: **매우 중요!** 부팅 시 해당 데이터 디스크가 누락되거나 손상되어도 OS가 응급 모드(Emergency Mode)에 빠지지 않고 정상 부팅되도록 허용
- 보안이 중요한 임시/업로드 디렉터리(`/tmp`, `/srv/uploads` 등)에는 `nodev,nosuid,noexec` 옵션을 조합하면 공격자의 바이너리 실행과 권한 상승을 차단할 수 있습니다.
- 마지막 두 숫자(`dump`, `pass`): 데이터 볼륨은 `0 2`(루트 `/`는 `0 1`, `xfs`나 특수 파일시스템은 `0 0`).

### 7.4.2 재부팅 전 필수 검증

```bash
# systemd가 변경된 /etc/fstab 유닛을 다시 읽도록 갱신
sudo systemctl daemon-reload

# fstab 문법 및 마운트 시뮬레이션/적용 (오류 시 즉시 여기서 확인!)
sudo findmnt --verify --verbose
sudo mount -a

# 마운트 상태 및 옵션 최종 확인
findmnt /srv/app
```

> [!CAUTION]
> `/etc/fstab`을 수정한 뒤 `sudo mount -a`와 `sudo findmnt --verify`를 통과하지 않은 상태에서 **절대 서버를 재부팅하지 마세요.** 오타 한 글자 때문에 SSH가 올라오지 않는 부팅 불가(Emergency Mode) 상태에 빠질 수 있습니다.

---

## 7.5 스왑(Swap) 파일 구성

메모리 부족(OOM Killer 발동)에 대한 최소한의 완충 지대를 확보하기 위해 전용 스왑 파티션 대신 유연한 **스왑 파일(Swapfile)**을 구성하는 것이 현대 클라우드 서버의 관례입니다.

```bash
# 1. 4GB 스왑 파일 생성 및 보안 권한(0600) 지정
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile

# 2. 스왑 영역 포맷 및 즉시 활성화
sudo mkswap /swapfile
sudo swapon /swapfile

# 3. 영구 등록 (/etc/fstab)
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 4. 상태 확인
swapon --show
free -h

# 5. 스왑 사용 적극성(swappiness) 조정 (서버 권장: 10~30, 기본 60)
sudo sysctl -w vm.swappiness=10
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-swap.conf
```

---

## 7.6 흔한 실수와 트러블슈팅

1. **`target is busy`로 언마운트(`umount`) 실패**
   - 어떤 프로세스가 해당 마운트 경로 안에 파일을 열어 두었거나 셸의 현재 작업 디렉터리(`cd /srv/app`)가 거기 있기 때문입니다.
   - `sudo lsof +D /srv/app` 또는 `sudo fuser -vm /srv/app`으로 점유 프로세스를 확인하고 정상 종료한 뒤 다시 언마운트하세요.
2. **파일을 삭제했는데 `df -h` 용량이 줄어들지 않음**
   - 삭제된 로그 파일을 애플리케이션 프로세스가 여전히 파일 디스크립터로 붙잡고 있기 때문입니다.
   - `sudo lsof +L1`로 `deleted` 상태이면서 큰 용량을 차지하는 프로세스를 찾아 서비스 `reload` 또는 `restart`를 수행하면 공간이 즉시 회수됩니다.
3. **LVM 볼륨 전체 용량을 미리 다 할당해 버림**
   - VG에 약간의 여유 공간(Free PE)을 남겨 두지 않으면 LVM 스냅샷 기반 백업이나 긴급 확장을 할 수 없습니다.

---

## 요약

- 디스크 작업 전에는 항상 `lsblk -f`, `blkid`, `df -hT`, `df -i`로 현재 장치명, UUID, 파일시스템, inode 상태를 확인하세요.
- GPT 파티션과 **LVM(PV → VG → LV)** 계층을 사용하면 여러 디스크를 유연하게 통합하고 `lvextend -r`로 서비스 중단 없이 온라인 확장이 가능합니다.
- `xfs`는 대용량·병렬 I/O에 강점이 있지만 **축소가 불가능**하며, `ext4`는 오프라인 축소를 지원합니다.
- `/etc/fstab`에는 장치명 대신 **UUID**를 사용하고, 데이터 볼륨에는 `noatime,nofail` 옵션을 권장합니다. 수정 후에는 반드시 `findmnt --verify`와 `mount -a`로 검증하세요.

---

## 연습문제

1. 테스트 VM 또는 루프백 이미지 파일(`fallocate -l 2G disk1.img && sudo losetup -fP disk1.img`)을 이용해 GPT 파티션을 생성하고, `pvcreate` → `vgcreate vg_lab` → `lvcreate -L 1G -n lv_lab vg_lab` 순서로 LVM을 구축하세요.
2. `/dev/vg_lab/lv_lab`에 `ext4` 파일시스템을 생성하고 `/mnt/lab`에 UUID와 `defaults,noatime,nofail` 옵션으로 `/etc/fstab`에 등록한 뒤 `findmnt --verify`와 `mount -a`로 검증하세요.
3. `lvextend -r -L +512M /dev/vg_lab/lv_lab`으로 마운트 해제 없이 온라인 확장을 수행하고, `df -h /mnt/lab`에서 용량이 즉시 증가했는지 확인하세요.
4. 테스트 완료 후 `/etc/fstab` 항목을 제거하고 `umount /mnt/lab`, `lvremove`, `vgremove`, `pvremove` 순서로 깔끔하게 원복하세요. (루프백 사용 시 `sudo losetup -d /dev/loopX`로 해제)

---

[◀ 이전: 6장. 사용자, 그룹, sudo 보안](ch06-사용자_그룹_sudo보안.md) | [📖 목차](00-목차.md) | [다음: 8장. 네트워크 설정과 진단 도구 ▶](ch08-네트워크설정과진단도구.md)
