# 17장. 서버 자동화와 Ansible 입문

[◀ 이전: 16장. 백업, 복구와 재해 대응](ch16-백업_복구와재해대응.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로덕션 웹 서버 구축 프로젝트 ▶](ch18-실전프로덕션웹서버구축프로젝트.md)

---

서버가 1~2대일 때는 SSH로 접속해 직접 패키지를 설치하고 설정 파일을 고치는 작업이 빠를 수 있습니다. 하지만 서버가 10대, 50대로 늘어나면 수작업은 **구성 편차(Configuration Drift)**와 휴먼 에러의 주범이 됩니다. 이 장에서는 에이전트 설치 없이 SSH만으로 동작하는 **Ansible**의 아키텍처와 핵심 개념(인벤토리, Ad-hoc, 플레이북, 멱등성, 변수, 핸들러, 템플릿, 역할, Vault)을 익히고, Ubuntu 24.04 LTS와 RHEL 9+ 혼재 환경을 코드로 관리하는 실전 패턴을 배웁니다.

---

## 17.1 구성 관리와 Ansible의 동작 원리

**IaC(Infrastructure as Code)**는 인프라 설정을 버전 관리(Git) 가능한 선언적 코드로 다루는 접근 방식입니다. Ansible이 특히 Linux 서버 관리에서 널리 쓰이는 이유는 다음과 같습니다.

- **에이전트리스(Agentless)**: 관리 대상 서버에 별도 데몬을 설치하지 않고 기존 **SSH + Python 3**만으로 동작합니다.
- **선언적·멱등성(Idempotency)**: "패키지를 설치하라"는 명령 대신 "패키지가 설치된 상태를 유지하라"고 선언합니다. 플레이북을 1번 실행하든 10번 실행하든 최종 상태는 동일합니다.
- **낮은 학습 곡선**: 사람이 읽기 쉬운 **YAML**과 **Jinja2** 템플릿을 사용합니다.

```mermaid
flowchart LR
    C["컨트롤 노드<br/>(Ansible CLI / Playbook / Inventory)"]
    C -- "SSH + Python 모듈 전송" --> N1["웹 서버 web01<br/>(Ubuntu 24.04)"]
    C -- "SSH + Python 모듈 전송" --> N2["웹 서버 web02<br/>(Ubuntu 24.04)"]
    C -- "SSH + Python 모듈 전송" --> N3["DB 서버 db01<br/>(RHEL 9+)"]
```

### 컨트롤 노드 설치

Ansible은 관리 대상이 아니라 작업을 지시하는 **컨트롤 노드**(관리자 PC 또는 점프 서버/CI 러너)에만 설치합니다.

```bash
# Ubuntu 24.04 LTS (공식 PPA 또는 pipx 권장)
sudo apt update && sudo apt install -y python3-pip pipx
pipx install --include-deps ansible
pipx ensurepath

# 또는 RHEL 9+
sudo dnf install -y ansible-core

# 버전 확인
ansible --version
```

```text
ansible [core 2.16.12]
  config file = /etc/ansible/ansible.cfg
  python version = 3.12.3
  jinja version = 3.1.4
```

---

## 17.2 프로젝트 구조, `ansible.cfg`, 인벤토리 설계

실무에서는 시스템 전역 `/etc/ansible/`보다 Git 저장소 단위의 프로젝트 디렉터리를 사용합니다.

```text
infra-ansible/
├── ansible.cfg
├── inventory/
│   └── prod/
│       ├── hosts.yml
│       ├── group_vars/
│       │   ├── all.yml
│       │   └── web.yml
│       └── host_vars/
│           └── web01.yml
├── playbooks/
│   └── site.yml
└── roles/
    └── nginx/
        ├── tasks/main.yml
        ├── handlers/main.yml
        ├── templates/app.conf.j2
        └── defaults/main.yml
```

### `ansible.cfg` 기본 설정

```ini
[defaults]
inventory = inventory/prod/hosts.yml
remote_user = opsadmin
host_key_checking = True
retry_files_enabled = False
stdout_callback = default
result_format = yaml
interpreter_python = auto_silent

[privilege_escalation]
become = False
become_method = sudo
become_ask_pass = False

[ssh_connection]
pipelining = True
```

> **보안 주의**: `host_key_checking = False`는 MITM(중간자 공격) 위험을 높이므로 운영 환경에서는 반드시 `True`를 유지하고, 최초 등록 시 `ssh-keyscan`으로 검증된 지문을 `known_hosts`에 등록하십시오.

### YAML 인벤토리(`inventory/prod/hosts.yml`)

```yaml
all:
  children:
    web:
      hosts:
        web01:
          ansible_host: 10.10.1.11
        web02:
          ansible_host: 10.10.1.12
    db:
      hosts:
        db01:
          ansible_host: 10.10.2.21
    prod:
      children:
        web:
        db:
```

### Ad-hoc 명령으로 빠르게 점검하기

플레이북을 작성하기 전 연결 상태나 단순 조회는 Ad-hoc 명령으로 즉시 실행할 수 있습니다.

```bash
# 전체 노드 SSH/Python 연결 테스트
ansible all -m ansible.builtin.ping

# 웹 서버 그룹의 디스크 사용량 확인
ansible web -m ansible.builtin.command -a "df -h /"

# 배포판/커널 팩트(Fact) 요약 확인
ansible prod -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

```text
web01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
web02 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
db01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## 17.3 플레이북 핵심 문법: 태스크, 핸들러, Jinja2 템플릿

플레이북은 여러 서버 그룹에 적용할 상태(Play)와 순차적 작업(Task)을 YAML로 선언한 파일입니다.

### 실전 플레이북 예제: Nginx 설치·설정·방화벽 구성

```yaml
# playbooks/web_setup.yml
---
- name: Configure production Nginx web servers
  hosts: web
  become: true

  vars:
    nginx_server_name: "app.example.com"
    app_backend_port: 8000

  tasks:
    - name: Install Nginx on Debian/Ubuntu
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600
      when: ansible_os_family == "Debian"

    - name: Install Nginx on RHEL/Rocky
      ansible.builtin.dnf:
        name: nginx
        state: present
      when: ansible_os_family == "RedHat"

    - name: Deploy Nginx virtual host configuration
      ansible.builtin.template:
        src: ../templates/nginx_app.conf.j2
        dest: /etc/nginx/conf.d/app.conf
        owner: root
        group: root
        mode: "0644"
        validate: "/usr/sbin/nginx -t -c /etc/nginx/nginx.conf"
      notify: Reload nginx

    - name: Ensure Nginx service is enabled and running
      ansible.builtin.service:
        name: nginx
        enabled: true
        state: started

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

### Jinja2 템플릿 (`templates/nginx_app.conf.j2`)

```jinja2
# Managed by Ansible - do not edit manually
server {
    listen 80;
    server_name {{ nginx_server_name }};

    location / {
        proxy_pass http://127.0.0.1:{{ app_backend_port }};
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 실행 전 검증(`--syntax-check`, `--check --diff`)

운영 서버에 바로 반영하기 전에 문법 검사와 드라이런(`--check`) + 변경분 비교(`--diff`)를 습관화합니다.

```bash
# 문법 검사
ansible-playbook playbooks/web_setup.yml --syntax-check

# 드라이런 + 변경 내용 미리 보기 (운영 서버에 변경 없음)
ansible-playbook playbooks/web_setup.yml --check --diff

# 실제 적용
ansible-playbook playbooks/web_setup.yml
```

```text
PLAY [Configure production Nginx web servers] **********************************

TASK [Gathering Facts] *********************************************************
ok: [web01]
ok: [web02]

TASK [Install Nginx on Debian/Ubuntu] ******************************************
changed: [web01]
changed: [web02]

TASK [Deploy Nginx virtual host configuration] *********************************
changed: [web01]
changed: [web02]

RUNNING HANDLER [Reload nginx] *************************************************
changed: [web01]
changed: [web02]

PLAY RECAP *********************************************************************
web01 : ok=4    changed=3    unreachable=0    failed=0    skipped=1
web02 : ok=4    changed=3    unreachable=0    failed=0    skipped=1
```

같은 플레이북을 한 번 더 실행하면 `changed=0`이 되어 **멱등성**이 보장됨을 확인할 수 있습니다.

---

## 17.4 재사용성을 높이는 역할(Roles)과 변수 우선순위

플레이북이 길어지면 기능 단위(`common`, `ssh_hardening`, `nginx`, `postgres`, `backup`)로 **Role**을 분리합니다.

```bash
# Role 디렉터리 뼈대 자동 생성
ansible-galaxy role init roles/ssh_hardening
```

### 자주 사용하는 변수 우선순위(낮음 → 높음)

Ansible은 매우 세분화된 변수 우선순위를 가집니다. 실무에서 가장 자주 만나는 순서만 기억해도 디버깅이 훨씬 수월합니다.

1. Role의 `defaults/main.yml` (가장 낮음 — 안전하게 덮어쓰기 가능)
2. `inventory/group_vars/all.yml`
3. `inventory/group_vars/<그룹명>.yml`
4. `inventory/host_vars/<호스트명>.yml`
5. 플레이북 내부 `vars:`
6. Role의 `vars/main.yml`
7. CLI 추가 변수 `-e "key=value"` (가장 높음)

> **팁**: `roles/<역할>/defaults/main.yml`에 기본값을 두고, 환경별 차이(스테이징/프로덕션)는 `inventory/<환경>/group_vars/`에서 덮어쓰면 하나의 Role로 여러 환경을 깔끔하게 관리할 수 있습니다.

---

## 17.5 민감 정보 보호: Ansible Vault

API 키, DB 비밀번호, TLS 개인 키 같은 비밀값은 절대로 Git 저장소에 평문으로 커밋하면 안 됩니다. **Ansible Vault**는 변수 파일이나 개별 문자열을 AES-256으로 암호화합니다.

```bash
# 암호화된 비밀 변수 파일 생성
ansible-vault create inventory/prod/group_vars/all/vault.yml

# 기존 파일 수정 / 보기
ansible-vault edit inventory/prod/group_vars/all/vault.yml
ansible-vault view inventory/prod/group_vars/all/vault.yml

# 비밀번호 프롬프트로 플레이북 실행
ansible-playbook playbooks/site.yml --ask-vault-pass

# CI/CD 환경에서 비밀번호 파일 지정
ansible-playbook playbooks/site.yml --vault-password-file ~/.vault_pass
```

실무에서는 `group_vars/all/vars.yml`에 평문 변수와 `vault_` 접두사 참조(`db_password: "{{ vault_db_password }}"`)를 두고, 실제 값만 암호화된 `vault.yml`에 보관하면 코드 리뷰 시 어떤 키가 쓰이는지 쉽게 파악할 수 있습니다.

---

## 17.6 실무 베스트 프랙티스와 흔한 실수

| 항목 | 피해야 할 방식 | 권장 방식 |
|------|----------------|-----------|
| **모듈 선택** | `shell`/`command`로 패키지 설치·파일 수정 | 전용 멱등 모듈(`apt`, `dnf`, `template`, `lineinfile`, `service`) 우선 사용 |
| **모듈 이름** | 축약형 `apt`, `copy` | **FQCN(Fully Qualified Collection Name)** 사용 (`ansible.builtin.apt`) |
| **설정 검증** | 설정 파일 덮어쓴 뒤 재시작 실패 확인 | `validate:` 파라미터로 배포 전 문법 검증 (`nginx -t`, `sshd -t`, `visudo -cf`) |
| **대규모 변경** | 전체 서버 동시 적용 | `serial: 1` 또는 `--limit web01`로 카나리/롤링 적용 |
| **재실행 안전성** | `changed_when` 미지정으로 매번 `changed` 표시 | `command`/`shell` 사용 시 `changed_when: false`(조회) 또는 정확한 조건 명시 |

### `ansible-lint`로 코드 품질 검사

```bash
pipx install ansible-lint
ansible-lint playbooks/web_setup.yml
```

---

## 요약

- Ansible은 에이전트리스(SSH + Python 3) 기반의 선언적 구성 관리 도구로, **멱등성**을 통해 반복 실행에도 동일한 상태를 보장합니다.
- 프로젝트별 `ansible.cfg`, 환경별 `inventory/`, `group_vars/`, `host_vars/` 구조를 유지하고 모든 변경 사항을 Git으로 관리합니다.
- `template` 모듈의 `validate:` 옵션과 `handler`를 조합하면 잘못된 설정이 운영 서비스로 반영되는 사고를 막을 수 있습니다.
- 재사용 코드는 Role로 분리하고, 민감 정보는 반드시 **Ansible Vault**로 암호화하며, 적용 전 `--check --diff`로 검증합니다.

## 연습문제

1. 로컬 VM 2대(또는 SSH 접속 가능한 컨테이너 2대)를 대상으로 `inventory/dev/hosts.yml`을 작성하고 `ansible all -m ansible.builtin.ping`으로 통신을 검증하세요.
2. SSH 하드닝(비밀번호 인증 비활성화, 루트 로그인 차단)을 수행하는 플레이북을 작성하되, `validate: "/usr/sbin/sshd -t -f %s"`와 `Reload sshd` 핸들러를 반드시 포함하세요.
3. Nginx 가상 호스트 설정을 Jinja2 템플릿으로 분리하고, `group_vars`에서 `server_name`과 `app_backend_port`를 주입한 뒤 두 번 실행해 두 번째 실행에서 `changed=0`이 나오는지 확인하세요.
4. `ansible-vault encrypt_string` 명령으로 가상의 DB 비밀번호를 암호화해 변수 파일에 삽입하고, `--ask-vault-pass`로 플레이북이 정상 복호화되는지 테스트하세요.

---

[◀ 이전: 16장. 백업, 복구와 재해 대응](ch16-백업_복구와재해대응.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로덕션 웹 서버 구축 프로젝트 ▶](ch18-실전프로덕션웹서버구축프로젝트.md)
