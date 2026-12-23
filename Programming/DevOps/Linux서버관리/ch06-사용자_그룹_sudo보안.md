# 6장. 사용자, 그룹, sudo 보안

[◀ 이전: 5장. systemd와 서비스 관리](ch05-systemd와서비스관리.md) | [📖 목차](00-목차.md) | [다음: 7장. 디스크 파티션, LVM, 마운트 ▶](ch07-디스크파티션_LVM_마운트.md)

---

리눅스 서버 침해 사고에서 가장 흔하게 발견되는 원인 중 하나는 **과도한 권한 부여**입니다. 모든 운영자가 `root` 계정을 공유하거나, 웹 애플리케이션이 root 권한으로 실행되거나, `NOPASSWD: ALL`을 무분별하게 허용하면 단 하나의 계정·취약점 탈취가 서버 전체 장악으로 직결됩니다.

이 장에서는 리눅스 계정 데이터베이스 구조(`/etc/passwd`, `/etc/shadow`, `/etc/group`), 안전한 사용자·서비스 계정 생성과 수명주기 관리, `sudo`와 `visudo`를 이용한 최소 권한 위임, 감사 로깅, 그리고 PAM 기반 패스워드·잠금 정책까지 실무 보안 기준에 맞춰 다룹니다.

---

## 6.1 계정 및 그룹 데이터베이스 구조

리눅스는 사용자·그룹 정보를 `/etc/` 아래의 평문 파일(로컬 인증 기준)에 저장하며, 각 파일은 엄격한 권한으로 보호됩니다.

| 파일 경로 | 권한 (일반 기준) | 저장 정보 |
|-----------|------------------|-----------|
| `/etc/passwd` | `0644` (`root:root`) | 사용자명, UID, GID, 설명, 홈 디렉터리, 로그인 셸 |
| `/etc/shadow` | `0640` (`root:shadow` 또는 `0000` RHEL) | 해시된 패스워드, 마지막 변경일, 만료/잠금 정책 |
| `/etc/group` | `0644` (`root:root`) | 그룹명, GID, 보조 그룹 멤버 목록 |
| `/etc/gshadow` | `0640` (`root:shadow`) | 그룹 패스워드 및 그룹 관리자 정보 |

### 6.1.1 `/etc/passwd`와 `/etc/shadow` 필드 해석

```text
# /etc/passwd 예시
deploy:x:1001:1001:Deploy Operator:/home/deploy:/bin/bash
nginx:x:998:998:nginx user:/nonexistent:/usr/sbin/nologin
```

`deploy:x:1001:1001:Deploy Operator:/home/deploy:/bin/bash`의 7개 필드는 순서대로 `사용자명:패스워드 자리표시자(x=shadow 사용):UID:기본 GID:GECOS(설명):홈 디렉터리:로그인 셸`입니다.

UID 대역은 배포판 관례에 따라 역할을 구분합니다.

- `0`: `root` (슈퍼유저)
- `1 ~ 999`: 시스템/서비스 계정 (Ubuntu/RHEL 공통 현대 기준, 데몬 전용)
- `1000+`: 일반 로그인 사용자 계정

```text
# /etc/shadow 예시
deploy:$y$j9T$AbCdEf...$HashValueHere:20145:0:99999:7:::
```

- `$y$` 접두사는 현대 Ubuntu 24.04/RHEL 9 기본 해시 알고리즘인 **yescrypt**(또는 `$6$` SHA-512)를 뜻합니다.
- 패스워드 필드가 `!` 또는 `*`로 시작하면 패스워드 로그인이 비활성화(잠김)된 계정입니다.
- 이어지는 숫자는 `마지막 변경일(epoch 일수):최소 사용일:최대 사용일:만료 경고일:비활성 유예일:계정 만료일`을 의미합니다.

> [!CAUTION]
> `/etc/passwd`나 `/etc/shadow`를 `vi` 등으로 직접 편집하지 마세요. 문법 오류 한 줄로 모든 사용자의 로그인이 불가능해질 수 있습니다. 항상 `useradd`, `usermod`, `passwd`, `chage` 또는 잠금을 지원하는 `vipw`/`vigr`를 사용해야 합니다.

---

## 6.2 사용자·그룹 수명주기 관리

### 6.2.1 운영자 계정과 서비스 계정 생성

사람이 로그인하는 운영자 계정과 데몬이 실행되는 **서비스 계정(System Account)**은 명확히 분리해서 생성해야 합니다.

```bash
# 1. 운영자 계정 생성 (홈 디렉터리 생성, bash 셸, 보조 그룹 sudo/adm 추가)
# Ubuntu/Debian 계열: sudo 그룹 / RHEL 계열: wheel 그룹
sudo useradd -m -s /bin/bash -G sudo -c "Kim Minji - SRE" minji

# 패스워드 설정 (SSH 키 전용 운영 시 생략하거나 잠금 유지)
sudo passwd minji

# 2. 서비스 전용 계정 생성 (UID < 1000, 홈 없음, 로그인 셸 차단)
sudo useradd --system --no-create-home --shell /usr/sbin/nologin \
  --comment "MyApp Service Account" myapp

# 3. 그룹 생성 및 보조 그룹 추가 (반드시 -aG 사용!)
sudo groupadd -g 2050 app-readonly
sudo usermod -aG app-readonly minji

# 계정 정보 확인
id minji
# 출력: uid=1001(minji) gid=1001(minji) groups=1001(minji),27(sudo),2050(app-readonly)
```

> [!WARNING]
> **`usermod -G`와 `usermod -aG`의 차이:** `-a`(append) 없이 `sudo usermod -G app-readonly minji`를 실행하면 기존에 속해 있던 `sudo` 등 **모든 보조 그룹에서 즉시 제외**됩니다. 운영 중 관리자 권한을 잃는 가장 흔한 실수입니다.

### 6.2.2 패스워드 만료·잠금·오프보딩(퇴사자 처리)

퇴사자나 사용하지 않는 계정을 즉시 삭제하면 파일 소유권이 숫자 UID로만 남아 감사 추적이 어려워질 수 있습니다. 먼저 계정을 잠그고 권한을 회수한 뒤, 소유 파일을 이관하고 최종 정리합니다.

```bash
# 패스워드 정책 조회 및 변경 (최대 90일, 변경 최소 1일, 만료 14일 전 경고)
sudo chage -l minji
sudo chage -M 90 -m 1 -W 14 minji

# 안전한 오프보딩(계정 비활성화) 절차
sudo usermod -L -e 1 -s /usr/sbin/nologin minji   # 패스워드 잠금 + 즉시 만료 + 셸 차단
sudo pkill -u minji                                # 현재 실행 중인 세션/프로세스 종료
sudo gpasswd -d minji sudo                         # 관리자 그룹에서 제거

# 해당 사용자가 소유한 파일 검색 (삭제 전 이관 여부 확인)
sudo find / -xdev -user minji -ls 2>/dev/null

# 완전히 정리할 때 (홈 디렉터리 및 메일 스풀 포함 삭제)
sudo userdel -r minji
```

---

## 6.3 `sudo`와 최소 권한 원칙

`sudo`(superuser do)는 `root` 패스워드를 공유하지 않고도 **허가된 사용자에게 특정 명령만, 기록(감사 로그)을 남기며 실행**하도록 위임하는 도구입니다.

### 6.3.1 `visudo`와 `/etc/sudoers.d/` 분리 관리

`/etc/sudoers` 원본을 직접 수정하지 말고, `/etc/sudoers.d/` 아래에 목적별 파일을 `visudo -f`로 생성·검증하세요. `visudo`는 저장 직전에 문법 검사를 수행해 오류가 있으면 저장을 거부합니다.

```bash
# 파일 권한은 반드시 0440 (root:root)
sudo visudo -f /etc/sudoers.d/20-webops
```

```text
# /etc/sudoers.d/20-webops
# 기본 보안 강화 옵션
Defaults    use_pty
Defaults    logfile="/var/log/sudo.log"
Defaults    log_input, log_output
Defaults    timestamp_timeout=5
Defaults    env_reset
Defaults    secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

# 명령 별칭으로 허용 범위 명시 (와일드카드 남용 금지)
Cmnd_Alias  NGINX_OPS = /usr/bin/systemctl reload nginx, \
                        /usr/bin/systemctl restart nginx, \
                        /usr/bin/systemctl status nginx, \
                        /usr/sbin/nginx -t

# webops 그룹에만 최소 명령 허용
%webops     ALL=(root) NGINX_OPS
```

주요 `Defaults` 옵션의 보안 효과:

- `use_pty`: sudo 실행 시 의사 터미널(PTY)을 강제해 백그라운드 프로세스의 터미널 하이재킹 방지
- `timestamp_timeout=5`: 인증 캐시 유효 시간을 5분으로 단축 (기본값 15분)
- `env_reset` + `secure_path`: 호출자가 조작한 `PATH`나 `LD_PRELOAD` 등의 환경 변수 유입 차단
- `logfile` / `log_input, log_output`: 실행 명령과 입출력 세션을 기록하여 감사 추적 확보 (`sudoreplay`로 재생 가능)

문법 전체 검증 및 자신의 현재 권한 확인:

```bash
# 전체 sudoers 파일 문법 검증
sudo visudo -c

# 현재 사용자가 실행할 수 있는 sudo 권한 조회
sudo -l
```

### 6.3.2 위험한 `sudo` 규칙과 우회(Escape) 방지

많은 관리자가 편의를 위해 아래처럼 규칙을 작성하지만, 이는 사실상 **`root` 전체 권한을 넘겨주는 것과 동일**합니다.

| 위험한 규칙 | 위험 이유 | 안전한 대안 |
|-------------|-----------|-------------|
| `%dev ALL=(ALL) NOPASSWD: /usr/bin/vim /etc/nginx/*` | `vim` 내부에서 `:!bash` 실행 시 즉시 root 셸 획득 | `sudoedit /etc/nginx/conf.d/app.conf` 사용 (에디터는 일반 권한으로 실행) |
| `%ops ALL=(ALL) /usr/bin/less /var/log/*` | `less` 내부에서 `!/bin/sh`로 셸 탈출 가능 | `adm` 그룹 멤버십 부여 (sudo 없이 로그 읽기) |
| `%ops ALL=(ALL) /usr/bin/find /var/log/*` | `-exec /bin/sh \;` 옵션으로 root 명령 실행 | 구체적인 읽기 전용 래퍼 스크립트 허용 |
| `deploy ALL=(ALL) NOPASSWD: ALL` | CI/CD 키 유출 시 서버 전체 즉시 장악 | 배포에 필요한 정확하고 고정된 명령/인자만 허용 |

> [!TIP]
> **설정 파일 수정 위임에는 항상 `sudoedit`(`sudo -e`)를 사용하세요.** `sudoedit`은 대상 파일을 임시 복사해 **호출자 본인의 일반 권한**으로 편집기를 띄운 뒤, 편집이 끝나면 내용만 원본 파일에 덮어씁니다. 따라서 편집기 내부의 셸 탈출이나 플러그인 취약점이 root 권한으로 이어지지 않습니다.

---

## 6.4 로그인 정책과 PAM 보안 기초

리눅스 인증·계정·세션 정책은 **PAM(Pluggable Authentication Modules)**이 담당합니다.

- Ubuntu 24.04: `/etc/pam.d/common-auth`, `/etc/pam.d/common-password`
- RHEL 9: `authselect` 도구를 통한 `/etc/pam.d/system-auth`, `/etc/pam.d/password-auth`

실무에서 자주 적용하는 두 가지 핵심 통제는 다음과 같습니다.

### 6.4.1 `root` 직접 로그인 제한과 패스워드 복잡도

1. SSH에서는 `PermitRootLogin no`로 원격 root 로그인을 차단하고, 운영자는 개인 계정 로그인 후 `sudo`를 사용합니다. (9장에서 상세히 다룹니다.)
2. `libpam-pwquality`(Ubuntu) / `pam_pwquality`(RHEL 9 기본 포함)를 이용해 `/etc/security/pwquality.conf`에서 최소 길이와 복잡도를 강제합니다.

```ini
# /etc/security/pwquality.conf
minlen = 14
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
maxrepeat = 3
dictcheck = 1
```

### 6.4.2 반복 실패 계정 잠금 (`faillock`)

무차별 대입 공격에 대비해 5회 연속 실패 시 15분간 계정을 잠그려면 `/etc/security/faillock.conf`를 설정합니다.

```ini
# /etc/security/faillock.conf
deny = 5
fail_interval = 900
unlock_time = 900
```

실패 기록 조회 및 잠금 해제:

```bash
# 특정 사용자의 실패 이력 확인
sudo faillock --user minji

# 잠금 수동 해제
sudo faillock --user minji --reset
```

---

## 6.5 계정 보안 감사 체크리스트

정기 보안 점검 시 다음 명령으로 비정상 계정이 없는지 확인하세요.

```bash
# UID가 0인 계정 확인 (root 외에 다른 계정이 있으면 즉시 조사!)
awk -F: '$3 == 0 {print $1}' /etc/passwd

# 패스워드가 비어 있는 계정 확인
sudo awk -F: '($2 == "" ) {print $1}' /etc/shadow

# 현재 로그인된 사용자와 최근 로그인 이력 확인
who
last -n 10
lastlog -t 30   # 최근 30일 이내 로그인 기록
```

---

## 요약

- 사람(운영자) 계정과 데몬(서비스) 계정은 명확히 분리하세요. 서비스 계정은 `--system --no-create-home --shell /usr/sbin/nologin`으로 생성합니다.
- 그룹을 추가할 때는 기존 그룹이 덮어써지지 않도록 반드시 **`usermod -aG`**를 사용합니다.
- `sudo` 설정은 `/etc/sudoers.d/`에 분리해 `visudo -f`로 편집·검증하고, `use_pty`, `logfile`, `timestamp_timeout`으로 감사와 보안을 강화합니다.
- `vim`, `less`, `find` 같은 대화형·명령 실행 도구를 `sudo`에 직접 허용하지 말고 `sudoedit`과 최소 명령 위임을 사용하세요.
- 퇴사자·불용 계정은 즉시 잠금/만료 처리하고 소유 파일을 점검한 뒤 정리합니다.

---

## 연습문제

1. 로그인 불가 서비스 계정 `appworker`를 생성하고, `id appworker` 및 `getent passwd appworker`로 UID 대역과 셸이 올바르게 설정되었는지 확인하세요.
2. `sudo groupadd webops` 후 테스트 사용자 `tester`를 만들고, `usermod -aG webops tester`로 추가한 뒤 `/etc/sudoers.d/20-webops`에 `systemctl status nginx`와 `nginx -t`만 허용하는 규칙을 작성하고 `visudo -c`로 검증하세요.
3. `tester` 계정으로 전환(`su - tester`)하여 `sudo -l`로 허용 명령 목록을 확인하고, 허용되지 않은 명령(예: `sudo cat /etc/shadow`)이 차단되는지 테스트하세요.
4. 서버에서 UID가 0인 계정 목록과 `sudo` / `wheel` 그룹에 속한 전체 멤버 목록을 한 줄 명령으로 추출해 점검하세요.

---

[◀ 이전: 5장. systemd와 서비스 관리](ch05-systemd와서비스관리.md) | [📖 목차](00-목차.md) | [다음: 7장. 디스크 파티션, LVM, 마운트 ▶](ch07-디스크파티션_LVM_마운트.md)
