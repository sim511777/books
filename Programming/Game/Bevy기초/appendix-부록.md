# 부록. 치트 시트와 트러블슈팅

[◀ 이전: 18장. 실전 2D 탑다운 슈터 프로젝트](ch18-실전2D탑다운슈터프로젝트.md) | [📖 목차](00-목차.md)

---

Bevy 0.15+ 개발 중 자주 찾는 ECS API, Cargo 피처 플래그, 컴파일/런타임 에러 해결법, 그리고 추천 학습 자료를 한눈에 볼 수 있게 정리한 레퍼런스입니다.

---

## A. Bevy 0.15+ ECS 빠른 치트 시트

### 핵심 타입과 역할

| 개념 | 선언/사용 예시 | 설명 |
|------|----------------|------|
| `Component` | `#[derive(Component)] struct Health(i32);` | 엔티티에 부착되는 순수 데이터 |
| Required Components | `#[require(Transform, Visibility)]` | 컴포넌트 스폰 시 필수 컴포넌트 자동 추가 |
| `Resource` | `#[derive(Resource, Default)] struct Score(u32);` | 전역 단일 상태 |
| `Event` | `#[derive(Event)] struct HitEvent(Entity);` | 시스템 간 버퍼형 메시지 |
| `Observer` | `commands.trigger(MyEvent);` / `app.add_observer(...)` | 즉시 반응형 이벤트 트리거 |
| `States` | `#[derive(States, Default, Clone, Eq, PartialEq, Hash, Debug)]` | 게임 흐름 상태 머신 |
| `Plugin` | `impl Plugin for MyPlugin { fn build(&self, app: &mut App) }` | 기능 모듈화 단위 |

### `Query`와 필터 패턴

```rust
// 기본 가변/불변 접근 + 엔티티 ID
fn my_system(
    mut q: Query<(Entity, &mut Transform, &Velocity), (With<Player>, Without<Dead>)>,
) {
    for (entity, mut transform, vel) in &mut q {
        transform.translation += vel.0;
    }
}

// 변경/추가 감지
fn on_hp_changed(q: Query<&Health, Changed<Health>>) { /* ... */ }
fn on_enemy_spawned(q: Query<Entity, Added<Enemy>>) { /* ... */ }

// 단일 엔티티 보장 (Bevy 0.15+)
fn single_player(player: Single<&Transform, With<Player>>) {
    let pos = player.translation;
}

// 서로 다른 컴포넌트 집합을 한 시스템에서 안전하게 가변 접근
fn param_set_ex(mut set: ParamSet<(Query<&mut Transform, With<Player>>, Query<&mut Transform, With<Enemy>>)>) {
    for mut t in &mut set.p0() { /* player */ }
    for mut t in &mut set.p1() { /* enemy */ }
}
```

### 스케줄(Schedule) 실행 시점

| 스케줄 | 실행 시점 | 주요 용도 |
|--------|-----------|-----------|
| `Startup` | 앱 시작 시 1회 | 카메라, 기본 UI, 초기 리소스 |
| `First` | 매 프레임 맨 처음 | 이전 프레임 정리 |
| `FixedUpdate` | 고정 시간 간격(기본 64Hz) | 물리 시뮬레이션, 이동 판정 |
| `Update` | 매 프레임 가변 델타 타임 | 입력, AI, 애니메이션, UI |
| `PostUpdate` | `Update` 직후 | `Transform` 전파, 카메라 추적 |
| `OnEnter(S)` | 상태 `S` 진입 시 1회 | 씬/UI/엔티티 생성 |
| `OnExit(S)` | 상태 `S` 이탈 시 1회 | 씬/UI/엔티티 정리 |

### 시스템 체이닝 & 조건 실행

```rust
app.add_systems(
    Update,
    (read_input, move_player, check_collision)
        .chain()
        .run_if(in_state(GameState::Playing)),
);
```

---

## B. 자주 쓰는 Bevy `Cargo.toml` 피처 표

| 피처명 | 기본 포함 | 용도 | 주의사항 |
|--------|-----------|------|----------|
| `dynamic_linking` | 아니오 | 개발 중 재컴파일 속도 대폭 향상 | 릴리스/WASM 빌드에서 **반드시 제외** |
| `file_watcher` | 아니오 | 에셋·WGSL 셰이더 핫 리로딩 | WASM 미지원 |
| `trace_tracy` | 아니오 | Tracy 프로파일러 연동 | `cargo run --release --features bevy/trace_tracy` |
| `bevy_sprite` | 예 | 2D 스프라이트, 텍스처 아틀라스 | 2D 게임 필수 |
| `bevy_pbr` | 예 | 3D PBR 렌더링·라이팅 | 2D 전용 게임에서는 끄면 빌드 단축 |
| `bevy_ui` | 예 | 내장 UI 레이아웃·버튼 | - |
| `bevy_audio` | 예 | 기본 오디오 재생 | `ogg`/`vorbis`, `wav`, `mp3` 코덱 피처와 함께 사용 |
| `png`, `jpeg`, `webp` | `png`만 예 | 이미지 디코딩 포맷 | 필요 포맷만 활성화 |
| `wayland` | 아니오 | Linux Wayland 네이티브 창 | Linux 데스크톱 환경 선택사항 |
| `webgl2` | 아니오 | 브라우저 WebGL2 폴백 강제 | WebGPU 미지원 브라우저 대응 |
| `serialize` | 아니오 | 주요 Bevy 타입 `serde` 직렬화 | 세이브/로드 구현 시 유용 |

---

## C. 자주 만나는 트러블슈팅 가이드

### 1. 런타임 패닉: `B0001` (쿼리 에일리어싱 충돌)

```text
error[B0001]: Query<&mut bevy_transform::components::transform::Transform, ...>
conflicts with a previous access in this query.
```

- **원인**: 한 시스템 안에 동일한 컴포넌트(`Transform` 등)를 `&mut`와 `&` 또는 `&mut`와 `&mut`로 동시에 접근하는 쿼리가 2개 있으며, 두 쿼리가 같은 엔티티를 매칭할 가능성이 있습니다.
- **해결**:
  1. 두 쿼리에 서로 배타적인 필터(`With<A>`와 `Without<A>`)를 추가합니다.
  2. 불가능하다면 `ParamSet<(Query<...>, Query<...>)>`로 감싸 순차적으로 접근합니다.

### 2. 컴파일 에러: 시스템 함수 시그니처 불일치

```text
the trait bound `fn(...) {my_sys}: IntoSystem<(), (), _>` is not satisfied
```

- **원인**: 시스템 매개변수에 지원되지 않는 타입(예: `Res<T>` 대신 `T`를 직접 넘김), `&mut`가 아닌 `ResMut`, 잘못된 `Query` 튜플 중첩, 또는 16개를 초과하는 매개변수 개수가 있을 때 발생합니다.
- **해결**: 매개변수가 모두 유효한 `SystemParam`인지 확인하고, 매개변수가 너무 많다면 `#[derive(SystemParam)]` 구조체로 묶거나 시스템을 분리하세요.

### 3. `Sprite`나 `Text`가 화면에 보이지 않을 때

- 카메라(`Camera2d` / `Camera3d`)가 스폰되었는지 확인합니다.
- 2D에서 Z-좌표가 카메라 클리핑 범위를 벗어나지 않았는지 확인합니다.
- 에셋 파일 경로가 `assets/` 기준 상대 경로인지, 대소문자가 정확한지 확인합니다.
- UI의 `Node` 크기가 0으로 계산되어 있지 않은지(`width`, `height`, `flex_grow`) 점검합니다.

### 4. WGSL 셰이더 에러

- `Binding is missing from the pipeline layout`: Rust `AsBindGroup`의 `@uniform(N)`/`@texture(N)` 번호와 WGSL의 `@group(2) @binding(N)` 번호를 대조합니다.
- WebGL2에서 유니폼 정렬 에러: `f32` 하나 대신 `Vec4` 또는 16바이트 단위 구조체로 묶어 전달합니다.

### 5. WASM 실행 시 콘솔 404 또는 오디오 무음

- `.meta` 파일 404 경고 → `AssetPlugin { meta_check: AssetMetaCheck::Never, ..default() }` 설정.
- 오디오 무음 → 브라우저 자동 재생 정책 때문이므로 클릭/키 입력 이벤트 이후에 사운드를 재생하세요.
- `assets/` 미복사 → `index.html`에 `<link data-trunk rel="copy-dir" href="assets" />`가 포함되어 있는지 확인합니다.

---

## D. Bevy 0.14 → 0.15 주요 API 변경 요약

이전 버전 예제나 블로그 글을 참고할 때 헷갈리기 쉬운 변경점입니다.

| 항목 | Bevy 0.14 | Bevy 0.15+ |
|------|-----------|------------|
| 카메라 | `Camera2dBundle::default()` | `Camera2d` (Required Components) |
| 스프라이트 | `SpriteBundle { sprite, transform, .. }` | `(Sprite::from_color(...), Transform::...)` |
| 2D/3D 메시 | `MaterialMesh2dBundle` / `PbrBundle` | `(Mesh2d(...), MeshMaterial2d(...))` / `(Mesh3d(...), MeshMaterial3d(...))` |
| 델타 타임 | `time.delta_seconds()` | `time.delta_secs()` |
| UI 텍스트 | `TextBundle::from_section(...)` | `(Text::new(...), TextFont { ... }, TextColor(...))` |
| UI 컨테이너 | `NodeBundle { style: Style { ... } }` | `Node { ... }` (`Style`이 `Node`로 통합) |
| 단일 쿼리 | `query.single()` | `Single<...>` 시스템 파라미터 지원 |

---

## E. 추천 생태계 크레이트와 학습 리소스

| 분류 | 크레이트 / 리소스 | 설명 |
|------|-------------------|------|
| 공식 사이트 & 문서 | [bevyengine.org](https://bevyengine.org) | 공식 튜토리얼, Migration Guide, 예제 모음 |
| 커뮤니티 치트북 | [bevy-cheatbook.github.io](https://bevy-cheatbook.github.io) | 패턴별 실전 가이드와 내부 동작 해설 |
| 물리 엔진 | `avian2d` / `avian3d` | 순수 Rust/ECS 친화적 2D·3D 물리 엔진 |
| 디버그 UI | `bevy_egui` | 즉시 모드 GUI로 인스펙터/디버그 패널 제작 |
| 인스펙터 | `bevy-inspector-egui` | 런타임에 엔티티·컴포넌트를 실시간 편집 |
| 오디오 확장 | `bevy_kira_audio` | 정교한 페이드·루프·채널 믹싱 |
| 타일맵 | `bevy_ecs_tilemap` / `bevy_ecs_ldtk` | 대용량 타일맵 렌더링 및 LDtk 에디터 연동 |
| 애니메이션 | `bevy_trickfilm` 등 | 2D 스프라이트 시트 상태 머신 |

---

[◀ 이전: 18장. 실전 2D 탑다운 슈터 프로젝트](ch18-실전2D탑다운슈터프로젝트.md) | [📖 목차](00-목차.md)
