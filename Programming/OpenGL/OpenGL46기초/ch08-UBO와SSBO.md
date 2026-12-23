# 8장. UBO(Uniform Buffer Object)와 SSBO

📖 [◀ 이전: 7장. 좌표계, GLM 행렬과 3D 카메라](ch07-좌표계GLM행렬과3D카메라.md) | [목차](00-목차.md) | [다음: 9장. 기본 조명: Phong과 Blinn-Phong ▶](ch09-기본조명Phong과BlinnPhong.md)

---

7장에서는 `uView`와 `uProjection`을 개별 `uniform`으로 셰이더에 전달했습니다. 데모에 셰이더가 한두 개뿐일 때는 별 문제가 없지만, 실제 3D 엔진에는 불투명 PBR 셰이더, 투명 유리 셰이더, 스카이박스, 지형, 디버그 라인 등 수십 개의 셰이더 프로그램이 존재합니다. 매 프레임 카메라가 조금 움직일 때마다 셰이더 20개를 순회하며 `uView`, `uProjection`, `uCameraPos`, `uTime`을 일일이 업로드하는 것은 번거롭고 비효율적입니다.

**UBO(Uniform Buffer Object)**를 사용하면 공통 유니폼 데이터를 **하나의 GPU 버퍼**에 담고, 모든 셰이더가 같은 바인딩 포인트를 바라보게 만들 수 있습니다. 더 나아가 대용량·가변 크기 데이터나 셰이더에서의 쓰기(Read/Write)가 필요할 때는 **SSBO(Shader Storage Buffer Object)**가 해답이 됩니다. 이 장에서는 OpenGL 4.6 핵심인 **`std140`/`std430` 메모리 정렬 규칙**과 실전 UBO/SSBO 패턴을 정리합니다.

---

## 8.1 UBO vs SSBO 핵심 비교

두 버퍼 모두 5장에서 배운 `glCreateBuffers` / `glNamedBufferStorage`로 생성하는 일반 GPU 버퍼 객체입니다. **어느 바인딩 타깃(`GL_UNIFORM_BUFFER` vs `GL_SHADER_STORAGE_BUFFER`)에 연결하느냐**가 역할을 결정합니다.

| 항목 | UBO (`GL_UNIFORM_BUFFER`) | SSBO (`GL_SHADER_STORAGE_BUFFER`) |
| :--- | :--- | :--- |
| 최소 보장 최대 크기 | 보통 **64 KB** (최소 16 KB) | 보통 **수백 MB~VRAM 한계** (최소 128 MB) |
| 셰이더 접근 권한 | **읽기 전용** | **읽기 / 쓰기** 모두 가능 |
| 런타임 가변 배열(`T arr[]`) | 불가 (고정 크기 필수) | **가능** (`.length()` 제공) |
| 기본 레이아웃 규칙 | `std140` (대부분) | **`std430`** (더 촘촘한 패킹) |
| 하드웨어 읽기 성능 | 소량 공통 데이터에 매우 빠름(상수 캐시) | 대용량 순차/임의 접근에 적합 |
| 대표 용도 | 카메라 행렬, 프레임 전역 설정, 광원 상수 | 수천 개 오브젝트 행렬, 파티클, 컬링 결과, 컴퓨트 데이터 |

정리하면 **작고 모든 셰이더가 공통으로 읽는 데이터는 UBO**, **크기가 크거나 개수가 가변적이거나 GPU가 수정해야 하는 데이터는 SSBO**에 담는 것이 현대 OpenGL 4.6의 정석입니다.

---

## 8.2 `std140`과 `std430` 메모리 정렬 규칙

UBO와 SSBO를 쓸 때 초보자가 겪는 버그의 90%는 **C++ 구조체의 메모리 배치와 GLSL 블록의 메모리 배치가 어긋나는 문제**입니다. GPU는 효율적인 벡터 연산을 위해 엄격한 바이트 정렬(Alignment)을 요구합니다.

### 기본 정렬 규칙 비교 (`N = 4`바이트, 즉 `float`/`int` 1개 기준)

| GLSL 타입 | `std140` 정렬 (Base Alignment) | `std430` 정렬 (Base Alignment) |
| :--- | :--- | :--- |
| `float`, `int`, `uint`, `bool` | 4 (`1N`) | 4 (`1N`) |
| `vec2`, `ivec2` | 8 (`2N`) | 8 (`2N`) |
| `vec3`, `ivec3` | **16 (`4N`)** | **16 (`4N`)** |
| `vec4`, `ivec4` | 16 (`4N`) | 16 (`4N`) |
| `float arr[K]` (스칼라 배열) | **원소당 16바이트 패딩!** | 원소당 **4바이트** (타이트) |
| `vec2 arr[K]` | **원소당 16바이트 패딩!** | 원소당 **8바이트** |
| `mat4` | 열(`vec4`) 4개 × 16 = 64바이트 | 열(`vec4`) 4개 × 16 = 64바이트 |
| `struct { ... }` | 멤버 최대 정렬의 **16바이트 배수로 올림** | 멤버 최대 정렬의 배수로 올림 |

### 가장 유명한 함정 2가지

1. **`vec3`의 정렬은 16바이트입니다.**
   `vec3`는 크기 자체가 12바이트지만 `std140`과 `std430` **모두에서 16바이트 경계에 정렬**됩니다. 따라서 GLSL에서 아래처럼 `vec3` 바로 뒤에 `float` 하나를 두면 **오프셋 12**에 딱 붙습니다.
   ```glsl
   vec3 position; // offset 0..11
   float time;    // offset 12..15 (vec3 뒤의 4바이트 빈틈에 들어감!)
   ```
   하지만 반대로 `float` 뒤에 `vec3`가 오면 `vec3`는 오프셋 4가 아니라 **오프셋 16**에서 시작합니다.
   ```glsl
   float a;       // offset 0..3
                  // offset 4..15 (12바이트 패딩!)
   vec3 b;        // offset 16..27
   ```
   실무에서는 이런 혼란을 아예 없애기 위해 **`vec3` 대신 `vec4`를 쓰고 남는 `.w` 성분에 스칼라(`time`, `radius`, `intensity` 등)를 패킹**하는 패턴을 가장 많이 씁니다.

2. **`std140`의 스칼라 배열(`float[N]`)은 16바이트 간격으로 벌어집니다.**
   C++의 `float arr[4]`는 16바이트지만, GLSL `std140`의 `float arr[4]`는 64바이트를 차지합니다. 배열이 필요하다면 `vec4` 배열로 묶거나 **`std430` SSBO**를 사용하세요.

---

## 8.3 UBO로 셰이더 간 공통 카메라 버퍼 공유하기

이제 7장의 `view`, `projection`, `viewProj`, 카메라 위치, 경과 시간을 하나의 UBO에 담아 모든 셰이더가 공유하도록 설계해 봅시다.

### C++20 구조체 설계와 정적 검증

```cpp
// frame_uniforms.hpp
#pragma once

#include <glm/glm.hpp>
#include <cstddef>

struct alignas(16) CameraUBO {
    glm::mat4 view{1.0f};            // offset   0 (64 bytes)
    glm::mat4 projection{1.0f};      // offset  64 (64 bytes)
    glm::mat4 viewProj{1.0f};        // offset 128 (64 bytes)
    glm::vec4 cameraPosAndTime{0.0f};// offset 192 (16 bytes): xyz = pos, w = time
};

static_assert(sizeof(CameraUBO) == 208,
              "CameraUBO size must match GLSL std140 layout.");
static_assert(offsetof(CameraUBO, projection) == 64);
static_assert(offsetof(CameraUBO, viewProj) == 128);
static_assert(offsetof(CameraUBO, cameraPosAndTime) == 192);
```

`cameraPosAndTime`처럼 `vec4`에 `xyz = 카메라 위치`, `w = 경과 시간`을 담아 두면 패딩 낭비도 없고 `std140`과 C++ 구조체가 100% 일치합니다.

### DSA로 UBO 생성 및 바인딩

5장에서 만든 `Buffer` RAII 클래스를 그대로 활용할 수 있습니다.

```cpp
// 초기화 시 한 번
Buffer cameraBuffer(sizeof(CameraUBO), nullptr, GL_DYNAMIC_STORAGE_BIT);

// GL_UNIFORM_BUFFER 바인딩 포인트 0번에 연결
constexpr GLuint kCameraBindingPoint = 0;
glBindBufferBase(GL_UNIFORM_BUFFER, kCameraBindingPoint, cameraBuffer.handle());

// 매 프레임 렌더링 시작 시 한 번만 업데이트
CameraUBO uboData;
uboData.view             = camera.viewMatrix();
uboData.projection       = camera.projectionMatrix(aspect);
uboData.viewProj         = uboData.projection * uboData.view;
uboData.cameraPosAndTime = glm::vec4(camera.position(), static_cast<float>(glfwGetTime()));

cameraBuffer.update(0, sizeof(CameraUBO), &uboData);
```

이제 씬에 셰이더 프로그램이 1개든 50개든, 카메라 버퍼 업로드는 **프레임당 단 한 번**이면 충분합니다.

### 대응하는 GLSL 460 코드

OpenGL 4.2+ / 4.6에서는 `layout(std140, binding = 0)`으로 바인딩 포인트를 셰이더 안에 직접 지정할 수 있으므로, C++에서 `glGetUniformBlockIndex` / `glUniformBlockBinding`을 호출할 필요가 없습니다.

```glsl
#version 460 core

layout(location = 0) in vec3 aPosition;
layout(location = 1) in vec3 aNormal;
layout(location = 2) in vec2 aTexCoord;

layout(std140, binding = 0) uniform CameraBlock {
    mat4 uView;
    mat4 uProjection;
    mat4 uViewProj;
    vec4 uCameraPosAndTime; // xyz: world pos, w: elapsed seconds
};

uniform mat4 uModel;

out vec3 vWorldPos;
out vec3 vWorldNormal;
out vec2 vTexCoord;

void main() {
    vec4 worldPos = uModel * vec4(aPosition, 1.0);
    vWorldPos     = worldPos.xyz;
    vWorldNormal  = mat3(transpose(inverse(uModel))) * aNormal;
    vTexCoord     = aTexCoord;

    gl_Position = uViewProj * worldPos;
}
```

> **참고**: `uCameraPosAndTime`은 정점 셰이더뿐 아니라 **프래그먼트 셰이더**에서도 똑같은 `layout(std140, binding = 0) uniform CameraBlock { ... };` 선언만으로 바로 읽을 수 있습니다. 9장의 정반사(Specular) 조명 계산에서 시선 방향 벡터 `viewDir = normalize(uCameraPosAndTime.xyz - vWorldPos)`를 구할 때 아주 유용합니다.

---

## 8.4 SSBO(Shader Storage Buffer Object) 실전 활용

씬에 오브젝트가 1,000개 있다고 가정해 봅시다. 오브젝트마다 `glProgramUniformMatrix4fv(program, modelLoc, ...)`을 호출할 수도 있지만, 모든 오브젝트의 `model` 행렬과 `color`를 **하나의 SSBO 배열**에 담아 두고 인덱스로 접근하면 훨씬 유연합니다. 이 구조는 16장의 **인스턴싱(Instancing)** 및 **컴퓨트 셰이더(Compute Shader)**로 자연스럽게 이어집니다.

### C++20 `ObjectData`와 SSBO 생성

```cpp
struct alignas(16) ObjectData {
    glm::mat4 model{1.0f};    // offset  0 (64 bytes)
    glm::vec4 baseColor{1.0f};// offset 64 (16 bytes)
};

static_assert(sizeof(ObjectData) == 80);

// 예: 1,000개 오브젝트 데이터를 한 번에 업로드
std::vector<ObjectData> objects(1000);
// ... 각 objects[i].model, objects[i].baseColor 채우기 ...

Buffer objectSSBO = Buffer::fromSpan<ObjectData>(objects, GL_DYNAMIC_STORAGE_BIT);
constexpr GLuint kObjectBindingPoint = 1;
glBindBufferBase(GL_SHADER_STORAGE_BUFFER, kObjectBindingPoint, objectSSBO.handle());
```

### GLSL 460 `std430` SSBO 선언과 읽기

```glsl
#version 460 core

layout(location = 0) in vec3 aPosition;
layout(location = 1) in vec2 aTexCoord;

layout(std140, binding = 0) uniform CameraBlock {
    mat4 uView;
    mat4 uProjection;
    mat4 uViewProj;
    vec4 uCameraPosAndTime;
};

struct ObjectData {
    mat4 model;
    vec4 baseColor;
};

layout(std430, binding = 1) readonly buffer ObjectBuffer {
    ObjectData objects[];
};

uniform int uObjectIndex; // 또는 인스턴싱 시 gl_InstanceID / gl_BaseInstance

out vec2 vTexCoord;
out vec4 vBaseColor;

void main() {
    ObjectData obj = objects[uObjectIndex];
    vTexCoord  = aTexCoord;
    vBaseColor = obj.baseColor;
    gl_Position = uViewProj * obj.model * vec4(aPosition, 1.0);
}
```

`readonly` 한정자를 붙여 두면 GPU 컴파일러가 이 버퍼에 대한 쓰기가 없음을 알고 캐시 최적화를 수행할 수 있습니다.

### 셰이더에서 SSBO 쓰기와 `glMemoryBarrier`

UBO와 달리 SSBO는 셰이더에서 직접 값을 쓸 수도 있습니다(예: 컴퓨트 셰이더로 파티클 위치 갱신, GPU 프러스텀 컬링 등). 다만 GPU의 여러 셰이더 호출은 병렬로 비동기 실행되므로, **한 패스가 SSBO에 쓴 내용을 다음 패스가 안전하게 읽으려면 메모리 배리어**를 세워야 합니다.

```cpp
// 예: 컴퓨트 셰이더가 SSBO에 파티클 위치를 기록한 직후
glDispatchCompute(numGroups, 1, 1);

// 이후 정점 셰이더가 해당 SSBO를 읽기 전에 쓰기 완료를 보장
glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT);

// 만약 SSBO 결과를 VBO로 바로 읽는다면 GL_VERTEX_ATTRIB_ARRAY_BARRIER_BIT 추가
// glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT | GL_VERTEX_ATTRIB_ARRAY_BARRIER_BIT);
```

`glMemoryBarrier`의 구체적인 활용은 16장 컴퓨트 셰이더에서 본격적으로 실습합니다.

---

## 8.5 버퍼 바인딩 포인트 관리 팁

프로젝트가 커지면 UBO와 SSBO의 `binding` 번호가 겹쳐 엉뚱한 데이터가 읽히는 사고가 발생하기 쉽습니다. 아래처럼 C++ 헤더에 **바인딩 슬롯 상수 표**를 한곳에 모아 두고, GLSL에서도 같은 규약을 지키는 것이 좋습니다.

```cpp
// binding_slots.hpp
#pragma once
#include <glad/glad.h>

namespace BindingSlot {
    // UBO
    inline constexpr GLuint Camera    = 0;
    inline constexpr GLuint Lights    = 1;
    inline constexpr GLuint Material  = 2;

    // SSBO
    inline constexpr GLuint Objects   = 0; // SSBO 네임스페이스는 UBO와 분리되어 있습니다.
    inline constexpr GLuint Particles = 1;
}
```

참고로 OpenGL에서 `GL_UNIFORM_BUFFER`의 바인딩 포인트 테이블과 `GL_SHADER_STORAGE_BUFFER`의 바인딩 포인트 테이블은 **서로 별개**입니다. 하지만 코드를 읽는 사람이 헷갈리지 않도록(그리고 향후 Vulkan/D3D12로 옮기기 쉽도록) 프로젝트 전체에서 고유 번호를 부여하는 팀도 많습니다.

### 부분 범위만 바인딩하기: `glBindBufferRange`

하나의 큰 버퍼에 여러 개의 UBO(예: 씬별 카메라 데이터 3개)를 나란히 넣어 두고 `glBindBufferRange`로 원하는 구간만 연결할 수도 있습니다. 이때 **시작 오프셋은 드라이버의 `GL_UNIFORM_BUFFER_OFFSET_ALIGNMENT`의 배수**여야 합니다.

```cpp
GLint align = 0;
glGetIntegerv(GL_UNIFORM_BUFFER_OFFSET_ALIGNMENT, &align); // 보통 256바이트

// offset은 반드시 align의 배수여야 합니다.
glBindBufferRange(GL_UNIFORM_BUFFER, BindingSlot::Camera,
                  bigUbo.handle(), offset, sizeof(CameraUBO));
```

---

## 요약

- **UBO**는 모든 셰이더가 공유하는 소량·읽기 전용 전역 데이터(카메라, 시간, 공통 광원)에 최적이며, **SSBO**는 대용량·가변 배열·읽기/쓰기 데이터에 최적입니다.
- `std140`과 `std430` 모두에서 **`vec3`의 정렬은 16바이트**이므로, 혼란과 버그를 줄이려면 **`vec4`에 스칼라를 함께 패킹**하는 습관이 좋습니다.
- C++ 구조체에 `alignas(16)`와 `offsetof` / `sizeof` 기반 `static_assert`를 걸어 GPU 레이아웃 불일치를 컴파일 타임에 차단합니다.
- GLSL 460의 `layout(std140, binding = k)` 및 `layout(std430, binding = k)`와 C++의 `glBindBufferBase`를 조합하면 깔끔하고 오류 없는 바인딩 코드를 유지할 수 있습니다.
- 셰이더가 SSBO에 쓴 데이터를 다음 패스가 읽을 때는 **`glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT)`**로 가시성을 보장해야 합니다.

## 연습문제

1. 다음 GLSL `std140` 블록의 각 멤버 바이트 오프셋과 블록 전체 크기(16바이트 배수 올림 포함)를 손으로 계산해 보세요. 그리고 `std430`으로 바꿨을 때 달라지는 멤버가 있는지 설명해 보세요.
   ```glsl
   struct Example {
       float a;
       vec3  b;
       float c;
       vec2  d;
       float e[3];
   };
   ```
2. 7장에서 만든 10개 큐브 씬의 `uView`와 `uProjection`을 **UBO(`CameraBlock`, `binding = 0`)**로 옮기고, 서로 다른 두 개의 셰이더 프로그램(예: 텍스처 셰이더와 단색 와이어/디버그 셰이더)이 단 한 번의 `cameraBuffer.update(...)`만으로 동시에 같은 카메라 행렬을 쓰도록 구현해 보세요.
3. `ObjectData` 구조체와 SSBO(`binding = 1`)를 사용해 큐브 20개의 `model` 행렬과 `baseColor`를 한 번에 업로드하고, 셰이더에서 `objects[uObjectIndex]`로 읽어 렌더링해 보세요.
4. `glGetIntegerv(GL_MAX_UNIFORM_BLOCK_SIZE, ...)`와 `glGetIntegerv(GL_MAX_SHADER_STORAGE_BLOCK_SIZE, ...)`, `glGetIntegerv(GL_UNIFORM_BUFFER_OFFSET_ALIGNMENT, ...)` 값을 콘솔에 출력해 현재 GPU 드라이버의 하드웨어 한계를 직접 확인해 보세요.
5. UBO 안에 `vec4 timeParams`를 추가해 `x = elapsedTime`, `y = sin(elapsedTime)`, `z = cos(elapsedTime)`, `w = deltaTime`을 매 프레임 채우고, 프래그먼트 셰이더에서 이를 이용해 색상이 부드럽게 맥동하는 효과를 만들어 보세요.

---

📖 [◀ 이전: 7장. 좌표계, GLM 행렬과 3D 카메라](ch07-좌표계GLM행렬과3D카메라.md) | [목차](00-목차.md) | [다음: 9장. 기본 조명: Phong과 Blinn-Phong ▶](ch09-기본조명Phong과BlinnPhong.md)
