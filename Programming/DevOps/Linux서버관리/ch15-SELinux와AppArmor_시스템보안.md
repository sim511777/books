# 15장. SELinux와 AppArmor 시스템 보안

[◀ 이전: 14장. Nginx 리버스 프록시와 TLS](ch14-Nginx리버스프록시와TLS.md) | [📖 목차](00-목차.md) | [다음: 16장. 백업, 복구와 재해 대응 ▶](ch16-백업_복구와재해대응.md)

---

전통적인 리눅스 권한(`rwx`, 소유자/그룹)은 **임의적 접근 제어(DAC, Discretionary Access Control)** 모델이다. root 권한이 탈취되거나 웹 애플리케이션이 취약점으로 침해되면 공격자가 시스템 전체 파일과 네트워크에 접근할 수 있다. **강제적 접근 제어(MAC, Mandatory Access Control)** 는 커널 수준에서 프로세스가 접근할 수 있는 파일, 포트, 기능을 엄격히 제한해 피해 반경(Blast Radius)을 최소화한다.

이 장에서는 RHEL 계열의 **SELinux**, Ubuntu 계열의 **AppArmor**, 커널 네트워크·보안 파라미터를 강화하는 **`sysctl` 하드닝**, 그리고 무차별 대입 공격을 자동 차단하는 **`fail2ban`** 을 실무 중심으로 다룬다.

---

## 15.1 SELinux 핵심 개념과 실전 운영 (RHEL 9+)

SELinux는 파일, 디렉터리, 프로세스, 포트 등 모든 시스템 객체에 **보안 컨텍스트(Security Context)** 레이블을 부여하고 정책 규칙에 따라 접근을 통제한다.

### 15.1.1 동작 모드 확인과 전환

| 모드 | 동작 | 용도 |
| --- | --- | --- |
| **Enforcing** | 정책 위반 차단 및 로그 기록 | 프로덕션 기본(권장) |
| **Permissive** | 차단하지 않고 로그만 기록 | 정책 테스트 및 트러블슈팅 |
| **Disabled** | SELinux 비활성화 | 비권장(재활성화 시 전체 파일 재레이블링 필요) |

```bash
# 현재 상태 및 모드 확인
sestatus
getenforce

# 런타임 임시 전환 (재부팅 시 원복)
sudo setenforce 0   # Permissive
sudo setenforce 1   # Enforcing
```

영구 설정은 `/etc/selinux/config`의 `SELINUX=enforcing` 항목으로 관리한다.

> **주의:** 문제가 생겼다고 습관적으로 `setenforce 0`을 영구 방치하지 말 것. 차단 원인 로그를 확인하고 **컨텍스트·부울·포트 레이블을 정확히 수정**하는 것이 원칙이다.

### 15.1.2 보안 컨텍스트 조회와 영구 변경

`-Z` 옵션으로 프로세스, 파일, 포트의 컨텍스트(`user:role:type:level`)를 확인한다. 실무에서는 대부분 세 번째 필드인 **Type(`httpd_t`, `httpd_sys_content_t` 등)** 을 다룬다.

```bash
ls -Z /var/www/html
ps -eZ | grep nginx
sudo semanage port -l | grep http_port_t
```

예를 들어 웹 루트를 기본 `/var/www/html` 대신 `/srv/webapp`으로 옮겨 Nginx가 `403 Forbidden`을 반환한다면, 파일 컨텍스트 규칙을 영구 등록하고 복원(`restorecon`)해야 한다.

```bash
# 필요 도구 설치 (RHEL 9)
sudo dnf install -y policycoreutils-python-utils setroubleshoot-server

# 1. 영구 컨텍스트 규칙 추가
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/webapp(/.*)?"

# 2. 실제 파일시스템에 레이블 적용
sudo restorecon -Rv /srv/webapp

# 참고: chcon은 임시 변경이며 restorecon 실행 시 사라지므로 운영에 사용하지 않는다.
```

### 15.1.3 SELinux 부울(Boolean)과 비표준 포트 허용

SELinux는 자주 쓰이는 정책 스위치를 **부울(Boolean)** 로 제공한다.

```bash
# Nginx/Apache 관련 부울 확인
getsebool -a | grep httpd

# 리버스 프록시가 백엔드 TCP 포트로 연결할 수 있도록 영구 허용 (-P)
sudo setsebool -P httpd_can_network_connect on

# Nginx를 비표준 포트(8443)에서 리슨하도록 허용
sudo semanage port -a -t http_port_t -p tcp 8443
```

### 15.1.4 거부 로그(AVC Denial) 분석

차단 원인은 `/var/log/audit/audit.log`에 `avc: denied`로 기록된다.

```bash
# 최근 AVC 거부 이벤트 조회
sudo ausearch -m AVC -ts recent

# 사람이 읽기 쉬운 해결 가이드 확인
sudo sealert -a /var/log/audit/audit.log | head -n 40
```

`audit2allow`는 원인 분석용으로 활용하되, 생성된 커스텀 모듈을 무작정 `semodule -i`로 설치하면 지나치게 넓은 권한을 허용할 수 있으므로 반드시 `.te` 파일 내용을 검토해야 한다.

---

## 15.2 AppArmor 핵심 개념과 운영 (Ubuntu 24.04)

Ubuntu는 파일 경로 기반(Path-based) MAC 시스템인 **AppArmor**를 기본 탑재한다. SELinux처럼 파일시스템 확장 속성에 레이블을 붙이지 않고, `/etc/apparmor.d/` 아래의 텍스트 프로파일로 프로그램별 접근 경로와 기능을 정의한다.

```bash
# 현재 로드된 프로파일과 모드 확인
sudo aa-status

# 추가 관리 도구 설치
sudo apt install -y apparmor-utils
```

프로파일 동작 모드는 두 가지다.

- **Enforce**: 프로파일에 없는 접근을 차단하고 로그 기록
- **Complain**: 차단하지 않고 위반 사항만 기록(개발·튜닝 단계)

```bash
# 특정 프로파일을 complain 모드로 전환
sudo aa-complain /usr/sbin/nginx

# 다시 enforce 모드로 전환
sudo aa-enforce /usr/sbin/nginx

# 커널/저널 로그에서 AppArmor 거부 이벤트 확인
sudo journalctl -k -g "apparmor=\"DENIED\"" --since "1 hour ago"

# 로그를 기반으로 대화형 프로파일 보완
sudo aa-logprof
```

| 비교 항목 | SELinux (RHEL 9+) | AppArmor (Ubuntu 24.04) |
| --- | --- | --- |
| 접근 제어 기준 | 보안 레이블(Type/Inode) | 파일 경로(Path) |
| 학습 곡선 | 상대적으로 높음 | 상대적으로 낮음 |
| 이동/링크 파일 보호 | 강력(레이블 유지) | 경로 변경 시 프로파일 갱신 필요 |
| 기본 활성화 | Enforcing | Enforce (일부 데몬 중심) |

---

## 15.3 커널 보안 하드닝 (`sysctl`)

`/etc/sysctl.d/`에 독립 drop-in 파일을 생성해 네트워크 스푸핑 방지, SYN Flood 완화, 커널 정보 노출 차단을 적용한다.

```bash
sudo tee /etc/sysctl.d/99-security-hardening.conf > /dev/null <<'EOF'
# IP 스푸핑 방지 (Reverse Path Filtering)
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# ICMP 리다이렉트 및 소스 라우팅 차단
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_redirects = 0

# SYN Flood 완화 및 백로그 여유 확보
net.ipv4.tcp_syncookies = 1
net.core.somaxconn = 4096

# 커널 포인터 및 dmesg 비특권 접근 제한
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1

# 하드링크/심볼릭 링크 하이재킹 방지
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
EOF

# 변경 사항 즉시 적용 및 확인
sudo sysctl --system
sudo sysctl net.ipv4.tcp_syncookies kernel.dmesg_restrict
```

> **주의:** 라우터·NAT 게이트웨이나 비대칭 라우팅을 사용하는 멀티 NIC 서버에서 `rp_filter = 1`(엄격 모드)을 켜면 정상 패킷이 드롭될 수 있다. 이런 환경에서는 `2`(느슨한 모드)를 검토한다.

---

## 15.4 `fail2ban`으로 무차별 대입 공격 자동 차단

`fail2ban`은 SSH나 Nginx 로그를 실시간으로 감시해 일정 횟수 이상 인증에 실패한 IP를 `nftables`/`iptables` 규칙으로 일시 차단한다.

```bash
# 설치 및 활성화
sudo apt install -y fail2ban        # Ubuntu
# sudo dnf install -y epel-release && sudo dnf install -y fail2ban  # RHEL 9

# 기본 jail.conf는 직접 수정하지 않고 jail.local에 오버라이드한다.
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 ::1

# Ubuntu 24.04 등 journald 전용 환경
backend = systemd

[sshd]
enabled = true
port    = ssh
mode    = aggressive
EOF

sudo systemctl enable --now fail2ban
```

운영 상태 확인 및 오탐 차단 해제:

```bash
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd unbanip 203.0.113.45
```

출력 예시:

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 2
|  |- Total failed:     41
|  `- Journal matches:  _SYSTEMD_UNIT=sshd.service + _COMM=sshd
`- Actions
   |- Currently banned: 1
   |- Total banned:     6
   `- Banned IP list:   198.51.100.77
```

---

## 15.5 실무 보안 점검 루틴과 베스트 프랙티스

- **심층 방어(Defense in Depth)**: MAC(SELinux/AppArmor)은 방화벽(`nftables`/`ufw`), SSH 키 인증, 최소 권한 `sudo`, 정기 보안 패치를 대체하는 것이 아니라 **함께** 적용하는 마지막 안전망이다.
- **정기 취약점·권한 점검**: SUID/SGID 바이너리 변경, 비어 있는 비밀번호 계정, 불필요한 열린 포트를 주기적으로 스캔한다.
  ```bash
  # SUID 설정 파일 목록 점검
  sudo find / -xdev -perm -4000 -type f 2>/dev/null
  # 현재 외부에 노출된 리슨 소켓 확인
  sudo ss -tulnp
  ```
- **자동 보안 업데이트**: Ubuntu는 `unattended-upgrades`, RHEL은 `dnf-automatic`을 구성해 긴급 커널/OpenSSL 패치가 누적되지 않도록 한다.
- **변경 추적**: `/etc/sysctl.d/`, `/etc/fail2ban/jail.local`, SELinux 커스텀 정책 명령은 Ansible 등의 IaC 저장소에 기록해 서버 재구축 시 동일하게 재현 가능하도록 관리한다.

---

## 요약

- SELinux(RHEL)는 보안 컨텍스트 레이블과 부울(`setsebool -P`), 포트 레이블(`semanage port`)로 프로세스 권한을 강제하며, `ausearch`/`sealert`로 차단 원인을 추적한다.
- AppArmor(Ubuntu)는 파일 경로 기반 프로파일로 동작하며 `aa-status`, `aa-complain`/`aa-enforce`, `aa-logprof`로 관리한다.
- `/etc/sysctl.d/99-security-hardening.conf`로 스푸핑 방지, SYN 쿠키, `dmesg`/`kptr` 노출 제한 같은 커널 보안을 표준화할 수 있다.
- `fail2ban`은 `backend = systemd`와 `jail.local` 설정으로 SSH 등 외부 노출 서비스의 무차별 대입 공격을 자동 차단한다.

## 연습문제

1. RHEL 9에서 Nginx 웹 루트를 `/data/www`로 변경한 뒤 `403 Forbidden`이 발생했다. 파일 권한(`chmod`/`chown`)은 정상이다. SELinux를 끄지 않고 영구적으로 해결하는 명령어 절차를 작성하라.
2. `chcon`으로 파일의 SELinux 컨텍스트를 변경했을 때 발생할 수 있는 운영상 문제점을 설명하고, 이를 대체하는 표준 명령어를 제시하라.
3. Ubuntu 24.04에서 `apparmor`가 특정 데몬을 차단하고 있는지 로그에서 확인하고, `complain` 모드에서 프로파일을 보완한 뒤 다시 `enforce` 모드로 전환하는 절차를 정리하라.
4. `fail2ban` 설정 시 `/etc/fail2ban/jail.conf` 대신 `/etc/fail2ban/jail.local`을 사용해야 하는 이유와, 관리자 사무실 IP가 실수로 차단되었을 때 즉시 해제하고 재차단을 방지하는 방법을 설명하라.

---

[◀ 이전: 14장. Nginx 리버스 프록시와 TLS](ch14-Nginx리버스프록시와TLS.md) | [📖 목차](00-목차.md) | [다음: 16장. 백업, 복구와 재해 대응 ▶](ch16-백업_복구와재해대응.md)
