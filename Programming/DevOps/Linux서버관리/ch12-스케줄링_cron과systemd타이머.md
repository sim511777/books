# 12장. 스케줄링: cron과 systemd 타이머

[◀ 이전: 11장. 로그 관리와 journald, logrotate](ch11-로그관리와journald_logrotate.md) | [📖 목차](00-목차.md) | [다음: 13장. 성능 모니터링과 병목 분석 ▶](ch13-성능모니터링과병목분석.md)

---

서버 운영에서는 데이터베이스 백업, 임시 파일 정리, TLS 인증서 갱신, 리포트 생성, 헬스 체크 같은 작업을 정해진 주기로 자동 실행해야 한다. 리눅스는 전통적인 **cron** 데몬부터 **anacron**, 일회성 예약 도구 **at**, 그리고 현대 배포판의 표준으로 자리 잡은 **systemd 타이머(timer)** 까지 다양한 스케줄링 도구를 제공한다.

이 장에서는 cron의 정확한 문법과 운영상 함정, systemd 타이머 유닛의 설계와 `OnCalendar` 표현식, 그리고 두 방식의 장단점을 비교해 실무에 적합한 선택 기준을 정리한다.

---

## 12.1 스케줄링 도구 한눈에 비교

| 도구 | 실행 단위 | 누락 작업 보완 | 리소스 제한 | 로그 추적 | 권장 용도 |
| --- | --- | --- | --- | --- | --- |
| **cron** | 사용자/시스템 crontab | 불가 | 별도 도구 필요 | syslog / 파일 리다이렉션 | 단순 반복 작업, 레거시 호환 |
| **anacron** | `/etc/anacrontab` | 가능(부팅 후) | 불가 | syslog | 상시 가동되지 않는 서버/노트북 |
| **at** | 일회성 작업 큐 | 부팅 후 실행 | 불가 | 메일 / 파일 | 한 번만 실행할 유지보수 작업 |
| **systemd 타이머** | `.timer` + `.service` | `Persistent=true` | cgroups 네이티브 지원 | `journalctl` 통합 | 프로덕션 서비스, 의존성/격리 필요 작업 |

> **팁:** Ubuntu 24.04 LTS와 RHEL 9 이상에서는 시스템 기본 작업(예: `apt-daily.timer`, `logrotate.timer`, `fstrim.timer`) 대부분이 이미 systemd 타이머로 전환되어 있다. 신규 프로덕션 자동화 작업은 systemd 타이머를 기본으로 고려하고, 간단한 사용자 스크립트는 cron을 병행하는 전략이 실용적이다.

---

## 12.2 cron 아키텍처와 crontab 문법

### 12.2.1 cron 데몬과 설정 파일 위치

배포판에 따라 데몬 이름이 다르다.

- **Ubuntu / Debian**: `cron` (`systemctl status cron`)
- **RHEL / Rocky Linux / AlmaLinux**: `crond` (`systemctl status crond`)

cron은 매분 다음 경로들을 확인하여 실행할 작업이 있는지 검사한다.

| 경로 | 형식 | 설명 |
| --- | --- | --- |
| `/var/spool/cron/crontabs/<user>` (Ubuntu) | 사용자 crontab | `crontab -e`로 관리, 사용자 필드 없음 |
| `/var/spool/cron/<user>` (RHEL) | 사용자 crontab | `crontab -e`로 관리, 사용자 필드 없음 |
| `/etc/crontab` | 시스템 crontab | **실행 사용자 필드 포함** |
| `/etc/cron.d/*` | 시스템 crontab 조각 | 패키지/Ansible 배포용, **사용자 필드 포함** |
| `/etc/cron.{hourly,daily,weekly,monthly}/` | 실행 스크립트 | `run-parts`로 일괄 실행(파일명에 `.` 금지) |

### 12.2.2 5필드 시간 표현식과 특수 문자열

```text
┌───────────── 분 (0 - 59)
│ ┌───────────── 시 (0 - 23)
│ │ ┌───────────── 일 (1 - 31)
│ │ │ ┌───────────── 월 (1 - 12 또는 jan - dec)
│ │ │ │ ┌───────────── 요일 (0 - 7, 0과 7은 일요일, sun - sat)
│ │ │ │ │
* * * * * [사용자명(/etc/cron.d 전용)] 명령어
```

자주 쓰이는 패턴은 다음과 같다.

| 표현식 | 의미 |
| --- | --- |
| `0 * * * *` | 매시 정각 |
| `*/15 * * * *` | 15분마다(0, 15, 30, 45분) |
| `30 3 * * *` | 매일 새벽 03:30 |
| `0 4 * * 1-5` | 평일(월~금) 새벽 04:00 |
| `0 2 1 * *` | 매월 1일 새벽 02:00 |
| `@reboot` | 시스템 부팅 시 1회 실행 |
| `@daily` | 매일 `0 0 * * *`와 동일 |

> **주의:** 일(day of month)과 요일(day of week)을 모두 `*`가 아닌 값으로 지정하면 cron은 **AND가 아니라 OR**로 해석한다. 예를 들어 `0 9 13 * 5`는 "13일이면서 금요일"이 아니라 "매월 13일 오전 9시 **또는** 매주 금요일 오전 9시"에 실행된다. 두 조건의 교집합이 필요하면 스크립트 내부에서 `date` 명령으로 요일을 한 번 더 확인해야 한다.

### 12.2.3 실전 crontab 관리와 `/etc/cron.d` 예제

사용자 crontab 조회·편집·삭제 명령이다.

```bash
# 현재 사용자의 crontab 편집
crontab -e

# 등록된 작업 목록 확인
crontab -l

# 특정 사용자 crontab 확인 (root 권한 필요)
sudo crontab -u appuser -l

# crontab 백업 후 파일로부터 복원
crontab -l > ~/crontab.bak
crontab ~/crontab.bak
```

배포 자동화에는 `crontab -e`보다 `/etc/cron.d/`에 독립 파일을 두는 방식이 훨씬 관리하기 쉽다.

```bash
sudo tee /etc/cron.d/db-maintenance > /dev/null <<'EOF'
# /etc/cron.d/db-maintenance
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""

# 매일 새벽 03:15 PostgreSQL 백업 (중복 실행 방지 및 로그 기록)
15 3 * * * postgres /usr/bin/flock -n /run/lock/pg-backup.lock /usr/local/bin/pg-backup.sh >> /var/log/pg-backup.log 2>&1
EOF

sudo chmod 644 /etc/cron.d/db-maintenance
sudo chown root:root /etc/cron.d/db-maintenance
```

> **주의:** `/etc/cron.d/` 아래 파일은 반드시 `0644` 권한, `root:root` 소유여야 하며 파일 끝에는 빈 줄(개행 문자)이 있어야 한다. 파일명에 `.`이 포함되어 있어도 `/etc/cron.d/`에서는 동작하지만, 일부 배포판 규칙과 혼동을 피하려면 하이픈(`-`)이나 밑줄(`_`)만 사용하는 것이 안전하다.

### 12.2.4 cron 운영 시 자주 겪는 함정

1. **최소 환경 변수 문제**: cron은 로그인 셸을 거치지 않으므로 `PATH`가 `/usr/bin:/bin` 정도로 제한된다. 스크립트와 명령어는 `/usr/local/bin/node`처럼 절대 경로를 사용하거나 crontab 상단에 `PATH`를 명시한다.
2. **`%` 문자 이스케이프**: crontab 명령어 줄에서 `%`는 줄바꿈(stdin 입력)으로 해석된다. `date +%Y-%m-%d`처럼 쓰면 오류가 발생하므로 `date +\%Y-\%m-\%d`로 이스케이프해야 한다.
3. **표준 출력/오류 처리**: `MAILTO`가 설정되어 있지 않거나 로컬 MTA가 없으면 출력이 유실되거나 `/var/mail`에 쌓인다. 반드시 `>> /var/log/job.log 2>&1` 또는 `logger -t job-name`으로 리다이렉션한다.
4. **작업 중복 실행(Overlapping)**: 이전 작업이 끝나기 전에 다음 주기가 도래하면 두 프로세스가 동시에 실행되어 DB 락이나 디스크 포화를 유발할 수 있다. `flock -n`을 습관화한다.
5. **접근 제어**: `/etc/cron.allow`가 존재하면 나열된 사용자만 cron을 사용할 수 있다. 없으면 `/etc/cron.deny`에 없는 사용자가 허용된다. 최소 권한 원칙에 따라 `/etc/cron.allow`에 허용 계정을 명시하는 것이 보안상 유리하다.

---

## 12.3 일회성 예약(at)과 anacron

한 번만 실행해야 하는 작업(예: 야간 커널 패치 후 재부팅, 임시 방화벽 규칙 해제)에는 `at`이 유용하다.

```bash
# Ubuntu 기준 설치 및 서비스 활성화
sudo apt install -y at
sudo systemctl enable --now atd

# 2시간 뒤 작업 예약
echo "/usr/local/bin/cleanup-temp.sh" | at now + 2 hours

# 특정 시각 예약
at 02:30 tomorrow <<'EOF'
/usr/local/bin/rotate-cache.sh >> /var/log/rotate-cache.log 2>&1
EOF

# 대기 중인 작업 확인 및 삭제
atq
atrm 3
```

실행 결과 예시:

```text
3       Tue May 12 02:30:00 2026 a admin
```

`anacron`은 상시 가동되지 않는 개발 장비나 가상머신에서 일/주/월 단위 작업이 누락되지 않도록 보완할 때 쓰인다. `/etc/anacrontab`에 지정된 지연 시간(분) 뒤에 스탬프 파일(`/var/spool/anacron/`)을 확인하여 누락된 작업을 한 번 실행한다.

---

## 12.4 systemd 타이머(timer) 심화

systemd 타이머는 실행할 **작업 정의(`.service`)** 와 **실행 시점 정의(`.timer`)** 를 두 개의 유닛 파일로 분리한다. 이름은 확장자만 다르고 동일하게 맞춘다(다른 이름을 쓰려면 `.timer`의 `Unit=` 옵션으로 지정).

### 12.4.1 단조 타이머 vs 실시간 타이머

| 유형 | 주요 옵션 | 기준 시각 | 용도 |
| --- | --- | --- | --- |
| **단조(Monotonic)** | `OnBootSec=`, `OnStartupSec=`, `OnUnitActiveSec=`, `OnUnitInactiveSec=` | 부팅 시점 또는 이전 유닛 실행 시점 | 부팅 후 5분 뒤, 완료 후 1시간마다 등 상대적 주기 |
| **실시간(Realtime)** | `OnCalendar=` | 벽시계(달력·시각) | 매일 03:30, 매주 월요일 09:00 등 고정 시각 |

### 12.4.2 OnCalendar 표현식과 검증 도구

systemd는 `systemd-analyze calendar` 명령으로 `OnCalendar` 표현식을 즉시 검증하고 다음 실행 시각을 미리 볼 수 있다.

```bash
systemd-analyze calendar --iterations=3 "Mon..Fri *-*-* 04:15:00 Asia/Seoul"
```

출력 예시:

```text
  Original form: Mon..Fri *-*-* 04:15:00 Asia/Seoul
Normalized form: Mon..Fri *-*-* 04:15:00 Asia/Seoul
    Next elapse: Tue 2026-05-12 04:15:00 KST
       From now: 12h left
       Iter. #2: Wed 2026-05-13 04:15:00 KST
       Iter. #3: Thu 2026-05-14 04:15:00 KST
```

자주 사용하는 축약 표현식:

| 표현식 | 의미 |
| --- | --- |
| `hourly` / `daily` / `weekly` / `monthly` | 매시간 / 매일 / 매주 / 매월 정각 |
| `*-*-* 02:30:00` | 매일 02:30:00 |
| `*:0/15` | 매시 0, 15, 30, 45분 |
| `Sun *-*-* 03:00:00` | 매주 일요일 03:00:00 |
| `*-*-01 00:10:00` | 매월 1일 00:10:00 |

### 12.4.3 실전 예제: 백업 서비스와 타이머 유닛 작성

매일 새벽 03:15에 실행되며, 서버 다운으로 놓친 작업은 복구 직후 자동 실행하고, 여러 서버가 동시에 스토리지에 몰리지 않도록 최대 10분의 랜덤 지연을 주는 프로덕션 타이머를 구성해 보자.

먼저 서비스 유닛(`/etc/systemd/system/app-backup.service`)을 만든다.

```ini
[Unit]
Description=Application data backup job
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=oneshot
User=backup
Group=backup
ExecStart=/usr/local/bin/app-backup.sh
# 리소스 과점 방지
Nice=10
IOSchedulingClass=idle
CPUQuota=50%
MemoryMax=1G
# 보안 샌드박싱
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/backups/app /var/log/app-backup
PrivateTmp=true
```

다음으로 타이머 유닛(`/etc/systemd/system/app-backup.timer`)을 작성한다.

```ini
[Unit]
Description=Run application backup daily at 03:15

[Timer]
OnCalendar=*-*-* 03:15:00
RandomizedDelaySec=10m
Persistent=true
AccuracySec=1m
Unit=app-backup.service

[Install]
WantedBy=timers.target
```

| 옵션 | 설명 |
| --- | --- |
| `Persistent=true` | 다운타임 중 놓친 마지막 실행 시점을 기록해 두었다가 부팅 후 즉시 실행 |
| `RandomizedDelaySec=10m` | thundering herd(동시 폭주)를 막기 위해 지정 시간 범위 내 무작위 지연 |
| `AccuracySec=1m` | 전력 절감과 실행 정밀도의 균형(기본값은 `1m`) |
| `Type=oneshot` | 작업이 끝날 때까지 유닛을 활성 상태로 유지하므로 중복 실행이 원천 차단됨 |

### 12.4.4 타이머 활성화, 모니터링, 수동 실행

```bash
# 유닛 파일 변경 반영 및 타이머 활성화
sudo systemctl daemon-reload
sudo systemctl enable --now app-backup.timer

# 모든 활성 타이머 목록 확인
systemctl list-timers --all

# 수동 즉시 실행 (타이머 주기를 기다리지 않고 테스트)
sudo systemctl start app-backup.service

# 실행 로그 및 종료 코드 확인
journalctl -u app-backup.service -n 50 --no-pager
```

`systemctl list-timers` 출력 예시:

```text
NEXT                        LEFT          LAST                        PASSED       UNIT              ACTIVATES
Tue 2026-05-12 03:21:14 KST 11h left      Mon 2026-05-11 03:18:42 KST 12h ago      app-backup.timer  app-backup.service
Tue 2026-05-12 04:00:00 KST 12h left      Mon 2026-05-11 04:00:12 KST 11h ago      logrotate.timer   logrotate.service
```

> **팁:** `systemctl start app-backup.timer`는 타이머를 활성화할 뿐 서비스를 바로 실행하지 않는다. 스크립트를 검증할 때는 반드시 `.service` 유닛을 직접 `start`해야 한다.

---

## 12.5 스케줄 작업 실패 알림과 운영 베스트 프랙티스

조용히 실패하는 배치 작업은 장애가 커질 때까지 발견되지 않는다. systemd에서는 `OnFailure=`를 이용해 실패 시 알림 유닛을 자동 호출할 수 있다.

```ini
# /etc/systemd/system/app-backup.service 의 [Unit] 섹션에 추가
OnFailure=notify-failure@%n.service
```

```ini
# /etc/systemd/system/notify-failure@.service
[Unit]
Description=Send failure alert for %i

[Service]
Type=oneshot
ExecStart=/usr/local/bin/send-webhook-alert.sh "systemd unit failed: %i"
```

실무 운영 체크리스트:

- **타임존 명시**: 서버 기본 타임존이 UTC인지 KST(`Asia/Seoul`)인지 `timedatectl`로 확인하고, 혼란을 줄이려면 모든 서버를 UTC로 통일한 뒤 필요 시 `OnCalendar`에 타임존을 명시한다.
- **멱등성(Idempotency)**: `Persistent=true`나 수동 재실행으로 작업이 두 번 실행되어도 데이터가 망가지지 않도록 스크립트를 멱등하게 설계한다.
- **동시 실행 방지**: cron에서는 `flock -n`, systemd에서는 `Type=oneshot`을 활용한다.
- **로그와 메트릭**: 실행 시작·종료 시각과 종료 코드를 남기고, 장시간 실행되거나 실패한 작업을 모니터링 시스템(Prometheus Textfile Collector, Dead Man's Snitch 등)과 연동한다.

---

## 요약

- cron은 설정이 간단하고 범용적이지만 환경 변수 제한, `%` 이스케이프, 중복 실행, 일/요일 OR 조건 같은 함정에 주의해야 한다.
- `/etc/cron.d/`에 독립 파일을 배포하고 `flock -n`과 출력 리다이렉션을 결합하면 cron 기반 운영 안정성을 높일 수 있다.
- 일회성 작업에는 `at`, 비정기 가동 시스템에는 `anacron`이 적합하다.
- systemd 타이머는 `Persistent=true`, `RandomizedDelaySec`, cgroups 리소스 제한, 보안 샌드박싱, `journalctl` 통합 로그, `OnFailure=` 알림을 기본 제공하여 현대 프로덕션 환경에 가장 적합하다.

## 연습문제

1. 매일 평일(월~금) 오전 06:30에 `/usr/local/bin/daily-report.sh`를 실행하되, 중복 실행을 막고 표준 출력/오류를 `/var/log/daily-report.log`에 누적 기록하는 `/etc/cron.d/daily-report` 파일을 작성하라.
2. `systemd-analyze calendar` 명령을 사용해 "매주 일요일과 수요일 오전 02:45(Asia/Seoul)"의 다음 5회 실행 일정을 검증하라.
3. 메모리 사용량을 최대 512MB로 제한하고, 서버 재부팅으로 놓친 실행을 복구 직후 수행하며, 최대 5분의 랜덤 지연을 적용한 `disk-report.service` 및 `disk-report.timer` 유닛 파일을 작성하고 활성화 절차를 정리하라.
4. `0 9 15 * 1` cron 표현식이 의도치 않은 시점에 실행되는 이유를 설명하고, "매월 15일이 월요일일 때만 오전 9시에 실행"하도록 개선한 방법을 제시하라.

---

[◀ 이전: 11장. 로그 관리와 journald, logrotate](ch11-로그관리와journald_logrotate.md) | [📖 목차](00-목차.md) | [다음: 13장. 성능 모니터링과 병목 분석 ▶](ch13-성능모니터링과병목분석.md)
