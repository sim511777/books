# 16장. 셰이더와 WGSL 기초

[◀ 이전: 15장. 커스텀 플러그인과 모듈 설계](ch15-커스텀플러그인과모듈설계.md) | [📖 목차](00-목차.md) | [다음: 17장. 성능 최적화, WASM과 배포 ▶](ch17-성능최적화_WASM과배포.md)

---

기본 `Sprite`와 `StandardMaterial`만으로도 많은 게임을 만들 수 있지만, 피격 시 흰색으로 번쩍이는 플래시 효과, 물결치는 포털, 디졸브(Dissolve) 소멸 연출, 3D 홀로그램과 림 라이트(Rim Light) 같은 개성 있는 비주얼을 구현하려면 결국 커스텀 셰이더가 필요합니다.

Bevy는 `wgpu` 위에 구축되어 있으며 **WGSL(WebGPU Shading Language)**을 기본 셰이더 언어로 사용합니다. 하나의 WGSL 파일을 작성하면 Windows(DirectX 12/Vulkan), macOS(Metal), Linux(Vulkan), 그리고 웹(WebGPU/WebGL2)까지 **Naga** 컴파일러가 각 플랫폼 백엔드에 맞게 변환해 줍니다.

이 장에서는 Bevy 0.15+ 기준으로 `Material2d`와 `Material`을 정의하고 WGSL 셰이더를 작성·연동하는 전 과정을 실무 예제로 익힙니다.

---

## 16.1 Bevy 셰이더 파이프라인과 WGSL 기본 구조

Bevy의 렌더링 파이프라인에서 커스텀 셰이더는 **CPU 측 머티리얼 데이터(`AsBindGroup`)**와 **GPU 측 WGSL 셰이더 프로그램**의 결합으로 동작합니다.

```mermaid
flowchart LR
    A["Rust Material / Material2d\n(AsBindGroup)"] -->|"Uniform / Texture / Sampler"| B["Bind Group @group(2)"]
    C["Mesh2d / Mesh3d\n정점 버퍼"] --> D["Vertex Shader\n@vertex"]
    B --> D
    B --> E["Fragment Shader\n@fragment"]
    D -->|"VertexOutput"| E
    E --> F["프레임버퍼\n(화면 출력)"]
```

### WGSL 핵심 문법 빠르게 보기

GLSL이나 HLSL에 익숙하다면 WGSL은 훨씬 명시적인 타입 체계를 가진 Rust 친화적 문법처럼 느껴집니다.

| 구분 | GLSL | WGSL | 비고 |
|------|------|------|------|
| 변수 선언 | `float x = 1.0;` | `let x: f32 = 1.0;` / `var y = 0.0;` | `let` 불변, `var` 가변 |
| 벡터 타입 | `vec2`, `vec3`, `vec4` | `vec2<f32>`, `vec3<f32>`, `vec4<f32>` | 축약형 `vec2f`, `vec3f`, `vec4f` 지원 |
| 행렬 타입 | `mat4` | `mat4x4<f32>` | 열 우선(column-major) |
| 함수 선언 | `vec4 fn(vec2 uv)` | `fn my_fn(uv: vec2<f32>) -> vec4<f32>` | Rust와 유사한 반환 표기 |
| 텍스처 샘플 | `texture(tex, uv)` | `textureSample(tex, samp, uv)` | 텍스처와 샘플러 분리 |
| 삼항 연산 | `cond ? a : b` | `select(b, a, cond)` | **주의**: 인수 순서가 `(false, true, cond)` |

> [!TIP]
> WGSL에서 `select(false_val, true_val, condition)`의 인자 순서는 C 계열 삼항 연산자와 **정반대**입니다. 셰이더에서 조건 분기를 작성할 때 가장 흔히 헷갈리는 부분이므로 꼭 기억해 두세요.

### 바인드 그룹 규칙 (`@group`)

Bevy 0.15의 기본 2D/3D 메시 파이프라인은 다음과 같이 바인드 그룹을 예약합니다.

- `@group(0)`: View(카메라 행렬, `globals.time` 등 프레임 전역 데이터)
- `@group(1)`: Mesh(엔티티별 `Transform`, 월드 행렬 등)
- `@group(2)`: **Material(커스텀 `Material2d` / `Material` 바인딩)**

따라서 여러분이 만드는 커스텀 머티리얼의 유니폼·텍스처·샘플러는 대부분 `@group(2) @binding(0)`, `@binding(1)`…에 매핑됩니다.

---

## 16.2 `Material2d`로 2D 커스텀 셰이더 만들기

피격 플래시(Hit Flash)와 시간에 따른 물결 왜곡(Wave)을 동시에 지원하는 2D 커스텀 머티리얼을 만들어 봅시다.

### 1) Rust 측 머티리얼 정의 (`src/shaders.rs`)

Bevy 0.15에서는 `Mesh2d`와 `MeshMaterial2d` 컴포넌트를 조합해 2D 커스텀 머티리얼을 렌더링합니다. `#[derive(Asset, TypePath, AsBindGroup, Debug, Clone)]`을 붙이면 GPU 바인드 그룹 레이아웃과 업로드를 자동으로 생성해 줍니다.

```rust
use bevy::{
    prelude::*,
    reflect::TypePath,
    render::render_resource::{AsBindGroup, ShaderRef},
    sprite::{Material2d, Material2dPlugin, MeshMaterial2d},
};

/// 2D 히트 플래시 & 물결 머티리얼
#[derive(Asset, TypePath, AsBindGroup, Debug, Clone)]
pub struct FlashWaveMaterial {
    /// @group(2) @binding(0)
    #[uniform(0)]
    pub tint: LinearRgba,

    /// @group(2) @binding(1)
    /// x: flash_amount (0.0 ~ 1.0), y: wave_strength, z: wave_freq, w: reserved
    #[uniform(1)]
    pub params: Vec4,

    /// @group(2) @binding(2), @binding(3)
    #[texture(2)]
    #[sampler(3)]
    pub base_texture: Option<Handle<Image>>,
}

impl Material2d for FlashWaveMaterial {
    fn fragment_shader() -> ShaderRef {
        "shaders/flash_wave.wgsl".into()
    }

    fn alpha_mode(&self) -> bevy::sprite::AlphaMode2d {
        bevy::sprite::AlphaMode2d::Blend
    }
}

pub fn setup_2d_shader_demo(
    mut commands: Commands,
    mut meshes: ResMut<Assets<Mesh>>,
    mut materials: ResMut<Assets<FlashWaveMaterial>>,
    asset_server: Res<AssetServer>,
) {
    commands.spawn(Camera2d);

    let texture = asset_server.load("sprites/hero.png");
    let material_handle = materials.add(FlashWaveMaterial {
        tint: LinearRgba::WHITE,
        params: Vec4::new(0.0, 0.03, 18.0, 0.0),
        base_texture: Some(texture),
    });

    commands.spawn((
        Mesh2d(meshes.add(Rectangle::new(220.0, 220.0))),
        MeshMaterial2d(material_handle),
        Transform::from_xyz(0.0, 0.0, 0.0),
        HitFlashTarget { timer: 0.0 },
    ));
}

#[derive(Component)]
pub struct HitFlashTarget {
    pub timer: f32,
}

/// 스페이스바를 누르면 피격 플래시 강도를 높였다가 서서히 복구
pub fn update_hit_flash(
    time: Res<Time>,
    keys: Res<ButtonInput<KeyCode>>,
    mut materials: ResMut<Assets<FlashWaveMaterial>>,
    mut query: Query<(&MeshMaterial2d<FlashWaveMaterial>, &mut HitFlashTarget)>,
) {
    for (mat_handle, mut target) in &mut query {
        if keys.just_pressed(KeyCode::Space) {
            target.timer = 1.0;
        }
        target.timer = (target.timer - time.delta_secs() * 4.0).max(0.0);

        if let Some(mat) = materials.get_mut(&mat_handle.0) {
            mat.params.x = target.timer;
        }
    }
}

pub fn shader_plugin(app: &mut App) {
    app.add_plugins(Material2dPlugin::<FlashWaveMaterial>::default())
        .add_systems(Startup, setup_2d_shader_demo)
        .add_systems(Update, update_hit_flash);
}
```

> [!IMPORTANT]
> **16바이트 정렬(Alignment) 규칙**: WebGL2 및 WGSL 유니폼 버퍼 제약 때문에 `f32` 하나만 단독으로 `#[uniform]`에 넣으면 WebGL2 빌드에서 에러가 발생할 수 있습니다. 여러 스칼라 파라미터는 예제처럼 `Vec4`(16바이트)로 묶어 전달하는 것이 가장 안전합니다.

### 2) WGSL 프래그먼트 셰이더 (`assets/shaders/flash_wave.wgsl`)

`#import` 지시어를 사용하면 Bevy 내장 셰이더 모듈의 구조체(`VertexOutput`, `globals`)를 그대로 재사용할 수 있습니다.

```wgsl
#import bevy_sprite::{
    mesh2d_vertex_output::VertexOutput,
    mesh2d_view_bindings::globals,
}

struct FlashParams {
    flash_amount: f32,
    wave_strength: f32,
    wave_freq: f32,
    _padding: f32,
}

@group(2) @binding(0) var<uniform> tint: vec4<f32>;
@group(2) @binding(1) var<uniform> params: FlashParams;
@group(2) @binding(2) var base_texture: texture_2d<f32>;
@group(2) @binding(3) var base_sampler: sampler;

@fragment
fn fragment(in: VertexOutput) -> @location(0) vec4<f32> {
    // 시간에 따른 수평 물결 UV 왜곡
    let wave = sin(in.uv.y * params.wave_freq + globals.time * 5.0) * params.wave_strength;
    let distorted_uv = vec2<f32>(in.uv.x + wave, in.uv.y);

    let tex_color = textureSample(base_texture, base_sampler, distorted_uv) * tint;

    // 완전 투명 픽셀은 버려 불필요한 알파 블렌딩 방지
    if tex_color.a < 0.01 {
        discard;
    }

    // flash_amount만큼 순백색으로 보간 (알파값 유지)
    let flash_rgb = mix(tex_color.rgb, vec3<f32>(1.0, 1.0, 1.0), params.flash_amount);
    return vec4<f32>(flash_rgb, tex_color.a);
}
```

> [!NOTE]
> `globals.time`은 Bevy가 자동으로 주입해 주는 누적 실행 시간(초)입니다. 단순 애니메이션 효과는 CPU에서 매 프레임 유니폼을 갱신하지 않고도 GPU에서 바로 계산할 수 있어 성능에 유리합니다.

---

## 16.3 `Material`로 3D 커스텀 셰이더 만들기 (림 라이트 홀로그램)

3D에서도 패턴은 거의 같습니다. `Material2d` 대신 `Material`을 구현하고 `MaterialPlugin<T>`, `Mesh3d`, `MeshMaterial3d`를 사용합니다.

아래 예제는 카메라 시선 방향과 표면 노멀의 내적(Fresnel 항)을 계산해 가장자리가 빛나는 **홀로그램 셰이더**입니다.

```rust
use bevy::{
    prelude::*,
    reflect::TypePath,
    render::render_resource::{AsBindGroup, ShaderRef},
    pbr::{MaterialPlugin, MeshMaterial3d},
};

#[derive(Asset, TypePath, AsBindGroup, Debug, Clone)]
pub struct HologramMaterial {
    #[uniform(0)]
    pub color: LinearRgba,
    /// x: scanline_density, y: scanline_speed, z: fresnel_power, w: opacity
    #[uniform(1)]
    pub settings: Vec4,
}

impl Material for HologramMaterial {
    fn fragment_shader() -> ShaderRef {
        "shaders/hologram.wgsl".into()
    }

    fn alpha_mode(&self) -> AlphaMode {
        AlphaMode::Blend
    }
}

pub fn setup_hologram(
    mut commands: Commands,
    mut meshes: ResMut<Assets<Mesh>>,
    mut materials: ResMut<Assets<HologramMaterial>>,
) {
    commands.spawn((
        Camera3d::default(),
        Transform::from_xyz(0.0, 1.5, 4.5).looking_at(Vec3::ZERO, Vec3::Y),
    ));

    commands.spawn((
        Mesh3d(meshes.add(Sphere::new(1.0).mesh().ico(5).unwrap())),
        MeshMaterial3d(materials.add(HologramMaterial {
            color: LinearRgba::new(0.1, 0.85, 1.0, 1.0),
            settings: Vec4::new(35.0, 3.0, 2.5, 0.8),
        })),
    ));
}
```

```wgsl
// assets/shaders/hologram.wgsl
#import bevy_pbr::{
    forward_io::VertexOutput,
    mesh_view_bindings::{globals, view},
}

struct HoloSettings {
    scanline_density: f32,
    scanline_speed: f32,
    fresnel_power: f32,
    opacity: f32,
}

@group(2) @binding(0) var<uniform> base_color: vec4<f32>;
@group(2) @binding(1) var<uniform> settings: HoloSettings;

@fragment
fn fragment(in: VertexOutput) -> @location(0) vec4<f32> {
    let normal = normalize(in.world_normal);
    let view_dir = normalize(view.world_position - in.world_position.xyz);

    // 시선과 수직에 가까울수록(가장자리) 1.0에 수렴하는 프레넬 림 라이트
    let ndotv = clamp(dot(normal, view_dir), 0.0, 1.0);
    let fresnel = pow(1.0 - ndotv, settings.fresnel_power);

    // 월드 Y축 기반 이동 스캔라인
    let wave = 0.5 + 0.5 * sin(in.world_position.y * settings.scanline_density - globals.time * settings.scanline_speed);
    let scanline = mix(0.4, 1.0, wave);

    let alpha = clamp((fresnel + 0.15) * settings.opacity * scanline, 0.0, 1.0);
    let final_rgb = base_color.rgb * (0.6 + fresnel * 2.0) * scanline;

    return vec4<f32>(final_rgb, alpha);
}
```

---

## 16.4 버텍스 셰이더와 파이프라인 특수화

프래그먼트 셰이더뿐 아니라 정점 위치를 직접 변형하고 싶다면 `vertex_shader()`를 오버라이드합니다.

```rust
impl Material2d for FlashWaveMaterial {
    fn vertex_shader() -> ShaderRef {
        "shaders/flash_wave_vert.wgsl".into()
    }
    fn fragment_shader() -> ShaderRef {
        "shaders/flash_wave.wgsl".into()
    }
}
```

2D 버텍스 셰이더는 `mesh2d_functions` 모듈을 임포트해 월드/클립 좌표 변환을 간결하게 처리합니다.

```wgsl
#import bevy_sprite::{
    mesh2d_functions as mesh_functions,
    mesh2d_vertex_output::VertexOutput,
    mesh2d_view_bindings::globals,
}

struct Vertex {
    @builtin(instance_index) instance_index: u32,
    @location(0) position: vec3<f32>,
    @location(1) normal: vec3<f32>,
    @location(2) uv: vec2<f32>,
}

@vertex
fn vertex(vertex: Vertex) -> VertexOutput {
    var out: VertexOutput;
    var pos = vertex.position;
    // 정점 높이에 따라 미세한 흔들림 부여 (풀잎, 깃발 등)
    pos.x += sin(globals.time * 3.0 + pos.y * 0.05) * 4.0;

    let model = mesh_functions::get_world_from_local(vertex.instance_index);
    out.world_position = mesh_functions::mesh2d_position_local_to_world(model, vec4<f32>(pos, 1.0));
    out.position = mesh_functions::mesh2d_position_world_to_clip(out.world_position);
    out.uv = vertex.uv;
    return out;
}
```

### 파이프라인 키(`Material::specialize`)와 셰이더 분기

셰이더 내부에서 `if`문으로 런타임 분기를 많이 사용하면 GPU 워프(Warp/Wavefront) 효율이 떨어집니다. 자주 바뀌지 않는 옵션(예: 와이어프레임 모드, 아웃라인 유무)은 `#[data]`나 `AsBindGroup`의 `key`로 **셰이더 정의(`ShaderDefVal`)**를 넘겨 컴파일 타임에 분기하는 것이 정석입니다.

---

## 16.5 핫 리로딩과 셰이더 디버깅 팁

### 1) `file_watcher`로 실시간 셰이더 수정

`Cargo.toml`에서 개발 중에만 `file_watcher` 피처를 활성화하면, `.wgsl` 파일을 저장하는 즉시 앱을 재빌드하지 않고 셰이더가 다시 컴파일되어 화면에 반영됩니다.

```toml
[dependencies]
bevy = { version = "0.15", features = ["file_watcher"] }
```

### 2) 셰이더 컴파일 에러 읽는 법

WGSL 문법 오류나 바인딩 불일치가 있으면 콘솔에 Naga 에러가 출력됩니다.

| 에러 메시지 패턴 | 원인 | 해결 방법 |
|------------------|------|-----------|
| `Binding is missing from the pipeline layout` | `AsBindGroup`의 `@binding(N)` 번호와 WGSL 선언 불일치 | Rust 측 `#[uniform(N)]` / `#[texture(N)]` 번호와 WGSL 대조 |
| `Type mismatch` | `vec3`와 `vec4` 연산, `f32`와 `i32` 혼합 | WGSL은 암시적 형변환 없음 → `f32(x)`처럼 명시 변환 |
| `Shader import not found` | Bevy 버전 간 `#import` 모듈 경로 변경 | Bevy 공식 GitHub의 해당 태그 내장 `.wgsl` 경로 확인 |
| `Invalid alignment` (WebGL2) | 16바이트 미만 유니폼 구조체 | `Vec4` 단위 또는 패딩 필드(`_pad: f32`) 추가 |

> [!WARNING]
> 셰이더가 배포 바이너리에 포함되어야 한다면 `AssetServer::load` 대신 `bevy::asset::load_internal_asset!` 매크로나 `embedded_asset!` 매크로를 사용해 바이너리 내부에 내장할 수 있습니다. 특히 WASM이나 단일 실행 파일 배포 시 경로 누락을 예방할 수 있습니다.

---

## 요약

- Bevy는 `wgpu`와 `WGSL`을 기반으로 단일 셰이더 코드를 네이티브 및 웹 백엔드로 변환합니다.
- `#[derive(Asset, TypePath, AsBindGroup)]`으로 CPU 데이터와 `@group(2)` 바인딩을 자동 생성하며, 2D는 `Material2d`/`MeshMaterial2d`, 3D는 `Material`/`MeshMaterial3d`를 사용합니다.
- `globals.time`, `view.world_position` 등 내장 `#import` 모듈을 활용하면 보일러플레이트 없이 시간 기반 효과와 프레넬 림 라이트를 작성할 수 있습니다.
- `file_watcher` 피처를 켜면 실시간 핫 리로딩으로 셰이더 튜닝 속도를 크게 높일 수 있습니다.
- WebGL2 호환성을 위해 유니폼 버퍼는 항상 16바이트 정렬(`Vec4` 등)을 맞추세요.

## 연습문제

1. `FlashWaveMaterial`에 `dissolve_threshold: f32` 파라미터를 `params.w`에 추가하고, `sin(uv.x * 40.0) * cos(uv.y * 40.0)` 형태의 간이 노이즈가 임계값 미만이면 `discard` 되도록 디졸브 효과를 구현해 보세요.
2. `HologramMaterial`에서 피격 시 색상이 붉게 변하고 스캔라인 속도가 빨라지는 시스템을 작성해 보세요.
3. 2D 버텍스 셰이더에서 `globals.time`을 이용해 풀잎(Rectangle)의 **상단 정점(`uv.y < 0.5`)만** 좌우로 흔들리고 바닥은 고정되도록 수정해 보세요.
4. `file_watcher` 피처를 활성화한 상태에서 실행 중에 `flash_wave.wgsl`의 색조 계산식을 변경하고 재시작 없이 즉시 반영되는지 확인해 보세요.

---

[◀ 이전: 15장. 커스텀 플러그인과 모듈 설계](ch15-커스텀플러그인과모듈설계.md) | [📖 목차](00-목차.md) | [다음: 17장. 성능 최적화, WASM과 배포 ▶](ch17-성능최적화_WASM과배포.md)
