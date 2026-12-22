# 1장. 셸과 Bash란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 첫 셸 스크립트와 실행 권한 ▶](ch02-첫셸스크립트와실행권한.md)

---

서버에 SSH로 접속하거나, CI/CD 파이프라인 설정 파일을 열거나, Docker 컨테이너 내부를 점검할 때 가장 먼저 마주하는 화면은 화려한 그래픽 인터페이스가 아니라 깜빡이는 커서와 프롬프트입니다. 그 뒤에서 사용자의 명령을 해석하고 운영체제 커널에 전달해 주는 핵심 프로그램이 바로 **셸(Shell)**이며, Linux와 macOS, 클라우드 환경에서 사실상의 표준으로 자리 잡은 셸이 **Bash(Bourne-Again SHell)**입니다.

이 장에서는 운영체제에서 셸이 맡는 역할과 주요 셸들의 특징, Bash 5.x의 실행 환경 구성 방법(Linux, macOS, Windows WSL/Git Bash), 그리고 터미널을 처음 다룰 때 반드시 알아야 할 기본 명령어와 내장 명령어의 차이를 체계적으로 살펴봅니다.

---

## 1.1 운영체제와 셸의 관계

운영체제의 가장 안쪽에는 CPU, 메모리, 파일 시스템, 네트워크 장치 등 하드웨어를 직접 관리하는 **커널(Kernel)**이 있습니다. 일반 사용자가 커널의 시스템 콜(System Call)을 직접 호출하기는 어렵기 때문에, 커널을 감싸고 사용자와 상호작용하는 껍데기(Shell) 프로그램이 필요합니다.

사용자가 터미널에 명령어를 입력하고 Enter 키를 누르면 대략 다음 순서로 처리됩니다.

1. **터미널(Terminal / Terminal Emulator)**: 키보드 입력을 문자 스트림으로 셸에 전달하고, 셸이 돌려준 출력 문자를 화면에 그립니다. (예: Windows Terminal, iTerm2, GNOME Terminal)
2. **셸(Shell)**: 입력받은 한 줄을 토큰으로 나누고, 따옴표·변수·글로빙 등을 해석(확장)한 뒤 실행할 프로그램을 결정합니다.
3. **커널(Kernel)**: 셸의 요청을 받아 새 프로세스를 생성(`fork`/`exec`)하고 파일 입출력이나 네트워크 통신을 수행합니다.
4. **결과 반환**: 실행 결과와 종료 코드(Exit Code)가 다시 셸을 거쳐 터미널 화면에 출력됩니다.

> **참고**: 많은 입문자가 '터미널'과 '셸'을 같은 뜻으로 부르지만 엄밀히는 다릅니다. 터미널은 입출력을 담당하는 창(껍데기 밖의 UI)이고, 셸은 그 안에서 명령어를 해석하고 실행하는 언어 인터프리터입니다.

### 대화형 셸 vs 비대화형 셸

Bash는 실행 목적에 따라 크게 두 가지 모드로 동작합니다.

- **대화형 셸(Interactive Shell)**: 사용자가 터미널에 직접 명령을 입력하고 결과를 즉시 확인하는 모드입니다. 프롬프트(`$`, `#` 등)가 표시되며 히스토리, 탭 자동 완성, 별칭(`alias`)이 기본 활성화됩니다.
- **비대화형 셸(Non-interactive Shell)**: `.sh` 같은 스크립트 파일을 실행하거나 `bash -c "명령어"` 형태로 호출하는 모드입니다. 프롬프트를 띄우지 않으며, 스크립트 안에 적힌 명령어를 위에서 아래로 빠르게 실행합니다.

또한 로그인 여부에 따라 **로그인 셸(Login Shell)**과 **비로그인 셸(Non-login Shell)**로 나뉘며, 이 차이는 `~/.bash_profile`, `~/.profile`, `~/.bashrc` 중 어떤 초기화 파일을 읽어 들이는지 결정합니다.

| 셸 종류 | 대표적인 실행 상황 | 주로 읽는 초기화 파일 |
| :--- | :--- | :--- |
| 대화형 로그인 셸 | SSH 접속, TTY 로그인 | `/etc/profile` → `~/.bash_profile` (또는 `~/.bash_login`, `~/.profile`) |
| 대화형 비로그인 셸 | 데스크톱 환경에서 새 터미널 탭 열기 | `/etc/bash.bashrc` → `~/.bashrc` |
| 비대화형 셸 | 셸 스크립트 실행, cron 작업 | `BASH_ENV` 환경 변수가 가리키는 파일 (보통 없음) |

---

## 1.2 Bash와 주요 셸 비교

유닉스 계열 시스템에는 여러 셸이 존재합니다. 그중 실무에서 자주 만나는 셸들을 비교하면 다음과 같습니다.

| 셸 | 약어/기원 | 특징 | 주 사용처 |
| :--- | :--- | :--- | :--- |
| `sh` | Bourne Shell (POSIX) | 가볍고 이식성이 뛰어남. 기능이 단순함 | 시스템 부팅 스크립트, 경량 컨테이너(`alpine`) |
| `dash` | Debian Almquist Shell | POSIX `sh` 구현체로 매우 빠름 | Ubuntu/Debian의 `/bin/sh` 기본 링크 |
| `bash` | Bourne-Again SHell | `sh` 호환 + 배열, 연관 배열, 확장 테스트 등 풍부한 기능 | Linux 기본 셸, 서버 자동화, CI/CD 스크립트 |
| `zsh` | Z Shell | 강력한 자동 완성, 테마(Oh My Zsh) 지원 | macOS 기본 대화형 셸, 개발자 개인 환경 |
| `fish` | Friendly Interactive SHell | 문법 강조·자동 제안 기본 내장. POSIX 비호환 | 대화형 터미널 작업 |

실무에서 **개인 터미널**에는 `zsh`나 `fish`를 쓰더라도, **서버에 배포하거나 팀과 공유하는 스크립트**는 거의 항상 **Bash**(또는 극한의 이식성이 필요할 때 POSIX `sh`)로 작성합니다. Linux 배포판 대부분과 GitHub Actions, GitLab CI, Jenkins 같은 자동화 도구가 Bash를 기본으로 제공하기 때문입니다.

### Bash의 발전과 5.x 버전

GNU 프로젝트가 개발한 Bash는 현재 5.x 계열(Ubuntu 22.04는 5.1, Ubuntu 24.04는 5.2, 최신 환경은 5.2~5.3)이 널리 쓰입니다. 4.x/5.x 버전에서는 다음과 같은 현대적인 기능을 사용할 수 있습니다.

- **연관 배열(`declare -A`)**: 키-값 쌍을 저장하는 딕셔너리 자료구조(Bash 4.0+)
- **대소문자 변환 확장**: `${var^^}`, `${var,,}` (Bash 4.0+)
- **참조 변수(`declare -n`)**: 다른 변수를 가리키는 nameref(Bash 4.3+)
- **EPOCHSECONDS / EPOCHREALTIME**: 외부 `date` 명령 호출 없이 현재 유닉스 타임스탬프를 바로 읽는 내장 변수(Bash 5.0+)
- **빠른 문자열 치환과 향상된 `wait -n`**: 백그라운드 작업 관리 및 성능 개선(Bash 5.1+)

> **주의**: macOS에 기본 설치된 `/bin/bash`는 라이선스(GPLv3) 정책 때문에 오래된 **Bash 3.2**입니다. macOS에서 이 책의 Bash 5.x 문법(연관 배열, `${var,,}` 등)을 그대로 실행하면 오류가 날 수 있으므로, 아래 안내에 따라 Homebrew로 최신 Bash를 설치해 사용하는 것을 권장합니다.

---

## 1.3 운영체제별 Bash 5.x 환경 준비하기

### Linux (Ubuntu / Debian / RHEL 계열)

대부분의 Linux 배포판에는 Bash 5.x가 이미 설치되어 있습니다. 터미널을 열고 다음 명령어로 버전을 확인합니다.

```bash
bash --version
```

실행 결과 예시:

```text
GNU bash, version 5.2.21(1)-release (x86_64-pc-linux-gnu)
Copyright (C) 2022 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
```

또한 현재 사용 중인 셸 경로와 시스템에 설치된 셸 목록은 다음 명령으로 확인할 수 있습니다.

```bash
echo "$SHELL"
cat /etc/shells
```

실행 결과 예시:

```text
/bin/bash
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
```

### macOS

macOS는 기본 로그인 셸이 `zsh`이며, 내장 `/bin/bash`는 3.2 버전입니다. Homebrew를 사용해 Bash 5.x를 별도로 설치합니다.

```bash
brew install bash
/opt/homebrew/bin/bash --version   # Apple Silicon Mac
# /usr/local/bin/bash --version    # Intel Mac
```

스크립트 상단 쉬뱅(Shebang)을 `#!/usr/bin/env bash`로 작성하면(2장에서 자세히 다룹니다), `PATH`에서 먼저 검색되는 Homebrew Bash 5.x를 자동으로 사용하게 됩니다. 기본 대화형 셸까지 바꿀 필요는 없으며, 스크립트 실행 시 `bash script.sh` 형태로 호출해도 됩니다.

### Windows (WSL2 또는 Git Bash)

Windows에서는 두 가지 방법으로 Bash 환경을 마련할 수 있습니다.

1. **WSL2(Windows Subsystem for Linux)** — 가장 권장하는 방법입니다. 실제 Linux 커널 위에서 Ubuntu 환경이 동작하므로 파일 권한, 패키지 설치, `cron`, `systemd` 등 모든 실습을 Linux와 동일하게 진행할 수 있습니다. PowerShell(관리자 권한)에서 아래 명령을 실행합니다.

   ```powershell
   wsl --install -d Ubuntu
   ```

2. **Git Bash** — Git for Windows 설치 시 함께 제공되는 경량 Bash 환경(MinGW/MSYS2 기반)입니다. Bash 5.x를 바로 사용할 수 있어 가볍게 시작하기 좋지만, 일부 Linux 전용 권한 모델(`chmod`)이나 시스템 도구의 동작이 실제 Linux와 다를 수 있습니다.

---

## 1.4 프롬프트 읽기와 기본 명령어 익히기

Bash 터미널을 열면 다음과 같은 프롬프트가 나타납니다.

```text
hamster@ubuntu:~/projects/hello$
```

각 구성 요소의 의미는 다음과 같습니다.

- `hamster`: 현재 로그인한 사용자 이름
- `ubuntu`: 호스트명(컴퓨터 이름)
- `~/projects/hello`: 현재 작업 디렉터리(`~`는 홈 디렉터리를 뜻함)
- `$`: 일반 사용자 권한 (`#`이면 최고 관리자인 `root` 권한이므로 주의)

### 명령어의 기본 구조

모든 셸 명령어는 **명령어 이름 + 옵션(Options) + 인자(Arguments)**의 형태를 가집니다.

```bash
ls -la /var/log
```

- `ls`: 실행할 명령어 (디렉터리 내용 조회)
- `-la`: 옵션 (`-l` 자세한 정보 출력과 `-a` 숨김 파일 표시를 결합)
- `/var/log`: 인자 (명령이 처리할 대상 경로)

GNU 계열 명령어는 짧은 옵션(`-a`)과 긴 옵션(`--all`)을 모두 지원하는 경우가 많습니다. 스크립트를 작성할 때는 가독성을 위해 `--all`, `--human-readable`처럼 긴 옵션을 쓰는 편이 유지보수에 유리합니다.

### 꼭 알아야 할 파일·디렉터리 기초 명령어

본격적으로 스크립트를 작성하기 전에 터미널에서 자주 쓰는 핵심 명령어를 한 번씩 실행해 봅시다.

```bash
# 현재 위치(절대 경로) 확인
pwd

# 홈 디렉터리 아래 실습 폴더 생성 후 이동
mkdir -p ~/bash-practice/ch01
cd ~/bash-practice/ch01

# 빈 파일 생성 및 내용 확인
touch memo.txt
echo "안녕하세요, Bash!" > memo.txt
cat memo.txt

# 파일 목록(권한, 크기, 수정 시간 포함) 확인
ls -lh

# 파일 복사, 이름 변경(이동), 삭제
cp memo.txt memo_backup.txt
mv memo_backup.txt old_memo.txt
rm old_memo.txt
```

실행 결과 예시 (`ls -lh` 부분):

```text
total 4.0K
-rw-r--r-- 1 hamster hamster 26 Dec 22 10:15 memo.txt
```

> **경고**: 터미널의 `rm` 명령은 휴지통으로 보내지 않고 파일을 **즉시 삭제**합니다. 특히 `rm -rf`는 하위 디렉터리까지 경고 없이 지우므로 실행하기 전에 경로를 두 번 확인하세요.

### 도움말을 스스로 찾는 법

외우는 양을 줄이려면 도움말 확인 습관이 중요합니다.

```bash
# 외부 명령어의 짧은 사용법
ls --help | head -n 5

# 상세 매뉴얼 페이지 열기 (종료는 q 키)
man ls

# Bash 내장 명령어의 도움말 확인
help cd
```

---

## 1.5 내장 명령어(Builtin), 외부 명령어, 별칭(Alias)

Bash에서 실행하는 명령어가 모두 `/bin`이나 `/usr/bin`에 들어 있는 독립 실행 파일은 아닙니다. `type` 명령을 사용하면 어떤 명령어가 어디서 오는지 정확히 알 수 있습니다.

```bash
type cd echo grep ls
```

실행 결과 예시:

```text
cd is a shell builtin
echo is a shell builtin
grep is /usr/bin/grep
ls is aliased to `ls --color=auto'
```

Bash가 명령어 이름을 해석하는 우선순위는 다음과 같습니다.

1. **별칭(Alias)**: 사용자가 `alias ll='ls -lh'`처럼 등록한 단축 이름
2. **예약어(Keyword)**: `if`, `for`, `while`, `case`, `[[` 등 Bash 문법 키워드
3. **함수(Function)**: 현재 셸이나 스크립트에 정의된 사용자 함수
4. **내장 명령어(Builtin)**: `cd`, `echo`, `printf`, `read`, `export`, `test` 등 Bash 바이너리 안에 직접 구현된 명령어
5. **외부 명령어(External Command)**: `PATH` 환경 변수에 나열된 디렉터리(`/usr/local/bin`, `/usr/bin`, `/bin` 등)에서 찾아 실행하는 별도의 프로그램(`grep`, `awk`, `curl`, `python3` 등)

### 왜 `cd`는 반드시 내장 명령어여야 할까요?

외부 명령어는 커널이 **자식 프로세스**를 새로 만들어 실행합니다. 자식 프로세스가 자신의 작업 디렉터리를 바꾸더라도 부모 셸(사용자가 보고 있는 터미널)의 작업 디렉터리는 바뀌지 않습니다. 따라서 현재 셸의 상태를 직접 변경해야 하는 `cd`, `export`, `alias`, `source` 등은 반드시 셸 내장 명령어로 구현되어 있습니다.

### 모든 가능성을 한 번에 보기: `type -a`

`echo`처럼 내장 명령어와 외부 명령어(`/usr/bin/echo`)가 동시에 존재하는 경우도 있습니다. `-a` 옵션을 주면 우선순위대로 모두 출력됩니다.

```bash
type -a echo
```

```text
echo is a shell builtin
echo is /usr/bin/echo
```

> **팁**: `which` 명령어도 경로를 찾는 데 자주 쓰이지만, `which`는 외부 프로그램이라 별칭이나 내장 명령어를 제대로 알지 못할 수 있습니다. Bash에서는 가급적 내장 명령어인 `type`이나 `command -v`를 사용하는 습관을 들이세요.

---

## 1.6 생산성을 높이는 터미널 단축키와 히스토리

대화형 Bash에서는 Readline 라이브러리가 제공하는 편집 단축키를 사용할 수 있습니다. 마우스나 화살표 키를 반복해서 누를 필요 없이 빠르게 명령어를 다룰 수 있습니다.

| 단축키 | 동작 |
| :--- | :--- |
| `Tab` | 명령어, 파일명, 디렉터리명 자동 완성 (두 번 누르면 후보 목록 표시) |
| `Ctrl + A` / `Ctrl + E` | 커서를 현재 줄의 맨 앞 / 맨 뒤로 이동 |
| `Ctrl + U` / `Ctrl + K` | 커서 앞쪽 / 뒤쪽 내용 모두 삭제 |
| `Ctrl + W` | 커서 앞의 단어 하나 삭제 |
| `Ctrl + R` | 과거 명령어 히스토리 역방향 검색 (다시 누르면 이전 일치 항목) |
| `Ctrl + L` | 터미널 화면 지우기 (`clear`와 동일) |
| `Ctrl + C` | 현재 실행 중인 명령어 강제 중단 (`SIGINT` 전송) |
| `Ctrl + D` | 입력 종료(EOF) 전송 / 빈 줄에서는 현재 셸 종료 |

과거에 입력한 명령어는 `history` 명령어로 조회하고 재실행할 수 있습니다.

```bash
history 5
```

```text
  101  pwd
  102  mkdir -p ~/bash-practice/ch01
  103  cd ~/bash-practice/ch01
  104  ls -lh
  105  history 5
```

방금 실행한 명령어를 다시 실행하려면 `!!`, `sudo`를 붙여 재실행하려면 `sudo !!`를 입력합니다. 또한 `bash` 명령어 자체의 현재 버전과 실행 환경 정보를 빠르게 점검하는 내장 변수들도 유용합니다.

```bash
echo "Bash 버전: $BASH_VERSION"
echo "현재 사용자: $USER"
echo "홈 디렉터리: $HOME"
echo "현재 경로: $PWD"
```

실행 결과 예시:

```text
Bash 버전: 5.2.21(1)-release
현재 사용자: hamster
홈 디렉터리: /home/hamster
현재 경로: /home/hamster/bash-practice/ch01
```

이렇게 몇 줄의 명령어만으로도 시스템의 상태를 즉시 확인하고 작업을 자동화할 수 있다는 점이 셸의 가장 큰 매력입니다. 다음 장에서는 이 명령어들을 파일로 묶어 나만의 첫 셸 스크립트를 만들고 실행 권한을 다루는 방법을 배워 보겠습니다.

---

## 요약

- **셸(Shell)**은 사용자의 명령을 해석해 운영체제 **커널(Kernel)**에 전달하는 프로그램이며, **터미널**은 셸의 입출력을 화면에 보여 주는 창입니다.
- **Bash**는 Linux와 CI/CD 환경의 표준 셸이며, macOS 기본 `/bin/bash`는 3.2 구버전이므로 Homebrew로 Bash 5.x를 설치해 사용하는 것이 좋습니다.
- Windows 사용자는 **WSL2(Ubuntu)** 또는 **Git Bash**로 실습 환경을 구성할 수 있습니다.
- 명령어는 **별칭 → 예약어 → 함수 → 내장 명령어 → 외부 명령어(`PATH`)** 순서로 해석되며, `type`과 `command -v`로 출처를 확인할 수 있습니다.
- `cd`, `export`, `source`처럼 현재 셸의 상태를 바꾸는 명령어는 자식 프로세스로 실행될 수 없으므로 반드시 내장 명령어입니다.
- `Tab`, `Ctrl+R`, `Ctrl+A`/`E`, `Ctrl+C`/`D` 단축키와 `man`, `help`, `--help` 도움말 습관이 터미널 생산성을 크게 높여 줍니다.

---

## 연습문제

1. **환경 점검하기**: 자신의 터미널에서 `bash --version`, `echo "$SHELL"`, `echo "$BASH_VERSION"`을 실행하고, 현재 사용 중인 셸이 Bash 5.x인지 확인해 보세요. macOS나 Windows 환경이라면 각각 어떤 경로의 `bash`가 실행되고 있는지 `command -v bash`로 확인해 보세요.
2. **명령어 정체 파악하기**: `type -a cd`, `type -a echo`, `type -a ls`, `type -a cat`, `type -a if`를 실행하고, 각 명령어가 별칭·예약어·내장 명령어·외부 명령어 중 무엇에 해당하는지 표로 정리해 보세요.
3. **내장 명령어와 외부 명령어**: 왜 `cd` 명령어가 외부 프로그램(`/usr/bin/cd`)으로 동작하면 현재 터미널의 디렉터리를 바꿀 수 없는지 '부모 프로세스'와 '자식 프로세스'의 관점에서 설명해 보세요.
4. **기초 파일 작업**: `~/bash-practice/ch01-ex` 디렉터리를 만들고 그 안에 `hello.txt` 파일을 생성한 뒤, `"Bash learning started"`라는 문구를 기록하고 내용을 화면에 출력한 다음, 파일을 `hello_bak.txt`로 복사해 `ls -la`로 결과를 확인해 보세요.
5. **도움말과 단축키**: `help read`와 `man mkdir`의 출력 방식을 비교해 보세요. 또한 `Ctrl + R`을 눌러 방금 실행했던 `mkdir` 명령어를 다시 찾아 실행해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 첫 셸 스크립트와 실행 권한 ▶](ch02-첫셸스크립트와실행권한.md)
