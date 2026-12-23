# 1장. Bevy와 ECS 개요

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 프로젝트 셋업과 App 빌더 ▶](ch02-프로젝트셋업과App빌더.md)

---

게임 엔진은 렌더링, 물리 시뮬레이션, 오디오, 입력 처리, 인공지능 등 서로 다른 도메인의 하위 시스템을 매 프레임(보통 초당 60~144회) 조화롭게 실행해야 하는 복잡한 실시간 소프트웨어입니다. **Bevy**는 이 문제를 전통적인 객체지향 상속(OOP) 대신 **데이터 지향 설계(Data-Oriented Design, DOD)**와 **ECS(Entity-Component-System)** 아키텍처, 그리고 **Rust**의 컴파일 타임 안전성으로 풀어낸 차세대 오픈소스 게임 엔진입니다.

이 장에서는 기존 OOP 게임 개발 방식이 왜 대규모 프로젝트에서 한계에 부딪히는지 살펴보고, ECS가 이를 어떻게 해결하는지, 그리고 Bevy만의 핵심 설계 철학과 내부 아키텍처를 이해합니다.

---

## 1.1 전통적인 OOP 게임 엔진의 한계

Unity, Unreal, Godot 같은 엔진을 처음 배우면 보통 `GameObject`나 `Node`를 상속받아 `Player`, `Enemy`, `Bullet`, `FlyingEnemy` 같은 클래스를 설계합니다. 작은 프로토타입에서는 직관적이지만, 기획이 복잡해지면 곧 세 가지 구조적 문제가 드러납니다.

### 1.1.1 상속 계층의 폭발 (다이아몬드 문제)

예를 들어 게임에 다음 개체들이 필요하다고 가정해 봅시다.

- **플레이어**: 위치, 이동, 체력, 인벤토리, 입력 제어
- **적(고블린)**: 위치, 이동, 체력, AI 제어
- **파괴 가능한 상자**: 위치, 체력 (이동 없음)
- **움직이는 발판**: 위치, 이동 (체력 없음)
- **투명한 트리거 영역**: 위치 (이동·체력 없음)

상속으로 표현하면 `Entity → MovableEntity → LivingEntity`처럼 수직 계층을 만들게 되는데, "움직이지만 체력이 없는 발판"이나 "움직이지 않지만 체력이 있는 상자"를 만나면 계층이 즉시 꼬이기 시작합니다. 결국 최상위 부모 클래스(`Actor`)가 모든 기능을 떠안는 **신 객체(God Object)** 안티패턴으로 흐르기 쉽습니다.

### 1.1.2 포인터 추적과 CPU 캐시 미스

OOP 객체는 보통 힙(heap) 메모리에 흩어져 할당됩니다. 매 프레임 10,000개의 개체를 이동시키면서 `entity.position += entity.velocity * dt`만 계산하려 해도, 각 객체가 힙에 흩어져 있고 그 안에 이름, 메시 포인터, AI 상태, 사운드 클립 등 **지금 당장 필요 없는 데이터**까지 섞여 있으면 CPU 캐시 라인(보통 64바이트)이 낭비되고 메모리 대역폭 병목이 발생합니다.

| 접근 방식 | 메모리 배치 | 10,000개 위치 갱신 시 캐시 효율 | 병렬화 난이도 |
|-----------|-------------|----------------------------------|---------------|
| **OOP (AoS, Array of Structures)** | `[Pos, Vel, HP, Name, ...]` 힙 분산 | 낮음 (캐시 미스 빈번) | 어려움 (공유 가변 상태) |
| **ECS (SoA, Structure of Arrays)** | `[Pos, Pos, ...]`, `[Vel, Vel, ...]` 연속 | 매우 높음 (선형 프리페칭) | 쉬움 (정적 권한 분석) |

### 1.1.3 Rust의 소유권 모델과의 충돌

Rust에서는 하나의 데이터에 대해 여러 가변 참조(`&mut T`)를 동시에 보유할 수 없습니다. OOP 스타일처럼 "부모가 자식을 참조하고, 자식이 부모와 다른 형제 객체를 동시에 가변 참조하는" 그래프 구조는 Rust에서 `Rc<RefCell<T>>`나 `Arc<Mutex<T>>`로 도배하게 만들어 런타임 패닉 위험과 코드 복잡성을 높입니다.

ECS는 모든 데이터를 단일 **`World`**가 소유하고, 시스템 함수가 **필요한 컴포넌트 슬라이스만 안전하게 빌려 쓰는** 구조이므로 Rust의 소유권 규칙과 완벽하게 맞물립니다.

---

## 1.2 ECS(Entity-Component-System) 핵심 개념

ECS는 게임 세계의 모든 요소를 **세 가지 직교(orthogonal) 개념**으로 분리합니다.

| 개념 | 역할 | Rust / Bevy에서의 표현 | 비유 |
|------|------|------------------------|------|
| **Entity (엔티티)** | 게임 객체의 고유 식별자 | `Entity` (`index` + `generation`) | 데이터베이스의 기본 키(Primary Key) |
| **Component (컴포넌트)** | 순수 데이터 조각 (로직 최소화) | `#[derive(Component)] struct` | 테이블의 컬럼(Column) |
| **System (시스템)** | 특정 컴포넌트 조합을 순회하는 함수 | 일반 Rust 함수 `fn my_system(...)` | SQL 쿼리 + 일괄 처리(Batch) 작업 |

```rust
use bevy::prelude::*;

// 1. Component: 순수 데이터만 정의합니다.
#[derive(Component)]
struct Position {
    x: f32,
    y: f32,
}

#[derive(Component)]
struct Velocity {
    x: f32,
    y: f32,
}

// 2. System: 필요한 컴포넌트와 리소스만 인자로 선언합니다.
fn move_system(time: Res<Time>, mut query: Query<(&mut Position, &Velocity)>) {
    let dt = time.delta_secs();
    for (mut pos, vel) in &mut query {
        pos.x += vel.x * dt;
        pos.y += vel.y * dt;
    }
}
```

이 짧은 코드에서 주목할 점이 세 가지 있습니다.

1. **합성(Composition) 중심 설계**: "움직이는 상자"를 만들고 싶다면 `Box`라는 클래스를 새로 상속할 필요 없이, 상자 엔티티에 `Velocity` 컴포넌트만 붙이면 즉시 `move_system`이 처리합니다.
2. **명시적인 데이터 의존성**: 함수 시그니처 `Query<(&mut Position, &Velocity)>`만 보아도 이 시스템이 `Position`을 수정하고 `Velocity`를 읽기만 한다는 사실이 컴파일 타임과 스케줄러에 모두 드러납니다.
3. **데이터와 동작의 분리**: `Position` 자체에는 `update()` 메서드가 없습니다. 덕분에 렌더링, 물리, 네트워크 동기화 시스템이 각자의 스케줄 단계에서 독립적으로 `Position`을 다룰 수 있습니다.

> [!NOTE]
> Bevy 0.15부터 `Time::delta_seconds()` 대신 더 간결한 `Time::delta_secs()` 메서드가 표준으로 사용됩니다. 이 책의 모든 예제는 Bevy 0.15+ 최신 API를 기준으로 작성됩니다.

### 1.2.1 OOP 설계 vs ECS 설계 직접 비교

같은 "플레이어와 적의 이동 및 피해 처리"를 OOP 방식과 ECS 방식으로 비교해 보면 사고방식의 차이가 뚜렷해집니다.

```text
[OOP 방식 — 객체가 데이터와 동작을 함께 소유]
class GameObject { position, sprite, update() }
  └── class Character extends GameObject { hp, speed, take_damage() }
        ├── class Player extends Character { read_input(), inventory }
        └── class Enemy extends Character { ai_state, patrol() }

[ECS 방식 — 평평한 데이터 조각과 독립된 시스템 함수]
Entity(플레이어) = Transform + Velocity + Health + Player + Sprite
Entity(적)       = Transform + Velocity + Health + Enemy + Sprite
Entity(상자)     = Transform + Health + Sprite          (이동 없음)
Entity(발판)     = Transform + Velocity + Sprite        (체력 없음)

System: move_system       → Query<(&mut Transform, &Velocity)>
System: player_input      → Query<&mut Velocity, With<Player>>
System: enemy_ai          → Query<&mut Velocity, With<Enemy>>
System: apply_damage      → Query<(&mut Health, ...)>
```

새로운 기획으로 **"움직이면서 폭발하는 상자"**가 추가되어도, ECS에서는 기존 코드를 전혀 뜯어고치지 않고 `Velocity`와 `Explosive` 컴포넌트만 상자 엔티티에 붙이면 됩니다.

### 1.2.2 창 없이 `World`만으로 ECS 직접 돌려보기

Bevy의 ECS(`bevy_ecs`)는 렌더링이나 창 관리와 완전히 분리된 독립 크레이트입니다. `App`과 `DefaultPlugins` 없이도 아래처럼 `World`와 `Schedule`을 직접 구동해 볼 수 있습니다.

```rust
use bevy::prelude::*;

#[derive(Component, Debug)]
struct Position(Vec2);

#[derive(Component, Debug)]
struct Velocity(Vec2);

fn step_physics(mut query: Query<(Entity, &mut Position, &Velocity)>) {
    for (entity, mut pos, vel) in &mut query {
        pos.0 += vel.0;
        println!("{entity:?} → ({:.1}, {:.1})", pos.0.x, pos.0.y);
    }
}

fn main() {
    let mut world = World::new();

    // 엔티티 두 개를 직접 스폰
    world.spawn((Position(Vec2::ZERO), Velocity(Vec2::new(1.0, 2.0))));
    world.spawn((Position(Vec2::new(10.0, 0.0)), Velocity(Vec2::new(-0.5, 1.0))));

    // 스케줄에 시스템을 등록하고 2틱 실행
    let mut schedule = Schedule::default();
    schedule.add_systems(step_physics);

    println!("--- 틱 1 ---");
    schedule.run(&mut world);
    println!("--- 틱 2 ---");
    schedule.run(&mut world);
}
```

실행 결과:

```text
--- 틱 1 ---
0v1 → (1.0, 2.0)
1v1 → (9.5, 1.0)
--- 틱 2 ---
0v1 → (2.0, 4.0)
1v1 → (9.0, 2.0)
```

이처럼 Bevy 엔진 전체가 결국 **`World` 위에 `Schedule`과 `System`을 체계적으로 올려놓은 구조**라는 사실을 이해하면 이후 모든 장의 개념이 자연스럽게 연결됩니다.

---

## 1.3 Bevy의 핵심 설계 철학

Bevy는 단순히 "Rust로 만든 또 하나의 엔진"이 아니라, 다음과 같은 명확한 설계 원칙을 따릅니다.

### 1.3.1 100% 코드 우선(Code-First) & 데이터 지향

Bevy에는 무거운 독점 에디터 UI가 아직 필수로 강제되지 않습니다(공식 에디터는 개발 중). 대신 **컴파일 시간과 실행 시점 모두에서 Rust 코드로 씬, 플러그인, 리소스, 시스템을 선언적으로 구성**합니다. 덕분에 Git diff, 코드 리뷰, 자동화 테스트, 리팩토링이 일반 백엔드/시스템 소프트웨어와 동일한 수준으로 깔끔합니다.

### 1.3.2 극단적인 모듈성 (Everything is a Plugin)

Bevy에서 엔진의 핵심 기능—창 관리(`WindowPlugin`), 렌더링(`RenderPlugin`), 오디오(`AudioPlugin`), UI(`UiPlugin`), 입력(`InputPlugin`)—은 모두 **외부 사용자가 작성하는 플러그인과 동일한 `Plugin` 트레이트**로 구현되어 있습니다.

- 헤드리스 게임 서버를 만들고 싶다면 `MinimalPlugins`만 등록해 창과 GPU 없이 초고속으로 실행할 수 있습니다.
- 물리 엔진, 디버그 인스펙터, 네트워킹 등 생태계 크레이트를 `.add_plugins(...)` 한 줄로 조립할 수 있습니다.

| 주요 서브 크레이트 | 담당 역할 | 비고 |
|--------------------|-----------|------|
| **`bevy_ecs`** | `World`, `Entity`, `Component`, `Query`, `Schedule` | 엔진 독립 사용 가능 |
| **`bevy_app`** | `App` 빌더, `Plugin`, 메인 실행 루프 | 플러그인 조립 허브 |
| **`bevy_render` / `bevy_core_pipeline`** | `wgpu` 기반 2D/3D 렌더 그래프, 셰이더 파이프라인 | Render World 분리 실행 |
| **`bevy_asset`** | 비동기 에셋 로딩, `Handle<T>`, 핫 리로딩 | PNG, glTF, WGSL, 오디오 등 |
| **`bevy_state`** | `States`, `SubStates`, `OnEnter`/`OnExit` | 게임 흐름 제어 |
| **`bevy_ui`** | Flexbox(`taffy`) 기반 UI 레이아웃 및 상호작용 | `Node`, `Text`, `Button` |
| **`bevy_audio`** | `rodio` 기반 오디오 재생 및 공간 음향 | `AudioPlayer` |

### 1.3.3 무료에 가까운 병렬 실행 (Automatic Parallelism)

시스템이 `Query<&mut Transform, With<Player>>`와 `Query<&mut Health, With<Enemy>>`를 각각 요구한다면, 두 시스템은 **서로 겹치는 컴포넌트에 가변 접근하지 않습니다.** Bevy의 스케줄러는 앱 시작 시 각 시스템의 접근 권한(Read/Write)을 정적 분석하여, 별도의 스레드 코드나 `Mutex` 없이도 자동으로 멀티스레드 병렬 실행합니다.

### 1.3.4 빠른 컴파일·반복 주기 중시

Rust 게임 개발의 가장 큰 현실적 고민은 컴파일 시간입니다. Bevy는 `dynamic_linking` 기능, 크레이트 분리, 최적화된 링커(`lld`/`mold`) 지원 등을 공식 가이드로 제공해 개발 중 증분 빌드 시간을 1~3초 수준으로 낮출 수 있도록 설계되어 있습니다. (자세한 설정은 2장에서 다룹니다.)

---

## 1.4 Bevy ECS 내부 아키텍처 한눈에 보기

아래 다이어그램은 Bevy의 `World` 내부에서 엔티티, 컴포넌트, 시스템, 그리고 병렬 스케줄러가 어떻게 연결되는지 보여줍니다.

![Bevy ECS 아키텍처 개요](images/bevy-ecs-architecture.svg)

핵심 흐름을 단계별로 살펴보면 다음과 같습니다.

1. **`World` (단일 진실 공급원)**: 모든 엔티티, 컴포넌트 테이블, 전역 리소스(`Resource`), 이벤트 버스를 소유하는 최상위 컨테이너입니다.
2. **`Entities` (IDs)**: 각 엔티티는 `index`(배열 인덱스)와 `generation`(세대 번호)로 구성된 가벼운 64비트 식별자입니다. 엔티티가 삭제된 뒤 같은 `index`를 재사용하더라도 `generation`이 증가하므로, 이미 파괴된 엔티티를 잘못 참조하는 댕글링(dangling) 버그를 방지합니다.
3. **`Components` (Archetypes / Tables)**: 동일한 컴포넌트 조합을 가진 엔티티들은 하나의 **Archetype(아키타입)**으로 묶입니다. 각 컴포넌트는 `Table` 저장소(연속 메모리, SoA 방식)에 나란히 저장되어 CPU 캐시 적중률을 극대화합니다. 반면 추가·제거가 매우 빈번한 마커나 임시 상태 컴포넌트는 `Sparse Set` 저장소로 지정해 테이블 간 데이터 이동 비용을 피할 수 있습니다.
4. **`Systems`**: `Query`, `Res`/`ResMut`, `EventReader`/`EventWriter`, `Commands` 같은 **시스템 파라미터(SystemParam)**를 통해 `World`의 데이터에 접근하는 순수 함수들입니다.
5. **`Parallel Scheduler`**: 시스템 간 읽기/쓰기 충돌을 분석해 독립적인 시스템들을 워커 스레드 풀에 분배합니다. `Commands`로 예약된 엔티티 생성·삭제 같은 구조적 변경은 동기화 지점(`Sync Point`)에서 안전하게 일괄 반영(`apply`)됩니다.

---

## 1.5 Bevy 0.15+의 현대적 변화: Required Components

Bevy를 이전에 접해본 적이 있다면 `SpriteBundle`, `Camera2dBundle`, `PbrBundle` 같은 `*Bundle` 구조체를 기억할 것입니다. Bevy 0.15부터는 **Required Components(필수 컴포넌트)** 기능이 도입되면서 대부분의 번들이 **개별 핵심 컴포넌트 하나로 대체**되었습니다.

| 용도 | 기존 방식 (Bevy ≤ 0.14) | 현대적 방식 (Bevy 0.15+) |
|------|-------------------------|--------------------------|
| 2D 카메라 | `commands.spawn(Camera2dBundle::default());` | `commands.spawn(Camera2d);` |
| 2D 스프라이트 | `commands.spawn(SpriteBundle { texture, ..default() });` | `commands.spawn(Sprite::from_image(texture));` |
| 3D 메시 + 머티리얼 | `commands.spawn(PbrBundle { mesh, material, ..default() });` | `commands.spawn((Mesh3d(mesh), MeshMaterial3d(material)));` |
| UI 노드 | `commands.spawn(NodeBundle::default());` | `commands.spawn(Node::default());` |

`Sprite` 컴포넌트 정의에 `#[require(Transform, Visibility, ...)]`가 선언되어 있으므로, 개발자가 `Sprite`만 스폰해도 Bevy가 필요한 기본 컴포넌트(`Transform`, `GlobalTransform`, `Visibility` 등)를 자동으로 함께 부착해 줍니다. 덕분에 코드가 훨씬 간결해지고 "필수 컴포넌트를 빠뜨려서 화면에 아무것도 안 보이는" 실수가 사라집니다.

---

## 1.6 Bevy는 어떤 프로젝트에 적합할까?

솔직한 기술 선택을 위해 Bevy의 강점과 현재 주의할 점을 함께 정리합니다.

### 강점
- **뛰어난 성능과 안정성**: 메모리 누수, 데이터 레이스, 널 포인터 예외가 컴파일 단계에서 차단됩니다.
- **확장성 있는 아키텍처**: 시뮬레이션, 대규모 유닛 전투(수만~수십만 엔티티), 절차적 생성, 툴 개발에 특히 강합니다.
- **진정한 오픈소스(MIT / Apache-2.0)**: 로열티나 라이선스 제약이 전혀 없습니다.
- **웹(WASM) 일급 지원**: 동일한 코드를 데스크톱(Windows/macOS/Linux)과 브라우저(WebGL2/WebGPU)로 빌드할 수 있습니다.

### 현재 고려할 점
- **활발한 API 변경**: 0.x 버전대이므로 메이저 릴리스(보통 3~4개월 주기)마다 마이그레이션 가이드 확인이 필요합니다.
- **GUI 에디터 부재**: 레벨 배치나 머티리얼 조정을 마우스로 즉시 하기 위해서는 코드 핫 리로드, Blender/LDtk/Tiled 연동, 또는 `bevy-inspector-egui` 같은 서드파티 도구를 조합해 사용합니다.
- **학습 곡선**: Rust 언어와 ECS 사고방식을 동시에 익혀야 하므로 초기 1~2주는 OOP 엔진보다 느리게 느껴질 수 있습니다.

> [!TIP]
> 처음부터 완벽한 게임을 만들려 하기보다, **1~6장**에서 ECS의 사고방식(데이터를 평평하게 쪼개고 시스템으로 연결하는 감각)을 확실히 손에 익힌 뒤 2D/3D 렌더링으로 넘어가는 것이 가장 빠른 지름길입니다.

---

## 요약

- 전통적인 OOP 상속 계층은 기획이 확장될수록 다이아몬드 문제, 캐시 미스, Rust 소유권 충돌을 일으킨다.
- **ECS**는 고유 ID인 **Entity**, 순수 데이터인 **Component**, 로직 함수인 **System**으로 관심사를 분리하여 합성 중심 설계와 높은 캐시 효율을 제공한다.
- Bevy의 **`World`**는 컴포넌트를 **Archetype/Table(SoA)** 구조로 저장하며, **Parallel Scheduler**가 시스템의 접근 권한을 정적 분석해 안전하게 병렬 실행한다.
- Bevy 0.15+에서는 **Required Components**가 도입되어 `Camera2d`, `Sprite`, `Mesh3d`, `MeshMaterial3d`처럼 간결한 API로 엔티티를 스폰한다.

---

## 연습문제

1. 다음 게임 개체들을 OOP 상속 대신 **ECS 컴포넌트 조합**으로 설계해 보세요.
   - 플레이어, 순찰하는 적, 파괴 가능한 나무 상자, 움직이는 용암 발판, 체력을 회복시키는 물약 아이템
   - 각 개체에 공통으로 들어가는 컴포넌트와 고유하게 붙는 컴포넌트를 표로 정리해 보세요.
2. 어떤 시스템 A가 `Query<(&mut Transform, &Velocity)>`를 사용하고, 시스템 B가 `Query<(&Transform, &Sprite)>`를 사용합니다. 두 시스템은 병렬로 실행될 수 있을까요? 그 이유를 읽기/쓰기 권한 충돌 관점에서 설명해 보세요.
3. 엔티티 ID가 단순한 `usize` 인덱스 대신 `index`와 `generation`의 조합으로 구성된 이유를, "총알이 적을 추적하던 중 적이 먼저 파괴되고 같은 프레임에 새 아이템이 스폰되는 시나리오"에 대입해 설명해 보세요.
4. Bevy 0.14의 `Camera2dBundle` / `SpriteBundle`과 비교했을 때, Bevy 0.15+의 **Required Components**가 실무 코드 유지보수에 어떤 이점을 주는지 두 가지 이상 적어 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 프로젝트 셋업과 App 빌더 ▶](ch02-프로젝트셋업과App빌더.md)
