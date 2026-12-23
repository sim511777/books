# 10장. 방화벽: nftables와 ufw

[◀ 이전: 9장. SSH 하드닝과 원격 관리](ch09-SSH하드닝과원격관리.md) | [📖 목차](00-목차.md) | [다음: 11장. 로그 관리와 journald, logrotate ▶](ch11-로그관리와journald_logrotate.md)

---

네트워크에 연결된 서버는 **최소 권한(default-deny)** 원칙에 따라 명시적으로 허용한 포트와 출발지만 통과시켜야 합니다. 현대 Linux 커널의 패킷 필터링 표준은 **`nftables`**이며, 과거 `iptables`, `ip6tables`, `arptables`, `ebtables`로 파편화되어 있던 도구를 하나로 통합했습니다. 이 장에서는 빠른 운영에 적합한 Ubuntu의 **`ufw`** 프런트엔드와, 세밀한 규칙·세트·NAT를 제어할 수 있는 **`nftables`** 네이티브 구성을 모두 다룹니다.

---

## 10.1 Linux 방화벽 아키텍처

현재 배포판의 방화벽 도구는 모두 커널의 **Netfilter / nftables 서브시스템**을 백엔드로 사용합니다.

```mermaid
flowchart TB
    A["ufw (Ubuntu 간편 프런트엔드)"] --> D["nftables 커널 서브시스템 (Netfilter)"]
    B["firewalld (RHEL 9+ 기본 데몬)"] --> D
    C["nft CLI / /etc/nftables.conf"] --> D
    E["iptables-nft (호환 래퍼)"] --> D
```

| 도구 | 주 사용 환경 | 특징 |
| :--- | :--- | :--- |
| **`ufw`** | Ubuntu 서버 | 직관적인 문법, 단일 웹/앱 서버의 빠른 포트 제어에 적합 |
| **`nftables` (`nft`)** | Ubuntu·RHEL 공통 | 단일 문법으로 IPv4/IPv6 통합(`inet`), 원자적(atomic) 규칙 교체, 고성능 세트(`set`) |
| **`firewalld`** | RHEL 9+ 기본 | 존(zone) 기반 동적 관리, `--permanent` 플래그로 런타임/영구 분리 |

> **주의**: 한 서버에서 `ufw`, `firewalld`, 직접 작성한 `nftables.conf`를 **동시에 활성화하지 마십시오.** 서로 규칙을 덮어쓰거나 충돌하여 예기치 않은 차단이 발생합니다.

---

## 10.2 `ufw`로 빠르게 기본 방화벽 구성하기 (Ubuntu 24.04)

단일 웹 서버나 API 서버라면 `ufw`만으로도 깔끔하고 실수가 적은 방화벽을 구성할 수 있습니다.

### 1. 기본 정책 설정 및 필수 포트 허용

**방화벽을 활성화(`enable`)하기 전에 반드시 SSH 포트를 먼저 허용**해야 합니다.

```bash
# 현재 상태 확인
sudo ufw status verbose

# 기본 정책: 들어오는 트래픽 차단, 나가는 트래픽 허용
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH 허용 (무차별 대입 완화가 필요하면 limit 사용: 30초당 6회 초과 시 차단)
sudo ufw limit 22/tcp comment 'SSH rate limited'

# 웹 서비스(HTTP/HTTPS) 허용
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'

# 특정 관리자 IP 대역에서만 내부 관리 포트(9100 exporter 등) 허용
sudo ufw allow from 10.0.10.0/24 to any port 9100 proto tcp comment 'Prometheus node_exporter'

# 방화벽 활성화
sudo ufw enable
```

### 2. 규칙 번호 조회, 삭제, 로깅

```bash
# 번호가 매겨진 규칙 목록 확인
sudo ufw status numbered

# 4번 규칙 삭제 (삭제 후 번호가 앞당겨지므로 재확인 필수)
sudo ufw delete 4

# 차단 로그 활성화 (low/medium/high)
sudo ufw logging low
```

`ufw` 로그는 `/var/log/ufw.log` 및 `journalctl -k | grep UFW`로 확인할 수 있습니다.

---

## 10.3 `nftables` 핵심 개념과 문법

복잡한 다중 인터페이스 서버, IPv4/IPv6 통합 정책, 대량 IP 차단 세트(set), Docker/Kubernetes 공존 환경, NAT가 필요한 라우터에서는 `nftables`를 직접 사용하는 것이 훨씬 명확하고 성능도 뛰어납니다.

### 1. 계층 구조: `table` → `chain` → `rule`

- **`table`**: 규칙을 담는 최상위 컨테이너. 주소 패밀리로 `ip`(IPv4), `ip6`(IPv6), **`inet`(IPv4+IPv6 통합)**, `arp`, `bridge`를 지정합니다.
- **`chain`**: Netfilter 훅(`input`, `forward`, `output`, `prerouting`, `postrouting`)에 연결되는 규칙 목록입니다.
- **`rule`**: 매치 조건(`tcp dport`, `ip saddr`, `ct state` 등)과 액션(`accept`, `drop`, `reject`, `counter`, `log`)으로 구성됩니다.

### 2. 실전 `/etc/nftables.conf` 템플릿

웹 서버용으로 IPv4와 IPv6를 통합(`inet`)하고, 원자적 교체가 가능한 실무 템플릿입니다.

```nft
#!/usr/sbin/nft -f

# 기존 규칙 초기화 (원자적 교체를 위해 파일 상단에 배치)
flush ruleset

define WAN_IF = "ens3"
define ADMIN_NET = { 10.0.10.0/24, 203.0.113.50/32 }

table inet filter {
    # 허용할 TCP 포트 집합 (성능 우수, O(1)에 가까운 조회)
    set web_ports {
        type inet_service
        elements = { 80, 443 }
    }

    # 동적 차단용 IPv4 세트 (예: 1시간 후 자동 만료)
    set blocked_v4 {
        type ipv4_addr
        flags timeout
        timeout 1h
    }

    chain input {
        type filter hook input priority filter; policy drop;

        # 1. 루프백 인터페이스 허용
        iifname "lo" accept

        # 2. 이미 수립되었거나 연관된 연결 허용 (상태 기반 방화벽 핵심)
        ct state established,related accept

        # 3. 비정상(invalid) 상태 패킷 즉시 폐기
        ct state invalid drop

        # 4. 동적 차단 세트에 속한 출발지 폐기
        ip saddr @blocked_v4 counter drop

        # 5. 필수 ICMP/ICMPv6 허용 (Path MTU Discovery, Ping 등)
        ip protocol icmp icmp type { echo-request, destination-unreachable, time-exceeded } limit rate 10/second accept
        ip6 nexthdr icmpv6 icmpv6 type {
            echo-request, destination-unreachable, packet-too-big,
            time-exceeded, parameter-problem, nd-neighbor-solicit,
            nd-neighbor-advert, nd-router-advert
        } limit rate 10/second accept

        # 6. 관리자 대역에서만 SSH 허용 (단, 공용 SSH라면 ip saddr 조건 제거)
        ip saddr $ADMIN_NET tcp dport 22 ct state new counter accept

        # 7. 웹 서비스 포트 허용
        iifname $WAN_IF tcp dport @web_ports ct state new counter accept

        # 8. 차단 패킷 로그 기록 (과도한 로그 폭주 방지를 위해 rate limit 적용)
        limit rate 5/minute burst 10 packets log prefix "nft-input-drop: " flags all
        counter drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

### 3. 문법 검증, 적용 및 영구 활성화

```bash
# 1) 실제 커널에 적용하지 않고 문법만 검사 (-c: check)
sudo nft -c -f /etc/nftables.conf

# 2) 원자적(atomic)으로 규칙 적용
sudo nft -f /etc/nftables.conf

# 3) 현재 적용된 전체 규칙과 핸들 번호(-a) 조회
sudo nft -a list ruleset

# 4) 부팅 시 자동 적용되도록 서비스 활성화
sudo systemctl enable --now nftables
```

### 4. 런타임 동적 IP 차단 (세트 활용)

운영 중 특정 IP가 비정상 요청을 보낼 때 전체 설정을 다시 로드하지 않고 세트에만 즉시 추가할 수 있습니다.

```bash
# 1시간 동안 자동 만료되는 차단 IP 추가
sudo nft add element inet filter blocked_v4 '{ 198.51.100.42 timeout 1h }'

# 현재 차단 목록 확인
sudo nft list set inet filter blocked_v4

# 즉시 차단 해제
sudo nft delete element inet filter blocked_v4 '{ 198.51.100.42 }'
```

---

## 10.4 NAT와 포트 포워딩 (`nftables`)

게이트웨이 서버나 내부망 프록시에서 마스커레이드(SNAT)나 DNAT가 필요할 때 `nat` 테이블을 별도로 정의합니다.

```nft
table ip nat {
    chain prerouting {
        type nat hook prerouting priority dstnat; policy accept;
        # 외부 8443 포트로 들어오는 요청을 내부 10.0.10.30:443으로 전달
        iifname "ens3" tcp dport 8443 dnat to 10.0.10.30:443
    }

    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        # 내부망(10.0.20.0/24)에서 외부로 나갈 때 ens3 IP로 마스커레이드
        ip saddr 10.0.20.0/24 oifname "ens3" masquerade
    }
}
```

NAT와 포워딩이 실제로 동작하려면 커널 IP 포워딩도 활성화해야 합니다.

```bash
# 즉시 적용
sudo sysctl -w net.ipv4.ip_forward=1

# 재부팅 후 유지 (/etc/sysctl.d/99-ipforward.conf)
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-ipforward.conf
sudo sysctl --system
```

---

## 10.5 Docker 및 RHEL 9+ `firewalld` 주의사항

### Docker가 `ufw` / `nftables`를 우회하는 문제

Docker는 기본적으로 `iptables`(호환 `iptables-nft`)의 `DOCKER` 및 `DOCKER-USER` 체인을 이용해 컨테이너 포트(`-p 8080:80`)를 외부에 직접 개방합니다. 그 결과 **`ufw`에서 `8080` 포트를 막아 두었어도 외부에서 접속이 되는 사고**가 자주 발생합니다.

가장 안전한 해결책 두 가지는 다음과 같습니다.

1. 컨테이너 바인딩 시 `127.0.0.1:8080:80`처럼 **루프백 주소에 명시적으로 바인딩**하고, 호스트의 Nginx 리버스 프록시로만 외부 트래픽을 받습니다.
2. 불가피하게 `0.0.0.0`에 바인딩해야 한다면 `DOCKER-USER` 체인에서 출발지 IP를 제한합니다.

### RHEL 9+의 `firewalld` 핵심 명령 요약

RHEL 9+ 계열에서는 `firewalld`가 기본이며 내부 백엔드로 `nftables`를 사용합니다.

```bash
# 현재 기본 존과 허용 서비스 확인
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --list-all

# HTTP/HTTPS 영구 허용 후 리로드
sudo firewall-cmd --permanent --add-service={http,https}
sudo firewall-cmd --reload
```

---

## 요약

- Linux 방화벽은 **기본 차단(default-deny)**과 **상태 기반(`established,related` 허용)** 원칙을 따르며, 모든 도구(`ufw`, `firewalld`, `nft`)의 백엔드는 커널 `nftables`입니다.
- 단순한 Ubuntu 서버는 `ufw`로 빠르게 구성하고, 활성화 전 반드시 SSH(`ufw limit 22/tcp`)를 먼저 허용합니다.
- 정밀 제어, IPv4/IPv6 통합(`inet`), 타임아웃 세트, NAT, 원자적 규칙 교체가 필요하면 `/etc/nftables.conf`를 작성하고 `nft -c -f` 검증 후 적용합니다.
- 차단 로그에는 반드시 **`limit rate`**를 걸어 공격 트래픽으로 인한 디스크 풀(log flood)을 방지하십시오.
- 한 서버에서 여러 방화벽 도구를 동시에 실행하지 말고, Docker 포트 바인딩 시에는 `127.0.0.1` 바인딩을 우선 고려합니다.

## 연습문제

1. Ubuntu 테스트 VM에서 `ufw`의 기본 정책을 `deny incoming` / `allow outgoing`으로 설정하고, SSH(`limit`), HTTP(80), HTTPS(443), 그리고 특정 IP에서만 접근 가능한 포트(9090) 규칙을 추가한 뒤 `ufw status numbered` 결과를 확인하십시오.
2. 본문의 `/etc/nftables.conf` 템플릿에서 `ADMIN_NET`을 자신의 테스트 네트워크에 맞게 수정하고, `sudo nft -c -f /etc/nftables.conf`로 문법을 검증하십시오.
3. `nft add element` 명령으로 임의의 테스트 IP(`192.0.2.10`)를 `timeout 10m` 옵션과 함께 `blocked_v4` 세트에 추가한 뒤 `nft list set`으로 남은 만료 시간을 확인하십시오.
4. `nft-input-drop:` 로그가 디스크를 가득 채우지 않도록 `limit rate`가 필요한 이유를 설명하고, `journalctl -k --since "1 hour ago" | grep nft-input-drop`으로 차단 로그를 확인하는 절차를 정리하십시오.

---

[◀ 이전: 9장. SSH 하드닝과 원격 관리](ch09-SSH하드닝과원격관리.md) | [📖 목차](00-목차.md) | [다음: 11장. 로그 관리와 journald, logrotate ▶](ch11-로그관리와journald_logrotate.md)
