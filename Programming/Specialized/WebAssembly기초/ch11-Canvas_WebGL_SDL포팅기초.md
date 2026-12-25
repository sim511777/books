# 11장. Canvas · WebGL · SDL 포팅 기초

[◀ 이전: Embind와 C/C++ 메모리 관리](ch10-Embind와C_Cpp메모리관리.md) | [📖 목차](00-목차.md) | [다음: Web Worker와 멀티스레딩 · SharedArrayBuffer ▶](ch12-WebWorker와멀티스레딩_SharedArrayBuffer.md)

---

그래픽스, 게임, 데이터 시각화, CAD 뷰어 같은 애플리케이션은 WebAssembly가 가장 빛나는 영역입니다. Emscripten은 브라우저의 **Canvas 2D**, **WebGL 2.0(OpenGL ES 3.0)**, 그리고 **SDL2** 같은 크로스플랫폼 라이브러리를 직접 연결할 수 있는 풍부한 런타임을 제공합니다.

이 장에서는 세 가지 렌더링 경로의 특징을 비교하고, 실시간 픽셀 버퍼 출력(Canvas 2D), 하드웨어 가속 삼각형 렌더링(WebGL 2.0 / GLES3), 그리고 기존 데스크톱 SDL2 앱의 웹 포팅 핵심 원칙인 **`emscripten_set_main_loop`** 패턴을 직접 구현해 봅니다.

---

## 1. 브라우저 그래픽스 렌더링 경로 비교

| 경로 | 장점 | 한계 | 적합한 프로젝트 |
| --- | --- | --- | --- |
| **Canvas 2D (`ImageData`)** | 구현이 매우 단순, 2D 픽셀 필터·소프트웨어 렌더러에 직관적 | CPU 기반 픽셀 복사 비용(`putImageData`) | 이미지 에디터, 소프트웨어 래스터라이저 |
| **WebGL 2.0 / OpenGL ES 3.0** | GPU 하드웨어 가속, 셰이더 파이프라인 직접 제어 | 보일러플레이트 코드 많음, GLSL ES 제약 | 3D 뷰어, 과학 시각화, 커스텀 엔진 |
| **SDL2 포트** | 기존 C/C++ 데스크톱 코드 최소 수정으로 포팅 가능 | 바이너리 크기 증가, 브라우저 특화 UI 연동 별도 필요 | 레거시 게임, 에뮬레이터, 크로스플랫폼 앱 |

```mermaid
flowchart LR
    A["C++ 렌더링 로직"] --> B["Canvas 2D<br/>HEAPU8 → ImageData"]
    A --> C["OpenGL ES 3.0<br/>→ WebGL 2.0 변환"]
    A --> D["SDL2<br/>이벤트/렌더러 추상화"]
    B --> E["브라우저 requestAnimationFrame"]
    C --> E
    D --> E
    E --> F["HTML &lt;canvas&gt; 화면 출력"]
```

---

## 2. Canvas 2D 픽셀 버퍼 직접 렌더링

가장 먼저 이해하기 쉬운 방식은 C++ 선형 메모리에 RGBA 픽셀 배열을 채운 뒤, JavaScript가 이를 `Uint8ClampedArray` 뷰로 감싸 `ctx.putImageData()`로 화면에 그리는 것입니다.

### `plasma.cpp`

```cpp
#include <emscripten/emscripten.h>
#include <cmath>
#include <cstdint>
#include <vector>

class PlasmaRenderer {
public:
    PlasmaRenderer(int w, int h)
        : width_(w), height_(h), buffer_(static_cast<size_t>(w) * h * 4, 255) {}

    void render(float time_sec) {
        for (int y = 0; y < height_; ++y) {
            float fy = static_cast<float>(y) / height_;
            for (int x = 0; x < width_; ++x) {
                float fx = static_cast<float>(x) / width_;
                float v = std::sin(fx * 10.0f + time_sec)
                        + std::sin(fy * 10.0f + time_sec * 1.3f)
                        + std::sin((fx + fy) * 8.0f - time_sec);
                float norm = (v + 3.0f) / 6.0f;

                size_t idx = (static_cast<size_t>(y) * width_ + x) * 4;
                buffer_[idx + 0] = static_cast<uint8_t>(std::sin(norm * 6.2831f) * 127.0f + 128.0f);
                buffer_[idx + 1] = static_cast<uint8_t>(std::sin(norm * 6.2831f + 2.094f) * 127.0f + 128.0f);
                buffer_[idx + 2] = static_cast<uint8_t>(std::sin(norm * 6.2831f + 4.188f) * 127.0f + 128.0f);
                buffer_[idx + 3] = 255;
            }
        }
    }

    uint8_t* data() { return buffer_.data(); }

private:
    int width_;
    int height_;
    std::vector<uint8_t> buffer_;
};

static PlasmaRenderer g_renderer(320, 240);

extern "C" {

EMSCRIPTEN_KEEPALIVE
void render_frame(float time_sec) {
    g_renderer.render(time_sec);
}

EMSCRIPTEN_KEEPALIVE
uint8_t* get_framebuffer() {
    return g_renderer.data();
}

} // extern "C"
```

```bash
em++ plasma.cpp -std=c++20 -O3 --no-entry \
  -sMODULARIZE=1 -sEXPORT_ES6=1 \
  -sEXPORTED_FUNCTIONS='["_render_frame","_get_framebuffer"]' \
  -sEXPORTED_RUNTIME_METHODS='["HEAPU8"]' \
  -sFILESYSTEM=0 \
  -o dist/plasma.js
```

### JavaScript `requestAnimationFrame` 루프

```javascript
import createPlasmaModule from "./dist/plasma.js";

async function start() {
  const Module = await createPlasmaModule();
  const canvas = document.getElementById("screen");
  const ctx = canvas.getContext("2d");
  const width = 320;
  const height = 240;
  canvas.width = width;
  canvas.height = height;

  const byteLen = width * height * 4;

  function tick(nowMs) {
    Module._render_frame(nowMs * 0.001);

    // memory.grow()에 안전하도록 매 프레임 또는 필요 시 뷰 획득
    const ptr = Module._get_framebuffer();
    const clamped = new Uint8ClampedArray(Module.HEAPU8.buffer, ptr, byteLen);
    const imgData = new ImageData(clamped, width, height);
    ctx.putImageData(imgData, 0, 0);

    requestAnimationFrame(tick);
  }

  requestAnimationFrame(tick);
}

start();
```

---

## 3. OpenGL ES 3.0 → WebGL 2.0 직접 렌더링

Emscripten의 `<emscripten/html5.h>`와 `<GLES3/gl3.h>`를 사용하면 HTML `<canvas>`에 직접 WebGL 2.0 컨텍스트를 생성하고 OpenGL ES 3.0 셰이더를 실행할 수 있습니다.

```cpp
#include <emscripten/emscripten.h>
#include <emscripten/html5.h>
#include <GLES3/gl3.h>
#include <iostream>

static GLuint g_program = 0;
static GLuint g_vao = 0;

static const char* VERT_SRC = R"(#version 300 es
layout(location = 0) in vec2 aPos;
layout(location = 1) in vec3 aColor;
out vec3 vColor;
void main() {
    vColor = aColor;
    gl_Position = vec4(aPos, 0.0, 1.0);
}
)";

static const char* FRAG_SRC = R"(#version 300 es
precision mediump float;
in vec3 vColor;
out vec4 FragColor;
void main() {
    FragColor = vec4(vColor, 1.0);
}
)";

GLuint compile_shader(GLenum type, const char* src) {
    GLuint s = glCreateShader(type);
    glShaderSource(s, 1, &src, nullptr);
    glCompileShader(s);
    GLint ok = 0;
    glGetShaderiv(s, GL_COMPILE_STATUS, &ok);
    if (!ok) {
        char log[512];
        glGetShaderInfoLog(s, sizeof(log), nullptr, log);
        std::cerr << "셰이더 컴파일 오류: " << log << std::endl;
    }
    return s;
}

void main_loop() {
    glClearColor(0.08f, 0.09f, 0.14f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT);
    glUseProgram(g_program);
    glBindVertexArray(g_vao);
    glDrawArrays(GL_TRIANGLES, 0, 3);
}

int main() {
    EmscriptenWebGLContextAttributes attrs;
    emscripten_webgl_init_context_attributes(&attrs);
    attrs.majorVersion = 2;
    attrs.minorVersion = 0;

    EMSCRIPTEN_WEBGL_CONTEXT_HANDLE ctx = emscripten_webgl_create_context("#canvas", &attrs);
    if (ctx <= 0) {
        std::cerr << "WebGL 2.0 컨텍스트 생성 실패!" << std::endl;
        return 1;
    }
    emscripten_webgl_make_context_current(ctx);

    GLuint vs = compile_shader(GL_VERTEX_SHADER, VERT_SRC);
    GLuint fs = compile_shader(GL_FRAGMENT_SHADER, FRAG_SRC);
    g_program = glCreateProgram();
    glAttachShader(g_program, vs);
    glAttachShader(g_program, fs);
    glLinkProgram(g_program);

    const float vertices[] = {
         0.0f,  0.65f,  1.0f, 0.3f, 0.4f,
        -0.6f, -0.5f,   0.2f, 0.9f, 0.5f,
         0.6f, -0.5f,   0.3f, 0.5f, 1.0f,
    };

    GLuint vbo = 0;
    glGenVertexArrays(1, &g_vao);
    glBindVertexArray(g_vao);
    glGenBuffers(1, &vbo);
    glBindBuffer(GL_ARRAY_BUFFER, vbo);
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

    glVertexAttribPointer(0, 2, GL_FLOAT, GL_FALSE, 5 * sizeof(float), (void*)0);
    glEnableVertexAttribArray(0);
    glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 5 * sizeof(float), (void*)(2 * sizeof(float)));
    glEnableVertexAttribArray(1);

    // 0: 브라우저 requestAnimationFrame 주기에 맞춤, 1: 무한 루프 시뮬레이션
    emscripten_set_main_loop(main_loop, 0, 1);
    return 0;
}
```

컴파일 명령어 (`-sUSE_WEBGL2=1` 또는 `-sMAX_WEBGL_VERSION=2`):

```bash
em++ webgl_triangle.cpp -std=c++20 -O2 \
  -sMIN_WEBGL_VERSION=2 -sMAX_WEBGL_VERSION=2 \
  -o webgl_triangle.html
```

> [!IMPORTANT]
> WebGL 2.0 프래그먼트 셰이더(`#version 300 es`)에서는 **`precision mediump float;`**(또는 `highp float`) 선언이 필수입니다. 데스크톱 OpenGL에서는 생략해도 동작하지만 브라우저에서는 컴파일 오류가 발생합니다.

---

## 4. SDL2 애플리케이션 포팅 핵심

기존 데스크톱 게임이나 그래픽 앱의 가장 흔한 구조는 다음과 같은 동기 무한 루프입니다.

```cpp
// ❌ 브라우저에서는 메인 스레드가 영원히 멈춤!
while (running) {
    process_events();
    update();
    render();
}
```

웹 브라우저에서는 `main()`이 이벤트 루프로 제어권을 돌려주지 않으면 화면이 한 번도 갱신되지 않고 "페이지가 응답하지 않음" 경고가 뜹니다. 따라서 **한 프레임만 실행하는 콜백 함수로 분리하고 `emscripten_set_main_loop_arg`에 등록**해야 합니다.

### 포팅된 SDL2 예제 (`sdl_demo.cpp`)

```cpp
#include <SDL.h>
#include <emscripten/emscripten.h>

struct AppState {
    SDL_Window* window = nullptr;
    SDL_Renderer* renderer = nullptr;
    float x = 100.0f;
    float vx = 2.5f;
    bool running = true;
};

void frame_step(void* arg) {
    AppState* app = static_cast<AppState*>(arg);
    SDL_Event e;
    while (SDL_PollEvent(&e)) {
        if (e.type == SDL_QUIT) {
            app->running = false;
            emscripten_cancel_main_loop();
            return;
        }
        if (e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_SPACE) {
            app->vx = -app->vx; // 스페이스바로 이동 방향 반전
        }
    }

    app->x += app->vx;
    if (app->x < 0 || app->x > 590) {
        app->vx = -app->vx;
    }

    SDL_SetRenderDrawColor(app->renderer, 20, 24, 38, 255);
    SDL_RenderClear(app->renderer);

    SDL_Rect box{static_cast<int>(app->x), 175, 50, 50};
    SDL_SetRenderDrawColor(app->renderer, 86, 180, 233, 255);
    SDL_RenderFillRect(app->renderer, &box);

    SDL_RenderPresent(app->renderer);
}

int main() {
    SDL_Init(SDL_INIT_VIDEO);
    static AppState app;
    SDL_CreateWindowAndRenderer(640, 400, 0, &app.window, &app.renderer);

#ifdef __EMSCRIPTEN__
    emscripten_set_main_loop_arg(frame_step, &app, 0, 1);
#else
    while (app.running) {
        frame_step(&app);
        SDL_Delay(16);
    }
    SDL_DestroyRenderer(app.renderer);
    SDL_DestroyWindow(app.window);
    SDL_Quit();
#endif
    return 0;
}
```

### 컴파일 명령어

```bash
# Emscripten 내장 SDL2 포트 자동 다운로드 및 링크
em++ sdl_demo.cpp -std=c++20 -O2 -sUSE_SDL=2 -o sdl_demo.html
```

이미지(`SDL2_image`)나 폰트(`SDL2_ttf`), 오디오(`SDL2_mixer`)가 필요하면 `-sUSE_SDL_IMAGE=2 -sSDL2_IMAGE_FORMATS='["png"]'`, `-sUSE_SDL_TTF=2`, `-sUSE_SDL_MIXER=2` 옵션을 함께 추가하고 `--preload-file assets@/assets`로 리소스를 번들링합니다.

### `#ifdef __EMSCRIPTEN__`을 수정할 수 없을 때: Asyncify

레거시 코드베이스가 너무 커서 `while (running)` 루프를 당장 리팩터링하기 어렵다면, Emscripten의 **Asyncify**(`-sASYNCIFY`)를 사용해 `emscripten_sleep(16)` 호출 지점에서 Wasm 스택을 일시 저장하고 브라우저에 제어권을 양보할 수 있습니다.

> [!WARNING]
> `-sASYNCIFY`는 편리하지만 모든 호출 스택 저장/복원 코드를 계측하므로 **바이너리 크기가 20~50% 이상 커지고 실행 속도가 저하**될 수 있습니다. 가능한 경우 `emscripten_set_main_loop_arg`로 루프를 분리하는 것이 정석입니다.

---

## 5. HiDPI 대응과 베스트 프랙티스

레티나 디스플레이(`window.devicePixelRatio > 1`)에서 선명한 화면을 유지하려면 CSS 크기와 캔버스의 실제 픽셀 버퍼 크기를 구분해 설정해야 합니다.

```cpp
double dpr = emscripten_get_device_pixel_ratio();
double css_w = 0.0, css_h = 0.0;
emscripten_get_element_css_size("#canvas", &css_w, &css_h);

int fb_w = static_cast<int>(css_w * dpr);
int fb_h = static_cast<int>(css_h * dpr);
emscripten_set_canvas_element_size("#canvas", fb_w, fb_h);
glViewport(0, 0, fb_w, fb_h);
```

### 흔한 함정 체크리스트

1. **프레임 루프 안의 `new`/`malloc` 반복**: 60FPS에서 매 프레임 힙 할당을 반복하면 단편화와 지연 스파이크가 생깁니다. 프레임 버퍼, VBO, 셰이더 프로그램은 초기화 단계에서 한 번만 할당해 재사용하세요.
2. **메인 루프의 `simulate_infinite_loop = 1`**: `emscripten_set_main_loop(fn, 0, 1)`에서 마지막 인자가 `1`이면 `main()`의 스택 프레임을 벗어나지 않고 JS 예외로 실행을 중단시킵니다. 지역 변수를 콜백 인자로 넘길 때 `static` 또는 힙 할당을 사용해야 안전합니다.
3. **WebGL 컨텍스트 유실(`webglcontextlost`)**: 모바일 브라우저나 탭 전환 시 GPU 컨텍스트가 유실될 수 있으므로 `emscripten_set_webglcontextlost_callback`으로 복구 로직을 준비하는 것이 좋습니다.
4. **SDL2 키보드/오디오 정책**: 브라우저는 사용자의 첫 클릭/키 입력 전까지 오디오 재생을 차단하므로, 오디오 초기화는 첫 사용자 제스처 핸들러 내부에서 수행하세요.

---

## 요약

- 브라우저 그래픽스 포팅은 요구 사항에 따라 **Canvas 2D(`ImageData`)**, **WebGL 2.0(OpenGL ES 3.0)**, **SDL2 포트** 중 선택할 수 있습니다.
- Canvas 2D는 `HEAPU8.buffer`를 `Uint8ClampedArray`로 감싸 `putImageData()`로 출력합니다.
- WebGL 2.0 셰이더는 `#version 300 es`와 `precision mediump float;` 선언이 필수입니다.
- 데스크톱의 `while (running)` 루프는 브라우저를 멈추게 하므로 `emscripten_set_main_loop_arg`로 프레임 콜백을 분리해야 합니다.
- 선명한 화면을 위해 `emscripten_get_device_pixel_ratio()`를 반영해 캔버스 내부 해상도를 설정하세요.

---

## 연습문제

1. `plasma.cpp`의 해상도를 640×480으로 늘리고, FPS를 콘솔이나 HTML 요소에 표시해 성능을 측정해 보세요.
2. WebGL 2.0 삼각형 예제에 `uniform float uTime;`을 추가해 매 프레임 회전하는 삼각형을 렌더링해 보세요.
3. SDL2 데모에서 마우스 클릭 위치로 사각형이 이동하도록 `SDL_MOUSEBUTTONDOWN` 이벤트를 처리해 보세요.
4. 창 크기 변경 이벤트(`emscripten_set_resize_callback`)를 등록해 브라우저 리사이즈 시 HiDPI 캔버스 크기와 `glViewport`가 자동 갱신되도록 구현하세요.

---

[◀ 이전: Embind와 C/C++ 메모리 관리](ch10-Embind와C_Cpp메모리관리.md) | [📖 목차](00-목차.md) | [다음: Web Worker와 멀티스레딩 · SharedArrayBuffer ▶](ch12-WebWorker와멀티스레딩_SharedArrayBuffer.md)
