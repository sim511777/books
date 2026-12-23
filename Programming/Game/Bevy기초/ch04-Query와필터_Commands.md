# 4장. Query와 필터, Commands

[◀ 이전: Entity, Component, System 기초](ch03-Entity_Component_System기초.md) | [📖 목차](00-목차.md) | [다음: Resource와 Event, State 관리 ▶](ch05-Resource와Event_State관리.md)

---

Bevy ECS의 실질적인 생산성은 **Query**로 원하는 데이터를 정확하게 조회하고, **Filter**로 불필요한 순회를 배제하며, **Commands**로 월드 구조를 안전하게 변경하는 흐름에서 나옵니다. 이 장에서는 Bevy 0.15+ 기준으로 `Query`의 동작 원리, 변경 감지 필터(`Added`, `Changed`), 충돌하는 가변 쿼리를 다루는 `ParamSet`, 그리고 지연 실행(Deferred Execution) 기반의 `Commands`를 실전 코드와 함께 익힙니다.

---

## 4.1 Query의 구조와 타입 매개변수

`Query<'w, 's, D, F>`는 두 개의 핵심 타입 매개변수를 가집니다.

- **`D` (`QueryData`)**: 읽어오거나 수정할 컴포넌트 튜플 (예: `(&Transform, &mut Velocity)`)
- **`F` (`QueryFilter`)**: 반환 대상 엔티티를 거르는 조건 (생략 시 `()`, 예: `(With<Player>, Without<Dead>)`)

컴포넌트 조회 시 불변 참조(`&T`), 가변 참조(`&mut T`), 선택적 참조(`Option<&T>`), 엔티티 ID(`Entity`), 변경 메타데이터(`Ref<T>`)를 자유롭게 조합할 수 있습니다.

```rust
use bevy::prelude::*;

#[derive(Component)]
struct Player;

#[derive(Component)]
struct Enemy;

#[derive(Component)]
struct Health {
    current: i32,
    max: i32,
}

#[derive(Component)]
struct Velocity(Vec2);

#[derive(Component)]
struct Shield(i32);

fn inspect_units(
    query: Query<(Entity, &Transform, &Health, Option<&Shield>), Without<Enemy>>,
) {
    for (entity, transform, health, shield) in &query {
        let shield_val = shield.map_or(0, |s| s.0);
        info!(
            "엔티티 {:?} | 위치 {:?} | HP {}/{} | 보호막 {}",
            entity, transform.translation.truncate(), health.current, health.max, shield_val
        );
    }
}
```

> [!TIP]
> Bevy 0.15에서는 `query.iter()` 대신 `&query`, `query.iter_mut()` 대신 `&mut query`로 간결하게 순회할 수 있습니다. 단, 내부에서 가변/불변 참조를 구분하려면 `&query` / `&mut query`를 명시하는 습관이 좋습니다.

### 주요 Query 메서드 비교

| 메서드 | 용도 | 실패 시 동작 |
| :--- | :--- | :--- |
| `iter()` / `&query` | 모든 매칭 엔티티 불변 순회 | 0개면 빈 반복자 |
| `iter_mut()` / `&mut query` | 모든 매칭 엔티티 가변 순회 | 0개면 빈 반복자 |
| `get(entity)` / `get_mut(entity)` | 특정 `Entity` 1건 조회 | `Err(QueryEntityError)` 반환 |
| `get_single()` / `get_single_mut()` | 엔티티가 정확히 1개일 때 조회 | 0개 또는 2개 이상이면 `Err` |
| `single()` / `single_mut()` | 정확히 1개임을 보장하고 조회 | 조건 위반 시 **패닉(panic)** |
| `is_empty()` | 매칭 엔티티 존재 여부 확인 | `bool` 반환 |
| `iter_combinations()` | 중복 없는 쌍(pair) 순회 | 충돌 체크 등에 유용 |

```rust
fn check_player_status(query: Query<&Health, With<Player>>) {
    match query.get_single() {
        Ok(health) => info!("플레이어 체력: {}/{}", health.current, health.max),
        Err(e) => warn!("플레이어 단일 조회 실패: {e}"),
    }
}
```

> [!NOTE]
> Bevy 0.15+에서는 시스템 매개변수 레벨에서 `Single<&Health, With<Player>>`를 사용할 수도 있습니다. 매칭되는 엔티티가 정확히 1개가 아니면 해당 시스템 실행이 자동으로 건너뛰어지므로(panic 없이 스킵), 보일러플레이트 `if let Ok(...)`를 크게 줄일 수 있습니다.

---

## 4.2 Query Filter: With, Without, Or, Added, Changed

필터(`QueryFilter`)는 **데이터를 빌리지(borrow) 않고** 조건만 검사합니다. 예를 들어 `With<Player>`는 `Player` 마커 컴포넌트가 붙어 있는지 여부만 아키타입(Archetype) 단위로 걸러내므로 성능상 매우 유리합니다.

### 구조적 필터: `With`, `Without`, `Or`

- `With<T>`: `T` 컴포넌트를 **가진** 엔티티만 포함
- `Without<T>`: `T` 컴포넌트를 **가지지 않은** 엔티티만 포함
- `Or<(A, B)>`: 필터 `A` 또는 `B` 중 하나 이상 만족하면 포함 (튜플의 기본 조합은 AND)

```rust
#[derive(Component)]
struct Poisoned;

#[derive(Component)]
struct Burning;

#[derive(Component)]
struct Immune;

fn apply_status_damage(
    mut query: Query<
        (&mut Health, Option<&Poisoned>, Option<&Burning>),
        (Or<(With<Poisoned>, With<Burning>)>, Without<Immune>),
    >,
) {
    for (mut health, poisoned, burning) in &mut query {
        let mut dmg = 0;
        if poisoned.is_some() {
            dmg += 2;
        }
        if burning.is_some() {
            dmg += 5;
        }
        health.current = (health.current - dmg).max(0);
    }
}
```

### 변경 감지(Change Detection) 필터: `Added`, `Changed`

Bevy는 모든 컴포넌트 인스턴스에 내부적으로 `Tick` 번호를 기록합니다. 이를 이용해 특정 컴포넌트가 **새로 추가되었거나 수정된 엔티티만** 효율적으로 골라낼 수 있습니다.

- `Added<T>`: 이번 시스템의 마지막 실행 이후 `T`가 새로 추가된 엔티티
- `Changed<T>`: 이번 시스템의 마지막 실행 이후 `T`가 추가되었거나 **`DerefMut`로 가변 접근된** 엔티티

```rust
fn on_health_changed(
    query: Query<(Entity, &Health), Changed<Health>>,
) {
    for (entity, health) in &query {
        info!("HP 변경 감지: {:?} -> {}/{}", entity, health.current, health.max);
    }
}

fn on_enemy_spawned(
    query: Query<(Entity, &Transform), Added<Enemy>>,
) {
    for (entity, transform) in &query {
        info!("새 적 스폰됨: {:?} at {:?}", entity, transform.translation);
    }
}
```

> [!WARNING]
> **가변 참조를 얻기만 해도 `Changed<T>`가 참이 됩니다.**
> 아래 코드처럼 실제 값이 바뀌지 않아도 `&mut Health`를 역참조해 대입하면 변경 틱이 갱신됩니다. 불필요한 변경 감지를 막으려면 조건을 먼저 검사한 뒤 수정하거나, `bevy::ecs::change_detection::DetectChanges::bypass_change_detection` 대신 **값이 실제로 달라졌을 때만 대입**하세요.

```rust
fn heal_if_needed(mut query: Query<&mut Health>) {
    for mut health in &mut query {
        // 나쁜 예: health.current = (health.current + 10).min(health.max);
        // 좋은 예: 실제로 값이 증가할 때만 가변 대입
        let next = (health.current + 10).min(health.max);
        if next != health.current {
            health.current = next;
        }
    }
}
```

또한 `Ref<T>`를 `QueryData`에 넣으면 쿼리 자체에서 필터링하지 않고도 순회 도중 `is_added()`, `is_changed()`를 개별적으로 확인할 수 있습니다.

---

## 4.3 쿼리 충돌(B0001)과 ParamSet

한 시스템 안에서 같은 컴포넌트에 대해 **`&mut T`와 `&T`(또는 `&mut T`와 `&mut T`)가 동시에 겹칠 수 있는 두 개의 `Query`**를 선언하면 Bevy는 실행 시점에 `B0001` 패닉을 발생시킵니다. Rust의 대여 규칙(가변 참조의 배타성)을 런타임에 ECS 수준에서 지키기 위해서입니다.

### 해결 방법 1: `With` / `Without`으로 서로소(Disjoint) 보장

두 쿼리가 절대 같은 엔티티를 가리키지 않는다는 것을 타입 수준으로 증명합니다.

```rust
// Player와 Enemy가 같은 엔티티에 동시에 붙지 않는다는 가정 대신,
// Without 필터로 서로소 집합임을 Bevy 스케줄러에 명시합니다.
fn resolve_player_enemy_overlap(
    mut player_q: Query<&mut Transform, (With<Player>, Without<Enemy>)>,
    enemy_q: Query<&Transform, (With<Enemy>, Without<Player>)>,
) {
    let Ok(mut player_tf) = player_q.get_single_mut() else {
        return;
    };
    for enemy_tf in &enemy_q {
        if player_tf.translation.distance(enemy_tf.translation) < 20.0 {
            player_tf.translation.x -= 2.0;
        }
    }
}
```

### 해결 방법 2: `ParamSet`으로 순차 접근

동일한 컴포넌트 집합을 여러 쿼리로 다뤄야 하지만 서로소를 증명하기 어려운 경우 `ParamSet`을 사용합니다. `p0()`, `p1()`을 호출해 **한 번에 하나의 쿼리만** 대여합니다.

```rust
fn sync_and_log(
    mut set: ParamSet<(
        Query<&mut Transform, With<Velocity>>,
        Query<&Transform>,
    )>,
) {
    // 1단계: 가변 쿼리 사용
    for mut tf in &mut set.p0() {
        tf.translation.y += 1.0;
    }

    // 2단계: p0()의 빌림이 끝난 뒤 불변 쿼리 사용
    let count = set.p1().iter().count();
    info!("전체 Transform 보유 엔티티 수: {count}");
}
```

### 해결 방법 3: `iter_combinations_mut`로 쌍(Pair) 순회

엔티티들끼리 서로 충돌을 검사하고 위치를 밀어내는 등 같은 쿼리 내의 두 엔티티를 동시에 수정할 때는 `iter_combinations_mut()`를 사용합니다.

```rust
fn separate_overlapping_enemies(
    mut query: Query<&mut Transform, With<Enemy>>,
) {
    let mut iter = query.iter_combinations_mut();
    while let Some([mut a, mut b]) = iter.fetch_next() {
        let delta = a.translation - b.translation;
        let dist = delta.length();
        if dist > 0.0 && dist < 30.0 {
            let push = delta.normalize() * (30.0 - dist) * 0.5;
            a.translation += push;
            b.translation -= push;
        }
    }
}
```

---

## 4.4 Commands와 지연 실행(Deferred Execution)

시스템 실행 중에는 여러 시스템이 워커 스레드에서 병렬로 `World`의 컴포넌트를 읽고 씁니다. 만약 이 와중에 어떤 시스템이 엔티티를 즉시 생성하거나 삭제하면 아키타입 테이블의 메모리 레이아웃이 바뀌어 다른 시스템의 참조가 무효화됩니다.

이를 막기 위해 `Commands`는 모든 구조 변경 요청을 **큐(Queue)에 적재**해 두었다가, 스케줄 내의 동기화 지점(`ApplyDeferred`)에서 **단일 스레드로 한꺼번에 적용**합니다.

```mermaid
flowchart LR
    A["System A: commands.spawn(...)"] --> Q["Command Queue (지연 큐)"]
    B["System B: commands.entity(e).despawn()"] --> Q
    Q --> S["ApplyDeferred (동기화 지점)"]
    S --> W["World에 실제 반영"]
    W --> C["다음 System C에서 조회 가능"]
```

### 주요 Commands 연산

| 연산 | 설명 |
| :--- | :--- |
| `commands.spawn(bundle)` | 새 엔티티를 생성하고 `EntityCommands` 반환 |
| `commands.entity(e).insert(comp)` | 기존 엔티티에 컴포넌트 추가/덮어쓰기 |
| `commands.entity(e).remove::<T>()` | 기존 엔티티에서 컴포넌트 제거 |
| `commands.entity(e).despawn()` | 엔티티 단일 삭제 |
| `commands.entity(e).despawn_recursive()` | 엔티티와 모든 자식(Children) 일괄 삭제 |
| `commands.insert_resource(res)` | 리소스 추가/교체 |
| `commands.remove_resource::<R>()` | 리소스 제거 |

```rust
#[derive(Component)]
struct Lifetime(Timer);

#[derive(Component)]
struct Bullet;

fn spawn_bullet(mut commands: Commands) {
    let bullet_id = commands
        .spawn((
            Bullet,
            Transform::from_xyz(0.0, 0.0, 0.0),
            Velocity(Vec2::new(400.0, 0.0)),
            Lifetime(Timer::from_seconds(2.0, TimerMode::Once)),
        ))
        .id();

    info!("탄환 스폰 예약 완료: {:?}", bullet_id);
}

fn cleanup_expired_bullets(
    mut commands: Commands,
    time: Res<Time>,
    mut query: Query<(Entity, &mut Lifetime), With<Bullet>>,
) {
    for (entity, mut lifetime) in &mut query {
        lifetime.0.tick(time.delta());
        if lifetime.0.finished() {
            commands.entity(entity).despawn_recursive();
        }
    }
}
```

> [!IMPORTANT]
> `commands.spawn(...)`이 반환하는 `Entity` ID는 즉시 할당되지만, **실제 컴포넌트가 월드에 기록되는 시점은 지연 적용 이후**입니다. 따라서 같은 시스템 안에서 방금 `spawn()`한 엔티티를 `query.get(id)`로 조회하면 반드시 `Err`가 반환됩니다.

---

## 4.5 실전 예제: 웨이브 스폰과 데미지 처리

지금까지 배운 `Query`, `Filter`, `Commands`를 하나로 묶어 콘솔로 확인할 수 있는 작은 시뮬레이션 예제입니다.

```rust
use bevy::prelude::*;

#[derive(Component)]
struct Enemy;

#[derive(Component)]
struct Health(i32);

#[derive(Component)]
struct Poisoned;

#[derive(Resource)]
struct WaveTimer(Timer);

fn main() {
    App::new()
        .add_plugins(MinimalPlugins)
        .insert_resource(WaveTimer(Timer::from_seconds(1.0, TimerMode::Repeating)))
        .add_systems(Update, (spawn_wave, apply_poison, despawn_dead).chain())
        .run();
}

fn spawn_wave(
    mut commands: Commands,
    time: Res<Time>,
    mut timer: ResMut<WaveTimer>,
) {
    if timer.0.tick(time.delta()).just_finished() {
        let id = commands.spawn((Enemy, Health(30), Poisoned)).id();
        info!("[스폰] 적 {:?} 생성 예약 (HP: 30)", id);
    }
}

fn apply_poison(
    time: Res<Time>,
    mut query: Query<(Entity, &mut Health), (With<Enemy>, With<Poisoned>)>,
) {
    let tick_dmg = (10.0 * time.delta_secs()).ceil() as i32;
    if tick_dmg == 0 {
        return;
    }
    for (entity, mut hp) in &mut query {
        hp.0 -= tick_dmg;
        if hp.0 <= 0 {
            info!("[독 데미지] 적 {:?} 사망 임박 (HP: {})", entity, hp.0);
        }
    }
}

fn despawn_dead(
    mut commands: Commands,
    query: Query<(Entity, &Health), (With<Enemy>, Changed<Health>)>,
) {
    for (entity, hp) in &query {
        if hp.0 <= 0 {
            commands.entity(entity).despawn_recursive();
            info!("[삭제] 적 {:?} 제거 예약", entity);
        }
    }
}
```

### 예상 실행 로그

```text
INFO [스폰] 적 0v1#4294967296 생성 예약 (HP: 30)
INFO [독 데미지] 적 0v1#4294967296 사망 임박 (HP: -1)
INFO [삭제] 적 0v1#4294967296 제거 예약
```

`.chain()`을 사용하면 Bevy는 `spawn_wave` → `apply_poison` → `despawn_dead` 순서로 시스템을 실행하며, `Commands`가 필요한 지점에 자동으로 `ApplyDeferred`를 삽입해 안전하게 데이터를 반영합니다.

---

## 4.6 흔한 실수와 모범 사례

1. **`despawn()` vs `despawn_recursive()`**: UI 요소나 캐릭터 모델처럼 자식 엔티티가 붙은 엔티티에 `despawn()`만 호출하면 고아(orphan) 엔티티가 남습니다. 계층 구조가 있을 수 있는 엔티티는 항상 `despawn_recursive()`를 우선 사용하세요.
2. **이미 삭제된 엔티티 재접근 주의**: 같은 프레임에 두 시스템이 동시에 같은 엔티티를 `despawn`하도록 예약하면 경고나 패닉이 날 수 있습니다. Bevy 0.15+에서 조건이 겹칠 수 있다면 삭제 전용 마커(`struct PendingDespawn;`)를 붙이고 프레임 끝 시스템 한 곳에서 일괄 정리하는 패턴이 깔끔합니다.
3. **큰 컴포넌트 vs 필터**: 조건 검사용 마커 컴포넌트는 필드 없는 유닛 구조체(`struct Enemy;`)로 만들고, `Query` 데이터 튜플이 아닌 `With<Enemy>` 필터에 넣으세요.

---

## 요약

- `Query<D, F>`는 가져올 데이터(`D`)와 필터 조건(`F`)을 분리해 안전하고 빠른 ECS 조회를 제공합니다.
- `With`, `Without`, `Or`는 구조적 필터이며, `Added`, `Changed`는 Tick 기반 변경 감지 필터입니다.
- 같은 컴포넌트에 대한 가변/불변 쿼리 충돌(`B0001`)은 `With`/`Without` 서로소 증명, `ParamSet`, 또는 `iter_combinations_mut`로 해결합니다.
- `Commands`는 구조 변경을 큐에 지연 기록하고 동기화 지점에서 일괄 적용하므로 병렬 시스템 실행의 안전성을 보장합니다.

---

## 연습문제

1. `Player` 컴포넌트와 `Enemy` 컴포넌트가 모두 존재할 때, `Enemy` 중에서 `Health`가 50 이하인 엔티티만 골라 `LowHealth` 마커 컴포넌트를 추가하는 시스템을 `Commands`와 `Without<LowHealth>` 필터를 이용해 작성해 보세요.
2. `Changed<Transform>` 필터를 사용해 엔티티의 위치가 실제로 변경될 때만 좌표를 출력하는 시스템을 만들고, 값을 덮어쓰지 않고 동일 값을 대입했을 때 로그가 찍히는지 확인해 보세요.
3. 한 시스템에서 모든 `Enemy`의 `Transform`을 읽으면서 동시에 `Player`의 `Transform`을 수정해야 합니다. `ParamSet` 버전과 `With`/`Without` 서로소 버전 두 가지로 모두 구현하고 차이를 비교해 보세요.
4. `PendingDespawn` 마커 컴포넌트를 도입해 여러 시스템이 중복 `despawn`을 호출하지 않도록 안전한 삭제 파이프라인을 설계해 보세요.

---

[◀ 이전: Entity, Component, System 기초](ch03-Entity_Component_System기초.md) | [📖 목차](00-목차.md) | [다음: Resource와 Event, State 관리 ▶](ch05-Resource와Event_State관리.md)
