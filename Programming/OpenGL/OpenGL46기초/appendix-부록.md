# 부록. OpenGL 4.6 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: HDR 미니 3D 씬 뷰어](ch18-실전프로젝트HDR미니3D씬뷰어.md) | [목차](00-목차.md)

---

이 부록은 실전 프로젝트나 디버깅 중에 빠르게 펼쳐 볼 수 있는 **OpenGL 4.6 Core Profile(DSA)** 및 **GLSL 460** 치트시트입니다. 핵심 DSA 함수 대응표, `std140`/`std430` 메모리 정렬 규칙, 자주 겪는 OpenGL 오류 체크리스트를 한눈에 정리했습니다.

---

## A.1 핵심 DSA(Direct State Access) API 치트시트

전통적인 Bind-to-Edit 방식과 OpenGL 4.5+ DSA 방식의 1:1 대응표입니다.

| 작업 | 기존 방식 (Bind-to-Edit) | OpenGL 4.6 DSA 권장 방식 |
|---|---|---|
| 버퍼 생성 | `glGenBuffers` + `glBindBuffer` | `glCreateBuffers(1, &buf)` |
| 불변 버퍼 할당 | `glBufferData` | `glNamedBufferStorage(buf, size, data, flags)` |
| 버퍼 데이터 갱신 | `glBindBuffer` + `glBufferSubData` | `glNamedBufferSubData(buf, offset, size, data)` |
| VAO 생성 | `glGenVertexArrays` + `glBindVertexArray` | `glCreateVertexArrays(1, &vao)` |
| VAO에 VBO 연결 | `glBindBuffer` + `glVertexAttribPointer` | `glVertexArrayVertexBuffer(vao, bind, vbo, off, stride)` |
| VAO 정점 속성 설정 | `glEnableVertexAttribArray` + `glVertexAttribPointer` | `glEnableVertexArrayAttrib` + `glVertexArrayAttribFormat` + `glVertexArrayAttribBinding` |
| 인스턴스 디바이저 | `glVertexAttribDivisor(loc, 1)` | `glVertexArrayBindingDivisor(vao, bind, 1)` |
| VAO에 EBO 연결 | `glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, ebo)` | `glVertexArrayElementBuffer(vao, ebo)` |
| 2D 텍스처 생성 | `glGenTextures` + `glBindTexture` | `glCreateTextures(GL_TEXTURE_2D, 1, &tex)` |
| 텍스처 저장소 할당 | `glTexImage2D` | `glTextureStorage2D(tex, levels, internalFmt, w, h)` |
| 텍스처 픽셀 업로드 | `glTexSubImage2D` | `glTextureSubImage2D(tex, lvl, x, y, w, h, fmt, type, data)` |
| 텍스처 파라미터 | `glTexParameteri` | `glTextureParameteri(tex, pname, val)` |
| 텍스처 유닛 바인딩 | `glActiveTexture` + `glBindTexture` | `glBindTextureUnit(unit, tex)` |
| Mipmap 생성 | `glGenerateMipmap(GL_TEXTURE_2D)` | `glGenerateTextureMipmap(tex)` |
| FBO 생성 및 부착 | `glGenFramebuffers` + `glFramebufferTexture2D` | `glCreateFramebuffers` + `glNamedFramebufferTexture` |
| FBO 상태 검증 | `glCheckFramebufferStatus` | `glCheckNamedFramebufferStatus(fbo, GL_FRAMEBUFFER)` |
| RBO 생성 및 할당 | `glGenRenderbuffers` + `glRenderbufferStorage` | `glCreateRenderbuffers` + `glNamedRenderbufferStorage` |
| 쿼리 객체 생성 | `glGenQueries` | `glCreateQueries(GL_TIME_ELAPSED, count, ids)` |

### 자주 쓰는 `glNamedBufferStorage` 플래그

| 플래그 | 용도 |
|---|---|
| `0` | GPU 전용 정적 버퍼(생성 시 초기 데이터 업로드 후 수정 불가) |
| `GL_DYNAMIC_STORAGE_BIT` | `glNamedBufferSubData`로 CPU에서 주기적 갱신 가능 |
| `GL_MAP_WRITE_BIT \| GL_MAP_PERSISTENT_BIT \| GL_MAP_COHERENT_BIT` | 매핑을 유지한 채 스트리밍 업데이트 |

### 자주 쓰는 텍스처 사이징 내부 포맷 (`glTextureStorage2D`)

| 용도 | 내부 포맷 | 비고 |
|---|---|---|
| 일반 선형 텍스처(노멀/러프니스 등) | `GL_RGBA8` / `GL_RGB8` | 감마 변환 없음 |
| 색상(Albedo/Diffuse) 텍스처 | `GL_SRGB8_ALPHA8` / `GL_SRGB8` | 샘플링 시 자동으로 선형 변환 |
| HDR 렌더 타깃 | `GL_RGBA16F` | 반정밀도 부동소수점(대부분 권장) |
| 고정밀 데이터 버퍼 | `GL_RGBA32F` | 메모리 2배, 연산 정밀도 우선 |
| 깊이 버퍼 / 섀도우 맵 | `GL_DEPTH_COMPONENT24` / `GL_DEPTH_COMPONENT32F` | 섀도우 맵은 `32F` 권장 |
| 깊이+스텐실 RBO | `GL_DEPTH24_STENCIL8` | 스텐실 아웃라인/마스킹용 |

---

## A.2 GLSL 460 핵심 치트시트

### 셰이더 스테이지 및 버전 선언

```glsl
#version 460 core
```

| 한정자 문법 | 용도 |
|---|---|
| `layout(location = N) in ...` | 버텍스 입력 속성 또는 이전 스테이지 출력 수신 |
| `layout(location = N) out ...` | 다음 스테이지 출력 또는 FBO 컬러 어태치먼트 |
| `layout(location = N) uniform ...` | 명시적 유니폼 로케이션(OpenGL 4.3+) |
| `layout(binding = N) uniform sampler2D ...` | 텍스처 유닛 직접 바인딩(OpenGL 4.2+) |
| `layout(std140, binding = N) uniform ...` | UBO(Uniform Buffer Object) |
| `layout(std430, binding = N) buffer ...` | SSBO(Shader Storage Buffer Object) |
| `layout(local_size_x = 256) in;` | 컴퓨트 셰이더 로컬 워크그룹 크기 |

### 핵심 내장 변수

| 변수 | 스테이지 | 설명 |
|---|---|---|
| `gl_Position` | Vertex (출력) | 클립 공간 정점 위치(`vec4`) |
| `gl_VertexID` | Vertex (입력) | 현재 정점 인덱스(풀스크린 삼각형 생성 등에 활용) |
| `gl_InstanceID` | Vertex (입력) | 현재 인스턴스 인덱스(`0`부터 시작) |
| `gl_FragCoord` | Fragment (입력) | 윈도우 공간 픽셀 좌표 `(x, y, z, 1/w)` |
| `gl_FrontFacing` | Fragment (입력) | 앞면인지 여부(`bool`) |
| `gl_GlobalInvocationID` | Compute (입력) | 전체 디스패치에서의 고유 3D 인덱스(`uvec3`) |
| `gl_LocalInvocationID` | Compute (입력) | 워크그룹 내 3D 인덱스(`uvec3`) |

### 자주 쓰는 수학·조명·샘플링 함수

```glsl
dot(a, b)               // 내적 (cosθ 계산)
cross(a, b)             // 외적 (법선/접선 계산)
normalize(v)            // 단위 벡터 (영벡터 주의!)
reflect(-L, N)          // 반사 벡터
mix(a, b, t)            // 선형 보간 (a*(1-t) + b*t)
clamp(x, minV, maxV)    // 범위 제한
smoothstep(e0, e1, x)   // 부드러운 0~1 전환
texture(samp, uv)       // 필터링된 텍스처 샘플링
textureSize(samp, 0)    // 0번 밉맵의 텍스처 해상도(ivec2)
imageLoad / imageStore  // image2D 직접 읽기/쓰기
```

---

## A.3 `std140` / `std430` 메모리 정렬표

`std140`은 UBO에서, `std430`은 SSBO에서 사용합니다. 두 규칙의 가장 큰 차이는 **스칼라/벡터 배열 및 중첩 구조체의 정렬(16바이트 강제 여부)**입니다.

| GLSL 타입 | 크기 (Bytes) | `std140` 기준 정렬 | `std430` 기준 정렬 |
|---|---|---|---|
| `float`, `int`, `uint`, `bool` | 4 | 4 | 4 |
| `vec2`, `ivec2`, `uvec2` | 8 | 8 | 8 |
| `vec3`, `ivec3`, `uvec3` | 12 | **16** | **16** |
| `vec4`, `ivec4`, `uvec4` | 16 | 16 | 16 |
| `mat3` (`vec3` 열 3개) | 48 (패딩 포함) | 열당 **16** (총 48) | 열당 **16** (총 48) |
| `mat4` (`vec4` 열 4개) | 64 | 열당 16 (총 64) | 열당 16 (총 64) |
| `float arr[N]` | `std140`: `16*N` / `std430`: `4*N` | 원소당 **16** | 원소당 **4** |
| `struct` | 최대 멤버 정렬의 배수 | 최소 **16**의 배수 | 최대 멤버 정렬의 배수 |

> **실무 안전 수칙**:
> 1. C++ 구조체에서 `glm::vec3` 바로 뒤에는 반드시 `float _pad;`를 두어 16바이트 경계를 맞춥니다.
> 2. 가능하면 SSBO(`std430`)에서도 `vec3` 대신 **`vec4`**로 패킹해 실수 가능성을 없앱니다.
> 3. 모든 UBO/SSBO 구조체 아래에 `static_assert(sizeof(MyBlock) == 기대크기);`를 추가합니다.

### `std140` C++ / GLSL 대응 예시

```cpp
// C++20
struct alignas(16) PointLight {
    glm::vec3 position;   // offset 0
    float range;          // offset 12 (패딩 겸용)
    glm::vec3 color;      // offset 16
    float intensity;      // offset 28 (패딩 겸용)
};
static_assert(sizeof(PointLight) == 32);
```

```glsl
// GLSL 460 (std140 / std430 동일하게 32바이트)
struct PointLight {
    vec3 position;  // offset 0
    float range;    // offset 12
    vec3 color;     // offset 16
    float intensity;// offset 28
};
```

---

## A.4 `glMemoryBarrier` 비트 빠른 참조

| 비트 플래그 | 이전 쓰기가 다음 용도로 읽힐 때 사용 |
|---|---|
| `GL_SHADER_STORAGE_BARRIER_BIT` | 다른 셰이더에서 SSBO로 읽기/쓰기 |
| `GL_VERTEX_ATTRIB_ARRAY_BARRIER_BIT` | VAO/VBO 정점 속성으로 읽기 |
| `GL_ELEMENT_ARRAY_BARRIER_BIT` | EBO 인덱스 버퍼로 읽기 |
| `GL_TEXTURE_FETCH_BARRIER_BIT` | `sampler*`로 텍스처 샘플링 |
| `GL_SHADER_IMAGE_ACCESS_BARRIER_BIT` | `imageLoad`/`imageStore` 접근 |
| `GL_COMMAND_BARRIER_BIT` | `glDrawElementsIndirect` 명령 버퍼로 읽기 |
| `GL_BUFFER_UPDATE_BARRIER_BIT` | `glNamedBufferSubData` / `glGetBufferSubData` |

---

## A.5 자주 겪는 OpenGL 오류 체크리스트

디버그 콜백(`glDebugMessageCallback`)이나 RenderDoc에서 가장 자주 마주치는 증상과 원인 목록입니다.

### 1. API 오류 코드 (`glGetError`)

| 오류 코드 | 대표적인 원인 |
|---|---|
| `GL_INVALID_ENUM` | 함수가 허용하지 않는 열거형 상수 전달 (예: 잘못된 타깃) |
| `GL_INVALID_VALUE` | 음수 크기, 범위 초과 인덱스, `0` 이하 텍스처 해상도 |
| `GL_INVALID_OPERATION` | VAO/프로그램 미바인딩, 불변 버퍼 크기 재할당 시도, 셰이더/유니폼 타입 불일치 |
| `GL_INVALID_FRAMEBUFFER_OPERATION` | `COMPLETE` 상태가 아닌 FBO에 드로우 호출 (어태치먼트 크기/포맷 불일치) |
| `GL_OUT_OF_MEMORY` | VRAM 고갈 또는 비정상적으로 큰 버퍼/텍스처 크기 전달 |

### 2. 화면이 이상할 때 10초 점검표

- **완전히 검은 화면**: `glClearColor`가 실행되는지 → 셰이더 컴파일/링크 오류 로그 확인 → `glBindVertexArray` / `glUseProgram` 확인 → 카메라 `near`/`far` 및 `MVP` 행렬 확인 → `GL_CULL_FACE` 와인딩 방향 확인.
- **오브젝트가 깨지거나 Z-Fighting 발생**: `GL_DEPTH_TEST` 활성화 여부 → `glClear(GL_DEPTH_BUFFER_BIT)` 호출 여부 → `near` 평면이 지나치게 작지 않은지(`0.001f` 대신 `0.1f` 권장).
- **텍스처가 검게 나옴**: `glTextureStorage2D` mipmap 레벨과 필터 일치 여부(`GL_LINEAR_MIPMAP_LINEAR`를 썼다면 반드시 `glGenerateTextureMipmap` 호출) → `glBindTextureUnit` 슬롯 번호와 GLSL `binding = N` 일치 여부.
- **섀도우 맵이 전부 흰색 또는 줄무늬**: `glViewport`를 섀도우 해상도로 바꾸고 메인 패스에서 원래 창 크기로 복구했는지 → `bias` 및 `glCullFace(GL_FRONT)` 적용 여부 → 직교 투영(`glm::ortho`) 범위가 씬을 덮는지.
- **인스턴싱이 1개만 그려짐**: `glDrawElementsInstanced`의 마지막 인자(`instanceCount`) 확인 → `glVertexArrayBindingDivisor(vao, bind, 1)` 설정 여부 → `mat4` 속성이 연속 4개 `location`을 차지하는지 확인.
- **컴퓨트 셰이더 결과가 반영 안 되거나 깜빡임**: `glDispatchCompute` 직후에 적절한 `glMemoryBarrier(...)`를 호출했는지 → `image2D` 내부 포맷과 `glBindImageTexture` 포맷이 정확히 같은지 확인.

---

📖 [◀ 이전: 18장. 실전 프로젝트: HDR 미니 3D 씬 뷰어](ch18-실전프로젝트HDR미니3D씬뷰어.md) | [목차](00-목차.md)
