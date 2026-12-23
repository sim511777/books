# 7장. 좌표계, GLM 행렬과 3D 카메라

📖 [◀ 이전: 6장. 텍스처, Mipmap과 샘플러](ch06-텍스처Mipmap과샘플러.md) | [목차](00-목차.md) | [다음: 8장. UBO(Uniform Buffer Object)와 SSBO ▶](ch08-UBO와SSBO.md)

---

지금까지 우리가 그린 도형은 모두 클립 공간(`-1.0 ~ +1.0`)에 납작하게 붙어 있는 2D 사각형이었습니다. 이제 본격적인 **3D 공간**으로 들어갈 차례입니다.

3D 장면을 화면에 투영하려면 정점의 로컬 좌표를 월드, 카메라(뷰), 클립 공간을 거쳐 최종 스크린 픽셀 좌표로 변환하는 **MVP(Model-View-Projection) 행렬 파이프라인**이 필요합니다. 또한 앞쪽 물체가 뒤쪽 물체를 자연스럽게 가리도록 **깊이 버퍼(Z-Buffer)**를 켜고, 사용자가 마우스와 키보드로 공간을 탐험할 수 있는 **3D 카메라**를 구현해야 합니다. 이 장에서는 **GLM(OpenGL Mathematics)**을 기반으로 좌표계 변환의 원리와 **FPS 오일러 카메라 / 오빗(Orbit) 카메라**를 모두 직접 구현합니다.

---

## 7.1 3D 좌표계 변환 파이프라인

정점 하나가 화면의 픽셀이 되기까지 거치는 좌표 공간은 다섯 단계입니다.

```text
[로컬 공간]  --Model-->  [월드 공간]  --View-->  [뷰(카메라) 공간]
                                                        |
                                                   Projection
                                                        v
[스크린 공간] <--Viewport-- [NDC] <--원근 나눗셈(w)-- [클립 공간]
```

| 단계 | 공간 이름 | 변환 행렬/연산 | 설명 |
| :--- | :--- | :--- | :--- |
| 1 | 로컬(Local/Object) | — | 메시 파일에 저장된 모델 자체의 원점 기준 좌표 |
| 2 | 월드(World) | `Model` 행렬 | 모델을 3D 씬의 원하는 위치·회전·크기로 배치 |
| 3 | 뷰(View/Camera) | `View` 행렬 | 카메라를 원점 `(0,0,0)`으로 옮기고 `-Z` 방향을 보게 정렬 |
| 4 | 클립(Clip) | `Projection` 행렬 | 원근(Perspective) 또는 직교(Orthographic) 시야 절두체 적용 |
| 5 | NDC | `xyz / w` (하드웨어) | OpenGL 기본 `x, y, z ∈ [-1, +1]` 정규화 장치 좌표 |
| 6 | 스크린(Screen) | `glViewport` (하드웨어) | 실제 윈도우 픽셀 좌표 `(0..width, 0..height)` |

OpenGL은 기본적으로 **오른손 좌표계(Right-Handed System)**를 사용합니다.
- `+X`: 오른쪽
- `+Y`: 위쪽
- `+Z`: 모니터 **바깥쪽**(관찰자 쪽) — 따라서 카메라는 기본적으로 **`-Z` 방향**을 바라봅니다.

### 행렬 곱셈 순서에 주의하세요

GLM과 GLSL은 모두 **열 우선(Column-major)** 행렬을 사용하며, 벡터를 오른쪽에 곱합니다. 따라서 변환을 `Model` → `View` → `Projection` 순서로 적용하려면 코드에서는 **오른쪽에서 왼쪽 순서**로 곱해야 합니다.

```text
gl_Position = uProjection * uView * uModel * vec4(aPosition, 1.0);
```

`Model` 행렬 내부에서도 **크기(Scale) → 회전(Rotate) → 이동(Translate)** 순서로 적용하려면 코드상에서는 반대로 `T * R * S` 순서로 작성합니다.

```cpp
glm::mat4 model(1.0f); // 단위 행렬로 초기화
model = glm::translate(model, position);          // 마지막에 이동
model = glm::rotate(model, angleRad, axis);       // 두 번째로 회전
model = glm::scale(model, scale);                 // 가장 먼저 크기 조절
```

---

## 7.2 GLM(OpenGL Mathematics) 핵심 사용법

GLM은 GLSL과 거의 동일한 이름·문법(`vec3`, `vec4`, `mat4`, `radians`, `normalize`, `cross`, `dot`)을 제공하는 헤더 전용 C++ 수학 라이브러리입니다.

```cpp
#define GLM_FORCE_RADIANS
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <glm/gtc/type_ptr.hpp>
```

> **참고**: `glm::mat4(1.0f)`는 단위 행렬(Identity Matrix)을 만듭니다. 최신 GLM에서 인자 없이 `glm::mat4 m;`을 선언하면 초기화되지 않은 쓰레기 값이 들어갈 수 있으므로 반드시 `glm::mat4(1.0f)`처럼 명시적으로 초기화하세요.

### 뷰 행렬: `glm::lookAt`

카메라 위치(`eye`), 바라보는 목표 지점(`center`), 세상의 위쪽 방향(`up`) 세 개의 벡터만 넘기면 뷰 행렬을 계산해 줍니다.

```cpp
glm::vec3 eye    = { 0.0f, 1.5f, 4.0f };
glm::vec3 center = { 0.0f, 0.0f, 0.0f };
glm::vec3 up     = { 0.0f, 1.0f, 0.0f };
glm::mat4 view   = glm::lookAt(eye, center, up);
```

### 투영 행렬: `glm::perspective`

원근감을 부여하는 시야 절두체(Frustum)를 정의합니다.

```cpp
float fovRad = glm::radians(60.0f);
float aspect = static_cast<float>(fbWidth) / static_cast<float>(fbHeight);
float zNear  = 0.1f;
float zFar   = 100.0f;

glm::mat4 projection = glm::perspective(fovRad, aspect, zNear, zFar);
```

> **주의**: 창이 최소화되어 `fbHeight == 0`이 되면 `aspect` 계산에서 `0`으로 나누기가 발생합니다. 리사이즈 콜백이나 매 프레임 계산 시 `fbHeight = std::max(fbHeight, 1)`로 방어하세요.

---

## 7.3 깊이 버퍼(Z-Buffer)와 Z-Fighting

3D 공간에 정육면체 여러 개를 그리면, 그리는 순서(Draw Order)에 따라 뒤에 있는 큐브가 앞에 있는 큐브를 덮어쓰는 이상한 현상이 생깁니다. 이를 해결하는 하드웨어 장치가 **깊이 버퍼(Depth Buffer / Z-Buffer)**입니다.

각 픽셀마다 현재까지 그려진 가장 가까운 프래그먼트의 깊이 값(`0.0 ~ 1.0`)을 저장해 두고, 새로 들어온 프래그먼트의 깊이가 더 작을(더 가까울) 때만 색상과 깊이를 덮어씁니다.

```cpp
// 초기화 시 한 번
glEnable(GL_DEPTH_TEST);
glDepthFunc(GL_LESS); // 기본값: 더 가까운 픽셀 통과

// 매 프레임 렌더링 루프 시작 시 컬러와 깊이를 모두 초기화
glClearColor(0.08f, 0.09f, 0.12f, 1.0f);
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
```

### 비선형 깊이와 `zNear` 주의사항

원근 투영의 깊이 버퍼는 선형적이지 않고 **`zNear` 근처에 정밀도가 극단적으로 몰려 있습니다**. 만약 습관적으로 `zNear = 0.0001f`, `zFar = 10000.0f`처럼 범위를 지나치게 넓게 잡으면, 멀리 떨어진 두 평면의 깊이 값이 똑같은 비트로 양자화되어 화면이 지글지글 깜빡이는 **Z-Fighting**이 발생합니다.

- 일반 실내/오브젝트 뷰어: `zNear = 0.1f`, `zFar = 100.0f ~ 500.0f` 권장
- 야외/대규모 씬: `zNear = 0.5f ~ 1.0f`, `zFar = 2000.0f` (또는 고급 기법인 Reversed-Z 사용)

---

## 7.4 GLSL 460 정점 셰이더 연동

행렬을 정점 셰이더에 전달하는 기본 코드는 다음과 같습니다. (8장에서는 `uView`와 `uProjection`을 UBO로 빼내 모든 셰이더가 공유하도록 개선합니다.)

```glsl
#version 460 core

layout(location = 0) in vec3 aPosition;
layout(location = 1) in vec2 aTexCoord;

uniform mat4 uModel;
uniform mat4 uView;
uniform mat4 uProjection;

out vec2 vTexCoord;

void main() {
    gl_Position = uProjection * uView * uModel * vec4(aPosition, 1.0);
    vTexCoord   = aTexCoord;
}
```

C++ 쪽에서는 `glm::value_ptr(matrix)`로 16개 `float`의 시작 포인터를 얻어 유니폼에 업로드합니다.

```cpp
// 4장의 Shader 래퍼에 추가하거나 직접 호출
glProgramUniformMatrix4fv(program, modelLoc, 1, GL_FALSE, glm::value_ptr(model));
glProgramUniformMatrix4fv(program, viewLoc,  1, GL_FALSE, glm::value_ptr(view));
glProgramUniformMatrix4fv(program, projLoc,  1, GL_FALSE, glm::value_ptr(projection));
```

> **팁**: `glProgramUniformMatrix4fv`는 `glUseProgram`으로 셰이더가 바인딩되어 있지 않아도 특정 `program` 핸들에 직접 유니폼을 설정할 수 있는 OpenGL 4.1+/DSA 친화 함수입니다.

---

## 7.5 3D 자유 카메라(FPS 오일러 카메라) 구현

3D 공간을 자유롭게 돌아다니는 FPS/플라이 카메라를 **오일러 각(`yaw`, `pitch`)**으로 구현해 봅시다.

- **`yaw` (요, 좌우 회전)**: Y축 기준 회전. OpenGL 카메라는 `-Z`를 정면으로 보므로 기본값은 **`-90.0f`도**입니다.
- **`pitch` (피치, 상하 회전)**: X축 기준 회전. `+90`도나 `-90`도에 정확히 도달하면 `front`와 `worldUp(0,1,0)`이 평행해져 외적(`cross`)이 0이 되는 현상(화면이 뒤집힘)이 생기므로 **`[-89.0f, +89.0f]`**로 제한합니다.

```cpp
// camera.hpp
#pragma once

#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <algorithm>
#include <cmath>

class Camera {
public:
    Camera(glm::vec3 position = {0.0f, 1.0f, 5.0f},
           float yawDeg = -90.0f,
           float pitchDeg = -10.0f)
        : position_(position), yaw_(yawDeg), pitch_(pitchDeg) {
        updateVectors();
    }

    [[nodiscard]] glm::mat4 viewMatrix() const noexcept {
        return glm::lookAt(position_, position_ + front_, up_);
    }

    [[nodiscard]] glm::mat4 projectionMatrix(float aspect,
                                             float zNear = 0.1f,
                                             float zFar = 200.0f) const noexcept {
        return glm::perspective(glm::radians(fov_), std::max(aspect, 0.001f), zNear, zFar);
    }

    void processKeyboard(bool forward, bool backward, bool left, bool right,
                         bool up, bool down, float deltaTime) noexcept {
        const float velocity = moveSpeed_ * deltaTime;
        if (forward)  position_ += front_   * velocity;
        if (backward) position_ -= front_   * velocity;
        if (right)    position_ += right_   * velocity;
        if (left)     position_ -= right_   * velocity;
        if (up)       position_ += worldUp_ * velocity;
        if (down)     position_ -= worldUp_ * velocity;
    }

    void processMouseLook(float xOffset, float yOffset) noexcept {
        yaw_   += xOffset * mouseSensitivity_;
        pitch_ += yOffset * mouseSensitivity_;
        pitch_  = std::clamp(pitch_, -89.0f, 89.0f);
        updateVectors();
    }

    void processScroll(float yOffset) noexcept {
        fov_ = std::clamp(fov_ - yOffset * 2.0f, 15.0f, 90.0f);
    }

    [[nodiscard]] const glm::vec3& position() const noexcept { return position_; }
    [[nodiscard]] const glm::vec3& front()    const noexcept { return front_; }
    [[nodiscard]] float            fov()      const noexcept { return fov_; }

private:
    void updateVectors() noexcept {
        const float yawRad   = glm::radians(yaw_);
        const float pitchRad = glm::radians(pitch_);

        glm::vec3 front;
        front.x = std::cos(yawRad) * std::cos(pitchRad);
        front.y = std::sin(pitchRad);
        front.z = std::sin(yawRad) * std::cos(pitchRad);
        front_  = glm::normalize(front);

        right_ = glm::normalize(glm::cross(front_, worldUp_));
        up_    = glm::normalize(glm::cross(right_, front_));
    }

    glm::vec3 position_{0.0f, 0.0f, 3.0f};
    glm::vec3 front_{0.0f, 0.0f, -1.0f};
    glm::vec3 right_{1.0f, 0.0f, 0.0f};
    glm::vec3 up_{0.0f, 1.0f, 0.0f};
    glm::vec3 worldUp_{0.0f, 1.0f, 0.0f};

    float yaw_   = -90.0f;
    float pitch_ = 0.0f;
    float fov_   = 60.0f;

    float moveSpeed_        = 5.0f;
    float mouseSensitivity_ = 0.1f;
};
```

### `deltaTime` 계산과 GLFW 입력 연결

모니터 주사율(60Hz, 144Hz, 240Hz)에 상관없이 카메라가 똑같은 속도로 움직이려면 반드시 이전 프레임과의 경과 시간(`deltaTime`)을 곱해야 합니다.

```cpp
double lastFrameTime = glfwGetTime();

while (!glfwWindowShouldClose(window)) {
    const double currentTime = glfwGetTime();
    const float deltaTime = static_cast<float>(currentTime - lastFrameTime);
    lastFrameTime = currentTime;

    glfwPollEvents();

    camera.processKeyboard(
        glfwGetKey(window, GLFW_KEY_W) == GLFW_PRESS,
        glfwGetKey(window, GLFW_KEY_S) == GLFW_PRESS,
        glfwGetKey(window, GLFW_KEY_A) == GLFW_PRESS,
        glfwGetKey(window, GLFW_KEY_D) == GLFW_PRESS,
        glfwGetKey(window, GLFW_KEY_E) == GLFW_PRESS,
        glfwGetKey(window, GLFW_KEY_Q) == GLFW_PRESS,
        deltaTime);

    // ... 렌더링 ...
    glfwSwapBuffers(window);
}
```

마우스 콜백에서는 **첫 프레임 점프 현상**을 막는 것이 핵심입니다. 창이 열리고 마우스가 처음 움직일 때 `lastX`/`lastY`가 `0`으로 남아 있으면 카메라가 순식간에 90도 꺾여 버립니다.

```cpp
struct InputState {
    Camera* camera = nullptr;
    bool    firstMouse = true;
    double  lastX = 0.0;
    double  lastY = 0.0;
};

void cursorPosCallback(GLFWwindow* window, double xpos, double ypos) {
    auto* input = static_cast<InputState*>(glfwGetWindowUserPointer(window));
    if (!input || !input->camera) return;

    if (input->firstMouse) {
        input->lastX = xpos;
        input->lastY = ypos;
        input->firstMouse = false;
    }

    const float xOffset = static_cast<float>(xpos - input->lastX);
    // 윈도우 Y좌표는 아래로 증가하므로 위쪽 이동을 양수로 만들기 위해 부호 반전
    const float yOffset = static_cast<float>(input->lastY - ypos);

    input->lastX = xpos;
    input->lastY = ypos;

    input->camera->processMouseLook(xOffset, yOffset);
}
```

---

## 7.6 모델 뷰어용 오빗(Orbit) 카메라 구현

Blender나 Unity 씬 뷰처럼 **특정 대상(Target) 주위를 공전**하며 확대/축소하는 오빗 카메라는 3D 모델 뷰어(18장 프로젝트)에 필수적입니다. 구면 좌표계 `(distance, yaw, pitch)`만 유지하면 아주 간결하게 구현됩니다.

```cpp
class OrbitCamera {
public:
    glm::vec3 target{0.0f, 0.0f, 0.0f};
    float distance = 5.0f;
    float yawDeg   = 45.0f;
    float pitchDeg = 25.0f;
    float fovDeg   = 45.0f;

    void orbit(float dYaw, float dPitch) noexcept {
        yawDeg   += dYaw;
        pitchDeg  = std::clamp(pitchDeg + dPitch, -89.0f, 89.0f);
    }

    void zoom(float dScroll) noexcept {
        distance = std::clamp(distance - dScroll * 0.5f, 1.0f, 50.0f);
    }

    [[nodiscard]] glm::vec3 eyePosition() const noexcept {
        const float yaw   = glm::radians(yawDeg);
        const float pitch = glm::radians(pitchDeg);
        return target + glm::vec3{
            distance * std::cos(pitch) * std::sin(yaw),
            distance * std::sin(pitch),
            distance * std::cos(pitch) * std::cos(yaw)
        };
    }

    [[nodiscard]] glm::mat4 viewMatrix() const noexcept {
        return glm::lookAt(eyePosition(), target, {0.0f, 1.0f, 0.0f});
    }

    [[nodiscard]] glm::mat4 projectionMatrix(float aspect) const noexcept {
        return glm::perspective(glm::radians(fovDeg), std::max(aspect, 0.001f), 0.1f, 200.0f);
    }
};
```

마우스 오른쪽 버튼(또는 왼쪽 버튼)을 누르고 드래그할 때만 `orbit()`을 호출하고, 스크롤 휠로 `zoom()`을 호출하면 직관적인 3D 뷰어 조작이 완성됩니다.

---

## 요약

- 정점은 **로컬 → 월드(`Model`) → 뷰(`View`) → 클립(`Projection`) → NDC → 스크린** 순으로 변환됩니다.
- OpenGL은 **오른손 좌표계**이며 GLSL/GLM은 열 우선 행렬이므로 셰이더에서 `uProjection * uView * uModel * vec4(pos, 1.0)` 순서로 곱합니다.
- `glEnable(GL_DEPTH_TEST)`와 매 프레임 `GL_DEPTH_BUFFER_BIT` 초기화를 통해 올바른 가림 처리(Z-Buffer)를 수행하며, Z-Fighting을 피하려면 `zNear`를 지나치게 작게 잡지 않아야 합니다.
- **FPS 오일러 카메라**는 `yaw`, `pitch`와 `deltaTime` 기반 이동으로 공간을 탐험하며, `pitch`를 `[-89°, +89°]`로 제한해 화면 뒤집힘을 방지합니다.
- **오빗 카메라**는 구면 좌표계 `(distance, yaw, pitch)`로 대상 주위를 회전하는 3D 모델 뷰어에 적합합니다.

## 연습문제

1. 정육면체 10개를 서로 다른 월드 위치와 회전 각도로 배치해 한 화면에 그려 보세요. 각 큐브의 `Model` 행렬에 `glm::translate * glm::rotate * glm::scale`을 적용해 보고, 곱셈 순서를 `scale * rotate * translate`로 바꿨을 때 결과가 어떻게 달라지는지 확인해 보세요.
2. `glEnable(GL_DEPTH_TEST)`를 주석 처리하거나 매 프레임 `GL_DEPTH_BUFFER_BIT` 초기화를 생략했을 때 화면이 어떻게 망가지는지 직접 실험하고 원인을 설명해 보세요.
3. 두 개의 큰 평면을 `0.001` 간격으로 나란히 놓은 뒤 `zNear`를 `0.0001f`, `0.1f`, `1.0f`로 바꿔 가며 Z-Fighting이 발생하는 정도를 비교해 보세요.
4. `Camera` 클래스에 **Shift 키를 누르면 이동 속도가 2.5배 빨라지는 스프린트(Sprint) 기능**과 `R` 키로 초기 위치·각도로 복귀하는 리셋 기능을 추가해 보세요.
5. `OrbitCamera`에 **Alt + 가운데 마우스 드래그로 `target`을 화면 좌우·상하로 평행 이동하는 패닝(Pan) 기능**을 추가해 보세요. (힌트: 카메라의 `right`와 `up` 벡터를 계산해 `target`에 더합니다.)

---

📖 [◀ 이전: 6장. 텍스처, Mipmap과 샘플러](ch06-텍스처Mipmap과샘플러.md) | [목차](00-목차.md) | [다음: 8장. UBO(Uniform Buffer Object)와 SSBO ▶](ch08-UBO와SSBO.md)
