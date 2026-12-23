# 11장. 로그 관리와 journald, logrotate

[◀ 이전: 10장. 방화벽: nftables와 ufw](ch10-방화벽_nftables_ufw.md) | [📖 목차](00-목차.md) | [다음: 12장. 스케줄링: cron과 systemd 타이머 ▶](ch12-스케줄링_cron과systemd타이머.md)

---

장애가 발생했을 때 가장 먼저 열어야 할 단서가 로그이며, 반대로 로테이션과 용량 제한을 방치하면 로그 자체가 `/var` 파티션을 가득 채워 장애 원인이 되기도 합니다. 현대 Linux 서버는 **`systemd-journald`**로 커널·부팅·서비스 로그를 구조화된 바이너리 형식으로 중앙 수집하고, **`rsyslog`** 및 **`logrotate`**로 애플리케이션·텍스트 로그(`/var/log/*`)의 보존 주기와 압축을 관리합니다. 이 장에서는 실무 장애 추적에 바로 쓰이는 `journalctl` 필터링, journald 영구 보관 및 디스크 상한 설정, 그리고 안전한 `logrotate` 정책 작성법을 다룹니다.

---

## 11.1 현대 Linux 로깅 아키텍처

```mermaid
flowchart LR
    A["커널 / dmesg"] --> J["systemd-journald"]
    B["systemd 서비스 (stdout/stderr)"] --> J
    C["syslog API / logger"] --> J
    J -->|"영구 저장"| S["/var/log/journal/"]
    J -->|"전달(선택)"| R["rsyslog (/var/log/syslog, messages)"]
    R --> L["logrotate (주기적 로테이션·압축)"]
    N["애플리케이션 (nginx, app)"] --> L
```

- **Ubuntu 24.04 LTS**: `/var/log/syslog`, `/var/log/auth.log`, `/var/log/kern.log`에 텍스트 로그가 기록되며, 동시에 `journald`가 모든 유닛 로그를 수집합니다.
- **RHEL 9+**: `/var/log/messages`, `/var/log/secure`에 텍스트 로그가 기록되며, `journald`가 기본으로 활성화되어 있습니다.

---

## 11.2 `journalctl` 실전 필터링과 장애 분석

`journalctl`은 단순 `grep`보다 훨씬 빠르게 유닛, 부팅 세션, 시간 범위, 심각도(priority)로 로그를 필터링할 수 있습니다.

### 1. 핵심 조회 패턴

```bash
# 특정 systemd 유닛(nginx) 로그를 최신순 역방향(-r) 또는 끝부분(-e) 확인
journalctl -u nginx -n 100 --no-pager

# 실시간 스트리밍 모니터링 (-f: follow)
journalctl -u nginx -f

# 여러 유닛을 동시에 시간순으로 교차 조회 (장애 상관관계 파악)
journalctl -u nginx -u postgresql --since "1 hour ago"

# 현재 부팅(-b)과 직전 부팅(-b -1)의 커널 로그(-k) 확인
journalctl -k -b
journalctl -b -1 -p err..emerg

# 부팅 이력 목록 확인 (갑작스러운 재부팅 시각 파악)
journalctl --list-boots
```

### 2. 시간 범위와 심각도(priority) 필터

| 우선순위 숫자 | 이름 | 의미 |
| :---: | :--- | :--- |
| `0`–`2` | `emerg`, `alert`, `crit` | 시스템 중단 또는 즉시 조치가 필요한 치명적 오류 |
| `3` | `err` | 일반 오류 (서비스 실패, 연결 거부 등) |
| `4` | `warning` | 경고 (용량 임계치, deprecated 설정 등) |
| `5`–`6` | `notice`, `info` | 정상 운영 이벤트 |
| `7` | `debug` | 상세 디버깅 로그 |

```bash
# 오늘 발생한 err 이상(0~3) 로그만 추출
journalctl --since today -p err

# 정확한 날짜·시각 구간 지정
journalctl --since "2026-12-20 09:00:00" --until "2026-12-20 10:30:00" -u ssh

# JSON 형식으로 출력해 jq로 필드 추출 (스크립트·분석 자동화)
journalctl -u nginx -n 5 -o json | jq -r '[.__REALTIME_TIMESTAMP, ._PID, .MESSAGE] | @tsv'
```

### 3. 필드 기반 정밀 검색

`journald`는 각 로그에 메타데이터 필드를 함께 저장합니다.

```bash
# 특정 PID 또는 실행 파일 경로 기준 조회
journalctl _PID=1210
journalctl _COMM=sshd

# 부가 설명 카탈로그가 포함된 상세 에러 보기 (-x)
journalctl -xeu nginx
```

---

## 11.3 `systemd-journald` 영구 저장과 용량 관리

기본 설정을 방치하면 배포판에 따라 재부팅 시 로그가 사라지거나(휘발성 `/run/log/journal`), 반대로 `/var/log/journal`이 디스크를 과도하게 차지할 수 있습니다. 운영 서버에서는 **드롭인 파일**로 영구 저장 여부와 상한을 명확히 고정하십시오.

```bash
# 현재 journal 디스크 사용량 확인
journalctl --disk-usage
```

출력 예시:

```text
Archived and active journals take up 1.8G in the file system.
```

`/etc/systemd/journald.conf.d/10-limits.conf` 설정 예시:

```ini
[Journal]
# 영구 저장 강제 (auto는 /var/log/journal 디렉터리가 있을 때만 저장)
Storage=persistent

# 압축 활성화 (대부분의 텍스트 로그에서 디스크 사용량 크게 절감)
Compress=yes

# 디스크 사용량 상한 및 최소 여유 공간 보장
SystemMaxUse=2G
SystemKeepFree=5G
SystemMaxFileSize=128M

# 최대 보관 기간 (예: 30일)
MaxRetentionSec=30day

# 과도한 로그 폭주(log flood) 제한: 30초당 10000건 초과 시 드롭
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

설정 적용:

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

디스크가 급하게 부족할 때는 아래 명령으로 즉시 정리할 수 있습니다.

```bash
# 최근 7일 이전 로그 삭제
sudo journalctl --vacuum-time=7d

# 전체 크기를 500MB 이하로 축소
sudo journalctl --vacuum-size=500M
```

---

## 11.4 `logrotate`로 텍스트 로그 로테이션

Nginx, Apache, MySQL, 자체 애플리케이션처럼 `/var/log/` 아래 평문 파일로 로그를 기록하는 서비스는 **`logrotate`**가 주기적으로 파일을 회전·압축·삭제합니다. Ubuntu 24.04와 RHEL 9+에서는 보통 `systemd` 타이머(`logrotate.timer`)가 하루 한 번 `logrotate`를 실행합니다.

### 1. 실전 애플리케이션 설정 예시

`/etc/logrotate.d/myapp`:

```text
/var/log/myapp/*.log {
    daily
    rotate 14
    maxsize 100M
    missingok
    notifempty
    compress
    delaycompress
    dateext
    dateformat -%Y%m%d
    create 0640 myapp adm
    sharedscripts
    postrotate
        # 서비스가 로그 파일 핸들을 새로 열도록 reload/USR1 시그널 전송
        /bin/systemctl reload myapp.service > /dev/null 2>&1 || true
    endscript
}
```

### 2. 핵심 지시어 해설

| 지시어 | 의미와 실무 포인트 |
| :--- | :--- |
| `daily` / `weekly` | 로테이션 주기 |
| `rotate 14` | 최대 14세대 보관 후 가장 오래된 파일 삭제 |
| `maxsize 100M` | 주기가 되지 않았더라도 100MB 초과 시 즉시 로테이션 (폭주 대비) |
| `missingok` | 대상 로그 파일이 없어도 에러 없이 통과 |
| `notifempty` | 빈 파일은 로테이션하지 않음 |
| `compress` + `delaycompress` | 직전 세대(`.1`)는 압축하지 않고 두고, 그 이전 세대부터 gzip 압축 (열린 파일 손상 방지) |
| `sharedscripts` | 와일드카드(`*.log`)로 여러 파일이 매칭되어도 `postrotate`를 **딱 한 번**만 실행 |
| `create 0640 myapp adm` | 새 로그 파일 생성 시 소유자·그룹·권한 명시 |
| `copytruncate` | 시그널 재오픈을 지원하지 않는 레거시 앱용(복사 후 원본 비움 — **미세 로그 유실 가능성** 있음) |

### 3. Dry-run 검증과 강제 실행

새로 작성한 `logrotate` 설정은 반드시 **`-d`(debug / dry-run)** 모드로 사전 검증하십시오.

```bash
# 실제 변경 없이 동작 시뮬레이션
sudo logrotate -d /etc/logrotate.d/myapp

# 문법 및 권한 확인 후 1회 강제 실행 (-f: force, -v: verbose)
sudo logrotate -fv /etc/logrotate.d/myapp

# logrotate 타이머 상태 확인
systemctl status logrotate.timer
```

> **주의**: `postrotate`에서 시그널을 보내지 않거나 잘못된 PID 파일을 참조하면, 파일 이름은 `app.log.1`로 바뀌었는데 프로세스는 **여전히 삭제된 inode에 로그를 계속 기록**해 `df -h`는 100%인데 `du -sh`에는 잡히지 않는 유령 용량 문제가 발생합니다. 이 경우 `sudo lsof +L1`으로 삭제된 채 열려 있는 파일을 찾을 수 있습니다.

---

## 11.5 중앙 로그 수집으로의 확장 관점

단일 서버에서는 `journalctl`과 `logrotate`로 충분하지만, 서버가 5대 이상으로 늘어나면 SSH로 일일이 접속해 로그를 뒤지는 방식은 한계에 부딪힙니다.

- **`rsyslog` 원격 포워딩**: TCP + TLS로 중앙 로그 서버에 실시간 전송
- **경량 에이전트 스택**: Promtail/Alloy → **Grafana Loki**, 또는 Filebeat/Vector → OpenSearch/Elasticsearch
- **구조화 로깅**: 애플리케이션이 자유 형식 문자열 대신 JSON 한 줄로 `stdout`에 출력하면, 수집·검색·알림 규칙 작성이 훨씬 정확해집니다.

---

## 요약

- 현대 Linux는 **`systemd-journald`**로 커널·서비스 로그를 구조화 수집하며, `journalctl -u`, `--since`, `-p err`, `-b -1` 옵션으로 장애 원인을 빠르게 좁혀 나갈 수 있습니다.
- 운영 서버에서는 `/etc/systemd/journald.conf.d/10-limits.conf`에 `Storage=persistent`, `SystemMaxUse`, `MaxRetentionSec`를 지정해 로그 유실과 디스크 고갈을 동시에 예방합니다.
- `/var/log/` 아래 텍스트 로그는 **`logrotate`**로 주기·크기(`maxsize`)·보존 세대(`rotate`)·압축(`delaycompress`)을 제어하고, `sharedscripts` + `postrotate`로 파일 디스크립터를 안전하게 재오픈합니다.
- 새 `logrotate` 정책은 반드시 `logrotate -d`로 dry-run 검증하고, `df`와 `du`가 어긋날 때는 `lsof +L1`로 삭제된 열린 로그 파일을 점검하십시오.

## 연습문제

1. `journalctl --list-boots`와 `journalctl -b -p err --no-pager`를 실행해 현재 부팅 중 발생한 오류 메시지를 확인하고, 특정 서비스(`ssh` 또는 `nginx`)의 최근 30분 로그를 JSON 형식으로 출력해 보십시오.
2. `journalctl --disk-usage`로 현재 사용량을 확인한 뒤, 2GB 상한과 30일 보관 기간을 적용하는 `/etc/systemd/journald.conf.d/10-limits.conf` 파일을 작성하십시오.
3. 가상의 애플리케이션 로그 `/var/log/demoapp/*.log`를 매일·100MB 초과 시 로테이션하고 14세대 보관하며 gzip 압축하는 `logrotate` 설정을 작성한 뒤, `logrotate -d` 출력으로 동작을 검증하십시오.
4. `copytruncate` 방식과 `postrotate` 시그널(`reload`/`USR1`) 방식의 차이와, 전자가 미세한 로그 유실을 유발할 수 있는 이유를 설명하십시오.

---

[◀ 이전: 10장. 방화벽: nftables와 ufw](ch10-방화벽_nftables_ufw.md) | [📖 목차](00-목차.md) | [다음: 12장. 스케줄링: cron과 systemd 타이머 ▶](ch12-스케줄링_cron과systemd타이머.md)
