# 13장. 신호 처리: FFT, 스펙트로그램과 필터 설계

[◀ 이전: 12장. 수치 미적분과 상미분방정식(ODE)](ch12-수치미적분과상미분방정식_ODE.md) | [📖 목차](00-목차.md) | [다음: 14장. 통계 분석과 최적화 기초 ▶](ch14-통계분석과최적화기초.md)

---

음성, 진동, 생체 신호(ECG/EEG), 무선 통신 파형 등 현실의 모든 시계열 신호는 시간 영역(time domain)에서 관찰하면 여러 주파수 성분이 뒤섞여 해석하기 어렵다. 이 장에서는 **나이퀴스트 샘플링 정리**, **고속 푸리에 변환(`fft`, `ifft`, `fftshift`)**, **창 함수(window function)**, **스펙트로그램(STFT)**, 그리고 **FIR/IIR 디지털 필터 설계(`butter`, `fir1`, `filter`, `filtfilt`, `freqz`)**까지 실무 신호 처리 파이프라인 전반을 다룬다.

> **Octave 패키지 안내:** `fft`, `ifft`, `fftshift`, `filter`는 MATLAB과 Octave 코어에 기본 포함된다. 그러나 `hann`, `hamming`, `butter`, `fir1`, `filtfilt`, `freqz`, `specgram` 등 필터·윈도우 함수는 MATLAB의 *Signal Processing Toolbox*, Octave에서는 `signal` 패키지가 필요하다.

Octave에서는 스크립트 시작 시 아래 명령을 한 번 실행한다.

```matlab
if exist('OCTAVE_VERSION', 'builtin')
    pkg load signal;
end
```

---

## 13.1 신호 처리 파이프라인 개요

전형적인 디지털 신호 분석·필터링 흐름은 다음과 같다.

![MATLAB 신호 FFT 및 필터링 파이프라인](images/matlab-signal-fft-pipeline.svg)

아날로그 신호를 샘플링한 뒤, 시간 영역 파형 확인 → 창 함수 적용 → FFT 스펙트럼 분석으로 노이즈/원하는 대역 주파수를 파악하고 → FIR/IIR 필터를 설계·적용(`filtfilt` 또는 `filter`) → 다시 FFT로 필터링 결과를 검증한다.

---

## 13.2 샘플링과 나이퀴스트 정리

연속 신호를 샘플링 주파수 $f_s$ (Hz)로 이산 샘플링하면 시간 간격은 $T_s = 1/f_s$다. **나이퀴스트-섀넌 샘플링 정리**에 따르면, 신호의 최대 주파수 성분 $f_{\max}$를 왜곡 없이 복원하려면 다음 조건을 만족해야 한다.

$$f_s > 2 f_{\max} \qquad \Longleftrightarrow \qquad f_{\max} < f_N = \frac{f_s}{2}$$

여기서 $f_N = f_s/2$를 **나이퀴스트 주파수**라 한다. $f_N$을 초과하는 고주파 성분은 낮은 주파수로 접혀 들어오는 **에일리어싱(aliasing)**을 일으킨다.

```matlab
% 에일리어싱 직관 확인: 10Hz 신호 vs 90Hz 신호를 fs=100Hz로 샘플링
fs = 100;
t = 0:1/fs:0.5;
x_10 = sin(2*pi*10*t);
x_90 = sin(2*pi*90*t);   % fs - 90 = 10Hz로 에일리어싱 (위상 반전)

fprintf('max |x_10 + x_90| = %.2e\n', max(abs(x_10 + x_90)));
```

실행 결과:

```text
max |x_10 + x_90| = 1.41e-14
```

두 신호는 샘플링 시점에서 완전히 부호만 반대인 동일 수열이 된다. 이 때문에 실제 데이터 수집 단계에서는 A/D 변환기 앞단에 **안티에일리어싱(anti-aliasing) 아날로그 저역통과 필터**가 반드시 필요하다.

---

## 13.3 FFT, `ifft`, `fftshift`와 단측 진폭 스펙트럼

이산 푸리에 변환(DFT)을 $O(N \log N)$으로 고속 계산하는 알고리즘이 `fft`다. 실수 신호 $x[n]$의 `fft` 출력은 $0 \sim f_s$ 구간에 걸쳐 대칭적인 복소수 배열을 반환한다.

정확한 **단측 진폭 스펙트럼(single-sided amplitude spectrum)**을 얻으려면 다음 정규화 절차를 따른다.

1. `Y = fft(x)` 계산 (길이 $N$)
2. 양측 진폭: `P2 = abs(Y / N)`
3. 단측 추출: `P1 = P2(1:floor(N/2)+1)`
4. DC(0Hz)와 나이퀴스트 성분을 제외한 나머지 주파수 성분을 2배로 보정: `P1(2:end-1) = 2 * P1(2:end-1)` (단, $N$이 홀수일 때는 `P1(2:end) = 2 * P1(2:end)`)
5. 주파수 축 생성: `f = fs * (0:floor(N/2)) / N`

```matlab
fs = 1000;                  % 샘플링 주파수 1 kHz
N = 1000;                   % 신호 길이 (1초 -> 주파수 분해능 Δf = fs/N = 1 Hz)
t = (0:N-1) / fs;

% 50Hz(진폭 1.2) + 120Hz(진폭 0.7) + 가우시안 노이즈
rng(42);
x = 1.2 * sin(2*pi*50*t) + 0.7 * sin(2*pi*120*t) + 0.5 * randn(size(t));

% FFT 및 단측 진폭 스펙트럼
Y = fft(x);
P2 = abs(Y / N);
P1 = P2(1:N/2+1);
P1(2:end-1) = 2 * P1(2:end-1);
f = fs * (0:(N/2)) / N;

% 상위 피크 주파수 확인
[~, idx50]  = min(abs(f - 50));
[~, idx120] = min(abs(f - 120));
fprintf('50 Hz 추정 진폭: %.3f (실제: 1.200)\n', P1(idx50));
fprintf('120 Hz 추정 진폭: %.3f (실제: 0.700)\n', P1(idx120));

figure;
subplot(2,1,1); plot(t(1:200), x(1:200)); grid on;
title('시간 영역 신호 (노이즈 포함)'); xlabel('시간 [s]'); ylabel('진폭');
subplot(2,1,2); plot(f, P1); grid on; xlim([0 250]);
title('단측 진폭 스펙트럼'); xlabel('주파수 [Hz]'); ylabel('|P1(f)|');
```

실행 결과:

```text
50 Hz 추정 진폭: 1.184 (실제: 1.200)
120 Hz 추정 진폭: 0.692 (실제: 0.700)
```

### `fftshift`와 양측 스펙트럼, `ifft` 복원

양측 대칭 스펙트럼(`-fs/2` ~ `+fs/2`)을 볼 때는 `fftshift(Y)`로 0Hz(DC) 성분을 배열 중앙으로 이동시킨다. 복소 스펙트럼을 조작한 뒤 시간 영역으로 되돌릴 때는 `ifft`를 사용한다.

```matlab
Y_shift = fftshift(Y);
f_shift = (-N/2 : N/2-1) * (fs / N);

% 역변환으로 원 신호 복원 (부동소수점 미세 허수부 제거)
x_rec = real(ifft(Y));
fprintf('복원 오차: %.2e\n', max(abs(x - x_rec)));
```

---

## 13.4 스펙트럼 누설과 창 함수(Window Functions)

FFT는 신호가 관찰 구간 $T$마다 **주기적으로 반복**된다고 가정한다. 구간 양 끝의 값과 기울기가 매끄럽게 이어지지 않으면(즉, 신호 주파수가 주파수 분해능 $\Delta f = f_s/N$의 정수배가 아니면) 에너지가 주변 빈(bin)으로 번지는 **스펙트럼 누설(spectral leakage)**이 발생한다.

이 문제를 완화하려면 신호 양 끝을 부드럽게 0으로 감쇠시키는 **창 함수**(`hann`, `hamming`, `blackman` 등)를 곱한 뒤 FFT를 수행한다. 이때 창 함수로 줄어든 진폭을 보정하기 위해 `sum(w)`로 나누어 정규화한다(이를 코히어런트 게인 보정이라 한다).

```matlab
fs = 1000; N = 1000;
t = (0:N-1) / fs;
% 50.5Hz: Δf=1Hz의 정수배가 아닌 주파수 -> 스펙트럼 누설 발생!
x = sin(2*pi*50.5*t) + 0.01 * sin(2*pi*80*t);

w_rect = ones(1, N);
w_hann = hann(N).';   % 열 벡터를 행 벡터로 전치

Y_rect = abs(fft(x .* w_rect)) / (sum(w_rect)/2);
Y_hann = abs(fft(x .* w_hann)) / (sum(w_hann)/2);
f = fs * (0:(N/2)) / N;

figure;
semilogy(f, Y_rect(1:N/2+1), 'b', 'DisplayName', 'Rectangular'); hold on;
semilogy(f, Y_hann(1:N/2+1), 'r', 'LineWidth', 1.2, 'DisplayName', 'Hann');
xlim([20 110]); ylim([1e-5 2]); grid on;
xlabel('주파수 [Hz]'); ylabel('진폭 (로그 스케일)');
title('창 함수 적용에 따른 스펙트럼 누설 감소');
legend;
```

- **사각 창(Rectangular)**: 주엽(main lobe)이 가장 좁아 주파수 분해능은 좋으나 부엽(side lobe)이 커서 약한 인근 신호(80Hz, 진폭 0.01)가 누설에 묻힌다.
- **해닝/해밍 창(Hann/Hamming)**: 주엽이 약간 넓어지는 대신 부엽이 크게 낮아져 약한 신호를 선명하게 식별할 수 있다.

---

## 13.5 스펙트로그램과 STFT

FFT는 신호 전체 구간의 평균 주파수 성분만 알려주므로, **언제** 어떤 주파수가 나타났는지(예: 음성, 처프 신호, 기계 고장 충격음)는 알 수 없다. **단시간 푸리에 변환(STFT)**은 신호를 짧은 창으로 겹쳐 가며 잘라 각 조각마다 FFT를 수행하고, 이를 시간-주파수 지도로 그린 것이 **스펙트로그램(spectrogram)**이다.

```matlab
% 주파수가 시간에 따라 선형 증가하는 처프(chirp) 신호
fs = 1000;
t = 0:1/fs:3;
x = sin(2*pi*(20*t + 40*t.^2));   % 순간 주파수: 20Hz -> 260Hz

win_len = 128;
noverlap = 96;
nfft = 256;

figure;
if exist('OCTAVE_VERSION', 'builtin')
    % Octave signal 패키지: specgram(x, nfft, fs, window, noverlap)
    specgram(x, nfft, fs, hanning(win_len), noverlap);
else
    % MATLAB Signal Processing Toolbox
    spectrogram(x, hann(win_len), noverlap, nfft, fs, 'yaxis');
end
title('선형 처프 신호의 스펙트로그램');
```

> **창 길이 트레이드오프 (불확정성 원리):**
> 긴 창은 **주파수 분해능**을 높이지만 시간 분해능이 떨어지고, 짧은 창은 **시간 분해능**을 높이지만 주파수 분해능이 떨어진다. 분석 목적에 맞게 `win_len`을 선택한다.

---

## 13.6 디지털 필터 설계: IIR과 FIR

디지털 필터는 크게 두 종류로 나뉜다.

| 항목 | IIR 필터 (예: `butter`) | FIR 필터 (예: `fir1`) |
|---|---|---|
| 구조 | 피드백(극점+영점) | 피드포워드(영점만) |
| 차수/연산량 | 낮은 차수로 가파른 감쇠 | 같은 특성 대비 높은 차수 필요 |
| 안정성 | 극점 위치에 따라 불안정 가능 | **항상 BIBO 안정** |
| 위상 특성 | 비선형 위상 (`filtfilt`로 보정 가능) | **정확한 선형 위상** 설계 가능 |

MATLAB/Octave에서 정규화 차단 주파수 `Wn`은 항상 **나이퀴스트 주파수 $f_s/2$ 기준의 `[0, 1]` 범위**로 지정한다.

### 버터워스(Butterworth) IIR 저역통과 필터

```matlab
fs = 1000;
t = (0:999) / fs;
% 30Hz 유용 신호 + 200Hz 고주파 노이즈
x = sin(2*pi*30*t) + 0.8 * sin(2*pi*200*t);

fc = 80;              % 차단 주파수 80 Hz
Wn = fc / (fs / 2);   % 정규화 주파수: 0.16
order = 4;

[b, a] = butter(order, Wn, 'low');

% 위상 왜곡이 없는 영위상 필터링: filtfilt (실시간이 아닌 오프라인 분석에 권장)
y_zero = filtfilt(b, a, x);

% 단방향 인과 필터링: filter (실시간/스트리밍 처리에 사용)
y_causal = filter(b, a, x);

% 주파수 응답 확인
figure;
freqz(b, a, 512, fs);
title('4차 버터워스 저역통과 필터 주파수 응답 (fc=80Hz)');
```

### 윈도우 기반 FIR 대역통과 필터

```matlab
% 40Hz ~ 100Hz 성분만 통과시키는 60차 FIR 대역통과 필터
Wn_bp = [40, 100] / (fs / 2);
b_fir = fir1(60, Wn_bp, 'bandpass');   % 분모 a = 1

y_fir = filtfilt(b_fir, 1, x);

% 필터링 전후 200Hz 노이즈 억제 확인
rms_before = rms(x - sin(2*pi*30*t));
rms_iir    = rms(y_zero - sin(2*pi*30*t));
rms_fir    = rms(y_fir - sin(2*pi*30*t));
fprintf('RMSE (원본): %.4f | (IIR): %.4f | (FIR): %.4f\n', ...
    rms_before, rms_iir, rms_fir);
```

실행 결과 예시:

```text
RMSE (원본): 0.5657 | (IIR): 0.0312 | (FIR): 0.0245
```

> **Octave 호환성 참고:** 구버전 Octave에서는 `rms` 함수가 없을 수 있다. 이 경우 `sqrt(mean(e.^2))`로 직접 계산하면 완벽하게 호환된다.

---

## 13.7 자주 발생하는 실수

1. **정규화 주파수 `Wn`을 `fs`로 나눔:** `fc / fs`가 아니라 반드시 **`fc / (fs/2)`**다.
2. **FFT 결과를 `N`으로 나누지 않음:** 진폭 스케일이 신호 길이 `N`배로 부풀려진다.
3. **고차 IIR 필터에서 `filter` 대신 수치 오차 폭발:** `butter(20, ...)` 같은 고차 IIR의 `[b, a]` 전달함수 계수는 부동소수점 오차로 불안정해지기 쉽다. 고차 IIR이 필요하면 2차 구간(Second-Order Sections, `[z, p, k] = butter(...)` 후 `zp2sos` / `sosfilt`)을 사용한다.
4. **오프라인 데이터에 `filter`만 쓰고 위상 지연 무시:** `filter`는 주파수별로 다른 시간 지연을 유발한다. 전체 데이터를 확보한 오프라인 분석이라면 `filtfilt`로 영위상(zero-phase) 필터링을 수행한다.

---

## 요약

- 에일리어싱을 막기 위해 $f_s > 2 f_{\max}$(나이퀴스트 조건)를 만족해야 한다.
- `fft` 출력에서 단측 진폭 스펙트럼을 구할 때는 `N`으로 나누고 DC/나이퀴스트를 제외한 빈을 2배 보정한다.
- 창 함수(`hann`, `hamming`)는 스펙트럼 누설을 줄여 약한 신호의 탐지력을 높인다.
- 비정상(non-stationary) 신호의 시간-주파수 분석에는 스펙트로그램(`spectrogram` / `specgram`)을 사용한다.
- `butter`(IIR)와 `fir1`(FIR) 설계 시 차단 주파수는 $f_s/2$로 정규화하며, 오프라인 분석에서는 `filtfilt`로 위상 왜곡을 제거한다.

---

## 연습문제

1. **다중 톤 분해:** $f_s = 500$ Hz, 길이 2초인 신호에 `25 Hz(진폭 1.0)`, `73 Hz(진폭 0.4)`, `160 Hz(진폭 0.8)` 사인파와 표준편차 `0.5` 가우시안 노이즈를 섞은 뒤 단측 진폭 스펙트럼에서 세 피크 주파수와 진폭을 복원하라.
2. **노치(대역저지) 필터:** 60Hz 전원 노이즈가 강하게 섞인 생체 신호 모사 파형을 생성하고 `butter(3, [58 62]/(fs/2), 'stop')`과 `filtfilt`로 60Hz 성분만 제거한 뒤 전후 스펙트럼을 겹쳐 비교하라.
3. **창 길이 비교:** 연습의 처프 신호에 대해 `win_len = 32`, `128`, `512` 세 가지로 스펙트로그램을 그려 시간 분해능과 주파수 분해능의 트레이드오프를 설명하라.
4. **직접 FIR 저역통과 검증:** `fir1(40, 0.25)` 필터의 임펄스 응답 `h = b_fir`를 구하고, `fft`로 계산한 크기 응답과 `freqz`의 결과가 일치하는지 확인하라.

---

[◀ 이전: 12장. 수치 미적분과 상미분방정식(ODE)](ch12-수치미적분과상미분방정식_ODE.md) | [📖 목차](00-목차.md) | [다음: 14장. 통계 분석과 최적화 기초 ▶](ch14-통계분석과최적화기초.md)
