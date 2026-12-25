# 부록. 레퍼런스, 치트시트와 용어집

[◀ 이전: 18장. 실전 프로젝트: 센서 신호 분석 및 필터 대시보드](ch18-실전프로젝트_센서신호분석및필터대시보드.md) | [📖 목차](00-목차.md)

---

이 부록은 실무와 학습 중 자주 찾아보게 되는 MATLAB vs GNU Octave 호환성 표, Python/NumPy 전환 치트시트, 핵심 함수 요약, 흔한 오류 해결법, 주요 용어집을 한눈에 정리합니다.

---

## A.1 MATLAB vs GNU Octave 호환성 매트릭스

| 기능 / 영역 | MATLAB | GNU Octave | 호환성 팁 |
|---|---|---|---|
| 기본 행렬/선형대수 | 기본 내장 | 기본 내장 | 거의 100% 호환 |
| 주석 기호 | `%` | `%` 또는 `#` | 이식성을 위해 `%`만 사용 |
| 문자열 리터럴 | `'char'` 및 `"string"` | 주로 `'char'` | 호환 코드에서는 작은따옴표 `'...'` 사용 |
| 블록 종료 | `end` | `end` / `endif` / `endfor` | 이식성을 위해 `end` 사용 |
| 대입 연산자 | `=` | `=` | `+=`, `++` 등 C 스타일 축약 연산자는 MATLAB 미지원 |
| 신호 처리 (`butter`, `filtfilt`) | Signal Processing Toolbox | `pkg load signal` | 스크립트 시작 시 `pkg load` 분기 처리 |
| 이미지 처리 (`histeq`, `edge`, `imerode`) | Image Processing Toolbox | `pkg load image` | `imbinarize` 대신 `im2bw` 또는 직접 비교 |
| 테이블 (`table`, `readtable`) | 기본 내장 | 제한적 (`dataframe`/`io` 패키지) | 공용 코드는 행렬/구조체/`dlmread` 권장 |
| CSV 읽기/쓰기 | `readmatrix` / `writematrix` | `dlmread` / `dlmwrite` / `fprintf` | `exist('readmatrix','file')`로 분기 |
| 난수 시드 고정 | `rng(42)` | `rand('seed',42); randn('seed',42)` | `exist('OCTAVE_VERSION','builtin')` 분기 |
| 단위 테스트 | `matlab.unittest` (`runtests`) | `%!test` + `assert` (`test`) | 함수 파일 하단 `%!test`는 MATLAB이 무시 |
| 프로파일러 | `profile viewer` | `profshow(profile('info'))` | 공통 명령 `profile on/off` 지원 |
| GUI / 앱 빌더 | App Designer (`.mlapp`) | 제한적 (`uicontrol`) | 플랫폼 종속적이므로 로직과 UI 분리 |

---

## A.2 Python / NumPy → MATLAB 전환 치트시트

| 작업 | Python / NumPy | MATLAB / Octave |
|---|---|---|
| 인덱스 시작 | `0`부터 (`a[0]`, `a[-1]`) | **`1`부터** (`a(1)`, `a(end)`) |
| 슬라이싱 | `a[1:4]` (끝 **미포함**: 1, 2, 3) | `a(2:4)` (끝 **포함**: 2, 3, 4) |
| 행렬 곱 | `A @ B` 또는 `np.dot(A, B)` | `A * B` |
| 원소별 곱 / 거듭제곱 | `A * B`, `A ** 2` | `A .* B`, `A .^ 2` |
| 전치 / 켤레전치 | `A.T`, `A.conj().T` | `A.'`, `A'` |
| 0 / 1 / 단위 행렬 | `np.zeros((3,4))`, `np.ones((3,4))`, `np.eye(3)` | `zeros(3,4)`, `ones(3,4)`, `eye(3)` |
| 등간격 벡터 | `np.linspace(0, 1, 100)` | `linspace(0, 1, 100)` |
| 배열 연결 (가로/세로) | `np.hstack([A,B])`, `np.vstack([A,B])` | `[A, B]`, `[A; B]` |
| 평탄화(1D 열벡터) | `A.ravel()` (행 우선) | `A(:)` (열 우선) |
| 선형 시스템 `Ax = b` | `np.linalg.solve(A, b)` | `A \ b` |
| 고유값 / SVD | `np.linalg.eig(A)`, `np.linalg.svd(A)` | `eig(A)`, `svd(A)` |
| 조건부 논리 | `np.where(x > 0, x, 0)` | `max(x, 0)` 또는 `x .* (x > 0)` |
| 출력 | `print(f"{v:.2f}")` | `fprintf('%.2f\n', v)` |
| 메모리 배치 | C-order (행 우선) | **Fortran-order (열 우선)** |

---

## A.3 핵심 함수 빠른 참조

### 행렬 및 배열

```matlab
size(A)            % 각 차원의 크기 [m, n]
length(v)          % 가장 긴 차원의 길이
numel(A)           % 전체 원소 개수
reshape(A, m, n)   % 열 우선 순서로 크기 변경
repmat(A, r, c)    % 행렬 타일링 복제
find(A > 0)        % 조건을 만족하는 선형 인덱스 반환
sort(A, dim)       % 정렬 ([vals, idx] = sort(...))
unique(v)          % 중복 제거 및 정렬
sparse(I, J, V)    % 희소 행렬 생성
nnz(S)             % 0이 아닌 원소 개수
```

### 시각화(Plot)

```matlab
figure; plot(x, y, 'b-', 'LineWidth', 1.5);
hold on; grid on; box on;
xlabel('Time (s)'); ylabel('Amplitude');
title('Signal Plot'); legend('Ch1', 'Ch2', 'Location', 'best');
xlim([0 10]); ylim([-2 2]);
subplot(2, 2, 1);           % 다중 패널 배치
scatter(x, y, 25, c, 'filled');
histogram(data, 30);
imagesc(Z); colorbar; axis image;
print(gcf, 'out.png', '-dpng', '-r150');
```

### 신호 처리 및 수학

```matlab
fft(x) / ifft(X)            % 고속 푸리에 변환 / 역변환
fftshift(X)                 % 영주파수를 중심으로 이동
detrend(x, 1)               % 선형 추세 제거
conv(x, h, 'same')          % 1D 합성곱
[b, a] = butter(n, Wn, 'bandpass');
y = filtfilt(b, a, x);      % 영위상 양방향 필터링
interp1(x, y, xq, 'linear') % 1D 보간
polyfit(x, y, deg)          % 다항식 회귀 계수
ode45(@f, tspan, y0)        % 비강성 상미분방정식 풀이
fzero(@f, x0)               % 1변수 방정식 근 탐색
fminsearch(@f, x0)          % 무제약 최적화
```

---

## A.4 자주 만나는 오류와 해결법

| 오류 메시지 | 주요 원인 | 해결 방법 |
|---|---|---|
| `Index exceeds the number of array elements` / `out of bound` | 0번 인덱스 사용 또는 배열 길이 초과 | MATLAB/Octave는 **1-based** 인덱스입니다. `1:length(x)` 범위 확인 |
| `Matrix dimensions must agree` / `nonconformant arguments` | 행렬 크기 불일치 또는 `*`와 `.*` 혼동 | `size(A)`, `size(B)` 출력 후 원소별 연산이면 `.*`, `./`, `.^` 사용 |
| `Undefined function or variable 'xxx'` | 오타, 경로 미추가, 또는 툴박스/패키지 미로드 | `which xxx` 확인, `addpath`, Octave는 `pkg load signal`/`image` 실행 |
| `Output argument not assigned during call` | 함수의 모든 분기에서 반환 변수 미대입 | 함수 시작 부분에 기본값 초기화 또는 모든 `if/else` 분기 점검 |
| `Maximum recursion limit reached` | 종료 조건 없는 재귀 또는 함수명=내장함수 충돌 | 재귀 종료 조건 확인, 파일명과 내장 함수명 중복 피하기 |
| `Warning: Matrix is singular to working precision` | 역행렬이 존재하지 않거나 조건수(cond)가 매우 큼 | `cond(A)` 확인, `inv(A)` 대신 `\` 또는 의사역행렬 `pinv(A)` 사용 |

---

## A.5 주요 용어집

- **벡터화(Vectorization)**: `for` 루프 대신 배열 전체에 대한 내장 연산을 사용해 코드 간결성과 실행 속도를 높이는 기법.
- **사전 할당(Preallocation)**: 루프 진입 전에 `zeros`/`ones` 등으로 결과 배열의 메모리를 미리 확보해 반복적인 복사를 방지하는 기법.
- **열 우선(Column-Major)**: 2차원 배열을 메모리에 저장할 때 첫 번째 열부터 세로 방향으로 연속 배치하는 방식.
- **희소 행렬(Sparse Matrix)**: 대부분의 원소가 0인 행렬에서 비영(non-zero) 원소의 좌표와 값만 저장하는 압축 자료구조.
- **나이퀴스트 주파수(Nyquist Frequency)**: 샘플링 주파수 `fs`의 절반(`fs/2`)으로, 에일리어싱 없이 표현 가능한 최대 주파수.
- **영위상 필터링(Zero-Phase Filtering)**: `filtfilt`처럼 신호를 정방향·역방향 두 번 통과시켜 위상 지연을 상쇄하는 기법.
- **Otsu 임계값(Otsu Thresholding)**: 전경과 배경 클래스 간 분산이 최대가 되도록 이진화 임계값을 자동 산출하는 알고리즘.
- **크레스트 팩터(Crest Factor)**: 신호의 피크(최대 절댓값)를 RMS로 나눈 비율로, 충격성 진동/스파이크 탐지 지표로 활용.
- **MAD (Median Absolute Deviation)**: 중앙값으로부터의 절대 편차의 중앙값. 이상치에 영향을 받지 않는 강건한 산포도 척도.
- **SNR (Signal-to-Noise Ratio)**: 신호 전력 대비 노이즈 전력의 비를 데시벨(`10*log10(P_sig/P_noise)`)로 나타낸 품질 지표.

---

[◀ 이전: 18장. 실전 프로젝트: 센서 신호 분석 및 필터 대시보드](ch18-실전프로젝트_센서신호분석및필터대시보드.md) | [📖 목차](00-목차.md)
