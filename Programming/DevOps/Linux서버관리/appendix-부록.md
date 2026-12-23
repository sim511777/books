# 부록. 실무 치트시트와 트러블슈팅 가이드

[◀ 이전: 18장. 실전 프로덕션 웹 서버 구축 프로젝트](ch18-실전프로덕션웹서버구축프로젝트.md) | [📖 목차](00-목차.md)

---

운영 현장에서 장애가 발생했을 때 매뉴얼을 처음부터 읽을 시간은 없습니다. 이 부록은 매일 쓰는 핵심 명령어 치트시트, Linux 디렉터리 구조(FHS) 지도, 증상별 장애 트러블슈팅 체크리스트, 그리고 추가 학습 자료를 한눈에 볼 수 있도록 정리한 빠른 참조서입니다.

---

## A. 상황별 핵심 명령어 치트시트

### A.1 시스템·부팅·서비스 (`systemd`)

| 작업 | 명령어 |
|------|--------|
| OS/커널 정보 확인 | `uname -r`, `cat /etc/os-release`, `hostnamectl` |
| 실패한 서비스 조회 | `systemctl --failed` |
| 서비스 상태 / 시작 / 재시작 / 재로드 | `systemctl status\|start\|restart\|reload <unit>` |
| 부팅 시 자동 실행 등록 + 즉시 시작 | `systemctl enable --now <unit>` |
| 유닛 파일 수정 반영 | `systemctl daemon-reload` |
| 특정 서비스 최근 로그 실시간 확인 | `journalctl -u <unit> -f` |
| 직전 부팅의 오류 로그만 조회 | `journalctl -b -1 -p err` |
| 부팅 소요 시간 병목 분석 | `systemd-analyze blame` |
| 타이머 예약 현황 확인 | `systemctl list-timers --all` |
| 유닛 보안 노출 점수 확인 | `systemd-analyze security <unit>` |

### A.2 파일·디스크·LVM

| 작업 | 명령어 |
|------|--------|
| 마운트 용량 / inode 사용률 | `df -hT`, `df -i` |
| 디렉터리별 상위 용량 확인 | `du -xhd1 /var \| sort -hr` |
| 블록 장치·파티션·UUID 트리 | `lsblk -f` |
| LVM 물리/그룹/논리 볼륨 조회 | `pvs`, `vgs`, `lvs` |
| 열린 파일 중 삭제된 대용량 파일 찾기 | `lsof +L1` |
| 권한/소유자 확인 및 변경 | `stat <path>`, `chmod 0640 <file>`, `chown user:group <path>` |
| 하드링크/심볼릭 링크 생성 | `ln <src> <dst>`, `ln -s <src> <dst>` |

### A.3 네트워크·방화벽·원격

| 작업 | 명령어 |
|------|--------|
| IP 주소 / 라우팅 테이블 | `ip -br a`, `ip route` |
| 리스닝 포트 + 프로세스 매핑 | `ss -tulpn` |
| 연결 상태별 TCP 소켓 통계 | `ss -s` |
| DNS 질의 추적 | `dig +short example.com`, `resolvectl status` |
| HTTP 응답 헤더·TLS 확인 | `curl -sI https://example.com` |
| 패킷 캡처(특정 포트) | `sudo tcpdump -i any -nn port 443 -c 50` |
| UFW 상태 / 규칙 삭제 | `sudo ufw status numbered`, `sudo ufw delete <번호>` |
| nftables 전체 룰셋 조회 | `sudo nft list ruleset` |
| SSH 설정 문법 검사 / 유효 값 확인 | `sudo sshd -t`, `sudo sshd -T` |

### A.4 성능 모니터링·프로세스

| 작업 | 명령어 |
|------|--------|
| 업타임 및 부하 평균(Load Average) | `uptime`, `w` |
| CPU·메모리·프로세스 실시간 요약 | `htop`, `top`, `vmstat 1` |
| 메모리 상세(버퍼/캐시/available) | `free -h` |
| 디스크 I/O 지연·사용률 | `iostat -xz 1` |
| 특정 프로세스 상위 메모리/CPU | `ps aux --sort=-%mem \| head -n 10` |
| 프로세스 종료(정상 → 강제) | `kill -TERM <pid>` → `kill -KILL <pid>` |
| 시스템 콜 추적(원인 불명 행/오류) | `sudo strace -f -p <pid>` |

### A.5 백업·보안·Ansible

| 작업 | 명령어 |
|------|--------|
| `rsync` 시뮬레이션(안전 검증) | `rsync -aHAX --dry-run --itemize-changes src/ dst/` |
| `restic` 스냅샷 조회 / 검증 | `restic snapshots`, `restic check --read-data-subset=10%` |
| PostgreSQL 논리 백업 / 목차 검증 | `pg_dump -Fc -d db > db.dump`, `pg_restore --list db.dump` |
| SELinux 모드 / 최근 거부 로그 | `getenforce`, `sudo ausearch -m avc -ts recent` |
| AppArmor 상태 확인 | `sudo aa-status` |
| Ansible 문법·드라이런·변경분 비교 | `ansible-playbook site.yml --syntax-check`, `--check --diff` |

---

## B. FHS(Filesystem Hierarchy Standard) 디렉터리 지도

Linux 서버의 핵심 디렉터리 역할과 백업·모니터링 관점의 중요도를 정리했습니다.

| 경로 | 역할 | 백업 필요 | 실무 체크 포인트 |
|------|------|-----------|------------------|
| `/` | 루트 파일시스템 | 선택 | 과도한 파일 적재 금지 |
| `/boot` | 커널 이미지, initramfs, GRUB | 선택 | 커널 쌓임으로 100% 차면 업데이트 실패 |
| `/etc` | 시스템·서비스 설정 파일 | **필수** | Git/Ansible로 버전 관리 권장 |
| `/home` | 일반 사용자 홈 디렉터리 | 필수 | SSH 키(`.ssh/authorized_keys`) 권한 `0600` |
| `/root` | root 사용자 홈 디렉터리 | 선택 | 자동화 스크립트·데이터 배치 지양 |
| `/srv` | 서비스 제공 데이터(웹 앱, 파일) | **필수** | 배포 아티팩트 및 업로드 경로 분리 |
| `/opt` | 서드파티 상용/독립 패키지 | 선택 | 패키지 관리자 외 설치 소프트웨어 |
| `/var/lib` | DB 데이터, 상태 파일, 컨테이너 볼륨 | **필수(전용 방식)** | DB는 파일 복사 대신 `pg_dump` 등 사용 |
| `/var/log` | 시스템·앱 로그 파일 | 정책별 | `logrotate` 미설정 시 디스크 풀 주원인 |
| `/var/cache` | 패키지/앱 캐시 | 불필요 | 용량 문제 시 안전하게 정리 가능 |
| `/tmp`, `/var/tmp` | 임시 파일 | 불필요 | `PrivateTmp=true`로 서비스별 격리 |
| `/proc`, `/sys`, `/dev` | 가상 파일시스템(커널·장치 정보) | 불필요 | 런타임 상태 조회용(백업 제외 대상) |
| `/run` | 런타임 PID/소켓 파일(tmpfs) | 불필요 | 재부팅 시 초기화 |

---

## C. 장애 유형별 트러블슈팅 체크리스트

### 1. 웹 서비스 접속 불가 (502 Bad Gateway / Connection Refused)

1. 프록시 상태 확인: `systemctl status nginx`, `sudo nginx -t`
2. 백엔드 프로세스 생존 여부: `systemctl status webapp`, `journalctl -u webapp -n 50`
3. 포트 바인딩 확인: `ss -tulpn | grep 8000` (Nginx `proxy_pass` 포트와 일치하는가?)
4. 로컬 직접 호출: `curl -v http://127.0.0.1:8000/healthz`
5. 방화벽 및 MAC 차단 여부: `sudo ufw status`, `sudo ausearch -m avc -ts recent` (SELinux의 `httpd_can_network_connect` 확인)

### 2. 디스크 공간 부족 (`No space left on device`)

1. 용량인지 inode인지 구분: `df -h`와 `df -i` **동시 확인**
2. 상위 디렉터리 추적: `sudo du -xhd1 / \| sort -hr` → `/var` → `/var/log`
3. 삭제되었으나 프로세스가 잡고 있는 파일 확인: `sudo lsof +L1` (해당 서비스 `reload`/`restart`로 즉시 공간 반환)
4. 안전한 임시 정리: `sudo journalctl --vacuum-time=7d`, `sudo apt clean` (또는 `sudo dnf clean all`)

### 3. SSH 접속 실패 / 차단

1. 클라이언트 측 상세 디버그 출력: `ssh -vvv opsadmin@host`
2. 권한 오류 점검: `~/.ssh`는 `0700`, `authorized_keys`는 `0600`, 홈 디렉터리는 그룹/기타 쓰기 금지(`755` 이하)
3. `fail2ban` 오탐 차단 여부: 클라우드 콘솔(VNC/Serial) 접속 후 `sudo fail2ban-client status sshd`
4. 방화벽/클라우드 보안 그룹에서 관리 IP 대역 허용 여부 확인

### 4. 서버 응답 지연 (높은 Load Average / CPU·I/O 병목)

1. `uptime`과 `nproc` 비교: Load Average가 코어 수를 크게 넘는가?
2. `vmstat 1 5`에서 `r`(CPU 대기), `b`(I/O 대기), `si`/`so`(스왑 발생), `wa`(I/O wait) 확인
3. `iostat -xz 1`에서 특정 디스크의 `%util` 또는 `await` 급증 확인
4. `dmesg -T \| grep -i "oom\|killed"`로 **OOM Killer** 발동 여부 확인

---

## D. 추천 참고 자료

- **공식 매뉴얼 및 문서**
  - Linux `man-pages` 프로젝트: `man 5 systemd.service`, `man 5 sshd_config`, `man 8 rsync`
  - Ubuntu Server 24.04 LTS 공식 문서: `https://ubuntu.com/server/docs`
  - Red Hat Enterprise Linux 9 공식 문서: `https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9`
  - Ansible 공식 문서: `https://docs.ansible.com/`
  - restic 공식 문서: `https://restic.readthedocs.io/`
  - Mozilla SSL Configuration Generator: `https://ssl-config.mozilla.org/`
- **보안·운영 기준**
  - CIS Benchmarks (Linux Distribution Independent / Ubuntu / RHEL)
  - systemd Sandboxing 가이드 (`systemd-analyze security`)
  - Filesystem Hierarchy Standard (FHS 3.0)

---

[◀ 이전: 18장. 실전 프로덕션 웹 서버 구축 프로젝트](ch18-실전프로덕션웹서버구축프로젝트.md) | [📖 목차](00-목차.md)
