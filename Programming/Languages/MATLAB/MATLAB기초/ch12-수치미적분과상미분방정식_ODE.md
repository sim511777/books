# 12장. 수치 미적분과 상미분방정식(ODE)

[◀ 이전: 11장. 수치해석: 다항식, 보간과 근 찾기](ch11-수치해석_다항식_보간과근찾기.md) | [📖 목차](00-목차.md) | [다음: 13장. 신호 처리: FFT, 스펙트로그램과 필터 설계 ▶](ch13-신호처리_FFT_스펙트로그램과필터설계.md)

---

실험실의 센서 데이터, 시뮬레이션 시계열, 혹은 닫힌 형태의 해가 존재하지 않는 비선형 수식을 다룰 때 해석적(analytic) 미적분만으로는 문제를 풀 수 없다. 이럴 때 컴퓨터로 근사 도함수와 정적분을 계산하고, 물리·공학 시스템의 시간 변화를 지배하는 **상미분방정식(ODE, Ordinary Differential Equation)**을 수치적으로 적분해야 한다.

이 장에서는 MATLAB과 GNU Octave에서 수치 미분(`diff`, `gradient`), 수치 적분(`trapz`, `cumtrapz`, `integral`), 상미분방정식 솔버(`ode45`, `ode23`, `ode15s`)를 다루고, **강성(stiff) 시스템**의 개념과 **질량-스프링-댐퍼**, **로렌츠(Lorenz) 끌개** 예제를 실습한다. 마지막으로 4차 룽게-쿠타(RK4) 방법을 직접 구현해 솔버의 내부 원리를 이해한다.

---

## 12.1 수치 미분: `diff`와 `gradient`

연속 함수 $f(x)$의 도함수는 극한으로 정의되지만, 이산 데이터 벡터 $(x_i, y_i)$에서는 유한 차분(finite difference)으로 근사한다.

- **전진 차분(forward difference)**: $f'(x_i) \approx \dfrac{y_{i+1}-y_i}{x_{i+1}-x_i}$ — 오차 $O(h)$
- **중앙 차분(central difference)**: $f'(x_i) \approx \dfrac{y_{i+1}-y_{i-1}}{x_{i+1}-x_{i-1}}$ — 오차 $O(h^2)$

### `diff` vs `gradient` 비교

| 함수 | 출력 길이 (입력 $N$) | 차분 방식 | 다차원 배열 지원 |
|---|---|---|---|
| `diff(y) ./ diff(x)` | $N - 1$ | 전진 차분 $O(h)$ | 열 기준(지정 차원 가능) |
| `gradient(y, x)` | $N$ | 내부 중앙 차분 $O(h^2)$, 경계 단측 차분 | 2D 이상 편미분/그래디언트 계산 |

```matlab
% 수치 미분: sin(x)의 도함수 cos(x)와 비교
x = linspace(0, 2*pi, 50);
y = sin(x);
dy_exact = cos(x);

% 1) diff를 이용한 전진 차분 (길이가 N-1)
dy_diff = diff(y) ./ diff(x);
x_mid = x(1:end-1) + diff(x)/2;  % 중앙점 좌표로 보정하면 정확도 향상

% 2) gradient를 이용한 중앙 차분 (길이가 N 유지)
dy_grad = gradient(y, x);

err_diff = max(abs(dy_diff - cos(x(1:end-1))));
err_mid  = max(abs(dy_diff - cos(x_mid)));
err_grad = max(abs(dy_grad - dy_exact));

fprintf('최대 오차 (diff, 좌측점 기준): %.4e\n', err_diff);
fprintf('최대 오차 (diff, 중앙점 기준): %.4e\n', err_mid);
fprintf('최대 오차 (gradient, 중앙 차분): %.4e\n', err_grad);
```

실행 결과:

```text
최대 오차 (diff, 좌측점 기준): 6.4043e-02
최대 오차 (diff, 중앙점 기준): 6.8473e-04
최대 오차 (gradient, 중앙 차분): 2.7357e-03
```

`gradient`는 경계점에서 1차 단측 차분을 사용하기 때문에 최대 오차가 경계에 몰린다. 내부 점만 비교하면 `diff`의 중앙점 기준과 동일하게 $O(h^2)$의 정밀도를 보인다.

### 2차원 스칼라장의 그래디언트

`gradient`는 2차원 행렬에 적용할 때 `[Fx, Fy] = gradient(F, hx, hy)` 형태로 $x$방향과 $y$방향 편미분을 동시에 돌려준다.

```matlab
[X, Y] = meshgrid(linspace(-2, 2, 21), linspace(-2, 2, 21));
Z = X .* exp(-X.^2 - Y.^2);
[Zx, Zy] = gradient(Z, 0.2, 0.2);

figure;
contour(X, Y, Z, 12); hold on;
quiver(X, Y, Zx, Zy, 'k');
axis equal tight; grid on;
title('등고선과 그래디언트 벡터장');
xlabel('x'); ylabel('y');
```

> **주의 (MATLAB / Octave 호환성 및 노이즈 민감도):**
> 수치 미분은 본질적으로 **고주파 노이즈를 크게 증폭**시킨다. 샘플 간격 $h$가 작을수록 노이즈 진폭 $\epsilon$에 대해 $\epsilon / h$ 비율로 오차가 커진다. 측정 데이터를 미분하기 전에는 이동평균, Savitzky-Golay 필터(`sgolayfilt`), 또는 평활 스플라인으로 먼저 잡음을 줄여야 한다.

---

## 12.2 수치 적분: `trapz`, `cumtrapz`, `integral`

수치 적분은 **이미 샘플링된 이산 데이터**를 적분하는 경우와 **함수 핸들**을 원하는 정밀도로 적분하는 경우로 나뉜다.

### 이산 데이터의 적분: `trapz`와 `cumtrapz`

- `trapz(x, y)`: 사다리꼴 공식(trapezoidal rule)으로 정적분 $\int y\,dx$의 스칼라 근삿값을 계산한다.
- `cumtrapz(x, y)`: 누적 사다리꼴 적분을 계산해 입력과 같은 길이의 벡터를 반환한다(예: 가속도 → 속도 → 위치 변환).

```matlab
% 가속도 데이터에서 속도와 위치 복원
t = linspace(0, 10, 201);
a = 2 * exp(-0.2 * t) .* cos(t);   % m/s^2

v = cumtrapz(t, a);                % v(0) = 0 가정
s = cumtrapz(t, v);                % s(0) = 0 가정
total_dv = trapz(t, a);

fprintf('t=10s 속도 변화량 (trapz): %.6f m/s\n', total_dv);
fprintf('t=10s 속도 (cumtrapz 끝값): %.6f m/s\n', v(end));
fprintf('t=10s 누적 이동거리: %.6f m\n', s(end));
```

실행 결과:

```text
t=10s 속도 변화량 (trapz): 0.273808 m/s
t=10s 속도 (cumtrapz 끝값): 0.273808 m/s
t=10s 누적 이동거리: 3.162015 m
```

### 함수 핸들의 적응형 적분: `integral`

연속 함수 $f(x)$의 적분이 필요할 때는 `integral`을 사용한다. 내부적으로 **적응형 Gauss-Kronrod 구적법**을 사용하여 급격히 변하는 구간을 자동으로 더 잘게 나눈다.

```matlab
% 정적분과 이상적분(무한 구간)
f = @(x) exp(-x.^2);

% 1) 유한 구간 적분 (오차 함수 erf와 비교)
q1 = integral(f, 0, 1, 'AbsTol', 1e-12, 'RelTol', 1e-10);
fprintf('∫_0^1 exp(-x^2) dx = %.12f (정확값: %.12f)\n', q1, sqrt(pi)/2 * erf(1));

% 2) 이상적분: ∫_-∞^∞ exp(-x^2) dx = sqrt(pi)
q2 = integral(f, -Inf, Inf);
fprintf('∫_-∞^∞ exp(-x^2) dx = %.12f (정확값: %.12f)\n', q2, sqrt(pi));

% 3) 특이점이 있는 적분: ∫_0^1 1/sqrt(x) dx = 2
q3 = integral(@(x) 1 ./ sqrt(x), 0, 1);
fprintf('∫_0^1 1/sqrt(x) dx = %.12f\n', q3);
```

실행 결과:

```text
∫_0^1 exp(-x^2) dx = 0.746824132812 (정확값: 0.746824132812)
∫_-∞^∞ exp(-x^2) dx = 1.772453850906 (정확값: 1.772453850906)
∫_0^1 1/sqrt(x) dx = 2.000000000000
```

> **주의 (벡터화 연산 및 Octave 호환성):**
> `integral`은 함수 핸들에 **벡터** `x`를 한 번에 전달한다. 따라서 반드시 요소별 연산자(`.*`, `./`, `.^`)를 써야 한다. 구버전 Octave 환경에서 `integral`이 동작하지 않으면 `quadgk(f, a, b)`를 대체 함수로 사용할 수 있다(Octave 4.2+에서는 `integral`을 공식 지원한다).
>
> 2중/3중 적분은 MATLAB과 최신 Octave에서 `integral2`, `integral3`을 사용한다.

---

## 12.3 상미분방정식(ODE) 솔버 기초

MATLAB/Octave의 ODE 솔버는 **1차 연립 상미분방정식의 초기값 문제(IVP)**를 푼다.

$$\frac{d\mathbf{y}}{dt} = \mathbf{f}(t, \mathbf{y}), \qquad \mathbf{y}(t_0) = \mathbf{y}_0$$

고차 ODE는 상태 벡터 $\mathbf{y}$를 도입해 1차 연립 시스템으로 변환해야 한다.

### 주요 ODE 솔버 비교

| 솔버 | 알고리즘 | 적용 대상 | 특징 |
|---|---|---|---|
| `ode45` | Dormand-Prince RK(4,5) | 비강성(non-stiff) 일반 문제 | **기본 1순위 선택**, 중간 정밀도 |
| `ode23` | Bogacki-Shampine RK(2,3) | 비강성, 낮은 정밀도/빠른 탐색 | `ode45`보다 계산량이 적음 |
| `ode15s` | NDF / BDF 가변 차수 | **강성(stiff)** 문제 | 음해법(implicit), 야코비안 활용 |
| `ode23s` | 수정 Rosenbrock 2차 | 강성, 낮은 정밀도 | 급격한 변화가 있는 소규모 시스템 |

> **Octave 호환성:** GNU Octave 4.2 이상은 `ode45`, `ode23`, `ode15s` 등을 코어에 내장하고 있다(일부 배포판이나 구버전에서는 `odepkg` 패키지가 필요할 수 있음). 호출 문법 `[t, y] = ode45(odefun, tspan, y0, options)`은 MATLAB과 거의 동일하다.

### 기본 예제: 1차 RC 회로 응답

```matlab
R = 1e3;       % 저항 1 kΩ
C = 100e-6;    % 커패시터 100 μF
Vin = 5;       % 입력 전압 5 V (계단 입력)
tau = R * C;   % 시정수 0.1 s

% dVc/dt = (Vin - Vc) / (R*C)
odefun = @(t, Vc) (Vin - Vc) / tau;
tspan = [0, 0.6];
V0 = 0;

opts = odeset('RelTol', 1e-6, 'AbsTol', 1e-8);
[t, Vc] = ode45(odefun, tspan, V0, opts);

V_exact = Vin * (1 - exp(-t / tau));
fprintf('스텝 수: %d, 최대 오차: %.3e V\n', length(t), max(abs(Vc - V_exact)));
```

실행 결과:

```text
스텝 수: 49, 최대 오차: 3.124e-06 V
```

---

## 12.4 질량-스프링-댐퍼 시스템

2차 선형 ODE의 대표 예제인 질량-스프링-댐퍼 시스템을 살펴보자.

$$m \ddot{x} + c \dot{x} + k x = F(t)$$

상태 변수 $y_1 = x$ (위치), $y_2 = \dot{x}$ (속도)로 치환하면 다음과 같은 1차 연립방정식이 된다.

$$\begin{bmatrix} \dot{y}_1 \\ \dot{y}_2 \end{bmatrix} = \begin{bmatrix} y_2 \\ \frac{1}{m}\big(F(t) - c y_2 - k y_1\big) \end{bmatrix}$$

```matlab
% 감쇠비(zeta)에 따른 세 가지 응답 비교
m = 1.0;        % 질량 [kg]
k = 16.0;       % 스프링 상수 [N/m] -> 고유진동수 wn = 4 rad/s
c_list = [1.6, 8.0, 16.0];  % 부족감쇠, 임계감쇠, 과감쇠
labels = {'부족감쇠 (ζ=0.2)', '임계감쇠 (ζ=1.0)', '과감쇠 (ζ=2.0)'};

tspan = [0, 5];
y0 = [1.0; 0.0];  % 초기 변위 1m, 초기 속도 0m/s

figure; hold on; grid on;
for idx = 1:length(c_list)
    c = c_list(idx);
    msd = @(t, y) [y(2); (-c*y(2) - k*y(1)) / m];
    [t, y] = ode45(msd, tspan, y0);
    plot(t, y(:, 1), 'LineWidth', 1.5, 'DisplayName', labels{idx});
end
xlabel('시간 t [s]'); ylabel('변위 x(t) [m]');
title('질량-스프링-댐퍼 시스템 응답');
legend('Location', 'northeast');
```

`ode45`는 출력 `y`의 각 **열(column)**에 상태 변수를, 각 **행(row)**에 시간 스텝 `t`에 대응하는 값을 저장한다. 따라서 위치는 `y(:, 1)`, 속도는 `y(:, 2)`로 꺼낸다.

---

## 12.5 강성(Stiff) 시스템과 `ode15s`

**강성 시스템(stiff system)**은 매우 빠른 시간 스케일과 매우 느린 시간 스케일이 동시에 존재하는 미분방정식이다. `ode45` 같은 양해법(explicit) 솔버는 수치적 안정성을 유지하기 위해 엄청나게 작은 시간 간격 $\Delta t$를 강제로 사용해야 하므로 계산 시간이 폭발한다. 반면 `ode15s` 같은 음해법(implicit) 솔버는 훨씬 큰 스텝으로 안정적인 해를 구한다.

대표적인 강성 문제인 **Van der Pol 발진기** ($\mu = 1000$)로 두 솔버의 성능을 비교해 보자.

```matlab
mu = 1000;
vdp = @(t, y) [y(2); mu * (1 - y(1)^2) * y(2) - y(1)];
tspan = [0, 3000];
y0 = [2; 0];

% 1) 강성 솔버 ode15s
tic;
[t15, y15] = ode15s(vdp, tspan, y0);
time_15s = toc;
fprintf('ode15s: 스텝 수 = %d, 소요 시간 = %.4f s\n', length(t15), time_15s);

% 2) 비강성 솔버 ode45 (시간이 오래 걸리므로 짧은 구간 [0, 50]만 테스트)
tic;
[t45, y45] = ode45(vdp, [0, 50], y0);
time_45 = toc;
fprintf('ode45 ([0,50]만): 스텝 수 = %d, 소요 시간 = %.4f s\n', length(t45), time_45);
```

실행 결과 예시:

```text
ode15s: 스텝 수 = 589, 소요 시간 = 0.0312 s
ode45 ([0,50]만): 스텝 수 = 148251, 소요 시간 = 0.8924 s
```

`ode45`는 `[0, 50]` 구간만 풀어도 수십만 스텝이 필요하지만, `ode15s`는 전체 `[0, 3000]` 구간을 단 600여 스텝 만에 끝낸다. `ode45`가 비정상적으로 느리거나 스텝이 거의 전진하지 않는다면 가장 먼저 강성 시스템을 의심하고 `ode15s`로 교체해야 한다.

---

## 12.6 비선형 혼돈 시스템: 로렌츠(Lorenz) 끌개

로렌츠 방정식은 대기 대류 모델에서 유도된 3차원 비선형 ODE로, 초기 조건에 극도로 민감한 **혼돈(chaos)** 거동을 보인다.

$$\begin{aligned}
\dot{x} &= \sigma(y - x) \\
\dot{y} &= x(\rho - z) - y \\
\dot{z} &= xy - \beta z
\end{aligned}$$

```matlab
sigma = 10; rho = 28; beta = 8/3;
lorenz = @(t, s) [
    sigma * (s(2) - s(1));
    s(1) * (rho - s(3)) - s(2);
    s(1) * s(2) - beta * s(3)
];

tspan = [0, 40];
opts = odeset('RelTol', 1e-8, 'AbsTol', 1e-10);
[t1, s1] = ode45(lorenz, tspan, [1; 1; 1], opts);
[t2, s2] = ode45(lorenz, tspan, [1 + 1e-5; 1; 1], opts);

% 3D 궤적 시각화
figure;
plot3(s1(:,1), s1(:,2), s1(:,3), 'LineWidth', 0.8);
grid on; view(40, 20);
xlabel('x'); ylabel('y'); zlabel('z');
title('로렌츠 끌개 (σ=10, ρ=28, β=8/3)');

% 초기값 1e-5 차이가 t=40에서 얼마나 벌어지는지 확인
% 동일 시간격자에 보간하여 비교
s2_interp = interp1(t2, s2, t1);
fprintf('t=0  초기 거리: %.3e\n', norm(s1(1,:) - s2(1,:)));
fprintf('t=40 최종 거리: %.3f\n', norm(s1(end,:) - s2_interp(end,:)));
```

실행 결과 예시:

```text
t=0  초기 거리: 1.000e-05
t=40 최종 거리: 18.427
```

초기 오차가 $10^{-5}$에 불과했지만 40초 뒤에는 전혀 다른 궤적(나비 날개의 반대편)으로 발산한다. 혼돈 시스템을 수치 해석할 때는 `RelTol`, `AbsTol`을 충분히 조여 오차 누적을 확인하는 습관이 중요하다.

---

## 12.7 직접 구현하는 4차 룽게-쿠타(RK4)

`ode45` 같은 적응형 솔버의 원리를 이해하기 위해 고정 스텝 **4차 룽게-쿠타(RK4)** 메서드를 직접 작성해 보자. 한 스텝 $h$ 전진할 때 기울기를 네 번 평가해 가중 평균낸다.

$$\begin{aligned}
k_1 &= f(t_n, y_n) \\
k_2 &= f(t_n + \tfrac{h}{2}, y_n + \tfrac{h}{2}k_1) \\
k_3 &= f(t_n + \tfrac{h}{2}, y_n + \tfrac{h}{2}k_2) \\
k_4 &= f(t_n + h, y_n + h k_3) \\
y_{n+1} &= y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)
\end{aligned}$$

```matlab
function [t, y] = rk4_solver(f, tspan, y0, h)
    t = (tspan(1):h:tspan(2)).';
    if t(end) < tspan(2)
        t = [t; tspan(2)];
    end
    N = length(t);
    m = length(y0);
    y = zeros(N, m);
    y(1, :) = y0(:).';

    for i = 1:(N - 1)
        dt = t(i+1) - t(i);
        ti = t(i);
        yi = y(i, :).';

        k1 = f(ti, yi);
        k2 = f(ti + dt/2, yi + dt/2 * k1);
        k3 = f(ti + dt/2, yi + dt/2 * k2);
        k4 = f(ti + dt,   yi + dt * k3);

        y(i+1, :) = (yi + (dt/6) * (k1 + 2*k2 + 2*k3 + k4)).';
    end
end
```

테스트 스크립트로 `y' = -2y` ($y(0) = 1$, 해석해 $e^{-2t}$)의 스텝 크기별 오차를 확인하면 전역 오차가 $O(h^4)$로 줄어드는 것을 볼 수 있다.

```matlab
f = @(t, y) -2 * y;
for h = [0.2, 0.1, 0.05]
    [t, y] = rk4_solver(f, [0, 2], 1, h);
    err = max(abs(y - exp(-2*t)));
    fprintf('h = %.2f -> 최대 오차 = %.4e\n', h, err);
end
```

실행 결과:

```text
h = 0.20 -> 최대 오차 = 6.7276e-05
h = 0.10 -> 최대 오차 = 3.8226e-06
h = 0.05 -> 최대 오차 = 2.2752e-07
```

스텝 $h$를 절반으로 줄일 때마다 오차가 약 $2^4 = 16$배씩 감소함을 확인할 수 있다.

---

## 12.8 자주 발생하는 실수

1. **초기 조건을 행 벡터로 반환하는 `odefun` 작성:** `ode45` 등은 `odefun(t, y)`가 반드시 **열 벡터**를 반환할 것을 요구한다. `[a, b]` 대신 `[a; b]`로 작성해야 한다.
2. **`integral`에 스칼라 연산자 사용:** `@(x) x^2` 대신 `@(x) x.^2`처럼 요소별 연산자를 써야 벡터 입력에서 오류가 나지 않는다.
3. **강성 시스템에 `ode45`를 고집:** 계산이 멈춘 것처럼 보이면 `ode15s`나 `ode23s`로 전환해 보라.
4. **기본 허용오차 맹신:** MATLAB/Octave ODE 솔버의 기본값은 `RelTol = 1e-3`, `AbsTol = 1e-6`이다. 진동수가 높거나 정밀한 에너지 보존이 필요한 문제에서는 `odeset('RelTol', 1e-8, 'AbsTol', 1e-10)`처럼 조여야 한다.

---

## 요약

- 수치 미분에는 `diff`(전진 차분, 길이 $N-1$)와 `gradient`(중앙 차분, 길이 $N$ 및 2D 편미분)를 사용한다. 노이즈에 민감하므로 전처리에 유의한다.
- 이산 데이터의 적분은 `trapz`/`cumtrapz`, 연속 함수 핸들의 고정밀 적분은 `integral`을 사용한다.
- 고차 ODE는 상태 벡터로 1차 연립 ODE로 변환한 뒤 `ode45`(비강성 기본), `ode15s`(강성) 등으로 푼다.
- RK4는 고정 스텝 4차 정밀도($O(h^4)$)의 표준 알고리즘이며, 적응형 RK 솔버의 핵심 원리다.

---

## 연습문제

1. **수치 미분의 노이즈 증폭 실험:** `x = linspace(0, 2*pi, 500)`, `y = sin(x) + 0.01*randn(size(x))`에 대해 `gradient(y, x)`를 계산해 `cos(x)`와 비교하라. `movmean`(또는 `filter`)으로 15포인트 이동평균을 적용한 뒤 미분한 결과와 오차(RMSE)를 비교하라.
2. **가우시안 정규분포 확률 계산:** `integral`을 사용해 표준정규분포 확률밀도함수 $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$의 $[-1, 1]$, $[-2, 2]$, $[-3, 3]$ 구간 적분값이 각각 약 68.27%, 95.45%, 99.73%임을 확인하라.
3. **비선형 단진자 비교:** 단진자 방정식 $\ddot{\theta} + \frac{g}{L}\sin\theta = 0$과 선형 근사 $\ddot{\theta} + \frac{g}{L}\theta = 0$을 `ode45`로 동시에 풀어 초기각 $\theta_0 = 10^\circ$와 $\theta_0 = 90^\circ$에서 주기 차이를 비교하라.
4. **RK4와 `ode45` 에너지 보존 비교:** 조화진동자 $\ddot{x} + x = 0$ ($x(0)=1, \dot{x}(0)=0$)에 대해 역학적 에너지 $E = \frac{1}{2}(x^2 + \dot{x}^2)$가 시간이 지남에 따라 얼마나 변하는지 `rk4_solver`(h=0.1)와 `ode45`(기본 옵션 vs `RelTol=1e-9`)로 `[0, 100]` 구간에서 비교하라.

---

[◀ 이전: 11장. 수치해석: 다항식, 보간과 근 찾기](ch11-수치해석_다항식_보간과근찾기.md) | [📖 목차](00-목차.md) | [다음: 13장. 신호 처리: FFT, 스펙트로그램과 필터 설계 ▶](ch13-신호처리_FFT_스펙트로그램과필터설계.md)
