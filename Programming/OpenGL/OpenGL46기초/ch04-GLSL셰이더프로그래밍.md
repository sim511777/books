# 4장. GLSL 셰이더 프로그래밍

📖 [◀ 이전: 3장. 그래픽스 파이프라인과 첫 삼각형](ch03-그래픽스파이프라인과첫삼각형.md) | [목차](00-목차.md) | [다음: 5장. 정점 속성과 인덱스 버퍼 심화 ▶](ch05-정점속성과인덱스버퍼심화.md)

---

3장에서 우리는 C++ 문자열 리터럴로 아주 짧은 정점·프래그먼트 셰이더를 작성해 삼각형과 사각형을 그렸습니다. 하지만 셰이더가 수백 줄로 길어지는 실전 3D 렌더러에서는 코드를 별도의 `.vert`/`.frag` 파일로 분리하고, 재사용 가능한 C++ **RAII `Shader` 래퍼 클래스**로 관리해야 합니다.

이 장에서는 **GLSL 460** 핵심 문법(자료형, 스위즐링, `in`/`out`, `uniform`)을 정리하고, uniform 위치 캐싱과 OpenGL 4.6 DSA 스타일의 `glProgramUniform*` 함수, 그리고 파일 로딩과 상세한 오류 진단을 갖춘 현대 C++20 **`Shader` 클래스**를 완성합니다.

## 4.1 GLSL 460의 구조와 기본 자료형

GLSL(OpenGL Shading Language)은 C 언어와 매우 닮았지만, GPU의 SIMD 벡터 연산과 행렬 수학에 특화된 셰이더 전용 언어입니다. 모든 셰이더 파일의 첫 줄은 반드시 버전 선언으로 시작해야 합니다.

```glsl
#version 460 core
```

### 주요 자료형

| 분류 | 타입 | 설명 |
| --- | --- | --- |
| 스칼라 | `bool`, `int`, `uint`, `float`, `double` | 단일 값 (`float`는 기본 32비트) |
| 벡터 | `vec2`, `vec3`, `vec4` | `float` 벡터 (가장 자주 사용) |
| 정수/불 벡터 | `ivecN`, `uvecN`, `bvecN` | 정수, 부호 없는 정수, 불리언 벡터 (`N = 2, 3, 4`) |
| 행렬 | `mat2`, `mat3`, `mat4` | 열 우선(Column-major) `float` 행렬 |
| 샘플러 | `sampler2D`, `samplerCube` 등 | 텍스처 참조용 불투명 핸들 (6장) |

### 벡터 생성과 스위즐링(Swizzling)

GLSL에서 가장 편리한 문법 중 하나가 **스위즐링**입니다. 벡터의 성분을 `xyzw`(위치), `rgba`(색상), `stpq`(텍스처 좌표) 이름으로 자유롭게 조합해 새 벡터를 만들 수 있습니다.

```glsl
vec2 uv = vec2(0.5, 0.25);
vec4 pos = vec4(uv, 0.0, 1.0); // vec2 + float + float 조합

vec3 color = vec3(0.8, 0.2, 0.4);
vec3 bgr = color.bgr;          // 순서 뒤집기: (0.4, 0.2, 0.8)
vec2 rg = color.xy;            // 성분 이름이 섞이지 않으면 같은 의미
vec4 gray = color.rrrr;        // 복제: (0.8, 0.8, 0.8, 0.8)
```

> **참고**: `color.xga`처럼 서로 다른 그룹(`xyzw`와 `rgba`)의 성분 이름을 하나의 스위즐에 섞어 쓰면 컴파일 오류가 발생합니다. 항상 같은 그룹으로 통일하세요.

### 유용한 내장 수학 함수

GLSL은 그래픽스 계산에 자주 쓰이는 함수를 기본으로 제공합니다.

- `clamp(x, minVal, maxVal)`: 값을 `[minVal, maxVal]` 범위로 제한
- `mix(a, b, t)`: 선형 보간 `a * (1.0 - t) + b * t`
- `smoothstep(edge0, edge1, x)`: 부드러운 S자 커브 보간
- `dot(a, b)`, `cross(a, b)`, `normalize(v)`, `length(v)`: 벡터 내적, 외적, 정규화, 길이
- `sin(x)`, `cos(x)`, `pow(x, y)`, `sqrt(x)`, `abs(x)`, `fract(x)`

## 4.2 `in`, `out` 한정자와 인터페이스 설계

셰이더 파이프라인의 각 단계는 `in`과 `out` 한정자를 사용해 데이터를 주고받습니다.

```glsl
// Vertex Shader (shaders/basic.vert)
#version 460 core

layout (location = 0) in vec3 aPos;    // VAO 속성 0번에서 입력
layout (location = 1) in vec3 aColor;  // VAO 속성 1번에서 입력

layout (location = 0) out vec3 vColor; // 다음 단계(Fragment Shader)로 출력

void main() {
    gl_Position = vec4(aPos, 1.0);
    vColor = aColor;
}
```

```glsl
// Fragment Shader (shaders/basic.frag)
#version 460 core

layout (location = 0) in vec3 vColor;  // Vertex Shader의 location = 0과 연결

layout (location = 0) out vec4 FragColor; // 프레임버퍼 컬러 첨부 0번으로 출력

void main() {
    FragColor = vec4(vColor, 1.0);
}
```

GLSL 460에서 기억해야 할 핵심 규칙 세 가지입니다.

1. **명시적 `location` 사용**: 정점 입력뿐 아니라 스테이지 간 입출력(`out` → `in`)에도 `layout (location = N)`을 지정하면 변수 이름이 달라도 안전하게 연결되며, 셰이더 가독성이 좋아집니다.
2. **타입·보간 일치**: 정점 셰이더가 `vec3`를 출력하면 프래그먼트 셰이더도 `vec3`로 받아야 합니다.
3. **보간 수식어(Interpolation Qualifier)**: 기본값은 원근 보정 선형 보간(`smooth`)입니다. 만약 꼭짓점 값을 보간 없이 그대로 넘기고 싶다면 양쪽 모두에 `flat`을 붙입니다(예: 정수 ID 전달 시 `flat out int vObjectId;`).

## 4.3 `uniform` 변수와 DSA `glProgramUniform*`

`uniform`은 CPU(C++ 코드)에서 GPU(셰이더)로 전달하는 **드로우 콜 동안 일정하게 유지되는 전역 상수**입니다. 시간(`uTime`), 색상 배율(`uTint`), 변환 행렬(`uModel`, `uView`, `uProjection`) 등이 대표적인 예입니다.

```glsl
#version 460 core

layout (location = 0) in vec3 vColor;
layout (location = 0) out vec4 FragColor;

uniform float uTime;
uniform vec3 uTint;

void main() {
    float pulse = 0.5 + 0.5 * sin(uTime * 2.0);
    FragColor = vec4(vColor * uTint * (0.4 + 0.6 * pulse), 1.0);
}
```

### 전통적 `glUniform*` vs DSA `glProgramUniform*`

전통적인 `glUniform1f(loc, val)` 함수는 **현재 `glUseProgram`으로 바인딩된 프로그램**에만 값을 씁니다. 따라서 다른 프로그램이 활성화되어 있으면 엉뚱한 셰이더에 값을 쓰거나 오류가 납니다.

반면 OpenGL 4.1+ / 4.6 DSA 스타일의 **`glProgramUniform*`** 함수는 프로그램 핸들을 첫 번째 인자로 직접 받으므로, **바인딩 없이도 안전하게 uniform을 갱신**할 수 있습니다.

```cpp
// 전통적 방식: 반드시 glUseProgram(program)이 먼저 호출되어 있어야 함
glUseProgram(program);
glUniform1f(timeLoc, elapsedSeconds);

// 현대적 DSA 스타일: 어떤 프로그램이 바인딩되어 있든 상관없이 직접 갱신!
glProgramUniform1f(program, timeLoc, elapsedSeconds);
```

### GLSL 460의 명시적 Uniform Location

OpenGL 4.3 / GLSL 460에서는 `uniform`에도 `layout (location = N)`을 직접 적을 수 있습니다.

```glsl
layout (location = 0) uniform float uTime;
layout (location = 1) uniform vec3 uTint;
```

이렇게 적지 않더라도, C++의 `Shader` 클래스 내부에 `std::unordered_map<std::string, GLint>` 캐시를 두면 매 프레임 느린 문자열 검색(`glGetUniformLocation`)을 반복하지 않고 빠르게 위치를 조회할 수 있습니다.

> **참고 (사용되지 않는 Uniform 최적화)**: GLSL 컴파일러는 셰이더 코드에서 최종 출력(`gl_Position`, `FragColor`)에 아무런 영향을 주지 않는 `uniform`을 자동으로 제거(Dead-code Elimination)합니다. 이때 `glGetUniformLocation`은 **`-1`**을 반환합니다. 오류는 아니지만, `uniform` 이름이 오타인지 컴파일러 최적화로 제거된 것인지 빠르게 파악할 수 있도록 경고 로그를 한 번만 출력하면 디버깅에 큰 도움이 됩니다.

## 4.4 C++20 `Shader` RAII 래퍼 클래스 구현

이제 실전 프로젝트에서 책 끝까지 재사용할 `Shader` 클래스를 작성해 봅시다. 설계 목표는 다음과 같습니다.

1. `std::filesystem::path`로 정점/프래그먼트 셰이더 파일을 안전하게 읽습니다.
2. 컴파일 및 링크 실패 시 어느 파일/단계에서 오류가 났는지 로그를 출력하고 `std::runtime_error`로 명확히 알립니다.
3. RAII로 `glDeleteProgram`을 자동 호출하며, 복사는 금지하고 이동(Move)만 허용합니다.
4. `glProgramUniform*`를 사용해 프로그램 바인딩 상태와 무관하게 uniform을 설정합니다.
5. `glGetUniformLocation` 결과를 캐싱해 반복 호출 비용을 없앱니다.

### 헤더 파일 (`src/Shader.hpp`)

```cpp
#pragma once

#include <glad/gl.h>

#include <filesystem>
#include <string>
#include <string_view>
#include <unordered_map>

class Shader {
public:
    Shader(const std::filesystem::path& vertexPath,
           const std::filesystem::path& fragmentPath);
    ~Shader();

    Shader(const Shader&) = delete;
    Shader& operator=(const Shader&) = delete;

    Shader(Shader&& other) noexcept;
    Shader& operator=(Shader&& other) noexcept;

    void bind() const noexcept;
    [[nodiscard]] GLuint id() const noexcept { return program_; }

    // OpenGL 4.6 DSA 스타일: 현재 바인딩과 무관하게 값 설정 가능
    void setInt(std::string_view name, int value) const;
    void setFloat(std::string_view name, float value) const;
    void setBool(std::string_view name, bool value) const;
    void setVec2(std::string_view name, float x, float y) const;
    void setVec3(std::string_view name, float x, float y, float z) const;
    void setVec4(std::string_view name, float x, float y, float z, float w) const;
    void setMat4(std::string_view name, const float* valuePtr, bool transpose = false) const;

private:
    static std::string readFile(const std::filesystem::path& path);
    static GLuint compileStage(GLenum stage,
                               const std::string& source,
                               const std::filesystem::path& path);
    GLint getUniformLocation(std::string_view name) const;

    GLuint program_ = 0;
    mutable std::unordered_map<std::string, GLint> uniformCache_;
};
```

### 구현 파일 (`src/Shader.cpp`)

```cpp
#include "Shader.hpp"

#include <fstream>
#include <iostream>
#include <sstream>
#include <stdexcept>
#include <utility>

namespace {

std::string_view stageName(GLenum stage) {
    switch (stage) {
        case GL_VERTEX_SHADER:   return "VERTEX";
        case GL_FRAGMENT_SHADER: return "FRAGMENT";
        case GL_GEOMETRY_SHADER: return "GEOMETRY";
        case GL_COMPUTE_SHADER:  return "COMPUTE";
        default:                 return "UNKNOWN";
    }
}

} // namespace

Shader::Shader(const std::filesystem::path& vertexPath,
               const std::filesystem::path& fragmentPath) {
    const std::string vertexCode = readFile(vertexPath);
    const std::string fragmentCode = readFile(fragmentPath);

    const GLuint vs = compileStage(GL_VERTEX_SHADER, vertexCode, vertexPath);
    GLuint fs = 0;
    try {
        fs = compileStage(GL_FRAGMENT_SHADER, fragmentCode, fragmentPath);
    } catch (...) {
        glDeleteShader(vs);
        throw;
    }

    program_ = glCreateProgram();
    glAttachShader(program_, vs);
    glAttachShader(program_, fs);
    glLinkProgram(program_);

    glDetachShader(program_, vs);
    glDetachShader(program_, fs);
    glDeleteShader(vs);
    glDeleteShader(fs);

    GLint success = GL_FALSE;
    glGetProgramiv(program_, GL_LINK_STATUS, &success);
    if (success == GL_FALSE) {
        GLint logLen = 0;
        glGetProgramiv(program_, GL_INFO_LOG_LENGTH, &logLen);
        std::string infoLog(static_cast<std::size_t>(logLen), '\0');
        glGetProgramInfoLog(program_, logLen, nullptr, infoLog.data());

        glDeleteProgram(program_);
        program_ = 0;

        throw std::runtime_error(
            "[Shader Link Error] " + vertexPath.string() + " + " +
            fragmentPath.string() + "\n" + infoLog);
    }
}

Shader::~Shader() {
    if (program_ != 0) {
        glDeleteProgram(program_);
    }
}

Shader::Shader(Shader&& other) noexcept
    : program_(std::exchange(other.program_, 0)),
      uniformCache_(std::move(other.uniformCache_)) {}

Shader& Shader::operator=(Shader&& other) noexcept {
    if (this != &other) {
        if (program_ != 0) {
            glDeleteProgram(program_);
        }
        program_ = std::exchange(other.program_, 0);
        uniformCache_ = std::move(other.uniformCache_);
    }
    return *this;
}

void Shader::bind() const noexcept {
    glUseProgram(program_);
}

std::string Shader::readFile(const std::filesystem::path& path) {
    std::ifstream file(path, std::ios::in | std::ios::binary);
    if (!file.is_open()) {
        throw std::runtime_error("셰이더 파일을 열 수 없습니다: " + path.string());
    }
    std::ostringstream buffer;
    buffer << file.rdbuf();
    return buffer.str();
}

GLuint Shader::compileStage(GLenum stage,
                            const std::string& source,
                            const std::filesystem::path& path) {
    const GLuint shader = glCreateShader(stage);
    const char* srcPtr = source.c_str();
    glShaderSource(shader, 1, &srcPtr, nullptr);
    glCompileShader(shader);

    GLint success = GL_FALSE;
    glGetShaderiv(shader, GL_COMPILE_STATUS, &success);
    if (success == GL_FALSE) {
        GLint logLen = 0;
        glGetShaderiv(shader, GL_INFO_LOG_LENGTH, &logLen);
        std::string infoLog(static_cast<std::size_t>(logLen), '\0');
        glGetShaderInfoLog(shader, logLen, nullptr, infoLog.data());

        glDeleteShader(shader);
        throw std::runtime_error(
            std::string("[Shader Compile Error][") + std::string(stageName(stage)) + "] " +
            path.string() + "\n" + infoLog);
    }
    return shader;
}

GLint Shader::getUniformLocation(std::string_view name) const {
    const std::string key(name);
    if (auto it = uniformCache_.find(key); it != uniformCache_.end()) {
        return it->second;
    }

    const GLint location = glGetUniformLocation(program_, key.c_str());
    if (location == -1) {
        std::cerr << "[Shader Warning] uniform '" << name
                  << "'을(를) 찾을 수 없거나 최적화로 제거되었습니다.\n";
    }
    uniformCache_.emplace(key, location);
    return location;
}

void Shader::setInt(std::string_view name, int value) const {
    glProgramUniform1i(program_, getUniformLocation(name), value);
}

void Shader::setFloat(std::string_view name, float value) const {
    glProgramUniform1f(program_, getUniformLocation(name), value);
}

void Shader::setBool(std::string_view name, bool value) const {
    glProgramUniform1i(program_, getUniformLocation(name), value ? 1 : 0);
}

void Shader::setVec2(std::string_view name, float x, float y) const {
    glProgramUniform2f(program_, getUniformLocation(name), x, y);
}

void Shader::setVec3(std::string_view name, float x, float y, float z) const {
    glProgramUniform3f(program_, getUniformLocation(name), x, y, z);
}

void Shader::setVec4(std::string_view name, float x, float y, float z, float w) const {
    glProgramUniform4f(program_, getUniformLocation(name), x, y, z, w);
}

void Shader::setMat4(std::string_view name, const float* valuePtr, bool transpose) const {
    glProgramUniformMatrix4fv(
        program_, getUniformLocation(name), 1, transpose ? GL_TRUE : GL_FALSE, valuePtr);
}
```

`CMakeLists.txt`의 `add_executable` 목록에 `src/Shader.cpp`를 추가하고, 빌드 디렉터리에서도 `shaders/` 폴더를 쉽게 찾을 수 있도록 셰이더 복사 커맨드(또는 작업 디렉터리 설정)를 함께 구성해 두면 편리합니다.

```cmake
add_executable(${PROJECT_NAME}
    src/main.cpp
    src/Shader.cpp
)

# 실행 파일 옆으로 shaders 폴더를 자동 복사
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_SOURCE_DIR}/shaders"
        "$<TARGET_FILE_DIR:${PROJECT_NAME}>/shaders"
)
```

> **참고**: `glProgramUniform*` 함수에 `location = -1`을 넘겨도 OpenGL 사양상 오류 없이 조용히 무시됩니다. 덕분에 개발 중 셰이더 일부를 주석 처리해도 프로그램이 죽지 않고 경고 로그만 한 번 출력됩니다.

## 4.5 실전 예제: 시간에 따라 움직이고 색이 변하는 사각형

이제 셰이더 파일을 외부로 분리해 애니메이션을 넣어 봅시다.

### `shaders/animated.vert`

```glsl
#version 460 core

layout (location = 0) in vec3 aPos;
layout (location = 1) in vec3 aColor;

layout (location = 0) out vec3 vColor;

uniform float uTime;

void main() {
    vec2 offset = vec2(cos(uTime) * 0.25, sin(uTime * 1.5) * 0.15);
    gl_Position = vec4(aPos.xy + offset, aPos.z, 1.0);
    vColor = aColor;
}
```

### `shaders/animated.frag`

```glsl
#version 460 core

layout (location = 0) in vec3 vColor;
layout (location = 0) out vec4 FragColor;

uniform float uTime;
uniform vec3 uTint;

void main() {
    float wave = 0.5 + 0.5 * sin(uTime * 3.0);
    vec3 finalColor = mix(vColor, vColor * uTint, wave);
    FragColor = vec4(finalColor, 1.0);
}
```

### 렌더 루프에서 `Shader` 사용하기

```cpp
Shader shader("shaders/animated.vert", "shaders/animated.frag");
shader.setVec3("uTint", 0.3f, 0.9f, 1.0f); // 바인딩 전에도 DSA로 안전하게 설정 가능!

while (glfwWindowShouldClose(window) == GLFW_FALSE) {
    processInput(window);

    const float time = static_cast<float>(glfwGetTime());
    shader.setFloat("uTime", time);

    glClearColor(0.08f, 0.12f, 0.18f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT);

    shader.bind();
    glBindVertexArray(vao);
    glDrawElements(GL_TRIANGLES, static_cast<GLsizei>(kQuadIndices.size()), GL_UNSIGNED_INT, nullptr);

    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

## 4.6 자주 겪는 GLSL 컴파일/링크 오류와 진단 팁

셰이더 컴파일 로그는 GPU 벤더(NVIDIA, AMD, Intel)마다 문구가 조금 다르지만, 보통 오류 줄 번호를 정확히 알려 줍니다.

| 증상 / 오류 메시지 | 흔한 원인 | 해결 방법 |
| --- | --- | --- |
| `version '460' is not supported` | 구형 드라이버 또는 macOS 환경 | 드라이버 업데이트 또는 OpenGL 요청 버전 확인 |
| `syntax error, unexpected ...` | 세미콜론(`;`) 누락, 자료형 불일치 | 로그에 찍힌 줄 번호의 **바로 윗줄**부터 점검 |
| `cannot convert from 'const int' to 'float'` | GLSL은 암묵적 변환이 엄격함 (`1` 대신 `1.0`) | `float` 리터럴에 항상 `.0` 표기 (`0.0`, `1.0`) |
| 링크 오류: `Output ... not written` / `location mismatch` | 정점 셰이더 `out`과 프래그먼트 셰이더 `in`의 `location` 또는 타입 불일치 | 양쪽의 `layout(location = N)`과 타입을 정확히 일치시킴 |
| `uniform` 값을 바꿨는데 화면이 안 변함 | 변수명 오타 또는 `std::cerr`의 경고 메시지 놓침 | 콘솔의 `[Shader Warning]` 확인 |

> **참고 (런타임 셰이더 핫 리로드)**: 이 장의 `Shader` 클래스에 `reload()` 메서드를 추가해, 키보드 `F5`를 누르면 `.vert`/`.frag` 파일을 다시 읽고 컴파일·링크에 성공했을 때만 `program_`을 교체(실패 시 기존 셰이더 유지)하도록 확장하면 개발 생산성이 크게 올라갑니다.

## 요약

- **GLSL 460**은 `#version 460 core`로 시작하며, 벡터(`vec2`/`vec3`/`vec4`), 행렬(`mat2`/`mat3`/`mat4`), 스위즐링(`.xyzw`, `.rgba`)과 풍부한 내장 수학 함수를 제공합니다.
- 스테이지 간 데이터 전달은 `in`/`out`에 명시적 `layout(location = N)`을 지정해 인터페이스 불일치를 예방합니다.
- `uniform` 갱신 시 `glProgramUniform*`(DSA 스타일)을 사용하면 현재 어떤 프로그램이 바인딩되어 있는지 신경 쓰지 않고 안전하게 값을 쓸 수 있습니다.
- C++20 **`Shader` RAII 클래스**는 파일 로딩, 컴파일/링크 오류 진단, 이동 전용 수명 관리, uniform 위치 캐싱을 하나로 캡슐화합니다.
- GLSL은 `int`와 `float`의 암묵적 변환을 허용하지 않으므로 실수 리터럴에는 항상 `.0`을 붙이는 습관이 중요합니다.

## 연습문제

1. `Shader` 클래스에 `reload()` 메서드를 추가해 보세요. 새 파일의 컴파일/링크에 실패하더라도 기존 `program_`이 깨지지 않고 유지되어야 합니다. (`std::swap` 또는 임시 `Shader` 객체 생성 활용)
2. `shaders/animated.vert`를 수정해 사각형이 시간에 따라 2D 평면에서 회전(`cos`, `sin` 회전 행렬 직접 구성)하도록 만들어 보세요.
3. 프래그먼트 셰이더에 `uniform float uBrightness;`를 추가하고, 키보드 위/아래 화살표 키로 밝기를 조절할 수 있도록 C++ 코드를 확장해 보세요.
4. `glUniform*` 대신 `glProgramUniform*`을 사용할 때의 장점을 설명하고, `glGetUniformLocation` 결과를 캐싱하는 이유를 서술하세요.
5. 정점 셰이더에서 `vColor`를 출력할 때 `flat out vec3 vColor;`로 바꾸고, 프래그먼트 셰이더도 `flat in vec3 vColor;`로 바꾸면 삼각형/사각형의 색상이 어떻게 달라지는지 실행 결과와 이유를 설명하세요.

---

📖 [◀ 이전: 3장. 그래픽스 파이프라인과 첫 삼각형](ch03-그래픽스파이프라인과첫삼각형.md) | [목차](00-목차.md) | [다음: 5장. 정점 속성과 인덱스 버퍼 심화 ▶](ch05-정점속성과인덱스버퍼심화.md)
