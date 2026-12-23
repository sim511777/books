# 9장. SSH 하드닝과 원격 관리

[◀ 이전: 8장. 네트워크 설정과 진단 도구](ch08-네트워크설정과진단도구.md) | [📖 목차](00-목차.md) | [다음: 10장. 방화벽: nftables와 ufw ▶](ch10-방화벽_nftables_ufw.md)

---

SSH(Secure Shell)는 Linux 서버 관리의 핵심 진입점이며, 동시에 인터넷에 노출된 서버에서 가장 먼저 자동화된 무차별 대입(brute-force) 공격을 받는 서비스입니다. 기본 설정 그대로 운영하면 비밀번호 추측 공격, 취약한 암호화 알고리즘, 과도한 권한 노출로 이어질 수 있습니다. 이 장에서는 **Ed25519 키 기반 인증**, OpenSSH 서버(`sshd_config.d`) 하드닝, 클라이언트 설정(`~/.ssh/config`)과 **`ProxyJump`**, SSH 터널링(포트 포워딩), 그리고 원격 접속 차단 사고를 예방하는 안전한 적용 절차를 다룹니다.

---

## 9.1 키 기반 인증과 Ed25519

비밀번호 인증은 추측 공격, 재사용 유출, 피싱에 취약합니다. 운영 서버의 기본 원칙은 **개인키/공개키 쌍**을 사용하고, 개인키는 반드시 패스프레이즈(passphrase)로 보호하며, `ssh-agent`에 올려 편의성과 보안을 동시에 챙기는 것입니다.

### 1. 왜 Ed25519인가?

| 알고리즘 | 보안 강도 / 특징 | 권장 여부 |
| :--- | :--- | :--- |
| `ed25519` | 타원곡선(Curve25519) 기반, 키가 짧고 빠르며 부채널 공격 저항성 우수 | **기본 권장** |
| `rsa` (4096비트) | 구형 장비·레거시 Git 호스트와 호환성 높음 | 호환성 필요 시만 |
| `ecdsa` | 구현 난수 품질에 민감 | 신규 생성 비권장 |
| `dsa` | 1024비트 고정, OpenSSH에서 비활성화 | **사용 금지** |

### 2. 키 생성 및 서버 배포

```bash
# Ed25519 키 쌍 생성 (-C: 키 식별용 주석)
ssh-keygen -t ed25519 -C "ops-admin@workstation-2026" -f ~/.ssh/id_ed25519_prod

# 공개키를 원격 서버의 authorized_keys에 안전하게 추가
ssh-copy-id -i ~/.ssh/id_ed25519_prod.pub opsuser@10.0.10.20
```

수동으로 배포할 때는 디렉터리와 파일 권한을 정확히 맞춰야 합니다. OpenSSH는 권한이 너무 열려 있으면 `StrictModes`에 의해 키 인증을 거부합니다.

```bash
# 원격 서버에서 권한 확인 및 설정
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

> **주의**: `ssh-agent`에 개인키를 등록하면 세션 동안 매번 패스프레이즈를 입력하지 않아도 됩니다.
> ```bash
> eval "$(ssh-agent -s)"
> ssh-add ~/.ssh/id_ed25519_prod
> ssh-add -l   # 등록된 키 지문 확인
> ```

---

## 9.2 OpenSSH 서버(`sshd`) 하드닝

Ubuntu 24.04 LTS와 RHEL 9+는 메인 `/etc/ssh/sshd_config` 파일을 직접 수정하기보다 `/etc/ssh/sshd_config.d/` 디렉터리에 드롭인(drop-in) 파일을 두는 방식을 권장합니다. 패키지 업그레이드 시 설정 충돌을 피할 수 있기 때문입니다.

> **중요**: OpenSSH는 **먼저 매칭된 설정값(first-match-wins)**을 적용합니다. 따라서 `/etc/ssh/sshd_config` 상단의 `Include /etc/ssh/sshd_config.d/*.conf`에 의해 읽히는 파일은 `00-` 또는 `10-` 같은 앞선 번호를 붙여야 의도한 값이 우선 적용됩니다. (단, Ubuntu 24.04 클라우드 이미지의 `50-cloud-init.conf`가 `PasswordAuthentication yes`를 덮어쓸 수 있으므로 반드시 `grep -rn`으로 확인하십시오.)

### 1. 실무용 하드닝 드롭인 예시

```text
# /etc/ssh/sshd_config.d/10-hardening.conf
# 기본 포트 변경은 보조 수단(보안의 핵심은 키 인증과 방화벽)
Port 22

# IPv4/IPv6 명시 필요 시 AddressFamily inet 설정 가능
Protocol 2

# root 직접 로그인 완전 차단 (일반 계정 + sudo 사용)
PermitRootLogin no

# 비밀번호 및 키보드-인터랙티브 인증 비활성화 (키 인증만 허용)
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no

# 허용할 사용자/그룹 화이트리스트
AllowGroups sshusers

# 무차별 대입 완화 및 세션 타임아웃
MaxAuthTries 3
MaxSessions 5
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2

# 불필요한 포워딩 기능 최소화 (필요 시 Match 블록으로 개별 허용)
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no
PermitTunnel no

# 최신 암호화 스위트만 허용
KexAlgorithms sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com

# 감사 로그 상세 수준 강화 (키 지문까지 기록)
LogLevel VERBOSE
```

특정 관리자 계정이나 VPN 대역에서만 TCP 포워딩이 필요하다면 파일 맨 아래 `Match` 블록으로 예외를 둡니다.

```text
Match Group bastion-ops Address 10.0.0.0/8
    AllowTcpForwarding yes
```

### 2. 안전한 검증 및 적용 절차 (자신 잠금 방지)

SSH 설정을 잘못 적용해 원격 접속이 끊기는 사고는 매우 흔합니다. 반드시 아래 순서를 지키십시오.

```bash
# 1) 현재 관리 계정이 허용 그룹에 속해 있는지 먼저 확인
sudo groupadd -f sshusers
sudo usermod -aG sshusers opsuser
id opsuser

# 2) 문법 검사 (출력 없이 종료 코드 0이면 정상)
sudo sshd -t

# 3) 실제로 적용될 최종 병합 설정 확인
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowgroups|allowtcpforwarding'

# 4) 기존 SSH 세션은 절대 닫지 않은 상태에서 reload
sudo systemctl reload ssh    # RHEL 9+는 sshd
```

새 터미널 창을 열어 `ssh opsuser@10.0.10.20` 로그인이 성공하고 `sudo -i`까지 동작하는 것을 확인한 뒤에야 기존 세션을 종료합니다.

> **실무 팁 (Ubuntu 24.04 주의사항)**: Ubuntu 24.04 LTS는 기본적으로 **`ssh.socket`**(소켓 활성화)을 사용합니다. 만약 SSH 포트를 변경했다면 `sshd_config.d` 수정 후 반드시 `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`까지 수행해야 변경된 포트로 리스닝합니다.

---

## 9.3 클라이언트 설정(`~/.ssh/config`)과 `ProxyJump`

접속할 서버가 많아질수록 긴 SSH 명령을 외우는 대신 `~/.ssh/config`에 별칭을 정의하면 생산성이 크게 올라갑니다.

```text
# ~/.ssh/config
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    IdentitiesOnly yes
    AddKeysToAgent yes

# 외부 노출 배스천(점프) 호스트
Host bastion
    HostName 203.0.113.10
    User opsuser
    IdentityFile ~/.ssh/id_ed25519_prod
    Port 22

# 사설망 내부 웹 서버 (배스천 경유)
Host web-prod-01
    HostName 10.0.10.20
    User opsuser
    IdentityFile ~/.ssh/id_ed25519_prod
    ProxyJump bastion

# 와일드카드 매칭으로 내부 대역 일괄 적용
Host 10.0.10.*
    User opsuser
    IdentityFile ~/.ssh/id_ed25519_prod
    ProxyJump bastion
```

이제 내부망 서버에 한 줄로 접속할 수 있습니다.

```bash
ssh web-prod-01
# 또는 config 없이 즉석에서 점프 호스트 지정
ssh -J opsuser@203.0.113.10 opsuser@10.0.10.20
```

```mermaid
flowchart LR
    A["관리자 PC"] -->|"SSH (암호화 종단간)"| B["Bastion Host (203.0.113.10)"]
    B -->|"TCP 중계만 수행"| C["내부 서버 (10.0.10.20)"]
```

`ProxyJump`(`-J`)는 과거 `AgentForwarding`(`-A`)과 달리 **개인키 에이전트를 중간 서버에 노출하지 않으며**, 클라이언트와 최종 서버 간 종단간(end-to-end) 암호화를 유지하므로 보안상 훨씬 안전합니다.

---

## 9.4 SSH 터널링(포트 포워딩)

방화벽으로 외부 노출을 막은 데이터베이스나 관리자 대시보드에 임시로 안전하게 접근할 때 SSH 터널링을 사용합니다. (서버 측에서 `AllowTcpForwarding yes`가 허용되어 있어야 합니다.)

### 1. 로컬 포트 포워딩 (`-L`)

내 PC의 `localhost:15432`로 들어온 요청을 SSH 터널을 통해 내부망 DB(`10.0.20.10:5432`)로 전달합니다.

```bash
# -N: 원격 셸 실행 없이 터널만 유지, -f: 백그라운드 실행
ssh -fN -L 127.0.0.1:15432:10.0.20.10:5432 bastion
```

이제 로컬에서 `psql -h 127.0.0.1 -p 15432 -U appuser appdb`로 접속할 수 있습니다. 바인딩 주소에 `127.0.0.1`을 명시해 같은 LAN의 다른 호스트가 내 터널을 악용하지 못하게 막습니다.

### 2. 동적 포트 포워딩 (`-D`, SOCKS5 프록시)

내부망 여러 웹 콘솔에 브라우저로 접근해야 할 때 유용합니다.

```bash
ssh -N -D 127.0.0.1:1080 bastion
```

### 3. 원격 포트 포워딩 (`-R`)

사설망 내부 개발 서버의 `3000`번 포트를 외부 접근 가능한 점프 호스트의 `8080`번 포트에 임시 연결할 때 사용합니다.

```bash
ssh -N -R 127.0.0.1:8080:127.0.0.1:3000 bastion
```

---

## 9.5 무차별 대입 공격 방어와 감사

### 1. Fail2ban으로 반복 실패 IP 자동 차단

키 인증만 허용하더라도 `sshd` 로그를 어지럽히는 봇 스캔과 리소스 소모를 줄이기 위해 `fail2ban`을 함께 운용하면 효과적입니다.

```bash
# 설치 (Ubuntu)
sudo apt update && sudo apt install -y fail2ban
```

`/etc/fail2ban/jail.local` 설정 예시:

```ini
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 5
backend = systemd
banaction = nftables-multiport

[sshd]
enabled = true
port = ssh
```

```bash
# 서비스 활성화 및 차단 현황 확인
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

### 2. SSH 접속 로그 점검

```bash
# Ubuntu에서 SSH 인증 이벤트 확인
sudo journalctl -u ssh --since "24 hours ago" | grep -E "Accepted|Failed|Invalid user"

# RHEL 9+에서 확인
sudo journalctl -u sshd --since "24 hours ago" | grep -E "Accepted|Failed|Invalid user"
```

`LogLevel VERBOSE`를 적용해 두면 `Accepted publickey for opsuser from ... ssh2: ED25519 SHA256:...` 형태로 **어떤 공개키 지문이 사용되었는지**까지 남아 사고 조사 시 추적성이 높아집니다.

---

## 요약

- SSH는 **Ed25519 키 인증 + 패스프레이즈 + `ssh-agent`**를 기본으로 사용하고, `root` 직접 로그인과 비밀번호 인증을 비활성화합니다.
- 설정 변경은 `/etc/ssh/sshd_config.d/10-hardening.conf`에 작성하고, **`sshd -t` → `sshd -T` → 기존 세션 유지 상태에서 `reload` → 새 창에서 접속 테스트** 순서를 반드시 지킵니다.
- 내부망 서버 접속에는 개인키 에이전트를 노출하는 `ForwardAgent` 대신 **`ProxyJump`(`-J`)**를 사용합니다.
- 필요 시 `ssh -L` 터널링으로 내부 서비스에 안전하게 접근하고, `fail2ban`과 `LogLevel VERBOSE`로 공격 탐지 및 감사 체계를 갖춥니다.

## 연습문제

1. `ssh-keygen -t ed25519`로 테스트용 키 쌍을 생성하고, 로컬 또는 테스트 VM의 `~/.ssh/authorized_keys`에 배포한 뒤 디렉터리(`700`)와 파일(`600`) 권한을 검증하십시오.
2. `/etc/ssh/sshd_config.d/10-hardening.conf` 초안을 작성한 다음 `sudo sshd -t`로 문법을 검증하고, `sudo sshd -T` 출력에서 `permitrootlogin`과 `passwordauthentication`이 실제로 어떻게 해석되는지 확인하십시오.
3. `~/.ssh/config`에 배스천 호스트와 내부 서버 별칭을 `ProxyJump`로 구성하고, `ssh -G web-prod-01` 명령으로 최종 해석된 접속 파라미터를 확인하십시오.
4. `journalctl -u ssh`(또는 `sshd`)에서 최근 실패한 로그인 시도를 집계하고, `fail2ban`의 `bantime`, `findtime`, `maxretry` 값을 조직 보안 정책에 맞게 설계해 보십시오.

---

[◀ 이전: 8장. 네트워크 설정과 진단 도구](ch08-네트워크설정과진단도구.md) | [📖 목차](00-목차.md) | [다음: 10장. 방화벽: nftables와 ufw ▶](ch10-방화벽_nftables_ufw.md)
