# 3장. Entity, Component, System 기초

[◀ 이전: 2장. 프로젝트 셋업과 App 빌더](ch02-프로젝트셋업과App빌더.md) | [📖 목차](00-목차.md) | [다음: 4장. Query와 필터, Commands ▶](ch04-Query와필터_Commands.md)

---

2장에서 첫 번째 Bevy 앱을 실행해 보았습니다. 이제 Bevy의 심장부인 **Entity, Component, System(ECS)** 세 요소를 코드와 내부 메모리 구조 양쪽에서 깊이 이해할 차례입니다. 이 장을 마치면 데이터를 Bevy답게 설계하고, **Archetype/Table 저장소**의 특성을 고려해 효율적인 컴포넌트를 작성하며, Bevy 0.15+의 **Required Components**를 실무에서 자연스럽게 활용할 수 있게 됩니다.

---

## 3.1 Entity: 가벼운 고유 식별자

Bevy에서 **`Entity`**는 데이터가 들어 있는 객체가 아니라, `World` 안의 특정 엔티티를 가리키는 **64비트 식별자(핸들)**입니다. 내부적으로 두 개의 32비트 값으로 구성됩니다.

- **`index`**: 엔티티 메타데이터 배열의 슬롯 인덱스
- **`generation`**: 해당 슬롯이 몇 번째로 재사용되었는지를 나타내는 세대 번호

엔티티가 `despawn()`되면 해당 `index`는 자유 목록(free list)으로 돌아가고, 나중에 새 엔티티가 그 `index`를 재사용할 때 `generation`이 `1` 증가합니다. 따라서 이전 엔티티 ID를 들고 있더라도 이미 삭제된 엔티티임을 안전하게 판별할 수 있습니다.

### 3.1.1 엔티티 생성과 삭제

```rust
use bevy::prelude::*;

fn spawn_and_despawn(mut commands: Commands) {
    // 단일 컴포넌트 튜플로 엔티티 스폰
    let player_entity: Entity = commands
        .spawn((
            Name::new("Hero"),
            Transform::from_xyz(0.0, 0.0, 0.0),
        ))
        .id();

    info!("스폰 예약된 엔티티 ID: {player_entity:?}");

    // 필요 시 지연 삭제 예약
    commands.entity(player_entity).despawn();
}
```

> [!IMPORTANT]
> `commands.spawn(...)`은 즉시 `World`를 수정하지 않고 **명령 큐(Command Queue)에 예약**만 합니다. 하지만 `spawn()`이 반환하는 `.id()`는 실행 전에 미리 예약된 유효한 `Entity` ID이므로, 같은 시스템 안에서 부모-자식 연결이나 참조 저장에 바로 사용할 수 있습니다.

---

## 3.2 Component: 데이터와 의미의 단위

컴포넌트는 `#[derive(Component)]` 매크로를 붙인 일반 Rust 타입입니다. 설계 목적에 따라 보통 세 가지 패턴으로 분류합니다.

### 3.2.1 데이터 컴포넌트 (Data Component)

속성 값을 보유하는 구조체나 열거형입니다.

```rust
#[derive(Component, Debug, Clone, Copy)]
struct Velocity(Vec2);

#[derive(Component, Debug)]
struct Health {
    current: f32,
    max: f32,
}

#[derive(Component, Debug)]
struct Lifetime(Timer);
```

> [!TIP]
> Bevy에서는 `Vec2`를 그대로 컴포넌트로 등록하지 말고 `struct Velocity(Vec2);` 같은 **뉴타입(Newtype) 패턴**을 사용하세요. 나중에 "이동 속도(`Velocity`)"와 "가속도(`Acceleration`)"가 모두 `Vec2` 타입일 때 서로 충돌하지 않고 쿼리 의도가 명확해집니다.

### 3.2.2 마커 컴포넌트 (Marker Component)

필드가 전혀 없는 **영 크기 타입(ZST, Zero-Sized Type)** 구조체입니다. 메모리를 차지하지 않으면서 쿼리 필터(`With<Player>`, `Without<Enemy>`)로 엔티티를 정확하게 분류하는 태그 역할을 합니다.

```rust
#[derive(Component)]
struct Player;

#[derive(Component)]
struct Enemy;

#[derive(Component)]
struct Projectile;
```

### 3.2.3 저장소 전략: `Table` vs `SparseSet`

1장에서 본 아키텍처 다이어그램을 다시 떠올려 봅시다.

![Bevy ECS 아키텍처 개요](images/bevy-ecs-architecture.svg)

Bevy는 모든 컴포넌트를 기본적으로 **`Table` 저장소**에 배치합니다. 같은 컴포넌트 조합을 가진 엔티티끼리 하나의 **Archetype** 테이블을 공유하고, 각 컴포넌트가 연속 메모리 배열(SoA)에 저장되므로 순회 속도가 매우 빠릅니다.

하지만 어떤 컴포넌트가 **매 프레임 수천 번씩 추가되었다가 제거된다면** 이야기가 달라집니다. `Table` 저장소에서는 컴포넌트 하나가 추가·제거될 때마다 엔티티의 **모든 컴포넌트 데이터를 새 아키타입 테이블로 복사·이동**해야 하기 때문입니다.

이럴 때는 컴포넌트 정의에 **`SparseSet` 저장소**를 지정하면 아키타입 이동 없이 O(1)에 가깝게 추가·제거할 수 있습니다.

```rust
// 빈번히 붙었다 떨어지는 임시 상태는 SparseSet 저장소가 유리합니다.
#[derive(Component)]
#[component(storage = "SparseSet")]
struct Stunned(Timer);
```

| 저장소 | 메모리 배치 | 순회(Query) 속도 | 추가/제거 비용 | 적합한 컴포넌트 |
|--------|-------------|------------------|----------------|-----------------|
| **`Table` (기본)** | Archetype별 연속 배열 | 매우 빠름 | 중간 (테이블 간 이동) | `Transform`, `Velocity`, `Health`, `Sprite` |
| **`SparseSet`** | 희소 집합 해시/배열 | 보통 | 매우 빠름 (이동 없음) | `Stunned`, `Selected`, `Invincible` 등 단기 버프/태그 |

---

## 3.3 Required Components (Bevy 0.15+)

이전 버전의 Bevy에서는 연관된 컴포넌트 묶음을 스폰하기 위해 `Bundle`을 직접 정의해야 했습니다. Bevy 0.15+부터는 **`#[require(...)]`** 속성으로 컴포넌트가 요구하는 필수 컴포넌트를 직접 선언할 수 있습니다.

```rust
use bevy::prelude::*;

#[derive(Component, Default)]
struct Health {
    current: f32,
    max: f32,
}

#[derive(Component, Default)]
struct Velocity(Vec2);

// Actor를 스폰하면 Transform, Velocity, Health(custom_health)가 자동 부착됩니다!
#[derive(Component)]
#[require(
    Transform,
    Velocity,
    Health(default_actor_health),
)]
struct Actor;

fn default_actor_health() -> Health {
    Health {
        current: 100.0,
        max: 100.0,
    }
}

fn spawn_actor(mut commands: Commands) {
    // 기본값으로 스폰
    commands.spawn(Actor);

    // 필요한 컴포넌트만 명시적으로 덮어쓰기 가능
    commands.spawn((
        Actor,
        Velocity(Vec2::new(50.0, 0.0)),
        Health { current: 250.0, max: 250.0 },
    ));
}
```

이 방식이 강력한 이유는 다음과 같습니다.

1. **누락 방지**: `Actor`를 스폰하는 곳 어디에서든 `Transform`이나 `Health`를 빠뜨릴 일이 없습니다.
2. **유연한 오버라이드**: `commands.spawn((Actor, Velocity(...)))`처럼 명시적으로 넘긴 컴포넌트는 기본 생성자 대신 전달한 값이 그대로 적용됩니다.
3. **재사용성**: `Sprite`, `Camera2d`, `Mesh3d`, `Node` 등 Bevy 내장 컴포넌트들도 모두 이 메커니즘으로 동작합니다.

---

## 3.4 System: `World`를 변환하는 순수 함수

Bevy의 시스템은 **`SystemParam` 트레이트를 구현한 인자들만 받는 일반 Rust 함수**입니다.

자주 사용하는 핵심 시스템 파라미터는 다음과 같습니다.

| 파라미터 | 역할 | 예시 |
|----------|------|------|
| `Query<D, F>` | 조건에 맞는 엔티티의 컴포넌트 순회 | `Query<(&mut Transform, &Velocity), With<Projectile>>` |
| `Commands` | 엔티티 스폰/삭제, 컴포넌트 추가/제거 예약 | `mut commands: Commands` |
| `Res<T>` / `ResMut<T>` | 전역 리소스 읽기/쓰기 | `time: Res<Time>`, `mut score: ResMut<Score>` |
| `Local<T>` | 해당 시스템 내부에만 유지되는 상태 | `mut timer: Local<Timer>` |
| `EventReader<T>` / `EventWriter<T>` | 시스템 간 이벤트 수신/발송 | `mut ev: EventWriter<HitEvent>` |

### 3.4.1 병렬 실행과 가변 참조 충돌 주의

Bevy는 같은 스케줄 안의 시스템들을 가능한 한 병렬로 실행합니다. 따라서 **시스템 실행 순서는 기본적으로 비결정적(non-deterministic)**이며, 다음 두 가지 규칙이 적용됩니다.

1. **하나의 시스템 안**에서 같은 컴포넌트 타입을 두 번 `Query`하면서 하나 이상이 `&mut`이면, 런타임 패닉이 발생합니다(Rust의 에일리어싱 규칙 위반 방지).
   - 해결책: `Without<...>` 같은 **서로소(disjoint) 필터**를 추가하거나 `ParamSet`을 사용합니다(4장 참고).
2. **서로 다른 두 시스템**이 같은 컴포넌트에 `&mut` 접근을 요구하면, Bevy 스케줄러가 충돌을 감지해 자동으로 직렬화(순차 실행)합니다.

---

## 3.5 실전 예제: 움직이고 튕기는 블록 시뮬레이션

지금까지 배운 `Entity`, `Component`, `Required Components`, `System`, `Query`, `Commands`, `Time`을 모두 조합해 화면 안을 움직이며 벽에 튕기고 수명이 다하면 사라지는 미니 시뮬레이션을 만들어 봅시다.

```rust
use bevy::prelude::*;

const HALF_WIDTH: f32 = 380.0;
const HALF_HEIGHT: f32 = 220.0;

#[derive(Component)]
struct Velocity(Vec2);

#[derive(Component)]
struct Lifetime(Timer);

#[derive(Component)]
#[require(Sprite, Transform)]
struct MovingBlock;

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Startup, setup_scene)
        .add_systems(Update, (move_blocks, bounce_blocks, expire_blocks))
        .run();
}

fn setup_scene(mut commands: Commands) {
    commands.spawn(Camera2d);

    let configs = [
        (Vec3::new(-120.0, 40.0, 0.0), Vec2::new(180.0, 120.0), Color::srgb(0.95, 0.35, 0.35), 6.0),
        (Vec3::new(0.0, -30.0, 0.0), Vec2::new(-150.0, 190.0), Color::srgb(0.25, 0.80, 0.55), 9.0),
        (Vec3::new(140.0, 80.0, 0.0), Vec2::new(210.0, -140.0), Color::srgb(0.30, 0.60, 0.98), 12.0),
    ];

    for (pos, vel, color, secs) in configs {
        commands.spawn((
            MovingBlock,
            Sprite::from_color(color, Vec2::new(36.0, 36.0)),
            Transform::from_translation(pos),
            Velocity(vel),
            Lifetime(Timer::from_seconds(secs, TimerMode::Once)),
        ));
    }
}

fn move_blocks(time: Res<Time>, mut query: Query<(&mut Transform, &Velocity), With<MovingBlock>>) {
    let dt = time.delta_secs();
    for (mut transform, velocity) in &mut query {
        transform.translation.x += velocity.0.x * dt;
        transform.translation.y += velocity.0.y * dt;
    }
}

fn bounce_blocks(mut query: Query<(&mut Transform, &mut Velocity), With<MovingBlock>>) {
    for (mut transform, mut velocity) in &mut query {
        if transform.translation.x.abs() > HALF_WIDTH {
            transform.translation.x = transform.translation.x.clamp(-HALF_WIDTH, HALF_WIDTH);
            velocity.0.x *= -1.0;
        }
        if transform.translation.y.abs() > HALF_HEIGHT {
            transform.translation.y = transform.translation.y.clamp(-HALF_HEIGHT, HALF_HEIGHT);
            velocity.0.y *= -1.0;
        }
    }
}

fn expire_blocks(
    mut commands: Commands,
    time: Res<Time>,
    mut query: Query<(Entity, &mut Lifetime), With<MovingBlock>>,
) {
    for (entity, mut lifetime) in &mut query {
        lifetime.0.tick(time.delta());
        if lifetime.0.just_finished() {
            info!("블록 수명 종료 → 엔티티 삭제: {entity:?}");
            commands.entity(entity).despawn();
        }
    }
}
```

실행하면 세 개의 색깔 블록이 대각선으로 이동하다가 가상 경계에 부딪히면 튕기고, 각각 6초·9초·12초 뒤에 콘솔 로그를 남기며 사라집니다.

```text
2025-02-20T10:30:06.102114Z  INFO bevy_hello: 블록 수명 종료 → 엔티티 삭제: 1v1
2025-02-20T10:30:09.104832Z  INFO bevy_hello: 블록 수명 종료 → 엔티티 삭제: 2v1
2025-02-20T10:30:12.106029Z  INFO bevy_hello: 블록 수명 종료 → 엔티티 삭제: 3v1
```

---

## 3.6 흔한 실수와 베스트 프랙티스

- **단일 거대 컴포넌트(God Component) 피하기**: `PlayerData { hp, mp, speed, ammo, sprite_index, ... }`처럼 모든 데이터를 한 구조체에 몰아넣으면, 이동 시스템이 `ammo` 변경과 불필요하게 결합됩니다. **관심사별로 작은 컴포넌트**로 쪼개세요.
- **불필요한 `mut` 제거**: 쿼리에서 실제로 값을 바꾸지 않는다면 `&mut Velocity` 대신 `&Velocity`로 선언하세요. 불필요한 가변 접근은 Bevy 스케줄러의 병렬화 기회를 줄이고 변경 감지(`Changed<T>`)를 오작동시킵니다.
- **자주 바뀌는 태그는 `SparseSet`**: `Poisoned`, `Hovered`, `Selected`처럼 초당 여러 번 붙었다 떨어지는 마커는 `#[component(storage = "SparseSet")]`를 고려하세요.
- **명시적 순서 의존성 관리**: 위 예제에서 `move_blocks`와 `bounce_blocks`는 같은 `Update`에 등록되어 있습니다. 정확히 이동한 직후에 벽 충돌을 검사하려면 6장에서 배울 `.after(move_blocks)`를 지정해야 합니다.

---

## 요약

- **`Entity`**는 `index`와 `generation`으로 구성된 가벼운 64비트 식별자로, 삭제된 엔티티의 잘못된 재참조를 방지한다.
- **`Component`**는 데이터 컴포넌트(뉴타입 권장)와 마커 컴포넌트(ZST)로 나뉘며, 기본적으로 `Table` 저장소에 연속 배치되고 필요 시 `SparseSet` 저장소를 사용할 수 있다.
- Bevy 0.15+의 **Required Components(`#[require(...)]`)**를 사용하면 핵심 컴포넌트 하나만 스폰해도 의존 컴포넌트가 안전하게 자동 부착된다.
- **`System`**은 `Query`, `Commands`, `Res`, `Local` 등 `SystemParam`을 인자로 받는 일반 함수이며, 스케줄러가 접근 권한을 분석해 병렬 실행한다.

---

## 연습문제

1. 3.5절의 `bounce_blocks`가 벽에 부딪힐 때마다 블록의 크기가 아니라 **색상(`Sprite::color`)**이 랜덤하거나 순차적으로 바뀌도록 수정해 보세요.
2. `Lifetime`으로 블록이 사라지는 대신, 5초마다 새로운 `MovingBlock`을 화면 중앙 `(0.0, 0.0)`에 스폰하는 `spawn_periodic_block` 시스템을 추가해 보세요. (힌트: `Local<Timer>` 또는 `ResMut` 타이머 사용)
3. `MovingBlock`의 `#[require(...)]` 속성에 `Velocity(default_velocity)`를 추가하고, `setup_scene`에서 속도를 생략한 채 블록을 스폰해 기본 속도로 정상 이동하는지 확인해 보세요.
4. `Table` 저장소와 `SparseSet` 저장소의 차이를 "매 프레임 10,000개 엔티티의 위치를 갱신하는 `Position` 컴포넌트"와 "피격 시 0.2초간 붙었다 사라지는 `Flashing` 컴포넌트"에 비추어 비교 설명해 보세요.

---

[◀ 이전: 2장. 프로젝트 셋업과 App 빌더](ch02-프로젝트셋업과App빌더.md) | [📖 목차](00-목차.md) | [다음: 4장. Query와 필터, Commands ▶](ch04-Query와필터_Commands.md)
