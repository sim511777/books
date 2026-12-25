# 10장. 파일 입출력: CSV, MAT, JSON 처리

[◀ 이전: 9장. 3D 플롯, 등고선과 애니메이션](ch09-3D플롯_등고선과애니메이션.md) | [📖 목차](00-목차.md) | [다음: 11장. 수치해석: 다항식, 보간과 근 찾기 ▶](ch11-수치해석_다항식_보간과근찾기.md)

---

실무 데이터 분석과 시뮬레이션은 메모리 안에서만 끝나지 않습니다. 센서 로그(CSV), 중간 계산 결과(MAT), 대용량 바이너리 파일, 웹 API 교환 포맷(JSON)을 안정적으로 읽고 쓸 수 있어야 합니다. 이 장에서는 고수준 입출력 함수부터 C 스타일 저수준 파일 스트림(`fopen`/`fclose`), 바이너리 입출력, JSON 직렬화까지 MATLAB과 GNU Octave 양쪽에서 안전하게 동작하는 패턴을 익힙니다.

---

## 10.1 작업공간 저장과 불러오기: `save`와 `load` (`.mat`)

`.mat` 파일은 MATLAB/Octave 고유의 바이너리 형식으로 변수명, 타입, 행렬 차원을 손실 없이 그대로 보존합니다.

```matlab
A = rand(500, 500);
label = 'experiment_01';
meta = struct('fs', 1000, 'unit', 'V');

% 기본 저장 (v7 형식, 2GB 미만 변수에 적합하고 빠름)
save('results_v7.mat', 'A', 'label', 'meta', '-v7');

% 대용량(2GB 이상) 변수 및 HDF5 기반 호환이 필요한 경우 (v7.3)
% save('results_v73.mat', 'A', 'label', 'meta', '-v7.3');

% 구조체로 안전하게 불러오기 (기존 작업공간 변수 덮어쓰기 방지)
S = load('results_v7.mat');
fprintf('라벨: %s, 샘플링: %d Hz\n', S.label, S.meta.fs);
fprintf('행렬 크기: %d x %d\n', size(S.A, 1), size(S.A, 2));
```

| MAT 버전 | 특징 | 권장 상황 |
| :--- | :--- | :--- |
| `-v6` | 압축 없음, 매우 빠른 속도 | 단순 행렬, 구형 Octave/MATLAB 교환 |
| `-v7` (기본) | zlib 압축, 변수당 최대 2GB | 일반적인 연구·실무 데이터 (가장 호환성 높음) |
| `-v7.3` | HDF5 기반, 2GB 초과 지원, 부분 읽기(`matfile`) 가능 | 초대용량 배열, Python(`h5py`)과 직접 연동 |

> **Octave 호환성 참고**: GNU Octave는 기본적으로 `-mat-binary`(v6 호환)나 `-text` 형식을 쓸 수 있으며, HDF5 라이브러리가 링크된 빌드에서는 `-v7.3`(`-hdf5`)도 지원합니다. 두 환경 간 안정적인 교환에는 **`-v7`** 옵션을 명시하는 것이 가장 무난합니다.

---

## 10.2 CSV 및 구분자 텍스트 파일 처리

### 최신 MATLAB 고수준 API: `readmatrix`, `writematrix`, `readtable`

MATLAB R2019a 이후에는 헤더, 결측치, 혼합 데이터 타입을 자동 처리하는 `readmatrix`, `writematrix`, `readtable` 사용이 표준입니다.

```matlab
% 행렬을 CSV로 저장하고 다시 읽기 (MATLAB R2019a+)
M = [1 10.5 0.01;
     2 11.2 0.03;
     3 10.8 0.02];

writematrix(M, 'sensor.csv');
M_loaded = readmatrix('sensor.csv');
disp(M_loaded);

% 헤더가 포함된 혼합 CSV를 테이블로 읽기 (MATLAB 전용)
% T = readtable('experiment_log.csv');
% disp(head(T));
```

### MATLAB · Octave 공통 함수: `csvwrite`/`csvread`, `dlmread`/`dlmwrite`

GNU Octave에서는 `readmatrix`/`readtable`이 버전별로 제한되거나 미지원인 경우가 많습니다. 숫자 데이터만 담긴 파일이라면 `dlmwrite`/`dlmread` 또는 `csvwrite`/`csvread`가 가장 높은 호환성을 보입니다.

```matlab
M = [0.0, 1.25, 3.40;
     0.1, 1.31, 3.52;
     0.2, 1.48, 3.61];

% 구분자 지정 저장 (Octave · MATLAB 공통)
dlmwrite('data_tab.txt', M, 'delimiter', '\t', 'precision', '%.4f');
csvwrite('data_num.csv', M);

% 헤더가 1줄 있는 CSV에서 숫자 영역만 읽기 (0-기반 행/열 오프셋!)
% dlmread(filename, delimiter, R1, C1)
% M_skip = dlmread('with_header.csv', ',', 1, 0);
M_read = csvread('data_num.csv');
disp(M_read);
```

> **주의**: `csvread`와 `dlmread`의 행/열 오프셋(`R1`, `C1`)은 MATLAB의 일반 인덱싱(1-기반)과 달리 **0-기반**입니다! 첫 줄(헤더)을 건너뛰려면 `R1 = 1`을 전달하세요.

---

## 10.3 저수준 파일 입출력: `fopen`, `fprintf`, `fscanf`, `textscan`, `fclose`

복잡한 로그 포맷, 헤더와 숫자가 섞인 텍스트, 스트리밍 방식의 한 줄씩 읽기에는 저수준 파일 I/O가 필수입니다.

### `fopen`과 `fprintf`로 정형 텍스트 작성

```matlab
filename = 'report.csv';
fid = fopen(filename, 'w');
if fid == -1
    error('파일을 열 수 없습니다: %s', filename);
end

% 헤더 작성
fprintf(fid, 'id,name,score\n');

ids = [101, 102, 103];
names = {'Kim', 'Lee', 'Park'};
scores = [92.5, 88.0, 95.3];

for k = 1:length(ids)
    fprintf(fid, '%d,%s,%.1f\n', ids(k), names{k}, scores(k));
end

fclose(fid); % 반드시 닫아야 버퍼가 디스크에 플러시됨
```

### `textscan`으로 혼합 타입 CSV 읽기 (MATLAB · Octave 공통)

```matlab
fid = fopen('report.csv', 'r');
if fid == -1
    error('파일을 열 수 없습니다.');
end

% 헤더 1줄 건너뛰고 포맷 지정 읽기
C = textscan(fid, '%d %s %f', 'Delimiter', ',', 'HeaderLines', 1);
fclose(fid);

ids_in = C{1};
names_in = C{2};
scores_in = C{3};

for k = 1:length(ids_in)
    fprintf('ID=%d | 이름=%s | 점수=%.1f\n', ids_in(k), names_in{k}, scores_in(k));
end
```

```text
ID=101 | 이름=Kim | 점수=92.5
ID=102 | 이름=Lee | 점수=88.0
ID=103 | 이름=Park | 점수=95.3
```

### `fscanf`로 순수 숫자 빠르게 읽기

```matlab
fid = fopen('data_num.csv', 'r');
data = fscanf(fid, '%f,%f,%f', [3, Inf]); % 열 우선으로 채워짐!
fclose(fid);
data = data'; % 원래의 (행 x 열) 형태로 전치
disp(data);
```

> **팁**: `fscanf`는 MATLAB의 열 우선(column-major) 메모리 구조 때문에 지정한 크기 `[3, Inf]`의 각 **열**을 먼저 채웁니다. 파일의 한 줄을 행으로 쓰려면 반드시 전치(`'`)를 적용하세요.

---

## 10.4 바이너리 입출력: `fwrite`와 `fread`

수백만 개의 센서 샘플이나 임베디드 장비의 raw 데이터를 텍스트로 저장하면 용량이 커지고 파싱 속도가 느려집니다. 바이너리 I/O는 메모리 바이트를 직접 읽고 씁니다.

```matlab
% 바이너리 파일 쓰기 (float32, little-endian)
sig = single(sin(2*pi*5*linspace(0, 1, 1000)));

fid = fopen('signal.bin', 'wb');
if fid == -1, error('쓰기 실패'); end
count = fwrite(fid, sig, 'float32', 0, 'ieee-le');
fclose(fid);
fprintf('%d개의 float32 샘플 저장 완료\n', count);

% 바이너리 파일 읽기
fid = fopen('signal.bin', 'rb');
if fid == -1, error('읽기 실패'); end
sig_read = fread(fid, Inf, 'float32=>single', 0, 'ieee-le');
fclose(fid);

max_diff = max(abs(sig(:) - sig_read(:)));
fprintf('원본과 최대 오차: %e\n', max_diff);
```

주요 정밀도 문자열:
- `'uint8'`, `'int16'`, `'int32'` — 정수형 센서/이미지 데이터
- `'float32'` (`'single'`), `'float64'` (`'double'`) — 부동소수점 데이터
- `'ieee-le'` (리틀 엔디안, x86/ARM 기본), `'ieee-be'` (빅 엔디안, 네트워크/구형 장비)

---

## 10.5 JSON 데이터 처리: `jsonencode`와 `jsondecode`

웹 API 응답, 설정 파일(`config.json`), Python/JavaScript와의 구조화된 데이터 교환에는 JSON이 표준입니다.

```matlab
% 구조체 → JSON 문자열
cfg = struct();
cfg.project = 'wave_sim';
cfg.dt = 0.01;
cfg.steps = 500;
cfg.params = [1.5, 2.0, 3.25];
cfg.enableLog = true;

json_str = jsonencode(cfg);
disp(json_str);

% 파일로 저장
fid = fopen('config.json', 'w');
fprintf(fid, '%s\n', json_str);
fclose(fid);

% JSON 파일 읽기 → 구조체
raw = fileread('config.json');
cfg_loaded = jsondecode(raw);
fprintf('프로젝트: %s, dt=%.3f, steps=%d\n', ...
        cfg_loaded.project, cfg_loaded.dt, cfg_loaded.steps);
```

```text
{"project":"wave_sim","dt":0.01,"steps":500,"params":[1.5,2,3.25],"enableLog":true}
프로젝트: wave_sim, dt=0.010, steps=500
```

> **Octave 호환성 참고**: 최신 GNU Octave(7.x 이상)는 `jsonencode`/`jsondecode`를 기본 내장하고 있습니다. 구버전 Octave(6.x 이하)에서는 `pkg install -forge jsonlab` 또는 `io` 패키지를 사용하거나, Python 전처리 스크립트를 통해 CSV/MAT로 변환하는 방식을 권장합니다.

---

## 10.6 자주 하는 실수와 주의점

1. **`fclose` 누락**: 루프나 에러 발생 시 `fclose(fid)`를 호출하지 않으면 파일 디스크립터가 고갈되고 버퍼 내용이 저장되지 않을 수 있습니다. MATLAB/Octave에서는 `cleanupObj = onCleanup(@() fclose(fid));` 패턴을 쓰면 예외가 발생해도 안전하게 닫힙니다.
2. **UTF-8 한글 깨짐**: Windows 환경에서는 `fopen(file, 'r', 'n', 'UTF-8')`처럼 인코딩을 명시하면 한글 CSV가 깨지지 않습니다.
3. **정밀도 손실**: `csvwrite`는 기본적으로 유효숫자 5자리만 출력합니다. 고정밀 수치를 텍스트로 저장할 때는 `dlmwrite(..., 'precision', '%.12g')` 또는 `fprintf`를 사용하세요.
4. **Windows 줄바꿈**: 텍스트 파일 작성 시 `fopen(file, 'wt')`를 사용하면 Windows에서 `\n`이 `\r\n`으로 자동 변환됩니다. 바이너리 파일은 반드시 `'wb'`/`'rb'`를 쓰세요.

---

## 요약

- MATLAB/Octave 간 변수 손실 없는 교환은 `save(..., '-v7')`와 구조체 반환형 `S = load(...)`가 가장 안전합니다.
- 단순 숫자 CSV는 `readmatrix`/`writematrix`(최신 MATLAB) 또는 `dlmread`/`dlmwrite`(공통)를 사용합니다.
- 헤더와 문자열이 섞인 비정형 텍스트는 `fopen` → `textscan` → `fclose` 조합으로 정밀하게 파싱합니다.
- 대용량 수치 데이터는 `fwrite`/`fread`로 바이너리 직렬화하고, 설정/API 데이터는 `jsonencode`/`jsondecode`를 활용합니다.

---

## 연습문제

1. $100 \times 100$ 난수 행렬 `A`와 실험 메타데이터 구조체 `info`를 `-v7` 형식의 `.mat` 파일로 저장한 뒤, 작업공간을 비우고(`clear`) 구조체 변수 `S`로 다시 불러와 평균과 분산을 출력하세요.
2. `fopen`과 `fprintf`를 사용해 `time,voltage,current` 헤더와 20행의 시뮬레이션 데이터를 가진 CSV 파일을 생성하고, `textscan`으로 다시 읽어 전력(`voltage .* current`)의 최댓값을 계산하세요.
3. 1,000개의 `int16` 정수 배열을 바이너리 파일(`.bin`)로 저장하고, 파일 크기(바이트)를 확인한 뒤 다시 읽어 원본과 일치하는지 검증하세요.
4. 모델 하이퍼파라미터(학습률, 에포크 수, 은닉층 노드 벡터, 정규화 사용 여부)를 담은 구조체를 `jsonencode`로 `hyperparams.json`에 저장하고, `jsondecode`로 읽어 출력하세요.

---

[◀ 이전: 9장. 3D 플롯, 등고선과 애니메이션](ch09-3D플롯_등고선과애니메이션.md) | [📖 목차](00-목차.md) | [다음: 11장. 수치해석: 다항식, 보간과 근 찾기 ▶](ch11-수치해석_다항식_보간과근찾기.md)
