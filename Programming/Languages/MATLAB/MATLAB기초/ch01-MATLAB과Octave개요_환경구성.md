# 1장. MATLAB과 Octave 개요 및 환경 구성

[📖 목차](00-목차.md) | [다음: 2장. 기본 문법, 변수와 작업 공간 ▶](ch02-기본문법_변수와작업공간.md)

---

## 1.1 MATLAB과 GNU Octave의 역사와 철학

수치 해석과 행렬 연산을 손쉽게 수행하기 위한 도구의 역사는 1970년대 후반으로 거슬러 올라갑니다. 뉴멕시코 대학교의 클리브 몰러(Cleve Moler) 교수는 학생들이 Fortran으로 작성된 선형대수 라이브러리(**LINPACK**, **EISPACK**)를 직접 컴파일하지 않고도 대화형으로 행렬을 다룰 수 있도록 간단한 계산기 프로그램을 만들었습니다. 이 프로그램이 바로 **MATrix LABoratory**, 줄여서 **MATLAB**입니다.

1984년 클리브 몰러와 잭 리틀(Jack Little) 등이 **MathWorks**를 설립하면서 MATLAB은 C 언어로 재작성되고 상용화되었습니다. 이후 제어공학, 신호 처리, 영상 처리, 금융공학, 항공우주 등 다양한 분야의 **Toolbox**와 블록 다이어그램 시뮬레이터인 **Simulink**가 더해지며 공학계의 사실상 표준(de facto standard) 플랫폼으로 자리 잡았습니다.

한편 **GNU Octave**는 1988년 존 이튼(John W. Eaton) 등이 화학공학 반응기 설계 수업용으로 개발을 시작해 1994년 GNU 프로젝트의 일원으로 1.0 버전을 공개한 오픈소스 수치 계산 언어입니다. GNU Octave의 핵심 목표는 **MATLAB과 높은 수준의 언어 호환성**을 유지하면서도 누구나 자유롭게 설치·수정·배포할 수 있는 과학 계산 환경을 제공하는 것입니다.

> **한 줄 요약**: MATLAB은 산업·연구 전반에서 검증된 상용 통합 플랫폼이고, GNU Octave는 라이선스 부담 없이 동일한 핵심 문법으로 수치 계산을 수행할 수 있는 자유 소프트웨어 대안입니다.

---

## 1.2 MATLAB vs GNU Octave 상세 비교

이 책의 예제는 두 환경 모두에서 동작하도록 구성하지만, 실무에서는 프로젝트 성격과 예산, 팀 환경에 따라 도구를 선택하게 됩니다.

| 항목 | MATLAB (R2024a/b 기준) | GNU Octave (9.x 기준) |
|---|---|---|
| 라이선스 비용 | 유료 (개인/기업/학술/캠퍼스 라이선스) | 무료 (GNU GPL v3) |
| 설치 용량 | 본체 수 GB, 주요 Toolbox 포함 시 10~30 GB 이상 | 수백 MB 수준 (패키지 추가 시 소폭 증가) |
| 핵심 문법 호환 | 기준 사양 | 대부분 호환 (`.m` 파일 공유 가능) |
| 행렬·수치 계산 엔진 | BLAS/LAPACK + Intel MKL 등 최적화 | OpenBLAS/LAPACK 등 오픈소스 백엔드 |
| 확장 생태계 | 공식 Toolbox (Signal, Image, Control, Optimization 등) | Octave Forge 패키지 (`signal`, `image`, `control`, `statistics` 등) |
| GUI/시각화 | 통합 IDE, Live Script(`.mlx`), App Designer | Qt 기반 GUI, GNUplot/OpenGL(`qt`, `fltk`) 백엔드 |
| 자동화·배포 | MATLAB Compiler, Docker 이미지(라이선스 필요) | 컨테이너/CI 환경에 자유롭게 설치·실행 |
| 최신 문법 지원 | `arguments` 블록, `table`/`timetable`, `string` 배열 등 완전 지원 | 일부 최신 문법/함수는 미지원 또는 제한적 |

### 호환 코드를 작성하는 3가지 원칙

1. **기본 행렬·셀·구조체 위주로 작성**: `table`이나 `string("abc")` 대신, 두 환경에서 동일하게 동작하는 숫자 배열, 문자 벡터(`'abc'`), 셀 배열(`{}`), 구조체(`struct`)를 우선 사용하면 호환성이 매우 높습니다.
2. **문자열 구분과 출력 함수**: 이 책에서는 가급적 작은따옴표 `'...'` 문자 벡터와 `disp`, `fprintf`를 표준으로 사용합니다.
3. **패키지 의존성 명시**: Octave에서 `butter`, `hann`, `imread`의 확장 기능 등을 쓸 때는 스크립트 상단에 조건부 패키지 로드 코드를 넣어 두면 MATLAB과 Octave 양쪽에서 오류 없이 실행됩니다.

---

## 1.3 주요 공학·과학 활용 분야

MATLAB/Octave가 오랜 기간 사랑받는 이유는 **"수식을 거의 그대로 코드로 옮길 수 있는 표현력"** 덕분입니다.

- **제어공학 및 로보틱스**: 전달함수, 상태공간 모델링, PID 제어기 튜닝, 근궤적(Root Locus), 보드 선도(Bode Plot)
- **신호 처리 및 통신**: FFT 주파수 분석, 스펙트로그램, FIR/IIR 디지털 필터 설계, 변복조 시뮬레이션
- **기계·전기·항공 수치해석**: 유한차분/유한요소 방정식 풀이, 고유진동수 해석, 상미분방정식(ODE) 궤적 시뮬레이션
- **영상 처리 및 컴퓨터 비전**: 노이즈 제거 필터, 에지 검출, 히스토그램 분석, 모폴로지 연산
- **데이터 분석 및 프로토타이핑**: 실험 센서 데이터 전처리, 회귀·곡선 피팅, 논문/보고서용 고품질 2D·3D 그래프 작성

예를 들어 선형 연립방정식 $A\mathbf{x} = \mathbf{b}$ 를 푸는 코드는 두 환경 모두 단 한 줄이면 충분합니다.

```matlab
% 3원 1차 연립방정식 Ax = b 풀이 (MATLAB / Octave 공통)
A = [3, 2, -1;
     2, -2, 4;
    -1, 0.5, -1];
b = [1; -2; 0];

x = A \ b;
disp(x);
```

실행 결과:

```text
    1.0000
   -2.0000
   -2.0000
```

Python(NumPy)이나 C/C++로 별도의 헤더·임포트 없이 바로 행렬 리터럴과 백슬래시(`\`) 연산자를 사용할 수 있다는 점이 가장 큰 매력입니다.

---

## 1.4 운영체제별 설치 가이드

### A. GNU Octave 설치 (무료, 빠른 시작 권장)

#### Windows

1. 공식 사이트([octave.org/download](https://octave.org/download))에서 최신 64비트 설치 파일(`octave-9.x.x-w64-installer.exe`)을 내려받아 실행합니다.
2. 또는 **winget** 패키지 관리자로 터미널에서 간편하게 설치할 수 있습니다.

```bash
winget install --id GNU.Octave -e
```

설치 후 시작 메뉴에서 **GNU Octave (GUI)** 또는 **GNU Octave (CLI)**를 실행합니다.

#### macOS

Homebrew를 사용하는 것이 가장 깔끔합니다.

```bash
brew update
brew install octave
```

GUI 대신 터미널에서 빠르게 실행하려면 `octave --no-gui` 명령을 사용합니다.

#### Linux (Ubuntu / Debian 기준)

```bash
sudo apt update
sudo apt install -y octave octave-signal octave-image octave-statistics octave-control
```

Ubuntu/Debian 계열에서는 자주 쓰는 Octave Forge 패키지를 `apt`로 함께 설치하면 컴파일 과정을 건너뛸 수 있어 편리합니다. Fedora/RHEL 계열에서는 `sudo dnf install octave`를 사용합니다.

### B. MATLAB 설치

1. [mathworks.com](https://www.mathworks.com) 계정을 생성하고 라이선스(대학교 캠퍼스 라이선스, 개인/기업 라이선스, 30일 평가판 등)를 연결합니다.
2. 운영체제용 **MATLAB Installer**를 다운로드해 실행합니다.
3. 설치 단계에서 이 책의 실습에 도움이 되는 권장 Toolbox를 선택합니다.
   - **MATLAB** (필수 코어)
   - **Signal Processing Toolbox** (13장, 18장)
   - **Image Processing Toolbox** (16장)
   - **Statistics and Machine Learning Toolbox** (14장 일부)
   - **Optimization Toolbox** (선택)
4. 설치 후 터미널에서도 실행하려면 Windows는 자동으로 `PATH`에 추가되며, Linux/macOS에서는 `/usr/local/MATLAB/R2024b/bin` 등을 `PATH`에 등록합니다.

---

## 1.5 CLI와 GUI 인터페이스 익히기

두 환경 모두 **GUI(그래픽 사용자 인터페이스)**와 **CLI(명령줄 인터페이스)** 모드를 제공합니다.

### GUI의 핵심 패널 구성

MATLAB과 Octave GUI는 매우 유사한 4대 핵심 영역으로 구성됩니다.

1. **현재 폴더(Current Folder / File Browser)**: 작업 중인 `.m` 스크립트와 데이터 파일(`.csv`, `.mat`)이 위치한 디렉터리입니다.
2. **명령 창(Command Window)**: `>>` 프롬프트에 명령을 한 줄씩 입력하고 즉시 결과를 확인하는 대화형 실행 창입니다.
3. **작업 공간(Workspace)**: 현재 메모리에 올라와 있는 변수 이름, 크기, 자료형, 값을 실시간으로 보여줍니다.
4. **편집기(Editor)**: 여러 줄의 스크립트나 함수를 작성하고 저장·디버깅하는 코드 에디터입니다.

### CLI(헤드리스/터미널) 실행

서버 환경이나 자동화 스크립트에서 GUI 없이 `.m` 파일을 실행할 때는 다음과 같이 호출합니다.

```bash
# GNU Octave CLI 대화형 진입
octave --no-gui

# GNU Octave로 스크립트 파일 직접 실행 후 종료
octave --no-gui --eval "run('hello.m')"
octave --no-gui hello.m

# MATLAB 헤드리스 모드 실행 (최신 권장: -batch)
matlab -batch "run('hello.m')"

# 구버전 MATLAB 호환 실행
matlab -nodisplay -nosplash -nodesktop -r "run('hello.m'); exit;"
```

### 첫 번째 버전 확인 스크립트

명령 창에서 현재 실행 환경이 MATLAB인지 Octave인지 확인하고 버전을 출력해 봅시다.

```matlab
% 환경 및 버전 확인 (MATLAB / Octave 공통)
v = ver;
disp(v(1));

% 현재 실행 환경 판별 헬퍼 패턴
isOctave = exist('OCTAVE_VERSION', 'builtin') ~= 0;
if isOctave
    fprintf('실행 환경: GNU Octave %s\n', version());
else
    fprintf('실행 환경: MATLAB %s\n', version());
end
```

Octave에서의 출력 예시:

```text
  scalar structure containing the fields:

    Name = Octave
    Version = 9.2.0
    Release =
    Date = 2024-06-03

실행 환경: GNU Octave 9.2.0
```

---

## 1.6 패키지(Octave)와 Toolbox(MATLAB) 관리

MATLAB은 라이선스가 있는 Toolbox의 함수를 바로 호출할 수 있지만, GNU Octave는 **패키지 설치 → 패키지 로드**의 2단계를 거쳐야 합니다.

### Octave 패키지 설치·조회·로드

```matlab
% 1. 설치된 패키지 목록 확인
pkg list

% 2. Octave Forge에서 온라인 설치 (최초 1회)
%    인터넷 연결 필요, Linux apt로 설치했다면 생략 가능
pkg install -forge signal
pkg install -forge image
pkg install -forge control
pkg install -forge statistics

% 3. 현재 세션에 패키지 로드 (새 세션마다 필요)
pkg load signal
pkg load image

% 4. 로드된 패키지 해제
pkg unload image
```

`pkg list` 실행 출력 예시 (`*` 표시가 현재 메모리에 로드된 패키지입니다):

```text
Package Name  | Version | Installation directory
--------------+---------+-----------------------
     control  |   4.0.1 | /usr/share/octave/packages/control-4.0.1
       image *|  2.14.0 | /usr/share/octave/packages/image-2.14.0
      signal *|  1.4.5  | /usr/share/octave/packages/signal-1.4.5
```

### MATLAB에서 설치된 Toolbox 확인

```matlab
% 설치된 제품 및 버전 목록 출력
ver

% 특정 Toolbox 라이선스/설치 여부 확인
hasSignal = license('test', 'Signal_Toolbox');
fprintf('Signal Processing Toolbox 사용 가능 여부: %d\n', hasSignal);
```

### 양쪽 호환을 위한 안전한 패키지 로더 패턴

앞으로 13장(신호 처리)과 16장(이미지 처리) 예제에서 다음과 같은 관용구를 사용하면 MATLAB에서는 아무 일도 하지 않고 넘어가며, Octave에서는 필요한 패키지를 자동으로 로드합니다.

```matlab
% MATLAB과 Octave 양쪽에서 안전하게 동작하는 상단 헤더
if exist('OCTAVE_VERSION', 'builtin') ~= 0
    pkg load signal;
end
```

### 시작 파일(`startup.m` / `.octaverc`) 활용

매번 새 세션을 열 때마다 `pkg load signal`이나 경로 추가(`addpath`)를 반복하기 번거롭다면 시작 파일을 사용하세요.

- **MATLAB**: 작업 경로 또는 `userpath` 폴더에 `startup.m` 파일 생성
- **GNU Octave**: 사용자 홈 디렉터리(`~/.octaverc`) 파일 생성

```matlab
% ~/.octaverc 예시 (Octave 시작 시 자동 실행)
more off;                      % 긴 출력 시 페이지 대기 끄기
format compact;                % 줄 간격 조밀하게 표시
if exist('OCTAVE_VERSION', 'builtin') == 0
    % MATLAB 전용 설정 위치
else
    try
        pkg load signal;
    catch
        % 패키지가 아직 설치되지 않은 경우 무시
    end
end
```

---

## 1.7 흔한 실수와 주의사항

1. **현재 폴더가 스크립트 위치와 다름**: `edit myscript.m`으로 작성한 뒤 실행했는데 `'myscript' undefined` 오류가 난다면, 명령 창의 현재 폴더(`pwd`)가 스크립트 파일이 있는 폴더인지 확인하고 `cd`로 이동하거나 `addpath`로 경로를 추가하세요.
2. **Octave에서 `butter` / `hann` / `imread` 확장 함수 오류**: `warning: the 'butter' function belongs to the signal package` 메시지가 보인다면 `pkg load signal`을 아직 실행하지 않은 상태입니다.
3. **한글 경로 및 공백 문제**: 스크립트나 `.mat` 파일이 한글이나 공백이 포함된 깊은 경로에 있으면 일부 외부 라이브러리나 구버전 도구에서 읽기 오류가 발생할 수 있습니다. 실습 프로젝트 폴더는 가능하면 `C:\matlab_work`나 `~/matlab_work`처럼 영문·숫자·밑줄(`_`) 위주로 구성하는 것을 권장합니다.
4. **파일명 규칙 위반**: `.m` 스크립트/함수 파일명은 **반드시 영문자로 시작**하고 하이픈(`-`) 대신 밑줄(`_`)을 사용해야 합니다. 예를 들어 `my-test.m`은 명령 창에서 뺄셈 연산(`my - test`)으로 해석되어 실행되지 않습니다.

---

## 요약

- MATLAB은 MathWorks의 상용 공학 플랫폼이고, GNU Octave는 높은 문법 호환성을 갖춘 GPL v3 오픈소스 대안입니다.
- 두 환경 모두 GUI(현재 폴더, 명령 창, 작업 공간, 편집기)와 CLI(`matlab -batch`, `octave --no-gui`) 실행을 지원합니다.
- Octave에서는 확장 기능을 쓰기 전에 `pkg install -forge <이름>`(최초 1회)과 `pkg load <이름>`(세션마다)이 필요합니다.
- 스크립트 상단에 `exist('OCTAVE_VERSION', 'builtin') ~= 0` 분기를 두면 MATLAB과 Octave 양쪽에서 깔끔하게 동작하는 코드를 작성할 수 있습니다.
- 작업 폴더 경로와 `.m` 파일명은 공백·특수문자·하이픈을 피해 영문과 밑줄로 구성합니다.

---

## 연습문제

1. 자신의 PC에 GNU Octave 또는 MATLAB을 설치하고, 명령 창에서 `pwd`, `version`, `ver` 명령을 실행해 현재 작업 경로와 버전을 확인하세요.
2. 현재 실행 환경이 MATLAB인지 GNU Octave인지 판별해 `"Hello, <환경명> <버전>!"` 형식으로 출력하는 `check_env.m` 스크립트를 작성하고 CLI 모드에서 실행해 보세요.
3. (Octave 사용자) `pkg list` 명령으로 설치된 패키지를 확인하고, `signal` 패키지가 없다면 설치한 뒤 `pkg load signal` 후 `hann(8)`의 출력을 확인해 보세요. (MATLAB 사용자) `license('test', 'Signal_Toolbox')`와 `hann(8)`을 실행해 보세요.
4. `addpath`와 `startup.m`(또는 `.octaverc`)의 역할 차이를 정리하고, 새 실습 폴더 `lab01`을 만들어 그 안의 스크립트를 다른 폴더에서도 실행할 수 있게 경로를 등록해 보세요.

---

[📖 목차](00-목차.md) | [다음: 2장. 기본 문법, 변수와 작업 공간 ▶](ch02-기본문법_변수와작업공간.md)
