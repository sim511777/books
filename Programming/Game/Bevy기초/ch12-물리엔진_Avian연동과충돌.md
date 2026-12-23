# 12장. 물리 엔진: Avian 연동과 충돌

[◀ 이전: 11장. 에셋 시스템과 비동기 리소스](ch11-에셋시스템과비동기리소스.md) | [📖 목차](00-목차.md) | [다음: 13장. 애니메이션과 오디오 ▶](ch13-애니메이션과오디오.md)

---

게임을 만들 때 위치 이동과 단순한 원-원 거리 판정 정도는 직접 구현할 수 있지만, 회전·반발력·마찰·연속 충돌 검출(CCD)·복잡한 다각형 충돌을 직접 작성하는 일은 곧바로 대규모 수학·수치 해석 프로젝트가 됩니다. Bevy 생태계에서는 순수 Rust와 ECS 네이티브 철학으로 설계된 **Avian**(`avian2d` / `avian3d`, 구 `bevy_xpbd`)이 사실상의 표준 물리 엔진으로 널리 쓰입니다.

이 장에서는 `avian2d`(Bevy 0.15+ 호환 0.2.x 기준)를 중심으로 물리 월드를 통합하는 방법, 강체(`RigidBody`)와 콜라이더(`Collider`) 설정, 힘·충격량·속도 제어, 충돌 이벤트와 센서, 충돌 레이어 필터링, 그리고 레이캐스트(`SpatialQuery`)까지 실무에서 자주 쓰는 패턴을 차근차근 익혀 봅니다. 3D에서는 `avian3d` 크레이트와 `Vec3` 기반 API로 거의 동일한 개념을 그대로 사용할 수 있습니다.

---

## 1. Avian의 특징과 Bevy 프로젝트 연동

### 1.1 왜 Avian인가?

기존의 물리 엔진 바인딩(예: `bevy_rapier`)은 외부 물리 월드와 Bevy ECS 사이에서 엔티티 상태를 주기적으로 동기화해야 했습니다. 반면 Avian은 **모든 물리 상태(`Position`, `Rotation`, `LinearVelocity`, `Collider` 등)를 Bevy 컴포넌트로 직접 저장**합니다.

| 항목 | Avian (`avian2d` / `avian3d`) | 외부 물리 월드 연동 방식 |
| --- | --- | --- |
| 데이터 모델 | ECS 네이티브 컴포넌트 직접 사용 | 별도 물리 월드 ↔ ECS 동기화 계층 |
| 쿼리/조작 | 일반 Bevy `Query`로 즉시 읽고 쓰기 가능 | 핸들 매핑 및 동기화 시점 주의 필요 |
| 스케줄 통합 | `FixedUpdate` / `PhysicsSchedule`에 자연스럽게 편입 | 동기화 순서 충돌 가능성 |
| 결정론/서브스텝 | `SubstepCount` 및 고정 타임스텝 내장 | 별도 설정 필요 |
| 디버그 렌더링 | `PhysicsDebugPlugin` 기본 제공 | 별도 플래그/피처 필요 |

### 1.2 `Cargo.toml` 의존성과 플러그인 등록

Bevy 0.15 프로젝트에 `avian2d`를 추가합니다. 3D 게임을 만든다면 `avian3d`를 사용합니다.

```toml
[dependencies]
bevy = "0.15"
avian2d = "0.2"
```

앱 빌더에 `PhysicsPlugins::default()`를 등록하면 물리 시뮬레이션에 필요한 스케줄, 시스템, 리소스가 자동으로 추가됩니다. 개발 중에는 콜라이더 와이어프레임을 눈으로 확인할 수 있도록 `PhysicsDebugPlugin`을 함께 붙이는 것이 좋습니다.

```rust
use avian2d::prelude::*;
use bevy::prelude::*;

fn main() {
    App::new()
        .add_plugins((
            DefaultPlugins,
            PhysicsPlugins::default(),
            PhysicsDebugPlugin::default(),
        ))
        .insert_resource(Gravity(Vec2::NEG_Y * 980.0)) // 픽셀 단위 2D 중력
        .add_systems(Startup, setup_world)
        .run();
}
```

> [!TIP]
> **픽셀 단위 vs 미터 단위**
> Avian의 기본 중력은 `Vec2::NEG_Y * 9.81`(미터/초²)입니다. 2D 게임에서 스프라이트를 픽셀 단위로 배치(예: 캐릭터 키 64px)한다면 `Gravity(Vec2::NEG_Y * 980.0)`처럼 스케일을 맞추거나, `PhysicsPlugins::default().with_length_unit(100.0)`으로 1미터 = 100픽셀임을 물리 엔진에 알려주는 것이 수치 안정성에 유리합니다.

### 1.3 Avian의 실행 스케줄

Avian은 기본적으로 Bevy의 **`FixedUpdate` 스케줄** 대신(또는 그 내부에서) 고정 시간 간격으로 실행되는 `PhysicsSchedule`을 사용하며, `Transform`과의 동기화는 프레임마다 처리합니다.

```text
Startup
  └─ RigidBody / Collider 스폰
FixedPostUpdate (기본값)
  └─ PhysicsSchedule
       ├─ PhysicsSet::Prepare      (Transform → Position/Rotation 동기화)
       ├─ BroadPhase               (AABB 기반 충돌 후보 탐색)
       ├─ NarrowPhase              (정밀 충돌 접점 계산 & 이벤트 발행)
       ├─ SubstepSchedule          (속도·위치 적분 및 제약 조건 해결)
       └─ PhysicsSet::Sync         (Position/Rotation → Transform 동기화)
```

> [!NOTE]
> 물리를 사용하는 엔티티의 이동은 가능한 한 `Update`에서 `Transform.translation`을 직접 바꾸기보다 `LinearVelocity`, `ExternalForce`, `ExternalImpulse`를 통해 `FixedUpdate`에서 제어하는 것이 터널링과 떨림(jitter)을 줄이는 핵심 원칙입니다.

---

## 2. 강체(`RigidBody`)와 콜라이더(`Collider`)

### 2.1 세 가지 강체 유형

`RigidBody` 컴포넌트는 물리 시뮬레이션이 해당 엔티티를 어떻게 취급할지 결정합니다.

| 유형 | 중력/충돌 반응 | 이동 제어 방법 | 대표 용도 |
| --- | --- | --- | --- |
| `RigidBody::Dynamic` | 힘·충격량·중력·충돌 모두 반영 | 속도, 힘, 충격량 | 플레이어, 공, 상자, 투사체 |
| `RigidBody::Static` | 움직이지 않음 (무한 질량) | 이동시키지 않음 | 지형, 벽, 바닥, 고정 장애물 |
| `RigidBody::Kinematic` | 충돌로 밀려나지 않음 | 속도 또는 위치 직접 제어 | 움직이는 발판, 엘리베이터, 문 |

### 2.2 주요 콜라이더 형태

2D(`avian2d`)에서 자주 쓰는 콜라이더 생성자는 다음과 같습니다.

- `Collider::circle(radius)` — 원형 (공, 동전, 탑다운 캐릭터)
- `Collider::rectangle(width, height)` — 직사각형 (상자, 벽, 플랫폼)
- `Collider::capsule(radius, length)` — 캡슐 (플랫포머 캐릭터, 경사로 걸림 방지)
- `Collider::regular_polygon(circumradius, sides)` — 정다각형
- `Collider::triangle(a, b, c)` / `Collider::polyline(...)` — 경사면과 복잡한 지형

3D(`avian3d`)에서는 `Collider::sphere`, `Collider::cuboid`, `Collider::capsule`, `Collider::trimesh_from_mesh` 등을 사용합니다.

### 2.3 바닥과 동적 상자 스폰 예제

아래 코드는 고정된 바닥과 위에서 떨어져 튀어 오르는 동적 공·상자를 구성합니다.

```rust
use avian2d::prelude::*;
use bevy::prelude::*;

fn setup_world(mut commands: Commands) {
    commands.spawn(Camera2d);

    // 1. 고정된 바닥 (Static)
    commands.spawn((
        Sprite {
            color: Color::srgb(0.25, 0.28, 0.32),
            custom_size: Some(Vec2::new(800.0, 40.0)),
            ..default()
        },
        Transform::from_xyz(0.0, -250.0, 0.0),
        RigidBody::Static,
        Collider::rectangle(800.0, 40.0),
        Friction::new(0.6),
    ));

    // 2. 튀어 오르는 공 (Dynamic)
    commands.spawn((
        Sprite {
            color: Color::srgb(0.95, 0.45, 0.25),
            custom_size: Some(Vec2::new(48.0, 48.0)),
            ..default()
        },
        Transform::from_xyz(-80.0, 180.0, 0.0),
        RigidBody::Dynamic,
        Collider::circle(24.0),
        Restitution::new(0.75),
        LinearDamping(0.2),
    ));

    // 3. 회전이 잠긴 플레이어 캡슐 (플랫포머 스타일)
    commands.spawn((
        Sprite {
            color: Color::srgb(0.2, 0.75, 0.9),
            custom_size: Some(Vec2::new(40.0, 64.0)),
            ..default()
        },
        Transform::from_xyz(80.0, 100.0, 0.0),
        RigidBody::Dynamic,
        Collider::capsule(18.0, 28.0),
        LockedAxes::ROTATION_LOCKED,
        Friction::new(0.0), // 벽에 붙는 현상 방지
        GravityScale(1.2),
    ));
}
```

### 2.4 자주 함께 쓰는 물리 속성 컴포넌트

- `Restitution::new(0.0..=1.0)`: 탄성(반발 계수). `0.0`은 전혀 튀지 않고, `1.0`은 에너지를 보존합니다.
- `Friction::new(0.0..)`: 표면 마찰 계수. 플랫포머 캐릭터가 수직 벽에 붙지 않게 하려면 `0.0`으로 설정합니다.
- `GravityScale(f32)`: 엔티티별 중력 배수. `0.0`이면 무중력(탑다운 슈터나 우주선), `2.0`이면 더 무거운 낙하감을 만듭니다.
- `LinearDamping(f32)` / `AngularDamping(f32)`: 공기 저항과 회전 감쇠.
- `LockedAxes::ROTATION_LOCKED`: 캐릭터가 충돌 후 넘어지거나 구르지 않도록 회전을 고정합니다.
- `Mass(f32)` / `ColliderDensity(f32)`: 질량 또는 밀도를 직접 지정합니다.

---

## 3. 힘, 충격량, 속도 제어

물리 기반 이동 방식은 크게 세 가지로 나뉩니다. 게임 장르에 맞게 선택해야 조작감이 자연스럽습니다.

| 제어 방식 | 컴포넌트 | 특성 | 추천 상황 |
| --- | --- | --- | --- |
| 속도 직접 제어 | `LinearVelocity` | 즉각 반응, 정밀한 조작 | 플랫포머, 탑다운 액션 |
| 지속적인 힘 | `ExternalForce` | 가속도 기반, 관성이 큼 | 우주선, 자동차, 바람/자기장 |
| 일회성 충격 | `ExternalImpulse` | 순간적인 속도 변화 | 점프, 폭발 넉백, 대시 |

다음 시스템은 좌우 이동에는 속도를, 점프에는 충격량을 적용하는 전형적인 플랫포머 이동 로직입니다.

```rust
#[derive(Component)]
struct Player;

fn player_movement(
    keyboard: Res<ButtonInput<KeyCode>>,
    mut query: Query<&mut LinearVelocity, With<Player>>,
) {
    let Ok(mut velocity) = query.get_single_mut() else {
        return;
    };

    let mut dir = 0.0;
    if keyboard.pressed(KeyCode::KeyA) || keyboard.pressed(KeyCode::ArrowLeft) {
        dir -= 1.0;
    }
    if keyboard.pressed(KeyCode::KeyD) || keyboard.pressed(KeyCode::ArrowRight) {
        dir += 1.0;
    }

    let move_speed = 280.0;
    velocity.x = dir * move_speed;
}

fn player_jump(
    keyboard: Res<ButtonInput<KeyCode>>,
    mut commands: Commands,
    query: Query<Entity, With<Player>>,
) {
    if keyboard.just_pressed(KeyCode::Space) {
        if let Ok(entity) = query.get_single() {
            // 점프는 매 프레임이 아니라 입력 순간 한 번만 충격량 적용
            commands.entity(entity).insert(ExternalImpulse::new(Vec2::new(0.0, 480.0)));
        }
    }
}
```

> [!WARNING]
> `ExternalForce`는 기본적으로 **매 스텝 누적**됩니다. 지속적인 힘을 적용하는 시스템을 만들 때는 `.with_persistence(false)` 옵션을 사용하거나, 힘이 끝났을 때 `force.clear()`를 호출하지 않으면 가속도가 무한히 커집니다.

---

## 4. 충돌 이벤트와 센서(`Sensor`)

### 4.1 `CollisionStarted` / `CollisionEnded` 이벤트

Avian은 두 콜라이더가 닿거나 떨어질 때 Bevy 이벤트를 발행합니다. `EventReader`로 구독하면 대미지 판정, 코인 획득, 착지 사운드 재생 등을 깔끔하게 분리할 수 있습니다.

```rust
#[derive(Component)]
struct Bullet;

#[derive(Component)]
struct Enemy {
    hp: i32,
}

fn handle_bullet_hits(
    mut commands: Commands,
    mut collision_events: EventReader<CollisionStarted>,
    bullets: Query<(), With<Bullet>>,
    mut enemies: Query<&mut Enemy>,
) {
    for CollisionStarted(a, b) in collision_events.read() {
        let pair = if bullets.contains(*a) && enemies.contains(*b) {
            Some((*a, *b))
        } else if bullets.contains(*b) && enemies.contains(*a) {
            Some((*b, *a))
        } else {
            None
        };

        let Some((bullet_entity, enemy_entity)) = pair else {
            continue;
        };

        commands.entity(bullet_entity).despawn_recursive();

        if let Ok(mut enemy) = enemies.get_mut(enemy_entity) {
            enemy.hp -= 10;
            if enemy.hp <= 0 {
                commands.entity(enemy_entity).despawn_recursive();
            }
        }
    }
}
```

> [!IMPORTANT]
> `CollisionStarted(a, b)`에서 두 엔티티의 순서는 **보장되지 않습니다**. 항상 `(a, b)`와 `(b, a)` 양쪽 경우를 모두 확인하는 헬퍼 함수를 만들어 두면 미묘한 판정 누락 버그를 예방할 수 있습니다.

### 4.2 센서(`Sensor`) 콜라이더

동전, 체크포인트, 함정 트리거, 플레이어 발밑 접지 센서처럼 **물리적 반발 없이 겹침만 감지**하고 싶다면 `Sensor` 마커 컴포넌트를 추가합니다.

```rust
commands.spawn((
    Sprite {
        color: Color::srgb(1.0, 0.85, 0.2),
        custom_size: Some(Vec2::new(28.0, 28.0)),
        ..default()
    },
    Transform::from_xyz(150.0, -180.0, 0.0),
    Collider::circle(14.0),
    Sensor,
    Name::new("Coin"),
));
```

센서는 `RigidBody`가 없어도 `CollisionStarted`/`CollisionEnded` 이벤트를 정상적으로 발생시킵니다. 단, 움직이는 캐릭터의 자식 엔티티로 발밑 접지 센서를 붙일 때는 부모 `RigidBody`와 함께 움직이며 충돌 이벤트를 감지하게 됩니다.

---

## 5. 충돌 레이어(`CollisionLayers`) 필터링

플레이어 총알이 플레이어 자신과 부딪히거나, 적들끼리 끼이는 문제를 막으려면 `PhysicsLayer` 매크로와 `CollisionLayers` 컴포넌트를 사용합니다.

```rust
#[derive(PhysicsLayer, Clone, Copy, Debug, Default, PartialEq, Eq)]
enum GameLayer {
    #[default]
    Default,
    Player,
    Enemy,
    PlayerBullet,
    EnemyBullet,
    Ground,
}

fn spawn_with_layers(mut commands: Commands) {
    // 플레이어: 지형, 적, 적 총알과만 충돌
    commands.spawn((
        RigidBody::Dynamic,
        Collider::circle(16.0),
        CollisionLayers::new(
            GameLayer::Player,
            [GameLayer::Ground, GameLayer::Enemy, GameLayer::EnemyBullet],
        ),
    ));

    // 플레이어 총알: 지형, 적과만 충돌 (플레이어와 무시)
    commands.spawn((
        RigidBody::Dynamic,
        Collider::circle(5.0),
        Sensor,
        CollisionLayers::new(
            GameLayer::PlayerBullet,
            [GameLayer::Ground, GameLayer::Enemy],
        ),
    ));
}
```

`CollisionLayers::new(memberships, filters)`에서 두 콜라이더가 실제로 충돌하려면 **A의 membership이 B의 filter에 포함되고, 동시에 B의 membership이 A의 filter에 포함**되어야 합니다.

---

## 6. 공간 쿼리(`SpatialQuery`): 레이캐스트와 접지 판정

이벤트 외에 특정 순간에 "이 방향으로 쏘면 무엇이 가장 먼저 맞는가?"를 즉시 묻는 기능을 **공간 쿼리(Spatial Query)**라고 합니다. Bevy 시스템 파라미터로 `SpatialQuery`를 주입받으면 됩니다.

```rust
fn check_line_of_sight(
    spatial_query: SpatialQuery,
    enemy_query: Query<(Entity, &Transform), With<Enemy>>,
    player_query: Query<Entity, With<Player>>,
) {
    let Ok(player_entity) = player_query.get_single() else {
        return;
    };

    for (enemy_entity, transform) in &enemy_query {
        let origin = transform.translation.truncate();
        let direction = Dir2::X; // 오른쪽 방향 시야 검사
        let max_distance = 300.0;

        let filter = SpatialQueryFilter::default().with_excluded_entities([enemy_entity]);

        if let Some(hit) = spatial_query.cast_ray(origin, direction, max_distance, true, &filter) {
            if hit.entity == player_entity {
                info!("적이 플레이어를 발견했습니다! 거리: {:.1}", hit.distance);
            }
        }
    }
}
```

### 6.1 자주 쓰는 공간 쿼리 메서드

| 메서드 | 용도 | 반환값 |
| --- | --- | --- |
| `cast_ray` | 가장 가까운 단일 충돌 검출 (총알 히트스캔, 시야) | `Option<RayHitData>` |
| `cast_ray_predicate` | 조건에 맞는 첫 번째 충돌 검출 | `Option<RayHitData>` |
| `ray_hits` | 관통하는 모든 충돌 목록 | `Vec<RayHitData>` |
| `cast_shape` | 원/박스 등 부피를 가진 쉐이프 캐스트 (접지 판정) | `Option<ShapeHitData>` |
| `point_intersections` | 특정 좌표에 겹치는 콜라이더 목록 (마우스 피킹) | `Vec<Entity>` |

---

## 7. 흔한 실수와 최적화 팁

1. **고속 투사체 터널링**: 총알 속도가 매우 빠르면 한 프레임 만에 얇은 벽을 통과해 버릴 수 있습니다. `SweptCcd::default()`를 총알에 추가하거나 `SubstepCount(6)` 이상으로 서브스텝을 늘리세요.
2. **프레임레이트 의존 코드**: `Update`에서 `velocity += gravity * time.delta_seconds()`처럼 물리 값을 직접 적분하면 프레임이 떨어질 때 점프 높이가 달라집니다. 물리 업데이트는 항상 `FixedUpdate`와 Avian 컴포넌트에 맡기세요.
3. **비정상적인 스케일(`Transform.scale`)**: 콜라이더를 가진 엔티티에 비균일 스케일을 주면 충돌 연산이 불안정해집니다. 가능한 한 `Collider::rectangle(w, h)` 크기로 직접 맞추고 `scale`은 `Vec3::ONE`을 유지하세요.
4. **디버그 빌드 성능**: 물리 시뮬레이션은 수학 연산이 많으므로 `Cargo.toml`의 `[profile.dev.package."*"] opt-level = 3` 설정을 켜두면 개발 중에도 쾌적한 프레임레이트를 유지할 수 있습니다.

---

## 요약

- Avian(`avian2d` / `avian3d`)은 ECS 네이티브 물리 엔진으로, 모든 물리 상태가 Bevy 컴포넌트로 표현되어 `Query`로 즉시 제어할 수 있습니다.
- `RigidBody::Dynamic`, `Static`, `Kinematic`을 용도에 맞게 선택하고, `Collider`와 `Friction`/`Restitution`/`LockedAxes`를 조합합니다.
- `CollisionStarted`/`CollisionEnded` 이벤트는 엔티티 순서가 보장되지 않으므로 양방향 매칭이 필수입니다.
- `Sensor`는 물리적 반발 없이 겹침을 감지하며, `CollisionLayers`로 불필요한 충돌 쌍을 걸러냅니다.
- `SpatialQuery`의 레이캐스트와 쉐이프 캐스트는 시야 검사, 히트스캔, 정밀한 접지 판정에 매우 유용합니다.

## 연습문제

1. **플랫포머 접지 판정 개선**: `player_jump` 예제에 발밑 `cast_shape` 또는 `Sensor` 기반 접지 체크를 추가해 공중에서는 2단 점프가 되지 않도록 제한해 보세요.
2. **수집 가능한 코인 시스템**: `Sensor`를 가진 코인 5개를 배치하고, 플레이어가 닿으면 코인이 사라지며 `Score(u32)` 리소스가 증가하는 시스템을 구현해 보세요.
3. **충돌 레이어 설계**: `Player`, `Enemy`, `PlayerBullet`, `EnemyBullet`, `Wall` 5개의 레이어를 정의해 아군 오사 방지와 벽 관통 방지가 모두 작동하도록 설정하세요.
4. **마우스 레이저 피킹**: 커서 월드 좌표를 구한 뒤 `SpatialQuery::point_intersections`로 클릭한 동적 상자에 위쪽 `ExternalImpulse`를 가하는 간단한 장난감을 만들어 보세요.

---

[◀ 이전: 11장. 에셋 시스템과 비동기 리소스](ch11-에셋시스템과비동기리소스.md) | [📖 목차](00-목차.md) | [다음: 13장. 애니메이션과 오디오 ▶](ch13-애니메이션과오디오.md)
