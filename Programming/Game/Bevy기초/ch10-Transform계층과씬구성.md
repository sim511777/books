# 10장. Transform 계층과 씬 구성

[◀ 이전: 9장. 3D 렌더링: PBR 머티리얼과 라이팅](ch09-3D렌더링_PBR머티리얼과라이팅.md) | [📖 목차](00-목차.md) | [다음: 11장. 에셋 시스템과 비동기 리소스 ▶](ch11-에셋시스템과비동기리소스.md)

---

복잡한 게임 세계는 개별 엔티티가 각자 따로 움직이는 것이 아니라, **부모-자식 계층(Hierarchy)**으로 묶여 동작합니다. 캐릭터 손에 들린 검, 탱크 포탑 위에 달린 포신, 태양을 공전하는 지구와 달처럼 기준 좌표계를 공유하는 구조가 바로 그 예입니다. 이 장에서는 `Transform`과 `GlobalTransform`의 관계, `with_children`을 이용한 계층 구축과 전파 메커니즘, 그리고 glTF 씬(`SceneRoot`)과 Bevy의 리플렉션 기반 동적 씬(`DynamicScene`)을 다룹니다.

## 10.1 Transform과 GlobalTransform

Bevy는 모든 공간 변환을 두 개의 컴포넌트로 분리해서 관리합니다.

| 컴포넌트 | 의미 | 직접 수정 여부 |
| --- | --- | --- |
| `Transform` | **부모 기준의 로컬(Local) 변환** (`translation`, `rotation`, `scale`) | **예** (게임플레이 시스템이 수정) |
| `GlobalTransform` | **월드(World) 기준의 최종 아핀 변환 행렬** (`Affine3A`) | **아니요** (엔진이 `PostUpdate`에서 자동 계산) |

`Transform`의 내부 필드는 다음과 같습니다.

- `translation: Vec3` — 위치 (기본: `Vec3::ZERO`)
- `rotation: Quat` — 쿼터니언 회전 (기본: `Quat::IDENTITY`)
- `scale: Vec3` — 축별 스케일 (기본: `Vec3::ONE`)

### 주요 헬퍼 메서드

```rust
use bevy::prelude::*;

fn transform_examples() {
    // 위치, 회전, 스케일 생성
    let mut t = Transform::from_xyz(2.0, 1.0, -3.0)
        .with_rotation(Quat::from_rotation_y(std::f32::consts::FRAC_PI_2))
        .with_scale(Vec3::splat(1.5));

    // 특정 지점을 바라보도록 회전 (Bevy 3D의 기본 정면은 -Z)
    t.look_at(Vec3::ZERO, Vec3::Y);

    // 로컬 방향 벡터 얻기 (Dir3 반환)
    let forward = t.forward(); // -Z 방향
    let right = t.right();     // +X 방향
    let up = t.up();           // +Y 방향

    // 정면으로 5유닛 이동
    t.translation += forward * 5.0;
    let _ = (right, up);
}
```

> [!WARNING]
> **오일러 각(Euler) vs 쿼터니언(Quat)**: 회전을 누적할 때 매 프레임 오일러 각을 더하면 짐벌 락(Gimbal Lock) 문제가 발생합니다. `transform.rotate_y(angle)`, `transform.rotate_local_x(angle)`처럼 쿼터니언 곱셈 헬퍼를 사용하세요.

## 10.2 부모-자식 계층(Parent-Child Hierarchy)

Bevy 0.15에서 계층 구조는 `Parent`와 `Children` 컴포넌트, 그리고 `Commands::with_children` 빌더로 생성합니다.

```rust
use bevy::prelude::*;

#[derive(Component)]
struct Planet {
    orbit_speed: f32,
}

#[derive(Component)]
struct MoonPivot;

fn spawn_solar_system(
    mut commands: Commands,
    mut meshes: ResMut<Assets<Mesh>>,
    mut materials: ResMut<Assets<StandardMaterial>>,
) {
    let sphere = meshes.add(Sphere::new(1.0));

    // 태양 (루트 엔티티)
    commands
        .spawn((
            Name::new("Sun"),
            Mesh3d(sphere.clone()),
            MeshMaterial3d(materials.add(StandardMaterial {
                emissive: LinearRgba::rgb(4.0, 2.5, 0.5),
                ..default()
            })),
            Transform::from_scale(Vec3::splat(1.5)),
            Planet { orbit_speed: 0.6 },
        ))
        .with_children(|sun| {
            // 지구 피벗 (태양의 자식)
            sun.spawn((
                Name::new("EarthPivot"),
                Transform::from_xyz(3.2, 0.0, 0.0),
                MoonPivot,
            ))
            .with_children(|earth_pivot| {
                // 지구 메시
                earth_pivot.spawn((
                    Name::new("Earth"),
                    Mesh3d(sphere.clone()),
                    MeshMaterial3d(materials.add(Color::srgb(0.2, 0.5, 0.95))),
                    Transform::from_scale(Vec3::splat(0.35)),
                ));

                // 달 (지구의 자식 -> 태양의 손자)
                earth_pivot.spawn((
                    Name::new("Moon"),
                    Mesh3d(sphere.clone()),
                    MeshMaterial3d(materials.add(Color::srgb(0.8, 0.8, 0.82))),
                    Transform::from_xyz(0.8, 0.0, 0.0).with_scale(Vec3::splat(0.15)),
                ));
            });
        });
}

fn rotate_orbits(
    time: Res<Time>,
    mut planets: Query<&mut Transform, With<Planet>>,
    mut pivots: Query<&mut Transform, (With<MoonPivot>, Without<Planet>)>,
) {
    for mut transform in &mut planets {
        transform.rotate_y(0.6 * time.delta_secs());
    }
    for mut transform in &mut pivots {
        transform.rotate_y(2.0 * time.delta_secs());
    }
}
```

### 계층 구조 동적 변경

런타임에 아이템을 주워 손에 장착하거나 떨어뜨릴 때는 다음 메서드를 사용합니다.

```rust
fn equip_weapon(mut commands: Commands, hand_entity: Entity, weapon_entity: Entity) {
    // weapon_entity의 부모를 hand_entity로 지정
    commands.entity(hand_entity).add_child(weapon_entity);
    commands.entity(weapon_entity).insert(Transform::from_xyz(0.0, 0.1, -0.3));
}

fn drop_weapon(mut commands: Commands, weapon_entity: Entity, global_tf: &GlobalTransform) {
    // 계층에서 분리하면서 월드 위치 유지
    commands.entity(weapon_entity).remove_parent();
    commands.entity(weapon_entity).insert(global_tf.compute_transform());
}
```

> [!IMPORTANT]
> 계층을 삭제할 때는 `despawn()` 대신 **`despawn_recursive()`**를 사용하세요. `despawn()`은 부모 엔티티만 제거하고 자식 엔티티들을 고아(orphan) 상태로 남겨두지만, `despawn_recursive()`는 모든 하위 자손을 안전하게 함께 제거합니다.

## 10.3 Transform 전파 타이밍과 흔한 함정

Bevy는 `PostUpdate` 스케줄의 `TransformSystem::TransformPropagate` 시스템 세트에서 부모의 `Transform`을 자식에게 곱해 `GlobalTransform`을 갱신합니다.

```mermaid
flowchart LR
    U["Update 스케줄<br/>게임 로직이 Transform 수정"] --> P["PostUpdate<br/>TransformPropagate"]
    P --> G["GlobalTransform 최신화"]
    G --> R["Extract / Render<br/>화면에 그리기"]
```

이 때문에 생기는 대표적인 함정 두 가지는 다음과 같습니다.

1. **`Update`에서 방금 수정한 `Transform`과 `GlobalTransform`의 불일치**: 같은 프레임의 `Update` 안에서 `Transform.translation`을 바꿨어도 `GlobalTransform.translation()`은 아직 **이전 프레임 값**을 유지합니다. 총알 스폰 위치처럼 최신 월드 좌표가 필요하다면 `GlobalTransform`을 쓰되 부모가 움직인 뒤의 순서(`PostUpdate.after(TransformPropagate)`)에서 읽거나, `TransformHelper::compute_global_transform()`을 활용하세요.
2. **비균일 스케일(Non-uniform Scale) 전파**: 부모에 `Vec3::new(2.0, 1.0, 1.0)` 같은 비균일 스케일이 걸려 있을 때 자식이 회전하면 찌그러짐(Shear)이 발생합니다. 물리 콜라이더나 무기 장착점에는 스케일을 `Vec3::ONE`으로 유지하는 빈 피벗(Pivot) 엔티티를 두는 것이 모범 사례입니다.

## 10.4 glTF 씬 로딩(`SceneRoot`)

실무 3D 게임에서는 Blender 같은 DCC 툴에서 만든 씬이나 캐릭터를 **glTF(`.glb` / `.gltf`)** 포맷으로 내보내어 불러옵니다. Bevy 0.15에서는 `SceneRoot` 컴포넌트로 씬을 스폰합니다.

```rust
use bevy::prelude::*;

fn spawn_gltf_scene(mut commands: Commands, asset_server: Res<AssetServer>) {
    // GLB 파일 내부의 첫 번째 씬(index 0)을 로드하여 계층째 스폰
    let scene_handle = asset_server.load(GltfAssetLabel::Scene(0).from_asset("models/level01.glb"));

    commands.spawn((
        Name::new("Level01"),
        SceneRoot(scene_handle),
        Transform::from_xyz(0.0, 0.0, 0.0),
    ));
}
```

### 스폰된 glTF 씬 내부의 특정 노드 찾기

`SceneRoot`는 비동기로 로드되므로 스폰 직후에는 자식 엔티티들이 아직 존재하지 않습니다. `SceneInstanceReady` 옵저버(Observer)를 활용하면 씬이 완전히 인스턴스화된 정확한 시점에 후처리를 수행할 수 있습니다.

```rust
use bevy::prelude::*;
use bevy::scene::SceneInstanceReady;

fn setup_scene_with_observer(mut commands: Commands, asset_server: Res<AssetServer>) {
    commands
        .spawn(SceneRoot(
            asset_server.load(GltfAssetLabel::Scene(0).from_asset("models/castle.glb")),
        ))
        .observe(on_scene_ready);
}

fn on_scene_ready(
    trigger: Trigger<SceneInstanceReady>,
    children_query: Query<&Children>,
    name_query: Query<&Name>,
    mut commands: Commands,
) {
    // 방금 인스턴스화된 씬의 모든 자손 순회
    for entity in children_query.iter_descendants(trigger.entity()) {
        if let Ok(name) = name_query.get(entity) {
            if name.as_str() == "SpawnPoint_Player" {
                info!("플레이어 스폰 포인트 발견: {:?}", entity);
            } else if name.as_str().starts_with("Door_") {
                commands.entity(entity).insert(Name::new(format!("Interactive_{name}")));
            }
        }
    }
}
```

## 10.5 Reflect와 DynamicScene 저장/불러오기

Bevy의 `Reflect` 시스템을 사용하면 런타임 월드 상태를 직렬화(`DynamicScene`)하여 `.scn.ron` 파일로 저장하거나 다시 불러올 수 있습니다. 레벨 에디터나 세이브 데이터 구현의 기반이 됩니다.

```rust
use bevy::prelude::*;

#[derive(Component, Reflect, Default)]
#[reflect(Component)]
struct EnemyStats {
    hp: f32,
    speed: f32,
}

fn build_dynamic_scene(world: &mut World) {
    // 특정 컴포넌트만 선택해 동적 씬 추출
    let scene = DynamicSceneBuilder::from_world(world)
        .allow::<Transform>()
        .allow::<Name>()
        .allow::<EnemyStats>()
        .extract_entities(world.query_filtered::<Entity, With<EnemyStats>>().iter(world))
        .build();

    let type_registry = world.resource::<AppTypeRegistry>().read();
    match scene.serialize(&type_registry) {
        Ok(serialized_ron) => {
            info!("직렬화된 씬:\n{serialized_ron}");
        }
        Err(err) => {
            error!("씬 직렬화 실패: {err}");
        }
    }
}
```

> [!NOTE]
> `DynamicScene` 직렬화에 포함시키려는 커스텀 컴포넌트는 반드시 `#[derive(Reflect)]`, `#[reflect(Component)]`를 선언하고 앱 빌더에 `.register_type::<EnemyStats>()`로 등록해야 합니다.

## 요약

- `Transform`은 부모 기준 로컬 변환이며, `GlobalTransform`은 `PostUpdate`에서 자동 계산되는 월드 변환입니다.
- 계층 구조는 `with_children`, `add_child`, `remove_parent`로 구성하며, 제거 시에는 `despawn_recursive()`를 사용합니다.
- 비균일 스케일 전파로 인한 찌그러짐을 피하려면 피벗 엔티티의 스케일을 `Vec3::ONE`으로 유지하세요.
- glTF 씬은 `SceneRoot(asset_server.load(GltfAssetLabel::Scene(0).from_asset(...)))`로 로드하고, `SceneInstanceReady` 옵저버로 내부 노드를 탐색해 게임 로직을 연결합니다.
- `Reflect`와 `DynamicSceneBuilder`를 이용하면 월드 일부를 RON 포맷으로 직렬화·역직렬화할 수 있습니다.

## 연습문제

1. 본문의 태양-지구-달 예제에 `Jupiter`와 그 위성 `Europa`를 추가하고, 각 천체가 서로 다른 공전/자전 속도로 회전하게 만들어 보세요.
2. 플레이어가 `Space` 키를 누르면 월드에 놓인 상자를 자식으로 삼아(`add_child`) 머리 위로 들고, 다시 누르면 현재 `GlobalTransform`을 유지한 채 내려놓도록(`remove_parent`) 구현해 보세요.
3. `Visibility::Hidden`을 부모 엔티티에 적용했을 때 자식 엔티티의 `InheritedVisibility`가 어떻게 바뀌는지 확인하고, `Transform`을 바꿨을 때와 동일하게 계층 전파가 일어남을 검증해 보세요.
4. `#[derive(Reflect)]`가 붙은 `Checkpoint` 컴포넌트를 정의하고 `DynamicSceneBuilder`로 RON 문자열을 출력하는 시스템을 작성해 보세요.

---

[◀ 이전: 9장. 3D 렌더링: PBR 머티리얼과 라이팅](ch09-3D렌더링_PBR머티리얼과라이팅.md) | [📖 목차](00-목차.md) | [다음: 11장. 에셋 시스템과 비동기 리소스 ▶](ch11-에셋시스템과비동기리소스.md)
