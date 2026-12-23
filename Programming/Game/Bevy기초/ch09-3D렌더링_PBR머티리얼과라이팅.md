# 9장. 3D 렌더링: PBR 머티리얼과 라이팅

[◀ 이전: 8장. 2D 렌더링: Sprite와 타일맵](ch08-2D렌더링_Sprite와타일맵.md) | [📖 목차](00-목차.md) | [다음: 10장. Transform 계층과 씬 구성 ▶](ch10-Transform계층과씬구성.md)

---

Bevy의 3D 렌더러는 현대 게임 엔진의 표준인 **물리 기반 렌더링(PBR, Physically Based Rendering)**을 기본으로 채택하고 있습니다. 2D와 마찬가지로 Bevy 0.15에서는 `PbrBundle`이나 `PointLightBundle` 대신 `Mesh3d`, `MeshMaterial3d<StandardMaterial>`, `PointLight`, `DirectionalLight`, `SpotLight` 컴포넌트를 직접 조합하는 방식이 표준입니다. 이 장에서는 3D 메시 생성, `StandardMaterial`의 물리 속성, 조명과 그림자 설정, 그리고 안개와 톤매핑 같은 환경 연출을 실무 중심으로 살펴봅니다.

## 9.1 Mesh3d와 MeshMaterial3d 기본 구조

3D 오브젝트를 화면에 그리려면 최소한 다음 세 가지 요소가 필요합니다.

1. **`Mesh3d(Handle<Mesh>)`**: 정점(Vertex), 법선(Normal), UV, 인덱스 정보로 이루어진 3D 기하 데이터.
2. **`MeshMaterial3d<M>(Handle<M>)`**: 표면이 빛과 반응하는 방식을 정의하는 머티리얼(기본은 `StandardMaterial`).
3. **`Transform`**: 월드(또는 부모 기준) 위치, 회전, 크기 (Required Component로 자동 추가되지만 보통 명시).

Bevy는 `Cuboid`, `Sphere`, `Cylinder`, `Capsule3d`, `Plane3d`, `Torus`, `Cone` 같은 다양한 기본 프리미티브를 내장하고 있습니다.

```rust
use bevy::prelude::*;

fn setup_3d_scene(
    mut commands: Commands,
    mut meshes: ResMut<Assets<Mesh>>,
    mut materials: ResMut<Assets<StandardMaterial>>,
) {
    // 3D 카메라
    commands.spawn((
        Camera3d::default(),
        Transform::from_xyz(-3.5, 4.0, 8.0).looking_at(Vec3::new(0.0, 0.5, 0.0), Vec3::Y),
    ));

    // 바닥 평면
    commands.spawn((
        Mesh3d(meshes.add(Plane3d::default().mesh().size(16.0, 16.0))),
        MeshMaterial3d(materials.add(StandardMaterial {
            base_color: Color::srgb(0.28, 0.31, 0.34),
            perceptual_roughness: 0.9,
            ..default()
        })),
    ));

    // 중앙 큐브
    commands.spawn((
        Mesh3d(meshes.add(Cuboid::new(1.5, 1.5, 1.5))),
        MeshMaterial3d(materials.add(StandardMaterial {
            base_color: Color::srgb(0.25, 0.58, 0.88),
            metallic: 0.2,
            perceptual_roughness: 0.35,
            ..default()
        })),
        Transform::from_xyz(0.0, 0.75, 0.0),
    ));

    // 방향성 조명 (태양광)
    commands.spawn((
        DirectionalLight {
            illuminance: 10_000.0,
            shadows_enabled: true,
            ..default()
        },
        Transform::from_rotation(Quat::from_euler(
            EulerRot::XYZ,
            -std::f32::consts::FRAC_PI_4,
            std::f32::consts::FRAC_PI_4,
            0.0,
        )),
    ));
}
```

> [!NOTE]
> `Color::srgb(r, g, b)`는 감마 보정이 적용된 sRGB 색공간에서 값을 입력할 때 사용합니다. 내부 셰이더 연산 시 선형 색공간(`LinearRgba`)으로 자동 변환됩니다.

## 9.2 StandardMaterial과 PBR 속성 이해

`StandardMaterial`은 금속성/거칠기(Metallic-Roughness) 워크플로를 따릅니다. 각 속성의 물리적 의미를 이해하면 아티스트의 리소스 없이도 매우 설득력 있는 재질을 만들 수 있습니다.

| 속성 | 범위 / 타입 | 물리적 의미 | 대표 예시 |
| --- | --- | --- | --- |
| `base_color` | `Color` | 기본 표면 색상(알베도)과 투명도 | 나무, 페인트, 금속 색조 |
| `metallic` | `0.0 ~ 1.0` | 금속성 (0: 유전체, 1: 순수 금속) | 플라스틱 `0.0`, 강철 `1.0` |
| `perceptual_roughness` | `0.0 ~ 1.0` | 표면 거칠기 (0: 거울, 1: 완전 무광) | 광택 유리 `0.05`, 콘크리트 `0.9` |
| `reflectance` | `0.0 ~ 1.0` | 비금속 표면의 기본 반사율 (기본 `0.5`) | 물 `0.35`, 다이아몬드 `0.9` |
| `emissive` | `LinearRgba` | 스스로 빛을 내는 발광 색상 | 네온사인, 용암, LED |
| `unlit` | `bool` | 조명 계산을 무시하고 원래 색으로 출력 | 하늘, 마법 이펙트, 가이드선 |
| `alpha_mode` | `AlphaMode` | 투명도 처리 방식 (`Opaque`, `Mask`, `Blend`) | 나뭇잎(`Mask`), 유리(`Blend`) |

### 텍스처 맵 조합하기

실전 3D 머티리얼에서는 단일 숫자 대신 텍스처 맵을 결합합니다.

```rust
use bevy::prelude::*;

fn create_textured_material(
    asset_server: &AssetServer,
    materials: &mut Assets<StandardMaterial>,
) -> Handle<StandardMaterial> {
    materials.add(StandardMaterial {
        base_color_texture: Some(asset_server.load("textures/stone_albedo.png")),
        normal_map_texture: Some(asset_server.load("textures/stone_normal.png")),
        metallic_roughness_texture: Some(asset_server.load("textures/stone_mr.png")),
        occlusion_texture: Some(asset_server.load("textures/stone_ao.png")),
        emissive: LinearRgba::rgb(0.0, 0.0, 0.0),
        metallic: 1.0,             // 텍스처 값과 곱해지므로 보통 1.0으로 둠
        perceptual_roughness: 1.0, // 텍스처 값과 곱해지므로 보통 1.0으로 둠
        ..default()
    })
}
```

> [!IMPORTANT]
> `metallic_roughness_texture`를 사용할 때 `metallic`이나 `perceptual_roughness`의 기본값을 그대로 두면 텍스처의 값에 곱해져 원치 않는 결과가 나올 수 있습니다. glTF 표준처럼 **텍스처가 있을 때는 스칼라 계수를 `1.0`으로 설정**하는 것이 안전합니다.

### 재질 비교 실험: Metallic vs Roughness

```rust
fn spawn_material_grid(
    mut commands: Commands,
    mut meshes: ResMut<Assets<Mesh>>,
    mut materials: ResMut<Assets<StandardMaterial>>,
) {
    let sphere = meshes.add(Sphere::new(0.45));

    for row in 0..2 {
        let metallic = row as f32; // 0.0 (비금속), 1.0 (금속)
        for col in 0..5 {
            let roughness = col as f32 * 0.25; // 0.0 ~ 1.0
            commands.spawn((
                Mesh3d(sphere.clone()),
                MeshMaterial3d(materials.add(StandardMaterial {
                    base_color: Color::srgb(0.85, 0.65, 0.25),
                    metallic,
                    perceptual_roughness: roughness.max(0.05),
                    ..default()
                })),
                Transform::from_xyz((col as f32 - 2.0) * 1.2, 0.5 + row as f32 * 1.2, 0.0),
            ));
        }
    }
}
```

### 투명도 모드(`AlphaMode`) 선택 기준

- **`AlphaMode::Opaque`**: 불투명 오브젝트. 가장 빠르며 깊이 버퍼(Depth Buffer)에 정상 기록됩니다.
- **`AlphaMode::Mask(0.5)`**: 알파 컷아웃(Cutout). 나뭇잎, 철망, 풀처럼 경계가 뚜렷한 오브젝트에 적합하며 정렬 문제가 없습니다.
- **`AlphaMode::Blend`**: 반투명 블렌딩. 유리, 연기, 홀로그램에 사용하지만, 카메라 거리 기준 정렬이 필요하므로 과도하게 겹치면 오버드로우(Overdraw) 비용이 커집니다.

## 9.3 조명 시스템: Directional, Point, Spot, Ambient

Bevy는 물리 단위(Lux, Lumen)를 사용하는 3가지 동적 광원과 전역 `AmbientLight` 리소스를 제공합니다.

| 광원 | 단위 | 주요 특징 | 그림자 |
| --- | --- | --- | --- |
| `DirectionalLight` | `illuminance` (lux) | 태양·달처럼 무한히 먼 곳에서 평행하게 내리쬐는 빛 | 캐스케이드 그림자 맵(CSM) 지원 |
| `PointLight` | `intensity` (lumen) | 전구·횃불처럼 모든 방향으로 퍼지는 점 광원 | 큐브맵 그림자 지원 |
| `SpotLight` | `intensity` (lumen) | 손전등·가로등처럼 원뿔 모양으로 비추는 집중 광원 | 원근 그림자 맵 지원 |
| `AmbientLight` (Resource) | `brightness` | 직사광이 닿지 않는 그늘을 은은하게 채우는 전역 환경광 | 없음 |

```rust
use bevy::pbr::CascadeShadowConfigBuilder;
use bevy::prelude::*;
use std::f32::consts::FRAC_PI_6;

fn setup_lighting(mut commands: Commands) {
    // 1. 전역 환경광 (너무 밝으면 입체감이 사라짐)
    commands.insert_resource(AmbientLight {
        color: Color::srgb(0.65, 0.72, 0.9),
        brightness: 180.0,
    });

    // 2. 태양광 (DirectionalLight + CSM 그림자 범위 튜닝)
    commands.spawn((
        DirectionalLight {
            color: Color::srgb(1.0, 0.96, 0.88),
            illuminance: 12_000.0,
            shadows_enabled: true,
            shadow_depth_bias: 0.02,
            shadow_normal_bias: 0.6,
            ..default()
        },
        CascadeShadowConfigBuilder {
            first_cascade_far_bound: 10.0,
            maximum_distance: 80.0,
            ..default()
        }
        .build(),
        Transform::from_rotation(Quat::from_euler(EulerRot::XYZ, -0.9, 0.6, 0.0)),
    ));

    // 3. 따뜻한 실내 포인트 라이트 (횃불, 램프)
    commands.spawn((
        PointLight {
            color: Color::srgb(1.0, 0.65, 0.3),
            intensity: 800_000.0,
            range: 14.0,
            radius: 0.2,
            shadows_enabled: true,
            ..default()
        },
        Transform::from_xyz(-3.0, 2.5, 2.0),
    ));

    // 4. 스포트라이트 (전시물 강조, 손전등)
    commands.spawn((
        SpotLight {
            color: Color::srgb(0.85, 0.95, 1.0),
            intensity: 1_500_000.0,
            range: 20.0,
            inner_angle: FRAC_PI_6 * 0.6,
            outer_angle: FRAC_PI_6,
            shadows_enabled: true,
            ..default()
        },
        Transform::from_xyz(3.0, 4.5, 3.0).looking_at(Vec3::ZERO, Vec3::Y),
    ));
}
```

> [!TIP]
> Bevy 0.13 이후 `PointLight`와 `SpotLight`의 `intensity`는 실제 물리 광속(lumen) 기준으로 보정되었습니다. 실내 조명이라면 대략 `100_000.0 ~ 2_000_000.0` 범위에서 시작해 튜닝하세요.

## 9.4 그림자 아티팩트와 최적화

3D 그림자는 시각적 완성도를 결정짓지만 GPU 비용이 가장 큰 요소 중 하나입니다.

- **섀도우 아크네(Shadow Acne)**: 표면이 스스로에게 줄무늬 그림자를 드리우는 현상입니다. `shadow_depth_bias`와 `shadow_normal_bias`를 소폭 올려 해결합니다.
- **피터 패닝(Peter Panning)**: `bias`를 너무 크게 올리면 그림자가 물체 바닥에서 붕 떠 보입니다. 두 값을 균형 있게 조정하세요.
- **그림자 비활성화 선택**: 바닥이나 배경 먼 산, 작은 소품에는 `NotShadowCaster` 컴포넌트를 붙여 그림자 패스 비용을 크게 줄일 수 있습니다.
- **그림자 맵 해상도 제어**: `DirectionalLightShadowMap { size: 2048 }` 리소스를 삽입해 전역 해상도를 조절할 수 있습니다. (웹/WASM 빌드에서는 `1024`로 낮추는 것이 유리합니다.)

## 9.5 환경 연출: Fog, Bloom, ToneMapping

단조로운 PBR 씬도 카메라에 안개(`DistanceFog`)와 톤매핑(`Tonemapping`), 그리고 발광(`Bloom`)을 더하면 분위기가 크게 살아납니다.

```rust
use bevy::core_pipeline::bloom::Bloom;
use bevy::core_pipeline::tonemapping::Tonemapping;
use bevy::pbr::{DistanceFog, FogFalloff};
use bevy::prelude::*;

fn setup_camera_atmosphere(mut commands: Commands) {
    commands.spawn((
        Camera3d::default(),
        Camera {
            hdr: true, // Bloom을 사용하려면 HDR 활성화 필수
            ..default()
        },
        Tonemapping::TonyMcMapface,
        Bloom::NATURAL,
        DistanceFog {
            color: Color::srgba(0.12, 0.15, 0.22, 1.0),
            falloff: FogFalloff::Exponential { density: 0.035 },
            ..default()
        },
        Transform::from_xyz(0.0, 4.0, 10.0).looking_at(Vec3::new(0.0, 1.0, 0.0), Vec3::Y),
    ));
}
```

발광(Emissive) 머티리얼과 `Bloom`을 함께 쓸 때는 `emissive: LinearRgba::rgb(8.0, 2.0, 0.5)`처럼 `1.0`을 초과하는 HDR 강도 값을 주면 주변으로 자연스러운 빛 번짐이 발생합니다.

## 9.6 IBL(Image-Based Lighting)과 스카이박스

금속 재질(`metallic = 1.0`)은 주변 환경을 반사해야 비로소 금속처럼 보입니다. 환경 맵이 없으면 금속 표면이 검게 보이기 쉽습니다. Bevy에서는 `EnvironmentMapLight` 컴포넌트를 카메라에 추가하여 diffuse/specular 환경 맵(KTX2 포맷)을 지정하고, `Skybox`로 배경 하늘을 렌더링할 수 있습니다.

## 요약

- Bevy 0.15에서는 `Mesh3d`와 `MeshMaterial3d<StandardMaterial>` 컴포넌트로 3D 오브젝트를 구성합니다.
- `StandardMaterial`은 `base_color`, `metallic`, `perceptual_roughness`, `emissive` 등의 물리 속성으로 현실적인 재질을 표현합니다.
- 텍스처 맵(`metallic_roughness_texture`)을 연결할 때는 해당 스칼라 계수를 `1.0`으로 두어야 의도한 값이 유지됩니다.
- `DirectionalLight`, `PointLight`, `SpotLight`, `AmbientLight`를 역할에 맞게 조합하고, `shadow_depth_bias`·`CascadeShadowConfigBuilder`·`NotShadowCaster`로 품질과 성능을 조절합니다.
- `Camera { hdr: true }`, `Tonemapping`, `Bloom`, `DistanceFog`를 조합하면 씬의 공간감과 몰입감이 크게 향상됩니다.

## 연습문제

1. 본문의 `spawn_material_grid`를 수정하여 `metallic` 3단계 × `perceptual_roughness` 5단계 구체를 배치하고, `PointLight`가 구체 위를 원형으로 공전하도록 만들어 반사 변화를 관찰해 보세요.
2. `AlphaMode::Opaque`, `AlphaMode::Mask(0.5)`, `AlphaMode::Blend` 세 가지 모드를 적용한 유리/울타리 평면을 나란히 배치하고 차이점을 비교해 보세요.
3. `Camera { hdr: true }`와 `Bloom::NATURAL`을 켠 상태에서 `emissive` 강도가 `0.5`, `2.0`, `8.0`인 네온 큐브 3개를 배치해 보세요.
4. `DirectionalLightShadowMap { size: 512 }`와 `size: 2048`일 때 그림자 경계 품질의 차이를 직접 확인해 보세요.

---

[◀ 이전: 8장. 2D 렌더링: Sprite와 타일맵](ch08-2D렌더링_Sprite와타일맵.md) | [📖 목차](00-목차.md) | [다음: 10장. Transform 계층과 씬 구성 ▶](ch10-Transform계층과씬구성.md)
