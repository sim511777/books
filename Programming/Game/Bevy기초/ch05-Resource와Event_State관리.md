# 5장. Resource와 Event, State 관리

[◀ 이전: Query와 필터, Commands](ch04-Query와필터_Commands.md) | [📖 목차](00-목차.md) | [다음: 스케줄과 시스템 실행 순서 ▶](ch06-스케줄과시스템실행순서.md)

---

모든 데이터를 엔티티에 붙일 필요는 없습니다. 점수, 현재 웨이브 번호, 전역 타이머 같은 **싱글턴 상태**는 `Resource`가 어울리고, "적이 처치됨"이나 "플레이어가 피격됨" 같은 **일회성 신호**는 `Event`가 적합합니다. 그리고 타이틀 → 인게임 → 일시정지 → 게임오버 같은 **전체 흐름 전환**은 `States`로 깔끔하게 모델링합니다. 이 장에서는 세 가지 핵심 메커니즘을 현대적인 Bevy 0.15+ 패턴으로 다룹니다.

---

## 5.1 Resource: 월드 전역의 싱글턴 데이터

`Resource`는 월드 전체에 **타입당 단 하나의 인스턴스**만 존재하는 데이터입니다. `Res<T>`로 불변 참조하고, `ResMut<T>`로 가변 참조합니다.

### Resource 정의와 등록

```rust
use bevy::prelude::*;

#[derive(Resource, Debug, Default)]
struct Score {
    value: u32,
    high_score: u32,
}

#[derive(Resource, Debug)]
struct GameSettings {
    master_volume: f32,
    difficulty: f32,
}

impl Default for GameSettings {
    fn default() -> Self {
        Self {
            master_volume: 0.8,
            difficulty: 1.0,
        }
    }
}

fn main() {
    App::new()
        .add_plugins(MinimalPlugins)
        // Default를 구현한 리소스 초기화
        .init_resource::<Score>()
        // 직접 값을 지정해 등록
        .insert_resource(GameSettings {
            master_volume: 0.5,
            difficulty: 1.5,
        })
        .add_systems(Startup, print_initial_resources)
        .run();
}

fn print_initial_resources(score: Res<Score>, settings: Res<GameSettings>) {
    info!("초기 점수: {:?}, 설정: {:?}", *score, *settings);
}
```

### Resource 존재 여부 확인과 변경 감지

런타임에 동적으로 생성·삭제되는 리소스는 `Option<Res<T>>`로 안전하게 접근하거나, `resource_exists::<T>` 실행 조건(run condition)을 붙여 시스템 실행 자체를 제어할 수 있습니다. 또한 `Res<T>`도 컴포넌트와 동일하게 `is_changed()` / `is_added()` 메서드를 지원합니다.

```rust
fn log_score_change(score: Res<Score>) {
    if score.is_changed() && !score.is_added() {
        info!("점수 갱신: {} (최고 기록: {})", score.value, score.high_score);
    }
}

fn apply_bonus_if_active(bonus: Option<Res<DoubleScoreBonus>>, mut score: ResMut<Score>) {
    if bonus.is_some() {
        score.value += 20;
    } else {
        score.value += 10;
    }
}

#[derive(Resource)]
struct DoubleScoreBonus;
```

### Resource vs Single Entity 비교

| 기준 | `Resource` | 단일 마커 `Entity` (`Single`) |
| :--- | :--- | :--- |
| 대표 예시 | `Time`, `Score`, `GameSettings`, `Assets<T>` | `Player`, `MainCamera` |
| 공간 위치 / 계층 | 없음 | `Transform`, `Children` 등 컴포넌트 조합 가능 |
| 동적 추가/제거 | `Commands::insert_resource` / `remove_resource` | `spawn` / `despawn` |
| 쿼리 시스템 연동 | 별도 매개변수(`Res<T>`) | 다른 엔티티와 같은 `Query` 체계 사용 |

---

## 5.2 Event: 느슨한 결합의 메시징

시스템 A가 적을 처치했을 때 점수 시스템, 사운드 시스템, 파티클 시스템이 모두 직접 호출된다면 코드가 금방 강결합됩니다. Bevy의 `Event`는 **발행자(Writer)와 구독자(Reader)를 완전히 분리**해 줍니다.

### Event의 생명주기 (더블 버퍼링)

Bevy의 이벤트 큐는 내부적으로 **2프레임 동안 유지되는 더블 버퍼** 구조입니다.

```mermaid
flowchart LR
    F1["Frame N: EventWriter.send()"] --> B1["Buffer A에 기록"]
    B1 --> R1["Frame N의 EventReader 수신"]
    B1 --> R2["Frame N+1의 EventReader 수신"]
    R2 --> D["Frame N+2 시작 시 자동 폐기"]
```

이 구조 덕분에 발행 시스템이 수신 시스템보다 **나중에 실행되더라도** 다음 프레임에 이벤트를 놓치지 않고 읽을 수 있습니다.

### Event 정의, 발행, 수신

```rust
use bevy::prelude::*;

#[derive(Event, Debug, Clone)]
struct EnemyDefeated {
    entity: Entity,
    score_value: u32,
    position: Vec2,
}

#[derive(Resource, Default)]
struct Score(u32);

fn main() {
    App::new()
        .add_plugins(MinimalPlugins)
        .init_resource::<Score>()
        .add_event::<EnemyDefeated>()
        .add_systems(Update, (detect_defeat, add_score_on_defeat, log_defeat_fx))
        .run();
}

fn detect_defeat(mut writer: EventWriter<EnemyDefeated>) {
    // 실제 게임에서는 HP <= 0 조건에서 발행
    writer.send(EnemyDefeated {
        entity: Entity::PLACEHOLDER,
        score_value: 100,
        position: Vec2::new(120.0, 45.0),
    });
}

fn add_score_on_defeat(
    mut events: EventReader<EnemyDefeated>,
    mut score: ResMut<Score>,
) {
    for ev in events.read() {
        score.0 += ev.score_value;
        info!("점수 +{} -> 총점 {}", ev.score_value, score.0);
    }
}

fn log_defeat_fx(mut events: EventReader<EnemyDefeated>) {
    for ev in events.read() {
        info!("폭발 이펙트 재생: {:?} (대상 {:?})", ev.position, ev.entity);
    }
}
```

> [!TIP]
> Bevy 0.15+에서 **특정 엔티티를 대상으로 한 단발성 콜백**이 필요하다면 `Event`와 함께 **Observer(`Trigger<T>`, `commands.trigger(...)`)** 패턴도 활용할 수 있습니다. 전체 방송(broadcast) 성격이 강하고 여러 시스템이 프레임 단위로 배치 처리해야 하면 `EventWriter`/`EventReader`를, 클릭·피격 같은 특정 엔티티 반응에는 `Observer`를 선택하세요.

---

## 5.3 States: 게임 화면과 모드 전환

대부분의 게임은 다음과 같은 유한 상태 기계(FSM)를 가집니다.

```mermaid
stateDiagram-v2
    [*] --> MainMenu
    MainMenu --> Playing : Start 버튼
    Playing --> Paused : ESC 키
    Paused --> Playing : Resume
    Playing --> GameOver : HP == 0
    GameOver --> MainMenu : Retry
```

Bevy의 `States`는 이런 상태 전환을 타입 안전하게 표현하고, 상태 진입(`OnEnter`), 종료(`OnExit`), 특정 상태에서만 실행(`in_state`) 스케줄을 기본 제공합니다.

### States 정의와 전환

```rust
use bevy::prelude::*;

#[derive(States, Debug, Clone, Copy, Eq, PartialEq, Hash, Default)]
enum GameState {
    #[default]
    MainMenu,
    Playing,
    Paused,
    GameOver,
}

#[derive(Component)]
struct PlayingEntity;

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .init_state::<GameState>()
        .add_systems(OnEnter(GameState::MainMenu), setup_menu)
        .add_systems(OnEnter(GameState::Playing), setup_gameplay)
        .add_systems(OnExit(GameState::Playing), cleanup_gameplay)
        .add_systems(
            Update,
            (
                start_game_input.run_if(in_state(GameState::MainMenu)),
                toggle_pause.run_if(in_state(GameState::Playing).or(in_state(GameState::Paused))),
                gameplay_update.run_if(in_state(GameState::Playing)),
            ),
        )
        .run();
}

fn setup_menu() {
    info!("메인 메뉴 진입");
}

fn setup_gameplay(mut commands: Commands) {
    info!("게임 시작: 플레이어 스폰");
    commands.spawn((PlayingEntity, Name::new("Player")));
}

fn cleanup_gameplay(
    mut commands: Commands,
    query: Query<Entity, With<PlayingEntity>>,
) {
    info!("게임플레이 엔티티 정리");
    for entity in &query {
        commands.entity(entity).despawn_recursive();
    }
}

fn start_game_input(
    keys: Res<ButtonInput<KeyCode>>,
    mut next_state: ResMut<NextState<GameState>>,
) {
    if keys.just_pressed(KeyCode::Enter) {
        next_state.set(GameState::Playing);
    }
}

fn toggle_pause(
    keys: Res<ButtonInput<KeyCode>>,
    state: Res<State<GameState>>,
    mut next_state: ResMut<NextState<GameState>>,
) {
    if keys.just_pressed(KeyCode::Escape) {
        match state.get() {
            GameState::Playing => next_state.set(GameState::Paused),
            GameState::Paused => next_state.set(GameState::Playing),
            _ => {}
        }
    }
}

fn gameplay_update() {
    // Playing 상태일 때만 실행됨
}
```

> [!IMPORTANT]
> `next_state.set(...)`을 호출해도 **즉시 상태가 바뀌지 않습니다.** 다음 프레임의 `StateTransition` 스케줄에서 아래 순서대로 안전하게 전환됩니다.
> 1. `OnExit(OldState)` 실행
> 2. `OnTransition { exited: OldState, entered: NewState }` 실행
> 3. `OnEnter(NewState)` 실행

### `StateScoped`: 상태 종료 시 자동 정리

매 상태마다 `cleanup_*` 시스템을 직접 작성하는 것은 번거롭습니다. Bevy 0.15+에서는 상태 스코프 기능(`enable_state_scoped_entities`)을 켜고 엔티티에 `StateScoped(GameState::Playing)` 컴포넌트만 붙이면, **해당 상태를 벗어날 때 자동으로 `despawn_recursive()`**됩니다.

```rust
App::new()
    .add_plugins(DefaultPlugins)
    .init_state::<GameState>()
    .enable_state_scoped_entities::<GameState>()
    .add_systems(OnEnter(GameState::Playing), |mut commands: Commands| {
        commands.spawn((
            StateScoped(GameState::Playing),
            Name::new("StageEnemy"),
        ));
    })
    .run();
```

### `SubStates`: 계층적 하위 상태

`Playing` 상태 안에서만 존재하는 `CombatPhase`(`PlayerTurn` / `EnemyTurn`)나 `IsPaused` 같은 하위 상태가 필요할 때는 `SubStates`를 사용합니다.

```rust
#[derive(SubStates, Debug, Clone, Copy, Eq, PartialEq, Hash, Default)]
#[source(GameState = GameState::Playing)]
enum PlaySubState {
    #[default]
    Running,
    Cutscene,
}
```

`GameState`가 `Playing`이 아니면 `PlaySubState` 리소스 자체가 존재하지 않으므로, 잘못된 상태 조합(예: `MainMenu`인데 `Cutscene`)을 타입 수준에서 원천 차단할 수 있습니다.

---

## 5.4 흔한 실수와 모범 사례

1. **`EventReader`를 두 시스템에서 읽을 때**: 각 시스템은 독립된 커서(`Local<EventCursor<T>>`)를 갖기 때문에 **모든 Reader가 각자 모든 이벤트를 한 번씩** 읽습니다. "A 시스템이 읽었으니 B 시스템에서는 사라지겠지"라고 착각하지 마세요.
2. **Event를 영구 상태로 착각 금지**: Event는 2프레임 뒤 자동으로 사라집니다. 계속 유지해야 하는 값은 `Resource`나 `Component`에 저장하세요.
3. **일시정지 시 `OnExit(Playing)` 주의**: 위 예제처럼 `Playing`에서 `Paused`로 전환하면 `OnExit(Playing)`이 실행됩니다. 만약 `cleanup_gameplay`가 `OnExit(Playing)`에 걸려 있다면 **일시정지하는 순간 맵과 플레이어가 모두 지워집니다!** 이를 막으려면 `AppState`(MainMenu / InGame / GameOver)와 `SubStates`(Paused 여부)를 분리해 설계하는 것이 정석입니다.

> [!CAUTION]
> **자주 겪는 버그**: `Paused` 전환 시 `OnExit(GameState::Playing)`이 호출되어 게임 엔티티가 삭제되는 문제를 피하려면, 반드시 상위 상태(`AppState::InGame`)와 일시정지 상태(`SubStates` 또는 `PauseState`)를 분리하세요.

---

## 요약

- `Resource`는 월드 전체의 단일 데이터(`Time`, `Score`, 설정 등)를 표현하며 `Res`/`ResMut`로 접근합니다.
- `Event`는 더블 버퍼 기반의 2프레임 수명을 가진 메시징 메커니즘으로 시스템 간 결합도를 낮춥니다.
- `States`는 게임 흐름을 타입 안전한 상태 기계로 모델링하며 `OnEnter`, `OnExit`, `in_state`, `StateScoped`로 생명주기를 관리합니다.
- `Playing`과 `Paused`처럼 엔티티를 유지해야 하는 하위 상태는 `SubStates`로 분리하는 것이 안전합니다.

---

## 연습문제

1. `CoinCollected { amount: u32 }` 이벤트를 정의하고, 코인을 먹었을 때 `Score` 리소스를 증가시키는 시스템과 누적 코인 개수를 별도 `CoinCounter` 리소스에 기록하는 시스템 두 개를 작성해 보세요.
2. `AppState`(`Menu`, `InGame`, `GameOver`)와 `InGameState`(`Playing`, `Paused` — `SubStates`)를 분리해, 일시정지해도 `InGame` 엔티티가 삭제되지 않는 구조를 구현해 보세요.
3. `enable_state_scoped_entities::<AppState>()`를 활성화하고, `Menu` 상태의 안내 텍스트와 `InGame` 상태의 엔티티가 상태 전환 시 자동으로 정리되는지 확인하세요.
4. `Score` 리소스가 바뀔 때만 `is_changed()`를 이용해 최고 점수(`high_score`)를 갱신하고 로그를 남기는 시스템을 작성해 보세요.

---

[◀ 이전: Query와 필터, Commands](ch04-Query와필터_Commands.md) | [📖 목차](00-목차.md) | [다음: 스케줄과 시스템 실행 순서 ▶](ch06-스케줄과시스템실행순서.md)
