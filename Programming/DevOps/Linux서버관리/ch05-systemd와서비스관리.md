# 5장. systemd와 서비스 관리

[◀ 이전: 4장. 패키지 관리와 소프트웨어 배포](ch04-패키지관리와소프트웨어배포.md) | [📖 목차](00-목차.md) | [다음: 6장. 사용자, 그룹, sudo 보안 ▶](ch06-사용자_그룹_sudo보안.md)

---

현대 리눅스 서버(Ubuntu 24.04 LTS, RHEL 9, Debian 12 등)에서 **systemd**는 PID 1번으로 동작하며 단순히 데몬을 켜고 끄는 init 시스템을 넘어 의존성 기반 병렬 부팅, cgroups v2 기반 자원 제어, 서비스 샌드박싱, 소켓 활성화, 로깅(`journald`), 타이머(`systemd.timer`)까지 담당하는 핵심 플랫폼입니다.

이 장에서는 systemd의 아키텍처와 유닛 우선순위 규칙, `systemctl` 운영 명령, 프로덕션 수준의 커스텀 서비스 유닛 작성법, 드롭인(Drop-in) 오버라이드, 자동 재시작·리소스 제한, 그리고 보안 하드닝 옵션까지 실무에서 바로 적용할 수 있도록 정리합니다.

---

## 5.1 systemd 아키텍처와 유닛(Unit) 유형

systemd는 관리 대상 자원을 **유닛(Unit)**이라는 단일 추상화로 다룹니다. 유닛 파일의 확장자가 해당 자원의 종류를 결정합니다.

| 유닛 확장자 | 설명 | 대표 예시 |
|-------------|------|-----------|
| `.service` | 백그라운드 데몬 또는 일회성 실행 작업 | `nginx.service`, `sshd.service` |
| `.socket` | IPC/네트워크 소켓 (요청 유입 시 서비스 온디맨드 기동) | `docker.socket`, `dbus.socket` |
| `.timer` | `cron`을 대체하는 스케줄러 유닛 | `logrotate.timer`, `fstrim.timer` |
| `.target` | 여러 유닛을 묶는 동기화 지점 (과거 runlevel 대체) | `multi-user.target`, `graphical.target` |
| `.mount` / `.automount` | 파일시스템 마운트 지점 관리 | `tmp.mount`, `data.mount` |
| `.slice` | cgroups v2 자원 할당 계층 구조 | `system.slice`, `user.slice` |
| `.path` | 특정 파일/디렉터리 변경 감시 후 서비스 실행 | `apport-autoreport.path` |

### 5.1.1 유닛 파일 탐색 경로와 우선순위

동일한 이름의 유닛 파일이 여러 경로에 존재하면 **위쪽 경로가 우선**합니다.

1. `/etc/systemd/system/` — **시스템 관리자 전용 설정** (최우선, 패키지 업그레이드 시 덮어쓰기 안 됨)
2. `/run/systemd/system/` — 런타임에 동적으로 생성된 유닛 (재부팅 시 소멸)
3. `/lib/systemd/system/` (또는 `/usr/lib/systemd/system/`) — **패키지 관리자가 배포한 원본 유닛** (직접 수정 금지)

> [!WARNING]
> `/usr/lib/systemd/system/nginx.service`처럼 패키지 소유 유닛 파일을 직접 수정하지 마세요. 다음 `apt upgrade`나 `dnf upgrade` 때 수정 내용이 사라집니다. 변경이 필요할 때는 항상 **`systemctl edit`**으로 `/etc/systemd/system/<unit>.d/override.conf` 드롭인 파일을 생성해야 합니다.

---

## 5.2 `systemctl` 핵심 운영 명령

### 5.2.1 상태 조회와 생명주기 제어

```bash
# 서비스 상태 및 최근 로그 확인
systemctl status nginx.service

# 시작 / 중지 / 재시작 / 설정 무중단 리로드
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx        # ExecReload 정의 시 무중단 적용
sudo systemctl reload-or-restart nginx

# 부팅 시 자동 시작 활성화 / 비활성화 (즉시 실행하려면 --now)
sudo systemctl enable --now nginx
sudo systemctl disable --now nginx

# mask: 수동·자동·의존성 호출까지 모두 차단 (/dev/null로 심볼릭 링크)
sudo systemctl mask postfix
sudo systemctl unmask postfix
```

`systemctl status` 출력에서 반드시 확인해야 할 항목들:

```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-03-10 09:12:41 KST; 2h 14min ago
       Docs: man:nginx(8)
    Process: 1042 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
   Main PID: 1058 (nginx)
      Tasks: 5 (limit: 4582)
     Memory: 18.4M (peak: 21.2M)
        CPU: 1.432s
     CGroup: /system.slice/nginx.service
             ├─1058 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             └─1059 "nginx: worker process"
```

- `Loaded`: 어떤 경로의 유닛을 읽었는지, `enabled`(부팅 시 시작) 여부
- `Active`: `active (running)`, `active (exited)`(oneshot 정상 종료), `failed`, `inactive (dead)`
- `Memory` / `CPU` / `Tasks`: cgroups v2에서 실시간 집계되는 서비스 전체 자원 사용량
- `CGroup`: 해당 서비스에 속한 모든 자식 프로세스 트리

### 5.2.2 장애 서비스와 의존성 진단

```bash
# 실패 상태(failed)인 유닛만 즉시 나열
systemctl --failed

# 실행 중인 모든 서비스 목록
systemctl list-units --type=service --state=running

# 유닛이 의존하거나 요구되는 관계 트리 확인
systemctl list-dependencies nginx.service
systemctl list-dependencies --reverse nginx.service

# systemd 유닛 파일 문법·권고 사항 검증
systemd-analyze verify /etc/systemd/system/myapp.service

# 부팅 지연 원인 분석 (전체 시간 / 유닛별 / 크리티컬 체인)
systemd-analyze time
systemd-analyze blame | head -n 15
systemd-analyze critical-chain
```

---

## 5.3 실전 커스텀 서비스 유닛 작성

직접 개발한 API 서버(Go, Python, Node.js, Java 등)를 프로덕션 서버에 배포할 때는 `nohup`이나 `screen` 대신 전용 systemd 서비스 유닛으로 관리해야 자동 복구, 로그 수집, 자원 격리, 보안 하드닝을 모두 얻을 수 있습니다.

### 5.3.1 유닛 파일의 3대 섹션

- `[Unit]`: 설명, 문서 URL, 기동 순서(`After=`/`Before=`), 의존성(`Requires=`/`Wants=`)
- `[Service]`: 실행 유형(`Type=`), 사용자/그룹, 실행 명령, 재시작 정책, 환경 변수, 자원 제한, 샌드박싱
- `[Install]`: `systemctl enable` 실행 시 심볼릭 링크를 생성할 대상 타깃(`WantedBy=`)

> [!IMPORTANT]
> **`Requires=`와 `After=`의 차이를 혼동하지 마세요.** `Requires=`는 의존 관계만 선언하며 순서를 보장하지 않습니다(병렬 기동). 반드시 먼저 올라와야 하는 대상(예: `network-online.target`, `postgresql.service`)은 `After=`를 함께 명시해야 합니다.

### 5.3.2 프로덕션 웹 애플리케이션 유닛 예제

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=MyApp Production API Server
Documentation=https://internal.example.com/docs/myapp
Wants=network-online.target
After=network-online.target postgresql.service

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp/current

# 환경 변수 파일 로드 (권한 0640, root:myapp)
EnvironmentFile=-/etc/myapp/env
Environment="GOMAXPROCS=4"

# 실행 및 안전한 리로드/종료
ExecStart=/opt/myapp/current/myapp --port 8080
ExecReload=/bin/kill -HUP $MAINPID
TimeoutStartSec=30
TimeoutStopSec=20
KillMode=mixed

# 장애 시 자동 재시작 (재시작 폭주 방지 포함)
Restart=on-failure
RestartSec=5s
StartLimitIntervalSec=60s
StartLimitBurst=5

# 리소스 제한 (cgroups v2)
LimitNOFILE=65536
MemoryHigh=1536M
MemoryMax=2G
CPUQuota=200%

# 보안 샌드박싱 (최소 권한 원칙)
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/myapp /var/log/myapp
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX

# 표준 출력/에러를 journald로 전달
StandardOutput=journal
StandardError=journal
SyslogIdentifier=myapp

[Install]
WantedBy=multi-user.target
```

유닛 파일을 생성하거나 수정한 뒤에는 반드시 데몬 리로드를 수행하고 기동합니다.

```bash
# 문법 검증
sudo systemd-analyze verify /etc/systemd/system/myapp.service

# systemd가 변경된 유닛 파일을 다시 읽도록 갱신
sudo systemctl daemon-reload

# 부팅 자동 시작 등록 및 즉시 실행
sudo systemctl enable --now myapp.service

# 실시간 로그 확인
journalctl -u myapp.service -f
```

### 5.3.3 `Type=` 옵션 선택 기준

| `Type=` | 동작 방식 | 적합한 애플리케이션 |
|---------|-----------|---------------------|
| `simple` (기본값) | `ExecStart` 프로세스 자체가 메인 프로세스로 즉시 active 판정 | 포그라운드 실행 데몬 (Go, Node.js, Python, Java) |
| `exec` | `simple`과 유사하나 `execve()` 성공 여부까지 확인 후 active 판정 | 실행 파일 경로/권한 실패를 정확히 감지해야 하는 데몬 |
| `forking` | 부모가 자식 프로세스를 fork하고 종료. `PIDFile=` 명시 권장 | 전통적 유닉스 데몬 (`nginx` 기본형, 일부 DB) |
| `notify` | 앱이 `sd_notify("READY=1")` 신호를 보내야 active 판정 | 준비 완료 시점을 정확히 알려주는 현대적 데몬 (PostgreSQL, systemd 지원 앱) |
| `oneshot` | 명령이 종료될 때까지 대기한 뒤 완료. `RemainAfterExit=yes`와 자주 조합 | 초기화 스크립트, 백업/배치 타이머 대상 |

### 5.3.4 재시작 폭주 방지 (`StartLimit*`)

`Restart=always`나 `Restart=on-failure`를 사용할 때 설정 오류로 앱이 즉시 죽는 상황이 생기면 1초마다 재시작을 반복하며 CPU와 로그를 고갈시킵니다. `RestartSec=5s`와 `[Unit]` 섹션의 `StartLimitIntervalSec=` / `StartLimitBurst=`를 함께 설정하면 지정 시간 내 최대 횟수 초과 시 재시작을 멈추고 `failed` 상태로 전환합니다. (참고: 최신 systemd에서는 `StartLimitIntervalSec`와 `StartLimitBurst`를 `[Unit]` 섹션에 두는 것이 표준입니다.)

---

## 5.4 드롭인(Drop-in) 오버라이드 활용

패키지로 설치된 서비스(예: `nginx`, `postgresql`, `docker`)의 파라미터 일부만 바꿀 때는 `systemctl edit`을 사용합니다.

```bash
sudo systemctl edit nginx.service
```

편집기가 열리면 변경하고 싶은 섹션과 항목만 입력합니다.

```ini
[Service]
LimitNOFILE=131072
Restart=on-failure
RestartSec=3s
```

저장하면 `/etc/systemd/system/nginx.service.d/override.conf`가 생성되고 `daemon-reload`가 자동으로 수행됩니다.

> [!TIP]
> **`ExecStart=`를 오버라이드할 때의 규칙:** `ExecStart`는 누적 가능한 목록 속성이므로 기존 값을 지우기 위해 빈 `ExecStart=`를 한 줄 먼저 선언해야 합니다.
> ```ini
> [Service]
> ExecStart=
> ExecStart=/usr/sbin/nginx -g "daemon off;" -c /etc/nginx/custom.conf
> ```

적용된 최종 병합 결과는 다음 명령으로 언제든 확인할 수 있습니다.

```bash
systemctl cat nginx.service
```

원상 복구(드롭인 제거)는 `sudo systemctl revert nginx.service` 한 줄이면 됩니다.

---

## 5.5 서비스 보안 점수 점검 (`systemd-analyze security`)

systemd는 실행 중인 서비스가 얼마나 안전하게 격리(샌드박싱)되어 있는지 0.0(매우 안전)~10.0(매우 노출됨) 점수로 자동 평가해 줍니다.

```bash
# 전체 서비스 노출 점수 요약
systemd-analyze security

# 특정 서비스의 항목별 세부 권고 확인
systemd-analyze security myapp.service | head -n 25
```

출력 예시:

```text
  NAME                                    DESCRIPTION                                   EXPOSURE
✗ PrivateNetwork=                         Service has access to the host's network           0.5
✓ PrivateTmp=                             Service has no access to other software's tmp      0.0
✓ ProtectHome=                            Service has no access to home directories          0.0
✓ ProtectSystem=                          Service has strict read-only access to OS          0.0
✓ NoNewPrivileges=                        Service cannot acquire new privileges              0.0
→ Overall exposure level for myapp.service: 2.3 OK :-)
```

신규 서비스를 작성할 때 `PrivateTmp=true`, `ProtectSystem=strict`, `ProtectHome=true`, `NoNewPrivileges=true` 4가지만 기본 적용해도 공격자가 애플리케이션 취약점을 통해 권한을 상승시키거나 시스템 바이너리를 변조하는 위험을 크게 낮출 수 있습니다.

---

## 5.6 사용자 레벨 systemd (`systemctl --user`)

비특권 사용자가 root 권한 없이 백그라운드 작업이나 개인 개발 서비스를 관리할 때는 사용자 세션 단위 systemd를 사용합니다. 유닛 파일은 `~/.config/systemd/user/`에 배치합니다.

```bash
# 사용자 서비스 제어
systemctl --user daemon-reload
systemctl --user enable --now my-worker.service
systemctl --user status my-worker.service

# SSH 로그아웃 이후에도 사용자 서비스가 종료되지 않도록 linger 활성화
sudo loginctl enable-linger deploy
```

`enable-linger`를 켜 두지 않으면 해당 사용자의 마지막 로그인 세션이 닫힐 때 모든 `--user` 서비스가 함께 종료되므로 서버 운영 시 반드시 확인해야 합니다.

---

## 요약

- systemd는 `.service`, `.socket`, `.timer`, `.target`, `.slice` 등의 유닛을 통해 부팅·서비스·자원 제어(cgroups v2)를 통합 관리합니다.
- 패키지 원본 유닛(`/usr/lib/systemd/system/`)은 직접 수정하지 말고 `systemctl edit`을 통해 `/etc/systemd/system/<unit>.d/override.conf` 드롭인으로 오버라이드하세요.
- 프로덕션 커스텀 서비스는 `User=`, `WorkingDirectory=`, `EnvironmentFile=`, `Restart=on-failure`, `MemoryMax=`, 그리고 `ProtectSystem=strict`/`NoNewPrivileges=true` 같은 샌드박싱 옵션을 갖추어야 합니다.
- `systemctl --failed`, `systemctl cat`, `systemd-analyze verify`, `systemd-analyze security`는 장애 대응과 보안 감사에 필수적인 도구입니다.

---

## 연습문제

1. 간단한 셸 스크립트 또는 Python HTTP 서버(`python3 -m http.server 9000 --bind 127.0.0.1`)를 `/etc/systemd/system/demo-http.service`로 등록하고, 전용 비특권 사용자와 `MemoryMax=128M`, `ProtectSystem=strict`, `PrivateTmp=true`를 적용해 기동하세요.
2. `sudo kill -9 <MainPID>`로 해당 서비스를 강제 종료한 뒤, `Restart=on-failure` 설정에 따라 자동으로 복구되는지 `systemctl status`와 `journalctl -u demo-http`로 확인하세요.
3. `systemd-analyze security demo-http.service`를 실행하여 노출 점수를 기록하고, 2~3개의 샌드박싱 옵션을 추가해 점수가 얼마나 낮아지는지 비교하세요.
4. `sudo systemctl edit demo-http.service`로 드롭인 파일을 생성하여 `Environment="MODE=staging"`을 추가하고, `systemctl cat demo-http.service`와 `systemctl show demo-http.service -p Environment`로 적용 여부를 검증한 뒤 `revert`로 원상 복구하세요.

---

[◀ 이전: 4장. 패키지 관리와 소프트웨어 배포](ch04-패키지관리와소프트웨어배포.md) | [📖 목차](00-목차.md) | [다음: 6장. 사용자, 그룹, sudo 보안 ▶](ch06-사용자_그룹_sudo보안.md)
